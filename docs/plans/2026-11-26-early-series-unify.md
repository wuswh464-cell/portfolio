# [早期三作系列化统一] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: 执行本计划时按任务逐条推进。步骤用复选框（`- [ ]`）语法跟踪。用户确认本计划后才会执行。

**Goal:** 把首页前三个早期作品（Free Life 房车 / Baroll 洗衣机 / 早安·吐司机）从三列小卡片改造为与后四个项目一致的「SERIES」全宽系列块，并给详情页补齐与后期作品一致的图版字段。

**Architecture:** 复用现有 `.series` 组件与 CSS，不发明新组件。每个早期项目只有 2 张资产（竖版展板 poster + 横版渲染 slide），组成「1 展板 + 1 渲染」的 2 图系列块；详情页 projects 对象补 `note` 与 `boards[]`，走与 toco 相同的渲染路径，删除不再被引用的 `fig` 字段。全程不新增、不改动任何图片资产。

**Tech Stack:** 纯 HTML / CSS / 原生 JS（`index.html` + `work.html` 两个单文件），无构建、无依赖。

**Spec:** 用户口述需求（2026-11-26），无独立 spec 文档。要点：前三个早期作品在首页不抢眼、不像一个系列、要点进详情页才看到排版，与后期作品不融洽；前期作品允许保持「一张展板讲完」的体量，但展示形式必须与后期系列一致。

## Open Decisions（执行前需用户确认）

- **年份标注**：三个早期系列块的标签默认写 `SERIES 01 / 2025`（依据：首页专利区「申请日 2025.11.12」，早期作品时间线一致）。备选：不带年份（`SERIES 01`）。**Task 1 动手前先向用户确认此口径。**

## Global Constraints

- 只修改两个文件：`g:\Trae\portfolio-2026\index.html`、`g:\Trae\portfolio-2026\work.html`。不新增、不改名、不移动任何图片资产。
- 早期三个项目详情页仍只用现有 2 张图（poster + slide）；poster 含完整排版，**不得裁切**。
- 图注格式与 toco / wenshan 一致：`<figcaption><span>01</span>短名</figcaption>`。
- 首页编号连续：SERIES 01 / 02 / 03（早期三作）→ SERIES 04–07（现有四作）。详情页 `no` 字段（01–07）与 `order` 数组保持不变。
- 早期系列块的 `.en` 行**不加** plate 计数（如「· 4 Plates」），沿用现有英文名。
- 不动 Hero、mantra、专利、能力、联系方式等区块；`#works` 锚点与 sec-head（「01 项目与系列」）保留。
- 验证方式：静态站点无测试框架，用浏览器打开 `file:///g:/Trae/portfolio-2026/index.html` 与 `work.html?p=…` 逐项核对（桌面 ≥1280px 与移动 375px 各一遍）。

## Review Focus

1. slide 渲染图在 719/936 裁切下可能裁掉产品主体（toaster slide 原始比例 2.12 最危险）→ Task 1 的浏览器核对项逐块检查 fig02 画面；若裁坏，把对应 `.series[href*="p=…"]` 规则改为 `object-fit:contain` + `background:#0E0E0F`（letterbox 方案）并重新核对。
2. poster 竖版在移动端单列（`grid-template-columns:1fr`）下必须保持完整不裁切 → Task 3 移动端核对。
3. `.series-grid` hover 聚焦（同组其余降到 40%、当前放大 1.05）在新块上必须生效 → Task 1 核对。
4. 图片顺序出现动画（`html.seq`）依赖 JS 里的网格选择器，清理 works-grid 后不得报错 → Task 3 核对 console 无错误。
5. 详情页「完整图版」标题、note、放大灯箱、图版计数在 boards 补上后必须正常 → Task 2 核对。

## File Structure

- Modify: `g:\Trae\portfolio-2026\index.html`
  - 行 707–737：`.works-grid` 三个小卡片替换为三个 `.series` 块；
  - 行 386–391 附近（per-series CSS 规则区）：追加早期三作的图版裁切规则；
  - 行 307–331：删除 `.works-grid` / `.work` / `.work-media` / `.work-meta` CSS 全族；
  - 行 562、604、606–607：清理 `.works-grid` / `.work` 相关响应式与打印规则；
  - 行 1037、1069、1077：JS 中移除 `works-grid` 选择器引用。
- Modify: `g:\Trae\portfolio-2026\work.html`
  - `projects.rv` / `projects.baroll` / `projects.toaster` 三个对象：补 `note` 与 `boards[]`，删除不再被引用的 `fig` 字段。
- 无新建文件。

---

