# 从组件用法到整页设计：B 端页面生成 Skill 体系建设

> [!NOTE]
> **HTML 生成联动说明（供下游生成项目总结 HTML 读取）**
> - **展示页基准地址（`SHOWCASE_BASE_URL`）**：线上 `https://tianyiliu1905.github.io/b-end`（本地开发预览默认 `http://127.0.0.1:5173`）。
> - **配图与代码源**：对应仓库 `git@github.com:tianyiliu1905/b-end.git`（已收录第一阶段 `mtd3-skill/`、第二阶段 `b-end-page/`、展示工程 `b-end-showcase/` 及 `docs/` 截图素材）。各章节末尾均附有对应的**配图位置与展示页跳转链接**。

---

## 0. 项目概览

- **项目定位**：围绕美团内部 MTD 组件库的 AI 生码质量优化，分两个阶段推进：第一阶段测试并完善组件级规范（`mtd3-skill`），解决“组件调不对、常报错、基础样式易走样”的问题；第二阶段在此基础上补齐页面骨架、可复用模块与交互反馈规则（`b-end-page` + `b-end-showcase`），解决“单个组件用对了，拼成整页依然结构松散、缺少联动”的问题。
- **我的角色**：
  - **第一阶段**：独立负责 21 个业务用例的多平台横向评测、问题归因、组件调用与基础视觉约束补充，并沉淀通用《设计规范 Skill 模板》。
  - **第二阶段**：项目核心负责人，主导三层知识架构、数据看板与列表页模块体系、跨模块联动契约、官方源码对齐的双层 Token 与蓝/黄双主题切换机制，以及可运行展示站 `b-end-showcase` 建设（与搭档协同完成表单页、详情页模块整理与公共模块对齐）。
