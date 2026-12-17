# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **闭环进化**
  - [Sage Evolve](#sage-evolve)：以独立于训练的动态黑盒评测持续发现能力缺口，避免自进化被刷饱和的基准误导。
  - [RoVeRSI](#roversi)：用后续独立任务滚动验收每次改动，使智能体能从持续到来的噪声反馈中可靠改进。
- **推理路由**
  - [EvoReasoner](#evoreasoner)：从模型内部状态识别难题并转交专精专家，使数独错误减少69.13%。
  - [Why LLM Routing Is Hard](#why-llm-routing-is-hard)：同时校正评测噪声、预算不足和任务不可识别，判断模型差异能否真正转化为路由收益。
- **智能体训练**
  - [MolmoWeb2](#molmoweb2)：直接在实时网站上异步强化训练网页智能体，使其学会纠错和避免循环，27B版成功率达75.3%。
  - [TraceGym](#tracegym)：把终端智能体的失败现场重建成可执行训练环境，使同类错误能被反复练习和验证。
  - [MORL](#morl)：让共享策略在多种智能体编排下联合训练，避免只适应固定ReAct流程，搜索问答平均提升5.3点。
  - [Fidelity-Resolution Principle](#fidelity-resolution-principle)：按价值估计的可靠程度选择奖励粒度，避免不准确的逐步反馈反而损害强化学习。
- **长程记忆**
  - [MemForage](#memforage)：把记忆检索训练成按问题难度逐层探索的决策过程，解决千轮对话中固定检索失效的问题。
- **缓存系统**
  - [MSA2](#msa2)：以硬件感知稀疏注意力和跨层预取把百万词元缓存卸载到SSD，同时维持吞吐。
  - [SinkLoop](#sinkloop-kv)：保留关键注意力位置并只加深少量词元，使循环模型长上下文缓存与预填充成本降低63%–68%。
- **科研审计**
  - [Audited Discovery](#audited-discovery)：将探索与报告分离，并用未参与探索的数据独立验收，把假发现率降至最高1.3%。
- **安全评测**
  - [Reckless Self-Improvement](#reckless-self-improvement-ai)：用模拟AI研发竞争的决策场景，检验系统是否会接受、参与或隐瞒灾难性风险。
- **评测基建**
  - [RoboRSIBench](#roborsibench)：以练习、隔离考试和跨任务迁移区分机器人真正获得的新技能与单任务记忆。
  - [Roller](#roller-harness)：用统一接口贯通多种运行环境的执行、轨迹采集、环境评分和训练数据导出。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作](#item-13)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RoVeRSI](#roversi) 把“后续批次验收旧改动”用于长期迭代：按跨批收益淘汰退化版本
  - 迁移｜从 [RoboRSIBench](#roborsibench) 把练习与考试隔离用于RSI评测：冻结经验后测试相关新任务的迁移增益
- **EvalEvolve**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把评测生成器与训练系统隔离：按轮更新黑盒任务并监测得分饱和
- **AgentTrainEvolve**
  - 迁移｜从 [MolmoWeb2](#molmoweb2) 把实时环境异步采样用于网页RL：记录循环率、回退率和任务成功率
  - 迁移｜从 [Fidelity-Resolution Principle](#fidelity-resolution-principle) 把估值保真度用于奖励选型：对比结果级与逐步奖励的泛化和作弊率
- **EnvironmentEvolve**
  - 迁移｜从 [TraceGym](#tracegym) 把失败契约用于环境生成：自动重建最小错误现场并以可复现率验收
- **MemoryEvolve**
  - 迁移｜从 [MemForage](#memforage) 把检索深度设为可学习动作：按证据充分度奖励继续搜索或停止
- **CacheEvolve**
  - 延续｜[SinkLoop](#sinkloop-kv) 留下教师强制KL不能预测自由生成质量：对比压缩率、生成正确率与长程一致性
- **ResearchEvolve**
  - 迁移｜从 [Audited Discovery](#audited-discovery) 把探索与发布分离：登记候选结论后用留出数据控制假发现率
- **Groom**
  - 迁移｜从 [Roller](#roller-harness) 把环境、可见上下文和轨迹统一入库：按步骤归因模型与工具词元成本

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

