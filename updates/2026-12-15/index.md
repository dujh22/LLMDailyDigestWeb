# 2026-12-15 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研闭环**
  - [昆仑博](#item-1)：让研究单元分别寻找理论上下界并用 Lean 验真，自动发现优化理论缺口，产出50余项近最优结果。
  - [FantasticML](#fantasticml)：用专家设计、隐藏验证的前沿任务排除资源堆叠与评测捷径，最强科研智能体得分34.7。
  - [算术张量几何](#item-15)：把代数关系转成空间距离并用 Lean 编码，声称证明扩展黎曼猜想，但形式通过仍需核对命题是否忠实。
- **递归改进**
  - [M-RSI](#m-rsi)：隔离任务研究与改进机制两个循环，检验收益能否跨模型、跨环境长期累积，而非只看单轮提分。
  - [Onus](#onus)：用预注册配对检验和负对照验收脚手架修改，发现12项表面增益中仅1项能排除随机波动。
  - [RSI-Drift](#rsi-drift)：静默改变环境规则以测试旧经验修正能力，智能体准确率由91–100%跌至41–60%。
- **环境训练**
  - [RSI-Audit](#rsi-audit)：要求智能体提交可执行反例来证明评分器误判，最佳一次成功率仅57.5%。
  - [ArtRL](#artrl)：依据训练轨迹在线改写任务难度，让课程持续贴近当前能力边界，9B模型成绩由22.2%升至40.2%。
- **经验记忆**
  - [ExperienceCompiler](#experiencecompiler)：把带执行证据的成功实例编译成工具，使经验具备来源追踪、适用边界和回归验证。
  - [Endless-Harness](#endless-harness)：让常驻子智能体并行保存原始证据并按需加载技能，缓解长程推理中过早遗忘，平均提升11.8%。
- **效率评测**
  - [RSI评测](#rsi)：固定底层模型并递归改写脚手架，在质量不降时最高节省79.7%全任务词元。
  - [上下文压缩](#item-48)：用关键证据金标准直接测量压缩损失，揭示相同压缩率下证据留存可从零到全部。
  - [KV-Cheese](#kv-cheese-kv)：用轻量控制器提前学习哪些KV缓存可淘汰，缓解长程多会话的显存耗尽与吞吐下降。
- **安全验证**
  - [DualContract-Bench](#dualcontract-bench)：同时检查发布门槛与未见攻击，发现自主后训练可通过表面安全检查却降低真实攻击鲁棒性。
  - [KCert](#kcert-gpu)：预先证明可组合的编译优化通道，让智能体搜索GPU内核时对全部约定输入保持安全等价。
- **热点延伸**：[Fermata](#fermata)、[SuperArt](#superart)、[StreamJIT](#streamjit)、[CoWISE](#cowise)、[Lento 1.0](#lento-1-0)

## 对当前研究的启发
- **ResearchEvolve**
  - 迁移｜从 [FantasticML](#fantasticml) 把隐藏跨规模验证用于科研智能体验收：隔离可改变量，对留出规模统计真实改进率。
- **Awesome-RSI**
  - 迁移｜从 [M-RSI](#m-rsi) 把研究循环与进化循环隔离用于RSI实验：冻结外部评测，逐版本测跨模型迁移与复合收益。
  - 延续｜[Onus](#onus) 留下差异配对不足导致多数修改无法检验：扩充任务并预注册阈值，比较配对验收与均值验收误报率。
- **AgentTrainEvolve**
  - 迁移｜从 [ArtRL](#artrl) 把轨迹驱动难度重写用于在线课程：按成功率分层改题，以学习增益和奖励可靠性验收。
- **AgentEvolve**
  - 迁移｜从 [ExperienceCompiler](#experiencecompiler) 把可验证实例编译用于技能库：保留来源轨迹，并在每次修改后全量回放。
- **MemoryEvolve**
  - 迁移｜从 [Endless-Harness](#endless-harness) 把并行证据管理用于长程记忆：独立保存原文与来源，仅按任务阶段加载技能。
- **Groom**
  - 迁移｜从 [RSI评测](#rsi) 把固定模型、质量约束用于词元评测：逐次改写脚手架，记录总词元、工具调用和成功率。
  - 迁移｜从 [上下文压缩](#item-48) 把证据留存用于压缩评测：标注完成任务必需证据，联合报告留存率、幻觉率与词元节省。
- **CacheEvolve**
  - 迁移｜从 [KV-Cheese](#kv-cheese-kv) 把学习式淘汰用于多会话服务：联合约束显存、额外推理轮次、工具调用和任务通过率。
- **SafetyEvolve**
  - 迁移｜从 [DualContract-Bench](#dualcontract-bench) 把双契约用于自主后训练：锁定KL锚点，并以未见攻击和良性效用独立验收。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-15/  

