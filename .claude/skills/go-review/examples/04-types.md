# 4. 型とデータ構造 — 悪い例 / 良い例

> [reference.md](../reference.md) の「4. 型とデータ構造」の補足。原典は『Go Review Guide Guide』第 4 章。
> **ゼロ値を有用に設計する**(`var mu sync.Mutex` で即使える)。ゼロ値の有用性は推移的。

## 4-1. ゼロ値の活用

`sync.Mutex` / `bytes.Buffer` などはゼロ値で即使える。不要な初期化をしない。

```go
// Bad: 不要な初期化
mu := new(sync.Mutex)
mu.Lock()

// Good: ゼロ値で使える
var mu sync.Mutex
mu.Lock()
```

アプリ内の型も、フィールドのゼロ値が安全なデフォルトになるよう設計する:

```go
// Counter は sync.Mutex と int で構成され、どちらもゼロ値で有用
type Counter struct {
    mu    sync.Mutex
    count int // ゼロ値は 0 — カウンタの自然な初期値
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

// var c Counter だけで安全に使える(コンストラクタ不要)
var c Counter
c.Increment()
```

ただし**ゼロ値で動くことと、本番で安全に使えることは別**。`http.Client{}` は動くが
タイムアウトが 0(無限待ち)になる。`sql.DB` のように外部リソースを持つ型はゼロ値が安全でない
ため、`New`(5-3 / [05-interfaces.md](05-interfaces.md))を提供する。

## 4-2. struct

構造体リテラルはフィールド名を必ず指定し、ゼロ値フィールドは省略する。

```go
// Bad: 位置ベース(フィールド追加・並び替えで壊れる)
a := Attendee{"Hanako", "Yamada", true}

// Good: フィールド名指定
a := Attendee{
    GivenName:   "Hanako",
    FamilyName:  "Yamada",
    IsOrganizer: true,
}
```

```go
// Bad: ゼロ値フィールドを書いている(情報が増えない)
a := Attendee{
    GivenName:   "Hanako",
    FamilyName:  "Yamada",
    MiddleName:  "",
    IsOrganizer: false,
}

// Good: ゼロ値フィールドは省略(意図的に設定したフィールドが際立つ)
a := Attendee{
    GivenName:  "Hanako",
    FamilyName: "Yamada",
}
```

構造体のポインタは `&T{}` で生成する(`new(T)` はフィールド設定と分離してしまう):

```go
a := &Attendee{GivenName: "Hanako"} // 生成と設定が一つの式で完結

// 構造体でない型のポインタが必要なとき(Protobuf / API クライアント等)
// Go 1.26: new(expr) で値も渡せる
req := &Request{Status: new("active")}
```

## 4-3. ポインタか、値か

レシーバ型の基準: **変更あり / Mutex 含む / 大きい → ポインタ**。map・func・chan は参照なので不要。
**同じ型でレシーバ型を混在させない**:

```go
// Bad: レシーバ型が混在(なぜこのメソッドだけ値?と読み手が立ち止まる)
func (w Worker) Name() string   { return w.name }
func (w *Worker) Start() error  { w.running = true; return nil }
func (w Worker) IsRunning() bool { return w.running }

// Good: ポインタレシーバに統一
func (w *Worker) Name() string    { return w.name }
func (w *Worker) Start() error    { w.running = true; return nil }
func (w *Worker) IsRunning() bool { return w.running }
```

数バイト節約のために引数をポインタにしない(`*x` でしかアクセスしないなら意味がない):

```go
// Bad
func greet(name *string) string {
    return "Hello, " + *name
}

// Good
func greet(name string) string {
    return "Hello, " + name
}
```

## 4-4. var vs :=

初期値を与えるなら `:=`、ゼロ値を使うなら `var`。`var x int` は「ゼロ値から始まる」シグナル。

```go
// Bad
var greeting = "hello"
var count = 42

// Good
greeting := "hello"
count := 42
```

空 slice の宣言も `var`(`json.Unmarshal` のように「ゼロ値で宣言してからポインタを渡す」型):

```go
// Bad
nums := []int{}
// Good
var nums []int

var cfg Config
if err := json.Unmarshal(data, &cfg); err != nil {
    return err
}
```

`:=` の**シャドーイング**に注意。外側の同名変数を更新したいなら `var` + `=`:

