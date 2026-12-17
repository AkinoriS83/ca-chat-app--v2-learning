# Vitest と Playwright

## Vitest: 状態と手順のテスト

対象は `client/src/chat/` と、文言・日時の関数です。画面の部品は対象にせず、E2E テストに任せています。

### 通信を、思い通りに操る

[`client/src/chat/chat.test.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/src/chat/chat.test.ts#L11-L19)(L11〜L19)

```ts
type Deferred<T> = { promise: Promise<T>; resolve: (value: T) => void };

function deferred<T>(): Deferred<T> {
  let resolve!: (value: T) => void;
  const promise = new Promise<T>((r) => {
    resolve = r;
  });
  return { promise, resolve };
}
```

`deferred` は「外から解決できる Promise」です。偽の通信は、呼ばれた記録と一緒にこれを保管します。すると、応答のタイミングをテストが自由に決められます。

```ts
// 説明用に組み立てた例。補助関数は chat.test.ts のもの
async function open(handle: string, partner: Profile) {
  chat.findPartner(handle);
  transport.lastOp('findPartner').result.resolve({ kind: 'ok', value: partner });
  await settle();
  return transport.lastHistory();          // 履歴の要求は出たが、応答はまだ
}
const bobHistory = await open('bob_02', BOB);
await open('carol_03', CAROL);             // 待たずに相手を替える
bobHistory.result.resolve({ kind: 'ok', value: [message(1)] });  // 古い応答が、いま届く
await settle();
expect(chat.getState().messages).toEqual([]);  // キャロルの画面に、ボブの履歴は出ない
```

「応答が前後する」という再現しにくい状況を、確実に作れます。[状態と手順の分離](../05-client/02-state-and-procedures.md#古い応答を捨てる) で見た世代番号は、こうしたテストに支えられています。

### 10秒を、一瞬で

`vi.useFakeTimers()` と `vi.advanceTimersByTimeAsync(10_000)` で、時計を進めます。サーバー側で `now` を差し替えたのと同じ考え方ですが、JavaScript ではテストの道具がグローバルなタイマーを置き換えてくれるので、コード側の準備が要りません。

### 環境は Node

設定は `environment: 'node'` です。ブラウザを模倣する jsdom を使っていません。`chat/` がブラウザに依存していないからこそ可能で、その分速く、模倣の不完全さに悩まされません。

もし `chat/` に `document` や `localStorage` を直接使うコードが紛れ込めば、テストが失敗して気付けます。**テスト環境の制約が、設計の規則を守る役目も果たしています。**

## Playwright: ブラウザを通した E2E テスト

本物のサーバーと本物の Chromium で、利用者の操作をそのまま再現します。

### テストごとに、専用のサーバー

[`e2e/tests/fixtures.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/e2e/tests/fixtures.ts#L76-L110)(L76〜L110)

```ts
  // eslint-disable-next-line no-empty-pattern
  app: async ({}, use) => {
    const guidanceDir = await mkdtemp(join(tmpdir(), 'guidance-'));
    const proc = spawn(
      SERVER_BIN,
      [
        ...['-addr', '127.0.0.1:0', '-db', ':memory:', '-static', STATIC_DIR],
        ...['-guidance-dir', guidanceDir, '-public-url', PUBLIC_URL],
      ],
      { stdio: ['ignore', 'pipe', 'pipe'] },
    );
    let output = '';
    proc.stdout.on('data', (chunk) => (output += chunk));
    proc.stderr.on('data', (chunk) => (output += chunk));
    let running = true;
    const exited = new Promise<void>((resolve) => {
      proc.on('exit', () => {
        running = false;
        resolve();
      });
    });
    const isRunning = () => running;
    const logs = () => output;

    try {
      const url = `http://${await waitForAddress(isRunning, logs)}`;
      await waitUntilReady(url, isRunning, logs);
      await use({ url, guidanceDir, logs });
    } finally {
      // テストごとの、使い捨てのサーバーであり、保管データも、メモリの中だけにある。後始末を待たずに、止める。
      proc.kill('SIGKILL');
      await exited;
      await rm(guidanceDir, { recursive: true, force: true });
    }
  },
