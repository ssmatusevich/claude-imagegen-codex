<div align="center">

<img src="https://raw.githubusercontent.com/ssmatusevich/claude-imagegen-codex/HEAD/.github/assets/banner.png" alt="imagegen-codex — image generation for Claude Code">

**在 Claude Code 中生成图像，由 Codex CLI 驱动**

用日常语言描述你想要的画面，直接拿到成品 PNG。
多张图像并行渲染，每张都由独立的代理负责。

[![Version](https://img.shields.io/badge/version-1.1.0-2f81f7?style=flat-square)](https://github.com/ssmatusevich/claude-imagegen-codex/releases)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/requires-Codex%20CLI-6e7681?style=flat-square)](https://developers.openai.com/codex/cli)

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [Español](README.es.md) · [Deutsch](README.de.md)

</div>

---

插件调用的是 Codex 内置的图像工具（`gpt-image-2`），依托 ChatGPT 订阅运行，因此**无需单独配置 `OPENAI_API_KEY`**。

```text
/imagegen 极简 logo，米色背景上的珊瑚色狐狸 3 ./assets/
```

```text
✓ ./assets/fox-logo-01.png
✓ ./assets/fox-logo-02.png
✓ ./assets/fox-logo-03.png
```

## 功能特性

- **自由格式的需求描述。** 没有死板的语法，想怎么写就怎么写，命令会自行解析出画面描述、数量、目录和文件名。
- **真正的并行。** 五张图就是五个同时工作的代理，而不是五次串行调用。
- **精准重试。** 六张图里有一张失败，就只重跑那一张。
- **无需 API key。** 有一个可用的 ChatGPT 订阅就够了。
- **艺术指导技能。** 两套面向 Web 与移动端设计的详尽规则：构图、配色、排版，以及如何避开那股千篇一律的「AI 味」。

## 环境要求

| 要求 | 检查方式 |
| --- | --- |
| 支持插件的 Claude Code | `claude --version` |
| `PATH` 中可用的 Codex CLI | `codex --version` |
| 开通图像生成的 ChatGPT 订阅 | — |
| **已登录 Codex** | `codex login status` |

> [!IMPORTANT]
> 首次运行前必须先登录 Codex。在普通终端里执行 `codex login`，它会打开浏览器完成 ChatGPT 登录。每台机器只需做一次。
>
> 插件没法替你完成这一步：`codex exec` 是非交互式的，没有现成的会话时，它只会直接返回报错，而不会提示你登录。

## 安装

**1. 安装或更新 Codex CLI**

```bash
npm install -g @openai/codex
```

这条命令在任何状态下执行都是安全的 — 没装就装上，版本旧了就更新。然后确认它确实能跑起来：

```bash
codex --version
```

它应当输出 `codex-cli <版本号>` 并正常退出。如果报的是 `spawn ... ENOENT`，说明不是没装，而是装坏了 — 参见[疑难排查](#疑难排查)。

**2. 登录**

```bash
codex login
```

**3. 安装插件**

```text
/plugin marketplace add ssmatusevich/claude-imagegen-codex
/plugin install imagegen-codex@imagegen-codex-marketplace
```

重启 Claude Code，让命令和代理生效。

<details>
<summary>更新与卸载</summary>

更新到最新版本：

```text
/plugin marketplace update imagegen-codex-marketplace
```

卸载：

```text
/plugin uninstall imagegen-codex@imagegen-codex-marketplace
```

</details>

## 使用方法

```text
/imagegen <画什么> [数量] [目录] [文件名] [说明]
```

参数顺序随意，全部按普通文本传入。

**在当前目录生成一张图**

```text
/imagegen 日落时分的山地风景，宁静温暖的光线
```

**同一个想法的三种变体**

```text
/imagegen 英雄战士肖像 3 ./images/ hero
```

**竖版格式并指定文件名**

```text
/imagegen 抽象构图，蓝色与金色，竖版 9:16 1 ~/Desktop/art/ composition-01
```

**默认值**

| 参数 | 省略时 |
| --- | --- |
| 数量 | 1 |
| 目录 | 当前工作目录 |
| 文件名 | 由描述生成的 slug + 序号 — `mountains-01.png` |
| 格式 | PNG |

## 工作原理

```mermaid
flowchart LR
    A["/imagegen<br/>需求描述"] --> B{"解析：<br/>场景、数量、目录、文件名"}
    B --> C1["代理 1"]
    B --> C2["代理 2"]
    B --> C3["代理 N"]
    C1 --> D1["codex exec"]
    C2 --> D2["codex exec"]
    C3 --> D3["codex exec"]
    D1 --> E["PNG + 路径"]
    D2 --> E
    D3 --> E
```

1. `/imagegen` 命令解析需求描述，为每张图像构建一个任务。
2. 每个任务交给各自的 `imagegen-codex` 子代理处理，同时最多 6～8 个，其余分批排队。
3. 每个代理**只发起一次** `codex exec` 调用，带上 `--sandbox workspace-write` 和 `-C <目录>`。
4. Codex 用内置图像工具渲染图像并保存为 PNG。
5. 命令汇总所有路径并返回结果。

> 并行是 Claude 做的，不是 Codex。一次 Codex 调用永远只负责一张图，这让重试的代价很低，也不容易撞上内部限制。

## 插件内容

| 组件 | 类型 | 用途 |
| --- | --- | --- |
| [`/imagegen`](commands/imagegen.md) | 命令 | 解析需求描述，并把工作拆分成并行的生成任务 |
| [`imagegen-codex`](agents/imagegen-codex.md) | 子代理 | 轻量转发器：一次 `codex exec`，一张图 |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | 技能 | 落地页与营销站点的艺术指导 |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | 技能 | 移动端 App 界面的艺术指导 |

## 安全性

Codex 在 `--sandbox workspace-write` 沙箱中运行：写入被限制在目标目录内。绝不会使用 `danger-full-access` 模式。

插件不采集任何遥测数据，除 Codex 自身外不发起任何网络请求，也不包含任何密钥。

## 疑难排查

<details>
<summary><code>codex: command not found</code></summary>

Codex CLI 没有安装，或者不在 `PATH` 里。请在启动 Claude Code 的同一个终端中执行 `codex --version`。

</details>

<details>
<summary><code>spawn ... ENOENT</code> — Codex 安装损坏</summary>

npm 显示包已经装好，`which codex` 也能返回路径，但每次调用 `codex` 都失败。这并不是漏装了：解包时原生核心二进制文件没能落地，于是 JS 包装器还在，它要启动的那个可执行文件却不在。

重新装一遍通常就能解决，顺带还把版本更新了：

```bash
npm install -g @openai/codex
```

如果这样还不行，就连缓存一起清掉：

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

完整的诊断流程（含 macOS 隔离属性的情形）：[docs/codex-troubleshooting.md](docs/codex-troubleshooting.md)。

</details>

<details>
<summary>Codex 拒绝生成图像</summary>

内置图像生成可能在你当前的套餐中不可用，或者在设置里被关掉了。代理会原样返回 Codex 的报错信息 — 读一读，原因通常就写在里面。

备选方案：设置 `OPENAI_API_KEY`，直接走 Images API。这条路需要在 `platform.openai.com` 完成组织认证。

</details>

<details>
<summary>文件没有出现在预期的目录里</summary>

检查需求描述中的路径是否为绝对路径，或者相对当前工作目录确实存在。代理会执行 `mkdir -p` 创建目录，但前提是任务里把目录写清楚了。

</details>

<details>
<summary>生成耗时很长</summary>

批量较大时这很正常。耗时较长的生成会转入后台，完成后 Claude Code 会通知你。

</details>

## 许可证

[MIT](LICENSE)
