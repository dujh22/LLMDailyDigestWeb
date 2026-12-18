# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **可靠自进化**
  - [分辨率假说](#item-2)：用重复运行和固定候选池区分真实提升与评分噪声，行为检查的噪声比终局判分低13～57倍。
  - [BOXBOX](#boxbox)：保留任务上下文并热更新智能体脚手架，避免自我修改打断长程优化，4小时加速比达1.70倍。
- **科研与训练**
  - [Lean4Human](#lean4human)：把开放数学与量子物理问题拆成可由Lean校验的步骤，让自主探索的每项进展都能机器验真。
  - [Apriel Agent](#apriel-agent)：以可验证合成任务、分阶段难度和专家合并训练企业智能体，同时保留通用能力。
- **常驻运行**
  - [Mojo](#mojo)：用事件驱动状态机在训练异常等关键节点唤醒智能体，避免靠超长会话维持长期值守。
- **具身智能**
  - [Embodied-SafeWorld](#embodied-safeworld)：自动生成危险场景并演化红队，发现动作符合物理规则却会造成现实伤害的风险。
  - [Cosmos-Latent-Policy](#cosmos-latent-policy)：直接从视频世界模型的内部状态学习机器人动作，省去生成未来画面并实现81.0%实机成功率。
- **长程多模态**
  - [StreamDuo](#streamduo)：分别用语义化历史和近期原始画面保存证据，使固定内存的视频智能体兼顾长期回忆与实时感知。
  - [PixVerse-Omni](#pixverse-omni)：联合稀疏注意力、视觉专家路由和低精度执行，在控制成本的同时生成90秒2K连贯视频。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)、[PPVQ](#ppvq)

## 对当前研究的启发
- **EvalEvolve**
  - 延续｜[分辨率假说](#item-2)留下低噪声诊断仍无法修复选择器：固定候选池对比终局分、行为检查及联合选择，统计选优准确率与方差。
- **ResearchEvolve**
  - 迁移｜从[Lean4Human](#lean4human)把形式验证用于科研结论验收：将开放问题拆成可检查命题，只保留通过Lean证明或反例校验的进展。
- **CodeEvolve**
  - 迁移｜从[BOXBOX](#boxbox)把上下文保持式热更新用于编码脚手架：任务中版本化修改、影子运行新版本，性能回退即自动恢复。
- **AutonomousAgentEvolve**
  - 迁移｜从[Mojo](#mojo)把事件触发用于常驻循环：为训练失败、指标异常和任务完成定义唤醒器，记录响应时延、空转成本与恢复率。
- **AgentTrainEvolve**
  - 迁移｜从[Apriel Agent](#apriel-agent)把可验证合成任务用于自动课程：按当前通过率升降难度，并以保留集监测通用能力遗忘。
- **SafetyEvolve**
  - 迁移｜从[Embodied-SafeWorld](#embodied-safeworld)把危害场景生成用于安全自博弈：迭代扩充攻击场景，比较静态红队与演化红队的漏洞发现率。
- **MemoryEvolve**
  - 迁移｜从[StreamDuo](#streamduo)把历史语义、近期原始信息分库存储：固定总预算调整两者比例，评测远期回忆和当前识别准确率。
- **RobotEvolve**
  - 迁移｜从[Cosmos-Latent-Policy](#cosmos-latent-policy)把世界模型潜状态用于动作策略：冻结视频模型训练轻量动作头，对比生成视频规划的成功率与时延。
- **SystemEvolve**
  - 迁移｜从[PixVerse-Omni](#pixverse-omni)把稀疏注意力与硬件执行联合搜索用于长序列系统：扫描稀疏率和精度，绘制质量、时延、显存前沿。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

