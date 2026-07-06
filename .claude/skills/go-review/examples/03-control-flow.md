# 3. 分岐とループ — 悪い例 / 良い例

> [reference.md](../reference.md) の「3. 分岐とループ」の補足。原典は『Go Review Guide Guide』第 3 章。
> ハッピーパスを左端にまっすぐ流す(**Line of sight**)。インデントの深さは認知負荷の深さ。

## 3-1. ネストを減らす

`if` の本体が `return` で終わるなら `else` は不要。ガード節で異常系を先に弾く。

```go
// Bad: else に正常系が入り込む(ネストが深く、return 追加忘れの温床)
func handlePayload(data []byte) error {
    if len(data) > 0 {
        parsed, err := decode(data)
        if err == nil {
            return store(parsed)
        } else {
            return err
        }
    } else {
        return errors.New("empty payload")
    }
}

// Good: ガード節で異常系を先に弾き、正常系をフラットに
func handlePayload(data []byte) error {
    if len(data) == 0 {
        return errors.New("empty payload")
    }
    parsed, err := decode(data)
    if err != nil {
        return err
    }
    return store(parsed)
}
```

`if` 以降でも使う変数は、初期化文に詰め込まず宣言を分けるとフラットになる:

```go
// Bad: if 以降でも使う変数を初期化文に入れる
if conn, err := dial(addr); err != nil {
    return err
} else {
    serve(conn)
}

// Good: 変数宣言を分離して正常系をフラットに
conn, err := dial(addr)
if err != nil {
    return err
}
serve(conn)
```

ループ内も同じ。早期 `continue` はループ版のガード節:

```go
// Bad: ループ内のネストが深い
for _, ev := range events {
    if ev.IsOpen() {
        if ev.IsVisibleTo(viewer) {
            publish(ev)
        }
    }
}

// Good: 早期 continue でフラットに
for _, ev := range events {
    if !ev.IsOpen() {
        continue
    }
    if !ev.IsVisibleTo(viewer) {
        continue
    }
    publish(ev)
}
```

複雑な条件式は**名前付き変数に抽出**すると、何を判定しているかが読み取りやすくなる:

```go
// Bad: 条件が追いにくい
if tx.StatusIs(tx.Active) && tx.KeysEqual(tx.SessionKey(), row.Key()) {
    return tx.Err()
}

// Good: 条件を名前付き変数に抽出
inTx := tx.StatusIs(tx.Active)
keysMatch := tx.KeysEqual(tx.SessionKey(), row.Key())
if inTx && keysMatch {
    return tx.Err()
}
```

## 3-2. switch

`if-else` チェーンが長くなったら `switch`。Go は case 末尾の自動 fall-through がないので
**冗長な `break` は書かない**。複数 case はカンマ区切り(`fallthrough` はまず疑う):

```go
// Bad: 冗長な break(C/Java の習慣)
switch c {
case ' ', '?', '&':
    return true
    break // 不要
}

// Good: break は書かない
switch c {
case ' ', '?', '&':
    return true
}
```

`switch` 内の `break` は switch を抜けるだけで、**外側の `for` は抜けない**。
外側の `for` を抜けるにはラベル付き `break`(`select` でも同様):

```go
// Bad: switch の中の break は switch しか抜けない
for _, v := range values {
    switch {
    case v < 0:
        break // for ではなく switch を抜けるだけ
    default:
        accumulate(v)
    }
}

// Good: ラベル付き break で外側の for を抜ける
Loop:
    for _, v := range values {
        switch {
        case v < 0:
            break Loop
        default:
            accumulate(v)
        }
    }
```

## 3-3. range ループの落とし穴

`for _, v := range` の `v` は要素のコピー。コピーを変更しても元のスライスは変わらない。

```go
type lineItem struct {
    Amount int
}

// Bad: コピーを変更しても元のスライスは変わらない
items := []lineItem{{100}, {200}, {300}}
for _, it := range items {
    it.Amount += 10 // it はコピー。items は変わらない
}
// items == [{100} {200} {300}] のまま

// Good: インデックスで直接アクセスする
for i := range items {
    items[i].Amount += 10
}
```

## 3-4. defer

`defer` で open と close を近接させる。後から `return` パスを足しても閉じ忘れない。

```go
// Bad: open と close が離れている(途中の return で閉じ忘れる)
func loadFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    // ... 長い処理 ...
    f.Close() // ここに到達しない return パスがあるかも
    return data, nil
}

// Good: defer で近接させる(open の直後、どのパスでも必ず閉じる)
func loadFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()
    // ... 長い処理 ...
    return data, nil
}
```

`defer` の引数は **defer 文の時点で評価**される(クロージャの参照キャプチャとは異なる)。複数の `defer` は LIFO:

```go
// 引数は defer 文の時点で評価される + LIFO 順
func demo() {
    for i := 0; i < 3; i++ {
        defer fmt.Println(i) // i は defer 文の時点で評価される
    }
    // 出力: 2, 1, 0(LIFO)
}

// Bad: クロージャが変数への参照を持つ(最終的な値が出る)
func demo() {
    n := 0
    defer func() { fmt.Println(n) }() // n への参照 → 42 が出る
    n = 42
}

// Good: 引数で渡せば defer 文の時点で評価される
func demo() {
    n := 0
    defer func(v int) { fmt.Println(v) }(n) // 0 が出る
    n = 42
}
```

`defer` は**関数スコープ**。ループ内で `defer` を使うと、全リソースがループ終了まで解放されず
FD / コネクションが枯渇する。**別関数に切り出す**:

```go
// Bad: ループ内の defer — 関数終了まで全ファイルが開いたまま
for _, path := range paths {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close()
    consume(f)
}

// Good: 別関数に切り出す(各反復で確実に閉じる)
for _, path := range paths {
    if err := consumeFile(path); err != nil {
        return err
    }
}

func consumeFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close() // この関数の return で即座に閉じる
    return consume(f)
}
```

## 3-5. Naked Return

名前付き戻り値を定義した関数で `return` だけ書くのが Naked Return。
**長い関数では何が返るか分からず明快さを損なう**ので、明示的に返す。

```go
// Bad: 長い関数で Naked Return
func build(data []byte) (out *Result, err error) {
    out = &Result{}
    // ... 50 行の処理 ...
    if cond {
        out.Status = "done"
    }
    // ... さらに処理 ...
    return // out と err の現在値が何か追いにくい
}

// Good: 明示的に return
func build(data []byte) (*Result, error) {
    out := &Result{}
    // ... 50 行の処理 ...
    if cond {
        out.Status = "done"
    }
    // ... さらに処理 ...
    return out, nil // 何が返るか明確
}
```

名前付き戻り値が活きるのは **godoc 可読性向上** と **defer クロージャでの値変更**:

```go
// OK: 名前付き戻り値 + defer + 明示的 return(トランザクション境界の定番)
func (r *Repo) Save(ctx context.Context, u *User) (err error) {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return err
    }
    defer func() {
        if err != nil {
            tx.Rollback()
        } else {
            err = tx.Commit()
        }
    }()
    // ...
    return nil // naked return ではない
}
```

迷ったら明示的に return 値を書く。名前付き戻り値が冗長なら(型から意味が自明なら)名前自体が不要。
