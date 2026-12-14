[[/images/section-viewer.png|alt=三维模型]]

## 从底盘到夹爪

[[/images/edge-hero.png|alt=Edge Agent ROS 轮臂三维模型]]

**[下载交互式模型 · ZIP](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)**　 · 　[查看旋转演示](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 · 　[阅读轮臂试验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)

解压后用支持 WebGL 2 的浏览器打开 **Edge-Agent-ROS-3D.html**。全部模型与渲染代码已内嵌，断网也能查看。拖动改变视角，用滚轮或双指缩放。选择“线框”查看几何结构，选择“俯视”查看底盘布局。

| 从哪里看 | 设计表达 | 对应系统问题 |
|---|---|---|
| 车体前沿 | 视觉模组与底盘 | [传感器观测怎样交给任务层](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture) |
| 旋转基座 | 移动底盘与操作臂共用工作空间 | [到达之后能否操作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) |
| 橙色工件 | 夹爪、保持与释放 | [怎样判别一次抓放真正完成](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) |

此模型用 Three.js 创建，背景为程序生成的点阵。车壳、机械臂和传感器用于解释系统关系，尺寸、外观与关节构造不能作为装配依据。它与实验中的 SO-101 物理模型分别维护，不含原始外场点云，也没有机器人控制接口。
