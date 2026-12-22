# 12 月 HOST 技术洞察｜Agent 并发能力如何转化为有效训练吞吐

2026-12-22 · 一页 PPTX 制稿说明 V2 · 面向产品管理与 CPU 架构评审

## 一、上屏定稿

### Agent 并发看核数够吗？沙箱内存与调度决定训练轨迹能否及时交付

**产业信号｜厂商如何衡量 Agent 能力**

- AMD 按 CPU 线程数估算，256 核第六代 EPYC（400 W）每瓦可承载的 Agent 数约为 Vera 的 **3.3 倍**。实际负载能兑现多少？[1]
- NVIDIA 在 64 GPU、约 7000 条训练轨迹上测得，平均每条耗时 140.5 秒。其中沙箱启停 **14.7 秒**，超过工具执行的 7.2 秒。[2]

**关键矛盾｜CPU 可以复用，执行状态仍占内存**

模型生成下一条命令时，沙箱往往保留进程和工作集。Ambar 增加 SWE Agent 并发时，服务器内存使用率达到 **87.5%**，此时 CPU 利用率仅 **18%**。[3]

**技术进展｜释放驻留内存，优先交付训练所需的结果**

- **Ambar** 根据等待时长选择压缩或迁移空闲沙箱，提前恢复热页。SWE-agent 回放中，单机接纳量达常驻基线的 **5.9 倍**，任务 P99 增加 6.3%。[3]
- **SandWeaver** 优先执行影响下一轮推理的命令，将独立验证错峰到奖励截止前，动态调整内存预留与 CPU 节点数。异步实验中，有效轨迹吞吐提高 **16%**，计入 CPU 与 GPU 成本后，每美元有效轨迹吞吐提高 **34%**。[4]

**底栏｜HOST 机会**

CPU 侧应统筹沙箱状态与执行时限，让有限 DDR 容纳更多可运行任务，让 GPU 及时接续推理、训练器按时获得奖励。产品评价看每元有效轨迹产出，同时约束交互 P99 与验证超期率。

页脚　[1] AMD EPYC 9006 Performance Guide, pp.51/57　[2] NVIDIA MLPerf Training v6.1, Fig.3　[3] Ambar, Figs.5/20/22　[4] SandWeaver, Fig.8

## 二、排版及原图使用

只做一页，禁止自制示意图、重绘图、拟合曲线和素材拼贴。标题横跨页顶，可缩为「Agent 并发看核数够吗？HOST 内存与调度影响训练吞吐」。左文 54%，右图 46%，底部贯通结论。上屏时将“关键矛盾”中的数据移到第一张图注，SandWeaver 两个百分比移到第二张图注，左栏不重复。正文只强调 87.5% / 18% 与 +34%，避免 AMD 的估算成为视觉主结论。

**首选两图，直接使用素材包 figures 文件夹内的 PNG。** 图本身均来自公开 PDF 的原始版面，按图框裁取，未重画。图号和中文图注放在图片外，保留坐标、图例、单位和比较对象。下方的素材编号与正文引文编号独立。

| 位置 | 文件与原文位置 | 直接放在图下的文字 |
|---|---|---|
| 右上，解释问题 | 01_Ambar_Fig5.png · Ambar p.4 Fig.5 | 增加 SWE Agent 并发，内存使用率达 87.5% 时，CPU 利用率仅 18%。[3] |
| 右下，展示效果 | 02_SandWeaver_Fig8a.png · SandWeaver p.8 Fig.8(a) | 相对 AgentEnv，有效轨迹吞吐 +16%，每美元吞吐 +34%。SWE-bench Pro，异步 128 并发。[4] |



Fig.5 横轴是时间，期间持续增加 Agent，不能把横轴改成并发数。87.5% 和 18% 来自图下正文，未表示内存达到物理 100%。Fig.8(a) 对照紫色和蓝色柱，前两组分别为 19.8→23.0、16.7→22.5。百分比引用作者正文，图上显示值有舍入。第三组只计算 CPU 成本，不支撑 34%。两图是独立实验，禁止用箭头把 18% 与 +34% 连成同一次实验的优化前后。

### 替换素材，不要全部上屏

| 文件 | 原文 | 使用场景 |
|---|---|---|
| 03_Ambar_Fig18.png | p.7 Fig.18 | 技术架构评审可替换右下图。展示 Agent 感知控制器、压缩、DRAM、CXL、SSD，图下注“按等待窗口决定状态放在哪里、何时调回”。SandWeaver 收益留左栏。 |
| 04_SandWeaver_Fig7.png | p.6 Fig.7 | 右侧足够宽时展示推理引擎、沙箱和训练器的闭环。图下注“将交互与验证分开调度，按推理并发配置 CPU 池”。 |
| 05_Ambar_Fig20.png | p.9 Fig.20 | 若只讲内存，配合 01。5.9 倍对应左侧 SWE-agent 的 Baseline 与 Ambar。 |
| 06_SandWeaver_Fig8.png | p.8 Fig.8 | 完整三联图，适合讲解 CPU worker 弹性伸缩；与 02 二选一。 |
| 07_AMD_p51.png | AMD p.51 | 厂商估算原文，保留线程代理条件，供备注核对。 |
| 08_Ambar_Fig6.png | p.4 Fig.6 | 对比两类主机的资源申请与实际占用，避免将申请量当实耗。 |

