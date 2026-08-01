# Codex CLI: `spawn ... ENOENT` — a broken global install

A post-mortem of a real failure seen on a fresh machine, kept here because the
error message points in the wrong direction and costs time.

**Environment:** macOS (darwin 24.6.0), Apple Silicon (arm64), Codex `0.130.0`
installed globally via npm.

## Symptom

The plugin failed immediately, before generating anything:

```text
Error: spawn /opt/homebrew/lib/node_modules/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/codex/codex ENOENT
```

The same failure reproduced without the plugin, so it was not a plugin problem:

```console
$ codex --version
Error: spawn .../vendor/aarch64-apple-darwin/codex/codex ENOENT
    at ChildProcess._handle.onexit (node:internal/child_process:286:19)
    at onErrorNT (node:internal/child_process:507:16)
```

Every `codex` invocation was broken, not just image generation.

## Why the message misleads

It reads like "Codex is not installed". It was installed, and the wrapper was on
`PATH`:

```console
$ which codex
/opt/homebrew/bin/codex

$ npm ls -g --depth=0 | grep -i codex
+-- @openai/codex@0.130.0
```

The platform subpackage was present too:

```console
$ ls $(npm root -g)/@openai/codex/node_modules/@openai/
codex-darwin-arm64
```

The real problem was one level deeper, inside `vendor`:

```console
$ find $(npm root -g)/@openai/codex/node_modules/@openai/codex-darwin-arm64 -maxdepth 4
.../codex-darwin-arm64
.../codex-darwin-arm64/README.md
.../codex-darwin-arm64/package.json
.../codex-darwin-arm64/vendor
.../codex-darwin-arm64/vendor/aarch64-apple-darwin
.../codex-darwin-arm64/vendor/aarch64-apple-darwin/path
.../codex-darwin-arm64/vendor/aarch64-apple-darwin/codex      <-- empty directory
.../codex-darwin-arm64/vendor/aarch64-apple-darwin/path/rg    <-- this binary arrived fine
```

The `codex/` directory existed but was **empty** — the executable itself never
arrived. The neighbouring vendored binary, `rg` (ripgrep), unpacked normally.

## Root cause

The native Rust core binary did not survive installation of
`@openai/codex@0.130.0`. The JavaScript wrapper worked correctly: it resolved
the expected binary path and called `spawn` — but nothing was at that path,
hence `ENOENT`.

Typical causes of such a half-install:

- an interrupted or partially failed npm unpack (network, disk space);
- a corrupted npm cache;
- disk cleaners or antivirus software removing unsigned binaries;
- macOS Gatekeeper quarantine, in rare cases.

**Distinguishing signature:** the package is listed as installed, `which codex`
returns a path, and yet `codex --version` fails with `spawn ... ENOENT`.

## Fix

A plain reinstall of the global package was enough:

```console
$ npm install -g @openai/codex
changed 2 packages in 9s

$ codex --version
codex-cli 0.146.0
```

Nine seconds, and it also moved the version along from `0.130.0` to `0.146.0`.
The plugin worked on the first try afterwards.

## If it happens again

In order of severity:

**1. Confirm the core is what's actually broken**

```bash
codex --version
ls -la "$(npm root -g)/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/codex/"
```

An empty directory here confirms the diagnosis.

**2. Plain reinstall** — resolved it this time

```bash
npm install -g @openai/codex
```

**3. Clean reinstall, if that didn't help**

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

**4. If the binary exists but macOS blocks it**

```bash
BIN="$(npm root -g)/@openai/codex/node_modules/@openai/codex-darwin-arm64/vendor/aarch64-apple-darwin/codex/codex"
xattr -d com.apple.quarantine "$BIN"
chmod +x "$BIN"
```

**Verification:** `codex --version` must print `codex-cli <version>` and exit
with status 0.

## A note on paths

The paths above are from a Homebrew install on Apple Silicon. Yours will differ
on Intel Macs (`/usr/local/...`), under nvm, or on Linux — and the vendor
directory is named after the target triple, so `aarch64-apple-darwin` becomes
`x86_64-apple-darwin` or `x86_64-unknown-linux-musl`. Use `npm root -g` to
resolve the prefix rather than copying an absolute path, and let shell
completion or `find` locate the triple:

```bash
find "$(npm root -g)/@openai/codex/node_modules/@openai" -maxdepth 3 -name vendor -exec ls {} \;
```
