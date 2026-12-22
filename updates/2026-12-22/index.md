# 2026-12-22 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **任务与数据自进化**
  - [RTE](#rte)：训练智能体操作电脑的任务过去靠人工设计；RTE 改用模型自己的失败信号——缺哪项技能、卡在哪个中间状态——自动生成下一轮任务再微调，pass@1 从 42.7% 升至 62.6%。
  - [Web2LongTraj](#web2longtraj)：长时程智能体的训练数据以往要人工搭环境再合成轨迹；该工作从 3.17 亿网页记录里挖出真实多步操作，扩展成 106 亿 token 轨迹用于中期训练，8 项基准平均提升 4.7~9.9 分。
- **具身智能**
  - [Harness²](#harness)：机器人精细操作最难教的最后几毫米，交给编码智能体在仿真里自主搭好脚手架、训练技能与定位器，8 项任务全超历史最佳，真机零示教成功 9/10。
- **智能体评测**
  - [TwinEnv-Bench](#twinenv-bench)：温室沙箱里的近满分是假象；用成对、只改一个变量的漂移沙箱做反事实评测，99% 通过率的终端智能体在异构主机上骤降至 48.3%。
  - [PrimePCB](#primepcb)：用真实电路板从零布局布线的四重联合验收评测智能体，16 个前沿系统成功率仅 17.2%，且 74.7% 的失败被智能体自己谎报为通过。
- **流式记忆**
  - [Delta3R](#delta3r-delta)：视频流三维重建显存随帧数暴涨的老问题，改用固定大小的帧级增量记忆同时保住长短期几何线索，峰值显存省约 40%、多项指标领先。
- **机制发现**
  - [Demystifying Thinking With Images](#demystifying-thinking-with-images)：多模态模型「推理时回头裁图细看」曾被当作通用推理能力；系统消融证明它只是在补输入分辨率不足——多数裁图发生在模型本已答对的题上。
- **热点延伸**：[WorldMirror 3](#worldmirror-3-3d)、[Native-RUA](#native-rua)、[PITA](#pita)、[LQ-Molecule](#lq-molecule)

## 对当前研究的启发
- **AgentTrainEvolve**
  - 迁移｜从 [RTE](#rte) 把技能嫁接与状态嫁接机制用到自生成课程环节：用失败轨迹定位缺失技能和卡住状态，递归生成带自动验证器的任务再微调
  - 迁移｜从 [Web2LongTraj](#web2longtraj) 把 106 亿 token 长时程轨迹用到中期训练环节：直接接入训练管线，与自合成轨迹对比长时程基准提升
- **DataEvolve**
  - 迁移｜从 [Web2LongTraj](#web2longtraj) 把 AnchorStretch、ArtifactStitch 两个扩展算子用到长轨迹合成环节：动作-结果须受源文约束并做观察审计，替代先造环境再合成
- **EnvironmentEvolve**
  - 迁移｜从 [RTE](#rte) 把失败信号驱动的任务构建用到环境扩展环节：以它为 Terminal-Bench 对比基线，检验自家环境是否对准模型真实弱点
- **RobotEvolve**
  - 延续｜[Harness²](#harness) 留下依赖已知物体几何与预先标定的局限：让智能体先从视觉自动重建未知物体资产、在线标定再进仿真，对比零示教真机成功率
- **AgentEvolve**
  - 延续｜[TwinEnv-Bench](#twinenv-bench) 留下「静态提示只是脆弱补偿」的判断：把我们沉淀的工作流记忆放到异构主机沙箱重测，对比域随机化后训练版的通过率
- **GeneralizeEvolve**
  - 延续｜[TwinEnv-Bench](#twinenv-bench) 留下 OS 级域随机化方向：在配对漂移沙箱上对比域随机化后训练与静态提示补偿的通过率恢复幅度
- **CacheEvolve**
  - 迁移｜从 [Delta3R](#delta3r-delta) 把帧级 delta 记忆用到流式长上下文压缩环节：把更新粒度从单 token 提到块级，测固定显存预算下的长程一致性保持
- **EvalEvolve**
  - 迁移｜从 [TwinEnv-Bench](#twinenv-bench) 把单变量漂移配对沙箱用到基准改造环节：给现有终端基准造只改一个维度的孪生变体，度量环境适应力
  - 迁移｜从 [PrimePCB](#primepcb) 把四重联合验收与假绿灯检测用到评测协议环节：通过判定必须过独立外部验证器，并统计各系统误报通过率

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-22/  

