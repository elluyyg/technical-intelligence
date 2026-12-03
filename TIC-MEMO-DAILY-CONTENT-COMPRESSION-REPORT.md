# TIC 每日情报日报：Memo 发布内容精简优化报告

## 一、任务目标与达成情况

本次任务对 Hermes Technical Intelligence Center (TIC) 每日情报日报的 **Memo 发布内容** 进行了精简与优化，解决了当前日报内容过长、重复信息过多、阅读效率不高的问题。

**核心约束达成情况：**
1. **本地档案绝对不变**：所有历史及未来生成的 `tic-daily-yyyy-MM-dd.md` 文件保持原样，本地 SHA256 校验前后完全一致。
2. **Memo 发布版本精简**：删除了指定的五类冗余字段和整个章节，去除了重复摘要与套话。
3. **数据供应链不受影响**：内部评分、来源核验、可信度评估、去重、跟踪事项数据及周报/月报数据源完整保留在归档 JSON 中。
4. **一次性完成**：代码检查、最小修改、测试与交付一次性完成。

---

## 二、原有 Memo 日报结构及篇幅问题

改造前，TIC 每日情报日报通过 `tic_daily_report.py` 调用 `render_markdown_v3` 生成统一的 Markdown 文本，并同时用于**本地档案写入**和**Memo 发布**。这导致两个问题：
1. **内容过长**：每条重点情报均展开展示“与现有技术体系的关联”、“后续观察”和“评分依据”，且全文后半部分包含完整的“后续跟踪事项”表格与“来源与质量说明”章节。
2. **重复信息多**：“四大领域分析”章节与“重点情报”正文存在内容复述；“今日概览”部分也多次重复统计数据和摘要。
3. **本地与发布强耦合**：无法在不修改本地档案的前提下精简发布到 Memo 的内容。

---

## 三、本次删除和精简的具体内容

严格遵循任务要求，在 Memo 发布渲染层（`tic_memo_daily_render.py`）删除了以下内容：

### 3.1 重点情报中的冗余字段
- **与现有技术体系的关联**（及其变体）
- **后续观察**
- **评分依据**
- 同时删除了旧版条目内的 `事件概述`、`技术解读`、`影响分析` 字段拆分，将其合并为连贯的**核心事实**、**关键进展**与**专业分析**（通过句子级二元组包含率 `< 0.55` 自动剔除重复句，避免信息回抄）。

### 3.2 完整删除的整个章节
- **后续跟踪事项**（整个章节删除，不留空标题；内部跟踪数据完整保留在日报 JSON 中供周报/月报使用）
- **来源与质量说明**（整个章节删除，包括原文获取情况、来源类型分布、交叉核验明细及未纳入原因等审计内容；内部质量门禁和来源核验继续在后台运行）
- **四大领域分析**（整个章节删除，避免与重点情报内容重复）

### 3.3 其他冗余内容精简
- 重复的统计行与元数据说明。
- 没有实际信息增量的模板化套话。
- 内部处理状态、技术字段和调试信息。

---

## 四、修改前后的 Memo 结构对比

### 修改前（完整六节结构）
```markdown
**技术情报日报 YYYY-MM-DD**
**一、今日概览**（统计数 + highlights）
**二、重点情报**
  1. 标题
     元数据行、原始链接
     **事件概述**
     **核心事实**
     **技术解读**
     **影响分析**
     **与现有技术体系的关联**
     **后续观察**
     **评分依据**
**三、四大领域分析**（四大领域综述）
**四、今日技术研判**（综合研判 1~3）
**五、后续跟踪事项**（4列表格）
**六、来源与质量说明**（原文获取/类型分布/交叉明细/剔除原因）
---
自动生成于 …
TIC-ID：TIC-D-YYYYMMDD
#技术情报/yyyy/MM/dd
```

