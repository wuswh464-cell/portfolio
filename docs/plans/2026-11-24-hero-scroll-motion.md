# 首页滚动动效升级（两步走）Implementation Plan

> **For agentic workers:** 执行本计划时逐任务实现；任务用复选框（`- [ ]`）跟踪。本计划未获用户确认前**不得执行**。**第一步完成并验收后，才做第二步。**

**Goal:** 分两步把作品集首页升级为苹果式「滚动驱动」体验——第一步 A+D 打底（滚动变量、hero 渐隐渐出、分级入场、章节遮罩），第二步在底子上加 C 的「理念章节」（屏幕钉住、三句话随滚动原地依次浮现）。

**Architecture:** 一段 rAF 循环把滚动进度写进 CSS 变量（`--sy` 全局进度、`--hx` hero 离场进度、`--mx` 理念章节进度），滚动动效用 CSS `calc()` 绑定变量，JS 基本不直接改样式（唯一例外：理念章节的步骤指示 `data-step`）；入场动效沿用现有 `IntersectionObserver + .in` 机制分三档 + 错峰；遮罩用 `.section::before` 渐变；理念章节用 `300vh 容器 + sticky 100vh 内屏`。不引入任何库。

**Tech Stack:** 原生 HTML/CSS/JS（ES5 风格，与现有 `<script>` 一致）、Chrome DevTools MCP（验证）、Git + GitHub Pages（上线）。

**Spec:** 本计划同时充当规格。所有数值均锁死在下文；执行者不得自行改动。**S5 的三句文案为建议稿，执行第二步前必须由用户拍板。**

## Global Constraints

- 只改 `g:\Trae\portfolio-2026\index.html`，**不动 work.html**、不动任何资产图。
- 第一步不改任何文案、不移动任何版块位置、不改配色变量（`--bg:#0A0A0B`、`--accent:#C0432C` 等照用）；第二步只新增「理念章节」一个版块，插在 `.hero` 与 `#works` 之间，其余版块顺序不变。
- 不动现有 `.reveal` 的触发机制（IO + `.in`），只扩展 CSS 档位与 stagger。
- 不引第三方库；JS 保持现有 ES5 写法（`var`、`function`，无箭头函数）。
- 尊重 `prefers-reduced-motion`：开启时滚动驱动与 blur 全部禁用，理念章节静态竖排展示。
- 打印样式保持可用：进度条、遮罩、理念章节不得出现在打印版（沿用现有 `@media print` 隐藏清单）。
- 沿用现有变量命名习惯；新增元素 id/类只用本计划里出现的名字。

---

# 第一步：A + D（稳一点）

## 动效规格（执行时逐项照抄）

### S1 滚动变量（Task 1 产出）
- `--sy`：0–1，`scrollY / (document.documentElement.scrollHeight - window.innerHeight)`。
- `--hx`：0–1，hero 离场进度 = `clamp(scrollY / (heroH * 0.9), 0, 1)`；`heroH = .hero` 的 `offsetHeight`，页面加载与 `resize` 时重算。
- 更新方式：`requestAnimationFrame` 循环内读 `window.scrollY`，写 `document.documentElement.style.setProperty('--sy', …)`、`('--hx', …)`；`prefers-reduced-motion` 时不启动循环。
- 进度条：`<div id="scrollProg"></div>` 放在 `<body>` 开头（`site-head` 之前）。CSS：`position:fixed;top:0;left:0;width:100%;height:2px;background:var(--accent);transform-origin:0 50%;transform:scaleX(var(--sy,0));z-index:200;pointer-events:none`。

### S2 Hero 离场编排（Task 2，全部用 `--hx` 表达）
| 元素 | 属性 | 曲线（hx 区间 → 值区间） |
|---|---|---|
| `.hero-copy` | opacity | `0→0.6 : 1→0` |
| `.hero-copy` | translateY | `0→0.6 : 0→-56px` |
| `.hero-copy` | scale | `0→0.6 : 1→0.97` |
| `.hero-stage` | opacity | `0.25→1 : 1→0.22` |
| `.hero-stage` | translateY | `0.25→1 : 0→48px` |
| `.stage-bg` | translateY | `0→1 : 0→90px`（视差） |

