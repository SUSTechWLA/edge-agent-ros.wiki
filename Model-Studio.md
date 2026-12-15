## 跨楼配送 · 看同一时刻的画面和记录

[**从东楼取件开始**](https://sustechwla.github.io/edge-agent-ros/player/index.html#pickup) · [按门出楼](https://sustechwla.github.io/edge-agent-ros/player/index.html#exit) · [停车绕行](https://sustechwla.github.io/edge-agent-ros/player/index.html#detour) · [进入西楼](https://sustechwla.github.io/edge-agent-ros/player/index.html#entry) · [核对交接](https://sustechwla.github.io/edge-agent-ros/player/index.html#handoff) · [空载返程](https://sustechwla.github.io/edge-agent-ros/player/index.html#return) · [返岗](https://sustechwla.github.io/edge-agent-ros/player/index.html#finish)

点击小画面交换车载和随行视角。按暂停后用左右按钮逐帧查看。**时间轴显示仿真时刻**，16 分 41.6 秒的任务按路段变速采样，视频约 110 秒。

| 仿真时刻 | 可以核对什么 |
| --- | --- |
| [00:38.6](https://sustechwla.github.io/edge-agent-ros/player/index.html#exit) | 观察机器人驻车按门，再看门净宽变化 |
| [05:31.2](https://sustechwla.github.io/edge-agent-ros/player/index.html#detour) | 路线图标出管制区，车速降至零后才重新规划 |
| [08:22.2](https://sustechwla.github.io/edge-agent-ros/player/index.html#handoff) | 核对资料包 A5-031、岗位和确认回执。08:25.1 卸载，载荷从 650 克变为零 |
| [16:41.6](https://sustechwla.github.io/edge-agent-ros/player/index.html#finish) | 返岗后核对总里程和空载状态 |

[查看原始读数](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/evidence/sdd131/drive.json) · [实验报告和两次拒收记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd131-office-delivery.md) · [独立按门测力实验](https://sustechwla.github.io/edge-agent-ros/lab.html#door) · [论文补充](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution)

回放只展示正常工单。外场来自实采点云，室内和门为补建。工作人员装卸、签收和封路信号由仿真事件提供。该实验未测实车交付或自主抓放。

<a name="history"></a>

## 历史工位实验

旧工位播放器已下线。旧书签会进入新工单取件阶段，原窗口号与配送时间无对应关系。

- **XLeRobot** 在相同工件偏移下独立比较两种人工设定的接近姿态。第 4 窗的[低位](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L8)和[高位](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L9)分别有 0 指和 2 指接触。可对照[第 9 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L19)及高位落位偏差最大的[第 163 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L327)、[第 209 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L419)。[432 条配对数据](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv) · [验收条件](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd119-simulation-replay.md)
- **SO-101** 的[216 个窗口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)来自一次连续调度。对照[第 4 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L5)与[第 5 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L6)，查看触发练习和改用新策略的先后。

<a name="offline"></a>

## 离线查看旧工位

完整解压 [Edge-Agent-ROS-3D.zip](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)，保留同级的 `media/` 目录，再打开 `Edge-Agent-ROS-3D.html`。包内有两个机体的 440 段重新编码视频和两份 CSV。原包保留旧实验，不含跨楼配送。

[查看双臂模型](https://sustechwla.github.io/edge-agent-ros/) · [上游 XLeRobot](https://github.com/Vector-Wangel/XLeRobot/tree/7af6d56384391a04f5e9ec4978639eb59c0bf113) · [许可与修改](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)
