# OKLCH 感知色彩阶梯与 8 套校准多主题 `index.css` 配方

本手册配套 `design-md-frontend` 技能，提供一套经过对比度公式精确校准、可直接粘贴进 React + Tailwind v4 项目的 `src/index.css` 语义色号真源与多主题切换底座。

---

## 一、底层色彩设计原理（为什么这套色号干净透气、零塑料感？）

### 1. 用 `oklch(亮度 L, 彩度 C, 色相角 H)` 排表面海拔，替代死灰 `#RGB`

纯黑白灰（`#FFFFFF`、`#F5F5F5`、`#EEEEEE`，即 `C = 0`）在大面积工作台上会像“水泥地”一样死板发闷；而只用纯白画布配纯白卡片又分不清边界，只能糊一层黑阴影（塑料感根源）。

标准做法是在 **同一冷石板色相角（`H = 248° ~ 256°`，与品牌主色蓝 `266°` 相邻）** 下，给所有中性灰掺入 **`C = 0.002 ~ 0.008` 极微量彩度**，并按千分位拉开 **5 级表面亮度 `L` 台阶**：

| 海拔层级 | 语义变量 | 亮色 `oklch` 取值 | 暗色 `oklch` 取值 | 视觉作用 |
|---|---|---|---|---|
| **第 1 层（最高凸起）** | `--card` / `--popover` | `oklch(1 0 0)`（纯白） | `oklch(0.228 0.014 256)` | 零重阴影即可从画布上自然浮起 |
| **第 2 层（阅读主画布）** | `--background` | `oklch(0.996 0.002 248)` | `oklch(0.195 0.012 256)` | 亮色仅比纯白暗 `0.4%`，清爽且能衬出纯白卡片 |
| **第 3 层（侧栏与书写面）** | `--sidebar` / `--field` | `oklch(0.974 0.003 248)` | `oklch(0.166~0.225 ...)` | 比画布略沉 `2.2%`，无需粗黑线即区分导航/输入区与正文 |
| **第 4 层（弱化表头/胶囊）** | `--muted` / `--secondary` | `oklch(0.964 0.004 248)` | `oklch(0.258 0.014 256)` | 卡片顶栏（`bg-muted/25`）与分支小标签背景 |
| **第 5 层（发丝分隔线）** | `--border` | `oklch(0.928 0.004 248)` | `oklch(0.86 0.015 256 / 11%)` | 承担主要结构边界，安静不抢戏 |

### 2. 三组关键“防打架”拆分与 WCAG 对比度卡点

1. **次要灰字卡准 `4.5:1` 临界点**：
   - `--muted-foreground: oklch(0.515 0.008 255)` 在 `--muted` 灰胶囊底色上实测对比度为 **`4.54:1`**（刚好越过 WCAG AA 正文 `4.5:1` 门槛）——做到了“能多淡就多淡，但绝不费眼”。
2. **拆分「发丝分隔线 `--border`」与「可交互控件边 `--input`」**：
   - 普通布局分隔线 `--border` 很浅（`L = 0.928`），但需要用户点击的输入框、下拉框、复选框边界单独使用 `--input: oklch(0.62 0.004 248)`（对画布对比度 **`3.64:1 > 3:1`**），一眼识别可交互区。
3. **拆分「主按钮 `--primary`」与「文本超链接 `--link`」**：
   - 严禁让超链接直接绑定 `--primary`！否则切换到 GitHub 主题（绿主按钮 `#1f883d`）时全站链接会变绿，切换到 Vercel 主题（纯黑主按钮 `#171717`）时链接会和普通黑字混为一谈。独立拆出 `--link` 后，即可精准还原“绿/黑按钮 + 经典蓝链接”。
4. **状态色亮/暗双档亮度抬升**：
   - 亮色下红/绿/黄状态文字压在 `L = 0.52 ~ 0.57`（稳重不刺眼）；暗色下保持色相角不变，统一抬升至 `L = 0.70 ~ 0.82`，确保在深底和自身 `12%` 半透明底色上同时清晰可读。

---

## 二、开箱即用的 `src/index.css` 完整模板（Tailwind v4 + 8 套校准主题）

复制以下代码到 `src/index.css`。切换主题只需在 `<html>` 根节点设置 `data-palette="linear"`（可选值：`default` | `paper` | `linear` | `github` | `vercel` | `catppuccin` | `tokyo-night` | `nord`）及 `.dark` 类名，全站组件无需改一行样式即可无缝换肤：

