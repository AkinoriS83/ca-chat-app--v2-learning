# 8. 組み立て

ファイル: [`server/cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/cmd/server/main.go)

ここまでの部品は、どれも自分では依存先を生成しません。ユースケースは出力ポートの「何か」を受け取り、ハンドラーは入力ポートの「何か」を受け取ります。では、その「何か」に本物を入れるのは誰でしょうか。

それが**組み立て**(Composition Root)です。すべての層を `import` できる、ただ1つの場所です。

## build 関数

[`server/cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/cmd/server/main.go#L219-L254)(L219〜L254)

```go
func build(ctx context.Context, opts options, logger *slog.Logger) (http.Handler, inport.Sweep, func(context.Context) error, error) {
	// アダプターは、出力ポートの型として、ユースケースに渡す。
	st, err := openStores(ctx, opts)
	if err != nil {
		return nil, nil, nil, err
	}
	var delivery outport.DeliveryRegistry = memdelivery.New()
	var limiter outport.RateLimiter = memratelimit.New()
	var hasher outport.SecretHasher = argon2hasher.New()
	var guidance outport.GuidanceSender = fileguidance.New(opts.guidanceDir, opts.publicURL)
	var events outport.EventRecorder = slogevents.New(logger)
	now := opts.now

	handler := httpapi.New(httpapi.Config{
		RequestRegistration:  usecase.NewRequestRegistration(st.accounts, st.applications, limiter, guidance, events, now),
		CheckRegistration:    usecase.NewCheckRegistration(st.applications, now),
		CompleteRegistration: usecase.NewCompleteRegistration(st.applications, st.accounts, limiter, hasher, events, now),
		Login:                usecase.NewLogin(st.accounts, st.sessions, limiter, hasher, delivery, events, now),
		Logout:               usecase.NewLogout(st.sessions, delivery, events, now),
		CurrentSession:       usecase.NewCurrentSession(st.sessions, now),
		FindPartner:          usecase.NewFindPartner(st.sessions, st.users, limiter, events, now),
		SendMessage:          usecase.NewSendMessage(st.sessions, events, st.users, st.messages, delivery, now),
		ReadHistory:          usecase.NewReadHistory(st.sessions, events, st.users, st.messages, now),
		Subscribe:            usecase.NewSubscribe(st.sessions, events, delivery, now),
		StaticDir:            opts.static,
		AllowedHosts:         opts.allowedHosts,
		Logger:               logger,
	})
	var sweep inport.Sweep = usecase.NewSweep(st.sessions, st.applications, limiter, delivery, now)

	cleanup := func(ctx context.Context) error {
		handler.Close(ctx)
		return st.close()
	}
	return handler, sweep, cleanup, nil
}
```

上から順に読めます。

1. 出力側アダプターを生成する。
2. それらを渡して、ユースケースを生成する。
3. ユースケースを渡して、ハンドラーを生成する。

層の図と生成の順が対応しています。どのユースケースが何を使うのかも、この1画面で一覧できます。

## インターフェイスの型の変数で受ける

見過ごしやすい書き方があります。

```go
var limiter outport.RateLimiter = memratelimit.New()   // このプロジェクトの書き方
limiter := memratelimit.New()                          // 普通の Go の書き方
```

どちらも動きます。しかし2つ目の書き方では、構造の検査が失敗します。実際に試した出力がこちらです。

```console
Dependency memratelimit -\-> usecase not allowed
  ├─ memratelimit memratelimit.Limiter in /internal/adapter/memratelimit/memratelimit.go:18
  └─ usecase NewFindPartner in /internal/usecase/find_partner.go:25

     cmd/server/main.go:239
     >  239 |     FindPartner:          usecase.NewFindPartner(st.sessions, st.users, limiter, events, now),
```

go-arch-lint には、`import` だけでなく「関数にどの型の値を渡しているか」を追う検査(deepScan)があります。具体的なアダプターの型のままユースケースに渡すと、「ユースケースがアダプターに依存している」と見なすのです。

型を明示して受けるのは、検査に合わせるためだけではありません。「`memratelimit` の `Limiter` を渡す」ではなく「`RateLimiter` として渡す」と読めるので、組み立ての意図がコードに残ります。

## DI コンテナを使わない

依存の注入というと、専用のツールを思い浮かべるかもしれません。このプロジェクトは手で書いています([ADR-0002](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0002-server-language.md))。

| | 手で書く | DI コンテナ |
|---|---|---|
| つなぎ方の誤り | コンパイルエラー | 方式によっては、起動時のエラー |
| 追跡 | 定義へジャンプで追える | 設定や生成コードを読む |
| 部品が増えたとき | 行が増える | 増えにくい |

部品が約20個の規模では、手で書いても40行程度です。**依存性の注入は、ツールではなく書き方です。** コンストラクターで受け取るだけで成立します。

## 処理を書かない

組み立ては全能です。すべての層が見えるので、何でも書けてしまいます。だからこそ「部品を生成してつなぐほかに、処理を持たない」という規律があります。

ここに `if` を含む業務の処理を書き始めると、どの層の規則にも縛られないコードが生まれます。構造の検査も、サーバーの中のパッケージならどれでも `import` を許しているので、頼れるのはレビューだけです。

許されている条件分岐は、起動時の指定に応じて部品を**選ぶ**ことだけです。

[`server/cmd/server/main.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/cmd/server/main.go#L189-L211)(L189〜L211)

```go
// openStores は、起動時の指定に応じて、2つの保管先の、どちらか一方だけを開く(ADR-0011)。
// 受け取る、保管のアダプターの型は、保管先に依らず、同じである(ADR-0016)。
func openStores(ctx context.Context, opts options) (stores, error) {
	var store *sqlstore.Store
	if opts.pgURL != "" {
		// パスワードは、ファイルから読み、接続の設定に入れる。末尾の改行は、除く。エラーの文面に、内容を含めない。
		raw, err := os.ReadFile(opts.pgPasswordFile)
		if err != nil {
			return stores{}, fmt.Errorf("-pg-password-file のファイルを、読めなかった: %w", err)
		}
		store, err = sqlstore.OpenPostgres(ctx, opts.pgURL, strings.TrimRight(string(raw), "\r\n"))
		if err != nil {
			return stores{}, err
		}
	} else {
		var err error
		store, err = sqlstore.OpenSQLite(ctx, opts.db)
		if err != nil {
			return stores{}, err
		}
	}
	return stores{users: store.Users(), accounts: store.Accounts(), applications: store.Applications(), sessions: store.Sessions(), messages: store.Messages(), close: store.Close}, nil
}
```

PostgreSQL と SQLite のどちらを開くかを、ここで決めます。受け取る型はどちらも `*sqlstore.Store` なので、この先のコードは DB の種類を知りません。

## テストから呼べるようにする

`build` は `main` から分かれています。待ち受けの開始、終了の合図、プロセスの終了コードは `run` と `main` の側にあります。

この分離のおかげで、通しのテストは**本番と同じ組み立て**を使えます。

[`server/cmd/server/helpers_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/cmd/server/helpers_test.go#L99-L106)(L99〜L106)

```go
clock := &testClock{at: t0}
handler, sweep, cleanup, err := build(context.Background(), options{
	db: ":memory:", static: static, allowedHosts: []string{"localhost", "127.0.0.1"},
	guidanceDir: guidanceDir, publicURL: publicURL, now: clock.now,
}, slog.New(slog.NewTextHandler(logs, nil)))
if err != nil {
	t.Fatal(err)
}
```

DB をメモリ上の SQLite にし、時計を進められるものにするだけ。部品の組み合わせはテスト用に書き直されていません。つなぎ間違いも、このテストで見つかります。

`now` が `options` のフィールドになっている点にも注目です。コマンドラインの引数ではなく、`main` が `time.Now` を入れ、テストが偽の時計を入れます。

## まとめ

- 本物を選んで渡す場所を、1か所に集める。
- インターフェイスの型で受けて、何として渡すかを明示する。
- 処理を書かない。選んで、作って、つなぐだけ。
- 組み立てを関数に切り出し、テストと本番で同じものを使う。

全部品が揃いました。実際の要求がどう流れるかを追います。→ [9. 処理を追いかける](09-walkthroughs.md)
