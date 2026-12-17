# 文書と ADR

このプロジェクトは、コードの量に対して文書が多めです。ただ量が多いのではなく、**役割が重ならないように**分けられています。

## 文書の役割

```mermaid
flowchart TB
  H["仮説<br/>なぜ構造を先に作るか"] --> P["企画書<br/>目的、機能、非機能要件"]
  P --> U["ユースケース<br/>利用者と何をやり取りするか"]
  U --> S["仕様<br/>受け入れ基準"]
  S --> A["ADR<br/>なぜその技術・構造か"]
  A --> D["詳細設計<br/>どう作るか(使い捨て)"]
  D --> C["コードとテスト"]
  C --> O["アーキテクチャ概要<br/>今どうなっているか"]
```

| 文書 | 答える問い | 寿命 |
|---|---|---|
| [企画書](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/project-plan.md) | 何を、どの水準で作るか | 長い。改訂する |
| [ユースケース](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/use-cases.md) | 利用者は何ができるか | 長い。改訂する |
| [仕様](https://github.com/AkinoriS83/ca-chat-app-v2/tree/24e8fc1/docs/specs) | どうなれば完成か | スライスごと。完了後は編集しない |
| [ADR](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/index.md) | なぜそう決めたか | 完了後は編集しない |
| 詳細設計 | これからどう実装するか | 実装が終わったら**削除する** |
| [アーキテクチャ概要](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/architecture.md) | 今、コードはどうなっているか | 常に最新に保つ |

### 詳細設計を、捨てる

目を引くのは、詳細設計を完了時に削除することです。実装が終われば、正しいのはコードです。残しておくと少しずつコードと食い違い、読んだ人を惑わせます。必要なら Git の履歴から取り出せます。

「なぜ」は ADR に、「今」はアーキテクチャ概要とコードに。詳細設計の中身は、完了時にそのどちらかへ移されます。

### 仕様に、技術を書かない

仕様には「ログイン状態を示す資格は、画面の上で動くプログラムから読めない」とは書いてあっても、「HttpOnly Cookie を使う」とは書いてありません。技術の選定は ADR の仕事だからです。要件と手段を分けておけば、手段を替えても要件は残ります。

この分け方は、コードの「ポート(何を求めるか)」と「アダプター(どう果たすか)」の関係によく似ています。

## ADR: 判断の記録

ADR(Architecture Decision Record)は、1つの判断につき1つ書く短い文書です。このプロジェクトには18本あります。

| 節 | 内容 |
|---|---|
| 背景 | 何を決める必要があり、条件は何か |
| 決定 | 何に決めたか |
| 理由 | なぜか。条件を1つずつ満たすことの確認 |
| 検討した代替案 | 何を比べ、なぜ採らなかったか |
| 帰結 | この決定によって何が起きるか。**不利なことも** |
| 確かめたこと、確かめていないこと | 事実の裏付けと、その手段と日付 |

### 学びたい書き方

**代替案に、採らない理由を書く。** 後から来た人が「なぜ React ではないのか」と問うとき、答えがそこにあります。検討していない案は、検討していないと分かります。

**不利な帰結を書く。** たとえば [ADR-0009](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0009-dev-environment.md) は「エディターの補完が働かない」と認めています。良いことしか書いていない ADR は、宣伝であって記録ではありません。

**確かめていないことを書く。** 「動くと考えているが、確かめていない」と明記し、実装の工程で確かめます。この資料を作る過程でも、その一覧が役に立ちました。たとえば [ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0008-check-and-test-tools.md) が「確かめていない」としていた注入の検査の範囲を、[実験で確かめています](../01-clean-architecture/11-enforcement.md#検査が届かない場所)。

### 編集しない。新しく書いて、打ち消す

実装が終わった ADR は frozen になり、以後は編集しません。判断が変わったら、新しい ADR を書きます。どれが今も有効かは、[一覧](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/index.md) の「効力」の列で分かります。

| 効力 | 意味 |
|---|---|
| 有効 | そのまま生きている |
| amended | 一部が、後の ADR で改められた |
| superseded | 全体が置き換えられた |
| deprecated | 代わりなしに取り下げられた |

保管先の判断の移り変わりは、その好例です。

| ADR | 判断 | 何が変わったか |
|---|---|---|
| [0006](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0006-message-store.md) | SQLite を使う | — |
| [0011](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0011-runtime-store.md) | 通常は PostgreSQL。アダプターは DB ごとに1つずつ | 実サービスの要求に応えられる DB を、前提にしたい |
| [0016](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0016-store-adapter-composition.md) | アダプターを1つにまとめる | 1スライス作って、重複の大きさが分かった |

0011 を書き換えて「最初から1つだった」ことにはしません。**当時何を知らず、後で何を知ったか**が残ることに価値があります。

## ADR を読む順番

| 関心 | 読む ADR |
|---|---|
| Clean Architecture | [0001](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0001-layering-scope.md) → [0003](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0003-layer-composition.md) → [0007](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0007-delivery-registry.md) → [0018](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0018-guidance-language.md) |
| データベース | 0006 → 0011 → 0016 |
| 認証とセキュリティ | [0005](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0005-communication.md) → [0012](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0012-secret-hashing.md) → [0013](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0013-login-state.md) → [0015](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0015-rate-limit.md) |

1本だけ選ぶなら、0003 を勧めます。層の分け方をこれほど細かく、代替案とともに論じた文書は、学習の材料として貴重です。

## 自分のプロジェクトに取り入れるなら

全部を真似る必要はありません。効果に対して手間が小さい順に挙げます。

1. **ADR を書く。** 1つの判断に、背景・決定・代替案・帰結の4項目だけでよい。
2. **受け入れ基準に ID を付け、テストのコメントで引く。** テストの意図が失われなくなる。
3. **「今どうなっているか」を1枚だけ持つ。** 機能を作り終えるたびに直す。

文書を増やすことの弊害も、このプロジェクトは意識しています。作業の指示には「レビューで書き足しを勧めるなら、それがないと何を誤るかを添える」という決まりまであります。
