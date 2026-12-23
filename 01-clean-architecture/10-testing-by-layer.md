# 10. 層ごとのテスト

Clean Architecture の利点として「テストしやすさ」がよく挙げられます。この章では、それが具体的にどういうことかを見ます。テストの道具そのものは [Go のテスト](../06-testing/01-go-testing.md) と [Vitest と Playwright](../06-testing/02-vitest-and-playwright.md) で扱います。

## 全体像

| 対象 | 外側の替え方 | 確かめること | 速さ |
|---|---|---|---|
| ドメイン | 何も要らない | 検証の境界、正規化、有効期限、時間の経過で変わる状態 | 6ミリ秒 |
| ユースケース | 出力ポートを偽の実装に | 判定の順序、拒否の理由、失敗時に**しない**こと | 6ミリ秒 |
| ハンドラー | 入力ポートを偽の実装に | JSON、Cookie、状態コード、送信元の確認、配信の接続 | 3.3秒 |
| 保管アダプター | 本物の DB(PostgreSQL と SQLite) | 契約の遵守、同時書き込み、SQL の正しさ | 9.0秒 |
| 組み立て(通し) | 本物の部品、SQLite のメモリ DB | つなぎ方、部品をまたぐ振る舞い | 7.4秒 |
| E2E | 本物のサーバーとブラウザ | 利用者から見た動作 | — |

速さは、`v0.1.1` の写しで1回実行した `go test` の表示です(Docker の中、`-race` なし)。「—」は、時間を測っていません。ハンドラーが秒の単位なのは、配信の接続のテストの4つが、合図や ping の間隔(テストでは短い値に替えています)だけ、実際に待つからです。ほかのハンドラーのテストは、どれも10ミリ秒以下で終わります。

内側ほど速く、失敗したときに原因が絞れます。外側ほど本物に近く、つなぎ間違いを見つけられます。どちらかではなく、**それぞれでしか確かめられないもの**を割り当てるのが要点です。

## ドメイン: 準備がゼロ

