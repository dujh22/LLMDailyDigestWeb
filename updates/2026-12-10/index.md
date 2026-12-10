# 2026-12-10 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统编排**
  - [MiniMax Code](#minimax-code)：冻结稳定上下文、压缩历史并按需加载工具，在质量不降时将单任务 Token 减少 57.1%。
  - [Swarm](#swarm)：用任务隔离、独立工作树、共享看板和跨模型验收，让多个编码智能体并行协作而不互相覆盖。
- **具身进化**
  - [AdaRSI](#adarsi)：先排除机器人调用流程故障，再只训练确有动作缺口的步骤，使未见复合任务成功率从 4.6% 升至 13.3%。
  - [DexWAM](#dexwam)：用逾 5 万小时第一人称人类操作视频预训练世界动作模型，减少对昂贵机器人示范的依赖。
- **热点延伸**：[RFS](#rfs)、[EdenLive](#edenlive)、[Fuxi](#fuxi)、[WearAct](#wearact)

## 对当前研究的启发
- **RobotEvolve**
  - 迁移｜从 [AdaRSI](#adarsi) 把反事实失败归因用于 VLA 训练触发：固定调用流程后，仅为仍失败的动作采集数据。
  - 迁移｜从 [DexWAM](#dexwam) 把第一人称人类视频用于策略预训练：做动作重定向，再以少量机器人示范微调。
- **Awesome-RSI**
  - 延续｜[AdaRSI](#adarsi) 的复合任务成功率仍仅 13.3%：迭代修复流程与执行器，评估成功率是否单调提升。
- **Groom**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把上下文拓扑纳入评测：逐项消融冻结、压缩和工具延迟加载，统计成功率与 Token。
- **SwarmEvolve**
  - 迁移｜从 [Swarm](#swarm) 把独立工作树和跨模型验收用于群体实验：对比共享目录方案的冲突率与返工率。
- **DataEvolve**
  - 延续｜[DexWAM](#dexwam) 依赖大规模嘈杂人类视频：对比质量筛选与随机采样，评估迁移成功率和数据效率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-10/  

