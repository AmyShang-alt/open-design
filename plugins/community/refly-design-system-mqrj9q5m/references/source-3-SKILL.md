---
name: Refly Design System
description: Complete design system for Refly.ai — tokens, preview cards, component library, and applied React UI kit for the Vibe Workflow platform.
user-invocable: true
---

# Refly Design System

A Claude Design-quality package containing the full Refly.ai design system: visual foundations, reusable CSS tokens, focused preview cards, brand assets, and an applied React-based UI kit.

## What is inside

- **DESIGN.md** — canonical rules: product context, color, typography, spacing, layout, components, motion, voice, anti-patterns
- **colors_and_type.css** — reusable CSS custom properties for light/dark themes, type scale, spacing, shadows, motion tokens. Auto-switches on `prefers-color-scheme: dark`
- **preview/** — 10 focused HTML cards: colors-primary, colors-theme-light, colors-theme-dark, typography-specimens, spacing-tokens, spacing-radius, spacing-shadows, components-buttons, components-inputs, brand-assets
- **build/** — runtime brand assets: logo.svg, logo-icon.svg, wordmark.svg, icon.png
- **source_examples/** — original source-backed component patterns
- **ui_kits/app/** — applied React interface kit with composable JSX components (Sidebar, AssistantsList, ChatArea, MessageBubble, InputBar, App) and a runnable index.html entry

## Source context

This design system was extracted from the Refly.ai public website (https://refly.ai) and synthesized into the package. The brand is a digital-first AI workflow platform targeting non-technical creators. Product identity is modern, approachable, and tooling-focused.

## When to use this skill

- Generating new prototypes or production UIs for Refly.ai
- Building exportable design-system previews for review
- Creating additional preview cards for new feature surfaces
- Training AI agents to apply Refly's design rules

## How to use

1. Start by reading `README.md` for the package manifest
2. Read `DESIGN.md` for canonical design rules
3. Import `colors_and_type.css` as your token source
4. Review `preview/*.html` cards for visual reference
5. Open `ui_kits/app/index.html` to see the composed workspace UI
6. Check `source_examples/` for implementation patterns
7. Use `build/` and `assets/` for brand logos and icons
8. Reference `fonts/` for any preserved font files

## Design system highlights

- Modern SaaS palette with cool-cyan accent and neutral foundation
- Dual light/dark themes with system preference detection
- Inter font family across display and body (tech/utility posture)
- 8px baseline grid, 4px sub-grid
- Component family: buttons, inputs, cards, navigation, badges, modals
- Motion: 3 durations, 3 easings, reduced-motion support
- Accessibility: focus rings, contrast ratios, semantic labels