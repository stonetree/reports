# 附录 A　四平台软件安装、环境配置及命令模板

> **强制声明**：本附录中所有命令行在目标设备上实机核验**软件版本、`--help` 输出、真实执行后端与退出码**之前，**仅作参考示例**。各平台适配细节随 OS 与驱动演进长期维护；新增第五台设备时仅需在本附录增补一节并更新排期表，无需改动第 1–8 章正文。

---

## A.1 NVIDIA DGX Spark (GB10 · DGX OS / Ubuntu ARM64)

### 1. Phase 0 环境与拓扑探测（`D00`）
```bash
# 系统、内核、20 核分簇（确认 10×X925 大核与 10×A725 小核编号）与内存/Swap
uname -a && cat /etc/os-release
lscpu -e=CPU,CORE,SOCKET,NODE,MODELNAME,MAXMHZ
free -h && swapon --show && cat /proc/meminfo | head -n 25

# GPU、CUDA、驱动、容器运行时与 Profiler 权限探测
nvidia-smi -q > configs/spark_nvidia_smi_q.txt
nvcc --version
docker info 2>/dev/null | grep -iE "Runtimes|Server Version" || true
nsys --version || true
ncu --version || true
```

### 2. A 组：`llama.cpp` CUDA 构建与 Phase 1 参考命令
```bash
# 锁定四机共同 commit（以冻结 manifest.json 为准）
git checkout "$LOCKED_LLAMA_CPP_COMMIT"
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

# 执行前先核验 --help 确认本 commit 参数语法
./build/bin/llama-bench --help
./build/bin/llama-server --help

# L01-A：严格分测 PP 与显式深度 TG（按冻结 manifest 补全 -ngl/-fa/-ctk/-ctv/-t）
./build/bin/llama-bench -m "$L1_GGUF" -p 512,2048 -n 0 -b 512 -ub 128 -ngl 999 -r 5 -o json \
  > "raw_outputs/${RUN_ID}_pp.json" 2> "raw_outputs/${RUN_ID}_pp.stderr.log"
./build/bin/llama-bench -m "$L1_GGUF" -p 0 -n 128 -d 0,512,2048 -b 512 -ub 128 -ngl 999 -r 5 -o json \
  > "raw_outputs/${RUN_ID}_tg.json" 2> "raw_outputs/${RUN_ID}_tg.stderr.log"

# L02-A：本地 loopback 服务（关闭跨请求缓存复用，锁定槽位容量）
./build/bin/llama-server -m "$L1_GGUF" -ngl 999 -c 4096 -np 1 --host 127.0.0.1 --port 8080 \
  > "raw_outputs/${RUN_ID}_server.log" 2>&1
```

### 3. B 组：`vLLM`（及可选 `TensorRT-LLM` / `TensorRT`）
- 参照 NVIDIA Spark 官方 vLLM 部署指南拉取匹配 ARM64 的容器镜像或 wheel，**记录容器镜像 Digest、`vllm.__version__` 与 `torch.__version__`**；
- Phase 2 默认关闭 `--enable-prefix-caching` 与投机解码以对齐 `L02-A` 缓存状态；Phase 3 `L05` 热前缀与 Phase 4 `AA1` 按各章规定开启并登记 `cache_state`；
- `V01` 视觉 B 组采用 `TensorRT`（由同一 `YOLOv8n` FP32 ONNX 导出并留存转换参数），A 组统一采用 `ONNX Runtime CPU EP FP32`。

### 4. Phase 5 诊断 Profiler（仅异常触发、独立 `run_id`）
```bash
nsys profile -o "profiles/${RUN_ID}_nsys" --trace=cuda,nvtx,osrt,cublas --cuda-memory-usage=true --sample=cpu --duration=30 <target_cmd>
ncu --set roofline --launch-skip 50 --launch-count 30 --csv --log-file "profiles/${RUN_ID}_ncu.csv" <single_step_cmd>
```

---

## A.2 Rockchip RK3588 (8 GB · Rockchip BSP Linux ARM64)

