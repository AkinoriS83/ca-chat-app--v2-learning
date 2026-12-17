# HTTP サーバー

ファイル: [`httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/handler.go)、[`operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/operations.go)、[`response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/response.go)

Web フレームワークを使わず、標準ライブラリの `net/http` だけで書かれています。

## フレームワークを使わない理由

Go 1.22 から、標準の `http.ServeMux` がメソッドと経路の変数を扱えるようになりました。このアプリの10本ほどの経路なら、それで足ります。

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/handler.go#L66-L84)(L66〜L84)

```go
mux := http.NewServeMux()
// 状態を変える操作は、POST でだけ受け付ける(ADR-0005「送信元の確認」)。相手の特定も、上限を数えるため、これに含める。
// 資格を含む要求は、すべて、POST の本体で受ける。資格が、要求の場所に現れないようにするためである(RL-26)。
// 複数の利用者を返す経路と、識別名の完全一致のほかで、利用者を探せる経路は、ない(RL-24)。
mux.HandleFunc("POST /api/registrations", h.handleRequestRegistration)
mux.HandleFunc("POST /api/registrations/check", h.handleCheckRegistration)
mux.HandleFunc("POST /api/registrations/complete", h.handleCompleteRegistration)
mux.HandleFunc("GET /api/session", h.handleCurrentSession)
mux.HandleFunc("POST /api/session/login", h.handleLogin)
mux.HandleFunc("POST /api/session/logout", h.handleLogout)
mux.HandleFunc("POST /api/partner-lookup", h.handleFindPartner)
mux.HandleFunc("GET /api/partners/{partner}/messages", h.handleReadHistory)
mux.HandleFunc("POST /api/partners/{partner}/messages", h.handleSendMessage)
mux.HandleFunc("GET /api/stream", h.handleStream)
mux.HandleFunc("/api/", func(w http.ResponseWriter, _ *http.Request) {
	writeError(w, http.StatusNotFound, codeNotFound)
})
// 配布物の、ディレクトリの中の、ファイルの一覧は、返さない(noListing)。
mux.Handle("/", http.FileServer(noListing{files: http.Dir(cfg.StaticDir)}))
```

- `"POST /api/registrations"`: メソッドつきの指定。違うメソッドの要求は当てはまらない(下の「`/api/`」の受け皿に落ちて 404 になる。受け皿がなければ、`ServeMux` が 405 を返す)。
- `{partner}`: 経路の変数。`r.PathValue("partner")` で取り出す。
- `"/api/"`: `/api/` 以下で、ほかに当てはまらないすべて。
- `"/"`: 残り全部。画面の配布物を返す。

登録の順番は関係なく、より具体的なパターンが優先されます。

[ADR-0002](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0002-server-language.md) はもう1つ、構造上の理由を挙げています。フレームワークの独自の型(`*gin.Context` など)は、便利さゆえにハンドラーの外へ漏れ出しやすく、内側の層が外側に依存するきっかけになる、というものです。

## ミドルウェアは、関数の入れ子

すべての要求に共通の処理は、`http.Handler` を包む関数として書きます。

```go
h.handler = h.recoverPanic(h.checkHost(cop.Handler(mux)))
```

要求は外側から順に通ります。

```mermaid
flowchart LR
  R["要求"] --> P["recoverPanic<br/>異常を受け止める"]
  P --> H["checkHost<br/>Host を確かめる"]
  H --> C["CrossOriginProtection<br/>別オリジンの操作を拒む"]
  C --> M["mux<br/>経路を振り分ける"]
  M --> F["各ハンドラー"]
```

`recoverPanic` が最も外側にあるのは、その内側のどこで異常が起きても受け止めるためです。認証がここに**ない**ことにも注目してください。ログイン状態の判定はユースケースの仕事です([ユースケース](../01-clean-architecture/05-usecase.md#認証と認可はユースケースで行う))。

Host と Origin の確認が何を防いでいるかは [ブラウザ経由の攻撃](../04-security/03-browser-attacks.md) で説明します。

### パニックを受け止める

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/handler.go#L144-L163)(L144〜L163)

```go
// recoverPanic は、処理の途中の異常(パニック)を、要求ごとに受け止め、処理の失敗の応答を返す。サーバーは、止めない(WS-27)。
func (h *Handler) recoverPanic(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			v := recover()
			if v == nil {
				return
			}
			if v == http.ErrAbortHandler {
				// 標準ライブラリが、応答を打ち切る合図として使う値である。そのまま、渡す。
				panic(v)
			}
			// 異常の値は、ログに書かない。入力の内容を含みうるためである(WS-33)。型だけを書く。
			h.cfg.Logger.Error("処理の途中で、異常が起きた", "method", r.Method, "path", r.URL.Path, "panic_type", fmt.Sprintf("%T", v))
			// 応答を、書き始めた後であれば、この書き込みは、効かない。
			writeError(w, http.StatusInternalServerError, codeInternal)
		}()
		next.ServeHTTP(w, r)
	})
}
```

`net/http` は、パニックを起こした要求の接続を切るだけで、サーバー全体は止めません。それでも自前で受け止めるのは、きちんと 500 の応答を返すためと、ログの内容を制御するためです。パニックの値には利用者の入力が含まれうるので、**型だけ**を記録しています。

`http.ErrAbortHandler` は「応答を打ち切る」という標準ライブラリの合図なので、そのまま通します。

## 要求を読む

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/operations.go#L54-L74)(L54〜L74)

```go
// readJSON は、要求の本体を、limit バイトまで読んで、v に入れる。読めなかった場合は、応答を書いて、false を返す。
//
// 文字列として正しくない並びは、ここでは調べない。JSON の変換が、U+FFFD に置き換え、
// ドメインの検証が、使えない文字を含むものとして、拒否する(WS-D4)。
func readJSON(w http.ResponseWriter, r *http.Request, limit int64, v any) bool {
	raw, err := io.ReadAll(http.MaxBytesReader(w, r.Body, limit))
	if err != nil {
		var tooLarge *http.MaxBytesError
		if errors.As(err, &tooLarge) {
			writeError(w, http.StatusRequestEntityTooLarge, codeRequestTooLarge)
			return false
		}
		writeError(w, http.StatusBadRequest, codeInvalidRequest)
		return false
	}
	if err := json.Unmarshal(raw, v); err != nil {
		writeError(w, http.StatusBadRequest, codeInvalidRequest)
		return false
	}
	return true
}
```

- **`http.MaxBytesReader`**: 読む大きさに上限を設ける。これがないと、巨大な本体を送るだけでメモリを使い切らせることができる。上限は送信が64 KiB、そのほかが8 KiB。「4,000文字の本文が、JSON のどんな書き方でも収まる大きさ」という根拠がコメントにあり、テストでも確かめている。
- **`any`**: 任意の型を受け取る。`json.Unmarshal` に渡すポインターの型は、呼び出し側が決める。

各ハンドラーは、その場限りの構造体を定義して受け取ります。

```go
var req struct {
	SendID *string `json:"sendId"`
	Body   *string `json:"body"`
}
```

ポインターにしているので、項目がなければ `nil` になります。`string` だと、「項目がない」と「空文字列」を区別できません。

## 応答を返す

[`server/internal/adapter/httpapi/response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/response.go#L165-L175)(L165〜L175)

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.Header().Set("Cache-Control", "no-store")
	w.WriteHeader(status)
	// 書き込みの失敗(端末が、接続を切った)は、端末に知らせる手段がないため、扱わない。
	_ = json.NewEncoder(w).Encode(v)
}

