# Permissions

3va uses a **capability-based, deny-by-default** permission model. No sensitive operation is allowed unless you explicitly grant it via a flag. Permissions apply equally to application code and to every dependency it pulls in.

## Available permissions

| Flag | Grants access to |
|------|-----------------|
| `--allow-read[=<path>]` | Filesystem reads, optionally scoped to a path |
| `--allow-write[=<path>]` | Filesystem writes, optionally scoped to a path |
| `--allow-net[=<host>]` | Network (TCP, HTTP, WebSocket), optionally scoped to a host |
| `--allow-env[=<var>]` | Environment variables, optionally scoped to a variable name |
| `--allow-child-process` | Spawning child processes |
| `--allow-ffi[=<path>]` | Loading native `.node` addons (NAPI), optionally scoped to a path |
| `--no-prompt` | Deny silently instead of prompting on first access |

The capability categories are `FileRead`, `FileWrite`, `Network`, `EnvAccess`, `SpawnProcess`, and `FFI`.

## Scoping examples

```bash
# Allow reading only from /app/config
3va run app.ts --allow-read=/app/config

# Allow network only to a specific host
3va run app.ts --allow-net=api.example.com

# Allow a specific environment variable
3va run app.ts --allow-env=DATABASE_URL

# Allow loading a specific native addon
3va run app.ts --allow-ffi=./build/Release/addon.node
```

## Unscoped (broad) permissions

Omitting the `=<scope>` grants access to the entire capability:

```bash
# Allow reading from anywhere on the filesystem
3va run app.ts --allow-read

# Allow all network access
3va run app.ts --allow-net
```

Use broad permissions only when necessary. Prefer scoped permissions in production.

## What a denial looks like

Omitting a flag means the capability is blocked and **cannot be enabled from inside the script**.

- **Attended terminal** (stderr is a TTY) — the runtime asks interactively at the point of first access.
- **CI, pipes, or redirected output** — ungranted capabilities are denied silently. `"no-prompt": true` in `package.json` (or `--no-prompt`) makes that behavior explicit everywhere.

Denials surface differently per API:

| API | Behavior |
|-----|----------|
| Synchronous `fs` | Throws `EACCES`, or an uncaught `Permission denied: --allow-… is required` (exit code 1) |
| `process.env` | Quietly looks empty |
| Async network | Emits an `EACCES` `error` event — if nothing listens for it the script exits with code **0** and no message |

## Permission analysis commands

Two commands help derive the minimum permission set for a script:

```bash
3va permissions suggest          # static analysis of source files → suggested flags
3va permissions learn app.ts     # run with all permissions, report which were used
3va permissions learn app.ts --write   # …and merge them into package.json (root "." scope)
```

`3va permissions learn <script>` runs the script with everything allowed and prints the exact flags it used — the quickest way to find the minimum set. `--write` merges them into `package.json`, keeping existing grants and per-package scopes.

When a run is refused something, `3va run` prints a summary on exit with the flag that would allow each item (`--trace-denials` prints them as they happen). Environment-variable reads by name are included (`read environment variable PORT`); enumerating `process.env` isn't.

`--allow-net` accepts `host:port` for `fetch` (`api.example.com:443` allows only that port). Raw TCP clients (`net`, database drivers) still match on the bare host. `3va permissions suggest` only reads the source and produces broad `"."` scopes.

Neither writes into `package.json` yet — that's planned, manual editing is required today. See [[Roadmap]].

## Package-level permission declarations

Besides CLI flags, `3va run` reads permission grants from the nearest `package.json` (same directory as the entry file) under a `"3va"` key — a pattern already established by `"jest"`, `"eslint"`, and `"prettier"`. Node.js, Bun, pnpm, and Yarn ignore unknown keys, so there is no conflict.

CLI flags and `package.json` grants are **merged, not replaced** — CLI flags only add on top of what `package.json` already grants; they can never revoke a `package.json` grant.

```json
{
  "name": "my-app",
  "dependencies": {
    "express": "^4.18.0",
    "axios": "^1.6.0"
  },
  "3va": {
    "no-prompt": true,
    "permissions": {
      ".": {
        "allow-net": ["api.example.com"],
        "allow-read": ["./config", "${NODE_MODULES_ROOT}/express@4.22.2"],
        "deny-read": ["${NODE_MODULES_ROOT}/express@4.22.2/node_modules/express/lib/express.js"]
      },
      "axios": {
        "allow-net": ["api.example.com"]
      },
      "express": {
        "allow-net": ["*"]
      }
    }
  }
}
```

### Fields

