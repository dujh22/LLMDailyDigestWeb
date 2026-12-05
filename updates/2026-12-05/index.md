# 2026-12-05 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Waiting for Gödel](#waiting-for-g-del)：固定被修改目标并前后对比编辑者，区分系统变强与改进能力本身变强。
  - [StageGate-RSI](#stagegate-rsi)：用阶段归因、配对基准和统计门控，防止漏洞智能体从高噪声轨迹学偏。
- **环境与训练**
  - [Harbor](#harbor)：用门禁测试、行为探针和隔离判分，生成可训练且不奖励作弊的智能体环境。
  - [AgentEvolver](#agentevolver)：联合自造任务、经验导航和差异化归因，降低持续训练的探索与数据成本。
- **可信推理**
  - [RLVR](#rlvr)：逐轮核查证据、动作和状态，揭示结果奖励提高胜率却不能保证推理过程可靠。
  - [Tracepiler](#tracepiler)：把自然语言推理当作程序，同时验证每步结论与理由，定位正确答案中的首个隐错。
- **记忆与技能**
  - [NoteTaker](#notetaker)：按记忆对后续任务的实际回报训练笔记更新，连续任务成功率从33.6%升至53.8%。
  - [SKILLTIDE](#skilltide)：把生产执行证据转成局部技能修复和回归用例，将企业智能体缺陷率降至3.05%。
- **可信执行**
  - [EnterpriseSim](#enterprisesim)：用并发故障仿真和SQL状态直验，识别任务成功但共享数据库已被破坏的情况。
  - [RSInfer](#rsinfer)：以控制面契约和事务式热重载，隔离智能体改写推理引擎时的状态污染与静默错误。
- **开放科研**
  - [Hy4](#hy4)：开放数学模型权重、未解题基准和原始证明轨迹，使证明结果能够复核和复用。
  - [数字鼠](#item-23)：让智能体自主预测、刺激并在线校准活体实验，构建相关性最高0.95的小鼠数字孪生。
- **推理系统**
  - [Ark](#ark)：逐词元判断重要内容留在KV缓存还是压入循环状态，降低长上下文推理内存。
- **热点延伸**：[SWM2](#swm2)、[AnyFlow 2.0](#anyflow-2-0)、[Passive VLMs](#passive-vlms)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Waiting for Gödel](#waiting-for-g-del) 把固定目标前后测用到RSI验收：同预算比较编辑者的下一轮增益与成本。
  - 延续｜[StageGate-RSI](#stagegate-rsi) 留下修复后假设漂移：对比仅给漏洞位置与完整证据，统计原假设保持率和误报率。
- **AgentTrainEvolve**
  - 迁移｜从 [AgentEvolver](#agentevolver) 把任务生成、经验导航和轨迹归因接入训练：分别消融并测样本效率与成功率。
  - 延续｜[RLVR](#rlvr) 留下胜率与过程可靠性脱节：逐轮标注证据、动作、状态一致性，对比各检查点成功率。
- **EnvironmentEvolve**
  - 延续｜[Harbor](#harbor) 留下主观任务难以程序判分：对比规则验证与模型裁判，测公平性、难度和奖励作弊率。
- **MemoryEvolve**
  - 迁移｜从 [NoteTaker](#notetaker) 把后续任务回报用于记忆写入：对保留与删除决策训练，测未来成功率和词元成本。
- **SafetyEvolve**
  - 迁移｜从 [EnterpriseSim](#enterprisesim) 把提交门和数据库锁用于企业智能体：并发压测不安全提交、误拦率与p99延迟。
- **InfraEvolve**
  - 迁移｜从 [RSInfer](#rsinfer) 把事务式热重载用于引擎自改写：测重载耗时、状态污染率和失败回滚率。
- **LogicEvolve**
  - 迁移｜从 [Tracepiler](#tracepiler) 把结论与理由双重验证用于思维链审计：对比逐步判真，测首错召回率。
- **ResearchEvolve**
  - 延续｜[数字鼠](#item-23) 留下新刺激预测不稳：留出刺激做在线校准与冻结模型对照，测相关性和幅度误差。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-05/  

