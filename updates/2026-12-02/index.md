# 2026-12-02 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **长程智能体**
  - [EmbodiedExploreGym](#embodiedexploregym)：用可配置三维环境串联探索、交互、记忆与决策，补足只测单步能力的具身评测。
  - [LiveCue](#livecue)：用免训练脚手架管理任务状态与回应时机，让冻结视觉模型稳定处理连续视频任务。
  - [DriveStreamBench](#drivestreambench)：用四级流式测试检查驾驶助手能否按用户条件及时告警，现有模型均未达标。
- **知识与记忆**
  - [InsightPro](#insightpro)：把25.6万篇论文压成可检索、可溯源的洞见与问题，缓解科研智能体装不下领域知识。
  - [MeT](#met)：把循环视觉记忆与主网络解耦，以固定状态持续保留视频信息，准确率最高提升26.91点。
- **训练效率**
  - [Step 5](#step-5-token)：把任务能力与输出Token成本联合优化，以更短回答完成编程、办公、科研和安全任务。
  - [InfiX-V1](#infix-v1)：同步扩展模型宽深、数据难度和通信结构，将209B混合专家模型训练降至百万美元级。
  - [Universal Scaling Law](#universal-scaling-law)：结合小模型实验与早期检查点预测完整训练曲线，平均误差低至0.16%。
- **可控世界**
  - [Mundo](#mundo)：用可执行场景程序显式控制物体与物理属性，解决生成环境难编辑、难交互的问题。
- **热点延伸**：[Paintress](#paintress)、[Semantic Forcing](#semantic-forcing)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [EmbodiedExploreGym](#embodiedexploregym) 把多阶段依赖用于长程评测：改变记忆跨度和干扰量，统计整任务成功率
- **AutonomousAgentEvolve**
  - 延续｜[DriveStreamBench](#drivestreambench) 留下流式告警均未达标：回放因果视频流，测误报、漏报与提醒延迟
- **MemoryEvolve**
  - 迁移｜从 [InsightPro](#insightpro) 把可溯源洞见单元用于记忆巩固：对比存全文，测检索命中率与回答依据准确率
- **ResearchEvolve**
  - 延续｜[InsightPro](#insightpro) 留下评委高分不等于科学贡献：执行生成实验，并与专家盲评结论一致率对照
- **NewModel**
  - 迁移｜从 [Universal Scaling Law](#universal-scaling-law) 把早期轨迹预测用于训练监控：测损失、能力和预算预测误差
  - 迁移｜从 [InfiX-V1](#infix-v1) 把容量与数据同步升级用于预训练：同算力对比固定大模型的收敛速度和最终能力
- **HarnessEvolve**
  - 迁移｜从 [LiveCue](#livecue) 把状态提交与回应节奏用于连续交互脚手架：冻结同一模型，对比任务成功率和误触发率
- **Groom**
  - 迁移｜从 [Step 5](#step-5-token) 把输出效率用于Agent评测：统一任务与预算，统计成功率、有效证据数和每成功Token
- **RobotEvolve**
  - 迁移｜从 [Mundo](#mundo) 把可执行场景程序用于仿真生成：变异物理参数，对比视频世界模型的成功率与违规率

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-02/  

