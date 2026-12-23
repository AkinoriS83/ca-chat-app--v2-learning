# 3. ドメイン

パッケージ: [`server/internal/domain`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/server/internal/domain)

ドメインは一番内側の層です。利用者、会話、メッセージという概念と、それらが**どんな操作から見ても常に満たす規則**を置きます。

このパッケージの `import` は標準ライブラリだけです。`net/http` も `database/sql` もありません。それだけでなく、次のことも**知りません**。

- 今が何時か(時刻は引数で受け取る)
- 乱数の作り方(乱数も引数で受け取る)
- 誰が操作しているか
- 自分の値が、どこに、どう保持されるか(DB か、メモリか)

知らないことが多いほど、テストは簡単になり、変更の影響は小さくなります。

## 全体像

| ファイル | 置いてあるもの |
|---|---|
| [`user.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/user.go) | `UserID`(と、その形の判定 `ParseUserID`)、`User`(プロフィール)、`Account`(認証情報つき)、`SecretHash` |
| [`input.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/input.go) | `Contact`、`Handle`、`DisplayName`、`Secret` と、それぞれの検証 |
| [`body.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/body.go) | メッセージの本文 `Body` と検証 |
| [`pair.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/pair.go) | 1on1 会話の2人 `Pair` |
| [`conversation.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/conversation.go) | ある利用者から見た会話 `Conversation` と、一覧の並びの値 `ConversationRank` |
| [`message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/message.go) | 保管前の `Draft`、保管後の `Message` |
| [`sendid.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/sendid.go) | 送信の識別子(冪等キー)`SendID` |
| [`credential.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential.go) | 資格、申し込み、ログイン状態と有効期限 |
| [`ratelimit.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/ratelimit.go) | レート制限の値 |
| [`language.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/language.go) | 対応する言語 |
| [`presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/presence.go) | オンラインかどうかの状態 `Presence` と、その変わり方 |

## 手法1: 不正な値を、型で締め出す

最小の例が [`pair.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/pair.go) です。1on1 会話には、2つの規則があります。

- 自分自身とは会話できない。
- 同じ2人の会話は1つだけ。「アリスとボブ」も「ボブとアリス」も同じ会話である。