### 1. Phase 0 环境与传感器探测（`D00`）
```bash
# 板卡、内核、4×A76 + 4×A55 核心分簇与 8 GB 内存余量（严禁向 /dev/shm 塞大文件）
cat /proc/device-tree/model; echo ""
uname -a && free -h && swapon --show
lscpu -e=CPU,CORE,MAXMHZ

# RKNPU 驱动版本、实时负载权限、devfreq 与全板温度传感器
cat /sys/kernel/debug/rknpu/version 2>/dev/null || echo "NO_DEBUGFS_PERM"
cat /sys/kernel/debug/rknpu/load 2>/dev/null || echo "NO_NPU_LOAD_PERM"
ls -la /sys/class/devfreq/
paste <(cat /sys/class/thermal/thermal_zone*/type) <(cat /sys/class/thermal/thermal_zone*/temp)

# 探测是否存在板载功耗/电流传感器（无则在 telemetry 中标 unavailable + null）
find /sys/class/hwmon -maxdepth 2 -name "*power*" -o -name "*curr*" -o -name "*in*_input" 2>/dev/null || true
```

### 2. A 组：`llama.cpp` CPU（识别并优先绑定 `4×A76`）
```bash
git checkout "$LOCKED_LLAMA_CPP_COMMIT"
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

# 按 lscpu -e 核对出的 4 颗 A76 核号设置 A76_CORES（常见为 4-7，须实机核验）
taskset -c "$A76_CORES" ./build/bin/llama-bench -m "$L1_GGUF" -p 512,2048 -n 0 -b 512 -ub 128 -ngl 0 -t 4 -r 5 -o json \
  > "raw_outputs/${RUN_ID}_pp.json" 2> "raw_outputs/${RUN_ID}_pp.stderr.log"
taskset -c "$A76_CORES" ./build/bin/llama-bench -m "$L1_GGUF" -p 0 -n 128 -d 0,512,2048 -b 512 -ub 128 -ngl 0 -t 4 -r 5 -o json \
  > "raw_outputs/${RUN_ID}_tg.json" 2> "raw_outputs/${RUN_ID}_tg.stderr.log"

taskset -c "$A76_CORES" ./build/bin/llama-server -m "$L1_GGUF" -ngl 0 -t 4 -c 4096 -np 1 --host 127.0.0.1 --port 8080 \
  > "raw_outputs/${RUN_ID}_server.log" 2>&1
```

### 3. B 组：`RKLLM`（LLM）与 `RKNN` + `MPP/RGA`（视觉/视频）
- **LLM (`RKLLM`)**：从与 `L1` 相同的原始 HF checkpoint 使用固定版本 `rkllm-toolkit` 转换 `.rkllm` 权重，记录量化格式、校准集与 `librkllmrt.so` 版本；若无法封装为同协议 loopback HTTP 服务，须在 `run.csv` 标记 `timing_boundary = sdk_internal` 单列，严禁与外部客户端计时直接相除。
- **视觉 (`V01` / `V02`)**：A 组使用 `ONNX Runtime CPU EP FP32`；B 组使用 `rknn-toolkit2` 由同一 `YOLOv8n` FP32 ONNX 转换 `.rknn` 并通过 `librknnrt` 执行；`V02` 多路视频再接入 `MPP` 硬解与 `RGA` 缩放/色彩转换。
- **Phase 5 诊断工具**：开启 `RKNN_FLAG_COLLECT_PERF_MASK` 查询 `RKNN_QUERY_PERF_DETAIL` 检查逐层 NPU/CPU 回退；使用 `perf record -F 99 -g` 抓取拷贝与后处理热点。

---

## A.3 Apple Mac mini M4 Pro (macOS ARM64 · 到货核验模板)

### 1. Phase 0 环境探测（`D00`）
```bash
sw_vers && uname -a
sysctl -n machdep.cpu.brand_string hw.ncpu hw.perflevel0.logicalcpu hw.perflevel1.logicalcpu hw.memsize
system_profiler SPDisplaysDataType SPHardwareDataType
memory_pressure -Q || true
```

