# 4. ポート

パッケージ: [`usecase/inport`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go)、[`usecase/outport`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/outport/outport.go)

ポートは、アプリの内と外の**境界**を表す定義だけのパッケージです。手順は1行もありません。

| | 入力ポート | 出力ポート |
|---|---|---|
| 問い | アプリは外から**何をされるか** | アプリは外に**何を求めるか** |
| 定義する側 | ユースケースの層 | ユースケースの層 |
| 実装する側 | ユースケース | 出力側アダプター |
| 呼ぶ側 | 入力側アダプター | ユースケース |
| 使う型 | 入力ポート独自のデータ構造 | ドメインの型 |

どちらも**定義するのは内側**です。外側の都合ではなく、内側の言葉で書かれます。

## 入力ポート: アプリの操作一覧

操作ごとにインターフェイスを1つ、メソッドは `Execute` を1つだけ置きます。

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L36-L65)(L36〜L65)

```go
// Login は、ログインする(UC-02)。
type Login interface {
	Execute(ctx context.Context, in LoginInput) (LoginOutput, error)
}

// Logout は、ログアウトする(UC-03)。
type Logout interface {
	Execute(ctx context.Context, in LogoutInput) error
}

// CurrentSession は、現在のログイン状態を返す。
type CurrentSession interface {
	// Execute は、ログイン状態がない、または、無効な場合は、拒否とせず、loggedIn を false にする。
	Execute(ctx context.Context, in CurrentSessionInput) (out SessionOutput, loggedIn bool, err error)
}

// FindPartner は、識別名から、相手を特定する(UC-08)。
type FindPartner interface {
	Execute(ctx context.Context, in FindPartnerInput) (ProfileOutput, error)
}

// SendMessage は、メッセージを送る(UC-09)。
type SendMessage interface {
	Execute(ctx context.Context, in SendMessageInput) (MessageOutput, error)
}

// ReadHistory は、会話を開いて、履歴を読む(UC-11)。
type ReadHistory interface {
	Execute(ctx context.Context, in ReadHistoryInput) ([]MessageOutput, error)
}
```

全部で11個です。このファイルを読めば「このアプリは何ができるのか」が分かります。

### なぜ1つの大きな Service にしないのか

`ChatService` という1つのインターフェイスに全操作を並べる設計もよく見ます。操作ごとに分ける利点は、次の通りです。

- 利用する側が必要な口だけを受け取れる。定期処理の `interval.Run` が受け取るのは `inport.Sweep` だけで、`Login` は見えません(インターフェイス分離の原則)。
- テストの偽物が小さくて済む。
- 操作を加えても、既存のインターフェイスと、その偽物に影響しない。

代わりに型の数は増えます。どちらを選ぶかは、操作の数と、テストの書き方次第です。

### データ構造: 外の言葉を、素のまま受け取る

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L125-L131)(L125〜L131)

```go
// SendMessageInput は、メッセージを送る操作の入力。
type SendMessageInput struct {
	Caller    Caller
	PartnerID string
	SendID    string
	Body      string
}
```

項目は `string` ばかりです。`PartnerID domain.UserID` でも `Body domain.Body` でもありません。ハンドラーはまだ何も検証していない値を**そのまま**入れ、意味のある型にするのはユースケースの仕事だからです。

`Caller` は、誰が呼んでいるかを示す3つの値です。

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L13-L19)(L13〜L19)

```go
// Caller は、ログイン状態が要る操作を、呼び出した側。ハンドラーが、要求から取り出して、そのまま入れる。
// 操作している利用者は、ユースケースが、操作のたびに、ここから決める(RL-25)。
type Caller struct {
	Source      string // 送信元(接続の相手のアドレス。ポートの番号を除く)
	Credential  string // Cookie の資格。なければ、空
	SessionMark string // タブが示した、見分ける値。なければ、空
}
```

ここに `UserID` がないことに注目してください。ハンドラーが「この人はアリスです」と伝えるのではなく、「この Cookie を持った人です」とだけ伝えます。アリスかどうかを判定するのはユースケースです。認証をミドルウェアに任せる構成との大きな違いで、利点は [ユースケース](05-usecase.md) の章で見ます。

### 結果: 見せてよいものだけを定義する

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L147-L177)(L147〜L177)

```go
// ProfileOutput は、利用者のプロフィール。連絡先を、含めない(RL-28)。
// ID は、相手を指定する値でもある(RL-D6)。
type ProfileOutput struct {
	ID          string
	Handle      string
	DisplayName string
}

// SessionOutput は、ログイン状態。資格を、含めない。
type SessionOutput struct {
	SessionMark string // ログイン状態を見分ける値。タブが、以後の要求に付ける
	Me          ProfileOutput
}

// LoginOutput は、ログインの結果。
type LoginOutput struct {
	Credential string // 新しい資格。ハンドラーは、Cookie にだけ入れる
	ExpiresAt  time.Time
	Session    SessionOutput
}

// MessageOutput は、端末へ渡すメッセージ。受け取る利用者から見た形である。
// 送信の完了の応答、履歴、配信の、3つで使う。
type MessageOutput struct {
	PartnerID string // この結果を受け取る利用者から見た、会話の相手
	Position  int64  // 保管した順の位置
	SenderID  string
	Body      string
	SentAt    time.Time
	SendID    string // 受け取る利用者が、送信者である場合にだけ、入れる。そのほかは、空
}
```

