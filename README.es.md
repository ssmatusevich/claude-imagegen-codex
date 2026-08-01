<div align="center">

<img src="https://raw.githubusercontent.com/ssmatusevich/claude-imagegen-codex/HEAD/.github/assets/banner.png" alt="imagegen-codex — image generation for Claude Code">

**Generación de imágenes dentro de Claude Code, impulsada por el Codex CLI**

Describe lo que quieres en lenguaje natural y obtén PNG terminados.
Varias imágenes se renderizan en paralelo, cada una a cargo de su propio agente.

[![Version](https://img.shields.io/badge/version-1.1.0-2f81f7?style=flat-square)](https://github.com/ssmatusevich/claude-imagegen-codex/releases)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![Codex](https://img.shields.io/badge/requires-Codex%20CLI-6e7681?style=flat-square)](https://developers.openai.com/codex/cli)

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · **Español** · [Deutsch](README.de.md)

</div>

---

El plugin usa la herramienta de imágenes integrada de Codex (`gpt-image-2`). Funciona con una suscripción a ChatGPT, así que **no hace falta una `OPENAI_API_KEY` aparte**.

```text
/imagegen logotipo minimalista, zorro coral sobre fondo crema 3 ./assets/
```

```text
✓ ./assets/fox-logo-01.png
✓ ./assets/fox-logo-02.png
✓ ./assets/fox-logo-03.png
```

## Características

- **Brief en formato libre.** Sin sintaxis rígida: escríbelo como lo pienses y el comando deduce por su cuenta la descripción, la cantidad, la carpeta y los nombres de archivo.
- **Paralelismo real.** Cinco imágenes son cinco agentes simultáneos, no cinco llamadas en fila.
- **Reintentos selectivos.** Si falla una generación de seis, solo esa se vuelve a ejecutar.
- **Sin clave de API.** Basta con una suscripción activa a ChatGPT.
- **Skills de dirección de arte.** Dos conjuntos amplios de reglas para diseño web y móvil: composición, paleta, tipografía y cómo evitar el típico «look de IA».

## Requisitos

| Requisito | Cómo comprobarlo |
| --- | --- |
| Claude Code con soporte de plugins | `claude --version` |
| Codex CLI en tu `PATH` | `codex --version` |
| Suscripción a ChatGPT con generación de imágenes | — |
| **Sesión iniciada en Codex** | `codex login status` |

> [!IMPORTANT]
> Antes de la primera ejecución debes haber iniciado sesión en Codex. Ejecuta `codex login` en una terminal normal: se abrirá el navegador para iniciar sesión con ChatGPT. Es un paso único por equipo.
>
> El plugin no puede hacerlo por ti: `codex exec` no es interactivo, así que sin una sesión existente simplemente devuelve un error en lugar de pedirte que inicies sesión.

## Instalación

**1. Instala o actualiza el Codex CLI**

```bash
npm install -g @openai/codex
```

Puedes ejecutarlo sin riesgo en cualquier situación: instala Codex si falta y lo actualiza si está desactualizado. Después confirma que arranca de verdad:

```bash
codex --version
```

Esto debe imprimir `codex-cli <versión>` y terminar sin errores. Si falla con `spawn ... ENOENT`, la instalación está rota, no ausente: consulta [Solución de problemas](#solucion-de-problemas).

**2. Inicia sesión**

```bash
codex login
```

**3. Instala el plugin**

```text
/plugin marketplace add ssmatusevich/claude-imagegen-codex
/plugin install imagegen-codex@imagegen-codex-marketplace
```

Reinicia Claude Code para que el comando y el agente se carguen.

<details>
<summary>Actualizar y desinstalar</summary>

Actualiza a la última versión:

```text
/plugin marketplace update imagegen-codex-marketplace
```

Desinstala:

```text
/plugin uninstall imagegen-codex@imagegen-codex-marketplace
```

</details>

## Uso

```text
/imagegen <qué dibujar> [cantidad] [carpeta] [nombres] [rótulo]
```

El orden de los argumentos es libre: todo se pasa como texto normal.

**Una sola imagen en la carpeta actual**

```text
/imagegen paisaje de montaña al atardecer, luz cálida y serena
```

**Tres variaciones sobre una misma idea**

```text
/imagegen retrato heroico de un guerrero 3 ./images/ hero
```

**Formato vertical con un nombre explícito**

```text
/imagegen composición abstracta, azul y dorado, vertical 9:16 1 ~/Desktop/art/ composition-01
```

**Valores por defecto**

| Parámetro | Si se omite |
| --- | --- |
| Cantidad | 1 |
| Carpeta | directorio de trabajo actual |
| Nombres de archivo | slug de la descripción + índice — `mountains-01.png` |
| Formato | PNG |

## Cómo funciona

```mermaid
flowchart LR
    A["/imagegen<br/>brief"] --> B{"Análisis:<br/>escenas, N, carpeta, nombres"}
    B --> C1["agente 1"]
    B --> C2["agente 2"]
    B --> C3["agente N"]
    C1 --> D1["codex exec"]
    C2 --> D2["codex exec"]
    C3 --> D3["codex exec"]
    D1 --> E["PNG + rutas"]
    D2 --> E
    D3 --> E
```

1. El comando `/imagegen` analiza el brief y crea una tarea por imagen.
2. Cada tarea va a su propio subagente `imagegen-codex`: hasta 6–8 a la vez, el resto en oleadas.
3. Cada agente hace **exactamente una** llamada a `codex exec` con `--sandbox workspace-write` y `-C <folder>`.
4. Codex renderiza la imagen con su herramienta de imágenes integrada y guarda un PNG.
5. El comando recopila las rutas y te devuelve el resultado.

> Quien paraleliza es Claude, no Codex. Una única llamada a Codex se encarga siempre de exactamente una imagen, lo que abarata los reintentos y te mantiene lejos de los límites internos.

## Qué incluye el plugin

| Componente | Tipo | Función |
| --- | --- | --- |
| [`/imagegen`](commands/imagegen.md) | comando | Analiza el brief y reparte el trabajo en generaciones paralelas |
| [`imagegen-codex`](agents/imagegen-codex.md) | subagente | Reenviador mínimo: un `codex exec`, una imagen |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | skill | Dirección de arte para landing pages y sitios de marketing |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | skill | Dirección de arte para pantallas de apps móviles |

## Seguridad

Codex se ejecuta en un sandbox con `--sandbox workspace-write`: las escrituras quedan confinadas a la carpeta de destino. El modo `danger-full-access` no se usa nunca.

El plugin no recopila telemetría, no hace peticiones de red más allá del propio Codex y no contiene secretos.

## Solución de problemas

<details>
<summary><code>codex: command not found</code></summary>

El Codex CLI no está instalado o no está en tu `PATH`. Ejecuta `codex --version` en la misma terminal desde la que abres Claude Code.

</details>

<details>
<summary><code>spawn ... ENOENT</code> — instalación de Codex rota</summary>

npm da el paquete por instalado y `which codex` devuelve una ruta, pero aun así todas las llamadas a `codex` fallan. No se trata de una instalación ausente: el binario nativo del núcleo no sobrevivió al desempaquetado, así que el envoltorio JS está ahí, pero el ejecutable que lanza no.

Reinstalar suele arreglarlo y, de paso, actualiza la versión:

```bash
npm install -g @openai/codex
```

Si eso no ayuda, limpia también la caché:

```bash
npm uninstall -g @openai/codex
npm cache clean --force
npm install -g @openai/codex
```

Diagnóstico completo, incluido el caso de la cuarentena de macOS: [docs/codex-troubleshooting.md](docs/codex-troubleshooting.md).

</details>

<details>
<summary>Codex se niega a generar una imagen</summary>

Puede que la generación de imágenes integrada no esté disponible en tu plan actual o esté desactivada en los ajustes. El agente devuelve el error de Codex tal cual: léelo, el motivo suele estar ahí.

Alternativa: define `OPENAI_API_KEY` y usa directamente la Images API. Esa vía exige verificar la organización en `platform.openai.com`.

</details>

<details>
<summary>Los archivos no aparecen en la carpeta esperada</summary>

Comprueba que la ruta de tu brief sea absoluta o que exista respecto al directorio de trabajo actual. El agente hará `mkdir -p` de una carpeta, pero solo cuando la tarea la indique sin ambigüedad.

</details>

<details>
<summary>La generación tarda mucho</summary>

Es normal en lotes grandes. Las generaciones largas pasan a segundo plano y Claude Code te avisa cuando terminan.

</details>

## Licencia

[MIT](LICENSE)
