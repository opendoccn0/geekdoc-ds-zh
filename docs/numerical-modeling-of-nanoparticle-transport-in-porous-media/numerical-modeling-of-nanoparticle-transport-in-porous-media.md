# 多孔介质中纳米颗粒传输的数值建模：MATLAB／PYTHON 方法



## 5 迭代格式与收敛性分析

### 5.1 引言

多位研究人员考察了多孔介质中数值流动技术的收敛性。例如，Afif 和 Amaziane [1,2] 研究了源于多孔介质流动的退化对流-扩散方程的有限体积格式的收敛性。此外，Jenny 等人 [3] 研究了具有 S 形通量函数的双曲守恒律的无条件收敛非线性解。进一步地，Courdiere 等人 [4] 和 Eymard 等人 [5] 对对流-扩散方程的有限体积格式进行了进一步的收敛性研究。Saad 和 Saad [6] 研究了在各向异性多孔介质中可混溶两相流的通用网格上组合有限体积非协调有限元格式的收敛性。Eymard 和 Gallouet [7] 研究了多孔介质中不可混溶两相流数值技术的收敛性。Lacroix 等人 [8] 引入了一种迭代全隐式方法来求解多孔介质中多相流问题。Lu 和 Wheeler [9] 提出了一种在高性能计算机上进行油藏迭代数值模拟的方法。Kou 和 Sun [10] 开发了一种用于异质多孔介质中具有毛细力的两相流的迭代 IMPES 格式。针对异质多孔介质中的非等温两相流，开发了一种迭代数值格式 [11]。El-Amin 等人 [12,13] 开发了一种用于多孔介质中纳米颗粒随两相流传输的迭代隐式格式。

### 5.2 单相流中纳米颗粒的迭代方法

#### 5.2.1 隐式压力-浓度格式

在探讨数值方法之前，让我们简要回顾一下由控制偏微分方程、代数约束以及初始/边界条件组成的数学模型。多孔介质中单相流纳米颗粒传输的模型包括压力方程、纳米颗粒浓度、孔壁上沉积的纳米颗粒浓度以及孔喉中捕获的纳米颗粒浓度。压力方程由达西定律与连续性方程结合得到，其形式为

$$-\nabla \cdot \frac{\mathbf{K}}{\mu} \nabla p = q \qquad (5.1)$$

纳米颗粒浓度方程

$$\varphi \frac{\partial C}{\partial t} + \nabla \cdot (\mathbf{u}C - D\nabla C) = R + Q_c \qquad (5.2)$$

孔壁上沉积的纳米颗粒浓度

$$\frac{\partial C_{s1}}{\partial t} = \begin{cases} \gamma_d |\mathbf{u}| C, & \mathbf{u} \leq u_r \\ \gamma_d |\mathbf{u}| C - \alpha_r \gamma_e |\mathbf{u} - u_r| C, & \mathbf{u} > u_r \end{cases} \qquad (5.3)$$

孔喉中捕获的纳米颗粒浓度，

$$\frac{\partial C_{s2}}{\partial t} = \gamma_{pt} |\mathbf{u}| C \qquad (5.4)$$

#### 5.2.2 迭代隐式压力浓度格式

为了数值求解上述控制偏微分方程，我们将总时间区间 $[0, T]$ 划分为 NT 个时间步长 $\Delta t^n = t^{n+1} - t^n$。此外，为了实施迭代格式，我们将每个时间步长划分为 NI 次迭代。毛细压力相对于饱和度进行线性化；因此，耦合系统被隐式求解以获得压力势。结果，在当前迭代中饱和度被显式更新，而纳米颗粒浓度、孔壁上沉积的纳米颗粒浓度以及孔喉中捕获的纳米颗粒浓度则被隐式计算。渗透率、孔隙度、相对渗透率以及其他类似参数作为后处理进行更新。此过程重复进行，直到满足误差收敛准则。在压力方程和浓度方程中采用向后欧拉时间离散化，得到

$$-\nabla \cdot \mathbf{K}(C_{s1}^{n+1,k}, C_{s2}^{n+1,k}) \nabla P^{n+1,k+1} = q^{n+1} \qquad (5.5)$$

其中 $n + 1$ 指当前时间步，而 $n$ 指前一个时间步。上标 $k + 1$ 指当前迭代步，而 $k$ 指前一个迭代步。

三个浓度方程表示为

$$\varphi(C_{s1}^{n+1,k}, C_{s2}^{n+1,k}) \frac{C^{n+1,k+1} - C^n}{\Delta t^n} + \nabla \cdot \{ \alpha_r \mathbf{u}^{n+1,k+1} C^{n+1,k+1} - D(p^{n+1,k+1}, C_{s1}^{n+1,k}, C_{s2}^{n+1,k}) \nabla C^{n+1,k+1} \}$$
$$= R(p^{n+1,k+1}, C^{n+1,k}, C_{s1}^{n+1,k}) + Q_C^{n+1}, \qquad (5.6)$$

$$\frac{C_{s1}^{n+1,k+1} - C_{s1}^n}{\Delta t^n} = \begin{cases} \alpha_r \gamma_d |\mathbf{u}^{n+1,k+1}| C^{n+1,k+1}, & \mathbf{u}^{n+1,k+1} \leq u_r \\ \alpha_r \gamma_d |\mathbf{u}^{n+1,k+1}| C^{n+1,k+1} - \alpha_r \gamma_e |\mathbf{u}^{n+1,k+1} - u_r| C_{s1}^{n+1,k+1}, & \mathbf{u}^{n+1,k+1} > u_r \end{cases} \qquad (5.7)$$

以及

$$\frac{C_{s2}^{n+1,k+1} - C_{s2}^n}{\Delta t^n} = \alpha_r \gamma_{pt} |\mathbf{u}^{n+1,k+1}| C^{n+1,k+1} \qquad (5.8)$$

可以注意到，上述传输方程 (5.6)–(5.8) 中的对流项乘以了松弛因子 $\alpha_r$。由于速度向量 $\mathbf{u}$ 是压力 $p$ 的函数，渗透率 $\mathbf{K}$ 和孔隙度 $\varphi$ 也是压力 $p$ 和浓度 $C$ 的函数；而 $D$ 和 $R$ 都是 $p$、$C_{s1}$ 和 $C_{s2}$ 的函数。因此，$\mathbf{K}$ 和 $\varphi$ 将使用前一次迭代步的 $C_{s1}$ 和 $C_{s2}$。同时，$D$ 和 $R$ 在当前迭代步的 $p$、$C_{s1}$ 和 $C_{s2}$ 处计算。

压力方程的代数形式可表示为

$$\mathbf{A}_a(\mathbf{C}_{s1}^{n+1,k}, \mathbf{C}_{s2}^{n+1,k}) \mathbf{p}^{n+1,k+1} = \mathbf{Q}_a^{n+1} \qquad (5.9)$$

可以看出矩阵 $\mathbf{A}_a$ 依赖于向量 $\mathbf{C}_{s1}$ 和 $\mathbf{C}_{s2}$。

现在，我们可以更新速度向量 $\mathbf{u}^{n+1,k+1}$，并将其代入浓度的代数方程 (5.6)，得到

$$\mathbf{B}_r(\mathbf{p}^{n+1,k+1}, \mathbf{C}_{s1}^{n+1,k}, \mathbf{C}_{s2}^{n+1,k}) \mathbf{C}^{n+1,k+1} =$$
$$\mathbf{Q}_{ct}(\mathbf{p}^{n+1,k+1}, \mathbf{C}^{n+1,k}, \mathbf{C}_{s1}^{n+1,k}, \mathbf{C}_{s2}^{n+1,k}) \qquad (5.10)$$

其中

$$\mathbf{B}_{t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}_{s 1}^{n+1, k}, \mathbf{C}_{s 2}^{n+1, k}\right)=\Delta t^{n} \mathbf{M}\left(\mathbf{C}_{s 1}^{n+1, k}, \mathbf{C}_{s 2}^{n+1, k}\right)^{-1}$$
$$\left[\mathbf{B}_{w}\left(\mathbf{p}^{n+1, k+1}\right)-\mathbf{B}_{D}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}_{s 1}^{n+1, k}, \mathbf{C}_{s 2}^{n+1, k}\right)\right] \qquad (5.11)$$

以及

$$\mathbf{Q}_{c t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k}, \mathbf{C}_{s 1}^{n+1, k}, \mathbf{C}_{s 2}^{n+1, k}\right)=\Delta t^{n} \mathbf{M}\left(\mathbf{C}_{s 1}^{n+1, k}, \mathbf{C}_{s 2}^{n+1, k}\right)^{-1}$$
$$\left[\mathbf{Q}_{c}^{n+1}-\mathbf{R}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k}, \mathbf{C}_{s 1}^{n+1, k}\right)\right] \mathbf{C}^{n} \qquad (5.12)$$

这样，在 $\mathbf{R}$ 项中我们使用了前一次迭代步的向量 $\mathbf{C}_{s 1}^{n+1, k}$，因为它依赖于两个向量 $\mathbf{C}$ 和 $\mathbf{C}_{s 1}$，以在 $\mathbf{u}>u_{r}$ 的情况下保持 $\mathbf{R}$ 的线性。否则，在 $\mathbf{u} \leq u_{r}$ 的情况下它总是线性的。

此外，$\mathbf{C}_{s 1}$ 方程的代数形式写为

$$\mathbf{C}_{s 1}^{n+1, k+1}=\left\{\begin{array}{l}\mathbf{R}_{1 t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}, \mathbf{C}_{s 1}^{n}\right), \quad \mathbf{u}^{n+1, k+1} \leq u_{r} \\ \left[\mathbf{I}+\Delta t^{n} \mathbf{R}_{2}\left(\mathbf{p}^{n+1, k+1}\right)\right]^{-1} \mathbf{R}_{1 t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}, \mathbf{C}_{s 1}^{n}\right), \mathbf{u}^{n+1, k+1}>u_{r},\end{array}\right. \qquad (5.13)$$

其中

$$\mathbf{R}_{1 t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}, \mathbf{C}_{s 1}^{n}\right)=\Delta t^{n} \mathbf{R}_{1}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}\right)+\mathbf{C}_{s 1}^{n} \qquad (5.14)$$

由于矩阵 $\mathbf{R}_{2}$ 是正定的，对于足够小的 $\Delta t^{n}$，矩阵 $\mathbf{I}+\Delta t^{n} \mathbf{R}_{2}$ 是可逆的。

最后，$\mathbf{C}_{s 2}$ 方程的代数方程变为

$$\mathbf{C}_{s 2}^{n+1, k+1}=\mathbf{R}_{3 t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}, \mathbf{C}_{s 2}^{n}\right) \qquad (5.15)$$

其中

$$\mathbf{R}_{3 t}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}, \mathbf{C}_{s 2}^{n}\right)=\Delta t^{n} \mathbf{R}_{3}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}\right)+\mathbf{C}_{s 2}^{n} \qquad (5.16)$$

以及，

$$\mathbf{R}_{3}\left(\mathbf{p}^{n+1, k+1}, \mathbf{C}^{n+1, k+1}\right)=\gamma_{p t}\left|\mathbf{u}^{n+1, k+1}\right| \mathbf{C}^{n+1, k+1} \qquad (5.17)$$

#### 5.2.3 收敛性理论

本节对上述迭代方法进行理论收敛性分析。很容易证明浓度 $\mathbf{C}, \mathbf{C}_{s 1}, \mathbf{C}_{s 2}$ 的有界性，因为它们自然地受到最大边界的限制，即

$$\|C\| \leq C_{0} \leq 1,\left\|\mathbf{C}_{s 1}\right\| \leq C_{s 1, \max } \leq 1, \text { and }\left\|\mathbf{C}_{s 2}\right\| \leq C_{s 2, \max } \leq 1$$

此外，渗透率具有上下界。同样，所有边界条件和源项 $\mathbf{Q}_{w}, \mathbf{Q}_{ac}, \mathbf{Q}_{s}$ 和 $\mathbf{Q}_{c}$ 也自然是有界的。

##### 5.2.3.1 假设

A. （连续性）：为保证矩阵函数的连续性，我们假设 $\mathbf{A}_{a}(\mathbf{C}_{s1}, \mathbf{C}_{s2}), \mathbf{B}_{w}(\mathbf{p}), \mathbf{B}_{D}(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2}), \mathbf{R}(\mathbf{p}, C, \mathbf{C}_{s1}), \mathbf{R}_{1}(\mathbf{p}, C)$ 和 $\mathbf{R}_{3}(\mathbf{p}, C)$ 是利普希茨连续的，即对于任意压力 $\mathbf{p}, \bar{\mathbf{p}}$，浓度 $C, \bar{C}, \mathbf{C}_{s1}, \bar{\mathbf{C}}_{s1}, \mathbf{C}_{s2}$ 和 $\bar{\mathbf{C}}_{s2}$。

