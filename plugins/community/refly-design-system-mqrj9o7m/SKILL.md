# Refly Design System

## Product Context

Refly.ai is the world's first "Vibe Workflow" platform — empowering non-technical creators to automate tasks, generate production-ready content, and monetize their creations through natural language and a visual canvas. Users build AI-powered workflows (research, content creation, publishing, data collection), browse community templates, and earn credits when others use their published workflows.

### Primary UI Surfaces

| Surface | Purpose |
|---------|---------|
| **Landing / Marketing** | Product homepage, feature explainers, pricing, blog |
| **Workflow Canvas** | Drag-and-drop visual workflow builder with Copilot side panel |
| **Template Marketplace** | Community template browsing, filtering, one-click install |
| **Creator Dashboard** | Credits, earnings, published workflows, analytics |
| **Settings / Account** | Profile, billing, API keys, integrations |

### Core Capabilities

- AI Copilot-powered workflow builder (natural language → structured workflows)
- 3,000+ app integrations for data acquisition, messaging, publishing
- Community template marketplace with creator rewards (20% credit sharing)
- File library for documents, images, resources
- Multi-step automation: research → content → publish → schedule

---

## Visual Foundations

### Design Philosophy

Refly blends a **modern, approachable SaaS posture** with **AI-native warmth**. Interfaces are clean and systematic (informed by Linear/Vercel product patterns) with deliberate moments of personality — gradient hero sections, friendly illustration accents, and a warm coral accent that signals the "human + AI" partnership.

The system ships one primary theme (light) with a companion dark theme optimized for the workflow canvas.

---

## Color

