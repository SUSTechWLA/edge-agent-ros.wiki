[[/images/section-proof.png|alt=实验与适用边界]]

[项目首页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 / 　[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　[签收对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)

## 当前论文实验

[跨任务实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)涵盖 64 条中文请求的技能组合对照、24 次软件回环，以及 12 个搜索场景与它们的镜像。[长程任务综合案例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)保留 12 单离散仿真，[交付核验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification)单独分析 3 条正确记录与 15 条构造错误。每组单独计分。

[下载与复算](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [下一轮配对计划](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

---

以下为按项目保留的独立实验档案，未并入当前论文结果。

## 自主建图与跨楼导航

[从空图出发](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=mapping) · [核对受阻与恢复](https://sustechwla.github.io/edge-agent-ros/missions/index.html?at=blocked) · [本地模型建议](https://sustechwla.github.io/edge-agent-ros/missions/index.html#endurance) · [六次验收结果](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd141-missions.md)

| 实验 | 观察结果 | 验证范围 |
| --- | --- | --- |
| 第 142、143 轮 | 分别行驶 49.08 米和 55.29 米。两轮各遇阻两次、重启一次，最终都返回起点。 | XLeRobot 在 G8、G4 首层及其间室外道路连续行驶。模型关闭。 |
| 第 146 轮 | 七次往返，16 次穿门。运行期间本地模型提出一次重规划建议。52 页共 6,546 条导航事件与原始数据库一致。 | 独占仿真资源，控制与模型均离线。第 141 轮归档失败，第 144、145 轮在并行负载下未通过。 |
| [逐层探索](https://sustechwla.github.io/edge-agent-ros/atlas/index.html) | 112 个室内楼层自由车心格全部观测，室外覆盖 99.3644%。 | 113 组独立二维试验采用理想位姿，未验证整车连续跨层。 |

自采 LAS 用于重建室外环境，楼内结构由仿真补建。x86 限额试验仍需在 Orin NX 上验证。以下论文数据独立统计。

## 历史研究　持续进化的三组对照

| 问题 | 结果 | 复查 |
|---|---|---|
| 更早的能力是否保留？ | 三个种子共享 72 个条件。与直接父版比较，选版新增 21 项且没有丢失。与 v4 比，新增 66 项，丢失 11 项。 | [VI-Q 逐项比较](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit) |
| 候选成绩能否直接计入收益？ | XLeRobot 在 48 个仿真布局中通过 45 个。按组保留两组原策略后，同批计分为 32/48。 | [VI-U 选版](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution) |
| 撤回后是否还会派发？ | 固定目录组 5/5，逐代重启组和受管常驻组均为 0/5。常驻换版首单较快，常态请求较慢。 | [VI-T 开发机测量](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution) |

[下载三组复核材料](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip) · [逐项实验方法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#managed-skill)

## XLeRobot　历史同条件复跑

[历史实验与离线回放说明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline)

复用历史窗口中的 216 个横向偏移，在相同扫描工位独立初始化。出发、返程、七阶段操作与评分分别留证。低位接近 0/216 通过，高位接近 216/216 通过。偏移仅约 ±2 mm，初始姿态由人选择。右臂使用几何逆解，底盘为差速仿真代理，相机用于查证。未复跑长程调度或视觉学习。

[432 条记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/evidence/sdd119/xlerobot.csv)　·　[查看验收范围](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd119-simulation-replay.md)

## 01　连续任务

[查看历史任务记录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay) · [历史离线包](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline)

[[/images/mission-energy.png|alt=模拟电量、补能中断与操作成败的逐窗口记录]]

**[展开 216 个窗口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)**　 · 　**[下载 216 行数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/mission-windows.csv)**　 · 　[实验方法与两个时钟](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)

每个窗口长 20 分钟。折线的首点为初始电量，其余点为窗口末电量。橙点是发生接触中断的补能窗口。底部每格对应一次完整抓放判定，橙色表示抓持核验未通过（`grip_lost`）。

[第 4 个窗口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Mission-Replay)的夹爪闭合时缺少固定指接触，最终落位检查却通过了。原始视频未保存，历史离线包使用原控制指令在 MuJoCo 中重新渲染。

| 记录 | 观测值 | 怎样解释 |
|---|---:|---|
| 同一工位完整抓放 | 212 / 216 | 前 4 次抓持核验失败均计入，环境逐次补料，所有窗口属于同一条连续轨迹 |
| 最终落位检查 | 216 / 216 | 只检查末端结果，抓持过程另行核验 |
| 物理仿真 | 4,061 s | 约 280.87 m 往返，未重置前台底盘与机械臂 |
| 调度时钟 | 72 h | 等待、练习与补能在静止期间按事件计时 |
| 模拟补能 | 37 次 | 8 次接触中断，最低模拟电量 35.74% |
| 丢失动作确认 | 18 次 | 以原操作号对账，1,512 个动作无重复派发 |
| 单进程资源 | 2 个逻辑核 / 4 GiB | x86 主机，峰值私有提交约 2.31 GiB，未测整板负载 |

CSV 以小时标记窗口起止，带 ms 的列以毫秒计，pct 为百分数，距离和位置误差以米计。active_ms 是实际推进的物理时间。补能、中断、练习和静止等待另按调度时钟计时。充电电流和接触来自模拟器，不能据此推算硬件续航。

## 02　学习的收益和损失

[[/images/transfer-figure.png|alt=跨代能力得失。三个种子共享 24 个布局，每个布局复用三种相机俯仰角。]]

左侧按验证结果选版，右侧单列全部候选。两条未晋级的链合计新增 38 项、丢失 3 项。保留父版同时放弃了这 38 项潜在收益，避免了 3 项退化。

| 训练种子 | 基线 ACT | 既有策略 | 新补偿候选 | 候选相对父版新增 / 丢失 | 按验证选版 |
|---|---:|---:|---:|---:|---:|
| 17 | 36 | 49 | 64 | +17 / −2 | 49 |
| 43 | 42 | 48 | 69 | +21 / 0 | **69** |
| 89 | 31 | 46 | 66 | +21 / −1 | 46 |

每行是 72 个组合测试，三个种子共享几何布局。准入由独立验证组决定，表内测试成绩不参与选版。首轮参考板位置造成名义工况误修正，三版均拒绝。表中给出另行登记的第二轮，只有种子 43 获准。详情见[正文 VI.Q](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)。

## 03　边缘计算的限制

在相同的 10 秒观测有效期内，4B 只读规划采用精简协议后由 0/8 变为 6/8，1.5B 由 2/8 变为 0/8。固定句式对照 16/16，覆盖范围仅限预定义表述。首轮推理内存峰值超出预算 16 KiB，预留 128 MiB 后满足原 5 GiB 限制。没有派发任何动作。[模型与观测实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)

## 04　其他试验及复核入口

| 研究问题 | 证据 |
|---|---|
| 复用流程能否减少调用 | [旧版分层实验](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip) · [实现契约](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2) |
| 地图到达与世界坐标是否一致 | [旧版导航与交接](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip) · [接收时序](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S5) |
| 任务中断与恢复如何评分 | [任务续办](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4) |
| 旧能力是否在更新后丢失 | [视觉策略审计](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6) · [新实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning) |
| 哪些结论仍需实机检验 | [实机实验计划](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S7) |

以上为论文配套摘要与选定的分时数据。原始 LAS、传感器帧、模型权重、设备配置、内部运行日志均不随本页发布。分布变化、真实能源曲线、持续热负载与人工接管仍需单独验证。