B. （有界性）：存在正实数 $C_{a}, C_{D}, C_{R}, C_{R_{1}}, C_{R_{2}}$ 和 $C_{R_{3}}$ 使得，
B1: $\|\mathbf{A}_{a}(\mathbf{C}_{s1}, \mathbf{C}_{s2}) - \mathbf{A}_{a}(\bar{\mathbf{C}}_{s1}, \bar{\mathbf{C}}_{s2})\| \le C_{a} [\|\mathbf{C}_{s1} - \bar{\mathbf{C}}_{s1}\| + \|\mathbf{C}_{s2} - \bar{\mathbf{C}}_{s2}\|]$
B2: $\|\mathbf{B}_{D}(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2}) - \mathbf{B}_{D}(\bar{\mathbf{p}}, \bar{\mathbf{C}}_{s1}, \bar{\mathbf{C}}_{s2})\| \le C_{D} [\|\mathbf{p} - \bar{\mathbf{p}}\| + \|\mathbf{C}_{s1} - \bar{\mathbf{C}}_{s1}\| + \|\mathbf{C}_{s2} - \bar{\mathbf{C}}_{s2}\|]$
B3: $\|\mathbf{R}(\mathbf{p}, C, \mathbf{C}_{s1}) - \mathbf{R}(\bar{\mathbf{p}}, \bar{C}, \bar{\mathbf{C}}_{s1})\| \le C_{R} [\|\mathbf{p} - \bar{\mathbf{p}}\| + \|C - \bar{C}\| + \|\mathbf{C}_{s1} - \bar{\mathbf{C}}_{s1}\|]$
B4: $\|\mathbf{R}_{1}(\mathbf{p}, C) - \mathbf{R}_{1}(\bar{\mathbf{p}}, \bar{C})\| \le C_{R_{1}} [\|\mathbf{p} - \bar{\mathbf{p}}\| + \|C - \bar{C}\|]$
B5: $\|\mathbf{R}_{2}(\mathbf{p}) - \mathbf{R}_{2}(\bar{\mathbf{p}}_{w})\| \le C_{R_{2}} \|\mathbf{p} - \bar{\mathbf{p}}\|$
B6: $\|\mathbf{R}_{3}(\mathbf{p}, C) - \mathbf{R}_{3}(\bar{\mathbf{p}}, \bar{C})\| \le C_{R_{3}} [\|\mathbf{p} - \bar{\mathbf{p}}\| + \|C - \bar{C}\|]$

C. $\mathbf{M}(\mathbf{C}_{s1}, \mathbf{C}_{s2})$ 对于所有 $\mathbf{C}_{s1}, \mathbf{C}_{s2}$ 是可逆的，且其逆有界，即 $\|\mathbf{M}(\mathbf{C}_{s1}, \mathbf{C}_{s2})^{-1}\| \le M_{m}$，其中 $M_{m} > 0$。

D. $\mathbf{A}_{a}(\mathbf{C}_{s1}, \mathbf{C}_{s2})$ 对于所有 $\mathbf{C}_{s1}$ 和 $\mathbf{C}_{s2}$ 是可逆的，且其逆有界，即 $\|\mathbf{A}_{a}(\mathbf{C}_{s1}, \mathbf{C}_{s2})^{-1}\| \le M_{a}$，其中 $M_{a} > 0$。

E. 矩阵 $\mathbf{I} + \Delta t^{n} \mathbf{R}_{2}$ 仅在 $\Delta t^{n}$ 足够小时才可逆，因为矩阵 $\mathbf{R}_{2}$ 始终是正的；其逆有界，即 $\|(\mathbf{I} + \Delta t^{n} \mathbf{R}_{2})^{-1}\| \le R_{m}$，其中 $R_{m} > 0$。

##### 5.2.3.2 引理

下面我们陈述两个基本引理，它们将用于证明收敛定理。

**引理 5.1.** （有界性）
在上述假设下，对于任意 $\mathbf{p}, \mathbf{C}_{s1}$ 和 $\mathbf{C}_{s2}$，矩阵 $\mathbf{B}_{t}(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2})$ 是可逆的，
$\|\mathbf{B}_{t}(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2})^{-1}\| \le \frac{1}{1 - \Delta t^{n} B_{m}(N_{w} + N_{D})}$，如果 $\Delta t^{n} < \frac{1}{B_{m}(N_{w} + N_{D})}$。

**引理 5.2.** （连续性）
矩阵 $\mathbf{B}_t(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2})$、$\mathbf{R}_{1t}(\mathbf{p}, \mathbf{C}, \mathbf{C}_{s1})$ 和 $\mathbf{R}_{3t}(\mathbf{p}, \mathbf{C}, \mathbf{C}_{s2})$ 是利普希茨连续的，即对于任意浓度值 $\mathbf{C}, \overline{\mathbf{C}}, \mathbf{C}_{s1}, \overline{\mathbf{C}}_{s1}, \mathbf{C}_{s2}, \overline{\mathbf{C}}_{s2}$，我们有，

$\|\mathbf{Q}_{ct}(\mathbf{p}, \mathbf{C}, \mathbf{C}_{s1}, \mathbf{C}_{s2}) - \mathbf{Q}_{ct}(\overline{\mathbf{p}}, \overline{\mathbf{C}}, \overline{\mathbf{C}}_{s1}, \overline{\mathbf{C}}_{s2})\| \leq \Delta t^n C_R [\|\mathbf{p} - \overline{\mathbf{p}}\| + \|\mathbf{C} - \overline{\mathbf{C}}\| + \|\mathbf{C}_{s1} - \overline{\mathbf{C}}_{s1}\|]$

$\|\mathbf{R}_{1t}(\mathbf{p}, \mathbf{C}, \mathbf{C}_{s1}) - \mathbf{R}_{1t}(\overline{\mathbf{p}}, \overline{\mathbf{C}}, \mathbf{C}_{s1})\| \leq \Delta t^n C_{R_1} [\|\mathbf{p} - \overline{\mathbf{p}}\| + \|\mathbf{C} - \overline{\mathbf{C}}\|]$,

$\|\mathbf{R}_{3t}(\mathbf{p}, \mathbf{C}, \mathbf{C}_{s2}) - \mathbf{R}_{3t}(\overline{\mathbf{p}}, \overline{\mathbf{C}}, \mathbf{C}_{s2})\| \leq \Delta t^n C_{R_3} [\|\mathbf{p} - \overline{\mathbf{p}}\| + \|\mathbf{C} - \overline{\mathbf{C}}\|]$,

因此，

$\|\mathbf{B}_t(\mathbf{p}, \mathbf{C}_{s1}, \mathbf{C}_{s2}) - \mathbf{B}_t(\overline{\mathbf{p}}, \overline{\mathbf{C}}_{s1}, \overline{\mathbf{C}}_{s2})\| \leq [C_m + \Delta t^n(C_{wB} + C_D)]$

$+\Delta t^n(C_{wB} + C_D)\|\mathbf{p} - \overline{\mathbf{p}}\| + \Delta t^n C_D [\|\mathbf{C}_{s1} - \overline{\mathbf{C}}_{s1}\| + \|\mathbf{C}_{s2} - \overline{\mathbf{C}}_{s2}\|]$

##### 5.2.3.3 定理

**定理 5.1.** *在假设 (A-E) 成立的前提下。假设对于任意时间步 $n + 1, n \geq 0$，存在压力 $\mathbf{p}^{n+1}$、浓度 $\mathbf{C}^{n+1}, \mathbf{C}_{s1}^{n+1}$ 和 $\mathbf{C}_{s2}^{n+1}$ 的解。如果前一时间步的解 $\mathbf{C}^n, \mathbf{C}_{s1}^n$ 和 $\mathbf{C}_{s2}^n$ 被选为精确解 $\mathbf{C}^{n+1}, \mathbf{C}_{s1}^{n+1}$ 和 $\mathbf{C}_{s2}^{n+1}$ 的初始近似 $\mathbf{C}^{n+1,0}, \mathbf{C}_{s1}^{n+1,0}$ 和 $\mathbf{C}_{s2}^{n+1,0}$，那么存在一个合适的时间步长 $\Delta t^n$，使得由所提方法生成的序列 $\mathbf{p}^{n+1,k}, \mathbf{C}^{n+1,k}, \mathbf{C}_{s1}^{n+1,k}$ 和 $\mathbf{C}_{s2}^{n+1,k}$ 分别收敛到 $\mathbf{p}^{n+1}, \mathbf{C}^{n+1}, \mathbf{C}_{s1}^{n+1}$ 和 $\mathbf{C}_{s2}^{n+1}$。*

**证明：**
使用数学归纳法证明此定理。现在，让我们考虑精确解 $\mathbf{C}^{n+1}, \mathbf{C}_{s1}^{n+1}$ 和 $\mathbf{C}_{s2}^{n+1}$ 的初始近似 $\mathbf{C}^{n+1,0}, \mathbf{C}_{s1}^{n+1,0}$ 和 $\mathbf{C}_{s2}^{n+1,0}$ 作为前一时间步的解 $\mathbf{p}^n, \mathbf{C}^n, \mathbf{C}_{s1}^n$ 和 $\mathbf{C}_{s2}^n$。由于浓度值 $C$ 位于 $[0, C_0]$ 中，$\mathbf{C}_{s1}$ 位于 $[0, c_{s1,\max} < c_0]$ 中，且 $\mathbf{C}_{s2}$ 位于 $[0, c_{s2,\max} < c_0]$ 中，我们有，

$\|\mathbf{c}^{n+1,0} - \mathbf{c}^{n+1}\| + \|\mathbf{c}_{s1}^{n+1,0} - \mathbf{c}_{s1}^{n+1}\| + \|\mathbf{c}_{s2}^{n+1,0} - \mathbf{c}_{s2}^{n+1}\| = \|\mathbf{c}^n - \mathbf{c}^{n+1}\| + \|\mathbf{c}_{s1}^n - \mathbf{c}_{s1}^{n+1}\| + \|\mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1}\|$

在下文中，我们将证明

$\|\mathbf{c}^{n+1,k} - \mathbf{c}^{n+1}\| + \|\mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1}\| + \|\mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1}\| \leq \gamma^k [\|\mathbf{c}^n - \mathbf{c}^{n+1}\| + \|\mathbf{c}_{s1}^n - \mathbf{c}_{s1}^{n+1}\| + \|\mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1}\|], k \geq 0$

$k = 0$ 的情况由公式 (5.18) 中初始近似的选择所保证。我们假设公式 (5.19) 对 $k \geq 0$ 成立，现在我们将证明 $k + 1$ 的情况。在假设 (A, B1) 以及引理 5.1 和 5.2 成立，并假设 $\| \mathbf{p}^{n+1} \| \leq M_p$ 的条件下，可以得到

$\| \mathbf{p}^{n+1,k+1} - \mathbf{p}^{n+1} \| \leq \| \mathbf{A}_a \left( \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right)^{-1} \| \left[ \| \mathbf{A}_a \left( \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) - \mathbf{A}_a \left( \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) \| \| \mathbf{p}^{n+1} \| + \| \mathbf{Q}_a^{n+1,k} - \mathbf{Q}_a^{n+1} \| \right] \leq M_a M_p C_a \left[ \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \right] + M_a C_{q1}$

此外，压力 $\mathbf{p}^{n+1}$ 和浓度 $\mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}$ 和 $\mathbf{c}_{s2}^{n+1}$ 的精确解满足以下关系：

$\mathbf{B}_t \left( \mathbf{p}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) \mathbf{c}^{n+1} = \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right)$

从公式 (5.10) 中减去公式 (5.23)，得到

$\mathbf{B}_t \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) \mathbf{c}^{n+1,k+1} - \mathbf{B}_t \left( \mathbf{p}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) \mathbf{c}^{n+1} = \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) - \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right)$

这可以改写为

$\mathbf{B}_t \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) \left[ \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \right] = \left[ \mathbf{B}_t \left( \mathbf{p}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) - \mathbf{B}_t \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) \right] \mathbf{c}^{n+1} + \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) - \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right)$

利用假设 (A) 和引理 5.1 及 5.2，我们可以得到

$\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| \leq \| \mathbf{B}_t \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right)^{-1} \| \left[ \| \mathbf{B}_t \left( \mathbf{p}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) - \mathbf{B}_t \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) \| + \| \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k} \right) - \mathbf{Q}_{ct} \left( \mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1} \right) \| \right] \leq C_{pB} \| \mathbf{p}^{n+1,k+1} - \mathbf{p}^{n+1} \| + C_{cB} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{cB_1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{cB_2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \|$

其中

$$C_{pB} = \frac{\Delta t^n M_m (C_{wB} + C_D + C_R)}{1 - \Delta t^n B_m M_m (N_w + N_D)},$$

$$C_{cB} = \frac{\Delta t^n M_m C_R}{1 - \Delta t^n B_m M_m (N_w + N_D)},$$

$$C_{cB_1} = \frac{\Delta t^n M_m (C_D + C_R)}{1 - \Delta t^n B_m M_m (N_w + N_D)},$$

以及，

$$C_{cB_2} = \frac{\Delta t^n M_m C_D}{1 - \Delta t^n B_m M_m (N_w + N_D)}.$$

体积浓度 $\mathbf{c}_{s1}^{n+1}$ 的精确解可能满足

$$\mathbf{c}_{s1}^{n+1} = \begin{cases} \mathbf{R}_{1t}(\mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n), & \mathbf{u}^{n+1} \le u_r \\ [\mathbf{I} + \Delta t^n \mathbf{R}_2(\mathbf{p}^{n+1})]^{-1} \mathbf{R}_{1t}(\mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n), & \mathbf{u}^{n+1} > u_r \end{cases}$$

(5.25)

将式 (5.13) 减去式 (5.24) 并利用引理 5.2，可以得到

$$\|\mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1}\| \le R_m$$

$$\|\mathbf{R}_{1t}(\mathbf{p}^{n+1,k+1}, \mathbf{c}^{n+1,k+1}, \mathbf{c}_{s1}^n) - \mathbf{R}_{1t}(\mathbf{p}^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n)\|$$

$$\le R_m \Delta t^n C_{R_1} [\|\mathbf{p}^{n+1,k+1} - \mathbf{p}^{n+1}\| + \|\mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1}\|]$$

(5.26)

