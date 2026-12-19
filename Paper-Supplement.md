[Trek · Wiki 07](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　数据说明与复算方法

## 数据说明与复算方法

[下载 Wiki 07 全文与数据](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip) · [英文双栏 PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.pdf) · [版本与 SHA-256](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions) · [下一轮实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

完整解压后，在解压目录运行下列命令即可复核公开表格。需要 Python 3.10 或更新版本，仅使用标准库。程序离线读取数据，不会启动机器人、模型或仿真环境。

~~~sh
python3 -B verify.py
~~~

### 每张表如何重算

| 正文 | 数据与程序 | 可以核对的结果 |
|---|---|---|
| 表 I | language.csv，verify-study.py | 64 条开发题的 4 种配置，共 256 行。按题号配对，比较参考动作、实际提案与顺序。48 条可解请求的完整匹配数依次为 20、26、24、47。另计 16 条对照 |
| 表 II | dispatch.csv，verify-dispatch.py | 从动作排列、故障位置、操作号、事件与工具回调核对 24 条指令。54 次实际回调，12 条故障指令有后继步骤，18 个潜在后继步骤均未误调 |
| 表 III | search.csv，search-0.jsonl、search-1.jsonl，verify-study.py | 按观测帧统计各标记首次出现的时刻。原始和翻转各 12 场，第 32 步各发现 23/36、24/36 个标记，执行决策总数为 419 和 417 |
| 表 IV、V 与图 2、3 | trials.csv、actions.csv、discoveries.csv、dialogue.csv，verify-inspection.py、phases.py | 12 单、3,754 个动作，含 3,676 次移动、54 次检查与 24 次补能。38 项待复核。首次充电确认间隔的六对差值中位数为 235,651 微秒 |
| 表 VI | controls.csv，verify-inspection.py | 核对三种规则对 3 条正确输入和 15 条人工改动记录的判定。三者均接收全部正确记录，错误接收数依次为 15、9、0 |

表 I 的一行指一个配置下的一条原始请求。表 II 的 N、M、G 分别表示导航、建图、经纬度汇报。故障步本身会被调用，只有此后的步骤可能被误调。表 III 的 0 和 1 代表两个几何方向，不能当成两次独立抽样。搜索轨迹给出可见标记、时刻与决策，可复核发现顺序，不能由这些列重新判断每一步的几何安全性。

### 数据来源与运行条件

- **语言与搜索。** SDD-159/160 开发环境。study.py 固定原子工具并改变两项技能的可用性，另以局部观测运行离散搜索。它会新建输出目录。模型回退在实际推理前截断。study-sources.json 给出选定的输入、插件与源文件摘要。
- **回环调度。** dispatch.py 运行本地 HTTP 服务和临时账本。运动、定位和验收结果由测试替身给出。每条记录保留规划提供者、工具及技能版本。该实验没有测量车辆制动、定位精度或地图质量。
- **综合案例。** 复用 Wiki 06 的 SDD-161 v2 试验记录。Trek 1.4.0 开发树使用可选楼层服务 1.0.0，采用独立的解析与执行入口。该组原始数据未修改，未增加长程试次。sources.json 记录当时源文件与场景输入的摘要。两份来源清单按换行统一为 LF 的字节计算，不能代替完整环境。

若持有匹配的开发树，以下命令在仓库根目录执行，假定公开包解压到相邻的 Trek-TRO-Wiki07 目录。第一次命令生成一组新结果，第二次重跑回环并与发布记录比对。这两步需要项目源码与测试依赖。版本清单覆盖选定文件，无法保证公共主分支具有完全相同的环境。

~~~powershell
./scripts/project-python.ps1 -B ../Trek-TRO-Wiki07/study.py
./scripts/project-python.ps1 -B ../Trek-TRO-Wiki07/dispatch.py --check ../Trek-TRO-Wiki07/dispatch.csv
~~~

长程案例另有 72 行首次发现、30 条交互记录。phases.py 核对 Hall 的末次必要检查前后相对原工单分别少走 17 步、多走 83 步。该分段属于事后分析。

### 长程案例的字段与单位

- 试次名由楼层、是否改令与是否重启构成。它只用于离线整理。决策端接收随机工单号。表内 atrium、detour、recharge 对应 E2、Hall、W2。
- 动作帧从 1 开始，首次观测帧从 0 开始。不同楼层的实体号不通用。clear、occupied、closed、unknown 分别表示无人、有人、关门、无法判读。最后三种必须列入待复核。
- window_us 为首次补能生效至回执确认的微秒数。dialogue_us 依次记录进度查询、排除、过期恢复、排除重投、优先的往返耗时。顺序执行，单场不用于估计分位数。
- path_sha256 由每步目标格、动作、修订、实体、能量和结果构成的原始序列计算。数据包去掉位置和完整环境，复算程序可以逐步比较公开列并核对已存摘要是否相同，无法重算含坐标的摘要。original_gzip_sha256 用于定位原始归档。

对长程案例，公开材料支持复算表中统计、检查事件顺序和对照已公开的报告字段。审查规则的接收情况取自 controls.csv，程序核对各行判定和统计，未重新生成错误变体。完整地图、环境观测、原始服务日志和进程内状态未随公开版分发。复算程序不能重建地图、再次验证每格碰撞或证明独立硬件效果。动作重放与外部世界审计另在隔离环境完成。

### 论文、图件与研究计划

- Paper.md 为中文全文，Paper-EN.md 为英文全文。以 IEEEtran 编写的 Trek.tex 内含参考文献，同目录保留三张矢量图后可用 Tectonic 编译。Trek.pdf 为双栏阅读版。
- general-figure.py 绘制图 1 的方法说明。figures.py 使用归档数据绘制图 2、3。重绘需要 Tectonic、TikZ 与 Poppler 的 pdftoppm，建议在解压副本中重绘，以免覆盖原图。
- RUA-Systems.md 列出九项相关工作的比较依据。TODO.md 记录已知缺口和送审前检查。planned-multitask.csv 预分配 36 组、144 单开发试验，trial-template.csv 仅有表头。两者均无新增实验结果。
- SHA256SUMS.txt 列出包内其他文件的校验值。引用请注明 Wiki 07、所使用的实验组和访问日期。

---

← [参考文献](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[版本与下载](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions) →
