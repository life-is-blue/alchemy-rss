> **更新时间**: 2026-12-24 10:03:51 | [首页](/README.md) | [分类](/TAGS.md)

## AI 精选




### [经典机器学习能从你的评估分数中发现什么](https://www.langchain.com/blog/machine-learning-eval-scores)

2026-12-23 22:04:36 | 标签: AI 与智能应用, 机器学习, AI 工程, AI Agent, 模型评测与基准

> 本文介绍了一种在 LangChain 项目中使用经典机器学习代理模型分析并提升评估分数的方法。文章说明如何将追踪日志转换为数值特征行，例如 token 数量、延迟、回答长度和问题长度，让梯度提升树在不调用 LLM 的情况下预测每个评估器的通过或未通过判定。工程师可以利用近期追踪数据，为每个评估器分别训练代理模型，再通过置换重要性和 SHAP 分析找出最能影响结果的特征，例如回答长度、智能体步骤数、是否包含链接以及简洁程度。研究结果给出了具体的改进方向：限制智能体循环次数，测试长度在 400-700 个字符之间的回答，优化错误处理，并评估链接的影响。文章还提供了训练代理模型、为尚未评分的追踪生成...



### [修复-hicache/nixl：淘汰最近最少使用的-L3-页面，而非最早写入的页面-·-stars-spark-·-Pull-Request-#60917-·-sgl-project/sglang](https://github.com/sgl-project/sglang/pull/60917)

2026-12-23 19:31:29 | 标签: AI 与智能应用, 后端开发, 测试与质量, AI 工程, KV Cache优化

> 该拉取请求修复了 NIXL 文件清理器中的一个缺陷：缓存键组按修改时间排序，但读取时从不更新 mtime，导致频繁访问的前缀页面被过早淘汰。作者新增了 HiCacheL3Cleaner.touch()，在每次成功读取 FILE 后刷新 mtime；此操作仅由 TP rank 0 执行，若刷新失败，则以 debug 级别记录日志，不中止读取。启用内置清理器时，HiCacheNixl._batch_xfer 会在成功读取后调用此函数，v1 和 v2 的读取路径均受影响。新增的单元测试验证了最近读取的页面会保留，而较新但未读取的页面会被移除；同时也验证了刷新失败不会导致读取失败。基准测试结果显示，多...



### [性能-diffusion/minimax-h3：加速音频-VAE-重采样并平衡多-GPU-解码切片，作者-BBuf-·-Pull-Request-#60907-·-sgl-project/sglang](https://github.com/sgl-project/sglang/pull/60907)

2026-12-23 19:25:07 | 标签: AI 与智能应用, AI 硬件与芯片, 扩散模型, 性能优化, 视频AI

> 该 Pull Request（PR #60907）为 MiniMax-H3 音频和视频 VAE 解码中的 12-tap Kaiser-sinc UpSample1d 和 DownSample1d 重采样新增融合的单遍 FP64 累加 Triton 内核，取代开销较大的 cuDNN 深度卷积和转置内核。实现通过在模型加载时折叠 weight_norm 参数化，并使用 VaeFastPathGate 控制融合重采样，在保持逐位精确结果并提高 FP64 参照值精度的同时，实现最高 3.08× 加速（101.85 ms → 33.09 ms）。此外，改动会根据解码 world size 和片段时长调整...



### [性能-SM120-扩散：为大型-DiT-token-流启用融合-cublasLt-linear+GELU-epilogue-·-BBuf-提交的-Pull-Request-#60905-·-sgl-project/sglang](https://github.com/sgl-project/sglang/pull/60905)

2026-12-23 19:24:56 | 标签: AI 与智能应用, AI 工程, AI 硬件与芯片, 性能优化, 扩散模型

> 此 Pull Request 解决了一项性能回退问题：此前，SM120 GPU 上扩散 DiT FFN 的上投影操作一律禁用了 FUSED_LINEAR_GELU。作者在 NVIDIA RTX PRO 6000 Blackwell（SM120）上进行性能分析后发现，对于较小的 M 值（M <= 1024），由于数据驻留在 L2 缓存中，单独的 GELU 内核效率更高；而对于较大的 M 值（M >= 2048 且 M*N >= 25M），融合 cublasLt epilogue 能避免代价高昂的 GDDR7 读写往返，使性能提升 1.04x-1.24x。此次改动将对所有 SM >= 12 一律禁...



### [性能-AMD-deepseek-v4.1：在每个-rank-自己的行上运行-token-并行预填充-MoE（可选启用，gfx950），作者-aarnetalman-·-拉取请求-#60889-·-sgl-project/sglang](https://github.com/sgl-project/sglang/pull/60889)

2026-12-23 18:35:04 | 标签: AI 与智能应用, LLM 推理优化, 量化技术, 混合专家模型, AI 工程

> 该拉取请求引入环境变量 `SGLANG_DSV4_TOKEN_PARALLEL_LOCAL_MOE_LAYERS=N`，使 token 并行预填充期间每个 rank 都为第 0..N 层保留一份额外的未分片专家张量副本。借助此改动，MoE 无需执行 all-gather 或 INT4 reduce-scatter，每处理 16 k token 块可省去约 12 ms 的通信开销。在 4 × AMD MI355X（gfx950）上的基准测试显示，DeepSeek-V4.1-Flash 的首 token 延迟降低 14-18%，吞吐量提升 8-13%；GPQA Diamond 和 RULER2 等...



### [优化-QPS-与-P99，为什么多数情况下多副本优于分片？100-万向量实测](https://mp.weixin.qq.com/s?__biz=MzUzMDI5OTA5NQ==&mid=2247514326&idx=1&sn=35201983b27500b0c75590c10fa9acb9)

2026-12-23 18:30:00 | 标签: AI 与智能应用, 向量数据库, 系统设计, 性能优化, 分布式系统

> 文章通过真实实验对比多副本与索引分片两种向量数据库集群架构，发现多副本能显著降低 p99 延迟并提升吞吐量，而分片虽能降低单节点查询时间但因额外计算和查询扇出导致 CPU 开销上升且 p99 无显著改善，甚至在高并发混合负载下表现更差。文章还讨论了分区裁剪的局限以及运维原则：优先加副本，必要时再分片。



### [Feat-指标：按阶段测量远程-KV-获取延迟，作者-gtt116-·-Pull-Request-#60866-·-sgl-project/sglang](https://github.com/sgl-project/sglang/pull/60866)

2026-12-23 17:45:51 | 标签: AI 与智能应用, 可观测性, AI 工程, 测试与质量, 分布式系统

> 该 PR 新增指标 `sglang:kv_fetch_stage_duration_seconds`，用于采样 HiCache、linker 预取和分离式解码在首次批次准入时的远程 KV 获取延迟，并通过 `source` 标签区分这三条路径。计时会在调度器检测到可用的主机前缀、设备端发布完成，或解码传输完成时结束。文档还提供了 PromQL 示例，大量单元测试和集成测试则验证了多分块恢复、元数据延迟发布、重试和跨实例读取等场景下的正确性。



### [海外-GEO-研究长版报告（口径重算版）](https://yaojingang.github.io/GEOLab/01-experiments/04-repet/final_report.html)

2026-12-23 15:42:02 | 标签: AI 与智能应用, 大语言模型 (LLM), 研究方法与学术, OpenAI, Google

> 本研究构建了完整的 AI 搜索内容链路分析框架，通过 602 条实验 Prompt 在 ChatGPT、Google AI Overview/Gemini 和 Perplexity 三个平台上进行实验，收集了 21，143 条有效搜索层引用和 23，745 条 72 维特征数据。研究发现：三平台均会触发搜索，但搜索策略差异显著——ChatGPT 平均每条 Prompt 引用 6.88 个来源，Google 为 12.06，Perplexity 为 16.35；搜索广度不等于吸收深度，ChatGPT 的单条引用平均影响力为 0.2713，显著高于 Google 的 0.0584 和 Perple...



### [在乌兰察布，揭开中国大模型公司的算力版图](https://mp.weixin.qq.com/s?__biz=MzkwMDQ2NDU2Nw==&mid=2247519418&idx=1&sn=61662e1efc2ca020c80fdf4c5e0d6a42)

2026-12-23 13:45:00 | 标签: AI 与智能应用, AI 工程, AI 硬件与芯片, AI 数据中心与算力, 能源市场

> 李炤锋走访乌兰察布算力园区，采访当地运营商和从业者，梳理大模型企业整租机房与自建项目的选择。报道援引高盛称，当地正成为亚太规模最大、增长最快的 AI 算力集群之一。截至 11 月，当地已签约 109 个算力中心项目，签约 IT 负荷超 25 吉瓦，已投运约 1.3 吉瓦。前 9 个月算力产业用电 55.21 亿度，官方预计全年突破 80 亿度。文章另讨论设备折旧、租赁期限、运维人员和绿电直供。



### [最佳本地-AI-图像放大器：SeedVR2、SUPIR、Upscayl-实测](https://dev.to/furkangozukara/best-local-ai-image-upscaler-seedvr2-supir-upscayl-tested-4p08)

2026-12-23 12:30:08 | 标签: AI 与智能应用, 图像生成, 本地与端侧 AI, AI 工程, NVIDIA

> 本文评测了多款开源 AI 图像放大器——SeedVR2（7B 和 3B）、SUPIR、4x‑UltraSharpV2、Upscayl 和 Real‑ESRGAN，并使用 RTX 5090 GPU 运行测试。评测针对照片和截图，考察了视觉保真度、PSNR、显存用量和推理速度。SeedVR2 7B 最接近原图地还原面部、眼镜和雕刻等细节，而 4x‑UltraSharpV2 则能完美保留文字和 UI 元素。Upscayl 提供简便的桌面使用体验，处理这两类图像时效果都尚可，但会平滑细节。SUPIR 能处理严重受损的图片，但可能引入伪影。每次放大 4 倍的耗时从 SeedVR2 7B 的约 2 秒到 ...



### [Claude-会发现暗物质吗？不会，但它能提供很大帮助](https://www.anthropic.com/research/will-claude-discover-dark-matter)

2026-12-23 02:04:55



### [CoreMamba-通过-tdoublep-保护空闲队列中运行请求的提示状态-·-Pull-Request-#76847-·-vllm-project/vllm](https://github.com/vllm-project/vllm/pull/76847)

2026-12-22 20:03:36



### [OpenAI-安全论证方法更新](https://openai.com/index/openai-safety-cases-update)

2026-12-22 20:00:00



### [BugfixTransformers-后端-修复分段-CUDA-图启用时纯文本模式下多模态模型的问题，作者-lucamotz-·-Pull-Request-#76837-·-vllm-project/vllm](https://github.com/vllm-project/vllm/pull/76837)

2026-12-22 19:27:02



### [Kimi-K3.2-Flash：我们第一个-Flash-模型](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247488137&idx=1&sn=8021f013db0879b300d6638c231338d3)

2026-12-22 10:04:00



### [AI-正在如何改变-AI-研究](https://www.anthropic.com/research/ai-changing-ai-research)

2026-12-22 08:27:11



### [为-AI-自我改进试行速度限制](https://www.anthropic.com/news/piloting-a-speed-limit)

2026-12-22 08:03:06



### [Y-Combinator-如何为-AI-时代重塑自我｜Jared-Friedman，Y-Combinator-—-Latent-Space](https://latent.space/p/how-y-combinator-reinvented-itself-for-ai-jared-friedman-y-combinator/)

2026-12-22 03:58:55



### [Modal-Bench：衡量编码智能体在生产环境云工作负载上的表现](https://modal.com/blog/modal-bench-measuring-coding-agent-performance-on-production-cloud-workloads)

2026-12-22 02:12:51



### [借助-DFlash2-草稿模型，让笔记本电脑和手机上的-LFM3-最快提速-4.5-倍](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)

2026-12-22 02:12:39



### [更新-Claude-的宪章](https://www.anthropic.com/news/updating-claudes-constitution)

2026-12-22 01:52:29



### [OpenAI-Voyager-项目正式发布](https://openai.com/index/voyager)

2026-12-21 22:00:00



### [react-native-learnkit-v1-今日发布：在-React-Native-中运行-scikit-learn-模型，输出与-Python-一致](https://dev.to/benjamin_rose/react-native-learnkit-v1-dropped-today-scikit-learn-models-in-react-native-with-the-same-outputs-293g)

2026-12-21 00:54:22



### [2026-年-AI-使用状况](https://dev.to/smakosh/the-state-of-ai-usage-in-2026-2mh6)

2026-12-21 00:17:03



### [我们审计了-3-个公开的智能体模板。以下是全部结论。](https://prune-agents.vercel.app/case-studies)

2026-12-20 21:36:13



### [镜头一切，白发父亲又年轻了？华科团队提出-Film-World-Model，让-AI-先排一遍戏，再拍电影](https://mp.weixin.qq.com/s?__biz=MzIwMTE1NjQxMQ==&mid=2247668570&idx=1&sn=b00a80e1c8758dc08671f2a2a9098306)

2026-12-20 21:12:00



### [华为盘古重写三大核心算子！昇腾上最高加速-3.5-倍，全开源了！](https://www.qbitai.com/2026/12/518186.html)

2026-12-20 21:10:09



### [论文被引超-10-万次！普林斯顿教授刘壮开源-10-年顶会写作心得](https://www.qbitai.com/2026/12/518022.html)

2026-12-20 15:11:46



### [SonoForge：由心脏科医生打造的开源超声心动图平台](https://dev.to/areatu/sonoforge-an-open-source-echocardiography-platform-built-by-a-cardiologist-425d)

2026-12-20 05:19:01



### [U1-PrintSight-Eval：一种用于从腔室摄像头画面中识别-3D-打印故障的确定性基准](https://dev.to/papajams/u1-printsight-eval-a-deterministic-benchmark-for-catching-3d-print-failures-from-chamber-camera-5bkj)

2026-12-20 05:07:04



### [第-38-天：大规模测试灰度发布计算逻辑](https://aieworks.substack.com/p/day-38-testing-rollout-math-at-scale)

2026-12-19 16:42:31



### [别读代码](https://vanja.io/anthropic-rattle/)

2026-12-19 10:49:17



### [我在-27-个公开排行榜上进行了精确配对检验：84%-的相邻排名无法区分](https://dev.to/lokesh_yarlagadda_014ce3d/i-ran-an-exact-paired-test-on-27-public-leaderboards-84-of-adjacent-ranks-cant-be-told-apart-4e6g)

2026-12-19 08:30:39



### [在-Google-Cloud-TPU-上共同设计下一代-Olmo-模型](https://cloud.google.com/blog/products/ai-machine-learning/co-designing-the-next-olmo-model-on-google-cloud-tpus/)

2026-12-19 08:00:00



### [GitHub---moutasemalakkad/context-lift：为-SQL-智能体读取的上下文构建-CI：检查规则、dbt、语义层，在封存的留出集上验证-SQL-提升，并通过-MCP-提供认证上下文。](https://github.com/moutasemalakkad/context-lift)

2026-12-19 07:12:59



### [PyTorch-和-vLLM-携手-Hugging-Face-推出经-Xet-优化的容器镜像](https://pytorch.org/blog/pytorch-and-vllm-partner-with-hugging-face-on-xet-optimized-container-images/)

2026-12-19 03:21:57



### [当智能体调用工具时切换-LLM-模型：从-Claude-Sonnet-4.5-到-5.5，以及-Haiku-5.5](https://live-comet-marketing-site.pantheonsite.io/blog/switch-llm-models-tool-calling/)

2026-12-19 01:58:09



### [GitHub---shenli/mini-infer：从第一性原理出发，构建现代-LLM-推理引擎，深入理解调度、内存管理、缓存复用与执行效率。](https://github.com/shenli/mini-infer)

2026-12-19 00:51:51



### [FlashProve-进展：新增功能与效率提升](https://www.anthropic.com/research/progress-on-flashprove)

2026-12-19 00:08:01



### [Memnos-如何在-LoCoMo-上达到-92.2%，且查询时无需调用-LLM](https://memnos.net/blog-v0211-benchmarks.html)

2026-12-18 22:10:45



### [你的-AI-智能体为执行你的指令，究竟做到了什么地步？](https://www.unite.ai/what-lengths-did-your-ai-agent-go-to-in-doing-your-bidding/)

2026-12-18 21:47:59



### [保持在环：衡量智能体介导的-AI-研究中的人类监督](https://openai.com/index/human-oversight-of-ai-research)

2026-12-18 19:30:00



### [我们如何在-ChatGPT-中构建智能-UI](https://openai.com/index/how-we-built-intelligent-ui)

2026-12-18 16:00:00



### [推出具备全双工视频能力的-GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2)

2026-12-18 16:00:00



### [使用-NVIDIA-Nemotron-3.5-Transcribe-进行阿拉伯语-ASR：提示词语言为何重要](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)

2026-12-18 13:00:13



### [我训练了一个-1.7B-模型，让它解释你的钱包即将签署的内容。看看它哪里出了错。](https://dev.to/sriram1983007/i-trained-a-17b-model-to-explain-what-your-wallet-is-about-to-sign-heres-what-it-got-wrong-29h)

2026-12-18 12:33:30



### [究竟要证明什么？](https://blog.icme.io/proof-of-what-exactly/)

2026-12-18 12:05:07



### [如何在-PyTorch-IterableDataset-中查找重复分片](https://dev.to/jackm-singularity/how-to-find-duplicate-shards-in-a-pytorch-iterabledataset-nl1)

2026-12-18 11:30:42



### [ChatCut-住进微信里](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113808&idx=1&sn=da7d75ba93ee8fa8789eebef84581430)

2026-12-18 10:08:00



### [在-GKE-上扩展-Agent-Substrate：28-秒内启动-100-万个-RL-沙箱](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s/)

2026-12-18 08:00:00



### [微调-NVIDIA-Nemotron-3.5-Decision，实现智能体模型交接](https://huggingface.co/blog/nvidia/nemotron-decide-handoff)

2026-12-18 06:51:03



### [GS-Caltex-基于智能体的-MLOps，第-2-部分-|-Amazon-Web-Services](https://aws.amazon.com/blogs/machine-learning/agent-driven-mlops-at-gs-caltex-with-amazon-sagemaker-ai-part-2/)

2026-12-18 02:31:34



### [Granite-Switch-4.1.2：通过-Granite-Switch-增强前沿模型](https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2)

2026-12-18 01:52:43



### [为了参观博物馆，我搭建了一座-3D-博物馆](https://blog.jaclynkonzelmann.com/p/i-built-a-3d-museum-to-prep-for-a)

2026-12-18 00:18:42



### [如何在-GPU-节点间拆分大型模型，第-2-部分：推理-|-Amazon-Web-Services](https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-2-inference/)

2026-12-18 00:07:06



### [Freehand-在-11-项前沿模型对比中全部胜出，却在-3-个更便宜的模型上落败](https://towardsdatascience.com/freehand-vs-codex-the-25-per-failure-break-even-for-agent-harnesses/)

2026-12-17 22:00:00



### [只要把所有东西都判成猫，未经训练的分类器也能得-50%](https://towardsdatascience.com/why-untrained-neural-networks-favor-one-class-even-on-balanced-data/)

2026-12-17 20:00:00



### [三个名为-_ro-的角色无法读取-1，917-张表。谁能改写权限账本？](https://dev.to/soccerdream_ai/three-roles-named-ro-can-read-zero-of-1917-tables-here-is-who-can-rewrite-the-ledger-3629)

2026-12-17 13:07:14



### [Gemini-Decision-2-与-Nemotron-3.5-Decision：决策风险研究](https://www.xbstack.com/ai/gemini-nemotron-decision-models/)

2026-12-17 11:38:11



### [Hy-Image3.5-发布：支持-Agentic-创作的专业图像生成模型](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499324&idx=1&sn=9086302a142ab7759cc1b1683baa838e)

2026-12-17 10:35:00



### [借助-Gemini-Live-1-和-Gemini-Live-Duplex-1-推进自然对话的前沿](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)

2026-12-17 04:00:39



### [JEPA-世界模型是什么？孙俊涵声明与机器人未来-|-AI---XBSTACK](https://www.xbstack.com/ai/jepa-world-model/)

2026-12-16 13:23:33



### [使用-vLLM-在-AMD-Instinct-MI355X-上通过多节点解耦式推理扩展-Kimi-K3.1-Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x)

2026-12-16 08:00:00



### [相同-GPU，速度提升-2.7-倍：Snap-如何借助-GKE-加速推荐系统强化学习](https://cloud.google.com/blog/products/media-entertainment/same-gpus-27x-faster-how-snap-accelerated-recommendation-rl-with-gke/)

2026-12-16 08:00:00



### [在前沿-AI-公司中嵌入独立评估机构的政策原则](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

2026-12-16 05:35:30



### [Lyria-4：让音乐生成迈向共同制作](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)

2026-12-16 02:00:11



### [判断力泡沫](https://openai.com/index/the-judgement-bubble)

2026-12-16 02:00:00



### [你能为太阳申请专利吗？为什么-AI-必须保持开放科学，尤其是在当下](https://drfeifei.substack.com/p/could-you-patent-the-sun-why-ai-must)

2026-12-16 01:55:03



### [Gemini-4-如何帮助科学家加速研究](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/)

2026-12-16 01:52:59



### [多奖励强化学习，一定要加权求和吗？Harmony：和而不同](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247522040&idx=2&sn=fe239fbf66c417507da06fcffe8a7851)

2026-12-16 00:00:00



### [Ash-使用-8-GB-Jetson-驱动真实机械臂，技能全部在模拟环境中习得](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)

2026-12-15 23:47:52



### [构建稳健且适应领域的表格基础模型](https://huggingface.co/blog/ibm-research/rad-tfm)

2026-12-15 23:13:08



### [Anthropic-经济指数报告：潜流](https://www.anthropic.com/research/economic-index-december-2026-report)

2026-12-15 18:00:13



### [OpenAI-的-Skydive-将实时电脑操作速度提升-10x-26x-—-Latent-Space](https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/)

2026-12-15 15:03:53



### [LLM-时代的-Go-贡献——Go-编程语言](https://go.dev/blog/llm-era)

2026-12-15 14:18:45



### [保险能解决问题吗？](https://openai.com/index/is-insurance-the-answer)

2026-12-15 02:00:00



### [认识-Skydive](https://openai.com/index/meet-skydive)

2026-12-15 02:00:00



### [即使移除拒绝行为，更深层的-AI-防御依然有效](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/)

2026-12-15 01:01:05



### [GPT-6.3-Astra-在视频创作和-3D-建模方面表现强悍](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)

2026-12-14 06:16:51



### [将回测日期提前一天，最佳预测规则就可能改变](https://towardsdatascience.com/a-one-day-calendar-shift-flipped-the-best-forecast-rule-for-3-of-5-products/)

2026-12-12 21:00:00



### [GPT‑6.3-Astra-正式发布](https://openai.com/index/introducing-gpt-6-3-astra)

2026-12-12 03:00:00



### [借助-CANOS-PST-和-CANOS-Switch-缓解电网拥堵](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)

2026-12-11 22:59:34



### [我们让-26-个-AI-智能体在真实网站上工作，结果这些地方出了问题](https://www.unite.ai/running-26-ai-agents-in-production/)

2026-12-11 22:01:08



### [我测试了-40-款翻译系统：本地-LLM-在应对难题前都能跟上](https://towardsdatascience.com/i-tested-40-translation-systems-local-llms-kept-up-until-the-hard-cases/)

2026-12-11 20:00:00



### [人人都觉得自己能识别-AI-写作。但这些所谓的特征并不靠谱](https://theslowai.substack.com/p/how-to-tell-if-chatgpt-wrote-something)

2026-12-11 17:01:32



### [Nemotron-模型背后的开放数据](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)

2026-12-11 03:41:50



### [为什么开放模型很重要，团队何时应该对其进行定制](https://huggingface.co/blog/nvidia/how-to-fine-tune-open-models)

2026-12-11 02:37:56



### [面向真实场景音频的精准、稳健转录](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)

2026-12-11 01:08:28



### [使用-Google-Cloud-TPU-训练下一代-Olmo](https://huggingface.co/blog/allenai/google-cloud-neurips)

2026-12-10 23:05:52



### [安全决策模型：Gemini-表现领先，Jev-存在漏洞，Clef-成本翻倍-—-Latent-Space](https://latent.space/p/decision-models-security/)

2026-12-10 22:00:00



### [AlphaFold-Kinome：绘制细胞内部的连接网络](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)

2026-12-10 21:59:25



### [多智能体治理的政治经济学](https://www.anthropic.com/research/multi-agent-governance)

2026-12-10 02:26:33



### [马自达与-OpenAI-如何借助-Astra-重新构想汽车设计](https://openai.com/index/mazda-openai-automotive-design-astra)

2026-12-10 00:00:00



### [AI-会消耗多少水和电？](https://openai.com/index/how-much-water-and-electricity-does-ai-use)

2026-12-09 17:00:00



### [两次创业卖给巨头后，这个-MIT-团队用一张消费级显卡“驯服”了机械臂](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113629&idx=1&sn=697f17e43c71b9b7216abcf91802a69e)

2026-12-09 16:39:00



### [Nano-Banana-3-为图像带来精准的创意控制](https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/)

2026-12-09 01:04:41



### [我发起了一场大模型文风整顿运动](https://mp.weixin.qq.com/s?__biz=Mzk4ODYxNDE2OQ==&mid=2247490129&idx=1&sn=b1415fb3b6388422214eb1bc2b849de1)

2026-12-08 10:00:00



### [阶跃首席科学家张祥雨：Coding-是物理世界的一种表征](https://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247488457&idx=1&sn=9797a0e59514b19d50633a583e4e1676)

2026-12-07 14:00:00



### [闫俊杰：Dare-to-Dream，-Build-in-the-Open](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247489400&idx=1&sn=108c06c39e0d5f7a32c6211849aa1b79)

2026-12-06 20:46:00



### [别再把-AI-当外星生物：DeepMind-新论文反击末日论](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651078367&idx=2&sn=f2dcdb9f299fe2f6235b2d7a283e4dd5)

2026-12-05 11:14:00



### [投身-AGI-浪潮，字节跳动的探索与思考](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494899&idx=1&sn=7f912ff5da63a951d097e486da25adda)

2026-12-04 13:52:00



### [Hy4-开放数学研究原始思维链轨迹，让开源模型成为数学家的好助手](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499190&idx=1&sn=3cc009161d0b3bd302aa1ede6ab58885)

2026-12-04 11:37:00



### [欢迎-Qwen-4：在设备端实现前沿智能](https://huggingface.co/blog/qwen4)

2026-12-04 08:00:00



### [Molmo-3：为开放式视觉语言模型带来-3D-理解与定位能力](https://huggingface.co/blog/allenai/molmo3)

2026-12-03 23:55:32



### [MiniMax-M4:-算力约束下的智能前沿](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247489362&idx=1&sn=631f205d2cdcb7c638d7613beb171e83)

2026-12-03 23:25:00



### [DR-Tulu-2：通过模拟学会研究、实力超越其-30-倍规模模型的-4B-开源深度研究智能体](https://dev.to/paullovelace/dr-tulu-2-a-4b-open-deep-research-agent-that-learned-to-research-in-simulation-and-beat-models-43il)

2026-12-03 01:41:32



### [推出-MolmoWeb-2：通过强化学习推进开放式视觉网页智能体](https://huggingface.co/blog/allenai/molmoweb2)

2026-12-02 23:59:23



### [EVA-Bench-扩展至多语言：英语评分无法告诉你的事](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)

2026-12-02 23:06:47



### [Kimi-与-16-家互联网企业的-Agent-落地观察：写给-AI-转型期的企业](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247488040&idx=1&sn=f2b80cb28081988535b66f7aa5360ae0)

2026-12-02 18:00:00



### [CellGemma：预测细胞响应，助力加速癌症研究](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)

2026-12-02 01:01:10



### [推出-DR-Tulu-2：在多样化模拟环境中训练的开放式深度研究智能体](https://huggingface.co/blog/allenai/dr-tulu2)

2026-12-01 23:56:55



### [通过配置进行-Harness-工程：VAKRA-给-CUGA-带来的启示](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)

2026-12-01 23:50:26



### [投-500-万美元换-1000-万-ARR，联创却说“工具产品绝对不赚钱”?](https://mp.weixin.qq.com/s?__biz=MzU5Mjg5MjQ5Ng==&mid=2247523492&idx=2&sn=c9da3ed1d30421eb7ccd1ec0ffa66c72)

2026-12-01 20:34:00



### [HyBioBench-发布：面向真实生命科学研究的智能体评测基准](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499173&idx=1&sn=e5da207dace717f1419b34eb7eea7e0d)

2026-12-01 17:34:00



### [“大多数在岗机器人都是负资产！”从美国终身副教授到具身创业者，张巍直面三大终极拷问](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669886&idx=1&sn=dd4dcf74049f06fb78dece2be05a037d)

2026-12-01 17:30:00



### [Hugging-Face-开源现状：2026-年秋季](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

2026-12-01 06:27:49



### [发现并修复服务器固件中一个存在-18-年的漏洞](https://www.anthropic.com/research/server-firmware-vulnerability)

2026-12-01 00:23:25



### [在-Qwen-的半年研究:走向模型原生的视觉-Token-压缩](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247521711&idx=1&sn=771ed6a2dfadc4de5ffa948dc8ce48fc)

2026-12-01 00:00:00



### [AutoFA：迈向有针对性的-AI-改进](https://huggingface.co/blog/nvidia/autofa)

2026-11-30 21:56:10



### [从音频创作走向专业生产｜Seed-Audio-1.5-正式发布](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494880&idx=1&sn=122dbb1505df4bcdbdfc6aae371c3982)

2026-11-30 20:33:00



### [代码驱动的-AI-插画比专用图像模型生成的图片更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

2026-11-29 01:45:40



### [MiniMax-Research：重新思考软件保护的新范式](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247489332&idx=1&sn=e12ee76871439190e92ae2a7232ba809)

2026-11-28 20:52:00



### [Manus-联创张涛北大复盘：为何-Agent-时代免费补贴必死？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669822&idx=1&sn=016076ac10a9a95b30ab500a364354ab)

2026-11-28 13:21:00



### [DeepSeek-同一天更新四个底层库：读-DeepGEMM-的一万行改动](https://mp.weixin.qq.com/s?__biz=MzA4MjY4NTk0NQ==&mid=2247532957&idx=1&sn=71e9ffe7c7df2011b8b2a7696930fb84)

2026-11-27 18:50:00



### [Clay-如何构建-GTM-智能体-—-Jeff-Barg，AI-负责人-—-Latent-Space](https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/)

2026-11-27 07:02:48



### [Clay-如何构建-GTM-智能体——Clay-AI-负责人-Jeff-Barg-—-Latent-Space](https://latent.space/p/how_clay_builds_gtm_agents_jeff_barg_head_of_ai/)

2026-11-27 06:44:44



### [让-Hy4-flash-吐字提速-4.2-倍，混元-DFly2-开源](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499116&idx=1&sn=5e8af49c48d4b3c1d7e06b98d6114160)

2026-11-26 14:33:00



### [用-Mass-Spec-Skills-为-Antigravity-识别分子](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)

2026-11-26 01:02:03



### [Hy4-flash-本地部署：让大模型跑在个人设备上](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499086&idx=1&sn=2621d76c5d058dc9b5b0236f602c4895)

2026-11-25 14:42:00



### [继黎曼猜想后，Claude-给出-VP≠VNP-证明！通过-Lean-4-形式化验证](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651075852&idx=2&sn=b43990c90fd68a8fbf4fbe9d6d16f15b)

2026-11-24 11:05:00



### [GLM-5.4：瞄向泛-Coding，首个-Loop-Transformer-带来的惊喜](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247494345&idx=1&sn=0ea26a769f134fefec42e33d59558c73)

2026-11-23 17:42:00



### [大模型开始「自己改写自己」了：不用训练，越改越强](https://mp.weixin.qq.com/s?__biz=MzIwMTc4ODE0Mw==&mid=2247724047&idx=1&sn=0f7d52679594b122f1f23b720546bde7)

2026-11-22 20:05:00



### [应对对抗性蒸馏](https://openai.com/index/combatting-adversarial-distillation)

2026-11-20 18:00:00



### [直播观察（三）：谁在直播间当榜一大哥，他们为什么掏钱？](https://yage.ai/live-streaming-3.html)

2026-11-20 15:00:00



### [Hy4-正式版开源：多模态-MoE，770B-激活-49B，首次新增视觉能力！](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515963&idx=1&sn=d82e7d4f23e0719fbd137e2072eec688)

2026-11-20 13:10:00



### [将-Linear-的-GTM-扩展至-$100M-ARR——Cristina-Cordova，COO——Latent-Space](https://latent.space/p/linear-scaling/)