注意，对于条件 $(\mathbf{u}^{n+1,k+1} \le u_r)$，$R_m = 1$。这证明了 $\mathbf{c}_{s1}^{n+1,k+1}$ 收敛于 $\mathbf{c}_{s1}^{n+1}$。同样，我们可以通过满足此不等式来证明 $\mathbf{c}_{s2}^{n+1,k+1}$ 收敛于 $\mathbf{c}_{s2}^{n+1}$，

$$\|\mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1}\| \le \Delta t^n C_{R_3} [\|\mathbf{p}^{n+1,k+1} - \mathbf{p}^{n+1}\| + \|\mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1}\|]$$

(5.27)

现在，让我们重写上述不等式，即式 (5.24)–(5.27)。首先，如果我们将式 (5.20) 代入式 (5.24) 并进行整理，可以得到

$$\|\mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1}\| \le C_{cB} \|\mathbf{c}^{n+1,k} - \mathbf{c}^{n+1}\| + C_{cs_1} \|\mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1}\|$$

$$+ C_{cs_2} \|\mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1}\|$$

(5.28)

其中 $C_{cs1} = C_{sB}C_{sw4} + C_{pB}C_{p2} + C_{cB_1}$ 且 $C_{cs2} = C_{sB}C_{sw4} + C_{pB}C_{p2} + C_{cB_2}$。

类似地，将式 (5.20)、(5.26)、(5.27) 和 (5.28) 代入式 (5.26)，我们得到

$\| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| \leq C_{s1,c} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{s1,s1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{s1,s2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \quad (5.29)$

其中

$C_{s1,c} = R_m \Delta t^n C_{R_1} C_{cB}$,
$C_{s1,s1} = R_m \Delta t^n C_{R_1} (C_{sw4} + C_{p2} + C_{cs1})$,
以及,
$C_{s1,s2} = R_m \Delta t^n C_{R_1} (C_{sw4} + C_{p2} + C_{cs2})$.

最后，将式 (5.28) 和 (5.29) 代入式 (5.27)，我们得到

$\| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq C_{s2,c} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{s2,s1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{s2,s2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \quad (5.30)$

其中

$C_{s2,c} = \Delta t^n C_{R_3} C_{cB}$,
$C_{s2,s1} = \Delta t^n C_{R_3} (C_{sw4} + C_{p2} + C_{cs1})$,
以及
$C_{s2,s2} = \Delta t^n C_{R_3} (C_{sw4} + C_{p2} + C_{cs2})$.

如果我们对上述三个不等式 (5.30)–(5.32) 求和，我们得到

$\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma_2 \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + \gamma_3 \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \gamma_4 \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma \left[ \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \right] \quad (5.31)$

其中

$$\gamma_2 = C_{cB} + C_{s1,c} + C_{s2,c},$$
$$\gamma_3 = C_{sw4} + C_{cs1} + C_{s1,s1} + C_{s2,s1},$$
$$\gamma_4 = C_{sw4} + C_{cs2} + C_{s1,s2} + C_{s2,s2},$$

以及

$$\gamma = \gamma_2 + \gamma_3 + \gamma_4.$$

由于对 $k$ 情况成立的假设，我们进一步得到

$$\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma^{k+1} [ \| \mathbf{c}^{n} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n} - \mathbf{c}_{s2}^{n+1} \| ]$$

(5.32)

因此，通过数学归纳法，我们证明了式 (5.29) 中不等式的正确性。因此，可以得出结论：对于小的 $\Delta t^n$，有 $\gamma < 1$，因此当 $k \to \infty$ 时，序列 $\mathbf{c}^{n+1,k}$ 收敛于 $\mathbf{c}^{n+1}$，序列 $\mathbf{c}_{s1}^{n+1,k}$ 收敛于 $\mathbf{c}_{s1}^{n+1}$，序列 $\mathbf{c}_{s2}^{n+1,k}$ 收敛于 $\mathbf{c}_{s2}^{n+1}$，这完成了证明。

### 5.3 两相流中纳米粒子的迭代方法

现在，让我们回顾一下纳米粒子和两相流的控制微分方程。饱和度方程和达西方程为

$$\varphi \frac{\partial S_{\alpha}}{\partial t} + \nabla \cdot \mathbf{u}_{\alpha} = 0, \quad \alpha = w, o$$

(5.33)

$$u_{\alpha} = -\frac{k_{r\alpha}}{\mu_{\alpha}} K \nabla P_{\alpha}, \quad \alpha = w, o$$

(5.34)

纳米粒子在水相中传输，假设纳米粒子的一个区间尺寸为，

$$\varphi \frac{\partial (S_w C)}{\partial t} + \nabla \cdot (\mathbf{u}_w C - \varphi S_w D \nabla C) = R$$

(5.35)

$$R = \frac{\partial C_{s1}}{\partial t} + \frac{\partial C_{s2}}{\partial t}$$

(5.36)

附着和脱附方程给出为

$$\frac{\partial C_{s1}}{\partial t} = \begin{cases} \gamma_d |\mathbf{u}_w| C, & u_w \le u_c \\ \gamma_d |\mathbf{u}_w| C - \gamma_e |\mathbf{u}_w - u_c| C_{s1}, & u_w > u_c, \end{cases}$$

以及

$$\frac{\partial C_{s2}}{\partial t} = \gamma_{pt} |\mathbf{u}_w| C,$$

所有项、变量和常数均在第 1 章中详细提供。

#### 5.3.1 隐式压力显式饱和度–隐式浓度格式

迭代隐式压力显式饱和度–隐式浓度 (IMPES-IMC) 技术是为两相流中的纳米粒子传输而开发的。IMPES 是解决两相流问题的著名方法。顾名思义，IMPES-IMC 方法显然基于 IMPES。

#### 5.3.2 迭代 IMPES-IMC 技术

如果我们将总时间区间 $[0, T]$ 划分为 $N_T$ 个步长，步长为 $\Delta t^n = t^{n+1} - t^n$，其中 $n+1$ 指当前时间步，$n$ 代表前一个时间步。此外，让我们在每个时间步上应用 $N_I$ 次迭代，并将当前迭代步记为 $k+1$，前一次迭代记为 $k$。

同时，我们使用向后欧拉方法来离散化饱和度和浓度方程中的时间导数。为了计算压力，需要联立求解以下两个方程：

$$- \nabla \cdot \lambda_t (s_w^{n+1,k}) \mathbf{K} \left( c_{s1}^{n+1,k}, c_{s2}^{n+1,k} \right) \nabla P_w^{n+1,k+1} - \nabla \cdot \lambda_n (s_w^{n+1,k}) \mathbf{K} \left( c_{s1}^{n+1,k}, c_{s2}^{n+1,k} \right) \nabla P_c (s_w^{n+1,k+1}) = q_t^{n+1}$$

$$\varphi \left( c_{s1}^{n+1,k}, c_{s2}^{n+1,k} \right) \frac{s_w^{n+1,k+1} - s_w^n}{\Delta t^n} - q_w^{n+1} = - \nabla \cdot \lambda_t (s_w^{n+1,k}) \mathbf{K} \left( c_{s1}^{n+1,k}, c_{s2}^{n+1,k} \right) \nabla P_w^{n+1,k+1}$$

毛管势 $P_c$ 被线性化 [14] 为

$$P_c (S_w^{n+1,k+1}) \cong P_c (S_w^{n+1,k}) + P_c' (S_w^{n+1,k}) [S_w^{n+1,k+1} - S_w^{n+1,k}]$$

其中 $P'_c$ 是 $P_c$ 的一阶导数。

为了更新饱和度，我们使用以下显式方程：

$$\varphi\left(c_{s1}^{n+1,k}, c_{s2}^{n+1,k}\right) \frac{s_w^{n+1,k+1}-s_w^n}{\Delta t^n}+\alpha_{r1} \nabla \cdot\left(f_w^{n+1,k} \mathbf{u}_a^{n+1,k+1}\right)=q_w^{n+1}$$

(5.42)

其中 $\alpha_{r1}$ 是一个松弛因子。

纳米粒子浓度以及沉积/释放纳米粒子浓度的方程分别表示如下：

$$\varphi\left(c_{s1}^{n+1,k}, c_{s2}^{n+1,k}\right) \frac{s_w^{n+1,k+1} c^{n+1,k+1}-s_w^n c^n}{\Delta t^n}+\nabla \cdot$$
$$\left\{\alpha_r \mathbf{u}_w^{n+1,k+1} c^{n+1,k+1}-D\left(s_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, c_{s1}^{n+1,k}, c_{s2}^{n+1,k}\right) \nabla c^{n+1,k+1}\right\}$$
$$=R\left(s_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, c^{n+1,k}, c_{s1}^{n+1,k}\right)+Q_c^{n+1},$$

(5.43)

$$\frac{c_{s1}^{n+1,k+1}-c_{s1}^n}{\Delta t^n}$$
$$=\left\{\begin{array}{l}\alpha_{r2} \gamma_d\left|\mathbf{u}_w^{n+1,k+1}\right| c^{n+1,k+1}, \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \mathbf{u}_w^{n+1,k+1} \leq u_r \\ \alpha_{r2} \gamma_d\left|\mathbf{u}_w^{n+1,k+1}\right| c^{n+1,k+1}-\alpha_{r2} \gamma_e\left|\mathbf{u}_w^{n+1,k+1}-u_r\right| c_{s1}^{n+1,k+1}, & \mathbf{u}_w^{n+1,k+1}>u_r\end{array}\right.$$

以及

$$\frac{c_{s2}^{n+1,k+1}-c_{s2}^n}{\Delta t^n}=\alpha_{r3} \gamma_{pt}\left|\mathbf{u}_w^{n+1,k+1}\right| c^{n+1,k+1}$$

(5.44)

(5.45)

其中 $\alpha_{r2}$ 和 $\alpha_{r3}$ 也是松弛因子。在上述方程中，$\mathbf{K}$ 和 $\varphi$ 均使用 $c_{s1}$ 和 $c_{s2}$ 的前一次迭代步的值。另一方面，$D$ 和 $R$ 是在 $S_w$ 和 $\mathbf{P}_w$ 的当前迭代步 $k+1$ 以及 $c_{s1}$ 和 $c_{s2}$ 的前一次迭代步计算的。此外，变量 $\lambda_w, \lambda_n, \lambda_t$ 和 $f_w$ 是根据前一次迭代 $k$ 的饱和度计算的。

应用以单元为中心的有限差分 (CCFD) 空间格式来离散化上述方程组 (5.39)–(5.45)。压力方程的离散化形式可给出如下：

$$\mathbf{A}_a\left(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right) \mathbf{P}_w^{n+1,k+1}$$
$$+\mathbf{A}_c\left(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right) \mathbf{P}_d\left(\mathbf{s}_w^{n+1,k+1}\right)=\mathbf{Q}_{a c}^{n+1}$$

(5.46)

矩阵向量 $\mathbf{P}_d\left(\mathbf{s}_w^{n+1, k+1}\right)$ 由下式给出

$$
\mathbf{P}_d\left(\mathbf{s}_w^{n+1, k+1}\right) = \mathbf{P}_c\left(\mathbf{s}_w^{n+1, k}\right) + \mathbf{P}^{\prime}\left(\mathbf{s}_w^{n+1, k}\right)\left[\mathbf{s}_w^{n+1, k+1} - \mathbf{s}_w^{n+1, k}\right] \quad (5.47)
$$

由 $\mathbf{P}_c^{\prime}$ 离散化得到的矩阵向量 $\mathbf{P}^{\prime}$ 是一个对角矩阵，定义为

$$
\mathbf{P}^{\prime}\left(\mathbf{s}_w^{n+1, k}\right) = \operatorname{diag}\left(\mathbf{P}^{\prime}\left(\mathbf{s}_{w, h}^{n+1, k}\right)\right), h=1, 2, \ldots, N_c \quad (5.48)
$$

其中 $N_c$ 是所有单元的总数。

类似地，饱和度方程的空间离散化变为

$$
\mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \frac{\mathbf{s}_w^{n+1, k+1} - \mathbf{s}_w^n}{\Delta t^n} + \mathbf{A}_w\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{P}_w^{n+1, k+1} = \mathbf{Q}_w^{n+1} \quad (5.49)
$$

其中 $\mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right)$ 是一个替代孔隙度的对角矩阵，是 $\mathbf{c}_{s 1}^{n+1, k}$ 和 $\mathbf{c}_{s 2}^{n+1, k}$ 的函数。

压力-饱和度方程的耦合矩阵形式变为

$$
\mathbf{A}_t\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{P}_w^{n+1, k+1} = \mathbf{Q}_t\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \quad (5.50)
$$

其中

$$
\mathbf{A}_t\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) = \mathbf{A}_a\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) - \Delta t^n \mathbf{A}_c\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{P}^{\prime}\left(\mathbf{s}_w^{n+1, k}\right) \mathbf{M}^{-1} \mathbf{A}_w\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \quad (5.51)
$$

以及

$$
\mathbf{Q}_t\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) = \mathbf{Q}_{a c}^{n+1} - \mathbf{A}_c\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \times \left[\mathbf{P}_c\left(\mathbf{s}_w^{n+1, k}\right) + \mathbf{P}^{\prime}\left(\mathbf{s}_w^{n+1, k}\right)\left(\mathbf{s}_w^n - \mathbf{s}_w^{n+1, k}\right)\right] - \Delta t^n \mathbf{A}_c\left(\mathbf{s}_w^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{P}^{\prime}\left(\mathbf{s}_w^{n+1, k}\right) \mathbf{M}^{-1} \mathbf{Q}_w^{n+1} \quad (5.52)
$$

方程 (5.42) 的空间离散化为

$$
\mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \frac{\mathbf{s}_w^{n+1, k+1} - \mathbf{s}_w^n}{\Delta t^n} + \mathbf{A}_s\left(\mathbf{s}_w^{n+1, k}, \mathbf{P}_w^{n+1, k+1}\right) f_w\left(\mathbf{s}_w^{n+1, k}\right) = \mathbf{Q}_s^{n+1} \quad (5.53)
$$

离散化浓度方程的矩阵形式为

$$
\mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \left[ \mathbf{B}_m\left(\mathbf{s}_w^{n+1, k+1}\right) \frac{\mathbf{c}^{n+1, k+1}}{\Delta t^n} - \mathbf{B}_m\left(\mathbf{s}_w^n\right) \frac{\mathbf{c}^n}{\Delta t^n} \right] + \mathbf{B}_w\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right) \mathbf{c}^{n+1, k+1} - \mathbf{B}_D\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{c}^{n+1, k+1} = \mathbf{R}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}\right) + \mathbf{Q}_c^{n+1} \quad (5.54)
$$

