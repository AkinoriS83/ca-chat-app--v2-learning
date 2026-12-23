# 並行処理

Go の `net/http` は、要求ごとに別のゴルーチンでハンドラーを動かします。つまり、**どのコードも同時に複数回実行される**前提で書かなければなりません。このプロジェクトで使われている道具を、用途ごとに見ていきます。

## 誰が状態を持っているか

ユースケースもハンドラーも、生成後に変わるフィールドを持ちません。だから排他制御が要りません。変わる状態は、次の場所に集められています。

| 場所 | 状態 | 守り方 |
|---|---|---|
| `memratelimit` | 要求の時刻 | `sync.Mutex` |
| `memdelivery` | 配信の宛先、利用者ごとの状態(オンラインかどうかと、猶予) | `sync.RWMutex` |
| `argon2hasher` | 計算の枠 | 容量つきチャネル |
| `httpapi.Handler` | 開いている接続、停止中か | `sync.Mutex`、`sync.WaitGroup` |
| `httpapi.streamSink` | 接続ごとの待ち行列 | チャネル、`sync.Once` |
| `fileguidance` | 最後に使った時刻 | `sync.Mutex` |
| DB | それ以外のすべて | トランザクションと制約 |

「状態を持つ場所を少なくし、外側に集める」のは、並行処理の面でも効いています。

## Mutex: 判定と更新を、1つにまとめる

