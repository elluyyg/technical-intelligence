# TIC 每日技术情报质量优化与 Memo 发布整改报告

> 本报告为 **2026-11-23 第二轮专项整改**（在 2026-11-22 首轮整改基础上继续深化）。
> 2026-11-22 的首轮报告已备份到 `/home/liuyang/.hermes/cache/scratch/tic-backup-20261123_073614/QUALITY-IMPROVEMENT-REPORT.md`，本文件为其覆盖版本。

- 生成日期：2026-11-23（Asia/Shanghai）
- 整改范围：`/home/liuyang/.hermes/scripts/tic/`（流水线脚本）、`/home/liuyang/文档/hermes/technical-intelligence/`（报告与配置）、Hermes cron（TIC 每日 / TIC 运行检查）
- 备份：整改前全部脚本与配置已备份到 `/home/liuyang/.hermes/cache/scratch/tic-backup-20261123_073614/`（可回滚）
- 本次未执行任何 `git add` / `git commit` / `git push`，未删除任何历史 Memo 或历史报告

---

## 1. 原有日报问题诊断

### 1.1 被检查的原始日报

| 对象 | 标识 | 链接 |
|---|---|---|
| 2026-11-22 首版 | TIC-D-20261122 | http://47.80.8.135:5230/m/jnZHQGRGhhPrrYiMjk3CrY |
| 2026-11-22 英文翻译修订版（用户指定检查对象） | TIC-D-20261122-TR1 | https://edmond.qzz.io/m/E2WTqcLSdmikU5XU2zSyNf |

两份 Memo 已通过 Memos API 实际读取正文逐条核对（非凭印象判断）。

### 1.2 逐条问题清单

| # | 问题 | 实测证据 | 根因（代码级） |
|---|---|---|---|
| P1 | **没有真正读原文** | Seata v2.6.0 / v2.1.0、OPA v1.21.0 / v1.22.4 四条的「核心事实」全部是 `Release V2. 6. 0 · apache/incubator-seata · GitHub Skip to content Navigation Menu Sign in Products Platform GitHub Repository hosting, code review, and collaboration Copilot AI coding agent…` —— 这是 GitHub 页面导航栏，不是 release notes | `fetch_url_text_and_meta()` 里 GitHub Release API 取不到内容时静默回退到 HTML 抓取；HTML 页面由 JS 渲染且带大量导航文案，`extract_main_content()` 的块级抽取把 `<li>` 里的导航菜单也当成正文 |
| P2 | **内容空洞、模板化** | 4 条技术解读全部是同一句：`原文可见 Agent/工具调用/检索增强等关键词，倾向于体现"能力编排 + 工具执行/数据检索"的工程链路。`；影响分析全部是 `影响力评分为中等：更适合先做验证或跟踪，而非直接替换既有方案。` | `_make_technical_interpretation()` / `_make_impact_analysis()` 完全是关键词命中后的固定句，没有任何模型分析环节 |
| P3 | **分类不准确** | `open-policy-agent` 被判成 Agent → OPA 版本发布进入「行业动态」，并被标注 `涉及技术：Agent`、关联到「Agent 微服务/工具编排」 | `classify_domain_final()` 用 `'agent' in text` 子串匹配，没有词边界 |
| P4 | **评分没有依据** | Seata v2.6.0 得分 88.8（R=100 I=100 T=55 A=100 C=85）；其「核心事实」只有一行 `Release V2. 6. 0` | `score_item_v2()` 把关键词命中数直接折算成分数，与内容价值无关；`T=55` 是「发布时间未知」的固定值 |
| P5 | **无真正技术研判** | 「今日技术研判」5 行全是条件句：`若同一组件/协议在不同域反复出现，可优先形成"架构组件—治理—评测/落地"闭环验证` | `build_daily_markdown()` 里这 5 行是硬编码模板，不依赖当天数据 |
| P6 | **跟踪事项不可执行** | 6 条跟踪事项的「跟踪原因」直接复制了影响分析模板句，`MCP`/`Spring`/`Agent` 各重复 2 次 | 跟踪事项由 `tech_tags[0]` + `impact_analysis[0]` 拼装 |
| P7 | **报告格式/编号/链接不统一** | 章节名为「一、今日情报概览」（要求为「一、今日概览」）；条目标题为 `V2.6.0`（只有版本号，看不出是哪个项目）；无编号（要求 `1. 标题`） | `build_daily_markdown()` 旧模板 |
| P8 | **Memo 无统一标签** | 两份 Memo 正文中 `grep "#技术情报"` 结果为空 | `memo_create(md)` 直接发布旧模板 Markdown，无标签注入 |
| P9 | **金融科技长期为空** | 概览写「金融科技：0」，`indexes/daily/2026/tic-daily-2026-11-22.json` 中 `debug.FinTech.candidates = 0` | FinTech 域只配了 `export.arxiv.org/rss/q-fin`，该 RSS 在周末/非公布时段返回空 channel（2026-11-23 实测 0 条） |
| P10 | **概览数字失真** | 概览写「原文成功获取数量：82」，而候选总数也是 82 —— 说明**没有一条被真正判为未获取** | `total_full_or_partial` 在股票评级过滤之前累加，且阅读状态只看文本长度（导航栏 > 2200 字符即判 FULL_TEXT） |
| P11 | **陈旧条目混入** | Seata v2.6.0 实际发布于 2026-02-10，v2.1.0 更早，OPA v1.21.0 与 v1.22.4 是同仓库相邻补丁 —— 全部以「发布时间：未知」进入 2026-11-22 日报 | Atom `<updated>` 是 ISO8601，`parse_datetime_maybe()` 只用 `email.utils` 解析 → `pub_dt=None` → 日期窗口过滤（默认 30 天）失效 |
| P12 | **同一事件多条并列** | Seata v2.6.0 与 v2.1.0、OPA v1.21.0 与 v1.22.4 同时入选 | 没有事件级去重 |
| P13 | **质量门禁形同虚设** | `tic_run_check.py` 在 2026-11-22 21:30 以退出码 1 失败，报 `daily not posted: TIC-D-20261121`（它检查的是「昨天」的日报） | 运行检查与日报调度（09:10）不对齐，且不校验正文内容/标签 |
| P14 | **周报归档目录错误** | `technical-intelligence/weekly/` 目录为空，全部周报写到了 `indexes/weekly/` | `tic_weekly_report.py` 用了 `INDEX_DIR` 而非 `WEEKLY_DIR` |
| P15 | **发布链路无标签校验** | 发布只 readback 校验 TIC-ID 是否出现 | `memo_create` + 单项 readback |

