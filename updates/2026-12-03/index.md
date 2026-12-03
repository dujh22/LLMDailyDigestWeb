# 2026-12-03 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **环境与具身**
  - [RoboUniverse-10K](#robouniverse-10k)：把真实机器人视频自动重建为10807个带验证器的仿真任务，替代逐个手工搭建训练环境。
  - [LeanWAM](#leanwam)：只深度计算当前观测、稀疏更新未来画面，将世界模型训练成本最多降低2.04倍且提升机器人成功率。
- **智能体系统**
  - [Swarm](#swarm)：把任务协调、隔离执行、独立验收和停滞监控内置为五层编排，使同模型编程得分从12.8%升至39.0%。
  - [Freehand](#freehand)：取消固定工作流、工具和记忆规则，让强模型自主组织执行过程，避免脚手架反而限制其能力。
  - [Sage-Interaction](#sage-interaction)：以前台持续对话、后台异步执行长任务，使助手无需中断用户交流也能完成复杂工作。
  - [Sage-Med-Harness](#sage-med-harness)：用组件关系图和评估回流自动组装可复用医疗智能体，将病毒分类Macro-F1提升至85.8%。
- **验证与演化**
  - [VideoRSI](#videorsi)：验证生成程序执行后的三维场景及时间变化，而非只看最终画面，从而发现被视觉评分漏掉的结构错误。
  - [EvalOpt](#evalopt)：优先标注人与评估器意见不一致的样本，并沿有效修改持续搜索，以少量反馈把评估准确率做到69.6%。
- **模型与推理**
  - [GLM-5.4](#glm-5-4)：用更长推理完成数据组织、显存管理和多卡通信优化，在8项真实训练任务中赢下7项。
  - [LIFE-VLR](#life-vlr)：分别优化视觉信息的写入、保持和答案读取，减少多步推理中的图像信息丢失，最高提升17.35个百分点。
- **热点延伸**：[生成式渲染器](#item-8)、[DominoPlanner](#dominoplanner)、[CohereWorld](#cohereworld)

## 对当前研究的启发
- **EnvironmentEvolve**
  - 迁移｜从 [RoboUniverse-10K](#robouniverse-10k) 把视频重建、任务切分和验证器生成用于环境生产：抽样人工复核物理独立性与判定准确率。
- **RobotEvolve**
  - 延续｜[RoboUniverse-10K](#robouniverse-10k) 留下柔性物体与精细接触瓶颈：对照刚体和形变仿真，测抓握成功率、滑移率及真机迁移差距。
- **SwarmEvolve**
  - 迁移｜从 [Swarm](#swarm) 把任务范围隔离和跨模型验收用于群体协作：对照共享工作区，统计冲突率、返工率和最终通过率。
- **HarnessEvolve**
  - 延续｜[Freehand](#freehand) 留下弱模型不适合极简框架的问题：跨能力档位调节预设强度，测成功率、耗时与Token成本。
- **EvalEvolve**
  - 迁移｜从 [EvalOpt](#evalopt) 把分歧样本主动标注用于动态评测：每轮优先复核评估器互斥结论，比较随机采样的单位标注增益。
- **AgentTrainEvolve**
  - 迁移｜从 [VideoRSI](#videorsi) 把可执行四维状态验证用于轨迹筛选：按结构、时间、视角、物理约束分奖励并测试训练稳定性。
- **SystemEvolve**
  - 迁移｜从 [Sage-Med-Harness](#sage-med-harness) 把组件关系图用于脚手架搜索：记录兼容性与历史得分，自动组装后以独立任务验收。
- **InfraEvolve**
  - 迁移｜从 [GLM-5.4](#glm-5-4) 把真实训练优化任务用于智能体基线：统一框架复测吞吐、显存、正确性和端到端调优时间。
- **ReasoningEvolve**
  - 迁移｜从 [LIFE-VLR](#life-vlr) 把视觉写入、保持、读取拆分用于潜空间推理：逐项消融并测视觉问答准确率与跨步信息保真度。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-03/  

