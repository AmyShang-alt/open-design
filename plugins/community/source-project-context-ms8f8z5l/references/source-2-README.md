# 焦石油池 · Caustic Pool — Design System

GRAZA | High Quality Olive Oil 的 WebGL 焦散体验设计系统。

## Product Context

**Caustic Pool** (焦石油池) is GRAZA | High Quality Olive Oil's immersive WebGL brand experience. The core product is a real-time caustic light simulator: on a full-viewport dark canvas, organic light refraction patterns flow across a liquid surface, and users click/tap to create ripples. A typographic overlay presents brand information with minimal restraint — top brand label, bottom headline and CTA badge.

**Caustic Pool** (焦石油池) 是 GRAZA | High Quality Olive Oil 的沉浸式 WebGL 品牌体验。核心产品是一个实时焦散光模拟器：全视口深色画布上，有机的光折射图案在液体表面流动，用户点击/触摸水面产生涟漪。排版叠加层以极简方式呈现品牌信息——顶部品牌标签、底部大标题和 CTA 徽章。

### Core Capabilities

- **Real-time caustic shader / 实时焦散着色器**: WebGL2 fragment shader with time-based caustic light simulation
- **Pointer interaction / 指针交互**: Click/tap creates expanding ripple on the water surface
- **Responsive typography / 响应式排版**: Viewport-relative headline sizing, seamless from mobile to desktop
- **Accessibility / 无障碍支持**: `prefers-reduced-motion` switches to static frame with reduced brightness
- **Brand overlay / 品牌叠加层**: Fixed-position typographic layer with brand label, headline, tagline, and CTA

### Primary Surfaces

| Surface | Description |
|------|------|
| Caustic experience / 焦散体验 | Full-viewport WebGL canvas + typographic overlay (single surface) |

## 源上下文

- **源项目**: Caustic Pool (id: `0aff7ba7-b93c-41ba-9eca-b1d7d8e30790`)
- **源类型**: prototype (high-fidelity WebGL experience)
- **品牌**: GRAZA | High Quality Olive Oil
- **主要证据**: `graza-caustic-pool.html` — 自包含的 WebGL2 焦散着色器 + 排版叠加层
- **提取方法**: 从 CSS、HTML 和 GLSL 源代码中静态分析提取

## 包内容

### 核心文件

| 文件 | 描述 |
|------|------|
| `DESIGN.md` | 完整设计系统文档（9 个章节） |
| `SKILL.md` | 技能配置，包含使用指南和设计亮点 |
| `colors_and_type.css` | 可复用 CSS 令牌（颜色、字体、间距、半径、阴影） |
| `README.md` | 本文件 |

### 上下文

| 文件 | 描述 |
|------|------|
| `context/source-context.md` | 源项目元数据和生成合同 |
| `context/provenance/source-provenance.md` | 令牌提取方法和证据链 |

### 预览卡片

| 文件 | 描述 |
|------|------|
| `preview/colors-primary.html` | 品牌色预览（7 个主色） |
| `preview/colors.html` | 完整调色板（品牌色 + 着色器衍生色） |
| `preview/typography-specimens.html` | 排版样本（5 个层级） |
| `preview/typography.html` | 完整排版预览（字体栈、层级、等宽字体） |
| `preview/spacing-tokens.html` | 间距令牌（刻度、圆角、边框、布局） |
| `preview/spacing.html` | 完整间距与半径预览 |
| `preview/components-buttons.html` | 按钮组件预览（徽章、强调徽章） |
| `preview/components.html` | 完整组件预览（5 个组件） |
| `preview/brand-assets.html` | 品牌资产预览（标识、声音、截图） |
| `preview/applied-ui.html` | 应用界面预览（完整 WebGL 体验） |
| `preview/manifest.json` | 预览清单 |

### 保留资产

| 文件 | 描述 |
|------|------|
| `graza-caustic-pool.html` | 原始 WebGL 原型（5 KB） |
| `screenshot-2026-07-30T08-21-09-288Z.png` | 源截图 1（2.5 MB） |
| `screenshot-2026-07-30T08-21-10-660Z.png` | 源截图 2（2.5 MB） |
| `screenshot-2026-07-30T08-21-11-267Z.png` | 源截图 3（2.5 MB） |

### 界面套件

| 文件 | 描述 |
|------|------|
| `ui_kits/app/index.html` | 套件入口，组件导航卡片 |
| `ui_kits/app/README.md` | 套件使用指南 |
| `ui_kits/app/components/canvas.html` | WebGL 画布组件 |
| `ui_kits/app/components/overlay.html` | 排版叠加层组件 |
| `ui_kits/app/components/badge.html` | CTA 徽章组件 |
| `ui_kits/app/components/top-bar.html` | 顶栏品牌标签组件 |

### 资源目录

| 目录 | 描述 |
|------|------|
| `assets/` | 品牌资产（当前为空，源项目无独立 logo 文件） |
| `fonts/` | 字体文件（GT Alpina Typewriter 为商业字体，使用系统后备） |
| `build/` | 构建输出（预留） |

## Package Reuse Guide

### 审查者

1. 从 `preview/colors-primary.html` 开始，确认调色板
2. 查看 `preview/typography-specimens.html` 确认排版
3. 查看 `preview/spacing-tokens.html` 确认间距和圆角
4. 查看 `preview/components-buttons.html` 和 `preview/components.html` 确认组件
5. 查看 `preview/brand-assets.html` 确认品牌资产和源截图
6. 最后查看 `preview/applied-ui.html` 或 `graza-caustic-pool.html` 确认完整体验

### 设计代理

1. 读取 `SKILL.md` 了解何时和使用方法
2. 在工件的 `:root` 中绑定 `colors_and_type.css` 令牌
3. 参考 `ui_kits/app/components/` 中的组件实现
4. 遵循 `DESIGN.md` 第 9 节的反模式列表

## 品牌背景

- **品牌**: GRAZA | High Quality Olive Oil
- **产品**: 特级初榨橄榄油、E.V.O.O. 薯片
- **调性**: 自信、极简、高端
- **语言**: 简体中文 (zh-CN)

## Preview Manifest

All preview cards are in `preview/`:
所有预览卡片可在 `preview/` 目录中查看：

1. **`colors-primary.html`** — 品牌色（7 个主色）
2. **`colors.html`** — 完整调色板（品牌色 + 着色器衍生色）
3. **`typography-specimens.html`** — 排版样本（5 个层级）
4. **`typography.html`** — 完整排版预览
5. **`spacing-tokens.html`** — 间距令牌
6. **`spacing.html`** — 完整间距与半径预览
7. **`components-buttons.html`** — 按钮组件
8. **`components.html`** — 完整组件预览
9. **`brand-assets.html`** — 品牌资产
10. **`applied-ui.html`** — 完整 WebGL 体验

## 许可证

从源项目生成的设计系统。参考 `context/provenance/` 了解完整来源。