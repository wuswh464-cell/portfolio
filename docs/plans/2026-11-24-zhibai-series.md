# 「执白 ZHÍBAI」系列展板 ×6 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: 执行本计划时逐任务实现；任务用复选框（`- [ ]`）跟踪进度。本计划未获用户确认前**不得执行**。

**Goal:** 用已定稿的 B 版式（米色纸底 + 照片居中带细框 + 竖排行楷「执白」+ 产品文案 + 朱印编号 + 落款），把 6 张毛笔照片做成统一「执白」系列的 6 张竖版展板，并接入作品集网站。

**Architecture:** 单文件 HTML 模板（锁定 B 版式全部规格值），6 张照片 + 各自文案/编号以数据形式套入模板，经 Chrome 渲染截图导出 2000×3000 PNG；随后压缩为网站用 JPG（全图 + thumb），并新增 SERIES 06 区块与 work.html 项目数据。

**Tech Stack:** HTML/CSS（版式模板）、Chrome DevTools MCP（渲染截图）、Python + Pillow 12.2.0（压缩/缩略图）、Git + GitHub Pages（上线）。

**Spec:** 本计划同时充当规格。所有已锁定的设计决定（版式数值、文案、命名）均写死在下文；执行者不得自行改动。

## Global Constraints

- 产品定位：这是「产品设计」项目（用户设计了这支毛笔，朋友工厂量产），不是摄影作品；所有文案走产品视角，不走摄影意境。
- 产品名：「执白」，英文 `ZHÍBAI`（全大写，无重音符号的显示版为 `ZHIBAI`；样张内用 `ZHÍBAI`）。
- 作者落款：`董槟源 · 设计`（不是「摄」）。
- 编号：朱红方印内用汉字，顺序 壹、贰、叁、肆、伍、陆，对应照片 01–06。
- 照片来源（只读，不改动原件）：`D:\系统\桌面\作品集\作品编辑课\第四课\董槟源结课作业\董槟源结课作业N.png`（N=1–6）。
- 照片全部为 3:4 竖幅，与版式内照片框 780×1040（3:4）比例一致，`object-fit:cover` 不产生裁切。

## 版式规格（B 版 · 定稿，执行时逐项照抄）

- 画布：1000×1500（2:3），渲染 @2x 导出 2000×3000 PNG。
- 纸底：`#EAE0CC`；叠加极淡纸纹（SVG feTurbulence 噪点，opacity .3，`pointer-events:none`）。
- 照片：`width:780px;height:1040px`，水平居中，`top:96px`，`object-fit:cover`，阴影 `0 16px 40px rgba(40,32,18,.2)`；细边框 781×1041、`1px solid rgba(38,34,31,.12)`，位于照片同位置（offset 1px）。
- 顶部左：英文 `ZHÍBAI`，`top:60px;left:70px`，sans-serif，`15px`，`letter-spacing:.42em`，色 `#4a443c`。
- 顶部右：竖排大字「执白」，`top:70px;right:64px`，字体 `"STXingkai","华文行楷","KaiTi",serif`，`114px`，`font-weight:700`，`-webkit-text-stroke:.4px` 同字色，`letter-spacing:.02em`，色 `#26221F`；「执」字单独包 `<span class="t1">`，`transform:scaleX(1.18);transform-origin:left center`（拉开左右部件间距，用户已确认）。
- 底部左：产品文案（每张不同，见下表），`left:112px;bottom:86px`，楷体（`"Kaiti SC","STKaiti","KaiTi","SimSun","Songti SC",serif`），`30px`，`letter-spacing:.24em`，色 `#26221F`。
- 底部右：朱印 56×56、红底 `#B0322A`、白字楷体 `30px`、圆角 5px；旁竖排落款 `董槟源 · 设计`，楷体 `19px`、`letter-spacing:.2em`、色 `#4a443c`；整组 `right:74px;bottom:70px`，朱印与落款间距 24px。

## 6 张内容表（文案与编号唯一变量）

