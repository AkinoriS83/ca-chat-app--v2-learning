# ca-chat-app-v2 学習資料

チャットアプリの雛形 [ca-chat-app-v2](https://github.com/AkinoriS83/ca-chat-app-v2) を題材に、Clean Architecture と、それを支える技術要素を学ぶための資料です。

抽象的な説明だけで終わらせず、**実際に動いているコードのどこが、どの原則の、どんな問題への答えなのか**を読み解いていきます。

## 対象とする読者

- Clean Architecture を学びたい、または本は読んだが実際のコードへの落とし方が分からないエンジニア
- Go、WebSocket、認証、データベースの同時実行制御、テスト、コンテナなどを、1つのアプリの中でまとめて見たい人

何らかの言語で Web アプリを書いた経験を前提とします。Go を知らない人は、先に [Go の読み方](02-go-server/01-go-idioms.md) に目を通すと、コードの抜粋が読みやすくなります。

## 目次

### 00 はじめに

| 資料 | 内容 |
|---|---|
| [プロジェクトの概要](00-introduction/01-project-overview.md) | 何を作っているか。なぜ Clean Architecture を最初から採用したか |
| [コードベースの歩き方](00-introduction/02-codebase-tour.md) | 構成図、ディレクトリ、起動の仕方、読む順番 |
| [用語と ID の早見表](00-introduction/03-glossary.md) | プロジェクト固有の用語と一般的な用語の対応、`WS-27` のような ID の読み方 |

### 01 Clean Architecture(本編)

| # | 資料 | 内容 |
|---|---|---|
| 1 | [基本の考え方](01-clean-architecture/01-concepts.md) | 解決したい問題、依存規則、依存性逆転、ポートとアダプター |
| 2 | [このプロジェクトの層](01-clean-architecture/02-layers.md) | 層とパッケージの対応、`import` の表、「飛ばし禁止」という追加ルール |
| 3 | [ドメイン](01-clean-architecture/03-domain.md) | 値オブジェクト、不正な状態を作れなくする型、検証と再現 |
| 4 | [ポート](01-clean-architecture/04-ports.md) | 入力ポートと出力ポート、契約としてのコメント、型を見せる範囲 |
| 5 | [ユースケース](01-clean-architecture/05-usecase.md) | 手順、判定の順序、認可、時刻の扱い、エラーの翻訳 |
| 6 | [入力側アダプター](01-clean-architecture/06-inbound-adapters.md) | HTTP ハンドラー、WebSocket、定期処理 |
| 7 | [出力側アダプター](01-clean-architecture/07-outbound-adapters.md) | 保管、ハッシュ、案内、レート制限、記録、配信 |
| 8 | [組み立て](01-clean-architecture/08-composition-root.md) | 依存を手でつなぐ。DI コンテナを使わない選択 |
| 9 | [処理を追いかける](01-clean-architecture/09-walkthroughs.md) | 送信、ログイン、配信、オフラインになるまでの4つを、層をまたいで追跡する |
| 10 | [層ごとのテスト](01-clean-architecture/10-testing-by-layer.md) | 境界があると、何をどこで確かめられるか |
| 11 | [構造を機械で守る](01-clean-architecture/11-enforcement.md) | 規則を破ると何が起きるか。検査が止められないもの |
| 12 | [コストと教訓](01-clean-architecture/12-tradeoffs.md) | 実際に起きた妨げと助け、採用すべきかの判断材料 |
| 13 | [演習](01-clean-architecture/13-exercises.md) | 壊して学ぶ演習と、全層を貫く機能追加([解答例](01-clean-architecture/14-exercise-solution.md)つき) |

### 02 以降 技術要素とツール

| カテゴリ | 資料 |
|---|---|
| 02 Go によるサーバー | [Go の読み方](02-go-server/01-go-idioms.md) / [HTTP サーバー](02-go-server/02-http-server.md) / [WebSocket](02-go-server/03-websocket.md) / [並行処理](02-go-server/04-concurrency.md) / [起動・停止・ログ・埋め込み](02-go-server/05-lifecycle-and-logging.md) |
| 03 データベース | [database/sql とドライバ](03-database/01-drivers-and-query-port.md) / [スキーマと SQL](03-database/02-schema-and-sql.md) / [トランザクションと同時実行](03-database/03-transactions.md) |
| 04 セキュリティ | [パスワードの保管](04-security/01-password-hashing.md) / [セッションと資格](04-security/02-sessions.md) / [ブラウザ経由の攻撃](04-security/03-browser-attacks.md) / [レート制限](04-security/04-rate-limiting.md) / [情報を漏らさない](04-security/05-information-hiding.md) |
| 05 クライアント | [Svelte・TypeScript・Vite](05-client/01-svelte-typescript-vite.md) / [状態と手順の分離](05-client/02-state-and-procedures.md) / [多言語対応](05-client/03-i18n.md) |
| 06 テスト | [Go のテスト](06-testing/01-go-testing.md) / [Vitest と Playwright](06-testing/02-vitest-and-playwright.md) |
| 07 開発環境と CI | [Docker と Compose](07-dev-environment/01-docker-and-compose.md) / [Make と静的検査](07-dev-environment/02-make-and-static-analysis.md) / [GitHub Actions](07-dev-environment/03-github-actions.md) |
| 08 開発の進め方 | [文書と ADR](08-development-process/01-documents-and-adr.md) / [機能スライスと AI との協働](08-development-process/02-slices-and-ai.md) |

## おすすめの読み方

| 目的 | 道筋 |
|---|---|
| Clean Architecture を基礎から学ぶ | 00 → 01 の 1〜13 を順に。途中で気になった技術要素は 02 以降へ |
| 時間がないので要点だけ | 01 の [1](01-clean-architecture/01-concepts.md)、[2](01-clean-architecture/02-layers.md)、[9](01-clean-architecture/09-walkthroughs.md)、[12](01-clean-architecture/12-tradeoffs.md) |
| 手を動かして覚えたい | 01 の [2](01-clean-architecture/02-layers.md) を読んでから [13 演習](01-clean-architecture/13-exercises.md) |
| 採用するかどうかを判断したい | [1](01-clean-architecture/01-concepts.md) と [12](01-clean-architecture/12-tradeoffs.md) |
| 特定の技術だけ知りたい | 02〜08 の各資料は、単独で読めます |

## この資料が基準にしているコード

- タグ [`v0.1.1`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1)(コミット `b31a34b`)です。フェーズ1の5つの機能(登録とログイン、多言語対応、会話の一覧と履歴、切断からの復帰、プレゼンス)が完了した時点に当たります。コードへのリンクと行番号は、すべてこのタグに固定しています。その後の変更は反映されません。
- コードの抜粋は、元のファイルから機械的に取り出したものです。行範囲つきのリンクに続く抜粋が、タグの該当する行と一致することを、機械的に確かめています。`// …` で省略した抜粋、字下げを落とした抜粋、解説のために書いた例は、その旨を本文に書いているか、見て分かる形にしています。
- 検査やテストの出力例は、`v0.1.1` のコードを写した場所で実際に動かして得たものです(Go 1.27.5、go-arch-lint 1.19.3、golangci-lint 2.16.0。2026-12-23)。[構造を機械で守る](01-clean-architecture/11-enforcement.md)の実験、[層ごとのテスト](01-clean-architecture/10-testing-by-layer.md)の表、[演習](01-clean-architecture/13-exercises.md) B の結果、[演習 C の解答例](01-clean-architecture/14-exercise-solution.md)が、これに当たります。サーバーのテストは、PostgreSQL に対するものを含めて実行しました。`v0.1.1` の全体が `make check`(クライアントのテストと、E2E テストを含む)を通ることも、確かめています。
- 次の3つの出力例は、以前の時点で得たもので、`v0.1.1` では取り直していません。[秘密の値がログに出た例](01-clean-architecture/03-domain.md#落とし穴-string-を付けないだけでは防げない)(修正の前の振る舞いを示すもの)、[SQL の連結がコンパイルエラーになる例](03-database/01-drivers-and-query-port.md)(関わるコードは、その後、変わっていません)、[記録の例](04-security/05-information-hiding.md)(日付が入っています)です。
- この資料を作る過程で見つかった2点は、本体に反映されており、`v0.1.1` も、これを含みます。[秘密の値がログに出うる問題](01-clean-architecture/03-domain.md#落とし穴-string-を付けないだけでは防げない)と、[構造の検査の死角](01-clean-architecture/11-enforcement.md#検査が届かない場所)です。抜粋とリンク先は、反映後の姿です。
- 資料と、プロジェクトの文書やコードが食い違う場合は、プロジェクト側が正です。