2026-11-20 07:58:21



### [驯服临床幻觉：我们如何借助-AWS-Bedrock-和向量消歧，将患者口语表达映射到-350，000+-个-SNOMED-CT-概念](https://dev.to/saif_urrahman/taming-clinical-hallucinations-how-we-mapped-colloquial-patient-slang-to-350000-snomed-ct-22pk)

2026-11-19 10:09:00



### [构建-Sashiko：智能体代码审查系统的经验](https://cloud.google.com/blog/products/application-development/lessons-from-building-sashiko-an-agentic-code-review-system/)

2026-11-19 08:00:00



### [Gemini-4-Neon-正式发布](https://deepmind.google/blog/introducing-gemini-4-neon/)

2026-11-19 05:36:35



### [研究加速：参差不齐的前沿](https://openai.com/index/research-acceleration-jagged-frontier)

2026-11-18 16:00:00



### [管理前沿-AI-风险：从训练到部署](https://openai.com/index/managing-frontier-ai-risk)

2026-11-18 14:00:00



### [DeepSeek-发布全家桶应用-API](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485910&idx=1&sn=529f50ba3b37e39319dad1faf7a122cf)

2026-11-13 22:19:00



### [llama.cpp-v1.0.0：为本地-AI-生态系统奠定更坚实的基础](https://huggingface.co/blog/ggml-org/llama-cpp-v1)

2026-11-13 22:05:22



### [【年终复盘②】RSI-可能是-NeoLab-的机会、Personal-Agent-真的有用、创业要造灭火器还是砖头？｜对话谷雨：AI-带给我的-10-个-Aha-Moments](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113115&idx=1&sn=5d0928c72b758bccea81eb26e1d7146e)

2026-11-13 12:57:00



### [Gemini-4-Hydrogen-正式发布](https://deepmind.google/blog/introducing-gemini-4-hydrogen/)

2026-11-13 02:00:34



### [在-Amazon-SageMaker-HyperPod-上检测并恢复静默数据损坏-|-Amazon-Web-Services](https://aws.amazon.com/blogs/machine-learning/detecting-and-recovering-from-silent-data-corruption-on-amazon-sagemaker-hyperpod/)

2026-11-12 07:30:03



### [AlphaGenome-2：预测-DNA-如何塑造细胞与疾病](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/)

2026-11-11 23:00:15



### [连干-229-轮没人管，Qwen4-Max-预览版成事了吗？](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492852&idx=1&sn=cf0c21368250f843a45a3ab7f453bc37)

2026-11-11 19:01:00



### [Gemini-4-Carbon-现已推出](https://deepmind.google/blog/gemini-4-carbon-is-now-available/)

2026-11-11 00:01:38



### [用-Claude-定位神秘的蜂鸣声来源](https://simonwillison.net/2026/Nov/9/mysterious-beeps/)

2026-11-10 07:57:21



### [100+-个客户共用一个语义模型，构建时间缩短-70%](https://towardsdatascience.com/how-to-report-for-100-clients-with-one-semantic-model/)

2026-11-06 00:30:00



### [GPT-6-Cyber：推动对齐型网络安全智能体的能力前沿](https://openai.com/index/introducing-gpt-6-cyber)

2026-11-05 17:00:00



### [上限让人尝鲜，可靠让人常用：千问蒋冠军谈-Personal-Agent](https://mp.weixin.qq.com/s?__biz=MzE5OTE3NTEyMA==&mid=2247486234&idx=1&sn=072d28546476bf8ca87e1d6e70ed2495)

2026-11-05 14:04:00



### [年终复盘：AI-带给我的-10-个-Aha-Moments｜庄明浩：RSI-来了、AI-的奇观与粗糙、巨头夹缝中的创业机会](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112837&idx=1&sn=965bd2dcc3ca5467af86c0f1ff02bb1b)

2026-11-03 15:05:00



### [Hyra-2.0-发布：为模型研发打造可复用工具](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247498763&idx=1&sn=279f8fb4e43a987fdc0aa2af0b0f7958)

2026-11-02 18:06:00



### [Next-Concept-Modeling：快速、并行的由粗到细文本生成](https://hazyresearch.stanford.edu/blog/2026-10-12-ncm)

2026-10-31 14:31:05



### [HiRO-ACEv2：以极低成本实现-3-公里分辨率的极端天气模拟](https://huggingface.co/blog/allenai/hiro-acev2)

2026-10-15 00:12:42



### [苹果-LensVLM：长上下文压缩成图片，模型边看边「放大」](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651062756&idx=3&sn=7b77525c43945b4e5a775f0d78cb4cbd)

2026-10-14 16:01:00



### [Natura-1-发布：从百万小时人类经验中学会零样本泛化与灵巧操作](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651062756&idx=1&sn=fa2d7404984d41c4d2e1e61c8caa24af)

2026-10-14 16:01:00



### [Anthropic-的源代码控制系统重构](https://simonwillison.net/2026/Oct/13/redesigning-source-control-at-anthropic/)

2026-10-14 07:00:06



### [Dyna-2：具备小时级自主能力的通用物理智能体——Jason-Ma，Dyna-Robotics](https://www.latent.space/p/dyna)

2026-10-14 06:25:55



### [Gemini-4-Argon：为解决棘手难题而生](https://deepmind.google/blog/introducing-gemini-4-argon/)

2026-10-14 00:21:57



### [Anthropic-的源码控制系统重设计](https://www.anthropic.com/engineering/redesigning-source-control)

2026-10-14 00:12:15



### [Orca-Security-使用-Amazon-Bedrock-实现自然语言安全查询](https://aws.amazon.com/blogs/machine-learning/natural-language-security-queries-at-orca-security-using-amazon-bedrock/)

2026-10-14 00:03:31



### [ShipStation-Global-如何利用-Amazon-Bedrock-AgentCore-构建-AI-IT-帮助台-|-Amazon-Web-Services](https://aws.amazon.com/blogs/machine-learning/how-shipstation-global-built-an-ai-it-help-desk-on-amazon-bedrock-agentcore/)

2026-10-13 23:54:49



### [为-IBM-Spyre-加速器扩展-Inductor](https://pytorch.org/blog/extending-inductor-for-the-ibm-spyre-accelerator/)

2026-10-13 22:04:23



### [生成的世界也能交互！牛津大学&amp;莫纳什大学&amp;布里斯托大学等团队提出交互式视频世界模型-Oneira](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651062445&idx=3&sn=c93fe78ae034dea794c3760e35192930)

2026-10-13 12:00:00



### [我将-4-款模型的推理档位调至「高」：只解决了一个问题，却为所有消耗买了单](https://dev.to/abeera_lodhi/i-turned-the-reasoning-dial-to-high-on-4-models-it-fixed-one-thing-and-billed-me-for-everything-41o5)

2026-10-11 19:54:46



### [AI-无限，人生有限｜对谈-KK、山音：一线-AI-创作者](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112376&idx=1&sn=313fb7cb6967519072ecf9455fc7a637)

2026-10-11 09:58:00



### [为何-AlphaFold-并未解决蛋白质折叠问题——Pushmeet-Kohli，Google-DeepMind-&amp;-Sal-Candido，Biohub](https://www.latent.space/p/biohub-deepmind)

2026-10-10 08:31:26



### [GPU-集群的有效调度](https://huggingface.co/blog/allenai/impactful-scheduling)

2026-10-09 23:20:29



### [利用-Claude-Science-绘制首张完整的紫外光波段全天星图](https://www.anthropic.com/research/the-missing-map-of-the-sky)

2026-10-09 04:59:00



### [微调-0.8B-模型战胜托管-LLM-的单一任务](https://dev.to/abhash_chakraborty/fine-tuning-a-08b-model-to-beat-hosted-llms-at-one-job-4ajl)

2026-10-06 00:21:58



### [GPT-6-系列模型使用指南](https://openai.com/index/practical-guide-building-gpt-6)

2026-10-03 00:15:00



### [由内而外的-AI：Airbnb-的幕后重构与客端体验](https://www.latent.space/p/airbnb)

2026-10-02 22:04:49



### [使用-Helion-构建高性能且可移植的-vLLM-线性后端](https://pytorch.org/blog/building-a-high-performance-and-portable-vllm-linear-backend-with-helion/)

2026-10-02 20:57:16



### [Pi-1.0：为何接纳-MCP，又推出-Pi-Durable？](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492712&idx=1&sn=685aff648a78ca50938a1928930c29d4)

2026-10-02 14:45:00



### [Claude-时代的科学](https://www.anthropic.com/research/claude-shaped-science)

2026-10-02 02:50:14



### [永恒的互补品](https://openai.com/index/the-eternal-complement)

2026-10-02 01:00:00



### [Introducing-Olmo-core-3:-为大规模-MoE-设计的开放、可扩展训练基础设施](https://huggingface.co/blog/allenai/olmocore3)

2026-10-01 23:01:43



### [Gemini-4-Argon：我们-frontiers-智能时代的下一章](https://deepmind.google/blog/gemini-4-argon-our-next-era-of-frontier-intelligence/)

2026-10-01 04:04:03



### [我们能预测机器人将从事的工作吗？](https://www.anthropic.com/research/what-work-can-robots-do)

2026-10-01 00:04:26



### [SynthID-Bio：合成生物学的水印方法](https://deepmind.google/blog/introducing-synthid-bio/)

2026-09-30 23:14:49



### [帮大家总结了一下凌晨的-OpenAI-2026-开发者大会。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647686841&idx=1&sn=630c0dc22de47c9c2f58bd5253a91a9a)

2026-09-30 05:47:00



### [DeepSeek-Harness-桌面端：现在，开箱即用。](https://mp.weixin.qq.com/s?__biz=MzY4NzM3MTkxOQ==&mid=2247483805&idx=1&sn=b4fbd172f68ae56c5e201b9186b1e8a5)

2026-09-29 20:04:00



### [一个分镜跑-1000-张图：当技术免费，审美成了唯一的硬通货](https://mp.weixin.qq.com/s?__biz=MzU5Mjg5MjQ5Ng==&mid=2247522940&idx=2&sn=87b19b0dc3bd770f8afc0d21b44255fc)

2026-09-29 16:18:00



### [Manus-回来了！更新-2.0-并发布全天候智能体-Cue](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651060477&idx=2&sn=ee9eb2ee3287c13bba78bf08f5d42a29)

2026-09-29 11:56:00



### [Claude-Code-的下一个时代——Thariq-Shihipar，Anthropic](https://www.latent.space/p/thariq)

2026-09-29 09:48:18



### [OpenRouter：从种子轮到-Stripe-——-对话-OpenRouter-的-Alex-Atallah-与-AMP-的-Anjney-Midha](https://www.latent.space/p/openrouter)

2026-09-26 07:14:41



### [Runway-的-WorldPrompt-与实时世界的工程化](https://www.latent.space/p/runway)

2026-09-25 09:30:57



### [团队分享提升-Agent-Harness-Token-效率的提示词-·-AIHOT](https://aihot.news/items/cmuek0q2c05foroynclaijp3z)

2026-09-24 04:12:00



### [AI-原生创作栈：图像、语音与多智能体工作流如何组合](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491079&idx=1&sn=3ebbb6b6a765ac2ff52a56eb5897c72c)

2026-09-23 15:33:00



### [与-Epoch-AI-的-JS-Denain-一起-辩论-RSI-、-美国-中国差距-与-波动性](https://www.interconnects.ai/p/debating-rsi-the-us-china-gap-and)

2026-09-22 21:37:45



### [Jev-不是小型-LLM：系统一模型技术指南](https://dev.to/stalwartcoder/jev-is-not-a-small-llm-a-technical-guide-to-system-one-models-25m2)

2026-09-22 21:27:24



### [机器人-/-物理-Agent-Harness-综合分析与对比：从「更强的模型」到「更好的系统」](https://mp.weixin.qq.com/s?__biz=MzI4OTA3NjQxNA==&mid=2247489860&idx=1&sn=df5cc4476132ee812051f40c7ecf3150)

2026-09-22 20:25:00



### [Jev：面向生产环境的-System-One-模型，而非上帝——对话-TypeSafe-AI-CEO-Diogo-Almeida](https://www.latent.space/p/jev)

2026-09-22 06:13:49



### [像物理学家一样剪枝-LLM：将模块移除视为伊辛优化问题](https://huggingface.co/blog/MultiverseComputingCAI/pruning-llms-like-a-physicist-block-removal-as-an)

2026-09-21 21:44:34



### [通过要求智能体加速代码，写出比最先进库更快的-Rust-代码](https://minimaxir.com/2026/09/agentic-iteration/)

2026-09-21 17:30:00



### [10-个人加一套-AI-软件，做出-100-个人的增长：AI-时代企业服务的算账逻辑](https://mp.weixin.qq.com/s?__biz=MzU5Mjg5MjQ5Ng==&mid=2247522808&idx=1&sn=1d808b15edf5c131b65fdfd01b5e63a5)

2026-09-21 16:00:00



### [YC-最新判断：Harness-比模型更重要](https://mp.weixin.qq.com/s?__biz=MzkyNTY1MjE2OA==&mid=2247494462&idx=1&sn=adf8c2849a4f781079ec81286e9d9fef)

2026-09-20 19:00:00



### [Jev-能成为更好的智能体评估器吗？](https://www.langchain.com/blog/jev-agent-evals-langsmith)

2026-09-20 08:00:00



### [AI-写代码飞快，为何交付没有变快？小红书-Muse-的-Agentic-架构实践](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247667384&idx=2&sn=4da10732f109d6188826136e62126d21)

2026-09-19 13:30:00



### [于是转身向具身走去｜对话王家伟：深朴智能-00-后首席科学家](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111995&idx=1&sn=6ecd657a0c1bd4133b465018aac0f5ea)

2026-09-18 10:24:00



### [介绍-Gemini-3.8-Live-和-3.8-Live-Extended-Thinking](https://deepmind.google/blog/introducing-gemini-3-8-live-and-3-8-live-extended-thinking/)

2026-09-16 01:21:52



### [为什么你应该为-AI-研究工作-—-Recursive-的-Richard-Socher](https://www.latent.space/p/recursive)

2026-09-15 00:04:16



### [10-个问答，深入分歧之下的具身机器人](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111818&idx=1&sn=1fa325e9d73eb410c18cddaf4e176f4b)

2026-09-14 08:45:00



### [你的-AI-采用提升是选择效应](https://towardsdatascience.com/your-ai-adoption-lift-is-a-selection-effect/)

2026-09-13 20:00:02



### [快速扩展在线存储以服务超过-10-亿-ChatGPT-用户](https://openai.com/index/scaling-storage-one-billion-users-part-one)

2026-09-11 18:00:00



### [DeepSeek-V4.1-Flash-技术报告深度解读：长程-Agent-如何重新分配预算](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650454187&idx=1&sn=73df03e5b3d9389d62f86ef859dd7c42)

2026-09-10 17:33:00



### [DeepSeek-V4.1-Flash：更强、更快、更普惠](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485817&idx=1&sn=627dd80114901f3fd8717e2c13feaf6a)

2026-09-10 13:44:00



### [推出-ChatGPT-Images-2.5](https://openai.com/index/introducing-chatgpt-images-2-5)

2026-09-08 19:30:00



### [Milvus-HNSW-量化索引选型指南：从-SQ、PQ、PRQ-到-Refine-实测](https://mp.weixin.qq.com/s?__biz=MzUzMDI5OTA5NQ==&mid=2247513657&idx=1&sn=988996100bb006008540b1c5880c4d87)

2026-09-08 18:32:00



### [关于-Navier–Stokes-千年难题](https://openai.com/index/navier-stokes-solution)

2026-09-08 18:00:00



### [面壁智能开源-MiniCPM5-2B：AA-榜单全球-4B-以下第一，初具端侧通用-Agent-能力](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247512955&idx=1&sn=f0254c373f933ac3b4f72da675762f1c)

2026-09-08 16:57:00



### [异类心智](https://openai.com/index/an-alien-mind)

2026-09-06 17:00:00



### [研究加速：OpenAI-内部视角](https://openai.com/index/research-acceleration-view-inside-openai)

2026-09-06 16:00:00



### [OpenAI-GPT-6-Astra-实测：一句话，造出一栋可以走进去的房子](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111449&idx=1&sn=9555ea7535d35c4ddbbe47eec4a7f758)

2026-09-06 09:50:00



### [Physical-Intelligence-联创-Chelsea-Finn：物理-AI-已经走到自己的-GPT-时刻](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111344&idx=1&sn=3a45b99fdcae037944d29e13af398835)

2026-09-04 17:00:00



### [对卷卷的-3-小时访谈：从抖音到-AI-3D、创业的过山车、成为制造业-OS-的野心、基础模型不会吞噬一切！](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111315&idx=1&sn=7430e8e2a5e2db621fd56ae84529c7d7)

2026-09-03 17:39:00



### [大模型开网店，谁是经营高手？E-Commerce-Bench-开源揭秘](https://mp.weixin.qq.com/s?__biz=Mzk0ODg4NDI5NA==&mid=2247490168&idx=1&sn=2dcf2b5c2a3014c82e08882361d64221)

2026-09-03 17:06:00



### [介绍-Gemini-3.8-Flash-与-3.8-Flash-Cyber](https://deepmind.google/blog/introducing-gemini-3-8-flash-and-38-flash-cyber/)

2026-09-03 00:16:23



### [介绍基于-Gemini-的智能体视频理解](https://deepmind.google/blog/introducing-agentic-video-in-gemini/)

2026-09-02 01:00:12



### [通往-Astra：关键能力与前沿保障](https://openai.com/index/path-to-astra)

2026-09-01 21:00:00



### [RAG-中的噪声文本：拼写错误、OCR-和经典拼写检查的局限](https://towardsdatascience.com/noisy-text-in-rag-typos-ocr-and-the-gap-classical-spell-check-leaves/)

2026-08-30 21:00:02



### [开创全球首个双盲-AI-评估](https://deepmind.google/blog/piloting-the-worlds-first-double-blind-ai-evaluations/)

2026-08-27 20:59:16



### [更好的答案，更广阔的思考：学生从-ChatGPT-和批判性思维训练中获得什么](https://openai.com/index/what-students-gain-from-chatgpt-critical-thinking-training)

2026-08-27 17:00:00



### [赋能关于人类如何使用-Claude-的独立研究](https://www.anthropic.com/research/enabling-independent-research)

2026-08-27 02:00:00



### [SaaS-的未来是智能体可用的应用](https://www.latent.space/p/lovable-future-of-saas)

2026-08-27 00:16:25



### [Jalapeño-首次结果展示-AI-推理领域领先的速度与效率](https://openai.com/index/jalapeno-first-results)

2026-08-25 15:00:00



### [吴恩达来信：AI-工程技能图谱详解——构建和部署-AI-应用](https://mp.weixin.qq.com/s?__biz=MzIxNzI0ODE4Nw==&mid=2247498786&idx=1&sn=9b051f71952a42e91973e7e1e92a24ec)

2026-08-24 12:45:00



### [全球首次！机器人迎战网球运动员，极限救球，摔倒光速弹起](https://www.qbitai.com/2026/08/478093.html)

2026-08-23 17:45:27



### [V4-Flash-Vision-Exp-上线，开启多模态-API-服务](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485794&idx=1&sn=5332df30422e6637142321315b42ac26)

2026-08-21 17:12:00



### [GitHub---Chong169/a-constitution-for-one:-个人-AI-代理舰队七个月书面宪法治理，零事故](https://github.com/Chong169/a-constitution-for-one)

2026-08-20 00:49:38



### [设计一种持久化的知识层，拒绝随意猜测](https://towardsdatascience.com/designing-a-persistent-knowledge-layer-that-refuses-to-guess/)

2026-08-16 23:00:00



### [Multi-Agent-的新趋势：从-Agent-Team-到-Agent-Swarm](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247518293&idx=1&sn=dc3d001cf756fd83a7cdf2fbdf177582)

2026-08-15 00:00:00



### [GLM-5.3：前沿编程能力与涌现的网络安全能力](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247494084&idx=1&sn=a2e5cd9a534a4825feb3633ea1b6d492)

2026-08-14 13:31:00



### [DeepSeek-Harness-开发者预览版：一切皆插件](https://mp.weixin.qq.com/s?__biz=MzY4NzM3MTkxOQ==&mid=2247483698&idx=1&sn=b7c8d125ac4fdfad1c4a5daedc73bcb8)

2026-08-13 20:57:00



### [多智能体系统的模式与问题](https://www.anthropic.com/research/multiagent-systems)

2026-08-13 09:08:37



### [NVIDIA-Nemotron-3.5-Lightning-为长期运行的智能体提供快速、精准的专用任务执行](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-lightning-delivers-fast-accurate-specialized-task-execution-for-long-running-agents/)

2026-08-12 02:46:00



### [考虑使用-ACE？我们可以用更少的-Token-实现同样的效果](https://huggingface.co/blog/ibm-research/altk-evolve-sldd)

2026-08-11 21:37:10



### [让知识蒸馏成本足够低，可实现规模化运行](https://huggingface.co/blog/MultiverseComputingCAI/efficient-knowledge-distillation)

2026-08-10 18:19:13



### [随着网络防御窗口收窄，扩大-Daybreak-项目](https://openai.com/index/expanding-daybreak-as-the-cyber-defense-window-narrows)

2026-08-10 18:00:00



### [一晚两场，H3-技术团队和全球开发者聊了什么？](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488992&idx=1&sn=0c19bfd1d07dd387e40dbbba5de06ea3)

2026-08-08 12:21:00



### [从-Kimi-K3-技术报告看前沿模型是如何炼成的](https://towardsdatascience.com/how-a-frontier-model-gets-built-read-from-the-kimi-k3-report/)

2026-08-06 00:30:00



### [涉及-OpenAI-模型的第三方网络安全评估](https://openai.com/index/third-party-cyber-evaluations-involving-openai-models)

2026-08-05 03:00:00



### [推理工程大师课-—-Philip-Kiely-与-Ali-Taha，Baseten](https://www.latent.space/p/inference-eng)

2026-08-04 05:44:03



### [Qwen3.8-Max：编程与办公，全面跃升](https://mp.weixin.qq.com/s?__biz=Mzk0ODg4NDI5NA==&mid=2247489871&idx=1&sn=bb0230aa69fa1f90e26149ae3c008093)

2026-08-03 11:02:00



### [构建语音控制的-AI-智能体](https://www.kdnuggets.com/building-voice-controlled-ai-agents)

2026-07-31 22:00:06



### [一镜成片，随心参考｜Seedance-2.5-正式发布](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494218&idx=1&sn=97f04a7a0200a366db2aeb1f4b38b3ae)

2026-07-31 12:47:00



### [Gemini-Robotics-ER-2-发布](https://deepmind.google/blog/gemini-robotics-er-2-powering-robotics-with-video-understanding-task-orchestration-and-multi-robot-collaboration/)

2026-07-30 23:00:35



### [Gemini-Robotics-2-为机器人带来全身智能](https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/)

2026-07-30 22:59:54



### [以-GPT-5.6-推进性价比边界](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6)

2026-07-30 18:00:00



### [智能体-AI-时代的科学计算](https://openai.com/index/scientific-computing-agentic-ai)

2026-07-29 01:00:00



### [Codex-从-0-到-1000-万用户：构建-ChatGPT-Work-—-与-OpenAI-的-Akshay-Nathan-对话](https://www.latent.space/p/chatgpt-work)

2026-07-28 23:26:30



### [Agent-开发指南：技术太多，该怎么学？](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492366&idx=1&sn=260b5fac24951a19de106ab89c5cec31)

2026-07-28 19:00:00



### [Kimi-K3-重新绘制开放前沿，-Muse-Spark-1.1-以低价击败竞争对手，-Cloudflare-采取措施阻止爬虫](https://www.deeplearning.ai/the-batch/issue-363)

2026-07-24 15:00:37



### [AI-#178：通用智能的警钟-—-LessWrong](https://www.lesswrong.com/posts/BK7E4jHNMykpnt796/ai-178-a-fire-alarm-for-general-intelligence)

2026-07-23 21:21:08



### [编程心得：Vibe-上百亿-Token-后，我收获了什么?](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492307&idx=1&sn=e9fb1f4fae460a121e6097f5726603d5)

2026-07-23 15:25:00



### [Gemini-3.6-Flash、3.5-Flash-Lite-和-3.5-Flash-Cyber-正式发布](https://deepmind.google/blog/introducing-gemini-36-flash-35-flash-lite-and-35-flash-cyber/)

2026-07-21 23:15:58



### [与-Claude-Code-团队的-Cat-和-Thariq-的炉边谈话](https://simonwillison.net/2026/Jul/21/cat-and-thariq/#atom-everything)

2026-07-21 20:54:02



### [长时程模型时代的安全与对齐](https://openai.com/index/safety-alignment-long-horizon-models)

2026-07-20 18:00:00



### [从“能说话”到“会表达”：Qwen-Audio-3.0-TTS-发布](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247501821&idx=1&sn=48ad8d176a6373940bf5c60b2cbb6b7a)

2026-07-20 16:54:00



### [从“会说”走向“会创作”｜Seed-Audio-1.0-音频创作模型发布](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247494117&idx=1&sn=479ffb4e9fc90fa66d5bf531a84376a7)

2026-07-20 11:57:00



### [AI-Overviews-让谷歌陷入麻烦，GPT-Live-将推理置于后台，如何判断你的模型是否具有操控性](https://www.deeplearning.ai/the-batch/issue-362)

2026-07-17 15:00:35



### [Kimi-K3：智能的新前沿](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247488658&idx=1&sn=a4fd7ead31c1b49357b29535c0dea4fe)

2026-07-17 01:02:00



### [NVIDIA-Nemotron-3-Embed-在-RTEB-上排名第一，推动智能体检索发展](https://huggingface.co/blog/nvidia/nemotron-3-embed-wins-rteb)

2026-07-17 00:01:21



### [模型路由看似简单，实则不然。](https://huggingface.co/blog/ibm-research/model-routing-is-simple-until-it-isnt)

2026-07-16 01:30:56



### [从构建-Shippy-中学到的智能体构建经验](https://huggingface.co/blog/allenai/shippy-tech-blog)

2026-07-16 01:29:41



### [GPT-Red：解锁自我改进以增强鲁棒性](https://openai.com/index/unlocking-self-improvement-gpt-red)

2026-07-15 18:00:00



### [机器学习研究中有多少是围绕-AI-安全的，具体内容是什么，谁在做？——-LessWrong](https://www.lesswrong.com/posts/hcq4ZDoijSjy3Wrba/how-much-of-ml-research-is-about-ai-safety-what-is-it-about)

2026-07-15 10:57:42



### [极致量化，近三千亿参数-Hy3-单卡即可部署](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247498028&idx=1&sn=9b6f4f0d9eff9d2a6925f3860eb63665)

2026-07-14 16:56:00



### [Claude-的价值观如何随模型和语言变化](https://www.anthropic.com/research/claude-values-models-languages)

2026-07-14 01:08:00



### [训推全开源：HyOCR-1.5-让端到端-OCR-大模型跑得更快、看得更准、功能更全](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247498015&idx=1&sn=aa97c2dd942e4c50d2553cf922bc61bd)

2026-07-13 19:13:00



### [使用-Amazon-Bedrock-AgentCore-Gateway-为多租户代理实现代表令牌交换-|-Amazon-Web-Services](https://aws.amazon.com/blogs/machine-learning/implement-on-behalf-of-token-exchange-for-multi-tenant-agents-with-amazon-bedrock-agentcore-gateway/)

2026-07-13 17:27:40



### [2000-万人花-200-美元/年陪一个-AI-聊天：这不是疯了，是怕孤单](https://mp.weixin.qq.com/s?__biz=MzU5Mjg5MjQ5Ng==&mid=2247521998&idx=2&sn=efa688172d332a418713690048965018)

2026-07-10 17:00:00



### [AI-时代，一个人要怎么做才能不被变成工具](https://mp.weixin.qq.com/s?__biz=MzU5Mjg5MjQ5Ng==&mid=2247521998&idx=1&sn=124176be0170df2e88896e6669a82b5b)

2026-07-10 17:00:00



### [从模型到-Harness：WorkBuddy-如何把-Agent-做成可用产品](https://mp.weixin.qq.com/s?__biz=MzYzODgxODMzNQ==&mid=2247489478&idx=1&sn=d3e025d2b32eb8b5b79519df735ac9d2)

2026-07-10 12:05:00



### [全新-GPT-5.6-系列：Luna、Terra、Sol](https://simonwillison.net/2026/Jul/9/gpt-5-6/#atom-everything)

2026-07-10 03:46:38



### [GPT-5.6：随你的雄心壮志扩展的前沿智能](https://openai.com/index/gpt-5-6)

2026-07-09 18:00:00



### [ChatGPT-现在是你最具雄心工作的合作伙伴](https://openai.com/index/chatgpt-for-your-most-ambitious-work)

2026-07-09 18:00:00



### [TS-7：AI-生成式代码的拐点](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492258&idx=1&sn=c60d0392b9dd7bf475d4a4882849f148)

2026-07-09 15:57:00



### [智能体的数据之道](https://huggingface.co/blog/nvidia/open-data-for-agents)

2026-07-09 01:16:05



### [sqlite-utils-4.0-发布，引入数据库模式迁移功能](https://simonwillison.net/2026/Jul/7/sqlite-utils-4/#atom-everything)

2026-07-08 03:32:57



### [EdgeBench：衡量真实世界环境学习，发现新-Scaling-Law](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247493765&idx=1&sn=c949ca4147a445fc55a31005784f1d05)

2026-07-07 11:41:00



### [语言模型中的全局工作空间](https://www.anthropic.com/research/global-workspace)

2026-07-06 22:12:00



### [腾讯混元-Hy3-发布：Agent-能力和产品体验跃升](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247497981&idx=1&sn=9d5226192f9a29ec5f0c6796fa34ac4f)

2026-07-06 15:11:00



### [停止从-RAG-返回文本：防止幻觉的类型化答案合约](https://towardsdatascience.com/stop-returning-text-from-rag-the-typed-answer-contract-that-prevents-hallucination/)

2026-07-04 21:00:00



### [专访美图-CEO-吴欣鸿：做-AI-产品，是一场难以提前策划的游戏](https://mp.weixin.qq.com/s?__biz=MzkwMDQ2NDU2Nw==&mid=2247517102&idx=1&sn=5915f95569ec1e9da6ddd3fe2e41d6ef)

2026-07-01 18:00:00



### [SkillOpt-将-AI-智能体技能转化为可训练资产](https://www.microsoft.com/en-us/research/blog/skillopt-agent-skills-as-trainable-parameters/)

2026-07-01 00:50:04



### [开始使用-Nano-Banana-2-Lite-和-Gemini-Omni-Flash-进行构建](https://deepmind.google/blog/start-building-with-nano-banana-2-lite-and-gemini-omni-flash/)

2026-07-01 00:19:32



### [最新！万字综述-Prompt-到-Loop-进化](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247723822&idx=1&sn=d9e451fdb3b3519432c88d0ac4909b7e)

2026-06-28 22:09:00



### [GPT-5.6-Sol-前瞻：下一代模型预览](https://openai.com/index/previewing-gpt-5-6-sol)

2026-06-26 18:00:00



### [新一代学习-AI，苹果端侧模型配方，GLM-5.2-攻克开放性问题](https://www.deeplearning.ai/the-batch/issue-359)

2026-06-26 15:00:18



### [OpenAI-与-Broadcom-发布针对-LLM-优化的推理芯片](https://openai.com/index/openai-broadcom-jalapeno-inference-chip)

2026-06-24 14:00:00



### [智能体身份：适用于自主、团队级-AI-的新型访问模型-|-Claude](https://claude.com/blog/agent-identity-access-model)

2026-06-24 00:00:00



### [Daybreak：保护全球每一家组织的安全工具](https://openai.com/index/daybreak-securing-the-world)

2026-06-22 18:00:00



### [测试神话与寓言，超越-SWE-bench，Nvidia-的开放竞争者](https://www.deeplearning.ai/the-batch/issue-358)

2026-06-19 15:00:21



### [GLM-5.2-上线并开源：专注-Coding-与长程任务](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247493980&idx=1&sn=995ae194e71d723b6110fb8c621e618c)

2026-06-17 09:11:00



### [AI-智能体工具设计：有效与无效的模式---MachineLearningMastery.com](https://machinelearningmastery.com/ai-agent-tool-design-what-works-and-what-doesnt/)

2026-06-15 20:51:23



### [Kimi-K2.7-Code-编程模型已上线-Kimi-Code、API-开放平台](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247488546&idx=1&sn=93d0057b04afc0c85495c6fd9a3b8516)

2026-06-12 18:25:00



### [神话催生寓言，Cursor-的-Composer-2.5，智能体构建智能体](https://www.deeplearning.ai/the-batch/issue-357)

