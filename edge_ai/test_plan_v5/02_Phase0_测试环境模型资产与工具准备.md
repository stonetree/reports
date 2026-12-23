# 第 2 章　Phase 0｜测试环境、模型资产与工具准备

> **阶段定位**：解决“测试结果能否跨设备合并、能否严格复现”的基础工程前提。每台设备到位时**独立执行 `D00` 与 `D01`**。  
> **特别提醒**：**行业 Benchmark 的兼容性、授权、容量与数据准备在 Phase 0（`D01`）即同步启动**，避免进入 Phase 4 时因缺依赖或下不动数据造成整队阻塞。

---

## 2.1 测试目的与待回答的问题

1. **设备与系统现状是否清晰可复现？** 确认 CPU 大小核拓扑、实际物理内存与可用余量、OS/Kernel/驱动/供电模式、传感器覆盖范围及可写磁盘空间。
2. **A 组与 B 组软件栈在本机是否真实可用？** 先探测现有环境，再仅安装本阶段（及即将进入的 Phase 1）所需软件；验证后端真实加速而非静默回退 CPU。
3. **统一模型与题库资产是否集中冻结且哈希一致？** 杜绝单机擅自替换模型、改模板或改测试集。
4. **后续 6 套行业/轻量 Benchmark 在本机是否存在阻塞？** 提前识别 OS/架构/内存/数据授权限制，输出带证据的支持矩阵。

---

## 2.2 参与设备及进入条件

| 维度 | 内容 |
| :--- | :--- |
| **参与设备** | 四台设备各独立执行：`spark`、`rk3588`（当前已到位，优先执行）；`mac_m4pro`、`amd495`（到货即执行，当前排期状态 `PENDING`） |
| **进入条件（Entry）** | `D00`：`device_ready`（设备上电联网/可本地传输资产、具备可写工作目录，权限按需探测）；<br>`D01`：本机 `D00` 执行完毕并生成设备指纹 |
| **排期记录对应** | `EdgeAI_V5_Phase_Plan.csv` Phase 0 共 **8 条 `PACKAGE`**：每台设备各 `D00_ENV`（环境与资产盘点）与 `D01_ENV`（Benchmark 兼容性矩阵） |

### 四平台软件栈路径与现场强制核对清单

| 设备 (`device_id`) | A 组共同开源路径 | B 组优先候选（按顺序筛选） | 现场必须实测核对项（**严禁预填 PPT 标称值**） |
| :--- | :--- | :--- | :--- |
| **`spark`**<br>*(DGX Spark GB10)* | `llama.cpp` CUDA | 首选 `vLLM`（参照 NVIDIA Spark 指南）；同任务有匹配构建时可增测 `TensorRT-LLM`；视觉用 `TensorRT` | 20 核分簇编号（10×大核 + 10×小核）、可用统一内存、DGX OS / CUDA / 容器摘要、真实 GPU offload 层数 |
| **`rk3588`**<br>*(RK3588 8 GB)* | `llama.cpp` CPU（识别后优先绑 `4×A76`） | LLM 用 `RKLLM` (NPU)；视觉用 `RKNN`，多路视频再加 `MPP/RGA` | 芯片与板卡型号、`4×A76 + 4×A55` 逻辑核号、开机实际可用内存（8 GB 总量）、BSP 内核、`rknpu` 驱动与转换工具版本、实际 NPU 执行与回退状态 |
| **`mac_m4pro`**<br>*(Mac mini M4 Pro)* | `llama.cpp` Metal | LLM 用 `MLX-LM`；视觉候选 `Core ML` | 实际 CPU/GPU 核数、统一内存容量、macOS 版本、内存压力统计方式、Metal 实际执行单元 |
| **`amd495`**<br>*(AMD 495 待核型号)* | 确认支持后优先 `llama.cpp` HIP；`Vulkan` 作为单列备选（不混入 HIP） | 按实机 OS 与驱动支持表选 `Ryzen AI Software` / `ONNX Runtime GenAI` 或 `vLLM ROCm`；视觉用受支持 AMD EP | 实机核对是否 `Ryzen AI Max+ PRO 495`、OS 版本、GPU PCI/GFX ID、驱动版本、实测总内存/显存池配置与供电功耗模式 |

---

## 2.3 测试模型、数据集和软件版本（集中冻结规则）

所有共享资产由测试负责人**集中冻结一次**并分发只读副本至各台设备，严禁单机局部替换。完整清单维护在 [Appendix_B_模型数据集参数及资产版本清单.md](./Appendix_B_模型数据集参数及资产版本清单.md)。

