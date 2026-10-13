# Architecture

3va is organized as a Cargo workspace. Each crate has a single, well-defined responsibility.

## Crate overview

| Crate | Responsibility |
|-------|----------------|
| `vvva_core` | Tokio async event loop and task scheduler |
| `vvva_cli` | `clap`-based CLI entrypoint |
| `vvva_permissions` | Capability-based deny-by-default permission engine |
| `vvva_js` | V8 engine via `v8` crate; ESM loader, TypeScript transpiler, async/await, Promise microtask loop |
| `vvva_pm` | Package manager, malware scanner, secrets scanner, OSV auditor |
| `vvva_bundler` | Bundler with tree shaking, code splitting, and watch mode |
| `vvva_test` | Test runner, matchers, snapshot engine, and coverage reporting |
| `vvva_crypto` | Cryptographic utilities (post-quantum preparation) |
| `vvva_wasm` | WebAssembly/WASI runtime via `wasmtime` |
| `vvva_firewall` | HTTP accept-loop firewall: rate/connection limits, Slowloris/RUDY deadlines, adaptive auto-block |
| `vvva_config` | `3va.config.ts` schema and resolution |

## JavaScript engine

`vvva_js` embeds [V8](https://v8.dev/) via the `v8` crate and provides:

- Full ESM support: `import`/`export`, named and default exports, re-export chains
- TypeScript transpilation before execution (no separate compile step)
- `async`/`await` and Promise chains driven by a pending-jobs microtask loop
- Built-in modules: `fs`, `net`, `http`, `crypto`, `buffer`, `child_process`, `timers`, `zlib`, `fetch`, `WebSocket`, and more

## Cryptography (`vvva_crypto`)

Built with post-quantum primitives:

- **ML-KEM-768** — Key Encapsulation Mechanism (NIST PQC standard)
- **ML-DSA** — Digital Signature Algorithm (NIST PQC standard)
- **HKDF** — Key derivation
- **Lamport signatures** — One-time signatures

`tls.pqConnect(port, host[, options])` (needs `--allow-net=<host>`) performs a real in-handshake hybrid `X25519MLKEM768` key exchange inside TLS 1.3 (RFC 10024); check `socket.pqNegotiated` / `socket.negotiatedGroup` to see whether the server agreed. `https.createServer()` offers the same group to clients since 2.12. See [[Roadmap]].

## Bundler (`vvva_bundler`)

- Dependency resolution and graph construction
- Tree shaking (dead code elimination)
- Code splitting
- Minification and source map generation

Note: `--source-map` and `--split` are only reachable via the legacy single-file library API, not the `3va bundle` CLI path. See [[Dev Tooling]] and [[Roadmap]].

## Permission engine (`vvva_permissions`)

All permission checks go through a single crate. The engine:

- Evaluates capability flags at startup
- Enforces scope restrictions (path prefix matching, host matching)
- Is consulted by every builtin before performing a sensitive operation

The sub-module `vvva_permissions::scope` additionally tracks a per-thread execution scope so `package.json` `"3va"` grants apply only while a named package's own code is on the call stack — see [[Permissions]].

## Firewall (`vvva_firewall`)

Operates in the connection-accept loop, before any byte reaches JavaScript, so the runtime never processes a request that exceeds a safety limit. See [[HTTP Performance]].

## Workspace layout

```
crates/
  cli/          # CLI entrypoint
  config/       # 3va.config.ts schema and resolution
  core/         # Async event loop
  firewall/     # HTTP accept-loop firewall
  js/           # JS engine + builtins
  permissions/  # Permission engine + per-package scope
  bundler/      # Bundler
  crypto/       # Cryptography
  pm/           # Package manager
  test/         # Test runner
  wasm/         # WASM sandbox
```
