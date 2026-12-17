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
  participant R as memdelivery
  B->>H: POST /api/partners/{ボブのID}/messages
  H->>H: Host と Origin の確認、JSON を読む
  H->>U: Execute(SendMessageInput)
  U->>S: Sessions.Find(資格のハッシュ)
  S-->>U: ログイン状態(アリス)
  U->>D: NewSendID(sendId)
  U->>S: Messages.FindBySend(アリス, sendId)
  S-->>U: なし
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

「変換ばかりで無駄だ」と感じたら、それぞれの変換が何を**足し**、何を**落として**いるかを見てください。`SendMessageInput` から `Draft` の間で「検証済み」という性質が加わります。`Message` から `MessageOutput` の間では「誰から見た形か」が加わり、相手には見せない `SendID` が落ちます([`toMessageOutput`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/common.go#L121-L141))。

### どこで失敗すると、どうなるか

| 失敗する場所 | 利用者に見えるもの | 保管 | 配信 |
|---|---|---|---|
| Host が違う | 403 | されない | されない |
| セッションが期限切れ | 401。ログイン画面に替わる | されない | されない |
| 本文が空 | 422 `body_empty` | されない | されない |
| `Save` で DB エラー | 500。「送信できませんでした」 | 取り消される | されない |
| 応答がブラウザに届かない | 「送信できませんでした」→ 送り直す | **されている** | **されている** |

最後の行が厄介です。サーバーは成功しているのに、ブラウザには分かりません。送り直しが二重のメッセージにならないのは、`sendId` が同じだからです。手順3の `FindBySend` が最初のメッセージを見つけ、検証も配信もせずに同じ結果を返します。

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
  U->>R: Invalidate(前のセッション)
  U->>S: Sessions.Create(新しい資格のハッシュ)
  U-->>H: LoginOutput(資格、期限、プロフィール)
  H-->>B: Set-Cookie: chat_session=…(本文に資格は含めない)
```

層の分担が鮮やかに出ているのは、最後の2行です。

- ユースケースは「新しい資格」を返す。それをどう届けるかは知らない。
- ハンドラーは、資格を `HttpOnly` の Cookie に入れ、応答の本体には入れない。

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/operations.go#L174-L184)(L174〜L184)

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

3つの中で最も構造が複雑で、最も学びの多い流れです。準備と配信の2段階に分けて追います。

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
  U->>R: Register(ボブ, セッション, sessionSink)
  U->>U: セッションをもう一度確かめる
  U-->>H: 登録を解除する関数
  H-->>B: WebSocket の接続を受け付ける
  H->>H: 待ち行列を読み続ける
```

[`server/internal/usecase/subscribe.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/subscribe.go#L29-L50)(L29〜L50)

```go
// Execute は、sink を、操作している利用者と、ログイン状態に結び付けて、配信の宛先として登録し、登録を解除する関数を返す。
func (uc *Subscribe) Execute(ctx context.Context, in inport.SubscribeInput, sink inport.DeliverySink) (func(), error) {
	session, digest, err := resolveSession(ctx, uc.sessions, uc.events, uc.now(), in.Caller)
	if err != nil {
		return nil, err
	}
	unregister := uc.delivery.Register(session.User.ID, session.Mark,
		&sessionSink{viewer: session.User.ID, expiresAt: session.ExpiresAt, now: uc.now, sink: sink})

	// 登録の後に、もう一度、ログイン状態を引く。決定と、登録の間に、無効にされた場合に、口が残らないようにするためである(RL-18)。
	_, found, err := uc.sessions.Find(ctx, digest)
	if err != nil {
		unregister()
		return nil, fmt.Errorf("ログイン状態を、確かめ直せなかった: %w", err)
	}
	if !found {
		unregister()
		uc.events.Record(ctx, outport.Event{Kind: outport.EventSessionRejected, Source: in.Caller.Source})
		return nil, rejected(inport.ReasonSessionInvalid)
	}
	return unregister, nil
}
```

登録の**後に**もう一度セッションを引いているのはなぜでしょう。最初の確認と登録の間に、別のタブでログアウトされる可能性があるからです。その場合、無効化の知らせは「まだ登録されていない口」には届きません。登録してから確かめ直せば、この隙間は塞がります。このテストは、偽の実装で「確認の直後に無効化が起きる」状況を作って確かめています。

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

[`server/internal/usecase/subscribe.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/subscribe.go#L52-L84)(L52〜L84)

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

// SessionInvalidated は、ログイン状態が無効になったことを、ハンドラーの口へ知らせる。
func (s *sessionSink) SessionInvalidated() {
	s.notified.Do(func() { s.sink.Notify(inport.NoticeSessionInvalidated) })
}
```

実行時の呼び出しが `usecase → memdelivery → usecase → httpapi` と、境界を3回越えています。それでも `import` の向きは一度も破れていません。`memdelivery` は `sessionSink` を知らず `outport.MessageSink` だけを知り、ユースケースは `streamSink` を知らず `inport.DeliverySink` だけを知っています。

もっと単純に、`memdelivery` が WebSocket の接続を直接持つ設計も考えられます。採らなかった理由を、[ADR-0007](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0007-delivery-registry.md) は3つ挙げています。

1. 何を誰に見せるかの判断が、ユースケースから漏れる。
2. メッセージを JSON にする記述が、履歴の応答(ハンドラー)と配信(アダプター)の2か所に分かれる。
3. 接続を持たせるには、ユースケースと出力ポートに通信ライブラリの型を通す必要がある。

### 送信者を待たせない設計

待ち行列(Go のチャネル)が間にあるので、ボブの回線がどれほど遅くても、アリスへの応答は遅れません。

| 区間 | 実行するゴルーチン | 待つか |
|---|---|---|
| `SendMessage` 〜 `streamSink.Deliver` | アリスの要求を処理するもの | 待たない |
| 待ち行列 〜 ブラウザへの書き込み | ボブの接続ごとのもの | 最大10秒待つ |

待ち行列が64件でいっぱいになったら、そのタブへの配信をやめて接続を閉じます。メッセージは保管済みなので、会話を開き直せば読めます。

## 練習: 自分で追ってみる

[`Logout`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session.go#L151-L163) を起点に、次の問いに答えながら追ってください。

1. ログアウトすると、同じブラウザの**別のタブ**がログイン画面に替わります。その知らせは、どの関数をどの順に通りますか。
2. `sessionSink.SessionInvalidated` が `sync.Once` を使うのはなぜですか。
3. ブラウザの Cookie を消しているのは、どの層ですか。

<details>
<summary>答え</summary>

1. `Logout.Execute` → `memdelivery.Registry.Invalidate` → `sessionSink.SessionInvalidated` → `streamSink.Notify` → `handleStream` のループ → `writeNotice` → クライアントの `transport.ts` の `onInvalidated` → `Chat.sessionLost`。
2. 知らせのきっかけが2つあるためです。ログアウトや掃除による `Invalidate` と、期限切れの後にメッセージが届いたときの `Deliver` です。両方が起きても、ハンドラーへの知らせは1度だけになります。
3. 入力側アダプターの `handleLogout` です。`MaxAge: -1` の Cookie を返しています。ユースケースは Cookie の存在を知りません。

</details>

次は、この構造がテストをどう変えるかを見ます。→ [10. 層ごとのテスト](10-testing-by-layer.md)
