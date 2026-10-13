# CLI Reference

## Global flags

Global flags are placed immediately after `3va`, before the subcommand. Both `3va --flag cmd` and `3va cmd --flag` are accepted.

### `--verbose` / `-v`

Show runtime status messages (hidden by default when running scripts).

```bash
3va run app.ts          # only script output — no runtime noise
3va -v run app.ts       # also shows: Running …, initialized, Execution finished
```

### `--accessible`

Enable accessible / screen reader / Braille mode. Must come immediately after `3va`, before the subcommand.

- Disables all ANSI colors and escape sequences
- Removes animations, spinners, and progress bars
- Produces plain line-by-line text suitable for screen readers
- Complies with EN 301 549

```bash
3va --accessible run app.ts
3va --accessible audit --json
```

---

## Command aliases

| Full | Short |
|------|-------|
| `3va run` | `3va r` |
| `3va install` | `3va i`, `3va add` |
| `3va test` | `3va t`, `3va spec` |
| `3va dev` | `3va d` |
| `3va bundle` | `3va b` |
| `3va workspace` | `3va ws` |
| `3va sandbox` | `3va sh`, `3va shell` |

---

## `3va <name>` — `package.json` scripts fallback

Whenever `<name>` is not one of 3va's own subcommands, `3va <name>` runs `package.json.scripts.<name>` via the project's actual package manager (`pnpm`/`yarn`/`bun`/`npm`, detected by lockfile) — the same convention `npm run <name>` / `pnpm <name>` follow:

```bash
3va build   # not a 3va subcommand → runs `pnpm run build` (or npm/yarn/bun)
```

Built-in subcommands always win: `3va dev` / `3va test` / etc. run 3va's own implementation, never a same-named script.

**This is not sandboxed** — the delegated script is a real external process (the actual package manager, running arbitrary shell), completely outside the permissions system's capability model. Consistent with `3va install` never running postinstall scripts, running it requires explicit consent: a `[y/N]` prompt in a TTY, `--yes` to skip it, `"3va": { "no-prompt": true }` in `package.json` to skip it permanently, or a hard deny with no prompt at all outside a TTY (CI, pipes).

---

## `3va run <file>`

Run a JavaScript or TypeScript file inside a sandboxed environment.

```bash
3va run app.ts
3va run app.ts --allow-net=api.example.com --allow-read=/data --allow-env=HOME
```

| Flag | Short | Description |
|------|-------|-------------|
| `--allow-read[=<path>]` | | Grant read access (optionally scoped to a path) |
| `--allow-write[=<path>]` | | Grant write access (optionally scoped to a path) |
| `--allow-net[=<host>]` | | Grant network access (optionally scoped to a host, or `host:port` for `fetch`) |
| `--allow-env[=<var>]` | | Grant environment variable access (optionally scoped) |
| `--allow-child-process` | | Allow spawning child processes |
| `--allow-ffi[=<path>]` | | Allow loading native `.node` addons (NAPI) |
| `--no-prompt` | | Deny silently instead of prompting on first access (same as `"3va": { "no-prompt": true }`) |
| `--trace-denials` | | Print each refused permission as it happens (a summary is always printed on exit) |
| `--inspect[=<host:port>]` | `-I` | Enable Chrome DevTools Protocol debugger (default: `127.0.0.1:9229`) |
| `--audit-log=<path>` | | Write a JSON audit log of permission checks after execution |
| `--audit-level=<level>` | | `deny` (default): log only denied checks; `all`: log every check |
| `--prof` | | Enable CPU sampling profiler |
| `--prof-out=<path>` | | Output path for the CPU profile (default: `profile.cpuprofile`) |
| `--prof-interval=<ms>` | | Sampling interval in milliseconds (default: `10`) |
| `--flamegraph=<path>` | | Also emit an Inferno-style SVG flamegraph |

Permission grants can also come from the `"3va"` key of the nearest `package.json` — CLI flags merge on top and never revoke them. See [[Permissions]].

### Debugging with `--inspect`

```bash
3va run app.ts --inspect          # or: 3va run app.ts -I
3va run app.ts --inspect=0.0.0.0:9230
```

Open `chrome://inspect` in Chrome and click *Open dedicated DevTools for Node*.

### CPU Profiling

```bash
3va run app.ts --prof
3va run app.ts --prof --prof-out=my.cpuprofile --flamegraph=flame.svg
```

Use `console.profile` / `console.profileEnd` to annotate regions in your script.

