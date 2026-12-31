# blood-rustls

Transport-independent (sans-I/O) TLS 1.3 / 1.2 client for [Blood](https://github.com/anomalyco/blood) `0.0.28` backed by [`rustls-ffi` 0.15.8](https://github.com/rustls/rustls-ffi/releases/tag/v0.15.8) (`aws-lc-rs` + OS platform certificate verification).

![blood-rustls sans-I/O loop](docs/sans-io-loop.svg)

## What this adds over upstream Blood

Upstream Blood `0.0.28` ships a pure-Blood `tls` package, which is great for self-contained builds, while `blood-rustls` provides an **optional, battle-tested native TLS client** backed by Rust's `rustls` + `aws-lc-rs` cryptography and **OS platform certificate verification** (`rustls-platform-verifier`), exposed as a linear, sans-I/O state machine:

- **Decoupled from sockets & scheduling**: your application drives the event loop (`receive`, `drain`, `read`, `write`, `shutdown`) over any transport (TCP, pipes, custom reactors, or in-memory test peers) — pairs naturally with [`blood-http-stream`](https://github.com/zachgrayio/blood-http-stream).
- **Safe-by-default verification**: uses OS trust policy by default (or exclusively replaces roots with caller-supplied PEM via `Config.open(protocols, .Some(pem))` — never disables certificate or hostname verification), refuses plaintext `write()` while `handshaking()`, and permanently poisons a failed `Client`.
- **Linear lifecycle**: `Config` (reusable across connections) and `Client` are `linear` structs so native allocations are deterministically released on every exit path, including handshake failures.

## Native dependency (`rustls-ffi 0.15.8`)

No Rust toolchain or C headers are required. Download the official upstream `aws-lc-rs` static archive (`librustls.a` on Linux/macOS or `rustls.lib` on Windows MSVC) from [`rustls-ffi` v0.15.8](https://github.com/rustls/rustls-ffi/releases/tag/v0.15.8) and place it in your project's `lib/` directory:

```sh
# Example (Linux x86_64):
curl -fsSL https://github.com/rustls/rustls-ffi/releases/download/v0.15.8/rustls-ffi-x86_64-linux-gnu.zip -o rustls.zip
echo "71f81d6afc9a86bbb8473517e71badfabe4a9d316e0adb17d4b2512d97bf926c  rustls.zip" | sha256sum -c -
unzip rustls.zip lib/librustls.a
```

## Benchmarks

Measured in-memory against Blood's official `tls.TlsServer` peer (`blood build --release`, `Blood 0.0.28`, `Clang 23.1.8`, Intel Core i9-12900H, Linux x86_64):

| Operation | Latency | Throughput |
| --- | ---: | ---: |
| Full TLS 1.3 P-256 handshake + cert verify (both sides) | **0.88 ms** | ~1,130 handshakes/s |
| 16 KiB application record (`Client.write` + `drain` → peer `open`) | **6.60 µs** | **2.48 GB/s** |

## Quick start (Blood 0.0.28)

Install with `blood pkg add`:

```sh
blood pkg add github:zachgrayio/blood-rustls@v0.1.0 --name rustls --caps Net --allow-ffi \
  --allow-callback blood_rustls_read \
  --allow-callback blood_rustls_write
```

Keep `lib/librustls.a` (or `lib/rustls.lib`) in your **application's** `lib/` directory and declare `lib_dirs: ["lib"]` in `package.blood` (do not edit Blood's dependency cache):

```blood
Package {
    name: "example"
    toolchain: "0.0.28"
    test_caps: [.Net]
    deps: [
        Dep {
            name: "rustls"
            source: .Git { url: "https://github.com/zachgrayio/blood-rustls.git", tag: "v0.1.0" }
            caps: [.Net]
            allow_ffi: true
            allow_callbacks: ["blood_rustls_read", "blood_rustls_write"]
        }
    ]
    ffi: Ffi { common: Link { lib_dirs: ["lib"] } }
}
```

Save as `example.blood`, then run `blood pkg lock` and `blood test --frozen`:

```blood
namespace example

test "open a client and drain its TLS ClientHello" {
    provide { rustls.Native } {
        let config = rustls.Config.open(["h2", "http/1.1"])?
        defer config.close()

        let client = rustls.Client.open(config, "example.com")?
        defer client.close()

        assert client.handshaking() && client.wants_write()
        let wire = std.bytes.Bytes.new()
        while client.wants_write() {
            let _ = client.drain(mut wire)?
        }
        assert wire.len() > 5 && wire.view_of()[0] == 22 // TLS Handshake record
    }
}
```

## API overview

| Symbol | Purpose |
| --- | --- |
| `Native` | Shareable `extern service` bridging `rustls-ffi`. |
| `Config.open(protocols: Vec<str>, pem: Option<[u8]> = .None) -> Config` | Reusable TLS 1.3/1.2 client config with ALPN list and OS trust (or replacement PEM roots). |
| `Config.close(move config)` | Release the linear `Config`. |
| `Client.open(config, host: str) -> Client` | Open a client for the **original SNI host name** (not a resolved IP unless matching the cert). |
| `Client.close(move c)` | Release the linear `Client` without I/O. |
| `Client.handshaking()`, `Client.wants_write()`, `Client.alpn() -> Option<str>` | Inspect handshake state, pending ciphertext, and negotiated ALPN. |
| `Client.receive(wire: [u8]) -> u64` | Feed ciphertext prefix and process packets; retain `wire[n..]`. `0` means drain plaintext/writes first. |
| `Client.drain(mut dst: std.bytes.Bytes) -> u64` | Append outgoing ciphertext fragment (`0` when fully drained). |
| `Client.write(data: [u8]) -> u64` | Queue plaintext (only after `!handshaking()`); drain outgoing ciphertext after every write. |
| `Client.read(mut dst: [u8]) -> Option<u64>` | Read plaintext (`None` = need more ciphertext, `Some(0)` = authenticated TLS `close_notify` EOF). |
| `Client.shutdown()` | Queue `close_notify` alert (drain before closing the transport). |
| `Error` | `InvalidName`, `InvalidProtocol`, `NativeError { code }`, `NoProgress`, `Closed`. |

## Scope & security notes

- Optional: neither Blood's `tls` nor `http` requires this package. The Blood FFI wrapper itself has not been independently audited.
- Always pass the **original host name**, never an IP obtained from DNS resolution.
- A transport EOF without `close_notify` (`Some(0)`) is a truncation, not a clean TLS EOF.
- Abort on any TLS error; never retry by disabling verification or downgrading protocols.
- Tests use an in-memory official `tls.TlsServer` peer and perform no network I/O; test CAs are never trusted by application code.

## Development

Install `lib/librustls.a` first, then run:

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
```

## Origin

Independent MIT-licensed package extracted from the [downstream Blood library](https://github.com/zachgrayio/blood/tree/e0c94ebfd7fcc82690bed354ce370fa3d154cda5/pkg/rustls) to run on stock Blood `0.0.28`.
