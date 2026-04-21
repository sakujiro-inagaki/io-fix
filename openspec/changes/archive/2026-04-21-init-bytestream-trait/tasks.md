## 1. Project scaffolding

- [x] 1.1 Write `fixproj.toml` declaring project name `io-fix`, version, and `Std` as the sole dependency (no Minilib, no third-party libs)
- [x] 1.2 Create the source tree skeleton: `src/Io.fix`, `src/Io/ByteStream.fix`, `tests/IoTest.fix`
- [x] 1.3 Verify the Std API shapes referenced by this change (`read_bytes`, `read_n_bytes`, `write_bytes`, `flush`, `close_file`, `with_file`, `IOFail::throw`, `IOFail::to_result`) against the Fix docpage and record any deviations found. **Deviations found and resolved in design/spec updates (2026-04-21):** (a) `Std::IO::read_bytes` reads all bytes with no count arg — trait method renamed to `read_up_to` and delegated to `Std::IO::read_n_bytes`; (b) `Std::IO::read_n_bytes` has handle-first arg order and "at most n" semantics (not "exactly n") — trait's `read_n_bytes` removed; exactly-n moved to free function `Io::read_exact`; (c) `Std::IO::flush` returns `IO I32`, adapted via `lift.map(|_| ())` to `IOFail ()`; (d) all Std::IO methods put handle first, trait puts handle last (openssl-fix alignment) — wrapped via arg-flipping lambdas.
- [x] 1.4 Skim `../openssl-fix/README.md` and `../openssl-fix/src/Openssl/Connection.fix` to confirm `Connection::read` / `Connection::write` / `Connection::close` signatures, so the new trait shape lines up with a future `SslConnection` instance. **Confirmed:** `read : I64 -> SslConnection -> IOFail (Array U8)`, `write : Array U8 -> SslConnection -> IOFail I64` (returns bytes-written; the adapter will discard the I64 to match `ByteStream::write_bytes`'s `IOFail ()`), `close : SslConnection -> IO ()`.

## 2. Trait definition

- [x] 2.1 In `src/Io/ByteStream.fix`, declare `module Io::ByteStream;` and define the `ByteStream` trait with **four** methods (`read_up_to`, `write_bytes`, `flush`, `close`) using signatures aligned with `openssl-fix`'s `Connection::read`/`write`/`close` (handle-last). Specifically: `read_up_to : I64 -> a -> IOFail (Array U8)`, `write_bytes : Array U8 -> a -> IOFail ()`, `flush : a -> IOFail ()`, `close : a -> IO ()`.
- [x] 2.2 In the same file, provide `impl Std::IO::IOHandle : ByteStream` where each method body is a short lambda wrapper (single expression) around the corresponding `Std::IO` function. Permitted adaptations: argument reorder (Std's handle-first → trait's handle-last) and `IO I32 → IOFail ()` via `.lift.map(|_| ())` for `flush`. No buffering, retry, or custom validation. **Note:** implemented via `Std::IO::flush(h).forget.lift` which is equivalent and more concise than `.lift.map(|_| ())`.

## 3. Utility functions

- [x] 3.1 In `src/Io.fix`, declare `module Io;`, re-export the trait from `Io::ByteStream`, and open an `Io` namespace for utilities
- [x] 3.2 Implement `Io::read_exact : [a : ByteStream] I64 -> a -> IOFail (Array U8)` — loop on `read_up_to(n - acquired, h)` until exactly `n` bytes are accumulated; fail via `IOFail::throw` if the underlying stream returns an empty array (EOF) before `n` bytes are reached
- [x] 3.3 Implement `Io::read_until : [a : ByteStream] Array U8 -> I64 -> a -> IOFail (Array U8)` — accumulate bytes via `read_up_to(1, h)`, stop when the buffer tail matches the delimiter (include it in the result), `IOFail::throw` when accumulated size would exceed `max_bytes`, and also fail with a clear `IOFail` on EOF before a match
- [x] 3.4 Implement `Io::read_to_end : [a : ByteStream] I64 -> a -> IOFail (Array U8)` — loop on `read_up_to(chunk, h)` until an empty array is returned, enforce the `max_bytes` bound
- [x] 3.5 Implement `Io::copy_n : [r : ByteStream, w : ByteStream] I64 -> r -> w -> IOFail I64` — read from source via `read_up_to`, write to destination via `write_bytes`, return total bytes copied, stop at either the `n` limit or source EOF

## 4. Tests

- [x] 4.1 In `tests/IoTest.fix`, add a helper that opens a temporary file via `Std::IO::with_file` for round-trip tests
- [x] 4.2 Add a test that writes bytes via `ByteStream::write_bytes`, reopens the file, and reads them back via `ByteStream::read_up_to` and `Io::read_exact`, asserting equality
- [x] 4.3 Add a test for `Io::read_until` detecting `\r\n` correctly (including the delimiter in the returned buffer, leaving subsequent bytes unread)
- [x] 4.4 Add a test that `Io::read_until` fails with `IOFail` when `max_bytes` is exceeded before the delimiter appears
- [x] 4.5 Add a test that `Io::read_to_end` returns all bytes up to EOF when within `max_bytes`, and fails when the limit is crossed
- [x] 4.6 Add a test that `Io::read_exact` fails with `IOFail` when EOF is reached before `n` bytes have been accumulated
- [x] 4.7 Run `fix test` and confirm the suite is green

## 5. Documentation and finalization

- [x] 5.1 Write `README.md` covering: scope/non-scope, rationale vs `Std::IO` alone (TLS is not `IOHandle`, plus `Std::IO::read_bytes` has different semantics from the trait's `read_up_to`), an `IOHandle` usage example that calls a trait method, and a note that `openssl-fix` will provide `impl SslConnection : Io::ByteStream` in a follow-up change
- [x] 5.2 Run a line-count check on `src/**/*.fix` (excluding blanks and comments) and confirm the total is strictly under 200 lines; if over, simplify rather than split. **Measured: 79 non-blank, non-comment lines (well under 200).**
- [x] 5.3 Final review: confirm every method body in the IOHandle instance is a single-expression lambda wrapper (arg-flip and/or `IO I32 → IOFail ()` lift only — no extra logic), and that no custom error type was introduced. **Confirmed:** `read_up_to`/`write_bytes`/`close` are arg-flip lambdas; `flush` is `|h| Std::IO::flush(h).forget.lift` (adapter from `IO I32` to `IOFail ()`). Only `IOFail` / `ErrMsg` (= `String`) are used for errors — no custom error ADT.
