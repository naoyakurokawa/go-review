# Go バックエンド ボトルネック早見表（検出 → 原因 → 改善例）

> 成長ロードマップ Q1「Goの計測ツールによるボトルネック発見」の副読本。
> **「推測するな、計測せよ」** — まず CPU profile で「CPU律速か／待ち律速か」を判定し、
> 待ちなら DB・ネットワーク（①③）、CPUなら Go 内部（②）を掘る。

## 計測ツールと見つかるもの

| ツール | 何が分かる | 主に見つかる問題 |
|---|---|---|
| pprof CPU | CPU時間を食う関数 | JSON、正規表現、暗号化、非効率ループ |
| pprof heap/alloc | メモリ確保の多い場所 | 過剰アロケーション→GC負荷 |
| pprof block | 同期待ちの場所 | チャネル詰まり、プール枯渇待ち |
| pprof mutex | ロック競合 | `sync.Mutex` の奪い合い |
| pprof goroutine | goroutine数・滞留 | リーク、外部待ちの滞留 |
| runtime/trace | 時系列のGC/スケジューリング/ブロック | 直列化、GCストップ、レイテンシの山 |
| EXPLAIN ANALYZE / pg_stat_statements | 遅いSQL・実行計画 | フルスキャン、N+1、索引不足 |

**仕込み方（最小）**
```go
import _ "net/http/pprof" // /debug/pprof/ が有効になる
go func() { log.Println(http.ListenAndServe("localhost:6060", nil)) }()
// 取得: go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30  (CPU)
//       go tool pprof http://localhost:6060/debug/pprof/heap              (heap)
//       curl -o trace.out http://localhost:6060/debug/pprof/trace?seconds=5; go tool trace trace.out
```
block / mutex は既定で無効なので有効化する:
```go
runtime.SetBlockProfileRate(1)     // block profile
runtime.SetMutexProfileFraction(1) // mutex profile
```

---

## ① データベース層（Web系で最頻出）

### 1-1. N+1 クエリ
- **検出**：pg_stat_statements で同型クエリが大量 / trace で小さなDB呼び出しが階段状に並ぶ
- **原因**：一覧を引いた後、各行ごとに追加クエリをループ発行（1 + N 回）

```go
// Before: 参加者ごとにUser Serviceを1回ずつ呼ぶ（N+1）
for _, r := range regs {
    u, _ := userClient.GetUser(ctx, r.UserID) // N回
    out = append(out, view{r, u.DisplayName})
}

// After: IDをまとめて1回で取得（バッチ化）
ids := lo.Map(regs, func(r Reg, _ int) string { return r.UserID })
users, _ := userClient.BatchGetUsers(ctx, ids)      // 1回
byID := lo.KeyBy(users, func(u User) string { return u.ID })
for _, r := range regs {
    out = append(out, view{r, byID[r.UserID].DisplayName})
}
```
> ※ seminar-platform で `BatchGetUsers` にしたのはこの改善そのもの。

### 1-2. インデックス不足 / フルスキャン
- **検出**：`EXPLAIN ANALYZE` に `Seq Scan` が出る／件数増加で線形に遅くなる
- **改善**：`WHERE`・`JOIN`・`ORDER BY` の列に索引を張る

```sql
-- Before: event_id で毎回フルスキャン
EXPLAIN ANALYZE SELECT * FROM registrations WHERE event_id = $1;
--  Seq Scan on registrations (actual time=12.3..48.9 rows=...)

-- After: 索引を追加
CREATE INDEX idx_registrations_event_id ON registrations (event_id);
--  Index Scan using idx_registrations_event_id (actual time=0.03..0.21)
```
> 注意：索引は書き込みコストとのトレードオフ。とりあえず全列に張るのではなく、遅いクエリの計画を見てから。

### 1-3. コネクションプールの設定ミス
- **検出**：block profile でプール取得待ち／負荷時にレイテンシが底上げされる
- **改善**：DBのmax_connectionsと整合させて上限を設定（小さすぎ＝待ち、大きすぎ＝DB過負荷）

```go
db.SetMaxOpenConns(25)                 // 無制限(0)のまま放置しない
db.SetMaxIdleConns(25)                 // Open と揃えて再利用を効かせる
db.SetConnMaxLifetime(5 * time.Minute) // 古い接続を回収
```

