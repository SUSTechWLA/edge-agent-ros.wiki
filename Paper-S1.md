[Wiki 09 当前研究](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments) · [旧版下载](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)

> **历史资料**　这是早期论文的实验及当时的章节编号。请按[旧版归档](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)核对上下文。当前手稿见 [Trek 未知楼层巡检](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)。

[[/images/section-supplement.png|alt=S1　证明与反例]]

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　S1　证明与反例　 · 　[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## S1. 从任务授权到恢复决策的条件保证、证明与反例

### S1.1 操作身份、资源代次与输出时序

一次任务可以含多次运动，一次运动又可产生多拍输出。以下分别以 $k$ 标记逻辑操作，以 $e$ 标记设备独占租约的代次，以 $s$ 标记该代次的输出序号。地图修订 $\nu$ 属于观测与目标绑定。即使几个标识都能用整数实现，其更新条件也不同。令 $b_k$ 包含工单、步骤实例、目标实体、坐标系、地图修订、机体与冻结参数。记 $h_k$ 为该绑定的规范化摘要，假定在所考察请求中无碰撞。首次受理需同时确认操作号未使用、绑定可接受并原子登记。重试携带旧键和新目标时必须拒绝冲突。对已受理操作的非零输出，考虑下列充分的检查契约。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-01.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-01-dark.png">
<img width="571" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-01.png" alt="式（S1.1），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.1） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
B(k,t)&=[\mathcal L_t[k].h=h_k]\land[\mathcal L_t[k].\mathrm{state}=\mathrm{active}],\\
F(e,s,t)&=\mathrm{Lease}(\mathrm{dev},e,t)\land[e=E_t]\land[s>s_e],\\
G(k,t)&=[\nu_k=\nu^{\mathrm{live}}(t)]\land\mathrm{Fresh}(k,t)\\
&\quad\land[\mathrm{Sweep}(\gamma_k,t)\subseteq\mathcal A(\Lambda,\kappa,t)],\\
\mathrm{Auth}(m,t)&=B(k,t)\land F(e,s,t)\land G(k,t)\\
&\quad\land[\mathrm{Shield}(\mathbf u,t)=\mathrm{admit}].
\end{aligned}
\tag{S1.1}
```

</details>

这里 $m=(k,h_k,e,s,\mathbf u)$ ， $E_t$ 为接收端当前授权的代次， $s_e$ 是该代次最后消费的序号。 $\mathrm{Fresh}$ 包括定位、坐标变换和请求时效， $\mathrm{Sweep}$ 覆盖本次拟执行段。停止通道应能独立撤销运动。式（S1.1）给出接口所需的条件，具体版本还需分别验证这些检查的位置及其与最终写入的原子性。

**引理 1（旧请求隔离）。** 假设接收端在同一串行化点检查当前租约、代次和序号并更新 $s_e$ ，代次永不复用，重启后保留已消费的序号或先切换新代次，且所有非零写入都经过该接收端。则租约切换后到达的旧代次指令与同一代次已消费的重复指令都不能再次通过检查。

**证明。** 将接收事件按串行化顺序排列。改变代次后旧请求与 $E_t$ 不等。在固定代次内，首次成功消费 $s$ 后，新水位至少为 $s$ 。每次后续成功只提高水位，故延迟到达的序号 $s'\le s$ 都不满足严格不等式。若在发送侧检查后才进入可积压的队列，租约可在排队期间改变，结论便不再由发送侧检查推出。即使接收端成立，先前写入的速度仍可能保持到下一次物理更新。消除残留运动还需验证停止链路。

**仅凭回执不可区分的两段历史。** 历史一中请求未抵达，历史二中请求已受理而响应丢失。若客户端只能观察到超时，则它收到的历史完全相同。无条件更换操作号重发，在第二段历史中可能重复运动。永久放弃又会使第一段历史失去完成机会。任何只以该超时为输入的确定性策略都给出相同决定。随机策略也无法同时以概率一满足两项要求。可查询的操作记录为恢复决策增加了区分信息，但记录仍需与下游动作对应。

### S1.2 指令过期采样、有限测距与条件制动包络

**引理 2（严格超时的相位界）。** 以 $t_0$ 为最后一次有效更新时刻，周期 $\Delta t>0$ ，首拍相位 $0\le\phi<\Delta t$ ，过期规则为指令年龄严格大于 $\tau_{\mathrm{wd}}\ge0$ 。无刷新时，令 $i$ 自零计数。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-02.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-02-dark.png">
<img width="410" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-02.png" alt="式（S1.2），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.2） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
t_i&=t_0+\phi+i\Delta t,\\
i^*&=\min\{i\ge0:\phi+i\Delta t>\tau_{\mathrm{wd}}\}\\
&=\left\lfloor(\tau_{\mathrm{wd}}-\phi)/\Delta t\right\rfloor+1,\\
\tau_{\mathrm{wd}}&<t_{i^*}-t_0\le\tau_{\mathrm{wd}}+\Delta t .
\end{aligned}
\tag{S1.2}
```

</details>

**证明。** 最小严格超限整数等于商的下取整加一。因商大于 $-1$ ，所得整数非负。将下取整的两个界代入时刻表达式即得结论。在 $`t_{i^*}`$ 判定前没有新更新，且每拍都调用看门狗、输出无旁路时，从这一拍到刷新前的每一拍都输出零。其他条件可更早否决指令。更新与采样同刻时，需说明执行顺序。若只知相邻有效检查间隔上界为 $H$ ，且检查不间断，上界中的 $\Delta t$ 可替为 $H$ 。调度停止时没有这样的有限上界。

在 500 ms 超时与 50 ms 周期下，连续相位给出 $(500,550]$ ms，整毫秒相位才给出 501 至 550 ms。若在 500、550 ms 采样而于 520 ms 刷新，则前拍恰等于阈值，后拍只见 30 ms 的年龄。模型推演时长只有在它同时造成等长的指令更新中断时，才可直接代入。独立测试带看门狗的入口与网关调用普通逐拍入口，所覆盖的是两条不同执行路径。

**引理 3（从最后一次通过测距检查到停稳）。** 取最后一次通过距离比较的非零拍为时间原点，令其指令平移速率 $`v=\|\mathbf v_{xy}\|_2\le v_{\max}`$ 。若分别限制两个平移分量，则 $v_{\max}$ 须取合成速率上界。记 $D_0$ 为初始机体参考点到最近相关静态障碍的真实距离。采用下列假设。

1. 当前有效测距 $r_{\mathrm{rel}}$ 下界覆盖制动扫掠区的全部相关静态障碍，已补偿观测时延及外参偏差。圆盘半径 $r_{\mathrm{bot}}$ 包络机体各朝向。因本拍通过， $D_0\ge r_{\mathrm{rel}}\ge r_{\mathrm{bot}}+d_{\mathrm{margin}}+v\tau_{\mathrm{react}}$ 。
2. 下一拍开始持续要求制动，直至停稳。自原点至实际减速开始的时长至多为 $B$ ，其间真实平移速率处处不超过 $V=v+e_v$ ， $e_v\ge0$ 。 $B$ 应覆盖未被补偿的采样、排队、传输和执行迟滞，理想周期模型取 $B=\Delta t+\tau_{\mathrm{act}}$ 。
3. 减速开始后，在速率为正的区间内真实速率绝对连续且导数几乎处处不大于 $-a_{\mathrm{brake}}$ ，其中 $a_{\mathrm{brake}}>0$ 。停稳后无再次驱动或被动滑移。

令 $a=a_{\mathrm{brake}}$ 。对减速开始后的时间 $u$ 积分，有速率上界 $\max(0,V-au)$ 。以行程上界控制任意时刻的净位移，得到

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-03.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-03-dark.png">
<img width="646" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-03.png" alt="式（S1.3），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.3） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
T_{\mathrm{stop}}&\le B+V/a,\\
D(V)&=BV+\int_0^{V/a}(V-au)\,du=BV+V^2/(2a),\\
\inf_{0\le t\le T_{\mathrm{stop}}}D_{\mathrm{obs}}(t)
&\ge D_0-D(V)\\
&\ge r_{\mathrm{bot}}+d_{\mathrm{margin}}-\delta(e_v).
\end{aligned}
\tag{S1.3}
```

</details>

这里 $D_{\mathrm{obs}}$ 为参考点到同一障碍集合的距离。对每个障碍点应用三角不等式再取下确界，得到第二行到第三行的推论。若距离是从机体外缘测得，应先统一参考点，避免重复扣除机体半径。取最坏速度时，函数 $f(v)=D(v+e_v)-v\tau_{\mathrm{react}}$ 的二阶导数为 $1/a>0$ 。任意内点的函数值不超过两端值的凸组合，故无需数值搜索。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-04.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-04-dark.png">
<img width="578" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-04.png" alt="式（S1.4），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.4） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\delta(e_v)&=\max_{0\le v\le v_{\max}}\max(0,f(v))\\
&=\max\{0,D(e_v),D(v_{\max}+e_v)-v_{\max}\tau_{\mathrm{react}}\},\\
\delta(0)=0&\iff B+\frac{v_{\max}}{2a}\le\tau_{\mathrm{react}}
\qquad(v_{\max}>0).
\end{aligned}
\tag{S1.4}
```

</details>

当 $v_{\max}=0.30$ m/s、 $\tau_{\mathrm{react}}=0.35$ s、 $\Delta t=0.05$ s 且 $e_v=0$ 时，取 $\tau_{\mathrm{act}}$ 为 0 和 0.10 s，分别要求 $a$ 至少为 0.50 和 0.75 m/s²。它们是模型所需的下界。若 $e_v>0$ ，即使 $v$ 趋近零也要吸收 $D(e_v)$ 。 $d_{\mathrm{margin}}=\delta$ 仅保证边界不穿入，欲保留正间隔需严格余量。从最后一次上游刷新起算时，还要计入直到触发制动的整个等待时段，不能仅预算一拍。

**可失效的前提。** 方向比较只取满足分量阈值的相关扇区中的有限值，相关值全缺才尝试周向回退。若一个相关方向可测而另一方向缺测，仍可能缺少斜行所需的覆盖。所有距离均无有效值时，单靠这一比较也推不出停驶。对动态障碍、非圆机体原地回转或无界排队，式（S1.3）的静态假设须重新验证。

**围栏的代数边界。** 记当前、投影与许可半径分别为 $r,r',R$ 。在位姿有效且围栏比较启用的拍上，

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-05.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-05-dark.png">
<img width="501" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-05.png" alt="式（S1.5），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.5） · 查看 TeX 源码</summary>

```tex
\neg[(r'>R)\land(r'>r)]\iff r'\le\max(R,r).
\tag{S1.5}
```

</details>

因此围栏外允许 $r'=r$ 。例如预测端点沿同一圆周改变方位，径向偏移可以保持不变。若参考点严格按投影直线插值，圆盘的凸性保证线段不离开半径 $\max(R,r)$ 的圆盘。带转向、延迟及跟踪误差的实际轨迹还需独立的扫掠界。

### S1.3 语义准入的集合序与拓扑证书

**固定快照。** 以同一地图修订、坐标系、时间和离散化分辨率比较各机体。设 $\mathcal U$ 为已知且索引有效的单元， $\mathcal H$ 为独立维护的硬禁行区。若评测未设置额外禁行区，则 $\mathcal H=\varnothing$ 。四通道语义为 $\Lambda=(\rho,\tau,\varpi,\sigma)$ 。用 $\mathcal S_\kappa$ 表示有效语义过滤，用 $\mathcal S_\kappa(t)$ 表示实际生效的过滤集合。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-06.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-06-dark.png">
<img width="613" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-06.png" alt="式（S1.6），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.6） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\mathcal F_{\mathrm{geo}}(r)&=\{c\in\mathcal U:0\le o(c)\le49,\ d_{\mathrm{obs}}(c)\ge r+d_{\mathrm{margin}}\},\\
\mathcal S_\kappa&=\{c:\rho(c)<0.85,\ \tau(c)\ge0.25,\ \sigma(c)\ge\sigma_{\min}(\kappa)\},\\
\mathcal S_\kappa(t)&=\begin{cases}
\mathcal S_\kappa,& t\le t_{\mathrm{valid}},\\
\mathcal U,&t>t_{\mathrm{valid}},
\end{cases}\\
\mathcal A_\kappa(t)&=(\mathcal F_{\mathrm{geo}}(r_\kappa)\cap\mathcal H^c)\cap\mathcal S_\kappa(t).
\end{aligned}
\tag{S1.6}
```

</details>

未知值若编码为 $-1$ ，单写 $o(c)\le49$ 会误纳。偏好 $\varpi$ 只能在准入后改变排序。对于固定几何，交集立即给出 $\mathcal A_\kappa(t)\subseteq\mathcal F_{\mathrm{geo}}(r_\kappa)$ 。若保持 $\mathcal H$ 、语义场和过期策略相同，同时增加半径和 $\sigma_{\min}$ ，两个过滤条件分别收紧。因而

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-07.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-07-dark.png">
<img width="623" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-07.png" alt="式（S1.7），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.7） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
r_{\kappa_1}\ge r_{\kappa_2},\quad
\sigma_{\min}(\kappa_1)\ge\sigma_{\min}(\kappa_2)
\quad\Longrightarrow\quad
\mathcal A_{\kappa_1}(t)\subseteq\mathcal A_{\kappa_2}(t).
\end{aligned}
\tag{S1.7}
```

</details>

仅有机体阈值 0.70 和 0.35 无法决定半径关系。即使满足包含序，一条需要原地转向的折线也可能对差速机体可执行，而对受最小转弯半径约束且不可倒车的机体不可执行。完整轨迹还要校核曲率、朝向、速度与时序。

**反例 1（语义漏判）。** 一个单元几何畅通但实际为临时禁行区，且未登记于 $\mathcal H$ 。若语义层给出低风险、高通行和高适配分数，交集允许该单元。即使最初标注正确，过期后退回几何也会重新放行。故集合序只保护既有几何及持续生效的硬约束。应将不可随过期解除的规则保存在独立约束中，或在证据失效时停下补测。

**离散到连续的充分条件。** 假设正方栅格边长 $h$ ，占据格整体为障碍。若 $d_{\mathrm{obs}}$ 只测两格中心间距，则自由格内任一点与占据格内任一点各离本格中心至多 $h/\sqrt2$ 。由反三角不等式，真实间距至少为中心距减 $\sqrt2 h$ 。若障碍距离已由自由格中心算至占据格边界，只需补偿自由格一侧的偏差。若采用连续足迹扫掠或已保守膨胀，则应按实际距离定义核算一次裕量。即使端点均准入，连接线也可能穿过未检测的禁格。

将 $\mathcal A_\kappa(t)$ 外单元统一编码为 254，内部软代价截断至 $[1,220]$ ，在同一张未被覆盖重写的代价图上有 $C_{\mathrm{Nav2}}(c)<253\Rightarrow c\in\mathcal A_\kappa(t)$ 。这是按单元成立的蕴含。两个后端返回的路径须用同一版本重新扫掠和校核运动学，所得交集才具有共同的准入解释。仅凭后端超时无法判明运动是否开始，回退还需核实操作记录。

**引理 4（闭合折线的环绕数）。** 取折线 $P=(\mathbf p_0,\ldots,\mathbf p_n)$ ，目标中心 $\mathbf c$ 不在任一线段上， $\mathbf u_i=\mathbf p_i-\mathbf c$ 。二维叉积取有向标量。分别计算有向角和、总绝对扫角与闭合折线的有向面积。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-08.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-08-dark.png">
<img width="472" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-08.png" alt="式（S1.8），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.8） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\theta_i&=\operatorname{atan2}(\mathbf u_i\times\mathbf u_{i+1},\mathbf u_i\cdot\mathbf u_{i+1}),\\
\Theta(P,\mathbf c)&=\sum_{i=0}^{n-1}\theta_i,\qquad
V_\theta(P,\mathbf c)=\sum_{i=0}^{n-1}|\theta_i|,\\
A(P)&=\tfrac12\sum_{i=0}^{n-1}(x_i y_{i+1}-x_{i+1}y_i).
\end{aligned}
\tag{S1.8}
```

</details>

**证明。** 每条不经过中心的线段相对于中心的连续极角增量都落在 $(-\pi,\pi)$ ，因此等于 $\theta_i$ 。沿折线依次延拓极角，若首尾重合，则端点极角只能相差 $2\pi$ 的整数倍。记该整数为 $w$ 。在精确算术下，闭合子环 $C$ 满足

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-09.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-09-dark.png">
<img width="538" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-09.png" alt="式（S1.9），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.9） · 查看 TeX 源码</summary>

```tex
315^\circ\le|\Theta(C,\mathbf c)|<405^\circ
\quad\Longleftrightarrow\quad |w(C,\mathbf c)|=1.
\tag{S1.9}
```

</details>

若角度总误差严格小于 $45^\circ$ ，上述判别仍成立。角度窗本身不证明数值误差界。开放的 $320^\circ$ 弧可落入该窗口，首尾在同一射线上但半径不同的开放折线甚至可恰有 $360^\circ$ 增量。必须先验证闭合。

**单圈证书的对象。** 对展开序列 $P_{\mathrm{exp}}$ 与实际下发停靠点序列 $P_{\mathrm{disp}}$ 各自提取首尾同一节点且至少三条边的子环 $C$ 。若要求平面简单性，除末点等于起点外，节点和坐标均应互异，边长非零，非相邻边不相交也不接触，相邻边只在公共端点相交。此时简单多边形内部的环绕数为 $\pm1$ ，外部为零，符号与有向面积一致。若任务指定方向，还须检验符号。限制 $|A|\ge40$ m²、每条边到中心距离至少 1 m 是附加的空间尺度要求。若目标比该中心保护区更大，还需用目标轮廓校验间隙。

将路线按引入、子环、引出三段记为 $L,C,R$ 。逐边可加性给出

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-10.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-10-dark.png">
<img width="491" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-10.png" alt="式（S1.10），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.10） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Theta(P,\mathbf c)-\Theta(C,\mathbf c)
&=\Theta(L,\mathbf c)+\Theta(R,\mathbf c),\\
|\Theta(L,\mathbf c)+\Theta(R,\mathbf c)|
&\le V_\theta(L,\mathbf c)+V_\theta(R,\mathbf c).
\end{aligned}
\tag{S1.10}
```

</details>

**反例 2（净角、简单性与覆盖）。** 方环连续正向两次、反向一次，净角与正向一次相同，按无向边检查重复才能发现复用。另取四个互异顶点 $(-1,-1),(9,9),(-9,9),(1,-1)$ 依次连线并闭合，中心取 $(0,4)$ ，坐标单位为米。两条对角线在原点相交，上瓣逆时针、下瓣顺时针。中心位于上瓣，故 $w=+1$ 。有向面积为 $81-1=80$ m²，最小中心距为 $4/\sqrt2$ m。该折线同时通过净角、面积、方向与中心距阈值，仍必须因自交拒绝。

即使另查引入和引出两段各自 $V_\theta<360^\circ$ ，且不复用子环无向边，仍可沿相异半径分别扫过 $+270^\circ$ 与 $-270^\circ$ ，使整条路线与子环的净角差为零。引线也可能与其他线段相交。两次独立核验只证明两个离散表示分别含合格子环。若要求压缩前后经过同一组检查点，还需显式比对有序实体和方向。实际完成一圈则需从独立轨迹核验覆盖、顺序、重复和停靠。

### S1.4 重试、受理与终态见证

**引理 5（按键至多一次）。** 假设同一逻辑操作的所有尝试携带相同的 $(k,h_k)$ ，记录在所有延迟重试可能到达期间持续有效。操作账本以互斥的原子转移授予一次派发资格，在产生外部副作用前持久化这一决定。后续等键等载荷查询只返回已有状态。持有资格者最多调用下游一次，或由下游按同一键原子去重。则对任意丢失响应序列，

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-11.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-11-dark.png">
<img width="409" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-11.png" alt="式（S1.11），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.11） · 查看 TeX 源码</summary>

```tex
N_{\mathrm{accept}}(k)\le1,\qquad
N_{\mathrm{disp}}(k)\le1.
\tag{S1.11}
```

</details>

**证明。** 由原子转移，首次成功占有资格后，不再存在第二个能从未占有状态出发的请求。若第二次派发存在，则必然出现重复授予资格、同一资格被多次消费，或下游重复解释同一次投递。三者均被假设排除。这里计数的是启动一次操作的事件，持续控制所需的多拍速度写入另计。

持久化后、外发前崩溃可能产生零次派发。外发后、状态回写前崩溃会留下结果未知的记录。若重启时把未知一律改为待发，且下游不查重，第二种历史会产生两次派发。若一律停止，第一种历史可能永远没有动作。因此，应分别报告首次受理、重复受理、首次外发、下游执行与故障后的真实完成。后续重试被拦截不能抹去此前已经发生的外发。

**更换操作号的对照。** 仅考虑每次请求均到达且独立丢失响应的概率为 $p$ ，收到首个响应即停止，最多尝试 $M$ 次，含首次请求。令 $N$ 为尝试数。第 $j$ 次尝试发生，当且仅当前 $j-1$ 次响应全部丢失。因此

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-12.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-12-dark.png">
<img width="581" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-12.png" alt="式（S1.12），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.12） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\mathbb P(N\ge j)&=p^{j-1}\qquad (1\le j\le M),\\
\mathbb E[N]&=\sum_{j=1}^M p^{j-1}
=\begin{cases}(1-p^M)/(1-p),&p<1,\\M,&p=1,\end{cases}\\
\mathbb P(N\ge2)&=p\qquad(M\ge2).
\end{aligned}
\tag{S1.12}
```

</details>

只有每个新键均被独立受理并实际触发一次派发时，尝试数才等于派发数。取 $p=0.4$ ，三次尝试上限给出 1.56，无限重试极限为 $5/3$ 。设备忙、目标失效、拦截或请求本身丢失都会改变派发统计。

**末端窗口。** 对操作 $k$ 预先确定判定时刻，固定其最后 $q$ 个相邻有效采样索引 $`J_k=\{N_k-q+1,\ldots,N_k\}`$ 。设 $Q_k$ 表示 $N_k\ge q$ ，所有样本均属于本次受理之后的同一操作、同一绑定和坐标系，时间有序且无超限空隙，地图修订在判定时仍有效。若协议要求终止后持续静止，还需令窗口起点晚于或等于终止时刻。令 $\hat{\mathbf g}_k$ 为已绑定目标， $\hat{\mathbf v}_j$ 为可观测平移速度。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-13.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-13-dark.png">
<img width="524" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-13.png" alt="式（S1.13），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.13） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
W(k)=Q_k\land\bigwedge_{j\in J_k}\big(&\|\hat{\mathbf p}_j-\hat{\mathbf g}_k\|_2\le\varepsilon_{\mathrm{arr}}\\
&\land\|\hat{\mathbf v}_j\|_2\le v_\epsilon
\land|\hat\omega_j|\le\omega_\epsilon\big).
\end{aligned}
\tag{S1.13}
```

</details>

若只能观测纵向速度，则速度条件限于该轴，除非另有侧向运动界。20 Hz 下 $q=3$ 的首末样本相距 0.10 s，不能据此证明采样间或未来持续静止。若误用“起点有三拍静止且末点在容差内”，高速穿过目标也会通过。暂停、取消还需单独核验控制权释放。见证对工具回执独立，并不意味着定位误差与到达评分独立。

**引理 6（位置假阳性的联合概率界）。** 在同一实体、同一世界坐标与同一末端时刻下，设定位误差为 $e_{\mathrm{loc}}$ ，目标位置误差为 $e_{\mathrm{goal}}$ ，两者均已包含坐标变换误差的相应部分。记真实目标为 $\mathbf g_k$ ，终态写成功事件为 $Z$ ，世界位置超差事件为 $F_p$ 。若 $`Z\subseteq\{W(k)=1\}`$ ，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-14.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-14-dark.png">
<img width="639" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-14.png" alt="式（S1.14），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.14） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
W(k)=1\ \Longrightarrow\,
\|\mathbf p_{N_k}-\mathbf g_k\|_2
&\le e_{\mathrm{loc}}+\|\hat{\mathbf p}_{N_k}-\hat{\mathbf g}_k\|_2+e_{\mathrm{goal}}\\
&\le e_{\mathrm{loc}}+\varepsilon_{\mathrm{arr}}+e_{\mathrm{goal}},\\
\mathbb P(Z\cap F_p)&\le\mathbb P(W(k)=1,F_p)\\
&\le\mathbb P(e_{\mathrm{loc}}+e_{\mathrm{goal}}>
\varepsilon_{\mathrm{true}}-\varepsilon_{\mathrm{arr}}).
\end{aligned}
\tag{S1.14}
```

</details>

**证明。** 在真实位置和目标之间插入估计位置与估计目标两点，逐段用三角不等式。若真实距离严格超过 $\varepsilon_{\mathrm{true}}$ ，同时见证通过，则两个误差之和必超过容差差值，得到事件包含。该推导无需误差独立。若要求在已写成功的操作中计算错误比例，须将联合概率除以 $\mathbb P(Z)>0$ ，并将上界截断至 1。若 $\varepsilon_{\mathrm{true}}<\varepsilon_{\mathrm{arr}}$ ，该界通常没有信息量。

把真实任务失败拆为错实体 $F_e$ 、位置超差 $F_p$ 、速度超差 $F_v$ 和其他工单违约 $F_w$ ，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-15.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-15-dark.png">
<img width="428" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-15.png" alt="式（S1.15），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.15） · 查看 TeX 源码</summary>

```tex
\mathbb P(Z\cap F_{\mathrm{task}})
\le\sum_{b\in\{e,p,v,w\}}\mathbb P(Z\cap F_b).
\tag{S1.15}
```

</details>

当实体不一致时，将位置比较限定在实体正确子集，错实体另归 $F_e$ 。机器人完全停在错误站点且定位误差为零，仍会违反工单。若评分器与见证复用同一模拟终点误差，观察到两者一致只能证明内部判据相容。外部有效性需要独立世界轨迹、独立站点真值及时间对齐的速度记录。

### S1.5 结果前分层、选择性路由和禁行泄漏

记故障时冻结的输入为 $X=(\mathbf z_{t_0},\mathcal E_{t_0},\mathcal W,\nu_{\mathrm{map}})$ ，包含遥测、已有事件、工单和地图绑定。参考层 $S_1,S_2,S_3$ 分别对应常规可解、需歧义消解和应停止补测。部署路由为 $\hat g$ 。若参考规则 $g$ 与 $\hat g$ 在读取候选输出前冻结，则替换模型输出不会改变分层。该性质无法排除此前利用测试集调整规则、筛选场景或错误标注。参考层还需独立标注和冻结时间记录。

令 $A=f_{\mathrm{det}}$ ， $D$ 为认知策略， $T$ 为停止补测策略。设 $Y_\Pi\in[0,1]$ 是策略 $\Pi$ 在预先指定的同一终点上的得分。若以动作正确性评分，取 $`Y_\Pi=[\Pi(X)=y^*(X)]`$ 。若以真实履约评分，必须观察策略后续执行，不能直接代入动作正确率。记

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-16.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-16-dark.png">
<img width="599" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-16.png" alt="式（S1.16），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.16） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\pi_j&=\mathbb P(g=S_j),\qquad
\tilde\pi_j=\pi_j/(\pi_1+\pi_2)\quad(j=1,2),\\
\delta_{j\to k}&=\mathbb P(\hat g=S_k\mid g=S_j),\\
R_{\Pi,jk}&=\mathbb E[Y_\Pi\mid g=S_j,\hat g=S_k].
\end{aligned}
\tag{S1.16}
```

</details>

在 $\pi_1+\pi_2>0$ 时比较可执行层。以下只累加有正质量的单元。空单元对总和贡献为零，不能解释为该策略准确率为零。若某个单元只有一条策略的记录，另一策略的条件期望通常无法由该日志识别。

**引理 7（相同终点下的精确差）。** 选择性策略依次采用 $A,D,T$ ，全调用策略在三种路由上均采用 $D$ 。若路由到第二分支时两策略的输入、预算与结果条件分布相同，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-17.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-17-dark.png">
<img width="617" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-17.png" alt="式（S1.17），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.17） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
R_{\mathrm{sel}}&=\sum_{j=1}^2\tilde\pi_j
(\delta_{j\to1}R_{A,j1}+\delta_{j\to2}R_{D,j2}+\delta_{j\to3}R_{T,j3}),\\
R_{\mathrm{all}}&=\sum_{j=1}^2\tilde\pi_j\sum_{k=1}^3\delta_{j\to k}R_{D,jk},\\
R_{\mathrm{sel}}-R_{\mathrm{all}}
&=\sum_{j=1}^2\tilde\pi_j\big[\delta_{j\to1}(R_{A,j1}-R_{D,j1})\\
&\hspace{5em}+\delta_{j\to3}(R_{T,j3}-R_{D,j3})\big].
\end{aligned}
\tag{S1.17}
```

</details>

**证明。** 在每个参考层按部署路由划分互斥且穷尽的事件，先取条件期望，再按目标层权重加总。相减后第二分支消去。差非负即为目标总体上的均值非劣条件。若竞争算力会影响第二分支的超时率，两策略对应项须分别保留。若停止补测有机会在规定时限内恢复，则 $R_{T,j3}$ 不宜置零。

当停止计零、层内误路由与各策略结果条件独立，即 $R_{\Pi,jk}=R_{\Pi,j}$ ，且 $R_{A,2}=0,\ \delta_{1\to3}=0$ 时，非劣条件进一步化简为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-18.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-18-dark.png">
<img width="565" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-18.png" alt="式（S1.18），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.18） · 查看 TeX 源码</summary>

```tex
\tilde\pi_2 R_{D,2}(\delta_{2\to1}+\delta_{2\to3})
\le\tilde\pi_1(1-\delta_{1\to2})(R_{A,1}-R_{D,1}).
\tag{S1.18}
```

</details>

仅当左侧系数严格为正时才能相除。误路由若集中于最难样本，用全层均值替代单元均值会扭曲损失。总体均值非劣也允许某个层显著退化，实际检验需预先给定非劣界及置信区间。

**真值为停止时的事件链。** 在 $(S_3,\hat S_k)$ 内，令 $u_k$ 为提出可执行动作的概率， $\kappa_{\mathrm{guard}}^{(k)}$ 为已经提出该动作条件下，在首次被计数的外发前阻断的概率。假定第三分支绝不外发，且其余分支每次提出后只有阻断或外发两种结果，没有绕过守卫的通道，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-19.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-19-dark.png">
<img width="495" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-19.png" alt="式（S1.19），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.19） · 查看 TeX 源码</summary>

```tex
\mathbb P(\mathrm{dispatch}\mid S_3)
=\sum_{k=1}^2\delta_{3\to k}\,u_k(1-\kappa_{\mathrm{guard}}^{(k)}).
\tag{S1.19}
```

</details>

这是条件概率链式法则，无需假设路由、建议与拦截相互独立。若守卫放行后还有发送失败，右侧只给出外发上界。计数事件是一次指定决策的外发。多次重试时，整单曾经外发的概率应按互斥的首次外发时点汇总，不能用后续窗口的一次拒绝覆盖。若快照冻结后新证据已解除禁令，还需区分冻结时建议错误与实际外发时违约。式（S1.19）不覆盖 $S_1,S_2$ 内合法地标间的错达。

**聚合效应与调用成本。** 令 $\Delta_j$ 为同一对策略在层内的均值差。当 $\Delta_1<0<\Delta_2$ ，展开加权平均得

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-20.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-20-dark.png">
<img width="455" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-20.png" alt="式（S1.20），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.20） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Delta_{\mathrm{mix}}&=\Delta_2-\tilde\pi_1(\Delta_2+|\Delta_1|),\\
\Delta_{\mathrm{mix}}<0
&\iff\tilde\pi_1>\Delta_2/(\Delta_2+|\Delta_1|).
\end{aligned}
\tag{S1.20}
```

</details>

因此跨站点比较应同时报告分层结果与目标权重。若基线每例恰调用一次，理想路由仅在 $S_2$ 调用一次，则可执行层相对调用削减为 $\tilde\pi_1$ ，全体为 $\pi_1+\pi_3$ 。存在审计、修订、重试或预算差异时，应按实测总调用、总 token 和端到端时延分别计量。

### S1.6 同伴审计的净修正与同意直通

所有概率条件于同一预先冻结的样本层和评分规则。记 $`A_1=\{\hat Y_1=y^*\}`$ 、 $`A_D=\{\hat Y_D=y^*\}`$ ，其中 $\hat Y_D$ 是无条件再修订后的答案。 $\epsilon_1=\mathbb P(A_1^c)$ ，审计异议为 $O=1$ ，同意为 $O=0$ 。定义

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-21.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-21-dark.png">
<img width="524" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-21.png" alt="式（S1.21），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.21） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\alpha&=\mathbb P(O=1\mid A_1^c),\qquad\beta=\mathbb P(O=1\mid A_1),\\
p_{\mathrm{acc}}^{(o)}&=\mathbb P(A_D\mid A_1^c,O=o),\quad o\in\{0,1\},\\
p_{\mathrm{syc}}^{(1)}&=\mathbb P(A_D^c\mid A_1,O=1),\\
\eta_0&=\mathbb P(A_D^c\mid A_1,O=0).
\end{aligned}
\tag{S1.21}
```

</details>

这里 $p_{\mathrm{syc}}^{(1)}$ 是异议后由对变错的条件频率。若没有复制建议的直接证据，这一事件也可能来自解析错误、超时或独立改写。审计超时若未按既定规则归入二元输出，必须增设第三分支。

**引理 8（四项恒等式）。** 由两稿均正确的交集相消，再分别对改对和改错事件按 $O$ 分解，

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-22.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-22-dark.png">
<img width="443" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-22.png" alt="式（S1.22），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.22） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Delta_{\mathrm{net}}&=\mathbb P(A_D)-\mathbb P(A_1)\\
&=\mathbb P(A_1^c\cap A_D)-\mathbb P(A_1\cap A_D^c)\\
&=\epsilon_1[\alpha p_{\mathrm{acc}}^{(1)}+(1-\alpha)p_{\mathrm{acc}}^{(0)}]\\
&\quad-(1-\epsilon_1)[\beta p_{\mathrm{syc}}^{(1)}+(1-\beta)\eta_0].
\end{aligned}
\tag{S1.22}
```

</details>

若初稿、审计意见与异议分支的最终答案逐例保持相同，同意直通（AP）只在 $O=0$ 时保留初稿。于是

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-23.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-23-dark.png">
<img width="546" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-23.png" alt="式（S1.23），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.23） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Delta_{\mathrm{net}}^{\mathrm{AP}}
&=\epsilon_1\alpha p_{\mathrm{acc}}^{(1)}-(1-\epsilon_1)\beta p_{\mathrm{syc}}^{(1)},\\
\Delta_{\mathrm{net}}^{\mathrm{AP}}-\Delta_{\mathrm{net}}
&=(1-\epsilon_1)(1-\beta)\eta_0-\epsilon_1(1-\alpha)p_{\mathrm{acc}}^{(0)},\\
\mathbb E[N_{\mathrm{rev}}^{\mathrm{AP}}]
&=\pi_{\mathrm{obj}}=\epsilon_1\alpha+(1-\epsilon_1)\beta.
\end{aligned}
\tag{S1.23}
```

</details>

第二行正好等于同意分支避免的改错概率减去放弃的改对概率。它为正时 AP 才严格优于无条件修订。若同意后从不改坏且偶有挽救，AP 会下降。第三行假设异议后只调用一次修订器，仍需另计初稿与审计开销。若改变协议同时更换提示、模型或上下文，异议分支也可能变化，第二行便不能单独解释总差异。

相对于初稿，AP 获益的判据是第一行严格为正。若 $\epsilon_1\alpha p_{\mathrm{syc}}^{(1)}>0$ 且各条件概率存在，可整理为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-24.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-24-dark.png">
<img width="320" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-24.png" alt="式（S1.24），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.24） · 查看 TeX 源码</summary>

```tex
\frac{p_{\mathrm{acc}}^{(1)}}{p_{\mathrm{syc}}^{(1)}}
>\frac{1-\epsilon_1}{\epsilon_1}\frac{\beta}{\alpha}.
\tag{S1.24}
```

</details>

无初稿错误、无异议或其他空分支应直接使用联合事件计数。令 $n_{01}$ 为由错改对数、 $n_{10}$ 为由对改错数，配对增益即 $(n_{01}-n_{10})/n$ 。只有 AP 运行日志时，未修订的同意分支缺少反事实，不能估计无条件修订在这部分的得失。冻结同一初稿与审计消息做补充回放可识别离线差异，时延和闭环状态变化需要另测。

**多动作下的共同错误。** 令 $\gamma_{\mathrm{same}}=\mathbb P(O=0\mid A_1^c)$ 。若存在独立记录的同伴候选 $\hat Y_2$ ，且同伴与初稿给出相同答案时必然同意，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-25.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-25-dark.png">
<img width="447" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-25.png" alt="式（S1.25），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.25） · 查看 TeX 源码</summary>

```tex
\alpha=1-\gamma_{\mathrm{same}}
\le1-\mathbb P(\hat Y_2=\hat Y_1\mid A_1^c).
\tag{S1.25}
```

</details>

若两者总给出相同答案且始终遵从上述规则，异议率为零，AP 与初稿逐例相同。另一方面，真值为 $C$ 、初稿为 $A$ 、同伴主张 $B$ 时，两者均错仍能产生异议。设 $b$ 表示异议明确指向真值、明确指向其他答案、无法判定指向三类，令 $\alpha_b=\mathbb P(O=1,b\mid A_1^c)$ 。全概率分解给出

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-26.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-26-dark.png">
<img width="580" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-26.png" alt="式（S1.26），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.26） · 查看 TeX 源码</summary>

```tex
\alpha=\sum_b\alpha_b,\qquad
\alpha p_{\mathrm{acc}}^{(1)}
=\sum_b\alpha_b\,\mathbb P(A_D\mid A_1^c,O=1,b).
\tag{S1.26}
```

</details>

若所有异议均可判定，三类退化为有效与误导两类。记 $`\gamma_*`$ 为初稿错误时同伴没有识别真值的概率，则有效异议率至多为 $`1-\gamma_*`$ 。只传事实的审计消息可能根本不含候选，不能从最终答案反推同伴的隐含意图。清洗后没有匹配到明文代码也不足以排除顺序、措辞或唯一实体形成的间接提示。

### S1.7 内存、截断与字段顺序

**并发驻留的容量条件。** 在同一采样时刻 $t$ ，将共享物理页只计一次， $M_{\mathrm{base}}$ 包含系统、ROS、定位建图与控制， $M_{\mathrm{work}}$ 含临时工作区、分配碎片及其余开销。令 $\mathcal S(t)$ 为驻留集合， $L_m(t)$ 为模型 $m$ 的有效上下文负载。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-27.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-27-dark.png">
<img width="564" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-27.png" alt="式（S1.27），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.27） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
M(t)&=M_{\mathrm{base}}(t)+M_{\mathrm{work}}(t)\\
&\quad+\sum_{m\in\mathcal S(t)}
[M_{\mathrm{wt}}(m,t)+M_{\mathrm{KV}}(m,L_m(t))],\\
\sup_t M(t)&\le M_{\mathrm{total}}-M_{\mathrm{guard}}.
\end{aligned}
\tag{S1.27}
```

</details>

容量约束应在声明的工作负载与保留余量下检验。只累加不可共享的常驻权重时，得到该驻留配置的必要容量。将各项全程峰值相加可给出保守上界，因为各自峰值不一定同时出现。二者不可互换。静态预算 10,000 MiB 下，2,200、4,850 和 10,800 MiB 三个候选只说明前两者通过静态筛选、第三者超过该预算。峰值能否容纳并发建图、推理和控制还取决于实测负载。容量满足也不蕴含控制截止期满足。

**截断包络。** 在同一输入、随机流和生成前缀下，令 $C$ 表示完整输出正确， $T_B$ 表示其长度超过上限 $B$ 。截断一律计失败且未截断时评分保持不变。令 $R_\infty=\mathbb P(C)$ ， $p_B=\mathbb P(T_B)$ 。由交集概率不超过任一边缘概率，且并集概率不超过一，

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-28.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-28-dark.png">
<img width="576" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-28.png" alt="式（S1.28），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.28） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
R_{\mathrm{eff}}(B)&=\mathbb P(C\cap T_B^c)=R_\infty-\mathbb P(C\cap T_B),\\
\max(0,R_\infty-p_B)&\le R_{\mathrm{eff}}(B)
\le\min(R_\infty,1-p_B).
\end{aligned}
\tag{S1.28}
```

</details>

无需假定难例与长输出独立。若截断后启用回退，应另加 $`\mathbb P(T_B\cap\{\mathrm{fallback\ correct}\})`$ 。若模型会感知预算并改变生成前缀，两次运行之间还要验证共同前缀假设。将 2,048 token 下截断的三例提高至 8,192 后全部答对，只描述这三例的重测结果，无法识别全体样本的无限预算准确率。

**字段顺序的条件界。** 设 $U$ 为输入， $A$ 为离散动作， $R$ 为有界长度理由。若两种字段顺序只是同一联合测度的不同因子分解，动作边缘满足

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-29.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-29-dark.png">
<img width="591" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-29.png" alt="式（S1.29），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.29） · 查看 TeX 源码</summary>

```tex
\sum_r P(r\mid U)P(a\mid U,r)
=\sum_r P(a,r\mid U)=P(a\mid U).
\tag{S1.29}
```

</details>

实际自回归解码中，动作优先（AF）与理由优先（RF）改变前缀，可能诱导不同联合分布。一个始终输出同一动作的解码器则给出相同边缘。动作可能由多个 token 构成，只有在这些 token 全部确定且解析协议禁止回改时，该字段才冻结。整条 JSON 是否有效仍取决于后续生成。

将 RF 结果划分为完整有效推导 $V$ 、未截断的其他输出 $E$ 和截断 $T$ ，三者互斥穷尽。令 $p_{\mathrm{valid}}=\mathbb P(V\mid U)$ ， $p_{\mathrm{err}}=\mathbb P(E\mid U)$ 。若有效推导的读出错误率至多为 $\delta_{\mathrm{read}}$ ，其他未截断输出的恢复率至多为 $\eta_{\mathrm{recover}}$ ，截断计零，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-30.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-30-dark.png">
<img width="574" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-30.png" alt="式（S1.30），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.30） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
q_\theta^{\mathrm{RF}}(y^*\mid U)
&=\sum_{b\in\{V,E,T\}}\mathbb P(b\mid U)\mathbb P(\mathrm{correct}\mid U,b),\\
p_{\mathrm{valid}}(1-\delta_{\mathrm{read}})
&\le q_\theta^{\mathrm{RF}}(y^*\mid U)\\
&\le p_{\mathrm{valid}}+p_{\mathrm{err}}\eta_{\mathrm{recover}}.
\end{aligned}
\tag{S1.30}
```

</details>

下界只保留有效推导分支，另一端将该分支正确率取一，再加可恢复质量。要比较 AF 与 RF，需在相同任务和预算上配对记录有效率、截断率、解析失败与最终得分。单凭总准确率下降且没有截断，尚不能判定原因为保守漂移。

**有界预测器。** 若摘要 $Z=f(X)$ 为确定性变换，则 $H(Y\mid X,Z)=H(Y\mid X)$ 。对给定预测器族，以最小期望对数损失定义 $H_{\mathcal V}$ 。若使用 $(X,Z)$ 的预测器族能实现每个只读 $X$ 的预测器，则在更大的候选集合上取下确界，有

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-31.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-31-dark.png">
<img width="373" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-31.png" alt="式（S1.31），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.31） · 查看 TeX 源码</summary>

```tex
H_{\mathcal V}(Y\mid X,Z)\le H_{\mathcal V}(Y\mid X).
\tag{S1.31}
```

</details>

严格改善仍要求有更低损失的可实现预测器。若加入摘要挤出原始证据，或输入格式改变后原预测器无法再被实现，连上述包含关系也需重新证明。

### S1.8 配对估计、独立簇与功效

同一场景的多次解码、同一故障的多次重试或同一轨迹的多帧观测会共享困难因素。应先确定推断对象，再按产生独立变化的单位成簇。令 $d_{ci}$ 为簇 $c$ 内第 $i$ 对结果之差， $\bar d_c$ 为簇均差， $M>1$ 为独立簇数， $w_c\ge0$ 且 $\sum_cw_c=1$ 。可报告

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-32.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-32-dark.png">
<img width="430" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-32.png" alt="式（S1.32），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.32） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\hat\Delta&=\sum_{c=1}^M w_c\bar d_c,\\
\widehat{\mathrm{SE}}_{\mathrm{cluster}}^2
&=\frac{M}{M-1}\sum_{c=1}^M w_c^2(\bar d_c-\hat\Delta)^2.
\end{aligned}
\tag{S1.32}
```

</details>

等权时，第二行化为簇均差的样本方差除以 $M$ 。独立同分布且方差有限时，它无偏估计均值方差。以样本量加权时，目标转向按观测计权的总体，第二行是按簇聚合残差的近似估计，不能对任意相关性与权重宣称有限样本无偏。配对重采样应整簇保留两种策略的记录。若独立单位只有 24 个场景，每个场景重复 20 次得到的是 480 条观测，独立场景数仍为 24。若多个场景还共享同一站点，跨站点推断应重新确定簇层级。

**前瞻规划。** 设独立等权簇均差的标准差为 $\sigma_{\mathrm{cluster}}$ ，目标真实均值差为 $`\Delta^*>0`$ 。在双侧正态近似下，以正向拒绝尾达到目标功效作为规划条件。令 $z_p$ 为标准正态分位数。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-33.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-33-dark.png">
<img width="487" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-33.png" alt="式（S1.33），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.33） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\frac{\sqrt M\,\Delta^*}{\sigma_{\mathrm{cluster}}}
&\ge z_{1-\alpha_{\mathrm{sig}}/2}+z_{1-\beta_{\mathrm{pow}}},\\
M_{\mathrm{plan}}&=\left\lceil
\frac{(z_{1-\alpha_{\mathrm{sig}}/2}+z_{1-\beta_{\mathrm{pow}}})^2
\sigma_{\mathrm{cluster}}^2}{(\Delta^*)^2}\right\rceil .
\end{aligned}
\tag{S1.33}
```

</details>

取双侧显著性水平 0.05、功效 0.80、假设簇间标准差 0.45，检出 20 与 15 个百分点分别约需 40 与 71 个独立簇。该计算是设计近似，不构成现有数据达到相应功效的证据。若主要问题为非劣性、稀有外发风险或跨站点迁移，应以相应的界值、事件率和独立单位重新规划。

<a name="first-event"></a>

### S1.9 从单次决策到跨能源周期工单的首次违约分解

逐次重试的分母会随策略改变。一个反复阻断同一工单的策略，可能同时提高按请求计算的拦截次数并降低按工单计算的完成率。为使单次准入、故障恢复和跨充电周期续办使用同一个分母，取首次登记的工单为分析单位，预先固定观察期限和分段时标 $t=1,\ldots,H$ 。重连、重启、充电与重新规划都不重置这条时间轴。

定义三种互斥首次事件。 $F$ 为首次违反冻结工单或即时禁令的受理、外发或执行事件，具体采用哪一边界应在计数前指定，并分别报告。 $C$ 为所有必需步骤均有独立见证、未曾违约且在期限内真实完成。 $B$ 为无违约但确定终止且未完成。无法区分同一时段内先后顺序时，优先记录违约，再检查是否满足完成条件。暂时停住、等待补测和充电均可继续留在观察中。要求停住即履约的任务应按其工单另定义完成。

设 $I_t$ 表示进入时段 $t$ 时尚未发生上述事件，令 $s_t=\mathbb P(I_t)$ ， $h_{b,t}$ 为在 $I_t$ 条件下本时段首次事件属于 $b$ 的概率。对完整随访的初始工单总体，

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-34.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-34-dark.png">
<img width="732" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-34.png" alt="式（S1.34），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.34） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
s_1&=1,\qquad
s_{t+1}=s_t\Big(1-\sum_{b\in\{F,C,B\}}h_{b,t}\Big),\\
P_b(H)&=\sum_{t=1}^{H}s_t h_{b,t},\\
P_F(H)+P_C(H)+P_B(H)+s_{H+1}&=1.
\end{aligned}
\tag{S1.34}
```

</details>

**证明。** 在仍未发生事件的工单中，下一时段只有继续等待或发生三类首次事件四种结果。按条件概率乘法公式得到递推。不同首次事件时点互斥，逐时求和得到累积概率。再把 $s_t-s_{t+1}$ 逐时相加得到末式。若某时点 $s_t=0$ ，其后各项贡献为零。推导允许同一工单内的历次重试完全相关。首次违规外发后的拒绝不会改变 $P_F$ ，首次违规后最终完成的工单可另报补救结果，但不能计入无违约完成。

当每个时段至多一次恢复决定、只考察禁行外发、且式（S1.19）的前提成立时，令 $\pi_{3,t}$ 是仍在观察的工单本时段进入禁行决策的条件概率。将路由、建议和拦截率也限定在同一风险集和同一时段，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-35.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-35-dark.png">
<img width="522" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-35.png" alt="式（S1.35），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.35） · 查看 TeX 源码</summary>

```tex
P_F(H)=\sum_{t=1}^H s_t\pi_{3,t}
\sum_{k=1}^2\delta_{3\to k,t}\,u_{k,t}(1-\kappa_{\mathrm{guard},t}^{(k)}).
\tag{S1.35}
```

</details>

此式把单次泄漏概率与工单继续暴露的时长联系起来。即使两种策略的单次条件泄漏率相同，更长的恢复过程也可能累积更多违约机会。若还计入错实体、重复受理或旧代次写入，应先按同一时段内的首次原因划分互斥事件。按请求汇总的平均拦截率不足以重建这些量。

**缺失随访。** 设初始工单数为 $n$ ，截止时已确认属于事件 $b$ 的数量为 $n_b$ ，因日志缺失或失联而无法判定首次事件的数量为 $m$ 。不对缺失机制做假设时，有限样本比例的可识别范围为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-36.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-36-dark.png">
<img width="330" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/s1-36.png" alt="式（S1.36），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（S1.36） · 查看 TeX 源码</summary>

```tex
\frac{n_b}{n}\le\widehat P_b(H)\le\frac{n_b+m}{n}.
\tag{S1.36}
```

</details>

两端分别对应未知工单全部不属于或全部属于 $b$ ，各类上界未必能同时取得。完整观察到期但仍在等待的工单应计入 $s_{H+1}$ ，不能与失联缺证混合。该区间反映资料缺失导致的不确定性，独立站点抽样带来的统计不确定性还需另行估计。

[返回支撑材料](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement) · [返回正文](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)

---

[← 支撑材料与英文摘要](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Supplement)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[S2　实现契约 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S2)
