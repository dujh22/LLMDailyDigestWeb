# 2026-12-05 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **环境与演化**
  - [Harbor](#harbor)：用门禁测试、隔离判分和对抗探针合成可训练环境，防止智能体靠捷径骗取奖励。
  - [USDCraft v2](#usdcraft-v2)：把资产修复经验积累成可复用规则，持续生成物理稳定的机器人仿真物体。
- **群体与产品**
  - [EvoMap](#evomap)：以经验基因传播和去中心化组队替代中央调度，减少大规模智能体重复试错。
  - [Cognition](#cognition)：用持续运行的 Devin 产品线承接开发、维护与安全，把编程智能体嵌入企业预算。
  - [Personal Agent](#personal-agent)：以履约、权限、算力和隐私四项约束解释个人智能体为何难以从演示变成产品。
- **可信执行**
  - [Lean](#lean)：让小型可信内核独立检查 AI 找到的证明，使不可靠的搜索过程也能交付可信结论。
  - [PrismGuard](#prismguard)：用增量状态保存长期安全约束，并将风险识别与拦截策略分开以减少误判。
- **长程评测**
  - [PuzzleMixEscape](#puzzlemixescape)：用交互式密室分别测量探索、推理和执行，定位长程具身任务的失败环节。
  - [WBench-Long](#wbench-long)：用逆动作和重访测试揭示世界模型在小时级交互中的控制与地点记忆衰退。
  - [ScreenSpot-Efficiency](#screenspot-efficiency-gui)：以人类逐任务耗时校准准确率与延迟，补足 GUI 评测只看点对位置的缺陷。
- **推理架构**
  - [Agentic Geometric Perception](#agentic-geometric-perception)：让编码智能体按样本编写并执行视觉程序，准确率最高提升 5.8 倍。
  - [Recurloop Transformer](#recurloop-transformer)：用深度和跨词元双循环复用参数，在固定模型大小下最高节省 2.39 倍计算量。
- **热点延伸**：[SWM2](#swm2)、[AnyFlow 2.0](#anyflow-2-0)、[Passive VLMs](#passive-vlms)

## 对当前研究的启发
- **EnvironmentEvolve**
  - 迁移｜从 [Harbor](#harbor) 把对抗性行为探针用于环境验收：为每个奖励器生成捷径策略，统计误奖率与漏判率。
  - 延续｜[Harbor](#harbor) 尚不能程序化判定主观任务：对比规则、LLM 裁判和混合裁判的人类一致率与抗作弊率。
- **AgentEvolve**
  - 迁移｜从 [USDCraft v2](#usdcraft-v2) 把失败修复沉淀为脚手架规则用于技能库：跨任务复用并测首轮成功率提升。
  - 迁移｜从 [EvoMap](#evomap) 把经验基因传播用于多智能体记忆：按任务相似度认领经验并测重复试错成本。
- **EvalEvolve**
  - 迁移｜从 [PuzzleMixEscape](#puzzlemixescape) 把探索、推理、执行拆开评测：逐阶段注入真值状态并归因最终失败。
- **MemoryEvolve**
  - 延续｜[WBench-Long](#wbench-long) 留下跨长间隔地点恢复问题：设置分钟至小时级重访，比较全历史、摘要和地点记忆。
- **SafetyEvolve**
  - 迁移｜从 [PrismGuard](#prismguard) 把风险信号与处置阈值解耦用于工具调用：冻结检测器，扫描阈值的漏拦率与误拦率。
- **LogicEvolve**
  - 迁移｜从 [Lean](#lean) 把小内核复核用于推理闭环：搜索器只产证明项，以内核通过率和形式化错误率验收。
- **Groom**
  - 迁移｜从 [ScreenSpot-Efficiency](#screenspot-efficiency-gui) 把人类耗时归一化用于 token 评测：按任务比较成功率、延迟和 token 开销。
- **RSI创业**
  - 迁移｜从 [Cognition](#cognition) 把持续负责能力用于公司对标：核验收入、部署规模、任务跨度及单位交付成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-05/  