func writeError(w http.ResponseWriter, status int, code string) {
	writeJSON(w, status, errorResponse{Error: code})
}
```

- `Content-Type` と `Cache-Control` は、`WriteHeader` の**前に**設定する。後から設定しても効かない。
- `no-store` は、会話の内容や本人の情報をブラウザや中継のキャッシュに残させないため。

### 状態コードの使い分け

| コード | 使う場面 |
|---|---|
| 200 | 成功 |
| 400 | 要求の形が正しくない |
| 401 | ログイン状態が無効、ログインの失敗 |
| 403 | Host か Origin の確認で拒否 |
| 404 | 相手がいない、経路がない |
| 409 | 識別名が使われている |
| 413 | 本体が大きすぎる |
| 422 | 形は正しいが、値が規則に反する |
| 429 | レート制限 |
| 500 | 処理の失敗 |

本体には必ず符号を入れます(`{"error":"body_empty"}`)。状態コードは大まかな分類、符号は正確な理由です。クライアントは符号を見て文言を選びます。

## JSON の形は、専用の構造体で

`inport.MessageOutput` を直接 JSON にはせず、`messageJSON` に詰め替えています。

[`server/internal/adapter/httpapi/response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/response.go#L150-L163)(L150〜L163)

```go
// sentAtLayout は、協定世界時の、RFC 3339 の形(ミリ秒まで)。
const sentAtLayout = "2006-01-02T15:04:05.000Z"

// toMessageJSON は、メッセージを、通信の形に直す。履歴、送信の完了、配信で、同じ形を使う。
func toMessageJSON(out inport.MessageOutput) messageJSON {
	return messageJSON{
		PartnerID: out.PartnerID,
		Position:  out.Position,
		SenderID:  out.SenderID,
		Body:      out.Body,
		SentAt:    out.SentAt.UTC().Format(sentAtLayout),
		SendID:    out.SendID,
	}
}
```

