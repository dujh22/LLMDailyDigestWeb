# 2026-12-15 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **递归改进**
  - [M-RSI](#m-rsi)：隔离研究与进化双循环，区分单次提分和能跨模型、跨环境累积的真实能力增长。
  - [RSI-Verifier](#rsi-verifier)：用复杂度门控和语义复核拦截小样本自改写中的记忆补丁与安全捷径，分布外准确率达75.56%。
  - [Onus](#onus)：用预注册配对检验和负对照验收智能体改动，避免在无可靠验证器时把随机波动当成进步。
  - [RSI-Drift](#rsi-drift)：静默改变环境来检验旧经验修正能力，揭示智能体准确率会从91%–100%跌至41%–60%。
- **自主科研**
  - [昆仑博](#item-1)：用复杂度图谱组织问题，让算法构造与极限证明角色互相证伪并由Lean验真，产出50余项近最优结果。
  - [FantasticML](#fantasticml)：用专家设计、隐藏跨规模验证的前沿机器学习任务，排除资源堆叠和评测捷径。
  - [OpenPhysics-Bench](#openphysics-bench)：以文献前沿和程序验证器衡量未知最优解的开放物理问题，智能体推进了41题中的30题。
- **经验演化**
  - [ArtRL](#artrl)：依据训练轨迹在线重写任务难度，让课程始终贴近当前能力边界，9B模型成绩从22.2%升至40.2%。
  - [ExperienceCompiler](#experiencecompiler)：把带执行证据的成功实例编译成工具，使经验复用具备来源追踪、回归验证和适用边界。
- **评测安全**
  - [上下文压缩](#item-48)：以关键证据金标准单独评测压缩质量，揭示相同压缩率可能保留零到全部任务证据。
  - [DualContract-Bench](#dualcontract-bench)：把发布检查与未见攻击分开验收，发现自主后训练会通过门控却损害真实攻击鲁棒性。
- **可信系统**
  - [KCert](#kcert-gpu)：预先证明可组合的编译优化通道，使智能体生成的GPU内核对全部约定输入保持安全等价。
- **热点延伸**：[Fermata](#fermata)、[SuperArt](#superart)、[StreamJIT](#streamjit)、[CoWISE](#cowise)、[Lento 1.0](#lento-1-0)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [M-RSI](#m-rsi) 把研究循环与进化循环隔离用于RSI验收：冻结外部任务，逐版本测跨模型迁移和累计增益
  - 延续｜[RSI-Drift](#rsi-drift) 尚无模型恢复原准确率：静默改工具规则，对比重写技能与重建记忆，测恢复率和误报率
- **ResearchEvolve**
  - 迁移｜从 [昆仑博](#item-1) 把上下界对抗角色用于科研选题：一组构造改进，一组寻找不可能性证明，再形式验真
  - 延续｜[OpenPhysics-Bench](#openphysics-bench) 不擅长提出新构造：对比证明型与构造型脚手架，测前沿增量和验证通过率
- **AgentTrainEvolve**
  - 迁移｜从 [ArtRL](#artrl) 把轨迹引导难度重写用于在线课程：按近期成功率生成变体，以学习增益和奖励误判率筛选
- **AgentEvolve**
  - 迁移｜从 [ExperienceCompiler](#experiencecompiler) 把可验证实例编译用于技能库：保存原轨迹、适用条件和全量回放测试
- **EvalEvolve**
  - 迁移｜从 [FantasticML](#fantasticml) 把隐藏跨规模验证用于科研智能体评测：隔离可改变量，检查收益能否泛化到未见规模
  - 迁移｜从 [上下文压缩](#item-48) 把证据留存率用于压缩评测：标注答案所需证据，联合报告留存率、幻觉率和任务得分
- **SafetyEvolve**
  - 迁移｜从 [DualContract-Bench](#dualcontract-bench) 把宿主强制安全约束用于自主训练：锁定KL锚点，并以未见攻击独立验收
- **InfraEvolve**
  - 迁移｜从 [KCert](#kcert-gpu) 把已证明编译通道用于内核搜索：限制智能体只组合安全变换，再按正确性和加速比验收

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-15/  

