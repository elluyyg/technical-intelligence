# TIC 迁移报告：从 hermes-kb 迁出为独立情报档案库

- 执行时间：2026-11-23 14:17–14:30（Asia/Shanghai）
- 执行者：Hermes `default` Profile（单 Agent、串行、本地工具优先）
- 备份目录：`~/.hermes/backups/tic-migration-20261123-141720/`
- 状态标记：**通过 / 失败 / 未验证**（未执行的项目一律标「未验证」，不以「应该可以」代替实测）

---

## 1. 迁移前目录与依赖盘点

### 1.1 实际根目录

| 项目 | 内容 |
|---|---|
| hermes-kb 根目录 | `/home/liuyang/文档/hermes`（Git 仓库，分支 `main`） |
| TIC 原目录 | `/home/liuyang/文档/hermes/technical-intelligence`（位于 KB 内部，被 KB 的 Git 跟踪） |
| TIC 脚本目录 | `/home/liuyang/.hermes/scripts/tic/`（12 个 Python 文件 + 备份/探针子目录，未随档案迁移） |
| TIC 调度 | Hermes Cron 4 个 `no_agent` 任务（`~/.hermes/cron/jobs.json`） |
| TIC 技能 | `~/.hermes/skills/devops/technical-intelligence-tic/`（SKILL.md + 11 个 reference） |

### 1.2 文件清单（按类型统计，实测）

| 扩展名 | 数量 | 大小 |
|---|---|---|
| `.md` | 19 | 272,907 B |
| `.json` | 17 | 345,299 B |
| `.CORRUPTED-empty`（损坏归档留存） | 1 | 1,583 B |
| **合计** | **37 文件 / 22 子目录** | **619,789 B** |

按目录分布：`indexes/` 12 文件（328,556 B）、`daily/` 11（164,737 B）、`CONFIG/` 4（16,181 B）、
`logs/` 4（3,619 B）、根目录 3（73,720 B：`PROJECT-ACCEPTANCE.md`、`QUALITY-IMPROVEMENT-REPORT.md`、
`MEMO-FORMAT-FIX-REPORT.md`）、`monthly/` 2（31,393 B）、`_backup/` 1。
空目录 8 个：`inbox/`、`_inbox/`、`weekly/`、`research/{AI,FinTech,Java,Industry}/`、`indexes/weekly/2026/`。
无隐藏文件（`find -name ".*"` 为空）。

### 1.3 外部引用（实测，逐项确认）

| 引用方 | 位置 | 是否引用旧路径 | 处理 |
|---|---|---|---|
| 脚本常量 | `~/.hermes/scripts/tic/tic_utils.py:22`（`TIC_ROOT` 默认值） | 是 | 改为新路径 |
| 脚本常量 | `~/.hermes/scripts/tic/tic_translate.py:26`（翻译缓存路径） | 是 | 改为新路径 |
| 脚本常量 | `~/.hermes/scripts/tic/tic_quality_tests.py:375`（硬编码绝对路径） | 是 | 改为 `LOGS_DIR` |
| 脚本 KB 写域 | `tic_monthly_research.py:573`（`KB_ROOT = ~/文档/hermes`） | 否（指向 KB，属沉淀闸门） | **保留不动** |
| Runner | `~/.hermes/scripts/hermes-tic-{daily,weekly,monthly,runcheck}-runner.sh` | 否（只引用脚本路径） | 未改 |
| Cron | `~/.hermes/cron/jobs.json` 4 个 TIC 任务 | 否（`workdir=null`，无路径） | 未改 |
| Skill | `SKILL.md`（4 处）、`references/tic-memos-idempotency.md`（1 处） | 是 | 已更新 |
| 其他 Profile | `profiles/{expert,advisor,operator,writer}/`、各 SOUL.md、SHARED_OPERATING_RULES | 否（grep 无命中，仅会话存档/缓存里有历史文本） | 无需处理 |
| KB 知识条目 | `学习/方法论/自动化情报流水线的上线与幂等运行契约.md`（5 处）、`LLM-研究流水线的原文证据门禁方法.md`（2 处） | 是（相对路径） | 已更新为 `~/文档/…` |
| KB 候选区 | `_inbox/2026-11/TIC-月报-2026-11-AIAgent与企业工具治理.md` | 内部无旧路径 | 保留（属 KB 候选） |
| KB 归档日志 | `_inbox/2026-11/tic-kb-intake-check-2026-11.log` | 含旧路径的查重输出（历史记录） | 保留不改（历史证据） |
| KB LOG.md | 历史条目提到 `technical-intelligence/…` | 是（历史记录） | **保留不改**（LOG 追加式，不改历史行） |
| KB INDEX.md / 90_Index | 2 条 TIC 方法类知识条目 | 否（指向 `学习/方法论/…`） | 保留（属长期知识） |