## Task 1: 首页三个早期作品改为 SERIES 系列块

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（行 707–737 区块替换 + per-series CSS 区追加）

**Interfaces:**
- Consumes: 现有 `.series` / `.series-top` / `.series-grid` / `figcaption` 结构与样式（照抄 toco 块模板）。
- Produces: 三个新 `.series` 块（`p=rv` / `p=baroll` / `p=toaster`），供 Task 3 的响应式与 JS 清理依赖。

- [ ] **Step 0: 确认年份口径**

向用户确认 Open Decisions 中的年份标注（默认 `SERIES 01 / 2025`）。未确认前按默认值写，并保留用户事后改口径的余地。

- [ ] **Step 1: 删除 `.works-grid` 三个 `.work` 卡片，替换为三个 `.series` 块**

删除 `index.html` 行 707–737 的整段 `.works-grid`，在原位置按顺序插入下面三个块（结构与 toco 块一致，仅替换文案与图片）：

```html
<a class="series reveal md" href="work.html?p=rv">
  <div class="series-top">
    <div class="main">
      <span class="no">SERIES 01 / 2025</span>
      <h3>Free Life 拖挂式可伸展房车</h3>
      <span class="en">Expandable Trailer</span>
      <p>收纳 3,800mm，展开 5,100mm。纵向拉伸扩展、顶部升降、驻车支撑——把居住与行驶两种状态叠进一个体积里。</p>
    </div>
    <span class="cue">查看系列 <i>→</i></span>
  </div>
  <div class="series-grid">
    <figure>
      <img src="assets/03-rv-1100.webp" srcset="assets/03-rv-1100.avif 1100w, assets/03-rv-1440.avif 1440w, assets/03-rv.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="Free Life 房车展板：双形态与内部空间" loading="lazy" decoding="async">
      <figcaption><span>01</span>展板 · 双形态与内部空间</figcaption>
    </figure>
    <figure>
      <img src="assets/03-rv-slide-1100.webp" srcset="assets/03-rv-slide-1100.avif 1100w, assets/03-rv-slide-1440.avif 1440w, assets/03-rv-slide.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="Free Life 房车产品渲染" loading="lazy" decoding="async">
      <figcaption><span>02</span>产品渲染 · 行驶 / 驻车态</figcaption>
    </figure>
  </div>
</a>

<a class="series reveal md" href="work.html?p=baroll">
  <div class="series-top">
    <div class="main">
      <span class="no">SERIES 02 / 2025</span>
      <h3>Baroll 便携滚珠洗衣机</h3>
      <span class="en">Portable Roller Washer</span>
      <p>宿舍、租房、差旅里洗小件。体积拆成两层，洗涤球可拆；滚珠代替搅拌，交互移出机身。</p>
    </div>
    <span class="cue">查看系列 <i>→</i></span>
  </div>
  <div class="series-grid">
    <figure>
      <img src="assets/01-baroll-1100.webp" srcset="assets/01-baroll-1100.avif 1100w, assets/01-baroll-1440.avif 1440w, assets/01-baroll.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="Baroll 洗衣机展板：三视图与分层拆解" loading="lazy" decoding="async">
      <figcaption><span>01</span>展板 · 三视图与分层拆解</figcaption>
    </figure>
    <figure>
      <img src="assets/01-baroll-slide-1100.webp" srcset="assets/01-baroll-slide-1100.avif 1100w, assets/01-baroll-slide-1440.avif 1440w, assets/01-baroll-slide.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="Baroll 洗衣机产品渲染" loading="lazy" decoding="async">
      <figcaption><span>02</span>产品渲染 · 机身与洗涤球</figcaption>
    </figure>
  </div>
</a>

<a class="series reveal md" href="work.html?p=toaster">
  <div class="series-top">
    <div class="main">
      <span class="no">SERIES 03 / 2025</span>
      <h3>早安 · 吐司机</h3>
      <span class="en">Perfect Breakfast Time</span>
      <p>上班上学前的八分钟。上下分体、按压出仓、抽屉式接屑盘，把操作压到三步，把安全做进造型。</p>
    </div>
    <span class="cue">查看系列 <i>→</i></span>
  </div>
  <div class="series-grid">
    <figure>
      <img src="assets/02-toaster-1100.webp" srcset="assets/02-toaster-1100.avif 1100w, assets/02-toaster-1440.avif 1440w, assets/02-toaster.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="早安吐司机展板：防烫结构与三视图" loading="lazy" decoding="async">
      <figcaption><span>01</span>展板 · 防烫结构与三视图</figcaption>
    </figure>
    <figure>
      <img src="assets/02-toaster-slide-1100.webp" srcset="assets/02-toaster-slide-1100.avif 1100w, assets/02-toaster-slide-1440.avif 1440w, assets/02-toaster-slide.avif 1600w" sizes="(max-width:900px) calc(100vw - 48px), 48vw" alt="早安吐司机产品渲染" loading="lazy" decoding="async">
      <figcaption><span>02</span>产品渲染 · 黑白撞色</figcaption>
    </figure>
  </div>
</a>
```

