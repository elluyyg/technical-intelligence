# TIC Memo 发布格式专项整改报告

- 报告日期：2026-11-23（Asia/Shanghai）
- 整改对象：`https://edmond.qzz.io/m/bNMHhPpCNCPFom8YZ5R4XN`（TIC 2026-11-23 日报）
- 最终结论：**通过**

---

## 一、结论摘要

| 验收项目 | 通过标准 | 结果 | 实测证据 |
|---|---|---|---|
| 标签数量 | 全文只有一个标签 | ✅ | 页面 Tags (1)；服务端 `tags=['技术情报/2026/11/23']` |
| 标签内容 | 与日报日期对应的技术情报标签 | ✅ | `#技术情报/2026/11/23` |
| 章节标题 | 正常显示，不产生多余标签 | ✅ | `h1=0`、`strong=47`；无 `#` 标题语法 |
| 表格展示 | Memo 页面显示真正的表格 | ✅ | 页面 `table=1`（原版 0） |
| 表格数据 | 表头、行、列完整正确 | ✅ | 表头 4 列、数据 6 行、每行 4 个 `td` |
| 日报模板 | 已固化修复规则 | ✅ | `tic_daily_render_v3.py` + `tic_memo_format.py` |
| 发布程序 | 已增加发布前格式检查 | ✅ | G12/G13/G14 门禁 + 发布前服务端校验 + G15 |
| 历史兼容 | 不破坏原有日报和历史 Memo | ✅ | 原 Memo `bNMHhPpCNCPFom8YZ5R4XN` 未修改、未删除 |
| 自动任务 | 后续每日任务自动使用新规则 | ✅ | runner 指向同一 `tic_daily_report.py`，路径未变 |

**发布结果（线上实际）**

- 修订版 Memo：<http://47.80.8.135:5230/m/TYpwKPF2qVnMsRjDMDZnwa>
- 修订版 TIC-ID：`TIC-D-20261123-R1`
- 原 Memo 保留：<http://47.80.8.135:5230/m/bNMHhPpCNCPFom8YZ5R4XN>（未修改、未删除）
- 本地归档：`technical-intelligence/daily/2026/tic-daily-2026-11-23-R1.md`

---

## 二、上一轮已完成的工作（诊断阶段）

本轮不重复诊断，直接引用上一轮的实测结论。

### 2.1 Memo 服务端解析规则已实测锁定

权威判定接口：`POST {base}/api/v1/markdown:parse`，body `{"markdown": "<正文>"}` → `{"nodes":[...]}`。
判定表格 = 出现 `type=="TABLE"` 节点；判定标签 = 收集 `type=="TAG"` 的 `tagNode.content`。

**标签识别矩阵**（服务端 AST 实测）

| 输入 | AST | 是否成标签 |
|---|---|---|
| `# 标题`（井号+空格） | `HEADING` | ❌ |
| `#52800` | `TAG("52800")` | ✅ |
| `C#语言开发` | `TAG("语言开发")` | ✅ |
| `\#52800` | `ESCAPING_CHARACTER` | ❌ |
| `` `#52800` `` | `CODE` | ❌ |
| `**#52800**` | `BOLD` | ❌ |
| `GH-52800` / `issue 52800` | `TEXT` | ❌ |
| `C# 开发`（井号+空格） | `TEXT` | ❌ |
| `https://x/a#frag` | `AUTO_LINK` | ❌ |

**表格语法矩阵**（服务端 AST 实测）

| 形态 | 结果 |
|---|---|
| `\| --- \| --- \|` | ✅ `TABLE` |
| `\|---\|---\|` | ❌ 不识别（退化为普通段落） |
| `\|  ---  \| --- \|`（两侧各 2 空格） | ❌ |
| `\| -- \|`（连字符 <3） | ❌ |
| `\| ---- \|` | ✅ |
| `\| :--- \| ---: \|` | ✅ |
| 表头首列缺 `\|` | ❌ |
| 行列数不一致 | ❌ |
| 单元格含裸 `\|` | ❌ 整表失效 |
| HTML `<table>` | ❌ 降级为 autolink 文本 |

