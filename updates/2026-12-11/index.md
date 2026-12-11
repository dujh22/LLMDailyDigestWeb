# 2026-12-11 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **代码与评测**
  - [Coding2Anything](#coding2anything)：把跨领域工具、执行顺序和条件统一写成可运行代码，为生成与控制系统建立共同的验证接口。
  - [Spec2Repo](#spec2repo)：从空目录按行为规范构建完整软件，揭示最佳编码智能体也仅能完整解决 8.7% 的真实仓库任务。
  - [Erasure Index](#erasure-index)：用重新学会目标知识的成本区分真正删除与暂时隐藏，发现现有遗忘方法均未证实彻底擦除。
  - [ClickWise](#clickwise-gui)：把目标定位与可操作性自审分开，避免 GUI 智能体点击被遮挡、禁用或无法交互的控件。
- **具身智能**
  - [Phycoder](#phycoder)：用可执行代码表达场景、物理约束和动作，使机器人能执行验证并纠正长程操作计划。
  - [Kairos 3.2](#kairos-3-2)：以分层指令和统一动作空间训练 20 万小时第一视角数据，使不同机器人能响应动态指令。
- **系统架构**
  - [CausalViT](#causalvit)：以帧内双向、帧间因果的固定状态编码百万视觉词元，256K 上下文预填充提速 2.23 倍。
  - [WeMM-Embedding-Omni](#wemm-embedding-omni)：用统一双编码器对齐文本、图像、音频和视频，同时支持跨模态检索与分类。
- **群体治理**
  - [多智能体治理](#item-1)：结合真实事故与控制实验，定位资源争抢、规则膨胀和信息跟风导致的群体协作失灵。
- **热点延伸**：[PsyPhys-Bench](#psyphys-bench)、[SAMTok-v2](#samtok-v2)、[TWMI-Bench](#twmi-bench)、[CROSSBOW](#crossbow)

## 对当前研究的启发
- **CodeEvolve**
  - 迁移｜从 [Coding2Anything](#coding2anything) 把可执行代码接口用于跨工具程序搜索：统一记录操作、条件、结果与修订。
  - 延续｜[Spec2Repo](#spec2repo) 留下自生成测试会复刻需求误读：加入独立测试生成器，对比规范覆盖率与隐藏测试通过率。
- **EvalEvolve**
  - 迁移｜从 [Erasure Index](#erasure-index) 把重学成本用于遗忘验收：多种子复训并同时监测生成质量、收敛率和知识恢复速度。
  - 迁移｜从 [ClickWise](#clickwise-gui) 把“可见但不可操作”加入 GUI 评测：构造遮挡与禁用控件，统计无效点击率和正确拒绝率。
- **PhysicalEvolve**
  - 迁移｜从 [Phycoder](#phycoder) 把代码化物理约束用于操作规划：让环境执行候选程序，按碰撞和任务反馈自动重写。
- **RobotEvolve**
  - 迁移｜从 [Kairos 3.2](#kairos-3-2) 把分层动态指令用于跨本体训练：比较固定指令与中途改令下的完成率和恢复时间。
- **CacheEvolve**
  - 迁移｜从 [CausalViT](#causalvit) 把固定状态跨帧记忆用于视频流：对比 KV 缓存的显存、首词延迟和长视频准确率。
- **SwarmEvolve**
  - 延续｜[多智能体治理](#item-1) 留下中心负责人离线即失效：设置轮值与多负责人机制，测完成率、重复劳动和错误级联。
- **HarnessEvolve**
  - 迁移｜从 [Spec2Repo](#spec2repo) 把空工作区端到端构建纳入 harness：统一环境权限并披露需求覆盖率、成本和失败阶段。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-11/  