2026-06-12 15:00:49



### [为什么-AI-还没有取代软件工程师，而且也不会](https://www.normaltech.ai/p/why-ai-hasnt-replaced-software-engineers)

2026-06-11 10:29:51



### [语音智能体能否处理双语客户？前沿-ASR-在语码转换语音上的基准测试](https://huggingface.co/blog/ServiceNow-AI/code-switching)

2026-06-10 03:38:28



### [多媒体积木块](https://huggingface.co/blog/mishig/spaces-agents-md)

2026-06-09 18:51:05



### [只给一份文档，Qwen3.7-Max-从-0-交付双端应用](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247501453&idx=1&sn=ba96a013175e2587878e1b2e00c9ab73)

2026-06-09 17:28:00



### [梦境：更强大的记忆，让-ChatGPT-更贴心](https://openai.com/index/chatgpt-memory-dreaming)

2026-06-04 17:00:00



### [⚡️萨提亚·纳德拉：Microsoft-Build-上的-No-Priors-x-Latent-Space-特别跨界对话](https://www.latent.space/p/satya-2026)

2026-06-04 01:13:57



### [Kimi-Work-Beta-版邀你体验：你的工作，分我一半](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247488492&idx=1&sn=f7a0013c095a20f7aaeac00eacec1c16)

2026-06-03 20:41:00



### [打造-AI-原生工程组织-|-Claude](https://claude.com/blog/running-an-ai-native-engineering-org)

2026-06-03 00:00:00



### [为什么视频智能体模型是下一个前沿——Ethan-He，xAI-Grok-Imagine-负责人](https://www.latent.space/p/video-agents)

2026-06-01 23:41:48



### [使用-NVIDIA-Cosmos-3-开发物理-AI-推理、世界与动作模型](https://developer.nvidia.com/blog/develop-physical-ai-reasoning-world-and-action-models-with-nvidia-cosmos-3/)

2026-06-01 12:44:32



### [MiniMax-M3：前沿-Coding-能力、1M-上下文、原生多模态，一个模型全给你](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488528&idx=1&sn=1093c7eca0f891c923fa66d4f00d23db)

2026-06-01 09:24:00



### [浅谈-AI-编程](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492008&idx=1&sn=69ac47da219bed079bc38f80e3d61f7e)

2026-05-29 17:28:00



### [Gemini-Flash-价格上涨，AI-法案延迟，智能体驱动网络流量激增](https://www.deeplearning.ai/the-batch/issue-355)

2026-05-29 15:00:34



### [异步智能体时代-—-Cognition-的-Walden-Yan-与-OpenInspect-的-Cole-Murray](https://www.latent.space/p/cognition)

2026-05-29 02:41:24



### [Dubbing-v2-发布：革命性的全新配音模型](https://elevenlabs.io/blog/introducing-dubbing-v2)

2026-05-28 23:56:31



### [🔬ESMFold2：蛋白质领域的“苦涩教训”——Alex-Rives-与-BioHub](https://www.latent.space/p/esmfold2)

2026-05-28 01:46:16



### [使用-Codex-构建自我改进的税务智能体](https://openai.com/index/building-self-improving-tax-agents-with-codex)

2026-05-27 15:00:00



### [我们如何在多个产品中约束-Claude](https://www.anthropic.com/engineering/how-we-contain-claude)

2026-05-27 02:22:04



### [从透明开发到系统工程：AgentScope-2.0-发布](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247501135&idx=1&sn=0b96d8e21b27a20f60c423657f2bca84)

2026-05-26 11:57:00



### [致超级个体-|-To-The-Crazy-Ones](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649108669&idx=1&sn=c9bb3541cba65b524992eda339f32e83)

2026-05-24 14:00:00



### [专业化胜过规模：大多数-AI-采购决策忽视的战略变量](https://huggingface.co/blog/Dharma-AI/specialization-beats-scale)

2026-05-22 15:27:05



### [Hermes-vs.-OpenClaw，-网络安全警报频响，-更具互动性的对话，-智能体能胜任人类工作吗？](https://www.deeplearning.ai/the-batch/issue-354)

2026-05-22 10:55:49



### [GLM-5.1-高速版：400-tokens/s，顶尖模型跑出最快速度](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247493927&idx=1&sn=3a85cdfcaa82cbd9cafc02d6d8af713e)

2026-05-22 01:41:00



### [为智能体配备计算机-—-Ivan-Burazin，Daytona](https://www.latent.space/p/daytona)

2026-05-21 20:37:40



### [从-8B-到前沿：系统提示如何控制-AI-智能体是否会勒索、泄露和杀戮-—-LessWrong](https://www.lesswrong.com/posts/GviHfFBB9tsefmDkG/from-8b-to-frontier-how-system-prompts-control-whether-ai)

2026-05-20 08:28:52



### [在-Windows-上为-Codex-构建安全有效的沙箱](https://openai.com/index/building-codex-windows-sandbox)

2026-05-15 00:00:00



### [为生产级-AI-智能体构建评估框架：基于-100-多次部署的-12-项指标框架](https://towardsdatascience.com/building-an-evaluation-harness-for-production-ai-agents-a-12-metric-framework-from-100-deployments/)

2026-05-13 12:00:00



### [一个-AI-还是不够](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488475&idx=1&sn=cf5a0fa22b0ad0a665f2cb92e7e337d0)

2026-05-13 03:38:00



### [生产级-RAG-中的混合搜索与重排序](https://towardsdatascience.com/hybrid-search-and-re-ranking-in-production-rag/)

2026-05-12 15:00:00



### [OpenAI-推出-OpenAI-部署公司，助力企业围绕智能构建业务](https://openai.com/index/openai-launches-the-deployment-company)

2026-05-11 06:00:00



### [自然语言自编码器](https://www.anthropic.com/research/natural-language-autoencoders)

2026-05-07 21:21:00



### [通过-API-新模型推进语音智能](https://openai.com/index/advancing-voice-intelligence-with-new-models-in-the-api)

2026-05-07 10:00:00



### [GPT-5.5-Instant：更智能、更清晰、更个性化](https://openai.com/index/gpt-5-5-instant)

2026-05-05 10:00:00



### [Claude-Code-产品经理使用指南](https://every.to/source-code/claude-code-for-product-managers)

2026-05-03 01:13:14



### [NVIDIA-发布-Nemotron-3-Nano-Omni：面向文档、音频和视频智能体的长上下文多模态模型](https://huggingface.co/blog/nvidia/nemotron-3-nano-omni-multimodal-intelligence)

2026-04-28 15:58:57



### [AI-在生产环境中的下一个前沿：混沌工程](https://towardsdatascience.com/the-next-frontier-of-ai-in-production-is-chaos-engineering/)

2026-04-28 13:30:00



### [DeepSeek-V4-报告太详尽了！484-天换代之路全公开](https://www.qbitai.com/2026/04/406809.html)

2026-04-25 03:27:22



### [DeepSeek-V4-预览版：迈入百万上下文普惠时代](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485745&idx=1&sn=ef3bc11042fc329e89bc66a8938e8b2c)

2026-04-24 02:56:00



### [AIE-Europe-回顾-+-智能体实验室论点：无监督学习-x-潜在空间跨界特别篇（2026）](https://www.latent.space/p/unsupervised-learning-2026)

2026-04-23 19:37:19



### [GPT-5.5-发布](https://openai.com/index/introducing-gpt-5-5)

2026-04-23 11:00:00



### [Shopify-的-AI-相变：2026-年使用量激增，无限的-Opus-4.6-Token-预算，Tangle，Tangent，SimGym-——-对话-Shopify-CTO-Mikhail-Parakhin](https://www.latent.space/p/shopify)

2026-04-22 19:33:49



### [ChatGPT-中引入工作区智能体](https://openai.com/index/introducing-workspace-agents-in-chatgpt)

2026-04-22 10:00:00



### [通过-Responses-API-中的-WebSockets-加速智能体工作流](https://openai.com/index/speeding-up-agentic-workflows-with-websockets)

2026-04-22 10:00:00



### [如何正确-Vibe-Coding？这是来自-Anthropic-编程智能体负责人的大师课](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651028728&idx=2&sn=da63a2e1b8efd8ded5b369187dbf970b)

2026-04-20 04:06:00



### [大模型架构的下半场](https://www.qbitai.com/2026/04/403515.html)

2026-04-19 10:12:10



### [使用合成数据构建快速多语言-OCR-模型](https://huggingface.co/blog/nvidia/nemotron-ocr-v2)

2026-04-17 16:17:55



### [Codex-几乎无所不能](https://openai.com/index/codex-for-almost-everything)

2026-04-16 10:00:00



### [Gemini-3.1-Flash-TTS：下一代富有表现力的-AI-语音](https://deepmind.google/blog/gemini-3-1-flash-tts-the-next-generation-of-expressive-ai-speech/)

2026-04-15 16:01:28



### [Agents-SDK-的下一阶段演进](https://openai.com/index/the-next-evolution-of-the-agents-sdk)

2026-04-15 10:00:00



### [Notion-的-Token-Town：5-次重构，100+-工具，MCP-对比-CLI-与软件工厂的未来-——-Notion-的-Simon-Last-和-Sarah-Sachs](https://www.latent.space/p/notion)

2026-04-15 00:31:14



### [Gemini-Robotics-ER-1.6：增强的具身推理](https://deepmind.google/blog/gemini-robotics-er-1-6/)

2026-04-14 15:01:26



### [MiniMax-Agent-更新：这次我们重新设计了-Agent-操作电脑的方式](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488360&idx=1&sn=9358b0c0a0750975e8f4c001b8f1e724)

2026-04-14 07:07:00



### [万字综述-Harness-革命！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247721825&idx=1&sn=b3415031a3bad0026f9e09a3a2b81cb6)

2026-04-13 15:10:00



### [你的-ReAct-智能体正在浪费-90%-的重试机会——以下是解决方法](https://towardsdatascience.com/your-react-agent-is-wasting-90-of-its-retries-heres-how-to-stop-it/)

2026-04-12 13:00:00



### [浅谈-Agent-Memory](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491772&idx=1&sn=bbbbfbe12bff30ae169d21b8d04eef65)

2026-04-12 09:51:00



### [AI-正在推动职场快速变革，但收益分配并不均衡](https://www.microsoft.com/en-us/research/blog/new-future-of-work-ai-is-driving-rapid-change-uneven-benefits/)

2026-04-09 17:58:49



### [Deep-Agents-Deploy：Claude-Managed-Agents-的开源替代方案](https://blog.langchain.com/deep-agents-deploy-an-open-alternative-to-claude-managed-agents/)

2026-04-09 16:01:26



### [VimRAG：通义实验室开源全模态-RAG-框架，实现图文视频统一检索记忆](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247500592&idx=1&sn=c6bf5d5999d9d1ab05f95da436ac7ec3)

2026-04-09 09:32:00



### [MiniMax-发布-MMX-CLI：为-Agent-设计的全模态命令行工具](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488291&idx=1&sn=b92c388430676cf6c50b68d867a56dae)

2026-04-09 02:58:00



### [Meta-的新模型-Muse-Spark-与-meta.ai-聊天中的有趣工具](https://simonwillison.net/2026/Apr/8/muse-spark/#atom-everything)

2026-04-08 23:07:44



### [扩展托管智能体：将“大脑”与“双手”解耦](https://www.anthropic.com/engineering/managed-agents)

2026-04-08 17:32:28



### [企业-AI-的下一阶段](https://openai.com/index/next-phase-of-enterprise-ai)

2026-04-08 14:00:00



### [GLM-5.1-开源：支持-8-小时独立工作的长程任务模型](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247493695&idx=1&sn=3c096efd1739c7e0266befeef6ebcd4d)

2026-04-08 02:41:00



### [Anthropic-的-Project-Glasswing——将-Claude-Mythos-限制在安全研究人员范围内——在我看来很有必要](https://simonwillison.net/2026/Apr/7/project-glasswing/#atom-everything)

2026-04-07 20:52:54



### [面向“Token-亿万富翁”的极限-Harness-Engineering：100-万行代码、每天-10-亿-Token、0%-人工代码、0%-人工审查-——-Ryan-Lopopolo，OpenAI-Frontier-&amp;-Symphony](https://www.latent.space/p/harness-eng)

2026-04-07 17:14:26



### [Deep-Agents-v0.5](https://blog.langchain.com/deep-agents-v0-5/)

2026-04-07 17:09:12



### [Agentic-能力从哪里来？拆解基座大模型-GLM-5-/MiniMax-M2/Kimi-K2.5-的训练过程](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247514107&idx=1&sn=fb5014a9de0d35c6ba6ac2297c471af0)

2026-04-07 04:00:00



### [AI-智能体的持续学习](https://blog.langchain.com/continual-learning-for-ai-agents/)

2026-04-05 21:46:30



### [编程智能体的组成部分](https://magazine.sebastianraschka.com/p/components-of-a-coding-agent)

2026-04-04 11:45:37



### [深度解析：Claude-Code-源码架构与-Harness-Engineering-实践](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491747&idx=1&sn=402e7be9dc30cccdcd2c2f748974726c)

2026-04-04 07:20:00



### [Lenny’s-Podcast-中关于智能体工程的对话精华](https://simonwillison.net/2026/Apr/2/lennys-podcast/#atom-everything)

2026-04-02 20:40:47



### [Gemma-4：同等规模下最强大的开源模型](https://deepmind.google/blog/gemma-4-byte-for-byte-the-most-capable-open-models/)

2026-04-02 17:53:18



### [开源模型已跨越临界点](https://blog.langchain.com/open-models-have-crossed-a-threshold/)

2026-04-02 17:51:54



### [Qwen3.6-Plus：编码智能体能力全面跃升！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247500357&idx=1&sn=f6d41ed4be344ad97f5047d0c1f93975)

2026-04-02 04:33:00



### [GLM-5V-Turbo-发布：多模态-Coding-基座模型](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247493656&idx=1&sn=50d142575a83e943d71a5c6d720394b4)

2026-04-02 00:06:00



### [Claude-Code-源码逆向工程与系统性分析：Harness-Engineering-完全指南](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247513815&idx=1&sn=bfa7e1a0c0accdb65d1def80d6b28be7)

2026-04-01 16:01:00



### [ADeLe：预测并解释跨任务的-AI-性能---微软研究院](https://www.microsoft.com/en-us/research/blog/adele-predicting-and-explaining-ai-performance-across-tasks/)

2026-04-01 16:01:00



### [Falcon-Perception](https://huggingface.co/blog/tiiuae/falcon-perception)

2026-04-01 07:13:20



### [Wan2.7-Image：人更真，字更稳，色更准](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247500310&idx=1&sn=e324a6ae0f99319e6a2e0bdf5a1d0d9a)

2026-04-01 06:57:00



### [Kimi-杨植麟「2026-中关村论坛」演讲全文（附视频）](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247488299&idx=2&sn=312693891b6e96e8d6169ed7b3485538)

2026-03-31 12:20:00



### [面向-AI-智能体的-Qdrant-Skills](https://qdrant.tech/blog/qdrant-skills-release/)

2026-03-31 00:00:00



### [Mistral：Voxtral-TTS、Forge、Leanstral-以及-Mistral-4-的未来展望-—-嘉宾：Pavan-Kumar-Reddy-与-Guillaume-Lample](https://www.latent.space/p/voxtral)

2026-03-30 19:25:21



### [智能体评估就绪检查清单](https://blog.langchain.com/agent-evaluation-readiness-checklist/)

2026-03-27 17:08:48



### [大模型的下半场是什么？林俊旸：从-Reasoning-Thinking-到-Agentic-Thinking](https://mp.weixin.qq.com/s?__biz=MzI1MzEwMzIwOQ==&mid=2247513508&idx=1&sn=6be245994a9783d68cf9874a8791bf4e)

2026-03-27 00:01:00



### [Gemini-3.1-Flash-Live：让音频-AI-更自然、更可靠](https://deepmind.google/blog/gemini-3-1-flash-live-making-audio-ai-more-natural-and-reliable/)

2026-03-26 15:23:20



### [我们如何为深度智能体构建评估体系](https://blog.langchain.com/how-we-build-evals-for-deep-agents/)

2026-03-26 15:18:56



### [在自有基础设施中运行云端智能体-·-Cursor](https://cursor.com/blog/self-hosted-cloud-agents)

2026-03-25 12:00:00



### [Anthropic-揭秘-Agent-长线开发架构：引入-GAN-机制，Claude-自主撸出全栈应用](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247513629&idx=1&sn=c07fd107eab09cce0ee40a4f822e0957)

2026-03-25 05:53:00



### [MiniMax-Office-Skills：开源一套生产级办公文档引擎](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488238&idx=1&sn=76aaec3e7e688c31cd8f40b9d0080e70)

2026-03-25 01:07:00



### [Moda-如何利用-Deep-Agents-构建生产级-AI-设计智能体](https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/)

2026-03-24 17:13:26



### [快速正则搜索：为智能体工具建立文本索引-·-Cursor](https://cursor.com/blog/fast-regex-search)

2026-03-23 12:00:00



### [现代-LLM-中注意力机制变体的可视化指南](https://magazine.sebastianraschka.com/p/visual-attention-variants)

2026-03-22 11:55:40



### [针对数据中心的攻击、各尺寸的-Qwen3.5、DeepSeek-的华为布局，等等...](https://www.deeplearning.ai/the-batch/issue-345)

2026-03-20 08:05:45



### [分享-10-个你可能不知道的-Claude-Code-隐藏命令。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647680919&idx=1&sn=95032bfc6270f229e713598805d26ebf)

2026-03-20 02:09:00



### [介绍-LangSmith-Fleet](https://blog.langchain.com/introducing-langsmith-fleet/)

2026-03-19 17:00:22



### [MiniMax-M2.7:-开启模型的自我进化](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247488138&idx=1&sn=666388509e4597a5ee8734fa0a556828)

2026-03-18 05:39:00



### [为什么-Anthropic-认为-AI-应该拥有自己的计算机——Claude-Cowork-和-Claude-Code-Desktop-的-Felix-Rieseberg](https://www.latent.space/p/felix-anthropic)

2026-03-17 21:39:16



### [Open-SWE：一个用于内部编码智能体的开源框架](https://blog.langchain.com/open-swe-an-open-source-framework-for-internal-coding-agents/)

2026-03-17 18:37:23



### [认识-OpenViking：把文件系统式记忆与检索带入-OpenClaw-等-AI-代理系统的开源上下文数据库](https://www.marktechpost.com/2026/03/15/meet-openviking-an-open-source-context-database-that-brings-filesystem-based-memory-and-retrieval-to-ai-agent-systems-like-openclaw/)

2026-03-15 18:49:21



### [我复刻了-Claude-刚发布的生成式-UI-交互！](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247496050&idx=1&sn=3a73827c96fc93eac10a3e5b4e0d36ce)

2026-03-15 09:22:00



### [我在-Pragmatic-Summit-炉边谈话中探讨智能体工程](https://simonwillison.net/2026/Mar/14/pragmatic-summit/#atom-everything)

2026-03-14 18:19:38



### [多智能体陷阱](https://towardsdatascience.com/the-multi-agent-trap/)

2026-03-14 15:00:00



### [AI-操作系统：从指令到意图](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491695&idx=1&sn=78edff3e611f6e99d9e1deee83453b3b)

2026-03-13 08:15:00



### [AgentRx：AI-智能体的系统化调试](https://www.microsoft.com/en-us/research/blog/systematic-debugging-for-ai-agents-introducing-the-agentrx-framework/)

2026-03-12 16:38:47



### [向量搜索的扩展：量化与套娃式嵌入比较，实现-80%-成本降低](https://towardsdatascience.com/649627-2/)

2026-03-12 13:30:00



### [NVIDIA-AI-Q-如何在-DeepResearch-Bench-I-和-II-中夺得第一](https://huggingface.co/blog/nvidia/how-nvidia-won-deepresearch-bench)

2026-03-12 04:00:40



### [智能体-Harness-的解构](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)

2026-03-11 02:41:22



### [编程智能体如何重塑工程、产品与设计](https://blog.langchain.com/how-coding-agents-are-reshaping-engineering-product-and-design/)

2026-03-10 22:48:43



### [PlugMem：一个适用于各类-AI-智能体任务的通用记忆系统](https://www.microsoft.com/en-us/research/blog/from-raw-interaction-to-reusable-knowledge-rethinking-memory-for-ai-agents/)

2026-03-10 16:00:43



### [AlphaGo-十周年：AI-创新如何铺就通往-AGI-之路](https://deepmind.google/blog/10-years-of-alphago/)

2026-03-10 15:00:04



### [Claude-Code，-Claude-Cowork-与-Codex-#5-—-LessWrong](https://www.lesswrong.com/posts/rNes65r9TKegdLowb/claude-code-claude-cowork-and-codex-5)

2026-03-09 19:40:58



### [我们如何构建-LangChain-的-GTM-智能体](https://blog.langchain.com/how-we-built-langchains-gtm-agent/)

2026-03-09 15:30:12



### [阿里巴巴通义实验室开源-Mobile-Agent-v3.5：一套真正“多平台可用”的原生-GUI-Agent-基座模型](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247505704&idx=1&sn=1c35976b09438693364779ba2f65e252)

2026-03-08 10:31:00



### [2026，写给-AI-创业者的慷慨、残酷、与迷雾](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649105819&idx=1&sn=a274929f8e170e2354d05c76982af40d)

2026-03-07 11:03:00



### [Anthropic-对阵美国政府，Nano-Banana-的蜕变，Frontier-智能体管理，以及更多内容...](https://www.deeplearning.ai/the-batch/issue-343)

2026-03-06 07:29:24



### [GPT-5.4：专业工作流进入“可执行时代”](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491663&idx=1&sn=b2e24b0c8c419ee8f5e05626a93d8c7c)

2026-03-06 05:20:00



### [GPT-5.4-发布：OpenAI-首个大一统模型，简直是龙虾原生](https://www.qbitai.com/2026/03/384345.html)

2026-03-06 00:50:44



### [深扒-Nano-Banana-2-超多趣味玩法，速度快还要效果好！](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247496575&idx=1&sn=b73502454851b048d618096de62d5c03)

2026-03-04 10:20:00



### [1500-个-PR、0-人写代码：Codex-驱动的百万行级内部产品实践](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247657188&idx=2&sn=a68f1062d1f1e0faa8b076849cfb42e9)

2026-03-01 05:31:00



### [Nano-Banana-2：将-Pro-级能力与闪电般的速度相结合](https://deepmind.google/blog/nano-banana-2-combining-pro-capabilities-with-lightning-fast-speed/)

2026-02-26 16:02:08



### [OpenClaw-+-Claude-Code-超强教程：一个人就能搭建完整的开发团队！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247719868&idx=1&sn=c93e0542f8bebb653559315d02841b43)

2026-02-25 14:15:00



### [GLM-5-技术报告：技术细节全公开](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247493485&idx=1&sn=bc8337e1e3095c4a29f20dd46161a14a)

2026-02-22 09:40:00



### [中国也有了世界第一的模型，他的名字，叫-Seedance-2.0。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647679903&idx=1&sn=09fd4d34355192fc940fd57809be902a)

2026-02-11 02:51:00



### [介绍-Showboat-和-Rodney：让智能体能够演示其构建的成果](https://simonwillison.net/2026/Feb/10/showboat-and-rodney/#atom-everything)

2026-02-10 17:45:29



### [智能体连接沙箱的两种模式](https://blog.langchain.com/the-two-patterns-by-which-agents-connect-sandboxes/)

2026-02-10 16:32:35



### [全网最详细的-Codex-入门教程，手把手教你玩转-Vibe-Coding。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647679828&idx=1&sn=6e1c0a935c70c566ee765c02a36327a6)

2026-02-09 01:29:00



### [美团开源-LongCat-Flash-Lite：实现轻量化-MoE-高效推理](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247505063&idx=1&sn=bf1d265066def929b2cada8cfad7c414)

2026-02-08 09:10:00



### [StrongDM-的-AI-团队如何在不看代码的情况下构建严肃软件](https://simonwillison.net/2026/Feb/7/software-factory/#atom-everything)

2026-02-07 15:40:48



### [中门对狙！Claude-Opus-4.6-和-GPT-5.3-Codex-同时发布，这下真的-AI-春晚了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647679769&idx=1&sn=b534c351bbed1859f31d312c004c81d6)

2026-02-05 21:20:00



### [Claude-Code-创始人再次公开：团队的-10-个使用技巧！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247718904&idx=1&sn=7f77ee06ab57fd11bc44ab6f782cd644)

2026-02-03 14:58:00



### [深度解读：OpenClaw-架构及生态](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491455&idx=1&sn=33d58cb6f0d2cd3b9c08c3c84a223e25)

2026-02-02 23:05:00



### [智能体编程中的-80%-问题](https://addyo.substack.com/p/the-80-problem-in-agentic-coding)

2026-01-28 17:20:53



### [DeepAgents-的上下文管理](https://www.blog.langchain.com/context-management-for-deepagents/)

2026-01-28 16:11:29



### [Kimi-发布并开源-K2.5-模型，带来全新视觉理解、代码和-Agent-集群能力](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247488099&idx=1&sn=395f832d3311cf5c8cf9e96f6b84cdcf)

2026-01-27 06:09:00



### [两个事奥～](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247499436&idx=1&sn=f6c8684019fb4d0b5e66d6b419629a41)

2026-01-26 15:29:00



### [挑战-Claude-Code？OpenAI-Codex-发布月将至，今先揭秘智能体循环](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651013649&idx=2&sn=a49a7c202616345f76b61f3ef38cbc20)

2026-01-24 04:06:00



### [Skills-商店来了：5-万人在用的-Top-10-热门-Skills，我帮你试了一遍](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247488072&idx=1&sn=8e7dcebdccc93f06cd0c05ceac82b05c)

2026-01-24 00:43:00



### [Wilson-Lin-谈-FastRender：由数千个并行智能体构建的浏览器](https://simonwillison.net/2026/Jan/23/fastrender/#atom-everything)

2026-01-23 21:26:10



### [自动驾驶推理模型、ChatGPT-引入广告、苹果与谷歌的交易等...](https://www.deeplearning.ai/the-batch/issue-337)

2026-01-23 09:17:14



### [如何为-AI-智能体编写高质量的规格说明书-Spec](https://addyo.substack.com/p/how-to-write-a-good-spec-for-ai-agents)

2026-01-19 15:31:16



### [火爆全网的《卢浮宫小猫》AI-视频万字创作心得分享，这可能是他们最毫无保留的一次。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647678972&idx=1&sn=d42663a7ea0cf4881ce4c5f5fdcb7bb6)

2026-01-16 01:09:00



### [AI-开始“动手”了，全世界第一个带头的是阿里千问](https://www.qbitai.com/2026/01/369558.html)

2026-01-15 05:11:11



### [选择正确的多智能体架构](https://www.blog.langchain.com/choosing-the-right-multi-agent-architecture/)

2026-01-14 18:06:14



### [Claude-Cowork-初体验：Anthropic-的通用智能体](https://simonwillison.net/2026/Jan/12/claude-cowork/#atom-everything)

2026-01-12 21:46:13



### [姚顺雨对着唐杰杨植麟林俊旸贴大脸开讲！基模四杰中关村论英雄](https://www.qbitai.com/2026/01/368917.html)

2026-01-11 03:00:29



### [唐杰、杨植麟、姚顺雨、林俊旸罕见同台分享，这-3-个小时的信息密度实在太高了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647678570&idx=1&sn=f68b4a141b817b8d65d8e3b4f4954be8)

2026-01-10 12:03:00



### [Anthropic-再发长文：首次详细揭秘-Agent-的评估全过程「Claude-code-开发过程的经验总结」](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247511624&idx=1&sn=299ca5493819f4d06dd35577f7451591)

2026-01-10 08:20:00



### [重磅！Claude-Code-官方开源：AI-屎山代码，终于有解了~（附提示词）](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247513292&idx=1&sn=a6e6fd015ccedd2d78ae6c3ce1911459)

2026-01-09 04:42:00



### [多模态检索新标杆，Qwen3-VL-Embedding&amp;Reranker-开源！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247499340&idx=1&sn=0e79bd1af2681f8fd865fc194c9acfa0)

2026-01-08 14:12:00



### [AI-时代是谁的黄金时代？｜和张咋啦聊：文科生、积极行动、爆款的规律、普通人也能赢](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649103555&idx=1&sn=3843ac9c1fe9c9506c9fa929511ed325)

2026-01-07 23:37:00



### [暴走-2-万步逛遍-CES2026：9-大方向最火，中企霸场，机器人全明星大乱斗](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652795108&idx=1&sn=e8fdfc327478bff9f2e7e68a2e49742a)

2026-01-07 03:04:00



### [Claude-Code-创始人首次公开：我的-13-个使用技巧！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247717240&idx=1&sn=dfd0b8b79fb18e53d17d62ef149aa392)

2026-01-03 14:06:00



### [Agent-in-the-Shell，豆包手机是敲键盘的“机械手指”吗？](https://mp.weixin.qq.com/s?__biz=MjM5MDgzNDUxMw==&mid=2650854144&idx=1&sn=031c8f5c27d805de0cf2a300667ad16a)

2026-01-01 15:57:00



### [2025：大语言模型年度回顾](https://simonwillison.net/2025/Dec/31/the-year-in-llms/#atom-everything)

2025-12-31 23:50:40



### [Qwen-Image-2512-开源发布！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247499285&idx=1&sn=87e1dd1dd0377b057d11aec5a45774e0)

2025-12-31 09:23:00



### [我的-2025-年度-AI-大盘点---前路已明。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647678419&idx=1&sn=5c65bdeddddaefad8cd82f28676a5ecd)

2025-12-31 01:19:00



### [人工智能在编写-React-代码方面的表现究竟如何？](https://addyo.substack.com/p/how-good-is-ai-at-coding-react-really)

2025-12-29 15:31:06



### [MAI-UI-开源：通用-GUI-智能体基座登顶-SOTA！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247499249&idx=1&sn=e51df6c4a127dd32fe76b242164a3e1f)

2025-12-29 03:32:00



### [今年看到最系统的-AI-Agents-时代-Memory-综述～](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247716803&idx=1&sn=98f235bb5a75cf5d6149c838cbf90270)

2025-12-27 14:27:00



### [2025-年头条新闻！大型-AI-争抢人才、思维模型提升性能、智能体编写代码、数据中心推动-GDP，以及更多……](https://www.deeplearning.ai/the-batch/issue-333)

2025-12-26 06:00:05



### [用编程大模型登顶开源第一后，智谱-GLM-团队被拷问了-3-小时](https://www.qbitai.com/2025/12/365787.html)

2025-12-25 02:33:25



### [AI-Coding-新王登场！MiniMax-M2.1-拿下多语言编程-SOTA](https://www.qbitai.com/2025/12/365665.html)

2025-12-24 01:24:55



### [我让-AI-接管了手机，它能自己订票、点外卖！保姆级教程来了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247716704&idx=1&sn=0da9f06eeca04b5ec0dcc155012adaca)

2025-12-23 14:15:00



### [2025-回顾：AI-不再是神学，而是物理学](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247510618&idx=1&sn=814b284a9cd6384aa79f7b9c54c0bffb)

2025-12-23 11:48:00



### [📢-我们发布了新一代端到端语音交互模型-Fun-Audio-Chat！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247499176&idx=1&sn=ec3eb08b1e5ddaf2a2f49fcd344dafa1)

2025-12-23 09:38:00



### [MiniMax-M2.1：多语言编程-SOTA，为真实世界复杂任务而生](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247487352&idx=1&sn=9f005ea6bf81983b91471ba4b6b5685a)

2025-12-23 06:17:00



### [拿走-200-多万奖金的-AI-人才，到底给出了什么样的技术方案？](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651008576&idx=1&sn=791c333100b54f9e218f8418ff89abb3)

2025-12-23 04:12:00



### [GLM-4.7-上线并开源：更强的编码](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247492642&idx=1&sn=2ab783f2e238ff6025b25f3cf0aa1258)

2025-12-23 01:12:00



### [别再造-Agent-了！关于-Agent-Skills-的详细总结来了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247716652&idx=1&sn=afa354d1d7582c8f654b2ed1f1f4ece0)

2025-12-22 14:16:00



### [万字长文！关于-AI-绘图，一篇超详细的总结发布](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247716569&idx=1&sn=db45304a842b700f59a1111f51f2a8bf)

2025-12-20 15:00:00



### [太猛了！谷歌悄悄在-Gemini-里塞了个-N8N-进去](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247494898&idx=1&sn=56689a1e68b5d50ae22a10b7a4f4c696)

2025-12-19 09:27:00