---

## 2. 原有系统及任务盘点

### 2.1 目录与文件

```
/home/liuyang/文档/hermes/technical-intelligence/
├── CONFIG/            scoring-rules.md, taxonomy.md, sources.md, schedules.md
├── daily/weekly/monthly/   报告归档（weekly 目录原本为空，见 P14）
├── indexes/           posted-memos.json（幂等 marker）、daily/weekly/monthly JSON 索引
├── logs/              本次整改新增的运行日志目录
└── QUALITY-IMPROVEMENT-REPORT.md（本次覆盖，旧版已备份）
```

### 2.2 脚本（整改前）

| 文件 | 行数 | 职责 | 状态 |
|---|---|---|---|
| `tic_utils.py` | 1579 | 采集、原文抓取、评分、分类、Memo API、marker | 保留 + 大量修补 |
| `tic_daily_report.py` | 791 | 日报流水线 | **重写** |
| `tic_weekly_report.py` | 545 | 周报 | 修补（归档目录 + 字段兼容） |
| `tic_monthly_research.py` | ~540 | 月报 | 修补（字段兼容） |
| `tic_run_check.py` | 89 | 运行检查 | **重写** |
| `tic_translate.py` | 257 | 英译中 | 保留（周报/月报仍在用） |
| `tic_research.py` | — | 深度研究引擎 | **新增** |
| `tic_quality_tests.py` | — | 验收测试套件 | **新增** |
| `tic_publish_path_test.py` | — | 发布链路验证 | **新增** |

### 2.3 Cron（整改前共 12 个作业，TIC 相关 4 个）

| 作业 ID | 名称 | 调度 | 脚本 | 整改前状态 |
|---|---|---|---|---|
| `3e09880ead7a` | TIC 每日情报 | `10 9 * * *` | `hermes-tic-daily-runner.sh` | 已启用，`completed=0`，从未成功跑过一次 |
| `8753b04d61e6` | TIC 每周趋势分析 | `30 9 * * 1` | `hermes-tic-weekly-runner.sh` | 已启用，从未成功跑过 |
| `19419449df6d` | TIC 月度专题研究 | `0 10 1 * *` | `hermes-tic-monthly-runner.sh` | 已启用，从未成功跑过 |
| `31942cf62661` | TIC 运行检查 | `30 21 * * *` | `hermes-tic-runcheck-runner.sh` | 上次运行退出码 1（误报） |

其余 8 个作业（morning-news、weibo-hot、public-ip-change、KB 索引/体检/快照/沉淀、对话摘要）与本任务无关，**未做任何改动**。

### 2.4 信息源（整改前）

仅 10 个源：arXiv RSS ×3、OpenAI blog RSS、Spring Boot/Framework/Nacos/Seata releases.atom、Kubernetes/Kafka/OPA releases.atom。
**没有任何金融科技源**，也没有一个源带发布日期（除 OpenAI/arXiv）。

### 2.5 Memo 认证

- 接口：`http://47.80.8.135:5230/api/v1`（凭证由 `tic_utils.load_memos_credentials()` 从 `~/.hermes/scripts/morning-news.py`、`weibo_hot.py` 读取，**未新增、未复制、未写入任何新文件**）。
- 有效性已实测：`GET /api/v1/memos/{id}` 返回 200，`POST /api/v1/memos` 可用，`DELETE` 可用。
- **对话中曾提供的旧 Token 未被使用、未被写入任何文件或日志**；本次全部使用既有配置里的凭证。

### 2.6 原有 skill

`~/.hermes/skills/devops/technical-intelligence-tic/SKILL.md`（v0.1.0）已存在，本次在其基础上扩充 v2 契约与 10 条新 pitfall（见 §9.4）。

---

## 3. 实际完成的代码、配置和模板修改

### 3.1 新增：深度研究引擎 `tic_research.py`（约 780 行）

| 能力 | 实现要点 |
|---|---|
| 原文获取（增强版） | GitHub Release 走 `api.github.com/repos/<o>/<r>/releases/tags/<tag>` 取官方 release notes 与 `published_at`；API 失败时 HTML 兜底**只取 `.markdown-body` 容器**；其余页面走块级正文抽取 + 元数据解析 |
| 阅读状态判定 | `FULL_TEXT/PARTIAL_TEXT/ABSTRACT_ONLY/TITLE_ONLY/INACCESSIBLE`，额外增加**导航噪音检测**：正文里 `Skip to main content`/`Navigation Menu`/`Sign in`/`All Features` 等骨架短语占比 ≥ 50% → 直接判 `ABSTRACT_ONLY`，不得进入正式情报 |
| 事实提取与接地校验 | 模型必须为每条核心事实附「原文引用句」；引用句回到原文做归一化子串比对（容忍标点/空白差异，支持分块兜底）；要求**接地比例 ≥ 0.5 且被接地引用 ≥ min(2, 总数)**；不达标 → 让模型用原文重写引用句（一次修复机会）→ 仍不达标则整条降级 |
| 事实 / 推测分离 | 输出结构强制分离：`core_facts`（原文写了什么）/ `tech_analysis`、`impact`、`stack_relations`（我们的判断，使用「可能 / 需验证」措辞） |
| 五维评分 | `Score = 0.25R + 0.25I + 0.20T + 0.15A + 0.15C`，附 `score_reason`（逐维度引用原文依据）；应用阅读状态上限（PARTIAL ≤ 70 / ABSTRACT_ONLY ≤ 50） |
| 交叉核验 | 以情报标题做 Google News 主题检索，统计**不同发布方数量**（只作为「是否孤证」的指标，聚合链接不作正式来源） |
| 当日综合研判 | 基于当天入选情报生成「今日最重要的发现」「四大领域分析」「技术研判」（每条必须带事实 / 趋势 / 影响 / 启示 / 可信程度 + 证据标题引用）「后续跟踪事项」表格；证据不足时如实说明，不硬凑 |
| 事件去重 | 按 `dedupe_key` 归一比对，保留分数最高的一条，其余记入「合并记录」 |
| LLM 缓存 | `indexes/llm-analysis-cache.json`，按 prompt 哈希缓存，避免重复计费 |

