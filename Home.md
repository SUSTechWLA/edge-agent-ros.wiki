[[/images/edge-orbit.gif|alt=Edge Agent ROS · 三维轮臂概念模型，移动底盘搭载机械臂和双目视觉]]

<div align="center">

**[交互官网 ↗](https://sustechwla.github.io/edge-agent-ros/)　 / 　[3D 体验](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)　 / 　[任务回放](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)　 / 　[研究论文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　[实验数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　 / 　[系统架构](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Architecture-and-DSH-Harness)　 / 　[源代码](https://github.com/SUSTechWLA/edge-agent-ros)**

</div>

**[在线进入第 4 次失抓 →](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)**　 · 　**[↓ 下载离线交互页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)**　

旋转轮臂、分解结构，沿时间轴逐次查看 216 个窗口。选择在线体验即可直接操作。

<details>
<summary><strong>▶ 在这里看交互演示</strong>　·　分解、线框与关键事件</summary>

[[/images/mission-replay.gif|alt=轮臂分解和五个事件的交互演示]]

[免下载查看全部 216 个窗口 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)

</details>

## 一条任务，三次判断

**Edge Agent ROS** 是运行在机器人端的具身智能体框架。语言模型负责理解新任务，已验证的流程可以直接复用。每次执行前，控制层仍要检查当下的权限和环境。动作结束后，独立观测决定任务是否完成。

| 01　现在能做吗 | 02　这次做到了吗 | 03　下次会更好吗 |
|---|---|---|
| 改派之后，旧计划可能仍有路可走。接收端再次核对当前任务和授权。 | 底盘报告到站后，继续检查停稳、末端位置和物体是否交付。 | 新旧策略做同一组任务，逐项检查新增成功与丢失的旧能力。 |
| [权限与执行 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture) | [到站与交付 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) | [学习与晋级 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning) |

## 72 小时里，第四次失抓改变了什么？

在自采外场扫描重建的同一工位，轮臂连续四次没能握住工件。系统据此申请隔离练习。更新策略在独立组合验证中由 **9/16 提升到 16/16**，通过验收后接续完成 **212 次**抓放。

[[/images/mission-energy.png|alt=216 个窗口的模拟电量曲线，前四次失抓，更新后连续完成 212 次，充电中断 8 次]]

同一任务经历了 37 次模拟补能和 18 次动作回执丢失。逐条复核 1,512 段动作，没有发现重复派发。**72 小时是调度时长**，其中移动、补料、抓放与复位推进了 4,061 秒物理仿真。静止等待和充电按事件推进。

<details>
<summary><strong>04　为什么找到回执，仍然算失败？</strong></summary>

机械臂抬升时确认消息丢失。系统按原操作号查到执行记录，没有再抓一次。独立观测却发现夹爪没有持续握住工件。这次对账证明了动作已执行，物体交付仍记为失败。

[展开对账记录 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay#receipt)

</details>

<details>
<summary><strong>18　第一次充电中断时，电量如何变化？</strong></summary>

模拟电量从 36.51% 变为 44.04%。中途中断的 30 秒只扣耗电，重新确认接触和电流后才续办。窗口末的净变化还计入了行驶、操作和静止等待。

[对照补能数据 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay#charge)

</details>

[查看实验条件与失败记录 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　 · 　[下载逐窗口 CSV](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/mission-windows.csv)

## 跨工位的结果更难

同一工位学会一项操作，并不能回答换物件后是否仍然可靠。在新工件和不同相机俯角下，三个候选的总分都提高了。逐个布局复核时，其中两版丢失了旧成功。系统只采用了通过全部验证的一版。

**[阅读研究手稿 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)**　 · 　[查看三个种子的对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)　 · 　[下载论文与插图](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip)

---

**开始使用**　[首次部署](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Edge-First-Deployment-and-Self-Test-Guide)　 · 　[ROS 与 SLAM 适配](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Heterogeneous-ROS-Adapter-and-SLAM)　 · 　[English guide](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Edge-First-Deployment-and-Self-Test-Guide-EN)

*首屏为原创概念建模。实验数据来自分层仿真与受限计算环境，完整实机任务仍待验证。*
