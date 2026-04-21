# byte-stream-trait Specification

## Purpose

Define a minimal, byte-oriented stream abstraction (`Yaynu.Io.ByteStream::ByteStream`) and a small set of utility functions so that callers can write code that works uniformly against any stream implementation (plain `Std::IO::IOHandle`, future TLS connections, etc.) without depending on a concrete handle type.

The library is distributed under the registry name `io` and, for this initial release, all modules live under the `Yaynu.Io` namespace so it can ship alongside the rest of the yaynu project before being promoted to a standalone top-level namespace.

## Requirements

### Requirement: ByteStream trait definition
The library SHALL define a public trait `Yaynu.Io.ByteStream::ByteStream` that abstracts byte-oriented read/write/close operations over any handle type. The signatures are aligned with `openssl-fix`'s `Openssl.Connection` API shape (handle as the last argument), not with `Std::IO`'s argument order.

The trait MUST declare exactly the following four methods:

- `read_up_to : I64 -> a -> IOFail (Array U8)` — Read up to `n` bytes. An empty returned array indicates EOF. (Named `read_up_to` rather than `read_bytes` to avoid name collision with `Std::IO::read_bytes`, which reads **all** remaining bytes and takes no count argument.)
- `write_bytes : Array U8 -> a -> IOFail ()` — Write the entire given byte array.
- `flush : a -> IOFail ()` — Flush any stream-local buffer; no-op for unbuffered streams. The result is `IOFail ()` even though `Std::IO::flush` returns `IO I32`; the `IOHandle` instance adapts this via a one-line `lift.map(|_| ())` wrapper.
- `close : a -> IO ()` — Release underlying resources. The result is `IO ()` (not `IOFail`) to match `Std::IO::close_file` and `Openssl.Connection::close`.

The trait MUST NOT declare additional methods such as `read_bytes`, `read_n_bytes`, `is_eof`, `read_line`, `seek`, or `peek`. The "exactly n bytes" semantics SHALL be provided as a free function `Yaynu.Io::read_exact` (see separate requirement), not as a trait method.

#### Scenario: Trait is available from the public facade
- **WHEN** a consumer writes `import Yaynu.Io` in a Fix source file
- **THEN** the identifier `ByteStream` is in scope and usable as a trait bound such as `[a : ByteStream]`

#### Scenario: Trait requires exactly four methods
- **WHEN** a new type author writes `impl T : ByteStream { ... }` omitting any of the four methods
- **THEN** the Fix compiler rejects the implementation as incomplete

### Requirement: IOHandle instance
The library SHALL provide `impl Std::IO::IOHandle : Yaynu.Io.ByteStream::ByteStream` such that each method is a short lambda wrapper around the corresponding `Std::IO` function.

Each method body SHALL be a single expression (at most one line). The only transformations permitted are: (a) reordering arguments from `Std::IO`'s handle-first order to the trait's handle-last order, and (b) for `flush`, lifting `IO I32` to `IOFail ()` via `.lift.map(|_| ())`. No additional buffering, retry logic, validation, or error translation beyond this SHALL be introduced.

#### Scenario: read_up_to delegates to Std::IO::read_n_bytes
- **WHEN** a caller invokes `ByteStream::read_up_to(n, h)` where `h : Std::IO::IOHandle`
- **THEN** the call is equivalent to `Std::IO::read_n_bytes(h, n)` and returns the same `IOFail (Array U8)` value

#### Scenario: write_bytes delegates to Std::IO::write_bytes
- **WHEN** a caller invokes `ByteStream::write_bytes(bs, h)` where `h : Std::IO::IOHandle`
- **THEN** the call is equivalent to `Std::IO::write_bytes(h, bs)`

#### Scenario: flush adapts Std::IO::flush result to IOFail ()
- **WHEN** a caller invokes `ByteStream::flush(h)` where `h : Std::IO::IOHandle`
- **THEN** the call invokes `Std::IO::flush(h)` exactly once, discards the returned `I32`, and yields `IOFail ()`

#### Scenario: close delegates to close_file
- **WHEN** a caller invokes `ByteStream::close(h)` where `h : Std::IO::IOHandle`
- **THEN** the call is equivalent to `Std::IO::close_file(h)` and returns `IO ()`

### Requirement: read_exact utility
The library SHALL provide `Yaynu.Io::read_exact : [a : ByteStream] I64 -> a -> IOFail (Array U8)` that accumulates bytes by looping on `read_up_to(n - acquired, h)` until exactly `n` bytes have been read.

If the underlying stream reaches EOF (an empty array is returned by `read_up_to`) before `n` bytes have been accumulated, the function MUST fail via `IOFail::throw` with a message indicating that EOF was reached with fewer than `n` bytes available.

#### Scenario: Reads exactly n bytes when available
- **WHEN** the stream yields at least 5 bytes and the caller invokes `read_exact(5, h)`
- **THEN** the call returns `Ok` with an array of exactly 5 bytes, and subsequent reads observe the remaining stream content

#### Scenario: EOF before n bytes fails
- **WHEN** the stream yields only 3 bytes before EOF and the caller invokes `read_exact(5, h)`
- **THEN** the call fails with an `IOFail` whose error message indicates EOF was reached with fewer than 5 bytes available

