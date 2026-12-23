# コードベースの歩き方

## 実行時の構成

```mermaid
flowchart LR
  subgraph B["ブラウザ"]
    UI["Svelte の画面"]
  end
  subgraph S["サーバー(Go、1プロセス、1ポート)"]
    H["HTTP ハンドラー"]
    U["ユースケース"]
    M["メモリ上の状態<br/>配信の宛先・プレゼンス・レート制限"]
  end
  DB[("PostgreSQL")]
  F["案内のファイル<br/>(メールの代わり)"]
  UI -->|"HTTP + JSON(操作)"| H
  H -->|"WebSocket(配信)"| UI
  H --> U
  U --> M
  U --> DB
  U --> F
```

- サーバーは1つのプロセスで、画面の配布物(HTML/JS/CSS)、操作の API、配信の WebSocket を、1つのポートで受け付けます。すべてが同じオリジンになるため、CORS の設定が要りません。
- 「接続中のタブ」「利用者がオンラインかどうか」「レート制限のカウンター」はメモリ上にあり、再起動で消えます。それ以外は PostgreSQL に残ります。
- 登録の案内は、メールを送る代わりにファイルへ書き出します。開発環境から外部へ個人データを送らないためです。

この図の矢印は**実行時の呼び出し**です。ソースコードの依存の向きは、これとは違います。その違いこそが Clean Architecture の核心で、[基本の考え方](../01-clean-architecture/01-concepts.md) で扱います。

## ディレクトリ

```
server/
  cmd/server/                組み立て(main)
  internal/
    domain/                  ドメイン
    usecase/                 ユースケース(手順の実装)
      inport/                入力ポート
      outport/               出力ポート
    adapter/
      httpapi/               入力側: HTTP と WebSocket
      interval/              入力側: 定期処理(1分ごと、1秒ごと)
      sqlstore/              出力側: 保管(PostgreSQL、SQLite)
        sqldb/               SQL を発行する唯一の口
      argon2hasher/          出力側: パスワードのハッシュ
      fileguidance/          出力側: 案内の書き出し
      memratelimit/          出力側: レート制限のカウンター
      memdelivery/           出力側: 配信の宛先と、利用者ごとのオンラインの状態
      slogevents/            出力側: 出来事の記録
  .go-arch-lint.yml          層の規則(機械で検査する)
  .golangci.yml              静的検査の設定
client/src/
  ui/                        表示(Svelte)
  chat/                      状態と手順(純粋な TypeScript。窓口の chat.ts と、関心ごとの部分)
  api/                       通信(fetch、WebSocket)
e2e/                         E2E テスト(Playwright)
docs/                        企画書、ユースケース、仕様、ADR、アーキテクチャ概要
```

ディレクトリ名に注目してください。Go の `internal/` は、その親ディレクトリの外から `import` できない、という言語の規則を持つ特別な名前です。さらにこのプロジェクトは、`internal/` の中の依存関係を独自の規則で縛っています。

## 動かしてみる

必要なのは Docker、GNU Make、Git、bash だけです。Go も Node.js も要りません。

```sh
git clone https://github.com/AkinoriS83/ca-chat-app-v2.git
cd ca-chat-app-v2

# 初回だけ: PostgreSQL のパスワードを作り、その置き場所を .env に書く
sh scripts/new-pg-password.sh "$HOME/.config/ca-chat-app-v2/pg-password"
cp .env.sample .env

docker compose up --build -d     # http://localhost:8080
```

2人分の利用者を作って会話するまでの流れは次の通りです。

1. <http://localhost:8080> で「登録の申し込みへ」を押し、メールアドレス(`alice@example.com` など、実在しなくてよい)を入力する。
2. `make guidance` で最新の案内を表示し、`http://localhost:8080/#register=…` をブラウザで開く。
3. 識別名、表示名、パスワードを決めて登録し、ログインする。
4. シークレットウィンドウで同じことを繰り返し、2人目を作る。
5. 片方で相手の識別名を入力して会話を開き、メッセージを送る。

2つのウィンドウを並べておくと、操作なしにメッセージが届き、相手の側の会話の一覧にその会話が現れ、互いが「オンライン」と示されるのが見えます。片方のウィンドウを閉じると、30秒ほどで「オフライン」に変わります。`docker compose logs -f app` を流しておくと、ログインの成功や失敗が `event=` を含む行として記録されるのも確かめられます。

検査とテストは `make check` の1つです。詳しくは [README の手順](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/README.md) を見てください。

## コードを読む順番

外側の `main.go` や `handler.go` から読みたくなりますが、Clean Architecture のコードは**内側から**読むほうが楽です。内側は外側を知らないので、読むのに必要な前提が少ないからです。

| 順 | ファイル | 見どころ | 行数 |
|---|---|---|---|
| 1 | [`domain/pair.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/pair.go) | 型だけで規則を守る最小の例 | 43 |
| 2 | [`usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/inport/inport.go) | アプリが**何をできるか**の一覧 | 320 |
| 3 | [`usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/outport/outport.go) | アプリが外に**何を求めるか**の一覧 | 212 |
| 4 | [`usecase/send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/send_message.go) | 中心となる手順 | 120 |
| 5 | [`adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go) | HTTP からユースケースへの変換 | 333 |
| 6 | [`adapter/sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go) | 出力ポートの約束を SQL で守る | 258 |
| 7 | [`cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/main.go) の `build` | 全部をつなぐ | 261 |

2 と 3 の2ファイル、合わせて約530行を読めば、実装を1行も見ずにアプリの全容がつかめます。これは境界を明示した構造の分かりやすい利点です。

## コメントの文体について

コードのコメントは日本語で、`(WS-27)` や `(ADR-0003)` のような参照が付いています。受け入れ基準や設計判断への索引です。読み方は [用語と ID の早見表](03-glossary.md) にまとめました。
