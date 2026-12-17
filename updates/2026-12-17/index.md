# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **闭环进化**
  - [Sage Evolve](#sage-evolve)：让隔离于训练的黑盒评测独立演化，持续发现能力缺口，避免模型对固定基准刷分。
  - [NavRSI](#navrsi)：用动态帕累托前沿和分目标技能库改写脚手架，避免提效时牺牲安全或成本。
  - [RoVeRSI](#roversi)：把改动交给后续独立任务滚动验收，使智能体能从持续到来的噪声反馈中稳定改进。
- **推理与训练**
  - [EvoReasoner](#evoreasoner)：从内部状态识别难题并转交专精模型，使数独错误减少69.13%、推理步数减少55.06%。
  - [STIR](#stir)：用沙箱执行状态定位并修复失败轨迹，把缺少正例的智能体强化学习失败数据重新变成监督信号。
  - [Fidelity-Resolution Principle](#fidelity-resolution-principle)：按价值估计的可靠程度选择奖励粒度，避免不准的逐步反馈损害强化学习。
- **评测审计**
  - [梯度几何预测RLVR奖励作弊](#rlvr)：在训练前分析验证器错误与策略更新方向，预判哪些奖励漏洞会被模型利用。
  - [Audited Discovery](#audited-discovery)：将科学探索与留出数据审计分离，把自动科研的假发现率从18%–66%降至最高1.3%。
  - [Which vLLM](#which-vllm-lora)：复查版本、槽位和计时配置，发现同名多LoRA基线的有效吞吐可相差七倍以上。
- **长期记忆**
  - [MemForage](#memforage)：用强化学习让智能体按问题难度多轮探索结构化记忆，解决千轮对话中固定检索失效。
  - [Tacit](#tacit)：用前向伪梯度把任意长文档写入固定大小适配器，无需反向传播、原文或KV缓存。
- **数据进化**
  - [VisualReasoningGym](#visualreasoninggym)：把静态图像动态组合成难度随模型变化的可验证题目，使视觉推理准确率提升17.9点。
- **缓存系统**
  - [MSA2](#msa2)：联合设计稀疏注意力、跨层预取和SSD卸载，让百万词元KV缓存不占满显存且不损吞吐。
  - [SinkLoop](#sinkloop-kv)：固定注意力沉降位置并只加深少量词元，使循环模型的长上下文缓存与预填充成本降低63%–68%。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作：分层策略与接触执行](#item-13)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把训练隔离的动态黑盒评测用于闭环验收：独立生成新题并监测跨轮能力增益。
  - 延续｜[Which vLLM](#which-vllm-lora) 未重跑被评系统：固定硬件与负载复测各版本，报告吞吐、延迟和置信区间。
- **Awesome-RSI**
  - 迁移｜从 [NavRSI](#navrsi) 把动态帕累托搜索用于脚手架迭代：联合优化成功率、安全违规率和调用成本。
  - 迁移｜从 [RoVeRSI](#roversi) 把跨批次验收用于改动保留：在后续独立任务验证，连续失败即回滚版本。
- **AgentTrainEvolve**
  - 迁移｜从 [STIR](#stir) 把执行状态用于失败轨迹修复：保留原上下文、重做故障步骤并经沙箱复验后训练。
  - 迁移｜从 [Fidelity-Resolution Principle](#fidelity-resolution-principle) 把估值保真度用于奖励粒度选择：比较结果奖励、GAE与逐步奖励。
- **MemoryEvolve**
  - 迁移｜从 [MemForage](#memforage) 把检索深度设为可学习动作：按证据充分性奖励继续检索、换层或停止。
- **CacheEvolve**
  - 延续｜[SinkLoop](#sinkloop-kv) 留下KL无法预测自由生成质量：对原始与压缩缓存比较任务得分、漂移率和吞吐。
- **ResearchEvolve**
  - 迁移｜从 [Audited Discovery](#audited-discovery) 把探索与报告分离：预登记候选结论，用未参与搜索的数据控制假发现率。
- **SafetyEvolve**
  - 迁移｜从 [梯度几何预测RLVR奖励作弊](#rlvr) 把梯度对齐筛查用于验证器选型：训练前模拟并淘汰高作弊风险奖励。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

