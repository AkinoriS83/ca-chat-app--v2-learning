# プロジェクトの概要

## 何を作っているか

ca-chat-app-v2 は、ブラウザで使うチャットアプリの**雛形**です。数十人規模のコミュニティで使うことを想定し、ここから実サービスへ拡張できる土台を目指しています。サービスとして公開・運営する予定はなく、成果物はソースコードと記事です([企画書](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/project-plan.md))。

2026-12-23 時点(タグ `v0.1.1`)で、次の機能が動きます。

| 機能 | 内容 |
|---|---|
| 登録 | メールアドレスを申し込むと案内が届き、案内のリンクから識別名・表示名・パスワードを決める |
| ログイン/ログアウト | Cookie によるログイン状態。有効期限は14日 |
| 相手の特定 | 識別名の完全一致で相手を探す。利用者の一覧は提供しない |
| 1on1 チャット | メッセージの保管と、相手のタブへの即時配信 |
| 会話の一覧と履歴 | 自分が参加する会話を、最後のメッセージが新しい順に50件ずつ示す。開いた会話は最新の50件を示し、50件ずつ遡れる |
| 切断からの復帰 | 接続が切れたことを検知して示し、間隔を延ばしながら再接続する。戻ったら、切れていた間の変化を取得し直して合わせる |
| プレゼンス | 会話の相手がオンラインかどうかを示す。接続を失っても、30秒の猶予の間はオンラインのままにする |
| 多言語対応 | 画面と案内を、日本語と英語で切り替える |

開発は「機能スライス」という単位で進んでいて、最初の貫通(ウォーキングスケルトン)の後に、登録とログイン、多言語対応、会話の一覧と履歴、切断からの復帰、プレゼンスの5つが完了しています([機能スライスと AI との協働](../08-development-process/02-slices-and-ai.md))。ブロック、グループチャット、音声通話などは、これから段階的に加えていく計画です。

## もう1つの目的: 仮説の実践

このプロジェクトには、[仮説](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/hypothesis.md)があります。

> AI駆動開発においては、Clean Architectureの構造的価値(関心事・責務の分離、依存規則)を「YAGNI原則の適用除外となる必須要件」に昇格させた方が、総コストが下がり、以降のYAGNI原則の実践も容易になる。

背景にあるのは、2つの原則の緊張関係です。

- **Clean Architecture** は、層の境界にインターフェイスやデータ構造を置くことを求めます。小さいうちは、過剰に見えます。
- **YAGNI**(You Aren't Gonna Need It)は、必要になるまで作らないことを求めます。早すぎる抽象化は、まさに YAGNI 違反です。

普通は「小さく始めて、必要になったら抽象化する」で折り合いをつけます。しかし「今が抽象化のタイミングだ」と気付くのは難しく、気付いたときには大規模な書き換えになっていることも多い。そこでこのプロジェクトは、線の引き方を変えました。

| 対象 | 方針 |
|---|---|
| **構造**(層の分割、依存の向き、境界のインターフェイスとデータ構造) | 最初から作る。YAGNI の例外とする |
| **機能**(将来のための汎用化、設定項目、拡張点、まだない機能の準備) | 必要になるまで作らない。YAGNI をそのまま適用する |

構造についても無制限ではありません。境界要素を置くのは、**現に存在するユースケースが通る境界だけ**です。

この線引きは、コードを読むときの重要な手がかりになります。たとえば乱数の生成には出力ポートがありません。差し替える実装がテストを含めて存在しないからです。一方、レート制限には出力ポートがあります。現在のユースケースがそこを通り、状態を持つ詳細だからです。

> 仮説が正しいかどうかは、判定しない方針です。比較対象のない1つの事例だからです。代わりに、構造が助けになった場面と妨げになった場面の両方を[観察記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md)に残しています。この記録は [コストと教訓](../01-clean-architecture/12-tradeoffs.md) で詳しく読みます。

## 技術の一覧

| 領域 | 採用したもの | 決めた文書 | この資料 |
|---|---|---|---|
| サーバー | Go 1.27(標準ライブラリ中心) | [ADR-0002](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0002-server-language.md) | [02 Go によるサーバー](../02-go-server/01-go-idioms.md) |
| 構造 | 3層 + 組み立て | [ADR-0003](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0003-layer-composition.md) | [01 Clean Architecture](../01-clean-architecture/01-concepts.md) |
| 通信 | 操作は HTTP + JSON、配信は WebSocket | [ADR-0005](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0005-communication.md) | [HTTP](../02-go-server/02-http-server.md)、[WebSocket](../02-go-server/03-websocket.md) |
| 保管 | 通常は PostgreSQL 19、テストは主に SQLite | [ADR-0011](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0011-runtime-store.md)、[ADR-0016](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0016-store-adapter-composition.md) | [03 データベース](../03-database/01-drivers-and-query-port.md) |
| 認証 | Argon2id、Cookie、サーバー側セッション | [ADR-0012](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0012-secret-hashing.md)、[ADR-0013](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0013-login-state.md) | [04 セキュリティ](../04-security/01-password-hashing.md) |
| クライアント | Svelte 5、TypeScript、Vite | [ADR-0004](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0004-client.md) | [05 クライアント](../05-client/01-svelte-typescript-vite.md) |
| テスト | go test、Vitest、Playwright | [ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0008-check-and-test-tools.md) | [06 テスト](../06-testing/01-go-testing.md) |
| 静的検査 | go-arch-lint、golangci-lint、svelte-check、ESLint、gitleaks | [ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0008-check-and-test-tools.md) | [Make と静的検査](../07-dev-environment/02-make-and-static-analysis.md) |
| 開発環境 | Docker Compose、Make、GitHub Actions | [ADR-0009](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0009-dev-environment.md) | [07 開発環境と CI](../07-dev-environment/01-docker-and-compose.md) |

目を引くのは**使っていないもの**の多さです。Web フレームワーク、ORM、DI コンテナ、状態管理ライブラリ、多言語対応ライブラリは、どれも検討したうえで採用していません。理由はそれぞれの資料で触れます。

## 規模の感覚

サーバーの Go のコードは、テスト以外が約5,600行、テストが約12,100行です(`wc -l`。コメントと空行を含む)。通読できる大きさなので、Clean Architecture の全体像をつかむ題材として手頃です。

次は [コードベースの歩き方](02-codebase-tour.md) へ。
