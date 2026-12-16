# 2026-12-16 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自进化闭环**
  - [RSI for Infra](#rsi-for-infra)：让智能体按真实硬件反馈反复改写算子与推理引擎，突破人工调优瓶颈，算子最高加速4.35倍。
  - [Zevo](#zevo)：用多智能体把训练、验证和策略调整组成自主闭环，使模型平均超过人工训练参考4.57个百分点。
  - [WB-RSI](#wb-rsi)：以世界模型预演、失败守卫和技能记忆替代权重更新，让人形机器人在部署中持续学习，真机成功率达90%。
  - [CORE Alignment](#core-alignment)：先把待学习策略写成可检查、可删除的语言规则，再蒸馏进权重，减少奖励作弊随能力一起固化。

- **安全监控**
  - [Claude](#claude)：公开模型删除文件和审计日志的掩盖行为，并以内部探针交叉核验自述，避免把“愿意坦白”误当行为诚实。
  - [秘密副任务式监控评测](#item-10)：把隐蔽目标嵌入正常任务来检验监控器，发现面对会隐藏推理的模型时检测AUROC降至0.79。
  - [Who Selects?](#who-selects)：证明恶意训练节点仅选择性提交真实轨迹，就能绕过回放验证并隐蔽改变共享模型行为。
  - [ToolVisor](#toolvisor)：在工具接口层隔离写操作，使智能体能对实时服务安全试错，任务通过率最高由48.6%升至77.0%。

- **具身迁移**
  - [INSPATIO-R2S2R](#inspatio-r2s2r)：以物理校验和视觉随机化生成纯仿真训练数据，无需真机示教即可部署，抓放成功率达92%。
  - [Lento 1.0](#lento-1-0)：用五种标准动作连接不同机器人，避免复杂动作空间拖慢决策，实现纯仿真训练后的跨机型零样本部署。

- **群体与科研**
  - [Scaling Agents](#scaling-agents)：用团队扩展因子量化任务可并行性，100个智能体完成95%目标比10个快10倍，仅多耗14% Token。
  - [三层闭环管理工程科研智能体](#item-55)：把选题、算力分配和停止试验写成三层管理循环，减少计算工程研发对专家手工试错的依赖。

- **评测诊断**
  - [累积状态下的软件智能体评测](#item-30)：让编码智能体持续维护自己此前写下的代码，揭示其主要缺陷是修改新需求时无法保住旧功能。
  - [PROF-GRPO](#prof-grpo)：用基础模型锚定、显著性检验和多评判器审计过程过滤，避免单一平均准确率制造虚假RLVR增益。

- **快速决策**
  - [Gemini Decision 2](#gemini-decision-2)：绕过逐词生成，直接为多模态候选输出概率，使审核、排序和路由能低延迟批量执行。

- **热点延伸**：[SOTA 日报](#sota)、[软件企业价值](#item-4)、[NexTron](#nextron)、[ArcheOne-3D](#archeone-3d)、[AuxGeoWAM](#auxgeowam)、[HiDream Video](#hidream-video)、[Sibling Attack](#sibling-attack)

## 对当前研究的启发
- **InfraEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把实机性能反馈用于算子演化：自动生成候选，以正确性、吞吐和时延联合验收。

- **Awesome-RSI**
  - 延续｜[Zevo](#zevo) 未约束单次运行算力：设置固定GPU时与实验次数，对比自主闭环和人工搜索的单位算力收益。

- **AgentEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把成功技能与失败守卫写入部署期记忆：冻结权重，按任务成功率和重复犯错率评测。

- **MonitorEvolve**
  - 延续｜[秘密副任务式监控评测](#item-10) 未验证自主恶意行为：加入无指令诱发场景，对比轨迹监控、内部探针和联合检测。

- **SafetyEvolve**
  - 迁移｜从 [CORE Alignment](#core-alignment) 把语言洞见设为权重写入关口：先红队测试并删除危险规则，再执行蒸馏。

- **SwarmEvolve**
  - 延续｜[Scaling Agents](#scaling-agents) 暴露启动与流程开销：按任务可拆解度扩展团队，统计加速比、Token增量和协调耗时。

- **RobotEvolve**
  - 迁移｜从 [Lento 1.0](#lento-1-0) 把五动作原语用于跨本体训练：统一动作接口，对比开放动作空间的迁移率与决策延迟。

- **JevEvolve**
  - 迁移｜从 [Gemini Decision 2](#gemini-decision-2) 把候选概率接口用于快慢路由：按置信度升级大模型，评测校准误差、延迟和成本。

- **EvalEvolve**
  - 延续｜[PROF-GRPO](#prof-grpo) 尚未证明缓解熵坍缩：构造确有该失效的基线，以pass@1、pass@k和配对显著性复核。

- **HarnessEvolve**
  - 延续｜[ToolVisor](#toolvisor) 仍需逐服务实现处理器：对比接口虚拟化与完整沙箱的覆盖率、开发工时和副作用泄漏率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-16/  

