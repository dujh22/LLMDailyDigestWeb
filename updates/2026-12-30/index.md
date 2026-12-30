# 2026-12-30 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **自进化落地**
  - [Flint](#flint)：由“自动化 AI 科研系统”从零训 4 个月得到的 400 亿参数开源编程模型，能在苹果电脑上离线跑编程智能体，证明 AI 能独立跑通模型研发全流程。
  - [Agent Evolution](#agent-evolution)：阿里云百炼的自进化引擎让企业 Agent 不改代码持续变强——自动采集执行记录、归因失败原因、每次优化先回归验证再上线，客服 Agent 评分从 55 升至稳定 85。

- **训练与评测**
  - [SpeedCUA](#speedcua)：40 亿参数小模型当“手”执行、270 亿参数大模型当“眼”监督，靠交替自博弈训练把分工内化进参数，让电脑操作智能体既能实时响应又能把任务做好。
  - [C2A-Kernel-Bench](#c2a-kernel-bench)：给编码智能体的基准不只考“跑没跑通”，还测固定时间预算内“能持续提速多少”：通过率相同的智能体最终性能差距悬殊，对错评测掩盖了能力差距。

- **记忆与数据**
  - [FileMem](#filemem)：个人文件按粗细两个版本存储——检索用粗版、回答用细版，答案缺证据时才回查原文，省钱又不丢细节，File F1 较 ChatGPT Desktop 翻倍。
  - [Code2Pref](#code2pref)：把图像改写成可编辑代码，靠改代码生成“两张图哪个更好”的训练数据，替代昂贵人工标注，训出的判别模型在 5 个基准上追平或超越领先开源模型。

- **测试时与决策**
  - [ContrastFlow](#contrastflow)：通用机器人策略的注意力其实已看到正确视觉位置，只是动作没用上；部署时遮住该位置构造反例对照，无需再训练就提升了全部 5 个模型。
  - [Decision Assistants](#decision-assistants)：训练模型用自然语言预测任意行动的后果，借“读者答题”把无法验证的长文本锚定到真实世界结果上，以 1/50 成本击败 Claude Opus 5.5。

- **热点延伸**：[GIFGen](#gifgen-gif)、[Chronicle](#chronicle)、[共享预测大脑](#item-13)、[TerraWeld](#terraweld-3d)

## 对当前研究的启发

- **ResearchEvolve**
  - 迁移｜从 [Flint](#flint) 把 Eureka Machine 三步配方（自动架构搜索、4 比特输出层加离线自蒸馏、面向特定芯片算子融合）用到自动模型训练流程：让智能体自己搜架构、量化蒸馏、在目标芯片上端到端验证。

- **AgentEvolve**
  - 迁移｜从 [Agent Evolution](#agent-evolution) 把 Learning Loop 四步（全量轨迹采集、失效归因、优化候选树回归验证、基线双版本对照）用到部署后自进化闭环：把失败纠错沉淀为可复用规则、回归通过后再上线。
  - 延续｜[Agent Evolution](#agent-evolution) 留下“企业是否准备好拥抱永远在迭代的智能”未答：在有真实流量的 Agent 上并行跑自进化模式与冻结基线，对比答题质量、失败复发率与维护成本。

- **AgentTrainEvolve**
  - 迁移｜从 [SpeedCUA](#speedcua) 把“冻结一方交替更新、共享步数奖励”的非对称自博弈用到多轮 Agentic RL：让大小模型靠共享奖励把快慢分工内化进参数，替代阻塞式编排。

- **JevEvolve**
  - 迁移｜从 [SpeedCUA](#speedcua) 把 4B 执行器加 27B 监督器的共享奖励自博弈用到快决策模型训练：让小打分模型接管高频动作选择，把决策延迟压到实时交互水平。

- **EvalEvolve**
  - 迁移｜从 [C2A-Kernel-Bench](#c2a-kernel-bench) 把“首次通过时间加预算内持续加速比”双指标用到编码智能体基准设计：通过率之外补画预算内持续优化曲线，暴露同通过率掩盖的能力差。

- **InfraEvolve**
  - 迁移｜从 [C2A-Kernel-Bench](#c2a-kernel-bench) 把 115 个真实 NPU 任务及其协议用到内核进化闭环：让 Agent 在昇腾硬件上持续提改动，实测加速比胜过基线才保留。

- **MemoryEvolve**
  - 迁移｜从 [FileMem](#filemem) 把多保真度观察存储加“声明资格判定后受控回查”用到记忆写入与检索两步：写入存粗版，检索时声明缺证据才回读源文件。

- **DataEvolve**
  - 迁移｜从 [Code2Pref](#code2pref) 把“程序受控编辑生成偏好对加代码与视觉双重校验”用到合成数据：以可编辑代码表示替代直接采样，让偏好差异在代码层面可精确控制。

- **RobotEvolve**
  - 迁移｜从 [ContrastFlow](#contrastflow) 把测试时遮蔽注意力区域构造负参考并放大流速度对比用到 VLA 部署：直接套在 π_0.5、Cosmos 动作生成流程上，零训练成本提升分布外与精细操作。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-30/  

