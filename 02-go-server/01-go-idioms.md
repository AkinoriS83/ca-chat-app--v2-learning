# Go の読み方

このプロジェクトのサーバーを読むのに必要な Go の要素を、実際に使われている箇所と合わせて説明します。文法の網羅ではなく、「この書き方は何のためか」に絞ります。

## なぜ Go か

[ADR-0002](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0002-server-language.md) が挙げる理由のうち、Clean Architecture との相性に関わるのは次の点です。

- ディレクトリ1つがパッケージ1つで、依存がすべて `import` に現れる。層の規則を機械的に検査しやすい。
- 循環する依存はコンパイルできない。
- インターフェイスの実装を宣言しなくてよい。外側が内側のインターフェイスを満たすのに、特別な仕組みが要らない。

標準ライブラリが充実しているのも特徴です。外部の依存物は、直接使うものが4つだけです([`go.mod`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/go.mod))。

| 依存物 | 用途 |
|---|---|
| `github.com/coder/websocket` | WebSocket |
| `github.com/jackc/pgx/v5` | PostgreSQL のドライバ |
| `modernc.org/sqlite` | SQLite のドライバ |
| `golang.org/x/crypto` | Argon2id |

## 公開と非公開は、頭文字で決まる

大文字で始まる名前は公開、小文字は非公開(同じパッケージの中だけ)です。

```go
type Pair struct {       // 公開
	low, high UserID     // 非公開: パッケージの外から読み書きできない
}
func NewPair(a, b UserID) (Pair, error) // 公開
```

値オブジェクトが成り立つのは、この規則のおかげです。非公開の範囲が「クラス」ではなく「パッケージ」である点が、Java や C# との違いです。

## インターフェイスは、暗黙に満たされる

`implements` の宣言はありません。メソッドが揃っていれば、その型はインターフェイスを満たします。

```go
type Sweep interface {
	Execute(ctx context.Context, in SweepInput) error
}
```

`Execute` を持つ型なら、何でも `Sweep` として渡せます。テストの偽物も、同じように書くだけです。

便利な反面、「満たしているつもりが、いなかった」に気付くのが遅れます。そこで、このプロジェクトのほぼすべての実装に次の1行が付いています。

```go
var _ outport.RateLimiter = (*Limiter)(nil)
```

`_` は「値を使わない」、`(*Limiter)(nil)` は「`*Limiter` 型の nil」です。実行時には何もせず、**コンパイル時に型の適合だけを確かめます**。

## エラーは値

例外はなく、失敗は戻り値で返します。

```go
user, found, err := s.Users().Find(ctx, id)
if err != nil {
	return fmt.Errorf("相手を引けなかった: %w", err)
}
```

### 3つの値を返す理由

`Find` は `(user, found, err)` を返します。「見つからない」はエラーでしょうか。このプロジェクトは**違う**と決めました。

| 状況 | `found` | `err` |
|---|---|---|
| 見つかった | `true` | `nil` |
| 見つからなかった(正常) | `false` | `nil` |
| DB に聞けなかった(異常) | `false` | 非 `nil` |

「見つからない」をエラーにすると、呼ぶ側が異常と取り違えやすくなります。ログイン状態の判定では、この区別が安全に直結します。見つからなければ拒否、聞けなければ処理の失敗です。

### 包む、調べる

- `%w` でエラーを包むと、文脈を足しながら元のエラーを保てる。
- `errors.Is(err, outport.ErrHandleTaken)` は、包まれた中に**特定の値**があるかを調べる。
- `errors.As(err, &rej)` は、包まれた中に**特定の型**があるかを調べ、取り出す。

[`server/internal/usecase/registration.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/registration.go#L172-L184)(L172〜L184)

```go
// 5. 申し込みを使用済みにして、利用者を作る。規則は、Register の約束にある(RL-07、RL-08)。
user := domain.User{ID: newUserID(), Handle: handle, DisplayName: displayName}
err = uc.accounts.Register(ctx, app.Digest, domain.Account{User: user, Contact: app.Contact, SecretHash: hash})
switch {
case errors.Is(err, outport.ErrApplicationNotFound):
	return rejected(inport.ReasonRegistrationInvalid)
case errors.Is(err, outport.ErrHandleTaken):
	return rejected(inport.ReasonHandleTaken)
case err != nil:
	return fmt.Errorf("利用者を作れなかった: %w", err)
}
uc.events.Record(ctx, outport.Event{Kind: outport.EventRegistrationCompleted, Source: in.Source, User: user.ID})
return nil
```

`switch` に式がない形は `if / else if` の連なりと同じです。

## defer は、後始末を近くに書く

```go
slot, err := uc.hasher.Acquire(ctx)
if err != nil { … }
defer slot.Release()
```

`defer` した呼び出しは、関数を抜けるときに必ず実行されます。途中で `return` しても、パニックが起きてもです。取得のすぐ次の行に解放を書けるので、書き忘れが減ります。

`Login` では、成功の経路だけ早めに `slot.Release()` を呼び、`defer` でも呼ばれます。2回呼んで大丈夫なのは、契約に「何度呼んでもよい」とあり、実装が `sync.Once` で守っているからです。

## context.Context

第1引数の `ctx` は、**取り消しと期限**を伝えます。ブラウザが接続を切ると、HTTP 要求の `ctx` が取り消され、それを受け取った DB への問い合わせも中断できます。

独自の値を運ぶこともできますが、このプロジェクトは「認証済みの利用者」を `ctx` に入れることをしていません。操作する側の情報は `Caller` という明示的な入力で渡します。関数のシグネチャを見れば、何が必要か分かるようにするためです。

## ジェネリクス

控えめに使われています。たとえばハンドラーのテストの偽物です。

[`server/internal/adapter/httpapi/fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/fakes_test.go#L22-L35)(L22〜L35)

```go
// fakeOp は、結果を持たない口(登録の申し込み、資格の確認、登録の完了、ログアウト)に、共通の部分。
type fakeOp[In any] struct {
	calls []In
	err   error
}

type fakeRequestRegistration struct {
	fakeOp[inport.RequestRegistrationInput]
}

func (f *fakeRequestRegistration) Execute(_ context.Context, in inport.RequestRegistrationInput) error {
	f.calls = append(f.calls, in)
	return f.err
}
```

入力の型だけが違う偽物の、共通部分をまとめています。本体のコードには出てきません。

## 埋め込み

上の例の `struct { fakeOp[…] }` のように、型名だけを書いたフィールドは**埋め込み**です。内側のフィールドやメソッドを、外側から直接使えます(`f.calls`)。継承ではなく、委譲の省略記法と考えると誤解がありません。

## 空の構造体とチャネル

`struct{}` は0バイトの値で、「値に意味はなく、存在だけが重要」なときに使います。

- `map[string]struct{}`: 集合(set)。`allowedHosts` など。
- `chan struct{}`: 合図だけを送るチャネル。`close(ch)` で、待っている全員に一斉に知らせられる。

詳しくは [並行処理](04-concurrency.md) へ。

## テストファイルの置き場所

`xxx_test.go` は、同じディレクトリに置きます。同じパッケージ名にすれば、非公開の名前にもアクセスできます。このプロジェクトのテストは、その形を採っています。

テストファイルの `import` も、層の規則の対象です。ハンドラーのテストがドメインを `import` すれば、違反になります。

## もっと学ぶには

- [A Tour of Go](https://go.dev/tour/): 公式の入門
- [Effective Go](https://go.dev/doc/effective_go): 書き方の指針
- [標準ライブラリの文書](https://pkg.go.dev/std)
