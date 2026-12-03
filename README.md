# TIC 技术情报中心（Technical Intelligence Center）

独立运行的技术情报档案系统。**自 2026-11-23 起从 hermes-kb（`~/文档/hermes`）迁出**，
不再是知识库的子目录，也不再与知识库共用 Git 仓库。

- 根目录：`~/文档/technical-intelligence/`（脚本默认值；可用 `TIC_ROOT` 环境变量覆盖）
- 代码位置：`~/.hermes/scripts/tic/`（未随档案迁移，仍由 Hermes 脚本目录托管）
- 调度：Hermes Cron，5 个 `no_agent` 脚本任务（见 `CONFIG/schedules.md`）
- 发布：Memos（`http://47.80.8.135:5230`），凭据来自 `~/.hermes/.env`，不落本目录

## 目录结构

| 目录 | 内容 | 归属 |
|---|---|---|
| `CONFIG/` | 情报中心配置：`sources.md`（源清单）、`taxonomy.md`（领域分类）、`scoring-rules.md`（评分规则）、`schedules.md`（调度说明） | TIC |
| `daily/<YYYY>/` | 每日情报日报（`tic-daily-YYYY-MM-DD.md`，含 `-R1/-R2` 修订版） | TIC |
| `weekly/<YYYY>/` | 每周趋势分析（`tic-weekly-<start>-to-<end>.md`） | TIC |
| `monthly/<YYYY>/` | 每月专题研究（`tic-monthly-research-YYYY-MM.md|json`） | TIC |
| `research/{AI,FinTech,Java,Industry}/` | 专题研究（按领域归档） | TIC |
| `inbox/` | 质量门禁未通过、被拦下的产物（`.quality_error.json` 等），待人复核 | TIC |
| `_inbox/` | 待处理的原始情报素材（人工投放区） | TIC |
| `indexes/daily/<YYYY>/` | 日报归档 JSON（周报/月报的数据源） | TIC |
| `indexes/weekly/<YYYY>/` | 周报归档 JSON | TIC |
| `indexes/posted-memos.json` | 发布幂等标记（`{posted: {tic_id: {memo,url,ts}}}`） | TIC |
| `logs/` | 运行日志（`*.runlog.json`、质量测试结果） | TIC |
| `_backup/` | 本地历史产物备份（如损坏的归档文件） | TIC |
| `_archive/` | 预留：过时归档（不删除，只归档） | TIC |

## 运行方式

四个业务任务均由 `~/.hermes/scripts/hermes-tic-*-runner.sh` 包装 `~/.hermes/scripts/tic/*.py`：

| 任务 | 脚本 | 调度 | 日志 |
|---|---|---|---|
| 日报 | `tic_daily_report.py --publish` | 每日 09:10 | `/var/log/tic_daily.log` |
| 周报 | `tic_weekly_report.py --publish` | 每周一 09:30 | `/var/log/tic_weekly.log` |
| 月报 | `tic_monthly_research.py --publish` | 每月 1 日 10:00 | `/var/log/tic_monthly.log` |
| 运行检查 | `tic_run_check.py` | 每日 21:30 | `/var/log/tic_runcheck.log` |

手工重渲染（不采集、不调用模型、不发布）：

```bash
TIC_ROOT=~/文档/technical-intelligence /usr/bin/python3 ~/.hermes/scripts/tic/tic_daily_report.py \
  --rerender-from ~/文档/technical-intelligence/indexes/daily/2026/tic-daily-YYYY-MM-DD.json \
  --date YYYY-MM-DD --dry-run
```

## 与 hermes-kb 的边界

本目录保存**原始情报与派生报告**（日报/周报/月报/专题/趋势记录/历史分析）。
长期知识（技术原理、架构决策、技术选型、实践经验）归 hermes-kb。
沉淀规则与操作步骤见 [`TIC-KB-BOUNDARY.md`](TIC-KB-BOUNDARY.md)。

## 备份现状（重要）

- 本目录**不在任何 Git 仓库内**，也没有独立的定时备份任务。
- hermes-kb 的每日 03:30 快照（`kb-snapshot.sh`）只覆盖 `~/文档/hermes`，**不包含本目录**。
- 迁移时的人工备份：`~/.hermes/backups/tic-migration-20261123-141720/`
  （`technical-intelligence.tar.gz` + 迁移前 KB 原始目录树 + 脚本/Skill/Cron/KB 关键文件副本）。
- 若需要长期保护，建议另立快照任务（不与知识库快照混用）；当前**未创建**，属已知缺口。

## 历史文档

- `PROJECT-ACCEPTANCE.md` — 2026-11-22 上线验收
- `QUALITY-IMPROVEMENT-REPORT.md` — 2026-11-23 原文证据门禁与质量整改
- `MEMO-FORMAT-FIX-REPORT.md` — 2026-11-23 Memo 正文格式整改
- `TIC-MIGRATION-REPORT.md` — 2026-11-23 从 hermes-kb 迁出的迁移报告
