# 附录 B　模型、数据集、测试参数及资产版本清单

> **冻结纪律**：本附录记录全方案所有共享模型、题库、视觉数据与公共参数。测试负责人须在第一批启动前生成唯一只读 **`configs/manifest.json`** 分发至各台设备；任何单机执行 Agent **严禁擅自“同量级替换”模型、改提示模板或换题库**。

---

## B.1 统一模型资产清单（非行业套件官方模型）

| 资产 ID | 标准模型名称（原始源） | 适用阶段与设备 | A 组冻结格式 | B 组派生规则 | 冻结校验项（待第一批实机填入） |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **`L1`** | `Qwen2.5-1.5B-Instruct` | Phase 1–3（四机共同） | 四机**唯一同一份** GGUF `Q4_K_M` | 必须由同一原始 HF checkpoint 转换（`vLLM` / `RKLLM` / `MLX` / AMD） | `hf_commit`, `gguf_sha256`, `tokenizer_sha256`, `template_sha256` |
| **`L2`** | `Qwen2.5-14B-Instruct` | Phase 3（Spark / Mac / AMD） | 三工作站**唯一同一份** GGUF `Q4_K_M` | 同源 HF checkpoint 派生 | 同上 |
| **`L3`** | `Qwen3-30B-A3B` | Phase 3 (`L07`/`AA0`)、Phase 4 (`AA1`) | 冻结 GGUF（核验 65,536 上下文配置） | 同源权重（核验 65,536 上下文与长文扩展策略如 YaRN） | 同上 + `ctx_extension_policy` |
| **`L1-3B`** | `Qwen2.5-3B-Instruct` | Phase 3 (`L07` RK3588 仅在内存余量满足时) | 冻结 GGUF `Q4_K_M` | 视需要同源转 `RKLLM` | 同上 + `rk3588_8g_mem_budget_mb` |
| **`V-DET`** | `YOLOv8n` | Phase 3 (`V01` 四机、`V02` RK/Spark) | 唯一冻结 FP32 ONNX（`640×640, batch=1`） | 由同一 ONNX 转换为 `TensorRT` / `RKNN` / `Core ML` / AMD EP | `onnx_sha256`, `opset`, `calibration_set_id` |

> **严格区分**：行业 Benchmark 套件（`MLPerf Client v2.5`、`Edge v6.1`、`Edge Agentic v6.1`）均使用**各自官方指定模型**（如 `Qwen3-8B` / `Phi-4 Mini`、`ResNet50`、`Qwen3.6-27B`），单列在附录 C，**严禁拿 `L1–L3` 或 `YOLOv8n` 替代官方模型**。

---

## B.2 冻结数据集、题库与参数基线

### 1. 内部性能请求集（`L02` / `L03` / `L04` / `L05` / `H01`）
- **输入长度档位（含特殊 token）**：`512`、`2048`、`8192`、`16384`、`32768`；
- **固定输出长度档**：`128 token`（验证实际生成 128 token；若引擎无法抑制 EOS，另列自然长度组，严禁补齐）；
- **样本规模**：每档冻结 **20 条不同请求**（共 3 轮 = 60 条；若需测 P95 则集中扩编至每轮 40 条 = 120 条）；
- **解码与服务公共参数**：
  - `L01` 起始统一：`batch=512`, `ubatch=128`, `KV=F16`, `repeat=5`（独立启动 3 轮），独立跑 `PP(512,2048)` 与深度 `TG(d=0,512,2048)`；
  - `L02–L04` 在线统一：`temperature=0`（greedy）、固定随机种子、默认关闭跨请求 prefix 复用与投机解码、预热 **3 分钟**、单请求超时 **180 秒**；`C=4` 为 4 客户端无思考时间闭环（每客户端 5 条/轮）。

### 2. 内部质量题库（`Q01` / `Q02` / `Q03`）
- **`Q01`（短文本客观判分集 · 100 题）**：
  - 构成：**50 道结构化字段抽取 + 50 道文档事实问答**，各按短/长输入分层；
  - 规则：开放自然 EOS、`temperature=0`，采用集中冻结的文本规范化与精确匹配评分器；
  - 参考答案：在可运行高精度原版模型的一台机器上集中生成并留档（记录 `q01_ref_model` 与 `q01_ref_sha256`）；
  - 内部筛查参考值：较参考下降 ≤ 2 个百分点（仅作内部筛选，非业务验收门槛；临界点须扩样并复核配对错题）。
