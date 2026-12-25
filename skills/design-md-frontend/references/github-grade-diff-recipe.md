# 高颜值组件配方：GitHub PR 级代码 Diff 与工作区审阅台

本食谱沉淀了一套经过实战打磨、视觉与交互媲美原生 GitHub Pull Request 的前端代码审阅实现方案。当产品需要在网页中展示 AI 代码改动、Git 工作区变更或 Markdown Diff 块时，直接按本配方分层落地，**避免手搓 `<pre>` 红绿表格导致的断色、丑陋与外挂拼贴感**。

---

## 一、为什么这套 PR Diff 既好看又跟宿主页面 100% 兼容？（三层架构）

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. 对话流 / 概览区：零按钮轻量改动清单卡 (ChangesSummaryDock)             │
│    • 绝不在聊天流里硬塞几百行红绿代码框（防双份刷屏、防挤压对话）          │
│    • 零蓝色突兀按钮：整条表头与每行文件直接可点 → 滑开右侧面板并精准滚到该卡 │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 2. 右侧审阅工作台外壳：借壳宿主 Tabs + 克制 Tailwind 工具栏 (DiffPanel)   │
│    • 左侧单链自动折叠文件树（src/components/ui 压成一行）+ M/A/D/R 色标   │
│    • 顶部工具栏：分支名 | +增 -删 (tabular-nums) | Wrap | Unified/Split  │
│    • 每张文件卡带 Viewed 勾选框：勾上自动折叠该卡片 + 树节点变淡 + 计进度 │
│    • 点代码行号 `+` 弹内联批注框 → 回车直接追加到聊天输入框草稿闭环修改    │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 3. 底层渲染内核 + 后端前后全文喂料 (@git-diff-view/react + Full Buffers)  │
│    • 后端对 ≤256KB 文件同时返回 original(旧全文) + modified(新全文) + patch│
│    • 前端优先用 generateDiffFile(original, modified) 全文语法树着色       │
│      → 跨多行注释/函数绝不断色、行内字符级高亮、支持点击展开隐藏上下文行！ │
│    • React.lazy 按需拆包 + 无 Canvas 环境（如 SSR / 单测 jsdom）自动降级   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 二、后端数据契约黄金准则：为什么要喂 `original + modified`？

如果后端只执行 `git diff` 返回几行 `patch` 切片，前端语法高亮器看不到文件头部的多行注释、字符串或函数签名，**跨块代码一定会语法断色**，且用户无法点击展开未修改的上下文行。

**标准做法**：后端对每个变更文件（单文件体积上限如 `256 KB` 以内，且非二进制文件）：
1. 同时填充 `original`（基线 commit 原文，新增文件为空串）、`modified`（当前工作区新全文，删除文件为空串）与 `patch`（统一 diff 文本，用于超长文件或纯文本降级）。
2. 会话/任务每轮执行结束时将上述结构存为快照，这样即使沙箱/容器已休眠，打开历史会话依然能秒开完整语法高亮的 PR Diff。

```ts
export type ChangedFilePayload = {
  path: string
  old_path?: string
  status: 'added' | 'modified' | 'deleted' | 'renamed'
  additions: number
  deletions: number
  binary?: boolean
  patch?: string
  original?: string // ≤256KB 时提供改前完整源码
  modified?: string // ≤256KB 时提供改后完整源码
}
```

---

## 三、核心层代码配方（零业务耦合，装包即用）

安装依赖：

```bash
pnpm add @git-diff-view/react @git-diff-view/file
```

### 1. 内核层：`GitDiffSurface.tsx`（全文优先 + Patch 兜底 + 行内批注插槽）