### 1.4 潜在冲突

目标目录 `/home/liuyang/文档/technical-intelligence` **迁移前不存在**（`ls` 确认），
无同名文件、无同名目录、无软链接冲突。迁移全程未发生覆盖。

### 1.5 Git 状态（迁移前）

- 分支 `main`，HEAD `a6df4bb`。
- TIC 目录的 39 条路径处于**已暂存未提交**状态（`A`）。其中 37 个在磁盘上；
  另外 3 个是运行时缓存（`indexes/google-news-resolve-cache.json`、`indexes/llm-analysis-cache.json`、
  `indexes/translation-cache.json`），**迁移前就已不在工作区**（仅存在于 Git 索引）。
- 工作区另有多项与本任务无关的在途变更（KB 工具、90_Index、INDEX、SCHEMA 等），全程未触碰。

---

## 2. 实际迁移路径

| 项 | 路径 |
|---|---|
| 源 | `/home/liuyang/文档/hermes/technical-intelligence/` |
| 目标 | `/home/liuyang/文档/technical-intelligence/` |
| 方式 | `rsync -aH`（保留内容、权限、时间戳、空目录） |
| 备份（整包） | `~/.hermes/backups/tic-migration-20261123-141720/technical-intelligence.tar.gz` |
| 备份（原目录树，从 KB 移出后存档） | `~/.hermes/backups/tic-migration-20261123-141720/kb-original-tree-technical-intelligence/` |
| 备份（脚本/Skill/Cron/KB 关键文件） | 同上目录下 `scripts/`、`skill/`、`kb/`、`cron-jobs.json` |

**未使用递归删除**：KB 侧是整体 `mv` 到备份区，没有 `rm -rf` 任何路径。

---

## 3. 文件数量、大小与哈希核验

| 核验项 | 结果 | 状态 |
|---|---|---|
| 文件数：迁移前后 | 37 → 37（新增文档 2 个、从 Git 索引恢复缓存 3 个后为 42） | 通过 |
| 子目录数 | 22 → 22（含 8 个空目录） | 通过 |
| 总字节 | 619,789 → 619,789（原 37 个文件） | 通过 |
| SHA256 逐个比对 | 37/37 一致，无差异 | 通过 |
| MD5 逐个比对（首次复制后） | 37/37 一致 | 通过 |
| 时间戳（mtime，秒级） | 37/37 一致，零漂移 | 通过 |
| 遗漏文件 | 无（`set(orig) - set(new)` 为空） | 通过 |
| 意外覆盖 | 无（目标目录迁移前不存在） | 通过 |

> 迁移后文件数 42 = 37 原始 + `README.md` + `TIC-KB-BOUNDARY.md` + 3 个从 Git 索引恢复的缓存文件。
> 3 个缓存文件的内容来自 `git show :technical-intelligence/…`，恢复后均通过 JSON 解析校验
> （19 / 58 / 61 条），恢复件同时存档在备份目录 `restored-from-git-index_*`。
> 恢复目的：`translation-cache.json` 与 `llm-analysis-cache.json` 是**省钱缓存**，缺它们会让后续运行重复调用模型。

