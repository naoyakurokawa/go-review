# Go らしさ 観点チェックリスト
`SKILL.md` から参照される詳細リファレンス。各観点は [Effective Go](https://go.dev/doc/effective_go) / [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) / [Google Go Style Guide](https://google.github.io/styleguide/go/) / [Dave Cheney](https://dave.cheney.net/practical-go) ・[Rob Pike](https://go-proverbs.github.io/) らの原典に基づく。原典 URL は末尾の[参考リンク](#参考リンク原典)を参照。

各観点の見出しから、**悪い例 / 良い例の具体コード**を `examples/` 配下にまとめてある(各章の 📝 リンク)。指摘の修正案を示すときに参照・引用する。

## 1. ネーミング
> 📝 悪い例 / 良い例: [examples/01-naming.md](examples/01-naming.md)
- [ ] スコープの広さに名前の長さを合わせる(短いスコープは `i`/`v`、広いスコープは説明的に)
- [ ] 型情報を名前に入れない(`usersMap` → `users`)。同じ型でも意味で区別する
- [ ] 慣用名(`ctx`/`err`/`r`/`w`/`buf`/`s`)。レシーバ名は型の 1〜2 文字略称で全メソッド統一
- [ ] MixedCaps(snake_case/ALL_CAPS 禁止)。頭字語は全大文字(`HTTPClient`/`ParseURL`)。定数も MixedCaps、値ではなく役割で命名
- [ ] getter に `Get` を付けない(`u.Name()`)。特別な制御が不要なら Getter/Setter より公開フィールド
- [ ] 1 メソッド interface は `-er`(`Reader`)、複数メソッドは名詞(`Conn`/`Repository`)。`IReader`/`WriterInterface` 禁止
- [ ] 名前で語れることはコメントにしない(コメントに名前が隠れていたら名前を直す)。What は名前、Why はコメント

## 2. エラー
> 📝 悪い例 / 良い例: [examples/02-errors.md](examples/02-errors.md)
- [ ] Errors are values。`if err != nil` のガード節でハッピーパスを左端に保つ
- [ ] デフォルトは **opaque error**(`fmt.Errorf` で文脈付与)。sentinel(`ErrXxx`)/ error type(`XxxError`)は呼び出し側が区別する必要があるときだけ
- [ ] 判定は `errors.Is`/`errors.As`(`==` 直接比較・型アサーション禁止、wrap で壊れる)。Go 1.20+ `errors.Join`、1.26+ `errors.AsType`
- [ ] `%w` で Wrap(`%v` は元エラーを失う)。メッセージは小文字始まり・句点なし・`failed to`/`error` 接頭辞なし(「何をしようとしたか」だけ)
- [ ] **エラーは一度だけ処理**(log + return の二重処理禁止)。中間層は Wrap して return、ログは最上位(`main`/handler/interceptor)のみ
- [ ] 書き込みを伴う `Close` のエラーを握り潰さない(named return + defer、または `errors.Join`)。読み取り専用 Close は `_ =` で明示無視可
- [ ] nil interface の罠(`var err *XxxError` を nil のまま返さない、明示的に `return nil`)
- [ ] `panic`/`log.Fatal` は `main` 内に限定。ライブラリ・goroutine 内で panic しない
- [ ] エラーを存在しないものとして定義(API 設計でエラーを減らす)。ただし安易なフォールバック(握り潰し)とは区別する

## 3. 分岐とループ
> 📝 悪い例 / 良い例: [examples/03-control-flow.md](examples/03-control-flow.md)
- [ ] ガード節で異常系を先に弾き、`else` を避けて正常系をフラットに(Line of sight)。複雑な条件は名前付き変数に抽出
- [ ] `if-else` チェーンが長ければ `switch`。case 末尾の冗長な `break` は書かない、複数 case はカンマ区切り(`fallthrough` はまず疑う)
- [ ] `switch`/`select` 内の `break` は外側の `for` を抜けない(ラベル付き break)
- [ ] `for range` の値はコピー。要素を変更するならインデックスアクセス(`accounts[i].X`)
- [ ] `defer` で open/close を近接。引数は defer 文時点で評価、複数は LIFO。**ループ内 defer 禁止**(FD/コネクション枯渇 → 別関数に切り出す)
- [ ] Naked Return は小さい関数のみ(原則は明示的に `return x, nil`)。名前付き戻り値は godoc・defer 内変更の用途

## 4. 型とデータ構造
> 📝 悪い例 / 良い例: [examples/04-types.md](examples/04-types.md)
- [ ] **ゼロ値を有用に設計**(`var mu sync.Mutex` で即使える)。ゼロ値の有用性は推移的。外部リソースを持つ型は `New` で
- [ ] struct リテラルはフィールド名指定、ゼロ値フィールドは省略、ポインタは `&T{}`(`new(T)` 不可)
- [ ] レシーバ型: 変更あり/Mutex 含む/大きい → ポインタ。map・func・chan は参照なので不要。同一型でレシーバ型を混在させない。数バイト節約のためのポインタ引数禁止
- [ ] 初期値あり `:=`、ゼロ値 `var`。`:=` のシャドーイングに注意(外側変数を更新したいなら `var`+`=`)
- [ ] 空 slice は `var s []T`(`[]T{}` ではない)、空判定は `len(s)==0`。nil map への書き込みは panic(`make` で初期化)。存在判定は comma-ok。Go 1.21+ `slices`/`maps`。共有配列の `append` 罠はフルスライス式 `s[:n:n]`
- [ ] enum は独自型 + `iota`(型安全)。未設定を区別するなら `iota+1`。`String()` 実装か文字列ベース enum

## 5. インターフェースと API 設計
> 📝 悪い例 / 良い例: [examples/05-interfaces.md](examples/05-interfaces.md)
- [ ] **Small Interfaces**(理想は 1 メソッド)。合成で大きな振る舞いを表現(`io.ReadWriter`)
- [ ] **インターフェースは使う側のパッケージで定義**(実装側に「モック用」interface を置かない)。利用者が異なる型を渡さないならそもそも interface 不要
- [ ] **Accept interfaces, return structs**。先回りインターフェース禁止(実装が 1 つなら具象型を返す)。例外: アルゴリズム差し替え(`crc32.NewIEEE`)
- [ ] ゼロ値で使えない型に `New`(map 初期化・必須引数・バリデーション)。命名は `New`/`NewXxx`、失敗しうるなら `(*T, error)`、回復不能なら `Must`
- [ ] エクスポート最小化(迷ったら非公開)。Mutex/他型の embed で公開 API が漏れないように(非公開フィールド + 委譲)。`var _ Iface = (*T)(nil)` で準拠検証(依存方向に注意)
- [ ] リソースは `io.Closer` か `func()` cleanup を返し、doc に明記。テストヘルパーは `t.Cleanup`

## 6. パッケージ
> 📝 悪い例 / 良い例: [examples/06-packages.md](examples/06-packages.md)
- [ ] パッケージ名は小文字単一語、「何を提供するか」で命名。stutter 禁止(`user.Service`、not `user.UserService`)
- [ ] フラット構造。`cmd/` は `main`→`run()` 委譲(`os.Exit`/`log.Fatal` は `main` のみ)。`internal/` は必要時。ファイル分割は読みやすさ基準
- [ ] 循環依存を避ける(interface で依存逆転 / 共通型を第 3 パッケージへ抽出 / 統合)
- [ ] **グローバル状態と `init()` を避ける**(明示的に依存を渡す = DI)。`init()` 許容は決定論的・副作用なしの登録/テーブル構築のみ。`flag` 定義は `main` のみ
- [ ] **`util`/`common`/`helper`/`base`/`misc`/`types` パッケージを作らない**(機能で命名。1 箇所なら使う側に置く)
- [ ] 依存を最小に(`A little copying is better than a little dependency`)。間違った抽象化より少しの重複。依存は推移的にリスクを負う

## 7. テスト
> 📝 悪い例 / 良い例: [examples/07-testing.md](examples/07-testing.md)
- [ ] テーブルドリブン + `t.Run` サブテスト(ただしテーブル内に条件分岐が増えたら別 Test 関数に分割)
- [ ] `_test.go` は同ディレクトリ、`testdata/` はフィクスチャ。`Test` 関数名は識別子(`TestXxx_Case`)、サブテストにインデックス番号 NG。ヘルパーは先頭で `t.Helper()`
- [ ] サブテスト名(`t.Run` の第 1 引数)は原則 identifier 的に短く(書籍 7-2)。ただし**チームの方針として「テストを活きた仕様書にする」ことを選ぶなら、日本語で「◯◯の場合、◯◯となること」形式**にするのも有力な選択肢
  - その場合は入力条件(◯◯の場合)と期待される振る舞い(◯◯となること)の両方を 1 文に含める。例: `t.Run("残数 0 で申込んだ場合、ErrSoldOut となること", ...)`
  - **どちらを採るかはそのリポジトリの既存慣習に合わせる**(隣接テストが日本語仕様文ならそれに、識別子スタイルならそれに揃える)。`go test -run` でのフィルタには `Test` 関数名を使う
- [ ] 失敗メッセージは「関数名・入力・got・want」(`Reverse(%q) = %q, want %q`)。基本 `t.Error`、致命的だけ `t.Fatal`。大きい構造体は `cmp.Diff`(`-want +got`)
- [ ] モックは最終手段(本物 = `httptest`/Docker を優先)。interface は呼び出し側で定義。テストダブルは振る舞いで命名(`AlwaysDeclines`)。多くは Stub/Fake で足りる
- [ ] change detector を避ける(文字列完全一致・エラー文言比較ではなく構造体比較・`errors.Is`/`As`)。バグ修正は回帰テストを先に追加。カバレッジは目標ではない

## 8. コメント
> 📝 悪い例 / 良い例: [examples/08-comments.md](examples/08-comments.md)
- [ ] What/How/**Why** のうち最も価値が高いのは **Why**(コードに書けない意図・背景・「なぜそうしなかったか」)
- [ ] エクスポート名に doc comment(対象名で始まる完全な文、`//` 行コメント)。bool は `reports whether`。並行安全性を明記。`Package xxx`/`Command xxx` で始める
- [ ] doc comment に実装詳細を書かない(利用者視点、詳細は関数本体内に)。名前の繰り返し・自明なコメント・読みにくさの取り繕いは NG(コードを直す)。Signal Boost(正しいコードの誤読防止)は有用
- [ ] Go 1.19+ doc 構文(`// # Heading`、`[Name]` Doc Links、`Deprecated:` は代替を明示)
- [ ] 公開 API には Example テスト(コンパイル・実行される生きたドキュメント)。`doc.go` でパッケージの表紙

## 9. 並行処理
> 📝 悪い例 / 良い例: [examples/09-concurrency.md](examples/09-concurrency.md)
- [ ] Concurrency ≠ Parallelism。fire-and-forget 禁止、起動した goroutine は必ず完了を待つ。**同期関数を優先**(並行性の判断は呼び出し側に委ねる)
- [ ] channel は非バッファか size 1 が基本(N には根拠を)。方向を型で(`chan<-`/`<-chan`)。close は送信側、受信は `for range`。複数送信者は `WaitGroup` 後に 1 箇所で close
- [ ] `select` でタイムアウト/キャンセル。ループ内 `time.After` 回避(`NewTimer`+`Reset`)、ビジーウェイトな `default` 回避。`time.Sleep` より `select`+`ctx.Done()`
- [ ] Mutex は embed せずフィールド、ポインタレシーバ(コピー禁止)。完了待ちは `WaitGroup`(Go 1.25+ `wg.Go`)、エラー伴うなら `errgroup`(`WithContext`/`SetLimit`)。初期化 1 回は `sync.Once`、単一値は `atomic`
- [ ] `context.Context` は第 1 引数(構造体に保存しない)。`defer cancel()`、作った ctx を渡し忘れない。`context.Value` はリクエストスコープのメタデータのみ・キーは非公開型。カスタム Context 型を作らない
- [ ] **goroutine リーク防止**(`Never start a goroutine without knowing when it will stop`)。`Stop`/`Shutdown` でライフサイクル管理、`init()` で goroutine 起動しない。`go test -race`
- [ ] データフローなら channel、データ保護なら Mutex。迷ったら Mutex から始める(`Channels orchestrate; mutexes serialize`)

## 参考リンク(原典)

本チェックリストが典拠とする一次資料。

### 公式スタイルガイド
- **Effective Go** — https://go.dev/doc/effective_go
- **Go Code Review Comments** — https://go.dev/wiki/CodeReviewComments
- **Go Doc Comments**(8 章)— https://go.dev/doc/comment
- **Google Go Style Guide** — https://google.github.io/styleguide/go/
  - Style Decisions — https://google.github.io/styleguide/go/decisions
  - Best Practices — https://google.github.io/styleguide/go/best-practices
- **Uber Go Style Guide** — https://github.com/uber-go/guide/blob/master/style.md

### Rob Pike
- **Go Proverbs** — https://go-proverbs.github.io/
- "Go at Google: Language Design in the Service of Software Engineering" — https://go.dev/talks/2012/splash.article
- "Concurrency is not Parallelism"(9 章)— https://go.dev/blog/waza-talk

### Dave Cheney
- **Practical Go** — https://dave.cheney.net/practical-go
- "SOLID Go Design"(5・6 章)— https://dave.cheney.net/2016/08/20/solid-go-design
- "Errors are Values"(2 章)— https://go.dev/blog/errors-are-values
- ブログ — https://dave.cheney.net/

### その他(各観点で引用)
- Andrew Gerrand "What's in a name?"(1 章)— https://go.dev/talks/2014/names.slide
- Go Blog "Package names"(6 章)— https://go.dev/blog/package-names
- Go Wiki "TableDrivenTests"(7 章)— https://go.dev/wiki/TableDrivenTests
- Go Blog "Go Concurrency Patterns: Context"(9 章)— https://go.dev/blog/context

### 書籍
- たけがみまさき『Go Review Guide Guide — 51 の観点から目指す Go らしさの極北』(本チェックリストの直接の出典)
