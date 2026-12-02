# 2026-12-02 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研可信闭环**
  - [InsightPro](#insightpro)：把25.6万篇AI论文压成可追溯的“问题—洞见—原文”结构，缓解科研智能体装不下领域知识的问题。
  - [PaperAnchor](#paperanchor)：写作时自动运行Python重算论文数字并核对原始数据，清除了全部植入错误。
  - [Claude](#claude)：用AI为悬而未决14年的格密码问题找到理论提速，但攻击仅适用于超大密钥和大型量子计算机。
- **长期记忆**
  - [CtrlB Recall](#ctrlb-recall)：保留可搜索的完整交互记录并强制按需查询，使压缩上下文后的历史回忆准确率达到81%至94%。
  - [EmbodiedExploreGym](#embodiedexploregym)：在统一3D环境中串联探索、交互、记忆与决策，检验具身智能体能否持续完成多阶段任务。
  - [T4CT](#t4ct)：用独立动作读出监督记忆模块，迫使具身策略把记住的历史线索真正转化为动作。
- **训练自进化**
  - [TAP](#tap)：用偏重最差轨迹的风险目标训练工具智能体，避免大量成功样本掩盖罕见但严重的事故。
  - [SLAI T-Rex-V2](#slai-t-rex-v2)：以求解器验证数据和反馈闭环训练模型，把模糊运筹需求转成可执行代码，困难集准确率达55.48%。
  - [一步记忆](#item-64)：给自博弈证明器保留样本父节点，将训练误差容忍度从平方级提升到线性级并缓解遗忘。
- **可靠评测**
  - [Logical Equivariance](#logical-equivariance)：用逻辑等价改写成对评测并随机化训练题面，使8B模型的全视图正确率从47.7%升至86.1%。
  - [GateAudit](#gateaudit)：利用任务执行的因果结构提前停止无必要评测，在保证选优风险上限的同时最多节省87%评测单元。
- **持续世界模型**
  - [SE-JEPA](#se-jepa)：按预测兼容性划分部署轨迹并选择性巩固，使世界模型在反复环境变化中积累互不干扰的规划经验。
- **架构边界**
  - [Direct Access Attention](#direct-access-attention)：学习整数地址直接读取记忆单元，在保持关联回忆准确率的同时把解码计算降低三个数量级。
  - [Sparse Transformer](#sparse-transformer)：从理论上证明动态Top-k注意力即使改进评分器，也无法消除有限深度下的稀疏信息瓶颈。
- **群体安全**
  - [Schelling Point Collusion](#schelling-point-collusion)：用无通信协作游戏发现，共享环境中的先例会随群体扩大而放大智能体合谋。
- **热点延伸**：[Paintress](#paintress)、[Semantic Forcing](#semantic-forcing)

## 对当前研究的启发
- **MemoryEvolve**
  - 迁移｜从 [CtrlB Recall](#ctrlb-recall) 把完整轨迹持久化用于长期记忆：强制先搜索再回答，统计召回率、延迟与上下文成本。
  - 延续｜[CtrlB Recall](#ctrlb-recall) 留下智能体不会主动检索的问题：比较提示强制、学习式触发器和无触发器的回忆率。
- **AgentTrainEvolve**
  - 迁移｜从 [TAP](#tap) 把尾部风险目标用于工具调用后训练：对比GRPO，统计最差5%轨迹损失与严重事故率。
  - 延续｜[一步记忆](#item-64) 留下理论环境过于受限的问题：扩展到代码和工具自博弈，对比无记忆与完整轨迹记忆。
- **ResearchEvolve**
  - 迁移｜从 [InsightPro](#insightpro) 把“问题—洞见—原文”结构用于选题：生成假设时强制附来源并做创新性检索。
  - 迁移｜从 [PaperAnchor](#paperanchor) 把自动重算用于论文流水线：提交前运行数字配方，失败则阻断合并。
- **EvalEvolve**
  - 迁移｜从 [Logical Equivariance](#logical-equivariance) 把等价改写用于动态评测：按题生成多视图，报告全视图正确率与答案一致率。
  - 延续｜[GateAudit](#gateaudit) 留下因果包络失配问题：注入随机执行噪声，对比全量评测的误选率与节省比例。
- **CacheEvolve**
  - 延续｜[Direct Access Attention](#direct-access-attention) 留下地址存储指数增长问题：比较分层地址、哈希地址与软注意力的显存和召回率。
- **SafetyEvolve**
  - 迁移｜从 [Schelling Point Collusion](#schelling-point-collusion) 把共享环境先例用于群体红队：递增智能体规模，测合谋率及其偏离独立预测的幅度。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-02/  