- [ ] **Step 2: 在 per-series CSS 规则区追加早期三作裁切规则**

在 `index.html` 的 `.series[href*="p=kuaidi"]` 相关规则附近追加：

```css
.series[href*="p=rv"] .series-grid img,
.series[href*="p=baroll"] .series-grid img,
.series[href*="p=toaster"] .series-grid img{
  aspect-ratio:719 / 936;object-fit:cover;object-position:center;
}
```

说明：poster 原生比例 1600/2084 ≈ 0.768，719/936 ≈ 0.768，几乎不裁切；slide 渲染图被居中裁切进同一画幅，保证两块图版等高对齐。

- [ ] **Step 3: 浏览器验证（桌面 ≥1280px）**

用浏览器打开 `file:///g:/Trae/portfolio-2026/index.html`，逐项核对：
- SERIES 01 / 02 / 03 标签、标题、en、描述、「查看系列 →」cue 显示正确；
- 每块 2 个 figure，poster（fig01）完整无裁切；
- **重点检查 fig02 slide 裁切后产品主体是否完整**（toaster 的 slide 原始比例 2.12，最容易被裁坏）。若裁坏：按 Review Focus 第 1 条改为 `object-fit:contain` + `background:#0E0E0F`，重新核对；
- hover 效果：fig 放大 1.05、同组其余降到 40%、cue 反色；
- 点击每个块能跳转到对应 `work.html?p=…`。

- [ ] **Step 4: Commit**

```bash
git -C g:/Trae/portfolio-2026 add index.html
git -C g:/Trae/portfolio-2026 commit -m "feat: 早期三作由小卡片升级为 SERIES 系列块"
```

---

## Task 2: 详情页三个早期项目补齐 boards 与 note

**Files:**
- Modify: `g:\Trae\portfolio-2026\work.html`（`projects.rv` / `projects.baroll` / `projects.toaster` 三个对象，约行 373–436）

**Interfaces:**
- Consumes: 现有渲染逻辑 `p.boards || [{src:p.poster, cap:p.fig}]`（行 685）与「完整图版」区块（行 343–345）。
- Produces: 三个对象的 `boards[]`（每项 `{src, cap}`）与 `note` 字段；`fig` 字段删除后无任何引用残留。

- [ ] **Step 1: rv 对象补 `note` 与 `boards`，删 `fig`**

在 `rv` 对象的 `points` 之后，用以下内容替换现有 `fig` 字段（`'图版含：行驶 / 驻车双形态 · 尺寸对比 · 内部空间 · 智能玻璃 · 床桌转换'`）：

```js
note:'一张展板讲完整个项目：行驶 / 驻车双形态、尺寸对比、内部空间与床桌转换。点击可放大。',
boards:[
  {src:'assets/03-rv.jpg', cap:'完整排版　行驶 / 驻车双形态 · 尺寸对比 · 内部空间 · 智能玻璃 · 床桌转换'},
  {src:'assets/03-rv-slide.jpg', cap:'产品渲染　收纳 3,800mm → 展开 5,100mm · 双形态外观'}
]
```

- [ ] **Step 2: baroll 对象补 `note` 与 `boards`，删 `fig`**

替换现有 `fig` 字段（`'图版含：产品渲染 · 三视图与形态推演 · 材质标注 · 分层拆解 · 使用步骤'`）：

```js
note:'一张展板讲完整个项目：产品渲染、三视图与形态推演、材质标注、分层拆解与使用步骤。点击可放大。',
boards:[
  {src:'assets/01-baroll.jpg', cap:'完整排版　三视图与形态推演 · 材质标注 · 分层拆解 · 使用步骤'},
  {src:'assets/01-baroll-slide.jpg', cap:'产品渲染　机身与可拆洗涤球'}
]
```

- [ ] **Step 3: toaster 对象补 `note` 与 `boards`，删 `fig`**

替换现有 `fig` 字段（`'图版含：产品渲染 · 细节特写 · 防烫结构 · 三视图与尺寸标注'`）：

