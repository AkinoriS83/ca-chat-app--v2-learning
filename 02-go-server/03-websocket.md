# WebSocket によるリアルタイム配信

ファイル: [`httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go)

## なぜ WebSocket か

HTTP は、クライアントが求めてサーバーが応える仕組みです。相手からメッセージが届いたことを、サーバーのほうから知らせるには別の手段が要ります。[ADR-0005](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0005-communication.md) は次の案を比べました。

| 方式 | 利点 | 採らなかった理由 |
|---|---|---|
| ポーリング | 仕組みが最も単純 | 即時に届かない。間隔を縮めると要求が増える |
| Server-Sent Events | HTTP の上で動く。再接続が標準 | 暗号化なしの HTTP/1.1 では、1ブラウザの接続数の上限(一般に6)を配信の接続が占有する。将来の通話の制御では双方向が要る |
| gRPC など | 型を両側で共有できる | 道具立てが過大 |
| **WebSocket**(採用) | 双方向で即時 | — |

ただし、**すべてを** WebSocket にはしていません。

| 向き | 方式 | 理由 |
|---|---|---|
| クライアント → サーバー(操作) | HTTP | 要求と応答の対応、状態コード、タイムアウトが最初から備わっている |
| サーバー → クライアント(配信) | WebSocket | サーバーから送れる |

WebSocket で操作も行うと、「どの応答がどの要求のものか」を自分で管理することになります。役割で使い分けるのが、この設計の要点です。

## 使うライブラリ

[`github.com/coder/websocket`](https://github.com/coder/websocket) です。`context.Context` に対応し、接続を受け付ける処理が**既定で別オリジンを拒否**します。既定が安全側にあることは、ライブラリを選ぶ重要な基準です。

## 接続を扱う流れ

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L109-L191)(L109〜L191)

```go
// handleStream は、配信の接続(WebSocket)を開き、接続が閉じるまで、メッセージと、プレゼンスの変化を書き込む。
func (h *Handler) handleStream(w http.ResponseWriter, r *http.Request) {
	// 1. 端末へ届ける口を作る。
	sink := newStreamSink()

	// 2. 配信の宛先として登録する。拒否された場合は、接続を受け付けない(RL-25)。
	cancel, err := h.cfg.Subscribe.Execute(r.Context(), inport.SubscribeInput{Caller: streamCaller(r)}, sink)
	if err != nil {
		h.writeUseCaseError(w, r, "stream", err)
		return
	}
	// 6. 終わるときに、登録を解除する。解除は、ユースケースが返した関数を通して行う(ADR-0007「登録の経路」)。
	defer cancel()

	// サーバーを停止している間は、新しい接続を、受け付けない。
	h.mu.Lock()
	if h.closed {
		h.mu.Unlock()
		writeError(w, http.StatusServiceUnavailable, codeInternal)
		return
	}
	h.streams.Add(1)
	h.mu.Unlock()
	defer h.streams.Done()

	// 3. 接続を受け付ける。別のオリジンからの要求は、ライブラリが、既定の動作で拒否する。オリジンを許す指定は、加えない。
	conn, err := websocket.Accept(w, r, nil)
	if err != nil {
		return
	}
	defer func() { _ = conn.CloseNow() }()

	// 4. 接続が閉じたことを知るために、読み取りを、ライブラリに任せる。端末からサーバーへの向きに、データは、送らない。
	ctx, stop := context.WithCancel(conn.CloseRead(r.Context()))
	defer stop()
	// 待ち行列が、あふれたときと、サーバーを停止するときに、書き込みの途中であっても、手順5を終わらせる。
	go func() {
		select {
		case <-sink.overflow:
		case <-h.closing:
		case <-ctx.Done():
		}
		stop()
	}()
	// 応答がないときも、同じく、手順5を終わらせて、接続を閉じ、登録を解除する。
	// 手順5と、別に動かすのは、応答を待つ間も、メッセージと、合図の書き込みを、止めないためである。
	go func() {
		h.pingUntilUnreachable(ctx, conn)
		stop()
	}()

	// 5. 待ち行列から取り出して、接続へ書き込む。接続が閉じるか、書き込みに失敗するか、待ち行列があふれるか、
	//    ping への応答がないか、知らせを受けるまで、繰り返す。同じ繰り返しの中で、間隔ごとに、合図を書き込む。
	//    合図は、メッセージを書き込んでいる間も、同じ間隔で送る(届いている間は、タブが、切断としないためである)。
	alive := time.NewTicker(h.aliveInterval)
	defer alive.Stop()
	for {
		// 知らせを、待ち行列より先に確かめる。知らせを受けた後は、待ち行列に残るメッセージを、書かない(RL-18)。
		select {
		case <-sink.invalidated:
			writeNotice(ctx, conn)
			return
		default:
		}
		select {
		case <-ctx.Done():
			// 接続は、終わるときに、相手の応答を待たずに閉じる(上の defer)。
			// 閉じる合図への応答を待つと、応答しない端末が、サーバーの停止を、遅らせるためである。
			return
		case <-sink.invalidated:
			writeNotice(ctx, conn)
			return
		case frame := <-sink.queue:
			if err := writeFrame(ctx, conn, frame); err != nil {
				return
			}
		case <-alive.C:
			if err := writeAlive(ctx, conn); err != nil {
				return
			}
		}
	}
}
```

順に見ていきます。

### 1〜2. 受け付ける前に、登録する

WebSocket の接続を受け付ける(`Accept`)のは、ユースケースが登録を認めた**後**です。拒否された場合は、普通の HTTP の応答として 401 を返せます。

先に登録するので、受け付けられた時点で配信を受け取れる状態になっています。この順序には、クライアントが頼っています。タブは、接続が成り立った**後**に、一覧と履歴を取得します。成り立った後に保管されたメッセージは配信で届き、それより前のものは取得の結果に含まれるので、2つを合わせれば欠けません([ADR-0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md)「決定」の「順」)。順を入れ替えると、どちらにも現れないメッセージが生じえます。E2E テストも「接続が受け付けられるまで待てば、以後のメッセージは必ず届く」という同じ性質に頼っています。

コードの上では手順の並びにすぎず、型は、この順を守らせてくれません。そこで、アーキテクチャ概要は、この順を「レビューで確かめる事項」に挙げています。

### 4. 閉じたことを知る

`CloseRead` は、受信をライブラリに任せて、接続が閉じたら `ctx` を取り消します。このアプリではクライアントから WebSocket でデータを送ることはないので、受信処理はこれで十分です。

その後ろで、ゴルーチンを2つ起こしています。1つは、待ち行列があふれたときとサーバーを停止するときに、もう1つは、ping に応答がなかったときに、`stop()` を呼んで `ctx` を取り消します。手順5のループは `ctx.Done()` を待っているので、終わる理由が何であっても同じ出口から抜け、`defer` が接続を閉じて、登録を解除します。出口を1つにまとめておくと、後始末を、理由ごとに書かずに済みます。

### 5. 送り続ける

`select` は、複数のチャネルを同時に待つ Go の構文です。ここでは次の4つを待ちます。

| 待つもの | 起きたこと | すること |
|---|---|---|
| `ctx.Done()` | 接続が閉じた、あふれた、ping に応答がない、サーバー停止 | 抜ける |
| `sink.invalidated` | ログイン状態が無効になった | 知らせを書いて抜ける |
| `sink.queue` | メッセージか、プレゼンスの変化が来た | 書き込む |
| `alive.C` | 合図を送る間隔が来た | 合図を書き込む |

`select` は、複数が同時に準備できていると**無作為に**1つを選びます。無効の知らせとメッセージが両方あるとき、メッセージが選ばれてしまうかもしれません。そこで、ループの先頭で知らせだけを先に確かめています。`default` を持つ `select` は待たずに抜けるので、「あれば優先、なければ次へ」になります。

接続に書き込むものは、どれも JSON の文字のメッセージで、`type` で見分けます。

| `type` | 内容 |
|---|---|
| `message` | メッセージ |
| `presence` | 会話の相手の、プレゼンスの変化 |
| `alive` | 届いていることを示す合図。内容を持たない |
| `session_invalidated` | ログイン状態が無効になった知らせ |

クライアントは、知らない `type` を読み飛ばします([`transport.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/api/transport.ts))。種類を後から足しても、古いページが壊れない作りです。

