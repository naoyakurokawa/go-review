# 7. テスト — 悪い例 / 良い例

> [reference.md](../reference.md) の「7. テスト」の補足。原典は『Go Review Guide Guide』第 7 章。
> テストはソフトウェアの**契約書**。「テストを書く」だけでなく「テストを読みやすく保つ」ことに力点を置く。

## 7-1. テーブルドリブンテストで書く

テストロジックを一度だけ書き、入力と期待値のテーブルで使い回す。

```go
// Bad: コピペテスト(同じパターンが繰り返される)
func TestReverse(t *testing.T) {
    got := Reverse("hello")
    if got != "olleh" {
        t.Errorf("Reverse(%q) = %q, want %q", "hello", got, "olleh")
    }
    got = Reverse("world")
    if got != "dlrow" {
        t.Errorf("Reverse(%q) = %q, want %q", "world", got, "dlrow")
    }
    // ...
}

// Good: テーブル駆動テスト
func TestReverse(t *testing.T) {
    tests := []struct {
        give string
        want string
    }{
        {give: "hello", want: "olleh"},
        {give: "world", want: "dlrow"},
        {give: "", want: ""},
    }
    for _, tt := range tests {
        t.Run(tt.give, func(t *testing.T) {
            if got := Reverse(tt.give); got != tt.want {
                t.Errorf("Reverse(%q) = %q, want %q", tt.give, got, tt.want)
            }
        })
    }
}
```

テーブルは万能ではない。**テーブル内に条件分岐が増えたら、別々の Test 関数に分ける**サイン:

```go
// Bad: テーブル内に条件分岐 — 複雑すぎる
tests := []struct {
    give       string
    shouldCall bool
    giveErr    error
    want       string
    wantErr    bool
}{ /* ... */ }
for _, tt := range tests {
    t.Run(tt.give, func(t *testing.T) {
        if tt.shouldCall {
            mock.EXPECT().Call().Return(tt.giveErr)
        }
        // ...
    })
}

// Good: 別々の Test 関数に分ける
func TestProcess_Success(t *testing.T) { /* ... */ }
func TestProcess_XFails(t *testing.T)  { /* ... */ }
```

> Go 1.22+ ではイテレーションごとに新しいループ変数が作られるため、`tt := tt` のイディオムは不要。

## 7-2. テストの命名と構造

`_test.go` はテスト対象と同じディレクトリ。`testdata/` はフィクスチャ置き場。
Test 関数名は `TestXxx_Case` の識別子。

```go
// Bad: サブテスト名がインデックス番号
for i, tt := range tests {
    t.Run(fmt.Sprintf("case_%d", i), func(t *testing.T) { /* ... */ })
}
// Good(書籍): サブテスト名が入力を説明
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) { /* ... */ })
}
```

> 💡 **チーム方針の選択肢**: サブテスト名(`t.Run` の第 1 引数)を
> **日本語で「◯◯の場合、◯◯となること」形式**にすると、テストが活きた仕様書として読める
> ([reference.md](../reference.md) §7)。書籍 7-2 の「識別子的に短く」を上書きする流儀で、
> 採否は**そのリポジトリの既存慣習に合わせる**。`go test -run` のフィルタには `Test` 関数名(識別子)を使う。

```go
// 選択肢A(仕様書スタイル): サブテスト名は日本語の仕様文
t.Run("残数 0 で申込んだ場合、ErrSoldOut となること", func(t *testing.T) { /* ... */ })
t.Run("published イベントのみを starts_at 昇順で返すこと", func(t *testing.T) { /* ... */ })
```

ヘルパー関数は先頭で `t.Helper()` を呼ぶ(失敗時に**呼び出し元**の行番号が報告される):

```go
// Bad: t.Helper() がない — 失敗時にヘルパー内部の行番号が報告される
func assertEqual(t *testing.T, got, want string) {
    if got != want {
        t.Errorf("got %q, want %q", got, want) // この行が報告される
    }
}

// Good: t.Helper() で呼び出し元の行番号が報告される
func assertEqual(t *testing.T, got, want string) {
    t.Helper()
    if got != want {
        t.Errorf("got %q, want %q", got, want) // 呼び出し元の行が報告される
    }
}
```

## 7-3. 失敗メッセージを読みやすく

失敗メッセージには **関数名・入力・got・want** を含める。`got` を先に書く。

