# 附录 B　模型、数据集、测试参数及资产版本清单（V6.1 双路线版）

> **冻结纪律**：`WS` 路线使用独立 `manifests/ws_manifest.json`；`EDGE` 路线采用 **“共同任务与标签总清单（`manifests/edge_manifest.json`）+ 设备子清单（`edge_sub_i7_1260p.json` / `edge_sub_rk3588_1820.json`）”** 两级结构——确保 `1260P` 与 `RK` 共享同一原始模型 revision、输入请求集、`CQ1` 100 题标签与判题器，同时允许各设备独立登记权重转换格式、运行时版本与执行路径。

---

## B.1 路线一 `WS`（工作站）模型与资产清单（维持 V6 不变）

| 资产 ID | 标准模型名称 | 适用阶段与设备 | `A0` 冻结格式 | `B0/B1…Bn` 派生要求 |
| :---: | :--- | :--- | :--- | :--- |
| **`L2`** | `Qwen2.5-14B-Instruct` | Phase 1–3（`spark`, `mac_m4pro`, `amd495`） | 三机唯一同份 GGUF `Q4_K_M` | 同源 HF checkpoint 派生并留转换日志 |
| **`L3`** | `Qwen3-30B-A3B` | Phase 3 (`L07`/`AA0`)、Phase 4 (`AA1`) | 冻结 GGUF（核验 65,536 ctx 策略） | 同源权重（核验 65,536 ctx） |
| **`OFFICIAL`** | 行业官方模型（`Qwen3-8B`/`ResNet50`/`Qwen3.6-27B`） | Phase 4 | 见 [附录 C](./Appendix_C_行业Benchmark版本执行规则与结果样例.md) | 见附录 C |

- **WS 请求与质量集**：`2048`/`8192`（每槽分别 ≥ `2176` / `8320`）、`16K`/`32K`（严禁静默截断）；`Q01` 100 题（可核验标签，模型辅助生成须人工复核）、`Q02`（BFCL v4 子集 ≥ 100 题）、`Q03`（RULER 16K/32K 各 ≥ 50 题）。

---

## B.2 路线二 `EDGE`（通用 CPU + 嵌入式 RK）共同任务清单与设备子清单

### 1. 共同任务与模型原始源（写入 `manifests/edge_manifest.json`）

| 资产 ID | 共同原始模型 (`hf_revision` 唯一锁定) | 共同测试负载 | 跨设备格式规则 |
| :---: | :--- | :--- | :--- |
| **`L1`** | `Qwen2.5-1.5B-Instruct` | `C02` (`128/512/2048 → 128`)、`CQ1` (100 题定时业务回放)、`CH1` (15m `512→128`)、`C06` (后台共存) | **`C0` 与 `R0` 必须共用完全相同的 GGUF `Q4_K_M` 文件（同 SHA-256）**；`C2` (`OpenVINO`)、`R1` (`RKLLM`)、`R2` (`RKNN3`) 须由同一原始 HF checkpoint 转换并记录精度变化 |
| **`SMALL` 族** | `Qwen2.5-0.5B-Instruct` (`L0`)<br>`Qwen2.5-3B-Instruct` (`L1-3B`) | `C05` 模型与上下文边界（各独立执行 `CQ1`） | 官方示例覆盖模型家族不保证目标板此版本精确变体可用；缺支持记 `UNSUPPORTED`，**严禁偷偷换模型** |
| **`CV` 族（按需）** | `YOLOv8n` FP32 ONNX (`640×640, batch=1`) | `CV1`（`VISION_REQUIRED` 时启用，COCO 500 图子集）及 RK 专属 `RV2`（`VIDEO_REQUIRED`） | 1260P 用 `ONNX Runtime CPUExecutionProvider`；`R1` 用 `RKNN`；`R2` 用 `RKNN3`；同图集与后处理参数 |

