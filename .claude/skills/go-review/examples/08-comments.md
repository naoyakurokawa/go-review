# 8. コメント — 悪い例 / 良い例

> [reference.md](../reference.md) の「8. コメント」の補足。原典は『Go Review Guide Guide』第 8 章。
> What / How / **Why** の 3 つのうち最も価値が高いのは **Why**(コードに書けない意図・背景)。

## 8-1. doc comment の原則

エクスポートされた名前には doc comment を書く。**対象の名前で始める完全な文**、ピリオドで終える、`//` 行コメント:

```go
// Bad: doc comment がない
func loadSettings(path string) (*Settings, error) { /* ... */ }

// Bad: 名前で始まっていない
// This function reads the settings file at the given path.
func loadSettings(path string) (*Settings, error) { /* ... */ }

// Good: 関数名で始まる完全な文
// loadSettings reads and parses the settings file at the given path.
func loadSettings(path string) (*Settings, error) { /* ... */ }
```

パッケージコメントは `// Package xxx ...` で始め、複数ファイルがあっても 1 箇所だけに書く:

```go
// Good: "Package xxx" で始まるパッケージコメント
// Package config provides loading and validation of application settings.
package config
```

bool を返す関数は `reports whether` という定型表現を使う(`returns true if` ではない):

```go
// Good: bool を返す関数は "reports whether"
// IsValid reports whether the token has not expired.
func (t *Token) IsValid() bool { /* ... */ }
```

定数グループはグループ全体に 1 つの doc comment、個別の値には行末コメント:

```go
// HTTP status codes as registered with IANA.
const (
    StatusOK                  = 200 // RFC 9110, 15.3.1
    StatusBadRequest          = 400 // RFC 9110, 15.5.1
    StatusNotFound            = 404 // RFC 9110, 15.5.5
    StatusInternalServerError = 500 // RFC 9110, 15.6.1
)
```

並行安全に使える型は doc comment に明記する(Go では記載がなければ並行安全でないとみなされる):

```go
// Good: 並行安全性を明記
// Cache is a thread-safe LRU cache.
// It is safe for concurrent use by multiple goroutines.
type Cache struct{ /* ... */ }
```

> 実行バイナリの `package main` は `// Package main ...` ではなく `// Command myapp ...` のようにコマンド名で始める。

## 8-2. 過不足の判断基準

**書くべきもの**は 4 つ: ①エクスポート名の doc comment ②Why ③非自明な振る舞い ④Signal Boost。

**Signal Boost** = 正しいコードの誤読を防ぐコメント:

```go
// Signal Boost: err == nil を err != nil と見間違える誤読を防ぐ
if err := doSomething(); err == nil { // if NO error
    // ...
}
```

**Why(なぜそうしたか / なぜそうしなかったか)**を説明する:

```go
// Good: 「なぜ」を説明するコメント
func (s *Server) handleRequest(r *Request) {
    // HealthyPanicThreshold を 0 に設定してパニック閾値を無効化する。
    // 全ホストが unhealthy でも全ホストへルーティングを続けるため。
    // 詳細: https://www.envoyproxy.io/docs/envoy/...
    config.HealthyPanicThreshold = &Percent{Value: 0}
}
```

**書かなくていいもの**: 名前が語ることの繰り返し / 実装詳細を doc comment に書く / 自明なコメント。

```go
// Bad: コメントに名前が隠れている(名前を改善すべき)
// driverByName は SQL ドライバのレジストリ
var registry = make(map[string]*sql.Driver)
// Good: 名前を改善すればコメント不要
var driverByName = make(map[string]*sql.Driver)
```

doc comment は**利用者視点**。実装詳細(バッファサイズ・リトライ回数)は関数本体内のコメントに書く:

```go
// Bad: 実装詳細を doc comment に書いている
// Send sends the message using a buffered channel with capacity 10,
// and retries up to 3 times with exponential backoff.
func (c *Client) Send(msg Message) error { /* ... */ }

// Good: doc comment は利用者視点。実装詳細は本体内に
// Send sends the message to the server. It retries transient errors
// automatically. If all retries fail, a non-nil error is returned.
func (c *Client) Send(msg Message) error {
    // 内部: バッファ付きチャネル(容量 10)で送信し、
    // 一時的なエラーには指数バックオフで最大 3 回リトライ
    // ...
}
```

