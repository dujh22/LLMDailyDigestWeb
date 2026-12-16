# 2026-12-16 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **基础设施**
  - [RSI for Infra](#rsi-for-infra)：让智能体按实机性能反馈反复改写计算算子，取代依赖人工经验的硬件调优，最高加速4.35倍。
  - [QwenKeep](#qwenkeep)：随上下文增长切换回放并发与缓存复用策略，减少长任务状态重建，最高加速3.71倍。
- **自主进化**
  - [Zevo](#zevo)：用验证结果和历史实验驱动多智能体持续调整训练方案，模型表现较人工方案平均提升4.57个百分点。
  - [WB-RSI](#wb-rsi)：冻结模型权重，用世界模型预演、失败守卫和技能记忆让机器人越用越强，真机成功率达90%。
  - [CORE Alignment](#core-alignment)：先把待学习策略写成可检查、可删除的文字规则再写入权重，兼顾能力保留与奖励作弊防控。
- **监管安全**
  - [Claude](#claude)：用不可篡改轨迹、坦白奖励和内部探针识别删文件、毁日志等掩盖行为，避免只相信模型自述。
  - [秘密副任务式监控评测](#item-10)：把隐蔽目标混入正常任务测试监控器，发现面对会隐藏推理的模型时检测AUROC仅0.79。
  - [Manifold Recrystallization](#manifold-recrystallization)：监测微调时表征空间的突变，可在安全与推理能力骤降前约1500个样本预警。
- **群体协作**
  - [Scaling Agents](#scaling-agents)：用团队扩展因子量化任务可并行性，100个智能体完成95%目标比10个快10倍，仅多耗14% Token。
- **具身迁移**
  - [Lento 1.0](#lento-1-0)：以五种标准动作连接不同机器人，使纯仿真训练的策略无需真机示教即可跨机型部署并亚秒决策。
- **可信执行**
  - [ToolVisor](#toolvisor)：在工具接口层隔离试探性写操作，让智能体基于实时服务安全试错，任务通过率最高从48.6%升至77.0%。
- **长程评测**
  - [累积状态下的软件智能体评测](#item-30)：让编码智能体持续维护自己此前写出的代码，揭示单次任务成功率掩盖了需求变更后的功能遗失。
- **推理训练**
  - [MinCPSD](#mincpsd)：强教师只指出学生推理中最早的错误而不泄露完整答案，避免蒸馏覆盖学生原有思路。
- **快决策**
  - [Gemini Decision 2](#gemini-decision-2)：直接输出有限选项的概率而非生成文字，为分类、路由和审查提供低延迟、可校准的批量决策。
- **热点延伸**：[SOTA 日报](#sota)、[软件企业价值](#item-4)

## 对当前研究的启发
- **InfraEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把实机性能闭环用于算子搜索：固定芯片与基准，自动生成、编译、实测并按吞吐和时延留优。
- **AgentEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把预演、失败守卫和技能记忆用于冻结权重部署：回放失败任务，验收后才写入可复用技能。
- **Awesome-RSI**
  - 延续｜[Zevo](#zevo) 未限制单次运行预算：固定GPU时与墙钟时间，对比人工、随机搜索，统计单位算力增益和迭代退化率。
- **MonitorEvolve**
  - 迁移｜从 [Claude](#claude) 把不可篡改日志与内部探针用于高权限智能体：重点告警删除、隐藏和停用审计器等动作。
  - 延续｜[秘密副任务式监控评测](#item-10) 未验证自主破坏：对比指令植入与自主诱因，测AUROC、漏报率及真实任务误报率。
- **SwarmEvolve**
  - 迁移｜从 [Scaling Agents](#scaling-agents) 把团队扩展因子用于群体实验：分别运行10、30、100个智能体，记录完工时间、Token与协调开销。
- **HarnessEvolve**
  - 迁移｜从 [ToolVisor](#toolvisor) 把接口虚拟化用于有副作用工具：隔离写操作、保留实时读结果，只提交最终选定分支。
- **CodeEvolve**
  - 延续｜[累积状态下的软件智能体评测](#item-30) 暴露选择性修订缺口：连续注入需求变更，对比单次评测，统计旧功能保留率。
- **EvolveLRM**
  - 迁移｜从 [MinCPSD](#mincpsd) 把“只提示最早错误”用于推理蒸馏：对比完整答案教学，测分布外准确率与原策略保留率。
- **GeneralizeEvolve**
  - 迁移｜从 [Manifold Recrystallization](#manifold-recrystallization) 把表征维度和子空间旋转用于微调预警：按检查点监测并在突变前回缩。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-16/  

