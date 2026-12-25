# 2026-12-25 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **模型发布**
  - [Agent-Venus](#agent-venus-moe)：把安全约束（对意图、证据、权限的反事实控制）当训练信号而非事后补丁，与能力联合训练出的 6B 激活 MoE 智能体在 18/20 能力基准和 10 项安全基准上同时领先所有基线。
- **具身智能**
  - [LightManip-0](#lightmanip-0-token)：把机器人动作离散成 Token、用一套自回归模型统一训练，同一套模型零样本操控机械臂、机器狗与人形机器人，跨本体成功率是最强基线的 2.2 倍。
  - [WorldRUA](#worldrua)：让机器人先在内置世界模型里排练、只把认证安全的步骤放到真机执行，免去零样本操作的真机试错，RoboTwin 成功率 90.6%。
  - [EmbodiGrade](#embodigrade)：把机器人泛化拆成 10 个可控维度分别测，发现新物体位置和动作最难泛化，且便宜的开环位移误差就能预测闭环排名（相关性超 0.9）。
- **智能体评测**
  - [LiveGeneBench](#livegenebench)：只许用 2022 年前知识、考题全部来自此后最新文献，首次量化智能体独立做出新科学发现的能力——最强系统也只通过 53.8%。
  - [WebsiteBench](#websitebench)：只给浏览器访问不给源码，让智能体复刻 70 个专家级全栈网站并用 4.7 万隐藏测试判分，最强模型通过率仅 26.1%，有状态交互几乎全败。
  - [See2Work](#see2work)：用 120 个「看材料、交成品」的真实工作任务评测智能体，模型多能部分达标（46%–69%）却几乎不能全面达标（≤11.7%）。
- **强化学习**
  - [Confucius4-T3PO](#confucius4-t3po)：同声翻译强化学习常用固定权重混合质量与时延，模型会牺牲质量抢时延；改为质量优先的帕累托分层排序后，低时延下仍达 85.65 COMET。
- **热点延伸**：[OneFlow](#oneflow)、[Touch-AoE](#touch-aoe)、[ZPressor++](#zpressor)

## 对当前研究的启发

- **RobotEvolve**
  - 迁移｜从 [WorldRUA](#worldrua) 把「世界模型内排练+安全步认证」用到 sim-to-real 验证环节：任务先在持久世界模型里排练，只执行认证通过的动作，统计真机试错次数降幅。
  - 延续｜[LightManip-0](#lightmanip-0-token) 留下公测反馈回灌的数据飞轮：采集跨本体执行失败案例回灌预训练与对齐，对比回灌前后跨本体成功率。
- **EvalEvolve**
  - 迁移｜从 [LiveGeneBench](#livegenebench) 把「知识时间封锁沙箱+文献流出题」用到抗污染基准构建：题目只取知识截止后的真实发现，沙箱运行，对比静态基准成绩虚高。
  - 迁移｜从 [EmbodiGrade](#embodigrade) 把 IWDE 开环指标用到具身评测环节：用开环位移误差预估闭环排名，验证相关性后替代昂贵的真机闭环测试。
- **ResearchEvolve**
  - 延续｜[LiveGeneBench](#livegenebench) 留下「证据齐备仍难做因果解释」的短板：给智能体补齐原始证据单测机制解释能力，与纯预测命中对比，量化两类科研能力差距。
- **SafetyEvolve**
  - 迁移｜从 [Agent-Venus](#agent-venus-moe) 把反事实安全控制用到安全训练环节：把安全做成对意图、证据、权限的反事实信号与能力联合训练，对比事后对齐的安全税。
- **Awesome-RSI**
  - 迁移｜从 [Agent-Venus](#agent-venus-moe) 把「环境-脚手架-监督协同演化」三引擎递归自改进用到 RSI 闭环设计：在同一可执行环境上迭代改进，检验能力与安全能否同步提升。
- **EvolveLRM**
  - 迁移｜从 [Confucius4-T3PO](#confucius4-t3po) 把 Satisficing Pareto Advantage 用到多目标 RL 奖励设计：以质量为约束按帕累托分层排序轨迹，替代固定权重标量奖励，看捷径行为是否消失。
- **NewModel**
  - 迁移｜从 [Agent-Venus](#agent-venus-moe) 把 6B 激活 MoE 智能体部署为长程任务基座：跑能力与安全两套基准与现用基座对比，判断小激活参数能否胜任智能体底座。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-25/  

