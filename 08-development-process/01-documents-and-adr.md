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
| [企画書](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/project-plan.md) | 何を、どの水準で作るか | 長い。改訂する |
| [ユースケース](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/use-cases.md) | 利用者は何ができるか | 長い。改訂する |
| [仕様](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/docs/specs) | どうなれば完成か | スライスごと。完了後は編集しない |
| [ADR](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/index.md) | なぜそう決めたか | 完了後は編集しない |
| 詳細設計 | これからどう実装するか | 実装が終わったら**削除する** |
| [アーキテクチャ概要](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/architecture.md) | 今、コードはどうなっているか | 常に最新に保つ |

### 詳細設計を、捨てる

目を引くのは、詳細設計を完了時に削除することです。実装が終われば、正しいのはコードです。残しておくと少しずつコードと食い違い、読んだ人を惑わせます。必要なら Git の履歴から取り出せます。

「なぜ」は ADR に、「今」はアーキテクチャ概要とコードに。詳細設計の中身は、完了時にそのどちらかへ移されます。

### 「今」の文書に、コードを写さない

アーキテクチャ概要は、当初、メソッドの形、HTTP の経路、データの形、表の定義まで書き写していました。機能を加えるたびに伸び、`v0.1.0` の時点で600行、そこから2つのスライスとクライアントの整理を経て678行に達しました。写しは、コードと食い違う危険を機能の数だけ抱えます。

そこで、書くものを絞り直しました(2026-12-21)。冒頭に、こう宣言されています。

| | 内容 |
|---|---|
| 書くもの | どこに何があるか(配置、層とパッケージ、境界要素の名前)。**コードの1箇所からは読めないもの**(複数の箇所にまたがる約束、ADR にない理由、後のスライスに残した箇所、レビューで確かめる事項) |
| 書かないもの | コードとそのコメントから読める形(メソッドの形、経路、データの形、表の定義、手順の細部)。置き場所を示すにとどめる |

見直しの直後は315行で、その後にプレゼンスのスライスを足した `v0.1.1` でも329行です(行数は `git show <コミット>:docs/architecture.md | wc -l` で数えました)。機能を足しても、形を写さなければ、伸びは「またがる決まり」の分で済みます。

「この文書は何を書かないか」を文書自身に書いておく、というのは地味ですが効きます。書き足すかどうか迷ったとき、判断の基準がその場にあるからです。

### 仕様に、技術を書かない

仕様には「ログイン状態を示す資格は、画面の上で動くプログラムから読めない」とは書いてあっても、「HttpOnly Cookie を使う」とは書いてありません。技術の選定は ADR の仕事だからです。要件と手段を分けておけば、手段を替えても要件は残ります。

この分け方は、コードの「ポート(何を求めるか)」と「アダプター(どう果たすか)」の関係によく似ています。

## ADR: 判断の記録

ADR(Architecture Decision Record)は、1つの判断につき1つ書く短い文書です。このプロジェクトには26本あります。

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

**不利な帰結を書く。** たとえば [ADR-0009](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0009-dev-environment.md) は「エディターの補完が働かない」と認めています。良いことしか書いていない ADR は、宣伝であって記録ではありません。

**確かめていないことを書く。** 「動くと考えているが、確かめていない」と明記し、実装の工程で確かめます。この資料を作る過程でも、その一覧が役に立ちました。たとえば [ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0008-check-and-test-tools.md) が「確かめていない」としていた注入の検査の範囲を、[実験で確かめています](../01-clean-architecture/11-enforcement.md#検査が届かない場所)。

### 編集しない。新しく書いて、打ち消す

実装が終わった ADR は frozen になり、以後は編集しません。判断が変わったら、新しい ADR を書きます。どれが今も有効かは、[一覧](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/index.md) の「効力」の列で分かります。

| 効力 | 意味 |
|---|---|
| 有効 | そのまま生きている |
| amended | 一部が、後の ADR で改められた |
| superseded | 全体が置き換えられた |
| deprecated | 代わりなしに取り下げられた |

保管先の判断の移り変わりは、その好例です。

| ADR | 判断 | 何が変わったか |
|---|---|---|
| [0006](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0006-message-store.md) | SQLite を使う | — |
| [0011](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0011-runtime-store.md) | 通常は PostgreSQL。アダプターは DB ごとに1つずつ | 実サービスの要求に応えられる DB を、前提にしたい |
| [0016](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0016-store-adapter-composition.md) | アダプターを1つにまとめる | 1スライス作って、重複の大きさが分かった |

0011 を書き換えて「最初から1つだった」ことにはしません。**当時何を知らず、後で何を知ったか**が残ることに価値があります。

機能を足していくと、amended は珍しくなくなります。配信の宛先を決めた 0007 は、ログイン状態(0013)とプレゼンス(0024、0026)の3本に補われました。1本だけを読んで全体を知ったつもりにならないよう、一覧の「効力」の列には、後の ADR が括弧で添えられています。

仕様も同じ扱いです。完了したスライスの仕様は直さず、後のスライスの仕様が「前の仕様を改める事項」という節で、どの基準をどう改めるかを明示します。

## ADR を読む順番

| 関心 | 読む ADR |
|---|---|
| Clean Architecture | [0001](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0001-layering-scope.md) → [0003](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0003-layer-composition.md) → [0007](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0007-delivery-registry.md) → [0018](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0018-guidance-language.md) |
| データベース | 0006 → 0011 → 0016 |
| 配信とプレゼンス | 0007 → [0024](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0024-presence-state.md) → [0026](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0026-presence-delivery.md) |
| 接続の維持と復帰 | [0021](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0021-connection-liveness.md) → [0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md) → [0025](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0025-server-liveness.md) |
| 認証とセキュリティ | [0005](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0005-communication.md) → [0012](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0012-secret-hashing.md) → [0013](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0013-login-state.md) → [0015](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0015-rate-limit.md) |

1本だけ選ぶなら、0003 を勧めます。層の分け方をこれほど細かく、代替案とともに論じた文書は、学習の材料として貴重です。

2本目には 0024 を勧めます。「判定は内側の層に置く」と「同時に起きても数え誤らないよう、1つの操作にする」がそのままでは両立しない場面で、採った形(ユースケースが状態の変わり方を関数として渡す)を、3つの代替案と比べた記録です。規則を決めた ADR(0003)と、その規則が試された ADR を続けて読むと、規則の重みが分かります。

## 自分のプロジェクトに取り入れるなら

全部を真似る必要はありません。効果に対して手間が小さい順に挙げます。

1. **ADR を書く。** 1つの判断に、背景・決定・代替案・帰結の4項目だけでよい。
2. **受け入れ基準に ID を付け、テストのコメントで引く。** テストの意図が失われなくなる。
3. **「今どうなっているか」を1枚だけ持つ。** 機能を作り終えるたびに直す。

文書を増やすことの弊害も、このプロジェクトは意識しています。作業の指示には「レビューで書き足しを勧めるなら、それがないと何を誤るかを添える」という決まりまであります。アーキテクチャ概要を絞り直したのも、同じ意識の表れです。
