# 2026-12-23 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **自进化全景**
  - [ICLR 2027 自进化趋势](#iclr-2027-296)：拆解 296 篇自进化论文：近六成改提示、工具等外部脚手架而非模型权重，但继承与评测器偏差都能制造假收益，收益查账本身成了独立课题。
  - [FlashRSI](#flashrsi-rsi)：把 15 种自我改进算法、33 个基准打包成统一框架首次公平对比：多数算法换到分布外任务反而变差，限制改动范围常比放开全改更有效。
  - [Mini-Frontier-Lab](#mini-frontier-lab-rsi)：用 29 项模拟前沿模型研发全流程的长程任务测自我改进能力：8 个前沿模型中最好的达标率仅 3.4%，卡在不会换思路而非执行差。
- **技能自博弈**
  - [R²Orch](#r-orch)：用自我对弈加逐步撤除技能当自动课程，解决多技能编排训练里课程靠人工、技能价值测不准的问题，AIME 2026 达 81.33%。
- **评测基准**
  - [CyberPlayground](#cyberplayground)：在真实开源项目里合成位置、形态可控的新漏洞，让安全审计评测从「数找到多少」升级为「解释为何漏掉」，最强模型召回仅 61.7%。
  - [Hidden Positives](#hidden-positives-llm)：发现代码检索基准漏标 92.6% 的有效实现，用统一 LLM 重标协议修复评测失真，并构建 1.93 亿对数据集训练嵌入模型。
  - [MiaodaBench](#miaodabench)：用「浏览器实测可用性＋九维美学量表」双轴奖励智能体评测编码智能体交付完整可运行应用的能力，此前无基准覆盖此场景。
- **具身智能**
  - [CoSiT](#cosit)：物理引擎管物理、视频生成管视觉，让机器人先在廉价仿真里试错、再带着试验记录上真机，动作段减少 62%。
  - [SwiftWAM](#swiftwam)：在冻结的紧凑视觉特征上从零训练轻量世界-动作模型，单张 RTX 4090 以 15-30Hz 实时闭环操控机械臂，胜过十亿参数预训练模型。
  - [LLScenes](#llscenes-3d)：用编码智能体把真实环境扫描自动建模成可编辑、可物理仿真的 3D 场景，渲染一致性做自动验证，首批 2000 个。
- **深度研究**
  - [Ichnia](#ichnia)：把研究过程外化为「候选答案＋正反证据＋待解问题」的结构化状态、压缩时也不丢，训出专攻医学证据综合的 35B 深度研究智能体。
- **热点延伸**：[LEAP](#leap-lean-4)、[Spatial Intelligence](#spatial-intelligence)、[AsyncRUA](#asyncrua)、[SyncStream](#syncstream)

## 对当前研究的启发

- **AgentEvolve**
  - 迁移｜从 [R²Orch](#r-orch) 把「同任务随机隐藏技能的配对对照」用到技能库价值评估：每个技能带/不带各跑同批任务，以成功率差淘汰无效技能。
- **AgentTrainEvolve**
  - 迁移｜从 [R²Orch](#r-orch) 把「逐步撤除技能当课程＋同组 rollout 随机隐藏技能」用到 GRPO 训练：配对差构造优势信号，任务按可学习性筛选。
  - 延续｜[R²Orch](#r-orch) 留下「初始技能需按数据集手工定制」的问题：让模型从交互轨迹自动归纳种子技能，与手工版对比最终性能与零技能部署表现。
- **Awesome-RSI**
  - 迁移｜从 [ICLR 2027 自进化趋势](#iclr-2027-296) 把 296 篇论文数据库按 6 轴检索收录进清单：用其「真命中」界定与收益审计结论筛掉假提升条目。
- **EvalEvolve**
  - 迁移｜从 [Hidden Positives](#hidden-positives-llm) 把统一 LLM 重标协议用到基准维护：对 top-10 候选重标注，排查负例中语义等价的漏标正例。
  - 迁移｜从 [CyberPlayground](#cyberplayground) 把「位置、形态、共存可控合成」用到抗污染出题：按维度控制变量生成变体，让评测能解释失败原因。
- **ResearchEvolve**
  - 延续｜[Mini-Frontier-Lab](#mini-frontier-lab-rsi) 留下「最强模型也困在第一条思路」的探索瓶颈：给研发 agent 加 K 次无效重跑即强制换假设的机制，对比达标率与换思路次数。
- **MemoryEvolve**
  - 迁移｜从 [Ichnia](#ichnia) 把「候选答案＋正反证据＋待解问题」结构化状态用到记忆巩固：压缩按字段保留并与工具输出核对，对比自由摘要的证据漂移率。
- **RobotEvolve**
  - 迁移｜从 [CoSiT](#cosit) 把「物理引擎管物理＋视频扩散管视觉」的解耦管线用到 sim-to-real 环节：仿真试错后带试验记录上真机，统计动作段降幅。
- **EnvironmentEvolve**
  - 迁移｜从 [LLScenes](#llscenes-3d) 把「编码智能体渲染-对比-修订」管线用到环境合成：把扫描或文字描述转成可编辑代码化场景，渲染一致性当验证信号。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-23/  

