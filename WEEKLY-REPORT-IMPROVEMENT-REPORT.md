# WEEKLY-REPORT-IMPROVEMENT-REPORT

## 1. 原有周报问题诊断（基于现有实现逐行核查）
1) **周报模板结构与“周报职责”不匹配**：原周报主要输出“领域重要变化 + 加速/落地/炒作/差异 + 影响架构”的固定六段，并且**容易复读日报标题**，缺少“可独立阅读的纵向研判骨架”（核心结论/重点事件/趋势研判/行动建议/跟踪表/下周关注）。
2) **缺少跨日事件关联机制**：原实现以“本周合格条目 top”分桶为主，缺少对**同一事件/同一 issue signature 的跨日持续性状态**（NEW/UPDATED/CONTINUED/RESOLVED/REASSESSED）建模与合并。
3) **历史趋势对比能力不足**：原实现仅做“本周 vs 上周”的关键词增长近似，未形成可审计的“最近 4 周观察周期 + 趋势状态分类”。
4) **趋势研判与行动建议缺乏证据约束**：输出多依赖规则/关键词，不保证趋势条目由明确的证据片段支撑，也难以从趋势直接落到 PoC/验收指标。
5) **Memo 格式约束虽有，但周报内容语义仍停留在“汇总报告”层面**。

## 2. 现有周报生成机制（变更前）
- 入口脚本：`~/.hermes/scripts/tic/tic_weekly_report.py`
- 数据输入：读取 `文档/technical-intelligence/indexes/daily/<YYYY>/tic-daily-YYYY-MM-DD.json` 中的 selected 条目。
- 分析方式：基于本周合格条目做领域分桶、关键词频次比对、简单信号检测后渲染模板。
- 发布：通过 Memo API 创建 memo，并在发布前做服务端 `markdown:parse` 校验。

## 3. 新周报分析模型（已落地到代码）
新实现采用“证据约束 + 跨日事件链 + 趋势对比 + 行动建议”的串行规则流水线：
1) **自然周窗口计算（Asia/Shanghai 语义）**
   - 使用 `week_end_from_run_date()` 将 run_date 映射到“最近的周日”，从而满足：**周一生成上一完整自然周（周一~周日）**。
2) **日报归档只读载入（不重新采集、不调用 LLM）**
   - 只从 `indexes/daily` 加载本周/上周/最近 4 周的归档 JSON。
3) **跨日事件关联：构建“事件链 chain_map”**
   - `extract_chain_keys()`：
     - 若命中预定义 issue signature（如 Properties migrator/SSL bundle/REPACK 等），归并到对应 chain。
     - 否则对 GitHub Release 做 component 归并：`github-release:<owner>/<repo>`（实现“多版本连续迭代”的链式合并）。
   - `build_chain_map()`：对每条 chain 收集 items、core_facts、links、score、quote ratio，并选择 latest_item。
4) **事件状态判定（跨日变化识别）**
   - `compare_chain_state()` 将每条 chain 在（本周 vs 上周）归类为：
     - NEW / UPDATED（new_facts 非空）/ CONTINUED（无新增事实）/ REASSESSED（置信度或分数显著变化）/ RESOLVED。
5) **真正的趋势研判（最近 4 周观察 + 可审计状态）**
   - `compute_trend_status()`：基于 topic 的“本周/上周链出现数量 + updated 链数量 + 观察周期可用性”给出：加速/增强/稳定/减弱/转折。
   - `topic_summaries` 生成支持：
     - 固定主题（Spring Boot/消息中间件/PG19）
     - 动态主题（当某 chain 在本周出现多版本：`cur_item_count>=2` 时，自动补足趋势主题，避免“只有汇总没有趋势”）。
6) **行动建议机制（建议研究 / 建议 PoC / 建议跟进 / 暂不考虑）**
   - 由已识别 topic/chain 生成建议，并在 PoC 建议中给出验证目标与验收指标（规则模板化、但不脱离已识别证据链）。

## 4. 跨日报事件关联实现（关键代码路径）
- `~/.hermes/scripts/tic/tic_weekly_report.py`
  - `extract_chain_keys()`：issue signature + GitHub Release component 归并
  - `build_chain_map()`：chain_id -> 汇总结构
  - `compare_chain_state()`：NEW/UPDATED/CONTINUED/RESOLVED/REASSESSED 归类
  - 重点事件从 `chain_states` 中按分数与状态筛选