## 届かなくなった接続を見つける

接続は、**閉じられないまま**届かなくなることがあります。経路の途中が止まった場合などです。閉じる合図が来ないので、`CloseRead` は気付かず、書き込みも、すぐには失敗しません([ADR-0025](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0025-server-liveness.md) の試行では、経路を止めた45秒の間、合図の書き込みは失敗しませんでした)。

このプロジェクトは、気付く側ごとに、別の手段を置いています。

| 気付く側 | 手段 | 値 |
|---|---|---|
| タブ | サーバーが、間隔ごとに合図(`alive`)を送る。タブは、何も受け取らない時間が続くと、切断として扱う | 送る間隔 `streamAliveInterval` は10秒、タブが待つ時間 `ALIVE_WAIT_MS` は25秒 |
| サーバー | 間隔ごとに ping を送り、応答(pong)が時間内になければ、接続を閉じる | 送る間隔 `streamPingInterval` は10秒、応答を待つ時間 `streamPingTimeout` は15秒 |

似た仕組みが2つあるのは、ブラウザの制約のためです。

- **ping と pong は、ページのプログラムから見えない。** WebSocket の制御用のフレームで、ブラウザが自動で応答し、ページには知らせません。タブが「届いている」と知れるのは、アプリのデータだけです。だから合図は、普通のメッセージとして送ります([ADR-0021](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0021-connection-liveness.md)「理由」)。
- **タブに合図を送り返させる形は、ページのタイマーに左右される。** 見えていないタブでは、ブラウザがタイマーを遅らせます。pong を返すのはブラウザの通信の処理なので、ページの動きに依りません。ADR-0025 は、見えていないタブが、タイマーを遅らされている間も ping に応え続けたことを、実際のブラウザで確かめたうえで、ping を選んでいます。

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L193-L214)(L193〜L214)

