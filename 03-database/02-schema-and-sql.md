# スキーマと SQL

ファイル: [`sqlstore/schema.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/schema.go)、[`store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go)、[`accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go)、[`conversations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/conversations.go)

## 表の全体像

```mermaid
erDiagram
  users ||--o{ sessions : "ログインしている"
  conversations ||--o{ messages : "含む"
  users {
    text id PK
    text contact UK
    text handle UK
    text display_name
    text secret_hash
  }
  applications {
    text contact PK
    text credential_digest UK
    bigint expires_at_ms
  }
  sessions {
    text credential_digest PK
    text mark UK
    text user_id FK
    bigint expires_at_ms
  }
  conversations {
    bigint id PK
    text user_low
    text user_high
  }
  messages {
    bigint conversation_id PK, FK
    bigint position PK
    text sender_id
    text send_id
    text body
    bigint sent_at_ms
  }
```

`conversations` と `messages` には、利用者への外部キーを張っていません(図にも線がありません)。`sessions` だけが `users` を参照します。

## 制約が、業務の規則を守る

表の定義は、データの形だけでなく**規則の最後の砦**でもあります。

| 制約 | 守っている規則 |
|---|---|
| `users.contact UNIQUE` | 1つの連絡先で作れるアカウントは1つ |
| `users.handle UNIQUE` | 識別名は重複しない |
| `applications.contact PRIMARY KEY` | 同じ連絡先の有効な申し込みは1つ |
| `conversations UNIQUE (user_low, user_high)` | 同じ2人の会話は1つ |
| `messages PRIMARY KEY (conversation_id, position)` | 会話内の位置は重複しない |
| `messages UNIQUE (sender_id, send_id)` | 同じ送信は1つ |

「アプリで調べてから書く」だけでは、同時に来た要求を防げません。規則を DB の制約としても書いておけば、どんな順序で要求が来ても破れません。

前提が1つあります。制約が効くには、値が**正規化**されていなければなりません。`Alice` と `alice` が別の行になっては意味がない。正規化はドメインの仕事(`NewHandle` が小文字に揃え、`NewPair` が2人を並べ替える)で、一意性の保証は DB の仕事。2つの層が分担して、1つの規則を守っています。

## 設計の判断

### 主キーに、索引の役割を兼ねさせる

`messages` の主キーは `(conversation_id, position)` です。この順で索引ができるので、「ある会話の、新しいほうから50件」が、会話の長さによらず少ない読み取りで済みます。追加の索引は要りません。

### 並びのための写しを持たない

会話の一覧は、最後のメッセージが新しい順に並びます。素直に考えると、`conversations` に「最後のメッセージの日時」の列を足して、送信のたびに書き換えたくなります。このプロジェクトは、足していません。一覧のために、表も、列も、索引も、加えていません([ADR-0019](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0019-conversation-list.md))。

- 並びの元になる値は、既に `messages` にある。**写しを持たなければ、食い違う経路がない。** 写しを持つと、保管の操作のすべてが、写しを直す責任を負う。
- 列を足すと、移行の道具がない今は、既にあるデータを手で直すことになる。
- 「各会話の最後の1件」は、上の主キーの索引で引ける。ADR の計測では、メッセージの全体を `GROUP BY` で集計する形より速かった。

代わりに、DB が調べる量は、その利用者が参加する会話の数に応じて増えます。遅さが見えたら、列を足す案に切り替える、と ADR に書かれています。**正規化を崩すのは、困ってから**という順序です。

### 時刻は、整数のミリ秒で

`sent_at_ms` は、1970年からの経過ミリ秒(UTC)です。DB ごとに違う日時型の精度やタイムゾーンの扱いを避け、2つの DB で同じ値を保てます。表示用の変換は、閲覧する人のブラウザが行います。

### 「無効にした」を、行の有無で表す

ログアウトすると、`sessions` の行を**消します**。`revoked_at` のような列はありません。状態の種類が減り、「無効なのに有効と扱う」条件の書き忘れが起こりえません。履歴が必要なら別の話ですが、そうした要件はありません。

