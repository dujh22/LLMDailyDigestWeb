# 2026-12-05 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Waiting for Gödel](#waiting-for-g-del)：固定被改目标、仅替换演化前后编辑者，首次隔离测量系统是否更会制造下一轮改进。
  - [Self-Applying Improvers](#self-applying-improvers)：在相同调用预算下对照自改写与固定驱动器，发现修改自身不等于算法改进能力更强。
  - [StageGate-RSI](#stagegate-rsi)：用分阶段归因与统计门控筛选更新，避免漏洞智能体从高噪声误报中学偏。
- **训练与技能**
  - [AgentEvolver](#agentevolver)：联合自主出题、经验引导探索和轨迹贡献归因，减少智能体训练的人工数据与无效试错。
  - [I2S](#i2s)：把强模型的成功干预提炼成跨任务技能，使固定小模型持续变强并最多节省63.2%加权词元。
  - [EviPilot](#evipilot)：用可验证奖励训练主动取证和反馈纠错，无需昂贵仿真轨迹也能迁移到具身执行。
- **环境与评价**
  - [Harbor](#harbor)：用门禁测试、行为探针和隔离判分合成环境，使可运行任务同时具备真实验收与抗作弊能力。
  - [RLVR](#rlvr)：以逐轮证据、动作和状态审计揭示，结果奖励虽能提高胜率，却不能保证多轮推理可靠。
  - [BISCUIT](#biscuit)：让候选解答与评价量规共同演化，避免开放任务中的固定标准随能力提升失去区分力。
- **可信推理**
  - [Tracepiler](#tracepiler)：把自然语言推理当作程序，分别验证每步结论及其声称的理由，定位正确答案中的隐藏错误。
  - [Hy4](#hy4)：开放模型权重、未解题基准和原始证明轨迹，使数学推理结果能够复现、审查并区分证明与未解尝试。
- **长期记忆**
  - [NoteTaker](#notetaker)：以后续任务回报训练笔记更新策略，让智能体按长期效用保留经验，成功率由33.6%升至53.8%。
  - [DUNE](#dune)：沿证据依赖图传播事实变更，同步修正由旧事实形成的结论、回答和计划。
- **可靠运行**
  - [RSInfer](#rsinfer)：用控制面契约和无状态热重载隔离代码更新与GPU状态，避免智能体改写推理引擎时污染在线服务。
  - [EnterpriseSim](#enterprisesim)：以并发故障仿真和SQL状态直验发现任务成功背后的数据库破坏，并用提交门拦截危险写入。
- **热点延伸**：[SWM2](#swm2)、[AnyFlow 2.0](#anyflow-2-0)、[Passive VLMs](#passive-vlms)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Waiting for Gödel](#waiting-for-g-del) 把“固定目标、只替换编辑者”用于RSI验收：同目标同预算比较迭代前后改进增益
  - 延续｜[Self-Applying Improvers](#self-applying-improvers) 仅覆盖单模型非思考模式：扩展多模型与模式，报告增益、方差和等效检验
- **AgentTrainEvolve**
  - 迁移｜从 [AgentEvolver](#agentevolver) 把任务自生成与轨迹贡献归因用于训练循环：按步骤消融后续回报并更新奖励权重
  - 延续｜[RLVR](#rlvr) 留下胜率与过程可靠性脱节：逐检查点比较成功率及证据、动作、状态三类一致率
- **EnvironmentEvolve**
  - 延续｜[Harbor](#harbor) 留下主观任务判分与奖励作弊问题：对比规则、模型裁判和混合裁判的公平性、误判率及作弊率
- **MemoryEvolve**
  - 迁移｜从 [NoteTaker](#notetaker) 把后续任务回报用于记忆写入：按记忆删除消融估计多步收益，再训练保留策略
- **LogicEvolve**
  - 迁移｜从 [Tracepiler](#tracepiler) 把“结论正确且理由有效”用于推理验收：分别验证两项并统计首错位置
- **InfraEvolve**
  - 迁移｜从 [RSInfer](#rsinfer) 把事务式热重载用于引擎自改写：更新前校验状态身份，失败时原子回滚代码与绑定
- **SafetyEvolve**
  - 延续｜[EnterpriseSim](#enterprisesim) 留下并行写入风险：对比提交门与提交门加数据库锁的不安全提交率、误拦率和延迟
- **EvalEvolve**
  - 迁移｜从 [BISCUIT](#biscuit) 把量规协同演化用于动态评测：每轮用新答案诊断区分度并经外部证据审查后更新量规

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-05/  

