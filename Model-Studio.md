[[/images/section-viewer.png|alt=三维模型]]

## 从底盘到夹爪

**[浏览器直接开始 3D 回放 →](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)**　 · 　[打开项目官网](https://sustechwla.github.io/edge-agent-ros/)

[[/images/mission-replay.gif|alt=交互应用演示，轮臂旋转、分解、线框与时间轴回放]]

**[下载交互式模型 · ZIP](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)**　 · 　[在线展开任务记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)　 · 　[阅读轮臂试验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)

在线体验无需安装。使用离线版时，解压后用浏览器打开 **Edge-Agent-ROS-3D.html**。全部模型与渲染代码已内嵌，断网也能查看。拖动改变视角，用滚轮或双指缩放。选择“分解”展开底盘、机械臂与感知组件。选择“线框”查看内部几何，“复位”回到初始视角。

**回到第 4 个窗口**　播放或拖动电量曲线，按方向键逐次查看。点击事件可直接跳到失抓、练习、切换策略、充电中断与任务结束。数字来自 216 条仿真记录，三维模型仅展示机构关系。

<details>
<summary>打开静态结构图</summary>

[[/images/edge-hero.png|alt=Edge Agent ROS 轮臂概念模型]]

</details>

| 从哪里看 | 设计表达 | 对应系统问题 |
|---|---|---|
| 车体前沿 | 视觉模组与底盘 | [传感器观测怎样交给任务层](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture) |
| 旋转基座 | 移动底盘与操作臂共用工作空间 | [到达之后能否操作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) |
| 橙色工件 | 夹爪、保持与释放 | [怎样判别一次抓放真正完成](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) |

此模型用 Three.js 创建，背景为程序生成的点阵。车壳、机械臂和传感器用于解释系统关系，尺寸、外观与关节构造不能作为装配依据。它与实验中的 SO-101 物理模型分别维护，不含原始外场点云，也没有机器人控制接口。
