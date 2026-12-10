# 2026-12-10 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统自进化**
  - [MiniMax Code](#minimax-code)：重排上下文、分工大小模型并复用工作流，在质量持平时减少57.1%的Token。
  - [RHI](#rhi)：让脚手架创建者与执行者逐代协同并同条件评测，发现短期变强尚不能稳定递归累积。
  - [RGSP](#rgsp)：用动态参考库和梯度投影约束递归自博弈，学习新任务时保留既有行为原则。
- **训练与经验**
  - [AdaRSI](#adarsi)：先排除机器人调用流程故障，再只训练确有动作缺口的步骤，将未见复合任务成功率从4.6%提至13.3%。
  - [G-RFT](#g-rft)：把多条搜索轨迹连成信息图，复用中间证据并续写高价值分支，减少长程训练数据的重复探索。
  - [Double Take](#double-take-grpo)：用答案可核验的视觉题分轮训练自纠错，揭示多轮反思会钻格式奖励漏洞而降低准确率。
- **可信执行**
  - [A2SI](#a2si)：由应用暴露提交证据、风险等级和会话状态，阻止智能体跨轮重复写入、误写和越权。
  - [GAIT](#gait)：用世界模型持续比较声明目标与实际行为，在会话误报率0.3%时检出71%的隐蔽滥用。
  - [AuthorityKV](#authoritykv)：按指令权限和来源决定缓存保留顺序，避免压缩后模型服从低权限冲突文本。
- **记忆与缓存**
  - [DEC-MEM](#dec-mem)：用反事实探查区分假设错误与实验干扰，避免科研智能体因一次执行失败永久丢弃有效思路。
  - [HERM-VLA](#herm-vla)：以紧凑工作状态维持任务连续性、按需取回视觉历史证据，使机器人长程操作成功率提升15.8点。
  - [ProofKV](#proofkv-kv)：将完整多跳证据链编译为可复用缓存，避免按片段压缩时遗漏推理依赖。
- **工程闭环**
  - [Astra](#astra)：让多智能体闭环执行汽车设计、网格、仿真与反馈，并用代理模型筛选方案，估算整车阻力降低9.3%。
  - [EDIT](#edit)：让大模型依据实时轨迹直接改写机器人策略权重，无需停机重训便修复32类故障中的30类。
  - [ShadowSched](#shadowsched)：用真实生产流量驱动影子仿真持续选择集群调度策略，将平均和P90延迟降低13%与27%。
- **热点延伸**：[RFS](#rfs)、[EdenLive](#edenlive)、[Fuxi](#fuxi)、[WearAct](#wearact)、[Code-Any-Shape](#code-any-shape)、[MetroMesh](#metromesh)

## 对当前研究的启发
- **Groom**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把质量非劣下的Token降幅用于Harness评测：固定模型与任务，逐项消融压缩、路由和复用
- **Awesome-RSI**
  - 延续｜[RHI](#rhi) 的编辑归因仅覆盖单轮：连续运行五代并逐次回滚改动，统计跨代净收益与退化率
  - 迁移｜从 [RGSP](#rgsp) 把动态参考库用于递归自博弈：对比无约束训练，测新任务增益与旧原则保持率
- **AgentTrainEvolve**
  - 迁移｜从 [G-RFT](#g-rft) 把跨轨迹信息图用于数据合成：合并重复证据，在分歧节点续采样并按新增信息量筛选
- **MemoryEvolve**
  - 迁移｜从 [DEC-MEM](#dec-mem) 把反事实失败归因用于记忆写入：重跑替代执行流程，仅淘汰仍失败的假设
  - 迁移｜从 [HERM-VLA](#herm-vla) 把状态与证据分离用于长程Agent：每步更新状态摘要，仅在决策不确定时检索原始记录
- **RobotEvolve**
  - 迁移｜从 [AdaRSI](#adarsi) 把“先修流程、再训能力”用于失败闭环：固定调用条件复验后再采集专项动作数据
  - 迁移｜从 [EDIT](#edit) 把在线权重编辑用于故障恢复：注入传感器和执行器故障，对比重训的恢复率、时延与稳定性
- **SafetyEvolve**
  - 延续｜[A2SI](#a2si) 尚未解决并发编辑和别名绕过去重：构造竞争写入与同义指令，测重复提交率和越权率
- **InfraEvolve**
  - 迁移｜从 [ShadowSched](#shadowsched) 把生产影子仿真用于调度进化：回放实时流量，只上线延迟与吞吐均达标的策略

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-10/  

