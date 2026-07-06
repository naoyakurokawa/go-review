# 1. ネーミング — 悪い例 / 良い例

> [reference.md](../reference.md) の「1. ネーミング」の補足。原典は『Go Review Guide Guide』第 1 章。
> 良い名前は **Consistent(推測しやすい)/ Short(タイプしやすい)/ Accurate(理解しやすい)** の 3 条件の緊張関係でできている。

## 1-1. スコープの広さに名前の長さを合わせる

スコープが狭ければ文脈が名前を補うので短くてよい。広いほど名前自身に意味を載せる。

```go
// Good: ループ内の狭いスコープは 1 文字で十分(周囲の文脈が意味を補う)
for i, ev := range events {
    publish(ev, i)
}

// Bad: パッケージ変数が 1 文字(スコープが広すぎて意味が分からない)
var c *Config

// Good: 広いスコープの変数は説明的に
var defaultConfig *Config
```

型で文脈を補えるなら、スコープが同じでも短くできる:

```go
// 標準ライブラリの実例(型が文脈を補うので引数名は短い)
func After(d time.Duration) <-chan time.Time
func Unix(sec, nsec int64) time.Time
```

## 1-2. 型情報を名前に入れない

静的型付けでは宣言を見れば型が分かる。型を名前に埋めると、型変更で名前が嘘になる。

```go
// Bad: 型情報が名前に含まれている(map→slice にしたら名前が不整合)
var attendeesMap map[string]*Attendee
var settingsStruct Settings

// Good: 型は宣言から明らか。意味で名付ける
var attendees map[string]*Attendee
var settings Settings
```

同じ型の変数が並んでも、**型名ではなく意味で区別**する:

```go
// Bad: 複数の表現を型名で区別している
seatList := loadSeats()
seatMap := indexByID(seatList)

// Good: 意味で区別する
seats := loadSeats()       // []*Seat
seatByID := indexByID(seats) // map[SeatID]*Seat
```

## 1-3. 一貫性を保つ(慣用名・レシーバ名)

同じものは同じ名前で。世の中で広く使われる慣用名に寄せる。

慣用的な短い変数名: `i,j,k`=ループindex / `n`=カウンタ・長さ / `v`=値・`k`=キー /
`r`=reader・`w`=writer・`b`=buffer / `s`=文字列 / `ctx`=context.Context / `err`=error。

レシーバ名は型の 1〜2 文字略称にし、**同じ型の全メソッドで統一**する:

```go
// Bad: レシーバ名が不統一(読み手が「別物?」と立ち止まる)
func (svc *Service) Start() error          { /* ... */ }
func (s *Service) Stop() error             { /* ... */ }
func (srv *Service) Handler() http.Handler { /* ... */ }

// Good: すべてのメソッドで一貫
func (s *Service) Start() error          { /* ... */ }
func (s *Service) Stop() error           { /* ... */ }
func (s *Service) Handler() http.Handler { /* ... */ }
```

## 1-4. MixedCaps(頭字語・定数)

Go は MixedCaps(camelCase / PascalCase)。`snake_case` / `ALL_CAPS` は使わない。
先頭が大文字なら公開、小文字なら非公開——大文字小文字が可視性を決める。

頭字語(HTTP / ID / URL / XML)は**全大文字か全小文字**で、中途半端にしない:

```go
// Bad: 頭字語が中途半端
type HttpClient struct{}
func ParseUrl(raw string) (*Url, error)
var xmlHttpRequest *XmlHttpRequest

// Good: 頭字語は全大文字(非公開なら先頭だけ小文字)
type HTTPClient struct{}
func ParseURL(raw string) (*URL, error)
var xmlHTTPRequest *XMLHTTPRequest
```

定数も MixedCaps。`const` があるので叫ぶ必要はない。**値ではなく役割で命名**する:

```go
// Bad: 他言語の習慣を持ち込んでいる
const MAX_SEAT_HOLD = 3
const DEFAULT_TIMEOUT = 30 * time.Second

// Good: 定数も MixedCaps、役割で命名
const MaxSeatHold = 3
const DefaultTimeout = 30 * time.Second
```

> 例外: テスト関数 `TestXxx` のプレフィックス、`os.O_RDONLY` のように原典(POSIX)の
> 命名に意味がある場合は、無理に MixedCaps 化せず原形を保つほうが読み手に伝わる。

## 1-5. 参照メソッドに Get を付けない

フィールド `name` の getter は `GetName` ではなく `Name`。`x.Name()` で自然に読める。

```go
type Attendee struct {
    name string
}

// Bad: Java スタイルの Getter/Setter
func (a *Attendee) GetName() string  { return a.name }
func (a *Attendee) SetName(n string) { a.name = n }

// Good: Get を付けない(バリデーション等の理由がある場合のみメソッド化)
func (a *Attendee) Name() string     { return a.name }
func (a *Attendee) SetName(n string) { a.name = n }
```

そもそも特別な制御が要らないなら、Getter/Setter を足すより**公開フィールド**にする:

```go
// Good: 特別な制御が不要なら公開フィールドで十分
type Attendee struct {
    Name string
}
```

## 1-6. インターフェースの命名

単一メソッドの interface は **メソッド名 + `-er`**。`IReader` / `WriterInterface` は禁止。

```go
// Bad: Java/C# 風のプレフィックス・サフィックス
type IReader interface {
    Read(p []byte) (n int, err error)
}
type WriterInterface interface {
    Write(p []byte) (n int, err error)
}

// Good: メソッド名 + -er
type Reader interface {
    Read(p []byte) (n int, err error)
}
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

複数メソッドは**合成**や、振る舞いを表す**名詞**にする(`-er` 強制ではない):

```go
// Good: 合成 / 名詞(Web アプリでは Repository などをよく使う)
type ReadWriter interface {
    Reader
    Writer
}
type EventRepository interface {
    FindByID(ctx context.Context, id EventID) (*Event, error)
    Save(ctx context.Context, e *Event) error
}
```

## 1-7. 命名とコメントの関係

> "Don't comment bad code — rewrite it." — Brian Kernighan

コメントで名前を補っているなら、それは**名前を直すべきサイン**:

```go
// Bad: コメントに名前が隠れている → 名前を改善すべき
// driverByName は SQL ドライバのレジストリ
var registry = make(map[string]*sql.Driver)

// Good: 名前を改善すればコメントは不要
var driverByName = make(map[string]*sql.Driver)
```

ただし名前が伝えるのは **What(何をするか)**。**Why(なぜそうしたか)** はコメントの役割で、命名では代替できない:

```go
const maxSeatHoldRetries = 3 // SLA 99.9% を満たすため(在庫競合時の再試行上限)
```

`maxSeatHoldRetries` は「最大再試行回数」という What を十分伝えるが、「なぜ 3 なのか」は
名前からは分からない。この Why はコメントで補う(詳細は [08-comments.md](08-comments.md))。