[`server/internal/domain/credential_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/credential_test.go#L60-L79)(L60〜L79)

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

### 時間で変わる状態も、同じ形で確かめる

「接続がすべて切れてから30秒たつと、オフラインになる」。このプレゼンスの規則は、タイマーを使って実装したくなります。このプロジェクトは、状態を値の型 `Presence` にして、[ドメイン](03-domain.md)に置きました。変わり方(`Joined`、`Left`、`Elapsed` など)は、時刻を引数で受け取り、次の状態を返すだけの関数です。

[`server/internal/domain/presence_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/presence_test.go#L69-L79)(L69〜L79)

```go
// PS-02: 最後の登録を失うと、30秒の直前までは、オンラインのままであり、30秒ちょうどで、オフラインになる。
func TestPresence_GraceBoundary(t *testing.T) {
	s := &presenceSteps{t: t}
	s.joined("a", farExpiry, presenceStart, true, true, 1)
	s.left("a", after(time.Minute), false, true, 1)
	s.elapsed(after(time.Minute+30*time.Second-time.Nanosecond), false, true, 1)
	s.elapsed(after(time.Minute+30*time.Second), true, false, 2)
	s.elapsed(after(time.Hour), false, false, 2)
	// オフラインになった後の登録は、番号を進める。
	s.joined("a", farExpiry, after(time.Hour), true, true, 3)
}
```

`s.joined` や `s.elapsed` は、変わり方を1つ当てて、「変化があったか、オンラインか、番号」を確かめる補助です。30秒の1ナノ秒前と、ちょうどを、待ち時間なしで確かめています。タイマーも、排他も、通信も出てきません。この形にした効き目は、後で[通しのテスト](#通しのテスト-つなぎ目を確かめる)と比べると、はっきりします。

## ユースケース: 「しなかったこと」を確かめる

出力ポートの偽の実装は [`fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/fakes_test.go) に手書きされています。中身は map と、呼ばれた順の記録です。

[`server/internal/usecase/send_message_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/send_message_test.go#L58-L69)(L58〜L69)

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

[`server/internal/usecase/session_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/session_test.go#L26-L37)(L26〜L37)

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

[`server/internal/usecase/subscribe_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/subscribe_test.go#L144-L159)(L144〜L159)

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

### 偽物に、本物の規則を当てさせる

プレゼンスでは、ユースケースが「状態をどう変えるか」を関数(`outport.PresenceStep`)にして、配信の出力ポートに渡します([4. ポート](04-ports.md))。渡した関数が実行されないと、ユースケースのテストでは、何も確かめられません。そこで、配信の偽の実装は、利用者ごとの状態を持ち、渡された関数を**実際に当てます**。

[`server/internal/usecase/fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/fakes_test.go#L524-L528)(L524〜L528)

```go
func (f *fakeDelivery) apply(user domain.UserID, step outport.PresenceStep) (domain.Presence, bool) {
	next, changed := step(f.states[user])
	f.states[user] = next
	return next, changed
}
```

偽物なのは、宛先と状態の置き場だけです。状態の変わり方は、ドメインの本物が動きます。そのおかげで、「どの出来事で、どの変わり方を選び、変化を誰に届けるか」という手順を、時計を進めながら確かめられます。

[`server/internal/usecase/presence_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/presence_test.go#L63-L77)(L63〜L77)

```go
// PS-01、PS-02、PS-13: 登録で、オンラインを、相手だけに届ける。解除の後、30秒の直前までは届けず、30秒で、オフラインを届ける。
func TestPresence_JoinAndGrace(t *testing.T) {
	fx := presenceFixture()
	cancel := fx.open(t, "alice")
	fx.wantPresences(t, "登録", true)

	cancel()
	cancel() // 2度目は、何もしない
	fx.advanceTo(t0.Add(30*time.Second - time.Nanosecond))
	fx.wantPresences(t, "30秒の直前", true)
	fx.advanceTo(t0.Add(30 * time.Second))
	fx.wantPresences(t, "30秒", true, false)
	fx.advanceTo(t0.Add(time.Hour))
	fx.wantPresences(t, "その後", true, false)
}
```

偽物は「値を返すだけ」が基本ですが、境界を関数が越えるときは、偽物の側にも、約束どおりに関数を実行する役目が生じます。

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

[`server/internal/adapter/httpapi/fakes_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/fakes_test.go#L62-L71)(L62〜L71)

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

[O-3](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md) の設計変更で入力ポートを独立させた効果が、ここに現れています。変更前の設計では、ハンドラーを試すのにユースケースを組み立てる必要があり、そのために出力ポートの偽物もすべて要りました。

## 保管アダプター: 契約を、本物で確かめる

出力ポートの[コメントに書かれた約束](04-ports.md#契約はシグネチャだけでは表せない)は、ここで確かめます。偽物は使いません。SQL の正しさは DB に聞くしかないからです。

[`server/internal/adapter/sqlstore/accounts_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts_test.go#L105-L127)(L105〜L127)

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

[`cmd/server`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/server/cmd/server) のテストは、本番と同じ `build` 関数で全部品を組み立てます。時計と DB の種類だけが違います。

ここで確かめるのは、単体では見えないものです。登録からログイン、送信、配信までが通ること。ログのどこにもパスワードやトークンが出ないこと。ログアウトすると別のタブに知らせが届くこと。

### 通しのテストでは、確かめきれないもの

本物に近いほど、確かめられることが増えるとは限りません。プレゼンスの「30秒ちょうど」が、その例です。

通しのテストは、WebSocket の接続を実際に開いて閉じます。接続を閉じた後の登録の解除は、ハンドラーの中で並行して進み、済んだことをテストから待つ手段がありません。時計を進めるのが解除より先になれば、猶予は、進めた後の時刻から始まります。そのため、通しのテストが確かめるのは「30秒の直前には届かない」ことと「十分に進めれば届く」ことまでで、ちょうどの境界は、ドメインとユースケースのテストに任せています([`presence_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/presence_test.go#L79-L99) の `waitOffline` のコメント)。

プロジェクトの[観察記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md)(O-24)には、この差が表に出た出来事が残っています。レビューの中で、解除の変わり方(`Left`)をわざと誤らせたところ、ドメインとユースケースのテストは失敗しましたが、当時の通しのテストは、30回実行して30回とも通りました。通しのテストは、短い実時間の待ちを挟んで時計を繰り返し進める形に直されましたが、検出できるかどうかは、待ちの間に解除が済むことに依ります。

規則を内側の層に置いたから、並行処理に左右されないテストで確かめられた。外側のテストは、つながっていることを確かめる。役割の違いが、数字で見えた例です。

## 規則を壊すと、どのテストが落ちるか

テストが本当に規則を守っているかは、規則を壊してみると分かります。`v0.1.1` の写しで、1つずつ壊しては、すべてのテストを実行した結果です。「落ちたテスト」は、ドメインとユースケースのものを挙げています。

| 壊し方 | 落ちたテスト(ドメイン、ユースケース) | 外側のテスト |
|---|---|---|
| `NewPair` の並べ直しをやめる | `TestNewPair_OrderIndependent`、`TestReadHistory_…` の3つ | 保管アダプターと通しでも、多数が落ちた |
| ログイン状態の期限ちょうどを有効にする | `TestValidAt`、`TestResolveSession_Rejections`、`TestCurrentSession` | 通しの2つが落ちた |
| 再送でも配信する(`created` を見ない) | `TestSendMessage_SaveDetectsSameSend` | すべて通った |
| アカウントがないときの計算を省く | `TestLogin_Failures` | すべて通った |
| 失敗を数える前に計算の枠を返す | `TestLogin_Failures` | すべて通った |
| 登録後のセッション確認をやめる | `TestSubscribe_RechecksAfterRegister`、`TestPresence_RecheckAfterRegister` | すべて通った |
| 猶予の終わりちょうどを、まだオンラインとする | `TestPresence_GraceBoundary`、`TestPresence_JoinAndGrace` など11個 | 配信アダプターの2つが落ちた。通しは、すべて通った |

どの違反も、DB もネットワークも使わないテストが数ミリ秒で見つけています。3〜6行目は、外側のテストがすべて通りました。最後の行も、通しのテストは通っています。**内側のテストでしか見つからない違反がある**、ということです。[演習](13-exercises.md) で、自分の手でも試せます。

## どこに書くか迷ったら

| 確かめたいこと | 置き場所 |
|---|---|
| 値の境界(4,000文字と4,001文字) | ドメイン |
| 時間の境界(14日ちょうど、30秒ちょうど) | ドメイン。時刻を引数で渡す |
| 判定の順序、失敗したときに何をしないか | ユースケース |
| 状態コード、Cookie の属性、JSON の形 | ハンドラー |
| 一意制約、並び順、同時書き込み | 保管アダプター |
| 部品をまたぐ流れ、ログに出ないこと | 通し |
| 画面に見えるもの | E2E |

同じことを全部の層で確かめる必要はありません。内側で確かめたことは信頼して、外側では**つながっていること**を確かめます。

次は、この構造自体をどう守るかです。→ [11. 構造を機械で守る](11-enforcement.md)