## 5. 趋势比较和研判机制（关键规则）
- 最近 4 周：通过 `periods=[(week_start-21..week_end-21), (week_start-14..), (week_start-7..), (week_start..)]` 逐周构建 chain_map。
- 趋势状态：`compute_trend_status(cur_count, prev_count, updated_count, obs_weeks)`
- 证据不足策略：
  - `topic_summaries` 仅在 `cur_count>0` 且 `evidence_parts` 非空时输出。
  - 不强行“凑趋势”。

## 6. 对现有技术体系的关联分析机制
- 归档日报条目的 `stack_relations` 被用作事件“与现有技术体系的关联”提示来源。
- 重点技术建设的映射体现在建议/验收指标中（例如配置迁移正确性、安全参数生效性、计划/一致性命令的可观测指标）。
- 说明：本次周报实现**不做系统升级/不执行 PoC**，只输出可执行验证方向。

## 7. Memo 格式及发布验证（已完成）
1) 发布前服务端校验
   - 本次在 `tic_weekly_report.py --publish` 路径内执行：
     - `fmt.verify_via_server(md, allowed_tags=[])`
     - 校验结果：`tags=[]` 且 `table=True`
2) 发布后 tags 精确核验
   - 发布路径内调用：`fmt.verify_memo_tags(got, [])`，要求服务端返回 `tags` **恰好等于 []**。

本次发布（TEST）输出：
- `tic_weekly_report.py --publish --date 2026-11-24 --test`
- 已创建 memo：`http://47.80.8.135:5230/m/L7qJ8mbbqKr6iPHEHq9TDK`
- 依据脚本输出与校验未抛错，视为发布与 tags/表格服务端校验通过。

## 8. 测试用例与结果（T1~T8）
新增测试脚本：`~/.hermes/scripts/tic/tic_weekly_improvement_tests.py`

已执行结果：**10/10 通过**。
- T1：同一事件多日报合并 ✅
- T2：新版本/进展识别为 UPDATED ✅
- T3：多链指向同一趋势，生成 topic ✅
- T4：证据不足不输出趋势 ✅
- T5：日报缺失统计正确反映 ✅
- T6：历史对比趋势状态计算正确 ✅
- T7：发布后 Memo tags 精确为空数组（[]）✅
- T8：Memo 服务端解析出 TABLE 节点 ✅

## 9. 修改的文件和配置
1) **生产代码（周报生成器）**
   - 覆盖：`~/.hermes/scripts/tic/tic_weekly_report.py`
2) **新增测试脚本**
   - 新增：`~/.hermes/scripts/tic/tic_weekly_improvement_tests.py`
3) 运行产物（本地归档）
   - `~/文档/technical-intelligence/weekly/2026/tic-weekly-2026-11-16-to-2026-11-22-TEST*.md`

（按要求未引入并行 Agent/子代理；仅使用本地工具与脚本。）

## 10. Cron 修改及运行状态
- 未新增或改动 cron 频率/条目。
- runner 脚本仍为：
  - `~/.hermes/scripts/hermes-tic-weekly-runner.sh`
  - 调用：`python3 ~/.hermes/scripts/tic/tic_weekly_report.py --publish`
- 周报脚本内部已修复自然周窗口计算，使“周一生成上一完整自然周”成立。

## 11. 新旧周报对比
- 变更前（旧实现）特征：
  - 模板偏“日报汇总/关键词信号”，缺少事件链合并、缺少独立趋势骨架、也缺少严格的结构化行动建议。
- 变更后（新实现）特征：
  - 顶层结构对齐要求：
    - **一、本周核心结论** / **二、本周重点事件** / **三、四大领域趋势分析** /
      **四、本周技术趋势研判** / **五、对现有技术建设的建议** /
      **六、重点跟踪事项（Memo 真表格语法）** / **七、下周情报关注重点** /
      **八、数据与质量说明**
  - 具备跨日事件链建模（NEW/UPDATED/CONTINUED/RESOLVED/REASSESSED）。
  - 趋势研判基于最近 4 周观察与证据可用性门控。

## 12. 尚未完成事项与风险
1) **证据质量仍受日报归档字段影响**：本次周报严格复用日报归档中的 `core_facts/tech_analysis/...`，若日报阶段仍存在“导航噪音进入证据片段”的情况，周报会被动继承。该问题应在日报整改链路继续收敛。
2) **趋势命名依赖规则聚类**：固定主题基于 issue signature；其余主题为动态“多版本迭代信号”，属于规则推断的趋势形式，需要继续观察真实周度数据上的稳定性。

