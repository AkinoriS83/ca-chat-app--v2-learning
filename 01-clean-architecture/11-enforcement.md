# 11. 構造を機械で守る

構造は、放っておくと崩れます。締め切りの前の近道が1つ、また1つと増え、気付いたときには層の名前だけが残っている。人のレビューだけで防ぐのは困難です。

このプロジェクトは、守れる規則はすべて機械に任せ、**機械に任せられないものを明文化**しています。この章の出力例は、すべて写しのコードで実際に動かしたものです。

## 4段構えの防御

| 段 | 道具 | 防ぐもの |
|---|---|---|
| 1 | Go のコンパイラ | 循環する依存、契約の実装漏れ、SQL の連結 |
| 2 | go-arch-lint | 層の規則に反する `import`、割り当てのないパッケージ、一部の注入 |
| 3 | golangci-lint の depguard | 標準ライブラリなど、層ごとに禁じた `import` |
| 4 | レビュー | 上の3つが見つけられないもの |

## 1段目: コンパイラ

Go は、パッケージの循環依存を許しません。ユースケースがドメインに依存している以上、ドメインからユースケースへの `import` は、規則以前にコンパイルできません。

```console
$ go build ./...
package …/server/cmd/server
	imports …/internal/adapter/argon2hasher from main.go
	imports …/internal/domain from argon2hasher.go
	imports …/internal/usecase from shortcut.go
	imports …/internal/domain from common.go: import cycle not allowed
```

契約の実装漏れも見つかります。`memratelimit` から `Purge` を消すと、`var _ outport.RateLimiter = (*Limiter)(nil)` の行がエラーになります。

```console
memratelimit.go:23:29: cannot use (*Limiter)(nil) (value of type *Limiter) as outport.RateLimiter value
  in variable declaration: *Limiter does not implement outport.RateLimiter (missing method Purge)
```

この1行がないと、エラーは遠く離れた `main.go` で出ます。実装した場所で、すぐに気付くための工夫です。

## 2段目: go-arch-lint

層の規則を YAML で宣言します。

