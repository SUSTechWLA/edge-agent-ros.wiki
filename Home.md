[[/images/xlerobot-orbit.webp|alt=Edge Agent ROS · XLeRobot 前置双臂模型]]

<p align="center"><strong>让 ROS 2 机器人听懂任务、复用技能、核验结果。</strong></p>

<div align="center">

[**XLeRobot 复跑**](https://sustechwla.github.io/edge-agent-ros/player/index.html#xl-004-high)　 · 　[SO-101 长程回放](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)　 · 　[手稿](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　 · 　[文档](https://github.com/SUSTechWLA/edge-agent-ros/tree/main/docs)　 · 　[English](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/README.en.md)

</div>

## 同一个工位，换一台机器人

XLeRobot 的右臂从低位接近时会碰落工件。切换到高位接近，观察哪一刻形成双指接触。两种起始姿态均为人工设定，左臂待机。每次只复用原任务的工件偏移，独立完成往返、抓取和交付。

[低位接近](https://sustechwla.github.io/edge-agent-ros/player/index.html#xl-004-low)　·　[高位接近](https://sustechwla.github.io/edge-agent-ros/player/index.html#xl-004-high)　·　[432 条记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/evidence/sdd119/xlerobot.csv)　·　[查看验收范围](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd119-simulation-replay.md)

## 工件放到了目标位置，为什么还算失败？

在第 4 个窗口，工件最终落位合格，夹爪闭合时却缺少固定指接触。机器人按原操作号找回回执，保留这次抓持失败，随后触发练习。切到第 5 个窗口，对照腕部相机和接触记录，看新策略首次通过完整核验。

[04　抓持未通过](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)　 · 　[05　换版后通过](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-5)　 · 　[18　充电中断](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-18)

[回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio)　 · 　[旋转查看 XLeRobot](https://sustechwla.github.io/edge-agent-ros/)

原始视频未保存。回放使用原始控制指令，在 MuJoCo 中重新渲染 SO-101 的相机画面，并同步展示自采外场扫描局部栅格、底盘轨迹和关节状态。

<details>
<summary>在哪里核对记录？</summary>

[216 个窗口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)共享同一工位的连续状态。72 小时为调度时长，物理仿真实际推进 4,061 秒。216 次最终落位检查均通过，前 4 次抓持核验失败，完整任务通过 212 次。跨工位测试中只有一个种子通过全部晋级条件。[对照三个种子](https://sustechwla.github.io/edge-agent-ros/#learning) · [本地复核方法](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/research.md)

</details>

[启动仿真](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/handbook.md#快速运行)　 · 　[离线回放 ZIP](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)（[完整解压说明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline)）　 · 　[下载论文与插图](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip)

[软件许可与非商业使用范围](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)