`ProfileOutput` に連絡先はありません。「他人のメールアドレスは見せない」という要件を、**含める項目がない**という形で守っています。ハンドラーがうっかり返そうとしても、渡されていないものは返せません。

`MessageOutput` の `PartnerID` は「受け取る利用者から見た相手」です。同じメッセージでも、アリスに渡すときはボブ、ボブに渡すときはアリスになります。

### 拒否: 失敗の種類を、アプリの言葉で定義する

結果には失敗も含まれます。このプロジェクトは失敗を2種類に分けました。

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L224-L228)(L224〜L228)

```go
// RejectedError は、拒否を表すエラー。ユースケースが返す、これ以外のエラーは、すべて、処理の失敗である。
type RejectedError struct {
	Reason Reason
	Fields []Field // ReasonInputInvalid の場合の、正しくない項目のすべて
}
```

| 種類 | 例 | 表現 | HTTP では |
|---|---|---|---|
| 拒否 | 本文が空、識別名が使用済み | `*RejectedError` と `Reason` | 4xx |
| 処理の失敗 | DB に接続できない | それ以外のすべての `error` | 500 |

`Reason` は `ReasonBodyEmpty` のようなアプリの言葉で、`422` のような HTTP の番号ではありません。番号への変換はハンドラーの仕事です。仮に gRPC の入口を加えても、入力ポートは変わりません。

## 出力ポート: アプリが求める能力の一覧

11個のインターフェイスと、後で説明する「届ける口」が1つあります。代表例がログイン状態の保管です。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/outport/outport.go#L53-L63)(L53〜L63)

```go
// SessionStore は、ログイン状態を保管する。
type SessionStore interface {
	// Create は、ログイン状態を保管する。
	Create(ctx context.Context, digest domain.CredentialDigest, session domain.Session) error
	// Find は、変換した資格が一致するログイン状態を引く。有効期限を、判定しない。
	Find(ctx context.Context, digest domain.CredentialDigest) (session domain.Session, found bool, err error)
	// Delete は、ログイン状態を消し、消したものを返す。
	Delete(ctx context.Context, digest domain.CredentialDigest) (session domain.Session, found bool, err error)
	// DeleteExpired は、有効期限が、at 以前のログイン状態を消し、消したものの、見分ける値を返す。
	DeleteExpired(ctx context.Context, at time.Time) ([]domain.SessionMark, error)
}
```

### 契約は、シグネチャだけでは表せない

コメントをよく読んでください。「有効期限を、判定しない」「消したものを返す」「消したものの、見分ける値を返す」。Go の型では表現できない**約束**が書かれています。

とくに重いのが、登録の完了です。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/outport/outport.go#L31-L41)(L31〜L41)

```go
// AccountStore は、利用者と、認証に必要な情報を保管する。扱うのは、登録の完了と、ログインの照合だけである。
type AccountStore interface {
	// FindByContact は、連絡先が一致するアカウントを引く。
	FindByContact(ctx context.Context, contact domain.Contact) (account domain.Account, found bool, err error)
	// Register は、1つのトランザクションで、申し込みを消し(使用済み)、利用者を作る。
	//   - 申し込みがない場合と、連絡先が登録済みの場合は、作らず、ErrApplicationNotFound を返す。
	//   - 識別名が使われている場合は、作らず、申し込みを残して、ErrHandleTaken を返す。
	//   - 同じ申し込み、または、同じ識別名で、同時に呼ばれた場合、成功するのは、1つだけである。
	//   - 途中で失敗した場合は、利用者を作らず、申し込みを残す。
	Register(ctx context.Context, application domain.CredentialDigest, account domain.Account) error
}
```

ユースケースは、この約束を**前提として**書かれています。同時に2つの登録が来ても1つしか成功しない、と信じているので、ユースケースの側に排他制御はありません。アダプターが約束を破れば、ユースケースが正しくてもアプリは壊れます。

言い換えると、出力ポートは「メソッドの形」ではなく「契約」です。この契約は機械的には検査されないので、保管アダプターのテストが同じ約束を2種類の DB に対して確かめています([層ごとのテスト](10-testing-by-layer.md))。

### 技術の名前を出さない

出力ポートに並ぶ言葉を見てください。`MessageStore`、`SecretHasher`、`GuidanceSender`、`DeliveryRegistry`。`PostgresRepository`、`Argon2`、`SMTP`、`WebSocket` は出てきません。

もし `GuidanceSender` が `SendMail(to, subject, body string)` だったらどうでしょう。「案内はメールで送る」という外側の都合が境界に漏れ、件名と本文を誰が書くのかという責務もユースケース側に移ります。実際の定義はこうです。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/outport/outport.go#L97-L106)(L97〜L106)