### Requirement: read_until utility
The library SHALL provide `Yaynu.Io::read_until : [a : ByteStream] Array U8 -> I64 -> a -> IOFail (Array U8)` that reads one byte at a time via `read_up_to(1, h)` and returns the accumulated buffer as soon as its tail matches the supplied delimiter.

The returned buffer MUST include the delimiter bytes. The `max_bytes` parameter is mandatory; if the accumulated size would exceed `max_bytes` before the delimiter appears, the function MUST fail via `IOFail::throw` with a message describing the overrun.

If EOF is reached (underlying `read_bytes` returns an empty array) before the delimiter is found, the function MUST fail with an `IOFail` indicating EOF.

#### Scenario: Delimiter match returns accumulated bytes including delimiter
- **WHEN** the stream yields bytes `a b c \r \n d e` and the caller invokes `read_until([\r, \n], 64, h)`
- **THEN** the call returns `Ok([a, b, c, \r, \n])` and subsequent reads on `h` observe `d e`

#### Scenario: Max bytes exceeded before delimiter
- **WHEN** the caller invokes `read_until(delim, 4, h)` and five bytes are read without the delimiter appearing
- **THEN** the call fails with an `IOFail` whose error message indicates the `max_bytes` limit was exceeded

#### Scenario: EOF before delimiter
- **WHEN** the stream reaches EOF before the delimiter is observed
- **THEN** `read_until` fails with an `IOFail` indicating EOF

### Requirement: read_to_end utility
The library SHALL provide `Yaynu.Io::read_to_end : [a : ByteStream] I64 -> a -> IOFail (Array U8)` that repeatedly calls `read_up_to` and concatenates results until EOF (an empty array return) is observed.

The mandatory `max_bytes` parameter MUST bound the total size; the function MUST fail with `IOFail::throw` when accumulated bytes would exceed `max_bytes`.

#### Scenario: Reads all bytes up to EOF within limit
- **WHEN** the stream yields a total of 7 bytes before EOF and the caller invokes `read_to_end(1024, h)`
- **THEN** the call returns `Ok` with an array of exactly those 7 bytes

#### Scenario: Exceeding max_bytes fails
- **WHEN** the caller invokes `read_to_end(4, h)` and the stream yields more than 4 bytes before EOF
- **THEN** the call fails with an `IOFail` indicating the limit was exceeded

### Requirement: copy_n utility
The library SHALL provide `Yaynu.Io::copy_n : [r : ByteStream, w : ByteStream] I64 -> r -> w -> IOFail I64` that reads from the source stream and writes to the destination stream, stopping when either (a) `n` bytes have been copied or (b) the source reaches EOF.

The function MUST return the actual number of bytes copied as `IOFail I64`.

#### Scenario: Copies up to n bytes
- **WHEN** the caller invokes `copy_n(5, src, dst)` and the source has at least 5 bytes available
- **THEN** exactly 5 bytes are transferred to `dst` and the call returns `Ok(5)`

#### Scenario: Source EOF before n bytes
- **WHEN** the caller invokes `copy_n(100, src, dst)` and the source reaches EOF after 3 bytes
- **THEN** 3 bytes are transferred to `dst` and the call returns `Ok(3)`

### Requirement: Dependency and scope constraints
The published library SHALL declare exactly one dependency: the Fix standard library `Std`. The total source size of all files under `src/` SHALL remain below 200 lines of code (excluding blank lines and comments).

No custom error type SHALL be introduced by this library; all fallible functions MUST return `Std::IO::IOFail` and propagate `ErrMsg` strings unchanged.

The registry name declared in `fixproj.toml` SHALL be `io` (short, lowercase). All Fix modules shipped by this library SHALL live under the `Yaynu.Io` namespace (i.e. `Yaynu.Io` and `Yaynu.Io.ByteStream`).

#### Scenario: fixproj.toml declares only Std as dependency
- **WHEN** a reviewer inspects `fixproj.toml`
- **THEN** the `[dependencies]` section references only the Fix standard library (no Minilib, no third-party libraries)

#### Scenario: Line count stays under the budget
- **WHEN** a reviewer runs a line count across `src/**/*.fix`
- **THEN** the reported source lines of code (excluding blanks and comments) is strictly less than 200

#### Scenario: Registry name and namespace
- **WHEN** a reviewer inspects `fixproj.toml` and the `module` declarations under `src/`
- **THEN** `[general].name` is `"io"`, and every `module` declaration starts with `Yaynu.Io`

### Requirement: README documents scope and usage
The library SHALL ship a `README.md` at the repository root covering: the scope (trait abstraction only) and non-scope, the rationale for a separate library beyond `Std::IO` (TLS streams are not `IOHandle`), an `IOHandle` usage example showing a trait-method call, a note that the library is initially namespaced under `Yaynu.Io` for the yaynu project, and a forward-looking note that `openssl-fix` will provide `impl SslConnection : Yaynu.Io.ByteStream::ByteStream` in a later change.

#### Scenario: README explains why not Std::IO alone
- **WHEN** a reader opens `README.md`
- **THEN** they find a section explaining that `Std::IO::IOHandle` cannot cover TLS connections and that `ByteStream` exists to unify both