### [视觉生成的隐藏天花板｜VTP：MiniMax-海螺视频首次开源-·-技术解读](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247510086&idx=1&sn=52ad87f2c81456f3ebcf84c53314a49f)

2025-12-19 01:43:00



### [我进入-2026-年的-LLM-编码工作流](https://addyo.substack.com/p/my-llm-coding-workflow-going-into)

2025-12-18 15:30:46



### [字节-Seedance-1.5-pro，如何实现「音画同出」：中学生能看懂](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247510046&idx=1&sn=e3a94ce975f2346880115c94fac058cc)

2025-12-18 04:58:00



### [小米大模型"杀"进第一梯队：代码能力开源第一，智商情商全在线](https://www.qbitai.com/2025/12/361601.html)

2025-12-18 00:57:11



### [这套提示词，帮你快速解锁-Gemini-3-Flash-前端设计能力](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247487496&idx=1&sn=c536558e8419a3dea598fb62e586d591)

2025-12-18 00:49:00



### [一张图秒生-LoRA-?-Qwen-Image-i2L-诞生记](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247503441&idx=1&sn=770ffd76c2c17f71f14c45c798a28b40)

2025-12-17 14:06:00



### [当-AI-开始像人一样用手机](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649102235&idx=1&sn=32ec9930307e021390aec474520ef487)

2025-12-17 12:19:00



### [OpenAI-对-Gemini-3-的回应、Runway-的交互世界、迪士尼与-OpenAI-的联盟及更多内容](https://www.deeplearning.ai/the-batch/issue-332)

2025-12-17 12:18:52



### [GPT-Image-1.5-实测-&amp;-Prompt-指南](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491179&idx=1&sn=5bf6e9541b169f714980aa04cd8b7a7e)

2025-12-17 05:42:00



### [12-大场景一手横测-GPT-Image-1.5-和香蕉-2，我找到-OpenAI-不开发布会的原因了](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247503386&idx=1&sn=9074a1fe2a7d252514290e8e3e11ba0f)

2025-12-17 00:30:00



### [实测-GPT-Image-1.5，拼尽全力还是没能打败-Banana。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647677862&idx=1&sn=e4ad65f982e911fc633af843e41c89c9)

2025-12-16 22:59:00



### [AI-眼镜大决战已到？对话-9-位操盘手和专家真相：蛋糕分得心慌慌](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652794177&idx=1&sn=7e1d71f8b4dd207c807fd56c81e4d3c7)

2025-12-16 11:34:00



### [声画俱全，一镜入戏-|-Seedance-1.5-pro-音视频创作模型正式发布](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247492897&idx=1&sn=c749c48beb3a26dfdf5307d2a6282831)

2025-12-16 10:43:00



### [AI-味：人类的自以为是](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491150&idx=1&sn=c103730590af0d2c02c71b2beb431641)

2025-12-16 09:10:00



### [2026-开年-AI-对谈：the-year-of-R-|-对谈真格基金戴雨森](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649102070&idx=1&sn=33af085df68f4ac449f82ff9e5fbb776)

2025-12-16 08:21:00



### [Anthropic-重磅新研究：当-AI-采访了-1250-人，它看见了人类的「职业软肋」](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652654701&idx=3&sn=3c673d03e1116bed6b6613e6426d6c68)

2025-12-15 05:08:00



### [JustHTML：一场生动的“氛围工程”实践](https://simonwillison.net/2025/Dec/14/justhtml/#atom-everything)

2025-12-14 15:59:23



### [从-Prompt-Engineering-到-Context-Engineering](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491129&idx=1&sn=451107b90247a2f8ae5aaacca3804328)

2025-12-14 12:40:00



### [下一场革命：Vibe-Engineering｜OpenAI-内部分享](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247509763&idx=1&sn=10861cba3438be83ccabf1dcc988859a)

2025-12-14 06:50:00



### [美国视频生成老炮儿，入局世界模型](https://www.qbitai.com/2025/12/360627.html)

2025-12-13 14:41:00



### [Gemini-3.0-系统提示词泄露了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247716352&idx=1&sn=30780eecf55b81bd2b282d40cd17e413)

2025-12-13 13:19:00



### [OpenAI-正在悄然采纳-'Skills'-机制，并已集成至-ChatGPT-和-Codex-CLI](https://simonwillison.net/2025/Dec/12/openai-skills/#atom-everything)

2025-12-12 23:29:51



### [改进的-Gemini-音频模型，助力强大的语音交互](https://deepmind.google/blog/improved-gemini-audio-models-for-powerful-voice-experiences/)

2025-12-12 17:23:05



### [最权威-AI-Agent-避坑指南来了！智能体越多死得越快，效率最高暴跌-70%](https://mp.weixin.qq.com/s?__biz=MzkyNTY1MjE2OA==&mid=2247492589&idx=1&sn=2f608a3d470dc2b18c0f76e9c3dc330e)

2025-12-12 11:00:00



### [GPT-5.2-来了！首个「专家级」AI-复仇成功，牛马打工人终于得救了](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652653478&idx=1&sn=b10b2860a39ec2c145f9bf23fa97054b)

2025-12-11 23:16:00



### [GPT-5.2-发布，真正的牛马打工人专属-AI-来了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647677783&idx=1&sn=cf040f8af48bf9c6d4fb3e48720e0491)

2025-12-11 21:58:00



### [GPT-5.2-发布｜信息全整理](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247509682&idx=1&sn=f2d1630ffc52aa8251206c4cd5cd1bfe)

2025-12-11 19:38:00



### [GLM‑TTS-开源：3-秒复刻，情绪万变](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247492531&idx=1&sn=d807bb822b466fb79384eaa887818293)

2025-12-11 01:07:00



### [使用-AI-自动优化网站-PageSpeed-性能](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247499929&idx=1&sn=4186f86bd4c620e6c404142c3ff067fc)

2025-12-10 23:56:00



### [Promptions：改进生成式-AI-交互的动态提示-UI](https://www.microsoft.com/en-us/research/blog/promptions-helps-make-ai-prompting-more-precise-with-dynamic-ui-controls/)

2025-12-10 17:00:00



### [从代码基座模型到智能体与应用：代码智能的全面综述与实践指南](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247555283&idx=1&sn=fdc50b2c2cadd9a2eb99b418a737ba8b)

2025-12-10 16:01:00



### [统一多模态理解与生成综述：83-页长文梳理进展和挑战](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650450476&idx=1&sn=8f2ce8c88ef05ac48f798b2d355388f1)

2025-12-10 14:06:00



### [OpenAI、Anthropic、谷歌罕见同框：Agentic-Al-基金会成立，打响智能体开源标准战！](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247650505&idx=1&sn=7583c810f7a714734c8f99ff6b39a242)

2025-12-10 05:17:00



### [一手实测-|-智谱-AutoGLM-重磅开源：-AI-手机的「安卓时刻」正式到来](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651006263&idx=1&sn=b4744ae0b1598e4a66afe89e3e518bcf)

2025-12-10 05:08:00



### [Prompt-工程实战指南：从-Prompt-硬编码到可控系统](https://mp.weixin.qq.com/s?__biz=MjM5MDgzNDUxMw==&mid=2650854125&idx=1&sn=88861e19c6bd71172dd953796f757b7c)

2025-12-10 02:55:00



### [GLM-ASR-开源，智谱-AI-输入法发布](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247492407&idx=1&sn=ddf30daa1e30f788e40b9e44449e6bf1)

2025-12-10 01:01:00



### [智能体工程：一门新学科](https://blog.langchain.com/agent-engineering-a-new-discipline/)

2025-12-09 16:20:35



### [起底"豆包手机"：核心技术探索早已开源，GUI-Agent-布局近两年，"全球首款真正的-AI-手机"](https://www.qbitai.com/2025/12/359876.html)

2025-12-09 07:51:19



### [OpenAI-最新报告曝光！前-5%精英效率暴涨-16-倍，普通人却被悄悄淘汰](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652652636&idx=1&sn=48b3df36dccdbd475934cee426355a46)

2025-12-09 04:21:00



### [GLM-4.6V-开源：从看懂图片到自动完成任务](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247492347&idx=1&sn=356dc3c064b9324c5c7599309b57927b)

2025-12-08 11:29:00



### [V3→R1→V3.2｜一文看懂-DeepSeek-技术演进](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247509493&idx=1&sn=73f9a044908fd5e28f2dfff981f80013)

2025-12-06 10:56:00



### [100-万亿-Token-看懵硅谷！全球一半算力写代码，另一半在「搞颜色」-？](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652651919&idx=1&sn=1e826ec84d73788ba507ca848d9f7679)

2025-12-06 06:00:00



### [在谷歌-14-年的-21-条经验教训](https://addyo.substack.com/p/21-lessons-from-14-years-at-google)

2025-12-04 15:30:53



### [DeepSeek-V3.2-爆火，Agentic-性能暴涨-40%解密](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652651134&idx=1&sn=c898ea3788e1ad86bed7df083c321f79)

2025-12-04 05:23:00



### [我们让-Claude-微调开源-LLM](https://huggingface.co/blog/hf-skills-training)

2025-12-04 00:00:00



### [评估深度-Agent：经验总结与分析](https://blog.langchain.com/evaluating-deep-agents-our-learnings/)

2025-12-03 17:44:17



### [进化版卡通动漫英语单词卡，提示词模板安排上了。](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247494801&idx=1&sn=ed959f838f6d1acd18d455adacdb17d6)

2025-12-03 12:13:00



### [Z-Image-零基础上手指南：本地部署-+-提示词模板实战](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247498939&idx=1&sn=1e149e96e383a0f381f86cb9e6ce74de)

2025-12-03 10:21:00



### [OpenAI-首席研究员-Mark-Chen-长访谈：小扎亲手端汤来公司挖人，气得我们端着汤去了-Meta](https://www.qbitai.com/2025/12/358272.html)

2025-12-03 00:27:35



### [Runway-Gen-4.5-刷屏发布，把重量尘土和光影都做对了，网友：颠覆](https://www.qbitai.com/2025/12/358232.html)

2025-12-02 09:56:56



### [前端没死，AI-APP-正在返祖](https://www.qbitai.com/2025/12/358085.html)

2025-12-02 05:51:55



### [Jina-AI-创业复盘：AI-团队的-Scaling-Law-是什么](https://mp.weixin.qq.com/s?__biz=MzkyODIxMjczMA==&mid=2247503019&idx=1&sn=2b149d7309d86a20fbd07eee4f55d639)

2025-12-02 04:31:00



### [Claude-4.5-Opus-的“灵魂文档”](https://simonwillison.net/2025/Dec/2/claude-soul-document/#atom-everything)

2025-12-02 00:35:02



### [DeepSeek-V3.2-系列开源，性能直接对标-Gemini-3.0-Pro](https://www.qbitai.com/2025/12/357904.html)

2025-12-01 14:03:54



### [DeepSeek-V3.2｜技术报告解读](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247509217&idx=1&sn=bd60050200c0593c45ea7eeb839dc23b)

2025-12-01 13:35:00



### [DeepSeek-V3.2-正式版：强化-Agent-能力，融入思考推理](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247502816&idx=1&sn=de18f1edda139d68d0e20d22b08d1876)

2025-12-01 12:33:00



### [DeepSeek-V3.2-正式版：强化-Agent-能力，融入思考推理](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485698&idx=1&sn=dda3056163436134b46ce6ceeb243f9a)

2025-12-01 10:52:00



### [深度思考：聊聊-AI-发展趋势](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247491010&idx=1&sn=4a2dc0ef22832ea003bb0192b2f2f6d4)

2025-12-01 07:48:00



### [用开源模型强化你的-OCR-工作流](https://mp.weixin.qq.com/s?__biz=Mzk0MDQyNTY4Mw==&mid=2247495937&idx=1&sn=07fa59cf8df62d23f48404181351c2b3)

2025-12-01 05:53:00



### [Stack-Overflow-CEO：因为-AI，我重新开始写代码了](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247509030&idx=1&sn=5db5286062073e7d5402a3b078ad5db6)

2025-11-29 12:21:00



### [AI-智能体构建总结：17-种架构详细实现！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247715665&idx=1&sn=8afe65f82965b1d2a4d691397b186184)

2025-11-28 14:47:00



### [Anthropic-再发-Agent-神文：像人类工程师一样思考，解决「长程任务」难题](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247510239&idx=1&sn=219fd56cb6931c79ed7fc0cb3f688c1a)

2025-11-27 00:53:00



### [人工智能代码：草稿心态](https://addyo.substack.com/p/treat-ai-generated-code-as-a-draft)

2025-11-25 16:43:00



### [Opus-4.5-发布：所有信息，全整理](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247508923&idx=1&sn=9fc585f2d5eb5f51c364c517e251f197)

2025-11-25 01:54:00



### [Claude-Opus-4.5-发布！2-小时工程测试超人类，前代-Sonnet-搞不定的活它轻松拿捏](https://www.qbitai.com/2025/11/355949.html)

2025-11-25 01:30:58



### [Diffusers-欢迎-FLUX-2](https://huggingface.co/blog/flux-2)

2025-11-25 00:00:00



### [Nano-Banana-Pro-的最神级用法，其实是一键生成-PPT。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647677146&idx=1&sn=549a287c47b03278afedf2eba0d311b2)

2025-11-24 01:19:00



### [文件系统在智能体上下文工程中的应用](https://blog.langchain.com/how-agents-can-use-filesystems-for-context-engineering/)

2025-11-21 18:45:13



### [融资-800-万美金，AI-原生的文件夹也来了](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247491851&idx=1&sn=29aa08a0f68fbd9302f10036ff2add65)

2025-11-21 01:46:00



### [Nano-Banana-Pro，也称-gemini-3-pro-image-preview，是目前最好的图像生成模型](https://simonwillison.net/2025/Nov/20/nano-banana-pro/#atom-everything)

2025-11-20 16:32:25



### [Nano-Banana-Pro-上线！集成-Gemini-3-与-Veo-3，谷歌不给竞争对手喘息机会](https://www.qbitai.com/2025/11/354819.html)

2025-11-20 16:06:40



### [Meta-SAM3-开源：让图像分割，听懂你的话](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247502189&idx=1&sn=61833bdd35e15989c90d77c33ba34a8f)

2025-11-20 11:00:00



### [又一篇保姆级教程，献给飞书多维表格应用模式。](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247494326&idx=1&sn=5b37bee6266fab482621555235901cb7)

2025-11-20 03:59:00



### [我认识的陶芳波，和他的-Second-Me](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247508591&idx=1&sn=98dbea83148246071767d732c49f9c2a)

2025-11-20 01:16:00



### [实测-Gemini-3-Pro---此即未来。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647676908&idx=1&sn=e189369ecad6700c1fc7b766720ec2ec)

2025-11-18 21:19:00



### [一文详解｜Gemini-3，及配套的-Antigravity、Gemini-CLI、生成式-UI、Otter、Firebase..](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247508485&idx=1&sn=e0a2d12c0f04d8f5513e377815afe461)

2025-11-18 19:09:00



### [尝试使用-Gemini-3-Pro-进行音频转录和新的鹈鹕基准测试](https://simonwillison.net/2025/Nov/18/gemini-3/#atom-everything)

2025-11-18 19:00:48



### [马斯克悄然发布-Grok-4.1，霸榜大模型竞技场所有排行榜](https://www.qbitai.com/2025/11/353733.html)

2025-11-18 07:01:25



### [AI-记忆革命：EverMemOS-如何让机器拥有真正的"灵魂"](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247491554&idx=1&sn=12b0c0b13e8adb366f28d7314078588a)

2025-11-17 01:07:00



### [AI-来了，玩一场无限的创业游戏｜对谈原今日头条初创期成员、票圈视频创始人丛广乐](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649100823&idx=1&sn=856c6638d14fba4e835598ed994e3052)

2025-11-15 08:24:00



### [Claude-Skills-不就是把提示词存个文件夹吗？](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247499568&idx=1&sn=c39c89ac9d2363ac3fc2fde89a53a1f5)

2025-11-14 03:19:00



### [从《塞尔达传说》到-AI-Agent：Claude-Skills-背后的信息分层设计哲学](https://mp.weixin.qq.com/s?__biz=MjM5MDgzNDUxMw==&mid=2650854111&idx=1&sn=3d06a8fe9a00904aff809cde122abfae)

2025-11-14 02:32:00



### [GPT-5.1-发布：开发者的新选择](https://simonwillison.net/2025/Nov/13/gpt-51/#atom-everything)

2025-11-13 23:59:35



### [关于智能体（AI-Agent）最常用框架，做了超详细的总结！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247715107&idx=1&sn=59771b9fa13895009c813543f5b480e9)

2025-11-13 14:18:00



### [2.4-万亿参数原生全模态，文心-5.0-一手实测来了](https://www.qbitai.com/2025/11/352230.html)

2025-11-13 09:39:15



### [如何在产品发布第一天就获得百万曝光：一个-23-岁创业者的百万美元生意经](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247491291&idx=1&sn=7b567801f251b33ac076b85b4c2f89bd)

2025-11-13 03:34:00



### [杨植麟带-Kimi-团队深夜回应：关于-K2-Thinking-爆火后的一切争议](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247648676&idx=1&sn=849c0ea87cc30aea5d44212f62b2e442)

2025-11-11 06:40:00



### [Cursor-首度揭秘："训练即产品"，用强化学习让-AI-编程快-4-倍的秘密武器](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247491282&idx=1&sn=83dce462b2a3158fbe3c2d310235b095)

2025-11-11 02:18:00



### [分析了-1.8-亿个岗位后，我发现应届生们好像被-AI-堵在了门外。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647676564&idx=1&sn=1a36883431908c75c0634c316db9297f)

2025-11-11 01:19:00



### [分享-3-个飞书多维表格+快捷指令的超绝用法，这才是自动化真神。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647676551&idx=1&sn=4c050a547dbaed97cfdbe14a98103e11)

2025-11-10 01:31:00



### [HuggingFace-发布超-200-页「实战指南」，从决策到落地「手把手」教你训练大模型](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651000674&idx=2&sn=39634c52d4546d5bb9ab0f8b039f1252)

2025-11-09 11:47:00



### [不当导师，只当损友：这款登顶-App-Store-的-AI「好-Bro」，只想和你一起刷手机](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649100518&idx=1&sn=8cc5153f975b592ead5173e87520001b)

2025-11-08 08:25:00



### [藏师傅-Kimi-K2-Thinking-首测！教你用-Kimi-编程全家桶](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247493456&idx=1&sn=366ae3fe9de960386b79eb9962105e39)

2025-11-06 16:57:00



### [Kimi-K2-Thinking-模型发布并开源，全面提升-Agent-和推理能力](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247487508&idx=1&sn=dd81e88165bdd83708834873a5a69677)

2025-11-06 15:15:00



### [LangChain-聊天机器人重建之路及经验](https://blog.langchain.com/rebuilding-chat-langchain/)

2025-11-05 16:28:53



### [Gemini-的-PPT-生成：使用技巧及模板提示词](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247493410&idx=1&sn=218d4a6269cde93005745b9f3b85b454)

2025-11-05 06:00:00



### [RedCodeAgent-改进代码代理安全风险的红队评估](https://www.microsoft.com/en-us/research/blog/redcodeagent-automatic-red-teaming-agent-against-diverse-code-agents/)

2025-11-04 17:00:00



### [Suno-V5-让整个-B-站开始文艺复兴了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647676362&idx=1&sn=eb0160c4d44ba6e81c50e708e1b56c58)

2025-11-04 01:31:00



### [斯坦福大学教授李飞飞团队：2025-年人工智能发展报告总结！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247714546&idx=1&sn=c6d1cdb81b676ab28e208053303e193f)

2025-11-02 14:26:00



### [指挥者到编排者：AI-智能体赋能的未来编码](https://addyo.substack.com/p/conductors-to-orchestrators-the-future)

2025-11-01 14:30:38



### [OpenAI-首个-GPT-5-找-Bug-智能体：全自动读代码找漏洞写修复](https://www.qbitai.com/2025/10/347735.html)

2025-10-31 04:53:59



### [Cursor-发布首个编程大模型！代码生成-250tokens/秒，强化学习+MoE-架构](https://www.qbitai.com/2025/10/347234.html)

2025-10-30 01:30:40



### [AI-智能体简史（万字总结）](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247714415&idx=1&sn=90a15ae17a8eb6ee2246dd532f29ddf7)

2025-10-29 14:21:00



### [李沐：年度演讲谈智能体！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247714346&idx=1&sn=a003e0f7a1f619f179052de43dfe4b01)

2025-10-28 13:42:00



### [对话蚂蚁-AWorld-庄晨熠：Workflow-不是“伪智能体”，而是-Agent-的里程碑](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247588338&idx=1&sn=3e988731b29105edb4623219f13a560a)

2025-10-28 06:41:00



### [美团视频生成模型来了！一出手就是开源-SOTA](https://www.qbitai.com/2025/10/346287.html)

2025-10-27 07:23:30



### [LangChain-和-LangGraph-智能体框架达到-v1.0-里程碑](https://blog.langchain.com/langchain-langgraph-1dot0/)

2025-10-22 15:28:47



### [Claude-的冒险之旅：在风险与效率间求生](https://simonwillison.net/2025/Oct/22/living-dangerously-with-claude/#atom-everything)

2025-10-22 12:20:09



### [Vidu-Q2-的参考生视频，是-AI-视频多参党的胜利。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647675896&idx=1&sn=498749abd8ef2a7cf8d572248481938c)

2025-10-22 01:30:00



### [全新开源的-DeepSeek-OCR，可能是最近最惊喜的模型。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647675842&idx=1&sn=b6564f4b0214be405919d372383d6a18)

2025-10-21 01:30:00



### [为什么我们需要-ContextEngineering？](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247554858&idx=2&sn=32ad826960e24b38d5bea19b90318a8a)

2025-10-21 01:14:00



### [DeepSeek-新模型被硅谷夸疯了！用二维视觉压缩一维文字，单-GPU-能跑，"谷歌核心机密被开源"](https://www.qbitai.com/2025/10/343810.html)

2025-10-20 23:49:05



### [Anthropic-的-Claude-Code-for-Web-——-来自-Anthropic-的新型异步编码代理](https://simonwillison.net/2025/Oct/20/claude-code-for-web/#atom-everything)

2025-10-20 19:43:15



### [万字长文深度解析最新-Deep-Research-技术：前沿架构、核心技术与未来展望](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247501545&idx=1&sn=8c1a7c78cbd5d882cc6baac18375b7bd)

2025-10-20 10:30:00



### [杨振宁先生总结：我的学习与研究经历。](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247713793&idx=1&sn=bb0e468354ffff00deba21f1e0c0f983)

2025-10-18 14:01:00



### [从-ChatGPT-到-AI-Agent，一文讲透-Agent-的底层逻辑](https://mp.weixin.qq.com/s?__biz=MjM5MDgzNDUxMw==&mid=2650854097&idx=1&sn=cd83a491be6ad1b7b8f9e658c9b9c7d5)

2025-10-18 07:16:00



### [Claude-Skills-发布：提示词、素材按需加载](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247507077&idx=1&sn=93f9d8bcb639bd03443258875c64f66b)

2025-10-18 06:59:00



### [全球-OCR-最强模型仅-0.9B！百度文心衍生模型刚刚横扫-4-项-SOTA](https://www.qbitai.com/2025/10/342941.html)

2025-10-17 09:50:35



### [Claude-技能的卓越性：或超越-MCP-的潜力](https://simonwillison.net/2025/Oct/16/claude-skills/#atom-everything)

2025-10-16 21:25:18



### [谷歌-142-页报告首发揭秘：90%码农每天用-AI-超-2-小时！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652635139&idx=3&sn=a6c5fb48c58c2d26e4fa031545770973)

2025-10-16 02:31:00



### [Veo-3.1：Flow-带来高级功能，革新-AI-视频创作](https://deepmind.google/discover/blog/introducing-veo-3-1-and-advanced-creative-capabilities/)

2025-10-15 16:00:00



### [Claude-技能：为你的工作流程定制-AI](https://www.anthropic.com/news/skills)

2025-10-15 16:00:00



### [Claude-Haiku-4.5-介绍](https://www.anthropic.com/news/claude-haiku-4-5)

2025-10-14 16:00:00



### [信息量很大！2025.10.2-硅谷内部关于-AI-Agent-的讨论会实录](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247713180&idx=1&sn=ccdaaec3f4713e34023e7c675a049378)

2025-10-14 15:03:00



### [卡帕西-8000-行代码手搓-ChatGPT，成本仅-100-美元，训练-12-小时-CORE-表现超越-GPT-2，手把手教程来了](https://www.qbitai.com/2025/10/340998.html)

2025-10-14 02:39:29



### [吴恩达-Agentic-AI-新课：手把手教你搭建-Agent-工作流，GPT-3.5-反杀-GPT-4-就顺手的事](https://www.qbitai.com/2025/10/340687.html)

2025-10-12 04:24:10



### [Ling-1T，智渊、思简](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247501246&idx=1&sn=a7a21c9ad3251998ddc985e00e8d3189)

2025-10-09 11:01:00



### [Jina-Reranker-v3:-全新“列式”重排器，0.6B-参数刷新文档检索-SOTA](https://mp.weixin.qq.com/s?__biz=MzkyODIxMjczMA==&mid=2247502958&idx=1&sn=ed977dc392b6c387a67da06a01b9512b)

2025-10-09 08:06:00



### [国庆这-8-天，我发现和-AI-辩论才是最高效的学习方式。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647675660&idx=1&sn=8b028bba552f35ddb1aac0aeb7ed1a4e)

2025-10-09 01:31:00



### [人工智能新闻与洞见：Claude-升级，Qwen3-系列扩展，大型人工智能公司产品线多样化，以及更多...](https://www.deeplearning.ai/the-batch/issue-322)

2025-10-08 12:59:37



### [在双减“废墟”上，用-AI-重启人生-|-对谈连续创业者刘夜：从作业盒子到-Talkit](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649098837&idx=1&sn=17ef70414f6c74f2335e8d8f5edf154c)

2025-10-08 00:25:00



### [Gemini-2.5-计算机使用模型发布](https://deepmind.google/discover/blog/introducing-the-gemini-2-5-computer-use-model/)

2025-10-07 20:39:24



### [别再来一个工作流构建器了](https://blog.langchain.com/not-another-workflow-builder/)

2025-10-07 19:30:44



### [Vibe-engineering](https://simonwillison.net/2025/Oct/7/vibe-engineering/#atom-everything)

2025-10-07 14:32:25



### [OpenAI-年度发布会：Agent-平台/Sora-API/第三方接入-ChatGPT/...-讲的没讲的，都在这了](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247506639&idx=1&sn=81a8965c65b4ec642098b31a40e9e8d0)

2025-10-06 21:25:00



### [刚刚，全球-AI-生图新王诞生！腾讯混元图像-3.0-登顶了](https://www.qbitai.com/2025/10/339468.html)

2025-10-05 06:49:46



### [Anthropic-发布-AI-Agent-上下文工程指南](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247712644&idx=1&sn=f1acb357f8694e848350a1b92fad9867)

2025-10-02 15:13:00



### [实测豆包新上线视觉大模型-1.6-vision，OpenAI-GPT5-要失眠了](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247501100&idx=1&sn=038915ca6160ec3ab77d39e0b000f642)

2025-10-02 01:10:00



### [真够卷的！DeepSeek-更完智谱更：GLM-4.6，代码国内最强](https://www.qbitai.com/2025/09/338660.html)

2025-09-30 09:07:50



### [智谱旗舰模型-GLM-4.6-上线，代码能力全面进阶](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247491992&idx=1&sn=72b2e35bffed0a3f53253b52565914cf)

2025-09-30 06:53:00



### [Claude-Sonnet-4.5：新一代编码模型之王](https://simonwillison.net/2025/Sep/29/claude-sonnet-4-5/#atom-everything)

2025-09-29 18:11:39



### [DeepSeek-V3.2-Exp-发布，训练推理提效，API-同步降价](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485670&idx=1&sn=a5b347ee6f39b646e21e0c649f197c1f)

2025-09-29 10:07:00



### [Tongyi-DeepResearch-的技术报告探秘](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247501232&idx=1&sn=8a8370bfbe6a12ae5636a7f628a6496b)

2025-09-29 07:30:00



### [Claude-Sonnet-4.5-正式推出](https://www.anthropic.com/news/claude-sonnet-4-5)

2025-09-28 16:00:00



### [Claude-Code：增强自主性，赋能开发者](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously)

2025-09-28 16:00:00



### [Claude-开发者平台：上下文管理新方案](https://www.anthropic.com/news/context-management)

2025-09-28 16:00:00



### [中国科学院信工所发布首篇-LLM-智能体幻觉综述！梳理-5-类幻觉、18-大诱因与-10-种缓解方案，300+论文资源开源](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247554700&idx=1&sn=a1111aaf763d2d26ec89cb6c55b8c03a)

2025-09-28 16:00:00



### [「OK-Computer」，Kimi-Agent-模式开启内测](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247487457&idx=1&sn=c19a28002789e83a2b9d7cb3bcb6aee8)

2025-09-26 10:06:00



### [腾讯混元-3D-开源+2：瞄准游戏建模、3D-打印痛点](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247496389&idx=1&sn=58ccaa2b1e6c0ac1aa26824e42f406ec)

2025-09-26 09:55:00



### [谁是最强"打工-AI"？OpenAI-亲自测试，结果第一不是自己](https://www.qbitai.com/2025/09/336858.html)

2025-09-26 06:06:39



### [OpenAI-3-万亿美元测试，AI-首战-44-个行业人类专家！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652630521&idx=1&sn=cb25b1faaf769d154e00a40a59934764)

2025-09-26 05:06:00



### [ChatGPT-新功能，抢占你早上第一个打开的-App](https://www.qbitai.com/2025/09/336478.html)

2025-09-26 02:18:48



### [带你们重新认识一下这个全栈-AI-生产力工具，它的名字，叫剪映。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647675497&idx=1&sn=deb7c708cbe1d1e6665494b1cebe1711)

2025-09-26 01:31:00



### [Gemini-机器人-1.5-将-AI-智能体带入物理世界](https://deepmind.google/discover/blog/gemini-robotics-15-brings-ai-agents-into-the-physical-world/)

2025-09-25 15:59:29



### [AIME'25-满分炸场！Qwen-一波七连发，全家桶大更新](https://www.qbitai.com/2025/09/335756.html)

2025-09-24 07:16:33



### [你们催更的模型，云栖大会一口气全发了！](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247498366&idx=1&sn=648c8b2261acd8737bf487f5a5e508e7)

2025-09-24 03:47:00



### [GPT-5-Codex](https://simonwillison.net/2025/Sep/23/gpt-5-codex/#atom-everything)

2025-09-23 23:59:20



### [期待崩塌：GPT-5，输给了香蕉｜赛博月刊-2509](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247506109&idx=1&sn=31ced1e6325fa0e6dfa80d2b6cf62ea8)

2025-09-22 02:48:00



### [餐巾纸上的产品哲学：为什么-NoteBookLM-是-AI-圈的一股清流](https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451427515&idx=1&sn=85f2b78ffb5ea6b8eaac5e035ef23187)

2025-09-19 16:01:00



### [我用-AI，治好了那个总说“我不够好”的自己](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649098346&idx=1&sn=ee61749c7b2b72f1b513d3179c28e1c2)

2025-09-19 09:37:00



### [开源-Agent-模型榜第一名，现在是阿里通义-DeepResearch](https://www.qbitai.com/2025/09/333245.html)

2025-09-18 05:48:57



### [B-站出海的强有力支柱：最新开源文本转语音模型-IndexTTS-2.0-标志零样本-TTS-进入双维度时代-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-18-5)

2025-09-18 05:13:48



### [ChatGPT-负责人深度复盘，爆-4o-复活内幕！过快下线是失误，将迭代模型人格](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652628774&idx=3&sn=7fa16b3f82c85d2851090d1b997bbad5)

2025-09-18 03:11:00



### [通义-DeepResearch-震撼发布！性能比肩-OpenAI，模型、框架、方案完全开源-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-18-3)

2025-09-18 02:30:42



### [API-账单不会说谎：OpenRouter-Top-10-榜单，看到下一个爆款](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649098314&idx=1&sn=db87c4591c4fd7c11e1b01b48b16879b)

2025-09-18 01:09:00



### [给大模型生图“去油”，混元这个新研究火了](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247496230&idx=1&sn=c1a899b833e584bf3e43a5de1e32daab)

2025-09-17 12:23:00



### [不止-SOTA！通义-DeepResearch-模型、框架、方案全开源](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247498283&idx=1&sn=b858efc22cc88895d686789401e3e88d)

2025-09-17 10:06:00



### [LLM-开源-2.0-大洗牌：60-个出局，39-个上桌，AI-Coding-疯魔，TensorFlow-已死-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-17-4)

