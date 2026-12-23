# GitHub Actions による CI

ファイル: [`.github/workflows/check.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/check.yml)

プルリクエストのたびに、端末と同じ `make check` を実行します。

## 薄い CI

[`.github/workflows/check.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/check.yml#L52-L65)(L52〜L65)

```yaml
      # テストのための PostgreSQL のパスワード。実行のたびに、乱数から作り、実行ごとの、一時的な場所に置く。
      # 値は、この実行の中だけで使い、リポジトリにも、ログにも、残さない。
      - name: パスワードのファイルと、環境ファイルを作る
        run: |
          sh scripts/new-pg-password.sh "$RUNNER_TEMP/ca-chat-app-v2/pg-password"
          echo "CHAT_PG_PASSWORD_FILE=$RUNNER_TEMP/ca-chat-app-v2/pg-password" > .env

      - name: 検査とテスト(make check)
        if: steps.changes.outputs.docs_only != 'true'
        run: make check

      - name: 秘密を含めないことの確認だけ(make secrets。変更が、文書だけの場合)
        if: steps.changes.outputs.docs_only == 'true'
        run: make secrets
```

検査の内容は、ここには1行も書かれていません。Makefile と `compose.yaml` にすべてあり、CI はそれを呼ぶだけです。

- CI でしか再現できない失敗が減る。
- 別の CI サービスへ移るのも簡単。
- 検査を変えるとき、直す場所が1つで済む。

Go や Node.js を準備する `setup-go` や `setup-node` もありません。道具はコンテナの中にあるので、Docker さえあれば動きます。

## 安全のための設定

[`.github/workflows/check.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/check.yml#L16-L23)(L16〜L23)

```yaml
# リポジトリの内容を、読むだけである。
permissions:
  contents: read

# 同じプルリクエストに、新しいコミットが来たら、古い実行を、取り消す。
concurrency:
  group: check-${{ github.ref }}
  cancel-in-progress: true
```

[`.github/workflows/check.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/check.yml#L30-L36)(L30〜L36)

```yaml
      # アクションの版は、コミットで固定する(v7.0.1)。
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1
        with:
          # 秘密を含めないことの確認(make secrets)が、リポジトリの履歴を検査するため、すべての履歴を取得する。
          fetch-depth: 0
          # 取得に使う認証情報を、作業の場所に残さない。
          persist-credentials: false
```

| 設定 | 理由 |
|---|---|
| `permissions: contents: read` | 既定より権限を絞る。仮にワークフローの中で悪意のあるコードが動いても、リポジトリを書き換えられない |
| `uses: actions/checkout@3d3c42e…` | タグ(`v7`)ではなく**コミットのハッシュ**で固定する。タグは後から別のコミットに付け替えられるため |
| `persist-credentials: false` | 取得に使ったトークンを、作業場所に残さない |
| `concurrency` と `cancel-in-progress` | 新しいコミットが来たら、古い実行を止める。時間と費用の節約 |
| `timeout-minutes: 30` | 止まらなくなった実行を打ち切る |

`fetch-depth: 0` は、全履歴を取得する指定です。gitleaks が過去のコミットも検査するために必要です。既定では最新の1件しか取得されず、**検査が静かに骨抜きになります**。

## 文書だけの変更では、検査を絞る

`.md` だけを変えたプルリクエストで E2E テストまで動かすのは無駄です。ただし、素直な方法には罠があります。

| 方法 | 問題 |
|---|---|
| `on.pull_request.paths-ignore: ['**.md']` | ジョブ自体が動かず、「必須の確認」が**永遠に待機中**になり、マージできない |
| **ジョブは動かし、中で分岐する**(採用) | 常に結果が出るので、必須の確認を満たせる |

[`.github/workflows/check.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/check.yml#L38-L50)(L38〜L50)

```yaml
      # 変更が、文書(.md)だけかどうかを、判定する。HEAD は、マージ先に、プルリクエストを重ねたコミットであり、
      # その1つ目の親(HEAD^1)が、マージ先である。この2つの差が、プルリクエストの変更に当たる。
      # 判定に失敗した場合は、このジョブが、失敗で終わる(検査を、実行せずに通さない)。
      - name: 変更が、文書だけかどうかを判定する
        id: changes
        run: |
          files=$(git diff --name-only HEAD^1 HEAD)
          echo "$files"
          if [ -n "$files" ] && ! echo "$files" | grep -qv '\.md$'; then
            echo "docs_only=true" >> "$GITHUB_OUTPUT"
          else
            echo "docs_only=false" >> "$GITHUB_OUTPUT"
          fi
```

文書だけの場合も、秘密の検査は省きません。パスワードを貼り付けてしまう事故は、文書でも起きるからです。

判定の書き方も安全側です。変更の一覧が空なら「文書だけ」とは見なさず、全部を実行します。判定そのものに失敗したら、ジョブが失敗します。「分からないときは、検査する」のが原則です。

## CI のための秘密

テスト用の PostgreSQL にもパスワードが要ります。リポジトリの Secrets に登録するのではなく、**実行のたびに乱数から作ります**。その実行の中だけで使い捨てるので、管理するものが増えません。端末と同じスクリプト(`new-pg-password.sh`)を使うため、手順の検証にもなります。

## 必須の確認にする

ワークフローが失敗しても、それだけではマージを止められません。GitHub のリポジトリ設定で、`main` に対する規則(Rulesets など)を作り、`check` を必須に指定する必要があります。この設定はリポジトリのファイルには現れないので、README に手順が書かれています。

## CI ではないワークフロー

`.github/workflows/` には、あと2つのファイルがあります。[`relay.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/relay.yml) と [`relay-section.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.1/.github/workflows/relay-section.yml) です。検査ではなく、AI による開発の工程を GitHub Actions の上で順につなぐためのもので、中身は [機能スライスと AI との協働](../08-development-process/02-slices-and-ai.md#工程を-github-actions-の上でつなぐ) で扱います。

ここで見ておきたいのは、`check.yml` との**分け方**です。

| | `check.yml` | `relay.yml` |
|---|---|---|
| 起こるきっかけ | プルリクエスト(誰でも送れる) | 手動(`workflow_dispatch`)。リポジトリに書き込める人だけ |
| 秘密 | 使わない | AI の資格を使う |
| 権限 | `contents: read` だけ | 全体は `permissions: {}`。ジョブごとに要る分だけを与え、ブランチへ書き込む |

プルリクエストは外部の人も送れるので、そこで動くワークフローには秘密も書き込みの権限も持たせない。権限が要る仕事は、起こせる人が限られた別のワークフローに分ける。1つのファイルに条件分岐で同居させるより、取り違えにくい分け方です。
