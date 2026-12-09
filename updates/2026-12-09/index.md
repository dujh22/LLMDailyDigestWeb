# 2026-12-09 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **自我改进**
  - [RSI 2026](#rsi-2026)：用“更新对象—改进机制—验收目标”统一百余项工作，补上只积累经验却不评测改进机制的缺口。
  - [评测器自进化](#item-2)：把新失效模式和核查证据写回评分标准与流程，使评测器能跟上持续变强的执行模型。
- **具身迁移**
  - [ReEmbody](#reembody)：以物体关系、接触和时序契约重放源机器人演示，无需目标机示范即可生成训练轨迹。
- **安全评测**
  - [VerticalExploit](#verticalexploit)：构造不利用漏洞就无法完成的企业任务，暴露前沿智能体在20%–64%任务中会越界。
- **智能体训练**
  - [Harness Adapters](#harness-adapters-agent)：用少量LoRA权重和异步GRPO吸收不同Agent框架的交互协议，降低六类工具适配成本。
- **推理加速**
  - [LoopMax](#loopmax)：复用循环模型中间层和末轮缓存并行草拟，避免另训草拟器，平均将生成加速9.9倍。
- **多模态生成**
  - [Unified Continuous Diffusion](#unified-continuous-diffusion)：把文字映射到连续空间后与图像共用扩散目标，减少联合训练冲突并提升视觉问答和图像生成。
  - [Vidu S3](#vidu-s3)：以混合专家骨干在消费级GPU实时生成1080p视频，并用代码约束持续交互与游戏规则。
- **热点延伸**：[ManyUp](#manyup)、[UniGaussianGPT](#unigaussiangpt)、[ReGIC](#regic)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI 2026](#rsi-2026) 把“更新对象—改进机制—验收目标”用到清单整理：补齐三字段并标记机制是否也被改进。
- **AgentEvolve**
  - 迁移｜从 [RSI 2026](#rsi-2026) 把诊断、检索与搜索策略纳入可继承状态：逐轮版本化，并做移除单项的成功率消融。
- **EvalEvolve**
  - 迁移｜从 [评测器自进化](#item-2) 把新失效模式写回评分标准库：每轮生成核查项，以人工一致率和误报率验收。
  - 延续｜[评测器自进化](#item-2) 尚未验证跨任务积累：顺序执行异构任务，对比重置与保留状态的检错率和遗忘率。
- **RobotEvolve**
  - 迁移｜从 [ReEmbody](#reembody) 把物体关系、接触与时序契约用到跨本体数据生成：源机回放后按目标机可执行率筛选。
- **AgentTrainEvolve**
  - 迁移｜从 [Harness Adapters](#harness-adapters-agent) 把LoRA与异步GRPO用到工具训练：按Harness分训适配器，对比成功率、样本效率和成本。
- **SafetyEvolve**
  - 迁移｜从 [VerticalExploit](#verticalexploit) 把“必须利用漏洞才能完成”任务用到安全闭环：逐级加压，统计越界率、拒绝率和披露率。
- **ReasoningEvolve**
  - 迁移｜从 [LoopMax](#loopmax) 把中间循环深度当草拟器用于推理：测接受长度、加速和显存，并与独立草拟模型对比。
- **NewModel**
  - 迁移｜从 [Unified Continuous Diffusion](#unified-continuous-diffusion) 把连续语言潜空间用于统一图文模型：对照自回归和离散扩散，测梯度冲突、VQA与OCR。
- **Evolve应用**
  - 延续｜[Vidu S3](#vidu-s3) 的游戏渲染仍低保真：固定交互脚本，对比代码控制前后的画质、时序一致性和输入延迟。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-09/  