---

## 4. 修改的脚本、配置、Skill、Cron、Profile

| 对象 | 修改内容 | 状态 |
|---|---|---|
| `~/.hermes/scripts/tic/tic_utils.py` | `TIC_ROOT` 默认值 → `~/文档/technical-intelligence`；新增 `selected_items_by_domain()`（兼容两代 `selected` schema） | 已完成，`py_compile` 通过 |
| `~/.hermes/scripts/tic/tic_translate.py` | 翻译缓存路径 → 新根 | 已完成 |
| `~/.hermes/scripts/tic/tic_quality_tests.py` | 硬编码日志路径 → `LOGS_DIR`（改导入 `tic_utils.LOGS_DIR`，避免依赖未导入的 `os`） | 已完成 |
| `~/.hermes/scripts/tic/tic_weekly_report.py` | `load_daily_items_for_period()` 改用 `selected_items_by_domain()`（**修复跨代 schema 崩溃**） | 已完成 |
| `~/.hermes/scripts/tic/tic_monthly_research.py` | 同上（`load_daily_items_for_month()`），并补 `normalize_daily_item` 导入 | 已完成 |
| `~/.hermes/skills/devops/technical-intelligence-tic/SKILL.md` | 归档根目录/marker/日报路径改为新位置；pitfall #33 标注为「已整改，保留作历史」 | 已完成 |
| `~/.hermes/skills/devops/technical-intelligence-tic/references/tic-memos-idempotency.md` | marker 路径改为新位置 | 已完成 |
| `~/.hermes/cron/jobs.json` | **未修改**：4 个 TIC 任务名称、脚本、cron 表达式、enabled 全部未变，无新增任务 | 无变更 |
| `~/.hermes/scripts/hermes-tic-*-runner.sh` | **未修改**（不含 TIC 路径，靠脚本默认值） | 无变更 |
| 其他 Profile（expert/advisor/operator/writer） | **未修改**（无引用） | 无变更 |
| `~/文档/hermes/学习/方法论/*.md`（2 篇） | 旧相对路径 → `~/文档/technical-intelligence/…`（共 7 处） | 已完成 |
| `~/文档/hermes/LOG.md` | 追加「TIC 迁出 hermes-kb 为独立情报档案库 2026-11-23」一节 | 已完成 |
| `~/文档/hermes/SCHEMA.md` / `KNOWLEDGE_RULES.md` / `AGENTS.md` / `README.md` | **未修改**（KB 治理规范与权限未动） | 无变更 |

### 4.1 迁移中发现并修复的真实缺陷（非迁移引入）

周报/月报读取日报归档时假设 `selected` 是「按领域分桶的 dict」，
而 2026-11-22R1 起的日报归档已改为「扁平 list（领域写在 item 内）」。
两者跨代共存 → `AttributeError: 'list' object has no attribute 'items'`，整份周报/月报直接失败。

- 影响范围：2026-11-23 09:30 的周报任务**实际已失败**；但 runner 用 `nohup … &` 后立即 `exit 0`，
  所以 Cron 侧 `last_status=ok`，属**静默失败**（当日 `weekly/` 目录为空可佐证）。
- 修复方式：只加 schema 兼容层（`selected_items_by_domain()`），**未改动周报/月报的聚合、门禁、发布逻辑**。
- 该缺陷与目录迁移无关，但属于本任务「周报能否正确读取本周日报和历史周报」的验收范围，故一并修复。

---

## 5. 清理的原目录及引用

