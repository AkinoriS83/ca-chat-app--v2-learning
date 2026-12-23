# database/sql とドライバ、SQL を発行する口

ファイル: [`sqlstore/sqldb/sqldb.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go)

## 2つの DB を使い分ける

| 場面 | DB | 理由 |
|---|---|---|
| 通常の起動、動作検証 | PostgreSQL 19 | 実サービスの要求に応えられ、複数のサーバーから使える |
| 通しのテスト、E2E テスト | SQLite(メモリ上) | 別プロセスが要らず、テストごとに一瞬で新しい DB を作れる |
| 保管アダプターのテスト | **両方** | どちらでも同じ契約を守ることを確かめる |

最初は SQLite だけでした([ADR-0006](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0006-message-store.md))。後に PostgreSQL を加え([ADR-0011](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0011-runtime-store.md))、さらに2つのアダプターを1つにまとめています([ADR-0016](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0016-store-adapter-composition.md))。

「テストと本番で DB が違ってよいのか」という疑問はもっともです。このプロジェクトは、危険が潜む場所を保管アダプターに限定し、そのテストを両方の DB で動かすことで折り合いを付けました。並び順や一意性のように**DB の振る舞いで結果が決まる**受け入れ基準は、SQLite だけのテストで確かめたことにしない、という決まりもあります。

## database/sql は共通の窓口

Go の標準ライブラリ `database/sql` は、DB に共通の操作(問い合わせ、トランザクション、接続プール)を定めています。実際の通信はドライバが担います。

| ドライバ | 特徴 |
|---|---|
| `github.com/jackc/pgx/v5` | PostgreSQL 用。`stdlib` パッケージを通して `database/sql` から使う |
| `modernc.org/sqlite` | SQLite を Go に移植したもの。C コンパイラが要らない |

どちらも C に依存しないため、`CGO_ENABLED=0` でビルドした実行ファイルは単独で動きます。`scratch`(空のイメージ)に置くだけのコンテナが作れるのは、この選択のおかげです([Docker と Compose](../07-dev-environment/01-docker-and-compose.md))。

## ORM を使わない

SQL は手書きです。表は5つ、問い合わせも二十数個なので、負担は小さい。ORM を避けた理由として ADR は「表と型の対応を ORM の作法に合わせることになり、保管の詳細が内側へ漏れるきっかけになる」ことを挙げています。

ただし、手書きには SQL インジェクションの危険が伴います。次の節が、その対策です。

## 見どころ: SQL の連結を、コンパイルエラーにする

危険なのは、利用者の入力を SQL に連結することです。

```go
// 危険な例
db.Query("SELECT … FROM users WHERE handle = '" + handle + "'")
```

普通は「プレースホルダーを使いましょう」という約束と、レビューや静的検査で防ぎます。このプロジェクトは、**Go の型の規則だけで**不可能にしました。

[`server/internal/adapter/sqlstore/sqldb/sqldb.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go#L50-L61)(L50〜L61)

```go
// statement は、問い合わせの文。名前を公開しないため、口の外からは、文字列の定数だけを渡せる。
type statement string

// Queryer は、DB と、Tx に共通の操作。
type Queryer interface {
	// Exec は、文を実行し、変わった行の数を返す。
	Exec(ctx context.Context, query statement, args ...any) (affected int64, err error)
	// QueryRow は、1行を読む。読むのは、戻り値の Scan を呼んだ時点である。
	QueryRow(ctx context.Context, query statement, args ...any) Row
	// Query は、複数の行を、行ごとに、each に渡し、読み終えて、閉じる。each が、エラーを返した場合は、そこで、やめる。
	Query(ctx context.Context, each func(scan func(dest ...any) error) error, query statement, args ...any) error
}
```

`statement` は小文字で始まる**非公開**の型です。パッケージの外からは名前を書けません。では、どうやって引数に渡すのでしょうか。

Go の文字列リテラルと定数は「型のない定数」で、代入先の型に自動で変換されます。変数や連結の結果は `string` 型に確定しているので、自動では変換されません。

| 渡す値 | 結果 |
|---|---|
| `"SELECT … WHERE id = $1"`(リテラル) | コンパイルできる |
| 定数、定数だけの連結 | コンパイルできる |
| `"… '" + handle.String() + "'"` | **コンパイルエラー** |
| `fmt.Sprintf("… %s", x)` | **コンパイルエラー** |
| `string` 型の変数 | **コンパイルエラー** |

明示的に変換しようにも、`sqldb.statement(x)` とは書けません。実際に連結を試した出力です。

```console
accounts.go:58:3: cannot use "SELECT … WHERE handle = '" + handle.String() + "'"
  (value of type string) as sqldb.statement value in argument to s.db.QueryRow
```

「気を付ける」を「書けない」に変える。この手法は、SQL に限らず HTML やシェルのコマンドにも応用できます。

残る抜け道は「`sqldb` を通さず `database/sql` を直接使う」ことですが、depguard が `sqldb` 以外での `import` を禁じています。型と検査が、互いの穴を塞いでいます。

### 静的検査ではだめだったのか

golangci-lint には、SQL の組み立てを報告する gosec という検査があります。ADR-0011 によれば、実際に試したところ、`fmt.Sprintf` を引数に直接書く形などは報告されませんでした。一部の書き方だけを見つける検査より、型による保証のほうが確実、という判断です。

## 「行がない」を、エラーにしない

[`server/internal/adapter/sqlstore/sqldb/sqldb.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go#L85-L100)(L85〜L100)

```go
// Row は、QueryRow の結果。
type Row struct {
	row *sql.Row
}

// Scan は、行を、dest に読む。行がない場合は、エラーとせず、found を false にする。
func (r Row) Scan(dest ...any) (found bool, err error) {
	err = r.row.Scan(dest...)
	if errors.Is(err, sql.ErrNoRows) {
		return false, nil
	}
	if err != nil {
		return false, err
	}
	return true, nil
}
```

`database/sql` は、行がないことを `sql.ErrNoRows` というエラーで表します。それを `found bool` に変換して、上の層が `database/sql` を知らなくて済むようにしています。

## トランザクションを、関数で包む

[`server/internal/adapter/sqlstore/sqldb/sqldb.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go#L171-L188)(L171〜L188)

```go
// InTx は、fn を、1つのトランザクションの中で呼ぶ。
//
// fn が、エラーを返した場合は、取り消して、そのエラーを、そのまま返す。返さなかった場合は、コミットする。
func (d *DB) InTx(ctx context.Context, fn func(tx *Tx) error) error {
	tx, err := d.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("sqldb: トランザクションを始められなかった: %w", err)
	}
	// コミットの後では、何もしない。fn の中の異常(パニック)でも、取り消す。
	defer func() { _ = tx.Rollback() }()
	if err := fn(&Tx{tx: tx}); err != nil {
		return err
	}
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("sqldb: コミットできなかった: %w", err)
	}
	return nil
}
```

`Begin` と `Commit` を呼ぶ側に任せると、`Rollback` の書き忘れが起きます。関数を渡す形なら、エラーを返せば取り消し、`nil` を返せば確定、と単純になります。`defer` の `Rollback` は、確定した後では何もしません。パニックが起きたときの保険も兼ねています。

## 接続の指定

| 指定 | 値 | 意味 |
|---|---|---|
| SQLite `_busy_timeout` | 5000 | 書き込みの順番待ちを5秒まで |
| SQLite `_foreign_keys` | 1 | 外部キー制約を有効に(既定は無効) |
| SQLite `_txlock` | immediate | トランザクションを、最初から書き込みとして始める |
| PostgreSQL `lock_timeout` | 5000 | ロックの順番待ちを5秒まで |
| PostgreSQL 開く接続の数の上限 | 20 | 接続プールが開く接続を、DB の上限(`max_connections`、今は100)より少なくする |

5秒という値には根拠があります。クライアントは応答を10秒待ちます。サーバーがそれより早く諦めれば、利用者は「応答なし」ではなく「失敗した」という明確な結果を受け取れます。**内側のタイムアウトは、外側より短く**。覚えておきたい原則です。

### 接続の数に上限を置く

`database/sql` の接続プールは、既定では、開く接続の数を制限しません(ADR-0022 が、標準ライブラリの文書で確かめています)。ふだんは困りませんが、サーバーを再起動した直後のように、多くのタブが同時に再接続して取得を求めると、同時の問い合わせが DB の側の上限を超えうる、というのが ADR の見立てです。超えた要求は処理の失敗になり、たまたま同じ時に送信した、ほかの利用者まで巻き込みます。

そこで、プールの側に、DB より小さい上限を置いています([`postgresMaxOpenConns`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go#L43-L48))。上限に達している間の要求は、失敗せず、接続が空くか、要求の `ctx` が終わるまで待ちます。**あふれたら失敗させるのではなく、手前で並ばせる**わけです。

この値は、サーバー1台あたりのものです。サーバーを増やせば合計が DB の上限を超えうるので、そのときに見直す、とコメントに書かれています。2つの値の関係を、機械は確かめてくれません。

### メモリ上の SQLite の落とし穴

`:memory:` の DB は、**接続ごとに別の DB** になります。接続プールが2本目の接続を作ると、表のない空の DB につながってしまいます。そこで接続を1本に固定し、閉じさせない設定にしています([`OpenSQLite`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/sqldb/sqldb.go#L124-L151))。

接続が1本だと、別の問題も生まれます。行を読んでいる途中で別の問い合わせを出すと、接続の空きを永久に待って止まります。`Query` が「すべて読み終えて閉じてから戻る」形なのは、これを防ぐためです。
