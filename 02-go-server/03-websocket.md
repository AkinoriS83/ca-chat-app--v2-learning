# WebSocket によるリアルタイム配信

ファイル: [`httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/stream.go)

## なぜ WebSocket か

HTTP は、クライアントが求めてサーバーが応える仕組みです。相手からメッセージが届いたことを、サーバーのほうから知らせるには別の手段が要ります。[ADR-0005](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0005-communication.md) は次の案を比べました。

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

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/stream.go#L84-L153)(L84〜L153)

```go
// handleStream は、配信の接続(WebSocket)を開き、接続が閉じるまで、メッセージを書き込む。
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

	// 5. 待ち行列から取り出して、接続へ書き込む。接続が閉じるか、書き込みに失敗するか、待ち行列があふれるか、
	//    知らせを受けるまで、繰り返す。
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
		case out := <-sink.queue:
			if err := writeFrame(ctx, conn, out); err != nil {
				return
			}
		}
	}
}
```

順に見ていきます。

### 1〜2. 受け付ける前に、登録する

WebSocket の接続を受け付ける(`Accept`)のは、ユースケースが登録を認めた**後**です。拒否された場合は、普通の HTTP の応答として 401 を返せます。

先に登録するので、受け付けられた時点で配信を受け取れる状態になっています。E2E テストは「接続が受け付けられるまで待てば、以後のメッセージは必ず届く」という性質に頼っています。

### 4. 閉じたことを知る

`CloseRead` は、受信をライブラリに任せて、接続が閉じたら `ctx` を取り消します。このアプリではクライアントから WebSocket でデータを送ることはないので、受信処理はこれで十分です。

### 5. 送り続ける

`select` は、複数のチャネルを同時に待つ Go の構文です。ここでは次の3つを待ちます。

| 待つもの | 起きたこと | すること |
|---|---|---|
| `ctx.Done()` | 接続が閉じた、あふれた、サーバー停止 | 抜ける |
| `sink.invalidated` | ログイン状態が無効になった | 知らせを書いて抜ける |
| `sink.queue` | メッセージが来た | 書き込む |

`select` は、複数が同時に準備できていると**無作為に**1つを選びます。無効の知らせとメッセージが両方あるとき、メッセージが選ばれてしまうかもしれません。そこで、ループの先頭で知らせだけを先に確かめています。`default` を持つ `select` は待たずに抜けるので、「あれば優先、なければ次へ」になります。

## 遅いクライアントへの対処

配信で最も難しいのは、**受信の遅い相手**です。素直に `conn.Write` を呼ぶと、1人の回線の遅さが全員を待たせます。

[`server/internal/adapter/httpapi/stream.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/stream.go#L25-L38)(L25〜L38)

```go
// streamQueueSize は、端末へ届ける口が持つ、待ち行列の大きさ。
//
// 想定規模の、通常のやり取りでは、いっぱいにならず、書き込みが進まない接続が、メモリに持つ量に、
// 上限(メッセージ64件)を置ける値として、置く(計測は、していない)。
const streamQueueSize = 64

// streamSink は、配信の接続ごとの、端末へ届ける口(inport.DeliverySink の実装)。
type streamSink struct {
	queue           chan inport.MessageOutput
	overflow        chan struct{} // 待ち行列が、あふれたときに閉じる
	once            sync.Once
	invalidated     chan struct{} // ログイン状態が無効になった知らせを、受けたときに閉じる
	invalidatedOnce sync.Once
}
```

接続ごとに64件の待ち行列を置き、2つの方針で守っています。

- **入れる側は、決して待たない。** いっぱいなら、その接続への配信をやめて閉じる。
- **書く側は、1件に10秒まで。** 超えたら失敗と見なす。

「メッセージを捨てて大丈夫か」と心配になりますが、メッセージは保管済みです。接続を閉じて、開き直したときに履歴から読んでもらうほうが、途中のメッセージが抜けたまま続けるより安全です。**配信は最善努力、保管が真実**という役割分担が、この割り切りを可能にしています。

## 順序は保証されない

ほぼ同時に送られた2つのメッセージは、保管の順と配信の順が入れ替わることがあります。保管を終えてから配信するまでの間に、別の要求が追い越しうるからです。

そこで、メッセージには保管時に決めた会話内の連番 `position` が付いています。クライアントは**届いた順ではなく `position` の順**に並べます([`merge`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/chat.ts#L440-L465))。送信の応答、配信、履歴の3つの経路から同じメッセージが届いても、`position` で重複を除けます。

順序を配信の仕組みに頼らず、データに持たせる。分散した環境でも通用する、堅い方法です。

## WebSocket に特有のセキュリティ

- **CORS は効かない。** WebSocket の接続は CORS の対象外なので、別サイトのページからも接続を試みられる。接続の要求の Origin をサーバーが確かめる必要がある(Cross-Site WebSocket Hijacking への対策)。このプロジェクトではライブラリの既定の動作に任せ、テストで確かめている。
- **独自ヘッダーを付けられない。** ブラウザの `WebSocket` はヘッダーを指定できない。Cookie は付くので、認証は Cookie で行う。タブを見分ける値だけは、クエリ文字列で渡す。これは秘密ではないので、URL に載っても構わない。

## サーバーを止めるとき

`http.Server.Shutdown` は、処理中の要求が終わるのを待ちますが、WebSocket に切り替わった接続は対象外です(標準ライブラリの文書に明記されています)。そのため、ハンドラーが自分で開いている接続を数え(`sync.WaitGroup`)、停止の合図(`closing` チャネル)で閉じています([`Handler.Close`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/handler.go#L101-L119))。全体の停止手順は [起動・停止・ログ](05-lifecycle-and-logging.md) で見ます。

## 現在の制約

配信の接続が切れても、クライアントは自動では再接続しません。再接続と、切れている間のメッセージの補完は、フェーズ1の後のスライスで扱う予定です(UC-13)。
