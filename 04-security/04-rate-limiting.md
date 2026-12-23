# レート制限

ファイル: [`domain/ratelimit.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/domain/ratelimit.go)、[`memratelimit.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memratelimit/memratelimit.go)、決定は [ADR-0015](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0015-rate-limit.md)

## 何を、どれだけ制限するか

| 操作 | 単位 | 上限 | 防ぎたいこと |
|---|---|---|---|
| 登録の申し込み | 宛先の連絡先ごと | 24時間に5回 | 他人のメールアドレスへの大量送信 |
| 登録の申し込み | 送信元ごと | 1時間に20回 | 無差別な申し込み |
| 登録の完了 | 送信元ごと | 1時間に30回 | アカウントの大量作成、識別名の探索 |
| ログインの**失敗** | 連絡先ごと | 15分に10回 | 1つのアカウントへの総当たり |
| ログインの**失敗** | 送信元ごと | 15分に30回 | 多くのアカウントに少しずつ試す攻撃 |
| 相手の特定 | 利用者ごと | 1時間に30回 | 識別名の総当たり |
| メッセージの送信 | 利用者ごと | 1分に60回 | プログラムによる連続した送信 |

1つの攻撃に、2つの軸で備えています。連絡先ごとの制限だけでは、アカウントを変えながら試す攻撃(パスワードスプレー)を防げません。送信元ごとだけでは、多数の IP から1人を狙う攻撃を防げません。

## スライディングウィンドウ

「15分に10回」を数える方式は、いくつもあります。

| 方式 | 内容 | この用途での問題 |
|---|---|---|
| 固定ウィンドウ | 0分〜15分、15分〜30分、と区切って数える | 区切りをまたぐと、短時間に上限の2倍近くまで通る |
| トークンバケット | 一定の速さで補充される枠から取る | 「遡って N 回」とは数え方が違う |
| **スライディングウィンドウログ**(採用) | 要求の時刻を全部覚え、今から遡って数える | 覚える量が多い |

