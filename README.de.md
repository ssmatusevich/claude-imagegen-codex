<div align="center">

<img src="https://raw.githubusercontent.com/ssmatusevich/claude-imagegen-codex/HEAD/.github/assets/banner.png" alt="imagegen-codex — image generation for Claude Code">

**Bildgenerierung direkt in Claude Code, angetrieben von der Codex CLI**

Beschreibe in ganz normaler Sprache, was du willst — und bekomme fertige PNGs.
Mehrere Bilder entstehen parallel, jedes durch einen eigenen Agenten.

[![Version](https://img.shields.io/badge/version-1.1.0-2f81f7?style=flat-square)](https://github.com/ssmatusevich/claude-imagegen-codex/releases)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/requires-Codex%20CLI-6e7681?style=flat-square)](https://developers.openai.com/codex/cli)

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · **Deutsch**

</div>

---

Das Plugin nutzt das eingebaute Bild-Tool von Codex (`gpt-image-2`). Es läuft über ein ChatGPT-Abo — ein separater `OPENAI_API_KEY` ist also **nicht nötig**.

```text
/imagegen minimalistisches Logo, korallenroter Fuchs auf cremefarbenem Hintergrund 3 ./assets/
```

```text
✓ ./assets/fox-logo-01.png
✓ ./assets/fox-logo-02.png
✓ ./assets/fox-logo-03.png
```

## Funktionen

- **Freier Brief.** Keine starre Syntax — schreib ihn so, wie du denkst; der Befehl ermittelt Beschreibung, Anzahl, Ordner und Dateinamen von selbst.
- **Echte Parallelität.** Fünf Bilder heißt fünf gleichzeitige Agenten, nicht fünf Aufrufe nacheinander.
- **Gezielte Wiederholungen.** Schlägt eine von sechs Generierungen fehl, läuft auch nur diese eine noch einmal.
- **Kein API-Key.** Ein aktives ChatGPT-Abo genügt.
- **Skills für Art Direction.** Zwei umfangreiche Regelwerke für Web- und Mobile-Design: Komposition, Farbpalette, Typografie — und wie du den generischen „AI-Look“ vermeidest.

## Voraussetzungen

| Voraussetzung | So prüfst du es |
| --- | --- |
| Claude Code mit Plugin-Unterstützung | `claude --version` |
| Codex CLI in deinem `PATH` | `codex --version` |
| ChatGPT-Abo mit Bildgenerierung | — |
| **Bei Codex angemeldet** | `codex login status` |

> [!IMPORTANT]
> Vor dem ersten Lauf musst du bei Codex angemeldet sein. Führe `codex login` in einem normalen Terminal aus — es öffnet den Browser für die Anmeldung mit ChatGPT. Das ist ein einmaliger Schritt pro Rechner.
>
> Das Plugin kann das nicht für dich übernehmen: `codex exec` läuft nicht interaktiv, ohne bestehende Sitzung gibt es also einfach einen Fehler zurück, statt dich zur Anmeldung aufzufordern.

## Installation

**1. Codex CLI installieren oder aktualisieren**

```bash
npm install -g @openai/codex
```

Der Befehl lässt sich in jedem Zustand gefahrlos ausführen — er installiert Codex, falls es fehlt, und aktualisiert es, falls es veraltet ist. Prüfe danach, ob es tatsächlich läuft:

```bash
codex --version
```

Das muss `codex-cli <Version>` ausgeben und sauber beendet werden. Schlägt es mit `spawn ... ENOENT` fehl, ist die Installation nicht etwa nicht vorhanden, sondern defekt — siehe [Fehlerbehebung](#fehlerbehebung).

**2. Anmelden**

```bash
codex login
```

**3. Plugin installieren**

```text
/plugin marketplace add ssmatusevich/claude-imagegen-codex
/plugin install imagegen-codex@imagegen-codex-marketplace
```

Starte Claude Code neu, damit der Befehl und der Agent erkannt werden.

<details>
<summary>Aktualisieren und deinstallieren</summary>

Auf die neueste Version aktualisieren:

```text
/plugin marketplace update imagegen-codex-marketplace
```

Deinstallieren:

```text
/plugin uninstall imagegen-codex@imagegen-codex-marketplace
```

</details>

## Verwendung

```text
/imagegen <was gezeichnet werden soll> [anzahl] [ordner] [namen] [bildunterschrift]
```

Die Reihenfolge der Argumente ist frei — alles wird als gewöhnlicher Text übergeben.

**Ein einzelnes Bild im aktuellen Ordner**

```text
/imagegen Berglandschaft bei Sonnenuntergang, ruhiges warmes Licht
```

**Drei Varianten einer Idee**

```text
/imagegen heldenhaftes Kriegerporträt 3 ./images/ hero
```

**Hochformat mit explizitem Namen**

```text
/imagegen abstrakte Komposition, Blau und Gold, vertikal 9:16 1 ~/Desktop/art/ composition-01
```

**Standardwerte**

| Parameter | Wenn weggelassen |
| --- | --- |
| Anzahl | 1 |
| Ordner | aktuelles Arbeitsverzeichnis |
| Dateinamen | Slug aus der Beschreibung + Index — `mountains-01.png` |
| Format | PNG |

## Wie es funktioniert

```mermaid
flowchart LR
    A["/imagegen<br/>Brief"] --> B{"Parsen:<br/>Szenen, N, Ordner, Namen"}
    B --> C1["Agent 1"]
    B --> C2["Agent 2"]
    B --> C3["Agent N"]
    C1 --> D1["codex exec"]
    C2 --> D2["codex exec"]
    C3 --> D3["codex exec"]
    D1 --> E["PNG + Pfade"]
    D2 --> E
    D3 --> E
```

1. Der Befehl `/imagegen` parst den Brief und erstellt pro Bild eine Aufgabe.
2. Jede Aufgabe geht an einen eigenen `imagegen-codex`-Subagenten — bis zu 6–8 gleichzeitig, der Rest folgt in Wellen.
3. Jeder Agent macht **genau einen** `codex exec`-Aufruf mit `--sandbox workspace-write` und `-C <folder>`.
4. Codex rendert das Bild mit seinem eingebauten Bild-Tool und speichert eine PNG-Datei.
5. Der Befehl sammelt die Pfade ein und meldet das Ergebnis zurück.

> Die Parallelisierung übernimmt Claude, nicht Codex. Ein einzelner Codex-Aufruf ist immer für genau ein Bild zuständig — das macht Wiederholungen billig und hält dich von internen Limits fern.

## Was im Plugin steckt

| Komponente | Typ | Zweck |
| --- | --- | --- |
| [`/imagegen`](commands/imagegen.md) | Befehl | Parst den Brief und verteilt die Arbeit auf parallele Generierungen |
| [`imagegen-codex`](agents/imagegen-codex.md) | Subagent | Schlanker Forwarder: ein `codex exec`, ein Bild |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | Skill | Art Direction für Landingpages und Marketing-Websites |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | Skill | Art Direction für Screens von Mobile-Apps |

## Sicherheit

Codex läuft in der Sandbox mit `--sandbox workspace-write`: Schreibzugriffe bleiben auf den Zielordner beschränkt. Der Modus `danger-full-access` kommt nie zum Einsatz.

Das Plugin sammelt keine Telemetriedaten, stellt außer über Codex selbst keine Netzwerkanfragen und enthält keine Geheimnisse.

## Fehlerbehebung

<details>
<summary><code>codex: command not found</code></summary>

Die Codex CLI ist nicht installiert oder liegt nicht in deinem `PATH`. Führe `codex --version` in demselben Terminal aus, aus dem du auch Claude Code startest.

</details>

<details>
<summary><code>spawn ... ENOENT</code> — defekte Codex-Installation</summary>

npm führt das Paket als installiert, `which codex` liefert einen Pfad, und trotzdem schlägt jeder `codex`-Aufruf fehl. Das ist keine fehlende Installation: Die native Kern-Binärdatei hat das Entpacken nicht überstanden — der JavaScript-Wrapper ist also da, die ausführbare Datei, die er startet, aber nicht.

Eine Neuinstallation behebt das meistens und bringt zugleich die Version auf den neuesten Stand:

```bash
npm install -g @openai/codex
```

Hilft das nicht, leere zusätzlich den Cache:

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

Vollständige Diagnose, inklusive des macOS-Quarantäne-Falls: [docs/codex-troubleshooting.md](docs/codex-troubleshooting.md).

</details>

<details>
<summary>Codex weigert sich, ein Bild zu generieren</summary>

Die eingebaute Bildgenerierung ist in deinem aktuellen Tarif womöglich nicht verfügbar oder in den Einstellungen deaktiviert. Der Agent gibt den Fehler von Codex wortwörtlich zurück — lies ihn, der Grund steht dort meistens drin.

Notlösung: Setze `OPENAI_API_KEY` und nutze die Images API direkt. Dieser Weg setzt eine Verifizierung deiner Organisation auf `platform.openai.com` voraus.

</details>

<details>
<summary>Die Dateien tauchen nicht im erwarteten Ordner auf</summary>

Prüfe, ob der Pfad in deinem Brief absolut ist oder relativ zum aktuellen Arbeitsverzeichnis existiert. Der Agent legt einen Ordner per `mkdir -p` an, aber nur, wenn die Aufgabe ihn eindeutig benennt.

</details>

<details>
<summary>Die Generierung dauert lange</summary>

Bei großen Stapeln ist das normal. Lange Generierungen wandern in den Hintergrund, und Claude Code benachrichtigt dich, sobald sie fertig sind.

</details>

## Lizenz

[MIT](LICENSE)