### Brand Palette

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--bg` | `oklch(99% 0.002 240)` | `oklch(14% 0.02 250)` | Page background |
| `--surface` | `oklch(100% 0 0)` | `oklch(18% 0.018 250)` | Card, sheet, dropdown backgrounds |
| `--surface-raised` | `oklch(99% 0.003 240)` | `oklch(22% 0.02 250)` | Elevated surfaces (modals, hover) |
| `--fg` | `oklch(18% 0.012 250)` | `oklch(92% 0.006 250)` | Primary text |
| `--muted` | `oklch(54% 0.012 250)` | `oklch(60% 0.01 250)` | Secondary text, placeholders |
| `--faint` | `oklch(70% 0.01 250)` | `oklch(45% 0.01 250)` | Disabled text, captions |
| `--border` | `oklch(92% 0.005 250)` | `oklch(28% 0.02 250)` | Default borders, dividers |
| `--border-strong` | `oklch(85% 0.008 250)` | `oklch(35% 0.02 250)` | Focused, hovered borders |
| `--accent` | `oklch(58% 0.16 220)` | `oklch(65% 0.16 220)` | Primary CTA, links, active states |
| `--accent-hover` | `oklch(52% 0.16 220)` | `oklch(72% 0.16 220)` | Hover state for accent |
| `--accent-soft` | `oklch(58% 0.16 220 / 10%)` | `oklch(65% 0.16 220 / 15%)` | Subtle accent backgrounds |
| `--success` | `oklch(55% 0.14 145)` | `oklch(60% 0.14 145)` | Success states |
| `--warning` | `oklch(70% 0.14 85)` | `oklch(72% 0.14 85)` | Warning states |
| `--danger` | `oklch(52% 0.16 28)` | `oklch(58% 0.16 28)` | Error/danger states |

### Semantic Mapping

- **Primary action**: `--accent` (blue-tinged teal)
- **Secondary action**: `--border` or outlined patterns
- **Info**: `--accent` with `--accent-soft` background
- **Success**: green-tinted tokens
- **Warning**: amber-tinted tokens
- **Error**: red-tinted tokens

### Application Rules

1. One accent color per screen — `--accent` is the only high-signal interaction color. Use at most twice per viewport.
2. Backgrounds default to `--bg`. Content surfaces use `--surface` with `--border` separation.
3. Dark theme inverts the hierarchy: dark background, light text, same accent.
4. Do not use `--accent` for large background washes. Reserve it for buttons, links, focus rings, and active indicators.

---

## Typography

### Font Stacks

| Role | Stack |
|------|-------|
| **Display** | `Inter`, `system-ui`, `-apple-system`, `Segoe UI`, `Helvetica Neue`, `Arial`, `sans-serif` |
| **Body** | `Inter`, `system-ui`, `-apple-system`, `Segoe UI`, `Helvetica Neue`, `Arial`, `sans-serif` |
| **Mono** | `JetBrains Mono`, `IBM Plex Mono`, `ui-monospace`, `Menlo`, `Consolas`, `monospace` |

The system uses Inter as both display and body family — a deliberate choice matching the "tech / utility" posture where tooling clarity trumps editorial variety. Monospace is reserved for code blocks, workflow node IDs, numeric metrics, and token values.

### Type Scale

| Token | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| `--text-xs` | 0.75rem (12px) | 500 | 1.4 | 0 | Captions, badges, metadata |
| `--text-sm` | 0.875rem (14px) | 400 | 1.5 | 0 | Body small, secondary text |
| `--text-base` | 1rem (16px) | 400 | 1.5 | 0 | Body, paragraph text |
| `--text-lg` | 1.125rem (18px) | 500 | 1.45 | -0.01em | Lead body, card titles |
| `--text-xl` | 1.25rem (20px) | 600 | 1.3 | -0.01em | Section headings |
| `--text-2xl` | 1.5rem (24px) | 600 | 1.25 | -0.02em | Sub-page headings |
| `--text-3xl` | 1.875rem (30px) | 700 | 1.15 | -0.02em | Page headings |
| `--text-4xl` | 2.25rem (36px) | 700 | 1.1 | -0.03em | Hero headings |
| `--text-5xl` | 3rem (48px) | 700 | 1.05 | -0.03em | Large hero |
| `--text-6xl` | 3.75rem (60px) | 800 | 1 | -0.03em | Marketing hero |

### Type Application Rules

1. Display sizes (2xl+) use tighter letter-spacing and heavier weight.
2. Body text never falls below `--text-sm` (14px) in UI; marketing can use larger.
3. Button labels use `--text-sm` or `--text-base` with 600 weight.
4. Numeric data uses `font-variant-numeric: tabular-nums` and monospace where precision matters.
5. Avoid all-caps except for badges, tags, and meta labels using `--text-xs`.

---

## Spacing

### Baseline Grid

8px base unit. All spacing values are multiples of 4px (half-grid for fine-tuning).

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 4px | Micro spacing, icon gaps |
| `--space-2` | 8px | Dense inline spacing |
| `--space-3` | 12px | Tight element spacing |
| `--space-4` | 16px | Standard gap (cards, form fields) |
| `--space-5` | 20px | Section breathing room |
| `--space-6` | 24px | Card padding, section spacing |
| `--space-8` | 32px | Page sections, modal padding |
| `--space-10` | 40px | Major section separation |
| `--space-12` | 48px | Page-level gaps |
| `--space-16` | 64px | Hero section padding |
| `--space-20` | 80px | Very large separations |

### Layout Widths

| Token | Value | Usage |
|-------|-------|-------|
| `--width-sm` | 640px | Narrow content (readable) |
| `--width-md` | 768px | Standard content |
| `--width-lg` | 1024px | Wide content |
| `--width-xl` | 1280px | Marketing sections |
| `--width-2xl` | 1440px | Full-width content max |

---

## Border & Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 6px | Small badges, tags, pills |
| `--radius-md` | 8px | Default border radius (buttons, inputs, cards) |
| `--radius-lg` | 12px | Cards, modals, sheets |
| `--radius-xl` | 16px | Large containers, hero sections |
| `--radius-full` | 9999px | Pills, avatars, circular elements |

Border weight is uniformly 1px (`--border-weight: 1px`) with 2px for focused/active states.

### Shadows

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,.04)` | Subtle elevation (cards) |
| `--shadow-md` | `0 2px 8px rgba(0,0,0,.06)` | Dropdowns, popovers |
| `--shadow-lg` | `0 4px 16px rgba(0,0,0,.08)` | Modals, sheets |
| `--shadow-xl` | `0 8px 32px rgba(0,0,0,.10)` | Large overlays |

No shadows in dark theme by default; use increased surface contrast instead.

---

## Layout

### Grid System

- **Page layout**: 12-column CSS Grid with 24px gutter
- **Card grids**: auto-fill with `minmax(320px, 1fr)` for responsive wrapping
- **Sidebar layouts**: fixed 280px sidebar + fluid content (using `grid-template-columns: 280px 1fr`)
- **Canvas area**: full-viewport with fixed toolbars top and bottom

### Key Layout Patterns

1. **Landing pages**: Full-bleed hero → content sections with max-width container
2. **Workflow builder**: Full-height canvas with left sidebar (node palette) + right inspector panel
3. **Marketplace**: Search bar + filter sidebar + grid of template cards
4. **Dashboard**: Sidebar nav + metric cards row + data tables
5. **Settings**: Two-column: nav sidebar + content panel

---

## Components

### Buttons

| Variant | Background | Text | Border | Hover |
|---------|-----------|------|--------|-------|
| Primary | `--accent` | White | None | `--accent-hover` |
| Secondary | `--surface` | `--fg` | `--border` | `--border-strong` |
| Ghost | Transparent | `--fg` | None | `--accent-soft` |
| Danger | `--danger` | White | None | Darker danger |