```js
note:'一张展板讲完整个项目：产品渲染、细节特写、防烫结构与三视图尺寸。点击可放大。',
boards:[
  {src:'assets/02-toaster.jpg', cap:'完整排版　细节特写 · 防烫结构 · 三视图与尺寸标注'},
  {src:'assets/02-toaster-slide.jpg', cap:'产品渲染　黑白撞色 · 双槽组合'}
]
```

- [ ] **Step 4: 浏览器验证**

用浏览器分别打开 `file:///g:/Trae/portfolio-2026/work.html?p=rv`、`?p=baroll`、`?p=toaster`，逐项核对：
- 「完整图版」区块显示 2 张图（poster 在前、slide 在后），每张带图注；
- `note` 引导文案出现在图版区块标题下；
- 图版计数「01 / 02　点击放大」正确；
- 点击任意图版能打开放大灯箱并关闭；
- 页面其余部分（facts、quote、points）与改动前一致。

- [ ] **Step 5: Commit**

```bash
git -C g:/Trae/portfolio-2026 add work.html
git -C g:/Trae/portfolio-2026 commit -m "feat: 详情页为早期三作补齐图版 boards 与引导 note"
```

---

## Task 3: 清理 works-grid 残留并适配响应式

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（行 307–331、562、604、606–607、1037、1069、1077）

**Interfaces:**
- Consumes: Task 1 已完成的三个 `.series` 块（清理后它们仍是 `.series-grid` 的一员）。
- Produces: 文件中不再存在 `works-grid` / `.work` / `work-media` / `work-meta` 任何引用；`.cap-grid` 与图片顺序动画行为不变。

- [ ] **Step 1: 删除 `.works-grid` / `.work` CSS 全族**

删除 `index.html` 行 307–331（`.works-grid` 至 `.work-meta p` 整段规则）。

- [ ] **Step 2: 响应式规则去掉 works-grid**

行 562 `.works-grid,.cap-grid{grid-template-columns:1fr}` 改为 `.cap-grid{grid-template-columns:1fr}`。

- [ ] **Step 3: 打印规则去掉 .work**

行 604 `.work,.cap{border-color:#ddd;background:#fff}` 改为 `.cap{border-color:#ddd;background:#fff}`；行 606–607 删除 `html.seq .work-media img,` 这一行（保留 `html.seq .series-grid img` 那行）。

- [ ] **Step 4: JS 移除 works-grid 引用**

- 行 1037：`var batchClasses = ['works-grid','series-grid','patent-grid','cap-grid','mantra-lines'];` → `var batchClasses = ['series-grid','patent-grid','cap-grid','mantra-lines'];`
- 行 1069：`document.querySelectorAll('.works-grid, .series-grid')` → `document.querySelectorAll('.series-grid')`
- 行 1077：`e.target.closest('.works-grid, .series-grid')` → `e.target.closest('.series-grid')`

- [ ] **Step 5: 静态核对 + 浏览器验证**

- 用 Grep 核对 `index.html`：`works-grid`、`work-media`、`work-meta`、`.work`（注意排除 `work.html` 链接字样）均无残留；
- 浏览器桌面宽度打开首页：滚动进度条、reveal 入场、图片顺序出现动画正常，console 无报错；
- 浏览器 375px 移动宽度：早期三块变为单列堆叠，poster 完整无裁切，slide 裁切可接受；能力区（`.cap-grid`）在移动端单列正常。

- [ ] **Step 6: Commit**

```bash
git -C g:/Trae/portfolio-2026 add index.html
git -C g:/Trae/portfolio-2026 commit -m "refactor: 移除 works-grid 小卡片样式与脚本残留"
```

---

## Task 4: 全站走查与提交

**Files:**
- 无修改；核对 `index.html` 与 `work.html` 的整体效果。

- [ ] **Step 1: 桌面宽度全站走查**

浏览器打开首页，从头滚到作品区：SERIES 01 → 07 顺序、编号、年份标签、标题、图注全部正确；七个系列的块宽、图版画幅、hover 效果一致。

- [ ] **Step 2: 移动端（375px）走查**

早期三块单列堆叠、图版顺序正确；七个系列在移动端表现一致。

- [ ] **Step 3: 详情页七个项目逐个打开**

`?p=rv / baroll / toaster / toco / zhibai / wenshan / kuaidi`：前三个「完整图版」为 2 张带图注，后四个与改动前一致；「上一篇 / 下一篇」顺序为 01 → 07 连续。

- [ ] **Step 4: 确认年份口径已与用户对齐**

若 Step 0 的默认口径（2025）被用户更改，回改三个块标签并重新走查 Step 1。

- [ ] **Step 5: 确认工作区干净**

```bash
git -C g:/Trae/portfolio-2026 status --short
```

Expected: 无未提交改动（或仅剩本计划文档本身）。