### 1-4. トランザクションを長く握りすぎ
- **検出**：mutex/ロック待ち増加、pg の `idle in transaction` が長い
- **改善**：Tx内で外部API呼び出しや重い計算をしない。**「Txは短く」**

```go
// Before: Txの中で外部通知（遅い）まで抱える → ロック保持が伸びる
tx.Begin(); createReg(tx); notifyExternal(ctx); tx.Commit()

// After: DB確定を先に。副作用はTxの外（or 非同期）へ
tx.Begin(); createReg(tx); tx.Commit()
enqueueNotification(regID) // 別処理（メッセージング/バッチ）
```

### 1-5. 行ロック競合（ホットスポット）
- **検出**：VU数を増やすとスループット頭打ち／待ち時間が伸びる
- **改善**：競合率で悲観/楽観を選ぶ（→ 自作の locking 実験参照）。DB制約は最終防壁として併用。

---

## ② Go アプリ層（CPU / メモリ）

### 2-1. 過剰アロケーション → GC負荷
- **検出**：heap/alloc profile で特定関数のアロケーションが突出／trace でGC頻発
- **改善**：スライスを事前確保、バッファ再利用（`sync.Pool`）

```go
// Before: 容量指定なし → 追記のたびに再確保・コピー
var out []View
for _, r := range regs { out = append(out, toView(r)) }

// After: 最終サイズが分かるなら事前にcap確保
out := make([]View, 0, len(regs))
for _, r := range regs { out = append(out, toView(r)) }
```
```go
// 使い回せる一時バッファは sync.Pool で（高頻度パスのみ）
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}
b := bufPool.Get().(*bytes.Buffer); b.Reset()
defer bufPool.Put(b)
```

### 2-2. ホットパスでの正規表現コンパイル
- **検出**：CPU profile に `regexp.compile` 系が出る
- **改善**：パッケージ変数で1回だけコンパイル

```go
// Before: リクエストごとにコンパイル
func valid(s string) bool { return regexp.MustCompile(`^[a-z0-9]+$`).MatchString(s) }

// After: 1回だけ
var reSlug = regexp.MustCompile(`^[a-z0-9]+$`)
func valid(s string) bool { return reSlug.MatchString(s) }
```

### 2-3. ループ内の文字列結合
- **検出**：CPU/alloc profile に文字列連結・`runtime.concatstrings`
- **改善**：`strings.Builder`

```go
// Before
s := ""
for _, p := range parts { s += p + "," } // 都度アロケート

// After
var b strings.Builder
for _, p := range parts { b.WriteString(p); b.WriteByte(',') }
s := b.String()
```

### 2-4. Mutex 競合
- **検出**：mutex profile で特定ロックに集中
- **改善**：ロック粒度を下げる／`atomic`／`RWMutex`／シャーディング

```go
// Before: 1つのMutexで全カウンタを守る（競合集中）
var mu sync.Mutex; var counts map[string]int

// After: 読み多め→RWMutex、単純カウンタ→atomic
var total atomic.Int64          // total.Add(1)
// or キーでシャーディングして競合を分散
```

### 2-5. JSONエンコード/デコードのコスト
- **検出**：CPU profile で `encoding/json` が上位
- **改善**：不要フィールドを削る／ペイポードを小さく／高頻度なら高速ライブラリ検討（`json-iterator`, `sonic`）。ただし**まず「そもそも大きすぎないか」を疑う**。

---

## ③ ネットワーク / 外部呼び出し（マイクロサービスの急所）

### 3-1. 外部呼び出しの直列化
- **検出**：trace で複数のRPC待ちが「階段状」に並ぶ
- **改善**：独立した呼び出しは並列化（`errgroup`）

```go
// Before: 逐次（合計 = 各RPCの和）
u, err := userClient.Get(ctx, id)
e, err := eventClient.Get(ctx, eid)

// After: 並列（合計 ≒ 最も遅い1本）
g, ctx := errgroup.WithContext(ctx)
var u User; var e Event
g.Go(func() error { var err error; u, err = userClient.Get(ctx, id); return err })
g.Go(func() error { var err error; e, err = eventClient.Get(ctx, eid); return err })
if err := g.Wait(); err != nil { return err }
```

### 3-2. コネクション使い捨て（keep-alive無し）
- **検出**：CPU profile にTLSハンドシェイク（`crypto/tls`）が頻出／各呼び出しが妙に遅い
- **改善**：クライアントを使い回し、接続を再利用

