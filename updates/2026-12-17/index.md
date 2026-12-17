# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自进化评测**
  - [Sage Evolve](#sage-evolve)：用与训练隔离、持续换题的黑盒评测发现真实能力缺口，避免自进化被固定基准带偏。
  - [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea)：用领域接入和时间漂移两条轴判断模型何时必须更新权重、何时提示等外部工具已足够。
  - [AV-DuplexBench](#av-duplexbench)：用八类视听交互状态同时检查助手何时响应、何时保持不变，暴露及时性与稳定性难以兼得的问题。
- **模型与系统**
  - [MSA2](#msa2)：让稀疏注意力配合跨层预取，把百万词元的缓存卸载到 SSD 而不损失吞吐。
  - [EvoReasoner](#evoreasoner)：按推理隐状态的几何分区训练并调用难例专家，使数独错误减少69.13%、推理步数减少55.06%。
  - [InnovatorVL-v2](#innovatorvl-v2)：按失败递归补充训练数据，并把奖励归给真正依赖图像证据的词元，提升科学与工业视觉理解。
- **智能体科研**
  - [Roller](#roller-harness)：用统一接口贯通多种智能体环境的执行、轨迹记录、现场评分和训练数据导出，消除重复适配。
  - [AI Science Navigator](#ai-science-navigator)：用跨领域文献证据筛出适合人工智能攻克但尚未充分探索的科学问题，并据此改进研究计划。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把“训练隔离的动态评测”用到本研究的基准更新：每轮按失败生成留出题，跟踪跨轮增益与回退率。
  - 迁移｜从 [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea) 把双轴协议用到持续评测：组合领域接入与时间漂移，比较提示、压缩、微调和强化学习。
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把跨层预取、SSD 卸载和前缀复用用到本研究的长上下文缓存：在百万词元下测吞吐、时延与显存。
- **ReasoningEvolve**
  - 延续｜[EvoReasoner](#evoreasoner) 留下 PCA 路由跨任务不稳：固定专家，对比 PCA、线性探针和 MLP，以正确率、失败召回率和时延选型。
- **DataEvolve**
  - 迁移｜从 [InnovatorVL-v2](#innovatorvl-v2) 把失败驱动合成和视觉证据信用分配用到本研究的数据飞轮：按失败类型补题，只奖励有图像依据的词元。
- **Groom**
  - 迁移｜从 [Roller](#roller-harness) 把统一轨迹接口用到本研究的跨 Harness 归因：记录可见上下文、工具调用和环境评分，再统一核算各阶段 token。
- **ResearchEvolve**
  - 迁移｜从 [AI Science Navigator](#ai-science-navigator) 把证据化选题用到本研究的立项环节：按科学就绪度与 AI 探索饱和度排序，并为每项结论绑定文献。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

