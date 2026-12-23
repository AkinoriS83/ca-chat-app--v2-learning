# 6. 入力側アダプター

パッケージ: [`adapter/httpapi`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/server/internal/adapter/httpapi)、[`adapter/interval`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/interval/interval.go)

入力側アダプターは、外の世界の出来事を、入力ポートの呼び出しに変換します。このプロジェクトには2つあります。

| アダプター | 出来事 | 呼ぶ口 |
|---|---|---|
| `httpapi` | ブラウザからの HTTP 要求、WebSocket の接続 | 下の2つを除く11個 |
| `interval` | 時間の経過 | `Sweep`、`AdvancePresence` |

HTTP や WebSocket の技術そのものは [HTTP サーバー](../02-go-server/02-http-server.md) と [WebSocket](../02-go-server/03-websocket.md) で扱います。この章の関心は**責務**です。

## ハンドラーの仕事は4つだけ

どのハンドラーも、同じ4つの段階で書かれています。

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L307-L333)(L307〜L333)

```go
// handleSendMessage は、メッセージを送る。成功の応答は、保管を終えた後の、送信の完了を表す(WS-01)。
func (h *Handler) handleSendMessage(w http.ResponseWriter, r *http.Request) {
	// sendId と body が、文字列であることを確かめる。項目がない場合と、文字列でない場合は、要求の形が正しくない。
	var req struct {
		SendID *string `json:"sendId"`
		Body   *string `json:"body"`
	}
	if !readJSON(w, r, maxSendBodyBytes, &req) {
		return
	}
	if req.SendID == nil || req.Body == nil {
		writeError(w, http.StatusBadRequest, codeInvalidRequest)
		return
	}

	out, err := h.cfg.SendMessage.Execute(r.Context(), inport.SendMessageInput{
		Caller:    caller(r),
		PartnerID: r.PathValue("partner"),
		SendID:    *req.SendID,
		Body:      *req.Body,
	})
	if err != nil {
		h.writeUseCaseError(w, r, "send_message", err)
		return
	}
	writeJSON(w, http.StatusOK, sentResponse{Message: toMessageJSON(out)})
}
```

1. **読む**: JSON を読み、必要な項目が揃っているかを確かめる。
2. **詰める**: 入力ポートのデータ構造に、値を**そのまま**入れる。
3. **呼ぶ**: 入力ポートの `Execute` を呼ぶ。
4. **返す**: 結果かエラーを、HTTP の応答に直す。

業務の判定がないことを確かめてください。本文の長さも、ログインしているかも、相手が存在するかも見ていません。

### 「要求の形」と「値の正しさ」は別の検証

ハンドラーも `req.Body == nil` を調べて 400 を返しています。これは業務の検証ではないのでしょうか。

| 検証 | 例 | 場所 | 応答 |
|---|---|---|---|
| 要求の形 | JSON として読めない、`body` がない、文字列でない | ハンドラー | 400 `invalid_request` |
| 値の正しさ | 本文が空、長すぎる、使えない文字 | ドメイン(ユースケース経由) | 422 `body_empty` など |

「JSON に `body` という項目が必要」は通信の取り決めなのでハンドラーの知識です。「空の本文は送れない」はチャットの規則なのでドメインの知識です。項目をポインター(`*string`)で受けているのは、「項目がない」と「空文字列」を区別するためです。この区別があるから、2つの検証を別の層に分けられます。

判定しない徹底ぶりが分かるのが、表示言語の受け取りです。

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L77-L101)(L77〜L101)

```go
// handleRequestRegistration は、登録の申し込みを受け付ける。
// 成功の応答は、連絡先が登録済みかどうかと、案内の送信の成否に依らず、同じである(RL-03、RL-11)。
//
// 表示言語(language)は、型を定めずに受け取り、どの値でも拒否しない(ADR-0018)。文字列であれば、そのまま渡し、
// ない場合と、文字列でない場合は、空の文字列を渡す。対応する言語かどうかは、判定しない。
func (h *Handler) handleRequestRegistration(w http.ResponseWriter, r *http.Request) {
	var req struct {
		Contact  *string `json:"contact"`
		Language any     `json:"language"`
	}
	if !readJSON(w, r, maxFormBodyBytes, &req) {
		return
	}
	if req.Contact == nil {
		writeError(w, http.StatusBadRequest, codeInvalidRequest)
		return
	}
	language, _ := req.Language.(string)
	in := inport.RequestRegistrationInput{Source: source(r), Contact: *req.Contact, Language: language}
	if err := h.cfg.RequestRegistration.Execute(r.Context(), in); err != nil {
		h.writeUseCaseError(w, r, "request_registration", err)
		return
	}
	writeJSON(w, http.StatusOK, emptyResponse{})
}
```