### 2. `EDGE` 共同业务数据集与跨平台后台任务
- **`C02` 请求包**：冻结 `128`、`512`、`2048` token 输入（含模板与特殊 token，定长输出 `128`，2048 档每槽至少留 ≥ `2176`），每档 20 条 × 3 轮（60 条报 `P50/P90/Max`，不宣称 `P99`）；
- **`CQ1` 业务题库与定时回放规范**：冻结 100 道客观可判分题（50 字段抽取 + 50 文档事实问答，固定题序、可核验标准标签、自然 EOS），同时记录每题正确性、首个非空内容时间、完成时间、输出长度与超时；
- **`C06` 跨平台共同后台任务（`COMMON_BACKGROUND`）**：必须选用 **`i7-1260P` 与 `RK3588` 均可重复运行的同一任务**（首选固定开源文本集的本地全文检索/索引，锁定代码版本、输入数据哈希与结果正确性校验），两边严格使用相同到达序列与窗口；
- **RK 专属视频流（`RV2` / `M01` 按需）**：仅在 `VIDEO_REQUIRED` / `MIXED_REQUIRED` 启用时于 `edge_sub_rk3588_1820.json` 登记固定测试码流哈希，**不强加给 `1260P`，也不与 `1260P` 后台任务直比**。

---

## B.3 冻结清单结构与历史数据映射规则

### `manifests/edge_manifest.json`（共同任务总清单模板）
```json
{
  "route_id": "EDGE",
  "protocol_id": "EdgeAI_V6_1_EDGE_2026Q4_R1",
  "frozen_at_utc": "TBD_BEFORE_EDGE_BATCH1",
  "llama_cpp_commit": "TBD_LOCKED_COMMIT_SHA",
  "seed": 42,
  "warmup_sec": 180,
  "request_timeout_sec": 180,
  "repeats": 3,
  "requests_per_repeat": 20,
  "common_models": {
    "L1": { "name": "Qwen2.5-1.5B-Instruct", "hf_revision": "TBD", "cpu_gguf_sha256": "TBD", "tokenizer_sha256": "TBD", "template_sha256": "TBD" },
    "L0": { "name": "Qwen2.5-0.5B-Instruct", "hf_revision": "TBD" },
    "L1_3B": { "name": "Qwen2.5-3B-Instruct", "hf_revision": "TBD" }
  },
  "common_datasets": {
    "C02_128_sha256": "TBD",
    "C02_512_sha256": "TBD",
    "C02_2048_sha256": "TBD",
    "CQ1_100_sha256": "TBD",
    "CQ1_label_audit_signoff": "TBD",
    "C06_common_bg_id": "TBD",
    "C06_common_bg_data_sha256": "TBD"
  },
  "slo_version": "NO_SLO_DEFINED_YET"
}
```

### 设备子清单必填字段（`edge_sub_i7_1260p.json` / `edge_sub_rk3588_1820.json`）
每条设备侧模型变体登记：`device_id`, `stack_id` (`C0/C1/C2/R0/R1/R2`), `lane_id`, `model_id`, `source_hf_revision`, `weight_format`, `weight_precision`, `kv_precision`, `converter_tool_version`, `convert_cmd`, `calibration_set`, `artifact_sha256`, `execution_path`, `host_and_device_mem_budget`。

### 历史 V6 `CPU` 实测数据兼容映射规则
- 若在 V6 期间已对 `i7_1260p` 采集过数据，**原始文件原样保留不覆写**；导入 V6.1 汇总库时应用只读映射：`route_id: "CPU" -> "EDGE"`、`lane_id: "CPU_ONLY"`、补充对应 `comparison_group`；只有当 `edge_manifest.json` 变更了比较键（模型/题库/计时边界）时才需要复测。

---

## B.4 分路线业务 SLO 占位表（未确认前一律填 `NO_SLO`）

| 路线 | 场景 | 核心 SLO 维度 | 当前状态 |
| :---: | :--- | :--- | :--- |
| **`WS`** | 工作站单流/长文/并发 | TTFT P90、TPOT、正确率、并发失败率 | `NO_SLO`（交付曲线） |
| **`EDGE`** | 小模型交互、定时业务回放与共存 | `CQ1` 正确率、按期完成时限（用于业务有效吞吐）、后台绝对吞吐与保持率、`CPU 核秒/任务` | `NO_SLO`（输出正确率、正确完成数/秒与延迟分布，**不出采购结论**） |