在上式中，对角矩阵 $\mathbf{B}_m$ 可能包含一些零元素，这是由于饱和度值为零所致。为了克服这个问题并保持矩阵 $\mathbf{B}_m$ 可逆，我们可以用一些正的小值来替换零，例如 $\min\left(\mathbf{s}_{w_1}^{n+1, k+1}\right), \min\left(\mathbf{s}_w^n\right) > 0$。

此外，在项 $\mathbf{R}$ 中，$\mathbf{c}_{s 1}^{n+1, k}$ 是从前一个迭代步骤中获得的，因为在 $\mathbf{u}_w > \mathbf{u}_r$ 的情况下，它依赖于 $\mathbf{c}$ 和 $\mathbf{c}_{s 1}$ 以保持项 $\mathbf{R}$ 的线性，而在 $\mathbf{u}_w \leq \mathbf{u}_r$ 的情况下它总是线性的。

以紧凑形式，方程 (5.55) 可以重写为

$$
\mathbf{B}_t\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \mathbf{c}^{n+1, k+1} = \mathbf{Q}_{c t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \quad (5.55)
$$

其中

$$
\mathbf{B}_t\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) = \mathbf{B}_m\left(\mathbf{s}_w^{n+1, k+1}\right) + \Delta t^n \mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right)^{-1} \left[ \mathbf{B}_w\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right) - \mathbf{B}_D\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) \right] \quad (5.56)
$$

以及

$$
\mathbf{Q}_{c t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right) = \Delta t^n \mathbf{M}\left(\mathbf{c}_{s 1}^{n+1, k}, \mathbf{c}_{s 2}^{n+1, k}\right)^{-1} \left[ \mathbf{Q}_c^{n+1} - \mathbf{R}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k}, \mathbf{c}_{s 1}^{n+1, k}\right) \right] + \mathbf{B}_m\left(\mathbf{s}_w^n\right) \mathbf{c}^n \quad (5.57)
$$

此外，$\mathbf{c}_{s 1}$ 方程的 CCFD 离散化如下所示：

$$
\frac{\mathbf{c}_{s 1}^{n+1, k+1} - \mathbf{c}_{s 1}^{n}}{\Delta t^n} = \begin{cases} \mathbf{R}_1\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right), & \mathbf{u}_w^{n+1, k+1} \leq u_r \\ \mathbf{R}_1\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right) + \mathbf{R}_2\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right)\mathbf{c}_{s 1}^{n+1, k+1}, & \mathbf{u}_w^{n+1, k+1} > u_r \end{cases} \quad (5.58)
$$

其中

$$
\mathbf{R}_1\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right) = \gamma_d \left|\mathbf{u}_w\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right)\right| \mathbf{c}^{n+1, k+1}
$$

以及

$$
\mathbf{R}_2\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right) = \gamma_e \left|\mathbf{u}_w\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right) - u_r\right|
$$

方程 (5.58) 可以重写为

$$
\mathbf{c}_{s 1}^{n+1, k+1} = \begin{cases} \mathbf{R}_{1 t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}, \mathbf{c}_{s 1}^{n}\right), & \mathbf{u}_w^{n+1, k+1} \leq u_r \\ \left[\mathbf{I} + \Delta t^n \mathbf{R}_2\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right)\right]^{-1} \mathbf{R}_{1 t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}, \mathbf{c}_{s 1}^{n}\right), & \mathbf{u}_w^{n+1, k+1} > u_r \end{cases} \quad (5.59)
$$

其中

$$
\mathbf{R}_{1 t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}, \mathbf{c}_{s 1}^{n}\right) = \Delta t^n \mathbf{R}_1\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right) + \mathbf{c}_{s 1}^{n}
$$

值得注意的是，由于矩阵 $\mathbf{R}_2$ 始终为正，当 $\Delta t^n$ 足够小时，矩阵 $\mathbf{I} + \Delta t^n \mathbf{R}_2$ 是可逆的。

最后，$\mathbf{c}_{s 2}$ 离散化方程的矩阵形式为

$$
\mathbf{c}_{s 2}^{n+1, k+1} = \mathbf{R}_{3 t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}, \mathbf{c}_{s 2}^{n}\right) \quad (5.60)
$$

其中

$$
\mathbf{R}_{3 t}\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}, \mathbf{c}_{s 2}^{n}\right) = \Delta t^n \mathbf{R}_3\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right) + \mathbf{c}_{s 2}^{n}
$$

以及

$$
\mathbf{R}_3\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}, \mathbf{c}^{n+1, k+1}\right) = \gamma_{p t} \left|\mathbf{u}_w\left(\mathbf{s}_w^{n+1, k+1}, \mathbf{P}_w^{n+1, k+1}\right)\right| \mathbf{c}^{n+1, k+1}
$$

#### 5.3.3 收敛理论

本节，我们考虑迭代IMPES-IMC方法的理论收敛性分析。显然，饱和度和浓度的值自然是有界的；因此，$\| \mathbf{S}_w \| \le 1, \| \mathbf{C} \| \le C_0 \le 1, \| \mathbf{C}_{s1} \| \le C_{s1,\max} \le 1$ 且 $\| \mathbf{C}_{s2} \| \le C_{s2,\max} \le 1$。同时，渗透率值也受上下界约束。此外，所有边界条件和源项 $\mathbf{Q}_w, \mathbf{Q}_{ac}, \mathbf{Q}_s$ 以及 $\mathbf{Q}_c$ 也自然是有界的。

##### 5.3.3.1 假设

以下，我们列出关于连续性和有界性的一些假设，这些假设在研究收敛性时非常有用：

A. 矩阵形式函数 $\mathbf{A}_a, \mathbf{A}_w, \mathbf{A}_c, \mathbf{A}_s, \mathbf{B}_w, \mathbf{B}_m, \mathbf{B}_D, \mathbf{R}, \mathbf{R}_1, \mathbf{R}_3$ 和 $\mathbf{P}'$ 以及向量矩阵 $\mathbf{f}_w$ 是利普希茨连续的，即对于任意饱和度 $\mathbf{s}_w, \bar{\mathbf{s}}_w$，压力 $\mathbf{P}_w, \bar{\mathbf{P}}_w$，浓度 $\mathbf{c}, \bar{\mathbf{c}}, \mathbf{c}_{s1}, \bar{\mathbf{c}}_{s1}, \mathbf{c}_{s2}$ 和 $\bar{\mathbf{c}}_{s2}$，存在正实数 $C_a, C_w, C_c, C_s, C_p, C_f, C_{wB}, C_D, C_R, C_{R_1}, C_{R_2}, C_{R_3}, C_f$ 和 $C_{P_d}$。

- A1: $\|\mathbf{A}_a(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_a(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})\| \le C_a[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1}\| + \|\mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2}\|]$
- A2: $\|\mathbf{A}_w(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_w(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})\| \le C_w[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1}\| + \|\mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2}\|]$
- A3: $\|\mathbf{A}_c(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_c(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})\| \le C_c[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1}\| + \|\mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2}\|]$
- A4: $\|\mathbf{A}_s(\mathbf{s}_w, \mathbf{P}_w) - \mathbf{A}_s(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w)\| \le C_s[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\|]$
- A5: $\|\mathbf{B}_w(\mathbf{s}_w, \mathbf{P}_w) - \mathbf{B}_w(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w)\| \le C_{wB}[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\|]$
- A6: $\|\mathbf{B}_m(\mathbf{s}_w) - \mathbf{B}_m(\bar{\mathbf{s}}_w)\| \le C_m\|\mathbf{s}_w - \bar{\mathbf{s}}_w\|$
- A7: $\|\mathbf{B}_D(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{B}_D(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})\| \le C_D[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\| + \|\mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1}\| + \|\mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2}\|]$
- A8: $\|\mathbf{R}(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}, \mathbf{c}_{s1}) - \mathbf{R}(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}, \bar{\mathbf{c}}_{s1})\| \le C_R[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\| + \|\mathbf{c} - \bar{\mathbf{c}}\| + \|\mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1}\|]$
- A9: $\|\mathbf{R}_1(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}) - \mathbf{R}_1(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}})\| \le C_{R_1}[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\| + \|\mathbf{c} - \bar{\mathbf{c}}\|]$
- A10: $\|\mathbf{R}_2(\mathbf{s}_w, \mathbf{P}_w) - \mathbf{R}_2(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w)\| \le C_{R_2}[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\|]$
- A11: $\|\mathbf{R}_3(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}) - \mathbf{R}_3(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}})\| \le C_{R_3}[\|\mathbf{s}_w - \bar{\mathbf{s}}_w\| + \|\mathbf{P}_w - \bar{\mathbf{P}}_w\| + \|\mathbf{c} - \bar{\mathbf{c}}\|]$
- A12: $\|\mathbf{f}_w(\mathbf{s}_w) - \mathbf{f}_w(\bar{\mathbf{s}}_w)\| \le C_f\|\mathbf{s}_w - \bar{\mathbf{s}}_w\|$
- A13: $\|\mathbf{P}'(\mathbf{s}_w) - \mathbf{P}'(\bar{\mathbf{s}}_w)\| \le C_{Pd}\|\mathbf{s}_w - \bar{\mathbf{s}}_w\|$

B. 矩阵函数 $\mathbf{M}(\mathbf{c}_{s1}, \mathbf{c}_{s2})$ 对于任意 $\mathbf{c}_{s1}$ 和 $\mathbf{c}_{s2}$ 都是可逆的，且其逆有界，即 $\| \mathbf{M}(\mathbf{c}_{s1}, \mathbf{c}_{s2})^{-1} \| \le M_m$，其中 $M_m > 0$。

C. 矩阵函数 $\mathbf{A}_a(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 对于任意 $\mathbf{s}_w$ 都是可逆的，且其逆有界，即 $\| \mathbf{A}_a(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})^{-1} \| \le M_a$，其中 $M_a > 0$。

D. 对于 $\mathbf{s}_w \in [0, 1]$，毛细管压力及其导数的矩阵函数是有界的，即 $\| \mathbf{P}_c(\mathbf{s}_w) \| \le M_{pc}$，$\| \mathbf{P}'(\mathbf{s}_w) \| \le N_{pc}$ [13]。

E. 矩阵函数 $\mathbf{B}_m(\mathbf{s}_w)$ 对于任意 $\mathbf{s}_w$ 都是可逆的，且其逆有界，即 $\| \mathbf{B}_m(\mathbf{s}_w)^{-1} \| \le B_m$，其中 $B_m > 0$。

F. 由于矩阵 $\mathbf{R}_2$ 总是正定的，矩阵 $\mathbf{I} + \Delta t^n \mathbf{R}_2$ 仅在 $\Delta t^n$ 足够小时才可逆；其逆有界，即 $\| (\mathbf{I} + \Delta t^n \mathbf{R}_2)^{-1} \| \le R_m$，其中 $R_m > 0$。

##### 5.3.3.2 引理

本节，我们介绍并证明一些引理，这些引理将用于证明主要的收敛定理。在陈述这些引理之前，让我们先介绍一个更重要且著名的巴拿赫引理。

**引理 5.3.** (巴拿赫引理)
如果 $A$ 是一个方阵，且对于某个算子范数 $\| \cdot \|$ 满足 $\| A \| < 1$，则 $I - A$ 可逆。此外，$\| (I - A)^{-1} \| \le 1/(1 - \| A \|)$ 且 $(I - A)^{-1} = I + A + A^2 + \cdots + A^k + \cdots$。

**证明：**
构造伸缩级数
$$(I - A)(I + A + A^2 + \cdots + A^n) = I - A^{n+1}$$ (5.61)
因此
$$I - (I - A)(I + A + A^2 + \cdots + A^n) = A^{n+1}$$
现在根据矩阵范数的乘法性质以及 $\| A \| < 1$ 的事实，
$$\| A^{n+1} \| \le \| A \|^{n+1} \to 0, \text{ 当 } n \to \infty$$ (5.62)
由此可知，矩阵 $\lim_{k \to \infty} (I + A + A^2 + \cdots + A^n) = B$ 存在，且 $I - (I - A)B = 0$，由此可得 $B = (I - A)^{-1}$。最后，注意
$$\| I + A + A^2 + \cdots + A^k \| \le \| I \| + \| A \| + \| A \|^2 + \cdots + \| A \|^n$$
$$\leq 1 + \| A \| + \| A \|^2 + \cdots + \| A \|^n \leq \frac{1}{1 - \| A \|}.$$
现在取极限 $n \to \infty$ 即可得到所需结果。

**引理 5.4.** (有界性) 时间步 $(n+1)$ 的压力 $\mathbf{P}_w$ 和矩阵 $\mathbf{A}_s$ 都是有界的，即

$\| \mathbf{P}_w^{n+1} \| \leq M_{pw},$

$\| \mathbf{A}_s(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}) \| \leq M_s,$

其中 $M_{pw} > 0, M_s > 0$。

