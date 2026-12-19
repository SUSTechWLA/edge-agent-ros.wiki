[[/images/section-research.png|alt=研究论文]]

# Trek：未知楼层长程巡检中的指令修订、故障恢复与任务核验

*Trek: Verifying Long-Horizon Robot Inspections under Instruction Changes and Execution Interruptions*

**公开研究手稿 · Wiki 04 · 2026-12-20**　[全文与复算包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki04.zip) · [按步骤核对](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [历史版本](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

> 第一步已受理，用户先说“东区的会议室先别去了，其他照旧。”随后又说“优先检查西区。”它还没看见东区的门牌。第一次充满电时，决策进程又中断了。它回来时，怎样证明查的是用户最后要求的那些房间？

## 摘要

长程巡检中的目标集合随发现和用户改令而变化。补能后的进程中断还可能让机器人失去对上一次动作结果的确认。本文研究如何判断返回起点的机器人是否完成了最新要求。Trek 用带修订号的类别与区域约束筛选新发现的对象，将未决动作与用户改令分别记录，恢复时按原操作号向执行方取证。外部审查器从世界事件重建应查对象、检查顺序和待复核项。三张开发楼层各交叉设置有无改令和有无决策进程中断。12 次离散仿真均满足预定条件，6 对重启前后轨迹逐步一致。存在优先级竞争的楼层更换了首查对象，移动距离增加 26.4 m。对 15 条人为构造的错误记录，核对动作有效性、返程与检查数量仍会误收 9 条，逐项核对拒绝全部 15 条。结果限定于受控中文、结构化观测与执行方保留记录的条件。

**关键词**　长程巡检，具身自主，在线任务修订，故障恢复，任务核验

## 正文

- [I–II　问题与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
- [III　任务定义与可验证条件](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory)
- [IV　在线调度与恢复算法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)
- [V　配对实验与轨迹分析](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)
- [VI　签收规则对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)
- [VII–VIII　讨论与结论](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion)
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

A robot asked to inspect every meeting room on an unfamiliar floor must determine which rooms still require inspection as it explores. A user may revise the scope before some rooms become visible. A controller can also restart after charging succeeds but before it receives confirmation. We present Trek, which maintains revisioned inspection requirements separately from pending operations and reconciles uncertain outcomes with the executor by operation identifier. An external evaluator reconstructs required visits and checks the final report against simulated world events. We cross instruction changes with controller interruptions in three development layouts. All twelve discrete simulations satisfied the specified requirements. The six matched restart pairs preserved their action sequences. In the one layout with competing priorities, the revised order changed the first room visited and added 26.4 m of travel. Checking valid actions, return to origin, and visit counts accepted nine of fifteen deliberately corrupted traces or reports. Entity-level verification rejected all fifteen. The study assumes constrained Chinese instructions, structured observations, and a surviving executor. It does not estimate performance on unseen buildings or on physical robots.

[阅读全文 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction) · [项目首页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)
