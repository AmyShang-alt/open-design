# 界面套件 · UI Kit

焦石油池 · Caustic Pool 设计系统的应用界面套件。所有组件从源项目 `graza-caustic-pool.html` 中提取，使用设计令牌文件 `../../colors_and_type.css` 中的 CSS 自定义属性。

## 套件结构

```
ui_kits/app/
├── index.html              # 套件入口，组件导航卡片
├── README.md               # 本文件
└── components/
    ├── canvas.html         # WebGL2 焦散画布组件
    ├── overlay.html        # 固定排版叠加层组件
    ├── badge.html          # CTA 徽章组件
    └── top-bar.html        # 顶栏品牌标签组件
```

## 组件详情

### canvas.html — WebGL 画布

全视口 WebGL2 画布，运行实时焦散着色器。包含 `prefers-reduced-motion` 支持。

**来源**: `graza-caustic-pool.html` 第 29-100 行 — 完整 canvas 设置、着色器编译和动画循环。

**令牌**: `--bg`, `--accent`, `--muted`, `--font-body`, `--text-label`, `--tracking-label`

### overlay.html — 排版叠加层

固定定位的排版层，垂直分布（顶部品牌标签 + 底部标题/CTA）。`pointer-events: none` 允许点击穿透到画布。

**来源**: `graza-caustic-pool.html` 第 30-37 行 — 完整 overlay 结构加 CSS 第 13-25 行。

**令牌**: `--bg`, `--fg`, `--muted`, `--border`, `--accent`, `--font-display`, `--font-body`, `--text-display-xl`, `--text-body`, `--text-label`, `--text-badge`, `--leading-display`, `--leading-body`, `--tracking-display`, `--tracking-label`, `--tracking-badge`, `--radius`, `--glow-accent`

### badge.html — CTA 徽章

带模糊背景的边框文字标签，用于 CTA 和状态指示。Hover 时边框变为强调色。

**来源**: `graza-caustic-pool.html` 第 24-25 行 — 带 `backdrop-filter: blur(8px)` 的 `.badge` 样式。

**令牌**: `--bg`, `--fg`, `--muted`, `--border`, `--accent`, `--font-body`, `--text-badge`, `--tracking-badge`, `--radius`

### top-bar.html — 顶栏

Flex 行，左侧品牌标签（带发光强调点），右侧技术标签。

**来源**: `graza-caustic-pool.html` 第 16-18 行 — `.top` 样式加 `.dot` 强调点。

**令牌**: `--bg`, `--muted`, `--accent`, `--font-body`, `--text-label`, `--tracking-label`, `--glow-accent`

## Usage Workflow

### 1. 绑定令牌

```html
<link rel="stylesheet" href="../../colors_and_type.css">
```

### 2. 复制组件

从 `components/` 复制需要的组件 HTML 和 CSS 到你的项目。

### 3. 组合

- 将 `canvas.html` 作为背景层
- 将 `overlay.html` 叠加在画布上
- 根据需要替换 overlay 内的内容

### 4. 设计规则

- 背景始终为 `#000000`
- 强调色 `#9eef80` 每屏最多使用两次
- 所有交互元素使用 `border-radius: 8px`
- 边框使用 `1px solid #242424`
- 不使用 CSS 渐变（深度来自 WebGL 着色器）