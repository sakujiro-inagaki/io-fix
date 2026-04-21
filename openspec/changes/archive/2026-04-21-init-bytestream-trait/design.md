## Context

Fix 言語圏では I/O は `Std::IO::IOHandle` を中心に据えた API になっている（`read_bytes`, `read_n_bytes`, `write_bytes`, `flush`, `close_file` 等）。一方で TLS 接続を扱う `openssl-fix` は `SslConnection` という独自の型を持ち、`Connection::read` / `Connection::write` / `Connection::close` という API 形状で提供されている（`../openssl-fix/src/Openssl/Connection.fix` 参照）。両者を同一の呼び出し側コードで扱うためには、上位の型クラスで抽象化するしかない。

本ライブラリ `io-fix` は、まさにこの「バイトストリームの最小抽象」だけを担当する層として独立させる。Minilib 等の既存ライブラリを避けるのはユーザーの明示的な方針であり、採用する依存は Fix 標準 `Std` のみ。

## Goals / Non-Goals

**Goals:**
- `ByteStream` trait を 5 メソッド（`read_bytes`, `read_n_bytes`, `write_bytes`, `flush`, `close`）で定義し、シグネチャを `Std::IO` の対応関数に完全一致させる。
- `Std::IO::IOHandle` の `ByteStream` インスタンスが Std 関数の薄いラッパーに留まること（各実装は 1 行）。
- trait 上で汎用に書けるユーティリティを最小限だけ追加: `read_until`, `read_to_end`, `copy_n`。全てに DoS 防止のための上限バイト数引数を必須とする。
- 公開 API が `../openssl-fix` 側の `Connection::read` / `Connection::write` / `Connection::close` に形状として揃っていて、`SslConnection : ByteStream` 実装を将来 0 か 1 行のアダプタで足せるようにすること。
- 全体のコード行数を 200 行未満に収める。
- `fix test` がグリーンになるテストスイートを整える。

**Non-Goals:**
- 独自エラー型の導入（`IOFail` の `ErrMsg` を流用）。
- バッファリング機構の実装（`IOHandle` は FILE* レベルで stdio バッファ済み。TLS 側も OpenSSL が面倒を見る）。
- 具体的な I/O バックエンド実装（TCP / TLS / インメモリ等は他リポジトリの責務）。
- `Seek` 相当の位置制御トレイト（HTTP クライアント用途では不要）。
- `read_line` の再実装（Std に既存。trait 上で必要なら HTTP 側で `read_until` を呼べば足りる）。
- 非同期 I/O。

## Decisions

### 1. trait のメソッドは 4 つに絞る
`read_up_to` / `write_bytes` / `flush` / `close` の 4 つ。Std の `is_eof` は trait には入れない（`read_up_to` が空配列を返したら EOF、という Std の規約を採用するため二重表現を避ける）。`read_line` も入れない（改行固定のセマンティクスが trait の最小性に合わない）。

「ちょうど n バイト読む」セマンティクスは trait から外し、`Io::read_exact : [a : ByteStream] I64 -> a -> IOFail (Array U8)` という trait 外の自由関数として `Io` 名前空間に実装する（`read_up_to` をループ呼び出し）。理由は (a) Std にも同名 `read_n_bytes` があるが意味は「最大 n」であり、trait に `read_n_bytes` を置くと Std と名前衝突+意味不一致で混乱する、(b) `read_up_to` のループとして素直に書ける、の 2 点。

**却下案**: 2 メソッドだけ（`read_up_to` と `write_bytes`）にして `flush` と `close` も全部トレイト外のユーティリティにする案。メリットはインスタンス実装の手軽さだが、`close` のリソース解放セマンティクスは実装側に隠蔽されるべきものであり、外から作り直すと Std のネイティブ実装（FILE* に最適化されている可能性）を捨てることになる。`flush` も同様。よって 4 メソッドを採用。

### 2. シグネチャは openssl-fix の Connection API に揃える（Std::IO と完全一致ではない）
ハンドル（`a`）は第 2 引数（handle-last）。これは `../openssl-fix/src/Openssl/Connection.fix` の `read : I64 -> SslConnection -> IOFail (Array U8)` / `write : Array U8 -> SslConnection -> IOFail I64` / `close : SslConnection -> IO ()` と整合させるため。将来 `impl SslConnection : Io::ByteStream` を書くとき、trait メソッドが `Connection::read` / `Connection::write` / `Connection::close` にそのまま被さる。

当初案では「Std::IO の関数シグネチャに完全一致させる」と書いていたが、実際の Std::IO API を確認した結果（task 1.3）以下の乖離が判明したため撤回した:

