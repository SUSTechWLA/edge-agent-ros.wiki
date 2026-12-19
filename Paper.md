# Language-Driven Embodied Autonomy for Long-Horizon Complex Tasks in Open-World Environments

**面向开放世界环境中长程复杂任务的语言驱动具身自主性**

远行 Trek　·　公开研究手稿　·　Wiki 07　·　2026-12-20

[英文 PDF · 13 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.pdf) · [全文、LaTeX 与数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip) · [实验待办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

[英文全文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [RUA 系统对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA) · [数据复算](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [版本记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

“把连廊的地图建好，汇报当前位置的经纬度，再去北出口。”

机器人建完图后，发现定位数据已经过期。它该保留哪些进度，能否继续前往出口？如果用户此时更改目的地，旧动作又已生效，系统怎样确认接下来还需要做什么？

**本文研究自然语言委托在长程执行中如何持续生效。** Trek 分别记录当前要求、已发出的操作和证实其效果的证据。新发现会改变待办事项，改令会改变后续要求，执行中断则可能使动作结果暂时不明。三种变化需要不同的处理方式。

## 摘要

机器人执行自然语言指令时，可能发现新目标、遇到能力暂时不可用，或在动作开始后收到用户的修改。本文提出模块化具身自主系统 Trek，将当前有效要求、操作身份与进度证据分开维护，研究三者如何影响任务规划、执行、探索与恢复。在 48 条有明确参考计划的中文开发指令中，同时启用导航和建图技能时有 47 条完整保留了动作、参数和顺序，单独启用时分别为 26 条和 24 条。在覆盖六种动作顺序的 24 次软件回环中，6 次正常任务全部完成，18 次注入故障后均未误调后续工具。前沿探索策略在 12 个栅格场景及对应镜像中均发现了三个目标。另以长程巡检为综合案例，六对工单在决策进程重启前后保持相同的动作序列。各实验分别使用受控语言、模拟观测与不同执行入口。统一策略在陌生物理环境中的跨任务迁移仍待验证。

**关键词**　具身自主，语言落地，任务与运动规划，人机交互，主动探索，执行监测

## 四个问题，四种评价单位

| 研究问题 | 评价单位 | 主要观察 |
|---|---|---|
| [技能组合能否保留指令含义？](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) | 一条中文请求 | 同时启用两项技能时，47/48 条参考计划精确匹配。唯一未匹配的请求触发澄清 |
| [哪一步证据不足会阻止后续行动？](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) | 一次软件工作流 | 18 次故障中，12 次仍有后继步骤。18 个后继步骤均未误调 |
| [通行变化如何影响发现速度？](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) | 给定预算下的目标 | 原始方向第 32 步，静态场景发现 16/18 个标记，动态场景发现 7/18 个。截至第 64 步均已找齐 |
| [改令和中断后，能否核清整单结果？](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection) | 一张长程工单 | 在巡检综合案例的六对运行中，重启与连续执行的动作序列相同。[另用 15 条错误回放检验报告](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) |

这些结果来自独立的开发实验，不能合并成端到端成功率。下一轮计划用[三类任务、四种方法和相同验收规则](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)检验执行机制能否跨任务复用。

## 中文全文

- [I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
- [III　任务定义](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory)
- [IV　系统架构与执行语义](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)
- [V　跨任务实验与结果](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)
- [VI　长程任务综合案例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)
- [VII　交付结果核验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)
- [VIII–IX　讨论与结论](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion)
- [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)
- [数据说明与复算方法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement)

## Abstract

A robot following a language instruction may discover new targets, lose access to a capability, or receive a correction after an action has started. We present Trek, a modular robot system that separates active requirements, operation identity, and evidence of progress. We study how this separation affects planning, execution, exploration, and recovery. On 48 Chinese development requests, enabling both navigation and mapping skills preserved 47 intended plans, compared with 26 and 24 for each skill alone. In 24 software tests spanning six action orders, all six nominal orders completed and no downstream tool ran after an injected failure. A frontier policy found all three markers in 12 grid scenarios and their reflections. In a separate long-horizon inspection case, six matched pairs preserved action sequences across a decision-process restart. The experiments use controlled language, simulated observations, and distinct evaluation interfaces. They leave open the transfer of a single policy across unfamiliar physical environments.

**Index Terms** Embodied autonomy, language grounding, task and motion planning, human–robot interaction, active exploration, execution monitoring.