```tsx
import { useMemo, useState } from 'react'
import { DiffFile, DiffModeEnum, DiffView, SplitSide } from '@git-diff-view/react'
import { generateDiffFile } from '@git-diff-view/file'
import '@git-diff-view/react/styles/diff-view-pure.css'
import { cn } from '@/lib/utils'

export type DiffLineNoteHandler = (lineNumber: number, side: 'old' | 'new', note: string) => void

export type GitDiffSurfaceProps = {
  fileName: string
  oldFileName: string
  original?: string
  modified?: string
  normalizedHunk?: string
  lang: string
  theme: 'light' | 'dark'
  mode: 'unified' | 'split'
  wordWrap: boolean
  fontSize: number
  fallbackText: string
  onAddLineNote?: DiffLineNoteHandler
  className?: string
}

function LineNoteWidget({
  lineNumber,
  side,
  onSubmit,
  onClose,
}: {
  lineNumber: number
  side: 'old' | 'new'
  onSubmit: (note: string) => void
  onClose: () => void
}) {
  const [text, setText] = useState('')
  const canSubmit = text.trim().length > 0

  function submit() {
    const trimmed = text.trim()
    if (!trimmed) return
    onSubmit(trimmed)
    onClose()
  }

  return (
    <div className="flex flex-col gap-2 border-y border-border bg-muted/30 px-3 py-2 font-sans text-xs">
      <div className="flex items-center justify-between text-[11px] text-muted-foreground">
        <span>Comment on {side === 'old' ? 'original' : 'line'} {lineNumber}</span>
        <span>Enter to add · Esc to cancel</span>
      </div>
      <textarea
        autoFocus
        rows={2}
        value={text}
        onChange={(e) => setText(e.target.value)}
        onKeyDown={(e) => {
          if (e.nativeEvent.isComposing) return
          if (e.key === 'Escape') { e.preventDefault(); onClose(); return }
          if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); submit() }
        }}
        placeholder={`Add a note for line ${lineNumber}...`}
        className="w-full resize-none rounded-md border border-input bg-background px-2.5 py-1.5 text-xs text-foreground outline-none focus-visible:ring-2 focus-visible:ring-ring"
      />
      <div className="flex items-center justify-end gap-1.5">
        <button
          type="button"
          onClick={onClose}
          className="h-6 rounded-md px-2 text-xs text-muted-foreground hover:bg-muted hover:text-foreground"
        >
          Cancel
        </button>
        <button
          type="button"
          disabled={!canSubmit}
          onClick={submit}
          className="h-6 rounded-md bg-primary px-2.5 text-xs font-medium text-primary-foreground disabled:opacity-45"
        >
          Add to message
        </button>
      </div>
    </div>
  )
}

export function GitDiffSurface({
  fileName,
  oldFileName,
  original,
  modified,
  normalizedHunk,
  lang,
  theme,
  mode,
  wordWrap,
  fontSize,
  fallbackText,
  onAddLineNote,
  className,
}: GitDiffSurfaceProps) {
  const diffFile = useMemo(() => {
    try {
      let instance: DiffFile
      if (original !== undefined || modified !== undefined) {
        // 黄金路径：改前 + 改后完整文本对比，语法着色不断裂且支持展开折叠上下文
        instance = generateDiffFile(
          oldFileName || fileName,
          original ?? '',
          fileName,
          modified ?? '',
          lang,
          lang,
        )
      } else if (normalizedHunk) {
        // 兜底路径：大文件或纯 Unified Patch 文本
        instance = DiffFile.createInstance({
          oldFile: { fileName: oldFileName || fileName, fileLang: lang },
          newFile: { fileName, fileLang: lang },
          hunks: [normalizedHunk],
        })
      } else {
        return null
      }
      instance.initTheme(theme)
      instance.init()
      instance.buildSplitDiffLines()
      instance.buildUnifiedDiffLines()
      return instance
    } catch {
      return null
    }
  }, [fileName, lang, modified, normalizedHunk, oldFileName, original, theme])

  if (!diffFile) {
    return (
      <pre className={cn('overflow-auto p-4 font-mono text-xs leading-relaxed', className)}>
        <code>{fallbackText}</code>
      </pre>
    )
  }

  return (
    <div
      className={cn('min-h-0 min-w-0 overflow-auto bg-background text-foreground', className)}
      data-theme={theme}
    >
      <DiffView
        diffFile={diffFile}
        diffViewMode={mode === 'split' ? DiffModeEnum.SplitGitHub : DiffModeEnum.Unified}
        diffViewTheme={theme}
        diffViewHighlight
        diffViewWrap={wordWrap}
        diffViewFontSize={fontSize}
        diffViewAddWidget={Boolean(onAddLineNote)}
        renderWidgetLine={
          onAddLineNote
            ? ({ lineNumber, side, onClose }) => (
                <LineNoteWidget
                  lineNumber={lineNumber}
                  side={side === SplitSide.old ? 'old' : 'new'}
                  onSubmit={(note) =>
                    onAddLineNote(lineNumber, side === SplitSide.old ? 'old' : 'new', note)
                  }
                  onClose={onClose}
                />
              )
            : undefined
        }
      />
    </div>
  )
}
```

