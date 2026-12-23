# 附录 C　行业 Benchmark 版本、执行规则及结果样例

> **合规铁律**：本附录锁定 Phase 3（冒烟/轻量筛查）与 Phase 4（完整行业对标）涉及的 6 套权威 Benchmark 的官方口径与防伪边界。当本方案内部常规约定（如 3 分钟预热、20 请求、3 轮）与标准套件官方规则冲突时，**一律以锁定发布版的官方规则与评分代码为准**。本测试项目不含对外官方提交或认证。

---

## C.1 六套 Benchmark 官方版本与冻结规则总表

| 套件 (`suite`) | 排期编号 | 官方权威入口（用于冻结版本核验） | 官方模型与核心负载 | 关键合规边界与防错条款 |
| :--- | :---: | :--- | :--- | :--- |
| **AA-AgentPerf-Local** | `AA0` (Phase 3)<br>`AA1` (Phase 4) | [GitHub README](https://github.com/ArtificialAnalysis/aa-agentperf-local/blob/main/README.md) · [方法说明](https://artificialanalysis.ai/articles/aa-agentperf-local/) | `AA0`: `aa-mini-v1`（6 轮，8,192 ctx）；<br>`AA1`: `agentperf-default-v1`（8 任务 **168 轮**，**≥ 65,536 ctx**），模型锁定 `L3 (Qwen3-30B-A3B)` | 必须启用 `exact` 输出策略、单流、跳过外部工具时间；核验 `ignore_eos` 与 `min_tokens` 生效；禁截断/滑移；`mini/reduced/recorded/未知 ctx` 禁入完整表 |
| **MLPerf Client v2.5** | `MC1`, `MC2` (Phase 4) | [MLPerf Client v2.5 发布说明](https://mlcommons.org/2026/12/mlperf-client-v2-5/) · [Client 主页](https://mlcommons.org/benchmarks/client/) | `MC1`: 基础 LLM（优先 `Qwen3-8B` 官方配置，必要时全组改 `Phi-4 Mini Instruct`）；<br>`MC2`: `Data Analyst`（按需增 `Data Analyst 2` / `Deep Research`） | v2.5 已增 Linux ARM64 CUDA 与 MLX/Metal 覆盖，但须逐子项实测验证；基础 LLM/Agentic/生图分开（生图不入本轮）；严禁把单项通过写成整套通过 |
| **MLPerf Inference Edge v6.1** | `ME1`, `ME2` (Phase 4) | [Inference Edge 主页](https://mlcommons.org/benchmarks/inference-edge/) · [规则](https://github.com/mlcommons/inference_policies/blob/master/inference_rules.adoc) · [LoadGen](https://github.com/mlcommons/inference/blob/master/loadgen/mlperf.conf) | 锁定 v6.1 规则允许的统一视觉分类：**`ResNet50`** + `ImageNet` 验证集；`ME1` SingleStream (P90)、`ME2` Offline (Samples/s) | 必须用归档冻结版本而非动态主分支；核验 SUT/QSL/LoadGen/后处理与准确率；**严禁把 LoadGen + YOLOv8 当作 MLPerf 官方成绩**；MultiStream ≠ 视频路数 |
| **MLPerf Inference Edge Agentic v6.1** | `MA1`, `MA2` (Phase 4) | [v6.1 Edge Agentic 介绍](https://mlcommons.org/2026/07/mlperf-inference-v61-edge-agentic/) · [参考实现](https://github.com/mlcommons/inference/blob/master/language/edge-agentic/README.md) | 官方参考 **`Qwen3.6-27B`**（参考 `Q4_K_M`），单加速器、**32K ctx**；`MA1` 规定 BFCL v4 单轮集；`MA2` 20 会话 **1,007 轮**录制轨迹 | **双准确率门槛须同时满足**：`Single-turn overall ≥ 83.64%` **且** `non_live-normalized ≥ 85.32%`（按锁定版复核）；禁将 83.64% 泛化为其他模型合法率；50–100 轮仅算 `SMOKE`；RK 8 GB 静态预算评估标 `UNSUPPORTED` |
| **BFCL v4（内部子集）** | `Q02` (Phase 3) | [BFCL Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html) | 内部冻结 ≥ 100 题（含应调用与应拒调），用于 `L2` 工作站内部筛查 | 使用官方判题器逐类统计；**与 `MA1` 严格隔离**，标 `result_grade = INTERNAL` |
| **RULER（内部子集）** | `Q03` (Phase 3) | [NVIDIA RULER](https://github.com/NVIDIA/RULER) | 固定代码版本、任务集与种子，`16K` / `32K` 每档 ≥ 50 题 | 按长度与任务分项报告；标 `result_grade = INTERNAL` |

---

## C.2 Phase 0 `D01` 行业套件兼容性矩阵模板（`configs/benchmark_support_matrix_{dev}.csv`）

每台设备在 `D01` 必须为上述 6 套基准各填一行：
`device_id, suite, target_release, os_arch, candidate_backend, official_model, est_mem_gb, est_disk_gb, dataset_availability, smoke_status, limitation_or_blocker_evidence, retest_condition`

> **填写要求**：任何 `UNSUPPORTED` 或 `BLOCKED` 条目，必须在 `limitation_or_blocker_evidence` 列附实测报错日志路径或官方文档章节链接，**禁止仅写“跳过”或“暂不支持”**。

---

## C.3 五级结果等级（`result_grade`）与公开对标规则

1. **`SMOKE`**：如 `AA0 (aa-mini-v1)`、Edge Agentic 50–100 轮接入校验 → 仅用于证明接口通断，**严禁与公开榜单计算差距**。
2. **`INTERNAL`**：如 `Q02`、`Q03` 或任何自选模型/缩减数据集/仅调用 LoadGen 的内部实验 → 仅限团队内部对比。
3. **`NATIVE_PARTIAL`**：使用原生套件与官方模型，但仅跑通部分子项（如只完成 `MA1` 未完成 `MA2`）或未满足全部有效性检查 → 明确标记部分完成。
4. **`NATIVE_VALID`**：锁定冻结版本所需全部场景、准确率、有效性日志均通过 → 属**可信内部复现**，保留套件原生判定与原始报告，**严禁对外宣称官方认证**。
5. **`PUBLISHED_REFERENCE`**：外部公开来源基线条目，必填 `reference_url`、公开轮次、提交编号、系统配置、模型、场景、指标及单位；只要与本地任一关键条件不一致，必须在报告中明示差异且**不得计算加速倍数**。

---

## C.4 `benchmark_result.csv` 规范样例（多指标拆行，仅示意格式非实测值）

```csv
run_id,suite,release,commit,profile_id,scenario,model_revision,dataset_hash,backend,quality_metric,quality_value,validity,result_grade,metric,value,unit,artifact_path,reference_url
spark_AA0_A_r1,aa-agentperf-local,v1.0,TBD_SHA,aa-mini-v1,mini_6turns_8192,Qwen3-30B-A3B@TBD,sha256:TBD,llama.cpp_cuda,,,PASS,SMOKE,total_time_s,TBD,s,raw_outputs/benchmarks/aa/spark_AA0_A_r1/,https://github.com/ArtificialAnalysis/aa-agentperf-local
spark_AA1_A_r1,aa-agentperf-local,v1.0,TBD_SHA,agentperf-default-v1,full_8tasks_168turns_exact_65536,Qwen3-30B-A3B@TBD,sha256:TBD,llama.cpp_cuda,,,VALID,NATIVE_VALID,total_time_s,TBD,s,raw_outputs/benchmarks/aa/spark_AA1_A_r1/,https://github.com/ArtificialAnalysis/aa-agentperf-local
spark_AA1_A_r1,aa-agentperf-local,v1.0,TBD_SHA,agentperf-default-v1,full_8tasks_168turns_exact_65536,Qwen3-30B-A3B@TBD,sha256:TBD,llama.cpp_cuda,,,VALID,NATIVE_VALID,median_ttft_ms,TBD,ms,raw_outputs/benchmarks/aa/spark_AA1_A_r1/,https://github.com/ArtificialAnalysis/aa-agentperf-local
spark_MA1_SUITE_r1,mlperf-edge-agentic,v6.1,TBD_SHA,edge_agentic_ref,BFCL_v4_single_turn,Qwen3.6-27B-Q4_K_M@TBD,sha256:TBD,vllm_cuda,bfcl_overall,TBD,VALID,NATIVE_PARTIAL,bfcl_overall_pct,TBD,%,raw_outputs/benchmarks/ma/spark_MA1/,https://github.com/mlcommons/inference/tree/master/language/edge-agentic
spark_MA1_SUITE_r1,mlperf-edge-agentic,v6.1,TBD_SHA,edge_agentic_ref,BFCL_v4_single_turn,Qwen3.6-27B-Q4_K_M@TBD,sha256:TBD,vllm_cuda,bfcl_non_live_norm,TBD,VALID,NATIVE_PARTIAL,bfcl_non_live_norm_pct,TBD,%,raw_outputs/benchmarks/ma/spark_MA1/,https://github.com/mlcommons/inference/tree/master/language/edge-agentic
rk3588_ME1_SUITE_r1,mlperf-inference-edge,v6.1,TBD_SHA,resnet50_official,SingleStream,ResNet50@TBD,sha256:TBD,rknn_npu,top1_acc,TBD,VALID,NATIVE_VALID,latency_p90_ms,TBD,ms,raw_outputs/benchmarks/me/rk3588_ME1/,https://mlcommons.org/benchmarks/inference-edge/
pub_ref_spark_aa1,aa-agentperf-local,v1.0,pub,agentperf-default-v1,full_8tasks_168turns_exact_65536,PublishedModel@ref,pub,published_stack,,,PUBLISHED,PUBLISHED_REFERENCE,total_time_s,TBD,s,,https://artificialanalysis.ai/articles/aa-agentperf-local/
```
