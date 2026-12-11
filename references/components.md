  # Component & Layout Specifications

Detailed anatomy of every recurring pattern in the Raycast / Bento Glassmorphic Design System.

---

## 1. Shell Architecture & Ambient Glow

- **Viewport**: `height: 100vh; display: flex; flex-direction: column; background: var(--bg); overflow: hidden; position: relative;`
- **Ambient Glow Orbs** (`position: fixed; pointer-events: none; z-index: 0; filter: blur(18px);`):
  - Orb 1 (top-left): `540×340px`, `top: -120px; left: 160px`, `radial-gradient(circle, var(--glow-1) 0%, transparent 70%)`
  - Orb 2 (top-right): `460×320px`, `top: 20px; right: -80px`, `radial-gradient(circle, var(--glow-2) 0%, transparent 70%)`
- **Frameless Titlebar** (`height: 38px; padding: 0 8px 0 14px; z-index: 40;`):
  - Brand mark: `22×22px`, `border-radius: 6px`, `linear-gradient(135deg, var(--accent), var(--accent-2))`, `box-shadow: 0 2px 10px var(--glow-1)`.
  - App title: `12.5px`, `font-weight: 700`, `letter-spacing: -0.01em`.
  - Version pill: `11px` mono, `border-radius: 999px`, `background: var(--bg-subtle)`, `border: 1px solid var(--border)`.
  - Center live pill: `border-radius: 999px` with `7px` pulsing `.live-dot` (`--ok`, `@keyframes pulse` 2s infinite).
  - Window buttons: `32×28px`, `border-radius: 7px`; close hover turns `#ef4444` with `#ffffff` icon.
- **Sidebar (`210px`) + Inset Rounded Canvas**:
  - Sidebar sits transparently on `--bg` (`padding: 8px 10px 8px 12px`).
  - Group labels: `11px`, `font-weight: 600`, `text-transform: uppercase`, `letter-spacing: 0.05em`, `opacity: 0.85`.
  - Nav item (`.side-btn`): `padding: 8px 11px; border-radius: 10px; gap: 10px; font-size: 13px`.
    - Active state: `background: var(--accent-weak); color: var(--accent-fg); font-weight: 600; border-color: color-mix(in srgb, var(--accent) 26%, transparent); box-shadow: var(--inner-glow);`
  - Inset Canvas (`.main-area`): `background: var(--bg-canvas); border: 1px solid var(--border); border-radius: 16px; box-shadow: var(--inner-glow), 0 4px 24px rgba(0, 0, 0, 0.08); overflow: hidden;`
  - Inner scroll container (`.content`): `padding: 20px 24px 44px;`, wrapping `.page` (`max-width: 1380px; margin: 0 auto; gap: 16px;`).
- **Responsive Breakpoint (`<= 860px`)**:
  - `.app-shell` switches to `flex-direction: column`; `.sidebar` becomes a single-row horizontally scrollable strip; `.sidebar-group-label`, `.sidebar-foot`, and `.titlebar-center` hide.

---

## 2. Glass Panels & Bento Grids

- **Standard Panel (`.panel` / `.card`)**:
  - `background: var(--bg-panel);`
  - `backdrop-filter: blur(16px) saturate(140%);`
  - `border: 1px solid var(--border);`
  - `border-radius: 14px;`
  - `padding: 18px 20px;`
  - `box-shadow: var(--inner-glow), var(--shadow);`
  - Hover: `border-color: var(--border-strong);`
- **Asymmetric Hero KPI Grid (`.hero-grid`)**:
  - `grid-template-columns: 1.45fr 1fr 1fr 1fr; gap: 12px;` (collapses to `1fr 1fr` at `<= 1040px`, `1fr` at `<= 580px`).
  - **Featured Hero Card (`.hero-main`)**:
    ```css
    background:
      radial-gradient(130% 110% at 0% 0%, var(--glow-1) 0%, transparent 66%),
      radial-gradient(90% 90% at 100% 100%, var(--glow-2) 0%, transparent 65%),
      var(--bg-panel);
    border-color: color-mix(in srgb, var(--accent) 36%, var(--border));
    ```
  - Hover micro-lift: `transform: translateY(-1px); border-color: var(--border-strong);`
  - KPI Value: `font-size: 28px; font-weight: 800; letter-spacing: -0.025em; font-family: var(--font-mono); font-variant-numeric: tabular-nums;`
  - Delta Pill (`.delta-badge`): `border-radius: 999px; padding: 2px 8px; font-size: 11px; font-weight: 600; font-family: var(--font-mono);` with `.up` (`--warn-bg`/`--warn`), `.down` (`--ok-bg`/`--ok`), `.flat` (`--bg-subtle`/`--fg-muted`).
- **Secondary Grids**:
  - Two-column equal: `.panel-grid` (`1fr 1fr`, `gap: 16px`, stacks at `<= 900px`).
  - Analytics split: `.dash-analytics-grid` (`1fr 1.15fr`, `gap: 14px`, stacks at `<= 1000px`).
  - Bento Hub cards: `.bento-hub-grid` (`repeat(auto-fill, minmax(295px, 1fr))`, `gap: 12px`).
  - Insight strip: `.insight-strip` (`repeat(auto-fit, minmax(260px, 1fr))`, `gap: 10px`) with `28×28px` tinted icon badges (`border-radius: 8px`).

---

## 3. Interactive Controls

