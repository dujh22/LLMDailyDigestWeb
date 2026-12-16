# 2026-12-16 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **基础设施优化**
  - [RSI for Infra](#rsi-for-infra)：让智能体根据真实硬件测速反复改写算子与推理引擎，突破人工调优瓶颈，算子最高加速4.35倍。
- **具身自进化**
  - [WB-RSI](#wb-rsi)：用世界模型预演、失败守卫和技能记忆替代反复训练，使冻结权重的人形机器人在真机上持续改进，成功率达90%。
- **群体协作**
  - [Scaling Agents](#scaling-agents)：用团队扩展因子刻画任务拆分与规模收益，100个智能体比10个快10倍完成95%目标，仅多耗14% Token。
- **热点延伸**：[SOTA 日报](#sota)、[软件企业价值](#item-4)

## 对当前研究的启发
- **InfraEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把实机反馈闭环用于算子搜索：自动生成候选，以正确性、吞吐、时延和显存决定保留。
- **AgentEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把成功轨迹和失败守卫写入技能库：重放同类任务，对比首次与复用后的成功率和步数。
- **RobotEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把世界模型预演放到真机执行前：筛掉高风险动作，以成功率、碰撞率和真机试错次数验收。
- **PhysicalEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把真实执行偏差沉淀为可复用经验：按场景检索纠偏策略，评测跨场景迁移成功率。
- **SwarmEvolve**
  - 延续｜[Scaling Agents](#scaling-agents) 留下启动成本与流程膨胀问题：对比10/50/100智能体的启动时延、通信量和完成时间。
- **Groom**
  - 迁移｜从 [Scaling Agents](#scaling-agents) 把团队扩展因子用于多智能体评测：同步记录目标进度、耗时和Token，定位扩容拐点。
- **Evolve应用**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把“真实指标验收”用于应用筛选：只收录能报告迭代前后吞吐、时延或成本的闭环案例。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-16/  

