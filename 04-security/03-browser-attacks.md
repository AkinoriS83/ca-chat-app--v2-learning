# ブラウザ経由の攻撃

利用者のブラウザを踏み台にする攻撃と、その対策です。攻撃の仕組みを知ると、コードの1行1行の意味が見えてきます。

| 攻撃 | 対策 | 場所 |
|---|---|---|
| CSRF(別サイトからの操作) | `SameSite=Strict`、Origin の確認 | `handler.go`、`operations.go` |
| CSWSH(別サイトからの WebSocket) | 接続時の Origin の確認 | `stream.go` |
| DNS rebinding | Host の確認 | `handler.go` |
| XSS(画面でのスクリプト実行) | 文字としてだけ表示する | クライアント |
| 外部スクリプトの混入 | 外部から取得しない | ビルドの検査 |

## CSRF: 別サイトからの操作

悪意のあるサイトに次のような HTML があったとします。

```html
<form action="http://localhost:8080/api/session/logout" method="POST"></form>
<script>document.forms[0].submit()</script>
```

ログイン中の利用者がこのページを開くと、ブラウザは要求を送り、Cookie の設定によっては本人の操作として処理されてしまいます。

### 防御1: Cookie を付けさせない

`SameSite=Strict` の Cookie は、別サイトから発生した要求には付きません。

### 防御2: 標準ライブラリの CrossOriginProtection

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L101-L107)(L101〜L107)

```go
// 送信元の確認(WS-25、RL-30)。すべての要求を、Host、別のオリジンの順で確かめる。
// 別のオリジンからの利用を許可する応答(CORS の許可)は、どの応答にも、付けない。
cop := http.NewCrossOriginProtection()
cop.SetDenyHandler(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
	writeError(w, http.StatusForbidden, codeForbidden)
}))
h.handler = h.recoverPanic(h.checkHost(cop.Handler(mux)))
```

Go 1.25 で加わった機能です。標準ライブラリのソースによると、次のように判定します。

1. `GET`、`HEAD`、`OPTIONS` は、常に通す。
2. `Sec-Fetch-Site` ヘッダーがあれば、`same-origin` か `none` のときだけ通す。
3. なければ、`Origin` ヘッダーのホスト名と `Host` を比べる。
4. どちらのヘッダーもなければ、ブラウザ以外からの要求と見なして通す。

`Sec-Fetch-Site` はブラウザが付けるもので、ページの JavaScript からは書き換えられません。以前は隠しフィールドにトークンを埋め込む方法(CSRF トークン)が主流でしたが、ブラウザの情報で判定すれば、状態を持たずに済みます。

**1 の「GET は常に通す」が、設計に条件を課します。** 状態を変える操作を GET で受け付けてはいけません。このプロジェクトが、検索に当たる「相手の特定」まで POST にしているのは、この条件を厳密に守っているからです。

### GET は守らなくてよいのか

別サイトのページから、履歴や会話の一覧の取得(GET)を**送らせる**ことは、できてしまいます。しかし応答は**読めません**。ブラウザの同一オリジンポリシーが遮るからです。サーバーが CORS の許可ヘッダーを一切返さないので、例外もありません。

「CORS を設定しないと危険」と誤解されることがありますが、逆です。CORS は制限を**緩める**仕組みで、何も返さないのが最も厳しい状態です。

## CSWSH: 別サイトからの WebSocket

WebSocket には同一オリジンポリシーによる遮断がありません。別サイトのページが接続を開くと、読み取りまでできてしまいます。

したがって、サーバーが接続の時点で `Origin` を確かめる必要があります。このプロジェクトは、使っているライブラリの既定の動作に任せ、**許可する設定を何も加えない**ことで守っています(`websocket.Accept(w, r, nil)`)。`SameSite=Strict` も、二重の守りとして効きます。

