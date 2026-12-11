# Additional Surfaces

Use these when a screen needs more than the shell, KPI grid, charts, tables, and overlays in [components.md](./components.md). They reuse the same tokens, radii, blur, and type. They are not a second visual style.

Read the section that matches the surface being built. Do not load a new accent, shadow, or display size to make one of these feel special.

## Layering

Keep this stack. New overlays slot into it; they do not float at an invented z-index.

| Layer | z-index |
| --- | --- |
| Ambient orbs | 0 |
| Sticky filter dock | 20 |
| Titlebar | 40 |
| Drawer | 60 |
| Modal | 70 |
| Command palette | 80 |
| Toast | 90 |

Geometry and motion live on the root as `--radius-mark` through `--radius-overlay`, `--blur-panel`, `--blur-orb`, `--dur-fast`, `--dur-overlay`, `--ease-overlay`, and `--focus-ring`. Do not pick nearby values.

## Command Palette

A Raycast-style launcher inside this system. It is a compact solid panel, not a full-screen spotlight and not a marketing search hero.

- Trigger from the titlebar or `Ctrl/Cmd+K`. Do not add a second search entry in the sidebar.
- Backdrop: `rgba(8, 10, 15, 0.42)` plus `backdrop-filter: blur(8px)`, same family as the modal, slightly lighter.
- Panel: `width: min(560px, calc(100vw - 32px)); margin: 16vh auto 0; border-radius: var(--radius-canvas); background: var(--bg-panel-solid); border: 1px solid var(--border-strong); box-shadow: var(--inner-glow), var(--shadow-lg); overflow: hidden;`
- Search row is 44px tall. The field is borderless, 14px, with a 1.9-stroke icon and a `--fg-muted` placeholder. Do not use the 28px KPI size here.
- Group labels reuse the sidebar label: 11px, weight 600, uppercase, `letter-spacing: 0.05em`.
- Item: height 36px, `padding: 0 12px`, `border-radius: 8px`, `gap: 10px`, title 13px. Active item uses `--accent-weak`, `--accent-fg`, and `border: 1px solid color-mix(in srgb, var(--accent) 26%, transparent)`.
- Shortcut hint: 11px mono, `padding: 1px 5px`, `border-radius: var(--radius-mark)`, `--bg-subtle`, `border: 1px solid var(--border)`.
- Show at most 7 rows, then use the system scrollbar. An empty palette is one muted sentence, with no illustration.
- `Enter` runs the active item. `Esc` closes. Do not put nested pages, forms, or charts inside the palette.

## Settings Rows

Settings stay inside the inset canvas. One glass panel per section. Do not wrap every row in its own card.

- The panel title is 13px / 600. The page still uses the normal 20px title; do not add a third level.
- Rows are at least 44px, split by `border-top: 1px solid var(--border)` after the first row. Label is 13px `--fg`. The hint under it is 12px `--fg-muted`. The control sits at the inline end.
- Switch: `36×20`, `border-radius: 999px`. Off track is `--bg-subtle` with a `--bg-panel-solid` thumb and `--border`. On track is `linear-gradient(135deg, var(--accent), var(--accent-2))` with a white thumb. Thumb is 16px with a 2px inset. Transition uses `--dur-fast`. Do not use the operating system's blue.
- A short pair of fields may use the existing `.panel-grid`. Do not turn a settings page into a multi-column form.
- Destructive actions use the existing `.btn.danger` and `--danger` label. Do not fill the panel red.

## Menus and Inline Tooltips

- Popover and context menu: `min-width: 196px; padding: 6px; border-radius: 12px; background: var(--bg-panel-solid); border: 1px solid var(--border-strong); box-shadow: var(--inner-glow), var(--shadow-lg);`
- Item: `padding: 7px 10px; border-radius: 8px; font-size: 13px`. Hover uses `--accent-weak` and `--accent-fg`. A destructive item uses `--danger`, and its hover fill is `--error-bg`.
- Separator: `height: 1px; background: var(--border); margin: 4px 6px;`
- Non-chart tooltip: `padding: 6px 8px; border-radius: 8px; font-size: 12px; max-width: 240px; background: var(--bg-panel-solid); border: 1px solid var(--border); box-shadow: var(--shadow);`. One or two short lines only. Chart tooltips stay on the ECharts glass spec in `components.md`.

## Status, Banners, and Empty States

There is no separate info color. Neutral emphasis uses the current accent. Positive, warning, and danger use `--ok`, `--warn`, and `--danger`.

- Inline banner, in document flow: `padding: 12px 14px; border-radius: 12px;` with a status-tinted border `color-mix(in srgb, <status> 28%, var(--border))` and the matching `--ok-bg`, `--warn-bg`, `--error-bg`, or `--accent-weak`. Icon 16px at stroke 2. Title 13px / 600. Body 12.5px `--fg-secondary`.
- Status chip: same box as `.delta-badge`. Map success/warning/danger/neutral to `--ok`, `--warn`, `--danger`, and `--bg-subtle` / `--fg-muted`.
- Empty state, centered in the panel: a 36×36 badge (`border-radius: var(--radius-nav)`, `--accent-weak`, icon in `--accent-fg`, stroke 1.9), a 14px / 650 title, one 12.5px muted sentence, and an optional existing button. No custom illustration and no extra glow orb.

## Mono Well

For logs, API keys, JSON, and other literal values. This is a recessed well inside a panel, not a code-editor theme.

- `background: var(--bg-subtle); border: 1px solid var(--border); border-radius: var(--radius-nav); padding: 12px 14px; font-family: var(--font-mono); font-size: 12px; line-height: 1.6; color: var(--fg-secondary);`
- Header, when needed: the 11px uppercase label plus a 28×28 icon button (`border-radius: 8px`) or the existing `.btn`.
- A live tail reuses the `.fresh` dot. Tint tokens only with `--accent-fg`, `--ok`, `--warn`, or `--danger`.

## Guardrails

- `@media (prefers-reduced-motion: reduce)`: remove hover lifts, the live-dot pulse, skeleton shimmer, and `slideInRight`. Overlays may fade opacity. Do not replace them with another animation.
- `:focus-visible` uses `border-color: var(--accent)` and `box-shadow: var(--focus-ring)`. Hover is not the only active cue.
- One accent moment per view. The two ambient orbs and a single `.hero-main` card are enough. Other cards stay flat glass.
- Compact density may reduce panel padding from `18px 20px` to `14px 16px` and row height from 44px to 36px. Do not take body text below 12px. The 11px label size is only for meta labels that already use it.
- This is a tool surface. Do not add landing-page heroes, type larger than the 28px KPI, filled icons, blur above `--blur-orb`, a fourth accent, or cards nested more than one well deep.