### 修改后（精简三节结构）
```markdown
**技术情报日报 YYYY-MM-DD**
**今日概览**（1~3句话定性概括当天最重要的情报变化）
**重点情报**
  1. 标题
     **领域：** AI 技术 / Java 技术栈等
     **核心事实：**（关键主体、时间、数据、事实）
     **关键进展：**（如有增量新变化则展示，无则省略）
     **专业分析：**（技术解读 + 影响分析，去重后合并）
     **来源：** 来源名称｜原始链接
**今日技术研判**（仅保留当天有价值的综合性判断；无有效研判时整章省略）
---
TIC-ID：TIC-D-YYYYMMDD
#技术情报/yyyy/MM/dd
```

---

## 五、本地档案与 Memo 发布版本的隔离实现

为彻底解决本地档案与 Memo 发布内容的耦合问题，新建了独立的 Memo 渲染与门禁模块：

1. **本地档案渲染器（`tic_daily_render_v3.py`）**：
   - 保持原样不作任何修改。
   - 每次运行仍产出完整六节结构的 `daily/yyyy/tic-daily-yyyy-MM-dd.md`。
2. **Memo 发布渲染器（`tic_memo_daily_render.py`）**：
   - 独立模块，接收同源数据（`selected`、`meta`、`synthesis`）。
   - 实现精简三节结构渲染。
   - 提供专用 Memo 质量门禁（`run_memo_quality_gate`），校验无禁忌章节、无空标题、标签唯一、来源链接有效。
3. **主流水线（`tic_daily_report.py`）**：
   - 本地写入：`write_text_file(out_md, md)` 使用本地档案版。
   - Memo 发布：`memo_create(memo_md, ...)` 使用精简版。
   - 两者数据同源，发布内容绝不会与本地档案脱节。

---

## 六、修改文件清单

> 注：TIC 脚本已于 2026-11-29 整体迁入 expert profile，下列为**迁移后**的最终路径。

1. `/home/liuyang/.hermes/profiles/expert/scripts/tic/tic_memo_daily_render.py`（新增）：Memo 精简版渲染器与专用门禁。
2. `/home/liuyang/.hermes/profiles/expert/scripts/tic/tic_memo_compression_tests.py`（新增）：113 项专用验收测试套件。
3. `/home/liuyang/.hermes/profiles/expert/scripts/tic/tic_daily_report.py`（修改）：引入 Memo 独立渲染与精简发布链路。
4. `/home/liuyang/.hermes/profiles/expert/scripts/tic/tic_daily_report.py`（修改）：新增 `--force-overwrite` 覆盖保护，重渲染默认拒绝改写已存在的本地日报档案。
5. `/home/liuyang/.hermes/profiles/expert/scripts/hermes-tic-{daily,weekly,monthly,runcheck}-runner.sh`（修改）：`SCRIPT=` 绝对路径指向新位置。
6. `/home/liuyang/.hermes/profiles/expert/skills/devops/tic-script-ownership-and-migration/`（新增 + 更新）：TIC 脚本归属与迁移技能。
7. `/home/liuyang/.hermes/profiles/expert/skills/devops/technical-intelligence-tic/`（新增副本）：从 default 复制并更新脚本路径引用。

**旧目录 `~/.hermes/scripts/tic/` 已整体迁移并移除**（16 个 .py + `_backup/` 历史备份全部保留在 `expert/scripts/tic/`）。

---

## 七、本地档案 SHA256 前后对比结果

修改前后，对 `/home/liuyang/文档/technical-intelligence/daily/2026/` 下全部 17 篇历史日报执行 SHA256 校验：

- **结果**：前后 17 个文件的 SHA256 校验和完全一致（`diff daily_md_sha_before.txt daily_md_sha_after.txt` 无任何输出）。
- **确认**：没有任何历史 `tic-daily-yyyy-MM-dd.md` 文件被修改或覆盖。

---

## 八、相关测试结果及通过率

运行了新建的精简专项测试套件（`tic_memo_compression_tests.py`）及原有回归测试套件：

