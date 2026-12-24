# 附录 D　数据表结构、字段定义、异常状态及双路线报告模板（V6.1 唯一 Schema 权威）

> **唯一 Schema 声明**：本附录是 V6.1 全部数据表、状态与枚举字典、按 `lane_id` 驱动的校验规则及两份 9 页报表模板的**唯一权威定义**。所有 CSV 采用 **UTF-8（无 BOM）**、英文固定列名、十进制数值；**空字段留空表示 `null`，严禁补 `0`**。

---

## D.1 七张核心数据表字段 Schema

### 1. `tables/{route_id}/run.csv`（主键：`run_id`；仅记录真实执行，严禁伪造未运行行）

| 列名 | 类型 | 可空 | 说明与 V6.1 枚举约束 |
| :--- | :--- | :---: | :--- |
| `run_id` | string | 否 | 全局唯一，建议 `{point_id}_{variant_id}_r{repeat}_{YYYYMMDDHHMMSS}` |
| `route_id` | enum | 否 | **`WS` / `EDGE`**（严禁从 `point_id` 拆字符串推导） |
| `lane_id` | enum | 否 | **`WS` / `CPU_ONLY` / `RK_ACCEL` / `RK_SYSTEM`**（用于驱动后端与证据硬校验） |
| `comparison_group` | string | 是 | 候选跨分支匹配标签（如 `L1_C02_512`、`L1_CQ1`、`MATCH_C06`），最终须结合全比较键核验 |
| `protocol_id` | string | 否 | 对应 `ws_manifest.json` 或 `edge_manifest.json` |
| `point_id` | string | 否 | 关联 `EdgeAI_V6_2_Phase_Plan.csv` 的配置点或展开后 ID |
| `parent_point_id` | string | 是 | `PACKAGE` 展开时指向父 `point_id` |
| `sub_case_id` | string | 是 | 子任务或变体确认标识（如 `cq1_timed_replay`、`c1_confirm`、`bg_corun`） |
| `device_id` | enum | 否 | `WS`: `spark` / `mac_m4pro` / `amd495`；`EDGE`: **`i7_1260p` / `rk3588_1820`**（可扩展白名单） |
| `case_id` | string | 否 | `WS`: `D00/D01/L01/L03-L07/Q01-Q03/H01/AA0/AA1/MC1-2/ME1-2/MA1-2/X01-2`；`EDGE`: `C00-C06/CQ1/CH1/CV1/CX1-2/R00-R01/RV2/M01/ME1-2/RX1-2` |
| `stack_id` | enum | 否 | `ENV` / `A` / `B` / `C0` / `C1` / `C2` / **`R0` / `R1` / `R2`** / `PAIR` / `SUITE` |
| `variant_id` | string | 否 | 版本迭代/筛选标识：`A0`/`B0`/`B1`…`Bn`、`C0`/`C1`/`C2`、`R0`/`R1`/`R2`（及其子版本 `R1_v1` 等）、环境填 `V0` |
| `baseline_run_id` | string | 是 | 版本迭代、候选确认复测或瞬态重试时指向基准/原失败 `run_id` |
| `target_device` | string | 否 | 目标执行单元（如 `CUDA_GPU`/`METAL_GPU`/`HIP_GPU`/`CPU`/`RK3588_NPU`/`RK1820_COPROC`/`BOARD_SYSTEM`） |
| `observed_device` | string | 否 | 实测日志核验后的真实执行单元（混合回退须显式写如 `RK3588_NPU+CPU_FALLBACK`） |
| `backend` | string | 否 | 如 `llama.cpp_cuda`, `vllm_cuda`, `llama.cpp_cpu`, `openvino_cpu`, `ort_cpu`, **`rkllm_npu`, `rknn_npu`, `rknn3_rk1820`** |
| `backend_evidence_path` | string | 否 | 指向证明构建配置、后端枚举、模型放置、协处理器 ID 或回退状态的原始日志路径 |
| `source_model_revision` | string | 否 | 原始上游模型 revision（跨格式配对校验必填；无模型填 `NA`） |
| `model_sha256` | string | 否 | 实际加载权重 SHA-256（`C0` 与 `R0` 同题须一致；无模型填 `NA`） |
| `input_set_sha256` | string | 否 | 输入请求集或合成参数摘要 SHA-256 |
| `config_sha256` | string | 否 | 生效命令行与配置文件 SHA-256 |
| `cache_state` | enum | 否 | `process_cold` / `model_resident` / `prefix_warm` / `na` |
| `timing_boundary` | enum | 否 | `loopback_http_stream` / `sdk_internal` / `offline_bench` / `in_memory_e2e` / `video_stream_e2e` / `suite_native` |
| `repeat` | int | 否 | 轮次编号（1, 2, 3, 4） |
| `status` | enum | 否 | `RUNNING` / `PASS` / `ERROR` / `TIMEOUT` / `RESOURCE_LIMIT` / `UNSUPPORTED` / `INVALID` / `NOT_TRIGGERED` |
| `quality_status` | enum | 否 | `PASS` / `FAIL` / `UNMEASURED` / `NO_REFERENCE` |
| `slo_status` | enum | 否 | `PASS` / `FAIL` / `NO_SLO` |
| `reason` | string | 是 | 状态原因、混合回退说明或变化摘要 |
| `start_ns` / `end_ns` | int64 | 否 | 本机单调时钟起止纳秒 |
| `start_utc` / `end_utc` | string | 否 | ISO-8601 UTC 起止时间 |
| `raw_path` | string | 否 | 指向 `runs/{route}/{dev}/{protocol}/{run_id}/raw/` 的相对路径 |

