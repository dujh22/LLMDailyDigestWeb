# 2026-12-28 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **形式化证明**
  - [OpenAI](#openai-bsd)：称其未发布模型为绕开数论界百年没啃动的「全局延拓」死结，自创一整套全新数学理论，完整证明千禧年难题强 BSD 猜想并附数百万行机器可查的 Lean 代码，克雷研究所仍在核验、奖金未发。
- **RL 后训练**
  - [RL 后训练综述](#rl-rlhf-kimi-k3)：梳理 2022–2026 五阶段演进——奖励从「人类打分」换成「程序自动判对错」，训练管线先后砍掉奖励模型与 critic，最终直接奖励长程工具调用轨迹的完成度。
- **物理智能**
  - [Sai RSI Agent](#sai-rsi-agent)：机器人不靠人类示范，在仿真里按「任务目标+成功标准」自主试错并分策略/技能/元三层递归进化，零云端端侧运行，RoboTwin 2.0 双臂任务成功率 94.8%。
- **热点延伸**：[NYT Strands](#nyt-strands)

## 对当前研究的启发

- **EvolveLRM**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把 rl_walk.py 小模型并排跑各家损失的写法用到配方快速验证环节：10 万参数模型复现 RLHF/DPO/GRPO，以收敛速度与最终奖励对比差异。
- **AgentTrainEvolve**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把「奖励直接评长程轨迹、砍掉 critic」的 Agentic RL 配方用到训练框架选型：对比 GRPO 与带 critic 的 PPO，看训练稳定性与多轮任务成功率。
- **EvolveLLM**
  - 迁移｜从 [RL 后训练综述](#rl-rlhf-kimi-k3) 把「逐年去掉奖励模型、critic 等独立部件」的精简路线用到自进化闭环设计：盘点依赖外部模型的环节，逐个换自评判信号并测性能保持率。
- **RobotEvolve**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把策略/技能/元三层递归自进化结构用到经验回灌管线：逐层消融测跨任务复用率与成功率，以 RoboTwin 2.0 的 94.8% 为对比基线。
- **GeneralizeEvolve**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把「方法层经验可跨域复用、具体策略不可迁移」的分层假设用到跨域评测设计：同一元技能搬入新任务域，对比直接搬策略，量化两层迁移差距。
- **RSI创业**
  - 迁移｜从 [Sai RSI Agent](#sai-rsi-agent) 把「可验证经验+零云端端侧」双卖点用到初创分类环节：按验证信号来源与部署位置给已收录 RSI 公司归类，更新生态位判断。
- **ResearchEvolve**
  - 迁移｜从 [OpenAI](#openai-bsd) 把「不硬解原问题、自创新理论绕道」的思路用到假设生成环节：既有框架搜索失败时允许 AI Scientist 新建中间概念再验证，对比解题率与新颖性评分。
- **Evolve应用**
  - 延续｜[OpenAI](#openai-bsd) 留下「形式验证通过≠学界最终认可」的信任缺口：把已收录 AI 科研成果按机器可查证明/第三方复验/同行评审三级归类，跟踪克雷所裁决作案例。
- **MonitorEvolve**
  - 延续｜[OpenAI](#openai-bsd) 留下「Lean 只保证推导无误、不排除概念与前提出错」的审查盲区：给 AI 重大产出加前提层复核，由独立模型重推关键定义，以问题发现数对比仅形式验证。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-28/  

