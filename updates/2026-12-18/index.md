# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **可靠进化**
  - [分辨率假说](#item-2)：用重复运行与固定候选池分离真实改进和评分噪声，避免自进化系统把随机波动选成进步。
  - [BOXBOX](#boxbox)：让编码智能体依据任务反馈热更新自身脚手架且保留上下文，4小时软件优化加速1.70倍。
  - [Mojo](#mojo)：用事件触发的短任务替代超长会话，使研发智能体能休眠、唤醒并长期值守训练流程。
  - [Ageval](#ageval)：同步保存智能体轨迹与环境状态，使长程评测崩溃后可恢复、分支并公平复现。
- **自主科研**
  - [Lean4Human](#lean4human)：让多个智能体并行探索开放命题，再由Lean机器核验每个证明或反例。
  - [Claude Conjectures](#claude-conjectures)：批量生成基因功能猜想并接入湿实验，首轮24个候选中验证出4个有效结果。
- **训练信号**
  - [Cirrus-Search](#cirrus-search)：让当前策略搜索并合成恰好位于能力边界的难题，将内部准确率从46.8%提高到73.1%。
  - [Matched-Outcome Paradox](#matched-outcome-paradox)：用一次奖励提升需同时掌握多少未知技能来预测训练难度，弥补最终得分无法指导课程排序的问题。
- **记忆治理**
  - [MRP](#mrp)：显式记录新事实替代旧事实的关系，防止长期对话检索把相关但已失效的承诺当成当前状态。
  - [Losing Track of Sources](#losing-track-of-sources)：为每条记忆保存来源支持集，使数据撤回或权限变化时能精确删除而不误伤其他事实。
  - [AOD](#aod)：按压缩后未来续写是否改变分配缓存精度，将生成分布偏差降低10%–12%。
- **具身闭环**
  - [Embodied-SafeWorld](#embodied-safeworld)：自动生成危险场景并让红队持续进化，发现动作合规但现实后果仍会伤人的具身风险。
  - [AOE](#aoe)：用真实交互校准会影响决策的仿真动力学，再联合优化策略，使软体操控成功率从69.2%升至84.6%。
- **系统优化**
  - [EvoInf](#evoinf)：让智能体在真实国产芯片上自动改写并验证算子、推理链路和引擎，最高加速4.2倍。
- **模型协作**
  - [COBIR](#cobir)：根据当前推理状态选择强模型接管或仅给提示，以较低强模型成本修正弱模型错误。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)、[PPVQ](#ppvq)、[Toy Challenge](#toy-challenge)、[不可见动作信息条件化](#item-13)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [分辨率假说](#item-2) 把重复运行与固定候选池用于自改进验收：分别报告均值、方差和Quality@K。
- **ResearchEvolve**
  - 迁移｜从 [Lean4Human](#lean4human) 把机器可判定验证接入开放问题探索：先形式化命题，再并行搜索证明与反例。
  - 延续｜[Claude Conjectures](#claude-conjectures) 尚无活体验证：比较体外与活体命中率，并完整统计阴性结果。
- **AutonomousAgentEvolve**
  - 迁移｜从 [Mojo](#mojo) 把事件唤醒用于常驻Agent：按任务状态触发短run，持久化等待条件与执行结果。
- **CodeEvolve**
  - 迁移｜从 [BOXBOX](#boxbox) 把上下文保持热更新用于编码脚手架：每次改动后跑留出任务，回滚性能退化版本。
- **InfraEvolve**
  - 迁移｜从 [EvoInf](#evoinf) 把真实硬件执行设为搜索裁判：联合验收正确性、吞吐、时延和显存。
- **MemoryEvolve**
  - 迁移｜从 [MRP](#mrp) 把事实替代关系加入记忆索引：构造新旧承诺对，测当前状态召回率与旧状态误用率。
  - 延续｜[Losing Track of Sources](#losing-track-of-sources) 尚会跨撤销边界错误融合：按声明建支持集，测试撤回精度与误删率。
- **AgentTrainEvolve**
  - 迁移｜从 [Cirrus-Search](#cirrus-search) 把能力边界搜索用于课程生成：按当前通过率筛题，并用独立验证器剔除伪难题。
- **PhysicalEvolve**
  - 迁移｜从 [AOE](#aoe) 把决策敏感动力学用于仿真校准：优先拟合会改变动作选择的参数，比较真机成功率与交互成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