Per-scope fields mirror the CLI flags, one per capability category:

| Field | Type | Equivalent CLI flag |
|---|---|---|
| `allow-read` | `string[]` (paths) | `--allow-read` |
| `allow-write` | `string[]` (paths) | `--allow-write` |
| `allow-net` | `string[]` (hosts, `*` wildcard) | `--allow-net` |
| `allow-env` | `string[]` (var names) | `--allow-env` |
| `allow-ffi` | `string[]` (paths) | `--allow-ffi` |
| `allow-child-process` | `bool` | `--allow-child-process` |
| `deny-read` / `deny-write` / `deny-net` / `deny-env` / `deny-ffi` | `string[]` | none — `package.json`-only |
| `deny-child-process` | `bool` | none — `package.json`-only |
| `no-prompt` (top-level, outside `permissions`) | `bool` | `--no-prompt` |

### Scopes are enforced, not just documentation

Each key under `permissions` is a **scope**: `"."` for the app's own code (applies globally, regardless of what's executing), or a package name — which only applies while *that* package's own code is executing. A dependency you didn't name gets none of it, even if it's also calling `fs`/`net` from the same process.

This is tracked per-thread by `vvva_permissions::scope`: `require()` derives the requesting package's name from the innermost `node_modules/<pkg>` segment of the calling module's path (anything outside `node_modules` is `"."`), and brackets every call into `fs`, `fs/promises`, `net`, `tls`, `dgram`, and `child_process` with that scope. Wrapping is skipped entirely when a project declares no non-`"."` scopes, so the common case has zero overhead.

**Known residual gap:** only plain factory functions are wrapped (`net.connect`, `createServer`, `dgram.createSocket`, `child_process.exec`/`spawn`). A PascalCase constructor like `net.Socket` is deliberately left unwrapped — wrapping a constructor with a closure would break `instanceof` — so `new require('net').Socket()` followed by calling `.connect()` manually bypasses scoping.

### `deny-*` carves exceptions out of a broader grant

The deny-list is consulted before the granted-list, so a `deny-*` entry always wins over a broader `allow-*`, regardless of declaration order. This is the supported way to grant a whole vendored directory by prefix while excluding one file with a known CVE:

```json
{
  "3va": {
    "permissions": {
      ".": {
        "allow-read": ["node_modules/.pnpm/express@4.22.2"],
        "deny-read": ["node_modules/.pnpm/express@4.22.2/node_modules/express/lib/express.js"]
      }
    }
  }
}
```

### Path resolution

Relative paths resolve against the directory containing `package.json`, not the invocation `cwd` — the same file works from any working directory.

### `${VAR}` expansion

`${VAR}` in path fields expands against the environment of the host process running `3va run`, evaluated before any capability exists. This lets one absolute root that differs per server/team (`/var/node_module`, `/local/bin/node_modules`, …) be declared once and switched per environment without editing `package.json`. An **undefined variable is left as a literal placeholder** — it fails closed rather than collapsing to an empty string (which would otherwise silently widen a scoped grant).

### `no-prompt`

`"no-prompt": true` is equivalent to passing `--no-prompt` on every invocation: any capability not covered by `allow-*` is denied silently instead of prompting.

---

## Dynamic permissions in the sandbox

Inside `3va sandbox`, permissions can be granted at runtime:

```
3va> .allow-read=/tmp
3va> .allow-net=api.example.com
3va> .permissions
```

See [[Dev Tooling]] for the full REPL command set.

## Importing your own files needs `--allow-read`

The entry file is always readable, but every module it imports is a file read. A single-file script needs no flags; a script that imports `./todos.ts` fails with `Permission denied: --allow-read=…/src/todos.ts is required` until you pass `--allow-read=./src`. The same goes for `require()` of packages in `node_modules`. See [[Examples]] for runnable illustrations.

## Package manager permissions

The package manager requires explicit network access to the registry host:

```bash
3va install axios --allow-net=registry.npmjs.org
```

Lifecycle scripts (`preinstall`, `install`, `postinstall`) are blocked by default and run only if you opt out with `3VA_ALLOW_SCRIPTS=1` for that single invocation:

```bash
3VA_ALLOW_SCRIPTS=1 3va install express --allow-net=registry.npmjs.org
```

Only set this for trusted packages and registries — it re-enables exactly the class of attack the deny-by-default model exists to close. See [[Package Manager]].

## Design rationale

The permission model is inspired by QubesOS, WASI, and the Chrome sandbox. The goal is to make the blast radius of a compromised dependency as small as possible. A package that only needs to parse JSON should never be able to read your SSH keys or phone home.
