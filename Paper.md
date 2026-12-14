[[/images/section-research.png|alt=研究论文]]

# 确定性优先的具身自主架构——权限分离、技能固化与持续进化

*Deterministic-First Embodied Autonomy: Authority Separation, Skill Consolidation, and Continual Improvement*

**研究手稿**　2026-12-14　 · 　[下载 Markdown 与 11 幅原图](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip)　 · 　[版本与引用](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

研究从三个问题出发。模型提出的计划，谁有权执行？一项动作有了回执，怎样知道任务真的完成？学习完成以后，怎样量出新获得和丢失的能力？

[查看交互式研究图表](https://sustechwla.github.io/edge-agent-ros/#learning)　 · 　[回放第 18 次工序](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-18)

**从这里开始**　[读论文第一节 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)　 · 　[直接看最新试验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)　 · 　[看 72 小时任务记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## 章节

| 方法与实验 | 补充材料 |
|---|---|
| [I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction) | [支撑材料与英文摘要](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) |
| [III　数学分析](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory) | [S1　证明与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1) |
| [IV　架构与算法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture) | [S2　实现契约](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2) |
| [V　分层实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) | [S3　标定与巡航](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S3) |
| [VI.A–O　执行与学习验证](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) | [S4　语义决策与续办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4) |
| [VI.P–S　持续学习与端侧推理](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning) | [S5　受理与终点复核](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S5) |
| [VII–VIII　讨论与结论](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion) | [S6　视觉策略审计](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) |
| [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References) | [S7　现场试验方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S7) |

## 摘要

移动机器人在执行改派任务时，原计划可能仍然可行，执行权限却已失效。同样地，到站回执未必表明机械臂已经具备操作条件，单项练习成功也不能保证组合能力得到保持。本文提出一种确定性优先的具身自主架构。编排器将可重复的计算固化为技能，接收端在受理和写入时重新核对授权，学习服务依据独立任务结果提出更新。本文给出采样制动、走廊包含和授权时序的条件，并用相同布局上成功与失败的双向变化约束版本晋级。阶段微基准中，两种方法均通过 120 次，可挂起技能将逻辑模型调用从 322 次降至 24 次。297 个配对工况中，事件重规划与事务重绑定均完成 216 单，过期受理分别为 54 次和零。在实扫场地的末段仿真中，三项改进全部启用时，45 次均符合原到站判据，其中 34 次的世界位置处于与地图相同的半径内。独立工位试验显示，仅增加相对位姿复核会阻断正常交付，加入限次反馈后恢复了九次正常交付。三个种子的视觉策略实验中，历史重放对组合任务的作用随课程改变。一次独立复测中，覆盖全部练习条件的候选完成 48/48 项单抓，仍丧失父版已完成的 17/61 项组合。新任务流在三个种子上均触发自主练习，前两轮六个候选全部被拒绝。在 24 个新组合布局上，加入夹具约束后，三个种子分别新增 5、9、17 次成功。换工件和工位后，三个标定补偿候选中只有一个通过晋级。另一次单工位仿真中，前四次失抓触发隔离练习，更新后连续完成 212 次。72 小时调度包含静止等待，物理仿真推进 4,061 秒。结果表明，授权、操作和版本替换分别需要与其作用范围相匹配的证据。实板测量限于运动锁止条件。

**索引词**　具身自主，移动机器人，运行时监测，语义导航，技能固化，持续学习

---

[← 项目主页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[I–II　引言与相关工作 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