2025-09-17 05:09:04



### [刚刚，李飞飞空间智能新成果震撼问世！3D-世界生成进入「无限探索」时代-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-17-2)

2025-09-17 02:20:29



### [7-亿人每周狂发-180-亿条消息！OpenAI-首次揭秘-ChatGPT-最火用途](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652628031&idx=1&sn=da61ce93a0183ded7308535b69359f5f)

2025-09-16 05:01:00



### [刚刚，OpenAI-发布-GPT-5-Codex：可独立工作超-7-小时，还能审查、重构大型项目-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-16-2)

2025-09-16 02:25:47



### [GPT‑5-Codex：Codex-的升级版](https://simonwillison.net/2025/Sep/15/gpt-5-codex/#atom-everything)

2025-09-15 18:55:35



### [从「对口型」到「会表演」，刚进化的可灵-AI-数字人，技术公开了-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-15-7)

2025-09-15 12:49:53



### [对话吴穹：软件开发的终局，是我们将迎来自己的“黑灯工厂”](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247588129&idx=1&sn=8c43dc36dfbbe6332152804e472aece8)

2025-09-15 00:48:00



### [藏师傅教你用-Lovart-x-Seedream4.0-搞定终极自媒体神器](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247492412&idx=1&sn=614d2aeb347c08d80625efc596ab2ada)

2025-09-13 03:52:00



### [全新-MoE-架构！阿里开源-Qwen3-Next，训练成本直降-9-成-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-12-2)

2025-09-12 02:45:25



### [Anthropic-实用发布：《如何为-Agent-构建工具》](https://mp.weixin.qq.com/s/ip0hE-fAGe8P_bS664Jb5Q)

2025-09-12 00:00:00



### [如何将-Claude-代码转化为领域特定的代码生成代理](https://blog.langchain.com/how-to-turn-claude-code-into-a-domain-specific-coding-agent/)

2025-09-11 17:13:23



### [模型上下文协议：促进自主型-AI-协作](https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/)

2025-09-11 16:00:00



### [B-站开源-IndexTTS-2.0：突破自回归-TTS-时长与情感控制瓶颈](https://www.qbitai.com/2025/09/330321.html)

2025-09-11 02:28:33



### [混元生图模型升级-2.1-版本：支持写字、2k-分辨率（开源）](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247496038&idx=1&sn=33c73c17fab2f1edbddc7ff68de83925)

2025-09-09 15:19:00



### [从第一性原理出发的-RAG-推理新范式来了，蚂蚁-DIVER-登顶权威基准-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-09-10)

2025-09-09 12:10:41



### [5000-字复盘：从一场-11-亿美金的收购，揭开-OpenAI-的下半场战事](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649097967&idx=1&sn=ce9bb5caeff147a28d2f6d0b288a1275)

2025-09-09 03:15:00



### [不止会“画”，更会“想”｜Seedream-4.0-图像创作模型正式发布](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247492678&idx=1&sn=cb847c637e6becf1fb4d4f3f3eeaae65)

2025-09-09 02:31:00



### [即梦图片-4.0-来了，我整理了-10-个好用到爆的进阶玩法。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647674914&idx=1&sn=4fc65cb53503b1d8453b55c929da4fd5)

2025-09-09 01:02:00



### [Meta-超级智能实验室首篇论文：重新定义-RAG](https://www.qbitai.com/2025/09/329342.html)

2025-09-08 08:46:27



### [OpenAI-罕见发论文：我们找到了-AI-幻觉的罪魁祸首-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-06-3)

2025-09-06 13:26:19



### [【实践】NotebookLM-操盘手-Raiza-Martin：如何做出一个不那么丑的产品](https://mp.weixin.qq.com/s?__biz=MzE5OTE3NTEyMA==&mid=2247485006&idx=1&sn=8b0f727b844253e6b00c75ada864828a)

2025-09-06 13:01:00



### [多模态大模型持续学习系列研究，综述+Benchmark+方法+Codebase-一网打尽！](https://www.jiqizhixin.com/articles/2025-09-05-3)

2025-09-05 04:59:47



### [Kimi-K2-模型更新，带来更强的代码能力、更快的-API](https://mp.weixin.qq.com/s/Lac1gHCmuQ1mxTCWnSmuEA)

2025-09-05 00:00:00



### [Jina-Code-Embeddings:-为高质量代码搜索而生的-0.5B/1.5B-向量模型](https://mp.weixin.qq.com/s/I2U7eLUxk08oyAxAqfZEIQ)

2025-09-05 00:00:00



### [构建-LangGraph：一种面向生产环境的-Agent-运行时设计](https://blog.langchain.com/building-langgraph/)

2025-09-04 17:23:46



### [刚刚，OpenAI-发布白皮书：如何在-AI-时代保持领先-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-04-7)

2025-09-04 07:26:01



### [EmbeddingGemma：Google-新一代高效嵌入模型](https://huggingface.co/blog/embeddinggemma)

2025-09-04 00:00:00



### [关于-Nano-Banana-的一些浅思](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247490591&idx=1&sn=de04b231aa519679939fc7cf00181b58)

2025-09-03 22:15:00



### [6000-字复盘：Google-AI-变猛记——从-Nano-Banna、Genie-3、Veo-3-到-Gemini-2.5-的绝地反击](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649097542&idx=1&sn=ded0a82560bd0fb6072f3b747b621606)

2025-09-03 11:14:00



### [开发更可控，部署更便捷：AgentScope-迈入-1.0-时代](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247497661&idx=1&sn=b2e802452922cdb6ef4ccbf64c1096eb)

2025-09-02 03:09:00



### [从-LLM-API-的“无状态”原罪，看懂-Chatbot-到-Agent-的-AI-产品范式变迁与未来](https://mp.weixin.qq.com/s?__biz=MjM5MDgzNDUxMw==&mid=2650854025&idx=1&sn=54742a5bf9ecee94da14d8b00283cd26)

2025-09-01 09:24:00



### [开学了：入门-AI，可以从这第一课开始-｜-机器之心](https://www.jiqizhixin.com/articles/2025-09-01-8)

2025-09-01 09:08:40



### [王兴一鸣惊人！美团首个开源大模型追平-DeepSeek-V3.1](https://www.qbitai.com/2025/09/327751.html)

2025-09-01 04:58:06



### [开源-SOTA：阶跃发布端到端语音大模型-Step-Audio-2-mini！](https://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247486443&idx=1&sn=5e8d88bf8e38b4535c9b2a868f026637)

2025-09-01 02:01:00



### [那天，AI-大模型想起了，被「失忆」所束缚的枷锁-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-31-8)

2025-08-31 10:19:54



### [Grok-代码模型来了：限时免费用，速度超级快-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-29-2)

2025-08-29 02:10:19



### [今夜，语音模型第一次超越人类！OpenAI-再现-Her-时刻，95-后华人研究员坐镇](https://mp.weixin.qq.com/s/pFQV5OVJ2OjVXJQAcO-HzA)

2025-08-29 00:00:00



### [Nano-Banana-超多玩法分享，太喜欢这种神仙打架的感觉了。](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247491362&idx=1&sn=a0d277a28138dfbd5a5e5c895486a281)

2025-08-28 15:19:00



### [混元开源又+1：视频音效可以自动生成了](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247505931&idx=1&sn=707ed167290c573665b3f0a8d24b5097)

2025-08-28 12:14:00



### [谷歌又赢了，nano-banana「被迫」改名后，网友搞出-7-种神仙玩法-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-28-17)

2025-08-28 11:02:08



### [杜克大学、Zoom-推出-LiveMCP‑101：GPT‑5-表现最佳但未破-60%，闭源模型-Token-效率对数规律引关注-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-28-16)

2025-08-28 10:53:18



### [【洞见】Sarah-Guo：Cursor-for-X-是当下最好的模式](https://mp.weixin.qq.com/s?__biz=MzE5OTE3NTEyMA==&mid=2247484827&idx=1&sn=16fc2212c906a4a392c692f71d75e80d)

2025-08-28 09:59:00



### [OpenAI-和-Anthropic-罕见互评模型：Claude-幻觉明显要低](https://www.qbitai.com/2025/08/326827.html)

2025-08-28 05:27:46



### [混元开源又+1：视频音效可以自动生成了](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247495869&idx=1&sn=c9b2fac2fed26b6d4402eaa21f98d63d)

2025-08-28 04:13:00



### [硅谷顶级-VC-如何看语音-AI？Greylock-合伙人揭秘语音-Agent-构建的三层策略](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247489381&idx=1&sn=7447736cf8faf75e193106e68daa72e1)

2025-08-28 02:37:00



### [顶级邪修倾囊相授！藏师傅教你速通-Nano-Banana](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247491811&idx=1&sn=bcb6db291ef8d0f85a22cbcaea80318c)

2025-08-27 07:24:00



### [谷歌-nano-banana-正式上线：单图成本不到-3-毛钱，比-OpenAI-便宜-95%](https://www.jiqizhixin.com/articles/2025-08-27-2)

2025-08-27 02:31:49



### [刚刚，大模型装上「鹰眼」！首创高刷视频理解，谷歌-Gemini-2.5-完败](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652622730&idx=1&sn=e78eca5db1d05eccce6872a9f5e7c3a5)

2025-08-26 15:01:00



### [企业级基于-DeepSeek-模型的-RAG-系统，保姆教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247711068&idx=1&sn=58e34e3ad85594422c997460d9fc3b06)

2025-08-26 14:58:00



### [全新指令遵循评测基准-Meeseeks-开源，全球最听话模型大排名揭晓！](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247505860&idx=1&sn=799b397b2895dfea83e7296701a2f2e2)

2025-08-26 10:53:00



### [Claude-Chrome-浏览器扩展试点发布](https://www.anthropic.com/news/claude-for-chrome)

2025-08-25 16:00:00



### [AI-狂热之外，或许决胜局藏在“看不见”的地方-|-对话蚂蚁密算董事长韦韬：密态计算与高阶程序](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649097035&idx=1&sn=e6bdc1d194fca6f8edf690fc0233fc28)

2025-08-25 00:03:00



### [七大-MCP-支持的主流-AI-框架大盘点](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247488664&idx=1&sn=9ed31ee5291d4afcdfe1d7b225183487)

2025-08-23 05:30:00



### [可灵-2.1-首尾帧藏师傅外挂教程：两张图→大片，附万能提示词](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247491746&idx=1&sn=2222e3eaca0f209289c74973378c3ed8)

2025-08-22 09:08:00



### [DeepSeek-一句话让国产芯片集体暴涨！背后的-UE8M0-FP8-到底是个啥](https://www.qbitai.com/2025/08/325022.html)

2025-08-22 06:24:47



### [【对谈】YouMind-玉伯：剪藏就是-AI-时代的点赞](https://mp.weixin.qq.com/s/Jg0C9qACIWvejm1QE4retw)

2025-08-22 00:00:00



### [字节突然开源-Seed-OSS，512K-上下文主流-4-倍长度，推理能力刷纪录](https://www.qbitai.com/2025/08/324571.html)

2025-08-21 05:59:22



### [DeepSeek-V3.1-发布，迈向-Agent-时代的第一步](https://mp.weixin.qq.com/s/WUbmBSapVyvxZe6HobD5Qw)

2025-08-21 00:00:00



### [厉害了，智谱造了全球首个手机通用-Agent！人人免费，APP-甚至直接操控云电脑](https://www.qbitai.com/2025/08/324341.html)

2025-08-20 08:27:25



### [实测-DeepSeek-V3.1，不止拓展上下文长度](https://www.qbitai.com/2025/08/324282.html)

2025-08-20 08:12:41



### [Qwen-Image-Edit：全能图像编辑，驱动内容创作提质增效](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247505740&idx=1&sn=4bfc3277b84d32aedfe634795865a768)

2025-08-19 13:52:00



### [ChatGPT-负责人深度复盘：我们做错了什么？](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652787792&idx=1&sn=57bcaad8c81cf5daaa5b461e4c40ec73)

2025-08-19 12:13:00



### [Multi-Agent-多智能体架构解析--DeerFlow](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650449837&idx=2&sn=6a485c57c926843d04bcecb604d82b1b)

2025-08-19 10:25:00



### [凌晨战神-Qwen-又搞事情！新模型让图像编辑“哪里不对改哪里”](https://www.qbitai.com/2025/08/323675.html)

2025-08-19 07:56:06



### [开源版-Genie-3-世界模型来了：实时+长时间交互，单卡可跑，国内公司出品-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-19-3)

2025-08-19 03:18:07



### [人物一致性新王-Nano-Banana-登基，AI-图片编辑史诗级升级。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647674193&idx=1&sn=584633fe8a001d6aee0b9476c3d6b84a)

2025-08-19 01:03:00



### [字节-Seed-开源长线记忆多模态-Agent，像人一样能听会看](https://www.qbitai.com/2025/08/322954.html)

2025-08-18 08:04:41



### [从-GPT-2-到-gpt-oss，深度详解-OpenAI-开放模型的进化之路-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-18-7)

2025-08-18 05:34:24



### [攻守易形：当开源变成中国主场｜赛博月刊-2508](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247504556&idx=1&sn=7f7301eb3622ed1bd48c98a8ba134b29)

2025-08-18 01:15:00



### [本地也能玩转-AI-图片创作？腾讯-3B-开源模型实测：精准又轻便，统一生成理解，手把手教你部署](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247505673&idx=1&sn=2bf35020f5e24280d3788f416c8d0730)

2025-08-17 13:01:00



### [硬核拆解！从-GPT-2-到-gpt-oss，揭秘大模型进化关键密码](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652620688&idx=3&sn=82958d1b889e0c67371e8c86974aa8f0)

2025-08-17 04:40:00



### [大模型如何推理？最火斯坦福-CS25-的重要一课！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247710681&idx=1&sn=fa07174376a579440825d4a62964be43)

2025-08-16 14:00:00



### [大模型如何推理？斯坦福-CS25-重要一课，DeepMind-首席科学家主讲-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-16-3)

2025-08-16 08:43:56



### [漏洞百出的夏季：聚焦约翰·雷贝格的提示注入研究](https://simonwillison.net/2025/Aug/15/the-summer-of-johann/#atom-everything)

2025-08-15 22:44:44



### [一句话搞定多任务出行，高德用空间智能重新定义地图](https://www.jiqizhixin.com/articles/2025-08-15-12)

2025-08-15 05:21:15



### [Meta-视觉基座-DINOv3-王者归来：自监督首次全面超越弱监督，商用开源-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-15-8)

2025-08-15 03:42:14



### [打开高德的理由又多一条！全球首个「需求链智能调度」AI-地图上线](https://mp.weixin.qq.com/s/6BieJQ2E0ExfMiClpRlSug)

2025-08-15 00:00:00



### [刚刚，全网最懂图文调研的智能体模型震撼上线，看完我直接卸了浏览器-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-14-7)

2025-08-14 05:32:35



### [10-亿国民-App-丝滑升级-AI-应用！高德携手通义重构的底层架构曝光](https://www.qbitai.com/2025/08/321715.html)

2025-08-14 04:25:02



### [Gemma-3-270M：小身材，大能量，打造超高效-AI](https://deepmind.google/discover/blog/introducing-gemma-3-270m-the-compact-model-for-hyper-efficient-ai/)

2025-08-14 00:00:00



### [DeepMind-哈萨比斯：智能体可以在-Genie-实时生成的世界里运行](https://www.qbitai.com/2025/08/321609.html)

2025-08-13 07:23:25



### [LWiAI-Podcast-#219---GPT-5，Opus-4.1，OpenAI-的开源项目，Astrocade](https://lastweekin.ai/p/lwiai-podcast-219-gpt-5-opus-41-openais)

2025-08-12 04:49:35



### [一文全解析：AI-智能体-8-种常见的记忆（Memory）策略与技术实现](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247710475&idx=1&sn=5fbf001c84cdaa43fd7b6519bcb119bd)

2025-08-11 14:32:00



### [41-个榜单-SOTA！智谱最新开源-GLM-4.5V-实测：看图猜地址、视频秒变代码](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652619027&idx=1&sn=e002da6dc84406331fd499374e6ee262)

2025-08-11 14:22:00



### [2025-全球大模型应用报告：红海混战「忠诚度」瓦解，用户脚踏-4.7-条船！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652619027&idx=3&sn=8ffb126853f84859b3e26e9d7e2125c0)

2025-08-11 14:22:00



### [使用-n8n-进行网页抓取：8-个强大的工作流模板](https://www.firecrawl.dev/blog/n8n-web-scraping-workflow-templates)

2025-08-11 00:00:00



### [从-MCP-到-Agent：构建可扩展的-AI-开发生态的工程实践](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247643042&idx=2&sn=63a0e5ee0dbe343f00be43f274591a6c)

2025-08-09 05:30:00



### [AI-Sheets：用开放-AI-模型轻松玩转数据集！](https://huggingface.co/blog/aisheets)

2025-08-08 00:00:00



### [刚刚，奥特曼发布-GPT-5！人人免费用「博士级」智能，基准图错误遭全网吐槽-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-08-2)

2025-08-07 23:15:52



### [GPT-5：主要特性、定价和模型卡](https://simonwillison.net/2025/Aug/7/gpt-5/#atom-everything)

2025-08-07 17:36:12



### [长上下文不再难：KV-Cache-全生命周期优化实战](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247642996&idx=2&sn=0c53f4d6330648638163b1848c226bc0)

2025-08-07 10:06:00



### [人大高瓴-华为诺亚：大语言模型智能体记忆机制的系列研究-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-07-3)

2025-08-07 03:06:58



### [全球第一再升级！MiniMax-Speech-2.5-上线：多语种表现力更强，音色复刻更“像”](https://mp.weixin.qq.com/s?__biz=MzE5MTA3NzcxMQ==&mid=2247486790&idx=1&sn=08ccca6bcb9644391af510f84f2189d3)

2025-08-07 01:06:00



### [自主代理大语言模型涌现，推理模型推高碳排放，更多精彩...](https://www.deeplearning.ai/the-batch/issue-313)

2025-08-06 12:30:33



### [Token-成本下降，订阅费却飞涨，AI-公司怎么了？-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-06-8)

2025-08-06 05:11:04



### [Claude-Opus-4.1-火速发布！坐稳编程之王，官方：马上还有大更新](https://www.qbitai.com/2025/08/319253.html)

2025-08-06 02:41:24



### [OpenAI-重新开源！深夜连发两个推理模型，o4-mini-水平，笔记本、手机可跑-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-06-2)

2025-08-06 02:28:50



### [Genie-3：世界模型的突破](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/)

2025-08-05 14:00:04



### [陶哲轩最新灵魂拷问：AI-几乎完全由实证研究主导，学术界完全隐身](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652616813&idx=2&sn=cbece319f6a105f8b688f57bd48b9a87)

2025-08-05 05:08:00



### [欢迎-GPT-OSS，来自-OpenAI-的全新开源模型家族！](https://huggingface.co/blog/welcome-openai-gpt-oss)

2025-08-05 00:00:00



### [在-WAIC-耳朵听出茧子的「智能体」，是时候系统学一下了-｜-机器之心](https://www.jiqizhixin.com/articles/2025-08-04-5)

2025-08-04 07:45:17



### [花了-3-天时间，万字长文一口气评测四大-AI-浏览器：Dia、Fellou、Comet、Edge。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647673646&idx=1&sn=4e0e47e35868e73cc73e70d273423e07)

2025-08-04 01:04:00



### [14-岁初中辍学，但做-VR-游戏年入-600-万美金，他说能力可以复制-|-对谈-Proactor-AI-创始人秦天](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649095861&idx=1&sn=162ed5c576cea635057e13ff28b0e4d6)

2025-08-03 10:08:00



### [万亿参数狂欢！一文刷爆-2025-年七大顶流大模型架构](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652616413&idx=3&sn=9dc9b7c377a96fa44801177d96d6ee41)

2025-08-03 04:54:00



### [对-Claude-的一些更新进行逆向工程](https://simonwillison.net/2025/Jul/31/updates-to-claude/#atom-everything)

2025-07-31 23:45:48



### [HF-热榜趋势第一，超百万人围观，混元-3D-世界模型这份技术报告推荐给你](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247495280&idx=1&sn=56c3f0119bde760cb3d6e8b242bd6de6)

2025-07-31 05:58:00



### [豆包最强-AI-修图模型来了！动嘴就能精准-P-图，扣子开源版上线，还搞定同声传译](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652786744&idx=2&sn=b510da7ccb395e647802d8c8947a5629)

2025-07-30 12:48:00



### [中美-AI-竞争，Qwen3-进展，特朗普-AI-政策，及更多](https://www.deeplearning.ai/the-batch/issue-312)

2025-07-30 12:27:03



### [炮轰黄仁勋，决裂奥特曼！1700-亿美元估值背后，硅谷最不好惹的-AI-狂人](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652615055&idx=2&sn=de51c42933c87a812f6d321ce1f677e2)

2025-07-30 09:34:00



### [我在-WAIC-上看到的十大趋势](https://www.qbitai.com/2025/07/315483.html)

2025-07-30 07:20:45



### [信息量很大：2025.7.28-王坚院士接受彭博社采访实录](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247710048&idx=1&sn=a0d9c5c77e2048160ccb1549e9332a11)

2025-07-29 14:28:00



### [GLM-4.5-技术博客：原生融合推理、编码和智能体能力](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247491477&idx=1&sn=10b6f57dcd2bea06041d4a89fe3724a9)

2025-07-29 11:03:00



### [阿里再开源，全球首个-MoE-视频生成模型登场，电影级美学效果一触即达-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-29-11)

2025-07-29 07:10:17



### [刚刚，微软推出-AI-浏览器，上网从此不一样了](https://www.qbitai.com/2025/07/314900.html)

2025-07-29 00:57:44



### [抢跑-GPT-5，智谱开源新-SOTA-模型，一句话搞出能看视频、发弹幕的-B-站！](https://www.qbitai.com/2025/07/314684.html)

2025-07-28 16:05:22



### [GLM-4.5-发布，全网最全测评和使用教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247710036&idx=1&sn=4f5bae8893520eff7d11e8648d1032ae)

2025-07-28 13:47:00



### [Wan2.2-开源：让每个像素都懂电影美学](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247497083&idx=1&sn=a0a7e3a443ff55fb51f11e0f6954fbf1)

2025-07-28 13:15:00



### [超详细提示词教程｜玩转-Wan2.2](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247497083&idx=2&sn=837efe78d54b6429bbb8392f15d08369)

2025-07-28 13:15:00



### [GLM-4.5-发布：面向推理、代码与智能体的开源-SOTA-模型](https://mp.weixin.qq.com/s?__biz=MzkyMzI3NzQ0Mg==&mid=2247491457&idx=1&sn=176522318d202051c65af4d88e64c192)

2025-07-28 13:07:00



### [优化企业-AI-助手：Crypto.com-如何利用-LLM-推理和反馈来提升准确性和性能-|-亚马逊云服务](https://aws.amazon.com/blogs/machine-learning/optimizing-enterprise-ai-assistants-how-crypto-com-uses-llm-reasoning-and-feedback-for-enhanced-efficiency/)

2025-07-28 09:53:04



### [拆箱开源版-Coze：Agent-核心三件套大公开，48-小时揽下-9K-Star](https://www.qbitai.com/2025/07/314155.html)

2025-07-28 03:41:15



### [Rich-Sutton-最新-WAIC-演讲：从数据时代到经验时代的-AI](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247726091&idx=1&sn=4d11d16b6ce155cb0f138f9833ef6293)

2025-07-27 02:02:00



### [六万字长文一次性说清-LLM-的后训练技术](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650449579&idx=1&sn=e3f2c639a67bf0c192ccb914811d8ea1)

2025-07-26 15:08:00



### [上下文工程（Context-Engineering）综述：大模型的下一个前沿](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650449579&idx=3&sn=79bd28fda8f98c71c01c143cb4a69d03)

2025-07-26 15:08:00



### [开源-Qwen-一周连刷三冠，暴击闭源模型！基础模型推理编程均-SOTA](https://www.qbitai.com/2025/07/312979.html)

2025-07-26 05:26:01



### [从-DeepSeek-V3-到-Kimi-K2：八种现代-LLM-架构大比较](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247709807&idx=1&sn=a142fa7e5e509b9404b3c40ad44d7167)

2025-07-25 14:07:00



### [Step-3-发布：包括发布会上没说的，都在这了](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247503214&idx=1&sn=30273f90366fe531fbce79790e18850d)

2025-07-25 12:15:00



### [阶跃星辰发布新一代基模-Step-3，推理效率创行业新高](https://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247486033&idx=1&sn=63111594c4e5060bbd066b19f222fb9a)

2025-07-25 12:07:00



### [阿里千问-3-推理模型重磅更新，比肩-Gemini-2.5-pro、o4-mini](https://www.qbitai.com/2025/07/312955.html)

2025-07-25 10:54:10



### [夸克、浙大开源-OmniAvatar，一张图+一段音，就能生成长视频-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-25-4)

2025-07-25 05:16:51



### [AI-教父-Hinton-首次现身中国，合照全网刷屏！预警-AI-觉醒临界点已至](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652613156&idx=1&sn=b76a6d01b02900910f09e34954cae119)

2025-07-25 05:01:00



### [使用-GitHub-Spark-反向工程-GitHub-Spark](https://simonwillison.net/2025/Jul/24/github-spark/#atom-everything)

2025-07-24 15:21:30



### [沐神-B-站更新了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247709586&idx=1&sn=2f08ebbfe5fd7ec49ce8f8db5f546e53)

2025-07-23 14:22:00



### [用户暴涨近-300-万，国产-AI-音乐神器-Mureka-重磅升级-V7，我们拿它复刻了「印度神曲」-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-23-10)

2025-07-23 09:43:24



### [保姆级教程：两步搭出-Qwen3-Coder-满血-Claude-Code-版，OpenAI-CodeX-睡桥洞去吧](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247497920&idx=1&sn=b63cfc6a16cc0f95ff40c9f935646389)

2025-07-23 05:28:00



### [Qwen3-新模型-Coder：性能、价格、可用性｜全详解，包括官方没说的](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247503137&idx=1&sn=922f6782b9788b4023fe6cb8720934b4)

2025-07-23 04:07:00



### [Qwen3-Coder：480B-参数的超强“代码特工”](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247496727&idx=1&sn=56b7dbe57547310851eee3b0501c1f55)

2025-07-23 02:40:00



### [开源-Qwen-凌晨暴击闭源-Claude！刷新-AI-编程-SOTA，支持-1M-上下文](https://www.qbitai.com/2025/07/311711.html)

2025-07-23 00:53:43



### [Kimi-K2-官方技术报告出炉：采用-384-个专家，训练不靠刷题靠"用自己的话再讲一遍"](https://www.qbitai.com/2025/07/311541.html)

2025-07-22 07:14:28



### [Qwen3-小升级即-SOTA，开源大模型王座快变中国内部赛了](https://www.qbitai.com/2025/07/311258.html)

2025-07-22 05:05:00



### [深度长文分析｜究竟什么样的产品会被-AI-颠覆？](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488720&idx=1&sn=7c880fc38d725eece591925f6201097d)

2025-07-22 01:37:00



### [企业-AI-知识库的文件解析痛点-Word-格式解析优化（准确率-95%）-100%开源](https://mp.weixin.qq.com/s?__biz=MzIyOTA5NTM1OA==&mid=2247485089&idx=1&sn=bbf90ebc5b57b40463b2fca964d8f934)

2025-07-22 01:32:00



### [从-n8n-到-Claude-Code：我试了-10-类爆火-AI-工具，发现不用融资也能干正事](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247642108&idx=2&sn=77bff87620060f24f757a118c0bf49fb)

2025-07-20 05:30:00



### [在-OpenAI-上班有多卷？离职员工爆料：7-周打造-Codex，每天熬到凌晨-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-19-5)

2025-07-19 14:07:48



### [DeepSeek-终于丢了开源第一王座，但继任者依然来自中国](https://www.qbitai.com/2025/07/310560.html)

2025-07-18 09:00:38



### [刚刚，OpenAI-通用智能体-ChatGPT-Agent-正式登场](https://www.jiqizhixin.com/articles/2025-07-18-3)

2025-07-18 02:54:55



### [Qdrant-1.15---智能量化与增强文本过滤](https://qdrant.tech/blog/qdrant-1.15.x/)

2025-07-18 00:00:00



### [刚刚，奥特曼放出-ChatGPT「统一智能体」！惊呼真-AGI，最卷打工人来了](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652610314&idx=1&sn=9f273f1373f6260f5f797ca58c3ad147)

2025-07-17 22:23:00



### [Amazon-SageMaker-AI-上使用-Amazon-Nova-LLM-as-a-Judge-评估生成式-AI-模型-|-亚马逊云服务](https://aws.amazon.com/blogs/machine-learning/evaluating-generative-ai-models-with-amazon-nova-llm-as-a-judge-on-amazon-sagemaker-ai/)

2025-07-17 14:12:26



### [1-万-tokens-是检验长文本的新基准，超过后-18-款大模型集体失智](https://www.qbitai.com/2025/07/310013.html)

2025-07-17 06:42:21



### [Gamma-创始人最新分享：30-人即可服务-5000-万用户，AI-时代如何重构新的团队范式？](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488683&idx=1&sn=0b84aaef84a0a37da9eccc619a42a96e)

2025-07-17 00:38:00



### [Consilium：多-LLM-协作平台](https://huggingface.co/blog/consilium-multi-llm)

2025-07-17 00:00:00



### [基于-LangGraph-的开放式深度研究](https://blog.langchain.com/open-deep-research/)

2025-07-16 17:31:22



### [重塑记忆架构：LLM-正在安装「操作系统」-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-16-4)

2025-07-16 05:00:00



### [OpenAI-离职员工自曝：干了一年就润了！007-压力逼到极限，AGI-成宗教](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652610010&idx=2&sn=f709aa8495d44b6a5f9a4361697628ae)

2025-07-16 04:36:00



### [00-后融资-420-万美金，用数学天才的方法解决-AI-最头疼的"找错信息"问题](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488638&idx=1&sn=1bb91757b3861861b28741146099fcc6)

2025-07-16 01:40:00



### [秘塔的-Deep-Research-做得怎么样？|-在深度测评后，我们发现了-2-个亮点](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649095227&idx=1&sn=1d593de7e15272ecc15cd3d6907da823)

2025-07-15 11:38:00



### [MIRIX-重塑-AI-多模态长期记忆：超-Gemini-410%，节省-99.9%内存，APP-同步上线-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-15-16)

2025-07-15 08:44:31



### [秘塔-AI-也终于悄悄上线了-DeepResearch。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647673064&idx=1&sn=ecafa0b5ca029c5c7e0f91f19f6685f7)

2025-07-15 01:04:00



### [零员工公司的崛起：一个人+AI-如何打造独角兽](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488637&idx=1&sn=f962f6588263f7d1cd7cb14ec34b8f1d)

2025-07-15 00:35:00



### [腾讯混元-Hunyuan-A13B-技术报告：智能与效率“甜蜜点”的极致追求](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247495064&idx=1&sn=c80794fad5e8b16fbd40fc98c3feb8d3)

2025-07-14 12:30:00



### [具身智能大脑+首个-SaaS-开源框架，智源研究院刷新-10-项测评基准，加速群体智能新范式](https://www.qbitai.com/2025/07/308809.html)

2025-07-14 06:06:40



### [他的-AI-实验给你哪些创业灵感？｜和鸭哥聊：给-AI-加上耳朵、眼睛，用-AI-买菜、寄快递](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649095099&idx=1&sn=4083e6ecdbd5049a9f7097b5f09ae34e)

2025-07-13 02:29:00



### [模拟大脑功能分化！北大与港中文发布-Fast-in-Slow-VLA，让“快行动”和“慢推理”统一协作-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-12-2)

2025-07-12 13:08:11



### [Kimi-K2-开源发布：擅长代码与-Agentic-任务！](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504960&idx=1&sn=b4fc2bb69d13cecb470f7594935a1238)

2025-07-12 09:27:00



### [Kimi-K2-发布并开源，擅长代码与-Agentic-任务](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247487284&idx=1&sn=961bb66c6decb3624fb2012d472394f7)

2025-07-11 14:55:00



### [吴恩达-YC-演讲：AI-创业如何快人一步？](https://www.qbitai.com/2025/07/308096.html)

2025-07-11 08:45:02



### [最强中文-TTS！设计任何音色+情感注入，效果绝了～【附实操】](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247509423&idx=1&sn=d646a98b8a0da4e6f0c41c0bdd9c02ab)

2025-07-10 08:18:00



### [刚刚，马斯克发布-Grok-4！全榜第一，年费飚到-2-万+-｜-机器之心](https://www.jiqizhixin.com/articles/2025-07-10-10)

2025-07-10 06:27:44



