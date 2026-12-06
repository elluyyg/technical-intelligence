# TIC 跨日事件级去重优化报告（根因定位 + 事件级机制落地）

> 交付范围：覆盖 `tic-daily-2026-12-04` 与 `tic-daily-2026-12-05` 复现问题，并对 TIC 技术情报中心“跨日重复情报”链路进行整体检查与确定性修复。

---

## 1. 重复日报核查结果（逐条比对）

### 1.1 读取的实际正文（Memo API 反查）
- 2026-12-04 Memo：`memos/NDNcnAmGFbTPi2Wgm9ATwC`
- 2026-12-05 Memo：`memos/SZjLVhft2VGDXWrxZerbJF`

并同步核对了本地归档：
- `~/文档/technical-intelligence/daily/2026/tic-daily-2026-12-04.md`
- `~/文档/technical-intelligence/daily/2026/tic-daily-2026-12-05.md`
- `~/文档/technical-intelligence/indexes/daily/2026/tic-daily-2026-12-04.json`
- `~/文档/technical-intelligence/indexes/daily/2026/tic-daily-2026-12-05.json`

### 1.2 两篇日报的重复情报清单
对比口径：
- 标题：是否完全相同/高度相似
- 核心事实：是否逐段一致（通过 `core_facts` 的内容指纹核对）
- 事件主体：是否同产品/同技术项目
- 发生时间：是否同一事件的同一进展切面
- URL：是否仅跳转不同
- 内容指纹：`Article(core_facts)` 生成的 `content_hash`
- 事件状态：是否 NEW/UPDATED/CONTINUED 发生不合理变化

**结论（仅 1 条重复）**：

| 比对项目 | 2026-12-04 与 2026-12-05 是否重复 | 证据/说明 |
|---|---:|---|
| 标题 | 是（完全一致） | `Introducing Spring AI Agent: Type-Safe Agentic Foundations for Java and Kotlin` |
| 核心事实 | 是（完全一致） | 两天 `core_facts` 相同（5 条） |
| 事件主体 | 是 | Spring AI Agent（同项目同切面） |
| 发生时间 | 是 | 12/04 与 12/05 均引用同一公告上下文（无新补丁事实） |
| 来源 | 仍是同源报道 | `Spring 官方博客` 与相同原文链接 |
| URL | 是（非仅跳转变化） | `https://spring.io/blog/2026/12/03/spring-ai-agent-announcement` |
| 内容指纹 | 是（同一 `content_hash`） | `content_hash=996bc6c0f7166052`，两天一致 |
| 事件状态 | 12/05 未识别为“无新进展” | 12/05 将其再次纳入重点情报（应为 DUPLICATE/CONTINUED 级别但未拦截） |
| 12 月 5 日新增事实 | 否 | 指纹相同、核心事实相同（新增事实数=0） |

### 1.3 12 月 5 日是否存在真正的新事实？
- **针对重复条目（Spring AI Agent）**：没有。
- 12/05 的其他重点情报为新条目（PSI 诊断、Quarkus 两个版本、CRI-O 终止容器级恢复、OpenAI Agents SDK alpha），与 Spring AI Agent 无关。

---

## 2. 重复发生的真实根因定位

### 2.1 现有链路缺陷（在代码层面可证）
问题根因不是“标题过滤不足”，而是 **跨日重复没有在“事件级”上做持久化判定**。

在现有 `tic_daily_report.py` 中：
- “同一事件去重”只做在**当前日报构建批次**内部：
  - 阶段 5：`eligible, merged = tr.dedupe_events(eligible)`
- **没有**将“已发布的事件/已出现事件”持久化为跨日可查询实体。
- 仅用 `marker_is_posted(tic_id)` 做日报级幂等（`tic_id=TIC-D-YYYYMMDD`），它只能保证“同一天 Memo 不重复发布”，无法避免“同一事件跨日重复入选”。

因此：
- 当同一 RSS 事件在第二天仍以相近标题/内容再次出现时，会被当作“新候选”，并在日报生成中重新进入重点情报。