`Language` を `any` で受けています。数値やオブジェクトが来ても読み取りを失敗させず、文字列でなければ空文字列を渡します。「知らない言語でも申し込みを拒否しない」という規則を、ハンドラーが邪魔しないための書き方です。

## 呼び出した側の取り出し

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L22-L44)(L22〜L44)

```go
// source は、送信元を返す。接続の相手のアドレスから、ポートの番号を除いたものである。
// 要求のヘッダーが伝える、中継の前のアドレス(X-Forwarded-For など)は、使わない(ADR-0015「送信元」)。
func source(r *http.Request) string {
	host, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		return r.RemoteAddr
	}
	return host
}

// credential は、Cookie の資格を返す。なければ、空を返す。
func credential(r *http.Request) string {
	c, err := r.Cookie(sessionCookieName)
	if err != nil {
		return ""
	}
	return c.Value
}

// caller は、操作の要求から、呼び出した側を取り出す。
func caller(r *http.Request) inport.Caller {
	return inport.Caller{Source: source(r), Credential: credential(r), SessionMark: r.Header.Get(sessionMarkHeader)}
}
```

Cookie の名前、ヘッダーの名前、IP アドレスの取り出し方。HTTP の知識はすべてここに閉じています。ユースケースに届くのは、出どころの分からない3つの文字列(`inport.Caller`)だけです。

だから、WebSocket の接続でも同じユースケースが使えます。ブラウザは WebSocket の要求に独自のヘッダーを付けられないので、見分ける値をクエリ文字列から取り出しますが、違いはこの1つの関数で吸収されます。

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L20-L23)(L20〜L23)

```go
// streamCaller は、配信の接続の要求から、呼び出した側を取り出す。
func streamCaller(r *http.Request) inport.Caller {
	return inport.Caller{Source: source(r), Credential: credential(r), SessionMark: r.URL.Query().Get(streamMarkParam)}
}
```

## 拒否を、HTTP の言葉に翻訳する

アプリの言葉(`Reason`)から HTTP の言葉(状態コードと符号)への対応は、1つの関数に集約されています。