### 2.2 两个问题的根因（已实证）

**问题一：多余标签**

原 Memo 服务端真实标签数组：

```
['52800', '52806', '52808），以及', '技术情报/2026/11/23']
```

多余标签的**真实来源不是 Markdown 标题**，而是 LLM 正文中的裸 issue 引用
（`#52800` / `#52806` / `#52808`）——服务端把 `#` 后紧跟非空白的片段一路吞到下一个空格，
所以 `#52808），以及` 变成了一个标签。

> 注意：这与任务描述中「Memo 会将正文中所有 `#` 后面紧跟字符的内容识别为标签」一致，
> 但**标题行 `# 标题`（井号后有空格）服务端识别为 HEADING，本身不产生标签**。
> 报告如实修正这一点；章节标题仍按任务规范改为加粗文本（既符合规范，也彻底消除误判风险）。

原发布后的 readback 之所以漏检：只做了 `tag in content` **子串检查**，
正文多出 3 个多余标签时它仍然为真。

**问题二：表格不渲染**

日报「后续跟踪事项」用的是 `|---|---|---|---|`，服务端**不识别**该分隔行，
整块降级为普通段落，页面显示字面量竖线。实测原版页面 `table=0`、`hasPipeLiteral=true`。

### 2.3 浏览器渲染能力实测

- `| --- | --- |` → 页面真实 `<table>/<th>/<td>`，中文与长文本正常
- 反斜杠转义 `\#52800` → 浏览器渲染为 `#52800`（`hasBackslashHash=false`），
  服务端为 `ESCAPING_CHARACTER`、**零 TAG** → 可无损使用
- Memo 标题取自正文首行，首行加粗即正常显示
- 原 Memo 与测试 Memo 均为 `PRIVATE`（服务端默认可见性，未改）

---

## 三、本轮实际完成的工作

### 3.1 现场状态复核（未假定任何改动已落地）

| 检查项 | 实际结果 |
|---|---|
| `~/.hermes/scripts/tic` 是否 Git 仓库 | **否**（`fatal: 不是 Git 仓库`）→ 无提交风险，备份自行管理 |
| `~/文档/hermes` KB 仓库 | 是，分支 `main`，存在其他项目未提交变更（`INDEX.md`、`LOG.md`、`90_Index/*`、多个 `学习/`、`技术/` 条目、`_archive/`、`_inbox/`、`_tools/`）→ **全程未触碰** |
| 生产代码是否已改 | **否**。`tic_daily_report.py` mtime 07:58、`tic_research.py` 08:11，均早于本轮 |
| `tic_memo_format.py` / `tic_format_tests.py` 是否存在 | **否**（本轮新建） |
| 标签扫描/表格构造/服务端校验/tags 数组校验/自然段渲染 | **全部不存在**（本轮实现） |
| `probe_delim_grammar2.py` 权限问题 | **非权限问题**。该文件属主 `liuyang:liuyang`、权限 `664`，实际存在且可读写。上一轮报错是我把路径打错成 `/home/liuxang/`（应为 `liuyang`）。**未做任何 chmod/chown**，目录权限未改 |

### 3.2 备份（修改前完成，SHA256 校验一致）

备份目录：`/home/liuyang/.hermes/scripts/tic/_backup/20261123-115141/`

| 文件 | SHA256 前 16 位 | 校验 |
|---|---|---|
| `tic_daily_report.py` | `07fc742ba2be2ef0` | ✅ 一致 |
| `tic_research.py` | `ec6a86fc2348907a` | ✅ 一致 |
| `tic_weekly_report.py` | `5039fd6f806974ca` | ✅ 一致 |
| `tic_monthly_research.py` | `bacdcdf754636384` | ✅ 一致 |
| `tic_utils.py` | `97e22db09b8ed914` | ✅ 一致 |
| `tic_run_check.py` | `d429360781074c19` | ✅ 一致 |

