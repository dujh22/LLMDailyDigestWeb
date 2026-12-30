# 2026-12-30 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **自动科研**
  - [Flint](#flint)：让自动化 AI 研究系统自己跑通架构搜索、训练、算子融合整条研发线，4 个月从零训出可在苹果电脑离线运行的 40B 编程模型，小团队自研基座成为可能。
  - [朗兰兹纲领](#item-16)：匿名者 1816 万行 Lean 代码与北大 2596 页论文双路宣称攻克数学「大一统」核心，逻辑链机器可全查、前提是否符合原猜想仍需人复核。

- **产业落地**
  - [Agent Evolution](#agent-evolution)：阿里云上线企业级自进化引擎，采集全量轨迹、归因失效原因、回归验证候选优化，企业不改代码持续优化 Agent，示例评分 55→85 分。
  - [Hypa](#hypa)：不另训机器人模型，直接复用 Claude Code 等代码智能体脚手架、经五个工具接口驱动本体，配合仿真与轨迹合成，成功率 34.0%→64.7%。

- **群体协作**
  - [SMAT](#smat)：把招人、改规则、定分工的权利下放给一线智能体成员，团队结构随任务自发生长而非预设编排，3 小时构建的求解器跑赢 SMT 世界冠军。

- **自改进机制**
  - [Cadence](#cadence)：把可改写对象（技能库、策略手册）与验收规则拆成独立对象、新版须严格胜出旧版才晋升，让冻结模型的智能体安全地递归自改进，Minecraft 4.00→4.88。
  - [Constant Share](#constant-share)：不看任何运行分数、固定花 4% 调用预算做改进的停止规则，被证明最坏情况下不输任何自适应规则，解决自我改进不知何时停。

- **权重改造**
  - [wsp-compiler](#wsp-compiler)：把权重改造当编译问题，用确定性拼接、剪枝操作取代闭源 LLM 试错改权重，WeightBench 均分 0.962、零干扰零前向传播。
  - [When Agents Can Rewrite Model Weights](#when-agents-can-rewrite-model-weights)：关 thinking、重试截断回答后公平重测，智能体改权重的提升大多消失——能修复既有行为，难以创造新推理能力。

- **改进闭环**
  - [ReAscent](#reascent)：诊断出 RL 自改进停涨的根源是学新解忘旧解，每轮先蒸馏继承上代策略、再用 GRPO 探索新解，多轮突破单次 RL 平台期。
  - [FastRSI](#fastrsi)：发现闭环自改进的瓶颈是改动生效的物理成本，把分钟级冷重启重构为秒级引擎世代替换并复用常驻权重，试错快 2.26 倍、吞吐最高提升 42.9%。

- **评测审计**
  - [Beyond Warm Starts](#beyond-warm-starts)：证明以最优候选评估自我改进智能体有误导性——发现阶段占优的模型部署增益反而更少，应改看不相交起点上的部署收益。

- **记忆内化**
  - [MemDist](#memdist)：让冻结模型挂记忆库当教师、只蒸馏其超出父模型的优势轨迹再剥离记忆，把外挂经验内化进权重，比 GRPO 省 50-74% GPU 时。

- **缓存架构**
  - [QuadScan](#quadscan)：用四叉树递归摘要层替换多数全局注意力层、仅保留少量全局层，混合模型困惑度反超全稠密（55.89 vs 70.78），KV 缓存仅约 1/12。

- **快决策**
  - [Jev](#jev)：决策模型检测幻觉的瓶颈在输入表示，把工具结果中的日期、时间、金额显式写成人类可读形式（含星期几、本地时间），准确率 84%→97.4%、成本仅 LLM 裁判 1/90。

- **热点延伸**：[GIFGen](#gifgen-gif)、[Chronicle](#chronicle)、[共同前瞻局部行动](#item-13)、[TerraWeld](#terraweld-3d)

## 对当前研究的启发

- **Awesome-RSI**
  - 延续｜[When Agents Can Rewrite Model Weights](#when-agents-can-rewrite-model-weights) 留下「梯度更新间由智能体修复检查点」未验证：在两轮 RL 间注入故障，对比智能体修复/重训/不处理，以近期增益保持率为指标。
  - 迁移｜从 [Constant Share](#constant-share) 把固定份额停止规则用到自改进流水线的预算分配：固定 4% 调用做改进，与跑满全程、停滞检测对比部署增益。

- **AgentEvolve**
  - 迁移｜从 [Cadence](#cadence) 把「可改写对象与验收规则分离、严格胜出才晋升」用到技能库演化环节：每次改写绑定封存的回归测试集，不过测不入库。

- **AgentTrainEvolve**
  - 延续｜[ReAscent](#reascent) 留下「多轮 RL 平台期源于遗忘追上习得」：在多轮智能体 RL 中对比纯迭代与「蒸馏继承+GRPO 探索」交替，指标为平台期出现轮数与旧任务保持率。

- **MemoryEvolve**
  - 迁移｜从 [MemDist](#memdist) 把「记忆教师→优势轨迹→去记忆蒸馏」三段机制用到记忆系统评测环节：检验沉淀经验能否内化为无记忆也稳定的能力并核算 GPU 成本。

- **CacheEvolve**
  - 延续｜[QuadScan](#quadscan) 留下「长输入外推不及全树、三方对比仅单 seed 小规模」：多 seed 复现稠密/全树/混合对比，在长输入外推任务上测困惑度与缓存占用。

- **JevEvolve**
  - 迁移｜从 [Jev](#jev) 把「表示层显式写出星期几、本地时间等衍生事实」用到快决策输入预处理：工具结果先格式化再交决策模型，以幻觉检测准确率与成本对比 LLM 裁判。

- **InfraEvolve**
  - 迁移｜从 [FastRSI](#fastrsi) 把「世代替换＋虚拟时钟重放＋独立进程认证」用到引擎自改进闭环：调度器与内核改动秒级试错，以试错吞吐与认证通过率对比冷重启。

- **PhysicalEvolve**
  - 延续｜[Hypa](#hypa) 留下「仿真提升仅是泛化真机的必要条件」：去除特权信息后在高保真仿真复现 34.0%→64.7% 增益、量化退化幅度，待其开源 RUA 框架后作对比基线。

- **EvalEvolve**
  - 迁移｜从 [Beyond Warm Starts](#beyond-warm-starts) 把部署增益评测用到自改进智能体评测环节：以不相交起点块上的部署收益替代最优候选分数，复测既有结论排名是否翻转。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-30/  

