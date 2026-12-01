# 2026-12-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Gemini](#gemini)：把假设提出、训练、结果分析和下一轮筛选接成研发闭环，加速新模型迭代并保留人工审批。
  - [HardwareRSI](#hardwarersi)：让机器人从执行失败中自主改造机构与传感器，把自我改进从控制软件扩展到物理硬件，完成36项任务中的33项。
  - [RSI-Atlas](#rsi-atlas)：把论文引用链转成冻结协议下的可执行研究任务，检验每轮改进能否复验、解释并继续累积。
  - [RSI年度清单](#rsi)：用独立留出集、同算力复测和评分器校准，区分真实能力增长与测试集适应、评分投机。
  - [BranchCert](#branchcert)：用可随时停止的统计检验认证新版是否优于旧版，平均只需读取19.4%的评分表。
- **训练环境**
  - [AgenticRL-Bench](#agenticrl-bench)：用真实强化学习事故和隐藏验证器检查端到端训练能力，最佳智能体通过率仅14%。
  - [EnvOpt](#envopt)：让训练目标、环境实现、行为证据和学习结果全程可追踪，避免自动造环境与真实能力提升脱节。
  - [Signed RL Environments](#signed-rl-environments)：给完整操作轨迹做外部签名并离线复算奖励，阻止智能体伪造测试或隐匿违规。
- **具身闭环**
  - [TensorOrbit](#tensororbit)：把图像或第一视角视频在10秒内变成并行物理沙盒，让机器人低成本反复试错。
  - [小恩协作机器人](#item-1)：用异构双臂、分层控制和仿真改代码闭环，提高家庭机器人执行长任务的可靠性。
- **评测归因**
  - [Model or Scaffold?](#model-or-scaffold)：用统计模型拆开底座模型、脚手架及其交互贡献，避免把系统总分误归因给模型。
  - [LongWM-Bench](#longwm-bench)：用60至180秒交互任务分别检验持续控制、场景重访记忆和物理因果一致性。
  - [OmniMemBench](#omnimembench)：固定多模态证据并分阶段评分，区分长期记忆失败来自检索遗漏还是回答误读。
- **安全监控**
  - [Interactive Monitoring](#interactive-monitoring)：执行中只对可疑行为提问，在不接管任务时把隐蔽副目标完成率从46.0%降至20.7%。
- **热点延伸**：[MediaStormBench-CameraLog](#mediastormbench-cameralog-log)、[特权在策略蒸馏](#item-14)、[LEAP](#leap-lean)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI年度清单](#rsi) 把独立留出、同算力复测用于更新验收：每轮隔离评测并校准评分器。
  - 迁移｜从 [BranchCert](#branchcert) 把随时有效认证用于候选筛选：逐题读分，置信下界转正即保留新版。
- **RobotEvolve**
  - 迁移｜从 [TensorOrbit](#tensororbit) 把观测转并行沙盒用于后训练：沙盒生成控制轨迹，真机只验优选策略。
  - 迁移｜从 [小恩协作机器人](#item-1) 把仿真评测—代码修改闭环用于长任务：分模块改控制器并设规则兜底。
- **EvalEvolve**
  - 延续｜[Model or Scaffold?](#model-or-scaffold) 留下模型与脚手架配对不足：做全交叉实验，报告主效应、交互项和置信区间。
  - 迁移｜从 [LongWM-Bench](#longwm-bench) 把控制、记忆、因果拆分用于世界模型评测：分别报告三项随时长的退化曲线。
- **AgentTrainEvolve**
  - 迁移｜从 [EnvOpt](#envopt) 把目标追踪用于环境造数：记录任务目标、实现版本、轨迹证据及训练后能力变化。
  - 迁移｜从 [Signed RL Environments](#signed-rl-environments) 把签名轨迹用于奖励审计：离线重算奖励并拒收缺事件证据的样本。
- **MonitorEvolve**
  - 延续｜[Interactive Monitoring](#interactive-monitoring) 留下提问强度的效用代价：比较固定与风险门控提问，测越轨率和任务成功率。
- **ResearchEvolve**
  - 迁移｜从 [RSI-Atlas](#rsi-atlas) 把引用链任务用于科研评测：冻结协议，对照检验新颖性、机制解释和可复验性。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-01/  

