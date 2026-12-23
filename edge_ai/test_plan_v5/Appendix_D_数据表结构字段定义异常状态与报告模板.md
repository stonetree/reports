# 附录 D　数据表结构、字段定义、异常状态及报告模板

> **工程契约**：本附录为所有设备执行 Agent、自动入库校验脚本（`validate_phase_bundle.py`）与 9 页报表生成脚本（`build_v5_xlsx_report.py`）的唯一 Schema 权威定义。所有 CSV 均采用 **UTF-8（无 BOM）**、英文小写下划线列名、十进制数值；**空字段一律留空代表 `null`，严禁补 `0`**。

---

## D.1 七张核心数据表字段 Schema

### 1. `tables/run.csv`（主键：`run_id`）
| 列名 | 类型 | 可空 | 说明与约束 |
| :--- | :--- | :---: | :--- |
| `run_id` | string | 否 | 全局唯一，建议 `{point_id}_r{repeat}_{YYYYMMDDHHMMSS}` |
| `protocol_id` | string | 否 | 对应冻结 `manifest.json` 的协议版本 |
| `point_id` | string | 否 | 关联 `EdgeAI_V5_Phase_Plan.csv`（`PACKAGE` 子项用 `{point_id}__{suffix}`） |
| `device_id` | enum | 否 | `spark` / `rk3588` / `mac_m4pro` / `amd495`（扩展新机追加） |
| `case_id` | string | 否 | `D00`, `D01`, `L01`–`L07`, `Q01`–`Q03`, `V01`, `V02`, `H01`, `AA0`, `AA1`, `MC1`, `MC2`, `ME1`, `ME2`, `MA1`, `MA2`, `X01`, `X02` |
| `stack_id` | enum | 否 | `ENV` / `A` / `B` / `PAIR` / `SUITE` |
| `backend` | string | 否 | 实测生效后端（如 `llama.cpp_cuda`, `llama.cpp_cpu_4xA76`, `vllm_cuda`, `rkllm_npu`, `rknn_npu`, `ort_cpu_fp32`, `trt_gpu`） |
| `model_sha256` | string | 否 | 实际加载权重 SHA-256（无模型任务填 `NA`） |
| `input_set_sha256` | string | 否 | 输入请求集/数据集清单 SHA-256 |
| `config_sha256` | string | 否 | 完整命令行与参数配置文件 SHA-256 |
| `cache_state` | enum | 否 | `process_cold` / `model_resident` / `prefix_warm` / `na` |
| `timing_boundary` | enum | 否 | `loopback_http_stream` / `sdk_internal` / `offline_bench` / `in_memory_e2e` / `video_stream_e2e` / `suite_native` |
| `repeat` | int | 否 | 轮次编号（1, 2, 3, 4；非重复项填 `1`） |
| `status` | enum | 否 | `RUNNING` / `PASS` / `ERROR` / `TIMEOUT` / `RESOURCE_LIMIT` / `UNSUPPORTED` / `INVALID` / `NOT_TRIGGERED` |
| `quality_status` | enum | 否 | `PASS` / `FAIL` / `UNMEASURED` / `NO_REFERENCE` |
| `slo_status` | enum | 否 | `PASS` / `FAIL` / `NO_SLO` |
| `reason` | string | 是 | 非 `PASS` 或特殊状态必填原因 |
| `parent_run_id` | string | 是 | 瞬态重试或 Phase 5 诊断时指向原始 `run_id` |
| `start_ns` / `end_ns` | int64 | 是 | 本机单调时钟起止纳秒（未运行留空） |
| `start_utc` / `end_utc` | string | 是 | ISO-8601 UTC 起止时间 |
| `raw_path` | string | 是 | 指向 `raw_outputs/` 或 `profiles/` 的相对路径 |

### 2. `tables/input.csv`（主键：`run_id + input_id`）
`run_id` (str), `input_id` (str), `stream_id` (str), `scheduled_ns` (int64), `send_ns` (int64), `input_tokens` (int, 视觉可空), `target_tokens` (int, 视觉可空), `deadline_ms` (float, 无 SLO 留空)。