NVIDIA [Fig.3 官方 WebP](https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/figure-3-1.webp) 另附链接，未打包。若要求厂商实测原图优先，可用下半部均值分解替换右上图。上半部为中位轨迹示例，不能把其中的 19.3 秒当成均值；14.7 秒指沙箱启动与销毁合计。保留 Ambar 的内存证据在左栏。若模板仅给 1/3 宽度，优先只用 01 与 03，第二张的架构标签需在投屏时可读。

## 三、讲解与评审边界

**约 50 秒讲解**

AMD 开始用每瓦能支撑多少 Agent 描述 CPU 竞争力，但这项估算来自线程数。NVIDIA 的真实训练分解又提示我们，沙箱启停花的时间甚至超过了工具执行。增加核数能解决多少？Ambar 在不断增加并发时发现，内存使用率已经达到 87.5%，CPU 利用率却只有 18%。所以 HOST 有两个抓手。一是把等待中的沙箱状态按需移出 DDR，需要时及时恢复。二是优先保障模型下一轮所需的交互，把可以延后的验证错峰执行。后一条在 SandWeaver 的实验中让每美元有效轨迹吞吐提高了 34%。我们应先看固定 GPU 规模下，能按时交付多少有效轨迹，再决定如何增加硬件投入。

**证据之间的关系**

- AMD 回答理论 CPU 供给，NVIDIA 回答轨迹时间花在哪里，两者无共同测试基线。启停时间包含运行时、I/O 和等待，不能归为纯 CPU 算时，不能直接证明 DDR 瓶颈。内存压力的证据来自 Ambar 的独立并发实验。
- Ambar Fig.5 为连续执行 SWE 任务的并发压力实验。Fig.20 是另一组回放，96 核 AMD Turin、128 GB 本地 DRAM、128 GB CXL 内存和 2.7 TB NVMe。回放模型回复和推理延迟，真实执行工具。IAA 压缩路径使用 Intel 实测参数模拟，不能宣称全部硬件同机实测。5.9 倍相对全程保留内存预留的 Baseline；相对不了解 Agent 行为的 Ambar-unaware 仅多接纳 14%。接纳数量不等于训练吞吐。若版面无法交代基线及尾延迟，删除 5.9 倍，仅保留机制。
- SandWeaver 使用 8 张 GH200、30 个 CPU worker 的资源池。有效轨迹指验证完成且奖励有效，包括未通过测试的样本。+34% 是全机群单位成本吞吐提升，不等于成本下降 34%、GPU 性能提升 34% 或收敛加速 34%。同步训练仍受长尾约束。论文组合方案同时调整调度和资源规模，不能把收益单独归给压缩、DDR 或微架构。
- 第三篇 Uvac [5] 作为问答补证。按任务阶段及未来命令预测内存需求，轮间回收，按时限调度 CPU。五类任务回放中满足 SLO 的 turns/min 相对 Task-P95+Suspend+SLO 平均提高 43%。默认 SLO 为不被 OOM 终止、时延不超过空闲集群同任务的 5 倍。它与每美元有效轨迹吞吐不同，主页面不叠加。
- 优先推动运行时和系统方案。固定 GPU、模型、到达率与轨迹，分别调整核数、DDR 配额、验证调度和状态迁移，观察每元有效轨迹、GPU 待执行请求、内存拒绝率、P99、验证超期率和 OOM。若恢复长期阻塞下一轮交互，再评估硬件压缩、DMA 或热页跟踪。沙箱可由独立 CPU 池承载，证据不足以要求每台 GPU 服务器加核或修改核心微架构。

## 四、原始来源

1. [AMD 6th Gen EPYC 9006 Series Performance Guide](https://www.amd.com/content/dam/amd/en/documents/epyc-technical-docs/white-papers/amd-epyc-9006-series-performance-white-paper.pdf#page=51)，p.4、p.51，p.57 注 14 EPYC-069。3.3 倍数据来自此文，勿误引另一份 rack-scale 白皮书。
2. [NVIDIA TensorRT LLM Delivers Fastest MLPerf v6.1 RL Training on NVIDIA Vera Rubin](https://developer.nvidia.com/blog/nvidia-tensorrt-llm-delivers-fastest-mlperf-v6-1-rl-training-on-nvidia-vera-rubin/)，12 月 14 日，Fig.3、Table 1。
3. [Ambar: Memory Management for Agentic AI Sandboxes at Scale](https://arxiv.org/pdf/2611.35212#page=4)，11 月 25 日，pp.4、7、9–10，Figs.5、18、20、22。
4. [SandWeaver: A Workload-aware Sandbox Service for Post-training Coding Agents](https://arxiv.org/pdf/2612.11230#page=8)，12 月 7 日，pp.6、8–9，Figs.7、8 及 §5.2。
5. [Uvac: Resource-Curve-Driven Predictive Scheduler for Agentic AI Sandboxes](https://arxiv.org/pdf/2612.13915#page=10)，12 月 8 日，§2、Fig.8、Fig.9。三篇研究均按 arXiv 预印本引用。
