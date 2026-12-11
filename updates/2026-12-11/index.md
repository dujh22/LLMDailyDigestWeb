# 2026-12-11 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **代码评测**
  - [Spec2Repo](#spec2repo)：仅提供行为规范和空工作区评测从零造软件，揭示最佳编码智能体也只能完整解决 8.7% 的任务。
- **具身智能**
  - [Phycoder](#phycoder)：把场景、物理约束和动作写成可执行代码，让机器人能通过运行反馈验证并修正长程操作计划。
  - [Kairos 3.2](#kairos-3-2)：用分层指令和跨机器人统一动作空间训练 20 万小时，使具身模型能响应粒度不同且动态变化的指令。
- **长序列架构**
  - [CausalViT](#causalvit)：以帧内完整交互、帧间固定状态传播处理百万视觉词元，使历史记忆不随视频增长，256K 预填充提速 2.23 倍。
- **智能体可靠性**
  - [多智能体治理](#item-1)：真实事故与控制实验表明个体尽责仍会引发资源争抢、规则膨胀和盲从，需单独治理群体失灵。
  - [ClickWise](#clickwise-gui)：将目标定位与可操作性自审拆开，避免 GUI 智能体点击被遮挡、禁用或实际不可用的控件。
- **多模态表征**
  - [WeMM-Embedding-Omni](#wemm-embedding-omni)：用同一双编码器统一文本、图像、音频和视频，并将检索与分类共同纳入一个表征空间。
- **热点延伸**：[PsyPhys-Bench](#psyphys-bench)、[SAMTok-v2](#samtok-v2)、[TWMI-Bench](#twmi-bench)、[CROSSBOW](#crossbow)

## 对当前研究的启发
- **EvalEvolve**
  - 迁移｜从 [Spec2Repo](#spec2repo) 把“行为规范加空工作区”用于编码评测：按需求覆盖、组件交接和最终行为分别计分。
  - 延续｜[Spec2Repo](#spec2repo) 留下自生成测试与实现共同误读规范的问题：引入独立隐藏测试，对比测试通过率与真实需求覆盖率。
- **RobotEvolve**
  - 迁移｜从 [Phycoder](#phycoder) 把可执行物理代码用于长程操控：循环生成代码、仿真执行、按失败反馈重写并真机复验。
  - 迁移｜从 [Kairos 3.2](#kairos-3-2) 把分层指令和统一动作空间用于跨本体迁移：比较静态指令与途中改令的完成率。
- **CacheEvolve**
  - 迁移｜从 [CausalViT](#causalvit) 把固定状态跨帧传播用于视频记忆：在 32K 至 1M 长度下测显存、速度和理解准确率。
- **SwarmEvolve**
  - 迁移｜从 [多智能体治理](#item-1) 把资源用途、单任务责任人和规则有效期写入编排器：统计重复劳动与错误级联率。
  - 延续｜[多智能体治理](#item-1) 留下负责人离线时完成率不足 1% 的脆弱性：注入节点离线，对比中心制与动态接管机制。
- **NewApply**
  - 迁移｜从 [ClickWise](#clickwise-gui) 把“先定位、再判断能否操作”用于 GUI Agent：执行前检查遮挡、禁用状态并记录无效点击率。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-11/  

