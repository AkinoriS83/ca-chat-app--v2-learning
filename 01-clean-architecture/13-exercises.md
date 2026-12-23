# 13. 演習

読むだけでは身に付きません。難しさの順に3種類の演習を用意しました。

| 種類 | 内容 | 目安の時間 |
|---|---|---|
| A | コードから答えを探す | 1問 5〜10分 |
| B | わざと壊して、何が止めるかを見る | 1問 10〜15分 |
| C | 全層を貫く機能を1つ加える | 2〜3時間 |

時間は、初めて取り組む人を想定したおおよその見当です。

## 準備

元のコードを汚さないよう、写しかブランチで行ってください。

```sh
git clone https://github.com/AkinoriS83/ca-chat-app-v2.git ca-exercise
cd ca-exercise
git switch -c exercise v0.1.1
cp .env.sample .env
sh scripts/new-pg-password.sh "$HOME/.config/ca-chat-app-v2/pg-password"   # 既に作ってあれば、不要(失敗するだけで、上書きはしない)
```

検査とテストは、Docker があれば次の2つで動きます。

```sh
make server-lint     # 書式、静的検査、構造の検査
make server-test     # 自動テスト(PostgreSQL のコンテナを一時的に起動する)
```

Go 1.27 が手元にあるなら、DB の要らないテストはもっと手軽に動かせます。

```sh
cd server
go test ./internal/domain/... ./internal/usecase/... ./internal/adapter/httpapi ./cmd/server
```

---

## A. 探す

コードを開いて、根拠となるファイルと行を答えてください。

**A-1.** 「表示名は30文字まで」という規則は、どの層のどこにありますか。クライアントにも同じ規則はありますか。

**A-2.** 履歴が50件までしか返らないのは、どこで決まっていますか。なぜ SQL の中に `LIMIT 50` と書いていないのでしょうか。

**A-3.** ログインの失敗で、「パスワードが違う」と「アカウントがない」を利用者は区別できません。それを実現している箇所を、少なくとも3つ挙げてください。

**A-4.** `usecase` パッケージの中で、HTTP の状態コードを検索してください。いくつ見つかりますか。

**A-5.** 将来メールで案内を送るようになったとき、変更が必要な層と、不要な層を挙げてください。

**A-6.** 「接続がすべてなくなってから30秒で、オフラインにする」の30秒は、どこに書かれていますか。利用者の状態を保持している `memdelivery` パッケージ(テストを除く)で、時刻を取得したり比べたりしている箇所を探してください。いくつ見つかりますか。

<details>
<summary>答え</summary>

**A-1.** ドメインの `domain/input.go`(`MaxDisplayNameLength` と `NewDisplayName`)です。クライアントには、規則を説明する**文言**(`ui/texts/ja.ts` の `fieldError.displayName`)だけがあり、判定はありません。サーバーの拒否を表示しています。クライアントが持つ検証の写しは、本文の長さの上限だけです。

**A-2.** ユースケースの `read_history.go` の定数 `historyLimit` です。「一度に何件見せるか」は操作の規則であり、保管アダプターは `Latest(ctx, pair, before, limit)` の引数として受け取るだけです。SQL に書くと、件数を変えるために外側の詳細を直すことになります。なお、ユースケースが渡しているのは `historyLimit+1` です。1件多く求めて、より古いメッセージが残っているかを判定しています。

**A-3.** 例: ユースケースがどちらにも `ReasonLoginFailed` を返す。アカウントがない場合も `slot.Spend` で同じ量の計算をして、応答時間の差を縮める。連絡先ごとの失敗の数を、アカウントの有無にかかわらず数える。ハンドラーが同じ 401 と `login_failed` を返す。クライアントの文言も1種類。

**A-4.** 0個です。`rejection` 関数(`httpapi/response.go`)だけが、理由と状態コードの対応を知っています。

**A-5.** 必要なのは、出力側アダプター(新設か、`fileguidance` の拡張)と、組み立て。不要なのは、ドメイン、ユースケース、入力ポート、ハンドラー。出力ポートの `GuidanceSender` は「案内を送る」としか言っていないので、そのままで済む見込みです。

