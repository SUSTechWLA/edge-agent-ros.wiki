[Trek · Wiki 06](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　数据说明与复算方法

## 数据说明与复算方法

[下载 Wiki 06 论文和脱敏表格](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki06.zip) · [版本与 SHA-256](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

本研究使用 Trek 1.4.0 开发树中的可选楼层服务 1.0.0。试验条件为 SDD-161 v2，时间为 2026 年 12 月 20 日。该服务在独立开发工作树中验证，未声明公共主分支或现场部署已包含此版本。

| 文件 | 内容与用途 |
|---|---|
| Paper.md | 中文正文、中英文摘要、推导、表格、参考文献与数据说明 |
| Paper-EN.md | 完整英文稿及 27 条参考资料 |
| Trek.tex、Trek.pdf | IEEEtran 英文双栏源稿与阅读版。公开稿尚未匿名化 |
| RUA-Systems.md | 对照九项相关工作，指向原文与相应章节 |
| TODO.md | 分章篇幅、待补实验、作者信息和投稿前核对清单 |
| planned-pilot.csv、trial-template.csv | 96 单拟议开发矩阵和空白记录表，均无实验结果 |
| trials.csv | 12 条轨迹的条件、动作统计、首充前后检查、未决查询数、报告、时间和摘要 |
| actions.csv | 3,754 条有序动作，含修订、实体、首次观测、结果、模拟停稳、电量与事件号 |
| discoveries.csv | 72 行首次观测，含排除对象与非会议室干扰项的类别、区域和帧号 |
| dialogue.csv | 30 条交互的请求、版本、生效决定、重投与软件耗时 |
| controls.csv | 3 条原记录及 15 条已知错误变体上三种签收规则的判定与失败原因 |
| fig-hall、fig-pairs | 两张图各有 PDF 矢量版和 PNG 阅读版。编译时保留两份图形 PDF 与主文同目录 |
| figures.py | 从四张原表重绘图 1–2。需另装 Tectonic 与 Poppler 的 pdftoppm，重绘会覆盖同目录图件 |
| verify.py、phases.py | 仅依赖 Python 3.10 及以上的标准库，在解压目录本地复算 |

### 复算

完整解压后在解压目录运行下列命令。

~~~sh
python3 -B verify.py
~~~

脚本按表 I 至 V 复核 3,676 次移动、54 次核验、24 次补能、38 项待复核。六对恢复时间差的中位数为 235,651 微秒。三条正确回放在三个规则下均接受。十五条错误回放的接收数依次为 15、9、0。程序还会调用 phases.py 核对表 V 的六行记录，Hall 末检前后移动数的变化分别为 −17 和 +83。

### 字段和单位

- 试次名由楼层、是否改令与是否重启构成。它只用于离线整理。决策端接收随机工单号。表内 atrium、detour、recharge 对应 E2、Hall、W2。
- 动作帧从 1 开始，首次观测帧从 0 开始。不同楼层的实体号不通用。clear、occupied、closed、unknown 分别表示无人、有人、关门、无法判读。最后三种必须列入待复核。
- window_us 为首次补能生效至回执确认的微秒数。dialogue_us 依次记录进度查询、排除、过期恢复、排除重投、优先的往返耗时。顺序执行，单场不用于估计分位数。
- path_sha256 由每步目标格、动作、修订、实体、能量和结果构成的原始序列计算。数据包去掉位置和完整环境，复算程序可以逐步比较公开列并核对已存摘要是否相同，无法重算含坐标的摘要。original_gzip_sha256 用于定位原始归档。

该包支持复算表中统计、检查事件顺序和对照已公开的报告字段。审查规则的接收情况取自 controls.csv，程序核对各行判定和统计，未重新生成错误变体。完整地图、环境观测、原始服务日志和进程内状态未随公开版分发。复算程序不能重建地图、再次验证每格碰撞或证明独立硬件效果。动作重放与外部世界审计另在隔离环境完成。

### 实验版本与可追溯性

包内 sources.json 是运行时归档的源文件及场景输入摘要清单。各项按换行统一为 LF 后的字节计算。该清单用于比对实验版本，不含源码或原始场地数据。表 IV 的事后控制程序单独列示。

- sources.json 的 SHA-256 为 `cb48b56c991fd7574f3d752788330d77019562def9d20dbbd7746eed7476f535`。
- 本次重放所用 floor_controls.py 的 SHA-256 为 `81f8b9a68a7c272384e3c4f0834d33c22982c310e560146590caf8ea7d2a2fd5`。

### 如何引用和修改

公开稿引用请注明 Wiki 06 与访问日期。英文稿使用 IEEEtran 文档类，参考文献内嵌。可用 Tectonic 编译 `Trek.tex`。表 I 的原号恢复列与表 IV 的拒绝原因在中文稿中展开，英文正文保留对应说明。当前版本、已知限制和作者待补材料见[版本说明](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)及[研究清单](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)。

---

← [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[版本与下载](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions) →