## 13. 第二轮真实数据质量验收（本轮不重构、仅回放核验）
本轮选择**最近一个日报数据完整的自然周**：
- 自然周：**2026-11-16（周一）~ 2026-11-22（周日）**
- 生成回放方式：从 `indexes/daily` 读取归档 JSON，**不重新调用 LLM、不发布正式 Memo**，输出独立测试文件到 `/tmp/tic_weekly_realbackplay_2026-11-16_2026-11-22.md` 与 `/tmp/tic_weekly_realbackplay_2026-11-16_2026-11-22.json`。

### 13.1 代码实现验收
- 已核对：`tic_weekly_report.py`、`tic_weekly_improvement_tests.py`、`WEEKLY-REPORT-IMPROVEMENT-REPORT.md`。
- 关键可运行性：当前脚本可完成 dry-run 回放并通过服务端 `markdown:parse`（tags 为空数组、TABLE 可解析）。
- 说明：`/var/log/tic_weekly.log` 曾在 2026-11-23 09:30 出现过 `NameError: normalize_daily_item is not defined` 的正式发布失败；本轮回放在当前代码下可运行，属于“历史失败已在代码修复后恢复”的情况。

**结论：有条件通过（修复后可运行，但需确认 cron 在下次周期确实不再触发回归性 NameError）。**

### 13.2 真实数据回放验收（不调用 LLM）
- 日报覆盖：期望 7 份、实际存在 7 份、缺失日期为空（来自本地归档文件存在性盘点）。
- 归档事实来源：全部来自 `indexes/daily/<YYYY>/tic-daily-YYYY-MM-DD.json` 的 selected 条目。
- 回放结果服务端校验：
  - `verify_via_server(md, allowed_tags=[])` 返回 **ok=True**
  - `detail.tags=[]`
  - `detail.has_table=True`

**结论：已通过。**

### 13.3 跨日报事件关联质量（抽查事件）
抽查约束说明：本自然周在周报门禁（FULL/PARTIAL 且窗口内）通过的 eligible 事件只有 6 条，无法满足“抽查至少 10 条事件”的字面数量要求。为不降低核验深度，本轮做法为：
- 对 eligible 事件：**全量抽查 6 条**
- 对候选池事件：额外抽查按 score 排序的前 10 条（含未通过门禁的事件），用于检查是否存在明显错误归并/误合并。

1) **归并同一事件的不同报道**
- `github-release:apache/incubator-seata` 链内合并两条 FULL_TEXT：`v2.1.0` 与 `V2.6.0`（多版本归并正确）。
- `github-release:open-policy-agent/opa` 链内合并两条 FULL_TEXT：`v1.21.0` 与 `v1.22.4`（多版本归并正确）。
- `Inside the Codex sandbox`、`Hebbia sees improvements...` 各自只合并到单条（符合本周归档实际）。

2) **避免把不同项目的独立事件误合并**
- 在候选池前 10 条中，能明确看到多条“未通过门禁”的 AI 安全相关条目，其 chain_key 退回为标题本身（未参与周报正式链路），未观察到明显跨项目链误合并。

3) **事件状态（NEW/UPDATED/CONTINUED/...）合理性**
- 本周所有纳入 chain 的事件状态均为 **NEW**（因为在本周与上一周对比后没有识别到同一 chain 的新增 core_facts 差分；或差分被证据门控置空）。

**结论：已通过（在本周门禁数据量有限场景下），有条件通过（若下周期出现更多跨日链，需进一步抽查 UPDATED/REASSESSED 的正确性）。**

### 13.4 趋势分析质量（抽查至少 4 个趋势主题）
同样受限于本周门禁数据量：本轮回放生成的 `topic_summaries` 仅 2 个（动态 multi-version 信号主题：Seata、OPA），无法满足“至少 4 个趋势主题”的字面数量要求。

对这 2 个趋势的证据/限定核验：
- 两个趋势的 `evidence_summary` 均直接来自链内 core_facts（但 core_facts 中包含明显的页面导航/布局噪音，如“Skip to content / Navigation Menu...”片段），导致“趋势证据质量”偏弱。
- `stage_summary` 采用 `cur_count/prev_count` 与 `updated_count` 等可观测计数生成逻辑，虽具备门控（evidence_parts 为空不会输出），但**趋势“技术成熟度/产业采用”类维度基本无法仅凭出现次数充分判别**，本周输出属于“事件驱动的阶段关注”，而非“成熟度/采用度变化”的强结论。

**结论：有条件通过（趋势存在，但证据片段噪音过多，且阶段判别更偏“出现/关注”而非“成熟度/采用”量化）。**