```go
// pingUntilUnreachable は、間隔ごとに ping を送り、応答を受け取れなくなるか、ctx が終わると、戻る(ADR-0025)。
//
// 応答するのは、ブラウザの、通信の処理であり、ページのプログラムの動きに依らない。応答は、CloseRead の読み取りが受け取る。
// Ping は、待つ時間のほかに、ほかの書き込みの順番待ちと、ping の書き込みが、ライブラリの定める時間(5秒)を超えた場合も、
// 失敗する。端末が、データを受け取らず、書き込みが進まない場合であり、同じく、届かなくなったものとして扱う。
func (h *Handler) pingUntilUnreachable(ctx context.Context, conn *websocket.Conn) {
	ticker := time.NewTicker(h.pingInterval)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
		}
		pingCtx, cancel := context.WithTimeout(ctx, h.pingTimeout)
		err := conn.Ping(pingCtx)
		cancel()
		if err != nil {
			return
		}
	}
}
```

- **書き込みのループとは、別のゴルーチン**で動きます。応答を待つ間も、メッセージと合図の書き込みを止めないためです。
- **応答を受け取るのは、`CloseRead` の読み取り**です。受信をライブラリに任せた形のまま、`Ping` を使えます。
- **1回ごとに、期限つきの `ctx` を作る**(`context.WithTimeout`)。期限までに応答がなければ `Ping` がエラーを返し、関数が戻って、呼び出し元が `stop()` します。後は、接続が閉じた場合と同じ経路です。

値どうしには、守るべき関係があります。合図の間隔は、タブが待つ時間の半分以下(合図が1つ遅れても、切断としない)。ping の間隔と待つ時間の和は、30秒より短く(届かなくなった接続を、30秒のうちに閉じる)。前者は Go と TypeScript にまたがるので、コンパイラーにも検査の道具にも確かめられません。コメントに関係を書き、アーキテクチャ概要の「レビューで確かめる事項」に載せています。

合図も ping も、接続を持つハンドラーだけで完結しています。「届いているか」は通信の事柄で、誰に何を届けてよいかの判定を伴わないからです。接続を閉じて登録を解除した後、その利用者をオフラインにするかどうか(猶予を含む)を決めるのは、ユースケースとドメインで、ハンドラーは関わりません。テストでは、ハンドラーの非公開の項目(`aliveInterval`、`pingInterval`、`pingTimeout`)を短い値に替えて確かめています。

## 遅いクライアントへの対処

配信で最も難しいのは、**受信の遅い相手**です。素直に `conn.Write` を呼ぶと、1人の回線の遅さが全員を待たせます。

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/stream.go#L25-L38)(L25〜L38)

```go
// streamQueueSize は、端末へ届ける口が持つ、待ち行列の大きさ。
//
// 想定規模の、通常のやり取りでは、いっぱいにならず、書き込みが進まない接続が、メモリに持つ量に、
// 上限(メッセージと、プレゼンスの変化を合わせて、64件)を置ける値として、置く(計測は、していない)。
const streamQueueSize = 64

// streamSink は、配信の接続ごとの、端末へ届ける口(inport.DeliverySink の実装)。
type streamSink struct {
	queue           chan any      // 書き込むもの(streamFrame か、presenceFrame)。届いた順に入れる
	overflow        chan struct{} // 待ち行列が、あふれたときに閉じる
	once            sync.Once
	invalidated     chan struct{} // ログイン状態が無効になった知らせを、受けたときに閉じる
	invalidatedOnce sync.Once
}
```

