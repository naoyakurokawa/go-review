# 6. パッケージ — 悪い例 / 良い例

> [reference.md](../reference.md) の「6. パッケージ」の補足。原典は『Go Review Guide Guide』第 6 章。
> パッケージは凝集と結合の単位。**「何を含むか」ではなく「何を提供するか」**で命名する。

## 6-1. パッケージの命名と分割基準

パッケージ名は小文字の単一語。`mixedCaps` / アンダースコアは使わない。

```go
// Bad
package userManagement  // mixedCaps
package user_management // アンダースコア

// Good: 短い単一語
package user
```

パッケージ名は型名の接頭辞として機能する。**stutter(冗長な繰り返し)を避ける**:

```go
// Bad: パッケージ名で stutter している
package user
type UserService struct{ /* ... */ }
func NewUserService() *UserService { /* ... */ }
// 呼び出し側: user.NewUserService() — "user" が重複

// Good: stutter を避ける
package user
type Service struct{ /* ... */ }
func NewService() *Service { /* ... */ }
// 呼び出し側: user.NewService() — 明確で簡潔
```

## 6-2. internal / cmd の使い分け

Go はフラットなディレクトリ構造を好む。深い階層は不要:

```
// Bad: Java スタイルの深いディレクトリ構造
myapp/src/com/example/myapp/service/user/user_service.go

// Good: Go スタイルのフラットな構造
myapp/
  cmd/myapp/main.go    # エントリポイント。依存の接続のみ
  internal/user/service.go  # 外部に公開しない内部ロジック
```

`main` パッケージは `run()` に委譲し、`os.Exit` / `log.Fatal` を `main` 内に閉じ込めると起動処理もテスト可能になる:

```go
// Good: main() は run() に委譲する
func main() {
    if err := run(); err != nil {
        log.Fatal(err)
    }
}
func run() error {
    cfg, err := loadConfig()
    if err != nil {
        return err
    }
    srv := server.New(cfg)
    return srv.ListenAndServe()
}
```

## 6-3. 循環依存を避ける

**パターン 1: インターフェースで依存を逆転**(依存する側がインターフェースを定義):

```go
// Bad: 循環依存
// package event
import "myapp/registration" // event が registration に依存
type Event struct {
    Entries []*registration.Registration
}
// package registration
import "myapp/event" // registration が event に依存 → 循環!

// Good: インターフェースで依存を逆転
// package registration が必要な振る舞いだけを定義し、event に依存しない
type Host interface {
    ID() string
    Title() string
}
type Registration struct {
    host Host // インターフェースに依存
}
// package event の Event が暗黙的に registration.Host を満たす
```

**パターン 2: 共通型を第 3 のパッケージに抽出**(データ型の依存はインターフェースで逆転できない):

```go
// Good: 共通型を別パッケージに抽出
// package sharedmodel — 両方が依存する型を置く
package sharedmodel
type Seat struct {
    EventID string
    Number  int
}
// package event も package registration も sharedmodel に依存(互いには依存しない)
```

**パターン 3: そもそも分ける必要がなかったと認めて統合**:

```
// Bad: 無理に分けたが密結合 → 循環
auth/login.go        # authz を import
authz/permission.go  # auth を import → 循環!

// Good: 凝集度が高いなら 1 パッケージに統合
auth/login.go
auth/permission.go
```

## 6-4. グローバル状態と init() を避ける

`init()` は実行順序が不透明・テストで制御できない・値を返せない。明示的な関数呼び出しにする:

```go
// Bad: init() で I/O とグローバル状態
var config Config
func init() {
    raw, _ := os.ReadFile("config.yaml")
    yaml.Unmarshal(raw, &config)
}

// Good: 明示的な関数呼び出し(main から呼ぶ)
func loadConfig(path string) (Config, error) {
    raw, err := os.ReadFile(path)
    if err != nil {
        return Config{}, err
    }
    var cfg Config
    if err := yaml.Unmarshal(raw, &cfg); err != nil {
        return Config{}, err
    }
    return cfg, nil
}
```

可変なグローバル変数の代替は**依存性注入(DI)**。テストで安全に差し替えられる:

