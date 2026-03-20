# 比特次元 — 项目说明（供 Claude Code 使用）

## 项目结构

```
web/
├── index.html          首页（当前唯一页面，后续拆分）
├── styles.css          框架层 CSS（禁止修改，由项目方提供）
├── css/
│   └── bdc.css         品牌层 CSS（所有自定义样式写在此处）
├── js/
│   └── （待用）
├── pages/
│   └── （待用，未来子页面放这里）
└── CLAUDE.md           本文件
```

## CSS 分层原则

| 层级 | 文件 | 说明 |
|------|------|------|
| 框架层 | `styles.css` | Anthropic/Claude UI 设计系统，**禁止修改** |
| 品牌层 | `css/bdc.css` | BDC 自定义组件，所有新增样式写在这里 |

**HTML 中的 `<link>` 顺序**：先引入 `styles.css`，再引入 `css/bdc.css`。

## 命名规范

- 自定义类一律加 `bdc-` 前缀，与框架类严格区分
- 框架类（不加前缀）：`nav_wrap`、`button_main_wrap`、`button_main_text`、`card_link_wrap` 等
- 状态修饰：`is-active`、`is-wide` 等

## styles.css 框架层速查

### 颜色变量（--swatch--*）

所有颜色均通过此变量引用，禁止写死 hex 值。

| 变量 | 实际值 | 用途 |
|------|--------|------|
| `--swatch--gray-000` | `white` | 纯白 |
| `--swatch--gray-050` | `#faf9f5` | 页面背景（暖白） |
| `--swatch--gray-100` | `#f5f4ed` | 次级背景、alt 区块 |
| `--swatch--gray-150` | `#f0eee6` | 分割线、弱边框 |
| `--swatch--gray-200` | `#e8e6dc` | 标准边框 |
| `--swatch--gray-250` | `#dedcd1` | 按钮边框（ghost） |
| `--swatch--gray-300` | `#d1cfc5` | 中等边框 |
| `--swatch--gray-350` | `#c2c0b6` | |
| `--swatch--gray-400` | `#b0aea5` | |
| `--swatch--gray-450` | `#9c9a92` | 弱文字、标签 |
| `--swatch--gray-500` | `#87867f` | 次要文字 |
| `--swatch--gray-550` | `#73726c` | 副标题、描述文字 |
| `--swatch--gray-600` | `#5e5d59` | 导航链接 |
| `--swatch--gray-700` | `#3d3d3a` | 正文内容 |
| `--swatch--gray-750` | `#30302e` | |
| `--swatch--gray-800` | `#262624` | |
| `--swatch--gray-850` | `#1f1e1d` | 卡片标题 |
| `--swatch--gray-900` | `#1a1918` | |
| `--swatch--gray-950` | `#141413` | 主标题、主文字（近黑） |
| `--swatch--gray-1000` | `#000` | 纯黑 |
| `--swatch--clay` | `#d97757` | **品牌主色**（暖橙/赤土） |
| `--swatch--clay-interactive` | `#c96442` | 品牌主色-交互态 |
| `--swatch--cactus` | `#bcd1ca` | 辅助色（冷绿） |
| `--swatch--coral` | `#ebcece` | 辅助色（浅珊瑚） |

### 主题语义变量（--_theme---*）

body 元素已自动设置以下语义变量，可直接引用：

| 变量 | 映射 |
|------|------|
| `--_theme---background-primary` | `gray-050` |
| `--_theme---background-secondary` | `gray-100` |
| `--_theme---background-tertiary` | `gray-150` |
| `--_theme---foreground-primary` | `gray-950` |
| `--_theme---foreground-secondary` | `gray-750` |
| `--_theme---foreground-tertiary` | `gray-600` |
| `--_theme---border-primary` | `gray-400` |
| `--_theme---border-secondary` | `gray-300` |
| `--_theme---border-tertiary` | `gray-200` |

### 字体变量

| 变量 | 说明 |
|------|------|
| `--font-ui` | Anthropic Sans（内嵌 woff2，主 UI 字体） |
| `--font-ui-serif` | Anthropic Serif |
| `--font-mono` | Anthropic Mono |

body 已全局应用 `font-family: var(--font-ui)`，无需额外设置。

### 可复用框架组件类

#### 按钮

```html
<!-- 主按钮（深色填充） -->
<a class="button_main_wrap" href="#">
  <span class="button_main_text">文字</span>
</a>

<!-- 小号按钮 -->
<a class="button_small_wrap" href="#">
  <span class="button_small_text">文字</span>
</a>
```

#### 卡片

```html
<!-- 带 hover 效果的链接卡片（圆角、边框、悬停加深） -->
<div class="card_link_wrap">
  内容
</div>

<!-- 用例卡片（最小高度 26rem，flex-column，overflow hidden） -->
<div class="card_uc_wrap">
  内容
</div>
```

#### 导航

```html
<!-- nav_wrap 提供：背景色、底部边框 -->
<!-- 需自行覆盖 position: sticky -->
<header class="nav_wrap">...</header>
```

#### 区块容器

```html
<!-- u-section 提供：背景色、flex column 布局 -->
<section class="u-section">...</section>
```

### 关键 CSS 机制说明

1. **body 是主题根**：`styles.css` 在 `body` 上设置了全部 `--_theme---*` 变量和 `background-color`、`color`、`font-family`，链接 CSS 即自动生效，无需手动设置。

2. **文字样式类工作方式**：`.u-text-style-h6` 等类只设置 CSS 变量（`--_text-style---font-size` 等），需配合有 `font-size: var(--_text-style---font-size)` 规则的元素才能生效。由于该规则只在 `body` 上，子元素继承计算值而非变量引用，所以这些类在普通 HTML 元素上效果有限——建议直接在 `bdc.css` 中写字体大小规则。

3. **`nav_wrap` 定位**：框架设置 `position: relative`，需用 `!important` 覆盖为 `sticky`。

4. **断点**：框架使用 container queries（非 media queries）处理内部响应式。自定义布局用 `@media (max-width: 768px)` 即可。

## 新增页面时的做法

1. 复制 `_template.html` 到 `pages/` 目录并改名
2. 在 `<main>` 区域拼装组件（从 `pages/styleguide.html` 复制 HTML 片段）
3. 替换文字，不需要写任何 CSS
4. 如需新组件，在 `bdc.css` 末尾追加，并在 `styleguide.html` 补充展示

## 可视化组件库

打开 `pages/styleguide.html` 即可看到所有可用组件的实际效果及用法说明。

## 用户偏好

- 全程用中文沟通
- 风格：专业工作室级，简洁，无 emoji，无紫色渐变
- 不追求企业级臃肿，够用即可