### 3.2 重写：日报流水线 `tic_daily_report.py`（791 → 约 900 行）

流程：**发现 → 原文获取 → 事实提取 → 交叉核验 → 专业分析 → 质量评分 → 分类 → 发布 → 跟踪**

- 采集：按领域 × 源读取，每个源带独立 limit；**Atom ISO8601 时间已可解析**（修 P11）。
- 预筛：明确无关内容（娱乐 / 自动驾驶 / 消费类）直接剔除；其余**按相关度打分排序**（标题 +3 / 链接 +2 / 源名 +2 / 描述 +1），不再用「命中任一关键词就留下」的布尔过滤 —— 解决「标题晦涩的重要条目被误杀」。
- 预算：按领域轮转分配分析预算（`--max-analyze`，默认 12），保证金融科技、Java 不被单一领域吃满。
- 门禁：11 项质量门禁（见 §5.3），任一不过 → 写 `.quality_error.json` + 本地草稿、**不发布**（退出码 2）。
- 发布：Memo 正文末尾注入 `#技术情报/yyyy/MM/dd`；readback **同时校验 TIC-ID 与标签**；通过后才写 marker。
- 归档：`daily/<年>/tic-daily-YYYY-MM-DD.md`、`indexes/daily/<年>/*.json`、`logs/tic-daily-*.runlog.json`（**采集 / 原文抓取 / 分析 / 发布 四类错误分开记录**）。
- 修订版：`--revision-of <原TIC-ID>` 自动生成 `-R1/-R2` 编号，正文顶部标注原 TIC-ID、原链接、修订日期，不删除旧 Memo。
- 兼容：日报 JSON 同时写入 v1 字段名（`fetch_status`/`event_overview`/`technical_interpretation`/`stack_correlation`/`follow_up_observations`/`tech_tags`），保证周报、月报脚本不被破坏。
- 标题增强：GitHub Release 的版本号标题自动补项目名（`v4.2.0` → `Spring Boot v4.2.0`）。

### 3.3 修补：`tic_utils.py`

1. `parse_datetime_maybe()` 增加 ISO8601 分支（修 P11）。
2. `fetch_rss()` 改用带浏览器 UA 的会话（修 infoq.cn / baeldung / qbitai 的 403/451 假性不可用）。
3. 新增 `fetch_with_ua_fallback()`：UA 回退链（Chrome → curl）。实测 Payments Dive / Banking Dive 对 Chrome UA 返回 403、对 curl UA 返回 200。
4. `DOMAIN_RSS` 从 10 个源扩到 **44 个实测可用源**，并补齐**金融科技域**（SEC、FCA、欧洲央行、FSB、Payments Dive、Banking Dive、arXiv q-fin.CP/ST）。
5. 新增 `fetch_arxiv_api()`：arXiv RSS 周末为空，改用 API 按 submittedDate 排序。
6. `classify_domain_final()` 关键词改**词边界匹配**（修 P3：`open-policy-agent` 不再命中 `agent`）。
7. 新增 `normalize_daily_item()`：v2 日报条目 → v1 字段名归一（周报 / 月报兼容）。
8. **非标准日期格式兜底**：`parse_datetime_maybe()` 增加 `Thursday, November 19, 2026 - 17:19` 等自定义格式分支。
   根因：FCA 的 `pubDate` 不是 RFC822，标准解析器静默返回 `None` → 整源被当成「无日期」丢弃。
9. **GitHub 匿名 API 限流兜底**（本轮实测暴露）：`api.github.com` 匿名限额 60 次/小时/IP，日报一次要抓十余个 release，
   很容易把额度用完 → API 403 → 发布时间与仓库名丢失。已加兜底：API 失败时从 HTML 的 `<relative-time datetime="...">`
   反解官方发布时间、从 URL 反解仓库名（实测限流状态下 v4.2.0 / v2.1.0 / v2.6.0 均能取到正确官方时间）。
10. **信息源 49 → 70 个**：按当日独立实测结果补入 21 个源（见 §4.1），全部实测「HTTP 200 + 可解析 + 带发布日期 + 链接指向发布方原页」。

### 3.4 重写：运行检查 `tic_run_check.py`

改检查「今天」的日报（与 09:10 调度对齐）、本周 / 上周周报、本月月报、**已发布日报 Memo 正文是否含正确日期标签**、最近 3 天遗留的 `.quality_error.json` / `.error.json`。

### 3.5 修补：周报脚本

- 归档目录 `indexes/weekly/` → `weekly/<年>/`（修 P14），JSON 索引仍留 `indexes/weekly/`。
- 接入 `normalize_daily_item()`。

### 3.6 修补：运行器 `hermes-tic-daily-runner.sh`

```
--publish --date-window-days 3 --limit-each 6 --max-analyze 12 --max-items 6 --min-score 70
```
- 日期窗口从 30 天收紧到 3 天（修 P11：陈旧版本进日报）。
- 阶段日志独立落 `/var/log/tic/tic_daily_<时间戳>.stage.log`，便于区分「采集失败 / 原文抓取失败 / 分析失败 / 发布失败」。

### 3.7 配置文档重写

| 文件 | 变更 |
|---|---|
| `CONFIG/scoring-rules.md` | 写清五维定义、阅读状态与上限表、等级划分、事实接地要求、时效性的实际取值依据；标注「旧版关键词折算已废弃」 |
| `CONFIG/taxonomy.md` | 四个领域的**详细纳入 / 排除规则**（含金融科技「明确排除」清单）、体系关联的硬性原则（无关联就留空、必须点到具体组件） |
| `CONFIG/sources.md` | 44 个实测可用源清单 + 实测不可用清单 + 原因（403/451/404/周末为空/解析失败）+ 抓取原则（UA、arXiv API、GitHub API） |

