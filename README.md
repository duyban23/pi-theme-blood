# pi-theme-blood

Ports of the **Blood** theme (by [lucasbsartor](https://github.com/lucasbsartor)) to terminal agents — near-black, bone white and one red.

| Agent | Files | Notes |
|---|---|---|
| [pi](https://pi.dev) | `themes/blood.json`, `themes/blood-light.json` | one file per appearance (pi themes are single-appearance) |
| [opencode](https://opencode.ai) v2 | `opencode/blood.json` | one file, `dark` + `light` per token |
| [Codex CLI](https://github.com/openai/codex) | `codex/blood.tmTheme` | TextMate theme: syntax highlighting + diffs only |

`source/blood.original.json` is the theme as received (unmodified, Cursor-style: `colors`, `variants`, `syntax`, `css`).

## pi

```bash
cp themes/blood.json themes/blood-light.json ~/.pi/agent/themes/
```

Or install as a pi package: `pi install git:github.com/duyban23/pi-theme-blood`.

`~/.pi/agent/settings.json`:

```json
{ "theme": "blood-light/blood" }
```

Use `"blood"` to pin dark. Themes are single-appearance, so `blood-light` (name `blood-light`) is a separate file and `"a/b"` follows the terminal's light/dark appearance.

## opencode v2

```bash
mkdir -p ~/.config/opencode/themes
cp opencode/blood.json ~/.config/opencode/themes/
```

`~/.config/opencode/cli.json`:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "theme": { "name": "blood", "mode": "system" }
}
```

The theme name is the filename without `.json`. `mode` is `system`, `dark`, or `light`; the theme carries both variants so `system` works. Other `cli.json` keys are left untouched — merge the `theme` block if the file already exists.

opencode v1 is not covered: v1 reads `tui.json` (`"theme": "blood"`) instead of `cli.json`.

## Codex CLI

```bash
mkdir -p ~/.codex/themes
cp codex/blood.tmTheme ~/.codex/themes/
```

`~/.codex/config.toml`:

```toml
[tui]
theme = "blood"
```

The theme name is the kebab-case filename without `.tmTheme`; `/theme` in the TUI lists it as `blood (custom)`. Codex only themes fenced code blocks and diffs — everything else uses the terminal's palette, so there is no light tmTheme here (the shipped file is the dark variant).

## Palette (dark variant of the source)

| Role | Value | Source |
|---|---|---|
| canvas / background | `#090909` | `canvas` |
| surface / panel | `#111111` | `surface`, `codeBackground` |
| message surface | `#1d1d1d` | `messageSurface` |
| text | `#f0f0f0` | `text` |
| muted | `#a2a2a2` | `textMuted` |
| dim | `#7c7c7c` | derived between `textMuted` and the borders |
| accent / red | `#e62a45` | `accent`, `focus` |
| border | `#2f2f2f` | `border` `#ffffff14` over canvas, lifted so frames stay visible |
| keyword / heading | `#f23652` | `syntax.keyword`, `syntax.title` |
| string / number | `#d1bc8c` | `syntax.string`, `syntax.number` |
| function | `#ffffff` | `syntax.function` |
| type | `#a8a195` | `syntax.type` |
| operator | `#8a8580` | `syntax.operator` |
| punctuation / comment | `#827d77` | `syntax.punctuation`, `syntax.comment` |
| success / diff added | `#8fae7c` | `diff.plus`, `--success` |
| error / diff removed | `#ff6a7f` | `diff.minus` |
| warning | `#e0a53f` | `warning` |

Light palette comes from `variants.light`: canvas `#fcfaf7`, text `#1c1917`, muted `#574f47`, keyword/link `#c01530`, string `#755600`, plus `#4a6b36` success and `#a8122a` error.

Notes on fidelity:

- Alpha hex from the source is pre-blended; pi, opencode, and tmTheme colors are opaque.
- pi's `error` uses `#ff6a7f` and opencode's `error` uses `#ff6a7f`; the source `error` `#de3047` is too dark for text on `#090909`.
- pi's `thinkingOff` … `thinkingMax` is a seven-step grey → red ramp, since the source theme has no analogue.
- Codex tmTheme cannot carry background chrome, so the code-block/diff colors are the only thing it sets.

## Not portable

The source theme carries a `css` block that no terminal agent honors — it becomes a theme file only:

- the glitch/scanline SVG behind assistant `<h1>`
- the hand-drawn underline under `<h2>`
- diagonal-hatch `blockquote` and strikethrough `del`
- the pixel-art bubble and 3 s hover reveal on user messages
- custom checkbox styling and caret color
