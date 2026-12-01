# 2026-12-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自改进审计**
  - [Gemini](#gemini)：让 AI 参与假设、建模、训练和评估，并保留人工审批，加快模型研发而不冒充全自主闭环。
  - [AgenticRL-Bench](#agenticrl-bench)：把真实强化学习事故改成带隐藏验证器的端到端任务，揭示最佳智能体真实通过率仅 14%。
  - [RSI年度清单](#rsi)：用自治分级、独立留出集和评分器校准，区分真实能力提升与测试集适应、评分投机。
  - [BaseRSI](#basersi)：根据逐层激活差异定位外部框架带来的增益，无需训练便将提示和工具能力写入模型权重。
- **具身闭环**
  - [小恩协作机器人](#item-1)：用异构双臂、分层控制和“仿真评测—自动改代码”闭环，提高家庭长任务的执行可靠性。
  - [WISER-RL](#wiser-rl)：用模型适时接管制造成功经验并筛选回放，让机器人仅凭一次演示在八项任务上达到 100% 成功率。
  - [TensorOrbit](#tensororbit)：把图片或第一视角视频在 10 秒内变成可交互沙盒，让机器人并行试错后再部署真机。
  - [具亮计划](#agent)：以上层智能体规划监督、下层具身模型执行的 API 架构，免去新任务逐项采数和训练。
- **世界与记忆**
  - [LongWM-Bench](#longwm-bench)：用最长 180 秒、含场景重访的交互任务，分别检验世界模型的持续控制、记忆和因果一致性。
  - [EponaX](#eponax)：压缩多视角画面并按候选轨迹动态更新场景证据，在车载算力内实现 10 Hz 道路规划。
  - [SuperNav-1.5](#supernav-1-5)：把语义地点、几何位置和可执行路线统一存入空间记忆，支持机器人跨会话连续找多个目标。
- **决策与协作**
  - [LightDecision-1](#lightdecision-1)：用不受排列顺序影响的注意力同时比较任意数量动作，消除顺序偏差并输出校准置信度。
  - [AI 编程反思](#item-4)：在生成代码与产品行为之间加入人类可读脚本层，让开发者直接理解和控制关键决策。
- **热点延伸**：[MediaStormBench-CameraLog](#mediastormbench-cameralog-log)、[特权在策略蒸馏](#item-14)、[LEAP](#leap-lean)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI年度清单](#rsi) 把独立留出集用于自改进验收：冻结题目与评分器，逐轮同算力复测并审计分数漂移。
  - 迁移｜从 [BaseRSI](#basersi) 把激活差异驱动的权重编辑用于能力内化：分别内化提示与工具增益，比较保留率和迁移率。
- **EvalEvolve**
  - 迁移｜从 [AgenticRL-Bench](#agenticrl-bench) 把真实事故和隐藏验证器用于 Agent 评测：对比自报完成率、验证通过率与误报率。
  - 迁移｜从 [LongWM-Bench](#longwm-bench) 把重访任务用于长程评测：分别统计控制成功率、状态记忆率和因果违例率。
- **RobotEvolve**
  - 迁移｜从 [WISER-RL](#wiser-rl) 把模型接管和冲突感知回放用于单演示训练：对比随机探索、全量回放和选择性回放。
  - 迁移｜从 [小恩协作机器人](#item-1) 把仿真评测—改代码闭环用于控制器进化：每轮回归长任务并只保留通过安全规则的修改。
- **EnvironmentEvolve**
  - 迁移｜从 [TensorOrbit](#tensororbit) 把视频转交互环境用于场景扩增：按可执行性、视觉一致性和真机迁移成功率筛选沙盒。
- **JevEvolve**
  - 迁移｜从 [LightDecision-1](#lightdecision-1) 把置换等变比较用于工具路由：随机打乱候选顺序，评测选择一致率与置信度误差。
- **MonitorEvolve**
  - 延续｜[Gemini](#gemini) 尚未实现全自主研发：分阶段撤除人工审批，对比研发速度、无效实验率和高风险改动漏检率。
- **PhysicalEvolve**
  - 延续｜[EponaX](#eponax) 仅测四条路线且每百公里需接管 3–5 次：扩展长尾路况并统计接管率、碰撞率和规划时延。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-01/  