```go
// Before: リクエストごとに新clientを生成 → 毎回TLSハンドシェイク
func call() { c := &http.Client{}; c.Get(url) }

// After: 1つのclientを共有（Transportがコネクションプール）
var httpClient = &http.Client{Timeout: 3 * time.Second}
// gRPCも同様に *grpc.ClientConn をアプリ起動時に1本張って共有する
```

### 3-3. タイムアウト未設定 → goroutine滞留
- **検出**：goroutine profile が右肩上がり／遅い依存先で全体が詰まる
- **改善**：`context` でタイムアウト＋（必要なら）サーキットブレーカー

```go
// Before: 相手が返さないと永遠に待つ
res, err := client.Get(ctx, req)

// After: 上限を切る
ctx, cancel := context.WithTimeout(ctx, 800*time.Millisecond)
defer cancel()
res, err := client.Get(ctx, req)
```

---

## ④ 並行処理・アーキテクチャ

### 4-1. 無制限の fan-out
- **検出**：負荷時にgoroutine爆増・メモリ枯渇
- **改善**：セマフォ／ワーカープールで並列度を制限

```go
// Before: 入力ごとに無限にgoroutine
for _, job := range jobs { go process(job) }

// After: 並列度をNに制限（errgroupのSetLimit）
g := new(errgroup.Group)
g.SetLimit(10)
for _, job := range jobs {
    job := job
    g.Go(func() error { return process(job) })
}
err := g.Wait()
```

### 4-2. goroutine リーク
- **検出**：goroutine profile の数が時間とともに増える
- **改善**：終了条件（context キャンセル / チャネルclose）を必ず用意

```go
// Before: ctxを見ておらず、送信先が消えると送信が永久ブロック
go func() { for v := range in { out <- v } }()

// After: ctx.Done() で確実に抜ける
go func() {
    for {
        select {
        case <-ctx.Done(): return
        case v, ok := <-in:
            if !ok { return }
            select { case out <- v: case <-ctx.Done(): return }
        }
    }
}()
```

### 4-3. キャッシュ不在 / スタンピード
- **検出**：同一クエリ・同一計算が高頻度（pg_stat_statements）／キャッシュ切れの瞬間にDBへ殺到
- **改善**：TTLキャッシュ＋ single-flight（同じキーの同時計算を1本に集約）

```go
// 同じキーへの同時リクエストを1回のDB取得にまとめる
var g singleflight.Group // golang.org/x/sync/singleflight
v, err, _ := g.Do("event:"+id, func() (any, error) {
    return loadEventFromDB(ctx, id) // 同時に来ても実行は1回
})
```

---

## ⑤ リソースリーク（Close / 解放忘れ）

> 「負荷の瞬間」ではなく **時間とともに悪化して最後に落ちる** タイプ。再現しづらく本番で刺さる。
> **検出の共通シグナル**：goroutine数が右肩上がり／fd数増加（`lsof -p <pid> | wc -l`）／
> `DB.Stats().InUse` が高止まり／`netstat` に大量の接続。テストは `go.uber.org/goleak`、
> Lintは `bodyclose`・`sqlclosecheck`・`go vet`(lostcancel) が効く。

### 5-1. `sql.Rows.Close()` 忘れ → コネクションプール枯渇
- **原因**：Rowsを閉じないと接続がプールに返らず、`SetMaxOpenConns` 上限で以降のクエリが待つ

```go
// Before: Close忘れ（早期returnで特に漏れる）。接続が返らない
rows, _ := db.QueryContext(ctx, q)
for rows.Next() { ... }

// After: defer で確実に閉じ、エラーも拾う
rows, err := db.QueryContext(ctx, q)
if err != nil { return err }
defer rows.Close()
for rows.Next() { ... }
return rows.Err() // ループ中断エラーの取りこぼし防止
```

### 5-2. `http.Response.Body` の Close / 読み切り忘れ → 接続が再利用されない
- **原因**：Bodyを閉じない・読み切らないと keep-alive が効かず毎回新規接続（fdリーク）

```go
// Before
resp, _ := httpClient.Do(req)
json.NewDecoder(resp.Body).Decode(&v) // 途中まで読むとBodyが残る

// After: 読み切って閉じる → コネクション再利用が効く
resp, err := httpClient.Do(req)
if err != nil { return err }
defer func() {
    io.Copy(io.Discard, resp.Body) // 残りを読み捨て
    resp.Body.Close()
}()
```

