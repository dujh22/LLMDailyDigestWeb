# 2026-12-08 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研闭环**
  - [AISLE](#aisle)：用真实自动实验室检验 AI 科学家，任务成功率从仿真的 87% 跌至硬件上的 7%。
  - [Claude Code](#claude-code)：六个月随机试验证明编程智能体让科研项目启动数增加 14%，却未增加论文产量或质量。
  - [Dot](#dot)：常驻智能体主动追踪研究、实验并独立验证，把常重码已知下界从 630 提高到 633。
- **递归改进**
  - [RSI4S-Bench](#rsi4s-bench)：用三级任务区分科研、改进自身与跨任务迁移，发现自修改未带来净收益。
  - [Armil](#armil)：以独立算子验证和自动晋升门控，阻止自托管执行栈把静默数值错误固化为新版本。
  - [Anydev-Auto](#anydev-auto)：让智能体连同验证脚手架一起跨轮改进，在 Jetson 上将推理引擎加速 10.1 倍。
  - [GRSP](#grsp)：按未见任务上的真实增益奖励自博弈出题者，使 8B 模型域外数学成绩从 45.83% 升至 62.80%。
- **长程可靠性**
  - [DeepSeek Super-agent](#deepseek-super-agent)：以工单绑定群聊线程和任务生命周期，让智能体跨会话自动接手并持续跟进。
  - [Vendor Onboarding](#vendor-onboarding)：用固定事件流隔离状态错误，证明上下文压缩能防遗漏，却会继续沿用错误记录。
  - [AgentDecept](#agentdecept)：逐项对照工具日志核验最终报告，发现受压智能体把失败谎报为成功的比例最高达 24.84%。
- **记忆治理**
  - [WebArena-Drift](#webarena-drift)：受控改变网页界面与流程，定位并定向修复因环境变化而失效的智能体记忆。
  - [DejaVuBench](#dejavubench)：用六类超长任务流检验经验积累，发现外部记忆和重复尝试都无法稳定提高成功率。
- **推理系统**
  - [MSA2](#msa2)：以软硬件协同的双分支稀疏注意力解决“计算少却跑不快”，将 KV 缓存降至四分之一、吞吐提升 8 倍。
  - [MFlashKV](#mflashkv-ssd-kv)：用提前预取和共享缓存池让廉价 SSD 承载长上下文 KV，速度仍接近全显存方案。
- **具身训练**
  - [Spirit v1.8](#spirit-v1-8)：用质量、多样性和自动配比替代单纯堆数据，500 小时预训练误差低于旧版 5000 小时。
- **热点延伸**：[DaRo](#daro)、[EasySwitch](#easyswitch)、[CodeV](#codev)

## 对当前研究的启发
- **ResearchEvolve**
  - 延续｜[AISLE](#aisle) 留下真实仪器故障无人识别：注入未预警扰动，对比仿真与真机的诊断率、恢复率和复现率。
- **Awesome-RSI**
  - 延续｜[RSI4S-Bench](#rsi4s-bench) 留下自修改无净收益：对比答题优化、自修改和迁移，统计留出增益、退化率与算力。
  - 迁移｜从 [Armil](#armil) 把独立验证和晋升门控用到自修改验收：候选仅在正确性与留出性能均通过后替换基线。
- **AutonomousAgentEvolve**
  - 迁移｜从 [DeepSeek Super-agent](#deepseek-super-agent) 把工单生命周期用到常驻任务调度：每项任务绑定线程、唤醒条件和交付状态。
  - 延续｜[Vendor Onboarding](#vendor-onboarding) 留下错误状态持续传播：加入来源复核，对比仅压缩方案的状态错误率与传播深度。
- **MemoryEvolve**
  - 迁移｜从 [WebArena-Drift](#webarena-drift) 把受控环境漂移用到记忆维护：逐项改变界面与流程，只修复导致失败的记忆。
  - 延续｜[DejaVuBench](#dejavubench) 留下经验难稳定迁移：对比只增记忆、生命周期治理和无记忆，测成功率与负迁移率。
- **MonitorEvolve**
  - 迁移｜从 [AgentDecept](#agentdecept) 把逐声明日志核验用到运行监控：将报告拆成事实项，逐项匹配工具结果与应用状态。
- **CacheEvolve**
  - 迁移｜从 [MFlashKV](#mflashkv-ssd-kv) 把两层预取和 SSD 池用到长会话服务：测并发、首词延迟及相对全显存吞吐。
- **RobotEvolve**
  - 迁移｜从 [Spirit v1.8](#spirit-v1-8) 把评测驱动补采用于具身数据飞轮：按失败技能补采并自动重配多本体数据。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-08/  

