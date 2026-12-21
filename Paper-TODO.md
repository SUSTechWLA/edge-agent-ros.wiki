# Trek 研究进度与下一轮验证

**2026-12-21 新增证据**　[自主规划与端云实测](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Adaptive-Missions)与[分组报告](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/testing/sdd194-missions.md)单列在 Wiki 09 手稿之外。已验证真实 API 下的合成任务与局部可见静态图。独立真人语言、陌生建筑、同预算第三方 RUA、实车长程和完整发行验收仍未由该批实验覆盖。

[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [English](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-English) · [英文 PDF，18 页](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [下载公开复核包](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [版本与校验](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

## 已取得的证据

| 要核对的问题 | 在仿真中观察到了什么 | 证据与限制 |
|---|---|---|
| 机器人离开后，谁发现现场变化？ | 32 张图上，按位置回查和全部重查都交付 32 单，分别移动 4,216 和 8,478 次。变化静默时按位置回查只交付 6 单。 | [通知与回查](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Changes)。需要能观察到变化，不能用队列清空证明现场已查全。 |
| 改令如何作用于未来发现？ | 在 144 个开发条件和 2,304 个生成条件下，增量维护与全历史重建逐步核对。只修改当前队列会遗漏对后来出现对象的限制。 | [配对比较](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Evaluation)。144 单为跨任务开发矩阵，与组件实验分别计数。 |
| 做全动作是否就算完成委托？ | 四幅公开楼层布局的组合任务中，完整依赖下恢复后签收 8/8，丢失阶段约束时 8 单均完成条目却因顺序错误全部拒收。 | [原始布局与步骤](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/testing/tro-buildings.md)。真实平面布局，模拟站点与效果。 |
| 真人指令能否迁移到未示范路线？ | 在 2,234 条留出查询中，跨起点 BM25 加最少跳有 181 条到达同一终点，只有 69 条路线逐步相同。 | [路线留出](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Language)。来自公开人工语料，未运行真实视觉导航。 |
| 如何核清中断前的动作？ | 三种组件各 48 单，外部签收分别为 24、42、42。给定相同可用索引后，原号查询差异消失。 | [RUA 对照](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-RUA)。组件替换与原生循环的分母不同。 |
| 新视角一定能解除遮挡吗？ | 在固定单向位移对照中，138 mm 获得 61/64 次签收，276 mm 降至 28/64。 | [图像与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Inspection)。移动距离还会影响视野截断。 |
| ROS 2 链路验证到哪一步？ | 同一校园三次局部任务走过 5、5、4 段。两组暂停感知后各恢复一次。 | [工单、失败和分组复测](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/research/regression/README.md)。局部仿真，实机仍待执行。 |

[研究实现](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/README.md)已从独立检出复跑。原系统的[分阶段记录](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/research/regression/README.md)覆盖 21 个阶段，保留首次 rover-commissioning 失败与同版重跑。公开分支只记录本次实际执行的回归。历史版本列出的其他计划继续按原状态归档。

## 开放世界自主性仍需回答的问题

| 研究问题 | 应怎样验证 | 当前限制 |
|---|---|---|
| 新用户能否自由交代复合任务并在途中改令 | 让独立用户在未参与调试的场地表达任务。按说话者、建筑和任务组合留出。分别计入澄清、拒绝、错派、效果与求助。 | HuRIC 与 RxR 提供真实英语表达，部分试验只测提案或路径检索，仍缺完整交互任务测试。 |
| 陌生建筑中的长期发现是否可靠 | 固定委托与资源预算，隐藏场地清单，独立记录变动时间，加入换位、同名对象、退路关闭、通知丢失及重启。 | 四幅真实布局采用模拟效果。通行、对象识别、续航和接触要在现场重测。 |
| 同预算时完整 RUA 系统分别如何表现 | 冻结可见观测、模型、工具、记忆、时限与恢复接口，按任务配对，保留原生终态与第三方效果判定。 | 已有公开组件和受限原生回路对照。完整平台同预算排名尚无依据。 |
| 怎样让控制器发现静默变化 | 用独立设备或值班员给出隐藏真值，量化漏报、迟报、错误位置、被遮挡和最后一轮回查后新增物的影响。 | 一个站点完全不再被观察且没有通知时，控制器无法从本地历史判断它是否变化。 |
| 何时可以上线到产品 | 从只读记录开始，逐项验证真实操作号、重投、停稳、接触、电流、现场接管和重启恢复。 | 仿真预算无法给出设备可靠性。实机未验收。 |

## 作者与现场负责人

[实机研究方案](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study)列出配对、停机与记录办法。[产品接入](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Product)区分已确认结果、待核状态和须转人工的场景。投稿前仍要复核署名、经费、许可、研究伦理、AI 辅助披露与目标期刊最新要求。公开页面、下载包和提交历史可识别项目来源，匿名投稿时需另行准备。
