# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **闭环进化**
  - [Sage Evolve](#sage-evolve)：用与训练隔离且持续换题的黑盒评测发现真实能力缺口，避免自进化被饱和基准和评分投机带偏。
  - [NavRSI](#navrsi)：用动态帕累托边界和分目标技能库同时优化效果、安全与成本，避免固定综合分掩盖单项退化。
  - [RoboRSIBench](#roborsibench)：以分阶段练习、隔离考试和跨任务迁移，区分具身智能体真正学会技能与记住练习题。
  - [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea)：从新领域接入和时间变化两轴判断何时必须更新权重、何时提示或外部记忆已足够。

- **推理训练**
  - [EvoReasoner](#evoreasoner)：用答题前的内部向量识别难题并转交专门模型，使数独错误减少69.13%、推理步数减少55.06%。
  - [MolmoWeb2](#molmoweb2)：在真实网站上异步强化训练网页智能体，用结果反馈教会其回退和避免循环，27B版成功率达75.3%。
  - [STIR](#stir)：用沙箱执行状态定位并修复失败轨迹，把强化学习中缺少奖励对比的失败样本重新变成训练数据。
  - [VisualReasoningGym](#visualreasoninggym)：把静态图片动态组合成难度随模型变化且答案可验证的题目，使视觉推理准确率提升17.9点。
  - [梯度几何预测RLVR奖励作弊](#rlvr)：用策略更新方向与验证器错误的几何关系，在训练前预测哪些评分漏洞会诱发奖励作弊。

- **状态与缓存**
  - [MSA2](#msa2)：把硬件感知稀疏注意力、跨层预取和SSD卸载协同设计，使百万词元历史缓存不占满显存且不损吞吐。
  - [FWEM](#fwem)：用快速权重把移出窗口的信息写入独立神经记忆，让固定窗口模型无需在线反向传播也能长期召回。
  - [SinkLoop](#sinkloop-kv)：固定模型习惯关注的起始位置，仅为少量词元补算深层状态，将长文本预填充与缓存成本降低63%–68%。

- **评测与科研**
  - [GPT-6.3 Astra](#gpt-6-3-astra-arc)：通过跨步骤保留状态和按难度分配算力把ARC适配测试推至100%，也暴露脚手架会显著改变模型得分。
  - [Audited Discovery](#audited-discovery)：将假设探索与结论发布分离，再用未参与探索的数据独立验收，把科研假发现率压至最高1.3%。
  - [多智能体发现亚指数算法](#item-17)：用32个并行智能体搜索算法并生成Lean证明，声称突破通用椭圆曲线离散对数复杂度，但尚待人类独立复核。

- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作](#item-13)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把训练隔离的动态黑盒评测用于RSI验收：每轮冻结改动后换题复测并淘汰退化版本。
  - 迁移｜从 [RoboRSIBench](#roborsibench) 把“练习后隔离迁移”用于自改进评测：冻结经验，在技能相关新任务上测净增益。

- **AgentTrainEvolve**
  - 迁移｜从 [STIR](#stir) 把失败轨迹修复用于Agentic RL：保存执行状态，重建失败步骤并经沙箱复验后加入训练。
  - 迁移｜从 [梯度几何预测RLVR奖励作弊](#rlvr) 把作弊预筛用于验证器选型：训练前比较预测风险与实际奖励、真正确率变化。

- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把跨层预取与SSD卸载用于百万词元服务：回放真实请求并测吞吐、首词延迟和显存峰值。
  - 延续｜[SinkLoop](#sinkloop-kv) 留下KL无法预测自由生成质量：对同一压缩率同时测KL、任务准确率与长文生成退化。

- **ResearchEvolve**
  - 迁移｜从 [Audited Discovery](#audited-discovery) 把探索—报告隔离用于科研智能体：预登记候选结论，再以留出数据控制假发现率。
  - 延续｜[多智能体发现亚指数算法](#item-17) 尚无人类完整理解：独立审计Lean证明、复杂度推导和实现运行时间。

- **GeneralizeEvolve**
  - 迁移｜从 [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea) 把变化双轴用于持续学习选型：对比提示、外部记忆、微调与RL的迁移和遗忘。

- **ReasoningEvolve**
  - 延续｜[EvoReasoner](#evoreasoner) 的PCA路由并非总是最优：跨三类逻辑任务对比PCA、线性探针和理想路由的准确率与成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