### 2. 懒加载与单测安全层：`GitDiffRenderer.tsx`

- 使用 `React.lazy(() => import('./GitDiffSurface'))` 将 `lowlight / highlight.js` 语法包隔离出首屏 Bundle。
- **测试环境无感降级**：`@git-diff-view` 测量字宽依赖 Canvas 2D；在 `jsdom` 单元测试或 SSR 环境下检测 `supportsCanvas2D() === false` 时直接退回语义化 `<pre><code>`，保证组件单测零 Mock 即可极速跑通。
- 对残缺的纯文本 patch（缺少 `--- a/`、`+++ b/` 或 `@@` hunk 头），先用 `ensureValidUnifiedHunk` 规范化补齐标准头再送入 `DiffFile.createInstance`，即可把同一渲染器复用到 Markdown 的 ```` ```diff ```` 代码块中。

---

## 四、让体验拉满的 4 个外层 UI 细节配方

### 1. 单链空目录自动合并（`buildCompactFileTree`）

像 GitHub PR 和 VS Code 一样，把只有唯一子目录的路径 `src` → `components` → `common` 自动折叠合并成单节点 `src/components/common`，避免侧栏目录树无意义地向右缩进五六层：

```ts
while (current.folders.size === 1 && current.files.length === 0) {
  const onlyChild = [...current.folders.values()][0]
  displayName = `${displayName}/${onlyChild.name}`
  current = onlyChild
}
```

每个文件节点左侧用固定宽度单字母色标表达状态（`M` 修改 `text-status-warning`、`A` 新增 `text-status-success`、`D` 删除 `text-destructive` + 文件名 `line-through`、`R` 重命名 `text-primary`），右侧用 `font-mono text-[10px] tabular-nums` 对齐 `+add / -del`。

### 2. `Viewed` 已读联动自动折叠

每张文件卡片右上角放一个原生轻量的 `Viewed` 复选框：
- 勾选 `Viewed` 时，**同步将该文件卡片设为折叠收起（`collapsed = true`）**，左侧目录树对应文件透明度降为 `opacity-65` 并把增删数字替换为绿色小对勾 `✓`，侧栏顶部实时跳动 `2/5 viewed` 进度。
- 从左侧目录树再次点击一个已被折叠的文件时，自动将其展开并 `scrollIntoView({ behavior: 'smooth', block: 'start' })`。

### 3. 对话流「零按钮」轻量改动清单卡（融入宿主聊天页的关键）

在 AI 对话流底部展示本轮代码改动摘要时，**严禁塞入完整 Diff 代码块或抢眼的蓝色主按钮**：

- **外框**：`rounded-xl border border-border/85 bg-card overflow-hidden`（无阴影、不套内层卡）。
- **表头整条可点**：`bg-muted/25 hover:bg-muted/55`，左侧摆 `FileDiff` 图标 + `2 files changed` + `+108 -1` + 低调灰底胶囊（分支名 & commit 数 `bg-muted/80`），最右侧仅放一个 hover 时轻微右移（`group-hover:translate-x-0.5`）的 `ChevronRight`。
- **文件列表**：`divide-y divide-border/60 border-t border-border/70`，每行是一整条 `<button>`（`M/A` 单字母 + `font-mono text-xs truncate` 路径 + 右侧 `tabular-nums` 增删行数），超过 10 个文件底部收拢为 `Show N more files`。点击任意一行，直接联动打开右侧审阅面板并滚到目标文件。

### 4. 行号批注一键塞回输入框草稿

点击任意代码行号旁 `+` 提交批注时，格式化为清晰的 Markdown 引用行直接追加进当前会话输入框的持久化草稿：

```ts
// 追加格式示例：- `src/auth/login.ts:L42` — 这里超时后需要释放连接锁
const line = `- \`${filePath}:${side === 'old' ? `old-L${lineNumber}` : `L${lineNumber}`}\` — ${note.trim()}`
```

用户在审完 3 个文件、点了 4 处行批注后，左下角输入框里已经自动攒好了结构化修改清单，直接回车就能让 Agent 精准返工。
