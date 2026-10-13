# Migrate to 3va

How to move an existing Node.js, Yarn, pnpm, Bun or Deno project to 3va. We tested with projects created by the official scaffolders, run with **3va 2.9.0** on Linux x64 (September 2026). Each row has a full walkthrough in the [docs site Migrate section](https://docs.3va.dev/getting-started/migrate).

> **Short version:** 3va fits **backends, scripts, CLIs and test suites** today. Frontend build tooling (Vite, Next.js, Metro) and packages that build their binary in an install script don't run under 3va yet. Keep Node.js for that part and move the rest.

---

## Status at a glance

| Project / source | Status | Notes |
|---|---|---|
| Node.js + npm | ✅ Works | `3va migrate` converts `package-lock.json`, and `3va ci` installs it exactly |
| Yarn | ⚠️ Partial | Classic works end to end. Berry needs `nodeLinker: node-modules`, and its lockfile can't be converted |
| pnpm | ✅ Works | `pnpm-lock.yaml` v9 converts, and versions are kept |
| Bun | ⚠️ Partial | `bun.lock` converts. `Bun.*` APIs and top-level `await` need rewriting |
| Deno | ⚠️ Manual | Needs a `package.json`. `deno.json`, `npm:`/`jsr:`/`https:` specifiers and `Deno.*` aren't supported |
| Express 4 / 5 | ✅ Works | Bind to `127.0.0.1` explicitly, and grant the env vars you read |
| Databases | ⚠️ Mixed | ioredis and `node:sqlite` work. Postgres works with `pg.Client` (SCRAM-SHA-256 since 2.12), `pg.Pool` and postgres.js since 2.12.1 (`sql.end()` of postgres.js hangs). mysql2 fails |
| Vite | ❌ Not yet | Installs now, native binaries included. The Vite CLI doesn't run, and `3va dev` can't load CommonJS packages like React |
| Next.js | ❌ Not yet | Installs with SWC. `next build` fails (`fs.promises.opendir` missing) |
| React Native / Expo | ⚠️ Logic only | Metro doesn't start. Shared TS logic and its tests work |
| Tauri | ⚠️ Partial | `3va bundle` works. The Tauri CLI installs but doesn't run under 3va, so use `cargo tauri` |
| Monorepos | ✅ Works | `workspace:*` and npm-style `"*"` both link local members, and a member always wins over the registry. `file:` isn't supported |

---

## Migrate in layers

1. **Run** your code on the `node_modules` your current package manager installed: `3va run app.js --allow-read=./node_modules …`
2. **Test** with `3va test`.
3. **Deploy** with `3va start` instead of pm2.
4. **Install** with 3va: `3va migrate` → `3va install`, and `3va ci` in CI.
5. **Build tooling** stays on Node for now.

Each layer can ship on its own, and each can be undone without touching the others.

---

## Factors to check

### Permissions

- `3va permissions learn app.js --write` records what the app used into `package.json` (root `"."` scope). Review the diff: it also records runtime-internal reads such as `CLUSTER_WORKER` and `NODE_ENV`.
- When something is refused, `3va run` lists it on exit with the flag to add, and `--trace-denials` shows each refusal as it happens.
- Environment variables are reported too: an ungranted `process.env.X` reads as `undefined` (defaults kick in), and the run ends with `read environment variable X — grant with: --allow-env=X`. Enumerating `process.env` returns `{}` and isn't reported.
- `--allow-net=host:port` works for `fetch`. Raw TCP clients (database drivers, `net`) still need the bare host. `localhost` and `127.0.0.1` are separate grants.

### Installing

```bash
3va migrate --dry-run
3va migrate                              # package-lock / yarn.lock v1 / pnpm-lock / bun.lock → 3va-lock.json
3va install --allow-net=registry.npmjs.org
3va ci --allow-net=registry.npmjs.org    # exact lockfile, integrity-checked, fails on drift
```

- The malware scanner still rejects some legitimate packages: `oxlint`, `commander`, and several Expo/Metro packages. After reviewing one, pin it with `"3va": { "trusted": ["oxlint@1.85.0"] }`. It's re-scanned when the version changes. `--no-scan` turns the scan off for every package.
- `3va doctor --compat` lists the installed packages that ship install scripts.
- Install scripts only run for packages listed in `"3va": { "onlyBuiltDependencies": [...] }`, and only if the script is a single JS file (it runs sandboxed). Shell-command scripts are refused, so `better-sqlite3`, `sharp`, `bcrypt`, Prisma and Puppeteer end up without their binaries. Prebuilt platform packages (`@esbuild/*`, `@rollup/*`, `@next/swc-*`, `lightningcss-*`) *are* installed.
- `node_modules/.bin` is created, but `tsc`, `vite` and `next` don't run under 3va yet.
- Only registry dependencies install. `file:`, `git:`, `github:` and tarball-URL specifiers are rejected, so use `workspace:*` or a private registry.
- Install JSR and npm packages in separate commands. The registry comes from `--allow-net`.
- What carries over: `overrides` / `resolutions`, `.npmrc` registries and tokens, `workspace:*`.

### Runtime gaps

| Works | Doesn't work yet |
|---|---|
| CommonJS, ESM, `require("node:*")`, TS without config | Top-level `await` returned the Promise on 2.9.0 (fixed in 2.12.1) |
| `http`, `fs`, `path`, `child_process`, hashes, HMAC | WebCrypto `importKey("raw")` for HMAC/PBKDF2 and `pbkdf2Sync(...).toString("hex")` returned wrong results on 2.9.0; fixed in 2.12.1 |
| `fetch`, `WebSocket`, web streams, `URLPattern`, `structuredClone` | `fs.promises.opendir`, `Module._nodeModulePaths` |
| `node:sqlite` | `Deno.*`, `Bun.*`, `npm:`/`jsr:`/`https:` imports |

### Rollback

Keep your original lockfile and your `node`-based scripts committed until production has run on 3va for a while. Node, npm, pnpm, Yarn and Bun all ignore the `"3va"` key in `package.json`.

See [[Permissions]], [[Package Manager]] and [[Examples]].