| # | 照片文件 | 文案 | 朱印 |
|---|---|---|---|
| 01 | 董槟源结课作业1.png（2763×3684，毛笔+字帖平铺） | 白为底，墨为用 | 壹 |
| 02 | 董槟源结课作业2.png（2920×3893，手执笔特写） | 握感，是设计的第一笔 | 贰 |
| 03 | 董槟源结课作业3.png（2636×3515，书写瞬间） | 计白当黑，落笔成章 | 叁 |
| 04 | 董槟源结课作业4.png（2456×3275，笔尖抵纸微距） | 兼毫聚锋，出墨有度 | 肆 |
| 05 | 董槟源结课作业5.png（2147×2863，毛笔+卷轴并置） | 素杆留痕，岁月为工 | 伍 |
| 06 | 董槟源结课作业6.png（2840×3787，毛笔悬挂） | 一绳一杆，收纳即陈列 | 陆 |

## 输出文件

- 交付 PNG（用户查看用，高清 2000×3000）：`g:\Trae\zhibai-01.png` … `zhibai-06.png`（临时文件，定稿后可移入网站目录）。
- 网站资产（进 git）：`g:\Trae\portfolio-2026\assets\zhibai-0N.jpg`（全图，q84，max width 1491）+ `zhibai-0N-thumb.jpg`（1100w，q80）。
- 网站页面：`g:\Trae\portfolio-2026\index.html`（SERIES 06 区块）、`g:\Trae\portfolio-2026\work.html`（zhibai 项目数据）。

## Review Focus（执行期最容易踩的坑，逐项配核对）

1. **照片主体被裁/被框线压住**：每张核对主体（笔尖、手、字迹）完整落在照片框内。
2. **「执」字 scaleX 未生效**（模板漏包 `.t1`）：核对「执」字左右部件已拉开。
3. **朱印汉字错位**（壹/贰/叁/肆/伍/陆 与照片序号不对应）：逐张核对。
4. **文案与照片错配**（文案顺序与上表不一致）：逐张核对。
5. **行楷字体回退**（环境无 STXingkai 时退回楷体）：核对「执白」笔画带行书笔意。

---

### Task 1: 搭 B 版模板

**Files:**
- Create: `C:\Users\wuswh\AppData\Local\Temp\moxiang-sample\template.html`（版式模板，照片/文案/编号用占位）
- Create: `C:\Users\wuswh\AppData\Local\Temp\moxiang-sample\s2.png`（复制作业2.png 用于模板验证）

**Interfaces:**
- Produces: 模板内数据变量约定——照片路径 `data-img`、文案 `data-cap`、朱印字 `data-no`（执行时经 JS 或直接改 HTML 注入）。

- [ ] **Step 1: 写模板**：按「版式规格」逐项写 template.html，标题含 `.t1`（执）+ `.t2`（白）拆分与 scaleX 规则。
- [ ] **Step 2: 渲染第 02 张**：导航 `http://127.0.0.1:8101/template.html`（viewport `1000x1500x2`），截图存 `G:\Trae\zhibai-02-B.png`。
- [ ] **Step 3: 核对**：Read 该 PNG，确认文案「握感，是设计的第一笔」、朱印「贰」、落款「董槟源 · 设计」、「执」字左右已拉开、照片主体完整。任一不符则回 Step 1 修正。

### Task 2: 渲染 6 张展板 PNG

**Files:**
- Create: `C:\Users\wuswh\AppData\Local\Temp\moxiang-sample\s1.png` … `s6.png`（复制 6 张照片）
- Modify: `template.html` → 拆成 6 份数据（或同一模板切换 `data-img/data-cap/data-no`）
- Output: `G:\Trae\zhibai-01.png` … `zhibai-06.png`（2000×3000）

**Interfaces:**
- Consumes: Task 1 的模板。
- Produces: 6 张 PNG，命名 `zhibai-0N.png`，N 与内容表严格对应。

- [ ] **Step 1: 复制照片**：6 张作业 PNG 复制为 `s1.png`–`s6.png`（顺序=内容表）。
- [ ] **Step 2: 逐张渲染截图**：按内容表注入文案与朱印字，每张 viewport `1000x1500x2` 截图，保存 `G:\Trae\zhibai-0N.png`。
- [ ] **Step 3: 核对数量与尺寸**：`python -c` 用 Pillow 确认 6 张均为 2000×3000。

