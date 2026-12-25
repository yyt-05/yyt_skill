# 改良版 DESIGN.md 标准模板与外部设计源接入指南

本手册用于给尚无视觉规范的前端项目快速搭起 **「`index.css` Token 真源 + `DESIGN.md` 视觉与状态宪法 + `AGENTS.md` 强制触发钩子」** 三件套。

---

## 一、如何快速确定初始视觉基线（3 种起手方式）

1. **已有现成页面 / 组件库（如 `shadcn/ui` + Tailwind）**：
   - 直接盘点现有 `src/index.css` 中的 CSS 变量，将其归纳为语义角色表写入下方 `DESIGN.md` 模板，重点补齐「状态与静默反馈」和「层级减法规则」。
2. **全新项目想对标一线产品质感**：
   - 参考 Google Stitch 规范 [`google-labs-code/design.md`](https://github.com/google-labs-code/design.md) 或从 [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md)（收录 Linear、Vercel、GitHub、Stripe、Notion、Cursor 等设计系统解析）挑选一套风格。
   - **关键转换动作**：把模板里的具体 `#HEX` 色值迁入 `src/index.css`（同时配齐 `:root` 亮色与 `.dark` 暗色），在 `DESIGN.md` 中**只保留语义角色名与使用规则**。若不想自己从头调色，可直接复制 [oklch-theme-tokens-cookbook.md](oklch-theme-tokens-cookbook.md) 中校准好的 `oklch` 默认阶梯与 8 套大厂多主题 `src/index.css` 模板。
3. **从任意参考网站一键提取 Token**：
   - 可使用开源提取器 [`dembrandt/dembrandt`](https://github.com/dembrandt/dembrandt) 抽取目标站点的色板、字号与圆角，再按上述“色值入 CSS、角色入 Markdown”拆分落盘。

---

## 二、第一步：在 `AGENTS.md` / `CLAUDE.md` 挂载强制触发钩子

光在仓库里放一份 `DESIGN.md`，Agent 往往想不起来去读。必须在仓库根目录 `AGENTS.md`（及 `CLAUDE.md`）中加入硬路由段落：

```markdown
## 前端界面与交互规范

凡改动前端（`web/` 或 `src/`）下的 UI、文案、样式或交互，**动手前必须先读取 [`DESIGN.md`](DESIGN.md)**：

- 严禁在组件中硬编码色值或原始色板（如 `blue-600`、`slate-100`），所有颜色必须使用 `src/index.css` 中的语义 Token。
- 后台权限、配置检查与轮询等内部过程不展示给用户，禁止在输入框、工具栏或提示卡中加入 `Checking…`、`Loading…` 等会导致布局跳动的过程文案。
```

---

## 三、第二步：可直接落地的 `DESIGN.md` 通用模板

将以下模板保存为 `DESIGN.md`（或 `web/DESIGN.md`），按项目实际语言（中文或英文界面）微调第 3 节文案约定即可：

```markdown
# 前端界面设计规范（DESIGN.md）

本文件规定前端界面的视觉气质、状态反馈、文案与组件边界。**所有改动 UI、文案、样式或交互的任务，动手前先读本文件。**

- **本文件**：界面应该长什么样、在什么时候开口说话、什么绝对不能做。
- **`src/index.css`**：设计 Token（颜色、圆角、阴影、动效时长）的**唯一具体取值来源**。本文件只写语义角色与规则，不抄具体色号，避免两处漂移或切暗色/换主题失效。

（结构参考 Google Stitch `DESIGN.md` 规范，并将最易被 AI 改坏的「状态与反馈」前置。）

## 1. 产品气质

- **内容是主角**：正文、数据、代码与核心工作区占据视觉重心；导航、工具栏、辅助标记退居背景。
- **安静**：界面只在用户需要知情或需要行动时开口；无事需用户处理时保持静止。
- **稳定**：同一位置的元素不因后台请求而突然插入、消失或跳动。首屏看到的骨架就是最终布局。
- **高密度但不拥挤**：依靠对齐、留白、字重与表面明度区分层级，而不是靠粗边框、大色块和重阴影。

## 2. 状态与反馈（核心铁律：内部状态 ≠ 用户状态）

系统后台的权限校验、资源预检、连接探测、静默轮询属于**内部过程**。**过程本身不展示给用户，只展示需要用户处理的结果。**

### 2.1 严禁出现的噪音

- 禁止在输入框上方、顶栏或按钮 `disabledReason` 中渲染 `Checking…`、`Verifying…`、`Validating…`、`Loading controls…`、`Syncing…`。
- 禁止渲染“检查进行中出现、检查通过后自动消失”的临时横幅或卡片。

### 2.2 场景处理对照表

| 场景 | ✅ 正确做法（Do） | ❌ 错误做法（Don't） |
|---|---|---|
| 后台检查进行中 | 按最终布局直接渲染；必要时仅让提交按钮暂不可点，不附解释文案 | 弹出 `Checking access...` 卡片，检查完再抽走导致布局跳动 |
| 结果需要用户行动 | 在固定位置显示结论 + 下一步按钮（如 `Set up API key`） | 回显内部状态枚举（`unconfigured`、`syncing`）或 HTTP 状态码 |
| 请求失败 | 说明发生了什么 + 提供重试动作（如 `Couldn't load data. Try again.`） | `Request failed (HTTP 502)` 或空白无反馈 |
| 首屏加载主内容 | 使用与最终内容同形状的**无文字骨架屏** | 整页居中一行 `Loading...` 文本 |
| 后台刷新 / 轮询 | 保持上一次已渲染的数据，静默替换增量 | 每次 refetch 都退回加载态或闪烁 spinner |
| 用户刚点击的操作 | 在**被点击的控件内就地反馈**（如 `Save` → `Saving…`） | 在页面其他位置另起常驻进度条 |
| 瞬时操作成功（复制/保存） | 使用轻量 Toast 短暂停留 | 插入常驻成功横幅挤占正文 |

## 3. 文案口径

- 面向结果与下一步动作，使用用户能理解的产品领域词，不暴露实现机制词（如 `SSE`、`chunk`、`cache`、`handler`、`payload`、`pagination`）。
- 按钮采用「动词 + 对象」（如 `Create project`、`Copy link`）；加载更多统一用轻量固定词（如 `Load more`）。
- 不写无信息量的安抚废话（如 `Please wait...`、`Hang tight!`、`Almost there...`）。

## 4. 颜色角色（只用语义 Token，禁写死色板）

所有颜色取自 `src/index.css` 语义变量。组件内禁止写死 `#hex` 或原始 Tailwind 色板（如 `blue-600`、`slate-100`、`emerald-500`）。

| 角色 | 语义 Token | 用途说明 |
|---|---|---|
| 页面与文本 | `background`、`foreground`、`muted-foreground` | 页面底色、主文本、次要/说明文本 |
| 容器表面 | `card`、`popover`、`muted`、`sidebar-*` | 卡片、下拉浮层、弱化分区背景、侧栏 |
| 输入书写面 | `field`（或 `background` + `border-input`） | 输入框与表单底色 |
| 品牌主色 | `primary`、`primary-foreground` | **全视图最多只有一个核心主操作使用品牌色** |
| 状态语义 | `status-success`、`status-warning`、`destructive` | 成功/新增、警告/修改、错误/删除/破坏性动作 |
| 代码与终端 | `code-surface`、`code-text` | 代码块与终端输出表面 |
| 边界与焦点 | `border`、`input`、`ring` | 分隔线、输入边界、`focus-visible` 焦点环 |

- 暗色模式完全由 CSS 变量切换驱动，除非极个别视觉特例，组件内不写 `dark:` 覆盖补丁。
- 颜色不单独传达状态，必须配合文字、字母标记（如 `M / A / D`）或图标。

## 5. 字体与排版

- 默认正文与控件使用 `text-sm`，次要信息、表头、紧凑工具栏统一 `text-xs`。
- **层级靠字重（`font-medium` / `font-semibold`）与明度（`foreground` / `muted-foreground`）区分，不靠放大字号。**
- 代码路径、行号、增删统计、耗时、金额与计数一律使用等宽数字对齐（`font-mono tabular-nums`）。

## 6. 层级、圆角与间距

- **不嵌套卡片**：外层已经是 `rounded-xl border bg-card` 时，内部用间距和细分隔线（`divide-y divide-border/60` 或 `border-t border-border/70`）分组，禁止卡片套卡片。
- **克制阴影**：层级优先靠边框与表面明度（如表头 `bg-muted/25`）区分；浅色模式下卡片默认不加阴影或仅用极微弱的 `shadow-2xs`。
- **三级圆角对齐**：大面板/浮层（`rounded-xl`）、常规卡片/输入框（`rounded-lg`）、内部紧凑按钮/标签行（`rounded-md` 或 `rounded`），同级控件圆角必须统一。
- **独立滚动隔离**：内部可滚动侧栏与面板加 `overscroll-contain`，避免滚到底时带动整页抖动。

## 7. 动效与可访问性

- 下拉菜单、Popover、Tab 切换瞬时响应或使用 `100ms~150ms` 线性/平滑过渡，不使用夸张的弹簧回弹（`bounce`）或大位移飞入。
- Hover 仅改变背景明度或文字对比度，不改变尺寸引发周围元素抖动。
- 所有纯图标按钮必须提供 `aria-label`；单行截断（`truncate`）的文件名或标题提供 `title`；保留键盘 `focus-visible:ring-2` 焦点环；输入框回车提交必须排除输入法组合状态（`if (event.nativeEvent.isComposing) return`）。
```