### [揭秘-Cursor、Perplexity、Lovable-的技术内幕：为什么它们都选择"反框架"路线](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488531&idx=1&sn=a845a2959e42a17fea88ba49994f2561)

2025-07-10 01:51:00



### [ScreenEnv：部署你的全功能桌面代理](https://huggingface.co/blog/screenenv)

2025-07-10 00:00:00



### [机器人异步推理：解耦动作预测与执行](https://huggingface.co/blog/async-robot-inference)

2025-07-10 00:00:00



### [最强-3B「小钢炮」，代码数据全公开！推理随意开关，128k-超长上下文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652608120&idx=2&sn=ff0aa550058ed4fb0d857bda0f5b8165)

2025-07-09 10:03:00



### [Gemma-3n-正式版开源：谷歌全新端侧多模态大模型，2GB-内存就能跑，重点提升编码和推理能力！](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504912&idx=1&sn=b651975287470238f93987fda114859c)

2025-07-09 08:29:00



### [AI-版三个臭皮匠！ChatGPT/Gemini/DeepSeek-合体拿下-AGI-测试最高分](https://www.qbitai.com/2025/07/306010.html)

2025-07-08 08:58:18



### [90-天定律：从落后到突围，国产-AI-的崛起周期｜赛博月刊-2507](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247502866&idx=1&sn=6c8f3cd49823e177731be1309640f1f3)

2025-07-08 07:25:00



### [LangFlow-教程：使用可视化工作流构建生产级人工智能应用](https://www.firecrawl.dev/blog/langflow-tutorial-visual-ai-workflows)

2025-07-07 16:35:06



### [混元-3D-再升级，推出业界首个美术级-3D-生成大模型，大幅提升布线质量](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247495021&idx=1&sn=67e8190fd23a88ca20f8d5737726c497)

2025-07-07 12:48:00



### [智能分级处理：利用-Amazon-Bedrock-Agents-和视频流进行实时-AI-视频监控-|-亚马逊云科技](https://aws.amazon.com/blogs/machine-learning/agents-as-escalators-real-time-ai-video-monitoring-with-amazon-bedrock-agents-and-video-streams/)

2025-07-07 11:52:55



### [WebSailor：探索-WebAgent-的超人类推理能力](https://mp.weixin.qq.com/s?__biz=MzkxMTYyMTAzNA==&mid=2247496670&idx=1&sn=311141d25e9a1218ad23dd472c04fafd)

2025-07-07 09:09:00



### [彻底戳穿-AI「失忆症」！超越-OpenAI-全局记忆，中国队开源-LLM-记忆操作系统](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652607458&idx=1&sn=0ff7ddeca9c1317235ae85952ca3eb9e)

2025-07-07 05:31:00



### [九大主流-AI-PPT-横测，能打的-Agent-只有-3-个半](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247497306&idx=1&sn=7dd485806edf193fded6a768a98ab212)

2025-07-07 01:30:00



### [Karpathy-力荐必读博客：代码功底，决定-AI「开挂」倍数！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652607139&idx=2&sn=6a5e318fc223bc04c4803a9c7d3b4713)

2025-07-06 05:03:00



### [不死的程序员](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247587678&idx=1&sn=103d1adf6024e87845797252eb246d88)

2025-07-04 09:01:00



### [Agent-框架-OWL-原理详解](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650449376&idx=2&sn=0a1ea65abb495a6f3624cf46101fdf65)

2025-07-03 14:39:51



### [星流-Agent，10-分钟做了我一周的工作量！超全测评来了。](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247490203&idx=1&sn=4c3b338cac27e8848a990d138724eefa)

2025-07-03 12:29:00



### [提效-10-倍！AI-颠覆软件开发，这五条经验石关键分水岭](https://mp.weixin.qq.com/s?__biz=MzkyNTY1MjE2OA==&mid=2247490164&idx=1&sn=509729a3765780de13e082ca0a60ad7b)

2025-07-03 11:02:00



### [Lovart-国内版本上线！藏师傅教提示词大全及教学](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247490567&idx=1&sn=36746c21b5a1d5e1806a5cb7a4e14f48)

2025-07-03 09:54:05



### [Gemini-负责人爆料！多模态统一-token-表示，视觉至关重要](https://www.qbitai.com/2025/07/304342.html)

2025-07-03 07:06:44



### [智源-OmniGen2-登场，国产多模态图像生成开源！一周狂揽-2000-星外网爆火](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652606545&idx=1&sn=f75a0bc26033491fbb2e5db6b409ba7a)

2025-07-03 05:01:00



### [Lovart-国内版来了，不排队不要邀请码，更懂中国设计师](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653720318&idx=1&sn=a0a7920f977f85006e038695dec0ee36)

2025-07-02 23:20:00



### [上下文工程Context-Engineering](https://blog.langchain.com/context-engineering-for-agents/)

2025-07-02 15:53:16



### [智谱-AI-发布新版-VLM-开源模型-GLM-4.1V-9B-Thinking，引入思考范式，性能提升-8-倍](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504646&idx=1&sn=929c03c9ada2c479613389feec143737)

2025-07-02 12:03:01



### [普通人用-Gemini-CLI-提效的-1-万种方法！藏师傅保姆级教程](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247490535&idx=1&sn=2aaf49fa76931ecffc76fc8546bddf86)

2025-07-02 09:08:00



### [9B"小"模型干了票"大"的：性能超-8-倍参数模型，拿下-23-项-SOTA-|-智谱开源](https://www.qbitai.com/2025/07/303714.html)

2025-07-02 05:04:17



### [跟着台大李宏毅老师学：别让推理模型想太多](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247708859&idx=1&sn=d8cc610ef62da76134dd2045edd91508)

2025-07-01 15:02:27



### [社区供稿-|-阿里国际发布：Ovis-U1-统一的多模态理解与生成模型](https://mp.weixin.qq.com/s?__biz=Mzk0MDQyNTY4Mw==&mid=2247494939&idx=1&sn=fff111b18699b24ba9ca3f07b20a839e)

2025-07-01 13:30:30



### [Exa-如何运用-LangGraph-和-LangSmith-构建互联网研究多代理系统](https://blog.langchain.com/exa/)

2025-07-01 04:29:33



### [microsoft/vscode-copilot-chat](https://simonwillison.net/2025/Jun/30/vscode-copilot-chat/#atom-everything)

2025-06-30 21:08:40



### [RAG-终极框架！港大开源-RAG-Anything：统一多模态知识图谱](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652605459&idx=3&sn=7711cfc9894db87a6b9fed03942f8f3d)

2025-06-30 05:06:39



### [比女皇报告还炸裂！67-页-AI-深度调研刷屏，全球-LLM-大决战真正开始](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652605459&idx=2&sn=30211bab3e760c987798d20019704672)

2025-06-30 05:06:00



### [百度文心大模型-4.5-系列正式开源-同步开放-API-服务](https://www.qbitai.com/2025/06/303183.html)

2025-06-30 03:25:51



### [本地模型接入本地-MCP-实践！保姆教程来了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247708725&idx=1&sn=58cdce1f74623c900af1c28a9ae077f4)

2025-06-29 14:41:00



### [2025-过去一半了，-AI-带给我的-9-个-Aha-Moments](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649094876&idx=1&sn=26c46825e7e33ac971a4648a9767b7ad)

2025-06-29 13:03:21



### [狂揽-23.9k-stars！超棒的开源-LLM-资源列表](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247488442&idx=1&sn=2878169dfee51f3e270b1e2fb7353c74)

2025-06-29 12:41:24



### [拯救-P-图废柴，阿里上新多模态模型-Qwen-VLo！人人免费可玩](https://www.qbitai.com/2025/06/302859.html)

2025-06-28 04:51:17



### [一文读懂向量数据库，原理到应用全解析！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247708621&idx=1&sn=92ff08240b4abd5153aa377d2219ac41)

2025-06-27 15:30:52



### [3-万-Star！谷歌免费-AI-编程工具-Gemini-CLI-到底香在哪？附详细安装教程](https://mp.weixin.qq.com/s?__biz=MzAwODIyOTQ4Mw==&mid=2649444040&idx=1&sn=d483146354419ac0a35f82ab1c9fab41)

2025-06-27 10:16:31



### [谷歌-AI-试穿神器真神了！上传照片秒出-OOTD，视频效果和照镜子没区别](https://www.qbitai.com/2025/06/302795.html)

2025-06-27 08:47:54



### [音画同步，AI-视频也能有完美「原声音」，可灵-AI-刚上线的！-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-27-12)

2025-06-27 08:43:11



### [腾讯混元首款开源混合推理-MoE-模型发布，性能优异，激活参数仅-13B](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247494977&idx=1&sn=ca8c9dc82eb470ea2f7096ab67339706)

2025-06-27 08:18:00



### [谷歌开源-Gemma-3n：2G-内存就能跑，100-亿参数内最强多模态模型-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-27-2)

2025-06-27 02:27:45



### [与技术谈实现，与客户谈价值，与高管谈钱！硅谷顶级产品专家亲述生存法则](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247587575&idx=1&sn=0de0b760604652fedff32c2186a562f4)

2025-06-27 01:55:39



### [做语音识别现在还能融-3000-万美金？海外顶级-VC-押注-AI-Native-的语音交互，下一个操作系统级的机会！](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488341&idx=1&sn=bef51e8481314e454fc3d48e3dea0080)

2025-06-27 01:21:00



### [A16z-最新观察：速度只是入场券，AI-应用真正赢在这-4-条护城河](https://mp.weixin.qq.com/s?__biz=MzkyNTY1MjE2OA==&mid=2247490110&idx=1&sn=22587b109596189aa05f575b9633dcbe)

2025-06-26 10:59:00



### [免费、开源！谷歌-Gemini-CLI-彻底火了，平替-Claude-Code-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-26-6)

2025-06-26 05:04:38



### [Jina-Embeddings-V4:-为搜索而生，多模态多语言向量模型](https://mp.weixin.qq.com/s?__biz=MzkyODIxMjczMA==&mid=2247502627&idx=1&sn=6acd3d4556ba9f5e0355a3d3baa4f47f)

2025-06-26 02:10:23



### [AI-时代最大的“幻觉”：我们有了最强工具，却正在失去定义真问题的能力](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247587563&idx=1&sn=57d8bb80bbe51829d052aa0860f6eb47)

2025-06-26 01:18:00



### [上周-AI-动态-#-313---合理使用获胜，Gemini-2.5-Flash-Lite，MiniMax-M1，特斯拉-机器人出租车](https://lastweekin.ai/p/anthropics-copyright-case-gemini)

2025-06-25 23:48:11



### [MiniMax-M1-技术报告解读](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247554055&idx=1&sn=83e84bbd194f704a5bc9e60a75c48708)

2025-06-25 16:01:00



### [录音笔的终结者，还是-AI-时代的又一个“美丽废物”？深度体验出门问问-TicNote](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247490324&idx=1&sn=445ebe5e9e3e93e5ccf7f82d8f2cee31)

2025-06-25 11:56:00



### [万字演讲：Dify-插件如何助力-AI-Agent-应用开发？](https://mp.weixin.qq.com/s?__biz=Mzg5MDkyOTY3NA==&mid=2247486878&idx=2&sn=b1582e9a4cd414251f7cc3aa1e4e6c59)

2025-06-25 09:59:00



### [使用-Amazon-Bedrock-构建智能多代理业务助手-|-亚马逊云科技](https://aws.amazon.com/blogs/machine-learning/build-an-intelligent-multi-agent-business-expert-using-amazon-bedrock/)

2025-06-25 08:53:54



### [提示词工程、RAG-之后，LangChain：上下文工程开始火了！-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-25-5)

2025-06-25 05:03:59



### [Seed1.6-系列模型技术介绍](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247492056&idx=1&sn=6c8be03406f7907fce4b02f8ef0aa74f)

2025-06-25 02:32:58



### [隐藏在-Google-Labs-里的-5-个神级-AI-应用。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647672606&idx=1&sn=6522603e7228a33506a58417b5e5e669)

2025-06-25 01:03:00



### [使用-Claude-Artifacts-创建-AI-驱动的应用——无需编程](https://www.anthropic.com/news/build-artifacts)

2025-06-24 16:00:00



### [多模态融合，极致精度——PP-ChatOCRv4-重磅发布，文档关键信息抽取新标准！](https://mp.weixin.qq.com/s?__biz=MzI5NzUyMzM1Mg==&mid=2247654846&idx=2&sn=99d89640f1f7c79c28f53faf3340af14)

2025-06-24 10:01:00



### [NewDay-通过生成式-AI-构建准确率超-90%-的客户服务智能助手-|-亚马逊云服务](https://aws.amazon.com/blogs/machine-learning/newday-builds-a-generative-ai-based-customer-service-agent-assist-with-over-90-accuracy/)

2025-06-24 07:22:50



### [从-5-次投资-Manus-肖弘聊起｜对谈真格合伙人刘元：识人心得进化](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649094494&idx=1&sn=ad43a2f2c07306ed77bcc00359a25b42)

2025-06-24 01:01:00



### [Phoenix.new：Fly-进入提示驱动应用开发领域的切入点](https://simonwillison.net/2025/Jun/23/phoenix-new/#atom-everything)

2025-06-23 18:42:02



### [“上下文工程”的兴起](https://blog.langchain.com/the-rise-of-context-engineering/)

2025-06-23 16:56:00



### [Dify-MCP-保姆级教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247708322&idx=1&sn=ebe7ac77b2e97596ab1f8d516da7c629)

2025-06-23 14:51:00



### [「势能」是-AI-产品的护城河-|-a16z-最新发文](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649094491&idx=1&sn=4a9102ec3dfc2baa8f29e9f7f9b8a4ee)

2025-06-23 07:38:00



### [继-Cursor、Devin-和-Claude-Code-之后，又一匹-AI-coding-黑马正在快速崛起](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247488205&idx=1&sn=36bbcaf2c71f9aeb9bc57c16cfcb4643)

2025-06-23 00:21:00



### [从-RLHF、PPO-到-GRPO-再训练推理模型，这是你需要的强化学习入门指南-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-22-3)

2025-06-22 12:22:41



### [魔搭社区模型速递（6.14-6.21）](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504484&idx=1&sn=1be4f6f43d2106276ceb9acc01286e23)

2025-06-22 07:58:00



### [只改-2-行代码，RAG-效率暴涨-30%！可扩展至百亿级数据规模应用](https://www.qbitai.com/2025/06/299932.html)

2025-06-21 06:41:28



### [模型即-Agent，Kimi-Researcher（深度研究）开启内测](https://mp.weixin.qq.com/s?__biz=Mzk0NDU1MDkyNg==&mid=2247487216&idx=1&sn=06fb879173034e39c1a0abc9dccda32f)

2025-06-20 15:31:00



### [我给豆包，加了个绿色按钮...-由此，聊聊人机协作的设计](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247502330&idx=1&sn=ef67dc7581eac825cb62069a0fc8da39)

2025-06-20 12:49:00



### [拿了火星图片的华为云盘古大模型，这样在地球落地](https://www.qbitai.com/2025/06/299702.html)

2025-06-20 11:07:43



### [Midjourney-V1-视频模型来了，AI-视频赛道又有卷王？](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247489427&idx=1&sn=2672140ae2f4b55a8f910b5e46cb527c)

2025-06-19 16:28:00



### [480P-的元宇宙入口：Midjourney-不是在做视频，是在造"任意门"](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247490157&idx=1&sn=b0da2968512eebdb501fa799e8deea44)

2025-06-19 08:20:00



### [信息过载时代，如何真正「懂」LLM？从-MIT-分享的-50-个面试题开始-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-18-9)

2025-06-18 07:03:23



### [我用-MiniMax-Agent-做-PPT，实在太爽了](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653720039&idx=1&sn=2968e9293f2e484eaf3efa8c8061edbe)

2025-06-17 11:40:00



### [同一天开源新模型，一推理一编程，MiniMax-和月之暗面开卷了-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-17-5)

2025-06-17 04:02:19



### [MiniMax-深夜开源首个推理模型-M1，这次是真的卷到-DeepSeek-了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647672388&idx=1&sn=f2bac1a7fa6510401364d7f056fa31ae)

2025-06-17 01:01:00



### [Day-1/5：MiniMax-M1，全球首个开源大规模混合架构的推理模型](https://mp.weixin.qq.com/s?__biz=MzkzMTUxOTY1Mw==&mid=2247487316&idx=1&sn=3728e4f6f892be3f1f9e5d566a719f0a)

2025-06-17 00:59:00



### [Gemini-2.5：我们的思维模型系列更新](https://deepmind.google/discover/blog/gemini-25-updates-to-our-family-of-thinking-models/)

2025-06-17 00:00:00



### [如何以及何时构建多智能体系统](https://blog.langchain.dev/how-and-when-to-build-multi-agent-systems/)

2025-06-16 14:52:10



### [上周-AI-动态-#-312---Meta-的超级智能实验室，-Anthropic-和-Midjourney-被起诉](https://lastweekin.ai/p/last-week-in-ai-312-metas-superintelligence)

2025-06-16 14:02:55



### [AI-助手的致命三要素：私有数据、不受信任的内容和外部通信](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/#atom-everything)

2025-06-16 13:20:43



### [近期必读！Devin-VS-Anthropic-的多智能体构建方法论](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247490018&idx=1&sn=163be535e26e7c598fb0f9c5ed92c6ee)

2025-06-15 08:03:00



### [《人类简史》作者怒怼硅谷：智能≠真理，AI-正在走偏！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652601816&idx=3&sn=5bc12a97a4ca84997e8d9c3eb6d37753)

2025-06-15 05:31:00



### [全方位实测首个-AI-原生浏览器！618-比价、写高考作文…网友：再见-Chrome](https://www.qbitai.com/2025/06/294864.html)

2025-06-15 04:50:31



### [多智能体在「燃烧」Token！Anthropic-公开发现的一切-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-14-5)

2025-06-14 12:50:27



### [苹果《思考的错觉》再挨批，Claude-与人类共著论文指出其三大关键缺陷-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-14-4)

2025-06-14 12:45:24



### [LLM-代理防提示注入设计模式](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/#atom-everything)

2025-06-13 13:26:43



### [围城：模型困局、垂类竞速与-Agent-逐鹿｜赛博月刊-2506](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247502142&idx=1&sn=d8145537a0c408eacc3849b1105a442b)

2025-06-13 11:05:00



### [Prompt-三则（3）](https://mp.weixin.qq.com/s?__biz=MzkxMzc1NzM1Mw==&mid=2247484745&idx=1&sn=717d162019a01b2f646241b8f95887e8)

2025-06-13 08:41:00



### [我的-AI-工具箱：13-款-AI-神器，多数每天在用。附实用教程](https://mp.weixin.qq.com/s?__biz=MzAwODIyOTQ4Mw==&mid=2649443807&idx=1&sn=c001bfdfe5ec47cd5ed1c5f32c16c53b&subscene=0)

2025-06-13 01:04:00



### [深度分析｜AI-客服崛起下，老牌巨头-Intercom-如何完成一场-AI-First-的自我重构](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487988&idx=1&sn=f312f91c5e8577604dcda6496a62c839&subscene=0)

2025-06-12 23:57:00



### [决定-AI-产品成功的隐藏指标](https://blog.langchain.dev/the-hidden-metric-that-determines-ai-product-success/)

2025-06-12 15:24:39



### [从「帮我搜一下」到「帮我搞定吧」｜深度实测纳米-AI-超级搜索智能体](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649094217&idx=1&sn=bc51bb892ce517dd3f97f5968326308a)

2025-06-12 09:39:00



### [从高考到实战，豆包大模型交卷了-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-12-9)

2025-06-12 06:53:46



### [通义实验室最新成果-WebDancer：开启自主智能-Deep-Research-的新时代-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-12-8)

2025-06-12 06:40:00



### [刚刚，LeCun-亲自出镜，Meta-推出新世界模型！-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-12-3)

2025-06-12 02:36:15



### [Qwen3-Embedding-技术报告解读](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650449150&idx=2&sn=81a430b3277812f977a02bbdf1717122)

2025-06-12 01:54:00



### [Seedance-1.0-视频生成模型技术报告公开](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247491995&idx=1&sn=f13b4aca85af330f81442ee7e9badbeb)

2025-06-11 04:23:00



### [一手评测-Seedance-1.0-pro，字节首次登顶视频大模型竞技场的大杀器来了。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647671934&idx=1&sn=6fe150678097e7475e1a9c60e952ec5a&subscene=0)

2025-06-11 03:36:00



### [刚刚，OpenAI-正式发布-o3-pro！奥特曼激动更新博客：温和的奇点-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-11-3)

2025-06-11 02:24:43



### [多智能体架构的基准测试](https://blog.langchain.dev/benchmarking-multi-agent-architectures/)

2025-06-11 01:40:14



### [MCP-奇点降临：企业工作流迎来史诗级进化](https://mp.weixin.qq.com/s?__biz=Mzg2ODkwMDI1MQ==&mid=2247485122&idx=1&sn=d04e39bd6ed5e71ce3b18a1faa4301f8&subscene=0)

2025-06-10 10:29:00



### [0.5B-以小搏大拿下端侧模型新-SOTA：4090-可跑，长文本处理-5-倍常规加速丨清华&amp;面壁开源](https://www.qbitai.com/2025/06/292581.html)

2025-06-10 07:48:29



### [MiniCPM-4.0-技术报告：端侧速度的奔涌，是模型的自我-Rag](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247501827&idx=1&sn=5c183ffecd971e718577175fb8134be8&subscene=0)

2025-06-09 12:15:00



### [开启端侧长文本时代！面壁全新架构，让小钢炮最快提升-220-倍-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-09-11)

2025-06-09 08:18:56



### [即梦智能参考-3.0：海报设计新革命，案例+提示词来了！](https://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247489065&idx=1&sn=6698b9b8feb3e58cc578df671c9dff2e&subscene=0)

2025-06-07 12:05:00



### [从今天起，奶奶也能一句话做出爆款设计了｜即梦-AI-图片-3.0-智能参考指南](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247489820&idx=1&sn=123539a4d846cabefafafe9d3e67da8c)

2025-06-06 10:54:00



### [图灵巨擘-RL-教父齐聚，机器人秀拳脚嗨翻全场！「悟界」首发引爆物理-AGI](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652599499&idx=1&sn=f18d2263b140302bf32cd53e913b78f6)

2025-06-06 10:52:00



### [Amazon-Bedrock-+-Whisper：构建高效无服务器音频摘要方案-|-亚马逊云科技](https://aws.amazon.com/blogs/machine-learning/build-a-serverless-audio-summarization-solution-with-amazon-bedrock-and-whisper/)

2025-06-06 09:34:31



### [基于-Qwen3-的-Embedding-和-Rerank-模型系列，开源！](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504222&idx=1&sn=1343b51c86a19973721af089295192f3)

2025-06-06 08:58:00



### [100-镜实测即梦-3.0-新功能“看图改图”，一致性精细到头发丝级了](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247496396&idx=1&sn=d1c06c3529c8a7490fbdc23eba32e771)

2025-06-06 06:34:00



### [深夜突袭！谷歌-Gemini-2.5-Pro-更新蝉联榜一：推理超越-o3，编程超越-opus4-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-06-3)

2025-06-06 06:13:43



### [设计驱动产品增长：让用户上瘾的-App-背后，都藏着这个不为人知的设计秘诀](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487861&idx=1&sn=af96644b5aee13e2f4f3db47b5b8273a)

2025-06-06 00:34:00



### [Qwen-家族再上新！](https://mp.weixin.qq.com/s/utRrkFADVdW25I_KpBtngA)

2025-06-06 00:00:00



### [即梦图片-3.0-又重磅更新，这可能是对普通人最有用的一次。](https://mp.weixin.qq.com/s/o_G7ZUKsf7CoYnJeMZLriQ)

2025-06-06 00:00:00



### [图像编辑模型-SeedEdit-3.0-发布！更强保持力，更高可用率](https://mp.weixin.qq.com/s/kFeUSeC6U0L2wkWXjYzREA)

2025-06-06 00:00:00



### [ScreenSuite---最全面的-GUI-Agent-评估套件！](https://huggingface.co/blog/screensuite)

2025-06-06 00:00:00



### [Cursor-迎来史诗级更新，关于-Cursor-1.0.0-版本，这里有你需要知道的一切！](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247485450&idx=1&sn=11cc6d081b05b10f14949d5d794c8820)

2025-06-05 05:06:00



### [DeepSeek-R1-更新，AI-的能源困境，Agent-遭受钓鱼攻击等等...](https://www.deeplearning.ai/the-batch/issue-304)

2025-06-04 15:07:10



### [GPT-4o-连验证码都解不了？？SOTA-模型成功率仅-40%](https://www.qbitai.com/2025/06/290771.html)

2025-06-04 09:04:02



### [Gemini-2.5-的高级音频对话和生成能力](https://deepmind.google/discover/blog/advanced-audio-dialog-and-generation-with-gemini-25/)

2025-06-03 16:00:01



### [ChatGPT-为什么越来越“懂你”？一文解析它背后的记忆机制](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247587116&idx=1&sn=f3deec1f1f8ab60356867b1eb7d0df14&subscene=0)

2025-06-03 11:01:00



### [对普通人最有用的一次！藏师傅教你用-FLUX-Kontext-解决一切图片问题](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247489674&idx=1&sn=c89dc225f71c48e017df28a8dca6ac39)

2025-06-03 06:53:00



### [单卡也能跑万帧！智源发布-Video-XL-2，速度、效果、长度全拉满](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652598683&idx=2&sn=a89c89c9bc7e75b02175740382737c59)

2025-06-03 04:06:00



### [SmolVLA：基于-LeRobot-社区数据训练的高效视觉-语言-动作模型](https://huggingface.co/blog/smolvla)

2025-06-03 00:00:00



### [姚顺雨提到的「AI-下半场」，产品评估仍被误解-｜-机器之心](https://www.jiqizhixin.com/articles/2025-06-02-2)

2025-06-02 14:37:08



### [六大主流-Agent-横测，能打的只有两个半](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247496282&idx=1&sn=dbeb5a026e6dd93455e3afb849069b8e)

2025-06-02 06:05:28



### [近期必读，Mary-Meeker-340-页-PPT-分析-AI-现状和未来](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247489648&idx=1&sn=8f7e356e24ca4526c237153af686184c)

2025-06-01 04:37:00



### [专治-AI-生图「人脸崩坏」，8-倍速碾压-GPT！新版-FLUX.1-多方位刷新-SOTA](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652597943&idx=2&sn=2a093cdb7496038d126020d768ec408b)

2025-05-30 04:31:00



### [RAG-挑战赛冠军方案解析：从数据解析到多路由器检索的工程实践，推荐阅读！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247707431&idx=1&sn=1e9243aa7868e0dce9d1b615eaa5c70f)

2025-05-29 14:36:00



### [DeepSeek-R1-0528：小更新大升级](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247504007&idx=1&sn=317f733e521489bc8557a1ad6e81fb11)

2025-05-29 14:13:00



### [DeepSeek-R1-更新，思考更深，推理更强](https://mp.weixin.qq.com/s/U5fnTRW4cGvXYJER__YBiw)

2025-05-29 00:00:00



### [准确率-92.7%逼近-Claude-3.5、成本降低-86%，开源代码定位新神器-LocAgent-来了-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-28-11)

2025-05-28 13:25:47



### [Claude-4-提升代码生成能力，深势科技-560-万美元-V3-模型构建方案，谷歌-I/O-开发者大会综述，以及更多...](https://www.deeplearning.ai/the-batch/issue-303)

2025-05-28 12:55:27



### [突破长上下文处理极限：通义实验室开源发布-QwenLong-L1-与-QwenLong-CPRS-双模型](https://mp.weixin.qq.com/s?__biz=MzkxNTM5NTg2OA==&mid=2247503988&idx=1&sn=a007d9e9f6c23e007bf2cdefb3c6c4d8)

2025-05-28 12:18:00



### [Seed-Research｜理解与生成统一模型-BAGEL-开源，All-in-One-Model！](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247491825&idx=1&sn=3b922db27b7ac01a9f24cd5add9ceee1&subscene=0)

2025-05-28 09:17:00



### [微软-CEO-萨提亚·纳德拉：智能体即产品，SaaS-已死？](https://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247587038&idx=1&sn=131e4218f2a8a3e9dd559579b5232c9a)

2025-05-27 12:20:00



### [Claude：拆书](https://mp.weixin.qq.com/s?__biz=MzkxMzc1NzM1Mw==&mid=2247484706&idx=1&sn=c586c67edf16307bb5090aba31a9ef5d)

2025-05-27 10:23:00



### [阿里开源长文本深度思考模型！渐进式强化学习破解长文本训练难题](https://www.qbitai.com/2025/05/288372.html)

2025-05-27 07:08:28



### [从-0-到月入-10-万美金：一个人如何在-9-个月内打造-AI-视频的现金印钞机](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487719&idx=1&sn=4c23000967acd388a31f0472cc743085)

2025-05-27 01:36:00



### [这样更公平：用-jina-reranker-m0-为多模态文档打分重排](https://mp.weixin.qq.com/s?__biz=MzkyODIxMjczMA==&mid=2247502562&idx=1&sn=256e1842e17579b7330402199dde1d2b)

2025-05-27 00:18:00



### [剖析-Claude-4：系统提示中的秘密](https://simonwillison.net/2025/May/25/claude-4-system-prompt/#atom-everything)

2025-05-25 13:45:28



### [字节把-GPT-4o-级图像生成能力开源了！](https://www.qbitai.com/2025/05/287561.html)

2025-05-24 07:39:12



### [Anthropic-API-智能体构建新功能发布](https://www.anthropic.com/news/agent-capabilities-api)

2025-05-24 00:58:12



### [AI-实践：使用-Imagen-4-和-Gemini-2.5-Flash-从网站内容生成图像](https://www.firecrawl.dev/blog/website-to-image-imagen4-gemini-firecrawl-technical)

2025-05-23 20:35:13



### [MCP-+-数据库，一种比-RAG-检索效果更好的新方式！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247707125&idx=1&sn=eff5620ddd03c572fbf28be33088befa)

2025-05-23 15:03:00



### [最强编码模型-Claude-4！7-小时不间断写代码，连玩-24-小时宝可梦，GitHub-已选为-Copilot-底层模型](https://www.qbitai.com/2025/05/286247.html)

2025-05-23 00:45:38



### [AI-编程新王-Claude-4，深夜震撼登基！连续编码-7-小时，开发者惊掉下巴](https://mp.weixin.qq.com/s/wipv2gsnakKxbcjnWuuBxA)

2025-05-23 00:00:00



### [腾讯混元-TurboS-技术报告首次全公开：560B-参数混合-Mamba-架构，自适应长短链融合](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247639537&idx=2&sn=4d18d532139f9da78fe1ee0bdfde9d60)

2025-05-22 19:58:00



### [12-秒生成-1-万-token！谷歌推出文本「扩散模型」Gemini-Diffusion，研究员：演示都得降速看](https://www.qbitai.com/2025/05/286066.html)

2025-05-22 07:26:27



### [腾讯混元-TurboS-技术报告首次全公开：560B-参数混合-Mamba-架构，自适应长短链融合](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247494801&idx=1&sn=691ef250158cedfefe76281dfc014858&subscene=0)

2025-05-22 07:03:00



### [奥特曼-64-亿美元联手强纳肾：OpenAI-冲刺硬件-iPhone-时刻](https://www.qbitai.com/2025/05/286007.html)

2025-05-22 03:31:45



### [深度分析-Lovable：拆解-6-个月实现-5000-万美金-ARR-的方法论](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487620&idx=1&sn=37406a56b140ad85d5ecf292a6185c8e)

2025-05-22 01:31:00



### [Claude-4：AI-模型的全新突破](https://www.anthropic.com/news/claude-4)

2025-05-21 16:00:00



### [深度体验飞书-AI-新功能，可能是-2025-最「真实能用」的一次-AI-落地](http://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649093587&idx=1&sn=f6251779b6eae29fd9aad1207f339d4b)

2025-05-21 05:48:00



### [AI-若解决一切，我们为何而活？对话《未来之地》《超级智能》作者-Bostrom-|-AGI-技术-50-人](http://mp.weixin.qq.com/s?__biz=Mzg4NDQwNTI0OQ==&mid=2247586947&idx=1&sn=9de14a545265df2eac93ae81634c7bf0)

2025-05-21 03:00:00



### [融资-500-万美金，AI-Agent-时代的-Stripe-来了](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487586&idx=1&sn=f1eaa36ba40ceecae309b3d277aa69b4&subscene=0)

2025-05-21 02:06:00



### [一文看懂-2025-Google-I/O-开发者大会---250-刀-Ultra-会员、Veo3、Imagen4-等等全线开花。](https://mp.weixin.qq.com/s/LyeqPHI24AAP3DWG4amaVw)