```css
@import 'tailwindcss';

@custom-variant dark (&:is(.dark *));

@theme inline {
  --font-sans:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB',
    'Microsoft YaHei', 'Noto Sans SC', sans-serif;

  /* 核心表面与文本角色映射 */
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-field: var(--field);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);

  /* 侧边栏独立角色 */
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --color-sidebar-primary: var(--sidebar-primary);
  --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
  --color-sidebar-accent: var(--sidebar-accent);
  --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
  --color-sidebar-border: var(--sidebar-border);
  --color-sidebar-ring: var(--sidebar-ring);

  /* 品牌主色、独立链接色与状态色 */
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-link: var(--link);
  --color-link-hover: var(--link-hover);
  --color-status-running: var(--status-running);
  --color-status-success: var(--status-success);
  --color-status-warning: var(--status-warning);
  --color-destructive: var(--destructive);

  /* 对话气泡与终端代码表面 */
  --color-user-turn: var(--user-turn);
  --color-user-turn-foreground: var(--user-turn-foreground);
  --color-code-surface: var(--code-surface);
  --color-code-text: var(--code-text);

  /* 边界与焦点环 */
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);

  /* 按单一基准 --radius 比例派生的圆角阶梯（支持用户动态调节圆角大小） */
  --radius-xs: calc(var(--radius) * 0.2);
  --radius-sm: calc(var(--radius) * 0.6);
  --radius-md: calc(var(--radius) * 0.8);
  --radius-lg: var(--radius);
  --radius-xl: calc(var(--radius) * 1.4);
  --radius-2xl: calc(var(--radius) * 1.8);

  /* 极克制海拔阴影阶梯 */
  --shadow-xs: var(--elevation-xs);
  --shadow-sm: var(--elevation-sm);
  --shadow-md: var(--elevation-md);
  --shadow-lg: var(--elevation-lg);
}

/* ==========================================================================
   1. Default — 冷石板微蓝阶梯 + 品牌深蓝主色（OKLCH 对比度校准基线）
   ========================================================================== */
:root {
  color-scheme: light;
  --background: oklch(0.996 0.002 248);
  --foreground: oklch(0.16 0.006 255);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.16 0.006 255);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.16 0.006 255);

  --primary: oklch(0.48 0.23 266);
  --primary-foreground: oklch(0.985 0 0);
  --link: oklch(0.5 0.21 266);
  --link-hover: oklch(0.42 0.19 266);

  --secondary: oklch(0.964 0.004 248);
  --secondary-foreground: oklch(0.205 0.006 255);
  --muted: oklch(0.964 0.004 248);
  --muted-foreground: oklch(0.515 0.008 255); /* 4.54:1 on --muted */
  --accent: oklch(0.956 0.005 248);
  --accent-foreground: oklch(0.205 0.006 255);

  --status-running: oklch(0.52 0.13 245);
  --status-success: oklch(0.52 0.14 150);
  --status-warning: oklch(0.55 0.13 70);
  --destructive: oklch(0.577 0.245 27.325);

  --user-turn: oklch(0.958 0.01 250);
  --user-turn-foreground: oklch(0.18 0.008 255);

  /* 终端输出块在亮/暗模式下均保持深色表面 */
  --code-surface: oklch(0.24 0.007 250);
  --code-text: oklch(0.87 0.002 250);

  --border: oklch(0.928 0.004 248);
  --input: oklch(0.62 0.004 248);   /* 3.64:1 on --background */
  --ring: oklch(0.55 0.2 266);      /* 5.08:1 on --background */
  --overlay: oklch(0 0 0 / 10%);
  --field: oklch(0.974 0.003 248);
  --radius: 0.5rem;

  --sidebar: oklch(0.974 0.003 248);
  --sidebar-foreground: oklch(0.18 0.006 255);
  --sidebar-primary: oklch(0.48 0.23 266);
  --sidebar-primary-foreground: oklch(0.985 0 0);
  --sidebar-accent: oklch(0.946 0.006 248);
  --sidebar-accent-foreground: oklch(0.18 0.006 255);
  --sidebar-border: oklch(0.935 0.004 248);
  --sidebar-ring: oklch(0.55 0.2 266);

  /* 浅色阴影极微弱：边界主要由 --border 和表面明度差承担 */
  --elevation-xs: 0 1px 2px rgba(16, 24, 40, 0.05);
  --elevation-sm: 0 1px 2px rgba(16, 24, 40, 0.04), 0 2px 6px rgba(16, 24, 40, 0.04);
  --elevation-md: 0 1px 2px rgba(16, 24, 40, 0.03), 0 10px 28px -10px rgba(16, 24, 40, 0.12);
  --elevation-lg: 0 2px 4px rgba(16, 24, 40, 0.04), 0 24px 56px -20px rgba(16, 24, 40, 0.2);

  --motion-fast: 100ms;
  --motion: 150ms;
  --ease-motion: cubic-bezier(0.22, 1, 0.36, 1);
}

.dark {
  color-scheme: dark;
  --background: oklch(0.195 0.012 256);
  --foreground: oklch(0.955 0.006 250);
  --card: oklch(0.228 0.014 256);
  --card-foreground: oklch(0.955 0.006 250);
  --popover: oklch(0.242 0.014 256);
  --popover-foreground: oklch(0.955 0.006 250);

  --primary: oklch(0.7 0.17 266);
  --primary-foreground: oklch(0.16 0.014 260);
  --link: oklch(0.73 0.15 262);
  --link-hover: oklch(0.81 0.12 262);

  --secondary: oklch(0.262 0.014 256);
  --secondary-foreground: oklch(0.955 0.006 250);
  --muted: oklch(0.258 0.014 256);
  --muted-foreground: oklch(0.715 0.012 254);
  --accent: oklch(0.268 0.015 256);
  --accent-foreground: oklch(0.955 0.006 250);

  --status-running: oklch(0.78 0.12 240);
  --status-success: oklch(0.8 0.13 155);
  --status-warning: oklch(0.82 0.12 80);
  --destructive: oklch(0.704 0.191 22.216);

  --user-turn: oklch(0.258 0.018 256);
  --user-turn-foreground: oklch(0.96 0.005 250);
  --code-surface: oklch(0.22 0.012 256);
  --code-text: oklch(0.88 0.006 250);

  --border: oklch(0.86 0.015 256 / 11%);
  --input: oklch(0.55 0.012 256);   /* 3.44:1 on --card */
  --ring: oklch(0.64 0.18 264);     /* 4.42:1 on --card */
  --field: oklch(0.225 0.013 256);

  --sidebar: oklch(0.166 0.012 256);
  --sidebar-foreground: oklch(0.955 0.006 250);
  --sidebar-primary: oklch(0.7 0.17 266);
  --sidebar-primary-foreground: oklch(0.16 0.014 260);
  --sidebar-accent: oklch(0.228 0.016 256);
  --sidebar-accent-foreground: oklch(0.955 0.006 250);
  --sidebar-border: oklch(0.86 0.015 256 / 9%);
  --sidebar-ring: oklch(0.64 0.18 264);

  --elevation-xs: 0 1px 2px rgba(0, 0, 0, 0.32);
  --elevation-sm: 0 1px 2px rgba(0, 0, 0, 0.3), 0 2px 6px rgba(0, 0, 0, 0.24);
  --elevation-md: 0 1px 2px rgba(0, 0, 0, 0.32), 0 12px 32px -12px rgba(0, 0, 0, 0.55);
  --elevation-lg: 0 2px 4px rgba(0, 0, 0, 0.34), 0 28px 64px -24px rgba(0, 0, 0, 0.7);
}

/* ==========================================================================
   2. Paper — 暖羊皮纸亮色 & 暖炭灰暗色 + 陶土橘红主色（温和阅读风）
   ========================================================================== */
:root[data-palette='paper'] {
  --background: #faf9f5; --foreground: #2b2926; --card: #ffffff; --sidebar: #f2f0e8;
  --muted: #f0ede4; --muted-foreground: #6b675e; --border: #e5e1d6; --input: #b8b2a5;
  --primary: #c96442; --primary-foreground: #ffffff; --link: #b85636; --link-hover: #9a4529;
  --user-turn: #f1eee5; --user-turn-foreground: #2b2926; --sidebar-accent: #e8e4d8;
}
:root.dark[data-palette='paper'] {
  --background: #21201c; --foreground: #efece6; --card: #2a2823; --sidebar: #1a1916;
  --muted: #2e2c26; --muted-foreground: #a5a096; --border: #38352f; --input: #6e695f;
  --primary: #d97757; --primary-foreground: #1a1916; --link: #e38b6d; --link-hover: #eda187;
  --user-turn: #2f2d27; --user-turn-foreground: #efece6; --sidebar-accent: #292722;
}

/* ==========================================================================
   3. Linear — 清冷表面 & 深空靛青暗色 + 经典靛紫主色
   ========================================================================== */
:root[data-palette='linear'] {
  --background: #fcfcfd; --foreground: #1a1c23; --card: #ffffff; --sidebar: #f3f4f8;
  --muted: #f0f2f7; --muted-foreground: #5f6577; --border: #e3e5ed; --input: #a7adc0;
  --primary: #5e6ad2; --primary-foreground: #ffffff; --link: #4e5bc4; --link-hover: #3f4cb0;
  --user-turn: #eef0f9; --user-turn-foreground: #1a1c23; --sidebar-accent: #e8eaf3;
}
:root.dark[data-palette='linear'] {
  --background: #0f1014; --foreground: #f0f1f5; --card: #16181f; --sidebar: #0a0b0e;
  --muted: #1b1e27; --muted-foreground: #8f96aa; --border: #242733; --input: #5a6075;
  --primary: #7b84e0; --primary-foreground: #0f1014; --link: #8f98ea; --link-hover: #a8aff0;
  --user-turn: #1b1e29; --user-turn-foreground: #f0f1f5; --sidebar-accent: #181a23;
}

/* ==========================================================================
   4. GitHub — Primer 原装绿主按钮 + Primer 蓝链接 + 冷灰边框
   ========================================================================== */
:root[data-palette='github'] {
  --background: #ffffff; --foreground: #1f2328; --card: #ffffff; --sidebar: #f6f8fa;
  --muted: #f6f8fa; --muted-foreground: #59636e; --border: #d0d7de; --input: #8c959f;
  --primary: #1f883d; --primary-foreground: #ffffff; --link: #0969da; --link-hover: #0550ae;
  --user-turn: #ddf4ff; --user-turn-foreground: #1f2328; --sidebar-accent: #eaeef2;
}
:root.dark[data-palette='github'] {
  --background: #0d1117; --foreground: #e6edf3; --card: #161b22; --sidebar: #010409;
  --muted: #161b22; --muted-foreground: #8d96a0; --border: #30363d; --input: #6e7681;
  --primary: #238636; --primary-foreground: #ffffff; --link: #4493f8; --link-hover: #79c0ff;
  --user-turn: #162231; --user-turn-foreground: #e6edf3; --sidebar-accent: #161b22;
}

/* ==========================================================================
   5. Vercel — Geist 高对比纯黑白主色 + 独立 Geist 蓝链接
   ========================================================================== */
:root[data-palette='vercel'] {
  --background: #ffffff; --foreground: #171717; --card: #ffffff; --sidebar: #fafafa;
  --muted: #f5f5f5; --muted-foreground: #666666; --border: #eaeaea; --input: #a1a1a1;
  --primary: #171717; --primary-foreground: #ffffff; --link: #0070f3; --link-hover: #005ad1;
  --user-turn: #f4f4f5; --user-turn-foreground: #171717; --sidebar-accent: #efefef;
}
:root.dark[data-palette='vercel'] {
  --background: #0a0a0a; --foreground: #ededed; --card: #141414; --sidebar: #000000;
  --muted: #1a1a1a; --muted-foreground: #a1a1a1; --border: #262626; --input: #666666;
  --primary: #ededed; --primary-foreground: #0a0a0a; --link: #3291ff; --link-hover: #52a8ff;
  --user-turn: #1a1a1a; --user-turn-foreground: #ededed; --sidebar-accent: #171717;
}

/* ==========================================================================
   6. Catppuccin — Latte (亮) & Mocha (暗) 柔和开发者配色
   ========================================================================== */
:root[data-palette='catppuccin'] {
  --background: #eff1f5; --foreground: #4c4f69; --card: #f8f9fc; --sidebar: #e6e9ef;
  --muted: #e6e9ef; --muted-foreground: #6c6f85; --border: #ccd0da; --input: #9ca0b0;
  --primary: #8839ef; --primary-foreground: #ffffff; --link: #1e66f5; --link-hover: #1554d1;
  --user-turn: #e6e9f2; --user-turn-foreground: #4c4f69; --sidebar-accent: #dce0e8;
}
:root.dark[data-palette='catppuccin'] {
  --background: #1e1e2e; --foreground: #cdd6f4; --card: #262639; --sidebar: #181825;
  --muted: #29293e; --muted-foreground: #a6adc8; --border: #313244; --input: #6c7086;
  --primary: #cba6f7; --primary-foreground: #181825; --link: #89b4fa; --link-hover: #b4befe;
  --user-turn: #2b2b40; --user-turn-foreground: #cdd6f4; --sidebar-accent: #262638;
}

/* ==========================================================================
   7. Tokyo Night — Day (亮) & Night (暗) 蓝紫极客配色
   ========================================================================== */
:root[data-palette='tokyo-night'] {
  --background: #e6e7ed; --foreground: #343b58; --card: #f0f1f5; --sidebar: #dcdee6;
  --muted: #d8dae3; --muted-foreground: #565f89; --border: #c4c8da; --input: #8990b3;
  --primary: #2e7de9; --primary-foreground: #ffffff; --link: #2e7de9; --link-hover: #1f66c8;
  --user-turn: #dadde8; --user-turn-foreground: #343b58; --sidebar-accent: #cfd3e0;
}
:root.dark[data-palette='tokyo-night'] {
  --background: #1a1b26; --foreground: #c0caf5; --card: #222436; --sidebar: #16161e;
  --muted: #24283b; --muted-foreground: #828bb8; --border: #2f334d; --input: #565f89;
  --primary: #7aa2f7; --primary-foreground: #16161e; --link: #7dcfff; --link-hover: #a9dfff;
  --user-turn: #25293e; --user-turn-foreground: #c0caf5; --sidebar-accent: #232638;
}

/* ==========================================================================
   8. Nord — Snow Storm (亮) & Polar Night (暗) 北极冷岩配色
   ========================================================================== */
:root[data-palette='nord'] {
  --background: #eceff4; --foreground: #2e3440; --card: #f6f8fb; --sidebar: #e5e9f0;
  --muted: #e5e9f0; --muted-foreground: #4c566a; --border: #d8dee9; --input: #8f9bb0;
  --primary: #5e81ac; --primary-foreground: #ffffff; --link: #5e81ac; --link-hover: #4c6c94;
  --user-turn: #e1e6f0; --user-turn-foreground: #2e3440; --sidebar-accent: #d8dee9;
}
:root.dark[data-palette='nord'] {
  --background: #2e3440; --foreground: #eceff4; --card: #353c4a; --sidebar: #242933;
  --muted: #3b4252; --muted-foreground: #b8c2d4; --border: #434c5e; --input: #76849e;
  --primary: #88c0d0; --primary-foreground: #242933; --link: #81a1c1; --link-hover: #8fbcbb;
  --user-turn: #3b4252; --user-turn-foreground: #eceff4; --sidebar-accent: #333a47;
}

/* 非默认调色盘的派生角色自动对齐（免去每套主题重复写 20 个同值变量） */
:root[data-palette]:not([data-palette='default']) {
  --card-foreground: var(--foreground);
  --popover: var(--card);
  --popover-foreground: var(--foreground);
  --field: var(--muted);
  --secondary: var(--muted);
  --secondary-foreground: var(--foreground);
  --accent: var(--muted);
  --accent-foreground: var(--foreground);
  --ring: var(--link);
  --sidebar-foreground: var(--foreground);
  --sidebar-border: var(--border);
  --sidebar-accent-foreground: var(--foreground);
  --sidebar-primary: var(--primary);
  --sidebar-primary-foreground: var(--primary-foreground);
  --sidebar-ring: var(--ring);
}
```

---

## 三、联动代码块语法高亮（Shiki 主题配对表）

如果页面中渲染 Markdown 代码块（如使用 `shiki` / `streamdown`），切换上述 UI 调色盘时应同步联动代码块的亮/暗语法主题，彻底消除“暖黄纸面配刺眼冷白代码块”的割裂感：

| `palette` ID | 推荐亮色 Shiki 主题 | 推荐暗色 Shiki 主题 |
|---|---|---|
| `default` | `github-light` | `github-dark-default` |
| `paper` | `vitesse-light` | `vitesse-dark` |
| `linear` | `min-light` | `vesper` |
| `github` | `github-light` | `github-dark` |
| `vercel` | `min-light` | `vesper` |
| `catppuccin` | `catppuccin-latte` | `catppuccin-mocha` |
| `tokyo-night` | `tokyo-night`（或 `github-light`） | `tokyo-night` |
| `nord` | `nord`（或 `min-light`） | `nord` |
