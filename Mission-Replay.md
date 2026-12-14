<a name="replay"></a>

[[/images/section-proof.png|alt=实验与适用边界]]

# 72 小时任务回放

[项目首页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)　 / 　[实验数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　 / 　[回放指南](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio)　 / 　[论文与方法](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)

**[第 4 个窗口](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)里，工件最终落位合格，为什么系统仍然判定失败？** 看腕部相机和固定指接触，再切到[第 5 个窗口](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-5)比较策略切换前后的差别。

[首次抓持失败](#lost)　·　[原号对账](#receipt)　·　[策略晋级](#promotion)　·　[充电中断](#charge)　·　[任务收尾](#finish)　·　[逐窗查阅](#windows)

[[/images/mission-energy.png|alt=前四次抓持核验失败，随后连续成功 212 次。电量曲线上的橙点对应 8 个充电中断窗口。]]

曲线从 65% 电量开始，随后每点对应一个 20 分钟窗口的末值。橙点标出充电中断，底部色带逐次标出抓放结果。表中“失抓”对应原始原因码 `grip_lost`，表示抓持核验未通过。216 次最终落位检查全部通过，前 4 次因抓持失败未通过完整核验。

> **仿真范围**　自采外场扫描重建的同一处工位，环境逐次补料。72 小时是调度时长，其中移动、补料、抓放与回位共推进 **4,061 秒**物理仿真。学习、补能及静止等待按事件计时。

所有窗口都能查看前置相机、腕部相机、外部观察视角、关节与接触状态，以及自采外场 LAS 局部栅格上的底盘轨迹。原始视频未保存，画面由 MuJoCo 按 SO-101 的原始控制指令重新渲染。

[下载逐窗口 CSV](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/mission-windows.csv)　 · 　[离线回放 ZIP](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-3D.zip)（[完整解压说明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Model-Studio#offline)）

**跳到仿真回放**　[失抓](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-1)　 · 　[练习](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4)　 · 　[策略切换](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-5)　 · 　[充电中断](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-18)　 · 　[任务收尾](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-216)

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

**点击窗口编号，直接打开对应的相机画面和轨迹。** 每组 12 小时，共 36 次抓放。表内时间为窗口起点，电量为窗口末值。作业秒数只计实际推进的物理时间。充电与对账可以发生在同一窗口。

[00–12 h](#h00)　·　[12–24 h](#h12)　·　[24–36 h](#h24)　·　[36–48 h](#h36)　·　[48–60 h](#h48)　·　[60–72 h](#h60)

<a name="h00"></a>

<details>
<summary><strong>00 – 12 h</strong>　成功 32/36　·　补能 4 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [1](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-1) | 00:00 | **失抓** | 18.80 | 63.33% | — |
| [2](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-2) | 00:20 | **失抓** | 18.85 | 61.66% | — |
| [3](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-3) | 00:40 | **失抓** | 18.85 | 59.99% | — |
| [4](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-4) | 01:00 | **失抓** | 18.85 | 58.21% | 对账 · 触发练习 |
| [5](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-5) | 01:20 | 成功 | 18.85 | 56.54% | 首次采用 |
| [6](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-6) | 01:40 | 成功 | 18.80 | 54.87% | — |
| [7](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-7) | 02:00 | 成功 | 18.80 | 53.20% | — |
| [8](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-8) | 02:20 | 成功 | 18.80 | 51.53% | — |
| [9](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-9) | 02:40 | 成功 | 18.80 | 49.86% | — |
| [10](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-10) | 03:00 | 成功 | 18.80 | 48.19% | — |
| [11](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-11) | 03:20 | 成功 | 18.80 | 46.52% | — |
| [12](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-12) | 03:40 | 成功 | 18.80 | 44.85% | — |
| [13](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-13) | 04:00 | 成功 | 18.80 | 43.18% | — |
| [14](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-14) | 04:20 | 成功 | 18.80 | 41.52% | — |
| [15](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-15) | 04:40 | 成功 | 18.80 | 39.85% | — |
| [16](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-16) | 05:00 | 成功 | 18.80 | 38.18% | 对账 |
| [17](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-17) | 05:20 | 成功 | 18.80 | 36.51% | — |
| [18](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-18) | 05:40 | 成功 | 18.80 | 44.04% | 补能 · 中断后恢复 |
| [19](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-19) | 06:00 | 成功 | 18.80 | 42.37% | — |
| [20](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-20) | 06:20 | 成功 | 18.80 | 40.70% | — |
| [21](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-21) | 06:40 | 成功 | 18.80 | 39.03% | — |
| [22](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-22) | 07:00 | 成功 | 18.80 | 37.36% | — |
| [23](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-23) | 07:20 | 成功 | 18.80 | 44.89% | 补能 |
| [24](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-24) | 07:40 | 成功 | 18.80 | 43.22% | — |
| [25](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-25) | 08:00 | 成功 | 18.80 | 41.55% | — |
| [26](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-26) | 08:20 | 成功 | 18.80 | 39.88% | — |
| [27](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-27) | 08:40 | 成功 | 18.80 | 38.22% | — |
| [28](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-28) | 09:00 | 成功 | 18.80 | 36.55% | 对账 |
| [29](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-29) | 09:20 | 成功 | 18.80 | 44.08% | 补能 |
| [30](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-30) | 09:40 | 成功 | 18.80 | 42.41% | — |
| [31](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-31) | 10:00 | 成功 | 18.80 | 40.74% | — |
| [32](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-32) | 10:20 | 成功 | 18.80 | 39.07% | — |
| [33](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-33) | 10:40 | 成功 | 18.80 | 37.40% | — |
| [34](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-34) | 11:00 | 成功 | 18.80 | 44.93% | 补能 |
| [35](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-35) | 11:20 | 成功 | 18.80 | 43.26% | — |
| [36](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-36) | 11:40 | 成功 | 18.80 | 41.59% | — |

[返回时间线](#replay)　·　[下一组 →](#h12)

</details>

<a name="h12"></a>

<details>
<summary><strong>12 – 24 h</strong>　成功 36/36　·　补能 6 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [37](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-37) | 12:00 | 成功 | 18.80 | 39.92% | — |
| [38](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-38) | 12:20 | 成功 | 18.80 | 38.25% | — |
| [39](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-39) | 12:40 | 成功 | 18.80 | 36.58% | — |
| [40](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-40) | 13:00 | 成功 | 18.80 | 44.11% | 对账 · 补能 |
| [41](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-41) | 13:20 | 成功 | 18.80 | 42.45% | — |
| [42](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-42) | 13:40 | 成功 | 18.80 | 40.78% | — |
| [43](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-43) | 14:00 | 成功 | 18.80 | 39.11% | — |
| [44](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-44) | 14:20 | 成功 | 18.80 | 37.44% | — |
| [45](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-45) | 14:40 | 成功 | 18.80 | 35.77% | — |
| [46](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-46) | 15:00 | 成功 | 18.80 | 43.30% | 补能 · 中断后恢复 |
| [47](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-47) | 15:20 | 成功 | 18.80 | 41.63% | — |
| [48](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-48) | 15:40 | 成功 | 18.80 | 39.96% | — |
| [49](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-49) | 16:00 | 成功 | 18.80 | 38.29% | — |
| [50](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-50) | 16:20 | 成功 | 18.80 | 36.62% | — |
| [51](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-51) | 16:40 | 成功 | 18.80 | 44.15% | 补能 |
| [52](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-52) | 17:00 | 成功 | 18.80 | 42.48% | 对账 |
| [53](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-53) | 17:20 | 成功 | 18.80 | 40.81% | — |
| [54](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-54) | 17:40 | 成功 | 18.80 | 39.14% | — |
| [55](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-55) | 18:00 | 成功 | 18.80 | 37.48% | — |
| [56](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-56) | 18:20 | 成功 | 18.80 | 35.81% | — |
| [57](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-57) | 18:40 | 成功 | 18.80 | 43.34% | 补能 |
| [58](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-58) | 19:00 | 成功 | 18.80 | 41.67% | — |
| [59](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-59) | 19:20 | 成功 | 18.80 | 40.00% | — |
| [60](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-60) | 19:40 | 成功 | 18.80 | 38.33% | — |
| [61](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-61) | 20:00 | 成功 | 18.80 | 36.66% | — |
| [62](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-62) | 20:20 | 成功 | 18.80 | 44.19% | 补能 |
| [63](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-63) | 20:40 | 成功 | 18.80 | 42.52% | — |
| [64](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-64) | 21:00 | 成功 | 18.80 | 40.85% | 对账 |
| [65](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-65) | 21:20 | 成功 | 18.80 | 39.18% | — |
| [66](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-66) | 21:40 | 成功 | 18.80 | 37.51% | — |
| [67](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-67) | 22:00 | 成功 | 18.80 | 35.84% | — |
| [68](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-68) | 22:20 | 成功 | 18.80 | 43.38% | 补能 |
| [69](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-69) | 22:40 | 成功 | 18.80 | 41.71% | — |
| [70](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-70) | 23:00 | 成功 | 18.80 | 40.04% | — |
| [71](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-71) | 23:20 | 成功 | 18.80 | 38.37% | — |
| [72](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-72) | 23:40 | 成功 | 18.80 | 36.70% | — |

[返回时间线](#replay)　·　[下一组 →](#h24)

</details>

<a name="h24"></a>

<details>
<summary><strong>24 – 36 h</strong>　成功 36/36　·　补能 7 次　·　中断 2 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [73](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-73) | 24:00 | 成功 | 18.80 | 44.23% | 补能 · 中断后恢复 |
| [74](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-74) | 24:20 | 成功 | 18.80 | 42.56% | — |
| [75](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-75) | 24:40 | 成功 | 18.80 | 40.89% | — |
| [76](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-76) | 25:00 | 成功 | 18.80 | 39.22% | 对账 |
| [77](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-77) | 25:20 | 成功 | 18.80 | 37.55% | — |
| [78](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-78) | 25:40 | 成功 | 18.80 | 35.88% | — |
| [79](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-79) | 26:00 | 成功 | 18.80 | 43.41% | 补能 |
| [80](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-80) | 26:20 | 成功 | 18.80 | 41.74% | — |
| [81](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-81) | 26:40 | 成功 | 18.80 | 40.07% | — |
| [82](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-82) | 27:00 | 成功 | 18.80 | 38.41% | — |
| [83](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-83) | 27:20 | 成功 | 18.80 | 36.74% | — |
| [84](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-84) | 27:40 | 成功 | 18.80 | 44.27% | 补能 |
| [85](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-85) | 28:00 | 成功 | 18.80 | 42.60% | — |
| [86](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-86) | 28:20 | 成功 | 18.80 | 40.93% | — |
| [87](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-87) | 28:40 | 成功 | 18.80 | 39.26% | — |
| [88](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-88) | 29:00 | 成功 | 18.80 | 37.59% | 对账 |
| [89](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-89) | 29:20 | 成功 | 18.80 | 35.92% | — |
| [90](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-90) | 29:40 | 成功 | 18.80 | 43.45% | 补能 |
| [91](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-91) | 30:00 | 成功 | 18.80 | 41.78% | — |
| [92](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-92) | 30:20 | 成功 | 18.80 | 40.11% | — |
| [93](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-93) | 30:40 | 成功 | 18.80 | 38.44% | — |
| [94](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-94) | 31:00 | 成功 | 18.80 | 36.77% | — |
| [95](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-95) | 31:20 | 成功 | 18.80 | 44.30% | 补能 |
| [96](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-96) | 31:40 | 成功 | 18.80 | 42.64% | — |
| [97](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-97) | 32:00 | 成功 | 18.80 | 40.97% | — |
| [98](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-98) | 32:20 | 成功 | 18.80 | 39.30% | — |
| [99](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-99) | 32:40 | 成功 | 18.80 | 37.63% | — |
| [100](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-100) | 33:00 | 成功 | 18.80 | 35.96% | 对账 |
| [101](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-101) | 33:20 | 成功 | 18.80 | 43.49% | 补能 · 中断后恢复 |
| [102](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-102) | 33:40 | 成功 | 18.80 | 41.82% | — |
| [103](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-103) | 34:00 | 成功 | 18.80 | 40.15% | — |
| [104](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-104) | 34:20 | 成功 | 18.80 | 38.48% | — |
| [105](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-105) | 34:40 | 成功 | 18.80 | 36.81% | — |
| [106](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-106) | 35:00 | 成功 | 18.80 | 44.34% | 补能 |
| [107](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-107) | 35:20 | 成功 | 18.80 | 42.67% | — |
| [108](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-108) | 35:40 | 成功 | 18.80 | 41.00% | — |

[返回时间线](#replay)　·　[下一组 →](#h36)

</details>

<a name="h36"></a>

<details>
<summary><strong>36 – 48 h</strong>　成功 36/36　·　补能 6 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [109](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-109) | 36:00 | 成功 | 18.80 | 39.34% | — |
| [110](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-110) | 36:20 | 成功 | 18.80 | 37.67% | — |
| [111](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-111) | 36:40 | 成功 | 18.80 | 36.00% | — |
| [112](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-112) | 37:00 | 成功 | 18.80 | 43.53% | 对账 · 补能 |
| [113](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-113) | 37:20 | 成功 | 18.80 | 41.86% | — |
| [114](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-114) | 37:40 | 成功 | 18.80 | 40.19% | — |
| [115](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-115) | 38:00 | 成功 | 18.80 | 38.52% | — |
| [116](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-116) | 38:20 | 成功 | 18.80 | 36.85% | — |
| [117](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-117) | 38:40 | 成功 | 18.80 | 44.38% | 补能 |
| [118](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-118) | 39:00 | 成功 | 18.80 | 42.71% | — |
| [119](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-119) | 39:20 | 成功 | 18.80 | 41.04% | — |
| [120](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-120) | 39:40 | 成功 | 18.80 | 39.37% | — |
| [121](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-121) | 40:00 | 成功 | 18.80 | 37.70% | — |
| [122](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-122) | 40:20 | 成功 | 18.80 | 36.03% | — |
| [123](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-123) | 40:40 | 成功 | 18.80 | 43.57% | 补能 |
| [124](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-124) | 41:00 | 成功 | 18.80 | 41.90% | 对账 |
| [125](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-125) | 41:20 | 成功 | 18.80 | 40.23% | — |
| [126](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-126) | 41:40 | 成功 | 18.80 | 38.56% | — |
| [127](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-127) | 42:00 | 成功 | 18.80 | 36.89% | — |
| [128](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-128) | 42:20 | 成功 | 18.80 | 44.42% | 补能 · 中断后恢复 |
| [129](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-129) | 42:40 | 成功 | 18.80 | 42.75% | — |
| [130](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-130) | 43:00 | 成功 | 18.80 | 41.08% | — |
| [131](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-131) | 43:20 | 成功 | 18.80 | 39.41% | — |
| [132](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-132) | 43:40 | 成功 | 18.80 | 37.74% | — |
| [133](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-133) | 44:00 | 成功 | 18.80 | 36.07% | — |
| [134](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-134) | 44:20 | 成功 | 18.80 | 43.60% | 补能 |
| [135](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-135) | 44:40 | 成功 | 18.80 | 41.93% | — |
| [136](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-136) | 45:00 | 成功 | 18.80 | 40.26% | 对账 |
| [137](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-137) | 45:20 | 成功 | 18.80 | 38.60% | — |
| [138](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-138) | 45:40 | 成功 | 18.80 | 36.93% | — |
| [139](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-139) | 46:00 | 成功 | 18.80 | 44.46% | 补能 |
| [140](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-140) | 46:20 | 成功 | 18.80 | 42.79% | — |
| [141](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-141) | 46:40 | 成功 | 18.80 | 41.12% | — |
| [142](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-142) | 47:00 | 成功 | 18.80 | 39.45% | — |
| [143](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-143) | 47:20 | 成功 | 18.80 | 37.78% | — |
| [144](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-144) | 47:40 | 成功 | 18.80 | 36.11% | — |

[返回时间线](#replay)　·　[下一组 →](#h48)

</details>

<a name="h48"></a>

<details>
<summary><strong>48 – 60 h</strong>　成功 36/36　·　补能 7 次　·　中断 1 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [145](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-145) | 48:00 | 成功 | 18.80 | 43.64% | 补能 |
| [146](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-146) | 48:20 | 成功 | 18.80 | 41.97% | — |
| [147](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-147) | 48:40 | 成功 | 18.80 | 40.30% | — |
| [148](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-148) | 49:00 | 成功 | 18.80 | 38.63% | 对账 |
| [149](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-149) | 49:20 | 成功 | 18.80 | 36.96% | — |
| [150](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-150) | 49:40 | 成功 | 18.80 | 44.50% | 补能 |
| [151](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-151) | 50:00 | 成功 | 18.80 | 42.83% | — |
| [152](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-152) | 50:20 | 成功 | 18.80 | 41.16% | — |
| [153](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-153) | 50:40 | 成功 | 18.80 | 39.49% | — |
| [154](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-154) | 51:00 | 成功 | 18.80 | 37.82% | — |
| [155](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-155) | 51:20 | 成功 | 18.80 | 36.15% | — |
| [156](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-156) | 51:40 | 成功 | 18.80 | 43.68% | 补能 · 中断后恢复 |
| [157](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-157) | 52:00 | 成功 | 18.80 | 42.01% | — |
| [158](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-158) | 52:20 | 成功 | 18.80 | 40.34% | — |
| [159](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-159) | 52:40 | 成功 | 18.80 | 38.67% | — |
| [160](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-160) | 53:00 | 成功 | 18.80 | 37.00% | 对账 |
| [161](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-161) | 53:20 | 成功 | 18.80 | 44.53% | 补能 |
| [162](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-162) | 53:40 | 成功 | 18.80 | 42.86% | — |
| [163](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-163) | 54:00 | 成功 | 18.80 | 41.19% | — |
| [164](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-164) | 54:20 | 成功 | 18.80 | 39.53% | — |
| [165](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-165) | 54:40 | 成功 | 18.80 | 37.86% | — |
| [166](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-166) | 55:00 | 成功 | 18.80 | 36.19% | — |
| [167](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-167) | 55:20 | 成功 | 18.80 | 43.72% | 补能 |
| [168](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-168) | 55:40 | 成功 | 18.80 | 42.05% | — |
| [169](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-169) | 56:00 | 成功 | 18.80 | 40.38% | — |
| [170](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-170) | 56:20 | 成功 | 18.80 | 38.71% | — |
| [171](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-171) | 56:40 | 成功 | 18.80 | 37.04% | — |
| [172](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-172) | 57:00 | 成功 | 18.80 | 44.57% | 对账 · 补能 |
| [173](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-173) | 57:20 | 成功 | 18.80 | 42.90% | — |
| [174](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-174) | 57:40 | 成功 | 18.80 | 41.23% | — |
| [175](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-175) | 58:00 | 成功 | 18.80 | 39.56% | — |
| [176](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-176) | 58:20 | 成功 | 18.80 | 37.89% | — |
| [177](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-177) | 58:40 | 成功 | 18.80 | 36.23% | — |
| [178](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-178) | 59:00 | 成功 | 18.80 | 43.76% | 补能 |
| [179](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-179) | 59:20 | 成功 | 18.80 | 42.09% | — |
| [180](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-180) | 59:40 | 成功 | 18.80 | 40.42% | — |

[返回时间线](#replay)　·　[下一组 →](#h60)

</details>

<a name="h60"></a>

<details>
<summary><strong>60 – 72 h</strong>　成功 36/36　·　补能 7 次　·　中断 2 次</summary>

| 窗口 | 起点 | 抓放 | 作业 /s | 末电量 | 事件 |
|---:|---|---|---:|---:|---|
| [181](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-181) | 60:00 | 成功 | 18.80 | 38.75% | — |
| [182](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-182) | 60:20 | 成功 | 18.80 | 37.08% | — |
| [183](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-183) | 60:40 | 成功 | 18.80 | 44.61% | 补能 · 中断后恢复 |
| [184](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-184) | 61:00 | 成功 | 18.80 | 42.94% | 对账 |
| [185](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-185) | 61:20 | 成功 | 18.80 | 41.27% | — |
| [186](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-186) | 61:40 | 成功 | 18.80 | 39.60% | — |
| [187](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-187) | 62:00 | 成功 | 18.80 | 37.93% | — |
| [188](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-188) | 62:20 | 成功 | 18.80 | 36.26% | — |
| [189](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-189) | 62:40 | 成功 | 18.80 | 43.79% | 补能 |
| [190](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-190) | 63:00 | 成功 | 18.80 | 42.12% | — |
| [191](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-191) | 63:20 | 成功 | 18.80 | 40.46% | — |
| [192](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-192) | 63:40 | 成功 | 18.80 | 38.79% | — |
| [193](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-193) | 64:00 | 成功 | 18.80 | 37.12% | — |
| [194](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-194) | 64:20 | 成功 | 18.80 | 44.65% | 补能 |
| [195](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-195) | 64:40 | 成功 | 18.80 | 42.98% | — |
| [196](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-196) | 65:00 | 成功 | 18.80 | 41.31% | 对账 |
| [197](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-197) | 65:20 | 成功 | 18.80 | 39.64% | — |
| [198](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-198) | 65:40 | 成功 | 18.80 | 37.97% | — |
| [199](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-199) | 66:00 | 成功 | 18.80 | 36.30% | — |
| [200](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-200) | 66:20 | 成功 | 18.80 | 43.83% | 补能 |
| [201](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-201) | 66:40 | 成功 | 18.80 | 42.16% | — |
| [202](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-202) | 67:00 | 成功 | 18.80 | 40.49% | — |
| [203](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-203) | 67:20 | 成功 | 18.80 | 38.82% | — |
| [204](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-204) | 67:40 | 成功 | 18.80 | 37.15% | — |
| [205](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-205) | 68:00 | 成功 | 18.80 | 44.69% | 补能 |
| [206](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-206) | 68:20 | 成功 | 18.80 | 43.02% | — |
| [207](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-207) | 68:40 | 成功 | 18.80 | 41.35% | — |
| [208](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-208) | 69:00 | 成功 | 18.80 | 39.68% | 对账 |
| [209](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-209) | 69:20 | 成功 | 18.80 | 38.01% | — |
| [210](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-210) | 69:40 | 成功 | 18.80 | 36.34% | — |
| [211](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-211) | 70:00 | 成功 | 18.80 | 43.87% | 补能 · 中断后恢复 |
| [212](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-212) | 70:20 | 成功 | 18.80 | 42.20% | — |
| [213](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-213) | 70:40 | 成功 | 18.80 | 40.53% | — |
| [214](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-214) | 71:00 | 成功 | 18.80 | 38.86% | — |
| [215](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-215) | 71:20 | 成功 | 18.80 | 37.19% | — |
| [216](https://sustechwla.github.io/edge-agent-ros/player/index.html#window-216) | 71:40 | 成功 | 18.80 | 44.72% | 补能 |

[返回时间线](#replay)　·　[查看结局](#finish)

</details>

---

[返回开头 ↑](#replay)　·　[实验条件与数据](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)　·　[阅读论文第 VI 节](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning)