### 2. A 组与 B 组路径
- **A 组 (`llama.cpp` Metal)**：使用同一冻结 commit 编译启用 Metal (`-DGGML_METAL=ON`)，实测日志证实 Metal 缓冲区分配与全层卸载；
- **B 组 (`MLX-LM` / 视觉候选 `Core ML`)**：从同源 HF checkpoint 导出 MLX 权重并记录 group size 与比特宽，启动 `mlx_lm.server` 接入同一本地 loopback 流式客户端；`V01` 视觉 B 组候选 `Core ML`；
- **Phase 5 诊断**：Apple `Instruments`（Metal System Trace / Allocations）、`powermetrics`（按权限核验）。

---

## A.4 AMD 495 (Linux / Windows · 到货核验模板)

### 1. Phase 0 实机核验要点（**严禁预填汇报中的 192 GB 或功耗假设**）
- 实机核对芯片精确型号（确认是否为 `Ryzen AI Max+ PRO 495`）、操作系统版本、GPU PCI/GFX ID、驱动与 ROCm/Ryzen AI 版本、实际物理内存与显存/GTT 池配置、BIOS/OS 供电模式。

### 2. A 组与 B 组路径
- **A 组 (`llama.cpp`)**：确认 ROCm/HIP 支持后优先启用 **HIP** 后端；若采用 **Vulkan** 必须作为独立后端单列，**严禁与 HIP 混入同一结果行**；
- **B 组**：根据到货 OS 与官方支持矩阵，在 `Ryzen AI Software` / `ONNX Runtime GenAI` / `vLLM ROCm` 中择一作为首轮可行路径；若仅更换后端（同 GGUF），显式标注 **“后端对照”**；`V01` 视觉 B 组选择实机受支持的 AMD Execution Provider；
- **Phase 5 诊断**：Linux 下使用 `rocprofv3` / `perf` 及 `/sys/class/drm/card*/device/mem_info_*` 与 PSI。

---

## A.5 统一本地 Loopback 流式客户端与 1 Hz 遥测契约

1. **统一客户端 (`scripts/unified_stream_client.py`)**：
   - 所有支持 OpenAI 兼容 SSE 端点（`/v1/completions` 或 `/v1/chat/completions`）的 A/B 路径均通过该客户端从 `127.0.0.1` 回环发起请求；
   - 使用同一单调时钟（Python `time.monotonic_ns()`，Linux 对应 `CLOCK_MONOTONIC_RAW`）记录 `scheduled_ns`、`send_ns`、`first_ns`（首个非空内容）、逐 chunk 到达时间、`last_ns` 与 `done_ns`；
   - 默认单请求超时 **180 秒**；强制校验返回 token 数与 `target_tokens`，并在合并 chunk 时显式标记 `is_merged_chunk = true`（记 `chunk_interval`，不冒充逐 token `ITL`）。
2. **统一遥测守护进程 (`scripts/telemetry_collector.py`)**：
   - 以 **1 Hz** 采样并实时落盘至 `tables/telemetry.csv`，字段包含 `sensor_id`、`metric`、`value`、`unit`、`scope`、`source`、`missing_reason`；
   - 无传感器项保留表结构并填 `value = null` + 具体 `missing_reason`，绝不写 `0`；同时在每次 Run 结束读取运行时高水位（若引擎提供）写入峰值汇总。

---

## A.6 新增第五台边端设备接入 Checklist

1. 在本附录新增一节 `A.7`，登记 `D00` 探查命令、A/B 路径及诊断工具；
2. 在 `EdgeAI_V5_Phase_Plan.csv` 复制对应阶段的 `POINT`/`PACKAGE` 模板行并赋予新 `device_id`（初始状态 `PENDING`）；
3. 无需修改第 1–8 章正文与 9-Sheet XLSX 结构（设备作为动态列自动并入）。