**证明：** 根据假设 (A1)、(A3) 和 (D)，可以写出

$\| \mathbf{P}_w^{n+1} \| \leq \| \mathbf{A}_a(\mathbf{S}_w^{n+1})^{-1} \| \left[ \| \mathbf{A}_c(\mathbf{S}_w^{n+1}) \mathbf{P}_c(\mathbf{S}_w^{n+1}) \| + \| \mathbf{Q}_{ac}^{n+1} \| \right] \leq M_a(M_c M_{pc} + \| \mathbf{Q}_{ac}^{n+1} \|)$

令 $M_{pw} \geq M_a(M_c M_{pc} + \| \mathbf{Q}_{ac}^{n+1} \|)$，我们得到式 (5.64)。此外，根据利普希茨连续性，我们得到式 (5.65)。

**引理 5.5.** (有界性)。对于任意饱和度、压力势和体积浓度，矩阵 $\mathbf{A}_w = \mathbf{A}_w(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$、$\mathbf{A}_c = \mathbf{A}_c(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$、$\mathbf{B}_m = \mathbf{B}_m(\mathbf{s}_w)$、$\mathbf{B}_w = \mathbf{B}_w(\mathbf{s}_w, \mathbf{P}_w)$、$\mathbf{B}_D = \mathbf{B}_D(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 和 $\mathbf{R} = \mathbf{R}(\mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 都是有界的，即

$\| \mathbf{A}_w \| \leq M_w$
$\| \mathbf{A}_c \| \leq M_c$
$\| \mathbf{B}_m \| \leq N_m$
$\| \mathbf{B}_w \| \leq N_w$
$\| \mathbf{B}_D \| \leq N_D$

其中 $M_w, M_c, N_m, N_w$ 和 $N_D$ 均为正实数。此外，对于任意 $\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}$ 和 $\mathbf{c}_{s2}$，如果 $\Delta t^n < 1/(M_a M_w M_c M_m N_{pc})$，则矩阵 $\mathbf{A}_t$ 可逆，且

$\| \mathbf{A}_t^{-1} \| \leq \frac{M_a}{1 - \Delta t^n M_a M_w M_c M_m N_{pc}}$

## 引理 5.5. (可逆性)
$\| \mathbf{B}_t^1 \| \leq \frac{1}{1 - \Delta t^n B_m M_m (N_w + N_D)}$

**证明：**
在假设 (A2) 成立的条件下，我们有
$\| \mathbf{A}_w(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) \| \leq \| \mathbf{A}_w(0, 0, 0) \| + \| \mathbf{A}_w(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_w(0, 0, 0) \| \leq \| \mathbf{A}_w(0, 0, 0) \| + C_w(\| \mathbf{s}_w \| + \| \mathbf{c}_{s1} \| + \| \mathbf{c}_{s2} \|) \leq \| \mathbf{A}_w(0, 0, 0) \| + C_w(1 + c_{s1,m} + c_{s2, \max}) = M_w$

类似地，容易证明 $\| \mathbf{A}_c(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) \| \leq M_c$。
在条件 $\Delta t^n < 1/(M_a M_w M_c M_m N_{pc})$ 和假设 (C) 成立的条件下，可得
$\| \mathbf{A}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_a(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) \| \| \mathbf{A}_a(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})^{-1} \| < 1,$

根据 Banach 引理，$\mathbf{A}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 是可逆的，并且满足方程 (5.68)。
利用假设 (A5) 和引理 5.4，我们有
$\| \mathbf{B}_w(\mathbf{s}_w, \mathbf{P}_w) \| \leq \| \mathbf{B}_w(0, 0) \| + \| \mathbf{B}_w(\mathbf{s}_w, \mathbf{P}_w) - \mathbf{B}_w(0, 0) \| \leq \| \mathbf{B}_w(0, 0) \| + C_{wB}(\| \mathbf{s}_w \| + \| \mathbf{P}_w \|) \leq \| \mathbf{B}_w(0, 0) \| + C_{wB}(1 + M_{pw}) = N_w$

根据 $\mathbf{B}_t(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 的定义，可以发现
$\| \mathbf{B}_t(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{B}_m(\mathbf{s}_w) \| \| \mathbf{B}_m(\mathbf{s}_w)^{-1} \| \leq \Delta t^n B_m M_m (N_w + N_D)$。

在条件 $\Delta t^n < 1/B_m M_m (N_w + N_D)$ 和假设 (E) 成立的条件下，意味着
$\| \mathbf{B}_t(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{B}_m(\mathbf{s}_w) \| \| \mathbf{B}_m(\mathbf{s}_w)^{-1} \| \leq 1$

因此，根据 Banach 引理，$\mathbf{B}_t$ 是可逆的，并且满足方程 (5.69)，证明完毕。

## 引理 5.6. (连续性)
$\mathbf{A}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 和 $\mathbf{Q}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 是 Lipschitz 连续的，即对于任意 $\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}, \bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2}$，它们满足以下条件：
$\| \mathbf{A}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_t(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2}) \| \leq (C_a + \Delta t^n C_{t1}) \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + (C_a + \Delta t^n C_{t2})[\| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \|]$

$\| \mathbf{Q}_t(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{Q}_t(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2}) \| \leq (C_{q1} + \Delta t^n C_{q2}) \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + (C_{q3} + \Delta t^n C_{q4}) [ \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ] \tag{5.76}$

其中 $C_{t1}, C_{t2}, C_{q1}, C_{q2}, C_{q3}$ 和 $C_{q4}$ 均为正实数，满足

$$C_{q1} = C_c(M_{pc} + N_{pc}) + \frac{3}{2}M_c C_{pc},$$

$$C_{q3} = C_c(M_{pc} + N_{pc}), C_{q2} \geq (C_c N_{pc} + M_c C_{pc}) M_m \| \mathbf{Q}_w^{n+1} \|,$$

且 $C_{q4} \geq C_c N_{pc} M_m \| \mathbf{Q}_w^{n+1} \|$。

**证明：**

根据 $\mathbf{A}_t$ 的定义，我们可以写出

$$\| \mathbf{A}_t - \bar{\mathbf{A}}_t \| \leq \| \mathbf{A}_a - \bar{\mathbf{A}}_a \| + \Delta t^n \| \mathbf{A}_c \mathbf{P}' \mathbf{M}^{-1} \mathbf{A}_w - \bar{\mathbf{A}}_c \bar{\mathbf{P}}' \bar{\mathbf{M}}^{-1} \bar{\mathbf{A}}_w \| \tag{5.77}$$

在连续性假设 (A2)、(A3) 和 (A13) 以及有界性假设 (B) 和 (D) 成立的条件下，结合引理 5.4。然后，我们在不等式左边加上并减去 $\bar{\mathbf{A}}_c \bar{\mathbf{P}}' \bar{\mathbf{M}}^{-1} \bar{\mathbf{A}}_w$，接着使用三角不等式。之后，我们应用连续性和有界性假设得到

$$\| \mathbf{A}_c \mathbf{P}' \mathbf{M}^{-1} \mathbf{A}_w - \bar{\mathbf{A}}_c \bar{\mathbf{P}}' \bar{\mathbf{M}}^{-1} \bar{\mathbf{A}}_w \| \leq \| \mathbf{A}_c - \bar{\mathbf{A}}_c \| \| \mathbf{P}' \mathbf{M}^{-1} \mathbf{A}_w \| + \| \bar{\mathbf{A}}_c \|$$
$$\| \mathbf{P}' \mathbf{M}^{-1} \mathbf{A}_w - \bar{\mathbf{P}}' \bar{\mathbf{M}}^{-1} \bar{\mathbf{A}}_w \| \leq M_w M_m N_{pc} C_c [$$
$$\| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ] + M_c \| \mathbf{P}' \mathbf{M}^{-1} \mathbf{A}_w - \bar{\mathbf{P}}' \bar{\mathbf{M}}^{-1} \bar{\mathbf{A}}_w \|$$
$$\leq M_w M_m N_{pc} C_c [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ] + M_c [ \| \mathbf{P}' - \bar{\mathbf{P}}' \| M_m \| \mathbf{A}_w \| + N_{pc} M_m$$
$$\| \mathbf{A}_w - \bar{\mathbf{A}}_w \| ] \leq M_{uc} M_m (N_{pc} C_c + M_c C_{pc}) [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ] + M_m M_c N_{pc}$$
$$\| \mathbf{A}_w(\mathbf{s}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2}) - \mathbf{A}_w(\bar{\mathbf{s}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2}) \| \leq (M_w M_m N_{pc} C_c + M_m M_c N_{pc} C_w) [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ] + M_w M_m M_c C_{pc} \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| \tag{5.78}$$

因此，将方程 (5.78) 代入方程 (5.77)，我们得到方程 (5.75)，其中

$$C_{t1} = M_w M_m (N_{pc} C_c + M_c C_{pc}) + M_m M_c N_{pc} C_w,$$

且

$$C_{t2} = M_w M_m N_{pc} C_c + M_m M_c N_{pc} C_w.$$

这完成了第一个不等式的证明。
根据毛细管压力函数的泰勒级数展开 [15] 和假设 (A13)，可以得到：

$$\| \mathbf{P}_c - \bar{\mathbf{P}}_c - \mathbf{P}'(\mathbf{s}_w - \bar{\mathbf{s}}_w) \| \leq \frac{1}{2} C_{pc,2} \| \mathbf{s}_w - \bar{\mathbf{s}}_w \|^2 \leq \frac{1}{2} C_{pc} \| \mathbf{s}_w - \bar{\mathbf{s}}_w \|$$
(5.79)

其中 $C_{pc,2}$ 是泰勒级数的二阶系数。因此，根据上述方程以及假设 (A3)、(A13)、(B) 和 (D)，并结合引理 5.5，可得：

$$\| \mathbf{Q}_t - \bar{\mathbf{Q}}_t \| = \left\| \mathbf{A}_c (\mathbf{P}_c + \mathbf{P}'(\mathbf{s}_w^n - \mathbf{s}_w) + \Delta t^n \mathbf{P}' \mathbf{M}^{-1} \mathbf{Q}_w^{n+1}) - \bar{\mathbf{A}}_c (\bar{\mathbf{P}}_c(\bar{\mathbf{s}}_w) + \bar{\mathbf{P}}'(\mathbf{s}_w^n - \bar{\mathbf{s}}_w) + \Delta t^n \bar{\mathbf{P}}'(\bar{\mathbf{s}}_w) \bar{\mathbf{M}}^{-1} \mathbf{Q}_w^{n+1}) \right\| \leq \| \mathbf{A}_c - \bar{\mathbf{A}}_c \| \| \mathbf{P}_c + \mathbf{P}'(\mathbf{s}_w^n - \mathbf{s}_w) + \Delta t^n \mathbf{P}' \mathbf{M}^{-1} \mathbf{Q}_w^{n+1} \| + \| \bar{\mathbf{A}}_c \| \left[ \| \mathbf{P}_c - \bar{\mathbf{P}}_c - \mathbf{P}'(\mathbf{s}_w - \bar{\mathbf{s}}_w) \| + \| \mathbf{P}' - \bar{\mathbf{P}}' \| (\| \mathbf{s}_w^n - \mathbf{s}_w \| + \Delta t^n M_m \| \mathbf{Q}_w^{n+1} \|) \right] \leq (C_{q1} + \Delta t^n C_{q2}) \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + (C_{q3} + \Delta t^n C_{q4}) [\| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \|]$$
(5.80)

$$\| \mathbf{B}_t - \bar{\mathbf{B}}_t \| \leq \| \mathbf{B}_m - \bar{\mathbf{B}}_m \| + \Delta t^n \| \mathbf{M}^{-1} \| [\| \mathbf{B}_w - \bar{\mathbf{B}}_w \| + \| \mathbf{B}_D - \bar{\mathbf{B}}_D \|]$$
(5.81)

其中 $C_{q1} = C_c(M_{pc} + N_{pc}) + \frac{3}{2} M_c C_{pc}$，$C_{q3} = C_c(M_{pc} + N_{pc})$，$C_{q2} \geq (C_c N_{pc} + M_c C_{pc}) M_m \| \mathbf{Q}_w^{n+1} \|$ 且 $C_{q4} \geq C_c N_{pc} M_m \| \mathbf{Q}_w^{n+1} \|$。

## 引理 5.7. (连续性)
给定 $\mathbf{B}_t = \mathbf{B}_t(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$，$\bar{\mathbf{B}}_t = \mathbf{B}_t(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})$，$\mathbf{R}_{1t} = \mathbf{R}_{1t}(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}, \mathbf{c}_{s1})$，$\bar{\mathbf{R}}_{1t} = \mathbf{R}_{1t}(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}, \bar{\mathbf{c}}_{s1})$，$\mathbf{R}_{3t} = \mathbf{R}_{3t}(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}, \mathbf{c}_{s2})$，$\bar{\mathbf{R}}_{3t} = \mathbf{R}_{3t}(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}, \bar{\mathbf{c}}_{s2})$，$\mathbf{Q}_{ct} = \mathbf{Q}_{ct}(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 和 $\bar{\mathbf{Q}}_{ct} = \mathbf{Q}_{ct}(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2})$ 为矩阵 $\mathbf{B}_t$, $\mathbf{R}_{1t}$, $\mathbf{R}_{3t}$ 和 $\mathbf{Q}_{ct}$ 是利普希茨连续的，即，对于任意饱和度 $\mathbf{s}_w, \bar{\mathbf{s}}_w$、压力 $\mathbf{P}_w, \bar{\mathbf{P}}_w$ 和浓度 $\mathbf{c}, \bar{\mathbf{c}}, \mathbf{c}_{s1}, \bar{\mathbf{c}}_{s1}, \mathbf{c}_{s2}, \bar{\mathbf{c}}_{s2}$，我们有