### Post-quantum TLS

```js
const { connId, pqSharedSecret } = await __pqTlsConnect('example.com', 443);
```

`tls.pqConnect(port, host[, options])` (needs `--allow-net=<host>`) performs a real in-handshake hybrid `X25519MLKEM768` key exchange inside TLS 1.3 (RFC 10024); check `socket.pqNegotiated` / `socket.negotiatedGroup` to see whether the server agreed. `https.createServer()` offers the same group to clients since 2.12. See [[Roadmap]].

---

## `3va permissions <sub>`

Derive the minimum permission set for a script.

```bash
3va permissions suggest          # static analysis of source files → suggested flags
3va permissions learn app.ts     # run with all permissions, report which were used
3va permissions learn app.ts --write   # …and merge them into package.json
```

Neither writes into `package.json` yet — manual editing is required today.

---

## `3va prof <file>`

Analyze a `.cpuprofile` file and print a top-N function breakdown.

```bash
3va prof profile.cpuprofile
3va prof profile.cpuprofile --top 10
3va prof profile.cpuprofile --format=flamegraph --out=flame.svg
```

| Flag | Default | Description |
|------|---------|-------------|
| `--top <N>` | `20` | Number of hot functions to show |
| `--format <fmt>` | `text` | Output format: `text` or `flamegraph` |
| `--out <path>` | `flamegraph.svg` | SVG output path |

---

## Package Management

### `3va install <package>[@version]`

```bash
3va install axios --allow-net=registry.npmjs.org
3va install react@18 --allow-net=registry.yarnpkg.com
3va install @std/path --allow-net=jsr.io
```

| Registry | Host |
|----------|------|
| npm | `registry.npmjs.org` |
| Yarn | `registry.yarnpkg.com` |
| JSR | `jsr.io` |

Lifecycle scripts (`preinstall`/`install`/`postinstall`) are **blocked by default**. Allow them per package with `"3va": { "onlyBuiltDependencies": [...] }`: single-JS-file scripts then run inside the sandbox, and shell commands are still refused. Trust a scanner-rejected package with `"3va": { "trusted": ["name@version"] }`. See [[Package Manager]].

Supply-chain checks at install time: tarball SHA-256/512 integrity, dependency-confusion protection (`.npmrc`-pinned scopes never fall back to public), typosquatting detection (edit-distance against a popular-packages list), and a per-tarball malware scan that aborts the install on high-severity findings. With `--require-provenance`, npm provenance attestations (Sigstore DSSE + in-toto subject) must be present. See [[Package Manager]].

| Flag | Description |
|------|-------------|
| `--no-scan` | Skip the malware/secrets scan for the whole install |
| `--require-provenance` | Require npm provenance for every newly downloaded package |
| `--node-linker <isolated\|hoisted>` | Symlinked store layout (default) or flat npm-style `node_modules` |

### `3va migrate`

Convert an existing lockfile (`package-lock.json`, `yarn.lock` v1, `pnpm-lock.yaml`, `bun.lock`) to `3va-lock.json`, keeping every version, URL and integrity hash. Yarn Berry lockfiles and the binary `bun.lockb` are reported as unsupported instead of converted.

```bash
3va migrate --dry-run   # Would migrate package-lock.json → 3va-lock.json (68 package(s))
3va migrate
```

### `3va ci`

Install exactly what `3va-lock.json` records, verifying integrity hashes. A missing lockfile, or one that disagrees with `package.json`, is an error that names the package:

```bash
3va ci --allow-net=registry.npmjs.org
# Error: 3va-lock.json does not match package.json:
#   lodash: package.json asks for 4.17.21, lockfile pins 4.17.20
```

### `3va reinstall <package>[@version]`

Force-reinstall a single package, even if already installed.

```bash
3va reinstall axios --allow-net=registry.npmjs.org
3va reinstall axios@1.6.0 --allow-net=registry.npmjs.org
```

### `3va update [packages...]`

Update installed packages (all, or the ones listed) to their latest versions, preserving each package's original registry.

```bash
3va update --allow-net=registry.npmjs.org,jsr.io
3va update axios --allow-net=registry.npmjs.org
```

---

## `3va create <template> [project-name]`

Scaffold a new project from a template.

```bash
3va create minimal my-app
3va create express api-service
3va create react frontend
```

Templates: `minimal`, `express`, `react`, `static`, `worker`, `node-module`

---

## `3va workspace`

