---
name: design-md-frontend
description: 基于改良版 DESIGN.md 三件套（CSS 语义 Token 单一真源 + DESIGN.md 视觉与状态宪法 + AGENTS.md 强制触发钩子）构建或改造前端界面，同步约束 React/Tailwind 组件归属、派生状态、静默反馈与高颜值复杂组件（如 GitHub PR 级代码 Diff 审阅台）。用于新建前端设计规范、开发或改版 Web UI 组件、消除 AI 界面的“外挂拼贴感”与冗余 Loading 跳动。
---

# DESIGN.md 驱动的原生感前端体系与工程纪律

本技能解决 AI 写前端最顽固的三大痛点：

1. **外挂拼贴感**：无视宿主页面的色温、圆角、字号与边框层级，凭默认习惯硬写 `bg-blue-600`、`bg-slate-50`、`shadow-md` 和满屏彩色按钮，导致新组件跟原页面格格不入。
2. **过程噪音与布局跳动**：到处塞 `Loading...`、`Checking...` 临时提示横幅或禁用文案，后台一轮询界面就闪烁跳动。
3. **状态膨胀与过度防御**：镜像 `useState`、组件内直接 `fetch`、对上游类型已保证的数据层层写 `?? []` 与吞错 `try/catch`。

> **与 `ued-decision-lab` 的上下游配合**：
> - 布局怎么摆、竞品怎么拆、选哪种交互架构 → 先用 `ued-decision-lab` 在独立单页原型里推演定稿；
> - **进入真实前端仓库写组件，或给新项目搭视觉与前端工程底座** → **走本技能**。

---

## 第一步：先判断项目属于「搭底座」还是「融进去」

动手写任何前端代码前，先检查仓库中是否已有 `DESIGN.md`（如 `web/DESIGN.md` 或根目录 `DESIGN.md`）以及样式 Token 真源文件（如 `src/index.css`）：

- **场景 A（新项目 / 尚无 `DESIGN.md`）**：先搭好 **「改良版 `DESIGN.md` 三件套」**，再去写业务页面。可直接基于 [references/design-md-template.md](references/design-md-template.md) 落地。
- **场景 B（已有项目中新增或修改 UI）**：严格走下方 **「五步原生融合工作流」**，绝不跳步盲写。

---

## 核心理念：为什么要用「改良版 DESIGN.md 三件套」？