回滚方式：`cp _backup/20261123-115141/<file> ~/.hermes/scripts/tic/`（备份目录独立，不覆盖历史备份）。

### 3.3 新增共享模块 `tic_memo_format.py`

| 能力 | 实现要点 |
|---|---|
| `build_date_tag(d)` | `#技术情报/YYYY/MM/DD`，Asia/Shanghai（`zoneinfo`），日期取自日报日期本身而非发布当天 |
| `sanitize_hashes(text, allowed_tags)` | 会触发 TAG 的裸 `#` → `\#`（服务端 `ESCAPING_CHARACTER`，浏览器仍显示原字符，**不丢信息**）；豁免围栏代码、行内代码、URL、允许的日期标签；已转义的不二次转义 |
| `scan_hash_triggers(md)` | 把每个 `#` 分类为 `allowed` / `escaped` / `protected` / `heading` / `triggers` |
| `build_table(headers, rows)` | 固定 `\| --- \|` 分隔行；列数严格一致；单元格裸 `\|` → 全角 `｜`；换行 → 空格；反引号 → 单引号（防破坏代码配对） |
| `normalize_sections(md)` | Markdown ATX 标题 → 加粗标题；日期标签先占位保护再还原 |
| `verify_memo_content(md, tag)` | 本地快速校验：分隔行语法、裸触发项、标签数量与位置、`#` 标题、项目符号密度 |
| `verify_via_server(md, tag)` | **服务端权威校验**：解析 AST，断言 TAG 集合与预期完全相等，并报告是否有 TABLE 节点 |
| `verify_memo_tags(memo, expected)` | 发布后 tags **数组精确比对** |

### 3.4 日报生产链路改造

| 文件 | 改动 |
|---|---|
| `tic_daily_render_v3.py`（新建） | v3 渲染器：`**技术情报日报 YYYY-MM-DD**` + `**一、今日概览**` 式加粗标题；元数据合并成一行（`Java 技术栈 ｜ 75.2 分（R=85 I=65 T=80 A=55 C=90） ｜ Spring Boot Releases ｜ … ｜ 原文已核验`）；事件概述/核心事实/技术解读/影响分析/体系关联/后续观察/评分依据全部改为自然段；跟踪事项走 `build_table()` |
| `tic_daily_report.py` | `render_markdown()` 改调 v3（旧模板保留为 `render_markdown_v2_legacy` 供回滚）；`memo_tag()` 复用共享模块；新增 G12/G13/G14；新增 G15（发布后 tags 数组核验）；发布前增加服务端校验（不通过则**拒绝发布**）；新增 `--rerender-from` 路径 |
| `tic_research.py` | `ITEM_SYSTEM` / `DAY_SYSTEM` 增加格式硬约束：禁止裸 `#`、issue 写 `issue 52800`/`GH-52800`、`C#语言` → `C Sharp 语言`、禁止 Markdown 标题、highlights/insights 用完整自然句 |
| `tic_weekly_report.py` | 正文经 `normalize_sections()`；发布前服务端校验；发布后 tags 数组必须为 `[]` |
| `tic_monthly_research.py` | 同上 |
| `tic_run_check.py` | 标签校验从子串检查升级为服务端 tags 数组精确比对 |

**新门禁**

- **G12 标签唯一性**：正文无裸井号触发项；日期标签恰好 1 次且位于末尾
- **G13 表格语法**：分隔行必须 `| --- |` 形态
- **G14 标题与排版**：禁止 Markdown `#` 标题；无序列表占比 ≤ 25%
- **G15 发布后 tags 数组**：日报 `["技术情报/2026/11/23"]`、周报/月报 `[]`

### 3.5 归档一致性核对（发布前）

对线上 Memo `bNMHhPpCNCPFom8YZ5R4XN` 与归档 `tic-daily-2026-11-23.json` 逐项比对：

