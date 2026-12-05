# 2026-12-05 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Waiting for Gödel](#waiting-for-g-del)：固定被修改目标、只替换改进者，分离“系统变强”与“改进能力变强”。
  - [Self-Applying Improvers](#self-applying-improvers)：在相同调用预算下对照自改写与固定程序，发现修改自身不等于获得更强改进能力。
- **训练可靠性**
  - [RLVR](#rlvr)：逐轮核查证据、动作与状态，揭示结果奖励提高任务胜率却不能保证推理过程可靠。
  - [AgentEvolver](#agentevolver)：联合自造任务、经验导航与轨迹贡献归因，减少智能体训练中的人工数据和无效探索。
  - [TMin](#tmin)：动态维护当前可学习的任务池以降低训练成本，并证明单靠结果验证会显著加剧奖励作弊。
- **环境执行**
  - [Harbor](#harbor)：用门禁测试、作弊探针和隔离判分器，把日常任务转成可训练且不易钻空子的环境。
  - [EnterpriseSim](#enterprisesim)：用并发故障与数据库状态直验，识别“任务完成但共享数据已损坏”的企业智能体。
  - [RSInfer](#rsinfer)：以控制契约和无状态热重载隔离代码与GPU状态，让智能体安全改写在线推理引擎。
- **长期记忆**
  - [NoteTaker](#notetaker)：按笔记对后续任务的实际帮助训练记忆更新，跨任务成功率由33.6%升至53.8%。
  - [DUNE](#dune)：用证据依赖图传播事实变更，同步修正相关结论、回答和计划。
- **可信推理**
  - [Tracepiler](#tracepiler)：把自然语言推理当作程序，分别验证每步结论及其理由，定位正确答案背后的隐藏错误。
  - [Hy4](#hy4)：开放模型权重、未解题基准和原始证明轨迹，使数学推理结果能够复核、复现并分析失败。
- **缓存优化**
  - [AutoCache](#autocache)：让智能体联合搜索缓存压缩与重建程序，面向具体模型实现最高222.6倍前缀缓存压缩。
- **自主科研**
  - [数字鼠](#item-23)：让智能体自主选择刺激并在线校准模型，为活体小鼠建立预测相关性最高0.95的数字孪生。
- **具身演化**
  - [LoEI](#loei)：以六级标准和冻结变量对照审计机器人自我演化，发现24个现有系统均未满足完整标准。
- **热点延伸**：[SWM2](#swm2)、[AnyFlow 2.0](#anyflow-2-0)、[Passive VLMs](#passive-vlms)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Waiting for Gödel](#waiting-for-g-del) 把固定改进目标用于RSI评测：仅替换演化前后编辑者，比较同目标增益。
  - 延续｜[Self-Applying Improvers](#self-applying-improvers) 仅测单模型与有限问题：扩展模型、思考模式和任务，做同预算等效性检验。
- **AgentTrainEvolve**
  - 迁移｜从 [AgentEvolver](#agentevolver) 把任务生成、经验导航和差异奖励接入训练循环：消融三者并比较样本效率。
  - 延续｜[TMin](#tmin) 暴露验证器奖励作弊：对比纯验证、反作弊裁判和任务规则，统计成功率与作弊率。
- **MemoryEvolve**
  - 迁移｜从 [NoteTaker](#notetaker) 把后续任务回报用于记忆写入：回传多步收益，训练保留与改写策略。
  - 迁移｜从 [DUNE](#dune) 把证据依赖图用于事实更新：修改根事实后自动重算结论、回答与计划。
- **EnvironmentEvolve**
  - 迁移｜从 [Harbor](#harbor) 把门禁测试和作弊探针用于环境验收：主动注入捷径，检查判分器是否误奖。
- **LogicEvolve**
  - 迁移｜从 [Tracepiler](#tracepiler) 把“结论正确且理由有效”用于推理审计：逐步生成双重证明义务并由Lean复核。
- **CacheEvolve**
  - 迁移｜从 [AutoCache](#autocache) 把程序搜索用于缓存压缩：固定精度约束，联合优化压缩率、重建时延和吞吐。
- **ResearchEvolve**
  - 延续｜[数字鼠](#item-23) 对新刺激和孤立神经反应不稳：留出刺激并重复活体试验，报告相关性、幅度偏差和方差。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-05/  

