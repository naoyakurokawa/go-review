# 2. エラー — 悪い例 / 良い例

> [reference.md](../reference.md) の「2. エラー」の補足。原典は『Go Review Guide Guide』第 2 章。
> Go はエラーを例外ではなく**値**として扱う。`if err != nil` のガード節でハッピーパスを左端に保つ。

## 2-1. Errors are values

エラーは値なので変数に格納でき、ループの内側に処理を埋めずに済む。

```go
// Bad: エラー処理がロジック(行数を数える)を覆い隠す
func countLines(r io.Reader) (int, error) {
    var err error
    buf := bufio.NewReader(r)
    count := 0
    for {
        _, err = buf.ReadString('\n')
        count++
        if err != nil {
            break
        }
    }
    if err != io.EOF {
        return 0, err
    }
    return count, nil
}

// Good: Scanner がエラーを値として内部に吸収し、最後に一度だけ確認する
func countLines(r io.Reader) (int, error) {
    scanner := bufio.NewScanner(r)
    count := 0
    for scanner.Scan() {
        count++
    }
    return count, scanner.Err() // io.EOF→nil の変換も Scanner 側
}
```

## 2-2. 3 つのエラー表現(sentinel / error type / opaque)

| 表現 | 用途 | 判定 | 命名 |
|---|---|---|---|
| sentinel error | 呼び出し側が特定エラーを識別(`io.EOF`) | `errors.Is` | `ErrXxx` |
| error type | 付随情報を構造体で持つ(`os.PathError`) | `errors.As` | `XxxError` |
| **opaque error**(既定) | 文脈を足して返すだけ | `err != nil` | — |

```go
// opaque error が既定。多くは nil かどうか見るだけでよい
return fmt.Errorf("find attendee id=%s: %w", id, err)
```

sentinel / error type を**公開すると呼び出し側がその詳細に依存**し、変更の影響範囲が広がる。
区別する必要があるときだけ使う:

```go
// Bad: 過剰に sentinel error を定義(呼び出し側はどれも nil 判定で足りる)
var ErrAttendeeNotFound = errors.New("attendee not found")
var ErrEventNotFound = errors.New("event not found")
var ErrSeatNotFound = errors.New("seat not found")

// Good: ほとんどは wrap で十分
return fmt.Errorf("find attendee id=%s: %w", id, err)
```

判定は `errors.Is` / `errors.As`。`==` 直接比較や型アサーションは **wrap されると壊れる**:

```go
// Bad: エラー文字列を比較して判定(脆い)
if err.Error() == "not found" { /* ... */ }
// Good: sentinel は errors.Is
if errors.Is(err, ErrAttendeeNotFound) { /* ... */ }

// Bad: 型アサーションで直接判定(wrap で壊れる)
if e, ok := err.(*os.PathError); ok { _ = e }
// Good: errors.As で wrap チェーンを辿る
var pathErr *os.PathError
if errors.As(err, &pathErr) { /* ... */ }
// Go 1.26: errors.AsType[*os.PathError](err) で事前宣言不要
```

### nil インターフェースの罠

```go
// Bad: nil ポインタを error インターフェースとして返すと non-nil になる
func validateEmail(s string) error {
    var verr *FieldError // nil ポインタ
    if s == "" {
        verr = &FieldError{Field: "email"}
    }
    return verr // verr == nil でも、error としては no で nil ではない
}

// Good: エラーが無いなら明示的に nil を返す
func validateEmail(s string) error {
    if s == "" {
        return &FieldError{Field: "email"}
    }
    return nil
}
```

インターフェース値は (型, 値) のペア。型が入ると nil とはみなされない。

## 2-3. エラーを Wrap する

`fmt.Errorf` の `%w` で元エラーを保持したまま文脈を足す(`%v` は文字列化して元を失う)。
メッセージは**小文字始まり・句点なし**、`failed to` / `error` の接頭辞は付けない(冗長):

```go
// Bad: "failed to" が各層で重なる
return fmt.Errorf("failed to start server: %w", err)
// → "failed to start server: failed to open config: failed to read file: permission denied"

// Good: 「何をしようとしたか」だけを書く
return fmt.Errorf("start server: %w", err)
// → "start server: open config: read file: permission denied"
```

各層で簡潔に文脈を足せば、最終メッセージがコールスタックのような読みやすいチェーンになる。

## 2-4. エラーは一度だけ処理する

ログに書くか、Wrap して return するか、**どちらか一方**。両方やると二重処理になる。

