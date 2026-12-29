# pi-theme-blood

Port of the **Blood** theme (by [lucasbsartor](https://github.com/lucasbsartor)) to
[pi](https://pi.dev) — near-black, bone white and one red.

Two theme files, because pi themes are single-appearance and the source theme shipped dark + light variants:

| File | Name | Appearance |
|---|---|---|
| `themes/blood.json` | `blood` | dark |
| `themes/blood-light.json` | `blood-light` | light |

## Install

Copy the two files into `~/.pi/agent/themes/`:

```bash
cp themes/blood.json themes/blood-light.json ~/.pi/agent/themes/
```

Or install the repo as a pi package:

```bash
pi install git:github.com/Naab2k3/pi-theme-blood
```

Then set the theme in `~/.pi/agent/settings.json`:

```json
{
  "theme": "blood"
}
```

Use `"blood-light/blood"` to follow the terminal's light/dark appearance, or `pi --use-theme blood` for one run.

## Palette mapping

Source colors are the dark variant unless noted. Alpha hex from the source is pre-blended because pi theme colors are opaque.

| pi token | value | source |
|---|---|---|
| `text` | `#f0f0f0` | `text` |
| `muted` | `#a2a2a2` | `textMuted` |
| `dim` | `#7c7c7c` | derived between `textMuted` and the 8% borders |
| `accent`, `borderAccent`, `mdHr` | `#e62a45` | `accent` / `focus` |
| `border` | `#2f2f2f` | `border` `#ffffff14` over canvas, lifted slightly so frames stay visible |
| `borderMuted` | `#1f1f1f` | same, darker |
| `userMessageBg` | `#1d1d1d` | `messageSurface` |
| `selectedBg` | `#2f1518` | `sidebarRowActive` / `sidebarRowSelected` blended |
| `searchMatchBg` / `searchMatchText` | `#5a1620` / `#ffffff` | `searchMatchBackground` / `searchMatchForeground` |
| `success`, `toolDiffAdded` | `#8fae7c` | `diff.plus` / `--success` |
| `error`, `toolDiffRemoved` | `#ff6a7f` | `diff.minus` (`error` `#de3047` is too dark for text on `#090909`) |
| `warning` | `#e0a53f` | `warning` |
| `mdHeading`, `syntaxKeyword` | `#f23652` | `syntax.keyword` / `syntax.title` |
| `mdCode`, `syntaxString`, `syntaxNumber` | `#d1bc8c` | `syntax.string` / `syntax.number` |
| `syntaxFunction` | `#ffffff` | `syntax.function` |
| `syntaxType` | `#a8a195` | `syntax.type` |
| `syntaxOperator` | `#8a8580` | `syntax.operator` |
| `syntaxPunctuation`, `syntaxComment` | `#827d77` | `syntax.punctuation` / `syntax.comment` |

`thinkingOff` … `thinkingMax` are a pi-only ramp (7 levels). The source theme has no equivalent, so it goes from neutral grey to the accent red.

The light theme mirrors `variants.light` from the source: canvas `#fcfaf7`, text `#1c1917`, accent shifted to `#c01530` for contrast on a light background.

## Not portable

The source theme carries a `css` block that pi cannot honor — pi themes only map color tokens:

- the glitch/scanline SVG behind assistant `<h1>`
- hand-drawn underline under `<h2>`
- diagonal-hatch `blockquote` and strikethrough `del`
- the pixel-art bubble and 3 s hover reveal on user messages
- custom checkbox styling and caret color

Those would need a pi extension, not a theme.

## Source

`source/blood.original.json` is the theme as received, unmodified: Cursor/VS Code style with `colors`, `variants`, `syntax` and `css`. Credits to the original author, lucasbsartor.
