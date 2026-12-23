# 7. 出力側アダプター

出力側アダプターは、出力ポートの約束を、具体的な技術で果たします。6つのパッケージがあります。

| パッケージ | 果たす出力ポート | 使う技術 | テスト以外の行数 |
|---|---|---|---|
| [`sqlstore`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/server/internal/adapter/sqlstore) | `UserDirectory`、`AccountStore`、`ApplicationStore`、`SessionStore`、`MessageStore`、`ConversationDirectory` | PostgreSQL、SQLite | 約1,020(`sqldb` を含む) |
| [`argon2hasher`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/argon2hasher/argon2hasher.go) | `SecretHasher`、`HashSlot` | Argon2id | 143 |
| [`fileguidance`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/server/internal/adapter/fileguidance) | `GuidanceSender` | ファイル、`text/template` | 193 |
| [`memratelimit`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memratelimit/memratelimit.go) | `RateLimiter` | メモリ(map と Mutex) | 113 |
| [`memdelivery`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memdelivery/memdelivery.go) | `DeliveryRegistry` | メモリ(map と RWMutex) | 198 |
| [`slogevents`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/slogevents/slogevents.go) | `EventRecorder` | `log/slog` | 68 |

名前の付け方に注目してください。`memratelimit` は「**メモリ**で実装したレート制限」です。パッケージ名が技術を名乗るのは、そこが詳細の置き場だからです。対する出力ポートは `RateLimiter` で、技術の名前がありません。

それぞれの技術の解説は 02〜04 のカテゴリに譲り、ここでは「アダプターとして正しい振る舞い」を見ます。

## 原則: 判定しない

アダプターが守る最も大切な約束は、**業務の判定をしない**ことです。典型がセッションの検索です。

