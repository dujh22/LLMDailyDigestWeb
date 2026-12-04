# 2026-12-04 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **系统自进化**
  - [HarnessMinusMinus](#harnessminusminus)：递归搜索提示、上下文与工具执行图，避免局部省 Token 反而推高全程成本，最高节省 87.93%。
  - [GUARD](#guard)：用逐项回归检查和损失门控阻止新规则破坏旧能力，实现连续 12 次更新零退化。
- **科研自动化**
  - [Discovery Loop](#discovery-loop)：让数千个智能体在可自动验真的实验中反复提出和检验方案，推动科学与工程研发自动迭代。
- **模型与训练**
  - [MiniMax M4](#minimax-m4)：以稀疏注意力、分层缓存和异构强化学习，让 2.74T 多模态模型在国产芯片上保持高吞吐。
  - [DiffusionPOND](#diffusionpond)：按奖励高低匹配生成结果分布，无需教师、模型概率或奖励梯度即可在线优化少步生成器。
- **具身进化**
  - [Neso](#neso)：用树状课程、进度奖励和逐步缩短上下文，让无专家示范的机器人策略达到 71.6% 成功率。
  - [EmbodiVerse](#embodiverse)：以跨机器人形态及传感器、执行器故障的千项任务，检验陌生条件下的适应与安全控制。
- **过程评测**
  - [3AGameFactory-GameBench](#3agamefactory-gamebench)：结合开发阶段诊断与成品验收，定位模型完成复杂游戏全流程时的具体故障。
  - [PrevisWorld](#previsworld-3d)：用分层 3D 代理场景和证据链，把视频创作失败定位到场景、提示传递或生成后端。
- **热点延伸**：[微信文章](#item-6)、[DriveBlox](#driveblox)、[Quartet4D](#quartet4d)、[WAMderer](#wamderer)

## 对当前研究的启发
- **Groom**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把完整执行图作为成本单元用于评测：逐节点记录 Token、复用关系和成功率，计算优化前后全程成本。
  - 迁移｜从 [PrevisWorld](#previsworld-3d) 把证据链用于过程归因：为规划、工具反馈和纠错分别保存输入、输出及验收结果。
- **HarnessEvolve**
  - 迁移｜从 [HarnessMinusMinus](#harnessminusminus) 把提示、上下文和工具路径纳入联合搜索：固定任务集，以成功率约束下的总 Token 选择版本。
  - 迁移｜从 [GUARD](#guard) 把逐项回归与损失门控用于版本接纳：新旧 Harness 跑同一任务，任一既有能力显著下降即回滚。
- **Awesome-RSI**
  - 延续｜[GUARD](#guard) 尚未验证开放长程任务中的零退化：扩展至百轮工具任务，对比无门控方案并统计最差能力降幅。
  - 迁移｜从 [Discovery Loop](#discovery-loop) 把可自动验真的实验作为 RSI 场域：先在代码、仿真和数学任务测量多轮改进斜率。
- **ResearchEvolve**
  - 迁移｜从 [Discovery Loop](#discovery-loop) 把多智能体假设—实验闭环用于自动科研：分设研究员、实验员和审稿员，以复现率筛选结论。
- **AgentTrainEvolve**
  - 迁移｜从 [Neso](#neso) 把树状课程和进度奖励用于长程 Agent RL：按子目标解锁任务，并与固定课程比较成功率和轨迹成本。
- **RobotEvolve**
  - 延续｜[EmbodiVerse](#embodiverse) 尚未把形态理解稳定转成安全动作：加入接触与动态运动任务，评估成功率、碰撞率和故障恢复时间。
- **EvalEvolve**
  - 迁移｜从 [3AGameFactory-GameBench](#3agamefactory-gamebench) 把阶段诊断与成品验收结合：逐阶段打分，并检验阶段分数能否预测最终可运行率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-04/  

