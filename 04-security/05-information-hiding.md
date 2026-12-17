# 情報を漏らさない

攻撃を防ぐだけでなく、**知られてはいけないことを、応答・ログ・設定から漏らさない**ための工夫です。

## 登録済みかどうかを、教えない

「このメールアドレスは登録済みです」という親切な表示は、誰がこのサービスを使っているかを調べる手段になります。

### 登録の申し込み

[`server/internal/usecase/registration.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/registration.go#L62-L84)(L62〜L84)

```go
// 3. 登録済みの場合は、申し込みを保管せず、登録済みであることを伝える案内を送る。
//    そうでない場合は、申し込みを保管してから、登録を続けるための案内を送る。
_, registered, err := uc.accounts.FindByContact(ctx, contact)
if err != nil {
	return fmt.Errorf("連絡先が、登録済みかを確かめられなかった: %w", err)
}
var sendErr error
if registered {
	sendErr = uc.guidance.SendAlreadyRegistered(ctx, contact, language)
} else {
	credential := newCredential()
	app := domain.Application{Contact: contact, Digest: credential.Digest(), ExpiresAt: at.Add(domain.ApplicationTTL)}
	if err := uc.applications.Replace(ctx, app); err != nil {
		return fmt.Errorf("申し込みを保管できなかった: %w", err)
	}
	sendErr = uc.guidance.SendRegistration(ctx, contact, language, credential, app.ExpiresAt)
}

// 4. 案内の送信の失敗は、記録して、結果には、表さない(RL-11)。保管した申し込みは、取り消さない。
if sendErr != nil {
	uc.events.Record(ctx, outport.Event{Kind: outport.EventGuidanceFailed, Source: in.Source, Err: sendErr})
}
return nil
```

登録済みでも未登録でも、画面には同じ「案内を送りました」が出ます。違いは**メールの中身**だけです。本人だけが、登録済みであることを知れます。

案内の送信に失敗したときも、応答は変えません。失敗だけを利用者に伝えると、そこから情報が漏れうるためです。運用者が気付けるように、記録は残します。

### ログイン

アカウントがない、パスワードが違う、登録が完了していない。どれも同じ応答です。文言や状態コードだけでなく、次のものも揃えています。

| 揃えるもの | 方法 |
|---|---|
| 応答の内容 | どれも 401 `login_failed` |
| 応答の時間 | アカウントがなくても、同じ重さの計算をする |
| レート制限の効き方 | アカウントがなくても、連絡先ごとに数える |

3つ目は見落とされがちです。「存在するアカウントだけがロックされる」なら、ロックされるかどうかで存在が分かってしまいます。

### 識別名は、例外とする

登録時に「この識別名は使われています」とは表示します。隠すと、利用者が登録を完了できないからです。代わりに、完了の回数を制限して、一覧を作るような探索を難しくしています。**隠せないものは、速度を落とす**という考え方です。

## 利用者の一覧を、提供しない

- 検索は、識別名の完全一致だけ。前方一致や部分一致はない。
- 利用者の ID は128ビットの乱数。連番だと、1、2、3…と試せる。
- 存在しない相手と、ID の形をしていない値は、同じ応答になる。

## エラーの応答に、内部を見せない

[`server/internal/adapter/httpapi/response.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/httpapi/response.go#L197-L199)(L197〜L199)

```go
	h.cfg.Logger.Error("処理に失敗した", "route", route, "source", source(r), "error", err.Error())
	writeError(w, http.StatusInternalServerError, codeInternal)
}
```

詳細はログへ、応答には `internal` だけ。SQL のエラー文、ファイルのパス、ライブラリの名前は、攻撃者にとって有用な手がかりになります。

サーバー側でも、エラー文に**入力の内容を含めない**という規律があります。`fmt.Errorf("本文が不正: %s", body)` と書けば、本文がログに流れるからです。

## 記録するもの、しないもの

| 記録する | 記録しない |
|---|---|
| 時刻、出来事の種類、送信元、利用者の ID、上限の名前 | 連絡先、パスワード、トークン、メッセージの本文 |

実際の記録はこうなります(テストの実行で得た出力)。

```text
time=2026-12-17T12:52:38.066+09:00 level=INFO msg=出来事を記録した event=login_failed source=198.51.100.1
time=2026-12-17T12:52:38.109+09:00 level=INFO msg=出来事を記録した event=login_succeeded source=198.51.100.4 user_id=30eb616e4f7179ee1bfdd9fb137f13b5
```

守り方は3段構えです。

1. **型で締め出す。** 出来事を表す `outport.Event` に、連絡先や秘密を入れる項目がない。
2. **規律。** エラー文に入力を含めない。パニックの値は型だけを記録する。
3. **テスト。** 通しのテストが、一連の操作の後でログ全体を調べ、秘密が含まれないことを確かめる。

型の側にも守りがあります。ただし「`String()` を付けない」という最初の工夫は、`%v` や `slog` で中身が出てしまい、不十分でした。どう見つかり、どう直されたかは [ドメイン](../01-clean-architecture/03-domain.md#落とし穴-string-を付けないだけでは防げない) の章で扱っています。型の守りには限界があるので、3のテストが本当の砦です。

## 秘密を URL に載せない

URL は、ブラウザの履歴、サーバーのアクセスログ、`Referer` ヘッダーなど、思わぬ場所に残ります。

- ログインのトークンは Cookie だけで運ぶ。
- 登録のトークンは案内のリンクに含まれるが、`/#register=…` と**フラグメント**(`#` の後ろ)に置く。ブラウザはフラグメントをサーバーに送らないので、アクセスログにも `Referer` にも残らない。ページの JavaScript が読み取り、POST の本体で送る。
- リンクのアプリの場所は起動時の設定から作り、要求の `Host` ヘッダーからは作らない。攻撃者が `Host` を偽って、被害者に偽サイトへのリンクを送らせる攻撃を防ぐため。

## 秘密を、リポジトリに入れない

PostgreSQL のパスワードは、次のように渡されます。

```mermaid
flowchart LR
  F["~/.config/…/pg-password<br/>(リポジトリの外)"] -->|"Compose の secrets"| S["/run/secrets/pg_password"]
  E[".env<br/>(場所だけを書く。Git の対象外)"] -.->|"場所を指す"| F
  S --> A["アプリ"]
  S --> P["PostgreSQL"]
```

- `.env` に書くのは**場所**だけ。`.gitignore` の設定を誤っても、パスワードは漏れない。
- 環境変数にも入れない。環境変数は、子プロセスや診断の出力に現れやすい。
- 場所の指定がなければ、理由を示して起動を失敗させる(`${CHAT_PG_PASSWORD_FILE:?…}`)。空のパスワードで動き出すことはない。
- [gitleaks](https://github.com/gitleaks/gitleaks) が、Git の**履歴も含めて**検査する。一度コミットした秘密は、次のコミットで消しても履歴に残るため。

## 個人データの棚卸し

[`docs/personal-data.md`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/personal-data.md) に、取得する個人データの項目、用途、保管先、消える時点が一覧になっています。項目を増やす変更では、同じ変更の中でこの表も直すという決まりです。雛形を使ってサービスを作る人が、プライバシーポリシーを書く材料になります。