Sizes: sm (32px), md (40px), lg (48px). Border-radius: `--radius-md`. Font: `--text-sm` sm, `--text-base` md/lg, weight 600.

### Inputs

- Height: 40px (default), 48px (large)
- Border: `--border` default, `--accent` on focus
- Border-radius: `--radius-md`
- Background: `--surface`
- Label: `--text-sm`, `--muted` color, 8px gap below
- Placeholder: `--faint` color
- Focus ring: 2px `--accent` with 4px offset (or `--accent-soft` fill)

### Cards

- Background: `--surface`
- Border: 1px `--border`
- Border-radius: `--radius-lg`
- Padding: `--space-5` (20px)
- Shadow: `--shadow-sm` (optional, light theme only)
- Hover: border color becomes `--border-strong`, no elevation change

### Navigation / Sidebar

- Width: 280px
- Items: 40px height, `--radius-md`, `--space-3` horizontal padding
- Active state: `--accent-soft` background, `--accent` text
- Hover state: `--border` background tint
- Section labels: `--text-xs`, `--faint`, uppercase

### Badges & Pills

- Height: 20px (sm), 24px (md)
- Border-radius: `--radius-full`
- Background: `--accent-soft` for status, contextual for semantic
- Font: `--text-xs`, weight 500

### Modals / Sheets

- Overlay: rgba(0,0,0,.5)
- Content: `--surface`, `--radius-xl`, `--shadow-xl`
- Width: 480px (sm), 640px (md), 800px (lg)
- Padding: `--space-8`
- Close button: ghost icon in top-right

---

## Motion

### Duration Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--dur-fast` | 120ms | Micro-interactions (hover, focus) |
| `--dur-base` | 200ms | Standard transitions |
| `--dur-slow` | 300ms | Panel reveals, modals |

### Easing Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--ease-out` | `cubic-bezier(0, 0, 0.2, 1)` | Entrances, reveals |
| `--ease-in` | `cubic-bezier(0.4, 0, 1, 1)` | Exits |
| `--ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Playful bounces (decorative only) |

### Animation Principles

1. Motion follows intent: enter = ease-out, exit = ease-in, focus = instant
2. No motion on `prefers-reduced-motion: reduce`
3. Hover states transition `--dur-fast` on color and border
4. Modal/sheet overlays fade in over `--dur-base`
5. Spring easing is reserved for decorative/celebratory moments (never on navigation or form elements)

---

## Voice & Tone

### Brand Voice Pillars

| Pillar | Description |
|--------|-------------|
| **Empowering** | "Turn your ideas into automated workflows" — we enable, not gatekeep |
| **Approachable** | "No coding required" — natural language is the interface |
| **Earnest** | Human wisdom should flow — we believe in rewarding creators |
| **Magical but grounded** | AI-powered, but real results with clear value |

### Vocabulary

| Use | Avoid |
|-----|-------|
| workflow, automation, template, copilot | jargon, buzzwords, "synergy" |
| earn, share, publish, scale | vague claims, "10× faster" without evidence |
| build, create, automate, connect | generic "AI solution," "revolutionary" |
| credits, rewards, marketplace | hidden fees, complicated pricing language |

### Tone by Surface

| Surface | Tone |
|---------|------|
| Marketing / Landing | Aspirational, benefit-forward, conversational |
| Workflow Builder | Direct, instructional, calm |
| Marketplace | Curated, helpful, community-oriented |
| Dashboard | Neutral, data-driven, clear |
| Error / Empty States | Empathetic, helpful, action-oriented |

---

## Anti-Patterns

- ❌ Aggressive purple/violet gradient backgrounds
- ❌ Generic emoji as feature icons (use system icons or simple geometric shapes)
- ❌ Rounded card with a left coloured border accent
- ❌ Hand-drawn SVG humans / faces
- ❌ Invented metrics without a source
- ❌ Filler copy — "Feature One / Feature Two"
- ❌ An icon next to every heading
- ❌ A gradient on every background
- ❌ Warm beige/cream page backgrounds unless context requires
- ❌ Using `--accent` as a large background wash
- ❌ Monochrome outputs with no product color

---

## Accessibility

- Minimum contrast ratio 4.5:1 for normal text, 3:1 for large text
- Focus indicators: 2px `--accent` outline with 2px offset
- Target size minimum 44×44px for interactive elements
- `prefers-reduced-motion: reduce` disables all motion
- `prefers-color-scheme: dark` triggers dark theme tokens
- All form inputs have visible labels (not just placeholders)

## Provenance

Formalized by Open Design from candidate 540aadcc-04a7-4533-ace5-46fa1c5b009e.
