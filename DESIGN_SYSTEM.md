# Acid Neo-Brutalism — Presentation Design System

Portable style guide extracted directly from `dimka-web` so you can keep your tech talks, architecture reviews, and portfolio presentations visually consistent with your website.

Files in this folder:
- `tokens.json` — machine-readable design tokens (HEX, RGB, slide `pt`/`px` scale, borders, shadows, slide archetypes)
- `preview.html` — interactive browser cheat sheet with click-to-copy HEX swatches and 16:9 slide mockups
- `DESIGN_SYSTEM.md` — this presentation playbook + copy-paste AI slide prompt

---

## 1. Core Visual Rules (The 5 Non-Negotiables)

1. **Zero border-radius (`0px`)** — every card, badge, button, image frame, and callout box has razor-sharp corners.
2. **Thick solid black borders** — `3px–4px` on web / Figma (`2.25pt–3pt` in PowerPoint, Keynote, Google Slides) in `#0A0A0A`.
3. **Hard offset shadows (zero blur)** — solid rectangles shifted `+6px/+6px` to `+10px/+10px` down-right. Never use soft blurred drop shadows.
4. **White or black containers for text** — neon colors (`#E8FF00`, `#00F0FF`, `#39FF14`, `#FF00AA`) energize slide backgrounds, headers, and badges; long bullet lists sit inside crisp `#FFFFFF` or `#141414` bordered cards so slides stay readable from the back row.
5. **No soft gradients** — flat high-saturation blocks only (the sole exception is the thin `6px` top accent stripe `#FF00AA -> #E8FF00 -> #00F0FF`).

---

## 2. Color Palette & Safe Contrast Matrix

| Token | HEX | RGB | Best Use in Presentations | Text Color On Top |
| --- | --- | --- | --- | --- |
| **Acid Yellow** | `#E8FF00` | `232, 255, 0` | Cover slides, active highlights, primary badges | `#0A0A0A` |
| **Acid Lime** | `#39FF14` | `57, 255, 20` | Terminal text on dark slides, positive deltas (`-60%`, `+2x`), stack slides | `#0A0A0A` |
| **Acid Pink** | `#FF00AA` | `255, 0, 170` | Section dividers, primary CTAs, tilted accent stamps, dark-slide shadows | `#FFFFFF` |
| **Acid Cyan** | `#00F0FF` | `0, 240, 255` | KPI/metrics slides, secondary accents, architecture highlights | `#0A0A0A` |
| **Acid Orange** | `#FF4D00` | `255, 77, 0` | Focus callout stickers, warnings, "Current Focus" banners | `#FFFFFF` |
| **Acid Violet** | `#9D00FF` | `157, 0, 255` | Secondary timeline/category headers | `#FFFFFF` |
| **Acid Blue** | `#0047FF` | `0, 71, 255` | Technical tags & contrast accents | `#FFFFFF` |
| **Acid Black** | `#0A0A0A` | `10, 10, 10` | All borders, hard shadows, main ink, dark architecture slides | `#FFFFFF`, `#E8FF00`, `#39FF14`, `#00F0FF` |
| **Pure White** | `#FFFFFF` | `255, 255, 255` | Readable content cards on neon backgrounds | `#0A0A0A` |
| **Soft Yellow** | `#F5FF7A` | `245, 255, 122` | Alternating spec/table rows | `#0A0A0A` |
| **Dark Panel** | `#141414` | `20, 20, 20` | Inner terminal / code boxes on `#0A0A0A` slides | `#FFFFFF`, `#39FF14` |

**Quick contrast rule for projectors**:
- Never put white text on `#E8FF00`, `#39FF14`, or `#00F0FF`.
- Never put black body text on `#FF00AA`, `#9D00FF`, or `#0047FF`.
- On dark `#0A0A0A` slides, use `#FFFFFF` for body, `#E8FF00` for headings, `#39FF14` for terminal/proof lines, and `#00F0FF` for labels.

---

## 3. Typography (Latin + Cyrillic)

All three fonts are free on Google Fonts with full Russian/Cyrillic support:

1. **Display / Headings — `Unbounded`** (`600, 700, 800, 900`)
   - Download: https://fonts.google.com/specimen/Unbounded
   - Always **UPPERCASE**, tight letter spacing (`-0.02em`), tight line-height (`0.98–1.08`).
2. **Body / Bullets — `IBM Plex Sans`** (`400, 500, 600, 700`)
   - Download: https://fonts.google.com/specimen/IBM+Plex+Sans
   - Clean, technical sans-serif for paragraphs and bullet points inside cards.
3. **Mono / Tags / Code / Specs — `JetBrains Mono`** (`400, 500, 700, 800`)
   - Download: https://fonts.google.com/specimen/JetBrains+Mono
   - Used for slide tags (`02 // ARCHITECTURE`), badges, code blocks, metrics labels, and terminal footer strips (`> key takeaway`).