### 5-3. `context` の cancel 忘れ → goroutine / タイマーリーク
- **原因**：`WithCancel`/`WithTimeout` の cancel を呼ばないと内部リソースが回収されない

```go
// Before: cancelを捨てている（go vet が警告）
ctx, _ := context.WithTimeout(ctx, time.Second)

// After: 必ず defer cancel()
ctx, cancel := context.WithTimeout(ctx, time.Second)
defer cancel()
```

### 5-4. その他の定番
```go
f, err := os.Open(path); if err != nil { return err }; defer f.Close()
t := time.NewTicker(time.Second); defer t.Stop()   // Ticker/Timer は Stop
stmt, err := db.PrepareContext(ctx, q); ...; defer stmt.Close() // Stmt
// gRPC: ストリームは受信完了まで読む / ClientConn はアプリ終了時に Close
```

> 原則：**「取得したら、その場で `defer Close()`」** をワンセットで書く。
> 早期returnやエラー分岐が増えるほど漏れやすいので、defer で先に予約してしまうのが安全。

### 5-5. goleak で「リークを自動検出」する

`go.uber.org/goleak` は、テスト終了時に**残っているgoroutineを検出**してくれる。CIに入れれば
「Close/cancel忘れ」が**回帰テストで自動的に落ちる**状態を作れる。

```sh
go get go.uber.org/goleak
```

**パターンA：パッケージ全体をまとめて検査（`TestMain`）** ← まずはこれが手軽
```go
package registration

import (
    "testing"
    "go.uber.org/goleak"
)

func TestMain(m *testing.M) {
    // このパッケージの全テスト終了後にgoroutineリークを検査する
    goleak.VerifyTestMain(m)
}
```

**パターンB：特定テストだけ検査（`defer`）** ← リークを疑う箇所をピンポイントで
```go
func TestRegister_NoLeak(t *testing.T) {
    defer goleak.VerifyNone(t) // このテスト終了時点で余分なgoroutineが無いことを検証

    // ... context をキャンセルし忘れる / Body を閉じ忘れるコードがあると FAIL する
}
```

**「既知の常駐goroutine」を無視する（誤検知対策）**
`database/sql` のコネクションプールや gRPC、テスト基盤（testcontainers 等）は、
アプリ起動時からバックグラウンドで goroutine を持つ。これらを"リーク"と誤検知しないよう除外する。
```go
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m,
        // 関数名で個別に無視（例：sqlのコネクション回収ループ）
        goleak.IgnoreTopFunction("database/sql.(*DB).connectionOpener"),
        goleak.IgnoreAnyFunction("go.opencensus.io/stats/view.(*worker).start"),
    )
}
```
```go
// あるいは「セットアップ後の状態を基準」にして、それ以降に増えた分だけを見る
func TestWithDB(t *testing.T) {
    // DB接続などを先に張ってから…
    opt := goleak.IgnoreCurrent() // 今動いているgoroutineを"正常な背景"として記録
    defer goleak.VerifyNone(t, opt)
    // ... テスト本体（ここで増えたgoroutineだけがリーク判定対象）
}
```

> 運用のコツ：
> - まず**リークが無いことが分かっている小さなパッケージ**から `TestMain` を入れて、緑を確認。
> - 誤検知（背景goroutine）は `IgnoreTopFunction` で潰す。潰しすぎず、**本物のリークは拾える**バランスに。
> - これ自体が良いブログネタ：「goleakを入れたら context の cancel 忘れが1件見つかった」は
>   "計測して直した" ストーリーとして成立する。

---

## 進め方（Q1の型）

1. `pprof` と `trace` を仕込む → k6 で負荷をかける
2. **CPU profile を最初に見る**：CPUが暇なら「待ち律速」→ ①③、CPUが忙しいなら ②
3. 疑わしい1つを **EXPLAIN ANALYZE / heap / mutex** など該当プロファイルで裏取り
4. 直す → **同じ負荷で再計測** → before/after を数値表に
5. その1件を **ブログ化**（ロードマップのブログ枠も同時に埋まる）

> 黄金律：**「1度に1つだけ変えて、都度計測」**。まとめて直すと何が効いたか分からなくなる。
> そして **早すぎる最適化はしない** — プロファイルで「上位」に出た所だけ直す。
