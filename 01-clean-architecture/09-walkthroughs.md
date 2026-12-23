# 9. 処理を追いかける

これまで層ごとに見てきたものを、処理の流れに沿ってつなぎます。エディターでコードを開きながら読むのがおすすめです。

## その1: メッセージを送る

アリスがボブに「こんにちは」と送ります。

```mermaid
sequenceDiagram
  participant B as ブラウザ(アリス)
  participant H as httpapi
  participant U as usecase.SendMessage
  participant D as domain
  participant S as sqlstore
  participant L as memratelimit
  participant R as memdelivery
  B->>H: POST /api/partners/{ボブのID}/messages
  H->>H: Host と Origin の確認、JSON を読む
  H->>U: Execute(SendMessageInput)
  U->>S: Sessions.Find(資格のハッシュ)
  S-->>U: ログイン状態(アリス)
  U->>D: NewSendID(sendId)
  U->>S: Messages.FindBySend(アリス, sendId)
  S-->>U: なし
  U->>L: Take(アリスの送信の上限)
  L-->>U: 達していない
  U->>D: NewPair(アリス, ボブ)
  U->>S: Users.Find(ボブ)
  U->>D: NewBody("こんにちは")
  U->>S: Messages.Save(Draft)
  S-->>U: Message(position 12), created=true
  U->>R: Deliver([アリス, ボブ], Message)
  Note over R: 配信はその3で追う
  U-->>H: MessageOutput
  H-->>B: 200 {"message": …}
```

### データの形の変化

同じメッセージが、境界を越えるたびに姿を変えます。

| 場所 | 型 | 表すもの |
|---|---|---|
| ネットワーク | `{"sendId":"…","body":"こんにちは"}` | JSON |
| ハンドラー → ユースケース | `inport.SendMessageInput` | 未検証の材料(すべて `string`) |
| ユースケースの中 | `domain.Pair`、`domain.Body`、`domain.SendID` | 検証済みの値 |
| ユースケース → 保管 | `domain.Draft` | 保管前のメッセージ |
| 保管 → ユースケース | `domain.Message` | 位置と日時が決まったメッセージ |
| ユースケース → ハンドラー | `inport.MessageOutput` | アリスから見た結果 |
| ネットワーク | `{"message":{"partnerId":"…","position":12,…}}` | JSON |

