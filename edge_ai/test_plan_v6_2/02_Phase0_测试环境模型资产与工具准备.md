# 第 2 章　Phase 0｜工作站路线环境、模型资产与工具准备

> **路线导航**：本章面向 **`WS`（高性能边端 AI 工作站）路线**（`D00`、`D01`）。  
> 若执行 **`EDGE`（资源受限边端）路线**的准备阶段，请分别前往：[CPU 分册 · C0 节](./CPU_纯CPU推理业务能力与资源边界.md#c0-纯-cpu-准入与执行路径硬核验)（`C00`）与 [RK 分册 · R00/R01 节](./RK_嵌入式推理与协处理器对照.md#r-ph0-板级环境与协处理器核验r00-r01)（`R00`、`R01`）。

---

## 2.1 测试目的与待回答的问题

1. **每台异构 AI 计算平台是否具备可复现条件？** 实测核验 CPU 核簇、统一内存/显存可用容量、OS/驱动/运行时版本、实际计算后端（GPU/NPU/CPU 分工）、供电模式与传感器测量范围。
2. **`WS` 路线冻结资产是否完整一致？** 集中校验 `manifests/ws_manifest.json` 中的 `L2 (14B)` 权重、请求包与 `Q01` 题库哈希，保证各工作站只读复用。
3. **Phase 4 行业 Benchmark 在本机是否存在环境或数据阻塞？** 提前通过 `D01` 盘点四套行业套件的兼容性、内存/磁盘预算与数据授权，避免执行到 Phase 4 才临时停工。

---

## 2.2 参与设备及进入条件

| 维度 | 内容 |
| :--- | :--- |
| **参与设备（`WS` 路线）** | 首批已到位：`spark` (DGX Spark)；到货后独立补跑：`mac_m4pro` (Mac mini M4 Pro)、`amd495` (AMD 495) |
| **单机独立验收原则** | **仅到货一台设备（如 `spark`）即可独立完成 Phase 0 验收并直接进入 Phase 1**，无需等待其余工作站；行业数据缺失仅阻塞对应 Phase 4 工作包 |
| **排期记录对应** | [EdgeAI_V6_2_Phase_Plan.csv](./EdgeAI_V6_2_Phase_Plan.csv) `WS` 路线 Phase 0 共 **6 条 `PACKAGE`**（每台工作站 `D00` 与 `D01` 各 1 条） |

### 工作站三平台计算路径与现场必核清单

| 设备 (`device_id`) | `A0` 统一开源基线 | `B0` 平台首选及后续候选 | 现场必须实测核对项（严禁预填标称值） |
| :--- | :--- | :--- | :--- |
| **`spark`**<br>*(DGX Spark)* | `llama.cpp` CUDA | 首选 `vLLM`；有匹配构建时可增测 `TensorRT-LLM` | 20 核分簇编号、统一内存可用余量、DGX OS / CUDA / 容器摘要、实际 GPU offload 层数 |
| **`mac_m4pro`**<br>*(Mac mini M4 Pro)* | `llama.cpp` Metal | `MLX-LM` | CPU/GPU 核数、统一内存容量、macOS 版本、内存压力统计、Metal 实际执行单元 |
| **`amd495`**<br>*(AMD 495 待实机核型)* | 确认支持后优先 `llama.cpp` HIP；`Vulkan` 另列独立后端 | 按实机 OS 与驱动支持表选 `Ryzen AI Software` / `ONNX Runtime GenAI` 或 `vLLM ROCm` | 核实确切型号、OS 版本、GPU ID、驱动版本、实测内存/显存配置、供电功耗模式及实际 GPU/NPU/CPU 分工 |

> 报告统一称三机为 **“异构 AI 计算平台”**，并显式标注实际执行的 GPU/NPU/CPU 后端路径，严禁把不同硬件后端统称为“NPU”。

---

## 2.3 测试模型、数据集和软件版本（`WS` 独立冻结）

完整清单见 [附录 B](./Appendix_B_模型数据集参数及资产版本清单.md) 与 [附录 C](./Appendix_C_行业Benchmark版本执行规则与结果样例.md)：
- **`L2`（WS 统一基础模型）**：`Qwen2.5-14B-Instruct`，`A0` 三机严格共用同一份冻结 GGUF `Q4_K_M` 文件；
- **`L3`（WS 进阶与 AA 候选）**：`Qwen3-30B-A3B`，提前核验模型文件、服务端配置与 **65,536** 上下文支持策略；
- **内部请求集与质量集**：`2048` / `8192` 输入请求包、`Q01` 100 题（可核验标准标签，模型生成参考须人工复核）、`Q02 (BFCL v4 子集)`、`Q03 (RULER 子集)`；
- **行业套件资产（`OFFICIAL` 族）**：`AA-AgentPerf-Local`、`MLPerf Client v2.5`、`MLPerf Inference Edge v6.1`、`MLPerf Edge Agentic v6.1`，各自锁定官方模型与规则，严禁拿 `L2/L3` 替代官方指定型号。

---

## 2.4 测试用例及参数矩阵（`WS` Phase 0 共 6 条工作包）

| 排期 `point_id` | 用例 | 进入条件 (`depends_on` / `condition`) | 核心检查动作 |
| :--- | :---: | :--- | :--- |
| `WS_{dev}_D00_ENV_NA_inventory` | `D00` | 无前置 / `CORE` | 硬件拓扑、OS/驱动/运行时、供电模式、60 秒空闲基线、传感器范围、`llama.cpp` 锁定 commit 构建核验、`L2` SHA-256 核对、**1 条含模拟故障的采集自检** |
| `WS_{dev}_D01_ENV_NA_suite_preflight` | `D01` | `D00` / `CORE` | 填写本机行业基准支持矩阵（含 `route_id=WS`）：版本、OS/架构、候选后端、官方模型、内存/磁盘估算、数据授权可得性、最小验证结论与阻塞证据 |

---

## 2.5 Agent 执行步骤与参考命令

1. **建目录与探查权限**：按 [第 8 章 §8.1](./08_全程共用_测试数据规范与报告生成要求.md#81-推荐软件工程目录与数据隔离结构) 建立 `WS` 路线工作目录；按需探测权限与可用存储，**禁用主线默认清系统页缓存（`drop_caches`）**，明确区分 `process_cold`、`model_resident`、`prefix_warm`。
2. **执行 `D00` 环境与后端核验**：参照 [附录 A](./Appendix_A_工作站与边端平台环境及命令模板.md) 采集硬件指纹、供电模式、时钟域与传感器范围，保存 `configs/env_snapshot_WS_{dev}.json`；构建锁定 commit 的 `llama.cpp`，先跑 `--help` 确认参数，再以 `L2` 跑 1 条烟雾请求，**保存证明实际执行后端与全层 GPU offload 的日志至 `backend_evidence_path`**。
3. **执行模拟故障自检**：人为注入 1 条超时/报错请求，验证 `input.csv`、`outcome.csv`、`span.csv`、`telemetry.csv` 落盘完整、失败样本未丢失、单调时钟合法。
4. **执行 `D01` 行业基准预检**：为 `AA-AgentPerf-Local`、`MLPerf Client v2.5`、`MLPerf Inference Edge v6.1`、`MLPerf Edge Agentic v6.1` 逐一填写支持矩阵；无兼容路径须附报错日志或官方链接证据，禁止仅写“跳过”。

---

## 2.6 数据采集、指标定义及计算方法

- `D00` 与 `D01` 真实执行完毕后，在 `tables/WS/run.csv` 登记真实执行记录（`route_id=WS`, `stack_id=ENV`, `variant_id=V0`, `backend_evidence_path` 非空），并由调度器更新排期快照状态；未执行任务留在计划表，不伪造 `run.csv` 行。

---

## 2.7 异常处理和停止条件

- `L2` 或请求集 SHA-256 与 `ws_manifest.json` 不一致 → 标 `BLOCKED`，**禁止本地换模型继续**；
- 缺少外置功率计或部分传感器 → 在 `telemetry` 记录 `null` + `missing_reason`，**允许继续速度与质量测试**；
- `D01` 中某行业基准缺数据或暂不兼容 → 留证标阻塞/不支持，**仅阻塞对应 Phase 4 工作包，不影响 Phase 1–3**；
- 探测或烟雾测试遇 OOM、持续换页或平台热告警 → 立即停止并保留完整日志。

---

## 2.8 阶段交付物及验收要求（Exit Gate）

### 退出门禁
1. 本机 `D00` 状态 `PASS` 且 `L2` 资产与 `ws_manifest.json` 校验一致即可放行 Phase 1；
2. 后端实测证据日志齐全，含模拟故障的采集自检通过基础完整性校验；
3. `D01` 支持矩阵已落盘（单项受阻不阻塞 Phase 1）。

### 阶段交付物
- `configs/env_snapshot_WS_{dev}.json`
- `manifests/ws_manifest.json`（只读核验副本）
- `configs/benchmark_support_matrix_WS_{dev}.csv`
- `state/phase0_WS_{dev}_preflight.json`