既定の動作に頼る場合は、それが変わったら気付けるようにテストを書いておくべきです([`TestStream_CrossOriginIsNotAccepted`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream_test.go#L125-L146))。

### 確認が、副作用の後にある

`Origin` の確認には、順序の上での弱点があります。[`handleStream`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L109-L139) は、次の順に進みます。

1. 配信の宛先として登録する(`Subscribe`)。Cookie と、[見分ける値](02-sessions.md#見分ける値-古いタブの問題)を確かめる。
2. 接続を受け付ける(`websocket.Accept`)。ここで、ライブラリが `Origin` を確かめる。

この順は変えられません。受け付けた後に登録すると、その隙間に届いたメッセージが欠けるからです([ADR-0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md))。すると、Cookie と見分ける値を揃えた要求は、別のオリジンからのものでも、**いったん登録されてから**拒否されます。接続は成り立たないので、メッセージは読まれません。しかし登録は利用者をオンラインにするので、その利用者は、拒否の後も猶予の30秒の間、会話の相手に「オンライン」と示されます。

これを第三者のサイトが起こせないのは、見分ける値を読めないからです。この値は、ログインしたタブの JavaScript の変数にだけあります。つまり「第三者のサイトは、利用者をオンラインにできない」という性質は、`Origin` の確認ではなく、見分ける値に拠っています。

ハンドラーが登録の前にも `Origin` を確かめる形は、採られませんでした。ライブラリと同じ判定を、もう1か所に書くことになるためです(開発者の判断、2026-12-23。[アーキテクチャ概要](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/architecture.md)「ハンドラー」)。

確認より前に副作用が起きる箇所では、**どの前提がそれを無害にしているか**を突き止め、書き残しておく。前提が変わったときに、ここを見直せるようにするためです。

## DNS rebinding: 同一オリジンの前提を崩す

これまでの防御は、すべて「オリジンが違う」ことを手がかりにしています。DNS rebinding は、その前提を崩します。

```mermaid
sequenceDiagram
  participant V as 被害者のブラウザ
  participant D as 攻撃者の DNS
  participant L as 被害者の localhost:8080
  V->>D: evil.example の IP は
  D-->>V: 攻撃者のサーバーの IP(短い有効期間)
  Note over V: ページとスクリプトを読み込む
  V->>D: evil.example の IP は(再び)
  D-->>V: 127.0.0.1
  V->>L: GET http://evil.example:8080/api/…
  Note over V,L: ブラウザから見ると、同じオリジンのまま
```

ブラウザにとっては、ずっと `evil.example` と話しているだけなので、応答も読めます。`Origin` と `Host` も一致するので、CSRF の防御も素通りします。ローカルで動く開発用のサーバーは、この攻撃の格好の標的です。

見破る手がかりは1つ。`Host` ヘッダーには `evil.example` と書かれています。

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L136-L157)(L136〜L157)

```go
// checkHost は、要求が宛てた名前(Host)が、受け付ける名前の、どれとも一致しない要求を、拒否する。
//
// 第三者のドメインの名前解決の結果を、サーバーのアドレスへ向け直す攻撃(DNS rebinding)を、拒むためである(ADR-0005)。
func (h *Handler) checkHost(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if _, ok := h.allowedHosts[hostName(r.Host)]; !ok {
			writeError(w, http.StatusForbidden, codeForbidden)
			return
		}
		next.ServeHTTP(w, r)
	})
}

// hostName は、Host から、ポートの番号を除き、小文字に揃える。
func hostName(hostport string) string {
	host := hostport
	if h, _, err := net.SplitHostPort(hostport); err == nil {
		host = h
	}
	host = strings.TrimSuffix(strings.TrimPrefix(host, "["), "]")
	return strings.ToLower(host)
}
```

受け付ける名前を列挙し、それ以外は配布物も含めてすべて拒否します。**許すものを列挙する**方式なので、知らない名前は自動的に拒否されます。

テストでは `localhost.evil.example` や `127.0.0.1.evil.example` も試しています。「`localhost` で始まるか」という前方一致で実装すると、すり抜けられてしまうからです。

## XSS: 入力がプログラムとして動く

メッセージに `<img src=x onerror="…">` と書かれたとき、相手の画面で実行されてはいけません。

Svelte は、`{message.body}` と書いた値を自動で**文字として**表示します。HTML として埋め込むには `{@html …}` と明示する必要があり、このプロジェクトでは ESLint の規則(`svelte/no-at-html-tags`)で禁止しています。

E2E テストは、実際のブラウザでタグやスクリプトを含む本文を送り、次を確かめます([`security.spec.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/e2e/tests/security.spec.ts#L17-L48))。

- 入力した通りの文字として表示される。
- 本文から要素が1つも作られていない。
- スクリプトが実行されていない。

**サーバーで `<` を除去しない**ことにも気付いてください。本文は入力されたまま保管します。「`a < b` ならば」という普通の文章を壊さないためです。無害化は、表示する場所が、その文脈に合わせて行います。

制御文字と、表示の向きを変える文字(U+202E など)だけは、サーバーが拒否します。文章の見た目を偽装する悪用を防ぐためです。

## 外部のスクリプトを読み込まない

CDN からスクリプトを読み込むと、その配信元が乗っ取られたときに、アプリの中で任意のコードが動きます。このプロジェクトは、すべてをビルド時にまとめ、実行時には外部から何も取得しません。

[`check-external-refs.sh`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/scripts/check-external-refs.sh) が、ビルド結果に外部の URL が含まれていないかを検査します。フレームワークがエラー文に含む説明ページの URL など、読み込みに使われないものだけを、理由つきの一覧で許しています。

## まだないもの

この雛形はローカル環境専用の段階です。公開する前に、少なくとも次が要ります。

- HTTPS と、Cookie の `Secure` 属性
- Content-Security-Policy などのセキュリティヘッダー(現在のコードには設定がない)
- リバースプロキシを置く場合の、Host と送信元アドレスの扱いの見直し
