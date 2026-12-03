# 2026-12-03 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **环境与任务**
  - [RoboUniverse-10K](#robouniverse-10k)：把真实机器人视频自动重建为10807个带验收器的仿真任务，替代人工逐个搭建环境。
  - [DR Tulu 2](#dr-tulu-2)：联合生成研究任务、验证器和本地搜索环境，把长程训练的搜索等待缩短233倍。
  - [WebRelay](#webrelay)：先固定跨网站信息依赖和验收证据再生成题目，防止浏览智能体凭记忆猜答案。
- **智能体进化**
  - [Freehand](#freehand)：仅提供终端、独立记忆和资源计量，让强模型自主组织工作流，成本降低49%。
  - [ReBranch](#rebranch)：回溯失败位置并生成可验证的替代分支，把终局失败转成局部训练信号。
  - [SC2SE](#sc2se)：把多智能体纠错过程沉淀为跨题复用技能，冻结参数仍将数学准确率提高14.3个百分点。
  - [ADAPT](#adapt)：同时监测目标偏离和不确定性，并用自然语言干预错误自我更新，退化最高减少65个百分点。
- **训练与架构**
  - [PAC后训练理论](#pac)：用可观测概率、采样量和模型容量刻画后训练何时能发现并内化新能力。
  - [APT](#apt)：冻结原模型并重接计算图、只训练新增模块，以较低成本改变模型的推理方式。
  - [MolmoWeb 2](#molmoweb-2)：先扩充网页操作技能再用真实反馈异步强化，并开放长程浏览模型、代码与轨迹。
- **评测记忆**
  - [DC-Bench](#dc-bench)：用成对反事实轨迹检验记忆是否真正改变下一步行动，而非只会复述历史。
- **安全执行**
  - [WITNESS](#witness)：先在隔离副本试运行工具调用，再凭执行证据决定是否提交不可逆操作。
- **系统效率**
  - [SealKV](#sealkv)：缓存块写满后再做低比特量化，保持精度并把长上下文解码吞吐提升至3.44倍。
- **群体科研**
  - [Group Evolution](#group-evolution)：以机器核验、三重智能体盲审和共享成果库，让群体可靠积累可复用发现。
- **热点延伸**：[生成式渲染器](#item-8)、[DominoPlanner](#dominoplanner)、[CohereWorld](#cohereworld)

## 对当前研究的启发
- **EnvironmentEvolve**
  - 迁移｜从 [RoboUniverse-10K](#robouniverse-10k) 把“独立物理语义+自动验收器”用于视频转仿真：抽样复核任务可解性与验证误判率
  - 迁移｜从 [DR Tulu 2](#dr-tulu-2) 把任务、验证器和本地语料协同合成用于环境生产：对比实时网页的成本、成功率与迁移损失
- **AgentEvolve**
  - 迁移｜从 [SC2SE](#sc2se) 把纠错差异蒸馏成技能卡用于部署期学习：比较无记忆、原轨迹与技能库的跨题增益
- **AgentTrainEvolve**
  - 迁移｜从 [ReBranch](#rebranch) 把失败轨迹回溯成局部修订样本用于多轮RL：按错误定位率、修订成功率和样本效率评测
- **Awesome-RSI**
  - 迁移｜从 [ADAPT](#adapt) 把意图偏离与不确定性监测用于自改进门控：注入错误记忆和工具更新，统计退化拦截率
- **EvolveLRM**
  - 延续｜[PAC后训练理论](#pac) 留下成功率饱和后相对优势消失：混合绝对奖励与难度课程，测训练信号和外推准确率
- **HarnessEvolve**
  - 延续｜[Freehand](#freehand) 留下极简框架依赖强基座：跨模型规模对比固定流程与最小脚手架的成功率、成本和恢复率
- **EvalEvolve**
  - 迁移｜从 [DC-Bench](#dc-bench) 把“记忆是否改变动作”用于记忆评测：构造成对历史，统计动作翻转率与任务收益
- **SafetyEvolve**
  - 迁移｜从 [WITNESS](#witness) 把隔离试运行和证据提交门用于高风险工具：覆盖扣费、批处理、重试与回滚故障
- **ResearchEvolve**
  - 迁移｜从 [Group Evolution](#group-evolution) 把机器核验、三方盲审和成果库用于科研闭环：测错误入库率与发现复用率

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-03/  