- `Std::IO::read_bytes : IOHandle -> IOFail (Array U8)` は「全バイト読む」動作で、カウント引数がない。trait で同名を「最大 n バイト」の意味に使うと意味が逆転するため、trait 側のメソッド名は `read_up_to : I64 -> a -> IOFail (Array U8)` とする。delegation 先は `Std::IO::read_n_bytes`（「最大 n バイト」の方）。
- `Std::IO::read_n_bytes : IOHandle -> I64 -> IOFail (Array U8)` はハンドル先頭で、しかもドキュメント上は「最大 n」であって「ちょうど n」ではない。trait から `read_n_bytes` は外し、exactly-n のセマンティクスは `Io::read_exact` 自由関数に移した。
- `Std::IO::flush : IOHandle -> IO I32` は `IO I32` を返すが、trait の `flush : a -> IOFail ()` は `Std::IO::flush(h).lift.map(|_| ())` の 1 行ラムダで変換する。関数参照そのものではないが、薄い変換 1 行に留める。
- 引数順: Std::IO はハンドル先頭、trait はハンドル末尾。instance 実装はラムダで引数を入れ替える（やはり 1 行）。

結論として `impl IOHandle : ByteStream` の各メソッド実装はほぼ 1 行のラムダラッパー（引数順の入れ替え、または `IO I32 → IOFail ()` への lift+map）となる。direct delegation（関数参照そのもの）ではないが、許容範囲として 1 メソッドあたり 1 式に収める。

**却下案**: 「引数順を `a -> I64 -> ...` にすれば `h.read_up_to(n)` のように書きやすい」。しかし Fix は `|>` とドット記法の両方で書けるので、openssl-fix 側に揃えるほうが将来の `SslConnection : ByteStream` アダプタが 0 行で済む。

### 3. `close` は `IO ()` を返す（`IOFail` ではない）
Std の `close_file : IOHandle -> IO ()` に合わせる。クローズ失敗を型で区別しない設計は、`with_file` 系のブラケット解放で失敗を握りつぶせる利点がある。

### 4. `Io` 名前空間のユーティリティは 4 本
`read_exact`, `read_until`, `read_to_end`, `copy_n`。`read_exact` は n 自体が上限として機能し、残り 3 本はすべて上限バイト数を必須引数にして、信頼できない入力（HTTP ヘッダ、TLS ストリーム）からの無限読みを型レベルで防ぐ。
- `read_exact` は `read_up_to(n - 取得済み, h)` をループし、空配列（EOF）に当たって n に達しなければ `IOFail::throw` する。trait メソッドから格上げした分、`read_until` / `read_to_end` と同じ実装骨子で統一できる。
- `read_until` は 1 バイトずつ `read_up_to(1, h)` する素朴実装で十分（IOHandle は stdio バッファ済み、TLS は HTTP ヘッダ程度のサイズでは無視できるコスト）。
- `read_to_end` は `read_up_to(chunk, h)` で空配列を得たら終了。
- `copy_n` は読み書きどちらも `ByteStream`。

**却下案**: ユーティリティを増やす（`peek`, `read_line`, `skip` 等）。今回は HTTP が唯一のユースケースなので、使う関数だけを選別して最小化する。

### 5. モジュール構成は 2 ファイル
`src/Io.fix`（公開ファサード）と `src/Io/ByteStream.fix`（trait 定義と IOHandle インスタンス）。`openssl-fix` の `src/Openssl/Connection.fix` 相当の階層化を踏襲。

### 6. エラーは `IOFail` で統一
`read_until` の上限超過も「上限を超えた」という ErrMsg を `IOFail::throw` で投げる。`read_exact` が n バイト集まる前に EOF に達した場合、および `read_to_end` の上限超過も同様に `IOFail::throw` で投げる。呼び出し側は `to_result` で拾える。独自のエラー ADT は導入しない。

## Risks / Trade-offs

- [trait 定義の衝突リスク] → Std を含む他ライブラリに同名 `ByteStream` が既にあると衝突する。→ Mitigation: `Io::ByteStream` と名前空間で限定、import 側で明示的に書かせる。現状 Std には無いことを確認してから進める。
- [`read_until` の性能] → TLS のような内部バッファ無しストリームで 1 バイトずつの呼び出しは高コスト。→ Mitigation: HTTP ヘッダ程度の小サイズ用途に限定。大容量ボディには `read_to_end` / `copy_n` を使い、バッファリングは上位の HTTP ライブラリ側で担当する前提を README に明記する。
- [`close` の再呼び出し] → 同じハンドルを 2 回 `close` すると FILE* の二重解放相当が起こる可能性。→ Mitigation: Std::IO の挙動をそのまま踏襲する旨をドキュメントに書き、二重クローズの責任は呼び出し側に残す（本 trait の責務ではない）。
- [Std API の将来的な変更] → Std のシグネチャが変わると本 trait もアップデート必須。→ Mitigation: インスタンス実装が 1 行ずつの委譲なので、差分追従のコストは最小。

## Migration Plan

- 新規リポジトリ（`openspec/specs/` にまだ何も無い）であり、後方互換は不要。
- 実装完了後、下流ライブラリ（`../openssl-fix` の `SslConnection`）が `ByteStream` を実装するための PR を別途起票する（本変更のスコープ外）。

## Open Questions

- 本 trait を将来的に `openssl-fix` に直接インスタンス実装を書くか、それとも `io-fix` 側に「openssl-fix 連携用アダプタ」を置くか。現時点では `openssl-fix` 側で `impl SslConnection : Io::ByteStream` を書く前提（逆依存を避けるため）。本変更完了時に README で明記する。
