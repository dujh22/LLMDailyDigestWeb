# 2026-12-18 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **科研验证**
  - [Lean4Human](#lean4human)：把开放数学与量子物理问题拆成可搜索、可由 Lean 验真的任务，降低自主科研产生伪成果的风险。
- **进化评测**
  - [分辨率假说](#item-2)：用重复运行、固定候选池与 Quality@K 分离真实提升和随机波动，解释自进化系统为何常选不出更优方案。
- **系统自改进**
  - [BOXBOX](#boxbox)：让编码智能体保留任务上下文并热更新自身脚手架，长程软件优化四小时加速达 1.70 倍。
- **智能体训练**
  - [Apriel Agent](#apriel-agent)：以可验证合成任务、渐进难度和专家合并低成本训练企业智能体，同时避免通用能力退化。
- **流式记忆**
  - [StreamDuo](#streamduo)：分别用语义字幕保存远期历史、用原始帧保留近期细节，在固定内存下兼顾长期回忆与实时感知。
- **具身策略**
  - [Cosmos-Latent-Policy](#cosmos-latent-policy)：直接从视频世界模型的潜状态学习机器人动作，省去生成未来视频的成本并取得 81.0% 实机成功率。
- **视频生成**
  - [PixVerse-Omni](#pixverse-omni)：联合稀疏注意力、视觉专家路由和低精度推理，在控制成本的同时生成连贯的 90 秒 2K 视频。
- **热点延伸**：[多轮交互即时焦点预测](#item-3)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [分辨率假说](#item-2) 把重复运行与固定候选池用于评测审计：报告方差、Quality@K及排序置信区间
  - 延续｜[分辨率假说](#item-2) 尚未修复噪声选择机制：分开评测提议器与选择器，以选优率和累计真实增益比较
- **ResearchEvolve**
  - 迁移｜从 [Lean4Human](#lean4human) 把形式验证接入科研闭环：将开放问题编码为 Lean 命题，只保留内核验真的证明
- **SystemEvolve**
  - 迁移｜从 [BOXBOX](#boxbox) 把上下文保持热重载用于脚手架演化：运行中替换工具与提示，记录速度、质量和回退率
- **AgentTrainEvolve**
  - 迁移｜从 [Apriel Agent](#apriel-agent) 把可验证任务课程用于后训练：按当前成功率调难度，对比固定课程的泛化与遗忘
- **EnvironmentEvolve**
  - 迁移｜从 [Apriel Agent](#apriel-agent) 把任务合成器与自动验证器用于环境生产：过滤不可执行任务并按通过率动态分级
- **MemoryEvolve**
  - 迁移｜从 [StreamDuo](#streamduo) 把远期语义摘要与近期原始证据分库存储：固定内存下测历史召回和当前识别准确率
- **RobotEvolve**
  - 迁移｜从 [Cosmos-Latent-Policy](#cosmos-latent-policy) 把冻结世界模型潜状态用于动作学习：对比视频 rollout 的成功率、时延和算力
- **NewModel**
  - 迁移｜从 [PixVerse-Omni](#pixverse-omni) 把稀疏注意力与视觉专家联合路由用于长视频：测跨镜头一致性、吞吐和显存

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-18/  

