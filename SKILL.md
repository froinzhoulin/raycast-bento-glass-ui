---
name: raycast-bento-glass-ui
description: >-
  Raycast / Bento Glassmorphic Design System for desktop (Tauri/Electron) and web
  analytics dashboards. Use this skill when the user wants to design, build, or
  restyle a frontend UI using this translucent frosted-glass, ambient-glow,
  inset-canvas Bento aesthetic with light/dark modes, multi-accent themes,
  tabular monospace KPIs, glassmorphic data visualizations, command palettes,
  settings rows, and inline status. Do not use it for marketing pages or a
  different visual language.
---

# Raycast / Bento Glassmorphic UI Design System

This skill codifies the frontend design language extracted from **Token Usage Tracker** — a tactile, low-noise desktop & dashboard aesthetic combining **Raycast-style inset window geometry**, **frosted-glass Bento cards**, **ambient corner glow orbs**, and **high-precision monospace data typography**.

## Core Aesthetic Pillars

1. **Layered Depth (Window-within-Window)**
   - Outer shell (`--bg`) holds two subtle, blurred radial **Ambient Glow Orbs** (`blur(18px)`, `z-index: 0`) that bleed softly behind the interface.
   - Transparent frameless titlebar (`38px`) and left navigation sidebar (`210px`) sit directly over `--bg`.
   - Main workspace sits inside an **Inset Rounded Canvas** (`--bg-canvas`, `border-radius: 16px`, `1px solid var(--border)`) with top-edge specular highlight (`--inner-glow`).
2. **Frosted Glass + Specular Hairlines**
   - Cards and panels use translucent surfaces (`--bg-panel`) with `backdrop-filter: blur(16px) saturate(140%)`.
   - Every elevated surface pairs a `1px solid var(--border)` stroke with `--inner-glow` (`inset 0 1px 0 ...`) to simulate a crisp glass bevel in both light and dark modes.
   - Prefer CSS `color-mix(in srgb, ...)` to derive tinted borders, subtle backgrounds, and hover accents dynamically from core tokens.
3. **Dual-Axis Theming (Mode × Accent Glow)**
   - **Appearance Modes** (`data-theme="light" | "dark"`, plus `system` via `prefers-color-scheme`):
     - *Light ("浅色毛玻璃")*: Cool slate-tinted canvas (`#e8edf5` shell / `#f4f7fc` canvas) with `rgba(255,255,255,0.86)` frosted panels and crisp dark slate ink (`#0f172a`).
     - *Dark ("深色微光")*: Deep obsidian navy (`#080a0f` shell / `#0d1017` canvas) with `rgba(20,25,36,0.76)` translucent panels and soft ice-white ink (`#f1f5f9`).
   - **Ambient Accent Themes** (`data-accent="indigo" | "emerald" | "violet"`):
     - `indigo` (*星云蓝紫*, default): Indigo `#4f46e5`/`#6366f1` → Sky `#0ea5e9`/`#38bdf8`.
     - `emerald` (*极光青翠*): Emerald `#10b981` → Cyan `#06b6d4`.
     - `violet` (*紫晶幻彩*): Purple `#9333ea`/`#a855f7` → Pink `#ec4899`.
   - Switching `data-accent` updates primary buttons, active nav pills, ambient orbs, hero card glows, progress gradients, and the 5-step heatmap ramp (`--hm-0`..`--hm-4`) simultaneously.
4. **Precision Data Typography**
   - UI prose: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI Variable Text', 'PingFang SC', 'Microsoft YaHei UI', system-ui, sans-serif` at `13.5px` base (`line-height: 1.55`).
   - All quantitative values (KPIs, deltas, table numbers, timestamps, code, badges, heatmap counts): `'JetBrains Mono', 'Cascadia Code', ui-monospace, monospace` + `font-variant-numeric: tabular-nums`.
   - Tight display tracking: `-0.02em` on `20px` page titles; `-0.025em` on `28px` hero KPI numbers.
5. **Crisp Iconography & Restrained Motion**
   - Use thin-to-medium stroke line icons (`lucide-react`, `strokeWidth={1.9}` for nav/buttons, `2.0–2.4` for compact badges/brand mark).
   - Fast micro-transitions (`0.12s–0.18s ease`), subtle `-0.5px` to `-1px` hover lifts on interactive cards/buttons, `cubic-bezier(0.16, 1, 0.3, 1)` for slide-out drawers, and a pulsing `live-dot` for real-time status.

## Workflow When Applying This Style

1. **Install Design Tokens First**
   - Load the complete CSS custom properties (surfaces, text, borders, shadows, semantic status, 3 accent variants, heatmap ramp, custom select chevron, and thin rounded scrollbars) from [tokens.css](./references/tokens.css).
   - Wire `document.documentElement.dataset.theme` (`light` / `dark`) and `document.documentElement.dataset.accent` (`indigo` / `emerald` / `violet`), persisting to `localStorage` and broadcasting custom events (`app-theme-change`, `app-accent-change`) so canvas/chart components re-render reactively.
2. **Build the App Shell**
   - Structure the root as `.app-viewport` → two `.ambient-orb` divs → `.titlebar` (optional for web, frameless for desktop) → `.app-shell` (`.sidebar` + `.main-area` inset rounded canvas with scrollable `.content` and `max-width: 1380px` `.page` container).
3. **Compose Pages with Bento Components**
   - Refer to [components.md](./references/components.md) for exact recipes:
     - **Sticky Glass Filter Dock** (`.filter-dock`) with segmented capsule controls (`.seg`), compact selects, and pill source chips (`.src-chip`).
     - **Asymmetric Bento Hero KPI Grid** (`1.45fr 1fr 1fr 1fr`) where the primary `.hero-main` card carries dual radial glows, delta pill badges, and an inline SVG **Sparkline** with gradient fill and terminal dot.
     - **Glass Panels & Tables** (`.panel`, `.table-wrap`, `.data-table`) with sticky solid headers, right-aligned tabular numerals, and `.fresh` live-row indicators.
     - **Charts & Heatmaps**: ECharts using `BENTO_PALETTE`, frosted `glassTooltip(isDark)`, and `vLinear` area/bar gradients; 5-step theme-synced heatmaps (`lv-0`..`lv-4`).
     - **Overlays**: Blurred-backdrop right slide-out drawer (`.drawer-panel`), rounded modal (`.modal-panel`), top-right floating toast (`.toast-float`), and shimmer skeletons (`.skeleton`).
   - For a command palette, settings rows, menus, inline banners, empty states, or monospace log wells, read [surfaces.md](./references/surfaces.md). Keep the existing radii, blur, type scale, and three accents.
4. **Verify Visual Consistency**
   - Check both `data-theme="light"` and `data-theme="dark"` across all three `data-accent` presets.
   - Verify no hardcoded light/dark colors leak into panels, tooltips, or charts.
   - Confirm all numbers in cards and tables use monospace + `tabular-nums`, and layout collapses cleanly below `1040px` / `860px`.
   - Honor `prefers-reduced-motion` and keep `:focus-visible` on the accent focus ring. Do not add a fourth accent, a larger display size, filled icons, or blur past the ambient orbs.
