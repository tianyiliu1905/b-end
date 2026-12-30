# B-End Skill 同步日志

> 本文件记录数据通览页面（及其他看板页面）的排版修改点，每次修改后由 subagent 同步到 `~/.catpaw/skills/skills-market/b-end-page/` 对应文件。

---

## 待同步项

（暂无）

---

## 已同步项

### 2026-06-29 — G-1/G-2 导航全量同步

**同步文件清单：**

| 文件 | 变更摘要 |
|------|---------|
| `G1-topnav.md` | logo 24px、系统名 `var(--text-1)` 深黑、box-shadow 分隔、右侧操作区(bell-o+comment-o+avatar)、`--nav-width` 168→200px |
| `G1-topnav.mtd.md` | 全文重写：Vue→React TSX、@ss/mtd-react3 Icon、CSS Module 方案、硬编码色值、无 :deep() |
| `G2-sidebar.md` | 宽度 200px、box-shadow 分隔(无 border-right)、Menu 组件、折叠按钮右对齐+border-top、导航项更新为4看板+4列表 |
| `G2-sidebar.mtd.md` | 全文重写：React + Menu + inlineCollapsed、手动折叠button、CSS Module、完整 MtdLayout.tsx 代码 |
| `SKILL.md` | G-1/G-2 表格+关键点更新(logo 24px/200px/Menu/box-shadow/avatar) |
| `style-profile.md` | `--nav-width` 168→200px |

**差异对照（已全部修正）：**

| 差异点 | 旧值 | 新值 |
|--------|------|------|
| 顶栏分隔 | `border-bottom: 1px solid var(--divider)` | `box-shadow: 0 1px 4px 0 rgba(0,0,0,0.08)` |
| Logo 尺寸 | 28×28px | 24×24px |
| 系统名颜色 | `var(--color-brand-blue)` | `#1f2329` / `var(--text-1)` |
| 右侧操作区 | 搜索+通知+用户名文字 | bell-o + comment-o + 24px avatar 圆 |
| 侧栏宽度 | 168px | 200px |
| 侧栏分隔 | `border-right: 1px solid var(--divider)` | `box-shadow: 0px 2px 6px 0px rgba(0,0,0,0.08)` |
| 侧栏组件(MTD) | `<mtd-sidebar>` 原生折叠 | `<Menu>` + `inlineCollapsed` + 手动 button |
| 看板导航项 | 经营概览/目标管理等 | 数据通览/AI总结/筛选+表格/工作台 |
| 技术栈 | Vue3 `<script setup>` + scoped style | React TSX + CSS Module |

---

## 后续修改记录

（用户后续对数据通览页排版的修改点追加在这里）


---

## 外壳例外记录

### 2026-12-30 — GitHub Pages 子路径部署适配

- 变更：`vite.config.ts` 增加 `base: '/b-end/'`；`App.tsx` 的 `BrowserRouter` 按 `import.meta.env.BASE_URL` 设置 `basename`；`GeneratedExample.tsx` 的独立页链接与内嵌 iframe 改用 BASE_URL 前缀；`public/` 增加 `portfolio.html`、`portfolio.md`、`.nojekyll`；`package.json` 的 build 在构建后复制 `dist/index.html` → `dist/404.html`。
- 理由：展示站托管在 `https://tianyiliu1905.github.io/b-end/` 子路径，需要 `base`、路由 basename 与 SPA 回退；不涉及业务模块、变体、Token 或生成规范，因此不写入 `b-end-page` 知识库。
