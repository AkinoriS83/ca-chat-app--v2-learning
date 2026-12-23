# 1. 基本の考え方

この章では、Clean Architecture が解こうとしている問題と、その解き方を、このプロジェクトのコードを使って説明します。

## 解きたい問題

チャットの「メッセージを送る」処理を、何も考えずに1つの関数に書くとこうなります(説明用の例です。このプロジェクトのコードではありません)。

```go
func handleSend(w http.ResponseWriter, r *http.Request) {
	cookie, _ := r.Cookie("chat_session")
	var userID string
	db.QueryRow("SELECT user_id FROM sessions WHERE token = $1 AND expires_at > now()", cookie.Value).Scan(&userID)
	if userID == "" {
		http.Error(w, "unauthorized", 401)
		return
	}
	body := r.FormValue("body")
	if len(body) == 0 || len(body) > 4000 {
		http.Error(w, "invalid", 422)
		return
	}
	db.Exec("INSERT INTO messages ...", userID, r.PathValue("partner"), body)
	for _, conn := range connections[r.PathValue("partner")] {
		conn.Write(r.Context(), websocket.MessageText, []byte(body))
	}
}
```

短く、動きます。問題は変更が来たときに現れます。

- **規則が埋もれる。** 「自分には送れない」「同じ送信の再送は1件にまとめる」といった業務の規則が、Cookie、SQL、WebSocket の記述と混ざる。どこまでが規則で、どこからが技術の都合なのかが読み取れない。
- **確かめるのが難しい。** 「本文が空なら拒否する」を試すだけで、DB と HTTP サーバーが要る。「保管に失敗したら配信しない」は、DB を壊さないと試せない。
- **技術の変更が規則に及ぶ。** DB や通信方式を替えると、規則が書かれた関数そのものを書き換えることになる。

根は同じです。**変わりにくいもの(業務の規則)が、変わりやすいもの(技術の詳細)に依存している**のです。

## 依存規則

Clean Architecture は、Robert C. Martin が2012年の記事と2017年の書籍で整理した考え方です。同心円の図が有名ですが、要点は1つの規則に集約されます。

> **ソースコードの依存は、外側(詳細)から内側(方針)へだけ向ける。**

内側のコードには、外側の名前(関数、型、パッケージ)が一切現れません。

```mermaid
flowchart TB
  subgraph OUT["外側: 変わりやすい詳細"]
    direction LR
    A1["HTTP ハンドラー<br/>adapter/httpapi"]
    A2["保管<br/>adapter/sqlstore"]
    A3["配信<br/>adapter/memdelivery"]
  end
  subgraph MID["手順"]
    U["ユースケース<br/>usecase"]
  end
  subgraph IN["内側: 変わりにくい方針"]
    D["ドメイン<br/>domain"]
  end
  A1 --> MID
  A2 --> MID
  A3 --> MID
  MID --> IN
```

書籍の図は4つの円ですが、数に意味があるわけではありません。書籍自身が「円は概略であり、必ず4つというわけではない」という趣旨を述べています。このプロジェクトは、処理が実際に通過する境界だけを数えて3層にしました。

| 書籍の円 | このプロジェクト |
|---|---|
| Entities | ドメイン |
| Use Cases | ユースケース(入力ポート、出力ポートを含む) |
| Interface Adapters | アダプター |
| Frameworks & Drivers | アダプターの中で使うライブラリ(独立した層にはしていない) |

## 最大の疑問: 内側は、どうやって外側を呼ぶのか

ここで必ず引っかかる点があります。メッセージを送る手順は、最後に**保管**しなければなりません。保管は外側の仕事です。内側から外側を呼ぶ必要があるのに、内側は外側に依存してはいけない。矛盾しているように見えます。

答えが**依存性逆転の原則**(Dependency Inversion Principle)です。内側が「こういう操作が欲しい」というインターフェイスを**自分の側に**定義し、外側がそれを実装します。

実物を見ます。ユースケースが使う保管のインターフェイスは、ユースケースの層の中にあります。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/outport/outport.go#L65-L77)(L65〜L77)

```go
// MessageStore は、メッセージと、会話を保管する。
type MessageStore interface {
	// FindBySend は、送信者と、送信の識別子が同じメッセージを、既に保管していれば、返す(WS-D2)。
	FindBySend(ctx context.Context, sender domain.UserID, sendID domain.SendID) (msg domain.Message, found bool, err error)
	// Save は、会話がなければ成立させ、メッセージを保管する。1つのトランザクションで行う。
	// 保管したメッセージの Position は、会話ごとの、1から始まる連番とする。保管した順に、1ずつ増え、同時の保管でも、重複しない。
	// 同じ送信を、既に保管していた場合は、新たに保管せず、最初に保管したメッセージを返し、created は false になる。
	Save(ctx context.Context, draft domain.Draft) (msg domain.Message, created bool, err error)
	// Latest は、会話の、最新のメッセージから遡って、limit 件までを、会話の順序(古いものが先)で返す。
	// before を指定した場合は、位置が、before より小さいメッセージだけを、対象とする。その位置のメッセージは、なくてもよい。
	// before が nil の場合は、起点がない。会話が成立していない場合は、空を返す。
	Latest(ctx context.Context, pair domain.Pair, before *int64, limit int) ([]domain.Message, error)
}
```

ユースケースは、このインターフェイスだけを見て手順を書きます。