### 13.5 技术建设建议质量（覆盖 Spring Cloud/Agent/MCP 等体系）
本周回放生成的建议内容只有 **1 条建议（建议 PoC）**，且其描述偏通用“最小回归 PoC + 验收边界”，未覆盖你要求的体系映射维度：
- 未明确关联 Spring Cloud / Spring AI / Nacos / MCP-A2A / Agent 微服务 / DM8 / Flink CDC / 湖仓一体 / BPMN / 信创体系（至少在建议文本中未出现对应组件级落点）。
- 未给出“预期收益/主要风险/前置条件”结构化要素，更多是行动方向与验收指标。

**结论：未通过（建议内容在本周回放样本上无法满足“结合现有技术体系 + 风险/收益/前置条件”的质量标准）。**

### 13.6 Memo 发布格式验收（解析验证，不发布）
- 回放输出的 Markdown：`/tmp/tic_weekly_realbackplay_2026-11-16_2026-11-22.md`
- 服务端解析验证：
  - tags 精确为空数组：**tags=[]**
  - 表格节点：**has_table=True**
  - 标题语法：首行已通过 `normalize_sections` 转为加粗形式，未发现额外 `# 标题`触发项

**结论：已通过。**

### 13.7 Cron 与正式运行验收
1) **执行时间与时区**
- `CONFIG/schedules.md` 写明周一 09:30（Asia/Shanghai）。
- 本机实际 cron 条目未在系统/用户常规 crontab 段落中直接检索到（可能由外部机制触发），但 runner 脚本本身符合预期：`~/.hermes/scripts/hermes-tic-weekly-runner.sh` 调用 `tic_weekly_report.py --publish`。

2) **读取上一完整自然周**
- 当前周报脚本基于 `week_end_from_run_date()` 推导自然周窗口；理论上满足“周一生成上一自然周”。

3) **重复任务与失败后重复发布风险**
- 脚本层面：使用 `marker_is_posted(tic_id)` 避免重复发布，且 marker 只在 readback+tags 校验成功后写入。
- 风险证据：`/var/log/tic_weekly.log` 曾出现过正式发布失败（NameError），说明需要确保下次 cron 触发时不再复现此类回归。

**结论：有条件通过（结构正确但最近一次正式 runner 曾失败；需依赖下次周期的真实成功运行做最终确认）。**

### 13.8 历史报告对比（同周期新旧）
由于缺少“正式（非 TEST）”历史周报可对照，本轮采用同周期不同 TEST 回放版本作为“新旧对比”的替代：
- 对比对象：
  - NEW：本轮回放输出（`/tmp/...REPLAY...`）
  - OLD：`.../weekly/2026/tic-weekly-2026-11-16-to-2026-11-22-TEST143816.md`
- 观察到变化：
  - 事件数量从约 5→4
  - 趋势主题从 3→2（与本周门禁命中的 chain 集合变化一致）
  - 但核心问题仍存在：core_facts 中包含导航噪音，导致趋势证据质量偏弱。

**结论：有条件通过（对“是否只重排”有一定证据，但缺少正式历史版本，无法严格证明全量提升）。**

### 13.9 汇总验收状态（按 5 个问题分项）
- 代码实现验收：**有条件通过**
- 真实数据回放验收：**已通过**
- 跨日报事件关联：**已通过 / 有条件通过**
- 趋势分析质量：**有条件通过**
- 技术建设建议质量：**未通过**
- Memo 格式验收：**已通过**
- Cron 正式运行验收：**有条件通过**
- 历史对比：**有条件通过**

## 14. 第三轮：针对性缺陷修复与正式运行准备（已完成本地验收）
### 14.1 normalize_daily_item NameError 根因与修复
- 根因（2026-11-23 正式 runner 失败现象对应）：`tic_weekly_report.py` 在正式发布路径被调用时，曾出现 `NameError: normalize_daily_item is not defined`，说明当时 runner 进程内缺少 `normalize_daily_item` 的显式导入。
- 修复：当前 `tic_weekly_report.py` 已从 `tic_utils` 显式导入 `normalize_daily_item`。
- 验证：已完成 `python3 -m py_compile` 语法检查，并执行独立进程 dry-run：`python3 tic_weekly_report.py --dry-run --date 2026-11-24 --test`（exit_code=0）。

### 14.2 技术建设建议生成机制调整
- 将建议从“单字符串输出”升级为结构化字段输出：每条建议包含 `情报依据/影响/建议行动/预期收益/主要风险/前置条件/验收标准`。
- 证据门控策略保持：
  - 情报驱动建议（A 层）：仅基于 `topic_summaries`（其生成本身有证据/数量门控）生成 PoC/研究。
  - 现有技术体系影响评估（B 层）：基于本周有效证据做“能否判断”的边界说明；无证据即明确输出“本周无足够新情报，不作判断”。
