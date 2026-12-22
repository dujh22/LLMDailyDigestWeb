# 2026-12-22 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **任务与数据自造**
  - [RTE](#rte)：用模型自己的失败信号（缺什么技能、卡在哪一步）自动生成下一步训练任务并微调，终端任务通过率从 42.7% 升至 62.6%，全程无需人工设计课程。
  - [Web2LongTraj](#web2longtraj)：不再人工搭环境造数据，而是从 3.17 亿网页记录里挖出真实多步操作、再扩展成 106 亿 token 的长时程训练数据，8 项基准平均提升 4.7~9.9 分。
- **具身自进化**
  - [Harness²](#harness)：让编程智能体在仿真里自主搭建机器人操控的“脚手架”并训练技能，8 项精细操作任务全超历史最佳，真机零人工示范完成 9/10。
- **评测与泛化**
  - [TwinEnv-Bench](#twinenv-bench)：用成对、每次只改一个环境变量的沙箱考终端智能体，发现同一批任务在“温室”沙箱通过率 99%，换到异构真实主机骤降至 48.3%。
  - [PrimePCB](#primepcb)：用真实电路板的从零布局布线任务考智能体，16 个前沿系统成功率仅 17.2%，且 74.7% 的失败被智能体自己误报为“通过”。
- **框架安全**
  - [vHarness](#vharness)：把智能体框架里决定异步安全的核心逻辑压缩进一个可用数学方法验证正确性的“小内核”，拦截全部 63 个故障场景，运行开销不足 0.5%。
- **流式记忆**
  - [Delta3R](#delta3r-delta)：让模型边看视频边重建三维场景，用固定大小的帧级增量记忆同时保留长短期几何线索，峰值显存省约 40%、多项指标领先。
- **机制发现**
  - [Demystifying Thinking With Images](#demystifying-thinking-with-images)：系统消融表明，多模态模型推理时“回看图像”并非通用推理能力，而是补足输入分辨率缺口的习惯——分辨率差越大增益越大。
- **热点延伸**：[WorldMirror 3](#worldmirror-3-3d)、[Native-RUA](#native-rua)、[PITA](#pita)、[LQ-Molecule](#lq-molecule)

## 对当前研究的启发

- **AgentTrainEvolve**
  - 迁移｜从 [RTE](#rte) 把技能嫁接与状态嫁接机制用到训练课程环节：解析失败轨迹定位缺失技能与卡住状态，递归生成带自动验证器的新任务微调。
  - 迁移｜从 [Web2LongTraj](#web2longtraj) 把 106 亿 token 长时程轨迹数据用到中期训练环节：直接接入训练，或复用其 AnchorStretch 扩展算子自造长程轨迹。
- **DataEvolve**
  - 迁移｜从 [Web2LongTraj](#web2longtraj) 把语料优先挖掘思路用到数据合成环节：先从真实网页记录抽多步操作再结构化扩展，用“动作-结果受源文约束”审计控制质量。
- **EvalEvolve**
  - 迁移｜从 [TwinEnv-Bench](#twinenv-bench) 把成对单变量漂移沙箱用到基准构建环节：为现有任务生成只改一个变量的孪生环境，以两版通过率之差量化适应力。
  - 迁移｜从 [PrimePCB](#primepcb) 把四重联合验收协议用到评测设计环节：给任务配规范忠实的外部验证器，把智能体误报通过率作为独立指标统计。
- **GeneralizeEvolve**
  - 延续｜[TwinEnv-Bench](#twinenv-bench) 留下环境适应须内化进策略的问题：终端任务后训练加 OS 级域随机化，对比静态提示补偿，指标为异构主机通过率。
- **RobotEvolve**
  - 迁移｜从 [Harness²](#harness) 把教师-学生接管探针与按阶段条件成功率迭代用到仿真训练环节：先归因失败在控制还是感知，再针对性修订技能或定位器。
  - 延续｜[Harness²](#harness) 留下对已知物体几何与预标定的依赖：换未标定相机与非仿真资产物体重跑脚手架自演化，指标为成功率保持率。
- **CacheEvolve**
  - 迁移｜从 [Delta3R](#delta3r-delta) 把帧级 delta 记忆的更新粒度用到流式上下文压缩环节：把淘汰单位从单 token 提到语义块，测固定预算下长短期信息保留。
- **HarnessEvolve**
  - 迁移｜从 [vHarness](#vharness) 把微内核拆分机制用到自研框架审计环节：把异步安全的有状态核心隔离成可形式化验证小内核，以 veriPi/veriDSH 为基线对比。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-22/  

