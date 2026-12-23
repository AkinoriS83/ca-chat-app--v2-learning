# 起動・停止・ログ・埋め込み

ファイル: [`cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/main.go)

## main を薄くする

```go
func main() {
	os.Exit(run(os.Args[1:], os.Stdout, os.Stderr))
}
```

`os.Exit` は `defer` を実行せずにプロセスを終えます。処理をすべて `run` に入れて終了コードを返させれば、後始末が確実に動きます。引数と出力先を渡しているので、テストからも呼べます。

## 設定はコマンドラインの引数で

標準の `flag` パッケージを使います。設定ファイルを読むライブラリは使っていません。

| 引数 | 内容 |
|---|---|
| `-addr` | 待ち受けるアドレス(既定は `127.0.0.1:8080`) |
| `-db` / `-pg-url` | SQLite の場所 / PostgreSQL の接続先(どちらか一方) |
| `-pg-password-file` | パスワードを書いた**ファイルの場所** |
| `-guidance-dir`、`-public-url`、`-static`、`-allowed-hosts` | 案内の書き出し先、公開 URL、配布物、受け付ける Host |

設計上の工夫が2つあります。

- **秘密を引数に書かせない。** 引数は `ps` などで他人から見えることがある。パスワードはファイルの場所だけを受け取り、`-pg-url` にはパスワードを含めない約束にしている。
- **既定を安全側に倒す。** `-addr` の既定は自分自身だけを指すアドレス。指定を忘れても、外部に公開されない。

誤った指定は、起動時に理由を示して失敗させます([`parseOptions`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/main.go#L132-L181))。「DB の指定がなければ適当な既定値で動く」ようなことはしません。

## 優雅な停止

`docker compose stop` は、プロセスに SIGTERM を送ります。このとき処理中の要求を途中で切らずに終わるのが、graceful shutdown です。

[`server/cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/cmd/server/main.go#L91-L130)(L91〜L130)

```go
	serveErr := make(chan error, 1)
	go func() { serveErr <- srv.Serve(listener) }()
	// 定期的な処理の入口を起動する。終了の合図で、終わる。
	var periodic sync.WaitGroup
	periodic.Go(func() { interval.Run(ctx, sweep, interval.Period, logger) })
	periodic.Go(func() { interval.RunPresence(ctx, advancePresence, interval.PresencePeriod) })
	periodicDone := make(chan struct{})
	go func() {
		defer close(periodicDone)
		periodic.Wait()
	}()
	logger.Info("起動した", "addr", listener.Addr().String(), "allowed_hosts", strings.Join(opts.allowedHosts, ","))

	code := 0
	select {
	case <-ctx.Done():
	case err := <-serveErr:
		logger.Error("待ち受けが、止まった", "error", err.Error())
		code = 1
	}

	// 新しい要求の受け付けと、定期的な処理をやめ、配信の接続を閉じ、保管先を閉じて、終わる。
	stop()
	shutdownCtx, cancel := context.WithTimeout(context.Background(), shutdownTimeout)
	defer cancel()
	select {
	case <-periodicDone:
	case <-shutdownCtx.Done():
	}
	if err := srv.Shutdown(shutdownCtx); err != nil {
		logger.Error("受け付けを、止められなかった", "error", err.Error())
		code = 1
	}
	if err := cleanup(shutdownCtx); err != nil {
		logger.Error("後始末に失敗した", "error", err.Error())
		code = 1
	}
	logger.Info("停止した")
	return code
}
```

定期的な処理は2つあります。期限を過ぎたものを消す `Run`(1分ごと)と、時間の経過によるプレゼンスの変化を進める `RunPresence`(1秒ごと)です。`periodic.Go` で、それぞれを別のゴルーチンで動かし、`sync.WaitGroup` に終わりを数えさせています。`Wait` には期限を付けられないので、待つ役のゴルーチンが、終わったら `periodicDone` を閉じます([並行処理](04-concurrency.md#waitgroup-終わりを待つ) と同じ形です)。

2つを1つのループにまとめていないのは、間隔が違うためです。`Run` の口は、呼ばれるたびに保管先を呼びます。1秒ごとにすると、保管先への削除も同じ間隔で行うことになるので、変化がなければメモリの中の走査だけで終わる `RunPresence` と分けています([`interval.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/interval/interval.go) のコメント)。

停止の順序には意味があります。

1. 合図を受ける(`ctx.Done()`)。
2. 定期処理が、2つとも終わるのを待つ。
3. `srv.Shutdown`: 新しい要求を断り、処理中のものを待つ。
4. `cleanup`: WebSocket の接続を閉じ、**最後に** DB を閉じる。

DB を先に閉じると、処理中の要求が失敗します。使う側を先に止め、使われる側を後に止める。これは依存の向きから自然に導かれる順序です。

全体に10秒の期限を付けているので、応答しない接続があっても必ず終わります。

`signal.NotifyContext` は、シグナルを `context` の取り消しに変換する標準ライブラリの関数です。おかげでサーバーの停止も、要求の取り消しと同じ仕組みで扱えます。

## 構造化ログ: log/slog

```go
logger := slog.New(slog.NewTextHandler(stdout, nil))
logger.Info("起動した", "addr", listener.Addr().String())
// time=2026-12-17T… level=INFO msg=起動した addr=127.0.0.1:8080
```

文章ではなく「名前と値の組」で記録するので、`event=login_failed` のように機械で絞り込めます。出力先は標準出力で、保存や転送はコンテナの実行環境に任せます。

2種類のログがあります。

| 種類 | 書く場所 | 例 |
|---|---|---|
| 出来事 | ユースケース → `EventRecorder` → `slogevents` | ログイン成功・失敗、レート制限の超過 |
| 処理の失敗 | ハンドラー、組み立て、`interval` | DB エラー、起動と停止 |

### ログの偽造を防ぐ

利用者の入力をそのままログに書くと、改行を含む入力で**偽の記録行**を作られるおそれがあります(Log Injection)。`slog` の `TextHandler` は、改行などを含む値を引用符で囲みエスケープするので、1件の記録は必ず1行に収まります。テストでも確かめられています([`TestRecord_NewlinesDoNotSplitRecords`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/slogevents/slogevents_test.go#L60-L70))。

そもそも、連絡先や本文は記録しない方針です。何を記録しないかは [情報を漏らさない](../04-security/05-information-hiding.md) で扱います。

## 文面を実行ファイルに埋め込む: embed

案内の文面はテキストファイルですが、配布物には含まれません。ビルド時に実行ファイルへ埋め込まれます。

[`server/internal/adapter/fileguidance/compose.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/fileguidance/compose.go#L13-L20)(L13〜L20)

```go
// templates は、案内の雛形のファイル(ADR-0017)。置き場所は、texts/<言語>/<種類>.txt である。
// ファイルは、1つずつ名前で指定する。ディレクトリの単位で指定すると、ファイルを欠いても、コンパイルが通るためである。
//
//go:embed texts/ja/registration.txt
//go:embed texts/ja/already_registered.txt
//go:embed texts/en/registration.txt
//go:embed texts/en/already_registered.txt
var templates embed.FS
```

`//go:embed` はコメントに見えますが、コンパイラへの指示です。

ここに巧みな工夫があります。`//go:embed texts` とディレクトリで指定すれば1行で済むのに、あえて**1ファイルずつ**書いています。ファイルを1つ消したとき、ディレクトリ指定ではコンパイルが通ってしまいますが、名前の指定なら**コンパイルエラー**になるからです。英語版の置き忘れを、実行前に見つけられます。

## テンプレート: text/template

[`server/internal/adapter/fileguidance/texts/ja/registration.txt`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/fileguidance/texts/ja/registration.txt#L1-L11)(L1〜L11)

```text
{{define "subject" -}}
登録の手続きのご案内
{{- end}}

{{define "body" -}}
次の行き先を開いて、登録を続けてください。
{{.Link}}

有効期限: {{.ExpiresAt}}(協定世界時)
この案内に、心当たりがない場合は、何もしなくて構いません。
{{end}}
```

`{{define "subject"}}` で名前つきの部分を作り、件名と本文を1つのファイルに収めています。`{{-` と `-}}` は、前後の空白と改行を取り除く記法です。

[`server/internal/adapter/fileguidance/compose.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/fileguidance/compose.go#L62-L75)(L62〜L75)

```go
func compose(tmpl string, values any) (subject, body string, err error) {
	t, err := template.New("").Parse(tmpl)
	if err != nil {
		return "", "", fmt.Errorf("雛形を、解釈できなかった: %w", err)
	}
	var s, b strings.Builder
	if err := t.ExecuteTemplate(&s, "subject", values); err != nil {
		return "", "", fmt.Errorf("件名を、組み立てられなかった: %w", err)
	}
	if err := t.ExecuteTemplate(&b, "body", values); err != nil {
		return "", "", fmt.Errorf("本文を、組み立てられなかった: %w", err)
	}
	return s.String(), b.String(), nil
}
```

値は map ではなく**構造体**で渡しています。map だと、名前を間違えても `<no value>` と書かれた案内が送られてしまいます。構造体なら、存在しないフィールドへの参照は実行時エラーになり、テストで見つかります。

HTML のメールなら、自動でエスケープする `html/template` を使うべきです。ここは素のテキストなので `text/template` で問題ありません。