| 动作 | 对象 | 说明 |
|---|---|---|
| 移出（非删除） | `~/文档/hermes/technical-intelligence/`（37 文件 / 22 目录） | 整体 `mv` 至备份区 `kb-original-tree-technical-intelligence/`，KB 内已不存在该目录 |
| 更新 | `学习/方法论/` 2 篇知识条目的 7 处路径引用 | 学习域属 `default` 写域，合规修改 |
| 追加 | `LOG.md` 迁移记录 | 追加式，未改历史行 |
| 保留 | `LOG.md` 历史条目中的旧路径文本 | 历史记录，不改写 |
| 保留 | `_inbox/2026-11/tic-kb-intake-check-2026-11.log`（含旧路径的查重输出） | 历史证据，不删 |
| 保留 | `_inbox/2026-11/TIC-月报-…md` | 属 KB 候选知识，按治理流程保留 |
| 保留 | `INDEX.md` / `90_Index` 中 2 条 TIC 方法类知识条目 | 已入库的长期知识，不属迁移范围 |
| 重建 | `.index/kb.db`（FTS5 检索索引） | 用 `~/.hermes/scripts/kb-reindex.py` 重建：179 条条目，检索自检通过 |

未删除：KB 通用规范/治理文件、其他 Profile 知识、已入库知识、无关未提交变更。

---

## 6. 功能验证结果（逐项实测）

| # | 验证项 | 方法 | 结果 | 状态 |
|---|---|---|---|---|
| 1 | 路径常量解析 | 导入 `tic_utils` 打印 8 个目录常量 + marker | 全部指向 `/home/liuyang/文档/technical-intelligence/…` 且 `exists=True` | **通过** |
| 2 | 脚本语法 | `python3 -m py_compile *.py`（12 个文件） | 全部通过 | **通过** |
| 3 | 日报生成（渲染+归档） | 沙箱 `TIC_ROOT=<copy>` 跑 `--rerender-from … --dry-run` | 读归档 JSON → 渲染 → 写 `daily/2026/tic-daily-2026-11-23.md`，未发布，exit 0 | **通过** |
| 4 | 日报完整采集→发布 | 需真实抓取 + 模型调用 + 发布到 Memos | 未执行（会重复发布/消耗额度）；交由 2026-11-24 09:10 定时任务实测 | **未验证** |
| 5 | 周报读取本周/上周日报 | 沙箱跑 `tic_weekly_report.py --dry-run` | 首次 **失败**（schema 崩溃）→ 修复后成功：合格条目 6 条，产出 `weekly/2026/tic-weekly-2026-11-17-to-2026-11-23.md`（7,243 B），未发布 | **通过（修复后）** |
| 6 | 月报读取历史数据 | 沙箱 + 假 HOME 跑 `tic_monthly_research.py --month 2026-11 --dry-run` | 读到本月全部日报索引，产出 md（10,269 B）+ json（104,423 B），未发布，真实 KB 未被写入 | **通过** |
| 7 | 周报/月报真实发布到 Memos | 会新建 memo，违反「不重复发布」约束 | 未执行 | **未验证** |
| 8 | Memo 格式校验（服务端） | `POST /api/v1/markdown:parse` 实测表格解析 | HTTP 200，AST 含 `TABLE` | **通过** |
| 9 | Memo 发布配置（凭据/基址） | `load_memos_credentials()` | 基址 `http://47.80.8.135:5230/api/v1`，token 存在（不回显） | **通过** |
| 10 | Memo 旧件 readback | GET 已发布 memo | **部分失败**：`TYpwKPF2qVnMsRjDMDZnwa`（今日 12:01）→ 200；`bNMHhPpCNCPFom8YZ5R4XN`（今日 08:03）、`EPTUZckDjdw5oE6PtvowYg`（07:57）→ 404；`GET /memos` 返回空列表 | **失败（环境，非迁移引入）** |
| 11 | 质量测试套件 | 沙箱跑 `tic_quality_tests.py` | 60/60 通过（含评分、门禁、接地校验） | **通过** |
| 12 | 格式测试套件 | 沙箱跑 `tic_format_tests.py` | 39/41 通过；失败 2 项为 live Memo readback（依赖第 10 项的 404 旧 memo） | **部分通过（2 项受环境影响）** |
| 13 | 运行自检 | 真实根跑 `tic_run_check.py`（含/不含 `--skip-tag-check`） | exit 0；正确识别新路径日报；如实告警「周报未发布 / 周报本地文件缺失」 | **通过** |
| 14 | Cron 路径与重复 | 解析 `jobs.json` | 4 个 TIC 任务：脚本无重复、cron 表达式未变（09:10 / 09:30 周一 / 10:00 每月 1 日 / 21:30）、全部 enabled、`next_run_at` 正常、无任何旧路径 | **通过** |
| 15 | TIC 内部链接 | 解析迁移后 md 的相对链接 | 1 条相对链接，全部可解析，0 断链 | **通过** |
| 16 | 知识沉淀闸门 | 对真实候选跑 `kb-intake-check.py` | `rc=0`（error 0 / warn 0 / info 1，结论「可以入库，需人工判断」） | **通过** |
| 17 | KB 索引一致性 | `_tools/kb-index.py check` | exit 0，仅历史迁移条目的既有 ℹ️ 豁免提示 | **通过** |
| 18 | KB 残留引用 | `grep -rn "technical-intelligence"`（排除 `.git`/`_archive`） | 仅剩：更新后的 `~/文档/…` 新路径、LOG 历史行、`_inbox` 历史日志 | **通过** |

