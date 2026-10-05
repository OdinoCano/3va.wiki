# Package Manager

Installs, forced reinstall, updates, global dedup storage, and the audit pipeline — all in the same binary. No npm required.

```bash
3va install axios --allow-net=registry.npmjs.org      # from npm
3va install react@18 --allow-net=registry.npmjs.org   # specific version
3va install @std/path --allow-net=jsr.io              # from JSR
3va reinstall axios --allow-net=registry.npmjs.org    # force-reinstall one package
3va update --allow-net=registry.npmjs.org             # update to latest versions
```

| Registry | Host |
|----------|------|
| npm | `registry.npmjs.org` |
| Yarn | `registry.yarnpkg.com` |
| JSR | `jsr.io` |

---

## Post-install scripts are blocked by default

`preinstall`, `install`, and `postinstall` lifecycle scripts are **not executed** by `3va install` unless the project names the package in its own `package.json`:

```json
{ "3va": { "onlyBuiltDependencies": ["esbuild"] } }
```

pnpm's `onlyBuiltDependencies` and Bun's `trustedDependencies` are read as well. Being listed is not enough on its own: a script that is a **single JavaScript file** runs **inside 3va's sandbox** with only the permissions that package's `"3va".permissions` scope grants, and a **shell command** (`prebuild-install || node-gyp rebuild`) is refused even for a listed package. `3VA_ALLOW_SCRIPTS=1` no longer enables scripts.

## Trusting a package the scanner rejects

After reviewing a package the malware scan rejected, pin the exact artifact:

```json
{ "3va": { "trusted": ["oxlint@1.85.0"], "trustedIntegrity": { "oxlint@1.85.0": "sha512-…" } } }
```

A versioned pin stops applying when the version changes, so an upgrade is scanned again; `trustedIntegrity` also pins the bytes.

The allowlist only matches registry packages: 3va rejects `file:`, `git:`, `github:` and tarball-URL specifiers outright, so a non-registry dependency can't borrow an allowlisted name (the pattern behind Bun's CVE-2026-24910, see [[Comparison]]).

---

## Storage: global content-addressable dedup

Package storage uses the same model as pnpm: a package at version `X` is stored once on disk (in a global store, relocatable via `_3VA_STORE`, default `~/.3va/store/`), and multiple projects reference it while declaring their own permissions independently — installing the same package in two projects doesn't double the disk usage, and doesn't share one project's granted permissions with another.

---

## Supply-chain checks at install time

- **Tarball integrity** — SHA-256/SHA-512 verification.
- **Dependency-confusion protection** — `.npmrc`-pinned scopes resolve only against their private registry; public fallback is refused.
- **Typosquatting detection** — edit-distance check against an embedded popular-packages list, warned during `install`.
- **Automatic per-tarball malware gate** — the same scanning engine `3va audit` uses runs on every downloaded tarball and aborts the install on high-severity findings.
- **npm provenance** (opt-in strict mode, `--require-provenance`) — checks the Sigstore DSSE signature and in-toto subject of registry attestations. It does **not** yet validate the Fulcio certificate chain to its root or Rekor inclusion proofs — see [[Roadmap]].

---

## Audit

```bash
3va audit                  # malware scan + OSV CVE scan (24h cache)
3va audit --secrets        # also scan for leaked credentials
3va audit --deny           # exit non-zero on CRITICAL/HIGH findings
3va audit --json           # machine-readable output
```

Audit runs in three phases:

1. **Malware scan** — static analysis of `node_modules` for known malicious patterns.
2. **OSV CVE scan** — queries `api.osv.dev` for known vulnerabilities; results are cached 24 hours.
3. **Secrets detection** (opt-in via `--secrets`) — 21 patterns covering AWS keys, GitHub/GitLab tokens, Stripe keys, Slack/SendGrid/Twilio keys, private certificates, JWT secrets, npm tokens, database connection strings, and generic passwords/API keys — scanned over the current project's source files.

| Flag | Description |
|------|-------------|
| `--secrets` | Enable secrets detection |
| `--deny` | Exit non-zero on CRITICAL or HIGH OSV vulnerabilities (secrets fail only on Critical) |
| `--update-cache` | Bypass the 24-hour OSV cache |
| `--json` | Machine-readable JSON output |

## Full audit is not automatic on install

A malware scan already gates every downloaded tarball automatically during `3va install` (same engine as `3va audit`, aborting on high-severity findings). The **full** `3va audit` command — OSV/CVE scan and, opt-in, secrets detection — does not run automatically; run it yourself after adding new dependencies. See [[Roadmap]].

---

## Permissions at install time

The package manager requires explicit network access to the registry host:

```bash
3va install axios --allow-net=registry.npmjs.org
```

And just like application code, installed packages only get the permissions you grant them — see [[Permissions]] for how `"3va"` scopes in `package.json` keep one dependency's grant from leaking into another.

---

## Install performance

For install-time numbers (3va vs. npm vs. Bun, same package, same warm-cache condition), see [[Comparison]] — those CI-measured figures are the only authoritative source; treat any other install-timing number as stale.
