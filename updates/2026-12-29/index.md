# 2026-12-29 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **递归自改进**
  - [可靠RSI综述](#rsi)：64页综述用「改进对象×反馈来源」双轴为自我改进 Agent 绘制七阶段路线图，并给出机制可改、跨代可继承、收益可验证三条硬门槛——更强的智能体不必然有更强的改进器。
  - [Do Better Answers Make Better Learners?](#do-better-answers-make-better-learners)：在前提全部可验证的合成世界里检验「模型学自己的答案」：巩固已验证结论能大幅泛化到新表述，但答案更好并不学得更快——瓶颈在巩固机制而非答案质量。
  - [Spatial-RSI](#spatial-rsi)：让固定模型的空间任务脚手架自我改写，每次改动先作为假设交几何仿真器验证、通过才保留，9 个基准平均提升 16.4 分。
- **评测审计**
  - [Edit还是Rerun](#edit-rerun)：用四组对照实验拆解反思式提示优化器的修复增益：仅原样重跑不改代码就能复现至少 45%，其「从失败中学习」大半是随机波动与选择效应。
  - [Lookup Is Not All You Need](#lookup-is-not-all-you-need)：审计 197 次高风险工具调用决策，发现 98 次证据不全仍照常执行——只看动作的评测会掩盖决策前的证据缺口，应改审实际取得的证据。
- **智能体记忆**
  - [Engram](#engram)：给智能体加带验证与逐笔记账的共享记忆层，33 次真实运行仅净省 2.2% 信用、多数单次为净亏——复用须具体、可验证、高价值才偿得起检索审查成本。
  - [Pesto](#pesto)：用门控潜空间记忆跨轮保留推理证据并以记忆引导注意力，解决长程智能体最终答案不反映此前推理结论的问题——结论丢失发生在潜空间而非可见文本。
  - [Length+Temporal LRE](#length-temporal-lre)：发现学习式记忆淘汰评分暗藏「越长越该留」的伪相关，先中和长度偏置、再叠加时序与语义信号，固定预算下完整证据集保留率 55→87。
- **KV 缓存压缩**
  - [PinForge-QuasiQuant](#pinforge-quasiquant-kv)：发现 KV 缓存量化误差的主源是键通道的直流偏置而非分布形状：先减每通道均值再旋转，误差可降数百倍，2-bit 压缩省 7.4 倍显存且保住检索精度。
  - [HAPC](#hapc-kv)：针对「压缩时还不知道用户会问什么」的缓存压缩，用五个通用探针问题的注意力直接测模型答题时会看哪里，20% 内存下准确率 80.4%→89.2%。
- **算力基础设施**
  - [NumericBridge](#numericbridge)：用智能体自动定位并修复大模型在 GPU 与 NPU 软件栈间的数值差异，社区已验证 279 个修复、3 个 PR 合入上游，把每次诊断沉淀为可复用案例资产。
  - [Kanon](#kanon-npu)：用递归自改进的优化器自动生成并调优 NPU 内核，验证过的调度策略蒸馏成跨算子跨芯片的共享知识库，端到端推理最高提速 4.26 倍。
- **具身自进化**
  - [Obs2Act](#obs2act)：把机器人执行经验拆成文字策略与可执行感知工具两个库并协同演化，不更新参数即可跨任务复用并压缩日志上下文，长程操作成功率提升 40 个百分点。
  - [可验证经验缩放物理智能](#item-30)：把前沿模型的探索全部前置到并行仿真中做闭环自我改进，免人工演示地产出零云端推理、零样本直接上真机的机器人策略，LIBERO 达 100%。
- **环境合成**
  - [SciEnv-Paper](#scienv-paper)：从 6 万余篇顶刊论文自动合成 3391 个可执行、可验证的科研环境，把「复现论文」变成可量化的奖励锚点，解决科研智能体缺大规模真实环境的问题。
- **热点延伸**：[Uspace](#uspace)、[Talk2Switch](#talk2switch)、[SteerGen](#steergen)、[Skydive Duo](#skydive-duo)

## 对当前研究的启发

- **CacheEvolve**
  - 迁移｜从 [PinForge-QuasiQuant](#pinforge-quasiquant-kv) 把「先减每通道均值再旋转量化」用到 KV 压缩管线：把 transformers.Cache 替换为 PinForgeKVCache，测 2-bit 下长上下文检索精度与显存节省。
- **MemoryEvolve**
  - 迁移｜从 [Engram](#engram) 把「复用前判重＋逐笔成本入账」用到记忆系统评测：对每次记忆检索与审查逐笔记信用成本，报告净收益而非总节省，定位复用转正的条件。
  - 延续｜[Length+Temporal LRE](#length-temporal-lre) 留下「下游答案准确率未测量」：在 SubtleMemory 上补测各驱逐策略的证据保留率与最终答题正确率的对应关系。
- **AgentEvolve**
  - 迁移｜从 [Obs2Act](#obs2act) 把「文字经验＋可执行工具」双库协同演进用到技能沉淀环节：把感知类经验写成可执行程序、与文字策略互馈验证，替代纯文本记忆。
- **Awesome-RSI**
  - 迁移｜从 [可靠RSI综述](#rsi) 把三步硬标准用到改进器设计：每轮改动须过机制可改、跨代可继承、收益可验证三关，对比实验控制初始系统、任务暴露与后续预算。
- **EvolveLLM**
  - 延续｜[Do Better Answers Make Better Learners?](#do-better-answers-make-better-learners) 留下「更优答案未带来更快学习」：固定巩固机制、分档变换自答质量，以新表述泛化率对比学习速度。
- **InfraEvolve**
  - 迁移｜从 [NumericBridge](#numericbridge) 把案例库沉淀机制用到跨栈数值差异排查：每次智能体诊断结论入库为可复用案例，以累计验证修复数衡量排查加速。
- **Groom**
  - 迁移｜从 [Lookup Is Not All You Need](#lookup-is-not-all-you-need) 把证据集完备度协议用到 token 利用评测：对高风险决策统计决策前证据完整率，与动作正确率并列报告。
- **PromptEvolve**
  - 延续｜[Edit还是Rerun](#edit-rerun) 留下「触发修复不等于学习」：用其四对照协议重审 GEPA 类反思式优化器，报告重跑噪声在修复增益中的占比。
- **ResearchEvolve**
  - 迁移｜从 [SciEnv-Paper](#scienv-paper) 把 3391 个双容器环境用作科研智能体的环境源：接入训练评测管线，并借「复现论文即奖励锚点」构造其他领域任务。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-29/  

