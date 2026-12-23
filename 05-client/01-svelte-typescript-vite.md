# Svelte・TypeScript・Vite

ディレクトリ: [`client/`](https://github.com/AkinoriS83/ca-chat-app-v2/tree/v0.1.1/client)、決定は [ADR-0004](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/docs/adr/0004-client.md)

## 構成

1つのページからなるアプリ(SPA)です。ビルドすると静的なファイルになり、Go のサーバーが同じオリジンで配ります。

| 道具 | 版 | 役割 |
|---|---|---|
| Svelte | 5.60 | 画面の部品 |
| TypeScript | 6.0 | 型 |
| Vite | 8.4 | ビルド |
| Vitest | 5.1 | 自動テスト |
| svelte-check、ESLint | 4.7、10.16 | 型の検査、静的検査 |

`dependencies` はなく、すべて `devDependencies` です。Svelte はビルド時に JavaScript へ変換され、必要な実行時のコードだけが配布物にまとめられます。ルーター、状態管理、UI 部品、HTTP クライアントのライブラリは使っていません。

## なぜ Svelte か

開発者の条件は「技術者コミュニティの評価を中心に、拡張性とパフォーマンスに優れるもの」でした。ADR は2つの調査の数値を表にし、**利用の多さ**ではなく**使った人の評価**を重く見て Svelte を選んでいます。React は第2候補です。

結論よりも、判断の仕方が参考になります。何を重視するかを先に決め、根拠の数値とその確かめ方、確かめられなかったことまで書き残しているので、条件が変わったときに見直せます。

SvelteKit(サーバー側の描画や経路を備えた上位のフレームワーク)を使わないのは、サーバーが Go で、その機能が要らないからです。

## Svelte 5 の読み方

`.svelte` ファイルは、スクリプト・マークアップ・スタイルを1つにまとめたものです。

[`client/src/ui/Composer.svelte`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/ui/Composer.svelte#L1-L34)(L1〜L34)

```svelte
<script lang="ts">
  // 入力。改行は、Enter キーで入れ、送信は、ボタンで行う。
  import type { ChatState } from '../chat/types';
  import type { Texts } from './texts';

  let {
    t,
    inputError,
    onsend,
    oninput,
  }: {
    t: Texts;
    inputError: ChatState['inputError'];
    // 受け付けた場合(入力欄を、空にしてよい場合)に、true を返す。
    onsend: (body: string) => boolean;
    oninput: () => void;
  } = $props();

  let body = $state('');

  function submit(event: SubmitEvent) {
    event.preventDefault();
    // 受け付けられなかった場合は、入力欄の内容を、残す。
    if (onsend(body)) body = '';
  }
</script>

<form onsubmit={submit} aria-label={t.composer.label}>
  <textarea aria-label={t.composer.body} rows="3" bind:value={body} {oninput}></textarea>
  {#if inputError === 'body_too_long'}
    <p role="alert">{t.conversation.reject.body_too_long}</p>
  {/if}
  <button type="submit">{t.composer.submit}</button>
</form>
```

| 書き方 | 意味 |
|---|---|
| `$props()` | 親から受け取る値。TypeScript の型を付けられる |
| `$state('')` | 変わると画面が更新される変数 |
| `$derived(…)` | ほかの状態から計算される値。元が変わると自動で再計算 |
| `$effect(() => …)` | 状態の変化に応じて副作用を起こす。戻り値の関数は後始末 |
| `bind:value={body}` | 入力欄と変数を双方向に結び付ける |
| `onsubmit={submit}` | イベントの処理 |
| `{#if …}`、`{#each … as x (key)}`、`{#key …}` | 条件、繰り返し、作り直し |

`$` で始まるものは **runes** と呼ばれる、Svelte 5 の書き方です。以前の版の `export let` や `$:` とは違います。古い記事や AI の生成するコードには旧い書き方が混じるので、[`svelte.config.js`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/svelte.config.js) で `runes: true` を指定し、旧い書き方をエラーにしています。

### 状態と結び付ける

アプリの状態は、Svelte の外にある `Chat` クラスが持ちます。それを画面につなぐのが次の箇所です。

[`client/src/ui/App.svelte`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/ui/App.svelte#L24-L43)(L24〜L43)

```svelte
  // 状態は、変わるたびに、新しい値として受け取る。
  let view: ChatState = $state.raw(untrack(() => chat.getState()));
  $effect(() => {
    const unsubscribe = chat.subscribe((next) => {
      view = next;
    });
    view = chat.getState();
    return unsubscribe;
  });

  // 表示言語。替わると、文言だけを描き直す。部品は、作り直さない(ADR-0017)。
  let language: Language = $state(untrack(() => displayLanguage.get()));
  $effect(() => {
    const unsubscribe = displayLanguage.subscribe((next) => {
      language = next;
    });
    language = displayLanguage.get();
    return unsubscribe;
  });
  const t = $derived(textsByLanguage[language]);
```

- `$state.raw` は、値を丸ごと差し替えたときだけ反応する状態。`Chat` は変更のたびに新しいオブジェクトを渡すので、中まで監視する必要がない。
- `$effect` の戻り値に購読の解除を返している。部品が消えるときに実行される。
- `untrack` は「初期値として1度読むだけで、変化は追わない」という明示。

### `{#key}` の使いどころ

```svelte
{#key view.partner.id}
  <Composer … />
{/key}
```

会話の相手が替わると、入力欄を**作り直します**。これがないと、ボブ宛ての書きかけの文章が、キャロルとの会話の入力欄に残ってしまいます。誤送信につながる、小さいけれど重要な配慮です。

## アクセシビリティ

追加の道具なしで、基本が守られています。

- 入力欄には `<label>` か `aria-label` が付いている。
- エラーは `role="alert"` で、読み上げソフトに伝わる。
- 自分のメッセージは、位置と色だけでなく、送信者名でも区別できる。
- 言語の選択ボタンは `aria-pressed` で状態を示し、それぞれに `lang` を付けている。
- 一覧の中の、開いている会話は `aria-current` で示す。
- 相手がオンラインかどうかは、**文言**で示す。印は添えるだけで、塗りつぶした円と空の輪という形でも見分けられる。色だけに頼らない。

「何を読み上げさせるか」も設計のうちです。

| 出来事 | 扱い |
|---|---|
| 接続が切れた、戻った | `role="status"` の領域で知らせる。画面の上では、切断の表示が消えることが「戻った」の表示なので、戻ったことは、画面には見えない文言を置いて、読み上げにだけ伝える |
| 相手のオンライン・オフラインが変わった | 知らせの領域にしない。今の状態は文言として読めるが、変わるたびに読み上げさせることはしない |

`role="status"` の領域は、チャットの画面にいる間ずっと置いておき、中身だけを替えています。領域を中身と同時に加えると、読み上げる道具に伝わらないことがあるためです([`App.svelte`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/ui/App.svelte#L108-L118) のコメント)。

E2E テストが `getByRole` や `getByLabel` で要素を探すので、これらが欠けるとテストも書けません。**アクセシビリティとテストのしやすさは、同じ方向を向いています。**

## TypeScript の設定

[`client/tsconfig.json`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/tsconfig.json#L1-L16)(L1〜L16)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": ["svelte", "vite/client"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src/**/*.ts", "src/**/*.svelte", "vite.config.ts"]
}
```

- `strict`: 厳しい検査をまとめて有効にする。
- `noUncheckedIndexedAccess`: `array[0]` の型を `T | undefined` にする。空の配列への配慮を忘れられなくなる。
- `noEmit`: 変換は Vite が行うので、TypeScript は検査だけをする。

### 外から来た値を信じない

`fetch` で受け取った JSON は、型が付いていても中身の保証がありません。`as Message` と書けば、検査を黙らせるだけです。このプロジェクトは、実行時に形を確かめる関数(型ガード)を書いています。

[`client/src/api/transport.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/src/api/transport.ts#L27-L54)(L27〜L54)

```ts
function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null;
}

function isProfile(value: unknown): value is Profile {
  return (
    isRecord(value) &&
    typeof value.id === 'string' &&
    typeof value.handle === 'string' &&
    typeof value.displayName === 'string'
  );
}

function isSession(value: unknown): value is Session {
  return isRecord(value) && typeof value.mark === 'string' && isProfile(value.me);
}

function isMessage(value: unknown): value is Message {
  return (
    isRecord(value) &&
    typeof value.partnerId === 'string' &&
    typeof value.position === 'number' &&
    typeof value.senderId === 'string' &&
    typeof value.body === 'string' &&
    typeof value.sentAt === 'string' &&
    (value.sendId === undefined || typeof value.sendId === 'string')
  );
}
```

`value is Message` という戻り値の型により、`true` を返した後は TypeScript もその型として扱います。サーバーとクライアントの言語が違い、型を共有できないことへの現実的な対処です。

## Vite と依存物の固定

[`client/vite.config.ts`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/client/vite.config.ts#L1-L11)(L1〜L11)

```ts
import { svelte } from '@sveltejs/vite-plugin-svelte';
import { defineConfig } from 'vitest/config';

// 配布物は、すべてを、ビルドの時点でまとめる。実行時に、外部から取得しない(WS-28)。
export default defineConfig({
  plugins: [svelte()],
  test: {
    include: ['src/**/*.test.ts'],
    environment: 'node',
  },
});
```

Vite の設定とテストの設定が1つのファイルで済むのは、Vitest が Vite の仕組みを使っているためです。

依存物の版は、`.npmrc` の `save-exact=true` と `package-lock.json` で完全に固定されます。`^5.0.0` のような範囲指定を使わないので、知らないうちに版が上がることはありません。ビルドには `npm ci` を使い、ロックファイルと食い違えば失敗します。