### 3. `tables/span.csv`（主键：`run_id + input_id + stage + seq`）
`run_id` (str), `input_id` (str), `stage` (enum: `first_non_empty`, `stream_chunk`, `complete`, `tokenize`, `queue`, `prefill`, `decode`, `decode_vpu`, `preprocess`, `copy`, `infer`, `postprocess`), `seq` (int), `clock_id` (str, 如 `CLOCK_MONOTONIC_RAW`), `start_ns` (int64), `end_ns` (int64), `token_count` (int, 合并 chunk 标实际计数或空)。

### 4. `tables/outcome.csv`（主键：`run_id + input_id`，与 `input.csv` 严格 1:1）
`run_id` (str), `input_id` (str), `status` (enum: `PASS`/`TIMEOUT`/`ERROR`/`FRAME_DROP`/`RESOURCE_LIMIT`), `first_ns` (int64, 空代表无输出), `last_ns` (int64), `done_ns` (int64), `output_tokens` (int), `is_merged_chunk` (bool), `quality_pass` (bool, 未测留空), `deadline_pass` (bool, 无期限留空), `reason` (str)。

### 5. `tables/telemetry.csv`（主键：`run_id + mono_ns + sensor_id`）
`run_id` (str), `mono_ns` (int64), `ts_utc` (str), `sensor_id` (str, 如 `gpu_power`, `soc_temp`, `mem_avail`, `npu_core0`, `ddr_freq`, `swap_used`, `psi_mem`), `metric` (str), `value` (float, **缺测留空严禁填 0**), `unit` (str, 如 `W`, `C`, `MiB`, `%`, `MHz`), `scope` (enum: `chip`/`board`/`system`/`process`/`runtime_hwm`), `source` (str, 如 `nvidia-smi`, `/proc/meminfo`, `/sys/kernel/debug/rknpu/load`), `missing_reason` (str, 有值时留空)。

### 6. `tables/summary.csv`（每行一个测点与一个统计量，100% 可重算）
`protocol_id`, `case_id`, `device_id`, `stack_id`, `model_id`, `input_tier`, `output_tier`, `concurrency`, `cache_state`, `timing_boundary`, `repeat` (`1/2/3/ALL`), `metric`, `value`, `unit`, `n_total`, `n_valid`, `n_fail`, `comparable_grade` (`A_CONTROLLED`/`B_SAME_QUALITY`/`SPEED_ONLY`/`DIAGNOSTIC`), `source_run_ids`。

### 7. `tables/benchmark_result.csv`（主键：`run_id + scenario + metric`）
`run_id`, `suite`, `release`, `commit`, `profile_id`, `scenario`, `model_revision`, `dataset_hash`, `backend`, `quality_metric`, `quality_value`, `validity`, `result_grade` (`SMOKE`/`INTERNAL`/`NATIVE_PARTIAL`/`NATIVE_VALID`/`PUBLISHED_REFERENCE`), `metric`, `value`, `unit`, `artifact_path`, `reference_url`。

---

## D.2 状态字典与异常判定速查

| 状态枚举域 | 允许取值及唯一语义 |
| :--- | :--- |
| **排期计划状态** (`EdgeAI_V5_Phase_Plan.csv`) | `PENDING`（设备未到货/批次未签发）；`BLOCKED`（前置/资产缺失）；`READY`（可执行） |
| **执行状态** (`run.status`) | `RUNNING`；`PASS`（完成有效采集）；`ERROR`；`TIMEOUT`；`RESOURCE_LIMIT`（OOM/换页/热告警）；`UNSUPPORTED`；`INVALID`（协议违约/截断）；`NOT_TRIGGERED`（`X01` 无异常触发） |
| **质量与 SLO 状态** | `quality_status`: `PASS` / `FAIL` / `UNMEASURED` / `NO_REFERENCE`；`slo_status`: `PASS` / `FAIL` / `NO_SLO` |
| **Phase 3 场景适配结论** | `已达标` / `未达标` / `缺业务门槛` / `环境不支持` / `未执行` |
| **Phase 5 诊断结论** | `证实` / `证伪` / `证据不足` |

---

## D.3 七项自动入库校验规则（`scripts/validate_phase_bundle.py`）

