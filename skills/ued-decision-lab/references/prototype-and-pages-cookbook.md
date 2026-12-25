# UED 决策原型骨架与 GitHub Pages 上线速查手册

本参考文件提供 `ued-decision-lab` 技能在落地单文件可交互原型（`index.html`）与定稿后发布 GitHub Pages 时的标准工程骨架。

---

## 一、四章零重复导航骨架（推荐标准布局）

顶部固定一条 46px 深色评审导航壳（与下方被演示的浅色/深色产品界面形成清晰视觉区分，右上角可放真实演示样本切换器，如 `小改动 2 文件 / 大改动 6 文件`）：

1. **`① 竞品实拍与场景归因`**：网格卡片展示 `assets/` 真实截图（点击全屏灯箱放大），每张卡固定三行药丸标签：
   - `<span class="why-pill scene">人家场景</span>` 底层卖什么、有无 Git/沙箱前提；
   - `<span class="why-pill">怎么排版与巧思</span>` 核心区域怎么拆、交互巧思在哪；
   - `<span class="why-pill fit">对我们启示</span>` 借哪一点、避开哪一个包袱。
2. **`② 架构对比与淘汰推导`**：顶部放淘汰步进切换按钮（`① ❌ 现状初版` → `② ❌ 路线 C` → `③ ⚖️ 路线 B` → `④ ✅ 路线 A`），紧贴**三列诊断条**（`人家为什么这么做` / `我们为什么不选或选` / `现场试一下`），下方渲染同源真实数据的可交互界面。
3. **`③ 一张表拍板`**：一屏横向对比表（场景 / 最大优点 / 为什么选或不选 / 改造成本）+ 底部待拍板的 1～2 个收敛问题。
4. **`④ 最终决策定稿（带标注）`**：**去掉多方案切换器**，只渲染唯一胜出方案的完整交互闭环，两侧挂载 `Before → After`（为什么这样设计 & 为什么不那样设计）标注卡片与动态 SVG 折线箭头。

---

## 二、动态 SVG 折线箭头标注（精准连结理由卡片与真实 DOM）

使用三栏 Grid（`grid-template-columns: 210px minmax(0, 1fr) 235px`）包裹中间的 `.final-frame`，顶层叠加 `pointer-events: none` 的全画布 `<svg id="final-svg">`，在切换 Tab、滚动、点击或 `resize` 时调用 `requestAnimationFrame(drawFinalArrows)` 实时连线：

```javascript
function drawFinalArrows() {
  const canvas = document.getElementById('final-canvas');
  const svg = document.getElementById('final-svg');
  if (!canvas || !svg || !state.showAnno) return;
  const cRect = canvas.getBoundingClientRect();
  if (cRect.width < 800) { svg.innerHTML = ''; return; } // 窄屏自动隐藏引线防遮挡

  const defs = `<defs>
    <marker id="arr-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#2563eb" />
    </marker>
    <marker id="arr-hi" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#1d4ed8" />
    </marker>
  </defs>`;

  const paths = [];
  const connect = (notes, side) => {
    notes.forEach((n, idx) => {
      const noteEl = document.querySelector(`.anno-note[data-id="${n.id}"]`);
      const tgtEl = document.querySelector(n.target);
      if (!noteEl || !tgtEl) return;
      const nr = noteEl.getBoundingClientRect();
      const tr = tgtEl.getBoundingClientRect();
      if (tr.width === 0 || tr.height === 0) return;

      const x1 = (side === 'left' ? nr.right : nr.left) - cRect.left;
      const y1 = nr.top + nr.height / 2 - cRect.top;
      const x2 = (side === 'left' ? tr.left : tr.right) - cRect.left;
      const y2 = Math.max(cRect.top + 22, Math.min(cRect.bottom - 22, tr.top + Math.min(tr.height * 0.45, 38))) - cRect.top;
      const midX = side === 'left' ? x1 + 10 + (idx % 2) * 8 : x1 - 10 - (idx % 2) * 8;

      const hi = state.focusId === n.id;
      const stroke = hi ? '#1d4ed8' : '#2563eb';
      const sw = hi ? '2.4' : '1.5';
      const op = state.focusId && !hi ? '0.32' : '0.88';
      const marker = hi ? 'url(#arr-hi)' : 'url(#arr-blue)';
      const d = `M ${x1} ${y1} L ${midX} ${y1} L ${midX} ${y2} L ${x2} ${y2}`;

      paths.push(`<circle cx="${x1}" cy="${y1}" r="3" fill="${stroke}" opacity="${op}" />`);
      paths.push(`<path d="${d}" fill="none" stroke="${stroke}" stroke-width="${sw}" stroke-linejoin="round" opacity="${op}" marker-end="${marker}" />`);
    });
  };

  connect(FINAL_NOTES.left, 'left');
  connect(FINAL_NOTES.right, 'right');
  svg.setAttribute('viewBox', `0 0 ${cRect.width} ${cRect.height}`);
  svg.innerHTML = defs + paths.join('');
}
```

### 标注卡片文案模板（正反同答）

- **标题**：`<序号> <一句话设计决定>`（如：`① 对话区只留轻量文件卡，砍掉完整代码块`）
- **说明**：`为什么这样设计：<解决什么痛点/闭合什么动作>；为什么不那样：<初版或某竞品做法会造成什么重复、污染或断链>。`

---

## 三、定稿确认后发布 GitHub Pages 标准流程（Windows PowerShell）

> **前提**：用户已确认原型定稿，且明确同意创建对应的 **Public** 仓库（已核验目录无任何密钥、内网敏感信息或闭源业务代码）。

### 1. 准备 `.nojekyll` 并推送到独立公开小仓库

```powershell
$protoDir = "<原型绝对目录>"
$repoName = "<github用户名>/<原型仓名，如 xx-ued-lab>"

Set-Location $protoDir
if (-not (Test-Path ".nojekyll")) { New-Item -ItemType File -Path ".nojekyll" -Force | Out-Null }

git init -b main
git add .
git commit -m "feat: 初始化 UED 竞品归因与最终决策交互原型"

gh repo create $repoName --public --source=. --remote=origin --push
```

### 2. 开启 GitHub Pages（`main` 分支根目录）

```powershell
gh api "repos/$repoName/pages" -X POST -f "source[branch]=main" -f "source[path]=/"
```

### 3. 轮询/延时验活（首页与全部图片直链必须 `HTTP 200`）

GitHub Pages 首次构建通常需要 15～30 秒。等待构建完成后逐个核验首页及 `assets/` 图片，**严禁把尚在 `404` 的链接直接甩给用户**：

```powershell
$baseUrl = "https://<github用户名>.github.io/<原型仓名>"
$urls = @("$baseUrl/") + (Get-ChildItem "$protoDir\assets" -File | ForEach-Object { "$baseUrl/assets/$($_.Name)" })

foreach ($u in $urls) {
  $resp = Invoke-WebRequest -Uri $u -Method Head -UseBasicParsing -TimeoutSec 15
  Write-Host "$u -> HTTP $($resp.StatusCode)"
}
```

### 4. 后续定稿微调更新

后续用户在定稿链接上提出微调，先在本地修改并验证无误，经用户确认需要更新线上后，在原型目录执行 `git add . ; git commit -m "..." ; git push`，约 20 秒后再次校验线上 `HTTP 200` 即可。