#### `EDGE` 路线扩展配置列（`edge_run_ext.csv` 按 `run_id` 1:1 关联或作 `run.csv` 扩展列）
`topology`, `threads_decode`, `threads_batch`, `affinity`, `power_mode`, `background_workload_id`, `cpu_seconds`（主控推理进程树 user+sys 秒增量）, `coprocessor_id`（`R2` 必填，含模块型号/数量/链路）, `coprocessor_firmware`, `npu_or_coproc_util_pct`, `host_mem_peak_mib`, `device_mem_peak_mib`（**严禁与主存相加**）, `thermal_throttling`, `is_confirmation_run` (bool，标记 `C03`/`C04` 冻结后独立确认复测)。

### 2–7. 其余六张标准表（主键与核心字段）
- **`input.csv`**（主键 `run_id + input_id`）：`stream_id`, `scheduled_ns`, `send_ns`, `input_tokens`, `target_tokens`, `deadline_ms`。
- **`span.csv`**（主键 `run_id + input_id + stage + seq`）：`stage`（新增 `host_tokenize`, `transfer_h2d`, `coproc_wait`, `coproc_exec`, `transfer_d2h`, `host_sample` 供 `RX1` 拆解）, `clock_id`, `start_ns`, `end_ns`, `token_count`。
- **`outcome.csv`**（主键 `run_id + input_id`，与 `input` 1:1）：`status`, `first_ns`, `last_ns`, `done_ns`, `output_tokens`, `is_merged_chunk`, `quality_pass`, `deadline_pass`, `reason`（`CQ1` 定时业务回放逐题填完整 `send/first/done` 与 `quality_pass`）。
- **`telemetry.csv`**（主键 `run_id + mono_ns + sensor_id`）：`ts_utc`, `metric`, `value`（缺测留空严禁填 `0`）, `unit`, `scope`（`chip`/`board`/`package`/`coprocessor`/`system`/`process`/`runtime_hwm`）, `source`, `missing_reason`。
- **`summary.csv`**（每行一测点一统计量，100% 可重算）：含 `route_id`, `lane_id`, `comparison_group`, `protocol_id`, `case_id`, `device_id`, `stack_id`, `variant_id`, `model_id`, `input_tier`, `output_tier`, `concurrency`, `cache_state`, `timing_boundary`, `repeat`, `metric`（新增 `cq1_correct_per_sec`, `effective_business_tps`, `on_time_correct_rate`, `bg_abs_throughput`, `bg_retention_ratio`, `cpu_core_sec_per_task`）, `value`, `unit`, `n_total`, `n_valid`, `n_fail`, `comparable_grade`, `source_run_ids`。
- **`benchmark_result.csv`**（主键 `run_id + scenario + metric`）：新增 `route_id` 与 `lane_id`，其余字段见 [附录 C](./Appendix_C_行业Benchmark版本执行规则与结果样例.md)。

---

## D.2 计划态、执行态与 V6.1 完整条件字典