[`server/.go-arch-lint.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.0/server/.go-arch-lint.yml#L6-L26)(L6〜L26)

```yaml
version: 3
workdir: .
allow:
  depOnAnyVendor: false
components:
  domain:       { in: internal/domain/** }
  inport:       { in: internal/usecase/inport/** }
  outport:      { in: internal/usecase/outport/** }
  usecase:      { in: internal/usecase }
  httpapi:      { in: internal/adapter/httpapi/** }
  interval:     { in: internal/adapter/interval/** }
  # 保管のアダプターと、問い合わせを発行する口は、別の部品として割り当てる(ADR-0011、ADR-0016)。
  # アダプターの範囲は、下位のパッケージを含まない。2つのドライバを使えるのは、口だけである。
  sqlstore:     { in: internal/adapter/sqlstore }
  sqldb:        { in: internal/adapter/sqlstore/sqldb/** }
  argon2hasher: { in: internal/adapter/argon2hasher/** }
  fileguidance: { in: internal/adapter/fileguidance/** }
  memratelimit: { in: internal/adapter/memratelimit/** }
  slogevents:   { in: internal/adapter/slogevents/** }
  memdelivery:  { in: internal/adapter/memdelivery/** }
  main:         { in: cmd/server/** }
```

### 実験1: ハンドラーから出力ポートを直接呼ぶ

[2章](02-layers.md#追加ルール-飛ばし禁止) の近道を実際に書いてみます。`go build` も `go vet` も通りますが、構造の検査が止めます。

```console
$ go-arch-lint check --project-path .
Component httpapi shouldn't depend on …/server/internal/domain in …/httpapi/shortcut.go:6
Component httpapi shouldn't depend on …/server/internal/usecase/outport in …/httpapi/shortcut.go:7

total notices: 2
```

### 実験2: 出力側から入力ポートを使う / 割り当てのないパッケージを作る

```console
Component memdelivery shouldn't depend on …/server/internal/usecase/inport in …/memdelivery/shortcut.go:3
File /internal/shared/shared.go not attached to any component in archfile
```

2行目が重要です。`internal/shared` や `internal/utils` のような「どの層でもないパッケージ」は、規則の抜け穴になりがちです。新しいパッケージを作ったら必ず層を割り当てる。既定を**禁止**にしておくのが肝心です。

## 3段目: depguard

go-arch-lint は標準ライブラリの `import` を制限できません。実際、ユースケースに `net/http` を書いても「OK - No warnings found」になります。そこを golangci-lint の depguard が補います。

[`server/.golangci.yml`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.0/server/.golangci.yml#L14-L31)(L14〜L31)

```yaml
        business-rules:
          list-mode: lax
          files:
            - "**/internal/domain/**"
            - "**/internal/usecase/**"
          deny:
            - pkg: net/http
              desc: 通信に関わる標準ライブラリは、アダプターと、組み立てだけが使える(ADR-0003)
        # 保管に関わる標準ライブラリ(下位のパッケージを含む)は、問い合わせを発行する口だけが import できる(ADR-0011)。
        # 組み立てと、保管のアダプターの本体、テストのファイルも、import できない。
        query-port:
          list-mode: lax
          files:
            - $all
            - "!**/internal/adapter/sqlstore/sqldb/**"
          deny:
            - pkg: database/sql
              desc: 保管に関わる標準ライブラリは、問い合わせを発行する口(sqldb)だけが使える(ADR-0011)
```

```console
$ golangci-lint run ./...
internal/adapter/sqlstore/shortcut.go:3:8: import 'database/sql' is not allowed from list 'query-port':
  保管に関わる標準ライブラリは、問い合わせを発行する口(sqldb)だけが使える(ADR-0011) (depguard)
internal/usecase/shortcut.go:3:8: import 'net/http' is not allowed from list 'business-rules':
  通信に関わる標準ライブラリは、アダプターと、組み立てだけが使える(ADR-0003) (depguard)
```

メッセージに**理由と ADR の番号**を書いている点は、すぐに真似できる工夫です。止められた人(や AI)が、なぜ駄目なのか、どうすればよいのかをその場で知れます。

## 検査が届かない場所

ここが最も大事な節です。検査を信じすぎると、抜け道を見落とします。

### import のない依存

Go では、`import` せずにインターフェイスを満たせます。そこで、次の抜け道が成り立ちます。

1. ハンドラーのパッケージに、独自のインターフェイスを定義する。
2. 出力側アダプターが、たまたまそれを満たす。
3. 組み立てが、アダプターをハンドラーに渡す。

どのパッケージも、禁じられた `import` をしていません。しかしハンドラーはユースケースを飛ばして、アダプターに到達しています。

go-arch-lint には、関数に渡す値の型を追う検査(deepScan)があり、一部は見つけてくれます。どこまで届くのかを、渡し方を変えて試しました。

| 組み立てでの渡し方 | 検出 |
|---|---|
| `httpapi.UsePinger(memratelimit.NewDirect())`(パッケージの関数に、具体的な型のまま) | **される** |
| `httpapi.UsePinger(d)`(具体的な型の変数を経由) | **される** |
| `handler.UsePinger(d)`(**メソッド**に渡す) | されない |
| `httpapi.Config{P: memratelimit.NewDirect()}`(**構造体のフィールド**に入れる) | されない |
| `var d httpapi.Pinger = …; httpapi.UsePinger(d)`(インターフェイス型の変数を経由) | されない |

(go-arch-lint 1.19.3 で確認。`Pinger` と `UsePinger` は実験のために加えたものです)

4行目に注意してください。このプロジェクトのハンドラーは、まさに `Config` 構造体で部品を受け取っています。したがって、**実際に近道を書くとしたら最も自然な形が、検査をすり抜けます**。防いでいるのは「ハンドラーのパッケージに、呼ぶ口のインターフェイスを定義しない」という規律とレビューです。

この結果は、プロジェクトのアーキテクチャ概要にも反映されました(2026-12-17、[コミット `a226c65`](https://github.com/AkinoriS83/ca-chat-app-v2/commit/a226c65)。この資料が基準にする `v0.1.0` は、この変更を含みます)。検査が止めない渡し方と、「`Config` の呼ぶ口は、すべて入力ポートの型である」という確認項目が書き加えられています。死角そのものは残っているので、**見つけた死角を、レビューの項目に変えた**ことになります。

### レビューで確かめる事項を、一覧にする

機械で守れない規則は、[アーキテクチャ概要](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.0/docs/architecture.md) の「レビューで確かめる事項」に表としてまとめられています。抜粋します。

| 事項 | なぜ機械で守れないか |
|---|---|
| 出力側アダプターが、規則による判定をしない | `import` は許されている。呼び方の問題である |
| `Restore…` を、保管からの再現以外で使わない | 公開された関数の、使う場所は制限できない |
| 組み立てに処理を書かない | すべての `import` が許されている |
| 出力ポートの約束(コメント)を、アダプターが満たす | 約束は自然言語で書かれている |
| ハンドラーが、資格を Cookie のほかに入れない | 値の流れの問題である |

「レビューで気を付ける」ではなく「レビューで**この項目を**確かめる」。一覧があるだけで、レビューの質は変わります。

## 検査を検査する

設定を書いただけでは、検査が効いている保証はありません。パスの指定を1文字誤れば、何も検査しない設定ができあがり、しかも常に成功します。

このプロジェクトは「違反を含むコードに対して検査が失敗することを、一度確かめる」ことを受け入れ基準にしています(WS-34)。一時的に違反を書き、落ちることを見届けてから消します。上の実験も、それと同じ手順です。

自分のプロジェクトに検査を入れるときも、**最初に一度、わざと落としてください**。

## AI にコードを書かせる場合

このプロジェクトの仮説は、AI に構造を守らせるうえで機械的な検査が鍵になると考えています。理由は単純です。

- 「層を守ってください」という指示は、忘れられることがある。
- 検査の失敗は、無視できない。しかもエラーの文面が、そのまま修正の指示になる。

興味深いことに、これまでの3つのスライスで、構造の検査が検出した違反は**0件**と記録されています([完了時の記録](https://github.com/AkinoriS83/ca-chat-app-v2/blob/v0.1.0/docs/completion-records.md))。検査が無駄だったとも、検査や文書があったから守られたとも読めます。記録は、どちらとも断定していません。

## まとめ

- 既定を禁止にし、許すものだけを列挙する。
- 失敗のメッセージに、理由と、参照すべき文書を書く。
- 検査が届かない場所を知り、レビュー項目として明文化する。
- 検査は、わざと落として確かめる。

次は、これだけの仕組みに見合う価値があったのかを考えます。→ [12. コストと教訓](12-tradeoffs.md)