- 写法：`opacity: calc(1 - var(--hx) * 1.667)`（1.667=1/0.6），位移 `transform: translateY(calc(var(--hx) * -56px))`，缩放 `transform: scale(calc(1 - var(--hx) * .03))`；`.hero-stage` 区间起点 0.25 若 `calc` 不支持 `max()`，简化从 0 起步，**但终态必须与表一致**。
- `.hero` 保持现有 grid 布局，不加 `position:sticky`。

### S3 入场分档（Task 3）
- 基础机制不变：`.reveal{opacity:0;transform:translateY(18px)}` + `.in` 回终态。
- 三档附加类（与 `.reveal` 同时挂）：
  - `.lg`（大标题）：初始 `filter:blur(10px);transform:translateY(26px)`，`.in` 后 `filter:none;transform:none`，时长 `1.2s`，缓动 `cubic-bezier(.16,.8,.24,1)`。
  - `.md`（卡片/图/系列块）：`transform:translateY(30px)`，时长 `1.05s`，缓动同现有 `cubic-bezier(.2,.7,.2,1)`。
  - `.sm`（小字）：只 `opacity`，无位移，时长 `0.9s`。
- 挂档清单（改 HTML class）：
  - `.lg`：`#works .sec-head`、`#patent .sec-head`、`#capabilities .sec-head`、`.series-top h3`、`.contact h2`、`.patent-lede`。
  - `.md`：`.work`、`.series`（整个 `<a>`）、`.patent-plate`、`.patent-foot`、`.cap`。
  - `.sm`：`.sec-head .en`、`.series-top .no`、`.series-top .en`、`.series-top p`、`figcaption`、`.contact-lines`、`footer`。
  - 其余现有 `.reveal` 保持默认档（18px/0.8s）不动。
- 错峰 stagger：仅对 `.works-grid`、`.series-grid`、`.patent-grid`、`.cap-grid` 内直接子 `.md`/`.work` 元素；IO 回调里同一批进入时按兄弟 index 设 `transition-delay = min(index*80, 320) + 'ms'`，只设一次。
- blur 只用于文字（`.lg` 全是文字元素），图片不用 blur。

### S4 章节遮罩与收尾（Task 4）
- `.section`（除 `.hero` 外）加：`position:relative`（若未设）与 `::before{content:"";position:absolute;top:0;left:0;right:0;height:140px;background:linear-gradient(180deg,var(--bg),transparent);pointer-events:none;z-index:1}`。
- 移动端（现有 `@media (max-width:900px)` 内）：hero 位移减半（`.hero-copy` -28px / `.hero-stage` 24px / `.stage-bg` 45px），其余不变。
- `@media (prefers-reduced-motion:reduce)`：新增 `#scrollProg{display:none}`；hero 三组 calc 属性全部 `opacity:1;transform:none`；`.lg` 直接 `filter:none`（现有 `.reveal` 覆盖行保留）。
- `@media print`：隐藏清单加 `#scrollProg` 与 `.section::before`。

## Review Focus（第一步，执行期最易踩的坑，逐项配核对）

1. **hero 离场区间错位**（`heroH` 取到 0 或含错误高度）：滚动到 hero 中段时 `--hx` 应在 0.4–0.7 之间——Task 5 实测三档滚动位置读值。
2. **blur 掉帧**（低端机）：确认 blur 只作用于文字元素——Task 3 完成后 grep 类清单。
3. **stagger 与一次性 unobserver 冲突**（delay 没生效或重复叠加）：同批卡片进入时应有 0/80/160ms 错峰——Task 5 用 getComputedStyle 读 delay。
4. **reduced-motion 仍被变量驱动**（动画残留）：模拟 prefers-reduced-motion 下 hero 滚动不变化——Task 4 完成后 evaluate 验证。
5. **进度条/遮罩污染打印版**：print 预览隐藏——Task 4 完成后 grep print 块。

---