```go
// usecase/send_message.go より(一部を省略)
msg, created, err := uc.store.Save(ctx, domain.Draft{Pair: pair, Sender: actor.ID, Body: body, SendID: sendID})
```

実装は外側にあります。`var _ 型 = 値` は「`Messages` がインターフェイスを満たすことをコンパイル時に確かめる」という Go の書き方です。

[`server/internal/adapter/sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go#L79-L88)(L79〜L88)

```go
// Messages は、outport.MessageStore の実装。
type Messages struct {
	db      *sqldb.DB
	dialect dialect
}

var _ outport.MessageStore = Messages{}

// Messages は、メッセージと、会話の保管を返す。
func (s *Store) Messages() Messages { return Messages{db: s.db, dialect: s.dialect} }
```

2つの矢印を並べると、逆転の意味がはっきりします。

```mermaid
flowchart LR
  subgraph core["ビジネスルール"]
    UC["SendMessage<br/>(ユースケース)"]
    P["«interface»<br/>MessageStore<br/>(出力ポート)"]
  end
  subgraph detail["詳細"]
    S["sqlstore.Messages<br/>(アダプター)"]
  end
  UC -->|"使う"| P
  S -.->|"実装する(ソースコードの依存)"| P
  UC ==>|"実行時の呼び出し"| S
```

- **実行時の呼び出し**は、ユースケースから保管へ、外向きに進む。
- **ソースコードの依存**は、保管からユースケースの層へ、内向きに進む。

実行の流れと依存の向きを切り離せること。これが Clean Architecture を成立させている仕掛けのすべて、と言っても過言ではありません。

## 実際に、内側は外側を知らない

「守られている」ことは目で見て確かめられます。`go list -deps` は、あるパッケージが間接的なものまで含めて依存するパッケージを列挙する命令です。このプロジェクトのパッケージだけに絞った結果がこちらです。

```console
$ go list -deps ./internal/usecase | grep ca-chat
…/server/internal/domain
…/server/internal/usecase/inport
…/server/internal/usecase/outport
…/server/internal/usecase

$ go list -deps ./internal/adapter/httpapi | grep ca-chat
…/server/internal/usecase/inport
…/server/internal/adapter/httpapi
```

ユースケースの依存先に、HTTP も SQL も出てきません。それどころか HTTP ハンドラーは、ユースケースの実装にもドメインにも依存せず、入力ポートしか知りません。後者はこのプロジェクト独自の選択で、[次の章](02-layers.md) で理由を説明します。

## 得られるもの

依存の向きを揃えると、何が嬉しいのか。このプロジェクトで実際に観察されたことを挙げます。

| 利点 | このプロジェクトでの例 |
|---|---|
| 規則が1か所にまとまる | 送信の判定順序は `send_message.go` の `Execute` を上から読めば分かる |
| 外側なしでテストできる | ドメインとユースケースのテストは、DB もネットワークも使わずに終わる |
| 詳細を後から変えられる | SQLite だけだった保管先に PostgreSQL を加え、後に2つのアダプターを1つに統合した。統合では、出力ポート、ユースケース、ハンドラーを1行も変えていない([O-12](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md)) |
| 読む範囲を絞れる | ハンドラーを直すときに読むのは、入力ポートの定義まで |

もちろん代償もあります。層をまたぐ変更では直すファイルが増え、データの詰め替えが要ります。どの程度のコストだったのかは [コストと教訓](12-tradeoffs.md) で、実測値とともに見ます。

## よくある誤解

**「フォルダを分ければ Clean Architecture になる」**
`domain/` や `usecase/` というフォルダがあっても、ユースケースが DB のライブラリを `import` していれば、依存規則は破れています。大事なのは名前ではなく、依存の向きです。

**「DB を差し替えるための仕組みだ」**
差し替えられるのは結果の1つにすぎません。日々の利点は、規則を技術から切り離して読めること、テストできることです。DB を一度も替えないアプリでも、この利点は毎日効きます。

**「すべてにインターフェイスを置くべきだ」**
境界を越えない場所にインターフェイスは要りません。このプロジェクトは、ユースケース同士の間にも、ドメインの中にも、インターフェイスを1つも置いていません。

## 似た名前のアーキテクチャとの関係

| 名前 | 提唱 | 強調点 |
|---|---|---|
| Hexagonal(ポートとアダプター) | Alistair Cockburn | アプリの内と外を分け、口(ポート)と変換器(アダプター)でつなぐ。入力側と出力側の対称性 |
| Onion | Jeffrey Palermo | ドメインモデルを中心に置き、依存を内向きに揃える |
| Clean | Robert C. Martin | 上の2つなどに共通する考えを、依存規則として整理 |

このプロジェクトは、層の分け方は Clean Architecture、境界の呼び方(入力ポート・出力ポート・アダプター)は Hexagonal の語彙を使っています。別々の流派というより、同じ原則の別の切り口と考えて差し支えありません。

## まとめ

- 変わりにくい規則が、変わりやすい技術に依存しないようにする。
- そのために、ソースコードの依存を内向きに揃える。
- 内側から外側を呼ぶ必要がある箇所では、内側がインターフェイスを定義し、外側が実装する(依存性逆転)。

次は、この原則を具体的なパッケージ構成に落とします。→ [2. このプロジェクトの層](02-layers.md)