### 6.1 关于 Memos 旧件 404 的说明

Memos 实例可达、token 有效、`markdown:parse` 正常，但**今日 08:03 及更早发布的 memo 返回 404，
`GET /api/v1/memos` 返回空列表**，而 12:01 发布的 memo 可正常读出。
这说明实例侧的数据在 08:00–12:00 之间发生过变化（清理/重建），**与本迁移无关**（凭据、基址、调用代码均未变）。
副作用：`tic_run_check.py` 的标签校验会持续告警、格式测试 T3.7/T3.8 会失败。
建议人工确认 Memos 实例数据状态后，再判断是否需要重发历史日报。

---

## 7. 未完成事项与风险

| 级别 | 事项 | 说明 / 建议 |
|---|---|---|
| 高 | **周报 W48 尚未真实产出** | 今日 09:30 那次因 schema 缺陷失败且被 nohup 静默。修复已就位，但未真实发布（避免重复发布）；会在 2026-11-30 09:30 或人工触发时产生 |
| 高 | **runcheck runner 同样存在静默失败模式** | `nohup … &` + `exit 0` 会让 Cron 永远显示 ok；发现问题的唯一途径是 run_check 自己的退出码。建议后续统一改为同步执行或写状态文件（本次未改，属业务逻辑变更） |
| 中 | **TIC 无独立备份机制** | TIC 已不在 KB 快照范围（KB 每日 03:30 快照只覆盖 `~/文档/hermes`）。当前仅有人工迁移备份。建议另立 TIC 快照任务（需先确认，不擅自新增 Cron） |
| 中 | **Memos 旧 memo 404** | 见 §6.1。影响 run_check 告警与 2 项格式测试，不影响发布与幂等（幂等只依赖本地 marker） |
| 中 | **Git 索引中 39 条 TIC 路径为 `AD`** | 暂存区仍记录这些文件、工作区已无。**未执行任何 Git 写操作**，交由用户决定：`git add -A` 会把迁出落成删除提交；或先 `git rm --cached -r technical-intelligence` 再自行提交 |
| 低 | 周报 JSON 索引仍在 `indexes/weekly/<年>/`、正文在 `weekly/<年>/` | 迁移前既有设计，保持不变 |
| 低 | `_inbox/2026-11/tic-kb-intake-check-2026-11.log` 含旧路径 | 历史日志，保留 |
| 低 | `~/.hermes/scripts/tic/_backup/20261123-115141/tic_utils.py` 仍是旧路径 | 回滚备份，故意不动 |
| — | 未执行：`git add` / `git commit` / `git push` | 按治理规则由用户决定 |

---

## 8. 最终目录结构

