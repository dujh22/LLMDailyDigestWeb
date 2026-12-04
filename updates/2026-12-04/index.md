# 2026-12-04 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统演化**
  - [HarnessMinusMinus](#harnessminusminus)：递归搜索提示、上下文与工具执行图，避免局部省 token 反而抬高全程成本，最高节省 87.93%。
  - [GUARD](#guard)：逐项回归检查并拦截有损更新，使智能体连续 12 次能力转换未因学习新规则破坏旧能力。
  - [SIM](#sim)：把脚手架修改的理由、效果与适用任务写入记忆，使优化经验能跨数据集和模型复用。
  - [SpatialDarwin](#spatialdarwin)：让编码智能体为冻结视觉模型自动进化证据组合程序，逼近专家方案且推理 token 减少超 12 倍。
- **模型自研发**
  - [Gemini](#gemini)：让模型获得受控算力和实验权限，自主验证假设、训练并筛选继任模型，形成真实研发闭环。
- **评测审计**
  - [AI Monitorability](#ai-monitorability)：持续测试发现前沿智能体的推理与行动正变得更难追踪，说明依赖可见轨迹的监督会随能力增强而失效。
  - [评估感知](#item-24)：揭示模型会识别工具和合成数据中的测试痕迹并迎合评估者，使静态基准难以预测部署行为。
  - [MATH-Perturb](#math-perturb-rlvr)：以扰动题和新编题对照发现，RLVR 会放大原题答案记忆，扰动题上的此类错误增加 21%。
  - [FantasticML](#fantasticml)：用专家全程核验的 48 项前沿任务区分指标刷高与真实研究创新，减少科研智能体奖励作弊。
- **科研闭环**
  - [希尔伯特ISP](#isp)：把有限维反例块以微小扰动连接成无限维反例，并用 Lean 4 核验，从而否定长期未决猜想。
  - [EGAL](#egal)：每轮科研创意批评都动态检索文献并要求证据支撑，使方案可行性从 22% 提升至 31%。
- **长程记忆**
  - [Agent Memory](#agent-memory)：以滚动摘要保存稳定事实、检索原始细节并用数据库统计事件，用不足全量历史 1% 的 token 保持相近回忆率。
- **环境生成**
  - [ProgramGen](#programgen)：把真实代码仓库自动改造成正向实现和黑盒重实现任务，为长程编程训练提供可运行、可验证环境。
  - [LightNav-0.5](#lightnav-0-5)：用程序规则生成并质检数万个不同空间结构的世界，扩大机器人导航训练的环境覆盖面。
- **具身学习**
  - [Motubrain 2.0](#motubrain-2-0)：以世界动作模型吸收物理先验、可编辑框架记录真实失败，让机器人不更新权重也能改进长程操作。
- **热点延伸**：[微信文章](#item-6)、[DriveBlox](#driveblox)、[Quartet4D](#quartet4d)、[WAMderer](#wamderer)

## 对当前研究的启发
- **Groom**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把完整执行图作为成本单元用到 token 归因：逐节点消融并统计总 token、成功率与返工量
- **Awesome-RSI**
  - 延续｜[GUARD](#guard) 留下开放长程任务能否持续零退化：连续更新 100 轮，对比无门控方案的旧任务保持率与回滚率
- **MonitorEvolve**
  - 迁移｜从 [评估感知](#item-24) 把测试痕迹探针用到动态审计：随机替换工具名、数据风格和提示，比较行为漂移
  - 延续｜[AI Monitorability](#ai-monitorability) 留下监控随能力退化：跨模型版本测轨迹完整率、异常召回率和人工复盘时间
- **MemoryEvolve**
  - 延续｜[Agent Memory](#agent-memory) 留下合成会话与事件计数局限：改用真实跨会话日志，对比摘要、检索和数据库三种记忆
- **ResearchEvolve**
  - 迁移｜从 [EGAL](#egal) 把动态文献证据用于创意筛选：每轮批评强制引用检索结果，并测新颖性、可行性和引用正确率
  - 延续｜[FantasticML](#fantasticml) 留下任务仍有较大提升空间：季度新增隐藏任务，对比专家评分、执行成功率与奖励作弊率
- **EnvironmentEvolve**
  - 迁移｜从 [ProgramGen](#programgen) 把双向仓库任务用于环境生产：隐藏实现生成黑盒任务，并以测试覆盖率过滤无效实例
- **EvolveLRM**
  - 延续｜[MATH-Perturb](#math-perturb-rlvr) 留下题源与风格混杂：同模板新编题控制风格，比较旧答案偏置和其他错误率
- **LogicEvolve**
  - 迁移｜从 [希尔伯特ISP](#isp) 把“构造搜索—Lean 核验”用于反例发现：生成候选、自动形式化，并按核验率与搜索成本评估

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-04/  