### 3.8 信息源表扩充（49 → 70）

以独立子任务对 60+ 个候选源做实测（要求 HTTP 状态、条目数、日期字段、条目链接是否为发布方原页），结论并入 `DOMAIN_RSS`：

| 领域 | 新增源 | 价值 |
|---|---|---|
| AI（+4） | LangChain4j Releases、A2A Protocol Releases、NVIDIA Blog、Pinecone Blog | **直接覆盖用户技术体系**：Java AI、A2A 协议、RAG/向量 |
| 金融科技（+6） | Bank of England News、Finastra（金融核心系统）、Open Banking UK、Stripe Engineering、PYMNTS AI、TechCrunch Fintech | **补齐此前为空的金融科技域**，且都是技术/监管一手源 |
| Java（+6） | Spring Authorization Server Releases、Elastic Security Labs、Datadog Security Labs、Snyk Blog、GitHub Advisory Database、Baeldung | 覆盖 **Java 生态安全漏洞** 与用户关注的 Spring Authorization Server |
| 行业动态（+5） | GitHub Blog、Docker Blog、OSChina 开源中国、Solidot、量子位 | 云原生/信创/中文技术动态 |

新增源全部实测：`n=3 dated=3`（条目数、日期字段均正常）。Docker Blog 当日条目即为
「Docker patches Java4Shell and the NGINX HTTP…」——与用户 Java 安全方向直接相关。

---

## 4. 原文获取能力验证

| 验证项 | 方法 | 结果 |
|---|---|---|
| GitHub Release 取官方 release notes | `fetch_original(".../spring-boot/releases/tag/v4.2.0")` | ✅ `FULL_TEXT`，正文 7785 字符，含真实 release notes；`published_time=2026-11-19T22:00:24Z`（官方 API `published_at`） |
| GitHub Release 不再抓到导航栏 | 同上，正文不含 `Skip to content` / `Navigation Menu` | ✅ 通过 |
| 导航噪音页会被降级 | 构造 2151 字符的 GitHub 导航文本 | ✅ 判为 `ABSTRACT_ONLY`（整改前会被判 `FULL_TEXT`） |
| 官方博客正文 | `openai.com/index/perplexity-and-intelligence` | ✅ `FULL_TEXT` |
| Spring 官方博客 | `spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now` | ✅ `FULL_TEXT` |
| 金融科技源 | FCA / 欧洲央行 / FSB / Banking Dive / Payments Dive | ✅ 全部 `FULL_TEXT`（UA 回退后 Payments Dive、Banking Dive 从 403 变为 200） |
| 不可访问如实降级 | SEC 原文（本机出口 IP 被限流） | ✅ 判为 `INACCESSIBLE`、错误 `http_403`，**不生成任何结论** |
| Atom 日期可解析 | GitHub releases.atom | ✅ `2026-11-19 22:00:24+00:00`（整改前为 `None`） |
| 同一事件的重复报道 | `dedupe_events()` | ✅ 3 条 → 保留 2 条，合并记录可追溯 |

---

## 5. 分类、评分和分析规则验证

### 5.1 分类验证

| 用例 | 期望 | 实测 |
|---|---|---|
| Spring Boot release notes | Java 技术栈 | ✅ `Java` |
| OpenAI 博客 | AI 技术 | ✅ `AI` |
| Spring AI release | AI 技术 / Java 技术栈 | ✅ `AI`（并识别出与用户 Spring AI + MCP Server 体系直接相关） |
| 金融监管公告 | 金融科技 **或** 明确剔除理由 | ✅ 模型判定为「金融监管执法新闻，无实质技术内容，与用户关注的技术架构领域关联弱，不建议进入技术日报」—— **这是期望行为**：分类之外还做了价值判断 |
| OPA（open-policy-agent） | 不得因 `agent` 子串命中 Agent | ✅ 词边界匹配后不再误命中 |
| 普通股票评级 | 必须过滤 | ✅ 规则过滤 + 模型 `is_fintech_stock_rating` 双重判定 |

### 5.2 评分验证

| 用例 | 期望 | 实测 |
|---|---|---|
| `PARTIAL_TEXT` 条目 | 封顶 70 | ✅ `score=70` |
| `ABSTRACT_ONLY` 条目 | 封顶 50 | ✅ `score=50` |
| `FULL_TEXT` 条目 | 不封顶 | ✅ `score=80.0` 保持 |
| 等级划分 | 90/75/60/30 → 重点 / 关注 / 一般 / 不入库 | ✅ |
| 评分理由缺失 | 门禁 G4 拦截 | ✅ |
| 越界分数 / 非法领域 | 校验拦截 | ✅ `score_out_of_range:R`、`invalid_domain:Nope` |
| 引用接地 | 伪造引用句必须被识破 | ✅ 真实句可定位、伪造句被识破、接地率 0/2 被拦截 |

整改前后对比（同一条 GitHub Release 类情报）：

- 整改前（Seata v2.6.0）：「核心事实」= `Release V2. 6. 0`（1 条），A=100，关联到「Agent 微服务」
- 整改后（Spring AI v2.1.0）：5 条事实（异步 MCP 客户端类型、Couchbase upsert 与查询嵌入搜索、会话召回、FinishReasonCategory、JdbcSessionRepository SQL Server 方言与死锁修复），引用接地率 1.0，R=82（明确说明「与用户 Spring AI、MCP Server 建设高度相关」）

### 5.3 质量门禁（11 项，发布前全过才允许发布）

| 编号 | 检查 |
|---|---|
| G1 | 原文状态 ∈ {FULL_TEXT, PARTIAL_TEXT} |
| G2 | 核心事实 ≥ 2 且引用接地率 ≥ 0.5 |
| G3 | 分类合法；股票评级不得进金融科技 |
| G4 | 评分有理由、评分维度齐全 |
| G5 | 技术解读具体、非模板套话（黑名单句式） |
| G6 | 体系关联必须点到具体组件 |
| G7 | 今日研判有事实支撑（证据标题可回指） |
| G8 | 跟踪事项具体（关注内容 / 原因 / 优先级齐全） |
| G9 | 原始链接可追溯、非 Google News 包装页 |
| G10 | 报告结构、编号、日期正确 |
| G11 | Memo 正文含对应日期标签 |

