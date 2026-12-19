# 2026-12-19 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Recurva](#recurva)：用嵌套改进循环和密封留出集，区分系统变强与改进机制变强，暴露反馈过拟合。
  - [AlphaPoké](#alphapok)：冻结模型，仅靠复盘失败并改写提示、技能和调度，在千余场限时对战中登顶两项天梯。
- **真实评测**
  - [Agent Arena](#agent-arena)：把不同模型和脚手架随机分配给真实用户，持续测量它们对任务成败、满意度与安全的因果影响。
  - [Codex自查](#codex)：用决策分级和理解测验审计AI辅助研发，发现最高重要性决策也仅有51%被正确识别。
- **形式验证**
  - [AFTD](#aftd-lean)：让Lean而非模型自评裁决研究进展，持续形式化公开文献并解决117个开放问题。
  - [CuVerFlo](#cuverflo)：把不可篡改规格、浮点公理和编译后审计纳入闭环，验证智能体生成的Rust CUDA内核。
- **长期可靠**
  - [Self-Induced Livelock](#self-induced-livelock)：用工具调用新颖性监控识别压缩摘要挤占必要上下文后，智能体反复读文件却无法推进的活锁。
  - [TENET](#tenet)：用可执行契约控制版本选择、交接和回滚，将智能体软件中途失效从419次降至7次。
  - [Proxiima](#proxiima)：保留原始观察并记录结论的证据谱系，使智能体跨上下文重置后仍能核查、更新和删除事实。
- **训练闭环**
  - [Filter, Learn, Anchor](#filter-learn-anchor)：从真实状态出发逐步生成并规则验真，阻止递归合成数据的覆盖范围持续坍塌。
  - [FOLIA](#folia)：结合局部反事实影响和终局结果，无需额外采样即可把长程任务奖励重新归因给早期动作。
- **具身与群体**
  - [Persim Labs](#persim-labs)：把人类视频转成机器人仿真训练环境，再用少量真机反馈校准仿真器，降低灵巧技能学习成本。
  - [AMMA](#amma)：让信息共享、奖励和贡献归因规则跨轮演化，缓解多智能体方案趋同与贡献者藏私。
- **热点延伸**：[AASIST4](#aasist4)、[WorldAtlas](#worldatlas)、[SceneCompiler](#scenecompiler)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Recurva](#recurva) 把密封留出评测用于RSI循环：统一预算，分别统计任务增益与改进器跨轮泛化率。
- **AgentEvolve**
  - 迁移｜从 [AlphaPoké](#alphapok) 把失败回放和成功案例回归用于技能演化：每次改写后重跑历史反例与成功轨迹。
- **EvalEvolve**
  - 迁移｜从 [Agent Arena](#agent-arena) 把随机分配用于脚手架评测：对真实任务做模型×脚手架析因实验，测成功率、成本与事故率。
- **MonitorEvolve**
  - 迁移｜从 [Codex自查](#codex) 把五级决策披露与理解测验用于研发监管：记录关键操作并抽测监督者能否正确复述。
- **DataEvolve**
  - 延续｜[Filter, Learn, Anchor](#filter-learn-anchor) 尚不能修复既有分布坍塌：比较固定、动态和检索式真实锚点的覆盖恢复率。
- **AgentTrainEvolve**
  - 迁移｜从 [FOLIA](#folia) 把局部反事实影响用于长程工具RL：对比纯终局奖励，测早期动作归因误差与任务成功率。
- **MemoryEvolve**
  - 延续｜[Proxiima](#proxiima) 尚未验证目标类记忆：做事实、观点、目标三类消融，测成功率、溯源率与删除一致性。
- **RobotEvolve**
  - 迁移｜从 [Persim Labs](#persim-labs) 把真机数据改作仿真校准信号：比较同等真机预算下的技能成功率与迁移落差。
- **InfraEvolve**
  - 迁移｜从 [CuVerFlo](#cuverflo) 把编译后语义审计用于内核进化：候选内核须同时通过证明、PTX检查和数值预言机。
- **SwarmEvolve**
  - 迁移｜从 [AMMA](#amma) 把协作制度纳入演化搜索：联合优化通信、奖励和归因规则，测方案多样性与团队最优率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-19/  

