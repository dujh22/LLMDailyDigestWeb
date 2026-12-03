# 2026-12-03 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **环境与具身**
  - [RoboUniverse-10K](#robouniverse-10k)：把真实机器人视频自动重建为10807个带验证器的仿真任务，替代昂贵的人工环境搭建。
- **智能体系统**
  - [Swarm](#swarm)：将任务隔离、并行执行、独立验收和停滞监控内置为五层编排，使同一模型的编程得分从12.8%升至39.0%。
  - [Freehand](#freehand)：取消固定工作流，让强模型自行选择工具、记忆和执行步骤，避免脚手架预设限制其能力。
  - [Sage-Med-Harness](#sage-med-harness)：用可复用组件关系图自动组装并持续修订医疗智能体，将病毒分类Macro-F1提升至85.8%。
- **验证与评估**
  - [EvalOpt](#evalopt)：优先标注人与评估器意见不一致的样本，再沿有效方向迭代规则，以少量反馈把开放任务评估准确率提升至69.6%。
  - [VideoRSI](#videorsi)：执行场景代码并检查完整时空状态，发现仅看最终视频无法识别的物体结构、运动和因果错误。
- **多模态推理**
  - [LIFE-VLR](#life-vlr)：分别优化视觉信息的写入、保持和答案读取，缓解多步推理中的图像信息丢失，最高提升17.35个百分点。
- **热点延伸**：[生成式渲染器](#item-8)、[DominoPlanner](#dominoplanner)

## 对当前研究的启发
- **EnvironmentEvolve**
  - 迁移｜从 [RoboUniverse-10K](#robouniverse-10k) 把“真实视频重建+独立验证器”用于环境生成：批量转换视频并统计任务可执行率与验证准确率。
- **RobotEvolve**
  - 延续｜[RoboUniverse-10K](#robouniverse-10k) 留下柔性物体、稳定抓握和精细接触瓶颈：加入力反馈与形变仿真，对比成功率和毫米级误差。
- **SwarmEvolve**
  - 迁移｜从 [Swarm](#swarm) 把任务范围隔离和跨模型验收用于群体协作：对比共享工作区方案的冲突率、停滞率与完成率。
- **AgentEvolve**
  - 延续｜[Freehand](#freehand) 留下弱模型不适合极简框架的问题：按模型能力分层调整预设强度，测成功率、成本与自主规划错误率。
- **EvalEvolve**
  - 迁移｜从 [EvalOpt](#evalopt) 把分歧样本主动标注用于动态评估器：优先复核判断冲突样本，比较随机标注下的单位反馈增益。
- **AgentTrainEvolve**
  - 迁移｜从 [VideoRSI](#videorsi) 把可执行中间状态验证用于轨迹筛选：仅回灌时空约束全部通过的样本，比较训练稳定性与生成正确率。
- **SystemEvolve**
  - 迁移｜从 [Sage-Med-Harness](#sage-med-harness) 把组件关系图用于脚手架搜索：记录兼容性和历史得分，自动组装后按任务成功率择优保留。
- **ReasoningEvolve**
  - 迁移｜从 [LIFE-VLR](#life-vlr) 把视觉写入、保持、读取拆分训练用于潜态推理：逐项消融并测视觉保真度与答案准确率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-03/  