```go
// Bad: log + return の二重処理(各層で同じエラーが何度もログに出る)
func saveConfig(w io.Writer, conf *Config) error {
    buf, err := json.Marshal(conf)
    if err != nil {
        log.Printf("could not marshal config: %v", err)
        return err
    }
    if err := writeAll(w, buf); err != nil {
        log.Printf("could not write config: %v", err)
        return err
    }
    return nil
}

// Good: 中間層は wrap して return のみ。ログは最上位だけ
func saveConfig(w io.Writer, conf *Config) error {
    buf, err := json.Marshal(conf)
    if err != nil {
        return fmt.Errorf("marshal config: %w", err)
    }
    if err := writeAll(w, buf); err != nil {
        return fmt.Errorf("write config: %w", err)
    }
    return nil
}

// 最上位(main / HTTP ハンドラ / gRPC インターセプタ)でのみログ・レスポンス変換
func main() {
    if err := saveConfig(f, conf); err != nil {
        log.Fatalf("save config: %v", err) // → "save config: write config: io.EOF"
    }
}
```

### 書き込みを伴う Close のエラーを握り潰さない

読み取り専用の Close は `_ = f.Close()` でよいが、書き込みを伴う Close は
バッファのフラッシュを含むため、握り潰すとデータが失われる:

```go
// Bad: 書き込み後の Close エラーを無視 → データ損失の可能性
func dumpTo(path string, data []byte) error {
    f, err := os.Create(path)
    if err != nil {
        return fmt.Errorf("create %s: %w", path, err)
    }
    defer f.Close() // Close のエラーが消える
    _, err = f.Write(data)
    return err
}

// Good: named return value で defer から Close のエラーを返す
func dumpTo(path string, data []byte) (err error) {
    f, err := os.Create(path)
    if err != nil {
        return fmt.Errorf("create %s: %w", path, err)
    }
    defer func() {
        if cerr := f.Close(); cerr != nil && err == nil {
            err = fmt.Errorf("close %s: %w", path, cerr)
        }
    }()
    if _, err = f.Write(data); err != nil {
        return fmt.Errorf("write %s: %w", path, err)
    }
    return nil
}
```

書き込みの成否にかかわらず両方のエラーを残したいなら `errors.Join(err, fmt.Errorf("close %s: %w", path, cerr))`。

## 2-5. panic するな

`panic` は呼び出し側の判断を奪う制御フロー。**ライブラリ内・goroutine 内で panic しない**。
`panic` / `log.Fatal` は `main` 内に限定する。

```go
// Bad: 入力値の検証失敗で panic(呼び出し側がリトライ/フォールバックできない)
func loadConfig(path string) *Config {
    data, err := os.ReadFile(path)
    if err != nil {
        panic(fmt.Sprintf("failed to read config: %v", err))
    }
    // ...
}

// Good: error を返して呼び出し側に判断を委ねる
func loadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("read config: %w", err)
    }
    // ...
}
```

`Must` 系関数(`regexp.MustCompile` 等)は**初期化時に確定する値**にだけ使う。
リクエストごとに変わる入力に使うと、ユーザー入力で panic してしまう:

```go
// OK: Must 系は初期化時に限定(コンパイル時に確定する値)
var configPattern = regexp.MustCompile(`^[a-z]+\.yaml$`)

// Bad: リクエストごとに変わる入力に Must 系を使う
func handle(r *http.Request) {
    pattern := regexp.MustCompile(r.FormValue("pattern")) // ユーザー入力で panic!
    _ = pattern
}
```

## 2-6. エラーを存在しないものとして定義する

そもそもエラーが発生しないように API を設計する(Ousterhout "Define Errors Out of Existence")。

```go
// Define Errors Out of Existence: 存在しないユーザーの削除はエラーではないと定義する
func removeAttendee(ctx context.Context, id string) error {
    _, err := db.ExecContext(ctx, "DELETE FROM attendees WHERE id = ?", id)
    if err != nil {
        return fmt.Errorf("remove attendee id=%s: %w", id, err)
    }
    // rows affected が 0 でもエラーにしない(呼び出し側は存在確認が不要になる)
    return nil
}
```

ただし、これは**安易なフォールバック(握り潰し)とは区別**する:

```go
// Bad: 安易なフォールバック(設定が壊れていても黙って動く → 障害時に原因が追えない)
func resolveTimeout(cfg *Config) time.Duration {
    d, err := cfg.ParseDuration("timeout")
    if err != nil {
        return 30 * time.Second
    }
    return d
}

// Good: エラーは呼び出し側に返す。デフォルト値を使うかは呼び出し側が決める
func resolveTimeout(cfg *Config) (time.Duration, error) {
    d, err := cfg.ParseDuration("timeout")
    if err != nil {
        return 0, fmt.Errorf("parse timeout: %w", err)
    }
    return d, nil
}
```

「エラーと定義しない(Define Out of Existence)」のは API 仕様としての明文化。
「黙ってデフォルトを返す(握り潰し)」のは障害の隠蔽。後者にしない。