- 83 个正文片段（标题/事件概述/评分依据/全部事实与解读列表）**全部匹配**
- TIC-ID、日期标签均在正文中
- 6 条跟踪事项全部匹配
- highlights 全部匹配
- `synthesis.insights` 归档有 6 条，渲染器按 `insights[:3]` 取前 3 条 → **与线上完全一致**（差异原因已查明，非数据不一致）

→ 归档可安全作为重渲染数据源。

---

## 四、测试结果（全部实际执行）

### 4.1 格式验收测试套件 `tic_format_tests.py` —— **41/41 通过**

结果文件：`/tmp/tic_format_tests_result.json`

| 组 | 内容 | 结果 |
|---|---|---|
| T1 标签唯一性 | 裸 `#52800`、`C#语言开发`、`GH-52800`、`issue 52800`、URL 片段、行内代码、fenced code、唯一日期标签、Markdown 标题 | 15/15 ✅ |
| T2 表格解析 | 4 列 × 3 行：TABLE 节点、表头/数据行完整、中文、长文本、裸竖线不破坏列结构、无意外 TAG | 9/9 ✅ |
| T3 完整日报 | 真实归档重渲染：门禁全过、唯一标签 + TABLE、无 `#` 标题、项目符号密度、正文信息未丢失 | 9/9 ✅ |
| T4 周报/月报 | 共享模块不引入额外标签、标题转加粗、TIC-ID 保留、tags 数组核验 | 8/8 ✅ |

关键断言（T1 反向验证，证明规则确实被识别）：

```
✅ T1.1 未清洗正文会被服务端识别出多余标签（测试有效性） | tags=['52800', '语言开发', '技术情报/2026/11/23']
✅ T1.9 危险写法确实产生标签：裸issue | ['52800', '技术情报/2026/11/23']
✅ T1.9 危险写法确实产生标签：C#中文  | ['语言开发', '技术情报/2026/11/23']
✅ T2.8 旧格式 |---|---| 服务端不识别为表格（回归保护） | has_table=False
```

### 4.2 既有质量测试套件 `tic_quality_tests.py` —— **60/60 通过**（无回归）

明细：`technical-intelligence/logs/tic-quality-tests.json`

### 4.3 共享模块自检 —— **34/34 通过**

覆盖标签格式、清洗各形态、扫描分类、表格构造、本地校验、服务端权威校验、标题规范化、tags 数组比对。

---

## 五、线上实际发布结果

### 5.1 发布链路（全部真实执行输出）

```
[rerender] archive=…/indexes/daily/2026/tic-daily-2026-11-23.json
[rerender] selected=4 tic_id=TIC-D-20261123-R1 tag=#技术情报/2026/11/23
[ok] report rebuilt: …/daily/2026/tic-daily-2026-11-23-R1.md
[precheck] 服务端解析通过 tags=['技术情报/2026/11/23'] table=True
[memo_create] ok name=memos/TYpwKPF2qVnMsRjDMDZnwa
[G15] 服务端 tags 数组核验通过: ['技术情报/2026/11/23']
✅ 已发布 http://47.80.8.135:5230/m/TYpwKPF2qVnMsRjDMDZnwa
```

- 未重新采集新闻、未重新调用 LLM 做研究（数据全部来自原归档）
- 保留原 TIC-ID 关系：修订版正文标注原 TIC-ID、原链接、修订日期
- 原 Memo 未删除、未修改

### 5.2 一致性核验（程序化比对）

| 项 | 结果 |
|---|---|
| 本地 md 长度 / 线上 content 长度 | 12944 / 12944 ✅ |
| 逐字符比对 | **完全一致** ✅ |
| 修订版服务端 tags | `['技术情报/2026/11/23']` ✅ |
| 修订版可见性 | PRIVATE（与原版一致） |
| 原 Memo 服务端 tags | `['52800', '52806', '52808），以及', '技术情报/2026/11/23']`（原样保留，未改动） |
| marker 登记 | `TIC-D-20261123-R1` → `memos/TYpwKPF2qVnMsRjDMDZnwa`，`extra.revision_of=TIC-D-20261123` ✅ |