```

Playwright の**フィクスチャ**は、テストが必要とするものを準備し、`use` に渡し、終わったら片付ける仕組みです。`app` を引数に書いたテストだけ、サーバーが起動します。

| 工夫 | 理由 |
|---|---|
| テストごとに新しいサーバーと、メモリ上の DB | ほかのテストのデータに影響されない。並行して動かせる |
| `-addr 127.0.0.1:0` で、OS に空きポートを選ばせる | テスト側で番号を選ぶと、並行するテストと衝突しうる |
| 実際のポートは、サーバーのログから読む | 選ばれた番号を知る手段 |

Go のサーバーが単独の実行ファイルで、SQLite を内蔵しているので、起動はごく短時間です。アーキテクチャと技術の選択が、テストの作りやすさに直結しています。

### ブラウザとタブを表す

| 表したいもの | Playwright では |
|---|---|
| 別々のブラウザ(別の人) | 別の `BrowserContext`。Cookie が独立している |
| 同じブラウザの別のタブ | 同じ `BrowserContext` の、別の `Page` |

[`e2e/tests/messaging.spec.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/e2e/tests/messaging.spec.ts#L27-L38)(L27〜L38)

```ts
test('WS-02: 相手が、会話を開いている間に送信すると、相手のタブに、操作なしに示される', async ({ browser, app, ui }) => {
  // 2つの別々のブラウザ。
  const alice = await ui.openConversation(await browser.newContext(), app, ALICE, BOB);
  const bob = await ui.openConversation(await browser.newContext(), app, BOB, ALICE);

  await ui.send(alice, 'アリスからボブへ');
  await ui.expectBodies(bob, ['アリスからボブへ']);

  await ui.send(bob, 'ボブからアリスへ');
  await ui.expectBodies(alice, ['アリスからボブへ', 'ボブからアリスへ']);
  await ui.expectBodies(bob, ['アリスからボブへ', 'ボブからアリスへ']);
});
```

2人の会話が、台本のように読めます。チャットのような**複数人が関わる**アプリでは、この機能が道具選びの決め手になりました。

### 要素の探し方

```ts
page.getByRole('button', { name: t.login, exact: true })
page.getByLabel(t.contact)
```

CSS クラスや ID ではなく、**利用者に見えるもの**で探します。見た目の変更に強く、ラベルが欠けていれば落ちるので、アクセシビリティの最低限の検査にもなります。

文言は、クライアントのコードを `import` せず、テスト側に書き写しています([`texts.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/e2e/tests/texts.ts))。重複ですが意図的です。同じ定義を使うと、文言が誤っていてもテストは「誤ったまま一致して」通ってしまうからです。

### 2つの言語で、全部動かす

[`e2e/playwright.config.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/e2e/playwright.config.ts#L21-L26)(L21〜L26)

```ts
  // 表示言語ごとの組。ブラウザの言語の設定(locale)で、表示言語を決める(ML-D1)。
  // すべてのテストを、2つの表示言語で実行する(仕様「受け入れ基準」)。組の名前は、tests/texts.ts の言語の値である。
  projects: [
    { name: 'ja', use: { ...devices['Desktop Chrome'], locale: 'ja-JP' } },
    { name: 'en', use: { ...devices['Desktop Chrome'], locale: 'en-US' } },
  ],
```

Playwright の `projects` で、同じテストをブラウザの言語設定 `ja-JP` と `en-US` の2通りで実行します。片方の言語でだけ壊れる不具合を、テストを増やさずに見つけられます。

### 不安定さとの付き合い方

- **`retries: 0`。** 失敗したら再実行して通す、ということをしない。不安定なテストを隠さず、原因を直す。
- **`forbidOnly: true`。** `test.only` の消し忘れがあれば失敗させる。
- **固定の待ち時間を使わない。** `expect(…).toBeVisible()` のような、条件が満たされるまで自動で待つ書き方を使う。
- **並行数は4まで。** 8にしたとき、メモリ 4 GB の端末で時間切れが起きた、という実測に基づく(設定ファイルのコメント)。ログインのたびに Argon2id が19 MiB 使うことも効いている。
- **コンテキストを、テストごとに閉じる。** 閉じないと、後のテストほど遅くなる。

配信のテストでは、WebSocket の接続が受け付けられるまで待つ補助関数([`streamAccepted`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/e2e/tests/fixtures.ts#L189-L201))を用意しています。「接続が確立する前に送られて、届かなかった」という不安定さの芽を、時間ではなく**出来事**を待つことで摘んでいます。

## E2E に、どこまで任せるか

E2E テストは、最も本物に近く、最も遅く、失敗の原因が最も絞りにくいテストです。このプロジェクトは、時間の経過、障害、競合を必要とする項目は E2E に割り当てず、内側のテストで確かめる方針です([ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0008-check-and-test-tools.md))。

E2E が受け持つのは、次のように**ブラウザを通さなければ分からない**ことです。

- `<script>` を含む本文が、本当に実行されないか。
- Cookie が、本当に別のタブへ引き継がれるか。
- 言語を替えても、入力中の文字が残るか。
