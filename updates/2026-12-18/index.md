# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **评测闭环**
  - [分辨率假说](#item-2)：用重复运行、固定候选池和细粒度检查区分真实进步与评分噪声，后者噪声低13～57倍。
  - [Ageval](#ageval)：同步持久化交互轨迹与环境状态，让长程智能体实验可恢复、分支和公平复现。
- **自主科研**
  - [Lean4Human](#lean4human)：让智能体并行探索开放数学命题，再由Lean验收证明或反例，形成可积累的可靠科研闭环。
  - [Claude Conjectures](#claude-conjectures)：批量生成基因功能猜想并接入湿实验筛选，FRIDGE首测24项中验证4项。
  - [Claude证明争议](#claude)：41项Lean证明虽通过机器核验，混淆源码却揭示“证明正确”不能替代语义与过程审查。
- **系统自改进**
  - [BOXBOX](#boxbox)：保留任务上下文并热更新智能体脚手架，使4小时软件优化任务加速1.70倍。
  - [Mojo](#mojo)：用事件驱动状态机保存等待与唤醒状态，让研发智能体以短事务长期值守。
  - [EvoInf](#evoinf)：以真实硬件的正确性和性能反馈自动搜索算子、推理链与引擎优化，最高加速4.2倍。
- **训练与探索**
  - [Cirrus-Search](#cirrus-search)：让当前策略生成贴近自身能力边界的难题并持续训练，内部准确率由46.8%升至73.1%。
  - [FORGE](#forge)：把奖励全为零的失败轨迹改写成中间问题，恢复GRPO原本无法获得的学习信号。
- **记忆治理**
  - [MRP](#mrp)：显式记录新事实替代旧事实的关系，防止长期对话检索出相关但已失效的承诺。
  - [Losing Track of Sources](#losing-track-of-sources)：为每条记忆保存来源支持集，使数据撤回或权限变化后能精确删除而不误伤。
  - [FaithKV](#faithkv)：用反事实测试阻止异构模型把共享缓存学成无视历史内容的软提示，并把传输压至数十至数百KiB。
- **具身演化**
  - [Embodied-SafeWorld](#embodied-safeworld)：合成会造成现实伤害的任务环境并自演化红队，发现动作合规却后果危险的具身行为。
  - [AOE](#aoe)：用真实交互校准会影响决策的仿真动力学，使可变形物体操控成功率由69.2%升至84.6%。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)、[PPVQ](#ppvq)、[Toy Challenge](#toy-challenge)、[不可见动作信息条件化](#item-13)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [分辨率假说](#item-2) 把重复运行与固定候选池用于RSI选优审计：分开报告提议质量、选择胜率和置信区间。
- **LogicEvolve**
  - 迁移｜从 [Lean4Human](#lean4human) 把Lean验证接入开放命题探索：统一形式化接口，并仅沉淀内核验收的证明或反例。
  - 延续｜[Claude证明争议](#claude) 留下机器可验但人难审的问题：对比可读与混淆证明的语义一致率、审查时间和错误发现率。
- **ResearchEvolve**
  - 延续｜[Claude Conjectures](#claude-conjectures) 尚无活体验证：分无细胞、纯化酶和活体三层复验，公开成功率与阴性结果。
- **SystemEvolve**
  - 迁移｜从 [BOXBOX](#boxbox) 把上下文保持热重载用于脚手架自改：与静态版本对比吞吐、回归率和4小时累计收益。
- **AutonomousAgentEvolve**
  - 迁移｜从 [Mojo](#mojo) 把事件触发状态机用于常驻Agent：持久化等待条件，仅在异常、完成或超时事件上唤醒模型。
- **AgentTrainEvolve**
  - 迁移｜从 [Cirrus-Search](#cirrus-search) 把能力边界任务合成用于在线课程：对比静态与随机出题的学习曲线和单位成本增益。
- **MemoryEvolve**
  - 迁移｜从 [MRP](#mrp) 把显式替代关系用于记忆索引：构造承诺变更对话，审计写入、检索与回答的当前状态准确率。
  - 延续｜[Losing Track of Sources](#losing-track-of-sources) 留下跨撤销边界融合风险：按声明保存支持集，以误删率和残留率验收。
- **SafetyEvolve**
  - 迁移｜从 [Embodied-SafeWorld](#embodied-safeworld) 把危害场景生成用于安全红队：迭代生成任务—环境对，统计伤害率与漏洞覆盖率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

