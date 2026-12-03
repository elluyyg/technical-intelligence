# Hermes Technical Intelligence Center（TIC）PROJECT-ACCEPTANCE

> 生成日期：2026-11-22

## 1. 总体建设结论
已在现有 Hermes 环境中完成 **TIC 技术情报中心**的落地实现：
- 新增一套长期运行的技术情报采集→评分→本地归档→Memo 发布→历史聚合（周/月）→运行检查体系。
- 重点复用现有：Hermes Cron 调度框架、现有 Memos 发布 API（读取既有脚本的 MEMO_API / MEMO_TOKEN）、Hermes 的定时治理/日志机制。
- 本次上线受外部模型配额影响，**TIC 的“内容提炼/趋势分析”采用可审计的启发式归纳**（不调用外部大模型配额），仍满足日报/周报/月报结构、去重与来源链接保留。

## 2. 实际完成的功能（已实测）
- ✅ 四大领域（AI / 金融科技 / Java / 行业动态）RSS 采集
- ✅ 基于来源类型/标题关键词/时间距离的评分机制（Score 公式）
- ✅ 本地 Markdown 持久化归档（daily / weekly / monthly）+ JSON 归档（用于周/月聚合）
- ✅ Memo 发布（Memos API：POST /api/v1/memos + 读回验证 TIC-ID）
- ✅ 周报：从历史 daily JSON 聚合并回答 7 个指定问题（启发式）
- ✅ 月度专题研究：基于本月关键词聚类，生成专题报告（包含 1~11 节结构）
- ✅ 情报运行检查脚本：按 daily/weekly/月度 marker + 本地文件存在性进行检查
- ✅ hermes-kb 集成（候选知识）：月度研究生成 **_inbox 候选条目**，并对其运行 `kb-intake-check.py`（rc=0）

## 3. 新增及修改文件
### 3.1 新增目录/配置（技术情报库目录）
- `technical-intelligence/CONFIG/taxonomy.md`
- `technical-intelligence/CONFIG/sources.md`
- `technical-intelligence/CONFIG/scoring-rules.md`
- `technical-intelligence/CONFIG/schedules.md`

### 3.2 新增脚本（TIC 实现）
- `~/.hermes/scripts/tic/tic_utils.py`
- `~/.hermes/scripts/tic/tic_daily_report.py`
- `~/.hermes/scripts/tic/tic_weekly_report.py`
- `~/.hermes/scripts/tic/tic_monthly_research.py`
- `~/.hermes/scripts/tic/tic_run_check.py`

### 3.3 新增脚本（Cron runner 包装器）
- `~/.hermes/scripts/hermes-tic-daily-runner.sh`
- `~/.hermes/scripts/hermes-tic-weekly-runner.sh`
- `~/.hermes/scripts/hermes-tic-monthly-runner.sh`
- `~/.hermes/scripts/hermes-tic-runcheck-runner.sh`

### 3.4 新增/生成的情报归档文件（本次验证用）
- `technical-intelligence/daily/2026/`（多份 daily + JSON；含 TEST）
- `technical-intelligence/indexes/weekly/2026/`（含 TEST）
- `technical-intelligence/monthly/2026/`（含 TEST + json）
- `technical-intelligence/indexes/posted-memos.json`

### 3.5 hermes-kb 候选知识（_inbox，非正式知识区）
- `文档/hermes/_inbox/2026-11/TIC-月报-2026-11-AIAgent与企业工具治理.md`
- `文档/hermes/_inbox/2026-11/tic-kb-intake-check-2026-11.log`

## 4. 新增 Cron（已生效，不覆盖既有任务）
- 每日：**TIC 每日情报（技术情报中心）**
  - job_id：`3e09880ead7a`
  - schedule：`10 9 * * *`
- 每周：**TIC 每周趋势分析（技术情报中心）**
  - job_id：`8753b04d61e6`
  - schedule：`30 9 * * 1`
- 每月：**TIC 月度专题研究（技术情报中心）**
  - job_id：`19419449df6d`
  - schedule：`0 10 1 * *`
- 运行检查：**TIC 运行检查（技术情报中心）**
  - job_id：`31942cf62661`
  - schedule：`30 21 * * *`

## 5. 现有任务复用情况
- ✅ 复用 Hermes Cron 调度能力（四个新增 job 均为 `--no-agent`，避免 agent 重复触发与空内容投递问题）。
- ✅ 复用现有 Memos 发布管道：新脚本运行时从既有 `~/.hermes/scripts/morning-news.py` / `weibo_hot.py` 读取 `MEMO_API/MEMO_TOKEN`，避免在 TIC 新代码中固化额外凭据。
- ✅ 复用 Memos 发布成功判定方式：脚本内完成创建后读回校验，确认正文包含 TIC-ID。
- ✅ 复用本地归档与索引逻辑思路（同样写入 `technical-intelligence/`，不改动 hermes-kb 正式知识区）。

## 6. Memo 发布测试结果（已实测，且做了读回校验）
> 验证方式：脚本创建后执行 `memo_get(memo_id)` 并检查返回的 content 中包含 `TIC-ID`。

- ✅ 每日（TEST）：
  - 本地文件：`technical-intelligence/daily/2026/tic-daily-2026-11-22-TEST.md`
  - Memo URL：`http://47.80.8.135:5230/m/76yXAsDMU2247eykEEQjbm`
- ✅ 每周（TEST）：
  - 本地文件：`technical-intelligence/indexes/weekly/2026/tic-weekly-2026-11-16-to-2026-11-22-TEST125937.md`
  - Memo URL：`http://47.80.8.135:5230/m/4JEb9iJpvpQF6hSTP4PmsE`