### Recommended 16:9 Slide Type Scale (PowerPoint / Google Slides / Figma)

| Role | Font | Weight | Slide (`pt`) | Figma / 1920×1080 (`px`) | Style |
| --- | --- | --- | --- | --- | --- |
| Cover Title | Unbounded | 900 Black | `56 pt` | `75 px` | UPPERCASE, leading `0.98` |
| Slide Title | Unbounded | 900 Black | `34 pt` | `45 px` | UPPERCASE, leading `1.08` |
| Big KPI Number | Unbounded | 900 Black | `48 pt` | `64 px` | Tabular numerals |
| Card Heading | Unbounded | 800 ExtraBold | `20 pt` | `27 px` | UPPERCASE |
| Lead Subtitle | IBM Plex Sans | 700 Bold | `20 pt` | `27 px` | Inside white box |
| Body / Bullets | IBM Plex Sans | 600 SemiBold | `16 pt` | `21 px` | Max 3–5 bullets/card |
| Code / Terminal | JetBrains Mono | 700 Bold | `14 pt` | `19 px` | `#39FF14` on `#0A0A0A` |
| Section Tag | JetBrains Mono | 800 ExtraBold | `12 pt` | `16 px` | `01 // SECTION` |
| Badge / Chip | JetBrains Mono | 800 ExtraBold | `11 pt` | `15 px` | UPPERCASE, bordered |

---

## 4. Signature Visual Motifs for Slides

- **Tilted Pink Stamp**: Second line of a cover title or a callout sticker rotated `-1°` to `-2°`, filled `#FF00AA` with white `Unbounded` text, `4px` black border, and `8px 8px 0 #0A0A0A` hard shadow.
- **Terminal Window Card**: Dark `#0A0A0A` header strip with 3 square (`0px` radius!) indicator squares (`#FF00AA`, `#E8FF00`, `#39FF14`), filename in `#39FF14` `JetBrains Mono` (`SYSTEM_SPEC.JSON`), and zebra-striped white / `#F5FF7A` rows below.
- **Proof Footer Strip**: At the bottom of every content card, add a solid `#0A0A0A` bar with `> concrete metric or takeaway` in `#39FF14` `JetBrains Mono`.
- **Hazard Divider**: `-45°` diagonal stripes (`#0A0A0A` + `#E8FF00`) as a `12px–16px` top/bottom slide divider for section breaks.
- **Background Rhythm**: Alternate slide canvases so a deck feels dynamic instead of fatiguing:
  - Cover (`#E8FF00` + subtle grid) → Metrics (`#00F0FF` + dots) → Architecture (`#0A0A0A` + dark grid) → Deep Dive (`#FFFFFF` + grid or `#39FF14` + grid) → Divider (`#FF00AA` + dots) → Closing (`#0A0A0A` + hazard bar).

---

## 5. Ready-to-Paste AI Prompt for Generating Matching Presentations

Copy this block into any AI tool (Cursor, Claude, ChatGPT, Slidev, Marp, HTML deck generator, or Python `python-pptx` script):

```text
Design this 16:9 presentation using my "Acid Neo-Brutalism" design system:
- Aesthetic: bold neo-brutalist engineering deck. Strictly 0px border-radius everywhere, thick 3-4px solid #0A0A0A borders, zero-blur hard offset shadows (+6px to +10px down-right in #0A0A0A on light slides, or #39FF14 / #FF00AA / #00F0FF / #E8FF00 on dark slides). No blurred drop shadows, no soft gradients.
- Colors: Acid Yellow #E8FF00, Acid Lime #39FF14, Acid Pink #FF00AA, Acid Cyan #00F0FF, Acid Orange #FF4D00, Acid Violet #9D00FF, Acid Black #0A0A0A, Pure White #FFFFFF, Soft Yellow #F5FF7A, Dark Panel #141414.
- Contrast: black text on Yellow/Lime/Cyan/White; white text on Pink/Orange/Violet/Black; #E8FF00/#39FF14/#00F0FF accents on #0A0A0A dark slides. Keep dense bullets inside #FFFFFF or #141414 bordered cards.
- Fonts (Latin + Cyrillic): Unbounded (800-900, UPPERCASE) for titles and big KPI numbers; IBM Plex Sans (500-700) for readable body text; JetBrains Mono (700-800) for section tags ("01 // TOPIC"), badges, code, and terminal proof bars ("> key metric").
- Motifs: subtle 32px grid or 16px dot slide backgrounds, black-header terminal spec cards with 3 square dots (#FF00AA, #E8FF00, #39FF14), -1deg tilted pink highlight stamps, and diagonal black/yellow hazard stripes on section breaks.
- Alternate slide backgrounds (#E8FF00, #00F0FF, #0A0A0A, #FFFFFF, #39FF14, #FF00AA) for visual rhythm.
```
