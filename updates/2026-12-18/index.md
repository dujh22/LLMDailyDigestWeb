# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自主科研**
  - [Lean4Human](#lean4human)：把开放数学与量子问题拆成形式命题，由智能体搜索证明或反例并用 Lean 自动验真。
- **自进化闭环**
  - [分辨率假说](#item-2)：用重复运行、固定候选池和分层指标区分真实进步与评分噪声，避免自进化系统选错方案。
  - [BOXBOX](#boxbox)：让编码智能体保留任务上下文并热更新自身脚手架，使四小时软件优化加速比达到 1.70 倍。
  - [Apriel Agent](#apriel-agent)：自动合成可验收任务并按难度分阶段训练，以约 1.25 万 GPU 小时增强企业智能体且不损通用能力。
- **常驻系统**
  - [Mojo](#mojo)：用事件驱动状态机替代超长会话，让研发智能体按平台事件醒来、处理任务并持续更新技能。
- **具身智能**
  - [Embodied-SafeWorld](#embodied-safeworld)：生成危险场景并让红队持续自我演化，发现动作合规但实际会伤人的具身风险。
  - [Cosmos-Latent-Policy](#cosmos-latent-policy)：直接读取视频世界模型的内部状态控制机器人，省去生成未来画面的成本并取得 81.0% 实机成功率。
- **长程多模态**
  - [StreamDuo](#streamduo)：分别用历史字幕和近期原始帧保存远近信息，兼顾无限视频流的长期回忆与实时观察。
  - [PixVerse-Omni](#pixverse-omni)：以稀疏注意力、按画面分派专家和硬件协同降低长视频成本，实现 90 秒 2K 连贯生成。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)、[PPVQ](#ppvq)、[Toy Challenge](#toy-challenge)、[不可见动作信息条件化](#item-13)

## 对当前研究的启发
- **ResearchEvolve**
  - 迁移｜从 [Lean4Human](#lean4human) 把形式验证用于科研验收：将开放问题编码为 Lean 命题，搜索证明与反例并交由内核校验。
- **EvalEvolve**
  - 迁移｜从 [分辨率假说](#item-2) 把评估分辨率用于自进化审计：固定候选池重复运行，以 Quality@K 分测提议器和选择器。
  - 延续｜[分辨率假说](#item-2) 留下行为检查无法修复错误选择：对比多种选择器，以真实增益识别率和迭代退化率评估。
- **SystemEvolve**
  - 迁移｜从 [BOXBOX](#boxbox) 把上下文保持热更新用于脚手架演化：版本化运行时修改，失败自动回滚并比较单位时间收益。
  - 迁移｜从 [Mojo](#mojo) 把事件状态机用于常驻 Agent：按训练异常唤醒短事务，持久化状态、技能和待办后立即休眠。
- **AgentTrainEvolve**
  - 迁移｜从 [Apriel Agent](#apriel-agent) 把可验证分级任务用于后训练：对比固定课程，评测任务成功率、样本效率和通用能力保持率。
- **RobotEvolve**
  - 迁移｜从 [Cosmos-Latent-Policy](#cosmos-latent-policy) 把世界模型潜状态用于控制：冻结视频模型训练轻量动作头，比较像素预测策略的时延与成功率。
  - 迁移｜从 [Embodied-SafeWorld](#embodied-safeworld) 把自演化红队用于上线测试：迭代生成危险—安全任务对，统计伤害率与漏洞发现增速。
- **MemoryEvolve**
  - 迁移｜从 [StreamDuo](#streamduo) 把历史语义与近期原始输入分库存储：训练证据路由器，评测远期回忆和当前感知准确率。
- **NewModel**
  - 迁移｜从 [PixVerse-Omni](#pixverse-omni) 把稀疏注意力与专家路由用于长视频基线：测 90 秒生成的连贯性、显存、时延和画质。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