行业源头来自 Google Stitch 开源的 [`google-labs-code/design.md`](https://github.com/google-labs-code/design.md)（以及社区标杆集合库 [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md)）。但在真实支持亮暗模式或多主题切换的工程里，**严禁照搬原版“在 Markdown 里写死 `#HEX` 色号”的做法**，必须升级为职责解耦的三件套：

| 文件 | 唯一职责 | 严禁越界 |
|---|---|---|
| **`src/index.css`（Token 真源）** | 存放具体色值（light / dark / 多主题）、圆角基准 `--radius`、动效时长 `--motion` 的**唯一位置**。 | 业务组件和 `DESIGN.md` 都不抄具体色号，防止两处漂移或切暗色失效。 |
| **`DESIGN.md`（视觉与交互宪法）** | 规定产品气质、**状态与静默反馈规则（置顶）**、文案口径、语义 Token 角色映射表、字号/层级/动效与 Do / Don't。 | 只写角色名（如 `bg-card`、`text-muted-foreground`），不写 `#1A1C1E` 或 `blue-700`。 |
| **`AGENTS.md` / `CLAUDE.md`（强制钩子）** | 焊死路由指令：**“凡改动前端 UI、文案、样式或交互，动手前必先读取 `DESIGN.md` 与前端架构规范。”** | 光把 `DESIGN.md` 丢在目录里而不挂钩子，Agent 不会稳定读取。 |

需要从零初始化或从现成标杆网站提取这套体系时，阅读 [references/design-md-template.md](references/design-md-template.md)；需要直接复制经过对比度校准的 `oklch` 表面海拔阶梯与 8 套经典大厂多主题（默认冷石板蓝 / Paper / Linear / GitHub / Vercel / Catppuccin / Tokyo Night / Nord）`src/index.css` 真源文件时，阅读 [references/oklch-theme-tokens-cookbook.md](references/oklch-theme-tokens-cookbook.md)。

---

## 五步原生融合工作流（在既有项目中改 UI 必走）

### 1. 读宪法、锁语义 Token（零野生色板）

动手前先读项目的 `DESIGN.md` 与 `index.css`（或 Tailwind 主题定义）：

- **100% 使用宿主语义角色**：背景与表面只走 `bg-background`、`bg-card`、`bg-muted`、`bg-popover`、`bg-field`；文字只走 `text-foreground`、`text-muted-foreground`；边框与分隔线只走 `border-border`、`divide-border`、`border-input`、`ring-ring`；状态色复用宿主全局语义（如 `status-success`、`status-warning`、`destructive`）。
- **严禁硬编码原始色板**：除非在 `index.css` 中正式新增语义角色（且同时补齐亮/暗取值），否则业务组件内禁止出现 `bg-slate-100`、`text-blue-600`、`border-gray-200` 或内联 `#hex`。

### 2. 借壳相邻原生组件（不另造第二套容器）

写新面板、Tab、侧栏或卡片前，**必须先读取同页面相邻的 2～3 个原生组件源码**：

- **能扩展原生容器模型就绝不重画外壳**：例如要在右侧工作台增加新视图，优先扩展原有的 `Tabs / Panel` 数据结构（如补充 `pinned`、`badge` 字段），直接继承原有的顶栏高度（如 `h-9`）、图标尺寸（`size-3.5` / `size-4`）、内边距与激活底色。
- **对齐微观刻度**：检查相邻组件的圆角档位（面板级 `rounded-xl`、控件级 `rounded-lg`、紧凑行 `rounded-md`）与焦点环写法（`focus-visible:ring-2 focus-visible:ring-ring focus-visible:outline-none`），保持像素级一致。

### 3. 做减法立层级（消灭“AI 塑料感”的四条铁律）

- **单视图唯一主色**：一个视图内**最多只有一个核心主动作**使用品牌色 `bg-primary`。局部信息卡片、摘要条、工具栏**默认零彩色按钮**——优先把整行或整卡表头做成隐形可点击区（`hover:bg-muted/50` + 右侧轻量 `ChevronRight` 微箭头），拔掉多余的蓝色跳转按钮。
- **不嵌套卡片 & 浅色零阴影**：层级优先靠边框（`border-border/80`）和表面明度（`bg-muted/25`）区分；浅色模式下阴影应几乎不可见；卡片内部靠间距和极细分隔线（`divide-y divide-border/60`）分组，严禁“框套框”。
- **字号克制 + 数字等宽对齐**：界面默认 `text-sm`，次要信息与高密度工具区统一 `text-xs`，靠字重（`font-medium`）与明度（`foreground` vs `muted-foreground`）拉出层次，不靠放大字号。凡涉及行数、计数、金额、版本号，一律加 `font-mono tabular-nums` 右对齐。
- **内容是主角**：代码、正文、业务数据占据视觉中心；导航、工具栏、辅助标记退居背景。

### 4. 静默内部状态（内部过程 ≠ 用户状态）

新增任何状态提示、加载态或 `disabled` 提示前，先过四问漏斗：

1. **用户什么都不做，它自己过一会儿就会消失吗？**（如后台权限校验、预检、自动重连）→ **会，则不展示任何过程文案！** 按最终布局直接渲染，必要时仅让提交按钮暂不可点，严禁弹 `Checking...`、`Verifying...`、`Loading controls...` 横幅并在检查完后抽走导致布局跳动。
2. **检查结果需要用户采取行动吗？**（如未配密钥、无权限、请求失败）→ **需要，则在固定位置展示「发生了什么 + 下一步动作按钮」**（如 `Couldn't load changes. Try again.`），不暴露 HTTP 状态码、堆栈或内部枚举名（如 `syncing`、`rescheduling`）。
3. **是用户刚刚点击触发的动作吗？** → 在**被点击的按钮内部就地变化**（如 `Save` → `Saving…` 或刷新图标旋转），不在页面别处另弹提示。
4. **首屏加载 vs 后台刷新**：首屏加载用与最终布局同形状的**无文字骨架屏**（不用整页居中的 `Loading...` 文本）；后台轮询、切回窗口重验（refetch）期间**保留上一次结果**，绝不闪回骨架屏或空白加载态。

### 5. 严守前端架构与代码洁癖

- **按复用半径放文件**：单页面私有的 `components / hooks / lib / store` 留在 `src/pages/<page>/` 内；**出现第二个页面复用时**才上移到全局 `src/components/common/<kebab-case>/`。页面 `index.tsx` 只做编排。
- **状态最小且可派生**：渲染期能算出来的绝不存 `useState`，严禁把 `props` 镜像进 `state` 或在 `useEffect` 里回写 `state`；关联布尔标志（`loading / ready / error`）合并为单一状态对象或状态机。
- **请求只走 API 层 + 清理过度防御**：组件不直接裸调 `fetch`；删除上游类型和契约已经保证的多余兜底（无意义的 `?? []`、只包一层的恒等函数、静默吞错的 `try/catch`）；需要多个派生结果时在一次遍历中同时产出。

完整目录归属、TanStack Query 身份隔离、安全边界与 5 类劣化代码清理清单见 [references/frontend-architecture-rules.md](references/frontend-architecture-rules.md)。

---

## 高颜值复杂组件与配色实战食谱（按需加载）

- **校准级 `oklch` 色彩阶梯与 8 套大厂多主题 `index.css` 底座**：需要配置零阴影即可自然分层的 5 级表面亮度台阶、WCAG 对比度卡点（`--border` 与 `--input` 分离、`--primary` 主按钮与 `--link` 链接色分离）及 8 套开箱即用亮暗主题时，读取 [references/oklch-theme-tokens-cookbook.md](references/oklch-theme-tokens-cookbook.md)。
- **媲美原生 GitHub PR 的代码改动审阅台**：需要实现对话流零按钮轻量改动清单卡、单链目录自动合并文件树、`original + modified` 前后全文不断色语法高亮、`Unified / Split` 切换、`Viewed` 勾选自动折叠及行号批注回填输入框草稿时，读取 [references/github-grade-diff-recipe.md](references/github-grade-diff-recipe.md)。

---

## 交付前自检清单

- [ ] **零野生样式**：新增/修改组件中没有硬编码色板（`blue-*`、`slate-*`、`#hex`）和突兀粗阴影，亮色与暗色主题下对比度均正常（正文 ≥ 4.5:1，边界/焦点环 ≥ 3:1）。
- [ ] **零布局跳动**：后台检查与轮询刷新不会引起输入框、顶栏或列表上下跳动，没有暴露内部机制词。
- [ ] **无障碍与键盘闭环**：纯图标按钮具备 `aria-label`，截断长路径有 `title`，保留 `focus-visible` 焦点环，输入框 `Enter` 提交已排除输入法组合态（`!event.nativeEvent.isComposing`）。
- [ ] **静态与行为验证通过**：TypeScript 类型检查（`tsc --noEmit`）、Linter（如 `oxlint` / `eslint`）及关联组件测试零报错通过。
