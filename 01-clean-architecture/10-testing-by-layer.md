# 10. 層ごとのテスト

Clean Architecture の利点として「テストしやすさ」がよく挙げられます。この章では、それが具体的にどういうことかを見ます。テストの道具そのものは [Go のテスト](../06-testing/01-go-testing.md) と [Vitest と Playwright](../06-testing/02-vitest-and-playwright.md) で扱います。

## 全体像

| 対象 | 外側の替え方 | 確かめること | 速さ |
|---|---|---|---|
| ドメイン | 何も要らない | 検証の境界、正規化、有効期限 | 5ミリ秒 |
| ユースケース | 出力ポートを偽の実装に | 判定の順序、拒否の理由、失敗時に**しない**こと | 13ミリ秒 |
| ハンドラー | 入力ポートを偽の実装に | JSON、Cookie、状態コード、送信元の確認 | 72ミリ秒 |
| 保管アダプター | 本物の DB(PostgreSQL と SQLite) | 契約の遵守、同時書き込み、SQL の正しさ | — |
| 組み立て(通し) | 本物の部品、SQLite のメモリ DB | つなぎ方、部品をまたぐ振る舞い | 3.7秒 |
| E2E | 本物のサーバーとブラウザ | 利用者から見た動作 | — |

速さは、この資料の作成時に1回実行した `go test` の表示です(`-race` なし)。「—」は、時間を測っていません。

内側ほど速く、失敗したときに原因が絞れます。外側ほど本物に近く、つなぎ間違いを見つけられます。どちらかではなく、**それぞれでしか確かめられないもの**を割り当てるのが要点です。

## ドメイン: 準備がゼロ

[`server/internal/domain/credential_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/domain/credential_test.go#L54-L73)(L54〜L73)

```go
// RL-08、RL-17: 有効期限の境界。期限の時刻ちょうどは、無効である。
func TestValidAt(t *testing.T) {
	issued := time.Date(2026, 12, 14, 4, 5, 6, 0, time.UTC)

	app := Application{ExpiresAt: issued.Add(ApplicationTTL)}
	if !app.ValidAt(issued) || !app.ValidAt(issued.Add(24*time.Hour-time.Nanosecond)) {
		t.Error("申し込みが、24時間の直前に、無効である")
	}
	if app.ValidAt(issued.Add(24*time.Hour)) || app.ValidAt(issued.Add(25*time.Hour)) {
		t.Error("申し込みが、24時間が経った時点で、有効である")
	}

	session := Session{ExpiresAt: issued.Add(SessionTTL)}
	if !session.ValidAt(issued.Add(14*24*time.Hour - time.Nanosecond)) {
		t.Error("ログイン状態が、14日の直前に、無効である")
	}
	if session.ValidAt(issued.Add(14 * 24 * time.Hour)) {
		t.Error("ログイン状態が、14日が経った時点で、有効である")
	}
}
```

期限の1ナノ秒前と、ちょうどの時刻を確かめています。時刻を引数で受け取る設計だから、こう書けます。`time.Now()` を内部で呼んでいたら、このテストは書けませんでした。

## ユースケース: 「しなかったこと」を確かめる

出力ポートの偽の実装は [`fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/fakes_test.go) に手書きされています。中身は map と、呼ばれた順の記録です。

