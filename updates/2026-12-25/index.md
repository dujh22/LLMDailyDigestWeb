# 2026-12-25 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **模型发布**
  - [Agent-Venus](#agent-venus-moe)：把安全做成训练时的反事实检验信号而非事后补丁，6B 激活参数的 MoE 智能体在 18/20 能力基准与 10 项安全基准上同时领先所有基线。
- **具身智能**
  - [LightManip-0](#lightmanip-0-token)：把机器人动作编码为离散 Token、用一套自回归模型统一训练，零样本直接操控机械臂、机器狗与人形机器人，跨本体成功率为最强基线的 2.2 倍。
  - [WorldRUA](#worldrua)：让零样本机器人先在自建世界模型里「排练」每个动作、只把认证安全的步骤放上真机，避免真机反复试错，RoboTwin 成功率 90.6%。
- **智能体评测**
  - [LiveGeneBench](#livegenebench)：把智能体的知识封锁在 2022 年前、考题全来自其后发表的论文，检验它能否独立完成基因发现，最强系统仅通过 53.8%，证据齐备也难做出机制解释。
  - [EmbodiGrade](#embodigrade)：把机器人泛化拆成 10 个受控维度分别评测，发现新物体位置与动作最难、感知扰动最易，且只测「预测轨迹误差」就能预判真机排名（相关性超 0.9）。
  - [WebsiteBench](#websitebench)：让智能体只凭浏览器探索（不给源码）复刻 70 个全栈网站，4.7 万隐藏测试下最强模型仅通过 26.1%，有状态的交互流程几乎全败。
  - [See2Work](#see2work)：用 120 个从看材料到交付专业成品的真实任务评测智能体，模型大多部分达标（46%–69%）却极少全部达标（≤11.7%），单点回答不等于完整工作能力。
- **训练优化**
  - [DiGPro](#digpro)：发现持续微调的遗忘源于新任务梯度集中在旧任务敏感参数上，把更新投影到近期梯度主导方向之外即可缓解，且无需旧任务数据。
  - [Confucius4-T3PO](#confucius4-t3po)：训练「既要快又要好」的同声翻译时，固定权重的奖励会让模型抢跑降质，改为按质量分层的 Pareto 排序后，低时延下仍达 85.65 COMET。
- **热点延伸**：[OneFlow](#oneflow)、[Touch-AoE](#touch-aoe)、[ZPressor++](#zpressor)

## 对当前研究的启发

- **RobotEvolve**
  - 迁移｜从 [WorldRUA](#worldrua) 把「世界模型内排练＋安全步认证」用到零样本操作的执行环节：每步先在场景级持久世界模型里模拟后果，仅放行认证通过的动作上真机。
  - 延续｜[LightManip-0](#lightmanip-0-token) 留下「公测失败案例回灌下一轮预训练」的数据飞轮：接入公测收集自家任务失败样本，统计跨本体成功率与失败模式作为回灌素材。
- **EvalEvolve**
  - 迁移｜从 [EmbodiGrade](#embodigrade) 把开环 IWDE 位移误差指标用到具身评测降本环节：只测预测轨迹误差，验证其与真机闭环排名的相关性能否复现 0.9。
  - 迁移｜从 [LiveGeneBench](#livegenebench) 把知识截止封锁沙箱用到抗污染基准构建：任务从模型截止日后的新文献生成、运行时屏蔽其后知识，测前瞻能力。
- **ResearchEvolve**
  - 延续｜[LiveGeneBench](#livegenebench) 留下「预测命中与机制证明可分离、证据齐备仍难因果解释」的断点：按证据完备度分档消融，定位智能体卡在证据整合还是因果推断。
- **SafetyEvolve**
  - 迁移｜从 [Agent-Venus](#agent-venus-moe) 把反事实安全控制用到攻防自博弈训练环节：以「移除意图/证据/权限后输出是否改变」为安全奖励，与能力奖励联合优化。
- **Awesome-RSI**
  - 延续｜[Agent-Venus](#agent-venus-moe) 留下「多轮递归自我改进后安全是否守住边界」未验证的问题：追踪其迭代版本能力与安全基准分数的联合曲线，检验是否出现安全退化。
- **EvolveLRM**
  - 迁移｜从 [Confucius4-T3PO](#confucius4-t3po) 把 Satisficing Pareto Advantage 用到 RLVR 奖励设计：质量作分层约束、层内自由调次目标权重，对比固定权重标量奖励的捷径行为率。
- **GeneralizeEvolve**
  - 迁移｜从 [DiGPro](#digpro) 把主导方向梯度投影用到持续微调防遗忘环节：对近期梯度做主成分分解并衰减主导方向更新，不回访旧数据测旧任务保持率。
- **EvolveLLM**
  - 迁移｜从 [DiGPro](#digpro) 把梯度集中度诊断用到多轮自迭代训练监测：每轮微调后测新任务梯度在旧任务敏感方向的集中度，作为遗忘与崩溃的早期预警。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-25/  