### Task 1: 滚动驱动基础设施（--sy / --hx / 进度条）

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（进度条 CSS；`<body>` 开头加 `#scrollProg`；`<script>` 加 rAF 循环与 `heroH` 计算）

**Interfaces:**
- Produces: 根元素 CSS 变量 `--sy`、`--hx`（0–1，实时更新）；`#scrollProg` 元素；`heroH`（.hero offsetHeight，resize 重算）。后续任务只消费这些名字，不再重复定义。

- [ ] **Step 1: 加进度条元素与 CSS**：`<body>` 开头插入 `<div id="scrollProg"></div>`；按 S1 写 `#scrollProg` 样式（2px、`var(--accent)`、`scaleX(var(--sy,0))`、`z-index:200`）。
- [ ] **Step 2: 加 rAF 循环**：现有 `<script>` 内新增循环——`var heroH=0;` 计算函数（`heroH = document.querySelector('.hero').offsetHeight`，load 与 resize 时重算）；rAF 里 `setProperty('--sy', …)`、`setProperty('--hx', clamp(…))`；`matchMedia('(prefers-reduced-motion: reduce)').matches` 时不启动。
- [ ] **Step 3: 本地核对**：起 `python -m http.server 8099`（已有）→ Chrome DevTools MCP 打开 `http://127.0.0.1:8099/index.html`（page id 3，viewport `1440x900x1`），evaluate 读 `--sy`/`--hx`（页顶应为 0、滚动到 hero 底应为 ≈1），截图确认顶部 2px 朱红线随滚动生长；console 除 favicon 404 外无 error。
- [ ] **Step 4: Commit**：`git add index.html && git commit -m "feat: 首页滚动变量与进度条"`。

### Task 2: Hero 离场渐隐编排

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（`.hero-copy` / `.hero-stage` / `.stage-bg` 三组 calc 属性）

**Interfaces:**
- Consumes: Task 1 的 `--hx`。

- [ ] **Step 1: 写三组 calc 样式**：按 S2 表逐项写入 `.hero-copy`、`.hero-stage`、`.stage-bg`（与现有 transform/动画合并，视觉终态必须与表一致）。
- [ ] **Step 2: 本地核对**：DevTools MCP 在 0 / heroH×0.5 / heroH 三档滚动位置分别读 `--hx` 与 `.hero-copy` 的 computed opacity/transform；截图三张确认「文字先走、卡片慢半拍、背景最慢」的层次；console 无 error。
- [ ] **Step 3: Commit**：`git commit -m "feat: hero 离场渐隐渐出编排"`。

### Task 3: 入场动效分档 + 错峰

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（CSS 加 `.lg/.md/.sm` 三档；HTML 按挂档清单改 class；`<script>` IO 回调加 stagger）

**Interfaces:**
- Consumes: 现有 `.reveal`/`.in` 机制、现有 grid 容器类名（`.works-grid` 等）。
- Produces: 三档类 `.lg`、`.md`、`.sm` 与 stagger 行为，供 Task 5 核对。

- [ ] **Step 1: 写三档 CSS**：按 S3 数值写 `.reveal.lg` / `.reveal.md` / `.reveal.sm` 的初始与 `.in` 终态（含时长、缓动）。
- [ ] **Step 2: 按清单挂档**：按 S3 挂档清单逐个改 HTML class（如 `class="sec-head reveal lg"`）。改完 grep 确认：blur 只出现在文字元素类上。
- [ ] **Step 3: 加 stagger**：`<script>` IO 回调里，对进入元素若其父容器为四个 grid 之一，按兄弟 index 设置一次性 `transition-delay`（`min(index*80,320)`ms）。
- [ ] **Step 4: 本地核对**：DevTools MCP 滚动到 `#works`，evaluate 读 `.works-grid` 前三个子元素 computed `transition-delay`（应为 0/80/160ms 附近）与 `.sec-head h2` 的 filter（进入前 blur(10px)、进入后 none）；截图对比入前/入后；console 无 error。
- [ ] **Step 5: Commit**：`git commit -m "feat: 入场动效分档与错峰"`。

