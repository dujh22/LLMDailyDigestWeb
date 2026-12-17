# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自进化评测**
  - [Sage Evolve](#sage-evolve)：以独立于训练的动态黑盒测试持续定位能力缺口，避免自进化系统对固定题库刷分。
  - [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea)：用新领域接入与时间变化双轴实验，判定模型何时必须更新权重、何时补充外部上下文即可。
- **推理与系统**
  - [MSA2](#msa2)：将硬件感知稀疏注意力与跨层预取结合，把百万词元的历史信息卸载到固态硬盘而不降低吞吐。
  - [EvoReasoner](#evoreasoner)：按模型内部状态识别难题并交给专门模型处理，使数独错误减少69.13%、推理步数减少55.06%。
- **数据与模型**
  - [InnovatorVL-v2](#innovatorvl-v2)：依据模型失败递归筛选和合成训练数据，并把学习奖励精确分配给视觉证据，提升科学与工业图像理解。
  - [TileStream](#tilestream)：以视频码率判断各区域的信息密度并动态分块，在保留完整画面的同时减少2.5至3.5倍视觉词元。
- **智能体基建**
  - [Roller](#roller-harness)：用统一接口贯通不同智能体运行环境的执行、轨迹记录、环境评分和训练数据导出，消除重复适配。
- **交互评测**
  - [AV-DuplexBench](#av-duplexbench)：用八类视听交互状态同时检查助手该响应时能否及时变化、该忽略时能否保持原行为。
- **科研选题**
  - [AI Science Navigator](#ai-science-navigator)：从跨领域文献中筛出适合人工智能攻克但尚未被充分研究的问题，并用证据生成和评审研究计划。
- **具身系统**
  - [Edge-Expert VLA](#edge-expert-vla)：用绕过大型主模型的轻量相机专家融合额外视角，将五相机推理算力增幅从214.5%降至25.0%。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作](#item-13)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把训练隔离的动态黑盒测试用于能力缺口发现：每轮换题并比较改进前后通过率
  - 迁移｜从 [AV-DuplexBench](#av-duplexbench) 把“该变与该保持”成对用于交互评测：分别统计响应延迟和误触发率
- **EvolveLLM**
  - 延续｜[When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea) 留下变化类型决定更新方式：构造领域与时间漂移流，对比提示、压缩和微调的遗忘率
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把跨层预取和固态硬盘卸载用于百万词元缓存：实测首词延迟、吞吐与显存峰值
- **DataEvolve**
  - 迁移｜从 [InnovatorVL-v2](#innovatorvl-v2) 把失败驱动合成用于数据飞轮：按错误类型补题，并比较补题前后的覆盖率与准确率
- **Groom**
  - 迁移｜从 [Roller](#roller-harness) 把可见上下文、运行环境和评分统一写入轨迹：跨 Harness 统计各阶段有效 token 占比
- **ReasoningEvolve**
  - 延续｜[EvoReasoner](#evoreasoner) 留下几何路由并非总是最优：对比主成分、线性探针和固定路由的准确率、步数与成本
- **ResearchEvolve**
  - 迁移｜从 [AI Science Navigator](#ai-science-navigator) 把“高研究就绪、低 AI 进展”用于选题：为候选问题建立证据表并盲评计划质量
- **PhysicalEvolve**
  - 迁移｜从 [Edge-Expert VLA](#edge-expert-vla) 把轻量相机专家用于多视角操作：逐步增加相机并测遮挡成功率、延迟和算力
- **NewModel**
  - 迁移｜从 [TileStream](#tilestream) 把视频码率作为视觉词元预算信号：对比固定分块的准确率、词元数和流式延迟

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