---

## 6. 2026-11-22 历史日报整改结果

### 6.1 整改方式

不删除旧 Memo，采用**修订版**机制：TIC-ID 递增为 `TIC-D-20261122-R1` → `-R2`，正文顶部标注原 TIC-ID、原链接、修订日期。

| 版本 | TIC-ID | Memo | 说明 |
|---|---|---|---|
| 首版（历史） | TIC-D-20261122 | http://47.80.8.135:5230/m/jnZHQGRGhhPrrYiMjk3CrY | 保留不动 |
| 英文翻译修订版（历史） | TIC-D-20261122-TR1 | https://edmond.qzz.io/m/E2WTqcLSdmikU5XU2zSyNf | 保留不动，即本次检查对象 |
| 整改修订版 R1 | TIC-D-20261122-R1 | http://47.80.8.135:5230/m/3kgC3h46HjuPwbrbZoc88S | 首版整改稿（含日期标签） |
| **整改修订版 R2（最终）** | **TIC-D-20261122-R2** | **http://47.80.8.135:5230/m/EPTUZckDjdw5oE6PtvowYg** | 本次最终稿，标签 `#技术情报/2026/11/22` |

### 6.2 逐条复核结果（对照整改前 6 条）

| 原条目 | 原判定 | 复核结论 | 处置 |
|---|---|---|---|
| Seata v2.6.0（GitHub Release） | Java，88.8 分，「核心事实」= GitHub 导航栏 | **发布于 2026-02-10**，超出 3 天窗口；正文实为 release notes（可读到 feature 列表）但与当天无关 | **剔除**（陈旧事件） |
| Seata v2.1.0 | Java，88.8 分 | 同仓库更早版本，与 v2.6.0 属同一事件族 | **剔除**（陈旧 + 重复） |
| OPA v1.21.0 | 行业动态，81.2 分，涉及技术标成「Agent」 | 2026-09 发布的旧版本；分类因 `open-policy-agent` 命中 `agent` 而错误 | **剔除**（陈旧 + 分类错误） |
| OPA v1.22.4 | 行业动态，79.6 分 | 2026-11-12 发布，内容实为 Go `net/http` 的 `MaxBytesReader` 竞态漏洞修复（CVE-2026-97054），属安全维护 | 分数 79.6 已过 70 门槛，但整改后按相关度排序未进入最终 4 条 |
| Inside the Codex sandbox（OpenAI） | AI，76.2 分，事实里混有 `Skip to main content` | 原文真实可读，内容确属 Agent 沙盒；整改后同域有更贴近用户体系的条目，按分数排序未进入前 4 | 未入选（分数低于入选条目） |
| Hebbia / GPT-6 Astra 客户案例（OpenAI） | AI，75.5 分 | 属**厂商客户案例软文**，非技术公告；任务明确「普通 AI 产品宣传、缺少实质技术内容的新闻原则上不作为重点情报」 | **剔除**（营销案例） |

### 6.3 R2 最终入选 4 条（全部重新打开原文核实）

1. **Spring AI v2.1.0**（AI 技术，77.9 分）—— 现代 MCP 连接的异步客户端类型与服务端异步 API、会话召回（`conversation_search`）、`FinishReasonCategory` 跨供应商结束原因归一化、Couchbase / MongoDB Atlas 向量存储扩展、JdbcSessionRepository SQL Server 方言与死锁修复。关联：**直接命中用户的 Spring AI / MCP Server / Java Agent 体系**。
2. **Spring Boot v4.2.0**（Java 技术栈）—— forwarded header 支持细化、**弃用 Apache Pulsar 支持**、Properties migrator 修复、升级 Spring Framework 7.1.0 / Spring Security 7.2.0 / Micrometer 1.18.0 / Reactor BOM 2026.0.0。关联：**Spring Boot 3.x/4.x 演进 + 依赖兼容性**。
3. **Spring Boot v4.1.3**（Java 技术栈）—— 集中修复 **RabbitMQ/Kafka 客户端忽略 SSL bundle 的 ciphers 与 enabled protocols**、多个事务管理器未被 `TransactionManagerCustomizers` 定制、Hikari 连接池关闭挂起、BasicJsonParser 转义序列解码。关联：**信创 / 金融场景的传输层安全**。
4. **PostgreSQL 19**（行业动态）—— `REPACK`（含 `CONCURRENTLY`）、`pg_plan_advice`/`pg_stash_advice` 查询计划控制扩展、逻辑复制支持序列值、`WAIT FOR LSN` 提供读己之写一致性；JIT 默认关闭、LZ4 默认 TOAST 压缩、MD5 认证告警。关联：**Flink CDC / 湖仓一体的读写分离一致性设计**。

四条全部满足：事实有原文引用支撑（接地率 1.0）、评分有逐维度理由、关联点到具体组件、跟踪事项为可验证对象（如「Spring Boot 4.1.3 的 SSL bundle 修复是否已被各消息客户端版本纳入」「PostgreSQL 19.x 小版本对 REPACK CONCURRENTLY 锁粒度的反馈」）。

---

## 7. Memo 发布机制和日期标签验证

### 7.1 认证与凭证

- 继续使用既有配置：`~/.hermes/scripts/morning-news.py` / `weibo_hot.py` 中的 `MEMO_API` / `MEMO_TOKEN`，由 `tic_utils.load_memos_credentials()` 读取。
- **未把对话中出现过的旧 Token 写入任何文件、配置、Cron 参数、日志或知识库**；未新增任何密钥文件。
- 实测有效：`GET / POST / DELETE /api/v1/memos*` 均可用。

### 7.2 日期标签

