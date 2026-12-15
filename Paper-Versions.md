[[/images/section-research.png|alt=研究论文]]

## 版本与引用

**确定性优先的具身自主架构——权限分离、技能固化与持续进化**

*Deterministic-First Embodied Autonomy: Authority Separation, Skill Consolidation, and Continual Improvement*

项目公开研究手稿。引用时请注明版本日期和 [Wiki 论文入口](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)。本页不代表期刊接收或预印本平台发表。

| 版本 | 主要内容 |
|---|---|
| [2026-12-15 · Wiki 02](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper.zip) | [VI-Q 跨代得失](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Continual-Learning#transfer-audit)、[VI-T 至 VI-W](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evolution)、[S6.7–8](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S6#managed-skill)，含完整正文、11 幅原图、补图 Q1 和复算材料。 |
| [2026-12-14 · Wiki 01](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Paper-20261214.zip) | 正文 I–VIII、参考文献、英文摘要、支撑材料 S1–S7 与 11 幅图。含能力发现、跨工位迁移、分时补能和模型时效。 |

### 复核论文与数据

完整解压后打开 Paper.md。在 supplement 目录使用 Python 3.10 或更新版本执行下列命令。亦可[仅下载补图、数据与核对程序](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Edge-Agent-ROS-Evolution.zip)，在解压目录运行。程序使用本地表格，复核统计和版本选择，未重新运行物理仿真或训练。

~~~sh
python3 transfer/verify_transfer.py
python3 activation/verify.py
python3 mobile/verify.py
~~~

### SHA-256

~~~text
1fca87f0c39222afa9d3373821e00e9df36caba90bb2b3bc4ac0cc9283624359  Paper.md
f6753d5e5c1cda82927f030d4c24ec7c55a90c96dbd5eb93b604127d4b51a35e  Edge-Agent-ROS-Paper.zip
c5d6201aa8af6662caa5cc22a50f07f8232b057a27646194ba7ed8cac695d3bf  Edge-Agent-ROS-Evolution.zip
c7c3e7a0e48d9a024d8f6710e5818e0d91ebd64673dc7012dcd4f096bf6e991a  Edge-Agent-ROS-Paper-20261214.zip
~~~

[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [论文入口历史](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper/_history) · [项目主页](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Home)
