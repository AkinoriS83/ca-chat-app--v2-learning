# Docker と Compose

ファイル: [`Dockerfile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Dockerfile)、[`compose.yaml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/compose.yaml)、決定は [ADR-0009](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0009-dev-environment.md)

開発者の端末に必要なのは Docker、Make、Git、bash だけです。Go や Node.js を入れる必要はなく、ビルドも検査もテストもコンテナの中で行います。「自分の端末では動く」問題を避け、道具の版をリポジトリに記録できるのが利点です。

代償として、変更のたびにイメージをビルドする時間がかかり、エディターの補完には別の準備が要ります。ADR はこれも帰結として認めています。

## Dockerfile: マルチステージビルド

1つの Dockerfile に、目的の違う5つの段があります。

```mermaid
flowchart LR
  A["client-deps<br/>依存物の導入"] --> B["client-build<br/>vite build"]
  C["server-build<br/>go build"]
  B --> D["runtime<br/>実行用(scratch)"]
  C --> D
  B --> E["e2e<br/>Playwright"]
  C --> E
```

### ビルドの道具を、実行用に持ち込まない

[`Dockerfile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Dockerfile#L24-L32)(L24〜L32)

```dockerfile
# --- 実行用。実行ファイルと、配布物だけを置く。追加の実行環境は、要らない。
FROM scratch AS runtime
COPY --from=server-build /out/server /server
COPY --from=client-build /app/dist /dist
# 案内の置き場所。管理者でない利用者が、書き込めるようにする(ADR-0014)。
COPY --from=server-build --chown=65532:65532 /out/guidance /guidance
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/server"]
```

`scratch` は**空のイメージ**です。シェルも、パッケージ管理も、ライブラリもありません。入っているのは実行ファイルと配布物だけです。

- 小さい。
- 攻撃の足がかりが少ない。侵入されても、使える道具がない。
- `USER 65532:65532` で、管理者ではない利用者として動く。

これができるのは、`CGO_ENABLED=0` でビルドした Go の実行ファイルが外部のライブラリを必要としないからです。SQLite のドライバに C を使わないものを選んだ判断が、ここで生きています。

`docker compose exec app sh` のような調査はできなくなりますが、ログで足りるという割り切りです。

### キャッシュを効かせる順番

[`Dockerfile`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/Dockerfile#L4-L13)(L4〜L13)

```dockerfile
# --- クライアントの依存物。ロックファイルの通りに導入する。クライアントの検査も、この段で実行する。
FROM node:26.15.0-bookworm-slim AS client-deps
WORKDIR /app
COPY client/package.json client/package-lock.json client/.npmrc ./
RUN npm ci --no-audit --no-fund
COPY client/ ./

# --- クライアントのビルド。配布物を、/app/dist に作る。
FROM client-deps AS client-build
RUN npm run build
```

`package.json` とロックファイルだけを先にコピーして `npm ci` を実行し、ソースコードは後からコピーします。Docker は、変更のない段階までをキャッシュから再利用します。ソースを直しただけなら、時間のかかる依存物の導入は飛ばされます。

## compose.yaml

| サービス | 用途 | profile |
|---|---|---|
| `app`、`db` | 通常の起動 | なし |
| `go`、`gofmt`、`golangci-lint`、`go-arch-lint`、`client-check`、`external-refs`、`e2e`、`gitleaks`、`postgres-test` | 検査とテスト | `check` |
| `guidance` | 最新の案内を表示 | `tools` |

`profiles` を指定したサービスは、明示しない限り起動しません。1つのファイルに全部をまとめながら、`docker compose up` ではアプリと DB だけが動きます。

### 公開する範囲を、最小にする

[`compose.yaml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/compose.yaml#L41-L44)(L41〜L44)

```yaml
    ports:
      # 開発者の端末の、自分自身を指すアドレスにだけ、公開する。この指定を、変えない。
      # アドレスを省くと、端末の、すべてのネットワークに公開される(WS-D9、SEC-2)。
      - "127.0.0.1:8080:8080"
```

`"8080:8080"` と書くと、端末の**すべての**ネットワークインターフェイスに公開され、同じ Wi-Fi の他人からも届きます。Docker を使うときによくある落とし穴です。`127.0.0.1:` を付ければ、自分の端末からだけになります。

PostgreSQL には `ports` がありません。端末のポートには公開されず、接続するのは同じ Compose のコンテナだけです。

### 起動の順番

[`compose.yaml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/compose.yaml#L37-L40)(L37〜L40)

```yaml
    depends_on:
      # PostgreSQL が、接続を受け付けるまで、待つ。待つ処理を、アプリには、書かない。
      db:
        condition: service_healthy
```

`depends_on` だけでは「コンテナが起動した」ことしか保証しません。PostgreSQL は起動してから接続を受け付けるまで時間がかかるので、`healthcheck` と `condition: service_healthy` を組み合わせます。アプリ側に再接続のループを書かずに済んでいます。

### 秘密の渡し方

[`compose.yaml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/compose.yaml#L9-L13)(L9〜L13)

```yaml
# PostgreSQL のパスワード。リポジトリの外のファイルから、コンテナの /run/secrets/pg_password に渡す。
# 場所の指定がない場合は、理由を示して、失敗する。Compose は、どのサービスを動かす場合も、このファイルの全体を読む。
secrets:
  pg_password:
    file: ${CHAT_PG_PASSWORD_FILE:?環境ファイル(.env)に、CHAT_PG_PASSWORD_FILE(PostgreSQL のパスワードのファイルの場所)を、指定してください。手順は、README「端末を用意する」にあります}
```

`${変数:?メッセージ}` は、変数がなければメッセージを出して失敗する記法です。手順を忘れた人に、次に何をすべきかを伝えています。仕組みの全体は [情報を漏らさない](../04-security/05-information-hiding.md#秘密をリポジトリに入れない) で説明しました。

### テスト用の DB は、メモリの上に

`postgres-test` は、データの置き場に `tmpfs`(メモリ上のファイルシステム)を使います。速く、終われば跡形もなく消えます。普段使いの DB とは別のサービスなので、テストが手元のデータを壊すこともありません。

### 読み取り専用で渡す

検査のサービスは `./server:/src:ro` のように、ソースを読み取り専用で受け取ります。検査がコードを書き換える事故を防ぎます。ネットワークが要らないものには `network_mode: none` も付いています。

## 版を固定する

`golang:1.27.5-bookworm` のように、すべてのイメージに具体的な版を指定しています。`latest` は、ある日突然中身が変わるので使いません。

## よく使う操作

```sh
docker compose up --build -d           # ビルドして起動
docker compose logs -f app             # ログを追う
docker compose exec db psql -U chat -d chat   # DB を直接のぞく
docker compose down                    # 停止(データは残る)
docker volume rm ca-chat-app-v2_chat-pgdata   # データを消す(停止した後に)
```

`psql` で `\d messages` や `SELECT * FROM sessions;` を実行すると、[スキーマ](../03-database/02-schema-and-sql.md) の説明を実物で確かめられます。パスワードやトークンの列に、変換後の値しかないことも見てみてください。
