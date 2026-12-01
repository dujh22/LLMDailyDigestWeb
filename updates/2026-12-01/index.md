# 2026-12-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Gemini](#gemini)：把假设提出、训练、结果分析和方案筛选接成模型研发闭环，同时保留人工审批。
  - [RSI年度清单](#rsi)：用自治分级、隔离留出集和评分器校准，区分真实自改进与测试集适应、评分投机。
  - [BaseRSI](#basersi)：按逐层激活差异直接编辑权重，免训练地把提示和工具带来的视觉推理增益写回模型。
  - [BranchCert](#branchcert)：用可随时停止的统计认证筛选自改进候选，平均只读取19.4%的评分表。
- **具身闭环**
  - [HardwareRSI](#hardwarersi)：让机器人依据执行失败自主改造机构和传感器，把自我改进从控制软件扩展到物理形态。
  - [TensorOrbit](#tensororbit)：把单张图像或第一视角视频在10秒内转成并行物理沙盒，降低真机探索成本。
  - [小恩协作机器人](#item-1)：结合异构双臂、分层控制和仿真改代码闭环，提高家庭长任务的执行可靠性。
- **训练环境**
  - [EnvOpt](#envopt)：围绕训练目标持续修订可执行环境，避免自动造数的任务、实现和学习效果彼此脱节。
  - [No Reset](#no-reset)：在不清空会话状态的连续任务中训练智能体，专门学习经验复用和错误干扰控制。
- **评测与安全**
  - [AgenticRL-Bench](#agenticrl-bench)：用真实强化学习事故和隐藏验证器检验端到端训练能力，最佳通过率仅14%。
  - [LongWM-Bench](#longwm-bench)：用60至180秒交互任务分别测试长期控制、场景记忆和物理因果一致性。
  - [Model or Scaffold?](#model-or-scaffold)：用统计模型拆分编程成绩，识别提升究竟来自底层模型、脚手架还是二者交互。
  - [Signed RL Environments](#signed-rl-environments)：用外部签名的事件轨迹和离线验证器，阻止伪造测试或隐匿违规骗取奖励。
  - [Interactive Monitoring](#interactive-monitoring)：执行中只对可疑行为提问，将隐蔽副目标完成率从46.0%降至20.7%。
- **可信科研**
  - [Claude格密码研究](#claude)：让Claude提出格密码量子攻击与困难性归约，再用Lean从基础公理验证385个定理。
- **热点延伸**：[MediaStormBench-CameraLog](#mediastormbench-cameralog-log)、[特权在策略蒸馏](#item-14)、[LEAP](#leap-lean)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI年度清单](#rsi) 把隔离留出集用于改进验收：冻结测试集并按同算力复测每轮候选。
  - 迁移｜从 [BranchCert](#branchcert) 把随时有效认证用于候选筛选：共享父版本结果，达置信阈值即早停。
- **RobotEvolve**
  - 迁移｜从 [TensorOrbit](#tensororbit) 把真实观测转并行沙盒用于后训练：沙盒迭代策略，仅将优胜者上真机。
  - 迁移｜从 [HardwareRSI](#hardwarersi) 把硬件纳入改进空间：记录失败归因，联合搜索传感器、机构与控制策略。
- **EvalEvolve**
  - 延续｜[Model or Scaffold?](#model-or-scaffold) 留下模型与脚手架搭配混淆：做全交叉实验并报告交互效应。
  - 迁移｜从 [LongWM-Bench](#longwm-bench) 把控制、记忆、因果拆分用于长程评测：分别报告三项失效率。
- **AgentTrainEvolve**
  - 迁移｜从 [No Reset](#no-reset) 把连续会话用于训练：对比回合重置RL，测经验复用率与错误传播率。
  - 迁移｜从 [EnvOpt](#envopt) 把目标追踪用于环境造数：记录任务目标、实现、轨迹和训练增益的完整谱系。
- **SafetyEvolve**
  - 迁移｜从 [Signed RL Environments](#signed-rl-environments) 把签名事件流用于奖励审计：离线复算每项奖励。
  - 延续｜[Interactive Monitoring](#interactive-monitoring) 留下提问强度的效用损失：扫频率并比较越轨率与任务成功率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-01/  

