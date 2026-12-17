# 状態と手順の分離

ファイル: [`client/src/chat/`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/24e8fc1/client/src/chat)、[`client/src/api/transport.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/api/transport.ts)

クライアントには Clean Architecture の層を適用していません([ADR-0001](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0001-layering-scope.md))。守るべき業務の規則がサーバーにあるからです。とはいえ、無秩序でもありません。

## 3つの責務

```mermaid
flowchart LR
  subgraph ui["ui/ 表示"]
    APP["App.svelte など"]
  end
  subgraph chat["chat/ 状態と手順"]
    CH["Chat クラス"]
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
| インターフェイス | 境界ごとに24個 | `Transport` の1つ(と、関数で渡す依存) |

**守る価値の大きさに応じて、かける手間を変えている**点を学びたいところです。

## 状態は、1つの値

[`client/src/chat/types.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/types.ts#L55-L69)(L55〜L69)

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
  partner: Profile | null; // 開いている会話の相手
  history: 'none' | 'loading' | 'loaded' | 'failed';
  messages: Message[]; // 開いている会話の、完了したメッセージ。position の昇順
  outgoing: Outgoing[]; // 送信を求めた順
  inputError: 'body_too_long' | null; // 送る前に、端末が示す理由
};
```

画面の状態がすべてここにあります。更新は必ず、新しいオブジェクトを作って置き換えます。

[`client/src/chat/chat.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/chat.ts#L482-L485)(L482〜L485)

```ts
  private update(patch: Partial<ChatState>): void {
    this.state = { ...this.state, ...patch };
    for (const listener of this.listeners) listener(this.state);
  }
```

どの時点の状態も1つの値として比べられるので、テストでは操作の後に `getState()` を見るだけで済みます。

## 結果を、型で表す

[`client/src/chat/types.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/types.ts#L71-L75)(L71〜L75)

```ts
export type Result<T> =
  | { kind: 'ok'; value: T }
  | { kind: 'rejected'; reason: string; fields?: Field[] } // 拒否の応答。fields は、input_invalid の場合に入る
  | { kind: 'failed' } // 処理の失敗の応答
  | { kind: 'unreachable' }; // 応答を得られなかった
```

`kind` で場合分けする形は**判別可能なユニオン**と呼ばれます。`kind === 'ok'` を確かめないと `value` に触れられないので、失敗の処理を忘れるとコンパイルエラーになります。

`failed`(サーバーが失敗と答えた)と `unreachable`(答えが得られなかった)を分けているのもポイントです。後者では、処理が成功したかどうかが**分かりません**。

## 非同期の落とし穴と、その避け方

このファイルの本当の難しさは、**応答が、頼んだ順に、頼んだときの状況のまま返ってくるとは限らない**ことにあります。

### 古い応答を捨てる

ボブとの会話を開き、応答を待たずにキャロルとの会話に切り替えたとします。後からボブの履歴が届いたら、キャロルの画面に表示してはいけません。

[`client/src/chat/chat.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/chat.ts#L310-L342)(L310〜L342)

```ts
  // 会話を開く。履歴を取得する。
  private openConversation(partner: Profile): void {
    this.epoch++;
    const epoch = this.epoch;
    this.attempts.clear();
    this.update({ partner, history: 'loading', messages: [], outgoing: [], inputError: null });

    const controller = new AbortController();
    // 10秒のうちに、結果が届かない場合は、取得できなかったことを示し、要求を取り消す(WS-38)。
    const timer = setTimeout(() => {
      if (this.epoch !== epoch || this.state.history !== 'loading') return;
      this.update({ history: 'failed' });
      controller.abort();
    }, WAIT_MS);

    void this.deps.transport.readHistory(partner.id, controller.signal).then((result) => {
      clearTimeout(timer);
      // 替える前の要求の結果は、捨てる。
      if (this.epoch !== epoch) return;
      if (isSessionInvalid(result)) {
        this.sessionLost();
        return;
      }
      // 待ちが尽きた後の結果は、捨てる。
      if (this.state.history !== 'loading') return;
      if (result.kind !== 'ok') {
        this.update({ history: 'failed' });
        return;
      }
      for (const message of result.value) this.merge(message);
      this.update({ history: 'loaded' });
    });
  }
```

`epoch` は世代番号です。相手を替えるたびに増やし、要求を出した時点の番号を覚えておきます。応答が来たときに番号が変わっていれば、捨てます。

| 番号 | 進むとき | 捨てるもの |
|---|---|---|
| `op` | 画面の操作を始めた、画面が替わった | 前の操作の応答 |
| `epoch` | 会話の相手が替わった、ログイン状態を失った | 前の会話の履歴と送信の結果 |
| `attempts` | 同じメッセージを送り直した | 前の試行の**失敗** |

最後の `attempts` が捨てるのは失敗だけです。1回目の送信が遅れて成功したなら、送り直した後でも「成功」として扱うのが正しいからです。

### 10秒で諦める。ただし、取り消すとは限らない

| 操作 | 10秒後 |
|---|---|
| 履歴の取得、ログインなど | 失敗と表示し、要求を**取り消す**(`AbortController`) |
| メッセージの送信 | 失敗と表示するが、要求は**取り消さない** |

送信だけが違うのは、サーバーに届いているかもしれないからです。取り消しても、サーバー側の保管は止まりません。待ち続けて、後から成功の応答が来れば、表示を「送信済み」に直します。

### 同じメッセージが、3つの経路から来る

自分が送ったメッセージは、次の3つから届きます。順番は決まっていません。

1. 送信の応答(HTTP)
2. 配信(WebSocket)
3. 履歴の取得

[`client/src/chat/chat.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/chat.ts#L440-L465)(L440〜L465)

```ts
  // メッセージを合わせる(完了の応答、履歴、配信に、共通の手順)。
  private merge(message: Message): void {
    const partner = this.state.partner;
    // 開いている会話のものでないメッセージは、捨てる(WS-D5)。
    if (!partner || message.partnerId !== partner.id) return;

    let messages = this.state.messages;
    // 同じ位置のメッセージが、既にある場合は、加えない。ない場合は、位置の昇順の位置に加える。届いた順には、依らない(WS-12)。
    if (!messages.some((m) => m.position === message.position)) {
      const index = messages.findIndex((m) => m.position > message.position);
      messages =
        index === -1
          ? [...messages, message]
          : [...messages.slice(0, index), message, ...messages.slice(index)];
    }
    // 同じ送信の識別子の、完了を待っている送信は、取り除く(完了)。
    // 完了の応答と、同じメッセージの配信は、どちらが先に届いても、1つのメッセージになる(WS-11)。
    let outgoing = this.state.outgoing;
    if (message.sendId !== undefined && outgoing.some((o) => o.sendId === message.sendId)) {
      outgoing = outgoing.filter((o) => o.sendId !== message.sendId);
      this.attempts.delete(message.sendId);
    }
    if (messages !== this.state.messages || outgoing !== this.state.outgoing) {
      this.update({ messages, outgoing });
    }
  }
```

1つの `merge` に集約し、`position` で重複を除いて順に並べ、`sendId` で「送信中」の表示と突き合わせます。**どの順で何回届いても、同じ結果になる**。この性質があるから、届く順番を心配せずに済みます。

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
  failed --> [*]: 消す
  rejected --> [*]: 消す
  done --> [*]
```

`rejected`(本文が長すぎるなど)には「送り直す」がありません。同じ内容を送っても、また拒否されるだけだからです。

`sendId` は、送信ボタンを押したときに1度だけ作ります。送り直しでは同じものを使い、サーバーが重複を除きます([トランザクションと同時実行](../03-database/03-transactions.md#保証3-冪等性))。クライアントとサーバーが協力して、はじめて「ちょうど1回」に見える動作が実現します。

## サーバーとの重複は、最小限に

クライアントが持つ検証の写しは、本文の長さの上限だけです。長い文章を書き終えてから拒否されるのは不便なので、送る前に知らせます。

コメントに「正は、サーバーである」と明記されています。クライアントの検証は使い勝手のためのもので、安全のためのものではありません。開発者ツールを使えば、誰でも飛ばせるからです。
