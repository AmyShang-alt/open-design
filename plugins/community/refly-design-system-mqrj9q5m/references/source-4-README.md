# ui_kits/app — Refly Workspace UI Kit

## Overview

This kit demonstrates the Refly.ai workspace interface as a composable React component library. It models the primary workflow builder surface: a sidebar for navigation, an assistant rail, a main chat/canvas area, message bubbles, and an input bar.

## Structure

```
app/
├── README.md                          # This file
├── index.html                         # Runnable browser entry — loads all components
└── components/
    ├── App.jsx                        # App shell — composes Sidebar + AssistantsList + ChatArea + InputBar
    ├── Sidebar.jsx                    # Navigation sidebar with sections and items
    ├── AssistantsList.jsx             # AI assistant / workflow list rail
    ├── ChatArea.jsx                   # Main canvas / workspace area
    ├── MessageBubble.jsx              # Individual message or comment bubble
    └── InputBar.jsx                   # Input composer with send action
```

## Usage

### Browser

Open `index.html` in a browser. It loads:
1. React 18 + ReactDOM + Babel standalone (UMD)
2. `../../colors_and_type.css` for design system tokens
3. Each JSX component via `<script type="text/babel" src="components/...">`
4. Mounts `<App />` into `#root`

Each component exposes its module as a `window.*` global (e.g. `window.Sidebar`, `window.App`).

### Agent / Design System Consumer

1. Import `../../colors_and_type.css` to bind all design tokens
2. Copy individual components from `components/` into your own project
3. Compose them using the patterns in `App.jsx`
4. Extend with new surfaces by adding components following the same role-based pattern

## Component Roles

| Component | Role | Design Notes |
|-----------|------|-------------|
| Sidebar | Navigation shell | 240px, logo + sectioned nav items, accent active state |
| AssistantsList | Context rail | 220px, status-dot per assistant, hover + select interactions |
| ChatArea | Content workspace | Flex-fill container, scrollable message area, header with metadata |
| MessageBubble | Message display | User (accent, right-aligned) vs assistant (surface, left-aligned) variants |
| InputBar | Composer | Textarea with command chips, Send button, keyboard submit |

## Design Notes

- Theme: light by default. Add `data-theme="dark"` to `<body>` for dark mode.
- All spacing, color, and typography come from `colors_and_type.css` CSS custom properties.
- Components are role-based (not pixel-perfect clones) — they model the information architecture and surface hierarchy of an AI workflow builder.
- The Sidebar uses section dividers (Workspace / Account) to group navigation.
- AssistantsList shows real-time status via colored dots (accent=running, danger=error, success=idle).
- InputBar includes quick-command chips (/summarize, /research, /publish) as affordances.
- MessageBubble handles both user and assistant roles with distinct visual alignment.

## Source Basis

Derived from refly.ai product surfaces described on the public website: a workflow automation platform with an AI copilot, visual canvas, and template marketplace. The component roles mirror the product's workspace: navigable sidebar, AI assistant selection, conversation/canvas area, and natural-language input with slash commands.