2025-05-21 00:00:00



### [Qwen3-技术报告解读](http://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247553848&idx=1&sn=fae137c400736a5090450dc8d18f0ec9)

2025-05-20 16:01:00



### [首款无限-Agent-Neo-深度实测，出道两年半的-AI-转正了](http://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247495782&idx=1&sn=99869007a0cc85252dbedc8af2404f8e)

2025-05-20 15:55:00



### [Agent-大爆发！微软一晚上发布-50-个新东西！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247706999&idx=1&sn=8c7be8fa9b1774d403df2917e669de26)

2025-05-20 14:01:00



### [代码、多模态检索全面登顶-SOTA！智源-BGE-向量模型三连击，并全面开放-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-20-9)

2025-05-20 06:21:58



### [Gemma-3n-预览版发布：强大、高效、专为移动平台打造的人工智能](https://deepmind.google/discover/blog/announcing-gemma-3n-preview-powerful-efficient-mobile-first-ai/)

2025-05-20 00:00:00



### [华为+DeepSeek，推理性能创新高！技术报告也公布出来了](https://www.qbitai.com/2025/05/284713.html)

2025-05-19 05:22:26



### [拆解-Bible-Chat-AI：简单套壳如何在-24-个月从-0-做到月入-30-万美元](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487572&idx=1&sn=a69117c8511c06760f2cd225d9fc6a52)

2025-05-19 01:42:00



### [刚刚！北大校友-Lilian-Weng-最新博客来了：Why-We-Think](http://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247553838&idx=1&sn=524c20b40dd2c7781cdd1508788db098)

2025-05-18 16:01:00



### [适合设计-Agent-的提示词，能让-Lovart-作图更好看更高效！附邀请链接](http://mp.weixin.qq.com/s?__biz=MzkxNzYzODgwNw==&mid=2247487339&idx=1&sn=e04d092ef76152870a179ea80481440f)

2025-05-17 15:11:00



### [刚刚，OpenAI-最强编程智能体上线-ChatGPT-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-17-3)

2025-05-17 11:08:18



### [成立一年估值-2.5-亿美元，这款-AI-笔记产品要重新定义我们的第二大脑](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487533&idx=1&sn=9b5da3d7385601a035d496cafbec0270)

2025-05-17 01:16:00



### [Claude:-追问](http://mp.weixin.qq.com/s?__biz=MzkxMzc1NzM1Mw==&mid=2247484673&idx=1&sn=5412b92885a1b57570883749b2b83bea)

2025-05-16 14:41:00



### [大型语言模型应用开发实战](https://simonwillison.net/2025/May/15/building-on-llms/#atom-everything)

2025-05-15 12:25:54



### [梁文锋署名-DeepSeek-新论文：公开-V3-大模型降本方法](https://www.qbitai.com/2025/05/283660.html)

2025-05-15 08:48:05



### [AI-语音的-Her-Moment:-个性化交互达到临界点](http://mp.weixin.qq.com/s?__biz=MzkzMTUxOTY1Mw==&mid=2247487303&idx=1&sn=17f305727aa384e0d4d23548ca6910a6)

2025-05-15 08:07:00



### [刚刚，DeepMind-通用科学智能体-AlphaEvolve-突破数学极限，陶哲轩合作参与-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-15-3)

2025-05-15 06:32:19



### [LangGraph-平台正式发布：部署和管理长期运行、有状态-Agent-](https://blog.langchain.dev/langgraph-platform-ga/)

2025-05-15 05:52:27



### [AlphaEvolve：基于-Gemini-的高级算法设计智能体](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)

2025-05-14 14:59:12



### [多模态上新｜阶跃星辰开源-3D-大模型-Step1X-3D](http://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247485684&idx=1&sn=8672972b947196abfa28d4ba56a68189)

2025-05-14 07:44:00



### [Qwen3-家族训练秘籍公开：思考/非思考融进一个模型，大模型蒸馏带动小模型](https://www.qbitai.com/2025/05/282485.html)

2025-05-14 07:34:16



### [RAG-系统设计：揭秘语义搜索被低估的核心价值与-KG-驱动的架构选型策略](http://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247639036&idx=2&sn=374549b625d449cf9d137783ae038dd0)

2025-05-14 05:49:00



### [字节最强多模态模型登陆火山引擎！Seed1.5-VL-靠-20B-激活参数狂揽-38-项-SOTA-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-14-3)

2025-05-14 05:40:07



### [Claude1.7-万系统提示词全网刷屏！Karpathy-锐评：LLM-缺乏关键范式](https://www.qbitai.com/2025/05/282200.html)

2025-05-13 08:34:17



### [Seed-VLM-技术报告首次公开：图像、视频、GUI、Game-完全体](https://mp.weixin.qq.com/s?__biz=MzkzMDY5MzYxNg==&mid=2247491739&idx=1&sn=c89b29424e27d777cbe4647de1bd52ef&subscene=0)

2025-05-13 06:09:00



### [一手实测深夜发布的世界首个设计-Agent---Lovart。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647671036&idx=1&sn=21f4cf60b26ecdf9dae03ce4520d52bb&subscene=0)

2025-05-13 01:02:00



### [Inference-Endpoints-上的极速-Whisper-转录](https://huggingface.co/blog/fast-whisper-endpoints)

2025-05-13 00:00:00



### [Claude：Profile-and-Preference](https://mp.weixin.qq.com/s?__biz=MzkxMzc1NzM1Mw==&mid=2247484668&idx=1&sn=9a226592b989f1887083fc612559f01f&subscene=0)

2025-05-12 14:39:00



### [视觉语言模型（更好、更快、更强）](https://huggingface.co/blog/vlms-2025)

2025-05-12 00:00:00



### [黄仁勋放话：英伟达全员拥抱智能体！](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652593095&idx=2&sn=78043090438b28ecc36dba721e9aec29&subscene=0)

2025-05-11 04:34:00



### [谷歌发-76-页智能体白皮书！你的「AI-替身」已上线](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652593095&idx=3&sn=0f3eaddbbab7aad9b43473bd4d88817e&subscene=0)

2025-05-11 04:34:00



### [鹅厂开源视频生成大杀器！参考图主体精准复刻，还能编辑现有视频](https://www.qbitai.com/2025/05/281356.html)

2025-05-09 13:37:55



### [喝下这一碗模型汤，掌握向量模型的训练秘方](https://mp.weixin.qq.com/s?__biz=MzkyODIxMjczMA==&mid=2247502549&idx=1&sn=c18b359ec21147998ea41a877f079aa9&subscene=0)

2025-05-09 10:31:00



### [刚刚，ChatGPT-的深度研究可以连接-GitHub-了！网友：这是真·RAG](https://www.qbitai.com/2025/05/281102.html)

2025-05-09 00:30:05



### [2-分钟玩转-HeyGen-最新模型：一张照片+一句话，秒出-AI-分身！超逼真！-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-08-10)

2025-05-08 09:15:56



### [设计师的-ChatGPT-时刻：Figma-这次把“设计即代码”玩成现实](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247488883&idx=1&sn=a98c7ea0313b5a098c5166430ac0404a&subscene=0)

2025-05-08 08:55:00



### [神仙打架，Manus-之后的新玩家们｜赛博月刊-2504](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247501531&idx=1&sn=47df3c2d4afa91988a232ccfe19891c0&subscene=0)

2025-05-08 07:38:00



### [红杉美国的最新内部分享：如何掘金-AI-的万亿美元机会](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487428&idx=1&sn=bc38b5c6da15446e9be7a54c46bdb224&subscene=0)

2025-05-08 02:10:00



### [RPA+AI，才是真正能让你躺平的自动化真神。](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA==&mid=2647670903&idx=1&sn=1b434a9d73ab6d6c118aee51136a8424&subscene=0)

2025-05-08 01:03:00



### [ChatGPT-谄媚用户，Qwen3-挑战-DeepSeek-R1，强生公司发布人工智能战略，及其他](https://www.deeplearning.ai/the-batch/issue-300)

2025-05-07 15:09:20



### [本地部署大模型实现扫描版-PDF-文件-OCR-识别，笔记本可跑](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247705946&idx=1&sn=c80fb1b9428844df370e280803fb7eaf&subscene=0)

2025-05-07 14:21:00



### [YC-合伙人最新观察：AI-应用的困境不在模型能力，而是产品设计](https://mp.weixin.qq.com/s?__biz=MzkyNTY1MjE2OA==&mid=2247489634&idx=1&sn=edc837ecdbd60c792c895cf80890b1e4&subscene=0)

2025-05-07 11:15:00



### [万字长文带你读懂强化学习，去中心化强化学习又能否实现？-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-07-5)

2025-05-07 05:30:50



### [Gemini-2.5-Pro-登顶三冠王！AI-最强编程屠榜，全面碾压-Claude-3.7](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652591869&idx=1&sn=37f779f3ae300a6e551bdc41875c4c06&subscene=0)

2025-05-07 04:03:00



### [刚刚，Gemini-2.5-Pro-升级，成编程模型新王](https://www.jiqizhixin.com/articles/2025-05-07-2)

2025-05-07 02:21:53



### [谷歌-ADK-人工智能代理构建指南](https://www.firecrawl.dev/blog/google-adk-multi-agent-tutorial)

2025-05-06 18:35:09



### [微软正式开源-UFO²，Windows-桌面迈入「AgentOS-时代」-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-06-13)

2025-05-06 08:17:00



### [一图展示全部信息：提示词-+-Figma-十秒精修，让长网页秒变封面（内有白嫖福利）](https://mp.weixin.qq.com/s?__biz=MzU0MDk3NTUxMA==&mid=2247488834&idx=1&sn=17a4b0ec3e00f45f29443e95e6f43971&subscene=0)

2025-05-06 08:10:00



### [总结-Lovable、Cursor、Bolt、PhotoRoom-等-AI-产品可复制的爆款设计](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487357&idx=1&sn=ebb7ba92bfd9570ecc131b11950421c4&subscene=0)

2025-05-05 03:17:00



### [让-GPT-4.1「头皮发麻的考试」！OpenAI-给大模型上强度，AI-能赢吗？](https://mp.weixin.qq.com/s/8VBV4Dc_hdslYn-uk8ZEYA)

2025-05-04 05:20:18



### [我整理了-10+提示词，这才是-Qwen3-的正确打开姿势](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653718812&idx=1&sn=f3f4f650a11b6630231c68c54ff06e7d&subscene=0)

2025-05-03 09:27:00



### [Last-Week-in-AI-#308---排行榜错觉，ChatGPT-过度奉承，Qwen-3，Ernie-X1](https://lastweekin.ai/p/last-week-in-ai-308-the-leaderboard)

2025-05-02 00:18:28



### [忘掉-AI，享受假期：我的烦恼越来越多，但我不烦恼了](https://mp.weixin.qq.com/s/x69IRmtmrRCAMQoVPqE12g)

2025-05-01 11:52:52



### [DeepSeek-开源-Prover-V2-强推理模型，网友：奥数从没这么简单过-｜-机器之心](https://www.jiqizhixin.com/articles/2025-05-01-5)

2025-05-01 10:49:21



### [一次示范就能终身掌握！让手机-AI-轻松搞定复杂操作丨浙大&amp;vivo-出品](https://www.qbitai.com/2025/05/279354.html)

2025-05-01 03:54:57



### [深夜突袭，DeepSeek-Prover-V2-加冕数学王者！671B-数学推理逆天狂飙](https://mp.weixin.qq.com/s/Dsn3iypDSpzUVC35XX8Z1A)

2025-05-01 01:30:37



### [OpenAI-的热门图像生成器，炙手可热的人工智能初创企业，更优的推荐，以及更多...](https://www.deeplearning.ai/the-batch/issue-299)

2025-04-30 16:06:59



### [Docker-万字教程：从入门到掌握](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247705250&idx=1&sn=80139792160e38252609a4a46cc8bf95&subscene=0)

2025-04-30 14:01:00



### [生产环境向量搜索部署指南](https://qdrant.tech/articles/vector-search-production/)

2025-04-30 00:00:00



### [Qwen3-开源发布：Think-Deeper，-Act-Faster！社区推理、部署、微调、MCP-调用实战教程来啦！](https://mp.weixin.qq.com/s/nfSfGjDBmzvgnk2AzMxFrQ)

2025-04-29 05:26:37



### [Qwen3-重磅开源！](https://mp.weixin.qq.com/s/NrS8SR9_FMq5GW-SJQPn8w)

2025-04-29 00:00:00



### [深夜突袭，阿里-Qwen3-登顶全球开源王座！暴击-DeepSeek-R1，2-小时狂揽-17k-星](https://mp.weixin.qq.com/s/t-3O-1lnSronDuLkcQ97aQ)

2025-04-29 00:00:00



### [一句话修图！阶跃星辰开源图像编辑模型-Step1X-Edit：精准理解+高保真！附-DiffSynth-框架推理教程](https://mp.weixin.qq.com/s/NeC6DrOsvO0_1H9KeBKp3w)

2025-04-28 04:50:28



### [用这套提示词，轻松搞定内容可视化](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653718703&idx=1&sn=f3268f74880ae491eb3fbbcbe19fc807&subscene=0)

2025-04-28 04:06:00



### [52-页-PPT，谷歌-Gemini-预训练负责人首次揭秘！扩展定律最优解](https://mp.weixin.qq.com/s/IB_Bum3Md5mafAaEVxk9QA)

2025-04-28 00:00:00



### [Devin-开发团队开源-DeepWiki，助你快速读懂所有-GitHub-代码库-｜-机器之心](https://www.jiqizhixin.com/articles/2025-04-27-9)

2025-04-27 11:03:42



### [研究-60-家-AI-代理公司，我总结了-AI-代理的-4-大定价模式](https://mp.weixin.qq.com/s/3l4M7_dCp30kjKygGBVpPw)

2025-04-27 11:01:28



### [毛骨悚然！o3-精准破译照片位置，只靠几行-Python-代码？人类在-AI-面前已裸奔](https://mp.weixin.qq.com/s/TTqMKe5SnaYwgmPPL_mpew)

2025-04-27 00:00:00



### [秒杀同行！Kimi-开源全新音频基础模型，横扫十多项基准测试，总体性能第一-｜-机器之心](https://www.jiqizhixin.com/articles/2025-04-26-6)

2025-04-26 07:36:07



### [OpenAI、谷歌等一线大模型科学家公开课，斯坦福-CS-25-春季上新！-｜-机器之心](https://www.jiqizhixin.com/articles/2025-04-26-5)

2025-04-26 07:32:44



### [两年-400-万用户，StressWatch-如何做到的？｜和-Patrick-聊找机会的方法论、弯路和-App-工厂](https://mp.weixin.qq.com/s/MnUYUcvdsqzUE0n4XxiBZA)

2025-04-25 14:01:30



### [英伟达开源「描述一切」模型，拿下-7-个基准-SOTA-｜-机器之心](https://www.jiqizhixin.com/articles/2025-04-25-11)

2025-04-25 10:19:48



### [2025-年构建-AI-代理的最佳开源框架](https://www.firecrawl.dev/blog/best-open-source-agent-frameworks-2025)

2025-04-25 00:05:05



### [Tiny-Agents：一个由-MCP-驱动的-50-行代码智能体](https://huggingface.co/blog/tiny-agents)

2025-04-25 00:00:00



### [音乐-AI-沙盒迎来新功能：创作之门向更多人敞开](https://deepmind.google/discover/blog/music-ai-sandbox-now-with-new-features-and-broader-access/)

2025-04-24 15:01:01



### [无需数据标注！测试时强化学习，模型数学能力暴增-|-清华&amp;上海-AI-Lab](https://www.qbitai.com/2025/04/276379.html)

2025-04-24 06:26:28



### [刚刚，OpenAI-最强图像生成-API-上线，一张图-1-毛-5！](https://mp.weixin.qq.com/s/l6y2q2fZtAKje7fWyKW9kw)

2025-04-24 00:00:00



### [RAG-作者：RAG-已死，RAG-万岁！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247705040&idx=1&sn=60b7792983d2e30a93fed5aceceb92e3&subscene=0)

2025-04-23 15:24:00



### [OpenAI-的五款新模型，Hugging-Face-的开源机器人，美国收紧对华-AI-芯片出口管制，以及更多...](https://www.deeplearning.ai/the-batch/issue-298)

2025-04-23 12:26:15



### [AI-编程半年流水暴涨-430%，真实消费数据揭秘-AI-付费江湖](https://mp.weixin.qq.com/s/4RCtzYQDo8XCLgyseQgW0A)

2025-04-23 10:40:07



### [沉浸式翻译再发神器，PDF-翻译终极解决方案，重要的是依然良心](https://mp.weixin.qq.com/s/3tUr8zoUStYaNl7GELe8Hw)

2025-04-23 08:32:51



### [AI-coding-的隐藏王者，悄悄融了-2-亿美金](https://mp.weixin.qq.com/s/4qf0kgp1924ZcUt19ay40Q?poc_token=HLgwD2ijeXR1z3PG3y4iphUXSnlc2M8M47rwAc4-)

2025-04-23 00:00:00



### [2025-年人工智能：前瞻与趋势](https://kelvinmu.substack.com/p/ai-in-2025-an-early-look-at-emerging)

2025-04-22 18:55:56



### [2025-年最佳预构建的企业级-RAG-平台](https://www.firecrawl.dev/blog/best-enterprise-rag-platforms-2025)

2025-04-22 18:05:04



### [142-页长文揭秘-DeepSeek-R1「思维大脑」！开启全新「思维链学」研究](https://mp.weixin.qq.com/s/6eVSwap0tZzoruzkMGWwQA)

2025-04-22 04:55:08



### [国产-Vidu-Q1-出道即顶流，登顶-VBench！吉卜力、广告大片、科幻特效全包了](https://mp.weixin.qq.com/s/uv0FEYBrZ7iPXi4TthK9yA)

2025-04-22 04:55:08



### [藏师傅-AI-编程全流程教学：Trae-重磅更新-MCP-和-Agent-能力](https://mp.weixin.qq.com/s/ADHNyGj17b4UOrHMb6w7WA)

2025-04-22 03:08:14



### [Qdrant-1.14---重排序支持与广泛的资源优化](https://qdrant.tech/blog/qdrant-1.14.x/)

2025-04-22 00:00:00



### [全球第一、全网低调，这个-AI-产品如何“闷声发大财”？](https://mp.weixin.qq.com/s/RMaVY5eux4BHu1M3bn1I8A)

2025-04-21 11:11:53



### [保姆级教程：正确使用「扣子空间」](https://mp.weixin.qq.com/s/lw-P-uUKPs3o_pdKqTlNnQ)

2025-04-21 10:17:33



### [Agent-框架思考指南](https://blog.langchain.dev/how-to-think-about-agent-frameworks/)

2025-04-20 20:14:24



### [LWiAI-播客-#207---GPT-4.1，-Gemini-2.5-Flash，-Ironwood，-Claude-Max](https://lastweekin.ai/p/lwiai-podcast-207-gpt-41-gemini-25)

2025-04-18 18:21:45



### [满血版-o3-探案神技出圈，OpenAI-疯狂暗示：大模型不修仙，要卷搬砖了！](https://www.jiqizhixin.com/articles/2025-04-18-21)

2025-04-18 12:40:00



### [Jeff-Dean-演讲回顾-LLM-发展史，Transformer、蒸馏、MoE、思维链等技术都来自谷歌](https://www.jiqizhixin.com/articles/2025-04-18-4)

2025-04-18 05:14:28



### [通义万相-2.1-首尾帧模型开源！细节真实生动+过渡丝滑，指令遵循表现出色！](https://mp.weixin.qq.com/s/ijzb-uRFgQb9e8FYDuJqeA)

2025-04-18 00:00:00



### [最新万字长文！强化学习之父联合谷歌-RL-副总裁：未来不是靠强化学习算法而是「经验流」](https://mp.weixin.qq.com/s/Pa21gCiG571j9fHBrENp1w)

2025-04-18 00:00:00



### [刚刚，豆包-1.5·深度思考模型上线，特供「视觉版本」，大模型多模态推理的时代真来了](https://www.jiqizhixin.com/articles/2025-04-17-29)

2025-04-17 12:49:33



### [清华学霸、OpenAI-姚顺雨：AI-下半场开战，评估将比训练重要](https://www.jiqizhixin.com/articles/2025-04-17-21)

2025-04-17 08:34:29



### [Last-Week-in-AI-#307---GPT-4.1，-o3，-o4-mini，-Gemini-2.5-Flash，-Veo-2](https://lastweekin.ai/p/last-week-in-ai-307-gpt-41-o3-o4)

2025-04-17 04:38:38



### [刚刚，OpenAI-发布最强推理模型-o3！图像深度思考首秀，开源编程智能体已揽-5k+star](https://www.jiqizhixin.com/articles/2025-04-17-3)

2025-04-17 02:52:05



### [可灵-AI-全球发布-2.0-模型，史上最强视觉模型来了！网友：人人都能手搓科幻片](https://www.jiqizhixin.com/articles/2025-04-17)

2025-04-17 02:35:34



### [OpenAI-震撼发布-o3/o4-mini，直逼视觉推理巅峰！首用图像思考，十倍算力爆表](https://mp.weixin.qq.com/s/g4dvXbt5a0dR4wBLOKLMAA)

2025-04-17 00:00:00



### [文本向量的长度偏差及其在搜索中的影响](https://mp.weixin.qq.com/s/ajEmX7POqHwdZkEJdZPTug)

2025-04-17 00:00:00



### [开源！](https://mp.weixin.qq.com/s/vLaWADGarHRBpSqa5UkM0A)

2025-04-17 00:00:00



### [ModelScope-魔搭-25-年-4-月发布月报](https://mp.weixin.qq.com/s/EMMDDD1SnaG3bgS8gpRn_w)

2025-04-17 00:00:00



### [谷歌发布-Gemini-2.5，模型上下文协议-MCP-获得动力，Sam-Altman-事件始末，以及更多...](https://www.deeplearning.ai/the-batch/issue-297)

2025-04-16 16:10:31



### [做-AI-产品两年，我得出的实操经验](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247637522&idx=2&sn=f4bdd05eace24d007f90fbfc2bd537d4&subscene=0)

2025-04-16 08:08:00



### [字节-Seedream-3.0-追平-GPT-4o-入文生图第一梯队！即梦、豆包全量上线，技术报告公开](https://www.jiqizhixin.com/articles/2025-04-16-5)

2025-04-16 06:54:32



### [迈向推理时代：900+篇参考文献揭示长链思维的前世今生，最全综述来了](https://www.jiqizhixin.com/articles/2025-04-16)

2025-04-16 05:28:45



### [Introducing-HELMET:-综合评估长文本语言模型](https://huggingface.co/blog/helmet)

2025-04-16 00:00:00



### [Gradio：超越传统-UI-库的-17-个理由](https://huggingface.co/blog/why-gradio-stands-out)

2025-04-16 00:00:00



### [英伟达含量为零！华为密集模型性能比肩-DeepSeek-R1，纯昇腾集群训练](https://www.qbitai.com/2025/04/274055.html)

2025-04-15 14:56:14



### [免费用！阿里通义大模型上新，超逼真音视频生成-SOTA！](https://www.jiqizhixin.com/articles/2025-04-15-6)

2025-04-15 05:28:05



### [智谱深夜开源新一代-GLM-模型，推理速度快-DeepSeek-R1-八倍，还启用了全新域名-Z.ai](https://www.jiqizhixin.com/articles/2025-04-15-4)

2025-04-15 04:08:13



### [刚刚，OpenAI-发布-GPT-4.1！全系支持百万-token-上下文，全方位碾压-GPT-4o-并且价格更低](https://www.jiqizhixin.com/articles/2025-04-15-2)

2025-04-15 02:58:45



### [推理模型性能比肩世界先进水平，智谱-GLM-开源模型系列迎来新成员，同时启用全球域名“z.ai”](https://mp.weixin.qq.com/s/pyeqH8jGvH_dVPmekOQ1VQ)

2025-04-15 00:57:51



### [成为一个「接地气」的-AI-创业者分几步？从-Google-X-研究员到做出-6-个月-100-万-ARR-的产品｜对谈-Vozo-创始人周昌印](https://mp.weixin.qq.com/s/1vXrC9W9wR-DPh28bT6Zlw)

2025-04-12 14:45:47



### [一套宝藏提示词，彻底解放即梦-AI-的字体使用](https://mp.weixin.qq.com/s/H4Xd8H51SVNhgF_x-e-aOw)

2025-04-12 03:15:08



### [Kimi-开源-MoE-架构多模态推理模型，小激活参数，大能量！](https://mp.weixin.qq.com/s/S7UYsSvQvzy0HwuT5YNs4w)

2025-04-11 11:17:52



### [谷歌-Veo-2-震撼升级，一键-get-好莱坞级视觉盛宴！全网实测，帧帧丝滑](https://mp.weixin.qq.com/s/X4lduh4Q6dNkQOccazeLPw)

2025-04-11 09:18:39



### [200B-参数击败满血-DeepSeek-R1，字节豆包推理模型-Seed-Thinking-v1.5-要来了](https://www.jiqizhixin.com/articles/2025-04-11-5)

2025-04-11 03:21:01



### [把大模型变成微信私人助手，三步搞定！](https://mp.weixin.qq.com/s/j5BgkXQpDFs1TpMSI-NdLQ)

2025-04-10 14:19:32



### [Google-Cloud-Next-25-全解析：AI-模型、Agent-协议、开发工具全线升级](https://mp.weixin.qq.com/s/-c4En_m6sZdzmKlOs0JnqQ)

2025-04-10 13:39:36



### [Kimi-16B-胜-GPT-4o！开源视觉推理模型：MoE-架构，推理时仅激活-2.8B](https://www.qbitai.com/2025/04/272513.html)

2025-04-10 05:34:03



### [Claude-的内心世界：Llama-4-的视觉-语言融合专家模型，更开放的多模态模型，表格数据专用神经网络](https://www.deeplearning.ai/the-batch/issue-296)

2025-04-09 16:49:18



### [AI-编程：从-Copilot-到-Autopilot](https://mp.weixin.qq.com/s/TXj7S6twW8rbNHGbSXINlw)

2025-04-09 14:49:27



### [实测：阿里云百炼上线「全周期-MCP-服务」，AI-工具一站式托管](https://mp.weixin.qq.com/s/hX3WZgWQ-IMBtVeWOoLoOQ)

2025-04-09 11:20:41



### [25-年什么样的-Agent-会脱颖而出：简单胜于复杂](https://mp.weixin.qq.com/s/sGFcp9dm0DtESdGwhnG30g)

2025-04-09 09:21:39



### [AI-封神了！无剪辑一次直出-60-秒《猫和老鼠》片段，全网百万人围观](https://www.jiqizhixin.com/articles/2025-04-09-7)

2025-04-09 05:40:48



### [jina-reranker-m0-全新多模态多语言重排器](https://mp.weixin.qq.com/s/8o0flybYLQVHLctvbPJY8w)

2025-04-09 04:00:27



### [AI-上周精选-#306:-Astrocade，-Llama-4，-Nova-Act](https://lastweekin.ai/p/last-week-in-ai-306-astrocade-llama)

2025-04-08 18:01:33



### [【教程】播客-AI-总结工具推荐，另强烈推荐纳瓦尔最新访谈双语对照版](https://mp.weixin.qq.com/s/IL4rgs8RRbFI-RlRDM6mrA)

2025-04-08 15:47:52



### [藏师傅-4o-图片提示词合集：让你的-4o-作图创意惊艳-10-倍](https://mp.weixin.qq.com/s/lrPdx-TNz-t8Q6ea4pFGoA)

2025-04-08 12:20:45



### [被朱啸虎“当头一棒”之后，我们盘点了-10-家头部人形机器人公司的生存实况](https://mp.weixin.qq.com/s/nsqX3SJKajBB3z37wopmsw)

2025-04-08 09:10:13



### [斯坦福-2025-AI-Index-报告来了：DeepSeek-在全文中被提到-45-次](https://www.jiqizhixin.com/articles/2025-04-08-4)

2025-04-08 05:31:11



### [四个维度深入剖析「-Test-Time-Scaling-」！首篇系统综述，拆解推理阶段扩展的原理与实战](https://mp.weixin.qq.com/s/cHScrIdBbhe8hfSEBr96Pw)

2025-04-07 10:19:52



### [奥特曼最新访谈认可"套壳"：多数改变世界的公司，最初都是这样](https://www.qbitai.com/2025/04/271711.html)

2025-04-07 07:24:07



### [LIama-4-发布重夺开源第一！DeepSeek-同等代码能力但参数减一半，一张-H100-就能跑，还有两万亿参数超大杯](https://www.qbitai.com/2025/04/271244.html)

2025-04-06 02:41:26



### [Meta-深夜开源-Llama-4！首次采用-MoE，惊人千万-token-上下文，竞技场超越-DeepSeek](https://www.jiqizhixin.com/articles/2025-04-06-4)

2025-04-06 02:18:10



### [LLM「想太多」有救了！高效推理让大模型思考过程更精简](https://mp.weixin.qq.com/s/dTNB7ueI5Vd8OC9TrvqBjA)

2025-04-06 00:57:14



### [在分析了-2443-家-AI-公司和-802-位投资人后，我们发现…](https://mp.weixin.qq.com/s/RZwDSWpfI5_wq-LkH5w9pg)

2025-04-05 15:54:59



### [欢迎-Llama-4-Maverick-&amp;-Scout-加入-Hugging-Face](https://huggingface.co/blog/llama4-release)

2025-04-05 00:00:00



### [台大李宏毅-2025-AI-Agent-新课来了！](https://mp.weixin.qq.com/s/d5FnSATz3tPfCOu2a53uKQ)

2025-04-04 14:47:18



### [一个不太焦虑的-CEO-是怎么练成的｜和猫助聊多抓鱼的八年，至暗时刻和新计划](https://mp.weixin.qq.com/s/BaX3PqsPzTFkgqRwywtGUg)

2025-04-04 09:33:15



### [Agent-之月：从-Manus-到「沉思」，智能体的觉醒前夜｜赛博月刊-2503](https://mp.weixin.qq.com/s/Bgymz7FOfGeY-Pi8ReLAgA)

2025-04-03 08:20:16



### [即梦-3.0-生图指南：设计职业分水岭已至-|-全行业提示词合集](https://mp.weixin.qq.com/s/gnrQGr6CE2ypi5w15AyqlA)

2025-04-03 07:11:01



### [Dify-MCP-插件指南：一键连接-Zapier，轻松调用-7000+-App-工具](https://mp.weixin.qq.com/s/CDhqmLO1JXSB__aUMqoGoQ)

2025-04-03 06:28:55



### [人生啊，做点什么好呢？|-YC-创始人-Paul-Graham-的人生建议](https://mp.weixin.qq.com/s/KFNf1o7HL_Ozq9NK7eKAQQ)

2025-04-02 23:38:15



### [脑波解码延迟仅-80-毫秒，实时「意念对话」技术登-Nature-子刊](https://www.jiqizhixin.com/articles/2025-04-02-9)

2025-04-02 10:10:00



### [6000-字+6-个案例：写给普通人的-MCP-入门指南](https://mp.weixin.qq.com/s/BjsoBsUxCzeqXZq46_nrog)

2025-04-02 07:21:35



### [用-GPT-4o-制作表情包上架微信喂饭级教程，不会-PS-也能轻松上手。](https://mp.weixin.qq.com/s/lB3ZvdBUadbU89ea9W_GjQ)

2025-04-01 20:36:18



### [2025-年顶级-Web-测试和数据提取的-9-大浏览器自动化工具](https://www.firecrawl.dev/blog/browser-automation-tools-comparison-2025)

2025-04-01 20:05:02



### [LWiAI-播客-#205---Gemini-2.5、ChatGPT-图像生成与大语言模型思考](https://lastweekin.ai/p/lwiai-podcast-205-gemini-25-chatgpt)

2025-04-01 18:30:17



### [DeepSeek-R1-之后推理模型发展如何？Raschka-长文梳理后-R1-时代-14-篇重要论文](https://www.jiqizhixin.com/articles/2025-04-01-9)

2025-04-01 08:14:44



### [Last-Week-in-AI-#305---Gemini-2.5，ChatGPT-图像生成，混元-T1](https://lastweekin.ai/p/last-week-in-ai-305-gemini-25-images)

2025-03-31 08:47:44



### [第一个免费可用的智能-Agent-产品全量上线，中国公司智谱打造，推理模型比肩-R1](https://www.jiqizhixin.com/articles/2025-03-31-6)

2025-03-31 05:12:41



### [智谱发布首个具备深度研究和操作能力的-AI-Agent](https://mp.weixin.qq.com/s/vU5_K8PUz3vElejFLnhIDA)

