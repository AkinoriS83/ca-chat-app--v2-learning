# 14. 演習 C の解答例

[演習 C](13-exercises.md#c-作る-表示名を変更する)「表示名を変更する」の解答例です。先に自分で書いてから見ることを勧めます。

タグ `v0.1.1` の写しに対して実装し、次のことを確かめました(Go 1.27.5、golangci-lint 2.16.0、go-arch-lint 1.19.3。プロジェクトの `make server-lint` と、`go` のコンテナを使用)。

- `go build`、`go vet`、書式(gofmt)、golangci-lint、go-arch-lint が、すべて通る。
- サーバーのすべてのテストが通る。保管アダプターのテストは、PostgreSQL と SQLite の両方で実行した。
- 下の差分(`git diff -U2` の出力)は、手を入れていない `v0.1.1` にそのまま当たる。

解答例のテストは、ユースケースと保管アダプターのものだけです。経路(`POST /api/profile/display-name`)については、成功、422、400、401 を返すことを、一時的な通しのテストで確かめましたが、解答例には含めていません。

## 1. 入力ポート

```diff
--- a/server/internal/usecase/inport/inport.go
+++ b/server/internal/usecase/inport/inport.go
@@ -55,4 +55,9 @@
 }
 
+// ChangeDisplayName は、自分の表示名を変更する。
+type ChangeDisplayName interface {
+	Execute(ctx context.Context, in ChangeDisplayNameInput) (ProfileOutput, error)
+}
+
 // SendMessage は、メッセージを送る(UC-09)。
 type SendMessage interface {
@@ -134,4 +139,10 @@
 }
 
+// ChangeDisplayNameInput は、表示名の変更の入力。
+type ChangeDisplayNameInput struct {
+	Caller      Caller
+	DisplayName string
+}
+
 // SendMessageInput は、メッセージを送る操作の入力。
 type SendMessageInput struct {
```

入力に「誰の表示名か」がありません。操作する利用者は `Caller` から決まるので、他人を指定する手段が存在しないことになります。

## 2. 出力ポート

```diff
--- a/server/internal/usecase/outport/outport.go
+++ b/server/internal/usecase/outport/outport.go
@@ -19,4 +19,6 @@
 	// FindByHandle は、識別名が、完全に一致する利用者を引く。
 	FindByHandle(ctx context.Context, handle domain.Handle) (user domain.User, found bool, err error)
+	// ChangeDisplayName は、利用者の表示名を書き換える。利用者がいない場合は、found が false になる。
+	ChangeDisplayName(ctx context.Context, id domain.UserID, name domain.DisplayName) (found bool, err error)
 }
 
```

`UserDirectory` は「プロフィールを引く」ためのポートだったので、書き込みを足すことに違和感を覚えるかもしれません。別の `ProfileStore` を作る選択も妥当です。ここでは、扱う対象(プロフィール)が同じで、分けても使う側の利点が薄いと考えました。

引数が `string` ではなく `domain.DisplayName` なので、検証を通っていない名前は渡せません。

## 3. ユースケース

`server/internal/usecase/change_display_name.go`

```go
package usecase

import (
	"context"
	"errors"
	"fmt"
	"time"

	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/domain"
	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/usecase/inport"
	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/usecase/outport"
)

// ChangeDisplayName は、自分の表示名を変更する。
type ChangeDisplayName struct {
	sessions outport.SessionStore
	events   outport.EventRecorder
	users    outport.UserDirectory
	now      func() time.Time
}

var _ inport.ChangeDisplayName = (*ChangeDisplayName)(nil)

// NewChangeDisplayName は、ChangeDisplayName を作る。
func NewChangeDisplayName(sessions outport.SessionStore, events outport.EventRecorder, users outport.UserDirectory,
	now func() time.Time) *ChangeDisplayName {
	return &ChangeDisplayName{sessions: sessions, events: events, users: users, now: now}
}

// Execute は、操作している利用者の表示名を書き換えて、新しいプロフィールを返す。
func (uc *ChangeDisplayName) Execute(ctx context.Context, in inport.ChangeDisplayNameInput) (inport.ProfileOutput, error) {
	// 1. 操作している利用者を決める。変更できるのは、自分の表示名だけである。
	session, _, err := resolveSession(ctx, uc.sessions, uc.events, uc.now(), in.Caller)
	if err != nil {
		return inport.ProfileOutput{}, err
	}

	// 2. 検証する。規則は、ドメインにある。
	name, err := domain.NewDisplayName(in.DisplayName)
	if err != nil {
		return inport.ProfileOutput{}, &inport.RejectedError{
			Reason: inport.ReasonInputInvalid, Fields: []inport.Field{inport.FieldDisplayName},
		}
	}

	// 3. 保管する。
	found, err := uc.users.ChangeDisplayName(ctx, session.User.ID, name)
	if err != nil {
		return inport.ProfileOutput{}, fmt.Errorf("表示名を保管できなかった: %w", err)
	}
	if !found {
		return inport.ProfileOutput{}, errors.New("ログイン状態の利用者が、保管先にいない")
	}

	// 4. 入力側へ渡す形に変換する。
	user := session.User
	user.DisplayName = name
	return toProfileOutput(user), nil
}
```

既存の部品がほとんどを引き受けています。新しく書いたのは、手順だけです。

## 4. ユースケースのテスト

偽の実装にメソッドを足します。

```diff
--- a/server/internal/usecase/fakes_test.go
+++ b/server/internal/usecase/fakes_test.go
@@ -57,6 +57,20 @@
 
 type fakeUsers struct {
-	calls   *[]string
-	findErr error
+	calls     *[]string
+	findErr   error
+	changed   map[domain.UserID]domain.DisplayName
+	changeErr error
+}
+
+func (f *fakeUsers) ChangeDisplayName(_ context.Context, id domain.UserID, name domain.DisplayName) (bool, error) {
+	*f.calls = append(*f.calls, "users.changeDisplayName")
+	if f.changeErr != nil {
+		return false, f.changeErr
+	}
+	if f.changed == nil {
+		f.changed = map[domain.UserID]domain.DisplayName{}
+	}
+	f.changed[id] = name
+	return userByID(id).ID != "", nil
 }
 
```

`server/internal/usecase/change_display_name_test.go`

```go
package usecase

import (
	"errors"
	"testing"

	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/usecase/inport"
)

func (fx *fixture) changeDisplayName() *ChangeDisplayName {
	return NewChangeDisplayName(fx.sessions, fx.recorder, fx.users, fx.clock.now)
}

func TestChangeDisplayName_ChangesOnlyTheActor(t *testing.T) {
	fx := newFixture()
	out, err := fx.changeDisplayName().Execute(ctx, inport.ChangeDisplayNameInput{Caller: callerOf("alice"), DisplayName: " ありす "})
	if err != nil {
		t.Fatal(err)
	}
	if want := (inport.ProfileOutput{ID: "alice", Handle: "alice_01", DisplayName: "ありす"}); out != want {
		t.Errorf("結果が違う: got %+v, want %+v", out, want)
	}
	if len(fx.users.changed) != 1 || fx.users.changed["alice"].String() != "ありす" {
		t.Errorf("書き換えた利用者が違う: %v", fx.users.changed)
	}
}

func TestChangeDisplayName_Rejections(t *testing.T) {
	tests := []struct {
		name string
		in   inport.ChangeDisplayNameInput
		want inport.Reason
	}{
		{"ログイン状態がない", inport.ChangeDisplayNameInput{Caller: callerOf(""), DisplayName: "a"}, inport.ReasonSessionInvalid},
		{"表示名が空", inport.ChangeDisplayNameInput{Caller: callerOf("alice"), DisplayName: " "}, inport.ReasonInputInvalid},
		{"ログイン状態の判定が先", inport.ChangeDisplayNameInput{Caller: callerOf(""), DisplayName: ""}, inport.ReasonSessionInvalid},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			fx := newFixture()
			_, err := fx.changeDisplayName().Execute(ctx, tt.in)
			wantRejected(t, err, tt.want)
			if len(fx.users.changed) != 0 {
				t.Error("拒否したのに、書き換えた")
			}
		})
	}
}

func TestChangeDisplayName_StoreFailure(t *testing.T) {
	fx := newFixture()
	fx.users.changeErr = errors.New("保管先の障害")
	_, err := fx.changeDisplayName().Execute(ctx, inport.ChangeDisplayNameInput{Caller: callerOf("alice"), DisplayName: "a"})
	wantFailure(t, err)
}
```

3つ目のケース「ログイン状態の判定が先」は、両方が正しくない入力を与えて、要件4の順序を確かめています。

## 5. 保管アダプター

```diff
--- a/server/internal/adapter/sqlstore/accounts.go
+++ b/server/internal/adapter/sqlstore/accounts.go
@@ -66,4 +66,13 @@
 }
 
+// ChangeDisplayName は、利用者の表示名を書き換える。
+func (s Users) ChangeDisplayName(ctx context.Context, id domain.UserID, name domain.DisplayName) (bool, error) {
+	affected, err := s.db.Exec(ctx, `UPDATE users SET display_name = $1 WHERE id = $2`, name.String(), string(id))
+	if err != nil {
+		return false, fmt.Errorf("sqlstore: 表示名を書き換えられなかった: %w", err)
+	}
+	return affected > 0, nil
+}
+
 // --- アカウント(outport.AccountStore)
 
```

`server/internal/adapter/sqlstore/display_name_test.go`

```go
package sqlstore

import (
	"testing"

	"github.com/AkinoriS83/ca-chat-app-v2/server/internal/domain"
)

func TestChangeDisplayName(t *testing.T) {
	onEachStore(t, func(t *testing.T, tg target) {
		s := tg.open(t)
		register(t, s, account("id-alice", "alice@example.com", "alice_01", "アリス"))
		register(t, s, account("id-bob", "bob@example.com", "bob_02", "ボブ"))

		found, err := s.Users().ChangeDisplayName(ctx, "id-alice", domain.RestoreDisplayName("ありす"))
		if err != nil || !found {
			t.Fatalf("書き換えられない: %v %v", found, err)
		}
		for id, want := range map[domain.UserID]string{"id-alice": "ありす", "id-bob": "ボブ"} {
			user, _, err := s.Users().Find(ctx, id)
			if err != nil || user.DisplayName.String() != want {
				t.Errorf("%s の表示名が違う: %q %v", id, user.DisplayName, err)
			}
		}
		if found, err := s.Users().ChangeDisplayName(ctx, "no-such-id", domain.RestoreDisplayName("x")); err != nil || found {
			t.Errorf("いない利用者で、found になった: %v %v", found, err)
		}
	})
}
```

「ほかの利用者の表示名が変わっていないこと」を確かめているのが要点です。`WHERE` を書き忘れた `UPDATE` を、このテストが見つけます。

## 6. ハンドラー

```diff
--- a/server/internal/adapter/httpapi/handler.go
+++ b/server/internal/adapter/httpapi/handler.go
@@ -27,4 +27,5 @@
 	CurrentSession       inport.CurrentSession
 	FindPartner          inport.FindPartner
+	ChangeDisplayName    inport.ChangeDisplayName
 	SendMessage          inport.SendMessage
 	ReadHistory          inport.ReadHistory
@@ -89,4 +90,5 @@
 	mux.HandleFunc("POST /api/session/logout", h.handleLogout)
 	mux.HandleFunc("POST /api/partner-lookup", h.handleFindPartner)
+	mux.HandleFunc("POST /api/profile/display-name", h.handleChangeDisplayName)
 	mux.HandleFunc("GET /api/conversations", h.handleListConversations)
 	mux.HandleFunc("GET /api/partners/{partner}/messages", h.handleReadHistory)
```

```diff
--- a/server/internal/adapter/httpapi/response.go
+++ b/server/internal/adapter/httpapi/response.go
@@ -90,4 +90,9 @@
 }
 
+// profileResponse は、表示名の変更の応答。
+type profileResponse struct {
+	Profile profileJSON `json:"profile"`
+}
+
 // emptyResponse は、申し込み、資格の確認、登録の完了、ログアウトの、成功の応答({})。
 type emptyResponse struct{}
```

```diff
--- a/server/internal/adapter/httpapi/operations.go
+++ b/server/internal/adapter/httpapi/operations.go
@@ -238,4 +238,26 @@
 }
 
+// handleChangeDisplayName は、自分の表示名を変更する。
+func (h *Handler) handleChangeDisplayName(w http.ResponseWriter, r *http.Request) {
+	var req struct {
+		DisplayName *string `json:"displayName"`
+	}
+	if !readJSON(w, r, maxFormBodyBytes, &req) {
+		return
+	}
+	if req.DisplayName == nil {
+		writeError(w, http.StatusBadRequest, codeInvalidRequest)
+		return
+	}
+	out, err := h.cfg.ChangeDisplayName.Execute(r.Context(), inport.ChangeDisplayNameInput{
+		Caller: caller(r), DisplayName: *req.DisplayName,
+	})
+	if err != nil {
+		h.writeUseCaseError(w, r, "change_display_name", err)
+		return
+	}
+	writeJSON(w, http.StatusOK, profileResponse{Profile: toProfileJSON(out)})
+}
+
 // cursorParam は、問い合わせの引数 name から、起点を取り出す。形式は、判定しない(ユースケースが、ログイン状態の後に判定する)。
 //
```

読む、詰める、呼ぶ、返す。ほかのハンドラーと同じ4段階です。

`POST` にしたのは、状態を変える操作だからです。`GET` にすると、別のサイトからの要求を拒む仕組みの対象から外れてしまいます([ブラウザ経由の攻撃](../04-security/03-browser-attacks.md))。

## 7. 組み立て

```diff
--- a/server/cmd/server/main.go
+++ b/server/cmd/server/main.go
@@ -243,4 +243,5 @@
 		CurrentSession:       usecase.NewCurrentSession(st.sessions, now),
 		FindPartner:          usecase.NewFindPartner(st.sessions, st.users, limiter, events, now),
+		ChangeDisplayName:    usecase.NewChangeDisplayName(st.sessions, events, st.users, now),
 		SendMessage:          usecase.NewSendMessage(st.sessions, events, st.users, st.messages, delivery, limiter, now),
 		ReadHistory:          usecase.NewReadHistory(st.sessions, events, st.users, st.messages, delivery, now),
```

## 振り返り

直したファイルを層ごとに数えると、次の通りです(テストを除く)。

| 層 | ファイル数 |
|---|---|
| ドメイン | 0 |
| 入力ポート | 1 |
| 出力ポート | 1 |
| ユースケース | 1(新規) |
| 保管アダプター | 1 |
| ハンドラー | 3 |
| 組み立て | 1 |
| **合計** | **8** |

ファイルの数は多く見えます。一方で、次のことにも気付くはずです。

- 既存の手順(`SendMessage` や `Login`)のファイルには触れていない。
- ドメインは変更なし。規則が再利用できた。
- 迷う場面が少なかった。「どこに何を書くか」が先に決まっていた。
- 会話の一覧(`ListConversations`)には何も足していないのに、相手の一覧には、次の取得から新しい表示名が現れる(上の一時的な通しのテストで確かめた)。一覧が、取得のたびに保管先からプロフィールを引いているため。即時には伝わらない。これをどうするかが、[演習の発展](13-exercises.md#発展)の1問目である。

このコストを高いと見るか安いと見るかは、アプリの寿命と、関わる人の数によって変わります。[コストと教訓](12-tradeoffs.md) に戻って、自分の現場に当てはめて考えてみてください。
