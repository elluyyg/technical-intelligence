# TIC ↔ hermes-kb 知识沉淀边界

> 生效日期：2026-11-23（随 TIC 从 hermes-kb 迁出为独立档案库同时建立）
> 本文件是 TIC 侧的边界契约；hermes-kb 侧的权威规范仍以其 `SCHEMA.md` / `KNOWLEDGE_RULES.md` / `AGENTS.md` 为准。
> 两者冲突时，**以 hermes-kb 的规范为准**——TIC 无权解释或放宽知识库的入库规则。

## 1. 职责划分

| 系统 | 位置 | 保存什么 | 不保存什么 |
|---|---|---|---|
| TIC 独立档案库 | `~/文档/technical-intelligence/` | 原始情报、日报、周报、月报、专题研究、趋势观察记录、历史分析与剔除留痕 | 长期知识条目（技术原理/架构决策/选型/方法论） |
| hermes-kb | `~/文档/hermes/` | 经过筛选、验证、审核的长期知识 | 情报原始素材、日报/周报/月报正文、未经验证的判断 |

TIC 不再位于知识库目录内，也不通过软链接伪装成知识库子目录。
知识库的每日快照、索引重建、体检、Git 审计**不再覆盖 TIC 内容**，反之 TIC 的运行产物也不进知识库的版本库。

## 2. 七条沉淀原则（可执行化）

| # | 原则 | 落地规则 |
|---|---|---|
| 1 | 日报/周报/月报**不自动整体**写入知识库 | 任何自动化任务都不得在正式知识区（`技术/`、`学习/`、`生活/`、`理财/`、库根）创建或改写条目；TIC 脚本只允许写 `_inbox/` |
| 2 | 高价值内容可形成**知识候选** | 候选由月报流程生成（`tic_monthly_research.py` 的第 5 步），文件名 `TIC-月报-YYYY-MM-<主题>.md` |
| 3 | 候选必须保留**来源报告路径、日期、原始来源链接** | frontmatter 至少含 `source`（含 TIC 报告路径）、`source_date`、正文含原始链接；缺任一项不得进入审核 |
| 4 | 入库前做**去重与长期价值判断** | 先查 `INDEX.md` 与 `rg`，命中同类条目则扩写既有条目而非新建；短期新闻、单次事件、未验证判断不构成长期知识 |
| 5 | 正式入库走知识库**既有 Intake/审核/权限/日志流程** | 候选放 `~/文档/hermes/_inbox/<YYYY-MM>/`，跑 `python3 _tools/kb-intake-check.py <候选> --kb ~/文档/hermes`，`rc=0` 才可提交审核；落盘由对应 Profile owner 执行，`INDEX.md` 由 `default` 独占登记，随后追加 `LOG.md` |
| 6 | 不允许 TIC **绕过治理**直接写正式知识库 | TIC 脚本对正式知识区的写操作是红线；`kb-intake-check.py` 只是闸门，不代替人工判断 |
| 7 | 不把**大量新闻/短期事件/未经验证判断**沉淀为长期知识 | 评分 ≥ 阈值且读到原文（`FULL_TEXT`/`PARTIAL_TEXT`）只是候选门槛，不等于知识价值；事件类内容优先沉淀为「方法/机制」，而非事件本身 |

## 3. 标准沉淀动作（人工触发，不自动）

```
TIC 月报/专题产出
  → 选题：是否属于可复用知识（原理 / 架构决策 / 选型 / 方法论 / 踩坑）
  → 查重：INDEX.md + rg（命中即扩写，bump updated，不新建）
  → 写候选：~/文档/hermes/_inbox/<YYYY-MM>/TIC-<类型>-<日期>-<主题>.md
  → 闸门：kb-intake-check.py rc=0（输出落同目录日志）
  → 审核：对应 Profile owner 判断长期价值
  → 落盘：owner 写入自己写域；default 登记 INDEX.md / LOG.md，跑 kb-index.py gen
  → 禁止：TIC 脚本直接写入正式知识区；禁止 `git add -A` / 自动 commit / 自动 push
```

## 4. 现有机制复用清单（不重复建设）

| 机制 | 位置 | TIC 侧用法 |
|---|---|---|
| 候选区 | `~/文档/hermes/_inbox/<YYYY-MM>/` | 月报自动写候选（已实现） |
| 入库闸门 | `~/文档/hermes/_tools/kb-intake-check.py` | 月报调用，输出 `tic-kb-intake-check-<YYYY-MM>.log` |
| 索引真源 | `~/文档/hermes/INDEX.md` | 只读查重；登记由 `default` 独占 |
| 派生索引 | `90_Index/`（`kb-index.py gen` 生成） | 只读 |
| 日志 | `~/文档/hermes/LOG.md` | 只读；迁移/沉淀记录由对应 Profile 追加 |
| Skill | `~/.hermes/skills/devops/technical-intelligence-tic/` | 记录 TIC 运行与格式契约 |

## 5. 已知边界与风险

- TIC 脚本对 `_inbox/` 的写入是**每次月报运行都会发生**的行为；同一主题月内重跑会覆盖同名候选文件。
  候选文件属草稿区，被覆盖前若已进入审核，应在审核记录中保留当时的副本。
- 候选闸门 `kb-intake-check.py` 只做静态检查，**不判断技术结论是否正确**；
  事实核验仍在 TIC 的原文证据门禁环节，两者不可互相替代。
- 知识库快照不覆盖 TIC，TIC 的完整性依赖其自身归档纪律（见 `README.md`「备份现状」）。