### 生のトークンを置かない

`credential_digest` には、トークンを SHA-256 で変換した値だけが入ります。DB が漏れても、そのままログインには使えません([セッションと資格](../04-security/02-sessions.md))。

## 読み応えのある SQL

### UPSERT: あれば置き換える

[`server/internal/adapter/sqlstore/accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go#L161-L170)(L161〜L170)

```go
// Replace は、申し込みを保管する。同じ連絡先の申し込みがあれば、資格と期限を書き換える。1つの文で行う。
func (a Applications) Replace(ctx context.Context, app domain.Application) error {
	if _, err := a.db.Exec(ctx, `
INSERT INTO applications (contact, credential_digest, expires_at_ms) VALUES ($1, $2, $3)
ON CONFLICT (contact) DO UPDATE SET credential_digest = excluded.credential_digest, expires_at_ms = excluded.expires_at_ms`,
		app.Contact.String(), app.Digest.String(), app.ExpiresAt.UnixMilli()); err != nil {
		return fmt.Errorf("sqlstore: 申し込みを保管できなかった: %w", err)
	}
	return nil
}
```

`ON CONFLICT … DO UPDATE` は、主キーがぶつかったら更新に切り替えます。`excluded` は「入れようとした行」を指します。1つの文なので、「調べてから、入れるか更新するか」を分けて行う場合の隙間がありません。古い申し込みのトークンはここで上書きされ、以前の案内のリンクは使えなくなります。

### RETURNING: 消したものを受け取る

[`server/internal/adapter/sqlstore/accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go#L254-L269)(L254〜L269)

```go
// Delete は、ログイン状態を消し、消したものを返す。消した行を返す、1つの文で行う。
func (s Sessions) Delete(ctx context.Context, digest domain.CredentialDigest) (domain.Session, bool, error) {
	var row sessionRow
	found, err := s.db.QueryRow(ctx, `
DELETE FROM sessions WHERE credential_digest = $1
RETURNING mark, expires_at_ms, user_id,
  (SELECT handle FROM users WHERE users.id = sessions.user_id),
  (SELECT display_name FROM users WHERE users.id = sessions.user_id)`, digest.String()).Scan(row.dest()...)
	if err != nil {
		return domain.Session{}, false, fmt.Errorf("sqlstore: ログイン状態を消せなかった: %w", err)
	}
	if !found {
		return domain.Session{}, false, nil
	}
	return row.restore(), true, nil
}
```

先に `SELECT` してから `DELETE` すると、間に別の要求が割り込めます。`RETURNING` なら、消した行の内容を1つの文で受け取れます。同時に2回呼ばれても、行を受け取るのは片方だけです。

### 最新の N 件を、古い順で

[`server/internal/adapter/sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go#L188-L224)(L188〜L224)

```go
// Latest は、会話の、最新のメッセージから遡って、limit 件までを、会話の順序(古いものが先)で返す。
// before を指定した場合は、位置が、before より小さいメッセージだけを、対象とする。
//
// 文は、起点の有無で、分けない。起点がない場合は、どの位置よりも大きい値を渡す。
func (s Messages) Latest(ctx context.Context, pair domain.Pair, before *int64, limit int) ([]domain.Message, error) {
	bound := int64(math.MaxInt64)
	if before != nil {
		bound = *before
	}
	msgs := []domain.Message{}
	err := s.db.Query(ctx, func(scan func(dest ...any) error) error {
		var row messageRow
		if err := scan(&row.userLow, &row.userHigh, &row.position, &row.senderID, &row.sendID, &row.body, &row.sentAtMs); err != nil {
			return err
		}
		msg, err := row.restore()
		if err != nil {
			return err
		}
		msgs = append(msgs, msg)
		return nil
	}, `
SELECT c.user_low, c.user_high, m.position, m.sender_id, m.send_id, m.body, m.sent_at_ms
FROM messages AS m
JOIN conversations AS c ON c.id = m.conversation_id
WHERE c.user_low = $1 AND c.user_high = $2 AND m.position < $3
ORDER BY m.position DESC
LIMIT $4`, string(pair.Low()), string(pair.High()), bound, limit)
	if err != nil {
		return nil, fmt.Errorf("sqlstore: 履歴を引けなかった: %w", err)
	}
	// 位置の大きい順に取得したものを、会話の順序に並べ直す。
	for i, j := 0, len(msgs)-1; i < j; i, j = i+1, j-1 {
		msgs[i], msgs[j] = msgs[j], msgs[i]
	}
	return msgs, nil
}
```

「最新50件」を取るには降順で並べる必要がありますが、画面には古い順で出したい。SQL で降順に50件取り、Go で逆順にしています。副問い合わせで並べ替える方法もありますが、50件なら差はありません。

より古い分を求めるときは、`before` に「既に持っている最も古い位置」を渡します。条件は `m.position < $3` の1つで、主キーの索引をそのまま使えます。起点がないときは、どの位置よりも大きい値(`math.MaxInt64`)を渡して、同じ条件を必ず満たすようにしています。「起点があるとき」と「ないとき」で文を分けたり、組み立てたりせずに済みます。

### 続きを、並びの値から取る

会話の一覧も、50件ずつ取得します。こちらは、並びが変わりうる点が違います。メッセージが届いた会話は、先頭へ移るからです。

[`server/internal/adapter/sqlstore/conversations.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/conversations.go#L26-L64)(L26〜L64)

```go
// List は、user が含まれる、成立している会話を、並びの順に、limit 件まで返す(ADR-0019)。
//
//   - 並びの値は、取得のたびに、保管しているメッセージから求める。写しを持たない。
//   - 会話ごとの最後のメッセージは、主キー(会話と、位置)の索引で、位置の最大の1件を引く。全体を、集計しない。
//   - 並びの値を、起点の組と、行の値の比較で比べる。日時と、相手のIDの、どちらも大きい方を先とする。
//     相手のIDの大小は、PostgreSQL では、照合順序に依る。今のIDの形(16進の小文字)では、バイトの順と一致する。
//   - 文は、起点の有無で、分けない。起点がない場合は、どの日時よりも大きい値を渡す。
func (s Conversations) List(ctx context.Context, user domain.UserID, after *domain.ConversationRank, limit int) ([]domain.Conversation, error) {
	afterMs, afterID := int64(math.MaxInt64), ""
	if after != nil {
		afterMs, afterID = after.LastSentAt.UnixMilli(), string(after.PartnerID)
	}
	convs := []domain.Conversation{}
	err := s.db.Query(ctx, func(scan func(dest ...any) error) error {
		var row userRow
		var position, sentAtMs int64
		if err := scan(&row.id, &row.handle, &row.displayName, &position, &sentAtMs); err != nil {
			return err
		}
		convs = append(convs, domain.Conversation{
			Partner:      row.restore(),
			LastPosition: position,
			LastSentAt:   time.UnixMilli(sentAtMs).UTC(),
		})
		return nil
	}, `
SELECT u.id, u.handle, u.display_name, l.position, l.sent_at_ms
FROM (
  SELECT CASE WHEN c.user_low = $1 THEN c.user_high ELSE c.user_low END AS partner_id,
         m.position, m.sent_at_ms
  FROM conversations AS c
  JOIN messages AS m ON m.conversation_id = c.id
   AND m.position = (SELECT MAX(x.position) FROM messages AS x WHERE x.conversation_id = c.id)
  WHERE c.user_low = $1 OR c.user_high = $1
) AS l
JOIN users AS u ON u.id = l.partner_id
WHERE (l.sent_at_ms, l.partner_id) < ($2, $3)
ORDER BY l.sent_at_ms DESC, l.partner_id DESC
LIMIT $4`, string(user), afterMs, afterID, limit)
```

内側の `SELECT` は、自分が含まれる会話ごとに、相手の ID(`CASE` で、自分でないほう)と、最後のメッセージ(位置が最大の1件)を求めます。外側が、それを並べて、続きを切り出します。

見どころは、続きの取り方です。

| 方法 | 文 | 取得の間に並びが変わると |
|---|---|---|
| 飛ばす件数を指定する | `LIMIT 50 OFFSET 50` | 件数がずれ、欠けと重複が生じる |
| **並びの値を起点にする**(採用) | `WHERE (並びの値) < (起点)` | 動くのは、届いた会話だけ。残りと起点との前後は変わらない |

1ページ目を取った後に、51件目だった会話へメッセージが届くと、その会話は先頭に移ります。`OFFSET 50` だと、50件目だった会話が51件目に押し出されて、もう1度返ってきます。並びの値を起点にすれば、「この値より後ろ」は、ほかの会話が動いても変わりません。先頭へ移った会話そのものは、続きには現れませんが、配信で届くので、クライアントが先頭に加えます。

そのためには、**並びが1つに決まる**必要があります。日時だけでは、同じミリ秒の会話が2つあると、順が定まらず、ページの境目で抜けたり重なったりします。そこで、相手の ID を2つ目の鍵にしています。`ORDER BY l.sent_at_ms DESC, l.partner_id DESC` と、`(l.sent_at_ms, l.partner_id) < ($2, $3)` は、同じ2つの列を、同じ順で比べています。組どうしを比べる、この書き方(行の値の比較)は、両方の DB で同じ文が通ることを、ADR が確かめています。

起点は、並びの中の位置を示すだけです。どの会話を返してよいかは、`WHERE c.user_low = $1 OR c.user_high = $1` が、操作している利用者だけで決めています。起点を細工しても、他人の会話は出てきません。

### 次の位置を決める

```sql
SELECT COALESCE(MAX(position), 0) + 1 FROM messages WHERE conversation_id = $1
```

`MAX` は行がないと `NULL` を返すので、`COALESCE` で0に直します。この文は、**単独では同時実行に耐えられません**。2つの要求が同じ最大値を読むからです。どう守っているかが次の資料の主題です。

## 2つの DB の方言差

| | PostgreSQL | SQLite |
|---|---|---|
| 整数の列 | `BIGINT`(64ビット) | `INTEGER`(64ビット) |
| 自動採番 | `GENERATED ALWAYS AS IDENTITY` | `INTEGER PRIMARY KEY` |
| 行ロック | `SELECT … FOR UPDATE` | 文法にない(不要) |
| プレースホルダー | `$1` | `$1` も `?` も受け付ける |

違いはこれだけに収まっています。`ON CONFLICT` も `RETURNING` も、両方で同じ文が動きます。違う2か所は [`dialect`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/dialect.go) に分けてあります。

「文法は通るが振る舞いが違う」ものには注意が必要です。文字列の並び順、部分一致の大文字小文字、`NULL` の並び位置などは、DB によって異なることがあります。

このうち、文字列の並び順は、会話の一覧(相手の ID での並べ替え)で初めて使いました。PostgreSQL では、文字列の大小が、データベースの照合順序に依ります。今の ID の形(16進の小文字)では、バイトの順と一致し、日時が同じ会話の並びを、両方の DB のテストで確かめています(CL-04)。ID の形を変えるときと、照合順序の違う環境に置くときは、確かめ直すことになっています([ADR-0019](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0019-conversation-list.md)「帰結」)。部分一致と、`NULL` を含む並べ替えは、まだ使っておらず、使う機能(検索など)を加えるときに確かめる、と記録されています。

## マイグレーション

まだありません。起動時に `CREATE TABLE IF NOT EXISTS` を実行するだけです。列を加えても、既存の表には反映されません。公開環境で動かす段階で道具を選ぶ、と先送りされています。

実サービスに発展させる場合、最初に必要になるものの1つです。
