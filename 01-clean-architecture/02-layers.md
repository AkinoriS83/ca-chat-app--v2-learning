# 2. このプロジェクトの層

原則をパッケージ構成に落とす段階では、書籍に答えが書かれていない判断がいくつも必要になります。この章では、それらの判断と理由を [ADR-0003](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0003-layer-composition.md) に沿って読み解きます。

## 層と責務

| 層 | パッケージ | 責務 | 知らないこと |
|---|---|---|---|
| ドメイン | `internal/domain` | 利用者、会話、メッセージと、それらが**常に**満たす規則 | 通信方式、保管先、時刻の取得、誰が操作しているか |
| ユースケース | `internal/usecase` とその下の `inport`、`outport` | 操作ごとの**手順**。認可、判定の順序、保管と配信の順序 | 通信方式、保管先 |
| アダプター | `internal/adapter/*` | 通信方式や保管先の**詳細** | 手順、認可、規則 |
| 組み立て | `cmd/server` | 部品を生成してつなぐ | 手順、認可、規則 |

「知らないこと」の列が、責務の列と同じくらい重要です。コードをどこに書くか迷ったら、「この層は、それを知っていてよいか」と問うと答えが出ます。

例を挙げます。「本文は4,000文字まで」は、どんな操作から見ても常に成り立つのでドメイン。「送信では、重複の判定を本文の検証より先に行う」は手順なのでユースケース。「本文が長すぎたら 422 を返す」は通信の詳細なのでアダプターです。

## import してよいもの

Go では、ディレクトリ1つが1つのパッケージで、パッケージ間の依存はすべて `import` に現れます。そこで層をパッケージに対応させ、依存規則を「`import` の表」として書き下します。

| パッケージ | `import` してよいもの(サーバーの中) |
|---|---|
| ドメイン | なし |
| 入力ポート | **なし** |
| 出力ポート | ドメイン |
| ユースケース | ドメイン、入力ポート、出力ポート |
| アダプター(入力側) | **入力ポートだけ** |
| アダプター(出力側) | 出力ポート、ドメイン |
| 組み立て | すべて |

```mermaid
flowchart TB
  MAIN["cmd/server(組み立て)"]
  subgraph INA["入力側アダプター"]
    HTTP["httpapi"]
    INT["interval"]
  end
  subgraph OUTA["出力側アダプター"]
    SQL["sqlstore"]
    ETC["argon2hasher / fileguidance<br/>memratelimit / memdelivery / slogevents"]
  end
  subgraph BR["ビジネスルール"]
    INP["inport<br/>(入力ポート)"]
    UC["usecase"]
    OUTP["outport<br/>(出力ポート)"]
    DOM["domain"]
  end
  HTTP --> INP
  INT --> INP
  UC --> INP
  UC --> OUTP
  UC --> DOM
  OUTP --> DOM
  SQL --> OUTP
  SQL --> DOM
  ETC --> OUTP
  ETC --> DOM
  MAIN -.-> INA
  MAIN -.-> OUTA
  MAIN -.-> BR
```