- **Segmented Capsule (`.seg`)**:
  - Track: `padding: 3px; gap: 2px; background: var(--bg-subtle); border: 1px solid var(--border); border-radius: 10px;`
  - Active button: `background: var(--bg-panel-solid); color: var(--fg); font-weight: 600; border-color: var(--border); box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12), var(--inner-glow);`
- **Buttons**:
  - Default (`.btn`): `border-radius: 9px; padding: 6.5px 14px; font-size: 12.5px; background: var(--bg-panel-solid); border: 1px solid var(--border); box-shadow: var(--inner-glow), 0 1px 2px rgba(0,0,0,0.05);` — hover lifts `-0.5px`.
  - Primary CTA (`.btn.primary`):
    ```css
    background: linear-gradient(135deg, var(--accent), color-mix(in srgb, var(--accent) 76%, var(--accent-2)));
    border-color: color-mix(in srgb, var(--accent) 70%, #ffffff 15%);
    color: #ffffff;
    font-weight: 600;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.22), 0 4px 14px var(--glow-1);
    ```
    Hover: `filter: brightness(1.07);`
  - Danger (`.btn.danger`): `--danger` text, `color-mix(in srgb, var(--danger) 28%, var(--border))` border, `--error-bg` hover.
- **Sticky Glass Filter Dock (`.filter-dock`)**:
  - `position: sticky; top: -20px; z-index: 20;`
  - `background: color-mix(in srgb, var(--bg-canvas) 82%, transparent);`
  - `backdrop-filter: blur(16px) saturate(150%); border-radius: 14px; border: 1px solid var(--border);`
- **Inputs & Custom Selects**:
  - `border-radius: 9px; padding: 6.5px 11px; font-size: 12.5px; background: var(--bg-panel-solid); border: 1px solid var(--border);`
  - Focus ring: `border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-weak);`
  - `<select>` uses `appearance: none` + `--select-arrow` SVG data URI at `right 9px center`.

---

## 4. Data Visualization Patterns

### ECharts Glass Theme
- **Bento Categorical Palette (`BENTO_PALETTE`)**:
  `['#6366f1', '#10b981', '#0ea5e9', '#f59e0b', '#a855f7', '#ec4899', '#64748b']`
- **Frosted Glass Tooltip**:
  ```ts
  {
    backgroundColor: isDark ? 'rgba(15, 20, 30, 0.9)' : 'rgba(255, 255, 255, 0.94)',
    borderColor: isDark ? 'rgba(255, 255, 255, 0.12)' : 'rgba(15, 23, 42, 0.1)',
    borderWidth: 1,
    padding: [9, 13],
    textStyle: { color: isDark ? '#f1f5f9' : '#0f172a', fontSize: 12 },
    extraCssText:
      'backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); border-radius: 10px; box-shadow: 0 12px 32px rgba(0, 0, 0, 0.22);',
  }
  ```
- **Vertical Linear Gradients**: Use `LinearGradient(0, 0, 0, 1, ...)` for smooth top-down bar/area fades.

### Inline SVG Sparkline
- `height: 30px`, `strokeWidth: 1.85`, `strokeLinecap="round"`, `strokeLinejoin="round"`.
- Vertical gradient area fill from `stopOpacity: 0.34` at top to `0.0` at bottom.
- Terminal glow dot (`<circle r={2.6} />`) on the last data point.

### Heatmaps & Progress Bars
- Heatmap cells (`border-radius: 4px`, `lv-0`..`lv-4` mapped to `--hm-0`..`--hm-4`) scale to `1.16–1.22` on hover with `box-shadow: 0 0 0 2px color-mix(in srgb, var(--hm-4) 45%, transparent)`.
- Progress & rank bars use `height: 7px–9px`, `border-radius: 999px`, `linear-gradient(90deg, var(--accent), var(--accent-2))` fills.

---

## 5. Tables, Overlays & Feedback

- **Data Table (`.table-wrap` + `.data-table`)**:
  - Glass wrapper (`border-radius: 14px`) with sticky solid `<th>` (`--bg-panel-solid`, `11.5px`, `font-weight: 600`, `--fg-muted`).
  - Numeric columns (`.num`): `text-align: right; font-family: var(--font-mono); font-variant-numeric: tabular-nums;`.
  - Newly arrived rows (`.fresh`): `color-mix(in srgb, var(--accent) 8%, transparent)` tint + `6px` glowing `--ok` dot before first cell.
- **Slide-out Drawer**:
  - Backdrop: `rgba(8, 10, 15, 0.48)` + `backdrop-filter: blur(6px)` (`z-index: 60`).
  - Panel: `width: min(640px, 94vw)`, `--bg-panel-solid`, `border-left: 1px solid var(--border-strong)`, `animation: slideInRight 0.2s cubic-bezier(0.16, 1, 0.3, 1)`.
- **Modal**:
  - Backdrop: `rgba(8, 10, 15, 0.56)` + `backdrop-filter: blur(8px)` (`z-index: 70`).
  - Panel: `border-radius: 18px`, `--bg-panel-solid`, `--shadow-lg`.
- **Floating Toast (`.toast-float`)**:
  - Fixed `top: 52px; right: 24px; z-index: 90; border-radius: 12px; backdrop-filter: blur(16px);` with `slideDownFade 0.2s ease`.
- **Loading Skeleton (`.skeleton`)**:
  - `1.6s` horizontal shimmer gradient over `--bg-subtle` (`border-radius: 12px`).
