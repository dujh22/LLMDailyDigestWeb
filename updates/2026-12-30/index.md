# 2026-12-30 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **重大动态**
  - [Flint](#flint)：Recursive 用自动化 AI 研究系统替代人工研发管线，4 个月从零训出 400 亿参数编程模型并开源，苹果电脑就能离线运行编程智能体。
  - [朗兰兹纲领](#item-16)：AI 辅助生成的 1816 万行 Lean 证明代码与 2596 页论文宣称攻克数学「大一统」核心，多路独立复核暂未发现错误。
  - [Agent Evolution](#agent-evolution)：阿里云上线 Agent 自进化引擎，靠「轨迹归因＋回归验证」闭环让企业不改代码持续优化线上 Agent，示例应用评分从 55 涨到 85。
- **递归自改进**
  - [Cadence](#cadence)：模型权重不动，只让智能体改写自己的策略手册、且新版须通过永不改变的验收测试才能晋升，自我改进因此安全可控（Minecraft 基准 4.00→4.88）。
  - [Constant Share](#constant-share)：证明「不看任何分数、固定把 4% 调用预算花在自我改进」的规则最坏情况下不输任何自适应停止策略，回答了自我改进何时该停。
- **权重编辑**
  - [When Agents Can Rewrite Model Weights](#when-agents-can-rewrite-model-weights)：用「关闭思考、重试被截断回答」的公平重测发现，智能体改权重的性能提升大多消失——能修复既有行为，却造不出新能力。
  - [wsp-compiler](#wsp-compiler)：把改模型权重当作编译问题，用确定性的拼接、剪枝操作取代黑箱试错，零训练完成模型修复与能力移植（WeightBench 均分 0.962）。
- **评测纠偏**
  - [Beyond Warm Starts](#beyond-warm-starts)：发现期最优的改进候选部署后增益反而更少——「找得到」与「用得上」是两种能力，评测自我改进系统必须度量部署收益。
  - [NormGenesis-Evo](#normgenesis-evo)：多组打乱对照加盲评发现，多智能体社会仿真教对话系统人际适应的效果与纯情景记忆几乎打平，51.4% 的回复与记忆基线逐字相同。
- **多智能体**
  - [SMAT](#smat)：把招人、改规则、定分工的权利下放给一线成员、让团队随任务自发生长，这种自管理智能体团队 3 小时跑赢 SMT 世界冠军。
- **具身智能**
  - [Hypa](#hypa)：不另造框架，直接把 Claude Code 等代码智能体脚手架经五个工具接口接到机器人本体，配合自动合成的仿真环境训练，成功率 34.0%→64.7%。
- **智能体训练**
  - [TAM](#tam)：智能体强化学习为求稳而删梯度，会静默删掉「碰巧做对」的稀有成功、令长尾知识坍缩；把删除改成权重封顶，知识损减 50%–68%。
  - [MemSP](#memsp)：让一个模型分饰写记忆、提问、作答三个角色自博弈强化学习，只用原始多会话对话就训出长期记忆智能体，不再依赖人工标注问答对。
- **验证与数据**
  - [Jev](#jev)：把工具返回的日期、时间、金额预格式化为人类可读形式（显式写出星期几），廉价决策模型的幻觉检测准确率从 84% 升至 97.4%，成本仅 LLM 裁判的 1/90。
  - [SWE-Flip](#swe-flip)：把存量 SWE 修复实例中「补丁」与「测试」的角色互换，零成本造出测试生成任务，两任务联合训练使 SWE-bench Verified 提升 5.9 分。
- **热点延伸**：[GIFGen](#gifgen-gif)、[Chronicle](#chronicle)、[共同前瞻局部行动](#item-13)、[TerraWeld](#terraweld-3d)

## 对当前研究的启发

- **Awesome-RSI**
  - 延续｜[When Agents Can Rewrite Model Weights](#when-agents-can-rewrite-model-weights) 留下「权重编辑能否创造新能力」的问题：按其关闭 thinking、重试截断的重评协议复测编辑类提升主张，在留出新题上对比编辑前后增益。
  - 迁移｜从 [Constant Share](#constant-share) 把恒定份额停止规则用到自改进循环的终止决策：固定花 4% 调用预算做改进，对照跑满全程与停滞检测两种基线，比最终性能与总成本。
- **AgentEvolve**
  - 迁移｜从 [Agent Evolution](#agent-evolution) 把 Learning Loop 用到部署后优化环节：全量轨迹采集→失效归因→优化候选回归验证，配双版本基线对照，指标取固定评测集分差。
- **AgentTrainEvolve**
  - 迁移｜从 [TAM](#tam) 把权重封顶用到 RLVR 训练环节：替换框架里按重要性比删 token 梯度的操作，用闭卷知识题审计长尾知识损减，对照原框架复现 50–68% 减损。
- **MemoryEvolve**
  - 迁移｜从 [MemSP](#memsp) 把三角色自博弈用到记忆智能体训练环节：同一模型分饰写记忆、提问、作答，从自有原始对话日志训练记忆管理策略，省去人工 QA 标注。
- **SwarmEvolve**
  - 延续｜[NormGenesis-Evo](#normgenesis-evo) 留下「社会仿真是否真教会适应」的疑问：对 casevo 生成的对话数据跑打乱对照加盲评，统计与纯情景记忆基线的逐字重合率。
- **JevEvolve**
  - 迁移｜从 [Jev](#jev) 把表示层显式写出衍生事实用到决策模型输入预处理：把日期、时间、金额预格式化为人类可读形式，测幻觉检测准确率与裁判成本变化。
- **ResearchEvolve**
  - 延续｜[LLM新颖性评判受表面线索操纵](#llm) 留下「分得清新颖、分不清真伪」的局限：用真实未发表与编造发现做预注册对照审计自家评判器，再做表面精确线索去偏。
- **EvalEvolve**
  - 迁移｜从 [Beyond Warm Starts](#beyond-warm-starts) 把部署增益指标用到自改进评测环节：在不相交起点块上测候选部署后收益，替代发现期最优候选分数作排名依据。
- **PhysicalEvolve**
  - 迁移｜从 [Hypa](#hypa) 把 AutoRoboTask 环境合成用到仿真构建环节：环境代码交给 Coding Agent 生成并校验，极简接口暴露观测、隐藏特权信息，对比手工建环境成本。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-30/  