[`server/internal/adapter/memratelimit/memratelimit.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memratelimit/memratelimit.go#L52-L64)(L52〜L64)

```go
// Take は、keys のすべてが、上限に達していない場合にだけ、すべてに、at を加える。
// 判定と、加えることを、1つのロックの中で行うため、同時の要求が、上限を超えて、通ることはない。
func (l *Limiter) Take(_ context.Context, at time.Time, keys ...domain.RateKey) (bool, domain.RateKey, error) {
	l.mu.Lock()
	defer l.mu.Unlock()
	if exceeded, ok := l.firstExceeded(at, keys); ok {
		return false, exceeded, nil
	}
	for _, key := range keys {
		l.times[key] = append(l.times[key], at)
	}
	return true, domain.RateKey{}, nil
}
```

もし「数を調べる `Count`」と「加える `Add`」を別々のメソッドにしていたら、2つの要求が同時に「まだ9回」と読み、両方が通ってしまいます。**check-then-act** と呼ばれる典型的な競合です。

ロックの中で判定と更新をまとめて行うので、それは起きません。同時に64個のゴルーチンで `Take` を呼び、通ったのがちょうど上限の数であることを確かめるテストもあります([`TestTake_Concurrent`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memratelimit/memratelimit_test.go#L118-L148))。

出力ポートの契約に「1つの操作として行う」と書いてあるのは、Redis などに差し替えても同じ保証を求めるためです。

## RWMutex: 読む側を並行させる

`memdelivery` は、配信の宛先を引く操作と、状態の取得(読むだけ)を `RLock` で、登録、解除、状態の更新(書く)を `Lock` で守ります。`RWMutex` なら、読む側同士は互いに待ちません。送信のたびに走る「宛先を引く」が、ほかの送信を待たせずに済みます。

集めてから、ロックを放し、それから呼ぶ。この手順の理由は [出力側アダプター](../01-clean-architecture/07-outbound-adapters.md#ロックを持ったまま外へ出ない) で説明しました。

### ロックの中で、渡された関数を実行する

同じロックは、利用者ごとの状態(オンラインかどうかと、猶予)も守っています。「接続の登録を増やす・減らす」ことと、「ほかに登録が残っているかを見て、状態を決める」ことは、`Take` と同じ理由で、分けられません。間に別の出来事が入ると、数え誤ります。

ただし、`Take` と違う点があります。判定の中身です。`Take` の判定は「上限に達しているか」という比較1つでした。こちらは、猶予、ログイン状態の有効期限、番号の進め方を含む、状態の変わり方の全体で、ドメインの規則です。アダプターに書けば、規則が外側の層に出ます。かといって、ユースケースが状態を読んで、決めて、書き戻す形にすると、読むことと書くことの間に隙間ができます([ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md)「検討した代替案」)。

そこで、**何をするかは内側が関数として作り、どの排他の中で実行するかは外側が決める**形にしています。ユースケースが、ドメインの変わり方に時刻を入れた関数(`outport.PresenceStep`)を渡し、アダプターは、ロックの中でそれを呼んで、返った状態に置き換えます。

[`server/internal/adapter/memdelivery/memdelivery.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memdelivery/memdelivery.go#L79-L84)(L79〜L84)

```go
// apply は、利用者の状態に、step を当てて、置き換える。ロックを持って呼ぶ。
func (r *Registry) apply(user domain.UserID, step outport.PresenceStep) (domain.Presence, bool) {
	next, changed := step(r.presences[user])
	r.presences[user] = next
	return next, changed
}
```

アダプターは、状態の中を見ず、時刻も取得しません。

ロックを持ったまま、よそのコードを呼ぶのは、ふつうは避けることです。すぐ上の「集めてから、放して、呼ぶ」は、そのための手順でした。ここで許しているのは、渡す関数に約束を課しているからです([`outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/outport/outport.go#L179-L184) のコメント)。

- 出力ポートを呼ばない。
- 待つ処理を行わない。
- 同じ状態には、同じ結果を返す。

破ると、状態を変える操作がすべて止まりえます。この約束は、型にも検査の道具にも確かめられず、コメントと、レビューで確かめる事項になっています。今の関数は4つで、どれも、ドメインのメソッドを1つ呼ぶだけです([`usecase/presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/presence.go#L13-L36))。

ロックの中に残したのは、メモリの上の短い計算だけです。変化を相手に届ける処理(保管先から会話の相手を引いて、口へ渡す)は、操作が戻った**後**に、ユースケースが行います。

### タイマーを持たずに、時間の経過を扱う

「接続が切れてから30秒たったら、オフラインにする」を素直に書くと、利用者ごとにタイマーを持ち、戻ってきたら止める、という形になります。このプロジェクトは、タイマーをどこにも持ちません。1つのゴルーチンが、1秒ごとに `AdvancePresence` を呼び、アダプターは、保持しているすべての状態に「今の時刻まで進める」関数を当てて、変化があった利用者を返します。

[`server/internal/adapter/memdelivery/memdelivery.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memdelivery/memdelivery.go#L176-L187)(L176〜L187)

```go
// AdvancePresence は、保持している、すべての利用者の状態に、step を当て、変化があった利用者と、その状態を返す。
func (r *Registry) AdvancePresence(step outport.PresenceStep) map[domain.UserID]domain.Presence {
	r.mu.Lock()
	defer r.mu.Unlock()
	turned := make(map[domain.UserID]domain.Presence)
	for user := range r.presences {
		if after, changed := r.apply(user, step); changed {
			turned[user] = after
		}
	}
	return turned
}
```

状態を動かす入口は、登録も、解除も、時間の経過も、「ロックを取って、関数を当てる」という同じ形になります。アダプターにタイマーを持たせる案は、アダプターが時刻を扱うことになり、時間を進めるテストのために、タイマーを差し替える仕組みも要るとして、採られませんでした([ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md)「検討した代替案」)。時刻は関数の中に入っているので、テストは、渡す時刻を進めるだけです。代わりに、変化が届くのは、最大で間隔の分(1秒)遅れます。

## チャネル: 数を制限する

[`server/internal/adapter/argon2hasher/argon2hasher.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/argon2hasher/argon2hasher.go#L41-L61)(L41〜L61)

```go
// Hasher は、outport.SecretHasher の実装。
type Hasher struct {
	slots chan struct{} // 数を限った待ち行列。入っている数が、行っている計算の数である
}

var _ outport.SecretHasher = (*Hasher)(nil)

// New は、Hasher を作る。
func New() *Hasher {
	return &Hasher{slots: make(chan struct{}, Concurrency)}
}

// Acquire は、計算の枠を、1つ得る。空きがなければ、空くか、ctx が終わるまで待つ。
func (h *Hasher) Acquire(ctx context.Context) (outport.HashSlot, error) {
	select {
	case h.slots <- struct{}{}:
		return &slot{hasher: h}, nil
	case <-ctx.Done():
		return nil, fmt.Errorf("argon2hasher: 計算の枠を、得られなかった: %w", ctx.Err())
	}
}
```

容量4のチャネルに値を入れられた人だけが計算できます。5人目は、誰かが値を取り出す(`Release`)まで待ちます。このような仕組みを**セマフォ**と呼びます。

`select` で `ctx.Done()` も待っているので、ブラウザが諦めて接続を切れば、待つのもやめます。

Argon2id は1回に約19 MiB のメモリを使います。制限がなければ、100人が同時にログインを試すだけで約2 GB に達します。4つに絞ることで、約76 MiB に収まります。

## チャネル: 合図を送る

```go
overflow:    make(chan struct{}),
invalidated: make(chan struct{}),
```

閉じたチャネルからの受信は、すぐに成功します。しかも、待っている全員が同時に気付きます。この性質を使って「一度だけ起きる出来事」を知らせるのが `close(ch)` の定番の用法です。

注意点は、**2回閉じるとパニックになる**ことです。複数のゴルーチンが同時に閉じようとするかもしれないので、`sync.Once` で包んでいます。

```go
s.once.Do(func() { close(s.overflow) })
```

## select: 待たない送信

```go
select {
case s.queue <- frame:    // 入れられたら入れる
default:                  // いっぱいなら、待たずにこちら
	s.once.Do(func() { close(s.overflow) })
}
```

`default` があると、`select` はブロックしません。遅い受信者に引きずられないための要です([WebSocket](03-websocket.md#遅いクライアントへの対処))。

## context: 取り消しの伝わり方

配信のループでは、取り消しのきっかけが複数あります。

```go
ctx, stop := context.WithCancel(conn.CloseRead(r.Context()))
defer stop()
go func() {
	select {
	case <-sink.overflow:   // 待ち行列があふれた
	case <-h.closing:       // サーバーが止まる
	case <-ctx.Done():      // 接続が閉じた
	}
	stop()
}()
```

どれが起きても `ctx` が取り消されるので、書き込みの途中であっても中断されます。複数の合図を1つの `ctx` に束ねる、応用の利く形です。

`case <-ctx.Done()` があるおかげで、接続が普通に閉じた場合もこのゴルーチンは終わります。これを忘れると、ゴルーチンが残り続けます(ゴルーチンリーク)。**ゴルーチンを起動するときは、必ず終わる条件を書く**のが鉄則です。

同じ `stop` を呼ぶゴルーチンが、もう1つあります。間隔ごとに ping を送り、応答がなくなると戻る関数を動かすものです([WebSocket](03-websocket.md#届かなくなった接続を見つける))。

```go
go func() {
	h.pingUntilUnreachable(ctx, conn)   // 応答がなくなるか、ctx が終わると、戻る
	stop()
}()
```

こちらも、`ctx` が終われば戻るので、残りません。ping の1回ごとの期限は、`context.WithTimeout(ctx, h.pingTimeout)` で、接続の `ctx` から作っています。接続が終われば、応答を待つのもやめます。

### 取り消しを、あえて伝えない

逆に、取り消しを切り離す箇所が1つあります。プレゼンスの変化を相手に届ける手順です。

[`server/internal/usecase/presence.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/presence.go#L51-L57)(L51〜L57)

```go
// 状態は、既に変わっている。要求が終わったこと(端末が、応答を待たずに接続を切った、など)で、変化が届かなくならないように、
// ctx の取り消しを外して使う。
func (a presenceAnnouncer) announce(ctx context.Context, user domain.UserID, after domain.Presence, changed bool) {
	if !changed {
		return
	}
	ctx = context.WithoutCancel(ctx)
```

状態は、アダプターの中で既に変わっています。ここで、要求の `ctx` が取り消されたからと相手を引くのをやめると、「状態は変わったのに、誰にも届かない」ことになります。そこで、`context.WithoutCancel` で、取り消しを外した `ctx` に替えています。後戻りできない処理の続きに使う形です。

## WaitGroup: 終わりを待つ

停止時に、開いているすべての接続が片付くのを待つために使っています。

[`server/internal/adapter/httpapi/handler.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L116-L134)(L116〜L134)

```go
// Close は、開いている配信の接続を閉じ、閉じ終わるのを、ctx が終わるまで待つ。サーバーを停止するときに呼ぶ。
func (h *Handler) Close(ctx context.Context) {
	h.mu.Lock()
	if !h.closed {
		h.closed = true
		close(h.closing)
	}
	h.mu.Unlock()

	done := make(chan struct{})
	go func() {
		h.streams.Wait()
		close(done)
	}()
	select {
	case <-done:
	case <-ctx.Done():
	}
}
```

`WaitGroup.Wait` には期限を付けられません。そこで、別のゴルーチンで待って結果をチャネルで受け、`ctx` の期限と競わせています。

`Add` と「停止中か」の確認が同じロックの中にあるのも意図的です([`stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L123-L132))。別々にすると、`Wait` が終わった後に新しい接続が加わる隙間ができます。

## DB に任せる排他

「同じ識別名の登録は1人だけ」「同じ送信は1件だけ」は、Go のロックではなく DB の一意制約で守っています。サーバーが2台になれば、Go のロックは互いに効かないからです。

| 守りたいこと | 手段 | サーバーが増えても有効か |
|---|---|---|
| 会話は2人に1つ、送信は1件 | DB の一意制約 | はい |
| 会話内の連番 | DB の行ロック | はい |
| レート制限 | メモリの Mutex | いいえ(出力ポートごと差し替える) |
| 配信の宛先、オンラインかどうか | メモリの RWMutex | いいえ(同上) |

詳しくは [トランザクションと同時実行](../03-database/03-transactions.md) へ。

## 競合を見つける道具: -race

`make server-test` は `go test -race ./...` を実行します。実行中のメモリアクセスを監視し、ロックなしの同時アクセスを見つけると報告する仕組みです。

見つけられるのは**実際に実行された経路の、データ競合だけ**です。デッドロックや「判定と更新の間の隙間」のような論理的な競合は、`-race` では見つかりません。だから、競合を意図的に起こすテストと併用しています。