---

## 六、浏览器实际验收结果

在真实浏览器打开修订版 Memo 页面（CDP 注入 `Authorization` 头，同 tab `goto_url`），读取渲染后 DOM：

### 6.1 标签

| 项 | 原版 | 修订版 |
|---|---|---|
| 页面 Tags 计数 | **Tags (4)** | **Tags (1)** ✅ |
| 唯一标签内容 | — | `技术情报/2026/11/23` ✅ |
| 页面残留反斜杠 | — | 无（`backslashHash=false`）✅ |
| 意外标签 | `52800`、`52806`、`52808），以及` | 无 ✅ |

页面截图已确证右侧属性栏显示 `Tags (1)` 与 `# 技术情报/2026/11/23`。

### 6.2 表格

| 项 | 原版 | 修订版 |
|---|---|---|
| 页面 `table` 元素数 | **0** ❌ | **1** ✅ |
| `th` 表头 | 无 | `跟踪事项` / `关注内容` / `跟踪原因` / `优先级` ✅ |
| 数据行数 | — | 6 ✅ |
| 每行 `td` 数 | — | 4、4、4、4、4、4 ✅ |
| 首行内容 | — | `Spring Boot 4.2.0 中 Apache Pulsar 自动配置弃用的后续移除计划` / `后续版本是否正式移除…` / `影响使用 Pulsar 的系统的…` / `高` ✅ |
| 是否显示 Markdown 源码 | **是**（`hasPipeLiteral=true`） | **否** ✅ |

桌面视口（1600px）实测：表格宽 702px，四列宽度 269/204/186/43，每格 2~3 行，
中文正常换行、无逐字断裂、无列错位。

> 补充：窄视口（780px）下表格被压到 219px、每列 70px 导致中文逐字换行。
> 经诊断这是 Memos 内容列的响应式挤压（`table-layout:auto`、`width` 跟随容器），
> **不是格式缺陷**；表格是否合格以「服务端解析出 TABLE 节点 + 表头/行列数正确」为准。

### 6.3 排版

| 项 | 原版 | 修订版 |
|---|---|---|
| Markdown `#` 标题（`h1`） | 1 | **0** ✅ |
| 加粗标题（`strong`） | 28 | 47 ✅ |
| 段落数 | 43 | **148** ✅ |
| 页面可见项目符号行 | 0 | 0 ✅ |
| 本地 md 项目符号占比 | — | **0 / 124 = 0.0%**（规范要求 ≤20%）✅ |
| 段落留白 | 拥挤 | 正常（无空段落，`emptyParaRatio=0`）✅ |
| 乱码/错位 | — | 无 ✅ |

页面截图已确证：修订版说明块、章节标题（今日概览/重点情报/四大领域分析/今日技术研判/后续跟踪事项/来源与质量说明）、
自然段正文、4 列表格均正常显示，无密集 `-` 清单。

---

## 七、后续每日任务是否已自动应用新规则

**是。** 依据：

1. **Cron 任务指向未变**：`~/.hermes/cron/jobs.json` 中「TIC 每日情报（技术情报中心）」(`3e09880ead7a`)
   仍是 `script=hermes-tic-daily-runner.sh` / `no_agent=true` / `schedule=10 9 * * *`，
   **未修改任何 Cron**。
2. **Runner 指向同一生产脚本**：`hermes-tic-daily-runner.sh` 第 14 行
   `SCRIPT="/home/liuyang/.hermes/scripts/tic/tic_daily_report.py"`，路径未变。
3. **新规则在主链路内**：新渲染器、G12–G14 门禁、发布前服务端校验、G15 tags 核验
   全部写在 `tic_daily_report.py` 的**主流程**里（不依赖 `--rerender-from` 分支），
   每日 09:10 的自动任务会走同一套逻辑。
