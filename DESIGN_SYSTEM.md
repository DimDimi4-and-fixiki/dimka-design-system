# Neo-Brutalism (Normal + Acid) — Design System

Portable dual-mode style guide and CSS theme extracted from `dimka-web` so your websites, tech talks, and architecture presentations share one visual language.

Files in this repository:
- `tokens.json` — machine-readable design tokens for both **Normal** (default) and **Acid** modes
- `css/tokens.css` — framework-agnostic CSS custom properties (`:root` = Normal, `:root[data-theme="acid"]` / `.theme-acid` = Acid)
- `css/utilities.css` — mode-reactive grid/dot/hazard patterns, hard offset shadows, press motion, marquee animations
- `css/all.css` — combined plain-CSS entrypoint (`tokens.css` + `utilities.css`)
- `css/tailwind.css` — Tailwind CSS v4 `@theme inline` preset (all color utilities dynamically react to `data-theme="acid"`)
- `preview.html` — interactive browser cheat sheet with a live Normal / Acid toggle and click-to-copy HEX swatches

---

## 1. Two Official Color Modes

1. **Normal Mode (`:root`, default)** — *Editorial Neo-Brutalism*: calm paper/mist/sage/slate canvases paired with warm ochre (`#F2D55B`), mint emerald (`#4FD18B`), crimson-rose (`#C93B5F`), sky-teal (`#67C6D9`), and burnt terracotta (`#C25322`). Designed for effortless long-form reading and recruiter/enterprise review.
2. **Acid Mode (`data-theme="acid"` on `<html>` or `.theme-acid`)** — *Full-Voltage Acid Neo-Brutalism*: switches the exact same CSS variables to high-voltage neon (`#E8FF00`, `#39FF14`, `#FF00AA`, `#00F0FF`, `#FF4D00`, `#9D00FF`).

There is intentionally **no** ultra-acid / hue-rotating overdrive mode.

---

## 2. Core Visual Rules (The 5 Non-Negotiables)

1. **Zero border-radius (`0px`)** — every card, badge, button, image frame, and callout box has razor-sharp corners.
2. **Thick solid black borders** — `3px–4px` on web / Figma (`2.25pt–3pt` in PowerPoint, Keynote, Google Slides) in `#0A0A0A`.
3. **Hard offset shadows (zero blur)** — solid rectangles shifted `+4px` to `+10px` down-right. Never use soft blurred drop shadows.
4. **White or dark containers for dense text** — long bullet lists sit inside crisp `#FFFFFF` or `#141414` bordered cards so content stays readable in both Normal and Acid modes.
5. **No soft gradients** — flat color blocks only (the sole exception is the thin `6px` top accent stripe `pink -> yellow -> cyan`).

---

## 3. Dual-Mode Color Palette & Safe Contrast Matrix

| Token (`CSS var`) | Normal (Default) | Acid (`data-theme="acid"`) | Text Color On Top |
| --- | --- | --- | --- |
| `--acid-yellow` | `#F2D55B` (Warm Ochre) | `#E8FF00` (Acid Yellow) | `#0A0A0A` |
| `--acid-lime` | `#4FD18B` (Mint Emerald) | `#39FF14` (Acid Lime) | `#0A0A0A` |
| `--acid-pink` | `#C93B5F` (Crimson-Rose) | `#FF00AA` (Acid Pink) | `#FFFFFF` |
| `--acid-cyan` | `#67C6D9` (Sky-Teal) | `#00F0FF` (Acid Cyan) | `#0A0A0A` |
| `--acid-orange` | `#C25322` (Terracotta) | `#FF4D00` (Acid Orange) | `#FFFFFF` |
| `--acid-violet` | `#5B4B8A` (Indigo-Violet) | `#9D00FF` (Acid Violet) | `#FFFFFF` |
| `--acid-blue` | `#2B59C3` (Cobalt) | `#0047FF` (Acid Blue) | `#FFFFFF` |
| `--acid-danger` | `#C9362C` (Signal Red) | `#FF2A00` (Acid Danger) | `#FFFFFF` |
| `--acid-black` | `#0A0A0A` | `#0A0A0A` | `#FFFFFF`, yellow, lime, cyan |
| `--surface-white` | `#FFFFFF` | `#FFFFFF` | `#0A0A0A` |
| `--surface-soft-yellow` | `#EFEAD8` (Parchment) | `#F5FF7A` (Soft Yellow) | `#0A0A0A` |
| `--surface-cream` | `#FAF8F2` (Warm Paper) | `#FFFDF0` (Cream) | `#0A0A0A` |
| `--surface-dark-panel` | `#141414` | `#141414` | `#FFFFFF`, lime |

### Section Canvases

| Token | Normal (Default) | Acid (`data-theme="acid"`) |
| --- | --- | --- |
| `--canvas-hero` | `#F4F1E8` | `#E8FF00` |
| `--canvas-edge` | `#E3EDF2` | `#00F0FF` |
| `--canvas-experience` | `#FAF8F2` | `#FFFDF0` |
| `--canvas-projects` | `#0F1115` | `#0A0A0A` |
| `--canvas-ai` | `#2D3250` | `#FF00AA` |
| `--canvas-stack` | `#E4EFE8` | `#39FF14` |
| `--canvas-credentials` | `#393E56` | `#9D00FF` |
| `--canvas-footer` | `#DDD6C7` | `#FF4D00` |
| `--canvas-cta` | `#FAF8F2` | `#E8FF00` |

---

## 4. Typography (Latin + Cyrillic)

All three fonts are free on Google Fonts with full Russian/Cyrillic support:

1. **Display / Headings — `Unbounded`** (`600, 700, 800, 900`) — ALWAYS UPPERCASE, tight tracking (`-0.02em`), tight leading (`0.98–1.08`).
2. **Body / Bullets — `IBM Plex Sans`** (`400, 500, 600, 700`) — clean technical sans-serif for paragraphs and bullet points.
3. **Mono / Tags / Code / Specs — `JetBrains Mono`** (`400, 500, 700, 800`) — section tags (`01 // TOPIC`), badges, code blocks, metrics labels, and terminal proof strips.

---

## 5. Usage in Web Projects

```css
/* Tailwind CSS v4 */
@import "tailwindcss";
@import "dimka-design-system/tailwind.css";
```

Toggle between modes at runtime:

```ts
// Enable Acid mode:
document.documentElement.dataset.theme = "acid";

// Return to Normal (default) mode:
delete document.documentElement.dataset.theme;
```
