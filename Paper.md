[[/images/section-research.png|alt=研究论文]]

# Trek: Verifying Long-Horizon Robot Inspections under Instruction Changes and Execution Interruptions

*Trek：未知楼层长程巡检中的指令修订、故障恢复与任务核验*

**研究手稿 · Wiki 05 · 2026-12-20**　[English manuscript](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [双栏 PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki05.pdf) · [全文、LaTeX 与复算材料](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki05.zip) · [版本与引用](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

> 机器人接受第一步移动时，用户要求跳过东区、优先检查西区。第一次充满电后，决策进程在收到确认前退出。等机器人恢复工作、第一次看见东区门牌时，先前的改令还有效吗？

## 摘要

长程任务中，用户可能先于机器人发现目标而修改要求，已执行的动作也可能因进程中断而暂时无法确认。本文研究如何核验后续行动和最终报告是否仍符合有效指令。Trek 将带修订号的任务要求与未决操作分开维护，按原操作号向执行方核对结果。我们以未知楼层巡检为实例，用世界事件重建实际检查集合与报告。三张开发楼层交叉设置有无途中改令和有无首充后决策进程中断。12 次离散仿真均满足预定条件，6 对重启与连续执行的动作序列一致。具备优先级竞争条件的楼层更换了首查对象，组合改令使路程增加 26.4 m。对 15 条人为构造的错误记录，检查动作、返程与数量仍接收 9 条，逐实体核对拒绝全部 15 条。结论限于受控中文、结构化观测和执行方保留原始结果的条件。跨任务迁移与实机可靠性仍待检验。

**关键词**　具身自主，长程任务规划，人机交互，运行时核验，故障恢复

[RUA 系统对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA) · [投稿前补证清单](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO) · [本次修订与证据边界](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

## 正文

- [I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
- [III　任务定义与可验证条件](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory)
- [IV　在线调度与恢复算法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)
- [V–VI　实验设计与结果](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)
- [VII　签收规则对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)
- [VIII–IX　讨论与结论](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion)
- [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)
- [数据说明与复算方法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement)

## 一条记录中的三个时刻

| Hall 改令并重启 | 观察到的行为 |
|---|---|
| 第 7 个动作 | 首查西区 85。原单先查中区 33。 |
| 第 42 个动作 | 已经充满，决策进程未收到回执。重开后按原号核对，保留此前两项检查。 |
| 第 102 帧观测 | 首次发现东区 45。先前的排除仍有效，最终报告单列该对象。 |

[查看实际检查顺序、距离和耗时](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) · [查看为什么四次检查仍可能查错](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)

## Abstract

A robot may receive revised instructions before it discovers the affected objects. Its controller may later restart after an operation takes effect but before confirmation. We study how to verify that subsequent actions and the final report satisfy the revised mission. Trek separates versioned task requirements from unresolved operations and reconciles uncertain outcomes with the executor. We instantiate this design in a floor inspection service and evaluate it against simulated world events. On three development layouts, we cross instruction changes with a decision-process interruption after recharging. All twelve discrete simulations met the specified acceptance criteria. Six matched pairs preserved their action sequences across restart. In the layout with competing priorities, the combined edits changed the first room inspected and added 26.4 m of travel. Checking action validity, return to origin, and visit count accepted nine of fifteen deliberately corrupted records. Entity-level verification rejected all fifteen. These results characterize a constrained Chinese instruction, structured observations, and a surviving executor. Transfer to other tasks and reliability on physical robots remain open.

**Index Terms** Robot autonomy, task planning, human–robot interaction, runtime verification, fault recovery.

[Read the full manuscript →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [阅读中文正文 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
