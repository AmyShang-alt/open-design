# Refly Design System

**A Claude Design-quality design system package for Refly.ai — the world's first Vibe Workflow platform.**

This package provides the complete visual foundations, reusable CSS tokens, preview components, and an applied UI kit for Refly.ai: an AI-powered workflow automation platform for non-technical creators.

---

## Product Overview

Refly.ai empowers non-technical creators to automate tasks, generate production-ready content, and monetize their creations through natural language and a visual canvas. Key surfaces include the **workflow canvas** (drag-and-drop builder with AI Copilot), **template marketplace**, **creator dashboard**, and **marketing site**.

**Source**: [https://refly.ai](https://refly.ai) — public website extraction. The design system is synthesized from the product's brand identity, visual language, and UI patterns observed on the live site.

---

## Package Contents

```
.
├── DESIGN.md                         # Canonical design rules & tokens documentation
├── README.md                         # This file — package guide & preview manifest
├── SKILL.md                          # Agent-usable Claude Design skill entry
├── colors_and_type.css               # Reusable CSS custom properties (light/dark themes)
├── brand.html                        # Brand kit browser preview page
├── assets/                           # Convenience brand asset aliases
│   └── (symbolic references to build/ files)
├── build/                            # Runtime brand assets (logos, wordmarks, icons)
│   ├── logo.svg
│   ├── logo-icon.svg
│   ├── wordmark.svg
│   └── icon.png
├── fonts/                            # Brand font files (empty; uses system/web fonts)
│   └── .gitkeep
├── preview/                          # Focused review cards for Design System tab
│   ├── colors-primary.html           # Primary brand palette swatches
│   ├── colors-theme-light.html       # Light theme color tokens
│   ├── colors-theme-dark.html        # Dark theme color tokens
│   ├── typography-specimens.html     # Type scale, specimens & font stacks
│   ├── spacing-tokens.html           # Spacing scale & grid system
│   ├── spacing-radius.html           # Border radius tokens & examples
│   ├── spacing-shadows.html          # Shadow elevation tokens & examples
│   ├── components-buttons.html       # Button variants, sizes & states
│   ├── components-inputs.html        # Input field variants & form patterns
│   └── brand-assets.html             # Logo, wordmark & icon visual references
├── source_examples/                  # Original source-backed component patterns
│   └── (component example files)
├── ui_kits/
│   └── app/                          # Applied interface kit (React/Babel JSX)
│       ├── README.md                 # Kit structure documentation
│       ├── index.html                # Runnable entry — loads composable components
│       └── components/               # Modular role-based components
│           ├── App.jsx               # App shell — composes all components
│           ├── Sidebar.jsx           # Navigation sidebar
│           ├── AssistantsList.jsx    # AI assistant / workflow rail
│           ├── ChatArea.jsx          # Main canvas workspace
│           ├── MessageBubble.jsx     # Message & comment display
│           └── InputBar.jsx          # Composer / input bar
└── context/                          # Source evidence & provenance notes (see CONTEXT.md)
```

---

## Preview Manifest

Each `preview/*.html` card reviews a specific token or component domain:

| File | Review Focus | Demonstrated Tokens / Assets |
|------|-------------|---------------------------|
| `preview/colors-primary.html` | Full brand palette with hex/OKLch values | `--accent`, `--success`, `--warning`, `--danger`, semantic mappings |
| `preview/colors-theme-light.html` | Light theme backgrounds, text, borders, surfaces | `--bg`, `--surface`, `--fg`, `--muted`, `--border`, `--shadow-*` |
| `preview/colors-theme-dark.html` | Dark theme equivalents with system-prefix toggle | Full dark `--bg`, `--surface`, `--fg`, `--border`, `--accent` |
| `preview/typography-specimens.html` | Display/body/mono font stacks, full type scale | `--font-display`, `--font-body`, `--font-mono`, `--text-*` scale |
| `preview/spacing-tokens.html` | Spacing scale from 4px to 80px | `--space-*` tokens, baseline grid demo |
| `preview/spacing-radius.html` | All border-radius tokens (sm→full) | `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-xl`, `--radius-full` |
| `preview/spacing-shadows.html` | Shadow elevation levels (sm→xl) | `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-xl` |
| `preview/components-buttons.html` | Button variants, sizes, icon buttons, states | Primary, secondary, ghost, danger variants |
| `preview/components-inputs.html` | Text inputs, textareas, selects, focus states | Input tokens, form layout, validation states |
| `preview/brand-assets.html` | Logo, wordmark, icon images from `build/` | `build/logo.svg`, `build/logo-icon.svg`, `build/wordmark.svg`, `build/icon.png` |

---

## Reuse Workflow

### 1. Import Tokens

```html
<link rel="stylesheet" href="path/to/colors_and_type.css">
```

Or import in CSS:

```css
@import url('path/to/colors_and_type.css');
```

### 2. Use in Production

- Reference CSS custom properties directly in your components
- Use `data-theme="dark"` on a container to switch themes
- The stylesheet auto-switches to dark on `prefers-color-scheme: dark`

### 3. Apply the UI Kit

Open `ui_kits/app/index.html` in a browser to see the composed Refly workspace prototype. This kit uses React + Babel with inline JSX components from `ui_kits/app/components/`.

### 4. Extend the System

- Add new components in `ui_kits/app/components/`
- Create focused `preview/*.html` cards for new token domains
- Update `DESIGN.md` when rules change

---

## Design System Highlights

- **Modern SaaS palette** — clean neutral background, cool-cyan accent, deliberate contrast hierarchy
- **Dual theme support** — light/dark via `data-theme="dark"` or `prefers-color-scheme`
- **Fluid type scale** — 10 steps from caption to hero, Inter font family
- **8px baseline grid** — spacing, radius, and layout conform to a 4px/8px rhythm
- **Component inventory** — buttons, inputs, cards, navigation, badges, modals with defined states
- **Motion vocabulary** — 3 durations and 3 easings for consistent interaction design
- **Accessibility-first** — focus rings, contrast ratios, reduced-motion respect
- **Antipattern checklist** — guardrails against generic AI-slop design patterns

---

*Generated from refly.ai website extraction. Updated: June 2026.*