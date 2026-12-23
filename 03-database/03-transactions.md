# トランザクションと同時実行

ファイル: [`sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go) の `Save`、[`accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go) の `Register`

「1人で試すと動くのに、同時に使うと壊れる」。この種の不具合は、テストで見つけにくく、本番で突然現れます。このプロジェクトが同時実行をどう扱っているかを、2つの操作で見ます。

## メッセージの保管: 3つの保証

`Save` は、1つのトランザクションで次の3つを保証します。

1. 同じ2人の会話は、1つしかできない。
2. 会話内の位置は、1から隙間なく続く。
3. 同じ送信(送信者と送信の識別子が同じ)は、1件しか保管されない。

[`server/internal/adapter/sqlstore/store.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store.go#L115-L186)(L115〜L186)

```go
// Save は、会話がなければ成立させ、メッセージを保管する。1つのトランザクションで行う。
//
// 位置は、出力ポートの約束の通り、会話ごとの、1から始まる連番とする。
// 同じ会話への保管は、会話の行を引く操作(dialect の conversationForSave)の約束により、順に行われる。アプリの側の排他には、依らない。
// 主キーの制約が、手順の誤りに対する保証になる。
// 途中で失敗した場合は、取り消す。会話だけが残ることは、ない(WS-27)。
func (s Messages) Save(ctx context.Context, draft domain.Draft) (domain.Message, bool, error) {
	low, high := string(draft.Pair.Low()), string(draft.Pair.High())
	var position int64
	var sentAt time.Time

	err := s.db.InTx(ctx, func(tx *sqldb.Tx) error {
		// 1. 会話を入れる。2人の組の制約に当たった場合は、何もしない(既にある会話に、メッセージを入れる。WS-06)。
		//    同じ2人の会話を、同時に入れようとした場合は、先のトランザクションの終わりを待つ。
		//    続けて、会話の行を引く(保管先ごとの実装)。
		if _, err := tx.Exec(ctx, `
INSERT INTO conversations (user_low, user_high) VALUES ($1, $2)
ON CONFLICT (user_low, user_high) DO NOTHING`, low, high); err != nil {
			return fmt.Errorf("sqlstore: 会話を保管できなかった: %w", err)
		}
		var conversationID int64
		if found, err := s.dialect.conversationForSave(ctx, tx, low, high).Scan(&conversationID); err != nil || !found {
			return fmt.Errorf("sqlstore: 会話を引けなかった: %w", errors.Join(err, errNotFound(found)))
		}

		// 2. 次の位置を決める。メッセージがない場合は、1とする。会話の行を引いた後の文であるため、先に終わった保管が、見える。
		if _, err := tx.QueryRow(ctx,
			`SELECT COALESCE(MAX(position), 0) + 1 FROM messages WHERE conversation_id = $1`, conversationID).Scan(&position); err != nil {
			return fmt.Errorf("sqlstore: 位置を決められなかった: %w", err)
		}

		// 3. 送信の日時を決める。トランザクションの中で取るのは、位置の順と、日時の順が、食い違わないようにするためである。
		sentAt = time.Now().UTC().Truncate(time.Millisecond)

		// 4. メッセージを入れる。送信者と、送信の識別子の組の制約に当たった場合は、何もしない。
		inserted, err := tx.Exec(ctx, `
INSERT INTO messages (conversation_id, position, sender_id, send_id, body, sent_at_ms)
VALUES ($1, $2, $3, $4, $5, $6)
ON CONFLICT (sender_id, send_id) DO NOTHING`,
			conversationID, position, string(draft.Sender), draft.SendID.String(), draft.Body.String(), sentAt.UnixMilli())
		if err != nil {
			return fmt.Errorf("sqlstore: メッセージを保管できなかった: %w", err)
		}
		// 5. 入らなかった場合は、同じ送信を、既に保管している。取り消す(手順1で入れた会話を、残さないため)。
		if inserted == 0 {
			return errSameSend
		}
		return nil
	})
	if errors.Is(err, errSameSend) {
		// 最初に保管したメッセージを返す。
		first, found, err := s.FindBySend(ctx, draft.Sender, draft.SendID)
		if err != nil {
			return domain.Message{}, false, err
		}
		if !found {
			return domain.Message{}, false, errors.New("sqlstore: 同じ送信の、最初に保管したメッセージが、見つからない")
		}
		return first, false, nil
	}
	if err != nil {
		return domain.Message{}, false, err
	}
	return domain.Message{
		Pair:     draft.Pair,
		Sender:   draft.Sender,
		Body:     draft.Body,
		SendID:   draft.SendID,
		Position: position,
		SentAt:   sentAt,
	}, true, nil
}
```

### 保証1: 会話は1つ

アリスとボブが同時に最初のメッセージを送った場合です。どちらも `INSERT INTO conversations … ON CONFLICT DO NOTHING` を実行します。一意制約により、後から来たほうは先のトランザクションが終わるのを待ち、行がすでにあれば何もしません。両者とも同じ会話の行にたどり着きます。

### 保証2: 連番

「最大値を読んで1を足す」のは、典型的な競合の源です。

```mermaid
sequenceDiagram
  participant A as アリスの送信
  participant DB as messages
  participant B as ボブの送信
  A->>DB: MAX(position) は 5
  B->>DB: MAX(position) は 5
  A->>DB: position 6 で INSERT
  B->>DB: position 6 で INSERT(衝突)
```

ここでは、番号を読む**前に**会話の行をロックします。PostgreSQL では `SELECT … FOR UPDATE` です。

```mermaid
sequenceDiagram
  participant A as アリスの送信
  participant C as 会話の行
  participant B as ボブの送信
  A->>C: FOR UPDATE(ロックを得る)
  B->>C: FOR UPDATE(待つ)
  A->>A: MAX は 5 → 6 で INSERT → COMMIT
  C-->>B: ロックを得る
  B->>B: MAX は 6 → 7 で INSERT → COMMIT
```

同じ会話の保管だけが直列になり、別の会話同士は並行して進みます。

この連番は、順序を決めるだけでなく、取得の起点にもなっています。履歴を遡るときは「この位置より前」を求め([スキーマと SQL](02-schema-and-sql.md#最新の-n-件を古い順で))、クライアントは、切断から復帰したときに、取得した分と示している分を、位置で突き合わせます。位置が保管した順に増え、使い直されないことが、その前提です。

細部にもう1つ工夫があります。PostgreSQL の既定の分離レベル(Read Committed)では、**文ごとに**その時点で確定済みのデータが見えます。ロックを得た**後の**文で `MAX` を読むので、先に確定した相手の行が必ず見えます。1つの文にまとめてしまうと、この保証は崩れかねません。

### SQLite では、なぜロックが要らないのか

SQLite は、書き込みのトランザクションを同時に1つしか許しません。だから行ロックの文法自体がありません。

ただし罠があります。普通に `BEGIN` すると、最初は読み取りとして始まり、書き込む時点で切り替わります。2つのトランザクションが両方とも読み取りで始まってから書こうとすると、待っても解決しない衝突が起こり、待ち時間の設定に関係なく失敗することがあります。`_txlock=immediate` で最初から書き込みとして始めるのは、これを避けるためです。

### 保証3: 冪等性

ネットワークが不安定だと、サーバーは保管に成功したのに応答が届かない、ということが起きます。利用者は送り直します。同じメッセージが2つになってはいけません。

この問題の定石が**冪等キー**です。クライアントが送信のたびに一意な識別子(UUID)を作り、送り直しでは**同じ**識別子を使います。サーバーは `UNIQUE (sender_id, send_id)` で重複を防ぎます。

制約に当たったときの処理を見てください。`inserted == 0` なら、`errSameSend` を返してトランザクション全体を**取り消し**、最初に保管したメッセージを読み直して返します。取り消すのは、この呼び出しが手順1で作ったかもしれない空の会話を残さないためです。

## 登録の完了: 競争に、必ず1人だけ勝たせる

`Register` は、申し込みを消して利用者を作ります。

[`server/internal/adapter/sqlstore/accounts.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/accounts.go#L110-L147)(L110〜L147)

```go
func (s Accounts) Register(ctx context.Context, application domain.CredentialDigest, account domain.Account) error {
	err := s.db.InTx(ctx, func(tx *sqldb.Tx) error {
		// 1. 申し込みを消す(使用済み)。消えた行がなければ、申し込みは、ない。
		deleted, err := tx.Exec(ctx, `DELETE FROM applications WHERE credential_digest = $1`, application.String())
		if err != nil {
			return fmt.Errorf("sqlstore: 申し込みを消せなかった: %w", err)
		}
		if deleted == 0 {
			return outport.ErrApplicationNotFound
		}
		// 2. 利用者を入れる。連絡先、または、識別名の制約に当たった場合は、何もしない。
		inserted, err := tx.Exec(ctx, `
INSERT INTO users (id, contact, handle, display_name, secret_hash) VALUES ($1, $2, $3, $4, $5)
ON CONFLICT DO NOTHING`,
			string(account.User.ID), account.Contact.String(), account.User.Handle.String(),
			account.User.DisplayName.String(), account.SecretHash.String())
		if err != nil {
			return fmt.Errorf("sqlstore: 利用者を保管できなかった: %w", err)
		}
		// 3. 入らなかった場合は、取り消す(申し込みを、残す)。
		if inserted == 0 {
			return errUserNotInserted
		}
		return nil
	})
	if errors.Is(err, errUserNotInserted) {
		// 当たった制約を、見分ける。連絡先が登録済みであれば、申し込みは、使えない。そうでなければ、識別名が、使われている。
		_, registered, err := s.FindByContact(ctx, account.Contact)
		if err != nil {
			return err
		}
		if registered {
			return outport.ErrApplicationNotFound
		}
		return outport.ErrHandleTaken
	}
	return err
}
```

**同じリンクで同時に2回完了しようとした場合。** 最初の `DELETE` が勝負どころです。片方が行を消すと、もう片方はその確定を待ち、結果として0行を消します。0行なら「申し込みがない」として終わります。**トークンを1回しか使えないようにする**処理を、`DELETE` の結果の行数だけで実現しています。

**同じ識別名で同時に完了しようとした場合。** `INSERT … ON CONFLICT DO NOTHING` が0行なら、トランザクションを取り消します。取り消すと申し込みの `DELETE` も元に戻るので、利用者は同じリンクのまま別の識別名を試せます。

### エラーの中身を見ない

重複の検出には、ドライバのエラーコード(PostgreSQL なら `23505`)を調べる方法もあります。ここでは「入った行の数」で判断しています。DB ごとに違うエラーの形に依存せず、PostgreSQL で問題になる「エラーが起きたトランザクションは、以後の文を受け付けない」という制約も避けられます。

## 確定した書き込みを、失わない

制約とロックが守るのは、**同時**に来た要求です。もう1つ、**直後に止まった**場合があります。「送信できました」と示したメッセージは、その直後にサーバーや DB のプロセスが異常終了しても、残っていなければなりません(RC-13)。

アプリの側の決まりは1つです。完了の応答は、`InTx` のコミットが成功を返した**後**に返す。`Save` が `nil` を返すのは、コミットの後だけなので、ユースケースは意識せずに守れています。

DB の側は、**何もしない**ことが決定です([ADR-0023](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0023-store-durability.md))。PostgreSQL の、書き込みを保つことに関わる3つの設定(`fsync`、`synchronous_commit`、`full_page_writes`)を既定のまま使い、`compose.yaml` にも、接続の設定にも、文にも、指定を書いていません。これらを緩める指定を足さないこと、ログを書かない表(unlogged)を使わないことが、レビューで確かめる事項になっています。「書いていないこと」が設計である例です。

機器の電源が断たれた場合まで保たれるかは、ローカルの開発環境では確かめられないため、設置環境を扱うスライスに送られています。

## アプリ側のロックに頼らない

これらはすべて、DB の制約とロックで守られています。Go の `sync.Mutex` を使えば簡単に見えますが、効くのは1つのプロセスの中だけです。サーバーを2台にした瞬間に破れます。

## 同時実行をテストする

[`server/internal/adapter/sqlstore/store_test.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/adapter/sqlstore/store_test.go#L359-L395)(L359〜L395)

```go
// WS-06: 2人が、同時に、最初のメッセージを保管しても、会話は1つであり、両方のメッセージが、その会話に入る。
func TestConcurrentFirstMessages(t *testing.T) {
	onEachStore(t, func(t *testing.T, tg target) {
		for round := 0; round < 20; round++ {
			s, _ := tg.openDurable(t)
			start := make(chan struct{})
			var wg sync.WaitGroup
			errs := make(chan error, 2)
			for i, d := range []domain.Draft{draft(t, "alice", "bob", 1, "アリスの最初"), draft(t, "bob", "alice", 2, "ボブの最初")} {
				wg.Add(1)
				go func() {
					defer wg.Done()
					<-start
					if _, created, err := s.Messages().Save(ctx, d); err != nil || !created {
						errs <- fmt.Errorf("保管 %d: created=%v err=%w", i, created, err)
					}
				}()
			}
			close(start)
			wg.Wait()
			close(errs)
			for err := range errs {
				t.Fatal(err)
			}
			if n := count(t, s, "conversations"); n != 1 {
				t.Fatalf("会話の数が違う: %d", n)
			}
			msgs, err := s.Messages().Latest(ctx, pair(t, "alice", "bob"), nil, 50)
			if err != nil {
				t.Fatal(err)
			}
			if len(msgs) != 2 || msgs[0].Position != 1 || msgs[1].Position != 2 {
				t.Fatalf("両方のメッセージが、1つの会話に入っていない: %+v", msgs)
			}
		}
	})
}
```

書き方の定石が2つ含まれています。

- **`start` チャネルで一斉に走らせる。** ゴルーチンの起動にはばらつきがあるので、全員を待機させてから `close(start)` で同時に放つ。
- **繰り返す。** 競合は毎回起きるとは限らないので、20回試す。

`TestConcurrentSavesGetDistinctPositions` では、8つのゴルーチンが25件ずつ書き込み、200件の位置が1から200まで隙間なく並ぶことを確かめています。

これらは SQLite では**ファイル**を使います。メモリ上の SQLite は接続を1本に絞っているので、そもそも同時に書き込めず、テストにならないからです。**テスト環境の制約が、確かめたいことを隠していないか**は、いつも疑う価値があります。

## トランザクションの境界は、誰が決めるか

ユースケースには `Begin` も `Commit` も出てきません。「申し込みを消して利用者を作る」を、出力ポートの**1つの操作**として定義したからです。

| 方式 | 利点 | 欠点 |
|---|---|---|
| 1操作 = 1トランザクション(このプロジェクト) | ユースケースがトランザクションを意識しない | 複数の集まりをまたぐ更新のたびに、専用の操作が要る |
| Unit of Work(ユースケースが範囲を指定) | 組み合わせが自由 | トランザクションという技術の概念が、内側に現れる |

どちらの方式でも、難しいのは、**排他の中で行う判定が大きくなったとき**です。`Register` や `Save` の判定は「入った行の数を見る」程度なので、アダプターに置いても、業務の規則が外へ出た、とは感じません。判定そのものが規則のかたまりになると、そうはいきません。このプロジェクトは、DB ではなくメモリの上の状態(オンラインかどうか)で、初めてこの問いに当たり、「ユースケースが関数を渡し、アダプターが排他の中で実行する」という3つ目の形を採りました([並行処理](../02-go-server/04-concurrency.md#ロックの中で渡された関数を実行する))。同じ問いは、トランザクションの中で判定が要る操作を加えるときにも起こりうる、と観察記録(O-22)は書いています。

ログインでは、前のセッションの削除と新しいセッションの作成が別々のトランザクションです。間で失敗しても「ログアウト状態になるだけ」で安全なので、まとめる必要がないと判断されています。**すべてを1つのトランザクションにするのではなく、途中で失敗したときに安全な側へ倒れるかを考える**、という視点も参考になります。
