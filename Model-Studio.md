## 从空图出发，机器人怎样选择下一站？

[**开始探索**](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=mapping) · [出楼](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=outside) · [进入 G4](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=indoor) · [复用路线](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=return) · [受阻重算](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=blocked) · [重启续办](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=restart) · [返航](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=finish)

第 142 轮用一句受支持的中文指令启动建图和导航。端侧流程把工单拆为两项任务。它先记录起点，根据开口和探索边界选择六个目标，保存地图，再从走过的轨迹中选择地标。页面可逐项核对 [11 次规划](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/site/missions/decisions.json)。

### 同一时刻看三处

1. **点云地图**　切换「当前帧 ＋ 全局」「仅当前帧」和「累计全图」。让机器人保持在视野里，观察新扫描如何扩大已知范围。首个候选附近有 348 个潜在未知格，实际新增面积要等观测后才能确认。
2. **前视与局部激光**　按暂停对照障碍位置。测距与融合位姿每秒 10 次，三维快照每秒 1 次。前视 RGB-D 按本次封存位姿离线重渲染。只有通过可见性和深度复核的点才取相机颜色。相机未参与在线驾驶。
3. **决策与运动**　看地图修订、直线通行检查、候选目标与规划来源。返程时两次遇阻，底盘先停稳，ROAM 再规划。下方两次模型分析是事后复测，均错过当时的决策窗口。

### 本地模型什么时候真正参与了恢复？

打开[第 146 轮的七次往返录像](https://sustechwla.github.io/edge-agent-ros/missions/index.html#endurance)。按录像时钟，90.89 秒遇阻，94.84 秒本地 Qwen2.5 1.5B 根据局部栅格给出 `replan` 建议。新观测和规划通过后，109.17 秒再次派发。模型不能直接发速度指令。整轮行驶 239.65 米，穿门 16 次，定位误差 P95 为 3.84 厘米。

[六轮验收与失败记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd141-missions.md) · [逐层探索](https://sustechwla.github.io/edge-agent-ros/atlas/index.html) · [浏览三维场地](https://sustechwla.github.io/edge-agent-ros/explore/index.html) · [按压开门](https://sustechwla.github.io/edge-agent-ros/lab.html#door) · [桌面推箱](https://sustechwla.github.io/edge-agent-ros/lab.html#bench)

<a name="history"></a>

## 历史工位实验

以下数据供复核历史论文。原窗口号与当前导航录像没有对应关系。

- **XLeRobot** 在相同工件偏移下独立比较两种人工设定的接近姿态。第 4 窗的[低位](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L8)和[高位](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L9)分别有 0 指和 2 指接触。可对照[第 9 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L19)及高位落位偏差最大的[第 163 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L327)、[第 209 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv?plain=1#L419)。[432 条配对数据](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/xlerobot.csv) · [验收条件](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd119-simulation-replay.md)


<a name="offline"></a>

## 离线查看旧工位

完整解压 [Edge-Agent-ROS-3D.zip](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)，保留同级的 `media/` 目录，再打开 `Edge-Agent-ROS-3D.html`。包内有两个机体的 440 段重新编码视频和两份 CSV。包内数据适用于历史论文复核。

[查看双臂模型](https://sustechwla.github.io/edge-agent-ros/) · [上游 XLeRobot](https://github.com/Vector-Wangel/XLeRobot/tree/7af6d56384391a04f5e9ec4978639eb59c0bf113) · [许可与修改](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md)