| 资产标识 | 冻结对象与用途 | 冻结与校验要求 |
| :--- | :--- | :--- |
| **`L1`** | `Qwen2.5-1.5B-Instruct`（四机共同基线） | A 组四机**唯一**同一份 GGUF `Q4_K_M` 文件；B 组从同一原始 HF checkpoint 派生并留存转换命令与校准集 |
| **`L2`** | `Qwen2.5-14B-Instruct`（三台工作站共同基线） | A 组三机唯一同一份 GGUF `Q4_K_M` 文件；B 组同源派生 |
| **`L3`** | `Qwen3-30B-A3B`（容量扩展与 `AA-AgentPerf-Local` 共同候选） | 提前核验模型权重、服务配置与 **65,536** 上下文支持能力，记录长上下文扩展策略（如 YaRN / 原生） |
| **视觉共同资产** | `YOLOv8n` FP32 ONNX + `COCO val2017` 固定 **500 个 `image_id`** + 固定 `H.264 1080p30` 回放视频 | 冻结 ONNX SHA-256、500 图 ID 列表、letterbox/RGB/归一化/NMS 参数与视频文件 SHA-256；MLPerf Edge 图像分类数据集（ImageNet）单独准备 |
| **内部质量题库** | `Q01`（100 道短文本：50 字段抽取 + 50 文档问答）、`Q02`（BFCL v4 ≥100 题子集）、`Q03`（RULER 固定版本/任务/种子，≥50 题/档） | 冻结题目 JSONL 哈希、标准化与精确匹配脚本及集中生成的高精度参考答案版本 |
| **行业套件资产** | `AA-AgentPerf-Local`、`MLPerf Client v2.5`、`MLPerf Inference Edge v6.1`、`MLPerf Edge Agentic v6.1` | 分别锁定官方发布版本、代码 commit、官方指定模型（如 `Qwen3-8B`、`ResNet50`、`Qwen3.6-27B`）、数据清单、配置与原生判题脚本；**严禁继承 L1–L3 冒充官方型号** |

---

## 2.4 测试用例及参数矩阵（Phase 0 工作包）

| 计划 `point_id` | 用例 | 目标设备 | 执行条件 | 关键检查项与展开内容 |
| :--- | :---: | :--- | :---: | :--- |
| `{dev}_D00_ENV` | `D00` | `spark`, `rk3588`（必先）；`mac_m4pro`, `amd495`（到货执行） | **必做** | 硬件拓扑、OS/Kernel/驱动、供电模式、空闲基线、时钟域、传感器范围、目录与权限探测、`llama.cpp` 编译/版本核验、`L1` 资产 SHA-256 核对、单条含模拟故障的采集自检 |
| `{dev}_D01_ENV` | `D01` | 同上四机 | **必做** | 逐项登记 6 套 Benchmark（`AA-AgentPerf-Local`, `MLPerf Client v2.5`, `Edge v6.1`, `Edge Agentic v6.1`, `BFCL v4`, `RULER`）的版本、OS/后端支持、官方模型与预计内存/磁盘需求、数据可得性、最小可行性结论及阻塞证据 |

---

## 2.5 Agent 执行步骤与参考命令

### Step 1：初始化标准目录（严禁小板滥用 `/dev/shm`）
- 在持久数据盘创建 `edge_ai_bench_workspace/{configs,scripts,raw_outputs,profiles,tables,state,reports}`；
- 仅当内存充裕且确需防磁盘抖动时才使用内存盘，**在 RK3588 (8 GB) 等小板上严禁向 `/dev/shm` 写入大文件或占用测试内存预算**。

### Step 2：执行 `D00` 静态指纹与传感器范围探测
- 按 [Appendix_A_四平台软件安装环境配置与命令模板.md](./Appendix_A_四平台软件安装环境配置与命令模板.md) 采集：
  1. 设备硬件与核心分簇（CPU 大小核编号、GPU/NPU 标识、总内存与开机可用内存、Swap 状态）；
  2. OS、内核、驱动、运行时与供电/性能模式；
  3. 空闲状态 60 秒基线（CPU/加速卡利用率、温度、频点、内存）；
  4. 传感器能力清单（逐项记录 `sensor_id`、`scope`、`source`、`unit`，无硬件传感器则明确登记 `missing_reason`）；
  5. 确认当前权限范围（是否具备 `root/sudo`、能否读 `rknpu/load`、`devfreq`、`ncu` 等，**不写死假设**）。

