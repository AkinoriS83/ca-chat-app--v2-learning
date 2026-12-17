# Make と静的検査

ファイル: [`Makefile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Makefile)、[`.golangci.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/.golangci.yml)、[`eslint.config.js`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/eslint.config.js)、決定は [ADR-0008](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0008-check-and-test-tools.md)

## 入口は、1つにする

```sh
make check
```

これだけで、すべての検査とテストが順に動きます。端末でも CI でも同じ命令です。「CI だけで落ちる」「端末だけで通る」を減らす、単純で効果の高い工夫です。

[`Makefile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Makefile#L10-L24)(L10〜L24)

```makefile
COMPOSE := docker compose
ONCE    := $(COMPOSE) --profile check run --rm
BUILD   := $(COMPOSE) --profile check build

# ターゲットは、すべて、ファイルを作らない。ビルドの省略は、Docker のキャッシュに任せる。
.PHONY: check secrets lockfiles server-lint server-test client-check build external-refs e2e guidance
# 並行の実行(-j)を指定されても、順を変えない。
.NOTPARALLEL:

check: secrets lockfiles server-lint server-test client-check build external-refs e2e

# 秘密を含めないことの確認(WS-29)。リポジトリの履歴と、作業中のファイルを検査する。
secrets:
	$(ONCE) gitleaks git --no-banner --redact .
	$(ONCE) gitleaks dir --no-banner --redact .
```

| 記法 | 意味 |
|---|---|
| `:=` | その場で評価する変数 |
| `.PHONY` | ファイル名ではなく命令の名前である、という宣言。`build` という名前のファイルがあっても動く |
| `.NOTPARALLEL` | `make -j` を指定されても、順番を変えない |
| `check: secrets lockfiles …` | 依存。左から順に実行し、1つでも失敗したら止まる |
| `$$?` | シェルの `$?`。Make が `$` を解釈するので、2つ重ねる |

順番も考えられています。軽いもの(秘密の検査、ロックファイル、静的検査)を先に、時間のかかるもの(ビルド、E2E)を後に置き、失敗に早く気付けるようにしています。

### 後始末は、失敗しても行う

[`Makefile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Makefile#L38-L43)(L38〜L43)

```makefile
# サーバー: 自動テスト。保管のアダプターのテストは、同じテストを、SQLite と、PostgreSQL の、両方に対して行う(ADR-0011、ADR-0016)。
# テストのための PostgreSQL(postgres-test)は、go のサービスが、起動を待つ。終わった後に、成否に依らず、止めて、消す。
server-test:
	$(ONCE) go go test -race ./...; status=$$?; \
	$(COMPOSE) --profile check rm --stop --force --volumes postgres-test; \
	exit $$status
```

テストの終了コードを変数に取っておき、DB を片付けてから、その値で終わります。`;` でつないでいるので、テストが失敗しても後始末は必ず動きます。単純に次の行へ書くと、失敗した時点で Make が止まり、コンテナが残ります。

## 検査の一覧

| 道具 | 対象 | 見つけるもの |
|---|---|---|
| gitleaks | リポジトリ全体と履歴 | コミットされた秘密 |
| gofmt | Go | 書式の乱れ |
| golangci-lint | Go | 未確認のエラー、無駄なコード、疑わしい書き方、禁止した `import` |
| go-arch-lint | Go | 層の規則への違反 |
| `go test -race` | Go | 不具合とデータ競合 |
| svelte-check | TypeScript、Svelte | 型の誤り、訳し漏れ |
| ESLint | TypeScript、Svelte | 疑わしい書き方、`{@html}` の使用 |
| check-external-refs.sh | ビルド結果 | 外部への参照 |

go-arch-lint と depguard の詳細は [構造を機械で守る](../01-clean-architecture/11-enforcement.md) にあります。

## golangci-lint

多数の検査を1つの命令で動かす道具です。`default: standard` は、次の標準の組を有効にします。

| 検査 | 見つけるもの |
|---|---|
| errcheck | 無視されたエラー |
| govet | `Printf` の書式の誤りなど、疑わしい構文 |
| ineffassign | 使われない代入 |
| staticcheck | 幅広い誤りと、非推奨の機能 |
| unused | 使われていないコード |

これに depguard を加えています。

コードの中の `_ = conn.CloseNow()` のような書き方は、errcheck への返答です。「エラーを見落とした」のではなく「**意図して無視した**」と示しています。

## gofmt

Go の書式は、言語に付属の `gofmt` が決めます。設定項目がほとんどないので、書式の好みを議論する余地がありません。検査では `gofmt -l` で、書式が違うファイルの一覧を出し、1つでもあれば失敗にします。

一方クライアントには、Prettier のような整形の道具を入れていません。「書式の揺れがレビューの妨げになった時点で加える」とされています。必要になるまで加えない方針は、道具にも及んでいます。

## ESLint

[`client/eslint.config.js`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/client/eslint.config.js#L22-L27)(L22〜L27)

```js
  {
    rules: {
      // 利用者が入力した内容と、表示名を、HTML として埋め込まない(WS-23、ADR-0004)。
      'svelte/no-at-html-tags': 'error',
    },
  },
```

推奨の規則に加えて、`{@html}` を禁じています。規則を足した**理由**がコメントにあるのがよい習慣です。理由のない規則は、邪魔になったときに簡単に消されてしまいます。

`npm run lint` は `--max-warnings 0` を付けて実行します。警告を許すと、増え続けて誰も見なくなるためです。svelte-check の `--fail-on-warnings` も同じ考えです。

## 道具を選ぶ基準

ADR-0008 から読み取れる判断の基準を挙げます。

- **設定が、決めた規則と同じ形をしているか。** go-arch-lint の設定は、層の表とそのまま対応する。depguard 単独でも書けたが、対応が読み取りにくい。
- **ライセンスが問題にならないか。** golangci-lint は GPL-3.0 だが、実行するだけで成果物には含まれない。
- **既定のまま使えるか。** 設定が少ないほど、維持の手間も少ない。
- **検査が本当に効いているか。** 違反を書いて、落ちることを一度確かめる。
