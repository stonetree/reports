# 第 6 章　Phase 4｜行业 Benchmark 测试与公开基线对标

> **阶段定位**：将行业权威 Benchmark 作为**独立阶段与四条独立排期**正式执行，回答“各设备在行业公认评价体系中处于什么客观水平”。  
> **核心纪律**：行业套件**严格遵守各自冻结发布版本的官方规则、模型、数据集、运行时和评分代码**，不强行套用内部 A/B 参数；内部 3 分钟预热、20 请求、3 轮和分位数要求**绝对不得覆盖**标准套件的官方时长、样本、质量与审计规则。

---

## 6.1 测试目的与待回答的问题

1. **工作站在长上下文多轮纯推理上的行业水位？** 通过完整 `AA-AgentPerf-Local (AA1)` 评价 KVCache 管理、Prefix 复用与长上下文推理。
2. **三台工作站在 MLCommons 端侧官方套件上的真实能力与覆盖交集？** 通过 `MLPerf Client v2.5 (MC1/MC2)` 评估基础 LLM 与 Agentic 工作流。
3. **四台设备在 MLCommons 边端推理官方套件上的标准成绩？** 通过 `MLPerf Inference Edge v6.1 (ME1/ME2)` 统一视觉分类负载建立跨平台标准坐标。
4. **三台工作站在单机 Agent 推理（含官方双准确率门槛）上的真实水平？** 通过 `MLPerf Inference Edge Agentic v6.1 (MA1/MA2)` 验证工具调用准确率与 1,007 轮录制轨迹性能。

---

## 6.2 参与设备、排期优先级及进入条件

| 维度 | 内容 |
| :--- | :--- |
| **四条独立排期顺序** | 首批：**Spark 优先 `AA1` & `MC1`，RK3588 优先 `ME1`** → 随后 **Spark 补 `ME1` 与 RK 配对**，两机分别补 `ME2` → 工作站按 **`MC1 → MC2`**、**`MA1 → MA2`** 推进 → Mac/AMD 到货后复用完全相同版本任务 |
| **串并行纪律** | 不同套件争用同一设备时必须**串行执行**；跨设备可并行。**正式排期前须先用本机一次冒烟实测耗时与存储占用，禁止用未经测量的小时数承诺工期** |
| **进入条件（Entry）** | Phase 0 `D01` 已完成支持核查与资产准备；具体子项依排期表 `entry` 门禁（如 `AA1` 须先过 `AA0`；`MA2` 须先过 `MA1` 且保持同配置） |
| **排期记录对应** | `EdgeAI_V5_Phase_Plan.csv` Phase 4 共 **26 条 `PACKAGE`**（Spark 8、Mac 8、AMD 8、RK3588 2；RK 对 `AA1`/`MC1`/`MC2`/`MA1`/`MA2` 在 `D01` 留存静态不适用证据） |

---

## 6.3 测试模型、数据集和软件版本（严禁替代官方型号）

> 详细版本号、commit、配置文件与原生报告样例统一登记在 [Appendix_C_行业Benchmark版本执行规则与结果样例.md](./Appendix_C_行业Benchmark版本执行规则与结果样例.md)。

| 套件 | 排期工作包 | 目标设备 | 官方指定模型与数据 | 关键合规约束 |
| :--- | :---: | :--- | :--- | :--- |
| **AA-AgentPerf-Local** | `AA1` | 三工作站（A 优先，B 同口径补测） | `L3 (Qwen3-30B-A3B)`；`agentperf-default-v1`（8 任务 168 轮） | `exact` 输出策略、单流、服务报告上下文 **≥ 65,536**、默认跳过工具时间 |
| **MLPerf Client v2.5** | `MC1`, `MC2` | 三工作站（核查官方支持路径） | `MC1`：`Qwen3-8B` 官方配置（必要时全组改共同 `Phi-4 Mini Instruct`）；`MC2`：`Data Analyst`（按需增 `Data Analyst 2` / `Deep Research`） | 保留官方 `profile_id` 与原生报告；**图像生成不纳入本轮基础负载** |
| **MLPerf Inference Edge v6.1** | `ME1`, `ME2` | 四机共同（首批 Spark & RK） | 冻结 v6.1 规则允许的统一视觉分类：**`ResNet50`** + `ImageNet` 验证集 | 必须通过官方 SUT、QSL、LoadGen 日志与准确率校验；**严禁用 LoadGen + 自选 YOLOv8 冒充官方成绩** |
| **MLPerf Edge Agentic v6.1** | `MA1`, `MA2` | 三工作站（RK 8 GB 不强行加载） | 官方参考 **`Qwen3.6-27B`**（参考 `Q4_K_M`），单加速器、**32K 上下文**；BFCL v4 单轮集 + 20 会话 **1,007 轮** 录制轨迹 | `MA1` 须同时满足双准确率门槛：**`Single-turn overall ≥ 83.64%`** 且 **`non_live-normalized ≥ 85.32%`**（按锁定版本复核） |