### Task 4: 章节遮罩 + reduced-motion / print / 移动端收尾

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（`.section::before`、`@media` 三个块扩充）

- [ ] **Step 1: 加章节遮罩**：按 S4 给 `.section`（除 `.hero`）加 `::before` 渐变（`var(--bg)` → transparent，140px，`z-index:1`；若 `.section` 未设 `position:relative` 则补上）。
- [ ] **Step 2: 扩充三个媒体块**：移动端位移减半；`prefers-reduced-motion` 加 `#scrollProg{display:none}`、hero 三组属性回终态、`.lg` 去 blur；`@media print` 隐藏清单加 `#scrollProg`、`.section::before`。
- [ ] **Step 3: 本地核对**：DevTools MCP 模拟 prefers-reduced-motion 滚动确认 hero 无变化、无进度条；grep print 块含 `#scrollProg` 与 `.section::before`；console 无 error。
- [ ] **Step 4: Commit**：`git commit -m "feat: 章节遮罩与动效降级收尾"`。

### Task 5: 第一步全站实测核对

- [ ] **Step 1: 滚动全流程截图**：DevTools MCP 依次截 5 张——首屏、hero 离场中段（--hx≈0.5）、`#works` 标题 blur 前、`#works` 网格进入后、`#patent` 区（遮罩交界）。
- [ ] **Step 2: 数据核对**：evaluate 逐项读值——页顶/hero底 `--sy`、三档 `--hx`、三档 stagger delay、`.lg` filter 前后；记录到核对清单。
- [ ] **Step 3: 回归**：首页所有链接仍可点（href 未动）、无 console error（除 favicon）、无版块错位；与改动前首页截图比对布局无漂移。
- [ ] **Step 4: 移动端视口**（可选但建议）：resize 到 `390x844` 截图确认 hero 位移减半、进度条正常、遮罩不遮内容。

### Task 6: 第一步上线与验证

- [ ] **Step 1: 提交推送**：`git add -A && git commit -m "feat: 首页滚动驱动动效（Apple 式渐隐渐出 + 分级入场 + 章节遮罩）"`；推送用 `git -c http.proxy=http://127.0.0.1:7890 push origin main`（直连曾失败，默认走代理）。
- [ ] **Step 2: Pages 构建**：`gh api repos/wuswh464-cell/portfolio/pages/builds/latest --jq .status` 轮询至 `built`。
- [ ] **Step 3: 线上核对**：curl 线上 index.html grep `scrollProg` 与 `--hx`；浏览器实开线上首页，evaluate 读 `--sy`/`--hx` 并滚动截图确认动效生效。

**第一步验收门槛：Task 5、6 全部通过，且用户线上看过效果点头后，才进入第二步。**

---

# 第二步：+ C 理念章节（在第一步的底子上加）

## S5 理念章节规格（执行前用户拍板三句文案）

- **位置**：`.hero` 之后、`#works` 之前，新增 `<section class="mantra" id="mantra">`。
- **结构**：
  ```html
  <section class="mantra" id="mantra">
    <div class="mantra-sticky">
      <div class="mantra-head"><span class="no">DESIGN BELIEF</span></div>
      <div class="mantra-stage">
        <div class="m-line"><b>01</b><p>先尊重约束。</p></div>
        <div class="m-line"><b>02</b><p>把约束翻译成结构与交互。</p></div>
        <div class="m-line"><b>03</b><p>让复杂的事情，用起来简单一点。</p></div>
      </div>
      <div class="mantra-prog"><i></i><i></i><i></i></div>
    </div>
  </section>
  ```
- **建议文案**（三句，与 hero「把约束翻译成产品」「让复杂的事情，用起来简单一点」首尾呼应）：
  1. `先尊重约束。`
  2. `把约束翻译成结构与交互。`
  3. `让复杂的事情，用起来简单一点。`
  ——**执行第二步前必须由用户确认或改稿。**
