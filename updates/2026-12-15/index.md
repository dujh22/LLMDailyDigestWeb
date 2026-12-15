# 2026-12-15 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自主科研**
  - [昆仑博](#item-1)：用复杂度图谱组织问题，让寻找算法与证明极限的角色相互施压，自动发现并验证了50余项近最优结果。
  - [FantasticML](#fantasticml)：以专家出题、隐藏环境验收和跨规模测试排除评测捷径，最强科研智能体得分34.7，超过人类方法的28.9。
  - [M-RSI](#m-rsi)：隔离任务研究与系统改进两个循环，并在同起点、同预算下复测，区分单题提分与可迁移的研究能力增长。
- **训练闭环**
  - [AutoRL](#autorl)：让八类智能体分工监控、诊断、回放和修复强化学习训练，使长期训练故障可在无人值守下恢复。
  - [SiliconCoder](#siliconcoder)：按芯片知识树生成、验证并修复稀缺代码数据，形成补齐知识缺口的数据飞轮，将平均得分从52.47%升至70.93%。
- **具身迁移**
  - [OpenSauce](#opensauce)：把可编辑技能与机器人平台接口分离，使任务经验无需采集新数据或重新训练即可跨机器人复用。
  - [Echo-RoboWorld](#echo-roboworld)：用动作控制的视频模型生成来源可追踪、动作可审计的数据，同时服务机器人策略预训练与任务微调。
- **跨模型蒸馏**
  - [WaveRL](#waverl)：绕过师生模型语音词表不兼容，以最终波形评分为共同接口，把专业语音合成能力蒸馏给音频语言模型。
- **热点延伸**：[Fermata](#fermata)、[SuperArt](#superart)、[StreamJIT](#streamjit)、[CoWISE](#cowise)、[Lento 1.0](#lento-1-0)

## 对当前研究的启发
- **ResearchEvolve**
  - 迁移｜从 [昆仑博](#item-1) 把复杂度图谱和上下界对抗用于选题：维护结果边界，由算法与反例角色交替提出并验证缺口。
  - 延续｜[FantasticML](#fantasticml) 留下智能体不善诊断最强方法失效的问题：加入失效归因任务，以归因准确率和改进收益评测。
- **Awesome-RSI**
  - 延续｜[M-RSI](#m-rsi) 留下底层模型冻结与跨环境收益衰减：对比仅改脚手架和模型—脚手架共进化，测迁移率与多轮累积收益。
- **EvalEvolve**
  - 迁移｜从 [FantasticML](#fantasticml) 把隐藏跨规模验收用于动态评测：隔离可改变量，统计公开集提分在隐藏规模上的保留率。
- **AgentTrainEvolve**
  - 迁移｜从 [AutoRL](#autorl) 把角色化训练运维用于长程RL：分设监控、诊断、修复和回放智能体，以恢复率和误修率验收。
- **DataEvolve**
  - 迁移｜从 [SiliconCoder](#siliconcoder) 把知识树数据飞轮用于专业数据合成：按验证失败节点补题，跟踪各节点覆盖率与边际增益。
  - 延续｜[Echo-RoboWorld](#echo-roboworld) 留下合成数据配比过高损害干净环境性能：扫描替换比例，以双环境成功率选择配比。
- **RobotEvolve**
  - 迁移｜从 [OpenSauce](#opensauce) 把技能与平台接口解耦用于跨本体迁移：固定技能层替换适配器，比较零训练成功率与适配成本。
- **EvolveLLM**
  - 迁移｜从 [WaveRL](#waverl) 把连续输出空间评分用于跨架构蒸馏：以波形奖励训练不同词表学生，比较表现力、可懂度和稳定性。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-15/  

