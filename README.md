# io

A minimal `ByteStream` trait that unifies `Std::IO::IOHandle` and
TLS-like byte streams (e.g. `Openssl.Connection::SslConnection`) behind
a single abstraction, so higher-level code (HTTP client/server, etc.)
can be written once and run over both plain TCP and TLS.

This library is primarily consumed by the **yaynu** project. For the
initial release all modules live under the `Yaynu.Io` namespace; a
future version may promote them to a standalone top-level namespace.

## Scope

**In scope:**

- A 4-method `ByteStream` trait: `read_up_to`, `write_bytes`, `flush`,
  `close`.
- One built-in instance: `impl Std::IO::IOHandle : Yaynu.Io.ByteStream`.
- A tiny set of utilities on top of the trait: `Yaynu.Io::read_exact`,
  `Yaynu.Io::read_until`, `Yaynu.Io::read_to_end`, `Yaynu.Io::copy_n` —
  each with a mandatory upper bound on bytes, to make DoS-resistant
  defaults easy.

**Non-goals:**

- No custom error type — everything fallible uses `Std::IO::IOFail`
  (an `ErrMsg` string is all you ever propagate).
- No buffering layer — `IOHandle` already has stdio buffering; OpenSSL
  handles its own internal buffering for TLS. Upstream callers can add
  buffering on top of the trait if they need to.
- No `Seek` / `read_line` / `peek` trait methods — HTTP has no need,
  and Fix's `Std::IO` already provides `read_line` for `IOHandle`.
- No async / no multithreading.
- No concrete backend (TCP, TLS, in-memory) lives here — those belong
  in their own libraries and provide their own `ByteStream` instances.

## Why not just use `Std::IO::IOHandle`?

`Std::IO::IOHandle` is the canonical Fix handle for files, sockets,
and stdio — but **a TLS connection is not an `IOHandle`**. Libraries
like `openssl-fix` expose a separate type (`SslConnection`) with its
own `read` / `write` / `close`. Without a shared trait you end up with
two parallel copies of every HTTP helper — one for each stream type.

A second, subtler reason: the method names on `IOHandle` and the
semantics callers expect don't line up by default. In particular,
`Std::IO::read_bytes` reads **all remaining bytes** (no count arg),
while an HTTP implementation wants "read up to N bytes". The trait's
`read_up_to` is deliberately named and shaped to paper over that
mismatch — the `IOHandle` instance delegates to `Std::IO::read_n_bytes`
(which is Std's "at most N" function), with the arguments flipped to
put the handle last.

## Usage

```fix
module Main;

import Yaynu.Io;
import Yaynu.Io.ByteStream;

main : IO ();
main = (
    let action = (
        with_file("/etc/hostname", "r", |h| (
            // `read_until` is defined on any `ByteStream`; here it's
            // called against an `IOHandle` through the trait instance.
            let line = *read_until("\n".get_bytes.pop_back, 256, h);
            println("read " + line.@size.to_string + " bytes").lift
        ))
    );
    action.try(|e| eprintln("io error: " + e);; exit(1))
);
```

Any type with `impl T : Yaynu.Io.ByteStream` can be passed where an
`IOHandle` can today. See the planned `openssl-fix` update below.

## Downstream

`openssl-fix` will ship `impl SslConnection : Yaynu.Io.ByteStream` in
a follow-up change (not included here — scope kept minimal). Once that
lands, HTTP-level code written against the trait will run unchanged
over plain TCP and TLS.

## Dependencies

Only the Fix standard library (`Std`). No Minilib, no third-party
libraries.

## API at a glance

```fix
// Yaynu.Io.ByteStream
trait a : ByteStream {
    read_up_to  : I64 -> a -> IOFail (Array U8);  // "" = EOF
    write_bytes : Array U8 -> a -> IOFail ();
    flush       : a -> IOFail ();
    close       : a -> IO ();
}

impl Std::IO::IOHandle : ByteStream;

// Yaynu.Io
read_exact   : [a : ByteStream] I64 -> a -> IOFail (Array U8);
read_until   : [a : ByteStream] Array U8 -> I64 -> a -> IOFail (Array U8);
read_to_end  : [a : ByteStream] I64 -> a -> IOFail (Array U8);
copy_n       : [r : ByteStream, w : ByteStream] I64 -> r -> w -> IOFail I64;
```

Caveats worth knowing:

- `read_until` reads one byte at a time, so it's fine for small
  framing (HTTP headers) but inappropriate for large bodies.
- Closing an already-closed handle is the caller's responsibility;
  the trait follows `Std::IO::close_file`'s "safe on double-close for
  `IOHandle`" semantics, which is not guaranteed for other instances.

## License

MIT.
