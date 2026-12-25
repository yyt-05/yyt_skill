# 前端工程架构、状态收敛与代码洁癖规范（React + TypeScript + Tailwind）

本手册配套 `design-md-frontend` 主技能第 5 步，约束前端代码的目录归属、状态建模、API 边界与劣化代码清理，防止 UI 改漂亮了但底层状态写烂。

---

## 一、目录归属：按「复用半径」决定位置

下笔建文件前，只问一个问题：**“有几个页面会用到它？”**

| 使用范围 | 标准位置 | 规则 |
|---|---|---|
| **仅 1 个页面（及其子组件）** | `src/pages/<page>/{components,hooks,lib,store}` | 先留在页面内部；同一页面内复用多次仍留在页面内 |
| **2 个及以上独立页面** | `src/{components/common,hooks,lib,store,api,types}` | 出现**第二个页面**消费时再上移到全局 |
| **基础无业务原子组件** | `src/components/ui/`（如 shadcn/Radix） | **严禁向 `ui/` 基础组件里塞业务逻辑或接口请求** |

### 页面内部结构约定

```text
src/pages/<page>/
  index.tsx       # 路由入口：只做布局与子模块编排（超过 ~400-600 行必须按职责拆分）
  components/     # 页面专属 UI 组件（PascalCase.tsx）
  hooks/          # 页面专属状态、轮询、订阅与副作用（useXxx.ts）
  lib/            # 页面专属纯函数、树构建、格式化、数据转换（kebab-case.ts，纯逻辑好单测）
  store/          # 页面内跨多层共享状态
```

- **按领域合并纯工具，禁止“一个十行小函数建一个文件”**。
- **控制布尔 Props 膨胀**：同一个组件的布尔开关达到 **3 个**（如 `isCompact`、`isEmbedded`、`hideHeader`）时，改为显式 `variant` 枚举或拆成组合子组件。
- 跨目录导入统一走 `@/` 别名，不写 `../../../`；不建层层转发的 `barrel`（全量 `export *`）文件，避免循环依赖与打包膨胀。

---

## 二、状态与副作用：把状态视为复杂度的头号来源

### 1. 渲染期能派生的，绝不存 `useState`

```tsx
// ❌ 错误：把可派生的值存进 state 再用 useEffect 同步（多一次重渲染且易失步）
const [filtered, setFiltered] = useState<Item[]>([])
useEffect(() => {
  setFiltered(items.filter((i) => i.name.includes(query)))
}, [items, query])

// ✅ 正确：渲染期间直接派生（仅当计算实测昂贵或下游依赖引用稳定时才包 useMemo）
const filtered = items.filter((i) => i.name.toLowerCase().includes(query.trim().toLowerCase()))
const totalCount = filtered.length
```

### 2. 状态放置层级

| 状态作用范围 | 放置方式 |
|---|---|
| 单个组件内部（展开/折叠、临时输入草稿） | `useState` 或 `useReducer` |
| 相邻兄弟组件联动 | 提升到最近公共父组件 |
| 单页面深层多模块共享 | 页面级 Context 或 `pages/<page>/store` |
| 跨页面全局共享（主题、侧栏折叠、全局草稿仓） | `src/store`（如 Zustand / 外部订阅存储） |
| 需要支持刷新恢复、前进后退或复制链接分享 | **URL 参数（`useSearchParams`）** |

### 3. 合并关联布尔值 & 隔离外部同步

- 不要同时维护 `isLoading`、`isReady`、`hasError`、`isEmpty` 四个可能互相矛盾的布尔 `useState`，合并为一个判别联合状态（`status: 'loading' | 'ready' | 'error'`）或交由服务端状态库管理。
- **区分服务端状态与视图状态**：数据拉取、缓存失效、轮询放进 TanStack Query 或专属数据 Hook；当前选中的文件 key、目录折叠字典（`collapsedDirs`）、勾选已读字典（`viewedByKey`）留在视图组件。
- **多账号缓存隔离**：使用 TanStack Query 存储用户私有数据时，`queryKey` 必须以当前用户身份作用域开头（如 `['account', userScope, 'workspace-changes', id]`），防止切账号串数据；`queryKey` 中严禁放入明文 Token。
- `useEffect` **只用于与外部系统同步**（DOM 滚动定位、定时器、SSE/WebSocket、全局快捷键），并在 cleanup 中完整释放所有订阅与 `AbortController`。

---

## 三、API 数据边界与前端安全

- **页面和 UI 组件不直接发裸 `fetch`**：所有 HTTP 请求与流式连接统一封装在 `src/api/`。
- `api/` 层集中负责：鉴权头注入、`AbortSignal` 取消透传、`401` 跳登录、`403 / 404 / 5xx` 归一化为用户可读的语义错误。
- **并发与防竞态**：互不依赖的请求用 `Promise.all` 并行；切换会话 ID 或筛选条件时通过 `AbortSignal` 取消或丢弃旧响应，严禁慢返回的老请求覆盖新页面。
- **重型渲染器按需懒加载**：语法高亮器、富文本编辑器、图表库、Canvas/Diff 引擎（如 `@git-diff-view`、`shiki`、`monaco`）必须用 `React.lazy` + `<Suspense>` 拆出首屏主包。
- **安全底线**：渲染外部或模型产出的 Markdown / HTML 必须保留 sanitize，禁止对非受控输入使用 `dangerouslySetInnerHTML`；外链加 `rel="noopener noreferrer"` 并校验协议白名单。

---

## 四、代码质量与性能：五类劣化代码清理清单

动手修改一个文件前，顺手扫描该文件及其直接调用层；写出**“表达确定契约的代码”**，而不是层层叠防御补丁：

| 劣化类别 | 典型坏味道信号 | 标准处理方式 |
|---|---|---|
| **1. 过度防御** | 上游 TypeScript 类型与 API 解析边界已保证非空，渲染处仍到处写 `data?.list ?? []`、重复判空，或用空的 `try { ... } catch {}` 静默吞掉真实异常 | 在 API 边界一次性解析并收窄类型；组件内直接消费确定类型，删除掩盖 Bug 的吞错兜底 |
| **2. 结构性低效** | 对同一数组连跑三遍 `.filter().map()` + `.reduce()`；在循环体内部反复 `.toLowerCase()` 或正则编译 | 规范化提前到循环外做一次；需要同时产出“扁平列表 + 目录树 + 增删计数”时，**在一次循环中同时收集**（且保证纯函数内不修改外部闭包变量，兼容 React Compiler） |
| **3. 死代码与重复** | 未被引用的导出、注释掉的旧代码块、两处各写一套状态徽章映射、只调一次的透传包装函数 | 确认无引用后直接删除；同领域辅助逻辑抽到同目录 `lib/tree.ts` 等共享模块 |
| **4. 过度复杂** | 单个组件超过 500 行、JSX 三元表达式嵌套 3 层以上、Effect 链式触发 Effect | 将纯数据推导抽成独立纯函数（如 `deriveDiffWorkspace(repos)`），将侧栏、工具栏、单张文件卡拆为职责单一的同文件或同目录子组件 |
| **5. 无依据微优化** | 给简单字符串拼接或原生按钮点击到处套 `useMemo` / `useCallback` | 先保证数据流平直清晰；只有计算确实沉重（如解析大段 Unified Diff、构建千级节点树）或作为 Effect 依赖需要稳定引用时才加记忆化 |
