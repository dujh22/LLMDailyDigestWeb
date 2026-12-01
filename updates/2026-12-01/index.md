# 2026-12-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自改进验证**
  - [AgenticRL-Bench](#agenticrl-bench)：用真实强化学习事故和隐藏验证器检验训练智能体，揭示最佳系统的可验证任务通过率仅14%。
  - [RSI年度清单](#rsi)：用自治分级、独立留出集和评分器校准，区分真实能力提升与测试集适应、评分投机。
  - [Gemini](#gemini)：把假设、建模、训练和评估分段交给AI，在保留人工审批的同时加速模型研发迭代。
  - [BaseRSI](#basersi)：按层定位提示与工具造成的有效激活差异，无需训练即可将外部能力增益写入模型权重。

- **具身进化**
  - [WISER-RL](#wiser-rl)：用GPT适时接管和选择性经验回放补足单次演示的成功样本，使八项机器人任务均达100%成功率。
  - [小恩协作机器人](#item-1)：以异构双臂、分层控制和仿真自动改代码闭环，提高家庭机器人长任务的执行可靠性。
  - [TensorOrbit](#tensororbit)：把图片或第一视角视频在10秒内变成可交互训练场，让机器人低成本并行试错后部署技能。

- **长程能力**
  - [LongWM-Bench](#longwm-bench)：用60至180秒交互任务分别检验世界模型的持续控制、场景记忆和因果一致性。
  - [SuperNav-1.5](#supernav-1-5)：把语义记忆锚定到几何地图并直接生成路线，支持机器人跨会话连续寻找多个目标。
  - [MCP](#mcp)：把工具、操作知识和后台任务循环打包成插件，补齐智能体异步执行长任务所需的运行基础设施。

- **决策与规划**
  - [LightDecision-1](#lightdecision-1)：用不受排列顺序影响的注意力同时比较任意数量选项，消除动作顺序偏差并校准置信度。
  - [EponaX](#eponax)：以多视图压缩、未来预测和轨迹闭环更新，在车载算力内实现10 Hz真实道路规划。

- **人机编程**
  - [AI 编程反思](#item-4)：在生成代码与产品行为之间加入人类可读脚本层，让开发者能理解并控制智能体实现的软件。

- **热点延伸**：[MediaStormBench-CameraLog](#mediastormbench-cameralog-log)、[特权在策略蒸馏](#item-14)、[LEAP](#leap-lean)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI年度清单](#rsi) 把独立留出评测用于自改进验收：隔离优化集，逐轮同算力复测并校准评分器。
  - 迁移｜从 [BaseRSI](#basersi) 把逐层激活差异用于能力内化：比较有无工具时的激活，再局部编辑权重并测泛化。

- **EvalEvolve**
  - 迁移｜从 [AgenticRL-Bench](#agenticrl-bench) 把隐藏验证器用于Agent评测：对比自报完成率、外部通过率和误报率。
  - 迁移｜从 [LongWM-Bench](#longwm-bench) 拆分长时世界能力：分别测持续控制、重访记忆和物理因果一致率。

- **RobotEvolve**
  - 迁移｜从 [WISER-RL](#wiser-rl) 把适时接管用于单演示训练：对比盲目探索与GPT接管的成功率和真机样本量。
  - 迁移｜从 [TensorOrbit](#tensororbit) 把视频转沙盒用于后训练：生成并行场景，按仿真成功率和真机迁移率筛选技能。

- **AutonomousAgentEvolve**
  - 迁移｜从 [MCP](#mcp) 把后台Tasks用于常驻循环：实现事件唤醒、异步执行、检查点恢复和权限审计。

- **HumanEvolve**
  - 迁移｜从 [AI 编程反思](#item-4) 把可读脚本层用于人机协作：比较直接生成代码与脚本控制的理解率、修改耗时。

- **JevEvolve**
  - 迁移｜从 [LightDecision-1](#lightdecision-1) 把置换等变比较用于快决策：随机打乱动作顺序，测选择一致率与置信校准误差。

- **PhysicalEvolve**
  - 延续｜[EponaX](#eponax) 留下复杂长尾场景仍需安全接管的问题：扩展路线和天气，对比开环规划，测百公里接管数。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-01/  

