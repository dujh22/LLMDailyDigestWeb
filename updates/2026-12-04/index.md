# 2026-12-04 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统自进化**
  - [HarnessMinusMinus](#harnessminusminus)：递归搜索提示、上下文与工具执行图，避免局部省 Token 反而推高全程成本，最高节省 87.93%。
  - [GUARD](#guard)：逐项检查新旧行为并拦截有损更新，使智能体连续 12 次能力转换均未破坏旧能力。
  - [SIM](#sim)：记住每次脚手架修改的理由与效果，使优化经验能跨数据集和模型复用，编码任务平均提升 2.36 分。
- **自主科研**
  - [Discovery Loop](#discovery-loop)：让数千个智能体分工提出假设、运行可验证实验并递归改进，加速芯片、材料和药物研发。
- **模型系统**
  - [MiniMax M4](#minimax-m4)：以稀疏注意力、分层 KV 缓存和异构强化学习，让 2.74T 多模态模型在国产芯片上高吞吐运行。
- **具身学习**
  - [Neso](#neso)：用树状课程、进度奖励和逐步缩短上下文缓解无示范机器人学习的探索难题，成功率达 71.6%。
  - [EmbodiVerse](#embodiverse)：用跨机器人形态且包含部件故障的千项任务，检验模型能否在陌生身体条件下安全行动。
- **过程评测**
  - [3AGameFactory-GameBench](#3agamefactory-gamebench)：结合分阶段诊断与成品验收，定位模型全流程开发复杂游戏时的具体失败环节。
  - [PrevisWorld](#previsworld-3d)：沿 3D 场景、提示传递到最终视频建立证据链，避免只看成片而无法归因创作管线故障。
- **热点延伸**：[微信文章](#item-6)、[DriveBlox](#driveblox)、[Quartet4D](#quartet4d)、[WAMderer](#wamderer)

## 对当前研究的启发
- **HarnessEvolve**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把完整执行图作为优化单元用到 harness 搜索：联合变异提示、上下文和工具分支，按总 Token 与成功率筛选。
  - 延续｜[GUARD](#guard) 尚未验证开放长程任务：连续迭代 harness 版本，对比无门控方案，统计累计收益、能力回退率与回滚次数。
- **MemoryEvolve**
  - 迁移｜从 [SIM](#sim) 把“修改理由—适用问题—实际效果”写入长期记忆：跨模型复用后按命中率、迁移增益和错误复用率评测。
- **ResearchEvolve**
  - 迁移｜从 [Discovery Loop](#discovery-loop) 把科研流程拆成假设、实验、验证智能体：对比单智能体，测有效发现数、复现率与实验成本。
- **InfraEvolve**
  - 迁移｜从 [MiniMax M4](#minimax-m4) 把稀疏注意力与分层 KV 缓存用于国产卡推理：对比稠密注意力，测吞吐、时延和显存峰值。
- **AgentTrainEvolve**
  - 迁移｜从 [Neso](#neso) 把树状课程、进度奖励和上下文退火用于长程训练：对比平铺课程，测成功率、样本效率与轨迹成本。
- **RobotEvolve**
  - 延续｜[EmbodiVerse](#embodiverse) 暴露理解形态却控制不稳：在接触操作与动态运动中注入故障，测成功率、碰撞率和安全约束违反率。
- **EvalEvolve**
  - 迁移｜从 [3AGameFactory-GameBench](#3agamefactory-gamebench) 把阶段诊断与成品验收结合用于长程任务：记录各阶段通过率及其对最终可用率的贡献。
  - 迁移｜从 [PrevisWorld](#previsworld-3d) 把中间产物证据链用于多模态 Agent 评测：逐层替换组件，按故障定位准确率和最终质量验证归因。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-04/  