```
/home/liuyang/文档/technical-intelligence/          # 独立档案库（非 Git 仓库，不在 hermes-kb 内）
├── README.md                                       # 新增：目录/运行/备份现状
├── TIC-KB-BOUNDARY.md                              # 新增：与 hermes-kb 的沉淀边界契约
├── TIC-MIGRATION-REPORT.md                         # 本报告
├── PROJECT-ACCEPTANCE.md
├── QUALITY-IMPROVEMENT-REPORT.md
├── MEMO-FORMAT-FIX-REPORT.md
├── CONFIG/{sources,taxonomy,scoring-rules,schedules}.md
├── daily/2026/tic-daily-*.md                       # 11 份（含 R1/R2 修订版）
├── weekly/2026/                                    # 空（待首次周报落地）
├── monthly/2026/tic-monthly-research-2026-11.{md,json}
├── research/{AI,FinTech,Java,Industry}/            # 空（专题归档位）
├── inbox/                                          # 空（质量门禁拦下的产物）
├── _inbox/                                         # 空（待处理素材）
├── indexes/
│   ├── daily/2026/tic-daily-*.json                 # 11 份（周报/月报数据源）
│   ├── weekly/2026/                                # 空
│   ├── posted-memos.json                           # 幂等标记
│   ├── google-news-resolve-cache.json              # 从 Git 索引恢复
│   ├── llm-analysis-cache.json                     # 从 Git 索引恢复
│   └── translation-cache.json                      # 从 Git 索引恢复
├── logs/tic-daily-*.runlog.json                    # 4 份
└── _backup/20261123-132000/tic-daily-2026-11-23.json.CORRUPTED-empty
```

包含：43 个文件、22 个子目录（原 37 + 新文档 3（README / 边界契约 / 本报告）+ 恢复缓存 3）。

---

## 9. 后续知识沉淀机制

边界与操作细节见同目录 [`TIC-KB-BOUNDARY.md`](TIC-KB-BOUNDARY.md)，要点：

1. **日报/周报/月报不自动整体入库**——TIC 脚本只允许写 `~/文档/hermes/_inbox/<YYYY-MM>/`。
2. **高价值内容成为候选**：月报流程自动生成 `TIC-月报-YYYY-MM-<主题>.md`（已实现，本次实测闸门 `rc=0`）。
3. **候选保留溯源**：frontmatter 必含 `source`（含 TIC 报告路径）、`source_date`，正文含原始链接。
4. **入库前查重与长期价值判断**：先查 `INDEX.md` + `rg`，命中即扩写（bump `updated`），不新建重复条目。
5. **走既有治理流程**：`kb-intake-check.py`（闸门）→ 对应 Profile owner 审核落盘 → `default` 独占登记 `INDEX.md`/`LOG.md` → `kb-index.py gen`。
6. **禁止绕过治理**：TIC 不得直接写正式知识区；不得 `git add -A`、自动 commit/push。
7. **不沉淀噪声**：新闻/短期事件/未验证判断不转长期知识；事件类内容优先沉淀为方法、机制、踩坑经验。

本次迁移本身也按此机制落地：TIC 侧写 `TIC-KB-BOUNDARY.md`/`README.md`，KB 侧只追加 `LOG.md` 一节并更新 2 篇既有知识条目的路径引用，未新增 KB 条目、未改治理规范。

---

## 10. 交付确认

- TIC 已成为独立运行的情报档案系统：`~/文档/technical-intelligence/`，自带 README + 边界契约，脚本/调度/发布链路全部指向新位置。
- hermes-kb 不再承担情报归档职责：目录已移出（原件存档于备份区），仅保留 2 条方法类长期知识与候选区中的 1 份候选。
- 受控沉淀机制可用：`_inbox` 候选 + `kb-intake-check.py` 实测 `rc=0`。
- 未执行任何 Git 写操作；未新增/改动 Cron；未删任何情报原件；未记录任何 token/密码。
