# 2026-12-31 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **递归自改进**
  - [ForgeTrain](#forgetrain-ai)：面壁让 AI 自己编写大模型预训练框架，部分场景性能比人类专家版高 15%~20%，已投入 MiniCPM 5 的生产级预训练。
- **评测基准**
  - [RSI-Index](#rsi-index)：用任务级归一化加难度加权，把 13 个割裂基准合成单一百分制指数，模型的递归自我改进能力首次可跨模型统一比较。
  - [AI无限竞技场](#item-1)：B 站 UP 主用「做题难、核验简单」的游戏化同题 PK 实测 135 款大模型，累计播放超 3 亿成「野生 AA 榜」，厂商拿它当内测反馈。
  - [CodeWorld-Bench](#codeworld-bench)：用参考程序渲染统一引导图，首次完整评测「智能体写场景代码到视频合成」全链路，发现视频生成器会忠实复现上游计划中的错误。
- **新模型发布**
  - [MiniCPM-o 5.5](#minicpm-o-5-5)：开源首个原生全双工全模态智能体模型，35B-A3B MoE 可本地跑在 iPad：听、说、看与调工具对齐到同一条时间线，干活不中断听觉。
  - [HyperCLOVA X OMNI](#hyperclova-x-omni)：NAVER 云多模态智能体模型，把运营方策略写进运行系统而非提示词，网页任务完成 88.3%、单任务仅 0.46 美分。
- **训练信号**
  - [RLVR高引Top10](#rlvr-top10)：盘点 2026 引用最高的 10 篇 RLVR 论文：同一模型在自己采样的轨迹上逐词自监督已成主流训练信号；随机奖励下 GRPO 仍涨 21.4 分，提示增益可能只是裁剪偏置。
  - [LossSlice](#lossslice)：多轮智能体微调时只更新监督位置的梯度、其余上下文经共享 KV 只读，长上下文训练最高提速 1.54×。
- **具身数据**
  - [ManyWorlds](#manyworlds)：用源视频与编辑视频的轨迹对齐给生成式扩增的机器人数据做质检，动作不兼容率从 23.9% 降到 3.3%，机器人任务成功率 29.2%→38.3%。
- **物理世界**
  - [PixelWorld](#pixelworld)：让 LLM 直接写 Python 逐像素算出 RGB 视频帧，不训练任何模型，就在 9 个基准上物理一致性全面超过视频扩散基线。
- **热点延伸**：[青稞 Talk 年度盘点](#talk-ai)、[YiMu](#yimu)、[DesignX](#designx)、[HandCrafter](#handcrafter)

## 对当前研究的启发

- **InfraEvolve**
  - 迁移｜从 [ForgeTrain](#forgetrain-ai) 把「AI 自写框架—优化算子—按芯片定制」的锻造流程用到推理引擎自进化：以实测吞吐/时延为验收信号，与人类调优版同题对比。
- **EvolveLRM**
  - 迁移｜从 [RLVR高引Top10](#rlvr-top10) 把在策略自蒸馏用到推理模型 RL：把参考轨迹、报错日志塞进上下文，对自身采样逐词监督以替代稀疏终局奖励。
  - 延续｜[RLVR高引Top10](#rlvr-top10) 留下「随机奖励下 GRPO 仍涨 21.4 分」疑点：给自家 RLVR 加随机/置换奖励对照组，若仍涨分说明增益来自裁剪偏置。
- **EvalEvolve**
  - 迁移｜从 [RSI-Index](#rsi-index) 把任务级归一化加难度加权聚合用到自有基准整合：按各基准统计特性定制归一化合成单一指数，再做权重扰动检验排序稳定性。
  - 迁移｜从 [AI无限竞技场](#item-1) 把「做题难、核验简单」的非对称出题用到自动出题管线：题面让外行可直观判定优劣，验收交给物理引擎等程序自动完成。
- **AgentTrainEvolve**
  - 迁移｜从 [LossSlice](#lossslice) 把依赖追踪与稀疏反向更新接入多轮智能体 RL 训练框架：非监督位置跳过反向计算，实测长上下文轨迹训练提速比。
  - 延续｜[LossSlice](#lossslice) 留下「上层仍交换局部状态时对远距离上下文敏感」：对比循环 Transformer 只读层方案在稀疏监督下的梯度保真与训练成本。
- **RobotEvolve**
  - 迁移｜从 [ManyWorlds](#manyworlds) 直接取用其 80,894 条视频-动作对扩充 VLA 训练集，并把「源-编辑视频轨迹对齐」筛查用作自建扩增数据的质检门。
- **PhysicalEvolve**
  - 迁移｜从 [PixelWorld](#pixelworld) 把免训练像素编程框架加进物理一致性评测当基线：让 LLM 写代码直出 RGB 帧，与视频扩散模型同题对比物理错误率。
- **HarnessEvolve**
  - 迁移｜从 [HyperCLOVA X OMNI](#hyperclova-x-omni) 把策略控制内建进运行系统而非提示词的做法用到自有 harness：在执行框架层实现规则遵循并度量违背率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-31/  

