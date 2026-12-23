# セッションと資格

ファイル: [`domain/credential.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential.go)、[`usecase/session.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/session.go)、決定は [ADR-0013](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0013-login-state.md)

ログインした後、「この要求は誰のものか」をどう見分けるか。このプロジェクトは、**推測できないトークンを Cookie に入れ、サーバー側で状態を持つ**、昔からある方式を選びました。

## JWT にしなかった理由

JWT のような署名つきトークンは、サーバーが状態を持たなくて済むのが魅力です。しかし要件と合いませんでした。

| 要件 | サーバー側のセッション | 署名つきトークン |
|---|---|---|
| ログアウトしたら、即座に使えなくする | 行を消すだけ | 有効期限まで使える。無効化リストを持てば、結局は状態を持つ |
| 無効になったことを、開いているタブに知らせる | 無効にした時点が分かる | 分からない |
| 鍵の管理 | 不要 | 署名鍵の保管と交換が要る |
| 要求ごとの DB への問い合わせ | 1回要る | 不要 |

「状態を持たないのが正しい」のではなく、**要件が状態を必要とするか**で決まります。

## トークンの作り方と保管

[`server/internal/domain/credential.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential.go#L20-L62)(L20〜L62)

```go
// Credential は、資格。ログイン状態を示す資格と、確認のための資格は、同じ形である。
//
// サーバーが作る資格は、256ビットの乱数を、URL に使える Base64(詰め物なし、43文字)で表す。
// 保管先には、資格そのものを置かず、変換した値(Digest)だけを置く(ADR-0013「保管する形」)。
// 中身を取り出す操作は、Reveal だけである。ログと、書式の指定に、誤って渡した場合の扱いは、Secret と同じである(RL-26)。
type Credential struct {
	value string
}

// maskedCredential は、資格の代わりに書く文字列。
const maskedCredential = "(資格)"

// NewCredential は、乱数から、資格を作る。
func NewCredential(entropy [32]byte) Credential {
	return Credential{value: base64.RawURLEncoding.EncodeToString(entropy[:])}
}

// PresentedCredential は、端末が示した値を、資格として扱う。形を、確かめない。
// 正しくない値は、変換した値で、何も引けない。
func PresentedCredential(raw string) Credential { return Credential{value: raw} }

// Reveal は、資格を、文字列で返す。渡してよいのは、Cookie と、案内の行き先だけである(RL-26)。
func (c Credential) Reveal() string { return c.value }

// Format は、どの書式でも、中身ではなく、決まった文字列を書く(fmt.Formatter の実装)。
func (c Credential) Format(f fmt.State, _ rune) { _, _ = io.WriteString(f, maskedCredential) }

// Digest は、資格を、一方向に変換する(SHA-256、16進の64文字)。
func (c Credential) Digest() CredentialDigest {
	sum := sha256.Sum256([]byte(c.value))
	return CredentialDigest{value: hex.EncodeToString(sum[:])}
}

// CredentialDigest は、変換した資格。保管の出力ポートは、この値だけを受け取る。
type CredentialDigest struct {
	value string
}

// RestoreCredentialDigest は、保管した値から、変換した資格を再現する。保管からの再現に限って使う。
func RestoreCredentialDigest(stored string) CredentialDigest { return CredentialDigest{value: stored} }

// String は、変換した資格を、文字列で返す。
func (d CredentialDigest) String() string { return d.value }
```

- **256ビットの乱数。** 総当たりは現実的に不可能。
- **`crypto/rand` を使う。** `math/rand` は予測できるので、セキュリティの用途に使ってはならない。
- **DB には SHA-256 の値だけを置く。** DB やバックアップが漏れても、そこからトークンは作れない。

「パスワードには Argon2id なのに、なぜトークンには SHA-256 でよいのか」は、よい問いです。パスワードは人が選ぶので候補が絞れますが、256ビットの乱数には候補がありません。総当たりが不可能なものに、遅い関数は要らないのです。要求のたびに照合するので、速いことはむしろ必要です。

登録の案内に含まれるトークンも、同じ型 `Credential` を使っています。

## Cookie の属性

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L175-L184)(L175〜L184)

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
```

| 属性 | 効果 |
|---|---|
| `HttpOnly` | JavaScript から読めない。XSS があってもトークンを盗まれにくい |
| `SameSite=Strict` | 別サイトから発生した要求には付かない。CSRF への強い防御 |
| `Path=/` | すべての経路で送る |
| `Domain` を付けない | 応答したホストにだけ送る。サブドメインに広がらない |
| `Expires` | 14日。ブラウザを閉じても残る |
| `Secure`(未設定) | HTTPS でだけ送る |

`Secure` がないのは、今は暗号化のないローカル環境専用だからです。**公開するなら必須**で、環境を整える段階で加えることが決まっています。この雛形をそのまま公開してはいけない理由の1つです。

`SameSite=Strict` には「別サイトのリンクから開いた最初の要求に Cookie が付かない」という副作用があります。このアプリは、最初の要求では誰にでも同じ HTML を返し、ログイン状態は開いた後の `fetch` で確かめるので、影響を受けません。

## 有効期限は延ばさない

ログインから14日で必ず切れます。操作するたびに延ばす方式(スライディング)ではありません。盗まれたトークンがいつまでも使い続けられるのを防げる反面、毎日使う人も2週間に1度はログインし直すことになります。

期限切れの検出は、4か所で行われています。

| 場所 | いつ | 何をするか |
|---|---|---|
| `resolveSession` | 操作のたび | 操作を拒否する |
| `sessionSink` | メッセージやプレゼンスの変化を届ける直前 | 届けずに、無効になったことをタブに知らせる |
| `Sweep` | 1分ごと | 期限切れの行を消して、開いているタブに知らせる |
| `Presence.Elapsed`(ドメイン) | 1秒ごと(`AdvancePresence` が当てる) | 期限切れのセッションの接続を数えるのをやめ、ほかに接続がなければ利用者をオフラインにする |

同じ「期限が切れた」でも、守るものが違うので検出する場所も違います。操作と配信は**その場で**止める必要があるので、使う時点で確かめます。DB の行の掃除は急がないので、1分ごとの定期処理に任せます。ただし、メッセージが届かないタブへの知らせはこの `Sweep` を待つため、最大で1分遅れます。

4つ目は、プレゼンス(相手がオンラインかどうかの表示)のためのものです。期限が切れたのに「オンライン」と表示され続けては困るので、有効期限はオンラインかどうかの状態の側にも持たせ、時刻だけで判定できるようにしてあります([ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md))。

## ログインのたびに、新しいトークンを

ログイン前にブラウザが持っていたトークンを、ログイン後も使い続けてはいけません。攻撃者が自分の知っているトークンを被害者のブラウザに仕込み、被害者がログインするのを待つ攻撃(**セッション固定**)が成り立つからです。

このプロジェクトは、ログインのたびに新しいトークンを作ります。要求に付いていた古いトークンは、新しいセッションの根拠には**使わず**、「同じブラウザの前のセッションを無効にする」ためだけに使います。

## 見分ける値: 古いタブの問題

Cookie はブラウザに1つで、全部のタブが共有します。ここから、見落としやすい問題が生まれます。

1. タブ1でアリスがログインし、ボブとの会話を開いている。
2. 同じブラウザのタブ2で、キャロルがログインする。Cookie はキャロルのものに置き換わる。
3. タブ1の画面はアリスのまま。ここで送信すると、Cookie はキャロルなので、**キャロルとして**送られてしまう。

共有の PC でありがちな状況です。対策として、セッションごとに Cookie とは別の値 `SessionMark` を持たせました。

```mermaid
sequenceDiagram
  participant T1 as タブ1(アリスの画面)
  participant S as サーバー
  participant T2 as タブ2
  T1->>S: ログイン(アリス)
  S-->>T1: Cookie=A、mark=a(画面の変数に保持)
  T2->>S: ログイン(キャロル)
  S-->>T2: Cookie=C、mark=c
  T1->>S: 送信(Cookie=C、mark=a)
  S-->>T1: 401(Cookie のセッションの mark は c なので不一致)
```

`mark` はタブの JavaScript の変数にだけあり、`X-Session-Mark` ヘッダーで送られます。サーバーは Cookie から引いたセッションの `mark` と比べます。

判定は、4つの条件を1つの `if` に並べただけです([`resolveSession`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/common.go#L48-L71))。どの条件で落ちても、応答は同じです。

`mark` は秘密ではありません。これだけを知っていても何もできないので、WebSocket の URL に載せても問題ないと判断されています。

**不一致のときに Cookie を消さない**点も重要です。消してしまうと、キャロルがログアウトさせられます。

## ログアウト

1. DB からセッションの行を消す。
2. 同じセッションで開いているすべてのタブに、WebSocket で知らせる。タブはログイン画面に替わり、表示していた会話を消す。
3. ほかの端末に接続が残っていなければ、利用者をその場でオフラインにし、会話の相手に届ける。
4. 応答で Cookie を破棄させる。

写し取られたトークンも、1 の時点で無効になります。ブラウザの Cookie を消すだけの「見かけのログアウト」ではありません。

3 には、タブを閉じただけの場合との違いがあります。接続が切れただけなら、ページの読み込み直しかもしれないので、30秒の猶予を置いてからオフラインにします。ログアウトは本人の明示的な操作なので、猶予を置きません(ほかの端末でログインしたままなら、オンラインのままです)。同じブラウザで別の人がログインして前のセッションが無効になる場合も、同じ扱いです。