- **CSS**：
  - `.mantra`：`height:300vh;position:relative;border-top:1px solid var(--line);background:var(--bg)`。
  - `.mantra-sticky`：`position:sticky;top:0;height:100vh;display:grid;place-items:center;overflow:hidden`。
  - `.mantra-head .no`：仿现有 `.no`（accent 色、10px、letter-spacing .22em）。
  - `.m-line`：绝对定位居中（三条叠在同一位置）；`b` 号 accent 色、`p` 用 `clamp(30px,4vw,60px)`、字重 500、`max-width:16ch` 居中。
  - `.mantra-prog i`：三根 `24px×2px` 短线，未激活 `var(--line)` 色、激活 `var(--accent)`；激活由 `data-step` 控制。
- **进度变量 `--mx`**：0–1，`clamp((scrollY - sectionTop) / (sectionH - innerHeight), 0, 1)`；在第一步 Task 1 的 rAF 循环里一并更新（`sectionTop`/`sectionH` 与 `heroH` 一样在 load/resize 时重算，`sectionH` 取 `.mantra` 的 `offsetHeight`）。
- **三句编排**（滚动区间 200vh，每句窗口 1/3）：
  | 句 | --mx 窗口 | opacity 关键帧 | translateY |
  |---|---|---|---|
  | 01 | 0 → 0.333 | 前 40% 升到 1，最后 20% 降到 0 | 30px → 0 |
  | 02 | 0.333 → 0.667 | 同上（窗口内归一化） | 30px → 0 |
  | 03 | 0.667 → 1 | 前 40% 升到 1，**停留到 1 不消失** | 30px → 0 |
  - 实现：每句一个 `calc()` 分档公式（执行者按关键帧用 clamp 组合实现；不支持 `max()` 时用三档近似，关键帧值必须一致）。句 2 是理念的收尾，滚完整个章节时它仍清晰可见，再随章节整体滚走。
- **步骤指示**：唯一允许 JS 改样式的位置——rAF 里按 `--mx` 区间给 `.mantra-prog` 设 `data-step="0|1|2"`，CSS 用 `[data-step="0"] i:nth-child(1)` 等三行高亮。
- **移动端**（`@media (max-width:900px)` 内）：`.mantra{height:260vh}`，`.m-line p` 字号 clamp 下限 26px。
- **reduced-motion**：`.mantra{height:auto}`、`.mantra-sticky{position:static;height:auto;padding:clamp(72px,12vh,140px) 0}`，三句竖排静态全部显示、无指示器动画。
- **print**：`.mantra{display:none}` 加进现有 print 隐藏清单。

## Review Focus（第二步，在第一步之上新增的坑）

1. **三句叠放错位**（绝对定位基准没设对）：三句必须完全重叠于屏中央，切换时无跳动——Task 8 截图三态对比。
2. **句 3 收尾消失**（公式把句 3 也淡出）：滚动到章节底部时句 3 必须 opacity=1——Task 8 在 --mx=1 处读值。
3. **sticky 在移动端 Safari 兼容**（100vh 内屏跳动）：移动端视口截图确认钉住正常——Task 9/10 核对。
4. **reduced-motion 下三句挤在一起**：静态模式竖排间距正常可读——Task 9 核对。
5. **章节高度导致总滚动变长、进度条节奏改变**：`--sy` 分母自动包含新章节，进度条仍全页连续——Task 10 回归读值。

---

### Task 7: 理念章节结构与 --mx

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（`.hero` 与 `#works` 之间插入 `.mantra` HTML；加 `.mantra`/`.mantra-sticky`/`.mantra-head`/`.mantra-stage`/`.m-line`/`.mantra-prog` 结构 CSS；`<script>` rAF 加 `--mx` 计算与 `sectionTop/sectionH` 重算）

**Interfaces:**
- Consumes: Task 1 的 rAF 循环与 `heroH` 计算函数。
- Produces: `--mx`（0–1）；`.mantra` 结构；`data-step` 未接线（Task 8 做）。