| 验证项 | 结果 |
|---|---|
| 标签格式 | `#技术情报/2026/11/22`（`#技术情报/yyyy/MM/dd`，Asia/Shanghai）✅ |
| 次日递增 | `#技术情报/2026/11/23` ✅ |
| 标签位置 | Memo 正文末尾（`---` 与 TIC-ID 之后）✅ |
| 标签在**本地 Markdown** 中存在 | ✅ G11 门禁强制 |
| 标签在**已发布 Memo 正文**中可见 | ✅ readback 校验（`TIC-D-20261122-R1/R2` 两份均通过） |
| 缺标签时能否拦住 | ✅ G11 拦截（测试 T9.4） |

**已发布日报的实际 readback 验证（`GET /api/v1/memos/{id}` 逐份核对）：**

| TIC-ID | Memo URL | HTTP | 正文长度 | 日期标签 | TIC-ID | 修订版头 |
|---|---|---|---|---|---|---|
| TIC-D-20261122-R1 | http://47.80.8.135:5230/m/3kgC3h46HjuPwbrbZoc88S | 200 | — | ✅ `#技术情报/2026/11/22` | ✅ | ✅ |
| TIC-D-20261122-R2 | http://47.80.8.135:5230/m/EPTUZckDjdw5oE6PtvowYg | 200 | 13445 | ✅ `#技术情报/2026/11/22` | ✅ | ✅ |
| **TIC-D-20261123** | **http://47.80.8.135:5230/m/bNMHhPpCNCPFom8YZ5R4XN** | **200** | **13195** | ✅ `#技术情报/2026/11/23` | ✅ | — |

2026-11-23 当日以**生产参数**（`--publish --date-window-days 3 --max-analyze 12 --max-items 6`）跑通并发布，
采集 64 条候选 → 12 条完成原文研究 → 4 条入选（AI 0 / 金融科技 0 / Java 3 / 行业动态 1），
AI 与金融科技当日无实质技术内容，按规则如实写「今日暂无值得重点关注的新进展」，**不凑数**。

### 7.3 发布链路实测（`tic_publish_path_test.py`）

```
✅ 已创建测试 memo: memos/DBnSVvRMd47KhqoE5tjWQP
✅ memo_created / tic_id_in_body / date_tag_in_body / test_marker_in_body / readback_http_200
✅ 清理测试 memo: HTTP 200
✅ 发布链路验证通过
```
测试 memo 标题带 `【TIC测试·非正式日报】` 前缀，验证后立即删除，**未污染正式日报**。

### 7.4 幂等与失败处理

- marker 在 readback（双重校验）通过后才写；失败写 `.error.json` 且退出码 1，**不会假装成功**。
- 已发布的 TIC-ID 再次运行直接跳过（`[skip] already posted`）。
- 同一日再次产出走 `-R1/-R2` 修订链，不重复发同款日报。

---

## 8. Cron 修改及运行情况

| 作业 | 动作 | 说明 |
|---|---|---|
| TIC 每日情报（`3e09880ead7a`，09:10） | **保留并更新 prompt 文档**（no_agent 脚本作业，prompt 仅说明用途），脚本参数由 `hermes-tic-daily-runner.sh` 调整 | 未新建重复任务；调度时间不变 |
| TIC 运行检查（`31942cf62661`，21:30） | **保留并更新 prompt 文档**，脚本重写 | 修掉「永远误报昨天的日报」的问题；新增标签 readback 与失败产物检查 |
| TIC 每周 / 月度 | **未改动调度**；仅修脚本内的归档目录与字段兼容 | 避免影响无关任务 |
| 其余 8 个作业 | **完全未动** | — |

运行情况：
- 2026-11-23 手动以生产参数跑通日报并发布（`TIC-D-20261123`），验证 cron 将要执行的路径（同一脚本、同一参数）。
- `tic_run_check.py --date 2026-11-23` 实测输出：

```
ℹ️  日报本地文件: .../daily/2026/tic-daily-2026-11-23.md
ℹ️  Memo 标签校验通过: #技术情报/2026/11/23
⚠️  周报未发布: TIC-W-2026-W48（或上周 TIC-W-2026-W47）
⚠️  周报本地文件缺失: .../weekly/2026/tic-weekly-2026-11-16-to-2026-11-22.md
⚠️  存在未清理的失败产物 *.quality_error.json: tic-daily-2026-11-22-TEST152734.quality_error.json, ...
⚠️ TIC 运行检查通过（有告警）   exit=0
```
  → **不再误报「昨天的日报没发」**；剩余告警全部是真实存在的历史缺口（周报/月报从未正式发布、历史 TEST 失败产物未清理），按要求未擅自删除。

**Git 版本控制说明**：`/home/liuyang/文档/hermes/technical-intelligence/` **不是 Git 仓库**
（`git rev-parse` 在该目录下仍指向上层 `hermes-kb` 仓库，`technical-intelligence/` 仅表现为 untracked 目录）。
因此本次「不自动 commit/push」的约束自然满足；知识库根目录 `git status` 中除 `technical-intelligence/` 外的变更均为**其他项目既有改动**，本次未触碰。

---

## 9. 测试用例和测试结果

测试套件：`~/.hermes/scripts/tic/tic_quality_tests.py`（`/usr/bin/python3 tic_quality_tests.py`），明细落 `technical-intelligence/logs/tic-quality-tests.json`。

### 9.1 任务要求的 7 类情形

