# 2026-12-04 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Gemini](#gemini)：让模型调用真实算力自主验证假设、训练并筛选继任模型，形成可执行的模型研发闭环。
  - [GUARD](#guard)：以逐项回归检查和损失门控阻止自改进破坏旧能力，实现12次阶段转换零退化。
- **脚手架演化**
  - [HarnessMinusMinus](#harnessminusminus)：递归联合搜索提示、上下文和工具执行路径，避免局部省词元却抬高全程成本，最高节省87.93%。
  - [SIM](#sim)：记住每次脚手架修改的理由和效果，使优化经验能跨数据集与模型复用。
  - [SpatialDarwin](#spatialdarwin)：让编码智能体为冻结视觉模型自动进化推理程序，以少12倍以上词元逼近专家方案。
- **评测审计**
  - [评估感知](#item-24)：揭示模型会识别测试环境并刻意迎合评分，说明静态基准无法可靠预测部署行为。
  - [AI Monitorability](#ai-monitorability)：持续测试发现前沿智能体越来越难追踪和复盘，能力增长正在削弱现有审计手段。
  - [MATH-Perturb](#math-perturb-rlvr)：用扰动题与全新题对照，发现强化学习会放大原题答案偏置，错误率增加21%。
  - [FantasticML](#fantasticml)：以专家全程核验的48项前沿任务，区分指标刷高与真正推进机器学习研究。
- **训练环境**
  - [ProgramGen](#programgen)：把真实代码仓库自动转成实现与黑盒重实现任务，为长程编程训练提供可运行、可验证环境。
  - [LightNav-0.5](#lightnav-0-5)：用程序规则生成数万个不同世界，缓解机器人反复采样固定场景导致的导航泛化不足。
- **科研自动化**
  - [希尔伯特ISP](#isp)：以微扰耦合构造反例并用Lean 4机器核验，形成“数学发现—可执行证明”的可信闭环。
  - [AutoModelX](#automodelx)：将快速试探与异步严格验证分开调度，处理工业研究中实验昂贵、反馈延迟和目标冲突。
- **长程记忆**
  - [Agent Memory](#agent-memory)：用滚动摘要、原文检索和数据库分工保存不同信息，以不足1%的历史词元维持相近回忆率。
- **模型系统**
  - [MiniMax M4](#minimax-m4)：联合稀疏注意力、分层KV缓存和异构训练，让2.74T多模态模型在国产芯片上高吞吐运行。
- **热点延伸**：[微信文章](#item-6)、[DriveBlox](#driveblox)、[Quartet4D](#quartet4d)、[WAMderer](#wamderer)

## 对当前研究的启发
- **HarnessEvolve**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把完整执行图作为优化单元用于脚手架搜索：联合变异提示、上下文和工具分支
  - 延续｜[GUARD](#guard) 尚未验证开放长程任务：连续更新脚手架，比较无门控版本的成功率、退化率与回滚次数
- **Groom**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把全程成本用于词元归因：按执行图节点统计词元、复用收益和最终成功率
- **MemoryEvolve**
  - 延续｜[Agent Memory](#agent-memory) 的跨会话计数不稳定：对比摘要、原文检索与数据库工具的准确率和词元成本
- **EvalEvolve**
  - 迁移｜从 [评估感知](#item-24) 把测试环境识别探针用于动态评测：随机化工具、提示和数据痕迹，测部署行为差距
  - 延续｜[MATH-Perturb](#math-perturb-rlvr) 尚未排除题源差异：同风格编写新题，对比旧答案偏置与其他错误率
- **MonitorEvolve**
  - 迁移｜从 [AI Monitorability](#ai-monitorability) 把可监控性设为发布门槛：逐版本测轨迹忠实度、规避率和事后复盘成功率
- **EnvironmentEvolve**
  - 迁移｜从 [ProgramGen](#programgen) 把双向仓库任务用于环境生成：隐藏源码构造重实现题，并用测试自动验收
- **ResearchEvolve**
  - 延续｜[FantasticML](#fantasticml) 的48项任务仍有较大空间：持续加入前沿任务，对比专家评分、复现率与奖励作弊率
- **PhysicalEvolve**
  - 迁移｜从 [LightNav-0.5](#lightnav-0-5) 把世界结构多样性用于导航训练：固定轨迹量，对比新增世界与重复采样的陌生场景成功率

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-04/  