1. **排期对齐检查**：读取 `EdgeAI_V5_Phase_Plan.csv` 当前目标 `phase`，核对每条 `point_id` 在 `run.csv` 均有对应行（含占位或展开子行）。
2. **主键去重检查**：校验 7 张 CSV 复合主键 0 重复。
3. **1:1 样本守恒检查**：`set(input[run_id, input_id]) == set(outcome[run_id, input_id])`，确认无静默删行。
4. **时钟单调与防补零检查**：`outcome.status == PASS` 行必须满足 `send_ns <= first_ns <= last_ns <= done_ns`；检查所有含 `missing_reason` 的遥测行 `value` 必须为空（`""`），若出现 `0` 立即报错拦截。
5. **比较键一致性检查**：所有 `stack_id == A` 的 `L01/L02` 行核对 `model_sha256` 与 `input_set_sha256` 全机一致；不一致自动报错阻断横评合并。
6. **证据文件存在检查**：校验 `run.raw_path` 与 `benchmark_result.artifact_path` 对应文件/目录真实存在且字节数 > 0。
7. **重算对齐与分位数合法检查**：从五表重算 `summary.csv` 各项指标（相对误差 < 1e-6）；拦截在 `n_valid < 100` 时输出 `P95` 或 `n_valid < 1000` 时输出 `P99` 的违规行。

---

## D.4 九页决策型 XLSX 报告模板规范（`scripts/build_v5_xlsx_report.py`）

### 1. 固定 9 个 Sheet 名称与版式约定
1. `00_结论与覆盖`（排期 147 条状态透视 + 五大问题结论 + 功耗与可比边界声明）
2. `01_环境与版本`（四机并列指纹 + `manifest` 哈希 + 引擎 commit + 传感器范围）
3. `02_同框架横评`（行 = `L01`/`L02`/`L03`/`V01-A` 负载档 × 指标；列 = `spark` / `rk3588` / `mac_m4pro` / `amd495`）
4. `03_同机A_B对照`（同机 `A`、`B`、转换差、`Q01` 质量差、公式 `=IFERROR(B/A,"N/A")`、`=IFERROR(1-B/A,"N/A")`、轮间极差、是否可比、推荐结论）
5. `04_场景与质量`（任务适配能力矩阵 + `Q01/Q02/Q03/V01` 质量总账）
6. `05_行业基准`（`AA1`/`MC1-MC2`/`ME1-ME2`/`MA1-MA2`/`PUBLISHED_REFERENCE` 分区 + `result_grade` 隔离着色）
7. `06_资源与持续性能`（`H01` 15 分钟保持率曲线与统计 + `L07`/`X02` 观测峰值与受控区间 `(a, b]`）
8. `07_诊断与收益`（`X01` 七要素闭环表与优化优先级）
9. `08_缺项与审计`（全部阻塞/未到货/失败/不支持明细 + `run.csv` 索引 + 7 项入库校验结果）

### 2. 视觉样式、公式与图表要求
- **字体与色系**：`微软雅黑` / `Calibri`；表头 `#1E2761` 白字粗体居中换行；分区条 `#D9E2F3` 深蓝粗体；斑马纹 `#FFFFFF` / `#F7F9FC`；边框 `#D0D7DE`。
- **条件着色**：`PASS` / `已达标` / `NATIVE_VALID` / `证实(已优化)` 浅绿 `#E6F4EA`（字 `#137333`）；`NATIVE_PARTIAL` / `未分出优劣` / `缺业务门槛` 浅黄 `#FEF7E0`（字 `#B06000`）；`FAIL` / `ERROR` / `TIMEOUT` / `RESOURCE_LIMIT` / `INVALID` 浅红 `#FCE8E6`（字 `#C5221F`）；`PENDING` / `BLOCKED` / `UNSUPPORTED` / `NOT_TRIGGERED` / `N/A` 浅灰 `#F1F3F4`（字 `#5F6368`）。
- **空值与公式**：未到货/缺测/不可比单元格统一写 `"N/A"` 或留空（**绝不写 `0`**）；所有派生指标用原生 Excel 公式 + `IFERROR(..., "N/A")`；交付前须用 LibreOffice 重算并经 `openpyxl(data_only=True)` 确认 **0 个公式报错**。
- **自适应与原生图表**：全表冻结表头、开 AutoFilter、按中文双宽自适应列宽与行高、横向一页宽打印；按当前阶段已到位数据在 `02`、`03`、`05`、`06` 页自动生成原生 `openpyxl.chart` 柱状/折线图（仅对已产生有效数据的系列绘图，不把未到货设备画成 0 柱）。
