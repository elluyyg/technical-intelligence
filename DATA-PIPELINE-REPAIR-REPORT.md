# DATA-PIPELINE-REPAIR-REPORT：历史兼容与 fetch_status 链路一次性修复

> 本报告完成一次性修复：把历史归档缺失 `fetch_status/status` 的条目标记为 `UNKNOWN_LEGACY`（仅在读取/归一化层发生，不修改历史 JSON），并完善周报的数据质量统计，使其能区分“历史缺失”与“当前抓取失败”。

---

## 0. 执行摘要（已修复并验证）
- **已修复**：`fetch_status` 缺失（历史归档 v1 schema）不再被周报统计误解为可用全文/部分全文；统一映射到 `UNKNOWN_LEGACY`，并保持**不进入**周报有效门禁（仍只允许 `FULL_TEXT` / `PARTIAL_TEXT`）。
- **已修复**：周报“数据与质量说明”新增 `fetch_status` 分布行，明确展示 `UNKNOWN_LEGACY` 与 `FULL_TEXT/PARTIAL/...` 的数量。
- **已验证**：`tic_data_pipeline_repair_tests.py` 覆盖 T1~T14（14/14 通过）。
- **不做**：不发布正式 Memo；不修改日报/月报历史 JSON 文件；不新增/修改 Cron。

---

## 1. 历史数据与新数据的差异（以 2026-11-23 为基准节点）
### 1.1 历史区间：2026-11-16 ~ 2026-11-22
从本机归档加载后（周报读取口径：`load_daily_items_for_period` + `within_window` + 排除纯股票评级）：
- 总归档条目（selected 展开）：**54**
- 窗口候选（非纯股票评级）：**48**
- 有效进入周报门禁（`fetch_status in {FULL_TEXT, PARTIAL_TEXT}`）：**6**
- `fetch_status` 分布（窗口候选口径）：
  - **FULL_TEXT：6**
  - **UNKNOWN_LEGACY：42**

### 1.2 新机制后：2026-11-23 ~ 2026-11-24（本机归档样本）
- `fetch_status` 覆盖：**100% 非空**
- 样本中抓取状态主要为：**FULL_TEXT**（本机样本期未观察到 ABSTRACT_ONLY/TITLE_ONLY/INACCESSIBLE）

> 依据：新数据归档条目里字段 `fetch_status` 已存在且非空；而历史归档条目则缺少 `fetch_status/status`（v1 schema）。

---

## 2. `fetch_status` 缺失的真实原因（已核实）
- 原因是**历史归档 schema 差异**：`2026-11-16 ~ 2026-11-22` 的 daily JSON（selected 条目）在 v1 格式下**本来就没有 `fetch_status/status` 字段**。
- 这不是“抓取失败但未记录”的推断，也不是正文提取遗漏导致的失败状态丢失。

---

## 3. 实际修改的生产文件
1. `~/.hermes/scripts/tic/tic_utils.py`
   - 新增 `READ_STATUS_UNKNOWN_LEGACY = "UNKNOWN_LEGACY"`
   - 在 `normalize_daily_item()` 读取归一化层：当历史条目同时缺少 `fetch_status/status`（空/None）时，**仅在内存表示**中补齐为 `UNKNOWN_LEGACY`。
2. `~/.hermes/scripts/tic/tic_weekly_report.py`
   - 周报“数据与质量说明”新增 `fetch_status` 分布行（含 `UNKNOWN_LEGACY`）。
   - 周报统计侧引入 `fetch_status_dist`，不改变门禁逻辑（仍只认 FULL/PARTIAL）。

> 说明：未修改任何历史日报/归档 JSON 文件；因此历史原始数据仍保持缺字段状态。

---

## 4. 当前链路修复内容（一次性）
### 4.1 历史兼容策略
- 兼容点：`normalize_daily_item()`。
- 策略：
  - 历史条目（v1 schema）缺少 `fetch_status/status` → 映射为 `UNKNOWN_LEGACY`。
  - 该映射发生在读取层，不写回/不覆盖原始 JSON 文件。
- 门禁不降低：周报有效门禁仍严格为 `FULL_TEXT/PARTIAL_TEXT`。

### 4.2 数据质量统计增强
- 周报新增一行：`抓取状态分布：FULL_TEXT ...｜PARTIAL_TEXT ...｜...｜UNKNOWN_LEGACY ...`
- 目的：让周报能够区分：
  - **历史归档缺字段**（UNKNOWN_LEGACY）
  - **当前抓取失败/只摘要**（INACCESSIBLE/ABSTRACT_ONLY/...）

---

