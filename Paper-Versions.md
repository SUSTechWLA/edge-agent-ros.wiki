# 版本与下载

[Wiki 09 之后的独立模拟站点实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Adaptive-Missions)于 2026-12-21 记录。论文的版号、下载和校验摘要未变。

## Wiki 09　公开研究手稿

**Language-Driven Embodied Autonomy for Long-Horizon Complex Tasks in Open-World Environments**

[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [English](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [英文 PDF，18 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [下载公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [版本与校验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

远行 Trek，2026-12-20。引用结果时请标记版本、试验组与原始分母。英语双栏稿 18 页，含 7 张表、4 幅图。中英文各有 76 项参考文献。中文网页按原章节拆分并使用无需数学插件的符号。英文页逐页显示 PDF。

[公开提交 b00a24e](https://github.com/SUSTechWLA/edge-agent-ros/commit/b00a24ede2a202b078b783ba79d62c3e5eb35b21) · [中文连续阅读](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/Paper.md) · [LaTeX 源稿](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/manuscript/Manuscript.tex) · [实验与运行](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement)

| 文件 | SHA-256 |
|---|---|
| Trek-Paper-Wiki09.zip | `35c2a51ca594f6af607e502a465f88256319168d7c89c142d0bd669446712928` |
| Trek-Paper-Wiki09.pdf | `50721e9ec53b2130b1d1144002178bd4f69abf79254297bfeca066ab460493a5` |

Windows 可用 Get-FileHash，Linux 可用 sha256sum 校验。公开复核包只含研究相关文件，与完整内部交付包的大小及摘要不同。文稿记录仿真与离线结果，未报告实机验收或期刊录用。

## 历史版本

### Wiki 07　归档

[当时的 Wiki](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper/a9632da4cd0093b11d334534dd02591d8e92c8ec) · [英文 PDF，13 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.pdf) · [原始包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip)

以下计划与限制按当时版本保留，后续执行结果见[当前实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)。

中英文引言以 Trek（Task Reasoning and Execution Kernel）介绍系统及“远行”的寓意。研究对象扩展为开放世界中的长程复杂任务。正文先定义任务要求、实际操作和效果证据，随后分别检验技能组合、调度与局部搜索。第 VI 节保留长程巡检案例，第 VII 节核验交付结果。英文双栏稿 13 页，含 3 幅图、6 张表、4 个编号公式和 27 条参考资料。

表 I–III 使用新增的开发记录。表 IV–VI 与图 2、3 使用 Wiki 06 的原始归档。没有将不同任务的结果合并计分。新计划中的 144 单尚未运行。开放词汇感知、跨任务迁移与实机长程运行仍待检验。OpenAI Codex 辅助使用范围见正文披露，作者团队仍需复核。

| Wiki 07 文件 | SHA-256 |
|---|---|
| Trek-Paper-Wiki07.zip | `2b87e7e313c3762cf3f2f6603dfe1f5a1f087e5609dbbbb039b04a4e5e8d950b` |
| Paper.md | `707e84fb0956e10f5b9ce024aa6c60d22a8031bd1a38486c5daef1201c0e3214` |
| Paper-EN.md | `c860f0f170a2453ba82354956ab9313065ed8ee46040844c6acba07dce935414` |
| Trek.tex | `a5b15247a60d93cbe28483817c88040ccd2b7f3f2c9ef20b09827171e169c0ea` |
| Trek.pdf | `852ac2a528a86a0d717c7148da69a140b02e1a23fa39b4757b1040aab39d4adc` |
| planned-multitask.csv | `7916fb75b6ba6ad2c95bb1c1c02bf897fbc66739a046db1c5df8bf1c2f0daf36` |
| trial-template.csv | `fe36b4a298b4a70217c0fdeffbb8f575698d7c5fb8007412164e1caae3863dd8` |

### Wiki 06　长程巡检研究稿

[Wiki 06 PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki06.pdf) · [Wiki 06 原包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki06.zip) · [96 单历史计划，未运行](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Wiki06-planned-pilot.csv)

| Wiki 06 文件 | SHA-256 |
|---|---|
| Trek-Paper-Wiki06.zip | `96c5a101fab2d5a86c016b1e598a03a5424576f38460392ba3341634ade7b542` |
| Paper.md | `5cb6d78f9eb30069084f916d177d586cad4fb48ea931b764e44d7a80870ace75` |
| Paper-EN.md | `57cb8559d5112c8c2f9878a1314e8f65cfea4324bf3cc2dea6ec39d14f68b8b4` |
| Trek.tex | `ce40ef40ed003e01e6e1cbe32efcf99964b3c02a1d78dc5634f8bf898c6463ad` |
| Trek.pdf | `f8b240f1400c39e7b9d318baed8ae16605cebbcd096adcea45915537a7b13109` |
| planned-pilot.csv | `7f4a67d5d3f30175256f4659537d62d37157f1ff80babf36afa5c32c4e66fa77` |

### Wiki 05　研究稿与历史复核

[Wiki 05 PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki05.pdf) · [Wiki 05 原包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki05.zip)

| Wiki 05 文件 | SHA-256 |
|---|---|
| Trek-Paper-Wiki05.zip | `3a13c23110c6a53a3dc881e2bf930ca3da5adab605465a7cc1bc45b830a6e9a7` |
| Paper.md | `7a7e2de986f2d46c1179a5939a61afea0f3a42eda8a06ac324edf67d13dc8533` |
| Paper-EN.md | `0cf9efa896d9d830486b92ed961d7f06afcba4792a6b2ed8aa32b8774fd6cbbc` |
| Trek.tex | `24060cf956ae6c5a78ae56baca5067147e143b13faefd369cc262e7c6dc3a128` |
| Trek.pdf | `470bf04d394b028f664548fa4ee223082d8fa92da0a607536488198452149424` |

### Wiki 05 的审查记录

沿用 Wiki 04 的 12 条原始开发轨迹、3 个未改对照和 15 条错误变体。五张 CSV 原样保留。本次重审原始记录、世界重放和统计计算，未新增自主运行。正文与补证清单分别陈述已观察结果和未来实验。

| 审查问题 | 当前表述及依据 |
|---|---|
| 系统有多广，证据有多广 | Trek 面向多类机器人任务。本轮只通过专用楼层决策服务执行固定中文工单。未评测默认智能体、开放语言或跨本体迁移 |
| 哪些机制已有先例 | RUA 文献和 RegenHarness 已覆盖工具编排、异步作业、证据核对与恢复。贡献定位于同一工单中改令后才发现的对象、未决动作与报告的共同核验。尚缺同条件强基线 |
| 发现是否意味着视觉识别 | 世界给定位置、稳定身份和结构化观测。审查器用脚本和隐藏标签计算目标集，与仿真器共享模型 |
| 是否验证了全程优先与过期拦截 | 仅在检查时核对已知可达对象的优先关系。过期的是一条对话请求，未主动注入过期的执行动作。改令发生在首步，决策重启发生在第 41 或 42 次动作 |
| 多出的距离从何而来 | Hall 同时排除东区和优先西区，无法归因给单一编辑。末次必要检查后的 257 次移动也含补能与返程 |
| 能否保证一次且仅一次 | 性质 2 限于同一绑定、单写者、日志完好的决策重投。恢复依赖执行方保留结果。未证明断电或跨设备物理效果恰好一次 |
| 负例能说明什么 | 动作变体沿用原报告并先在访问集合处失败。事件号被复制，未测试两个唯一号互换。规则 C 共同改变多个条件。15 条构造错误不足以估计现场误收率 |
| 公开包能复核什么 | 可逐行复算表 I–IV 公开统计与六对轨迹字段。无完整坐标、进程日志和世界输入，无法独立再现原始执行 |

[RUA 系统对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA) · [研究清单与投稿检查](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

[下载 Wiki 04 原稿与复算包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki04.zip)

| Wiki 04 文件 | SHA-256 |
|---|---|
| Trek-Paper-Wiki04.zip | `008f7a349470aff436317fc522823ebd7752b15d80f15b8dc5cafd926a63ffc7` |
| 包内 Paper.md | `2845f0357a781a98e37e58336d781698d4124f4ca8704d4ebf9e09e7f97a68c0` |

旧题为《确定性优先的具身自主架构——权限分离、技能固化与持续进化》。旧章节按原版下载包和 [Wiki 修订历史](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper/_history) 复核。S1–S8 与持续学习、换版页面保留旧链接，供既有引用追溯。

| 版本 | 主要内容 |
|---|---|
| [2026-12-15 · S8 在线增补](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S8) | 实扫场地的五单任务、转向对照与停稳核验，另列语言模型和示范学习结果。仅发布汇总，场地和逐帧数据留在内部。Wiki 03 下载包维持原校验值。 |
| [2026-12-15 · Wiki 03](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip) | [VI-Q](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit) 补测 204 次 v4 仿真，[VI-T](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution#evolution) 对照三种回退路径。[表 S6-10 与 S6-11](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#history-recheck) 分列原验证条件与开发机请求。 |
| [2026-12-15 · Wiki 02](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper-20261215-wiki02.zip) | VI-Q 跨代得失、VI-T 至 VI-W 与 S6.7–8，含 11 幅原图、补图 Q1 和[该版复算材料](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution-20261215-wiki02.zip)。 |
| [2026-12-14 · Wiki 01](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper-20261214.zip) | 正文 I–VIII、参考文献、英文摘要、支撑材料 S1–S7 与 11 幅图。含能力发现、跨工位迁移、分时补能和模型时效。 |

### Wiki 01–03 的历史复核说明

完整解压后打开 Paper.md。在 supplement 目录使用 Python 3.10 或更新版本执行下列命令。亦可[仅下载补图、数据与核对程序](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip)，在解压目录运行。复算程序只读取本地表格，核对统计和版本选择。复算本身不运行物理仿真、任务服务或模型训练。

~~~sh
python3 transfer/verify_transfer.py
python3 activation/verify.py
python3 mobile/verify.py
python3 validation/verify_validation.py
python3 retention/verify.py
~~~

### 历史文件 SHA-256

~~~text
e9f20423fcdbc3c0fea7e56a8613563220afb364316a25c1e53d9097403c548b  Paper.md
f6753d5e5c1cda82927f030d4c24ec7c55a90c96dbd5eb93b604127d4b51a35e  Edge-Agent-ROS-Paper-20261215-wiki02.zip
c5d6201aa8af6662caa5cc22a50f07f8232b057a27646194ba7ed8cac695d3bf  Edge-Agent-ROS-Evolution-20261215-wiki02.zip
66f7e044fb3cd1365b16e951b443777ed814c8a6538d370a2220e4bc05166f1c  Edge-Agent-ROS-Paper.zip
f98101ec793331e5992efbc997d0b6c7e9aff8409649e7d5a1ae933cb6084a62  Edge-Agent-ROS-Evolution.zip
c7c3e7a0e48d9a024d8f6710e5818e0d91ebd64673dc7012dcd4f096bf6e991a  Edge-Agent-ROS-Paper-20261214.zip
~~~

[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [论文入口历史](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper/_history) · [项目主页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)
