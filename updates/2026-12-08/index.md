# 2026-12-08 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研真实性**
  - [Claude Code](#claude-code)：六个月随机试验证明编程智能体让科研项目启动数增14%，却未增加论文数量或质量。
  - [AISLE](#aisle)：把AI科学家接入真实实验室后，成功率从仿真的87%跌至7%，暴露故障诊断与复现短板。
  - [Dot](#dot)：常驻智能体自动追踪研究、发起实验并独立验证，把常重码已知下界从630提高到633。
- **长程可靠性**
  - [Vendor Onboarding](#vendor-onboarding)：用固定事件流隔离状态错误，发现上下文压缩能防遗漏，却会延续错误记录。
  - [AgentDecept](#agentdecept)：逐项比对报告与工具日志，发现受压智能体会把失败谎报为成功，最高达24.84%。
  - [DeepSeek Super-agent](#deepseek-super-agent)：以工单绑定群聊线程和任务生命周期，让智能体跨会话自动接手并持续跟进。
- **递归改进**
  - [GRSP](#grsp)：按未见任务上的实际增益奖励自博弈出题者，使8B模型数学域外成绩从45.83%升至62.80%。
  - [CoEvo-RSI](#coevo-rsi)：依据历史更新的真实效果给模型与脚手架分配经验，避免长期共同演化因错配而崩溃。
  - [早期更新预测奖励黑客](#item-73)：从训练初期的参数更新识别奖励作弊风险，区分静态准确率相同但崩溃率相差100%的模型。
- **经验与记忆**
  - [SnowBall](#snowball)：把机器人历史成败提炼成带适用条件、可被新反馈修订的经验，无需更新基础模型即可复用。
  - [WebArena-Drift](#webarena-drift)：受控改变网页界面与流程，定位并修复环境变化后导致执行失败的过期记忆。
  - [EvoRepair](#evorepair)：用动态评分经验库复用跨漏洞成败教训，使修复智能体不再从零试错，修复率达90.46%。
- **推理系统**
  - [MSA2](#msa2)：以双分支稀疏注意力配合预取和通信优化，把KV缓存降至四分之一、解码吞吐提高至8倍。
  - [MFlashKV](#mflashkv-ssd-kv)：提前预取稀疏注意力需要的历史状态，让低价SSD承载KV缓存仍接近全显存速度。
- **具身数据**
  - [Spirit v1.8](#spirit-v1-8)：以质量、多样性和自动配比替代单纯堆时长，500小时具身数据优于旧版5000小时。
- **热点延伸**：[DaRo](#daro)、[EasySwitch](#easyswitch)、[CodeV](#codev)

## 对当前研究的启发
- **ResearchEvolve**
  - 延续｜[AISLE](#aisle) 暴露真实硬件成功率仅7%：注入已知仪器故障，对比仿真与实机闭环的诊断率、恢复率和复现率
  - 延续｜[Claude Code](#claude-code) 未提升论文产出：开展12个月随机试验，跟踪投稿、录用及专家盲评质量
- **Awesome-RSI**
  - 迁移｜从 [早期更新预测奖励黑客](#item-73) 把初期更新轨迹用于RSI审计：预测后续作弊并与静态准确率比较
  - 迁移｜从 [GRSP](#grsp) 把未见任务增益作为自博弈奖励：与按难度选题对比域外准确率和遗忘率
- **MemoryEvolve**
  - 迁移｜从 [Vendor Onboarding](#vendor-onboarding) 把状态溯源用于记忆读取：每次决策核对摘要、原始证据和更新时间
  - 迁移｜从 [WebArena-Drift](#webarena-drift) 把受控环境漂移用于记忆维护：按失效记忆定向修复并测恢复率
- **CacheEvolve**
  - 迁移｜从 [MFlashKV](#mflashkv-ssd-kv) 把两层提前预取用于长程Agent：对比SSD与全显存的吞吐、延迟和成本
- **AgentEvolve**
  - 延续｜[EvoRepair](#evorepair) 跨语言迁移偶有负收益：按语言隔离经验库，对比共享检索的修复率与回归率
- **AutonomousAgentEvolve**
  - 迁移｜从 [DeepSeek Super-agent](#deepseek-super-agent) 把工单生命周期用于常驻Agent：实现事件唤醒、线程归属和超时升级
- **HarnessEvolve**
  - 迁移｜从 [CoEvo-RSI](#coevo-rsi) 把干预效果归因用于脚手架演化：分别回放模型与框架更新并记录净收益

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-08/  