$\| \mathbf{B}_t - \bar{\mathbf{B}}_t \| \leq [C_m + \Delta t^n M_m(C_{wB} + C_D)] \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \Delta t^n M_m(C_{wB} + C_D) \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \Delta t^n M_m C_D [ \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ],$

(5.82)

$\| \mathbf{R}_{1t} - \bar{\mathbf{R}}_{1t} \| \leq \Delta t^n C_{R_1} [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \| \mathbf{c} - \bar{\mathbf{c}} \| ]$

(5.83)

$\| \mathbf{R}_{3t} - \bar{\mathbf{R}}_{3t} \| \leq \Delta t^n C_{R_3} [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \| \mathbf{c} - \bar{\mathbf{c}} \| ]$

(5.84)

$\| \mathbf{Q}_{ct} - \bar{\mathbf{Q}}_{ct} \| \leq \Delta t^n M_m C_R [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \| \mathbf{c} - \bar{\mathbf{c}} \| + \| \mathbf{c}_{s1} - \bar{\mathbf{c}}_{s1} \| ]$

(5.85)

证明：
根据 $\mathbf{B}_t(\mathbf{s}_w, \mathbf{P}_w, \mathbf{c}_{s1}, \mathbf{c}_{s2})$ 的定义，我们有

$\| \mathbf{B}_t - \bar{\mathbf{B}}_t \| \leq \| \mathbf{B}_m - \bar{\mathbf{B}}_m \| + \Delta t^n \| \mathbf{M}^{-1} \| [ \| \mathbf{B}_w - \bar{\mathbf{B}}_w \| + \| \mathbf{B}_D - \bar{\mathbf{B}}_D(\bar{\mathbf{s}}_w, \bar{\mathbf{P}}_w, \bar{\mathbf{c}}_{s1}, \bar{\mathbf{c}}_{s2}) \| ]$

(5.86)

然后，在假设 (A5)–(A7) 成立的条件下，可以得到不等式 (5.82)。因此，矩阵 $\mathbf{B}_t$ 是利普希茨连续的。现在，在假设 (A8) 成立的条件下，可以写出

$\| \mathbf{R}_{1t} - \bar{\mathbf{R}}_{1t} \| \leq \Delta t^n \| \mathbf{R}_1 - \bar{\mathbf{R}}_1 \| \leq \Delta t^n C_{R_1} [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \| \mathbf{c} - \bar{\mathbf{c}} \| ],$

这证明了式 (5.83)。类似地，可以证明式 (5.84)。

最后，在假设 (A8) 成立的条件下，

$\| \mathbf{Q}_{ct} - \bar{\mathbf{Q}}_{ct} \| \leq \Delta t^n \| \mathbf{R} - \bar{\mathbf{R}} \| \leq \Delta t^n M_m C_R [ \| \mathbf{s}_w - \bar{\mathbf{s}}_w \| + \| \mathbf{P}_w - \bar{\mathbf{P}}_w \| + \| \mathbf{c} - \bar{\mathbf{c}} \| + \| \mathbf{c}_{s2} - \bar{\mathbf{c}}_{s2} \| ]$

这证明了式 (5.85)，并完成了证明。

基于以上四个引理，我们证明以下收敛定理。

##### 5.3.3.3 定理

**定理 5.2.** 假设饱和度、压力和浓度的控制偏微分方程满足假设 (A–F)。假设对于任意时间步 $n+1, n \geq 0$，$\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}$ 和 $\mathbf{c}_{s2}^{n+1}$ 存在解。如果选择前一时间步的解作为初始近似，即 $\mathbf{s}_w^n = \mathbf{s}_w^{n+1,0}, \mathbf{c}^n = \mathbf{c}^{n+1,0}, \mathbf{c}_{s1}^n = \mathbf{c}_{s1}^{n+1,0}$ 和 $\mathbf{c}_{s2}^n = \mathbf{c}_{s2}^{n+1,0}$ 作为精确解 $\mathbf{s}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}$ 和 $\mathbf{c}_{s2}^{n+1}$ 的初始近似，那么，对于合适的时间步长 $\Delta t^n$，由所提方法生成的序列 $\{\mathbf{s}_w^{n+1,k}, \mathbf{P}_w^{n+1,k}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\}$ 收敛到序列 $\{\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\}$。

**证明：**

我们使用数学归纳法来证明该定理。

首先，让我们考虑精确解 $\mathbf{s}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}$ 和 $\mathbf{c}_{s2}^{n+1}$ 的初始近似 $\mathbf{s}_w^{n+1,0}, \mathbf{c}^{n+1,0}, \mathbf{c}_{s1}^{n+1,0}$ 和 $\mathbf{c}_{s2}^{n+1,0}$ 分别作为前一时间步的解 $\mathbf{s}_w^n, \mathbf{P}_w^n, \mathbf{c}^n, \mathbf{c}_{s1}^n$ 和 $\mathbf{c}_{s2}^n$。

其次，由于饱和度值位于区间 $[0, 1]$ 内，浓度值位于区间 $[0, c_0]$ 内，$\mathbf{c}_{s1}$ 值位于区间 $[0, c_{s1,\max} < c_0]$ 内，$\mathbf{c}_{s2}$ 值位于区间 $[0, c_{s2,\max} < c_0]$ 内，我们有

$$\| \mathbf{s}_w^{n+1,0} - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^{n+1,0} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,0} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,0} - \mathbf{c}_{s2}^{n+1} \| = \| \mathbf{s}_w^n - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^n - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^n - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \|$$

(5.87)

接下来，对于 $k \geq 0$，我们需要证明

$$\| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma^k \left[ \| \mathbf{s}_w^n - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^n - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^n - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \right]$$

(5.88)

$k = 0$ 的情况由初始近似的选择式 (5.87) 所保证。我们假设式 (5.88) 对 $k \geq 0$ 成立，并将证明 $k + 1$ 的情况。

利用假设 (A4, A12) 和引理 5.4，我们可以将式 (5.55) 写为：

$$\| \mathbf{S}_w^{n+1,k+1} - \mathbf{S}_w^{n+1} \| \leq \Delta t^n M_m \| \mathbf{A}_s(\mathbf{S}_w^{n+1}, \mathbf{P}_w^{n+1}) \mathbf{f}_w(\mathbf{S}_w^{n+1}) - \mathbf{A}_s(\mathbf{S}_w^{n+1,k}, \mathbf{P}_w^{n+1,k+1}) \mathbf{f}_w(\mathbf{S}_w^{n+1,k}) \|$$

$\leq \Delta t^n M_m \left[ \| \mathbf{A}_s(\mathbf{S}_w^{n+1}, \mathbf{P}_w^{n+1}) \| \| \mathbf{f}_w(\mathbf{S}_w^{n+1}) - \mathbf{f}_w(\mathbf{S}_w^{n+1,k}) \| + \right.$
$\left. \| \mathbf{A}_s(\mathbf{S}_w^{n+1}, \mathbf{P}_w^{n+1}) - \mathbf{A}_s(\mathbf{S}_w^{n+1,k}, \mathbf{P}_w^{n+1,k+1}) \| \| \mathbf{f}_w(\mathbf{S}_w^{n+1,k}) \| \right]$
$\leq \Delta t^n M_m \left[ (M_s C_f + C_s) \right.$
$\left. \| \mathbf{S}_w^{n+1,k} - \mathbf{S}_w^{n+1} \| + C_s \| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \| \right] = C_{s_{w1}}$
$\| \mathbf{S}_w^{n+1,k} - \mathbf{S}_w^{n+1} \| + C_{s_{w2}} \| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \| \quad (5.89)$

其中
$$C_{s_{w1}} = \Delta t^n M_m (M_s C_f + C_s)$$
且
$$C_{s_{w2}} = \Delta t^n M_m C_s$$

在上述不等式中，我们使用了 $\| \mathbf{f}_w(\mathbf{S}_w) \| < 1$，因为 $\mathbf{f}_w$ 是自然有界的。

显然，精确饱和度 $\mathbf{s}_w^{n+1}$ 和压力 $\mathbf{P}_w^{n+1}$ 满足
$$\mathbf{A}_t(\mathbf{S}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \mathbf{P}_w^{n+1} = \mathbf{Q}_t(\mathbf{S}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \quad (5.90)$$

从式 (5.52) 中减去式 (5.90)，我们得到
$$\mathbf{A}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}) \mathbf{P}_w^{n+1,k+1} - \mathbf{A}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \mathbf{P}_w^{n+1}$$
$$= \mathbf{Q}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}) - \mathbf{Q}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \quad (5.91)$$

这等价于
$$\mathbf{A}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k})(\mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1}) = (\mathbf{A}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1})$$
$$-\mathbf{A}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k})) \mathbf{P}_w^{n+1} + \mathbf{Q}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}) - \mathbf{Q}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \quad (5.92)$$

利用引理 5.4、5.5 和 5.6，可以得到
$$\| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \| \leq \| \mathbf{A}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k})^{-1} \|$$
$$\left[ \| \mathbf{A}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) - \mathbf{A}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}) \| \| \mathbf{P}_w^{n+1} \| \right.$$
$$\left. + \| \mathbf{Q}_t(\mathbf{s}_w^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}) - \mathbf{Q}_t(\mathbf{s}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}) \| \right]$$
$$\leq C_{P_1} \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + C_{P_2} \left[ \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \right] \quad (5.93)$$其中

$$C_{P_1} = \frac{M_a[M_{pw}C_a + C_{q1} + \Delta t^n(M_{pw}C_{t1} + C_{q2})]}{1 - \Delta t^n M_a M_w M_c M_m N_{pc}}$$

以及

$$C_{P_2} = \frac{M_a[C_a + C_{q3} + \Delta t^n(C_{t2} + C_{q4})]}{1 - \Delta t^n M_a M_w M_c M_m N_{pc}}$$

另一方面，饱和度 $\mathbf{s}_w^{n+1}$、压力 $\mathbf{P}_w^{n+1}$ 以及浓度 $\mathbf{c}^{n+1}$、$\mathbf{c}_{s1}^{n+1}$ 和 $\mathbf{c}_{s2}^{n+1}$ 的精确解满足关系式

$$\mathbf{B}_t(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1})\mathbf{c}^{n+1} = \mathbf{Q}_{ct}(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1})$$

(5.94)

将式 (5.94) 从式 (5.57) 中减去，可得

$$\mathbf{B}_t\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)\mathbf{c}^{n+1,k+1} - \mathbf{B}_t\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right)\mathbf{c}^{n+1}$$
$$= \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)$$
$$- \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right)$$

(5.95)

上式可改写为以下形式：

$$\mathbf{B}_t\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)\left[\mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1}\right] =$$
$$\left[\mathbf{B}_t\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right) - \mathbf{B}_t\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)\right]\mathbf{c}^{n+1}$$
$$+ \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)$$
$$- \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right)$$

(5.96)

在假设 (A) 和引理 5.4 与 5.6 成立的条件下，我们有