[`server/internal/usecase/send_message_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/send_message_test.go#L57-L68)(L57〜L68)

```go
// WS-01、WS-27: 保管に失敗した場合は、完了を返さず、配信を行わない。
func TestSendMessage_SaveFailure(t *testing.T) {
	fx := newFixture()
	fx.store.saveErr = errors.New("保管先の障害")
	_, err := fx.sendMessage().Execute(ctx, inport.SendMessageInput{
		Caller: callerOf("alice"), PartnerID: "bob", SendID: sendID1, Body: "a",
	})
	wantFailure(t, err)
	if len(fx.delivery.delivered) != 0 {
		t.Error("保管に失敗したのに、配信した")
	}
}
```

「保管に失敗したら配信しない」。本物の DB でこの状況を作るのは大変ですが、偽物なら `saveErr` に値を入れるだけです。障害、競合、期限切れといった**本番では起こしにくい状況を、安く作れる**こと。ユースケースのテストの最大の価値はここにあります。

### 呼び出しの順序を確かめる

[`server/internal/usecase/session_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session_test.go#L26-L37)(L26〜L37)

```go
func TestLogin_Success(t *testing.T) {
	fx := newFixture()
	fx.addAccount(t, testUsers[0], aliceContact, aliceSecret)
	out, err := fx.login().Execute(ctx, inport.LoginInput{Source: testSource, Contact: "Alice@Example.com", Secret: aliceSecret})
	if err != nil {
		t.Fatal(err)
	}
	want := []string{"hasher.acquire", "limiter.check", "accounts.findByContact", "slot.verify", "slot.release", "limiter.reset", "sessions.create", "record"}
	if !slices.Equal(fx.calls, want) {
		t.Errorf("呼び出しの順が違う: got %v, want %v", fx.calls, want)
	}
	perContact, perSource := loginKeys(aliceContact)
```

ログインでは、呼び出しの順序そのものがセキュリティ上の仕様です。計算の枠を得てからレート制限を判定しないと、同時に大量の試行を送られたときに制限をすり抜けられます。だから順序を固定しています。

ただし、順序を確かめるテストは実装に密着し、変更に弱くなります。何にでも使うものではありません。このプロジェクトでも、順序に意味がある操作に絞って使っています。

### 隙間を突くテスト

[`server/internal/usecase/subscribe_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/subscribe_test.go#L144-L159)(L144〜L159)

```go
// RL-18: 決定と、登録の間に、無効にされた場合は、登録を解除して、拒否する。口を、残さない。
func TestSubscribe_RechecksAfterRegister(t *testing.T) {
	fx := newFixture()
	finds := 0
	fx.sessions.afterFind = func() {
		finds++
		if finds == 1 {
			// 最初の Find の後(登録の前)に、ログアウトされた。
			delete(fx.sessions.rows, digestOf("cred-bob"))
		}
	}
	cancel, err := fx.subscribe().Execute(ctx, inport.SubscribeInput{Caller: callerOf("bob")}, &fakeSink{})
	wantRejected(t, err, inport.ReasonSessionInvalid)
	if cancel != nil || fx.delivery.unregistered != 1 {
		t.Errorf("登録を、解除していない: %d", fx.delivery.unregistered)
	}
```

「1回目の確認の直後にログアウトされる」という、ミリ秒単位の競合を確実に再現しています。偽の実装に `afterFind` というフックを用意したからです。実際の並行処理に頼ると、たまにしか起きない不安定なテストになります。

### モックライブラリを使わない

偽物は手書きで、モックのライブラリは使っていません。出力ポートが小さく分かれているため、手書きでも負担が軽く、Go のコードとして普通に読めます。インターフェイスが20個のメソッドを持っていたら、この選択は難しかったでしょう。

## ハンドラー: 入力ポートが壁になる

ハンドラーのテストに出てくるこのプロジェクトのパッケージは、`inport` だけです。

```go
// httpapi/fakes_test.go より
import (
	// … 標準ライブラリ
	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/usecase/inport"
)
```

ユースケースの偽物を、値を返すだけの数行で書けます。

[`server/internal/adapter/httpapi/fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/fakes_test.go#L62-L71)(L62〜L71)

```go
type fakeLogin struct {
	calls []inport.LoginInput
	out   inport.LoginOutput
	err   error
}

func (f *fakeLogin) Execute(_ context.Context, in inport.LoginInput) (inport.LoginOutput, error) {
	f.calls = append(f.calls, in)
	return f.out, f.err
}
```

だから、ハンドラーだけの問いに集中できます。「JSON に `body` がなければ 400 か」「`ReasonHandleTaken` は 409 になるか」「拒否されたとき、ユースケースが本当に呼ばれていないか」。

[O-3](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/observations.md) の設計変更で入力ポートを独立させた効果が、ここに現れています。変更前の設計では、ハンドラーを試すのにユースケースを組み立てる必要があり、そのために出力ポートの偽物もすべて要りました。

## 保管アダプター: 契約を、本物で確かめる

出力ポートの[コメントに書かれた約束](04-ports.md#契約はシグネチャだけでは表せない)は、ここで確かめます。偽物は使いません。SQL の正しさは DB に聞くしかないからです。

[`server/internal/adapter/sqlstore/accounts_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/sqlstore/accounts_test.go#L105-L127)(L105〜L127)

```go
// RL-07: 識別名が使われている場合は、作らず、申し込みを残す。別の識別名で、同じ申し込みのまま、完了できる。
func TestRegister_HandleTakenKeepsApplication(t *testing.T) {
	onEachStore(t, func(t *testing.T, tg target) {
		s := tg.open(t)
		register(t, s, account("id-alice", "alice@example.com", "alice_01", "アリス"))
		apply(t, s, "bob@example.com", "cred-b")

		bob := account("id-bob", "bob@example.com", "alice_01", "ボブ")
		if err := s.Accounts().Register(ctx, digest("cred-b"), bob); !errors.Is(err, outport.ErrHandleTaken) {
			t.Fatalf("識別名の重複が、ErrHandleTaken にならない: %v", err)
		}
		if _, found, _ := s.Applications().Find(ctx, digest("cred-b")); !found {
			t.Fatal("識別名の重複で、申し込みが消えた")
		}
		if n := count(t, s, "users"); n != 1 {
			t.Errorf("利用者の数が違う: %d", n)
		}
		bob.User.Handle = domain.RestoreHandle("bob_02")
		if err := s.Accounts().Register(ctx, digest("cred-b"), bob); err != nil {
			t.Errorf("同じ申し込みのまま、完了できない: %v", err)
		}
	})
}
```

`onEachStore` が、同じテストを PostgreSQL と SQLite の両方で実行します。「2つの DB が同じ契約を守る」ことを、1組のテストで示しています。この手法は**契約テスト**と呼ばれることがあります。

### 偽物が嘘をつく問題

ユースケースのテストは、偽の保管が約束通りに動くことを前提にしています。偽物が本物と違う動きをしていたら、テストは通るのに本番で壊れます。

対策は2つです。

1. 約束を出力ポートのコメントに明文化し、本物の側のテストで確かめる。
2. 通しのテストで、本物同士の組み合わせを確かめる。

「ユースケースのテストが通った」は「**約束が守られる限り**正しい」という意味だと理解しておくことが大切です。

## 通しのテスト: つなぎ目を確かめる

[`cmd/server`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/24e8fc1/server/cmd/server) のテストは、本番と同じ `build` 関数で全部品を組み立てます。時計と DB の種類だけが違います。

ここで確かめるのは、単体では見えないものです。登録からログイン、送信、配信までが通ること。ログのどこにもパスワードやトークンが出ないこと。ログアウトすると別のタブに知らせが届くこと。

## 規則を壊すと、どのテストが落ちるか

テストが本当に規則を守っているかは、規則を壊してみると分かります。写しのコードで実際に試した結果です。

| 壊し方 | 落ちたテスト | 層 |
|---|---|---|
| `NewPair` の並べ直しをやめる | `TestNewPair_OrderIndependent` | ドメイン |
| 期限ちょうどを有効にする | `TestValidAt`、`TestResolveSession_Rejections`、`TestCurrentSession` | ドメイン、ユースケース |
| 再送でも配信する(`created` を見ない) | `TestSendMessage_SaveDetectsSameSend` | ユースケース |
| アカウントがないときの計算を省く | `TestLogin_Failures` | ユースケース |
| 失敗を数える前に計算の枠を返す | `TestLogin_Failures` | ユースケース |
| 登録後のセッション確認をやめる | `TestSubscribe_RechecksAfterRegister` | ユースケース |

どの違反も、DB もネットワークも使わないテストが数ミリ秒で見つけています。[演習](13-exercises.md) で、自分の手でも試せます。

## どこに書くか迷ったら

| 確かめたいこと | 置き場所 |
|---|---|
| 値の境界(4,000文字と4,001文字) | ドメイン |
| 判定の順序、失敗したときに何をしないか | ユースケース |
| 状態コード、Cookie の属性、JSON の形 | ハンドラー |
| 一意制約、並び順、同時書き込み | 保管アダプター |
| 部品をまたぐ流れ、ログに出ないこと | 通し |
| 画面に見えるもの | E2E |

同じことを全部の層で確かめる必要はありません。内側で確かめたことは信頼して、外側では**つながっていること**を確かめます。

次は、この構造自体をどう守るかです。→ [11. 構造を機械で守る](11-enforcement.md)
