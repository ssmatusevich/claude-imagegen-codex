<div align="center">

<img src="https://raw.githubusercontent.com/ssmatusevich/claude-imagegen-codex/HEAD/.github/assets/banner.png" alt="imagegen-codex — image generation for Claude Code">

**Генерация изображений в Claude Code через Codex CLI**

Пишешь бриф обычным текстом — получаешь готовые PNG.
Несколько картинок рисуются параллельно, каждая своим агентом.

[![Version](https://img.shields.io/badge/version-1.1.0-2f81f7?style=flat-square)](https://github.com/ssmatusevich/claude-imagegen-codex/releases)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/requires-Codex%20CLI-6e7681?style=flat-square)](https://developers.openai.com/codex/cli)

[English](README.md) · **Русский** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md)

</div>

---

Плагин использует встроенный image-tool Codex (`gpt-image-2`). Он работает на подписке ChatGPT, поэтому **отдельный `OPENAI_API_KEY` не нужен**.

```text
/imagegen минималистичный логотип, коралловая лиса на кремовом фоне 3 ./assets/
```

```text
✓ ./assets/fox-logo-01.png
✓ ./assets/fox-logo-02.png
✓ ./assets/fox-logo-03.png
```

## Возможности

- **Свободный бриф.** Никакого строгого синтаксиса — пишешь как думаешь, команда сама разбирает описание, количество, папку и имена файлов.
- **Настоящий параллелизм.** Пять картинок — пять одновременных агентов, а не пять последовательных вызовов.
- **Точечный ретрай.** Упала одна генерация из шести — перезапустится только она.
- **Без API-ключа.** Достаточно активной подписки ChatGPT.
- **Скиллы арт-дирекшена.** Два больших набора правил для веб- и мобильного дизайна: композиция, палитра, типографика, борьба с «AI-шным» видом.

## Требования

| Требование | Проверка |
| --- | --- |
| Claude Code с поддержкой плагинов | `claude --version` |
| Codex CLI в `PATH` | `codex --version` |
| Подписка ChatGPT с доступом к генерации изображений | — |
| **Выполнен вход в Codex** | `codex login status` |

> [!IMPORTANT]
> Перед первым запуском нужно авторизоваться в Codex. Выполни `codex login` в обычном терминале — откроется браузер для входа в ChatGPT. Это разовый шаг на каждой машине.
>
> Плагин не может сделать это за тебя: `codex exec` неинтерактивен, поэтому без готовой сессии он просто вернёт ошибку, а не предложит войти.

## Установка

**1. Установи или обнови Codex CLI**

```bash
npm install -g @openai/codex
```

Команду безопасно запускать в любом состоянии — она поставит Codex, если его нет, и обновит, если стоит старая версия. Затем убедись, что он реально запускается:

```bash
codex --version
```

Должно напечатать `codex-cli <версия>` и завершиться без ошибки. Если падает с `spawn ... ENOENT` — установка не отсутствует, а битая, см. [Устранение неполадок](#устранение-неполадок).

**2. Войди в аккаунт**

```bash
codex login
```

**3. Установи плагин**

```text
/plugin marketplace add ssmatusevich/claude-imagegen-codex
/plugin install imagegen-codex@imagegen-codex-marketplace
```

Перезапусти Claude Code, чтобы команда и агент подхватились.

<details>
<summary>Обновление и удаление</summary>

Обновить до свежей версии:

```text
/plugin marketplace update imagegen-codex-marketplace
```

Удалить:

```text
/plugin uninstall imagegen-codex@imagegen-codex-marketplace
```

</details>

## Использование

```text
/imagegen <что нарисовать> [сколько] [папка] [имена] [подпись]
```

Порядок аргументов свободный — всё передаётся обычным текстом.

**Одна картинка в текущую папку**

```text
/imagegen пейзаж гор на закате, спокойный тёплый свет
```

**Три варианта одной идеи**

```text
/imagegen героический портрет воина 3 ./images/ hero
```

**Вертикальный формат с явным именем**

```text
/imagegen абстракция, синий и золотой, вертикаль 9:16 1 ~/Desktop/art/ composition-01
```

**Значения по умолчанию**

| Параметр | Если не указан |
| --- | --- |
| Количество | 1 |
| Папка | текущая рабочая директория |
| Имена файлов | slug из описания + индекс — `mountains-01.png` |
| Формат | PNG |

## Как это работает

```mermaid
flowchart LR
    A["/imagegen<br/>бриф"] --> B{"Разбор:<br/>сцены, N, папка, имена"}
    B --> C1["агент 1"]
    B --> C2["агент 2"]
    B --> C3["агент N"]
    C1 --> D1["codex exec"]
    C2 --> D2["codex exec"]
    C3 --> D3["codex exec"]
    D1 --> E["PNG + пути"]
    D2 --> E
    D3 --> E
```

1. Команда `/imagegen` разбирает бриф и собирает по одному заданию на каждое изображение.
2. Для каждого задания запускается отдельный субагент `imagegen-codex` — до 6–8 одновременно, остальные волнами.
3. Каждый агент делает **ровно один** вызов `codex exec` с флагами `--sandbox workspace-write` и `-C <папка>`.
4. Codex рисует встроенным image-tool и сохраняет PNG.
5. Команда собирает пути и показывает результат.

> Параллелит Claude, а не Codex. Один вызов Codex всегда отвечает ровно за одну картинку — так проще ретраить и не упираться во внутренние лимиты.

## Состав плагина

| Компонент | Тип | Назначение |
| --- | --- | --- |
| [`/imagegen`](commands/imagegen.md) | команда | Разбирает бриф и раскидывает работу на параллельные генерации |
| [`imagegen-codex`](agents/imagegen-codex.md) | субагент | Тонкий форвардер: один `codex exec` — одна картинка |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | скилл | Арт-дирекшен лендингов и маркетинговых сайтов |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | скилл | Арт-дирекшен экранов мобильных приложений |

## Безопасность

Codex запускается в песочнице с `--sandbox workspace-write`: запись разрешена только внутри целевой папки. Режим `danger-full-access` не используется.

Плагин не собирает телеметрию, не делает сетевых запросов помимо самого Codex и не содержит секретов.

## Устранение неполадок

<details>
<summary><code>codex: command not found</code></summary>

Codex CLI не установлен или недоступен в `PATH`. Проверь `codex --version` в том же терминале, откуда запускаешь Claude Code.

</details>

<details>
<summary><code>spawn ... ENOENT</code> — битая установка Codex</summary>

npm показывает пакет установленным, `which codex` возвращает путь, но любой вызов `codex` падает. Это не отсутствующая установка: нативный бинарник ядра не доехал при распаковке, поэтому JS-обёртка на месте, а исполняемого файла, который она запускает, нет.

Обычно лечится переустановкой, заодно подтягивается свежая версия:

```bash
npm install -g @openai/codex
```

Если не помогло — с очисткой кэша:

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

Подробный разбор, включая случай с карантином macOS: [docs/codex-troubleshooting.md](docs/codex-troubleshooting.md).

</details>

<details>
<summary>Codex отказывается генерировать изображение</summary>

Встроенная генерация может быть недоступна на текущем тарифе или отключена в настройках. Агент возвращает текст ошибки Codex дословно — смотри его, там обычно указана причина.

Запасной путь: задать `OPENAI_API_KEY` и пойти через прямой вызов Images API. Для этого нужна верификация организации на `platform.openai.com`.

</details>

<details>
<summary>Файлы не появляются в нужной папке</summary>

Проверь, что путь в брифе абсолютный либо существует относительно текущей рабочей директории. Агент создаёт папку через `mkdir -p`, но только если она однозначно указана в задании.

</details>

<details>
<summary>Генерация идёт долго</summary>

Это нормально для больших партий. При длительных генерациях агенты уходят в фоновый режим, и Claude Code уведомит по готовности.

</details>

## Лицензия

[MIT](LICENSE)