この表は文書に書かれているだけではなく、[`.go-arch-lint.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/.go-arch-lint.yml) に同じ形で書かれ、違反すると検査が失敗します。

[`server/.go-arch-lint.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/.go-arch-lint.yml#L33-L48)(L33〜L48)

```yaml
deps:
  outport:      { mayDependOn: [domain] }
  usecase:      { mayDependOn: [domain, inport, outport] }
  httpapi:      { mayDependOn: [inport], canUse: [websocket] }
  interval:     { mayDependOn: [inport] }
  sqlstore:     { mayDependOn: [outport, domain, sqldb] }
  sqldb:        { canUse: [sqlite, pgx] }
  argon2hasher: { mayDependOn: [outport, domain], canUse: [xcrypto] }
  fileguidance: { mayDependOn: [outport, domain] }
  memratelimit: { mayDependOn: [outport, domain] }
  slogevents:   { mayDependOn: [outport, domain] }
  memdelivery:  { mayDependOn: [outport, domain] }
  # 組み立ては、すべての層を import できる。websocket は、ハンドラーから保管までを通すテストが、
  # 配信の接続を開くために使う(テストのファイルだけを、分けて許す書き方は、ない)。
  # 問い合わせを発行する口(sqldb)も、検査の上では import できるが、書かない(レビューで確かめる)。
  main:         { anyProjectDeps: true, canUse: [websocket] }
```

表にはよくある構成と違う点が2つあります。順に見ていきます。

## 追加ルール: 飛ばし禁止

依存規則が禁じるのは「内側から外側への依存」だけです。つまり、次のコードは依存規則に**違反していません**。

```go
// 説明用の例。このプロジェクトの検査では、違反になる
package httpapi

func (h *Handler) handleProfile(w http.ResponseWriter, r *http.Request) {
	user, _, _ := h.users.Find(r.Context(), domain.UserID(r.PathValue("id"))) // 出力ポートを直接呼ぶ
	writeJSON(w, http.StatusOK, user)
}
```

ハンドラーが内側にある出力ポートを使っているだけなので、向きは正しい。しかし認可を素通りして、任意の利用者の情報を返しています。

「取得するだけだから」という理由でユースケースを省くこの近道は、誰でも取りたくなります。このプロジェクトは**飛ばし禁止**というルールを加えて、これを塞ぎました。

> アダプターは、ユースケースを通らずに、ほかのアダプターへ到達してはならない。

仮説の文書は理由を3つ挙げています。

1. **AI が最も取りやすい近道だから。** 防波堤を置く。
2. **`import` の制約だけで機械的に強制できるから。** 守らせるコストが安い。
3. **システムの振る舞いを知る場所が1か所になるから。** ハンドラーから直接 DB を読む処理は、ビジネスルール側からは見えない。後で規則を加えるときに見落とす。

3つ目は、このプロジェクトに限らない重要な視点です。たとえば将来「ブロックした相手のプロフィールは見せない」という規則を加えるとき、プロフィールを読む処理がすべてユースケースにあれば、直す場所は一覧できます。

規則は `import` の制約に翻訳されています。

| 塞ぐ経路 | 制約 |
|---|---|
| ハンドラー → 保管の実装 | アダプター同士は `import` しない |
| ハンドラー → 出力ポート → 保管の実装 | 入力側アダプターは出力ポートを `import` しない |
| 保管の実装がユースケースのふりをする | 出力側アダプターは入力ポートを `import` しない |

3つ目は少し巧妙です。出力側アダプターが入力ポートを実装できてしまうと、組み立てでそれをハンドラーに渡せます。ハンドラーから見れば正しく入力ポートを呼んでいるのに、実際にはユースケースを通りません。そこで「入力ポートのメソッドには、必ず入力ポートが定義した型を含める」という規則も加えています。`inport` を `import` できないパッケージは、その型の名前を書けないので、メソッドを実装できなくなります。

代償は、判定を持たない素通しのユースケース(パススルー)が生まれうることです。このプロジェクトではその数を数えて記録しています。5つ目の機能スライスを終えた 2026-12-23 時点でも**0個**です(判定に迷って注記したものが3つあります。[完了時の記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/completion-records.md))。

## なぜ入力ポートとユースケースを別パッケージにしたか

よくある構成では、ハンドラーがユースケースのパッケージを `import` します。このプロジェクトも当初はそうでした。設計のレビューで問題が見つかり、変更しています(観察記録 [O-3](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

```mermaid
flowchart LR
  subgraph before["変更前"]
    direction LR
    H1["httpapi"] --> U1["usecase"] --> O1["outport"] --> D1["domain"]
    U1 --> D1
  end
  subgraph after["変更後"]
    direction LR
    H2["httpapi"] --> I2["inport"]
    U2["usecase"] --> I2
  end
```

変更前は、向きは正しくても、ハンドラーがビジネスルール全体に**推移的に**依存していました。実害はテストに現れます。ハンドラーのテストを書くのに本物のユースケースを生成しなければならず、そのために出力ポートの偽物まで用意する必要があったのです。

変更後のハンドラーに見えるのは、呼ぶ口の形とデータ構造だけです。ここから学べる教訓があります。

> 依存は、**向き**だけでなく、**範囲**も必要なものに絞る。

入力ポートと出力ポートを1つのパッケージにまとめない理由も同じ発想です。検査はパッケージ単位で働くので、まとめてしまうと、ハンドラーが出力ポートを使うのを止められなくなります。

## 内側の型を、どこまで外側に見せるか

もう1つの大きな判断が、ドメインの型をアダプターに見せるかどうかです。選択肢は3つありました。

| 案 | 入力側 | 出力側 | 評価 |
|---|---|---|---|
| A | 見せる | 見せる | 詰め替えが最少。しかしハンドラーがドメインの規則を直接呼べてしまう |
| B | 見せない | 見せない | 規則は単純。しかし出力ポートのデータ構造が、ドメインの型の写しになる |
| **C(採用)** | **見せない** | **見せる** | 非対称だが、それぞれに理由がある |

**入力側に見せない理由。** ハンドラーが渡すのは操作の材料、受け取るのは操作の結果で、どちらもドメインの概念そのものではありません。結果に何を含めるかは、認可と同じ場所(ユースケース)で決めたい。[`ProfileOutput`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/inport/inport.go#L194-L200) に連絡先の項目がないことは、その決定の結果です。

**出力側に見せる理由。** 保管アダプターの仕事は、ドメインのオブジェクトを保存して再現することです。ここに専用のデータ構造を挟むと、同じ概念の写しが増えるだけで、何が正なのか分かりにくくなります。

「どの境界でも必ず DTO に詰め替える」と機械的に決めるのではなく、**境界ごとに理由を考えて**決めている点が参考になります。

## 層構造を適用しない場所

クライアント(Svelte)には、この層構造を適用していません([ADR-0001](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0001-layering-scope.md))。層構造は業務の規則を詳細から守るためのもので、守るべき規則はサーバー側にあるからです。サーバーから見れば、クライアントは最も外側の詳細です。

代わりにクライアントでは、表示・状態と手順・通信という3つの責務の分離にとどめています。詳しくは [状態と手順の分離](../05-client/02-state-and-procedures.md) へ。

## まとめ

- 層は3つと組み立て。迷ったら「この層は、それを知っていてよいか」を問う。
- 依存規則だけでは、ユースケースの省略を防げない。飛ばし禁止を加えて塞いだ。
- 依存は向きだけでなく範囲も絞る。だから入力ポートを独立させた。
- ドメインの型は、入力側には見せず、出力側には見せる。

次は一番内側から見ていきます。→ [3. ドメイン](03-domain.md)
