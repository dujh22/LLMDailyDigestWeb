# 2026-12-10 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [AdaRSI](#adarsi)：先排除机器人调用流程故障，再只训练确有动作缺口的步骤，使未见复合任务成功率从4.6%升至13.3%。
- **智能体系统**
  - [MiniMax Code](#minimax-code)：冻结不变信息、压缩历史并按需加载工具，在质量不降时减少57.1%的单任务Token。
  - [Swarm](#swarm)：以任务隔离、独立工作树、共享看板和跨模型验收约束并行编码，减少多智能体互相干扰。
- **具身学习**
  - [DexWAM](#dexwam)：用逾5万小时人类第一人称操作视频预训练动作模型，缓解灵巧机器人示范昂贵且稀缺的问题。
- **实时推理**
  - [Sophon-Realtime v2](#sophon-realtime-v2)：让“主播”先说安全过渡内容、“制片人”并行核实结论，将准确率从83.1%提升至97.6%。
- **热点延伸**：[RFS](#rfs)、[EdenLive](#edenlive)、[Fuxi](#fuxi)、[WearAct](#wearact)、[Code-Any-Shape](#code-any-shape)、[MetroMesh](#metromesh)

## 对当前研究的启发
- **Awesome-RSI**
  - 延续｜[AdaRSI](#adarsi) 在未见复合任务上仍仅13.3%：按任务长度分层，对比按需训练与全量微调，测成功率和训练成本。
- **RobotEvolve**
  - 迁移｜从 [AdaRSI](#adarsi) 把反事实失败归因用于训练触发：固定部署链路，先修流程，仅为残余动作缺口采集数据。
  - 迁移｜从 [DexWAM](#dexwam) 把第一人称人类视频用于策略预训练：按动作质量筛选并重定向，测不同机器人示范量下的成功率。
- **DataEvolve**
  - 迁移｜从 [DexWAM](#dexwam) 把人类操作视频变成数据价值实验：按清晰度、动作覆盖和可重定向性分层，测各层边际收益。
- **Groom**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把上下文拓扑用于Token评测：同题对比新旧Harness，报告成功归一化Token及阶段归因。
- **HarnessEvolve**
  - 迁移｜从 [MiniMax Code](#minimax-code) 把历史压缩与工具延迟加载用于Harness消融：分别关闭两项，测成功率、Token和延迟。
- **SwarmEvolve**
  - 迁移｜从 [Swarm](#swarm) 把任务隔离、共享看板和跨模型验收用于群体实验：逐项消融，测冲突率、恢复率和通过率。
- **ReasoningEvolve**
  - 迁移｜从 [Sophon-Realtime v2](#sophon-realtime-v2) 把过渡表达与最终承诺分离用于实时推理：测首包延迟、改口率和答案准确率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-10/  

