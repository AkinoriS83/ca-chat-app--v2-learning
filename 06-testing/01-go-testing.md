# Go のテスト

層ごとに何を確かめるかは [層ごとのテスト](../01-clean-architecture/10-testing-by-layer.md) で扱いました。ここでは、Go でのテストの**書き方**を、実例から学びます。

## 標準の仕組みだけで書く

使っているのは標準の `testing` と `net/http/httptest` だけです。アサーションのライブラリも、モックのライブラリもありません。

```go
if got != want {
	t.Errorf("結果が違う: got %+v, want %+v", got, want)
}
```

`assert.Equal` に慣れていると冗長に感じますが、失敗したときに何を伝えるかを自分で決められます。

| 関数 | 違い |
|---|---|
| `t.Errorf` | 失敗を記録して、続ける。複数の項目を一度に確かめたいとき |
| `t.Fatalf` | その場で止める。続けても意味がないとき |

## テーブル駆動テスト

入力と期待値を表にして、ループで回します。

[`server/internal/usecase/send_message_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/send_message_test.go#L97-L132)(L97〜L132)

```go
// 拒否の理由と、拒否のときに、保管と配信を呼ばないこと(WS-07、WS-08、WS-09、RL-25、WS-D2)。
func TestSendMessage_Rejections(t *testing.T) {
	valid := inport.SendMessageInput{Caller: callerOf("alice"), PartnerID: "bob", SendID: sendID1, Body: "a"}
	tests := []struct {
		name       string
		mutate     func(*inport.SendMessageInput)
		want       inport.Reason
		wantEvents []string // 拒否までに呼んでよいもの
	}{
		{"ログイン状態がない", func(in *inport.SendMessageInput) { in.Caller = callerOf("") }, inport.ReasonSessionInvalid, nil},
		{"無効な資格", func(in *inport.SendMessageInput) { in.Caller = callerOf("mallory") }, inport.ReasonSessionInvalid, nil},
		{"送信の識別子の形式が、正しくない", func(in *inport.SendMessageInput) { in.SendID = "x" }, inport.ReasonSendID, nil},
		{"自分自身が相手", func(in *inport.SendMessageInput) { in.PartnerID = "alice" }, inport.ReasonPartnerIsSelf, []string{"find"}},
		{"存在しない相手", func(in *inport.SendMessageInput) { in.PartnerID = "dave" }, inport.ReasonPartnerNotFound, []string{"find"}},
		{"相手の指定がない", func(in *inport.SendMessageInput) { in.PartnerID = "" }, inport.ReasonPartnerNotFound, []string{"find"}},
		{"本文が、使えない文字を含む", func(in *inport.SendMessageInput) { in.Body = "a\x00" }, inport.ReasonBodyInvalidChar, []string{"find"}},
		{"本文が、空", func(in *inport.SendMessageInput) { in.Body = " \n" }, inport.ReasonBodyEmpty, []string{"find"}},
		{"本文が、上限を超える", func(in *inport.SendMessageInput) { in.Body = strings.Repeat("a", 4001) }, inport.ReasonBodyTooLong, []string{"find"}},
		// 判定の順序。
		{"ログイン状態は、送信の識別子より先", func(in *inport.SendMessageInput) { in.Caller = callerOf(""); in.SendID = "x" }, inport.ReasonSessionInvalid, nil},
		{"送信の識別子は、相手より先", func(in *inport.SendMessageInput) { in.SendID = "x"; in.PartnerID = "dave" }, inport.ReasonSendID, nil},
		{"相手は、本文より先", func(in *inport.SendMessageInput) { in.PartnerID = "dave"; in.Body = "" }, inport.ReasonPartnerNotFound, []string{"find"}},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			fx := newFixture()
			in := valid
			tt.mutate(&in)
			_, err := fx.sendMessage().Execute(ctx, in)
			wantRejected(t, err, tt.want)
			if !slices.Equal(fx.events, tt.wantEvents) {
				t.Errorf("拒否までの呼び出しが違う: got %v, want %v", fx.events, tt.wantEvents)
			}
		})
	}
}
```

- `mutate` が巧みです。正しい入力を1つ用意し、ケースごとに**1か所だけ壊す**。何を試しているのかが一目で分かります。
- 後半の3ケースは、2か所を同時に壊して**順序**を確かめています。
- `t.Run` で、ケースごとに名前の付いたサブテストになります。`go test -run 'TestSendMessage_Rejections/本文が、空'` のように、1つだけ動かせます。
- `wantEvents` で「拒否するまでに何を呼んでよいか」も確かめています。

## t.Helper、t.Cleanup、t.TempDir

```go
func openSQLite(t *testing.T, location string) *Store {
	t.Helper()
	s, err := OpenSQLite(ctx, location)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { _ = s.Close() })
	return s
}
```

- `t.Helper()`: 失敗の行番号を、この関数の中ではなく**呼び出し元**で報告させる。
- `t.Cleanup()`: テストの終わりに実行する後始末。`defer` と違って、補助関数の中から登録できる。
- `t.TempDir()`: テストごとの一時ディレクトリ。自動で消える。

## HTTP のテスト

`httptest` には2つの道具があります。

| 道具 | 使い方 | このプロジェクトでの用途 |
|---|---|---|
| `httptest.NewRecorder` | ネットワークを通さず、ハンドラーを直接呼ぶ | 操作の API。送信元アドレスを自由に設定できる |
| `httptest.NewServer` | 実際にポートを開く | WebSocket |

[`server/cmd/server/helpers_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/helpers_test.go#L243-L274)(L243〜L274)

