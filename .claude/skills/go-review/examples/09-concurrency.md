# 9. 並行処理 — 悪い例 / 良い例

> [reference.md](../reference.md) の「9. 並行処理」の補足。原典は『Go Review Guide Guide』第 9 章。
> **起動した goroutine は必ず完了を待つ**(fire-and-forget 禁止)。Channels orchestrate; mutexes serialize.

## 9-1. Concurrency is not Parallelism

**同期関数を優先**(並行性の判断は呼び出し側に委ねる)。起動した goroutine は完了を待つ:

```go
// Bad: 並列化のためだけに goroutine を使う(fire-and-forget。完了を待てない)
func notifyAll(targets []Target) {
    for _, t := range targets {
        go notify(t) // 完了も失敗も追えない
    }
}

// Good: 並行的に構造化し、完了を待つ
func notifyAll(targets []Target) {
    var wg sync.WaitGroup
    for _, t := range targets {
        wg.Add(1)
        go func() {
            defer wg.Done()
            notify(t)
        }()
    }
    wg.Wait()
}
// エラーハンドリングが必要なら errgroup(9-4)
```

## 9-2. channel

バッファサイズはデフォルトの 0(非バッファ)か 1 が基本。**サイズ N には根拠が必要**:

```go
// Bad: 任意のバッファサイズ(根拠がない)
ch := make(chan Event, 64)

// Good: サイズ 0(同期)または 1(完了シグナル)
done := make(chan struct{})      // 完了シグナル
results := make(chan Result, 1)  // 単一結果の受け渡し
```

チャネルの**方向を型で表現**する(`chan<-` 送信専用 / `<-chan` 受信専用):

```go
// Bad: チャネルの方向が指定されていない
func produce(ch chan int) {
    ch <- 42
    close(ch)
}
// Good: 送信専用を型で表現
func produce(ch chan<- int) {
    ch <- 42
    close(ch)
}
```

**close は送信側**が行う。受信は `for range`(close で自動的にループを抜ける):

```go
// Good: 送信側が close、受信側は for range で読む
func generate(n int) <-chan int {
    ch := make(chan int)
    go func() {
        defer close(ch) // 送信側で close
        for i := range n {
            ch <- i
        }
    }()
    return ch
}
func consume() {
    for v := range generate(10) { // close で自動終了
        fmt.Println(v)
    }
}
```

**複数送信者**がいるときは `WaitGroup` で全送信者の完了を待ち、調整役の goroutine が 1 箇所で close:

```go
// Good: 複数送信者 — WaitGroup で全完了を待ってから close
func merge(channels ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    for _, ch := range channels {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for v := range ch {
                out <- v
            }
        }()
    }
    go func() {
        wg.Wait()
        close(out) // 全送信者の完了後に安全に close
    }()
    return out
}
```

## 9-3. select

`select` で複数チャネルを待ち受ける。最も使われるのはタイムアウト:

```go
select {
case res := <-ch:
    return res, nil
case <-time.After(5 * time.Second):
    return nil, ErrTimeout
}
```

**ループ内で `time.After` を呼ぶと毎回新しいタイマーが生成される**。`time.NewTimer` + `Reset`:

```go
// Bad: 毎回新しいタイマーが作られる(ループ内)
for {
    select {
    case msg := <-ch:
        process(msg)
    case <-time.After(1 * time.Second): // 毎回生成される
        log.Println("timeout")
    }
}

// Good: time.NewTimer を再利用
timer := time.NewTimer(1 * time.Second)
defer timer.Stop()
for {
    timer.Reset(1 * time.Second)
    select {
    case msg := <-ch:
        process(msg)
    case <-timer.C:
        log.Println("timeout")
    }
}
```

`time.Sleep` はキャンセルに反応できない。`select` + `ctx.Done()`:

```go
// Bad: Sleep だとキャンセルに反応できない
for {
    doWork()
    time.Sleep(30 * time.Second) // シャットダウンしても 30 秒待つ
}

// Good: select ならキャンセルで即座に抜けられる
for {
    doWork(ctx)
    select {
    case <-time.After(30 * time.Second):
    case <-ctx.Done():
        return
    }
}
```

`select` + `context.Context` でワーカーの終了条件を明確にする:

```go
// Good: Context キャンセルで停止するワーカー
func worker(ctx context.Context, jobs <-chan Job) error {
    for {
        select {
        case job, ok := <-jobs:
            if !ok {
                return nil // チャネルが close された
            }
            if err := process(job); err != nil {
                return err
            }
        case <-ctx.Done():
            return ctx.Err()
        }
    }
}
```

## 9-4. sync パッケージ

**Mutex は embed せずフィールド**にし、**ポインタレシーバ**(コピー禁止):

