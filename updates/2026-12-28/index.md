# 2026-12-28 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **RL 后训练**
  - [RL 后训练综述](#rl-rlhf-kimi-k3)：系统讲清五年间强化学习后训练每次换算法的动因——奖励由人工打分换成程序可自动验证的信号，奖励模型、价值网络等独立部件被逐个砍掉，最终直接用长程工具调用任务的完成度来训练 Agent。
- **物理智能**
  - [Sai RSI Agent](#sai-rsi-agent)：让机器人不靠人工示范、在仿真中自主试错进化——只需任务目标、环境和成功标准，成功经验按「具体策略—通用技能—学习方法」三层递归沉淀复用，且不经云端直接在机器人本体上运行，双臂任务（RoboTwin 2.0）成功率达 94.8%。
- **热点延伸**：[NYT Strands](#nyt-strands)

## 对当前研究的启发

- **AgentTrainEvolve**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把 rl_walk.py 用到配方选型环节：新算法先在 10 万参数小模型上同预算对比各家损失实现，胜者再上大模型验证
  - 延续｜[RL 后训练综述](#rl-rlhf-kimi-k3) 的损失对比仅在 10 万参数模型上做过：在 7B 模型复现 RLHF/DPO/GRPO 同预算对比，检验小模型结论能否外推到真实训练规模
- **EvolveLRM**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把「奖励换成程序可验证信号、逐个砍掉 critic」的演进判断用到方向选择：优先实验轨迹级可验证奖励、无 critic 配方在推理任务上的增益
- **EvolveLLM**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把「奖励来源分人工偏好、模型自评、程序验证三档」用到方法谱系梳理：按此轴重排自改进方法，定位仍依赖自评奖励的空白区
- **RobotEvolve**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把策略/技能/元三层自进化框架用到数据回灌环节：以 RoboTwin 2.0、LIBERO 为基线，对比分层经验沉淀与扁平轨迹回放的增益
  - 延续｜[Sai RSI Agent](#sai-rsi-agent) 声称方法层经验可跨域复用、具体策略不可迁移但未给实验：设计机器人操作与自动驾驶双域实验，分离两类经验的迁移增益
- **RSI创业**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把「零云端端侧运行」主张用到商业化路径分析：对比端侧自进化与云端回灌两路线的算力成本与数据隐私卖点
- **Evolve应用**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把 RoboTwin 2.0 成功率 94.8% 等量化成绩用到落地成效对比：纳入产业自进化系统成果表，并标注零云端端侧部署条件

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-28/  