接続ごとに64件の待ち行列を置き、2つの方針で守っています。

- **入れる側は、決して待たない。** いっぱいなら、その接続への配信をやめて閉じる。
- **書く側は、1件に10秒まで。** 超えたら失敗と見なす。

待ち行列の要素の型は `any` です。メッセージ(`streamFrame`)とプレゼンスの変化(`presenceFrame`)という2種類のものを、**届いた順のまま**1本の列に並べるためです。入れる時点で、JSON にする形の構造体に直してあるので、書く側は、中身を見分けずに `json.Marshal` するだけです。

「メッセージを捨てて大丈夫か」と心配になりますが、メッセージは保管済みです。あふれた接続は閉じられ、タブは、それを切断として扱って、再接続し、取得で合わせ直します(RC-D1〜RC-D3)。途中のメッセージが抜けたまま続けるより安全です。**配信は最善努力、保管が真実**という役割分担が、この割り切りを可能にしています。プレゼンスの変化は保管されませんが、今の状態が、一覧と履歴の取得の結果に添えられるので、同じように取り戻せます([ADR-0026](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0026-presence-delivery.md))。

## 順序は保証されない

ほぼ同時に送られた2つのメッセージは、保管の順と配信の順が入れ替わることがあります。保管を終えてから配信するまでの間に、別の要求が追い越しうるからです。

そこで、メッセージには保管時に決めた会話内の連番 `position` が付いています。クライアントは**届いた順ではなく `position` の順**に並べます([`merge`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/conversation.ts#L161-L190))。送信の応答、配信、履歴の3つの経路から同じメッセージが届いても、`position` で重複を除けます。

順序を配信の仕組みに頼らず、データに持たせる。分散した環境でも通用する、堅い方法です。プレゼンスの変化も同じ考え方で、利用者ごとに、状態が変わるたびに増える番号(`seq`)を持ち、クライアントは番号の大きいほうを採ります。

## WebSocket に特有のセキュリティ

- **CORS は効かない。** WebSocket の接続は CORS の対象外なので、別サイトのページからも接続を試みられる。接続の要求の Origin をサーバーが確かめる必要がある(Cross-Site WebSocket Hijacking への対策)。このプロジェクトではライブラリの既定の動作に任せ、テストで確かめている。
- **独自ヘッダーを付けられない。** ブラウザの `WebSocket` はヘッダーを指定できない。Cookie は付くので、認証は Cookie で行う。タブを見分ける値だけは、クエリ文字列で渡す。これは秘密ではないので、URL に載っても構わない。

## サーバーを止めるとき

`http.Server.Shutdown` は、処理中の要求が終わるのを待ちますが、WebSocket に切り替わった接続は対象外です(標準ライブラリの文書に明記されています)。そのため、ハンドラーが自分で開いている接続を数え(`sync.WaitGroup`)、停止の合図(`closing` チャネル)で閉じています([`Handler.Close`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/handler.go#L116-L134))。全体の停止手順は [起動・停止・ログ](05-lifecycle-and-logging.md) で見ます。

## 切れた後は、クライアントが合わせ直す

配信の接続が切れると、クライアントは、間隔を延ばしながら再接続を試み、成り立った後に、一覧と開いている会話を取得して、切れていた間の分を合わせます(UC-13)。

サーバーは、このための操作を1つも加えていません。「ある位置より後のメッセージを返す」ような専用の取得を作らず、今ある取得(一覧の先頭、最新の50件)と、「登録してから受け付ける」という順序だけで成り立たせています([ADR-0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md))。合わせる手順はクライアントの側にあり、[状態と手順の分離](../05-client/02-state-and-procedures.md) で扱います。

## 現在の制約

- 接続中のタブ(配信の宛先)と、オンラインかどうかの状態は、1つのサーバーのプロセスのメモリにあります。再起動すると消え、タブは再接続します。サーバーを複数にする場合は、配信のアダプターを差し替えることになります(WS-32)。
- 通信経路は、暗号化していません(`ws://`)。ローカルの開発環境の中だけで動かす前提です(SEC-2)。
- 届かなくなった接続に気付くまでの時間(どちらの側も30秒以内)は、設置環境を扱う仕様で、実際の経路の遅れを見て、見直すことになっています(RC-D1、PS-D2)。
