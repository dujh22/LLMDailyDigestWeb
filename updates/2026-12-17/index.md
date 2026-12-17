# 2026-12-17 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自进化评测**
  - [Sage Evolve](#sage-evolve)：以训练隔离的动态黑盒评测持续暴露能力缺口，避免自进化被固定题库和刷分带偏。
  - [When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea)：用领域接入与时间漂移双轴实验，判断环境变化应靠更新权重还是提示等外部支架。
- **长上下文**
  - [MSA2](#msa2)：以硬件感知稀疏注意力和跨层预取把百万词元KV缓存卸载到SSD，同时保持吞吐。
- **数据进化**
  - [InnovatorVL-v2](#innovatorvl-v2)：用递归筛选、失败驱动合成和视觉证据信用分配，解决多模态数据扩量却不增能的问题。
- **推理路由**
  - [EvoReasoner](#evoreasoner)：按隐状态几何识别并路由难题专家，使数独错误减少69.13%、推理步数减少55.06%。
- **Agent基建**
  - [Roller](#roller-harness)：用统一接口贯通多种Agent环境的执行、轨迹采集、评分和训练导出，消除重复适配。
- **科研选题**
  - [AI Science Navigator](#ai-science-navigator)：用跨领域文献证据筛出适合AI攻克但进展有限的科学问题，并据此生成和评审研究计划。
- **具身系统**
  - [Edge-Expert VLA](#edge-expert-vla)：让轻量相机专家绕过大型主干整合额外视角，把五相机算力增幅从214.5%降至25.0%。
- **交互评测**
  - [AV-DuplexBench](#av-duplexbench)：用八类视听交互状态同时检验及时响应与稳定保持，补足全双工助手只测响应的缺口。
- **热点延伸**：[TouchCompass](#touchcompass)、[Anneal](#anneal)、[360°-JEPA](#360-jepa)、[灵巧操作](#item-13)

## 对当前研究的启发
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把稀疏访问、跨层预取和SSD卸载用于固定缓存预算：测吞吐、显存与预取命中率。
- **EvalEvolve**
  - 迁移｜从 [Sage Evolve](#sage-evolve) 把训练与动态黑盒评测隔离：每轮用未见题定位缺口，再按缺口生成训练任务。
- **GeneralizeEvolve**
  - 延续｜[When Does Continual Learning Require Learning](#when-does-continual-learning-require-lea) 未解决变化到更新机制的映射：构造双轴数据，对比提示、压缩与微调的准确率、遗忘和成本。
- **DataEvolve**
  - 迁移｜从 [InnovatorVL-v2](#innovatorvl-v2) 把失败驱动合成用于数据飞轮：按错误类型补题，并以视觉证据覆盖率筛选。
- **ReasoningEvolve**
  - 延续｜[EvoReasoner](#evoreasoner) 的PCA路由并非总是最优：对比PCA、线性探针和质心路由的成功率、步数与时延。
- **Groom**
  - 迁移｜从 [Roller](#roller-harness) 把可见上下文、工具事件和环境评分统一入轨迹：按阶段归因token消耗与有效证据。
- **ResearchEvolve**
  - 迁移｜从 [AI Science Navigator](#ai-science-navigator) 把“高研究就绪度、低AI进展”用于选题：建立证据表并盲评计划质量。
- **PhysicalEvolve**
  - 迁移｜从 [Edge-Expert VLA](#edge-expert-vla) 把动作相关轻量视觉专家用于多相机控制：对比遮挡成功率、时延和算力增幅。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-17/  