「変換ばかりで無駄だ」と感じたら、それぞれの変換が何を**足し**、何を**落として**いるかを見てください。`SendMessageInput` から `Draft` の間で「検証済み」という性質が加わります。`Message` から `MessageOutput` の間では「誰から見た形か」が加わり、相手には見せない `SendID` が落ちます([`toMessageOutput`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/common.go#L121-L141))。

### どこで失敗すると、どうなるか

| 失敗する場所 | 利用者に見えるもの | 保管 | 配信 |
|---|---|---|---|
| Host が違う | 403 | されない | されない |
| セッションが期限切れ | 401。ログイン画面に替わる | されない | されない |
| 1分間に60回を超えて送った | 429 `rate_limited` | されない | されない |
| 本文が空 | 422 `body_empty` | されない | されない |
| `Save` で DB エラー | 500。「送信できませんでした」 | 取り消される | されない |
| 応答がブラウザに届かない | 「送信できませんでした」→ 送り直す | **されている** | **されている** |

最後の行が厄介です。サーバーは成功しているのに、ブラウザには分かりません。送り直しが二重のメッセージにならないのは、`sendId` が同じだからです。手順3の `FindBySend` が最初のメッセージを見つけ、検証も配信もせずに同じ結果を返します。上限の判定(`Take`)が `FindBySend` の後にあるのも、同じ理由です。送り直しは回数に数えず、上限に達していても完了を返します。

## その2: ログインする

```mermaid
sequenceDiagram
  participant B as ブラウザ
  participant H as httpapi
  participant U as usecase.Login
  participant A as argon2hasher
  participant L as memratelimit
  participant S as sqlstore
  participant R as memdelivery
  B->>H: POST /api/session/login
  H->>U: Execute(LoginInput)
  U->>A: Acquire(計算の枠を待つ)
  U->>L: Check(連絡先ごと、送信元ごと)
  U->>S: Accounts.FindByContact
  U->>A: slot.Verify(秘密, ハッシュ)
  U->>A: slot.Release
  U->>L: Reset(連絡先ごと)
  U->>S: Sessions.Delete(前の資格)
  U->>R: Invalidate(前の利用者, 前のセッション, 状態の変わり方)
  Note over U,R: 前の利用者がオフラインになれば、会話の相手へ届ける(その4)
  U->>S: Sessions.Create(新しい資格のハッシュ)
  U-->>H: LoginOutput(資格、期限、プロフィール)
  H-->>B: Set-Cookie: chat_session=…(本文に資格は含めない)
```

層の分担が鮮やかに出ているのは、最後の2行です。

- ユースケースは「新しい資格」を返す。それをどう届けるかは知らない。
- ハンドラーは、資格を `HttpOnly` の Cookie に入れ、応答の本体には入れない。

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L175-L185)(L175〜L185)

```go
// Cookie の属性(ADR-0013「Cookie の属性」)。HttpOnly と SameSite=Strict を付け、Domain を付けない。
// 期限を、ログイン状態の有効期限に合わせる。Secure と、名前の接頭辞は、設置環境を扱うスライスで加える(SEC-2)。
http.SetCookie(w, &http.Cookie{
	Name:     sessionCookieName,
	Value:    out.Credential,
	Path:     "/",
	Expires:  out.ExpiresAt.UTC(),
	HttpOnly: true,
	SameSite: http.SameSiteStrictMode,
})
writeJSON(w, http.StatusOK, sessionResponse{Session: toSessionJSON(out.Session)})
```

「資格を JavaScript から読めないようにする」はブラウザという技術の話なので、ハンドラーの責務です。「ログインのたびに新しい資格を作る」「前のセッションを無効にする」は業務の規則なので、ユースケースの責務です。

## その3: 配信を受け取る

構造が複雑で、学びの多い流れです。準備と配信の2段階に分けて追います。

### 準備: 口を登録する

ボブのブラウザが WebSocket を開きます。

```mermaid
sequenceDiagram
  participant B as ブラウザ(ボブ)
  participant H as httpapi.handleStream
  participant U as usecase.Subscribe
  participant R as memdelivery
  B->>H: GET /api/stream?mark=…
  H->>H: streamSink(待ち行列つき)を作る
  H->>U: Execute(SubscribeInput, streamSink)
  U->>U: セッションを確かめる → ボブ
  U->>U: streamSink を sessionSink で包む
  U->>R: Register(ボブ, セッション, sessionSink, 状態の変わり方)
  R-->>U: 解除する関数、ボブの状態、変化があったか
  Note over U,R: ボブがオンラインになれば、会話の相手へ届ける(その4)
  U->>U: セッションをもう一度確かめる
  U-->>H: 登録を解除する関数
  H-->>B: WebSocket の接続を受け付ける
  H->>H: 待ち行列を読み続ける
```

[`server/internal/usecase/subscribe.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/subscribe.go#L34-L65)(L34〜L65)

```go
// Execute は、sink を、操作している利用者と、ログイン状態に結び付けて、配信の宛先として登録し、登録を解除する関数を返す。
//
// 登録で、利用者は、オンラインになり、解除で、ほかに登録がなければ、猶予が始まる(PS-D1、PS-D2)。
func (uc *Subscribe) Execute(ctx context.Context, in inport.SubscribeInput, sink inport.DeliverySink) (func(), error) {
	at := uc.now()
	session, digest, err := resolveSession(ctx, uc.sessions, uc.events, at, in.Caller)
	if err != nil {
		return nil, err
	}
	user := session.User.ID
	unregister, after, changed := uc.delivery.Register(user, session.Mark,
		&sessionSink{viewer: user, expiresAt: session.ExpiresAt, now: uc.now, sink: sink}, joinedStep(session, at))
	uc.presence.announce(ctx, user, after, changed)
	// 解除は、登録より後の時点で行うため、時刻を、取り直す。
	leave := func(stepAt func(domain.SessionMark, time.Time) outport.PresenceStep) {
		after, changed := unregister(stepAt(session.Mark, uc.now()))
		uc.presence.announce(ctx, user, after, changed)
	}

	// 登録の後に、もう一度、ログイン状態を引く。決定と、登録の間に、無効にされた場合に、口が残らないようにするためである(RL-18)。
	_, found, err := uc.sessions.Find(ctx, digest)
	if err != nil {
		leave(leftStep)
		return nil, fmt.Errorf("ログイン状態を、確かめ直せなかった: %w", err)
	}
	if !found {
		leave(sessionEndedStep)
		uc.events.Record(ctx, outport.Event{Kind: outport.EventSessionRejected, Source: in.Caller.Source})
		return nil, rejected(inport.ReasonSessionInvalid)
	}
	return func() { leave(leftStep) }, nil
}
```

登録の**後に**もう一度セッションを引いているのはなぜでしょう。最初の確認と登録の間に、別のタブでログアウトされる可能性があるからです。その場合、無効化の知らせは「まだ登録されていない口」には届きません。登録してから確かめ直せば、この隙間は塞がります。このテストは、偽の実装で「確認の直後に無効化が起きる」状況を作って確かめています。

登録は、プレゼンスの出来事でもあります。`Register` に渡している `joinedStep(session, at)` は「接続が1つ増えた」という状態の変わり方で、返ってきた `changed` が真なら、ボブがオフラインからオンラインに変わったということです。`announce` が、それを会話の相手へ届けます。解除のときも同じ形で、理由によって渡す変わり方を選んでいます。接続が閉じただけなら `leftStep`(猶予を置く)、ログイン状態が無効になっていたなら `sessionEndedStep`(猶予を置かない)です。

もう1つ、図の順序に約束が隠れています。ハンドラーは、`Subscribe` で登録を済ませて**から**、WebSocket の接続を受け付けます。タブは、接続が成り立った後で、一覧と履歴を取得して画面を合わせます。登録より後に保管されたメッセージは配信で届き、それより前のものは取得に含まれるので、どちらにも入らないメッセージが生じません。逆の順にすると、切断から復帰したときにメッセージが欠けます。クライアントの手順が、サーバーの数行の順序に依っているわけです。この依存は機械的に検査できないので、レビューで確かめる事項になっています([ADR-0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md)「帰結」)。

### 配信: 口を逆にたどる

```mermaid
sequenceDiagram
  participant U as usecase.SendMessage
  participant R as memdelivery
  participant SS as usecase.sessionSink
  participant ST as httpapi.streamSink
  participant G as handleStream のループ
  participant B as ブラウザ(ボブ)
  U->>R: Deliver([アリス, ボブ], domain.Message)
  R->>SS: Deliver(domain.Message)
  SS->>SS: 有効期限と、会話の参加者かを確かめる
  SS->>ST: Deliver(inport.MessageOutput)
  ST->>ST: 待ち行列に入れる(待たない)
  Note over U,ST: ここまでが送信者の要求の中
  G->>ST: 待ち行列から取り出す
  G->>B: JSON にして書き込む
```

[`server/internal/usecase/subscribe.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/subscribe.go#L67-L110)(L67〜L110)

```go
// sessionSink は、ハンドラーの口(inport.DeliverySink)を、出力ポートの口(outport.MessageSink)に包む。
// 端末へ届ける口の、2つの境界をつなぐ変換である(ADR-0007、ADR-0013)。
type sessionSink struct {
	viewer    domain.UserID // 登録した利用者
	expiresAt time.Time     // 登録したログイン状態の、有効期限
	now       func() time.Time
	sink      inport.DeliverySink
	notified  sync.Once // 知らせは、1度だけ渡す
}

var _ outport.MessageSink = (*sessionSink)(nil)

// Deliver は、メッセージを、登録した利用者から見た形に変換して、ハンドラーの口へ渡す。
//
// 有効期限を過ぎていれば、メッセージを渡さず、無効になったことを知らせる。配信は、期限の時点で止まる(RL-18)。
// メッセージの会話の2人に、登録した利用者が含まれない場合は、何もしない(AC-6)。
// 宛先の絞り込みは、SendMessage が行う。ここでの確認は、届ける時点の、最後の確認である(R-4)。
func (s *sessionSink) Deliver(msg domain.Message) {
	if !s.now().Before(s.expiresAt) {
		s.SessionInvalidated()
		return
	}
	out, ok := toMessageOutput(msg, s.viewer)
	if !ok {
		return
	}
	s.sink.Deliver(out)
}

// DeliverPresence は、プレゼンスの変化を、ハンドラーの口へ渡す。有効期限の扱いは、Deliver と同じである(PS-14)。
//
// 見せてよい相手かどうかは、宛先を引く時点で判定している(presenceAnnouncer)。口は、呼び出した側を待たせないため、引き直さない。
func (s *sessionSink) DeliverPresence(p domain.UserPresence) {
	if !s.now().Before(s.expiresAt) {
		s.SessionInvalidated()
		return
	}
	s.sink.DeliverPresence(toPresenceOutput(p))
}

// SessionInvalidated は、ログイン状態が無効になったことを、ハンドラーの口へ知らせる。
func (s *sessionSink) SessionInvalidated() {
	s.notified.Do(func() { s.sink.Notify(inport.NoticeSessionInvalidated) })
}
```

実行時の呼び出しが `usecase → memdelivery → usecase → httpapi` と、境界を3回越えています。それでも `import` の向きは一度も破れていません。`memdelivery` は `sessionSink` を知らず `outport.MessageSink` だけを知り、ユースケースは `streamSink` を知らず `inport.DeliverySink` だけを知っています。

もっと単純に、`memdelivery` が WebSocket の接続を直接持つ設計も考えられます。採らなかった理由を、[ADR-0007](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0007-delivery-registry.md) は3つ挙げています。

1. 何を誰に見せるかの判断が、ユースケースから漏れる。
2. メッセージを JSON にする記述が、履歴の応答(ハンドラー)と配信(アダプター)の2か所に分かれる。
3. 接続を持たせるには、ユースケースと出力ポートに通信ライブラリの型を通す必要がある。

### 送信者を待たせない設計

待ち行列(Go のチャネル)が間にあるので、ボブの回線がどれほど遅くても、アリスへの応答は遅れません。

| 区間 | 実行するゴルーチン | 待つか |
|---|---|---|
| `SendMessage` 〜 `streamSink.Deliver` | アリスの要求を処理するもの | 待たない |
| 待ち行列 〜 ブラウザへの書き込み | ボブの接続ごとのもの | 最大10秒待つ |

待ち行列が64件でいっぱいになったら、そのタブへの配信をやめて接続を閉じます。メッセージは保管済みです。タブは切断として扱い、つなぎ直した後の取得で、届かなかった分を合わせます。

## その4: オフラインになる

最後は、ブラウザの要求**ではないもの**から始まる流れです。ボブがタブを閉じ、30秒後に、アリスの画面でボブがオフラインに変わります。

```mermaid
sequenceDiagram
  participant H as httpapi.handleStream
  participant U as usecase.Subscribe
  participant R as memdelivery
  participant D as domain.Presence
  participant I as interval
  participant A as usecase.AdvancePresence
  participant S as sqlstore
  participant B as ブラウザ(アリス)
  Note over H: ボブのタブが閉じる
  H->>U: 登録を解除する関数を呼ぶ
  U->>R: 解除(leftStep)
  R->>D: Left(セッション, 時刻)
  D-->>R: 猶予を始めた状態、変化なし
  Note over R,I: 30秒が過ぎる。この間、誰にも何も届かない
  I->>A: Execute(1秒ごと)
  A->>R: AdvancePresence(elapsedStep(今の時刻))
  R->>D: Elapsed(時刻)
  D-->>R: オフラインの状態、変化あり
  R-->>A: 変化があった利用者(ボブ)と状態
  A->>S: Conversations.Partners(ボブ)
  S-->>A: [アリス, …]
  A->>R: DeliverPresence([アリス, …], ボブの状態)
  Note over R,B: この先は、その3の配信と同じ道を通る
  R-->>B: {"type":"presence", …}
```

[`server/internal/usecase/advance_presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/advance_presence.go#L28-L35)(L28〜L35)

```go
// Execute は、猶予が終わった利用者と、登録が、有効期限の到来で、なくなった利用者を、オフラインにして、届ける(PS-D2、PS-D3)。
//
// 1人の変化を届けられなくても、残りを届ける。
func (uc *AdvancePresence) Execute(ctx context.Context, _ inport.AdvancePresenceInput) {
	for user, after := range uc.delivery.AdvancePresence(elapsedStep(uc.now())) {
		uc.presence.announce(ctx, user, after, true)
	}
}
```

ユースケースは数行ですが、それぞれの部品が何を**知らないか**を確かめると、層の分担が見えてきます。

| 部品 | していること | 知らないこと |
|---|---|---|
| `interval` | 1秒ごとに口を呼ぶ | 猶予が30秒であること。何が変わるか |
| `AdvancePresence` | 今の時刻を入れた変わり方を渡し、変化を届ける | 誰が猶予の間か。状態の中身 |
| `memdelivery` | ロックの中で、全員の状態に関数を当てて置き換える | 時刻。オンラインかどうかの規則 |
| `domain.Presence` | 時刻を受け取り、次の状態を返す | 誰の状態か。誰に届けるか。今が何時か |

「30秒」を知っているのは、ドメインの定数 `PresenceGrace` だけです。だから、猶予のちょうどの境界は、時刻を引数で渡すだけのドメインのテストで確かめられます。

届ける相手を決めているのは、共通の手順 [`announce`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/presence.go#L46-L69) です。ボブの状態を受け取れるのは、その時点でボブと会話が成立している利用者だけで、これは「誰に何を見せてよいか」の判断なので、ユースケースにあります。相手を引けなかった場合は、失敗を返さず、記録だけを残します。同じ手順を、ログイン、ログアウト、配信の接続も通ります。プレゼンスを届けられないことで、それらの結果を変えないためです(PS-15)。

ログアウトの場合は、猶予がありません。`Logout` が `sessionEndedStep` を渡すので、ほかの端末に接続がなければ、ドメインはその場でオフラインにし、`announce` が同じ要求の中で届けます。出来事によって変わるのは「どの変わり方を渡すか」だけで、道筋は同じです。

この形に至るまでの検討と、払った代償は、[出力側アダプター](07-outbound-adapters.md#状態は持つが決めるのは内側)で触れました。


## 練習: 自分で追ってみる

[`Logout`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/session.go#L162-L177) を起点に、次の問いに答えながら追ってください。

1. ログアウトすると、同じブラウザの**別のタブ**がログイン画面に替わります。その知らせは、どの関数をどの順に通りますか。
2. `sessionSink.SessionInvalidated` が `sync.Once` を使うのはなぜですか。
3. ブラウザの Cookie を消しているのは、どの層ですか。

<details>
<summary>答え</summary>

1. `Logout.Execute` → `memdelivery.Registry.Invalidate` → `sessionSink.SessionInvalidated` → `streamSink.Notify` → `handleStream` のループ → `writeNotice` → クライアントの `transport.ts` の `onInvalidated` → `connection.ts` → `Chat.sessionLost`。
2. 知らせのきっかけが複数あるためです。ログアウトによる `Invalidate`、掃除による `InvalidateExpired`、そして期限切れの後にメッセージやプレゼンスの変化が届いたときの `Deliver`、`DeliverPresence` です。いくつ起きても、ハンドラーへの知らせは1度だけになります。
3. 入力側アダプターの `handleLogout` です。`MaxAge: -1` の Cookie を返しています。ユースケースは Cookie の存在を知りません。

</details>

次は、この構造がテストをどう変えるかを見ます。→ [10. 層ごとのテスト](10-testing-by-layer.md)
