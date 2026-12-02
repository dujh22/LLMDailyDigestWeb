# 2026-12-02 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **安全审计**
  - [Claude](#claude)：借助模型为14年未解的结构化格问题找到理论提速，但攻击仅在超大密钥和大型量子机下成立。
  - [TAP](#tap)：用侧重最差轨迹的训练目标惩罚罕见严重事故，避免大量成功样本掩盖工具智能体的尾部风险。
  - [无标签共享错误检测](#item-19)：用互补命题的一致性下界，无需人工答案即可发现多个模型共同认可同一错误的风险。
  - [Tool Ablation](#tool-ablation)：以只读工具保留环境信息但移除操作能力，分清智能体依赖的是工具行动还是信息入口。
- **训练与推理**
  - [SLAI T-Rex-V2](#slai-t-rex-v2)：用求解器验数据、多阶段强化学习和执行纠错闭环，把模糊运筹需求转成可运行代码。
  - [TSC](#tsc)：用动态抽样优先选择可能产生奖励差异的题目，减少无效生成并提高强化学习训练效率。
  - [Logical Equivariance](#logical-equivariance)：用逻辑等价改写配对训练，让8B模型面对不同题面仍全答对的比例从47.7%升至86.1%。
  - [Sparse Transformer](#sparse-transformer)：从理论上证明动态稀疏注意力即使改进选词评分，也无法消除有限深度下的信息传递瓶颈。
- **长期记忆**
  - [CtrlB Recall](#ctrlb-recall)：保留可搜索的完整交互记录并按需回查，以81%至94%的准确率恢复被上下文压缩丢失的历史。
  - [H-Mem+](#h-mem)：让摘要保留原始来源链接并分层打包证据，在固定预算下将检索与回答令牌减少95.04%。
  - [T4CT](#t4ct)：给记忆增加独立的动作监督，解决机器人虽记住历史线索却不据此行动的问题。
- **持续世界模型**
  - [SE-JEPA](#se-jepa)：按预测兼容性划分部署经验并选择性巩固，使世界模型在反复环境变化中持续积累规划知识。
- **真实环境评测**
  - [EmbodiedExploreGym](#embodiedexploregym)：用可配置三维环境统一评测探索、交互、记忆和决策能否串成长程任务。
  - [GameSWE](#gameswe)：把代码真正加载进游戏与服务器运行，检验仓库测试覆盖不到的生命周期和运行时集成错误。
- **科研工程**
  - [PACT](#pact)：用论文要求、代码、实验和结论之间的追踪图逐阶段审查，提前截断论文复现中的偏差累积。
- **热点延伸**：[Paintress](#paintress)、[Semantic Forcing](#semantic-forcing)

## 对当前研究的启发
- **MemoryEvolve**
  - 迁移｜从 [CtrlB Recall](#ctrlb-recall) 把完整轨迹搜索用到长期记忆：持久化工具输入输出，并与摘要检索比较召回率和令牌成本。
  - 延续｜[H-Mem+](#h-mem) 未计记忆构建与本地计算成本：补测端到端时延、算力和跨会话证据召回率。
- **SafetyEvolve**
  - 迁移｜从 [TAP](#tap) 把尾部风险目标用到高权限智能体训练：对比GRPO的最差1%事故率和平均任务成功率。
  - 延续｜[无标签共享错误检测](#item-19) 跨领域泛化弱：按领域留一测试，比较同家族与跨家族配对的AUROC和校准误差。
- **AgentTrainEvolve**
  - 迁移｜从 [SLAI T-Rex-V2](#slai-t-rex-v2) 把执行器验证闭环用到工具训练：按生成、执行、诊断、修复四阶段分配奖励。
  - 迁移｜从 [TSC](#tsc) 把奖励方差预选用到RL rollout：在线估计题目价值并对比均匀采样的准确率与生成量。
- **EvalEvolve**
  - 迁移｜从 [Tool Ablation](#tool-ablation) 把只读替代条件加入工具评测：分别报告操作增益、信息增益和任务成功率。
  - 迁移｜从 [Logical Equivariance](#logical-equivariance) 把等价改写用于动态评测：统计单题准确率与全改写一致正确率。
- **ResearchEvolve**
  - 迁移｜从 [PACT](#pact) 把实现追踪图用到自动科研：为每项论文主张绑定代码、运行记录和结果表并逐阶段验收。
- **PhysicalEvolve**
  - 迁移｜从 [T4CT](#t4ct) 把独立动作读出监督用到记忆策略：对比记忆召回率、动作依从率和长程任务成功率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-02/  

