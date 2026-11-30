# 2026-11-30 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **安全闭环**
  - [TriPlay-RL](#triplay-rl)：让攻击、防御和评判模型共同进化，抑制固定评测刷分，将14B模型被攻击率从25.6%降至4.6%。
  - [良性强化学习放大潜伏后门](#item-37)：发现正常奖励也会偏爱高回报的恶意工具调用，将微弱后门放大至40%–98%。
  - [Gleipnir](#gleipnir)：把强模型的轨迹安全判断蒸馏到小监控器，以单次前向完成初筛并降低229倍成本。
  - [SWAP](#swap)：随机配对不同推理档位并做序贯检验，无需参考答案即可审计服务商是否兑现付费算力。
- **自我改进**
  - [TT-RSI](#tt-rsi)：递归修订上一份完整解答并蒸馏相邻改进，在无标签数学题上提升13.89个百分点。
  - [MILO](#milo)：联合进化智能体脚手架与搜索策略，并在停滞时调度变异，突破长程任务的局部最优。
  - [Repair Witnesses](#repair-witnesses)：检索模型自产的已验证程序指导失败修复，把二元失败转成监督信号并大幅超过GRPO。
  - [EvoMoSkill](#evomoskill)：共同演化共享技能、专用技能和任务路由器，避免跨任务更新互相破坏。
- **记忆与训练**
  - [TIMA](#tima)：用在线内化器把交互经验写入可演进的潜在记忆，无需扩充上下文即可跨回合复用。
  - [上下文价值学习](#item-31)：把多条带奖励轨迹交给价值模型，为长程任务逐词元分配比终局奖励更稳定的信用。
- **可信评测**
  - [LLM-AAD](#llm-aad)：随机平移优化目标的位置，阻止自动生成算法把搜索空间中心当作取巧捷径。
  - [Collective Intelligence or Collective Error](#collective-intelligence-or-collective-er)：按能力校准智能体影响力，防止高地位弱成员在反复互动中放大群体错误。
- **可验证科研**
  - [SkyLadder](#skyladder)：将智能体搜索与Lean证书检查分离，把三维KS集合的可认证下界从24提高到25。
  - [VP≠VNP证明](#vp-vnp)：揭示Lean只能保证编码后的推导成立，无法保证形式化定义忠实对应原始数学问题。
- **推理缓存**
  - [ZenAttention](#zenattention)：让4位注意力直接读取量化视频缓存，并按帧的新旧分配精度以抑制误差累积。

## 对当前研究的启发
- **SafetyEvolve**
  - 迁移｜从 [TriPlay-RL](#triplay-rl) 把动态评判者用于攻防训练：交替更新红蓝评三方，报告跨防御迁移率
  - 延续｜[良性强化学习放大潜伏后门](#item-37) 留下检测困难：逐检查点测试触发攻击，统计后门成功率与正常收益
- **EvolveLRM**
  - 延续｜[TT-RSI](#tt-rsi) 留下开放任务与错误累积未验证：扩展到代码工具任务，对比自洽采样并测长期退化
  - 迁移｜从 [上下文价值学习](#item-31) 把辅助轨迹用于长程RL信用分配：对比终局奖励的方差、成功率与样本效率
- **SystemEvolve**
  - 迁移｜从 [MILO](#milo) 把岛屿谱系与停滞调度用于脚手架搜索：联合优化成功率、token和延迟
- **CodeEvolve**
  - 迁移｜从 [Repair Witnesses](#repair-witnesses) 把已验证程序库用于代码修复：检索最近见证并监督失败提案改写
- **MemoryEvolve**
  - 迁移｜从 [TIMA](#tima) 把在线内化器用于跨回合记忆：冻结主模型，按轨迹更新状态并测迁移与遗忘
- **MonitorEvolve**
  - 延续｜[Gleipnir](#gleipnir) 留下自适应攻击漏检：加入专门规避监控的轨迹，对比分层与单层防御召回率
  - 迁移｜从 [SWAP](#swap) 把无参考配对检验用于API审计：混发高低档请求，估计降级率与检测样本量
- **EvalEvolve**
  - 迁移｜从 [LLM-AAD](#llm-aad) 把随机平移用于算法生成基准：跨坐标变换报告性能、偏置率与置信区间

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-11-30/  