4. **Prompt 层也已加固**：`tic_research.py` 的 `ITEM_SYSTEM`/`DAY_SYSTEM` 增加格式硬约束，
   从**内容生成阶段**就避免裸 `#`（任务要求「必须从内容生成阶段避免产生多余标签」）。
5. **周报/月报同步**：共用 `tic_memo_format`，各自发布前服务端校验 + tags 数组核验。

---

## 八、实际修改文件清单

### 新增

| 文件 | 说明 |
|---|---|
| `~/.hermes/scripts/tic/tic_memo_format.py` | Memo 正文格式共享模块（标签/清洗/扫描/表格/校验/tags 核验） |
| `~/.hermes/scripts/tic/tic_daily_render_v3.py` | 日报 v3 渲染器（自然段优先 + 加粗标题 + 真表格） |
| `~/.hermes/scripts/tic/tic_format_tests.py` | 格式验收测试套件 T1–T4 |

### 修改（均有备份）

| 文件 | 改动摘要 |
|---|---|
| `~/.hermes/scripts/tic/tic_daily_report.py` | v3 渲染接入、G12–G15、发布前服务端校验、`--rerender-from` |
| `~/.hermes/scripts/tic/tic_research.py` | Prompt 格式硬约束 |
| `~/.hermes/scripts/tic/tic_weekly_report.py` | 共享模块接入 + tags 空数组核验 |
| `~/.hermes/scripts/tic/tic_monthly_research.py` | 共享模块接入 + tags 空数组核验 |
| `~/.hermes/scripts/tic/tic_run_check.py` | 标签校验升级为服务端 tags 数组比对 |
| `~/.hermes/skills/devops/technical-intelligence-tic/SKILL.md` | 固化格式规范、G12–G15、共享模块、`--rerender-from`、3 条新 pitfall |

### 归档产物

| 文件 | 说明 |
|---|---|
| `technical-intelligence/daily/2026/tic-daily-2026-11-23-R1.md` | 修订版日报（与线上逐字符一致） |
| `technical-intelligence/indexes/daily/2026/tic-daily-2026-11-23-R1.json` | 修订版归档（含 `rerendered_from`） |
| `technical-intelligence/logs/tic-daily-2026-11-23-R1.runlog.json` | 运行日志（含 `mode=rerender`、memo 登记） |
| `technical-intelligence/indexes/posted-memos.json` | 新增 `TIC-D-20261123-R1` 登记（`revision_of=TIC-D-20261123`） |

---

## 九、清理情况

### 9.1 本地诊断脚本（已清理，移入备份目录而非删除）

18 个一次性探针脚本已移至 `~/.hermes/scripts/tic/_backup/diagnostic-probes/`：
`probe_ast_tags.py`、`probe_delim_grammar.py`、`probe_delim_grammar2.py`、`probe_edge_cases.py`、
`probe_memo_format_rules{,2,3,4,5,9}.py`、`probe_memo_table_rules.py`、`probe_render_escape.py`、
`probe_render_forms.py`、`probe_selfcheck_format.py`、`probe_table_rules{,2}.py`、`probe_tag_rules.py`、
`probe_title_forms.py`。

保留：`tic_memo_format.py`、`tic_daily_render_v3.py`、`tic_format_tests.py`、
`tic_quality_tests.py`、`tic_publish_path_test.py` 及全部生产脚本。

### 9.2 线上测试 Memo

| Memo ID | 归属 | 处置 |
|---|---|---|
| `UJU3LYjaWjGe9uv6yHMpsr` | 本轮「渲染验证（一次性探针）」 | ✅ 已删除（DELETE 200，复查 404） |
| `EPozKkay6FeoUqG6ERxyeg` | 上一轮 table 探针 | 已不存在（404） |
| `jnZHQGRGhhPrrYiMjk3CrY` | 上一轮 title 探针 | 已不存在（404） |
| `4JEb9iJpvpQF6hSTP4PmsE` | 上一轮周报测试 | 已不存在（404） |
| `aWiGeeprjQtLrUCNmt2vNc` | `TIC-W-2026-W47-TEST165350`（marker 有登记） | **保留**（归属 marker 已登记，非本次创建） |

