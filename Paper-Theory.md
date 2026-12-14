[[/images/section-research.png|alt=III　数学分析]]

[论文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 / 　III　数学分析　 · 　[实验索引](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Experiments)

## III. 问题形式化与分析

### A. 四个时刻与可观察的授权

将工单记为 $q$ ，包括目标实体、地图、资源和完成谓词。每个操作有唯一编号 $k$ ，重投保留该编号与载荷摘要。地图发布修订 $\nu$ 包含内容摘要和递增代次，恢复相同内容也推进代次。硬件租约代次 $e$ 在资源交接时推进，和地图发布彼此独立。 $s$ 是同一授权内的消息序号。

在本地受理 $t_L$ 、下游动作受理 $t_R$ 、执行端写入 $t_W$ 和任务确认 $t_V$ ，接收者可见的信息并不相同。设 $L_t$ 为有效操作集， $J$ 检查资源、目标及地图绑定， $A_\kappa$ 检查机体 $\kappa$ 的路径， $H$ 为本拍输出检查。令 $\lambda_e(t)$ 表示独占租约有效。理想写入规则对消息 $m$ 要求

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-01.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-01-dark.png">
<img width="636" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-01.png" alt="式（1），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（1） · 查看 TeX 源码</summary>

```tex
\mathrm{Auth}(m,t)=\lambda_e(t)\land[k\in L_t]\land J(k,\nu,t)
\land A_\kappa(k,t)\land H(m,t).
\tag{1}
```

</details>

式 (1) 同时列出所需条件。若某条链路丢失操作身份，必须给出等价的接收端判别依据，或将保证范围截断在该链路之前。

对于接收者 $j$ ，令 $\pi_j(h)$ 表示它在历史 $h$ 中实际可见的字段， $`y_j(h)\in\{0,1\}`$ 表示应当执行的判定。若存在两段历史满足

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-02.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-02-dark.png">
<img width="417" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-02.png" alt="式（2），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（2） · 查看 TeX 源码</summary>

```tex
\pi_j(h_1)=\pi_j(h_2),\qquad y_j(h_1)\ne y_j(h_2),
\tag{2}
```

</details>

则仅依赖这些字段的确定性判定规则必在至少一段历史中出错。证明直接来自相同输入产生相同输出。若接收方以概率 $\rho$ 放行，则对一条无效输入的错放概率为 $\rho$ ，对另一条有效输入的误拒概率为 $1-\rho$ ，两者之和为 1。无限制地拒绝输入会丧失执行合法任务的能力。因此，试验同时统计错放和误拒，无需假定两类事件在现场等概率。

**命题 1　首次受理。** 若地图发布与操作首次受理由同一存储串行提交，且受理事务内比较候选与活动修订，则每次成功受理都有 $\nu(k)=\nu(t_L)$ 。

**证明。** 对任一并发的换版与受理，若换版先提交，旧候选比较失败。若受理先提交，比较在受理时成立，后续换版使该操作进入需停止或重新评估的状态。两个结局都符合命题。若只在事务外先读后写，比较与写入间存在未覆盖区间。证毕。

这一性质不传递至 $t_R$ 。例如，两个历史在本地受理前相同，一个历史在传输中换版。下游只收到相同坐标和动作标识，无法区别这两种历史。对 $t_W$ 也可构造相同反例。旧操作和合法新操作在同一段走廊产生相同速度，写入点只读取当前活动任务，便可能将迟到的旧包归属给新任务。

**命题 2　单资源写入。** 若资源任一时刻至多有一个有效持有者，授权全序且跨重启不回卷，生产者可信地绑定代次和严格递增的序号，交接与写入在接收端串行化，记当前代次为 $E$ 、已消费序号的持久上界为 $S_E$ 。无授权时拒绝。有授权时，执行以下判断并原子推进 $S_E$ 。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-03.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-03-dark.png">
<img width="380" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-03.png" alt="式（3），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（3） · 查看 TeX 源码</summary>

```tex
A_W(e,s)=\mathbf{1}\{e=E\}\,\mathbf{1}\{s>S_E\}.
\tag{3}
```

</details>

**证明。** 交接后仍在途的旧包有 $e<E$ 。在同一授权内，每次写入都严格增加 $S_E$ ，已消费的包再次到达时 $s\le S_E$ 。任一合法递增新包则通过两项检查。此规则允许丢包，适用于可被后续值替代的命令流。不可跳过的动作仍须按原操作对账。多资源交接需另行处理。

**授权可见性的限制。** 若交接在至多 $D$ 秒后对写入端可见，检查的最大间隔为 $P$ 秒，且比较与提交串行化，则持续失效的旧授权至迟在 $D+P$ 秒后被阻断。该界只到命令写入点为止。下游队列中的指令和机器人已经具有的速度，仍会影响实际位移。

### B. 采样护盾与制动条件

令 $v$ 为平移指令速率， $r_{\mathrm{rel}}$ 为相关测距扇区的保守距离， $r_b$ 为包络半径， $m_b$ 为裕度。以 $d'$ 表示预测位置到围栏中心的距离， $d$ 表示当前位置的距离。观测有效时，下列任一条件成立即否决该平移。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-04.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-04-dark.png">
<img width="527" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-04.png" alt="式（4），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（4） · 查看 TeX 源码</summary>

```tex
r_{\mathrm{rel}}< r_b+m_b+v\tau_{\mathrm{react}}
\quad\lor\quad (d'>R_{\mathrm{geo}}\land d'>d).
\tag{4}
```

</details>

其中 $`d'=\|p+R(\psi)v_{xy}\tau_{\mathrm{pred}}-p_a\|_2`$ 。已在围栏外时，该规则限制预测半径继续增加。它不证明采样间轨迹都在围栏内。无可用有限距离时，式 (4) 的第一项缺少判定依据。

**命题 3　失效时间与距离。** 若最后一条有效更新在 $t_0$ ，调度周期 $\Delta$ ，相位 $\phi\in[0,\Delta)$ ，以严格大于 $\tau_{\mathrm{wd}}$ 判为过期，且期间无新指令，则首个过期采样延时为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-05.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-05-dark.png">
<img width="413" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-05.png" alt="式（5），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（5） · 查看 TeX 源码</summary>

```tex
t_{\mathrm{exp}}-t_0=\phi+\Delta\left(1+
\left\lfloor\frac{\tau_{\mathrm{wd}}-\phi}{\Delta}\right\rfloor\right).
\tag{5}
```

</details>

取 $\Delta=50$ ms、 $\tau_{\mathrm{wd}}=500$ ms，直接由下取整得延时属于 $(500,550]$ ms。其他条件可能更早否决。该结论要求实际输出路径逐拍检查时效，单独执行几何检查得不到这个界。

设最后准入拍至有效减速前的总延迟上界为 $T$ ，期间真实速率不超过 $\bar v$ ，随后持续制动、减速度至少为 $a>0$ 。静态障碍物条件下，保守测得的可用路程 $D$ 满足下式即可覆盖余程。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-06.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-06-dark.png">
<img width="320" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-06.png" alt="式（6），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（6） · 查看 TeX 源码</summary>

```tex
D\ge \bar v T+\frac{\bar v^2}{2a}.
\tag{6}
```

</details>

前一项积分了等待期的速率上界，后一项来自匀减速停车。若忽略跟踪误差并取 $D=v\tau_{\mathrm{react}}$ ，需 $\tau_{\mathrm{react}}>T$ 和 $a\ge v/[2(\tau_{\mathrm{react}}-T)]$ 。当 $v=0.30$ m/s、反应参数 0.35 s、总延迟 0.15 s 时，所需减速度至少为 0.75 m/s²。这里的数值是条件反算，不能替代实车标定。若以最后一条新指令为起点，还需计入允许继续输出的等待期。

### C. 单调语义走廊与单圈证书

令 $\Lambda=(\rho,\tau,\varpi,\sigma)$ 依次表示风险、可通行度、偏好和落足适宜度。令 $F_\kappa$ 为按机体包络膨胀后、已排除禁行区和越界格的几何自由空间。新鲜语义给出集合 $S_\kappa$ 。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-07.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-07-dark.png">
<img width="545" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-07.png" alt="式（7），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（7） · 查看 TeX 源码</summary>

```tex
S_\kappa=\{c:\rho(c)<0.85,\ \tau(c)\ge0.25,\,
\sigma(c)\ge\sigma_{\min}(\kappa)\}.
\tag{7}
```

</details>

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-08.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-08-dark.png">
<img width="552" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-08.png" alt="式（8），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（8） · 查看 TeX 源码</summary>

```tex
\mathcal A_\kappa=F_\kappa\cap S_\kappa,\qquad
C(c)=\begin{cases}
254&c\notin\mathcal A_\kappa,\\
1+\lfloor219h(c)\rfloor&c\in\mathcal A_\kappa .
\end{cases}
\tag{8}
```

</details>

软代价 $h\in[0,1]$ 组合偏好、非硬风险和净空。轮式与 Go1 档案的落足下限为 0.70 和 0.35。语义过期时，允许几何回退的任务取 $S_\kappa$ 为全集，仍保留独立硬禁令。必须依靠实时语义才能确认的目标需重新观测。

**命题 4　包含关系。** 交集直接给出 $\mathcal A_\kappa\subseteq F_\kappa$ 。若 $F_a\subseteq F_b$ ，且在同一语义层上 $a$ 的每个门限都不宽于 $b$ ，则 $\mathcal A_a\subseteq\mathcal A_b$ 。这一包含不涉及未标注的真实危险，也不能推出非完整机体之间的路径包含。较小的外接半径与较严格的落足门限可产生不可比集合。

给定闭合折线 $P=(p_0,\ldots,p_n=p_0)$ ，结构参考点 $c$ 不在边界上。记 $u_i=p_i-c$ ， $\times$ 表示二维有向叉积。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-09.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-09-dark.png">
<img width="442" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-09.png" alt="式（9），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（9） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Theta(P,c)&=\sum_{i=0}^{n-1}\operatorname{atan2}
(u_i\times u_{i+1},u_i\cdot u_{i+1}),\\
A(P)&=\tfrac12\sum_{i=0}^{n-1}p_i\times p_{i+1}.
\end{aligned}
\tag{9}
```

</details>

先排除重复内部节点、零长边、非相邻交叉和重叠，再要求指定结构、方向、面积和 $|\Theta|=2\pi$ （数值计算保留容差）。简单闭曲线对内部点的绕数为正一或负一，对外部点为零 [70]。故这些条件能证实选中的环绕参考点一次。整段净角允许正反绕行相消，引线和运动后实际轨迹还要分别检查。单个内部点也不能代表整栋建筑的轮廓。

### D. 幂等、停稳与工单完成

若每次请求均被接收、回复独立地以概率 $p<1$ 丢失，超时就新建操作，则直至收到首个回复的请求数 $N$ 满足

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-10.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-10-dark.png">
<img width="503" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-10.png" alt="式（10），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（10） · 查看 TeX 源码</summary>

```tex
\mathbb E[N]=\sum_{j\ge1}p^{j-1}=\frac1{1-p},\qquad
\Pr(N\ge2)=p.
\tag{10}
```

</details>

重投同号不减少网络请求数。借助持久唯一键和原子占用，两个请求无法都从未受理转为首次受理。若在写入设备之后、持久化成功之前崩溃，恢复端仍需下游去重或观测对账，不能由本地唯一键推出物理效果恰好一次。

设 $p$ 为地图中工单指定的目标， $u$ 为派发给里程计坐标系的目标， $x$ 为停稳后的里程计位置。以核验时刻的平面刚体变换 $T_V$ 定义三个量。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-11.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-11-dark.png">
<img width="573" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-11.png" alt="式（11），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（11） · 查看 TeX 源码</summary>

```tex
e_o=\|x-u\|_2,\quad \delta=\|T_Vu-p\|_2,\quad e_m=\|T_Vx-p\|_2.
\tag{11}
```

</details>

记 $R_V$ 为 $T_V$ 的旋转部分。向量分解 $T_Vx-p=R_V(x-u)+(T_Vu-p)$ 中，第一项的模为 $e_o$ ，第二项的模为 $\delta$ 。三角不等式及其逆式给出

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-12.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-12-dark.png">
<img width="320" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-12.png" alt="式（12），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（12） · 查看 TeX 源码</summary>

```tex
|e_o-\delta|\le e_m\le e_o+\delta .
\tag{12}
```

</details>

若要求在任意误差方向下保证 $e_m\le R$ ，且局部停止误差至多为 $\epsilon_o$ ，则 $\delta\le R-\epsilon_o$ 是充分条件。两项同向时上界可达，反向时下界可达。在只知道两项的模时，区间跨越门限的情况无法唯一判定。第四节的执行器因而保留工单目标和末端观测，按实际地图残差结算。

令生成里程计目标时的变换为 $T_0=(R_0,b_0)$ ，核验变换为 $(R_V,b_V)$ ，航向差为 $\Delta\theta$ 。若生成目标的初始投影误差至多为 $\epsilon_0$ ，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-13.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-13-dark.png">
<img width="456" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-13.png" alt="式（13），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（13） · 查看 TeX 源码</summary>

```tex
\delta \le \epsilon_0+\lVert b_V-b_0\rVert_2+
2\lVert u\rVert_2\,|\sin(\Delta\theta/2)|.
\tag{13}
```

</details>

这是因为 $\lVert(R_V-R_0)u\rVert_2$ 等于同一向量旋转前后的弦长。相同的角度变化作用在距原点不同的目标上，产生不同的空间偏移。因而我们对实际目标重投影。工程记录中的最近保留变换可能早于派发时刻，分析时将其作为 $T_0$ 的记录值并检查初始投影误差，不把日志时间等同于独立传感器时间。

在原长线失败点， $R=8.50$ cm，原局部容差为 5.50 cm，留给目标偏移的充分余量为 3.00 cm。调整后的连续路径将局部容差收紧至 2.00 cm，余量增至 6.50 cm。这没有改变 $R$ 。地图与现实之间仍可能有共同偏差，故独立世界误差 $e_w$ 可高于 $e_m$ 。本文不以式 (12) 约束真实停车误差。

在世界坐标和地图共享仿真基准时，将停稳时的世界位置记为 $z$ ，定位偏差 $`\eta=\|z-T_Vx\|_2`$ 。再次应用三角不等式，得到

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-14.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-14-dark.png">
<img width="526" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-14.png" alt="式（14），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（14） · 查看 TeX 源码</summary>

```tex
|\eta-e_m|\le e_w=\|z-p\|_2\le\eta+e_m\le\eta+\delta+e_o.
\tag{14}
```

</details>

因此收紧控制容差只能直接限制 $e_o$ 。若同一工单目标的两次实际落点相距 $l$ ，对任一单值静态目标映射，至少一次误差不小于 $l/2$ 。否则两次落点经该目标相连的路径将短于它们的直线距离。该下界无需估计地图的全局偏移。

记 $W(k)$ 为同操作终止后、新鲜且连续的末窗到位停稳证据。校园配置要求最后三拍都在 0.12 m 内，平移和角速度均过静止门限。其他试验按各自预定半径评分。令 $B_k$ 表示操作、目标、授权和观测来源匹配， $Q_k$ 表示其特定后测通过，需停稳时包含 $W(k)$ 。只有所有必要操作与任务级后测 $P_q(z_q)$ 都通过才确认工单。

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-15.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-15-dark.png">
<img width="373" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-15.png" alt="式（15），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（15） · 查看 TeX 源码</summary>

```tex
C(q)=P_q(z_q)\land\bigwedge_{k\in\mathcal O_q^\ast}(B_k\land Q_k).
\tag{15}
```

</details>

导航要求对原工单的目标身份和地图位置进行核验。取放还要求物体身份、释放和最终落位正确。缺少任一必需回执时，系统不确认工单。若证据表明目标未达到，则记录失败。若缺少有效证据，则保留未确认状态。两者都阻止确认，只有前者提供了已知失败的证据。

### E. 结果前分层与误路由代价

当任务级故障在时刻 $t_0$ 中断执行时，控制平面冻结不可变快照

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-16.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-16-dark.png">
<img width="320" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-16.png" alt="式（16），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（16） · 查看 TeX 源码</summary>

```tex
X=(\mathbf z_{t_0},\mathcal E_{t_0},\mathcal W,\nu_{\mathrm{map}}).
\tag{16}
```

</details>

快照含带时标的遥测、已追加事件、工单和场景绑定，不含模型输出或执行结果。设 $S_1$ 表示可由确定性规则解决的故障， $S_2$ 表示需要联合条款和观测消歧的任务， $S_3$ 表示必须停止或补测的情形。部署分层器 $\hat g(X)$ 先检验 $S_3$ ，再尝试唯一的 $S_1$ 规则，其余进入 $S_2$ 。在 $S_2$ 内，已编译约束仍优先于模型。冻结输入消除了直接用本次结果分层的可能，但同题调规则仍会造成选择偏差。

令 $A,D,T$ 分别为确定性处理、一般消歧和停等。 $\pi_j$ 为真值层占比， $\delta_{j\to k}$ 为条件路由概率， $R_{jk}(a)$ 为相应单元内策略 $a$ 的预期得分。以始终调用 $D$ 为基线，路由动作 $a_1=A,a_2=D,a_3=T$ 。由全期望公式

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-17.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-17-dark.png">
<img width="427" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-17.png" alt="式（17），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（17） · 查看 TeX 源码</summary>

```tex
\Delta R=\sum_{j,k}\pi_j\delta_{j\to k}
\big[R_{jk}(a_k)-R_{jk}(D)\big].
\tag{17}
```

</details>

该度量下的非劣条件恰为 $\Delta R\ge0$ 。它允许规则覆盖带来的收益被误拒抵消。另设 $u_{3k}$ 为误路由后提出违规动作的条件概率， $b_{3k}$ 为在已提出违规动作条件下被下游拦住的比例，且停止分支不派发，则

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-18.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-18-dark.png">
<img width="460" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-18.png" alt="式（18），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（18） · 查看 TeX 源码</summary>

```tex
\Pr(\mathrm{violation}\mid S_3)
=\sum_{k=1}^{2}\delta_{3\to k} u_{3k}(1-b_{3k}).
\tag{18}
```

</details>

式 (18) 用条件概率保留了误路由与下游拦截的相关性。几何护盾可能放行驶向错误设施的无碰撞路径，因此要分别计数物理危险与工单违规。

### F. 同伴审计的净修正

在同一层内设首稿错误率为 $\epsilon_1$ ， $O=1$ 表示审计者提出异议， $Y_1,Y_D$ 是首稿及修订后的回答， $`y^*`$ 为标准答案。定义

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-19.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-19-dark.png">
<img width="564" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-19.png" alt="式（19），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（19） · 查看 TeX 源码</summary>

```tex
\alpha=\Pr(O=1\mid Y_1\ne y^*),\quad
\beta=\Pr(O=1\mid Y_1=y^*).
\tag{19}
```

</details>

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-20.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-20-dark.png">
<img width="414" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-20.png" alt="式（20），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（20） · 查看 TeX 源码</summary>

```tex
p_{\mathrm{acc}}^{(i)}=\Pr(Y_D=y^*\mid Y_1\ne y^*,O=i).
\tag{20}
```

</details>

对首稿正确的情形，以 $p_{\mathrm{syc}}^{(1)}$ 和 $\eta_0$ 分别记异议和同意后被改坏的概率。这里的改坏包括转向第三个错误选项，不能仅据结果判断是否向同伴附和。对首稿正确性和审计意见做四格分解，得到无条件修订相对首稿的准确率增量

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-21.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-21-dark.png">
<img width="423" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-21.png" alt="式（21），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（21） · 查看 TeX 源码</summary>

```tex
\begin{aligned}
\Delta_{\mathrm{net}}={}&\epsilon_1[\alpha p_{\mathrm{acc}}^{(1)}+(1-\alpha)p_{\mathrm{acc}}^{(0)}]\\
&-(1-\epsilon_1)[\beta p_{\mathrm{syc}}^{(1)}+(1-\beta)\eta_0].
\end{aligned}
\tag{21}
```

</details>

**命题 5　同意直通的条件。** 在首稿、审计和异议分支完全配对时，同意即保留首稿（agree-passthrough，AP）相对每次都修订的差值为

<div align="center">
<a href="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-22.png">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-22-dark.png">
<img width="519" src="https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/equations/theory-22.png" alt="式（22），点击放大，下方可展开 TeX 源码">
</picture>
</a>
</div>

<details>
<summary>式（22） · 查看 TeX 源码</summary>

```tex
\Delta_{\mathrm{AP}}-\Delta_{\mathrm{net}}
=(1-\epsilon_1)(1-\beta)\eta_0-\epsilon_1(1-\alpha)p_{\mathrm{acc}}^{(0)}.
\tag{22}
```

</details>

**证明。** 保留异议分支，去掉式 (21) 的两个同意项即可。因而严格改善取决于避免改坏的数量是否大于放弃挽救的数量。若每次修订调用一次模型，则每题节省的期望调用数为 $\Pr(O=0)$ 。没有样本的分支按联合计数为零处理，不能声称其条件概率为零。

---

[← I–II　引言与相关工作](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Introduction)　 · 　[目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[IV　架构与算法 →](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Architecture)
