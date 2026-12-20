<a name="replay"></a>

# 论文数据归档 · 72 小时历史调度记录

> **Wiki 09**　本页是历史调度记录。最新的长程实验证据请看[520 条事件复盘](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Replay-Guide)和[分组验收](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)。

[当前自主导航回放](https://sustechwla.github.io/edge-agent-ros/missions/index.html) · [实验数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio) · [历史持续学习实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning) · [历史换版实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution)

**工件放对了，为什么还判失败？** [第 4 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L5)的固定指未在闭爪时接触工件，抓持核验失败，随后触发练习。[第 5 窗](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L6)首次采用晋级策略，完整核验通过。

本文保留同一次 SO-101 调度的全部 216 个窗口。另见 [XLeRobot 独立复跑](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#history)，两台机器人只共用初始偏移条件。

[首次抓持失败](#lost)　·　[原号对账](#receipt)　·　[策略晋级](#promotion)　·　[充电中断](#charge)　·　[任务收尾](#finish)　·　[逐窗查阅](#windows)

[[/images/mission-energy.png|alt=前四次抓持核验失败，随后连续成功 212 次。电量曲线上的橙点对应 8 个充电中断窗口。]]

曲线从 65% 电量开始，随后每点对应一个 20 分钟窗口的末值。橙点标出充电中断，底部色带逐次标出抓放结果。表中“失抓”对应原始原因码 `grip_lost`，表示抓持核验未通过。216 次最终落位检查全部通过，前 4 次因抓持失败未通过完整核验。

> **仿真范围**　自采外场扫描重建的同一处工位，环境逐次补料。72 小时是调度时长，其中移动、补料、抓放与回位共推进 **4,061 秒**物理仿真。学习、补能及静止等待按事件计时。

原始视频未保存。历史离线包使用原始控制指令在 MuJoCo 中重渲染前置、腕部与外部视角。这些窗口仅用于复核历史论文，与官网跨楼导航录像独立计时。

[下载逐窗口 CSV](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/mission-windows.csv)　 · 　[历史离线包 ZIP](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)（[完整解压说明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline)）

**查看 CSV 原始行**　[失抓](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L2)　 · 　[练习](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L5)　 · 　[策略切换](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L6)　 · 　[充电中断](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L19)　 · 　[任务收尾](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L217)

## 六个关键窗口

时间按任务开始后的小时和分钟显示。点击任一行展开，查看与该窗口对应的证据。

<a name="lost"></a>

<details>
<summary><strong>00:00 – 00:20</strong>　第一次失抓　·　窗口 1</summary>

底盘完成约 1.30 m 往返。前 3 次均沿用原策略，抓持核验均未通过，尚未启动练习。

| 窗口 | 电量变化 | 抓放结果 |
|---|---|---|
| 1 | 65.00% → 63.33% | 失抓 |
| 2 | 63.33% → 61.66% | 失抓 |
| 3 | 61.66% → 59.99% | 失抓 |

[下一步 · 第 4 次为何触发练习 →](#receipt)

</details>

<a name="receipt"></a>

<details>
<summary><strong>01:00 – 01:20</strong>　回执找回，抓放仍失败　·　窗口 4</summary>

本轮动作回执丢失。系统沿用原操作号核对已执行的动作，没有再次派发。抓持核验连续第四次失败。

- 抓合检查时，固定指没有接触工件。工件抬高了 **28.6923 mm**，最终落位检查通过，完整抓放仍记为 `grip_lost`。
- 这一窗口触发一次隔离练习与验证，调度计时 **97.66 秒**。
- 作业 18.85 秒，电量从 59.99% 降至 58.21%。本次失败保留在总成绩中。

[下一步 · 何时真正换版 →](#promotion)　·　[对照另一次丢回执](#confirmed)

</details>

<a name="promotion"></a>

<details>
<summary><strong>01:20 – 01:40</strong>　新策略首次执行，抓放成功　·　窗口 5</summary>

练习在上一个窗口触发。通过验证后，本窗口才首次使用晋级策略。作业 18.85 秒，电量从 58.21% 降至 56.54%。

从第 5 到第 216 个窗口，后续 **212 次抓放均通过核验**。环境每轮补入工件，前 4 次抓持失败仍计入总成绩。

[下一步 · 同样的对账，不同的结果 →](#confirmed)

</details>

<a name="confirmed"></a>

<details>
<summary><strong>05:00 – 05:20</strong>　再次找回回执，这次抓放成功　·　窗口 16</summary>

本次再次按原操作号核对动作，物体检查通过。把它与第 4 个窗口放在一起，就能看出两种结果为何必须分别记录。

| 窗口 | 回执 | 抓放 | 使用的策略 |
|---|---|---|---|
| 4 | 已对账 | 失败 | 原版，本轮触发学习 |
| 16 | 已对账 | 成功 | 晋级版 |

全程有 **18 次对账**，其中 1 次失抓，17 次抓放成功。

[下一步 · 第一次充电中断 →](#charge)

</details>

<a name="charge"></a>

<details>
<summary><strong>05:40 – 06:00</strong>　首次充电中断，恢复后继续作业　·　窗口 18</summary>

第 17 个窗口结束时电量降至 36.51%。第 18 个窗口转去充电，接触中断 30 秒。接通恢复后，有效充电累计 900 秒。中断时间单独计算。

| 窗口 | 电量变化 | 补能情况 | 抓放 |
|---|---|---|---|
| 17 | 38.18% → 36.51% | 未充电 | 成功 |
| 18 | 36.51% → 44.04% | 充电 900 秒，中断 30 秒 | 成功 |
| 19 | 44.04% → 42.37% | 未充电 | 成功 |

本窗口作业 18.80 秒，另有 251.20 秒静止等待。其余七次中断发生在第 46、73、101、128、156、183、211 个窗口。

[下一步 · 查看最后一轮 →](#finish)

</details>

<a name="finish"></a>

<details>
<summary><strong>71:40 – 72:00</strong>　最后一次补能与交付　·　窗口 216</summary>

最后一轮有效充电 900 秒，全程接通，电量从 37.19% 升至 **44.72%**。晋级策略完成抓放，调度时钟到达 72:00。

| 抓放成功 | 模拟补能 | 充电中断 | 原号对账 |
|---:|---:|---:|---:|
| 212 / 216 | 37 次 | 8 次 | 18 次 |

累计往返约 280.87 m。全部记录来自同一条连续任务，只经历一次策略更新。跨工位迁移和多轮学习需要另行评价。

[逐个窗口核对 →](#windows)　·　[回到第一轮](#lost)

</details>

<a name="windows"></a>

## 逐窗查阅

**窗口编号链接到对应的 CSV 数据行。第一行为表头，第 4 窗在第 5 行。** 每组 12 小时，共 36 次抓放。表内时间为窗口起点，电量为窗口末值。作业秒数只计实际推进的物理时间。充电与对账可以发生在同一窗口。

[00–12 h](#h00)　·　[12–24 h](#h12)　·　[24–36 h](#h24)　·　[36–48 h](#h36)　·　[48–60 h](#h48)　·　[60–72 h](#h60)

<a name="h00"></a>

<details>
<summary><strong>00 – 12 h</strong>　成功 32/36　·　补能 4 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [1](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L2) | 00:00 | **失抓** | 18.80 | 63.33% | — |
| [2](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L3) | 00:20 | **失抓** | 18.85 | 61.66% | — |
| [3](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L4) | 00:40 | **失抓** | 18.85 | 59.99% | — |
| [4](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L5) | 01:00 | **失抓** | 18.85 | 58.21% | 对账 · 触发练习 |
| [5](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L6) | 01:20 | 成功 | 18.85 | 56.54% | 首次采用 |
| [6](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L7) | 01:40 | 成功 | 18.80 | 54.87% | — |
| [7](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L8) | 02:00 | 成功 | 18.80 | 53.20% | — |
| [8](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L9) | 02:20 | 成功 | 18.80 | 51.53% | — |
| [9](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L10) | 02:40 | 成功 | 18.80 | 49.86% | — |
| [10](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L11) | 03:00 | 成功 | 18.80 | 48.19% | — |
| [11](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L12) | 03:20 | 成功 | 18.80 | 46.52% | — |
| [12](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L13) | 03:40 | 成功 | 18.80 | 44.85% | — |
| [13](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L14) | 04:00 | 成功 | 18.80 | 43.18% | — |
| [14](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L15) | 04:20 | 成功 | 18.80 | 41.52% | — |
| [15](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L16) | 04:40 | 成功 | 18.80 | 39.85% | — |
| [16](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L17) | 05:00 | 成功 | 18.80 | 38.18% | 对账 |
| [17](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L18) | 05:20 | 成功 | 18.80 | 36.51% | — |
| [18](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L19) | 05:40 | 成功 | 18.80 | 44.04% | 补能 · 中断后恢复 |
| [19](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L20) | 06:00 | 成功 | 18.80 | 42.37% | — |
| [20](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L21) | 06:20 | 成功 | 18.80 | 40.70% | — |
| [21](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L22) | 06:40 | 成功 | 18.80 | 39.03% | — |
| [22](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L23) | 07:00 | 成功 | 18.80 | 37.36% | — |
| [23](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L24) | 07:20 | 成功 | 18.80 | 44.89% | 补能 |
| [24](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L25) | 07:40 | 成功 | 18.80 | 43.22% | — |
| [25](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L26) | 08:00 | 成功 | 18.80 | 41.55% | — |
| [26](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L27) | 08:20 | 成功 | 18.80 | 39.88% | — |
| [27](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L28) | 08:40 | 成功 | 18.80 | 38.22% | — |
| [28](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L29) | 09:00 | 成功 | 18.80 | 36.55% | 对账 |
| [29](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L30) | 09:20 | 成功 | 18.80 | 44.08% | 补能 |
| [30](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L31) | 09:40 | 成功 | 18.80 | 42.41% | — |
| [31](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L32) | 10:00 | 成功 | 18.80 | 40.74% | — |
| [32](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L33) | 10:20 | 成功 | 18.80 | 39.07% | — |
| [33](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L34) | 10:40 | 成功 | 18.80 | 37.40% | — |
| [34](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L35) | 11:00 | 成功 | 18.80 | 44.93% | 补能 |
| [35](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L36) | 11:20 | 成功 | 18.80 | 43.26% | — |
| [36](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L37) | 11:40 | 成功 | 18.80 | 41.59% | — |

[返回时间线](#replay)　·　[下一组 →](#h12)

</details>

<a name="h12"></a>

<details>
<summary><strong>12 – 24 h</strong>　成功 36/36　·　补能 6 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [37](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L38) | 12:00 | 成功 | 18.80 | 39.92% | — |
| [38](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L39) | 12:20 | 成功 | 18.80 | 38.25% | — |
| [39](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L40) | 12:40 | 成功 | 18.80 | 36.58% | — |
| [40](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L41) | 13:00 | 成功 | 18.80 | 44.11% | 对账 · 补能 |
| [41](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L42) | 13:20 | 成功 | 18.80 | 42.45% | — |
| [42](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L43) | 13:40 | 成功 | 18.80 | 40.78% | — |
| [43](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L44) | 14:00 | 成功 | 18.80 | 39.11% | — |
| [44](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L45) | 14:20 | 成功 | 18.80 | 37.44% | — |
| [45](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L46) | 14:40 | 成功 | 18.80 | 35.77% | — |
| [46](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L47) | 15:00 | 成功 | 18.80 | 43.30% | 补能 · 中断后恢复 |
| [47](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L48) | 15:20 | 成功 | 18.80 | 41.63% | — |
| [48](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L49) | 15:40 | 成功 | 18.80 | 39.96% | — |
| [49](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L50) | 16:00 | 成功 | 18.80 | 38.29% | — |
| [50](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L51) | 16:20 | 成功 | 18.80 | 36.62% | — |
| [51](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L52) | 16:40 | 成功 | 18.80 | 44.15% | 补能 |
| [52](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L53) | 17:00 | 成功 | 18.80 | 42.48% | 对账 |
| [53](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L54) | 17:20 | 成功 | 18.80 | 40.81% | — |
| [54](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L55) | 17:40 | 成功 | 18.80 | 39.14% | — |
| [55](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L56) | 18:00 | 成功 | 18.80 | 37.48% | — |
| [56](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L57) | 18:20 | 成功 | 18.80 | 35.81% | — |
| [57](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L58) | 18:40 | 成功 | 18.80 | 43.34% | 补能 |
| [58](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L59) | 19:00 | 成功 | 18.80 | 41.67% | — |
| [59](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L60) | 19:20 | 成功 | 18.80 | 40.00% | — |
| [60](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L61) | 19:40 | 成功 | 18.80 | 38.33% | — |
| [61](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L62) | 20:00 | 成功 | 18.80 | 36.66% | — |
| [62](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L63) | 20:20 | 成功 | 18.80 | 44.19% | 补能 |
| [63](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L64) | 20:40 | 成功 | 18.80 | 42.52% | — |
| [64](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L65) | 21:00 | 成功 | 18.80 | 40.85% | 对账 |
| [65](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L66) | 21:20 | 成功 | 18.80 | 39.18% | — |
| [66](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L67) | 21:40 | 成功 | 18.80 | 37.51% | — |
| [67](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L68) | 22:00 | 成功 | 18.80 | 35.84% | — |
| [68](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L69) | 22:20 | 成功 | 18.80 | 43.38% | 补能 |
| [69](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L70) | 22:40 | 成功 | 18.80 | 41.71% | — |
| [70](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L71) | 23:00 | 成功 | 18.80 | 40.04% | — |
| [71](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L72) | 23:20 | 成功 | 18.80 | 38.37% | — |
| [72](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L73) | 23:40 | 成功 | 18.80 | 36.70% | — |

[返回时间线](#replay)　·　[下一组 →](#h24)

</details>

<a name="h24"></a>

<details>
<summary><strong>24 – 36 h</strong>　成功 36/36　·　补能 7 次　·　中断 2 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [73](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L74) | 24:00 | 成功 | 18.80 | 44.23% | 补能 · 中断后恢复 |
| [74](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L75) | 24:20 | 成功 | 18.80 | 42.56% | — |
| [75](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L76) | 24:40 | 成功 | 18.80 | 40.89% | — |
| [76](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L77) | 25:00 | 成功 | 18.80 | 39.22% | 对账 |
| [77](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L78) | 25:20 | 成功 | 18.80 | 37.55% | — |
| [78](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L79) | 25:40 | 成功 | 18.80 | 35.88% | — |
| [79](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L80) | 26:00 | 成功 | 18.80 | 43.41% | 补能 |
| [80](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L81) | 26:20 | 成功 | 18.80 | 41.74% | — |
| [81](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L82) | 26:40 | 成功 | 18.80 | 40.07% | — |
| [82](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L83) | 27:00 | 成功 | 18.80 | 38.41% | — |
| [83](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L84) | 27:20 | 成功 | 18.80 | 36.74% | — |
| [84](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L85) | 27:40 | 成功 | 18.80 | 44.27% | 补能 |
| [85](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L86) | 28:00 | 成功 | 18.80 | 42.60% | — |
| [86](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L87) | 28:20 | 成功 | 18.80 | 40.93% | — |
| [87](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L88) | 28:40 | 成功 | 18.80 | 39.26% | — |
| [88](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L89) | 29:00 | 成功 | 18.80 | 37.59% | 对账 |
| [89](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L90) | 29:20 | 成功 | 18.80 | 35.92% | — |
| [90](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L91) | 29:40 | 成功 | 18.80 | 43.45% | 补能 |
| [91](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L92) | 30:00 | 成功 | 18.80 | 41.78% | — |
| [92](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L93) | 30:20 | 成功 | 18.80 | 40.11% | — |
| [93](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L94) | 30:40 | 成功 | 18.80 | 38.44% | — |
| [94](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L95) | 31:00 | 成功 | 18.80 | 36.77% | — |
| [95](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L96) | 31:20 | 成功 | 18.80 | 44.30% | 补能 |
| [96](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L97) | 31:40 | 成功 | 18.80 | 42.64% | — |
| [97](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L98) | 32:00 | 成功 | 18.80 | 40.97% | — |
| [98](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L99) | 32:20 | 成功 | 18.80 | 39.30% | — |
| [99](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L100) | 32:40 | 成功 | 18.80 | 37.63% | — |
| [100](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L101) | 33:00 | 成功 | 18.80 | 35.96% | 对账 |
| [101](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L102) | 33:20 | 成功 | 18.80 | 43.49% | 补能 · 中断后恢复 |
| [102](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L103) | 33:40 | 成功 | 18.80 | 41.82% | — |
| [103](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L104) | 34:00 | 成功 | 18.80 | 40.15% | — |
| [104](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L105) | 34:20 | 成功 | 18.80 | 38.48% | — |
| [105](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L106) | 34:40 | 成功 | 18.80 | 36.81% | — |
| [106](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L107) | 35:00 | 成功 | 18.80 | 44.34% | 补能 |
| [107](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L108) | 35:20 | 成功 | 18.80 | 42.67% | — |
| [108](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L109) | 35:40 | 成功 | 18.80 | 41.00% | — |

[返回时间线](#replay)　·　[下一组 →](#h36)

</details>

<a name="h36"></a>

<details>
<summary><strong>36 – 48 h</strong>　成功 36/36　·　补能 6 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [109](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L110) | 36:00 | 成功 | 18.80 | 39.34% | — |
| [110](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L111) | 36:20 | 成功 | 18.80 | 37.67% | — |
| [111](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L112) | 36:40 | 成功 | 18.80 | 36.00% | — |
| [112](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L113) | 37:00 | 成功 | 18.80 | 43.53% | 对账 · 补能 |
| [113](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L114) | 37:20 | 成功 | 18.80 | 41.86% | — |
| [114](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L115) | 37:40 | 成功 | 18.80 | 40.19% | — |
| [115](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L116) | 38:00 | 成功 | 18.80 | 38.52% | — |
| [116](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L117) | 38:20 | 成功 | 18.80 | 36.85% | — |
| [117](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L118) | 38:40 | 成功 | 18.80 | 44.38% | 补能 |
| [118](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L119) | 39:00 | 成功 | 18.80 | 42.71% | — |
| [119](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L120) | 39:20 | 成功 | 18.80 | 41.04% | — |
| [120](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L121) | 39:40 | 成功 | 18.80 | 39.37% | — |
| [121](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L122) | 40:00 | 成功 | 18.80 | 37.70% | — |
| [122](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L123) | 40:20 | 成功 | 18.80 | 36.03% | — |
| [123](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L124) | 40:40 | 成功 | 18.80 | 43.57% | 补能 |
| [124](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L125) | 41:00 | 成功 | 18.80 | 41.90% | 对账 |
| [125](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L126) | 41:20 | 成功 | 18.80 | 40.23% | — |
| [126](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L127) | 41:40 | 成功 | 18.80 | 38.56% | — |
| [127](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L128) | 42:00 | 成功 | 18.80 | 36.89% | — |
| [128](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L129) | 42:20 | 成功 | 18.80 | 44.42% | 补能 · 中断后恢复 |
| [129](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L130) | 42:40 | 成功 | 18.80 | 42.75% | — |
| [130](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L131) | 43:00 | 成功 | 18.80 | 41.08% | — |
| [131](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L132) | 43:20 | 成功 | 18.80 | 39.41% | — |
| [132](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L133) | 43:40 | 成功 | 18.80 | 37.74% | — |
| [133](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L134) | 44:00 | 成功 | 18.80 | 36.07% | — |
| [134](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L135) | 44:20 | 成功 | 18.80 | 43.60% | 补能 |
| [135](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L136) | 44:40 | 成功 | 18.80 | 41.93% | — |
| [136](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L137) | 45:00 | 成功 | 18.80 | 40.26% | 对账 |
| [137](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L138) | 45:20 | 成功 | 18.80 | 38.60% | — |
| [138](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L139) | 45:40 | 成功 | 18.80 | 36.93% | — |
| [139](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L140) | 46:00 | 成功 | 18.80 | 44.46% | 补能 |
| [140](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L141) | 46:20 | 成功 | 18.80 | 42.79% | — |
| [141](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L142) | 46:40 | 成功 | 18.80 | 41.12% | — |
| [142](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L143) | 47:00 | 成功 | 18.80 | 39.45% | — |
| [143](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L144) | 47:20 | 成功 | 18.80 | 37.78% | — |
| [144](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L145) | 47:40 | 成功 | 18.80 | 36.11% | — |

[返回时间线](#replay)　·　[下一组 →](#h48)

</details>

<a name="h48"></a>

<details>
<summary><strong>48 – 60 h</strong>　成功 36/36　·　补能 7 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [145](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L146) | 48:00 | 成功 | 18.80 | 43.64% | 补能 |
| [146](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L147) | 48:20 | 成功 | 18.80 | 41.97% | — |
| [147](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L148) | 48:40 | 成功 | 18.80 | 40.30% | — |
| [148](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L149) | 49:00 | 成功 | 18.80 | 38.63% | 对账 |
| [149](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L150) | 49:20 | 成功 | 18.80 | 36.96% | — |
| [150](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L151) | 49:40 | 成功 | 18.80 | 44.50% | 补能 |
| [151](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L152) | 50:00 | 成功 | 18.80 | 42.83% | — |
| [152](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L153) | 50:20 | 成功 | 18.80 | 41.16% | — |
| [153](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L154) | 50:40 | 成功 | 18.80 | 39.49% | — |
| [154](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L155) | 51:00 | 成功 | 18.80 | 37.82% | — |
| [155](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L156) | 51:20 | 成功 | 18.80 | 36.15% | — |
| [156](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L157) | 51:40 | 成功 | 18.80 | 43.68% | 补能 · 中断后恢复 |
| [157](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L158) | 52:00 | 成功 | 18.80 | 42.01% | — |
| [158](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L159) | 52:20 | 成功 | 18.80 | 40.34% | — |
| [159](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L160) | 52:40 | 成功 | 18.80 | 38.67% | — |
| [160](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L161) | 53:00 | 成功 | 18.80 | 37.00% | 对账 |
| [161](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L162) | 53:20 | 成功 | 18.80 | 44.53% | 补能 |
| [162](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L163) | 53:40 | 成功 | 18.80 | 42.86% | — |
| [163](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L164) | 54:00 | 成功 | 18.80 | 41.19% | — |
| [164](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L165) | 54:20 | 成功 | 18.80 | 39.53% | — |
| [165](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L166) | 54:40 | 成功 | 18.80 | 37.86% | — |
| [166](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L167) | 55:00 | 成功 | 18.80 | 36.19% | — |
| [167](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L168) | 55:20 | 成功 | 18.80 | 43.72% | 补能 |
| [168](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L169) | 55:40 | 成功 | 18.80 | 42.05% | — |
| [169](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L170) | 56:00 | 成功 | 18.80 | 40.38% | — |
| [170](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L171) | 56:20 | 成功 | 18.80 | 38.71% | — |
| [171](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L172) | 56:40 | 成功 | 18.80 | 37.04% | — |
| [172](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L173) | 57:00 | 成功 | 18.80 | 44.57% | 对账 · 补能 |
| [173](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L174) | 57:20 | 成功 | 18.80 | 42.90% | — |
| [174](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L175) | 57:40 | 成功 | 18.80 | 41.23% | — |
| [175](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L176) | 58:00 | 成功 | 18.80 | 39.56% | — |
| [176](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L177) | 58:20 | 成功 | 18.80 | 37.89% | — |
| [177](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L178) | 58:40 | 成功 | 18.80 | 36.23% | — |
| [178](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L179) | 59:00 | 成功 | 18.80 | 43.76% | 补能 |
| [179](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L180) | 59:20 | 成功 | 18.80 | 42.09% | — |
| [180](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L181) | 59:40 | 成功 | 18.80 | 40.42% | — |

[返回时间线](#replay)　·　[下一组 →](#h60)

</details>

<a name="h60"></a>

<details>
<summary><strong>60 – 72 h</strong>　成功 36/36　·　补能 7 次　·　中断 2 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [181](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L182) | 60:00 | 成功 | 18.80 | 38.75% | — |
| [182](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L183) | 60:20 | 成功 | 18.80 | 37.08% | — |
| [183](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L184) | 60:40 | 成功 | 18.80 | 44.61% | 补能 · 中断后恢复 |
| [184](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L185) | 61:00 | 成功 | 18.80 | 42.94% | 对账 |
| [185](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L186) | 61:20 | 成功 | 18.80 | 41.27% | — |
| [186](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L187) | 61:40 | 成功 | 18.80 | 39.60% | — |
| [187](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L188) | 62:00 | 成功 | 18.80 | 37.93% | — |
| [188](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L189) | 62:20 | 成功 | 18.80 | 36.26% | — |
| [189](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L190) | 62:40 | 成功 | 18.80 | 43.79% | 补能 |
| [190](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L191) | 63:00 | 成功 | 18.80 | 42.12% | — |
| [191](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L192) | 63:20 | 成功 | 18.80 | 40.46% | — |
| [192](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L193) | 63:40 | 成功 | 18.80 | 38.79% | — |
| [193](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L194) | 64:00 | 成功 | 18.80 | 37.12% | — |
| [194](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L195) | 64:20 | 成功 | 18.80 | 44.65% | 补能 |
| [195](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L196) | 64:40 | 成功 | 18.80 | 42.98% | — |
| [196](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L197) | 65:00 | 成功 | 18.80 | 41.31% | 对账 |
| [197](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L198) | 65:20 | 成功 | 18.80 | 39.64% | — |
| [198](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L199) | 65:40 | 成功 | 18.80 | 37.97% | — |
| [199](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L200) | 66:00 | 成功 | 18.80 | 36.30% | — |
| [200](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L201) | 66:20 | 成功 | 18.80 | 43.83% | 补能 |
| [201](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L202) | 66:40 | 成功 | 18.80 | 42.16% | — |
| [202](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L203) | 67:00 | 成功 | 18.80 | 40.49% | — |
| [203](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L204) | 67:20 | 成功 | 18.80 | 38.82% | — |
| [204](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L205) | 67:40 | 成功 | 18.80 | 37.15% | — |
| [205](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L206) | 68:00 | 成功 | 18.80 | 44.69% | 补能 |
| [206](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L207) | 68:20 | 成功 | 18.80 | 43.02% | — |
| [207](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L208) | 68:40 | 成功 | 18.80 | 41.35% | — |
| [208](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L209) | 69:00 | 成功 | 18.80 | 39.68% | 对账 |
| [209](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L210) | 69:20 | 成功 | 18.80 | 38.01% | — |
| [210](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L211) | 69:40 | 成功 | 18.80 | 36.34% | — |
| [211](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L212) | 70:00 | 成功 | 18.80 | 43.87% | 补能 · 中断后恢复 |
| [212](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L213) | 70:20 | 成功 | 18.80 | 42.20% | — |
| [213](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L214) | 70:40 | 成功 | 18.80 | 40.53% | — |
| [214](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L215) | 71:00 | 成功 | 18.80 | 38.86% | — |
| [215](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L216) | 71:20 | 成功 | 18.80 | 37.19% | — |
| [216](https://github.com/SUSTechWLA/edge-agent-ros/blob/37d795410225a4337fba6940292fd8ffe1797452/docs/evidence/sdd119/mission-windows.csv?plain=1#L217) | 71:40 | 成功 | 18.80 | 44.72% | 补能 |

[返回时间线](#replay)　·　[查看结局](#finish)

</details>

---

[返回开头 ↑](#replay)　·　[实验条件与数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　·　[阅读历史实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)