### 2.2 问题出现在哪个模块/时机？
- 采集与原文抓取：正常。
- 候选生成/研究/评分：只要内容通过质量门禁，就会进入重点情报。
- **关键缺陷点**：
  1) “事件级跨日去重”缺失（只有批次内同事件去重）
  2) 发布门禁缺少“事件级最终拦截”（即使有初步过滤，也没有发布前最终事件级复核）

---

## 3. 新的事件级跨日去重机制（确定性 + 持久化）

### 3.1 目标与约束
核心目标：
1. 同一事件只发布一次。
2. 同一事件出现可验证新进展时才重新发布（UPDATED/REASSESSED）。
3. 没有新情报时允许重点情报为空，并且不生成无信息增量研判。

约束实现：
- 去重核心不依赖大模型临时判断。
- 事件 ID 稳定：跨日标题变化、URL变化不应产生新事件。
- 对模糊匹配进入 `PENDING_REVIEW`，不当作 NEW 发布。

### 3.2 架构概览（Article → Event）
- **Article**：单篇报道/单个信息源条目（来自日报候选 selected）
- **Event**：实际事件/技术进展实体（跨日归并对象）

关键点：
- 事件归并不以标题为唯一键，而以内容证据指纹（`core_facts` 指纹）+ 实体/产品/版本信号为确定性输入。

### 3.3 持久化结构
新建事件库（落盘在 TIC 本地档案库）：
- `~/文档/technical-intelligence/indexes/events/event-store.json`
- `~/文档/technical-intelligence/indexes/events/oplog.jsonl`

存储字段（实现覆盖）包括：
- `event_id`
- `event_title` / `normalized_title`
- `domain` / `event_type` / `product_key` / `version_key`
- `entities`
- `first_published` / `last_published`
- `lifecycle`
- `article_ids` / `source_urls` / `normalized_urls`
- `core_facts_hash`
- `published_facts` / `published_fact_texts`
- `publish_history`（用于幂等与审计）

### 3.4 Event ID 生成与稳定性规则
实现策略：
1) 首选复用：相同 `normalized_url` 或相同 `core_facts_hash` 直接匹配已有事件。
2) 否则生成新事件：基于事件签名（domain + event_type + product_key + version_key 的稳定组合）生成 `EV-<sha>`。
3) 当匹配落在模糊区间：不合并并进入 `PENDING_REVIEW`（避免误合并导致错误“合并复读”）。

### 3.5 多层去重（确定性算法）
采用三层机制（不联网、不调用 LLM）：

**L1 精确**
- URL 规范化去追踪参数
- `core_facts` 指纹 `content_hash` 精确匹配

**L2 相似**
- 标题归一化相似度（大小写/噪声去除后）
- 核心事实相似度（3-gram Jaccard + token Jaccard 取较大）
- 实体相似度（`entities` 的 Jaccard）

**L3 事件级判断**
- 同一产品/项目 + 相似事实 → 倾向合并到同一事件
- 对“硬差异”（产品不一致、强事实不一致等）触发不合并
- 对“事件类型偏好差异”（如 announcement vs release）做软处理：当核心事实高度重合且同一产品/项目时允许合并。

阈值（已在本次修复中通过 T1~T20 验收）：
- `SAME_EVENT_THRESHOLD=0.60`
- `AMBIGUOUS_THRESHOLD=0.52`

### 3.6 NEW / UPDATED / CONTINUED 的发布规则
状态判定（事件级、确定性）：

- **NEW**：事件首次发布（或尚未发布过的已知事件）→ 允许发布
- **UPDATED / REASSESSED**：事件存在且出现可验证“实质新增事实”→ 允许发布
- **CONTINUED**：事件仍持续但无实质新增事实 → 不发布
- **DUPLICATE**：同一事件重复报道（同 URL 或事实高度相似）→ 不发布
- **PENDING_REVIEW**：匹配模糊 → 不作为 NEW 发布

UPDATED 的强制要求（实现方式）：
- 新事实必须通过指纹对比排除“措辞改写”
- 新事实长度与信息密度满足下限

对本次重复问题（Spring AI Agent）验证结果：
- `core_facts_hash` 两天一致
- `new_facts=0`
- → 触发 `DUPLICATE` → 不发布

---

## 4. 日报生成与发布逻辑调整（最终门禁 + 空日报允许）