### Step 3：冻结资产 `manifest.json` 校验与 Phase 1 引擎预检
- 校验 `L1` 权重、请求集与 `Q01` 题库的 `SHA-256` 是否与负责人下发的 `manifest.json` 逐位一致；
- 按本机路径部署并锁定同一源码 commit 的 `llama.cpp`，运行 `--help` 与一条最小烟雾请求，**通过日志证实真实执行后端**（Spark 见 CUDA 全层卸载、RK3588 见 `4×A76` 线程绑定、Mac 见 Metal、AMD 见 HIP/Vulkan）；
- **执行一条含模拟故障的采集自检**：人为制造 1 条超时或错误请求，验证 `input.csv`、`outcome.csv`、`span.csv`、`telemetry.csv` 均正确落盘、失败样本未被丢弃、单调时钟递增合法。

### Step 4：执行 `D01` 行业 Benchmark 兼容性与预算预检
- 针对每套 Benchmark 填写 `configs/benchmark_support_matrix_{dev}.csv`：
  - 版本号/commit、本机 OS/架构、候选后端、官方模型与权重/KV 内存预算、磁盘空间需求、数据集授权与获取方式、最小验证结果、已知限制与补测条件；
  - **对 RK3588 (8 GB)**：对 `MLPerf Edge Agentic (Qwen3.6-27B)` 直接完成内存静态预算并记录 `UNSUPPORTED (memory_budget_exceeded: 27B Q4 + 32K KV >> 8GB RAM)`，**绝不强行启动导致死机**；
  - **无兼容路径必须附具体报错日志/官方文档证据**，禁止仅写一句“跳过”。

---

## 2.6 数据采集、指标定义及计算方法

- **核心采集规则**：
  - 全部静态指纹写入 `configs/env_snapshot_{dev}.json`，冻结哈希写入 `configs/manifest.json`；
  - `D00` 与 `D01` 均在 `run.csv` 注册对应 `run_id`，更新 `EdgeAI_V5_Phase_Plan.csv` 状态；
  - **缓存状态管理规则（自本阶段起贯穿全程）**：**禁用主线默认清系统页缓存（`drop_caches`）**，显式区分并记录三种状态：`process_cold`（进程冷启）、`model_resident`（模型驻留）、`prefix_warm`（prefix 热命中）。

---

## 2.7 异常处理和停止条件

| 异常情形 | 必须采取的动作 | 允许继续 / 禁止比较说明 |
| :--- | :--- | :--- |
| `L1` 权重或请求集 SHA-256 与冻结 `manifest` 不一致 | 立即标 `BLOCKED (asset_mismatch)` 并停止进入 Phase 1 | **禁止**使用本地替代模型继续 |
| 某台机器缺少功耗传感器或 `root` 权限 | 在 `telemetry` 与设备清单记录 `null` + `missing_reason` | **允许继续**速度与质量测试；缺功耗不参与能效对比 |
| `D01` 中某行业套件在本机无兼容后端或内存不足 | 记录完整报错/预算证据并标 `UNSUPPORTED` 或 `BLOCKED` | **允许继续** Phase 1–3 及其他兼容套件，仅阻断对应 Phase 4 分支 |
| 探测或烟雾测试中发生 OOM、持续换页或平台热告警 | 立即终止升档并保留完整系统日志与遥测记录 | **禁止**静默降低参数覆盖原记录 |

---

## 2.8 阶段交付物及验收要求（Exit Gate）

### 退出门禁（满足以下全部条件即可进入 Phase 1）
1. 本机 `D00` 执行完毕，`status = PASS`，设备指纹 JSON 完整无占位符；
2. `L1` 统一模型、`L01/L02` 请求集与 `Q01` 题库哈希校验 100% 通过；
3. `llama.cpp` 源码 commit 一致，真实后端日志核验通过；
4. 包含至少 1 条模拟失败请求的采集自检通过第 8 章基础完整性检查脚本；
5. `D01` 行业 Benchmark 支持矩阵已落盘（单项受阻不阻断进入 Phase 1）。

### 本阶段交付物清单
- `configs/env_snapshot_{dev}.json`（设备指纹与传感器范围清单）
- `configs/manifest.json`（只读资产锁定文件）
- `configs/benchmark_support_matrix_{dev}.csv`（六套 Benchmark 覆盖与阻塞证据矩阵）
- `state/phase0_{dev}_preflight_check.json`（含模拟故障的采集自检与自动校验报告）