- [ ] **Step 1: 插 HTML 与结构 CSS**：按 S5 插入 `.mantra` 结构（文案先用建议稿）；写 `.mantra`（300vh）、`.mantra-sticky`（sticky 100vh 居中）、`.m-line` 绝对定位叠放、`.mantra-prog i` 短线样式。
- [ ] **Step 2: rAF 加 --mx**：循环内按 S5 公式更新 `--mx`；load/resize 重算 `sectionTop`、`sectionH`（与 `heroH` 同函数）。
- [ ] **Step 3: 本地核对**：DevTools MCP 在三档位置（章节顶 / 中 / 底）evaluate 读 `--mx`（应 ≈0 / 0.5 / 1）；截图确认 sticky 钉住；console 无 error。
- [ ] **Step 4: Commit**：`git commit -m "feat: 理念章节结构与滚动变量 --mx"`。

### Task 8: 三句浮现编排 + 步骤指示

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（`.m-line` 三组 calc 公式；`<script>` rAF 里 `.mantra-prog` 的 `data-step`）

- [ ] **Step 1: 写三句编排公式**：按 S5 表给三条 `.m-line`（`:nth-child(1/2/3)`）写 opacity/translateY 的 calc 关键帧公式。
- [ ] **Step 2: 接 data-step**：rAF 里按 `--mx` 区间（0–0.333 / 0.333–0.667 / 0.667–1）设 `.mantra-prog` 的 `data-step`，CSS 补三行高亮规则。
- [ ] **Step 3: 本地核对**：三档 `--mx`（0.15 / 0.5 / 0.85）与 `--mx=1` 分别截图 + evaluate 读三句 computed opacity（0.15：句1≈1、句2/3≈0；0.5：句2≈1；0.85：句3≈1；1.0：句3=1 不消失）与 `data-step`（0/1/2）；console 无 error。
- [ ] **Step 4: Commit**：`git commit -m "feat: 理念章节三句滚动浮现"`。

### Task 9: 理念章节降级收尾（reduced-motion / 移动端 / print）

- [ ] **Step 1: 写降级样式**：按 S5 写移动端 260vh、reduced-motion 静态竖排、print 隐藏 `.mantra`。
- [ ] **Step 2: 本地核对**：reduced-motion 下章节为静态三句竖排、间距正常；移动端 `390x844` 截图 sticky 与字号正常；grep print 块含 `.mantra`；console 无 error。
- [ ] **Step 3: Commit**：`git commit -m "feat: 理念章节动效降级收尾"`。

### Task 10: 两步合并全站实测

- [ ] **Step 1: 全流程截图**：DevTools MCP 截 8 张——首屏 → hero 离场 → 理念章节三态（0.15/0.5/0.85）→ `#works` blur 前/后 → `#patent` 遮罩交界。
- [ ] **Step 2: 数据核对**：evaluate 读 `--sy`（含新章节的全页连续性）、三档 `--hx`、四档 `--mx`、三句 opacity、`data-step`；记录核对清单。
- [ ] **Step 3: 回归**：全页链接、console（除 favicon）、版块顺序（执白 SERIES 05 在纹山 SERIES 06 之前）、布局无漂移。
- [ ] **Step 4: 移动端**：`390x844` 全流程截 3 张（首屏 / 理念章节 / works）。

### Task 11: 第二步上线与验证

- [ ] **Step 1: 提交推送**：`git add -A && git commit -m "feat: 理念章节（DESIGN BELIEF 三句滚动浮现）"`；推送走代理 `git -c http.proxy=http://127.0.0.1:7890 push origin main`。
- [ ] **Step 2: Pages 构建**：`gh api repos/wuswh464-cell/portfolio/pages/builds/latest --jq .status` 轮询至 `built`。
- [ ] **Step 3: 线上核对**：curl 线上 index.html grep `mantra` 与 `--mx`；浏览器实开线上首页，滚动过理念章节，evaluate 读三句 opacity 与 `data-step`，截图确认效果。

---

**Self-review:** 两步接口清晰（第二步只消费第一步的 rAF/`--hx` 模式，新增 `--mx`/`data-step`）；S1–S5 数值全部锁死并有对应核对步骤；两步的 Review Focus 共 10 项全部落到各自任务的核对步骤；唯一待用户输入的是 S5 三句文案（已标注执行前拍板）；不触碰 work.html、不改既有文案与版块顺序。