[`server/internal/adapter/httpapi/response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/response.go#L32-L66)(L32〜L66)

```go
// rejection は、拒否の理由を、状態コードと、符号に対応させる。対応は、この関数だけに置く。
// 送信と、履歴の取得は、同じ理由を、同じ応答で返す(WS-17)。
func rejection(reason inport.Reason) (status int, code string) {
	switch reason {
	case inport.ReasonSessionInvalid:
		return http.StatusUnauthorized, codeSessionInvalid
	case inport.ReasonLoginFailed:
		return http.StatusUnauthorized, codeLoginFailed
	case inport.ReasonHandleTaken:
		return http.StatusConflict, codeHandleTaken
	case inport.ReasonContactInvalid:
		return http.StatusUnprocessableEntity, codeContactInvalid
	case inport.ReasonRegistrationInvalid:
		return http.StatusUnprocessableEntity, codeRegistrationInvalid
	case inport.ReasonInputInvalid:
		return http.StatusUnprocessableEntity, codeInputInvalid
	case inport.ReasonRateLimited:
		return http.StatusTooManyRequests, codeRateLimited
	case inport.ReasonSendID, inport.ReasonCursorInvalid:
		return http.StatusBadRequest, codeInvalidRequest
	case inport.ReasonPartnerIsSelf:
		return http.StatusUnprocessableEntity, codePartnerIsSelf
	case inport.ReasonPartnerNotFound:
		return http.StatusNotFound, codePartnerNotFound
	case inport.ReasonBodyInvalidChar:
		return http.StatusUnprocessableEntity, codeBodyInvalidChar
	case inport.ReasonBodyEmpty:
		return http.StatusUnprocessableEntity, codeBodyEmpty
	case inport.ReasonBodyTooLong:
		return http.StatusUnprocessableEntity, codeBodyTooLong
	default:
		// 知らない理由は、内容を示さずに、処理の失敗として返す。
		return http.StatusInternalServerError, codeInternal
	}
}
```

ドメイン → ユースケース → ハンドラーと、エラーが層を越えるたびに言葉が変わる様子を並べると、次のようになります。

| 層 | 表現 | 言葉 |
|---|---|---|
| ドメイン | `domain.ErrBodyEmpty` | 概念の規則に反した |
| ユースケース | `inport.RejectedError{Reason: ReasonBodyEmpty}` | この操作を拒否する |
| ハンドラー | `422 {"error":"body_empty"}` | HTTP の応答 |
| クライアント | 「本文が、空です」/ "The message is empty" | 利用者の言語 |

サーバーが文言を返さず**符号**を返すので、多言語対応の際にサーバーの応答を変える必要がありませんでした。

`ReasonSendID`(送信の識別子の形式が正しくない)と `ReasonCursorInvalid`(続きを求める起点を読めない)は、ユースケースが判定する拒否ですが、どちらも 400 `invalid_request` に対応させています。利用者の入力ではなく、クライアントのプログラムが作る値だからです。「どの拒否を、端末にどう見せるか」を決めるのも、この関数の役目です。

`default` の扱いも見逃せません。知らない理由が来たら 500 にします。`Reason` を加えて対応を書き忘れても、内部の情報が漏れる方向には失敗しません。

## エラーの出口も1つ

[`server/internal/adapter/httpapi/response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/response.go#L220-L242)(L220〜L242)

```go
// writeUseCaseError は、ユースケースが返したエラーを、応答に直す。
//
// 拒否は、理由に応じた応答にする。そのほかは、すべて、処理の失敗であり、エラーの文面を、送信元とともに、ログにだけ書く。
// 応答の本体には、符号(と、正しくない項目の名前)のほかを、含めない(WS-26)。
// ログイン状態が無効な操作の拒否では、Cookie を破棄させない。ブラウザの資格は、後の利用者のものでありうるためである(RL-38)。
func (h *Handler) writeUseCaseError(w http.ResponseWriter, r *http.Request, route string, err error) {
	var rej *inport.RejectedError
	if errors.As(err, &rej) {
		status, code := rejection(rej.Reason)
		resp := errorResponse{Error: code}
		if rej.Reason == inport.ReasonInputInvalid {
			for _, f := range rej.Fields {
				if name := fieldName(f); name != "" {
					resp.Fields = append(resp.Fields, name)
				}
			}
		}
		writeJSON(w, status, resp)
		return
	}
	h.cfg.Logger.Error("処理に失敗した", "route", route, "source", source(r), "error", err.Error())
	writeError(w, http.StatusInternalServerError, codeInternal)
}
```

拒否と、処理の失敗で、扱いがはっきり分かれます。

- **拒否**: 符号を返す。ログには書かない(記録が必要な出来事は、ユースケースが `EventRecorder` で記録済み)。
- **処理の失敗**: 中身はログにだけ書き、応答は `internal` とだけ返す。SQL のエラー文や内部の構造が外に漏れない。

## 受け取るものは、すべて入力ポートの型

ハンドラーが必要とする部品は、[`Config`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L20-L40) で受け取ります。

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L20-L40)(L20〜L40)

```go
// Config は、ハンドラーが、組み立てから受け取るもの。
type Config struct {
	RequestRegistration  inport.RequestRegistration
	CheckRegistration    inport.CheckRegistration
	CompleteRegistration inport.CompleteRegistration
	Login                inport.Login
	Logout               inport.Logout
	CurrentSession       inport.CurrentSession
	FindPartner          inport.FindPartner
	SendMessage          inport.SendMessage
	ReadHistory          inport.ReadHistory
	ListConversations    inport.ListConversations
	Subscribe            inport.Subscribe

	// StaticDir は、クライアントの配布物の置き場所。
	StaticDir string
	// AllowedHosts は、受け付ける名前(Host)。ポートの番号を含めない。
	AllowedHosts []string
	// Logger は、ログの書き込み先。
	Logger *slog.Logger
}
```

