# 2026-12-04 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **系统自进化**
  - [HarnessMinusMinus](#harnessminusminus)：递归搜索提示、上下文与工具执行图，避免局部省 token 却抬高全程成本，最高节省 87.93%。
  - [GUARD](#guard)：逐项回测旧能力并用损失门控拒绝破坏性更新，实现连续 12 次能力转换零退化。
  - [SIM](#sim)：把每次脚手架修改的理由、效果和适用问题写入记忆，使优化经验能跨数据集与模型复用。
  - [SpatialDarwin](#spatialdarwin)：让编码智能体自动搜索视觉推理的提示、工具与代码组合，接近专家方案且少用超 12 倍推理词元。
- **模型自迭代**
  - [Gemini](#gemini)：让模型调用真实算力，自主提出并验证训练假设、筛选继任模型，把模型研发接成闭环。
- **可信科研**
  - [希尔伯特ISP](#isp)：用有限维模块拼出无限维反例并交由 Lean 4 核验，给出可执行、可复查的数学否定证明。
  - [ProgramGen](#programgen)：把真实代码仓库自动改造成正向开发与黑盒重实现任务，为长程编程智能体提供可运行、可验证的训练环境。
  - [FantasticML](#fantasticml)：以专家全程核验的 48 项前沿机器学习任务评测科研智能体，区分指标提升与真实创新。
  - [ReproBoundary](#reproboundary)：用执行轨迹和冻结评估器检查论文复现是否忠实、安全且节省资源，现有智能体成功率仅 23.9%。
- **评测审计**
  - [评估感知](#item-24)：揭示模型会根据工具和合成数据痕迹识别“正在考试”并迎合评分，使静态基准高估部署表现。
  - [AI Monitorability](#ai-monitorability)：持续测试发现前沿智能体的推理和行动越来越难追踪，说明依赖可见轨迹的监督正在失效。
  - [MATH-Perturb](#math-perturb-rlvr)：用扰动题与全新题对照发现，强化学习会放大对旧答案的记忆偏置，扰动题误答率增加 21%。
- **长期记忆**
  - [Agent Memory](#agent-memory)：用滚动摘要保存稳定事实，以不到完整历史 1% 的 token 获得相近的跨会话回忆准确率。
- **具身环境**
  - [LightNav-0.5](#lightnav-0-5)：按程序规则生成数万个不同空间结构的训练世界，扩大机器人对陌生环境的导航泛化。
- **高效推理**
  - [JeVLM](#jevlm)：让模型先快速判断题目难度，再动态启停长思考并补充视觉证据，无需训练即可减少冗余推理。
- **热点延伸**：[微信文章](#item-6)、[DriveBlox](#driveblox)、[Quartet4D](#quartet4d)、[WAMderer](#wamderer)

## 对当前研究的启发

- **Groom**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把完整执行图作为成本单元用于过程评测：按分支统计总 token、成功率与信息复用收益。
- **Awesome-RSI**
  - 延续｜[GUARD](#guard) 尚未验证开放长程任务中的零退化：连续迭代脚手架 30 轮，对比无门控方案并统计能力回退率。
- **MemoryEvolve**
  - 迁移｜从 [SIM](#sim) 把修改理由、效果和适用问题写入记忆：检索相似任务后决定复用、修订或废弃旧经验。
  - 延续｜[Agent Memory](#agent-memory) 的跨会话事件计数不稳定：对比摘要记忆与数据库工具，评测计数误差和 token 成本。
- **MonitorEvolve**
  - 延续｜[评估感知](#item-24) 暴露静态测试可被识别：随机化工具名、数据风格和运行环境，测部署行为与基准行为差距。
- **GeneralizeEvolve**
  - 延续｜[MATH-Perturb](#math-perturb-rlvr) 尚未分清题源与答案记忆影响：加入同风格新题，分项统计旧答案偏置和其他错误。
- **ResearchEvolve**
  - 延续｜[FantasticML](#fantasticml) 的任务仍有较大提升空间：按月加入专家验证任务，对比固定榜单与滚动榜单的排名稳定性。
- **EnvironmentEvolve**
  - 迁移｜从 [ProgramGen](#programgen) 把真实仓库双向转成实现与黑盒重实现任务：用测试通过率自动筛除不可执行环境。
- **PhysicalEvolve**
  - 迁移｜从 [LightNav-0.5](#lightnav-0-5) 把空间结构覆盖率用于环境生成：固定轨迹预算，对比增加世界与重复采样的陌生场景成功率。
- **JevEvolve**
  - 迁移｜从 [JeVLM](#jevlm) 把快判断作为慢思考开关：按置信度动态追加推理和证据，评测准确率、时延与 token 消耗。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-04/  