---

## 6.4 测试用例及执行防伪规则（26 个工作包）

### 6.4.1 `AA1`（AA-AgentPerf-Local）：如何杜绝伪对比
1. 严格固定工具版本、`agentperf-default-v1`（8 任务 168 轮）、`exact` 输出长度策略、单流、服务端实际报告上下文 **≥ 65,536 token**；
2. 实机验证 `ignore_eos` 与 `min_tokens` 真实生效，**严禁发生静默截断、配置回退或中途上下文滑移（context shift）**；
3. 默认跳过工具执行时间；固定延时或真实工具执行不进入本轮；
4. 记录完整原生输出、整套与逐任务耗时、每轮输入/输出 token、TTFT、最慢轮次及缓存命中状态；先完整跑通 1 遍，对需要参与排序的候选配置再独立复跑并保留全部结果；
5. **入表隔离**：`reduced`、`recorded`、未知上下文及 `aa-mini-v1 (AA0)` 严禁进入完整行业对照表，仅归入诊断/冒烟区；公开案例若使用不同模型或策略，只列参考条件，**禁止计算倍数**。

### 6.4.2 `MC1` / `MC2`（MLPerf Client v2.5）：如何覆盖三台工作站
1. 虽 v2.5 已新增 Linux ARM64 CUDA 路径并扩展 Apple MLX/Metal 覆盖，**但不可据此预设每个子项在所有设备均可用**——须按冻结版本逐一核查 OS、架构、Execution Provider、模型与场景；
2. 优先寻找三机共同支持的官方子项（先验 `Qwen3-8B` 基础 LLM，必要时全组改选共同 `Phi-4 Mini Instruct`）；只有两机支持时出两机对照表，单机独有项单列展示；
3. `MC2 (Data Analyst)` 独立给出工作流总成绩与失败阶段，**不能用 `MC1` 代替 `MC2`，也不能把单项通过写成整套 Client v2.5 通过**。

### 6.4.3 `ME1` / `ME2`（MLPerf Inference Edge v6.1）：视觉标准接入
1. 核对所冻结 v6.1 规则允许的模型、数据集、预处理、精度门槛与场景组合，统一准备 ImageNet 验证集与参考实现；若某项不在该轮官方范围，全组统一改用同一合规项目并重新登记版本，**禁止仅把 RK3588 替换为 YOLOv8**；
2. 确认 SUT 适配器、QSL 样本管理、LoadGen 日志、官方后处理与准确率校验完全一致；
3. `ME1`（SingleStream → `P90` 时延）与 `ME2`（Offline → `Samples/s`）分开记录；若需完整合规复现，按该轮规则补齐必需场景与检查；**`MultiStream` 样本数不代表监控视频路数**。

### 6.4.4 `MA1` / `MA2`（MLPerf Inference Edge Agentic v6.1）：双准确率与完整轨迹
1. 三台工作站逐机核验单加速器路径与 32K 上下文容量；RK3588 8 GB 保留静态内存预算不足的证据，不强行加载 27B 权重；
2. **`MA1` 先行**：使用冻结版规定的 BFCL v4 单轮集合与官方评分器，按锁定版本复核并同时校验两项门槛（参考实现要求 `Single-turn overall ≥ 83.64%` 且 `Single-turn non_live-normalized ≥ 85.32%`），**严禁把 83.64% 泛化为其他模型的格式合法率**；
3. **`MA2` 同配置执行**：在 `MA1` 通过的完全相同模型与推理配置下，跑完整录制性能轨迹（v6.1 公告为 20 会话、1,007 轮，以冻结版本清单为准），保存逐轮 TTFT、TPOT、E2E 与内联检查；**50–100 轮仅算 `SMOKE` 接入验证，不算完成 `MA2`**；
4. 若 `MA1` 准确率未过但仍需诊断性能，必须另建诊断 `run_id`（`result_grade = NATIVE_PARTIAL` 或 `INTERNAL`），**严禁进入合格组**。

---

## 6.5 Agent 执行步骤与参考命令