$$\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| \leq \| \mathbf{B}_t\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right)^{-1} \|$$
$$\left[ \| \mathbf{B}_t\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right) - \mathbf{B}_t\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right) \| \right.$$ $$\left. + \| \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}^{n+1,k}, \mathbf{c}_{s1}^{n+1,k}, \mathbf{c}_{s2}^{n+1,k}\right) - \mathbf{Q}_{ct}\left(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^{n+1}, \mathbf{c}_{s2}^{n+1}\right) \| \right]$$
$$\leq C_{sB} \| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| + C_{pB} \| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \|$$
$$+ C_{cB} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{cB_1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \|$$
$$+ C_{cB_2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \|$$

其中

$$C_{sB} = \frac{C_m + \Delta t^n M_m (C_{wB} + C_D + C_R)}{1 - \Delta t^n B_m M_m (N_w + N_D)}$$
$$C_{pB} = \frac{\Delta t^n M_m (C_{wB} + C_D + C_R)}{1 - \Delta t^n B_m M_m (N_w + N_D)}$$
$$C_{cB} = \frac{\Delta t^n M_m C_R}{1 - \Delta t^n B_m M_m (N_w + N_D)}$$
$$C_{cB_1} = \frac{\Delta t^n M_m (C_D + C_R)}{1 - \Delta t^n B_m M_m (N_w + N_D)}$$
$$C_{cB_2} = \frac{\Delta t^n M_m C_D}{1 - \Delta t^n B_m M_m (N_w + N_D)}$$

体积浓度 $\mathbf{c}_{s1}^{n+1}$ 的精确解可能满足：

$$\mathbf{c}_{s1}^{n+1} = \begin{cases} \mathbf{R}_{1t}(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n), & \mathbf{u}_w^{n+1} \le u_r \\ [\mathbf{I} + \Delta t^n \mathbf{R}_2(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1})]^{-1} \mathbf{R}_{1t}(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n), & \mathbf{u}_w^{n+1} > u_r \end{cases}$$
(5.98)

将式 (5.98) 从式 (5.59) 中减去，并利用引理 5.7，可得

$$\| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| \le R_m \| \mathbf{R}_{1t}(\mathbf{s}_w^{n+1,k+1}, \mathbf{P}_w^{n+1,k+1}, \mathbf{c}^{n+1,k+1}, \mathbf{c}_{s1}^n) - \mathbf{R}_{1t}(\mathbf{s}_w^{n+1}, \mathbf{P}_w^{n+1}, \mathbf{c}^{n+1}, \mathbf{c}_{s1}^n) \|$$
$$\le R_m \Delta t^n C_{R_3} [\| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| + \| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \| + \| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \|]$$
(5.99)

注意，对于条件 $(\mathbf{u}_w^{n+1,k+1} \le u_r)$，$R_m = 1$。这证明了 $\mathbf{c}_{s1}^{n+1,k+1}$ 收敛于 $\mathbf{c}_{s1}^{n+1}$。类似地，我们可以基于不等式证明 $\mathbf{c}_{s2}^{n+1,k+1}$ 收敛于 $\mathbf{c}_{s2}^{n+1}$：

$$\| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \le \Delta t^n C_{R_3} [\| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| + \| \mathbf{P}_w^{n+1,k+1} - \mathbf{P}_w^{n+1} \| + \| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \|]$$
(5.100)

现在，让我们简化上述不等式 (5.89)、(5.97)、(5.99) 和 (5.100)。首先，将 (5.93) 代入 (5.89)，我们有

$$\| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| \le C_{sw3} \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + C_{sw4} (\| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \|)$$
(5.101)

其中 $C_{sw3} = C_{sw1} + C_{sw2}C_{\Phi_1}$ 且 $C_{sw4} = C_{sw2}C_{\Phi_2}$。

此外，如果我们将式 (5.93) 和 (5.101) 代入式 (5.53)，我们得到

$$\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| \leq C_{csw} \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + C_{cB} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| \frac{\| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \|}{\| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \|} + C_{cs1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{cs2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \quad (5.102)$$

其中

$$C_{csw} = C_{sB}C_{sw3} + C_{pB}C_{\Phi_1}$$
$$C_{cs1} = C_{sB}C_{sw4} + C_{pB}C_{\Phi_2} + C_{cB_1}$$
$$C_{cs2} = C_{sB}C_{sw4} + C_{pB}C_{\Phi_2} + C_{cB_2}$$

类似地，将式 (5.93)、(5.101) 和 (5.102) 代入式 (5.99)，我们得到

$$\| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| \leq$$
$$C_{s1,sw} \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + C_{s1,c} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{s1,s1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{s1,s2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \quad (5.103)$$

其中

$$C_{s1,sw} = R_m \Delta t^n C_{R_1} (C_{sw3} + C_{\Phi_1} + C_{cS})$$
$$C_{s1,c} = R_m \Delta t^n C_{R_1} C_{cB}$$
$$C_{s1,s1} = R_m \Delta t^n C_{R_1} (C_{sw} + C_{\Phi_2} + C_{cs1})$$
$$C_{s1,s2} = R_m \Delta t^n C_{R_1} (C_{sw4} + C_{\Phi_2} + C_{cs2})$$

最后，将式 (5.93)、(5.101) 和 (5.102) 代入式 (5.100)，我们有

$$\| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq$$
$$C_{s2,sw} \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + C_{s2,c} \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + C_{s2,s1} \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + C_{s2,s2} \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \quad (5.104)$$

其中

$$C_{s2,sw} = \Delta t^n C_{R_3} (C_{sw3} + C_{\Phi_1} + C_{cs})$$
$$C_{s2,c} = \Delta t^n C_{R_3} C_{cB}$$
$$C_{s2,s1} = \Delta t^n C_{R_3} (C_{sw4} + C_{\Phi_2} + C_{cs1})$$
$$C_{s2,s2} = \Delta t^n C_{R_3} (C_{sw4} + C_{\Phi_2} + C_{cs2})$$

如果我们对上述四个不等式 (5.101)、(5.102)、(5.103) 和 (5.104) 求和，我们得到

$$\| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma_1 \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + \gamma_2 \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + \gamma_3 \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \gamma_4 \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma \left[ \| \mathbf{s}_w^{n+1,k} - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^{n+1,k} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k} - \mathbf{c}_{s2}^{n+1} \| \right]$$

其中

$$\begin{aligned} \gamma_1 &= C_{sw3} + C_{csw} + C_{s1,sw} + C_{s2,sw} \\ \gamma_2 &= C_{cB} + C_{s1,c} + C_{s2,c} \\ \gamma_3 &= C_{sw4} + C_{cs1} + C_{s1,s1} + C_{s2,s1} \\ \gamma_4 &= C_{sw4} + C_{cs2} + C_{s1,s2} + C_{s2,s2} \\ \gamma &= \gamma_1 + \gamma_2 + \gamma_3 + \gamma_4 \end{aligned}$$

因为我们假设第 $k$ 种情况成立，我们进一步得到：

$$\| \mathbf{s}_w^{n+1,k+1} - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^{n+1,k+1} - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^{n+1,k+1} - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^{n+1,k+1} - \mathbf{c}_{s2}^{n+1} \| \leq \gamma^{k+1} \left[ \| \mathbf{s}_w^n - \mathbf{s}_w^{n+1} \| + \| \mathbf{c}^n - \mathbf{c}^{n+1} \| + \| \mathbf{c}_{s1}^n - \mathbf{c}_{s1}^{n+1} \| + \| \mathbf{c}_{s2}^n - \mathbf{c}_{s2}^{n+1} \| \right]$$

(5.106)

因此，通过数学归纳法，我们证明了不等式 (5.88) 的正确性。因此，对于小的 $\Delta t^n$，由 $\gamma < 1$ 可知，当 $k \to \infty$ 时，序列 $\mathbf{s}_w^{n+1,k}$ 收敛于 $\mathbf{s}_w^{n+1}$，序列 $\mathbf{c}^{n+1,k}$ 收敛于 $\mathbf{c}^{n+1}$，序列 $\mathbf{c}_{s1}^{n+1,k}$ 收敛于 $\mathbf{c}_{s1}^{n+1}$，序列 $\mathbf{c}_{s2}^{n+1,k}$ 收敛于 $\mathbf{c}_{s2}^{n+1}$，这完成了定理的证明。

### 5.4 数值算例

本节给出一个数值算例，以研究上述理论的性能。一个具有大范围变化的非均质渗透率的实际油藏（图 5.1）。区域尺寸为 $120 \times 50$，即被划分为 6000 个均匀矩形。注入率为 0.1 PVI（孔隙体积注入）并持续至0.5 PV。时间步长取为0.025，最大迭代次数取为2000。考虑以下毛管压力公式[16]：

$$p_c = -B_c \ln S, S = \frac{s_w - S_{wr}}{1 - S_{or} - S_{or}}, 0 \le S \le 1$$

其中$B_c$为毛管压力参数，$S_{wr}$为束缚水饱和度，$S_{or}$为水驱后残余油饱和度。同时，相对渗透率由下式给出：

$$k_{rw} = k_{rw}^0 S^2, k_m = k_{rn}^0 (1 - S)^2, k_{rw}^0 = k_{rw}(S = 1), k_{rw}^0 = k_{rw}(S = 1).$$

计算中使用以下参数值：$\gamma_d = 16m^{-1}, \gamma_{pt} = 1.28m^{-1}, \gamma_e = 30m^{-1}, \gamma_d = 16m^{-1}, \mathbf{u}_r = 4.6 \times 10^{-6} \text{ m/s}, D = 5.6 \times 10^{-8} \text{ m}^2/\text{s}, S_{wr} = S_{or} = 0.001, \varphi_0 = 0.3, k_f = 0.6, \gamma_f = 0.01, \mu_w = 1 \text{ cP}, \mu_n = 1 = 0.45 \text{ cP}, (\text{cP} = 1.0 \times 10^{-3} \text{ Pa.s}), k_{rw0} = k_{ro0} = 1 \text{ and } B_c = 50 \text{ bar}.$

初始条件为$s_w = 0.0001, c = c_{s1} = c_{s2} = 0$。我们使用左边界上的注入速率（PVI）来计算法向速度，即$\mathbf{u}_t = \varphi_0 L_x(\text{PVI})$，其中$L_x$为左侧长度。饱和度、浓度以及沉积/捕获的左边界条件由下式给出：

$$s_w = 0.99, c_0 = 0.1, c_{s1} = c_{s2} = 0$$

以及

$$s_w = 0.001; c_0 = c_{s1} = c_{s2} = 0$$

在其他边界上。右边界上的压力为零，即$p_w = 0$，且无流动边界条件为$\mathbf{u}_t \cdot \mathbf{n} = 0$。

针对不同的迭代次数（NI）和时间步数（NTS）值，提供了饱和度和浓度的误差估计。表5.1显示，随着时间步数、迭代次数和网格尺寸的增加，误差减小。注意，$s_{w,r}^{n+1}, c_r^{n+1}$和$c_{s1,r}^{n+1}$是精确的参考解。

## 154 第5章 迭代格式与收敛性分析

![](img/444e047ba63515eb7c795eb20afb397b_29_0.png)

![](img/444e047ba63515eb7c795eb20afb397b_29_1.png)

![](img/444e047ba63515eb7c795eb20afb397b_29_2.png)

![](img/444e047ba63515eb7c795eb20afb397b_30_0.png)

图5.1 注入速率 = 0.1 PVI 且 φ₀ = 0.3 时，饱和度、压力、纳米颗粒浓度、沉积纳米颗粒浓度和孔隙度的变化。

## 表5.1 不同NI、NTS和MS值的误差估计。

| NTS | NI | MS | $\| s_w^{n+1,k+1} - s_{w,r}^{n+1} \|$ | $\| c^{n+1,k+1} - c_r^{n+1} \|$ | $\| c_{s1}^{n+1,k+1} - c_{s1,r}^{n+1} \|$ |
|---|---|---|---|---|---|
| 100 | 1 | 20 × 15 | 0.0166 | 0.0068 | 9.9085 × 10⁻⁵ |
| | | 80 × 60 | 0.0052 | 0.0013 | 1.0967 × 10⁻⁵ |
| 100 | 10 | 20 × 15 | 0.0165 | 0.0068 | 9.903 × 10⁻⁵ |
| | | 80 × 60 | 0.0051 | 0.0013 | 5.1131 × 10⁻⁵ |
| 100 | 30 | 20 × 15 | 0.0137 | 0.0065 | 1.8827 × 10⁻⁵ |
| | | 80 × 60 | 0.0017 | 0.0012 | 7.7339 × 10⁻⁵ |
| 500 | 1 | 20 × 15 | 0.0149 | 0.0065 | 1.8701 × 10⁻⁵ |
| | | 80 × 60 | 0.0032 | 0.0012 | 7.6406 × 10⁻⁷ |
| 200 | 1 | 20 × 15 | 0.0151 | 0.0065 | 1.8366 × 10⁻⁵ |
| | | 80 × 60 | 0.0034 | 0.0012 | 7.6231 × 10⁻⁷ |

### 5.5 MATLAB代码

在此MATLAB代码中，使用了[第3章](https://example.com)中介绍的MATLAB函数‘Advection’和‘Diffusion’来计算离散化方程中出现的大部分项。此处列出了迭代隐式压力显式饱和度-隐式浓度（IMPES-IMC）格式的完整程序。

```
function Iter_Nano_Scheme
```

#### 离散化参数：

```
nx = 30;  ny = 20;
nTSteps = 1000;

injection = 0.1;
Lx = 0.3;   Ly = 0.2;
tFinal = 1.5/injection;
subNT =1; sf = 1;
NIT = 1000; %NIT respresents the max number of nonlinear iterations
ht = tFinal / (subNT*nTSteps);
xs = Lx*(0:nx)'/nx;
ys = Ly*(0:ny)'/ny;
hxs = xs(2:end) - xs(1:end-1);
hys = ys(2:end) - ys(1:end-1);
```

#### 物理参数：

```
D = 5.6e-8;    % diffusion coefficient
Ucrit  = 4.6e-6;
gamad  = 16;
gamapt = 1.28;
gamae  = 30;
y2s = 365*24*60*60; % year to second
bar = 1.0; %bar to Pa
md = 9.86923*10^(-12);%md to m^2
cp = 1.0; %cP to Pa.s
poroval = 0.3;
serr = 10^(-4);
BcMax = 50.0*bar; %unit of Bc is bar
BcMin = 5.0*bar;
visw = 0.2*cp;%visW/visN
visn = 0.75*cp;
permType = 2;
Srw = 0;
Srn = -serr;
Swbdry = 1.0;
Seb = (Swbdry-Srw)/( 1-Srw-Srn );
krwb = ( Seb.^permType ) / visw;
krnb = ((1 - Seb).^permType) / visn;
lagtb = krwb + krnb;
krwEdges = krwb./lagtb;
```

#### 初始条件：

```
swInit =  1.0 * serr * ones(nx, ny);
cs1Init = 0.0 * ones(nx, ny);
cs2Init = 0.0 * ones(nx, ny);
```

#### 边界条件：

```
krwBdryW = krwEdges * ones(ny, 1);
krwBdryE = 0.0 * ones(ny, 1);
krwBdryS = 0.0 * ones(nx, 1);
krwBdryN = 0.0 * ones(nx, 1);
vpwBdryW = ( injection*Lx*poroval ) * ones(ny, 1);
vpwBdryE = 0.0 * ones(ny, 1);
vpwBdryS = 0.0 * ones(nx, 1);
vpwBdryN = 0.0 * ones(nx, 1);
pwBdryW = 0.0 * ones(ny, 1);
pwBdryE = 0.0 * ones(ny, 1); %outside pres
pwBdryS = 0.0 * ones(nx, 1);
pwBdryN = 0.0 * ones(nx, 1);
vpcBdryW = 0.0 * ones(ny, 1);
vpcBdryE = 0.0 * ones(ny, 1);
vpcBdryS = 0.0 * ones(nx, 1);
vpcBdryN = 0.0 * ones(nx, 1);
pcBdryW = 0.0 * ones(ny, 1);
pcBdryS = 0.0 * ones(nx, 1);
pcBdryN = 0.0 * ones(nx, 1);
vpsBdryW = 0.0 * ones(ny, 1);
vpsBdryE = 0.0 * ones(ny, 1);
vpsBdryS = 0.0 * ones(nx, 1);
vpsBdryN = 0.0 * ones(nx, 1);
psBdryW = 0.0 * ones(ny, 1);
psBdryE = 0.0 * ones(ny, 1);
psBdryS = 0.0 * ones(nx, 1);
psBdryN = 0.0 * ones(nx, 1);
cBdryW = 0.1 * ones(ny, 1);
cBdryE = 0.0 * ones(ny, 1);
cBdryS = 0.0 * ones(nx, 1);
cBdryN = 0.0 * ones(nx, 1);
cInit  = 0.0 * ones(nx, ny);
```

#### 输运参数：

```
poro0 = poroval * ones(nx, ny);
permXX0 = 1.0 * md * ones(nx, ny);
cxs = 0.5*(xs(2:end) + xs(1:end-1));
cys = 0.5*(ys(2:end) + ys(1:end-1));
xIsLowPerm = find( (cxs>.07)&(cxs<.08) );
yIsLowPerm = find( (cys>.05)&(cys<.15) );
permXX0(xIsLowPerm,yIsLowPerm) = 1.0 * md;
permYY0 = permXX0;
pcBdryE = - (log(serr)) .* BCFun(permXX0(nx,:)./md)';

cInit = 0.0 * ones(nx, ny);
option.timeSteps_exportTec = 1:nTSteps;  % export tecplot output files at all time steps
Srw = Srw * ones(nx, ny);
Srn = Srn * ones(nx, ny);
```

#### 计算：

```
Sw = swInit; % initialize Sw
concp = cInit; % initialize Sw
cs1 = cs1Init; % initialize Sw

cs2 = cs2Init; % initialize Sw
disp(['soln  starts at ', datestr(now)]);
totalNonIt = 0;

for  iT = 1:nTSteps

    Swp = reshape(Sw,[nx,ny]); %Swp represents Sw at previous time step

    errSwi = 1;

    for nonIter = 1:NIT
```

#### 更新孔隙度和渗透率：

```
gamafi = 0.001; kf = 0.5;
poro  = poro0 - (cs1 + cs2);
coeff = 1.0 - gamafi * cs2;
coef = (kf*(1.0 - coeff) + coeff.*poro./poro0).^3;

permXX = permXX0 .* coef;
permYY = permYY0 .* coef;
Sw = reshape(Sw,[nx,ny]);
Se = ( Sw - Srw )./( ones(size(Sw))-Srw - Srn );
krew = ( Se.^permType ) ./ visw;
krn = ( (ones(size(Sw)) - Se).^permType ) ./ visn;
lagt = krew + krn;
krt = krew./lagt;
%pw permeabilities
pwpermXX = permXX .* lagt;
pwpermYY = permYY .* lagt;

%pc permeabilities
pcpermXX = permXX .* krn;
pcpermYY = permYY .* krn;
%ps permeabilities for original water flow equation
pspermXX = permXX .* krew;
pspermYY = permYY .* krew;
```

#### 计算毛管压力：

```
cap = - (log(Se)) .* BCFun(permXX./md);
errcap = - sf*BCFun(permXX./md)./Se;  %errcap represents d(pc)/d(Sw)
err2cap = BCFun(permXX./md)./(Se.^2); %errcap represents d^2(pc)/d(Sw)^2
cap = cap + errcap.*(Swp-Sw);
errcap = errcap(:);
derrcap = diag( sparse(ht * errcap(:)) );
cap = cap(:);
```

#### 计算矩阵A和b：

```
[psmatM, psmatA, psrhs, pres, velX, velY,para] = Diffusion(poro,
pspermXX, pspermYY, psBdryW, psBdryE, psBdryS, psBdryN, vpsBdryW, vpsBdryE,
vpsBdryS, vpsBdryN, cInit, xs, ys, tFinal, 1, option);

fmatA = psmatA;
fmatM = psmatM;
frhs = psrhs;
psmatA = psmatM\derrcap*psmatA;

%compute the matrix A and b for pc
[pcmatM, pcmatA, pcrhs, pres, velX, velY,para] = Diffusion(poro,
pcpermXX, pcpermYY, pcBdryW, pcBdryE, pcBdryS, pcBdryN, vpcBdryW, vpcBdryE,
vpcBdryS, vpcBdryN, cInit, xs, ys, tFinal);

%compute the matrix A and b for pw
[pwmatM, pwmatA, pwrhs, pres, velX, velY,para] = Diffusion(poro,
pwpermXX, pwpermYY, pwBdryW, pwBdryE, pwBdryS, pwBdryN, vpwBdryW, vpwBdryE,
vpwBdryS, vpwBdryN, cInit, xs, ys, tFinal);

%compute pw
totalA = pwmatA-pcmatA*psmatA;
presW = totalA \ ( pwrhs + pcrhs - pcmatA * cap);
```

## 第五章 迭代格式与收敛性分析

#### 通量：

```
fluxX = para.difxxBar(:).*( (para.adjW - para.adjE)*presW +
para.adjbW*para.cBdryW - para.adjbE*para.cBdryE )+
para.adjbW*(para.vBdryW.*para.hys) + para.adjbE*(para.vBdryE.*para.hys);
fluxX = reshape(fluxX, [nx+1, ny]);
fluxX = fluxX ./ (ones(nx+1,1) * para.hys');  % 转换回单位面积通量
fluxY = para.difyyBar(:).*( (para.adjS - para.adjN)*presW +
para.adjbS*para.cBdryS - para.adjbN*para.cBdryN )+
para.adjbS*(para.vBdryS.*para.hxs) + para.adjbN*(para.vBdryN.*para.hxs);
fluxY = reshape(fluxY, [nx, ny+1]);
fluxY = fluxY ./ (para.hxs * ones(1, ny+1));  % 转换回单位面积通量

[matM, matA, rhs, conccc] = Advection(poro, fluxX, fluxY, krwBdryW,
krwBdryE, krwBdryS, krwBdryN, cInit, xs, ys, tFinal);

for seT=1:subNT
    if(seT>1)
        Se = ( Sw - Srw(:) )./( ones(size(Sw))-Srw(:) - Srn(:) );
        krw = ( Se.^permType ) ./ visw;
        krn = ( (ones(size(Sw)) - Se).^permType ) ./ visn;
        lagt = krw + krn;
        krt = krw./lagt;
    end

    Swi = Sw(:); %Swi 表示第 i 次迭代步的 Sw
    Sw = Swp(:) + matM\( ht*(rhs - matA * krt(:)) );

    Swip = Sw;

        errSw = norm(Swip-Swi);
        alp = 0.2*errSwi/errSw;
        if(alp>0.9)
            alp = 0.9;
        end
        if(alp<0.1)
            alp = 0.1;
        end
        Swip = (1-alp)*Swi + alp*Sw;
        Sw = Swip;
        errSwi = norm(Sw-Swi);
        errSwi = errSw;
    end

% 非线性迭代的停止条件
if(norm(Sw-Swi)<serr) break; end
```

#### 纳米颗粒矩阵：

```
[matM, matBw, rhsBw, conccc] = Advection(poro, fluxX, fluxY, cBdryW, cBdryE,
cBdryS, cBdryN, cInit, xs, ys, tFinal);

Sww=reshape(Sw,nx,ny);

difXX = D * poro.*Sww;
difYY = difXX;

[matM, matBD, rhsBD, conccc, fluxXr, fluxYr,para] = Diffusion(poro, difXX,
difYY, cBdryW, cBdryE, cBdryS, cBdryN, vBdryW, vBdryE, vBdryS, vBdryN, cInit,
xs, ys, tFinal);

Uwx = (fluxX(1:end-1,:) + fluxX(2:end,:))/2;
Uwy = (fluxY(:,1:end-1) + fluxY(:,2:end))/2;
normUw = sqrt(Uwx.^2 + Uwy.^2);
normUw = normUw.*(hxs * hys');
%==================================================
if normUw<=Ucrit
    matR = (gamad + gamapt) * normUw;

else
    matR = (gamad + gamapt) * normUw - gamae * cs1 .* normUw;

end

    matR = matR(:).*concp(:);
poroBar = poro .* (hxs * hys');
matB = diag( sparse((poroBar(:).*Sw(:))) );
matBp = diag( sparse((poroBar(:).*Swp(:))) );
matBt = speye(nx*ny, nx*ny) + matB\ (ht * (matBw + matBD));% - matR));
QQQQ = matB\ (matBp *concp(:));
matQct =  matB\ (ht *(rhsBw + rhsBD - matR)) + QQQQ;
```

#### 计算浓度：

```
concp = matBt\ matQct;
concc = diag(sparse(concp));
normUw = diag(sparse(normUw(:)));

matR1 = gamad * normUw * concc;
matR2 = -gamae * normUw * concc;
matR3 = gamapt * normUw * concc;
Rmm = speye(nx*ny, nx*ny) - ht * matR2;

matR1t = ht * matR1 + diag(sparse(cs1(:)));

matR2t = Rmm\ matR1t;

matR3t = ht * matR3 + diag(sparse(cs1(:)));

if normUw<=Ucrit
    
    cs1 = matR1t;
else
    cs1 = matR2t;
end

cs2 = matR3t;

cs1a = zeros(nx*ny,1);
cs2a = zeros(nx*ny,1);
for i=1:nx*ny
    cs1a(i) = cs1(i,i);
    cs2a(i) = cs2(i,i);
end

cs1 = reshape(cs1a,nx,ny);
cs2 = reshape(cs2a,nx,ny);

end
%%%% 非线性迭代结束 %%%%%%%%%%%%
totalNonIt = totalNonIt + nonIter;

end
```

#### 绘图：

```
Sw = reshape(Sw,[nx,ny]);
concp = reshape(concp,[nx,ny]);
cs1 = reshape(cs1,[nx,ny]);
cs2 = reshape(cs2,[nx,ny]);

figure(1);
contourf(Sw,20)
axis image
colorbar;
title('S_w'); xlabel('y');ylabel('x');

figure(2);
contourf(concp,20)
axis image
colorbar;
title('c'); xlabel('y');ylabel('x');

figure(3);
contourf(cs1,20)
axis image
colorbar;
title('c_{s1}'); xlabel('y');ylabel('x');

figure(4);
contourf(cs2,20)
axis image
colorbar;
title('c_{s2}'); xlabel('y');ylabel('x');

end
```

#### 毛管压力函数：

```
function bc = BCFun(perm)
bar = 1.0;
bc = bar * 50.0 ./ sqrt(perm);
end
```

### 参考文献

- [1] M. Afif, B. Amaziane, 多孔介质流动中退化对流扩散方程有限体积格式的收敛性, Comput. Methods Appl. Mech. Eng. 191 (46) (2002a) 5265–5286.
- [2] M. Afif, B. Amaziane, 多孔介质一维两相流有限体积格式的收敛性, J. Comput. Appl. Math. 145 (1) (2002b) 31–48.
- [3] P. Jenny, H.A. Tchelepi, S.H. Lee, 具有S形通量函数的双曲守恒律的无条件收敛非线性求解器, J. Comput. Phys. 228 (20) (2009) 7497–7512.
- [4] Y. Courdiere, J.-P. Vila, P. Villedieu, 二维对流扩散问题有限体积格式的收敛速率, ESAIM Math. Model. Numer. Anal. 33 (3) (1999) 493–516.
- [5] R. Eymard, T. Gallouet, R. Herbin, 半线性对流扩散方程有限体积格式的收敛性, Num. Mathem. 82 (1) (1999) 91–116.
- [6] B. Saad, M. Saad, 各向异性多孔介质中部分混溶两相流的FV-FE格式收敛性分析, Finite Volumes for Complex Applications VII-Elliptic, Parabolic and Hyperbolic Problems, Springer International Publishing, 2014, pp. 713–721.
- [7] R. Eymard, T. Gallouet, 多孔介质两相流的有限体积格式, Comput. Visual Sci. 7 (1) (2004) 31–40.
- [8] S. Lacroix, Y.V. Vassilevski, J.A. Wheeler, M.F. Wheeler, 多孔介质多相流全隐式建模的迭代求解方法, SIAM J. Sci. Comput. 25 (3) (2003) 905–926.
- [9] B. Lu, M.F. Wheeler, 高性能计算机上的迭代耦合油藏模拟, Petrol. Sci. 6 (1) (2009) 43–50.
- [10] J. Kou, S. Sun, 异质多孔介质中具有毛管力的两相流迭代IMPES公式, Int. J. Num. Anal. Model. Ser. B 1 (1) (2010a) 20–40.
- [11] M.F. El-Amin, 异质多孔介质中非等温两相流的迭代数值格式, Algorithms 12 (6) (2018) 117.
- [12] M.F. El-Amin, J. Kou, A. Salama, S. Sun, 多孔介质中纳米颗粒两相流传输的迭代隐式格式, Proc. Comput. Sci. 80 (2016) 1344–1353.
- [13] M.F. El-Amin, J. Kou, S. Sun, 与纳米颗粒注入相关的多孔介质两相流非线性迭代方法的收敛性分析, Int. J. Numer. Methods Heat Fluid Flow 27 (10) (2017) 2289–2317.
- [14] J. Kou, S. Sun, 改进IMPES两相流公式稳定性的一种新的毛管力处理方法, Comput. Fluid 39 (10) (2010b) 1923–1931.
- [15] J.M. Ortega, W.C. Rheinboldt, 多变量非线性方程的迭代求解, SIAM, Philadelphia, PA, 2000.
- [16] M. Pooladi-Darvish, A. Firoozabadi, 亲水基质块中的同向和逆向渗吸, SPE J. 5 (1) (2000) 3–11.