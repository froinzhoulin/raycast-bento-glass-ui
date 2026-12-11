# Raycast / Bento Glassmorphic UI

桌面应用和数据看板用的毛玻璃设计系统，也是一份可以直接装进 Codex 的技能。

视觉来自 Token Usage Tracker：Raycast 式内嵌圆角画布、磨砂玻璃 Bento 卡片、角落环境光晕，以及等宽表格数字。适合 Tauri / Electron 桌面端，也适合 Web 分析页。

## 仓库内容

| 文件 | 作用 |
| --- | --- |
| `SKILL.md` | 设计原则、双轴主题、落地流程 |
| `references/tokens.css` | 完整 CSS 变量：表面、文字、边框、阴影、状态色、三套强调色、热力图色阶 |
| `references/components.md` | 外壳、面板、控件、图表、表格和浮层的具体规格 |
| `references/surfaces.md` | 命令面板、设置行、菜单、状态条、空状态和等宽日志槽 |

## 作为 Codex 技能安装

把本仓库放到 Codex 技能目录，文件夹名保持 `raycast-bento-glass-ui`：

```powershell
git clone https://github.com/froinzhoulin/raycast-bento-glass-ui.git "$env:USERPROFILE\.codex\skills\raycast-bento-glass-ui"
```

Codex 读取 `SKILL.md` 开头的 `name` 和 `description`。装好后可以直接说：用这套毛玻璃 Bento 风格重做当前界面。

## 直接用设计令牌

1. 引入 `references/tokens.css`。
2. 在 `<html>` 上同时设置外观和强调色：

```html
<html data-theme="dark" data-accent="indigo">
```

3. 颜色走 CSS 变量，不要把浅色或深色写死。数字使用 `--font-mono`，并加上 `font-variant-numeric: tabular-nums`。

切换时修改 `document.documentElement.dataset.theme` 和 `dataset.accent`。需要记住选择时写入 `localStorage`，并广播 `app-theme-change`、`app-accent-change`，让画布和图表跟着重绘。

## 主题

外观和强调色是两条独立的轴。

**外观**

- `light`：浅色毛玻璃。外壳 `#e8edf5`，画布 `#f4f7fc`，面板 `rgba(255, 255, 255, 0.86)`。
- `dark`：深色微光。外壳 `#080a0f`，画布 `#0d1017`，面板 `rgba(20, 25, 36, 0.76)`。
- `system`：跟随 `prefers-color-scheme`。

**强调色**（`data-accent`）

| 值 | 名称 | 渐变 |
| --- | --- | --- |
| `indigo` | 星云蓝紫（默认） | `#4f46e5` → `#0ea5e9` |
| `emerald` | 极光青翠 | `#10b981` → `#06b6d4` |
| `violet` | 紫晶幻彩 | `#9333ea` → `#ec4899` |

切换强调色会同时更新主按钮、导航高亮、环境光晕、主卡片光晕、进度条，以及五级热力图（`--hm-0` 到 `--hm-4`）。

## 页面骨架

```text
.app-viewport
├── .ambient-orb × 2
├── .titlebar          桌面无边框标题栏，Web 可省略
└── .app-shell
    ├── .sidebar       210px
    └── .main-area     16px 圆角内嵌画布
        └── .content
            └── .page  max-width: 1380px
```

常用模块在 `references/components.md`：吸顶玻璃筛选条、不对称 Bento KPI、玻璃面板和表格、ECharts 玻璃 tooltip、行内 sparkline、五级热力图、右侧抽屉、圆角弹窗、右上角 toast、骨架屏。命令面板、设置行、菜单、状态条和日志槽在 `references/surfaces.md`，沿用同一套圆角、模糊和三套强调色。

布局在 `1040px` 和 `860px` 两档收起。交付前分别看一遍浅色和深色，三套强调色都要过一遍。

## 来源

设计语言整理自 Token Usage Tracker 前端。本仓库只提供设计规格和令牌，不包含那个应用的业务代码。