Go の日時の書式は変わっていて、`2006-01-02T15:04:05` という**基準の日時**を並べて表します。1月2日午後3時4分5秒2006年、と 1 2 3 4 5 6 の順に並ぶ値です。

詰め替えの利点は、内側の都合で項目名を変えても API の形が変わらないことです。逆に、API の形を変えても内側に影響しません。

空の履歴にも注意が払われています。`make([]messageJSON, 0, len(outs))` は空でも `[]` になりますが、`nil` のスライスは JSON で `null` になります。クライアントが配列を期待しているので、この違いは不具合に直結します。

## 静的ファイル

画面の配布物は `http.FileServer` で返します。既定では、`index.html` のないディレクトリを開くとファイルの一覧が表示されます。これを防ぐために、ファイルシステムを包んでいます([`static.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/static.go))。標準ライブラリの小さなインターフェイス(`http.FileSystem`)を実装して差し込むだけで振る舞いを変えられる、Go らしい例です。

この処理はユースケースを通りません。アプリの操作ではなく、ファイルの受け渡しだからです。

## タイムアウト

```go
srv := &http.Server{Handler: handler, ReadHeaderTimeout: 10 * time.Second}
```

`http.Server` の既定には、タイムアウトがありません。ヘッダーを少しずつ送り続けて接続を占有する攻撃(Slowloris)を防ぐため、ヘッダーの読み取りに期限を設けています。

## HTTP の経路一覧

| 要求 | 操作 | ログイン |
|---|---|---|
| `POST /api/registrations` | 登録の申し込み | 不要 |
| `POST /api/registrations/check` | 案内のトークンの確認 | 不要 |
| `POST /api/registrations/complete` | 登録の完了 | 不要 |
| `GET /api/session` | 現在のログイン状態 | 不要 |
| `POST /api/session/login` | ログイン | 不要 |
| `POST /api/session/logout` | ログアウト | 必要 |
| `POST /api/partner-lookup` | 相手の特定 | 必要 |
| `GET /api/partners/{partner}/messages` | 履歴 | 必要 |
| `POST /api/partners/{partner}/messages` | 送信 | 必要 |
| `GET /api/stream` | 配信(WebSocket) | 必要 |

「相手の特定」は検索なのに `POST` です。レート制限の数を増やすので**状態を変える**操作であり、別サイトからの要求を拒む仕組みの対象にしたいからです。トークンの確認が `POST` なのは、トークンを URL に載せないため(アクセスログや履歴に残るため)です。