1. **逐项复核冻结版本与原生配置**：核对 `D01` 输出的 `benchmark_support_matrix_{dev}.csv`，拉取与附录 C 完全一致的代码 commit、官方配置文件与数据哈希；
2. **先冒烟估时长与盘空间**：在正式启动完整 `AA1` / `MC1` / `ME1` / `MA2` 前，先运行最小官方 smoke 模式实测单轮耗时与日志体积，确认磁盘余量充足；
3. **无侵入原样运行**：直接调用套件官方入口执行，同步挂接轻量 1 Hz 外部 `telemetry_collector.py`（若影响 LoadGen 延迟可仅在非审计诊断 run 开启，遵守官方规则）；
4. **原样归档 + 导入标准表**：完整保存套件生成的原始 JSON/CSV/MLPerf 日志目录至 `raw_outputs/benchmarks/{suite}/{run_id}/`，再通过解析器将标准化结果写入 `tables/benchmark_result.csv`（详见第 8 章与附录 C）。

---

## 6.6 数据采集、指标定义及五级结果等级

- **专用结果表 `benchmark_result.csv`**（多指标拆行，字段规范见第 8 章与附录 D）：完整记录 `run_id`, `suite`, `release`, `commit`, `profile_id`, `scenario`, `model_revision`, `dataset_hash`, `backend`, `quality_metric`, `quality_value`, `validity`, `result_grade`, `metric`, `value`, `unit`, `artifact_path`, `reference_url`。
- **原生粒度尊重原则**：若标准套件不提供逐请求 `span` 数据，只保存可观察粒度，**严禁编造 `span.csv` 记录**。
- **五级结果等级严格判定**：
  - `SMOKE`：仅接入冒烟（如 `AA0`、50–100 轮）→ **禁止与官方榜单算差距**；
  - `INTERNAL`：自选模型/缩减数据/仅 LoadGen 实验 → **禁止与官方榜单算差距**；
  - `NATIVE_PARTIAL`：原生套件但仅跑部分子项（如只跑 `MA1` 未跑 `MA2`）或未过全部校验 → 明确标部分完成；
  - `NATIVE_VALID`：冻结项目全部必需检查与准确性校验均通过 → 属**内部复现**，保留原生判定报告，**严禁自行授予官方认证或对外提交**；
  - `PUBLISHED_REFERENCE`：外部公开基线条目，必附 URL、轮次、提交编号、系统配置、模型、场景、指标及单位，与本机任一关键条件不一致时必须明示差异。

---

## 6.7 异常处理和停止条件

| 异常情形 | 处理规范 | 允许继续 / 禁止比较说明 |
| :--- | :--- | :--- |
| 某套件在本机无官方兼容路径或数据授权受阻 | 记 `UNSUPPORTED` / `BLOCKED` + 完整日志与官方链接证据 | **允许**推进其他套件与其他设备 |
| `AA1` 中发生静默上下文截断或 `ignore_eos` 失效 | 立即判该次 run 为 `INVALID`，修正服务配置后重跑 | **禁止**归入完整对照表 |
| `MA1` 双准确率任一项未达标 | 记 `quality_status = FAIL`，阻断合格组 `MA2` | 仅可另立诊断 run 分析，不入合格结果 |
| 官方规则与本方案内部常规参数（3m 预热/20 请求）冲突 | **一律以锁定发布版官方规则与评分代码为准** | 严禁用内部规则覆盖标准套件审计要求 |

---

## 6.8 阶段交付物及验收要求（Exit Gate）

### 退出门禁
1. 排期表中所有适用于已到位设备的 26 项（首批 Spark 8 项 + RK 2 项）工作包均产出明确结果（`NATIVE_VALID` / `NATIVE_PARTIAL`）或带完整证据的 `UNSUPPORTED/BLOCKED` 记录；
2. 全部原生报告目录完整归档且 `benchmark_result.csv` 校验通过，无越级定标（如将 `SMOKE`/`INTERNAL` 标为 `NATIVE_VALID`）；
3. 公开参考对照条目（`PUBLISHED_REFERENCE`）全部附可核查出处与条件差异标注。

### 本阶段交付物
- `raw_outputs/benchmarks/` 全量原生套件报告与有效性日志包；
- `tables/benchmark_result.csv` 与更新后的 `run.csv` / `summary.csv`；
- 第四版阶段性 9-Sheet XLSX 快照（重点填充 `05_行业基准` 与 `00_结论与覆盖`、`08_缺项与审计`）。