- ✅ 每月（TEST）：
  - 本地文件：`technical-intelligence/monthly/2026/tic-monthly-research-2026-11-TEST.md`
  - Memo URL：`http://47.80.8.135:5230/m/DwCqQ7ZT6V29afMc32fT3n`

## 7. 四大领域采集测试结果（日报维度）
- 测试日报：2026-11-22（TEST）
- 采集/有效/分布：
  - 今日采集数量：21
  - 有效情报数量：8
  - 重点情报数量：8
  - 四大领域分布：AI：2；金融科技：2；Java：2；行业动态：2
- 每条均保留：
  - 标题
  - 核心结论（基于标题/摘要首段归纳，并提示回看原始链接核对）
  - 原始链接（RSS link）

## 8. 日报 / 周报 / 月报 流程测试结果
- ✅ 日报：采集→评分→选取→生成 Markdown→写入 daily JSON→发布 Memo→读回校验
- ✅ 周报：读取 daily JSON→按领域取 top（去重）→生成周报结构→生成 weekly Markdown+JSON→发布 Memo→读回校验
- ✅ 月报：读取近 30 天 daily JSON→关键词聚类选 1~2 主题→抓取主题 RSS→生成 1~11 节专题报告→发布 Memo→读回校验；同时生成 hermes-kb 候选 _inbox 条目并运行 `kb-intake-check.py`（rc=0）

## 9. hermes-kb 集成情况（非正式区）
- ✅ 已完成：月度研究自动生成 **_inbox 候选条目**，供后续人工/既有治理流程落库。
- ✅ 已完成：对候选条目运行 `python3 _tools/kb-intake-check.py`，结果：
  - `rc=0`（成功通过，日志见 `_inbox/2026-11/tic-kb-intake-check-2026-11.log`）
- ⚠️ 未完成（本阶段暂未触发自动落库）：
  - TIC 不会自动把候选写入正式知识区（符合“不得自动向正式知识区入库”的约束）。

## 10. 安全与权限检查
- ✅ 未修改/覆盖现有 Cron（新增 4 个 job，ID 唯一）。
- ✅ 未执行 Git commit/push/add。
- ✅ 不在报告/日志中输出 Memos token/凭据。
- ✅ Memos 发布做了读回校验（content 包含 TIC-ID）。
- ✅ 知识库落盘：仅写入 `_inbox`，并通过 `kb-intake-check.py` 做只读闸门验证。

## 11. 未完成事项及原因（需要后续增强）
| 验收项 | 结论 | 说明 |
|---|---|---|
| 重要技术事件触发专项研究 | 部分完成 | 当前仅做了日/周/月聚合；“事件触发即刻专项研究”的规则与触发链路未在本次实现。 |
| 领域标签命中后的“对现有架构影响”专门分析维度 | 部分完成 | 周报/月报加入了架构影响的通用建议，但未严格按标签体系增加结构化“PoC/兼容风险/生产适配”维度。 |
| 每条“核心结论”达到高精度事实抽取 | 部分完成 | 由于外部模型配额在本轮不可用，本次采用启发式归纳（仍保留原始链接），后续可在模型配额恢复后升级为证据约束总结。 |

## 12. 日常运行方式
- Cron 已接管：
  - 每日 09:10 跑日报采集与发布
  - 每周一 09:30 跑周报
  - 每月 10:00 跑月度专题
  - 每日 21:30 跑运行检查
- 本地归档位置：
  - `technical-intelligence/daily/`
  - `technical-intelligence/indexes/weekly/`
  - `technical-intelligence/monthly/`
  - `technical-intelligence/indexes/posted-memos.json`

## 13. 后续优化建议
1. 在模型配额恢复后，把“核心结论/技术原理/对比/企业实践”从启发式升级为“证据约束生成 + URL 白名单验证”。
2. 引入“重要事件触发专项研究”规则：CVE/重大漏洞、Spring Boot major release、Nacos major、交易所监管公告等关键字→立即触发单独研究与 Memo。
3. 增强去重：跨天同事件合并（用 link 指纹/标题归一化 + 简短哈希）。
4. 更严格的“与现有架构影响”维度：对命中标签生成：值得关注/是否 PoC/升级兼容风险/生产成熟度/等待成熟度策略。

## 14. Git 工作区状态（不含 commit/push）
> 说明：本项目未执行自动 commit/push。当前仓库有历史未提交变更；请用户决定是否统一整理。

- 本次 TIC 新增的文件路径：见第 3 节。
- 你可以在执行发布前运行：
  - `git -C /home/liuyang/文档/hermes status --porcelain`
  - `git -C /home/liuyang/文档/hermes diff --name-only`

当前 `git status --porcelain`（用于审计，未做 commit/push）：

```text
M .hermes/skills/personal-knowledge-base/references/kb-commit-and-push.md
 M 90_Index/MASTER_INDEX.md
 M 90_Index/RELATIONS.md
 M 90_Index/TOPICS.md
 M INDEX.md
 M LOG.md
 M SCHEMA.md
?? _archive/
?? _inbox/
?? _tools/README-kb-daily-curation.md
?? _tools/kb-daily-curation.py
?? _tools/tests/kb-daily-curation.selftest.py
?? _tools/tests/stub-curation-agent.py
?? technical-intelligence/
?? 技术/运维/Hermes-五-Profile-Token-消耗治理与上下文优化.md
?? 技术/运维/SKILL-文档照抄即报错缺陷的四项机械自查.md
```
