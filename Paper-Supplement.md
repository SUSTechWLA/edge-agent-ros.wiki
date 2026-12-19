[Trek · Wiki 04](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　数据说明与复算方法

## 数据说明与复算方法

[下载 Wiki 04 论文和脱敏表格](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki04.zip) · [版本与 SHA-256](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

本研究使用 Trek 1.4.0 开发树中的可选楼层服务 1.0.0。试验条件为 SDD-161 v2，时间为 2026 年 12 月 20 日。该服务在独立开发工作树中验证，未声明公共主分支或现场部署已包含此版本。

| 文件 | 内容与用途 |
|---|---|
| Paper.md | 与在线版相同的中英文摘要、正文、推导、表格及参考文献 |
| trials.csv | 12 条轨迹的条件、动作统计、首充前后检查、未决查询数、报告、时间和摘要 |
| actions.csv | 3,754 条有序动作，含修订、实体、首次观测、结果、模拟停稳、电量与事件号 |
| discoveries.csv | 72 行首次观测，含排除对象与非会议室干扰项的类别、区域和帧号 |
| dialogue.csv | 30 条交互的请求、版本、生效决定、重投与软件耗时 |
| controls.csv | 3 条原记录及 15 条已知错误变体上三种签收规则的判定与失败原因 |
| verify.py | 仅依赖 Python 3.10 及以上的标准库，在解压目录本地复算 |

### 复算

完整解压后在解压目录运行下列命令。

~~~sh
python3 -B verify.py
~~~

应输出 3,676 次移动、54 次核验、24 次补能、38 项待复核。六对恢复时间差的中位数为 235,651 微秒。三条正确回放在三个规则下均接受。十五条错误回放的接收数依次为 15、9、0。

### 字段和单位

- 试次名由楼层、是否改令与是否重启构成。它只用于离线整理。决策端接收随机工单号。表内 atrium、detour、recharge 对应 E2、Hall、W2。
- 动作帧从 1 开始，首次观测帧从 0 开始。不同楼层的实体号不通用。clear、occupied、closed、unknown 分别表示无人、有人、关门、无法判读。最后三种必须列入待复核。
- window_us 为首次补能生效至回执确认的微秒数。dialogue_us 依次记录进度查询、排除、过期恢复、排除重投、优先的往返耗时。顺序执行，单场不用于估计分位数。
- path_sha256 由每步目标格、动作、修订、实体、能量和结果构成的原始序列计算。数据包去掉位置和完整环境，复算程序只能比较已存摘要。original_gzip_sha256 用于定位原始归档。

该包支持复算表中统计、检查事件顺序和对照报告。完整地图、环境观测、原始服务日志和进程内状态未随公开版分发。复算程序不能重建地图、再次验证每格碰撞或证明独立硬件效果。动作重放与外部世界审计另在隔离环境完成。

---

← [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[版本与下载](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions) →