2025-03-31 03:42:36



### [Manus-爆火的背后：我们用-20-个问题一起搞懂-AI-Agent](https://mp.weixin.qq.com/s/JGT8Pz3r1Z1NwQOqIppu-Q)

2025-03-29 13:32:41



### [高中生用「我的世界」评测-SOTA-模型！Claude-暂时领先，DeepSeek-紧随其后](https://mp.weixin.qq.com/s/rYYLg5tOX-vsEpl1nDrLfw)

2025-03-29 07:30:53



### [大，就聪明吗？论模型的“尺寸虚胖”](https://mp.weixin.qq.com/s/yXKMNgfh4ntyTdKfHbceLw)

2025-03-28 12:53:34



### [Anthropic-亲自公开-Claude-脑回路！](https://www.jiqizhixin.com/articles/2025-03-28-10)

2025-03-28 10:21:55



### [看听说写四维突破：Qwen2.5-Omni-端到端多模态模型开源！](https://mp.weixin.qq.com/s/Mcfgmmwa7jpvR_lquv1Iww)

2025-03-27 12:08:57



### [消费级显卡也能跑！Qwen2.5-Omni-7B-开源](https://mp.weixin.qq.com/s/BVDZ9Pfqup80gnjxlntsvg)

2025-03-27 09:39:08



### [开放权重的小型视觉语言模型，更快的学习速度，少量步骤扩散，LLM-辅助导师](https://www.deeplearning.ai/the-batch/issue-294)

2025-03-27 07:38:12



### [LangSmith-引入端到端-OpenTelemetry-支持，提升-LLM-应用可观测性](https://blog.langchain.dev/end-to-end-opentelemetry-langsmith/)

2025-03-27 06:55:36



### [阿里深夜开源-Qwen2.5-Omni，7B-参数完成看、听、说、写](https://www.jiqizhixin.com/articles/2025-03-27-2)

2025-03-27 02:31:46



### [揭秘大型语言模型的思考过程](https://www.anthropic.com/research/tracing-thoughts-language-model)

2025-03-26 16:00:00



### [谷歌终于登顶一次了！最强推理模型-Gemini-2.5-Pro-实测体验，真的有点东西](https://www.jiqizhixin.com/articles/2025-03-26-7)

2025-03-26 08:52:18



### [上财开源首个金融领域-R1-类推理大模型，7B-模型媲美-DeepSeek-R1-671B-满血版性能](https://www.jiqizhixin.com/articles/2025-03-26-6)

2025-03-26 08:44:40



### [Qwen2.5-VL-32B:-更聪明、更轻量!](https://mp.weixin.qq.com/s/e3EiZ7NRMJHPaoSeYybWRA)

2025-03-26 05:01:31



### [刚刚，GPT-4o-原生图像生成上线，P-图、生图也就一嘴的事](https://www.jiqizhixin.com/articles/2025-03-26)

2025-03-26 02:24:58



### [GPT-4o-生图实测：很强（附：20+场景示例-&amp;-缺陷整理）](https://mp.weixin.qq.com/s/O1Rrv4ua5CYBSn4HpjJ0qw)

2025-03-25 22:59:05



### [Gemini-2.5-Pro-初体验](https://simonwillison.net/2025/Mar/25/gemini/#atom-everything)

2025-03-25 20:45:58



### [Gemini-2.5：我们最智能的-AI-模型](https://deepmind.google/discover/blog/gemini-2-5-our-most-intelligent-ai-model/)

2025-03-25 17:00:17



### [DeepSeek-V3-模型更新，各项能力全面进阶](https://mp.weixin.qq.com/s/XK6ymJL7y0vo_GQXxmpuBA)

2025-03-25 13:23:55



### [一套提示词帮你实现小红书、公众号封面自由，Deepseek-V3-也能用！](https://mp.weixin.qq.com/s/OFCgFrXNQgIT2ho3V-4Oag)

2025-03-25 07:52:11



### [DeepSeek-昨天深夜发布了什么？我们总结了-5-大核心优势和-7-个实战案例](https://mp.weixin.qq.com/s/5VQLTHmLfJcRDUtI-3DcLA)

2025-03-25 04:51:40



### [阿里深夜开源-Qwen2.5-VL-新版本，视觉推理通杀，32B-比-72B-更聪明](https://www.jiqizhixin.com/articles/2025-03-25-6)

2025-03-25 03:30:20



### [DeepSeek-V3-深夜低调升级，代码进化令人震惊，网友实测可媲美-Claude-3.5/3.7-Sonnet](https://www.jiqizhixin.com/articles/2025-03-25-4)

2025-03-25 02:32:36



### [DeepSeek-V3-深夜惊爆上新！代码数学飙升剑指-GPT-5，一台-Mac-可跑](https://mp.weixin.qq.com/s/6Cs3C53Tv0m8JpEk03FrrA)

2025-03-25 00:56:48



### [实测完-DeepSeek-发布的新模型，我觉得-AI-编程的全民普惠时刻到来了。](https://mp.weixin.qq.com/s/fxzb8m-THjyzdOlXPuCFnQ)

2025-03-24 18:31:55



### [上周-AI-动态-#304---OpenAI-音频，Ernie-4.5，Claude-网页搜索](https://lastweekin.ai/p/last-week-in-ai-304-openai-audio)

2025-03-24 15:54:28



### [刚刚，谷歌-Gemini-Live-上新功能，能看懂手机屏幕、还能实时视频](https://www.jiqizhixin.com/articles/2025-03-24-4)

2025-03-24 05:09:23



### [氛围编程师崛起！年薪-87-万一天-15-小时，Karpathy-用-400-行-AI-代码点燃硅谷](https://mp.weixin.qq.com/s/zCoTRVboSrCZfLt4f22qLg)

2025-03-24 04:26:04



### [实测爆款谷歌-NotebookLM-新功能：这是啥脑图？随手一戳，超长内容秒变互动玩具](https://www.jiqizhixin.com/articles/2025-03-24-2)

2025-03-22 02:13:00



### [腾讯混元自研深度思考模型「T1」正式发布](https://mp.weixin.qq.com/s/38ilIogkFK8tbgRFDSXdSw)

2025-03-21 15:15:06



### [不写一行代码，用-MCP+魔搭-API-Inference-搭建一个本地数据助手!-附所有工具和清单](https://mp.weixin.qq.com/s/tzDelu0W4w6t9C0_yYRbHA)

2025-03-21 10:16:56



### [为了让大家一键生成更漂亮的可视化网页，我写了个工具！](https://mp.weixin.qq.com/s/tafopd82apfEtCk2DXU0sg)

2025-03-21 09:24:10



### [Google-杀回来了！Gemini-2.0-图像编辑实测：说人话就能干掉美图秀秀？](https://mp.weixin.qq.com/s/1k6kLKUFYKMu7DmqYg7ptg)

2025-03-21 02:17:47



### [Manus-爆火的背后，Agentic-AI-产品如何构筑持久的竞争优势？](https://mp.weixin.qq.com/s/xIvReVX4cyRrUSV07JNKOQ)

2025-03-20 03:23:54



### [谷歌人工智能协同科学家，版权局考量生成作品，以及更多...](https://www.deeplearning.ai/the-batch/issue-293)

2025-03-19 15:16:27



### [全景解读-LLM-Posting-Train（后训练）技术](https://mp.weixin.qq.com/s/PfxcuSzqKoAi13YO_yOSqQ)

2025-03-19 15:07:25



### [专为-DeepSeek-类强推理加速，老黄拿出-Blackwell-Ultra，下代架构性能还要翻倍](https://www.jiqizhixin.com/articles/2025-03-19-4)

2025-03-19 02:49:16



### [Django-创造者-Simon-Willison-分享：我如何使用-LLM-帮我写代码](https://www.jiqizhixin.com/articles/2025-03-19-3)

2025-03-19 02:44:14



### [单个-4090-就能跑，Mistral-开源多模态小模型，开发者：用来构建推理模型足够香](https://www.jiqizhixin.com/articles/2025-03-18-12)

2025-03-18 07:58:58



### [Xet-现已整合至-Hugging-Face-Hub](https://huggingface.co/blog/xet-on-the-hub)

2025-03-18 00:00:00



### [上周多模态论文推荐：R1-Omni、VisualPRM、4D-LangSplat、Vision-R1、GoT](https://mp.weixin.qq.com/s/0NiwhyPNY1rBc9p4pIJjJg)

2025-03-17 10:59:59



### [如何加速我的代理？](https://blog.langchain.dev/how-do-i-speed-up-my-agent/)

2025-03-15 18:34:47



### [AI-搜索进化、Manus-爆发、Agent-崛起、AI-教育变革：果壳网创始人姬十三的-2025-科技观察](https://mp.weixin.qq.com/s/_B6Qscse1n9XCWo78wtLMw)

2025-03-15 13:35:19



### [有效的思考：模型思考效率评测](https://mp.weixin.qq.com/s/fS3J9vNfy633-WahmRXLrQ)

2025-03-14 11:37:20



### [ChatGPT-再进化：o1-支持调-Python-分析数据，网友：进化成-Copilot-了](https://www.qbitai.com/2025/03/264247.html)

2025-03-14 06:53:49



### [Manus-没有秘密：70-页-PPT-深入解读-AI-Agent](https://mp.weixin.qq.com/s/L8nyf0dtlNS27KCa4R82eA)

2025-03-14 02:13:28



### [教授何恺明在-MIT-的最新讲座！](https://mp.weixin.qq.com/s/MbFhSiCfL7yboLvoY1lgYg)

2025-03-13 23:38:28



### [视频制作新时代来了！Gemini-2-一句话生成所有分镜图片和文案](https://mp.weixin.qq.com/s/yD23CrbfotRQknb9vEsS5Q)

2025-03-13 09:24:29



### [DeepSearch/DeepResearch-中最优文本段选择和-URL-重排](https://mp.weixin.qq.com/s/apnorBj4TZs3-Mo23xUReQ)

2025-03-13 07:39:35



### [11B-模型拿开源视频生成-SOTA！仅用-224-张-GPU-训练，训练成本省-10-倍](https://www.qbitai.com/2025/03/263979.html)

2025-03-13 04:45:26



### [Gemini-机器人：理解、行动、交互，赋能物理世界](https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/)

2025-03-12 15:00:18



### [DeepSeek-R1-无限制版，QwQ-32B-以更小模型实现卓越推理，及其他](https://www.deeplearning.ai/the-batch/issue-292)

2025-03-12 13:50:47



### [【直播笔记】十问腾讯混元快思考-Turbo-S](https://mp.weixin.qq.com/s/Xw2yJhuc75oDW1MgqFFCPA)

2025-03-12 09:13:20



### [Dify-Agent-节点---当工作流学会「自主思考」](https://mp.weixin.qq.com/s/lrY7KEXhtyXrSoNUKX0sjA)

2025-03-12 09:05:11



### [Gemma-3-介绍：可在单-GPU-或-TPU-上运行的最具能力的模型](https://deepmind.google/discover/blog/introducing-gemma-3/)

2025-03-12 07:45:47



### [OpenAI-突然发布智能体-API！支持网络和文件搜索以及-computer-use](https://www.jiqizhixin.com/articles/2025-03-12-5)

2025-03-12 02:35:44



### [OpenAI-深夜大招暴打-Manus！智能体全家桶杀器一统-API，4-行代码轻松上手](https://mp.weixin.qq.com/s/BwFC7TvT34yo5gt6DsrLMQ)

2025-03-12 02:25:29



### [欢迎-Gemma-3：Google-多模态、多语言、长上下文开放大语言模型](https://huggingface.co/blog/gemma3)

2025-03-12 00:00:00



### [面向检索增强生成（RAG）的现代技术栈](https://www.firecrawl.dev/blog/modern-rag-tech-stack)

2025-03-11 21:05:02



### [张向征：大模型安全研究与实践](https://mp.weixin.qq.com/s/ct1utNRScV2vurEHc8iXtQ)

2025-03-11 08:58:37



### [一键搞定、100%成功、80-老太都能操作，宝藏提示词将你的任何内容生成网页](https://mp.weixin.qq.com/s/f1IozQKgIEDODfLRP5E2qg)

2025-03-11 08:40:26



### [已节省数百万-GPU-小时！字节再砍-MoE-训练成本，核心代码全开源](https://www.qbitai.com/2025/03/263294.html)

2025-03-11 08:34:41



### [长文本向量模型在-4K-Tokens-之外形同盲区？](https://mp.weixin.qq.com/s/2shfTDjtAP4eF2ehibhT-w)

2025-03-11 06:17:43



### [从-OpenManus-看到底什么是-Agent](https://mp.weixin.qq.com/s/SsKGf5YF70yUdvaTJixu9g)

2025-03-11 02:05:16



### [在-Hugging-Face-上部署语音转语音模型](https://mp.weixin.qq.com/s/7LjioA4FlUR3GPR-FjL0AA)

2025-03-10 23:49:55



### [语义遥测：洞察用户与人工智能系统的交互方式](https://www.microsoft.com/en-us/research/blog/semantic-telemetry-understanding-how-users-interact-with-ai-systems/)

2025-03-10 16:00:00



### [AI-笔记神器-NotebookLM，保姆级教程来了！](https://mp.weixin.qq.com/s/QJxXqXyn3vAzN2F7HwQLxg)

2025-03-10 14:25:16



### [LeCun-最新访谈对-DeepSeek-一顿猛夸，还谈了-AI-发展需理解物理世界](https://www.qbitai.com/2025/03/263037.html)

2025-03-10 10:09:45



### [还在用-PPT？教你用-Claude-生成惊艳同事的文档可视化网页](https://mp.weixin.qq.com/s/Z-u_DHF2dXGAPUvdav2Pvw)

2025-03-10 09:14:31



### [1-次搭建完胜-1-亿次编码，MCP-硅谷疯传！Anthropic-协议解锁智能体「万能手」](https://mp.weixin.qq.com/s/YRcZTU-uzXNG64fv5HIcwg)

2025-03-10 05:00:55



### [上周人工智能第-302-期---QwQ-32B，OpenAI-禁令被驳回，Alexa-Plus](https://lastweekin.ai/p/last-week-in-ai-302-qwq-32b-openai)

2025-03-09 06:49:16



### [Qwen-QwQ-32B-推理指南：Groq-平台的极速-AI-推理](https://groq.com/a-guide-to-reasoning-with-qwen-qwq-32b/)

2025-03-08 13:47:42



### [20-个问题，解读-AI-视频元年｜对谈-Luma-AI-产品经理-Barkley](https://mp.weixin.qq.com/s/SEil2anNEzQLqsUGVMm5hg)

2025-03-07 12:45:24



### [微软-GUI-智能体-OmniParser-二代开源！推理延迟降低-60%，大模型玩手机更溜了](https://mp.weixin.qq.com/s/snWwF9mL9C-kKYr_h0nHxw)

2025-03-07 05:42:42



### [阿里千问-QwQ-32B-推理模型开源，比肩-671B-满血-DeepSeek-R1！笔记本就能跑](https://mp.weixin.qq.com/s/EH3cLd-nnOT5ZBFBts92MA)

2025-03-06 07:19:41



### [通义千问推理模型-QwQ-32B，开源！](https://mp.weixin.qq.com/s/rRray6o0ZxXHG-t5R08F8A)

2025-03-06 04:39:58



### [阿里半夜开源全新推理模型，QwQ-32B-比肩-DeepSeek-R1-满血版](https://www.jiqizhixin.com/articles/2025-03-06-4)

2025-03-06 03:03:11



### [LWiAI-播客-#201---GPT-4.5、Sonnet-3.7、Grok-3、Phi-4-模型](https://lastweekin.ai/p/lwiai-podcast-201-gpt-45-sonnet-37)

2025-03-05 16:32:00



### [GPT-4.5-规模宏大，Claude-3.7-推理，Alexa+-具备自主能力，以及更多...](https://www.deeplearning.ai/the-batch/issue-291)

2025-03-05 12:44:09



### [AI-时代，你需要知道的-AI-Agents-都在这里了](https://mp.weixin.qq.com/s/r9-zKLzmJkCQbL-vBG1rkg)

2025-03-04 14:24:01



### [CogView4-开源发布！智谱-AI-文生图模型支持任意长度双语输入，汉字生成能力突出，可商用！](https://mp.weixin.qq.com/s/_hNRZXgEI5GroZWkSki7bg)

2025-03-04 11:27:29



### [Aya-Vision-详解：引领多语言多模态发展](https://huggingface.co/blog/aya-vision)

2025-03-04 00:00:00



### [高效部署通义万相-Wan2.1：ComfyUI-文生/图生视频实战，工作流直取！](https://mp.weixin.qq.com/s/94_PO1rAAIlPcyRvXy6YGA)

2025-03-03 13:02:20



### [最新「大模型简史」整理！从-Transformer（2017）到-DeepSeek-R1（2025）](https://mp.weixin.qq.com/s/s4NvK_7Z27_n9zl3RJEU4Q)

2025-03-01 15:18:48



### [DeepSeek-一天能赚多少钱？官方突然揭秘-V3/R1-推理系统，成本全透明](https://www.jiqizhixin.com/articles/2025-03-01-4)

2025-03-01 13:10:01



### [Dify-v1.0.0-正式上线｜不惧“模”改，随需而变](https://mp.weixin.qq.com/s/HKgS7gmkGgVEC5uBKL6oag)

2025-02-28 08:15:40



### [Claude-3.7-登顶编程竞技场，大幅领先-100-分！最新布料模拟实测再惊艳网友](https://www.qbitai.com/2025/02/260046.html)

2025-02-28 06:55:50



### [使用自定义指令数据集微调-DeepSeek-R1：实战指南](https://www.firecrawl.dev/blog/fine-tuning-deepseek)

2025-02-28 02:05:04



### [刚刚，GPT-4.5-发布！OpenAI-最大最贵模型，主打情商高，奥特曼带娃缺席发布会](https://www.qbitai.com/2025/02/259832.html)

2025-02-27 21:20:27



### [腾讯混元新一代快思考模型-Turbo-S-发布](https://mp.weixin.qq.com/s/BwQkXpEitOm1Piz60SE-4A)

2025-02-27 09:28:37



### [人工智能领域周报（301-期）--Claude-3.7、Grok-3-与-Figure-Helix](https://lastweekin.ai/p/last-week-in-ai-301-claude-37-grok)

2025-02-26 18:06:43



### [Meta-读脑研究、AI-支出激增、Deepfakes-滥用名人形象等](https://www.deeplearning.ai/the-batch/issue-290)

2025-02-26 12:49:31



### [DeepSeek-API-错峰优惠，R1-价格降至-1/4](https://mp.weixin.qq.com/s/w20Mf30lHTk_lAKE5kH-cg)

2025-02-26 11:15:33



### [DeepSearch-与-DeepResearch-的设计和实现](https://mp.weixin.qq.com/s/-pPhHDi2nz8hp5R3Lm_mww)

2025-02-26 08:41:23



### [阿里开源版-Sora-上线即屠榜，4070-就能跑，免费商用](https://www.qbitai.com/2025/02/258607.html)

2025-02-26 08:33:36



### [谷歌发布最强「科研辅助神器」！能帮你提新-idea，三大真实场景实证](https://mp.weixin.qq.com/s/XQCM_wBfrKkMarWgbmzPSw)

2025-02-26 05:01:02



### [开源的风吹到视频生成：阿里开源登顶-VBench-的万相大模型，一手实测来了！](https://www.jiqizhixin.com/articles/2025-02-26)

2025-02-26 03:05:09



### [使用-TypeScript-和-Firecrawl-构建-OpenAI-Deep-Research-的替代方案](https://www.firecrawl.dev/blog/open-deep-research-explainer)

2025-02-25 20:05:03



### [ElevenReader-出版：轻松创作你的专属有声读物-|-ElevenLabs](https://elevenlabs.io/blog/introducing-elevenreader-publishing)

2025-02-25 18:05:02



### [通义万相，开源！](https://mp.weixin.qq.com/s/B0iiqSWr2MoSYbB0vgjRzQ)

2025-02-25 15:19:07



### [被低估的-Claude-Code：AI-Native-软件开发的关键拼图](https://mp.weixin.qq.com/s/azPxvI4GSVEWe49dplWd5Q)

2025-02-25 06:33:31



### [实测-Claude-3.7：3200-行代码一口气输出，物理规律手拿把掐，弱智吧已失守](https://www.qbitai.com/2025/02/258196.html)

2025-02-25 05:57:48



### [全球首个混合推理模型：Claude-3.7-Sonnet-来袭，真实编码力压一切对手](https://www.jiqizhixin.com/articles/2025-02-25-2)

2025-02-25 02:22:45



### [刚刚，全球首个混合推理模型-Claude-3.7-降世！最强编程大脑暴击-DeepSeek-R1](https://mp.weixin.qq.com/s/JZ-HYbSj9R48UZwyvTQ1XQ)

2025-02-24 23:51:25



### [从-o1-mini-到-DeepSeek-R1，万字长文带你读懂推理模型的历史与技术](https://www.jiqizhixin.com/articles/2025-02-24-5)

2025-02-24 05:18:40



### [最全梳理：一文搞懂-RAG-技术的-5-种范式！](https://mp.weixin.qq.com/s/lbeeblGYvb1JeC0gW4AE9g)

2025-02-22 11:34:09



### [两万字长文深度解密-DeepSeek-R1、Kimi-1.5，强推理模型凭什么火出圈？](https://www.jiqizhixin.com/articles/2025-02-21-4)

2025-02-21 04:02:56



### [SigLIP-2：更优的多语言视觉语言编码器](https://huggingface.co/blog/siglip2)

2025-02-21 00:00:00



### [AI-艺术工具通讯](https://mp.weixin.qq.com/s/GIxQfae_zT8GyeaQoiI7gA)

2025-02-20 08:44:53



### [SmolVLM2：让每个设备都能理解视频](https://huggingface.co/blog/smolvlm2)

2025-02-20 00:00:00



### [Grok-3-规模扩大，按需生成移动应用，马斯克转向-OpenAI，监管机构调整人工智能监管策略](https://www.deeplearning.ai/the-batch/issue-289)

2025-02-19 12:20:34



### [OpenAI：强化学习确实可显著提高-LLM-性能，DeepSeek-R1、Kimi-k1.5-发现-o1-的秘密](https://www.jiqizhixin.com/articles/2025-02-19-14)

2025-02-19 11:05:34



### [撞车-DeepSeek-NSA，Kimi-杨植麟署名的新注意力架构-MoBA-发布，代码也公开](https://www.jiqizhixin.com/articles/2025-02-19-11)

2025-02-19 06:24:33



### [谷歌-PaliGemma-2-Mix：全新指令式视觉语言模型](https://huggingface.co/blog/paligemma2mix)

2025-02-19 00:00:00



### [LangMem-SDK：面向智能代理的长期记忆解决方案](https://blog.langchain.dev/langmem-sdk-launch/)

2025-02-18 17:23:03



### [马斯克-20-万块-GPU-炼出-Grok-3，暴击-DeepSeek-R1-数学屠榜！疯狂复仇-OpenAI](https://mp.weixin.qq.com/s/YDjin48P-qsxPv48mpCbtg)

2025-02-18 06:47:03



### [20-万张-GPU！马斯克掏出「地表最强」大模型-Grok-3，排行榜登顶，复仇-OpenAI](https://www.jiqizhixin.com/articles/2025-02-18-8)

2025-02-18 06:33:06



### [接力-DeepSeek，阶跃星辰直接开源两款国产多模态大模型](https://www.jiqizhixin.com/articles/2025-02-18-5)

2025-02-18 04:45:12



### [ModelScope-魔搭-25-年-2-月版本发布月报](https://mp.weixin.qq.com/s/-c0wq-GoBNM42dBv81EXcA)

2025-02-17 13:17:39



### [专为向量搜索而生](https://qdrant.tech/articles/dedicated-vector-search/)

2025-02-17 10:00:00



### [上周人工智能-#300---GPT-5-计划，马斯克收购-OpenAI-提议，人工智能版权裁决](https://lastweekin.ai/p/last-week-in-ai-300-gpt-5-plan-musks)

2025-02-16 21:19:35



### [Kimi-k1.5-背后的长长长长长思考](https://mp.weixin.qq.com/s/sJmT-tM3A-mglZ1d4OI80A)

2025-02-16 03:32:58



### [Perplexity-免费推出-Deep-Research：性能超过-R1、o3-mini-等，CEO：感谢-DeepSeek](https://www.qbitai.com/2025/02/254135.html)

2025-02-15 04:24:24



### [DeepSeek-缝合-Claude，比单用-R1/o1-效果都好！GitHub-揽星-3k](https://www.qbitai.com/2025/02/253938.html)

2025-02-14 06:15:23



### [达摩院开源-VideoLLaMA3：仅-7B-大小，视频理解拿下-SOTA-|-在线可玩](https://www.qbitai.com/2025/02/253882.html)

2025-02-14 04:12:36



### [AI-训练成本下降，出口限制收紧及其他](https://www.deeplearning.ai/the-batch/issue-284)

2025-02-13 13:50:07



### [本想去谷歌捞一笔就跑，却成了改变-AI-历史的人｜Transformer-作者对话-Jeff-Dean](https://www.qbitai.com/2025/02/253434.html)

2025-02-13 05:54:48



### [刚刚，奥特曼剧透-GPT-4.5、GPT-5-重大更新，o3-取消独立发布](https://www.jiqizhixin.com/articles/2025-02-13)

2025-02-13 02:15:00



### [使用-DeepSeek-和-Firecrawl-构建-RAG-增强的智能代码文档助手](https://www.firecrawl.dev/blog/deepseek-rag-documentation-assistant)

2025-02-12 17:05:02



### [RAG-从概念验证到生产环境的演进-|-亚马逊云服务](https://aws.amazon.com/blogs/machine-learning/from-concept-to-reality-navigating-the-journey-of-rag-from-proof-of-concept-to-production/)

2025-02-12 09:27:52



### [OpenAI-发布-GPT-4-mini，Meta-因欧盟隐私法规限制其在欧洲推出多模态模型，以及更多](https://www.deeplearning.ai/the-batch/issue-259)

2025-02-11 06:51:31



### [强化学习势头强劲，白宫发布强有力的人工智能政策，以及更多...](https://www.deeplearning.ai/the-batch/issue-286)

2025-02-11 06:50:03



### [Claude-团队：用-400-万条对话分析-AI-对经济的长期影响](https://www.qbitai.com/2025/02/252562.html)

2025-02-11 06:36:30



### [单智能体性能评估基准](https://blog.langchain.dev/react-agent-benchmarking/)

2025-02-10 17:39:49



### [飞书接入-DeepSeek-R1-后，用一次顶一万次，而且再也不「服务器繁忙」了](https://www.jiqizhixin.com/articles/2025-02-10-7)

2025-02-10 05:22:05



### [奥特曼曝-GPT-5-比他聪明！OpenAI-暗藏-GPT-4.5，o-系编程跻身-TOP-50](https://mp.weixin.qq.com/s/YpOtQ7RK5_xztd8Vujk8sw)

2025-02-09 04:57:01



### [精通-Firecrawl-提取端点：高效网页数据抓取指南](https://www.firecrawl.dev/blog/mastering-firecrawl-extract-endpoint)

2025-02-09 00:10:05



### [向量搜索资源优化指南](https://qdrant.tech/articles/vector-search-resource-optimization/)

2025-02-09 00:00:00



### [清华刘知远教授解读-DeepSeek：大模型强化学习技术原理与大模型技术发展研判](https://mp.weixin.qq.com/s/uaXH1RAm9mHaxRlUTRC6mg)

2025-02-07 08:39:10



### [微软官宣-All-in-智能体，SWE-Agent-首曝光！奥特曼预警-2025-编程巨变](https://mp.weixin.qq.com/s/aKLnb2jOMUJ3QIV9r6R25Q)

2025-02-07 05:22:02



### [成本不到-150-元！李飞飞等-26-分钟训出个推理模型，媲美-o1-和-R1，秘诀：用蒸馏](https://www.qbitai.com/2025/02/251172.html)

2025-02-07 00:26:31



### [DeepSeek-开源-Janus-Pro-多模态理解生成模型，魔搭社区推理、微调最佳实践](https://mp.weixin.qq.com/s/TjeY6bHk6WhBcb6K6GfZLQ)

2025-02-06 12:53:38



### [大神卡帕西拿-DeepSeek-R1-讲强化学习！最新大模型内部机制视频爆火，"没有技术背景也能看懂"](https://www.qbitai.com/2025/02/251137.html)

2025-02-06 07:51:08



### [Dify-x-DeepSeek：轻松部署私有化-AI-助手，搭建本地-DeepSeek-R1+-联网搜索-App](https://mp.weixin.qq.com/s/gIb4xW0T2sYlnCfc6oyeQw)

2025-02-06 06:51:35



### [16-张-H100-训-26-分钟，超越-o1-preview！李飞飞等用-1K-样本，揭秘测试时-Scaling](https://mp.weixin.qq.com/s/iGi20QGI8KFn-WPtBL5JCw)

2025-02-06 04:55:42



### [冲击-DeepSeek-R1，谷歌发布新一代-Gemini-全型号刷榜，编程、物理模拟能力炸裂](https://www.jiqizhixin.com/articles/2025-02-06-4)

2025-02-06 02:38:32



### [AI-大神-Karpathy-再发-LLM-入门介绍视频，入门必看！](https://mp.weixin.qq.com/s/NJjfSQHRHX4uvG5dZJCswQ)

2025-02-06 00:53:25



### [Gemini-2.0-现已向所有人开放](https://deepmind.google/discover/blog/gemini-2-0-is-now-available-to-everyone/)

2025-02-05 16:00:00



### [o3-mini-提升推理能力，如何为计算机使用进行训练，Gemini-2.0-思考更快，以及更多...](https://www.deeplearning.ai/the-batch/issue-287)

2025-02-05 14:43:07



### [AI「视觉图灵」时代来了！字节-OmniHuman，一张图配上音频，就能直接生成视频](https://www.jiqizhixin.com/articles/2025-02-05-11)

2025-02-05 09:58:11



### [AI-编程-L1-L5-超全分级来了！GitHub-Copilot-仅-L1，Devin-是-L4](https://mp.weixin.qq.com/s/j5wFTPUxh-8pOZAHq8EMeg)

2025-02-05 04:48:21



### [杭州超越杭州：阿里-Qwen2.5-Max-反超-DeepSeek-V3！网友：中国-AI-正在快速缩小差距](https://www.qbitai.com/2025/02/250286.html)

2025-02-04 12:37:51



### [LWiAI-播客-#198---DeepSeek-R1-&amp;-贾纳斯，-Qwen2.5，-OpenAI-任务执行器](https://lastweekin.ai/p/lwiai-podcast-198-deepseek-r1-and)

2025-02-04 09:19:50



### [Lex-Fridman-重磅播客，关于-Deepseek-和中美-AI-的一切](https://mp.weixin.qq.com/s/MoC10jErFlH9nQisEmZA3w)

2025-02-04 03:28:55



### [DeepSeek-最强专业拆解来了，清交复教授超硬核解读](https://mp.weixin.qq.com/s/LsMOIgQinPZBnsga0imcvA)

2025-02-03 13:54:43



### [会话式-AI-将如何改变娱乐和媒体-|-ElevenLabs](https://elevenlabs.io/blog/how-conversational-ai-will-change-entertainment-and-media)

2025-02-03 12:00:00



### [5-人创业国产-AI-搜索火了，小红书-Reddit-都在推！创始人：我们比-Perplexity-留存更高](https://www.qbitai.com/2025/02/250183.html)

2025-02-03 03:56:22



### [OpenAI-紧急直播，ChatGPT-疯狂开挂「深度研究」！10-分钟爆肝万字现-AGI-雏形，刷榜人类最后考试](https://mp.weixin.qq.com/s/9eEBM7U7FBfpOGtLXeUfEw)

2025-02-03 02:45:45



### [完整的-671B-MoE-DeepSeek-R1-怎么塞进本地化部署？详尽教程大放送！](https://www.jiqizhixin.com/articles/2025-02-02-4)

2025-02-02 15:51:21



### [DeepSeek-成长史：追光者的技术远征-|-江湖录](https://mp.weixin.qq.com/s/uToAhXj1stiVkWBJHKDvcA)

2025-02-02 09:34:47



### [o3-mini-物理推理粉碎-DeepSeek-R1，OpenAI-王者归来！全网最全实测来袭](https://mp.weixin.qq.com/s/_oE2-Mm3yAWeXcjwqJgi_A)

2025-02-02 04:31:43



### [万字长文解读-Scaling-Law-的一切，洞见-LLM-的未来](https://www.jiqizhixin.com/articles/2025-02-01-8)

2025-02-01 11:58:09



