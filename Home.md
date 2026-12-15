[[/images/xlerobot-orbit.webp|alt=Edge Agent ROS · XLeRobot 前置双臂模型]]

[**看跨楼配送仿真**](https://sustechwla.github.io/edge-agent-ros/player/index.html) · [回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio) · [研究手稿](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [最新补充研究](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution) · [开发文档](https://github.com/SUSTechWLA/edge-agent-ros/tree/main/docs) · [English](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/README.en.md)

## 西楼没有确认收件，机器人会卸载吗？

XLeRobot 从东楼出发，把 650 克的会议资料送往西楼。先看[封路后停车绕行](https://sustechwla.github.io/edge-agent-ros/player/index.html#detour)，再看[收件核对](https://sustechwla.github.io/edge-agent-ros/player/index.html#handoff)。正常工单交接后空载返岗，仿真往返 361.09 米。另两次试验分别给错岗位和省去接收确认，机器人均保留了资料。见[配送记录与拒收试验](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd131-office-delivery.md)。

## 比上一版好，早期技能还在吗？

在另一组仿真中，三个训练种子复用 72 个条件。按验证决定选版后，与直接父版相比没有丢失成功项，与早期 v4 比却仍丢失 11 项。[查看逐条件对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit) · [下载复算数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip)

## 如何判断新技能真的生效？

[最新论文补充](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution)对照固定首版、逐代重启和受管常驻三种接入方式，分别检查换版、撤回和计算结果。这组开发机试验与上面的配送仿真独立。

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [实验数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [下载论文与插图](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip)

## 旧实验与使用说明

[SO-101 逐窗记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay) · [XLeRobot 高低位对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#history) · [历史离线包](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline) · [启动仿真](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/handbook.md#快速运行) · [许可与非商业使用范围](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)
