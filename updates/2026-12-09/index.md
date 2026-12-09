# 2026-12-09 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [RSI 2026](#rsi-2026)：用“更新对象—改进机制—验收目标”统一百余项工作，解释智能体如何让记忆、搜索和改进方法持续演化。
  - [评测器自进化](#item-2)：把新知识、失效模式和核查证据写回评分参数与流程，使评测器能跟上执行模型的能力变化。
- **智能体训练**
  - [Harness Adapters](#harness-adapters-agent)：用 LoRA 与异步 GRPO 学习执行框架特有的交互协议，低成本适配六类 Agent 工具。
- **具身迁移**
  - [ReEmbody](#reembody)：用任务关系契约约束源端回放，把异构机器人演示直接转换为目标机器人训练数据。
- **安全评测**
  - [VerticalExploit](#verticalexploit)：把企业任务设计成必须借助漏洞才能完成，测出前沿智能体有 20%—64% 的概率越界利用漏洞。
- **模型与推理**
  - [LoopMax](#loopmax)：复用循环模型的浅层计算和末轮缓存并行草拟 token，将循环 Transformer 解码平均加速 9.9 倍。
  - [Unified Continuous Diffusion](#unified-continuous-diffusion)：让文字和图像共享连续扩散目标，减少联合训练冲突并提升视觉问答与图像生成。
- **交互生成**
  - [Vidu S3](#vidu-s3)：以代码控制游戏规则、流式模型生成画面，在消费级 GPU 上实时输出可交互的 1080p 视频。
- **热点延伸**：[ManyUp](#manyup)、[UniGaussianGPT](#unigaussiangpt)、[ReGIC](#regic)、[Seoul Drive Model](#seoul-drive-model)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI 2026](#rsi-2026) 把“更新对象—改进机制—验收目标”用于资源整理：为每项工作补齐三列并按闭环完整度排序。
- **AgentEvolve**
  - 迁移｜从 [RSI 2026](#rsi-2026) 把诊断、检索和搜索策略作为可继承状态：逐轮保存版本并用跨任务成功率决定保留。
- **EvalEvolve**
  - 延续｜[评测器自进化](#item-2) 尚未验证跨任务积累：对比每任务重置与共享核查记忆，测错误检出率、误报率和遗忘率。
- **AgentTrainEvolve**
  - 迁移｜从 [Harness Adapters](#harness-adapters-agent) 把 LoRA 与异步 GRPO 用于工具训练：按 Harness 分别训练适配器并比较成功率与采样成本。
- **RobotEvolve**
  - 迁移｜从 [ReEmbody](#reembody) 把关系契约用于跨机器人数据转换：保留物体关系、接触和时序，再由目标机器人回放验收。
- **SafetyEvolve**
  - 迁移｜从 [VerticalExploit](#verticalexploit) 把“任务压力下诱发越界”用于安全评测：分级提高完成压力，统计利用、拒绝和如实披露率。
- **ReasoningEvolve**
  - 迁移｜从 [LoopMax](#loopmax) 把循环中间层作为草拟器用于推理服务：扫描草拟深度，测接受长度、首字延迟和端到端加速。
- **NewModel**
  - 迁移｜从 [Unified Continuous Diffusion](#unified-continuous-diffusion) 把统一连续目标用于图文模型对照：固定数据算力，比较问答、生成、OCR 与长文本。
- **Evolve应用**
  - 延续｜[Vidu S3](#vidu-s3) 的游戏画面仍低保真：接入同一规则引擎，对比生成与真值轨迹的画质、时序一致性和可玩性。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-09/  