- 本轮干运行抽检：最新一份 dry-run 周报中已看到建议段落包含上述关键字段标签。

### 14.3 情报供应链诊断（为何 eligible 仅 6 条）
- 选择同一自然周：**2026-11-16 ~ 2026-11-22**。
- 使用当前周报脚本的筛选逻辑复盘得到：
  - 归档加载 items_all=54
  - 满足 FULL/PARTIAL 且窗口内的 eligible_items=6
- 关键原因：在窗口内、且非纯股票评级的候选里，绝大多数条目缺失 `fetch_status/status`（fetch_status 为 '' 的有 42 条），周报只接受 `FULL_TEXT/PARTIAL_TEXT`，因此 eligible 自然受限。
- 结论：本周“eligible 数量偏少”主要来自日报归档阶段 FULL/PARTIAL 供给不足，而非周报筛选规则过严。

### 14.4 正文噪音过滤情况（网页导航 UI 噪音）
- 复现到的噪音来源：在 `tic-daily-2026-11-22.json` 的 FULL_TEXT 的 `core_facts` 中发现包含 “Skip to content / Navigation Menu / GitHub Repository hosting …” 的 UI 噪音。
- 修复：在 `tic_weekly_report.py` 的 `build_chain_map()` 中新增 `_is_ui_noise_core_fact()`，对这些极窄口径 UI 噪音从链 `core_facts` 中剔除。
- 验证：最新 dry-run 周报文件已 grep 无命中 `Skip to content / Navigation Menu / GitHub Repository hosting` 关键字。

### 14.5 回归测试（本轮新增覆盖点）
- 执行：`python3 tic_weekly_improvement_tests.py`
- 结果：**18/18 通过**。
- 新增覆盖点包括：
  - 噪音过滤不会进入 `chain core_facts`
  - 建议输出字段完整且收益/风险/前置/验收非空
  - `chain_states` 为空时不强行生成 PoC
  - B 层无证据时明确“不作判断”
  - 独立进程 dry-run 正常退出 0

### 14.6 下一次正式 Cron 安全运行准备
- 调度：`~/文档/technical-intelligence/CONFIG/schedules.md` 规定周一 **09:30（Asia/Shanghai）** 周报发布。
- runner：`~/.hermes/scripts/hermes-tic-weekly-runner.sh` 指向 `tic_weekly_report.py --publish`。
- 本轮保证：已消除 NameError 风险、建议结构化逻辑与 Memo 格式校验模块未改变。

### 14.7 尚未验证事项（需要下一次真实 cron 回归确认）
- 本轮未执行正式“生产发布（--publish）端到端创建 + 读取正式 Memo tags”的完整闭环；当前以 dry-run + 回归测试的解析校验为主。
- 建议在下一次 cron 触发后，检查 `/var/log/tic_weekly.log` 是否仍有运行时异常，并确认 posted 去重是否按预期阻止重复发布。

## 最终判断（按验收点逐项结论）
- 周报是否已经摆脱简单日报汇总模式：**是**（跨日链 + 趋势对比 + 结构化行动建议）。
- 是否具备跨日报事件关联能力：**有条件通过**（本周期门禁通过事件仅 6 条；归并/误合并未见明显错误，但需在下一周期重点验证 UPDATED/REASSESSED）。
- 是否能够形成有证据的趋势判断：**有条件通过**（证据片段已在链证据层过滤导航 UI 噪音（不再包含 Skip to content 等关键字），但因本周期 eligible 样本仅 6 条，趋势数量与维度仍受限）。
- 是否能结合历史周报分析趋势变化：**有条件通过**（本周期输出趋势主题仅 2 个，且固定主题未命中；历史对比偏弱，需要在后续周度样本中补足）。
- 是否能给出实际可执行的技术建议：**有条件通过**（本轮已把建议升级为结构化字段并引入体系影响评估 B 层；A 层在本周期主要以“多版本迭代链最小回归 PoC + 证据门控”呈现，因 eligible 样本仅 6 条，未在 Spring Cloud/MCP/DM8 等上形成更具体到组件级的 PoC）。
- 是否已经完成 Memo 发布和页面验收：**有条件通过**（回归测试覆盖了 TEST Memo 的 tags/表格校验与页面解析；本轮未执行正式（非 TEST）Memo 发布端到端）。
- 下一次周报是否会自动使用新流程：**有条件通过**（若 cron 在下一周期触发时仍能成功运行并写入 marker，则自动使用新流程；当前正式 runner 曾在 2026-11-23 09:30 出现 NameError）。