このパッケージの中に、呼ぶ口としてのインターフェイスは**定義されていません**。Go には「インターフェイスは使う側で定義する」という慣習があるので、ハンドラーのパッケージに小さなインターフェイスを置きたくなるところです。それを採らなかった理由は2つあります。

- データ構造の置き場所に困る。ユースケースがハンドラーの型を使うと、依存が逆向きになる。
- 飛ばしの抜け道になる。ハンドラーが独自の口を定義すると、組み立てがそこへ保管アダプターを直接つなげてしまい、`import` の検査では見つからない。

言語の慣習とアーキテクチャの規則が衝突したとき、どちらを優先したかを理由とともに残している例です。

## 入力側が実装する口: streamSink

配信だけは、入力側アダプターが**実装する側**になります。

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L50-L88)(L50〜L88)

```go
// Deliver は、メッセージを、待ち行列に入れる。待たない。
//
// 待ち行列が、いっぱいの場合は、その端末への配信を、やめる。入らなかったメッセージと、待ち行列に残ったメッセージは、
// その端末に、届かない。接続を閉じるため、端末は、切断として扱い、再接続して、取得で合わせる(RC-D1〜RC-D3)。
// 1つの端末の待ちが、送信の応答と、ほかの端末への配信を、止めないようにするためである(ADR-0007「配信の失敗」)。
func (s *streamSink) Deliver(out inport.MessageOutput) {
	s.enqueue(streamFrame{Type: "message", Message: toMessageJSON(out)})
}

// DeliverPresence は、プレゼンスの変化を、メッセージと同じ待ち行列に入れる。待たない。いっぱいの場合の扱いも、同じである。
func (s *streamSink) DeliverPresence(out inport.PresenceOutput) {
	s.enqueue(presenceFrame{Type: "presence", Presence: toPresenceJSON(out)})
}

func (s *streamSink) enqueue(frame any) {
	select {
	case <-s.overflow:
		return
	case <-s.invalidated:
		// 知らせの後に届いたものは、渡さない(RL-18、PS-14)。
		return
	default:
	}
	select {
	case s.queue <- frame:
	default:
		s.once.Do(func() { close(s.overflow) })
	}
}

// Notify は、知らせを受ける。待たない。知らせは、ログイン状態が無効になったことだけである。
//
// 接続への書き込みは、handleStream が行う。待ち行列に残るメッセージは、書かない。
func (s *streamSink) Notify(n inport.Notice) {
	if n != inport.NoticeSessionInvalidated {
		return
	}
	s.invalidatedOnce.Do(func() { close(s.invalidated) })
}
```

