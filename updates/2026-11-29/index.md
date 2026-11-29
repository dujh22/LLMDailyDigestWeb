# 2026-11-29 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **训练系统**
  - [801](#801)：用可验证的小闭环持续修复数据、训练配方与基础设施，避免前沿预训练因无法反复重跑而停滞。
  - [Xing4.1-Preview](#xing4-1-preview)：联合适配模型结构、通信分片与算子调度，在8192张昇腾910C上训练出285B长程智能体模型。

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [801](#801) 把“假设—改动—验证”轨迹用到RSI闭环：记录每次系统修改、收益与回滚条件
- **DataEvolve**
  - 延续｜[801](#801) 未分离数据与训练配方贡献：做2×2消融，以损失、下游分数和数据效率归因
- **InfraEvolve**
  - 迁移｜从 [Xing4.1-Preview](#xing4-1-preview) 把软硬件联合适配用于昇腾调优：联合搜索分片、稀疏注意力与算子调度
  - 延续｜[Xing4.1-Preview](#xing4-1-preview) 放大后误差累积：逐层对齐千亿与万亿模型的激活、梯度和输出
- **EvolveLLM**
  - 延续｜[801](#801) 缺少完整后训练与多种子复验：统一SFT、RL预算，对比均值、方差与分布外泛化

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-11-29/  

