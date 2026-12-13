# 2026-12-13 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统自进化**
  - [AgentOpt](#agentopt)：让智能体同时改进技能、脚手架、训练环境和评测器，避免只优化模型权重留下系统瓶颈。
  - [JEV](#jev)：把工具调用计划转成类型化结构，由轻量验证器筛出高风险步骤再交大模型复核，降低逐步审查成本。
  - [Weight Space Misfolding](#weight-space-misfolding)：建立权重编辑攻击模型，揭示攻击者可直接修改参数向其他模型注入未授权行为。
- **闭环进化**
  - [Play2Evolve](#play2evolve)：让智能体自主试玩、修复并回放比较，以真实交互反馈持续升级游戏代码、玩法和视觉素材。
  - [RSIGames-PlayBench](#rsigames-playbench)：用版本与逐局轨迹追溯自学习增益，发现多数提升实际来自执行器更换而非规则学习。
  - [DriveVerse](#driveverse)：让交通参与者与驾驶策略闭环互动并自动制造复合冲突，测得现有策略在险境中仅有20%至50%成功率。
- **推理可信**
  - [OpenAI数学手稿](#openai)：公开12篇AI参与生成的数论证明及Lean验证进度，让重大数学结论接受形式化与同行双重审查。
  - [WISE-GRPO](#wise-grpo)：用弱模型能否从推理前缀恢复答案作为过程奖励，无需逐步人工标注即可压制无证据推断。
- **持续泛化**
  - [ScePA](#scepa)：用球面原型识别未知数据域，再在隔离的低秩参数空间适配，兼顾无回放学习中的路由与防遗忘。
  - [IsoCal-TTA](#isocal-tta)：用扰动前后预测是否一致估计无标签样本正确性，在线校准分布漂移下的置信度并将误差降低逾六成。
- **推理基础设施**
  - [CoRoll](#coroll)：让异步强化学习的不同策略版本共享采样实例并按轨迹还原权重，吞吐最高提升2.90倍。
  - [LoopExit](#loopexit)：让长上下文预填充提前退出并共享KV缓存，使循环Transformer在128K上下文下首词提速近2倍。
- **长程模型**
  - [GPT-6.3 Astra](#gpt-6-3-astra-24)：把单任务连续试错时间扩展至24小时，使复杂编程与专业任务不再受固定推理时长限制。

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [AgentOpt](#agentopt) 把全栈组件都设为进化对象用到RSI实验：分别改技能、脚手架、环境和评测器，记录各自边际增益
- **TaskEvolve**
  - 迁移｜从 [Play2Evolve](#play2evolve) 把试玩—修改—回放比较用到任务迭代：保存修改前后录像，按缺陷消除与体验提升筛选版本
  - 延续｜[Play2Evolve](#play2evolve) 尚缺跨类型长期验证：覆盖三类游戏连续迭代十版，对比一次生成，评测缺陷率与玩家留存
- **EvalEvolve**
  - 迁移｜从 [RSIGames-PlayBench](#rsigames-playbench) 把执行器设为预注册对照用到自学习评测：固定角色与版本，分别报告绝对表现和净增益
- **JevEvolve**
  - 迁移｜从 [JEV](#jev) 把类型化计划与风险升级门控用到工具调用：小模型先判风险，仅将越阈值步骤交大模型复核
- **EvolveLRM**
  - 迁移｜从 [WISE-GRPO](#wise-grpo) 把“证据能否恢复答案”用到过程奖励：训练弱模型委员会复原结论，以恢复率奖励推理前缀
- **AgentTrainEvolve**
  - 迁移｜从 [CoRoll](#coroll) 把逐轨迹策略绑定用到异步RL采样：共享实例混批多版本，按锚点与稀疏增量精确还原权重
- **GeneralizeEvolve**
  - 迁移｜从 [ScePA](#scepa) 把未知域路由与低秩适配联动用到持续学习：无领域标签测试路由准确率、遗忘率和新域性能
- **CacheEvolve**
  - 迁移｜从 [LoopExit](#loopexit) 把后半程仅保留末端窗口用到长上下文缓存：扫描退出层与窗口大小，测首词延迟、显存和准确率
- **SafetyEvolve**
  - 延续｜[Weight Space Misfolding](#weight-space-misfolding) 尚未证明自传播：构造签名与篡改权重对照，测行为注入率、检出率和恢复时间

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-13/  

