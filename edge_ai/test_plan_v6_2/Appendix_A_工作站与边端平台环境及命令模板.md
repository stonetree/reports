# 附录 A　工作站与边端平台环境配置及命令模板（V6.1）

> **重要声明**：本附录所有命令在目标设备实机核验**软件版本、`--help` 输出、真实执行后端与退出码**前，**仅作参考示例**。每节均明确标注 **OS、目标版本、输入、预期证据（`backend_evidence_path`）与失败处理**。文中提及的 `scripts/*.py` 为待实现接口规范（详见 [总览第三节](./00_总览与目录导航_V6.2.md#三推荐软件测试框架目录树供执行-agent-参考)），尚未随文档包提供。

---

## A.1 `WS` 路线 · NVIDIA DGX Spark (GB10 · DGX OS / Ubuntu ARM64)

- **适用 OS / 架构**：Linux ARM64（DGX OS / Ubuntu）；
- **目标软件版本**：`A0` 为冻结 commit 的 `llama.cpp` (CUDA)；`B0` 为适配 ARM64 的 `vLLM`（参照 NVIDIA Spark 指南；同任务有匹配构建时增测 `TensorRT-LLM`）；
- **目标基础模型与上下文**：`L2 (Qwen2.5-14B-Instruct Q4_K_M)`；`2048→128` 每槽 ≥ `2176`，**`8192→128` 每槽上下文至少配置 `8320`**（严禁使用 `4096`）。

### 1. Phase 0 环境与后端探测（`D00`）
```bash
# OS/内核、20 核分簇与内存拓扑（写入 env_snapshot_WS_spark.json）
uname -a && cat /etc/os-release
lscpu -e=CPU,CORE,SOCKET,NODE,MODELNAME,MAXMHZ
free -h && swapon --show && head -n 25 /proc/meminfo
nvidia-smi -q > configs/spark_nvidia_smi_q.txt
nvcc --version && (nsys --version || true) && (ncu --version || true)
```
- **预期证据**：`spark_nvidia_smi_q.txt`、20 核拓扑表、驱动/CUDA 版本与传感器范围；
- **失败处理**：若 `nvcc`/`nvidia-smi` 不可用，标 `BLOCKED (driver_missing)` 并停止 Phase 1。

### 2. Phase 1 `A0` (`llama.cpp` CUDA) 构建与 `L01`/`L03` 命令模板
```bash
# 构建并核验帮助（锁定 ws_manifest.json 中的 llama_cpp_commit）
git checkout "$LOCKED_LLAMA_CPP_COMMIT"
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/bin/llama-bench --help > "runs/WS/spark/${PROTO}/${RUN_ID}/raw/bench_help.txt"

# L01-A (L2 14B): 严格分测 PP(2048,8192) 与显式深度 TG(d=0,2048,8192)
./build/bin/llama-bench -m "$L2_GGUF" -p 2048,8192 -n 0 -b 512 -ub 128 -ngl 999 -r 5 -o json \
  > "runs/WS/spark/${PROTO}/${RUN_ID}/raw/l01_pp.json" \
  2> "runs/WS/spark/${PROTO}/${RUN_ID}/raw/l01_pp.stderr.log"

./build/bin/llama-bench -m "$L2_GGUF" -p 0 -n 128 -d 0,2048,8192 -b 512 -ub 128 -ngl 999 -r 5 -o json \
  > "runs/WS/spark/${PROTO}/${RUN_ID}/raw/l01_tg.json" \
  2> "runs/WS/spark/${PROTO}/${RUN_ID}/raw/l01_tg.stderr.log"

# L03-A (L2 14B 单流 2048/8192 → 128): 每槽上下文必须 >= 8320（示例设为 8448，C=4 时 4×2176 >= 8704）
./build/bin/llama-server -m "$L2_GGUF" -ngl 999 -c 8448 -np 1 --host 127.0.0.1 --port 8080 \
  > "runs/WS/spark/${PROTO}/${RUN_ID}/raw/server_backend.log" 2>&1
```
- **预期证据 (`backend_evidence_path`)**：`l01_*.stderr.log` 与 `server_backend.log` 明确显示 CUDA 设备初始化及 100% 层卸载至 GPU；
- **失败处理**：若 `8192` 档发生截断或显存溢出，记 `RESOURCE_LIMIT`/`UNSUPPORTED` 并保留 `2048` 档有效结果，严禁调小上下文覆盖。

### 3. Phase 5 诊断 Profiler（仅 `X01` 独立 `run_id`）
```bash
nsys profile -o "runs/WS/spark/${PROTO}/${RUN_ID}/raw/nsys_trace" \
  --trace=cuda,nvtx,osrt,cublas --cuda-memory-usage=true --sample=cpu --duration=30 <target_cmd>
ncu --set roofline --launch-skip 50 --launch-count 30 --csv \
  --log-file "runs/WS/spark/${PROTO}/${RUN_ID}/raw/ncu_roofline.csv" <single_step_cmd>
```

---

## A.2 `EDGE` CPU 分支 · Intel Core i7-1260P (纯 CPU 推理 · Windows / Linux 双版)

- **适用 OS / 架构**：x86_64（Windows 11 或 Linux 实机，**必须先按实机 OS 执行对应探测，严禁按逻辑核编号猜测 P/E 核**）；
- **核心红线**：全程强制 **纯 CPU 运算路径**（允许 CPU SIMD/AVX2/VNNI/CPU BLAS/多线程，**绝对禁止集显、独显、NPU 或媒体硬件参与推理**；正常桌面显示活动不违规）；
- **目标基础模型与上下文**：`L1 (Qwen2.5-1.5B-Instruct Q4_K_M)`，常规每槽 ≥ `2176`（`C05` 扩 `4096` 时 ≥ `4224`）。

### 1. `C00` 环境、供电、P/E 核拓扑与指令集探测

#### Linux 实机探测命令
```bash
# OS、内存通道/频率（需 root 读 dmidecode）、电源接入与调控器
uname -a && cat /etc/os-release && free -h
cat /sys/class/power_supply/*/online 2>/dev/null || true
cat /sys/devices/system/cpu/cpufreq/policy*/scaling_governor 2>/dev/null || true
sudo dmidecode -t memory 2>/dev/null | grep -E "Size:|Speed:|Type:|Configured" || true

# 真实 P/E 核与 SMT 拓扑识别（优先用 sysfs cpu_core / cpu_atom 与 max_freq，禁止猜核号）
cat /sys/devices/cpu_core/cpus 2>/dev/null || true
cat /sys/devices/cpu_atom/cpus 2>/dev/null || true
lscpu -e=CPU,CORE,SOCKET,MAXMHZ,MINMHZ
grep -m1 "flags" /proc/cpuinfo   # 核验 avx2 / avx_vnni / fma
```

#### Windows 实机探测命令（PowerShell）
```powershell
# OS、电源计划、AC/电池状态、内存速度与通道
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
powercfg /getactivescheme
Get-CimInstance Win32_Battery | Select-Object BatteryStatus, EstimatedChargeRemaining
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, ConfiguredClockSpeed, MemoryType, DeviceLocator

# 真实 P/E 核效率类识别（通过 Coreinfo 或 Win32/GetLogicalProcessorInformationEx EfficiencyClass，绝不凭编号盲猜）
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
# 推荐用 Sysinternals coreinfo -c / Python psutil+ctypes 调用 GetLogicalProcessorInformationEx 输出每逻辑核 EfficiencyClass
```
- **预期证据**：保存 `env_snapshot_CPU_i7_1260p.json`，含明确 P 核集合、E 核集合、SMT 映射、供电模式（接电与方案）及指令集；
- **失败处理**：若无法获取核组效率类或亲和性权限受限，记录证据范围，`C03` 仅执行默认调度线程扫描并显式标注限制。

### 2. `C0` (`llama.cpp` 纯 CPU 构建) 与 `C01`/`C02` 命令模板
```bash
# 首选仅编译纯 CPU 后端，显式关闭全部 GPU/加速后端
git checkout "$LOCKED_LLAMA_CPP_COMMIT"
cmake -B build_cpu \
  -DGGML_CUDA=OFF -DGGML_VULKAN=OFF -DGGML_SYCL=OFF -DGGML_OPENCL=OFF -DGGML_METAL=OFF \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build_cpu --config Release -j

# 留存构建配置与帮助证据（仅有一个命令行开关不算纯 CPU 证据）
cp build_cpu/CMakeCache.txt "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/cmake_cache.txt"
./build_cpu/bin/llama-bench --help > "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/bench_help.txt"

# C01 (L1 1.5B, C0 默认 4 线程, -ngl 0 显式禁卸载): PP(128,512,2048) + 深度 TG(d=0,128,512,2048)
./build_cpu/bin/llama-bench -m "$L1_GGUF" -p 128,512,2048 -n 0 -b 512 -ub 128 -ngl 0 -t 4 -r 5 -o json \
  > "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/c01_pp.json" \
  2> "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/c01_pp.stderr.log"

./build_cpu/bin/llama-bench -m "$L1_GGUF" -p 0 -n 128 -d 0,128,512,2048 -b 512 -ub 128 -ngl 0 -t 4 -r 5 -o json \
  > "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/c01_tg.json" \
  2> "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/c01_tg.stderr.log"

# C02 (L1 1.5B 在线流式 128/512/2048 → 128): 每槽 >= 2176，显式锁定 decode 与 batch 线程
./build_cpu/bin/llama-server -m "$L1_GGUF" -ngl 0 -t 4 -tb 4 -b 512 -ub 128 -c 2560 -np 1 --host 127.0.0.1 --port 8081 \
  > "runs/EDGE/i7_1260p/${PROTO}/${RUN_ID}/raw/server_cpu_evidence.log" 2>&1
```
- **预期证据 (`backend_evidence_path`)**：**必须同时归档五项**——① `cmake_cache.txt` 构建配置、② 后端枚举日志、③ 权重与 KV 放置日志（100% CPU）、④ 运行时输出日志、⑤ 推理进程设备活动核查（Linux 核查进程未打开 `/dev/dri/render*` 计算句柄或零 GPU compute 占用；Windows 核查推理进程 GPU Engine 计数器为 0）；
- **失败处理**：任一证据缺失 → 暂停入组；检测到推理使用集显/独显/NPU → 立即标 `INVALID`。

### 3. `C03` 亲和性绑定与 `C04` (`OpenVINO CPU`) / `CV1` (`ONNX Runtime CPU`) 约束
- **亲和性工具**：Linux 使用 `taskset -c "$CORE_LIST"`；Windows 使用 `Start-Process` / Python `psutil.Process().cpu_affinity([...])`（均按 `C00` 实测 P/E 核列表配置）；
- **`OpenVINO CPU (C04)`**：显式指定 `device="CPU"`，**严禁 `AUTO`/`HETERO`/`GPU`**，并打印并落盘 `compiled_model.get_property("EXECUTION_DEVICES")` 证实仅含 `CPU`；
- **`ONNX Runtime (CV1 按需)`**：显式指定 `providers=["CPUExecutionProvider"]`，打印 `session.get_providers()` 与节点放置日志证实 100% 在 CPU 执行。

---

## A.3 `WS` 路线 · Apple Mac mini M4 Pro (macOS ARM64 · 到货核验模板)

- **适用 OS / 架构**：macOS ARM64；基础模型 **`L2 (14B)`**；`8192→128` 每槽上下文 **≥ `8320`**；
- **探测 (`D00`)**：`sw_vers`、`sysctl -n machdep.cpu.brand_string hw.ncpu hw.perflevel0.logicalcpu hw.perflevel1.logicalcpu hw.memsize`、`system_profiler SPDisplaysDataType SPHardwareDataType`、`memory_pressure -Q`；
- **`A0` (`llama.cpp` Metal)**：同一冻结 commit 启用 `-DGGML_METAL=ON`，`-c 8448`（或更大）跑 `L01` (`2048/8192`) 与 `L03` (`2048/8192 → 128`)，留存 Metal 缓冲区与全层 offload 日志作为 `backend_evidence_path`；
- **`B0` (`MLX-LM`)**：由同源 `L2` HF checkpoint 转换，启动 `mlx_lm.server` 接入同一 loopback 客户端；
- **Phase 5 诊断**：Apple `Instruments`（Metal System Trace / Allocations）、`powermetrics`（按权限核验）；失败处理同 `A.1`。

---

## A.4 `WS` 路线 · AMD 495 (Linux / Windows · 到货核验模板)

- **适用 OS / 架构**：到货后实机核验型号、OS 版本、GPU ID、驱动版本、实际内存/显存池与供电模式（**严禁预填标称容量**）；基础模型 **`L2 (14B)`**，每槽上下文 **≥ `8320`**；
- **`A0` (`llama.cpp`)**：确认支持后优先启用 **HIP** 后端；若使用 **Vulkan**，必须作为独立后端单列，严禁与 HIP 混入同一结果行；
- **`B0`**：按到货 OS 与厂商支持表在 `Ryzen AI Software` / `ONNX Runtime GenAI` / `vLLM ROCm` 中择一；**必须留存实际 GPU / NPU / CPU 分工与算子回退日志**；仅更换后端时标注“后端对照”；
- **Phase 5 诊断**：Linux 下使用 `rocprofv3` / RGP、`perf` 及 `amdgpu` 内存与 PSI 指标；失败处理同 `A.1`。

---

## A.5 `EDGE` RK 分支 · RK3588 + RK1820（`R0` CPU / `R1` 片上 NPU / `R2` RK1820）

- **适用 OS / 架构**：Rockchip BSP Linux ARM64（8 GB 主存）；
- **核心核验原则**：通过**真实后端、运行日志、模型放置与回退证据**验收；**严禁将主控 CPU 正常的分词（tokenize）与采样（sampling）误判为 NPU 失效**；`R0` 属 `CPU_ONLY`（须遵守与 `1260P` 相同的纯 CPU 零卸载判定），`R1`/`R2` 属 `RK_ACCEL`（若发生混合回退 CPU 必须显式标出，严禁静默降级）。

### 1. `R00`（板级基础环境）与 `R01`（RK1820 协处理器模块）探测
```bash
# R00: 主板、8 GB 主存余量、核心拓扑、片上 NPU 驱动与供电/温度传感器
cat /proc/device-tree/model; echo ""
uname -a && free -h && swapon --show
lscpu -e=CPU,CORE,MAXMHZ
cat /sys/kernel/debug/rknpu/version 2>/dev/null || echo "NO_RKNPU_DEBUGFS"
cat /sys/kernel/debug/rknpu/load 2>/dev/null || echo "NO_RKNPU_LOAD"
ls -la /sys/class/devfreq/
paste <(cat /sys/class/thermal/thermal_zone*/type) <(cat /sys/class/thermal/thermal_zone*/temp)

# R01: 单独核验 RK1820 模块在位、数量、连接方式（PCIe/USB）、固件、RKNN3 运行时与设备内存
lspci -nn 2>/dev/null | grep -iE "rockchip|1d87|1820" || true
lsusb 2>/dev/null | grep -iE "2207|rockchip" || true
# 按现场 RKNN3 SDK 实际工具命令核验协处理器 ID、固件版本、设备侧可用内存与工作模式（以现场 --help 为准）
```
- **预期证据**：`env_snapshot_EDGE_rk3588_1820.json`（`R00`）与 `coproc_snapshot_rk1820.json`（`R01`，含模块型号/数量/链路/固件/设备内存）；
- **失败处理**：`R01` 无模块或驱动受阻时仅阻塞 `R2`、`M01` 与 `RX1` 协处理器诊断，**绝不阻塞 `R0` 与 `R1`**。

### 2. `R0`（RK3588 CPU · `llama.cpp` 纯 CPU，与 `C0` 同 GGUF）
```bash
# 仅编译纯 CPU 后端，显式 -ngl 0，绑定大核集合（由 R00 lscpu -e 实测确认，禁止盲猜）
git checkout "$LOCKED_LLAMA_CPP_COMMIT"
cmake -B build_cpu -DGGML_CUDA=OFF -DGGML_VULKAN=OFF -DGGML_OPENCL=OFF -DCMAKE_BUILD_TYPE=Release
cmake --build build_cpu -j
cp build_cpu/CMakeCache.txt "runs/EDGE/rk3588_1820/${PROTO}/${RUN_ID}/raw/cmake_cache.txt"

taskset -c "$RK_BIG_CORES" ./build_cpu/bin/llama-server -m "$L1_GGUF" -ngl 0 -t 4 -c 2560 -np 1 \
  --host 127.0.0.1 --port 8082 > "runs/EDGE/rk3588_1820/${PROTO}/${RUN_ID}/raw/r0_cpu_evidence.log" 2>&1
```
- **预期证据**：同 `A.2` 五项纯 CPU 证明，且 `rknpu/load` 与协处理器计算占用均为 0；
- **失败处理**：检测到任何加速器调用 → 判 `INVALID`。

### 3. `R1`（RK3588 片上 NPU · `RKLLM` 文本 / `RKNN` 视觉）与 `R2`（RK1820 · `RKNN3`）
- **`R1`（文本 `RKLLM` / 视觉 `RKNN`）**：按冻结版 `rkllm-toolkit` / `rknn-toolkit2` 由同一原始 HF checkpoint / ONNX 转换并写入 `edge_sub_rk3588_1820.json`；优先通过薄 HTTP 适配服务对接同一本地 loopback 流式客户端（保证 `timing_boundary = loopback_http_stream`）；若仅支持原生 SDK 计时，须明确标 `sdk_internal` 并在 `1260P` 补同边界对照组；
- **`R2`（RK1820 `RKNN3`）**：参照官方 `RKNN3 SDK` 与 `rknn3-model-zoo` 核验当前板卡与固件对目标模型的精确支持；**官方示例覆盖模型家族不代表此板此版本精确变体可用，缺支持记 `UNSUPPORTED`，严禁偷换模型**；
- **预期证据 (`backend_evidence_path`)**：
  - `R1`：`librkllmrt` / `librknnrt` 启动与权重放置日志 + 运行期间 `/sys/kernel/debug/rknpu/load` 非零负载快照 + 算子回退列表；
  - `R2`：协处理器设备 ID、固件版本、`RKNN3` 运行与模型加载日志 + 协处理器占用日志。

---

## A.6 公共工具接口规范（待实现脚本清单 · 非已就绪文件）

| 脚本名称（待实现） | 核心输入与输出契约 |
| :--- | :--- |
| `scripts/unified_stream_client.py` | 仅向 `127.0.0.1` loopback 端点发流式请求；单调时钟 `ns` 打点；单请求超时 180 秒；校验实际输入/输出 token 数与 `is_merged_chunk`；直接写 `input.csv`/`span.csv`/`outcome.csv` |
| `scripts/telemetry_collector.py` | 1 Hz 写 `telemetry.csv`；同时采集推理服务进程树 `user + system` CPU 秒（供 `CPU` 路线算 `CPU 核秒/请求`）、内存高水位、温度、频点与热节流标志；无传感器填 `null + missing_reason` |
| `scripts/q01_scorer.py` | 读取冻结 `Q01` 或 `CQ1` 100 题标准标签与模型自由输出，执行冻结规范化与精确匹配评分，输出分项正确率与配对错题 |

---

## A.7 按路线接入新设备的扩展规范

- **新增 `WS` 工作站设备**：在本附录新增工作站分节 → 在 [EdgeAI_V6_2_Phase_Plan.csv](./EdgeAI_V6_2_Phase_Plan.csv) 复制 `WS` 路线 34 条模板行并赋予新 `device_id`（`lane_id = WS`, 状态 `PENDING`）→ 复用 `ws_manifest.json`；
- **新增 `EDGE` 边端设备（纯 CPU 或嵌入式加速平台）**：在本附录新增平台分节 → 复制对应分支模板行并赋予新 `device_id` 与正确 `lane_id`（`CPU_ONLY` / `RK_ACCEL`）→ 复用 `edge_manifest.json` 并新建对应设备子清单。
