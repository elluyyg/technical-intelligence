# TIC 周报测试件泄漏事故：原因分析与整改报告

- **日期**：2026-12-01
- **触发**：用户发现 Memo 上出现 4 条「技术情报周报 2026-W47」（2026-11-29 晚间发布），要求排查原因
- **结论**：4 条均为**验收测试脚本误发到生产 Memos 的泄漏产物**，非正式周报
- **处置**：线上泄漏清理 + 漏发口堵死 + 生产目录与 marker 清理（用户选定方案 1：A+B+C，不补发 W47、不重建历史日报）

---

## 一、现象与影响

2026-11-29 晚间（19:32 / 19:36 / 20:04 / 20:06 CST）Memo 上出现 4 条标题为
`**技术情报周报 2026-W47**` 的周报。用户按「昨晚发布的技术情报周报 2026-W47」检索时命中它们，
误以为是正式周报重复发布。

实际线上共 **5 条** W47 同形条目（另 1 条为 11-29 10:56 CST）：

| Memo ID | 创建时间 (CST) | TIC-ID |
|---|---|---|
| memos/SZrcQyq2shD6Vkxyujouoz | 2026-11-29 10:56 | TIC-W-2026-W47-TEST105649 |
| memos/e4MaAY5sAM5kuewXzBhwJX | 2026-11-29 19:32 | TIC-W-2026-W47-TEST193215 |
| memos/C2BKw4x2Rbe6S9k9UwTXcp | 2026-11-29 19:36 | TIC-W-2026-W47-TEST193648 |
| memos/4i9xvtDJzoaYdvuZYirv8u | 2026-11-29 20:04 | TIC-W-2026-W47-TEST200407 |
| memos/NkQxehHenYs3M7xhVn6FSG | 2026-11-29 20:06 | TIC-W-2026-W47-TEST200608 |

**危害面**：正文标题不含 `-TEST` 后缀，Memo 列表页与正式周报完全同形，无法一眼区分；
TIC-ID 带时间戳 → 永不复用 marker → 每跑一次验收测试就多一条泄漏。

**正式周报未受影响**：真正的周报是 `memos/UEP5aBtDsjd9ZEiPWLL5Mo`
（`**技术情报周报 2026-W48**`，TIC-W-2026-W48，11-30 01:00:54 CST 由 cron 正常发布），始终存在。

---

## 二、根因

### 2.1 直接原因

`tic_weekly_improvement_tests.py` 的 **T7 用例**（原 296–340 行）：

1. 先跑 `tic_weekly_report.py --dry-run --publish --date 2026-11-24 --test`
   → 产出窗口 2026-11-16~2026-11-22（即 W47）、TIC-ID 带 `-TEST<HHMMSS>` 的周报 md；
2. 随后**直接调用 `memo_create(md, ...)` 打生产 Memos**（原第 331 行）；
3. **不删除**——同目录的 `tic_publish_path_test.py` 有 DELETE 清理逻辑，周报改进测试没有。

### 2.2 为什么标题是 W47

`tic_weekly_report.py:1276-1280` 中 `--test` 只影响 TIC-ID 与输出文件名：
`tic_id = f"TIC-W-{week_tag}{suffix_test}"`，而正文标题 `**技术情报周报 {week_tag}**` 不含后缀。
`--date 2026-11-24` → `week_end = 2026-11-22` → `week_tag = 2026-W47`。
测试固定用该日期是因为它是本机归档中存在的区间（11-16~11-22）。

### 2.3 证据链闭合

- 每条 memo 的 `createTime` 与其 TIC-ID 时间戳逐条对齐（`TEST200608` ↔ 20:06:09）；
- `memos/NkQxehHenYs3M7xhVn6FSG` 正文与本地
  `weekly/2026/tic-weekly-2026-11-16-to-2026-11-22-TEST200608.md` **SHA 一致**；
- 5 条内容互相比对差异仅为「生成时间戳 + TIC-ID」两行。

### 2.4 连带污染

| 位置 | 污染内容 |
|---|---|
| `indexes/posted-memos.json` | T15 用例写入假条目 `TIC-W-DEDUPE-TEST → memos/TEST`（该 memo 不存在） |
| 生产 `weekly/2026/` | `tic-weekly-2026-11-16-to-2026-11-22-TEST200608.md`、`-TEST200610.md` |
| 生产 `indexes/weekly/2026/` | 同名 `.json` 两个 |
| 生产 `indexes/posted-memos.json` | 9 条 TEST 条目（含历史 8 条 + 本次假条目） |

子进程未覆盖 `TIC_ROOT`，测试产物直接写进生产归档目录，违反「沙箱验证」纪律。

### 2.5 同类未爆风险

`tic_daily_report.py` 的 `--test --publish` 组合同样无守卫（`:981` 拼 TIC-ID、`:1293` 发布），
一旦有人这样手动跑，会泄漏同形的 TEST 日报。

---

## 三、整改内容（已全部完成）

### 3.1 A｜线上泄漏清理

新增 `tic_cleanup_leaked_memos.py`：只按命令行显式给出的 ID 逐条处理，删前 GET 预检、
删后 GET 回验 404，不做模糊匹配。删前已将 5 条完整 JSON 落盘备份。

结果：5/5 删除成功（HTTP 200），5/5 回验 404。

### 3.2 B｜漏发口堵死

