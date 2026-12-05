# 2026-12-05 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **训练进化**
  - [AgentEvolver](#agentevolver)：联合自主出题、经验引导探索和轨迹贡献归因，减少智能体训练对人工任务与随机试错的依赖。
  - [EviPilot](#evipilot)：以可验证奖励训练智能体主动取证并按执行反馈纠错，无需昂贵仿真轨迹也能学习具身执行。
  - [GPL](#gpl)：构造仅屏幕状态不同的反事实样本，迫使智能体读取当前界面再行动，使OSWorld成功率最高提升10.4个百分点。
- **环境合成**
  - [Harbor](#harbor)：用门禁测试、行为探针和隔离判分器验收合成任务，避免强化学习环境把作弊捷径当成成功。
  - [USDCraft v2](#usdcraft-v2)：把资产部件及物理约束写成可检查程序，并将失败修复沉淀为规则，解决仿真资产反复失效的问题。
- **经验协作**
  - [EvoMap](#evomap)：让智能体以“经验基因”传播解法并去中心化组队，降低大规模协作的调度成本和重复犯错。
- **可信执行**
  - [Lean](#lean)：用独立小内核检查AI或人工生成的证明，使不可靠的搜索过程也能交付机器可验证的数学结论。
  - [PrismGuard](#prismguard)：持续保存跨工具调用的风险状态，并将风险识别与拦截策略分离，减少长任务中的误拦和漏拦。
- **长程评测**
  - [WBench-Long](#wbench-long)：用逆动作和延时重访测试小时级交互，暴露短测无法发现的控制漂移与地点遗忘。
  - [PuzzleMixEscape](#puzzlemixescape)：用交互式3D密室分别测探索、推理和执行，并以证据记忆定位长任务失败来源。
  - [ScreenSpot-Efficiency](#screenspot-efficiency-gui)：按每项任务的人类耗时校准准确率与延迟，避免GUI智能体只追求点得准却响应过慢。
- **程序化感知**
  - [Agentic Geometric Perception](#agentic-geometric-perception)：让编码智能体为每个视觉样本现场编写并执行推理程序，突破固定流程，准确率最高提升5.8倍。
- **产业落地**
  - [Cognition](#cognition)：把Devin扩展为持续承担开发、维护和安全工作的企业智能体体系，以可验收交付替代单次代码生成。
  - [Personal Agent](#personal-agent)：以履约、平台权限、算力和隐私四项约束解释个人智能体商业化受阻，并指向最小可撤销授权。
- **热点延伸**：[SWM2](#swm2)、[AnyFlow 2.0](#anyflow-2-0)、[Passive VLMs](#passive-vlms)

## 对当前研究的启发
- **AgentTrainEvolve**
  - 迁移｜从 [AgentEvolver](#agentevolver) 把任务生成、经验导航和贡献归因用于训练课程：逐项消融，比较成功率与环境交互次数。
  - 迁移｜从 [GPL](#gpl) 把反事实屏幕配对用于GUI训练：固定指令并替换关键状态，测状态敏感度与OSWorld成功率。
- **EnvironmentEvolve**
  - 迁移｜从 [Harbor](#harbor) 把门禁、行为探针和隔离判分用于环境验收：统计不可运行率、误判率与作弊通过率。
  - 延续｜[Harbor](#harbor) 留下主观任务依赖LLM裁判的问题：加入双裁判与对抗智能体，评估误接受率和奖励攻击率。
- **AgentEvolve**
  - 迁移｜从 [EvoMap](#evomap) 把经验基因用于技能库：按任务签名去重并按收益淘汰，对比中心调度的成本与复用率。
- **PhysicalEvolve**
  - 迁移｜从 [EviPilot](#evipilot) 把持久代码工作区和可验证奖励用于具身后训练：记录取证、纠错次数与真机成功率。
  - 延续｜[WBench-Long](#wbench-long) 留下小时级控制漂移与地点遗忘：对比全历史和检索记忆，测转向一致率与重访率。
- **LogicEvolve**
  - 迁移｜从 [Lean](#lean) 把小内核验收用于证明智能体：搜索器只产证明项，独立检查通过率及命题形式化错误。
- **SafetyEvolve**
  - 迁移｜从 [PrismGuard](#prismguard) 把有状态风险信号用于工具入口：回放长轨迹，测漏拦率、误拦率和额外时延。
- **Groom**
  - 延续｜[ScreenSpot-Efficiency](#screenspot-efficiency-gui) 留下硬件改变效率排名的问题：跨GPU扫描视觉词元预算，报告H-GATE与时延。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-05/  

