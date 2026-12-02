# 2026-12-02 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **持续交互**
  - [EmbodiedExploreGym](#embodiedexploregym)：用可配置三维环境串联探索、交互、记忆与决策，补上单步测试无法衡量长期执行能力的缺口。
  - [LiveCue](#livecue)：用状态提交与推理节奏脚手架，让冻结视觉模型在流视频中稳定判断何时等待、回应或更新。
  - [DriveStreamBench](#drivestreambench)：用四级流式测试检查驾驶助手能否按用户条件及时告警，现有模型均未达标。
- **知识与记忆**
  - [InsightPro](#insightpro)：把25.6万篇论文压缩成可追溯洞见与开放问题，缓解科研智能体装不下领域知识的问题。
  - [MeT](#met)：把循环视觉记忆与骨干网络解耦，在不持续扩大上下文的情况下最高提升26.91点准确率。
- **训练与扩展**
  - [Step 5](#step-5-token)：把任务能力与输出长度共同优化，以更少Token完成编程、办公、科研和安全任务。
  - [InfiX-V1](#infix-v1)：同步扩展模型宽深、数据难度与通信结构，将209B稀疏专家模型预训练降至百万美元级。
  - [Universal Scaling Law](#universal-scaling-law)：结合小模型与早期检查点预测大模型完整训练曲线，平均误差低至0.16%。
- **架构归因**
  - [LoopTitan](#looptitan)：用严格匹配网络形状、优化器和算力的对照实验，证明循环使用参数本身几乎没有增益。
- **世界建模**
  - [Mundo](#mundo)：用可执行场景程序显式编辑物体、物理属性和相机，使环境视频兼具可控交互与逼真外观。
- **证据评测**
  - [ReGAP](#regap)：通过删除关键视频片段后的置信度变化，区分模型是真用证据还是只给出碰巧正确的答案。
- **热点延伸**：[Paintress](#paintress)、[Semantic Forcing](#semantic-forcing)

## 对当前研究的启发
- **MemoryEvolve**
  - 迁移｜从 [MeT](#met) 把独立循环记忆用到流式多模态记忆：固定骨干扫描记忆宽度，测准确率、延迟和状态大小。
  - 迁移｜从 [EmbodiedExploreGym](#embodiedexploregym) 把多阶段任务用于长期记忆评测：逐阶段注入干扰，测最终完成率与记忆召回。
- **ResearchEvolve**
  - 延续｜[InsightPro](#insightpro) 的LLM高分未证明科学贡献：对生成假设做人审盲评和可运行实验，比较新颖性、正确率及相关性。
- **EvalEvolve**
  - 迁移｜从 [ReGAP](#regap) 把“删除证据后的性能下降”用于推理审计：移除引用片段，统计置信度与正确率降幅。
  - 迁移｜从 [LoopTitan](#looptitan) 把匹配对照用于架构评测：控制参数量、算力、网络形状和优化器后再归因增益。
- **EvolveLLM**
  - 迁移｜从 [InfiX-V1](#infix-v1) 把渐进扩容用于低成本预训练：同算力对比固定大模型，测损失、下游能力和通信量。
- **NewModel**
  - 迁移｜从 [Universal Scaling Law](#universal-scaling-law) 把全轨迹预测用于训练监控：用小模型拟合曲线，按后续偏差触发停训或调参。
- **HarnessEvolve**
  - 迁移｜从 [LiveCue](#livecue) 把状态提交和响应时机规则用于主动助手：消融各模块，测误触发率、漏报率与响应延迟。
- **PhysicalEvolve**
  - 迁移｜从 [Mundo](#mundo) 把可执行场景程序用于仿真生成：扰动物理参数运行反事实轨迹，评估一致性与任务成功率。
- **AutonomousAgentEvolve**
  - 迁移｜从 [DriveStreamBench](#drivestreambench) 把用户条件告警用于常驻Agent：持续监听事件流，测条件命中、误报和告警时机。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-02/  