[`server/internal/adapter/sqlstore/accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go#L237-L252)(L237〜L252)

```go
// Find は、変換した資格が一致するログイン状態を引く。有効期限を、判定しない。
func (s Sessions) Find(ctx context.Context, digest domain.CredentialDigest) (domain.Session, bool, error) {
	var row sessionRow
	found, err := s.db.QueryRow(ctx, `
SELECT s.mark, s.expires_at_ms, u.id, u.handle, u.display_name
FROM sessions AS s
JOIN users AS u ON u.id = s.user_id
WHERE s.credential_digest = $1`, digest.String()).Scan(row.dest()...)
	if err != nil {
		return domain.Session{}, false, fmt.Errorf("sqlstore: ログイン状態を引けなかった: %w", err)
	}
	if !found {
		return domain.Session{}, false, nil
	}
	return row.restore(), true, nil
}
```

有効期限の列があるのに、`WHERE expires_at_ms > now()` とは書いていません。「期限切れのセッションは無効」は規則であり、ドメインの `Session.ValidAt` と、それを呼ぶユースケースの仕事だからです。

SQL に書いたほうが効率的に見えるかもしれません。しかし、そうすると次のことが起きます。

- 規則が2か所(ドメインと SQL)に分かれ、片方だけ直す事故が起きる。
- 判定に使う時計が、アプリの時計と DB の時計に分かれる。テストで時刻を進められなくなる。
- 「見つからない」と「期限切れ」の区別が失われる。

一方、`DeleteExpired(ctx, at)` は SQL で期限を比べています。大量の行を読み出さずに消すためで、**どの時刻を基準にするか**(`at`)はユースケースが渡しています。性能のために SQL へ寄せる部分があっても、判断の主導権は内側に残す、というバランスです。

## 出力ポートと実装の対応を1対1にする

`sqlstore` は6つの出力ポートを実装しますが、1つの大きな型ではなく、6つの小さな型に分かれています。

[`server/internal/adapter/sqlstore/accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go#L16-L24)(L16〜L24)

```go
// Users は、outport.UserDirectory の実装。
type Users struct {
	db *sqldb.DB
}

var _ outport.UserDirectory = Users{}

// Users は、利用者の保管を返す。
func (s *Store) Users() Users { return Users{db: s.db} }
```

これは失敗から学んだ形です。最初は `Store` という1つの型で、当時の5つすべてを実装する設計でした。ところが `UserDirectory.Find`、`ApplicationStore.Find`、`SessionStore.Find` は名前が同じで引数と戻り値が違います。Go では1つの型に同名のメソッドを2つ定義できないので、書けませんでした([O-11](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

このとき「出力ポートのメソッド名を `FindApplication` に変える」という解決もありえました。採らなかったのは、**外側の事情で内側の契約を変える**ことになるからです。境界を動かさず、アダプターの側で解決しました。

`Store` は「開いた DB」を表し、`store.Users()` や `store.Sessions()` で各実装を取り出します。後から加わった6つ目(会話の一覧を引く `ConversationDirectory`)も、同じ形で `Conversations` という型を1つ足しただけです。

## ドメインの型を、分解して組み立て直す

[`server/internal/adapter/sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go#L226-L250)(L226〜L250)

```go
// messageRow は、保管した1件のメッセージの、列の値。
type messageRow struct {
	userLow, userHigh string
	position          int64
	senderID          string
	sendID            string
	body              string
	sentAtMs          int64
}

// restore は、保管した値から、メッセージを組み立て直す。本文と、送信の識別子の検証を、やり直さない。
func (r messageRow) restore() (domain.Message, error) {
	pair, err := domain.NewPair(domain.UserID(r.userLow), domain.UserID(r.userHigh))
	if err != nil {
		return domain.Message{}, fmt.Errorf("sqlstore: 保管した会話の2人を、再現できなかった: %w", err)
	}
	return domain.Message{
		Pair:     pair,
		Sender:   domain.UserID(r.senderID),
		Body:     domain.RestoreBody(r.body),
		SendID:   domain.RestoreSendID(r.sendID),
		Position: r.position,
		SentAt:   time.UnixMilli(r.sentAtMs).UTC(),
	}, nil
}
```

`messageRow` は DB の列に対応する、このパッケージの中だけの型です。`sentAtMs int64` のような「DB ではどう持つか」という詳細が、ここで止まります。ドメインの `Message` に `db:"sent_at_ms"` のようなタグは付いていません。

検証をやり直さず `RestoreBody` で再現している点は、[ドメイン](03-domain.md#手法3-検証と再現を分ける) の章で見た通りです。

## 差し替えを、条件分岐ではなくインターフェイスで

`sqlstore` は PostgreSQL と SQLite の両方を扱います。ほとんどの SQL は共通で、違うのは2か所だけです。その2か所を、パッケージの中の**非公開**インターフェイスに閉じ込めています。

[`server/internal/adapter/sqlstore/dialect.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/dialect.go#L10-L22)(L10〜L22)

```go
// dialect は、保管先によって、文を変える必要がある操作(ADR-0016)。
//
// 保管先ごとに、実装を、1つ置く(postgresDialect、sqliteDialect)。どの実装を使うかは、保管先を開く操作
// (OpenPostgres、OpenSQLite)が決める。保管先の種類を見て、条件文で、文を選ぶことは、しない。
// 実装は、自分の保管先の文を、定数として、口に渡す。文を、値として持たない。
// 両方の保管先が受け付ける文で足りる操作は、ここに置かず、出力ポートを実装する型に、1度だけ書く(レビューで確かめる)。
type dialect interface {
	// createTables は、表がなければ作る。
	createTables(ctx context.Context, db *sqldb.DB) error
	// conversationForSave は、メッセージの保管のために、2人の会話の行(id)を引く。
	// 戻った後、トランザクションの終わりまで、同じ会話への、ほかの保管が、次の位置を決めないことを、保証する。
	conversationForSave(ctx context.Context, tx *sqldb.Tx, low, high string) sqldb.Row
}
```

[`server/internal/adapter/sqlstore/dialect.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/dialect.go#L38-L58)(L38〜L58)

```go
// PostgreSQL は、書き込みを、並行して行うため、会話の行を、ロックして引く。
// 同じ会話への保管は、ロックを得る時点で、先のトランザクションの終わりを待つ。
func (postgresDialect) conversationForSave(ctx context.Context, tx *sqldb.Tx, low, high string) sqldb.Row {
	return tx.QueryRow(ctx, `SELECT id FROM conversations WHERE user_low = $1 AND user_high = $2 FOR UPDATE`, low, high)
}

// sqliteDialect は、SQLite の実装。
type sqliteDialect struct{}

var _ dialect = sqliteDialect{}

func (sqliteDialect) createTables(ctx context.Context, db *sqldb.DB) error {
	_, err := db.Exec(ctx, schemaSQLite)
	return err
}

// SQLite は、トランザクションを、書き込みとして始めるため(sqldb)、書き込みが、1つずつ順に行われる。
// 行のロックは、要らず、文法にもない。
func (sqliteDialect) conversationForSave(ctx context.Context, tx *sqldb.Tx, low, high string) sqldb.Row {
	return tx.QueryRow(ctx, `SELECT id FROM conversations WHERE user_low = $1 AND user_high = $2`, low, high)
}
```

`if s.isPostgres { … } else { … }` という分岐はどこにもありません。分岐で書くと、違いが増えるたびに操作の中が枝分かれします。インターフェイスなら、片方の実装を書き忘れるとコンパイルが通りません。

この `dialect` は、**層の境界のインターフェイスではない**ことにも気を付けてください。依存性逆転のためのものではなく、アダプターの中だけで使うポリモーフィズムの道具です。外からは見えません。インターフェイスがあるからといって、そこが境界とは限らないのです。

> **経緯:** もともとは DB ごとに1つずつ、合計2つのアダプターがありました。1つのスライスを作り終えた時点で、約560行がほぼ丸ごと重複していると分かり、統合しました。変更はアダプターと組み立ての中に閉じ、ユースケースは無傷でした([ADR-0016](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0016-store-adapter-composition.md)、[O-12](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md))。

## 外側の詳細を、外側で決める

案内を書き出すアダプターは、登録リンクの形を自分で組み立てます。

[`server/internal/adapter/fileguidance/fileguidance.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/fileguidance/fileguidance.go#L45-L58)(L45〜L58)

```go
// SendRegistration は、登録を続けるための案内を書き出す。
//
// 行き先は、<アプリの場所>/#register=<資格> とする。資格を、場所の断片(「#」より後)に置くため、
// ブラウザは、サーバーへの要求に、資格を含めない。
func (s *Sender) SendRegistration(_ context.Context, to domain.Contact, language domain.Language, credential domain.Credential, expiresAt time.Time) error {
	expiry, err := formatExpiry(language, expiresAt)
	if err != nil {
		return fmt.Errorf("fileguidance: 案内を、組み立てられなかった(language=%s): %w", language, err)
	}
	return s.send(to, language, kindRegistration, registrationValues{
		Link:      s.publicURL + "/#register=" + credential.Reveal(),
		ExpiresAt: expiry,
	})
}
```

`/#register=` という URL の形は「画面のどこを開くか」という外側の事情なので、ユースケースは知りません。ユースケースが渡すのは資格と有効期限だけです。日時の表記や件名の言い回しも、ここで決まります。

パッケージの中では、さらに2つの仕事が分かれています。

- [`compose.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/fileguidance/compose.go): 言語と種類から、件名と本文を組み立てる。
- `write`: 宛先・件名・本文を受け取り、ファイルに書く。**言語も案内の種類も知らない。**

将来、実際にメールを送る手段を加えるとき、組み立てた文面を活かせるようにする分け方です。ただし、そのためのインターフェイスはまだ作っていません。必要になるまで作らない(YAGNI)、という線引きがここにも現れています。

## 状態を持つアダプター

`memratelimit` と `memdelivery` は、メモリに状態を持ちます。サーバーが1台なら問題ありませんが、2台に増やすと、それぞれが別々の状態を持ってしまいます。

これらが出力ポートの後ろにあることで、将来は Redis などを使うアダプターに**差し替えるだけ**で済む見込みが立ちます。そのためにユースケースが「1台である」ことを前提にしないよう、境界の形にも配慮があります。

- `RateLimiter` の全メソッドが `error` を返せる。メモリ上の実装は失敗しないが、ネットワーク越しの実装は失敗しうる。
- `DeliveryRegistry.Deliver` は、宛先を**利用者の ID**で受け取る。「どの接続か」を問わないので、接続が別のサーバーにあっても形を変えずに済む。

ここで「では今のうちに Redis 版も作ろう」とは**ならない**ところが要点です。妨げない形にしておくことと、先回りして作ることは違います。

### ロックを持ったまま、外へ出ない

`memdelivery` には、並行処理の定石が現れています。

[`server/internal/adapter/memdelivery/memdelivery.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memdelivery/memdelivery.go#L104-L131)(L104〜L131)

```go
// Deliver は、宛先の利用者に結び付いた、すべての口へ、メッセージを渡す。
func (r *Registry) Deliver(recipients []domain.UserID, msg domain.Message) {
	for _, sink := range r.sinksOf(recipients) {
		sink.Deliver(msg)
	}
}

// DeliverPresence は、宛先の利用者に結び付いた、すべての口へ、プレゼンスの変化を渡す。
func (r *Registry) DeliverPresence(recipients []domain.UserID, p domain.UserPresence) {
	for _, sink := range r.sinksOf(recipients) {
		sink.DeliverPresence(p)
	}
}

// sinksOf は、利用者に結び付いた、すべての口を返す。
//
// 口は、ロックを放した後に呼ぶ。口の中から、解除が呼ばれても、止まらないようにするためである。
func (r *Registry) sinksOf(users []domain.UserID) []outport.MessageSink {
	r.mu.RLock()
	defer r.mu.RUnlock()
	var sinks []outport.MessageSink
	for _, user := range users {
		for id := range r.byUser[user] {
			sinks = append(sinks, r.entries[id].sink)
		}
	}
	return sinks
}
```

ロックの中では対象を**集めるだけ**にして、口を呼ぶのはロックを放してからです。口の実装は別の層のコードなので、その中で登録の解除(同じロックを取る)が呼ばれるかもしれません。ロックを持ったまま呼ぶと、そこで止まります。**境界の向こう側で何が起きるか分からない以上、ロックを持って越えない**、という規律です。

### 状態は持つが、決めるのは内側

`memdelivery` は、配信の宛先のほかに、利用者ごとの「オンラインかどうか」の状態も持っています。ここで、「原則: 判定しない」が試されました。

オンラインかどうかは、規則の塊です。接続が1つでもあればオンライン。最後の接続を失っても30秒は猶予を置く。ログアウトなら猶予を置かない。ログイン状態の有効期限が来た接続は数えない。これらは業務の規則なので、アダプターに書きたくありません。ところが、「接続を1つ減らす」ことと「ほかに接続が残っているかを見て状態を決める」ことは、同時に起きた出来事で数え誤らないよう、1つのロックの中で行う必要があります。そのロックは、状態を持つアダプターの中にあります。

**規則は内側に置きたい。排他は外側にある。** この衝突への答えが、関数を渡す形でした。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/outport/outport.go#L179-L184)(L179〜L184)

```go
// PresenceStep は、利用者の状態の変わり方。ユースケースが、ドメインの変わり方に、時刻と、出来事の値を入れて作る(ADR-0024)。
// 次の状態と、変化があったか(番号が進んだか)を返す。
//
// 配信のアダプターが、排他の中で呼ぶ。このため、出力ポートを呼ばず、待つ処理を行わない。
// また、同じ状態には、同じ結果を返す。この約束は、機械的に検査されない。
type PresenceStep func(current domain.Presence) (next domain.Presence, changed bool)
```

ユースケースは、ドメインの `Presence` が持つ変わり方(`Joined`、`Left`、`SessionEnded`、`Elapsed`)に時刻を入れて、関数にして渡します。アダプターの仕事は、これだけです。

[`server/internal/adapter/memdelivery/memdelivery.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/memdelivery/memdelivery.go#L79-L84)(L79〜L84)

```go
// apply は、利用者の状態に、step を当てて、置き換える。ロックを持って呼ぶ。
func (r *Registry) apply(user domain.UserID, step outport.PresenceStep) (domain.Presence, bool) {
	next, changed := step(r.presences[user])
	r.presences[user] = next
	return next, changed
}
```

今の状態を渡し、返ってきた状態に置き換える。`memdelivery` は `domain.Presence` を値として持っていますが、中を見ません(項目は公開されておらず、`Online()` のようなメソッドも呼んでいません)。時刻も取得せず、タイマーも持ちません。30秒という猶予の長さは、ドメインの定数です。

直前の「ロックを持って越えない」と見比べてください。こちらは、ロックを持ったまま、内側から渡された関数を呼んでいます。規律を破っているように見えますが、だからこそ `PresenceStep` のコメントに約束が書かれています。出力ポートを呼ばない。待たない。同じ状態には同じ結果を返す。破ると、状態を変える操作がすべて止まりかねません。この約束はコンパイラも検査の道具も確かめないので、[レビューで確かめる事項](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/architecture.md#レビューで確かめる事項)に挙がっています。

得たものと、払ったものを並べます。

| | 内容 |
|---|---|
| 得たもの | 猶予や有効期限の境界を、通信もロックもなしに、ドメインとユースケースのテストで確かめられる。アダプターに増えた処理は、関数の実行と、状態の置き換えだけ |
| 払ったもの | 境界を越える形が1種類増えた(関数を受け取る操作は、出力ポートでこれだけ)。機械が確かめない約束が1つ増えた。`DeliveryRegistry` の操作は3つから7つになった |

最初の案は、レート制限と同じく「アダプターが、渡された時刻と比べて決める」形でした。レビューで、それは判定をアダプターに置くことにならないか、という問いが立ち、3つの形を比べて今の形になっています([ADR-0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md)「検討した代替案」、[観察記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md) の O-22〜O-24)。観察記録は、設計の2つの出来事(O-22、O-23)を、構造の「妨げ」に分類しています。原則を守るのに、新しい形と、設計の直しが要ったからです。

## 薄いアダプターにも意味がある

`slogevents` は、出来事をログに書くだけの68行です。ユースケースが直接 `slog` を呼べば済むように見えます。

間に出力ポートを置いた効果は2つあります。

1. **記録してはいけないものを、型で締め出す。** [`outport.Event`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/outport/outport.go#L154-L161) には、連絡先や秘密を入れる項目がない。
2. **記録されたことをテストできる。** ユースケースのテストは、偽の `EventRecorder` に届いた値を比べるだけで、ログの文字列を解析しなくてよい。

## まとめ

- アダプターは判定しない。時刻のような判断の材料も、内側から受け取る。
- 外側の事情(言語の制約、DB の違い、URL の形)は、外側で解決する。契約を曲げない。
- DB の行や表の形は、アダプターの中で止める。
- 状態を持つ詳細は、ポートの後ろに置く。ただし、差し替えの実装は要るまで作らない。
- 排他がアダプターにあっても、規則は内側に残せる。その代わりに、約束が増える。

部品が揃ったので、組み立てます。→ [8. 組み立て](08-composition-root.md)
