[[/images/section-supplement.png|alt=支撑材料与英文摘要]]

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　支撑材料与英文摘要　 · 　[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## 支撑材料

[S1 证明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1) · [S2 实现](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2) · [S3 导航与实板](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S3) · [S4 认知与恢复](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4) · [S5 接收与定位](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S5) · [S6 操作与学习](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) · [S7 实车方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S7) · [S8 端侧长程仿真与示范复用](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S8)

S1 给出数学推导与反例。S2 记录系统接口、算法、配置和模型输入。S3 与 S4 保留分版本的系统试验及模型对照。S5 和 S6 补充接收位置、终端误差、流程与策略更新的逐组复核。[S6.8](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#mobile-update)区分移动操作的选择、复用和交付证据。[S6.9](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#history-recheck)追查视觉策略的历史得失及技能回退后的实际输出。S7 为拟议的实车试验，尚未采集结果。S8 分开报告限核导航、只读查询和重启后学习的证据。

[补图 Q1 与五组实验数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip) · [版本与校验值](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

### English abstract

How can a robot use a failure to improve its next task while preserving capabilities that already work? We present a deterministic-first architecture in which receivers revalidate authority, the orchestrator consolidates repeatable procedures, and a learning service proposes bounded changes. We derive conditions for sampled stopping, corridor containment, and command admission. Paired tests count both gains and losses on matched layouts. In a staged benchmark, resumable skills reduced logical model calls from 322 to 24 while both methods passed all 120 scenarios. Across 297 paired conditions, transactional rebinding reduced stale acceptances from 54 to zero with 216 completed orders in each arm. In a field-scan simulation, 34 of 45 accepted stops met the same tolerance in world coordinates. A grasp approach candidate passed 45 of 48 simulated transfer cases. Applying the group acceptance rule yielded 32 successes on those same cases. In a separate simulation, three training seeds shared 72 conditions. Across the three runs, the versions selected by independent validation gained 21 successes and lost none relative to their immediate parents. Relative to the earlier v4 policies, they gained 66 and lost 11. On a development host, rejecting a faulty candidate after rollback left the running process with 35 correct answers out of 125. Checking historical examples before rollback kept the corrected version active and yielded 125 correct answers. In a separate timing test against restarts at each release, a persistent consumer reduced median paired time to the first terminal result by 403.464 ms and added 13.218 ms per steady-state request. These experiments distinguish candidate performance, approved scope, and observed effects. Hardware measurements were stationary.

**Index Terms** — Embodied autonomy, mobile robots, runtime monitoring, semantic navigation, skill consolidation, continual learning.

[返回支撑材料](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [返回正文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)

---

[← 参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[S1　证明与反例 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1)