| 改动 | 文件 | 说明 |
|---|---|---|
| 新增 `memo_delete()` / `memo_exists()` | `tic_utils.py` | 按 ID 删除 / 按 ID GET 判存在（不信 list 条数） |
| 新增 `assert_publishable(args)` | `tic_utils.py` | `--test` + `--publish` 且非 `--dry-run` → 直接退出 |
| 接入守卫 | `tic_daily_report.py` / `tic_weekly_report.py` / `tic_monthly_research.py` | 三个 main 均已调用，实测退出码 1 |
| T7 闭环 | `tic_weekly_improvement_tests.py` | 正文加 `【TIC测试·非正式周报】` 前缀 → create → readback 校验 `tags==[]` → **finally DELETE + 回验 404** |
| 沙箱化 | 同上（T7 / T13） | 子进程带 `TIC_ROOT` 沙箱；沙箱内软链生产 `indexes/daily` 只读取数 |
| marker 隔离 | 同上（T15） | `POSTED_STATE_PATH` 指向临时文件，生产 marker 不再被写 |
| T8 改造 | 同上 | 改读沙箱内 md，不再扫生产 `weekly/2026/` |
| 新增 T16 | 同上 | 守卫回归用例：`--test --publish` 必须被拒 |

### 3.3 C｜生产目录与 marker 清理

- 生产 `weekly/2026/`、`indexes/weekly/2026/` 的 4 个 `*-TEST*` 文件**移入**
  `_backup/20261201-165315/local-test-artifacts/`（保留原始 mtime，不直接删）；
- `posted-memos.json` 清理 9 条 TEST 条目，改写前备份到 `indexes/_backup/marker-clean/`；
  **16 条正式条目全部保留**（即使其 memo 已被人工删除，保留 marker 可防历史报告被重复发布）；
- 新增 `tic_marker_audit.py`（按 ID GET 核对 marker 指向的 memo 是否存在）与
  `tic_marker_clean_test_entries.py`（带 `--dry-run`）。

---

## 四、验收实测

| 项 | 结果 |
|---|---|
| 线上 W47 标题 memo | 0（原 5 条已清） |
| 线上含 TEST / TIC测试 标识 memo | 0 |
| 线上技术情报类 memo | 9 条，全为正式件 |
| 生产目录 `*TEST*` 残留扫描 | 空 |
| marker | 16 条正式 / 0 条 TEST |
| `tic_weekly_improvement_tests.py` | **22/22 通过**（新增 T7.3 / T7.4 / T15.2 / T16.1） |
| `tic_quality_tests.py` | 60/60 通过 |
| `tic_data_pipeline_repair_tests.py` | 14/14 通过 |
| `tic_memo_compression_tests.py` | 113/113 通过 |
| `tic_format_tests.py` | 39/41（T3.7 / T3.8 失败，见下） |
| `tic_run_check.py` | ✅ 通过，exit=0 |
| 8 个改动脚本 py_compile + 真实 import | 全部 OK |

**T3.7 / T3.8 失败是整改前既有失败**（2026-11-29 同一套件同样失败）：原因是线上
`TIC-D-20261123` 原 memo `memos/bNMHhPpCNCPFom8YZ5R4XN` 已被人工删除，与本次改动无关。

---

## 五、遗留项与决策

### 5.1 W47（2026-11-16~11-22）正式周报未发布 —— **用户决策：不补发**

原因链：`/var/log/tic_weekly.log` 显示 2026-11-23 09:30 那次周报任务跑的是旧路径
`~/.hermes/scripts/tic/tic_weekly_report.py`，崩在
`NameError: name 'normalize_daily_item' is not defined`；随后 TIC 脚本整体迁到 expert profile、
cron 由周一 09:30 改为周一 01:00，首个成功运行变成 11-30（窗口 11-23~11-29 = W48），
于是该周被整周跳过。

不补发的理由：补发会让线上出现 W47 排在 W48 之后的乱序周报。该缺口已记录于
`technical-intelligence-tic` skill 的 Pitfall 45，供后续查历史周报缺口时参考。

### 5.2 6 条正式 marker 条目指向已删除的 memo —— **用户决策：不重建**

`TIC-D-20261122` / `-TR1` / `-R1` / `-R2`、`TIC-D-20261123`、`TIC-D-20261126`
对应的 memo 在线上已不存在（历史人工清理所致）。marker 予以保留，作用是**防止这些历史报告
被重复发布**；如日后确实需要重建这几期，再单独处理。

---

## 六、留档位置

| 内容 | 路径 |
|---|---|
| 5 条泄漏 memo 完整 JSON + SHA256 | `~/文档/technical-intelligence/_backup/20261201-165315/memos-leaked/` |
| 4 个生产目录测试件（保留原 mtime） | `~/文档/technical-intelligence/_backup/20261201-165315/local-test-artifacts/` |
| marker 改写前原文 | `~/文档/technical-intelligence/_backup/20261201-165315/posted-memos.json.before` |
| marker 清理前备份 | `~/文档/technical-intelligence/indexes/_backup/marker-clean/posted-memos.before-clean-9.json` |

---

## 七、Git 状态

本次改动均在 `~/.hermes/profiles/expert/scripts/tic/`（expert profile 脚本区）与
`~/文档/technical-intelligence/`（非 Git 仓）。**未执行任何 `git add` / `commit` / `push`**，
提交与推送由用户决定。
