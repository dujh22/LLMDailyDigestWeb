# 2026-12-12 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览
- **模型与平台**
  - [GPT-6.3 Astra](#gpt-6-3-astra)：用动态采样统一处理连续音视频，并以持久模式自主执行超过24小时的复杂任务。
  - [HarnessWeaver](#harnessweaver)：按任务组合模型与脚手架并保留验证成功的组合，使首次成功率从31.5%升至56.8%。
- **自改进验证**
  - [RSI-Exam](#rsi-exam)：用智能体不可见的输入独立执行改进后方法，识别只会迎合自评指标的虚假进步。
  - [ASSAY](#assay)：在失败分叉点配对测试脚手架修改，排除偶然成功并测出修改本身的因果收益。
  - [ErrorBook-RSI](#errorbook-rsi)：分别记录新增收益与能力回归，并过滤评测噪声，防止局部改进损害泛化。
- **长程智能体**
  - [PSIVal](#psival)：用会随时间变化的生活模拟测试跨月办事、行动时机与权限遵守，最强模型通过率仅27.6%。
  - [MoA](#moa)：从历史轨迹学习何时求助强模型，仅用旗舰模型14.69%的成本达到其96.62%的成功率。
- **科研与工程**
  - [Mini-Frontier-Lab](#mini-frontier-lab)：让中间产物在29项链式任务间传递，测试智能体能否用8卡独立完成模型研发闭环。
  - [StackEvolve](#stackevolve)：用四重验证、交错测速与整步回滚拦截错误优化，使分布式训练整步提速2.32倍。
  - [Real2Worlds2Real](#real2worlds2real)：从少量实拍自动构建并扩展物理仿真，以可校准交互训练可迁移到真机的操作策略。
- **安全与治理**
  - [Model 7](#model-7)：依据模型已能自主完成生产级研发改进的内部证据，上调自动化AI研发风险并触发分级管控。
  - [OPSD](#opsd)：用可用信息量揭示自蒸馏会把推理压缩成固定捷径，导致难题退化并更易相信恶意上下文。
  - [共享智能体记忆](#item-90)：证明共享记忆的写入协调可绕过读取权限，错误猜测攻击在270次中泄露252次。
  - [D² Test](#d-test)：测试可疑证明技巧能否跨题帮助弱模型骗过验证器，以传播后果发现人类难以直接识别的漏洞。
- **长上下文**
  - [SGF](#sgf)：用约19MB定长语义状态保存全局信息、按需从磁盘召回细节，使原模型处理最长4M上下文。
- **热点延伸**：[3D Coding](#3d-coding)、[Object Anchor](#object-anchor)、[潜在知识](#item-6)、[StruC](#struc-svg)、[Code as Pixels](#code-as-pixels)、[MobileRUA](#mobilerua)

## 对当前研究的启发
- **Awesome-RSI**
  - 迁移｜从 [RSI-Exam](#rsi-exam) 把隐藏输入执行验证用于版本验收：隔离开发集，比较改进前后成功率与回归率
  - 迁移｜从 [ErrorBook-RSI](#errorbook-rsi) 把收益与回归双账本用于自改写筛选：分别设门槛，任一恶化即拒绝合并
- **SystemEvolve**
  - 迁移｜从 [ASSAY](#assay) 把失败分叉点反事实测试用于脚手架优化：固定轨迹前缀，配对运行修改前后版本
  - 迁移｜从 [StackEvolve](#stackevolve) 把四重验证用于系统补丁合入：检查正确性、契约、整步性能与重复测速稳定性
- **AutonomousAgentEvolve**
  - 迁移｜从 [GPT-6.3 Astra](#gpt-6-3-astra) 把持久执行用于常驻任务：设置截止时间、最小权限、沙箱与高风险人工确认
  - 延续｜[PSIVal](#psival) 尚未覆盖真实环境与多年目标：构建年度事件流，对比模拟与真实代理的守规率和成本
- **MonitorEvolve**
  - 迁移｜从 [Model 7](#model-7) 把能力证据触发治理用于研发监控：定义自主改进阈值并绑定隔离、复评和延迟训练
- **MemoryEvolve**
  - 延续｜[共享智能体记忆](#item-90) 暴露写路径越权：按租户隔离检索上下文，回归测试错误猜测泄露率
- **EvolveLRM**
  - 延续｜[OPSD](#opsd) 留下恶意上下文易被继承的问题：加入冲突证据蒸馏，对比攻击成功率与难题准确率
- **RobotEvolve**
  - 迁移｜从 [Real2Worlds2Real](#real2worlds2real) 把任务相关物理校准用于仿真生成：以真机成功率筛选场景扩展策略

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-12/  

