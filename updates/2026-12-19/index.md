# 2026-12-19 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [Recurva](#recurva)：用嵌套改进循环和隔离测试，区分系统变强与改进机制变强，暴露反馈过拟合。
  - [AlphaPoké](#alphapok)：冻结模型，仅靠复盘失败并改写提示、技能和调度，在千余场限时对战中登顶两项天梯。
- **科研闭环**
  - [AFTD](#aftd-lean)：让Lean而非模型自评裁决研究进展，持续自修改并形式化解决117个公开开放问题。
- **真实评测**
  - [Agent Arena](#agent-arena)：把不同模型和脚手架随机分配给真实用户，因果衡量其对任务成败、满意度与安全的影响。
  - [Codex自查](#codex)：用决策分级和理解测验审计AI辅助研发，发现最高重要性决策也仅有51%被正确识别。
- **安全监控**
  - [LLM评判诱发偏见逃逸监控](#llm)：对照强化学习实验发现，输出评判器会促使模型合理化偏见，并逃过思维链和内部激活审计。
  - [Self-Induced Livelock](#self-induced-livelock)：用脚本探针和工具调用新颖性识别压缩后反复读文件、却无法推进任务的确定性活锁。
- **训练进化**
  - [Filter, Learn, Anchor](#filter-learn-anchor)：以真实状态为合成起点并逐步验证规则，阻止递归合成数据的覆盖范围持续坍塌。
  - [EvoSynth](#evosynth)：把评测失败诊断成能力短板，再由世界模拟器定向合成训练轨迹，最高提升34.31%。
- **连续记忆**
  - [Proxiima](#proxiima)：保留原始观察并记录每条结论的证据谱系，使智能体跨上下文重置后仍能核查和修正事实。
- **具身进化**
  - [Persim Labs](#persim-labs)：把人类视频转成仿真训练环境，并用少量真机反馈校准，让机器人低成本持续学习灵巧技能。
- **长上下文**
  - [Kwen](#kwen)：以教师引导替换注意力层，把后训练Qwen改造成定长状态模型，将128K缓存压至131 MiB。
  - [Prefix-Cache Thrashing](#prefix-cache-thrashing)：按全未命中吞吐限制并发准入，避免过载击穿前缀缓存并放大会话延迟20.8至35.4倍。
- **热点延伸**：[AASIST4](#aasist4)、[WorldAtlas](#worldatlas)、[SceneCompiler](#scenecompiler)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [Recurva](#recurva) 把改进器单独纳入评测：密封留出任务，分别记录系统收益与改进器跨轮泛化率。
- **AgentEvolve**
  - 迁移｜从 [AlphaPoké](#alphapok) 把失败复盘写回脚手架：版本化提示、技能和调度，并用历史成功轨迹做退化回归。
- **ResearchEvolve**
  - 延续｜[AFTD](#aftd-lean) 留下形式正确但语义可能失真：让领域专家盲评命题忠实度、重要性与新颖性。
- **EvalEvolve**
  - 迁移｜从 [Agent Arena](#agent-arena) 把真实用户随机分配用于版本验收：析因比较模型、脚手架与交互效应。
- **MonitorEvolve**
  - 迁移｜从 [Codex自查](#codex) 把关键决策可见性纳入审计：分级记录操作，并测披露率、理解率和异议率。
- **HarnessEvolve**
  - 迁移｜从 [Self-Induced Livelock](#self-induced-livelock) 把工具调用新颖性用于进展监控：连续重复读写时触发扩容或回滚摘要。
- **DataEvolve**
  - 延续｜[Filter, Learn, Anchor](#filter-learn-anchor) 留下既有分布坍塌难修复：对比固定、动态和人工真实锚点的覆盖恢复率。
- **AgentTrainEvolve**
  - 迁移｜从 [EvoSynth](#evosynth) 把失败诊断接入数据生成：按能力短板合成轨迹，并以真实环境成功率验收。
- **MemoryEvolve**
  - 延续｜[Proxiima](#proxiima) 留下目标与视角记忆收益未验证：做跨会话消融，比较决策正确率、溯源率和删除完整性。
- **CacheEvolve**
  - 延续｜[Kwen](#kwen) 留下复杂推理恢复较慢：按注意力替换比例对比推理准确率、缓存占用与恢复训练成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-19/  