**A-6.** 30秒は、ドメインの `domain/presence.go` の定数 `PresenceGrace` です。`memdelivery/memdelivery.go` には、時刻を扱う箇所が1つもありません(`time` パッケージを `import` していません)。状態をどう変えるかは、ユースケースが関数(`outport.PresenceStep`)にして渡し、アダプターは、ロックの中でそれを実行して、返った状態に置き換えるだけです。状態を持つのは外側、規則を持つのは内側、という分担を確かめられます。

</details>

---

## B. 壊す

変更する前に「**何が、どの段階で止めるか**」を予想してください。コンパイラ、構造の検査、静的検査、テスト、あるいは何も止めないか。確かめたら `git restore .` と `git clean -fd server` で戻します。

**B-1.** `internal/adapter/httpapi` に、出力ポート `UserDirectory` を受け取って利用者を返す関数を書く。

**B-2.** `internal/usecase` のどこかで `net/http` を `import` し、`http.StatusOK` を使う。

**B-3.** `Pair` の `if a > b` を `if false` に変える。

**B-4.** `sqlstore/accounts.go` の `FindByHandle` を、`"… WHERE handle = '" + handle.String() + "'"` という連結に書き換える。

**B-5.** `send_message.go` の `if created {` を外し、常に配信する(使わなくなる `created` は、`_` で受ける)。

**B-6.** `memratelimit.Limiter` から `Purge` メソッドを消す。

**B-7.** `httpapi` に `type Pinger interface { Ping() error }` を定義し、`Config` に `Pinger` 型のフィールドを加える。`memratelimit` に `Ping` を持つ型を作り、`main.go` で直接そのフィールドに入れる。

**B-8.** `session.go` の `slot.Spend(in.Secret)` を消す。

**B-9.** `domain/presence.go` の `Elapsed` で、`at.Before(next.graceUntil)` を `!at.After(next.graceUntil)` に変える(猶予の終わりちょうどを、まだ猶予の内とする)。ドメインだけでなく、`cmd/server` の通しのテストが落ちるかどうかも予想してください。

<details>
<summary>結果</summary>