`Deliver` も `DeliverPresence` も、決して待ちません。待ち行列がいっぱいなら、待つ代わりにその接続への配信をやめます。「呼び出した側を待たせない」という入力ポートの約束([`DeliverySink`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/inport/inport.go#L241-L247) のコメント)を果たすためです。遅い端末が1つあるだけで送信者の応答まで遅くなる、という事態を防いでいます。

配信をやめた接続は、ハンドラーが閉じます。タブはそれを切断として扱い、つなぎ直してから、取得で画面を合わせます。「あふれたら、どう取り戻すか」の答えが、新しい仕組みではなく、切断からの復帰と同じ道筋になっている点に注目してください。

メッセージとプレゼンスの変化は、同じ待ち行列に、届いた順に入ります。ユースケースから見れば2つの操作ですが、1本の接続にどう流すかはハンドラーの都合であり、口の内側に隠れています。

### 接続の面倒を見るのは、ハンドラーだけ

配信の接続には、届けるもののほかに、接続そのものを保つための通信が流れます。

| 通信 | 目的 | 間隔 |
|---|---|---|
| 合図(`alive`) | タブが「届かなくなった」と気付けるようにする([ADR-0021](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0021-connection-liveness.md)) | 10秒ごと |
| ping | サーバーが、応答しない接続を見つけて閉じる([ADR-0025](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0025-server-liveness.md)) | 10秒ごと。応答を15秒待つ |

どちらも [`stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L93-L107) の定数と、`handleStream` の繰り返しの中にあります。ユースケースにも、出力ポートにも、配信のアダプターにも、合図や ping という言葉は出てきません。接続を持っているのがハンドラーだけだからです。内側が知っているのは「端末へ届ける口」までで、その先が WebSocket なのか、生きているのかは、外側の関心です。

応答しない接続を閉じた後の流れも、新しく作っていません。接続が閉じたときと同じく、`Subscribe` が返した関数で登録を解除するだけです。その解除をきっかけに、相手をオフラインにするかどうかを決めるのは、ユースケースとドメインです。

この2つを加えたときに変えたサーバーの本体は、合図が `httpapi` の3ファイル、ping が2ファイルで、入力ポート、ユースケース、出力ポート、配信のアダプターは1行も変えていません([観察記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md) の O-17、O-21)。「通信の事情は、通信の層に閉じる」が、設計の見込みではなく実績として確かめられた例です。仕組みそのものは [WebSocket](../02-go-server/03-websocket.md) で扱います。

## もう1つの入力側: 時間

[`server/internal/adapter/interval/interval.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/interval/interval.go#L21-L37)(L21〜L37)

```go
// Run は、ctx が終わるまで、period ごとに、sweep を呼ぶ。
//
// 失敗は、処理の失敗として、ログに書き、次の回も呼ぶ。
func Run(ctx context.Context, sweep inport.Sweep, period time.Duration, logger *slog.Logger) {
	ticker := time.NewTicker(period)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if err := sweep.Execute(ctx, inport.SweepInput{}); err != nil {
				logger.Error("処理に失敗した", "route", "sweep", "error", err.Error())
			}
		}
	}
}
```

たった数十行ですが、設計上の発見があります。「定期処理はどの層か」という問いに、このプロジェクトは**入力側アダプター**と答えました。

サーバーから見れば、ブラウザも、1分ごとに動くタイマーも、「要求を出してくる外側の存在」という点で同じです。どちらも入力ポートを呼ぶだけで、何をするかは知りません。`interval` は「何が期限切れか」も「消した後に誰へ知らせるか」も知りません。

同じファイルに、もう1つの入口 [`RunPresence`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/interval/interval.go#L39-L59) があります。形は `Run` と同じで、こちらは1秒ごとに `AdvancePresence` を呼びます。「最後の接続を失ってから30秒でオフラインにする」という規則を進めるためのものですが、`interval` が持っているのは**間隔だけ**です。30秒という長さも、誰がオフラインになるかも、ドメインとユースケースが決めます。タイマーを「30秒後に鳴らす」形で持たず、「1秒ごとに、時間が経ったことを知らせる」形にしたので、時間の規則が外側に出てきません。代わりに、変化が届くのは最大で1秒遅れます([ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md)「帰結」)。

入口を2つに分けたのは、`Sweep` が呼ばれるたびに保管先を呼ぶからです。1秒ごとに呼ぶ口は、変化がなければメモリの中だけで終わります。

検討した別案と、採らなかった理由も記録されています([O-9](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

| 案 | 採らない理由 |
|---|---|
| `main` でタイマーを回して直接消す | 組み立てに処理を書くことになる |
| 保管アダプターが自分で消す | 「期限から1時間以内に消す」という規則が SQL の層に埋もれる |

コマンドライン、メッセージキュー、テストコード。どれも同じ考え方で、新しい入力側アダプターとして加えられます。

## まとめ

- ハンドラーは、読む・詰める・呼ぶ・返す。判定しない。
- 要求の形の検証と、値の正しさの検証を分ける。
- エラーは、層を越えるたびにその層の言葉へ翻訳する。翻訳の場所は1つにする。
- 接続を保つための通信(合図、ping)は、接続を持つハンドラーに閉じる。
- 時間の経過も、入力の1つ。入口は間隔だけを持ち、時間の規則は持たない。

次は、呼ばれる側の外側です。→ [7. 出力側アダプター](07-outbound-adapters.md)