```go
// GuidanceSender は、連絡先へ、案内を送る(ADR-0014、ADR-0018)。行き先と、文面は、アダプターが組み立てる。
//
// 件名と本文は、language の言語で書く。失敗を返す場合は、エラーの文面に、言語を、language=ja、language=en の形で含める。
// 宛先と資格は、含めない。
type GuidanceSender interface {
	// SendRegistration は、登録を続けるための案内を送る。credential は、行き先に含める資格である。
	SendRegistration(ctx context.Context, to domain.Contact, language domain.Language, credential domain.Credential, expiresAt time.Time) error
	// SendAlreadyRegistered は、登録済みであることを伝える案内を送る。
	SendAlreadyRegistered(ctx context.Context, to domain.Contact, language domain.Language) error
}
```

渡すのは宛先、言語、資格、有効期限。つまり**何を伝えるか**であって、**どう伝えるか**ではありません。だから現在のアダプターは、メールを送る代わりにファイルへ書き出すだけで約束を果たせています。

### 境界の形は、業務の必要から決まる

汎用の `Save / FindByID / Update / Delete` を並べたリポジトリは、どこにもありません。

- `MessageStore` に「ID で1件取得」はない。必要とするユースケースがないから。
- `SessionStore.Delete` は消したものを返す。前のタブへ「ログイン状態が無効になった」と知らせるのに、消したセッションの `Mark` が要るから。
- `SecretHasher` は、計算の前に「枠」を取らせる。メモリを大量に使う計算の同時実行数を制限し、その枠の中でレート制限を判定する必要があるから。

最後の例は、セキュリティ上の必要が境界の形を決めた好例です([レート制限](../04-security/04-rate-limiting.md))。

### 出力ポートにしなかったもの

何にでもポートを置くわけではありません。乱数の取得は、出力ポートを介さずユースケースで直接行っています。

[`server/internal/usecase/common.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/common.go#L26-L34)(L26〜L34)

```go
// 乱数の取得。暗号に使える乱数(標準ライブラリの crypto/rand)から作る。
// 出力ポートにしないのは、差し替える実装が、テストを含めて、ないためである。
// crypto/rand の Read は、失敗を返さない(取得できない場合は、プロセスを止める)。

func newCredential() domain.Credential {
	var entropy [32]byte
	_, _ = rand.Read(entropy[:])
	return domain.NewCredential(entropy)
}
```

時刻はポートではなく、関数 `now func() time.Time` として受け取ります。メソッドが1つだけの依存なら、関数で足りるからです。

## 2つのポートにまたがる「届ける口」

少し難しい箇所に進みます。リアルタイム配信では、**外側から内側へ渡した口を、内側がさらに別の外側へ渡す**必要があります。

- WebSocket の接続を持っているのは、入力側の `httpapi`。
- 「誰がどこに接続しているか」の一覧を持つのは、出力側の `memdelivery`。
- 2つは互いを `import` できない。

そこで、届ける口のインターフェイスが両方の境界に1つずつあります。

| 口 | 定義 | 受け取る型 | 実装 |
|---|---|---|---|
| `inport.DeliverySink` | 入力ポート | `inport.MessageOutput` | `httpapi` の `streamSink` |
| `outport.MessageSink` | 出力ポート | `domain.Message` | `usecase` の `sessionSink` |

```mermaid
flowchart LR
  subgraph O["memdelivery(出力側)"]
    R["Registry"]
  end
  subgraph U["usecase"]
    SS["sessionSink<br/>ドメインの型を変換し、<br/>見せてよいか確認する"]
  end
  subgraph I["httpapi(入力側)"]
    ST["streamSink<br/>待ち行列 → WebSocket"]
  end
  R -->|"outport.MessageSink<br/>Deliver(domain.Message)"| SS
  SS -->|"inport.DeliverySink<br/>Deliver(MessageOutput)"| ST
```

重複しているように見えますが、間にユースケースが入ることで、**届ける直前に認可と変換を行う場所**ができます。有効期限が切れたセッションへは届けない、という規則もここにあります。実装は [処理を追いかける](09-walkthroughs.md) で追います。

## 空のデータ構造という割り切り

[`server/internal/usecase/inport/inport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/inport/inport.go#L144-L145)(L144〜L145)

```go
// SweepInput は、定期的な処理の入力。項目を持たない。口のメソッドに、入力ポートの型を含めるために置く(ADR-0003)。
type SweepInput struct{}
```

項目のない `SweepInput` は、「入力ポートのメソッドには入力ポートの型を含める」という規則を満たすためだけに存在します。規則を機械的に適用した結果として生じた、純粋なコストです。プロジェクトはこれを隠さず、観察記録に残しています。構造の規則を決めるときは、こうした副産物が出ることも織り込む必要があります。

## まとめ

- ポートは内側が定義する契約。シグネチャに加え、コメントに書かれた約束までが契約である。
- 入力ポートは、素の値を受け取り、見せてよいものだけを返す。
- 出力ポートは、業務の言葉で「何をしてほしいか」を書く。技術の名前を出さない。
- 必要な境界にだけ置く。差し替える見込みのないものにポートは要らない。

次は、この2つの間で働く手順です。→ [5. ユースケース](05-usecase.md)
