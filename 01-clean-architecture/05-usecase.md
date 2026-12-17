# 5. ユースケース

パッケージ: [`server/internal/usecase`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/24e8fc1/server/internal/usecase)

ユースケースは「利用者が1つの操作を行ったとき、何を、どの順で行うか」を書く層です。このプロジェクトで最も読み応えのある場所です。

## 形: 1操作 = 1つの型

すべてのユースケースが同じ形をしています。

[`server/internal/usecase/send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/send_message.go#L14-L30)(L14〜L30)

```go
// SendMessage は、メッセージを送る(UC-09)。
type SendMessage struct {
	sessions outport.SessionStore
	events   outport.EventRecorder
	users    outport.UserDirectory
	store    outport.MessageStore
	delivery outport.DeliveryRegistry
	now      func() time.Time
}

var _ inport.SendMessage = (*SendMessage)(nil)

// NewSendMessage は、SendMessage を作る。
func NewSendMessage(sessions outport.SessionStore, events outport.EventRecorder, users outport.UserDirectory,
	store outport.MessageStore, delivery outport.DeliveryRegistry, now func() time.Time) *SendMessage {
	return &SendMessage{sessions: sessions, events: events, users: users, store: store, delivery: delivery, now: now}
}
```

- 必要な出力ポートだけをフィールドに持つ。フィールドを見れば、この操作が外の何に触れるのかが分かる。
- コンストラクターですべてを受け取る(コンストラクターインジェクション)。自分では何も生成しない。
- `var _ inport.SendMessage = (*SendMessage)(nil)` で、入力ポートを実装していることをコンパイル時に確かめる。

| 型 | 操作 | ファイル |
|---|---|---|
| `RequestRegistration` / `CheckRegistration` / `CompleteRegistration` | 登録 | [`registration.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/registration.go) |
| `Login` / `Logout` / `CurrentSession` | ログイン状態 | [`session.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session.go) |
| `FindPartner` | 相手の特定 | [`find_partner.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/find_partner.go) |
| `SendMessage` | 送信 | [`send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/send_message.go) |
| `ReadHistory` | 履歴 | [`read_history.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/read_history.go) |
| `Subscribe` | 配信を受け始める | [`subscribe.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/subscribe.go) |
| `Sweep` | 期限切れの掃除 | [`sweep.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/sweep.go) |

## 判定の順序は、仕様である

`SendMessage.Execute` の本体です。番号付きのコメントが、そのまま手順書になっています。