Manage a multi-package workspace. Executes commands across multiple packages in topological order.

```bash
3va workspace run test       # run tests in all packages
3va workspace run lint       # run linter in all packages
3va workspace status         # show status of all packages
```

| Flag | Description |
|------|-------------|
| `--concurrency <N>` | Number of packages to process concurrently (default: number of CPU cores) |

---

## `3va bundle <input>`

Bundle a JS/TS application into a single output file.

```bash
3va bundle src/index.ts
3va bundle src/index.ts -o dist/bundle.js --minify
```

| Flag | Status | Description |
|------|--------|-------------|
| `-o <path>` | ✓ | Output file path (output dir is created automatically) |
| `--minify` | ✓ | Minify output |
| `--source-map` | ✗ not implemented | Reserved — see [[Roadmap]] |
| `--split` | ✗ not implemented | Reserved — see [[Roadmap]] |

Walks the real import graph from the entry — project files, `node_modules` (ESM and CommonJS), `.json`, and `.css` — and inlines everything into one self-contained file, runnable standalone via `3va run dist/bundle.js` or in a browser `<script>` tag. `.css` imports inject a `<style>` tag when a DOM is present and no-op otherwise; asset imports (images, fonts) embed the original path as a string — there's no production asset pipeline yet.

Tree shaking is not yet applied to the multi-file graph. For automatic rebuilds on change, use `3va dev`.

---

## `3va test [paths...]`

Run tests using the built-in Jest-compatible test runner.

```bash
3va test
3va test tests/unit
3va test --watch
3va test --coverage
3va test --update-snapshots
```

### Test API

```javascript
describe("suite name", () => {
  beforeAll(() => { /* runs once before all tests in this block */ });
  afterAll(() => { /* runs once after all tests in this block */ });
  beforeEach(() => { /* runs before each test */ });
  afterEach(() => { /* runs after each test */ });

  test("test name", () => {
    expect(1 + 1).toBe(2);
  });

  it("alternative test name", () => {
    expect("hello").toHaveLength(5);
  });
});
```

### Matchers

| Matcher | Description |
|---------|-------------|
| `.toBe(expected)` | Strict equality (`===`) |
| `.toEqual(expected)` | Deep equality (JSON serialization) |
| `.toStrictEqual(expected)` | Strict deep equality |
| `.toBeNull()` / `.toBeUndefined()` / `.toBeDefined()` | Null checks |
| `.toBeTruthy()` / `.toBeFalsy()` | Boolean coercion |
| `.toBeGreaterThan(n)` / `.toBeGreaterThanOrEqual(n)` | Numeric comparison |
| `.toBeLessThan(n)` / `.toBeLessThanOrEqual(n)` | Numeric comparison |
| `.toContain(item)` | Array/string contains |
| `.toHaveLength(n)` | Collection length |
| `.toMatch(pattern)` | Regex match |
| `.toThrow()` / `.toThrow(msg)` | Exception thrown |
| `.toMatchSnapshot(hint?)` | Snapshot comparison |
| `.toMatchInlineSnapshot(expected?)` | Inline snapshot |

**Not implemented:** mocks/spies (`jest.fn()`, `toHaveBeenCalled(With)`), `toBeCloseTo`, `toMatchObject`, `toHaveProperty`, `toBeInstanceOf`, `toBeNaN`, `toContainEqual`, and `resolves`/`rejects`. If your test suite depends on mocking, it isn't portable to `3va test` yet. See [[Dev Tooling]].

### File discovery

Files matching: `*.test.js`, `*.test.ts`, `*.spec.js`, `*.spec.ts`

### Snapshot files

Snapshots are saved to `__snapshots__/<test-file-name>.snap.json` alongside the test file.

---

## `3va audit`

Audit installed packages in three phases:

1. **Malware scan** — static analysis of `node_modules` for known malicious patterns
2. **OSV CVE scan** — queries [api.osv.dev](https://api.osv.dev/v1/querybatch) (24-hour local cache)
3. **Secrets detection** — scans for leaked credentials (opt-in via `--secrets`)

```bash
3va audit
3va audit --secrets
3va audit --deny
3va audit --json
```

| Flag | Description |
|------|-------------|
| `--secrets` | Enable secrets detection (scans the current project's source files) |
| `--deny` | Exit non-zero on CRITICAL or HIGH OSV vulnerabilities (secrets fail only on Critical) |
| `--update-cache` | Bypass the 24-hour OSV cache |
| `--json` | Machine-readable JSON output |

A lighter **automatic** malware scan already gates every downloaded tarball during `3va install`. The full `3va audit` command does not run automatically — run it yourself after adding new dependencies. See [[Package Manager]] and [[Roadmap]].

---

## `3va sandbox`

Start an interactive JavaScript REPL with a sandboxed environment.

```bash
3va sandbox
```

| REPL command | Description |
|--------------|-------------|
| `.help` | Show available commands |
| `.permissions` | List currently granted permissions |
| `.allow-read=PATH` | Grant read permission |
| `.allow-write=PATH` | Grant write permission |
| `.allow-net=HOST` | Grant network permission |
| `.allow-env` | Grant environment variable access |
| `.clear` | Reset the JS context |
| `exit` / `quit` / `^D` | Exit the REPL (no leading dot) |

---

## `3va dev`

Start a development server with hot module replacement (HMR).

Automatically detects the project framework (Next.js, Astro, Nuxt, SvelteKit, Remix, Gatsby, SolidStart, Qwik, RedwoodJS) and delegates to its native dev server. For custom/unrecognized setups, runs a built-in dev server with on-demand ESM serving (Vite-style) and full-page HMR.

```bash
3va dev
3va dev --port 3000 --host 0.0.0.0 --open
```

| Flag | Description |
|------|-------------|
| `--port <N>` | Port to listen on |
| `--host <H>` | Host address to bind |
| `--open` | Open the browser on start |
| `--public-dir <D>` | Static files directory (default: `public`) |
| `--no-csp` | Disable the Content-Security-Policy header |

HMR is **full-page reload** via Server-Sent Events (`/__hmr`), not granular per-module hot replacement. Two Ctrl+C within the 30s drain window force an immediate shutdown. See [[Dev Tooling]] and [[Roadmap]].

---

## Process Manager

| Command | Description |
|---------|-------------|
| `3va start <file> --name <n>` | Start a managed background daemon (pass app args after `--`) |
| `3va stop <name>` | Stop a managed process (SIGTERM, then SIGKILL if still alive after 30s) |
| `3va restart <name>` | Restart a managed process |
| `3va status [name]` | Show status of one or all processes |
| `3va logs <name>` | Show logs (`--lines <N>`, default: 50) |
| `3va delete <name>` | Stop and permanently remove a process and its logs |

| `3va start` flag | Description |
|------|-------------|
| `--name <n>` | Process name (required for management commands) |
| `--` | Everything after this is passed to the script |
| `--no-autorestart` | Never respawn on crash |
| `--max-restarts <N>` | Consecutive crashes before giving up (default: 15) |

```bash
3va start server.js --name api
3va start server.js --name worker -- --port 4000
3va start server.js --name one-shot --no-autorestart
3va status
3va logs api --lines 200
3va stop api
```

`3va stop` sends `SIGTERM`, then polls every 200ms, then sends `SIGKILL` if the process is still alive after 30s. It always stops the process for good — it never triggers a respawn. Metadata and logs live in `~/.3va/processes/`. See [[Process Manager]] for restart/backoff semantics.

---

## `3va doctor`

Print the resolved version and run the runtime's own self-checks against the real permission engine and V8. Everything is offline and takes well under a second.

```bash
3va doctor
```

The 11 checks:

| Check | What it proves |
|-------|----------------|
| Deny-by-default | A fresh permission state denies access |
| Path containment | A grant is honored; `..` and symlink escapes out of it are denied |
| Deny wins over grant | An explicit deny overrides a grant for the same capability |
| V8 | The engine evaluates code |
| Empty sandbox (6) | With no grants, a real engine denies file read, file write, network connect, process spawn, worker file load and `localStorage` file access, and nothing was written or spawned |
| SHA-256 | Known-answer test |

It exits `0` when every check passes and `1` when any fails, so it can gate a script.

> **Since 2.12.1:** the 11 checks and the failing exit code. Version 2.12.0 runs the first 4 checks (deny-by-default, path containment, deny wins over grant, V8) and always exits `0`. It does **not** scan your project or its dependencies (use `3va audit`), check for updates or measure `unsafe`; a pass means this binary's sandbox behaves as designed on this machine, not that your application is safe.

`--compat` lists the installed packages that ship install scripts (which 3va never runs unless the package is in `"3va".onlyBuiltDependencies`):

```bash
3va doctor --compat
#   core-js@2.6.12  postinstall  (not run)
```
