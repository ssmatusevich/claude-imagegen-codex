<div align="center">

<img src="https://raw.githubusercontent.com/ssmatusevich/claude-imagegen-codex/HEAD/.github/assets/banner.png" alt="imagegen-codex — image generation for Claude Code">

**Image generation inside Claude Code, powered by the Codex CLI**

Describe what you want in plain language — get finished PNGs.
Multiple images render in parallel, each by its own agent.

[![Version](https://img.shields.io/badge/version-1.1.0-2f81f7?style=flat-square)](https://github.com/ssmatusevich/claude-imagegen-codex/releases)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/requires-Codex%20CLI-6e7681?style=flat-square)](https://developers.openai.com/codex/cli)

**English** · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md)

</div>

---

The plugin uses the Codex built-in image tool (`gpt-image-2`). It runs on a ChatGPT subscription, so **no separate `OPENAI_API_KEY` is required**.

```text
/imagegen minimalist logo, coral fox on a cream background 3 ./assets/
```

```text
✓ ./assets/fox-logo-01.png
✓ ./assets/fox-logo-02.png
✓ ./assets/fox-logo-03.png
```

## Features

- **Free-form brief.** No rigid syntax — write it however you think, and the command works out the description, count, folder, and file names on its own.
- **Real parallelism.** Five images means five concurrent agents, not five sequential calls.
- **Targeted retries.** If one generation out of six fails, only that one runs again.
- **No API key.** An active ChatGPT subscription is enough.
- **Art-direction skills.** Two extensive rule sets for web and mobile design: composition, palette, typography, and avoiding the generic "AI look".

## Requirements

| Requirement | How to check |
| --- | --- |
| Claude Code with plugin support | `claude --version` |
| Codex CLI on your `PATH` | `codex --version` |
| ChatGPT subscription with image generation | — |
| **Signed in to Codex** | `codex login status` |

> [!IMPORTANT]
> Before the first run you must be signed in to Codex. Run `codex login` in a regular terminal — it opens a browser for the ChatGPT sign-in. This is a one-time step per machine.
>
> The plugin cannot do it for you: `codex exec` is non-interactive, so without an existing session it simply returns an error instead of prompting you to log in.

## Installation

**1. Install or update the Codex CLI**

```bash
npm install -g @openai/codex
```

Safe to run in any state — it installs Codex if it's missing and updates it if it's outdated. Then confirm it actually runs:

```bash
codex --version
```

This must print `codex-cli <version>` and exit cleanly. If it fails with `spawn ... ENOENT`, the install is broken rather than absent — see [Troubleshooting](#troubleshooting).

**2. Sign in**

```bash
codex login
```

**3. Install the plugin**

```text
/plugin marketplace add ssmatusevich/claude-imagegen-codex
/plugin install imagegen-codex@imagegen-codex-marketplace
```

Restart Claude Code so the command and the agent are picked up.

<details>
<summary>Updating and uninstalling</summary>

Update to the latest version:

```text
/plugin marketplace update imagegen-codex-marketplace
```

Uninstall:

```text
/plugin uninstall imagegen-codex@imagegen-codex-marketplace
```

</details>

## Usage

```text
/imagegen <what to draw> [count] [folder] [names] [caption]
```

Argument order is free — everything is passed as ordinary text.

**A single image in the current folder**

```text
/imagegen mountain landscape at sunset, calm warm light
```

**Three variations on one idea**

```text
/imagegen heroic warrior portrait 3 ./images/ hero
```

**Portrait format with an explicit name**

```text
/imagegen abstract composition, blue and gold, vertical 9:16 1 ~/Desktop/art/ composition-01
```

**Defaults**

| Parameter | When omitted |
| --- | --- |
| Count | 1 |
| Folder | current working directory |
| File names | slug from the description + index — `mountains-01.png` |
| Format | PNG |

## How it works

```mermaid
flowchart LR
    A["/imagegen<br/>brief"] --> B{"Parse:<br/>scenes, N, folder, names"}
    B --> C1["agent 1"]
    B --> C2["agent 2"]
    B --> C3["agent N"]
    C1 --> D1["codex exec"]
    C2 --> D2["codex exec"]
    C3 --> D3["codex exec"]
    D1 --> E["PNG + paths"]
    D2 --> E
    D3 --> E
```

1. The `/imagegen` command parses the brief and builds one task per image.
2. Each task goes to its own `imagegen-codex` subagent — up to 6–8 at a time, the rest in waves.
3. Every agent makes **exactly one** `codex exec` call with `--sandbox workspace-write` and `-C <folder>`.
4. Codex renders the image with its built-in image tool and saves a PNG.
5. The command collects the paths and reports back.

> Claude does the parallelising, not Codex. A single Codex call is always responsible for exactly one image, which makes retries cheap and keeps you clear of internal limits.

## What's in the plugin

| Component | Type | Purpose |
| --- | --- | --- |
| [`/imagegen`](commands/imagegen.md) | command | Parses the brief and fans the work out into parallel generations |
| [`imagegen-codex`](agents/imagegen-codex.md) | subagent | Thin forwarder: one `codex exec`, one image |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | skill | Art direction for landing pages and marketing sites |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | skill | Art direction for mobile app screens |

## Security

Codex runs sandboxed with `--sandbox workspace-write`: writes are confined to the target folder. The `danger-full-access` mode is never used.

The plugin collects no telemetry, makes no network requests beyond Codex itself, and contains no secrets.

## Troubleshooting

<details>
<summary><code>codex: command not found</code></summary>

The Codex CLI is not installed or is not on your `PATH`. Run `codex --version` in the same terminal you launch Claude Code from.

</details>

<details>
<summary><code>spawn ... ENOENT</code> — broken Codex install</summary>

npm lists the package as installed and `which codex` returns a path, yet every `codex` call fails. This is not a missing installation: the native core binary did not survive unpacking, so the JavaScript wrapper is present but the executable it launches is not.

A reinstall usually fixes it and updates the version at the same time:

```bash
npm install -g @openai/codex
```

If that doesn't help, clear the cache as well:

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

Full diagnosis, including the macOS quarantine case: [docs/codex-troubleshooting.md](docs/codex-troubleshooting.md).

</details>

<details>
<summary>Codex refuses to generate an image</summary>

Built-in image generation may be unavailable on your current plan or disabled in settings. The agent returns the Codex error verbatim — read it, the reason is usually stated there.

Fallback: set `OPENAI_API_KEY` and go through the Images API directly. That route requires organisation verification at `platform.openai.com`.

</details>

<details>
<summary>Files don't show up in the expected folder</summary>

Check that the path in your brief is absolute, or that it exists relative to the current working directory. The agent will `mkdir -p` a folder, but only when the task names it unambiguously.

</details>

<details>
<summary>Generation takes a long time</summary>

That's normal for large batches. Long generations move to the background, and Claude Code notifies you when they finish.

</details>

## License

[MIT](LICENSE)