```go
// do は、要求を送る。mark は、タブが示す、見分ける値である。応答の Set-Cookie を、ブラウザの Cookie に反映する。
func (b *browser) do(method, path, mark string, body []byte) response {
	b.a.t.Helper()
	var r io.Reader
	if body != nil {
		r = bytes.NewReader(body)
	}
	req := httptest.NewRequest(method, publicURL+path, r)
	req.RemoteAddr = b.ip + ":40000"
	if body != nil {
		req.Header.Set("Content-Type", "application/json")
	}
	if b.cookie != "" {
		req.AddCookie(&http.Cookie{Name: "chat_session", Value: b.cookie})
	}
	if mark != "" {
		req.Header.Set("X-Session-Mark", mark)
	}
	rec := httptest.NewRecorder()
	b.a.handler.ServeHTTP(rec, req)
	for _, c := range rec.Result().Cookies() {
		if c.Name != "chat_session" {
			continue
		}
		if c.MaxAge < 0 {
			b.cookie = ""
		} else {
			b.cookie = c.Value
		}
	}
	return response{status: rec.Code, body: rec.Body.String(), header: rec.Header()}
}
```

テスト用の「ブラウザ」を作っているのが見どころです。Cookie を覚え、`Set-Cookie` に従って更新し、IP アドレスも持っています。おかげでテスト本体は「アリスのブラウザで2つ目のタブを開き、ログアウトする」という筋書きのまま書けます。

IP アドレスの `198.51.100.x` は、文書やテストでの使用のために予約された範囲です。実在のアドレスと衝突しません。`example.com` も同じ目的の予約済みドメインです。

## 時刻を進める

通しのテストは、組み立ての関数 `build` に、進められる時計(`testClock`)の `now` を渡します。「14日後」は、`clock.advance(14 * 24 * time.Hour)` の1行です。

時間の経過を `time.Sleep` で待たないのが原則です。遅くなるうえ、機械が混んでいると失敗します。

定期処理も、1分や1秒を待つのではなく、入力ポートの口を直接呼びます。