| | 止めたもの | 補足 |
|---|---|---|
| B-1 | go-arch-lint | `Component httpapi shouldn't depend on …/usecase/outport`。ビルドは通る |
| B-2 | golangci-lint(depguard) | go-arch-lint は通ってしまう。標準ライブラリは対象外のため |
| B-3 | `TestNewPair_OrderIndependent` | コンパイルも検査も通る。規則の中身はテストでしか守れない。履歴、保管アダプター、通しのテストも、数多く落ちる。会話を1つに決める規則に、どれだけのものが寄りかかっているかが分かる |
| B-4 | **コンパイラ** | `cannot use … (value of type string) as sqldb.statement value`。SQL の文を受け取る型が非公開のため。[詳しくはこちら](../03-database/01-drivers-and-query-port.md) |
| B-5 | `TestSendMessage_SaveDetectsSameSend` | 「新たに保管していないのに、配信した」 |
| B-6 | コンパイラ | `var _ outport.RateLimiter = …` の行で `missing method Purge` |
| B-7 | **何も止めない** | 検査の死角。レビューで見つけるしかない([11章](11-enforcement.md#import-のない依存)) |
| B-8 | `TestLogin_Failures` | 利用者から見た応答の内容は変わらない。呼び出しの順を確かめるテストだけが気付く |
| B-9 | `TestPresence_GraceBoundary`(ドメイン)、`TestPresence_JoinAndGrace`(ユースケース)など | `memdelivery` のテストも2つ落ちる。**通しのテストは、すべて通る**。接続を閉じた後の処理が並行して進むため、通しのテストは「ちょうど30秒」を確かめられない([10章](10-testing-by-layer.md#通しのテストでは確かめきれないもの)) |

B-3 と B-5 は「構造は正しいが、中身が間違っている」例です。構造の検査と、テストは、互いの代わりになりません。B-9 は、テストどうしも互いの代わりにならないことを示しています。

この結果は、`v0.1.1` の写しで、1問ずつ壊して確かめたものです。B-3、B-5、B-7、B-8、B-9 は、変更のたびに、すべてのテスト(PostgreSQL を含む)を実行しました。B-7 は、書式、静的検査、構造の検査も通っています。

</details>

---

## C. 作る: 表示名を変更する

ログインしている利用者が、自分の表示名を変更できるようにします。クライアントは不要で、サーバーの API までとします。これは企画書の「プロフィールを編集する」の一部を、練習用に小さくしたものです。

### 要件

1. `POST /api/profile/display-name` に `{"displayName": "新しい名前"}` を送ると、自分の表示名が変わる。
2. 成功すると、変更後のプロフィールを `{"profile": {"id": …, "handle": …, "displayName": …}}` で返す。
3. 表示名の規則は、登録のときと同じ。正しくなければ 422 `input_invalid` と `"fields": ["displayName"]`。
4. ログイン状態が無効なら、ほかの判定より先に 401。
5. 変えられるのは自分の表示名だけ。

### 書き始める前に

次の問いに答えてから手を動かすと、迷いが減ります。

- 要件5を、どうやって守りますか。「他人の ID が指定されたら拒否する」処理は必要ですか。
- 「表示名は30文字まで」を、新しく書く必要はありますか。
- 新しい出力ポートを作りますか。既存のものにメソッドを足しますか。それぞれの影響は。
- `sqlstore` が利用者を見つけられなかったら、それは「拒否」ですか「処理の失敗」ですか。

### 進め方

**内側から外側へ**進めます。各段階では、直した層だけを `go vet ./internal/usecase/...` のように確かめます。出力ポートを変えてから保管アダプターを直すまで、全体のビルドは通りません。

| 段階 | 場所 | すること |
|---|---|---|
| 1 | `usecase/inport` | 口 `ChangeDisplayName` と、入力のデータ構造を定義する |
| 2 | `usecase/outport` | 表示名を書き換える操作を定義し、約束をコメントに書く |
| 3 | `usecase` | 手順を実装する。`resolveSession` を使う |
| 4 | `usecase` のテスト | 偽の実装にメソッドを足し、成功・拒否・保管の失敗を確かめる |
| 5 | `adapter/sqlstore` | SQL を書く。テストは `onEachStore` で |
| 6 | `adapter/httpapi` | `Config` に口を加え、経路とハンドラーを書く |
| 7 | `cmd/server` | `build` でつなぐ |
| 8 | 全体 | `make server-lint` と `make server-test` |

段階2を終えた時点で、`go build ./...` は**失敗します**。`Users` が出力ポートを満たさなくなるからです。どのファイルの何行目で失敗するかを見て、`var _ outport.UserDirectory = Users{}` の役割を味わってください。

<details>
<summary>ヒント</summary>

- 要件5は、入力に「誰の」を含めないことで守れます。操作する利用者はセッションから決まるので、他人を指定する手段がなくなります。認可を「確認」ではなく「構造」で守る、このプロジェクトでおなじみの手法です。
- 検証は `domain.NewDisplayName` をそのまま使えます。ドメインに変更は要りません。
- 理由は `ReasonInputInvalid`、項目は `FieldDisplayName` が既にあります。HTTP への変換も既にあるので、`response.go` の対応表に追加は不要です。
- 既存の `UserDirectory` に足すと、型の数は増えませんが、それを使う偽の実装も直すことになります。
- ログイン状態は有効なのに利用者がいない状況は、正常な操作では起きません。「処理の失敗」が妥当です。

</details>

解答例は [演習 C の解答例](14-exercise-solution.md) にあります。`v0.1.1` に対して、ビルド、構造の検査、静的検査、すべてのテスト(PostgreSQL と SQLite)が通ることを確かめたものです。

### 発展

- 相手の会話の一覧や、開いている会話に、変更後の表示名はいつ現れますか。一覧の取得が返す相手のプロフィールが、どこから来るかを確かめてください。即時に伝えるなら、どの境界をどう変えますか。プレゼンスの変化を相手へ届ける経路(`usecase/presence.go` の `presenceAnnouncer` と、`DeliveryRegistry.DeliverPresence`)が手本になります。届ける相手を、誰に限るべきかも考えてください。
- 表示名の変更にレート制限を加えるなら、どの層の何を変えますか。送信にレート制限を加えたときの記録([12章](12-tradeoffs.md#機能の追加が1つか2つの層に閉じたo-17o-19o-21))と比べてください。
- この変更で直したファイルを層ごとに数え、[12章の例](12-tradeoffs.md#項目を1つ通すのに何ファイル直すか)と比べてください。多いと感じましたか。
