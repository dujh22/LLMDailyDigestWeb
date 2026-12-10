# 2026-12-10 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [AdaRSI](#adarsi)：先排除机器人调用流程故障，再只为真实动作缺口训练专用模型，将未见复合任务成功率从 4.6% 提至 13.3%。
- **智能体系统**
  - [MiniMax Code](#minimax-code)：冻结稳定上下文、压缩历史并按需加载工具，在任务质量不降的前提下减少 57.1% Token。
  - [Swarm](#swarm)：用任务隔离、独立工作树、共享看板和跨模型验收，避免多个编码智能体并行时互相覆盖且难以恢复。
- **具身数据**
  - [DexWAM](#dexwam)：用逾 5 万小时第一人称人类操作视频预训练动作模型，缓解灵巧机器人示范昂贵且稀缺的问题。
- **实时推理**
  - [Sophon-Realtime v2](#sophon-realtime-v2)：让主播先说安全过渡内容、制片人并行核验结论，使语音助手准确率从 83.1% 升至 97.6%。
- **热点延伸**：[RFS](#rfs)、[EdenLive](#edenlive)、[Fuxi](#fuxi)、[WearAct](#wearact)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [AdaRSI](#adarsi) 把“先归因、后改参”用到 RSI 迭代门控：先修流程再训练，分别统计增益与能力回退。
- **RobotEvolve**
  - 迁移｜从 [AdaRSI](#adarsi) 把反事实失败归因用到数据采集：固定部署链路替换动作模块，只为仍失败的步骤补数据。
  - 迁移｜从 [DexWAM](#dexwam) 把第一人称人类操作数据用到策略预训练：对比纯机器人数据，测未见任务成功率与示范效率。
- **Groom**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把上下文拓扑优化用到 Token 评测：成对运行原始与压缩轨迹，统计成功率、Token 和动作一致率。
- **HarnessEvolve**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把冻结、压缩、工具延迟加载拆成受控变量：固定模型与任务逐项消融，比较成本和排名变化。
- **SwarmEvolve**
  - 迁移｜从 [Swarm](#swarm) 把任务隔离、共享看板和独立验收用到群体拓扑：逐项消融，测冲突率、恢复率与通过率。
- **ReasoningEvolve**
  - 迁移｜从 [Sophon-Realtime v2](#sophon-realtime-v2) 把“过渡表达与最终承诺分离”用到流式推理：对比串并行方案的首包延迟、准确率和改口率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-10/  

