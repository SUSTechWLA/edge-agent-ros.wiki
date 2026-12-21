# Language-Driven Embodied Autonomy for Long-Horizon Complex Tasks in Open-World Environments

**面向开放世界环境中长程复杂任务的语言驱动具身自主性**

远行 Trek　·　中文研究手稿　·　Wiki 09　·　2026-12-20

[后续自主委托与端云对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Adaptive-Missions)在独立模拟站点上进行，未计入 Wiki 09 的统计。

[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [English](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [英文 PDF，18 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [下载公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [版本与校验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

[中文全文，连续阅读](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/Paper.md) · [英文排版源稿](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/manuscript/Manuscript.tex) · [复跑研究实现](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/README.md) · [现场验证方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study)

## 摘要

机器人离开后，用户可能追加检查项目，现场也可能新增设备。即使原任务的每个动作都已确认，原报告还有多少条目可用？本文把长程委托的交付定义为在指定时点核对当前要求、逐项效果和现场对象的过程。Trek 保存对未来发现仍然有效的指令、待确认的原操作和对象代次。站点发出的有序通知只指出何处可能改变，机器人到站后才能更新清单。我们给出这一判断成立的观测条件，并在未知、可逆的离散路网上分别改变通知位置、完整性和复查时机。在 32 张刻意改变已访位置的图上，按位置回查与每次全面回查均交付 32 单，累计移动分别为 4,216 和 8,478 次。若变化完全静默，两者各仅交付 6 单。在另 64 张事前抽取地点、固定变化时刻的图上，两者仍各交付 64 单，平均每单的移动差从 133.19 次缩小到 37.64 次。在四处公开建筑布局的组合任务中，删去阶段依赖后，8 单均交齐条目且返回，却全部违反指定顺序。对公开机器人智能体组件的比较还显示，补足可恢复的查询索引后，几种实现均能核清原操作。结果支持在明确的信息条件下按需回查，并界定了旧证据、完成计数和正确终点不足以支持整单签收的情形。

**关键词**　具身自主，语言落地，长程任务，动态环境，部分可观测性，执行监测

## 按章节阅读

- [I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)
- [III　任务、证据与整单签收](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Theory)
- [IV　系统与执行语义](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)
- [V　离站后的变化与回查](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Changes)
- [VI　跨任务配对实验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)
- [VII　真实语言、路线与目标发现](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Language)
- [VIII　长程工单、抓持改派与外部组件对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)
- [IX–X　讨论、结论与研究披露](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Discussion)
- [参考文献，76 项](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-References)

## 从系统问题查证据

| 要核对的问题 | 在仿真中观察到了什么 | 证据与限制 |
|---|---|---|
| 机器人离开后，谁发现现场变化？ | 32 张图上，按位置回查和全部重查都交付 32 单，分别移动 4,216 和 8,478 次。变化静默时按位置回查只交付 6 单。 | [通知与回查](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Changes)。需要能观察到变化，不能用队列清空证明现场已查全。 |
| 改令如何作用于未来发现？ | 在 144 个开发条件和 2,304 个生成条件下，增量维护与全历史重建逐步核对。只修改当前队列会遗漏对后来出现对象的限制。 | [配对比较](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)。144 单为跨任务开发矩阵，与组件实验分别计数。 |
| 做全动作是否就算完成委托？ | 四幅公开楼层布局的组合任务中，完整依赖下恢复后签收 8/8，丢失阶段约束时 8 单均完成条目却因顺序错误全部拒收。 | [原始布局与步骤](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/testing/tro-buildings.md)。真实平面布局，模拟站点与效果。 |
| 真人指令能否迁移到未示范路线？ | 在 2,234 条留出查询中，跨起点 BM25 加最少跳有 181 条到达同一终点，只有 69 条路线逐步相同。 | [路线留出](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Language)。来自公开人工语料，未运行真实视觉导航。 |
| 如何核清中断前的动作？ | 三种组件各 48 单，外部签收分别为 24、42、42。给定相同可用索引后，原号查询差异消失。 | [RUA 对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA)。组件替换与原生循环的分母不同。 |
| 新视角一定能解除遮挡吗？ | 在固定单向位移对照中，138 mm 获得 61/64 次签收，276 mm 降至 28/64。 | [图像与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)。移动距离还会影响视野截断。 |
| ROS 2 链路验证到哪一步？ | 同一校园三次局部任务走过 5、5、4 段。两组暂停感知后各恢复一次。 | [工单、失败和分组复测](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/research/regression/README.md)。局部仿真，实机仍待执行。 |

[报告判据与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Verification) · [复核步骤](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [产品接入](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Product) · [研究进度与待验证项](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

本稿为公开研究手稿。作者团队仍需核实署名、披露与提交条件，未宣称已被期刊录用。