読みにくいコードをコメントで補わない(コードを書き直す):

```go
// Bad: 読みにくいコードをコメントで補っている
// x が nil でなく、y が正で、z が期限内でなければ、処理できないのでスルー
if x != nil && y > 0 && z.Before(time.Now()) {
    process(x, y)
}

// Good: コードを書き直してコメントを不要にする
isReady := x != nil && y > 0 && z.Before(time.Now())
if isReady {
    process(x, y)
}
```

## 8-3. Go Doc Comments 構文(Go 1.19+)

Markdown ではなく Go 特化の最小サブセット。見出しは `// # Heading`(前後に空行):

```go
// Package strconv implements conversions to and from string
// representations of basic data types.
//
// # Numeric Conversions
//
// The most common numeric conversions are [Atoi] and [Itoa].
package strconv
```

**Doc Links** は `[Name]` / `[pkg.Name]` で識別子へのリンクを自動生成:

```go
// ReadFrom reads data from r until EOF and appends it to the buffer.
// Any error except [io.EOF] encountered during the read is also returned.
func (b *Buffer) ReadFrom(r io.Reader) (n int64, err error) { /* ... */ }
```

リストはインデント、`Deprecated:` で始まる段落は非推奨(代替手段を明示):

```go
// Bad: リストのインデントが不正(段落・コードブロックと誤解釈される)
// Clean applies the following rules:
// 1. Replace multiple slashes with a single slash.

// Good: 正しいインデントのリスト
// Clean applies the following rules:
//
//  1. Replace multiple slashes with a single slash.
//  2. Eliminate each . path name element.

// Bad: Deprecated の代替手段がない
// Deprecated: Use something else.
// Good: 代替手段を明示
// Deprecated: Use [encoding/json.Decoder] instead.
```

## 8-4. Example テスト

`_test.go` に `Example` で始まる関数を書くと、`go test` で実行され、`pkg.go.dev` にドキュメントとして表示される。
**コンパイル・実行されるため、API が変われば壊れる = 古くならない**:

```go
// Bad: doc comment 内のコード例(古くなりうる、コンパイルされない)
// Usage:
//
//  c := NewClient("https://api.example.com")
//  resp, err := c.Get("/users")
func NewClient(baseURL string) *Client { /* ... */ }

// Good: Example テスト(コンパイル・実行される)
// example_test.go
package api_test

func ExampleNewClient() {
    c := api.NewClient("https://api.example.com")
    resp, err := c.Get("/users")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(resp.Status)
    // Output:
    // 200 OK
}
```

命名: `ExampleFoo` は関数 `Foo`、`ExampleBar_Qux` は型 `Bar` のメソッド `Qux`。
**`// Output:` で期待する標準出力を検証**(環境依存なら Output を省略してコンパイルのみ検証):

```go
// Good: 型のメソッドの Example
func ExampleCache_Get() {
    c := cache.New(cache.WithTTL(5 * time.Minute))
    c.Set("key", "value")
    v, ok := c.Get("key")
    fmt.Println(v, ok)
    // Output:
    // value true
}

// Good: Output comment なし(コンパイルのみ検証 — ネットワーク等の環境依存)
func ExampleDial() {
    conn, err := net.Dial("tcp", "example.com:80")
    if err != nil {
        log.Fatal(err)
    }
    defer conn.Close()
    // ネットワーク接続が必要なため、Output comment なし
}
```

## 補足: doc.go

パッケージコメントが長くなるなら、`doc.go`(パッケージコメント + `package` 句だけのファイル)に分離する。
`fmt` / `net/http` / `encoding/json` はいずれも doc.go を持つ。

```go
// doc.go
//
// Package auth provides authentication and authorization for the
// application. It supports JWT-based token authentication and
// role-based access control.
package auth
```

> doc.go が書けないなら、それはパッケージの設計を疑う契機(目的が不明確 / 複数の関心事が混在)。
> 関数を書く前に説明コメントを書く。コメントが書きにくいなら、そのコードは理解しにくい可能性がある。
