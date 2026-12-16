[[/images/section-research.png|alt=研究论文]]

# 确定性优先的具身自主架构——权限分离、技能固化与持续进化

*Deterministic-First Embodied Autonomy: Authority Separation, Skill Consolidation, and Continual Improvement*

**研究手稿**　2026-12-15 · Wiki 03　 · 　[下载论文、11 幅原图与补图及数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip)　 · 　[版本与引用](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

研究从三个问题出发。模型提出的计划，谁有权执行？一项动作有了回执，怎样知道任务真的完成？学习完成以后，怎样量出新获得和丢失的能力？

**一次更新带来了什么？**　三条训练链按验证结果选版后，相对直接父版新增 21 项成功，丢失 0 项。改用早期视觉策略 v4 作参照，新增 66 项，仍有 11 项未恢复。三条链共享 24 个仿真布局。[核对每个条件](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit) · [下载复算材料](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip)

**从这里开始**　[读论文第一节 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)　 · 　[从候选到下一张工单](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution)　 · 　[看 72 小时任务记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

**端侧任务从接单到复用**　[补充实验 S8](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S8) 逐项核对 161 米长线的到站与停稳、同一录制上的 36 个请求，以及两次示范后更换对象和句式的结果。S8 为在线增补，下载包保留 Wiki 03 原版。

**一小时后，机器人还知道自己在哪吗？**　[查看 1 kWh 单次回放](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=path-e)可直接跳到第 60 分钟。累计行驶 888.986 m，最后一个有效车姿之后有里程计但未配到同期点云。回放保留最后一拍原始传感器计数，空缺车姿不补算。近访上界仅 0.929%，室内标记 0 / 33。两条并发任务也在相近墙钟时间停止，原因尚未查明。[补充试验 S10.11](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/thesis/SDD-144-raw-sensor-survey.md)给出了三组误差、停止条件与资源记录。

**第十次重返为什么停下？**　[重力对齐后的 5 Wh 复测](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=dock-o)中，机器人十次回到中断点，前九次带来新增观测，第十次立即返航。末轮即使有触点并收到了停机指令，也未计作有效续扫。[补充试验 S10.12](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/thesis/SDD-144-raw-sensor-survey.md)对照同种子单次结果 4/5 与 9/10。两条试验都未满足全部重返有效的要求。

**定位没断，为什么还会停下？**　[2 小时满电回放](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=path-j)连续行驶 1,745.06 m，末 90 秒在撤退区域反复移动，净位移仅 0.92 m。[S10.13](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/thesis/SDD-144-raw-sensor-survey.md)列出水平误差 P95 33.78 cm 和相对高程误差 P95 95.49 cm。近访上界 1.626%，室内标记 0 / 33。此次试验未通过全园验收。

**雷达回波不足时，车能停住吗？**　另一次满电仿真行驶 1,009.60 m，后雷达只收到 91 点，低于 100 点下限。该帧未入图，最后一拍仍有前行命令。修订后，在同一场地行驶中注入连续两帧 91 点，下一拍收到了零速与断充命令，但轮速仍为 4.94 rad/s。两次都记为任务失败。这个例子说明，数据被拒收、停车命令送达、车辆停稳需要分别验证。

**充电后，机器人继续扫到了新区域吗？**　[补充试验 S10.8–S10.10](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/thesis/SDD-144-raw-sensor-survey.md) 使用自采外场重建环境和模拟原始观测，机器人不读取世界位姿或通行边界。在 5 Wh 试验中，[六轮重返均扩图](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=dock-j)与[同种子仅两轮扩图](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=dock-extended)同时出现。前者耗尽预算时仍在运动，后者第三轮零增量后回桩阻断。另一次[充电六次、只重返五次](https://sustechwla.github.io/edge-agent-ros/survey/raw.html?run=dock-k)，第六次续程未结束。

**启动校正能否控制长程漂移？**　四条独立 1 kWh 满电轨迹的同帧复算中，三条水平误差 P95 减小，一条增大。退化试次的最大水平误差达到 2.15 m。轮速与定位方向核对可以在该记录上提前发现冲突，尚未证明自动重定位或全园连续覆盖。以上为仿真结果。本节为在线增补。

## 章节

| 方法与实验 | 补充材料 |
|---|---|
| [I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction) | [支撑材料与英文摘要](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) |
| [III　数学分析](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory) | [S1　证明与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1) |
| [IV　架构与算法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture) | [S2　实现契约](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2) |
| [V　分层实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) | [S3　标定与巡航](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S3) |
| [VI.A–O　执行与学习验证](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) | [S4　语义决策与续办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4) |
| [VI.P–S　持续学习与端侧推理](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning) | [S5　受理与终点复核](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S5) |
| [VI.T–W　持续进化与任务核验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution) | [S6.7–9　换版、移动操作与历史复核](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#managed-skill) |
| [VII–VIII　讨论与结论](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion) | [S6　视觉策略与执行审计](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) |
| [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References) | [S7　现场试验方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S7) |

## 摘要

移动机器人能否把一次失败转化为可复用的改进，取决于如何定位失效、保护已有能力并确认更新实际生效。本文提出确定性优先的具身自主架构。执行端在受理和写入时复核授权，编排器固化可重复的计算，学习服务从有来源的失败记录中提出受限候选。我们给出采样制动、走廊包含和授权时序的条件，并在相同布局上追踪由失败转为成功和由成功转为失败的两类变化。阶段微基准中，两种方法均通过 120 次，可挂起技能将逻辑模型调用从 322 次降至 24 次。297 个配对工况中，事务重绑定将过期受理从 54 次降至零，两组均完成 216 单。实扫场地的末段仿真中，45 次均满足地图到站判据，仅 34 次在世界坐标中也达标。在移动操作仿真中，接近参数候选通过 45/48 个迁移条件，按整组门槛选择后，同批任务通过 32/48。另一组仿真中，三个训练种子复用 72 个条件。按独立验证选版后，相对直接父版新增 21 项成功且未丢失已有成功。追溯到更早的视觉策略 v4，新增 66 项，丢失 11 项。开发机的只读计算试验中，回退后再拒绝错误候选，任务进程仍只答对 35/125 题。将历史验收提前到回退生效前，进程保留修正版，答对 125/125 题。另一次计时试验中，受管常驻进程相对逐代重启，换版至首单终态的配对用时中位数减少 403.464 ms，常态请求则增加 13.218 ms。结果支持将候选收益、批准范围和运行中的实际结果分别核验。运动与交付结果来自仿真，实板测量限于运动锁止条件。

**索引词**　具身自主，移动机器人，运行时监测，语义导航，技能固化，持续学习

---

[← 项目主页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[I–II　引言与相关工作 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
