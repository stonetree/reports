# 第 6 章　Phase 4｜行业 Benchmark 测试与公开基线对标

> **阶段定位**：将行业权威 Benchmark 作为独立阶段与四条独立排期正式执行，回答“设备在行业公认评价体系中处于什么客观水平”。  
> **双路线分工**：`WS` 路线承担全部四套套件（共 **24 条 `PACKAGE`**，每台工作站 8 条）；`EDGE` 路线按条件承担 `MLPerf Inference Edge v6.1`（共 **6 条条件 `PACKAGE`**：`i7_1260p` 纯 CPU 2 条，详见 [CPU 分册 · C4 节](./CPU_纯CPU推理业务能力与资源边界.md#c4-行业测试条件执行me1-me2)；`rk3588_1820` `R1` 与 `R2` 各自独立单列共 4 条，详见 [RK 分册 · 行业基准节](./RK_嵌入式推理与协处理器对照.md#r-ph4-行业基准条件执行me1-me2)）。排期表 Phase 4 合计 **30 条**。  
> **核心纪律**：行业套件**严格遵守各自冻结发布版本的官方规则、模型、数据集、运行时与评分代码**；内部 20 请求/3 轮/3 分钟预热约定**严禁覆盖**官方套件规则；不把接口可用等同于合规通过。

---

## 6.1 测试目的与待回答的问题

1. **工作站长上下文多轮纯推理水位？（`AA1`）** 通过完整 `AA-AgentPerf-Local` 评价 KVCache 管理、Prefix 复用与 ≥ 65,536 上下文推理效率。
2. **三台工作站在 MLCommons Client 套件上的覆盖交集与成绩？（`MC1` / `MC2`）** 评估官方基础 LLM 与 Data Analyst Agentic 工作流。
3. **两路线在 MLCommons Inference Edge v6.1 上的标准推理水位？（`ME1` / `ME2`）** 按路线与实际合规路径分别执行 SingleStream 与 Offline。
4. **工作站在单机 Agent 推理与双准确率门槛上的真实表现？（`MA1` / `MA2`）** 验证官方指定模型在 BFCL v4 准确率和 1,007 轮录制轨迹下的端到端能力。

---

## 6.2 参与设备、排期优先级及进入条件

| 维度 | 内容 |
| :--- | :--- |
| **`WS` 路线排期（24 包）** | 首批 `spark` 优先 **`AA1`、`MC1`、`ME1`** → 补 **`ME2`、`MC2`、`MA1 → MA2`**；`mac_m4pro`、`amd495` 到货后复用完全相同版本任务 |
| **`EDGE` 路线排期（6 条件包）** | `i7_1260p` 满足 `OFFICIAL_CPU_OK` 时跑纯 CPU `ME1`/`ME2`（2 包）；`rk3588_1820` 的 `R1` 与 `R2` 分别满足 `OFFICIAL_RK_OK` 时独立单列执行 `ME1`/`ME2`（4 包）；工作站 `AA1`、`MC1/MC2`、`MA1/MA2` 不自动下放 `EDGE` |
| **串并行与工期纪律** | 争用同一设备的套件串行，跨设备并行；**正式跑完整轮前必须用本机一次冒烟实测耗时与存储，严禁用未经测量的小时数承诺工期** |
| **排期记录对应** | [EdgeAI_V6_2_Phase_Plan.csv](./EdgeAI_V6_2_Phase_Plan.csv) Phase 4 共 **30 条 `PACKAGE`**（`WS` 24 + `EDGE · 1260P` 2 + `EDGE · RK` 4） |

---

## 6.3 四套行业套件规则与防伪要点（详细版本锁定见附录 C）

| 套件 | 排期工作包 | 路线与前置条件 | 官方模型与负载 | 必须核验的防伪规则 |
| :--- | :---: | :--- | :--- | :--- |
| **AA-AgentPerf-Local** | `AA1-A`, `AA1-B` | `WS` / `AA0` + `AA_FULL_OK` | `L3 (Qwen3-30B-A3B)`；`agentperf-default-v1`（8 任务 **168 轮**） | 必须 `exact` 输出策略、单流、服务实际上下文 **≥ 65,536**、核验 `ignore_eos` 与 `min_tokens` 生效、跳过工具时间；**`L3` 未过长上下文能力验证严禁放行**；`mini`/`reduced`/`recorded`/未知上下文禁入完整表 |
| **MLPerf Client v2.5** | `MC1`, `MC2` | `WS` / `D01` + `OFFICIAL_OK` | `MC1`：`Qwen3-8B` 官方配置（必要时全组改共同 `Phi-4 Mini Instruct`）；`MC2`：`Data Analyst`（按需增 `Data Analyst 2`/`Deep Research`） | 逐机核验 OS/架构/EP 支持，优先三机交集，仅两机支持出两机表；图像生成不入本轮基础负载；严禁以 `MC1` 代 `MC2` 或以单项通过写整套通过 |
| **MLPerf Inference Edge v6.1** | `ME1`, `ME2` | `WS` (`OFFICIAL_OK`)；`EDGE · 1260P` (`OFFICIAL_CPU_OK`)；`EDGE · RK` `R1`/`R2` 单列 (`OFFICIAL_RK_OK`) | 核对冻结 v6.1 规则允许的项目与场景（优先统一视觉分类 **`ResNet50`** + `ImageNet`） | 必须走官方 SUT/QSL/LoadGen/后处理与准确率校验；`ME1` (SingleStream P90) 与 `ME2` (Offline Samples/s) 分开；**严禁用 LoadGen 驱动自选检测模型冒充官方成绩**；`R1`/`R2` 单列不混跑；`MultiStream` 样本数不代表视频路数 |
| **MLPerf Edge Agentic v6.1** | `MA1`, `MA2` | `WS` / `MA1`: `OFFICIAL_OK`；`MA2`: `MA1` + `ACCURACY_PASS` | 官方参考 **`Qwen3.6-27B`**（参考 `Q4_K_M`），单加速器、**32K 上下文**；`MA1` 规定 BFCL v4 单轮集；`MA2` 20 会话 **1,007 轮**录制轨迹 | **`MA1` 须同时满足两项官方门槛**：`Single-turn overall ≥ 83.64%` **且** `non_live-normalized ≥ 85.32%`（按锁定版复核，禁将 83.64% 泛化为其他模型合法率）；`MA2` 必须继承同一合格配置；50–100 轮仅算 `SMOKE`；准确率未过另建诊断 run 不入合格组 |

> 内部 `Q02 (BFCL 子集)` 与 `Q03 (RULER 子集)` 属于 Phase 3 内部质量筛查（`INTERNAL`），**严禁替代 `MA1` 或任何官方项目**。若某套件冻结版本发生变更，同路线整组必须重新冻结。

---

## 6.4 Agent 执行步骤与结果归档

1. **逐包核验冻结清单**：读取 `D01`（或 `C00`）产出的支持矩阵与 [附录 C](./Appendix_C_行业Benchmark版本执行规则与结果样例.md)，核对代码 commit、模型 revision、数据哈希与官方 checker；
2. **先冒烟估时再跑完整轮**：记录耗时与磁盘增量，确认满足要求后执行完整官方流程；
3. **保留全部原生报告与缺口**：将原始 JSON/CSV/MLPerf 日志目录原样归档至 `runs/{route}/{dev}/{protocol}/{run_id}/raw/`，再解析导入 `tables/{route}/benchmark_result.csv`（多指标拆行）；
4. **尊重原生粒度**：套件未输出逐请求 `span` 时，严禁编造 `span.csv`。

---

## 6.5 五级结果等级与公开对标红线

| `result_grade` | 判定条件 | 对标限制 |
| :--- | :--- | :--- |
| `SMOKE` | 仅接口冒烟（如 `AA0`、50–100 轮接入检查） | **严禁**与公开榜单算差距 |
| `INTERNAL` | 自选模型、缩减数据集或仅调 LoadGen 的内部实验 | **严禁**与公开榜单算差距 |
| `NATIVE_PARTIAL` | 原生套件但仅完成部分子项（如仅跑 `MA1`）或未通过全部原生校验 | 标部分完成，不入完全合格组 |
| `NATIVE_VALID` | 冻结项目全部必需场景、准确率与有效性检查通过 | 属**本地可信复现**，保留套件判定，**严禁自行授予官方认证** |
| `PUBLISHED_REFERENCE` | 外部公开来源记录（必填 URL、轮次、提交编号、系统配置、模型、场景、指标及单位） | 任一关键条件与本地不一致时必须标出差异，**不得算倍数** |

---

## 6.6 异常处理和停止条件

- 某套件缺少官方兼容路径或数据授权 → 在 `benchmark_result.csv` 与 `08_缺项与审计` 留存完整报错或官方说明证据，**不阻断其余套件与其他设备**；
- `AA1` 发生上下文截断、滑移或 `ignore_eos` 未生效 → 立即判 `INVALID`，修正后重跑；
- `MA1` 准确率未达标 → 阻断合格组 `MA2`；若需诊断，另建 `INTERNAL`/`NATIVE_PARTIAL` 诊断 run。

---

## 6.7 阶段交付物及验收要求（Exit Gate）

### 退出门禁
1. 已到位设备全部适用工作包均输出带原生报告的正式结果或带证据的缺口说明；
2. 无把 `SMOKE`/`INTERNAL` 升级为完整成绩、无将不同配置公开结果强算倍数等违规项；
3. `WS` 与 `EDGE` 各自 `05_行业基准` 独立生成并校验通过。

### 阶段交付物
- `runs/{route}/{dev}/{protocol}/{run_id}/raw/` 全量套件原生报告与有效性日志；
- `tables/{route}/benchmark_result.csv` 与对应路线 9-Sheet 第四版快照。
