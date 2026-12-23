# 用語と ID の早見表

コードとプロジェクトの文書は、技術用語を避けた日本語で書かれている箇所が多くあります。一般的な用語との対応を知っておくと、読む速度が上がります。

## 構造の用語

| プロジェクトの用語 | 一般的な用語 | 意味 |
|---|---|---|
| ドメイン | Entities、Enterprise Business Rules | 利用者、会話、メッセージと、それらが常に満たす規則 |
| ユースケース | Use Case、Application Service、Interactor | 操作ごとの手順 |
| 入力ポート | Input Port、Driving Port、Use Case Boundary | 外からアプリを呼ぶための口 |
| 出力ポート | Output Port、Driven Port。保管に関するものは Repository インターフェイス | アプリが外へ求める口 |
| アダプター(入力側) | Controller、Handler、Driving Adapter | 外の要求をユースケースの呼び出しに変える |
| アダプター(出力側) | Repository の実装、Gateway、Driven Adapter | 出力ポートの約束を、具体的な技術で果たす |
| 組み立て | Composition Root、main | 部品を生成してつなぐ、ただ1つの場所 |
| ビジネスルール | — | ドメイン + ユースケース + 2つのポート、をまとめた単位 |
| 境界要素 | — | 境界のインターフェイスと、境界を越えるデータ構造(DTO) |
| 飛ばし禁止 | — | アダプターが、ユースケースを通らずに別のアダプターへ到達することの禁止 |
| パススルー | — | 判定を持たず、出力ポートへ委譲するだけのユースケース |
| 偽の実装 | Fake、Test Double | テストの中に書いた、ポートの代わりの実装 |
| 問い合わせを発行する口 | — | SQL を実行する唯一のパッケージ `sqldb` |

「ポート」という言葉は Clean Architecture の書籍より、Hexagonal Architecture(ポートとアダプター)でおなじみの呼び方です。両者の関係は [基本の考え方](../01-clean-architecture/01-concepts.md#似た名前のアーキテクチャとの関係) で触れます。

## 機能の用語

| プロジェクトの用語 | コード上の名前 | 一般的な用語 |
|---|---|---|
| 連絡先 | `Contact` | メールアドレス |
| 識別名 | `Handle` | ユーザー名、ハンドル。相手を探すのに使う |
| 表示名 | `DisplayName` | ニックネーム |
| 秘密 | `Secret` | パスワード |
| 変換した秘密 | `SecretHash` | パスワードハッシュ |
| 資格 | `Credential` | トークン(セッショントークン、登録確認トークン) |
| 変換した資格 | `CredentialDigest` | トークンのハッシュ値 |
| ログイン状態 | `Session` | セッション |
| 見分ける値 | `SessionMark` | セッションの公開識別子。古いタブを見分けるためのもの |
| 申し込み | `Application` | 仮登録 |
| 案内 | `Guidance` | 確認メール |
| 配信の宛先、口 | `DeliveryRegistry`、`Sink` | 接続中のクライアントの一覧、プッシュ先 |
| 送信の識別子 | `SendID` | 冪等キー(Idempotency Key) |
| 位置 | `Position` | 会話内の連番 |
| 上限 | `RateLimit` | レート制限 |
| 送信元 | `Source` | 接続元の IP アドレス |
| 知らせ | `Notice` | サーバーからの通知(ログイン状態の無効化) |
| 会話の一覧 | `ListConversations`、`ConversationDirectory` | 会話リスト。最後のメッセージが新しい順に並ぶ |
| 起点 | `Before`、`After`、`Next` | ページングのカーソル。「この続きから」を表す値 |
| 切断、復帰 | `Attempt`、`Sync`(クライアント) | 接続断と、再接続の後の再同期 |
| 合図 | `streamAliveInterval`、`writeAlive` | ハートビート。届いていることを、サーバーがタブへ知らせる |
| プレゼンス | `Presence`、`PresenceOutput` | オンラインかオフラインかの状態 |
| 猶予 | `PresenceGrace` | 接続を失ってから、オフラインとするまでの待ち(30秒) |
| 番号 | `Seq` | プレゼンスが変わるたびに増える連番。新旧を見分けるためのもの |

## ID の読み方

コメントには、根拠となる文書の ID が付いています。例として [`send_message.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/server/internal/usecase/send_message.go#L97) の一節を見ます。

```go
// 7. 保管する。失敗した場合は、完了を返さず、配信を行わない(WS-27)。
```

この `WS-27` をたどると、ウォーキングスケルトンの仕様の「処理の途中で失敗した場合、システムは、安全な側に倒す。保管を終えていないメッセージに、完了を示さない…」という受け入れ基準に行き着きます。「なぜこの順番なのか」の答えがそこにあります。

| 接頭辞 | 意味 | 定義している文書 |
|---|---|---|
| `WS-` | ウォーキングスケルトンの受け入れ基準 | [walking-skeleton.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/walking-skeleton.md) |
| `RL-` | 登録とログインの受け入れ基準 | [registration-login.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/registration-login.md) |
| `ML-` | 多言語対応の受け入れ基準 | [multilingual.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/multilingual.md) |
| `CL-` | 会話の一覧と履歴の受け入れ基準 | [conversation-list-history.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/conversation-list-history.md) |
| `RC-` | 切断からの復帰の受け入れ基準 | [reconnection.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/reconnection.md) |
| `PS-` | プレゼンスの受け入れ基準 | [presence.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/specs/presence.md) |
| `WS-D`、`RL-D`、`ML-D`、`CL-D`、`RC-D`、`PS-D` | 仕様の中で決めた事項(D は Decision) | 同上 |
| `UC-` | ユースケース | [use-cases.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/use-cases.md) |
| `R-` | 全ユースケースに共通の規則 | [use-cases.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/use-cases.md) |
| `SEC-` `AC-` `PERF-` `OPS-` `PRV-` | 非機能要件(セキュリティ、アクセス制御、性能、運用、プライバシー) | [project-plan.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/project-plan.md) |
| `ADR-` | 設計判断の記録 | [adr/index.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/index.md) |
| `O-` | 観察記録の項目 | [observations.md](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md) |

この資料では、ID だけを根拠として示すことは避け、必要な内容を本文に書いています。より深く知りたいときに ID をたどってください。