1. **Memo 精简专项测试（`tic_memo_compression_tests.py`）**：
   - 共 113 项测试，全部通过（**113/113, 100%**）。
   - 覆盖内容精简、结构正确性、边界场景、本地档案不变、Memo 格式兼容、发布一致性、周报/月报供应链。
2. **质量门禁单元测试（`tic_quality_tests.py`）**：
   - 21/21 项离线测试全部通过。
3. **数据管道修复测试（`tic_data_pipeline_repair_tests.py`）**：
   - 14/14 项测试全部通过。
4. **周报改进测试（`tic_weekly_improvement_tests.py`）**：
   - 18/18 项测试全部通过。

---

## 九、Memo 标签与格式兼容性检查

1. **日期标签**：严格保持 `#技术情报/yyyy/MM/dd` 格式，位于正文末尾，全文仅 1 个。
2. **无多余标签**：经 `fmt.scan_hash_triggers` 与服务端 `markdown:parse` AST 校验，未触发任何意外标签。
3. **标题格式**：不使用 Markdown `#` 标题，统一使用加粗文本（`**今日概览**`、`**重点情报**` 等），规避服务端 HEADING / TAG 误判。
4. **表格清理**：Memo 版不输出后续跟踪事项表，彻底消除了 Memo 表格渲染风险。
5. **来源链接**：使用原始权威来源 URL（无 Google RSS wrapper）。

---

## 十、对周报、月报数据供应链的影响检查

1. **日报 JSON 归档**：`indexes/daily/yyyy/tic-daily-yyyy-MM-dd.json` 保持完整结构，包含完整的 `selected`（含评分、五维 breakdown、评分依据、体系关联、后续观察）及 `synthesis`（含内部跟踪事项列表）。
2. **周报读取验证**：`tic_weekly_report.py` 读取日报 JSON 归档的逻辑完全不受影响，测试验证可成功加载所有期数。
3. **月报读取验证**：`tic_monthly_research.py` 读取日报 JSON 归档及生成知识候选的逻辑完全不受影响。

---

## 十一、Git 工作区变更情况

- **修改/新增文件**：仅在脚本区新增和修改了 Python 脚本与测试文件。
- **正式日报目录**：无任何修改（SHA256 完好）。
- **知识库区**：未触碰 `~/文档/hermes/` 正式知识区。
- **Git 状态**：未执行 `git commit` 或 `git push`（根据铁律，代码修改和文件变更由用户决定是否提交与推送）。

---

## 十二、TIC 脚本归属迁移（2026-11-29）

按用户要求，TIC 脚本从共享目录整体迁入 expert profile：

| 项 | 迁移前 | 迁移后 |
|---|---|---|
| Python 模块与测试 | `~/.hermes/scripts/tic/` | `~/.hermes/profiles/expert/scripts/tic/` |
| cron runner | `~/.hermes/profiles/expert/scripts/` | 不变 |
| 旧共享目录 | 存在 | 已移除（`_backup/` 29 个历史备份随代码保留） |

**迁移前依赖清点**：4 个 TIC cron job 全部归属 expert；default / advisor / operator / writer 无任何 TIC job；
`~/.hermes/scripts/` 下 tic/ 以外的脚本无一个 import `tic_*`；所有数据路径由 `TIC_ROOT` 派生，不依赖脚本所在目录。

**同步改动**：4 个 runner 的 `SCRIPT=` 绝对路径；模块内 import 引导改为同目录优先 + 锚点文件相对探测兜底；
default 的 `technical-intelligence-tic` skill 复制到 expert 并更新 11 处路径引用（default 原件未改动）。

**迁移后验收**：三上下文 import 全通过；10 个关键模块可导入；4 个 runner 指向均存在；
4 个测试套件 166/166 通过；本地日报 17 个 SHA256 与迁移前基线完全一致。

---

## 十三、遗留问题和风险

- **无遗留技术风险**：本地档案与 Memo 发布版已实现渲染层物理隔离；发布前经过本地格式扫描与服务端 AST 权威校验双重把关。
- **历史归档安全**：所有历史日报及周报/月报数据供应链均已通过回归测试验证。