- **核心入口（HTML 首屏跳转与配图）**：
  - 跳转链接：[打开 B-end 页面生成知识库首页](https://tianyiliu1905.github.io/b-end/) ｜ [查看生成实测案例（门店经营管理）](https://tianyiliu1905.github.io/b-end/showcase/store-operations)
  - 配图映射：`docs/showcase-redesign.png`（展示站首页全景）

---

## 一、 项目背景

随着团队内产品经理、运营和设计师越来越多地使用 AI 工具（NoCode、CatPaw、Cursor 等）直接生成 B 端页面，内部 MTD 组件库的生成效果与 Ant Design、shadcn 等开源体系相比存在明显差距：
- **组件调用与基础样式不稳定**：模型经常漏调 MTD 组件而手写原生 HTML、用 Emoji 代替图标、线型与面型图标混用，或在 `Tabs`、`Layout`、`Form` 等组件上写出错误属性与多余留白。
- **缺乏多组件组合与整页组织规则**：即便单个组件能正常渲染，模型面对一句话需求时，依然不清楚该选哪种页面结构、多个组件怎么组合成筛选区或表格工具栏、点击查询后哪些数据应该一起更新，生成后需要大量人工调整。

---

## 二、 项目目标

1. **先把组件用对，再把整页拼好**：在保证 MTD 组件调用准确、少报错的基础上，让文字、截图或存量代码需求生成的页面具备合理的布局结构、统一的视觉细节和真实的交互反馈，减少人工返工。
2. **沉淀可按需读取的设计知识库**：建立从“单组件用法 → 功能模块组合 → 整页布局装配”的完整规则，覆盖 B 端高频的 **4 类页面**（数据看板、列表页、表单页、详情页）及常用的 **AI 对话与审批区块**。
3. **适配实际开发环境与展示复用**：支持 React / Vue 双框架及工具蓝 / 美团黄两套主题，兼容 NoCode 平台脚手架与外卖 `@roo/roo` 存量项目；同时提供可运行的展示站 `b-end-showcase`，方便浏览效果与直接复制模块规格。

---

## 三、 两阶段推进脉络：从 `mtd3-skill` 到 `b-end-page` 增加了什么

整个项目不是一步跳到整页模板，而是按月逐步从底层组件测试修复推进到整页模块体系与展示站闭环：

| 时间 | 所属阶段 | 当月核心工作与产出 |
| :--- | :--- | :--- |
| **2026.03** | 第一阶段 · 横评定位 | 整理 21 个 PC 端真实业务页面用例，在 NoCode 与 CatPaw 环境下横向对比 MTD、Ant Design 和 shadcn 生成效果，区分组件库自身缺陷与 Skill 规则缺失。 |
| **2026.04** | 第一阶段 · 组件修复 | 补齐 React / Vue 组件清单与搭配说明，修复 `Tabs` 边距与空内容区占位等高频问题，加入禁 Emoji、`-o` 线性图标统一、官方基础色板与 5 步检查点流程，定稿 `mtd3-skill`（ID `1411`）；同时明确单组件规范无法覆盖整页布局与组合判断。 |
| **2026.06** | 第二阶段 · 分页建设 | 启动《B端通用设计规范工作规划》，确立 `L1 页面 → L2 模块 → L3 组件/Token` 三层结构；双线并行建设看板（代码工程实测与 `ChartCard` 统一外壳）、列表（6 套骨架与 `G-4` 表格变种分离）、表单与详情（承载容器优先 + 按需叠加）模块体系。 |
| **2026.07** | 第二阶段 · 合流精调 | 拉齐跨页面共用模块（顶导、侧导、两档筛选器 `G-3`、通用表格 `G-4`、共用 `FD1~3`），合流为单一 `b-end-page` Skill；完成 14 个业务场景评测与 AntD Skill 对比，将顶导+侧导抽离为 `General-Layout.tsx` 代码模板，并拆出独立的 `--card-padding(16px)` 与 `--gap-module(8px)` 5 级间距变量。 |
| **2026.08** | 第二阶段 · 源码对齐 | 整理《000 变量表》，逐项对齐 MTD 官方 `_base_color.scss` 源码重构“原子色板 + 语义变量”双层 `tokens.css` 与工具蓝 / 美团黄双主题同步切换；在展示站补齐 20+ 模块真实变体切换预览与 `G-6` 分类树模块。 |
| **2026.10 – 近期** | 发布与展示闭环 | 发布 `b-end-page`（V27 / ID `97696`）并补充外卖 `@roo/roo` 组件映射；后续补充跨模块行为契约（`page/module-contract.md`）、`Detail4` 审批流程与 `AI-1~3` 对话执行模块，完成 `b-end-showcase`（17 个页面模板、45 个模块目录、一键复制 Spec 及门店经营实测）双向同步。 |

### 1. 第一阶段：组件级 Skill 测试与修复（`mtd3-skill`）
初版 `mtd3-skill` 内容很精简，只有基本的组件查询方式和少量使用说明。为了摸清问题来源，先整理了 **21 个真实 PC 端业务页面用例**（涵盖 MEP、ONES、问题流、服务风险、人力盘点等不同复杂度的页面），在 NoCode 和 CatPaw 环境下用同一批详细描述横向对比 `MTD`、`Ant Design` 与 `shadcn`，把问题拆成组件自身缺陷和 Skill 规则缺失两类，逐步补充了以下限制：
- **补全组件清单与组合说明（`component_name.md`）**：梳理 React 与 Vue 组件全集和命名差异（例如 React 没有独立的 `Sidebar` 组件，明确侧边栏需用 `Container.Aside + Menu` 组合，避免模型手写原生导航；区分 `Announcement` 横条公告与浮动提示、`Radio` 与 `Radio.Button` 分段按钮的使用场景）。
- **修复高频组件问题与技术易错点（`precautions.md` + `styles/base.md`）**：针对测试中反复出现的 `Tabs` 顶部贴边、下划线宽度不对、以及 `tab-content` 为空时多出空白区域的问题，在不改动线上组件影响存量业务的前提下，在 Skill 中规定了固定样式写法（`paddingTop: 12, width: '100%'` 及隐藏空 `.mtd-prime-tabs-content`）；集中收录 `{ Row, Col }` 引入、`Form` 首层节点限制等常见报错点。
- **增加基础视觉限制与检查点流程（`SKILL.md` + `icon_name.md` + `styles/base.md`）**：将新建、修改、修错拆为带 `[ ]` 检查点的 5 步流程；补充图标清单与校验脚本，禁止使用 Emoji 充当图标、禁止同一区域混用线型（`-o`）与面型图标；加入官方基础色板、低阴影/无阴影原则及基础间距要求，并总结出“少样本冒烟 → 多样本找共性 → 少样本复验”的测试迭代流程。

### 2. 第二阶段相对第一阶段的核心增量（`mtd3-skill` vs `b-end-page`）
第一阶段有意保持轻量，只管“单个组件不犯错”。但在评测走查中可以看到，一旦用户输入变回日常的简短需求，单靠组件规则无法决定整页布局和模块搭配。第二阶段原样保留了 `mtd3-skill` 的查询脚本（`mtd-rag.js`、`icon.js`）和 5 份组件参考文档作为底层（`L3`），在此之上新增了以下能力：

| 对比维度 | 第一阶段：`mtd3-skill`（组件级，ID `1411`） | 第二阶段：`b-end-page` + `b-end-showcase`（整页与模块级，ID `97696`） |
| :--- | :--- | :--- |
| **知识层次** | 只有单组件层：组件名清单、API 查询、单组件注意事项与基础样式 `styles/base.md` | 扩展为三层：在原组件层（`L3`）之上，新增 **`L1` 四类页面装配逻辑（17 套方案）** 与 **`L2` 功能模块库（40+ 模块文件）** |
| **需求分流与读取方式** | 所有生码需求走同一套 5 步选组件流程 | 按**整页 / 模块 / 单组件问答** 3 级粒度分流；建立轻量选型索引（`index.json`、`INDEX-form-detail.md`、`INDEX-ai.md`），先选型再只读命中的模块文档，避免一次性塞入全部规范 |
| **导航外壳与图表基建** | 文字说明“用 `Container.Aside + Menu` 组合侧栏”，不含图表规范 | 顶导+侧导直接提供完整可复制的 **`General-Layout.tsx`** 代码模板；新增 **AntV G2 v5 图表基座**（`ChartCard` 统一卡片外壳 + `useG2Chart` 尺寸自适应） |
| **功能模块与边界划分** | 无跨组件模块定义，模型自行拼装筛选区、表格与表单 | 定义看板 `D-1~D-15`、工作台 `W-1~W-7`、通用 `G-1~G-6`、表单详情 `FD1~3 / Form1~9 / Detail1~4` 及 `AI-1~3` 模块；明确管理表（`G-4`）、可编辑表（`Form5`）、只读关联表（`FD3`）的选型边界 |
| **交互与跨模块联动** | 仅要求使用组件原生属性表达禁用、选中等单控件状态 | 新增 `interaction-patterns.md`、`module-contract.md` 与 `page-contract.md`，要求真筛选/真排序/真分页，并在 `Design Spec` 中明确数据源、状态归属与点击后的跨模块更新关系 |
| **样式、主题与视觉细则** | 单文件 `styles/base.md` 提供基础色值表、无阴影原则与 `24px/16px/8px` 粗粒度间距 | 升级为对齐 `_base_color.scss` 的**原子色板 + 语义变量**双层 `tokens.css`，拆出 **5 级间距变量**（区分模块外间距 `8px` 与卡片内边距 `16px`），支持**工具蓝 / 美团黄双主题联动切换**；补充大数字保持深色、单页状态标签不超过 3 种色相、同行卡片高度平衡、首屏模拟数据与空态覆盖等具体检查项 |
| **工程兼容与可视化载体** | 仅检查安装 MTD 依赖与引入样式 | 新增**存量项目风格扫描**、**NoCode 脚手架自动切 MTD**、**外卖 `@roo/roo` 组件映射表**；配套建成可运行的 **`b-end-showcase`** 展示站（支持预览页面模板、切换模块变体、一键复制模块 Design Spec） |

- **配图建议（HTML 两阶段演进区）**：学城《美团UI组件skill设计能力优化》中的三组件库横向测试矩阵图 / `Tabs` 修复对比图，衔接三层知识上移结构图。

---

## 四、 第二阶段核心挑战与解决方案

```mermaid
flowchart TD
    Input["用户输入: 文字 / 截图 / 存量代码"] --> Detect["前置判断: 粒度识别 + 存量项目扫描 + React/Vue 框架探测"]
    Detect -->|"NoCode 项目"| Init["切换为 MTD 脚手架模板"]
    Detect -->|"单组件用法或排错"| DirectRAG["直接调用 mtd-rag 查询组件 API"]
    Init --> Router["按页面类型查轻量索引 (只读取命中的模块文档)"]
    Detect -->|"整页或模块生成"| Router

    Router -->|"列表页 / 数据看板"| TrackA["index.json 选型 + L1 两步装配 -> 输出 Design Spec 并生成"]
    Router -->|"表单页 / 详情页"| TrackB["INDEX-form-detail.md + 先选承载容器再叠模块"]
    Router -->|"AI 功能区块"| TrackC["INDEX-ai.md (AI-1~AI-3 输入/回答/执行模块)"]

    TrackA --> CodeGen["结合 L2 模块代码骨架 + mtd-rag 真实 API + 双层 Token 生成代码"]
    TrackB --> CodeGen
    TrackC --> CodeGen
    CodeGen --> Check["结果核对: 构建检查 + 结构规则 + 视觉与交互联动自检"]
```

### 挑战 1：业务页面种类多且没有固定设计稿，如何归纳出通用又不僵化的结构？
- **难点**：B 端业务涵盖经营看数、商品人员管理、规则配置、单据审核等不同场景。如果按业务名称做死模板，换个业务就套不上；如果只给零散模块，看板、列表、表单、详情的信息组织方式又完全不同，模型很容易拼错骨架。
- **解决方案：用 `L1 → L2 → L3` 分层组织知识，四类页面统一采用「先定骨架或容器，再按需叠模块」的两步装配法**
  1. **看板页（4 种编排模式）**（[page-看板页装配逻辑.md](file:///Users/alix/Documents/b-end-page/references/L1-templates/page-看板页装配逻辑.md)）：按“图表还是表格为主、只读看数还是管理操作、数据页还是工作台入口”分为 `数据通览`、`AI 总结`、`筛选+表格`、`工作台` 四种模式，再从 `D-1~D-15` 图表卡和 `W-1~W-7` 工作台模块中按需挑选。除 `D-8` 堆叠进度条外，其余 12 类 G2 图表共用同一个 **[DashboardChartCard.md](file:///Users/alix/Documents/b-end-page/references/L2-modules/DashboardChartCard.md)（`ChartCard`）** 外壳，切换图表类型只需替换内部的 G2 `spec()`。
  2. **列表页（6 套页面骨架与 `G-4` 表格变种分离）**（[page-列表页装配逻辑.md](file:///Users/alix/Documents/b-end-page/references/L1-templates/page-列表页装配逻辑.md)）：早期规划曾把“图文列表、数据分析表、财务流水表”当成不同的页面模板，后来梳理发现它们只是表格列内容不同，页面结构是一样的。重构后改为按真正的页面骨架划分 6 种模式（`CRUD管理 / 左树右表(G-6) / 主从详情 / 泳道看板 / 时间轴 / 指标+明细`），而把所有管理表格统一收敛进 **[General4-data-table.md](file:///Users/alix/Documents/b-end-page/references/L2-modules/General4-data-table.md)（`G-4`）**（内置操作栏、分页器和可选切换 Tab）和 6 种列渲染预设，同时将看板与列表的筛选器合并为分简单/复杂两档的 `G-3`。
  3. **表单页与详情页（承载容器优先 + 公共模块复用）**（[page-表单页装配逻辑.md](file:///Users/alix/Documents/b-end-page/references/L1-templates/page-表单页装配逻辑.md) / [page-详情页装配逻辑.md](file:///Users/alix/Documents/b-end-page/references/L1-templates/page-详情页装配逻辑.md)）：不再按“录入型/配置型”硬分，第一步先根据字段数量和是否需要保留原页面上下文选承载容器（表单支持 `顺序落地页 / 步骤落地页 / 主从落地页 / 抽屉 / 1-5字段弹窗`；详情支持 `落地页 / 抽屉`），第二步扫描需求关键词叠加共用的 `FD1~FD3`、表单 `Form1~Form9`（含行内编辑表、公式/条件组配置、动态标签组）与详情 `Detail1~Detail4`，并明确了“外层全局侧边栏 + 内容白卡内左侧配置项列表”的双层导航拆解规则。
  4. **AI 对话与任务区块（`AI-1~AI-3`）**：针对页面内嵌 AI 助手的需求，不强行编造第五种整页模板，而是提供 `AI-1 输入区`、`AI-2 消息流式回答`、`AI-3 任务步骤与人工确认` 三个模块按需嵌入，由父页面统一管理会话与请求取消状态。
- **配图与展示站链接（HTML 挑战 1 展区）**：
  - 展示页直达：[L1 页面模板总览（17 个业务案例）](https://tianyiliu1905.github.io/b-end/templates) ｜ [数据通览看板](https://tianyiliu1905.github.io/b-end/dashboard/overview) ｜ [工作台看板](https://tianyiliu1905.github.io/b-end/dashboard/workbench) ｜ [左树右表列表](https://tianyiliu1905.github.io/b-end/list/tree) ｜ [主从配置表单](https://tianyiliu1905.github.io/b-end/form/step) ｜ [分步入驻表单](https://tianyiliu1905.github.io/b-end/form/stepper) ｜ [抽屉详情页](https://tianyiliu1905.github.io/b-end/detail/timeline)
  - 配图映射：`docs/catalog-repair/catalog.png`（8 大类 45 个模块目录）、`docs/ai-modules/catalog.png` & `docs/ai-modules/approval.png`（AI 模块与审批确认预览）

---

### 挑战 2：只写文字规范时模型容易改细节、猜错 API 或写出“假交互”，如何保证落地效果稳定？
- **难点**：如果先画设计稿再做识图转代码，中间容易丢失布局和间距细节；如果只写文字规范，模型即使选对了模块，也常会自行改动容器宽度、漏掉卡片内边距、凭记忆写错组件属性名，或者只画出筛选框却不绑定实际的列表刷新逻辑。
- **解决方案：先在代码工程里调好效果再提炼文档，固定结构直接给代码模板，配合实时 API 查询与具体视觉检查项**
  1. **在真实代码工程中验证并提炼规范**：在 `b-end-showcase` 等前端项目中直接用真实组件调好页面与 45 个模块预览，通过页面上的 `ModuleWrapper` 悬浮面板切换变体，并支持**一键复制包含布局、Token、色值和代码骨架的模块 Design Spec**，让展示效果与规范文档保持一致。
  2. **统一模块文档结构，高频固定外壳直接给代码文件**：
     - 每个 L2 模块文档（如 [Dashboard1-metric-cards.md](file:///Users/alix/Documents/b-end-page/references/L2-modules/Dashboard1-metric-cards.md)）固定写清五块内容：**ASCII 布局草图、JSON 样式参数、数据格式、使用限制与变体条件、MTD 代码示例与自查项**。
     - 对比测试中发现，顶部导航（`G-1`）和侧边栏（`G-2`）只靠文字描述很容易写歪，于是直接抽成写好的 React 代码文件 **[General-Layout.tsx](file:///Users/alix/Documents/b-end-page/references/L2-modules/General-Layout.tsx)**（内置常见无效图标替换清单与窄屏自动收起逻辑），生成时直接复制结构、只替换菜单数据。
  3. **强制查询真实组件 API，补充跨模块交互契约**：
     - 写组件代码前必须先运行 [mtd-rag.js](file:///Users/alix/Documents/b-end-page/mtd3/scripts/mtd-rag.js) 和 [icon.js](file:///Users/alix/Documents/b-end-page/mtd3/scripts/icon.js) 查询属性名与图标名（避免把 `Tooltip` 的 `message` 写成 `content`、把文字链接按钮漏写 `shape="text"`），并结合 [L3-notes](file:///Users/alix/Documents/b-end-page/references/L3-notes/README.md) 处理栅格等高、Tab 间距等特殊情况。
     - 在 `interaction-patterns.md`、`module-contract.md` 和 `page-contract.md` 中规定交互必须接通真实状态：例如点击查询要同步重置页码、更新表格行、结果总数和顶部汇总指标，避免只做静态界面外壳。
  4. **把模糊的视觉要求转成可逐条核对的具体数字（[SKILL.md](file:///Users/alix/Documents/b-end-page/SKILL.md) `§8` / `§9`）**：
     - **底色与卡片边界**：统一采用 `#F3F3F4` 浅灰页面背景配 `#FFFFFF` 白色卡片（`6px` 圆角），依靠灰白对比区分区块，不加边框和阴影（只有灰底泳道或折叠面板内部再嵌一层白卡时，才加 `1px` 浅描边，避免灰底套灰卡显脏）。
     - **用色克制**：指标卡里的大数字统一用深黑色 `--text-1`（`#111925`），不把大数字本身涂成红绿色，涨跌颜色只用在旁边的小胶囊标签上；整页状态标签（`Tag` / `Badge`）默认不超过 **3 种色相**，分类过多时用同色标签靠文字区分。
     - **版面平衡与数据饱满度**：同行并排卡片的内容高度比例控制在 `1:1.5` 以内，避免一侧大片留白；首屏表格至少填入 5~8 行贴近业务的模拟数据，同时保留 `<Empty>` 空状态与加载态支持。
- **配图与展示站链接（HTML 挑战 2 展区）**：
  - 展示页直达：[L2 模块库（切换变体 & 一键复制 Design Spec）](https://tianyiliu1905.github.io/b-end/modules) ｜ [G-4 数据表格详情与变体](https://tianyiliu1905.github.io/b-end/modules/G-4) ｜ [D-1 指标卡片组详情与变体](https://tianyiliu1905.github.io/b-end/modules/D-1)
  - 配图映射：`docs/widget-inspired-preview.png`（模块变体切换与复制 Spec 界面）、`docs/g4-toolbar-spacing.png`（`G-4` 表格工具栏与间距调整）、`docs/catalog-repair/G-6.png` & `docs/catalog-repair/W-7.png`

---

### 挑战 3：用户输入往往只有一句话，但完整规范有十几万字，怎么兼顾选型准确和上下文精简？
- **难点**：用户常输入“做个门店管理页”这类简短需求，没说筛选多复杂、用落地页还是抽屉；如果让模型盲猜容易选错结构，而如果把四类页面的几十份文档全部塞进上下文，又会浪费大量 Token 并造成不同页面的规则互相干扰。
- **解决方案：用轻量索引按需读取文档，通过 `Design Spec` 中间规格把选型依据显性化**
  1. **先查索引，只读命中的模块文档**：把选型入口拆成三份轻量索引：看板与列表查 [index.json](file:///Users/alix/Documents/b-end-page/references/L2-modules/index.json)，表单与详情查 [INDEX-form-detail.md](file:///Users/alix/Documents/b-end-page/references/INDEX-form-detail.md)，AI 区块查 `INDEX-ai.md`。模型先读索引确定页面模式和需要的几个模块，再只读取这几个模块的 `.md` 文件，不读取无关文档；遇到单纯问某个组件怎么用时，直接查 `mtd-rag` 返回结果。
  2. **用双格式 `Design Spec` 记录选型与假设**：
     - 对于组合方式较灵活的**列表页和数据看板**，生成代码前先输出一份 **Markdown + JSON 双格式的 `Design Spec`**（写清选了哪些模块与变体、使用哪 3 种状态色、ASCII 布局草图、数据源与交互联动关系）。早期版本曾在这里强制暂停等用户点确认，后续根据实际试用中“不要停下来干等用户”的反馈，在最新版中优化为写明选型依据与合理假设后直接生成可运行页面，让用户对着具体结果做增量微调，减少多余等待。
     - 对于结构更聚焦于承载容器的**表单页和详情页**，选定容器并装配模块后直接生成代码，并通过项目构建与类型检查验证结果。
- **配图与展示站链接（HTML 挑战 3 展区）**：
  - 展示页直达：[门店经营管理：从需求、Design Spec 到生成结果对照页](https://tianyiliu1905.github.io/b-end/showcase/store-operations) ｜ [门店经营管理独立运行页](https://tianyiliu1905.github.io/b-end/examples/store-operations)
  - 配图映射：`docs/embedded-example.png`（展示站内嵌的门店经营管理案例与 Design Spec 选型对照图）

---

### 挑战 4：如何同时兼容 React / Vue 双框架、工具蓝 / 美团黄两套主题，以及不同的存量项目环境？
- **难点**：团队内既有 React 项目也有 Vue 项目，两套 MTD 包在类名前缀、弹窗显隐属性、锚点吸顶写法上有很多细微差别；品牌上需要支持默认的**工具蓝**和**美团黄**两套主题，而美团黄（`#FFDD00`）明度很高，在白底或浅灰底上直接做标题文字或线性图标会看不清；此外还会遇到默认预装了 shadcn 的 NoCode 工程、已有自定义样式的存量仓库以及外卖业务的 `@roo/roo` 组件库。
- **解决方案：建立对齐官方源码的双层 Token 与双主题联动机制，补充框架差异表与存量适配流程**
  1. **对齐官方 `_base_color.scss` 的双层颜色变量与 5 级间距变量**（[style-profile.md](file:///Users/alix/Documents/b-end-page/references/style-profile.md) / [tokens.css](file:///Users/alix/Documents/b-end-page/references/theme-examples/tokens.css)）：
     - **原子色板 + 语义变量分层**：底层原子变量（`--blue-1~6`、`--yellow-1~7`、`--grey-1~10` 等）与 MTD 官方源码色板逐项对齐，业务代码不直接引用；上层语义变量（如 `--color-brand-primary`、`--color-primary-1~5` 按官方 hover / active / disabled / 浅底语义对应）通过 `var()` 引用底层色板。
     - **拆分模块外间距与卡片内边距**：将间距定为 5 个语义变量，把模块之间的外部间距 `--gap-module(8px)` 和卡片/单元格内部留白 `--card-padding(16px)` 拆开，既能让模块排布紧凑，又不会挤占卡片内部的阅读空间。
  2. **组件主题与业务变量同步切换，单独处理黄色可读性问题**（[theme-system.md](file:///Users/alix/Documents/b-end-page/references/theme-system.md)）：
     - 通过同一份主题配置同时切换「MTD 官方主题样式文件（`index.css` ↔ `theme-yellow.css`）」和「`html[data-theme='brand-yellow']` 语义变量覆盖」，避免组件变黄了而自定义卡片和图表还是蓝色。
     - 针对美团黄在浅底上做文字对比度不足的问题，单独拆出标题强调色 `--color-heading-accent`（黄色主题下自动改用橙色 `#FF7700`）和黄底/点缀配套文字色 `--color-accent-text`（采用官方深棕色 `--yellow-7: #7A3100`），保证切换主题后文字依然清晰可读。
  3. **多框架差异对照与存量项目适配**：
     - 在 [framework-guide.md](file:///Users/alix/Documents/b-end-page/references/framework-guide.md) 中整理 React（`mtd-prime-` 类名前缀、`Modal` 默认 `open=true`、`Anchor` 需放在页头容器外配合 `sticky`）与 Vue 的具体写法差异；
     - 遇到已有代码仓库时，先扫描并输出**存量风格快照**，优先复用原项目的 CSS 变量名、状态管理方式和已有导航栏，不推翻原有结构；遇到 **NoCode 平台项目**时先自动将默认脚手架切换为 MTD 模板；遇到**外卖业务项目**时按 [component-Roo组件清单.md](file:///Users/alix/Documents/b-end-page/references/L3-notes/component-Roo组件清单.md) 替换为 `@roo/roo` 组件（并利用 Roo 自带的 `Descriptions`、`PageHeader`、`DataPanel` 简化详情与指标卡代码）。
- **配图与展示站链接（HTML 挑战 4 展区）**：
  - 展示页直达：[L3 组件与双层 Token 页面（支持工具蓝 / 美团黄实时切换）](https://tianyiliu1905.github.io/b-end/tokens)
  - 配图映射：`docs/sidebar-theme.png`（侧边栏工具蓝与美团黄双主题切换效果）

---

## 五、 测试验证与规则迭代实例

两个阶段的规则都不是一次写完的，而是每次通过真实页面测试暴露问题，再定位应该改哪一层文档或代码（记录于学城评测文档、`SYNC-LOG.md` 与 [CHANGELOG.md](file:///Users/alix/Documents/b-end-page/references/CHANGELOG.md)）：

1. **与 `Ant-Design-Skill` 横向对比 → 把顶导侧导改成代码文件**：在 14 个业务场景评测（看板 3、表单 5、详情与列表 6）中对比发现，AntD 的顶部和侧边导航生成很稳定，而 MTD 只靠文字描述经常出现二级菜单缩进乱加 `margin` 或图标缺失，于是将顶导+侧导独立为 `General-Layout.tsx` 代码模板。
2. **门店经营管理端到端实测 → 补齐筛选与统计联动规则**：在 `StoreOperations`（指标+明细列表页）实测中，把“筛选输入草稿”和“点击查询后的生效条件”分开，明确查询动作需同时重置页码、过滤表格、更新总条数与上方汇总卡片，并验证了零结果空态、批量关注、CSV 导出、只读详情抽屉与双主题切换。
3. **表单与看板间距问题追溯 → 明确每一层只管自己的间距**：针对试用反馈中“外部留白偏大、收紧模块间距又导致卡片内拥挤、分割线多余”的问题，一方面把 `--gap-module(8px)` 和 `--card-padding(16px)` 拆开，另一方面明确表单页面外层、白色大卡片内部、分组区块之间的留白各自独立负责，不重复叠加。
4. **黄色主题切换排查 → 对齐官方 `_base_color.scss` 源码**：修复了早期 CSS 注释字符导致变量块解析失效、以及自定黄色变量与官方色板不一致的问题，将原子层与语义层命名全部对齐 MTD 官方源码，并在展示站逐一核对了 20 多个模块的变体切换渲染。

- **配图建议（HTML 测试与迭代区）**：
  - 学城《changelog和生成效果》中 TestX 流量录制配置表单与研发效能看板的 `mtd3 Baseline` vs `使用本 Skill 生成 + 对话追加二级侧导` 对比截图；
  - `docs/portfolio/preview.png` 或 `docs/embedded-example.png`（门店经营管理实测截图）。

---

## 六、 项目成果、当前边界与下一步计划

### 1. 已交付资产
- **两阶段递进的生成 Skill（均已发布至 FRIDAY Skillhub 并归档至同一代码仓库）**：
  - 第一阶段 **`mtd3-skill`（V8 / ID `1411`）**：解决 MTD 组件安装检查、API 与图标实时查询、高频报错与基础样式规范；
  - 第二阶段 **`b-end-page`（V27 基线及后续扩展 / ID `97696`）**：补齐 4 类页面共 **17 套装配方案**、**40+ 功能模块与 AI 交互区块**、**跨模块行为契约**、**双层官方对齐 Token 与蓝/黄双主题机制**，以及 React / Vue / NoCode / `@roo/roo` 适配规则。
- **可运行的设计知识载体 `b-end-showcase`**：收录 **17 个业务页面案例、8 大类 45 个模块目录**（支持悬浮查看模块标注、实时切换变体、一键复制 Design Spec）、组件与双层 Token 预览页，以及完成生产构建与交互核验的「门店经营管理」生成实测案例。

### 2. 设计收获与当前边界
- **设计工作的重心变化**：当生成工具能直接写出控件代码后，设计侧更有价值的产出是**把依赖个人临场经验的页面组织判断，整理成可复用、可核对的规则**：先帮模型判断用户任务，再划清相似模块（如三类不同用途的表格）的使用边界，最后规定点击后的联动反馈。固定的结构用代码模板和脚本管住，变化的业务需求留给模块组合与变体参数。
- **客观边界与下一步验证**：目前这套体系本质上仍是给大模型读取的上下文规则与代码参考，还没有独立的运行时校验器或自动 Schema 拦截器；单次案例实测跑通，也不直接等于大规模场景下的量化提效比例。下一步计划固定模型、输入与运行环境，对同一批业务任务分别使用组件级 `mtd3-skill` 和整页级 `b-end-page` 进行多轮重复生成，从**结构错误数、交互完成度、视觉修正项和人工调整耗时**四个维度做可复现的量化对比。
