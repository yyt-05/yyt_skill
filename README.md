# yyt_skill

这个仓库用于收集和维护可复用的 AI Agent Skills。

## Skills

当前共有 **4 个 Skill**：

| Skill | 功能介绍 | 适用场景 |
|---|---|---|
| [`solve-complex-tasks`](skills/solve-complex-tasks/SKILL.md) | 用证据驱动的方法处理复杂任务：识别未知项，选择观测工具，验证竞争假设，通过最小实验形成可落地决策。 | 复杂、陌生、跨系统或高不确定性任务，需要先调研、诊断和验证再给方案。 |
| [`review-code-systematically`](skills/review-code-systematically/SKILL.md) | 系统审查代码、提交或 PR，检查需求、正确性、依赖、失败恢复、安全、性能、兼容、测试和运行风险。 | Code Review、PR Review、重构审查，以及判断代码改动是否可以安全合并。 |
| [`ued-decision-lab`](skills/ued-decision-lab/SKILL.md) | 驱动界面与交互设计（UED）从竞品真实长相与架构巧思拆解、同源数据淘汰推导，收敛到带正反引线标注的唯一终版单页原型，并在定稿确认后脱敏发布至 GitHub Pages。 | 产品界面改版、布局与交互架构设计、UED 方案可视化评审及定稿后生成公网可交互链接。 |
| [`design-md-frontend`](skills/design-md-frontend/SKILL.md) | 基于改良版 `DESIGN.md` 三件套（含校准级 `oklch` 8 主题 `index.css` 真源 + 视觉与静默状态宪法 + `AGENTS.md` 强制钩子）构建或改造前端界面，同步约束组件归属、派生状态及高颜值组件配方（含 GitHub PR 级代码 Diff 审阅台）。 | 新建前端设计规范与多主题色板底座、在既有前端项目中新增或改版 UI 组件、消除 AI 界面“外挂拼贴感”与 Loading 跳动。 |

点击 Skill 名称即可查看对应的完整说明和使用方法。