- **`Q02`（工具调用内部筛查 · BFCL v4 子集）**：
  - 冻结 ≥ **100 题**，同时包含“应正确调用”与“应拒绝调用”两类样本，使用 BFCL 原判题器逐类统计；**与 Phase 4 `MA1` 严格隔离**。
- **`Q03`（长上下文内部筛查 · RULER 子集）**：
  - 冻结 RULER 代码版本、任务类型列表与随机种子，**`16K` 与 `32K` 每档 ≥ 50 题**，按长度和任务分项出分。

### 3. 共同视觉与视频资产（`V01` / `V02`）
- **`V01` 图像集**：从 `COCO val2017` 固定抽取 **500 个 `image_id`**（冻结清单 `coco500_ids.txt` 及 SHA-256）；固定预处理（letterbox 640×640, RGB, `/255.0` 归一化）与后处理（固定 `conf_thres`、`iou_thres` 与 NMS 实现），统计 500 图子集 `mAP50:95`。
- **`V02` 视频流**：同一份冻结 `H.264 1080p30` 测试视频文件（时长 ≥ 60 秒，固定 SHA-256），按原始 30 fps 节拍回放 `1 → 2 → 4 → 8` 路，冻结每路队列上限与丢帧策略。

---

## B.3 冻结 `manifest.json` 标准模板（第一批启动前由负责人填实）

```json
{
  "protocol_id": "EdgeAI_V5_2026Q4_R1",
  "frozen_at_utc": "TBD_BEFORE_BATCH1",
  "llama_cpp_commit": "TBD_LOCKED_COMMIT_SHA",
  "seed": 42,
  "warmup_sec": 180,
  "request_timeout_sec": 180,
  "repeats": 3,
  "requests_per_repeat": 20,
  "models": {
    "L1": {
      "name": "Qwen2.5-1.5B-Instruct",
      "hf_revision": "TBD",
      "a_gguf_file": "TBD.gguf",
      "a_gguf_sha256": "TBD",
      "tokenizer_sha256": "TBD",
      "chat_template_sha256": "TBD"
    },
    "L2": { "name": "Qwen2.5-14B-Instruct", "hf_revision": "TBD", "a_gguf_sha256": "TBD" },
    "L3": { "name": "Qwen3-30B-A3B", "hf_revision": "TBD", "ctx_max": 65536, "ctx_policy": "TBD" },
    "V_DET": { "name": "YOLOv8n", "onnx_sha256": "TBD", "input_shape": [1, 3, 640, 640] }
  },
  "datasets": {
    "L02_512_sha256": "TBD",
    "L02_2048_sha256": "TBD",
    "Q01_100_sha256": "TBD",
    "Q01_ref_version": "TBD",
    "COCO_500_ids_sha256": "TBD",
    "V02_h264_1080p30_sha256": "TBD"
  },
  "slo_version": "NO_SLO_DEFINED_YET"
}
```

---

## B.4 B 组模型转换与校准留痕模板（`configs/conversion_log_{dev}.json`）

每完成一个 B 组模型转换，必须写入一条包含以下字段的留痕记录：
- `device_id`, `model_id`, `source_hf_revision`, `converter_tool`, `converter_version`, `convert_cmd`, `weight_precision`, `kv_precision`, `calibration_dataset`, `calibration_samples`, `output_artifact_sha256`, `known_fallback_layers`, `q01_pass_status`。

---

## B.5 业务 SLO 门槛占位表（未确认前一律填 `NO_SLO`）

| 场景类别 | 关键 SLO 指标 | 当前状态（未获业务确认前严禁填死验收值） |
| :--- | :--- | :--- |
| 单流交互（`L02`/`L03`） | TTFT P90 上限、TPOT 上限、质量下限 | `NO_SLO`（当前输出性能曲线） |
| 并发服务（`L04`/`L06`） | 每用户 TTFT/TPOT 上限、失败率上限 | `NO_SLO`（当前输出并发拐点曲线） |
| 视觉与多路视频（`V01`/`V02`） | 单图时延上限、`mAP50:95` 下限、帧龄上限与零丢帧 | `NO_SLO`（当前输出路数与帧龄曲线） |