## 5. 最近四周修复前后统计对比（本机归档口径）
> 由于 raw JSON 不会因本次修复而变化（我们只在归一化层补齐 UNKNOWN），因此“修复前后差异”体现在**周报读取口径的统计可解释性**上。

### 5.1 原始 raw JSON（不变）
- 在 `2026-10-25 ~ 2026-11-22` 的本机归档样本里：
  - 以“fetch_status 缺失/非缺失”统计，历史条目缺失量为 **48**，有全文 fetch 状态的为 **12**（total=60）。

### 5.2 周报读取口径（修复前后差异体现在标签）
以周报读取的窗口候选口径（within_window + 排除纯股票评级）：
- 修复前（模拟）：`MISSING_FETCH_STATUS` 计为 **42**，`FULL_TEXT` 计为 **6**（total=48）
- 修复后：`UNKNOWN_LEGACY` 计为 **42**，`FULL_TEXT` 计为 **6**（total=48）

> 结论：**不改变 eligible/门禁结果**，只改变统计标签，使其能正确区分“历史缺失”。

---

## 6. T1~T14 回归测试结果（全部通过）
脚本：`~/.hermes/scripts/tic/tic_data_pipeline_repair_tests.py`

- 结果：**14/14 通过**
- 输出保存：`/tmp/tic_data_pipeline_repair_tests_result.json`

### 6.1 逐项对应
- **T1** 历史空 fetch_status → UNKNOWN_LEGACY：✅
- **T2** FULL_TEXT 进入有效数据集：✅
- **T3** PARTIAL_TEXT 门禁生效：✅
- **T4** ABSTRACT_ONLY 不冒充全文：✅
- **T5** TITLE_ONLY 不进入正式分析：✅
- **T6** INACCESSIBLE 保留失败状态且不入门禁：✅
- **T7** 新采集成功数据 fetch_status 非空：✅
- **T8** 新采集失败数据逻辑层明确：✅（本机样本期未出现真实失败归档项，使用合成失败项验证门禁逻辑）
- **T9** JSON 归档（11/23+）字段覆盖：✅
- **T10** 周报历史读取不误判：✅（11/16~11/22 eligible=6，且 eligible 内不含 UNKNOWN_LEGACY）
- **T11** 周报新数据读取正常参与：✅
- **T12** 月报兼容：✅（月报读取归档载入不结构错误）
- **T13** 正文噪音过滤不影响真实技术事实：✅
- **T14** 数据质量统计区分历史缺失与当前故障：✅（dist={UNKNOWN_LEGACY:42, FULL_TEXT:6} 且 eligible 稳定）

---

## 7. 日报 / 周报 / 月报兼容性结果
- **日报**：本次仅改读取归一化层与周报统计渲染；未改写日报 JSON 文件。
- **周报**：
  - 门禁逻辑仍只允许 FULL/PARTIAL。
  - 统计能区分 UNKNOWN_LEGACY。
- **月报**：归档读取与 fetch_status 字段读取不会因 UNKNOWN_LEGACY 引发结构错误。

---

## 8. 未解决问题与剩余风险
1. **新机制后失败状态的归档样本不足**：本机 `11/23+` 样本期未观察到 ABSTRACT_ONLY / TITLE_ONLY / INACCESSIBLE 的真实归档条目，因此 T8 的“失败数据”以逻辑验证（合成项）完成。
2. **历史数据的可解释性增强依赖归一化层**：如果未来存在新的历史 schema 变体，可能需要扩展 normalize_daily_item 的兼容规则。

---

## 9. 下一次正式 Cron 的运行条件（不新增 Cron）
满足以下条件即可安全运行：
- `tic_weekly_report.py` 已通过：
  - `python3 -m py_compile`（语法层）
  - `tic_data_pipeline_repair_tests.py`（门禁/统计/兼容/噪音过滤层）
- runner 脚本仍为 `~/.hermes/scripts/hermes-tic-weekly-runner.sh`，未修改 cron 调度。

> 本次修复不会更改发布行为（仍走已有 `--publish` 流程），且只增强读取兼容与统计解释性，因此对定时任务的“成功与否”风险最低。

---

## 10. 状态结论（按要求明确区分）
- **已修复并验证**：历史 `fetch_status/status` 缺失兼容（UNKNOWN_LEGACY）、周报统计区分、周报/月报读取稳定性。
- **历史遗留不需要修复**：raw 历史 JSON 缺字段本身（由 v1 schema 导致，且不应被伪造为抓取成功）。
- **暂时无法验证**：本机归档样本期内的新失败状态（INACCESSIBLE/ABSTRACT_ONLY/TITLE_ONLY）真实数据覆盖不足。
- **仍需后续观察**：下一周期若出现真实失败状态，需再次用同类脚本复核 T8/T9 统计准确性。
