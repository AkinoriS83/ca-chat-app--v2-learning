# 状態と手順の分離

ファイル: [`client/src/chat/`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/client/src/chat)、[`client/src/api/transport.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/api/transport.ts)

クライアントには Clean Architecture の層を適用していません([ADR-0001](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0001-layering-scope.md))。守るべき業務の規則がサーバーにあるからです。とはいえ、無秩序でもありません。

## 3つの責務

```mermaid
flowchart LR
  subgraph ui["ui/ 表示"]
    APP["App.svelte など"]
  end
  subgraph chat["chat/ 状態と手順"]
    CH["Chat クラス(窓口)<br/>と、5つの部分"]
    TR["«interface» Transport"]
  end
  subgraph api["api/ 通信"]
    T["createTransport()<br/>fetch、WebSocket"]
  end
  MAIN["main.ts"]
  APP --> CH
  CH --> TR
  T -.->|"実装"| TR
  MAIN --> APP
  MAIN --> CH
  MAIN --> T
```

見覚えのある形ではないでしょうか。`Transport` は出力ポート、`main.ts` は組み立てに当たります。「層構造は適用しない」と言いながら、**依存性逆転という道具は、必要な箇所で使っている**のです。

`chat/` は Svelte もブラウザの通信機能も `import` しません。だから、ブラウザなしでテストできます。

サーバーとの違いも確認しておきましょう。

| | サーバー | クライアント |
|---|---|---|
| 向きの強制 | go-arch-lint | なし。レビューで確かめる |
| 境界を越える型の詰め替え | する | しない。`types.ts` の型を全体で使う |
| インターフェイス | 境界に27個 | `Transport` の1つ(と、関数で渡す依存) |

**守る価値の大きさに応じて、かける手間を変えている**点を学びたいところです。

## 状態は、1つの値

[`client/src/chat/types.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/types.ts#L75-L100)(L75〜L100)

```ts
export type ChatState = {
  screen: Screen;
  startFailed: boolean; // 起動の操作が、できなかった(screen は starting のまま)
  me: Profile | null; // ログインした利用者
  pending: boolean; // 画面の操作の完了を、待っている
  formError: FormError | null; // 今の画面の操作が、完了しなかった理由
  invalidFields: Field[]; // formError が input_invalid の場合の、正しくない項目
  requestAccepted: boolean; // 登録の申し込みが、受け付けられた
  registration: RegistrationStep; // screen が registration-form の場合に、示すもの
  loggingOut: boolean; // pending のうち、ログアウトの完了を待っている
  conversations: Conversation[]; // 会話の一覧。並びの順
  conversationList: 'none' | 'loading' | 'loaded' | 'failed'; // 一覧の、最初の取得
  moreConversations: 'none' | 'available' | 'loading' | 'failed'; // 一覧の続き(ない、求められる、待っている、取得できなかった)
  // 利用者のIDごとの、オンラインかどうか。状態を持たない相手は、項目がなく、オンラインとも、オフラインとも、示さない。
  presence: Readonly<Record<string, boolean>>;
  partner: Profile | null; // 開いている会話の相手
  history: 'none' | 'loading' | 'loaded' | 'failed';
  // より古いメッセージ。unknown は、会話を開く取得が、まだ成功していないこと(続きの有無が、分からない)を表す。
  older: 'unknown' | 'none' | 'available' | 'loading' | 'failed';
  messages: Message[]; // 開いている会話の、完了したメッセージ。position の昇順
  outgoing: Outgoing[]; // 送信を求めた順
  inputError: 'body_too_long' | null; // 送る前に、端末が示す理由
  // 配信の接続の表示。none は、示していない(チャットの画面に替えてから、まだ切れていない)。
  // lost は、切れていて、再接続を試みている。restored は、切れた後に、復帰した(画面には、見えない文言を置く)。
  connection: 'none' | 'lost' | 'restored';
};
```

画面の状態がすべてここにあります。更新は必ず、新しいオブジェクトを作って置き換えます。

[`client/src/chat/store.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/store.ts#L59-L63)(L59〜L63)

```ts
  // 1回の呼び出しが、1回の知らせになる。
  update(patch: Partial<ChatState>): void {
    this.current = { ...this.current, ...patch };
    for (const listener of this.listeners) listener(this.current);
  }
```

どの時点の状態も1つの値として比べられるので、テストでは操作の後に `getState()` を見るだけで済みます。

入っていないものにも注目してください。続きを求める起点、再接続の試みの数、古い応答を捨てるための番号などは、ここにありません。**画面に示さない値は、状態に含めず**、それを使う手順の中に持たせています。状態が、そのまま「画面に何が見えるか」の一覧になります。

## 結果を、型で表す

[`client/src/chat/types.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/types.ts#L102-L106)(L102〜L106)

```ts
export type Result<T> =
  | { kind: 'ok'; value: T }
  | { kind: 'rejected'; reason: string; fields?: Field[] } // 拒否の応答。fields は、input_invalid の場合に入る
  | { kind: 'failed' } // 処理の失敗の応答
  | { kind: 'unreachable' }; // 応答を得られなかった
```

`kind` で場合分けする形は**判別可能なユニオン**と呼ばれます。`kind === 'ok'` を確かめないと `value` に触れられないので、失敗の処理を忘れるとコンパイルエラーになります。

`failed`(サーバーが失敗と答えた)と `unreachable`(答えが得られなかった)を分けているのもポイントです。後者では、処理が成功したかどうかが**分かりません**。

## 膨らんだクラスを、関心ごとに分ける

会話の一覧、切断からの復帰と、機能が加わるにつれて、`Chat` は1つのクラスのまま膨らみました。そこで、手順を関心ごとの**部分**に分け(今は5つ)、`Chat` は外から見える**窓口**として残しています。

| ファイル | 役割 |
|---|---|
| `chat.ts` | 窓口(`Chat`)。公開のメソッドを部分へ取り次ぎ、部分をまたがる出来事を配る |
| `store.ts` | 状態の置き場(`Store`) |
| `operations.ts` | 部分: 画面の操作(起動、登録、ログイン、ログアウト、相手の特定) |
| `connection.ts` | 部分: 接続(切断の検知、再接続の試み) |
| `list.ts` | 部分: 会話の一覧 |
| `conversation.ts` | 部分: 開いている会話(開く、遡る、送信) |
| `presence.ts` | 部分: プレゼンス(相手がオンラインかどうか) |
| `request.ts`、`attempt.ts` | 部分が共に使う補助と、後で述べる取り決め |

### 層ではなく、関心で切った理由

「クラスが膨らんだなら、クライアントにも層を入れる時期では」と考えたくなります。このプロジェクトは、そうしませんでした(開発者の判断、2026-12-21。[アーキテクチャ概要](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/architecture.md)「クライアント」)。

- 膨らんだ原因は、画面の操作、接続、一覧、開いている会話という、**別々の関心が同居していた**こと。層は水平に切るので、どの層にも4つの関心が並ぶだけで、これは解けない。
- 層を入れる理由(守るべき規則を、表示や通信から切り離す)は、増えていない。クライアントは、今もサーバーに依らずに規則を判定していない。

「大きくなったから層を足す」ではなく、**何が原因で読みにくいのかを見て、それに効く切り方を選ぶ**。サーバーで層を使っているプロジェクトだからこそ、使わない判断が参考になります。

### 分けた後の、3つの決まり

分けただけでは、部分どうしが呼び合って、元より追いにくくなりかねません。3つの決まりで防いでいます。

**1. 状態は1つのまま。書けるのは、持ち分だけ。**

`ChatState` は分けていません。その代わり、部分には、書ける項目を絞った型で置き場を渡します。

[`client/src/chat/store.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/store.ts#L66-L72)(L66〜L72)

```ts
// 状態と手順の、1つの部分から見た、置き場。全体を読めるが、書けるのは、持ち分(K)の項目だけである。
//
// 型の検査が止めるのは、項目を、直に書いた更新である。変数に入れた変更と、展開した変更は、変数の型を、持ち分に絞って書く。
export type StoreFor<K extends keyof ChatState> = {
  readonly state: ChatState;
  update(patch: Partial<Pick<ChatState, K>>): void;
};
```

たとえば接続は `StoreFor<'connection'>` を受け取るので、`messages` を書こうとすると型の検査が失敗します。読むのは全体から自由です。画面を替えるときのように、多くの項目を一度に替える更新は、窓口だけが行います。

コメントが正直に書いている通り、型の検査が止めるのは、項目を直に書いた更新だけです。変数に入れた変更や、展開(`...`)した変更は、変数の型を持ち分に絞って書く決まりにして、レビューで確かめています。

**2. 部分どうしは、互いを呼ばない。**

部分のファイルは、互いを `import` しません。「メッセージが届いたら、開いている会話と一覧の両方に反映する」のような、部分をまたがる出来事は、窓口が配ります。

[`client/src/chat/chat.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/chat.ts#L47-L69)(L47〜L69)

```ts
    this.connection = new Connection(this.store, transport, {
      // 接続が成り立った。プレゼンスの番号を捨ててから、一覧、会話の順に、試みを渡す。
      // 番号を比べられるのは、この後に求めた取得と、この接続で届いた変化の間だけである。成り立つ前に求めた取得の結果は、
      // 一覧と、会話が、自分の目印で捨てる(ADR-0026)。
      established: (attempt) => {
        this.presence.forgetSeqs();
        this.list.sync(attempt);
        this.conversation.sync(attempt);
      },
      // 試みが失敗した。一覧、会話の順に、合わせるための取得を、やめさせる。
      failed: () => {
        this.list.abandonSync();
        this.conversation.abandonSync();
      },
      // メッセージが届いた。開いている会話に当て、続けて、一覧に当てる。
      arrived: (message) => {
        this.conversation.merge(message);
        this.list.merge(message);
      },
      // プレゼンスの変化が届いた。
      presenceChanged: (presence) => this.presence.apply([presence]),
      sessionLost,
    });
```

接続は、届いたメッセージを `arrived` という関数に渡すだけで、その先に何があるかを知りません。「何が起きると、どの部分が、どの順で動くか」は、このコンストラクターを読めば分かります。呼び合いを許すと、この見通しが、5つのファイルに散らばります。

**3. 例外は1つだけにして、約束を書く。**

再接続では、接続と、一覧・開いている会話の間で、結果を直接やり取りします([後述](#切れた接続から戻る))。これが、決まり2のただ1つの例外です。例外を設けるときは、型を1つのファイル(`attempt.ts`)に置き、守るべき約束をコメントに列挙しています。

これらの決まりのうち、機械が確かめるのは、持ち分の型だけです。サーバーの層とは違い、**守る仕組みにかける手間も、控えめ**にしてあります。

## 非同期の落とし穴と、その避け方

このディレクトリの本当の難しさは、**応答が、頼んだ順に、頼んだときの状況のまま返ってくるとは限らない**ことにあります。

### 古い応答を捨てる

ボブとの会話を開き、応答を待たずにキャロルとの会話に切り替えたとします。後からボブの履歴が届いたら、キャロルの画面に表示してはいけません。

[`client/src/chat/conversation.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/conversation.ts#L66-L92)(L66〜L92)

```ts
  open(partner: Profile): void {
    this.epoch++;
    this.attempts.clear();
    this.olderBefore = null;
    this.oldestFetched = null;
    const epoch = this.epoch;
    this.store.update({ partner, history: 'loading', older: 'unknown', messages: [], outgoing: [], inputError: null });
    const gen = this.fetchHeadOfConversation(partner, (result) => {
      // 替える前の要求の結果と、合わせるための取得を求めた後に届いた結果は、捨てる。
      if (this.epoch !== epoch || this.headGen !== gen) return;
      if (isSessionInvalid(result)) {
        this.events.sessionLost();
        return;
      }
      // 10秒のうちに、結果が届かない場合も、取得できなかったことを示す(WS-38)。
      if (result.kind !== 'ok') {
        this.store.update({ history: 'failed' });
        return;
      }
      this.applyHead(result.value);
    });
    const sync = this.conversationSync;
    if (sync) {
      this.conversationSync = null;
      sync.done();
    }
  }
```

`epoch` は世代番号です。相手を替えるたびに増やし、要求を出した時点の番号を覚えておきます。応答が来たときに番号が変わっていれば、捨てます。(末尾の `sync` の数行は、再接続の取り決めのためのものです。後で説明します。)

同じ仕組みが、部分ごとにあります。

| 番号 | 持つ部分 | 進むとき | 捨てるもの |
|---|---|---|---|
| `op` | 画面の操作 | 画面の操作を始めた、画面が替わった | 前の操作の応答 |
| `epoch` | 開いている会話 | 会話の相手が替わった、ログイン状態を失った | 前の会話の履歴と送信の結果 |
| `headGen` | 開いている会話 | 会話を開く取得を求めた(復帰で求め直した場合を含む) | それより前に求めた、会話を開く取得の結果 |
| `olderGen` | 開いている会話 | 復帰で、示しているメッセージを置き換えた | それより前に求めた、遡る取得の結果 |
| `listGen` | 一覧 | ログイン状態が替わった、復帰で取得し直した | それより前に求めた一覧 |
| `attempts` | 開いている会話 | 同じメッセージを送り直した | 前の試行の**失敗** |

`attempts` が捨てるのは失敗だけです。1回目の送信が遅れて成功したなら、送り直した後でも「成功」として扱うのが正しいからです。

番号が部分ごとに分かれているのも、意味があります。会話を替えても、一覧の続きの取得は捨てません。関心が違えば、「古い」の基準も違います。

### 10秒で諦める。ただし、取り消すとは限らない

取得は、共通の補助を通します。

[`client/src/chat/request.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/request.ts#L11-L30)(L11〜L30)

```ts
// 取得を、待つ時間のうちに行う。
// 10秒のうちに、結果が届かない場合は、取得できなかったものとし、要求を取り消す。待ちが尽きた後の結果は、捨てる。
export function fetchWithin<T>(
  call: (signal: AbortSignal) => Promise<Result<T>>,
  done: (result: Result<T>) => void,
): void {
  const controller = new AbortController();
  let finished = false;
  const timer = setTimeout(() => {
    finished = true;
    controller.abort();
    done({ kind: 'unreachable' });
  }, WAIT_MS);
  void call(controller.signal).then((result) => {
    if (finished) return;
    finished = true;
    clearTimeout(timer);
    done(result);
  });
}
```

| 操作 | 10秒後 |
|---|---|
| 一覧や履歴の取得、ログインなど | 失敗と表示し、要求を**取り消す**(`AbortController`) |
| メッセージの送信 | 失敗と表示するが、要求は**取り消さない** |

送信だけが違うのは、サーバーに届いているかもしれないからです。取り消しても、サーバー側の保管は止まりません。待ち続けて、後から成功の応答が来れば、表示を「送信済み」に直します。

### 同じメッセージが、3つの経路から来る

自分が送ったメッセージは、次の3つから届きます。順番は決まっていません。

1. 送信の応答(HTTP)
2. 配信(WebSocket)
3. 履歴の取得

[`client/src/chat/conversation.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/conversation.ts#L161-L190)(L161〜L190)

```ts
  // 開いている会話に、メッセージを合わせる(完了の応答、履歴、配信に、共通の手順)。
  // 一覧への反映は、窓口が、一覧に配って行う。
  merge(message: Message): void {
    const partner = this.store.state.partner;
    // 開いている会話のものでないメッセージは、開いている会話には、加えない。
    if (!partner || message.partnerId !== partner.id) return;

    let messages = this.store.state.messages;
    // 同じ位置のメッセージが、既にある場合は、加えない。ない場合は、位置の昇順の位置に加える。届いた順には、依らない(WS-12)。
    // 取得した範囲より古い位置のメッセージ(復帰で置き換えた後に、完了した送信など)は、加えない。加えると、間が欠けて見える。
    // 遡ると、会話の順序の位置に示される。完了を待っている表示は、取り除く。
    const beforeFetched = this.oldestFetched !== null && message.position < this.oldestFetched;
    if (!beforeFetched && !messages.some((m) => m.position === message.position)) {
      const index = messages.findIndex((m) => m.position > message.position);
      messages =
        index === -1
          ? [...messages, message]
          : [...messages.slice(0, index), message, ...messages.slice(index)];
    }
    // 同じ送信の識別子の、完了を待っている送信は、取り除く(完了)。
    // 完了の応答と、同じメッセージの配信は、どちらが先に届いても、1つのメッセージになる(WS-11)。
    let outgoing = this.store.state.outgoing;
    if (message.sendId !== undefined && outgoing.some((o) => o.sendId === message.sendId)) {
      outgoing = outgoing.filter((o) => o.sendId !== message.sendId);
      this.attempts.delete(message.sendId);
    }
    if (messages !== this.store.state.messages || outgoing !== this.store.state.outgoing) {
      this.store.update({ messages, outgoing });
    }
  }
```

1つの `merge` に集約し、`position` で重複を除いて順に並べ、`sendId` で「送信中」の表示と突き合わせます。**どの順で何回届いても、同じ結果になる**。この性質があるから、届く順番を心配せずに済みます。

次に見る「切断からの復帰」も、この性質の上に成り立っています。

## 切れた接続から、戻る

WebSocket の接続は、サーバーの停止などで切れます。切れている間のメッセージを取りこぼさず、操作なしに元へ戻すのが、`connection.ts` の仕事です。決定は [ADR-0021](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0021-connection-liveness.md) と [ADR-0022](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0022-recovery-sync.md) にあります。

### 切れたと知る

[`client/src/chat/connection.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/connection.ts#L9-L14)(L9〜L14)

```ts
// 配信の接続から、何も(合図、メッセージ、プレゼンスの変化)受け取らない場合に、切れたものとして扱うまでの時間。
// 30秒(仕様「値」)より短く、サーバーが合図を送る間隔(10秒)の2倍より長い。間隔を変える場合は、両方を見直す。
export const ALIVE_WAIT_MS = 25_000;

// 再接続を試みるまでの待ち(RC-D2)。失敗が続いた回数の位置の値を使い、尽きた後は、最後の値を使う。
export const RETRY_DELAYS_MS: readonly number[] = [1_000, 2_000, 4_000, 8_000, 16_000, 30_000];
```

接続が閉じられれば、すぐに分かります。厄介なのは、**閉じられないまま届かなくなる**場合です。そこでサーバーは、10秒ごとに「届いている」という合図を送ります。タブは、25秒の間に何も受け取らなければ、切れたものとして扱います。合図が1つ失われても次が間に合うように、待つ時間は間隔の2倍より長くしてあります。

切れたら、1秒後に最初の再接続を試み、失敗のたびに間隔を2秒、4秒…と30秒まで延ばしながら、試み続けます。最初を短くするのは、一時的な切断から早く戻るため。延ばすのは、サーバーが止まっている間の要求を抑えるためです。チャットの画面に替えたときの最初の接続が成り立たない場合も、同じ手順に乗ります。

### 専用の取得を作らず、いつもの取得で合わせる

接続が戻ったら、切れていた間の分を埋めます。「この位置より後のメッセージをください」という専用の取得を作りたくなりますが、このプロジェクトは作りませんでした。**いつもの2つの取得**(一覧の先頭からの取得、会話を開く取得)をもう一度求め、結果を `merge` で合わせるだけです。

これで足りる理由は2つあります。

- `merge` が、重複と順序を `position` で吸収する。すでに示しているメッセージがもう一度届いても、害がない。
- サーバーが、**配信の宛先として登録してから**、接続を受け付ける。だから、接続が成り立った後に求めた取得と、その接続に届く配信の間には、隙間がない。それより前に保管されたものは取得に含まれ、後のものは配信で届く。

2つ目のために、接続が成り立つ**前**に求めた取得の結果は、合わせたことにしません(上の `headGen`、`listGen` で捨てます)。

通常でない場合のために新しい操作を足すのではなく、正常のフローを繰り返して状態を整える。それができるかどうかは、正常のフローの作りに依る。これは、開発者がこの設計について述べた見解です([観察記録 O-18](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/observations.md#o-18))。実際、復帰のために、サーバーの操作は1つも加えず、変えずに済んでいます。合わせる手順は、すべてクライアントの側にあります。

切れていた間に51件以上が溜まっていた場合だけは、合わせ方が変わります。取得できるのは最新の50件なので、前に示していた分との間が空きます。そのまま加えると、間のメッセージが欠けて見えるので、古い分を取り除いて置き換えます(`applyHead`)。欠けた分は、遡れば読めます。

### 「戻った」と言えるのは、合わせ終えてから

接続が成り立っただけでは、「復帰しました」とは示しません。2つの取得が終わるまでは、画面の内容が古いかもしれないからです。接続と、一覧・開いている会話の間で、「取得が終わった」を伝える必要があります。これが、先ほどの例外です。

[`client/src/chat/attempt.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/attempt.ts#L23-L32)(L23〜L32)

```ts
export type Attempt = {
  // 合わせるための取得を1つ、試みに加える。
  join(): Sync;
};

// 加えた取得の、結果の返し方。どちらかを、1度だけ呼ぶ。
export type Sync = {
  done(): void; // 合わせ終えた。または、この取得を、試みの成否に含めないことにした
  fail(): void; // 取得に失敗した。試みの失敗になる
};
```

接続は、成り立った試みごとに `Attempt` を作って配ります。一覧と開いている会話は、`join()` で加わり、取得が終われば `done()`、失敗すれば `fail()` を呼びます。加わった全員が `done()` を返したとき、はじめて切断の表示が消えます。1つでも `fail()` なら、接続を閉じて、次の試みからやり直します。

結果を `Promise` で待ち合わせず、関数の呼び出しで返しているのも、意図した選択です。`Promise` を挟むと、「取得の結果を画面に当てる」と「復帰を示す」の間に、ほかの処理が割り込めるようになります。同じ呼び出しの中で続けて起こすことで、**合わせ終える前に復帰と示すことがない**という順序を守っています(`attempt.ts` のコメント)。

## 送信の流れ

```mermaid
stateDiagram-v2
  state "完了" as done
  [*] --> sending: 送信
  sending --> done: 成功の応答、または配信が届いた
  sending --> rejected: 拒否の応答
  sending --> failed: 失敗の応答、または10秒経過
  failed --> sending: 送り直す(同じ sendId)
  failed --> done: 遅れて成功の応答が届いた
  rejected --> sending: 送り直す(上限による拒否だけ)
  failed --> [*]: 消す
  rejected --> [*]: 消す
  done --> [*]
```

`rejected`(本文が長すぎるなど)には、原則として「送り直す」がありません。同じ内容を送っても、また拒否されるだけだからです。例外は、送信の回数が上限を超えた場合(`rate_limited`)です。こちらは時間を置けば通るので、送り直せます。ただし、自動では送り直しません。

`sendId` は、送信ボタンを押したときに1度だけ作ります。送り直しでは同じものを使い、サーバーが重複を除きます([トランザクションと同時実行](../03-database/03-transactions.md#保証3-冪等性))。クライアントとサーバーが協力して、はじめて「ちょうど1回」に見える動作が実現します。

切れている間も、送信はできます。届かなければ「送信できなかった」と示され、利用者が送り直します。実はサーバーに保管されていた、という場合は、復帰の取得にそのメッセージが含まれ、`merge` が `sendId` で突き合わせて、完了した1つのメッセージに直します。

## プレゼンス: 番号の大きい方を採る

相手がオンラインかどうかも、メッセージと同じ問題を抱えています。配信で届く変化と、取得の応答に添えられた状態は、別の経路で届き、どちらが先に着くか決まっていません。古い方を後から当てると、ログアウトした人が「オンライン」のまま残ります。

メッセージには `position` がありました。プレゼンスには、サーバーが利用者ごとに振る番号 `seq` があります([ADR-0026](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0026-presence-delivery.md))。

[`client/src/chat/presence.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/presence.ts#L13-L30)(L13〜L30)

```ts
  // 届いた変化と、取得の結果を当てる(共通の手順)。番号が、持っているものより大きいものだけを採る。
  // 配信と、取得の応答は、別の経路で届き、届く順が決まっていないためである(PS-10)。
  //
  // 一覧にも、開いている会話にもない相手のものも、持つ。捨てると、後から届いた、古い取得の結果を採るためである。
  apply(incoming: readonly Presence[]): void {
    const presence: Record<string, boolean> = { ...this.store.state.presence };
    let adopted = false;
    for (const { userId, online, seq } of incoming) {
      const known = this.seqs.get(userId);
      if (known !== undefined && seq <= known) continue;
      this.seqs.set(userId, seq);
      presence[userId] = online;
      adopted = true;
    }
    if (!adopted) return;
    const patch: Pick<ChatState, 'presence'> = { presence };
    this.store.update(patch);
  }
```

どこから届いたものでも、この1つの手順を通し、番号が大きいときだけ採ります。`merge` と同じ考え方です。

番号は、接続が成り立つたびに忘れます(`forgetSeqs`)。サーバーが再起動すると番号は初めに戻るので、前の接続で覚えた番号とは比べられないからです。**比べてよい範囲を決めておく**ことも、番号で順序を扱うときの要点です。

状態を持たない相手(会話が成立していない相手など)については、`presence` に項目がなく、画面にも何も示しません。「分からない」を「オフライン」と示さないためです。

## サーバーとの重複は、最小限に

クライアントが持つ検証の写しは、本文の長さの上限だけです。長い文章を書き終えてから拒否されるのは不便なので、送る前に知らせます。

コメントに「正は、サーバーである」と明記されています。クライアントの検証は使い勝手のためのもので、安全のためのものではありません。開発者ツールを使えば、誰でも飛ばせるからです。

検証ではありませんが、サーバーと同じ規則をクライアントにも書いている箇所が、もう1つあります。会話の一覧の並び順です。メッセージが届いたときに、その会話を一覧の先頭へ移すのは、クライアントだからです。

[`client/src/chat/list.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/chat/list.ts#L274-L280)(L274〜L280)

```ts
// 一覧の並び(ADR-0019)。最後のメッセージの送信の日時、相手のIDの順に、文字列のまま比べ、どちらも、大きい方を先とする。
// サーバーの問い合わせと、同じ規則である。変える場合は、両方を直す。
function compareConversations(a: Conversation, b: Conversation): number {
  if (a.lastSentAt !== b.lastSentAt) return a.lastSentAt > b.lastSentAt ? -1 : 1;
  if (a.partner.id !== b.partner.id) return a.partner.id > b.partner.id ? -1 : 1;
  return 0;
}
```

同じ規則を2か所に書けば、食い違う危険が生まれます。このプロジェクトは、コメントに「変える場合は、両方を直す」と書き、レビューで確かめる事項に挙げ、それぞれのテストに「日時が同じ会話の並び」を入れることで備えています([ADR-0019](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0019-conversation-list.md)「帰結」)。重複をなくせないときは、**重複していることを、見える場所に書いておく**。

## テストは、窓口から

部分に分けても、テストは分けていません。すべて、窓口(`Chat`)の公開のメソッドを呼び、`getState()` を見て確かめます。`Transport` を偽の実装に替え、待ち時間は時計を進めて再現します([Vitest と Playwright](../06-testing/02-vitest-and-playwright.md))。

テストが確かめるのは外から見える振る舞いで、部分への分け方には触れません。こうしておくと、分け方を見直しても、テストは書き直さずに済みます。
