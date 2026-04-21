## Why

HTTP クライアント/サーバーを書くには「平文の TCP 接続」と「TLS でラップされた接続」の両方を、読み書きの型で区別せず一本のコードで扱える抽象が要る。Fix の `Std::IO::IOHandle` はファイル・ソケット・標準入出力を共通化してくれるが、`openssl-fix` の `SslConnection` のような IOHandle ではないバイトストリームは含まれない。よって、どちらにも被せられる最小の型クラス層を別ライブラリとして切り出す必要がある。

## What Changes

- 新規ライブラリ `io-fix` をリポジトリルートに作成する（`fixproj.toml`, `README.md`, `src/`, `tests/`）。
- `ByteStream` trait を導入し、`read_up_to` / `write_bytes` / `flush` / `close` の 4 メソッドを要求する。シグネチャはハンドル末尾引数で `../openssl-fix/src/Openssl/Connection.fix` の `Connection::read` / `write` / `close` に揃える（Std::IO とは引数順・戻り型が一部異なるため完全一致ではない — 詳細は design.md §2）。
- `Std::IO::IOHandle` に対する `ByteStream` インスタンスを提供し、各メソッドは Std の対応関数を呼ぶ 1 行のラムダラッパー（引数順入れ替え、または `flush` の `IO I32 → IOFail ()` 変換）とする。
- trait 上で動くユーティリティ `read_exact` / `read_until` / `read_to_end` / `copy_n` を `Io` 名前空間に追加する。`read_exact` は n 自体が上限として機能し、残りはすべて DoS 防止のため上限バイト数を必須引数とする。「ちょうど n バイト」セマンティクスは trait メソッドではなくこの自由関数 `read_exact` として提供する（Std の `read_n_bytes` は「最大 n」であり同名衝突を避けるため）。
- 依存は Std のみ。Minilib や独自エラー型は導入しない（エラーは `IOFail` を流用）。
- `fix test` でグリーンになるテストを追加する（IOHandle を経由した trait 呼び出し、`read_until` の `\r\n` 検出、上限超過エラー、`read_to_end` の EOF 動作、`read_exact` の短読み失敗）。

## Capabilities

### New Capabilities
- `byte-stream-trait`: バイト列を読む・書く・閉じるストリーム抽象の trait 定義、IOHandle インスタンス、および trait 上のユーティリティ関数。

### Modified Capabilities
<!-- 既存 spec なし -->

## Impact

- 新規プロジェクトを `/Users/s-inagaki/dev/io-fix/` 配下に立ち上げる。
- 依存: Fix 標準ライブラリ `Std` のみ。
- 下流: 将来の HTTP ライブラリおよび `../openssl-fix`（`SslConnection : ByteStream` を実装予定）が本 trait を使う前提で API 形状（`read` / `write` / `close`）が整合していること。
- コードサイズ上限 200 行（簡潔さが設計目標）。