```go
// Bad: テスト困難な可変グローバル変数
var nowFn = time.Now
func CreateToken() string {
    return fmt.Sprintf("token-%d", nowFn().Unix())
}

// Good: 依存性注入(時刻を構造体に持たせる)
type TokenGenerator struct {
    now func() time.Time
}
func NewTokenGenerator() *TokenGenerator {
    return &TokenGenerator{now: time.Now}
}
func (g *TokenGenerator) Create() string {
    return fmt.Sprintf("token-%d", g.now().Unix())
}

// テストでは時刻を差し替えられる
func TestCreate(t *testing.T) {
    g := &TokenGenerator{now: func() time.Time {
        return time.Date(2025, 1, 1, 0, 0, 0, 0, time.UTC)
    }}
    got := g.Create()
    want := "token-1735689600"
    if got != want {
        t.Errorf("Create() = %s, want %s", got, want)
    }
}
```

> `init()` 許容は決定論的・副作用なしの登録/テーブル構築のみ(`database/sql` ドライバの
> `import _` 登録、`regexp.MustCompile` によるパッケージ変数初期化など)。
> `flag` 定義は `main` パッケージのみ。

## 6-5. util / common / helper / base を作らない

これらの名前は「何を提供するか」を表さない。**機能で命名する**:

```go
// Bad: util パッケージ — 何が入っているか分からない
package util
func FormatDate(t time.Time) string                  { /* ... */ }
func ParseCSV(r io.Reader) ([][]string, error)       { /* ... */ }
func HashPassword(pw string) (string, error)         { /* ... */ }

// Good: 機能ごとにパッケージを分ける
package csv
func Parse(r io.Reader) ([][]string, error) { /* ... */ }

package auth
func HashPassword(pw string) (string, error) { /* ... */ }

// FormatDate は標準の time.Format で済む。標準ライブラリで足りるなら作らない
```

```go
// Bad: util に何でも入れる
package util
func NewStringSet(items ...string) map[string]bool   { /* ... */ }
func SortStringSet(s map[string]bool) []string       { /* ... */ }

// Good: 機能に基づいてパッケージを作る
package stringset
type Set map[string]bool
func New(items ...string) Set    { /* ... */ }
func (s Set) Sort() []string     { /* ... */ }
```

> 明らかに 1 箇所でしか使わないヘルパー関数なら、使う側のパッケージに置けばよい。

## 6-6. 依存を最小にする

小さな関数のためにパッケージを丸ごと import するより、その関数をコピーした方が依存グラフを単純に保てる:

```go
// Bad: 1 関数のためにパッケージを import
import "github.com/somelib/strutil"
func process(s string) string {
    return strutil.Reverse(s)
}

// Good: 小さな関数ならコピーする(出典をコメントで残す)
// reverse は s を反転して返す。
// Adapted from github.com/somelib/strutil.
func reverse(s string) string {
    r := []rune(s)
    for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
        r[i], r[j] = r[j], r[i]
    }
    return string(r)
}
func process(s string) string {
    return reverse(s)
}
```

> A little copying is better than a little dependency. ただし暗号やプロトコル実装など専門知識が
> 必要な領域、活発にメンテされる標準的ライブラリ、バグ修正/セキュリティパッチの恩恵を受けたい
> 場合は依存を選ぶ価値がある。コピーした場合は出典をコメントで残し、ライセンスも確認する。

## 補足: パッケージのシャドーイング

ローカル変数がパッケージ名・組み込み名(`error` / `len` / `cap` / `new` / `make`)を隠すと事故になる:

```go
// 罠: path パッケージがシャドーされる
import "path"
func processFile(path string) string { // path がシャドーされる!
    dir := path.Dir(path) // コンパイルエラーになる
    return dir
}

// 対策 1: 引数名を変える(最も自然)
func processFile(filePath string) string {
    dir := path.Dir(filePath) // OK
    return dir
}

// 対策 2: パッケージをリネームする(最終手段)
import pathpkg "path"
func processFile(path string) string {
    dir := pathpkg.Dir(path) // OK
    return dir
}
```

`ctx`(`context` と衝突しない)、`err`(`errors` と衝突しない)のようにローカル変数名を工夫するのが基本。
