# 2027-01-01 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **RSI路线**
  - [田渊栋年终总结](#rsi)：他的RSI创企4个月从零发布模型；他判断堆算力和多Agent协作只是工程提效，真正的AI自我进化须让AI摆脱人类研究路径、自己设计学习机制，从预训练阶段重设数据与架构。
  - [RSI创业潮](#rsi-170)：盘点2026年全球RSI创企融资：全年25起、超310亿元，近两月吸金170亿，16家创企沿模型、基础设施、物理、生物四条路线下注，中国10家新锐进场，开源成果可作基线。
- **效率自进化**
  - [GeneLoop](#geneloop)：让智能体把慢系统的重复推理沉淀成快系统可复用的程序，不改模型权重就越用越省：执行阶段Token省11.9%–51.6%且质量不降，解决智能体越用越费Token的问题。
- **自进化评测**
  - [SelfImprove-Bench](#selfimprove-bench-agent)：用「旧题回放/新题/更难/同类/跨能力」五级阶梯验收自进化Agent，发现新题增益常伴随旧题退步（16/18 vs 8/18），单条上升曲线会掩盖能力丢失。
- **快慢双速**
  - [SkyCUA](#skycua)：训练快通道一次前向直接输出点击动作、难题才交给慢通道推理，计算机操作智能体不必每步先写推理再操作，实时任务反应更快且多数基准更准。
- **数据合成**
  - [VisualFD-27k](#visualfd-27k)：让每个说话者只根据「此刻已见已听」的流式上下文做决策，从真实视频合成2.7万小时全双工音视频对话，解决语音与动态视觉连续对齐数据稀缺的问题。
- **热点延伸**：[OmniALE](#omniale)、[LYNIC](#lynic)、[Youtu-VL-GUI](#youtu-vl-gui-gui)、[PreciseGen](#precisegen)

## 对当前研究的启发

- **AgentEvolve**
  - 迁移｜从 [GeneLoop](#geneloop) 把「慢系统轨迹经跨任务验证后蒸馏为可复用程序」用到技能沉淀环节：重复任务先跑慢系统、验证后固化为程序，统计 Token 节省率与质量保持率。
  - 延续｜[SelfImprove-Bench](#selfimprove-bench-agent) 留下「Meta 层修改收益仅 Combat 单游戏验证」：在编码、办公等多环境复跑五级阶梯，对比动作层与改进器层修改的增益及旧能力保持率。
- **GeneralizeEvolve**
  - 迁移｜从 [SelfImprove-Bench](#selfimprove-bench-agent) 把五级验收阶梯用到自进化泛化评测：旧题回放/新题/更难/同类/跨能力分档报告，替代单条上升曲线，显式暴露旧题退步。
  - 延续｜[SelfImprove-Bench](#selfimprove-bench-agent) 未给多次运行误差范围：在其开源游戏环境对三种方法各跑≥5次独立运行，检验「新题增益伴旧题退步」是否稳定。
- **JevEvolve**
  - 迁移｜从 [SkyCUA](#skycua) 把「思考槽＋隐状态蒸馏＋快慢路由」用到高频决策环节：GUI 步骤单次前向直接出动作，置信度低再升级慢推理，画时延—准确率权衡曲线。
- **HarnessEvolve**
  - 迁移｜从 [GeneLoop](#geneloop) 把「结构与语义分离＋结构蒸馏」接到 DeepSeek Harness：把重复任务的固定推理骨架固化为程序化步骤，对照接入前后的 Token 消耗与任务质量。
- **RSI创业**
  - 迁移｜从 [RSI创业潮](#rsi-170) 把四条路线产业图谱用到跟踪框架：按模型/基础设施/物理/生物分层维护16家创企动态，把 EvoAgentX、Apex-35B 等开源成果接为对标基线。
  - 迁移｜从 [田渊栋年终总结](#rsi) 把「堆算力＋多Agent只是提效」的判据用到创企归类：区分重设预训练变量的真 RSI 与工程提效路线，据此修订图谱与研判。
- **DataEvolve**
  - 迁移｜从 [VisualFD-27k](#visualfd-27k) 把流式因果推演用到合成数据环节：生成多模态对话时强制每句回复只以已见已听的上下文为条件，用打断与话中自纠样本占比度量真实性。
- **InfraEvolve**
  - 迁移｜从 [田渊栋年终总结](#rsi) 把 Lean 形式化验证用到算子自进化验收：Agent 改写 GPU 算子须附正确性与浮点误差上界的 Lean 证明，再进入性能测试。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2027-01-01/  