### 9.3 保留未动的正式数据

- 原 Memo `bNMHhPpCNCPFom8YZ5R4XN`（正式日报）—— 未修改、未删除
- 修订版 Memo `TYpwKPF2qVnMsRjDMDZnwa`（正式修订版）—— 保留
- `~/文档/hermes` KB 仓库的其他项目未提交变更 —— 全程未触碰
- 全部历史日报/周报/月报归档与 TEST 产物 —— 未删除

### 9.4 过程中的一次自造问题（已修复并记录）

用 `--date 2026-11-23 --dry-run` 做干跑时，脚本按日期固定命名**覆盖了原正式归档**
`tic-daily-2026-11-23.md`（渲染出空报告）。
已从线上原 Memo 的 `content` **原样还原**（24313 字节，与覆盖前同尺寸、旧 v2 模板完整保留）。
该问题已写入 Skill pitfall（#27），避免复发。

---

## 十、仍然未完成 / 已知限制

| 项 | 说明 | 是否影响验收 |
|---|---|---|
| 窄视口表格挤压 | 780px 视口下 Memos 内容列把 4 列表格压到 219px，中文逐字换行。属前端响应式行为，无法通过正文格式控制；桌面视口正常。 | 否（桌面视口渲染正确） |
| 周报/月报未做线上重发布验证 | 只验证了共享模块对二者的处理结果（服务端 tags=[]、标题转加粗、TIC-ID 保留）与发布路径的校验代码；未重发历史周报/月报（避免制造无必要的重复发布与污染） | 否（任务要求为「不产生意外标签」，已在代码与测试层覆盖） |
| 历史日报未批量重渲染 | 仅按任务要求重渲染了 2026-11-23；其余历史日报保留原样（任务要求「不破坏历史日报」，未要求批量整改） | 否 |
| `probe_delim_grammar2.py` 权限 | 确认非权限问题（路径笔误），文件属主/权限正常，未做权限改动 | 否 |

---

## 十一、最终明确说明

### 是否已经彻底解决多余标签问题

**是。** 已在三个层面同时解决：

1. **生成阶段**：`tic_research.py` 的 Prompt 硬约束禁止裸 `#`，issue 引用改 `issue 52800`/`GH-52800`；
2. **渲染阶段**：共享模块 `sanitize_hashes()` 把残余裸 `#` 转义为 `\#`（服务端 `ESCAPING_CHARACTER`，
   浏览器仍显示 `#52800`，信息与语义不变）；
3. **发布阶段**：G12 门禁扫描 + 发布前服务端 AST 权威校验 + 发布后 G15 `tags` 数组精确比对。

线上证据：原版 `Tags (4)` → 修订版 `Tags (1)`，服务端 `tags=['技术情报/2026/11/23']`。

### 是否已经实现真正的表格渲染

**是。** 分隔行改为实测通过的 `| --- |` 形态，单元格做列安全清洗，
线上页面实测 `table=1`、4 个 `th`、6 行 × 4 列 `td`，不显示任何 Markdown 源码。

### 是否已经固化到后续每日自动发布流程

**是。** 共享模块 + v3 渲染器 + G12–G15 已写入 `tic_daily_report.py` 主流程；
Cron 与 runner 指向未变，每日 09:10 自动任务直接使用新规则；
Prompt 层也已同步加固。周报/月报共用同一模块并各自校验。

---

## 十二、最终结论

# 通过

代码落地、自动化测试（41/41 格式 + 60/60 质量 + 34/34 模块自检）、
修订版发布（`TIC-D-20261123-R1`）、浏览器实际验收（标签 4→1、表格 0→1、排版自然段化）
全部完成并留有实测证据；原 Memo 与历史数据未被破坏；自动任务路径未变且已包含新规则。
