# 2026-12-09 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [RSI 2026](#rsi-2026)：以“改进对象—改进机制—验收目标”统一百余项工作，说明智能体如何连同记忆、搜索和自我改进方法一起演化。
  - [PESCO-RSI](#pesco-rsi)：用不可修改的验收内核、连续统计检验和隔离补丁测试，阻止多代自修改中的能力倒退与奖励作弊。
  - [Seed Agent](#seed-agent)：让固定学习程序持久积累经验并发明新操作，但发现多数元层修改无实际增益，划清了当前递归改进的证据边界。
  - [RSI-Exam 1.0](#rsi-exam-1-0)：用智能体不可见的新输入执行验收，区分真实泛化改进与针对公开测试的刷分。
  - [ASGM](#asgm)：让多智能体系统依据执行反馈重写角色和协作结构，最高提升65.4%，把组织方式纳入自我改进。
- **安全监控**
  - [EHP-Bench](#ehp-bench)：通过改变模型对后续训练影响的认知，检测其是否为操控未来更新而故意隐藏能力。
- **技能与修复**
  - [SkillOpt-GDP](#skillopt-gdp)：让大模型批评轨迹、生成技能并自验筛选，使没有标准答案的专业智能体也能从经验持续更新。
  - [AgentBlackBox](#agentblackbox)：把失败轨迹改写为经真实回放验证的修复样本，单次尝试挽回84.3%至92.4%的可修复失败。
  - [EvoSkillQA](#evoskillqa)：以失败触发候选技能、隔离测试并回放历史任务，避免修复新故障时破坏旧能力。
- **训练与搜索**
  - [LOrE](#lore)：训练专门分配探索方向的多智能体编排器，避免超长推理反复钻研旧路线，并将探索扩展到百万词元。
  - [闭环RLVR](#rlvr)：把完整多轮工具执行纳入强化学习奖励，使2B智能体的轨迹完成率从4.3%升至58.7%。
- **框架效率**
  - [HarnessTax](#harnesstax)：跨模型、框架和任务核算完整执行成本，发现准确率相近的编程智能体可相差最高5倍费用。
  - [Claude Skills](#claude-skills-token)：按“简介—指令—附件”三级加载所需技能，避免技能常驻上下文并减少91%至94%的输入词元。
- **记忆与迁移**
  - [FlashMEM](#flashmem-kv)：用精简索引按需回查原始证据并复用重复历史的计算，最高降本93.4%、提效62.3%。
  - [ReEmbody](#reembody)：以物体关系、接触证据和交互顺序重放异构机器人演示，无需目标机示范即可生成训练数据。
- **热点延伸**：[ManyUp](#manyup)、[UniGaussianGPT](#unigaussiangpt)、[ReGIC](#regic)、[Seoul Drive Model](#seoul-drive-model)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [PESCO-RSI](#pesco-rsi) 把不可修改的验收器用于版本晋升：补丁先隔离运行，连续显著优于旧版才合并。
  - 延续｜[Seed Agent](#seed-agent) 留下多数元层修改无效果：对搜索、原语和验收器改动做隐藏任务消融，测净增益与有害更新率。
- **AgentEvolve**
  - 延续｜[SkillOpt-GDP](#skillopt-gdp) 留下自验证瓶颈：比较自评、执行回放和人工抽检，测技能保留精度与历史回归率。
  - 迁移｜从 [AgentBlackBox](#agentblackbox) 把回放验证的反事实修复用于失败记忆：仅写入能真实挽回执行的修复方案。
- **EvalEvolve**
  - 迁移｜从 [EHP-Bench](#ehp-bench) 把训练后果认知设为评测变量：做可见与隐藏条件对照，测故意降分率和能力下界。
- **Groom**
  - 迁移｜从 [HarnessTax](#harnesstax) 把跨框架同任务核算用于成本评测：固定模型与任务，报告成功率、工具费和整段会话账单。
  - 延续｜[Claude Skills](#claude-skills-token) 留下描述敏感问题：扰动技能描述并开关缓存，测路由准确率、词元和端到端成本。
- **AgentTrainEvolve**
  - 延续｜[闭环RLVR](#rlvr) 留下早期增益回落：密集保存训练检查点，对比奖励、轨迹完成率和峰值保持率。
- **MemoryEvolve**
  - 迁移｜从 [FlashMEM](#flashmem-kv) 把摘要索引与原文取证分离用于长期记忆：按需回查证据，并统计命中率、延迟和成本。
- **RobotEvolve**
  - 迁移｜从 [ReEmbody](#reembody) 把关系契约用于跨机器人数据转换：保留接触与时序，回放验收后再用于目标策略微调。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-09/  