| 字典域 | 允许枚举值 |
| :--- | :--- |
| **计划状态** (`EdgeAI_V6_2_Phase_Plan.csv`) | `PENDING` / `BLOCKED` / `READY` |
| **执行状态** (`run.status`) | `RUNNING` / `PASS` / `ERROR` / `TIMEOUT` / `RESOURCE_LIMIT` / `UNSUPPORTED` / `INVALID` / `NOT_TRIGGERED` |
| **全量计划条件 (`condition`)** | **原有**：`CORE`, `MATCHED_BACKEND`, `CONTEXT_OK`, `TOOLS_OK`, `MEMORY_OK`, `SLO_DEFINED`, `AA_MINI_OK`, `AA_FULL_OK`, `OFFICIAL_OK`, `OFFICIAL_CPU_OK`, `ACCURACY_PASS`, `CPU_BACKEND_OK`, `VISION_REQUIRED`, `ANOMALY`, `LIMIT_OK`<br>**V6.1 新增**：`MODULE_PRESENT`（RK1820 模块在位）, `CPU_VERIFIED`（R0 纯 CPU 路径核验）, `RKLLM_OK`（片上 NPU 运行时就绪）, `RKNN3_OK`（RK1820 运行时就绪）, `COMMON_BACKGROUND`（跨平台共同后台任务）, `VIDEO_REQUIRED`（RK 视频专项需求）, `MIXED_REQUIRED`（RK 视频+文本混跑需求）, `OFFICIAL_RK_OK`（RK 官方套件适配） |
| **五项覆盖统计口径** | 计划数 (`planned`)、适用数 (`applicable`)、运行数 (`executed`)、通过数 (`passed`)、可比较数 (`comparable`) |

---

## D.3 自动校验与必过回归用例（`validate_phase_bundle.py` 待实现接口）

1. **排期图校验**：`point_id` 全局唯一、`depends_on` 同机存在且 DAG 无环、无跨机执行阻塞、`route_id`/`lane_id`/`device_id` 白名单合法。
2. **按 `lane_id` 驱动的后端硬校验**：
   - 环境探测行（`stack_id == ENV`）跳过推理卸载检查；
   - `lane_id == CPU_ONLY`（含 `1260P` 与 `R0`）推理行若 `observed_device != CPU` 或缺证据 → 判 `INVALID`；
   - `lane_id == RK_ACCEL`：`R1` 核验片上 NPU 证据，`R2` 核验协处理器 ID 与 `RKNN3` 日志；混合回退显式标出，禁止静默降级；主控正常分词/采样不误判为 NPU 失效。
3. **跨分支匹配防错**：仅当同 `source_model_revision`、同输入集、同输出策略、同并发、同缓存、**同 `timing_boundary`**、有效质量状态（`C0` vs `R0` 另校验同 `model_sha256`）且 `PACKAGE` 展开至同一 `sub_case_id` 时，方可置为可比较；**同模型不同计时边界强制拒配**。
4. **六项必过回归测试场景**：
   - ① `WS` 路线报表与数据中零 RK 记录；
   - ② 无 RK1820 协处理器（`R01` 未过）时，`R0` 与 `R1` 照常放行通过；
   - ③ `CPU_ONLY` 行发生意外 GPU/NPU 卸载时被自动拦截为 `INVALID`；
   - ④ 携带完整协处理器 ID 与 `RKNN3` 日志的 `R2` 合法运行顺利入库；
   - ⑤ 同模型但一端为 `loopback_http_stream`、另一端为 `sdk_internal` 时被自动拒绝配对；
   - ⑥ `slo_status == NO_SLO` 时禁止输出按期有效吞吐与采购定论。

---

## D.4 双份 9-Sheet XLSX 视觉、公式与图表规范（`build_v6_2_xlsx_report.py` 待实现接口）

- **两份完全独立工作簿**：`WS` 维持 V6 9 页结构不变；`EDGE` 输出含 `02_EDGE同题选型对照`、`03_CPU优化与模型边界`、`04_RK片上与协处理器明细`、`06_共存代价与持续性能` 的专属 9 页工作簿（详见 [第 8 章 §8.4](./08_全程共用_测试数据规范与报告生成要求.md#84-两份独立-9-sheet-xlsx-报告架构)）。
- **动态公式与防补零**：五计数覆盖率由当前 `EdgeAI_V6_2_Phase_Plan.csv` 左连接 `run.csv` 动态生成；所有倍数、降幅、保持率、`CPU 核秒/任务`、业务有效吞吐均使用原生 Excel 公式 + `IFERROR(..., "N/A")`；缺测/未配对/未到货一律留空或 `"N/A"`，**严禁补 `0`**。
- **统一视觉与原生图表**：沿用深海军蓝 `#1E2761` 表头、浅冰蓝 `#D9E2F3` 分区条、红/黄/绿/灰条件着色、冻结首行、AutoFilter、自适应列宽行高；`EDGE` 报告在 `02`（同题 `C0/C1/C2/R0/R1/R2` 对比）、`03`（CPU 线程与模型曲线）、`04`（`R0/R1/R2` 加速对比）与 `06`（共存保持率与 15 分钟曲线）自动生成原生 `openpyxl` 图表，未运行系列不画 `0` 柱。