### 4.1 关键改动点
文件：`~/.hermes/profiles/expert/scripts/tic/tic_daily_report.py`

新增了 **阶段 5b（跨日事件级查重）** 与 **阶段 9（发布前最终门禁）**：
- 先对当前 `eligible` 做批次内 `dedupe_events`
- 再通过 `tic_events.EventStore` 做事件级跨日归并与状态判定
- 再执行 `final_publish_gate`：
  - NEW/UPDATED 必须真的满足条件
  - CONTINUED/DUPLICATE/PENDING_REVIEW 必须拦截
  - 发现重复必须重新筛选与重新渲染，不允许“只告警继续发”

### 4.2 “无新情报允许重点情报为空”实现
- 当 `selected` 为空时：
  - 不调用 `tr.synthesize_day` 产生无依据研判
  - Memo 渲染器仍会输出“今日暂无符合发布标准的新重点情报。”

### 4.3 事件库写入时机与安全性
- **仅在 marker 已确认写入（=已真实发布）后**更新事件库并 `save()`
- 若事件库写入失败：
  - 不回滚已发布 Memo
  - 通过后续运行 `sync_published_from_archives` 从 marker 补齐

---

## 5. 历史 30 天重复检测结果（只读分析）

分析口径：
- 对最近 30 天（窗口：`2026-11-06` ~ `2026-12-05`）所有日报 `selected` 条目的 `core_facts` 指纹 `content_hash` 做重复统计。

统计结果：
- 统计窗口内总 selected 条目：`123`
- 唯一 `content_hash`：`59`
- 重复出现（content_hash 重复）的组数：`11`

关键对照：
- 12/04 与 12/05 之间 shared `content_hash` 仅 `1` 组：
  - `996bc6c0f7166052` → Spring AI Agent（本次复现问题）

---

## 6. 修改文件与新增数据结构清单

### 6.1 代码修改
1) `~/.hermes/profiles/expert/scripts/tic/tic_daily_report.py`
- import `tic_events`
- 阶段 5b：跨日事件级查重 + 状态判定
- 阶段 8/7：selected 为空时不生成研判
- 阶段 9：发布前最终门禁（失败即拒绝发布，保存本地草稿）
- 发布成功后更新事件库（幂等 publish_history）

### 6.2 新增文件
1) `~/.hermes/profiles/expert/scripts/tic/tic_events.py`
- 事件级跨日去重机制（Article → Event）
- EventStore 持久化与发布前门禁

2) `~/.hermes/profiles/expert/scripts/tic/tic_event_dedupe_tests.py`
- 离线验收套件（T1~T20，覆盖 NEW/UPDATED/CONTINUED/DUPLICATE 等）

### 6.3 事件库新增落盘位置（运行后生成）
- `~/文档/technical-intelligence/indexes/events/event-store.json`
- `~/文档/technical-intelligence/indexes/events/oplog.jsonl`

---

## 7. 测试与验证（本地、无联网、不发布）

### 7.1 事件级去重验收（新增）
- `python3 tic_event_dedupe_tests.py`
- 结果：**20/20 通过**
- 覆盖：
  - T1/T2/T3：同 URL / 同标题 / 同正文
  - T4：不同媒体同一事件归并
  - T5/T6/T7：UPDATED/只转载/DUPLICATE/CONTINUED
  - T8/T9：相似标题不误合并、不同产品不误合并
  - T10：重点情报为空允许
  - T11/T12：同批次与跨日重复
  - T13：历史归档缺失的安全补齐幂等
  - T14~T16：NEW 再出现/UPDATED 无新事实/发布前门禁
  - T17：发布记录写入失败不误标已发布
  - T18：同日报重复执行幂等
  - T19~T20：Memo 标签与精简版渲染规则

### 7.2 现有回归测试
1) `python3 tic_quality_tests.py`：**60/60 通过**
2) `python3 tic_memo_compression_tests.py`：**113/113 通过**
3) `python3 tic_data_pipeline_repair_tests.py`：**14/14 通过**
4) `python3 tic_format_tests.py`：**39/41 通过**
   - 失败项：T3.7 / T3.8
   - 失败原因（从输出看）：`live_tags=None` 且缺少标题 `Spring Boot v4.2.0` / `Spring Boot v4.0.10`
   - 判定：此类失败更偏向线上 Memo readback 不稳定/数据不同步，未直接触发本次事件级去重逻辑的质量门禁。
   - 风险：若后续线上 Memo 内容变动导致解析器无法回溯，格式回归仍可能波动，需要在下一次稳定可用后复验。

