# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研闭环**
  - [Lean4Human](#lean4human)：让智能体并行探索开放命题，再用Lean自动验收证明与反例，解决自主科研成果难可靠积累的问题。
  - [Claude Conjectures](#claude-conjectures)：把基因功能猜想批量生成接入湿实验与阴性结果公开，首测24个候选中4个有效。
  - [Claude证明争议](#claude)：以命题语义、依赖公理和源码可读性分层审计，揭示机器验过的证明仍可能无法被同行理解和复核。
- **自进化评测**
  - [分辨率假说](#item-2)：用重复运行、固定候选池和细粒度行为检查区分真实改进与评分噪声，解释自进化为何难以稳定选优。
  - [Ageval](#ageval)：同步持久化智能体轨迹与环境状态，使长程评测可恢复、可分支，避免崩溃后重跑和配置差异破坏公平比较。
- **系统自改进**
  - [BOXBOX](#boxbox)：让编码智能体依据任务经验热更新自身脚手架且保留上下文，长程软件优化4小时加速1.70倍。
  - [Mojo](#mojo)：用事件驱动状态机管理等待、唤醒和恢复，让研发智能体无需维持超长会话也能长期值守。
  - [EvoInf](#evoinf)：让智能体在真实国产芯片上自动搜索并验证算子、推理链和引擎优化，最高加速4.2倍。
- **训练演化**
  - [Cirrus-Search](#cirrus-search)：让当前策略搜索并合成恰好位于能力边界的难题，使智能体准确率从46.8%升至73.1%。
- **记忆治理**
  - [MRP](#mrp)：显式记录新事实对旧事实的替代关系，避免长期对话检索因旧承诺更相关而返回过期状态。
  - [Losing Track of Sources](#losing-track-of-sources)：为每条记忆保存声明级来源支持集，使数据撤回或权限变化时能精确删除而不残留、误删。
- **安全与具身**
  - [Embodied-SafeWorld](#embodied-safeworld)：合成会造成现实伤害的场景并让红队持续演化，捕获动作合规但整体后果危险的具身行为。
  - [AOE](#aoe)：用真实交互校准会影响决策的仿真动力学，并与策略协同更新，将柔性物体操控成功率提升至84.6%。
- **缓存压缩**
  - [AOD](#aod)：按压缩对未来续写行为的影响分配缓存精度，避免只保住当前注意力却破坏后续生成，KL散度降低10%–12%。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)、[PPVQ](#ppvq)、[Toy Challenge](#toy-challenge)、[不可见动作信息条件化](#item-13)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [分辨率假说](#item-2) 把提议与选择分开评测：固定候选池重复运行，报告Quality@K、方差和选优稳定率。
- **ResearchEvolve**
  - 迁移｜从 [Lean4Human](#lean4human) 把机器可判定验收接入开放问题探索：先形式化命题，再并行搜索证明与反例。
  - 延续｜[Claude Conjectures](#claude-conjectures) 尚无活体验证：设细胞、动物两级实验，对比随机筛选并报告命中率和阴性结果。
- **AutonomousAgentEvolve**
  - 迁移｜从 [Mojo](#mojo) 把长会话改成事件唤醒短事务：持久化状态，由训练异常、定时器和人工消息触发运行。
- **CodeEvolve**
  - 迁移｜从 [BOXBOX](#boxbox) 把脚手架热更新用于编码智能体：每轮保留任务上下文，对比固定脚手架的性能与回退率。
- **InfraEvolve**
  - 迁移｜从 [EvoInf](#evoinf) 把真实硬件反馈用于优化搜索：以正确性为门槛，按吞吐、时延和显存自动保留候选。
- **AgentTrainEvolve**
  - 迁移｜从 [Cirrus-Search](#cirrus-search) 把能力边界搜索用于课程生成：按当前失败率造题，并用证据图过滤无解任务。
- **MemoryEvolve**
  - 延续｜[MRP](#mrp) 在状态不可判定时仍有误差下界：构造带撤回标签语料，对比纯相关检索并测当前状态准确率。
  - 迁移｜从 [Losing Track of Sources](#losing-track-of-sources) 把声明级支持集用于记忆撤销：模拟来源失效，测残留率与误删率。
- **SafetyEvolve**
  - 迁移｜从 [Embodied-SafeWorld](#embodied-safeworld) 把后果级危害判定用于红队：生成动作合规但结果伤人的场景，按伤害率验收。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

