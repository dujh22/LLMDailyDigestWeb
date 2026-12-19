# 2026-12-19 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **脚手架进化**
  - [AlphaPoké](#alphapok)：固定模型从实战失败中改写提示、技能与调度，并用成功案例防退化，千余场后登顶两项天梯。
  - [SubtleLens](#subtlelens)：让观察指南与分析工具共同迭代，识别双人长对话中短暂且偏离个人常态的非语言变化。
- **递归改进**
  - [Recurva](#recurva)：用嵌套循环分别改进任务系统和改进机制，再以隔离测试集判断收益是否只是反馈过拟合。
- **可信系统**
  - [Agent 365](#agent-365)：把沙盒、网络管控、身份审计和持续优化置于智能体无法篡改的外层，支持大规模安全运行与追责。
  - [ESPA](#espa)：协同设备各级内存、复用新增上下文并融合检索，使超出本机内存容量的模型仍可私密运行。
- **具身智能**
  - [ARC-AGI-3D](#arc-agi-3d)：按指令抽象度和控制精细度分解三维任务，揭示最佳智能体成功率45.8%、人类为88.1%。
  - [RoboForcing](#roboforcing)：把人手与夹爪动作统一成画面轨迹，使不同机器人数据可共同训练，关键点误差降低67.4%以上。
  - [PEAR-Go](#pear-go)：用原子任务、推理成本奖励和动作相关上下文裁剪，同时降低机器人训练推理成本并提高成功率。
  - [COOK-E](#cook-e)：让真实人与自适应虚拟搭档协作做饭，联合测量操作、规划、沟通、延迟及人类补救负担。
- **自主工程**
  - [AutoCV-Bench](#autocv-bench)：以完整视觉应用开发任务评测智能体，并用专门模型代做子任务，将词元成本降低59%。
- **热点延伸**：[AASIST4](#aasist4)、[WorldAtlas](#worldatlas)、[SceneCompiler](#scenecompiler)

## 对当前研究的启发
- **AgentEvolve**
  - 迁移｜从 [AlphaPoké](#alphapok) 把“失败复盘改脚手架、成功轨迹防退化”用于经验写回：每次修改后回放历史成功与失败集。
  - 延续｜[AlphaPoké](#alphapok) 尚未验证跨规则迁移：切换任务规则，对比重用与重建脚手架的成功率和恢复轮数。
- **Awesome-RSI**
  - 迁移｜从 [Recurva](#recurva) 把改进机制设为独立优化层：密封留出任务，只按跨任务增益保留机制修改。
- **SafetyEvolve**
  - 迁移｜从 [Agent 365](#agent-365) 把不可篡改控制面用于智能体安全：外置权限、网络和审计策略，并注入越权攻击测拦截率。
- **EvalEvolve**
  - 延续｜[ARC-AGI-3D](#arc-agi-3d) 未覆盖自主视觉运动与紧急情况：增设动态障碍，测成功率、碰撞率和响应时延。
  - 迁移｜从 [COOK-E](#cook-e) 把人类补救成本用于长程评测：记录接管次数、恢复时长和沟通轮数。
- **RobotEvolve**
  - 迁移｜从 [RoboForcing](#roboforcing) 把二维视觉轨迹用作跨本体动作接口：共训人手与夹爪数据，测零样本迁移误差。
  - 迁移｜从 [PEAR-Go](#pear-go) 把任务进展与推理成本合成奖励：对比二元奖励，测成功率、训练样本量和推理词元。
- **HarnessEvolve**
  - 延续｜[SubtleLens](#subtlelens) 未解决预算内发现排序：限制帧数和工具调用，对比随机、置信度与覆盖率排序。
- **CacheEvolve**
  - 迁移｜从 [ESPA](#espa) 把增量上下文复用用于端侧缓存：对比全量重算，测首词延迟、内存峰值和能耗。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-19/  

