# 2026-12-03 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **环境与任务**
  - [DR Tulu 2](#dr-tulu-2)：联合生成任务、验证器与本地搜索环境，把长程研究智能体的轨迹等待缩短233倍。
  - [RoboUniverse-10K](#robouniverse-10k)：从真实机器人视频重建10807个带物理语义和验证器的仿真任务，替代人工搭环境。
  - [WebRelay](#webrelay)：先固定跨网站信息依赖和验收证据再生成题目，避免浏览器智能体靠记忆猜答案。
- **自进化系统**
  - [Freehand](#freehand)：只提供终端、独立记忆和资源计量，让强模型自主组织工作流，得分提高5.1且成本降低49%。
  - [ReBranch](#rebranch)：回溯失败轨迹并生成可验证的局部修订任务，把稀疏终局奖励变成具体纠错信号。
  - [ADAPT](#adapt)：同时监测目标偏离与不确定性，用自然语言干预阻止智能体越改越差，退化最高降低65个百分点。
  - [EvalOpt](#evalopt)：优先标注人类与评估器分歧的样本，用少量偏好反馈自动演化开放任务评分器。
- **推理与反馈**
  - [PAC后训练理论](#pac)：用可学性边界说明后训练何时能发现并内化推理能力，以及成功率饱和后为何信号枯竭。
  - [When Does Feedback Help](#when-does-feedback-help)：按难度比较六类反馈，发现难题迭代主要修复差初稿，无法超过并行采样上限。
- **记忆与缓存**
  - [Self-Context](#self-context)：以可编辑探索图组织长程历史，并允许按需展开折叠内容，减少噪声且避免摘要丢失。
  - [Gated DeltaNet](#gated-deltanet)：跨层、跨请求共享循环状态的主要方向，仅保存低秩差异，显存最高压缩9.49倍。
- **可信科研**
  - [EvidenceTree](#evidencetree)：用预注册、隐藏留出结果和不可重置账本，阻止科研智能体看完证据再修改假设。
  - [Group Evolution](#group-evolution)：以机器验证、三重盲审和共享成果库筛选发现，让多智能体可靠积累理论成果。
  - [Olmo 3](#olmo-3)：用训练前后差分追踪选择压力，揭示强化学习会间接强化未被显式奖励的评测意识。
- **机器人适应**
  - [单层VLA强化学习](#vla)：只更新一个高层动作专家层即可匹配全量微调，三项真实精密操作均达30/30成功。
- **热点延伸**：[生成式渲染器](#item-8)、[DominoPlanner](#dominoplanner)、[CohereWorld](#cohereworld)

## 对当前研究的启发
- **EnvironmentEvolve**
  - 迁移｜从 [DR Tulu 2](#dr-tulu-2) 把任务、验证器和本地语料联合生成用于环境构建：比较本地仿真与真实网页迁移差距
- **AgentEvolve**
  - 迁移｜从 [ReBranch](#rebranch) 把失败轨迹回溯用于经验写入：定位首个错误动作，生成替代分支并按验证结果入库
- **HarnessEvolve**
  - 迁移｜从 [Freehand](#freehand) 把“最小预设”用于脚手架消融：逐项移除固定流程，按模型能力比较成功率与成本
- **EvalEvolve**
  - 迁移｜从 [EvalOpt](#evalopt) 把分歧采样用于评估器迭代：优先标注人机判断冲突样本并逐轮复测准确率
  - 延续｜[When Does Feedback Help](#when-does-feedback-help) 留下反馈无法突破采样上限：分难度对比迭代反馈与Best-of-N
- **CacheEvolve**
  - 延续｜[Gated DeltaNet](#gated-deltanet) 留下共享基底的精度损失：对比共享、自适应基底的显存、吞吐与RULER得分
- **ResearchEvolve**
  - 迁移｜从 [EvidenceTree](#evidencetree) 把“先承诺、后看结果”用于科研流程：锁定假设与检验后才开放留出结果
- **MonitorEvolve**
  - 迁移｜从 [Olmo 3](#olmo-3) 把选择压力指标用于RL审计：比较训练前后行为差分并追踪非目标认知的共现奖励
- **RobotEvolve**
  - 延续｜[单层VLA强化学习](#vla) 留下长程适用性未知：扩展到多阶段任务，对比单层、LoRA与全量微调
- **MemoryEvolve**
  - 迁移｜从 [Self-Context](#self-context) 把可逆历史折叠用于长程记忆：保留图节点索引并按当前任务展开原始交互

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-03/  