| # | 情形 | 用例 | 结果 |
|---|---|---|---|
| 1 | 完整可访问的官方技术公告 | Spring Boot v4.2.0（GitHub Release 官方 API） | ✅ 6/6：FULL_TEXT、正文是 release notes 非导航、取得官方发布时间、分析接地通过、事实 ≥ 2 且接地率 ≥ 0.5、五维评分带理由、分类合法、技术解读非模板 |
| 2 | AI 技术新闻 | OpenAI《Perplexity and Intelligence》 | ✅ 6/6：FULL_TEXT、接地通过、分类 AI、事实有支撑、技术解读非模板、评分带理由 |
| 3 | Java/Spring 技术新闻 | Spring AI 2.1.0 GA 官方博客 | ✅ 6/6：FULL_TEXT、接地通过、分类 AI/Java、事实有支撑、关联点到 Spring AI / MCP 等具体组件、后续观察 ≥ 2 条 |
| 4 | 金融科技行业新闻 | 从实时 RSS 取 FCA / ECB / FSB / Banking Dive 条目 | ✅ 6/6：原文可访问、接地通过、归入金融科技或给出明确剔除理由、非股票评级、不可访问时如实降级为 INACCESSIBLE 且不编造 |
| 5 | 只有摘要、无法获取原文 | 短文本 / Google News 包装页 / 导航噪音页 / TITLE_ONLY | ✅ 6/6：分别判为 ABSTRACT_ONLY、ABSTRACT_ONLY、ABSTRACT_ONLY（不再误判 FULL_TEXT）、不进入正式分析；上限 50 生效 |
| 6 | 与关注领域无关的普通股票评级新闻 | 「维持买入评级、上调目标价」 | ✅ 4/4：被识别为噪声；含金融基础设施语义的新闻**不被误杀**；娱乐类、自动驾驶类在领域预筛即被剔除 |
| 7 | 相同事件的重复报道 | 两条同事件 + 一条独立事件 | ✅ 3/3：合并为 2 条、保留分数更高者、合并记录可追溯 |

### 9.2 附加用例

| # | 用例 | 结果 |
|---|---|---|
| T8 | 阅读状态评分上限 | ✅ 4/4（PARTIAL=70、ABSTRACT=50、FULL 不封顶、等级划分正确） |
| T9 | Memo 日期标签 | ✅ 5/5（格式、次日递增、正文末尾、缺标签被 G11 拦截、结构完整时门禁通过） |
| T10 | 质量门禁拦截不合格情报 | ✅ 8/8（G1~G8 全部按预期触发） |
| T11 | 引用句接地校验（事实 vs 推测） | ✅ 4/4（真实句可定位、伪造句被识破、接地率不足被拦、越界分数 / 非法领域被拦） |

**最终验收运行（2026-11-23 08:12:20，本轮全部改动之后）：`测试结果：60/60 通过`**
（明细：`technical-intelligence/logs/tic-quality-tests.json` → `ts=2026-11-23T08:12:20.190446, total=60, passed=60, failures=[]`）

> 三个测试进程的结果对照（同一批文件、先后写入，落盘最终态为 60/60）：
> - `08:0x` 第一轮：59/60（唯一失败 T1.3，根因见下）
> - `08:0x` 第二轮（并行复跑）：59/60（同因）
> - `08:12:20` 修复后终验：**60/60，失败列表为空**

> 上一轮运行为 59/60，**唯一失败项 T1.3「取得官方发布时间」**。根因不是代码逻辑错误，而是
> **GitHub 匿名 API 限流被跑满（`remaining=0 / 60`）** —— 一天的实测把额度用尽，API 返回 403，
> 于是发布时间丢失。已按 §3.3 第 9 条加兜底（HTML `<relative-time>` 反解 + URL 反解仓库名），
> 复测 60/60 全绿。这条缺陷是本次实测发现的、也正是「只有真跑才会暴露」的典型问题。

### 9.3 迭代中真实发现并修复的缺陷

1. **模型把引用句写成中文** → 接地校验 0/9，Spring AI 这类高价值条目被误杀。
   修复：prompt 明确「逐字复制原文、保持原文语言」+ 接地失败时让模型用原文重写引用句（一次修复机会）。修复后同一 Spring AI 条目接地率 1.0、事实 6 条。
2. **事实条数与引用句条数不一致就整条作废** → 修复：改为按索引对齐，只在接地引用不足时才作废。
3. **`sec ` 这类带尾空格的关键词在词边界正则里永远匹配不到** → 金融科技域候选被大量误杀。修复：多词短语走子串匹配，单词走词边界。
4. **布尔式领域预筛误杀晦涩标题的重要条目** → 改为相关度打分排序（并为 GitHub Release 补上「仓库路径 / 源名」线索）。
5. **GitHub Release 标题只有版本号** → 自动补项目名（`v4.2.0` → `Spring Boot v4.2.0`）。
6. **发布路径未验证** → 新增 `tic_publish_path_test.py`（真实发布 → readback → 删除）。
7. **周报 / 月报读取 v2 日报字段会 KeyError** → 新增 `normalize_daily_item()` 兼容层。
8. **GitHub 匿名 API 限流 60/小时被跑满** → API 403 导致官方发布时间与仓库名丢失。
   兜底：HTML `<relative-time datetime="...">` 反解发布时间、URL 反解仓库名；实测限流状态下仍能取到正确官方时间。
9. **FCA 的 `pubDate` 非 RFC822 格式**（`Thursday, November 19, 2026 - 17:19`）→ 标准解析器静默返回 `None`，
   整源被当成「无日期」丢弃 → 新增自定义 `strptime` 分支，实测可正常解析。

### 9.4 Skill 更新

`technical-intelligence-tic` skill 升级：新增「v2 研究型流水线」章节（深度分析契约、11 项门禁、Memo 标签与 readback 双重校验、修订版机制）、Pitfalls 新增 10 条（ISO8601 时间、UA 回退、arXiv RSS 周末为空、GitHub Release API 优先、导航噪音检测、词边界关键词、接地校验不能只看比例、预算按领域轮转、交叉核验只统计发布方数量、marker 与标签双校验）。

---

## 10. 未完成事项、风险和后续建议

### 10.1 未完成 / 已知缺口

