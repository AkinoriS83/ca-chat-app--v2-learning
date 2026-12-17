# パスワードの保管

ファイル: [`argon2hasher/argon2hasher.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/argon2hasher/argon2hasher.go)、決定は [ADR-0012](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/docs/adr/0012-secret-hashing.md)

## 前提: DB は漏れるものとして考える

パスワードを保管する目的は「あとで照合すること」だけで、元の値を知る必要はありません。だから、元に戻せない形に変換して保管します。

SHA-256 のような普通のハッシュ関数では足りません。**速すぎる**からです。DB を手に入れた攻撃者は、候補のパスワードを片端からハッシュして比べます。GPU を使えば、毎秒何十億通りも試せてしまいます。

そこで、わざと時間とメモリを使う**パスワード専用の関数**を使います。

## Argon2id

| 項目 | 値 | 意味 |
|---|---|---|
| メモリ | 19 MiB | 1回の計算に必要なメモリ。GPU での大量並列を難しくする |
| 繰り返し | 2 | 計算量 |
| 並列度 | 1 | |
| ソルト | 16バイトの乱数 | 利用者ごとに変える |
| 出力 | 32バイト | |

値は、OWASP の Password Storage Cheat Sheet が最小構成として最初に挙げるものです(ADR-0012 が 2026-12-13 に確認)。「自分で決めない」ことが、暗号では大切な姿勢です。

### 検討した代替案

| 案 | 採らなかった理由 |
|---|---|
| bcrypt | 入力が72バイトまで。このアプリは128文字まで受け付ける |
| PBKDF2 | 標準ライブラリにあるが、計算にメモリを要さない |
| scrypt | OWASP は、Argon2id が使えない場合の手段としている |

## 変換と保管の形

[`server/internal/adapter/argon2hasher/argon2hasher.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/adapter/argon2hasher/argon2hasher.go#L72-L99)(L72〜L99)

```go
func (s *slot) Release() {
	s.released.Do(func() { <-s.hasher.slots })
}

// Hash は、秘密を変換する。呼ぶたびに、新しいソルトを作る。
//
// 保管する形は、$argon2id$v=19$m=19456,t=2,p=1$<ソルト>$<値>(ソルトと値は、詰め物なしの Base64)である。
// 計算の量を、後で上げても、保管済みの値を、照合できる。
func (s *slot) Hash(secret domain.Secret) (domain.SecretHash, error) {
	salt := make([]byte, saltLength)
	// crypto/rand の Read は、失敗を返さない(取得できない場合は、プロセスを止める)。
	_, _ = rand.Read(salt)
	key := argon2.IDKey([]byte(secret.Reveal()), salt, iterations, memoryKiB, parallelism, keyLength)
	encoded := fmt.Sprintf("$argon2id$v=%d$m=%d,t=%d,p=%d$%s$%s", argon2.Version, memoryKiB, iterations, parallelism,
		base64.RawStdEncoding.EncodeToString(salt), base64.RawStdEncoding.EncodeToString(key))
	return domain.NewSecretHash(encoded), nil
}

// Verify は、保管した値の、計算の量と、ソルトで変換し、保管した値と比べる。
// 比べる処理は、一致する位置によって、かかる時間が変わらない。読めない値は、エラーとする。
func (s *slot) Verify(secret string, hash domain.SecretHash) (bool, error) {
	p, err := parse(hash.String())
	if err != nil {
		return false, err
	}
	key := argon2.IDKey([]byte(secret), p.salt, p.iterations, p.memoryKiB, p.parallelism, uint32(len(p.key)))
	return subtle.ConstantTimeCompare(key, p.key) == 1, nil
}
```

保管されるのは、次のような1つの文字列です。

```text
$argon2id$v=19$m=19456,t=2,p=1$<ソルト>$<ハッシュ値>
```

計算の設定を**値と一緒に**保管するのが要点です。将来メモリを32 MiB に増やしても、古い利用者のハッシュは古い設定で照合できます。

**ソルト**は、利用者ごとに違う乱数です。同じパスワードの2人が違う値になるので、「よくあるパスワードのハッシュ一覧」を使い回す攻撃が効きません。秘密ではないので、一緒に保管して構いません。

### 比較にも注意がいる

`subtle.ConstantTimeCompare` は、どこで違いが見つかっても同じ時間をかけて比べます。普通の `==` は最初に違うバイトが見つかった時点で終わるため、応答時間の差から情報が漏れうるからです。

## アカウントがない場合にも、計算する

[`server/internal/usecase/session.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/session.go#L76-L89)(L76〜L89)

```go
// 4. 照合する。アカウントがない場合も、1回の計算を行う(ADR-0012「アカウントがない場合」)。
account, found, err := uc.accounts.FindByContact(ctx, contact)
if err != nil {
	return inport.LoginOutput{}, fmt.Errorf("アカウントを引けなかった: %w", err)
}
matched := false
if found {
	matched, err = slot.Verify(in.Secret, account.SecretHash)
	if err != nil {
		return inport.LoginOutput{}, fmt.Errorf("照合できなかった: %w", err)
	}
} else {
	slot.Spend(in.Secret)
}
```

アカウントがないからといってすぐに失敗を返すと、応答が明らかに速くなります。攻撃者はその差を測って、「このメールアドレスは登録されている」ことを知れます(タイミング攻撃によるアカウントの列挙)。

`Spend` は、同じ重さの計算をして結果を捨てるだけのメソッドです。完全に時間が揃うわけではないことを、ADR も認めています。それでも、桁違いの差はなくなります。

この判断がユースケースに見えているところにも注目してください。「ないときも計算する」は手順の規則であり、アダプターの中に隠れた工夫ではありません。だからユースケースのテストで確かめられます。

## 同時に計算する数を、制限する

1回に19 MiB を使うので、無制限に受け付けるとメモリを使い切ります。つまり、強いハッシュ関数は**サービス妨害の入口**にもなります。

そこで、計算の「枠」を4つに限り、枠を得てからでないと計算できない形にしました。

[`server/internal/usecase/outport/outport.go`](https://github.com/AkinoriS83/ca-chat-app-v2/blob/24e8fc1/server/internal/usecase/outport/outport.go#L78-L95)(L78〜L95)

```go
// SecretHasher は、秘密を、復元できない形に変換し、照合する(ADR-0012)。
// 変換と照合は、計算の枠を得てから行う。枠を得ずに、計算する操作は、ない。
type SecretHasher interface {
	// Acquire は、計算の枠を、1つ得る。空きがなければ、空くか、ctx が終わるまで待つ。
	Acquire(ctx context.Context) (HashSlot, error)
}

// HashSlot は、計算の枠。
type HashSlot interface {
	// Hash は、秘密を変換する。呼ぶたびに、新しいソルトを作る。
	Hash(secret domain.Secret) (domain.SecretHash, error)
	// Verify は、保管した値の、計算の量と、ソルトで変換し、かかる時間が、一致する位置に依らない比べ方で、比べる。
	Verify(secret string, hash domain.SecretHash) (matched bool, err error)
	// Spend は、アカウントがない場合のために、今の計算の量で、1回の計算を行い、結果を捨てる。
	Spend(secret string)
	// Release は、枠を返す。何度呼んでもよい。
	Release()
}
```

契約の作り方が巧みです。`Hash` と `Verify` は `SecretHasher` にはなく、`Acquire` で得た `HashSlot` にだけあります。**枠を得ずに計算するコードは、書けません。**

## 128文字を超える入力は、計算しない

ログインでは、129文字以上のパスワードを計算せずに失敗とします。登録できない長さなので、正しいはずがないからです。10文字未満のほうは計算します。こちらは計算しても負荷が増えないので、特別扱いの必要がありません。

## 確かめておきたいこと

- 実際の計算時間は、動かす機械で測る。ADR は、目標値ではなく「端末の待ち時間(10秒)に対して長すぎないか」を条件にしている。
- 設定を強めても、保管済みの値は、その人がパスワードを変えるまで古いまま残る。ログイン時に作り直す仕組み(rehash)は、必要になった時点で検討するとしている。