```go
// Bad: 何が失敗したか分からない
if got != want {
    t.Error("test failed")
}
// Bad: 関数名がない
if got != want {
    t.Errorf("got %v, want %v", got, want)
}
// Good: 関数名・入力・got・want を含む
if got := Reverse(tt.give); got != tt.want {
    t.Errorf("Reverse(%q) = %q, want %q", tt.give, got, tt.want)
}
```

大きな構造体の比較には `cmp.Diff` を使う(`-want +got` が慣習):

```go
// Good: 大きな構造体には diff を使う
if diff := cmp.Diff(want, got); diff != "" {
    t.Errorf("parseConfig() mismatch (-want +got):\n%s", diff)
}
```

エラーのテストは**文字列比較を避ける**(文言は実装都合で変わる)。`errors.Is` / `errors.As` で検証:

```go
// Bad: エラー文字列を比較(change detector になる)
if err.Error() != "event is sold out" { /* ... */ }
// Good: errors.Is で sentinel を検証
if !errors.Is(err, model.ErrSoldOut) {
    t.Errorf("got %v, want ErrSoldOut", err)
}
```

## 7-4. モックと interface 境界

**モック用に実装側でインターフェースを定義しない**。呼び出し側(テストを書く側)で定義する:

```go
// Bad: 実装側に「モック用」インターフェースを定義
package persistence
type Store interface { // モックのためだけに存在
    Get(ctx context.Context, key string) (string, error)
}
type RedisStore struct{ /* ... */ }
func NewRedisStore() Store { return &RedisStore{} }

// Good: 実装側は具象型を返す
package persistence
type RedisStore struct{ /* ... */ }
func NewRedisStore() *RedisStore { return &RedisStore{} }

// テスト側で必要なインターフェースだけ定義
package handler
type kvStore interface {
    Get(ctx context.Context, key string) (string, error)
}
// テスト用 Stub(in-memory)
type stubStore struct {
    data map[string]string
}
func (s *stubStore) Get(_ context.Context, key string) (string, error) {
    v, ok := s.data[key]
    if !ok {
        return "", errors.New("not found")
    }
    return v, nil
}
```

そもそも**モックより本物**(`httptest.NewServer` / Docker / in-memory 実装)を優先する:

```go
// Good: httptest.NewRecorder を使ったハンドラのテスト
func TestHealthHandler(t *testing.T) {
    req := httptest.NewRequest("GET", "/healthz", nil)
    rec := httptest.NewRecorder()

    HealthHandler(rec, req)

    if rec.Code != http.StatusOK {
        t.Errorf("status = %d, want %d", rec.Code, http.StatusOK)
    }
}
```

テストダブルは**振る舞いで命名**する(`MockXxx` ではなく `AlwaysDelivers` / `AlwaysFails`):

```go
// Bad: テストダブルの汎用的な命名(何の Sender か不明)
type MockSender struct{}

// Good: 振る舞いで命名(テストコードを読んだだけで何をするか伝わる)
type AlwaysDelivers struct{}
func (AlwaysDelivers) Send(ctx context.Context, msg Message) error { return nil }

type AlwaysFails struct{}
func (AlwaysFails) Send(ctx context.Context, msg Message) error {
    return ErrDeliveryFailed
}
```

> 多くの場合 Stub / Fake で十分。呼び出し順序・回数の検証が本当に必要かは慎重に判断する。
> 「呼び出し回数を検証したくなる」場面は、そもそもロジックの責務が大きすぎるサインかもしれない。

## 7-5. テストを継続的に改善する

- **バグ修正は回帰テストを先に追加**(テストが赤 → 修正 → 緑を確認)。「テストを追加しなかったなら、バグを直したことにならない」。
- **カバレッジは目標ではない**。テストされていないコードを見つける道具であって、品質の保証ではない。
- **change detector を避ける**(JSON 文字列の完全一致・エラー文言比較・タイムスタンプ比較)。

ゴールデンファイルテストは期待値を `testdata/` に置く(`-update` フラグで再生成):

```go
var update = flag.Bool("update", false, "update golden files")

func TestRender(t *testing.T) {
    got := render()
    golden := filepath.Join("testdata", t.Name()+".golden")
    if *update {
        os.WriteFile(golden, got, 0o644)
    }
    want, _ := os.ReadFile(golden)
    if diff := cmp.Diff(string(want), string(got)); diff != "" {
        t.Errorf("mismatch (-want +got):\n%s", diff)
    }
}
```

> 比較対象は**意味的に安定した出力**に限定しないと、ゴールデンファイルも change detector になる。
> 不安定なフィールドは `cmpopts.IgnoreFields` で無視する。