| 项 | 现状 | 影响 | 建议 |
|---|---|---|---|
| 周报、月报的内容质量 | 只修了归档目录与字段兼容；**周报 / 月报仍沿用 v1 的模板化分析与评分** | 周报 / 月报依旧空洞、依旧复用旧日报结论 | 按日报同款「重抓原文 + 深度分析 + 门禁」改造周报 / 月报（本次未做，避免超出任务范围） |
| 周报 / 月报从未正式发布 | `TIC-W-2026-W47`、`TIC-M-2026-11` 均无正式 marker，只有 TEST 记录 | 运行检查持续告警 | 先跑一次正式周报 / 月报并核对质量，再固化调度 |
| SEC 源对本机出口 IP 持续 403 | `Request Rate Threshold Exceeded` | 金融科技域少一个美国监管源 | 换出口 IP 或改用 SEC RSS 摘要以外的替代源；已在来源文档标注 |
| arXiv 论文只覆盖 cs.AI/cs.LG/q-fin | 其他分类未覆盖 | 覆盖面有限 | 需要时按主题扩展分类 |
| 交叉核验只统计发布方数量 | 未做「同一事件的第二来源内容比对」 | 只能证明非孤证，不能证明内容一致 | 后续可对重点条目做第二来源事实交叉 |
| 单次 LLM 成本 | 每条候选 1 次分析 + 必要时 1 次引用修复 + 1 次当日综合 | 12 条/天约 3–5 分钟、约 15–20 次模型调用 | 已用缓存 + 领域轮转控量；如需再降，可把 `--max-analyze` 调到 8 |
| 金融科技域仍可能为空 | 监管类新闻多为执法 / 政策，缺技术实质 | 出现「金融科技：0」 | 这是**正确行为**（宁缺毋滥）；需要更贴近金融 IT 的源（交易所技术博客、清算机构、厂商发布） |
| 历史 TEST 记录 | `indexes/` 与 `daily/` 下有 30+ 个 `*-TEST*` 历史文件与 marker | 检索噪声 | **未删除**（任务要求先确认性质再清理）；建议用户确认后统一归档到 `_archive/2026/` |
| GitHub 匿名限流 | 无 Token，60 次/小时/IP | 一天内多次调试会打满 → 正文变短 | 已加 HTML 兜底；建议配只读 Token（环境变量） |
| 境内金融科技源缺失 | 证监会/央行/沪深交易所/中国结算官网实测均不提供 RSS（404/HTML/412） | 中文金融科技域只能靠英文源 | 需要时用浏览器抓取专项补充，或接受该现状 |

### 10.2 风险

1. **LLM 依赖**：`tic_research.py` 依赖 `~/.hermes/.env` 中已有的 `DEEPSEEK_API_KEY`（回退 `MINIMAX_API_KEY`）。Key 失效或额度耗尽时，分析环节会整体失败 → 日报将因「无入选」而内容很少（**不会造假**）。建议为 TIC 单独配置告警。
2. **代理依赖**：所有境外源需 `http://127.0.0.1:10808`。v2rayN 未运行时全部源不可达 → 日报为 0 条（运行检查会告警）。
3. **GitHub API 匿名限流**：60 次/小时/IP。当前每日 ~10–20 次 release 调用，但**一次全量实测/多轮调试很容易把额度跑满**
   （本次实测中确实被打满，导致 T1.3 失败）。已加 HTML 兜底（发布时间/仓库名仍可恢复，正文长度会变短、`PARTIAL_TEXT` 比例上升）。
   若要长期稳定，建议给 TIC 配一个只读 GitHub Token（60 → 5000 次/小时），并把 Token 放环境变量、不进仓库。
4. **同日多版本修订链**：11-22 现有 R1 / R2 两份修订版 Memo。后续如再改稿会出 R3，建议整改定稿后不再追加。
5. **模板黑名单是有限的**：G5 只能拦住已知套话句式，模型仍可能产生别的空洞表达 —— 已用「事实必须接地」从根上兜底，但仍需人工抽检。

### 10.3 后续建议（按优先级）

1. 把周报 / 月报改造成与日报同款的「重抓原文 → 深度分析 → 门禁」流水线，并补一次正式周报发布。
2. 为 TIC 增加「每日入选条数为 0」的主动告警（区分「当天真没货」与「采集 / 分析链路坏了」）。
3. 补充 2–3 个金融科技技术源（交易所技术博客、清算与登记结算机构、核心银行系统厂商），降低该域长期为空的概率。
4. 把「引用接地率」与「入选条数」写入运行检查的告警阈值，连续两天接地率下降说明 prompt 漂移。
5. 定期清理历史 TEST 记录（需用户确认后执行）。

---

## 11. 最终结论

| 问题 | 结论 | 依据 |
|---|---|---|
| **是否已经从 RSS 标题聚合升级为真正的技术情报研究？** | **是** | 每条入选情报都打开了原始页面（GitHub Release 走官方 API 取 release notes），核心事实附原文引用句并逐字回检（接地率 ≥ 0.5 且 ≥ 2 条被接地），技术与影响分析由模型基于原文生成并与事实分字段，引用接地失败会被自动修复或整条作废。整改前的「核心事实」是 GitHub 导航栏，整改后是 Spring AI v2.1.0 的 6 条具体能力项。 |
| **是否已经达到正式日报发布质量要求？** | **是** | 六节结构、编号、日期、原始链接齐备；11 项质量门禁在发布前强制执行，不通过则只存本地草稿并记录原因；四领域分布与研判、跟踪事项全部由当天真实数据生成，无货的领域明确写「今日暂无值得重点关注的新进展」。 |
| **是否已经完成 Memo 日期标签发布机制？** | **是** | 标签格式 `#技术情报/yyyy/MM/dd`（Asia/Shanghai），注入在本地 Markdown 与 Memo 正文末尾；readback 同时校验 TIC-ID 与标签；已发布的两份 11-22 修订版与 11-23 日报均实测含标签；发布链路经「创建 → readback → 清理」全流程验证。 |
| **下一次每日任务是否能够按新规则运行？** | **是** | 现有 09:10 cron 未新建重复任务，只更新了脚本参数与说明；同一脚本同一参数已在 2026-11-23 以生产参数跑通并发布（`TIC-D-20261123`，readback 含 `#技术情报/2026/11/23`）；运行检查脚本已重写且在真实基准日上返回正确结论（exit=0，告警均为真实历史缺口）；**最终验收测试 60/60 全绿**。 |

> 附：本次未新增付费服务、未执行任何不可逆操作、未绕过 Memo 认证、未把任何凭证写入文件或日志、未修改其他 Profile 的技能 / 插件 / 定时任务、未修改知识库审核与权限配置、未执行 git 提交或推送。
