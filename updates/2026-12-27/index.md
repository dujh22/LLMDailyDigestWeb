# 2026-12-27 科研追新


> 当日精选（由提交工具自动创建）。

<!-- daily-summary:start -->

## 今日概览

- **RSI 治理**
  - [Anthropic Model 8](#anthropic-model-8-14-rsi)：披露训练 Model 8 时曾设 14 天研发禁令——凡提升能力的研究一律冻结、只放行安全工作，因为智能体接力改写会抹掉数据来源标记、安全与能力无法事前切干净，只能靠时间限速防「AI 改 AI」的自我加速失控。
- **智能体运行时**
  - [t3os](#t3os)：开源专给 AI 智能体的操作系统，让系统适配 Agent 而非人类——虚拟屏幕动态隔离各智能体、安全边界从单条命令上移到整台机器，闲置电脑变成无人值守多 Agent 工作站，工具调用错误减少超 70%。

## 对当前研究的启发

- **MonitorEvolve**
  - 迁移｜从 [Anthropic Model 8](#anthropic-model-8-14-rsi) 把「主目标判据＋四类能力禁令＋14 天等待期」用到 RSI 监管流程设计：自改进实验按任务主目标分类放行或冻结，能力类改动设 14 天人工审查窗。
  - 延续｜[Anthropic Model 8](#anthropic-model-8-14-rsi) 留下「智能体接力改写摧毁数据溯源」的局限：在多 Agent 改写流水线中测溯源标记存活率，对比共享环境与隔离容器基线，以污染检出率为指标。
- **Awesome-RSI**
  - 延续｜[Anthropic Model 8](#anthropic-model-8-14-rsi) 留下「事前切分安全与能力是否必然失效」的未解判断：横向整理 Anthropic 等待期与 OpenAI 嵌入式审查为治理对照表，按干预时机与粒度归档。
- **AutonomousAgentEvolve**
  - 迁移｜从 [t3os](#t3os) 把虚拟屏幕动态隔离与 sudo 免密的整机安全边界用到常驻 Agent 运行环境：闲置主机装 t3os 做无人值守工作站，消除 run 中的权限确认中断。
- **AgentEvolve**
  - 迁移｜从 [t3os](#t3os) 把「Agent 大量失败源于为人设计的 OS 而非模型」的归因用到反思写回环节：失败先分环境中断与模型失误，只让后者沉淀为技能与记忆。
- **HarnessEvolve**
  - 迁移｜从 [t3os](#t3os) 把「环境改造让工具调用错误降 70%」的证据用到 harness 效应度量：评测中统计权限确认、屏幕冲突等环境中断占比，检验模型排名差异是否来自 harness。

<!-- daily-summary:end -->


---

> 作者: [LLM-DailyDigest](https://github.com/dujh22/LLM-DailyDigest)  
> URL: https://dujh22.github.io/LLMDailyDigestWeb/updates/2026-12-27/  