[`server/internal/usecase/send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/send_message.go#L35-L95)(L35〜L95)

```go
func (uc *SendMessage) Execute(ctx context.Context, in inport.SendMessageInput) (inport.MessageOutput, error) {
	// 1. 操作している利用者を決める。
	session, _, err := resolveSession(ctx, uc.sessions, uc.events, uc.now(), in.Caller)
	if err != nil {
		return inport.MessageOutput{}, err
	}
	actor := session.User

	// 2. 送信の識別子の形式を検証する。
	sendID, err := domain.NewSendID(in.SendID)
	if err != nil {
		if errors.Is(err, domain.ErrSendIDInvalid) {
			return inport.MessageOutput{}, rejected(inport.ReasonSendID)
		}
		return inport.MessageOutput{}, fmt.Errorf("送信の識別子を検証できなかった: %w", err)
	}

	// 3. 同じ送信を、既に保管していれば、そのメッセージを返す。相手と本文は、検証しない。配信も、行わない。
	existing, found, err := uc.store.FindBySend(ctx, actor.ID, sendID)
	if err != nil {
		return inport.MessageOutput{}, fmt.Errorf("同じ送信を、保管しているかを確かめられなかった: %w", err)
	}
	if found {
		return uc.outputFor(existing, actor.ID)
	}

	// 4. 会話を決める。
	pair, err := resolveConversation(ctx, uc.users, actor, in.PartnerID)
	if err != nil {
		return inport.MessageOutput{}, err
	}

	// 5. 本文を検証する。
	body, err := domain.NewBody(in.Body)
	if err != nil {
		switch {
		case errors.Is(err, domain.ErrBodyInvalidChar):
			return inport.MessageOutput{}, rejected(inport.ReasonBodyInvalidChar)
		case errors.Is(err, domain.ErrBodyEmpty):
			return inport.MessageOutput{}, rejected(inport.ReasonBodyEmpty)
		case errors.Is(err, domain.ErrBodyTooLong):
			return inport.MessageOutput{}, rejected(inport.ReasonBodyTooLong)
		}
		return inport.MessageOutput{}, fmt.Errorf("本文を検証できなかった: %w", err)
	}

	// 6. 保管する。失敗した場合は、完了を返さず、配信を行わない(WS-27)。
	msg, created, err := uc.store.Save(ctx, domain.Draft{Pair: pair, Sender: actor.ID, Body: body, SendID: sendID})
	if err != nil {
		return inport.MessageOutput{}, fmt.Errorf("メッセージを保管できなかった: %w", err)
	}

	// 7. 新たに保管した場合に、会話の2人を宛先として、配信する。ほかの利用者を、宛先に含めない(WS-31)。
	//    送信者を含めるのは、送信者の、ほかの端末に届けるためである(WS-D5)。
	if created {
		uc.delivery.Deliver([]domain.UserID{msg.Pair.Low(), msg.Pair.High()}, msg)
	}

	// 8. 送信者から見た形で返す。
	return uc.outputFor(msg, actor.ID)
}
```

順序の1つ1つに理由があります。

| 順序 | 理由 | 逆にすると |
|---|---|---|
| 1 ログイン状態 → それ以外 | 未ログインの人に、ほかの判定結果を一切見せない | 相手が存在するかどうかを、未ログインで調べられる |
| 3 再送の判定 → 4, 5 の検証 | 送信済みの再送には、無条件で「完了」を返す | 1回目の送信後に相手がいなくなると、成功した送信の再送が「相手がいない」で失敗する |
| 6 保管 → 7 配信 | 保管できていないものを届けない | 相手には見えたのに、履歴に残らないメッセージが生じる |
| 7 `created` のときだけ配信 | 再送で二重に届けない | 同じメッセージが相手に何度も届く |

この順序は、テスト `TestSendMessage_Rejections` が「相手は、本文より先」のようなケース名で固定しています。順序を入れ替えるとテストが落ちます。

### 重複判定が2回ある理由

手順3で再送を調べているのに、手順6の `Save` も `created` を返します。冗長に見えますが、役割が違います。

- 手順3は**通常の再送**のため。後の検証を飛ばして、すぐに結果を返す。
- 手順6は**同時に届いた再送**のため。2つの要求がどちらも手順3を「なし」で通過しても、DB の一意制約が片方だけを通す。

「先に調べてから書く」だけでは同時実行に耐えられない、という一般的な問題への答えです([トランザクションと同時実行](../03-database/03-transactions.md))。

## 認証と認可は、ユースケースで行う

多くの Web アプリでは、認証をミドルウェアで済ませます。このプロジェクトは、ログイン状態の判定もユースケースの手順にしました。共通の関数 `resolveSession` を、必要な操作が最初に呼びます。

[`server/internal/usecase/common.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/common.go#L48-L71)(L48〜L71)

```go
// resolveSession は、呼び出した側から、ログイン状態と、操作している利用者を決める(WS-D7、RL-25)。
//
// 資格がない場合、変換した値で引けない場合、有効期限を過ぎている場合、見分ける値が合わない場合は、
// 拒否の出来事を記録して、同じ理由で拒否する。4つの場合を、区別しない。
// 見分ける値が合わない場合に、ログイン状態を消さない。後の利用者のものであるためである(RL-38)。
// 引けなかった場合は、処理の失敗とし、呼び出した側は、操作を行わない(RL-31)。
func resolveSession(ctx context.Context, sessions outport.SessionStore, events outport.EventRecorder, at time.Time, caller inport.Caller) (domain.Session, domain.CredentialDigest, error) {
	reject := func() (domain.Session, domain.CredentialDigest, error) {
		events.Record(ctx, outport.Event{Kind: outport.EventSessionRejected, Source: caller.Source})
		return domain.Session{}, domain.CredentialDigest{}, rejected(inport.ReasonSessionInvalid)
	}
	if caller.Credential == "" {
		return reject()
	}
	digest := domain.PresentedCredential(caller.Credential).Digest()
	session, found, err := sessions.Find(ctx, digest)
	if err != nil {
		return domain.Session{}, domain.CredentialDigest{}, fmt.Errorf("ログイン状態を引けなかった: %w", err)
	}
	if !found || !session.ValidAt(at) || string(session.Mark) != caller.SessionMark {
		return reject()
	}
	return session, digest, nil
}
```

なぜでしょうか。

- 「資格の有効期限が切れていたら拒否する」「タブの見分ける値が違ったら拒否する」は業務の規則であって、HTTP の都合ではない。
- HTTP 以外の入口(WebSocket、将来の別の入口)でも、同じ規則が同じコードで働く。
- 通信なしでテストできる。

代償は、新しいユースケースで呼び忘れる危険です。ミドルウェアなら「既定で保護」にできますが、この形では各自が呼ぶ必要があります。このプロジェクトは、ログイン状態なしの要求が拒否されることを、操作を列挙したテスト(`TestOperationsRequireSession`)で確かめています。

### 認可は「引けないこと」で表す

履歴の取得には、「この会話の参加者か」を調べる `if` がありません。

[`server/internal/usecase/read_history.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/read_history.go#L36-L60)(L36〜L60)

```go
func (uc *ReadHistory) Execute(ctx context.Context, in inport.ReadHistoryInput) ([]inport.MessageOutput, error) {
	session, _, err := resolveSession(ctx, uc.sessions, uc.events, uc.now(), in.Caller)
	if err != nil {
		return nil, err
	}
	actor := session.User
	pair, err := resolveConversation(ctx, uc.users, actor, in.PartnerID)
	if err != nil {
		return nil, err
	}
	msgs, err := uc.store.Latest(ctx, pair, historyLimit)
	if err != nil {
		return nil, fmt.Errorf("履歴を取得できなかった: %w", err)
	}
	outs := make([]inport.MessageOutput, 0, len(msgs))
	for _, msg := range msgs {
		out, ok := toMessageOutput(msg, actor.ID)
		if !ok {
			// 保管が、操作している利用者を含まない会話のメッセージを返した。渡さずに、失敗とする(WS-30)。
			return nil, errors.New("取得したメッセージの会話に、操作している利用者が含まれていない")
		}
		outs = append(outs, out)
	}
	return outs, nil
}
```

会話は「操作している利用者と、指定された相手」の組から**計算**されます。会話の ID を受け取らないので、他人の会話を指定する方法が、そもそも存在しません。確認を忘れる余地のない設計です。

それでも、ループの中で念のため確認しています(`toMessageOutput` の `ok`)。保管アダプターの不具合で他人の会話のメッセージが返ってきた場合に、渡さずに失敗させるためです。

## ドメインのエラーを、アプリの拒否に翻訳する

ハンドラーは `domain` を `import` できないので、`domain.ErrBodyEmpty` を判別できません。ユースケースが `inport.ReasonBodyEmpty` に翻訳します(上の手順5)。

翻訳の場所は、**情報を絞る場所**にもなります。

```go
// find_partner.go より
handle, err := domain.NewHandle(in.Handle)
if err != nil {
	return inport.ProfileOutput{}, rejected(inport.ReasonPartnerNotFound)
}
```

「識別名の形式が正しくない」は、検索の文脈では「見つからない」と同じ理由で返されます。ドメインのエラーは技術的に正確に、アプリの応答は利用者に見せるべき形に。この変換を行えるのは、文脈を知っているユースケースだけです。

逆に、翻訳できないエラーは `fmt.Errorf("…: %w", err)` で包んで、処理の失敗として返します。「拒否でないものはすべて処理の失敗」という単純な約束のおかげで、未知のエラーは自動的に安全な側(500、内容は見せない)へ倒れます。

## 時刻の扱い

[`server/internal/usecase/session.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session.go#L37-L39)(L37〜L39)

```go
func (uc *Login) Execute(ctx context.Context, in inport.LoginInput) (inport.LoginOutput, error) {
	at := uc.now()
	perSource := domain.RateKey{Limit: domain.LimitLoginFailurePerSource, Unit: in.Source}
```

操作の最初に1度だけ時刻を取り、以後の判定はすべてその値で行います。途中で何度も `time.Now()` を呼ぶと、1つの操作の中で「まだ有効」と「もう期限切れ」が混在しかねません。出力ポートにも、時刻を引数で渡します。

`now` は関数として外から受け取ります。テストでは進められる時計を渡し、「14日後」「24時間後」を一瞬で再現します。

## 案内の言語を決める: 規則はどこに置くべきか

登録の申し込みの冒頭に、小さいながら示唆に富むコードがあります。

[`server/internal/usecase/registration.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/registration.go#L36-L43)(L36〜L43)

```go
func (uc *RequestRegistration) Execute(ctx context.Context, in inport.RequestRegistrationInput) error {
	at := uc.now()

	// 案内の言語は、添えられた表示言語とする。対応する言語でない場合と、ない場合は、英語とする(ML-D3)。拒否しない。
	language, ok := domain.ParseLanguage(in.Language)
	if !ok {
		language = domain.LanguageEnglish
	}
```

「対応していない言語なら英語にする」を置ける場所は、4つありました。[ADR-0018](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0018-guidance-language.md) の検討をまとめると次のようになります。

| 置き場所 | 採らなかった理由 |
|---|---|
| ハンドラー | 規則が通信の層に入る |
| ドメインの `ParseLanguage` | 英語にするのは「案内を送る」という操作の規則で、言語という概念の規則ではない。一致しなかった事実も隠れる |
| 案内アダプター | 送る手段(ファイル、メール)ごとに同じ規則を書くことになる |
| **ユースケース**(採用) | — |

「どの層でも書けるが、どこに書くのが正しいか」を考える練習になります。

## 外から呼ばれる操作だけがユースケースではない

`Sweep` は、期限切れのセッションや申し込みを消す定期処理です。

[`server/internal/usecase/sweep.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/sweep.go#L32-L57)(L32〜L57)

```go
// Execute は、期限を過ぎたログイン状態を消して、結び付いた口へ知らせ、期限を過ぎた申し込みと、期間を過ぎた、数えるための値を消す。
//
// 1つが失敗しても、残りを行い、最初の失敗を返す。
func (uc *Sweep) Execute(ctx context.Context, _ inport.SweepInput) error {
	at := uc.now()
	var first error
	keep := func(err error) {
		if first == nil {
			first = err
		}
	}

	expired, err := uc.sessions.DeleteExpired(ctx, at)
	if err != nil {
		keep(fmt.Errorf("期限を過ぎたログイン状態を、消せなかった: %w", err))
	} else if len(expired) > 0 {
		uc.delivery.Invalidate(expired)
	}
	if err := uc.applications.DeleteExpired(ctx, at); err != nil {
		keep(fmt.Errorf("期限を過ぎた申し込みを、消せなかった: %w", err))
	}
	if err := uc.limiter.Purge(ctx, at); err != nil {
		keep(fmt.Errorf("期間を過ぎた、数えるための値を、消せなかった: %w", err))
	}
	return first
}
```

「期限から1時間以内に消す」「期限が切れたら、開いているタブに知らせる」は業務の規則です。だから、タイマーを持つアダプターやSQL の中ではなく、ユースケースに置かれました。1分ごとに呼ぶ役目だけを `interval` アダプターが担います。

エラー処理の方針も、ほかと違います。送信は1つ失敗したら先へ進みませんが、掃除は1つ失敗しても残りを続けます。失敗の扱い方もまた、手順の一部だと分かります。

## 大きなユースケースを読む: Login

[`Login.Execute`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session.go#L37-L134) は約100行あり、最も複雑です。手順の骨格は次の通りです。

```mermaid
flowchart TD
  A["連絡先の形式・秘密の長さ"] -->|"正しくない"| A2["送信元ごとにだけ数えて拒否"]
  A -->|"正しい"| B["計算の枠を得る"]
  B --> C{"レート制限に<br/>達しているか"}
  C -->|"達している"| X["拒否"]
  C -->|"いない"| D["アカウントを引く"]
  D -->|"ある"| E["照合"]
  D -->|"ない"| E2["同じ量の計算をして捨てる"]
  E -->|"不一致"| F["失敗を数える → 記録 → 拒否 → 枠を返す"]
  E2 --> F
  E -->|"一致"| G["枠を返す"]
  G --> H["連絡先ごとの数を消す"]
  H --> I["同じブラウザの前のセッションを無効にする"]
  I --> J["新しいセッションを作る"]
```

セキュリティのための判断が詰まっていますが、HTTP も SQL も Argon2 の詳細も出てきません。出力ポートの後ろに隠れているからです。それぞれの判断の理由は、[パスワードの保管](../04-security/01-password-hashing.md)、[セッション](../04-security/02-sessions.md)、[レート制限](../04-security/04-rate-limiting.md) で説明します。

「前のセッションを消してから新しいものを作る」順序にも意図があります。途中で失敗したときに、セッションが余分に**残る**のではなく、**減る**側に倒すためです。

## ユースケースで気を付けること

- **ユースケースから別のユースケースを呼ばない。** 共通の手順は `common.go` の非公開関数に括り出しています。呼び合うと、記録やレート制限が二重に働きかねません。
- **共通化を急がない。** `resolveSession` は5つの操作で使われるから関数になっています。1か所でしか使わない手順は、そのまま書かれています。
- **トランザクションを意識させない。** 「申し込みを消して利用者を作る」を1つの操作 `Register` として出力ポートに置き、トランザクションの境界はアダプターの中に隠しています。

## 確認してみよう

1. `SendMessage` の手順5(本文の検証)を手順3の前に移すと、どんな場面で利用者が困りますか。
2. 配信(手順7)の失敗を、送信の失敗として返さないのはなぜですか。`DeliveryRegistry.Deliver` の戻り値を見て考えてください。

<details>
<summary>考え方の例</summary>

1. 仕様は「同じ送信の識別子なら、本文や相手が違っていても完了を返す」と決めています。検証を先にすると、たとえば上限の規則が変わった後の再送が拒否され、実際には保管済みのメッセージに「送信できませんでした」と表示されます。
2. `Deliver` は戻り値を持ちません。保管が済んだ時点で送信は完了しており、届かなかった相手も会話を開けば履歴で読めるからです。ここでエラーを返すと、利用者は保管済みのメッセージを送り直すことになります。

</details>

次は外側です。→ [6. 入力側アダプター](06-inbound-adapters.md)
