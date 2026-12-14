[[/images/section-viewer.png|alt=三维模型]]

## XLeRobot　216 窗独立回放

[**打开 XLeRobot 第 009 窗**](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-9)　·　[偏差峰值 163](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-163)　·　[偏差峰值 209](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-209)

[[/images/xle-window-009.png|alt=XLeRobot 009 窗，工位、头部和腕部视角、局部栅格、接触、回执和逐窗误差]]

默认回放显示高位接近组的 216 次独立仿真。每次都能查看移动、停靠、抓合、抬升和落位。每窗从对应初始条件单独启动。头部和腕部画面取自仿真采样或按该窗的姿态重渲染。完整采样和判据见[回放说明](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd120-replay.md)。

## 两个机体，分开核对

[[/images/paired-high.png|alt=XLeRobot 工位抓放复跑，抬升检查时的三机位画面和同步回执]]

[在官网旋转与分解双臂模型](https://sustechwla.github.io/edge-agent-ros/)　·　[上游 XLeRobot](https://github.com/Vector-Wangel/XLeRobot/tree/7af6d56384391a04f5e9ec4978639eb59c0bf113)　·　[许可与修改](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)

**XLeRobot 仿真**　选中 004 条件，点击“抬升”，在低位和高位之间切换。对照同一时刻的工件高度、头部和腕部相机。仿真采用右臂、几何逆解和差速底盘代理。左臂保持待机。

[低位接近](https://sustechwla.github.io/edge-agent-ros/player/index.html#xl-004-low)　·　[高位接近](https://sustechwla.github.io/edge-agent-ros/player/index.html#xl-004-high)　·　[432 条记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/evidence/sdd119/xlerobot.csv)　·　[查看验收范围](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd119-simulation-replay.md)

## SO-101　从相机画面看一次抓放

**[打开第 4 个窗口 →](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-4)**　 · 　[对照第 5 个窗口](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-5)　 · 　[逐窗记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)

先看腕部相机，再看夹爪接触。第 4 个窗口里，工件最终落在目标位置，抓持核验却没有通过。切到第 5 个窗口，比较策略切换前后的动作和判定。

| 视角 | 可以核对什么 |
|---|---|
| 前置相机、腕部相机 | 比较工件与夹爪的相对位置，查看闭合和释放过程 |
| 外部观察视角 | 对照关节状态和接触记录，查看抬升、搬运与放置 |
| 局部地图 | 在自采外场 LAS 生成的静态栅格上跟踪底盘往返轨迹 |

所有 216 个窗口都能单独打开。原始视频未保存，三个视角由 MuJoCo 使用 SO-101 仿真模型和原始控制指令重新渲染。局部栅格来自外场扫描，画面和接触状态来自仿真。

拖动时间轴，或直接跳到[首次抓持失败](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-1)、[触发练习](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-4)、[补能中断](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-18)和[任务结束](https://sustechwla.github.io/edge-agent-ros/player/index.html#so-216)。72 小时按调度时钟计算，物理仿真累计推进 4,061 秒。等待、练习和补能按事件计时。

<a name="offline"></a>

## 离线查看

完整解压 [Edge-Agent-ROS-3D.zip](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)，保留同级的 `media/` 目录，再用浏览器打开 `Edge-Agent-ROS-3D.html`。单独复制 HTML 会缺少画面。离线包内含 440 段视频，为控制下载体积重新编码，保留原时间和读数。

首页使用前置版双臂的可视网格。展示灯光、面板、相机装饰和计算盒不参与实验。两组回放均为仿真，页面没有机器人控制接口。
