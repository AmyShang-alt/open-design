---
name: caustic-pool-design-system
description: Design system for GRAZA | High Quality Olive Oil — dark WebGL caustic experience with minimal typographic overlay. Extracted from the Caustic Pool prototype.
user-invocable: true
version: 1.0.0
---

# Caustic Pool Design System — Skill

## What is inside

This skill packages a complete Open Design design system extracted from the **Caustic Pool** WebGL prototype for GRAZA | High Quality Olive Oil. It includes:

- **Design tokens**: `colors_and_type.css` with 7 brand colors, 4 shader-derived colors, 2 font stacks, and a full type scale
- **Design documentation**: `DESIGN.md` covering visual theme, color, typography, spacing, layout, components, motion, voice, and anti-patterns
- **Preview cards**: 10 focused preview HTML files in `preview/` for colors, typography, spacing, components, brand assets, and applied UI
- **UI kit**: `ui_kits/app/` with an index page and 4 component reference files (canvas, overlay, badge, top-bar)
- **Source artifacts**: Preserved `graza-caustic-pool.html` prototype and 3 reference screenshots
- **Provenance**: `context/provenance/source-provenance.md` documenting the extraction method and evidence chain

## Source context

- **Source project**: Caustic Pool (id: `0aff7ba7-b93c-41ba-9eca-b1d7d8e30790`)
- **Source kind**: prototype (high-fidelity WebGL experience)
- **Brand**: GRAZA | High Quality Olive Oil
- **Primary evidence**: `graza-caustic-pool.html` — a self-contained WebGL2 caustic shader with typographic overlay
- **Extraction method**: Static analysis of CSS, HTML, and GLSL source code

## When to use

Use this design system when the brief involves:
- GRAZA | High Quality Olive Oil brand work
- Dark, immersive WebGL or canvas-based experiences
- Premium food/beverage brand visual language
- Minimal typographic overlay patterns over generative backgrounds
- The user explicitly references "Caustic Pool" or "焦石油池"

## How to use

### 1. Bind tokens

Link the token file in your artifact's `<head>`:

```html
<link rel="stylesheet" href="colors_and_type.css">
```

Or copy the `:root` token block from `colors_and_type.css` into your stylesheet.

### 2. Apply layout posture

Full-viewport canvas with fixed overlay. Content distributed vertically (top bar + bottom headline/CTA). No scroll on hero screens. Padding: `5vw`.

### 3. Reference components

See `ui_kits/app/components/` for reference implementations:
- `canvas.html` — WebGL caustic canvas setup
- `overlay.html` — Fixed overlay structure
- `badge.html` — CTA badge with backdrop blur
- `top-bar.html` — Brand label with accent dot

### 4. Follow the rules

- Background: always `#000000` (black)
- Accent: `#9eef80` (neon green) — use sparingly, at most twice per screen
- Typography: `GT Alpina Typewriter` with system sans-serif fallback
- Border radius: `8px` on all interactive elements
- Borders: `1px solid #242424`

## Design-system highlights

### Color
7 brand tokens in a dark palette: `--bg` (#000000), `--surface` (#0a0a0a), `--fg` (#ffffff), `--muted` (#737373), `--border` (#242424), `--accent` (#9eef80), `--accent-secondary` (#b2f9e9). Four shader-derived ambient colors extracted from the GLSL fragment shader.

### Typography
GT Alpina Typewriter across display and body. Five-level type scale: Display XL (clamp 44px-170px, weight 700), Display Thin (weight 300), Body (clamp 14px-19px), Label (clamp 11px-14px, uppercase), Badge (11px, uppercase).

### Components
Five components extracted from the source: accent dot (8px glowing circle), badge/CTA (bordered label with backdrop blur), top bar (flex row with brand + tech labels), overlay (fixed full-viewport flex container), and canvas (WebGL2 full-viewport with caustic shader).

### Voice
Confident, minimal, premium. Default language: Simplified Chinese (zh-CN). Brand name "GRAZA" always uppercase. Three brand pillars: Extra Virgin Olive Oil makes everything better; Made by people who take olives seriously; New E.V.O.O. Potato Chips.

## Anti-patterns

- No CSS gradients (flat palette; depth from WebGL)
- No warm backgrounds (always #000000)
- No Inter/Roboto/Arial as display (GT Alpina Typewriter only)
- No rounded-card-with-left-border pattern
- No emoji as icons
- No multiple accent colors per screen