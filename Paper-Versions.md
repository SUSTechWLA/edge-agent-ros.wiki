[[/images/section-research.png|alt=研究论文]]

## 版本与引用

**确定性优先的具身自主架构——权限分离、技能固化与持续进化**

*Deterministic-First Embodied Autonomy: Authority Separation, Skill Consolidation, and Continual Improvement*

项目公开研究手稿。引用时请注明版本日期和 [Wiki 论文入口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)。本页不代表期刊接收或预印本平台发表。

| 版本 | 主要内容 |
|---|---|
| [2026-12-15 · S8 在线增补](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S8) | 实扫场地的五单任务、转向对照与停稳核验，另列语言模型和示范学习结果。仅发布汇总，场地和逐帧数据留在内部。Wiki 03 下载包维持原校验值。 |
| [2026-12-15 · Wiki 03](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip) | [VI-Q](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit) 补测 204 次 v4 仿真，[VI-T](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution#evolution) 对照三种回退路径。[表 S6-10 与 S6-11](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#history-recheck) 分列原验证条件与开发机请求。 |
| [2026-12-15 · Wiki 02](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper-20261215-wiki02.zip) | VI-Q 跨代得失、VI-T 至 VI-W 与 S6.7–8，含 11 幅原图、补图 Q1 和[该版复算材料](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution-20261215-wiki02.zip)。 |
| [2026-12-14 · Wiki 01](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper-20261214.zip) | 正文 I–VIII、参考文献、英文摘要、支撑材料 S1–S7 与 11 幅图。含能力发现、跨工位迁移、分时补能和模型时效。 |

### 复核论文与数据

完整解压后打开 Paper.md。在 supplement 目录使用 Python 3.10 或更新版本执行下列命令。亦可[仅下载补图、数据与核对程序](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip)，在解压目录运行。复算程序只读取本地表格，核对统计和版本选择。复算本身不运行物理仿真、任务服务或模型训练。

~~~sh
python3 transfer/verify_transfer.py
python3 activation/verify.py
python3 mobile/verify.py
python3 validation/verify_validation.py
python3 retention/verify.py
~~~

### SHA-256

~~~text
e9f20423fcdbc3c0fea7e56a8613563220afb364316a25c1e53d9097403c548b  Paper.md
f6753d5e5c1cda82927f030d4c24ec7c55a90c96dbd5eb93b604127d4b51a35e  Edge-Agent-ROS-Paper-20261215-wiki02.zip
c5d6201aa8af6662caa5cc22a50f07f8232b057a27646194ba7ed8cac695d3bf  Edge-Agent-ROS-Evolution-20261215-wiki02.zip
66f7e044fb3cd1365b16e951b443777ed814c8a6538d370a2220e4bc05166f1c  Edge-Agent-ROS-Paper.zip
f98101ec793331e5992efbc997d0b6c7e9aff8409649e7d5a1ae933cb6084a62  Edge-Agent-ROS-Evolution.zip
c7c3e7a0e48d9a024d8f6710e5818e0d91ebd64673dc7012dcd4f096bf6e991a  Edge-Agent-ROS-Paper-20261214.zip
~~~

[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [论文入口历史](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper/_history) · [项目主页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)
