# 2026-12-16 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **基础设施进化**
  - [RSI for Infra](#rsi-for-infra)：用“生成代码—实机测试—性能反馈”闭环替代人工调优异构芯片算子，最高加速4.35倍。
- **具身进化**
  - [WB-RSI](#wb-rsi)：用世界模型预演、失败守卫和技能记忆解决机器人部署后难以持续学习的问题，冻结权重仍达90%真机成功率。
- **热点延伸**：[SOTA 日报](#sota)、[软件企业价值](#item-4)

## 对当前研究的启发
- **InfraEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把实机性能反馈用于算子搜索：以正确性为门槛，按吞吐、时延和显存择优保留实现。
- **CodeEvolve**
  - 迁移｜从 [RSI for Infra](#rsi-for-infra) 把真实硬件测试接入程序进化：固定模型与芯片，对比无反馈搜索的加速比和有效候选率。
- **AgentEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把成功轨迹沉淀为冻结权重的技能库：按场景检索复用，并统计复用前后成功率与探索次数。
- **RobotEvolve**
  - 迁移｜从 [WB-RSI](#wb-rsi) 把世界模型预演和失败守卫置于真机执行前：对比直接执行的成功率、碰撞率和恢复耗时。
- **PhysicalEvolve**
  - 延续｜[WB-RSI](#wb-rsi) 未验证长期经验累积是否稳定：连续部署百轮，对比固定记忆与淘汰记忆的成功率和错误复发率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-16/  

