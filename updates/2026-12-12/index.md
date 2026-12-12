# 2026-12-12 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自进化系统**
  - [RSI-Exam](#rsi-exam)：用与智能体自检隔离的隐藏输入执行改进后代码，识别基准投机并验证能力能否真正泛化。
  - [PenguinHarness](#penguinharness-harness)：把提示、技能、工具和策略文件化，再依据评测反馈自动改写，无需更新模型权重即可持续优化智能体。
- **长程智能体**
  - [GPT-6.3 Astra](#gpt-6-3-astra)：原生读取并按重要性复查音视频，使模型能连续执行超过24小时的动态复杂任务。
  - [Search-Engine Bench](#search-engine-bench)：以覆盖完整搜索技术栈的47项真实任务，同时检验编程智能体的效果、延迟、资源控制和未见查询泛化。
- **具身模型**
  - [MiDiVLA](#midivla)：从无标注网络视频中分离可迁移的多尺度动作动态，减少机器人预训练对昂贵遥操作轨迹的依赖。
  - [PyRUA-Coder 1.0](#pyrua-coder-1-0)：用带行级语义注释的可执行代码统一机器人动作、推理与记忆，跨机器人成功率达57.1%。
- **统一生成**
  - [Qwen-SVG](#qwen-svg)：用可执行代码承载语义、结构和控制参数，统一文本、图像、视频与音频的生成接口。
  - [JoyAI-Retail-VL](#joyai-retail-vl)：以分阶段训练和多业务在策略蒸馏，同时保住电商专业能力、通用能力与低成本部署。
- **热点延伸**：[3D Coding](#3d-coding)、[Object Anchor](#object-anchor)、[潜在知识](#item-6)、[StruC](#struc-svg)、[Code as Pixels](#code-as-pixels)、[MobileRUA](#mobilerua)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [RSI-Exam](#rsi-exam) 把隐藏执行验证用于迭代评测：独立运行保留输入，报告隐藏成功率及其与公开集的落差。
- **ResearchEvolve**
  - 迁移｜从 [RSI-Exam](#rsi-exam) 把自检与验收隔离用于科研智能体：冻结隐藏实验，比较改进前后可复现率与跨任务增益。
- **SystemEvolve**
  - 迁移｜从 [PenguinHarness](#penguinharness-harness) 把外部组件文件化用于系统搜索：自动变异提示、技能和工具，以回归集择优保留。
- **HarnessEvolve**
  - 延续｜[Search-Engine Bench](#search-engine-bench) 留下任务覆盖不足：按原协议新增搜索任务，比较扩展前后覆盖率、排名稳定性与复现成本。
- **Groom**
  - 迁移｜从 [Search-Engine Bench](#search-engine-bench) 把多约束反馈用于 token 评测：同任务报告成功率、每次成功 token、P95 延迟和泛化降幅。
- **AutonomousAgentEvolve**
  - 迁移｜从 [GPT-6.3 Astra](#gpt-6-3-astra) 把超24小时持续执行用于常驻 Agent：注入中断与新事件，测恢复率、状态一致性和累计错误。
- **RobotEvolve**
  - 迁移｜从 [MiDiVLA](#midivla) 把无标注视频潜在动作用于 VLA 预训练：固定少量真机轨迹，对比纯遥操作训练的成功率与迁移率。
  - 迁移｜从 [PyRUA-Coder 1.0](#pyrua-coder-1-0) 把代码动作表示用于跨机器人控制：对比动作 token 与显式思维链，测成功率、延迟和迁移率。
- **NewModel**
  - 迁移｜从 [Qwen-SVG](#qwen-svg) 把可执行代码用作多模态共享表征：对比分模态解码器，测执行通过率、布局精度和跨模态一致性。
- **Evolve应用**
  - 迁移｜从 [JoyAI-Retail-VL](#joyai-retail-vl) 把多业务在策略蒸馏用于电商部署：对比单阶段训练，测领域准确率、通用能力保持率与P95成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-12/  

