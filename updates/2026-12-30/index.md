# 2026-12-30 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **自动化科研**
  - [Flint](#flint)：自动化 AI 科研系统 4 个月从零训出 400 亿参数、可在苹果电脑离线运行的开源编程模型，证明「AI 自己做研发」的完整管线已跑通
- **智能体自进化**
  - [Agent Evolution](#agent-evolution)：阿里云上线企业 Agent 自进化引擎，不改代码、靠「采集运行轨迹—定位失败原因—改完做回归验证」的闭环持续变强，实测评分从约 55 分稳定到 85 分
  - [SpeedCUA](#speedcua)：让 4B 小模型当操作手、27B 大模型当监督者交替自博弈训练，计算机操作 Agent 的反应速度终于跟得上实时界面
- **评测基准**
  - [C2A-Kernel-Bench](#c2a-kernel-bench)：新基准要求编码 Agent 在固定时间预算内把代码从能跑持续优化到更快，发现通过率相同的 Agent 最终速度差距悬殊——只看对错的评测会埋没真实差距
- **长期记忆**
  - [FileMem](#filemem)：把个人文件记成粗细多层、答案需要细节时再回查原文，文件问答 F1 比 ChatGPT Desktop 翻倍
- **奖励与监督**
  - [Decision Assistants](#decision-assistants)：训练模型预测任意行动的后果，用「读者读完预测能否答对可验证问题」当奖励，以 50 倍低的成本胜过 Claude Opus 5.5
  - [Code2Pref](#code2pref)：用可编辑的视觉程序自动生成「只差一处属性」的偏好数据对，替代昂贵人工标注，训出的奖励模型在 5 个基准上追平或超过最强开源对手
- **测试时优化**
  - [ContrastFlow](#contrastflow)：发现机器人通才策略其实「看见了」正确物体却没用来出动作，测试时遮住它造反例做对比，免训练提升 5 个模型
- **实时语音**
  - [LLaDA3.0-Live](#llada3-0-live)：把听、说、后台派活对齐到同一条时间轴，语音助手能被自然打断（600 毫秒内响应）同时继续干活
- **热点延伸**：[GIFGen](#gifgen-gif)、[Chronicle](#chronicle)

## 对当前研究的启发

- **AgentEvolve**
  - 迁移｜从 [Agent Evolution](#agent-evolution) 把 Learning Loop 的「全量轨迹采集—失效归因—候选回归验证—双基线对照」用到部署后自进化管线：不改代码沉淀纠错规则，统计规则留存率与任务成功率
  - 延续｜[Agent Evolution](#agent-evolution) 留下「企业是否准备好拥抱永远在迭代的智能形态」的问题：在数月期部署实验中跟踪每条沉淀规则的存活率与引发回归率，对照一次性调优的 Agent
- **AgentTrainEvolve**
  - 迁移｜从 [SpeedCUA](#speedcua) 把「冻结一方交替更新＋共享步数奖励」用到多轮 Agentic RL：让小执行模型与监督模型内化分工，用 Realtime-Bench 画速度—成功率曲线
- **JevEvolve**
  - 迁移｜从 [SpeedCUA](#speedcua) 把异构大小模型的自博弈分工训练用到快慢模型路由：检验训出的隐式分工能否替代显式编排、压低单步决策延迟
- **InfraEvolve**
  - 迁移｜从 [C2A-Kernel-Bench](#c2a-kernel-bench) 把「首次通过时间＋预算内持续加速比」用到内核进化闭环的保留判据：在 115 个真实任务上以持续提速而非通过率决定去留
- **EvalEvolve**
  - 延续｜[C2A-Kernel-Bench](#c2a-kernel-bench) 留下「通过率相同的智能体为何最终性能悬殊」的问题：在其任务上归因轨迹差异，对比探索广度与反馈利用率，指标用预算内加速比
- **MemoryEvolve**
  - 迁移｜从 [FileMem](#filemem) 把多保真度存储＋按需回查用到记忆压缩巩固环节：按声明类型判证据是否充分，不足时在成本预算内回查源文件并统计证据支撑率
- **PersonalEvolve**
  - 迁移｜从 [FileMem](#filemem) 把多保真度文件观察存储用到个人 Agent 记忆构建：粗摘要供检索、答细节时受控回查原文，与单层摘要记忆对照评 F1 与开销
- **DataEvolve**
  - 迁移｜从 [Code2Pref](#code2pref) 把「程序受控编辑生成偏好对＋代码视觉双重校验」用到奖励模型数据合成：对目标失败模式做最小属性编辑，自动构造并验证对照样本
- **RobotEvolve**
  - 迁移｜从 [ContrastFlow](#contrastflow) 把「测试时遮蔽注意力定位区构造负参考」用到 VLA 部署：在 π_0.5 类流式通才策略上零训练测分布外与精细操作成功率
- **HumanEvolve**
  - 迁移｜从 [Decision Assistants](#decision-assistants) 把读者结果奖励用到长文本预测的监督：让读者模型基于预测答可验证问题，以答对率锚定输出质量，替代人工评分

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-30/  