```go
// Bad: Mutex を embed すると Lock/Unlock が公開される
type Cache struct {
    sync.Mutex
    data map[string]string
}

// Bad: 値レシーバだと Mutex がコピーされ、排他制御が効かない
func (c Cache) Get(key string) string {
    c.mu.Lock() // コピーされた mu をロック → 元の Cache は無防備
    defer c.mu.Unlock()
    return c.data[key]
}

// Good: フィールドとして持ち、ポインタレシーバ
type Cache struct {
    mu   sync.Mutex
    data map[string]string
}
func (c *Cache) Get(key string) string {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.data[key]
}
```

エラーを伴う完了待ちは `errgroup`(`WithContext` でキャンセル伝播、`SetLimit` で並行数制限):

```go
// Good: errgroup で並行処理 + エラーハンドリング + 上限制御
func fetchAll(ctx context.Context, ids []string) error {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(10) // 最大 10 並行
    for _, id := range ids {
        g.Go(func() error {
            return fetch(ctx, id)
        })
    }
    return g.Wait()
}
```

初期化 1 回は `sync.Once`、単一値の読み書きは `sync/atomic`(Mutex より軽量):

```go
// Mutex だと大げさな場面
var counter atomic.Int64
counter.Add(1)
```

## 9-5. context の伝播とキャンセル

`context.Context` は**第 1 引数**に置き、**構造体に保存しない**:

```go
// Bad: 構造体に Context を保存(ライフサイクルが曖昧になる)
type Client struct {
    ctx    context.Context
    client *http.Client
}

// Good: メソッドの引数で渡す
type Client struct {
    client *http.Client
}
func (c *Client) Get(ctx context.Context, url string) (*http.Response, error) {
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }
    return c.client.Do(req)
}
```

`defer cancel()` を忘れない(Context リーク)。作った Context をリクエストに渡し忘れない:

```go
// Bad: cancel を呼ばない(Context リーク)
ctx, _ := context.WithTimeout(parentCtx, 5*time.Second)
// Good: defer cancel()
ctx, cancel := context.WithTimeout(parentCtx, 5*time.Second)
defer cancel()
```

`context.Value` はリクエストスコープのメタデータのみ・**キーは非公開型**:

```go
// Good: context.Value のキーは非公開型(衝突を防ぐ)
type ctxKey struct{}

func WithUserID(ctx context.Context, id string) context.Context {
    return context.WithValue(ctx, ctxKey{}, id)
}
func UserID(ctx context.Context) (string, bool) {
    id, ok := ctx.Value(ctxKey{}).(string)
    return id, ok
}
```

> DB コネクションや設定値のようにビジネスロジックに必要なものは `context.Value` ではなく関数の引数で渡す。

## 9-6. goroutine リークの防止

> Never start a goroutine without knowing when it will stop. — Dave Cheney

fire-and-forget は禁止。goroutine には必ず停止手段を提供する:

```go
// Bad: fire-and-forget。停止手段がない
func startFlusher(interval time.Duration) {
    go func() {
        for {
            flush()
            time.Sleep(interval)
        }
    }()
}

// Good: 停止シグナルと完了待機を提供
type Flusher struct {
    stop chan struct{}
    done chan struct{}
}
func NewFlusher(interval time.Duration) *Flusher {
    f := &Flusher{
        stop: make(chan struct{}),
        done: make(chan struct{}),
    }
    go func() {
        defer close(f.done)
        ticker := time.NewTicker(interval)
        defer ticker.Stop()
        for {
            select {
            case <-ticker.C:
                flush()
            case <-f.stop:
                return
            }
        }
    }()
    return f
}
func (f *Flusher) Shutdown() {
    close(f.stop)
    <-f.done
}
```

`init()` で goroutine を起動しない。ライフサイクルを管理するオブジェクトを公開する:

```go
// Bad: init() で goroutine を起動(停止できない)
func init() {
    go backgroundWork()
}

// Good: ライフサイクルを管理するオブジェクトを提供
type Worker struct{ /* ... */ }
func NewWorker() *Worker        { /* goroutine を起動 */ }
func (w *Worker) Shutdown()     { /* goroutine を停止し完了を待つ */ }
```

> `go test -race` をテストと CI で常に有効にする(データレース検出)。

## 補足: 大抵の場合 sync.Mutex で十分

データの**流れ**があるならチャネル、データの**保護**があるならミューテックス。迷ったら Mutex から始める:

```go
// チャネルが過剰な例: 単純なカウンタ
// Bad: チャネルで実装(goroutine + select で大げさ)
type Counter struct {
    inc chan struct{}
    get chan int
}

// Good: Mutex(または atomic)で実装
type Counter struct {
    mu sync.Mutex
    n  int
}
func (c *Counter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.n++
}
```