### Task 3: 逐张核对

**Files:**
- 核对对象：`G:\Trae\zhibai-01.png` … `zhibai-06.png`

- [ ] **Step 1: 逐张 Read 核对**：每张核对四项——文案与内容表一致、朱印字正确、落款为「董槟源 · 设计」、照片主体完整无裁切/无压字。记录不符项。
- [ ] **Step 2: 修正不符项**：仅修模板数据后重渲染对应张，再核对通过。

### Task 4: 导出网站资产

**Files:**
- Create: `g:\Trae\portfolio-2026\assets\zhibai-0N.jpg` 与 `zhibai-0N-thumb.jpg`（N=1–6）

- [ ] **Step 1: 写压缩脚本**（临时目录）：Pillow 读取 6 张 PNG，输出全图 JPG（q84，max width 1491）+ thumb（1100w，q80）。
- [ ] **Step 2: 运行脚本并核对**：确认 12 个文件生成、大小合理（全图 ~150–300KB、thumb ~80–150KB 量级）。

### Task 5: index.html 新增 SERIES 06

**Files:**
- Modify: `g:\Trae\portfolio-2026\index.html`（在 SERIES 05 区块后新增区块；沿用 `.series`/`.series-grid` 结构，`series-lead` 首张全宽，其余 5 张 3 列网格）

- [ ] **Step 1: 写区块 HTML**：标题「执白 ZHÍBAI · 文房毛笔」，en「Calligraphy Brush · Designed by Dong Binyuan」，简介一句（草稿：「以白为器：素白笔杆把书法的留白延伸到器物之上，斑驳墨痕是岁月的手作。执白——一支把『计白当黑』握在手里的笔。」，执行时润色），6 张图带 srcset（1100w/1491w）与 `loading="lazy"`。
- [ ] **Step 2: 本地起服务核对**：`python -m http.server 8099`，浏览器打开首页，截图核对区块布局（首张全宽 + 其余 3 列）与图片加载。

### Task 6: work.html 新增 zhibai 项目

**Files:**
- Modify: `g:\Trae\portfolio-2026\work.html`（`projects` 对象新增 `zhibai`；`order` 数组追加 `'zhibai'`）

- [ ] **Step 1: 写 zhibai 数据**：`no:'06'`、`cat:'文房 / 毛笔 · 产品设计'`、`title:'执白 · 文房毛笔'`、`en:'ZHÍBAI · CALLIGRAPHY BRUSH'`、`img:'assets/zhibai-01.jpg'`、4 条 facts（设计者=董槟源、量产=合作工厂、材质=竹木杆·兼毫、编号=壹–陆）、`note`（按 01–06 阅读顺序）、quote（设计理念：「白与痕，是把『计白当黑』握进手里。」）、4 条 points、`boards` 6 张 `{src:'assets/zhibai-0N.jpg', cap:…}`。
- [ ] **Step 2: 核对**：打开 `work.html?p=zhibai`，确认 h1 一行内不断词、`CASE 06 / 06`、6 张图与 lightbox 正常。

### Task 7: 上线与验证

- [ ] **Step 1: 提交推送**：`git add -A` → 提交（`feat: 新增「执白 ZHÍBAI」文房毛笔系列（SERIES 06，6 张展板）`）→ `git push origin main`。
- [ ] **Step 2: Pages 构建**：`gh api repos/wuswh464-cell/portfolio/pages/builds/latest --jq .status` 轮询至 `built`。
- [ ] **Step 3: 线上核对**：`curl.exe` 线上 index.html 与 work.html，grep「执白」与 `zhibai-01.jpg`，确认上线。

---

**Self-review:** 内容表与版式规格的每个数值均已锁定；Task 3 覆盖 Review Focus 第 1/3/4 项，Task 1 Step 3 覆盖第 2/5 项；网站接入沿用「纹山」系列的既有模式（series-lead + srcset + lightbox），不引入新抽象。