```go
// Bad: if ブロック内で := を使うと新しい err が作られる
var err error
if cond {
    val, err := compute() // 新しい err(外側は更新されない)
    use(val)
}
return err // 常に nil

// Good: 外側の err を更新
var err error
if cond {
    var val string
    val, err = compute() // 外側の err を更新
    use(val)
}
return err
```

## 4-5. slice / map の初期化

空 slice は `var s []T`(`[]T{}` ではない)。空判定は `len(s) == 0`:

```go
// Bad: nil チェックで空判定(非 nil の空 slice を見落とす)
if s == nil {
    return "empty"
}
// Good: len で空判定
if len(s) == 0 {
    return "empty"
}
```

容量が分かっているなら `make([]T, 0, cap)` で確保して `append`:

```go
// Bad: 容量が分かっているのに append で拡張
var names []string
for _, ev := range events {
    names = append(names, ev.Name)
}

// Good: 容量を事前指定(要素数が変わりうる場合)
names := make([]string, 0, len(events))
for _, ev := range events {
    names = append(names, ev.Name)
}

// Good: 1:1 変換ならインデックス代入がシンプル
names := make([]string, len(events))
for i, ev := range events {
    names[i] = ev.Name
}
```

nil map への書き込みは panic(`make` で初期化)。キーの存在判定は comma-ok:

```go
var m map[string]int
_ = m["key"]       // 読み取りは OK → 0
// m["key"] = 1    // panic: assignment to entry in nil map
m = make(map[string]int)
m["key"] = 1       // OK

// Bad: ゼロ値と「キーが存在しない」を区別できない
if m["key"] == 0 { /* 0 が格納? キーがない? */ }
// Good: comma-ok で存在を判定
if v, ok := m["key"]; ok { _ = v }
```

Go 1.21+ は `slices` / `maps` で自前ループを置き換える:

```go
// Bad: 自前ループで存在判定
func contains(s []string, target string) bool {
    for _, v := range s {
        if v == target {
            return true
        }
    }
    return false
}

// Good: slices パッケージ(Go 1.21+)
import "slices"
if slices.Contains(organizers, "alice") { /* ... */ }
```

共有配列の `append` 罠を断ち切るにはフルスライス式 `s[:n:n]` で capacity を制限する:

```go
base := []int{1, 2, 3, 4, 5}
// Bad: 共有(append が base[3] を上書きしうる)
sub := base[:3]
// Good: フルスライス式で capacity を絞る(これ以上の append で新配列が確保される)
sub := base[:3:3]
sub = append(sub, 99) // base は変わらない
```

## 4-6. enum 的表現

Go に enum 型はない。**独自型 + `iota`** で型安全に表現する:

```go
// Bad: 素の int で列挙(任意の int を受け入れてしまう)
const (
    StatePending  = 0
    StateConfirmed = 1
    StateCancelled = 2
)
func setState(s int) {} // 任意の int を受け入れてしまう

// Good: 独自型 + iota
type RegistrationState int

const (
    StatePending   RegistrationState = iota // 0
    StateConfirmed                           // 1
    StateCancelled                           // 2
)
func setState(s RegistrationState) {} // RegistrationState のみ受け入れる
```

`iota` は 0 始まりなのでゼロ値と最初の enum 値が衝突する。**未設定を区別したいなら `iota + 1`**:

```go
// Good: ゼロ値を「未設定」にしたい場合 — iota + 1
type Weekday int

const (
    Sunday Weekday = iota + 1 // 1
    Monday                    // 2
    Tuesday                   // 3
)
// var d Weekday → 0 = 未設定
```

`iota` ベースは `fmt.Println` で数値が出る。`String()` を実装すると名前で表示される
(実務では `go generate` + `stringer` で自動生成):

```go
func (s RegistrationState) String() string {
    switch s {
    case StatePending:
        return "pending"
    case StateConfirmed:
        return "confirmed"
    case StateCancelled:
        return "cancelled"
    default:
        return fmt.Sprintf("RegistrationState(%d)", int(s))
    }
}
```

> 文字列ベース enum(`type RegistrationState string`)は `String()` 不要で
> ログ・JSON でそのまま読める利点があり、本書の筆者も工数とのバランスでこちらを選ぶことが多い。
> どちらを採るかはコードベースの既存慣習に合わせる。
