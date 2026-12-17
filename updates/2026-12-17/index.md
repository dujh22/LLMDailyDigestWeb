# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **闭环进化**
  - [Sage Evolve](#sage-evolve)：让独立于训练的黑盒评测持续演化，避免自进化系统因基准饱和或评分投机误判能力增长。
  - [RoVeRSI](#roversi)：用后续独立任务滚动验收每次改动，从持续到来的噪声反馈中筛出真正有效的自我改进。
  - [NavRSI](#navrsi)：用动态帕累托前沿和分目标技能库改造脚手架，避免固定综合分掩盖效果、安全与成本的相互损害。
- **训练信号**
  - [STIR](#stir)：依据沙箱执行状态诊断并修复失败轨迹，把原本缺少奖励对比的失败运行转成可训练样本。
  - [HPRM](#hprm)：让过程奖励查看完整后续轨迹再评价每一步，解决即时评分看不到长期影响的问题。
  - [TraceGym](#tracegym)：把终端智能体的失败现场重建为可执行训练环境，使成功率从48.8%升至56.2%。
- **记忆系统**
  - [MemForage](#memforage)：用强化学习让智能体按问题难度多轮探索结构化记忆，替代千轮对话中容易失效的固定检索流程。
- **长上下文**
  - [MSA2](#msa2)：以硬件感知稀疏注意力和跨层预取把百万词元KV缓存卸载到SSD，同时维持吞吐。
- **模型路由**
  - [EvoReasoner](#evoreasoner)：根据答题前的隐状态形状识别难题并转交专精模型，使数独错误减少69.13%。
  - [Why LLM Routing Is Hard](#why-llm-routing-is-hard)：用噪声、评测预算和任务可识别性三重校验，排除无法在真实请求上兑现的虚假路由收益。
- **可信科研**
  - [Audited Discovery](#audited-discovery)：将智能体探索与结论发布分离，再用留出数据独立审计，把假发现率从18%—66%降至最高1.3%。
  - [WiScientist](#wiscientist)：用可强制执行的研究契约约束仿真、数值结论和论文生成，使40项无线研究结果全部可追溯复现。
- **安全对齐**
  - [梯度几何预测RLVR奖励作弊](#rlvr)：在训练前模拟验证器错误与策略更新方向的对齐，提前识别会诱发奖励作弊的评判器。
- **具身监控**
  - [Glancer](#glancer)：用4B视觉裁判在29毫秒内判断任务完成或执行故障，让机器人能高频触发切换与恢复。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作](#item-13)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把训练与评测双循环隔离用于自改进验收：评测器独立演化，只向训练器返回能力缺口
  - 迁移｜从 [RoVeRSI](#roversi) 把跨批次滚动验证用于版本保留：每次改动须在后续独立任务持续增益才合并
- **AgentTrainEvolve**
  - 迁移｜从 [STIR](#stir) 把执行状态引导的轨迹修复用于GRPO采样：复验修复轨迹后与原失败轨迹配对训练
  - 迁移｜从 [HPRM](#hprm) 把全轨迹后见标注用于过程奖励：对比逐步裁判的回报相关性与过优化率
- **MemoryEvolve**
  - 迁移｜从 [MemForage](#memforage) 把动态检索深度用于长期记忆：以证据充分度奖励继续检索、换层或停止
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把跨层预取与SSD卸载用于百万词元服务：测吞吐、首词延迟和GPU常驻缓存
- **SystemEvolve**
  - 迁移｜从 [NavRSI](#navrsi) 把动态帕累托导航用于脚手架搜索：分别维护质量、安全、成本前沿及改进技能
- **JevEvolve**
  - 延续｜[Why LLM Routing Is Hard](#why-llm-routing-is-hard) 留下请求文本难辨任务差异：加入仓库状态与历史轨迹，对比路由遗憾
- **ResearchEvolve**
  - 迁移｜从 [Audited Discovery](#audited-discovery) 把探索—报告隔离用于科研闭环：预登记候选结论后交由留出数据控制假发现率
  - 迁移｜从 [WiScientist](#wiscientist) 把研究契约用于实验执行：预注册方法、指标与产物哈希，再由独立控制器验收

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