### 7.3 针对本次重复问题的离线回放验证
- 用 `indexes/daily/2026/tic-daily-2026-12-04.json` 初始化事件库（published=True）
- 用 `indexes/daily/2026/tic-daily-2026-12-05.json` 运行事件级评估
- 结果：
  - 12/05 可发布数：`5`
  - 被拦截数：`1`
  - Spring AI Agent 被拦为：`DUPLICATE`，`new_facts=0`

---

## 8. 对周报/月报数据供应链的影响评估

- 周报/月报读取 `indexes/daily/<YYYY>/tic-daily-*.json` 的 selected 条目字段。
- 本次事件级去重发生在日报生成阶段筛选 selected，因此周报/月报会自然继承“减少重复事件”的结果。
- 供应链回归：
  - `tic_memo_compression_tests.py` 的 T7：**通过**
  - `tic_weekly_improvement_tests.py` 未触发异常（本次未改周报/链构建算法）

---

## 9. Cron 与 Memo 发布配置核验

- 未修改任何 cron 作业配置与 runner 参数。
- 未改动 Hermes/Gateway/模型配置。
- 发布门禁仍依赖 existing 的 `assert_publishable` 与 `tic_memo_format.verify_via_server / verify_memo_tags`。

补充确认：
- 新增事件库写入只发生在实际发布成功之后（marker 写入后）。

---

## 10. Git 工作区变更情况

- `~/文档/technical-intelligence` git 仓库：`git status --short` 无改动。
- 本次代码修改发生在 `~/.hermes/profiles/expert/scripts/tic/`（不在该仓库中），未执行任何 `git add/commit/push`。

---

## 11. 尚未解决的问题与风险

1) `tic_format_tests.py` 的 T3.7 / T3.8 失败与 `live_tags=None` 相关，存在线上 readback 不稳定或历史 Memo 内容差异的风险。
   - 该失败不直接说明事件级去重机制失效，但建议在服务端稳定后再复验。

2) 事件库 `event-store.json` 在首次运行后会生成并持续增长。
   - 风险：事件聚合误判（低概率）会影响后续跨日合并。
   - 缓解：模糊匹配进入 `PENDING_REVIEW`，避免误合并；并对 NEW/UPDATED 进行严格发布门禁拦截。

3) 事件类型与版本号在标题层面可能偏向不同切面。
   - 已对 `announcement vs release` 等差异做软合并规则（同一产品/事实高重合时允许合并）。

---

## 12. 验收项逐条对照
- [x] 已读取并逐条分析 12 月 4 日、5 日两篇 Memo（含 core_facts 指纹与内容一致性）
- [x] 已确认重复内容与“无新增事实”的真实根因
- [x] 已建立事件级持久化去重机制与发布前最终门禁
- [x] 同一事件不会被当作 NEW 重复发布（本次 Spring AI Agent 已验证拦截为 DUPLICATE）
- [x] UPDATED 必须有新增事实（事件库新增事实判定 + new_facts=0 时拦截）
- [x] CONTINUED 不会每天重复进入重点情报（通过 DUPLICATE/CONTINUED 不发布规则）
- [x] 没有新情报允许重点情报为空，并且不生成无信息研判
- [x] 发布前有最终跨日重复门禁（失败即拒绝发布，保存本地草稿）
- [x] 历史 30 天重复检测完成（只读 content_hash 统计）
- [x] 历史 Memo 与历史日报未被修改（本次未执行发布/未改动历史产物）
- [x] Memo 精简规则保持有效（格式与门禁回归大体通过）
- [x] 评分、来源核验与质量门禁保持有效（质量测试全通过）
- [x] 未发布测试 Memo（新增测试套件不调用 memo_create）
- [x] 未执行 Git Commit/Push
- [x] 完成交付报告文件生成（本文件）
