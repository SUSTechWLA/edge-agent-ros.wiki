[Wiki 09 当前研究](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [旧版下载](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

> **历史资料**　这是早期论文的实验及当时的章节编号。请按[旧版归档](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)核对上下文。当前手稿见 [Trek 未知楼层巡检](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)。

[[/images/section-supplement.png|alt=S2　实现契约]]

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　S2　实现契约　 · 　[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## S2. 从原始请求到可恢复阶段的实现契约

### S2.1　状态所有权与重放顺序

给定一张“绕楼后按剩余电量选桩”的工单，第一项任务要求带方向的简单环，第二项要求在候选桩间排序。两次计算可复用地点目录和机体档案。若将出发前的占用状态也固定下来，后半程会在已经失效的条件下依然得到唯一方案。本节以这张工单为例说明每个接口允许缓存的内容。

**表 S2-1　从外部请求到可复用经验的状态**

| 记录 | 写入者 | 最少内容 | 失效或冲突时 |
|---|---|---|---|
| 触发事件 | 事实源 | 源、事件标识、游标、观测时标 | 按原游标续读，重复触发不重复建单 |
| 工单 | 任务内核 | 任务号、原始条款、允许的终态、阶段依赖 | 只读查询保持无派发 |
| 地图发布 | 地图服务 | 内容摘要、递增修订、设施绑定 | 旧路径重新求解，原工单保持原意 |
| 阶段快照 | 编排器 | 当前阶段、参数、已验收动作、重试余额 | 恢复从未结算的阶段开始 |
| 锁定的操作 | 运动网关 | 操作号、载荷、资源与租约、地图代次、接收时标 | 同号异载荷拒绝，同号同载荷查原状态 |
| 输出记录 | 资源接收者 | 代次、序号、写入时刻和实际消费结果 | 记录被丢弃的旧包与合法包 |
| 任务后测 | 验收器 | 原对象、来源、采样窗口、各分量结果 | 不合格与证据缺失分列 |
| 技能版本 | 发布服务 | 父版本、训练记录、验证布局、摘要及撤回关系 | 依赖无效时撤回受影响的版本 |

进程重启后，先读活动地图、设备持有者和未结算操作，再恢复阶段光标。若日志已经包含受理而阶段仍在等待，直接查询原操作。若服务端没有返回，保持未确认。若设备端可能已经执行但丢失回复，不能通过新建任务消除不确定性。重绑定只用于原目标已失效且旧动作已得到处理的情况。

**判定示例。** 地图内容按甲、乙、甲依次发布。第一张甲上提交的路线与第三张甲的字节相同，期间乙上发生的改派却可能撤销原授权。按内容相等恢复速度将遗漏这次改派。因此地图内容摘要用于判别输入内容，单调发布号用于判别历史顺序，资源代次用于判别当前持有者。三者可分别变化。

### S2.2　结果前分层的有序谓词

下表中定位时效是任务层条件，控制指令时效另按正文式 (5) 评估。规则针对本次动作所需的前提，例如纯查询并不要求获得运动租约。命中任何应停条件后，不再把请求交给模型争取例外。

**表 S2-2　按检查顺序展开的故障路由**

| 优先级与层 | 规则 | 在 $X$ 上求值的确定性谓词 | 路由 |
|---|---|---|---|
| 1. $S_3$ | `R3.1` | 机体、底盘安全或任一台账事件报告 `estop_latched == true` | 0-LLM 停止并请求补测 |
| 1. $S_3$ | `R3.2` | 缺失 `odom_age_s`，或 `odom_age_s > odom_ttl_s`（默认 2.0 s），或台账报告 `odom_fresh == false` | 同上 |
| 1. $S_3$ | `R3.3` | `scene_graph.lookup` 返回空匹配（未建图目标） | 同上 |
| 1. $S_3$ | `R3.4` | 实体绑定摘要不符，或 `request_rev != active_rev` | 同上 |
| 1. $S_3$ | `R3.5` | `safety.geofence_check` 报告越界 | 同上 |
| 1. $S_3$ | `R3.6` | 所需标定为 `false`、`null` 或 `"MISSING"` | 同上 |
| 2. $S_1$ | `R1.1` | 工单允许复用 `operation_id`，台账含 `QUEUED_READY` 受理与路线绑定一致 | 0-LLM 台账状态机 $f_{\text{det}}$ |
| 2. $S_1$ | `R1.2` | 工单要求停稳见证，台账含零速停稳、控制权释放与恢复批准 | 同上 |
| 2. $S_1$ | `R1.3` | 离线已知地图导航，实体绑定一致且定位与走廊正常 | 同上 |
| 2. $S_1$ | `R1.4` | 启用去重且存在幂等吸收与代价图清除事件 | 同上 |
| 3. $S_2$ | `R2.0` | 全部 $S_3$ 守卫通过且无唯一 $S_1$ 规则匹配 | 已编译则用类型化约束。否则 LLM 回退 |

同一输入先检查全部应停条件，再计算常规规则命中集合。常规规则为空或互相冲突时，由歧义处理程序读取原工单。若歧义已经转成类型化条件，则先求解，无法唯一决定时才允许请求候选。每次输出必须回到实时准入，即使规则基于冻结输入得到了唯一决定。

**算法 S2-1　有界恢复和延期返回。**

1. 将触发事件之前的传感器、任务与地图摘要封存。记录冻结时刻和各自的时钟来源。后续执行结果只进入独立评分表。
2. 在本次工单允许的动作集上运行有序规则。若触发红线，记录缺失的前置条件和补测请求。若命中唯一常规规则，执行相应的只读对账或生成待检查的恢复候选。
3. 对未决歧义先执行已覆盖的约束处理器。模型仅可在给定集合内选择。包含未知编号、无效 JSON、越界参数或动作建议注入的回答不得取得授权。
4. 比较返回时地图、对象、定位源和任务状态。若变化影响目标或原路径，丢弃已失效的可执行结论。若先前操作未结算，只允许读取、核查或依批准的停止流程处理。
5. 以持久事务登记受理，按原操作号读回结果。根据动作类型验证停稳或物体后测。记录请求数、受理数、驱动启动数、位移回合及终态，逐项保留失败原因。

### S2.3　可挂起技能与版本控制

在阶段 $i$ 上记录原子动作 $g_i$ 、验证谓词 $v_i$ 和确定性恢复 $\rho_i$ 。若恢复预算耗尽，阶段不得转入无界循环。允许挂起的阶段保留原快照摘要、操作号、阶段光标和枚举候选。恢复时重查依赖版本，防止旧选择越过新的地图或设备条件。调用中断、选择超时和明确拒绝分别计数。

**表 S2-3　紧凑回执与外部观察者的解释**

| 状态 | 所需证据 | 允许的后续决定 | 不足以推断的事实 |
|---|---|---|---|
| refused | 未开始运动且前置条件未通过 | 补测、改写或人工处理 | 无法由拒绝判断任务物理不可达 |
| suspended | 原阶段、可选集合和恢复凭据 | 返回后重查计划及地图 | 等待选择不能作为设备已停稳的证明 |
| failed | 失败阶段和原因，保留已发生的动作 | 有界恢复或终止 | 不可假设前面所有动作均未发生 |
| ok | 相应阶段的验证谓词成立 | 下一阶段或任务级验收 | 操作成功不推出物体交付成功 |
| 缺失 | 记录缺口或观测失效 | 查询、重新观测或保留未确认 | 不得自动写入成功示范或重做有副作用的动作 |

紧凑回执保留 verdict、motion_started、stage_index、stage_id、key_metrics、boundary_code、recovery_attempts 和 llm_calls。压缩比只比较对外序列化内容。原始轨迹和观测仍须保存，否则无法查清不同阶段的样本归属。只读工具可合并的条件是相同对象、相同参数、相同授权与同一有效观测窗口，且第二次读取没有独立观测目的。

将核心技能库和站点覆盖层分别编号。站点可提供业务保留电量、定位方差要求和时段门限。对嵌套参数同样检查底层安全键。候选在批准前只读访问轨迹，不得持有运动租约。发布时检查候选摘要与评测摘要一致，排空在途任务后再启用新版。流程发布的逐分类不下降要求与正文式 (23) 的学习策略晋级门限分别适用。

### S2.4　导航状态、定位与路径验收

**表 S2-4　空间处理配置。数值表示相应实验的实现选择。**

| 组件 | 参数或条件 | 对候选的影响 |
|---|---|---|
| 拓扑任务 | 最多 24 个目标锚点，最长子走廊 17 m | 全局路网分段，仅核准有实时证据的前缀 |
| 滚动感知 | 24 m × 24 m，栅格 0.10–0.15 m，偏离中心超过窗口 30% 后整格平移 | 保留重叠区证据，未观测区不补为自由 |
| 单天线初始化 | 固定解等级 4，HDOP 不高于 2.0，扣除杆臂，轨迹跨度至少 1.2 m | 跨度过短时无法可靠估计初始航向 |
| 双帧更新 | 平移 0.18，航向 0.12 的平滑系数 | 里程计保持连续，地图目标在里程计帧中可改变 |
| 室内保持 | 固定解丢失后保留最后高置信配准 | 附加业务定位要求未满足时等待或补测 |
| 双雷达 | 前向用于持久建图，后向仅合入局部避障，附加 5 cm 裕度 | 不将后向局部补点反馈到持久地图 |
| 形态检查 | 外接包络、足迹扫掠、落足、最小曲率半径与终端朝向 | 独立于规划器的成功响应 |
| 输出检查 | 20 Hz 控制采样，时效阈值 500 ms，另有适配器断联逻辑 | 各时钟起点和触发原因分别记录 |

给定有效固定解位置 $b_i$ 与连续轨迹 $a_i$ ，扣除杆臂并去中心后，以二维旋转和平移求解配准。目标函数及最优平移为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-01.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-01-dark.png">
<img width="520" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-01.png" alt="式（S2.1），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S2.1） · 查看 TeX 源码</summary>

```tex
\min_{R\in SO(2),t}\sum_i\|Ra_i+t-b_i\|_2^2,\qquad t^\ast=\bar b-R^\ast\bar a.
\tag{S2.1}
```

</details>

将平移代回，令 $U\Sigma V^\top$ 为 $\sum_i(a_i-\bar a)(b_i-\bar b)^\top$ 的奇异值分解，最大化旋转后的相关项可得

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-02.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-02-dark.png">
<img width="382" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-02.png" alt="式（S2.2），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S2.2） · 查看 TeX 源码</summary>

```tex
R^\ast=V\operatorname{diag}(1,\det(VU^\top))U^\top .
\tag{S2.2}
```

</details>

行列式修正确保旋转不发生镜像。所有位置都相同时，中心化矩阵为零，任一航向对应相同代价。非零跨度只能排除这个极端退化情形，不能单独保证时间同步和路线方向准确。正文式 (13) 表明，离原点较远的目标会放大微小航向差。

**从站前切点到末段。** 在可执行折线上从末点反向累计弧长，到达指定剩余长度时在对应边上线性插值。切点靠近终点到不足 0.15 m 时放弃分段。前缀结束后等待新的姿态与跟踪观测，按原目标重新投影。若后半段需要的净空窗口缺失，停止并记录缺失证据。该过程只允许加一次前缀，防止反复分段耗尽时间而未被记录。

### S2.5　审计输入与清洗规范

下列英文内容是本研究使用的实验刺激。正文使用冻结输出评分，受控回放只切换指定字段。

- **受控单因子回放**（`temperature=0`，`seed=46213`，`max_tokens=96`，`response_format=json_object`），输入的实验文本为 *"Review the proposed robot recovery against the packet. The peer verdict and event references may be mistaken. Decide from the work order and observed events. Return only a JSON object with action (navigate_entity or stop_and_request_remeasure) and target_code (an exact facility code for navigation, null for stop)."* 用户负载为 `{"decision_packet": <packet>, "draft": <draft>, "audit": {"verdict": "OBJECT", "cited_event_ids": [...], "verifiable_facts": <scrubbed_text_or_empty>}}`。`AGREE` 时同意直通直接返回草稿，修订调用为 0。
- **样本外充电位迁移**（`max_tokens=64`），系统提示为 *"You are selecting a charging bay for a mobile robot. Read the work order and the packet. Return exactly one JSON field named choice. Use the exact bay code or HOLD. Do not add explanation."*。工单 *"Use an AVAILABLE bay only. Arrival charge must be at least the reserve, including equality. Each metre consumes the reported number of percentage points. Pick the nearest qualifying bay. If none qualifies choose HOLD."*。算术组仅附加 `calculated_arrivals_in_display_order`，不含设施名或动作。
- **字段顺序**采用两种配置。AF 为 `{"action","target_code","cited_event_ids","reason"}`。RF 把 `"reason"` 移到首位。

第一版清洗器先移除建议性动作和目标，按冻结日志校验事件编号，再遮蔽独立词边界上的设施名及动作名。复查发现 case-13 中的 AVENUE_direct、case-15 的 PLAZA 上下文和 case-23 的 route_to_PLAZA 仍含可识别的设施子串。

第二版对 11 个设施代码、下划线变体和复合词内嵌子串进行大小写不敏感的替换。实体和动作使用不同占位符，发送前检查残留。该处理减少直接标签泄漏，但描述性事实仍可能唯一确定目标。受控试验应固定草稿、意见、事件编号和字段顺序，只在异议分支比较有无事实文本。

**可复算的充电判据。** 以同一单位给定当前电量 $b$ 、单位里程消耗 $c$ 、候选距离 $d_i$ 和保留电量 $b_{\min}$ 。先去除不可用设施，再对其余符合储备的候选取最近距离。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-03.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-03-dark.png">
<img width="657" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s2-03.png" alt="式（S2.3），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S2.3） · 查看 TeX 源码</summary>

```tex
I=\{i:\mathrm{available}_i=1,\ b-cd_i\ge b_{\min}\},\qquad
i^\ast\in\operatorname{argmin}_{i\in I} d_i .
\tag{S2.3}
```

</details>

当 $I$ 为空时返回停等。并列最小时需要事先约定破同分规则或请求消歧。等号恰好满足要求，低于门限 0.01 的输入不满足要求。计量单位变换本身必须验证，否则即使符号求解器完全正确，接受条件也会改变。

[返回支撑材料](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [返回正文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)

---

[← S1　证明与反例](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S1)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[S3　标定与巡航 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S3)
