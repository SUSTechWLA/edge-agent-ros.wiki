[[/images/section-supplement.png|alt=支撑材料与英文摘要]]

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　支撑材料与英文摘要　 · 　[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## 支撑材料

[S1 证明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1) · [S2 实现](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2) · [S3 导航与实板](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S3) · [S4 认知与恢复](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4) · [S5 接收与定位](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S5) · [S6 操作与学习](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) · [S7 实车方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S7)

S1 给出数学推导与反例。S2 记录系统接口、算法、配置和模型输入。S3 与 S4 保留分版本的系统试验及模型对照。S5 和 S6 补充接收位置、终端误差、流程与策略更新的逐组复核。S7 为拟议的实车试验，尚未采集结果。

### English abstract

Resource-constrained robots must reuse procedures without reusing stale permissions or mistaking action receipts for completed tasks. We present a deterministic-first architecture that separates motion control, spatial admission, skill orchestration, and on-demand reasoning. A model proposes registered entities and actions. Receivers revalidate the current assignment, and task-level observations determine which trajectories can enter reusable skills. We derive conditions for sampled stopping, embodiment-dependent spatial admission, selective recovery, and peer revision. We also decompose terminal error into local tracking, target reprojection, and localization components. In a staged benchmark, resumable skills reduced logical model calls from 322 to 24 while both budget-matched methods satisfied all 120 scenario criteria. Across 297 paired conditions, transactional rebinding reduced stale acceptances from 54 to zero with 216 completed orders in either arm. In a simulation reconstructed from field scans, three of eighteen accepted stops exceeded the same radius in world coordinates. Two bounded policy updates improved one grasping task, yet a separate multi-seed evaluation showed no clear advantage over random practice on unseen combinations. Across three training seeds, a fixture-constrained policy gained 5, 9, and 17 successes on the same 24 paired layouts. After changes in object geometry and camera pitch, only one of three calibration updates passed the promotion criteria. In a separate single-station simulation, four initial grasp losses triggered practice, followed by 212 successful cycles. The 72-hour schedule included 4,061 seconds of simulated motion and manipulation. Hardware measurements were stationary. These results distinguish the evidence needed to authorize motion, confirm outcomes, and reuse experience.

**Index Terms** — Embodied autonomy, mobile robots, runtime monitoring, semantic navigation, skill consolidation, continual learning.

[返回支撑材料](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [返回正文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)

---

[← 参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[S1　证明与反例 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1)