[`server/internal/adapter/memratelimit/memratelimit.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memratelimit/memratelimit.go#L30-L50)(L30〜L50)

```go
// count は、key の、at から遡って、Window の間(at-Window より後)に加えた時刻の数を返す。ロックを持って呼ぶ。
func (l *Limiter) count(key domain.RateKey, at time.Time) int {
	since := at.Add(-key.Limit.Window)
	n := 0
	for _, t := range l.times[key] {
		if t.After(since) {
			n++
		}
	}
	return n
}

// firstExceeded は、keys の順で、上限に達している、最初のものを返す。ロックを持って呼ぶ。
func (l *Limiter) firstExceeded(at time.Time, keys []domain.RateKey) (domain.RateKey, bool) {
	for _, key := range keys {
		if l.count(key, at) >= key.Limit.Max {
			return key, true
		}
	}
	return domain.RateKey{}, false
}
```

「遡って15分」を定義通りに数えるので、境界の振る舞いが明快です。覚える量は上限の回数で頭打ちになる(上限に達した後の要求は、記録しない)ため、数十人規模では問題になりません。

## 使い分ける操作

| 操作 | 意味 | 使う場面 |
|---|---|---|
| `Take` | 判定して、通れば数える。1つの操作として | 申し込み、完了、相手の特定、メッセージの送信 |
| `Check` | 判定だけ | ログインの照合の前 |
| `Add` | 数えるだけ | ログインに失敗した後 |
| `Reset` | 消す | ログインに成功した後(連絡先ごとだけ) |
| `Purge` | 古い記録を消す | 定期処理 |

`Take` は複数の単位を受け取り、**全部通るときだけ全部に**加えます。片方で拒否された要求が、もう片方の数を消費しないようにするためです。

### 成功しても、送信元ごとの数は消さない

ログインに成功すると、連絡先ごとの失敗の数は消えます。送信元ごとの数は**消しません**。消すと、攻撃者が自分のアカウントで時々ログインに成功するだけで、制限を何度でも解除できてしまうからです。

## 同時に届いた試行の問題

ログインは「失敗した回数」を数えるので、照合が終わるまで数えられません。ここに隙間があります。

攻撃者が100個の要求を同時に送ると、どれも「失敗はまだ0回」と判定されて、全部が照合に進みかねません。

解決策は、[計算の枠](01-password-hashing.md#同時に計算する数を制限する)と組み合わせることでした。

```mermaid
flowchart LR
  A["枠を得る<br/>(同時に4つまで)"] --> B["上限を判定"] --> C["照合"] --> D["失敗を数える"] --> E["枠を返す"]
```

枠を得た**後に**判定し、数え終わってから枠を返します。判定から記録までの間にいられるのは最大4つなので、上限を超えて照合される試行は、多くても3つです。

順番を間違えると、途端に破れます。

| 誤った順番 | 起きること |
|---|---|
| 判定してから枠を待つ | 100個すべてが判定を通り、順番に照合される |
| 枠を返してから数える | 次の試行が、まだ数えられていない状態で判定される |

だから、ユースケースのテストがこの順番を固定しています。「多少の超過は受け入れ、その量に上限を設ける」という割り切りも、ADR に残されています。

## 手順のどこで判定するか

上限は、「何回まで」だけでなく、**手順のどこで判定するか**でも性質が変わります。メッセージの送信が分かりやすい例です。

[`server/internal/usecase/send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/send_message.go#L56-L75)(L56〜L75)

```go
// 3. 同じ送信を、既に保管していれば、そのメッセージを返す。相手と本文は、検証しない。配信も、行わない。
//    上限は、判定せず、数えない。上限に達していても、完了を返す(RC-D5)。
existing, found, err := uc.store.FindBySend(ctx, actor.ID, sendID)
if err != nil {
	return inport.MessageOutput{}, fmt.Errorf("同じ送信を、保管しているかを確かめられなかった: %w", err)
}
if found {
	return uc.outputFor(existing, actor.ID)
}

// 4. 上限を判定する。単位は、利用者であり、相手に依らない。判定を通った要求は、この後に、相手や本文の検証で
//    拒否されても、処理に失敗しても、数える(RC-D5)。上限に達している利用者への応答を、相手の有無と、本文の正否に
//    依らないものにするため、検証より先に判定する(R-2)。
ok, exceeded, err := uc.limiter.Take(ctx, at, domain.RateKey{Limit: domain.LimitSendPerUser, Unit: string(actor.ID)})
if err != nil {
	return inport.MessageOutput{}, fmt.Errorf("送信の上限を判定できなかった: %w", err)
}
if !ok {
	return inport.MessageOutput{}, rateLimited(ctx, uc.events, in.Caller.Source, actor.ID, exceeded)
}
```

| 位置 | 理由 | 逆にすると |
|---|---|---|
| 送り直しの判定(手順3)の**後** | 保管済みのメッセージの送り直しは、数えずに完了を返す | 応答が届かなかっただけの送信が、送り直すたびに数を使い、上限に当たると「送れていない」ように見える |
| 相手と本文の検証(手順5、6)の**前** | 上限に達した利用者への応答を、相手がいるかどうかに依らないものにする | 上限を超えた後も、応答の違いから、相手が存在するかどうかを調べ続けられる |

2つ目のために、検証で拒否される送信も数に入ります。存在しない相手への送信を繰り返せば、それだけで上限に達します。

### 5つ目の操作を加えても、境界は変わらなかった

送信は、上限を当てる5つ目の操作です(登録の申し込み、登録の完了、ログイン、相手の特定に続く)。加えるために変えた本体は、上限の値を置くドメイン(`ratelimit.go`)、ユースケース(`send_message.go`)、組み立て(`main.go`)の3つだけでした。出力ポート `RateLimiter`、アダプター `memratelimit`、拒否の理由からの応答(429)を決めるハンドラーは、そのままです([観察記録 O-19](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md#o-19))。

上限の値と単位を、出力ポートの引数(`RateKey`)で渡す形にしてあったからです。アダプターは「何を制限しているか」を知らず、渡されたものを数えるだけなので、操作が増えても手を入れる必要がありません。

## 送信元を、何で見分けるか

[`server/internal/adapter/httpapi/operations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/httpapi/operations.go#L22-L30)(L22〜L30)

```go
// source は、送信元を返す。接続の相手のアドレスから、ポートの番号を除いたものである。
// 要求のヘッダーが伝える、中継の前のアドレス(X-Forwarded-For など)は、使わない(ADR-0015「送信元」)。
func source(r *http.Request) string {
	host, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		return r.RemoteAddr
	}
	return host
}
```

`X-Forwarded-For` ヘッダーを**使わない**と明言しています。このヘッダーは要求を送る側が自由に書けるので、値を変えるだけで制限を逃れられるからです。

リバースプロキシの後ろに置くと、今度はすべての要求が同じアドレス(プロキシ)から来たように見えます。その場合は「信頼できるプロキシが付けた値だけ」を使う設計に変える必要があります。環境によって正解が変わる、間違えやすい点です。ローカルの Docker 環境では、すでに全員が同じ送信元に見えます。

## メモリに持つことの帰結

- サーバーを再起動すると、数は消える。利用者が起こせることではないので、許容している。
- 複数台にすると、台数の分だけ緩くなる。そのときは出力ポートの実装を、Redis などを使うものに差し替える。
- 連絡先が DB やバックアップに残らない。プライバシーの面では利点になる。
