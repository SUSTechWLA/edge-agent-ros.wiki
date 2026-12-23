# 远行 Trek

**面向开放世界环境中长程复杂任务的语言驱动具身自主性**

[交互官网](https://sustechwla.github.io/edge-agent-ros/) · [三栋楼回放](https://sustechwla.github.io/edge-agent-ros/?lang=zh#showcase) · [Wiki 09 研究代码](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/README.md) · [部署自检](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Edge-First-Deployment-and-Self-Test-Guide) · [English manuscript](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English)

## 行驶中丢失定位怎么办

[重定位与原任务续行](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Localization-and-Recovery)说明未知图、室内搬移和返充时分别能用哪些观测。附开发版的双故障注入、近桩制停与无参考停车记录。连续全园覆盖和实机验收仍待完成。

## 模型如何根据现场反馈作决定

[自主规划与端云实测](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Adaptive-Missions) · [自主委托独立代码](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/research/trek-194/README.md) · [分组报告](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd194-missions.md)

同一条补给委托，检查后分别送出了标签纸和记号笔。在局部可见的静态图中，最长一单经历 380 次模拟动作、28 次补能，模型参与两次决策。原题和补充题成绩分列。下方的 Wiki 09 论文与回放沿用各自的实验版本。

## 一份委托如何持续执行

> 检查所有排水泵和配电柜，异常时复核，低电回桩续办，最后返回汇报。

出发时没有完整清单。用户在途中追加应急药箱，又排除东区。机器人离开后，三个站点发生变化。它要知道哪些旧记录还有效，什么时候需要再走一趟，怎样在重启后核实已经发生的动作。

| 在哪一步 | 如何查证 |
|---|---|
| 充电已经生效，确认中断 | [看 520 条事件的复盘](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Replay-Guide)。从日志 10–11 查看第 5 次动作的原号回执。 |
| 追加药箱，又排除东区 | [看改令与确认的顺序](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)。已经合法完成的工作留在历史中，未来发现按新要求筛选。 |
| 回到变化站点还是看不清 | [看相机视角与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)。同一位置重复观察可能持续漏检。 |
| 回桩时能否签收 | [核对报告和独立站点](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)。单次演示完成 258 次模拟动作和 5 次补能，20 次异常复核，最终签收 58 项。 |

## Wiki 09　研究与产品

[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [English](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [英文 PDF，18 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [下载公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [版本与校验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

[产品接入](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Product) · [跨任务配对](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation) · [人工语料](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Language) · [RUA 系统对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA) · [研究待办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO) · [实机方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study)

变化通知准确时，按位置回查与全面回查均签收 32/32 单，前者累计移动 4,216 次，后者 8,478 次。变化没有留下任何通知时，按位置回查只签收 6/32 单。上述证据来自离散仿真，现场尚需验证能否可靠取得变化提示和动作回执。

## 项目与历史回放

[[/images/xlerobot-orbit.webp|alt=Edge Agent ROS · XLeRobot 前置双臂模型]]

[**看 XLeRobot 从空图扫描园区**](https://sustechwla.github.io/edge-agent-ros/survey/index.html) · [回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio) · [三维场地](https://sustechwla.github.io/edge-agent-ros/explore/index.html) · [研究手稿](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [开发文档](https://github.com/SUSTechWLA/edge-agent-ros/tree/main/docs) · [English](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/README.en.md)

### 电量不足时，机器人能否回来接着扫？

在简化的传感器仿真中，从 E1 门外出发，XLeRobot 在端侧感知仿真中行进 **207.65 公里**，进出 33 栋楼的首层，完成 37 次回桩续扫。回放将估计位姿、局部回波、累计点云、语义和电量放在一条时间轴上。室外来自自采 LAS，室内为补建。真实充电硬件与实车定位尚未验证。

[首次进楼](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=indoor) · [回桩](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=dock) · [充电](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=charge) · [续扫](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=resume) · [完成图](https://sustechwla.github.io/edge-agent-ros/survey/index.html?at=finish) · [验收报告](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd143-survey.md)

### 跨楼导航时遇到封路，还能自己回去吗？

给机器人一句话，让它探索楼内外、保存地图、访问两个地标，再回到起点。工单里没有目标坐标。第 142 轮仿真中，XLeRobot 从 G8 出楼，进入 G4，再沿自己建的图返航。全程 49.08 米，最终距起点 3.47 厘米。

| 从这里看 | 观察机器人如何判断 |
| --- | --- |
| [自主选点](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=outside) | 切换当前帧与累计点云，对照地图修订和未知格，查看下一站如何选出。 |
| [受阻重算](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=blocked) | 新扫描否决旧路径，机器人停稳后重新规划。第 142 轮由本地确定性流程完成恢复。 |
| [重启续办](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=restart) | 执行回执中断后，Agent 重启并按原操作号核对进度。 |
| [本地模型参与的七次往返](https://sustechwla.github.io/edge-agent-ros/missions/index.html#endurance) | 第 146 轮录像中，90.89 秒遇阻，94.84 秒本地模型读二维栅格后建议重规划。109.17 秒通过新观测与规划复核，网关才再次派发。 |

室外来自自采 LAS 重建，室内为仿真补建。两次录像分别记录独立运行。[逐层查看 112 层与室外区域](https://sustechwla.github.io/edge-agent-ros/atlas/index.html) · [核对六次运行和三次失败](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd141-missions.md)

[原始观测回放](https://sustechwla.github.io/edge-agent-ros/survey/raw.html)采用另一套条件，尚未证明原始传感器下的全园连续建图。各版本里程、充电次数和任务分母分开报告。

[启动仿真](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/handbook.md#快速运行) · [软件许可](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/licensing.md) · [提交勘误](https://github.com/SUSTechWLA/edge-agent-ros/issues/new?template=evidence.yml)