[`server/internal/domain/pair.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/pair.go#L5-L25)(L5〜L25)

```go
// ErrSelfPair は、自分自身を、1on1会話の相手にしようとした(WS-07)。
var ErrSelfPair = errors.New("domain: 自分自身は、会話の相手にできない")

// Pair は、1on1会話の2人。順序を持たない。
//
// 同じ2人からは、どちらを先に渡しても、同じ値になる(WS-06、WS-D8)。
// 値を比べられる(==)ため、同じ2人の間の会話を、1つに決める手掛かりになる。
type Pair struct {
	low, high UserID
}

// NewPair は、2人を、決まった順に並べ直して保持する。
func NewPair(a, b UserID) (Pair, error) {
	if a == b {
		return Pair{}, ErrSelfPair
	}
	if a > b {
		a, b = b, a
	}
	return Pair{low: a, high: b}, nil
}
```

見るべき点が3つあります。

**フィールドが非公開(`low`, `high`)。** パッケージの外から `Pair{low: "a", high: "a"}` とは書けません。`Pair` を手に入れる普通の方法は `NewPair` だけです。したがって**ゼロ値を除けば、`Pair` があるならば自分自身との会話ではない**と言い切れます。受け取る側が確認し直す必要はありません。

**並べ直して保持する。** 渡す順番によらず同じ値になるので、Go の `==` で「同じ会話か」を比べられます。map のキーにもなります。

**この規則は DB の制約にまで届いている。** `conversations` 表は `UNIQUE (user_low, user_high)` を持ちます。順序が正規化されているからこそ、単純な一意制約だけで「同じ2人の会話は1つ」を保証できます([スキーマと SQL](../03-database/02-schema-and-sql.md))。

このように、値の等しさで比べられ、作る時点で規則を満たす小さな型を、**値オブジェクト**と呼びます。

## 手法2: 検証は、生成と一体にする

「検証関数」を別に用意すると、呼び忘れが起きます。このプロジェクトでは、検証を通らないと型の値が手に入りません。

[`server/internal/domain/input.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/input.go#L71-L96)(L71〜L96)

```go
// Handle は、検証を通った識別名。英字の大文字を、小文字に揃えた形で持つ。
type Handle struct {
	value string
}

// NewHandle は、揃えて、検証する(RL-D3)。
func NewHandle(raw string) (Handle, error) {
	value := lowerASCII(raw)
	// 使える文字は、どれも、1バイトであるため、バイトの数が、文字の数になる。
	if len(value) < MinHandleLength || len(value) > MaxHandleLength {
		return Handle{}, ErrHandleInvalid
	}
	for i := 0; i < len(value); i++ {
		c := value[i]
		if (c < 'a' || c > 'z') && (c < '0' || c > '9') && c != '_' {
			return Handle{}, ErrHandleInvalid
		}
	}
	return Handle{value: value}, nil
}

// RestoreHandle は、保管した値から、識別名を再現する。検証を、やり直さない。保管からの再現に限って使う。
func RestoreHandle(stored string) Handle { return Handle{value: stored} }

// String は、識別名を、文字列で返す。
func (h Handle) String() string { return h.value }
```

`string` のまま持ち回る場合と比べてみてください。

| | `handle string` | `handle domain.Handle` |
|---|---|---|
| 検証済みか | 呼び出し履歴をたどらないと分からない | 型を見れば分かる |
| 大文字小文字 | 比較のたびに気にする | 生成時に小文字へ統一済み |
| 取り違え | 表示名を渡してもコンパイルが通る | 型が違うのでコンパイルエラー |

出力ポートの `FindByHandle(ctx, handle domain.Handle)` は、型によって「検証と正規化が済んだ識別名だけを受け取る」と宣言しています。「大文字で検索したら見つからない」という類いの不具合は、ここで防がれます。

### 検証の順序にも意味がある

本文の検証は、拒否の理由を区別します。複数の理由に当てはまるとき、どれを返すかまで決めてあります。

[`server/internal/domain/body.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/body.go#L25-L55)(L25〜L55)

```go
// NewBody は、改行を揃えて、検証する(WS-D4)。
//
// 複数の理由に当たる本文は、使えない文字、空、長さの順で、最初に当たった理由で拒否する。
// 使えない文字を、最初に確かめるのは、正しくない並びを含む文字列は、符号位置を数えられないためである。
// 空を、長さより先に確かめるのは、上限を超える数の空白だけからなる本文を、「空である」と示すためである。
func NewBody(raw string) (Body, error) {
	text := strings.ReplaceAll(raw, "\r\n", "\n")
	text = strings.ReplaceAll(text, "\r", "\n")

	if !utf8.ValidString(text) {
		return Body{}, ErrBodyInvalidChar
	}
	blank := true
	count := 0
	for _, r := range text {
		if isForbidden(r) {
			return Body{}, ErrBodyInvalidChar
		}
		if !isBlank(r) {
			blank = false
		}
		count++
	}
	if blank {
		return Body{}, ErrBodyEmpty
	}
	if count > MaxBodyLength {
		return Body{}, ErrBodyTooLong
	}
	return Body{text: text}, nil
}
```

コメントが理由を説明しています。空白だけが5,000文字並んだ本文には、「長すぎる」ではなく「空である」と伝えたい。だから空の判定を先に行います。

長さは Go の `len`(バイト数)ではなく、Unicode の符号位置の数で数えています。`for _, r := range text` は1文字(rune)ずつ進むので、日本語でも4,000文字が4,000と数えられます。

## 手法3: 検証と再現を分ける

値オブジェクトを使い始めると、必ず直面する問題があります。**DB から読んだ値を、もう一度検証すべきか?**

このプロジェクトの答えは「しない」です。再現のための関数が別に用意されています。

[`server/internal/domain/body.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/body.go#L57-L63)(L57〜L63)

```go
// RestoreBody は、保管した値から、本文を再現する。検証を、やり直さない。
//
// 保管からの再現に限って使う。規則を改めた後も、保管済みのメッセージを、読めるようにするためである。
func RestoreBody(stored string) Body { return Body{text: stored} }

// String は、本文を、文字列で返す。
func (b Body) String() string { return b.text }
```

理由は、規則が将来変わるからです。上限を4,000文字から2,000文字に縮めたとします。読み込み時にも検証していると、過去に保管した3,000文字のメッセージが読めなくなります。検証すべきなのは**新しく入ってくる値**であって、すでに受け入れた事実ではありません。

代わりに、`Restore` 系の関数は検証を迂回する抜け道にもなります。言語の機能では使う場所を制限できないので、「保管からの再現に限る」と決め、レビューで確かめる事項に挙げています。

## 手法4: 危険な値の取り出しを、目立たせる

パスワードを表す `Secret` には、`String()` メソッドがありません。

[`server/internal/domain/input.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/input.go#L135-L165)(L135〜L165)

```go
// Secret は、検証を通った秘密。揃えない。
//
// 中身を取り出す操作は、Reveal だけである。ログと、書式の指定に、誤って渡した場合は、Format が、決まった文字列を書く(RL-26)。
// Format がなければ、fmt と slog は、公開しない項目の中身を、そのまま書く。
// ほかの構造体の、公開しない項目に入れて、その構造体ごと渡した場合は、Format が呼ばれず、中身が現れる。
type Secret struct {
	value string
}

// maskedSecret は、秘密の代わりに書く文字列。
const maskedSecret = "(秘密)"

// NewSecret は、検証する(RL-D3)。
func NewSecret(raw string) (Secret, error) {
	// 使える文字は、どれも、1バイトであるため、バイトの数が、文字の数になる。
	if len(raw) < MinSecretLength || len(raw) > MaxSecretLength {
		return Secret{}, ErrSecretInvalid
	}
	for i := 0; i < len(raw); i++ {
		if raw[i] < 0x20 || raw[i] > 0x7E {
			return Secret{}, ErrSecretInvalid
		}
	}
	return Secret{value: raw}, nil
}

// Reveal は、秘密を、文字列で返す。使うのは、秘密のアダプターの、変換だけである。
func (s Secret) Reveal() string { return s.value }

// Format は、どの書式でも、中身ではなく、決まった文字列を書く(fmt.Formatter の実装)。
func (s Secret) Format(f fmt.State, _ rune) { _, _ = io.WriteString(f, maskedSecret) }
```

Go の `fmt` やログのライブラリは、`String()` を持つ値を見つけると自動で呼びます。取り出す操作の名前を `Reveal`(明かす)にしておけば、自動では呼ばれず、コードに書いたときも「危ないことをしている」と目に留まります。秘密を使っている場所を検索するのも簡単です。

最後の `Format` は、`String()` を付けないだけでは防げなかったために加えたものです。次に、その経緯を述べます。

### 落とし穴: String() を付けないだけでは、防げない

多言語対応の完了時点(コミット `24e8fc1`)の `Secret` には、`Format` がありませんでした。コメントは「文字列に直す操作を、String としないのは、ログと、書式の指定に、誤って渡した場合に、中身が現れないようにするためである」と述べていました。ところが、実際に動かすと中身が出ました。

```console
fmt.Printf("%v", secret)
  → {my-password-1}
slog(TextHandler)の Info("x", "secret", secret)
  → level=INFO msg=x secret={value:my-password-1}
```

Go の `fmt` は、`String()` がない構造体を見つけると、**非公開フィールドの中身をそのまま表示する**からです。非公開という指定が止めるのは、別のパッケージのコードからの参照だけで、`fmt` の表示は止まりません。

では `String()` で伏せ字を返せばよいかというと、それも不十分です。3つの書き方を比べます。

| 書式 | 何も付けない | 伏せ字の `String()` | 伏せ字の `Format()` |
|---|---|---|---|
| `%v`、`%s`、`slog` | 漏れる | 防げる | 防げる |
| `%#v` | 漏れる | 漏れる(`GoString()` も要る) | 防げる |
| `%d`(誤った書式) | 漏れる | **漏れる** | 防げる |

`fmt.Formatter` インターフェイスの `Format` は、どの書式でも呼ばれます。上の抜粋の最後の `Format` が、それです。

この資料を作る過程で見つかった問題で、[コミット `a226c65`](https://github.com/AkinoriS83/ca-chat-app-v2/commit/a226c65) で、`Secret` と、次に述べる `Credential` の両方に `Format` が加えられました(2026-12-17)。この資料が基準にする `v0.1.1` は、この修正を含みます。

学べることが2つあります。

- **コメントは、動作を保証しない。** 「現れない」と書くなら、それを確かめるテストも書く。修正では、各書式と `slog` に渡して中身が現れないことを確かめるテストが、一緒に加えられている。
- **型による防御にも、限界がある。** 別の構造体の**非公開**フィールドに入れて、その構造体ごと表示すると、`Format` も呼ばれず中身が出る。だから「秘密がログに現れないこと」を通しで確かめるテスト(`TestRecordsAndResponsesHideSecrets`)が、引き続き重要になる。

なお、`Secret` や `Credential` をログに渡しているコードは、修正前にも見つかっていません。実際に漏れていたのではなく、防御の柵に穴が空いていた、という話です。

### トークンと、その変換後の値を、別の型にする

`Credential`(セッショントークン)も同じ作りです。[`credential.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential.go#L20-L62) では、トークンと、それを SHA-256 で変換した `CredentialDigest` を別の型にしています。保管の出力ポートは `CredentialDigest` しか受け取らないので、**生のトークンを DB に保存するコードは、型が合わず書けません**。

## 手法5: 閉じた選択肢を型で表す

対応言語は日本語と英語の2つです。Go には他の言語のような列挙型がないので、非公開フィールドを持つ構造体で表しています。

[`server/internal/domain/language.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/language.go#L7-L27)(L7〜L27)

```go
type Language struct {
	code string
}

// 対応する言語。
var (
	LanguageJapanese = Language{code: "ja"}
	LanguageEnglish  = Language{code: "en"}
)

// ParseLanguage は、value が、「ja」か「en」と、完全に一致する場合にだけ、言語を返す(ML-D3)。
// 大文字と小文字の違い、地域を付けた値(「ja-JP」など)は、一致しない。一致しない場合の扱いは、呼ぶ側が決める。
func ParseLanguage(value string) (Language, bool) {
	switch value {
	case LanguageJapanese.code:
		return LanguageJapanese, true
	case LanguageEnglish.code:
		return LanguageEnglish, true
	}
	return Language{}, false
}
```

`type Language string` と定義すると、どこからでも `Language("fr")` と書けてしまいます。構造体と非公開フィールドの組み合わせなら、パッケージの外から作れる値は `LanguageJapanese`、`LanguageEnglish`、そしてゼロ値だけです。

設計上の見どころは `ParseLanguage` が**一致しなかったことを呼び出し側に伝える**点です。「対応していなければ英語にする」という処理は、ここには書かれていません。それは「登録の案内を送る」という操作の規則であって、「対応する言語」という概念の規則ではないからです。その判断はユースケースにあります。

## 手法6: 時刻と乱数を、外から受け取る

[`server/internal/domain/credential.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential.go#L85-L93)(L85〜L93)

```go
// Session は、ログイン状態。
type Session struct {
	Mark      SessionMark
	User      User
	ExpiresAt time.Time
}

// ValidAt は、t の時点で、有効期限の内であるかを返す。期限の時刻ちょうどは、無効である(RL-17)。
func (s Session) ValidAt(t time.Time) bool { return t.Before(s.ExpiresAt) }
```

`ValidAt` は `time.Now()` を呼ばず、判定する時刻を引数で受け取ります。だから「14日ちょうどで無効になる」という境界のテストを、14日待たずに書けます。

`NewCredential(entropy [32]byte)` も同じ考え方です。乱数の**使い方**(32バイトを Base64 で表す)はドメインの規則、乱数の**取得**はその外側の仕事、と分けています。引数の型が `[]byte` ではなく `[32]byte` なので、長さの足りない乱数を渡すとコンパイルエラーになります。

## 手法7: 状態の変わり方を、値から値への関数にする

ここまでの型は、作った後に変わりません。プレゼンス(相手がオンラインかどうか)は違います。接続が増える、減る、ログアウトする、時間が経つ、という出来事のたびに変わる**状態**です。しかも規則が込み入っています。

- 接続が1つでもあれば、オンライン。
- 最後の接続を失っても、30秒の猶予の間はオンラインのまま(ページの読み込み直しや、短い切断のたびに、オフラインと示さないように)。
- ログアウトでは、ほかの端末に接続がなければ、猶予を置かずにオフライン。
- 有効期限が来たログイン状態の接続は、残っていても数えない。

この状態を表す型が `Presence` です。

[`server/internal/domain/presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/presence.go#L8-L25)(L8〜L25)

```go
// PresenceGrace は、最後の接続を失ってから、オフラインとするまでの時間(PS-D2)。
const PresenceGrace = 30 * time.Second

// Presence は、ある利用者が、オンラインかどうかの状態(ADR-0024「保持するもの」)。
//
// 何もない値は、オフラインで、番号が 0 の状態である。値として扱い、変わり方は、受け取った値を、書き換えない。
// 同じ状態に、同じ変わり方を当てれば、同じ結果になる。
// 最後にオンラインであった時点は、持たない(PS-16)。
type Presence struct {
	online bool
	// graceUntil は、猶予の終わる時点。猶予の間でなければ、何もない値である。
	graceUntil time.Time
	// seq は、オンラインとオフラインが入れ替わるたびに、1つ増える番号。1つの番号は、1つの状態だけを指す。
	seq uint64
	// joined は、数えている登録。無効にする出来事が、ログイン状態を単位とするため、見分ける値ごとに持つ。
	// 状態の値の間で、共有することがあるため、書き換えずに、写しを作って替える。
	joined map[SessionMark]joinedSession
}
```

変わり方は、出来事ごとのメソッドになっています。接続が1つ減ったときの `Left` を見ます。

[`server/internal/domain/presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/presence.go#L58-L75)(L58〜L75)

```go
// Left は、そのログイン状態の登録を、1つ除く。オンラインの利用者に、登録が、ほかになければ、猶予を始める。
// 状態にない登録(有効期限の到来で、既に除いたものなど)では、時間の経過のほかに、何も変えない。
func (p Presence) Left(session SessionMark, at time.Time) (Presence, bool) {
	next, _ := p.Elapsed(at)
	if entry, ok := next.joined[session]; ok {
		next.joined = cloneJoined(next.joined)
		if entry.count > 1 {
			entry.count--
			next.joined[session] = entry
		} else {
			delete(next.joined, session)
		}
		if len(next.joined) == 0 {
			next.graceUntil = at.Add(PresenceGrace)
		}
	}
	return next, next.seq != p.seq
}
```

手法1〜6の組み合わせであることに気付くでしょう。

- **フィールドは、すべて非公開。** 外から読めるのは `Online()` と `Seq()` だけ。「オンラインなのに登録が0件で、猶予もない」といった矛盾した状態を、パッケージの外からは作れない。
- **時刻は、引数で受け取る。** どのメソッドも、まず `Elapsed(at)` で「`at` までの時間の経過」を当ててから、出来事を当てる。`time.Now()` も、タイマーも、ドメインにはない。
- **受け取った値を、書き換えない。** レシーバーが値(`p Presence`)なので、`next` は写しである。中の map だけは写しでも共有されるため、`cloneJoined` で複製してから変える。結果は「次の状態」と「番号が進んだか(=見る側に知らせる変化があったか)」の組で返る。
- **猶予の長さ(`PresenceGrace`)も、ここにある。** 30秒という値と、それをどう当てるかが、同じファイルで読める。

`Joined`、`Left`、`SessionEnded`、`Elapsed` は、どれも「今の状態を受け取り、次の状態を返す」だけの関数です。同じ状態に同じ引数を渡せば、何度呼んでも同じ結果になります。そのおかげで、「30秒ちょうどでオフラインになり、その1ナノ秒前はオンラインである」「同じログイン状態で開いた2つのタブの片方を閉じても、猶予は始まらない」といった規則を、接続も待ち時間もなしにテストできます(`presence_test.go`)。

では、この状態は**誰が持つ**のでしょうか。ドメインは、それを知りません。実際に保持するのは、プロセスのメモリを使う配信アダプターです。アダプターは状態の中身を見ずに、ユースケースから渡された「変わり方」を当てて、結果に置き換えるだけです。DB の行を `Restore` で再現するのとは別の形で、「規則は内側、保持は外側」を成り立たせています。境界の形は [4. ポート](04-ports.md#関数を渡す出力ポート) で、アダプターの側は [7. 出力側アダプター](07-outbound-adapters.md) で見ます。

## ドメインに置くか、迷うもの

すべてがきれいに分類できるわけではありません。実際に迷った例が記録に残っています。

**レート制限の値(`LimitLoginFailurePerContact` など)。** 「ログインの失敗は15分に10回まで」はどの操作に当てるかという話なので、ユースケースに置きたくなります。しかし出力ポートの `RateLimiter` がこの型を使い、出力ポートはユースケースを `import` できません。結果としてドメインに置かれました([O-10](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

**メッセージの位置と送信日時。** 「会話ごとに1から始まる連番」という規則はドメインの概念に見えますが、採番は書き込みと切り離せません。そこで規則を**出力ポートの約束**として書き、採番は保管アダプターが行う、と分けています([O-4](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

**プレゼンスの判定。** 手法7の形は、最初の案ではありません。最初の案では、配信アダプターが、渡された時刻を猶予の終わりや有効期限と比べて、状態を決めていました。レート制限のアダプターが、渡された上限と時刻で数えるのと同じ分け方です。しかし今回アダプターに出ていくのは、比較1つではなく、状態の変わり方の全体でした。「出力側アダプターは、規則による判定をしない」という決まりに収まるのかがレビューで問われ、変わり方をドメインの型に移す今の形に改められました([O-22](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md)、[ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md))。

原則から機械的に答えが出ない場面では、理由を書き残して決める。それが現実的な進め方です。

## これは「貧血」なドメインモデルか

`User` や `Message` にはメソッドがほとんどなく、データの入れ物に見えます。この形は、規則が外に漏れ出している場合には「ドメインモデル貧血症」と批判されます。

このプロジェクトでは、規則は値オブジェクト(`Pair`、`Body`、`Handle`)と判定(`ValidAt`)、そして状態の変わり方(`Presence`)に入っています。`Presence` は、項目をすべて隠して振る舞いだけを見せる、このパッケージで最も「貧血でない」型です。規則が多い概念には、相応の振る舞いが付いています。一方、`Message` に振る舞いがないのは、送った後に変わる機能がまだないからです。編集や削除がフェーズ2で加われば、`Message` にも規則が増えるでしょう。必要になる前に、それらしいメソッドを生やすことはしていません。

## 確認してみよう

1. `NewPair("alice", "bob") == NewPair("bob", "alice")` が(エラーを除いて)成り立つのはなぜですか。
2. `domain.Handle{}` というゼロ値は、パッケージの外から作れます。これは問題になりますか。
3. メッセージの送信には「1分に60件まで」という上限があります。この値と、「いつ数えるか」の判定と、数える実装は、それぞれどこにありますか。
4. `Presence.Left` の中で `cloneJoined` を呼ばずに、`next.joined` を直接書き換えると、何が起こりえますか。

<details>
<summary>考え方の例</summary>

1. `NewPair` が大小で並べ直してから保持するので、内部の値が同じになります。構造体の `==` は全フィールドの比較です。
2. ゼロ値は作れますが、空文字の識別名は検証を通らないため DB に存在せず、検索しても見つかりません。型で完全に防ぐことはできないので、ゼロ値が来ても安全側に倒れるようにするのが Go での現実的な落としどころです。`Language` のゼロ値について、コードが「どちらの言語でもない」と明記し、案内アダプターが失敗として返すのも同じ考え方です。
3. 値は `domain/ratelimit.go` の `LimitSendPerUser` です。いつ数えるか(再送の判定の後、相手と本文の検証の前)は、ユースケースの `SendMessage` が決めています。数える実装は `memratelimit` にあり、どの操作の上限かを知りません。この上限は後から加えられましたが、出力ポートと `memratelimit` は変えずに済みました([O-19](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。
4. Go の map は参照なので、`next := p` で構造体を写しても、`joined` は元の値と同じ map を指します。直接書き換えると、**呼び出した側が持っている元の状態まで変わります**。「受け取った値を書き換えない」という約束が破れ、変化があったかどうか(`next.seq != p.seq`)の比較や、同じ状態に2度当てたときの結果が、当てにならなくなります。

</details>

次は、内と外の境界そのものを見ます。→ [4. ポート](04-ports.md)
