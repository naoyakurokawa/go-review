# 5. インターフェースと API 設計 — 悪い例 / 良い例

> [reference.md](../reference.md) の「5. インターフェースと API 設計」の補足。原典は『Go Review Guide Guide』第 5 章。
> **The bigger the interface, the weaker the abstraction.** 小さく保ち、API の公開面を最小にする。

## 5-1. Small Interfaces

理想は 1 メソッド。`io.Reader` / `io.Writer` / `error` / `fmt.Stringer` はすべて 1 メソッド。

```go
// Bad: sort.Interface は 3 メソッドも実装する必要がある
type ByName []Attendee
func (s ByName) Len() int           { return len(s) }
func (s ByName) Less(i, j int) bool { return s[i].Name < s[j].Name }
func (s ByName) Swap(i, j int)      { s[i], s[j] = s[j], s[i] }
sort.Sort(ByName(attendees))

// Good: sort.Slice は比較関数だけ渡せばよい(Go 1.8+)
sort.Slice(attendees, func(i, j int) bool {
    return attendees[i].Name < attendees[j].Name
})
```

大きな振る舞いは**合成**で表現する:

```go
// Good: 合成で必要に応じて組み合わせる
type ReadWriteCloser interface {
    io.Reader
    io.Writer
    io.Closer
}
```

**インターフェースは使う側のパッケージで定義**する(実装側に「モック用」interface を置かない):

```go
// 実装側(persistence): インターフェースの存在を知らない
package persistence

type AttendeeStore struct{ db *sql.DB }
func (s *AttendeeStore) Get(ctx context.Context, id string) (*Attendee, error) { /* ... */ }
func (s *AttendeeStore) Create(ctx context.Context, a *Attendee) error          { /* ... */ }

// 呼び出し側(handler): 必要な分だけ定義する
package handler

type attendeeReader interface {
    Get(ctx context.Context, id string) (*Attendee, error)
}
func NewHandler(r attendeeReader) *Handler { /* ... */ }
// persistence.AttendeeStore は attendeeReader を「知らずに」満たしている
```

**利用者が異なる型を渡さないならそもそも interface 不要**:

```go
// Do not use interface-typed parameters if the users of the package
// do not need to pass different types for them. — Google Decisions
```

## 5-2. Accept interfaces, return structs

引数にはインターフェース(必要な振る舞いだけ)、戻り値には具象型を使う。

```go
// Bad: registerAttendee は AddAttendee しか使わないのに、もっと広い Store を受け取る
func registerAttendee(s *Store, given, family string) {
    s.AddAttendee(given + family)
}

// Good: 必要な振る舞いだけをインターフェースで要求する
type attendeeAdder interface {
    AddAttendee(name string)
}
func registerAttendee(s attendeeAdder, given, family string) {
    s.AddAttendee(given + family)
}
```

引数がインターフェースなら、テスト時にモック/フェイクを渡せる:

```go
// Good: 引数はインターフェース → テストで strings.Reader を渡せる
func summarize(r io.Reader) error {
    data, err := io.ReadAll(r)
    if err != nil {
        return err
    }
    _ = data
    return nil
}

func TestSummarize(t *testing.T) {
    if err := summarize(strings.NewReader("sample")); err != nil {
        t.Fatal(err)
    }
}
```

戻り値は**具象型**にする(インターフェースを返すと実装を探す手間が生まれる):

```go
// Bad: インターフェースを返す(中身が何か分からない)
func newTokenChecker(secret string) TokenVerifier {
    return &tokenChecker{secret: secret}
}

// Good: 具象型を返す(定義にジャンプできる)
func newTokenChecker(secret string) *tokenChecker {
    return &tokenChecker{secret: secret}
}
```

**先回りインターフェース禁止**(実装が 1 つなら具象型を返す):

```go
// Bad: 先回りインターフェース(実装が 1 つしかないのにインターフェースを定義)
type EventStore interface {
    FindByID(ctx context.Context, id string) (*Event, error)
}
func NewEventStore(db *sql.DB) EventStore { return &eventStore{db: db} }

// Good: 具象型を返す(必要になったら呼び出し側でインターフェースを切る)
type EventStore struct{ db *sql.DB }
func NewEventStore(db *sql.DB) *EventStore { return &EventStore{db: db} }
```

> 例外: アルゴリズム差し替えが目的の場合(`crc32.NewIEEE` は `hash.Hash32` を返す)。
> 呼び出し側が内部実装を知る必要がなく、別実装に差し替えても呼び出しコードが変わらない。

## 5-3. コンストラクタ(New)

ゼロ値で安全に使えない型には `New` で初期化を保証する(map 初期化・必須引数・バリデーション)。

```go
// Bad: map フィールドがあるのにコンストラクタなし(ゼロ値で使うと panic)
type Cache struct {
    entries map[string]any
}
func (c *Cache) Set(k string, v any) {
    c.entries[k] = v // panic: assignment to entry in nil map
}

// Good: コンストラクタで安全に初期化
func NewCache() *Cache {
    return &Cache{entries: make(map[string]any)}
}
```

命名: パッケージ内に主要な型が 1 つなら `New`(`cache.New()`)、複数なら `NewXxx`。
失敗しうるなら `(*T, error)`:

```go
// Good: エラーを返すコンストラクタ
func NewClient(endpoint string, opts ...Option) (*Client, error) {
    if endpoint == "" {
        return nil, errors.New("endpoint is required")
    }
    c := &Client{endpoint: endpoint}
    for _, opt := range opts {
        opt(c)
    }
    return c, nil
}
```

## 5-4. エクスポートの最小化

迷ったら非公開。**Mutex / 他型を embed すると公開 API が漏れる**(非公開フィールド + 委譲):

```go
// Bad: Mutex を embed — Lock/Unlock が公開されてしまう
type SafeMap struct {
    sync.Mutex
    data map[string]string
}

// Good: 非公開フィールドとして持つ
type SafeMap struct {
    mu   sync.Mutex
    data map[string]string
}
```

テスト用にだけ作った型・インターフェースを公開しない。実装を隠したいなら interface を公開し型は隠す:

```go
// Bad: 内部実装を不要にエクスポート
type JSONParser struct {
    decoder *json.Decoder
}
func NewJSONParser(r io.Reader) *JSONParser {
    return &JSONParser{decoder: json.NewDecoder(r)}
}

// Good: インターフェースだけエクスポートし、実装は隠す
type Parser interface {
    Parse() (*Document, error)
}
type jsonParser struct { // 非公開
    decoder *json.Decoder
}
func NewJSONParser(r io.Reader) Parser {
    return &jsonParser{decoder: json.NewDecoder(r)}
}
```

インターフェース準拠はコンパイル時に検証できる(**依存方向に注意**: 呼び出し側で定義した
インターフェースに対して実装側で `var _` を書くと依存が逆転する):

```go
// Good: 同一パッケージ内・標準ライブラリのインターフェースに対してのみ使う
var _ http.Handler = (*myHandler)(nil)

type myHandler struct{}
func (h *myHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) { /* ... */ }
```

## 5-5. ゼロ値で使えるように設計する

ポインタフィールドが nil のときデフォルトにフォールバックすると、毎回の nil チェックが消える:

```go
// Bad: ゼロ値で使えない設計(毎回 nil チェックが必要)
type Server struct {
    Logger *slog.Logger
}
func (s *Server) Handle() {
    if s.Logger != nil {
        s.Logger.Info("handling request")
    }
}

// Good: nil なら slog.Default() にフォールバックする内部メソッド
type Server struct {
    Logger *slog.Logger // nil なら slog.Default() を使う
}
func (s *Server) logger() *slog.Logger {
    if s.Logger != nil {
        return s.Logger
    }
    return slog.Default()
}
func (s *Server) Handle() {
    s.logger().Info("handling request") // 常に安全
}
```

bool フラグは**ゼロ値(false)が自然なデフォルト**になる向きで定義する
(`DisableLogging` ではなく `Verbose`):

```go
// Good: フラグの意味をゼロ値が自然なデフォルトになるよう設計
type Options struct {
    Verbose    bool // false = 静か(自然なデフォルト)
    MaxRetries int  // 0 = デフォルト回数を使用
}
```

## 5-6. クリーンアップ関数を返す

リソースを作る側が片付け方まで用意するのが API 設計者の責任。最も一般的なのは `io.Closer`:

```go
// Good: io.Closer を実装して defer で使えるようにする
type fileWatcher struct {
    done chan struct{}
}
func NewWatcher(path string) (*fileWatcher, error) {
    w := &fileWatcher{done: make(chan struct{})}
    go w.watch(path)
    return w, nil
}
func (w *fileWatcher) Close() error {
    close(w.done)
    return nil
}
// 呼び出し側: w, err := NewWatcher("/path"); defer w.Close()
```

`func()` cleanup を返すパターンもある。**テストヘルパーでは `defer` ではなく `t.Cleanup`** を使う
(`defer` だとヘルパーの return 時に片付けられてしまう):

```go
// Bad: クリーンアップ方法が不明確(呼び出し側は Close すべき? いつ?)
func newTempDB(t *testing.T) *sql.DB {
    t.Helper()
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatal(err)
    }
    // ... スキーマ作成 ...
    return db
}

// Good: t.Cleanup でクリーンアップを登録(テスト関数の終了まで遅延される)
func newTempDB(t *testing.T) *sql.DB {
    t.Helper()
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatal(err)
    }
    // ... スキーマ作成 ...
    t.Cleanup(func() { db.Close() })
    return db
}
```

> `io.Closer` と `func()` の使い分け: リソースの寿命管理やエラーを返す必要があれば `io.Closer`、
> 一時的なセットアップの巻き戻しなら `func()` で十分。
> いずれも **doc comment に「Close を呼べ / defer せよ」と明記**する([08-comments.md](08-comments.md))。

## 補足: Functional Options パターン

オプションが増える API では、必須引数を通常引数で受け、オプションを `...Option` で受ける:

```go
type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) { s.port = port }
}
func WithTimeout(d time.Duration) Option {
    return func(s *Server) { s.timeout = d }
}
func NewServer(addr string, opts ...Option) *Server {
    s := &Server{addr: addr, port: 8080, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(s)
    }
    return s
}
// 呼び出し側: NewServer("localhost") / NewServer("localhost", WithPort(9000))
```

> Functional Options が常に最善ではない。オプションが 1〜2 個なら通常の引数で十分。
> 全呼び出し元がオプションを 1 つ以上指定するなら Option struct の方が簡潔。