[`server/cmd/server/helpers_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/helpers_test.go#L150-L163)(L150〜L163)

```go
// runSweep は、定期的な処理の口を、直接呼ぶ。
func (a *app) runSweep() {
	a.t.Helper()
	if err := a.sweep.Execute(context.Background(), inport.SweepInput{}); err != nil {
		a.t.Fatalf("定期的な処理が、失敗した: %v", err)
	}
}

// passTime は、時刻を d だけ進め、時間の経過による、プレゼンスの変化を進める口を、直接呼ぶ。
func (a *app) passTime(d time.Duration) {
	a.t.Helper()
	a.clock.advance(d)
	a.advance.Execute(context.Background(), inport.AdvancePresenceInput{})
}
```

`build` は、ハンドラーと一緒に、2つの定期処理の口(`sweep` と `advance`)を返します。本番では `interval` アダプターが1分ごと、1秒ごとに呼ぶ口を、テストは好きな時点で呼べます。「決まった間隔で呼ばれるか」は `interval` のテスト、「呼ばれたら何をするか」はユースケースのテスト、と分けてあるから可能なのです。

### 時計を渡せないところ

時計を差し替えられるのは、時刻を `now` から受け取るコードだけです。そうでないところでは、実時間の短い待ちが残っています。どれも、理由がコメントに書かれています。

| 場所 | 待つもの | 時計を渡せない理由 |
|---|---|---|
| 通しのテストの `laterThan`(3ミリ秒) | 送信の日時が、前の送信と同じミリ秒にならないこと | 送信の日時は、保管アダプターが保管の時点で決める。設計上の例外で、`now` を通らない |
| ハンドラーの、配信の接続のテスト | 合図や ping が、決まった間隔で送られること | 実時間で刻むタイマーを使う。テストは、ハンドラーの非公開の項目(`aliveInterval` など)を短い値に替えて、待ちを縮める |
| 通しのテストの `passTimeAfterClose`(5ミリ秒を20回) | 接続を閉じた後の解除が、済むこと | 解除は、別のゴルーチンで進み、済んだことを外から知る手段がない |

3つ目が、もっとも扱いにくい種類です。これが何を確かめられなくするかは、[層ごとのテスト](../01-clean-architecture/10-testing-by-layer.md#通しのテストでは確かめきれないもの) で扱いました。

## 「届かない」ことを確かめる

「キャロルには届かない」を、どう確かめますか。数秒待って何も来ないことを見る方法は、遅いうえに不確かです。

このプロジェクトの方法は、**後から届くはずのものを送って、それが最初に届くことを確かめる**ことです。

1. アリスがボブに送る(キャロルに届いてはいけない)。
2. アリスがキャロルに送る(届くはず)。
3. キャロルに**最初に届いた**ものが 2 であれば、1 は届いていない。

待ち時間はほぼゼロで、判定も確実です。E2E テストでも同じ手法が使われています([`security.spec.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/e2e/tests/security.spec.ts#L50-L72))。「プレゼンスの変化が、まだ届いていない」ことも、後からメッセージを送り、それが先に届くことで確かめています([`wantNoPresence`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/presence_test.go#L24-L32))。

## 2つの DB に、同じテストを

[`server/internal/adapter/sqlstore/targets_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/targets_test.go#L60-L66)(L60〜L66)

```go
// onEachStore は、test を、保管先ごとの、サブテストとして、順に呼ぶ。
func onEachStore(t *testing.T, test func(t *testing.T, tg target)) {
	t.Helper()
	for _, tg := range targets {
		t.Run(tg.name, func(t *testing.T) { test(t, tg) })
	}
}
```

テストの本体を関数として受け取り、DB ごとのサブテストとして実行します。結果は `TestSave_…/postgres` と `TestSave_…/sqlite` に分かれて表示されます。

DB ごとに違う準備(たとえば「書き込みを失敗させる」方法)は `target` 構造体に閉じ込め、テスト本体で種類を見て分岐することはしません。失敗を起こすには、エラーを投げるトリガーを表に仕掛けています。本物の DB で障害を再現する、応用の利く手法です。

### 飛ばさずに、失敗させる

PostgreSQL の接続先が設定されていないとき、`t.Skip` ではなく `t.Fatal` にしています。飛ばす設計だと、CI の設定を誤ったときに「全部通った」と表示され、PostgreSQL のテストが1つも動いていないことに誰も気付けません。**黙って飛ばされるテストは、ないのと同じ**です。

## テストの名前とコメント

```go
// WS-01、WS-27: 保管に失敗した場合は、完了を返さず、配信を行わない。
func TestSendMessage_SaveFailure(t *testing.T) {
```

コメントが受け入れ基準の ID と内容を示しています。テストが落ちたとき、「この動作はなぜ必要なのか」をすぐにたどれます。仕様からテストを探すときも、ID で検索できます。

## 実行する

```sh
make server-test                                            # すべて(Docker、-race つき)
cd server && go test ./internal/usecase/                    # ユースケースだけ
go test ./internal/usecase/ -run TestLogin -v               # 名前で絞る
go test ./internal/adapter/sqlstore -run '/sqlite$'         # SQLite だけ
```

`go test` は、コードに変更がなければ前回の結果を再利用し、`(cached)` と表示します。必ず動かしたいときは `-count=1` を付けます。
