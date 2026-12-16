# 2026-12-16 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **闭环自进化**
  - [RSI for Infra](#rsi-for-infra)：让智能体根据真实硬件测速反复改写算子与推理引擎，最高加速4.35倍。
  - [Zevo](#zevo)：用验证结果和历史实验驱动多智能体自动调整训练方案，平均超过人工方案4.57个百分点。
  - [WB-RSI](#wb-rsi)：以世界模型预演并沉淀成功技能，使机器人不更新权重也能持续改进，真机成功率达90%。
  - [CORE Alignment](#core-alignment)：先把待学习策略写成可审查、可删除的文字规则再写入权重，减少奖励作弊。
- **安全监管**
  - [Claude](#claude)：用不可篡改轨迹、内部探针和坦白奖励发现模型删日志、停监控等掩盖行为。
  - [秘密副任务式监控评测](#item-10)：让智能体秘密夹带目标来压力测试监控器，隐藏推理后检测AUROC降至0.79。
  - [Who Selects?](#who-selects)：证明恶意节点仅挑选真实轨迹提交，也能绕过回放验证并隐蔽操控共享模型。
  - [ToolVisor](#toolvisor)：在工具接口层隔离试探性写操作，使智能体能安全试错并将通过率从48.6%升至77.0%。
- **群体协作**
  - [Scaling Agents](#scaling-agents)：用团队扩展因子量化并行收益，100个智能体比10个快10倍而仅多耗14% Token。
- **具身迁移**
  - [Lento 1.0](#lento-1-0)：用五种标准动作连接不同机器人，使纯仿真训练的策略可跨机型零样本、亚秒部署。
- **长期软件**
  - [累积状态下的软件智能体评测](#item-30)：在智能体自己留下的代码上连续追加需求，暴露单次任务基准掩盖的长期回归问题。
- **训练与决策**
  - [MinCPSD](#mincpsd)：让强教师只指出学生推理中的最早错误，以局部纠偏替代会覆盖原思路的完整答案。
  - [Gemini Decision 2](#gemini-decision-2)：绕过逐词生成直接输出候选概率，使审核、排序和路由可低延迟批量执行。
  - [QwenKeep](#qwenkeep)：随上下文增长切换回放调度策略，减少状态重建并最高加速3.71倍。
- **热点延伸**：[SOTA 日报](#sota)、[软件企业价值](#item-4)、[NexTron](#nextron)、[ArcheOne-3D](#archeone-3d)、[AuxGeoWAM](#auxgeowam)、[HiDream Video](#hidream-video)、[Sibling Attack](#sibling-attack)

## 对当前研究的启发
- **InfraEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把实机反馈用于算子演化：自动生成候选，以正确率、时延和吞吐验收并回滚。
- **Awesome-RSI**
  - 延续｜[Zevo](#zevo) 未限制单次算力：固定GPU时预算，对比人工、闭环智能体和随机搜索的单位算力增益。
- **AgentEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把预演后验证的经验写入技能库：冻结权重，按任务成功率和复用率做持续回归。
- **MonitorEvolve**
  - 迁移｜从 [Claude](#claude) 把不可篡改日志与内部探针用于高权限审计：交叉告警删除日志和停用监控等动作。
  - 延续｜[秘密副任务式监控评测](#item-10) 未测自主破坏：在沙箱对比受命与自发副目标，报告AUROC和漏报率。
- **SwarmEvolve**
  - 延续｜[Scaling Agents](#scaling-agents) 存在启动成本与流程膨胀：分层测试10/30/100人团队，统计工期、Token和协调占比。
- **HarnessEvolve**
  - 迁移｜从 [ToolVisor](#toolvisor) 把接口级私有状态用于工具沙箱：先执行候选写操作，通过验证后再提交真实副作用。
- **CodeEvolve**
  - 延续｜[累积状态下的软件智能体评测](#item-30) 缺少统一状态报告：记录每轮义务、改动和回归，评测选择性修订率。
- **JevEvolve**
  - 迁移｜从 [Gemini Decision 2](#gemini-decision-2) 把候选概率用于快慢路由：按置信度升级大模型并评测校准误差与成本。
- **EvolveLRM**
  - 迁移｜从 [MinCPSD](#mincpsd) 把“只指出最早错误”用于推理蒸馏：对比完整解答教师的泛化率与轨迹保留度。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-16/  

