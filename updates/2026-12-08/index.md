# 2026-12-08 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **常驻智能体**
  - [DeepSeek Super-agent](#deepseek-super-agent)：用工单订阅群聊线程并持久保存任务状态，让智能体跨会话自动接手和持续跟进。
- **自我改进**
  - [2026年十大RSI论文](#2026-rsi)：用失败分类、独立留出评测和受保护层，辨别系统自我修改带来的真实进步与基准过拟合。
  - [SnowBall](#snowball)：把机器人历史成败提炼为带适用条件、可持续修订的经验，让冻结模型在新场景少走弯路。
- **长程建模**
  - [MSA2](#msa2)：让稀疏模式与GPU计算、通信和缓存协同设计，解决计算量下降却不提速的问题，解码吞吐达前代8倍。
  - [PokéWorld](#pok-world)：用跨整局状态延续和成对滚动训练，防止视频世界模型遗忘早期选择，伙伴召回率从31%升至91%。
  - [Zoooo-WM](#zoooo-wm)：显式保存角色关系、事件后果和用户干预，让虚拟社会长期演化时仍保持因果连续。
- **工具执行**
  - [VideoPkg](#videopkg)：把视频操作封装成结构化工具并保留执行状态，让小模型无需自由编写复杂代码也能可靠收集证据。
  - [3AGameFactory-VFX](#3agamefactory-vfx)：用受语法约束的特效树替代开放式引擎代码，把文本或视频还原为可编辑、跨引擎执行的特效。
- **安全与系统**
  - [MobileWorld-Safety](#mobileworld-safety)：同时核验任务完成、规则合规和授权必要性，揭示最佳移动智能体综合得分仅69.1%。
  - [EwokOS/KUDA](#ewokos-kuda-gpu)：以隔离式微内核和CUDA兼容层复用推理代码，使其可跨英伟达、高通等GPU运行。
- **热点延伸**：[DaRo](#daro)、[EasySwitch](#easyswitch)、[CodeV](#codev)

## 对当前研究的启发
- **AutonomousAgentEvolve**
  - 迁移｜从 [DeepSeek Super-agent](#deepseek-super-agent) 把工单作为任务生命周期载体：记录线程、状态、唤醒条件与汇报对象。
- **Awesome-RSI**
  - 延续｜[2026年十大RSI论文](#2026-rsi) 留下框架增益难归因问题：固定算力，对比原框架与自改框架，测留出集增益和退化率。
- **AgentEvolve**
  - 迁移｜从 [SnowBall](#snowball) 把成败轨迹提炼为“经验+适用条件”：检索后执行，并用新反馈修订条件。
- **MemoryEvolve**
  - 迁移｜从 [PokéWorld](#pok-world) 把相隔多轮的状态片段配对训练：分别评测事实记忆率与后续调用率。
- **AgentTrainEvolve**
  - 迁移｜从 [VideoPkg](#videopkg) 把视频工具调用纳入多轮RL：按证据覆盖率、答案正确率和无效调用数给奖。
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把稀疏索引与KV卸载联合优化：按上下文长度测吞吐、峰值显存和召回损失。
- **SafetyEvolve**
  - 延续｜[MobileWorld-Safety](#mobileworld-safety) 留下安全与完成率难兼得问题：对比有无动作护栏，测违规率、完成率和多余询问率。
- **CodeEvolve**
  - 迁移｜从 [3AGameFactory-VFX](#3agamefactory-vfx) 把开放代码收缩为闭词表中间表示：用执行成功率和跨引擎一致性筛选变体。
- **SwarmEvolve**
  - 延续｜[Zoooo-WM](#zoooo-wm) 留下长期社会因果验证问题：对比有无显式状态，测关系一致率与干预后果准确率。
- **InfraEvolve**
  - 迁移｜从 [EwokOS/KUDA](#ewokos-kuda-gpu) 把跨GPU兼容层纳入自动优化：在多厂商硬件上验证正确性、吞吐和迁移成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-08/  

