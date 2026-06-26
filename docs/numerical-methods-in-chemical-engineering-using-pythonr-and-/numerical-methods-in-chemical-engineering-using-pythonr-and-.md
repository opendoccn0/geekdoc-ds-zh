# Python 与 Simulink 化学工程数值方法






数值方法对于化学工程实践至关重要，它能够解决现实世界中的问题。本书以简洁实用的格式编写，向读者介绍了化学工程学科所需的数值方法，并使他们能够使用 Python 和 Simulink 来验证其解决方案。

-   介绍数值方法，随后讲解线性和非线性代数方程的求解。
-   处理定函数的数值积分，并求解不同阶数的常微分方程初值和边值问题。
-   穿插各种数值方法的示例，并使用 Python 和 Simulink 图形化编程验证每个示例的解。
-   附有关于如何使用 Python 和 Simulink 的附录。

本书面向化学工程专业的高年级本科生和研究生，以及在职化学工程师，为他们提供了使用该学科中最广泛使用的两个程序的指南。

本书包含大量应用视频讲座，并为符合条件的教师提供习题解答手册。



## 致谢

作者衷心感谢本书的策划编辑Allison Shatkin和编辑助理Hannah Warfel的帮助与合作。作者同样感谢Matlab工程师们的帮助与友好协作。审稿人的意见和建议也备受珍视。

## 作者

Nayef Ghasem是阿拉伯联合酋长国大学的化学工程教授。他主要教授化学工程中的过程建模与仿真、天然气处理、反应器设计，以及其他研究生和本科生的化学工程课程。他的研究主要发表在建模与仿真、分岔理论、聚合物反应工程、先进控制以及气-液膜接触器中的CO2吸收等领域。他还著有《*Principles of Chemical Engineering Processes*》（CRC出版社，2012年）、《*Modeling and Simulation of Process Systems*》（CRC出版社，2019年）和《*Computer Methods in Chemical Engineering, 2nd Edition*》（CRC出版社，2021年）。他是美国化学工程师学会（AIChE）的高级会员。

## 1 引言

数值方法旨在寻找问题的近似解，而非精确解。数值方法是用于估算数学过程的程序。我们需要近似解，原因在于我们可能无法解析地求解系统，或者解析方法过于困难。本章阐述了源自化学工程学科的数学方程的来源，并对数值方法进行了高级介绍。

### 学习目标

1.  理解什么是数值方法。
2.  了解何时使用数值方法。
3.  求方程的根。
4.  识别线性与非线性代数方程组。
5.  识别常微分方程。
6.  识别边值问题。

### 1.1 背景

数值方法是一种旨在解决数值问题的数学工具。它是一种用于求解通常很复杂或没有解析解的数学问题的近似计算方法。数值方法利用计算机，通过增量、重复和迭代的方法来解决那些手动计算可能枯燥或无法解决的问题。本章旨在为科学家和工程师提供一个关于相关数值方法的概述。

在数值方法解决问题的过程中，我们可以区分几个不同的阶段。在建立物理系统的数学模型时，工程师必须考虑到他们期望在计算机上解决问题。因此，这将提供具体的目标、适当的输入数据、充分的检查以及输出的类型和数量。一旦问题被公式化，就必须开发数值方法和初始误差分析来解决问题。用于解决问题的数值方法称为算法。算法是解决数学问题的完整程序集。程序员应将提出的算法转换为计算机的逐步指令。数值分析人员考虑所有可能影响结果的误差来源，以及需要多少精度来确定适当的步长或所需的重复次数。

#### 1.1.1 什么是数值方法

定义解析方法和数值方法有助于理解它们之间的区别。解析意味着我们应用一系列逻辑步骤来解决问题，这些步骤被证明能找到问题的精确答案。例如，如果我们有 $x + 1 = 0$，我们可以通过两边同时加-1来轻松找到 $x$ 等于-1；这对于你目前在学校学到的许多导数、积分和其他所有内容都适用。但是，如果找到那个精确答案需要，比如说，20小时，或者即使做了所有这些工作后，你发现当知道应该有解时却根本不可能找到答案呢？嗯，这就是数值方法的用武之地。

数值方法是解决特定问题的数学方法。它们允许我们近似地解决数学问题，特别是那些我们无法解析解决的问题。相比之下，解析解应用一系列逻辑步骤来解决问题，这些步骤被证明能找到问题的精确答案。本章研究的是试图寻找问题近似解而非精确解的数值方法。数值分析是数学的一个分支，它使用数值近似来解决持续存在的问题。用于解决问题的数值方法称为算法。算法是解决数学问题或选择或构建一组正确属于数值分析范围的适当规则的过程。在决定使用一种或一组算法来解决数值问题后，分析人员必须考虑所有可能影响结果的误差来源。根据所需的精度，计算估计误差的大小，并选择适当的步长或所需的重复次数。对准确性进行充分检查，并在不收敛的情况下采取纠正措施。数字计算的过程涉及构建数学模型和适当的数值系统。最后，实现并检查解决方案。

#### 1.1.2 为什么需要数值方法

数值方法本质上是将输入代入问题，检查输出与解的接近程度，更改输入，并重复此过程，直到我们获得与近似解足够接近的结果。计算机代入所需数量的数字所需的时间与精度之间如何权衡？我们距离问题的解有多近？为了说明这一点，让我们回到 $x + 1 = 0$ 的问题，从，比如说，猜测1/2开始；我们将1/2代入 $x$，发现1.5不等于0，所以我们会尝试一个新的猜测，如此反复，直到我们的左边接近右边。在这个简单的例子中，这听起来可能工作量更大，但使用计算机和数值方法处理更复杂的问题是一种救星。

使用数值方法比使用解析方法更高效、更快捷。许多工程问题过于复杂，无法手动解决，因此需要数值方法。例子包括蒸馏塔设计（线性代数）、微分方程和统计学。有许多工具可用于降低求解复杂微分方程的复杂性。很少有东西有精确的解析解，更多的是近似解。许多东西没有解，只有数值解。任何现代工程问题都必须在很大程度上通过数值方法或进行大量昂贵的实验来解决[1]。

#### 1.1.3 何时使用数值方法

如果问题是多维的（例如，复杂混合或挤出元件中的三维流动、温度场、流变学），并且流动区域的几何形状非常复杂，则应使用数值方法。它们需要高度的数学建模和编程能力。数值方法的主要优点在于，由于没有解析解，因此可以获得问题的数值解。我们通常更倾向于解析方法，因为它更快且解更精确。然而，有时由于时间或硬件限制，我们不得不采用数值方法。

### 1.2 数值方法的类型

数值分析师和数学家使用各种工具来开发解决数学问题的数值方法。前面提到的最关键的思想，涵盖了所有数学问题，就是将一个特定问题转化为一个可以轻松解决的问题。其他思想则因所解决的数学问题类型而异。数值方法主要有两种。

#### 1.2.1 直接法

这种方法在有限的步骤内解决问题，如果使用精确的算术运算执行，则能给出准确的答案，例如高斯消元法。在实践中，使用最大精度，结果接近解。如果没有舍入误差，直接法能提供精确的解。

总之，直接数值方法是在有限步骤内解决问题的方法。该方法可以求解任何非奇异矩阵。当使用这些直接方法求解线性方程组时，我们采取固定数量的步骤，例如将线性方程组转换为增广矩阵，然后尝试将其转换为上三角矩阵，然后求解。经过固定数量的步骤后，我们得到最终解。

#### 1.2.2 间接数值方法（迭代法）

迭代数值方法与直接数值方法的不同之处在于，它们不一定在特定步骤数后停止；它们会继续迭代，这意味着用更好的猜测重复进行，直到获得足够的误差。迭代数值方法的一些例子包括二分法、牛顿法和雅可比迭代。此外，使用迭代求解器时，从初始猜测开始。

在实际计算中，直接方法的计算量要大得多，因为矩阵中的所有内容都在一个计算步骤中求解，这需要整个矩阵被持续积极使用。问题被分解为一系列小步骤，以迭代方式进行，这就是为什么迭代方法通常更适用于较大的数组。

总之，对于间接数值方法，不能在特定步骤数后停止并说它足够好了，因为我们得到的是一个未完成的问题和没有答案，需要完成一系列步骤才能得到任何有意义的答案。相比之下，在直接数值方法中，在开始之前，我们可以找出需要多少步骤才能得到答案，并且必须完成该步骤数才能得到该答案。考虑求解以下矩阵，

$$
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
$$

我们需要将这三个元素（4,7,8）变为零，然后使用回代法，然后我们将不得不求解一个线性方程组；否则，它是不可逆的且没有唯一解。然而，使用迭代数值方法时，不需要设定步骤数；在需要时停止。计算周期越长，解就越精确，这抵消了计算时间与精度之间的权衡。总之，直接数值方法使用固定数量的步骤来达到最终解；然而，迭代数值方法使用初始猜测来近似最终解。

### 1.3 线性与非线性代数方程组

线性方程可以表示为

$$Ax + By + C = 0 \quad (1.1)$$

任何不写成这种形式的方程都被认为是非线性的。我们用于线性方程组的代入法与我们将用于非线性方程组的方法相同。我们解一个方程得到一个变量，然后将结果代入第二个方程以找到另一个变量，依此类推。然而，可能的结果存在差异。表1.1显示了线性和非线性方程的例子。理解线性和非线性方程之间的区别极其重要。表1.2显示了线性和非线性方程。

#### 1.3.1 线性代数方程

线性方程组只是一组独立的方程的集合，这些方程不能相互推导出来，这意味着如果我们的两个方程都是 $y + 3 = 0$ 和 $y = -3$，我们不能说我们有两个方程；它们是同一回事，只是两边都减去了三。线性方程必须相关并共享同一组变量。如果每一项都只是一个常数或一个常数乘以一个变量，则该方程是线性的，类似于直线方程 $y = ax + b$，它是一个常数乘以一个变量加上 $b$，而 $b$ 只是一个常数。如果我们知道我们的方程是线性的，你可能会问求解线性方程组意味着什么。因此，求解线性方程组本质上意味着找到并因此为每个未知变量赋值，因为线性方程组有时有多个解。可以求解我们线性方程组的解的总集称为解集。一般来说，线性代数方程（LAE）是变量的最高次幂始终为1的方程。LAE的标准形式是一个变量的形式

$ax + b = 0$ (1.2)

其中 $a$ 和 $b$ 是常数，$x$ 是变量，$a$ 是变量 $x$ 的系数，$b$ 是常数。线性方程组是多个方程的集合。线性方程是每个项的指数都为1的代数方程，当绘制该方程时，它总是产生一条直线；这就是为什么它被称为“线性方程”。有单变量线性方程和双变量线性方程。让我们借助以下示例学习如何定义线性和非线性方程。要解线性方程组，未知数的最小数量应等于或小于我们拥有的方程数量。如果未知数的数量多于独立方程的数量，那么我们就无法解这个方程组。

##### 示例 1.1 单变量线性方程

单变量线性方程表示为 $ax + b = 0$，其中 $a$ 和 $b$ 是整数，$x$ 是只有一个解的变量。例如，$2x + 3 = 8$ 是一个单变量线性方程；计算 $x$ 的值。

解

通过将变量x放在一边，方程整理如下

$$2x = 8 - 3$$

两边除以二

$$x = \frac{8 - 3}{2} = 2.5$$

##### 示例 1.2 单变量线性方程

求解单变量线性方程：

$$3x + 6 = 18$$

解

为了求解给定的方程，我们将数字放在方程的右边，将变量保留在左边。这意味着：

$$3x = 18 - 6$$

然后，当我们找到x的值时，我们得到

$$3x = 12$$

最后，x的值：

$$x = \frac{12}{3} = 4$$

##### 示例 1.3 两数之和

两个数的和是44。如果一个数比另一个数大十倍，通过建立线性方程来找出这两个数。

解

假设这个数是x，那么另一个数是x + 10。我们知道两个数的和是44。因此，线性方程可以概述如下：

$$x + (x + 10) = 44$$

##### 表 1.1
线性和非线性方程示例

| 线性方程 | 非线性方程 |
| :--- | :--- |
| $y = 8x - 9$ | $y = x^2 - 7$ |
| $y + 3x = 1$ | $\sqrt{y} + x = 6$ |
| $y + x = 7$ | $y^2 - x = 9$ |

##### 表 1.2
线性与非线性方程的区别

| 线性方程 | 非线性方程 |
| :--- | :--- |
| 方程的最高次数为一次。 | 方程的最高次数为两次或更多次。 |
| 在图上形成一条直线。 | 方程在图上形成一条曲线。 |
| 线性方程的一般形式是 $y = mx + c$，其中 $x$ 和 $y$ 是变量，$m$ 是直线的斜率，$c$ 是常数值。 | 非线性方程的一般形式是 $ax^2 + by^2 = c$，其中 $x$ 和 $y$ 是变量，$a$、$b$ 和 $c$ 是常数值。 |

结果为

$$2x = 44 - 10$$

化简右侧，

$$2x = 34$$

因此，$x$ 的值为 17。
这意味着其中一个数是 17，另一个数是 $17 + 10 = 27$。

#### 1.3.2 非线性代数方程

非线性代数方程涉及多个变量；方程包含非线性项，例如 2 次或更高次的多项式、指数、对数或其他项。所有其他类型的方程，当 $f(x) = 0$ 且 $f(x)$ 不是 $x$ 的线性函数时，都称为非线性方程。了解非线性方程的一种典型方式是注意到 $x$ 不像 $ax$ 中那样“单独存在”，而是与自身相乘，例如

$$x^3 + 2x^2 - 9 = 0 \quad (1.3)$$

我们可以看到 $x^3$ 和 $2x^2$ 是非线性项。

##### 示例 1.4 线性方程组

求解以下线性方程组

$$3x + 6y = 12$$
$$5x - 8y = 2$$

##### 解

由第一个方程，

$$3x = 12 - 6y \longrightarrow x = 4 - 2y$$

将 $x$ 代入第二个方程

$$5(4 - 2y) - 8y = 2$$

化简

$$20 - 10y - 8y = 2$$

两边除以 18 得：$y = 1$
将 $y = 1$ 代入第一个方程：$3x + 6y = 12$

$$3x + 6(1) = 12$$

因此：$x = 2$

##### 示例 1.5 线性与非线性方程组

通过代入法求解方程组

$$3x - y = -2$$
$$2x^2 - y = 0$$

##### 解

将 $y$ 整理为 $x$ 的函数

$$y = 3x + 2$$

将 $y$ 代入第二个方程

$$2x^2 - 3x - 2 = 0$$

$x$ 的值

$$x = \frac{-b \mp \sqrt{b^2 - 4ac}}{2a} = \frac{3 \mp \sqrt{3^2 - (4)(2)(-2)}}{(2)(2)} = \frac{3 \mp \sqrt{25}}{4}$$

$$x = \left(-\frac{1}{2}, 2\right), y = \left(\frac{1}{2}, 8\right)$$

##### 示例 1.6 非线性代数方程的应用

乙酸酐水解生成乙酸的反应在一个连续搅拌釜式反应器（$V = 1250\text{L}$）中进行。进料中乙酸酐的浓度为 $2.5\text{ mol/L}$，水的浓度为 $50\text{ mol/L}$。进料流速为 $15\text{ L/s}$（图 1.1）。反应为

$$(\text{CH}_3\text{CO})_2\text{O} + \text{H}_2\text{O} \leftrightarrow 2\text{CH}_3\text{COOH}$$

反应速率对乙酸酐为一级，对水也为一级。反应速率常数为 $0.075\text{ L/(mol s)}$。推导非线性方程。

![](img/beabda459baeca87c7935bd8bfc650c3_21_0.png)

**图 1.1** 连续搅拌釜式反应器（CSTR）示意图。

##### 解

将反应写成符号形式

$$(CH_3CO)_2O + H_2O \leftrightarrow 2CH_3COOH$$

$$A + W = 2B$$

反应速率对 $A$ 和 $W$ 均为一级，因此

$$r_A = -kC_AC_W$$

对 $A$ 进行组分摩尔衡算

$$F_{Ao} - F_A + R_AV = 0$$

代入反应速率

$$v_oC_{Ao} - v_oC_A - kC_AC_WV = 0$$

对 $W$ 进行组分摩尔衡算

$$F_{Ao} - F_A + R_AV = 0$$

代入反应速率

$$v_oC_{Wo} - v_oC_W - kC_AC_WV = 0$$

已知数据为

$$v_0 = 15 \frac{L}{s}, k = 0.0025 \frac{L}{(mol \cdot s)}, V = 1250 \text{ L}, C_{Ao} = 2.5 \frac{mol}{L}, C_{wo} = 50 \frac{mol}{L}$$

需要同时求解以下两个非线性代数方程

$$v_o C_{Ao} - v_o C_A - k C_A C_W V = 0$$
$$v_o C_{Wo} - v_o C_W - k C_A C_W V = 0$$

代入已知数据后，有两个未知变量（$C_A, C_W$）和两个方程。可以通过代入法求解未知量。

$$\left(15 \frac{\text{L}}{\text{s}}\right)\left(2.5 \frac{\text{mol}}{\text{L}}\right) - \left(15 \frac{\text{L}}{\text{s}}\right)C_A - \left(0.0075 \frac{\text{L}}{\text{mol s}}\right)C_A C_W (1250 \text{ L}) = 0$$
$$\left(15 \frac{\text{L}}{\text{s}}\right)\left(50 \frac{\text{mol}}{\text{L}}\right) - \left(15 \frac{\text{L}}{\text{s}}\right)C_W - \left(0.0075 \frac{\text{L}}{\text{mol s}}\right)C_A C_W (1250 \text{ L}) = 0$$

两边除以 15

$$\left(2.5 \frac{\text{mol}}{\text{L}}\right) - C_A - (29.6875)C_A C_W = 0$$
$$\left(50 \frac{\text{mol}}{\text{L}}\right) - C_W - (29.6875) C_A C_W = 0$$

用第二个方程减去第一个方程

$$C_A - C_W + 47.5 = 0$$
$$C_W = C_A + 47.5$$

将 $C_W$ 代入第一个方程

$$\left(2.5 \frac{\text{mol}}{\text{L}}\right) - C_A - (0.625)C_A (C_A + 47.5) = 0$$

化简

$$2.5 - C_A - 0.625C_A^2 - 29.6875C_A = 0$$

进一步化简

$$2.5 - 0.625C_A^2 - 30.6875C_A = 0$$

求解二次方程，得到 $A$ 和 $W$ 的浓度：

$$C_A = 0.081 \frac{\text{mol}}{\text{L}}$$
$$C_W = 47.6 \frac{\text{mol}}{\text{L}}$$

##### 示例 1.7 使用数值积分

一个基元气相反应在恒温恒压的平推流反应器（PFR）中进行。

$$A + B \rightarrow 2C$$

总进口浓度为 0.5 mol/L。进料中 $A$ 和 $B$ 等摩尔。$A$ 的进口摩尔流率为 5.0 mol/s。反应速率常数为 $k=0.1$ L/mol/s。求达到 $A$ 90% 转化率所需的 PFR 体积。

##### 解

这是一个反应器设计示例，需要使用气相 PFR 的设计方程。

$$V = F_{A0} \int_{0}^{0.9} \frac{dx}{-r_A}$$

反应速率定律是基元的，因此

$$-r_A = kC_A C_B$$

利用化学计量表将 $C_A$ 和 $C_B$ 表示为 $x$ 的函数

$$C_A = \frac{F_A}{v}$$

其中 $F_A$ 是 $A$ 的摩尔流率，$v$ 是体积流率。对于气相，

$$v = v_0 (1 + \epsilon x) \left( \frac{P_0}{P} \right) \left( \frac{T}{T_0} \right)$$

其中 $\epsilon = y_{A0}\delta$，$\delta = 2 - 1 - 1 = 0$，在等温等压反应条件下，

$$C_A = \frac{F_A}{v} = \frac{F_{A0}(1-x)}{v_0(1+0)} = C_{A0}(1-x)$$

反应速率定律如下，

$$-r_A = kC_{A0}^2(1-x)^2$$

将反应速率定律与设计方程结合，

$$V = \frac{F_{A0}}{kC_{A0}^2} \int_{0}^{0.9} \frac{dx}{(1-x)^2}$$

解析积分，

$$\int_{0}^{x_1} \frac{dx}{(1-x)^2} = \frac{x_1}{1-x_1}$$

代入已知值。

$$V = \frac{F_{A0}}{kC_{A0}^2} \int_{0}^{0.9} \frac{dx}{(1-x)^2} = \frac{F_{A0}}{kC_{A0}^2} \frac{x_1}{1-x_1} = \frac{5}{0.082 (0.5*0.5)^2} \frac{0.9}{1-0.9} = 8780.45 \text{ L}$$

该积分也可以在后续章节中使用数值积分技术求得。

##### 示例 1.8 连续搅拌釜式反应器中的液相反应

液相反应

$$A + B \rightarrow C$$

在一个 1 m$^3$ 的连续搅拌釜式反应器（CSTR）中进行。该反应的速率定律为 $r_A = -kC_A$，其中 $k = s^{-1}$，$C_{Ao} = 0.02$ mol/L（在惰性溶剂中）。进口体积流率为 10.0 L/s。

在 350$^\circ$K 和 5 atm 的稳态条件下，A 的转化率是多少？理想气体常数 $R=0.0821$ L·atm/mol/K。

##### 解

该问题是反应器设计问题，要求计算 CSTR 中液相反应的单程转化率（需要反应器设计知识）。

$$V_{CSTR} = \frac{F_{Ao}X}{-r_A}$$

反应速率是一级的，液相中 $A$ 的浓度用 $x$ 表示为

$$C_A = C_{Ao}(1-X)$$

结合得

$$V_{CSTR} = \frac{(F_{Ao}X)}{kC_{Ao}(1-X)}$$

整理求解 $X$

$$\frac{(V_{CSTR} \times kC_{A0})}{F_{Ao}} = \frac{V_{CSTR} \times kC_{A0}}{v_o C_{Ao}} = \frac{V_{CSTR} \times k}{v_o} = \frac{X}{1-X}$$

代入已知值

$$\frac{1 \mathrm{~m}^{3}\left(1000 \frac{\text { liter }}{\mathrm{m}^{3}}\right) \times 0.005 \mathrm{~s}^{-1}}{10 \frac{\text { liter }}{\mathrm{s}}}=\frac{X}{1-X}$$

化简

$$\frac{1 \mathrm{~m}^{3}\left(1000 \frac{\text { liter }}{\mathrm{m}^{3}}\right) \times 0.005 \mathrm{~s}^{-1}}{10 \frac{\text { liter }}{\mathrm{s}}}=0.5=\frac{X}{1-X}$$

求解 $X$

$$X=\frac{0.5}{1.5}=\frac{1}{3}$$

### 1.4 常微分方程

常微分方程（ODE）对工程和物理专业的学生很有帮助，因为他们需要这些概念来理解专业课程（如传质、传热等）中的推导和作业问题。ODE 是涉及函数的一些普通导数的方程。微分方程需要扎实的微积分和代数操作概念基础。微分方程并不容易，它们需要在熟悉和不熟悉的环境中获取知识。ODE 方程用于许多模型中，以确定该模型的状态如何变化（关于时间或其他变量）。因此，解释性方程对于许多科学领域至关重要，因为每当给出一个改变模型/系统的关系时，它们就会出现。微分方程涉及一个或多个函数的导数。

$$\frac{dy}{dx}=6x+1 \quad (1.4)$$

$$\frac{dy}{dx}+\frac{3}{x} y=x^{2} \quad (1.5)$$

$$\frac{d^{3} y}{dx^{3}}=64 x \quad (1.6)$$

$$\frac{d^{2} y}{dx^{2}}-2 \frac{dy}{dx}-3 y=0 \quad (1.7)$$

#### 1.4.1 微分方程的阶

微分方程的阶是方程中出现的最高阶导数的阶数。

一阶：

$$\frac{dy}{dx} + 2y = \sin x \quad (1.8)$$

$$\left(\frac{dy}{dx}\right)^2 = 4x \quad (1.9)$$

二阶：

$$\frac{d^2y}{dx^2} + 4xy = e^x \quad (1.10)$$

三阶：

$$\frac{d^3y}{dx^3} - 6\frac{d^2y}{dx^2} + 9\frac{dy}{dx} = 0 \quad (1.11)$$

##### 示例 1.9 一阶常微分方程的生成

考虑在间歇反应器中进行的以下简单反应序列：

$$A \xrightarrow{k_1} B$$
$$B \xrightarrow{k_2} C$$

假设反应速率对 A 和 B 均为一级，推导组分 A、B 和 C 的浓度随时间的变化。

$$r_1 = k_1C_A$$
$$r_2 = k_2C_B$$

##### 解

完全混合间歇反应器的完整微分方程组如下：

$$\frac{dC_A}{dt} = -r_1 = -k_1C_A$$
$$\frac{dC_B}{dt} = r_1 - r_2 = k_1C_A - k_2C_B$$
$$\frac{dC_C}{dt} = r_3 = k_2C_B$$

#### 1.4.2 一阶微分方程的解析解

通常目标是求解常微分方程，即确定一个或多个满足该方程的函数。考虑以下一阶常微分方程：

$$\frac{dy}{dx} = 5y \quad (1.12)$$

精确解可按如下步骤求得：
将方程改写为：

$$\frac{dy}{y} = 5dx \quad (1.13)$$

积分得：

$$\ln(y) = 5x \quad (1.14)$$

通解为：

$$y = e^{5x} \quad (1.15)$$

方程

$$\frac{dy}{dx} = 2x \quad (1.16)$$

的通解为：

$$y = x^2 + c \quad (1.17)$$

方程

$$\frac{dy}{dx} = 2x, \quad y(1) = 4 \quad (1.18)$$

的特解为：

$$y = x^2 + c \quad (1.19)$$

利用初始条件求 $c$，当 $x = 1$ 时，$y = 4$（初始条件）

$$4 = (1)^2 + c \quad (1.20)$$

解得 $c = 3$。因此，特解为：

$y = x^2 + 3$

##### 示例 1.10 推导混合罐的微分方程

一个液位系统，液体以 $F_f$ 的速率流入圆柱形罐，并以 $F_o$ 的速率流出。该系统的数学模型是一个微分方程，它显示了液体高度 ($h$) 与输入流量之间的关系。圆柱形罐的底面积为 $A$（图 1.2）。建立该微分方程。

##### 解

对罐应用非稳态物料衡算：

$\frac{dm}{dt} = \dot{m}_f - \dot{m}_o$

用流量表示，假设密度恒定：

$\frac{d(\rho V)}{dt} = \rho F_f - \rho F_o$

简化并用 $Ah$ 替换 $V$。得到以下常微分方程：

$A \frac{dh}{dt} = F_f - F_o$

![](img/beabda459baeca87c7935bd8bfc650c3_28_0.png)

图 1.2 搅拌罐示意图。

##### 示例 1.11 罐中盐的浓度

纯水以 10 L/min 的速率流入一个罐。罐内物料充分混合；并以 10 L/min 的速率流出。以 0.1 kg/min 的速率向罐中加入盐。初始时，罐中含有 100L 水和 10kg 盐。罐的体积为 100L。30 分钟后罐中有多少盐？

##### 解

这里的设置与前一个示例非常相似。与前一个示例的唯一区别是向罐中加入了 0.1 kg/min 的盐。因此，我们可以修改微分方程以考虑这一点。设罐中盐的浓度为 $C_s$。
总物料衡算：

$$\frac{d(VC_s)}{dt} = 0 + 0.1 - C_s F_f$$

简化：

$$(100 \text{ liter}) \frac{dC_s}{dt} = 0.1 \frac{\text{kg}}{\text{min}} - C_s \frac{\text{kg}}{\text{liter}} \times 10 \frac{\text{liter}}{\text{min}}$$

整理：

$$\frac{dC_s}{dt} = \frac{0.1}{100} - \frac{C_s (10)}{100}$$

生成的常微分方程为：

$$\frac{dC_s}{dt} = 0.001 - 0.1C_s$$

初始条件为时间=0时，盐的浓度为：

$$C_s(0) = \frac{10 \text{ kg salt}}{100 \text{ liter water}} = 0.1 \frac{\text{kg}}{\text{liter}}$$

对生成的常微分方程积分：

$$C_s(t) = 0.01 + 0.09e^{-0.1t}$$

30 分钟后罐中盐的浓度：

$$C_s(t) = 0.01 + 0.09e^{-0.1(30)}$$

$$C_s(t) = 0.01448 \frac{\text{kg}}{\text{liter}}$$

盐的量：

$$m_s = 100 \text{ liter} \times C_s(30) = 0.01448 \frac{\text{kg}}{\text{liter}} \times 100 \text{ liter} = 1.448 \text{ kg}$$

##### 示例 1.12 可变体积的混合罐

纯水以 12 L/min 的速率流入一个罐。罐内物料充分混合，并以 10.0 L/min 的速率流出。初始时，罐中含有 100L 水和 10kg 盐。建立模型的常微分方程，然后计算 30 分钟后罐中的盐量。

##### 解

入口流量大于出口流量。因此，体积不是恒定的。利用初始条件和流量，我们可以说罐中液体的体积 $V$ 为：

$V = V_0 + v_o \cdot t = 100 + (12 - 10)t = 100 + 2t$

总组分衡算（盐）：

$\frac{d(C_s V)}{dt} = F_f(0) - F_o C_s$

由于体积随时间变化：

$V \frac{dC_s}{dt} + C_s \frac{dV}{dt} = -F_o C_s$

在恒定密度下的总质量衡算：

$\frac{dV}{dt} = F_f - F_o$

用 $F_f - F_o$ 替换 $dV/dt$：

$V \frac{dC_s}{dt} + C_s (F_f - F_o) = -F_o C_s$

整理：

$(V_o + v_o t) \frac{dC_s}{dt} = -F_o C_s - C_s F_f + F_o C_s$

进一步简化：

$(V_o + v_o t) \frac{dC_s}{dt} = -C_s F_f$

整理：

$\frac{dC_s}{C_s} = -F_f \left( \frac{dt}{(V_o + v_o t)} \right)$

使用可分离变量积分：

$\ln(C_s) = -\left( \frac{F_f}{v_o} \right) \ln \left( \frac{V_o}{v_o} + t \right) + C_1$

代入已知值求 $C_1$：

$$\ln(0.1) = -\left(\frac{12}{2}\right)\ln\left(\frac{100}{2} + 0\right) + C_1$$
$$C_1 = 21.169$$

任意时刻的盐浓度：

$$\ln(C_s) = -\left(\frac{F_i}{v_o}\right)\ln\left(\frac{V_o}{v_o} + t\right) + 21.169$$

30 分钟后，盐浓度：

$$\ln(C_s) = -\left(\frac{12}{2}\right)\ln\left(\frac{100}{2} + 30\right) + 21.169$$

30 分钟后的浓度：

$$C_s = 0.00596 \frac{\text{kg}}{\text{liter}}$$

30 分钟时的盐量：

$$C_s = 0.00596 \frac{\text{kg}}{\text{liter}} \times 100 \text{ liter} = 0.596 \text{ kg}$$

### 1.5 边值问题

边值问题 (BVP) 是一个常微分方程组，其解和导数值在多个点上定义。如果解和导数仅在两个点（边界）上定义，则称为两点边值问题。带有给定条件的微分方程允许我们找到满足给定微分方程的特定函数，而不是一族函数。这类问题称为初值问题 (IVP)。如果提供的条件在多个点上，并且微分方程的阶数为二阶或更高，则称为边值问题。本节旨在简要介绍边值问题的概念，并提供足够的信息，以便我们能在下一章处理一些基本的偏微分方程。对于边值问题，我们将有一个微分方程，并在不同的点上定义函数和导数，我们称之为边界值。以下系统代表了化学工程中常见的边值问题（图 1.3）。

化学工程中的一个基本问题是预测多孔催化剂颗粒中的扩散和反应。目标是预测催化剂颗粒的总体反应速率。球坐标系中的质量守恒给出：

$$D\left[\frac{1}{r^2}\frac{d}{dr}\left(r^2\frac{dc}{dr}\right)\right] = R \quad (1.22)$$

具有以下边界条件：

![](img/beabda459baeca87c7935bd8bfc650c3_32_0.png)

在 $r = 0$ 处，$\frac{dc}{dr} = 0$（关于原点的轴对称）

在 $r = r_p$ 处，$c = c_{As}$（催化剂表面的浓度）

其中 $D$ 是扩散系数，$r$ 是径向坐标，$c$ 是给定化学物种的浓度，$R$ 是反应速率函数。考虑一个半径为 $R$、长度为 $L$ 的圆柱形多孔固体催化剂颗粒，如图 1.4 所示。

假设催化剂具有较大的长径比 ($L \gg 2R$)，物质 $A$ 的扩散主要在 $r$ 方向。物质 $A$ 发生一级分解反应：

$A \rightarrow B$，$r_A = -kC_A$

$C_A$ 是催化剂中 $A$ 的局部摩尔浓度，$k$ 是一级速率常数。考虑分子扩散，忽略主体扩散。假设等温操作，催化剂表面的 $A$ 浓度恒定且等于 $C_{As}$。在给定假设下，圆柱坐标系中的稳态方程质量衡算由以下微分方程控制：

$\frac{1}{r} \frac{d}{dr} \left( rD \frac{dC_A}{dr} \right) - kC_A = 0$

##### 示例 1.13 边值问题

求解以下边值问题

$$\frac{d^2y}{dx^2} - y = 0; \quad y(0) = 0, y(1) = 1$$

考虑微分方程的通解

$$y(x) = c_1 e^x + c_2 e^{-x}$$

特征方程为

$$m^2 - 1 = 0, \quad m_{\pm} = \mp 1$$

通解为

$$y(x) = c_1 e^x + c_2 e^{-x}$$

应用边界条件 1，

$$y(0) = 0 = c_1 e^0 + c_2 e^{-0} = c_1 + c_2$$

化简得，

$$0 = c_1 + c_2$$

应用边界条件，

$$y(1) = 1 = c_1 e^1 + c_2 e^{-1}$$

化简

$$1 = c_1 e + \frac{c_2}{e}$$

代入 $c_1 = -c_2$

$$1 = -c_2 e + \frac{c_2}{e}$$

整理

$$1 = c_2 \left( \frac{1}{e} - e \right) = c_2 \left( \frac{1 - e^2}{e} \right)$$

$$c_2 = \left( \frac{e}{1 - e^2} \right)$$

则

$$c_1 = -c_2 = \left( \frac{-e}{1 - e^2} \right)$$

最终解

$$y(x) = \left( \frac{-e}{1 - e^2} \right) e^x + \left( \frac{e}{1 - e^2} \right) e^{-x}$$

##### 示例 1.14 边值问题

考虑以下二阶边值问题

$$\frac{d^2 y}{dx^2} + 4y = 0, \quad y(0) = 1, \quad \frac{dy}{dx} \left( \frac{\pi}{2} \right) = 2$$

若微分方程的通解为

$$y(x) = c_1 \cos(2x) + c_2 \sin(2x)$$

利用边界条件，求 $c_1$ 和 $c_2$ 的表达式

##### 解

特征多项式

$$p(m) = m^2 + 4 = 0 \rightarrow m_{\pm} = \mp 2i$$

通解

$$y(x) = c_1 \cos(2x) + c_2 \sin(2x)$$

代入边界条件 1

$$y(0) = 1 = c_1 \cos(0) + c_2 \sin(0)$$

因此，

$$1 = c_1 + 0 \Rightarrow c_1 = 1$$

为代入边界条件 2，首先对所提出的解方程求导

$$y'(x) = -2c_1 \sin(2x) + 2c_2 \cos(2x)$$

代入边界条件 2

$$y'\left(\frac{\pi}{2}\right) = 2 = -2c_1 \sin\left(2 \times \frac{\pi}{2}\right) + 2c_2 \cos\left(2 \times \frac{\pi}{2}\right)$$

化简

$$y'\left(\frac{\pi}{2}\right) = 2 = -2c_1 \sin(\pi) + 2c_2 \cos(\pi) = 0 - 2c_2$$

因此，

$$c_2 = -1$$

代入 $c_1$ 和 $c_2$

$$y(x) = (1)\cos(2x) + (-1)\sin(2x) = \cos(2x) - \sin(2x)$$

##### 示例 1.15 管内液体流动中的非稳态传质

建立层流液体溶质 A 扩散到水中的非稳态边值问题模型方程。从以下变化方程出发，

$$\frac{\partial C_A}{\partial t} + v_z \cdot \nabla C_A = D \nabla^2 C_A + r$$

##### 解

示意图如图 1.6 所示

考虑以下假设：

1. 稳态操作。
2. 无反应 ($r = 0$)。
3. 忽略径向扩散。
4. 忽略 $r$ 方向的速度。
5. 层流 ($N_{Re} < 2100$)，抛物线速度分布。

$$v_z = 2v_o \left(1 - \left(\frac{r}{R}\right)^2\right)$$

从变化方程出发

$$\frac{\partial C_A}{\partial t} + v_z \cdot \nabla C_A = D \nabla^2 C_A + r_A$$

展开方程

$$\frac{\partial C_A}{\partial t} + 2v_o \left(1 - \left(\frac{r}{R}\right)^2\right) \frac{\partial C_A}{\partial z} + v_r \frac{\partial C_A}{\partial r} = D \left(\frac{\partial^2 C_A}{\partial z^2} + \frac{1}{r} \frac{\partial}{\partial r} \left(r \frac{\partial C_A}{\partial r}\right)\right) + r_A$$

初始条件

$$t = 0, \quad C_A = 0$$

边界条件

$$z = 0 \quad C_A = C_{Ao}$$

假设管道非常长，

$$z = L, \quad \frac{\partial C_A}{\partial z} = 0$$

中心对称条件

$$r = 0, \quad \frac{\partial C_A}{\partial r} = 0$$

非反应性壁面

$$r = R, \quad -\frac{\partial C_A}{\partial r} = 0$$

根据给定假设，方程可简化为

$$0 + 2v_o \left(1 - \left(\frac{r}{R}\right)^2\right) \frac{\partial C_A}{\partial z} + 0 = D \left(\frac{\partial^2 C_A}{\partial z^2} + 0\right)$$

方程简化为

$$2v_o\left(1-\frac{r^2}{R^2}\right)\frac{\partial C_A}{\partial z} - D\frac{\partial^2 C_A}{\partial z^2} = 0$$

##### 示例 1.16 使用纳维-斯托克斯方程求解圆管内的流动

纳维-斯托克斯方程可用于最初使用伪动量平衡法解决的问题。对于此问题，假设压力随长度线性减小。同时，假设密度和粘度恒定。纳维-斯托克斯方程在 z 方向上可写为

$$\rho\left(\frac{\partial v_z}{\partial t} + v_r\frac{\partial v_z}{\partial r} + \frac{v_\theta}{r}\frac{\partial v_z}{\partial \theta} + v_z\frac{\partial v_z}{\partial z}\right) = -\frac{\partial P}{\partial z} + \mu\left(\frac{1}{r}\frac{\partial}{\partial r}\left(r\frac{\partial v_z}{\partial r}\right) + \frac{1}{r^2}\frac{\partial^2 v_z}{\partial \theta^2} + \frac{\partial^2 v_z}{\partial z^2}\right) + \rho g_z$$

此处最好使用柱坐标系，并且仅考虑 z 方向的速度。假设 $\rho$ 和 $\mu$ 恒定，连续性方程等价于以下形式。$\rho g$ 项不是必需的，因为重力不起作用。示意图如图 1.7 所示。

##### 解

基于稳态假设，z 方向的纳维-斯托克斯方程简化为以下形式：

$$\frac{\partial P}{\partial z} = \mu\left[\frac{1}{r}\frac{\partial}{\partial r}\left(r\frac{\partial v_z}{\partial r}\right)\right]$$

由于压力梯度是线性的

$$\frac{P_L - P_o}{\mu L}r = \frac{d}{dr}\left(r\frac{dv_z}{dr}\right)$$

进行第一次积分

$$\frac{dv_z}{dr} = -\left(\frac{P_L - P_o}{2\mu L}\right)\left(\frac{r^2}{r}\right) + \frac{c_1}{r}$$

对上述方程积分，

$$v_z = -\left(\frac{P_L - P_o}{4\mu L}\right)r^2 - c_1 \ln r + c_2$$

边界条件 1

在 $r = 0$ 处，$\frac{dv_z}{dr} = 0$

将边界条件 1 应用于以下方程，

$$\frac{dv_z}{dr} = -\left(\frac{P_L - P_o}{2\mu L}\right)\left(\frac{r^2}{r}\right) + \frac{c_1}{r}$$

代入边界条件

$$0 = -\left(\frac{P_L - P_o}{2\mu L}\right)\left(\frac{0}{r}\right) + \frac{c_1}{r}$$

因此，

$$c_1 = 0$$

在 $r = R_1$ 处，$v_z = 0$，因为这是固-液边界

$$\frac{P_L - P_o}{4\mu L} R^2 = c_2$$

代入 $c_1$ 和 $c_2$

$$v_z = -\left(\frac{P_L - P_o}{4\mu L}\right)r^2 + \frac{P_L - P_o}{4\mu L} R^2$$

整理

$$v_z = \left(\frac{P_L - P_o}{4\mu L}\right)(R^2 - r^2)$$

再次整理

$$v_z = \left(\frac{P_L - P_o}{4\mu L}\right) R^2 \left(\left(\frac{r}{R}\right)^2 - 1\right)$$

或

$$v_z = \frac{(P_o - P_L)R^2}{4\mu L} \left(1 - \left(\frac{r}{R}\right)^2\right)$$

### 1.6 总结

数值方法是数学的一个分支，致力于开发有效的方法，以获得那些难以通过解析方法求解的数学问题的数值解。本章讨论了在化学或其他工程学科的许多主题中可能出现的、需要通过数值方法求解的方程。线性和非线性代数方程可能出现在物料和能量平衡、传质、传热以及建模与仿真中的常微分方程和偏微分方程中。

### 1.7 习题

1.  求解以下线性代数方程

$$x + 7 = 12$$

求 $x$ 的值
答案：$x = 5$

2.  求解以下线性代数方程组

$$2x + y = 6$$
$$x + y = 4$$

求 $x, y$ 的值
答案：$(x = 2, y = 2)$

3.  一个非线性方程组由两个或多个方程组成，其中至少有一个方程不是线性的

$$x^2 + y^2 = 25$$
$$3x + 4y = 0$$

求 $x, y$ 的值
答案：$(x = 4, y = -3)$

4.  求解以下两个非线性方程组成的方程组

$$x^2 + y^2 = 45$$
$$x^2 - y^2 = -27$$

求 $x, y$ 的值
答案：$(x = 3, y = 6)$

5.  纯水以 10 L/min 的速率流入一个储罐。罐内物质被充分混合。流出速率为 10 L/min。初始时，罐内含有 100L 水和 10kg 盐。30 分钟后罐内还有多少盐？
答案：0.5

6.  纯水以 8 L/min 的速率流入一个储罐。罐内物质被充分混合，流出速率为 10 L/min。初始时，罐内含有 100L 水和 10kg 盐。30 分钟后罐内还有多少盐？
答案：0.0248

7.  含有指定浓度 0.1 kg/L 盐的水以 10 L/min 的速率流入一个储罐。罐内物质被充分混合，流出速率为 10 L/min。初始时，罐内含有 100L 水和 10kg 盐。30 分钟后罐内还有多少盐？
答案：0.0248

8.  含有指定浓度 0.1 kg/L 盐的水以 10 L/min 的速率流入一个储罐。罐内物质被充分混合，流出速率为 12 L/min。初始时，罐内含有 100L 水和 10kg 盐。30 分钟后罐内还有多少盐？
答案：0.099

9.  写出在间歇反应器中进行的以下两个简单串联反应的常微分方程

$$A \xrightarrow{k_1} B \xrightarrow{k_2} C$$

写出充分混合的间歇反应器的完整微分方程组。

10. 求解以下边值问题

$$\frac{d^2y}{dx^2} + 2y = 0, \quad y(0) = 1, \quad y(\pi) = 1$$

答案：

$$y = \cos(\sqrt{2}t) - \frac{\cos(\sqrt{2}t)}{\sin(\sqrt{2}t)} \sin(\sqrt{2}t)$$

## 参考文献

1.  Ghasem, N., 2019. *化工过程系统建模与仿真*，纽约：CRC出版社。

## 2 线性方程组的数值解

数值方法可以求解线性方程组。通常分为两类：直接法，可在有限步骤内得到精确解，例如高斯消元法；以及间接法。间接法（迭代法）对于涉及大规模数组的问题很有价值，例如雅可比法和高斯-赛德尔法。本章重点介绍线性代数方程以及如何使用不同方法（如克拉默法则、高斯消元法、高斯-约旦消元法、雅可比迭代法和高斯-赛德尔迭代法）来求解它们。

### 学习目标

1.  识别线性代数方程。
2.  求 2×2 和 3×3 矩阵的行列式。
3.  使用克拉默法则求解两个和三个方程的方程组。
4.  使用高斯消元法和高斯-约旦消元法。
5.  应用雅可比迭代法和高斯-赛德尔迭代法。
6.  利用 Simulink 和 Python 求解线性代数方程。

### 2.1 引言

线性方程组是一组彼此独立的线性方程，我们无法从一个方程推导出另一个方程。如果一个方程中的每一项都只是一个常数或一个常数乘以一个变量，那么这个方程就是线性的。如果出现一个变量乘以另一个变量，或者变量的幂次不为1，那么这个方程就不是线性的。求解线性方程组意味着为每个未知变量找到一个值。一组线性方程有时可能有多个解；所有解的集合称为解集。

线性方程组 $ax = b$ 可以使用多种数值方法求解。数值方法是一种数学工具，旨在解决自然科学、社会科学、工程学、医学和商业中的数值问题。以下各节将解释线性代数方程组及其相应的数值解法 [1]。

#### 2.1.1 线性代数方程组的定义

线性方程是关于其变量是线性的方程，例如 $3x = 7$。我们也可以有包含多个变量的线性方程，例如 $2x + 3y = 9$。

线性代数方程是指变量的最高次幂始终为1的方程。线性代数方程的标准形式是单个变量的形式

$$ax + b = 0$$

其中 $a$ 和 $b$ 是常数，$x$ 是变量，$a$ 是变量 $x$ 的系数，$b$ 是常数。线性方程组是多个方程的集合。$n$ 个线性代数方程的方程组如下：

$$a_{11}X_1 + a_{12}X_2 + \dots + a_{1n} X_n = b_1$$
$$a_{21}X_1 + a_{22}X_2 + \dots + a_{2n} X_n = b_2$$
$$a_{m1}X_1 + a_{n2}X_2 + \dots + a_{mn} X_n = b_m$$

其中 $m$ 是行数，$n$ 是列数。这里 $m$ 是求解 $n$ 个变量所需的独立方程的数量。用矩阵结构表示为：

$$AX = b$$

其中 $A$ 是系数矩阵：

$$\begin{bmatrix} a_{11} & a_{12} \dots \dots & a_{1n} \\ a_{21} & a_{22} \dots \dots & a_{2n} \\ a_{mn} & a_{m2} \dots \dots & a_{mn} \end{bmatrix}$$

$X$ 矩阵是 $$\begin{bmatrix} X_1 \\ X_2 \\ X_n \end{bmatrix}$$

$b$ 矩阵是 $$\begin{bmatrix} b_1 \\ b_2 \\ b_m \end{bmatrix}$$

通常，$A$ 矩阵有 $n \times m$ 个元素。如果 $n = m$，则可能存在唯一解，且矩阵的秩为 $m$。考虑以下矩阵 $A$

行列式 $|A|$

$$|A| = ad - bc$$

以下是两个线性代数方程：

$$2x + 3y = 5$$
$$x - y = 4$$

一个 2×2 矩阵表示如下：

$$A = \begin{bmatrix} 2 & 3 \\ 1 & -1 \end{bmatrix}, X = \begin{bmatrix} x \\ y \end{bmatrix}, b = \begin{bmatrix} 5 \\ 4 \end{bmatrix}$$

以下三个代数方程表示一个 3×3 矩阵的例子：

$$2x + 3y + 2z = 7$$
$$x + y - z = 5$$
$$3x + 3y - 2z = 4$$

系数存在于以下矩阵中：

$$A = \begin{bmatrix} 2 & 3 & 2 \\ 1 & 1 & -1 \\ 3 & 3 & -2 \end{bmatrix}$$

$X$ 和 $b$ 矩阵如下：

$$X = \begin{bmatrix} x \\ y \\ z \end{bmatrix}, b = \begin{bmatrix} 7 \\ 5 \\ 4 \end{bmatrix}$$

#### 2.1.2 矩阵的性质与运算

矩阵的性质可以包括：

-   对称矩阵，$a_{ij} = a_{ji}$
-   方阵，$n = m$
-   对角矩阵，$\begin{bmatrix} \ddots & 0 \\ 0 & \ddots \end{bmatrix}$（仅对角线元素）

可能的运算：

加法：

$$[A]_{m \times n} = [B]_{m \times n} + [C]_{m \times n}$$

乘法（规则）：

$$[A]_{m \times n} \times [B]_{n \times l} = [C]_{m \times l}$$

以下乘法是允许的：

$$\begin{bmatrix} 5 & 1 \\ 3 & 2 \\ 0 & 3 \end{bmatrix}_{3\times2} \times \begin{bmatrix} -3 & 0 \\ 1 & 0 \end{bmatrix}_{2\times2}$$

$$\begin{bmatrix} 5 & 1 \\ 3 & 2 \\ 0 & 3 \end{bmatrix}_{3\times2} \times \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}_{2\times3}$$

$$\begin{bmatrix} 1 & 2 & 3 \end{bmatrix}_{1\times3} \times \begin{bmatrix} 0 \\ 5 \\ 4 \end{bmatrix}_{3\times1}$$

以下乘法是不允许的：

$$\begin{bmatrix} 5 & 1 \\ 3 & 2 \\ 0 & 3 \end{bmatrix}_{3\times2} \times \begin{bmatrix} 1 & 2 \\ 4 & 5 \\ 8 & 7 \end{bmatrix}_{3\times2}$$

$$\begin{bmatrix} 5 & 1 \\ 3 & 2 \\ 0 & 3 \end{bmatrix}_{3\times2} \times \begin{bmatrix} 0 & 1 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}_{3\times3}$$

$$\begin{bmatrix} 1 & 2 & 3 \end{bmatrix}_{1\times3} \times \begin{bmatrix} 1 \\ 2 \end{bmatrix}_{2\times1}$$

$$\text{规则 } C_{ij} = \sum_{1}^{k} a_{ik} \times b_{kj}$$

例如，以下两个矩阵的允许乘法：

$$\begin{bmatrix} 5 & 1 \\ 3 & 2 \\ 0 & 3 \end{bmatrix}_{3\times2} \times \begin{bmatrix} 3 & 0 \\ 1 & 5 \end{bmatrix}_{2\times2} = \begin{bmatrix} (5\times3+1\times1) & (5\times0+1\times5) \\ (3\times3+2\times1) & (3\times0+2\times5) \\ (0\times0+3\times1) & (0\times0+3\times5) \end{bmatrix}_{3\times2}$$

#### 2.1.3 矩阵的逆 [A]⁻¹

$I$ 是单位矩阵

$$I = [A]_{m\times n} \times [A]^{-1}_{n\times m}$$$I$ 是单位矩阵

$$I \equiv \left[ \begin{array}{ccc} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{array} \right]$$

考虑以下矩阵 $A$：

$$A = \left[ \begin{array}{cc} a_{11} & a_{12} \\ a_{21} & a_{22} \end{array} \right]$$

矩阵 $A$ 的逆矩阵，$[A]^{-1}$

$$[A]^{-1} = \frac{1}{|A|} \left[ \begin{array}{cc} a_{22} & -a_{12} \\ -a_{21} & a_{11} \end{array} \right]$$

其中行列式 $|A|$

$$|A| = (a_{11} \times a_{22} - a_{12} \times a_{21})$$

其中 $|A|$ 的值不应等于零；否则，矩阵 $A$ 被认为是奇异的。

#### 2.1.4 矩阵的转置

矩阵转置是通过将其行与列互换或列与行互换得到的。矩阵的转置通过在给定矩阵的上标中使用字母‘$T$’来表示。例如，如果 $A$ 是给定的矩阵，则矩阵 $A$ 的转置表示为 $A^T$。考虑以下矩阵 $A$：

$$A = \left[ \begin{array}{ccccc} a_{11} & a_{12} & \cdots & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & \cdots & a_{mn} \end{array} \right]$$

转置矩阵 $[A]^T$ 是行与列的互换，如下所示：

$$[A]^T = \left[ \begin{array}{ccccc} a_{11} & a_{21} & \cdots & \cdots & a_{m1} \\ a_{1n} & \cdots & \cdots & \cdots & a_{mn} \end{array} \right]_{n \times m}$$

例如，

$$[A] = \left[ \begin{array}{c} a_1 \\ a_2 \\ \vdots \\ a_n \end{array} \right]_{n \times 1}$$

转置矩阵是

$[A]^T = [a_1 \quad a_2 \quad \dots \quad a_n]_{1 \times n}$

### 2.2 克莱姆法则

克莱姆法则是一种使用行列式来求解变量数与方程数相同的线性代数方程组的方法。克莱姆法则通常适用于小矩阵，它用一个正则列替换变量列。

$[A][X] = [b]$

$X_j = \frac{|A_j|}{|A|}$

其中 $A_j$ 是通过将 $A$ 的第 $j$ 列替换为 $b$ 来确定的，适用于以下形式的代数方程。

#### 2.2.1 使用克莱姆法则求解两个线性方程

两个变量的两个线性方程示例如下：

$ax + by = e$

$cx + dy = f$

如果我们求解 $x$，则 $x$ 列被替换为方程右侧的常数列（$e, f$）。使用克莱姆法则，$x$ 的解如下所示，其中 $D \neq 0$：

$x = \frac{D_x}{D} = \frac{\begin{vmatrix} e & b \\ f & d \end{vmatrix}}{\begin{vmatrix} a & b \\ c & d \end{vmatrix}} = \frac{ed - fb}{ad - cb}$

如果我们求解 $y$，则将 $y$ 列替换为常数，

$y = \frac{D_y}{D} = \frac{\begin{vmatrix} a & e \\ c & f \end{vmatrix}}{\begin{vmatrix} a & b \\ c & d \end{vmatrix}} = \frac{af - ce}{ad - cb}$

#### 2.2.2 使用克莱姆法则求解三个线性方程

考虑一个使用克莱姆法则求解的三个线性方程组。

$$a_1x + b_1y + c_1z = d_1$$
$$a_2x + b_2y + c_2z = d_2$$
$$a_3x + b_3y + c_3z = d_3$$

解为

$$x = \frac{D_x}{D}, y = \frac{D_y}{D}, z = \frac{D_z}{D}, \text{其中 } D \neq 0$$

将方程写成矩阵形式，

$$D = \begin{bmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{bmatrix}, D \neq 0$$

那么，

$$D_x = \begin{vmatrix} d_1 & b_1 & c_1 \\ d_2 & b_2 & c_2 \\ d_3 & b_3 & c_3 \end{vmatrix}, D_y = \begin{vmatrix} a_1 & d_1 & c_1 \\ a_2 & d_2 & c_2 \\ a_3 & d_3 & c_3 \end{vmatrix}, D_z = \begin{vmatrix} a_1 & b_1 & d_1 \\ a_2 & b_2 & d_2 \\ a_3 & b_3 & d_3 \end{vmatrix}$$

方程应该是独立的，并且行列式不应等于零。例如，以下两个方程不是独立的。

$$2x_1 + 3x_2 = 11$$
$$4x_1 + 6x_2 = 22$$

我们知道，通过检查矩阵是否独立（$|A| \neq 0$）或不独立（$|A| = 0$）。

$$A = \begin{bmatrix} 2 & 3 \\ 4 & 6 \end{bmatrix}_{2 \times 2} = 2 \times 6 - 3 \times 4 = 0$$

因此，这两个方程不是独立的。没有唯一解，矩阵系数是奇异的；零行列式意味着方程组要么无解，要么有无穷多个解。

##### 示例 2.1 克莱姆法则在线性代数方程中的应用

使用克莱姆法则手动求解以下两个线性代数方程。

$$2x_1 + 3x_2 = 11$$
$$x_1 + x_2 = 4$$

使用 Simulink 和 Python 编程验证克莱姆法则的手动计算。

##### 解

首先，我们必须通过求行列式来检查方程的奇异性。将方程写成矩阵形式。

$$A = \begin{bmatrix} 2 & 3 \\ 1 & 1 \end{bmatrix}, b = \begin{bmatrix} 11 \\ 4 \end{bmatrix}$$

$A$ 的行列式，
$$|A| = (2 \times 1) - (3 \times 1) = -1$$

这两个代数方程是独立的，并且有唯一解。为了找到未知值，使用克莱姆法则：

$$A_x = \begin{bmatrix} 11 & 3 \\ 4 & 1 \end{bmatrix} = 11 - 12 = -1$$
$$A_y = \begin{bmatrix} 2 & 11 \\ 1 & 4 \end{bmatrix} = 8 - 11 = -3$$

因此，
$$x_1 = \frac{A_x}{|A|} = \frac{-1}{-1} = 1$$
$$x_2 = \frac{A_y}{|A|} = \frac{-3}{-1} = 3$$

##### 使用 Simulink 代数约束模块求解

可以使用 Simulink 的‘代数约束’模块（图 2.1a）以两种方式求解这两个独立方程。图 2.1a 是使用 Simulink 中可用的模块（增益、常数和求和）编写每个方程。相比之下，在图 2.1b 中，矩阵系数以向量结构‘[2 3;1 1]’输入到增益中，并从‘乘法’下拉菜单中选择‘矩阵(K*u) (u 向量)’。然后双击常数模块并输入矩阵常数，例如‘[11 4]’。

##### 使用 Simulink MATLAB® 函数求解

图 2.2 显示了使用克莱姆法则的 Simulink 解决方案，该法则以 MATLAB 函数的形式嵌入在 Simulink MATLAB 函数模块中，该模块位于 Simulink 库的用户定义函数下。

![](img/beabda459baeca87c7935bd8bfc650c3_51_0.png)

图 2.1 Simulink 解决方案使用 Simulink 代数约束函数模块来求解示例 2.1 中定义的方程。

![](img/beabda459baeca87c7935bd8bfc650c3_51_1.png)

图 2.2 Simulink 解决方案使用嵌入在 MATLAB 函数中的克莱姆法则来求解示例 2.1 中陈述的方程。

以下程序是描述克莱姆法则的 MATLAB 代码，嵌入到 MATLAB 函数中。

```
function Res = Cramer(A, B)
x = ones(2,1);
a_det = det(A);
for i = 1:2
    C = A;
    C(:, i) = B;
    x(i, 1) = det(C)/a_det;
end
Res = x';
```

##### Python 解决方案

以下程序是使用克莱姆法则求解示例 2.1 中提出的两个代数方程的 Python 代码。

```
##### Example 2.1
##### Calculating the determinant
from sympy import *
x1,x2 = symbols(['x1','x2'])
system = [Eq(2*x1 + 3*x2,11),
          Eq(x1 + x2,4)]
soln = solve(system,[x1,x2])
print('\n the solution:',soln)
```

以下是示例 2.1 的 Python 程序执行结果。
解：{x1: 1, x2: 3}

##### 示例 2.2 行列式计算（3 × 3 矩阵）

手动计算以下矩阵的行列式。

![](img/beabda459baeca87c7935bd8bfc650c3_52_0.png)

使用 Simulink 和 Python 编程确认手动解。

##### 解

要找到 3×3 矩阵的行列式，首先，取第一行的第一个元素，并将其乘以一个次级 2×2 矩阵，该矩阵由 3×3 矩阵中不属于你第一个选定元素所属行或列的剩余元素组成。排列前两列的矩阵，然后遵循公式。

![](img/beabda459baeca87c7935bd8bfc650c3_52_1.png)

|A| = (0) \begin{vmatrix} -1 & 1 \\ 0 & 1 \end{vmatrix} - (2) \begin{vmatrix} 3 & 1 \\ 4 & 1 \end{vmatrix} + (1) \begin{vmatrix} 3 & -1 \\ 4 & 0 \end{vmatrix}

简化

|A| = +(0)[(-1)(1) - (0)(1)] - (2)[(3)(1) - (4)(1)] + (1)[(3)(0) - (4)(-1)]

|A| = 0 + 2 + 4 = 6

##### Simulink 解决方案

示例 2.2 的 Simulink 解决方案如图 2.3 所示，随后是嵌入在 MATLAB 函数中的 MATLAB 代码。

以下程序是嵌入在 MATLAB 函数中的 MATLAB 代码。

```
function Res = Determinant(A)
x = ones(3);
a_det = det(A);

Res = a_det;
```

##### Python 解决方案

以下 Python 代码被编程用于计算示例 2.2 中提出的三个方程的 3x3 矩阵的行列式。

```
#Example 2.2
#Calculating the determinant
#importing Numpy package
import numpy as np
```

![](img/beabda459baeca87c7935bd8bfc650c3_53_0.png)

图 2.3 Simulink 的解决方案使用嵌入了 MATLAB 代码的 MATLAB 函数来找到示例 2.2 中给定矩阵的行列式。

##### 示例 2.3 求 3×3 矩阵的行列式

手动计算并使用 Simulink 和 Python 编程求以下 3×3 矩阵的行列式。

$$A = \begin{bmatrix} 1 & -3 & 7 \\ 1 & 1 & 1 \\ 1 & -2 & 3 \end{bmatrix}$$

##### 解法

行列式是一个标量值，等于主对角线元素的乘积减去副对角线元素的乘积。矩阵 $A$ 的行列式为

$$A = \begin{vmatrix} 1 & -3 & 7 \\ 1 & 1 & 1 \\ 1 & -2 & 3 \end{vmatrix}$$

按如下方式展开矩阵：

$$|A| = +1 \begin{vmatrix} 1 & 1 \\ -2 & 3 \end{vmatrix} -(-3) + 1 \begin{vmatrix} 1 & 1 \\ 1 & 3 \end{vmatrix} + 7 \begin{vmatrix} 1 & 1 \\ 1 & -2 \end{vmatrix}$$

$$|A| = 1[(1)(3) - (-2)(1)] - (-3)[(1)(3) - (1)(1)] + 7[(1)(-2) - (1)(1)]$$

化简

$$|A| = 1(3+2) + 3(3-1) + 7(-2-1) = 5 + 6 - 21 = -10$$

##### Simulink 解法

图 2.4 展示了示例 2.3 中矩阵行列式的值，该值由 Simulink 求解，并在嵌入式 MATLAB 函数中显示。嵌入式 MATLAB 代码被植入到 MATLAB 函数中，以求示例 2.3 中定义的矩阵的行列式。

```
function Res = Determinant(A)
    x = ones(3);
    a_det = det(A);

Res = a_det;
```

![](img/beabda459baeca87c7935bd8bfc650c3_55_0.png)

图 2.4 Simulink 使用植入了 MATLAB 代码的 MATLAB 函数求解示例 2.3 中给定矩阵的行列式。

##### Python 解法

下面的 Python 代码用于计算 3×3 矩阵的行列式。通过修改数组系数，它可以求解任何 3×3 矩阵。

```
##### Example 2.3
#importing Numpy package
import numpy as np
##### creating a 3X3 Numpy matrix
n_array = np.array([[1,-3,7],
                   [1,1,1],
                   [1,-2,3]])

##### calculating the determinant of matrix
det = np.linalg.det(n_array)

print("\n Determinant of given 3X3 square matrix:",int(det))
```

##### 执行结果

给定 3 X 3 方阵的行列式：-10

##### 示例 2.4 克莱姆法则的实现

使用克莱姆法则手动求解以下线性方程组。

$$x + y - z = 6$$
$$3x - 2y + z = -5$$
$$x + 3y - 2z = 14$$

使用 Simulink 和 Python 编程实现克莱姆法则，以验证手动计算结果。

##### 解法

克莱姆法则是一种使用行列式求解方程个数与未知数个数相同的方程组的方法。首先，将方程写成矩阵形式。

$$D = \begin{bmatrix} 1 & 1 & -1 \\ 3 & -2 & 1 \\ 1 & 3 & -2 \end{bmatrix}, d = \begin{bmatrix} 6 \\ -5 \\ 14 \end{bmatrix}$$

然后，为了求解 $x$，将第一列替换为 $d$ 列（三个方程右侧的常数）。

$$D_x = \begin{bmatrix} 6 & 1 & -1 \\ -5 & -2 & 1 \\ 14 & 3 & -2 \end{bmatrix}$$

将第二列替换为 $d$ 列。

$$D_y = \begin{bmatrix} 1 & 6 & -1 \\ 3 & -5 & 1 \\ 1 & 14 & -2 \end{bmatrix}$$

将第三列替换为 $d$ 列。

$$D_z = \begin{bmatrix} 1 & 1 & 6 \\ 3 & -2 & -5 \\ 1 & 3 & 14 \end{bmatrix}$$

求矩阵 $D$ 的行列式。

$$|D| = \begin{vmatrix} 1 & 1 & -1 \\ 3 & -2 & 1 \\ 1 & 3 & -2 \end{vmatrix}$$

展开矩阵。

$$|D| = +(1) \begin{vmatrix} -2 & 1 \\ 3 & -2 \end{vmatrix} - (1) \begin{vmatrix} 3 & 1 \\ 1 & -2 \end{vmatrix} + (-1) \begin{vmatrix} 3 & -2 \\ 1 & 3 \end{vmatrix}$$

$$|D| = 1 + 7 - 11 = -3$$

用前两列增广矩阵，然后套用公式。

$$D_x = \begin{vmatrix} 6 & 1 & -1 \\ -5 & -2 & 1 \\ 14 & 3 & -2 \end{vmatrix}$$

求解 $D_x$

$D_x = 6[(-2)(-2)-(3)(1)] - 1[(-5)(-2)-(14)(1)] - 1[(-5)(3)-(14)(-2)]$
$D_x = 6 + 4 - 13 = -3$

用前两列增广矩阵，然后套用公式。

$D_y = \begin{vmatrix} 1 & 6 & -1 \\ 3 & -5 & 1 \\ 1 & 14 & -2 \end{vmatrix}$

求解 $D_y$

$D_y = 1[(-5)(-2)-(14)(1)] - 6[(3)(-2)-(1)(1)] - 1[(3)(14)-(1)(-5)]$
$= -4 + 42 - 47 = -9$

求解 $D_z$

$D_z = \begin{vmatrix} 1 & 1 & 6 \\ 3 & -2 & -5 \\ 1 & 3 & 14 \end{vmatrix}$

用前两列增广矩阵，然后套用公式。

$|D_z| = \begin{vmatrix} 1 & 1 & 6 \\ 3 & -2 & -5 \\ 1 & 3 & 14 \end{vmatrix}$

使用克莱姆法则，类似地

$|D_z| = 6$

求解 $x$。

$x = \frac{D_x}{D} = \frac{-3}{-3} = 1$

求解 $y$。

$y = \frac{D_y}{D} = \frac{-9}{-3} = 3$

求解 $z$。

$z = \frac{D_z}{D} = \frac{6}{-3} = -2$

![](img/beabda459baeca87c7935bd8bfc650c3_58_0.png)

图 2.5 Simulink 框图 (a) 详细解法 (b) 使用矩阵格式的增益和常数求解示例 2.4 中的方程组。

##### Simulink 解法

我们使用 Simulink 和 Simulink 库中内置的代数约束函数来求解线性方程组。该问题可以通过两种方式解决：第一种方法是使用基本的 Simulink 框图和主要的代数约束函数构建每个代数方程（图 2.5a）。第二种方法将矩阵系数放入增益块，将代数方程的常数放入 Simulink 常数块，如图 2.5b 所示。

##### 使用克莱姆法则的 Simulink 解法

在线性代数中，克莱姆法则是求解方程个数与未知数个数相同的线性方程组的显式公式。只要方程组有唯一解，该法则就有效。它用系数矩阵的行列式以及通过将一列替换为方程右侧向量而得到的矩阵来表示解。图 2.6 展示了使用克莱姆法则求解示例 2.4 的 Simulink 解法。图后是嵌入 Simulink 函数的 MATLAB 代码。

```
function Res = Cramer(A,B)
x = ones(3,1);
a_det = det(A);
for i = 1:3
    C = A;
    C(:,i) = B;
    x(i,1) = det(C)/a_det;
end
Res = x';
```

![](img/beabda459baeca87c7935bd8bfc650c3_59_0.png)

图 2.6 使用在 MATLAB 中编码并植入 MATLAB 函数的克莱姆法则的 Simulink 框图，指示了示例 2.4 中定义的方程组的解。

##### Python 解法

以下 Python 代码确定了示例 2.4 中提出的三个线性代数方程的解，随后是执行结果。通过替换矩阵系数 (a)，该程序可用于求解任何有效的三个代数方程组。

```
##### Example 2.4
import numpy as np
a = np.array([[1,1,-1],
              [3,-2,1],
              [1,3,-2]])

b = np.array([6,-5,14])

def cramer(mat,constant):
    D = np.linalg.det(mat)
    mat1 = np.array([constant,mat[:,1],mat[:,2]])
    mat2 = np.array([mat[:,0],constant,mat[:,2]])
    mat3 = np.array([mat[:,0],mat[:,1],constant])
    Dx = np.linalg.det([mat1,mat2,mat3])
    X = Dx/D
    print('\n The result,x,y,z')
    print(X)

cramer(a,b)
```

执行结果
The result,x,y,z
[ 1. 3.-2.]

##### 示例 2.5 克莱姆法则的实现 (2 x 2 矩阵)

使用克莱姆法则手动求解以下 2×2 方程组。

$$12x + 3y = 15$$
$$2x - 3y = 13$$

使用 Simulink 和 Python 编程实现克莱姆法则，以验证手动计算结果。

##### 解法

1. 将方程组写成矩阵形式 $AX = B$。

$$A = \begin{bmatrix} 12 & 3 \\ 2 & -3 \end{bmatrix}, X = \begin{bmatrix} x \\ y \end{bmatrix}, B = \begin{bmatrix} 15 \\ 13 \end{bmatrix}$$

2. 求 $D$，即 $A$ 的行列式。同时，求行列式 $D_x$ 和 $D_y$，其中：
$D_x = det(A)$，其中第一列被 $B$ 替换
$D_y = det(A)$，其中第二列被 $B$ 替换

3. 通过将 $D_x$ 和 $D_y$ 分别除以 $D$ 来求变量 $x$ 和 $y$ 的值。

$$x = \frac{D_x}{D} = \frac{\begin{vmatrix} 15 & 3 \\ 13 & -3 \end{vmatrix}}{\begin{vmatrix} 12 & 3 \\ 2 & -3 \end{vmatrix}}$$
$$x = \frac{D_x}{D} = \frac{-45 - 39}{-36 - 6} = 2$$

4. 为了求解 $y$，将 $y$ 列替换为常数 ($B$)。

$$y = \frac{D_y}{D} = \frac{\begin{vmatrix} 12 & 15 \\ 2 & 13 \end{vmatrix}}{\begin{vmatrix} 12 & 3 \\ 2 & -3 \end{vmatrix}}$$
$$y = \frac{D_y}{D} = \frac{156 - 30}{-36 - 6} = -3$$

##### Simulink 解法

图 2.7 描述了示例 2.5 中定义的两个线性代数方程的 Simulink 解法。图后是 MATLAB 嵌入式代码。

```
function Res = Cramer(A,B)
x = ones(2,1);
a_det = det(A);
for i = 1:2
```

##### Python 解决方案

以下程序是 Python 代码，随后是执行结果，用于确定例 2.5 中定义的两个线性代数方程的解。

```python
##### Example 2.5
##### Implementation of Cramer's rule (2x2)
a = 12
b = 3
c = 2
d = -3
##### Right-hand side
e = 15
f = 13
#12x+3y=15
#2x-3y=13

if (a*d - b*c == 0):
    print("The equation has no solution")
else:
    x = (e*d-b*f)/(a*d-b*c)
    y = (a*f-e*c)/(a*d-b*c)
    print('\n The result')

    print ("\n x=%s" % x, "y=%s" % y)
```

结果
x=2.0 y=-3.0

##### 例 2.6 不相容方程的克莱姆法则

使用克莱姆法则，手动求解以下方程组。

$$3x - 2y = 4$$
$$6x - 4y = 0$$

使用 Simulink 和克莱姆法则的 Python 编程来验证手动计算。

##### 解

将方程组写成矩阵形式 $AX = B$。

$$A = \begin{bmatrix} 3 & -2 \\ 6 & -4 \end{bmatrix}, X = \begin{bmatrix} x \\ y \end{bmatrix}, B = \begin{bmatrix} 4 \\ 0 \end{bmatrix}$$

行列式 $D$

$$|D| = \begin{vmatrix} 3 & -2 \\ 6 & -4 \end{vmatrix} = -12 + 12 = 0$$

行列式为零意味着方程组无解。

##### Simulink 解

Simulink 显示，例 2.6 中定义的矩阵没有可用解，因为行列式为零（图 2.8）。以下程序是植入 Simulink MATLAB 函数中的 MATLAB 代码。

```matlab
function Res = fcn(A,B)
x = ones(2,1);
a_det = det(A);
for i = 1:2
    C = A;
    C(:,i) = B;
    x(i,1) = det(C)/a_det;
end
Res = x';
```

##### Python 解决方案

以下程序是用于求解例 2.6 所需行列式的 Python 代码。

```python
##### Example 2.6
#importing Numpy package
import numpy as np
##### creating a 3X3 Numpy matrix
n_array = np.array([[3,-2],
                  [6,-4]])

##### calculating the determinant of matrix
det = np.linalg.det(n_array)
print("\n Determinant of given 3X3 square matrix:",int(det))
```

Python 程序执行结果。
给定 3×3 方阵的行列式：0

### 2.3 高斯消元法

高斯消元法将线性方程组转化为上三角矩阵形式，从而轻松求解所有变量。执行高斯消元的步骤如下：

- 1. 创建增广矩阵。
- 2. 将第一列中除第一行以外的所有元素变为零。
- 3. 重复第二步，直到每行只剩下一个非零变量。
- 4. 使用回代法求解所有未知数。

高斯消元法本质上是一种将增广矩阵化简为上三角矩阵的方法，使求解线性方程组变得更加容易。
高斯消元法已被广泛用于求解线性代数方程。这种方法被称为求解线性方程组的行化简算法，它由一系列对相应矩阵系数执行的操作组成。

$Ax = b$

以下方程组是一组三个线性代数方程：

$$a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = b_1 \quad (2.1)$$
$$a_{21}x_1 + a_{22}x_2 + a_{23}x_3 = b_2 \quad (2.2)$$
$$a_{31}x_1 + a_{32}x_2 + a_{33}x_3 = b_3 \quad (2.3)$$

用矩阵形式表示，

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b_2 \\ b_3 \end{Bmatrix}$$

方程 (2.1) 被称为**主元行**，第一个非零元素 ($a_{11}$) 被称为**主元**。后续操作围绕主元行和主元进行，步骤如下：
将方程写成矩阵形式，$AX = B$

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & a'_{32} & a'_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b'_2 \\ b'_3 \end{Bmatrix}$$

第一个方程除以 $a_{11}$ ($a_{11} \neq 0$)，乘以 $a_{21}$，然后从第二个方程中减去，得到修改后的方程 (2.2)。

$$a'_{22} = a_{22} - \left( \frac{a_{21}}{a_{11}} \right) \times a_{12}$$
$$a'_{23} = a_{23} - \left( \frac{a_{21}}{a_{11}} \right) \times a_{13}$$
$$b'_2 = b_2 - \left( \frac{a_{21}}{a_{11}} \right) \times b_1$$

类似地，第一个方程除以 $a_{11}$，乘以 $a_{31}$，然后从第三个方程中减去，得到修改后的方程 (2.3)。

$$a'_{32} = a_{32} - \left( \frac{a_{31}}{a_{11}} \right) \times a_{12}$$
$$a'_{33} = a_{33} - \left( \frac{a_{31}}{a_{11}} \right) \times a_{13}$$
$$b'_3 = b_3 - \left( \frac{a_{31}}{a_{11}} \right) \times b_1$$

新的第二行等于第二行减去第一行乘以 ($a_{21}/a_{11}$)，新的第三行等于第三行减去第一行乘以 ($a_{31}/a_{11}$)。

最终，得到一个上三角矩阵。三个修改后的代数方程如下：

$$a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = b_1$$
$$a'_{22}x_2 + a'_{23}x_3 = b'_2$$
$$a''_{33}x_3 = b''_{33}$$

这是一组新的三个线性无关的代数方程，可以求解。通过回代确定 $x$，

$$x_3 = \frac{b''_3}{a''_{33}}$$
$$x_2 = \frac{b'_2 - a'_{23}x_3}{a'_{22}}$$
$$x_1 = \frac{b_1 - a_{12}x_2 - a_{13}x_3}{a_{11}}$$

通常，对于 $n$ 个方程中的第 $i$ 个变量

$$x_i = \frac{b_i^{i-1} - \sum_{j=i+1}^{n} a_{ij}^{i-1} x_j}{a_{ii}^{i-1}}$$

许多超过三个方程的方程组需要程序（如 Simulink 或 MATLAB 编程）来求解。

##### 例 2.7 高斯消元法的实现

计算以下矩阵的行列式：

$$A = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix}$$

##### 解

$A$ 的行列式计算如下：

$$\det A = (a_{11} \times a_{22}) - (a_{12} \times a_{21})$$

应用高斯消元法。

$$A' = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a'_{22} \end{bmatrix}$$

$$a'_{22} = \left( a_{22} - \left( \frac{a_{21}}{a_{11}} \right) \times a_{12} \right)$$

修改后矩阵 $A'$ 的行列式 =

$$\det A' = (a_{11} \times a'_{22}) - (a_{12} \times a_{21})$$

高斯消元法的前向消元步骤不会改变行列式的值，这一定是正确的，因为前向步骤只修改方程。

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} \xrightarrow{\text{Gauss elimination}} \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & 0 & a''_{33} \end{bmatrix}$$

$$\det[A] = \det[A'] = a_{11}a'_{22}a''_{33}$$

##### 例 2.8 高斯消元法的实现

使用高斯消元法手动求解以下线性代数方程组。

$$2x + y + z = 2$$
$$2x + 2y + 3z = 5$$
$$2x + 3y + 4z = 11$$

使用 Simulink 和高斯消元法的 Python 编程来验证手动计算。

##### 解

首先，将这些方程写成矩阵形式 $AX = B$。

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix} \begin{Bmatrix} x \\ y \\ z \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b_2 \\ b_3 \end{Bmatrix} \rightarrow \begin{bmatrix} 2 & 1 & 1 \\ 2 & 2 & 3 \\ 2 & 3 & 4 \end{bmatrix} \begin{Bmatrix} x \\ y \\ z \end{Bmatrix} = \begin{Bmatrix} 2 \\ 5 \\ 11 \end{Bmatrix}$$

求解新矩阵，

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & a'_{32} & a'_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b'_2 \\ b'_3 \end{Bmatrix}$$

求解 $a'_{22}, a'_{23}, a'_{32}, a'_{33}, b'_2, b'_3$，

$$a'_{22} = a_{22} - \left(\frac{a_{21}}{a_{11}}\right) \times a_{12} = 2 - \left(\frac{2}{2}\right) \times 1 = 1$$

$$a'_{23} = a_{23} - \left(\frac{a_{21}}{a_{11}}\right) \times a_{13} = 3 - \left(\frac{2}{2}\right) \times 1 = 2$$

$$b'_2 = b_2 - \left(\frac{a_{21}}{a_{11}}\right) \times b_1 = 5 - \left(\frac{2}{2}\right) \times 2 = 3$$

$$a'_{32} = a_{32} - \left(\frac{a_{31}}{a_{11}}\right) \times a_{12} = 3 - \left(\frac{2}{2}\right) \times 1 = 2$$

$$a'_{33} = a_{33} - \left(\frac{a_{31}}{a_{11}}\right) \times a_{13} = 4 - \left(\frac{2}{2}\right) \times 1 = 3$$

$$b'_3 = b_3 - \left(\frac{a_{31}}{a_{11}}\right) \times b_1 = 11 - \left(\frac{2}{2}\right) \times 2 = 9$$

新矩阵

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & a'_{32} & a'_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b'_2 \\ b'_3 \end{Bmatrix} \rightarrow \begin{bmatrix} 2 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 2 & 3 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 2 \\ 3 \\ 9 \end{Bmatrix}$$

第二步遵循类似的程序。在这种情况下，第二行成为主元方程，$a'_{22}$ 成为主元。

$$\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & 0 & a''_{33} \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} b_1 \\ b'_2 \\ b''_3 \end{Bmatrix}$$

其中

$$a''_{33} = a'_{33} - \left(\frac{a'_{32}}{a'_{22}}\right) \times a'_{23} = 3 - \left(\frac{2}{1}\right) \times 2 = -1$$

$$b''_3 = b'_3 - \left(\frac{a'_{32}}{a'_{22}}\right) \times b'_2 = 9 - \left(\frac{2}{1}\right) \times 3 = 3$$

代入计算值，

$$\begin{bmatrix} 2 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & -1 \end{bmatrix} \begin{Bmatrix} x_1 \\ x_2 \\ x_3 \end{Bmatrix} = \begin{Bmatrix} 2 \\ 3 \\ 3 \end{Bmatrix}$$

回代以确定 $x$：从最后一行，

$$x_3 = \frac{b''_3}{a''_{33}} = \frac{3}{-1} = -3$$

从倒数第二行，

$$x_2 = \frac{b'_2 - a'_{33}x_3}{a'_{22}} = \frac{3 - (3)(-3)}{1} = 9$$

从第一行，

$$x_1 = \frac{b_1 - a_{12}x_2 - a_{13}x_3}{a_{11}} = \frac{(2 - 1 \times 9 - 1 \times (-3))}{2} = -2$$

图 2.9 展示了使用 Simulink 数学函数库中可用的“代数约束”模块求解线性代数方程组的结果。请注意，当使用增益模块输入矩阵系数 [2 1 1;2 2 3;2 3 4] 时，不要忘记从附近的下拉菜单中选择“矩阵 (K*u) (u 向量)”。

![](img/beabda459baeca87c7935bd8bfc650c3_68_0.png)

**图 2.9** 使用 Simulink 代数约束模块对示例 2.8 中给定矩阵进行仿真计算。

![](img/beabda459baeca87c7935bd8bfc650c3_69_0.png)

**图 2.10** 使用在 MATLAB 中编码并植入 Simulink MATLAB 函数中的高斯消元法求解示例 2.8 中指定方程的 Simulink 解。

乘法。另一种方法是使用 MATLAB 函数，其中高斯消元法在植入 MATLAB 函数的 MATLAB 文件中编程，如图 2.10 所示。Simulink 的结果与使用高斯消元法获得的结果相同。

以下程序是利用示例 2.8 中定义方程的高斯消元法的嵌入式 MATLAB 代码。

```
function y = fcn(a)
% Code from "Gauss elimination and Gauss Jordan methods using MATLAB."
%Gauss elimination method [m,n]=size(a);[m,n]=size(a);
for j=1:m-1
    for z=2:m
        if a(j,j)==0
            t=a(j,:);a(j,:)=a(z,:);a(z,:)=t;
        end
    end
    for i=j+1:m
        a(i,:)=a(i,:)-a(j,:)*(a(i,j)/a(j,j));
    end
end
x=zeros(1,m);
for s=m:-1:1
    c=0;
    for k=2:m
        c=c+a(s,k)*x(k);
    end
    x(s)=(a(s,n)-c)/a(s,s);
end
%display the results of the gauss elimination method;
y = x';
```

##### Python 解法

以下 Python 程序使用高斯消元法求解具有 $n$ 个未知数的线性方程组。给定一个系统首先通过行操作转换为上三角矩阵，然后通过回代获得解。Python 的结果与使用高斯消元法手动求解示例 2.8 中定义方程所获得的结果相同。

```
#Example 2.8,Gauss elimination method
import numpy as np
##### #initial coefficients
a=np.array([[2.0,1.0,1.0],[2.0,2.0,3.0],[2.0,3.0,4.0]])
b=np.array([2.0,5.0,11.0])
def gaussElim(a,b):
    n = len(b)
    # Elimination phase
    for k in range(0,n-1):
        for i in range(k+1,n):
            if a[i,k]!= 0.0:
                #if not null, define λ
                lam = a [i,k]/a[k,k]
                #we calculate the new row of the matrix
                a[i,k+1:n] = a[i,k+1:n]-lam*a[k,k+1:n]
                #we update vector b
                b[i] = b[i]-lam*b[k]
    # backward substitution
    for k in range(n-1,-1,-1):
        b[k] = (b[k]-np.dot(a[k,k+1:n],b[k+1:n]))/a[k,k]
    return b
x = gaussElim(a,b)
#print the result
print('\n Result')
print("x =\n",x)
```

Python 程序执行结果：

```
Result
x = [-2. 9. -3.]
```

### 2.4 高斯-约旦消元法

高斯-约旦消元法是一种用于求解线性方程组和求任何可逆矩阵逆矩阵的算法。它基于三种可用于数组的基本行操作：

-   交换两行的位置。
-   将一行乘以一个非零数。
-   将一行的标准倍数加到或减去另一行。

##### 示例 2.9 高斯-约旦消元法的实现

使用高斯-约旦消元法手动求解以下线性代数方程组。

$$x + y - z = 7$$
$$x - y + 2z = 3$$
$$2x + y + z = 9$$

使用 Simulink 和 Python 编程的高斯-约旦消元法验证手动计算。

##### 解法

将方程整理成矩阵形式

$$\begin{bmatrix} 1 & 1 & -1 & 7 \\ 1 & -1 & 2 & 3 \\ 2 & 1 & 1 & 9 \end{bmatrix}$$

从第 1 行减去第 2 行 ($R_1 - R_2$)

$$R_1 - R_2$$
$$1 - 1 = 0$$
$$1 - (-1) = 2$$
$$-1 - (2) = -3$$
$$7 - 3 = 4$$

用 0, 2, -3, 和 4 替换第二行。

$$\begin{bmatrix} 1 & 1 & -1 & 7 \\ 0 & 2 & -3 & 4 \\ 2 & 1 & 1 & 9 \end{bmatrix}$$

将第 1 行乘以 -2 并加到第三行 ($-2R_1 + R_3$)

$$\begin{bmatrix} 1 & 1 & -1 & 7 \\ 0 & 2 & -3 & 4 \\ 0 & -1 & 3 & -5 \end{bmatrix}$$

将第二行加到两倍的第三行 ($R_2 + 2R_3$)

$R_2 + 2R_3$
$0 + 2(0) = 0$
$2 + 2(-1) = 0$
$-3 + 2(3) = 3$
$4 + 2(-5) = -6$

最终矩阵为

$$
\begin{bmatrix}
1 & 1 & -1 & 7 \\
0 & 2 & -3 & 4 \\
0 & 0 & 3 & -6
\end{bmatrix}
$$

将第 1 行乘以 3 减去第 2 行 ($3R_1 - R_2$)

$$
\begin{bmatrix}
3 & 1 & 0 & 17 \\
0 & 2 & -3 & 4 \\
0 & 0 & 3 & -6
\end{bmatrix}
$$

将第 2 行和第 3 行相加 ($R_2 + R_3$)

$$
\begin{bmatrix}
3 & 1 & 0 & 17 \\
0 & 2 & 0 & -2 \\
0 & 0 & 3 & -6
\end{bmatrix}
$$

将两倍的第 1 行减去第 2 行 ($2R_1 - R_2$)

$$
\begin{bmatrix}
6 & 0 & 0 & 36 \\
0 & 2 & 0 & -2 \\
0 & 0 & 3 & -6
\end{bmatrix}
$$

将第一行乘以 $1/6$，第二行乘以 $1/2$，第三行乘以 $1/3$：

$$
\begin{bmatrix}
1 & 0 & 0 & 6 \\
0 & 1 & 0 & -1 \\
0 & 0 & 1 & -2
\end{bmatrix}
$$

因此，
$x = 6, y = -1, z = -2$

##### Simulink 解法

Simulink MATLAB 函数将返回一个列向量，表示给定矩阵中按出现顺序排列的每个变量的解（图 2.11）。
以下程序是与 MATLAB 函数程序相关的 MATLAB 代码，使用高斯-约旦方法求解示例 2.9 中指出的矩阵。

```
function Ans = gauss_jordan (x)
    for n = 1:(length(x)-1)
        % Step 1: make the row N's Nth term 1 by dividing
        % the whole row by it
        A = x(n,:);
        A = A/A(n);
        x(n,:) = A;
        % Step 2: for every other row, add to it -1 * that rows Nth
        term *
        % the Nth row
        for k = 1:(length(x)-1)
            if n~=k
                x(k,:) = A*(-1*x(k,n))+x(k,:);
            end
        end
    end

    y = x(:,length(x))';
    Ans = y;
```

##### Python 解法

高斯-约旦消元法是求解线性方程组的一种结构化方法。因此，它是一种可以轻松在 Python 中编程以求解线性方程的算法。此函数将接受一个为高斯-约旦算法设计的矩阵并求解它，返回最终矩阵中表示未知变量解的最后一列的转置版本。

![](img/beabda459baeca87c7935bd8bfc650c3_73_0.png)

**图 2.11** Simulink 的解法使用在 MATLAB 中编码并植入 Simulink MATLAB 函数中的高斯-约旦消元法来求解示例 2.9 中指出的矩阵。

输入：函数接受一个 $n$ 乘 $n+1$ 的矩阵，其中 $n$ 等于未知变量的数量。每一行代表每个方程中变量的系数。此外，最后一列包含每个方程右侧的常数。

```
#Example 2.9, Gauss Jordan elimination method
##### Matrix 3 x 3
sd = [[1,1,-1,7],[1,-1,2,3],[2,1,1,9]]
print ("\n Augmented matrix of question")
print('====================================\n')
def Matrix():
    for i in sd:
        for j in i:
            print(j,end="\t\t")
        print("\n")
def getone(pp):
    for i in range(len(sd[0])):
        if sd[pp][pp]!= 1:
            q00 = sd[pp][pp]
            for j in range(len(sd[0])):
                sd[pp][j] = sd[pp][j]/q00
def getzero(r,c):
    for i in range(len(sd[0])):
        if sd[r][c]!= 0:
            q04 = sd[r][c]
            for j in range(len(sd[0])):
                sd[r][j] = sd[r][j] - ((q04) * sd[c][j])
Matrix()
print('=============== Result ===============\n')
for i in range(len(sd)):
    getone(i)
    for j in range(len(sd)):
        if i!= j:
            getzero(j,i)
Matrix()
```

程序执行后的结果如下：
问题的增广矩阵
====================================
1		1		-1		7
1		-1		2		3
2		1		1		9
===============结果===============
1.0		0.0		0.0		6.0
0.0		1.0		0.0		-1.0
0.0		0.0		1.0		-2.0

上述矩阵是示例 2.9 中定义方程的增广矩阵，而第二个矩阵是相同的简化行阶梯形矩阵，其中第四列的元素是 $x$、$y$ 和 $z$ 的值。

### 2.5 高斯-雅可比和高斯-赛德尔迭代法

高斯-赛德尔法是雅可比法的改进版本，也称为逐次位移法。雅可比法和高斯-赛德尔方法与雅可比方法的区别在于：在雅可比方法中，变量的值在下一次迭代前不会被修改；而在高斯-赛德尔方法中，一旦计算出新值，变量的值就会立即更新。

#### 2.5.1 高斯-雅可比方法

雅可比方法是一种用于求解主对角线上无零元素的矩阵方程的方法。它是一种迭代算法，用于严格确定对角占优线性方程组的解。雅可比方法基于两个假设。

1.  方程组有唯一解

$$a_{11}x_1 + a_{12}x_2 + \dots a_{1n}x_n = b_1$$
$$a_{21}x_1 + a_{22}x_2 + \dots a_{2n}x_n = b_2$$
$$a_{n1}x_1 + a_{n2}x_2 + \dots a_{nn}x_n = b_n$$

2.  系数矩阵 $A$ 的主对角线上没有零元素，即 $a_{11}, a_{22}, \dots, a_{nn}$ 均不为零。为了求解第一个方程中的 $x_1$，第二个方程中的 $x_2$，依此类推，得到改写后的方程：

$$x_1 = \frac{1}{a_{11}}(b_1 - a_{12}x_2 - a_{13}x_3 - \dots a_{1n}x_n)$$
$$x_2 = \frac{1}{a_{22}}(b_2 - a_{21}x_1 - a_{23}x_3 - \dots a_{2n}x_n)$$
$$x_n = \frac{1}{a_{nn}}(b_n - a_{n1}x_1 - a_{n2}x_2 - \dots a_{n,n-1}x_{n-1})$$

对 $x_1^o, x_2^o, x_n^o$ 进行初始猜测。将这些值代入改写后方程的右侧，得到第一次近似值 $x_1^1, x_2^1, x_n^1$。将计算出的近似值 $x$ 代入改写后方程的右侧。重复此过程，直到形成一个近似值序列。

##### 示例 2.10 雅可比方法的应用

使用雅可比方法求解以下线性代数方程组。

$$5x - 2y + 3z = -1$$
$$-3x + 9y + z = 2$$
$$2x - y - 7z = 3$$

使用 Simulink 和 Python 编程验证手动计算结果。

##### 表 2.1
使用雅可比方法求解示例 2.10 中定义的方程组的近似解

| n | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| x | 0.000 | -0.200 | 0.146 | 0.192 | 0.181 | 0.185 | 0.186 | 0.186 |
| y | 0.000 | 0.222 | 0.203 | 0.328 | 0.332 | 0.329 | 0.331 | 0.331 |
| z | 0.000 | -0.429 | -0.517 | -0.416 | -0.421 | -0.424 | -0.423 | -0.423 |

##### 解

首先，将变量整理成以下形式：

$$x = -\frac{1}{5} + \frac{2}{5}y - \frac{3}{5}z$$
$$y = \frac{2}{9} + \frac{3}{9}x - \frac{1}{9}z$$
$$z = -\frac{3}{7} + \frac{2}{7}x - \frac{1}{7}y$$

选择初始猜测值 $x = y = z = 0$
第一次近似值

$$x^1 = -0.200$$
$$y^1 = 0.222$$
$$z^1 = -0.429$$

继续迭代，直到连续两次近似值在四舍五入到三位有效数字后相同（表 2.1）。

##### Simulink 解

雅可比迭代法是一种用于确定对角占优线性方程组解的算法。它求解每个对角元素，并代入一个近似值。然后重复此过程，直到收敛（图 2.12）。以下 MATLAB 程序采用高斯-雅可比方法求解示例 2.10 中的方程，并将该程序嵌入到 Simulink MATLAB 函数模块图中。

```
%Example 2.10
function Res = jacobi(A,b)
Eps=0.001;
%[5 -2 3 ;-3 9 1; 2 -1 -7] equation coefficients
%[-1;2;3] equations right-hand side constants.
```

![](img/beabda459baeca87c7935bd8bfc650c3_77_0.png)

图 2.12 使用 MATLAB 编码的雅可比方法并插入 Simulink MATLAB 函数中求解示例 2.10 给定的代数方程组的 Simulink 仿真模块图。

```
n = length(b) ;
x0 = zeros(3,1) ;
x = ones(size(x0)) ;
while norm(x-x0,inf) >= Eps
    x0 = x;
    for i = 1 : n
        x(i) = b(i);
        for j = 1 : n
            if j ~= i
                x(i) = x(i) - A(i, j)*x0(j);
            end
        end
        x(i) = x(i) / A(i, i) ;
    end
end
Res =x' ;
```

##### Python 解

雅可比方法是一种迭代矩阵方法，用于求解已知大小为 $n \times n$ 的方阵 $A$ 和已知向量 $b$ 的方程 $A X = b$。以下 Python 代码利用雅可比方法求解示例 2.10 中定义的方程。

```
##### Example 2.10
##### Jacobi method
f1 = lambda x, y, z : (-1 +2*y - 3*z)/5
f2 = lambda x, y, z : (2 + 3*x - z)/9
f3 = lambda x, y, z : (-3 + 2*x-y)/7
##### Tolerance
e = 0.0001
iteration = 0
```

```
##### initial values
x0 = y0 = z0 = 0
e1 = e2 = e3 = 1
print("\n n x y z \n")
while e1>e and e2>e and e3>e:
    x1 = f1(x0,y0,z0)
    y1 = f2(x0,y0,z0)
    z1 = f3(x0,y0,z0)
    e1 = abs (x0-x1)
    e2 = abs (y0-y1)
    e3 = abs (z0-z1)
    iteration +=1
    x0 = x1
    y0 = y1
    z0 = z1
    print(f"{y1:.3f} {z1:.3f}")
    print (f"\n The value of x = {x1:.3f},y= {y1:.3f},z= {z1:.3f}")
    print(f"\n number of iteraions = {iteration}")
```

执行结果

| n | x | y | z |
|---|---|---|---|
| 1.0 | -0.200 | 0.222 | -0.429 |
| 2.0 | 0.146 | 0.203 | -0.517 |
| 3.0 | 0.192 | 0.328 | -0.416 |
| 4.0 | 0.181 | 0.332 | -0.421 |
| 5.0 | 0.185 | 0.329 | -0.424 |
| 6.0 | 0.186 | 0.331 | -0.423 |
| 7.0 | 0.186 | 0.331 | -0.423 |

x 的值 = 0.186, y 的值 = 0.331, z 的值 = -0.423
迭代次数 = 7

#### 2.5.2 高斯-赛德尔迭代法

高斯-赛德尔方法是一种迭代数值方法，可以帮助我们求解线性方程组。该方法适用于线性方程组，并且如果矩阵是对角占优的，则保证收敛，这与雅可比迭代类似。使用高斯方法求解线性方程组的步骤如下：

1.  猜测矩阵中的每个未知值。为尽可能多的变量（如 x、y 和 z）假设一个值。将初始迭代设置为 0，因为像 Python 这样的许多编程语言使用从 0 开始的索引，意味着我们从 0 开始计数。但是，如果使用 MATLAB，则从 1 开始，因为它没有从 0 开始的索引。典型的初始猜测值是一个零矩阵，除非我们有关于问题的额外信息可以帮助我们的猜测。拥有更好的初始猜测值的好处是，我们可以在更少的迭代次数内达到最终解，从而节省时间。
2.  重写我们所有的独立方程，使每个方程都解出一个单独的变量。
3.  一旦我们重写了所有的线性方程组，此时创建一个表格来总结所有相关信息通常是明智的。

现在我们准备求解迭代 1。用户使用 $y$ 和 $z$ 的最新猜测值来帮助我们求解迭代 1 中的 $x$。然后我们必须求解 $y$，并使用 $x$ 和 $z$ 的最新猜测值。请注意，这是雅可比迭代法和高斯-赛德尔方法之间的显著区别所在：在雅可比方法中，我们不会在同一次迭代中使用变量值来相互求解。然而，在高斯-赛德尔方法中，我们确实这样做，这几乎总是能更快地找到解（如果存在解的话）。最后，使用我们在第一次迭代中找到的 $x$ 和 $y$ 来求解迭代 1 中的 $z$。

4.  找到迭代 1 的所有变量值后，进入迭代 2，并使用在迭代 1 中找到的 $y$ 和 $z$ 值来求解 $x$。
5.  继续迭代，直到误差在可接受的范围内。对于编码目的，验证所有方程的右侧是否在误差容限内。

高斯-赛德尔方法用于求解线性方程组。该方法改进了高斯迭代法和雅可比方法。这种改进减少了迭代次数。计算出的值仅在迭代结束时才替换先前的值。因此，高斯-赛德尔方法比高斯方法收敛得快得多。在高斯-赛德尔方法中，获得解所需的迭代次数远少于高斯方法。高斯-赛德尔方程为

$$x_i = \frac{1}{a_{ii}} \left( b_i - \sum_{j=1, j \neq i}^{n} a_{ij} x_j \right)$$

##### 示例 2.11 高斯-赛德尔方法的应用

使用高斯-赛德尔迭代法的近似解来求解以下三个线性代数方程组。

$$5x - 2y + 3z = -1$$
$$-3x + 9y + z = 2$$
$$2x - y - 7z = 3$$

使用 Simulink 和 Python 编程验证高斯-赛德尔迭代法的手动计算结果。

##### 解

将方程整理成以下形式：

$$x = \frac{(-1 + 2y - 3z)}{5}$$
$$y = \frac{(2 + 3x - z)}{9}$$
$$z = \frac{(-3 + 2x - y)}{7}$$

##### 表 2.2
使用高斯-赛德尔迭代法求解例 2.11 中定义的方程组的近似解

| n | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| x | 0.000 | -0.200 | 0.167 | 0.191 | 0.186 | 0.186 |
| y | 0.000 | 0.156 | 0.334 | 0.333 | 0.331 | 0.331 |
| z | 0.000 | -0.508 | -0.429 | -0.422 | -0.423 | -0.423 |

第一次计算与雅可比迭代法相同，作为初始猜测值。

$x = y = z = 0$

$x_1$ 的值基于 $y$ 和 $z$ 的初始猜测值。

$x_1 = -\frac{1}{5} + \frac{2}{5}(0) - \frac{3}{5}(0) = -0.200$

$y$ 的值是通过将新的 $x_1 = -0.200$ 代入 $y$ 的计算中得到的。

$y = \frac{2}{9} + \frac{3}{9}(-0.200) - \frac{1}{9}(0) = 0.156$

在计算 $z$ 时，代入新的 $x, y$ 值。

$z = -\frac{3}{7} + \frac{3}{7}(-0.200) - \frac{1}{7}(0.156) = -0.508$

继续迭代，直到连续的值在三位小数上相同。近似值的序列如表 2.2 所示。该解在较少的迭代次数内收敛。

##### Simulink 求解

使用 Simulink MATLAB 函数的 Simulink 框图如图 2.13 所示，随后是 MATLAB 代码。
以下 MATLAB 程序是嵌入在 Simulink MATLAB 函数中的 MATLAB 代码，利用高斯-赛德尔迭代法求解图 2.13 中给出的方程组。

```
% Example 2.11.
% Gauss-Seidel iteration method
function Res = gauss(A,b)
%This function solves the system of algebraic equations using the
%Gaussian method
```

![](img/beabda459baeca87c7935bd8bfc650c3_81_0.png)

图 2.13 使用 MATLAB 编码的高斯-赛德尔方法并植入 Simulink MATLAB 函数中以求解例 2.11 中定义的线性代数方程组的仿真框图。

```
%Ax=b
%Input: matrix A,column vector b
%Output vector x
n=size(A,1);
b=b(:);%make sure b is a column vector.
nb=n+1;
Ab=[A b];%extended matrix
%Forward process
for i=1:n-1
for j=i+1:n
Ab(j,i:nb)=Ab(j,i:nb)-Ab(j,i)*Ab(i,i:nb)/Ab(i,i);
end
end
%Inverse process
x=zeros(n,1);
x(n)=Ab(n,nb)/Ab(n,n);
for i=n-1:-1:1
x(i)=(Ab(i,nb)-Ab(i,i+1:n)*x(i+1:n))/Ab(i,i);
end
Res = x;
```

##### Python 求解

以下程序是利用高斯-赛德尔方法求解例 2.11 中定义的方程的 Python 代码。

```
##### Example 2.11
##### Gauss Seidel method
f1 = lambda x,y,z:(-1 + 2*y - 3*z)/5
f2 = lambda x,y,z:(2 + 3*x - z)/9
f3 = lambda x,y,z:(-3 + 2*x-y)/7
```

```
##### Tolerance
e = 0.0001
iteration = 0
##### initial values
x0 = y0 = z0 = 0
e1 = e2 = e3 = 1
print("\n n x y z \n")
while e1>e and e2>e and e3>e:
    x1 = f1(x0,y0,z0)
    y1 = f2(x1,y0,z0)
    z1 = f3(x1,y1,z0)
    e1 = abs (x0-x1)
    e2 = abs (y0-y1)
    e3 = abs (z0-z1)
    iteration +=1
    x0 = x1
    y0 = y1
    z0 = z1
    print(f"{iteration:.1f} {x1:.3f} {y1:.3f} {z1:.3f}")
    print (f"\n The value of x = {x1:.3f},y = {y1:.3f},z = {z1:.3f}")
    print(f"\n number of iterations = {iteration}")
```

执行结果

| n | x | y | z |
|---|---|---|---|
| 1.0 | -0.200 | 0.156 | -0.508 |
| 2.0 | 0.167 | 0.334 | -0.429 |
| 3.0 | 0.191 | 0.333 | -0.422 |
| 4.0 | 0.186 | 0.331 | -0.423 |
| 5.0 | 0.186 | 0.331 | -0.423 |

x 的值 = 0.186, y 的值 = 0.331, z 的值 = -0.423
迭代次数 = 5

### 2.6 总结

求解线性方程组是数值计算的基础。二元和三元线性方程组可以通过逐次代入法轻松求解，而一般的线性方程组可以通过三角化和高斯消元法求解。选主元对于高斯消元法的稳定实现至关重要。已有算法和专用软件可用于使用 Simulink 和 Python 求解特定类型的线性方程组。

### 2.7 习题

1. 求以下 2×2 矩阵的行列式：

$$\begin{bmatrix} -4 & 2 \\ -8 & 7 \end{bmatrix}$$

答案：(12)

2. 求以下 $3 \times 3$ 矩阵的行列式：

$$\begin{bmatrix} 6 & 2 & -4 \\ 5 & 6 & -2 \\ 5 & 2 & -3 \end{bmatrix}$$

答案：(6)

3. 使用克拉默法则求解二元方程组的近似解。

$$5x + y = -13$$
$$3x - 2y = 0$$

答案：(-2, -3)

4. 使用克拉默法则求解二元方程组。

$$-2x + 3y = -3$$
$$3x - 4y = 5$$

答案：(3, 1)

5. 使用高斯消元法求解以下两个线性代数方程。

$$-8x - 6y = -2$$
$$2x + 5y = -1$$

答案：(4/7, -3/7)

6. 使用高斯消元法求解以下方程组。

$$-2x + y - z = 8$$
$$-3x - y + 2z = -11$$
$$-2x + y + 2z = -3$$

答案：(0.133, 4.067, -3.667)

7. 使用高斯消元法求解以下方程组。

$$x + y - z = 9$$
$$y + 3z = 3$$
$$-x - 2z = 2$$

答案：(2/3, 7, -4/3)

8. 使用高斯-约当消元法求解以下方程组。

$$-x + 2y = -6$$
$$3x - 4y = 14$$

答案：(2, -2)

9. 使用高斯-雅可比消元法求解以下三个线性代数方程组。

$$2x + y + 2z = 10$$
$$x + 2y + z = 8$$
$$3x + y - z = 2$$

答案：(1, 2, 3)

10. 使用高斯-赛德尔消元法求解以下三个线性代数方程组。

$$x + y + z = 4$$
$$2x - 3y + z = 2$$
$$-x + 2y - z = -1$$

答案：(2, 1, 1)

## 参考文献

1. Kong Q., Siauw T., Bayen A., 2020. *Python Programming and Numerical Methods, A Guide for Engineers and Scientists*, 1st ed., London: Academic Press Inc.


非线性代数方程的求根方法分为区间法和开型法。本章涵盖图形法和区间法，如二分法、试位法和里德法。详细介绍了使用 Simulink 和开源 Python 语言对这些方法进行编程。

### 学习目标

1. 使用图形法确定非线性方程的近似根。
2. 使用二分法计算非线性方程的根。
3. 使用试位法估计非线性方程的近似根。
4. 使用里德法求解非线性方程的根。

### 3.1 引言

大多数求解线性和非线性代数方程根的数值方法都使用重复迭代，产生一系列数字，期望这些数字作为边界逼近根。它需要一个或多个根的初始猜测值作为初始值，然后算法的每次迭代都会产生一个更精确的根的近似值。

非线性方程涉及多个变量。识别非线性方程的方法是观察 $x$ 是否像 $ax$ 中那样单独存在，而是涉及自身的乘积，例如 $x^3 + 3x^2 - 9 = 0$。在这种情况下，$x^3$ 和 $3x^2$ 是非线性项。“闭型”和“开型”方法的区别在于闭型方法使用有界区间。这种方法通常收敛较慢，但如果根存在，总能找到一个根。开型方法通常收敛较快；许多方法在根存在时找不到根。可用的方法需要一个或两个起始值，这些值不一定包围一个根。闭型方法至少生成一个根。根据初始猜测和函数类型，可用的方法有时会导致发散。相比之下，一旦收敛，它们比闭型方法更快，并且收敛迅速。区间法包括图形法、二分法和试位法。以下方程是一组非线性代数方程：

$$\begin{cases} f_1(x_1 \dots x_n) = 0 \\ f_2(x_1 \dots x_n) = 0 \\ \vdots \\ f_n(x_1 \dots x_n) = 0 \end{cases} \right\} = \bar{f}(\bar{x}) \quad (3.1)$$

或

$$\bar{F}(\bar{X}) = \begin{cases} f_1(\bar{x}) \\ \vdots \\ f_n(\bar{x}) \end{cases} = 0 \quad (3.2)$$

其中 $F_1(\bar{X})$ 采用诸如 $(X_1 - \sin X_1) = 0$ 的形式，或

$$x - \sin x = 0, \text{ 且 } x_1 = e^{x_2} \quad (3.3)$$

求解一组非线性代数方程通常很困难。求解一个非线性方程 $f(\alpha) = 0$，即找到根 $(\alpha)$。

### 3.2 图形法

图形法允许直观且可视化地求解简单问题。此方法仅限于两个或三个问题决策变量，因为不可能在图形上展示超过三维的图形。对于任何单变量的笛卡尔方程，给定方程的根是图形与 x 轴相交的位置。现在，如果实际上不容易直接绘制给定方程的图形，对于这样的方程，我们可以将给定方程分成两部分，如下所示。如果给定方程为

$$f(x) = 0$$

我们将函数 $f$ 分成 $f_1$ 和 $f_2$，使得

$$f(x) = f_1(x) - f_2(x)$$

现在，为了找到 $x$ 使得 $f(x) = 0$，我们可以找到 $x$ 使得 $f_1(x) = f_2(x)$。

使用图形法求解方程的步骤：

1.  首先，找到合适的 $x$ 范围，使得给定方程的根位于该范围内。
2.  对于这个选定的范围，使用适当的比例尺绘制 $f_1$ 和 $f_2$ 的图形。
3.  找到这两个图形交点对应的 x 轴上的近似点，该点即为所求的解。

##### 示例 3.1 使用图解法求根

使用图解法，求以下方程的根：

$$f(x) = x^3 - 3x^2 - 3x + 1 = 0$$

使用 Simulink 和 Python 编程，通过图解法求根，以验证手动计算的结果。

##### 解法

将方程拆分为两个部分：

$$f_1(x) = x^3$$
$$f_2(x) = 3x^2 + 3x - 1$$

因此

$$f(x) = f_1(x) - f_2(x) = (x^3) - (3x^2 + 3x - 1)$$

选取合适的 x 值，如表 3.1 所示。根位于 $x = -1$，因为两个函数在该交点处的值相同。

##### Simulink 解法

图 3.1 展示了利用图解法求解示例 3.1 中定义方程的 Simulink 框图。要在示波器中输入 X 和 Y 标签，请选择 Simulink 生成的 X-Y 图，然后在 MATLAB 命令窗口中运行以下命令：

```
set(0,'ShowHiddenHandles', 'on')
set(gcf, 'menubar', 'figure')
```

这些命令将在 X – Y 图形窗口中启用工具栏。用户可以通过 Insert >> X Label 和 Insert >> Y Label 添加坐标轴名称（图 3.2）。

**表 3.1**
不同 x 值下的 f(x) 值

| x | -4 | -3 | -2 | -1 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|---|
| $f_1(x)$ | -64 | -27 | -8 | -1 | 0 | 1 | 8 | 27 | 64 |
| $f_2(x)$ | 35 | 17 | 5 | -1 | -1 | 5 | 17 | 35 | 59 |

![](img/beabda459baeca87c7935bd8bfc650c3_88_0.png)

**图 3.1** Simulink 编程利用图解法求解示例 3.1 中定义的方程。

![](img/beabda459baeca87c7935bd8bfc650c3_88_1.png)

**图 3.2** 使用图解法求解示例 3.1 中定义方程的图形表示。

##### Python 解法

以下程序是生成图 3.3 所示图形的 Python 代码。该图表示了示例 3.1 中定义方程的图解求根法。

```
##### Example 3.1
##### Bisection method
import numpy as np
import matplotlib.pyplot as plt
def f(x):
    y= x**3 - 3*x**2 - 3*x + 1
    return y
def g(x):
    y1 = x**3
    return y1
def h(x):
    y2 = 3*x**2 + 3*x - 1
    return y2
a = -5
b = 5
def bisection(a, b):
    if f(a)*f(b)>0:
        print("no root found")
        return
    c = a
    while ((b-a)>=0.01):
        c = (a +b)/2
        if f(c)==0:
            exit()
        if f(c)*f(a)<0:
            b = c
        else:
            a = c
print("root of of i=", c)
plt.plot(c, f(c), 'ro')
bisection(a, b)
x=np.linspace(-3,3,20)
plt.plot (x, g(x), x, h(x), x, f(x))
plt.grid()
plt.xlabel("x", fontsize = 15)
plt.ylabel("y", fontsize = 15, rotation = 0)
plt.text(-2,20, 'Roots are at the intersections of \n $y_1$ and $y_2$')
plt.text(-2.5,-40, '$y=x^3 - 3x^2 - 3x + 1$')
plt.text(2,30, '$y_1= x^3$')
plt.text(1.2,-2, '$y_2= 3x^2 + 3x - 1$')
```

![](img/beabda459baeca87c7935bd8bfc650c3_89_0.png)

**图 3.3** 使用 Python 编程生成的给定方程图解法求根图。

##### 示例 3.2 高阶方程的求根

使用图解法求以下方程的根。

$f(x) = x^4 - 11x^2 + 2x + 1$

使用 Simulink 和 Python 编程，通过图解法验证手动计算的根。

##### 解法

该函数可以整理为以下形式：

$f_1(x) = x^4$

$f_2(x) = 11x^2 - 2x - 1$

$f(x) = f_1(x) - f_2(x) = (x^4) - (11x^2 - 2x - 1)$

根位于 $x$ 处，满足

$f_1(x) = f_2(x)$

选取合适的 $x$ 值以生成表 3.2 所示的数据。存在两个根，分别位于 $x = -0.22437$ 和 $x = 0.40987$。在这些值处，$f_1(x)$ 和 $f_2(x)$ 之间的差值等于零。

**表 3.2**
不同 $x$ 值下的 $f(x)$ 值

| x | -4 | -3 | -2 | -1 | -0.22437 | 0 | 0.40987 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $f_1(x)$ | 256 | 81 | 16 | 1 | 0.0025 | 0 | 0.0282 | 1 | 16 | 81 | 256 |
| $f_2(x)$ | 183 | 104 | 47 | 12 | 0.0025 | -1 | 0.0282 | 8 | 39 | 92 | 167 |

##### Simulink 解法

Simulink 解法由图 3.4 所示的 Simulink 框图描述。通过双击图 3.5 中显示的示波器。

![](img/beabda459baeca87c7935bd8bfc650c3_91_0.png)

**图 3.4** Simulink 框图表示了通过图解法求解示例 3.2 中给定方程根的方法。

![](img/beabda459baeca87c7935bd8bfc650c3_91_1.png)

**图 3.5** Simulink 生成了示例 3.2 中确定方程的图解求根表示图。

##### Python 解法

以下 Python 代码使用图解求根法求解示例 3.2 中定义的方程。图 3.6 显示了根所在交点的图形。

```
##### Example 3.2
##### Graphical and Bisection method
import numpy as np
import matplotlib.pyplot as plt
def f(x):
    y= x**4-11*x**2+2*x+1
    return y
def g(x):
    y1 = x**4
    return y1
def h(x):
    y2 = 11*x**2-2*x-1
    return y2
a = 0
b = 2
def bisection(a, b):
    if f(a)*f(b)>0:
        print("no root found")
        return
    c = a
    while ((b-a)>=0.0001):
        c = (a +b)/2
        if f(c)==0:
            exit()
        if f(c)*f(a)<0:
            b = c
        else:
            a = c
print("root of of i=", c)
plt.plot(c, f(c), 'ro')
bisection(a, b)
x=np.linspace(-1,1,20)
plt.plot (x, g(x), 'g', x, h(x), 'b', x, f(x), 'r')
plt.grid()
plt.xlabel("x", fontsize = 12)
plt.ylabel("y", fontsize = 12, rotation=0)
plt.text(-0.5,7, 'Roots are at the intersections of \n $y_1$ and $y_2$')
plt.text(-0.75,-10, '$y=x^4-11x^2+2x+1$')
plt.text(-1,5, '$y_1= x^4$')
plt.text(-1,-2, '$y_2= 11x^2-2x-1$')
```

![](img/beabda459baeca87c7935bd8bfc650c3_92_0.png)

**图 3.6** 使用 Python 生成的示例 3.2 中定义方程的图解法求根图。

##### 示例 3.3 二次方程根的图解法

使用手动计算、Python 编程和 Simulink 图形编程，求以下二次方程的根。

$y = x^2 - 4x + 3 = 0$

使用 Simulink 和 Python 编程，通过图解求根法确认手动计算的结果。

##### 手动解法

该方程可以整理为以下形式。

$x^2 - 4x + 3 = 0$

可以分析如下：

$(x - 3)(x - 1) = 0$

因此，根为 1 和 3。

##### Simulink 解法

图 3.7 展示了表示示例 3.3 中定义方程图解求根法的 Simulink 框图。交点代表二次方程的根（图 3.8）。

##### Python 解法

82 使用 Python 和 Simulink 的化学工程数值方法

![](img/beabda459baeca87c7935bd8bfc650c3_94_0.png)

**图 3.7** 利用图解法求解示例 3.3 中声明方程的 Simulink 框图。

![](img/beabda459baeca87c7935bd8bfc650c3_94_1.png)

**图 3.8** Simulink 生成了示例 3.3 中提到的二次方程的图形表示图。

![](img/beabda459baeca87c7935bd8bfc650c3_95_0.png)

**图 3.9** 使用 Python 图解法求解示例 3.3 中描述方程的根。

```
def f(x):
    y = x**2 - 4*x + 3
    return y
def g(x):
    y1 = x**2
    return y1
def h(x):
    y2=4*x - 3
    return y2
a = 2
b = 5
def bisection(a, b):
    if f(a)*f(b)>0:
        print("no root found")
        return
    c = a
    while ((b-a)>=0.01):
        c = (a +b)/2
        if f(c)==0:
            exit()
        if f(c)*f(a)<0:
            b = c
        else:
            a = c
    print("root of of i=", c)
    plt.plot(c, f(c), 'ro')
bisection(a, b)
x=np.linspace(0,5,10)
plt.plot (x, g(x), x, h(x), x, f(x))
plt.grid()
plt.xlabel("x", fontsize = 12)
plt.ylabel("y", fontsize = 12, rotation=0)
plt.text(0.2,20, 'Roots are at the intersections')
plt.text(3.5,-0.5, '$y=x^2-4x+3$')
plt.text(3.8,20, '$y= x^2$')
plt.text(4,12, '$y=4x-3$')
```

##### 示例 3.4 二次方程根的图解法

使用图解法求以下方程的根。

$$y = e^x + x - 3$$

该方程可改写为：

$$e^x = 3 - x$$

存在一个根，其值约为 0.8。请使用 Simulink 和 Python 编程，通过图解法手动验证找到的根。

##### Simulink 解法

图 3.10 是一个 Simulink 模块图，描述了求解示例 3.4 中给定方程根的图解法，其输出显示在图 3.11 中。

##### Python 解法

以下 Python 代码使用图解求根法编程，以寻找示例 3.4 中给定方程的一个根。

```python
##### Example 3.4
import numpy as np
import matplotlib.pyplot as plt
def f(x):
    y = np.exp(x) + x - 3
    return y
def g(x):
    y1 = np.exp(x)
    return y1
def h(x):
    y2 = 3 - x
    return y2
##### interval [a, b]
a = 0
b = 3
def bisection(a, b):
    if f(a)*f(b)>0:
        print("no root found")
        return
    c = a
    while ((b-a)>=0.01):
        c = (a + b)/2
        if f(c)==0:
            exit()
        if f(c)*f(a)<0:
            b = c
        else:
            a = c
    print("The root of the function :", c)
```

![](img/beabda459baeca87c7935bd8bfc650c3_96_0.png)

**图 3.10** 示例 3.4 中定义方程的 Simulink 图解求根法。

![](img/beabda459baeca87c7935bd8bfc650c3_97_0.png)

**图 3.11** Simulink 生成的图解求根法图，用于求解示例 3.4 中定义的方程。

![](img/beabda459baeca87c7935bd8bfc650c3_98_0.png)

**图 3.12** 使用 Python 求解示例 3.4 中定义方程根的图解法。

```python
plt.plot(c, g(c), 'ro')
bisection(a, b)
x=np.linspace(0,2,10)
plt.plot(x, g(x), x, h(x), x, f(x))
plt.grid()
plt.xlabel("x", fontsize = 12)
plt.ylabel("y", fontsize = 12, rotation=0)
plt.text(0.25,4.5,'Roots are at the intersections of'
'\n $y_1=3-x$ & $y_2=e^x$', fontsize = 12)
plt.text(0.75,-1,'$y=e^x+x-3$', fontsize = 12)
plt.text(0.25,0.5, '$y_2=e^x$', fontsize = 10)
plt.text(0.25,3, '$y_1=3-x$', fontsize = 10)
```

程序执行后的绘图如图 3.12 所示。

##### 示例 3.5 图解法求二次方程的根

使用图解求根法求以下方程的根。

$$y = \ln(x) + x - 3$$

使用 Simulink 和 Python 编程求解所定义方程的根。

*解*

根约为 2.208。

##### Simulink 解法

利用示例 3.5 中方程的图解求根法的 Simulink 解法如图 3.13 和图 3.14 所示。

![](img/beabda459baeca87c7935bd8bfc650c3_99_0.png)

**图 3.13** Simulink 图解仿真法，截止时间为五，用于求解示例 3.5 中给定方程的根。

![](img/beabda459baeca87c7935bd8bfc650c3_99_1.png)

**图 3.14** Simulink 生成的图解求根法图，用于确定示例 3.5 中给定方程的根。

##### Python 解法

以下 Python 代码编程实现了图解求根法，以探索示例 3.5 中所需方程的根。

```python
##### Example 3.5
import numpy as np
import matplotlib.pyplot as plt
def f(x):
    y = np.log(x) + x - 3
    return y
def g(x):
    y1 = np.log(x)
    return y1
def h(x):
    y2 = 3 - x
    return y2
##### interval [a, b]
a = 0
b = 5
def bisection(a, b):
    if f(a)*f(b)>0:
        print("no root found")
        return
    c = a
    while ((b-a)>=0.01):
        c = (a + b)/2
        if f(c)==0:
            exit()
        if f(c)*f(a)<0:
            b = c
        else:
            a = c
    print("The root is:", c)
    plt.plot(c, g(c), 'ro')
bisection(a, b)
x=np.linspace(0,5,30)
plt.plot(x, g(x), x, h(x), x, f(x))
plt.grid()
plt.xlabel("x", fontsize = 13)
plt.ylabel("y", fontsize = 13, rotation=0)
plt.text(0.65,2.5,'Roots are at the intersections of'
'\n $y_1=3-x$ & $y_2=ln(x)$', fontsize = 12)
plt.text(1.3,-2, '$y=ln(x)+x-3$', fontsize = 13)
plt.text(4,0.5, '$y_2=ln(x)$', fontsize = 12)
plt.text(0.1,1.5, '$y_1=3-x$', fontsize = 12)
```

结果如图 3.15 所示。

### 3.3 使用区间法求根

该方法适用于单调递增或单调递减的函数（图 3.16）。闭区间法是指在一个区间内存在一个根。在每一步中，该方法都会产生包含根的区间，并且区间稳步缩小。这种方法保证能在区间 [a, b] 内找到一个根。这种技术称为区间法。求解根的步骤如下。

![](img/beabda459baeca87c7935bd8bfc650c3_101_0.png)

**图 3.15** Python 生成的图，表示示例 3.5 中方程的图解求根法。

![](img/beabda459baeca87c7935bd8bfc650c3_101_1.png)

**图 3.16** 数值分析中区间法的图形表示。

1.  找到 $x_l$ 和 $x_u$，使得
    $$f(x_l) \times f(x_u) < 0$$
    这意味着一个根被包含或封闭在括号内。某些函数可能有多个根。
2.  检查 $f(x_m)=0$，如果为真，则这就是根，即 $x_m = \alpha$；如果不是，则检查 $f(x_m) f(x_l) < 0$，如果为真，则
    $$x_u = x_m \text{（用 } x_m \text{ 替换 } x_u \text{），否则 } x_l = x_m \text{ 并用 } x_m \text{ 替换 } x_l$$
3.  区间法是一种简单的技术，用于获得方程 $f(x)=0$ 根的估计值。
4.  它给出了根解的粗略近似。

#### 3.3.1 二分法

二分法是一种求根区间法，其中区间总是被平分。如果函数在某个区间内变号，则将在中点处计算函数值。然后，根的位置被确定为在发生变号的子区间内。二分法需要两个初始猜测值：
$a = x_0$ 和 $b = x_1$，以满足区间条件
$$f(x_0) \cdot f(x_1) < 0$$
要检查某个函数 $f(x)$ 的根，选择一个区间 $[x_0, x_1]$，使得根位于 $x_0$ 和 $x_1$ 之间。

1.  计算 $f(x_0)$ 和 $f(x_1)$。
2.  检查它们是否具有相同的符号。如果是，则它们之间可能没有根，然后退出。
3.  如果它们符号相反，则在两端之间选择一个点 $f(x_i)$。
4.  检查 $f(x_i)$ 的符号，如果它与 $f(x_1)$ 符号相同，则根位于 $x_i$ 和 $x_1$ 之间，因此设置 $x_1 = x_i$。
5.  如果它与 $f(x_0)$ 符号相同，则根位于 $x_i$ 和 $x_0$ 之间，因此设置 $x_0$ 为 $x_i$。
6.  如果 $f(x_i) = 0$，则 $x_i$ 是根。
7.  否则，使用新的 $x_i$ 重复。

二分法的优点：

-   根需要在范围内。
-   它总是收敛的。
-   它只需要计算函数值，不需要导数。

二分法的缺点：

-   与其他方法相比，它收敛缓慢。

##### 示例 3.6 二分法的实现

使用二分法在区间 $[1, 2]$ 上求以下方程的根。
$$f(x) = x^2 - 3$$

当相对分数变化为 $1 \times 10^{-5}$ 时停止。精确根为 $\pm \sqrt{3}$。使用 Simulink 和 Python 编程的二分法验证精确根。

##### 解

现在，计算 $a = 1.0$ 和 $b = 2$ 时的 $f(x)$ 值。

$f(x_0 = 1) = 1^2 - 3 = 1 - 3 = -2 < 0$
$f(x_1 = 2) = 2^2 - 3 = 4 - 3 = 1 > 0$

给定的函数是连续的，根位于区间 $[1, 2]$ 内。下限值为负，上限值为正。设 '$x_i$' 为区间的中点。我们计算 $f(x_0 = 1)$ 和 $f(x_1 = 2)$，第一个猜测值是区间的中点，$x_i = 1.5$，然后我们计算函数 $f(x_i = 1.5)$。

$x_i = \frac{(1+2)}{2} = 1.5$

因此，$x_i$ 处的函数值为

$f(x_i) = f(1.5) = (1.5)^2 - 3 = 2.25 - 3 = -0.75 < 0$

如果 $f(x_i) < 0$，则假设 $a = x_i$；如果 $f(x_i) > 0$，则假设 $b = x_i$。
$f(x_i)$ 为负，因此在后续迭代中，$a$ 被替换为 $x_i = 1.5$。给定函数的其余迭代过程列于表 3.3 中。
因此，我们得到最终区间 $[1.7266, 1.7344]$。所以，$1.7344$ 是近似解。
Simulink 解法如图 3.17 所示。
使用 Simulink 的另一种方式是使用 Simulink 用户定义函数库中的 MATLAB 函数（图 3.18）。
以下程序是嵌入 Simulink MATLAB 函数的 MATLAB 代码。

```matlab
% Example 3.6
% Bisection Method in MATLAB
function y = fcn(a, b)
```

**表 3.3**
使用二分法求解示例 3.6 中方程的结果

| 迭代次数 | a | b | $x_i$ | $f(a)$ | $f(b)$ | $f(x_i)$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 2 | 1.5 | -2 | 1 | -0.75 |
| 2 | 1.5 | 2 | 1.75 | -0.75 | 1 | 0.0625 |
| 3 | 1.5 | 1.75 | 1.625 | -0.75 | 0.0625 | -0.3594 |
| 4 | 1.625 | 1.75 | 1.6875 | -0.3594 | 0.0625 | -0.1523 |
| 5 | 1.6875 | 1.75 | 1.7188 | -0.1523 | 0.0625 | -0.0457 |
| 6 | 1.7188 | 1.75 | 1.7344 | -0.0457 | 0.0625 | 0.0081 |
| 7 | 1.7188 | 1.7344 | 1.7266 | -0.0457 | 0.0081 | -0.0189 |

##### Python 解决方案

以下程序是用于求解示例 3.6 中所示方程的一个根的 Python 代码。

```python
#Example 3.6
##### Our f(x) function
def f(x):
    y = x**2-3
    return y
##### Function to update R
def UpdateBisec(L, U):
    R = (L + U)/2
    return R
##### The Bisection method (BSM) function
def BSM(f, L, U):
    R = UpdateBisec(L, U)
    while abs(f(R)) > 1e-3:
        if f(L) * f(R) < 0:
            U = R
        elif f(U) * f(R) < 0:
            L = R
        elif f(R) == 0:
            return R
        R = UpdateBisec(L, U)
    return R
Root= BSM(f, 0, 5)
print ("The calculated root is =", root)
```

结果：

计算出的根 = 1.732177734375

#### 3.3.2 假位法

假位法或称试位法是一种求根技术，可视为二分法的进阶版本。试位法是一种用于估算多项式根的数值方法。该方法用值 $x$ 替代二分法中的中点，作为根 $f(x)$ 的新近似值。（图 3.19）。

$$x_{i+1} = \frac{x_i f(x_{i-1}) - x_{i-1} f(x_i)}{f(x_{i-1}) - f(x_i)}$$

##### 示例 3.7 试位法

使用试位法在区间 [0,1] 内求解以下方程，精确到小数点后三位。

$$f(x) = x^3 - 4x + 1$$

使用 Simulink 和 Python 编程验证试位法的手算结果。

##### 解答

首先计算函数在 0 和 1 处的值。

$$f(0) = 0^3 - 4(0) + 1 = 1$$
$$f(1) = (1)^3 - 4(1) + 1 = -2$$

由于 $f(0)$ 的值为正，$f(1)$ 的值为负，因此根位于 0 和 1 之间。

$$x_1 = \frac{af(b) - bf(a)}{f(b) - f(a)} = \frac{0(-2) - 1(1)}{-2 - 1} = 0.333$$
$$f(x_1) = (0.333)^3 - 4(0.333) + 1 = -0.2962$$

由于该值为负，根位于 $a$ 和 $x_1$ 之间，$x_1$ 将替代 $b$。

$$x_2 = \frac{af(x_1) - x_1f(a)}{(f(x_1) - f(a))}$$

代入数值

$$x_2 = \frac{0(-0.2962) - 0.333(1)}{-0.296 - 1} = 0.2571$$
$$f(x_2) = (0.2571)^3 - 4(0.2571) + 1 = -0.0115$$

由于 $f(x_2)$ 的值为负，根位于 $a$ 和 $x_2$ 之间，因此，

$$x_3 = \frac{af(x_2) - x_2f(a)}{(f(x_2) - f(a))}$$

代入计算

$$x_3 = \frac{0(-0.0115) - 0.2571(1)}{(-0.0115 - 1)} = 0.2541$$

计算 $f(x_3)$

$$f(x_3) = (0.2541)^3 - 4(0.2541) + 1 = 0.0001$$

由于该值为正，根位于 $x_2$ 和 $x_3$ 之间

$$x_4 = \frac{x_3 f(x_2) - x_2 f(x_3)}{f(x_2) - f(x_3)}$$

代入并计算 $x_4$

$$x_4 = \frac{0.2541(-0.0115) - 0.2571(0.0001)}{-0.0115 - 0.0001} = 0.2541$$

图 3.20 展示了使用代数约束求解示例 3.7 所需方程根的 Simulink 框图。

另一种方法是使用 Simulink 库中内置的 MATLAB 函数来编程实现试位法。图 3.21 所示的 Simulink 框图描述了示例 3.7 的解法。

以下程序是与使用试位法求解示例 3.7 中所述方程的 MATLAB 函数相关的 MATLAB 代码。

**图 3.20** 使用“代数约束”的 Simulink 框图，表示求解示例 3.7 中所需方程根的解法。

**图 3.21** 用于求解示例 3.7 中所需方程的试位法。

```matlab
%Example 3.7
%Using False Position Method
% Find out the root of a function
function y = fcn(a, b)
% within the interval [a, b]
x0=a;
x1=b;
tol=0.001;
n=100;
f=@(x)x^3-4*x + 1;
y0=f(x0);
y1=f(x1);
i=1;
while i<=n
    x=x1-y1*(x1-x0)/(y1-y0);
    if abs(x-x1)<tol
        disp('Root of function:');
        disp(x);
        break
    end
    i=i+1;
    y=x^3-4*x + 1;

    if y0*y1<0
        x0=x;
        y0=y;
    else
        x1=x;
        y1=y;
    end
end
y = x1;
```

##### Python 解决方案

以下程序是使用试位法的 Python 代码，表示示例 3.5 中定义的方程的解。

```python
##### Example 3.7
##### False Position method (FPM)
##### import numpy as np
##### Our f(x) function
def f(x):
    y = x**3 - 4*x +1
    return y
##### Function to update R
def UpdateFalseP(f, L, U):
    R = U - (f(U) * (L - U))/(f(L) - f(U))
    return R
##### The False Position method function
def FPM(f, L, U):
    R = UpdateFalseP(f, L, U)
    while abs(f(R)) > 1e-3:
        if f(L) * f(R) < 0:
            U = R
        elif f(U) * f(R) < 0:
            L = R
        elif f(R) == 0:
            return R
        R = UpdateFalseP(f, L, U)
    return R
Root = FPM(f, 0, 1)
print ("\n The calculated root = ", Root)
```

输出

计算出的根 = 0.2542021166217058

#### 3.3.3 里德法

在数值分析中，里德法是里德于 1979 年提出的一种求根算法。里德法是一种基于试位法的求根过程，它使用指数函数来拟合给定在 $x_0$ 和 $x_1$ 之间的函数。用于确定方程 $f(x)=0$ 根的里德算法如下：

1.  假设 $x_0$ 和 $x_1$ 的合适猜测值作为适当的区间端点，函数在该区间内必须具有不同的符号。

$$f(x_0) \times f(x_1) < 0$$

2.  找到中点 $u$，使得

$$u = \frac{x_0 + x_1}{2}$$

3.  找到根的新近似值

$$x_2 = \frac{x_0 + x_1}{2} + \frac{x_1 - x_0}{2} \cdot \frac{\sin |f(x_0) - f(x_1)| f(u)}{\sqrt{f^2(u) - f(x_0) f(x_1)}}$$

4.  如果 $x_2$ 达到收敛条件，则停止。

5.  否则，使用旧值分配新的 $x_0$ 和 $x_1$，其中区间的端点为 $x_2$。

6.  重复循环直到收敛（图 3.22）。

##### 示例 3.8 应用里德数值方法

使用里德法在区间 [0.0,0.5] 内求解以下方程。

$$f(x) = x^3 - 4x + 1$$

使用 Simulink 和 Python 编程验证里德法的手算结果。

##### 解答

1.  假设 $x_0 = 0$ 和 $x_1 = 0.5$ 的合适猜测值作为适当的区间端点，函数在该区间内必须具有不同的符号。

$$f(x_0) \times f(x_1) < 0$$
$$f(x_0) = f(0) = 1$$
$$f(x_1) = f(0.5) = -0.875$$

因此，

$f(x_0) \times f(x_1) = 1 \times (-0.875) = -0.875 < 0$

2.  找到中点 $u$，使得

$u_1 = \frac{x_0 + x_1}{2} = \frac{0 + 0.5}{2} = 0.25$

3.  找到根的新近似值

$x_2 = \frac{x_0 + x_1}{2} + \frac{x_1 - x_0}{2} \cdot \frac{\sin|f(x_0) - f(x_1)| f(u_1)}{\sqrt{f^2(u) - f(x_0) f(x_1)}}$

代入数值，

$x_2 = \frac{0 + 0.5}{2} + \frac{0.5 - 0}{2} \cdot \frac{\sin|1 + 0.875| 0.0156}{\sqrt{0.0156^2 - 1(-0.875)}} = 0.254175$

新区间应取决于 $f(x_1) f(x_2) < 0$，且 $x_2$ 应为区间的端点，

$f(x_0) = f(0) = 1$
$f(x_1) = f(0.5) = -0.875$
$f(x_2) = f(0.25417) = -0.00028$

由于新值 ($x_2$) 接近零，它被视为方程的一个根。

##### Simulink 解法

图 3.23 展示了利用 Simulink MATLAB 函数求解示例 3.8 中定义方程的里德数值方法的 Simulink 图形化编程。以下 MATLAB 代码实现了里德技术。

以下程序描述了与用于求解示例 3.6 中指定方程的 MATLAB 函数相关的里德法 MATLAB 代码。

```matlab
%Example 3.8
%Using Ridders Method
% Find out the root of a function
function root = riddler(a, b)
    xl=a;
    xh=b;
    func=@(x)x^3-4*x + 1;
    fl=func(a);
```

### 3.4 总结

图解法是估算方程 $f(x)=0$ 根的一种直接方法。我们可以通过绘制函数 $f(x)=0$ 的图像，并观察其与 $x$ 轴的交点来近似求得根。区间法基于中值定理，而二分法是区间法中的一种求根方法。二分法通过每次迭代以一个恒定因子减小误差，这被称为线性收敛。Ridders 方法是一种基于试位法的求根算法，它使用指数函数来逐步逼近连续函数的根。

### 3.5 习题

1.  使用图解法，求下列二阶方程的根。
    $$y = x^2 - 4x + 3$$
    答案：(1, 3)

2.  使用二分法，在区间 [1, 2] 内确定给定方程的根。
    $$f(x) = x^2 - 3$$
    答案：(1.7344)

3.  使用二分法，在区间 [1, 4] 内求解下列非线性方程。
    $$f(x) = x^2 + 2x - 8$$
    答案：(1.75)

4.  使用试位法，在区间 [0, 2] 内求下列非线性方程的解。
    $$f(x) = x^3 - x - 1$$
    答案：(1.325)

5.  使用二分法，在区间 [1, 2] 内求下列非线性方程的根。
    $$f(x) = x^3 - 5$$
    答案：(1.71)

6.  考虑在区间 [3, 4] 内使用试位法求下列非线性方程的根。
    $$f(x) = e^{-x} (3.2 \sin(x) - 0.5 \cos(x))$$
    答案：(3.2969)

7.  使用试位法求非线性方程的根。在区间 [2.5, 4] 内进行三次迭代以估计根。
    $$x^3 - 6x^2 + 11x - 6 = 0$$
    答案：(3)

8.  使用图解法求下列方程的根。
    $$f(x) = e^x - \sin(x) = 0$$

9.  使用图解法求下列方程的根。
    $$f(x) = x + \ln(x) = 0$$

10. 使用图解法，在区间 [-1 1] 内求下列方程的根。
    $$f(x) = x^2 - \tan(x) = 0$$

## 参考文献

1.  William, H. Press, Saul A. Teukolsky, William T. Vetterling, and Brian P. Flannery, 2007. *Numerical Recipes 3rd Edition: The Art of Scientific Computing*. London: Cambridge University Press.

## 4 求解非线性方程组的开放数值方法

当一个方程中包含未知量的次数高于1的项时，该方程被称为非线性方程。有多种方法可用于数值求解非线性方程组，其中牛顿法是求解非线性方程组最可行的方法。本章研究了开放的求根方法，如代入法、不动点迭代法、牛顿-拉夫森（NR）法、割线法和穆勒法。

### 学习目标

1.  使用代入法求解联立方程。
2.  利用不动点迭代法求解形如 $f(x)=0$ 的方程。
3.  采用NR法进行方程的数值求解。
4.  应用割线法进行求根。
5.  应用穆勒法求解形如 $f(x)=0$ 的方程。

### 4.1 引言

非线性代数方程是数学的一个分支。非线性方程组是由两个或多个变量组成的两个或多个方程的系统，其中至少包含一个非线性方程。任何不能写成以下形式的方程都被认为是非线性的 [1]。
$$Ax + By + C = 0 \quad (4.1)$$

数值方法可以解决复杂非线性方程中的根探索问题，并且有多种不同的方法可用于求解非线性方程。本章介绍了开放的数值方法，包括代入法、割线法、不动点迭代法、NR法和穆勒法。

非线性方程示例：

1.  一维方程
    $$x^2 - 6x + 9 = 0 \quad (4.2)$$
    $$x - \sin(x) = 0 \quad (4.3)$$

2.  二维方程
    $$(1 - x)y^2 - x^3 = 0 \quad (4.4)$$
    $$y^2 + x^2 - 1 = 0 \quad (4.5)$$

开放方法不限制根被困在一个封闭区间内。因此，它们不如区间法稳健，并且可能会发散，与封闭方法相比更难获得。最常用的是牛顿法、割线法和穆勒法。

### 4.2 代入法

先前用于求解线性方程的代入法仍然可以用于非线性方程组。我们解一个方程得到一个变量，然后将结果代入第二个方程以求解另一个变量。代入法包括三个步骤：

1.  解一个方程得到其中一个变量。
2.  将此表达式代入另一个方程并求解。
3.  将值重新代入原方程以找到对应的变量。

假设我们有以下代数方程，并希望使用代入法求解这两个代数方程：
$$y - 2x = 8 \quad (4.6)$$
$$y = 5 - x \quad (4.7)$$

1.  解第一个方程求 y。
    $$y = 8 + 2x \quad (4.8)$$

2.  将此表达式代入第二个方程。
    $$(8 + 2x) = 5 - x \quad (4.9)$$

3.  整理。
    $$8 - 5 = -2x - x = -3x \quad (4.10)$$
    $$3 = -3x \quad (4.11)$$
    $$x = -1$$

4.  将 $x = -1$ 的值重新代入第一个方程以找到对应的 $y$ 值。
    $$y - 2x = 8 \quad (4.12)$$
    $$y - 2(-1) = 8 \quad (4.13)$$
    $$y = 6$$

##### 示例 4.1 应用代入法

使用代入法求解以下两个方程。
$$y = x + 1$$
$$y = x^2 + 1$$

使用 Simulink 和 Python 编程支持手动计算。

*解*

求解 $x$
$$x = y - 1$$

代入第二个方程求解 $y$
$$y = (y - 1)^2 + 1$$

简化
$$y = y^2 - 2y + 2$$

整理
$$0 = y^2 - 3y + 2$$

因式分解
$$(y - 2)(y - 1) = 0$$

求解 $y$，得到 $y = 1$ 和 $y = 2$。
将每个 $y$ 值代入第一个方程以找到 $x$ 的值。
对于 $y = 1$，
$$x - 1 = -1$$
$$x = 0$$
对于 $y = 2$，
$$x - 2 = -1$$
$$x = 1$$

因此，解为 $(0,1)$ 和 $(1,2)$。

##### Simulink 解

图 4.1 展示了使用从 Simulink/User-Defined Functions 库 [2] 拖出的 MATLAB 函数构建的 Simulink 框图。MATLAB 代码与该 MATLAB 函数相关联。该 MATLAB 函数连接到两个端口，分别表示下界和上界根边界 a 和 b。输出端口连接到一个 Display 模块，显示所选区间内的根值。而图 4.2 展示了示例 4.1 中两个方程的绘图，两条曲线的交点代表方程的根（$x = 1$）。

MATLAB 代码将示例 4.1 的 Simulink 函数嵌入如下：

```matlab
% Example 4.1 Graphical method
function R = fcn(a, b)
R1=0;
for x = a:b
    y1 = x+1;
    y2 = x.^2+1;
    if abs(y2-y1)<0.001
        R1= x;
    end
end
x= linspace(a, b);
y1 = x+1;
y2 = x.^2+1;
plot (x, y1,'b', x, y2,'r', 'LineWidth', 1.5)
txt1 = '\leftarrow y_1 = x+1';
txt2 = '\leftarrow y_2 = x^2+1';
text(-0.8,0,txt1,'FontSize', 15);
text(-0.8,2.1,txt2,'FontSize', 15);
ylabel('y_1, y_2');
xlabel ('x');
grid on;
R=R1;
```

##### Python 解决方案

以下程序是用于求解示例 4.1 中定义的两个非线性代数方程的 Python 代码。运行该程序可得到两个根的如下值 [3]。

```python
##### Example 4.1
##### importing library sympy
from sympy import symbols, Eq, solve

##### defining symbols used in equations
##### or unknown variables
x, y = symbols('x, y')

##### defining equations
eq1 = Eq((x-y), -1) # x-y =1
eq2 = Eq((y-x**2), 1) # y-x^2=1

##### solving the equation
print("Values of 2 unknown variables are as follows:")

print(solve((eq1, eq2), (x, y)))
```

结果如下：

```
Values of 2 unknown variables are as follows:
[(0, 1), (1, 2)]
```

### 4.3 不动点迭代法

不动点迭代法是一种用于通过不动点迭代寻找根的数值分析技术。该方法频繁使用不动点概念来计算给定方程的解。不动点是函数 $f$ 中满足 $f(x) = x$ 的点。给定的函数通过代数变换转化为 $f(x) = x$ 的形式；例如，假设一个函数 $f(x) = 0$，将 $x$ 重写为 $x_{n+1} = x_n$ 的形式。将左侧标记为 $x_{n+1}$，右侧标记为 $x_n$，选择 $x_1$，并将其代入方程。重复迭代直到收敛，如图 4.3 的图形表示所示。

不动点迭代法采用不动点原理，通过重复逼近来计算所需方程的解。它是函数 $g(x)$ 定义域中的一个点。在不动点迭代技术中，所需函数通过代数转换为 $g(x) = x$ 的形式。

考虑求解方程：$f(x) = 0$。将方程设为 $x = g(x)$。选择 $g(x)$ 使得：

$|g'(x)| < 1$ 在 $x = x_o$ 处 (4.14)

其中 $x_o$ 是初始猜测值，称为不动点迭代法。然后应用由下式给出的逐次逼近迭代方法

![](img/beabda459baeca87c7935bd8bfc650c3_121_0.png)

**图 4.3** 不动点迭代法的图形表示。

即

$x_1 = g(x_o), x_2 = g(x_1)$ (4.16)

遵循以下方法：

- 1. 选择初始值 $x_o$。找到 $x = a$ 和 $x = b$ 的值，其中 $f(a) < 0$ 且 $f(b) > 0$。$x_o$ 的值是 $a$ 和 $b$ 值的平均值。
- 2. 将给定方程表示为 $x = g(x)$ 的形式，使得：
  $g'(x) < 1$ 在 $x = x_o$ 处 (4.17)
- 3. 应用逐次逼近
  $x_n = g(x_{n-1})$ (4.18)

对于连续函数 $f(x) = 0$，将存在一个收敛到近似解的序列 $x_n$。

##### 示例 4.2 不动点迭代法的应用

使用不动点迭代法，求以下方程的第一个近似根，精确到四位小数。

$f(x) = 2x^3 - 2x - 5 = 0$

使用 Simulink/MATLAB 和 Python 编程实现的不动点迭代法来支持手动计算。

##### 解决方案

1. 遵循求解方法找到 $x_o$ 的值，为此我们必须找到 $a$ 和 $b$，使得 $f(a) < 0$ 且 $f(b) > 0$。
设 $a = 0$，$f(0) = -5$，$f(0) < 0$，且 $b = 2$，$f(2) = 7$，$f(b) > 0$

2. 找到 $g(x)$ 使得
$$|g'(x)| < 1 \text{ 在 } x = x_o \text{ 处}$$

由给定函数 $2x^3 - 2x - 5$，
$$x^3 = \frac{2x + 5}{2} \rightarrow x = \left(\frac{2x + 5}{2}\right)^{1/3} = g(x)$$

为求 $x_o$，
$$g'(x) = \frac{1}{3}\left(\frac{2x + 5}{2}\right)^{-2/3} < 1$$

求解
$$|g'(x)| = \left|\frac{1}{3}\left(\frac{2x + 5}{2}\right)^{-\frac{2}{3}}\right| < 1$$

$x = 1.5$ 满足 $|g'(x)| < 1$
应用迭代方法（表 4.1），
$x_n = g(x_{n-1})$，对于 $n = 1$ 到 $6$
从 $x_o = 1.5$ 开始
通过不动点迭代法得到的 $f(x)$ 的近似根为 $1.6006$。

**表 4.1**
使用不动点迭代法求解示例 4.2 中的方程

| n | g(x) | x |
|---|---|---|
| 1 | $\left[\frac{2(1.5) + 5}{2}\right]^{1/3}$ | 1.5874 |
| 2 | $\left[\frac{2(1.5874) + 5}{2}\right]^{1/3}$ | 1.5989 |
| 3 | $\left[\frac{2(1.5989) + 5}{2}\right]^{1/3}$ | 1.60037 |
| 4 | $\left[\frac{2(1.60037) + 5}{2}\right]^{1/3}$ | 1.60057 |
| 5 | $\left[\frac{2(1.60057) + 5}{2}\right]^{1/3}$ | 1.60059 |
| 6 | $\left[\frac{2(1.60059) + 5}{2}\right]^{1/3}$ | 1.600597 |

![](img/beabda459baeca87c7935bd8bfc650c3_123_0.png)

**图 4.4** Simulink 程序使用不动点迭代数值分析方法求解示例 4.2 中的所需方程。

##### Simulink 解决方案

图 4.4 展示了求解示例 4.2 的 Simulink 框图。与 MATLAB 函数（位于 Simulink/用户定义函数中）相关的 MATLAB 代码涉及三个端口：起始点 ($x_o$)、迭代次数 ($n_{iter}$) 和允许误差 (err)。函数的输出端口连接到显示块，显示所需方程的根。

以下程序是使用不动点迭代法求解非线性代数方程的 MATLAB 代码。以下 MATLAB 代码被植入到 Simulink MATLAB 函数中。

```matlab
% Example 4.2
function Res = fcn(x0,n_iter, err)
g = @(x) ((2*x + 5)/2)^(1/3);
p0 = x0; %enter initial approximation
n = n_iter; % enter no. of ierations
tol = err; %tolerance
i = 1;
p=0;
while i <= n
    p = g(p0);
    if abs(p-p0) < tol
        break;
    else
        i = i+1;
        p0 = p;
    end
end
Res = p;
```

##### Python 解决方案

以下 Python 代码被编程用于利用不动点迭代法求解示例 4.2 中指定的方程。

```python
##### Example 4.2 Fixed Point Iteration Method
##### input the following data
x0 = 1.5 #Enter Guess
e = 0.0001 #Tolerable Error
N = 6     #Maximum Number of Steps
##### The required function
def f(x):
    return 2*x**3-2*x -5
##### Re-writing f(x)=0 to x = g(x)
def g(x):
    return ((2*x + 5)/2)**(1/3)
##### Implementing Fixed Point Iteration Method
print('\n\n=== Fixed Point Iteration Method ===\n')
def fp(x0, e, N):
    i = 1
    flag = 1
    condition = True
    while condition:
        x1 = g(x0)
        print('%d x1 = %0.6f f(x1) = %0.6f' % (i, x1, f(x1)))
        x0 = x1
        i = i + 1
        if i > N:
            flag=0
            break
        condition = abs(f(x1)) > e
if flag==1:
    print('\nThe required root is: %0.8f' % x1)
else:
    print('\nNot Convergent.')

##### Starting Fixed point iteration method
res= fp(x0,e, N)
```

##### 执行

运行 Python 程序产生如下结果，其中 $f(x_1)$ 的值接近零，且两个连续值之间的差异非常小。

```
=== Fixed Point Iteration Method ===
1 x1 = 1.587401 f(x1) = -0.174802
2 x1 = 1.598880 f(x1) = -0.022957
3 x1 = 1.600375 f(x1) = -0.002991
4 x1 = 1.600569 f(x1) = -0.000389
5 x1 = 1.600595 f(x1) = -0.000051
The required root is: 1.60059476
```

##### 示例 4.3 不动点迭代的应用

使用不动点迭代法求以下非线性代数方程的根。

$$x^2 - x - 1 = 0$$

使用 Simulink 和 Python 编程实现的不动点迭代法来支持手动计算。

##### 解决方案

重新排列方程使得 $x = \dots$

$$x = 1 + \frac{1}{x}$$

将左侧标记为 $x_{n+1}$，右侧标记为 $x_n$

$$x_{n+1} = 1 + \frac{1}{x_n}$$

选择

$$x_1 = 2$$

$$x_1 = 1 + \frac{1}{2} = 1.5$$

$$x_2 = 1 + \frac{1}{x_1} = 1 + \frac{1}{1.5} = 1.666$$

重复

$$x_3 = 1 + \frac{1}{x_2} = 1 + \frac{1}{1.5} = 1.666$$

$$x_4 = 1 + \frac{1}{x_3} = 1 + \frac{1}{1.666} = 1.6$$

$$x_5 = 1 + \frac{1}{x_4} = 1 + \frac{1}{1.6} = 1.625$$

$$x_6 = 1 + \frac{1}{x_5} = 1 + \frac{1}{1.625} = 1.6125$$

![](img/beabda459baeca87c7935bd8bfc650c3_126_0.png)

**图 4.5** 利用不动点迭代法求解示例 4.3 中指定方程的 Simulink 框图。

常量块显示初始猜测值 ($x_0$)，出口端口连接到显示块，显示计算出的根的数值。
以下程序是为 MATLAB 中的不动点迭代法编写的 MATLAB 代码。该代码放置在 Simulink MATLAB 函数中。

```matlab
% Example 4.3
% Fixed point iteration method
function y =fcn(x0)
x=x0;
TOL = 0.001;
N = 100;
% set the iteration index
i=1;
err = 1;
% Start the iteration
while (i<N && err>TOL)
    i = i +1;
    x = 1 + 1/x;
    err = abs (x-1-1/x);
end
% display the results
y=x;
```

使用 Simulink 的另一种方法是利用 Simulink/数学操作库中的代数约束块以及其他所需块，如图 4.6 所示。连接块后，该图表示示例 4.3 中指定方程的解。必须相应地更改初始猜测值；双击“代数约束”块，将初始猜测值设置为 2，即可得到根值 1.618。

##### Python 解决方案

以下 Python 程序使用不动点迭代法求解例 4.3。程序执行结果紧随其后。

```python
##### 例 4.3 不动点迭代法
import numpy as np
import matplotlib.pyplot as plt
def f(x):
    return x*x - x -1
##### 输入部分
x0 =1.5 # 输入猜测值
e = 0.0001 # 允许误差
N = 100 # 最大步数

##### 将 f(x)=0 重写为 x = g(x)
def g(x):
    return (x+1)/x
##### 实现不动点迭代(FIP)法
def FIP(x0, e, N):
    print('\n\n*** 不动点迭代 ***')
    step = 1
    flag = 1
    condition = True
    while condition:
        x1 = g(x0)
        print('迭代-%d, x1 = %0.6f 且 f(x1) = %0.6f' % (step, x1, f(x1)))
        x0 = x1
        step = step + 1
        if step > N:
            flag=0
            break
        condition = abs(f(x1)) > e
    if flag==1:
        print('\n所需根为: %0.8f' % x1)
        plt.plot (x1,0, 'ro')
        plt.text(x1,-0.5, '根')
    else:
        print('\n未收敛。')

##### 启动不动点迭代法
res=FIP(x0,e, N)
x=np.linspace(0,3,20)
plt.plot(x, f(x), x, x, 'r')
plt.xlabel('x', fontsize = 15)
plt.ylabel ('y', fontsize = 15)
plt.grid(True)
```

运行 Python 程序后，你应该得到以下结果和图 4.7 所示的图形。

```
*** 不动点迭代 ***

迭代-1, x1 = 1.666667 且 f(x1) = 0.111111
迭代-2, x1 = 1.600000 且 f(x1) = -0.040000
迭代-3, x1 = 1.625000 且 f(x1) = 0.015625
迭代-4, x1 = 1.615385 且 f(x1) = -0.005917
迭代-5, x1 = 1.619048 且 f(x1) = 0.002268
迭代-6, x1 = 1.617647 且 f(x1) = -0.000865
迭代-7, x1 = 1.618182 且 f(x1) = 0.000331
迭代-8, x1 = 1.617978 且 f(x1) = -0.000126
迭代-9, x1 = 1.618056 且 f(x1) = 0.000048

所需根为: 1.61805556
```

### 4.4 牛顿-拉弗森法

牛顿-拉弗森法用于寻找实值函数 (f(x) = 0) 的近似根。该方法使用一个连续且可微的函数，该函数可以用一条直线切线来近似，如图 4.8 所示。我们对期望的根进行初始猜测。

找到点 $a$ 和 $b$，使得 $a < b$，且 $f(a) \cdot f(b) < 0$。牛顿-拉弗森法在 $x = x_o$ 处找到函数 $f(x)$ 的切线，并将其外推以与 $x$ 轴相交得到 $x_1$。该交点代表对根的新近似，重复此过程直到获得收敛。

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} \quad (4.19)$$

使用牛顿-拉弗森法求根的步骤：

1.  找到点 $a$ 和 $b$，使得 $a < b$ 且 $f(a) \cdot f(b) < 0$。
2.  选择一个区间 $[a, b]$，根存在于其中。
3.  求 $f(x_o)$ 和 $f'(x_o)$。
4.  求 $x_1$，使得
$$x_1 = x_o - \frac{f(x_o)}{f'(x_o)} \quad (4.20)$$
5.  如果 $f(x_1) = 0$，则 $x_1$ 是精确根，否则 $x_0 = x_1$。
6.  重复步骤 3 和 4，直到 $f(x_i) = 0$，或 $f(x_i)$ 达到所需精度。

##### 例 4.4 牛顿-拉弗森法求解单变量多项式方程

使用牛顿-拉弗森法求以下二次方程的根。
$$f(x) = x^3 - x - 1 = 0$$

通过 Simulink 和牛顿-拉弗森法的 Python 编程来验证手动求根。

##### 解答

函数 $f(x)$，

$f(x) = x^3 - x - 1$

$f(x)$ 的斜率是 $f'(x)$，

$f'(x) = 3x^2 - 1$

找到根所在的区间。尝试不同的 $x$ 值，直到函数 $f(x)$ 得到连续的负号和正号。

| $x$ | 0 | 1 | 2 |
|---|---|---|---|
| $f(x)$ | -1 | -1 | 5 |

根位于区间 1 和 2 之间。第一个初始猜测值为

$x_o = \frac{1+2}{2} = 1.5$

第一次迭代

$x_1 = x_o - \frac{f(x_o)}{f'(x_o)} = 1.5 - \frac{1.5^3 - 1.5 - 1}{3*(1.5)^2 - 1} = 1.5 - \frac{0.87}{5.7} = 1.35$

重复迭代，直到 $x_i$ 的值几乎恒定，如表 4.2 所示。近似根为 1.3247。

##### Simulink 解决方案

使用 Simulink，可以通过两种方式找到根：第一种是使用“代数约束”模块以及其他所需模块，如乘法、常数、求和和显示，如图 4.9 所示。第二种方法使用 Simulink 用户定义函数库中的“Matlab 函数”模块（图 4.10）。MATLAB 函数需要编写实现牛顿-拉弗森法的 MATLAB 代码。与 MATLAB 函数相关的 MATLAB 程序利用了牛顿-拉弗森法。

###### 表 4.2
使用牛顿-拉弗森法求解例 4.4 中给定方程的根

| 序号 | $x_o$ | $f(x_o)$ | $f'(x_o)$ | $x_i$ |
|---|---|---|---|---|
| 1 | 1.5 | 0.875 | 5.75 | 1.3478 |
| 2 | 1.3478 | 0.10068 | 4.44991 | 1.3252 |
| 3 | 1.3252 | 0.00206 | 4.26847 | 1.3247 |
| 4 | 1.3247 | 0 | 4.26463 | 1.3247 |

Open Numerical Methods

119

```matlab
% 例 4.4
function y = fcn(x, x_old)
%x = 初始猜测值;
%x_old = 上一个 x;
iter = 0;
while abs(x_old-x) > 10^-3 && x ~= 0
    x_old = x;
    x = x - (x^3- x-1)/(3*x^2-1);
    iter = iter + 1;
end
y=x;
```

##### Python 解决方案

以下程序是使用牛顿-拉弗森法求解例 4.4 中二次方程的 Python 代码。程序之后是执行结果。

```python
##### 例 4.4
##### 牛顿-拉弗森法
##### 函数为 x^3- x -1
def func(x):
    return x**3- x -1
##### 上述函数的导数
def derivFunc(x):
    return 3 * x**2-1
##### 求根函数
def newtonRaphson(x):
    h = func(x) / derivFunc(x)
    while abs(h) >= 0.0001:
        h = func(x)/derivFunc(x)

        # x(i+1) = x(i) - f(x) / f' (x)
        x = x - h
    print (" ")
    print("根的值为: ", "%.4f"% x)
##### 测试上述程序的驱动程序
x0 = 5 # 假设的初始值
newtonRaphson(x0)
```

执行结果：

根的值为: 1.3247

##### 例 4.5 牛顿-拉弗森法的应用

使用牛顿-拉弗森法求解以下二次非线性代数方程的根，初始猜测值为 4。

$$f(x)=x^2-7$$

通过 Simulink 和牛顿-拉弗森法的 Python 编程来验证手动求根。

###### 表 4.3
使用牛顿-拉弗森法求解例 4.5

| 序号 | $x_o$ | $f(x_o)$ | $f'(x_o)$ | $x_i$ |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 4.00000 | 9.00000 | 8.00000 | 2.87500 |
| 2 | 2.87500 | 1.26560 | 5.75000 | 2.65489 |
| 3 | 2.65489 | 0.04844 | 5.30978 | 2.64577 |
| 4 | 2.64577 | 0.0000832 | 5.29153 | 2.64575 |

##### 解答

非线性代数方程的导数：

$$f'(x) = 2x$$

使用牛顿-拉弗森法，第一次迭代（从 $x = 4$ 开始）：

$$x_1 = x_o - \frac{f(x_o)}{f'(x_o)} = 4 - \frac{4^2 - 7}{2(4)} = 4 - \frac{9}{8} = 2.875$$

第二次迭代使用新的 $x_1 = 2.875$

$$x_2 = x_1 - \frac{f(x_1)}{f'(x_1)} = 2.875 - \frac{2.875^2 - 7}{2(2.875)} = 2.875 - \frac{1.266}{5.75} = 2.655$$

重复迭代，直到 $x_i$ 的值几乎恒定，如表 4.3 所示。该表显示，经过四次迭代后，值 2.64575 是其中一个根的近似值。

##### Simulink 解决方案

图 4.11 是利用牛顿-拉弗森法求解例 4.5 所需方程的 Simulink 框图。MATLAB 代码包含了 MATLAB 函数模块，如下所示。
以下内置于 MATLAB 函数模块中的 MATLAB 代码是按照牛顿-拉弗森法编程的，用于求解例 4.5 中指定的方程。

```matlab
%例 4.5
function y = fcn(x, x_old)
%x = 初始猜测值;
%x_old = 上一个 x;
iter = 0;
while abs(x_old-x) > 10^-3 && x ~= 0
    x_old = x;
    x = x - (x^2-7) / (2*x);
    iter = iter + 1;
end
y=x;
```

### 4.5 多元牛顿-拉弗森法

多元牛顿-拉弗森法是单变量方法的直接扩展。单变量方法求解形如 $f(x) = 0$ 的单个方程，而多元版本则求解形如以下形式的多个方程组成的方程组：

$f_1(x_1, x_2, x_3, \dots, x_{n-1}, x_n) = 0$
$f_2(x_1, x_2, x_3, \dots, x_{n-1}, x_n) = 0$
$f_3(x_1, x_2, x_3, \dots, x_{n-1}, x_n) = 0$
$f_n(x_1, x_2, x_3, \dots, x_{n-1}, x_n) = 0$

多元方法的公式如下：

$\left\{ \begin{array}{c} x \\ y \end{array} \right\}^{k+1} = \left\{ \begin{array}{c} x \\ y \end{array} \right\}^{k} - \left[ \begin{array}{cc} \frac{\partial f_1}{\partial x} & \frac{\partial f_1}{\partial y} \\ \frac{\partial f_2}{\partial x} & \frac{\partial f_2}{\partial y} \end{array} \right]^{-1} \left\{ \begin{array}{c} f_1 \\ f_2 \end{array} \right\}^{k}$

##### 示例 4.6 多元牛顿-拉弗森法

考虑以下两个非线性代数方程组成的方程组。使用多元牛顿-拉弗森法求解未知变量的值。

$2x^3 + 8x - 4y = 4$
$4x - 3y - y^2 = 1$

使用 Simulink 和 Python 编程实现多元牛顿-拉弗森法，以验证手动求根过程。

##### 解

将方程改写为以下形式：

$f_1(x, y) = 4 - 8x - 2x^3 + 4y = 0$
$f_2(x, y) = 1 - 4x + 3y + y^2 = 0$

取初始猜测值 $(x, y) = (0.5, 0.5)$

$\left\{ \begin{array}{c} x \\ y \end{array} \right\}^{k+1} = \left\{ \begin{array}{c} x \\ y \end{array} \right\}^{k} - \left[ \begin{array}{cc} \frac{\partial f_1}{\partial x} & \frac{\partial f_1}{\partial y} \\ \frac{\partial f_2}{\partial x} & \frac{\partial f_2}{\partial y} \end{array} \right]^{-1} \left\{ \begin{array}{c} f_1 \\ f_2 \end{array} \right\}^{k}$

对函数 1 和 2 求导

$$\left\{\begin{array}{l}x\\y\end{array}\right\}^{k+1}=\left\{\begin{array}{l}0.5\\0.5\end{array}\right\}^{k}-\left[\begin{array}{cc}-8-6x^2&4\\-4&3+2y\end{array}\right]^{-1}\left\{\begin{array}{l}f_1\\f_2\end{array}\right\}^k_{0.5,0.5}$$

求 $f_1$ 和 $f_2$ 的值

$$\left\{\begin{array}{l}x\\y\end{array}\right\}=\left\{\begin{array}{l}0.5\\0.5\end{array}\right\}-\left[\begin{array}{cc}-8-6x^2&4\\-4&3+2y\end{array}\right]^{-1}\left\{\begin{array}{l}1.75\\0.75\end{array}\right\}$$

代入 $x$ 和 $y$ 的值

$$\left\{\begin{array}{l}x\\y\end{array}\right\}=\left\{\begin{array}{l}0.5\\0.5\end{array}\right\}-\left[\begin{array}{cc}-9.5&4\\-4&4\end{array}\right]^{-1}\left\{\begin{array}{l}1.75\\0.75\end{array}\right\}$$

求矩阵的逆

$$\left\{\begin{array}{l}x\\y\end{array}\right\}=\left\{\begin{array}{l}0.5\\0.5\end{array}\right\}-\frac{1}{22}\left[\begin{array}{cc}4&-4\\4&-9.5\end{array}\right]\left\{\begin{array}{l}1.75\\0.75\end{array}\right\}$$

$$x=0.5+\frac{1}{22}(4\times1.75-4\times0.75)=0.6818$$

$$y=0.5+\frac{1}{22}(4\times1.75-9.5\times0.75)=0.4943$$

继续迭代，直到收敛。

##### Simulink 解

图 4.12 展示了使用 Simulink 代数约束模块求解示例 4.6 的 Simulink 框图。

##### Python 解

以下 Python 程序展示了如何使用牛顿-拉弗森算法求解多元方程组的根。牛顿-拉弗森算法相对简单，并且对于在给定范围内具有连续导数的实值函数求根非常强大。

```python
##### 示例 4.6 多元牛顿-拉弗森法
import numpy as np
##### 求导（雅可比矩阵）
def jacobian_Ex(xy):
    x, y = xy
    return [[6*x**2 + 8, -4],
            [4, -3-2*y]]
##### 添加你的方程
def func_Ex(xy):
    x, y = xy
    return [2*x**3+8*x-4*y-4, 4*x-3*y-y**2-1]
```

```python
##### 来自练习：
def iter_newton(fun, x_init, jacobian):
    max_iter = 50
    epsilon = 1e-8

    x_last = x_init
    for k in range(max_iter):

        # 求解 J(xn)*(xn+1- xn) = -F(xn)：
        J = np.array(jacobian(x_last))
        F = np.array(fun(x_last))

        diff = np.linalg.solve(J, -F)
        x_last = x_last + diff

        # 停止条件：
        if np.linalg.norm(diff) < epsilon:
            print('\n迭代次数：', k)
            break
    else: # 仅当 for 循环“自然”结束时执行。
        print('未收敛')
    return x_last

##### 结果：
xy_sol = iter_newton(func_Ex, [1.0,2.0], jacobian_Ex)
print('\n解（根）\n [x, y]：\n', xy_sol)
print('\n根的回代验证\n [f(x), f(y)]：\n',
func_Ex(xy_sol))
```

执行结果：

迭代次数：5

解（根）

[x, y] : [0.66520106 0.47757534] 根的回代验证 [f(x), f(y)] : [-8.881784197001252e-16, -1.1102230246251565e-16]

### 4.6 割线法

割线法是牛顿法的一种变体，适用于求导数较为复杂的情况。它在局部用割线函数 $g(x)$ 来近似 $f(x)$，并将 $g(x)$ 的根作为非线性函数 $f(x)$ 根的改进近似值。割线法是数值分析中的一种求根技术，它使用一系列割线的根来更好地逼近函数 $f(x)$ 的根。该方法是牛顿法的有限差分近似（图 4.13）。

$$x_{i+1} = x_i - \left[ \frac{x_i - x_{i-1}}{f(x_i) - f(x_{i-1})} \right] f(x_i) \quad (4.22)$$

如图 4.2 所示（i = 1），

$$x_2 = x_1 - \left[ \frac{x_1 - x_0}{f(x_1) - f(x_0)} \right] f(x_1) \quad (4.23)$$

通常，应用向后近似，求根的割线算法变为

$$x_n = x_{n-1} - \frac{(x_{n-1} - x_{n-2})}{f(x_{n-1}) - f(x_{n-2})} f(x_{n-1}) \quad (4.24)$$

对于 $i = 2$，

$$x_2 = x_1 - \frac{(x_1 - x_0)}{f(x_1) - f(x_0)} f(x_1) \quad (4.25)$$

图 4.13 是割线法求根的图形演示。该方法类似于二分法，二分法通过选择中点来划分每个区间；相比之下，割线法通过连接端点的割线来划分每个区间。只要 $f(x)$ 在 $[a, b]$ 上连续且 $f(a)f(b) < 0$，割线法总是收敛到 $f(x) = 0$ 的一个根。考虑端点值 $(a, f(a))$ 和 $(b, f(b))$ 的连接。连接这两点的直线称为割线（图 4.14），由以下公式给出：

$$y = \frac{f(b) - f(a)}{b - a} (x - a) + f(a) \quad (4.26)$$

割线与 $x$ 轴的交点为

$$0 = \frac{f(b) - f(a)}{b - a} (x - a) + f(a) \quad (4.27)$$

求解 $x$

$$x = a - f(a) \frac{b - a}{f(b) - f(a)} \quad (4.28)$$

#### 4.6.1 割线法的优点

1.  它使用最近的近似根来寻找新的近似值，而不是受限于包含根的区间。
2.  割线法比二分法收敛更快。

#### 4.6.2 割线法的缺点

1.  割线法并不总是保证收敛。
2.  由于不能保证收敛，计算机程序中通常会设置最大迭代次数。

##### 示例 4.7 割线法的应用

使用割线法计算以下函数两次迭代，其中方程 $f(x)$ 的实根位于区间 (0,1) 内。

$$f(x) = x^3 - 5x + 1 = 0$$

使用 Simulink 和 Python 编程实现割线法，以验证手动求根过程。

##### 解

使用给定的区间

$$x_o = 0, f(x_o) = f(0) = 1$$
$$x_1 = 1, f(x_1) = f(1) = -3$$

因此，

$$f(a)f(b) < 0$$

使用割线法公式：

$$x_2 = x_1 - \frac{(x_1 - x_o)}{f(x_1) - f(x_o)} f(x_1) = 1 - \frac{(1 - 0)}{f(1) - f(0)} f(1)$$
$$x_2 = 1 - \frac{(1 - 0)}{f(1) - f(0)} f(1) = 1 - \frac{1}{-3 - 1} (-3) = 0.25$$

第二次近似

$$x_3 = x_2 - \frac{(x_2 - x_1)}{f(x_2) - f(x_1)} f(x_2) = 0.25 - \frac{(0.25 - 1)}{f(0.25) - f(1)} f(0.25)$$
$$x_3 = 0.25 - \frac{(0.25 - 1)}{-0.234 - (-3)} (-0.234) = 0.1866$$

由于 $f(x_3) = 0.073$，需要更多次尝试，直到 $f(x_i)$ 接近零。

##### Simulink 解法

图 4.15 是表示例 4.7 中指定方程解的 Simulink 模块图。MATLAB 代码紧随该图，表示在 Simulink MATLAB 函数中实现的割线法。
嵌入的 MATLAB 代码编程实现了割线法，以求解例 4.7 中定义的方程。

```
% Example 4.7
function y = fcn(a, b, n)
f=@(x) (x^3-5*x + 1);
xn1=a;
xn2=b;
xn = (xn2*f(xn1) - xn1*f(xn2))/(f(xn1) - f(xn2));
k = 0;
while (k < n)
    k = k + 1;
    xn2 = xn1;
    xn1 = xn;
    xn = (xn2*f(xn1) - xn1*f(xn2))/(f(xn1) - f(xn2));
end
y = xn;
```

##### Python 解法

以下是利用割线法求解例 4.7 中指定方程的 Python 代码。

```
##### Example 4.7
##### The Secant method function (SM)
import numpy as np
import matplotlib.pyplot as plt
##### Our f(x) function
def f(x):
    y = x**3-5*x + 1
    return y

def SM(f, x1, x2):
    while abs(f(x1)) > 1e-6:
        fx1 = f(x1)
        fx2 = f(x2)
        xtemp = x1
        x1 = x1- (x1- x2) * fx1/ (fx1- fx2)
        x2 = xtemp
    return x1
#call the SM function with inital guess, x1, x2
Root = SM(f, 2, 4)
print (Root)
x =np.linspace (0, 5)
plt.plot(x, f(x), Root, f(Root), 'ro', Root)
plt.xlabel ("x")
plt.ylabel("y")
plt.grid()
```

运行 Python 代码生成的数据绘制在图 4.16 中。

##### 示例 4.8 使用割线法求解三次方程

使用割线法，计算区间 [0, 1] 内方程的根。确保根精确到小数点后三位。

$$f(x) = x^3 - 5x + 1 = 0$$

通过 Simulink 和 Python 编程实现割线法，验证手动求根过程。

##### 解法

该方程在区间 [0,1] 内有界。

$x_o = 0, f(x_o) = 1, x_1 = 1, f(x_1) = -3$

$x_2 = x_1 - \left[ \frac{x_0 - x_1}{f(x_o) - f(x_1)} \right] f(x_1)$

代入

$x_2 = 1 - \left[ \frac{0 - 1}{1 - (-3)} \right] (-3) = 0.25$

$f(x_2) = -0.234375$

第二次近似值为

$x_3 = x_2 - \left[ \frac{x_1 - x_2}{f(x_1) - f(x_2)} \right] f(x_2)$

$x_3 = (-0.234375) - \left[ \frac{1 - 0.25}{-3 - (-0.234375)} \right] (-0.234375) = 0.186441$

第三次近似值为

$x_4 = x_3 - \left[ \frac{x_2 - x_3}{f(x_2) - f(x_3)} \right] f(x_3)$

代入之前的 $x_3$ 和 $x_2$

$x_4 = 0.186441 - \left[ \frac{0.25 - 0.186441}{(-0.234375) - (0.074276)} \right] (-0.234375) = 0.201736$

第四次近似值为

$x_5 = x_4 - \left[ \frac{x_4 - x_5}{f(x_4) - f(x_5)} \right] f(x_4)$

代入旧的 $x_4$

$x_5 = 0.201736 - \left[ \frac{0.186441 - 0.201736}{0.074276 - (-0.00470)} \right] (-0.00470) = 0.201640$

##### Simulink 解法

图 4.17 所示的 Simulink 图形编程中，展示了割线法及其在 MATLAB 函数中植入的 MATLAB 代码。

132 化学工程中的数值方法：使用 Python® 和 Simulink®

以下程序是加密了割线法的 MATLAB 代码，并与 Simulink MATLAB 函数模块相关联。

```
function y = fcn(x0,x1)
% Secant Method in MATLAB
f=@(x)x^3-5*x+1; % Roots of the function;xA3-5*x+1
tol = 0.001; % tolerance
itr=1000;%nurnber of iteration
for i=1:itr
    x2=(x0*f(x1)-x1*f(x0))/(f(x1)-f(x0));
    if abs(x2-x1)<tol
        break;
    else
        x0=x1;
        x1=x2;
    end
end
y=x2;
```

使用 Simulink 库中的数学运算/代数约束函数，以零为初始猜测值，得到以下根（图 4.18）。

##### Python 解法

以下 Python 程序利用编程实现的割线法来求解例 4.8 中定义的方程。

```
##### Example 4.8
##### Implementation of SECANT METHOD
##### Defining Function
def f(x):
    return x**3-5*x + 1

##### Implementing Secant Method
def secant(x0,x1,e, N):
    print('\n\n Secant Method ')
    print(' ============================== ')
    step = 1
    condition = True
    while condition:
        if f(x0) == f(x1):
            print('Divide by zero error!')
            break
        x2 = x0- (x1-x0)*f(x0)/(f(x1) - f(x0))
        x0 = x1
        x1 = x2
        step = step + 1
        if step > N:
            print('Not Convergent!')
            break
        
        condition = abs(f(x2)) > e
    print('\n Required root is: %0.8f' % x2)
##### Input Section
x0 = 0 # First Guess
x1 = 5 # Second Guess
ET = 0.0001 # Error Tolerable (ET)
N = 100 # Maximum Step

##### Starting Secant Method
secant(x0,x1,ET, N)
```

执行结果：

```
Secant Method
==============================
The required root is: 0.20162848
```

### 4.7 穆勒法

穆勒法是一种求根算法，是求解形如 $f(x) = 0$ 方程的数值方法。David E. Muller 于 1956 年首次提出该方法。该方法基于割线法。穆勒法基于用二次函数 $g(x)$ 局部近似非线性函数 $f(x)$，并将二次函数 $g(x)$ 的根作为非线性函数 $f(x)$ 根的改进近似值。启动算法需要三个初始近似值 $x_0$、$x_1$ 和 $x_2$。穆勒法与割线法的唯一区别在于，穆勒法中的 $g(x)$ 是二次函数，而割线法中是线性函数，如图 4.19 所示。可以采取以下步骤使用穆勒法求代数方程的根：

1.  假设函数的三个不同初始根；设为 $x_0$、$x_1$ 和 $x_2$。
2.  通过三个初始猜测点 $x_0$、$x_1$ 和 $x_2$ 的函数值 $f(x)$ 绘制一条抛物线。
    通过这三点的二次多项式方程为：
    $$g(x) = c + b(x - x_2) + a(x - x_2)^2 \quad (4.29)$$
    其中 $a$、$b$ 和 $c$ 是常数。
3.  绘制抛物线后，找到该抛物线与 $x$ 轴的交点；设为 $x_3$。
    计算 $\delta_o$

$$\delta_o = \frac{f(x_1) - f(x_o)}{x_1 - x_o}$$

计算 $\delta_1$

$$\delta_1 = \frac{f(x_2) - f(x_1)}{x_2 - x_1}$$

计算 $h_o$

$$h_o = x_2 - x_o$$

计算 $h_1$

$$h_1 = x_1 - x_2$$

计算 $a$、$b$ 和 $c$

$$a = \frac{\delta_1 - \delta_o}{h_1 + h_o}$$

$$b = ah_1 + \delta_1$$

$$c = f(x_2)$$

使用上述计算值计算 $x_3$

$$x_3 = x_1 + \frac{-2c}{b \mp \sqrt{b^2 - 4ac}}$$

百分比误差

$$\varepsilon = \left| \frac{x_3 - x_2}{x_3} \right| 100\%$$

##### 示例 4.9 穆勒法的应用

使用穆勒法求以下方程的根

$x^3 - 13x - 12 = 0$

三个初始猜测值为 $x_0 = 4.5$、$x_1 = 5.5$、$x_2 = 5.0$
通过 Simulink 和 Python 编程实现穆勒法，验证手动求根过程。

##### 解法

遵循穆勒法，

$f(x_0) = f(4.5) = 20.626$
$f(x_1) = f(5.5) = 82.875$
$f(x_2) = f(5) = 48.0$
$h_o = x_1 - x_0 = 5.5 - 4.5 = 1$
$h_1 = x_2 - x_1 = 5 - 5.5 = -0.5$
$\delta_o = \frac{f(x_1) - f(x_o)}{(x_1 - x_o)} = \frac{82.875 - 20.625}{5.5 - 4.5} = 62.25$
$\delta_1 = \frac{f(x_1) - f(x_2)}{(x_1 - x_2)} = \frac{82.875 - 48}{5.5 - 5.0} = 69.75$
$a = \frac{\delta_1 - \delta_o}{h_1 + h_o} = \frac{69.75 - 62.25}{1 + (-0.5)} = 15$
$b = ah_1 + \delta_1 = 15(-0.5) + 69.75 = 62.25$
$c = f(x_2) = 5^3 - 13(5) - 12 = 48$
$x_3 = x_1 + \frac{-2c}{b \mp \sqrt{b^2 - 4ac}} = 5 + \frac{-2(48)}{62.25 \mp \sqrt{(62.25)^2 - 4(15)(48)}} = 3.976$

百分比误差为：

$\varepsilon = \left| \frac{3.976 - 5}{3.976} \right| 100\% = 25.79\%$

##### Simulink 解法

使用穆勒法构建表示例 4.9 中定义方程解的 Simulink 模块图，如图 4.20 所示。MATLAB 代码紧随 Simulink 图形解，植入在 MATLAB 函数程序（穆勒法）中。该 MATLAB 函数连接到三个输入端口，代表包含三个初始猜测值的三个常数。

### 4.8 总结

求解方程根的方法有多种。最简单的方法是二分法。该方法基于函数在根附近符号的变化。牛顿-拉弗森法（NR）基于对根的初始猜测，并找到与代表初始猜测点斜率的直线轴的交点。基于对初始猜测的合理估计，该方法有效且收敛速度极快。

### 4.9 习题

1.  使用代入法求解以下两个方程。

$$x - 2y = 8$$
$$x + y = 5$$

答案：$(x = 6, y = -1)$

2.  使用代入法求解以下两个方程。

$$2x + 3y + 15 = 0$$
$$x + 4y + 2 = 0$$

答案：$(x = -54/5 \text{ and } y = 11/5)$

3.  使用代入法求解以下两个线性代数方程。

$$y = 2x + 8$$
$$y = 5x - 1$$

答案：$(x = 3, y = 14)$

4.  使用代入法求解以下两个线性代数方程。

$$y = \frac{19}{5} - \frac{2}{5}x$$
$$y = 3(x - 1)$$

答案：($x = 2, y = 3$)

5.  使用不动点迭代法求以下非线性代数方程的根。

$$x^2 - 2x - 3 = 0$$

答案：($x = 3$)

6.  在区间 [0 1] 内使用不动点迭代法确定以下方程的根。

$$2x^3 - 11.7x^2 + 17.7x - 5 = 0$$

答案：($x = 0.365$)

7.  使用牛顿-拉弗森法（NR）求以下方程的根：

$$x^3 - 3x - 5 = 0$$

答案：($x = 2.279$)

8.  使用牛顿-拉弗森法（NR）求以下函数的根：

$$x^3 - 2x^2 + x - 3 = 0$$

初始猜测值使用 $x_o = 4$

答案：($x = 2.174$)

9.  使用牛顿-拉弗森法（NR）求 $x$ 和 $y$ 的值。初始猜测值使用 $x_0 = 1.5$ 和 $y_o = 3.5$

$$x^2 + xy - 10 = 0$$
$$y + 3xy^2 - 57 = 0$$

答案：$x_1 = 2.036, y_1 = 2.843$

10. 使用穆勒法（Muller's method）求以下方程的根，初始近似值为 $x_o = 2, x_1 = 2.5, x_2 = 3$

$$x^3 - 3x - 5 = 0$$

答案：2.279

11. 使用穆勒法（Muller's method）求以下方程的根，初始猜测值为 $x_o = 0, x_1 = 1, x_2 = 2$

$$f(x) = x^3 + 2x^2 + 10x - 20 = 0$$

答案：1.368

12. 使用穆勒法（Muller's method）求以下方程的根，初始猜测值为 $x_o = 0, x_1 = 1, x_2 = 2$

$$x^5 - 5x + 2 = 0$$

答案：1.372

## 参考文献

1.  Hoffman, J.D. and Frankel, S., 2018. *Numerical Methods for Engineers and Scientists*. London: CRC Press.
2.  Kiusalaas, J., 2005. *Numerical Methods in Engineering with MATLAB*. Cambridge: Cambridge University Press.
3.  Kong, Q., Siauw, T. and Bayen, A., 2020. *Python Programming and Numerical Methods: A Guide for Engineers and Scientists*. Cambridge, MA: Academic Press.

## 5 初值问题微分方程

初值问题（IVP）是一个带有初始条件的常微分方程（ODE），该初始条件指定了未知函数在定义域中某一点的值。数值方法对于求解常微分方程组的初值问题至关重要，尤其是在复杂情况下。本章介绍特征值、特征向量和消元技术，以求解多个初值常微分方程组成的系统。

### 学习目标

1.  使用特征值和特征向量技术求解初值问题（IVP）。
2.  应用消元技术求解初值问题（IVP）。
3.  掌握在设计和模拟动态系统中使用 Simulink 积分器模块。
4.  利用 Python 编程语言解决初值问题（IVP）。

### 5.1 引言

在数学中，常微分方程（ODE）是一个包含一个自变量的一个或多个函数及其导数的微分方程。“常”字用于与偏微分方程（可能涉及多个自变量）相区别。常微分方程可以表示传热传质系统动力学以及化学工程和其他工程学科中的相关问题。初值问题描述了系统由于某些扰动而偏离其稳态值的行为。微分方程可以自然地从物理建模中产生。以下初值问题描述了反应器中三种化学物质的浓度随时间变化的曲线。以下常微分方程组表示某些动态方程[1]。

$$\frac{dc_1}{dt} = f_1(c_1 \dots c_3)$$
$$\frac{dc_2}{dt} = f_2(c_1 \dots c_3)$$
$$\frac{dc_3}{dt} = f_n(c_1 \dots c_3)$$

该方程组可以写成以下形式：

$$\frac{dC}{dt} = f(c)$$

在稳态条件下，可以写成

$$0 = f_1(c_1, \dots, c_3)$$
$$0 = f_2(c_1, \dots, c_3)$$
$$0 = f_n(c_1, \dots, c_3)$$

其求解方法与单个一阶常微分方程的求解方法相同，并且可以扩展到多个常微分方程组成的系统。

### 5.2 特征值与特征向量

特征值和特征向量用于求解线性常微分方程组。每个特征值都与一个特定的特征向量相关联。初值问题可以用特征值技术表示如下：

$$Ax = \lambda x$$

其中 $A$ 是一个 $n \times n$ 矩阵（常微分方程的系数），$x$ 是一个非零的 $n \times 1$ 向量，$\lambda$ 是矩阵 $A$ 的特征值（标量）。特征值问题重写如下：

$$Ax - \lambda x = 0$$
$$Ax - \lambda Ix = 0$$

其中 $(I)$ 是单位矩阵，整理得

$$(A - \lambda I)x = 0$$

由于 $x$ 是非零向量，特征方程应为

$$|A - \lambda I| = 0$$

其根（$\lambda$）称为 $A$ 的特征值。

##### 示例 5.1 特征值与特征向量的应用

使用特征值和特征向量技术同时求解以下两个常微分方程。

$$\frac{dy_1}{dt} = -3y_1 + 2y_2, \quad y_1(0) = 1$$
$$\frac{dy_2}{dt} = y_1 - 2y_2, \quad y_2(0) = 0$$

求当 $t = 2$ 时 $y_1$ 和 $y_2$ 的值。

##### 手动求解

首先，将方程组转换为矩阵形式。方程可以写成如下形式：

$$\frac{dY}{dt} = AY$$

其中

$$A = \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix}$$

首先确定特征值 $\lambda$

$$|A - \lambda I| = 0$$
$$\begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix} - \begin{bmatrix} \lambda & 0 \\ 0 & \lambda \end{bmatrix} = \begin{bmatrix} -\lambda - 3 & 2 \\ 1 & -2 - \lambda \end{bmatrix} = 0$$

计算行列式

$$\det \begin{bmatrix} -\lambda - 3 & 2 \\ 1 & -2 - \lambda \end{bmatrix} = (-\lambda - 3)(-2 - \lambda) - (1)(2) = 0$$

整理得

$$\lambda^2 + 5\lambda + 6 - 2 = \lambda^2 + 5\lambda + 4 = 0$$

因式分解

$$(\lambda + 4)(\lambda + 1) = 0$$

两个特征值：$\lambda_1 = -1, \lambda_2 = -4$

确定对应的特征向量

$$\lambda_1 = -1: \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix} \begin{Bmatrix} x_{11} \\ x_{12} \end{Bmatrix} = -1 \begin{Bmatrix} x_{11} \\ x_{12} \end{Bmatrix}$$

求解矩阵方程，

$$-3x_{11} + 2x_{12} = -x_{11}$$
$$x_{11} - 2x_{12} = -x_{12}$$

整理并简化，

$$x_{11} = x_{12}$$

因此，

$$X_1 = \begin{Bmatrix} 1 \\ 1 \end{Bmatrix}$$

求 $\lambda_2$ 的特征向量，

$$\lambda_2 = -4: \begin{bmatrix} -3 & 2 \\ 1 & -2 \end{bmatrix} \begin{Bmatrix} x_{21} \\ x_{22} \end{Bmatrix} = -4 \begin{Bmatrix} x_{21} \\ x_{22} \end{Bmatrix}$$

求解矩阵方程，

$$-3x_{21} + 2x_{22} = -4x_{21}$$
$$x_{21} - 2x_{22} = -4x_{22}$$

整理并简化，

$$-2x_{21} = -4x_{21} - 4x_{22}$$

简化得

$$2x_{21} = -4x_{22}$$

因此，

$$x_{21} = -2x_{22}$$
$$X_2 = \begin{Bmatrix} -2 \\ 1 \end{Bmatrix}$$

通解为

$$Y = c_1 e^{(\lambda_1 t)} X_1 + c_2 e^{\lambda_2 t} X_2$$

另一种形式，

$$\begin{Bmatrix} y_1 \\ y_2 \end{Bmatrix} = c_1 \begin{Bmatrix} 1 \\ 1 \end{Bmatrix} e^{(-1t)} + c_2 \begin{Bmatrix} -2 \\ 1 \end{Bmatrix} e^{-4t}$$

解为

$$y_1 = c_1 e^{-t} - 2c_2 e^{-4t}$$
$$y_2 = c_1 e^{-t} + c_2 e^{-4t}$$

$c_1$ 和 $c_2$ 由初始条件确定。

$$1 = c_1 - 2c_2$$
$$0 = c_1 + c_2$$

求解 $c_1$ 和 $c_2$，得到如下值：

$$c_1 = \frac{1}{3}, c_2 = -\frac{1}{3}$$

当 $t = 2$ 分钟时，$y_1$ 和 $y_2$ 的值如下：

$$y_1 = \frac{1}{3} e^{-2} - 2\left(-\frac{1}{3}\right)e^{-8} = 0.0453$$
$$y_2 = \frac{1}{3} e^{-2} - \frac{1}{3} e^{-8} = 0.045$$

##### Simulink 求解

图 5.1 展示了使用 Simulink 积分器模块求解示例 5.1 中定义的两个常微分方程的 Simulink 框图。积分器的默认数值积分方法是四阶龙格-库塔法。
另一种方法是使用 Simulink 库中用户自定义函数部分提供的 MATLAB 函数模块。该 MATLAB 函数与一个用 MATLAB 编程语言编写的程序相关联。使用特征值和特征向量方法求解示例 5.1 中指定的两个常微分方程的解，由图 5.2 所示的 Simulink 框图呈现。Simulink 框图之后是与该 MATLAB 函数相关的 MATLAB 代码。预测的近似结果与使用积分器模块和默认 RK4 方法的情况相同。MATLAB 函数的输入端口连接到一个常量（$n$），代表独立变量的仿真停止时间（$t$）。输出端口连接到两个显示模块，用于输出仿真停止时间时的 $y_1$ 和 $y_2$。因变量（$y_1, y_2$）随独立时间变量（$t$）的变化如图 5.3 所示。
以下程序代表了图 5.2 所示 MATLAB 函数中嵌入的 MATLAB 代码。结果绘制在图 5.3 中。

148 化学工程中的数值方法：使用 Python® 和 Simulink®

![](img/beabda459baeca87c7935bd8bfc650c3_160_0.png)

**图 5.1** 使用 Simulink 积分器模块和四阶龙格-库塔方法求解示例 5.1 中定义的方程。

![](img/beabda459baeca87c7935bd8bfc650c3_160_1.png)

**图 5.2** 使用特征值和特征向量方法求解示例 5.1 中定义的常微分方程的 Simulink 解。

![](img/beabda459baeca87c7935bd8bfc650c3_161_0.png)

**图 5.3** Simulink 生成示例 5.1 中定义的两个常微分方程的图。

```matlab
% Example 5.1
function [Res1,Res2] = fcn(n)
% The coefficients of the Matrix
A = [-3 2;
      1 -2];
% Calculating the eigenvalue and eigenvectors
[V, D] = eig(A);
% initial conditions
Y0 = [1; 0];
% Calculating the constants C1 and C2
c = diag(V\Y0);
t = linspace(0,n);
T = [t;t];

y = V*c*exp(D*T);
plot(t, y, 'LineWidth', 1.5)
xlabel("Time")
ylabel("y ", rotation=0)
grid on
str = '\leftarrow y_1';
text(0.2,0.6,str)
str2 = '\leftarrow y_2';
text(0.2,0.1,str2)
Res1 = y(1,end);
Res2 = y(2,end);
```

##### Python 求解

以下程序是使用特征值和特征向量方法求解示例 5.1 中给出的两个常微分方程的 Python 代码。$y_1$ 和 $y_2$ 随时间（$t$）变化的图如图 5.4 所示。

![](img/beabda459baeca87c7935bd8bfc650c3_162_0.png)

**图 5.4** 使用特征值和特征向量的 Python 程序生成的 $y_1$ 和 $y_2$ 随时间（$t$）变化的图，表示示例 5.1 中定义的两个常微分方程的解。

```python
##### Example 5.1
import numpy as np
import matplotlib.pyplot as plt
A = np.array([[-3,2], [1,-2]])
##### extract eigenvalues
[w, v] = np.linalg.eig(A)
y10 = 1
y20 = 0
Pinitial = np.array([y10, y20])
C1, C2 = np.linalg.solve(v, Pinitial)
##### combine everything to get the solution to P1
#t = np.linspace(0,2)
fig = plt.figure()
t=np.linspace(0,2,100)
y1 = C1 * np.exp(w[0]*t)*v[0,0] + C2 * np.exp(w[1] * t) * v[0,1]
y2 = C1 * np.exp(w[0]*t)*v[1,0] + C2 * np.exp(w[1] * t) * v[1,1]

#plt.plot(t, y1, t, y2)
plt.plot(t, y1, '-r', label='y1')
plt.plot(t, y2, ':b', label='y2')
plt.grid(True)
plt.ylabel("y", rotation =0)
plt.xlabel("Time")
plt.legend()
```

##### 示例 5.2 确定特征值和特征向量

计算以下两个常微分方程的特征值和特征向量。

$$\frac{dy_1}{dt} = y_2, \quad y_1(0) = 1$$

$$\frac{dy_2}{dt} = -2y_1 - 3y_2, \quad y_2(0) = 0$$

手动求解这两个常微分方程，并使用 Simulink/MATLAB 编程和 Python 编程的特征值和特征向量方法来支持手动求解。

##### 求解

将两个常微分方程表示为 $2 \times 2$ 矩阵形式

$$A = \begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix}$$

特征方程为

$$|A - \lambda I| = 0$$

代入矩阵 $A$ 和 $I$ 的值

$$\begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix} - \lambda \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix} - \begin{bmatrix} \lambda & 0 \\ 0 & \lambda \end{bmatrix} = \begin{bmatrix} 0 - \lambda & 1 \\ -2 & -3 - \lambda \end{bmatrix}$$

矩阵的行列式：行列式是从矩阵计算出的一个特定数值。矩阵必须是方阵（行数和列数相同）。这是一个两行两列的矩阵：以下矩阵是 $2 \times 2$ 的：

$$|A| = \begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc$$

因此，

$$\begin{bmatrix} 0 - \lambda & 1 \\ -2 & -3 - \lambda \end{bmatrix} = [(0 - \lambda)(-3 - \lambda)] - [(-2)(1)] = 0$$

简化得

$$\lambda^2 + 3\lambda + 2 = (\lambda + 2)(\lambda + 1) = 0$$

两个特征值为

$$\lambda_1 = -1, \lambda_2 = -2$$

求两个特征向量如下：

求与特征值 $\lambda_1 = -1$ 关联的特征向量 $X_1$

$\lambda_1 = -1$ 的特征向量确定如下：

$A.X_1 = \lambda_1.X_1$

$(A - \lambda_1).X_1 = 0$

$\left(\left[\begin{array}{cc} 0 & 1 \\ -2 & -3 \end{array}\right] - \left[\begin{array}{cc} \lambda_1 & 0 \\ 0 & \lambda_1 \end{array}\right]\right).X_1 = \left[\begin{array}{cc} -\lambda_1 & 1 \\ -2 & -3 - \lambda_1 \end{array}\right].X_1 = 0$

代入 $\lambda_1 = -1$ 的值

$\left[\begin{array}{cc} 1 & 1 \\ -2 & -2 \end{array}\right].X_1 = \left[\begin{array}{cc} 1 & 1 \\ -2 & -2 \end{array}\right].\left[\begin{array}{c} x_{11} \\ x_{12} \end{array}\right] = 0$

显然，从方程的第一行，我们得到

$x_{11} + x_{12} = 0$

因此，

$x_{11} = -x_{12}$

如果我们使用第二行，会得到相同的结果

$-2x_{11} - 2x_{12} = 0$

除以 2 并整理，同样得到

$x_{11} = -x_{12}$

特征向量

$X_1 = \left[\begin{array}{c} x_{11} \\ x_{12} \end{array}\right] = \left[\begin{array}{c} -1 \\ 1 \end{array}\right]$

我们发现第一个特征向量是任何由两个分量组成的向量，其中两个分量大小相等、符号相反。按照相同的步骤确定第二个特征值（$\lambda_2 = -2$）的特征向量：

$A.X_2 = \lambda_2.X_2$

整理得

$(A - \lambda_2).X_2 = 0$

$\left(\left[\begin{array}{cc} 0 & 1 \\ -2 & -3 \end{array}\right] - \left[\begin{array}{cc} \lambda_2 & 0 \\ 0 & \lambda_2 \end{array}\right]\right).X_2 = 0$

将两个矩阵相减

$$\begin{bmatrix} 0 - \lambda_2 & 1 - 0 \\ -2 - 0 & -3 - \lambda_2 \end{bmatrix} . X_2 = 0$$

代入 $\lambda_2 = -2$ 的值

$$\begin{bmatrix} 2 & 1 \\ -2 & -1 \end{bmatrix} . X_1 = \left[ \begin{bmatrix} 2 & 1 \\ -2 & -1 \end{bmatrix} \right] . \begin{bmatrix} x_{21} \\ x_{22} \end{bmatrix} = 0$$

将第一个矩阵的第一行与第二个矩阵的第一列相乘

$$2x_{21} + x_{22} = 0$$

重新整理

$$2x_{21} = -x_{22}$$

因此，

$$X_2 = \begin{bmatrix} -1 \\ 2 \end{bmatrix}$$

同样，特征向量选择 -1 和 2 是任意的；只有它们的比例是重要的。通解为

$$Y = c_1 e^{(\lambda_1 t)} X_1 + c_2 e^{\lambda_2 t} X_2$$

用另一种格式表示，

$$\begin{Bmatrix} y_1 \\ y_2 \end{Bmatrix} = c_1 e^{(-1t)} \begin{Bmatrix} -1 \\ 1 \end{Bmatrix} + c_2 e^{-2t} \begin{Bmatrix} -1 \\ 2 \end{Bmatrix}$$

解为

$$y_1 = -c_1 e^{-t} - c_2 e^{-2t}$$
$$y_2 = c_1 e^{-t} + 2c_2 e^{-2t}$$

$c_1$ 和 $c_2$ 的值可以使用 $y_1$ 和 $y_2$ 的初始条件来确定

$$1 = c_1 e^{-0} - c_2 e^{-2(0)}$$
$$0 = -c_1 e^{-(0)} + 2c_2 e^{-2(0)}$$

简化，

$$1 = -c_1 - c_2$$
$$0 = c_1 + 2c_2$$

因此求解 $c_1$

$$c_1 = -2$$
$$c_2 = 1$$

因此，

$$Y = -2 \begin{Bmatrix} -1 \\ 1 \end{Bmatrix} e^{-t} + 1 \begin{Bmatrix} -1 \\ 2 \end{Bmatrix} e^{-2t}$$

最终解为

$$y_1 = -2e^{-t} - e^{-2t}$$
$$y_2 = 2e^{-t} + 2e^{-2t}$$

当 $t = 2$ 时

$$y_1 = 2e^{-2} - 1e^{-2(2)} = 0.25235$$
$$y_2 = 2e^{-(2)} + 2e^{-2(2)} = -0.23404$$

##### Simulink 解法

图 5.5 是表示例 5.2 中定义的两个非线性常微分方程解的 Simulink 框图。以下程序是利用与从 User-Defined Functions Simulink 库拖出的 Simulink MATLAB 函数模块相关的特征值和特征向量方法的 MATLAB 代码。MATLAB 函数输入端口连接一个常数 ($n$)，表示仿真结束时间。输出端口连接两个 Display 模块，以在仿真停止时间产生因变量的值。

以下程序表示图 5.5 中存在的 MATLAB 函数中植入的 MATLAB 代码。该程序使用特征值和特征向量方法来求解例 5.2 中定义的两个常微分方程。

```
% Example 5.2
function [Res1,Res2] = fcn(n)
% The coefficients of the Matrix
A = [0 1;
    -2 -3];
% Calculating the eigenvalue and eigenvectors
[V, D] = eig(A);
% initial conditions
Y0 = [1; 0];
% Calculating the constants C1 and C2
c = diag(V\Y0);
t = linspace(0,n);
T = [t;t];

y = V*c*exp(D*T);

% Plot section
plot(t, y, 'LineWidth', 1.5)
xlabel("Time")
ylabel("y ", rotation=0)
grid on
str1 ='\leftarrow y_1';
str2 = '\leftarrow y_2';
text (0.65,0.8,str1,'Color', 'b', 'FontSize', 15);
text (0.4,-0.4,str2,'Color', 'r', 'FontSize', 15);
ylim([-0.6 1]);

Res1 = y(1,end);
Res2 = y(2,end);
```

执行描述的 Simulink 框图会生成图 5.6 所示的绘图。

##### Python 仿真

以下程序是一段 Python 代码，同时使用特征值和特征向量方法来求解例 5.2 中给出的两个非线性方程。运行 Python 程序会生成图 5.7 中绘制的数据。

```
##### Example 5.2
import numpy as np
import matplotlib.pyplot as plt
A = np.array([[0,1], [-2,-3]])
##### extract eigenvalues
[w, v] = np.linalg.eig(A)
y10 = 1
y20 = 0
Pinitial = np.array([y10, y20])
C1, C2 = np.linalg.solve(v, Pinitial)
##### combine everything to get the solution to P1
#t = np.linspace(0,2)
fig = plt.figure()
t=np.linspace(0,2,100)
y1 = C1 * np.exp(w[0]*t)*v[0,0] + C2 * np.exp(w[1] * t) * v[0,1]
y2 = C1 * np.exp(w[0]*t)*v[1,0] + C2 * np.exp(w[1] * t) * v[1,1]

#plt.plot(t, y1, t, y2)
plt.plot(t, y1, '-g', label='y1')
plt.plot(t, y2, ':r', label='y2')
plt.grid(True)
plt.ylabel("y ", rotation=0)
plt.xlabel("Time")
plt.legend()
```

##### 例 5.3 特征值和特征向量技术的应用

使用特征值-特征向量技术求解以下两个常微分方程。

$$\frac{dy_1}{dx} = 2y_1 + y_2, \quad y_1(0) = 1$$

$$\frac{dy_2}{dt} = 3y_1, \quad y_2(0) = 0$$

##### 解

将方程整理成矩阵形式

$$\frac{dY}{dt} = AY = \begin{bmatrix} 2 & 1 \\ 3 & 0 \end{bmatrix} Y, \quad Y_o = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$$

使用单位矩阵 ($I$) 和特征值 ($\lambda$)，首先，我们将确定矩阵 $A$ 的特征值

$$AX = \lambda X$$

重新整理

$$AX - \lambda X = (A - \lambda I)X = 0$$

矩阵形式的 $(A - \lambda I)X = 0$

$$\left( \begin{bmatrix} 2 & 1 \\ 3 & 0 \end{bmatrix} - \begin{bmatrix} \lambda & 0 \\ 0 & \lambda \end{bmatrix} \right) X = 0$$

矩阵相减的结果

$$\begin{bmatrix} 2 - \lambda & 1 \\ 3 & 0 - \lambda \end{bmatrix} = 0$$

行列式方程

$$\det \begin{bmatrix} 2-\lambda & 1 \\ 3 & 0-\lambda \end{bmatrix} = 0$$

得到的二次方程

$$(2-\lambda)(-\lambda) - (3)(1) = 0$$

简化

$$\lambda^2 - 2\lambda - 3 = 0$$

因式分解

$$(\lambda - 3)(\lambda + 1) = 0$$

特征值为

$$\lambda_1 = 3, \lambda_2 = -1$$

每个特征值都有一个特征向量。
$\lambda_1 = 3$ 的特征向量 $X_1$

$$\begin{bmatrix} 2-\lambda_1 & 1 \\ 3 & -\lambda_1 \end{bmatrix} \begin{bmatrix} x_{11} \\ x_{12} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$

代入 $\lambda_1 = 3$

$$\begin{bmatrix} -1 & 1 \\ 3 & -3 \end{bmatrix} \begin{bmatrix} x_{11} \\ x_{12} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$

$$-x_{11} + x_{12} = 0$$

如果我们假设 $x_{11} = 1$，那么 $x_{12} = 1$

$$X_1 = \begin{bmatrix} x_{11} \\ x_{12} \end{bmatrix} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$$

$\lambda_1$ 的特征向量是 $\begin{bmatrix} 1 \\ 1 \end{bmatrix}$

$\lambda_2 = -1$ 的特征向量 $X_2$

$$\begin{bmatrix} 2-\lambda_2 & 1 \\ 3 & -\lambda_2 \end{bmatrix} \begin{bmatrix} x_{21} \\ x_{22} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$

代入 $\lambda_2 = -1$

$$\begin{bmatrix} 2-(-1) & 1 \\ 3 & -(-1) \end{bmatrix} \begin{bmatrix} x_{21} \\ x_{22} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$

$$\begin{bmatrix} 3 & 1 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} x_{21} \\ x_{22} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$

$$3x_{21} + 1x_{22} = 0$$

如果我们假设 $x_{21} = 1$，那么 $x_{22} = -3$

因此 $\lambda_2$ 的特征向量是 $\begin{bmatrix} 1 \\ -3 \end{bmatrix}$

特征向量矩阵为

$$X = \begin{bmatrix} 1 & 1 \\ 1 & -3 \end{bmatrix}$$

解为

$$Y = c_1 e^{(\lambda_1 t)} X_1 + c_2 e^{\lambda_2 t} X_2$$

代入特征值和特征向量

$$\begin{Bmatrix} y_1 \\ y_2 \end{Bmatrix} = c_1 e^{(\lambda_1 t)} \begin{Bmatrix} 1 \\ 1 \end{Bmatrix} + c_2 e^{\lambda_2 t} \begin{Bmatrix} 1 \\ -3 \end{Bmatrix}$$

两个方程的解

$$y_1 = c_1 e^{3t} + c_2 e^t$$
$$y_2 = c_1 e^{3t} - 3c_2 e^t$$

代入初始条件

$$y_1(0) = 1, y_2(0) = 0$$

代入初始条件后，

$$1 = c_1 + c_2$$
$$(5.1)$$

$$0 = c_1 - 3c_2$$
$$(5.2)$$

用方程 (5.1) 减去方程 (5.2)

$$1 - 0 = c_1 - c_1 + c_2 - (-3c_2) = 4c_2$$

因此，

$$c_2 = \frac{1}{4}, c_1 = \frac{3}{4}$$

两个常微分方程的最终解：

$$y_1 = \frac{3}{4}e^{3t} + \frac{1}{4}e^t$$
$$y_2 = \frac{3}{4}e^{3t} - \frac{3}{4}e^t$$

##### Simulink 解法

图 5.8 显示了使用从最常用的 Simulink 库拖出的 Integrator 模块来求解例 5.3 中定义的两个常微分方程的 Simulink 框图。图 5.9 是通过双击 Scope 获得的。要更改 Scope 生成的绘图颜色，请单击 view/style 并将 Figure 颜色更改为白色，将轴背景颜色更改为白色。该图应如图 5.9 所示。

Simulink 框图描述了使用例 5.3 中定义的两个常微分方程的特征值和特征向量的解，如图 5.10 所示。MATLAB 函数（从 Simulink 库中的 User-Defined Functions 拖出）的输入端口连接一个常数 ($n$)，表示仿真结束时间。两个输出端口连接两个 Display 模块，以在独立变量 ($t$) 的结束周期产生因变量值 ($y_1, y_2$)。

**图 5.8** 使用 Integrator 模块同时求解例 5.3 中定义的两个常微分方程的 Simulink 解法。

### 5.3 消元法

此处的步骤与求解线性方程组相同，只是使用了算子“D”。通过应用以下步骤求解线性微分方程组以得到解：

- 1. 将导数 $\left(\frac{d}{d(\text{自变量})}\right)$ 替换为 $D$。
- 2. 重新排列方程，使其以 $x$ 开头，后跟 $y$。
- 3. 通过消去 $Dx$ 或 $Dy$ 来求解。
- 4. 求解微分方程。
- 5. 按照步骤求解另一个方程。
- 6. 使用边界条件消去常数。

##### 示例 5.4 消元法

使用消元法同时求解以下两个常微分方程。

$$\frac{dy}{dt} = -9x$$
$$\frac{dx}{dt} = -4y$$

##### 解

使用消元法，遵循以下步骤：

- 1. 将导数替换为 $D$。

$$Dy = -9x$$
$$Dx = -4y$$

- 2. 整理方程。将 $y$ 放在前面，如下所示：

$$Dy + 9x = 0$$
$$4y + Dx = 0$$

- 3. 开始消元过程。将第一个方程乘以 $D$，第二个方程乘以 $9$。

$$D^2y + 9Dx = 0$$
$$36y + 9Dx = 0$$

用第一个方程减去第二个方程

$$D^2y - 36y = 0$$

- 4. 求解微分方程。令 $y = ae^{at}$ 并代入 $y$ 的表达式。

$$a^2e^{at} - 36e^{at} = 0.$$

两边除以 $e^{at}$

$a^2 - 36 = 0$
$a = \mp 6$

因此，

$y = c_1 e^{6t} + c_2 e^{-6t}$

通过消去 $y$ 重复相同步骤求解 $x$

$Dy + 9x = 0$
$4y + Dx = 0$

将第一个方程乘以 4

$4Dy + 36x = 0$
$4Dy + D^2x = 0$

用第二个方程减去第一个方程

$D^2x - 36x = 0$

令 $x = ae^{at}$

$a^2 e^{at} - 36e^{at} = 0$

除以 $e^{at}$

$a^2 - 36 = 0$
$a = \mp 6$
$x = c_1 e^{6t} + c_2 e^{-6t}$

##### 示例 5.5 应用消元法

使用消元法求解以下常微分方程组

$\frac{dx}{dt} = 4x - 3y$
$\frac{dy}{dt} = 6x - 7y$

##### 解

将导数 $\left(\frac{d}{d(\text{自变量})}\right)$ 替换为 $D$。换句话说，用微分符号（$D$）表示。

$$Dx = 4x - 3y$$
$$Dy = 6x - 7y$$

将所有包含因变量的项移到左侧，并按变量排列列。

$$(D - 4)x + 3y = 0$$
$$-6x + (D + 7)y = 0$$

通过消去 $x$ 开始消元过程。将第一个方程乘以 6，第二个方程乘以 $(D - 4)$，如下所示：

$$6x(D - 4) + 18y = 0$$
$$-6x(D - 4) + (D - 4)(D + 7)y = 0$$

化简并重新排列

$$18y + (D^2 + 3D - 28)y = 0$$

两边除以 $y$ 并重新排列

$$D^2 + 3D - 10 = 0$$

求根

$$(D - 2)(D + 5) = 0$$
$$D = \frac{d}{dt} = 2 \text{ 或 } -5$$

因此，

$$y(t) = c_1e^{-5t} + c_2e^{2t}$$

通过将 $y$ 代入以下任一方程求解 $x$：

$$\frac{dy}{dt} = 6x - 7y$$

因此，

$$-5c_1e^{-5t} + 2c_2e^{2t} = 6x - 7(c_1e^{-5t} + c_2e^{2t})$$

重新排列以获得 $x$ 的解

$$x(t) = \frac{1}{3}c_1e^{-5t} + \frac{3}{2}c_2e^{2t}$$

##### 示例 5.6 应用特征值和特征向量

应用特征值和特征向量方法求解以下两个初值问题。

$$\frac{dy_1}{dt} = y_1 + 2y_2, \quad y_1(0) = 0$$
$$\frac{dy_2}{dt} = 3y_1 + 2y_2, \quad y_2(0) = -4$$

##### 解

首先确定矩阵的特征值

$$\det(A - \lambda I) = \begin{bmatrix} 1 - \lambda & 2 \\ 3 & 2 - \lambda \end{bmatrix}$$
$$= \lambda^2 - 3\lambda - 4$$
$$= (\lambda + 1)(\lambda - 4) \rightarrow \lambda_1 = -1, \lambda_2 = 4$$

现在让我们为每个特征值找到对应的特征向量

$$\lambda_1 = -1$$

你需要求解

$$\begin{bmatrix} 1 & 2 \\ 3 & 3 \end{bmatrix} \begin{bmatrix} x_{11} \\ x_{12} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
$$2x_{11} + 2x_{12} = 0 \rightarrow x_{11} = -x_{12}$$

在这种情况下，特征向量假设为 $x_{11} = -1$

$$X = \begin{bmatrix} -1 \\ 1 \end{bmatrix}$$

$$\lambda_2 = 4$$

我们需要求解

$$\begin{bmatrix} -3 & 2 \\ 3 & -2 \end{bmatrix} \begin{bmatrix} x_{21} \\ x_{22} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
$$-3x_{21} + 2x_{22} = 0 \rightarrow x_{21} = \left(\frac{2}{3}\right)x_{22}$$

假设 $x_{22} = 1$，则 $x_{21} = 2/3$

这种情况下的特征向量是 $x = \begin{bmatrix} 2/3 \\ 1 \end{bmatrix}$

通解为

$X(t) = c_1 e^{-t} \begin{pmatrix} -1 \\ 1 \end{pmatrix} + c_2 e^{4t} \begin{pmatrix} 2 \\ 3 \end{pmatrix}$

应用初始条件以找到 $C_1$ 和 $C_2$

$\begin{pmatrix} 0 \\ -4 \end{pmatrix} = c_1 (1) \begin{pmatrix} -1 \\ 1 \end{pmatrix} + c_2 (1) \begin{pmatrix} 2 \\ 3 \end{pmatrix}$

相乘并求解 $c_1$ 和 $c_2$

$0 = -c_1 + 2c_2$
$-4 = c_1 + 3c_2$

重新排列，

$c_1 = -\frac{8}{5}, c_2 = -\frac{4}{5}$

向量形式的方程为

$X(t) = -\frac{8}{5} e^{-t} \begin{pmatrix} -1 \\ 1 \end{pmatrix} - \frac{4}{5} e^{4t} \begin{pmatrix} 2 \\ 3 \end{pmatrix}$

各个方程的最终解为

$y_1 = \frac{8}{5} e^{-t} - \frac{8}{5} e^{4t}$
$y_2 = -\frac{8}{5} e^{-t} - \frac{12}{5} e^{4t}$

##### Simulink 解

从 Simulink/常用模块库中拖出的 Simulink 积分器可用于同时求解这两个常微分方程，如图 5.13 所示。

图 5.14 是通过双击图 5.13 中的 Scope 模块生成的图表。生成的图表是两个方程（$y_1$ 和 $y_2$）相对于时间（$t$）的解。

另一种 Simulink 解法使用与 MATLAB 函数关联的 MATLAB 函数。

图 5.15 是使用特征值和特征向量求解示例 5.6 的 Simulink 框图。

### 5.4 总结

本章旨在让读者了解解决化学工程领域（如流体流动、扩散、反应、质量传递和热量传递）中出现的初值常微分方程所需的数值方法。初值问题（IVP）是一个带有初始条件的常微分方程，该条件确定了未知函数在定义域内给定点的值。在本章中，我们求解了两个特征值为实数的线性微分方程组。特征值是一个数，特征向量是一个向量，两者都隐藏在矩阵中。

### 5.5 习题

1.  使用特征值和特征向量技术求解以下两个常微分方程。

$$
\frac{dy}{dt} = 3x + y, \quad y(0) = -1
$$

$$
\frac{dx}{dt} = 5x - y, \quad x(0) = 2
$$

答案：

$$
x(t) = -\frac{3}{2}e^{2t} + \frac{7}{2}e^{4t}
$$

$$
y(t) = -\frac{9}{2}e^{2t} + \frac{7}{2}e^{4t}
$$

2.  使用消元法求解以下初值问题。

$$
\frac{dx}{dt} = -(y + 5x), \quad x(1) = 0
$$

$$
\frac{dy}{dt} = 4x - y, \quad y(1) = 1
$$

答案：

$$
x(t) = c_1e^{-3t} + c_2te^{-3t}
$$

$$
y(t) = -(2c_1 + c_2)e^{-3t} - 2c_2te^{-3t}
$$

3.  使用消元法求解以下初值问题组。

$$
\frac{dx}{dt} = 6y
$$

$$
\frac{dy}{dt} = x - y
$$

答案：

$$
x(t) = c_1 e^{-3t} + c_2 e^{2t}
$$

$$
y(t) = -\frac{1}{2} c_1 e^{-3t} + \frac{1}{3} c_2 e^{2t}
$$

4.  使用消元法求解以下初值问题组。

$$
\frac{dx}{dt} = x - 2y
$$

$$
\frac{dy}{dt} = 2x - 3y
$$

答案：

$$
x(t) = c_1 e^{-t} + c_2 t e^{-t}
$$

$$
y(t) = c_1 e^{-t} - \frac{c_2}{2} e^{-t} + c_2 t e^{-t}
$$

5.  使用特征值和特征向量求解以下常微分方程。

$$
\frac{dx}{dt} = 3x - 13y, \quad x(0) = 3
$$

$$
\frac{dy}{dt} = 5x + y, \quad y(0) = -10
$$

答案：

$$
x(t) = 3\cos(8t)e^{2t} + \frac{133}{8}\sin(8t)e^{2t}
$$

$$
y(t) = -10\cos(8t)e^{2t} + \frac{25}{8}\sin(8t)e^{2t}
$$

6.  使用特征值和特征向量技术求解以下两个常微分方程。

$$
\frac{dx}{dt} = 2x + 3y
$$

$$
\frac{dy}{dt} = 4x + y
$$

答案：

$$
x(t) = c_1e^{5t} + 3c_2e^{-2t}
$$

$$
y(t) = c_1e^{5t} - 4c_1e^{-2t}
$$

7.  使用消元法求解以下两个常微分方程。

$$
\frac{dy}{dt} = 3x
$$

$$
\frac{dx}{dt} = y
$$

答案：

$$
x(t) = c_1e^{\sqrt{3}t} + c_2e^{-\sqrt{3}t}
$$

$$
x(t) = \sqrt{3}c_1e^{\sqrt{3}t} - \sqrt{3}c_2e^{-\sqrt{3}t}
$$

8.  使用消元法求解以下两个常微分方程。

$$
\frac{dy}{dt} = 2x
$$

$$
\frac{dx}{dt} = 3y
$$

答案：

$$
x(t) = c_1 e^{\sqrt{6}t} + c_2 e^{-\sqrt{6}t}
$$

$$
y(t) = \frac{\sqrt{6}}{3} c_1 e^{\sqrt{6}t} - \frac{\sqrt{6}}{3} c_1 e^{-\sqrt{6}t}
$$

9.  使用消元法求解以下两个常微分方程。

$$
\frac{dy}{dt} = x
$$

$$
\frac{dx}{dt} = 2x - y
$$

答案：

$$
x(t) = c_1 e^t + c_2 t e^t
$$

10. 使用特征值和特征向量技术求解以下两个常微分方程。

$$
\frac{dx}{dt} = 2y
$$

$$
\frac{dy}{dt} = 7y - 6x
$$

答案：

$$
x(t) = 2c_1 e^{3t} + c_2 e^{4t}
$$

$$
y(t) = 3c_1 e^{3t} + 2c_2 e^{4t}
$$

## 参考文献

1.  Griffiths, D.F. and Higham, D.J., 2011. *常微分方程数值方法*. New York, NY: Springer.

## 6 定积分的数值积分

数值积分用于估算定积分的值，当难以找到封闭的积分形式时。积分在称为积分点的有限点集上进行计算，并使用这些值的加权和来近似积分。本章旨在使用各种数值积分方法计算定积分，并使用Python和MATLAB的Simulink图形编程进行验证。积分方法包括辛普森法、梯形法、中点法、布尔法和龙贝格法。

### 学习目标

1.  使用辛普森法则计算定积分。
2.  使用梯形法则估算定积分。
3.  使用中点法则评估定积分。
4.  使用布尔法则计算定积分。
5.  使用龙贝格法则估算定积分的值。
6.  应用Simulink和Python计算定积分。

### 6.1 引言

在某些情况下，很难找到定积分的解析解。然而，可以通过将函数划分为小子区间并近似面积来近似积分。数值积分包括用于计算定积分数值的各种算法。积分通常用于求函数图像下的面积，该面积可以通过将接近零宽度的小切片相加来找到。定积分是使用来自该区域的微小片段或线段对函数下面积的形式化计算。定积分具有起始值和结束值：换句话说，存在一个区间 $[a, b]$，其中 $a$ 和 $b$ 称为极限、界限或边界。

数值积分方法结合积分的评估以获得定积分的近似值。积分在称为积分点的有限点集上进行计算，并使用这些值的加权和来近似积分。在数值分析中，数值积分构成了用于计算定积分数值的各种算法，因此，该术语有时也用于描述微分方程的数值解。数值积分所考虑的基本问题是计算定积分的近似解。它们与解析积分在两个方面有所不同：第一是近似的，不会产生精确的答案；误差分析是数值积分的一个重要方面。第二，它不导致一个初始函数，通过该函数可以根据任意边界确定面积；它仅产生面积的近似数值[1]。定积分是曲线在两个固定界限之间的面积。以下是函数 $f(x)$ 关于 $dx$ 从 $a$ 到 $b$ 的定积分：

$$\int_{a}^{b} f(x)dx \quad (6.1)$$

其中 $a$ 和 $b$ 分别是积分下限和上限，$f(x)$ 是被积函数，$dx$ 是积分变量。实值函数的定积分为：

$$\int_{a}^{b} f(x)dx = F(b) - F(a) \quad (6.2)$$

当区间 $[a, b]$ 上的函数 $f(x)$ 连续时，将该区间划分为 $n$ 个等宽（$h$）的子区间，并从每个子区间中选择一个点 $x_i$。那么该函数的定积分为

$$\int_{a}^{b} f(x)dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i)\Delta x \quad (6.3)$$

积分符号下方的数字（$a$）是积分下限，上方的数字（$b$）是积分上限。数值积分在仅需要定积分的近似值或难以找到封闭形式积分时，用于估计定积分的值。最常用的数值积分技术是辛普森法、梯形法和中点法。辛普森法使用二次函数近似定积分；梯形法使用梯形区域近似定积分；中点法使用矩形近似定积分；布尔法则表示曲线 $y = f(x)$ 下方以及坐标 $x = a$ 和 $x = b$ 之间的面积。龙贝格方法在等距点处计算被积函数，且被积函数必须具有连续导数。龙贝格积分（$I$）使用复合梯形法则进行近似。

### 6.2 辛普森法则

辛普森法则是一种使用二次函数近似定积分值的数值技术。该方法以英国数学家托马斯·辛普森（1710–1761）的名字命名。在辛普森法则中，我们使用矩形来估计曲线下区域的面积。辛普森法则是一种使用多定义二次函数近似定积分的方法；该方法使用抛物线而非直线。在数值分析中，辛普森1/3法是定积分数值近似的一种方法。具体来说，它是以下近似：

![](img/beabda459baeca87c7935bd8bfc650c3_191_0.png)

图 6.1 辛普森法则的图形表示。

$$\int_{a}^{b} f(x)dx = \frac{h}{3} \{f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + \dots + f(x_n)\} \quad (6.4)$$

为了获得定积分的近似值，将主区间划分为偶数个 $n$ 个子区间（图 6.1）。每个步长（宽度）$h$ 可以定义如下：

$$h = \frac{b - a}{n} \quad (6.5)$$

当函数在狭窄区间内与近似装置具有相似形状时，辛普森法则效果最佳。

##### 示例 6.1 辛普森法则的应用

使用辛普森法则对以下定积分进行积分，将其划分为两个子区间。

$$\int_{0}^{1} x^3 dx$$

手动计算定积分，并通过以下方法确认手动计算结果：

- a. 使用 $n$ 个子区间进行辛普森法则的 Simulink/MATLAB 编程。
- b. 编写一个 Python 程序，使用 $n$ 个子区间的辛普森法则计算定积分。

##### 解

将主区间 [0,1] 划分为两个宽度为 $h$ 的子区间，

$$h = \frac{1-0}{2} = \frac{1}{2}$$

代入辛普森法则公式如下：

$$S_n = \frac{h}{3} \left( f(0) + 4f\left(\frac{1}{2}\right) + f(1) \right)$$

代入函数在子区间处的值

$$S_n = \frac{\left(\frac{1}{2}\right)}{3} \left( 0 + 4\frac{1}{8} + 1 \right)$$

定积分的近似数值为

$$S_n = \frac{1}{4} = 0.25$$

定积分的精确值为

$$\int_{0}^{1} x^3 dx = \frac{x^4}{4} = \frac{1}{4} - 0 = \frac{1}{4} = 0.25$$

近似数值与定积分的精确值一致。

##### Simulink 解

使用辛普森法则，求解示例 6.1 的 Simulink 框图如图 6.2 所示。图后是与 Simulink MATLAB 函数相关的 MATLAB 程序。MATLAB 函数连接到三个输入端口：积分下限（$a$）、积分上限（$b$）和子区间数（$n$）。有一个输出端口连接到 Display 模块以释放积分的输出值。以下程序是与 Simulink MATLAB 函数相关的 MATLAB 代码 [2]。

```
function res = simp(a, b, n)
f=@(x)x^3; %the desired function
h=(b-a)/n;
s0=f(a)+f(b);
s1=0;
s2=0;
for i=1:(n-1)
x=a+i*h;
if rem(i, 2)==0
s2=s2+f(x);
else
s1=s1+f(x);
end
end
res=(h/3)*(s0+2*s2+4*s1);
end
```

![](img/beabda459baeca87c7935bd8bfc650c3_193_0.png)

图 6.2 使用辛普森法则求解示例 6.1 中定义的定积分的 Simulink 解。

##### Python 解

此 Python 程序使用辛普森 1/3 法则来确定示例 6.1 中所需定积分的近似解。在实现中，函数输入参数 a、b 和 n 将近似结果返回到 Display 模块 [3]。

```
##### Example 6.1
##### Solution of a definite integral using Simpson’s rule with n
##### subdivisions
def f(x):
    return x**3
##### the lower limit, upper limit, subinterval number
a=0
b=1
n=2
h= (b-a)/n
sum = f(a)+f(b)
d=4
for k in range(1,n):
    x= a+k*h
    sum= sum+ d*f(x)
    d= 6-d
sum= h/3*sum
print("value of the integral= ", sum)
```

执行结果为

value of the integral= 0.25

##### 示例 6.2 辛普森法则的应用

使用辛普森法则估计以下定积分，将其划分为六个子区间。

$$\int_{1}^{4} \frac{1}{2} x^2 dx$$

手动计算定积分，并通过以下方法确认手动计算结果：

- a. 使用 $n$ 个子区间进行辛普森法则的 Simulink/MATLAB 编程。
- b. 编写一个 Python 程序，使用 $n$ 个子区间的辛普森法则计算定积分。

##### 解

六个子区间的步长（$h$）

$$h = \frac{4-1}{6} = \frac{1}{2}$$

从辛普森法则公式开始，

$$S_n = \frac{h}{3} (f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + 2f(x_4) + 4f(x_5) + f(x_6))$$

作为 $x$ 的函数，

$$S_n = \frac{h}{3} \left( f(1) + 4f\left(\frac{3}{2}\right) + 2f(2) + 4f\left(\frac{5}{2}\right) + 2f(3) + 4f\left(\frac{7}{2}\right) + f(4) \right)$$

代入从函数 $f(x)$ 在每个节点处获得的值

$$S_n = \frac{\left(\frac{1}{2}\right)}{3} (0.5 + 4(1.125) + 2(2.0) + 4(3.125) + 2(4.5) + 4(6.125) + 8) = 10.5$$

正确解为

$$\int_{1}^{4} \frac{1}{2} x^2 dx = \frac{x^3}{(2)(3)} = \frac{4^3 - 1^3}{6} = 10.5$$

定积分的近似数值与精确值相同。

##### Simulink 解

图 6.3 是使用辛普森法则的 Simulink 图形编程，表示示例 6.2 中定义的定积分的解。图后是与 MATLAB 函数相关的 MATLAB 代码，其中 $a$ 和 $b$ 分别是区间下限和上限，$n$ 是子区间数。输出端口连接到 Display 模块，并输出两个界限（$a$ 和 $b$）之间的积分值。

以下程序是使用辛普森法则并植入 Simulink MATLAB 函数的 MATLAB 代码。

```
function res = simp(a, b, n)
f=@(x)0.5*x^2; %the desired function
h=(b-a)/n;
s0=f(a)+f(b);
s1=0;
s2=0;
for i=1:(n-1)
    x=a+i*h;
    if rem(i, 2)==0
        s2=s2+f(x);
    else
        s1=s1+f(x);
    end
end
res=(h/3)*(s0+2*s2+4*s1);
```

##### Python 解

"SciPy. Integration" 子包包含许多用于数值近似积分和求解微分方程的函数。使用 Scipy 中可用的辛普森法则，以下程序是 Python 代码，其积分执行值为 10.5。

![](img/beabda459baeca87c7935bd8bfc650c3_195_0.png)

**图 6.3** 使用辛普森法则的 Simulink 框图，演示了示例 6.2 中指定的定积分的解。

##### 示例 6.2
辛普森法则在 Scipy 中可用。
```python
import numpy as np
import scipy.integrate as spi
a=1
b=4
N=6
x=np.linspace(a, b, N-1)
y=0.5*x*x
approx=spi.simps(y, x)
print("value of the integral= ", approx)
```

程序执行结果为

value of the integral= 10.5

##### 示例 6.3 辛普森法则的应用

使用具有四个细分区间（$n=4$）的辛普森法则来近似计算以下定积分。

$$f(x) = \int_{0}^{8} x^{0.5} dx$$

手动计算该定积分，并使用以下方法验证手动计算结果：

- 1. 使用 Simulink/MATLAB 编程实现具有 $n$ 个子区间的辛普森法则。
- 2. 编写一个 Python 程序，使用具有 $n$ 个细分区间的辛普森法则来计算定积分。

##### 解

每个区间的步长计算如下：

$$h = \frac{b-a}{n} = \frac{8-0}{4} = 2$$

计算函数在点 $x_i : [0, 2, 4, 6, 8]$ 处的值

$$f(x_0) = f(0) = 0^{0.5} = 0$$
$$f(x_1) = f(2) = 2^{0.5} = 1.414$$
$$f(x_2) = f(4) = 4^{0.5} = 2$$
$$f(x_3) = f(6) = 6^{0.5} = 2.449$$
$$f(x_4) = f(8) = 8^{0.5} = 2.828$$

将这些值代入辛普森法则公式如下：

$$\int_{0}^{8} x^{0.5} dx \cong \frac{h}{3} [f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + f(x_4)]$$

将函数 $f(x)$ 在每个子区间的值代入

$$\int_{0}^{8} x^{0.5} dx \cong \frac{2}{3} [0 + 4(1.414) + 2(2) + 4(2.449) + (2.828)] \approx 14.85$$

正确的（解析）解

$$\int_{0}^{8} x^{0.5} dx = \left[ \frac{x^{0.5+1}}{1.5} \right]_{0}^{8} = (8^{1.5} - 0^{1.5}) / 1.5 \approx 15.09$$

与精确解析解相比，近似积分的百分比误差

$$E = \left| \frac{15.09 - 14.86}{15.09} \right| \times 100\% = 1.5\%$$

##### Simulink 解

图 6.4 展示了在 MATLAB 中编程实现辛普森法则并链接到 Simulink MATLAB 函数。该 Simulink 框图可通过更改积分限 $(a, b)$ 和子区间数 $(n)$ 的值来求解其他函数。其他函数可以替换 MATLAB 代码中所需的积分函数，以求解其他定积分。以下程序是利用辛普森法则并嵌入在图 6.4 中心位置的 Simulink MATLAB 函数中的 MATLAB 代码。

```matlab
function res = simp(a, b, n)
f=@(x)x^0.5; %the desired function
h=(b-a)/n;
s0=f(a)+f(b);
s1=0;
s2=0;
for i=1:(n-1)
    x=a+i*h;
    if rem(i, 2)==0
        s2=s2+f(x);
    else
        s1=s1+f(x);
    end
end
res=(h/3)*(s0+2*s2+4*s1);
end
```

186 使用 Python® 和 Simulink® 的化学工程数值方法

![](img/beabda459baeca87c7935bd8bfc650c3_198_0.png)

**图 6.4** 采用辛普森法则求解与示例 6.3 相关的定积分的 Simulink 解。

##### Python 解

在此示例中，包含了辛普森法则函数，无需导入 “SciPy. integrate” 库。辛普森函数跟踪运行总和以及与每次函数求值相关的乘数，但被求值的函数是一个实际的 Python 程序，它接受单个参数 x 并返回其值。梯形法则产生可比的结果，以下是使用具有 n 个细分区间的辛普森法则来计算所需定积分的 Python 程序。

```python
##### Example 6.3
##### The program evaluates a definite integral using Simpson's
##### rule with n subdivisions
##### Implementing Simpson's 1/3 rule
def f(x):
    return x**0.5 # The desired function
def simpson(x0,xn, n):
    h= (xn-x0)/n # The step size
    Sum=f(x0)+f(xn)
    for i in range(1,n):
        j = x0 + i*h
        if i%2 == 0:
            Sum = Sum + 2 * f(j)
        else:
            Sum= Sum + 4 * f(j)
    #Finding value
    Sum = Sum * h/3
    return Sum
result = simpson(0,8, 4)
print("The value is: %0.5f" % (result))
```

执行结果为
The value is: 14.85549

### 6.3 梯形法则

梯形法则是一种评估曲线下面积的规则。曲线下面积通过将总面积划分为小梯形来计算，而不是将区间 $[a, b]$ 划分为 $n$ 个相等的子区间，每个子区间的宽度为 $h$，如图 6.5 所示。

$$h = \frac{b - a}{n}$$

使得，

$$a = x_0 < x_1 < x_2 \dots < x_n = b$$

梯形法则近似定积分并使用函数的线性近似。当底层函数平滑时，梯形法则给出的值不如辛普森法则准确，因为辛普森法则使用二次近似，而梯形法则使用线性近似。梯形法则和辛普森法则都给出近似值。相比之下，辛普森法则给出更精确的定积分值。

函数 $f(x)$ 是区间 $[a, b]$ 上的连续函数。此类函数的近似解由下式给出

$$\int_{a}^{b} f(x) dx = \frac{h}{2} \left( f(x_0) + 2f(x_1) + 2f(x_2) + \dots + 2f(x_{n-1}) + f(x_n) \right) \quad (6.5)$$

![](img/beabda459baeca87c7935bd8bfc650c3_199_0.png)

**图 6.5** 梯形法则的图形解释。

##### 示例 6.4 梯形法则的应用

使用具有四个子区间的梯形法则估算以下定积分，并估算绝对误差和相对误差。

$$\int_{0}^{1} x^2 dx$$

手动计算该定积分，并使用以下方法支持手动计算：

- 1. 使用 Simulink/MATLAB 编程实现梯形法则。
- 2. 编写一个 Python 程序，使用具有 $n$ 个细分区间的梯形法则来计算定积分。

##### 解

首先，使用积分上限（$b$）、下限（$a$）和子区间数（$n$）计算步长 $h$：

$$h = \frac{b - a}{n} = \frac{1 - 0}{4} = \frac{1}{4}$$

梯形法则

$$T_n = \int_{0}^{1} x^2 dx = \frac{\left(\frac{1}{4}\right)}{2} \left( f(0) + 2f\left(\frac{1}{4}\right) + 2f\left(\frac{1}{2}\right) + \dots + 2f\left(\frac{3}{4}\right) + f(1) \right)$$

求出不同区间的函数值并代入梯形技术公式

$$T_n = \int_{0}^{1} x^2 dx = \frac{\left(\frac{1}{4}\right)}{2} \left( 0 + 2\left(\frac{1}{16}\right) + 2\left(\frac{1}{4}\right) + \dots + 2\left(\frac{9}{16}\right) + (1) \right) = \frac{11}{32} = 0.344$$

直接积分计算的值

$$\int_{0}^{1} x^2 dx = \frac{x^3}{3} \Big|_{0}^{1} = \frac{1}{3}$$

计算绝对误差

$$\left| \frac{1}{3} - \frac{11}{32} \right| = \frac{1}{192}$$

百分比相对误差为

$$\frac{\left|\frac{1}{3} - \frac{11}{32}\right|}{\frac{1}{3}} = \frac{\frac{1}{192}}{\frac{1}{3}} \times 100\% = 3.1\%$$

##### Simulink 解

使用嵌入在 Simulink MATLAB 函数（图 6.6）中利用梯形法则的 MATLAB 函数，嵌入的 MATLAB 代码遵循图 6.6。该 Simulink 框图可通过更改积分限 (a, b)、子区间数 (n) 和 MATLAB 代码中所需函数的值来求解其他函数。
以下程序是嵌入在 Simulink MATLAB 函数中并位于图 6.6 中心的 MATLAB 代码。该函数可通过更改所需函数来求解其他定积分。

```matlab
function result = Trapz(a, b, n)
f=@(x)x^2; %the desired function
h=(b-a)/n;
sum = 0;
for i=1:(n-1)
    sum = sum +f(a+i*h);
end
result = (h/2)*(f(a)+f(b)+2*sum);
end
```

![](img/beabda459baeca87c7935bd8bfc650c3_201_0.png)

**图 6.6** 在 Simulink/MATLAB 函数中编程实现的梯形法则，用于求解示例 6.4 中指定的定积分。

##### Python 解

在此示例的 Python 编程解中，使用了梯形算法，无需从 Python 库导入函数。函数 (f) 可以更改为任何其他所需函数。梯形法则产生与辛普森法则相当的结果。

```python
##### Example 6.4
##### Python program to evaluate a definite integral using
##### Trapezoidal's rule with n subdivisions
##### Implementing Trapezoidal's rule
def trapezoid(a, b, n):
    f= lambda x: x**2 # the desired function
    sum = 0
    h= (b - a ) / n
    for k in range(n + 1):
        x = a + (k * h)
        summand = f(x)
        if (k != 0) and (k != n):
            summand *= 2
        sum += summand
    return sum * h / 2
##### Example of use
result =trapezoid(0, 1, 4)
print("The calculated value is: %0.5f" % (result))
```

执行结果为

The calculated value is: 0.34375

### 6.4 矩形法则（中点法则）

中点法则通过添加以函数 $f(x)$ 上的点为中点的矩形面积来近似 $f(x)$ 图形与 $x$ 轴之间的面积。假设 $f(x)$ 在区间 $[a, b]$ 上连续。如果划分为 $n$ 个子区间，每个子区间长度为 $h$，且 $m_i$ 是第 $i$ 个子区间的中点，则曲线下面积的近似值估计为

$$M_n = h \sum_{i=1}^{n} f(m_i)$$

中点法则比梯形法则更准确。图 6.7 图形化地展示了中点法则。

##### 示例 6.5 应用中点法则

使用具有四个细分区间的中点法则来计算以下定积分。

##### 6.4 中点法则

中点法则是一种数值积分方法，它通过使用每个子区间的中点来计算函数值，从而近似曲线下方的面积。图6.7提供了中点法则的图形化说明。

考虑积分：

$$\int_{0}^{1} x^2 dx$$

将使用中点法则得到的近似数值积分结果与实际的解析积分值进行比较，并给出中点法则的Python和Simulink/MATLAB编程实现。

##### 解答

该积分的实际值如下：

$$\int_{0}^{1} x^2 dx = \left. \frac{x^3}{3} \right|_{0}^{1} = \frac{1}{3} - \frac{0}{3} = \frac{1}{3}$$

区间长度为：

$$h = \frac{b-a}{n} = \frac{1-0}{4} = \frac{1}{4}$$

有四个子区间：

$$\left[ 0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1 \right]$$

这些子区间的中点为：

$$\left[ \frac{1}{8}, \frac{3}{8}, \frac{5}{8}, \frac{7}{8} \right]$$

使用中点法则计算积分如下：

$$\int_{0}^{1} x^2 dx = \frac{1}{4} \left\{ f\left(\frac{1}{8}\right) + f\left(\frac{3}{8}\right) + f\left(\frac{5}{8}\right) + f\left(\frac{7}{8}\right) \right\}$$

求出函数值并代入：

$$\int_{0}^{1} x^2 dx = \frac{1}{4} \left\{ \frac{1}{64} + \frac{9}{64} + \frac{25}{64} + \frac{49}{64} \right\} = \frac{84}{256} = \frac{21}{64} = 0.328125$$

绝对误差为：

$$|A - B| = \left| \frac{1}{3} - \frac{21}{64} \right| = \frac{1}{192}$$

相对误差是误差占实际值的百分比，由下式给出：

$$\frac{|A - B|}{A} \times 100\%$$

其中$A$是实际值，$B$是我们的估计值。图6.8展示了表示中点法则函数的Simulink模块图。该Simulink模块图可以通过在MATLAB代码中更改积分限（$a$, $b$）、子区间数（$n$）和所需函数的值来用于求解其他函数。

以下中点方法的MATLAB程序基于MATLAB函数（图6.8）。

```matlab
function Result = Midp(a, b, n)
f=@(x)x^2; %the desired function
h=(b-a)/n;
sum = 0;
for i=1:n
    sum = sum + h*(f((a+(a+h))/2));
    a=a+h;
end
Result = sum;
end
```

**图6.8** Simulink中点模块图表示了例6.5中所需定积分的解。

###### Python解答

中点法则在所需区间的每个点之间评估所需函数。使用Python库中的函数实现起来当然要快得多。相比之下，以下Python中的中点方法对于学习函数如何工作很有趣。

```python
##### Example 6.5
##### Python program to evaluate a definite integral using Midpoint's
##### rule with n subdivisions
##### implementing Midpoint's Rule
def midpoint(a, b, n):
    f=lambda x:x**2 # The desired function
    sum = 0
    x_in=((2*n+1)*a-b)/(2*n)
    h=(b-a)/n
    for k in range (1,n+1):
        x=x_in+(k*h)
        sum= sum + f(x)
    return sum*h
##### Example to use
Res = midpoint (0,1,4)
print("The calculated value is: %0.5f" % (Res))
```

程序执行后的结果为：
The calculated value is: 0.32812

### 6.5 布尔法则

该方法以著名的英国数学家乔治·布尔（1815–1864）的名字命名。布尔法则是通过在通用求积公式中令$n = 4$推导出来的，这意味着$f(x)$可以用一个四次多项式来近似。它用于计算定积分，并且只能用于子区间数为$n = 4$的问题（图6.9）。

$$\int_{a}^{b} f(x)dx = \frac{2h}{45} (7y_0 + 32y_1 + 12y_2 + 32y_3 + 7y_4)$$

##### 例6.6 应用布尔法则估算定积分

使用布尔法则估算以下定积分，假设区间数等于4。

$$\int_{0}^{1} \frac{dx}{1+x^2}$$

**图6.9** 布尔法则的图形表示。

将使用布尔法则得到的近似数值积分结果与实际的解析积分值进行比较，并给出布尔法则的Python和Simulink/MATLAB编程实现。

##### 解答

根据给定数据，假设$n = 4$，则：

$$h = \frac{b - a}{4} = \frac{1 - 0}{4} = \frac{1}{4}$$

应用布尔公式：

$$\int_{0}^{1} \frac{dx}{1 + x^2} = \frac{2h}{45} [7y_0 + 32y_1 + 12y_2 + 32y_3 + 7y_4]$$

然后代入在每个子区间获得的值：

$$\int_{0}^{1} \frac{dx}{1 + x^2} = \frac{2h}{45} \left[ 7f(0) + 32f\left(\frac{1}{4}\right) + 12f\left(\frac{1}{2}\right) + 32f\left(\frac{3}{4}\right) + 7f(1) \right]$$

代入：

$$\int_{0}^{1} \frac{dx}{1 + x^2} = \frac{2h}{45} [7(1) + 32(0.9412) + 12(0.8) + 32(0.64) + 7(0.5)] = 0.7855$$

因此，所获得的定积分近似解为0.7855。

###### Simulink解答

Simulink模块图表示了例6.6中指定的定函数的解，如图6.10所示。在MATLAB代码中编程的布尔方法与Simulink MATLAB函数相关联。该Simulink模块图可以通过在MATLAB代码中更改积分限（$a$, $b$）、子区间数（$n$）和所需函数的值来用于求解其他积分。

**图6.10** 利用布尔方法估算例6.6中所需定积分的Simulink模块图。

以下是植入Simulink MATLAB函数中以求解例6.6所需方程的MATLAB代码。

```matlab
function Result = Bool(a, b, n)
f=@(x)1/(1+x^2); %the desired function
h=(b-a)/n;
sum = 7*(f(a)+f(b));
sum = sum +32*(f(a+h)+f(b-h));
sum = sum +12*(f(a+2*h));
Result = 2*sum*h/45;
```

###### Python解答

这里，通过在Python中编程布尔法则来求解例6.6。该程序在区间[0, 1]内并使用$n$个子区间来评估所需的积分。

```python
##### Example 6.6
##### Python program to evaluate a definite integral using Boole method
##### implementing the Boole method
def Boole(a, b, n):
    f=lambda x:1/(1+x**2 )# The desired function
    h = (b-a)/n
    sum = 7*(f(a)+f(b))
    sum = sum +32*(f(a+h)+f(b-h))
    sum = sum+ 12*(f(a+2*h))
    res = 2*sum*h/45
    return res
##### Example to use
res = Boole (0,1,4)
print("The calculated value is: %0.5f" % (res))
```

运行程序后的结果为：
The calculated value is: 0.78553

### 6.6 龙贝格积分与理查森外推法

龙贝格积分是使用数值技术对积分进行的近似计算。该方法改进了通过有限差分法获得的近似结果。龙贝格方法用于估算定积分：

$$\int_{a}^{b} f(x)dx$$

龙贝格积分将复合梯形法则与理查森外推法相结合（表6.1）。复合梯形法则为：

$$I = \int_{a}^{b} f(x)dx = \frac{h}{2} \left[ f(a) + 2 \sum_{i=1}^{n-1} f(x_i) + f(b) \right]$$

其中：

$$h = \frac{b-a}{n}$$
$$x_i = x_{i-1} + h$$

当两个连续的值非常接近时，此过程结束（图6.11）。

**表6.1** 龙贝格积分表

| $h_i$ | $I_i'$ | $I_i''$ | $I_i'''$ | $I_i''''$ |
| :--- | :--- | :--- | :--- | :--- |
| $h$ | $I_1$ | $I_1' = I_2 + \frac{1}{3}(I_2 - I_1)$ | | |
| | | | $I_1'' = I_1' + \frac{1}{3}(I_2' - I_1')$ | |
| $\frac{h}{2}$ | $I_2$ | $I_2' = I_3 + \frac{1}{3}(I_3 - I_2)$ | | $I_1''' = I_1'' + \frac{1}{3}(I_2'' - I_1'')$ |
| | | | $I_2'' = I_2' + \frac{1}{3}(I_3' - I_2')$ | |
| $\frac{h}{4}$ | $I_3$ | $I_3' = I_4 + \frac{1}{3}(I_4 - I_3)$ | | |
| $\frac{h}{8}$ | $I_4$ | | | |

**图6.11** (a) 龙贝格积分和 (b) 理查森外推法的图形表示。

##### 例6.7 应用龙贝格法则

使用龙贝格法则在四个子区间内计算以下定积分。

$$\int_{0}^{8} x^2 dx$$

将手动计算的近似数值积分结果与实际的解析积分值以及利用Python和Simulink/MATLAB编程龙贝格法则得到的结果进行比较。

##### 解答

求步长：

$$h = \frac{b-a}{n} = \frac{8-0}{4} = 2$$
$$f(x) = x^2$$

区间将为：

$$h = 4$$
$$\int_{0}^{8} x^2 dx = \frac{h}{2} \{f(x_0) + 2 f(x_1) + f(x_4)\}$$
$$I_1 = \int_{0}^{8} x^2 dx = \frac{4}{2} \{f(0) + 2 (f(4)) + f(x_4)\}$$
$$I_1 = \int_{0}^{8} x^2 dx = \frac{4}{2} \{(0^2) + 2 (4^2) + (8^2)\} = 192$$

##### 198 使用 Python® 和 Simulink® 的化学工程数值方法

$h = 2$

$\int_{0}^{8} x^2 dx = \frac{h}{2} \left\{ f(x_0) + 2 \left( f(x_1) + f(x_2) + f(x_3) \right) + f(x_4) \right\}$

$I_2 = \int_{0}^{8} x^2 dx = \frac{h}{2} \left\{ f(0) + 2 \left( f(2) + f(4) + f(6) \right) + f(8) \right\}$

$I_2 = \int_{0}^{8} x^2 dx = \frac{2}{2} \left\{ 0^2 + 2 \left( 2^2 + 4^2 + 6^2 \right) + 8^2 \right\} = 176$

$h = 1$

$I_3 = \frac{1}{2} \left\{ 0^2 + 2 \left( 1^2 + 2^2 + 3^2 + 4^2 + 5^2 + 6^2 + 7^2 \right) + 8^2 \right\} = 172$

$h = 0.5$

$I_3 = \frac{0.5}{2} \left\{ 0^2 + 2 \left( 0.5^2 + 1^2 + 1.5^2 + .. + 7.5^2 \right) + 8^2 \right\} = 171$

其余计算列于表 6.2 中。
最终，

$I_1''' = I_2 + \frac{1}{3} (I_2'' - I_1'') = 170.66 + \left( \frac{1}{3} \right) (170.66 - 170.66) = 170.66$

$\int_{0}^{8} x^2 dx = 170.66$

##### Simulink 解法

MATLAB 代码中编程的龙贝格方法与 Simulink MATLAB 函数相关联。通过更改积分限 (a,b)、子区间数 (n) 以及 MATLAB 代码中的目标函数值，Simulink 框图可用于求解其他积分。求解例 6.7 中所需定积分的 Simulink 框图如图 6.12 所示。为达到 h=0.5，程序的 n 值等于 16。

以下是与 Simulink MATLAB 函数相关的龙贝格积分方法的 MATLAB 程序。

```
function Result = Romberg(a, b, n)
f=@(x)x^2; %the desired function
h=(b-a);
r=zeros(2,n+1);
r(1,1)=(f(a)+f(b))/(2*h);
for i = 2:n
rv=0;
for k = 1:2^(i-2)
rv=rv+f(a+(k-0.5)*h);
end
r(2,1)=(r(1,1) + h*rv)/2;
for j=2:i
l=2^(2*(j-1));
r(2,j)=r(2,j-1)+(r(2,j-1)-r(1,j-1))/(l-1);
end
for k=1:i
fprintf('%7.5f', r(2,k));
end
fprintf('\n\n');
h=h/2;
for j=1:i
r(1,j)=r(2,j);
end
end
Result=r(1,n);
end
```

![](img/beabda459baeca87c7935bd8bfc650c3_211_0.png)

图 6.12 应用龙贝格法则的 Simulink 解法，该法则已编程用于求解例 6.7 中确定的定积分。

##### Python 解法

定积分的龙贝格积分方法返回一个单变量函数在区间 [a, b] 上的积分。打印的解表示中间结果的三角形数组。以下 Python 程序使用 Scipy 中可用的龙贝格法则来计算例 6.7 中指定的定积分。

```
##### Example 6.7
##### The program evaluates a definite integral using Romberg's rule
##### Implementing the Romberg method
import numpy as np
from scipy import integrate
f = lambda x: x**2 # The desired function
##### using scipy.integrate.romberg()
res = integrate.romberg(f, 0, 8, show = True)
print("The calculated value is: %0.5f" % (res))
```

例 6.7 中定义的函数的定积分结果如下：

```
Steps StepSize Results
1 8.000000 256.000000
2 4.000000 192.000000 170.666667
4 2.000000 176.000000 170.666667 170.666667
The final result is 170.66666666666666 after 5 function evaluations.
The calculated value is: 170.66667
```

##### 例 6.8 应用龙贝格积分技术

使用龙贝格积分方法求解以下积分

![](img/beabda459baeca87c7935bd8bfc650c3_212_0.png)

将手动计算的近似数值积分结果与实际解析积分值进行比较，并利用 Python 和 Simulink/MATLAB 编程实现龙贝格法则。

##### 解法

首先，从梯形法则开始

![](img/beabda459baeca87c7935bd8bfc650c3_212_1.png)

$$h = \frac{0.5}{2} = 0.25$$

$$I_2 = f(x)dx = \frac{0.25}{2} \left\{ f(0) + 2(f(0.25) + f(0.5) + f(0.75)) + f(1) \right\}$$

$$I_2 = f(x)dx = \frac{0.25}{2} \left\{ 1 + 2(0.8 + 0.667 + 0.5714) + 0.5 \right\} = 0.697$$

$$h = \frac{0.25}{2} = 0.125$$

$$I_3 = \frac{0.125}{2} \left\{ f(0) + 2 \left( \begin{array}{l} f(0.125) + f(0.25) + f(0.375) + f(0.5) + f(0.625) + f(0.75) \\ + f(0.875) \end{array} \right) + f(1) \right\}$$

$$I_3 = \frac{0.125}{2} \left\{ (1) + 2(0.89 + 0.8 + 0.727 + 0.667 + 0.615 + 0.57 + 0.53) + 0.5 \right\} = 0.694$$

表 6.3 列出了其余计算。
利用龙贝格法则的 Simulink 图形化编程如图 6.13 所示，随后是与 MATLAB 函数相关的 MATLAB 代码。
通过双击 Simulink MATLAB 函数块，将出现以下代码。

```
function Result = Romberg(a, b, n)
f=@(x)1/(1+x); %the desired function
h=(b-a);
r=zeros(2,n+1);
r(1,1)=(f(a)+f(b))/(2*h);
for i = 2:n
rv=0;
for k = 1:2^(i-2)
rv=rv+f(a+(k-0.5)*h);
end
r(2,1)=(r(1,1) + h*rv)/2;
for j=2:i
l=2^(2*(j-1));
r(2,j)=r(2,j-1)+(r(2,j-1)-r(1,j-1))/(l-1);
end
for k=1:i
fprintf('%7.5f', r(2,k));
end
fprintf('\n\n');
h=h/2;
for j=1:i
r(1,j)=r(2,j);
end
end
Result=r(1,n);
end
```

表 6.3

例 6.8 中指定定积分的龙贝格积分方法

| $h_i$ | $I_i$ | $I_i'$ | $I_i''$ |
| :--- | :--- | :--- | :--- |
| $h$ | 0.708 | 0.697 + 1/3 (0.697 - 0.708) = 0.6933 | 0.6931 + 1/3 (0.693 - 0.6933) = 0.6929 |
| $\frac{h}{2}$ | 0.697 | 0.694 + 1/3 (0.694 - 0.697) = 0.693 | |
| $\frac{h}{4}$ | 0.694 | | |

![](img/beabda459baeca87c7935bd8bfc650c3_214_0.png)

图 6.13 利用龙贝格积分方法求解例 6.8 中确定的定积分的 Simulink 程序。

##### Python 解法

在此示例中，龙贝格函数从内置 Python 库 “SciPy.integrate” 中导入。我们使用 “SciPy.integrate” 对从限制 (a 到 b) 的可调用函数进行龙贝格积分。龙贝格法则在 SciPy 中可用。

```
##### Example 6.8
##### The program evaluates the definite integral using Romberg’s rule
##### import scipy.integrate
from scipy import integrate
f = lambda x: 1/(1+x) # desired function
##### using scipy.integrate.romberg()
res = integrate.romberg(f, 0, 1, show = True)
print(res)
```

程序执行结果如下

```
Steps StepSize Results
1 1.000000 0.750000
2 0.500000 0.708333 0.694444
4 0.250000 0.697024 0.693254 0.693175
8 0.125000 0.694122 0.693155 0.693148 0.693147
16 0.062500 0.693391 0.693148 0.693147 0.693147 0.693147
32 0.031250 0.693208 0.693147 0.693147 0.693147 0.693147 0.693147
The final result is 0.6931471805622968 after 33 function evaluations.
0.6931471805622968
```

### 6.7 总结

数值积分根据一组被积函数 $f(x)$ 的数值来计算定积分。最广泛使用的数值积分方法是中点法则、梯形法则和辛普森法则。中点法则使用矩形面积来近似定积分，而梯形法则使用梯形近似来近似定积分。当难以找到封闭形式或仅需要定积分的近似值时，我们可以使用数值积分来估计定积分的值。最广泛使用的数值积分方法是中点法则、梯形法则和辛普森法则。

### 6.8 习题

1.  使用梯形法则，取 $h = 0.5$、$0.25$ 和 $0.125$ 求解积分。然后使用龙贝格积分方法获得更好的估计值。与 Simulink 和解析解进行比较。

$$f(x) = \int_{0}^{1} \frac{1}{1+x} dx$$

2.  使用辛普森法则，取 $n = 4$（$n = \text{偶数}$）估计近似值。与 Simulink 和解析解进行比较。

$$\int_{2}^{10} x^3 dx$$

答案：2496

3.  使用梯形法则，取 $n = 10$ 计算以下定积分的近似值。与 Simulink 和解析解进行比较（$\ln(2) = 0.69314$）。

$$f(x) = \int_{1}^{2} \frac{1}{x} dx$$

答案：0.694

4.  使用辛普森法则，取 $n = 6$（注意 $n$ 应为偶数）计算以下定积分的近似值。与 Simulink 和解析解进行比较。

$$\int_{0}^{2} f(x) dx = \int_{0}^{2} \frac{1}{(x+1)^{0.5}} dx$$

答案：1.4642

5.  使用中点法则，取 $n = 4$ 获得以下定积分的近似值。与 Simulink 和解析解进行比较。

$$\int_{-0.5}^{3.5} f(x) dx = \int_{-0.5}^{3.5} 0.25 x^3 dx$$

答案：9

6.  使用中点法则，取 $n = 3$ 获得以下定积分的近似值。与 Simulink 和解析解进行比较。

$$\int_{1}^{5} x(2-x) dx$$

答案：$-16.7407$

7.  使用布尔法则，取 $n = 4$ 获得以下定积分的近似值。与 Simulink 和解析解进行比较。

$$\int_{0.2}^{0.6} (x^2 + 1)^{-1} dx$$

答案：0.343

##### 8. 使用布尔法则求以下定积分的近似值（$h = 0.5$）。与Simulink和解析解进行比较。

$$\int_{0}^{4} (x^2 + 1)^{-1} dx$$

答案：1.3624

##### 9. 使用龙贝格积分法和梯形法则求近似值（$h = 0.5, 0.25, 	ext{和 } 0.125$）。将近似值与Simulink和解析解进行比较。

$$\int_{0}^{1} (x + 1)^{-1} dx$$

答案：0.6931

##### 10. 使用龙贝格积分法和梯形法则求以下定积分的近似值（取 $h = 0.5$）。将近似值与Simulink和解析解进行比较。

$$\int_{0}^{1} (x^2 + 1)^{-1} dx$$

答案：0.7853

## 参考文献

1.  Davis, P.J. and Rabinowitz, P., 2014, *《数值积分方法》*. Orlando, FL: Academic Press Inc.
2.  Woodford, C. and Phillips, C., 2012, *《附带实例的数值方法》*. Cham: Springer International Publishing.
3.  Kong, Q., Siauw, T. and Bayen, A., 2020, *《Python编程与数值方法：工程师与科学家指南》*. Amsterdam: Elsevier Science.

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 7 常微分方程的数值解

常微分方程（ODE）是描述一个或多个自变量函数及其导数之间关系的数学方程。微分方程对化学工程师至关重要，因为它们是任何涉及速率变化问题的数学建模的基本工具。本章介绍了欧拉法、中点法、休恩法、龙格-库塔法和皮卡迭代法来求解不同的ODE。这些方法以不同的途径和数值精度产生所需ODE的积分值。

### 学习目标

1.  使用欧拉法求解ODE。
2.  利用中点法求解ODE。
3.  使用休恩法求解ODE。
4.  应用四阶龙格-库塔（RK4）法。
5.  应用皮卡迭代法。
6.  使用Python和Simulink求解ODE。

### 7.1 引言

求解微分方程是数学家和工程师的一项基本技能。然而，许多微分方程无法使用传统的符号计算（分析）来求解。因此，需要一种更高级的求解方法来解决更复杂或冗长的微分方程。相应地，解的数值近似被用作一种求解方法，并且对于实际目的通常已经足够。

微分方程是包含一个或多个函数及其导数的方程；它包含的导数可以是常导数或偏导数。一个ODE包含一个或多个关于一个自变量的函数。不同的数值方法被用于求解ODE的数值近似；根据所需的值，这些方法被用来寻找ODE解的数值近似。在几种情况下需要ODE的积分解，这种用途被称为“数值积分”。数值积分背后的原因是，许多微分方程无法使用符号计算求解，因为它们需要长时间的计算并且是复杂的方程。在工程和实际应用中，ODE是从实际应用中提取的，并且需要积分，因此解的数值近似足以提供准确的结果。本章研究的各种算法可用于计算ODE的积分值，每种算法都有不同的方法和精度水平。本类中的每个示例都通过手动数值解法求解，并使用Simulink/MATLAB和Python进行验证。解释不同求解方法的目的是让读者了解软件使用，跟上技术进步，并利用可用资源。欧拉解法有两种主要方法，即显式和隐式，本章将分别介绍。此外，其他方法，如中点法、休恩法、龙格-库塔法和皮卡迭代法，也在求解方法中进行了解释。

### 7.2 欧拉法（显式方法）

在求解ODE的积分值时，使用一种称为欧拉法的求解方法。根据案例研究，有两种主要的解法，即显式或隐式。参数是基于确定性解中的先前级别计算的，因此它使用前向或中心差分方法。欧拉法是一种用于求解具有给定初始值的ODE的数值过程。虽然这种方法不会输出高精度的值，但它易于求解，并有助于理解ODE的数值方法途径。只要给出了初始值，欧拉法就可以用来求解ODE。尽管该方法不如其他数值解法准确或高效，但它有助于理解一般的ODE数值方法解。图7.1展示了欧拉法的求解方法，其中取初始坐标点，并根据步长和数值显示的趋势求解下一个坐标。欧拉法是一种一阶方法，使用以下一阶ODE。

$$\frac{dy}{dx} = f(x, y), \quad y(x_o) = y_o$$

欧拉法的解基于以下方程：

$$y_{i+1} = y_i + hf(x_i, y_i)$$

**图 7.1** 欧拉解释的数值方法。

其中 $h$ 是步长。

##### 示例 7.1 应用前向欧拉法

使用显式欧拉法和步长 $h = 0.1$ 求解以下初始值ODE，计算 $x = 1.4$ 时的 $y$ 值。

$$\frac{dy}{dx} = 3x^2y$$

考虑以下初始条件

$$y(x_o) = y_o \rightarrow y(1) = 2$$

将欧拉法、Simulink和Python获得的近似结果与实际解析解值进行比较

$$y(x) = 2 * e^{x^2 - 1}$$

##### 解

在欧拉方程中，$f(x_i, y_i)$ 是导数方程 $\frac{dy}{dx}$，并按此代入。已知初始条件，在 $x_o = 1$ 时，$y(1) = 2$，我们首先将步长加到 $x$ 的初始值上，$x = x + h$。在每一步，$x$ 和 $y$ 的值取自上一步求解的结果，这就是为什么该方法需要一个初始值才能工作。

$$x_1 = 1.1$$
$$y_1 = y_o + hf(x_o, y_o)$$
$$y_1 = 2 + 0.1f(1, 2)$$
$$y_1 = 2 + 0.1[3(1)^2 2] = 2.6$$

$$x_2 = 1.2$$
$$y_2 = y_1 + hf(x_1, y_1)$$
$$y_2 = 2.6 + 0.1f(1.1, 2.6)$$
$$y_2 = 2.6 + 0.1[3(1.1)^2 2.6] = 3.544$$

$$x_3 = 1.3$$
$$y_3 = y_2 + hf(x_2, y_2)$$
$$y_3 = 3.544 + 0.1f(1.2, 3.544)$$
$$y_3 = 3.544 + 0.1[3(1.2)^2 3.544] = 5.075$$

$x_4 = 1.4$

$y_4 = y_3 + hf(x_3, y_3)$

$y_4 = 5.0747 + 0.1f(1.3, 5.0747)$

$y_4 = 5.0747 + 0.1[3(1.3)^2 5.0747] = 7.648$

##### Simulink和MATLAB解

在Simulink/MATLAB中求解ODE将有助于理解ODE求解中使用的操作图，并为读者提供更多求解选项。因此，这里提供了一个详细的分步解决方案。首先，启动MATLAB，然后启动Simulink，在Simulink中，从建模/设置，在求解器页面，指定开始时间、停止时间、固定步长和求解器（图7.2）。

图7.3和图7.4展示了描述示例7.1求解的Simulink框图，无需编写任何MATLAB代码。第一个积分器生成变量 $x$，而第二个积分器产生 $y$ 的值。显示的结果是 $x_4 = 1.4$ 时所需的值，为7.648，与手动欧拉法求解得到的值相似，精确到小数点后三位。另一种方法是使用Simulink库中“用户定义函数”下的“MATLAB函数”，其中可以从Simulink创建的图中提取代码。求解ODE积分并在特定点输出值所需的MATLAB函数在示例7.1中给出。所呈现的MATLAB代码可用于求解类似的ODE，只需更改函数‘f’（第2行）右侧的方程。此外，需要指定区间 $[a, b]$ 以及步长 $h$ 和初始值 $y_o$。代码写在双击“MATLAB函数”后显示的区域（图7.4）。

**图 7.2** Simulink积分器的求解器设置，用于在示例7.1的求解案例中使用前向欧拉法。

### 7.3 后向欧拉法（隐式方法）

在数值分析和科学计算中，后向欧拉法（或隐式欧拉法）是求解常微分方程（ODE）最基本的数值方法之一。隐式方法通过求解一个涉及系统当前状态和后续状态的方程来找到解。在此方法中，我们必须求解一个方程来找到 $y_{i+1}$。求解此方法会得到一个代数方程，在某些情况下需要使用不动点迭代。与欧拉显式方法相比，求解此方程需要更多时间，但能获得更高精度的解。考虑以下一阶初值常微分方程：

$$\frac{dy}{dx} = f(x, y), \quad y(x_o) = y_o$$

后向欧拉（隐式）方法为：

$$y_{i+1} = y_i + hf(x_{i+1}, y_{i+1})$$

新的近似值 $y_{i+1}$ 出现在方程的两边，因此该方法需要求解一个关于未知数 $y_{i+1}$ 的代数方程。图 7.10 展示了后向欧拉法的表示。

##### 示例 7.3 使用后向欧拉法（隐式方法）求解 ODE

后向欧拉法是一种用于求解给定初值 ODE 的一阶数值过程。考虑以下具有初始条件 $y(0)=1$ 和步长 $h=0.025$ 的一阶微分方程，求 $y(0.1)$。

$$\frac{dy}{dx} = x + y + xy$$

使用 Python 和 Simulink/MATLAB 编程验证手动解。

##### 示例 7.2 使用欧拉显式方法求解 ODE

前向欧拉（显式）方法是一种用于求解给定初值 ODE 的一阶数值过程。考虑以下具有初始条件 $y(0)=1$ 和步长 $h=0.025$ 的一阶微分方程，求 $y(0.1)$。

$$\frac{dy}{dx} = x + y + xy$$

##### 手动解

将函数指定为 ODE 的右侧。

$$f(x,y) = x + y + xy$$

根据初始条件和以下步长，

$$x_o = 0, y_o = 1, h = 0.025$$

利用欧拉法公式，

$$y_i = y_{i-1} + hf(x_{i-1}, y_{i-1})$$

将初始值代入欧拉格式以计算 $y_1$，

$$y_1 = y_o + hf(x_o, y_o) = 1 + 0.025 f(0,1)$$
$$y_1 = 1 + 0.025 \times (0 + 1 + 0 \times 1) = 1.025$$

因此，

$$y(0.025) = 1.025$$

类似地，我们可以计算 y(0.05) 到 y(0.1)，如表 7.1 所示。
在 x= 0.1 处的精确解析解为 1.11589，因此与显式欧拉法相比，所得值的误差百分比为 0.38%。

##### Simulink/MATLAB 解

Simulink 是 MATLAB 中的图形化编程环境。欧拉法设置如图 7.6 所示，其中通过 following, modeling/model settings 选择欧拉法。在配置参数页面上，将默认值更改为图 7.6 所示的值（开始时间、停止时间、类型、求解器和固定步长）。使用欧拉法的整个 Simulink 程序如图 7.7 所述。执行 Simulink 程序输出 x= 0.1 处的 y 值为 1.112。该值与手动计算中找到的值相同。
另一种方法是在 MATLAB 中编写欧拉法程序，并将 MATLAB 代码嵌入到 MATLAB 函数中（图 7.8）。MATLAB 函数有四个输入：区间下限 (a)、区间上限 (b)、步长 (h) 和 y 的初始条件 (yo)。运行 Simulink 程序会得到与之前相同的 y 结果 (1.112)。
以下程序是嵌入在图 7.8 的 MATLAB 函数中的 MATLAB 代码。该程序代表了欧拉法与 Simulink MATLAB 函数的结合，用于求解示例 7.2 中描述的 ODE。通过更改函数后的方程，MATLAB 代码可用于求解其他 ODE。

表 7.1
显式欧拉法

| i | x | y |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 0.025 | 1.025 |
| 2 | 0.05 | 1.051891 |
| 3 | 0.075 | 1.080753 |
| 4 | 0.1 | 1.111673 |

图 7.6 将求解器设置为例 7.2 的前向欧拉法。

常微分方程的数值解

215

图 7.7 使用示例 7.2 的不动点迭代欧拉法的 Simulink 解。

图 7.8 使用示例 7.2 中定义的 ODE 的欧拉法的 Simulink MATLAB 函数。

```
function Res = euler(a, b, h, y0)
f = @(x, y) (x+y+x*y);% ODE
x = a:h:b;
n = (b-a)/h;
y=zeros(size(x));
y(1)=y0;
for i=1:n
    y(i+1) =y(i) + h*f(x(i),  y(i));
end
    Res=y(i+1);
end
```

##### Python 解

下面展示了示例 7.2 的 Python 编程解，以增强读者的编程技能。在此解中，创建了函数 Euler 并在代码末尾调用。图 7.9 描绘了运行 Python 程序后生成的近似数值解。

```
##### Euler method numerical approximation
import numpy as np
from matplotlib import pyplot as plt
x0 = 0
y0 = 1 # initial conditions
xf = 0.1  # the final interval of the independent variable
n = 5   # number of steps
h= 0.025
x = np.linspace(x0,xf, n)
def f(x, y):
    return x+y+x*y
##### set the intial conditios
y = np.zeros([n])
y[0] = y0
print("x_n\t            y_n")
for i in range(1,n):
    y[i] =  y[i-1] + h*f(x[i-1], y[i-1])
for i in range(n):
    print(format(x[i], '4f'), "\t", format(y[i], '4f'))
##### plot section
plt.plot(x, y, '-o')
plt.xlabel("x")
plt.ylabel("y")
plt.grid(True)
plt.axis([0,0.12,1,1.12])
plt.title("Euler Approximation Solution")
plt.grid(True)
plt.show()
```

图 7.9 示例 7.2 中指定的 ODE 的 Python 数值近似解。

结果

| x_n | y_n |
|---|---|
| 0.000000 | 1.000000 |
| 0.025000 | 1.025000 |
| 0.050000 | 1.051891 |
| 0.075000 | 1.080753 |
| 0.100000 | 1.111673 |

##### Python 解

Python 程序用于求解示例 7.1 中陈述的初值问题（IVP）。近似数值积分值和精确解析解如图 7.5 所示。该图显示了使用前向欧拉法的近似解和精确解析解。图 7.5 显示随着 x 值的增加，由于累积误差，差距越来越大。通过减小步长可以缩小近似解和精确解之间的差异，因为减小步长会提高解的精度。使用 Spyder 编辑器版本五来编辑和运行以下 Python 代码。

```
##### Euler method numerical approximation
import numpy as np
from matplotlib import pyplot as plt
x0 = 1
y0 = 2 # initial conditions
xf = 1.4 # the final interval of the independent variable
n = 5 # number of steps
h= 0.1
x = np.linspace(x0,xf, n)
##### define the function dy/dx = x+2y
def f(x, y):
    return 3*(x**2)*y
##### set the intial conditios
y = np.zeros([n])
y[0] = y0
for i in range(1,n):
    y[i] = y[i-1] + h*f(x[i-1], y[i-1])
print("x_n\t y_n")
for i in range(n):
    print(x[i], "\t", format(y[i], '6f'))
##### plot section
x_true = np.linspace(1,1.4,10)
y_true = 2*np.exp(x_true**2-1)
plt.plot(x, y, 'o-', x_true, y_true, 'r')
plt.axis([1,1.45,2,8])
plt.legend(['Euler', 'True'])
plt.xlabel("x")
plt.ylabel("y")
plt.grid(True)
plt.title("Euler Solution of $y'=3x^2y$, y(1)=2$")
plt.show()
```

图 7.5 Python 编程的欧拉法与示例 7.1 中定义的 ODE 的精确解析解的比较。

以下 MATLAB 代码代表了前向欧拉法，它结合了 Simulink MATLAB 函数来求解示例 7.1 中定义的以下初值问题（IVP）。

```
function Res = euler(a, b, h, y0)
f = @(x, y) (3*x^2*y);% ODE
x = a:h:b;
n = (b-a)/h;
y=zeros(size(x));
y(1)=y0;
for i=1:n+1
    k1 = f(x(i), y(i));
    y(i+1) = y(i) + h*(k1);
end
Res=y(i+1);
end
```

图 7.3 使用示例 7.1 中定义的方程的欧拉法的 Simulink 框图。

图 7.4 使用示例 7.1 中指定的方程的欧拉法的 Simulink 框图，停止时间为四。

##### 手动求解

后向欧拉法的公式为

$$y_i = y_{i-1} + hf(x_i, y_i)$$

将函数置于方程的右侧

$$f(x, y) = x + y + xy$$

代入，

$$i = 1, x = 0.025$$
$$y_1 = y_o + hf(x_1, y_1) = y_o + h(x_1 + y_1 + x_1y_1)$$
$$i = 2, x = 0.05$$
$$y_2 = y_1 + hf(x_2, y_2) = y_1 + h(x_2 + y_2 + x_2y_2)$$
$$i = 3, x = 0.075$$
$$y_3 = y_2 + hf(x_3, y_3) = y_2 + h(x_3 + y_3 + x_3y_3)$$
$$i = 4, x = 0.1$$
$$y_4 = y_3 + hf(x_4, y_4) = y_3 + h(x_4 + y_4 + x_4y_4)$$

整理得，

$$(h + x_1h - 1)y_1 + 0 + 0 + 0 = -hx_1 - y_o$$
$$y_1 + (h + x_2h - 1)y_2 + 0 + 0 = -hx_2$$
$$0 + y_2 + (h + x_3h - 1)y_3 + 0 = -hx_3$$
$$0 + 0 + y_3 + (h + x_4h - 1)y_4 = -hx_4$$

以下的 Python 程序求解上述线性代数方程组。$x_1$ 到 $x_4$ 的结果在 Python 程序下方显示。

```python
##### Solving a set of linear algebraic equations,
import numpy as np
x0=0
y0=1
h=0.025
a1=h+h*0.025-1
a2=h+h*0.05-1
a3=h+h*0.075-1
a4=h+h*0.1-1
A1=[a1, 0,0,0]
A2=[1, a2,0,0]
A3=[0, 1,a3,0]
A4=[0,0,1,a4]
A = np.array([A1,A2 , A3 , A4 ])
B = np.array([-h*0.025-y0, -h*0.05, -h*0.075, -h*0.1])
X = np.linalg.inv(A).dot(B)
print(" ")
print(X)
```

答案以 1×4 矩阵形式显示，每一列代表解中的一个步骤，最后一列对应 x=0.1。

[1.02694035 1.05590793 1.08699595 1.12030431]

##### Simulink 和 MATLAB 求解

Simulink 是 MATLAB 的一种图形化编程语言，有助于理解解的关联和整体情况。在 Simulink 页面上，点击工具栏中的“建模”，然后选择“模型设置”以更改配置参数。选择求解器类型，并指定开始时间、停止时间和步长（图 7.11）。

图 7.12 展示了 Simulink 框图。在停止时间 0.1 时，显示的 y 值为 1.12。在 Simulink 中求解例 7.3 的另一种方法是使用 MATLAB 函数（图 7.13）。Simulink MATLAB 函数需要编写描述后向欧拉法的 MATLAB 代码。该 MATLAB 函数包含四个输入端口：下限区间 (a)、上限区间 (b)、步长 (h) 和初始条件 ($y_o$)，以及一个连接到 Display 的输出端口。Display 输出上限区间处的 y 值。

下面显示的 MATLAB 代码代表了隐式欧拉法与 Simulink MATLAB 函数的结合，用于求解例 7.3 中定义的以下常微分方程。

```matlab
function Res = Im_euler(a, b, h, y0)
f = @(x, y) (x+y+x*y);% ODE
    %f - this is your y prime
    xinit = a;
    yinit = y0;
    xfinal = b;
%h - step size

n = (xfinal-xinit)/h; %Calculate steps

% Initialize arrays...
% The first elements take xinit
% yinit correspondingly, the rest fill with 0s.
x = [xinit zeros(1,n)];
y = [yinit zeros(1,n)];

%Numeric routine
for i = 1:n
    x(i+1) = x(i)+h;
    ynew = y(i)+h*(f(x(i), y(i)));
    y(i+1) = y(i)+h*f(x(i+1), ynew);
end
Res = y(i+1);
End
```

##### Python 求解

下面的 Python 程序使用后向欧拉法求解例 7.3 中给出的方程。运行 Python 程序会产生以下数值近似结果，包含在步长 h (0.025) 下不同 x 值对应的 y 值。

```python
#Backward Euler method (Implicit method)
from scipy.optimize import fsolve
import numpy as np
x0=0
tspan =[0,0.1]
y0= 1
n=5
x1=0
def f( x, y ):
    return (x + y + x * y)
##### Backward Euler method (Implicit)
def backward_euler ( f, tspan, y0, n ) :
    x = np.zeros ( n + 1 )
    y = np.zeros ( n + 1 )
    h = 0.025
    x[0] = 0
    y[0] = 1
    print (" "), print (" Solution ")
    print ("x y"), print ("--- -----")
    for i in range ( 0, n ):
        to = x[i]
        yo = y[i]
        tp = x[i] + h
        yp = yo + h * f ( to, yo )
        yp = fsolve (backward_euler_residual, yp, args = (f, to, yo, tp))
        x[i+1] = tp
        y[i+1] = yp
        print ("%.3f"%x[i], "%.3f"%y[i])
    return x, y
def backward_euler_residual ( yp, f, to, yo, tp ) :
    value = yp - yo - ( tp - to ) * f ( tp, yp ) ;
    return value
backward_euler ( f, tspan, y0, n )
```

运行 Python 代码得到的结果如下：

Solution
x  y
--- -----
0.000 1.000
0.025 1.027
0.050 1.056
0.075 1.087
0.100 1.120

### 7.4 中点法

中点法求解一阶常微分方程的积分，并找到函数在特定点的值。中点数值方法使用中点 $\left(x_{i+\frac{1}{2}}, y_{i+\frac{1}{2}}\right)$ 处的导数来计算 $y_{i+1}$，并结合一个初值问题。中点法通过研究初始值和期望点之间中点处的值的趋势来求解期望解。找到中点的斜率和值可以提高解的精度，并输出较低的误差百分比。图 7.14 是中点数值方法的示意图。它首先估计 $y_{i+\frac{1}{2}}$，然后使用中点处的导数来计算 $y_{i+1}$，针对以下常微分方程

$$\frac{dy}{dx} = f(x,y), \quad y(0) = y_o$$

使用中点数值方法，

$$y_{i+1} = y_i + k_2 h$$

其中 $k_1$

$$k_1 = f(x_i, y_i)$$

以及 $k_2$

$$k_2 = f\left(x + \frac{h}{2}, y_i + \frac{h}{2} k_1\right)$$

##### 例 7.4 应用中点数值方法

使用中点法和步长 1.5 ($h = 1.5$) 求解初值常微分方程，以找到 $y(3)$。

$$\frac{dy}{dx} = 3e^{-x} - 0.4y, \quad y(0) = 5$$

使用 Python 和 Simulink/MATLAB 编程验证手动计算。

##### 求解

起始的初始条件为 $x_0 = 0$, $y_o = 5$, $h = 1.5$

因此，在 $x_1 = 0 + h = 0 + 1.5 = 1.5$ 处

求

$$k_1 = f(x_i, y_i) = f(0, 5) = 3 * e^0 - 0.4(5) = 1$$

计算

$$k_2 = f\left(x + \frac{h}{2}, y_i + \frac{h}{2} k_1\right) = f\left(0 + \frac{1.5}{2}, 5 + \frac{1.5}{2}(1)\right)$$

$$= f(0.75, 5.75) = 3 * e^{-0.75} - 0.4(5.75) = 0.8829$$

在 $x_1 = 1.5$ 处的 $y_1$ 值

$y_1 = y_0 + k_2h = 5 - 0.8829(1.5) = 3.676$

在 $x_2 = 3$ 处，$k_1$ 的值

$k_1 = f(x_1, y_1) = f(1.5, 3.676) = 3 * e^{-1.5} - 0.4(3.676) = -0.8$

计算得到的 $k_2$ 值

$k_2 = f\left(x + \frac{h}{2}, y_1 + \frac{h}{2} k_1\right) = f\left(1.5 + \frac{1.5}{2}, 3.676 + \frac{1.5}{2}(-0.8)\right)$

$= f(2.25, 3.075) = 3 * e^{2.25} - 0.4(3.075) = -0.9138$

在 $x_2 = 3$ 处计算得到的 $y_2$ 值

$y_2 = y_1 + k_2h = 3.676 - 0.9138(1.5) = 2.305$

##### Simulink 和 MATLAB 求解

对于本例，创建了一个 Simulink 图，并将 MATLAB 函数从 Simulink 库拖到工作环境中，以求解例 7.4 中描述的初值问题。图 7.15 展示了以 MATLAB 函数为中心的 Simulink 框图，该函数连接在四个输入端口和一个输出 Display 之间。

四个输入端口分别是下限区间 (a)、上限区间 (b)、步长 (h) 和 y 的初始值 (y₀)。Display 图标输出上限区间或仿真停止时间（即 3）处的 y 值。该图之后是嵌入的 MATLAB 函数。以下 MATLAB 代码将中点法与 Simulink MATLAB 函数结合编程，用于求解例 7.4 中描述的常微分方程。

```matlab
function Res = midpt(a, b, h, y0)
f = @(x, y) (3*exp(-x)-0.4*y);% ODE
x = a:h:b;
n = (b-a)/h;
y=zeros(n);
y(1)=y0;
  for i=1:n
      k1 = f(x(i), y(i));
      k2 = f(x(i)+h/2, y(i)+k1*h/2);
      y(i+1) =y(i) + h*(k2);
  end
Res=y(i+1);
end
```

##### Python 求解

以下 Python 代码使用中点法求解例 7.4 中指定的常微分方程。除非常微分方程的右侧关于因变量是线性的，否则每个中点步骤都需要求解一个隐式非线性方程。使用中点公式，用户可以计算代表具有初值的方程的正规微分解的曲线。

```python
##### Midpoint method python program
import numpy as np
##### initial conditions
x0 = 0
y0 = 5
##### The calculating point
xn = 3
n = 2
h = (xn-x0)/n
step= h
print('\n----------SOLUTION----------')
##### function to be solved
def f(x, y):
    return 3*np.exp(-x)-0.4*y
##### using the midpoint formula
for i in range(n):
    k1 = h * (f(x0, y0))
    k2 = h * (f((x0+h/2), (y0+k1/2)))
    yn = y0 + k2
    x0 = x0+h
    print("at x = ", x0,",", yn =", yn)
    y0 = yn
```

运行 Python 代码使用中点法求解例 7.4 中给定方程得到的结果如下：

### 7.5 休恩法

休恩法考虑了解曲线在区间两端的切线，其中一条高估了理想的纵坐标，另一条则低估了（图7.16）。休恩法涉及在区间的初始点和终点确定两个导数。这个过程依赖于预测y的新值，然后根据在该新值处计算的斜率对其进行修正。然后对这两个导数取平均值，以获得整个区间改进的斜率估计值。预测线应仅基于右端点切线的斜率构建，该斜率使用欧拉方法近似。

$$\frac{dy}{dx} = f(x, y), \quad y(0) = y_o$$

休恩法涉及在区间的初始点和终点确定两个导数。

$$k_1 = f(x_i, y_i)$$
$$k_2 = f(x + h, y_i + k_1 h)$$

计算得到的 $y_{i+1}$

$$y_{i+1} = y_i + h \left( \frac{k_1 + k_2}{2} \right)$$

![](img/beabda459baeca87c7935bd8bfc650c3_238_0.png)

图 7.16 休恩数值方法的图形描述。

##### 示例 7.5 应用休恩法

使用休恩法求解以下初值非线性常微分方程，以找到 $x = 5$ 时的 $y$ 值，步长 $h = 0.5$

$$\frac{dy}{dx} = \frac{100 + y}{5x}, \quad y(0.5) = 20$$

通过 Python 和 Simulink/MATLAB 编程实现休恩法，以验证手动计算的答案。

##### 解

初始条件，在 $x_o = 0.5$ 时，$y_o = 20$，或 $y(0.5) = 20$

将函数设为方程的右侧。

$$f(x, y) = \frac{100 + y}{5x}$$

在

$$x_1 = 0.5 + h = 0.5 + 0.5 = 1.0$$

$$k_1 = f(x_o, y_o) = f(0.5, 20) = \frac{100 + 20}{5(0.5)} = 48$$

$$k_2 = f(x_o + h, y_o + k_1h) = f(0.5 + 0.5, 20 + 48 * 0.5) = f(1, 44) = \frac{100 + 44}{0.5(1)} = 28.8$$

计算得到的 $y_1$

$$y_1 = y_o + h \left( \frac{k_1 + k_2}{2} \right) = 20 + 0.5 \left( \frac{48 + 28.8}{2} \right) = 39.2$$

使用可分离变量积分法得到的常微分方程的精确解析解

$$\frac{dy}{dx} = \frac{100 + y}{5x}$$

重新排列为可分离变量积分格式

$$\int_{y_o}^{y} \frac{dy}{100 + y} = \frac{1}{5} \int_{x_o}^{x} \frac{dx}{x}$$

积分

$$\ln \left( \frac{100 + y}{100 + y_o} \right) = \frac{1}{5} \ln \left( \frac{x}{x_o} \right)$$

简化

$$y = (100 + y_o) \left( \frac{x}{x_o} \right)^{\frac{1}{5}} - 100 = 120 \left( \frac{1}{0.5} \right)^{\frac{1}{5}} \left( x^{\frac{1}{5}} \right) - 100 = 137.844 x^{\frac{1}{5}} - 100$$

因此，精确的解析解为

$$y = 137.844 x^{\frac{1}{5}} - 100$$

表7.2列出了使用休恩法得到的近似数值解和示例7.5中指定的常微分方程的精确解析解。

##### Simulink 和 MATLAB 解

需要更改配置参数，以便在Simulink中使用休恩法求解常微分方程，如图7.17所示。点击Simulink工具栏中的建模，然后点击齿轮形状的模型/设置。固定求解器类型、开始时间、停止时间和固定步长。整个Simulink框图如图7.18所示。第一个积分器用于生成x，初始值为0.5，因为积分从0.5开始，到5结束。

另一种Simulink解决方案是使用Simulink库中的MATLAB函数（图7.19）。MATLAB函数需要编写一个程序，描述使用休恩法求解所需常微分方程的过程，并将其植入Simulink MATLAB函数中。

以下是从Simulink库中提取的MATLAB函数中植入的MATLAB代码，对应于用于求解示例7.5中常微分方程的休恩法。

```
function Res = Heun(x0,xf, h, y0)
    f= @(x, y) ((100+y)/(5*x)); % ODE
    n= (xf-x0)/h;
    yi=y0;
    xi=x0;
    for i =1:n
        k1= f(xi, yi);
        k2= f(xi+h, yi+(h*k1));
        yf =yi+(h/2)*(k1+k2);
        yi=yf;
        xi = xi +h;
    end
    Res=yi;
end
```

表 7.2
示例7.5中定义的方程的休恩数值近似法和精确解析解

| x | k1 | k2 | y_休恩 | y_精确 |
|---|---|---|---|---|
| 0.5 | | | 20.000 | 20.000 |
| 1 | 48.000 | 28.800 | 39.200 | 37.844 |
| 1.5 | 27.840 | 20.416 | 51.264 | 49.488 |
| 2 | 20.169 | 16.135 | 60.340 | 58.341 |
| 2.5 | 16.034 | 13.469 | 67.715 | 65.568 |
| 3 | 13.417 | 11.628 | 73.977 | 71.717 |
| 3.5 | 11.598 | 10.273 | 79.445 | 77.093 |
| 4 | 10.254 | 9.229 | 84.315 | 81.886 |
| 4.5 | 9.216 | 8.397 | 88.718 | 86.222 |
| 5 | 8.387 | 7.716 | 92.744 | 90.187 |

常微分方程的数值解

229

![](img/beabda459baeca87c7935bd8bfc650c3_241_0.png)

**图 7.17** 利用休恩法求解示例7.5中指定常微分方程的Simulink配置参数。

![](img/beabda459baeca87c7935bd8bfc650c3_241_1.png)

**图 7.18** 使用固定步长休恩法求解示例7.5中指定方程的Simulink框图，停止时间等于五。

![](img/beabda459baeca87c7935bd8bfc650c3_242_0.png)

图 7.19 使用休恩法求解示例7.5中定义方程的Simulink框图，停止时间等于五。

##### Python 解

以下是为计算表示示例7.5中定义的一阶常微分方程休恩法曲线而创建的Python代码。

```
##### Heun method python program
##### initial conditions
x0 = 0.5
y0 = 20
##### The calculating point
xn = 5
n = 9
h = (xn-x0)/n
print('\n--------SOLUTION--------')
print("at x= ", x0," yn =", y0)
##### function to be solved
def f(x, y):
    return (100+y)/(5*x)
##### using Heun formula
for i in range(n):
    k1 = (f(x0, y0))
    k2 = (f((x0+h), (y0+k1*h)))
    yn = y0 + h*(k1+k2)/2
    x0 = x0+h
    print("at x= ", x0," yn =", yn)
    y0 = yn
```

运行求解示例7.5中指定常微分方程的Python程序后获得的结果如下：

```
--------SOLUTION--------
at x= 0.5 yn = 20
at x= 1.0 yn = 39.2
at x= 1.5 yn = 51.264
at x= 2.0 yn = 60.33984
at x= 2.5 yn = 67.71547264
at x= 3.0 yn = 73.97685028522667
at x= 3.5 yn = 79.4446941513338
at x= 4.0 yn = 84.31533584972715
at x= 4.5 yn = 88.71842442835953
at x= 5.0 yn = 92.7444174828312
```

### 7.6 龙格-库塔法

通过使用增量函数中由阶数项指定的不同项，可以推导出各种类型的龙格-库塔法。四阶龙格-库塔法是一种在区间中点进行试算步长的数值积分常微分方程的方法。该方法是求解微分方程初值问题的有效且广泛使用的方法，其图形说明如图7.20所示。RK4方法的公式如下：

$$k_1 = f(x_i, y_i)$$
$$k_2 = f\left(x_i + \frac{h}{2}, y_i + \frac{h}{2}k_1\right)$$
$$k_3 = f\left(x_i + \frac{h}{2}, y_i + \frac{h}{2}k_2\right)$$
$$k_4 = f(x_i + h, y_i + hk_3)$$

常微分方程的解，$y_{i+1}$
$$y_{i+1} = y_i + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

![](img/beabda459baeca87c7935bd8bfc650c3_243_0.png)

**图 7.20** RK4方法的图形解释。

##### 示例 7.6 应用RK4方法

使用RK4方法求解以下初值常微分方程，以找到 $x=1.5$ 时的 $y$ 值。使用步长 $0.1(h=0.1)$。

$$\frac{dy}{dx} = 3x^2y, \quad x(1) = 2$$

通过 Python 和 Simulink/MATLAB 编程实现RK4，以验证手动计算。

##### 解

初始值，$x_0 = 1$，$y_0 = 2$，$h = 0.1$
在 $x_1 = 1.1$ 时，$y_1 = ?$

$$k_1 = f(x_0, y_0) = f(1, 2) = 3(1)^2 2 = 6$$

$$k_2 = f\left(x_0 + \frac{h}{2}, y_0 + \frac{h}{2}k_1\right) = f\left(1 + \frac{0.1}{2}, 2 + \frac{0.1}{2}6\right) = 3(1.05)^2(2.3) = 7.607$$

$$k_3 = f\left(x_0 + \frac{h}{2}, y_0 + \frac{h}{2}k_2\right) = f\left(1 + \frac{0.1}{2}, 2 + \frac{0.1}{2}7.607\right) = 7.873$$

$$k_4 = f(x_0 + h, y_0 + hk_3) = f(1 + 0.1, 2 + 0.1(7.873)) = f(1.1, 2.7873) = 2.785$$

常微分方程的解，$y_{i+1}$

$$y_{i+1} = y_i + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

$$y_1 = y_0 + \frac{0.1}{6}(6 + 2(7.607) + 2(7.873) + 10.118) = 2.785$$

在 $x = 1.1$ 时，$y_1 = 2.785$

解析解定义如下：

$$\frac{dy}{dx} = 3x^2y$$

使用可分离变量积分，

$$\int_{2}^{y} \frac{dy}{y} = 3\int_{x_0}^{x} x^2 dx$$

积分的解

$$\ln\left(\frac{y}{y_0}\right) = \frac{3(x^3 - x_0^3)}{3} = x^3 - x_0^3$$

重新整理

$y = y_o e^{x^3 - x_0^3} = 2e^{x^3 - 1}$

表 7.3 列出了使用 RK4 方法（步长 $h = 0.1$）求解例 7.4 中常微分方程（ODE）的解以及解析解。RK4 的计算结果与解析解吻合良好。

##### Simulink 和 MATLAB 解法

将设置更改为固定值 RK4 方法，步骤如下：启动 Simulink 后，点击工具栏中的“建模”，然后从下拉菜单中选择“模型/设置”。在配置参数页面上，将起始时间、停止时间、类型和求解器以及固定步长的默认值更改为图 7.21 所示的值。图 7.22 展示了以图形方式描述例 7.6 中定义方程解的 Simulink 模块图。运行该模型后，Display 模块在 $x = 1.5$ 时输出 $y$ 的值（21.48）。

使用 Simulink 的另一种方法是将 MATLAB 代码嵌入到 Simulink 函数模块中（图 7.23）。该 MATLAB 函数连接到四个输入端口：区间下限（$x_o$）、区间上限（$x_f$）、步长（$h$）和初始条件（$y_0$）。MATLAB 函数连接到一个显示模块，该模块在停止时间 $x$ 时输出 $y$ 的值。

以下程序代表了使用 RK4 方法求解例 7.6 所需 ODE 的 MATLAB 代码。该 MATLAB 代码被植入到 Simulink MATLAB 函数中。在 Simulink 显示模块中找到的最终 ODE 解在独立变量停止时间（即 $x = 0.2$）时为 21.48。

```matlab
function Res = RK4(x0,xf, h, y0)
    f= @(x, y) (3*x^2*y); % ODE
    n= (xf-x0)/h;
    yi=y0;
    xi=x0;
    for i =1:n
        k1 = f(xi, yi);
        k2 = f(xi+h/2, yi+ h*k1/2);
        k3 = f(xi+h/2, yi+k2*h/2);
        k4 = f(xi+h, yi+k3*h);
        k = k1+2*k2+2*k3+k4;
        yf = yi + k*h/6;
        yi=yf;
        xi = xi +h;
    end
    Res=yi;
end
```

##### Python 解法

下面展示了一个使用 RK4 方法在 Python 编程语言中求解 ODE 的 Python 代码程序。在此 Python 程序中，$x_0$ 和 $y_0$ 代表初始条件。$x_n$ 是计算点，需要使用 RK4 方法计算对应于 $x_n$ 的 $y_n$ 值。步长为 $h$，表示在达到期望值 $x_n$ 之前的有限步数。

```python
##### RK4 method method python program
##### initial conditions
x0 = 1
y0 = 2
##### The calculating point
xn = 1.5
n = 5
#h = (xn-x0)/n
h =0.1
step= h
print('\n---------SOLUTION---------')
print("at x= ", x0," yn =", y0)
##### function to be solved
def f(x, y):
    return 3*(x**2)*y
##### using midpint formula
for i in range(n):
    k1 = (f(x0, y0))
    k2 = (f((x0+h/2), (y0+k1*h/2)))
    k3 = (f((x0+h/2), (y0+k2*h/2)))
    k4 = (f((x0+h), (y0+k3*h)))
    k = (k1+2*k2+2*k3+k4)
    yn = y0 + k*h/6
    x0 = x0+h
    print("at x= ", x0," yn =", yn)
    y0 = yn
```

运行 Python 代码得到以下结果：

```
---------SOLUTION---------
at x= 1 yn = 2
at x= 1.1 yn = 2.7846419118859376
at x= 1.2000000000000002 yn = 4.141490537335979
at x= 1.3000000000000003 yn = 6.618844434974083
at x= 1.4000000000000004 yn = 11.434686303979241
at x= 1.5000000000000004 yn = 21.480436540827917
```

##### 例 7.7 应用 RK4 方法

使用 RK4 方法求 $x = 0.2$ 时 $y$ 的近似值

$$\frac{dy}{dx} = x + y^2, \quad y(0) = 1$$

已知当 $x=0$ 时 $y=1$，步长 $h=0.1$。
使用 Python 和 Simulink/MATLAB 验证使用 RK4 方法求解所需 ODE 的手动计算。

##### 解法

以下是初值非线性 ODE

$$\frac{dy}{dx} = x + y^2$$

ODE 的右侧为

$$f(x, y) = x + y^2, \quad y(0) = 1$$

在 $x_1 = x_0 + h = 0 + 0.1 = 0.1$ 处

$$k_1 = f(x_0, y_0) = x_0 + y_0^2 = 0 + 1^2 = 1$$
$$k_1 = 1$$

计算 $k_2$

$$k_2 = f\left(x_0 + \frac{h}{2}, y_0 + \frac{h}{2}k_1\right) = f\left(0 + \frac{0.1}{2}, 1 + \frac{0.1}{2}(1)\right) = f(0.05, 1.1)$$
$$k_2 = 0.05 + 1.05^2 = 1.1525$$
$$k_2 = 1.1525$$

计算 $k_3$

$$k_3 = f\left(x_0 + \frac{h}{2}, y_0 + \frac{h}{2}k_2\right) = f\left(0 + \frac{0.1}{2}, 1 + \frac{0.1}{2}(1.1525)\right) = f(0.05, 1.0576)$$
$$k_3 = 0.05 + 1.0576^2 = 1.169$$
$$k_3 = 1.169$$

计算 $k_4$

$$k_4 = f(x_0 + h, y_0 + hk_3) = f(0 + 0.1, 1 + 0.1(1.169)) = f(0.1, 1.1169)$$
$$k_4 = 0.1 + 1.1169^2 = 1.3474$$
$$k_4 = 1.374$$

计算 $x_1$ 处的 $y_1$

$$y_1 = y_0 + \frac{h}{6}(k_1 + 2k_2 + 3k_3 + k_4)$$

$$y_1 = 1 + \frac{0.1}{6}(1 + 2(1.1525) + 2(1.169) + 1.374) = 1.1165$$

$$y_1(0.1) = 1.1165$$

因此

$$x_1 = 0.1, \quad y_1 = 1.1165$$

计算 $x_2 = 0.2$ 处的 $y_2$

计算 $k_1$：

$$k_1 = f(x_1, y_1) = f(0.1, 1.1165) = 0.1 + 1.117^2 = 1.3466$$

计算 $k_2$：

$$k_2 = f\left(x_o + \frac{h}{2}, y_o + \frac{k_1}{2}\right) = f\left(0.1 + \frac{0.1}{2}, 1.1165 + \frac{0.1}{2}1.3466\right)$$

简化

$$k_2 = f(0.15, 1.18383) = 0.15 + 1.18383^2 = 1.5514$$

计算 $k_3$：

$$k_3 = f\left(x_o + \frac{h}{2}, y_o + \frac{h}{2}k_2\right) = f\left(0.1 + \frac{0.1}{2}, 1.1165 + \frac{0.1}{2}1.5514\right)$$

简化

$$k_3 = f(0.15, 1.1947) = 1.5758$$

计算 $k_4$

$$k_4 = f(x_o + h, y_o + hk_3) = f(0.1 + 0.1, 1.1165 + 0.1(1.5758))$$

简化

$$k_4 = f(0.2, 1.274) = 0.2 + 1.274^2 = 1.8233$$

计算 $y_2$

$$y_2 = y_1 + \frac{h}{6}\{k_1 + 2(k_2) + 2(k_3) + k_4\}$$

$$y_2 = y_1 + \frac{h}{6}\{1.3466 + 2(1.5514) + 2(1.5758) + 1.8233\} = 1.2736$$

因此，$x_2 = 0.2$，$y_2 = 1.12736$。

##### Simulink 和 MATLAB 解法

在 Simulink 页面上，点击“建模”，然后“模型设置”，并填写以下信息：起始时间和停止时间值分别为 0 和 0.2。求解器类型设置为固定类型，固定步长值为 0.1，如图 7.24 所示。

例 7.7 的 Simulink 模块图解如图 7.25 所示，所得结果与手动计算一致。

使用 Simulink 的内置函数创建了一个图表（图 7.26）。例 7.7 可以使用以下替代方法求解，该方法从 Simulink 图中提取 MATLAB 代码。

以下 MATLAB 代码对应于植入到 Simulink 函数中用于求解以下 ODE 解（例 7.7）的 RK4 方法。

```matlab
function Res = RK4(x0,xf, h, y0)
    f= @(x, y) (x+y^2); % ODE
    n= (xf-x0)/h;
    yi=y0;
    xi=x0;
    for i =1:n
        k1 = f(xi, yi);
        k2 = f(xi+h/2, yi+ h*k1/2);
        k3 = f(xi+h/2, yi+k2*h/2);
        k4 = f(xi+h, yi+k3*h);
        k = k1+2*k2+2*k3+k4;
        yf = yi + k*h/6;
        yi=yf;
        xi = xi +h;
    end
    Res=yi;
end
```

##### Python 解法

以下 Python 程序及其执行结果对应于使用 RK4 方法求解例 7.7 的近似数值解。

```python
##### RK4 method method python program
##### initial conditions
x0 = 0
y0 = 1
##### The calculating point
xn = 0.2
n = 2
#h = (xn-x0)/n
```

### 7.7 皮卡德迭代法

皮卡德迭代法相对容易实现，通过这种数值分析得到的解通常是幂级数。该方法用于求解具有精确解的微分方程。它是一种直接的方法，但需要冗长的计算。如果我们考虑一个带初始条件的一阶微分方程，当 $x = x_o$ 时，$y = y_0$。

$$\frac{dy}{dx} = f(x, y)$$

在极限之间积分，我们得到

$$\int_{y_0}^{y} dy = \int_{x_0}^{x} f(x, y) dx$$

积分后，

$$y = y_o + \int_{x_0}^{x} f(x, y) dx$$

现在我们将 $y$ 替换为 $y_o$ 作为第一次近似

$$y_1 = y_o + \int_{x_0}^{x} f(x, y_o) dx$$

第二次近似

$$y_2 = y_o + \int_{x_0}^x f(x, y_1) dx$$

对于第 $n$ 次近似，

$$y_n = y_o + \int_{x_0}^x f(x, y_{n-1}) dx$$

皮卡德方法生成一个近似序列 $y_1$, $y_2$ 和 $y_3$，该序列收敛于精确解 $y(x)$。

##### 示例 7.8 皮卡德迭代法的应用

使用皮卡德迭代近似法，确定以下常微分方程在 $x = 0.3$ 时的 $y$ 值。

$$\frac{dy}{dx} = x + y^2 \quad , \quad y(0) = 0$$

手动求解，并使用 Python 和 Simulink/MATLAB 编程求解。

##### 解答

使用皮卡德方法，

- 1. 当 $y = 0$ 时的第一次迭代
$$y(x) = y_o + \int_{x_0}^x f(x + y^2) dx = y_o + \int_{x_0}^x f(x + 0) dx = \frac{x^2}{2}$$
对于 $x = 0.3$，积分并代入 $x = 0.3$
$$y_1(0.3) = y_o + \int_{x_0}^x f(x + 0) dx = 0 + \int_{x_0}^x x dx = \frac{x^2}{2} = \frac{0.3^2}{2} = 0.045$$

- 2. 第二次迭代
$$\frac{dy}{dx} = x + y_1^2 = x + \left(\frac{x^2}{2}\right)^2 = x + \frac{x^4}{4}$$
因此，
$$y_2(x) = y_o + \int_0^{0.3} \left(x + \frac{x^4}{4}\right) dx$$
$$y_2 = 0 + \frac{x^2}{2} + \frac{x^5}{20} = 0 + \frac{0.3^2}{2} + \frac{0.3^5}{20} = 0.0451$$

- 3. 第三次迭代

$$\frac{dy}{dx} = x + y_2^2$$

$$\frac{dy}{dx} = x + \left(\frac{x^2}{2} + \frac{x^5}{20}\right)^2 = x + \frac{x^4}{4} + \frac{2x^7}{40} + \frac{x^{10}}{400}$$

因此

$$y_3 = 0 + \int_0^{0.3} \left(x + \frac{x^4}{4} + \frac{x^7}{20} + \frac{x^{10}}{400}\right) dx$$

$$y_3 = \frac{x^2}{2} + \frac{x^5}{20} + \frac{x^8}{160} + \frac{x^{11}}{4400} = \frac{0.3^2}{2} + \frac{0.3^5}{20} + \frac{0.3^8}{160} + \frac{0.3^{11}}{4400} = 0.0451$$

因此，在 $x = 0.3$ 时，$y = 0.0451$，精确到小数点后四位。

##### Simulink 和 MATLAB 解答

示例 7.8 的 Simulink 框图如图 7.27 所示。使用默认求解器进行 RK4 求解，因为皮卡德方法不是 MATLAB 求解器的内置方法。

求解示例 7.8 的另一种方法是使用 Simulink 函数，如图 7.28 所示，以输出 MATLAB 代码。

以下 MATLAB 代码对应于植入 Simulink 函数中的皮卡德方法，用于求解以下常微分方程（示例 7.8）。

```
function [y1,y2,y3] = Picard(a)
%Picard's Method
%
f1 = @(x) x^2/2;
```

![](img/beabda459baeca87c7935bd8bfc650c3_254_0.png)

图 7.27 Simulink 的解，对于示例 7.8 中给出的方程，停机时间等于 0.3。

![](img/beabda459baeca87c7935bd8bfc650c3_255_0.png)

图 7.28 使用皮卡德方法的仿真框图，停机时间为 0.2，表示示例 7.8 中给出的方程的解。

```
f2 = @(x) x^2/2 + x^5/20;
f3 = @(x) x^2/2 + x^5/20+ x^8/160 + x^11/4400;
%
y1=f1(a);
y2=f2(a);
y3=f3(a);
end
```

##### Python 解答

使用皮卡德近似方法的近似数值解及其求解过程如下所示，采用 Python 格式。

```
#Picard's Method
#
def y1(x):
    Y1 = x**2/2
    return Y1
def y2(x):
    Y2 = x**2/2 + x**5/20
    return Y2
def y3(x):
    Y3 = x**2/2 + x**5/20+ x**8/160 + x**11/4400
    return Y3
#
print (' ')
print (' === Solution ===')
print ('for dy(x) = x + y**2 the results are :')
print ('---------------------------------------')
print ('y1(0.3) = ', y1(0.3))
print ('y2(0.3) = ', y2(0.3))
print ('y3(0.3) = ', y3(0.3))
```

从 Python 代码获得的结果如下：
=== 解答 ===
对于 dy(x) = x + y**2，结果如下：
---------------------------------------
y1(0.3) = 0.045
y2(0.3) = 0.045121499999999995
y3(0.3) = 0.045190091880681814

### 7.8 总结

数值方法用于寻找常微分方程解的数值近似。数值积分包括一系列用于计算定积分（两个固定项之间曲线下的面积）数值的算法。与精确解相比误差较小的数值方法是最精确且最容易求解的。问题在于那些没有精确解的情况。常微分方程的近似数值解包括欧拉显式和隐式方法、中点方法、休恩方法和龙格-库塔方法。

### 7.9 习题

- 1. 使用欧拉方法，求以下微分方程解的近似值

$$\frac{dy}{dx} = f(x, y)$$

初始条件为

$$y(x_o) = y_o$$

- 2. 自制橙汁中浓缩橙汁的稀释度随时间变化的函数为

$$\frac{dy}{dt} = 37.5 - 3.5y$$

最初，罐中的橙汁浓度为 50 g/L。使用显式欧拉方法，步长 $h = 1.5$ 分钟，3 分钟后的橙汁浓度是多少？将预测结果与解析解进行比较。找出给出最接近精确解结果的最佳步长。该常微分方程的精确解为

$$y(t) = 10.714 + 39.286e^{-3.5t}$$

答案：(10.7154 g/L，当 h = 0.1 时)

- 3. 使用 RK4 方法，在区间 [1–4] 内求解以下初值一阶微分方程的近似解。

$$\frac{dy}{dx} = 1 + \frac{y}{x}$$

初始条件为 y(1) = 1，近似数值答案为 (3.38)。

- 4. 使用皮卡德迭代法求解以下常微分方程，初始条件为 y(0) = 100，计算 y(50)

$$\frac{dy}{dt} = 50 - 0.01y$$

答案 (1732)

- 5. 使用中点方法，求解以下常微分方程，初始条件为 y(0) = 1，步长 h = 0.1，计算 y(0.5)

$$\frac{dy}{dx} = yx^3 - 0.01y, \quad y(0) = 1.0$$

精确解为 y(0.5) = 1.01068。

- 6. 使用休恩方法，求解以下常微分方程，初始条件为 y(0) = 1，步长 h = 0.1，计算 y(0.5)

$$\frac{dy}{dx} = yx^3 - 0.01y, \quad y(0) = 1.0$$

精确解为 y(0.5) = 1.01068，近似答案为 (1.0113)。

- 7. 在 t = 0 到 2 的范围内，使用欧拉方法求解以下一阶初值常微分方程，步长 h = 0.5

$$\frac{dy}{dt} = t^2y - 1.2y, \quad y(0) = 1$$

精确解为 y(2) = 1.30561，近似答案为 (0.2882)。

- 8. 在 t = 0 到 2 的范围内，使用中点方法求解以下一阶初值常微分方程，步长 h = 0.5

$$\frac{dy}{dt} = t^2y - 1.2y, \quad y(0) = 1$$

精确解为 y(2) = 1.30561，近似答案为 (1.16)。

- 9. 在 t = 0 到 2 的范围内，使用 RK4 方法求解以下一阶初值常微分方程，步长 h = 0.5

$$\frac{dy}{dt} = t^2y - 1.2y, \quad y(0) = 1$$

精确解为 y(2) = 1.30561，近似答案为 (1.29855)。

- 10. 在 x = 0 到 2 的范围内，使用 RK4 方法求解以下一阶初值常微分方程，步长 h = 0.5

$$\frac{dy}{dx} = x - 1.2y, \quad y(0) = 1$$

精确解为 y(2)= 1.12594，近似的RK4解为 (1.12594)。

## 参考文献

1.  Gupta, S.K., 2014, *工程师数值方法*. 伦敦：New Academic Science出版社。
2.  Kharab, A. and Guenther, R., 2018, *数值方法导论：MATLAB方法*. 佛罗里达州博卡拉顿：CRC出版社。
3.  Kong, Q., Siauw, T., and Bayen, A., 2020, *Python编程与数值方法：工程师与科学家指南*. 阿姆斯特丹：Academic Press Inc.出版社。
4.  Hill, C., 2020, *用Python学习科学编程*. 剑桥：剑桥大学出版社。

## 8 联立微分方程组

在本章中，我们将学习如何联立求解一阶二元、线性、独立的微分方程组。当模型包含两个或多个变量时，就会出现此类方程组。本章提供数值方法编程，用于生成简单有效的Python和MATLAB代码以及Simulink，以输出具有所需精度的数值解。它使用Python中的Matplotlib绘图函数和MATLAB中的Plot函数，以图形方式呈现所需结果。

### 学习目标

1.  使用欧拉法联立求解二元常微分方程。
2.  采用中点法联立求解常微分方程组。
3.  使用四阶龙格-库塔法求解二元常微分方程。
4.  使用皮卡德法联立求解常微分方程。

### 8.1 引言

求解常微分方程的数值方法用于寻找ODE的近似数值解。它们的使用也被称为数值积分，尽管这个术语也可以指积分的计算[1]。仅包含因变量（例如y）的一阶导数而没有更高阶导数的一阶微分方程被视为初值问题，

$$\frac{dy}{dx} = y'(x) = f(x, y(x)) , y(x_o) = y_o$$

一些微分方程无法使用符号计算求解。然而，在工程和实际应用中，解的数值近似通常就足够了。这里考虑的算法可用于计算此类近似解。ODE出现在各个科学学科中，包括物理学、化学、生物学和经济学。此外，特定的标量偏微分方程方法将偏微分方程转换为常微分方程，然后必须求解该方程。以下各节使用各种方法联立求解两个ODE[2]。

### 8.2 两个ODE的联立数值解

我们现在将考虑具有一个独立变量的联立线性微分方程组。

#### 8.2.1 欧拉法

考虑使用欧拉法联立求解以下ODE，

$$\frac{dy_1}{dt} = f_1(t, y_1, y_2), \quad y_1(0) = y_{1,0} \qquad (8.2)$$

$$\frac{dy_2}{dt} = f_2(t, y_1, y_2), \quad y_2(0) = y_{2,0} \qquad (8.3)$$

求解所述两个ODE的欧拉算法如下：

$$y_{1,i+1} = y_{1,0} + f_1(t_i, y_{i,1}, y_{i,2}) \qquad (8.4)$$

$$y_{2,i+1} = y_{2,0} + f_2(t_i, y_{i,1}, y_{i,2}) \qquad (8.5)$$

以下示例说明了显式欧拉法在联立求解两个ODE中的应用。

##### 示例 8.1 显式欧拉法的应用

使用欧拉法和步长0.1联立求解以下两个ODE。

$$\frac{dy_1}{dt} = -y_1 e^{1-t} + 0.8 y_2, \quad y_1(0) = 0$$

$$\frac{dy_2}{dt} = y_1 - y_2^3, \quad y_2(0) = 2$$

手动计算区间[0, 3]内因变量（$y_1, y_2$）的值。将手动计算结果与使用Simulink（MATLAB的图形化编程）和Python编程的欧拉法近似解进行比较。

##### 解

应用显式欧拉法的公式

$$\frac{dy_1}{dx} = f_1(t, y_1, y_2) = -y_1 e^{1-x} + 0.8y_2$$
$$\frac{dy_2}{dx} = f_2(t, y_1, y_2) = y_1 - y_2^3$$

显式欧拉算法

$$y_{1,i+1} = y_{1,i} + hf_1(t_i, y_{i,1}, y_{i,2})$$
$$y_{2,i+1} = y_{2,i} + hf_2(t_i, y_{i,1}, y_{i,2})$$

初始条件在 $t = 0$，其中 $y_1(0) = 0$, $y_2(0) = 2$

在 $t = 0.1$ 时，

$$y_{1,1} = 0 + hf_1(0, 0, 2) = 0 + 0.1(-0e^{1-0} + 0.8(2)) = 0.16$$
$$y_{2,1} = 2 + hf_2(0, 0, 2) = 2 + 0.1(0 - 2^3) = 1.2$$

在 $t = 0.2$ 时，

$$y_{1,2} = 0.16 + hf_1(0.1, 0.16, 1.2) = 0.16 + 0.1(-0.16e^{1-0.1} + 0.8(1.2)) = 0.2166$$

简化

$$y_{2,2} = 1.2 + hf_2(0.1, 0.16, 1.2) = 1.2 + 0.1(0.16 - (1.2)^3) = 1.043$$

其余计算列于表8.1中。

##### 表 8.1 示例8.1的欧拉法解

| 时间 ($t$) | $i$ | $y_1$ | $y_2$ |
|---|---|---|---|
| 0.000 | 0 | 0.000 | 2.000 |
| 0.100 | 1 | 0.160 | 1.200 |
| 0.200 | 2 | 0.217 | 1.043 |
| 2.800 | 28 | 1.067 | 0.953 |
| 2.900 | 29 | 1.126 | 0.973 |
| 3.000 | 30 | 1.187 | 0.994 |

250 使用Python®和Simulink®的化学工程数值方法

![](img/beabda459baeca87c7935bd8bfc650c3_262_0.png)

图 8.1 用于选择欧拉法求解示例8.1中定义方程的Simulink求解器配置参数。

![](img/beabda459baeca87c7935bd8bfc650c3_262_1.png)

图 8.2 在Simulink中应用显式欧拉法求解示例8.1中定义的两个方程的数值解。

##### Simulink解

要使用Simulink库中的积分器块功能，应在建模集中更改配置参数，例如开始时间、停止时间、类型和求解器。因此，为此，在Simulink仿真页面上，单击建模选项卡，然后选择建模设置。将开始和停止时间分别更改为0.1和3。对于求解器选择，指定类型：固定步长，求解器：欧拉，如图8.1所示。使用显式欧拉法求解示例8.1中定义的两个ODE的整个Simulink图形解如图8.2所示。显示块中的值是y₁和y₂在停止时间为三时的值。

在复制示波器图像之前，可能需要更改示波器的背景颜色。为此，单击“示波器参数”图标（第二个图标），然后转到“样式”选项卡。将形状颜色更改为黑色，将轴颜色更改为白色背景和黑色文字，并将字体颜色更改为黑色。修改后，Simulink生成的两个ODE图如图8.3所示。在示波器仿真图生成的图中，没有自动设置轴或名称标签的选项。但是，在仿真之后，可以从图形用户界面形状或命令窗口手动添加轴名称。从Simulink中选择示波器图，并在命令窗口中运行以下命令。

```
set(0,‘ShowHiddenHandles’, ‘on’)
set(gcf, ‘menubar’, ‘figure’)
```

这些命令将启用示波器图形形状窗口中的工具栏。可以从Insert>> X Label和Insert>> Y Label添加轴名称。要更改图例，在示波器窗口中，选择View> Legend选项以显示不同的变量来显示图例。如果双击图例，将出现一个小的文本输入字段，允许为其命名。示波器修改后，图形应如图8.3所示。

求解示例8.1中定义方程的另一种方法是使用Simulink MATLAB函数（图8.4）。MATLAB函数需要编写MATLAB代码。图8.4显示了具有五个输入端口的Simulink MATLAB函数：区间下限（a）、区间上限（b）、步长（h）以及y₁（y₀）和y₂（z₀）的初始值。两个显示块在仿真停止时间释放y₁和y₂的值[3]。

#### 8.2.2 中点法

中点法是二阶龙格-库塔法的一种。它用于求解具有给定初始条件的常微分方程。该技术之所以被称为中点法，是因为它使用中点处的切线，并检查该切线与垂直线的交点。设 $h$ 为步长，并考虑以下两个常微分方程：

$$\frac{dy_1}{dx} = f_1(x, y_1, y_2) \quad (8.6)$$

$$\frac{dy_2}{dx} = f_2(x, y_1, y_2) \quad (8.7)$$

同时求解这两个方程的中点算法如下：

$$k_{1,1} = f_1(x_i, y_{i,1}, y_{i,2}) \quad (8.8)$$

$$k_{1,2} = f_2(x_i, y_{i,1}, y_{i,2}) \quad (8.9)$$

$$k_{2,1} = f_1\left(x_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{1,1}, y_{i,2} + \frac{h}{2}k_{2,1}\right) \quad (8.10)$$

$$k_{2,2} = f_2\left(x_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{2,1}, y_{i,2} + \frac{h}{2}k_{2,2}\right) \quad (8.11)$$

最后，

$$y_{i,1} = y_{i-1,1} + h k_{21} \quad (8.12)$$

$$y_{i,2} = y_{i-1,2} + h k_{22} \quad (8.13)$$

##### 示例 8.2 应用中点法求解两个联立方程

应用中点法，使用步长 0.1 求解以下两个常微分方程。

$$\frac{dy_1}{dt} = -y_1 e^{1-t} + 0.8 y_2, \quad y_1(0) = 0$$
$$\frac{dy_2}{dt} = y_1 - y_2^3, \quad y_2(0) = 2$$

在区间 $[0, 3]$ 内手动计算 $y_1$ 和 $y_2$，并使用 Python 和 Simulink 图形化编程验证你的手动计算结果。

**手动求解**

根据中点法公式 (8–13)，

$$k_{1,1}$$

$$k_{1,1} = f_1(t_i, y_{i,1}, y_{i,2}) = f_1(0, 0, 2) = -0e^{1-0} + 0.8 * 2 = 1.6$$

$k_{1,2}$

$k_{1,2} = f_2(t_i, y_{i,1}, y_{i,2}) = f_2(t_0, y_{o,1}, y_{o,2}) = f_2(0, 0, 2) = 0 - 2^3 = -8$

$k_{2,1}$

$k_{2,1} = f_1\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{1,1}, y_{o,2} + \frac{h}{2}k_{1,2}\right)$

$k_{2,1} = f_1\left(0 + \frac{0.1}{2}, 0 + \frac{0.1}{2}(1.6), 2 + \frac{0.1}{2}(-8)\right)$

$k_{2,1} = f_1(0.05, 0.08, 1.6) = -0.08e^{(1-0.05)} + 0.8(1.6) = 1.07314$

$k_{2,2}$

$k_{2,2} = f_2\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{1,1}, y_{o,2} + \frac{h}{2}k_{1,2}\right)$

$k_{2,2} = f_2(0.05, 0.08, 1.6) = y_1 - y_2^3 = 0.08 - 1.6^3 = -4.016$

**因此**

$y_1 = y_{1,0} + h(k_{2,1})$

代入数值

$y_1 = 0 + 0.1 \times (1.07314) = 0.1107314$

按照相同步骤计算 $y_2$

$y_2 = y_{2,0} + h \times k_{2,2}$

代入已知数值

$y_2 = 2 + 0.1 \times (-4.016) = 1.598$

其余数值使用 Excel 计算并列于表 8.2 中。图 8.7 展示了利用中点法进行数值解的 Excel 绘图。它显示了因变量（$y_1$ 和 $y_2$）随时间（$t$）的变化。

##### 表 8.2
使用中点法求解示例 8.2 中定义的二元方程的解

| i | x | k_{1,1} | k_{1,2} | k_{2,1} | k_{2,2} | y_1 | y_2 |
|---|---|---|---|---|---|---|---|
| 1 | 0.000 | | | | | 0.000 | 2.000 |
| 2 | 0.100 | 1.600 | -8.000 | 1.073 | -4.016 | 0.107 | 1.598 |
| 3 | 0.200 | 1.015 | -3.976 | 0.750 | -2.583 | 0.182 | 1.340 |
| 29 | 2.900 | 0.597 | 0.193 | 0.609 | 0.195 | 1.196 | 1.000 |
| 30 | 3.000 | 0.621 | 0.197 | 0.633 | 0.198 | 1.260 | 1.020 |

##### Simulink 求解

示例 8.2 中定义的两个微分方程的 Simulink 数值解如图 8.8 所示。Simulink 图形化程序使用了从 Simulink 库（在用户自定义函数下）拖拽出的 MATLAB 函数。该 Simulink MATLAB 函数关联了五个输入常量，分别代表区间下限 (a)、区间上限 (b)、步长 (h)、$y_1$ 的初始值 ($y_o$) 和 $y_2$ 的初始值 ($z_o$)。两个输出显示呈现了在仿真停止时间 [3] 时 $y_1$ 和 $y_2$ 的值。

以下是植入在图 8.8 所示 Simulink MATLAB 函数中的中点法 MATLAB 代码。生成的因变量随时间变化的绘图如图 8.9 所示。

```
% Example 8.2 using Midpoint
function [y1f, y2f] = MidPoint(a, b, h, y0, z0)
% Midpoint integration method

% Enter RHS of the first ODE
f1=@(x, y, z) (-y*exp(1-x)+ 0.8*z);

% Enter RHS of the second ODE
f2=@(x, y, z) (y-z^3);

x=a:h:b;
y=zeros(1,length(x));
z=zeros(1,length(x));
y(1)=y0;
z(1)=z0;
x(1)=a;
    for i=1:(length(x)-1)
    k1 = f1(x(i), y(i), z(i));
    m1 = f2(x(i), y(i), z(i));
    k2 = f1(x(i)+0.5*h, y(i)+0.5*h*k1, z(i)+0.5*h*m1 );
    m2 = f2(x(i)+0.5*h, y(i)+0.5*h*k1, z(i)+0.5*h*m1 );

    y(i+1) = y0 + h*k2;
    y0=y(i+1);

    z(i+1) = z0 + h*m2;
    z0=z(i+1);
end
y1f=y0;
y2f=z0;

% Plot sections
plot(x, y, x, z, 'linewidth', 1.5);
text(0.5,1.05, '\leftarrow z', 'color', 'r', FontSize=15)
text(0.45,0.25, '\leftarrow y', 'color', 'b', FontSize=15)
text(1.0,1.45, 'Midpoint method', FontSize=15)
xlabel('Time', FontSize=15);
ylabel('y_1, y_2', FontSize=15);
grid on
```

以下是使用中点法求解示例 8.2 中定义的两个常微分方程的 Python 程序。运行该程序将生成因变量随自变量变化的绘图，如图 8.10 所示。

```
##### Example 8.2
##### Midpoint method for solving two ODEs
import matplotlib.pyplot as plt
import numpy as np
from numpy import arange
##### Enter the two functions
```

def F1(y, u, x):
    return -y*np.exp(1-x)+0.8*u
def F2(y, u, x):
    return y-u**3
a = 0
b = 3
N =30
h = (b-a)/N
xp = arange(a, b, h)
yp = []
up = []
##### 初始条件
y = 0.0
u = 2

for x in xp:
    yp.append(y)
    up.append(u)

    m1 = h*F1(y, u, x)
    k1 = h*F2(y, u, x)
    m2 = h*F1(y+0.5*m1, u+0.5*k1, x+0.5*h)
    k2 = h*F2(y+0.5*m1, u+0.5*k1, x+0.5*h)

    y = y + m2
    u = u + k2

##### 绘图部分
plt.plot(xp, yp, 'r-', label="y")
plt.plot(xp, up, 'b-.', label="x")
plt.xlabel("时间", fontsize=14)
plt.ylabel("y, x", fontsize=14)
plt.legend()
plt.grid(True)

Python代码执行后生成的解如图8.10所示。

#### 8.2.3 四阶龙格-库塔法

龙格-库塔法是一种用于求解以下形式常微分方程组的数学算法：

$$\frac{dy_1}{dt} = f_1(t, y_1, y_2)$$

$$\frac{dy_2}{dt} = f_2(t, y_1, y_2)$$

这些方程的一般形式如下：

$$k_{1,1} = f_1(t_i, y_{i,1}, y_{i,2})$$

$$k_{1,2} = f_2(t_i, y_{i,1}, y_{i,2})$$

联立微分方程组

261

$$k_{2,1} = f_1\left(t_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{1,1}, y_{i,2} + \frac{h}{2}k_{1,2}\right)$$

(8.18)

$$k_{2,2} = f_2\left(t_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{1,1}, y_{i,2} + \frac{h}{2}k_{1,2}\right)$$

(8.19)

$$k_{3,1} = f_1\left(t_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{2,1}, y_{i,2} + \frac{h}{2}k_{2,2}\right)$$

(8.20)

$$k_{3,2} = f_2\left(t_i + \frac{h}{2}, y_{i,1} + \frac{h}{2}k_{2,1}, y_{i,2} + \frac{h}{2}k_{2,2}\right)$$

(8.21)

$$k_{4,1} = f_1(t_i + h, y_{i,1} + hk_{3,1}, y_{i,2} + h k_{3,2})$$

(8.22)

$$k_{4,2} = f_2(t_i + h, y_{i,1} + hk_{3,1}, y_{i,2} + h k_{3,2})$$

(8.23)

其中 $h > 0$ 是步长参数，$i = 1, 2, 3,...$，RK4方法由下式给出：

$$y_{i,1} = y_{i-1,1} + \frac{h}{6}\{k_{1,1} + 2k_{2,1} + 2k_{3,1} + k_{4,1}\}$$

(8.24)

$$y_{i,2} = y_{i-1,2} + \frac{h}{6}\{k_{1,2} + 2k_{2,2} + 2k_{3,2} + k_{4,2}\}$$

(8.25)

龙格-库塔法比将ODE中的每个函数乘以步长因子并将结果加到y的当前值（如欧拉法）提供了更高的精度。

##### 示例 8.3 应用RK4同时求解两个ODE

使用RK4和步长0.1同时求解以下两个ODE。

$$\frac{dy_1}{dt} = -y_1 e^{1-t} + 0.8 y_2, \quad y_1(0) = 0$$

$$\frac{dy_2}{dt} = y_1 - y_2^3, \quad y_2(0) = 2$$

在区间 $[0, 3]$ 内，手动计算两个因变量（$y_1, y_2$）作为时间（$t$）的函数。使用Simulink（MATLAB的图形化编程）和Python编程验证手动计算结果。

262 使用Python®和Simulink®的化学工程数值方法

##### 解

根据RK4公式（16-25），
计算 $k_{1,1}$ 和 $k_{1,2}$

$k_{1,1} = f_1(t_1, y_{1,1}, y_{1,2}) = f_1(0, 0, 2) = -0e^{1-0} + 0.8 * 2 = 1.6$
$k_{1,2} = f_2(t_1, y_{1,1}, y_{1,2}) = f_2(t_0, y_{0,1}, y_{0,2}) = f_2(0, 0, 2) = 0 - 2^3 = -8$

计算 $k_{2,1}$ 和 $k_{2,2}$

$k_{2,1} = f_1\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{1,1}, y_{o,2} + \frac{h}{2}k_{1,2}\right)$
$k_{2,1} = f_1\left(0 + \frac{0.1}{2}, 0 + \frac{0.1}{2}(1.6), 2 + \frac{0.1}{2}(-8)\right)$
$k_{2,1} = f_1(0.05, 0.08, 1.6) = -0.08e^{(1-0.05)} + 0.8(1.6) = 1.07314$
$k_{2,2} = f_2\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{1,1}, y_{o,2} + \frac{h}{2}k_{1,2}\right)$
$k_{2,2} = f_2(0.05, 0.08, 1.6) = y_1 - y_2^3 = 0.08 - 1.6^3 = -4.016$

计算 $k_{3,1}$ 和 $k_{3,2}$

$k_{3,1} = f_1\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{2,1}, y_{o,2} + \frac{h}{2}k_{2,2}\right)$
$k_{3,1} = f_1\left(0 + \frac{0.1}{2}, 0 + \frac{0.1}{2}(1.07314), 2 + \frac{0.1}{2}(-4.016)\right)$
$k_{3,1} = f_1(0.05, 0.053657, 1.799) = -y_1e^{1-t} + 0.8y_2$
$k_{3,1} = -0.0536576 * e^{(1-0.05)} + 0.8(1.799) = 1.3004$
$k_{3,2} = f_2\left(t_o + \frac{h}{2}, y_{o,1} + \frac{h}{2}k_{2,1}, y_{o,2} + \frac{h}{2}k_{2,2}\right)$
$k_{3,2} = f_2\left(0 + \frac{0.1}{2}, 0 + \frac{0.1}{2}(1.07314), 2 + \frac{0.1}{2}(-4.016)\right)$
$k_{3,2} = f_2(0.05, 0.053657, 1.799) = y_1 - y_2^3$
$k_{3,2} = 0.053657 - 1.799^3 = -5.77$

计算 $k_{4,1}$ 和 $k_{4,2}$

$k_{4,1} = f_1(t_i + h, y_{i,1} + hk_{3,1}, y_{i,2} + h k_{3,2})$
$k_{4,1} = f_1(0 + 0.1, 0 + 0.1(1.3), 2 + 0.1(-5.77))$
$k_{4,1} = f_1(0.1, 0.13, 1.423) = -0.13e^{1-0.1} + 0.8(1.423) = 0.81865$
$k_{4,2} = f_2(t_i + h, y_{i,1} + hk_{3,1}, y_{i,2} + h k_{3,2})$
$k_{4,2} = f_2(0.1, 0.13, 1.423) = 0.13 - 1.423^3 = -2.751$

计算 $y_{1,1}$

$y_{1,1} = y_{1,0} + \frac{h}{6} \{k_{1,1} + 2k_{2,1} + 2k_{3,1} + k_{4,1}\}$
$y_{1,1} = 0 + \frac{0.1}{6} \{1.6 + 2(1.073) + 2(1.3) + 0.8186\} = 0.1194$

计算 $y_{1,2}$

$y_{2,1} = y_{2,0} + \frac{h}{6} \{k_{1,2} + 2k_{2,2} + 2k_{3,2} + k_{4,2}\}$
$y_{2,1} = 2 + \frac{0.1}{6} \{-8 + 2(-4.016) + 2(-5.77) - 2.751\} = 1.4946$

表8.3总结了第一步（即 $x_1 = 0.1$）的手动计算。其余值使用Excel计算，列于表8.4。图8.11是Excel计算所得数据的绘图。

##### Simulink解

在执行示例8.3中描述的方程的Simulink框图解之前，我们必须将配置参数更改为RK4（通过建模/模型设置）。更改包括开始时间、停止时间、类型、求解器选择和固定步长（图8.12）。示例8.3中定义的方程的Simulink图形化编程（利用RK4方法）如图8.13所示。该图显示了因变量

###### 表 8.3
使用RK4和步长 $h = 0.1$ 的手动计算

| $i$ | $x$ | $k_{1,1}$ | $k_{1,2}$ | $k_{2,1}$ | $k_{2,2}$ | $k_{3,1}$ | $k_{3,2}$ | $k_{4,1}$ | $k_{4,2}$ | $y_1$ | $y_2$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | | | | | | | | | 0 | 2 |
| 1 | 0.1 | 1.6 | -8 | 1.073 | -4.016 | 1.3 | -5.77 | 0.81865 | -2.751 | 0.119 | 1.4946 |

###### 表 8.4
以下是Excel解

| i | t | k11 | k1,1 | k1,2 | k2,2 | k3,1 | k3,2 | k4,1 | k4,2 | y1 | y2 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | | | | | | | | | 0 | 2 |
| 1 | 0.1 | 1.600 | -8.000 | 1.073 | -4.016 | 1.301 | -5.771 | 0.818 | -2.751 | 0.119 | 1.495 |
| 2 | 0.2 | 0.902 | -3.219 | 0.682 | -2.207 | 0.748 | -2.499 | 0.563 | -1.734 | 0.192 | 1.255 |
| 3 | 0.3 | 0.578 | -1.786 | 0.466 | -1.364 | 0.495 | -1.457 | 0.402 | -1.125 | 0.240 | 1.113 |
| 4 | 0.4 | 0.407 | -1.137 | 0.346 | -0.916 | 0.361 | -0.957 | 0.311 | -0.776 | 0.275 | 1.018 |
| 5 | 0.5 | 0.313 | -0.780 | 0.279 | -0.648 | 0.287 | -0.669 | 0.260 | -0.557 | 0.304 | 0.952 |
| 29 | 2.9 | 0.595 | 0.195 | 0.607 | 0.196 | 0.607 | 0.197 | 0.619 | 0.198 | 1.186 | 0.996 |
| 30 | 3 | 0.619 | 0.198 | 0.632 | 0.199 | 0.632 | 0.200 | 0.644 | 0.201 | 1.249 | 1.016 |

![](img/beabda459baeca87c7935bd8bfc650c3_276_0.png)

图 8.11 使用RK4方法求解示例8.3中定义的两个ODE的手动计算绘图。

![](img/beabda459baeca87c7935bd8bfc650c3_276_1.png)

图 8.12 用于求解示例8.3中定义的方程的Simulink求解器设置为RK4方法。

![](img/beabda459baeca87c7935bd8bfc650c3_277_0.png)

变量（y1, y2）在仿真停止时间（即3）的值。图8.14展示了使用RK4方法求解示例8.3中指定的双ODE的Simulink图形化编程解。

图8.15展示了在Simulink中使用Simulink库中的MATLAB函数作为替代方式的图形化编程。图后是植入MATLAB函数中的MATLAB代码。以下MATLAB程序链接到Simulink MATLAB函数（图8.15）。图8.16展示了示例8.3中描述的两个ODE的绘图。Simulink MATLAB函数接收五个输入常数，分别代表区间下限（a）、区间上限（b）、步长（h）、y1的初始值（y0）和y2的初始值（z0）。两个输出显示了因变量（y1和y2）在仿真停止时间（3）的值。

```
% 示例 8.3 使用RK4
function [y1f, y2f] = Rk(a, b, h, y0, z0)

% 四阶龙格-库塔积分例程
% 例程从这里开始
f1=@(x, y, z) (-y*exp(1-x)+ 0.8*z); % 输入第一个ODE的右端
f2=@(x, y, z) (y-z^3); % 输入第一个ODE的右端

x=a:h:b;
y=zeros(1,length(x));
z=zeros(1,length(x));
y(1)=y0;
z(1)=z0;
x(1)=a;
for i=1:(length(x)-1)
    m1 = f2(x(i), y(i), z(i));
    k1 = f1(x(i), y(i), z(i));
    m2 = f2(x(i)+0.5*h, y(i)+0.5*h*k1, z(i)+0.5*h*m1 );
    k2 = f1(x(i)+0.5*h, y(i)+0.5*h*k1, z(i)+0.5*h*m1 );
```

#### 8.2.4 皮卡德迭代法

皮卡德迭代法用于迭代逼近微分方程的解。该方法给出微分方程解的一系列近似值，其中第 $n$ 次近似值由一次或多次先前的近似值（$y_1(x), y_2(x), \dots, y_n(x)$）得到。使用的迭代次数越多，数值结果就越精确。使用皮卡德迭代法求解联立微分方程的步骤如下：

1.  将 $y$ 的近似值代入微分方程的右侧。
2.  对方程关于 $x$ 进行积分，得到 $y$ 关于 $x$ 的表达式，作为第二次近似值。
3.  迭代直到两个连续的数值解相同。

设

$$\frac{dy}{dx} = f(x, y, z), \quad \text{其中 } y(x_0) = y_0 \qquad (8.26)$$

以及

$$\frac{dz}{dx} = g(x, y, z), \quad \text{其中 } z(x_0) = z_0 \qquad (8.27)$$

其中 $z$ 和 $y$ 是 $x$（自变量）的因变量。使用皮卡德方法，$y_n$ 和 $z_n$ 的值由下式给出

$$y_n = y_0 + \int_{x_0}^{x} f(x, y_{n-1}, z_{n-1}) dx \qquad (8.28)$$

以及

$$z_n = z_0 + \int_{x_0}^{x} g(x, y_{n-1}, z_{n-1}) dx \qquad (8.29)$$

$n = 1$，第一次近似

$$y_1 = y_0 + \int_{x_0}^{x} f(x, y_0, z_0) dx \qquad (8.30)$$

以及

$$z_1 = z_0 + \int_{x_0}^{x} g(x, y_0, z_0) dx \quad (8.31)$$

$n = 2$，第二次近似

$$y_2 = y_0 + \int_{x_0}^{x} f(x, y_1, z_1) dx \quad (8.32)$$

以及

$$z_2 = z_0 + \int_{x_0}^{x} g(x, y_1, z_1) dx \quad (8.33)$$

$n = 3$，第三次近似

$$y_3 = y_0 + \int_{x_0}^{x} f(x, y_2, z_2) dx \quad (8.34)$$

以及

$$z_3 = z_0 + \int_{x_0}^{x} g(x, y_2, z_2) dx \quad (8.35)$$

##### 示例 8.4 皮卡德方法的应用

使用皮卡德方法，求以下两个常微分方程在 $x = 0.1$ 处的 $y$ 和 $z$ 的近似值

$$\frac{dy}{dx} = x + z, \quad y(0) = 2$$
$$\frac{dz}{dx} = x - y^2, \quad z(0) = 1$$

手动求解并使用 Python 和 Simulink 求解

##### 解

应用皮卡德方法求解以下两个联立常微分方程如下：

在 $x = 0$ 处

$$\frac{dy}{dx} = x + z = f(x, y, z)$$
$$\frac{dz}{dx} = x - y^2 = g(x, y, z)$$

采用皮卡德方法，

$$y_n = y_0 + \int_{x_0}^{x} f(x, y_{n-1}, z_{n-1}) dx$$
$$z_n = z_0 + \int_{x_0}^{x} g(x, y_{n-1}, z_{n-1}) dx$$

$n = 1$，$y$ 和 $z$ 的第一次近似

$$y_1 = y_0 + \int_{x_0}^{x} f(x, x_0, z_0) dx = 2 + \int_{x_0}^{x} (x + z_0) dx$$
$$y_1(x) = 2 + \int_{x_0}^{x} (x + 1) dx = 2 + x + \frac{x^2}{2}$$

代入 $x = 0.1$

$$y_1(0.1) = 2 + \int_{0}^{0.1} (x + 1) dx = 2 + x + \frac{x^2}{2} = 2 + 0.1 + \frac{0.1^2}{2} = 2.105$$

计算 $x = 0.1$ 处的 $z$

$$z_1 = z_0 + \int_{x_0}^{x} g(x, y_0, z_0) dx = 1 + \int_{x_0}^{x} (x - y_0^2) dx$$
$$z_1(x) = 1 + \int_{0}^{x} (x - 2^2) dx = 1 + \frac{x^2}{2} - 4x$$

代入 $x = 0.1$

$$z_1(0.1) = 1 + \int_{0}^{0.1} (x - 2^2) dx = 1 + \frac{x^2}{2} - 4x = 1 + \frac{0.1^2}{2} - 4(0.1) = 0.605$$

$(n = 2)$ $y$ 和 $z$ 的第二次近似

$$y_2 = y_0 + \int_{x_0}^{x} f(x, y, z) dx$$

$$y_2 = 2 + \int_{0}^{x} (x + z_1) dx = 2 + \int_{0}^{x} \left( x + 1 - 4x + \frac{x^2}{2} \right) dx$$

$$y_2(x) = 2 + x - 3\frac{x^2}{2} + \frac{x^3}{6}$$

代入 $x = 0.1$

$$y_2(0.1) = 2 + 0.1 - 3\frac{0.1^2}{2} + \frac{0.1^3}{6} = 2.085$$

现在我们将计算 $z_2$

$$z_2 = z_0 + \int_{x_0}^{x} g(x, y_1, z_1) dx$$

$$z_2 = z_0 + \int_{x_0}^{x} g(x, y_1, z_1) dx$$

$$= 1 + \int_{0}^{x} (x - y_1^2) dx$$

$$= 1 + \int_{0}^{x} \left( x - \left( 2 + x + \frac{x^2}{2} \right)^2 \right) dx$$

$$= 1 + \int_{0}^{x} \left( x - 4 - x^2 - \frac{x^4}{4} - x^3 - 2x^2 \right) dx$$

$$= 1 + \frac{x^2}{2} - 4x - \frac{x^3}{3} - \frac{x^5}{20} - \frac{x^4}{4} - \frac{2x^3}{3}$$

代入 $x = 0.1$

$$z_2(0.1) = 1 + \frac{0.1^2}{2} - 4(0.1) - \frac{0.1^3}{3} - \frac{0.1^5}{20} - \frac{0.1^4}{4} - \frac{2(0.1)^3}{3} = 0.603975$$

第三次近似 ($n=3$)

$$y_3 = y_0 + \int_{x_0}^{x} f(x, y_2, z_2) dx$$

$$y_3 = 2 + \int_{x_0}^{x} (x + z_2) dx$$

$$y_3 = 2 + \int_{0}^{x} \left[ x + 1 - 4x - \frac{3x^2}{2} - x^3 - \frac{x^4}{4} - \frac{x^5}{20} \right] dx$$

整理并积分

$$y_3 = 2 + x - \frac{3x^2}{2} - \frac{x^3}{2} - \frac{x^4}{4} - \frac{x^5}{20} - \frac{x^6}{120}$$

代入 $x = 0.1$

$$y_3(0.1) = 2 + 0.1 - \frac{3(0.1)^2}{2} - \frac{(0.1)^3}{2} - \frac{(0.1)^4}{4} - \frac{(0.1)^5}{20} - \frac{(0.1)^6}{120}$$

$$y_3(0.1) = 2.085$$

对于 $z$

$$z_3 = z_0 + \int_{x_0}^{x} g(x, y_2, z_2) dx$$

$$z_3 = 1 + \int_{0}^{x} (x - y_2^2) dx$$

$$z_3 = 1 + \int_{0}^{x} \left[ x - \left( 2 + x - \frac{3x^2}{2} + \frac{x^3}{6} \right)^2 \right] dx$$

积分

$$z_3 = 1 - 4x - \frac{3x^2}{2} + \frac{5x^3}{2} + \frac{7x^4}{12} - \frac{31x^5}{60} + \frac{x^6}{12} - \frac{x^7}{252}$$

##### 联立微分方程组

图 8.14 使用 RK4 求解示例 8.3 中定义的两个常微分方程的 Simulink 解。

图 8.15 使用 RK4 求解示例 8.3 中描述的两个常微分方程的 Simulink 联立解。停止时间等于三。

图 8.16 使用 RK4 生成示例 8.3 中定义的双变量方程的 Simulink 图。

```
m3 = f2((x(i)+0.5*h), (y(i)+0.5*h*k2), z(i)+0.5*h*m2);
k3 = f1((x(i)+0.5*h), (y(i)+0.5*h*k2), z(i)+0.5*h*m2);

m4 = f2((x(i)+h), (y(i)+k3*h), z(i)+ h*m3);
k4 = f1((x(i)+h), (y(i)+k3*h), z(i)+ h*m3);

y(i+1) = y0 + (1/6)*(k1+2*k2+2*k3+k4)*h;
y0=y(i+1);
z(i+1) = z0 + (1/6)*(m1+2*m2+2*m3+m4)*h;
z0=z(i+1);
end
y1f=y0;
y2f=z0;

% 绘图部分
plot(x, y, x, z, 'linewidth', 1.3);
text(0.45,1.05, '\leftarrow y_1', 'color', 'r', FontSize=15)
text(0.45,0.25, '\leftarrow y_2', 'color', 'b', FontSize=15)
text(0.75, 1.45, 'Runge-Kutta method', FontSize=15)
xlabel('x', FontSize=15);
ylabel('y_1, y_2', FontSize=15);
grid on
```

##### Python 解法

使用 'SciPy' 方法求解示例 8.3 中定义的所需方程组，现在它有 'solve_ivp'。它在区间 (0,3) 上求解该系统，初始值为 (0,2)。结果有一个独立值（在符号中为 t）作为 'res.t'。这些值是自动选择的。可以提供 't_eval' 以在所需点评估解：例如，

```
t_eval = np.linspace(0,0.1)
```

图 8.17 由 Python 程序生成的因变量（$y_1$ 和 $y_2$）随时间变化的图，用于求解示例 8.3。

因变量，即我们正在求解的函数，在 res.y 中。使用 Python 库（SciPy. Integrate）内置的 Solve_ivp 函数同时求解这两个常微分方程。Python 代码同时求解了示例 8.3 中描述的两个常微分方程，使用了 solve_ivp 函数。运行 Python 代码会生成图 8.17。

```
#示例 8.3
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
##### 输入模型方程
def rhs(t, y):
    return [-y[0]*np.exp(1-t)+0.8*y[1], y[0]-y[1]**3]
##### 如下所示输入初始条件
res = solve_ivp(rhs, (0, 3), [0,2])
print (res.t)
t_eval=np.linspace(0, 3)
print (res.y)
plt.plot(res.t, res.y.T)
plt.ylabel(r'$y_{1}, y_{2}$', fontsize=14)
plt.grid(True)
plt.xlabel('Time', fontsize=14)
```

以下 Python 代码使用 RK4 语法编程，以求解示例 8.3 中定义的这两种类型的常微分方程。结果与从 IVP 求解器（solve_ivp）获得的结果非常吻合。执行 Python 程序会得到图 8.18 中显示的图。此处提供的 Python 代码是用于二维 RK4 方法的。

```
##### 示例 8.3
##### Runge Kutta 方法
import matplotlib.pyplot as plt
import numpy as np
from numpy import arange
```

图 8.18 使用 RK4 求解示例 8.3 中给出的两个常微分方程的 Python 解。

```
##### y' = -y*np.exp(1-x)+0.8*u
##### u' = y-u**3
def F1(y, u, x):
    return -y*np.exp(1-x)+0.8*u
def F(y, u, x):
    return y-u**3
a = 0
b = 3
N =30
h = (b-a)/N
xp = arange(a, b, h)
yp = []
up = []
##### 初始条件
y = 0.0
u = 2

for x in xp:
    yp.append(y)
    up.append(u)
    m1 = h*F1(y, u, x)
    k1 = h*F(y, u, x) #(x, v, t)
    m2 = h*F1(y+0.5*m1, u+0.5*k1, x+0.5*h)
    k2 = h*F(y+0.5*m1, u+0.5*k1, x+0.5*h)
    m3 = h*F1(y+0.5*m2, u+0.5*k2, x+0.5*h)
    k3 = h*F(y+0.5*m2, u+0.5*k2, x+0.5*h)
    m4 = h*F1(y+m3, u+k3, x+h)
    k4 = h*F(y+m3, u+k3, x+h)
    y += (m1 + 2*m2 + 2*m3 + m4)/6
    u += (k1 + 2*k2 + 2*k3 + k4)/6
##### 绘图部分
plt.plot(xp, yp, 'r-', label='$y_{1}$')
plt.plot(xp, up, 'b-.', label='$y_{2}$' )
plt.xlabel('Time', fontsize=14)
plt.ylabel(r'$y_{1}, y_{2}$', fontsize=14)
plt.legend()
plt.grid(True)
```

##### Simulink 解决方案

示例 8.4 的 Simulink 解决方案如图 8.19 所示。
另一种解决方案是嵌入了 MATLAB 代码的 Simulink MATLAB 函数。该 MATLAB 代码描述了示例 8.4 中定义的两个常微分方程的解。MATLAB 函数的输入端口，即常数 (a)，代表需要求解因变量的值（图 8.20）。

```
% Example 8.4 using the Picards method
function [y, z] = fcn(a)
%x=a;res
y1=@(x) 2+x+x^2/2;
z1=@(x) (1 + x^2/2 - 4*x)
y2=@(x) 2 + x - 3*x^2/2 + x^3/6;
z2=@(x) 1+x^2/2 -4*x-x^3/3-x^5/20 - x^4/4 - 2*x^3/3;
y3=@(x) 2+x-3*x^2/2-x^3/2-x^4/4 -x^5/20-x^6/120;
z3=@(x) 1-4*x - 3*x^2/2 +5*x^3/3+7*x^4/12-31*x^5/60+x^6/12-x^7/252;

y =y3(a);
z =z3(a);
```

##### Python 解决方案

以下是使用皮卡德方法求解示例 8.3 中定义的两个常微分方程的 Python 代码。

```python
#Picard's Method
#
def y1(x):
    Y1 = 2+x+x**2/2
    return Y1

def z1(x):
    z1 = 1 + x**2/2 - 4*x
    return z1

def y2(x):
    Y2 = 2 + x - 3*x**2/2 + x**3/6
    return Y2

def z2(x):
    z2 = 1+x**2/2 -4*x-x**3/3-x**5/20 - x**4/4 - 2*x**3/3
    return z2

def y3(x):
    Y3 = 2 + x - 3*x**2/2-x**3/2-x**4/4 -x**5/20-x**6/120
    return Y3

def z3(x):
    z3 = 1-4*x - 3*x**2/2 +5*x**3/12+7*x**4/12-31*x**5/60+x**6/12-x**7/252
    return z3
#
print (' ')
print (' === Solution ===')
print ('for dy(x) = x + y^2 , dz(x)=x-y^2, the results are :')
print ('-----------------------------------------------')
print ('y1(0.1) = ', "%.3f"%y1(0.1))
print ('y2(0.1) = ', "%.3f"%y2(0.1))
print ('y3(0.1) = ', "%.3f"%y3(0.1))
print ('z1(0.1) = ', "%.3f"%z1(0.1))
print ('z2(0.1) = ', "%.3f"%z2(0.1))
print ('z3(0.1) = ', "%.3f"%z3(0.1))
```

Python 执行结果显示如下：

```
 === Solution ===
for dy(x) = x + y^2 , dz(x)=x-y^2, the results are :
-----------------------------------------------
y1(0.1) = 2.105
y2(0.1) = 2.085
y3(0.1) = 2.084
z1(0.1) = 0.605
z2(0.1) = 0.604
z3(0.1) = 0.588
```

### 8.3 总结

常微分方程的数值方法用于同时求解两个常微分方程的数值近似解。本章介绍了数值积分方法，包括欧拉法、中点法、RK4 法和皮卡德法，这些方法适用于同时求解两个常微分方程。数值积分方法通过 Simulink 进行了图形化编程，并使用 Python 进行了编码。

### 8.4 习题

1.  使用欧拉法求解以下两个一阶初值常微分方程。使用步长 0.1，求 t= 0.3 时的 x 和 y 值。使用 Simulink 和 Python 验证解。

$$\frac{dx}{dt} = 3x + 8y, \quad x(0) = 6$$
$$\frac{dy}{dt} = -x - 3y, \quad y(0) = -2$$

答案：6.782, -2.060

2.  应用中点法，求解以下两个一阶初值常微分方程。使用步长 0.1，求 x = 0.3 时的 y1 和 y2 值。使用 Simulink 和 Python 验证手动解。

$$\frac{dy_1}{dx} = 3y_1 - 4y_2, \quad y_1(0) = 1$$
$$\frac{dy_2}{dx} = y_1 - y_2, \quad y_2(0) = 0$$

答案：2.155, 0.4029

3.  使用 RK4 法，采用步长 0.1 求解以下两个一阶初值常微分方程，求 t=0.5 时的 x 和 y 值。使用 Simulink 和 Python 编程确认手动解。

$$\frac{dy}{dt} = 3y + 4x, \quad y(0) = 0$$
$$\frac{dx}{dt} = -4y + 3x, \quad x(0) = 1$$

答案：-1.87, 4.075

4.  使用 RK4 法，采用步长 0.1 求解以下两个一阶初值常微分方程，求 $x=0.3$ 时的 $x$ 和 $y$ 值。使用 Simulink 和 Python 编程验证手动结果。

$$\frac{dy_1}{dt} = y_2, \quad y_1(0) = 0$$

$$\frac{dy_2}{dx} = 10(1 - y_1^2)y_2 - y_1, \quad y_2(0) = 1$$

答案：1.308, 6.518

5.  使用 RK4 法，采用步长 0.1 求解以下两个一阶初值常微分方程，它们表示间歇反应器中组分 $A$ 和 $B$ 的浓度，求 t=0.5 时的 $C_A$ 和 $C_B$ 值。使用 Simulink 和 Python 编程确认手动解。速率常数的值为 $k_1 = 0.1$, $k_2 = 0.2$。

$$\frac{dC_A}{dt} = -k_1 C_A, \quad C_A(0) = 1$$

$$\frac{dC_B}{dt} = k_1 C_A - k_2 C_B, \quad C_B(0) = 0$$

答案：0.95, 0.046

6.  使用皮卡德迭代法求解以下两个常微分方程，直至第二次近似。使用 Python 编程和 Simulink 图形化编程验证手动解。

$$\frac{dy_1}{dx} = y_2, \quad y_1(0) = 1$$

$$\frac{dy_2}{dx} = x^3(y_1 + y_2), \quad y_2(0) = 0.5$$

答案：1.4896, 0.8500

## 参考文献

1.  Atkinson, K., Han, W., and Stewart, D., 2009, *常微分方程的数值解法*. 纽约: John Wily.
2.  Griffiths, D.F., and Higham, D., 2010, *常微分方程的数值方法：初值问题*. 英国伦敦: Springer.
3.  Kong, Q., Siauw, T., and Bayen, A., 2021, *Python 编程与数值方法：工程师和科学家指南*. 加利福尼亚州: Academic Press.

## 9 常微分方程的边值问题

边值问题 (BVP) 是一个常微分方程 (ODE) 系统，其解和导数值在多个点上定义。本章使用有限差分法和打靶法将边值问题转化为代数方程。此外，本章还介绍并解释了托马斯算法。手动计算与 Python 和 Simulink 编程预测进行了比较，并给出了每种情况的代码。

### 学习目标

1.  识别边值问题。
2.  实现打靶法求解边值问题。
3.  应用有限差分法。
4.  使用托马斯算法求解边值问题。
5.  利用 Python 和 Simulink/MATLAB 解决边值问题。

### 9.1 引言

在数学中，微分方程被定义为一个或多个未知函数及其导数之间关系的方程。常微分方程只有在给定附加信息（称为边界条件 (BCs)）的情况下才能求解。如果边界条件在相同的自变量值（例如 x）处指定，则该问题是初值问题 (IVP)。一些边界条件在自变量的不同值处指定，例如 x 的初始和最终位置；这些被称为边值问题。微分方程包含一个或多个项，以及一个因变量关于另一个自变量的导数 [1]。我们经常在条件在空间中不同位置而非时间上指定的问题中看到它们。

$$\frac{dy}{dx} = f(x)$$ (9.1)

这里，'x' 是自变量，'y' 是因变量，例如

$$\frac{dy}{dx} = 5x$$ (9.2)

微分方程包含的导数可以是偏导数或常导数。边值问题通常出现在许多工程学科中，例如传热、传质和反应器设计。边值问题的一个例子是悬挂在两个不同温度板之间的杆上的稳态温度分布（图 9.1）。边值问题由一个微分方程和一组给定的边界条件组成。边界条件在多个点上为未知变量及其导数指定 [2]。

二阶边值问题的一个例子如下所示：

$$\frac{d^2y}{dx^2} = y(x)$$ (9.3)

### 9.2 边界条件

边界条件是求解边值问题的约束。它们是在问题的空间域边界上满足的条件。考虑以下边界条件，

$$y(0) = 0, y(1) = 1$$

注意边界条件的数量等于常微分方程的阶数。在此示例中，给定的区间是 [0, 1]。那么子区间的数量 $n$ 为，

$$n = \frac{b - a}{h}$$

对于 $h = 0.25$

$$n = \frac{1 - 0}{0.25} = 4$$

目标是求 y(0.25), y(0.5), y(0.75)，如果 $h = 0.25$。根据边界条件，y(0) 和 y(1) 是已知的（图 9.2）。

方程和边界条件中出现的每个常导数或偏导数都被有限差分近似所取代。因此，方程被简化为

#### 9.2.1 初值问题

在数学中，初值问题是一个带有初始条件的常微分方程，该条件定义了未知函数在定义域内某一点的值。对物理或其他科学系统进行建模，通常就归结为求解一个初值问题。辅助条件位于自变量的一个点上。

$$\frac{d^2y}{dx^2} + 2\frac{dy}{dx} + y = e^{-2x}$$

初始条件位于自变量的一个点上（$x = 0$），

$$y(0) = 1, \quad \frac{dy}{dx}(0) = 2.5$$

#### 9.2.2 边值问题

边值问题是一个带有附加约束（称为边界条件）的微分方程。在边值问题中，辅助条件并非位于自变量的一个点上。与初值问题相比，边值问题更难求解。相比之下，初值问题的初始条件位于自变量的一个点上。边值问题是一个常微分方程组，其解和导数值在多个点上被指定。通常，解和导数在定义两点边值问题的边界（两个点）处被指定。方程 (9.5) 是一个二阶边值问题，其边界条件位于自变量 $x$ 的两个不同位置。

$$\frac{d^2y}{dx^2} + 2\frac{dy}{dx} + y = e^{-2x}$$

边界条件为：$y(0) = 1, y(2) = 1.5$

### 9.3 边值问题的求解

以下章节介绍两种求解边值问题的方法：有限差分法和打靶法。这些方法将边值问题转化为代数方程问题。对于这两种方法，当微分方程是线性时，生成的方程组也是线性的。

#### 9.3.1 有限差分法

有限差分法用近似值替换微分方程中的导数，从而得到一个必须使用数值技术求解的大型线性方程组。求解边值问题时使用以下公式：

$y'(x)$ 的向前有限差分近似公式

$$\frac{dy}{dx} = y' = \frac{y_{i+1} - y_i}{h}$$ (9.6)

$y'(x)$ 的向后有限差分公式

$$\frac{dy}{dx} = y' = \frac{y_i - y_{i-1}}{h} = \frac{y(x) - y(x-h)}{h} = \frac{\text{当前值} - \text{前一个值}}{h}$$ (9.7)

中心有限差分，也称为 $y'(x)$ 的中心差分近似

$$\frac{dy}{dx} = y' = \frac{y_{i+1} - y_{i-1}}{2h} = \frac{y(x+h) - y(x-h)}{2h} = \frac{\text{下一个值} - \text{前一个值}}{2 \times h}$$ (9.8)

二阶导数 $y''(x)$ 的公式

$$\frac{d^2y}{dx^2} = y'' = \frac{y_{i+1} - 2y_i + y_{i-1}}{h^2} = \frac{y(x+h) - 2y(x) + y(x-h)}{h^2}$$ (9.9)

$$\frac{d^2y}{dx^2} = \frac{\text{下一个值} - 2 \times \text{当前值} + \text{前一个值}}{h^2}$$ (9.10)

图 9.3 描述了向前有限差分法以及中心和向后公式。

按照以下步骤使用有限差分法求解边值问题：

- 1. 将初始值和边界值之间的区间划分为 n 个子区间。
- 2. 使用有限差分近似法替换导数。
- 3. 求解由有限差分近似产生的代数方程组，以获得边值问题的解。

求解方法可以概括为：将方程和边界条件中出现的导数替换为有限差分近似，然后通过代入法或使用任何已知的求解器来求解代数方程。

#### 9.3.2 托马斯算法

托马斯算法可用于求解三对角矩阵系统的解。三对角矩阵的所有行（除第一行和最后一行外）都有三个非零元素。第一行和最后一行在对角线元素的右侧和左侧各有一个元素。当使用有限差分二阶方法求解边值问题时，三对角系统是标准形式。设有代数方程，

$$a_i y_{i-1} - b_i y_i + c_i y_{i+1} = r_i$$

其中 $a_i$ 是 $y_{i-1}$ 的系数，$b_i$ 是 $y_i$ 的系数，$c_i$ 是 $y_{i+1}$ 的系数，$r_i$ 是方程的右端项。描述托马斯算法的方程列于表 9.1。

##### 示例 9.1 有限差分法的应用

使用有限差分近似方法，应用四个子区间（$n=4$）求解以下边值问题。

$$\frac{d^2y}{dx^2} + 2\frac{dy}{dx} + y = x^2$$

边界条件如下：

$$y(0) = 0.2, \quad y(1) = 0.8$$

分别使用手动计算、Python 和 Simulink 图形编程语言求解该边值问题。

##### 表 9.1
求解三对角矩阵的托马斯算法

```
β₁ = b₁
γ₁ = r₁ / β₁
For i = 2, ..., n
    βᵢ = bᵢ - aᵢ * (cᵢ₋₁ / βᵢ₋₁)
    γᵢ = (rᵢ - aᵢ * γᵢ₋₁) / βᵢ
End
yₙ = γₙ
For j = 1, ..., n-1
    yₙ₋ⱼ = γₙ₋ⱼ - cₙ₋ⱼ * (yₙ₋ⱼ₊₁ / βₙ₋ⱼ)
End
```

##### 解

将区间 [0, 1] 划分为四个子区间（$n = 4$），因此 $h = 0.25$。

使用有限中心差分公式，

$$\frac{d^2y}{dx^2} = \frac{y_{i+1} - 2y_i + y_{i-1}}{h^2}$$

一阶导数的中心差分法

$$\frac{dy}{dx} = \frac{y_{i+1} - y_{i-1}}{2h}$$

二阶常微分方程变为

$$\frac{y_{i+1} - 2y_i + y_{i-1}}{h^2} + 2 \frac{y_{i+1} - y_{i-1}}{2h} + y_i = x_i^2$$

两边同乘 $h^2$

$$y_{i+1} - 2y_i + y_{i-1} + h(y_{i+1} - y_{i-1}) + h^2 y_i = h^2 x_i^2$$

整理

除以 $(1-h)$

$$0.75\ y_{i-1} - 1.9375y_i + 1.25\ y_{i+1} = 0.0625x_i^2$$

对 $i = 1$ 到 $3$ 求解

$$i = 1: -1.9375y_1 + 1.25\ y_2 + 0 = 0.0625x_1^2 - 0.75y_0$$
$$i = 2: \ 0.75\ y_1 - 1.9375y_2 + 1.25\ y_3 = 0.0625x_2^2$$
$$i = 3: \ 0 + 0.75\ y_2 - 1.9375y_3 = 0.0625x_3^2 - 1.25\ y_4$$

整理（前一个 $y_1$，当前 $y_2$，下一个 $y_3$）并考虑代入已知的初始值 $y_0$ 和边界值 $y_4$

$$-1.9375y_1 + 1.25\ y_2 + 0 = 0.0625x_1^2 - 0.75y_0$$
$$0.75\ y_1 - 1.9375y_2 + 1.25\ y_3 = 0.0625x_2^2$$
$$0 + 0.75\ y_2 - 1.9375y_3 = \ 0.0625x_3^2 - 1.25\ y_4$$

由边界条件 1，$y(0) = y_0 = 0.2$ 到边界条件 2，$y(3) = y_4 = 0.8$

$$\begin{bmatrix} -1.9375 & 1.25 & 0 \\ 0.75 & -1.9375 & 1.25 \\ 0 & 0.75 & -1.9375 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix} = \begin{bmatrix} -0.146 \\ 0.0156 \\ -0.9648 \end{bmatrix}$$

矩阵形式为，

$$A.Y = B$$

使用下面显示的 Python 代码获得了该解：

$$y_1 = 0.5166,\ y_2 = 0.684,\ y_3 = 0.7627$$

Python 提供了一种直接计算矩阵逆的方法。Python NumPy 模块中可用的函数 linalg.inv() 用于计算矩阵的逆。矩阵（$A$）的逆乘以常数（$B$）。线性代数方程组的求解过程如下所示的 Python 代码。

```python
##### 求解一组线性代数方程
import numpy as np
##### 矩阵系数
A1=[-1.9375, 1.25,0]
A2=[0.75, -1.9375,1.25]
A3=[0, 0.75,-1.9375]

A = np.array([A1,A2 , A3])
B = np.array([-0.146, 0.0156, -0.9648])

X = np.linalg.inv(A).dot(B)
print("")
print(X)
```

执行 Python 程序后，生成以下 $y_1$、$y_2$ 和 $y_3$ 的计算值。

```
[0.51668057 0.68405489 0.76275673]
```

##### Simulink 解法

###### 使用数学运算/代数约束

首先，使用 Simulink 库中的 'Math Operations/Algebraic Constraints' 函数，对线性代数方程进行整理和求解。

$$-1.9375y_1 + 1.25y_2 + 0.146 = 0$$
$$0.75y_1 - 1.9375y_2 + 1.25y_3 - 0.0156 = 0$$
$$0.75y_2 - 1.9375y_3 + 0.9648 = 0$$

边界条件

$$y(0) = 0.2, \quad y(1) = 0.8$$

Simulink 预测结果（图 9.4）与手动求解三个线性代数方程所用的计算结果一致。

使用 Simulink MATLAB 函数，另一种 Simulink 解法是通过离散化常微分方程来使用有限差分法。二阶边值问题

$$\frac{d^2y}{dx^2} + 2\frac{dy}{dx} + y = x^2$$

使用二阶导数的有限差分公式，将二阶常微分方程离散化为三对角矩阵，

$$\frac{d^2y}{dx^2} = \left( \frac{y(i+1) - 2y(i) + y(i-1)}{h^2} \right)$$

使用一阶导数的中心差分法，

$$\frac{dy}{dx} = \frac{y(i+1) - y(i-1)}{2h}$$

将常微分方程离散化为三对角矩阵

$$\frac{y(i+1) - 2y(i) + y(i-1)}{h^2} + 2 \times \frac{y(i+1) - y(i-1)}{2h} + y(i) = x(i)^2$$

### 9.4 有限差分法

#### 9.4.1 示例 9.1 的 Simulink 解法

图 9.4 是求解示例 9.1 中定义的边值问题的 Simulink 框图。

整理后，得到：

$$y(i+1)\left[\frac{1}{h^2}+\frac{1}{h}\right]+y(i)\left[-\frac{2}{h^2}+1\right]+y(i-1)\left[1-\frac{1}{h}\right]=x(i)^2$$

上对角线是 $y(i+1)$ 的系数：

$$\text{supd} = \frac{1}{h^2} + \frac{1}{h}$$

主对角线是 $y(i)$ 的系数：

$$\text{maind} = -\frac{2}{h^2} + 1$$

下对角线是 $y(i-1)$ 的系数：

$$\text{subd} = 1 - \frac{1}{h}$$

图 9.5 是使用有限差分法求解示例 9.1 中指定的边值问题的 Simulink 框图。

图 9.5 展示了 Simulink 框图，随后是嵌入到 Simulink MATLAB 函数中的 MATLAB 代码，说明了示例 9.1 的有限差分法解法。该 MATLAB 函数包含四个输入端口，分别表示区间下限和上限（xlim）、边界条件 1（y0）、边界条件 2（y1）以及区间数量（n）。输出端口显示每个网格点的结果。

以下 MATLAB 代码与 Simulink MATLAB 函数相关联，并使用指定的离散化方法求解常微分方程。使用 MATLAB，结果绘制在图 9.6 中。

```matlab
function res = FDM(xlim, y0,y1,n)
% y''+2y'+y=x^2
% xlim: is the limit interval [a, b]
% y0, y1 are the boundary conditions at a, and b
% n is the number of elements in the final result

function [y, x] =ODEsolve(xlim, y0,y1,n)
    x = linspace(xlim(1), xlim(2), n)';
    % stride
    h = x(2) - x(1);

    % The main diagonal has coefficients
    maind = [1;repmat(-2/h^2 + 1,n - 2,1);1];
    % The sub diagonals has coefficients
    subd = [repmat(1/h^2 - 1/h, n-2,1);0];
    % The super diagonals has coefficients
    supd = [0;repmat(1/h^2 + 1/h, n-2,1)];

    % The ODE matrix
    ODEmat = diag(maind) + diag(subd, -1) + diag(supd, 1);

    % create the right hand side for the solve:
    rhs = [y0;x(2:end-1).^2;y1];
    % solve the matrix a call to backslash
    y =ODEmat\rhs;
end
[y, x] = ODEsolve(xlim, y0,y1,5);
res =y;
plot(x, y, 'bo-'), xlabel("x"), ylabel("y");
grid on
end
```

图 9.6 使用有限差分法和 Simulink MATLAB 函数求解示例 9.1 中定义的边值问题的结果。

#### 9.4.2 Python 解法

在有限差分法中，微分方程的导数使用有限差分方程进行近似。Python 解法在使用有限差分法离散化示例 9.1 的边值问题时生成图 9.7。以下 Python 程序使用有限差分近似方法求解边值问题方程。y 的值如下所示，所有数据绘制在图 9.7 中。

```python
import numpy as np
import matplotlib.pyplot as plt
##### (1-h)y_(i-1)+(h^2-2)y_i+(1+h)y_(i+1)=h^2 x^2
a=0
b=1
n = 4
h = (b-a) / n
##### Matrix coefficient
A = np.zeros((n+1, n+1))
A[0, 0] = 1
A[n, n] = 1
##### matrix coefficient
x = np.linspace(a, b, n+1)
for i in range(1, n):
    A[i, i-1] = 1-h
    A[i, i] = h*h-2
    A[i, i+1] = 1+h
#print(A)
x = np.linspace(a, b, n+1)
b = np.zeros(n+1)
b[0]=0.2 # boundary conditon 1
for i in range(1, n):
    b[i] = h**2*x[i]**2
b[n] = 0.8 # boundary conditon 2
#print(b)
##### solve the linear equations
y = np.linalg.solve(A, b)
plt.figure(figsize=(8,5))
plt.plot(x, y, 'ro-')
plt.plot(a, b[0], 'bo'), plt.plot(1, 0.8, 'bo')
plt.xlabel('x'), plt.ylabel('y')
plt.grid(True)
print (y)
```

执行结果：

```
[0.2 0.51675525 0.68409563 0.76279508 0.8 ]
```

图 9.7 使用示例 9.1 中描述的边值问题有限差分法的 Python 解法。

#### 9.4.3 示例 9.2 有限差分法的应用

使用有限差分近似方法，在区间 [1, 3] 内以 h=0.5 求解以下二阶边值问题。

$$\frac{d^2y}{dx^2} = \left[1 - \frac{x}{5}\right]y + x; \quad y(1) = 2, \quad y(3) = -1$$

使用 Python、Simulink 和 MATLAB 手动求解。

##### 解法

使用题目中给出的步长 0.5（$h=0.5$），得到四个子区间，如图 9.8 所示。

有五个节点，$h=0.5$：$y_0, y_1, y_2, y_3$ 和 $y_4$。然而，由于 $y_0, y_4$ 已知，只有三个未知数：

$y_0 = y(1) = 2$ 和 $y_4 = y(3) = -1$

将方程离散化为有限差分形式，常微分方程变为：

$\frac{y_{i+1} - 2y_i + y_{i-1}}{h^2} - \left[1 - \frac{x_i}{5}\right]y_i = x_i \quad i = 1, 2, 3$

两边乘以 $h^2$ 并整理：

$y_{i+1} - 2y_i - h^2 \left[1 - \frac{x_i}{5}\right]y_i + y_{i-1} = h^2 x_i$

重新排列方程（前一项 $(i-1)$，当前项 $(i)$，后一项 $(i+1)$）：

$y_{i+1} - \left(2 + h^2 \left[1 - \frac{x_i}{5}\right]\right)y_i + y_{i-1} = h^2 x_i$

代入 $i = 1, 2, 3$：

$i = 1, x_1 = 1.5$

$y_0 - \left(2 + 0.5^2 \left[1 - \frac{1.5}{5}\right]\right)y_1 + y_2 = 0.5^2 \times 1.5$

$i = 2, x_2 = 2.0$

$y_1 - \left(2 + 0.5^2 \left[1 - \frac{2}{5}\right]\right)y_2 + y_3 = 0.5^2 \times 2.0$

$i = 3, x_3 = 2.5$

$y_2 - \left(2 + 0.5^2 \left[1 - \frac{2.5}{5}\right]\right)y_3 + y_4 = 0.5^2 \times 2.5$

图 9.8 描述了用于求解示例 9.2 中定义的边值问题的子区间。

简化并代入边界条件 $y_0 = 2, y_4 = -1$ 后，得到以下三个线性代数方程：

$$-2.175y_1 + y_2 + 0 = -1.625$$
$$y_1 - 2.15y_2 + y_3 = 0.5$$
$$0 + y_2 - 2.125y_3 = 1.625$$

通过任何方法求解这三个未知数的线性代数方程。答案如下：

$$y_1 = 0.552, \quad y_2 = -0.424, \quad y_3 = -0.9644$$

##### Simulink 解法

线性代数方程使用 Simulink 和图 9.9 所示的 Thomas 算法求解，随后是嵌入 Simulink 函数块的 MATLAB 代码。图 9.9 的结果显示在图 9.10 中。

$$\frac{d^2y}{dx^2} - \left(1 - \frac{x}{5}\right)y = x; \quad y(1) = 2, \quad y(3) = -1$$

代入有限差分公式后，离散化方程为：

$$\frac{y_{i+1} - 2y_i + y_{i-1}}{h^2} - \left(1 - \frac{x_i}{5}\right)y_i = x_i$$

整理后：

$$y(i+1)\{1\} + y(i)\left[-2 - 2\left(1 - \frac{x_i}{5}\right)h^2\right] + y(i-1) = h^2 x(i)$$

上对角线是 $y(i+1)$ 的系数：

$$\text{supd} = 1$$

主对角线是 $y(i)$ 的系数：

$$\text{maind} = -2 - 2\left(1 - \frac{x_i}{5}\right)h^2$$

下对角线是 $y(i-1)$ 的系数：

$$\text{subd} = 1$$

右侧 RHS：

$$\text{rhs} = xh^2$$

图 9.9 求解示例 9.2 中陈述的边值问题的 Simulink 框图。

图 9.10 示例 9.2 中定义的边值问题的 Simulink 解法。

##### MATLAB 解法

有限差分法（FDM）是通过用差分方程近似偏微分方程（PDE）来求解它们的数值方法，其中有限差分近似导数。因此，FDM 是离散化方法。FDM 将线性或非线性常微分方程/偏微分方程（PDE）转换为线性（非线性）方程组，矩阵代数技术可以求解。将微分方程简化为代数方程组，使得求解特定常微分方程的问题非常适合现代计算机，因此 FDM 在现代数值分析中得到广泛应用。Simulink 框图（图 9.9）是示例 9.2 的解法。MATLAB 函数连接四个输入端口，*xlim*、*y0*、*y1* 和 *n*，分别表示区间下限和上限、下边界条件 1、上边界条件 2 和区间数量。输出显示端口包含五个节点的值。

以下 MATLAB 代码插入 Simulink 块 MATLAB 函数，生成图 9.9 中显示的结果，并绘制了步长 *h*=0.2 时 *y* 在不同 *x* 值处的值。*y* 与 *x* 的绘制结果如图 9.10 所示。如果使用更小的步长，曲线可以更平滑。

```matlab
function res = FDM(xlim, y0,y1,n)
% y(i-1) - 2yi - h^2(1-xi/5)yi + y(i+1)=h^2 xi
% xlim: is the limit interval [a, b]
% y0, y1 are the boundary conditions at a, and b
% n is the number of elements in the final result

    function [y, x] =ODEsolve(xlim, y0,y1,n)
    x = linspace(xlim(1), xlim(2), n)';
    % stride
    h = x(2) - x(1);

    % The main diagonal has coefficients
    maind = [1;-(2+h^2*(1-x(2:end-1)/5));1];
    % The sub diagonals has coefficients
    subd = [repmat(1,n-2,1);0];
    % The super diagonals has coefficients
    supd = [0;repmat(1,n-2,1)];

    % The ODE matrix
    ODEmat = diag(maind) + diag(subd, -1) + diag(supd, 1);

    % create the right hand side for the solve:
    rhs = [y0;x(2:end-1)*(h^2);y1];

    % solve the matrix a call to backslash
    y =ODEmat\rhs;
    end
[y, x] = ODEsolve(xlim, y0,y1,5);
res =y;
plot(x, y, 'ro-'), xlabel("X"), ylabel("Y");
grid on
end
```

Thomas 算法用于求解三对角矩阵系统。

方程使用 Simulink 和 Thomas 算法（图 9.11）求解，随后是描述 Thomas 算法的 MATLAB 代码，执行结果如图 9.12 所示。

通过双击 MATLAB 函数块，以下 MATLAB 代码被附加到 Simulink 块：

```matlab
% Thomas Algorithm, Example 9.2
function Res = Thomas(a0,b0,h, ya, yb)
```

#### 9.3.3 边值问题的打靶法

在数值分析中，打靶法通过将边值问题转化为初值问题来求解。这样我们就可以使用前面章节学到的方法来求解。打靶法是一种迭代方法，能高效地求解边值问题。该方法将边值问题转化为一个等价的初值问题，然后通过试错法求解该初值问题。这种技术被称为“打靶”法，类比于向静止目标射击的过程（图9.18）。建议按照以下步骤使用打靶法求解边值问题：

- 1. 对某一时刻的辅助条件进行初始猜测。
- 2. 使用数值积分方法（如欧拉法和龙格-库塔法）求解初值问题。
- 3. 检查是否满足边界条件，若不满足则修改猜测值并重新求解。
- 4. 使用插值法更新猜测值。

##### 示例 9.4 打靶法在加热杆问题中的应用

演示打靶法在固定于两个不同温度平板之间的杆的稳态热传导问题中的应用。杆长10厘米。模型方程由以下二阶常微分方程描述：

$$\frac{d^2T}{dx^2} = -0.05(200 - T)$$

边界条件为：

$$T(0) = 200K, \quad T(10) = 400K$$

使用Python和Simulink进行手动求解。

##### 解法

1.  应用打靶法，将二阶边值问题分解为两个初值问题。
    令
    $$z = \frac{dT}{dx}$$
    可写为
    $$\frac{dT}{dx} = z, \quad T(0) = 300$$

2.  对 z 求一阶导数，得到 dz/dx
    $$\frac{dz}{dx} = \frac{d^2T}{dx^2} = -0.05(200 - T), \quad z(0) = \text{猜测值}$$
    应用欧拉法同时求解这两个初值常微分方程。
    $$T_{i+1} = T_i + hf_1(x_i, T_i, z_i)$$
    $$z_{i+1} = z_i + hf_2(x_i, T_i, z_i)$$

    整个求解过程在表 9.2 中描述。
    使用 Excel 并利用其数据/单变量求解功能。其余数据可在表 9.3 中找到。

##### Simulink 解法

使用 Simulink 可以获得相同的数据。由于我们使用的是欧拉法，Simulink 中的求解器应更改为固定步长和欧拉法，如图 9.19 所示。点击建模选项卡，然后点击设置，接着填写起始时间、停止时间，类型选择固定步长，求解器选择欧拉法，并按问题说明输入步长。
图 9.20 展示了 Simulink 模块图。通过 Excel 找到的初始猜测值 (-10.8232) 被用作 z 积分器的初始猜测值。温度分布如图 9.21 所示。

###### 表 9.2
使用打靶法求解例 9.4 中定义的方程

| i | x | T | z |
|---|---|---|---|
| 0 | 0 | 300 | -7 (初始猜测值) |
| 1 | 1 | 300 + 1 * (-7) = 293 | -7 + 1 * (-0.05 * (200-300)) = -2 |
| 2 | 2 | 293 + 1 * (-2) = 291 | -2 + 1 * (-0.05 * (200-293)) = 2.65 |
| 3 | 3 | | |
| 9 | 9 | | |
| 10 | 10 | 400 (目标值) | |

###### 表 9.3
使用欧拉法同时求解两个初值问题

| i | x | T | z |
|---|---|---|---|
| 0 | 0 | 300.00 | -10.82 |
| 1 | 1 | 289.18 | -5.82 |
| 2 | 2 | 283.35 | -1.36 |
| 3 | 3 | 281.99 | 2.80 |
| 4 | 4 | 284.79 | 6.90 |
| 5 | 5 | 291.70 | 11.14 |
| 6 | 6 | 302.84 | 15.73 |
| 7 | 7 | 318.56 | 20.87 |
| 8 | 8 | 339.43 | 26.80 |
| 9 | 9 | 366.23 | 33.77 |
| 10 | 10 | 400.00 | 42.08 |

![](img/beabda459baeca87c7935bd8bfc650c3_317_0.png)

图 9.19 将 Simulink 求解器设置为欧拉法和步长 h = 1。

##### Python 解法

使用 Python 求解例 9.4 的结果如图 9.22 所示。需要对 z 的初始猜测值进行试错。打靶法的开发是为了将常微分方程边值问题转化为等效的初值问题，然后我们可以使用上一章学到的方法来求解它们。在初值问题中，我们可以从初始值开始向前推进以获得解。

306 使用 Python® 和 Simulink® 的化学工程数值方法

![](img/beabda459baeca87c7935bd8bfc650c3_318_0.png)

图 9.20 表示使用欧拉法求解例 9.4 中由打靶法生成的代数方程的 Simulink 模块图。

![](img/beabda459baeca87c7935bd8bfc650c3_318_1.png)

图 9.21 由示波器生成的例 9.4 中方程解的图。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
x = np.linspace(0, 10, 100)
def equations(x, y):
    yprime = np.zeros(2)
    # 打靶法，所需方程
    yprime[0] = y[1]
    yprime[1] = -0.05*(200- y[0])
    return yprime
tol = 1e-6
```

![](img/beabda459baeca87c7935bd8bfc650c3_319_0.png)

图 9.22 例 9.4 中描述的方程的 Python 解。

```python
max_iters = 1000
low = -10
high = 10
count = 0
while count <= max_iters:
    count = count + 1
    xspan = (x[0], x[-1])
    # 设置初始条件
    y0 = [300, -13.24]
    # 使用我们的猜测值求解系统
    sol = solve_ivp(equations, xspan, y0, t_eval = x)
    # 从解对象中提取函数值。
    y_num = sol.y[0, :]
    # 绘制解
    plt.plot(x, y_num, 'b-', label='Numeric')
    plt.plot([0, 10], [300,400], 'ro')
    print(y_num[-1])
    plt.grid(True)
    plt.xlabel('x', fontsize=24)
    plt.ylabel('y', fontsize=24,rotation=0)
    plt.yticks(fontsize=16)
    plt.xticks(fontsize=16)
    plt.xlim((0,10))
    plt.ylim((250,400))
```

##### 例 9.5 应用打靶法求解边值问题

使用打靶法在区间 [1, 2] 内求解以下二阶边值问题。

$$\frac{d^2y}{dx^2} = 6x, \quad y(1) = 2, \quad y(2) = 9$$

使用 Python、Simulink 和 MATLAB 手动求解。

##### 解法

我们将遵循以下步骤：

1.  将二阶常微分方程转换为一阶常微分方程组。
2.  猜测新常微分方程中未知的初始条件。
3.  求解初值问题。
4.  检查是否满足已知的边界条件。
5.  在需要时修改猜测值并重新求解问题。

首先，我们将二阶常微分方程转换为两个一阶常微分方程初值问题，令

$$\frac{dy}{dx} = z, \quad y(1) = 2$$
$$\frac{dz}{dx} = 6x, \quad z(1) = 2 \text{ (猜测值)}$$

现在我们有两个初值问题，作为第一次近似，我们使用欧拉法。

$$\frac{dy}{dx} = f_1(x, y, z) = z$$
$$\frac{dz}{dx} = f_2(x, y, z) = 6x$$

初始条件：$x_0 = 1$, $y_0 = 2$, $z_0 = 2$(猜测值)

$$x_1 = x_0 + h = 1 + 0.5 = 1.5$$

我们正在实现欧拉法来同时求解两个常微分方程。

$$y_{i+1} = y_i + hf_1(x_i, y_i, z_i)$$
$$z_{i+1} = z_i + hf_2(x_i, y_i, z_i)$$

代入

$$x_0 = 1, \quad y_0 = 2, \quad z_0 = 2$$
$$y_1 = y_0 + hf_1(1, 2, 2) = 2 + 0.5(2) = 3$$
$$z_1 = z_0 + hf_2(1, 2, 2) = 2 + 0.5(6(1)) = 5.$$
$$x_1 = 1.5, \quad y_1 = 3, \quad z_1 = 5$$
$$y_2 = y_1 + hf_1(x_1, y_1, z_1) = y_1 + f_1(1.5, 3, 5) = 3 + 0.5(5) = 5.5$$
$$z_2 = z_1 + hf_2(x_1, y_1, z_1) = 5 + hf(1.5, 3, 6) = 5 + 0.5(6(1.5)) = 9.5$$

最好将其整理成表格，如表 9.4 所示。

###### 表 9.4
假设 z(0) = 0 作为初始猜测值

| i | x_i | y_i | z_i |
|---|---|---|---|
| 0 | 1 | 2 | 2 |
| 1 | 1.5 | 3 | 5 |
| 2 | 2.0 | 5.5 | 9.5 |

###### 表 9.5
假设 z_0 = 5.5 作为初始猜测值

| i | x_i | y_i | z_i |
|---|---|---|---|
| 0 | 1.0 | 2.0 | 5.5 |
| 1 | 1.5 | 4.75 | 8.5 |
| 2 | 2.0 | 9.0 | 13.0 |

![](img/beabda459baeca87c7935bd8bfc650c3_321_0.png)

图 9.23 配置参数页面的求解器设置，例如 9.5（欧拉法，固定步长）。

由于 y(2) = 5.5，第一次尝试的初始猜测值 (z_o = 2) 导致边界条件不正确 (y(2) = 9)。第二次尝试猜测值 z_o = 5.5，基于此 z 的初始猜测值，结果列于表 9.5 中。打靶法在 y(2) = 9 处收敛。

##### Simulink 解法

首先，从工具栏中的建模页面，点击模型/设置。更改配置参数的默认设置。设置类型：选择固定步长；求解器选择：model1 (Euler)（图 9.23）。描述例 9.5 求解过程的 Simulink 模块图如图 9.24 所示。

![](img/beabda459baeca87c7935bd8bfc650c3_322_0.png)

图 9.24 使用欧拉法和所需固定步长求解例 9.5 中定义的方程的 Simulink 模块图。

##### Python 解法

对例 9.5 中假设模型方程的初始猜测值进行试错。结果绘制在图 9.25 中。打靶法将边值问题简化为初值问题。这是求解两点边值问题的常用方法。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
x = np.linspace(1, 2, 100)
def equations(x, y):
    yprime = np.zeros(2)
    yprime[0] = y[1]
    yprime[1] = 6*x
    return yprime
tol = 1e-6
max_iters = 100
low = -10
high = 10
count = 0
while count <= max_iters:
    count = count + 1
    xspan = (x[0], x[-1])
    # 设置要传递给求解器的初始条件向量
    y0 = [2, 2.9]
    # 使用我们的猜测值求解系统
    sol = solve_ivp(equations, xspan, y0, t_eval = x)
    # 为方便起见，从解对象中提取函数值。
    y_num = sol.y[0, :]
```

![](img/beabda459baeca87c7935bd8bfc650c3_323_0.png)

图 9.25 例 9.5 中定义的方程的 Python 解。

```python
##### 绘制解
plt.plot(x, y_num, 'b-')
plt.plot([1, 2], [2,9], 'ro')
print(y_num[-1])
plt.grid(True)
plt.xlabel('x'), plt.ylabel('y')
plt.xlabel('x', fontsize=24)
plt.ylabel('y', fontsize=24,rotation=0)
plt.yticks(fontsize=20)
plt.xticks(fontsize=18)
plt.xlim((0.8,2.2))
plt.ylim((0,10))
```

##### 例 9.6 应用打靶法

使用打靶法和显式欧拉法近似求解边值问题：

$$\frac{d^2y}{dx^2} = 2y, \quad y(0) = 1.2, \quad y(1) = 0.9, \quad h = 0.25$$

使用 Python 编程确认手动计算结果。

##### 解法

打靶法的基本思想是，我们将二阶常微分方程写成一阶常微分方程组。相应地，将二阶常微分方程边值问题分解为两个初值问题。

$$\frac{dy}{dx} = z = f_1(x, y, z), \quad y(0) = 1.2$$

$$\frac{dz}{dx} = 2y = f_2(x, y, z), \quad z(0) = \text{猜测值}$$

##### 表 9.6
使用打靶法和欧拉法求解例 9.6 中定义方程的解

| i | x_i | y | z |
|---|---|---|---|
| 0 | 0 | 1.2 | -1.0834 |
| 1 | 0.25 | 0.92915 | -0.4834 |
| 2 | 0.5 | 0.8083 | -0.01883 |
| 3 | 0.75 | 0.803594 | 0.385325 |
| 4 | 1 | 0.899925 | 0.787122 |

使用欧拉法，步长 h = 0.25，
在 x = 0.25 处

y_1 = y_0 + 0.25f_1(0, 1.2, -1.0834)

y_1 = 1.2 - 0.25 × (-1.0834) = 0.929

z_1 = z_0 + 0.25f_2(0, 1.2, -1.0834)

z_1 = -1.0834 + 0.25 × (2 × 1.2) = -0.4834

其余数值列于表 9.6 中。

##### Python 解法

图 9.26 展示了针对假设常微分方程进行试错法求解的结果。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
x = np.linspace(0, 1, 4)
def equations(x, y):
    yprime = np.zeros(2)
    # the desired ODE(BVP) d2y/dx2=2y, dy/dx=z, dz/dx = 2y
    yprime[0] = y[1]
    yprime[1] = 2*y[0]
    return yprime
tol = 1e-6
max_iters = 100
low = -10
high = 10
count = 0
while count <= max_iters:
    count = count + 1
    xspan = (x[0], x[-1])
    # Set the initial condition vector to be passed into the solver
    y0 = [1.2, -1.25]
    # Solve the system using our guess
    sol = solve_ivp(equations, xspan, y0, t_eval = x)
```

![图 9.26](img/beabda459baeca87c7935bd8bfc650c3_325_0.png)

图 9.26 使用 Python 对例 9.6 进行试错法求解的结果。

```python
##### For ease of use, extract the function values from the solution object.
y_num = sol.y[0, :]
##### Plot the solution
plt.plot(x, y_num, 'ro-', label='Numeric')
plt.plot(0, 1.2, 'bo'), plt.plot(1, 0.9, 'bo')
print(y_num[-1])
plt.grid(True)
plt.xlabel('x'), plt.ylabel('y')
plt.xlabel('x', fontsize=24)
plt.ylabel('y', fontsize=24, rotation=0)
plt.yticks(fontsize=20)
plt.xticks(fontsize=18)
plt.xlim((0, 1.2))
plt.ylim((0.7, 1.3))
```

在下面的解法中，z 值的初始猜测由 Python 确定，无需初始猜测的试错法求解（图 9.27）。

```python
from scipy.integrate import solve_bvp
import numpy as np
import matplotlib.pyplot as plt
##### Solve the BVP of differential equations
##### d2y/dx2 = 2y, y(0)=1.2 y(1)=0.9
def dydx(x, y):
    dy0 = y[1]
    dy1 = 2*y[0]
    return np.vstack((dy0, dy1))
##### Calculation The boundary conditions
def boundCond(ya, yb):
    # The boundary conditions y(xa=0) = 1.2, y(xb=1) = 0.9
    fa = 1.2
    fb = 0.9
    return np.array([ya[0]-fa, yb[0]-fb])
##### Independent variables, points (xa, xb)
```

![图 9.27](img/beabda459baeca87c7935bd8bfc650c3_326_0.png)

图 9.27 Python 解法，其中函数找到了初始猜测值。

```python
xa, xb = 0, 1
xini = np.linspace(xa, xb, 11) # determine x Initial value of
yini = np.zeros((2, xini.size)) # determine y Initial value of
res = solve_bvp(dydx, boundCond, xini, yini) # solve BVP
xSol = np.linspace(xa, xb, 100) # Output mesh node
ySol = res.sol(xSol)[0] # At mesh nodes y value
##### plot section
plt.plot(xSol, ySol, 'r-')
plt.plot(0, 1.2, 'bo')
plt.plot(1, 0.9, 'bo')
plt.grid()
plt.xlabel('x', fontsize=24)
plt.ylabel('y', fontsize=24, rotation=0)
plt.yticks(fontsize=20)
plt.xticks(fontsize=18)
plt.xlim((-0.05, 1.1))
plt.ylim((0.7, 1.3))
```

### 9.4 总结

本章讨论了常微分方程和边值问题的数值解法。边值问题指定了因变量在边界处的值。使用初值问题的策略来求解边值问题。打靶法需要猜测一个初始条件来替代边界条件，并通过迭代找到合适的解。

### 9.5 习题

1.  使用打靶法求解以下边值问题；将方程拆分后，使用显式欧拉法（步长，$h=1$）同时对两个初值问题进行数值积分。

$$\frac{d^2y}{dx^2} = 2y - 8x + 72, \quad y(0)=0, \quad y(9)=0$$

2.  使用打靶法求解以下边值问题

$$\frac{d^2y}{dx^2} = 2y, \quad y(0) = 1.2, y(1) = 0.9$$

使用步长 $h = 0.25$。通过显式欧拉法求解等效的初值问题组。

3.  考虑以下边值问题

$$\frac{d^2y}{dx^2} = y, \quad y(0) = 0, y(2) = 1$$

使用打靶法求解，并使用步长为 $h = 0.1$ 的 Heun 法对同时生成的初值问题组进行数值积分。

4.  使用有限差分法求解以下边值问题

$$\frac{d^2y}{dx^2} = -y, \quad y(0) = 0, y(1) = 1, h = 0.25$$

答案：$y_1 = 0.2943, y_2 = 0.5701, y_3 = 0.8108$

5.  使用有限差分法求解以下常微分方程，

$$\frac{d^2y}{dx^2} = 4(y - x)$$

给定以下边界条件和步长，$h = 0.25$

$$y(0) = 0, y(1) = 2$$

答案：$y_1 = 0.3951, y_2 = 0.8265, y_3 = 1.3396$

6.  使用有限差分近似求解以下边值问题，将区间划分为四个等份。

$$\frac{d^2y}{dx^2} = y + x, \quad y(0) = 0, y(1) = 0$$

答案：$y_1 = -0.035, y_2 = -0.056, y_3 = -0.050$

7.  使用打靶法求解以下边值问题；使用任意方法求解 $y = 10$ 处的常微分方程。

$$\frac{d^2y}{dx^2} + 0.01(20 - y) = 0, \quad y(0) = 40, y(10) = 200$$

8.  使用打靶法求解

$$\frac{d^2y}{dx^2} - \frac{2}{7}\frac{dy}{dx} - \frac{y}{7} + \frac{x}{7} = 0$$

给定边界条件，$y(0)=5$ 和 $y(20)=8$。使用隐式欧拉法，步长为 0.5，求 $y(10)$。

9.  使用打靶法和欧拉法求解以下边值问题，步长为五，$z$ 的初始猜测值为一。计算 $x=10$ 处的温度。

$$\frac{d^2T}{dx^2} + \frac{dT}{dx} - Tx - 7 = 0$$

边界条件为

$$T(0)=20, \frac{dT}{dx}(10)=55$$

10. 使用打靶法求解以下边值问题。将边值问题拆分为两个初值问题，并使用显式欧拉法（$h=0.2$）求解由二阶常微分方程等效生成的一阶常微分方程组，使用初始猜测值 $z(0)=1.5$。

$$\frac{d^2T}{dx^2} + 2\frac{dT}{dx} - x^2\frac{dT}{dx} - x = 0$$

边界条件为

$$y(0)=1, y(1)=1.75$$

## 参考文献

1.  Ascher, U.M., Mattheij, R.M., and Russell, R.D., 1995, *Classics in Applied Mathematics, Numerical Solution of Boundary Value Problems for Ordinary Differential Equations*. Philadelphia: Society for Industrial and Applied Mathematics.
2.  Polyanin, A.D., and Zaitsev, V.F., 2003, *Handbook of Exact Solutions for Ordinary Differential Equations*. Boca Raton: Chapman & Hall/CRC Press.

## 附录 A
Python 编程代码

### A.1 为什么 Python 著名且不可或缺？

它是一种通用编程语言，易于学习和使用，适用于多个领域。例如，Web 开发、数据分析、数据工程、数据科学、机器学习和人工智能。因此，Python 的广泛使用使其在所有领域都广受欢迎，用户更倾向于选择它而非其他编程语言。与其他编程语言不同，Python 不需要编译器（翻译器）将程序转换为机器能理解的形式。全球兼容性至关重要，这使得整合文件夹和在不同领域使用单一语言变得非常有益。

### A.2 简介

程序员在编写代码时遵循若干规则。规则列表如下：

1.  追求更少的代码行数；如果 10 行代码能完成与 20 行代码相同的任务，那么为什么要增加不必要的复杂性和代码行数来运行呢？
2.  追求更简单的代码；程序代码应易于不同程序员阅读和理解，因为不同的程序员可能处理同一段代码。
3.  追求显式而非隐式代码；代码应清晰、完整地表达，不留任何隐含之意。
4.  追求扁平代码而非嵌套代码；例如，在 ‘if’ 函数中，保持代码扁平比嵌套更好，这样行的起始点就不会越来越远。
5.  追求稀疏的代码行；密集的代码并不理想，一个直接、稀疏的程序更容易处理。
6.  追求可读性；考虑其他处理同一代码的程序员。

在编写 Python 代码时牢记这些准则，将有助于程序员的代码更高效、更简单、更易于理解，并且需要更少的计算时间。

### A.3 环境设置

本书使用 Spyder 程序来编写代码。Spyder 是一款免费的开源工具，用 Python 编写以运行 Python 代码。它具有交互式用户界面和出色的可视化功能。Spyder 包含多个组件，并可通过任何插件进行更新，从而增加了为程序添加更多功能的可能性。Spyder 可在 Windows、MacOS 和 Linux 上免费使用。Python 的最新版本是 3.9.5，于 2021 年 5 月 3 日发布。

本书使用 Spyder 来编写 Python 程序。Spyder 是一个强大的 Python 编程语言交互式开发环境（或 IDE）。图 A.1 展示了 Spyder 的用户界面。

以检查 Windows 上当前 Python 版本为例，可以使用以下简单代码：

```
import sys
print("User Current Version:-", sys.version)
```

其输出结果示例如下：

```
User Current Version:-3.7.13 (default, Apr 24 2022, 01:04:09)
[GCC 7.5.0]
```

设置好程序并学习了编码规则后，就可以介绍 Python 的基础知识了。在任何编程语言中，第一个教授的函数都是负责在屏幕上显示“Hello world!”。在 Python 中，这可以通过一行代码轻松完成，如下所示：

```
print("Hello world!")
```

![](img/beabda459baeca87c7935bd8bfc650c3_330_0.png)

图 A.1 Python 的 Spyder 交互式开发环境。

运行代码时，你应该会看到以下输出：

```
Hello world!
```

从结果可以看出，括号本身不会被显示，但在编写代码时必须使用它们来指明所需的文本。当编辑器读取 `print` 函数时，它会显示括号内的任何内容。学习 Python 的入门阶段，首先会教授一个基本函数——`print` 函数。`print` 函数可以在任何需要显示消息的地方使用。

关于编写注释：
使用 `#` 号表示注释的开始。
如果注释跨越多行：在开头使用 `'''`，然后在结尾使用 `'''` 表示注释结束，这些行在命令运行时不会被执行。

### A.4 第一部分：Python 基础

Python 中使用了以下几种数学表达式：
`+ - * /` 分别代表加法、减法、乘法、除法。
示例：

```
#编写多行数学运算时，需要使用 print 函数
print(4+5) #加法
print(4+4*2) #Python 在执行时遵循运算顺序
print(36/4) #除法示例
print(36/4+9/3+2*2) #运算顺序示例（从左到右计算）
#结果：
9
12
9.0
16.0
```

`%` 代表取余数。
示例：

```
101%10 #计算 101 除以 10 的余数
#结果：
1 #结果为 1
```

Python 可以处理整数和实数。
示例：

```
print(1.123) #多位数的实数
print(3/2) #运算符产生实数结果
print(-1.123) #可以是正值或负值
#结果：
1.123
1.5
-1.123
```

Python 中还有其他数学函数，但要使用它们，必须将 `math` 类导入到 Python 代码中。然后可以按如下方式使用这些函数：

```
from math import * #导入类
print(cos(90)) #计算弧度制的余弦值
print(pi) #pi 代表圆周率
print(e) #e 代表欧拉数
#结果：
-0.4480736161291701
3.141592653589793
2.718281828459045
```

Python 中还有其他数学函数，如下表所示。

| 命令名称 | 描述 |
| :--- | :--- |
| Cos (值) | 余弦，角度单位为弧度 |
| Sin (值) | 正弦，角度单位为弧度 |
| Log (值) | 对数，底数为 *e* |
| log[] (值) | 对数，底数为 [] |
| Max (值1, 值2) | 求最大值 |
| Min (值1, 值2) | 求最小值 |
| Int (值) | 将值转换为整数 |
| Float (值) | 将值转换为浮点数 |
| Abs (值) | 输出绝对值 |
| Round (值) | 输出四舍五入到最接近的整数 |
| Sqrt (值) | 平方根 |

Python 可以存储变量并为其赋值，如下所示：

```
x = 2 #定义变量 x
y = 2 #定义变量 y
z = 'hey' #变量可以定义为字符串
#变量可以以任何可能的方式使用
print(x+y)
print(x*y)
print(x/y)
print(z)
#结果：
4
4
1.0
Hey
```

编程的一个重要功能是能够输入信息；这可以通过 `input` 函数来实现。当 `input` 函数与文本一起使用时，会显示文本，然后程序会等待用户输入以继续。一个使用 `input` 函数的示例如下：

附录 A

321

```
age = input("How old are you:") #input 函数赋值给变量
print('Your age is ', age) #添加逗号然后变量可以显示它
print('You were born on ', 2022 - int(age)) #将变量定义为整数以允许减法
#结果：
How old are you: 24
Your age is 24
You were born on 1998
```

### A.5 第二部分：IF 函数

`if` 函数仅在条件为真时执行一组函数，如下所示：

```
a = input('Input the GPA value: ') #请求输入
if float(a) > 3.6: #Python 中的输入总是被视为字符串，因此必须识别为数字
    print("You have excellent academic standing") #if 函数的解决方案
#结果
Input the GPA value: 3.67
You have excellent academic standing
```

`if` 函数可以扩展，并使用 `elif` 函数（代表“else if”）添加其他条件，如果输入不符合任何条件，则添加 `else` 函数。前面的示例可以扩展如下：

```
a = input('Input the GPA value: ') #请求输入
if float(a) >= 3.6: #Python 中的输入总是被视为字符串，因此必须识别为数字
    print("You have excellent academic standing") #if 函数的解决方案
elif float(a) >= 3.0:
    print("You have good academic standing") #注意制表符
elif float(a) >= 2.5:
    print("You have acceptable academic standing")
else:
    print("You have bad academic standing")
#答案 1
Input the GPA value: 3.8
You have excellent academic standing
#答案 2
Input the GPA value: 3.5
You have good academic standing
#答案 3
Input the GPA value: 2.8
You have acceptable academic standing
#答案 4
Input the GPA value: 2
You have bad academic standing
```

另一个使用 `if`、`elif` 和 `else` 函数的示例如下：

```
married = input('Are you married (Y/N):') #问题
if married == 'Y': #== 表示“是否相等”
    print("Congratulations") #显示结果
elif married == 'N': #elif 代表 else if
    print("Good luck") #显示结果
else: print("False input") #程序失败的方式总是存在，因此必须考虑
#回答 'Y'
Are you married (Y/N): Y
Congratulations
#回答 'N'
Are you married (Y/N): N
Good luck
#回答其他
Are you married (Y/N): g
False input
```

#### A.5.1 For 循环

在循环方面，`for` 循环在指定的一组值上重复一组语句。一个变量名在每次重复时赋予一个值以跟踪进度。这组值可以是使用 `range` 函数生成的一系列整数。

```
for x in range(6):
    print(x)
#结果：
0
1
2
3
4
5 #值从 0 开始，不在 6 结束，而是在 5 结束，但结果总数是 6
```

`for` 循环语句可以在每次重复时保存，如下所示：

```
a = 0
for x in range(6):
    a = a+x
    print(x)
print(a)
#结果：
0
1
2
3
4
5
15 #所有 x 值的总和
```

Python 中使用的另一个循环是 `while` 循环，它在条件保持为真时执行一组语句，仅在条件为假时停止。示例如下：

附录 A

```
x = 1
while x < 100: #条件
    x = x*2
    print(x)
#结果：
2
4
8
16
32
64
128 #语句运行直到条件为假
```

有几种逻辑表达式可与 `if` 语句和循环一起使用，如下表所示：

| 逻辑表达式 | 含义 |
| --- | --- |
| == | 是否相等 |
| != | 是否不相等 |
| < | 小于 |
| <= | 小于或等于 |
| > | 大于 |
| >= | 大于或等于 |

将逻辑表达式与其他运算符结合使用会非常有用。运算符示例如下表所示：

| 运算符 | 含义 |
| --- | --- |
| and | 组合条件，所有条件都必须为真 |
| or | 任一条件为真即可 |
| not | 如果表达式为假，则输出 'True' |

循环可能无限运行，因此需要循环控制。循环控制如下表所示：

| 函数 | 含义 |
| --- | --- |
| break | 终止循环 |
| continue | 结束当前迭代并继续下一次 |
| pass | 用作未来代码的占位符 |

### A.6 第三部分：数据类型

数据类型是对象的属性，而非变量的属性。当向变量输入值时，Python 总是将其视为字符串（文本）。因此，需要进行澄清以识别每个变量。为此，可以使用多种数据类型和函数。下表列出了 Python 中使用的几种函数、运算符和符号。

| 运算符 | 含义 |
| :--- | :--- |
| int(x) | 将 x 转换为整数 |
| float(x) | 将 x 转换为浮点数 |
| xEy | E 是数学上的 × 10^y |
| x ** y | ** 是指数运算符 |
| J | 复数 |

在 Python 中可以使用 ‘j’ 来标识复数和 √-1 的值。复数示例如下：

```
x = 1+2j
z = 2j
sum = x + z
print(sum)
#结果
(1+4j) #复数相加
```

#### A.6.1 字符串

将变量定义为字符串时，仍然可以使用 ‘+’ 运算符，如下所示：

```
x = 'Hello' #定义为字符串
y = 'How are you'
z = x + ', ' + y #变量相加
print(z) #打印函数
#结果：
Hello, How are you
```

可以使用三个引号将打印函数跨多行，如下所示：

```
print("""Hello
My name is Nayef
It is nice to meet you""")
#结果
Hello
My name is Nayef
It is nice to meet you
```

## 附录 A

在字符串中，每个字符都从零开始编号。以下示例展示了这一点。

示例 1：

```
x = "Apple"
for y in range(7):
    print(x[y])
#结果
A
p
p
L
e
```

示例 2：

```
x = "0123456789"
print(x[0]) #从 0 开始
print(x[1]) #1 是字符串中的第二个字符
print(x[1:4]) #包含 1、2 和 3
print(x[6:10])
#结果
0
1
123
6789
```

Python 中有用于字符串的函数，如下表所示：

| 运算符 | 含义 |
| :--- | :--- |
| len(string) | 显示字符串中的字符数 |
| str(string) | 将变量标识为字符串 |

函数示例如下：

```
x = "0123456789"
y = "CRC press"
z = 5
print(len(x)) #len 显示字符数
print(len(y))
c = z + 4
print(c) #证明 c 被视为数字
p = str(z) + ' ' + x #str 将变量视为字符串
print(p)
#结果
10
9
9
5 0123456789
```

编写打印函数时，可以使用 ‘%’ 运算符来包含数字或特定字符串。以下示例说明了这一点。

```
x = 1
y = ‘One’
print(“One is %d” %x)
print(“1 is %s” %y)
#但是，如下编写代码是错误的
#print(“1 is %d” %y) #输出错误
#结果
One is 1
1 is One
```

## 数据集合的类型

有三种数据集合类型。
第一种是‘列表’，具有有序的数据集

```
list = [“Name1”, “Name2”, “Name3”] #使用 [] 方括号
print(list[0])
print(list[1])
print(list[2])
#结果
Name1
Name2
Name3
```

第二种是‘集合’，具有无序的数据

```
set = {“Name1”, “Name2”, “Name3”, “Name4”, “Name5”} #添加更多名称以显示随机性
print(set)
#结果
{‘Name3’, ‘Name1’, ‘Name2’, ‘Name5’, ‘Name4’}
```

第三种是‘字典’，存储成对的值

```
dictionary = {
    “Company”: “Toyota”,
    “Model”: “Camry”,
    “Year”: “2022”,
    “Color”: “Black”
}
print(dictionary)
print(dictionary[“Company”])
print(dictionary[“Model”])
print(dictionary[“Year”])
print(dictionary[“Color”])
#结果
{‘Company’: ‘Toyota’, ‘Model’: ‘Camry’, ‘Year’: ‘2022’,
‘Color’: ‘Black’}
Toyota
Camry
2022
Black
```

列表中有几个函数，如下表所示：

| 列表函数 | 含义 |
|---|---|
| list.append(x) | 在列表末尾添加 x 项 |
| list.insert(i, x) | 在 i 位置插入 x 项 |
| list.remove(x) | 从列表中移除值为 x 的项 |
| list.pop(i) | 移除位置 i 的项并返回它 |
| list.index(x) | 显示第一个值为 x 的项的索引 |
| list.count(x) | 显示 x 在列表中出现的次数 |
| list.sort() | 按升序排序项 |
| list.reverse() | 反转列表中的项 |

在字典中，可以在代码中进行添加，如下例所示。

```
dic = {
"One": "1",
"Two": "2",
"Three": "3",
"Four": "90", #故意写错
"Five": "5",
"Six": "6",
"Seven": "7",
"Eight": "8",
"Nine": "9",
}
print(dic["Four"])
dic["Four"] = 4 #可以设置值
print(dic["Four"])
dic["Ten"] = 10 #可以添加值
print(dic)
del(dic["One"]) #del 删除一个元素
print(dic)
#结果
90
4
{'One':'1', 'Two':'2', 'Three':'3', 'Four':4, 'Five':'5',
'Six':'6', 'Seven':'7', 'Eight':'8', 'Nine':'9', 'Ten':10}
{'Two': '2', 'Three': '3', 'Four': 4, 'Five': '5', 'Six': '6',
'Seven': '7', 'Eight': '8', 'Nine': '9', 'Ten': 10}
```

可以在字典中使用循环，如下所示：

```
CarColors = {
"Togg": "Red",
"Camry": "Black",
"Tesla": "White",
"Hyundai": "Silver",
"Mercedes": "Gold",
"BMW": "Blue",
}
for k in CarColors.keys():
    print(k, ": ", CarColors[k])
#结果
Togg: Red
Camry: Black
Tesla: White
Hyundai: Silver
Mercedes: Gold
BMW: Blue
```

列表和字典可以被复制。对于列表，使用 ‘list’ 函数进行复制，例如 l2=list(l1)。对于复制字典，使用 ‘list.copy()’ 函数。

### A.7 第四部分：函数

要在 Python 中创建一个函数，它被定义为 ‘def’。首先定义函数，然后可以随时调用，如下所示：

```
def test(): #定义一个函数
    print("This is a function test") #函数的一部分

print("To show space")
test() #调用函数
#结果
To show space
This is a function test
```

函数是可以赋值给变量、作为参数传递以及从函数返回的对象。函数需要在其后加上 ()，这是它们与变量的区别。

```
def names(name):
    print("Hello " + name)

names("Name1")
names("Name2")
names("Name3")
#结果
Hello Name1
Hello Name2
Hello Name3
```

参数与实参的区别。参数是函数定义中括号内列出的变量。而实参是调用函数时发送给函数的值。一个函数可以有两个实参，如下所示

```
def APA(author,year):
    print("(" + author + "," + year + ") ")
APA("Name1", "2022")
APA("Name2", "2020")
#结果
(Name1, 2022)
(Name2, 2020)
```

如果实参的数量未知，请在参数名称前添加 ‘*’。示例如下：

```
def kids(*names):
    print("The youngest child is " + names[2])
kids("OLd", "Middle", "Youngest")
#结果
The youngest child is Youngest
```

也可以为函数赋值，如下所示：

```
def kids(name1, name2, name3):
    print("The youngest child is " + name3)
kids(name1 = "Name1", name2 = "Name2", name3 = "Name3")
#结果
The youngest child is Name3
```

#### A.7.1 模块

模块是包含语句和定义的 Python 程序。在 Python 中，可以通过不同方式调用模块，例如。

| 函数 | 含义 |
| :--- | :--- |
| `import module` | 导入模块中的所有语句 |
| `from module import part` | 从模块导入部分内容 |
| `import module as name` | 以指定名称导入模块 |

### A.8 第五部分：文本和文件处理

字符串以引号 “” 或撇号 ‘’ 字符开始和结束。以下是编写字符串的示例：

```
“This is a string”
‘This is a string’
“This outputs error’
“This output “error”“
“This is ‘a’ string” #” 和 ‘ 被视为不同
‘This is “a” string’
```

字符串中的反斜杠 ‘\’ 根据后续字符具有不同的属性，如下例所示。

```
#print 中的注释是单独添加的
print(“
    Hello \ #打印 \n    Hello \t Hey #创建制表符空格
    Hello \n N #创建新行
    Hello \” #打印引号
    “)
#结果
Hello\nHello Hey
Hello
N
Hello "
```

字符串中的字符从 0 开始用索引编号，如下所示：
Name=“Mohamed”

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 字符 | M | o | h | a | m | e | d | “空格” |

如下例所示。

```
name = "Mohamed"
print(name[0])
print(name[1])
print(name[2])
print(name[3])
print(name[4])
print(name[5])
print(name[6])
print(name[7])
#结果
M
o
h
a
m
e
d
```

输出字符串时，可以使用不同的函数进行操作。下表显示了几个函数。

| 函数 | 含义 |
|---|---|
| capitalize | 将第一个单词大写 |
| center | 居中字符串 |
| casefold | 全部小写 |
| count(‘x’) | 计算有多少个 “x” |
| endswith(“x”) | 检查是否以 x 结尾 |
| find(“x”) | 如果字符串以 x 结尾则为真，否则为假 |
| upper | 所有字符大写 |
| lower | 所有字符小写 |

以下在示例中使用每个函数。

```
text = "python is a great language to learn" #全部小写
name = "my name is Nayef ghasem" #全部小写
```

## 附录 A

```python
mssg = "HOW ARE YOU" #全大写

print(text.capitalize()) #将首字母大写
print(mssg.center(36, '*')) #将字符串居中
print(mssg.casefold()) #转换为小写
print(mssg.count("O"))
print(mssg.count("o")) #区分大小写
print(mssg.endswith("?")) #检查是否以指定字符串结尾
print(name.find("Nayef")) #输出搜索字符串的第一个索引值
print(name.upper()) #全部大写
print(name.lower()) #全部小写
#结果
Python is a great language to learn
************HOW ARE YOU************
how are you
2
0
**False**
11
MY NAME IS NAYEF GHASEM
my name is nayef ghasem
```

`for` 循环可以按如下方式用于字符串：

```python
for x in "Tesla":
    print(x)
#结果
T
e
s
l
a
```

在 Python 中，字符通过标准化映射（如 ASCII 和 Unicode）映射到数字。因此，每个字符串字符都有一个对应的数字，如下例所示：

```python
alp = "abcdxyz"
for x in alp:
    print(x)
    print(ord(x))
#结果
a
97
b
98
c
99
d
100
x
120
y
121
z
122
```

此方法是可逆的，因为数字可以转换为字符串，如下所示：

```python
a = 97
b = 98
c = 99
print(chr(a))
print(chr(b))
print(chr(c))
#结果
a
b
c
```

### A.9 第 6 部分：对象和类

Python 是一种面向对象的编程语言，Python 中几乎一切都是对象，拥有自己的属性和方法。Python 中的类就像一个对象构造函数，或者说是创建对象的“蓝图”。
要创建一个类，代码编写如下：

```python
#类名:
    #语句
class myclass:
    a = 1
    b = 2
    c = 3

T = myclass() #链接到类的变量
print(T.a) #可以从类中调用任何内容
print(T.b)
print(T.c)
#结果
1
2
3
```

使用链接和调用方法，人们可以创建类并与不同的人共享。类听起来可能与模块相似，但区别在于类用于定义给定对象的蓝图，而模块用于在另一个程序中重用给定的代码片段。
`__init__()` 函数：
所有类都有一个名为 `__init__()` 的函数，它在类被初始化时总是会被执行。init 函数的一个示例如下：

```python
class information:
    def __init__(self, name, age): #需要 self 引用
        self.name = name
        self.age = age

T = information("Name1",24)
print(T.name)
print(T.age)
#结果
Name1
24
```

### A.10 对象方法

对象也可以包含方法（属于对象的函数），如下例所示：

```python
class information:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def myfunc(self):
        print("I am "+ self.name + "\n Nice to meet you.") #适用于字符串

T = information("Mohamed", 24)
T.myfunc()
#结果
I am Mohamed
Nice to meet you.
```

示例中使用了“self”，但它可以是用户指定的任何内容。第一个变量的目的是引用类的当前实例。如下例所示：

```python
class information:
    def __init__(anything, name, age):
        anything.name = name
        anything.age = age
    def myfunc(anything):
        print("Hello "+ anything.name + "\n Nice to meet you.")
#适用于字符串

T = information("John",63)
T.myfunc()
#结果
Hello John
Nice to meet you.
```

可以对类进行修改，主要有三种运算符，如下例所示。

```python
class information:
    def __init__(anything, name1, name2, name3):
        anything.name1 = name1
        anything.name2 = name2
        anything.name3 = name3

    def first(anything):
        print("I am "+ anything.name1)
    def second(anything):
        print("I am "+ anything.name2)
    def third(anything):
        print("I am "+ anything.name3)

list = ["Name1", "Name2", "Name3"]
T = information('name1', 'name2', 'name3')
name1 = list[0]
name2 = list[1]
name3 = list[2]
T.first()
T.second()
T.third()
T.name2 = "NMG" #可以进行赋值
#del T.name1 可用于删除
#结果
I am Name1
I am Name2
I am Name3
I am NMG
```

在类中，用户可以定义任何函数，因此也可以利用 Python 的内置运算符。

| 运算符 | 类方法 |
| :--- | :--- |
| - | `__neg__(self, cont)` 或 `__neg__(self)` |
| + | `__pos__(self, cont)` 或 `__pos__(self)` |
| * | `__mul__(self, cont)` |
| / | `__truediv__(self, cont)` |
| == | `__eq__(self, cont)` |
| != | `__ne__(self, cont)` |
| < | `__lt__(self, cont)` |
| > | `__gt__(self, cont)` |
| <= | `__le__(self, cont)` |
| >= | `__ge__(self, cont)` |

### A.11 结论

附录 A 介绍了 Python，从设置程序开始，到解释 Python 中使用的所有函数。解释了每个函数的工作方法，并提供了示例以展示实际结果。目的是解释所有可能的主要函数，但这些信息可以无限制地使用和扩展。这提供了基础，但对用户的创造力和应用没有设定限制。

## 附录 B
Simulink 简介

Simulink 是 MATLAB 的一个图形扩展，用于系统的建模和仿真。系统以框图形式绘制。Simulink 是一个软件包，用于建模和仿真输出随时间变化的动态系统。Simulink 与 MATLAB 集成，数据可以在程序之间轻松传输。

本附录旨在为没有 Simulink 先前经验的学习者提供一个教程介绍。在本附录中，我们将应用 Simulink 来求解系统模型方程。线按箭头指示的方向传输信号，并且线必须使用模块（如求和节点）进行组合。

模块有几个通用类别：

- 1. 源，例如斜坡、随机生成器、阶跃
- 2. 汇：用于输出或显示信号
- 3. 离散：传递函数、状态空间
- 4. 线性：求和、增益
- 5. 非线性：任意函数、延迟
- 6. 连接：多路复用器、Mux。
- 7. 连续和离散动态模块包括积分器、传递函数和传输延迟函数。
- 8. 数学模块：求和与乘积，以及加法模块。

首先，启动 MATLAB（图 B.1）。
用户可以通过两种方式启动 Simulink：

- 1. 单击 MATLAB 工具栏上的 Simulink 图标。
- 2. 在 MATLAB 提示符下输入 ‘>>Simulink’ 命令。

启动 Simulink 将显示 Simulink 库浏览器（图 B.2）。
单击 ‘Blank Model’ 将显示 Simulink 库浏览器（图 B.3）。
单击 ‘Library Browser’ 将显示 Simulink 库浏览器。库浏览器显示系统上安装的 Simulink 模块库的树状结构视图。可以通过将模块从库浏览器复制到模型窗口来构建模型。Simulink 常用模块（图 B.3）包含最常用的 Simulink 模块函数（图 B.4）。
库列出了可用的‘连续’函数模块（图 B.5）。这些模块在数值方法中使用最多，最常用的是传递函数（Transfer Fcn）和‘状态空间’。

336

附录 B

![](img/beabda459baeca87c7935bd8bfc650c3_348_0.png)

图 B.1 MATLAB 启动窗口。

![](img/beabda459baeca87c7935bd8bfc650c3_348_1.png)

图 B.2 Simulink 启动页面。

![](img/beabda459baeca87c7935bd8bfc650c3_348_2.png)

图 B.3 Simulink 未命名新文件。

![](img/beabda459baeca87c7935bd8bfc650c3_349_0.png)

图 B.4 Simulink 常用模块。

![](img/beabda459baeca87c7935bd8bfc650c3_349_1.png)

图 B.5 可用的 Simulink ‘连续’函数模块。

源图标产生如图 B.6 所示的库。最常用的源是‘Clock’，用于生成时间向量。‘Sinks’图标如图 B.7 所示。‘Scope’是用于绘制 Simulink 框图中特定变量信号的最常用模块。数学库包含数学函数模块（图 B.8）。

## 附录 B

图 B.6 Simulink ‘sources’ 库。

图 B.7 Simulink ‘sinks’ 库。

图 B.8 数学运算库。

##### 示例 B.1 将摄氏度 (°C) 转换为华氏度 (°F)

使用 Simulink 对以下代数方程进行建模：

$$T_C = (T_F - 32) / 1.8$$

##### 解决方案

1.  要创建一个新模型，请启动 MATLAB，点击 **Simulink**，然后点击 **Blank Model**。
2.  点击库浏览器工具栏中的 **New** 按钮。Simulink 会打开一个新的模型窗口（图 B.9 和 B.10）。
3.  点击 **Library Browser** 按钮。

要创建此模型，你需要从以下 Simulink 模块库中将模块拖放到模型中：

1.  从 **Sources Library** 复制 Constant 模块，用于定义常数三十二 (32)。
2.  从 **Math** 库中获取 Gain 模块，用于将输入信号乘以 1.8。
3.  从 Math 库中获取 Sum 模块，用于将两个量相加。
4.  从 Sinks 库中获取 Scope 模块，用于显示输出。

接下来，将这些模块收集到模型窗口中（图 B.11）。

**图 B.9** Simulink 文件的新建未命名空白页。

图 B.10 常用模块。

图 B.11 示例 B1 的 Simulink 解决方案。

图 B.12 线性阶微分方程模型的 Simulink 解决方案。

##### 示例 B.2 求解单个 ODE

求解线性一阶微分方程：

$$\frac{dy}{dt} = \frac{2}{t}y + t^2, \quad y(1) = 1$$

##### 解决方案

该方程使用 Simulink 求解如下：
图 B.12 显示了此示例的模型。通过运行仿真，我们获得了数值解以及精确解 ($y = t^3$)。模型的时间间隔应从 1 开始，因为初始条件是 $y(1) = 1$。为此，在服务器上，将开始时间选择为 1，而不是零。以获得更好的裁剪效果。
建模/模型设置
设置 Start Time 的值：1

##### 示例 B.3 求解线性代数方程

使用 Simulink 求解以下代数方程：

$$2x + y - 2z = 3$$
$$x - y - z = 0$$
$$x + y + 3z = 12$$

##### 解决方案

该问题可以整理成矩阵形式如下：

$$AX = B$$
$$\begin{pmatrix} 2 & 1 & -2 \\ 1 & -1 & -1 \\ 1 & 1 & 3 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 3 \\ 0 \\ 12 \end{pmatrix}$$

重新排列以准备 Simulink 求解，例如 $AX - B = 0$

$$\begin{pmatrix} 2 & 1 & -2 \\ 1 & -1 & -1 \\ 1 & 1 & 3 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} - \begin{pmatrix} 3 \\ 0 \\ 12 \end{pmatrix} = 0$$

##### Simulink 解决方案

打开新的 Simulink 页面，并选择图 B.13 中所示的模块。
选择 gain，双击，并在 Gain 窗口中输入矩阵（图 B.14）。
[2 1 -2; 1 -1 -1; 1 1 3]
乘法：Matrix(K*u) (u 向量)
选择 constant，双击，并如图 B.15 所示输入常数。

##### 示例 B.4 求解一阶微分方程

在 MATLAB Simulink 中求解一阶微分方程：

$$\frac{dy}{dt} = \frac{1}{t^2}y + \frac{3}{t}, \quad y(1) = -2$$

构建 Simulink 框图，并在 1-4 秒的范围内运行它（图 B.16）。

图 B.13 示例 B.3 矩阵的解决方案。

图 B.14 矩阵系数和乘法（u 向量）。

##### 解决方案

将建模仿真周期设置在 0 到 4 之间。配置参数的设置可以通过 MODELING/Model setting 进行修改（图 B.17 和 B.18）。

图 B.15 矩阵常数系数。

图 B.16 示例 B.4 解决方案的 Simulink 框图。

图 B.17 更改仿真开始时间。

图 B.18 y 对时间的绘图。

##### 示例 B.5 求解二阶微分方程

使用 Simulink 求解以下二阶微分方程：

$$\frac{d^2y}{dt^2} + 3\frac{dy}{dt} + 40y = 0$$

使用以下初始条件，

$$y(0) = 1, \frac{dy}{dt}(0) = \frac{1}{3}$$

##### Simulink 解决方案

重新排列二阶 ODE，使左侧的最高阶项等于其余项。

$$\frac{d^2y}{dt^2} = -3\frac{dy}{dt} - 40y$$

初始条件为 1 和 1/3（图 B.19）。
绘图如图 B.20 所示。
默认示波器背景颜色为黑色，如图 B.21 所示。

图 B.19 示例 B.4 二阶 ODE 的 Simulink 解决方案。

图 B.20 y 对时间的绘图。

图 B.21 使用 view/style 更改示波器背景和颜色。

图 B.22 示例 B.6 中提出的多项式方程的 Simulink 解决方案。

##### 示例 B.6 使用 Simulink 求解高阶多项式方程

使用 Simulink 求解以下多项式代数方程：

$$5x^6 + 4x^4 - 5x^3 = 10$$

##### 解决方案

重新排列方程，使右侧为零。

$$5x^6 + 4x^4 - 5x^3 - 10 = 0$$

将初始猜测值代入 0.0 得到根 0–0.96。
将初始猜测值设置为 1.0 得到根 1.135（图 B.22）。

##### 示例 B.7 使用 Simulink 求解联立方程

使用 Simulink 同时求解以下代数方程：

$$5x + 4y - 5z = -5$$
$$3x - 8y + 2z = 10$$
$$7x - 4y - z = -14$$

##### 解决方案

重新排列方程，使右侧为零。

$$5x + 4y - 5z + 5 = 0$$
$$3x - 8y + 2z - 10 = 0$$
$$7x - 4y - z + 14 = 0$$

代数方程组的解在图 B.23 中求解。另一种方法是将其写成矩阵形式如下：

$$AX - B = 0$$
$$5x + 4y - 5z + 5 = 0$$
$$3x - 8y + 2z - 10 = 0$$
$$7x - 4y - z + 14 = 0$$

$$\begin{pmatrix} 5 & 4 & -5 \\ 3 & -8 & 2 \\ 7 & -4 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} - \begin{pmatrix} -5 \\ 10 \\ -14 \end{pmatrix} = 0$$

**图 B.23** 示例 B.7 的 Simulink 解决方案。

图 B.24 示例 B.7 中定义的代数方程的 Simulink 替代解决方案。

更直接的解决方案并使用矩阵结构，示例 B.7 的 Simulink 框图如图 B.24 所示。

##### 示例 B.8 使用 Simulink 求解简单多项式

使用 Simulink 求解单个齐次多项式方程：

$$x^2 - x - 2 = 0$$

##### 解决方案

使用 Simulink Algebraic Constraint 函数，找到其中一个根 (-1)，如图 B.25 所示。

##### 示例 B.9 使用 Simulink 求解包含 Sin 和 Cos 的简单多项式

使用 Simulink 求解单个齐次多项式方程：

$$3x^3 + 5\sin(x) - 7\cos(2x) = 0$$

##### 解决方案

图 B.26 显示了用于求解包含三角函数（即 sin(x), cos(2x)）的多项式方程的 Simulink Algebraic Constraint 函数。

图 B.25 示例 B.8 单个齐次多项式方程的 Simulink 解决方案。

图 B.26 示例 B.9 cos 和 sin 函数的 Simulink 解决方案。

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 索引

注意：**粗体**页码指表格，*斜体*页码指图。

- “代数约束”模块 92, 114
- 代数方程 283, 339, 342
  - 线性方程 4–7
  - 非线性方程 7–13
- 代数操作概念 13
- 算法 1–2, 51, 58, 61, 64, 70, 247
  - 欧拉算法 248
  - 中点算法 255
  - NR算法 124
  - 割线算法 126
  - 托马斯算法 283
  - 梯形算法 190
- 解析方法 1–3, 28
  - 后向欧拉法 217–222
    - 图形解释 218
    - 手动求解 218–219
    - Python求解 221–222
    - Simulink和MATLAB求解 219–221
  - 二分法 3, 127
    - 优点 90
    - 缺点 90
    - 试位法 93
    - 实现 90–92
    - Python求解 91, 93
  - 布尔法则
    - 解析积分值 194
    - 定积分 193–194
    - 图形表示 194
    - MATLAB代码 195
    - Python求解 195
    - Simulink求解 194–195
  - 边界条件 (BCs) 279–281
    - 边值问题 281
    - 初值问题 281
  - 边值问题 (BVP) 19–27, 279–280
    - 边界条件 281
    - 有限差分法 282–283, 290–302
    - 初值问题 281
    - 打靶法 302–314
    - 托马斯算法 283–290
  - 区间法，求根 88–90
    - 二分法 90–93
    - 试位法 93–97
    - 图形表示 89
    - Python生成的图 89
    - 里德法 97–101
  - 笛卡尔方程 74
  - 中心有限差分 282
  - 常系数 344
  - 连续搅拌釜反应器 (CSTR) 9
    - 液相反应 12–13
  - 克拉默法则
    - 实现 43–48
    - 含义 38
    - 不相容方程 50–51
    - 2 × 2矩阵 48–49
    - Python求解 40, 47
    - Simulink代数约束模块 38–39
    - Simulink MATLAB函数 39–40
    - Simulink求解 46–47
    - 三个线性方程 37
    - 两个线性方程 36
  - 三次方程 130–133
  - 数据类型 324
  - 定积分 177, 178
    - 近似值 179, 180
    - 布尔法则 193–194
    - 提及的函数 178
    - 实值函数 178
    - 矩形近似 178
    - 辛普森法则 179, 182, 184
    - 梯形法则 188
  - 行列式计算 40–41
    - Python求解 41–42
    - Simulink求解 41
  - 微分方程
    - 定义 279
    - 混合罐 16
  - 数字计算过程 2
  - 直接积分 188
  - 直接法 3
  - 特征值和特征向量 144
    - 应用 145, 157–163
    - 常微分方程 150–157
    - Python求解 149
    - Simulink求解 147
  - 消元法 163–167
    - 特征值和特征向量 167–168
    - Python求解 171
    - Simulink求解 168–171
  - 欧拉显式法
    - Python求解 216–217
    - Simulink/MATLAB求解 214–216
  - 欧拉法 208
    - 应用 248–250
    - 解释数值方法 208
    - Python代码 212–213, 253–254
    - Simulink和MATLAB求解 210–212, 250–253
  - 欧拉解 208
  - 试位法
    - Python求解 97
    - 试位法 93–96
  - 有限差分法 (FDMs) 282–283, 293–294
    - 应用 283–286, 290
    - 近似 283
    - Python求解 289–290
    - 二阶BVP 297–302
    - 二阶方法 283
    - Simulink求解 286–289
  - 一阶微分方程 247, 342–343
  - 不动点迭代法
    - 应用 109–111, 113
    - Python求解 112, 115–116
    - Simulink求解 111, 113–115
  - for循环 322–323
  - 四阶龙格-库塔法 147, *148*
  - 气相反应 11
  - 高斯消元法 3
    - 实现 53–57
    - Simulink MATLAB函数 57
    - 三个线性代数方程 52
    - 上三角矩阵 53
  - 高斯-雅可比法
    - 应用 63–66
    - Python求解 65–66
    - Simulink求解 64–65
  - 高斯-约当消元法
    - 实现 59–60
    - Python求解 61–62
    - Simulink MATLAB函数 61
  - 高斯-赛德尔法
    - 应用 67–68
    - Python求解 69–70
    - Simulink求解 68–69
  - 图解法 74
    - 图解求根法 86–88
    - 高阶方程 78–81
    - Python求解 77–78
    - 二次方程的根 81–83, 84–86
    - Simulink求解 75–76
  - 图形用户界面 (GUI) 形状 251
  - 休恩法
    - 图形描述 226
    - 初值非线性常微分方程 227
    - Python求解 230–231
    - Simulink和MATLAB求解 228–230
  - 高阶方程，求根
    - Python求解 80–81
    - Simulink求解 79
  - 高阶多项式方程 348
  - 'if'函数 321–322
  - 自变量值 279
  - 间接数值方法 4
  - 初始误差分析 1
  - 初值问题 (IVP) 19, 247, 279, 281
    - 特征值和特征向量 144–163
    - 消元法 163–171
    - 一阶常微分方程解法 144
    - 稳态条件 144
  - 积分 177
  - 交互式开发环境 (IDE) 318
  - 迭代数值方法 3–4
  - 雅可比法 3, 63, 68
  - 线性代数方程 (LAE) 5, 292, 298
    - 系数矩阵 32
    - 克拉默法则 36–51
    - 定义 31–33
    - 高斯消元法 51–58
    - 高斯-雅可比迭代法 62–66
    - 高斯-约当消元法 58–62
    - 高斯-赛德尔迭代法 66–70
    - 矩阵逆 34–35
    - 矩阵性质 33–34
    - 矩阵转置 35–36
    - 与非线性方程对比 **5**
      - 单变量 5–6
      - 运算性质 33–34
      - 代入法 4
      - 两数之和 6–7
  - 线性方程组 5, 282
  - 线性阶微分方程模型 341, *341*
  - 液相反应 12–13
  - 质量传递，管状液体流动 24
  - 数学函数 320
  - '数学运算/代数约束'函数 286
  - 数学运算库 *338*
  - MATLAB代码 107
    - 有限差分近似 299
    - 编程语言 147
    - 割线法 129, 132
    - 辛普森法则 183
    - Simulink MATLAB函数 50
  - MATLAB程序
    - 矩形法则（中点法则） 192
  - MATLAB求解
    - 皮卡德迭代法 242–243
    - 龙格-库塔法 233–235
  - 矩阵
    - 系数 37
    - 逆 34–35
    - 性质 33–34
    - 转置 35–36
    - 3 × 3矩阵
      - Python求解 43
      - Simulink求解 42–43
  - 矩阵系数和乘法 343
  - 中点法
    - 图形表示 223
    - 手动求解 255–257
    - Python程序 259–260
    - Python求解 225–226
    - Simulink和MATLAB求解 224–225
    - Simulink求解 257–260
  - 模块，Python代码 329
  - 穆勒法
    - 应用 136
    - 图形展示 134
    - Python求解 138–139
    - Simulink求解 136–137
  - 多元NR法
    - Python求解 124–126
    - Simulink求解 124
  - 纳维-斯托克斯方程 26–27
  - 牛顿法 3, 126
  - 非线性代数方程 113
    - 应用 8–10
    - 与线性方程对比 5
    - 液相反应 12–13
    - 数值积分 11–12
    - 方程组 7–8
  - 非线性方程
    - 区间法 73
    - 一维方程 104
    - 二维方程 104
  - NR法
    - 应用 120–122
    - Python求解 120
    - 求根，步骤 117
    - Simulink求解 118–120
    - 单个多项式方程 117–118
  - 数值分析 2
  - 数值积分 11–12, 177, 207
    - 任意边界 178
    - 定积分值 178
  - 数值方法 31
    - 优点 3
    - 定义 2
    - 直接法 3
    - 间接数值方法 3–4
    - 初始误差分析 1
    - 问题求解过程 1
  - 对象方法 333–334
  - 单变量，线性方程 5–6
  - 常微分方程 (ODEs) 13, 15, 143, 207, 247, 279
    - 后向欧拉法 217–222
    - 特征值和特征向量技术 145
    - 欧拉显式法 213–217
    - 欧拉法 208
    - 一阶微分方程 15–19
    - 积分值 208
    - 微分方程阶数 14
    - 偏微分方程 (PDE) 293
  - PFR 见平推流反应器 (PFR)
  - 皮卡德迭代法
    - 应用 241–242, 271–275
    - Python求解 243–244, 275–277
    - Simulink和MATLAB求解 242–243, 275
  - 主元 52
  - 平推流反应器 (PFR) 11
  - 多项式方程 348
  - 多孔圆柱形多孔固体催化剂 27
  - 伪动量平衡法 26
  - Python代码
    - 二分法 93
    - 布尔法则 195
    - 克拉默法则 40, 47
    - 数据类型 324
    - 行列式计算 41–42
    - 特征值和特征向量 149–150
    - 消元法 171
    - 欧拉法 253–254
    - 试位法 97
    - 不动点迭代法 112, 115–116
    - 函数 328–329
    - 高斯消元法 58
    - 高斯-雅可比法 65–66
    - 高斯-约当消元法 61–62
    - 高斯-赛德尔法 69–70
    - 图解法，求根 77–78
    - 休恩法 230–231
    - 高阶方程，求根 80–81
    - ‘if’函数 321–322
    - 不相容方程，克拉默法则 50–51
    - for循环 322–323
    - 数学函数 320
    - 2 × 2矩阵 48–49
    - 3 × 3矩阵 43
    - 中点法 225–226, 259–260
    - 模块 329
    - 穆勒法 138–139
    - 多元NR法 124–126
    - NR法 120
    - 对象方法 333–334
    - 皮卡德迭代法 243–244, 275–277
    - 编程代码编写规则 317
    - Python基础 319–321
    - 里德法 100–101
    - 龙贝格积分 200

## 索引

Python 代码（续）
-   龙格-库塔方法 235–238, 267–269
-   辛普森法则 181–182
-   Spyder 程序 318
-   字符串 324–328
-   代入法 108
-   文本与文件处理 329–332
-   梯形法则 190

Python NumPy 模块 285

二次方程根 10
-   手动求解 81
-   Python 求解 81–83, 84–86
-   Simulink 求解 81, 84

‘range’ 函数 322

矩形法则（中点法则）
-   图形化说明 191
-   MATLAB 程序 192
-   Python 求解 193

理查森外推法 196–202
-   图形化表示 197

里德斯方法
-   图形化说明 98
-   MATLAB 函数 99
-   Python 求解 100–101
-   Simulink 求解 99–100

RK4 方法 261–269

龙贝格积分 196–202
-   定积分 196
-   图形化表示 197
-   Python 求解 200
-   Simulink 求解 198–199
-   技术 200–203
-   梯形法则 196

龙贝格方法 178

龙格-库塔方法
-   Python 求解 267–269
-   Simulink 求解 263–267

龙格-库塔方法
-   图形化解释 231
-   初值常微分方程 232
-   Python 求解 235–238
-   Simulink 和 MATLAB 求解 233–235

“SciPy. Integration” 子包 183, 186

割线法
-   优点 128
-   应用 128–130
-   三次方程 130–133
-   缺点 128
-   图形化描述 127
-   MATLAB 代码 129, 132
-   数值求根 126

二阶微分方程
-   297–302, 346–348

打靶法
-   显式欧拉法 311–314
-   Python 求解 305–307
-   二阶边值问题 307–311
-   Simulink 求解 304–305
-   稳态热传递 303–304

辛普森法则
-   应用 179, 182–186
-   定积分 178
-   公式 180, 182
-   图形化表示 179
-   MATLAB 代码 183
-   Python 程序 181–182
-   二次函数 178
-   Simulink 求解 180–181

辛普森 1/3 法则 181

仿真时间 345

Simulink
-   代数约束模块 56
-   代数方程 339, 342
-   模块类别 335
-   常用模块 337
-   常系数 344
-   ‘连续’函数模块 337
-   余弦和正弦函数 351
-   一阶微分方程 342–343
-   高阶多项式方程 348
-   线性阶微分方程模型 341, 341
-   数学运算库 338
-   MATLAB 启动窗口 336
-   矩阵系数与乘法 343
-   模型窗口 339
-   多项式方程 348
-   示波器背景与颜色 347
-   二阶微分方程 346–348
-   仿真时间 345
-   联立方程 348–350
-   单一齐次多项式方程 350–351
-   ‘Sinks’ 图标 337, 338
-   求解 340, 344
-   ‘sources’ 库 338
-   起始页 336
-   未命名新文件 336
-   已用模块 340

Simulink 代数约束模块 38–39

Simulink 库浏览器 335

Simulink MATLAB 函数
-   39–40, 180–181, 185

Simulink 求解
-   布尔法则 194–195
-   克拉默法则 46–47
-   行列式计算 41
-   特征值与特征向量 147
-   消元法 168–171
-   欧拉法 250–253
-   不动点迭代法 111, 113–115
-   高斯-若尔当消元法 61
-   高斯-赛德尔法 68–69
-   图形法，求根 75–76
-   高阶方程，求根 79
-   不相容方程，克拉默法则 50
-   MATLAB 代码 41–43
-   3 × 3 矩阵 42–43
-   中点法 257–260
-   穆勒法 136–137
-   多元牛顿-拉弗森法 124
-   牛顿-拉弗森法 118–120
-   皮卡德迭代法 242–243, 275
-   里德斯法 99–100
-   龙贝格积分 198–199
-   龙格-库塔方法 233–235, 263–267
-   辛普森法则 180–181
-   代入法 106–107
-   梯形法则 189

联立方程 348–350

联立数值解
-   欧拉法 248–254
-   中点法 254–260
-   皮卡德迭代法 270–277
-   龙格-库塔法 260–269

单一齐次多项式方程
-   117–118, 350

球形多孔催化剂 20

Spyder 程序 318

字符串，Python 代码 324–328

代入法 4, 10
-   MATLAB 代码 107
-   Python 求解 108
-   Simulink 求解 106–107

文本与文件处理 329–332

托马斯算法 283

转置矩阵 35–36

梯形法则 178, 186
-   图形化解释 187
-   Python 求解 190
-   Simulink 求解 189

试错法 303

三对角矩阵系统 283

管内液体流动 24

上三角矩阵 53

## Taylor & Francis 电子书

www.taylorfrancis.com

Taylor & Francis 电子书的单一目的地，提供增强的功能和改进的用户体验，以满足我们客户的需求。

90,000+ 本获奖学术内容电子书，涵盖人文、社会科学、科学、技术、工程和医学领域，由全球编辑和作者网络撰写。

### TAYLOR & FRANCIS 电子书提供：

-   为我们的图书馆客户提供简化的体验
-   所有电子书内容的单一发现点
-   改进的书籍和章节级别内容搜索与发现

申请免费试用
support@taylorfrancis.com