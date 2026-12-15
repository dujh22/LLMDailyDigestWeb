# 2026-12-15 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自主科研**
  - [昆仑博](#item-1)：用复杂度图谱组织开放问题，让上下界研究智能体互相施压并由 Lean 验证，自动产出 50 余项近最优结果。
  - [M-RSI](#m-rsi)：隔离“完成任务”与“改进研究方法”两个循环，用长期外部评测辨别真正可迁移的自我改进。
  - [FantasticML](#fantasticml)：以专家设计、隐藏验证的前沿机器学习任务评测科研智能体，避免把堆实验误当成研究能力。
- **训练运维**
  - [AutoRL](#autorl)：让八类智能体持续监控、复现和修复强化学习故障，使长期训练可以无人值守运行。
- **数据飞轮**
  - [SiliconCoder](#siliconcoder)：按芯片知识树生成、验证和修复稀缺代码数据，将专业编程平均得分从 52.47% 提至 70.93%。
  - [Echo-RoboWorld](#echo-roboworld)：用动作控制且来源可追溯的视频生成机器人训练数据，兼顾策略预训练与任务微调。
- **能力迁移**
  - [OpenSauce](#opensauce)：把机器人技能与平台接口分开封装，使任务无需新数据或重训即可跨机器人迁移。
  - [WaveRL](#waverl)：以最终语音波形而非内部词表对齐师生模型，让不同架构也能蒸馏语音表现力。
- **图像模型**
  - [Qwen-Image-2.1](#qwen-image-2-1)：通过潜空间对齐、训练解耦与静态缓存统一图像生成和编辑，并将复杂参考图生成提速 6.70 倍。
- **热点延伸**：[Fermata](#fermata)、[StreamJIT](#streamjit)、[CoWISE](#cowise)、[SuperArt](#superart)

## 对当前研究的启发
- **ResearchEvolve**
  - 迁移｜从 [昆仑博](#item-1) 把复杂度图谱用到开放问题生成：持续写回已证上下界，并优先搜索两者缺口。
  - 延续｜[昆仑博](#item-1) 尚未验证优化理论外的适用性：迁移到算法发现，对比单智能体，统计新结果数与验真率。
- **EvalEvolve**
  - 迁移｜从 [FantasticML](#fantasticml) 把隐藏跨规模验证用到科研评测：隔离可修改变量，报告泛化增益与资源消耗。
- **Awesome-RSI**
  - 迁移｜从 [M-RSI](#m-rsi) 把研究—进化双循环用于 RSI：固定起点与预算，按跨模型、跨环境收益决定版本晋升。
  - 延续｜[M-RSI](#m-rsi) 的脚手架升级会负迁移：跨模型规模复现实验，以累计收益、退化率和恢复轮数评价。
- **AgentTrainEvolve**
  - 迁移｜从 [AutoRL](#autorl) 把角色化诊断与 CPU 回放用于长程训练：修复先离线复现，再冷热分级上线。
- **DataEvolve**
  - 迁移｜从 [SiliconCoder](#siliconcoder) 把知识树数据飞轮用于专业数据合成：按验证失败定位知识缺口并定向补题。
  - 延续｜[Echo-RoboWorld](#echo-roboworld) 缺少任务成功标签：扫描真实与合成数据配比，测成功率及干净环境退化。
- **RobotEvolve**
  - 迁移｜从 [OpenSauce](#opensauce) 把技能与平台接口解耦用于跨本体迁移：固定技能，仅替换环境适配层并测零训练成功率。
- **EvolveLLM**
  - 迁移｜从 [WaveRL](#waverl) 把连续输出奖励用于跨架构蒸馏：绕过词表对齐，以感知质量和内容正确率联合训练。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-15/  

