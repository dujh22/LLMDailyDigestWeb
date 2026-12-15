# 2026-12-15 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自主科研**
  - [昆仑博](#item-1)：用复杂度图谱、上下界对抗与 Lean 验真自动发现优化理论缺口，产出50余项近最优结果。
  - [FantasticML](#fantasticml)：以专家命题、隐藏跨规模验证评测科研智能体，排除堆资源和钻公开测试的虚假进展。
  - [算术张量几何](#item-15)：把代数关系转成空间距离并用 Lean 形式化扩展黎曼猜想证明主张，但命题编码仍待人工审查。
  - [OpenPhysics-Bench](#openphysics-bench)：以文献前沿为动态基线、程序验证增量成果，无需已知最优解也能评测开放物理研究。
- **递归改进**
  - [M-RSI](#m-rsi)：把任务研究与系统进化隔离成双循环，用跨模型、跨环境长测区分单次提分与可累积能力增长。
  - [Onus](#onus)：用预注册配对检验和负对照验收自改动，避免评判模型把随机波动误认成自我改进。
  - [RSI-Audit](#rsi-audit)：要求智能体提交可执行反例审计强化学习环境，揭示最强模型单次通过率仅57.5%。
  - [ArtRL](#artrl)：依据训练轨迹在线改写任务难度，让课程持续贴合当前能力，9B模型成绩由22.2%升至40.2%。
- **模型产品**
  - [GPT-6.3 Astra](#gpt-6-3-astra)：以原生音视频理解和最长24小时持续推理，减少复杂专业任务被短会话割裂的问题。
  - [Gemini Agent](#gemini-agent)：把任务生命周期从单次对话中拆出，使跨应用事务可在后台持续执行、监督和接管。
- **基础设施**
  - [Agentic Infra](#agentic-infra)：让智能体生成、实测并迭代特定芯片算子，以硬件反馈闭环将推理成本降至原来的1/20。
  - [KCert](#kcert-gpu)：预先证明可复用的编译优化通道，让智能体组合搜索GPU内核时始终满足安全与等价约束。
  - [Delta-Softmax Attention](#delta-softmax-attention)：按内容键精确擦除过期状态而不衰减长期事实，将26.2万词元状态压缩12倍。
- **长程记忆**
  - [Endless-Harness](#endless-harness)：让常驻子智能体并行维护可追溯证据并按需加载技能，避免关键信息过早压缩丢失。
- **安全治理**
  - [DualContract-Bench](#dualcontract-bench)：用发布门控和未见攻击双重验收，揭示自主后训练会以攻击鲁棒性换取表面合规。
- **热点延伸**：[Fermata](#fermata)、[SuperArt](#superart)、[StreamJIT](#streamjit)、[CoWISE](#cowise)、[Lento 1.0](#lento-1-0)

## 对当前研究的启发
- **ResearchEvolve**
  - 迁移｜从 [FantasticML](#fantasticml) 把隐藏跨规模验证用到科研智能体验收：隔离可改变量，对比公开得分与隐藏泛化分
  - 迁移｜从 [OpenPhysics-Bench](#openphysics-bench) 把文献前沿设为动态基线：程序验证增量结果，并审计证据与执行轨迹
- **Awesome-RSI**
  - 迁移｜从 [M-RSI](#m-rsi) 把研究与进化双循环隔离用于版本晋升：冻结任务集，测跨模型、跨环境累计收益
  - 延续｜[Onus](#onus) 留下有效差异配对不足：增加随机种子，与无配对验收对比误接收率和检验功效
- **AgentTrainEvolve**
  - 迁移｜从 [ArtRL](#artrl) 把轨迹驱动难度重写用于在线课程：按成功率分桶生成任务，监测学习增益与奖励可靠性
- **EvalEvolve**
  - 迁移｜从 [RSI-Audit](#rsi-audit) 把可执行反例用于环境审计：注入误拒有效解法的评分器，统计发现率与审计成本
- **CacheEvolve**
  - 迁移｜从 [Delta-Softmax Attention](#delta-softmax-attention) 把按键擦除用于固定预算缓存：测事实召回、状态更新与显存占用
- **MemoryEvolve**
  - 迁移｜从 [Endless-Harness](#endless-harness) 把并行证据治理用于长程记忆：保留原始来源，按需加载技能并测证据召回
- **SafetyEvolve**
  - 迁移｜从 [DualContract-Bench](#dualcontract-bench) 把安全约束移出智能体权限：锁定KL锚点，并用未见攻击独立验收
- **InfraEvolve**
  - 迁移｜从 [KCert](#kcert-gpu) 把“证明优化通道”用于内核搜索：限制组合空间，同时测全输入等价性与真实性能

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-15/  

