# 2026-12-08 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自改进验证**
  - [2026年十大RSI论文](#2026-rsi)：用失败分类、独立留出测试和增益归因，区分自我改进的真实进步与算力堆叠、评测过拟合。
- **持续自主**
  - [DeepSeek Super-agent](#deepseek-super-agent)：为任务建立可订阅工单和持久状态，使智能体能被事件唤醒并跨会话持续跟进。
  - [SnowBall](#snowball)：把机器人历史成败提炼成带适用条件、可被新反馈修订的经验，让冻结模型在新场景少走弯路。
- **长程世界**
  - [PokéWorld](#pok-world)：用跨整局状态延续和成对轨迹训练，避免视频世界模型遗忘早期选择，伙伴召回率从31%升至91%。
  - [Zoooo-WM](#zoooo-wm)：显式保存角色关系、事件后果和用户行为，使虚拟社会长期演化时仍保持因果连续。
- **高效推理**
  - [MSA2](#msa2)：联合设计稀疏模式、缓存卸载和GPU通信，解决计算量下降却不能实际提速的问题，解码吞吐达前代8倍。
  - [EwokOS/KUDA](#ewokos-kuda-gpu)：用隔离微内核和CUDA兼容层，让同一套推理代码跨英伟达、高通等GPU运行。
- **训练与安全**
  - [MobileWorld-Safety](#mobileworld-safety)：同时检查任务完成、规则合规和授权必要性，揭示最佳移动智能体综合得分仅69.1%。
  - [VideoPkg](#videopkg)：把视频处理能力封装成结构化工具并保留有状态执行，让小模型可靠编程取证而非自由试错。
- **可执行生成**
  - [3AGameFactory-VFX](#3agamefactory-vfx)：把文本或参考视频转换为受固定语法约束的特效树，兼顾可执行、可编辑和跨引擎复用。
- **热点延伸**：[DaRo](#daro)、[EasySwitch](#easyswitch)

## 对当前研究的启发
- **AutonomousAgentEvolve**
  - 迁移｜从 [DeepSeek Super-agent](#deepseek-super-agent) 把工单生命周期用于唤醒调度：持久化任务状态、下一步动作和订阅事件。
- **Awesome-RSI**
  - 迁移｜从 [2026年十大RSI论文](#2026-rsi) 把独立留出评估用于RSI筛选：隔离改进集与评测集，分解算力、脚手架和算法增益。
- **MonitorEvolve**
  - 延续｜[2026年十大RSI论文](#2026-rsi) 留下长期改进证据易被污染的问题：滚动更新隐藏题，统计跨轮增益、泄漏率和退化率。
- **AgentEvolve**
  - 迁移｜从 [SnowBall](#snowball) 把带适用条件的成败经验用于技能库：记录触发条件、动作、结果，并用新失败修订适用范围。
- **MemoryEvolve**
  - 迁移｜从 [PokéWorld](#pok-world) 把成对滚动用于长程记忆评测：分别注入或移除早期事实，比较后续调用率与剧情一致性。
- **CacheEvolve**
  - 迁移｜从 [MSA2](#msa2) 把软硬件协同用于缓存方案评测：同时测理论计算量、真实吞吐、显存和跨卡通信量。
- **AgentTrainEvolve**
  - 迁移｜从 [VideoPkg](#videopkg) 把结构化视频工具用于小模型RL：奖励证据定位、工具调用正确率和最终答案，而非只奖结果。
- **SafetyEvolve**
  - 延续｜[MobileWorld-Safety](#mobileworld-safety) 留下安全与任务完成难兼顾的问题：对比拦截、询问和直接执行，测成功率、违规率与打扰率。
- **CodeEvolve**
  - 迁移｜从 [3AGameFactory-VFX](#3agamefactory-vfx) 把受限可执行树用于代码搜索：限定操作词表，以执行成功率和跨引擎一致性筛选变体。
- **InfraEvolve**
  - 迁移｜从 [EwokOS/KUDA](#ewokos-kuda-gpu) 把跨GPU兼容层用于自动调优：同一算子在多厂商设备上搜索实现，比较正确性、吞吐与故障隔离。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-08/  

