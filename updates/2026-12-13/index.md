# 2026-12-13 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归自进化**
  - [AgentOpt](#agentopt)：让智能体同时改写技能、脚手架、训练环境和评测器，突破只优化模型权重的局部改进。
  - [RSIGames-PlayBench](#rsigames-playbench)：用版本与逐局轨迹追溯自学习增益，发现多数提升其实来自执行器更换。
- **长程智能体**
  - [GPT-6.3 Astra](#gpt-6-3-astra)：以最长24小时的持久运行模式维持目标并自主纠错，处理单次会话难以完成的复杂任务。
- **任务演化**
  - [Play2Evolve](#play2evolve)：让智能体反复试玩、修改并比较版本，使游戏代码、玩法和视觉素材依据真实交互共同演化。
- **可信推理**
  - [OpenAI数学手稿](#openai)：公开12篇AI参与生成的数论证明及Lean验证进度，让重大数学结论接受形式化与人工双重审查。
  - [JEV](#jev)：用类型明确的计划和轻量风险判别器筛出可疑工具调用，仅在必要时启动昂贵的大模型审查。
  - [WISE-GRPO](#wise-grpo)：以弱模型能否从推理证据恢复正确答案作为奖励，无需逐步标注即可抑制牵强推断。
- **泛化适应**
  - [ScePA](#scepa)：用球面原型识别未知数据域并隔离低秩参数更新，在不保存旧样本时同时减少错路由和遗忘。
  - [IsoCal-TTA](#isocal-tta)：以扰动前后预测是否一致估计无标签样本的正确性，使分布漂移下的校准误差降低逾六成。
- **系统效率**
  - [CoRoll](#coroll)：按轨迹绑定策略版本并以稀疏权重差量重构，合并异步强化学习的长尾批次，吞吐最高提升2.90倍。
  - [LoopExit](#loopexit)：让长上下文预填充提前退出并共享KV缓存，使128K上下文的首词生成接近提速一倍。
- **环境评测**
  - [DriveVerse](#driveverse)：自动生成复合交通冲突并闭环控制参与者，揭示驾驶策略在安全关键场景中仅有20%至50%成功率。
- **权重安全**
  - [Weight Space Misfolding](#weight-space-misfolding)：建立直接修改模型权重注入未授权行为的威胁模型，暴露权重编辑流水线的新攻击面。

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [AgentOpt](#agentopt) 把技能、脚手架、环境和评测统一作为可变对象用到RSI搜索：逐层单改，以能力增益、成本和回退率筛选
- **EvalEvolve**
  - 延续｜[RSIGames-PlayBench](#rsigames-playbench) 留下执行器对照为事后加入、因果证据不足：预注册执行器对照，比较冻结后绝对表现与增益排名
- **TaskEvolve**
  - 延续｜[Play2Evolve](#play2evolve) 留下游戏类型少且依赖视频人工评价：扩展三类游戏和十轮版本演进，比较留存、缺陷率与体验评分
- **JevEvolve**
  - 迁移｜从 [JEV](#jev) 把类型化计划和风险阈值用到工具调用门控：训练小判别器，仅将高风险步骤升级给大模型复核
- **GeneralizeEvolve**
  - 迁移｜从 [ScePA](#scepa) 把球面原型路由用到无回放持续学习：隐藏域标签，联合统计路由准确率、新域性能和旧域遗忘
  - 迁移｜从 [IsoCal-TTA](#isocal-tta) 把扰动一致性用到无标签置信度校准：按数据流在线拟合单调映射，跟踪ECE与准确率
- **EvolveLRM**
  - 迁移｜从 [WISE-GRPO](#wise-grpo) 把“证据能否恢复答案”用到过程奖励：组建弱模型委员会，对比结果奖励、人工步骤奖励与恢复奖励
- **CacheEvolve**
  - 迁移｜从 [LoopExit](#loopexit) 把预填充早退与共享KV用到长上下文服务：按长度扫描退出点，测首词延迟、显存、吞吐和精度
- **InfraEvolve**
  - 迁移｜从 [CoRoll](#coroll) 把逐轨迹版本绑定用到异步RL调度：合并多版本长尾批次，对比吞吐、重构误差和策略一致性
- **SafetyEvolve**
  - 延续｜[Weight Space Misfolding](#weight-space-misfolding) 留下自传播与实攻能力未证实：构造授权编辑和恶意编辑对照，测检出率、恢复时间与行为扩散

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-13/  

