# 附录 C　行业 Benchmark 版本、执行规则及结果样例（V6.1 双路线版）

> **合规铁律**：本附录锁定 `WS` 与 `EDGE`（含 `1260P` 纯 CPU 与 `RK` 的 `R1`/`R2` 两个独立 SUT）涉及的行业 Benchmark 官方规则与结果等级。**只有相同冻结版本、相同官方项目（`profile_id`）、相同场景（`scenario`）且原生检查全部通过的结果才可对照；行业套件指标严禁混入内部 `CQ1` 业务评分。**

---

## C.1 双路线行业 Benchmark 分配与冻结规则

| 套件 (`suite`) | `WS` 路线 | `EDGE · 1260P` | `EDGE · RK (R1 & R2)` | 官方入口与核心合规边界 |
| :--- | :---: | :---: | :---: | :--- |
| **AA-AgentPerf-Local** | `AA0` / `AA1` | 不安排 | **不自动下放** | [GitHub](https://github.com/ArtificialAnalysis/aa-agentperf-local/blob/main/README.md) · [方法说明](https://artificialanalysis.ai/articles/aa-agentperf-local/)；`AA1` 须 `exact`、单流、≥65,536 ctx、跳过工具 |
| **MLPerf Client v2.5** | `MC1` / `MC2` | 不安排 | **不自动下放** | [Client 主页](https://mlcommons.org/benchmarks/client/) · [v2.5 发布](https://mlcommons.org/2026/12/mlperf-client-v2-5/)；`Qwen3-8B` / `Data Analyst` |
| **MLPerf Inference Edge v6.1** | `ME1` / `ME2`<br>(`OFFICIAL_OK`) | `ME1` / `ME2`<br>(`OFFICIAL_CPU_OK`) | **`R1` & `R2` 各自独立单列**<br>`ME1` / `ME2` (`OFFICIAL_RK_OK`) | [Edge 主页](https://mlcommons.org/benchmarks/inference-edge/) · [规则](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc) · [LoadGen](https://github.com/mlcommons/inference/blob/master/loadgen/mlperf.conf)；锁定归档规则与官方模型（优先 `ResNet50` + `ImageNet`）；**严禁以自选检测器替代原生项目**；`R1` 与 `R2` 不得混跑 |
| **MLPerf Edge Agentic v6.1** | `MA1` / `MA2` | 不安排 | **不自动下放** | [v6.1 介绍](https://mlcommons.org/2026/07/mlperf-inference-v61-edge-agentic/) · [参考实现](https://github.com/mlcommons/inference/blob/master/language/edge-agentic/README.md)；`Qwen3.6-27B` Q4_K_M、32K、双准确率 `overall ≥ 83.64%` 且 `non_live-normalized ≥ 85.32%`、1,007 轮 |
| **BFCL v4 / RULER（内部）** | `Q02` / `Q03` | 不安排 | 不安排 | [BFCL](https://gorilla.cs.berkeley.edu/leaderboard.html) · [RULER](https://github.com/NVIDIA/RULER)；`INTERNAL`，不替代官方项目 |

---

## C.2 Phase 0 行业套件支持矩阵模板（新增 `lane_id` 与 RK 双 SUT 行）

文件名：`configs/benchmark_support_matrix_{route_id}_{dev}.csv`，固定列：
`route_id, lane_id, device_id, stack_id, target_device, suite, target_release, os_arch, candidate_backend, official_model, est_mem_gb, est_disk_gb, dataset_availability, smoke_status, limitation_or_blocker_evidence, retest_condition`

> `rk3588_1820` 须分别为 **`R1`（片上 RKNN SUT）** 与 **`R2`（RK1820 RKNN3 SUT）** 填写 `ME1`/`ME2` 适配与缺口记录；缺后端或官方数据时保留明确日志/文档证据。

---

## C.3 五级结果等级（`result_grade`）

- `SMOKE`（接入冒烟）、`INTERNAL`（内部/缩减/自选模型实验）→ **严禁与官方榜单算差距或升级为完整成绩**；
- `NATIVE_PARTIAL`（原生套件部分完成）、`NATIVE_VALID`（原生冻结规则全过，属本地复现，**不自行授予官方认证**）；
- `PUBLISHED_REFERENCE`（外部公开来源，必填 URL/轮次/提交编号/配置/差异说明，条件不同不算倍数）。

---

## C.4 `benchmark_result.csv` 虚拟 ID 规范样例（仅演示格式，非实测值）

```csv
run_id,route_id,lane_id,suite,release,commit,profile_id,scenario,model_revision,dataset_hash,backend,quality_metric,quality_value,validity,result_grade,metric,value,unit,artifact_path,reference_url
SAMPLE_WS_AA1_A_r1,WS,WS,aa-agentperf-local,v1.0,LOCKED_SHA,agentperf-default-v1,full_8tasks_168turns_exact_65536,Qwen3-30B-A3B@rev,sha256:sample,llama.cpp_cuda,,,VALID,NATIVE_VALID,total_time_s,TBD,s,runs/WS/spark/proto/SAMPLE_WS_AA1_A_r1/raw/,https://github.com/ArtificialAnalysis/aa-agentperf-local
SAMPLE_WS_MA1_r1,WS,WS,mlperf-edge-agentic,v6.1,LOCKED_SHA,edge_agentic_ref,BFCL_v4_single_turn,Qwen3.6-27B-Q4_K_M@rev,sha256:sample,vllm_cuda,bfcl_overall,TBD,VALID,NATIVE_PARTIAL,bfcl_overall_pct,TBD,%,runs/WS/spark/proto/SAMPLE_WS_MA1_r1/raw/,https://github.com/mlcommons/inference/tree/master/language/edge-agentic
SAMPLE_EDGE_CPU_ME1_r1,EDGE,CPU_ONLY,mlperf-inference-edge,v6.1,LOCKED_SHA,resnet50_official,SingleStream,ResNet50@rev,sha256:sample,openvino_cpu,top1_acc,TBD,VALID,NATIVE_VALID,latency_p90_ms,TBD,ms,runs/EDGE/i7_1260p/proto/SAMPLE_EDGE_CPU_ME1_r1/raw/,https://mlcommons.org/benchmarks/inference-edge/
SAMPLE_EDGE_RK_R1_ME1_r1,EDGE,RK_ACCEL,mlperf-inference-edge,v6.1,LOCKED_SHA,resnet50_official,SingleStream,ResNet50@rev,sha256:sample,rknn_npu,top1_acc,TBD,VALID,NATIVE_VALID,latency_p90_ms,TBD,ms,runs/EDGE/rk3588_1820/proto/SAMPLE_EDGE_RK_R1_ME1_r1/raw/,https://mlcommons.org/benchmarks/inference-edge/
SAMPLE_EDGE_RK_R2_ME2_r1,EDGE,RK_ACCEL,mlperf-inference-edge,v6.1,LOCKED_SHA,resnet50_official,Offline,ResNet50@rev,sha256:sample,rknn3_rk1820,top1_acc,TBD,VALID,NATIVE_VALID,samples_per_sec,TBD,samples/s,runs/EDGE/rk3588_1820/proto/SAMPLE_EDGE_RK_R2_ME2_r1/raw/,https://mlcommons.org/benchmarks/inference-edge/
SAMPLE_PUB_REF_EDGE_ME1,EDGE,WS,mlperf-inference-edge,v6.1,pub,resnet50_official,SingleStream,ResNet50@ref,pub,published_sut,top1_acc,TBD,PUBLISHED,PUBLISHED_REFERENCE,latency_p90_ms,TBD,ms,,https://mlcommons.org/benchmarks/inference-edge/
```
