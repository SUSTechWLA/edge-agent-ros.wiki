[[/images/xlerobot-orbit.webp|alt=Edge Agent ROS · XLeRobot 前置双臂模型]]

[**看 XLeRobot 从空图扫描园区**](https://sustechwla.github.io/edge-agent-ros/survey/index.html) · [回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio) · [三维场地](https://sustechwla.github.io/edge-agent-ros/explore/index.html) · [研究手稿](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [开发文档](https://github.com/SUSTechWLA/edge-agent-ros/tree/main/docs) · [English](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/README.en.md)

## 电量不足时，机器人能否回来接着扫？

从 E1 门外出发，XLeRobot 在端侧感知仿真中行进 **207.65 公里**，进出 33 栋楼的首层，完成 37 次回桩续扫。回放将估计位姿、局部回波、累计点云、语义和电量放在一条时间轴上。室外来自自采 LAS，室内为补建。真实充电硬件与实车定位尚未验证。

[首次进楼](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=indoor) · [回桩](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=dock) · [充电](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=charge) · [续扫](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=resume) · [完成图](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=finish) · [验收报告](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd143-survey.md)

## 跨楼导航时遇到封路，还能自己回去吗？

给机器人一句话，让它探索楼内外、保存地图、访问两个地标，再回到起点。工单里没有目标坐标。第 142 轮仿真中，XLeRobot 从 G8 出楼，进入 G4，再沿自己建的图返航。全程 49.08 米，最终距起点 3.47 厘米。

| 从这里看 | 观察机器人如何判断 |
| --- | --- |
| [自主选点](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=outside) | 切换当前帧与累计点云，对照地图修订和未知格，查看下一站如何选出。 |
| [受阻重算](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=blocked) | 新扫描否决旧路径，机器人停稳后重新规划。第 142 轮由本地确定性流程完成恢复。 |
| [重启续办](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=restart) | 执行回执中断后，Agent 重启并按原操作号核对进度。 |
| [本地模型参与的七次往返](https://sustechwla.github.io/edge-agent-ros/missions/index.html#endurance) | 第 146 轮录像中，90.89 秒遇阻，94.84 秒本地模型读二维栅格后建议重规划。109.17 秒通过新观测与规划复核，网关才再次派发。 |

室外来自自采 LAS 重建，室内为仿真补建。两次录像分别记录独立运行。[逐层查看 112 层与室外区域](https://sustechwla.github.io/edge-agent-ros/atlas/index.html) · [核对六次运行和三次失败](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd141-missions.md)

## 一条自然语言委托，机器人怎样执行到底？

[远行 Trek 研究手稿](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)研究机器人在开放环境中怎样持续遵循用户的要求。导航、建图和坐标汇报检验技能组合与动作次序，动态通道检验目标发现，长程巡检案例把途中改令、进程恢复和报告核验放进同一张工单。各组使用独立的开发记录，与上方园区回放分别评价。

[英文全文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [RUA 系统对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA) · [数据复算](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [版本记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

[英文 PDF · 13 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.pdf) · [全文、LaTeX 与数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip) · [实验待办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

[启动仿真](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/handbook.md#快速运行) · [软件许可](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)
