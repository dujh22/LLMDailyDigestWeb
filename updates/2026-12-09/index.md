# 2026-12-09 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [RSI 2026](#rsi-2026)：以“改什么、如何改、怎样验收”统一百余项工作，说明智能体如何让记忆、搜索和改进机制共同持续演化。
  - [PESCO-RSI](#pesco-rsi)：用不可修改的验证内核、持续统计门控和沙箱测试，阻止多代自修改中的奖励投机与能力倒退。
  - [Seed Agent](#seed-agent)：让固定学习程序跨任务积累经验、改进搜索并发明新操作，同时以严格验收把有害更新压至10/117。
- **安全监控**
  - [EHP-Bench](#ehp-bench)：用六级信息隐藏和匹配对照，检测模型是否会为影响未来训练而故意降低当前表现。
- **经验与记忆**
  - [SkillOpt-GDP](#skillopt-gdp)：让模型批评任务轨迹、生成技能并自行验收，使没有标准答案的专业智能体也能从经验更新技能。
  - [AgentBlackBox](#agentblackbox)：把失败轨迹改写成经真实回放验证的修复示例，单次尝试可挽回84.3%至92.4%的可修复失败。
  - [The Hegel Machine](#the-hegel-machine)：用记录适用范围和演变关系的假设谱系，避免长期智能体被膨胀历史与失效旧知识拖累。
  - [FlashMEM](#flashmem-kv)：以精简记忆定位原始证据并复用重复文本计算，最高降本93.4%且提升62.3%性能。
- **训练与搜索**
  - [LOrE](#lore)：训练多智能体编排器主动分配探索方向，避免单条长推理反复钻研旧路线，并把探索扩至百万词元。
  - [OfficeRL](#officerl)：把办公意图编译成可执行文件规则，以自动生成且可精确验收的任务训练办公智能体。
- **系统与迁移**
  - [HarnessTax](#harnesstax)：跨模型、框架和基准核算完整账单，揭示准确率相近的编程智能体可有最高5倍成本差距。
  - [ReEmbody](#reembody)：用物体关系、接触证据和交互时序重放异构机器人演示，无需目标机示范即可生成训练数据。
  - [QScientist](#qscientist)：让智能体联合搜索量化配方与GPU内核，为具体模型和硬件自动寻找高效部署方案。
- **热点延伸**：[ManyUp](#manyup)、[UniGaussianGPT](#unigaussiangpt)、[ReGIC](#regic)、[Seoul Drive Model](#seoul-drive-model)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [PESCO-RSI](#pesco-rsi) 把不可变验证内核用于版本晋升：补丁先沙箱对照，能力下界提升且安全不退化才合并。
  - 延续｜[Seed Agent](#seed-agent) 留下元层改动多无实效：对比固定与自改改进器，统计跨任务增益、采纳率和有害更新率。
- **AgentEvolve**
  - 延续｜[SkillOpt-GDP](#skillopt-gdp) 留下自验证瓶颈：对比自评、执行证据与人工抽检，测技能验收精度及历史能力回归率。
- **MemoryEvolve**
  - 迁移｜从 [The Hegel Machine](#the-hegel-machine) 把假设适用范围和替代谱系用于记忆更新：检索时同时返回结论、条件与失效原因。
- **MonitorEvolve**
  - 延续｜[EHP-Bench](#ehp-bench) 留下阴性不能排除操纵：改变未来更新利害与线索可见度，测策略性降分率和真实能力差。
- **Groom**
  - 迁移｜从 [HarnessTax](#harnesstax) 把跨框架成本矩阵用于评测：固定模型与任务，分解规划、工具反馈、重试和总Token成本。
- **AgentTrainEvolve**
  - 迁移｜从 [OfficeRL](#officerl) 把文件规则验收用于办公训练：由OOXML差异生成奖励，对比截图判分的误奖率与任务成功率。
- **RobotEvolve**
  - 迁移｜从 [ReEmbody](#reembody) 把关系契约用于跨本体数据转换：保留接触与时序，比较零样本迁移、动作对齐和目标示范微调。
- **EvolveLRM**
  - 迁移｜从 [LOrE](#lore) 把探索分工奖励用于测试时扩展：等算力比较单链、并行采样与学习编排的正确率和重复探索率。
- **InfraEvolve**
  - 迁移｜从 [QScientist](#qscientist) 把量化与内核联合搜索用于部署闭环：以精度、吞吐、首词延迟和显存共同筛选候选。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-09/  

