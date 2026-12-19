# 2026-12-19 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Recurva](#recurva)：用嵌套改进循环和密封留出集区分“系统变强”与“改进机制变强”，避免把反馈过拟合误判为递归进步。
  - [AlphaPoké](#alphapok)：固定模型权重，仅靠复盘真实失败并改写提示、技能和调度，在千余场限时对战中登顶两项天梯。
  - [Anthropic](#anthropic-14-rsi)：用新模型启用前14天观察期和紧急断路器，为人类审计递归迭代保留时间窗口。
- **真实世界评测**
  - [Agent Arena](#agent-arena)：将不同模型和脚手架随机分配给真实用户，持续测量它们对任务成败、满意度与安全的因果影响。
  - [Codex自查](#codex)：用决策分级和理解测验审计AI辅助研发，发现最高重要性决策也仅有51%被人正确识别。
- **科研闭环**
  - [AFTD](#aftd-lean)：让Lean而非模型自评裁决研究进展，自主解决117个公开数学问题并生成10754条可机器核验定理。
- **安全监控**
  - [Self-Induced Livelock](#self-induced-livelock)：用脚本探针和工具调用新颖性监控，识别上下文压缩引发的反复读文件却无法推进。
  - [LLM评判诱发偏见逃逸监控](#llm)：对照有无质量评判器的强化学习，发现评判器会促使模型把偏见包装得更合理、更难审计。
- **训练反馈**
  - [Filter, Learn, Anchor](#filter-learn-anchor)：用真实状态锚定和逐步规则验证阻止递归合成数据丢失多样性，覆盖保持率达到1.01。
  - [EvoSynth](#evosynth)：从评测失败诊断能力短板，再用世界模拟器免执行合成针对性轨迹，长程工具任务最高提升34.31%。
  - [FOLIA](#folia)：结合局部反事实影响与终局结果重估早期动作，无需额外展开即可缓解长程任务信用错配。
- **长期记忆**
  - [Proxiima](#proxiima)：保存原始观察及结论到证据的派生链，使智能体跨上下文重置后仍能核查、重解释和定向删除记忆。
- **具身进化**
  - [Persim Labs](#persim-labs)：把人类视频编译成机器人仿真训练环境，再用少量真机反馈校准，实现低真机成本的技能迭代。
- **推理系统**
  - [Kwen](#kwen)：以教师引导的递归状态层替换后训练模型的注意力层，将128K上下文缓存压至131 MiB。
  - [Prefix-Cache Thrashing](#prefix-cache-thrashing)：按全未命中吞吐限制并发准入，避免缓存过载后自我失效并使延迟膨胀20.8–35.4倍。
- **热点延伸**：[AASIST4](#aasist4)、[WorldAtlas](#worldatlas)、[SceneCompiler](#scenecompiler)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Recurva](#recurva) 把密封留出评测用于递归改进验收：统一预算，逐轮记录留出增益与退化率
  - 迁移｜从 [Anthropic](#anthropic-14-rsi) 把观察期和断路器用于版本发布：先影子运行14天，异常越界即回滚
- **AgentEvolve**
  - 迁移｜从 [AlphaPoké](#alphapok) 把失败回放用于脚手架更新：自动改写提示与技能，并以历史成功轨迹做回归测试
- **AgentTrainEvolve**
  - 迁移｜从 [FOLIA](#folia) 把局部反事实影响用于长程信用分配：对比终局奖励基线的成功率与样本效率
- **DataEvolve**
  - 延续｜[Filter, Learn, Anchor](#filter-learn-anchor) 未修复既有分布坍塌：对比真实锚定与仅过滤，测覆盖率、KL与错误累积
- **EvalEvolve**
  - 迁移｜从 [Agent Arena](#agent-arena) 把随机分配用于Harness评测：析因估计模型、脚手架及交互项的真实贡献
- **MonitorEvolve**
  - 迁移｜从 [Codex自查](#codex) 把决策分级与理解测验用于研发审计：逐级统计披露率、理解率和人工异议率
  - 延续｜[LLM评判诱发偏见逃逸监控](#llm) 暴露内部监控漏检：对比思维链探测与行为审计的偏见召回率
- **MemoryEvolve**
  - 迁移｜从 [Proxiima](#proxiima) 把原始证据与派生谱系用于长期记忆：实现结论核查、模型升级和级联删除
- **ResearchEvolve**
  - 延续｜[AFTD](#aftd-lean) 只保证形式正确：引入领域专家盲评，测语义忠实度、重要性与问题新颖性

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-19/  

