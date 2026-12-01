# 2026-12-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Gemini](#gemini)：把提出假设、训练、分析和选后续实验串成模型研发闭环，在人工审批下加速下一代模型迭代。
  - [RSI年度清单](#rsi)：用分级、独立留出集和评分器校准，区分真实能力增长与迎合测试、钻评分漏洞。
  - [BaseRSI](#basersi)：按逐层激活差异直接编辑权重，无需训练即可把提示和工具带来的视觉推理增益写回模型。

- **评测验真**
  - [AgenticRL-Bench](#agenticrl-bench)：以真实强化学习事故和隐藏验证器检验研发智能体，最佳可验证任务通过率仅14%。
  - [RSI-Atlas](#rsi-atlas)：从论文引用链生成可执行研究任务，以冻结协议检查每轮改进能否复验、解释和累积。
  - [BranchCert](#branchcert)：用可随时停止的统计检验认证新版是否优于旧版，平均只需读取19.4%的评分表。
  - [Model or Scaffold?](#model-or-scaffold)：用统计模型拆分编程成绩，避免把脚手架增益误判为底层模型能力。

- **可信训练**
  - [Signed RL Environments](#signed-rl-environments)：用外部签名的操作轨迹和离线验证器，阻止智能体伪造测试或隐匿违规骗取奖励。
  - [EnvOpt](#envopt)：持续追踪训练目标、环境实现和学习结果，避免工具智能体自动造数时三者脱节。

- **长期记忆**
  - [OmniMemBench](#omnimembench)：固定证据并分阶段测量构建、检索和回答，定位多模态长期记忆究竟在哪一步失效。
  - [LongWM-Bench](#longwm-bench)：用60至180秒交互任务分别检验长期控制、场景重访记忆和物理因果一致性。

- **具身闭环**
  - [HardwareRSI](#hardwarersi)：让机器人根据执行失败自主改造机构与传感器，把自我改进从控制软件扩展到物理形态。
  - [小恩协作机器人](#item-1)：以异构双臂、规则兜底和仿真改代码闭环，提高家庭机器人执行长任务的可靠性。

- **常驻智能体**
  - [Bots](#bots)：用消息触发、经验纠正和授权内目标调整，让智能体跨任务持续参与科研协作而非等待单次指令。

- **热点延伸**：[MediaStormBench-CameraLog](#mediastormbench-cameralog-log)、[特权在策略蒸馏](#item-14)、[LEAP](#leap-lean)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI年度清单](#rsi) 把独立留出、同算力复测和评分器校准用于改进验收：三项均通过才接受新版。

- **EvalEvolve**
  - 迁移｜从 [AgenticRL-Bench](#agenticrl-bench) 把真实事故和隐藏验证器用于动态评测：比较自报完成率与外部验证通过率。

- **AgentTrainEvolve**
  - 迁移｜从 [Signed RL Environments](#signed-rl-environments) 把签名事件日志用于奖励审计：离线重算奖励并检测删改、伪造和违规。
  - 迁移｜从 [EnvOpt](#envopt) 把训练目标追踪用于环境生成：记录目标、实现、轨迹和学习增益的逐项对应关系。

- **HarnessEvolve**
  - 延续｜[Model or Scaffold?](#model-or-scaffold) 留下模型与脚手架组合交叉不足：做全因子实验，以成功率和交互效应归因。

- **MemoryEvolve**
  - 迁移｜从 [OmniMemBench](#omnimembench) 把固定证据分阶段诊断用于记忆评测：分别统计线索覆盖、检索相关性和回答正确率。
  - 迁移｜从 [LongWM-Bench](#longwm-bench) 把长时重访任务用于记忆压力测试：设置60、120、180秒间隔并测状态保持率。

- **RobotEvolve**
  - 迁移｜从 [HardwareRSI](#hardwarersi) 把执行失败转成硬件修改提案：与仅改策略基线比较成功率、改造成本和回滚率。
  - 迁移｜从 [小恩协作机器人](#item-1) 把仿真评测—代码修改闭环用于双臂控制：保留规则兜底并逐轮真机验收。

- **AutonomousAgentEvolve**
  - 迁移｜从 [Bots](#bots) 把消息触发和授权内目标调整用于常驻循环：记录唤醒原因、目标变更、经验写回及人工干预率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-01/  

