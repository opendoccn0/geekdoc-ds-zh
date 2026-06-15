

# Python中的凸优化

教材*凸优化*¹中示例的Python实现

EDWIN JIANG²

2022年5月23日

¹[book-convex-2004] Boyd, S. & Vandenberghe, L., 2004. Convex optimization, Cambridge university press. Download: https://web.stanford.edu/ boyd/cvxbook/bv_cvxbook.pd

²https://www.linkedin.cn/injobs/in/edwin-jiang-1b5a8135

谨以此书献给所有在小学、初中、高中和大学教授我数学、科学和工程的老师们。

## 目录

1 无约束最小化 3

8.1 示例：$R^2$中二次问题的最小化 4

8.2 示例：$R^2$中非二次问题的最小化 6

8.3 示例：对数障碍函数$f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$的最小化，其中$m = n = 1$ 7

8.4 示例：对数障碍函数$f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$的最小化，其中$m = n = 2$ 8

8.5 示例：对数障碍函数$f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$的最小化，其中$m = 500, n = 100$ 9

8.6 示例：梯度法应用于对数障碍函数时，不同$\alpha, \beta$对收敛速度的影响 10

8.7 示例：条件数对梯度法的影响 11

8.8 示例：求解几何规划：Frobenius范数缩放 12

8.9 示例：二次范数最速下降与坐标变换之间的关系 14

8.10 示例：$R^2$中非二次问题的牛顿法 16

8.11 示例：$R^{100}$中对数障碍函数的牛顿法 18

8.12 示例：$R^{5000}$中一个示例的牛顿法实现实验 20

8.13 示例：牛顿法仿射不变性实验 21

8.14 示例：一族自协调函数的收敛速度实验 22

8.15 示例：利用对角加低秩结构的实验 24

8.16 示例：利用牛顿法中带状结构的实验 26

9 等式约束最小化 27

9.1 示例：通过不可行启动牛顿法求解等式约束解析中心 - I：可行且下界有界问题 28

9.2 示例：通过不可行启动牛顿法求解等式约束解析中心 - 2：不可行或无界问题 30

## 10 内点法

- 10.1 示例：不等式形式线性规划中的中心路径

## 图表列表

- 8.1 在二次目标函数最小化过程中 $x$ 的收敛情况
- 8.2 在非二次目标函数最小化过程中 $x$ 的收敛情况
- 8.3 在对数障碍目标函数最小化过程中 $x$ 的收敛情况，其中 m=n=1
- 8.4 在对数障碍目标函数最小化过程中 $x$ 的收敛情况，其中 m=n=2
- 8.5 在对数障碍目标函数最小化过程中 $x$ 的收敛情况，其中 m=500,n=100

## 9.10 三种方法求解等式约束解析中心问题的实验结果对比

# 前言

本书的目标是帮助读者获得凸优化理论的实践经验，方法是首先通过Python复现教材（[book-convex-2004]）中的示例和图表，然后通过调整模型参数，进一步比较凸问题及其解的特性。这些特性包括：

- 凸问题的可能变化与限制
- 收敛速率
- 最优解的唯一性
- 最优值的界限
- 问题的可行性与不可行性
- 数值实现中的挑战

读者还将学习如何在凸优化理论本身的指导下，实现并验证算法。

教材（[book-convex-2004]）已被广泛用于许多关于凸优化的公开课，包括

> Engineering Everywhere 公开课，https://see.stanford.edu/Course/EE364A

然而，许多学习凸优化课程的学习者抱怨时间不足以深入探究算法的细节。我希望本书能帮助学习者抓住凸优化理论的精髓，而无需从头编写算法进行实践和验证。鼓励读者将本书作为课程的补充材料。

本书的内容以一系列演示组织。每个演示对应教材（[book-convex-2004]）中的一个示例。仅实现了教材中的示例；教材每章末尾的练习题的实现尚未提供。然而，鼓励读者将本书中的演示代码作为基线，不仅用于实现练习题，也用于实现任何新的想法。

# 9 无约束最小化

## 9.1 演示：$R^2$ 中二次问题的最小化

在教材 [book-convex-2004] 的第 9.3.2 节中，讨论了 $R^2$ 中二次目标函数的最小化问题，

$$f(x) = \frac{1}{2}(x_1^2 + \gamma x_2^2)$$

其中 $\gamma > 0$。

教材中，作者展示了从点 $x^{(0)} = (\gamma, 1)$ 开始的收敛图。在本演示中，讨论了从任意点 $x^{(0)} = (a_0, b_0)$ 开始的收敛图。
第一步是使用精确线搜索，从点 $(a_0, b_0)$ 开始计算步长 $t$。
在梯度下降法下，下一个点是

$$x^{(1)} \leftarrow x^{(0)} - t \nabla f(x^{(0)})$$
$$= \begin{bmatrix} a_0 \\ b_0 \end{bmatrix} - t \begin{bmatrix} a_0 \\ \gamma b_0 \end{bmatrix}$$
$$= \begin{bmatrix} (1-t)a_0 \\ (1-t\gamma)b_0 \end{bmatrix}$$

在精确线搜索中，目标是找到 $t$，使得最小化

$$t_{exact} = \underset{t>0}{argmin} f(x^{(1)})$$
$$= \underset{t>0}{argmin} \left[ \frac{1}{2} \left[ (1-t)^2 a_0^2 + \gamma (1-t\gamma)^2 b_0^2 \right] \right]$$

通过对 $t$ 求导，$t_{exact}$ 的闭式解为

$$t_{exact} = \frac{a_0^2 + \gamma^2 b_0^2}{a_0^2 + \gamma^3 b_0^2}$$

知道了 $t_{exact}$，就可以计算 $x^{(1)}$。递归地，可以绘制出最小化过程中收敛点序列，如图 [8.1] 所示。

**图 9.1.** 二次目标函数最小化过程中 $x$ 的收敛情况

![](img/b015cc96619af130165835e8cb024601_11_0.png)

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可访问课程的 JupyterLab 网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.2 演示：$R^2$ 中非二次问题的最小化

在教材 [book-convex-2004] 的第 9.3.2 节中，讨论了 $R^2$ 中非二次目标函数的最小化问题，
$$f(x) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

在本演示中，使用 Python 实现了带有回溯线搜索的梯度下降法，下图展示了从点 $(-2, 2)$ 开始的收敛迭代过程。

**图 9.2.** 非二次目标函数最小化过程中 $x$ 的收敛情况

![](img/b015cc96619af130165835e8cb024601_13_0.png)

在上图中，同时实现了精确线搜索和回溯线搜索。在精确线搜索方法中，使用 `scipy.optimize.minimize`，方法为 'TNC'，来求解问题
$$t = \arg \min_{s \ge 0} f(x + s \Delta x)$$

其中上述最小化问题的起始点为 $s^{(0)} = \frac{1}{|\Delta x|}$，以避免在计算指数时出现数学溢出。

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可访问课程的 JupyterLab 网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.3 演示：对数障碍函数 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的最小化，其中 $m = n = 1$

在教材 [book-convex-2004] 的第 9.3 节（梯度下降法）中，作者讨论了形如 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的问题，其中 m=500，n=100。

然而，由于高维性，很难可视化函数 $f(x)$ 的特性。在本演示中，讨论了 m=1，n=1 的特殊场景，并提供了 $f(x)$ 特性的可视化。

最小化的目标函数为 $f(x), x \in R$，即 $f(x) = cx - \log(b - ax)$。令 $\Delta f(x) = 0$，可得

$$c = -\frac{a}{b - ax}$$

如果要使 $f(x)$ 在 $x_p = 0$ 处达到最小值，则可以选择 $c = -\frac{a}{b}$。

在本演示中，$c = -1, a = 1, b = 1$。

此外，模拟了回溯线搜索方法中 $t$（记为 $t_0$）的两种初始化：$t_0 = 1$ 和 $t_0 = 10$。

图 [8.3] 是 m=n=1 时的实验结果。

**图 9.3.** 对数障碍目标函数最小化过程中 $x$ 的收敛情况，其中 m=n=1

![](img/b015cc96619af130165835e8cb024601_14_0.png)

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可访问课程的 JupyterLab 网页：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)

## 9.4 演示：对数障碍函数 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的最小化，其中 $m = n = 2$

在教材 [book-convex-2004] 的第 9.3 节（梯度下降法）中，作者讨论了形如 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的问题，其中 m=500，n=100。

然而，由于高维性，很难可视化函数 $f(x)$ 的特性。在本演示中，讨论了 m=2，n=2 的特殊场景，并提供了 $f(x)$ 特性的可视化。

最小化的目标函数为 $f(x), x \in R^2$，即 $f(x) = c^T x - \sum_{i=1}^2 \log(b_i - a_i^T x)$。令 $\Delta f(x) = 0$，可得

$$c = -\frac{a_1}{b_1 - a_1^T x_p} - \frac{a_2}{b_2 - a_2^T x_p}$$

即 $c$ 是 $a_1$ 和 $a_2$ 的线性组合，系数 $\lambda_1, \lambda_2$ 不为零，或者

$$Ax_p = b - \begin{bmatrix} \frac{1}{\lambda_1} \\ \frac{1}{\lambda_2} \end{bmatrix}$$

如果要使 $f(x)$ 在 $x_p = \bar{0}$ 处达到最小值，则可以选择 $b = \begin{bmatrix} \frac{1}{\lambda_1} \\ \frac{1}{\lambda_2} \end{bmatrix}$，并且 $A$ 应选择为 $rank(A) = 2$。

在本实验中，$A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$，$c = \begin{bmatrix} -3 \\ -5 \end{bmatrix}$，$b = \begin{bmatrix} 1 \\ 0.5 \end{bmatrix}$。

此外，模拟了回溯线搜索方法中 $t$（记为 $t_0$）的两种初始化：$t_0 = 1$ 和 $t_0 = 100$。

图 [8.4] 是 m=n=2 时的实验结果。

**图 9.4.** 对数障碍目标函数最小化过程中 $x$ 的收敛情况，其中 m=n=2

![](img/b015cc96619af130165835e8cb024601_15_0.png)

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可访问课程的 JupyterLab 网页：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)。

## 9.5 示例：对数障碍函数的最小化，$f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x), m=500, n=100$

在教科书 [book-convex-2004] 的第 9.3 节“梯度下降法”中，作者讨论了一个形如
$$min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$
的问题，其中 m=500，n=100，$x \in R^n$。

在此示例中，为了使最小化问题在 $x_p = 0$ 处取得最小值，即 $\Delta f(x_p = 0) = 0$，参数 $c, A, b$ 按以下步骤选取：

- $A = [a_{i,j}]$，其中 $a_{i,j} \in (0, 1)$ 随机选取，且 $rank(A) = n$
- 选取 $\lambda = [\lambda_i]_{i=1,...,m}$，其中 $\lambda_i \in (0, 1)$ 随机选取
- 令 $c = -A^T \lambda$
- 令 $b = \frac{1}{\lambda}$

那么，$f(x)$ 的最小值在 $x_p = 0$ 处取得，最小值为
$$p^* = f(x_p) = -\sum \log b_i$$

在回溯线搜索法中，模拟了 $t_0$ 的两种初始化情况，$t_0 = 1, 100$。在精确线搜索中，不幸的是，对于
$$t = \underset{s \ge 0}{argmin} f(x + s\Delta x)$$
的解没有解析形式，因此使用 `scipy.optimize.minimize` 进行数值计算，其约束条件为
$$0 < s < s_{upper} = \underset{s>0}{max} \{s | x + s\Delta x \in \mathcal{D}_f \}$$

在 `scipy.optimize.minimize` 中，模拟了两种方法：'TNC' 和 'Powell'，数值容差为 1e-12。
图 [8.5] 是模拟结果。

**图 9.5.** 在对数障碍目标函数上最小化过程中 $x$ 的收敛情况，m=500，n=100

![](img/b015cc96619af130165835e8cb024601_16_0.png)

更多关于在 Jupiter notebook 中进行实践的示例设置细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.6 示例：应用于对数障碍函数的梯度法中，不同 $lpha, eta$ 对收敛速度的影响

在教科书 [book-convex-2004] 的第 9.3 节“梯度下降法”中，作者讨论了梯度法对于形如
$$\min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$
的问题的收敛性，其中 m=500，n=100，$x \in R^n$。

在此示例中，通过检查不同参数 $\alpha, \beta$ 值下的回溯线搜索，确定了获得 $f(x) - p^* < 1e-5$ 所需的迭代次数。回溯线搜索算法重述如下：

```
算法 1 回溯线搜索

给定 $f$ 在 $x \in \mathcal{D}om f$ 处的下降方向 $\Delta x$，$\alpha \in (0, 0.5)$，$\beta \in (0, 1)$。
$t \leftarrow 1$
while $f(x + t\Delta x) > f(x) + \alpha t \nabla f(x)^T \Delta x$, $t \leftarrow \beta t$
```

图 [8.6] 是当 m=500，n=100 时，不同 $\alpha, \beta$ 下的实验结果。

**图 9.6.** 在对数障碍目标函数上最小化过程中 $x$ 的收敛情况，m=500，n=100，不同 $\alpha, \beta$

![](img/b015cc96619af130165835e8cb024601_17_0.png)

更多关于在 Jupiter notebook 中进行实践的示例设置细节，可从课程的 JupyterLab 网页访问：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.7 示例：条件数对梯度法的影响

在教科书 [book-convex-2004] 的第 9.3 节“梯度法与条件数”中，作者阐述了 $\nabla^2 f(x)$ 的条件数对梯度法收敛速度的重要性。

在此示例中，最小化问题是

$$\min F(x) = c^T \Gamma x - \sum_{i=1}^m \log(b_i - a_i^T \Gamma x)$$

其中

$$\Gamma = \mathbf{diag}(1, \gamma^{1/n}, \gamma^{2/n}, ..., \gamma^{(n-1)/n})$$

m=500，n=100，$x \in R^n$，且 $\nabla^2 F(x) = \Gamma^T [\nabla^2 f(x)] \Gamma$。

可以证明，如果 $\gamma > 1$：

$$m\mathcal{I} \preceq \nabla^2 f(x) \preceq M\mathcal{I} \implies m\mathcal{I} \preceq \nabla^2 F(x) \preceq M\gamma^{2(n-1)/n}\mathcal{I} \quad (9.1)$$

如果 $\gamma < 1$：

$$m\mathcal{I} \preceq \nabla^2 f(x) \preceq M\mathcal{I} \implies m\gamma^{2(n-1)/n}\mathcal{I} \preceq \nabla^2 F(x) \preceq M\mathcal{I} \quad (9.2)$$

即 $\nabla^2 F(x)$ 的条件数的上界为

$$\kappa(\nabla^2 F(x)) \leq \frac{M}{m} (\max\{\gamma, 1/\gamma\})^{2(n-1)/n}$$

理论上，在最优点（即 $x^* = 0$）处的 $\nabla^2 F(x)$ 为

$$\nabla^2 F(x^*) = \Gamma A^T (diag\{b^2\}) A \Gamma$$

其条件数可通过 `numpy.linalg.cond` 函数计算。

图 [8.7] 是实验结果，显示了不同 $\gamma$ 值下的条件数，以及在使用回溯线搜索的梯度法中达到 $f(x) - f(x^*) < 1e-5$ 的平均迭代次数。

**图 9.7.** 在对数障碍目标函数上最小化过程中 $x$ 的收敛情况，m=500，n=100，不同 $\alpha, \beta$

![](img/b015cc96619af130165835e8cb024601_18_0.png)

更多关于在 Jupiter notebook 中进行实践的示例设置细节，可从课程的 JupyterLab 网页访问：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)。

## 9.8 示例：求解几何规划：Frobenius 范数缩放

在教科书 [book-convex-2004] 的第 9.4 节“最速下降法”示例 9.2 中，使用 $l_1$ 范数的最速下降法求解了一个 *Frobenius 范数缩放* 的例子。这里是一个验证该解的示例。

凸形式的几何规划为

$$minimize \quad f(x) \quad = \quad \log \left( \sum_{i,j=1}^{n} M_{i,j}^2 e^{x_i - x_j} \right)$$

$l_1$-最速下降算法（也称为 *坐标下降法*）的优点在于，可以使用简单的解析公式进行精确线搜索。

在此示例中，系数矩阵 $M$ 是随机生成的。如果 $n=2$，那么 $f(x)$ 的最小值在满足 $\nabla f(x) = 0$ 的一条直线上取得，即

$$\{x = (x_1, x_2) | x_2 = x_1 - \log(M_{2,1}/M_{1,2})\}$$

图 [8.8] 是 $n=2$ 时的实验结果，起始点为 $x_o = (-5, -5)$。

**图 9.8.** 在 *Frobenius 范数缩放* 问题上最小化过程中 $x$ 的收敛情况，n=2

![](img/b015cc96619af130165835e8cb024601_19_0.png)

图 [8.9] 是 $n=10, 20, 30, 40, 50$ 时的实验结果，每个都从 $x_o=0$ 开始，当梯度的范数小于 $\epsilon=1e-5$ 时，坐标下降算法退出。

**图 9.9.** 在 *Frobenius 范数缩放* 问题上最小化过程中的收敛情况，不同 n

![](img/b015cc96619af130165835e8cb024601_19_1.png)

更多关于在 Jupiter notebook 中进行实践的示例设置细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.9 示例：二次范数最速下降与坐标变换之间的关系

在教科书 [book-convex-2004] 的第 9.4 节“最速下降法”中，回顾了非二次范数最速下降与坐标变换之间的关系。在此示例中，设计了一些实验来可视化这种关系。
在此示例中，最小化问题是 $R^2$ 中的一个非二次问题，

$$f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

通过令 $\nabla f(x_1, x_2) = 0$，最小值在 $x^* = (0.5 \log(0.5), 0)$ 处取得。
在此示例中，定义了三个二次范数

$$P_0 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, P_1 = \begin{bmatrix} 0.5 & 0 \\ 0 & 2 \end{bmatrix}, P_2 = \begin{bmatrix} 2 & 0 \\ 0 & 0.5 \end{bmatrix}$$

（与教科书中的不同，目的是为了标准化）
图 [8.10] 是不同二次范数下最速下降法的实验结果，与相关坐标变换下的梯度下降法进行了比较。

**图 9.10.** 不同二次范数下的最速下降（上）与坐标变换（下）的比较

![](img/b015cc96619af130165835e8cb024601_21_0.png)

图 [8.11] 是范数为 $\| \cdot \|_P$ 的最速下降法的收敛速度实验结果。

## 9.10 示例：$R^2$ 中非二次问题的牛顿法

在教科书 [book-convex-2004] 的第 9.5 节“牛顿法”中，讨论了以下 $R^2$ 中的最小化问题。在本示例中，我们用 Python 实现了一个实验，以进一步可视化牛顿法的二次收敛性。

$$\min f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

图 [8.12] 是展示牛顿迭代过程的实验结果。

**图 9.12.** 牛顿法中 $x$ 的收敛过程

![](img/b015cc96619af130165835e8cb024601_23_0.png)

在图中，还绘制了椭球体 $\{x^{(k)} + x | x^T \nabla^2 f(x) x = 1\}$，以可视化这些椭球体如何很好地近似次水平集的形状。这些椭球体首先在极坐标系中绘制，然后进行相应的旋转。

图 [8.13] 是展示误差与迭代次数关系的实验结果。

**图 9.13.** 牛顿法中函数值的收敛过程

![](img/b015cc96619af130165835e8cb024601_24_0.png)

更多关于在 Jupiter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.11 示例：$R^{100}$ 中对数障碍函数的牛顿法

在教科书 [book-convex-2004] 的第 9.5 节“牛顿法”中，讨论了以下 $R^{100}$ 中的最小化问题。在本示例中，我们用 Python 实现了一个实验，以进一步可视化回溯线搜索与精确线搜索之间牛顿法的二次收敛性，以及参数 $(\alpha, \beta)$ 对牛顿法性能的影响。

$$\min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其中，$m = 500, n = 100$。$f(x)$ 的梯度和海森矩阵为

$$\nabla f(x) = c + A^T(1/(b - Ax))$$
$$\nabla^2 f(x) = A^T diag(1/(b - Ax)^2)A$$

在实验中的精确线搜索中，不幸的是，对于

$$t = \underset{s \ge 0}{argmin} f(x + s\Delta x)$$

的解没有解析形式，因此使用 scipy.optimize.minimize 进行数值计算，其边界为

$$0 < s < s_{upper} = \underset{s>0}{max} \{s | x + s\Delta x \in \mathcal{D}_f\}$$

在 scipy.optimize.minimize 中，模拟了 'Powell' 方法，数值容差为 1e-12。图 [8.14] 是在牛顿法中比较回溯线搜索与精确线搜索的实验结果。

**图 9.14.** 牛顿法中函数值的收敛过程及步长 $t$

![](img/b015cc96619af130165835e8cb024601_25_0.png)

图 [8.15] 是展示回溯线搜索中不同 $\alpha, \beta$ 对应的牛顿迭代次数的实验结果。

**图 9.15.** 实验结果

![](img/b015cc96619af130165835e8cb024601_25_1.png)

更多关于在 Jupiter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.12 示例：$R^{5000}$ 中一个例子的牛顿法实现实验

在教科书 [book-convex-2004] 的第 9.5 节“牛顿法”中，讨论了一个 $R^{10000}$ 中的挑战性实验。在本示例中，类似的最小化问题是

$$\min f(x) = -\sum_{i=1}^n \log(1 - x_i^2) - \sum_{i=1}^m \log(b_i - a_i^T x)$$

梯度和海森矩阵为

$$\nabla f(x) = \left[ \frac{2x}{1 - x^2} \right] + A^T \frac{1}{(b - Ax)}$$

$$\nabla^2 f(x) = \mathbf{diag}\left(\left[ \frac{2}{1 - x^2} + \frac{4x^2}{(1 - x^2)^2} \right]\right) + A^T \mathbf{diag}\left(\left[ \frac{1}{(b - Ax)^2} \right]\right) A$$

生成 $A, b$ 的步骤如下，以使最小化问题可达到（即 $\nabla f(x) = 0$）

-   随机生成 $A = [a_{i,j}] \in R^{m \times n}$，其中 $a_{i,j} \in (0, 1)$
-   随机生成 $\lambda \in (0, \gamma)^m$，其中 $\gamma$ 是一个启发式的范围限制（例如，实验中 $\gamma = 0.1$）
-   生成 $\beta = A^T \lambda$
-   令 $x = \frac{1 - \sqrt{(1 + \beta^2)}}{\beta}$，此时 $0 < x < 1$
-   令 $b = \frac{1}{\lambda} + Ax$

在牛顿法中，起始点 $x_0$ 被设置为 $-1 + \epsilon$，其中 $\epsilon$ 是边距。

在回溯线搜索中，$\alpha = 0.01$, $\beta = 0.5$。

图 [8.16] 是 $n = 5000$, $m = 50000$ 时的实验结果。

**图 9.16. 实验结果**

![](img/b015cc96619af130165835e8cb024601_27_0.png)

更多关于在 Jupiter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.13 示例：牛顿法仿射不变性实验

在教科书 [book-convex-2004] 的第 9.5 节“牛顿法”中，讨论了牛顿法的仿射不变性。作为一个例子，研究了一族由参数 $\gamma$ 索引的问题。在本示例中，我们用 Python 实现了一个实验来演示牛顿法的这种仿射不变性。
最小化问题是

$$\bar{f}(\bar{x}) = c^T T\bar{x} - \sum_{i=1}^m \log(b_i - a_i^T T\bar{x})$$

其中，$x \in R^n, n = 100, m = 500$。

$$T = \text{diag}((1, \gamma^{1/n}, \gamma^{2/n}, ..., \gamma^{(n-1)/n})) + E_{\delta}$$

其中 $E_{\delta}$ 是一个系数 $e_{i,j}$ 随机的矩阵，且 $e_{i,j} \in (0, \delta)$。$E_{\delta}$ 被视为噪声。
在牛顿法的实现中，$\bar{f}(\bar{x})$ 的梯度和海森矩阵为

$$\nabla \bar{f}(\bar{x}) = T^T \left( c + A^T \left( \frac{1}{b - AT\bar{x}} \right) \right)$$
$$\nabla^2 \bar{f}(\bar{x}) = T^T A^T \left( \frac{1}{b - AT\bar{x}} \right) AT$$

在实验中，$\gamma = 10^{-2:0.5:2}$。使用回溯线搜索，$\alpha = 0.01, \beta = 0.5$。
图 [8.17] 是实验结果。牛顿法的仿射不变性被清晰地可视化。

**图 9.17. 实验结果**

![](img/b015cc96619af130165835e8cb024601_28_0.png)

更多关于在 Jupiter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.14 示例：一族自协调函数收敛速率的实验

在教科书 [book-convex-2004] 的第 9.6 节“自协调”中，讨论了自协调函数的牛顿法分析。牛顿迭代次数的上界为，

$$\frac{20 - 8\alpha}{\alpha\beta(1 - 2\alpha)^2}(f(x^{(0)}) - p^*) + \log_2 \log_2(1/\epsilon)$$

取容差 $\epsilon = 1e - 10$, $\alpha = 0.1$, $\beta = 0.8$，上界为

$$375(f(x^{(0)}) - p^*) + 6 \quad (9.3)$$

在教科书中，设计了一个实验来比较上述上界与最小化一族自协调函数所需的实际迭代次数。

$$f(x) = -\sum_{i=1}^m \log(b_i - a_i^T x)$$

在本示例中，重复该实验以进一步可视化结论。
在实验中，$A$ 的系数从均值为零、方差为 1 的独立正态分布中生成。为了使最小化问题始终可行，$b$ 的生成遵循 $b = \xi + Ax'$，其中，$\xi \in (0, 1)^m$, $x' \in (-1, 1)^n$，即 $x' \in \mathcal{D}_f$。然而，最小化问题可能不是下有界的。那些无界问题对应的 $(A, b)$ 对将被丢弃。
在牛顿法中，起始点取为 $x^{(0)} = x^* + sv$，其中 $v \in (0, 1)^n$ 且 $\|v\|_2 = 1$。$s \in (0, S)$ 随机选取，其中 $S = \max\{s|x^* + sv \in \mathcal{D}_f\}$。
在实验中，总共随机生成 $N$ 对 $(A, b)$，每对作为一个问题实例。在每个问题中，随机选择 $K$ 个不同的 $s$ 值作为牛顿法的不同起始点。
图 [8.18] 是实验结果。显然，来自公式 [8.3] 的上界过于保守。

**图 9.18. 实验结果**

![](img/b015cc96619af130165835e8cb024601_29_0.png)

更多关于在Jupyter Notebook中设置演示以供练习的详情，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.15 演示：利用对角加低秩结构的实验

在教材[book-convex-2004]的第9.7节中，实现牛顿法时，提出利用海森矩阵的结构来加速从正规方程计算牛顿步，即 $H\Delta x_{nt} = -g$。

其中一种结构类型是*对角加低秩*，即海森矩阵 $H$ 可以表示为一个对角矩阵加上一个秩为 $p$ 的矩阵，这通常出现在以下形式的目标函数中：

$$f(x) = \sum_{i=1}^{n} \psi_i(x_i) + \psi_0(Ax + b)$$

其中，$A \in R^{p \times n}$，$\psi_i, ..., \psi_n : R \rightarrow R$，且 $\psi_0 : R^p \rightarrow R$。通过利用这种结构，牛顿步的解可以通过以下步骤计算：

- 令 $D = \text{diag}(\psi_1''(x_1), ..., \psi_n''(x_n))$
- 令 $H_0 = \nabla^2 \psi_0(Ax + b)$
- 令 $H_0 = L_0 L_0^T$ 为 $H_0$ 的Cholesky分解
- 通过求解 $p$ 个线性方程组来计算 $w$：$(I + L_0^T A D^{-1} A^T L_0)w = -L_0^T A D^{-1} g$
- 计算 $\Delta x_{nt} = -D^{-1}(A^T L_0 w + g)$

计算 $\Delta x_{nt}$ 的总成本主要由 $2p^2n$ 决定，当 $p \ll n$ 时，这远小于不利用结构直接求解正规方程所需的 $(1/3)n^3$。

在本实验中，令

$$\psi_0 = (1/2)(Ax + b)^T P(Ax + b), \psi_i = e^{-(c_i x_i + d_i)}, i = 1, ..., n,$$

相应地，

$$g = [..., -c_i e^{-(c_i x_i + d_i)}, ...]^T + A^T P(Ax + b), \quad H_0 = P,$$
$$D = \text{diag}(..., c_i^2 e^{-(c_i x_i + d_i)}, ...), \quad H = D + A^T H_0 A$$

为使问题可行且有下界，参数 $A, b, c, d$ 按以下步骤选择，以满足在 $x^* = 0$ 处 $\nabla f(x^*) = 0$：

- 令 $A = [a_{i,j}], b = [b_i], c = [c_j]$，其中 $a_{i,j}, b_i, c_j \in (0, 1)$ 随机选取
- 令 $P$ 为正定矩阵
- 令 $d = -\log(\frac{A^T P b}{c})$

图[8.19]是当 $n = 1000$，且 $p = 2^k, k = 1, 2, ...$ 时的实验结果。它展示并比较了使用牛顿法求解最小化问题的平均计算时间。

**图 9.19.** 实验结果

![](img/b015cc96619af130165835e8cb024601_31_0.png)

更多关于在Jupyter Notebook中设置演示以供练习的详情，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 9.16 演示：利用牛顿法中带状结构的实验

在教材[book-convex-2004]的第9.7节中，实现牛顿法时，提出利用海森矩阵的结构来加速从正规方程计算牛顿步，即 $H\Delta x_{nt} = -g$。

其中一种结构类型是*带状结构*，即目标函数 $f$ 具有部分可分离形式：
$$f(x) = \psi_1(x_1, ..., x_{k+1}) + \psi_2(x_2, ..., x_{k+2}) + ... + \psi_{n-k}(x_{n-k}, ..., x_n)$$

海森矩阵带状结构条件为，
$$H_{i,j} = \nabla^2 f(x)_{i,j} = \frac{\partial^2 f(x)}{\partial x_i \partial x_j} = 0 \quad \text{当} \quad |i - j| > k$$

对于带状结构，可以使用带状Cholesky分解以及带状前代和回代，因此正规方程可以在大约 $4nk^2$ 次浮点运算内求解，而如果不利用结构，则需要 $(2/3)n^3$ 次浮点运算。

在 *scipy* 中，提供了诸如 `cholesky_banded` 和 `cho_solve_banded` 等函数，用于对带状矩阵进行Cholesky分解，并在给定带状厄米矩阵 $A$ 的Cholesky分解后求解线性方程组 $Ax = b$。

在第一个实验中，令 $\psi_i(x_i, ..., x_{i+k}) = \frac{1}{2} \begin{bmatrix} x_i \ ... \ x_{i+k} \end{bmatrix}^T P_i \begin{bmatrix} x_i \ ... \ x_{i+k} \end{bmatrix}$，其中 $P_i \in S_+^n, i = 1, ..., n - k$

在第二个实验中，令 $\psi_i(x_i, ..., x_{i+k}) = exp\left\{\frac{1}{2}(|A_i x_{(i,...,i+k)} + b_i|^2)\right\}$。然而，为使最小化问题在 $x^*$ 处可行，$b_i$ 被选择为 $b_i = A_i x^*_{(i,...,i+k)}$。

图[8.20]是比较在不同 $k$ 值下求解牛顿法所用平均耗时的实验结果。令人惊讶的是，在第一个实验中，利用带状结构的收益是显著的，而在第二个实验中，收益并不明显。

![](img/b015cc96619af130165835e8cb024601_33_0.png)

更多关于在Jupyter Notebook中设置演示以供练习的详情，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

# 10 等式约束最小化

## 10.1 演示：通过不可行启动牛顿法求解等式约束解析中心 - I：可行且有下界的问题

在教材[book-convex-2004]的第10.3节中，使用不可行启动牛顿法求解等式约束解析中心问题，

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^{n} \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$ (10.1)

其中 $A \in R^{m \times n}$，隐含约束 $x \succ 0$。

然而，上述等式约束解析中心问题可能是无界的，也可能不可行。例如，在图[9.1]中，提供了当 $n = 2, m = 1$ 时具有不同等式约束的两个问题实例，其中一个实例有下界，而另一个是无界的。

**图 10.1.** 等式约束解析中心问题的两个实例，一个有下界，另一个无界

![](img/b015cc96619af130165835e8cb024601_35_0.png)

在演示中，为使问题可行且有下界，按以下步骤生成 $A$ 和 $b$，以满足最优性条件：$\exists x^*$ 和 $\nu^*$

$$\begin{bmatrix} \frac{1}{x^*} \\ Ax^* \\ x^* \end{bmatrix} = \begin{bmatrix} A^T \nu^* \\ b \\ 0 \end{bmatrix}$$ (10.2)

1. 随机生成 $A \in U(0, 1)^{p \times n}$
2. 随机生成 $\nu \in U(0, 1)^m$
3. 令 $x_* = \frac{1}{A^T \nu}$
4. 令 $b = Ax^*$

在实验中，$m = 500, n = 1000$，初始原始点和对偶点为 $x^{(0)} = \mathbf{1}$ 和 $\nu = \mathbf{0}$。KKT方程为

$$\begin{bmatrix} \nabla^2 f(x) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \nu_{pv} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$$

其中 $r_{dual} = \nabla f(x) + A^T x, r_{pri} = Ax - b$

在*不可行启动牛顿法*中，牛顿迭代仅在以下条件满足时退出：

$\| r_{pri} \| \leq \zeta = 10^{-12}$ **且** $\| r_{dual} \| \leq \epsilon = 10^{-12}$

图[9.2]是实验结果，显示了原始和对偶残差（左）以及步长（右）随迭代次数的变化。

**图 10.2.** 实验结果 - 不可行启动牛顿法在等式约束解析中心问题上的进展，$m = 500, n = 1000$，左：$\| r_{pri} \|_2$（实线），和 $\| r_{dual} \|_2$（虚线）；右：步长与迭代次数

![](img/b015cc96619af130165835e8cb024601_36_0.png)

更多关于在Jupyter Notebook中设置演示以供练习的详情，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.2 演示：通过不可行启动牛顿法求解等式约束解析中心 - 2：不可行或无界问题

在教材[book-convex-2004]的第10.3节中，使用不可行启动牛顿法求解等式约束解析中心问题，

$$\begin{aligned} \text{最小化} \quad & f(x) = -\sum_{i=1}^n \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

其中 $A \in R^{m \times n}$，隐含约束 $x \succ 0$。

根据 $A, b$ 的不同，问题可能是不可行的或无界的。本演示旨在回顾不可行启动牛顿法在不可行或无界问题上的行为。

当 $\text{dom} f = \{x | x \succ 0\}$ 与 $\{x | Ax = b\}$ 不相交时，问题是不可行的。根据**择一定理：**

问题：

$$\{x | Ax = b, x \succeq 0\}$$

是不可行的，当且仅当其择一问题：

$$\{\nu | \nu^T b < 0, A^T \nu \succeq 0\}$$

是可行的。因此，可以随机生成 $(A, b, \nu)$，直到它们在择一问题中可行。

为使问题无下界，可以按以下方式生成 $A, b$：

1. 随机选择 $a_0 \in R_{++}^n$
2. 从 $a_0$ 的零空间 $\mathcal{N}(a_0)$ 中选择 $m$ 个基 $a_1, a_2, ..., a_m$，并令 $A = \begin{bmatrix} a_1^T \\ a_2^T \\ \dots \\ a_m^T \end{bmatrix}$。这样，$Aa_0 = 0$
3. 随机选择 $x_o \in R_{++}^n$，并令 $b = Ax_o$

这样，$\{x | Ax = b\} \supset \{x_o + \beta a_0, \beta \in R_{++}\}$。当 $\beta \to \infty$ 时，$f(x)$ 无下界。

图[9.3]是问题不可行（上）和问题无下界（下）时的模拟结果。

在上图中，当问题不可行时，原始和对偶残差均未收敛。

在下图中，当问题无下界时，原始和对偶残差正在收敛，然而，在若干次迭代后，牛顿法崩溃了，因为该问题中KKT矩阵的条件数变得如此之大，以至于KKT矩阵的数值求逆变得不可能。

## 10.3 演示：通过不可行启动牛顿法求解凸凹博弈

在教材 [book-convex-2004] 的第 10.3 节中，使用了不可行启动牛顿法来求解凸凹博弈。以定义在 $u \in R^n, v \in R^m$ 上的凸凹博弈为例，其支付函数为：

$$f(u, v) = u^T Av + b^T u + c^T v - \log(1 - u^T u) + \log(1 - v^T v)$$

第一个玩家 $u$ 希望通过以下方式最小化支付：

$$\inf_u \sup_v f(u, v)$$

第二个玩家 $v$ 希望通过以下方式最大化支付：

$$\sup_v \inf_u f(u, v)$$

$(u^*, v^*)$ 是该博弈的解，或称为博弈的**鞍点**，如果对于所有 $u, v$，满足：

$$f(u^*, v) \leq f(u^*, v^*) \leq f(u, v^*)$$

即 $(u^*, v^*)$ 的特征为：

$$\nabla f(u^*, v^*) = 0$$

使用不可行启动牛顿法时，残差为：

$$r(u, v) = \nabla f(u, v) = \begin{bmatrix} \nabla_u f(u, v) \\ \nabla_v f(u, v) \end{bmatrix} = \begin{bmatrix} Av + b + \frac{2u}{1-u^T u} \\ A^T u + c - \frac{2v}{1-v^T v} \end{bmatrix}$$

海森矩阵为：

$$\nabla^2 f(u, v) = \begin{bmatrix} \nabla_{uu} f(u, v) & \nabla_{uv} f(u, v) \\ \nabla_{vu} f(u, v) & \nabla_{vv} f(u, v) \end{bmatrix} = \begin{bmatrix} \frac{2I}{1-u^T u} + \frac{4uu^T}{1-u^T u} & A \\ A^T & \frac{-2I}{1-v^T v} - \frac{4vv^T}{1-v^T v} \end{bmatrix}$$

因此，牛顿步长计算如下：

$$\begin{bmatrix} \Delta u \\ \Delta v \end{bmatrix} = - \left[ \nabla^2 f(u, v) \right]^{-1} r(u, v)$$

图 10.4 是实验结果：（上图）对于 $n = 1, m = 1$ 的情况，展示了 $(u, v)$ 收敛到鞍点的过程；（下图）对于 $n = 1000, m = 1000$ 的情况，展示了迭代过程中 $f(u, v)$ 和残差的收敛情况。

## 图 10.4. 实验结果

![](img/b015cc96619af130165835e8cb024601_38_0.png)

![](img/b015cc96619af130165835e8cb024601_38_1.png)

![](img/b015cc96619af130165835e8cb024601_38_2.png)

![](img/b015cc96619af130165835e8cb024601_38_3.png)

(a) 对于 $n = 1, m = 1$，展示了 $(u, v)$ 收敛到鞍点的过程

![](img/b015cc96619af130165835e8cb024601_40_0.png)

(b) 对于 $n = 1000, m = 1000$ 的情况，展示了迭代过程中 $f(u, v)$ 和残差的收敛情况

![](img/b015cc96619af130165835e8cb024601_40_1.png)

更多关于在 Jupyter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.4 演示：通过块消元法求解 KKT 系统

在教材 [book-convex-2004] 的第 10.4 节中，讨论了通过块消元法求解 KKT 系统。

KKT 系统为：

$$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} v \\ w \end{bmatrix} = - \begin{bmatrix} g \\ h \end{bmatrix}$$

其中 $H \in S_+^n$，$A \in R^{p \times n}$，且 $rank(A) = p < n$。

直接求解完整的 KKT 系统而不利用 KKT 矩阵的任何结构，需要 $(1/3)(p + n)^3$ 的计算成本。然而，如果 $H \succ 0$ 且 $H^{-1}$ 可以轻松获得，则可以应用块消元算法（算法 2）。

> **算法 2** 通过块消元法求解 KKT 系统
>
> 给定一个 $H \succ 0$ 的 KKT 系统
> 1) 令 $Q = H^{-1}A^T$ 且 $l = H^{-1}g$
> 2) 令 Schur 补 $S = -AQ$
> 3) 令 $w = S^{-1}(Al - h)$
> 4) 令 $v = H^{-1}(-A^Tw - g)$

如果目标函数是可分离的，那么 $H$ 是对角矩阵，使用块消元法的总成本约为 $(1/3)p^3 + p^2n$，这比直接求解 KKT 系统的成本小得多。

在本演示中，考虑以下等式约束的解析中心问题：

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^n \log x_i \\ \text{约束于} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n$，$A \in R^{p \times n}$，$n = 1000$。

海森矩阵为：

$$H = \text{diag}(x_1^{-2}, ..., x_n^{-2})$$

那么 $H^{-1} = \text{diag}(x_1^2, ..., x_n^2)$，这也是一个对角矩阵。

图 10.5 是实验结果，比较了使用通用方法或块消元算法的耗时。它比较了在不同问题维度（即 $m$，但 $p = 1000$ 相同）下，使用直接矩阵求逆或块消元法求解原始-对偶牛顿步长的耗时。

**图 10.5.** 实验结果 - 比较使用通用方法和块消元算法的耗时

![](img/b015cc96619af130165835e8cb024601_41_0.png)

更多关于在 Jupyter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.5 演示：求解满足等式约束的最小长度分段线性曲线

在教材 [book-convex-2004] 的第 10.4 节中，讨论了寻找满足等式约束的最小长度分段线性曲线：

$$\begin{aligned} \text{最小化} \quad & f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2} \\ \text{约束于} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。实际上，该问题等价于在 $R^2$ 中寻找满足等式约束 $Ax = b$ 的、具有节点 $(0,0), (1, x_1), ..., (n, x_n)$ 的最小长度曲线。梯度 $\nabla f(x)$ 和海森矩阵 $\nabla^2 f(x) = [H_{i,j}]$ 为：

$$\nabla f(x) = \begin{bmatrix} \alpha_1 - \alpha_2 \\ \vdots \\ \alpha_{n-1} - \alpha_n \\ \alpha_n \end{bmatrix} \quad \text{其中} \quad \alpha_i = (1 + (x_i - x_{i-1})^2)^{-1/2}(x_i - x_{i-1}), x_0 = 0$$

注意 $\alpha_i$ 的符号与 $x_i - x_{i-1}$ 相同。

$$\begin{aligned} H_{i,i-1} &= -(1 + (x_i - x_{i-1})^2)^{1/2} \\ H_{i,i} &= (1 + (x_i - x_{i-1})^2)^{1/2} + (1 + (x_i - x_{i+1})^2)^{1/2} \\ H_{i,i+1} &= -(1 + (x_i - x_{i+1})^2)^{1/2} \end{aligned}$$

在演示中，为使问题可行，问题参数 $A, b$ 按以下方式构造：

- 随机令 $A = [a_{i,j}] \in \mathcal{U}(0, 1)^{m \times n}$
- 随机令 $\nu \in -\mathcal{U}(0, 1)^m$
- 令 $\beta = \gamma \frac{-A\nu}{|A\nu|_1}$，其中 $0 < \gamma < 1$（例如 $\gamma = 0.9$），使得 $|\beta|_1 = \gamma < 1$
- 令 $\alpha_i = \sum_{k=i}^n \beta_k, i = 1, ..., n$，使得 $\alpha_i - \alpha_{i+1} = \beta_i$，且 $\nabla f(x) = \beta = -A\nu^*$，其中 $\nu^* = (\frac{\gamma}{|A\nu|_1})\nu$
- 求解包含 $n$ 个方程的线性系统：$x_i^* - x_{i-1}^* = \Delta_i = sgn(\alpha_i)\sqrt{\frac{\alpha_i^2}{1 - \alpha_i^2}}, i = 1, 2, ..., n, x_0 = 0$
- 令 $b = Ax^*$

那么 $\nu^*, x^*$ 是最优性条件 $Ax = b, \nabla f(x) + A\nu = 0$ 的对偶和原始最优解。

在 $n = 1000, m = 4$ 的实验中，通过使用不可行启动牛顿法来简化初始化，实现了带等式约束的牛顿法。作为比较，也实现了不可行启动牛顿法。

图 10.6 是仿真结果。令人惊讶的是，不可行启动牛顿法在大约 5 次迭代后会因为 KKT 矩阵的奇异性而崩溃。相比之下，使用不可行启动牛顿法进行初始化的带等式约束牛顿法如预期般收敛。据推测，在从 $x$ 出发、以牛顿步长 $x_{nt}$ 进行回溯线搜索以确定 $t$ 时，所得的 $t$ 有时会导致 $f(x + tx_{nt})$ 急剧增加，以及 KKT 矩阵的病态。然而，带等式约束牛顿法中的回溯线搜索要稳健得多，并且当 $rank(A) = m$ 时，它不会导致 KKT 矩阵奇异。

**图 10.6.** 实验结果：求解满足等式约束的最小长度分段线性曲线

![](img/b015cc96619af130165835e8cb024601_43_0.png)

更多关于在 Jupyter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.6 演示：求解满足等式约束的最小长度分段线性曲线的进一步实验

在教材 [book-convex-2004] 的第 10.4 节中，讨论了寻找满足等式约束的最小长度分段线性曲线的问题，

最小化 $f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$
满足 $Ax = b$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。实际上，该问题等价于在 $R^2$ 中寻找满足等式约束 $Ax = b$ 且节点为 $(0,0), (1, x_1), ..., (n, x_n)$ 的最小长度曲线。
另一篇文章回顾了使用以下两种方法求解上述问题的一些实验。

- 方法-I：使用不可行初始点牛顿法
- 方法-II：使用可行初始点牛顿法（其初始点可能来自不可行初始点牛顿法）

对于使用不可行初始点牛顿法的方法-I，在实验中，使用了一个原始可行初始点 $x_0$，但仍然发现，由于 KKT 矩阵的奇异性，或者由于原始对偶搜索方向中的步长过小，不可行初始点牛顿法可能会中断。
下图 [9.7] 展示了当 $m = 2, n = 100$ 时的一个实验：（上）方法-I 在第 2 次迭代后中断（即使它是从一个原始可行点开始的），但方法-II 如预期收敛；（下）最优 $x_i^*, i = 1, ..., n$ 的分布（它们满足约束 $Ax^* = b$）。

图 10.7. 当 $m = 2, n = 100$ 时的实验结果，比较不可行初始点牛顿法与带等式约束的牛顿法

![](img/b015cc96619af130165835e8cb024601_44_0.png)

在此演示中，进一步模拟了实验，以在固定 $m = 4$ 和 $n = 10, 50, 100, 500, 1000$ 的情况下进一步比较上述两种方法。图 [9.8] 是实验结果。当 $n$ 增加但小于 500 时，方法-I 仍然可以实现收敛，但收敛速度比方法-II 慢得多。当 $n$ 大于 500 时，方法-I 因 KKT 矩阵病态而中断。为了避免中断，有必要在回溯线搜索方法中进一步限制步长 $t$，即 $x + tx_{nt}$ 处的 KKT 矩阵不应是病态的。

## 图 10.8. 当 $m = 4, n = 10, 50, 100, 500, 1000$ 时的实验结果

![](img/b015cc96619af130165835e8cb024601_45_0.png)

有关在 Jupyter notebook 中进行实践的演示设置的更多详细信息，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.7 演示：使用分块消元法求解满足等式约束的最小长度分段线性曲线的实验

在教材 [book-convex-2004] 的第 10.4 节中，讨论了寻找满足等式约束的最小长度分段线性曲线的问题，

最小化 $f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$
满足 $Ax = b$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。在使用牛顿法求解上述最小化问题时，通常需要使用通用求逆（例如 `numpy.linalg.inv()`）来求解以下 KKT 系统。

$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} v \\ w \end{bmatrix} = - \begin{bmatrix} g \\ h \end{bmatrix}$

然而，在此问题中，$f(x)$ 是相邻变量对的函数之和，因此海森矩阵 $H = \nabla^2 f(x)$ 是三对角的，并且在给定 $H \succ 0$ 的情况下，可以使用分块消元法来计算牛顿步。

**算法 3 通过分块消元法求解 KKT 系统**
给定一个满足 $H \succ 0$ 的 KKT 系统
1) 令 $Q = H^{-1}A^T$ 且 $l = H^{-1}g$
2) 令舒尔补 $S = -AQ$
3) 令 $w = S^{-1}(Al - h)$
4) 令 $v = H^{-1}(-A^Tw - g)$

在演示中，对于一系列 $n = 1000$，$m = 5, 50, 100, 200, 300, 400, 500$ 的问题，比较了通用求逆和分块消元法在计算牛顿步时的性能。
图 [9.9] 是实验结果：

- （上）目标函数的收敛性
- （中）KKT 矩阵和海森矩阵 $H$ 的条件数
- （下）计算牛顿步的平均耗时

对于不同规模（$m$）的问题，使用通用求逆总能保证收敛；然而，当 $m$ 大到 500 时，使用分块消元法将无法使牛顿法收敛。KKT 矩阵的条件数总是小于海森矩阵 $H = \nabla^2 f(x)$ 的条件数，后者在几次迭代后总是固定在 $10^6$ 以上。只有当 $m \geq 200$ 时，分块消元法的计算优势才更加明显。一个更好的替代方案是在这两种方法之间自适应地切换。

## 图 10.9. 实验结果 - 比较分块消元法与直接矩阵求逆

![](img/b015cc96619af130165835e8cb024601_47_0.png)

有关在 Jupyter notebook 中进行实践的演示设置的更多详细信息，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.8 演示：求解等式约束解析中心问题的三种方法的实验

在教材 [book-convex-2004] 的第 10.4.3.2 节中，比较了求解等式约束解析中心问题的三种方法，

$$\begin{aligned} \text{最小化} \quad & f(x) = -\sum_{i=1}^n \log x_i \\ \text{满足} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。其对偶问题是

$$\text{最大化} \quad g(\nu) = -b^T \nu + \sum_{i=1}^n \log(A^T \nu)_i + n$$

第一种方法是带等式约束的牛顿法。

**算法 4** 问题 9.3 的带等式约束牛顿法中的牛顿步 $\Delta x_{nt}$

给定 $x$ 是可行的，即 $Ax = b$
通过求解 $A \text{diag}\{x^2\} A^T w = b$ 得到 $w$
得到 $\Delta x_{nt} = -\text{diag}\{x^2\} A^T w + x$

第二种方法是应用于对偶问题的牛顿法：

**算法 5** 应用于对偶问题 9.4 的牛顿法中的牛顿步 $\Delta x_{nt}$

给定 $\nu$ 是可行的，即 $A^T \nu > 0$
令 $y = 1/(A^T \nu)$
通过求解 $A \text{diag}(y^2) A^T \Delta \nu_{nt} = -b + Ay$ 得到 $\Delta \nu_{nt}$

第三种方法是不可行初始点牛顿法。

**算法 6** 应用于问题 9.3 的牛顿法中的牛顿步 $\Delta x_{nt}, \Delta \nu_{nt}$

给定 $x > 0$ 且 $A^T \nu > 0$
通过求解 $A \text{diag}(x^2) A^T w = 2Ax - b$ 得到 $w$
令 $\Delta x_{nt} = x - \text{diag}(x^2) A^T w$, $\Delta \nu_{nt} = w - \nu$

图 [9.10] 是参数为 $n = 500, m = 100, \alpha = 0.1, \beta = 0.5, \epsilon = 1e-10$ 且每种方法进行 500 次迭代的问题的实验结果：（左）算法 4；（中）算法 5；（右）算法 6。

**图 10.10.** 比较求解等式约束解析中心问题的三种方法的实验结果

![](img/b015cc96619af130165835e8cb024601_48_0.png)

有关在 Jupyter notebook 中进行实践的演示设置的更多详细信息，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 10.9 演示：最优网络流的进一步阅读

考虑一个具有 $n$ 条边和 $m$ 个节点的有向图，$x_j$ 是弧 $j$ 上的流量。图的*节点-弧关联矩阵* $A \in R^{m \times n}$ 定义为

$$A_{i,j} = \begin{cases} 1 & \text{弧 } j \text{ 从节点 } i \text{ 流出} \\ -1 & \text{弧 } j \text{ 流入节点 } i \\ 0 & \text{其他情况} \end{cases}$$

弧 $j$ 上流量为 $x_j$ 的成本函数定义为：$\phi_j(x_j) : \mathbf{R} \to \mathbf{R}$。最优网络问题的一种形式是在满足流量平衡方程 $Ax = b$（[book-convex-2004]）的前提下，选择最佳流量向量 $x$。

$$\begin{aligned} \text{最小化} \quad & \sum_{i=1}^n \phi_i(x_i) \\ \text{满足} \quad & Ax = b \end{aligned}$$

这里，如果 $1^T b = 0$，即网络内的总流量守恒，则 $A$ 可能不是满秩的。实际上，可能会对 $x$ 施加进一步的界限，即 $\{l \le x \le u\}$。如果成本函数是线性的，$\sum_{i=1}^n \phi_i(x_i) = c^T x$，则它变成了一个最小成本网络流问题：

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{满足} \quad & Ax = b \end{aligned}$$

另一个特例是最大流问题（左），它也等价于一个最小成本流问题（右）。

$$\begin{aligned} \text{最大化} \quad & t \\ \text{满足} \quad & Ax = te \\ & l \le x \le u \\ & e = (1, 0, ..., 0, -1) \end{aligned} \quad \Longleftrightarrow \quad \begin{aligned} \text{最小化} \quad & -t \\ \text{满足} \quad & [A - e] \begin{bmatrix} x \\ t \end{bmatrix} = 0 \\ & l \le x \le u \\ & e = (1, 0, ..., 0, -1) \end{aligned}$$

其他特殊例子包括由 Ford-Fulkerson 算法求解的最小割问题、最小成本最大流问题（[network-flow-problem-cs97si]）。

值得注意的是，$A$ 是一个**全幺模矩阵**，因为它的所有子式都是 +1、-1 或 0，其中子式是方阵子矩阵的行列式。作为一个全幺模矩阵，可以证明 [network-flow-optimization-ee236a]：

> **注 1** *全幺模矩阵的任何非奇异方阵子矩阵的逆矩阵的元素为 +1、-1 或 0。*

此外，对于 $\mathbf{R}^n$ 中的多面体 $P = \{x | Ax = b, l \le x \le u\}$，其中 $b, l, u$ 是整数向量，且 $A$ 是全幺模矩阵，其极点的整数性（[extreme-point-math430]）也可以得到保证。

> **注 2** *$P$ 的所有极点都是整数向量*（参见 [network-flow-optimization-ee236a] 中使用多面体 $\{x | \tilde{A}x \le \tilde{b}\}$ 的秩测试的证明，其中 $\tilde{A} = \begin{bmatrix} A \\ I \\ I \end{bmatrix}$，且 $\tilde{b} = \begin{bmatrix} b \\ -l \\ u \end{bmatrix}$）。

当 $A$ 是全幺模矩阵且 $b, l, u$ 是整数时，这种整数性可用于将一些困难的整数线性规划转化为其松弛形式的一般线性规划。一些例子包括，

- 组合优化与线性规划松弛

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{满足} \quad & Ax = b \\ & l \le x \le u, x \in \mathbf{Z}^n \end{aligned} \quad \Longleftrightarrow \quad \begin{aligned} \text{最小化} \quad & c^T x \\ \text{满足} \quad & Ax = b \\ & l \le x \le u \end{aligned}$$

## 10.10 示例：求解线性矩阵等式的解析中心

考虑以下在线性矩阵等式约束下求解解析中心的问题。

$$\begin{aligned} \text{最小化} \quad & f(X) = -\log \det X \\ \text{约束于} \quad & \text{tr}(A_i X) = b_i, i = 1, \dots, p \end{aligned} \quad (10.10)$$

其中 $X \in \text{dom} f = S_{++}^n$, $A_i \in S^n$, $b_i \in R$。

[book-convex-2004] 的第 10.4 节讨论了两种高效的方法。第一种方法是求解对偶问题，

$$\text{最大化} \quad g(\nu) = -b^T \nu + \log \det \left( \sum_{i=1}^p \nu_i A_i \right) + n \quad (10.11)$$

其定义域为 $\text{dom} g = \{\nu | \sum_{i=1}^p \nu_i A_i \succ 0\}$。$g$ 的梯度和海森矩阵如下（证明见附录）

$$\begin{aligned} \nabla g(\nu)_i &= \text{tr}(A^{-1} A_i) - b_i, \quad i = 1, \dots, p \\ \nabla^2 g(\nu)_{i,j} &= -\text{tr}(A^{-1} A_i A^{-1} A_j), \quad i, j = 1, \dots, p \end{aligned} \quad (10.12)$$

其中 $A = \left( \sum_{i=1}^p \nu_i A_i \right)$。

求解对偶问题的牛顿法如下：

### 算法 7 求解对偶问题的牛顿法

给定初始点 $\nu \in \text{dom} g$，容差 $\epsilon > 0$
重复：
1.  计算牛顿步长和衰减量
$$\Delta \nu_{nt} \leftarrow -[\nabla^2 g(\nu)]^{-1}[\nabla g(\nu)] \quad \lambda^2 \leftarrow [\nabla g(\nu)]^T [\nabla^2 g(\nu)]^{-1} [\nabla g(\nu)]$$
2.  如果 $\lambda^2 / 2 \leq \epsilon$，则停止
3.  通过回溯线搜索选择步长 $t$，同时确保 $\nu + t \Delta \nu_{nt} \in \text{dom} g$
4.  更新 $\nu \leftarrow \nu + t \Delta \nu_{nt}$

另一种方法是通过在可行点 $X$ 处由 KKT 系统推导牛顿步长 $\Delta X_{nt}$ 来求解原始问题。原始问题的 KKT 系统首先用 $X^{-1}$ 的一阶近似来近似，即

$$\begin{aligned} -(X + \Delta X_{nt})^{-1} + \sum_{i=1}^p w_i A_i &= 0 \\ \text{tr}(A_i(X + \Delta X_{nt})) &= b_i, i = 1, \dots, p \\ (X + \Delta X_{nt})^{-1} &\approx X^{-1} - X^{-1} \Delta X_{nt} X^{-1} \\ \text{tr}(A_i X) &= b_i, i = 1, \dots, p \end{aligned} \quad (10.13)$$

通过使用块消元法，方程 (10.13) 中的 $w, \Delta X_{nt}$ 的解以及衰减量可以求解为，

$$\begin{aligned} \sum_{j=1}^p w_j \text{tr}(A_i X A_j X) &= \text{tr}(A_i X) \quad i = 1, \dots, p \\ \Delta X_{nt} &= X - \sum_{j=1}^p w_j X A_j X \\ \lambda^2 &= \text{tr}(\Delta X_{nt} X^{-1} \Delta X_{nt} X^{-1}) \end{aligned} \quad (10.14)$$

求解原始问题的牛顿法列于算法 8 中。

算法 8 的一个挑战是找到一个满足等式约束 $\text{tr}(A_i X_0) = b_i, i = 1, \dots, p$ 的初始可行点 $X_0$。这需要在 $X_0$ 的 $n(n+1)/2$ 个变量中寻找满足 $p$ 个线性方程的解 $X_0$，同时保持 $X_0$ 为正定矩阵。一种启发式方法是首先随机生成 $X_0 \succ 0$，然后调整 $X_0$ 的对角元素以满足 $\text{tr}(A_iX_0) = b_i, i = 1, ..., p$；在对 $X_0$ 进行此类调整后，将再次检查其正定性，如果 $X_0$ 不是正定的，则再次随机重新生成 $X_0$ 并重复该过程。

### 算法 8 求解原始问题的牛顿法

给定初始可行点 $X$，容差 $\epsilon > 0$
重复
1.  根据方程 (10.14) 计算牛顿步长 $\Delta X_{nt}$ 和衰减量 $\lambda^2$
2.  如果 $\lambda^2/2 \le \epsilon$，则停止
3.  通过回溯线搜索选择步长 $t$，同时确保 $X + t\Delta X_{nt} \in \mathbf{dom}f$
4.  更新 $X \leftarrow X + t\Delta X_{nt}$

以下是一些模拟算法 7 和算法 8 的实验。在实验中，$n = 6$ 且 $p = 6$。参数 $A_i, b_i, i = 1, ..., p$ 被生成以满足算法 9 中的以下 KKT 条件

$$-X^{*-1} + \sum_{i=1}^{p} \nu_i^* A_i = 0 \quad \text{tr}(A_iX^*) = b_i, i = 1, ..., p$$

### 算法 9 生成可行参数 $A_i, b_i, i = 1, ..., p$ 的步骤

重复
1.  生成每个 $A_i \leftarrow U_i^T D_i U_i, i = 1, ..., p$，其中 $U_i$ 是由 `scipy.stats.ortho_group.rvs` 函数生成的随机正交矩阵，$D_i$ 是一个对角矩阵，其元素来自 $\mathbf{U}(0, 1)^n$
2.  随机生成 $\nu \in \mathbf{U}(-1, 1)^p$ 并计算 $X^{-1} \leftarrow \sum_{i=1}^{p} \nu_i A_i$
3.  如果 $X^{-1}$ 是正定矩阵，则返回 $X$ 并停止

**图 10.11.** 在其 LP 松弛形式中求解加权二部图匹配问题的实验结果

![](img/b015cc96619af130165835e8cb024601_52_0.png)

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

**图 10.12.** 比较两种算法的仿真结果

![](img/b015cc96619af130165835e8cb024601_54_0.png)

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 附录：$g(
u)$ 的梯度和海森矩阵

令 $g(\nu) = -b^T\nu + h(\nu) + n$，其中 $h(\nu) = \log \det[A(\nu)]$，且 $A(\nu) = \left(\sum_{i=1}^{p} \nu_i A_i\right)$。$h(\nu)$ 关于 $\nu$ 的梯度通过链式法则计算为

$$\nabla h(\nu)_i = \sum_{k,l} \frac{\partial h(A)}{\partial A_{k,l}} \frac{\partial A_{k,l}}{\partial \nu_i}$$

其中（如 [book-convex-2004] 附录中所证明）

$$\frac{\partial h(A)}{\partial A_{k,l}} = A_{k,l}^{-1}$$

根据 $A$ 的定义，也很容易证明

$$\frac{\partial A_{k,l}}{\partial \nu_i} = A_i^{(k,l)}$$

因此，梯度可以表示为

$$\nabla h(\nu)_i = \sum_{k,l} A_{k,l}^{-1} A_i^{(k,l)} = \text{tr}(A^{-1} A_i)$$

海森矩阵可以从梯度推导如下。

$$\frac{\partial \nabla h(\nu)_i}{\partial \nu_j} = \sum_{k,l} \frac{\partial A_{k,l}^{-1}}{\partial \nu_j} A_i^{(k,l)}$$

$\frac{\partial A_{k,l}^{-1}}{\partial \nu_j}$ 的推导列于以下步骤中。

由于以下等式始终成立，

$$A^{-1} A = I$$

则

$$\sum_l A_{k,l}^{-1} A_{l,h} = I_{k,h} = \begin{cases} 0 & k \neq h \\ 1 & k = h \end{cases} , \text{对于 } k, h = 1, ..., n$$

然后可以对两边关于 $\nu_j$ 求导，

$$\sum_l \frac{\partial A_{k,l}^{-1}}{\partial \nu_j} A_{l,h} + A_{k,l}^{-1} \frac{\partial A_{l,h}}{\partial \nu_j} = 0$$

令 $B_{k,l} = \frac{\partial A_{k,l}^{-1}}{\partial \nu_j}$，并用 $A_j^{(l,h)}$ 替换 $\frac{\partial A_{l,h}}{\partial \nu_j}$，可得

$$\sum_l B_{k,l} A_{l,h} = -\sum_l A_{k,l}^{-1} A_j^{(l,h)}$$

或以更紧凑的形式表示

$$(BA)_{k,h} = -(A^{-1} A_j)_{k,h}$$

即，可以首先得到 $B = (A^{-1} A_j) A^{-1}$，然后

$$B_{k,l} = -[(A^{-1} A_j) A^{-1}]_{k,l}$$

将其代回 $\frac{\partial \nabla h(\nu)_i}{\partial \nu_j}$，可得

$$\frac{\partial \nabla h(\nu)_i}{\partial \nu_j} = -\sum_{k,l} [(A^{-1} A_j) A^{-1}]_{k,l} A_i^{(k,l)} = -\text{tr}(A^{-1} A_j A^{-1} A_i)$$

## 10.11 示例：从牛顿法到求解线性二次调节器（LQR）的Riccati递推

考虑时变最优控制问题（[book-convex-2004]），

$$\begin{aligned} \text{最小化} \quad & f(x) = \sum_{t=1}^N \phi_t(z_t) + \sum_{t=0}^{N-1} \psi_t(u_t) \\ \text{约束条件} \quad & z(t+1) = A_t z_t + B_t u_t \quad t = 0, 1, ..., N-1 \end{aligned}$$ (10.15)

其中，

- 总优化变量 $x$ 定义为
  $$x = [u_0^T, z_1^T, u_1^T, z_1^T, ..., u_{N-1}^T, z_N^T]^T \in \mathbf{R}^{N(k+l)}$$
- $z_t \in \mathbf{R}^k$ 是时刻 $t$ 的系统状态
- $u_t \in \mathbf{R}^l$ 是时刻 $t$ 的输入
- $\phi_t : \mathbf{R}^k \rightarrow \mathbf{R}$ 是状态代价函数
- $\psi_t : \mathbf{R}^l \rightarrow \mathbf{R}$ 是输入代价函数
- $N$ 是离散时间有限时域
- $z_0$ 是给定的初始系统状态

如[book-convex-2004]中所讨论，该最优问题可以通过不可行初始点牛顿法求解，其中从先前位置 $x^-$ 出发的牛顿步 $\Delta x$ 由KKT系统方程计算得出

$$\begin{bmatrix} H(x^-) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ w \end{bmatrix} = - \begin{bmatrix} \nabla f(x^-) \\ Ax^- - b \end{bmatrix}$$ (10.16)

其中

$$H(x^-) = \nabla^2 f(x^-) = \text{diag}(R_0, Q_1, R_1, Q_2, ..., R_{N-1}, Q_N)$$

$$Q_t = \nabla^2 \phi_t(z_t^-) \quad t = 1, 2, ..., N, \quad R_t = \nabla^2 \psi_t(u_t^-) \quad t = 0, 1, ..., N-1$$

$$A = \begin{bmatrix} -B_0 & I & 0 & 0 & 0 & \cdots & 0 & 0 & 0 \\ 0 & -A_1 & -B_1 & I & 0 & \cdots & 0 & 0 & 0 \\ 0 & 0 & 0 & -A_2 & -B_2 & \cdots & 0 & 0 & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 0 & 0 & 0 & 0 & 0 & \cdots & I & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & \cdots & -A_{N-1} & -B_{N-1} & I \end{bmatrix}, b = \begin{bmatrix} A_0 z_0 \\ 0 \\ 0 \\ \vdots \\ 0 \\ 0 \end{bmatrix}$$

通过利用分块消元法探索 $H(x^-)$ 和 $A$ 的特殊分块结构，牛顿步的计算复杂度可以达到 $k^3 N$ 次浮点运算，其随时间域 $N$ 线性增长（[book-convex-2004]）。

在 $\phi_t$ 和 $\psi_t$ 为二次函数的特殊情况下，即

$$\phi_t(z_t) = z_t^T Q_t z_t \quad t = 1, ..., N; \quad \psi_t(u_t) = u_t^T R_t u_t \quad t = 0, 1, ..., N-1$$ (10.17)

这就是离散时间有限时域的线性二次调节器（LQR）。通常，LQR可以通过由动态规划（DP）原理推导出的Riccati递推来求解（[ee363]）。本文将展示，Riccati递推也可以通过求解不可行牛顿法中公式[9.16]的KKT系统来推导。

由于 $\phi_t$ 和 $\psi_t$ 是二次函数，一阶近似变为精确等式，

$$\nabla f(x^- + \Delta x) = \nabla f(x^-) + \nabla^2 f(x^-) \Delta x$$

因此，一旦 $\Delta x$ 由公式[9.17]计算得出，无论起始点 $x^-$ 是什么，$x^- + \Delta x$ 都是精确的最优解。特别地，令 $x^- = \mathbf{0}$，则

$$\nabla f(x^-) = 0 \quad Ax^- = 0 \quad H(x^-) = H = \mathbf{diag}(R_0, Q_1, R_1, Q_2, ..., R_{N-1}, Q_N)$$

公式[9.16]中的KKT解可以简化为

$$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} x \\ w \end{bmatrix} = - \begin{bmatrix} 0 \\ -b \end{bmatrix} \quad (10.18)$$

其中为了方便阅读，将 $\Delta x$ 替换为 $x$。求解公式[9.18]后，$x$ 将是LQR的精确最优解，并且应该与牛顿法（即 $x^- + \Delta x$）的结果相同。本文后续部分将展示，公式[9.18]可以通过递归方式求解，无需解出 $w$，但仍能得到与Riccati递推相同的结果。

公式[9.18]可以展开为

$$Hx + A^Tw = 0 \Rightarrow \begin{cases} R_t u_t = B_t^T w_t & t = 0, 1, ..., N-1 \\ Q_t z_t = -(w_{t-1} - A_t^T w_t) & t = 1, 2, ..., N-1 \\ Q_N z_N = -w_{N-1} \end{cases} \quad (10.19)$$

$$Ax = b \Rightarrow \begin{cases} z_{t+1} = A_t z_t + B_t u_t & t = 0, 1, ..., N-1 \end{cases} \quad (10.20)$$

假设对于某个 $t \leq N-1$，$w_t = P_t z_{t+1}$ 成立，其中 $P_t \in \mathbf{S}^k$。当 $t = N-1$ 时，根据公式[9.19]的最后一个方程选择 $P_{N-1} = -Q_N$，可以保证 $w_{N-1} = P_{N-1} z_N$。将 $z_{t+1} = A_t z_t + B_t u_t$ 代入 $w_t = P_t z_{t+1}$，得到

$$w_t = P_t(A_t z_t + B_t u_t)$$

根据公式[9.19]的第一个方程，进一步代入 $u_t = R_t^{-1} B_t^T w_t$，并经过一些计算，得到

$$w_t = \left[ I - P_t B_t R_t^{-1} B_t^T \right]^{-1} P_t A_t z_t \quad (10.21)$$

然后将 $w_t$ 代入公式[9.19]的第二个方程，并经过一些推导，得到

$$w_{t-1} = P_{t-1} z_t \quad \text{其中} \quad P_{t-1} = -Q_t + A_t^T \left[ I - P_t B_t R_t^{-1} B_t^T \right]^{-1} P_t A_t \quad t = 1, ..., N \quad (10.22)$$

计算 $P_{t-1}$ 需要两次矩阵求逆，但可以通过使用以下矩阵恒等式进一步减少，将 $Z \leftarrow R_t, Y \leftarrow B_t^T, X \leftarrow -P_t B_t$ 代入：

$$(I + XZ^{-1}Y)^{-1} = I - X(Z + YX)^{-1}Y$$

这导致

$$\begin{aligned} P_{t-1} &= -Q_t + A_t^T \left[ I + P_t B_t \left( R_t - B_t^T P_t B_t \right)^{-1} B_t^T \right] P_t A_t \\ w_{t-1} &= P_{t-1} z_t \quad ,\text{其中 } t = 1, 2, ..., N \end{aligned} \quad (10.23)$$

## 算法10 通过求解Riccati递推算法求解LQR

```
1. 设置 $P_N \leftarrow -Q_N$
2. 对于 $t = N - 1, N - 2, ..., 1$，
   $$P_{t-1} \leftarrow -Q_t + A_t^T \left[ I + P_t B_t \left( R_t - B_t^T P_t B_t \right)^{-1} B_t^T \right] P_t A_t$$
3. 对于 $t = 0, 1, ..., N - 1$，
   $$K_t \leftarrow \left[ R_t - B_t^T P_t B_t \right]^{-1} B_t^T P_t A_t$$
4. 对于 $t = 0, 1, ..., N - 1$，
   $$u_t \leftarrow K_t z_t$$
   $$z_{t+1} \leftarrow A_t z_t + B_t u_t$$
```

图10.13. 实验结果：最优 $u(t), y(t) = Q^{1/2}x(t)$

![](img/b015cc96619af130165835e8cb024601_58_0.png)

这导致
$$u_t = K_t z_t \quad \text{其中} \quad K_t = \left[ R_t - B_t^T P_t B_t \right]^{-1} B_t^T P_t A_t \quad t = 0, 1, ..., N - 1 \tag{10.24}$$

总之，通过求解KKT系统得到的LQR解与算法[10]中的Riccati递推算法相同：

进行了一项实验，以比较算法[10]的结果与直接使用矩阵求逆求解KKT系统的结果。在实验中，对于所有 $t$，模型参数为（[ee363]）

```
$$A_t = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \quad B_t = \begin{bmatrix} 0 \\ 1 \end{bmatrix} \quad Q_t = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} \quad R_t = \rho I$$
```

图[9.13]是仿真结果，与[ee363]中的结果一致。

更多关于在Jupiter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

图10.14. 不同权重 $\rho$ 下的最优对 $(J_{in}^*(\rho), J_{out}^*(\rho))$，以及候选对 $(J_{in}(\rho), J_{out}(\rho))$

![](img/b015cc96619af130165835e8cb024601_59_0.png)

# 11

## 内点法

## 11.1 示例：不等式形式线性规划中的中心路径

在教科书[book-convex-2004]的第11.2节中，给出了示例11.1来说明不等式形式线性规划问题中中心性条件的几何解释，

最小化 $c^T x$
约束条件 $Ax \preceq b$

相应地，对数障碍函数为

$\phi(x) = -\sum_{i=1}^{m} \log(b_i - a_i^T x)$

因此，引入障碍函数后的最小化问题变为一个无约束问题，

最小化 $tc^T x + \phi(x)$ (11.1)

[10.1]的中心性条件为

$tc + \nabla \phi(x) = 0$ (11.2)

或者，以更紧凑的形式表示，

$tc + A^T d = 0$ (11.3)

因为 $\nabla \phi(x) = A^T d$，其中 $d \in R^m$ 由 $d = (\frac{1}{b - Ax})$ 给出。

中心路径 $x^*(t)$ 是对于任意 $t > 0$，方程[10.3]的解的序列。

在实验中，可视化了不同 $c$ 选择下的中心路径。图[10.1]是实验结果：(1) $c = [1, 1]$，(2) $c = [-1, -1]$，(3) $c = a_i$

图11.1. 实验结果 - 对于 $n = 2$ 和 $m = 6$ 的LP，不同 $c$ 下的中心路径

![](img/b015cc96619af130165835e8cb024601_61_0.png)

更多关于在Jupiter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.2 演示：使用障碍法求解不等式形式线性规划的实验

在教材 [book-convex-2004] 的 11.3.2 节中，讨论了一个使用障碍法求解小型等式形式线性规划的示例：

最小化 $f_0(x) = c^T x$
约束条件 $Ax \preceq b$

其中 $A \in R^{m \times n}, m > n$。障碍法在下文重复给出，其中对数障碍函数 $\phi(x)$ 定义为 $\phi(x) = -\sum_{i=1}^m \log(b_i - a_i^T x)$。

**算法 11 障碍法**

给定凸优化问题

最小化 $f_0(x)$
约束条件 $f_i(x) \leq 0 \quad i = 1, 2, ..., n$
$Ax = b$

给定严格可行点 $x = x_0, t = t^{(0)} > 1, \mu > 1$，以及对偶间隙的界限 $\eta$，重复以下步骤：
1.  中心化步骤：从 $x$ 出发，通过牛顿法在约束 $Ax = b$ 下最小化 $t f_0(x) + \phi(x)$ 来计算 $x^*(t)$
2.  更新：$x \leftarrow x^*(t)$
3.  如果 $m/t < \eta$，则终止
4.  增加 $t$：$t \leftarrow \mu t$

为了在起始点 $x_0$ 处实现最优值 $p^* = p_+$ 和对偶间隙 $d_+$，参数 $A, b, c$ 根据最优性条件并进行一些缩放来构造：$\exists \lambda, x^*$ 满足

$c + A^T \lambda = 0$
$\lambda \succeq 0$
$Ax^* - b \preceq 0$
$\lambda(Ax^* - b) = 0$  (11.4)

**算法 12 生成模型参数 $A, b, c$ 的过程，其中最优值 $p_+ > 0$，对偶间隙为 $d_+$**

1: 初始化一个最优点 $x^* \in -\mathbf{U}[0, 1]^n$，令 $A \in \mathbf{U}[0, 1]^{m \times n}$，令 $\lambda \in \mathbf{U}[0, 1]^m$
2: 令 $c = -A^T \lambda$。这样，缩放前的最优值为 $p^* = c^T x^* > 0$
3: 通过 $\beta = p_+/p^*$ 缩放 $x^*$，即 $x^* \leftarrow \beta x^*$，使得缩放后 $p^* = c^T x^* = p_+$
4: 选择 $x_0 = \mathbf{-1} \in R^n$（这是严格可行的，因为 $x_0 \preceq x^*$，所以 $Ax_0 \preceq Ax^* = b$），并进一步通过 $\gamma = (d_+ + p_+)/(c^T x_0)$ 缩放 $c, A, x^*$，即 $c \leftarrow \gamma c$, $A \leftarrow \gamma A$, $x^* \leftarrow x^*/\gamma$，使得缩放后 $c^T x_0 = d_+ + p_+$（即对偶间隙为 $d_+$）。
5: 令 $b = Ax^* + \mathbf{U}[0, \eta]I(\lambda = 0)$，其中 $I$ 是指示函数，$\eta > 0$ 是一个裕度。

图 [10.2a] 是在 $m = 1000, n = 500$ 时，通过设置不同数量的不等式约束激活（即 $|I[Ax^* = b]|_1 = |I[\lambda \neq 0]|$）得到的实验结果。这里令不等式约束的激活数量为 $\mathcal{I}$。

观察到，当 $\mathcal{I}$ 小于 $n$ 时，在数值实现中可能无法保证障碍法的收敛性。这是因为在 $\nabla^2 \phi(x) = \sum_{i=1}^m a_i a_i^T / (b_i - a_i^T x)^2$ 中，当 $x$ 接近其最优值时，$\nabla^2 \phi(x)$ 的特征值由那些满足 $b_i = a_i^T x$（即 $b_i = a_i^T x$ 被激活）的 $a_i$ 主导。如果 $\mathcal{I} \geq n$，那么 $\nabla^2 \phi(x)$ 的所有 $n$ 个特征值都由趋近于零的 $b_i - a_i^T x$ 以相似的量级主导。然而，当 $\mathcal{I} < n$ 时，$\nabla^2 \phi(x)$ 的一些特征值由趋近于零的 $b_i - a_i^T x$ 主导，而另一些则由不趋近于零的 $b_i - a_i^T x$ 主导。因此，$\nabla^2 \phi(x)$ 变得病态。

**图 11.2.** 使用障碍法求解不等式形式线性规划的实验结果，其中 $m = 1000, n = 500$

**(b) 累积牛顿步数与 $\mu$ 的关系**

**(a) 对偶间隙与累积牛顿步数的关系**

![](img/b015cc96619af130165835e8cb024601_63_0.png)

![](img/b015cc96619af130165835e8cb024601_63_1.png)

图 [10.2b] 是另一个模拟结果，展示了在 $m = 1000, n = 500$ 且 $\mathcal{I} = m$ 的线性规划中，将对偶间隙从 $1000$ 减小到 $10^{-3}$ 时，参数 $\mu$ 选择的权衡。

更多关于在 Jupiter notebook 中进行实践的演示设置细节，可以从课程的 JupyterLab 网页访问：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)。

## 11.3 演示：使用障碍法求解几何规划

在 [book-convex-2004] 中讨论了一种使用障碍法求解几何规划的算法。凸形式的几何规划为

$$\begin{aligned} \text{最小化} \quad & f_0(x) = \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right) \ \text{约束条件} \quad & f_i(x) = \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right) \leq 0 \quad i = 1, \dots, m \end{aligned}$$ (11.5)

其中 $x \in \mathbb{R}^n$，相关的对数障碍函数为

$$\phi(x) = -\sum_{i=1}^m \log \left( -\log \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right)$$

令

$$\begin{aligned} \beta_{i,k} &= \exp \left( a_{i,k}^T x + b_{i,k} \right) \quad k = 1, \dots, K_i \ r_i &= \sum_{k=1}^{K_i} \beta_{i,k} \quad i = 0, \dots, m \end{aligned}$$

则，

$$\begin{aligned} f_i(x) &= \log(r_i) & \nabla r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} \ \phi(x) &= -\sum_{i=1}^m \log(-\log(r_i)) & \nabla^2 r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} a_{i,k}^T \ \nabla \beta_{i,k} &= \beta_{i,k} a_{i,k} & \nabla f_i(x) &= \frac{1}{r_i} \nabla r_i \ \nabla^2 \beta_{i,k} &= \beta_{i,k} a_{i,k} a_{i,k}^T & \nabla^2 f_i(x) &= \frac{-1}{r_i^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{r_i} \nabla^2 r_i \end{aligned}$$

$$\begin{aligned} \nabla \phi(x) &= -\sum_{i=1}^m \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla r_i \ \nabla^2 \phi(x) &= -\sum_{i=1}^m \left\{ -\frac{1 + \log(r_i)}{r_i^2 (\log(r_i))^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla^2 r_i \right\} \end{aligned}$$

在此演示中，模拟了一个使用障碍法求解几何规划的实验。当给定 $K_i, i = 0, 1, \dots, m$ 时，参数 $a, b$ 按以下方式生成以满足最优性条件：

$$\begin{aligned} \frac{\nabla r_0}{r_0} + \sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i} &= 0 \ \lambda_i &\geq 0 \quad i = 1, \dots, m \ \lambda_i \log(r_i) &= 0 \quad i = 1, \dots, m \end{aligned}$$ (11.6)

在实验中，待求解的几何规划问题具有 $\{n = 50, m = 100\}$ 或 $\{n = 100, m = 200\}$，且对于 $i = 0, \dots, m$，$K_i = n$，算法 [13] 中的 $L = 0$。图 [10.3a] 和图 [10.3b] 是实验结果。

**算法 13** 生成模型参数 $a, b$ 的过程，其中起始点 $x_0$ 的对偶间隙为 $\delta$，最优点 $x^*$ 处的最优值为 $p^*$；$L$ 是激活约束的数量。

```
给定 $K_i, i = 0, ..., m$
1. 随机生成 $x^* \in \mathbf{U}(0, 1)^n$
2. 随机生成 $\lambda = [0_{m-L}, \xi_L]^T$，其中 $0 \le L \le m, 0 \le \xi \le 1$
3. 对于 $i = 1, ..., m$，生成 $r_i = \begin{cases} \mathbf{U}(0, 1) & \lambda_i \neq 0 \ 1 & \text{如果 } \lambda_i = 0 \end{cases}$
4. 令 $r_0 \leftarrow \exp(p^*)$，使得 $f_0(x^*) = \log(r_0) = p^*$，
5. 对于 $i = 0, 1, ..., m$，随机生成 $\eta_{i,k} \in \mathbf{U}(0, 1), k = 1, ..., K_i, \sum_{k=1}^{K_i} \eta_{i,k} = 1$
6. 令 $\beta_{i,k} \leftarrow r_i \eta_{i,k}$，对于 $i = 0, 1, ..., m, k = 1, ..., K_i$，使得对于 $i = 0, ..., m$，$r_i = \sum_{k=1}^{K_i} \beta_{i,k}$
7. 随机生成 $a_{i,k} \in \mathbf{U}(0, 1)^n$，并令 $b_{i,k} \leftarrow \log(\beta_{i,k}) - a_{i,k}^T x^*$，对于 $i = 1, ..., m, k = 1, ..., K_i$，使得对于 $k = 1, ..., K_i$，$\beta_{i,k} = \exp\left(a_{i,k}^T x^* + b_{i,k}\right)$
8. 随机生成 $a_{0,k} \in \mathbf{U}(0, 1)^n$，对于 $k = 2, ..., K_0$
9. 令 $\theta \leftarrow -\sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i}$，
10. 令 $a_{0,1} \leftarrow \frac{1}{\eta_{0,1}}\left(\theta - \sum_{k=2}^{K_0} \eta_{0,k} a_{0,k}\right)$，使得 $\sum_{k=1}^{K_0} \eta_{0,k} a_{0,k} = \theta$，这也导致 $\frac{\nabla r_0}{r_0} + \sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i} = 0$
11. 令 $b_{0,k} \leftarrow \log(\beta_{0,k}) - a_{0,k}^T x^*$，对于 $k = 1, ..., K_0$
12. 容易证明 $x = 0$ 是一个严格可行点。
13. 在射线 $x(t) = x^* + t(0 - x^*)$ 中，搜索 $t_0 > 0$ 使得 $f_0(x(t_0)) = p^* + \delta$，则 $x_0 = x(t_0)$ 是一个具有对偶间隙 $\delta$ 的可行起始点
```

**图 11.3.** 展示使用障碍法求解几何规划进展的实验结果

**(a)** 对偶间隙与累积牛顿步数的关系

**(b)** 累积牛顿步数与 $\mu$ 的关系

![](img/b015cc96619af130165835e8cb024601_65_0.png)

![](img/b015cc96619af130165835e8cb024601_65_1.png)

更多关于在 Jupiter notebook 中进行实践的演示设置细节，可以从课程的 JupyterLab 网页访问：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.4 演示：求解几何规划中障碍法收敛性的进一步实验

在 [book-convex-2004] 中，讨论了一种使用障碍法求解几何规划的算法。凸形式的几何规划问题为

最小化 $f_0(x) = \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right)$
约束条件 $f_i(x) = \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right) \leq 0 \quad i = 1, ..., m$
其中 $x \in \mathbf{R}^n$。

在讨论中，分析了求解问题所需的总牛顿步数随参数 $\mu$ 的变化情况，并且从教材的图 11.6 可以看出，$\mu$ 越大，收敛速度似乎越快。

然而，收敛速度与最优点处的**有效约束数量**（记为 $L$）之间的关系并未被讨论。在本演示中，我们设计了进一步的实验，以可视化收敛速度与不同 $L$ 值之间的关系。

图 [10.4] 展示了实验结果，针对一个 $n = 50$，$m = 100$，$K_i = n = 50$（$i = 0, ..., m$）的几何规划问题，使用了不同的有效约束数量（即 $L$）。

图 11.4. 展示使用障碍法求解几何规划过程的实验结果

(a) 当 $L = 0$（即最优点处无有效约束）时，对偶间隙、衰减量、回溯线搜索后的步长与累积牛顿步数的关系。

(b) 当 $L = 25$（即最优点处前 25 个约束有效）时，对偶间隙、衰减量、回溯线搜索后的步长与累积牛顿步数的关系。

![](img/b015cc96619af130165835e8cb024601_66_0.png)

![](img/b015cc96619af130165835e8cb024601_66_1.png)

(c) 当 $L = 50$（即最优点处前 50 个约束有效）时，对偶间隙、衰减量、回溯线搜索后的步长与累积牛顿步数的关系。

(d) 当 $L = 75$（即最优点处前 75 个约束有效）时，对偶间隙、衰减量、回溯线搜索后的步长与累积牛顿步数的关系。

![](img/b015cc96619af130165835e8cb024601_66_2.png)

![](img/b015cc96619af130165835e8cb024601_66_3.png)

更多关于在 Jupyter notebook 中进行实践的演示设置细节，可以从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.5 演示：使用障碍法求解一族标准形式线性规划

在 [book-convex-2004] 中讨论了一族标准形式的线性规划，以探究所需总牛顿步数作为问题维度（即 $m$）的函数：

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b, \quad x \succeq 0 \end{aligned}$$
(11.8)

其中 $A \in R^{m \times n}$，$n = 2m$，且 $rank(A) = m$。

生成参数 $(A, b, c)$ 和初始起点 $x_0$ 的方法也在 [book-convex-2004] 中给出，此处重复如下。

**算法 14** 生成参数 $(A, b, c)$ 和初始起点 $x_0$ 的方法

1.  令 $A = [a_{i,j}]$，其中 $a_{i,j} \in \mathbf{N}(0, 1)$，即均值为零、方差为 1 的正态分布。
2.  令 $x^* = [x_j^*]$，其中 $x_j^* \in \mathbf{U}(0, 1)$，即 0 到 1 之间的均匀分布。
3.  令 $b \leftarrow Ax^*$。
4.  令 $\nu = [\nu_i]$，其中 $\nu_i \in \mathbf{N}(0, 1)$。
5.  令 $\lambda = [\lambda_j]$，其中 $\lambda_j \in \mathbf{U}(0, 1)$。
6.  令 $c = A^T \nu + \lambda$。
7.  使用 $t = 1$ 和初始点 $x^*$ 运行一次中心化步骤，得到中心路径上 $t = 1$ 且对偶间隙 $= m$ 的一个起点 $x_0$。

这样，
$$c^T x^* = \lambda^T x^* + \nu^T (Ax^*) = \lambda^T x^* + \nu^T b$$

其中 $x^* \in \{x | Ax = b, x \succeq 0\}$。最优性条件得到满足，因此 $x^*$ 是一个最优解。

由于 $\lambda \succeq 0$ 且 $x^* \succeq 0$，$c^T x^*$ 的下界为 $\nu^T b$。

然而，上述方法并未考虑线性规划解是否唯一，以及障碍法的数值实现是否稳健。最优解的稳健性和唯一性将为验证 Python 中障碍法的实现提供更多便利。

如果 $x^*$ 是方程 [10.8] 中线性规划问题的唯一可达最优点，将其表示为（忽略零的排序）
$$x^* = \begin{bmatrix} \vec{0}_l \\ \vec{\theta}_{n-l} \end{bmatrix}$$

其中 $\vec{\theta}_{n-l} \succ 0$，$0 \le l \le n$。令 $A = [A_{1,l}; A_{2,n-l}]$，则 $Ax^* = b$ 变为 $A_{2,n-l} \vec{\theta}_{n-l} = b$。如果 $n - l > m$，那么在 $A_{2,n-l}$ 的零空间中，围绕 $\vec{\theta}_{n-l}$ 的一个维度为 $n - l - m$ 的小球也是 $Ax = b$ 的可行解。除非 $c$ 与该小球正交，否则 $x^*$ 不会是最优解。如果 $c$ 与该小球正交，那么该小球内的任何点也是最优解，这与 $x^*$ 是唯一的假设相矛盾。

因此，要获得唯一的最优点，需要满足
$$n - l \le m \quad \text{即} \quad l \ge n - m$$

在本演示中，使用一种改进的算法（算法 [15]）来构造线性规划参数 $A, b, c$，使得可行集 $\{x | Ax = b, x \succeq 0\}$ 有界，并且方程 [10.8] 中的线性规划有下界。有界的原因将在下文解释：

在算法 Alg. [14] 中，$c$ 被选为
$$c = A^T \nu + \lambda$$

因此
$$c^T x = \lambda^T x + \nu^T b$$

进而，
$$c^T x = \lambda^T x + \nu^T b + \sigma x$$
其中 $\sigma$ 是一个在任何可能方向上的小随机误差向量。如果 $x \in \{x | Ax = b, x \succeq 0\}$ 是无界的，那么 $\sigma x$ 也可能在某些概率下无界，导致线性规划问题收敛失败（注意收敛失败的概率取决于 $\sigma$ 和 $x$ 的方向）。为了防止这种风险，在算法 Alg. [15] 中，$A$ 的构造方式使得 $\{x | Ax = b, x \succeq 0\}$ 是有界的。

在演示中，令 $n = 2m, l = n - m = m$。下表总结了障碍法的算法参数：

| $\mu$ | $\alpha$ | $\beta$ | $\epsilon$：中心化步骤的停止准则 $\lambda^2/2 \le \epsilon$ | $\eta$：外迭代的停止准则 |
| :---: | :---: | :---: | :---: | :---: |
| 100 | 0.01 | 0.5 | $10^{-5}$ | $10^{-6} \times m$，即完成三次外迭代后 |

在实验中，为了在 $n$ 高达 500 时仍能完成三次外迭代，病态 KKT 矩阵的阈值为
$$\kappa(H_{KKT}) \ge 10^{30}$$
注意在数值实验中，牛顿法中的 KKT 矩阵为
$$H_{KKT} = \begin{bmatrix} diag[\frac{1}{x^2}] & A^T \\ A & 0 \end{bmatrix}$$

如果令 $B = (-A)diag[x^2]$，则
$$\begin{bmatrix} I_n & 0 \\ B & I_m \end{bmatrix} H_{KKT} \begin{bmatrix} I_n & B^T \\ 0 & I_m \end{bmatrix} = \begin{bmatrix} diag[\frac{1}{x^2}] & 0 \\ 0 & -Adiag[x^2]A^T \end{bmatrix}$$
$H_{KKT}$ 的条件数为
$$\kappa(H_{KKT}) \approx \frac{max_j \{1/x_j^2\}}{min_j \{a_j^T x_j^2 a_j\}}$$

当 $x$ 趋近于 $x^*$ 时，某些元素 $x_j$ 趋近于零（如果 $l > 0$），上述条件数会很大，导致 KKT 矩阵病态。
进一步注意，$x_{nt}$ 是从 KKT 系统计算得出的
$$(\nabla^2 f)x_{nt} + A^T w = -\nabla f \quad Ax_{nt} = 0$$
或，
$$x_{nt}^T(\nabla^2 f)x_{nt} + (Ax_{nt})^T w = -x_{nt}^T \nabla f$$

理论上，$Ax_{nt} = 0$，然而，由于数值量化误差，$(Ax_{nt})^T w$ 不再为零，并且可能为负，导致 $x_{nt}^T(\nabla^2 f)x_{nt} \ne -x_{nt}^T \nabla f$，甚至更糟的是 $x_{nt}^T \nabla f > 0$，即 $x_{nt}$ 不是负梯度方向，而是正梯度方向！在这种情况下，在回溯线搜索中，
$$t = min_k \{t = \beta^k | f(x + tx_{nt}) \le f(x) + \alpha t x_{nt} \nabla f\}$$
在某些牛顿迭代中，得到的步长 $t$ 非常接近 0；即得到的 $x$ 以微小的步长蹒跚前行，直到再次找到正梯度方向。
图 [10.5] 展示了三个问题实例（维度 m=5, 50, 500, 1000）的对偶间隙与迭代次数关系的实验结果。

## 算法 15 一种改进的生成参数 $(A, b, c)$ 和初始点 $x_0$ 的方法，该方法具有唯一最优解和有界可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$

1: 输入：$n - m \le l \le m$ 和 $l$（因为，对于唯一最优解，要求 $n - m \le l \le n$；对于有界可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$，要求 $l \le m$（这将在后续步骤中看到））

2: 生成 $x^* = \begin{bmatrix} \vec{0}_l \ \vec{\theta}_{n-l} \end{bmatrix}$，其中 $\vec{\theta}_{n-l} \in \mathbf{U}[0, 1]^{n-l}$

3: 生成 $\lambda = \begin{bmatrix} \vec{\zeta}_l \ \vec{0}_{n-l} \end{bmatrix}$，其中 $\vec{\zeta}_l \in \mathbf{U}[0, 1]^l$

4: **对于** $i$ 从 1 到 $n - l$ **执行**

5: 令 $d_i \leftarrow \begin{bmatrix} \vec{\xi}_{l,i} (\in \mathbf{U}(0, 1)^l) \ \vec{0}_{i-1} \ -0.5 * x^*[l + i] \ \vec{0}_{n-l-i} \end{bmatrix}$

6: 令 $x_{e,i} \leftarrow x^* + d_i$

7: **结束循环**

这样，$\{d_i\}, i = 1, ..., n - l$ 是线性无关的；并且 $\{x|x^* + \sum_{i=1}^{n-l} w_i d_i \succeq 0\}$ 是有界的（至少由 $-\frac{2(n-l)}{min(\xi_{l,i})} \le w_i \le 2$ 界定）

8: 令 $B = [d_1, d_2, ..., d_{n-l}]$，并计算满足 $N_B \times B = \vec{0}_{l \times (n-l)}$ 的 $N_B$，即 $\mathcal{R}(B) \perp \mathcal{R}(N_B^T)$，或 $\mathcal{R}(B) = \mathcal{N}(N_B)$

9: 从 $N_B$ 中选择 $l$ 个行向量，再加上任意其他 $m - l$ 个（要求 $m \ge l$）线性无关的行向量（记为 $D$），以创建秩为 $m$ 的 $A = \begin{bmatrix} N_B \ D \end{bmatrix}$。

这样，$Ad_i = 0, i = 1, 2, ..., n - l$，并且 $A$ 的零空间 $\mathcal{N}(A)$ 将满足：

$\mathcal{N}(A) \subseteq \mathcal{N}(N_B) = \mathcal{R}(B) = \{x|x = \sum_{i=1}^{n-l} w_i d_i\}$

（$\mathcal{N}(A) \subseteq \mathcal{N}(N_B)$ 是因为，任何满足 $Ay = 0$ 的 $y$ 也必须满足 $N_B y = 0$）

以 $l = m, n = 2m$ 为例，$A = N_B$，且 $rank(A) = m$。

10: 令 $b \leftarrow Ax^*$

这样，$\{x|Ax = b, x \succeq 0\} = \{x^* + y|Ay = 0, x^* + y \succeq 0\} \subseteq \{x|x^* + \sum_{i=1}^{n-l} w_i d_i \succeq 0\}$ 也是有界的。

11: 令 $x_0 = \frac{1}{n-l} \sum_{i=1}^{n-l} (x_{e,i})$

这样，$x_0 \succeq 0$ 且 $Ax_0 = \frac{1}{n-l} \sum_{i=1}^{n-l} Ax_{e_i} = \frac{1}{n-l} \sum_{i=1}^{n-l} (Ax^* + Ad_i) = b$（由于 $Ax^* = b, Ad_i = 0$）

12: 令 $\nu \leftarrow \mathbf{N}(0, 1)^m$

13: 令 $c \leftarrow \lambda - A^T \nu$

## 图 11.5. 使用障碍法求解一族标准形式线性规划问题的实验结果

(a) 不同维度标准形式线性规划问题的障碍法收敛性，显示对偶间隙、递减量、牛顿步长与累积牛顿步数的关系

![](img/b015cc96619af130165835e8cb024601_71_0.png)

(b) 求解标准形式线性规划问题所需的平均牛顿步数

![](img/b015cc96619af130165835e8cb024601_71_1.png)

更多关于在 Jupiter notebook 中进行实践的演示设置细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.6 演示：第一阶段方法比较的进一步实验

在 [book-convex-2004] 中，讨论了两种第一阶段方法。第一种是基本方法，采用以下形式的不可行性“最大值”，

$$\begin{aligned} \text{最小化} \quad & s \\ \text{约束条件} \quad & f_i(x) \leq s \quad , i = 1, ..., m \\ & Ax = b \end{aligned}$$ (11.9)

另一种方法是采用以下形式的不可行性“求和”，

$$\begin{aligned} \text{最小化} \quad & 1^T s \\ \text{约束条件} \quad & f_i(x) \leq s_i \quad , i = 1, ..., m \\ & Ax = b \\ & s \succeq 0 \end{aligned}$$ (11.10)

在此演示中，将这两种第一阶段方法应用于一个维度为 $m = 1000, n = 50$ 的不可行不等式组 $Ax \preceq b$。

应用这两种方法后，可行性问题等价于以下具有不同 $\tilde{A}, \tilde{b}, \tilde{c}$ 的线性规划问题，

$$\begin{aligned} \text{最小化} \quad & \tilde{c}^T x \\ \text{约束条件} \quad & \tilde{A}x \preceq \tilde{b} \end{aligned}$$ (11.11)

其中，对于第一种方法，

$$\begin{aligned} \tilde{A} & \leftarrow \begin{bmatrix} A & -1_m \end{bmatrix} \\ \tilde{b} & \leftarrow b \\ \tilde{c} & \leftarrow \begin{bmatrix} 0_n \\ 1 \end{bmatrix} \end{aligned}$$

对于第二种方法，

$$\begin{aligned} \tilde{A} & \leftarrow \begin{bmatrix} A & -\mathbf{I}_m \\ 0_{m \times n} & -\mathbf{I}_m \end{bmatrix} \\ \tilde{b} & \leftarrow \begin{bmatrix} b \\ 0_m \end{bmatrix} \\ \tilde{c} & \leftarrow \begin{bmatrix} 0_n \\ 1_m \end{bmatrix} \end{aligned}$$

为了构造一组不可行不等式 $Ax \preceq b$，可以应用择一定理。考虑线性不等式组 $Ax \preceq b$，其强择一不等式组为，

$$\lambda \succeq 0, \quad A^T \lambda = 0, \quad b^T \lambda < 0$$ (11.12)

因此，可以生成满足强择一不等式组的 $A, b$。

图 11.6 是实验结果，显示了 1000 个不可行不等式 $a_i^T x \leq b_i$ 的不可行性 $b_i - a_i^T x$ 的经验累积概率函数。

## 图 11.6. 两种第一阶段方法的比较结果

![](img/b015cc96619af130165835e8cb024601_73_0.png)

更多关于在 Jupiter notebook 中进行实践的演示设置细节，可从课程的 JupyterLab 网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.7 演示：使用基本第一阶段方法求解一族线性可行性问题的进一步实验

在 [book-convex-2004] 中，基本第一阶段方法被应用于一族线性可行性问题，以评估检测可行性所需的牛顿步数，或证明非常接近可行与不可行边界的问题的不可行性。

$$Ax \preceq b + \gamma \Delta b \quad (11.13)$$

其中 $A \in \mathbf{R}^{m \times n}$，且 $m > n$。根据择一定理，式 11.13 的强择一为

$$\lambda \succeq 0, \quad A^T \lambda = 0, \quad (b + \gamma \Delta b)^T \lambda < 0 \quad (11.14)$$

问题参数 $A, b, \Delta b$ 在以下算法中构造，使得：

- 如果 $\gamma > 0$，则式 11.14 不可行，因此式 11.13 可行。
- 如果 $\gamma < 0$，则式 11.14 可行，因此式 11.13 不可行。

### 算法 16 生成参数 $(A, b, \Delta b)$ 的过程

1: 令 $\lambda \in \mathbf{U}(0, 1)^m$

2: 在 $\lambda$ 的零空间中，即 $\mathcal{N}(\lambda)$（其维度为 $m - 1$），选择 $n$ 个基作为 $A$ 的列向量，使得 $A \in \mathbf{R}^{m \times n}$ 且 $A^T \lambda = 0$

3: 随机选择 $b \in \mathcal{R}(A)$，即对于任意 $y \in \mathbf{R}^n$，$b = Ay$。这样，$b \in \mathcal{R}(A) \perp \mathcal{N}(A^T) \ni \lambda$，因此，$b \perp \lambda$，$b^T \lambda = 0$

4: 选择 $\Delta b = Az + \mathbf{1}$，其中 $z$ 为任意 $\mathbf{R}^n$ 中的向量。这样，$\gamma \Delta b^T \lambda = \gamma \mathbf{1}^T \lambda$。当 $\gamma > 0$ 时，式 11.14 总是不可行；当 $\gamma < 0$ 时，式 11.13 总是可行。

对于每个 $\gamma$，基本第一阶段方法是求解以下线性规划：

$$\begin{aligned} \text{最小化} \quad & s \\ \text{约束条件} \quad & Ax \preceq \hat{b} + s\mathbf{1} \end{aligned} \quad (11.15)$$

其中，$\hat{b} = b + \gamma \Delta b$。

其对偶问题为

$$\begin{aligned} \text{最大化} \quad & -\hat{b}^T \lambda \\ \text{约束条件} \quad & A^T \lambda = 0 \\ & \mathbf{1}^T \lambda = 1 \\ & \lambda \succeq 0 \end{aligned} \quad (11.16)$$

当使用障碍法对任意 $t$ 求解 11.15 时，是通过牛顿法求解以下凸优化问题，

$$\text{最小化} \quad ts - \sum_i \log(s + \hat{b}_i - a_i^T x) \quad (11.17)$$

可以证明，如果 $(x^*(t), s^*(t))$ 是式 11.17 的最优解，那么

$$\lambda^*(t) = \frac{1}{t(s + \hat{b}_i - a_i^T x)}$$

是式 11.16 的对偶可行解，因此，$-\hat{b}^T \lambda^*(t)$ 是 $s$ 的下界，可用于不可行性检测。

检测式 11.13 可行性或不可行性的算法总结在算法 17 中，图 11.7 是 $m = 200, n = 100$ 时的仿真结果。

## 算法 17 检测方程 [10.13] 可行性或不可行性的算法

```
1: for t=t_0\beta^K, K = 0, 1, ..., N - 1 do
2:     Solve the convex problem in Equ. [10.17] by Newton method, to get the optimal solution (x^*(t), s^*(t))
3:     Let \lambda^*(t) = \frac{1}{t(s^*(t) + \hat{b}_i - a_i^T x^*(t))}
4:     If s^*(t) < -\zeta, then Equ. [10.13] is feasible; break
5:     Else if -\hat{b}^T \lambda^*(t) > \zeta, then Equ. [10.13] is infeasible; break
6: end for
```

图 11.7. 检测可行性或不可行性所需牛顿迭代次数的实验结果

![](img/b015cc96619af130165835e8cb024601_75_0.png)

![](img/b015cc96619af130165835e8cb024601_75_1.png)

![](img/b015cc96619af130165835e8cb024601_75_2.png)

更多关于在 Jupiter notebook 中进行实践的演示设置详情，可访问课程的 JupyterLab 网页：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb.

## 11.8 演示：使用不可行初始点牛顿法进行可行性检测的进一步实验

在 [book-convex-2004] 中，不可行初始点牛顿法被应用于以下问题集，以检测 $Ax < b + \gamma \Delta b$ 的可行性：

$$\begin{aligned} \text{minimize} \quad & -\sum_{i=1}^{m} \log s_i \ \text{subject to} \quad & Ax + s = b_0 + \gamma \Delta b \end{aligned}$$ (11.18)

其中 $A \in \mathbf{R}^{m \times n}$。问题参数 $A, b_0, \Delta b$ 的选择方式是：当 $\gamma > 0$ 时，$Ax < b_0 + \gamma \Delta b$ 可行；当 $\gamma < 0$ 时，$Ax < b_0 + \gamma \Delta b$ 不可行。

请参考先前关于如何构造 $A, b_0, \Delta b$ 的演示。

令 $\hat{A} = [A, I_m]$，$\hat{x} = [x; s]$，并令 $b = b_0 + \gamma \Delta b$，则问题可改写为标准形式：

$$\begin{aligned} \text{minimize} \quad & -\sum_{i=1}^{m} \log s_i \ \text{subject to} \quad & \hat{A}\hat{x} = b \end{aligned}$$ (11.19)

在此演示中，进行了进一步的实验，以可视化不可行初始点方法在不同问题维度（即 $m$ 和 $n$）下的行为。

在实验中，

$$\alpha = 0.01, \beta = 0.9, x^{(0)} = 0, s^{(0)} = \mathbf{1}, \nu^{(0)}$$

在完成不可行初始点牛顿法的回溯线搜索后，一旦 $t$ 等于 1，牛顿迭代将停止，因为原始残差为零，即检测到了可行性。

图 [10.8] 是 $\gamma > 0$ 时的模拟结果。

**图 11.8.** 实验结果：检测到可行性之前累积的牛顿迭代次数与 $\gamma$ 的关系

![](img/b015cc96619af130165835e8cb024601_76_0.png)

更多关于在 Jupiter notebook 中进行实践的演示设置详情，可访问课程的 JupyterLab 网页：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb.

## 11.9 演示：使用内点法求解 SOCP 的进一步实验

在 [book-convex-2004] 中，内点法被用于求解以下 SOCP 问题：

$$\begin{aligned} \text{minimize} \quad & f^T x \ \text{subject to} \quad & \begin{pmatrix} A_i x + b_i \ c_i^T x + d_i \end{pmatrix} \succeq_K 0 \quad i = 1, 2, ..., m \end{aligned}$$ (11.20)

其中 $A_i \in R^{p \times n}$，$b_i \in R^p$，$x \in R^n$，$K$ 是欧几里得范数锥（即二阶锥）中的广义不等式。

$$K = \{(x, t) \in R^{n+1} \| \|x\|_2 \le t\}$$

其中 $K$ 是自对偶锥，即 $K^* = K$。

其拉格朗日对偶函数为

$$L(x, w, z) = f^T x - \sum_{i=1}^m \begin{pmatrix} z_i \ w_i \end{pmatrix}^T \begin{pmatrix} A_i x + b_i \ c_i^T x + d_i \end{pmatrix}$$

其中 $\begin{pmatrix} z_i \ w_i \end{pmatrix} \in K^* = K$。

最优性条件为

$$\nabla_x L = 0 \quad \Rightarrow \quad f = \sum_{i=1}^m A_i^T z_i + w_i c_i$$

$$\begin{pmatrix} z_i \ w_i \end{pmatrix}^T \begin{pmatrix} A_i x + b_i \ c_i^T x + d_i \end{pmatrix} = 0 \quad \Rightarrow \quad \begin{pmatrix} z_i \ w_i \end{pmatrix} = 0 \text{ or } \begin{pmatrix} A_i x + b_i \ c_i^T x + d_i \end{pmatrix} = 0, i = 1, 2, ..., m$$

$$\begin{pmatrix} A_i x + b_i \ c_i^T x + d_i \end{pmatrix} \in K$$

$$\begin{pmatrix} z_i \ w_i \end{pmatrix} \in K^* = K$$

生成最优值为 $p^* = 1$ 的问题参数 $A, b, c, d$ 的步骤列于算法 [18] 中。

内点法的初始点可以通过求解第一阶段可行性问题得到：

$$\begin{aligned} \text{minimize} \quad & s \ \text{subject to} \quad & \|A_i x + b_i\|_2 \le s + (c_i^T x + d_i) \end{aligned}$$

这也是一个 SOCP 问题，其中

$$\begin{aligned} \hat{A}_i &= [A_i, 1_{p \times 1}] \ \hat{b}_i &= b_i \ \hat{c}_i &= [c_i, 1] \ \hat{d}_i &= d_i \end{aligned}$$

相应的对偶问题为

$$\begin{aligned} \text{maximize} \quad & \sum_{i=1}^m \hat{b}_i^T \hat{z}_i + \hat{d}_i \hat{w}_i \ \text{subject to} \quad & \sum_{i=1}^m (\hat{A}_i^T \hat{z}_i + \hat{c}_i \hat{w}_i) = f \ & \|\hat{z}_i\|_2 \le \hat{w}_i \quad i = 1, 2, ..., m \end{aligned}$$

## 算法 18 生成最优值为 $p^* = 1$ 的参数 $A, b, c, d$ 的步骤

- 1: 在 $m$ 个不等式约束中确定 $k$ 个为起作用约束，$k < m$，实际上，$k$ 可以取 $ceil(n/(p+1))$（稍后解释）
- 2: 随机生成 $x^* \in \mathbb{N}(0, 1)^n$（即正态分布）
- 3: 对于 $i = 1, 2, ..., k$，选择 $A_i, b_i, c_i, d_i$ 以满足
$$A_i x^* + b_i = c_i^T x^* + d_i = 0$$
- 4: 对于 $i = 1, 2, ..., k$，随机生成 $(z_i, w_i) \in K^* = K$
- 5: 对于 $i = k, k+1, ..., n$，随机生成 $A_i, b_i, c_i, d_i$ 以满足
$$(A_i x^* + b_i, c_i^T x^* + d_i) \in K$$
- 6: 对于 $i = k, k+1, ..., n$，令 $(z_i, w_i) = 0$
- 7: 令 $f = \sum_{i=1}^m A_i^T z_i + w_i c_i$
- 8: 令 $s = f^T x^*$，如果 $s < 0$，重复上述步骤重新生成 $A, b, c, d, w, z$，直到 $s > 0$
- 9: 缩放 $z, w$ 和 $f$，使得 $f^T x^* = p^* = 1$

因此，在通过内点法求解第一阶段可行性问题时，根据（参考教科书中的例 11.8），中心路径上的点

$$\hat{z}_i^*(t) = -\frac{2}{t\hat{\alpha}_i}(\hat{A}_i \hat{x}^*(t) + \hat{b}_i) \quad \hat{w}_i^* = \frac{2}{t\hat{\alpha}_i}(\hat{c}_i^T \hat{x}^*(t) + \hat{d}_i)$$

其中 $\hat{\alpha}_i = (\hat{c}_i^T \hat{x}^*(t) + \hat{d}_i)^2 - \| \hat{A}_i \hat{x}^*(t) + \hat{b}_i \|_2^2$ 是严格对偶可行的，并且可用于在求解第一阶段可行性问题时检测不可行性。

以下解释了为什么在算法 [18] 中选择 $k = ceil(n/(p+1))$。

在内点法求解方程 [10.20] 中的 SOCP 问题时，相应的对数障碍函数为

$$\phi(x) = -\sum_{i=1}^m \log((c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2)$$

$\phi(x)$ 的梯度和海森矩阵可以相应计算。

$$\nabla \phi(x) = -\sum_{i=1}^m \frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2}$$
$$\nabla^2 \phi(x) = -\nabla \sum_{i=1}^m \frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2} = -(\nabla_{part1}^2 + \nabla_{part2}^2)$$

其中

$$\nabla_{part1}^2 = \sum_{i=1}^m \frac{2c_i c_i^T - 2A_i^T A_i}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2}$$
$$\nabla_{part2}^2 = -\sum_{i=1}^m \frac{4((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))^T}{((c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2)^2}$$

在 $\nabla_{part1}^2$ 中，对于那 $k$ 个起作用的不等式约束，$c_i^T x + d_i \to 0$ 且 $\|A_i x + b_i\| \to 0$，每个约束贡献 $p+1$ 个维度（记住 $A_i \in \mathbb{R}^{p \times n}$，且 $c_i c_i^T$ 是一个额外的维度），因此将有 $k \times (p+1)$ 个主导向量。为了使 $\nabla_{part1}^2$ 为正，最好满足 $k \times (p+1) \ge n$，因此 $k$ 的一个更好选择是 $ceil(n/(p+1))$，以获得更好的数值鲁棒性。

图 [10.9] 是实验结果，其中 $n = m = 50, p = 5$。

## 图 11.9. 实验结果

(a) SOCP 内点法的进展，显示了对偶间隙、牛顿衰减、牛顿步长、$f_0 - p^*$、$abs(f_0(x) + \frac{\phi(x)}{t})$ 与累积牛顿步数的关系

![](img/b015cc96619af130165835e8cb024601_79_0.png)

(b) 对于一个小型 SOCP，参数 $\mu$ 选择的权衡。

![](img/b015cc96619af130165835e8cb024601_79_1.png)

更多关于在 Jupiter notebook 中进行实践的演示设置详情，可访问课程的 JupyterLab 网页：

https://wuzhuchun.club:9091/lab/tree/welcome.ipynb.

## 11.10 演示：使用内点法求解小型SDP的进一步实验

在[book-convex-2004]中，内点法被用于求解以下SDP问题：

$$\begin{aligned} \text{minimize} \quad & c^T x \\ \text{subject to} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0 \end{aligned}$$ (11.21)

其中 $x \in R^n$，且 $F_i \in S^p$，$G \in S^p$。本演示将更详细地解释如何进行实验以求解上述SDP问题。

其对偶问题为（参考教材中的例11.9），

$$\begin{aligned} \text{maximize} \quad & \text{tr}(GZ) \\ \text{subject to} \quad & \text{tr}(F_i Z) + c_i = 0 \quad i = 1, 2, ..., n \\ & Z \succeq 0 \end{aligned}$$ (11.22)

上述SDP问题的最优性条件是，存在 $x^*, Z^*$ 满足

$$c + \begin{bmatrix} \vdots \\ \text{tr}(Z^* F_i) \\ \vdots \end{bmatrix} = 0, \quad F(x^*) \preceq 0, \quad Z^* \succeq 0, \quad \text{tr}(Z^* F(x^*)) = 0$$ (11.23)

这要求要么 $Z^* = 0$，要么 $F(x^*) = 0$。然而，如果 $Z^* = 0$，则 $c = 0$，问题变得平凡。在实验中，假设 $F(x^*) = 0$。

问题参数 $c, F, G$ 按照以下程序[19]生成，以确保问题是严格原始可行和对偶可行的，并且最优值为 $p^* = 1$。

**算法 19** 生成参数 $(c, F, G, x^*, Z^*, p^* = 1)$ 和初始点 $x_0$ 的程序

1.  随机生成 $x^* \in \mathbf{N}(0, 1)^n$（即正态分布）
2.  对于 $i = 1, ..., n - 1$，随机生成 $F_i \in S^p$
3.  随机生成 $\Delta_x \in \mathbf{N}(0, 1)^n$，以及一个负定矩阵 $R \in S^p_-$
4.  通过满足 $\Delta_{x,1} F_1 + \Delta_{x,2} F_2 + ... + \Delta_{x,n} F_n = R$ 来确定 $F_n$
5.  通过满足 $F(x^*) = x_1^* F_1 + x_2^* F_2 + ... + x_n^* F_n + G = 0$ 来确定 $G$。这样，对于任意 $Z$，$\text{tr}(Z F(x^*)) = 0$。
6.  确定 $x_0 \leftarrow x^* + \Delta_x$。这样，$F(x_0) = F(x^*) + R \prec 0$，因此 $x_0$ 是一个严格可行点。
7.  随机生成 $Z^* \in S^p_+$ 满足 $\text{tr}(Z^* G) > 0$，然后缩放 $Z^*$ 以满足 $\text{tr}(Z^* G) = p^*$。注意，可能需要重复生成 $G$ 和 $Z^*$ 的上述步骤几次，直到它们满足 $\text{tr}(Z^* G) > 0$。
8.  通过满足 $c + \begin{bmatrix} \vdots \\ \text{tr}(Z^* F_i) \\ \vdots \end{bmatrix} = 0$ 来确定 $c$

在内点法中，对数障碍函数为 $\phi(x) = -\log \det (-F(x))$。其梯度为

$$\nabla \phi(x) = \begin{bmatrix} \vdots \\ \text{tr}(-F(x)^{-1} F_i) \\ \vdots \end{bmatrix}$$ (11.24)

其海森矩阵 $\nabla^2 \phi(x)$ 通过利用以下近似计算：

$$(Y + \Delta Y)^{-1} \approx Y^{-1} - Y^{-1} \Delta Y Y^{-1}$$

则，
$$-F(x + \Delta x_j \vec{e}_j)^{-1} = [-F(x) - \Delta x_j F_j]^{-1} \approx -F(x)^{-1} - (-F(x))^{-1}(-\Delta x_j F_j)(-F(x))^{-1}$$

并且，
$$\text{tr}(-F(x + \Delta x_j \vec{e}_j)^{-1} F_i) \approx \text{tr}(-F(x)^{-1} F_i) + (\Delta x_j) \text{tr}((-F(x)^{-1}) F_j (-F(x)^{-1}) F_i)$$

因此，
$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{\text{tr}(-F(x + \Delta x_j \vec{e}_j)^{-1} F_i) - \text{tr}(-F(x)^{-1} F_i)}{\Delta x_j} = \text{tr}((-F(x)^{-1}) F_j (-F(x)^{-1}) F_i)$$

内点法实现中的另一个风险是 $\phi(x) = -\log \det (-F(x))$ 的数值计算。在Python中，当 $n$ 达到100或200时，$\det(-F(x))$ 可能高达 $10^{300}$ 或低至 $10^{-300}$，这在Python中会导致溢出。当Python中发生溢出时，$\phi(x)$ 将变为 $inf$，牛顿迭代将无法收敛。

缓解此风险的一种方法是，如果 $\phi(x)$ 为 $inf$，则首先将 $-F(x)$ 缩放 $\beta$（例如，$\beta = 2^k$ 或 $\beta = 0.5^k$），然后重新计算 $\phi(x)$。

图11.10是实验结果，其中 $n = p = 100$，$\alpha = 0.01$，$\beta = 0.5$，$\mu = 5, 50, 100$。

**图11.10.** 实验结果 - 内点法求解小型SDP的进展，显示了对偶间隙、牛顿衰减量、牛顿步长、$f_0 - f_p (f_p = p^*)$ 与累积牛顿步数的关系

![](img/b015cc96619af130165835e8cb024601_81_0.png)

更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.11 演示：使用内点法求解小型SDP的进一步实验 – II（续）

在[book-convex-2004]中，内点法被用于求解以下SDP问题：

$$\begin{aligned} \text{minimize} \quad & c^T x \\ \text{subject to} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0 \end{aligned}$$ (11.25)

其中 $x \in R^n$，且 $F_i \in S^p, G \in S^p$。

如[book-convex-2004]中所讨论，上述SDP问题的阶段一可行性问题为

$$\begin{aligned} \text{minimize} \quad & s \\ \text{subject to} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \end{aligned}$$ (11.26)

这也是一个SDP问题，其中

$$\begin{aligned} \hat{c} &= \begin{bmatrix} \mathbf{0}_n \\ 1 \end{bmatrix} \\ \hat{F} &= R(x, s) \\ \hat{F}_i &= F_i, i = 1, 2, ..., n \\ \hat{F}_{n+1} &= -\mathbf{I}_{p \times p} \\ \hat{G} &= G \end{aligned}$$

然而，上述可行性问题可能无界，因为 $s \to -\infty$。可行性问题的一个变体是

$$\begin{aligned} \text{minimize} \quad & s \\ \text{subject to} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \\ & s \ge s_{min} \\ & x_i^2 \le M^2, i = 1, 2, ..., n \end{aligned}$$ (11.27)

相应地，对数障碍函数及其梯度和海森矩阵为

$$\begin{aligned} \phi_{feas}(x, s) &= \phi_1(x, s) + \phi_2(x, s) + \phi_3(x, s) \\ \nabla_{feas}(x, s) &= \nabla \phi_1(x, s) + \nabla \phi_2(x, s) + \nabla \phi_3(x, s) \\ \nabla^2_{feas}(x, s) &= \nabla^2 \phi_1(x, s) + \nabla^2 \phi_2(x, s) + \nabla^2 \phi_3(x, s) \end{aligned}$$ (11.28)

其中

$$\begin{aligned} \phi_1(x, s) &= -\log \det(-R(x, s)) \\ \phi_2(x, s) &= -\log(s - s_{min}) \\ \phi_3(x, s) &= -\sum_{i=1}^n \log(M^2 - x_i^2) \end{aligned}$$ (11.29)

在使用内点法（使用 $\mu = 50$）求解阶段一可行性问题时，起始点为

$$(x_{feas,0}, s_{feas,0}) = (\vec{0}, \hat{s})$$

其中 $\hat{s} = \max(\text{eig}(G)) + 1$。在求解可行性问题期间，一旦发现 $s < 0$，可行性问题将终止。

图11.11是实验结果。请注意，在求解可行性问题时，衰减量 $\lambda^2$ 在 $t = 1$ 时（即首次到达中心路径之前）并非总是递减的。在首次到达中心路径之后，衰减量 $\lambda^2$ 在后续的中心化步骤中将始终递减。

**图11.11.** 实验结果 - 内点法求解小型SDP的进展，显示了对偶间隙（包括阶段一可行性问题）、牛顿衰减量、牛顿步长、$f_0 - f_p(f_p = p^*)$ 与累积牛顿步数的关系

![](img/b015cc96619af130165835e8cb024601_83_0.png)

更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.12 演示：使用内点法求解小型SDP的进一步实验 – III（续）

在之前的实验中，内点法被用于求解以下SDP问题，其中问题参数 $c, F, G$ 的构造方式使得SDP问题是可行的。

$$\begin{aligned} \text{minimize} \quad & c^T x \\ \text{subject to} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0 \end{aligned}$$ (11.30)

其中 $x \in R^n$，且 $F_i \in S^p, G \in S^p$。

在本演示中，通过选择特殊的 $F, G$ 来模拟SDP问题不可行的进一步实验。

以下是关于如何创建不可行SDP问题的解释。

SDP问题的不等式系统为

$$\begin{aligned} \text{minimize} \quad & 0 \\ \text{subject to} \quad & F(x) \preceq 0 \end{aligned}$$ (11.31)

上述不等式系统的对偶函数为

$$\begin{aligned} g(Z) &= \inf_{x \in \mathbb{R}^n} \left( \sum_i x_i \text{tr}(ZF_i) + \text{tr}(ZG) \right) \\ &= \begin{cases} -\infty & \text{if any } \text{tr}(ZF_i) \neq 0 \\ \text{tr}(ZG) & \text{if all } \text{tr}(ZF_i) = 0 \end{cases} \end{aligned}$$ (11.32)

注意 $g(Z)$ 是齐次的，即如果存在 $Z \succeq 0, g(Z) > 0$，那么当 $\beta \to +\infty$ 时，$g(\beta Z) = \beta g(Z) \to 0$。

根据择一性定理，如果能找到 $Z$ 满足以下不等式系统，则问题(11.31)将是不可行的。

$$\text{tr}(ZF_i) = 0, i = 1, 2, ..., n; \quad \text{tr}(ZG) > 0; \quad Z \succeq 0$$ (11.33)

构造具有参数 $F_i, i = 1, 2, ..., n$ 和 $G$ 的不可行问题的算法如下算法[20]所示，

**算法 20** 为不可行SDP问题生成 $F, G$ 的程序

1.  随机生成 $Z \in S_{++}^p$
2.  生成 $F_i \in S^p$ 满足 $\text{tr}(ZF_i) = 0$，对于 $i = 1, 2, ..., n$
3.  重复生成 $G \in S^p$ 直到满足 $\text{tr}(ZG) > 0$

感兴趣的读者可以参考之前的演示，了解如何为可行的SDP问题构造 $F, G$。

在构造好 $F, G$ 后，将它们应用于以下问题中的标准阶段一可行性问题，

$$\begin{aligned} \text{minimize} \quad & s \\ \text{subject to} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \end{aligned}$$ (11.34)

这也是一个SDP问题，其中

$$
\begin{aligned}
\hat{c} &= \begin{bmatrix} \mathbf{0}_n \\ 1 \end{bmatrix} \\
\hat{n} &= n + 1 \\
\hat{F} &= R(x, s) \\
\hat{F}_i &= F_i, i = 1, 2, ..., n \\
\hat{F}_n &= -\mathbf{I}_{p \times p} \\
\hat{G} &= G
\end{aligned}
$$

其对偶问题（参考教材中的例11.9）为

$$
\begin{aligned}
\text{maximize} \quad & tr(\hat{G}\hat{Z}) \\
\text{subject to} \quad & tr(\hat{F}_i\hat{Z}) + \hat{c}_i = 0 \quad i = 1, 2, ..., \hat{n} \\
& \hat{Z} \succeq 0
\end{aligned}
$$

因此，矩阵 $\hat{Z}^*(t) = \frac{1}{t}(-F(x^*(t)))^{-1}$ 对于对偶问题是严格可行的，即第一阶段可行性问题中 $s$ 的一个下界是 $tr(\hat{G}\hat{Z}^*(t))$。在中心化步骤中，如果 $tr(\hat{G}\hat{Z}^*(t)) > 0$，则该SDP问题不可行，因此障碍法可以在达到收敛之前提前停止。

图11.12展示了在问题维度 $n = p = 100$ 时，检测可行性或不可行性所需的平均牛顿步数（包括初始中心化步骤）的实验结果比较。

**图11.12.** 实验结果 - 障碍法中检测SDP问题可行与不可行所需的平均牛顿迭代次数

![](img/b015cc96619af130165835e8cb024601_85_0.png)

更多关于在Jupyter notebook中进行实践的演示设置细节，可访问课程的JupyterLab网页：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)。

## 11.13 演示：使用障碍法求解一族SDP问题的进一步实验

在[book-convex-2004]中，障碍法被用于求解一族SDP问题

$$\begin{aligned} \text{minimize} \quad & 1^T x \\ \text{subject to} \quad & A + diag(x) \succeq 0 \end{aligned}$$ (11.35)

其中 $x \in R^n, A \in S^n$。

最优值的一个上界是

$$\bar{p} = -min(eig(A)) * n$$

最优值的一个下界是

$$\underline{p} = -max(eig(A)) * n$$

上述SDP问题可以重写为先前演示中的标准形式

$$\begin{aligned} \text{minimize} \quad & c^T x \\ \text{subject to} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0 \end{aligned}$$ (11.36)

其中

$$\begin{aligned} c &= 1_{n \times 1} \\ F_i : [F_i]_{k,l} &= \begin{cases} -1 & \text{if } k = l = i \\ 0 & \text{otherwise} \end{cases} \\ G &= -A \in S^n \end{aligned}$$ (11.37)

然后，可以应用第一阶段可行性问题的变体来获得一个严格可行点，作为障碍法的起始点。注意，在求解第一阶段可行性问题时，一旦 $s$ 降至零以下，中心化步骤即可停止。

$$\begin{aligned} \text{minimize} \quad & s \\ \text{subject to} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \\ & s \ge s_{min} \\ & x_i^2 \le M^2, i = 1, 2, ..., n \end{aligned}$$ (11.38)

在图11.13的第一个实验中，模拟了 $\mu = 20$ 且 $n = 5, 50, 100, 200$ 的问题。附图展示了达到最优值所需的迭代次数，不包括第一阶段可行性问题中的迭代。

在图11.14的第二个实验中，对 $n = [10, 20, ..., 90]$ 的问题进行了多次模拟。

**图11.13.** 实验结果 - 一个小规模SDP问题的障碍法进展，展示了对偶间隙、牛顿衰减量、牛顿步长、$f_0 - f_p(f_p = p^*)$ 与累计牛顿步数的关系

![](img/b015cc96619af130165835e8cb024601_87_0.png)

**图11.14.** 平均牛顿迭代次数与问题维度 $n$ 的关系

![](img/b015cc96619af130165835e8cb024601_87_1.png)

更多关于在Jupyter notebook中进行实践的演示设置细节，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.14 演示：使用原始-对偶内点法求解一个小规模线性规划问题的进一步实验

在[book-convex-2004]中，原始-对偶内点法被应用于以下不等式形式的线性规划问题，

$$\begin{aligned} \text{minimize} \quad & c^T x \\ \text{subject} \quad & Ax \preceq b \end{aligned}$$ (11.39)

其中 $A \in R^{m \times n}$。

在先前的演示中，有一种方法可以随机生成 $A, b, c$，使得问题具有严格的原始和对偶可行性，且最优值 $p^* = 1$。

原始-对偶内点法在此重述，

**算法21 原始-对偶内点法**

1: 给定如下形式的凸问题

$$\begin{aligned} \text{minimize} \quad & f_0(x) \\ \text{subject to} \quad & f_i(x) \leq 0 \quad i = 1, 2, ..., m \\ & Ax = b \end{aligned}$$ (11.40)

2: 给定满足 $f_1(x) < 0, ..., f_m(x) < 0, \lambda \succeq 0, \mu > 1, \epsilon_{feas} > 0, \epsilon > 0$ 的 $x$

3: 重复：

- 1. 通过设置 $t \leftarrow \mu m / \hat{\eta}$ 确定 $t$
- 2. 计算原始-对偶搜索方向 $\Delta y_{pd}$
- 3. 通过确定步长 $s > 0$ 并设置 $y \leftarrow y + s \Delta y_{pd}$ 进行线搜索和更新

直到 $\| r_{pri} \|_2 \leq \epsilon_{feas}, \| r_{dual} \|_2 \leq \epsilon_{feas}$ 且 $\hat{\eta} \leq \epsilon$

当将原始-对偶内点法应用于上述线性规划问题时，原始-对偶搜索方向 $\Delta y_{pd} = (\Delta x_{pd}, \Delta \lambda_{pd})$ 定义为以下方程的解，

$$H \begin{bmatrix} \Delta x_{pd} \\ \Delta \lambda_{pd} \end{bmatrix} = - \begin{bmatrix} \gamma_{dual} \\ \gamma_{cent} \end{bmatrix}$$ (11.41)

其中

$$\begin{aligned} H &= \begin{bmatrix} \nabla^2 f_0(x) + \sum_{i=0}^m \lambda_i \nabla^2 f_i(x) & Df(x)^T \\ -diag(\lambda)Df(x) & -diag(f(x)) \end{bmatrix} \\ f_0(x) &= c^T x \\ f(x) &= \begin{bmatrix} f_1(x) \\ f_2(x) \\ ... \\ f_m(x) \end{bmatrix} = \begin{bmatrix} a_1^T x - b \\ a_2^T x - b \\ ... \\ a_m^T x - b \end{bmatrix} = Ax - b \\ \nabla f_0(x) &= c \\ Df(x) &= \begin{bmatrix} \nabla f_1(x)^T \\ \nabla f_2(x)^T \\ ... \\ \nabla f_m(x)^T \end{bmatrix} = A \\ \nabla^2 f_0(x) &= \mathbf{0}_{n \times n} \\ \nabla^2 f_i(x) &= \mathbf{0}_{n \times n} \end{aligned}$$ (11.42)

经过一些计算，

$$H = \begin{bmatrix} \mathbf{0}_{n \times n} & A^T \\ -diag(\lambda)A & -diag(Ax - b) \end{bmatrix}$$
$$r_{dual} = c + A^T \lambda$$
$$r_{center} = -diag(\lambda)(Ax - b) - \frac{1}{t}\mathbf{1}_m$$

代理对偶间隙（$\hat{\eta}(x, \lambda)$）的计算以及步长的线搜索与[book-convex-2004]第11.7.3节中的描述相同。

图11.15是实验结果，其他问题参数为 $\mu = 8, \beta = 0.5, \epsilon=1\text{e-}8, \alpha = 0.01, m = 200, n = 100$，并且 $Ax^* = b$ 中活跃约束的数量不同，其中 $x^*$ 是最优解。

**图11.15.** 实验结果 - 代理对偶间隙、$r_{feas}$、$f_0(x)$ 的收敛速度

![](img/b015cc96619af130165835e8cb024601_89_0.png)

更多关于在Jupyter notebook中进行实践的演示设置细节，可访问课程的JupyterLab网页：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.15 演示：使用原始-对偶内点法求解几何规划问题的进一步实验

在[book-convex-2004]中，原始-对偶内点法被应用于以下凸形式的几何规划问题，

$$\begin{aligned} \text{minimize} \quad f_0(x) &= \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right) \\ \text{subject} \quad f_i(x) &= \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right), i = 1, 2, ..., m \end{aligned}$$ (11.44)

其中 $x \in R^n$。

令

$$\begin{aligned} \beta_{i,k} &= \exp \left( a_{i,k}^T x + b_{i,k} \right) \quad k = 1, ..., K_i \\ r_i &= \sum_{k=1}^{K_i} \beta_{i,k} \quad i = 0, ..., m \end{aligned}$$

则，

$$\begin{aligned} \nabla r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} \\ f_i(x) &= \log(r_i) \quad \nabla^2 r_i = \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} a_{i,k}^T \\ \nabla \beta_{i,k} &= \beta_{i,k} a_{i,k} \quad \nabla f_i(x) = \frac{1}{r_i} \nabla r_i \\ \nabla^2 \beta_{i,k} &= \beta_{i,k} a_{i,k} a_{i,k}^T \quad \nabla^2 f_i(x) = \frac{1}{r_i^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{r_i} \nabla^2 r_i \end{aligned}$$

注意，已证明：0 是 $\nabla^2 f_i(x)$ 的一个特征值（参见附录）。此特性可用于检查Python实现是否正确。

原始-对偶搜索方向通过以下公式计算

$$\begin{bmatrix} H_{0,0} & H_{0,1} \\ H_{1,0} & H_{1,1} \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \lambda_{pd} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{cent} \end{bmatrix}$$

其中

$$\begin{aligned} H_{0,0} &= \nabla^2 f_0(x) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(x) \\ H_{0,1} &= Df(x)^T \\ H_{1,0} &= -diag(\lambda) Df(x) \\ H_{1,1} &= -diag(f(x)) \\ r_{dual} &= \nabla f_0(x) + Df(x)^T \lambda \\ r_{cent} &= -diag(\lambda) f(x) - (1/t) \mathbf{1} \end{aligned}$$

且

$$\begin{aligned} f(x) &= \begin{bmatrix} f_1(x) \\ f_2(x) \\ \vdots \\ f_m(x) \end{bmatrix} \\ Df(x) &= \begin{bmatrix} \nabla f_1(x)^T \\ \nabla f_2(x)^T \\ \vdots \\ \nabla f_m(x)^T \end{bmatrix} \end{aligned}$$

生成具有最优值为1且起始点对偶间隙为10的模型参数$a, b$的方法已在前面的演示中描述。
在图10.16的实验结果中，$p^* = 0, m = 100, n = K = 50, \mu = 10, \alpha = 0.01, \beta = 0.5, \epsilon = 1e-4, \epsilon_{feas} = 1e-4$，起始点$x_0$处的对偶间隙为10。

**图11.16.** GP中原始-对偶内点法的收敛速度

![](img/b015cc96619af130165835e8cb024601_91_0.png)

## 附录

对于任意$y^T \in R^n$，
$$y^T \nabla^2 f_i(x)y = \frac{-1}{r_i^2}(y^T \nabla r_i)(\nabla r_i)^T y + \frac{1}{r_i} y^T (\nabla^2 r_i)y$$
$$= \frac{1}{r_i^2}(r_i y^T (\nabla^2 r_i)y - (y^T \nabla r_i)(\nabla r_i)^T y)$$
$$= \frac{1}{r_i^2} \left( \left( \sum_{k=1}^{K_i} \beta_{i,k} \right) \left( \sum_{k=1}^{K_i} \beta_{i,k} [y^T a_{i,k}] [a_{i,k}^T y] \right) - \left( \sum_{k=1}^{K_i} \beta_{i,k} [y^T a_{i,k}] \right)^2 \right)$$

令$z_{i,k} = y^T a_{i,k} \in R$，则
$$r_i^2 y^T \nabla^2 f_i(x)y = \left( \sum_{k=1}^{K_i} \beta_{i,k} \right) \left( \sum_{k=1}^{K_i} \beta_{i,k} z_{i,k}^2 \right) - \left( \sum_{k=1}^{K_i} \beta_{i,k} z_{i,k} \right)^2$$

当$k = 1, ..., K_i$时$z_{i,k} = 0$（即$y \perp a_{i,k}$），或者当$z_{i,k} = 1$时，上式可以达到零。
更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.16 演示：使用原始-对偶内点法求解一族线性规划的进一步实验

在[book-convex-2004]中，原始-对偶内点法被应用于以下不同维度的线性规划族，

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b, \quad x \succeq 0 \end{aligned}$$ (11.45)

其中$x \in R^n, A \in R^{m \times n}$

生成问题参数$A, b, c$的过程已在另一个演示中描述。本演示旨在实现原始-对偶内点法来求解上述线性规划族。

令

$$\begin{aligned} f_0(x) &= c^T x \\ f(x) &= -x \\ Df(x) &= -I_n \end{aligned}$$

原始-对偶搜索方向$\Delta y = (\Delta x, \Delta \lambda, \Delta \nu)$定义为以下方程的解

$$\begin{bmatrix} \nabla^2 f_0(x) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(x) & Df(x)^T & A^T \\ -diag(\lambda)Df(x) & -diag(f(x)) & 0 \\ A & 0 & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta \lambda \\ \Delta \nu \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{cent} \\ r_{pri} \end{bmatrix}$$

即

$$\begin{bmatrix} 0_{n \times n} & -I_n & A^T \\ diag(\lambda) & diag(x) & 0 \\ A & 0 & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta \lambda \\ \Delta \nu \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{cent} \\ r_{pri} \end{bmatrix}$$

且

$$\begin{aligned} r_{dual} &= \nabla f_0(x) + Df(x)^T \lambda + A^T \nu = c - \lambda + A^T \nu \\ r_{cent} &= -diag(f(x))f(x) - (1/t)\mathbf{1} = diag(\lambda)x - (1/t)\mathbf{1} \\ r_{pri} &= Ax - b \end{aligned}$$

图10.17是实验结果，参数如下。

$$\begin{aligned} m &= round(10^{1:0.1:3}) \\ n &= 2 * m \\ l &= n - m \\ \alpha &= 0.01 \\ \beta &= 0.5 \\ \epsilon &= 1e-8 \\ \epsilon_{feas} &= 1e-8 \\ \mu &= 10 \end{aligned}$$

**图11.17.** 实验结果 - 收敛速度（以牛顿迭代次数的平均值衡量）与不同维度的关系，其中$n = 2m$

![](img/b015cc96619af130165835e8cb024601_93_0.png)

更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.17 演示：使用障碍法求解一族线性规划的进一步实验

在[book-convex-2004]中，障碍法被用于求解标准形式的线性规划问题

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b \quad x \succeq 0 \end{aligned}$$ (11.46)

其中$A \in R^{m \times n}$。其中心化问题为

$$\begin{aligned} \text{最小化} \quad & t c^T x - \sum_{i=1}^n \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$ (11.47)

构造参数$A, b, c$的方法已在另一篇文章中描述。
如第11.8.1节所述，可以使用块消元法来求解由下式给出的牛顿方程

$$\begin{bmatrix} diag(x)^{-2} & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{nt} \\ \nu_{nt} \end{bmatrix} = \begin{bmatrix} -tc + diag(x)^{-1} \mathbf{1} \\ 0 \end{bmatrix}$$

在块消元法中，首先求解$\nu_{nt}$，然后通过以下步骤求解$\Delta x_{nt}$，

$$\begin{aligned} A diag(x)^2 A^T \nu_{nt} &= -t A diag(x)^2 c + b \\ \Delta x_{nt} &= -t diag(x)^2 c + x - diag(x)^2 A^T \nu_{nt} \end{aligned}$$ (11.48)

其中，以下方程可以通过Cholesky分解使用scipy.linalg.cho_factor和scipy.linalg.cho_solve来求解。

图10.18是仿真结果，比较了使用块消元法与直接使用矩阵求逆的运行时间。

**图11.18.** 实验结果 - 使用块消元法进行矩阵求逆前后的运行时间比较

![](img/b015cc96619af130165835e8cb024601_94_0.png)

然而，从实验中也发现，当使用块消元法先得到$\nu_{nt}$再得到$\Delta x_{nt}$时，$A \Delta x_{nt} = 0$中的数值误差可能会变得大得多，这可能导致障碍法中心化步骤不收敛。这里的一个技巧是，当块消元算法后$A \Delta x_{nt} > 0$时，则将通过直接求逆重新计算$x_{nt}$。然而，这个技巧并不能完全解决问题，因为即使使用直接矩阵求逆，数值损失仍可能导致$A\Delta x_{nt} > 0$。在这种情况下，由于其更好的数值鲁棒性，更推荐使用原始-对偶内点法。
更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：
https://wuzhuchun.club:9091/lab/tree/welcome.ipynb。

## 11.18 演示：使用障碍法求解$l_1$-范数逼近的进一步实验

在[book-convex-2004]中，障碍法被用于求解$l_1$范数逼近问题

$$\text{最小化} \quad \| Ax - b \|_1$$

其中$A \in R^{m \times n}$。$l_1$范数逼近问题可以通过引入辅助变量$y \in R^m$表示为一个线性规划。即

$$\begin{aligned} \text{最小化} \quad & c^T z \\ \text{约束条件} \quad & Fz \preceq d \end{aligned}$$

其中

$$F = \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix} \doteq \begin{bmatrix} f_1^T \\ f_2^T \\ \dots \\ f_{2m}^T \end{bmatrix}$$

$$z = \begin{bmatrix} x \\ y \end{bmatrix}$$

$$c = \begin{bmatrix} \mathbf{0}_n \\ \mathbf{1}_1 \end{bmatrix}$$

$$y \in R^m$$

$$d = \begin{bmatrix} b \\ -b \end{bmatrix}$$

那么，障碍法中的中心化问题为

$$\text{最小化} \quad f(z) = tc^T z - \sum_{i=1}^{2m} \log(d_i - f_i^T z)$$

其梯度为

$$\begin{aligned} \nabla f(z) &= tc + \sum_{i=1}^{2m} f_i \frac{1}{(d_i - f_i^T z)} \\ &= tc + F^T \begin{bmatrix} 1/(d_1 - f_1^T z) \\ \dots \\ 1/(d_{2m} - f_{2m}^T z) \end{bmatrix} \\ &= tc + \begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} 1/(b - Ax + y) \\ 1/(-b + Ax + y) \end{bmatrix} \\ &= \begin{bmatrix} A^T g_1 \\ g_2 \end{bmatrix} \end{aligned}$$

其中

$$g_1 = \text{diag}(b - Ax + y)^{-1}\mathbf{1} - \text{diag}(-b + Ax + y)^{-1}\mathbf{1}$$

$$g_2 = t\mathbf{1} - \text{diag}(b - Ax + y)^{-1}\mathbf{1} - \text{diag}(-b + Ax + y)^{-1}\mathbf{1}$$

其海森矩阵为

$$\begin{aligned} \nabla^2 f(z) &= \sum_{i=1}^{2m} \frac{f_i f_i^T}{(d_i - f_i^T z)^2} \\ &= F^T (\text{diag}(\frac{1}{(d - Fz)^2})) F \\ &= \begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} D_1 & 0 \\ 0 & D_2 \end{bmatrix} \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix} \end{aligned}$$其中

$$D_1 = \text{diag}(b - Ax + y)^{-2}$$
$$D_2 = \text{diag}(-b + Ax + y)^{-2}$$

因此，中心化问题的牛顿方程为

$$\begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} D_1 & 0 \\ 0 & D_2 \end{bmatrix} \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix} \begin{bmatrix} \Delta x_{nt} \\ \Delta y_{nt} \end{bmatrix} = - \begin{bmatrix} A^T g_1 \\ g_2 \end{bmatrix}$$

如[book-convex-2004]第11.8.2节所述，可以使用分块消元法来加速计算，首先将其简化为

$$A^T D A \Delta x_{nt} = -A^T g$$

其中

$$D = 4D_1 D_2 (D_1 + D_2)^{-1}$$
$$= \text{diag}(2/(y^2 + (b - Ax)^2))$$
$$g = g_1 + (D_1 - D_2)(D_1 + D_2)^{-1} g_2$$

而 $\Delta y_{nt}$ 可以通过下式获得

$$\Delta y_{nt} = (D_1 + D_2)^{-1}(-g_2 + (D_1 - D_2)A \Delta x_{nt})$$

线性规划的初始点可以是

$$z_0 = \begin{bmatrix} 0_n \\ \text{abs}(b) + 1 \end{bmatrix}$$

图10.19是针对不同 $m$（其中 $n = m/2$）的仿真结果，比较了直接矩阵求逆与分块消元法的运行时间。

**图11.19.** 实验结果 - 比较直接矩阵求逆与分块消元法的运行时间

![](img/b015cc96619af130165835e8cb024601_97_0.png)

更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：

[https://wuzhuchun.club:9091/lab/tree/welcome.ipynb](https://wuzhuchun.club:9091/lab/tree/welcome.ipynb)

## 第9.3.2节_示例_图9.2_NL09

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/6/2022
# version ='1.0'
```

### 0.0.1 演示：$R^2$ 中二次问题的最小化

在教科书 {book-convex-2004} 第9.3.2节中，讨论了 $R^2$ 中二次目标函数的最小化问题，

$$f(x) = \frac{1}{2}(x_1^2 + \gamma x_2^2)$$

其中 $\gamma > 0$。

在教科书中，作者展示了从点 $x^{(0)} = (\gamma, 1)$ 开始的收敛图。在本演示中，讨论了从任意点 $x^{(0)} = (a_0, b_0)$ 开始的收敛图。

第一步是使用精确线搜索，从点 $(a_0, b_0)$ 开始计算步长 $t$。

在梯度下降法下，下一个点是

$$x^{(1)} \leftarrow x^{(0)} - t \nabla f(x^{(0)}) = \begin{bmatrix} a_0 \\ b_0 \end{bmatrix} - t \begin{bmatrix} a_0 \\ \gamma b_0 \end{bmatrix} = \begin{bmatrix} (1-t)a_0 \\ (1-t\gamma)b_0 \end{bmatrix}$$

在精确线搜索中，目标是找到 $t$，使得

$$t_{exact} = \underset{t>0}{\text{argmin}} f(x^{(1)}) = \underset{t>0}{\text{argmin}} \left[ \frac{1}{2}[(1-t)^2 a_0^2 + \gamma(1-t\gamma)^2 b_0^2] \right]$$

通过对 $t$ 求导，可以得到 $t_{exact}$ 的闭式解

$$t_{exact} = \frac{a_0^2 + \gamma^2 b_0^2}{a_0^2 + \gamma^3 b_0^2}$$

知道了 $t_{exact}$，就可以计算出 $x^{(1)}$。通过递归，可以绘制出最小化过程中收敛点的序列

```python
import numpy as np
import matplotlib.pyplot as plt
```

使用精确线搜索，从当前点 $(a_0, b_0)$ 获取下一个点 $(a_1, b_1)$。

$t_{exact}$ 的闭式解为 $\frac{a_0^2 + \gamma^2 b_0^2}{a_0^2 + \gamma^3 b_0^2}$。

```python
def get_next_point(a0, b0, gamma):
    """
    Get the next point $(a_1, b_1)$ starting from the current point $(a_0, b_0)$ using exact line search.
    The close-form of $t_{exact}$ is $\frac{a_0^2 + \gamma^2 b_0^2}{a_0^2 + \gamma^3 b_0^2}$.
    :param a0:
    :param b0:
    :param gamma:
    :return:
    """
    r = gamma
    t = (a0 ** 2 + r ** 2 * b0 ** 2) / (a0 ** 2 + r ** 3 * b0 ** 2)
    a1 = (1 - t) * a0
    b1 = (1 - t * r) * b0
    return a1, b1
```

绘制二次目标函数 $f(x_1, x_2) = \frac{1}{2}(x_1^2 + \gamma x_2^2)$（其中 $\gamma = 10$）最小化过程中 $x$ 的收敛图，起始点为 $x_0 = (\gamma, 3)$

```python
def plot_quadratic_convergence():
    """
    plot the convergence of $x$ during the minimization on a quadratic objective function
    $f(x_1, x_2) = \frac{1}{2}(x_1^2 + \gamma x_2^2)$, where $\gamma=10$, starting from $x_0=(\gamma, 3)$
    :return:
    """
    gamma = 10
    a0 = gamma
    b0 = 3
    num_iteration = 100
    x = np.zeros((num_iteration, 1))
    y = np.zeros((num_iteration, 1))
    for iteration in range(num_iteration):
        # print("({}, {})".format(a0, b0))
        x[iteration] = a0
        y[iteration] = b0
        a1, b1 = get_next_point(a0, b0, gamma)
        a0, b0 = a1, b1

    fig, ax = plt.subplots()
    ax.set_xlim([-gamma * 1, gamma * 1])
    ax.set_ylim([-1 * 4, 1 * 4])
    ax.plot(x, y, marker="+")

    delta = gamma * 1.0 / 100
    x = np.arange(-gamma * 1, gamma * 1, delta)
    y = np.arange(-4.0, 4.0, delta)
    X, Y = np.meshgrid(x, y)
    Z = 0.5 * (X ** 2 + gamma * Y ** 2)
    levels = np.exp(np.arange(-2, 10, 0.25))
    CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=100)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$x_2$')
    ax.set_title(r'$f(x)=\frac{1}{2}(x_1^2+\gamma x_2^2),\gamma=10,x^{0}=(\gamma, 3)$')
    plt.show()
```

```python
if __name__ == "__main__":
    plot_quadratic_convergence()
```

## $f(x) = \frac{1}{2}(x_1^2 + \gamma x_2^2), \gamma = 10, x^0 = (\gamma, 3)$

![](img/b015cc96619af130165835e8cb024601_101_0.png)

## 第9.3.2节_示例_图9.3_图9.4_图9.5_NL10

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

### 0.0.1 演示：$R^2$ 中非二次问题的最小化

在教科书 "book-convex-2004" 第9.3.2节中，讨论了 $R^2$ 中非二次目标函数的最小化问题，

$$f(x) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

在本演示中，使用Python实现了带有回溯线搜索的梯度下降法，以下演示展示了从点 $(-2, 2)$ 开始的收敛迭代过程。

在上述图中，同时实现了精确线搜索和回溯线搜索。在精确线搜索方法中，使用了 `scipy.optimize.minimize`（方法 = 'TNC'）来求解问题

$$t = \arg \min_{s \ge 0} f(x + s \Delta x)$$

其中上述最小化问题的起始点为 $s^{(0)} = \frac{1}{|\Delta x|}$，以避免在计算指数时出现数学溢出。

更多关于在Jupyter notebook中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：

[JupyterLab 网页](JupyterLab webpage)

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.optimize import minimize
from numpy import linalg as LA
```

$$f(x) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

```python
def my_f(x):
    """
    $$ f(x) = e^{x_1+3x_2-0.1}+e^{x_1-3x_2-0.1}+e^{-x_1-0.1} $$
    :param x:
    :return:
    """
    x1 = x[0]
    x2 = x[1]
    return math.exp(x1 + 3 * x2 - 0.1) + math.exp(x1 - 3 * x2 - 0.1) + math.exp(-x1 - 0.1)

def my_derivative_f(x):
    """
    $\nabla f(x)$
    :param x:
    :return:
    """
    x1 = x[0]
    x2 = x[1]
    derivative_1 = 1 * math.exp(x1 + 3 * x2 - 0.1) + 1 * math.exp(x1 - 3 * x2 - 0.1) - math.exp(-x1 - 0.1)
    derivative_2 = 3 * math.exp(x1 + 3 * x2 - 0.1) - 3 * math.exp(x1 - 3 * x2 - 0.1)
    return np.array([derivative_1, derivative_2])
```

回溯线搜索

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta):
    """
    backtracking line search
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * np.dot(df(x), delta_x):
        t = beta * t
    return t
```

在精确线搜索方法中，使用了 'scipy.optimize.minimize'（方法 = 'TNC'）来求解最小化问题

```python
def exact_line_search(f, x, dx):
    """
    In the exact line search method, the 'scipy.optimize.minimize' with the method = 'TNC' is used to solve the minimization problem
    :param f:
    :param x:
    :param dx:
    :return:
    """
    def exact_line_search_min_f(s, f, x, dx):
        return f(x + s * dx)

    s0 = 1 / LA.norm(dx)
    res = minimize(exact_line_search_min_f, s0, args=(f, x, dx), bounds=[(0, None)], method='TNC')
    return res.x
```

分别使用精确线搜索和回溯线搜索，在非二次目标函数上绘制最小化过程中 $x$ 的收敛情况

```python
def plot_non_quadratic_convergence():
    """
    plot the convergence of $x$ during the minimization on a non-quadratic objective function,
    separately for exact line search and backtracking line search
    :return:
    """
    min_x1 = -3
    max_x1 = 3
    min_x2 = -3
    max_x2 = 3
    delta = 0.1
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([x1, x2]))

    ax1 = plt.subplot(1, 2, 1)
    # levels = np.exp(np.arange(-2, 3, 0.1))
    levels = np.arange(0, 100, 0.1)
    CS = ax1.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=10)
    ax1.clabel(CS, fontsize=6, inline=True)
    ax1.set_xlabel(r'$x_1$')
    ax1.set_ylabel(r'$x_2$')
    ax1.set_title(r'$f(x)$')

    # using exact line search method
    alpha = 0.1
    beta = 0.7
    x0 = np.array([-2, 2])
    num_iter = 20
    x = x0
    delta_x = -1 * my_derivative_f(x0)
    x_points_1 = np.zeros([num_iter, 2])
    fx_1 = np.zeros([num_iter, 1])
    for iter in range(num_iter):
        x_points_1[iter] = x
        fx_1[iter] = my_f(x)
        t = exact_line_search(my_f, x, delta_x)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next)

    ax1.plot(x_points_1[:, 0], x_points_1[:, 1], color='C1', marker='+', label='exact-line')

    # using backtracking line search method
    x0 = np.array([-2, 2])
    num_iter = 20
    x = x0
    delta_x = -1 * my_derivative_f(x0)
    x_points_2 = np.zeros([num_iter, 2])
    fx_2 = np.zeros([num_iter, 1])
    for iter in range(num_iter):
        x_points_2[iter] = x
        fx_2[iter] = my_f(x)
        t = backtracking_line_search(my_f, my_derivative_f, x, delta_x, alpha, beta)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next)

    ax1.plot(x_points_2[:, 0], x_points_2[:, 1], color='C2', marker='x', label='backtracking')

    ax1.legend()

    ax2 = plt.subplot(1, 2, 2)

    ax2.semilogy(np.arange(0, num_iter), fx_1 - fx_1[num_iter - 1], marker='+',
        fillstyle='none', label='exact-line')
    ax2.semilogy(np.arange(0, num_iter), fx_2 - fx_2[num_iter - 1], marker='o',
        fillstyle='none', label='backtracking')
    ax2.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax2.set_xlabel('k')
    ax2.set_ylabel(r'$f(x^k)-p^*$')
    ax2.grid()
    ax2.legend()
    plt.show()
```

```python
if __name__ == "__main__":
    plot_non_quadratic_convergence()
```

![](img/b015cc96619af130165835e8cb024601_106_0.png)

## 第9.3.2节_示例_图9.6_NL13

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

**0.0.1 示例：对数障碍函数的最小化，** $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$，其中 $m = n = 1$

在教科书 {book-convex-2004} 的第9.3节梯度下降法中，作者讨论了一个形如 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的问题，其中 m=500，n=100。

然而，由于维度很高，很难可视化函数 $f(x)$ 的特性。在本示例中，讨论了 m=1，n=1 的特殊场景，并提供了 $f(x)$ 特性的可视化。

最小化的目标函数 $f(x), x \in R$ 是 $f(x) = cx - \log(b - ax)$。令 $\Delta f(x) = 0$，可得

$$c = -\frac{a}{b - ax}$$

如果要使 $f(x)$ 在 $x_p = 0$ 处达到最小值，则 $c$ 可以选择为 $-\frac{a}{b}$。

在本示例中，$c = -1, a = 1, b = 1$。

此外，模拟了回溯线搜索方法中 $t$（记为 $t_0$）的两种初始化方式：$t_0 = 1$ 和 $t_0 = 10$。

更多关于在 Jupiter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：

[JupyterLab 网页](JupyterLab webpage)。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

对数障碍函数 $f(x) = c^T x - \sum_{i=1}^{m} \log(b_i - a_i^T x)$

对数障碍函数的导数，$\nabla f(x) = c + \sum_{i=1}^{m} \frac{A^T}{b_i - a_i^T x}$

x 应满足：$b - Ax \succeq 0$

```python
def my_f_fesasible(x, c, b, A):
    """
    x should satisfy that: $b-Ax\succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ x > 0)

def my_f(x, c, b, A):
    """
    the log barrier function $f(x)=c^T x - \displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^T x)$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()

def my_derivative_f(x, c, b, A):
    """
    the derivative of the log barrier function, $\nabla f(x)=c+\displaystyle{\sum_{i=1}^{m}}\dfrac{A^T}{b_i-a_i^T x}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return c + np.sum(A.T @ (1 / (b - A @ x)), axis=1).reshape((-1, 1))
```

回溯线搜索方法

```python
def backtracking_line_search(t0, f, df, x, delta_x, alpha, beta, args):
    """
    the backtracking line search method
    :param t0:
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = t0
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * (
            df(x, *args).T @ delta_x).item():
        t = beta * t
    return t
```

绘制梯度法过程中 x 的收敛情况

```python
def plot_log_barrier_m1n1_convergence():
    """
    plot the convergence of the x during the gradient method
    :return:
    """
    np.random.seed(1)
    m = 1
    n = 1
    c = -1 * np.array([[1]])
    b = np.array([[1]])
    A = np.array([[1]])
    args = (c, b, A)

    min_x1 = -4
    max_x1 = 4
    delta = 0.01
    x = np.arange(min_x1, max_x1, delta)
    X = x
    Z = np.zeros(X.shape)

    for x1_i in range(len(x)):
        x1 = x[x1_i]
        Z[x1_i] = my_f(np.array([[x1]]).T, *args)
    plt.figure(figsize=(12, 4))

    ax = plt.subplot(1, 3, 1)
    # levels = np.exp(np.arange(-2, 3, 0.1))
    levels = np.arange(-100, 100, 5)
    ax.plot(X, Z, label=r'$f(x)$')
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$f(x)$')

    alpha = 0.1
    beta = 0.5
    x0 = np.array([[-3]]).T
    num_iter = 20
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([num_iter, 1])
    fx = np.zeros([num_iter, 1])
    t0 = 1
    for iter in range(num_iter):
        x_points[iter] = x.item()
        fx[iter] = my_f(x, *args)
        t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.plot(x_points, fx, marker='+', color='orange', label=r'backtracking with $t_0$=1')
    ax.grid()
    ax.legend()

    ax = plt.subplot(1, 3, 3)

    fmin = 0
    ax.semilogy(np.arange(0, num_iter), fx - fmin, marker='+', fillstyle='none', color='orange',
                label=r'backtracking with $t_0$=1')
    # ax.plot(np.arange(0, num_iter), fx, marker='o', fillstyle='none')
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')

    ax = plt.subplot(1, 3, 2)
    # levels = np.exp(np.arange(-2, 3, 0.1))
    levels = np.arange(-100, 100, 5)
    ax.plot(X, Z, label=r'$f(x)$')
    ax.set_xlabel(r'$x_1$')
```

## 第9.3.2节_示例_图9.6_NL14

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

### 0.0.1 示例：对数障碍函数的最小化，$f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$，其中 $m = n = 2$

在教科书 {book-convex-2004} 的第9.3节（梯度下降法）中，作者讨论了一个形如 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$ 的问题，其中 m=500，n=100。

然而，由于维度很高，很难可视化函数 $f(x)$ 的特性。在本示例中，我们讨论 m=2，n=2 的特殊情况，并提供 $f(x)$ 特性的可视化。

最小化的目标函数 $f(x), x \in R^2$ 是 $f(x) = c^T x - \sum_{i=1}^2 \log(b_i - a_i^T x)$。令 $\Delta f(x) = 0$，可得

$$c = -\frac{a_1}{b_1 - a_1^T x_p} - \frac{a_2}{b_2 - a_2^T x_p}$$

即 $c$ 是 $a_1$ 和 $a_2$ 的线性组合，其系数 $\lambda_1, \lambda_2$ 不等于 0，或者

$$Ax_p = b - \begin{bmatrix} \frac{1}{\lambda_1} \\ \frac{1}{\lambda_2} \end{bmatrix}$$

如果要使 $f(x)$ 在 $x_p = \bar{0}$ 处达到最小值，则 $b$ 可以选择为 $\begin{bmatrix} \frac{1}{\lambda_1} \\ \frac{1}{\lambda_2} \end{bmatrix}$，并且 $A$ 应选择为 $rank(A) = 2$。

在本实验中，$A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$，$c = \begin{bmatrix} -3 \\ -5 \end{bmatrix}$，$b = \begin{bmatrix} 1 \\ 0.5 \end{bmatrix}$。

此外，模拟了回溯线搜索方法中 $t$ 的两种初始化（记为 $t_0$）：$t_0 = 1$ 和 $t_0 = 100$。
更多关于在 Jupyter notebook 中设置示例以供实践的细节，可以从课程的 JupyterLab 网页访问：

JupyterLab 网页。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

对数障碍函数 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$

对数障碍函数的导数，$\nabla f(x) = c + \sum_{i=1}^m \frac{A^T}{b_i - a_i^T x}$

x 应满足：$b - Ax \succeq 0$

```python
def my_f_fesasible(x, c, b, A):
    """
    x 应满足：$b-Ax\succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ x > 0)

def my_f(x, c, b, A):
    """
    对数障碍函数 $f(x)=c^T x - \displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^Tx)$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()

def my_derivative_f(x, c, b, A):
    """
    对数障碍函数的导数，$\nabla f(x)=c+\displaystyle{\sum_{i=1}^{m}}\dfrac{A^T}{b_i-a_i^Tx}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return c + np.sum(A.T @ (1 / (b - A @ x)), axis=1).reshape((-1, 1))
```

回溯线搜索方法

```python
def backtracking_line_search(t0, f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索方法
    :param t0:
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = t0
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * (df(x, *args).T @ delta_x).item():
        t = beta * t
    return t
```

绘制梯度法中 x 的收敛过程

```python
def plot_log_barrier_m2n2_convergence():
    """
    绘制梯度法中 x 的收敛过程
    :return:
    """
    np.random.seed(1)
    m = 2
    n = 2
    c = -1 * np.array([[3], [5]])
    b = np.array([[1], [0.5]])
    A = np.array([[1, 1], [1, 2]])
    args = (c, b, A)
    min_x1 = -3
    max_x1 = +3
    min_x2 = -3
    max_x2 = +3
    delta = 0.01
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([[x1, x2]]).T, *args)

    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 3, 1)
    levels = np.arange(-1, 5, 0.25)
    CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=2)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$x_2$')
    ax.set_title(r'$f(x)$')

    alpha = 0.1
    beta = 0.5
    x0 = np.array([[-2, 1]]).T
    num_iter = 200
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([num_iter, 2])
    fx = np.zeros([num_iter, 1])
    t0 = 1
    for iter in range(num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.plot(x_points[:, 0], x_points[:, 1], marker='+', color='black', label=r'回溯法 ($t_0=1$)')

    x = np.arange(min_x1, max_x1, delta)
    y = np.array([(b[0] - A[0][0] * t) / A[0][1] for t in x])
    ax.plot(x, y, linestyle='dashed', label=r'$a_1^T x = b1$')

    x = np.arange(min_x1, max_x1, delta)
    y = np.array([(b[1] - A[1][0] * t) / A[1][1] for t in x])
    ax.plot(x, y, linestyle='dashed', label=r'$a_2^T x = b2$')
    ax.grid()
    ax.legend()

    ax = plt.subplot(1, 3, 2)

    f_min = -math.log(b[0]) - math.log(b[1])
    ax.semilogy(np.arange(0, num_iter), fx - f_min, marker='+', fillstyle='none', label=r'回溯法 ($t_0=1$)')
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')
    ax.grid()
    ax.legend()

    ax = plt.subplot(1, 3, 3)
    levels = np.arange(-1, 5, 0.25)
    CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=2)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$x_2$')
    ax.set_title(r'$f(x)$')

    alpha = 0.1
    beta = 0.5
    x0 = np.array([[-2, 1]]).T
    num_iter = 200
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([num_iter, 2])
    fx = np.zeros([num_iter, 1])
    t0 = 100
    for iter in range(num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.plot(x_points[:, 0], x_points[:, 1], marker='+', color='black', label=r'回溯法 ($t_0$=100)')

    x = np.arange(min_x1, max_x1, delta)
    y = np.array([(b[0] - A[0][0] * t) / A[0][1] for t in x])
    ax.plot(x, y, linestyle='dashed', label=r'$a_1^T x = b1$')

    x = np.arange(min_x1, max_x1, delta)
    y = np.array([(b[1] - A[1][0] * t) / A[1][1] for t in x])
    ax.plot(x, y, linestyle='dashed', label=r'$a_2^T x = b2$')
    ax.grid()
    ax.legend()

    ax = plt.subplot(1, 3, 2)
    f_min = -math.log(b[0]) - math.log(b[1])
    ax.semilogy(np.arange(0, num_iter), fx - f_min, marker='+', fillstyle='none', label=r'回溯法 ($t_0$=100)')
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')
    ax.legend()
    plt.show()
```

```python
if __name__ == "__main__":
    plot_log_barrier_m2n2_convergence()
```

C:\Users\Edwin\AppData\Local\Temp\ipykernel_24036\3051547342.py:22:
RuntimeWarning: invalid value encountered in log
  return (c.T @ x - np.sum(np.log(b - A @ x))).item()

![](img/b015cc96619af130165835e8cb024601_118_0.png)

## 第 9.3.2 节 示例 图 9.6 NL15

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

**0.0.1 演示：对数障碍函数的最小化，** $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$，

$m = 500, n = 100$

在教科书 {book-convex-2004} 的第 9.3 节“梯度下降法”中，作者讨论了一个如下形式的问题：

$$min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其中 m=500，n=100，$x \in R^n$。

在此演示中，为了使最小化问题在 $x_p = 0$ 处取得最小值，即 $\Delta f(x_p = 0) = 0$，参数 $c, A, b$ 按以下步骤选取：

- $A = [a_{i,j}]$，其中 $a_{i,j} \in (0, 1)$ 随机选取，且 $rank(A) = n$
- 选取 $\lambda = [\lambda_i]_{i=1,...,m}$，其中 $\lambda_i \in (0, 1)$ 随机选取
- 令 $c = -A^T \lambda$
- 令 $b = \frac{1}{\lambda}$

那么，$f(x)$ 的最小值在 $x_p = 0$ 处取得，最小值为：

$$p^* = f(x_p) = -\sum \log b_i$$

在回溯线搜索方法中，模拟了 $t_0$ 的两种初始化情况，$t_0 = 1, 100$。在精确线搜索中，遗憾的是，对于

$$t = \underset{s \ge 0}{argmin} f(x + s \Delta x)$$

的解没有解析形式，因此使用 scipy.optimize.minimize 进行数值计算，其约束条件为：

$$0 < s < s_{upper} = \max_{s>0} \{s | x + s\Delta x \in \mathcal{D}_f\}$$

在 scipy.optimize.minimize 中，模拟了两种方法：‘TNC’ 和 ‘Powell’，数值容差为 1e-12。

更多关于在 Jupiter notebook 中设置演示以供练习的细节，可从课程的 JupyterLab 网页访问：

[JupyterLab 网页。](https://jupyterlab.readthedocs.io/en/stable/)

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.optimize import minimize
from numpy import linalg as LA
```

对数障碍函数 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$

对数障碍函数的导数，$\nabla f(x) = c + \sum_{i=1}^m \frac{A^T}{b_i - a_i^T x}$

x 应满足：$b - Ax \succeq 0$

```python
def my_f_fesasible(x, c, b, A):
    """
    x 应满足：$b-Ax\succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ x > 0)

def my_f(x, c, b, A):
    """
    对数障碍函数 $f(x)=c^T x - \displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^T x)$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()

def my_derivative_f(x, c, b, A):
    """
    对数障碍函数的导数，$\nabla f(x)=c+\displaystyle{\sum_{i=1}^{m}}\dfrac{A^T}{b_i-a_i^Tx}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return c + np.sum(A.T @ (1 / (b - A @ x)), axis=1).reshape((-1, 1))
```

回溯线搜索方法

```python
def backtracking_line_search(t0, f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索方法
    :param t0:
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = t0
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * (
            df(x, *args).T @ delta_x).item():
        t = beta * t
    return t
```

在精确线搜索中，遗憾的是，对于

$$t = \underset{s \geq 0}{\text{argmin}} f(x + s\Delta x)$$

的解没有解析形式，因此使用 scipy.optimize.minimize 进行数值计算，其约束条件为：

$$0 < s < s_{upper} = \underset{s>0}{\text{max}} \{s | x + s\Delta x \in \mathcal{D}_f\}$$

在 scipy.optimize.minimize 中，模拟了两种方法：‘TNC’ 和 ‘Powell’，数值容差为 1e-12。

```python
def get_upper_bound_t(x, dx, c, b, A):
    y = b - A @ x
    z = A @ dx
    t_bounds = np.array([np.inf if z[i] <= 0 else y[i][0] / z[i][0] for i in range(len(z))])
    t_upper_bound = np.amin(t_bounds)
    if t_upper_bound == 0:
        raise RuntimeError("get_upper_bound_t error")
    return t_upper_bound

def exact_line_search_min_f(s, f, x, dx, args):
    return f(x + s * dx, *args)

def exact_line_search(f, x, dx, method, args):
    s_upper_bound = get_upper_bound_t(x, dx, *args)
    s0 = 1 / LA.norm(dx)
    epsilon = 1e-12
    gamma = 0.8
    while True:
        while not my_f_fesasible(x + s0 * dx, *args):
            s0 = s0 * gamma
        res = minimize(exact_line_search_min_f, s0, args=(f, x, dx, args), bounds=[(0, s_upper_bound)], method=method)
        if res.success:
            if f(x + res.x * dx, *args) - f(x, *args) < 0 or np.abs(f(x, *args) - f(x + res.x * dx, *args)) < epsilon:
                break
            else:
                s0 = res.x * gamma
        else:
            s0 = s0 * gamma
    return res.x
```

绘制梯度法中 x 的收敛过程

```python
def plot_log_barrier_m500n100_convergence(max_num_iter, ax):
    """
    绘制梯度法中 x 的收敛过程
    :return:
    """
    np.random.seed(1)
    m = 500
    n = 100
    A = np.random.rand(m, n)
    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    Lambda = -1 * np.random.rand(m, 1)
    c = A.T @ Lambda
    inv_Lambda = 1 / Lambda
    b = -1 * inv_Lambda
    f_min = -np.sum(np.log(b)).item()

    args = (c, b, A)

    alpha = 0.1
    beta = 0.5
    x0 = -1 * np.ones([n, 1]) # np.array([[-2, 1]]).T
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([max_num_iter, n])
    fx = np.zeros([max_num_iter, 1])
    t0 = 1
    for iter in range(max_num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
        x_next = x + t * delta_x
        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.semilogy(np.arange(0, max_num_iter), fx - f_min, marker='.', fillstyle='none', label=r'回溯 ($t_0={}$)'.format(t0))
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')

    x0 = -1 * np.ones([n, 1])
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([max_num_iter, n])
    fx = np.zeros([max_num_iter, 1])
    t0 = 100
    for iter in range(max_num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
        x_next = x + t * delta_x
        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.semilogy(np.arange(0, max_num_iter), fx - f_min, marker='.',
                fillstyle='none', label=r'回溯 ($t_0$={})'.format(t0))
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')

    x0 = -1 * np.ones([n, 1])  # x0 = np.array([[-2, 1]]).T
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([max_num_iter, n])
    fx = np.zeros([max_num_iter, 1])
    method = 'TNC'
    for iter in range(max_num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = exact_line_search(my_f, x, delta_x, method, args)
        x_next = x + t * delta_x

        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.semilogy(np.arange(0, max_num_iter), fx - f_min, marker='.',
                fillstyle='none', label=r'精确线搜索(方法={})'.format(method))
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel('k')
    ax.set_ylabel(r'$f(x^k)-p^*$')

    x0 = -1 * np.ones([n, 1])  # x0 = np.array([[-2, 1]]).T
    x = x0
    delta_x = -1 * my_derivative_f(x0, *args)
    x_points = np.zeros([max_num_iter, n])
    fx = np.zeros([max_num_iter, 1])
    method = 'Powell'
    for iter in range(max_num_iter):
        x_points[iter] = np.squeeze(x)
        fx[iter] = my_f(x, *args)
        t = exact_line_search(my_f, x, delta_x, method, args)
        x_next = x + t * delta_x
        x = x_next
        delta_x = -1 * my_derivative_f(x_next, *args)

    ax.semilogy(np.arange(0, max_num_iter), fx - f_min, marker='.',
                fillstyle='none', label=r'精确线搜索(方法={})'.format(method))
```

## 第9.3.2节 示例 图9.6 NL16

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

### 0.0.1 演示：梯度法应用于对数障碍函数时，不同 $lpha, eta$ 对收敛速度的影响

在教材 {book-convex-2004} 的第9.3节“梯度下降法”中，作者讨论了梯度法对于以下形式问题的收敛性：

$$\min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其中 m=500，n=100，$x \in R^n$。

在本演示中，通过检查不同参数 $\alpha, \beta$ 值下的回溯线搜索，确定了使 $f(x) - p^* < 1e-5$ 所需的迭代次数。

更多关于在Jupyter笔记本中设置演示以供实践的细节，可从课程的JupyterLab网页访问：

[JupyterLab 网页](JupyterLab webpage)。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.optimize import minimize
from numpy import linalg as LA
```

对数障碍函数 $f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$

对数障碍函数的导数，$\nabla f(x) = c + \sum_{i=1}^{m} \frac{A^T}{b_i - a_i^T x}$

x 应满足：$b - Ax \succeq 0$

```python
[26]: def my_f_fesasible(x, c, b, A):
    """
    x 应满足：$b-Ax\succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ x > 0)

def my_f(x, c, b, A):
    """
    对数障碍函数 $f(x)=c^T x -\displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^Tx)$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()

def my_derivative_f(x, c, b, A):
    """
    对数障碍函数的导数，$\nabla f(x)=c+\displaystyle{\sum_{i=1}^{m}}\dfrac{A^T}{b_i-a_i^Tx}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return c + np.sum(A.T @ (1 / (b - A @ x)), axis=1).reshape((-1, 1))
```

回溯线搜索方法

```python
[27]: def backtracking_line_search(t0, f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索方法
    :param t0:
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = t0
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * (
            df(x, *args).T @ delta_x).item():
        t = beta * t
    return t
```

绘制梯度法中x的收敛性随beta变化的图（在不同alpha下）

```python
[28]: def plot_log_barrier_convergence_vs_beta_alpha(betas, alphas, ax, m=10, n=2, max_num_iter=2000, num_sim_per_alpha=10):
    """
    绘制梯度法中x的收敛性随beta变化的图（在不同alpha下）
    :return:
    """
    t0 = 1
    epsilon = 1e-5
    for alpha in alphas:
        print('信息：正在运行 alpha = {:.2f} 的模拟'.format(alpha))
        np.random.seed(2)
        n_iters = []
        for sim in range(num_sim_per_alpha):
            if sim % 100 == 0:
                print('信息：正在运行模拟 {} 到 {}'.format(sim, sim+100))
            A = np.random.rand(m, n)

            if not np.linalg.matrix_rank(A) == n:
                raise RuntimeError("rank(A) 应等于 n！")

            Lambda = -1 * np.random.rand(m, 1)
            c = A.T @ Lambda
            inv_Lambda = 1 / Lambda
            b = -1 * inv_Lambda
            f_min = -np.sum(np.log(b)).item()
            n_iters_per_sim = []

            args = (c, b, A)
            for beta in betas:
                x0 = -1 * np.ones([n, 1])
                x = x0
                delta_x = -1 * my_derivative_f(x0, *args)
                x_points = np.zeros([max_num_iter, n])
                fx = np.zeros([max_num_iter, 1])
                for iter in range(max_num_iter):
                    x_points[iter] = np.squeeze(x)
                    fx[iter] = my_f(x, *args)

                    if fx[iter] - f_min <= epsilon:
                        break

                    t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
                    x_next = x + t * delta_x

                    x = x_next
                    delta_x = -1 * my_derivative_f(x_next, *args)

                n_iters_per_sim.append(iter)
            n_iters.append(n_iters_per_sim)

        n_iters_avg = np.average(np.array(n_iters), axis=0)
        std_var = 0.1 * np.sqrt(np.var(np.array(n_iters), axis=0))
        ax.errorbar(betas, n_iters_avg, yerr=std_var, marker='.', fillstyle='none', label=r'$\alpha$={:.2f}'.format(alpha))

    ax.xaxis.set_major_formatter(FormatStrFormatter('%.2f'))
    ax.yaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel(r'$\beta$')
    ax.set_ylabel(r'迭代次数')
    ax.grid()
    ax.legend()
```

绘制梯度法中x的收敛性随alpha变化的图（在不同beta下）

```python
[29]: def plot_log_barrier_convergence_vs_alpha_beta(alphas, betas, ax, m=10, n=2, max_num_iter=2000, num_sim_per_alpha=10):
    """
    绘制梯度法中x的收敛性随alpha变化的图（在不同beta下）
    :return:
    """
    t0 = 1
    epsilon = 1e-5
    for beta in betas:
        np.random.seed(1)
        n_iters = []
        num_sim = 10
        print('信息：正在运行 beta = {:2f} 的模拟'.format(beta))
        for sim in range(num_sim):
            if sim % 100 == 0:
                print('信息：正在运行模拟 {} 到 {}'.format(sim, sim+100))
            A = np.random.rand(m, n)
            if not np.linalg.matrix_rank(A) == n:
                raise RuntimeError("rank(A) 应等于 n！")

            Lambda = -1 * np.random.rand(m, 1)
            c = A.T @ Lambda
            inv_Lambda = 1 / Lambda
            b = -1 * inv_Lambda
            f_min = -np.sum(np.log(b)).item()
            n_iters_per_sim = []

            args = (c, b, A)
            for alpha in alphas:
                x0 = -1 * np.ones([n, 1])
                x = x0
                delta_x = -1 * my_derivative_f(x0, *args)
                x_points = np.zeros([max_num_iter, n])
                fx = np.zeros([max_num_iter, 1])
                for iter in range(max_num_iter):
                    x_points[iter] = np.squeeze(x)
                    fx[iter] = my_f(x, *args)

                    if fx[iter] - f_min <= epsilon:
                        break

                    t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
                    x_next = x + t * delta_x

                    x = x_next
                    delta_x = -1 * my_derivative_f(x_next, *args)

                n_iters_per_sim.append(iter)
            n_iters.append(n_iters_per_sim)

        n_iters_avg = np.average(np.array(n_iters), axis=0)
        std_var_10th = 0.1 * np.sqrt(np.var(np.array(n_iters), axis=0))
        ax.errorbar(alphas, n_iters_avg, yerr=std_var_10th, marker='.',
                    fillstyle='none', label=r'$\beta$={:.2f}'.format(beta))

    ax.xaxis.set_major_formatter(FormatStrFormatter('%.2f'))
    ax.yaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_xlabel(r'$\alpha$')
    ax.set_ylabel(r'迭代次数')
    ax.grid()
    ax.legend()
```

```python
[30]: if __name__ == "__main__":
        plt.figure(figsize=(12, 4))
        ax = plt.subplot(1, 2, 1)
        alphas = np.arange(0.1, 0.51, 0.25)
        betas = np.arange(0.2, 1, 0.25)
        plot_log_barrier_convergence_vs_beta_alpha(betas=betas, alphas=alphas,
                                                  ax=ax, m=10, n=2)

        ax = plt.subplot(1, 2, 2)
        alphas = np.arange(0.05, 1, 0.25)
        betas = np.arange(0.1, 1, 0.25)
        plot_log_barrier_convergence_vs_alpha_beta(alphas=alphas, betas=betas,
                                                  ax=ax, m=10, n=2)
        plt.show()
```

信息：正在运行 alpha = 0.10 的模拟
信息：正在运行模拟 0 到 100
信息：正在运行 alpha = 0.35 的模拟
信息：正在运行模拟 0 到 100
信息：正在运行 beta = 0.100000 的模拟
信息：正在运行模拟 0 到 100
信息：正在运行 beta = 0.350000 的模拟
信息：正在运行模拟 0 到 100
信息：正在运行 beta = 0.600000 的模拟
信息：正在运行模拟 0 到 100
信息：正在运行 beta = 0.850000 的模拟
信息：正在运行模拟 0 到 100

## 第 9.3.2 节 示例 图 9.6 NL17

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

### 0.0.1 演示：不同 $lpha, eta$ 参数对应用于对数障碍函数的梯度法收敛速率的影响

在教材 {book-convex-2004} 的第 9.3 节“梯度下降法”中，作者讨论了梯度法对于以下形式问题的收敛性

$$\min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其中 m=500，n=100，$x \in R^n$。

在本演示中，通过考察不同参数 $\alpha, \beta$ 值下的回溯线搜索，确定了获得 $f(x) - p^* < 1e-5$ 所需的迭代次数。

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：

[JupyterLab 网页](JupyterLab webpage)。

```python
import numpy as np
import matplotlib.pyplot as plt
```

对数障碍函数 $f(x) = c^T \Gamma x - \sum_{i=1}^m \log(b_i - a_i^T \Gamma x)$

对数障碍函数的导数，$\nabla f(x) = \Gamma^T c + \Gamma^T \sum_{i=1}^m \frac{A^T}{b_i - a_i^T \Gamma x}$

x 应满足：$b - A \Gamma x \succeq 0$

```python
[3]: def my_f_fesasible(x, c, b, A, G):
    """
    x 应满足：$b-A\Gamma x\succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ (G @ x) > 0)

def my_f(x, c, b, A, G):
    """
    对数障碍函数 $f(x)=c^T \Gamma x -\displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^T\Gamma x)$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ (G @ x) - np.sum(np.log(b - A @ (G @ x)))).item()

def my_derivative_f(x, c, b, A, G):
    """
    对数障碍函数的导数，$\nabla f(x)=\Gamma^T c+\Gamma^T \displaystyle{\sum_{i=1}^{m}}\dfrac{A^T}{b_i-a_i^T\Gamma x}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (G.T @ c) + G.T @ (np.sum((A.T) @ (1/(b-A @ (G @ x))), axis=1).reshape((-1, 1)))
```

回溯线搜索方法

```python
[4]: def backtracking_line_search(t0, f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索方法
    :param t0:
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = t0
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * (
    df(x, *args).T @ delta_x).item():
        t = beta * t
    return t
```

```python
[5]: def plot_condition_number(gammas, ax, m, n):
    np.random.seed(1)
    A = np.random.rand(m, n)
    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    Lambda = -1 * np.random.rand(m, 1)
    c = A.T @ Lambda
    inv_Lambda = 1 / Lambda
    b = -1 * inv_Lambda
    f_min = -np.sum(np.log(b)).item()
    args = (c, b, A)

    conds = []
    for gamma in gammas:
        Gamma = np.diag(np.array([gamma ** (k/n) for k in range(n)]))
        nablaF = Gamma @ A.T * np.diag(b ** 2) @ A @ Gamma
        cond = np.linalg.cond(nablaF)
        conds.append(cond)
        #print(r'$\gamma$ = {}, cond={}'.format(gamma, cond))

    ax.loglog(gammas, conds, marker='+', fillstyle='none')
    ax.set_xlabel(r'$\gamma$')
    ax.set_ylabel(r'$\kappa(\nabla F(x^*))$')
    ax.grid()
```

```python
[6]: def plot_log_barrier_convergence_vs_condition_number(gammas, ax, m=10, n=2, max_num_iter=2000, num_sim_per_alpha=10):
    """
    绘制梯度法中 x 的收敛过程与条件数的关系图
    :return:
    """
    n_iters = []
    for gamma in gammas:
        n_iters_per_sim = []
        #print('Info: running simulation for gamma = {}'.format(gamma))
        for sim in range(num_sim_per_alpha):
            np.random.seed(sim)
            epsilon = 1e-5
            A = np.random.rand(m, n)

            if not np.linalg.matrix_rank(A) == n:
                raise RuntimeError("rank(A) should be equal to n!")

            Lambda = -1 * np.random.rand(m, 1)
            c = A.T @ Lambda
            inv_Lambda = 1 / Lambda
            b = -1 * inv_Lambda

            f_min = -np.sum(np.log(b)).item()
            Gamma = np.diag(np.array([gamma ** (k / n) for k in range(n)]))

            args = (c, b, A, Gamma)

            alpha = 0.1
            beta = 0.5
            x0 = -1 * np.linalg.inv(Gamma) @ np.ones([n, 1])
            x = x0
            delta_x = -1 * my_derivative_f(x0, *args)
            x_points = np.zeros([max_num_iter, n])
            fx = np.zeros([max_num_iter, 1])
            t0 = 1

            for iter in range(max_num_iter):
                x_points[iter] = np.squeeze(x)
                fx[iter] = my_f(x, *args)

                if fx[iter] - f_min <= epsilon:
                    break

                t = backtracking_line_search(t0, my_f, my_derivative_f, x, delta_x, alpha, beta, args)
                x_next = x + t * delta_x

                x = x_next
                delta_x = -1 * my_derivative_f(x_next, *args)
                #print('Info: gamma = {}, sim = {}, iter={}'.format(gamma, sim, iter))
            n_iters_per_sim.append(iter)
        n_iters.append(np.average(np.array([n_iters_per_sim])))

    ax.loglog(gammas, n_iters, marker='+', fillstyle='none', label=r'number of iteration vs $\gamma$')
    ax.set_xlabel(r'$\gamma$')
    ax.set_ylabel(r'num of iterations')
    ax.grid()
    ax.legend()
```

```python
[7]: if __name__ == "__main__":
    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 2, 1)
    gammas = 10 ** np.arange(-2, 2 + 0.1, 0.1)
    plot_condition_number(gammas=gammas, ax=ax, m=10, n=2)

    ax = plt.subplot(1, 2, 2)
    gammas = 10 ** np.arange(-0.5, 0.5 + 0.1, 0.01)
    plot_log_barrier_convergence_vs_condition_number(gammas=gammas, ax=ax, m=10, n=2)
    plt.show()
```

## 第 9.4.2 节 示例 9.2 NL18

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

### 0.0.1 演示：求解几何规划：Frobenius 范数缩放

在教材 {book-convex-2004} 的第 9.4 节“最速下降法”中，示例 9.2 使用 $l_1$ 范数的最速下降法求解了一个 Frobenius 范数缩放的例子。这里提供一个演示来验证该解。

凸形式的几何规划为

$$\text{minimize} \quad f(x) \;=\; \log \left( \sum_{i,j=1}^{n} M_{i,j}^2 e^{x_i - x_j} \right)$$

$l_1$-最速下降算法（也称为坐标下降法）的优点在于，可以使用简单的解析公式进行精确线搜索。

在本演示中，系数矩阵 $M$ 是随机生成的。如果 $n = 2$，则 $f(x)$ 的最小值在满足 $\nabla f(x) = 0$ 的一条直线上取得，即

$$\{x = (x_1, x_2) | x_2 = x_1 - \log(M_{2,1}/M_{1,2})\}$$

对于 $n = 10,20,30,40,50$，每个都从 $x_o = 0$ 开始，当梯度的范数小于 $\epsilon$=1e-5 时，坐标下降算法退出。

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可从课程的 JupyterLab 网页访问：

[JupyterLab 网页。](http://JupyterLab%20webpage.)

```python
import numpy as np
import math
import matplotlib.pyplot as plt
```

$$f(x) = \log \sum_{i,j=1}^{n} M_{i,j}^2 e^{x_i - x_j}$$

$\nabla f(x)$ 应根据第 9.4.1 节示例 9.2 中的推导进行计算。

```python
[10]: def my_f(x, M):
    """
    $$ f(x) = \log\left(\displaystyle{\sum_{i,j=1}^{n}M_{i,j}^2 e^{x_i-x_j}} \right) $$
    :param x:
    :param M:
    :return:
    """
    n = len(x)
    s = 0
    Exixj = np.exp(x - x.T)
    M_E = (M ** 2) * Exixj
    sum_M_E = np.sum(M_E)
    return np.log(sum_M_E)

def my_gradient_f(x, M):
    """
    根据第 9.4.1 节示例 9.2 中的推导计算 $\nabla f(x)$
    :param x:
    :param M:
    :return:
    """
    n = len(x)
    alpha = np.zeros((n, 1))
    beta = np.zeros((n, 1))
    gamma = np.zeros((n, 1))
    for k in range(n):
        alpha[k] = M[k][k] ** 2
        beta[k] = 0.
        gamma[k] = 0.
        for i in range(n):
            for j in range(n):
                if (i != k) and (j != k):
                    alpha[k] += (M[i][j] ** 2) * math.exp(x[i] - x[j])

        for i in range(n):
            if (i != k):
                beta[k] += (M[i][k] ** 2) * math.exp(x[i])
```

for j in range(n):
    if (j != k):
        gamma[k] += (M[k][j] ** 2) * math.exp(-x[j])

gradient = np.zeros((n, 1))
for i in range(n):
    exp_m_xi = math.exp(-x[i])
    exp_p_xi = math.exp(+x[i])
    gradient[i] = (-beta[i] * exp_m_xi + gamma[i] * exp_p_xi) / (
        alpha[i] + beta[i] * exp_m_xi + gamma[i] * exp_p_xi)

return gradient, alpha, beta, gamma
```

绘制当 n=2 时，最速下降法应用于 Frobenius 范数缩放方法的收敛情况。

```
[11]: def plot_steepest_descent_convergence_Frobenius_norm_scaling_n2(ax):
    """
    绘制当 n=2 时，最速下降法应用于 Frobenius 范数缩放方法的收敛情况。
    :param ax:
    :return:
    """
    n = 2
    np.random.seed(1)
    M = np.random.rand(n, n)

    min_x1 = -18
    max_x1 = 2
    min_x2 = -10
    max_x2 = 10
    delta = 0.05
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([[x1], [x2]]), M)

    levels = np.arange(-1.5, -1, 0.001)
    # levels = np.arange(0, 10, 0.1)

CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=-2, vmax=0)

offset = math.log(M[1, 0] / M[0, 1])
ax.plot(x, [_x - offset for _x in x], linestyle='dashed', color='red', label=r'$x_2$ = $x_1$ - $\log$($M_{2,1}$/$M_{1,2}$)')
ax.clabel(CS, fontsize=6, inline=True)

x0 = -5 * np.ones((n, 1))
x = x0
epsilon = 1e-5
x_s = [[x[0,0], x[1,0]]]
while True:
    gradient, alpha, beta, gamma = my_gradient_f(x, M)
    gradient_abs = np.abs(gradient)
    k = np.argmax(gradient_abs)
    x_nsd = np.zeros((n, 1))
    x_nsd[k] = -1 * np.sign(gradient[k])
    old_xk = x[k]
    new_xk = 0.5 * np.log(beta[k] / gamma[k])
    t = (new_xk - old_xk) / x_nsd[k]
    if t < 0:
        raise RuntimeError("t < 0 should not happen")
    x[k] = new_xk
    x_s.append([x[0,0], x[1,0]])
    if np.linalg.norm(gradient) < epsilon:
        break

ax.plot([_x[0] for _x in x_s], [_x[1] for _x in x_s], linestyle='solid', marker='o', color='blue', fillstyle='none', label=r'$l_1$ steepest descent')

ax.set_xlabel(r'$x_1$')
ax.set_ylabel(r'$x_2$')
ax.set_title(r'$f(x)$')
ax.set_xlim([min_x1, max_x1])
ax.set_ylim([min_x2, max_x2])
ax.grid()
ax.legend()
```

绘制不同 n 值下，最速下降法应用于 Frobenius 范数缩放方法的收敛情况。

```
[12]: def plot_steepest_descent_convergence_Frobenius_norm_scaling_vs_n(n_s, ax):
    """
    绘制不同 n 值下，最速下降法应用于 Frobenius 范数缩放方法的收敛情况。
    :param n_s:
    :param ax:
    :return:
    """
    for n in n_s:
        np.random.seed(1)
        print('Info: running simulation for n = {}'.format(n))
        M = np.random.rand(n, n)

        x0 = np.zeros((n, 1))
        x = x0
        epsilon = 1e-5
        f_s = [my_f(x, M)]

        while True:
            gradient, alpha, beta, gamma = my_gradient_f(x, M)
            gradient_abs = np.abs(gradient)
            k = np.argmax(gradient_abs)
            x_nsd = np.zeros((n, 1))
            x_nsd[k] = -1 * np.sign(gradient[k])
            old_xk = x[k]
            new_xk = 0.5 * np.log(beta[k] / gamma[k])
            t = (new_xk - old_xk) / x_nsd[k]
            if t < 0:
                raise RuntimeError("t < 0 should not happen")
            x[k] = new_xk

            f_s.append(my_f(x, M))
            #ax2.plot(np.arange(n), x, marker='x', linestyle='')

            if np.linalg.norm(gradient) < epsilon:
                break

        ax.semilogy(f_s-f_s[-1], marker='+', linestyle='dashed', label='n={}'.format(n))

        gradient, alpha, beta, gamma = my_gradient_f(x, M)
        xk_p = np.zeros((n, 1))
        for k in range(n):
            xk_p[k] = 0.5 * np.log(beta[k] / gamma[k])

    ax.set_xlabel(r'$iteration$')
    ax.set_ylabel(r'$f(x)-f(x^*)$')
    #ax.set_title(r'$convergence$')
    #ax.legend()
    ax.grid()
```

```
[13]: if __name__ == "__main__":
    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 2, 1)
    plot_steepest_descent_convergence_Frobenius_norm_scaling_n2(ax)

    n_s = [10, 50]
    ax = plt.subplot(1, 2, 2)
    plot_steepest_descent_convergence_Frobenius_norm_scaling_vs_n(n_s, ax)

    plt.show()
```

Info: running simulation for n = 10
Info: running simulation for n = 50

![](img/b015cc96619af130165835e8cb024601_143_0.png)

# 第9.4.4节_示例_图9.11_图9.12_图9.13_图9.14_图

2022年5月15日

```
## !/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/7/2022
# version ='1.0'
```

# 0.0.1 演示：二次范数最速下降法与坐标变换之间的关系

在教材 {book-convex-2004} 的第9.4节“最速下降法”中，回顾了非二次范数最速下降法与坐标变换之间的关系。在本演示中，设计了一些实验来可视化这些关系。

在本演示中，最小化问题是 $R^2$ 中的一个非二次问题，

$f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$

通过设置 $\nabla f(x_1, x_2) = 0$，最小值在 $x^* = (0.5 \log(0.5), 0)$ 处取得。

在演示中，定义了三个二次范数

$P_0 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, P_1 = \begin{bmatrix} 0.5 & 0 \\ 0 & 2 \end{bmatrix}, P_2 = \begin{bmatrix} 2 & 0 \\ 0 & 0.5 \end{bmatrix}$

（与教材中的不同，这是为了标准化）

第一个实验结果是比较不同二次范数下的最速下降法与关联坐标变换下的梯度下降法。

第二个实验结果是关于范数 $\| \cdot \|_P$ 下最速下降法的收敛速度。

更多关于演示设置的详细信息，可在 Jupyter notebook 中练习，访问课程的 JupyterLab 网页：

JupyterLab 网页。

```
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib import patches
```

$f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$

$f(x)$ 的导数，即 $\nabla f(x)$ 可以相应地推导出来。

归一化最速下降方向的计算如第9.4.1节所示 $\Delta x_{nsd} = -(\nabla f(x)^T P^{-1} \nabla f(x))^{-1/2} P^{-1} \nabla f(x)$。

```
def my_f(x):
    """
    $f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$
    :param x:
    :return:
    """
    x1 = x[0]
    x2 = x[1]
    return math.exp(x1 + 3 * x2 - 0.1) + math.exp(x1 - 3 * x2 - 0.1) + math.exp(-x1 - 0.1)
```

```
def my_derivative_f(x):
    """
    计算 $f(x)$ 的导数，即 $\nabla f(x)$
    :param x:
    :return:
    """
    x1 = x[0]
    x2 = x[1]
    derivative_1 = 1 * math.exp(x1 + 3 * x2 - 0.1) + 1 * math.exp(x1 - 3 * x2 - 0.1) - math.exp(-x1 - 0.1)
    derivative_2 = 3 * math.exp(x1 + 3 * x2 - 0.1) - 3 * math.exp(x1 - 3 * x2 - 0.1)
    return np.array([derivative_1, derivative_2])
```

```
def my_steepest_descent_direction(x, P):
    """
    计算归一化最速下降方向，如第9.4.1节所示
    $\Delta x_{nsd} = -(\nabla f(x)^T P^{-1} \nabla f(x))^{-1/2} P^{-1} \nabla f(x)$
    :param x:
    :param P:
    :return:
    """
    sd = -1 * np.linalg.inv(P) @ my_derivative_f(x)
    nsd = (my_derivative_f(x).T @ np.linalg.inv(P) @ my_derivative_f(x)) ** (-1/2) * sd
    return nsd
```

```
def backtracking_line_search(f, df, x, delta_x, alpha, beta):
    """
    回溯线搜索方法
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * np.dot(df(x), delta_x):
        t = beta * t
    return t
```

绘制不同二次范数 $P_1, P_2, P_3$ 下最速下降法的收敛情况。

```
[18]: def plot_convergence_steepest_descent_under_different_quadratic_norm(P1, P2, P3, ax1, ax2, ax3):
    """
    绘制不同二次范数 $P_1, P_2, P_3$ 下最速下降法的收敛情况。
    :param P1:
    :param P2:
    :param P3:
    :param ax1:
    :param ax2:
    :param ax3:
    :return:
    """
    min_x1 = -6
    max_x1 = 6
    min_x2 = -6
    max_x2 = 6
    delta = 0.1
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)
```

for x1_i in range(len(x)):
    for x2_i in range(len(y)):
        x1 = x[x1_i]
        x2 = y[x2_i]
        Z[x2_i][x1_i] = my_f(np.array([x1, x2]))

Ps = [P1, P2, P3]
axs = [ax1, ax2, ax3]
N = len(Ps)
for i in range(len(Ps)):
    P = Ps[i]
    ax = axs[i]
    levels = np.arange(0, 200, 1)
    CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=100)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$x_2$')
    ax.set_title(r'$f(x)$')

    alpha = 0.1
    beta = 0.7

    x0 = np.array([-2, 2])
    num_iter = 20
    x = x0

    delta_x = my_steepest_descent_direction(x, P)
    x_points_2 = np.zeros([num_iter, 2])
    fx_2 = np.zeros([num_iter, 1])
    for iter in range(num_iter):

        if iter < 2:
            e2 = patches.Ellipse((x[0], x[1]),
                                 2 * math.sqrt(1/P[0, 0]),
                                 2 * math.sqrt(1/P[1, 1]),
                                 linewidth=2, fill=False, zorder=2, color='orange')
            ax.add_patch(e2)

        x_points_2[iter] = x
        fx_2[iter] = my_f(x)
        t = backtracking_line_search(my_f, my_derivative_f, x, delta_x, alpha, beta)
        x_next = x + t * delta_x
        x = x_next
        delta_x = my_steepest_descent_direction(x_next, P)

ax.plot(x_points_2[:, 0], x_points_2[:, 1], color='C2', marker='x', label=r'$P_{}$'.format(i))
ax.legend()
ax.set_aspect('equal', adjustable='box')

参考第9.4.1节，通过坐标变换 $\bar{f}(\bar{x}) = f(P^{-1/2}\bar{x})$ 进行解释
其导数计算为 $\nabla\bar{f}(\bar{x}) = P^{-1/2}\nabla f(x)$
其最速下降方向计算为，
$\Delta\bar{x}_{sd} = \nabla\bar{f}(\bar{x})$
$\Delta\bar{x}_{nsd} = \frac{\Delta\bar{x}_{sd}}{|\Delta\bar{x}_{sd}|}$

[19]: def my_f_bar(x_bar, P):
    """
    参考第9.4.1节，通过坐标变换进行解释
    $\bar{f}(\bar{x}) = f(P^{-1/2}\bar{x})$
    :param x_bar:
    :param P:
    :return:
    """
    x = np.linalg.inv(np.sqrt(P)) @ x_bar
    return my_f(x)

def backtracking_line_search_bar(f_bar, df_bar, x, delta_x, alpha, beta, P):
    """
    $\bar{f}$ 的回溯线搜索方法
    :param f_bar:
    :param df_bar:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param P:
    :return:
    """
    t = 1
    while f_bar(x + delta_x * t, P) > f_bar(x, P) + alpha * t * np.dot(df_bar(x, P), delta_x):
        t = beta * t
    return t

def my_derivative_f_bar(x_bar, P):
    """
    $\nabla \bar{f}(\bar{x}) = P^{-1/2} \nabla f(x)$
    :param x_bar:
    :param P:
    :return:
    """
    x = np.linalg.inv(np.sqrt(P)) @ x_bar
    return np.linalg.inv(np.sqrt(P)) @ my_derivative_f(x)

def my_descent_direction(x_bar, P):
    """
    $\Delta \bar{x}_{sd} = \nabla \bar{f}(\bar{x})$
    $\Delta \bar{x}_{nsd} = \dfrac{\Delta \bar{x}_{sd}}{|\Delta \bar{x}_{sd}|}$
    :param x_bar:
    :param P:
    :return:
    """
    sd = -my_derivative_f_bar(x_bar, P)
    nsd = (my_derivative_f_bar(x_bar, P).T @ my_derivative_f_bar(x_bar, P)) ** (-1/2) * sd
    return nsd

绘制在不同坐标变换 $P_1, P_2, P_3$ 下最速下降法的收敛情况

[20]: def plot_convergence_steepest_descent_under_different_coordinate_changes(P1, P2, P3, ax1, ax2, ax3):
    """
    绘制在不同坐标变换 $P_1, P_2, P_3$ 下最速下降法的收敛情况
    :param P1:
    :param P2:
    :param P3:
    :param ax1:
    :param ax2:
    :param ax3:
    :return:
    """
    min_x1 = -6
    max_x1 = 6
    min_x2 = -6
    max_x2 = 6
    delta = 0.1
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

Ps = [P1, P2, P3]
axs = [ax1, ax2, ax3]

N = len(Ps)
for i in range(len(Ps)):
    P = Ps[i]
    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f_bar(np.array([x1, x2]), P)

    ax = axs[i]
    levels = np.arange(0, 200, 1)
    CS = ax.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=100)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_xlabel(r'$x_1$')
    ax.set_ylabel(r'$x_2$')
    ax.set_title(r'$f(x)$')

    alpha = 0.1
    beta = 0.7

    x0 = np.array([-2, 2])
    x0_bar = np.sqrt(P) @ x0
    num_iter = 20
    x_bar = x0_bar
    delta_x_bar = my_descent_direction(x0_bar, P)
    x_points_2 = np.zeros([num_iter, 2])
    fx_2 = np.zeros([num_iter, 1])
    for iter in range(num_iter):

        if iter < 2:
            e2 = patches.Ellipse((x_bar[0], x_bar[1]),
                                 2 * math.sqrt(1),
                                 2 * math.sqrt(1),
                                 linewidth=2, fill=False, zorder=2, color='orange')
            ax.add_patch(e2)
        x_points_2[iter] = x_bar
        fx_2[iter] = my_f_bar(x_bar, P)
        t = backtracking_line_search_bar(my_f_bar, my_derivative_f_bar, x_bar, delta_x_bar, alpha, beta, P)
        x_next = x_bar + t * delta_x_bar

x_bar = x_next
delta_x_bar = my_descent_direction(x_next, P)

ax.plot(x_points_2[:, 0], x_points_2[:, 1], color='C2', marker='x', label=r'$P_{}$'.format(i))
ax.legend()
ax.set_aspect('equal', adjustable='box')

绘制在不同二次范数下最速下降法收敛速度的比较

[21]: def plot_quadratic_norm_convergence_speed_comparison(P1, P2, P3, ax):
    """
    绘制在不同二次范数下最速下降法收敛速度的比较
    """
    min_x1 = -6
    max_x1 = 6
    min_x2 = -6
    max_x2 = 6
    delta = 0.1
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    f_min = my_f(np.array([0.5 * math.log(0.5), 0]))

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([x1, x2]))

    Ps = [P1, P2, P3]
    N = len(Ps)
    for i in range(len(Ps)):
        P = Ps[i]
        levels = np.arange(0, 200, 1)
        alpha = 0.1
        beta = 0.7

        x0 = np.array([-2, 2])
        num_iter = 40
        x = x0

        delta_x = my_steepest_descent_direction(x, P)

x_points_2 = np.zeros([num_iter, 2])
fx_2 = np.zeros([num_iter, 1])
for iter in range(num_iter):
    x_points_2[iter] = x
    fx_2[iter] = my_f(x)
    t = backtracking_line_search(my_f, my_derivative_f, x, delta_x, alpha, beta)
    x_next = x + t * delta_x
    x = x_next
    delta_x = my_steepest_descent_direction(x_next, P)

ax.semilogy(fx_2 - f_min, marker='x', label=r'$P_{}$'.format(i))
ax.legend()
ax.set_xlabel(r'$iteration$')
ax.set_ylabel(r'$f(x)-p^*$')
ax.grid()
plt.show()

[22]: def plot_2d_graph():
    plt.figure(figsize=(12, 8))
    ax1 = plt.subplot(2, 3, 1)
    ax2 = plt.subplot(2, 3, 2)
    ax3 = plt.subplot(2, 3, 3)
    P1 = np.array([[1, 0], [0, 1]])
    P2 = np.array([[0.5, 0], [0, 2]])
    P3 = np.array([[2, 0], [0, 0.5]])
    plot_convergence_steepest_descent_under_different_quadratic_norm(P1, P2, P3, ax1, ax2, ax3)

    ax1 = plt.subplot(2, 3, 4)
    ax2 = plt.subplot(2, 3, 5)
    ax3 = plt.subplot(2, 3, 6)
    plot_convergence_steepest_descent_under_different_coordinate_changes(P1, P2, P3, ax1, ax2, ax3)
    plt.show()

def plot_convergence_speed_line():
    ax = plt.subplot(1, 1, 1)
    P1 = np.array([[1, 0], [0, 1]])
    P2 = np.array([[0.5, 0], [0, 2]])
    P3 = np.array([[2, 0], [0, 0.5]])
    plot_quadratic_norm_convergence_speed_comparison(P1, P2, P3, ax=ax)
    plt.show()

[23]: if __name__ == "__main__":
    plot_2d_graph()

plot_convergence_speed_line()

![](img/b015cc96619af130165835e8cb024601_153_0.png)

![](img/b015cc96619af130165835e8cb024601_153_1.png)

## 第9.5.4节 示例 图9.19 图9.20 NL20

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/8/2022
# version ='1.0'
```

### 0.0.1 演示：$R^2$空间中非二次问题的牛顿法

在教科书 {book-convex-2004} 的第9.5节“牛顿法”中，讨论了以下$R^2$空间中的最小化问题。在本演示中，我们用Python实现了一个实验，以进一步可视化牛顿法的二次收敛性。

$$\min f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$$

第一张图将展示显示牛顿迭代过程的实验结果。
在图中，还绘制了椭球体 $\{x^{(k)} + x|x^T\nabla^2 f(x) = 1\}$，以可视化这些椭球体如何很好地近似次水平集的形状。这些椭球体首先在极坐标系中绘制，然后进行相应的旋转。
第二张图是显示误差与迭代次数关系的实验结果。
更多关于在Jupyter笔记本中设置演示以供练习的细节，可以从课程的JupyterLab网页访问：
JupyterLab网页。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')
```

$f(x_1, x_2) = e^{x_1+3x_2-0.1} + e^{x_1-3x_2-0.1} + e^{-x_1-0.1}$
然后可以相应地推导出 $\nabla f(x_1, x_2)$ 和 $\nabla^2 f(x_1, x_2)$。

```python
[27]: def my_f(x):
    """
    $f(x_1, x_2) = e^{x_1+3x_2-0.1}+e^{x_1-3x_2-0.1}+e^{-x_1-0.1}$
    :param x:
    :return:
    """
    x1 = x[0, 0]
    x2 = x[1, 0]
    return math.exp(x1 + 3 * x2 - 0.1) + math.exp(x1 - 3 * x2 - 0.1) + math.exp(-x1 - 0.1)

def my_gradient_f(x):
    """
    $\nabla f(x_1, x_2)$
    :param x:
    :return:
    """
    x1 = x[0, 0]
    x2 = x[1, 0]
    gradient_1 = 1 * math.exp(x1 + 3 * x2 - 0.1) + 1 * math.exp(x1 - 3 * x2 - 0.1) - math.exp(-x1 - 0.1)
    gradient_2 = 3 * math.exp(x1 + 3 * x2 - 0.1) - 3 * math.exp(x1 - 3 * x2 - 0.1)
    return np.array([[gradient_1], [gradient_2]])

def my_hessian_f(x):
    """
    $\nabla^2 f(x_1, x_2)$
    :param x:
    :return:
    """
    x1 = x[0, 0]
    x2 = x[1, 0]
    x11 = math.exp(x1 + 3 * x2 - 0.1) + math.exp(x1 - 3 * x2 - 0.1) + math.exp(-x1 - 0.1)
    x12 = 3 * math.exp(x1 + 3 * x2 - 0.1) - 3 * math.exp(x1 - 3 * x2 - 0.1)
    x21 = 3 * math.exp(x1 + 3 * x2 - 0.1) - 3 * math.exp(x1 - 3 * x2 - 0.1)
    x22 = 9 * math.exp(x1 + 3 * x2 - 0.1) + 9 * math.exp(x1 - 3 * x2 - 0.1)
    return np.array([[x11, x12], [x21, x22]])
```

```python
[28]: def my_newton_step_decrement(x):
    """
    计算牛顿步长 $\Delta x_{nt} = -[\nabla^2 f(x)]^{-1}\nabla f(x) $
    :param x:
    :return:
    """
    gradient = my_gradient_f(x)
    hessian = my_hessian_f(x)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

回溯线搜索

```python
[29]: def backtracking_line_search(f, df, x, delta_x, alpha, beta):
    """
    回溯线搜索
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * ((df(x).T @ delta_x).item()):
        t = beta * t
    return t
```

根据 $X^TPX = 1$ 绘制二维椭圆

```python
[30]: def plot_ellipse_by_matrix(P, N):
    """
    根据 $X^TPX=1$ 绘制二维椭圆
    :param P:
    :param N:
    :return:
    """
    W, V = np.linalg.eig(P)
    a = 1 / np.sqrt(W[0])
    b = 1 / np.sqrt(W[1])

    n_p = N
    y = np.zeros((n_p + 1, 2, 1), dtype='complex_')
    for i in range(n_p + 1):
        omega = i * 2 * np.pi / n_p
        y[i, 0, 0] = a * np.cos(omega)
        y[i, 1, 0] = b * np.sin(omega)

    x = np.zeros((n_p + 1, 2, 1), dtype='complex_')
    for i in range(n_p+1):
        x[i] = V @ y[i]

    return x
```

绘制牛顿法在非二次问题上的收敛性

```python
[31]: def plot_convergence_Newton_method_non_quadratic_problem(ax1, ax2):
    """
    绘制牛顿法在非二次问题上的收敛性
    :param ax1:
    :param ax2:
    :return:
    """
    min_x1 = -6
    max_x1 = 6
    min_x2 = -6
    max_x2 = 6
    delta = 0.1
    x = np.arange(min_x1, max_x1, delta)
    y = np.arange(min_x2, max_x2, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    f_min = my_f(np.array([[0.5 * math.log(0.5)], [0]]))

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([[x1], [x2]]))

    levels = np.arange(0, 200, 1)
    CS = ax1.contour(X, Y, Z, linestyles='dashed', levels=levels, vmin=0, vmax=100)
    ax1.clabel(CS, fontsize=6, inline=True)

    alpha = 0.1
    beta = 0.7

    x0 = np.array([[-2], [2]])
    x = x0
    epsilon = 1e-10
    x_nt, decrement = my_newton_step_decrement(x)

    x_points = [x]
    fx = [my_f(x)]
    iter = 0
    while decrement/2 > epsilon:
        if iter < 4:
            hessian = my_hessian_f(x)
            v = plot_ellipse_by_matrix(hessian, 100)
            if iter == 0:
                ax1.plot(v[:,0, 0] + x[0, 0], v[:, 1, 0] + x[1, 0], color='red', label=r'ellipsoid {$x^{(k)}$+$x$||$x^T\nabla^2f(x) x$|=1}')
            else:
                ax1.plot(v[:, 0, 0] + x[0, 0], v[:, 1, 0] + x[1, 0], color='red')

        print('Info: decrement = {}, fx={}'.format(decrement, fx[-1]))
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta)
        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x)
        x_points.append(x)
        fx.append(my_f(x))
        iter = iter + 1

    x_points_arr = np.array(x_points)
    ax1.plot(x_points_arr[:, 0], x_points_arr[:, 1], color='orange', marker='x', label='Newton descent')
    ax1.set_aspect('equal', adjustable='box')

    ax1.legend()
    ax1.set_xlabel(r'$x_1$')
    ax1.set_ylabel(r'$x_2$')
    ax1.set_title('f(x)')
    ax1.grid()

    ax2.semilogy(np.array(fx) - f_min, marker='x', label=r"Newton's method")
    ax2.grid()
    ax2.legend()
    ax2.set_xlabel('iteration')
    ax2.set_title(r'$f(x)-p^*$')
```

```python
[32]: if __name__ == "__main__":
    plt.figure(figsize=(12, 4))
    ax1 = plt.subplot(1, 2, 1)
    ax2 = plt.subplot(1, 2, 2)
    plot_convergence_Newton_method_non_quadratic_problem(ax1, ax2)
    plt.show()
```

信息：递减量 = 56.08379137236919, fx=56.08864708694752
信息：递减量 = 20.544693771769133, fx=20.64118055708189
信息：递减量 = 6.504104930498762, fx=7.735530321112772
信息：递减量 = 1.863169567888173, fx=3.834226632104615
信息：递减量 = 0.2945024327349721, fx=2.7288202455773005
信息：递减量 = 0.011330021613312004, fx=2.565080282137771
信息：递减量 = 1.6854976031371432e-05, fx=2.559275132359505

![](img/b015cc96619af130165835e8cb024601_160_0.png)

![](img/b015cc96619af130165835e8cb024601_160_1.png)

## 第9.5.4节 示例 图9.21 图9.22 NL21

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/8/2022
# version ='1.0'
```

### 0.0.1 演示：$R^{100}$空间中对数障碍函数的牛顿法

在教科书 {book-convex-2004} 的第9.5节“牛顿法”中，讨论了以下$R^{100}$空间中的最小化问题。在本演示中，我们用Python实现了一个实验，以进一步可视化牛顿法在回溯线搜索和精确线搜索之间的二次收敛性，以及参数 $(\alpha, \beta)$ 对牛顿法性能的影响。

$$\min f(x) = c^T x - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其中，$m = 500, n = 100$。$f(x)$ 的梯度和海森矩阵为

$$\nabla f(x) = c + A^T(1/(b - Ax))$$
$$\nabla^2 f(x) = A^T diag(1/(b - Ax)^2) A$$

在实验中的精确线搜索中，不幸的是，对于

$$t = \arg\min_{s \ge 0} f(x + s \Delta x)$$

的解没有解析形式，因此使用scipy.optimize.minimize进行数值计算，其边界为

$$0 < s < s_{upper} = \max_{s>0} \{s | x + s \Delta x \in \mathcal{D}_f\}$$

在scipy.optimize.minimize中，模拟了‘Powell’方法，数值容差为1e-12。

第一个实验结果是比较牛顿法中的回溯线搜索与精确线搜索。

第二个实验结果展示了在回溯线搜索中，不同 $\alpha, \beta$ 对应的牛顿迭代次数。

更多关于在Jupyter notebook中设置演示以供练习的细节，可以从课程的JupyterLab网页访问：

JupyterLab网页。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.optimize import minimize
from numpy import linalg as LA
from matplotlib import patches
```

$f(x) = c^T x - \sum_{i=1}^{m} \log(b_i - a_i^T x)$

$f(x)$的梯度，$\nabla f(x) = c + A^T(1/(b - Ax))$

$f(x)$的海森矩阵，$\nabla^2 f(x) = A^T diag(1/(b - Ax)^2)A$

x的可行性：$b - Ax \succeq 0$

```python
def my_f_fesasible(x, c, b, A):
    """
    x的可行性：$b-Ax \succeq 0$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return np.all(b - A @ x > 0)


def my_f(x, c, b, A):
    """
    $f(x)=c^T x - \displaystyle{\sum_{i=1}^{m}\log(b_i-a_i^Tx)}$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()


def my_gradient_f(x, c, b, A):
    """
    $f(x)$的梯度，$\nabla f(x) = c + A^T (1/(b-Ax))$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    return c + np.sum(A.T @ (1 / (b - A @ x)), axis=1).reshape((-1, 1))


def my_hessian_f(x, c, b, A):
    """
    $f(x)$的海森矩阵，$\nabla^2 f(x) = A^T diag(1/(b-Ax)^2) A$
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    n = len(x)
    m = len(b)
    diag = np.diag(np.squeeze(1 / ((b - A @ x) ** 2)))
    hessian = A.T @ diag @ A
    return hessian
```

```python
def my_newton_step_decrement(x, c, b, A):
    """
    计算牛顿衰减量
    :param x:
    :param c:
    :param b:
    :param A:
    :return:
    """
    gradient = my_gradient_f(x, c, b, A)
    hessian = my_hessian_f(x, c, b, A)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    while (not my_f_fesasible(x + delta_x * t, *args)) \
            or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
        t = beta * t
    return t
```

获取t的上界，满足 $b - A(x + t\Delta x) \succeq 0$

```python
def get_upper_bound_t(x, dx, c, b, A):
    """
    获取$t$的上界，满足 $b-A(x+t\Delta x) \succeq 0$
    :param x:
    :param dx:
    :param c:
    :param b:
    :param A:
    :return:
    """
    y = b - A @ x
    z = A @ dx
    t_bounds = np.array([np.inf if z[i] <= 0 else y[i][0] / z[i][0] for i in range(len(z))])
    t_upper_bound = np.amin(t_bounds)
    if t_upper_bound == 0:
        raise RuntimeError("get_upper_bound_t error")
    return t_upper_bound
```

使用scipy.optimize.minimize进行数值计算来解决精确线搜索问题。
在scipy.optimize.minimize中，模拟了'Powell'方法，数值容差为1e-12。

```python
def exact_line_search(f, x, dx, method, args):
    """
    使用scipy.optimize.minimize进行数值计算来解决精确线搜索问题。
    在scipy.optimize.minimize中，模拟了'Powell'方法，数值容差为1e-12。
    :param f:
    :param x:
    :param dx:
    :param method:
    :param args:
    :return:
    """
    def exact_line_search_min_f(s, f, x, dx, args):
        return f(x + s * dx, *args)

    s_upper_bound = get_upper_bound_t(x, dx, *args)
    s0 = s_upper_bound * 0.5
    epsilon = 1e-12
    gamma = 0.8
    while True:
        res = minimize(exact_line_search_min_f, s0, args=(f, x, dx, args),
                       bounds=[(0, s_upper_bound)], method=method)
        if res.success:
            if f(x + res.x * dx, *args) - f(x, *args) < 0 or np.abs(f(x, *args) - f(x + res.x * dx, *args)) < epsilon:
                break
            else:
                s0 = res.x * gamma
        else:
            s0 = s0 * gamma
    return res.x
```

绘制应用于对数障碍函数的牛顿法的收敛性，使用回溯线搜索或精确线搜索

```python
def plot_convergence_newton_method_log_barrier(ax1, ax2):
    """
    绘制应用于对数障碍函数的牛顿法的收敛性，使用回溯线搜索或精确线搜索。
    :param ax1:
    :param ax2:
    :return:
    """
    np.random.seed(1)
    m = 500
    n = 100
    A = np.random.rand(m, n)

    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    Lambda = -1 * np.random.rand(m, 1)
    c = A.T @ Lambda
    inv_Lambda = 1 / Lambda
    b = -1 * inv_Lambda
    f_min = -np.sum(np.log(b)).item()

    args = (c, b, A)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-10

    # 回溯线搜索
    x0 = -1 * np.ones([n, 1])
    x = x0
    x_nt, decrement = my_newton_step_decrement(x, c, b, A)
    fx = [my_f(x, *args)]
    tx = []
    iteration = 0
    while decrement / 2 > epsilon:
        print('Info: decrement = {}, fx={}'.format(decrement, fx[-1]))
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        tx.append(t)
        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, c, b, A)

        fx.append(my_f(x, *args))
        iteration = iteration + 1

    ax = plt.subplot(1, 2, 1)
    ax.semilogy(np.array(fx) - f_min, marker='x', label=r"backtracking line")

    ax = plt.subplot(1, 2, 2)
    ax.plot(np.arange(1, len(tx) + 1), tx, marker='+', label=r"backtracking line")

    x0 = -1 * np.ones([n, 1])
    x = x0
    x_nt, decrement = my_newton_step_decrement(x, c, b, A)
    fx = [my_f(x, *args)]
    tx = []
    iteration = 0
    while decrement / 2 > epsilon:
        print('Info: decrement = {}, fx={}'.format(decrement, fx[-1]))
        method = 'Powell'
        t = exact_line_search(my_f, x, x_nt, method, args)
        tx.append(t)
        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, c, b, A)
        fx.append(my_f(x, *args))
        iteration = iteration + 1

    ax1.semilogy(np.array(fx) - f_min, marker='x', label=r"exact line (Powell)")
    ax1.grid()
    ax1.legend()
    ax1.set_xlabel('iteration')
    ax1.set_title(r'$f(x)-p^*$')

    ax2.plot(np.arange(1, len(tx) + 1), tx, marker='+', label=r"exact line (Powell)")
    ax2.grid()
    ax2.legend()
    ax2.set_xlabel('iteration')
    ax2.set_title(r't in each step of line search')
```

```python
def plot_newton_method_convergence_different_alpha_beta(m, n, alphas, betas):
    np.random.seed(1)

    A = np.random.rand(m, n)

    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    Lambda = -1 * np.random.rand(m, 1)
    c = A.T @ Lambda
    inv_Lambda = 1 / Lambda
    b = -1 * inv_Lambda
    f_min = -np.sum(np.log(b)).item()

    args = (c, b, A)
    epsilon = 1e-10
    for alpha in alphas:
        print('Info: alpha={}'.format(alpha))

        num_iters = []

        for beta in betas:
            print('Info: beta={}'.format(beta))
            # 回溯线搜索
            x0 = -1 * np.ones([n, 1])
            x = x0
            x_nt, decrement = my_newton_step_decrement(x, c, b, A)
            fx = []
            tx = []
            fx.append(my_f(x, *args))
            iter = 0
            while decrement / 2 > epsilon:
                #print('decrement = {}, fx={}'.format(decrement, fx[-1]))
                t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
                tx.append(t)
                x_next = x + t * x_nt
                x = x_next
                x_nt, decrement = my_newton_step_decrement(x, c, b, A)

                fx.append(my_f(x, *args))
                iter = iter + 1

            num_iters.append(iter)

        ax = plt.subplot(1, 1, 1)
        ax.plot(betas, num_iters, marker='+', fillstyle='none', linestyle='dashed', label=r"$\alpha={:.4f}$".format(alpha))

        ax.yaxis.set_major_formatter(FormatStrFormatter('%d'))
        ax.grid()
        ax.legend()
        ax.set_xlabel(r'$\beta$')
        ax.set_title(r'num. of iterations')
```

```python
def plot_convergence():
    plt.figure(figsize=(12, 4))
    ax1 = plt.subplot(1, 2, 1)
    ax2 = plt.subplot(1, 2, 2)
    plot_convergence_newton_method_log_barrier(ax1, ax2)
    plt.show()
```

```python
def plot_convergences():
    plt.figure(figsize=(12, 4))
    m = 50
    n = 10
    num_beta = 8
    num_alpha_1 = 2
    num_alpha_2 = 5
    num_alpha_3 = 5
    alphas = np.concatenate([np.linspace(0.005, 0.45 - (0.45-0.005)/num_alpha_1, num=num_alpha_1),
                             np.linspace(0.45, 0.49 - (0.49-0.45)/num_alpha_2, num=num_alpha_2),
                             np.linspace(0.49, 0.5, num=num_alpha_3)])
    betas = np.linspace(0.2, 0.9, num=num_beta)
    plot_newton_method_convergence_different_alpha_beta(m=m, n=n, alphas=alphas, betas=betas)
    plt.show()
```

## 第9.5.4节_示例_图9.23_NL22

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/8/2022
# version ='1.0'
```

## 0.0.1 演示：在$R^{5000}$示例上实现牛顿法的实验

在教材 {book-convex-2004} 的第9.5节“牛顿法”中，讨论了一个在$R^{10000}$中的挑战性实验。在本演示中，类似的极小化问题是

$$\min f(x) = -\sum_{i=1}^n \log(1 - x_i^2) - \sum_{i=1}^m \log(b_i - a_i^T x)$$

其梯度和海森矩阵为

$$\nabla f(x) = \left[ \frac{2x}{1-x^2} \right] + A^T \frac{1}{(b-Ax)}$$

$$\nabla^2 f(x) = \mathbf{diag}(\left[ \frac{2}{1-x^2} + \frac{4x^2}{(1-x^2)^2} \right]) + A^T \mathbf{diag}(\left[ \frac{1}{(b-Ax)^2} \right]) A$$

生成$A, b$的步骤如下，以确保极小化问题可解（即$\nabla f(x) = 0$）

-   随机生成$A = [a_{i,j}] \in R^{m \times n}$，其中$a_{i,j} \in (0, 1)$
-   随机生成$\lambda \in (0, \gamma)^m$，其中$\gamma$是一个启发式的范围限制（例如在实验中$\gamma = 0.1$）
-   生成$\beta = A^T \lambda$
-   令$x = \frac{1 - \sqrt{(1+\beta^2)}}{\beta}$，此时$0 < x < 1$
-   令$b = \frac{1}{\lambda} + Ax$

在牛顿法中，起始点$x_0$被设置为$-1 + \epsilon$，其中$\epsilon$是边界值。

在回溯线搜索中，$\alpha = 0.01$，$\beta = 0.5$。

实验结果对应$n = 5000, m = 50000$。

更多关于在Jupyter笔记本中设置演示以供实践的细节，可以从课程的JupyterLab网页访问：

[JupyterLab 网页。](http://JupyterLab%20webpage.)

```python
import numpy as np
import matplotlib.pyplot as plt
```

```python
def my_f_fesasible(x, b, A):
    return np.all(b - A @ x > 0) and np.all(x ** 2 < 1)

def my_f(x, b, A):
    return - (np.sum(np.log(1 - x ** 2))).item() - (np.sum(np.log(b - A @ x))).item()

def my_gradient_f(x, b, A):
    return 2 * (x / (1 - x ** 2)) + A.T @ (1 / (b - A @ x))

def my_hessian_f(x, b, A):
    P_I = np.diag(np.squeeze(2 / (1 - x ** 2) + 4 * ((x ** 2) / ((1 - x ** 2) ** 2))))
    diag = np.diag(np.squeeze(1 / ((b - A @ x) ** 2)))
    P_II = A.T @ diag @ A
    hessian = P_I + P_II
    return hessian
```

```python
def my_newton_step_decrement(x, args):
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    t = 1  # / np.linalg.norm(delta_x)
    while (not my_f_fesasible(x + delta_x * t, *args)) or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
        t = beta * t
    return t
```

```python
def plot_convergence(m, n):
    np.random.seed(1)
    A = np.random.rand(m, n)
    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    scale = 0.1
    Lambda = np.random.rand(m, 1) * scale
    Beta = A.T @ Lambda
    xp = (1 - np.sqrt(1 + Beta ** 2)) / Beta
    b = 1 / Lambda + A @ xp
    diff = A.T @ (1 / (b - A @ xp)) + (2 * xp) / (1 - xp ** 2)

    args = (b, A)
    f_min = my_f(xp, *args)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-10

    # 回溯线搜索
    initial_margin = 1e-9
    x0 = -(1 - initial_margin) * np.ones([n, 1])
    x = x0
    x_nt, decrement = my_newton_step_decrement(x, args)
    fx = [my_f(x, *args)]
    iteration = 0
    while decrement / 2 > epsilon:
        print('Info: decrement = {}, fx={}'.format(decrement, fx[-1]))
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, *args)
        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        fx.append(my_f(x, *args))
        iteration = iteration + 1

    print('Info: decrement = {}, fx={}'.format(decrement, fx[-1]))
    ax = plt.subplot(1, 1, 1)
    ax.semilogy(np.array(fx) - f_min, marker='x', label=r"回溯线搜索")
    diff = np.max((x - xp) ** 2)
    ax.grid()
    ax.legend()
    plt.show()
```

```python
if __name__ == "__main__":
    plot_convergence(m=500, n=50)
```

Info: decrement = 49.999998849887014, fx=-694.5163478873955
Info: decrement = 49.9999769977403, fx=-729.1737063653364
Info: decrement = 49.99995399548084, fx=-763.8310642932206
Info: decrement = 49.99990799096594, fx=-798.4884194140241
Info: decrement = 49.9998159819452, fx=-833.1457716268344
Info: decrement = 49.9996319639461, fx=-867.803116854456
Info: decrement = 49.9992639281139, fx=-902.4604482608875
Info: decrement = 49.99852785711425, fx=-937.1177520743875
Info: decrement = 49.997055717773, fx=-971.7750006972865
Info: decrement = 49.99411144972505, fx=-1006.4321389037709
Info: decrement = 49.9882229561669, fx=-1041.0890562893383
Info: decrement = 49.9764461391987, fx=-1075.7455320401723
Info: decrement = 49.9528931858477, fx=-1110.4011245311826
Info: decrement = 49.99057900014233, fx=-1145.0549505586293
Info: decrement = 49.98115945211701, fx=-1179.7052438787514
Info: decrement = 49.962324711093046, fx=-1214.3484726637962
Info: decrement = 49.92467264585707, fx=-1248.9775758968988
Info: decrement = 49.84943815625411, fx=-1283.5784420961415
Info: decrement = 49.69924752914632, fx=-1318.1228904862783
Info: decrement = 49.3999779867862, fx=-1352.554728121016
Info: decrement = 48.80587209009742, fx=-1386.7622423169594
Info: decrement = 47.63528241634019, fx=-1420.524690793722
Info: decrement = 45.36368591389881, fx=-1453.411241937931
Info: decrement = 41.09128585586298, fx=-1484.6021879632126
Info: decrement = 33.565741568976975, fx=-1512.6203822610116
Info: decrement = 22.052833367881874, fx=-1535.1124749988467
Info: decrement = 9.091917181699472, fx=-1549.362671195753
Info: decrement = 1.3993876230102287, fx=-1554.8369143104514
Info: decrement = 0.029377790602597702, fx=-1555.5977741238737
Info: decrement = 1.2702170328138883e-05, fx=-1555.6126614812842
Info: decrement = 3.1169253330516758e-12, fx=-1555.6126678343658

```python
if __name__ == "__main__":
    plot_convergence()
```

Info: decrement = 362323.44212318596, fx=10708.415081997518
Info: decrement = 103531.35070689616, fx=5112.829186776474
Info: decrement = 26278.612109819627, fx=1952.5140885196042
Info: decrement = 5594.656629935972, fx=387.0581214364322
Info: decrement = 994.3657503259442, fx=-248.428895882471
Info: decrement = 121.85473579180382, fx=-454.11347692075196
Info: decrement = 42.36951979461891, fx=-468.69662480361245
Info: decrement = 7.113290958291637, fx=-494.326516635465
Info: decrement = 0.2058883928122684, fx=-498.2332412562066
Info: decrement = 0.000252259876912867, fx=-498.3383970539071
Info: decrement = 7.480699915281414e-10, fx=-498.3385233201702
Info: decrement = 362323.44212318596, fx=10708.415081997518
Info: decrement = 45059.779348096345, fx=2882.272251583853
Info: decrement = 932.9529471832429, fx=-272.02747838423943
Info: decrement = 19.843308234851897, fx=-485.00132897901585
Info: decrement = 2.5805026109135794, fx=-494.1272857669663
Info: decrement = 1.9581945580712197, fx=-496.36342447471776
Info: decrement = 0.8747436912035897, fx=-497.62979909512717
Info: decrement = 0.12321785973502294, fx=-498.2760712255426
Info: decrement = 0.00040296245373302834, fx=-498.3383212555648
Info: decrement = 1.657418639042679e-09, fx=-498.3385233197156

C:\Users\Edwin\AppData\Local\Temp/ipykernel_28592/481232026.py:22:
RuntimeWarning: invalid value encountered in log
    return (c.T @ x - np.sum(np.log(b - A @ x))).item()

![](img/b015cc96619af130165835e8cb024601_169_0.png)

```python
if __name__ == "__main__":
    plot_convergences()
```

Info: alpha=0.005
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.2275
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.45
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.458
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.46599999999999997
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.474
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.482
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.49
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.4925
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.495
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.4975
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9
Info: alpha=0.5
Info: beta=0.2
Info: beta=0.3
Info: beta=0.4
Info: beta=0.5
Info: beta=0.6
Info: beta=0.7
Info: beta=0.8
Info: beta=0.9

![](img/b015cc96619af130165835e8cb024601_172_0.png)

## 第 9.5.4 节 示例 NL23

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/9/2022
# version ='1.0'
```

### 0.0.1 演示：牛顿法仿射不变性实验

在教科书 {book-convex-2004} 的第 9.5 节“牛顿法”中，讨论了牛顿法的仿射不变性。作为一个例子，研究了一族由参数 $\gamma$ 索引的问题。在本演示中，我们用 Python 实现了一个实验来展示牛顿法的这种仿射不变性。

最小化问题是

$$\bar{f}(\bar{x}) = c^T T \bar{x} - \sum_{i=1}^m \log(b_i - a_i^T T \bar{x})$$

其中，$x \in R^n, n = 100, m = 500$。

$$T = \mathbf{diag}((1, \gamma^{1/n}, \gamma^{2/n}, ..., \gamma^{(n-1)/n})) + E_{\delta}$$

其中 $E_{\delta}$ 是一个系数为随机数 $e_{i,j}$ 的矩阵，且 $e_{i,j} \in (0, \delta)$。$E_{\delta}$ 被视为噪声。

在牛顿法的实现中，$\bar{f}(\bar{x})$ 的梯度和海森矩阵为

$$\nabla \bar{f}(\bar{x}) = T^T \left( c + A^T \left( \frac{1}{b - AT\bar{x}} \right) \right)$$
$$\nabla^2 \bar{f}(\bar{x}) = T^T A^T \left( \frac{1}{b - AT\bar{x}} \right) AT$$

在实验中，$\gamma = 10^{-2:0.5:2}$。使用回溯线搜索，参数为 $\alpha = 0.01, \beta = 0.5$。

在第一个实验结果中，牛顿法的仿射不变性被清晰地可视化。

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可以从课程的 JupyterLab 网页访问：

JupyterLab 网页。

```python
[2]: import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

```python
[3]: def my_f_fesasible(x, c, b, A, T):
    return np.all(b - A @ (T @ x) > 0)

def my_f(x, c, b, A, T):
    return (c.T @ (T @ x) - np.sum(np.log(b - A @ (T @ x)))).item()

def my_gradient_f(x, c, b, A, T):
    return (T.T @ c) + T.T @ (A.T @ (1 / (b - A @ (T @ x))))

def my_hessian_f(x, c, b, A, T):
    diag = np.diag(np.squeeze(1 / ((b - A @ (T @ x)) ** 2)))
    hessian = T.T @ (A.T @ diag @ A) @ T
    return hessian
```

```python
[4]: def my_newton_step_decrement(x, args):
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

```python
[5]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    t = 1
    while (not my_f_fesasible(x + delta_x * t, *args)) \
            or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
        t = beta * t
    return t
```

```python
[6]: def plot_convergence(m, n, gammas):
    np.random.seed(1)
    A = np.random.rand(m, n)

    if not np.linalg.matrix_rank(A) == n:
        raise RuntimeError("rank(A) should be equal to n!")

    Lambda = -1 * np.random.rand(m, 1)
    c = A.T @ Lambda
    inv_Lambda = 1 / Lambda
    b = -1 * inv_Lambda
    f_min = -np.sum(np.log(b)).item()

    args = (c, b, A)
    epsilon = 1e-10
    alpha = 0.01
    beta = 0.5

    for gamma in gammas:
        #print('Info: gamma={}'.format(gamma))
        sigma = 0.1
        T = np.diag(np.array([gamma ** (k * 1.0 / n) for k in range(n)])) + sigma * np.random.rand(n, n)

        args = (c, b, A, T)
        x0 = -1 * (np.linalg.inv(T) @ (np.ones([n, 1])))
        x = x0
        x_nt, decrement = my_newton_step_decrement(x, args)
        fx = [my_f(x, *args)]
        decrements = [decrement]
        iteration = 0
        while decrement / 2 > epsilon:
            #print('Info: [{}] decrement={}, fx={}'.format(iteration, decrement, fx[-1]))
            t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
            x_next = x + t * x_nt
            x = x_next
            x_nt, decrement = my_newton_step_decrement(x, args)
            fx.append(my_f(x, *args))
            decrements.append(decrement)
            iteration = iteration + 1

        ax = plt.subplot(1, 2, 1)
        ax.semilogy(np.array(fx) - f_min, marker='+', fillstyle='none', linestyle='dashed', label=r'$\gamma={:.3f}$'.format(gamma))
        ax2 = plt.subplot(1, 2, 2)
        ax2.semilogy(decrements, marker='+', fillstyle='none', linestyle='dashed',
                     label=r'$\gamma={:.3f}$'.format(gamma))

    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.grid()
    ax.legend()
    ax.set_xlabel(r'iteration')
    ax.set_title(r'$f(x)-p^*$')

    ax2.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax2.grid()
    ax2.legend()
    ax2.set_xlabel(r'iteration')
    ax2.set_title(r'Newton decrement $\lambda^2(x)$')

    plt.show()
```

```python
[7]: if __name__ == "__main__":
    gammas = 10 ** np.linspace(-2, 2, 8)
    plot_convergence(m=500, n=100, gammas=gammas)
```

## 第 9.6.5 节 图 9.25 NL24

2022年5月15日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 5/9/2022
# version ='1.0'
```

### 0.0.1 演示：一族自协调函数收敛率的实验

在教科书 {book-convex-2004} 的第 9.6 节“自协调”中，讨论了牛顿法对自协调函数的分析。牛顿迭代次数的上界为，

$$\frac{20 - 8\alpha}{\alpha\beta(1 - 2\alpha)^2}(f(x^{(0)}) - p^*) + \log_2 \log_2(1/\epsilon)$$

给定容差 $\epsilon = 1e - 10$，$\alpha = 0.1$，$\beta = 0.8$，该上界为

$$375(f(x^{(0)}) - p^*) + 6 \quad (1)$$

在教科书中，设计了一个实验来比较上述上界与最小化一族自协调函数所需的实际迭代次数。

$$f(x) = -\sum_{i=1}^{m} \log(b_i - a_i^T x)$$

在本演示中，重复该实验以进一步可视化结论。

在实验中，$A$ 的系数由均值为零、方差为单位的独立正态分布生成。为了使最小化问题始终可行，$b$ 的生成遵循 $b = \xi + Ax'$，其中，$\xi \in (0, 1)^m$，$x' \in (-1, 1)^n$，即 $x' \in \mathcal{D}_f$。然而，最小化问题可能不是下有界的。那些具有 $(A, b)$ 对的无界问题将被丢弃。

在牛顿法中，起始点取为 $x^{(0)} = x^* + sv$，其中 $v \in (0,1)^n$ 且 $\|v\|_2 = 1$。$s \in (0, S)$ 随机选取，其中 $S = \max\{s|x^* + sv \in \mathcal{D}_f\}$。

在实验中，总共随机生成 $N$ 对 $(A, b)$，每对作为一个问题实例。

在每个问题中，随机选择 $K$ 个不同的 $s$ 值作为牛顿法的不同起始点。

第一个实验结果清楚地表明，来自公式 [1] 的上界过于保守。

更多关于在 Jupiter notebook 中设置演示以供实践的细节，可以从课程的 JupyterLab 网页访问：

JupyterLab 网页。

```python
import numpy as np
import math
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

```python
def my_f_feasible(x, A, b):
    return np.all(b - A @ x > 0)

def my_f(x, A, b):
    return - np.sum(np.log(b - A @ x)).item()

def my_gradient_f(x, A, b):
    return A.T @ (1 / (b - A @ x))

def my_hessian_f(x, A, b):
    diag = np.diag(np.squeeze(1 / ((b - A @ x) ** 2)))
    hessian = A.T @ diag @ A
    return hessian
```

```python
def get_max_bound(x0, v, A, b):
    m = A.shape[0]
    nominator = b - A @ x0
    if not np.all(nominator > 0):
        raise RuntimeError('b-Ax0 should be larger than zeros')
    
    s = (b - A @ x0) / (A @ v)
    infs = np.inf * np.ones((m, 1))
    s_clipped = np.where(s > 0, s, infs)
    return np.min(s_clipped)
```

```python
def my_newton_step_decrement(x, args):
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
```

```python
hessian_inv = np.linalg.inv(hessian)
x_nt = -1 * hessian_inv @ gradient
decrement = -1 * gradient.T @ x_nt
return x_nt, decrement.item()
```

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    t = 1
    while (not my_f_feasible(x + delta_x * t, *args)) \
            or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
        t = beta * t
    return t
```

```python
def generate_an_experiment(n_, m_, seed_, alpha_, beta_):
    n = n_
    m = m_
    alpha = alpha_
    beta = beta_
    np.random.seed(seed_)
    converged = False
    A = None
    b = None
    x0 = None
    x_p = None

    converged_trial = 0
    while not converged:
        #print('Info: [{}] convergence trial.'.format(converged_trial))
        converged_trial = converged_trial + 1
        converged = True

        mu, sigma = 0, 1
        A = np.random.normal(mu, sigma, (m, n))

        u = 10
        x0 = np.random.rand(n, 1) * (2 * u) - u
        b0 = A @ x0

        b_noise_scale = 100
        b = b0 + np.random.rand(m, 1) * b_noise_scale

        args = (A, b)
        epsilon_decrement = 1e-15
        epsilon_f = 1e-12

        x = x0
        x_nt, decrement = my_newton_step_decrement(x, args)
        iteration = 0
        f_last = my_f(x, *args)
        f_current = my_f(x, *args)
        while decrement / 2 > epsilon_decrement or math.fabs(f_current - f_last) > epsilon_f:
            t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
            x_next = x + t * x_nt
            x = x_next
            x_nt, decrement = my_newton_step_decrement(x, args)
            f_last, f_current = f_current, my_f(x, *args)
            iteration = iteration + 1
            if iteration > 100:
                converged = False
                break
        x_p = x
    return converged, A, b, x_p, x0
```

```python
def plot_self_concordant_convergence_statistics(ns, ms, num_epoch):
    indices = [i+1 for i in range(len(ns))]
    plt.figure(figsize=(12, 4))
    for n, m, index in zip(ns, ms, indices):
        ax = plt.subplot(1, len(indices), index)
        seeds = np.arange(0, num_epoch)
        alpha = 0.1
        beta = 0.8
        marker = '+'

        for seed_i in range(len(seeds)):
            seed = seeds[seed_i]
            converged, A, b, x_p, x0 = generate_an_experiment(n, m, seed, alpha, beta)
            if not converged:
                raise RuntimeError("It should return a converged experiment.")

            f0_fmin = []
            num_iters = []

            args = (A, b)
            f_min = my_f(x_p, *args)
            #print('Info: [{}] f_min={}'.format(seed_i, f_min))
            epsilon = 1e-10

            v = np.random.rand(n, 1) * 2 - 1 # random in (-1, 1)
            v = v / np.linalg.norm(v)
            s = get_max_bound(x_p, v, *args)
            n_s = 50
            s_i = 0

            while s_i < n_s:
                if np.isinf(s):
                    s0 = np.random.random(1) * 100.
                else:
                    s0 = np.random.random(1) * s
                x0 = x_p + s0 * v
                f0 = my_f(x0, *args)
                if math.fabs(f0 - f_min) > 35:
                    continue
                else:
                    s_i = s_i + 1

                fx = []
                tx = []
                decrements = []
                x = x0
                x_nt, decrement = my_newton_step_decrement(x, args)
                fx.append(f0)
                decrements.append(decrement)
                iteration = 0

                while math.fabs(fx[-1] - f_min) > epsilon:
                    t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
                    tx.append(t)
                    x_next = x + t * x_nt
                    x = x_next
                    x_nt, decrement = my_newton_step_decrement(x, args)

                    fx.append(my_f(x, *args))
                    decrements.append(decrement)
                    iteration = iteration + 1
                    #print('Info: [{}][{}][{}] decrement={}, fx={}'.format(seed_i, s_i, iteration, decrement, fx[-1]))
                f0_fmin.append(fx[0] - f_min)
                num_iters.append(len(fx))

            ax.plot(f0_fmin, num_iters, marker=marker, fillstyle='none', linestyle='none', color='C{}'.format(seed_i))
            ax.yaxis.set_major_formatter(FormatStrFormatter('%d'))
            ax.grid()
            ax.set_xlim(0, 30)
            ax.set_ylim(0, 20)
            ax.set_xlabel(r'$f(x)-p^*$')
            ax.set_ylabel('iterations')
            ax.set_title('Newton iterations when n={}, m={}'.format(n, m))
        plt.show()
```

```python
if __name__ == "__main__":
    ns = [5, 50, 5]
    ms = [10, 100, 100]
    plot_self_concordant_convergence_statistics(ns=ns, ms=ms, num_epoch=10)
```

![](img/b015cc96619af130165835e8cb024601_187_0.png)

## 第9.7.2节_公式9.60_NL28

2022年5月15日

```python
import numpy as np
import math
import sys
import time
import matplotlib.pyplot as plt
```

### 0.0.1 示例：利用对角加低秩结构的实验

在教材 {book-convex-2004} 的第9.7节中，实现牛顿法时，提出利用海森矩阵的结构来加速从正规方程计算牛顿步，即 $H \Delta x_{nt} = -g$。

其中一种结构类型是*对角加低秩*，即海森矩阵 $H$ 可以表示为一个对角矩阵加上一个秩为 $p$ 的矩阵，通常出现在以下形式的目标函数中，

$$f(x) = \sum_{i=1}^{n} \psi_i(x_i) + \psi_0(Ax + b)$$

其中，$A \in R^{p \times n}$，$\psi_i, ..., \psi_n : R \rightarrow R$，且 $\psi_0 : R^p \rightarrow R$。通过利用这种结构，牛顿步的解可以通过以下步骤计算：

- 令 $D = \text{diag}(\psi_1''(x_1), ..., \psi_n''(x_n))$
- 令 $H_0 = \nabla^2 \psi_0(Ax + b)$
- 令 $H_0 = L_0 L_0^T$ 为 $H_0$ 的 Cholesky 分解
- 通过求解 $p$ 个线性方程组来计算 $w$：$(I + L_0^T A D^{-1} A^T L_0)w = -L_0^T A D^{-1} g$
- 计算 $\Delta x_{nt} = -D^{-1}(A^T L_0 w + g)$

计算 $\Delta x_{nt}$ 的总成本主要由 $2p^2n$ 决定，当 $p \ll n$ 时，这远小于不利用结构直接求解正规方程的 $(1/3)n^3$。

在本实验中，令

$$\psi_0 = (1/2)(Ax + b)^T P(Ax + b), \psi_i = e^{-(c_i x_i + d_i)}, i = 1, ..., n,$$

相应地，

$$g = [..., -c_i e^{-(c_i x_i + d_i)}, ...]^T + A^T P(Ax + b), \quad H_0 = P,$$
$$D = \text{diag}(..., c_i^2 e^{-(c_i x_i + d_i)}, ...), \quad H = D + A^T H_0 A$$

为使问题可行且有下界，参数 $A, b, c, d$ 按以下步骤选择，以满足在 $x^* = 0$ 处 $\nabla f(x^*) = 0$，

- 令 $A = [a_{i,j}], b = [b_i], c = [c_j]$，其中 $a_{i,j}, b_i, c_j \in (0, 1)$ 随机选取
- 令 $P$ 为正定矩阵
- 令 $d = -\log(\frac{A^T P b}{c})$

第一个实验结果展示并比较了当 $n = 1000$，且 $p = 2^k, k = 1, 2, \dots$ 时，使用牛顿法求解最小化问题的平均计算时间。

关于在 Jupiter notebook 中进行实践的示例设置的更多细节，可从课程的 JupyterLab 网页访问：

[JupyterLab 网页。](http://)

```python
def my_f(x, c, d, P, A, b):
    n = len(x)
    f_v = 0
    for i in range(n):
        xi = x[i, 0]
        ci = c[i, 0]
        di = d[i, 0]
        psi_i = math.exp(-(ci * xi + di))
        f_v = f_v + psi_i
    y = A @ x + b
    psi_0 = 0.5 * ((y.T @ P @ y).item())
    f_v = f_v + psi_0
    return f_v

def my_gradient_f(x, c, d, P, A, b):
    n = len(x)
    psi_gradient = np.zeros((n, 1))
    for i in range(n):
        xi = x[i, 0]
        ci = c[i, 0]
        di = d[i, 0]
        psi_gradient_i = math.exp(-(ci * xi + di)) * (-ci)
        psi_gradient[i, 0] = psi_gradient_i

    gradient = psi_gradient + A.T @ P @ (A @ x + b)
    return gradient

def my_hessian_f(x, c, d, P, A, b):
    n = len(x)
    psi_hessian = np.zeros((n, 1))
    for i in range(n):
        xi = x[i, 0]
        ci = c[i, 0]
        di = d[i, 0]
        psi_hessian_i = math.exp(-(ci * xi + di)) * (ci ** 2)
        psi_hessian[i, 0] = psi_hessian_i

    hessian = np.diag(np.squeeze(psi_hessian)) + A.T @ P.T @ A
    return hessian
```

```python
def my_newton_step_decrement(x, args):
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    if np.linalg.cond(hessian) < 1 / sys.float_info.epsilon:
        hessian_inv = np.linalg.inv(hessian)
        x_nt = -1 * hessian_inv @ gradient
        decrement = -1 * gradient.T @ x_nt
        return x_nt, decrement.item()
    else:
        raise RuntimeError("inversion of hessian failed")
```

```python
def my_newton_step_decrement_opt(x, args):
    (c, d, P, A, b) = args
    n = len(x)
    p = len(b)

    psi_hessian = np.zeros((n, 1))
    for i in range(n):
        xi = x[i, 0]
        ci = c[i, 0]
        di = d[i, 0]
        psi_hessian_i = math.exp(-(ci * xi + di)) * (ci ** 2)
        psi_hessian[i, 0] = psi_hessian_i
    D_inv = np.diag(np.squeeze( 1 / psi_hessian))

    g = my_gradient_f(x, *args)
    H0 = P
    L0 = np.linalg.cholesky(H0)

    B = np.identity(p) + L0.T @ A @ D_inv @ A.T @ L0
    w = np.linalg.inv(B) @ (-L0.T @ A @ D_inv @ g)
    x_nt = -D_inv @ (A.T @ L0 @ w + g)
    decrement = -1 * g.T @ x_nt
    return x_nt, decrement.item()
```

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    t = 1
    try:
```

while f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
    t = beta * t
return t
except:
    print('Error')

def plot_compare_profiling(p_s, n_epoch):
    n_p = len(p_s)
    n_seed = n_epoch
    n = 1024

    elapse_time_log = np.zeros((2, n_p, n_seed))
    methods = [my_newton_step_decrement, my_newton_step_decrement_opt]
    for method_i in range(len(methods)):
        newton_step_decrement_f = methods[method_i]
        for p_i in range(n_p):
            p = p_s[p_i]
            for seed in range(n_seed):
                np.random.seed(seed)
                start_time = time.time()
                A = np.random.rand(p, n)
                if not np.linalg.matrix_rank(A) == p:
                    raise RuntimeError("rank(A) should be full rank!")
                b = np.random.rand(p, 1)

                B = np.random.rand(p, p)
                if not np.linalg.matrix_rank(B) == p:
                    raise RuntimeError("rank(B) should be full rank!")

                P = B @ B.T  # so that P is positive
                c = np.random.rand(n, 1)
                d = -1 * np.log((A.T @ P @ b) / c)
                args = (c, d, P, A, b)
                epsilon = 1e-10
                alpha = 0.01
                beta = 0.5

                x0 = np.ones((n, 1))
                x = x0
                x_nt, decrement = newton_step_decrement_f(x, args)
                fx = []
                tx = []
                fx.append(my_f(x, *args))
                iterations = 0
                while decrement / 2 > epsilon:
                    t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
                    tx.append(t)
                    x_next = x + t * x_nt
                    x = x_next
                    x_nt, decrement = newton_step_decrement_f(x, args)
                    fx.append(my_f(x, *args))
                    iterations = iterations + 1

                stop_time = time.time()
                elapse_time = stop_time - start_time
                #print("Info: --- %s seconds ---" % elapse_time)
                elapse_time_log[method_i, p_i, seed] = elapse_time

    elapse_time = elapse_time_log
    (M, Np, Ns) = elapse_time.shape
    elapse_time_avg = np.average(elapse_time, axis=2)
    ax = plt.subplot(1, 1, 1)
    ax.semilogx(p_s, elapse_time_avg[0, :], marker='s', fillstyle='none', base=2, linestyle='dashed',
                label='without exploiting the structure')
    ax.semilogx(p_s, elapse_time_avg[1, :], marker='o', fillstyle='none', linestyle='dashed', base=2,
                label='exploiting the diagonal plus low rank structure')
    ax.grid()
    ax.legend()
    ax.set_xlabel('p')
    ax.set_ylabel('elapse time (second)')
    ax.set_title('Elapse time for the Newton method')
    plt.show()

if __name__ == "__main__":
    p_s = [2, 4, 8, 16]
    n_epoch = 4
    plot_compare_profiling(p_s=p_s, n_epoch=n_epoch)

## 牛顿法的耗时

![](img/b015cc96619af130165835e8cb024601_193_0.png)

## 第9.7.2节__示例9.9__NL29

2022年5月16日

#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# 保留所有权利。

# 创建者  : FlexibleLecture@Linkedin
# 创建日期: 2022年5月14日
# 版本 ='1.0'

import numpy as np
import matplotlib.pyplot as plt
import sys
import math
import time
from scipy.linalg import cholesky_banded, cho_solve_banded, solveh_banded, cho_factor, cho_solve

class ProblemOne:
    def __init__(self):
        return

    def define_problem(k, n):
        P_l = []
        for _ in range(n - k):
            B = np.random.rand(k + 1, k + 1)
            P_l.append(B.T @ B)

        Pext_l = []
        Pext_l.append(np.block([[P_l[0], np.zeros((k + 1, (n - k - 1)))],
                                [np.zeros((n - k - 1, k + 1)), np.zeros((n - k - 1, (n - k - 1)))]]))

        for i in range(1, n - k - 1):
            Pext = np.block([[np.zeros((i, i)), np.zeros((i, k + 1)), np.zeros((i, (n - i - k - 1)))],
                             [np.zeros((k + 1, i)), P_l[i], np.zeros((k + 1, (n - i - k - 1)))],
                             [np.zeros((n - i - k - 1, i)), np.zeros((n - i - k - 1, k + 1)),
                              np.zeros((n - i - k - 1, (n - i - k - 1)))]])
            Pext_l.append(Pext)

        Pext_l.append(np.block([[np.zeros((n - k - 1, n - k - 1)), np.zeros((n - k - 1, k + 1))],
                                [np.zeros((k + 1, n - k - 1)), P_l[n - k - 1]]]))

        P = np.zeros((n, n))
        for i in range(n - k):
            if not np.all(np.linalg.eigvals(Pext_l[i]) >= 0):
                raise RuntimeError("The hessian should be semi positive definite")
            P = P + Pext_l[i]

        return P

    def my_f(x, P):
        return 0.5 * (x.T @ P @ x).item()

    def my_gradient_f(x, P):
        gradient = P @ x
        return gradient

    def my_hessian_f(x, P):
        hessian = P
        return hessian

    def my_newton_step_decrement(k, n, x, args):
        gradient = ProblemOne.my_gradient_f(x, *args)
        hessian = ProblemOne.my_hessian_f(x, *args)
        if np.linalg.cond(hessian) < 1 / sys.float_info.epsilon:
            hessian_inv = np.linalg.inv(hessian)
            x_nt = -1 * hessian_inv @ gradient
            decrement = -1 * gradient.T @ x_nt
            return x_nt, decrement.item()
        else:
            raise RuntimeError("inversion of hessian failed")

    def my_newton_step_decrement_opt(k, n, x, args):
        gradient = ProblemOne.my_gradient_f(x, *args)
        hessian = ProblemOne.my_hessian_f(x, *args)
        if np.linalg.cond(hessian) < 1 / sys.float_info.epsilon:
            A = hessian
            Ab_lower = np.zeros((k + 1, n))
            Ab_lower[0, :] = np.diag(A, k=0)
            for i in range(1, k + 1):
                Ab_lower[i, :] = np.block([np.diag(A, k=i), np.zeros((1, i))])

            c = cholesky_banded(Ab_lower, lower=True)
            x_nt = -1 * cho_solve_banded((c, True), gradient)

            decrement = -1 * gradient.T @ x_nt
            return x_nt, decrement.item()
        else:
            raise RuntimeError("inversion of hessian failed")

    def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
        t = 1
        try:
            while f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
                t = beta * t
            return t
        except:
            print('Error')

    def plot_profiling_comparison(k_s, n, n_seeds, ax):
        elapse_time_log = np.zeros((len(k_s), 2, n_seeds))
        for k_i, k in enumerate(k_s):
            methods = [ProblemOne.my_newton_step_decrement, ProblemOne.my_newton_step_decrement_opt]
            for method_i, newton_step_decrement_f in enumerate(methods):
                for seed in range(n_seeds):
                    #print('[{}, {}, seed={}]'.format(k_i, method_i, seed))
                    np.random.seed(seed)
                    P = ProblemOne.define_problem(k, n)
                    if not np.all(np.linalg.eigvals(P) > 0):
                        raise RuntimeError("The hessian should be positive definite")

                    args = (P,)
                    epsilon = 1e-10
                    alpha = 0.01
                    beta = 0.5
                    start_time = time.time()
                    # 回溯线搜索
                    x0 = 100 * np.ones((n, 1))
                    x = x0
                    x_nt, decrement = newton_step_decrement_f(k, n, x, args)
                    fx = []
                    tx = []
                    fx.append(ProblemOne.my_f(x, *args))
                    iteration = 0

                    while decrement / 2 > epsilon:
                        t = ProblemOne.backtracking_line_search(ProblemOne.my_f, ProblemOne.my_gradient_f, x, x_nt, alpha, beta, args)
                        tx.append(t)
                        x_next = x + t * x_nt
                        x = x_next

                        x_nt, decrement = newton_step_decrement_f(k, n, x, args)
                        fx.append(ProblemOne.my_f(x, *args))
                        iteration = iteration + 1

                    stop_time = time.time()
                    elapse_time = stop_time - start_time
                    elapse_time_log[k_i, method_i, seed] = elapse_time
                    #print("--- %s seconds ---" % elapse_time)

        elapse_time_avg = np.average(elapse_time_log, axis=2)
        #print(elapse_time_avg)

        ax.semilogx(k_s, elapse_time_avg[:, 0], marker='s', fillstyle='none', base=2, linestyle='dashed', label='without exploiting the structure')
        ax.semilogx(k_s, elapse_time_avg[:, 1], marker='o', fillstyle='none', linestyle='dashed', base=2, label='exploiting the band structure')
        ax.grid()
        ax.legend()
        ax.set_xlabel('p')
        ax.set_ylabel('elapse time (second)')
        ax.set_title('Elapse time for the Newton method')

class ProblemTwo:
    def __init__(self):
        return

    def define_problem(n, k, m, x_p):
        A = np.zeros((n - k, m, n))
        b = np.zeros((n - k, m, 1))

```python
scaler = 0.1
Akk = scaler * np.random.uniform(-1, 1, (m, k + 1))
A[0] = np.block([Akk, np.zeros((m, n - k - 1))])
b[0] = -A[0] @ x_p
for i in range(1, n - k - 1):
    Akk = scaler * np.random.uniform(-1, 1, (m, k + 1))
    A[i] = np.block([np.zeros((m, i)), Akk, np.zeros((m, n - k - 1 - i))])
    b[i] = -A[i] @ x_p
A[n - k - 1] = np.block([np.zeros((m, n - k - 1)), Akk])
return A, b

def my_f(x, n, k, m, A, b):
    psi = 0
    for i in range(n - k):
        yi = A[i] @ x + b[i]
        eta_i = 0.5 * (yi.T @ yi).item()
        psi_i = math.exp(eta_i)
        psi = psi + psi_i
    return psi

def my_gradient_f(x, n, k, m, A, b):
    g = np.zeros((n, 1))
    for i in range(n - k):
        yi = A[i] @ x + b[i]
        eta_i = 0.5 * (yi.T @ yi).item()
        g_i = math.exp(eta_i) * (A[i].T @ (yi))
        g = g + g_i
    return g

def my_hessian_f(x, n, k, m, A, b):
    h = np.zeros((n, n))
    for i in range(n - k):
        yi = A[i] @ x + b[i]
        eta_i = 0.5 * (yi.T @ yi).item()
        h_i = math.exp(eta_i) * ((A[i].T @ A[i]) + (A[i].T @ yi @ yi.T @ A[i]))
        h = h + h_i
    return h

def my_newton_step_decrement(x, args):
    gradient = ProblemTwo.my_gradient_f(x, *args)
    hessian = ProblemTwo.my_hessian_f(x, *args)
    if np.linalg.cond(hessian) < 1 / sys.float_info.epsilon:
        hessian_inv = np.linalg.inv(hessian)
        x_nt = -1 * hessian_inv @ gradient
        decrement = -1 * gradient.T @ x_nt
        return x_nt, decrement.item()
    else:
        raise RuntimeError("inversion of hessian failed")

def my_newton_step_decrement_opt(x, args):
    gradient = ProblemTwo.my_gradient_f(x, *args)
    hessian = ProblemTwo.my_hessian_f(x, *args)

    if np.linalg.cond(hessian) < 1 / sys.float_info.epsilon:
        A = hessian

        c, low = cho_factor(A)
        x_nt = -1 * cho_solve((c, low), gradient)

        decrement = -1 * gradient.T @ x_nt
        return x_nt, decrement.item()
    else:
        raise RuntimeError("inversion of hessian failed")

def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    t = 1
    try:
        while f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
            t = beta * t
        return t
    except:
        print('Error')

def plot_profiling_comparison(k_s, m, n, n_seeds, ax):
    x_p = np.ones((n, 1))
    methods = [ProblemTwo.my_newton_step_decrement,
               ProblemTwo.my_newton_step_decrement_opt]
    elapse_time_log = np.zeros((len(k_s), 2, n_seeds))

    for k_i, k in enumerate(k_s):
        for m_i, newton_step_decrement_f in enumerate(methods):
            for seed in range(n_seeds):
                #print('[{}, {}, seed={}]'.format(k_i, m_i, seed))
                np.random.seed(seed)
                A, b = ProblemTwo.define_problem(n, k, m, x_p)
                args = (n, k, m, A, b)
                epsilon = 1e-10
                alpha = 0.01
                beta = 0.5
                start_time = time.time()
                # backtracking line search
                x0 = np.zeros((n, 1))
                x = x0
                x_nt, decrement = newton_step_decrement_f(x, args)
                fx = []
                tx = []
                fx.append(ProblemTwo.my_f(x, *args))
                iteration = 0

                while decrement / 2 > epsilon:
                    t = ProblemTwo.backtracking_line_search(
                        ProblemTwo.my_f,
                        ProblemTwo.my_gradient_f, x, x_nt, alpha, beta, args)
                    tx.append(t)
                    x_next = x + t * x_nt
                    x = x_next
                    x_nt, decrement = newton_step_decrement_f(x, args)
                    fx.append(ProblemTwo.my_f(x, *args))
                    iteration = iteration + 1

                stop_time = time.time()
                elapse_time = stop_time - start_time
                elapse_time_log[k_i, m_i, seed] = elapse_time
                #print("--- %s seconds ---" % elapse_time)

    elapse_time_avg = np.average(elapse_time_log, axis=2)
    #print(elapse_time_avg)

    ax.semilogx(k_s, elapse_time_avg[:, 0], marker='s', fillstyle='none', base=2, linestyle='dashed',
                label='without exploiting the structure')
    ax.semilogx(k_s, elapse_time_avg[:, 1], marker='o', fillstyle='none', linestyle='dashed', base=2,
                label='exploiting the band structure')
    ax.grid()
    ax.legend()
    ax.set_xlabel('p')
    ax.set_ylabel('elaspse time (second)')
    ax.set_title('Elapse time for the Newton method')

def plot_profiling_problem_one(ax):
    n = 100
    n_seeds = 3
    k_s = [2, 8, 32]
    ProblemOne.plot_profiling_comparison(k_s=k_s, n=n, n_seeds=n_seeds, ax=ax)

def plot_profiling_problem_two(ax):
    k_s = [2, 8, 32]
    m = 3
    n = 100
    n_seeds = 3

    ProblemTwo.plot_profiling_comparison(k_s=k_s, n=n, m=m, n_seeds=n_seeds, ax=ax)
    plt.show()

if __name__ == "__main__":
    ax = plt.subplot(2, 1, 1)
    plot_profiling_problem_one(ax)
    ax = plt.subplot(2, 1, 2)
    plot_profiling_problem_two(ax)
    plt.show()

![](img/b015cc96619af130165835e8cb024601_201_0.png)

## 第10.3.5节_示例_图10.1_图10.2_NL25

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/3/2022
# version ='1.0'
```

### 1 演示：使用不可行启动牛顿法求解等式约束解析中心问题 - I：可行且下界有界问题

在教科书《凸优化》（book-convex-2004）第10.3节中，使用了不可行启动牛顿法来求解等式约束解析中心问题，

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^{n} \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

其中 $A \in R^{m \times n}$，并隐含约束 $x \succ 0$。

然而，上述等式约束解析中心问题可能是无界的，也可能不可行。例如，在演示的第一部分中，当 $n = 2, m = 1$ 时，提供了两个具有不同等式约束的问题实例，其中一个实例是下界有界的，而另一个是无界的。

在演示的第二部分中，为了使问题可行且下界有界，按照以下步骤生成 $A$ 和 $b$ 以满足最优性条件：$\exists x^*$ 和 $\nu^*$

$$\begin{bmatrix} \frac{1}{x^*} \end{bmatrix} = A^T \nu^*$$
$$Ax^* = b$$
$$x^* \succ 0$$

- 1. 随机生成 $A \in U(0, 1)^{p \times n}$
- 2. 随机生成 $\nu \in \mathbf{U}(0,1)^m$
- 3. 令 $x_* = \frac{1}{A^T\nu}$
- 4. 令 $b = Ax^*$

在实验中，$m = 500$，$n = 1000$，初始原始点和对偶点分别为 $x^{(0)} = \mathbf{1}$ 和 $\nu = \mathbf{0}$。KKT方程为

$$\begin{bmatrix} \nabla^2 f(x) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \nu_{pv} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$$

其中 $r_{dual} = \nabla f(x) + A^T x$，$r_{pri} = Ax - b$

在*不可行启动牛顿法*中，牛顿迭代仅在以下条件满足时退出

$$\| r_{pri} \| \le \zeta = 10^{-12} \text{且} \| r_{dual} \| \le \epsilon = 10^{-12}$$

```python
import numpy as np
import sys
import matplotlib.pyplot as plt
```

$f(x) = -\sum_{i=1}^n \log x_i$

$\nabla f(x) = \frac{1}{x}$

$\nabla^2 f(x) = \text{diag}(\frac{1}{x^2})$

它要求 $x \succ 0$

```python
def my_f(x):
    """
    $f(x)=-\sum_{i=1}^n \log x_i$
    :param x:
    :return:
    """
    return -np.sum(np.log(x))

def my_derivative_f(x):
    """
    $\nabla f(x)=\dfrac{1}{x}$
    :param x:
    :return:
    """
    return -1 / x

def my_hessian_f(x):
    """
    $\nabla^2 f(x)= diag(\dfrac{1}{x^2})$
    :param x:
    :return:
    """
    return np.diag(1 / (np.squeeze(x) ** 2))

def my_f_feasible(x):
    """
    它要求 $x\succ 0$
    :param x:
    :return:
    """
    return np.all(x > 0)
```

通过求解KKT方程来计算原始-对偶步长

$$\begin{bmatrix} \nabla^2 f(x) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \nu_{pv} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$$

其中 $r_{dual} = \nabla f(x) + A^T x, r_{pri} = Ax - b$

```python
def primal_dual_newton_step(x, nu, A, b):
    """
    通过求解KKT方程来计算原始-对偶步长
    $$
    \begin{array}{rcl}
    \left[\begin{array}{cc}
    \nabla^2 f(x) & A^T \\
    A & 0 \\
    \end{array}\right]
    \left[\begin{array}{c}
    \Delta x_{pd} \\
    \Delta \nu_{pv}
    \end{array}\right]
    = -\left[
    \begin{array}{c}
    r_{dual} \\
    r_{pri} \\
    \end{array}\right]
    \end{array}
    $$
    其中
    $r_{dual}=\nabla f(x)+A^Tx$, $r_{pri}=Ax-b$
    :param x:
```

```python
    :param nu:
    :param A:
    :param b:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_residual_dual_primal = -1 * np.block([[my_derivative_f(x) + (A.T @ nu)], [A @ x - b]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(x)]
        dual_step = newton_step[len(x):]
        return primal_step, dual_step
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

$r = \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$

$|r_{pri}|, |r_{dual}|$

$|r| = \left\| \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix} \right\|_2$

```python
[26]: def residual_f(x, nu, A, b):
    """
    $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    r_dual = my_derivative_f(x) + A.T @ nu
    r_pri = A @ x - b
    return np.block([[r_dual], [r_pri]])
```

```python
def residual_dual_primal_norm_f(x, nu, A, b):
    """
    $|r_{pri}|, |r_{dual}|$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])
```

```python
def residual_norm_f(x, nu, A, b):
    """
    $|r|=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array}\right] \parallel _2$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual)
```

回溯线搜索的实现，参见教材中的算法 9.2

```python
[27]: def backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args):
    """
    回溯线搜索的实现，参见教材中的算法 9.2
    :param x:
    :param nu:
    :param d_x:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while (not my_f_feasible(x + d_x * t)) \
            or r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
        t = beta * t
    return t
```

绘制两个问题实例，一个是无界的，因此不可行；另一个是有界的，因此可行。
参考《灵活讲义》了解如何生成模型参数 A、b，以使问题可行。

```python
[28]: def plot_two_instance_problems(seed):
    """
    绘制两个问题实例，一个是无界的，因此不可行；另一个是有界的，因此可行。
    参考《灵活讲义》了解如何生成模型参数 A、b，以使问题可行。
    :param seed:
    :return:
    """
    n = 2
    m = 1
    np.random.seed(seed)
    A = np.random.rand(m, n)
    nu_asterisk = np.random.rand(m, 1)
    inv_x_asterisk = A.T @ nu_asterisk
    x_asterisk = 1 / inv_x_asterisk
    b = A @ x_asterisk

    x1_max = (b / A[0, 0]).item()
    x2_max = (b / A[0, 1]).item()

    delta = 0.1
    x = np.arange(0, x1_max, delta)
    y = np.arange(0, x2_max, delta)
    X, Y = np.meshgrid(x, y)
    Z = np.zeros(X.shape)

    for x1_i in range(len(x)):
        for x2_i in range(len(y)):
            x1 = x[x1_i]
            x2 = y[x2_i]
            Z[x2_i][x1_i] = my_f(np.array([[x1], [x2]]))

    ax1 = plt.subplot(1, 1, 1)
    levels = np.arange(-10, 20, 0.1)
    CS = ax1.contour(X, Y, Z, linestyles='dashed', levels=levels)
    ax1.clabel(CS, fontsize=6, inline=True)

    x1 = np.linspace(0, x1_max, num=10).tolist()
    x2 = [(b - A[0, 0] * t).item() / A[0, 1] for t in x1]
    ax1.plot(x1, x2, linestyle='dashed',
             label=r'Ax=b: ${:.2f}x_1 + {:.2f}x_2$ = {:.2f} (下界)'.format(A[0, 0], A[0, 1], b.item()),
             color='green')

    x1 = np.linspace(0, x1_max, num=10).tolist()
    x2 = [1 + 0.5 * t for t in x1]
    ax1.plot(x1, x2, linestyle='dashed', label=r'Ax=b: ${:.2f}x_1 - {:.2f}x_2$ = {:.2f} (无界)'.format(0.5, 1, -1),
             color='red')

    ax1.grid()
    ax1.set_xlabel(r'$x_1$')
    ax1.set_ylabel(r'$x_2$')
    ax1.legend()
    plt.show()
```

绘制不可行起始牛顿法在可行等式约束解析中心问题上的收敛过程。
参考《灵活讲义》了解如何生成可行的模型参数。

```python
[29]: def plot_infeasible_start_newton_method_convergence(n, m, seed):
    """
    绘制不可行起始牛顿法在可行等式约束解析中心问题上的收敛过程。
    参考《灵活讲义》了解如何生成可行的模型参数。
    :param n:
    :param m:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    A = np.random.rand(m, n)
    nu_asterisk = np.random.rand(m, 1)
    inv_x_asterisk = A.T @ nu_asterisk
    x_asterisk = 1 / inv_x_asterisk
    b = A @ x_asterisk

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-12
    zeta = 1e-12  # 量化误差检查 Ax = b
    x0 = np.ones((n, 1))
    nu0 = np.zeros((m, 1))

    x = x0
    nu = nu0
    args = (A, b)
    r_dual_norms = []
    r_prim_norms = []
    ts = []
    iteration = 0
    while True:
        r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
        d_x, d_nu = primal_dual_newton_step(x, nu, A, b)
        t = backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args)

        # 记录统计数据
        r_dual_norms.append(r_dual_norm)
        r_prim_norms.append(r_prim_norm)
        ts.append(t)

        x = x + t * d_x
        nu = nu + t * d_nu

        r_pri = np.linalg.norm(A @ x - b)
        r_dual = residual_norm_f(x, nu, A, b)
        print('信息: 迭代次数={}, |r_pri|={}, |r_dual|={}'.format(iteration, r_pri, r_dual))
        iteration = iteration + 1

        if r_pri < zeta and r_dual <= epsilon:
            break

    r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
    r_dual_norms.append(r_dual_norm)
    r_prim_norms.append(r_prim_norm)
    print('信息: x_p, |差值| = {}'.format(np.linalg.norm(x - x_asterisk)))
    print('信息: nu_p, |差值| = {}'.format(np.linalg.norm(nu - nu_asterisk)))

    ax = plt.subplot(1, 2, 1)
    ax.semilogy(r_prim_norms, marker='+', label=r'$\parallel r_{pri}\parallel$')
    ax.semilogy(r_dual_norms, marker='x', label=r'$\parallel r_{dual}\parallel$')
    ax.legend()
    ax.grid()
    ax.set_xlabel('迭代次数')
    ax.set_ylabel('残差')

    ax = plt.subplot(1, 2, 2)
    ax.plot(ts, marker='+', label='t: 步长')
    ax.legend()
    ax.grid()
    ax.set_xlabel('迭代次数')
    ax.set_ylabel('t: 步长')
    plt.show()
```

```python
[30]: if __name__ == "__main__":
    plot_two_instance_problems(seed=3)
```

<ipython-input-24-b1aabdfc25b3>:7: RuntimeWarning: divide by zero encountered in log

```python
return -np.sum(np.log(x))
```

![](img/b015cc96619af130165835e8cb024601_210_0.png)

```python
[31]: if __name__ == "__main__":
    n = 1000
    m = 500
    seed = 2
    plot_infeasible_start_newton_method_convergence(n=n, m=m, seed=seed)
```

信息: 迭代次数=0, |r_pri|=5535.069821454916, |r_dual|=5535.158620502352
信息: 迭代次数=1, |r_pri|=2767.534910727449, |r_dual|=2767.910171024752
信息: 迭代次数=2, |r_pri|=1383.7674553637223, |r_dual|=1386.0404725502456
信息: 迭代次数=3, |r_pri|=691.8837276818575, |r_dual|=705.7600205020343
信息: 迭代次数=4, |r_pri|=345.9418638409335, |r_dual|=415.03967566373655
信息: 迭代次数=5, |r_pri|=172.97093192046663, |r_dual|=370.04108743984574
信息: 迭代次数=6, |r_pri|=129.72819894035845, |r_dual|=317.0083107704857
信息: 迭代次数=7, |r_pri|=97.29614920526653, |r_dual|=276.22256356787807
信息: 迭代次数=8, |r_pri|=72.9721119039492, |r_dual|=242.22118908110468
信息: 迭代次数=9, |r_pri|=54.72908392796241, |r_dual|=211.51876388826446
信息: 迭代次数=10, |r_pri|=41.04681294597248, |r_dual|=182.4588451122896
信息: 迭代次数=11, |r_pri|=20.523406472985215, |r_dual|=170.24529377042558
信息: 迭代次数=12, |r_pri|=6.683634081142433e-13, |r_dual|=139.07581402357877
信息: 迭代次数=13, |r_pri|=2.0919383049491595e-14, |r_dual|=5.805633692980984e-06
信息: 迭代次数=14, |r_pri|=1.916799328585771e-14, |r_dual|=9.370352834625701e-13
```

## 第10.3.5节_示例_图10.3_图10.4_NL26

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/4/2022
# version ='1.0'
```

## 1 示例：使用不可行启动牛顿法求解等式约束解析中心问题 - 2：不可行或无界问题

在教材《凸优化》（book-convex-2004）的第10.3节中，使用了不可行启动牛顿法来求解等式约束解析中心问题，

$$\begin{aligned} \text{最小化} \quad & f(x) = -\sum_{i=1}^n \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

其中 $A \in R^{m \times n}$，隐含约束为 $x \succ 0$。

根据 $A, b$ 的不同，该问题可能是不可行的或无界的。本示例旨在回顾不可行启动牛顿法在处理不可行或无界问题时的行为。

当 $\text{dom } f = \{x | x \succ 0\}$ 与 $\{x | Ax = b\}$ 不相交时，问题是不可行的。根据**择一定理**：

问题：

$$\{x | Ax = b, x \succeq 0\}$$

是不可行的，当且仅当其对偶问题：

$$\{\nu | \nu^T b \prec 0, A^T \nu \succeq 0\}$$

是可行的。因此，可以随机生成 $(A, b, \nu)$，直到它们在对偶问题中可行。

为了使问题在下方无界，可以按以下方式生成 $A, b$：

1.  随机选择 $a_0 \in R_{++}^n$
2.  从 $a_0$ 的零空间 $\mathcal{N}(a_0)$ 中选择 $m$ 个基向量 $a_1, a_2, ..., a_m$，并令 $A = \begin{bmatrix} a_1^T \\ a_2^T \\ ... \\ a_m^T \end{bmatrix}$。这样，$Aa_0 = 0$
3.  随机选择 $x_o \in R_{++}^n$，并令 $b = Ax_o$

这样，$\{x|Ax = b\} \supset \{x_o + \beta a_0, \beta \in R_{++}\}$。当 $\beta \to \infty$ 时，$f(x)$ 在下方无界。

```python
[2]: import numpy as np
import sys
import matplotlib.pyplot as plt
from scipy.linalg import null_space
```

$f(x) = -\sum_{i=1}^n \log x_i$

$\nabla f(x) = \frac{1}{x}$

$\nabla^2 f(x) = diag(\frac{1}{x^2})$

要求 $x \succ 0$

```python
[3]: def my_f(x):
    """
    $f(x)=-\sum_{i=1}^n \log x_i$
    :param x:
    :return:
    """
    return -np.sum(np.log(x))

def my_derivative_f(x):
    """
    $\nabla f(x)=\dfrac{1}{x}$
    :param x:
    :return:
    """
    return -1 / x

def my_hessian_f(x):
    """
    $\nabla^2 f(x)= diag(\dfrac{1}{x^2})$
    :param x:
    :return:
    """
    return np.diag(1 / (np.squeeze(x) ** 2))
```

```python
[4]: def my_f_feasible(x):
    """
    要求 $x\succ 0$
    :param x:
    :return:
    """
    return np.all(x > 0)
```

通过求解KKT方程来计算原始-对偶步长

$$\begin{bmatrix} \nabla^2 f(x) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \nu_{pv} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$$

其中 $r_{dual} = \nabla f(x) + A^T x$, $r_{pri} = Ax - b$

```python
[4]: def primal_dual_newton_step(x, nu, A, b):
    """
    通过求解KKT方程计算原始-对偶步长
    $$
    \begin{array}{rcl}
    \left[\begin{array}{cc}
    \nabla^2 f(x) & A^T \\
    A & 0 \\
    \end{array}\right]
    \left[\begin{array}{c}
    \Delta x_{pd} \\
    \Delta \nu_{pv}
    \end{array}\right]
    = -\left[
    \begin{array}{c}
    r_{dual} \\
    r_{pri} \\
    \end{array}
    \right]
    \end{array}
    $$
    其中
    $r_{dual}=\nabla f(x)+A^Tx$, $r_{pri}=Ax-b$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_residual_dual_primal = -1 * np.block([[my_derivative_f(x) + (A.T @ nu)], [A @ x - b]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(x)]
        dual_step = newton_step[len(x):]
        return True, primal_step, dual_step
    else:
        #raise RuntimeError("KKT matrix is not invertible.")
        return False, None, None
```

$r = \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$

$|r_{pri}|, |r_{dual}|$

$|r| = \left\| \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix} \right\|_2$

```python
[5]: def residual_f(x, nu, A, b):
    """
    $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    r_dual = my_derivative_f(x) + A.T @ nu
    r_pri = A @ x - b
    return np.block([[r_dual], [r_pri]])

def residual_dual_primal_norm_f(x, nu, A, b):
    """
    $|r_{pri}|, |r_{dual}|$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])
```

```python
[6]: def residual_norm_f(x, nu, A, b):
    """
    $/r/=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array}\right] \parallel _2 $
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual)
```

回溯线搜索实现，参见教材中的算法9.2

```python
[6]: def backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法9.2
    :param x:
    :param nu:
    :param d_x:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while (not my_f_feasible(x + d_x * t)) \
            or r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
        t = beta * t
    return t
```

在最大尝试次数内获取不可行模型的参数

更多细节请参考FlexibleLecture笔记

```python
[7]: def get_infeasible_model_parameters(m, n, seed, max_dial=100):
    """
    在最大尝试次数内获取不可行模型的参数
    更多细节请参考FlexibleLecture笔记
    :param seed:
    :param n:
    :param m:
    :param max_dial:
    :return:
    """
    np.random.seed(seed)
    n_trial = 0
    while True:
        A = np.random.uniform(-1, 1, (m, n))
        v = np.random.uniform(-1, 1, (m, 1))
        b = np.random.uniform(-1, 1, (m, 1))
        if (v.T @ b < 0) and (np.all(A.T @ v) >= 0):
            return True, A, b
        else:
            n_trial = n_trial + 1
            if n_trial >= max_dial:
                raise RuntimeError("Can not generate infeasible A, b?")
    return False, None, None
```

获取可行模型的参数

更多细节请参考FlexibleLecture笔记

```python
[8]: def get_feasible_model_parameters(m, n, seed):
    """
    获取可行模型的参数
    更多细节请参考FlexibleLecture笔记
    :param seed:
    :param n:
    :param m:
    :return:
    """
    np.random.seed(seed)
    A = np.random.rand(m, n)
    nu_asterisk = np.random.rand(m, 1)
    inv_x_asterisk = A.T @ nu_asterisk
    x_asterisk = 1 / inv_x_asterisk
    b = A @ x_asterisk
    return A, b, nu_asterisk, x_asterisk
```

获取无界模型的参数

更多细节请参考FlexibleLecture笔记

```python
[9]: def get_unbounded_model_parameters(m, n, seed):
    """
    获取无界模型的参数
    更多细节请参考FlexibleLecture笔记
    :param n:
    :param m:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    a0 = np.random.rand(1, n)
    orth_a0 = null_space(a0)
    if not np.allclose(a0 @ orth_a0, 0):
        raise RuntimeError('the null space of a0 should exist!')
    A_T = orth_a0[:, 0: m]
    A = A_T.T
    x_asterisk = np.random.rand(n, 1)
    b = A @ x_asterisk
    x0 = 100 * np.random.rand(n, 1)
    if np.allclose(b - A @ x0, 0):
        raise RuntimeError('It is to simulate infeasible start Newton method')
    nu0 = np.zeros((m, 1))
    return A, b, x0, nu0, x_asterisk
```

绘制使用不可行启动方法求解等式约束问题的收敛图

```python
[10]: def plot_infeasible_start_newton_method_convergence(A, b, x0, nu0, max_iteration=100):
    """
    绘制使用不可行启动方法求解等式约束问题的收敛图
    :param A:
    :param b:
    :param x0:
    :param nu0:
    :param max_iteration:
    :return:
    """
    alpha = 0.01
    beta = 0.5
    epsilon = 1e-12
    zeta = 1e-12

    x = x0
    nu = nu0
    args = (A, b)
    iteration = 0

    r_dual_norms = []
    r_prim_norms = []
    step_lengths = []
    while True:
        r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
```

success, d_x, d_nu = primal_dual_newton_step(x, nu, A, b)
if not success:
    break
t = backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args)
x = x + t * d_x
nu = nu + t * d_nu
iteration = iteration + 1

# 日志记录
r_dual_norms.append(r_dual_norm)
r_prim_norms.append(r_prim_norm)
step_lengths.append(t)
#print('信息：迭代次数={}, |r_pri|={}, |r_dual|={}'.format(iteration, r_dual_norm, r_prim_norm))

r_pri = np.linalg.norm(A @ x - b)
r_dual = residual_norm_f(x, nu, A, b)
if r_pri < zeta and r_dual <= epsilon:
    break

if iteration >= max_iteration:
    break

r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
r_dual_norms.append(r_dual_norm)
r_prim_norms.append(r_prim_norm)

ax = plt.subplot(1, 2, 1)
ax.semilogy(r_prim_norms, marker='+', label=r'$\parallel r_{pri}\parallel$')
ax.semilogy(r_dual_norms, marker='x', label=r'$\parallel r_{dual}\parallel$')
ax.legend()
ax.grid()
ax.set_xlabel('迭代次数')
ax.set_ylabel('残差')

ax = plt.subplot(1, 2, 2)
ax.plot(step_lengths, marker='+', label='t: 步长')
ax.legend()
ax.grid()
ax.set_xlabel('迭代次数')
ax.set_ylabel('t: 步长')
plt.show()

[11]: def plot_convergence_if_infeasible(m, n, seed):
    success, A, b = get_infeasible_model_parameters(n=n, m=m, seed=seed, max_dial=100)
    if not success:
        print('错误：无法在最大拨号次数下获取不可行模型参数')
        return

    x0 = np.ones((n, 1))
    nu0 = np.zeros((m, 1))
    plot_infeasible_start_newton_method_convergence(A=A, b=b, x0=x0, nu0=nu0)

[12]: def plot_convergence_if_feasible(m, n, seed):
    A, b, _, _ = get_feasible_model_parameters(n=n, m=m, seed=seed)
    x0 = np.ones((n, 1))
    nu0 = np.zeros((m, 1))
    plot_infeasible_start_newton_method_convergence(A=A, b=b, x0=x0, nu0=nu0)

[13]: def plot_convergence_if_unbounded(n, m, seed):
    A, b, x0, nu0, x_asterisk = get_unbounded_model_parameters(n=n, m=m, seed=seed)
    plot_infeasible_start_newton_method_convergence(A=A, b=b, x0=x0, nu0=nu0)

[14]: if __name__ == "__main__":
    plot_convergence_if_unbounded(n=100, m=50, seed=2)

![](img/b015cc96619af130165835e8cb024601_220_0.png)

[15]: if __name__ == "__main__":
    plot_convergence_if_infeasible(n=100, m=50, seed=2)

![](img/b015cc96619af130165835e8cb024601_221_0.png)

[16]: if __name__ == "__main__":
    plot_convergence_if_feasible(n=100, m=50, seed=2)

![](img/b015cc96619af130165835e8cb024601_222_0.png)

![](img/b015cc96619af130165835e8cb024601_222_1.png)

## 第10.3.5节_示例_图10.5_NL27

2022年5月16日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By  : FlexibleLecture@Linkedin
# Created Date: 2/9/2022
# version ='1.0'
```

## 1 示例：通过不可行启动牛顿法求解凸凹博弈

在教科书 book-convex-2004 的第10.3节中，使用了不可行启动牛顿法来求解凸凹博弈。作为一个定义在 $u \in R^n, v \in R^m$ 上的凸凹博弈示例，其支付函数为：

$$f(u, v) = u^T Av + b^T u + c^T v - \log(1 - u^T u) + \log(1 - v^T v)$$

第一个玩家，$u$，希望通过以下方式最小化支付：

$$\inf_u \sup_v f(u, v)$$

第二个玩家，$v$，希望通过以下方式最大化支付：

$$\sup_v \inf_u f(u, v)$$

$(u^*, v^*)$ 是该博弈的解，或称为博弈的**鞍点**，如果对于所有 $u, v$，满足：

$$f(u^*, v) \leq f(u^*, v^*) \leq f(u, v^*)$$

即 $(u^*, v^*)$ 的特征为：

$$\nabla f(u^*, v^*) = 0$$

使用不可行启动牛顿法，残差为：

$$r(u, v) = \nabla f(u, v) = \begin{bmatrix} \nabla_u f(u, v) \\ \nabla_v f(u, v) \end{bmatrix} = \begin{bmatrix} Av + b + \frac{2u}{1 - u^T u} \\ A^T u + c - \frac{2v}{1 - v^T v} \end{bmatrix}$$

海森矩阵为：

$$\nabla^2 f(u, v) = \begin{bmatrix} \nabla_{uu} f(u, v) & \nabla_{uv} f(u, v) \\ \nabla_{vu} f(u, v) & \nabla_{vv} f(u, v) \end{bmatrix} = \begin{bmatrix} \frac{2I}{1-u^Tu} + \frac{4uu^T}{1-u^Tu} & A \\ A^T & \frac{-2I}{1-v^Tv} - \frac{4vv^T}{1-v^Tv} \end{bmatrix}$$

因此，牛顿步长通过以下公式计算：

$$\begin{bmatrix} \Delta u \\ \Delta v \end{bmatrix} = -[\nabla^2 f(u, v)]^{-1} r(u, v)$$

```
import numpy as np
import sys
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

支付函数，$f(u, v) = u^T Av + b^T u + c^T v - \log(1 - u^T u) + \log(1 - v^T v)$

它要求 $u^T u < 1$ 且 $v^T v < 1$

$$\nabla f(u, v)_u = Av + b + \frac{2u}{1-u^Tu}$$

$$\nabla f(u, v)_v = A^T u + c - \frac{2v}{1-v^Tv}$$

$$\nabla^2 f(u, v) = \begin{bmatrix} \nabla_{uu} f(u, v) & \nabla_{uv} f(u, v) \\ \nabla_{vu} f(u, v) & \nabla_{vv} f(u, v) \end{bmatrix} = \begin{bmatrix} \frac{2I}{1-u^Tu} + \frac{4uu^T}{1-u^Tu} & A \\ A^T & \frac{-2I}{1-v^Tv} - \frac{4vv^T}{1-v^Tv} \end{bmatrix}$$

```
def my_f(u, v, A, b, c):
    """
    支付函数，$f(u, v) = u^T Av + b^T u + c^T v - \log(1 - u^T u) + \log(1 - v^T v)$
    :param u:
    :param v:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return u.T @ A @ v + b.T @ u + c.T @ v - np.log(1 - (u.T @ u).item()) + np.log(1 - (v.T @ v).item())
```

```
def my_f_feasible(u, v):
    """
    它要求 $u^T u < 1$ 且 $v^T v < 1$
    :param u:
    :param v:
    :return:
    """
    return (u.T @ u).item() < 1 and (v.T @ v).item() < 1
```

```
def my_gradient_f_u(u, v, A, b, c):
    """
    $\nabla f(u,v)_u=Av + b + \frac{2u}{1-u^Tu}$
    :param u:
    :param v:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return A @ v + b + 2 * u / (1 - (u.T @ u).item())
```

```
def my_gradient_f_v(u, v, A, b, c):
    """
    $\nabla f(u,v)_v=A^Tu+c-\frac{2v}{1-v^Tv}$
    :param u:
    :param v:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return A.T @ u + c - 2 * v / (1 - (v.T @ v).item())
```

```
def my_hessian(u, v, A, b, c):
    """
    $ \nabla^2 f(u,v)=\left[\begin{array}{cc}
    \nabla_{uu}f(u,v) & \nabla_{uv}f(u,v)\\
    \nabla_{vu}f(u,v) & \nabla_{vv}f(u,v)\\
    \end{array} \right]
    =\left[\begin{array}{cc}
    \frac{2I}{1-u^Tu} + \frac{4uu^T}{1-u^Tu} & A\\
    A^T & \frac{-2I}{1-v^Tv}-\frac{4vv^T}{1-v^Tv}\\
    \end{array}
    \right] $
    :param u:
    :param v:
    :param A:
    :param b:
    :param c:
    :return:
    """
    n_u = len(u)
    n_v = len(v)
    uTu = (u.T @ u).item()
    vTv = (v.T @ v).item()
    d_uu = 2 / (1 - uTu) * np.identity(n_u) + 4 / ((1 - uTu) ** 2) * (u @ u.T)
    d_vv = -2 / (1 - vTv) * np.identity(n_v) - 4 / ((1 - vTv) ** 2) * (v @ v.T)
    d_uv = A
    d_vu = A.T
    return np.block([[d_uu, d_uv], [d_vu, d_vv]])
```

$r(u,v) = \nabla f(u,v) = \left[ \begin{array}{c} \nabla_u f(u,v) \\ \nabla_v f(u,v) \end{array} \right]$

$|r| = \left\| \left[ \begin{array}{c} r_{dual} \\ r_{pri} \end{array} \right] \right\|_2$

```
[44]: def my_residual(u, v, A, b, c):
    """
    $r(u,v)=\nabla f(u,v)=\left[\begin{array}{c}
    \nabla_u f(u, v) \\
    \nabla_v f(u, v) \\
    \end{array}
    \right]$

    :param u:
    :param v:
    :param A:
    :param b:
    :param c:
    :return:
    """
    du = my_gradient_f_u(u, v, A, b, c)
    dv = my_gradient_f_v(u, v, A, b, c)
    return np.block([[du], [dv]])
```

```
def residual_norm_f(u, v, args):
    """
    $|r|=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\\ \end{array}\right] \parallel _2$
    :param u:
    :param v:
    :param args:
    :return:
    """
    r = my_residual(u, v, *args)
    return np.linalg.norm(r)
```

```
def residual_norm_u_v(u, v, args):
    """
    $/r_u/, /r_v/$
    :param u:
    :param v:
    :param args:
    :return:
    """
    r = my_residual(u, v, *args)
    ru = r[0: len(u)]
    rv = r[len(u):]
    return np.linalg.norm(ru), np.linalg.norm(rv)
```

牛顿步长通过以下公式计算：

$$\begin{bmatrix} \Delta u \\ \Delta v \end{bmatrix} = -[\nabla^2 f(u,v)]^{-1} r(u,v)$$

```
[45]: def newton_step(u, v, args):
    """
    牛顿步长通过以下公式计算：
    $$
        \left[\begin{array}{c}
                \Delta u \\
                \Delta v \\
        \end{array} \right] = -\left[\nabla^2 f(u,v)\right]^{-1} r(u,v)
    $$
    :param u:
    :param v:
    :param args:
    :return:
    """
    Dr = my_hessian(u, v, *args)
    minus_residual = -1 * np.block([[my_gradient_f_u(u, v, *args)], [my_gradient_f_v(u, v, *args)]])
    if np.linalg.cond(Dr) < 1 / sys.float_info.epsilon:
        x_nt = np.linalg.inv(Dr) @ minus_residual
        u_nt = x_nt[0: len(u)]
        v_nt = x_nt[len(u):]
        return u_nt, v_nt
    else:
        raise RuntimeError(r'Dr (即 $\nabla^2 f(x)$) 矩阵不可逆。')
```

回溯线搜索的实现，请参见教科书中的算法9.2

## 第10.4节_实现_示例10.3_NL31

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/9/2022
# version ='1.0'
```

## 1 演示：通过块消元法求解KKT系统

在教材《凸优化》（book-convex-2004）的第10.4节中，讨论了通过块消元法求解KKT系统。

KKT系统为

$$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} v \\ w \end{bmatrix} = - \begin{bmatrix} g \\ h \end{bmatrix}$$

其中 $H \in S_+^n$, $A \in R^{p \times n}$, 且 $rank(A) = p < n$。

直接求解完整的KKT系统而不利用KKT矩阵的任何结构，需要 $(1/3)(p+n)^3$ 的计算成本。然而，如果 $H \succ 0$ 且 $H^{-1}$ 可以轻松获得，则可以应用块消元算法。

### 1.0.1 通过块消元法求解KKT系统

- 给定一个满足 $H \succ 0$ 的KKT系统
- 1) 令 $Q = H^{-1}A^T$ 且 $l = H^{-1}g$
- 2) 令舒尔补 $S = -AQ$
- 3) 令 $w = S^{-1}(Al - h)$
- 4) 令 $v = H^{-1}(-A^Tw - g)$

如果目标函数是可分离的，那么 $H$ 是对角矩阵，使用块消元法的总成本约为 $(1/3)p^3 + p^2n$，这比直接求解KKT系统的成本小得多。

```python
[46]: def backtracking_line_search(u, v, du, dv, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法9.2
    :param u:
    :param v:
    :param du:
    :param dv:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while (not my_f_feasible(u + t * du, v + t * dv)) \
            or r(u + t * du, v + t * dv, args) > (1 - alpha * t) * r(u, v, args):
        t = beta * t
    return t
```

在 $n_u = 1, n_v = 1$ 的特殊情况下绘制收敛过程

```python
[47]: def plot_convergence_process_in_2D(seed=1):
    """
    在 $n_u=1$, $n_v=1$ 的特殊情况下绘制收敛过程
    :return:
    """
    n_u = 1
    n_v = 1
    np.random.seed(seed)
    A = np.random.uniform(-1, 1, (n_u, n_v))

    # 随机生成鞍点 $(u_p, v_p)$，必须满足 $\nabla f(u_p,v_p)=0$
    scale = 0.1
    u_asterisk_t = np.random.rand(n_u, 1)
    v_asterisk_t = np.random.rand(n_v, 1)

    u_asterisk = u_asterisk_t / np.linalg.norm(u_asterisk_t) * scale
    v_asterisk = v_asterisk_t / np.linalg.norm(v_asterisk_t) * scale

    b = -2 * u_asterisk / (1 - (u_asterisk.T @ u_asterisk).item()) - A @ v_asterisk
    c = +2 * v_asterisk / (1 - (v_asterisk.T @ v_asterisk).item()) - A.T @ u_asterisk
    args = (A, b, c)

    # 绘制收益函数的等高线
    delta = 0.01
    min_u = -1 + delta
    max_u = 1 - delta
    min_v = -1 + delta
    max_v = 1 - delta

    u = np.arange(min_u, max_u, delta)
    v = np.arange(min_v, max_v, delta)
    U, V = np.meshgrid(u, v)
    Z = np.zeros(U.shape)

    for u_i in range(len(u)):
        for v_i in range(len(v)):
            u1 = u[u_i]
            v1 = v[v_i]
            Z[v_i][u_i] = my_f(np.array([[u1]]), np.array([[v1]]), *args)

    ax = plt.subplot(1, 1, 1)
    CS = ax.contour(U, V, Z, linestyles='dashed',
                    levels=[-3, -2, -1.5, -1, -.5, -.25, -.1, -.05, 0, 0.05, 0.1, 0.25, 0.5, 1, 1.5, 2, 3],
                    vmin=-0.5, vmax=0.5)
    ax.clabel(CS, fontsize=6, inline=True)
    ax.set_aspect('equal', adjustable='box')

    alpha = 0.01
    beta = 0.5

    epsilon_u = 1e-12
    epsilon_v = 1e-12
    max_iter = 100

    # 随机初始化起始点
    delta_u = 0.9
    delta_v = 0.8
    u0 = np.zeros([n_u, 1]) + np.random.sample() * delta_u
    v0 = np.zeros([n_v, 1]) + np.random.sample() * delta_v

    iteration = 0
    u = u0
    v = v0
    ru_norm, rv_norm = residula_norm_u_v(u, v, args)

    # 记录统计数据
    du = [ru_norm]
    dv = [rv_norm]
    fuv = [my_f(u, v, *args).item()]
    u_points = []
    v_points = []
    u_points.append(u.item())
    v_points.append(v.item())

    # 使用不可行初始点牛顿法求解凸凹博弈
    while True:
        # print('DBG: f(u, v)={}'.format(my_f(u, v, *args)))
        u_nt, v_nt = newton_step(u, v, args)
        t = backtracking_line_search(u, v, u_nt, v_nt, alpha, beta, args)
        u = u + t * u_nt
        v = v + t * v_nt

        ru_norm, rv_norm = residula_norm_u_v(u, v, args)

        # 记录统计数据
        u_points.append(u.item())
        v_points.append(v.item())
        du.append(ru_norm)
        dv.append(rv_norm)
        fuv.append(my_f(u, v, *args).item())

        if ru_norm <= epsilon_u and rv_norm <= epsilon_v:
            break

        iteration += 1
        if iteration >= max_iter:
            break

    ru_norm, rv_norm = residula_norm_u_v(u, v, args)
    fuv.append(my_f(u, v, *args).item())
    du.append(ru_norm)
    dv.append(rv_norm)

    diff_u = np.max((u - u_asterisk) ** 2)
    diff_v = np.max((v - v_asterisk) ** 2)

    print('Info: uTu = {}, vTv = {}'.format(u.T @ u, v.T @ v))
    print('Info: diff of (u, v) to the optimal point = {}, {}'.format(diff_u, diff_v))

    for i in range(len(u_points) - 1):
        ax.annotate("", xy=(u_points[i+1], v_points[i+1]), xytext=(u_points[i], v_points[i]), arrowprops=dict(arrowstyle="->"))
    ax.plot(u_points, v_points, marker='+', label=r'$(u_t, v_t)$', color='black')
    ax.legend()
    ax.grid()
    ax.set_xlabel('u')
    ax.set_ylabel('v')
    ax.set_title('f(u,v)')
    plt.show()
```

使用不可行初始点牛顿法求解凸凹博弈，并绘制凸凹博弈收敛过程中捕获的指标

```python
[48]: def plot_convergence_convex_concave_game(n_u, n_v, seed=1):
    """
    使用不可行初始点牛顿法求解凸凹博弈
    绘制凸凹博弈收敛过程中捕获的指标
    :param n_u:
    :param n_v:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    A = np.random.rand(n_u, n_v)

    # 随机生成鞍点 $(u_p, v_p)$，必须满足 $\nabla f(u_p,v_p)=0$
    scaler = 0.1
    u_asterisk_t = np.random.rand(n_u, 1)
    v_asterisk_t = np.random.rand(n_v, 1)
    u_asterisk = u_asterisk_t / np.linalg.norm(u_asterisk_t) * scaler
    v_asterisk = v_asterisk_t / np.linalg.norm(v_asterisk_t) * scaler
    b = -2 * u_asterisk / (1 - (u_asterisk.T @ u_asterisk).item()) - A @ v_asterisk
    c = +2 * v_asterisk / (1 - (v_asterisk.T @ v_asterisk).item()) - A.T @ u_asterisk
    args = (A, b, c)

    alpha = 0.01
    beta = 0.5
    epsilon_u = 1e-12
    epsilon_v = 1e-12
    max_iter = 100

    # 初始化起始点
    delta_u = 0.01
    delta_v = -0.02
    u0 = np.zeros([n_u, 1]) + np.random.sample() * delta_u
    v0 = np.zeros([n_v, 1]) + np.random.sample() * delta_v

    iteration = 0
    u = u0
    v = v0
    ru_norm, rv_norm = residula_norm_u_v(u, v, args)
    du = [ru_norm]
    dv = [rv_norm]
    fuv = [my_f(u, v, *args).item()]

    # 使用不可行初始点牛顿法求解凸凹博弈
    while True:
        print('DBG: iteration={}, f(u, v)={}'.format(iteration, my_f(u, v, *args)))
        u_nt, v_nt = newton_step(u, v, args)
        t = backtracking_line_search(u, v, u_nt, v_nt, alpha, beta, args)
        u = u + t * u_nt
        v = v + t * v_nt
        ru_norm, rv_norm = residula_norm_u_v(u, v, args)

        # 记录统计数据
        du.append(ru_norm)
        dv.append(rv_norm)
        fuv.append(my_f(u, v, *args).item())

        if ru_norm <= epsilon_u and rv_norm <= epsilon_v:
            break

        iteration += 1
        if iteration >= max_iter:
            break

    ru_norm, rv_norm = residula_norm_u_v(u, v, args)
    du.append(ru_norm)
    dv.append(rv_norm)
    fuv.append(my_f(u, v, *args).item())

    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 2, 1)
    fuv_a = np.array(fuv)
    ax.plot(fuv_a, marker='+', label='f(u,v)')
    ax.legend()
    ax.grid()
    ax.set_xlabel('iteration')
    ax.set_ylabel('f(u,v)')
    ax.xaxis.set_major_locator(MultipleLocator(1))

    ax = plt.subplot(1, 2, 2)
    ax.semilogy(du, marker='+', linestyle='dashed', fillstyle='none', label=r'$|\nabla_uf(u,v)|$')
    ax.semilogy(dv, marker='o', linestyle='dashed', fillstyle='none', label=r'$|\nabla_vf(u,v)|$')
    ax.legend()
    ax.grid()
    ax.set_xlabel('iteration')
    ax.set_ylabel(r'$|\nabla_uf(u,v)|, |\nabla_vf(u,v)|$')
    ax.xaxis.set_major_locator(MultipleLocator(1))
    plt.show()
```

```python
[49]: if __name__ == "__main__":
    plot_convergence_process_in_2D(seed=3)
```

Info: uTu = [[0.01]], vTv = [[0.01]]
Info: diff of (u, v) to the optimal point = 1.925929944387236e-34, 1.925929944387236e-34

![](img/b015cc96619af130165835e8cb024601_233_0.png)

```python
[50]: if __name__ == "__main__":
    plot_convergence_convex_concave_game(n_u=1000, n_v=1000, seed=3)
```

DBG: iteration=0, f(u, v)=[[-13.35873539]]
DBG: iteration=1, f(u, v)=[[-3.72912908]]
DBG: iteration=2, f(u, v)=[[-3.72912583]]

![](img/b015cc96619af130165835e8cb024601_234_0.png)

![](img/b015cc96619af130165835e8cb024601_234_1.png)

在本演示中，考虑以下等式约束的解析中心问题，

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^n \log x_i \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n, A \in R^{p \times n}, n = 1000$。

海森矩阵为

$$H = \text{diag}(x_1^{-2}, ..., x_n^{-2})$$

则 $H^{-1} = \text{diag}(x_1^2, ..., x_n^2)$，这也是一个对角矩阵。

```python
import numpy as np
import sys
import time
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

$$f(x) = -\sum_{i=1}^n \log x_i$$

$$\nabla f(x) = \frac{1}{x}$$

$$\nabla^2 f(x) = \text{diag}(\frac{1}{x^2})$$

要求 $x \succ 0$

```python
def my_f(x):
    """
    $f(x)=-\sum_{i=1}^n\log x_i$
    :param x:
    :return:
    """
    return -np.sum(np.log(x))

def my_derivative_f(x):
    """
    $\nabla f(x)=\dfrac{1}{x}$
    :param x:
    :return:
    """
    return -1 / x

def my_hessian_f(x):
    """
    $\nabla^2 f(x)= \text{diag}(\dfrac{1}{x^2})$
    :param x:
    :return:
    """
    return np.diag(1 / (np.squeeze(x) ** 2))

def my_f_feasible(x):
    """
    要求 $x\succ 0$
    :param x:
    :return:
    """
    return np.all(x > 0)
```

$r = \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$

$|r_{pri}|, |r_{dual}|$

$|r| = \left\| \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix} \right\|_2$

```python
def residual_f(x, nu, A, b):
    """
    $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    r_dual = my_derivative_f(x) + A.T @ nu
    r_pri = A @ x - b
    return np.block([[r_dual], [r_pri]])

def residual_dual_primal_norm_f(x, nu, A, b):
    """
    $|r_{pri}|, |r_{dual}|$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])

def residual_norm_f(x, nu, A, b):
    """
    $|r|=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array}\right] \parallel _2$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual)
```

通过直接矩阵求解KKT方程来计算原始-对偶步长

$$\left[\begin{array}{cc} \nabla^2 f(x) & A^T \\ A & 0 \end{array}\right] \left[\begin{array}{c} \Delta x_{pd} \\ \Delta \nu_{pv} \end{array}\right] = -\left[\begin{array}{c} r_{dual} \\ r_{pri} \end{array}\right]$$

```python
def primal_dual_newton_step_direct_inverse(x, nu, A, b):
    """
    通过直接矩阵求解KKT方程来计算原始-对偶步长
    $$
    \begin{array}{rccl}
    \left[\begin{array}{cc}
    \nabla^2 f(x) & A^T \\
    A & 0 \\
    \end{array}\right] &
    \left[\begin{array}{c}
    \Delta x_{pd} \\
    \Delta \nu_{pv}
    \end{array}\right] &
    = &
    -\left[
    \begin{array}{c}
    r_{dual} \\
    r_{pri} \\
    \end{array}
    \right]
    \end{array}
    $$
    其中
    $r_{dual}=\nabla f(x)+A^Tx$, $r_{pri}=Ax-b$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_residual_dual_primal = -1 * np.block([[my_derivative_f(x) + (A.T @ nu)], [A @ x - b]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(x)]
        dual_step = newton_step[len(x):]
        return True, primal_step, dual_step
    else:
        raise RuntimeError("KKT矩阵不可逆。")
```

通过块消元法求解KKT方程来计算原始-对偶步长

更多细节请参考FlexibleLecture笔记

```python
def primal_dual_newton_step_block_elimination(x, nu, A, b):
    """
    通过块消元法求解KKT方程来计算原始-对偶步长
    
    更多细节请参考FlexibleLecture笔记
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    H = my_hessian_f(x)
    g = my_derivative_f(x) + (A.T @ nu)
    h = A @ x - b
    
    H_inv = np.diag(1 / np.diag(H))
    HiAT = H_inv @ A.T
    c = H_inv @ g
    S = -A @ HiAT
    w = np.linalg.inv(S) @ (A @ c - h)
    v = H_inv @ (-A.T @ w - g)
    
    primal_step = v
    dual_step = w
    return True, primal_step, dual_step
```

回溯线搜索实现，

参见教材中的算法9.2

```python
def backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法9.2
    :param x:
    :param nu:
    :param d_x:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while (not my_f_feasible(x + d_x * t)) \
            or r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
        t = beta * t
    return t
```

获取可行模型的参数

更多细节请参考FlexibleLecture笔记

```python
def get_feasible_model_parameters(m, n, seed):
    """
    获取可行模型的参数
    更多细节请参考FlexibleLecture笔记
    :param seed:
    :param n:
    :param m:
    :return:
    """
    np.random.seed(seed)
    A = np.random.rand(m, n)
    nu_asterisk = np.random.rand(m, 1)
    inv_x_asterisk = A.T @ nu_asterisk
    x_asterisk = 1 / inv_x_asterisk
    b = A @ x_asterisk
    return A, b, nu_asterisk, x_asterisk
```

通过不可行启动方法求解等式约束问题

```python
def solve_infeasible_start_newton_method(A, b, x0, nu0, option="direct-inv", max_iteration=100):
    """
    通过不可行启动方法求解等式约束问题
    :param A:
    :param b:
    :param x0:
    :param nu0:
    :param max_iteration:
    :return:
    """
    alpha = 0.01
    beta = 0.5
    epsilon = 1e-12
    zeta = 1e-12

    x = x0
    nu = nu0
    args = (A, b)
    iteration = 0
    while True:
        if option == "direct-inv":
            success, d_x, d_nu = primal_dual_newton_step_direct_inverse(x, nu, A, b)
        elif option == "block-elim":
            success, d_x, d_nu = primal_dual_newton_step_block_elimination(x, nu, A, b)
        else:
            raise RuntimeError("错误：不支持的选项（{}）。".format(option))

        if not success:
            break
        t = backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args)
        x = x + t * d_x
        nu = nu + t * d_nu
        iteration = iteration + 1

        r_pri = np.linalg.norm(A @ x - b)
        r_dual = residual_norm_f(x, nu, A, b)
        if r_pri < zeta and r_dual <= epsilon:
            break

        if iteration >= max_iteration:
            break
```

针对固定的n和不同的m值运行性能分析

```python
def run_profiling(n, m_s, n_dial=10):
    """
    针对固定的n和不同的m值运行性能分析
    :param n:
    :param m_s:
    :param n_dial:
    :return:
    """
    matrix_inversion_methods = ["direct-inv", "block-elim"]
    elapse_time_samples = np.zeros((len(m_s), len(matrix_inversion_methods), n_dial))

    for m_i, m in enumerate(m_s):
        for seed in range(n_dial):
            for method_i, method in enumerate(matrix_inversion_methods):
                np.random.seed(seed)
                A, b, _, _ = get_feasible_model_parameters(n=n, m=m, seed=seed)
                x0 = np.ones((n, 1))
                nu0 = np.zeros((m, 1))
                start_time = time.time()

                solve_infeasible_start_newton_method(A=A, b=b, x0=x0, nu0=nu0, option=method)

                stop_time = time.time()
                elapse_time = stop_time - start_time
                elapse_time_samples[m_i, method_i, seed] = elapse_time

                #print("信息：m={}, 方法={}, 种子={}, --- 耗时 {} 秒 ---".format(m, method, seed, elapse_time))

    plt.figure(figsize=(14, 4))
    ax = plt.subplot(1, 1, 1)
    elapse_time_avg = np.average(elapse_time_samples, axis=2)

    ax.semilogx(m_s, elapse_time_avg[:, 0], marker='s', fillstyle='none', base=2, linestyle='dashed',
                label='未利用结构')
    ax.semilogx(m_s, elapse_time_avg[:, 1], marker='o', fillstyle='none', linestyle='dashed', base=2,
                label='利用对角加低秩结构')
    ax.grid()
    ax.legend()
    ax.set_xlabel('p')
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.set_ylabel('耗时（秒）')
    ax.set_xticks(m_s)
    plt.show()
```

## 第10.4节_实现_示例10.4_NL32

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/12/2022
# version ='1.0'
```

## 1 演示：求解满足等式约束的最小长度分段线性曲线

在教材《凸优化》（2004版）第10.4节中，讨论了求解满足等式约束的最小长度分段线性曲线问题，

最小化 $f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$
满足约束 $Ax = b$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。实际上，该问题等价于在 $R^2$ 中寻找满足等式约束 $Ax = b$、且节点为 $(0,0)$、$(1, x_1)$、...、$(n, x_n)$ 的最小长度曲线。

梯度 $\nabla f(x)$ 和海森矩阵 $\nabla^2 f(x) = [H_{i,j}]$ 为

$\nabla f(x) = \begin{bmatrix} \alpha_1 - \alpha_2 \\ \vdots \\ \alpha_{n-1} - \alpha_n \\ \alpha_n \end{bmatrix}$，其中 $\alpha_i = (1 + (x_i - x_{i-1})^2)^{-1/2}(x_i - x_{i-1}), x_0 = 0$

$H_{i,i-1} = -(1 + (x_i - x_{i-1})^2)^{1/2}$
$H_{i,i} = (1 + (x_i - x_{i-1})^2)^{1/2} + (1 + (x_i - x_{i+1})^2)^{1/2}$
$H_{i,i+1} = -(1 + (x_i - x_{i+1})^2)^{1/2}$

在演示中，为使问题可行，问题参数 $A, b$ 按以下方式构造，

- 随机生成 $A = [a_{i,j}] \in \mathcal{U}(0, 1)^{m \times n}$
- 随机生成 $\nu \in -\mathcal{U}(0, 1)^m$
- 令 $\beta = \gamma \frac{-A\nu}{|A\nu|_1}$，其中 $0 < \gamma < 1$（例如 $\gamma = 0.9$），使得 $|\beta|_1 = \gamma < 1$
- 令 $\alpha_i = \sum_{k=i}^n \beta_k, i = 1, ..., n$，使得 $\alpha_i - \alpha_{i+1} = \beta_i$，且 $\nabla f(x) = \beta = -A\nu^*$，其中 $\nu^* = (\frac{\gamma}{|A\nu|_1})\nu$
- 求解包含 $n$ 个方程的线性系统：$x_i^* - x_{i-1}^* = \pm \sqrt{\frac{\alpha_i^2}{1 - \alpha_i^2}}, i = 1, 2, ..., n, x_0 = 0$
- 令 $b = Ax^*$

则 $\nu^*, x^*$ 是最优性条件 $Ax = b, \nabla f(x) + A\nu = 0$ 的对偶和原始最优解。

在 $n = 1000, m = 4$ 的实验中，通过使用不可行初始点牛顿法来简化初始化，实现了带等式约束的牛顿法。作为对比，也实现了不可行初始点牛顿法。

```python
import numpy as np
import sys
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

$f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$

```python
def my_f(x):
    """
    $f(x)=(1+x_1^2)^{1/2}+\displaystyle{\sum_{i=1}^{n-1}(1+(x_{i-1}-x_i)^2)^{1/2}}$
    :param x:
    :return:
    """
    n = len(x)
    x1 = x
    x2 = np.block([[0], [x[0: n - 1]]])
    q = x1 - x2
    return np.sum(np.sqrt(q ** 2 + 1)).item()
```

$\nabla f(x) = \begin{bmatrix} \alpha_1 - \alpha_2 \\ \vdots \\ \alpha_{n-1} - \alpha_n \\ \alpha_n \end{bmatrix}$，其中 $\alpha_i = (1 + (x_i - x_{i-1})^2)^{-1/2}(x_i - x_{i-1}), x_0 = 0$

```python
def my_gradient_f(x):
    """
    $$
    \begin{array}{rclcc}
            \nabla f(x) & =
                    & \left[
                        \begin{array}{c}
                        \alpha_1 - \alpha_2 \\
                        \cdots \\
                        \alpha_{n-1} - \alpha_n \\
                        \alpha_n \\
                        \end{array}
                    \right]
                    & \text{where}
                    & \alpha_i=(1+(x_i-x_{i-1})^2)^{-1/2}(x_i-x_{i-1}), x_0=0
    \end{array}
    $$
    :param x:
    :return:
    """
    n = len(x)
    g = np.zeros((n, 1))
    g[0] = ((1 + (x[0] ** 2)) ** -0.5) * x[0] + ((1 + (x[0] - x[1]) ** 2) ** -0.5) * (x[0] - x[1])
    g[n - 1] = ((1 + (x[n - 1] - x[n - 2]) ** 2) ** -0.5) * (x[n - 1] - x[n - 2])

    for i in range(1, n - 1):
        g[i] = ((1 + (x[i] - x[i - 1]) ** 2) ** -0.5) * (x[i] - x[i - 1]) + \
               ((1 + (x[i] - x[i + 1]) ** 2) ** -0.5) * (x[i] - x[i + 1])

    gradient = g
    return gradient
```

$$H_{i,i-1} = -(1+(x_i-x_{i-1})^2)^{1/2}$$
$$H_{i,i} = (1+(x_i-x_{i-1})^2)^{1/2} + (1+(x_i-x_{i+1})^2)^{1/2}$$
$$H_{i,i+1} = -(1+(x_i-x_{i+1})^2)^{1/2}$$

```python
def my_hessian_f(x):
    """
    $\nabla^2 f(x)=[H_{i,j}]$

    $$
    \begin{array}{lcl}
        H_{i,i-1} & = & -(1+(x_i-x_{i-1})^2)^{1/2} \\
        H_{i,i} & = & (1+(x_{i}-x_{i-1})^2)^{1/2} + (1+(x_{i}-x_{i+1})^2)^{1/2} \\
        H_{i,i+1} & = & -(1+(x_{i}-x_{i+1})^2)^{1/2} \\
    \end{array}
    $$
    :param x:
    :return:
    """
    n = len(x)
    h = np.zeros((n, n))

    h[0, 0] = (1 + x[0] ** 2) ** -1.5 + (1 + (x[0] - x[1]) ** 2) ** -1.5
    h[0, 1] = -1 * (1 + (x[0] - x[1]) ** 2) ** -1.5

    for i in range(1, n - 1):
        h[i, i - 1] = -1 * (1 + (x[i - 1] - x[i]) ** 2) ** -1.5
        h[i, i] = (1 + (x[i] - x[i - 1]) ** 2) ** -1.5 + (1 + (x[i] - x[i + 1]) ** 2) ** -1.5
        h[i, i + 1] = -1 * (1 + (x[i + 1] - x[i]) ** 2) ** -1.5

    h[n - 1, n - 2] = -1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5
    h[n - 1, n - 1] = 1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5

    return h
```

通过带可行初始点的等式约束最小化牛顿法求解问题

```python
def my_newton_step_decrement(x, A):
    """
    Solve the problem via Newton's method for equality constrained minimization, with feasible starting point
    :param x:
    :param A:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_gradient = -1 * np.block([[my_gradient_f(x)], [np.zeros((A.shape[0], 1))]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_gradient
        x_nt = newton_step[0: len(x)]
        decrement = np.sqrt(x_nt.T @ my_hessian_f(x) @ x_nt).item()
        return x_nt, decrement
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

牛顿法的回溯线搜索

```python
def backtracking_line_search_newton_method(f, df, x, delta_x, alpha, beta):
    """
    backtracking line search for Newton method
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * ((df(x).T @ delta_x).item()):
        t = beta * t
    return t
```

通过不可行初始点牛顿法求解问题

```python
def primal_dual_newton_step(x, nu, A, b):
    """
    Solve the problem via infeasible-start Newton method
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_residual_dual_primal = -1 * np.block([[my_gradient_f(x) + (A.T @ nu)], [A @ x - b]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(x)]
        dual_step = newton_step[len(x):]
        return primal_step, dual_step
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

$r = \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$

$|r_{pri}|, |r_{dual}|$

$|r| = \| \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix} \|_2$

```python
def residual_f(x, nu, A, b):
    """
    $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    r_dual = my_gradient_f(x) + A.T @ nu
    r_pri = A @ x - b
    return np.block([[r_dual], [r_pri]])

def residual_dual_primal_norm_f(x, nu, A, b):
    """
    $|r_{pri}|, |r_{dual}|$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])

def residual_norm_f(x, nu, A, b):
    """
    $|r|=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array}\right] \parallel _2$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual)
```

回溯线搜索实现
参见教材中的算法10.2

```python
def backtracking_line_search_residual(x, nu, d_x, d_nu, alpha, beta, args):
    """
```

## 第10.4节_实现_示例10.4_NL34

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/13/2022
# version ='1.0'
```

## 1 演示：求解满足等式约束的最小长度分段线性曲线的进一步实验

在教科书《凸优化》（book-convex-2004）的第10.4节中，讨论了求解满足等式约束的最小长度分段线性曲线的问题，

最小化 $f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$
满足 $Ax = b$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。实际上，该问题等价于在 $R^2$ 中寻找满足等式约束 $Ax = b$、且节点为 $(0,0)$、$(1, x_1)$、...、$(n, x_n)$ 的最小长度曲线。

在另一篇文章中，使用以下两种方法回顾了求解上述问题的一些实验：

- **方法一**：使用不可行初始点牛顿法
- **方法二**：使用可行初始点牛顿法（其初始点可能来自不可行初始点牛顿法）

对于使用不可行初始点牛顿法的方法一，在实验中，它使用一个原始可行初始点 $x_0$，但仍然发现，由于KKT矩阵的奇异性，或者由于原始对偶搜索方向中的步长过小，不可行初始点牛顿法可能会中断。

在这个演示中，一个来自 $m = 2, n = 100$ 实验结果的图表将显示，方法一不会收敛（即使它从一个原始可行点开始），而方法二则如预期般收敛。

```python
def backtracking_line_search_residual(x, nu, d_x, d_nu, alpha, beta, args):
    """
    回溯线搜索实现，参见教科书中的算法10.2
    :param x:
    :param nu:
    :param d_x:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
        t = beta * t
    return t
```

获取可行问题的模型参数A, b
更多信息请参考FlexibleLecture笔记

```python
def get_A_b_feasible(n, m):
    """
    获取可行问题的模型参数A, b
    更多信息请参考FlexibleLecture笔记
    :param n:
    :param m:
    :return:
    """
    A = np.random.rand(m, n)
    nu = -1 * np.random.rand(m, 1)
    beta = -1 * A.T @ nu
    sum_beta = np.sum(beta)
    gamma = 0.9
    scale = 1 / sum_beta * gamma
    nu_asterisk = nu * scale
    beta_scaled = beta * scale

    alpha = np.zeros((n, 1))
    t = np.zeros((n, 1))
    for i in range(n):
        alpha[i] = np.sum(beta_scaled[i:])
        t[i] = np.sqrt(alpha[i] ** 2 / (1 - alpha[i] ** 2))

    x_asterisk = np.zeros((n, 1))
    x_asterisk[0] = t[0]
    for i in range(1, n):
        x_asterisk[i] = t[i] + x_asterisk[i - 1]

    b = A @ x_asterisk

    if not np.allclose(my_gradient_f(x_asterisk) + A.T @ nu_asterisk, 0):
        raise RuntimeError('生成A, b, nu失败')

    return A, b, x_asterisk, nu_asterisk
```

随机生成满足等式约束的最小长度分段线性曲线问题的模型参数

使用不可行初始点牛顿法求解问题

```python
def solve_by_infeasible_start_newton_method(n, m, seed, max_iteration=20):
    """
    随机生成满足等式约束的最小长度分段线性曲线问题的模型参数
    使用不可行初始点牛顿法求解问题
    :param n:
    :param m:
    :param seed:
    :param max_iteration:
    :return:
    """
    np.random.seed(seed)

    A, b, x_asterisk, nu_asterisk = get_A_b_feasible(n, m)
    alpha = 0.5
    beta = 0.5
    epsilon = 1e-12
    zeta = 1e-14

    x0 = np.random.uniform(-1, 1, (n, 1))
    nu0 = np.random.uniform(-1, 1, (m, 1))

    # if not np.all(A @ x0 <= b):
    #     raise RuntimeError('初始点x0不在问题的定义域内。')

    x = x0
    nu = nu0
    args = (A, b)
    iteration = 0

    fx = [my_f(x)]
    found_1st_feasible_x0 = False
    first_feasible_x0 = None
    first_feasible_x0_offset = 0
    try:
        while True:
            d_x, d_nu = primal_dual_newton_step(x, nu, A, b)
            step = backtracking_line_search_residual(x, nu, d_x, d_nu, alpha, beta, args)
            x = x + step * d_x
            nu = nu + step * d_nu

            fx.append(my_f(x))
            iteration += 1

            if np.linalg.norm(A @ x - b) < zeta and residual_norm_f(x, nu, A, b) <= epsilon:
                break

            if step == 1 and found_1st_feasible_x0 == False:
                found_1st_feasible_x0 = True
                first_feasible_x0_offset = len(fx)
                first_feasible_x0 = x

            if iteration >= max_iteration:
                break
    except Exception as e:
        print('信息：不可行初始点牛顿法中断。')

    return A, b, x_asterisk, fx, found_1st_feasible_x0, first_feasible_x0, first_feasible_x0_offset
```

使用可行初始点x0求解满足等式约束的最小长度分段线性曲线问题

```python
def solve_by_newton_method_with_feasible_start_point(x0, A, b, max_iteration=20):
    """
    使用可行初始点x0求解满足等式约束的最小长度分段线性曲线问题
    :param x0:
    :param A:
    :param b:
    :param max_iteration:
    :return:
    """

    x = x0.copy()
    if not np.allclose(A @ x - b, 0):
        raise RuntimeError('应为原始可行点。')

    alpha = 0.5
    beta = 0.5
    epsilon = 1e-12

    x_nt, decrement = my_newton_step_decrement(x, A)
    fx = [my_f(x)]

    iteration = 0
    while decrement / 2 > epsilon:
        # print('信息：迭代次数 = {} 衰减量 = {}, fx = {}'.format(iter, decrement, my_f(x)))
        step = backtracking_line_search_newton_method(my_f, my_gradient_f, x, x_nt, alpha, beta)
        x_next = x + step * x_nt
        x = x_next

        fx.append(my_f(x))

        x_nt, decrement = my_newton_step_decrement(x, A)
        iteration = iteration + 1

        if iteration > max_iteration:
            raise RuntimeError('错误：在最大牛顿迭代次数内未能收敛。')
            break

    # print('信息：迭代次数 = {} 衰减量 = {}, fx = {}'.format(iteration, decrement, fx[-1]))
    # print('信息：x_p, |diff| = {}'.format(np.linalg.norm(x - x_asterisk)))
    return fx
```

首先使用不可行初始点牛顿法求解满足等式约束的最小长度分段线性曲线问题以获得一个可行初始点，然后使用可行初始点牛顿法求解

```python
def solve_minimum_length_piecewise_curve_problem(n, m, seed):
    """
    求解满足等式约束的最小长度分段线性曲线问题
    首先使用不可行初始点牛顿法以获得一个可行初始点，
    然后使用可行初始点牛顿法求解
    :param n:
    :param m:
    :param seed:
    :return:
    """
    A, b, x_asterisk, fx, found_1st_feasible_x0, x0, first_feasible_x0_offset = \
        solve_by_infeasible_start_newton_method(n=n, m=m, seed=seed)
    fmin = my_f(x_asterisk)

    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 1, 1)
    ax.semilogy([i for i in range(len(fx))], np.array(fx) - fmin, marker='+', color='black',
                label='不可行初始点启动（将在几次迭代后中断）')

    fx = solve_by_newton_method_with_feasible_start_point(x0=x0, A=A, b=b)
    ax.semilogy([i + first_feasible_x0_offset - 1 for i in range(len(fx))], np.array(fx) - fmin, marker='x', color='green',
                label='不可行初始点启动，但在满足等式约束后继续使用牛顿法')
    ax.grid()
    ax.set_xlabel('迭代次数')
    ax.set_ylabel(r'f(x)-$p^*$')
    ax.legend()
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    plt.show()
```

```python
if __name__ == "__main__":
    solve_minimum_length_piecewise_curve_problem(n=1000, m=4, seed=3)
```

信息：不可行初始点牛顿法中断。

![](img/b015cc96619af130165835e8cb024601_254_0.png)

在本演示中，我们模拟了进一步的实验，以在固定 $m = 4$ 且 $n = 10, 50, 100, 500, 1000$ 及更多值的情况下，进一步比较上述两种方法。在实验中，当 $n$ 增加但小于 500 时，方法-I 仍能实现收敛，但其收敛速度比方法-II 慢得多。当 $n$ 大于 500 时，方法-I 由于 KKT 矩阵病态而失效。为避免失效，有必要在回溯线搜索方法中进一步限制步长 $t$，即 $x + tx_{nt}$ 处的 KKT 矩阵不应是病态的。

```python
import numpy as np
import sys
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

$$f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$$

$$\nabla f(x) = \begin{bmatrix} \alpha_1 - \alpha_2 \\ \vdots \\ \alpha_{n-1} - \alpha_n \\ \alpha_n \end{bmatrix} \quad \text{其中} \quad \alpha_i = (1 + (x_i - x_{i-1})^2)^{-1/2}(x_i - x_{i-1}), x_0 = 0$$

$$H_{i,i-1} = -(1 + (x_i - x_{i-1})^2)^{1/2}$$
$$H_{i,i} = (1 + (x_i - x_{i-1})^2)^{1/2} + (1 + (x_i - x_{i+1})^2)^{1/2}$$
$$H_{i,i+1} = -(1 + (x_i - x_{i+1})^2)^{1/2}$$

```python
def my_f(x):
    """
    $f(x)=(1+x_1^2)^{1/2}+\displaystyle{\sum_{i=1}^{n-1}(1+(x_{i-1}-x_i)^2)^{1/2}}$
    :param x:
    :return:
    """
    n = len(x)
    x1 = x
    x2 = np.block([[0], [x[0: n - 1]]])
    q = x1 - x2
    return np.sum(np.sqrt(q ** 2 + 1)).item()

def my_gradient_f(x):
    """
    $$
    \begin{array}{rclcc}
        \nabla f(x) & = 
        & \left[
        \begin{array}{c}
        \alpha_1 - \alpha_2 \\
        \cdots \\
        \alpha_{n-1} - \alpha_n \\
        \alpha_n \\
        \end{array}
        \right]
        & \text{其中}
        & \alpha_i=(1+(x_i-x_{i-1})^2)^{-1/2}(x_i-x_{i-1}), x_0=0
    \end{array}
    $$
    :param x:
    :return:
    """
    n = len(x)
    g = np.zeros((n, 1))
    g[0] = ((1 + (x[0] ** 2)) ** -0.5) * x[0] + ((1 + (x[0] - x[1]) ** 2) ** -0.5) * (x[0] - x[1])
    g[n - 1] = ((1 + (x[n - 1] - x[n - 2]) ** 2) ** -0.5) * (x[n - 1] - x[n - 2])

    for i in range(1, n - 1):
        g[i] = ((1 + (x[i] - x[i - 1]) ** 2) ** -0.5) * (x[i] - x[i - 1]) + \
               ((1 + (x[i] - x[i + 1]) ** 2) ** -0.5) * (x[i] - x[i + 1])

    gradient = g
    return gradient
```

```python
def my_hessian_f(x):
    """
    $\nabla^2 f(x)=[H_{i,j}]$

    $$
    \begin{array}{lcl}
        H_{i,i-1} & = & -(1+(x_{i}-x_{i-1})^2)^{1/2} \\
        H_{i,i} & = & (1+(x_{i}-x_{i-1})^2)^{1/2} + (1+(x_{i}-x_{i+1})^2)^{1/2} \\
        H_{i,i+1} & = & -(1+(x_{i}-x_{i+1})^2)^{1/2} \\
    \end{array}
    $$
    :param x:
    :return:
    """
    n = len(x)
    h = np.zeros((n, n))

    h[0, 0] = (1 + x[0] ** 2) ** -1.5 + (1 + (x[0] - x[1]) ** 2) ** -1.5
    h[0, 1] = -1 * (1 + (x[0] - x[1]) ** 2) ** -1.5

    for i in range(1, n - 1):
        h[i, i - 1] = -1 * (1 + (x[i - 1] - x[i]) ** 2) ** -1.5
        h[i, i] = (1 + (x[i] - x[i - 1]) ** 2) ** -1.5 + (1 + (x[i] - x[i + 1]) ** 2) ** -1.5
        h[i, i + 1] = -1 * (1 + (x[i + 1] - x[i]) ** 2) ** -1.5

    h[n - 1, n - 2] = -1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5
    h[n - 1, n - 1] = 1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5

    return h
```

通过等式约束最小化的牛顿法求解问题，使用可行初始点

```python
def my_newton_step_decrement(x, A):
    """
    通过等式约束最小化的牛顿法求解问题，使用可行初始点
    :param x:
    :param A:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_gradient = -1 * np.block([[my_gradient_f(x)], [np.zeros((A.shape[0], 1))]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_gradient
        x_nt = newton_step[0: len(x)]
        decrement = np.sqrt(x_nt.T @ my_hessian_f(x) @ x_nt).item()
        return x_nt, decrement
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

牛顿法的回溯线搜索

```python
def backtracking_line_search_newton_method(f, df, x, delta_x, alpha, beta):
    """
    牛顿法的回溯线搜索
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * ((df(x).T @ delta_x).item()):
        t = beta * t
    return t
```

通过不可行初始点牛顿法求解问题

```python
def primal_dual_newton_step(x, nu, A, b):
    """
    通过不可行初始点牛顿法求解问题
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_residual_dual_primal = -1 * np.block([[my_gradient_f(x) + (A.T @ nu)], [A @ x - b]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(x)]
        dual_step = newton_step[len(x):]
        return primal_step, dual_step
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

$r = \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix}$

$|r_{pri}|, |r_{dual}|$

$|r| = \left\| \begin{bmatrix} r_{dual} \\ r_{pri} \end{bmatrix} \right\|_2$

```python
def residual_f(x, nu, A, b):
    """
    $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    r_dual = my_gradient_f(x) + A.T @ nu
    r_pri = A @ x - b
    return np.block([[r_dual], [r_pri]])

def residual_dual_primal_norm_f(x, nu, A, b):
    """
    $|r_{pri}|, |r_{dual}|$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])

def residual_norm_f(x, nu, A, b):
    """
    $|r|=\parallel \left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array}\right] \parallel _2$
    :param x:
    :param nu:
    :param A:
    :param b:
    :return:
    """
    residual = residual_f(x, nu, A, b)
    return np.linalg.norm(residual)
```

回溯线搜索实现，参见教材中的算法 10.2

```python
def backtracking_line_search_residual(x, nu, d_x, d_nu, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法 10.2
    :param x:
    :param nu:
    :param d_x:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    r = residual_norm_f
    while r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
        t = beta * t
    return t
```

获取可行问题的模型参数 A, b

更多信息请参阅 FlexibleLecture Note

```python
def get_A_b_feasible(n, m):
    """
    获取可行问题的模型参数 A, b
    更多信息请参阅 FlexibleLecture Note
    :param n:
    :param m:
    :return:
    """
    A = np.random.rand(m, n)
    nu = np.zeros((m, 1))
    for mi in range(m):
        if mi % 2 == 0:
            nu[mi, 0] = np.random.sample()
        else:
            nu[mi, 0] = -1 * np.random.sample()

    beta = -1 * A.T @ nu
    sum_beta = np.sum(np.abs(beta))
    scale = 1 / sum_beta * 0.1
    nu_scaled = nu * scale
    beta_scaled = beta * scale

    alpha = np.zeros((n, 1))
    delta_i = np.zeros((n, 1))
    for i in range(n):
        alpha[i] = np.sum(beta_scaled[i :])
        sign = np.sign(alpha[i])
        delta_i[i] = sign * np.sqrt(alpha[i] ** 2 / (1 - alpha[i] ** 2))

    x_asterisk = np.zeros((n, 1))
    x_asterisk[0] = delta_i[0]
    for i in range(1, n):
        x_asterisk[i] = delta_i[i] + x_asterisk[i-1]

    b = A @ x_asterisk
    if not np.allclose(my_gradient_f(x_asterisk) + A.T @ nu_scaled, 0):
        raise RuntimeError('failure in generating A, b, nu')

    return A, b, x_asterisk, nu_scaled
```

## 从已满足 $Ax^* = b$ 的最优点 $x^*$ 出发，获取另一个满足 $Ax_0 = b$ 的可行点 $x_0$

```python
def get_feasible_start_point(A, x_asterisk, b):
    """
    Get another feasible point $x_0$, such that $Ax_0=b$ from the optimal point $x^*$ which already satisfies $Ax^*=b$
    :param A:
    :param x_asterisk:
    :param b:
    :return:
    """
    m, n = A.shape
    A_L = A[:, 0: m]
    A_R = A[:, m: n]
    x_r = np.random.uniform(-1, 1, (n-m, 1))
    x_l = -1 * np.linalg.inv(A_L) @ (A_R @ x_r)
    x0 = x_asterisk + np.block([[x_l], [x_r]])

    if not np.allclose(A @ x0 - b, 0):
        raise RuntimeError('Ax0 should be feasible')

    return x0
```

## 随机生成满足等式约束的最短分段线性曲线模型的参数

## 使用不可行初始点牛顿法求解问题

```python
def solve_by_infeasible_start_newton_method(n, m, seed, max_iteration=20):
    """
    Generate randomly the model parameters for the Minimum Length Piecewise-Linear Curve Subject to Equality Constraints
    Solve the problem by infeasible start Newton method
    :param n:
    :param m:
    :param seed:
    :param max_iteration:
    :return:
    """
    np.random.seed(seed)

    A, b, x_asterisk, nu_asterisk = get_A_b_feasible(n, m)
    alpha = 0.5
    beta = 0.5
    epsilon = 1e-10
    zeta = 1e-14

    x0 = get_feasible_start_point(A, x_asterisk, b)
    nu0 = np.random.uniform(-1, 1, (m, 1))

    x = x0
    nu = nu0
    args = (A, b)
    iteration = 0

    fx = [my_f(x)]
    found_1st_feasible_x0 = False
    first_feasible_x0 = None
    first_feasible_x0_offset = 0
    try:
        while True:
            d_x, d_nu = primal_dual_newton_step(x, nu, A, b)
            step = backtracking_line_search_residual(x, nu, d_x, d_nu, alpha, beta, args)
            x = x + step * d_x
            nu = nu + step * d_nu

            fx.append(my_f(x))
            #print('Info: iteration = {} fx = {}, step={}'.format(iteration, fx[-1], step))

            iteration += 1
            if np.linalg.norm(A @ x - b) < zeta and residual_norm_f(x, nu, A, b) <= epsilon:
                break

            if step == 1 and found_1st_feasible_x0 == False:
                found_1st_feasible_x0 = True
                first_feasible_x0_offset = len(fx)
                first_feasible_x0 = x

            if iteration >= max_iteration:
                break
    except Exception as e:
        print('Info: infeasible start Newton method interrupted.')

    return A, b, x_asterisk, fx, found_1st_feasible_x0, first_feasible_x0, first_feasible_x0_offset
```

## 使用可行初始点 $x_0$ 求解满足等式约束的最短分段线性曲线问题

```python
def solve_by_newton_method_with_feasible_start_point(x0, A, b, max_iteration=20):
    """
    Solve the Minimum Length Piecewise-Linear Curve Subject to Equality Constraints Problem with
    feasible start point x0
    :param x0:
    :param A:
    :param b:
    :param max_iteration:
    :return:
    """

    x = x0.copy()
    if not np.allclose(A @ x - b, 0):
        raise RuntimeError('it should be primal feasible.')

    alpha = 0.5
    beta = 0.5
    epsilon = 1e-10

    x_nt, decrement = my_newton_step_decrement(x, A)
    fx = [my_f(x)]

    iteration = 0
    while decrement / 2 > epsilon:
        step = backtracking_line_search_newton_method(my_f, my_gradient_f, x, x_nt, alpha, beta)
        #print('Info: iteration = {} decrement = {}, fx = {}, step={}'.format(iteration, decrement, my_f(x), step))
        x_next = x + step * x_nt
        x = x_next

        fx.append(my_f(x))

        x_nt, decrement = my_newton_step_decrement(x, A)
        iteration = iteration + 1

        if iteration > max_iteration:
            print('Warning: fail to converge within max Newton iteration.')
            break

    # print('Info: iteration = {} decrement = {}, fx = {}'.format(iteration, decrement, fx[-1]))
    # print('Info: x_p, |diff| = {}'.format(np.linalg.norm(x - x_asterisk)))
    return fx
```

## 首先使用不可行初始点牛顿法获取可行初始点，然后使用可行初始点牛顿法求解满足等式约束的最短分段线性曲线问题

```python
def solve_minimum_length_piecewise_curve_problem(n, m, seed, max_iteration=40):
    """
    Solve the Minimum Length Piecewise-Linear Curve Subject to Equality Constraints problem
    first with the infeasible start Newton method to get a feasible start point,
    and then with the feasible start Newton method
    :param n:
    :param m:
    :param seed:
    :return:
    """
    A, b, x_asterisk, fx, found_1st_feasible_x0, x0_t, first_feasible_x0_offset = \
        solve_by_infeasible_start_newton_method(n=n, m=m, seed=seed, max_iteration=max_iteration)
    fmin = my_f(x_asterisk)

    plt.figure(figsize=(12, 4))
    ax = plt.subplot(2, 1, 1)
    ax.semilogy([i for i in range(len(fx))], np.array(fx) - fmin, marker='+', color='black',
                label='infeasible started (which may breakdown after several iterations)')

    if found_1st_feasible_x0 == True:
        x0 = x0_t
    else:
        x0 = get_feasible_start_point(A, x_asterisk, b)

    fx = solve_by_newton_method_with_feasible_start_point(x0=x0, A=A, b=b, max_iteration=max_iteration)
    ax.semilogy([i + first_feasible_x0_offset - 1 for i in range(len(fx))], np.array(fx) - fmin, marker='x', color='green',
                label='infeasible started but continued with Newton method under feasible equality constraint')
    ax.grid()
    ax.set_xlabel('iteration')
    ax.set_ylabel(r'f(x)-$p^*$')
    ax.set_xlim(0, max_iteration)
    ax.legend()
    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))

    ax = plt.subplot(2, 1, 2)
    ax.plot(np.arange(n+1).tolist(), [0] + np.squeeze(x_asterisk).tolist(), marker='+', label=r'$Ax=b, b[0]={:.5f} and b[1]={:.5f}'.format(b[0].item(), b[1].item()))
    ax.grid()
    ax.set_xlabel('n')
    ax.set_ylabel(r'$x^*_n$')
    ax.legend()
    plt.show()
```

## 对于固定的 $m$ 和 $n_s$ 中不同的 $n$，首先使用不可行初始点牛顿法获取可行初始点，然后使用可行初始点牛顿法求解满足等式约束的最短分段线性曲线问题

```python
def solve_minimum_length_piecewise_curve_problem_fixed_m_diff_n(n_s, m, seed, max_iteration=40):
    """
    For a fixed m, and different n in $n_s$, solve the Minimum Length
    Piecewise-Linear Curve Subject to Equality Constraints problem
    first with the infeasible start Newton method to get a feasible start point,
    and then with the feasible start Newton method
    :param n_s:
    :param m:
    :param seed:
    :param max_iteration:
    :return:
    """
    plt.figure(figsize=(16, 8))
    num_of_n = len(n_s)

    for n_i, n in enumerate(n_s):
        A, b, x_asterisk, fx, found_1st_feasible_x0, x0_t, first_feasible_x0_offset = \
            solve_by_infeasible_start_newton_method(n=n, m=m, seed=seed, max_iteration=max_iteration)
        fmin = my_f(x_asterisk)

        ax = plt.subplot(num_of_n, 1, n_i+1)
        ax.semilogy([i for i in range(len(fx))], np.array(fx) - fmin, marker='+', color='black',
                    label='m={},n={},infeasible started (which will breakdown after several iterations)'.format(m, n))

        if found_1st_feasible_x0 == True:
            x0 = x0_t
        else:
            x0 = get_feasible_start_point(A, x_asterisk, b)

        fx = solve_by_newton_method_with_feasible_start_point(x0=x0, A=A, b=b, max_iteration=max_iteration)
        ax.semilogy([i + first_feasible_x0_offset - 1 for i in range(len(fx))], np.array(fx) - fmin, marker='x', color='green',
                    label='m={},n={}, infeasible started but continued with Newton method under feasible equality constraint'.format(m, n))
        ax.grid()
        ax.set_xlabel('iteration')
        ax.set_ylabel(r'f(x)-$p^*$')
        ax.set_xlim(0, max_iteration)
        ax.legend()
        ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))

    plt.show()
```

```python
if __name__ == "__main__":
    solve_minimum_length_piecewise_curve_problem(n=100, m=2, seed=2)
```

![](img/b015cc96619af130165835e8cb024601_267_0.png)

```python
if __name__ == "__main__":
    solve_minimum_length_piecewise_curve_problem_fixed_m_diff_n(n_s=[10, 50, 100], m=4, seed=2)
```

信息：不可行初始点牛顿法已中断。

## 第10.4节 实现示例 10.4 NL35

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/13/2022
# version ='1.0'
```

## 1 演示：使用块消元法求解满足等式约束的最小长度分段线性曲线的实验

在教材 book-convex-2004 的第10.4节中，讨论了寻找满足等式约束的最小长度分段线性曲线的问题，

$$\begin{aligned} \text{minimize} \quad & f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2} \\ \text{subject to} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。在使用牛顿法求解上述最小化问题时，通常需要通过通用求逆（例如 $numpy.linalg.inv()$）来求解以下KKT系统。

$$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} v \\ w \end{bmatrix} = - \begin{bmatrix} g \\ h \end{bmatrix}$$

然而，在此问题中，$f(x)$ 是相邻变量对函数的求和，因此海森矩阵 $H = \nabla^2 f(x)$ 是三对角矩阵，并且在给定 $H \succ 0$ 的条件下，可以使用块消元法来计算牛顿步长。

### 1.0.1 通过块消元法求解KKT系统

**给定一个满足 $H \succ 0$ 的KKT系统**

- 1) 令 $Q = H^{-1}A^T$ 且 $l = H^{-1}g$
- 2) 令舒尔补 $S = -AQ$
- 3) 令 $w = S^{-1}(Al - h)$
- 4) 令 $v = H^{-1}(-A^T w - g)$

在演示中，对于一系列 $n = 1000, m = 5, 50, 100, 200, 300, 400, 500$ 的问题，比较了通用求逆和块消元法在计算牛顿步长时的性能。

```python
import numpy as np
import sys
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.linalg import eigh_tridiagonal
import time
```

$$f(x) = (1 + x_1^2)^{1/2} + \sum_{i=1}^{n-1} (1 + (x_{i-1} - x_i)^2)^{1/2}$$

$$\nabla f(x) = \begin{bmatrix} \alpha_1 - \alpha_2 \\ \vdots \\ \alpha_{n-1} - \alpha_n \\ \alpha_n \end{bmatrix} \quad \text{其中} \quad \alpha_i = (1 + (x_i - x_{i-1})^2)^{-1/2}(x_i - x_{i-1}), x_0 = 0$$

$$H_{i,i-1} = -(1 + (x_i - x_{i-1})^2)^{1/2}$$
$$H_{i,i} = (1 + (x_i - x_{i-1})^2)^{1/2} + (1 + (x_i - x_{i+1})^2)^{1/2}$$
$$H_{i,i+1} = -(1 + (x_i - x_{i+1})^2)^{1/2}$$

```python
def my_f(x):
    """
    $f(x)=(1+x_1^2)^{1/2}+\displaystyle{\sum_{i=1}^{n-1}(1+(x_{i-1}-x_i)^2)^{1/2}}$
    :param x:
    :return:
    """
    n = len(x)
    x1 = x
    x2 = np.block([[0], [x[0: n - 1]]])
    q = x1 - x2
    return np.sum(np.sqrt(q ** 2 + 1)).item()

def my_gradient_f(x):
    """
    $$
    \begin{array}{rclcc}
        \nabla f(x) & = & \left[
            \begin{array}{c}
                \alpha_1 - \alpha_2 \\
                \vdots \\
                \alpha_{n-1} - \alpha_n \\
                \alpha_n
            \end{array}
        \right]
    \end{array}
    $$
    """
    n = len(x)
    x1 = x
    x2 = np.block([[0], [x[0: n - 1]]])
    x3 = np.block([[x[1: n]], [0]])
    q1 = x1 - x2
    q2 = x1 - x3
    alpha1 = q1 / np.sqrt(q1 ** 2 + 1)
    alpha2 = q2 / np.sqrt(q2 ** 2 + 1)
    return np.block([alpha1[0] - alpha2[0], alpha1[1:n] - alpha2[1:n], alpha1[n-1]])
```

```python
def my_gradient_f(x):
    """
    $$
    \begin{array}{rclcc}
        \nabla f(x) & = & \left[
            \begin{array}{c}
                \alpha_1 - \alpha_2 \\
                \vdots \\
                \alpha_{n-1} - \alpha_n \\
                \alpha_n
            \end{array}
        \right]
    \end{array}
    $$
    其中 $\alpha_i=(1+(x_i-x_{i-1})^2)^{-1/2}(x_i-x_{i-1}), x_0=0$
    :param x:
    :return:
    """
    n = len(x)
    g = np.zeros((n, 1))
    g[0] = ((1 + (x[0] ** 2)) ** -0.5) * x[0] + ((1 + (x[0] - x[1]) ** 2) ** -0.5) * (x[0] - x[1])
    g[n - 1] = ((1 + (x[n - 1] - x[n - 2]) ** 2) ** -0.5) * (x[n - 1] - x[n - 2])

    for i in range(1, n - 1):
        g[i] = ((1 + (x[i] - x[i - 1]) ** 2) ** -0.5) * (x[i] - x[i - 1]) + \
               ((1 + (x[i] - x[i + 1]) ** 2) ** -0.5) * (x[i] - x[i + 1])

    gradient = g
    return gradient
```

```python
def my_hessian_f(x):
    """
    $\nabla^2 f(x)=[H_{i,j}]$

    $$
    \begin{array}{lcl}
        H_{i,i-1} & = & -(1+(x_{i}-x_{i-1})^2)^{1/2} \\
        H_{i,i} & = & (1+(x_{i}-x_{i-1})^2)^{1/2} + (1+(x_{i}-x_{i+1})^2)^{1/2} \\
        H_{i,i+1} & = & -(1+(x_{i}-x_{i+1})^2)^{1/2} \\
    \end{array}
    $$
    :param x:
    :return:
    """
    n = len(x)
    h = np.zeros((n, n))

    h[0, 0] = (1 + x[0] ** 2) ** -1.5 + (1 + (x[0] - x[1]) ** 2) ** -1.5
    h[0, 1] = -1 * (1 + (x[0] - x[1]) ** 2) ** -1.5

    for i in range(1, n - 1):
        h[i, i - 1] = -1 * (1 + (x[i - 1] - x[i]) ** 2) ** -1.5
        h[i, i] = (1 + (x[i] - x[i - 1]) ** 2) ** -1.5 + (1 + (x[i] - x[i + 1]) ** 2) ** -1.5
        h[i, i + 1] = -1 * (1 + (x[i + 1] - x[i]) ** 2) ** -1.5

    h[n - 1, n - 2] = -1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5
    h[n - 1, n - 1] = 1 * (1 + (x[n - 1] - x[n - 2]) ** 2) ** -1.5

    return h
```

通过牛顿法求解等式约束最小化问题，使用可行初始点，通过直接求逆计算矩阵逆

```python
def my_newton_step_decrement_direct_inversion(x, A):
    """
    通过牛顿法求解等式约束最小化问题，使用可行初始点
    通过直接求逆计算矩阵逆
    :param x:
    :param A:
    :return:
    """
    KKT_matrix = np.block([[my_hessian_f(x), A.T], [A, np.zeros((A.shape[0], A.shape[0]))]])
    minus_gradient = -1 * np.block([[my_gradient_f(x)], [np.zeros((A.shape[0], 1))]])
    conditional = np.linalg.cond(KKT_matrix)
    if conditional < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_gradient
        x_nt = newton_step[0: len(x)]
        decrement = np.sqrt(x_nt.T @ my_hessian_f(x) @ x_nt).item()
        return x_nt, decrement, conditional
    else:
        raise RuntimeError("KKT矩阵不可逆。")
```

通过牛顿法求解等式约束最小化问题，使用可行初始点，对三对角海森矩阵使用块消元法

```python
def my_newton_step_decrement_block_elimination(x, A):
    """
    通过牛顿法求解等式约束最小化问题，使用可行初始点
    对三对角海森矩阵使用块消元法
    :param x:
    :param A:
    :return:
    """
    H = my_hessian_f(x)
    g = my_gradient_f(x)
    h = np.zeros((A.shape[0], 1))
    conditional = np.linalg.cond(H)
    if conditional > 1 / sys.float_info.epsilon:
        raise RuntimeError("H应该是正定的。")
    else:
        d = np.diag(H)
        e = np.diag(H, k=1)
        w, v = eigh_tridiagonal(d, e)
        H_inv = v @ np.diag(1 / w) @ v.T
        R = H_inv @ A.T
        r = H_inv @ g
        S = -A @ R
        w = np.linalg.inv(S) @ (A @ r - h)  # A@r-h=A@r 因为 h=0
        v = H_inv @ (-A.T @ w - g)
        x_nt = v

        decrement = np.sqrt(x_nt.T @ H @ x_nt).item()
        return x_nt, decrement, conditional
```

牛顿法的回溯线搜索

```python
def backtracking_line_search_newton_method(f, df, x, delta_x, alpha, beta):
    """
    牛顿法的回溯线搜索
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :return:
    """
    t = 1
    while f(x + delta_x * t) > f(x) + alpha * t * ((df(x).T @ delta_x).item()):
        t = beta * t
    return t
```

获取可行问题的模型参数 A, b

更多信息请参考 FlexibleLecture 笔记

```python
def get_A_b_feasible(n, m):
    """
    获取可行问题的模型参数 A, b
    更多信息请参考 FlexibleLecture 笔记
    :param n:
    :param m:
    :return:
    """
    A = np.random.rand(m, n)
    nu = np.zeros((m, 1))
    for mi in range(m):
        if mi % 2 == 0:
            nu[mi, 0] = np.random.sample()
        else:
            nu[mi, 0] = -1 * np.random.sample()

    beta = -1 * A.T @ nu
    sum_beta = np.sum(np.abs(beta))
    scale = 1 / sum_beta * 0.1
    nu_scaled = nu * scale
    beta_scaled = beta * scale

    alpha = np.zeros((n, 1))
    delta_i = np.zeros((n, 1))
    for i in range(n):
        alpha[i] = np.sum(beta_scaled[i :])
        sign = np.sign(alpha[i])
        delta_i[i] = sign * np.sqrt(alpha[i] ** 2 / (1 - alpha[i] ** 2))

    x_asterisk = np.zeros((n, 1))
    x_asterisk[0] = delta_i[0]
    for i in range(1, n):
        x_asterisk[i] = delta_i[i] + x_asterisk[i-1]

    b = A @ x_asterisk
    if not np.allclose(my_gradient_f(x_asterisk) + A.T @ nu_scaled, 0):
        raise RuntimeError('生成 A, b, nu 失败')

    return A, b, x_asterisk, nu_scaled
```

从已满足 $Ax^* = b$ 的最优点 $x^*$ 获取另一个可行点 $x0$，使得 $Ax_0 = b$

```python
def get_feasible_start_point(A, x_asterisk, b):
    """
    从已满足 $Ax^*=b$ 的最优点 $x^*$ 获取另一个可行点 $x0$，使得 $Ax_0=b$
    :param A:
    :param x_asterisk:
    :param b:
    :return:
    """
```

m, n = A.shape
A_L = A[:, 0: m]
A_R = A[:, m: n]
x_r = np.random.uniform(-1, 1, (n-m, 1))
x_l = -1 * np.linalg.inv(A_L) @ (A_R @ x_r)
x0 = x_asterisk + np.block([[x_l], [x_r]])

if not np.allclose(A @ x0 - b, 0):
    raise RuntimeError('Ax0 should be feasible')

return x0
```

在固定 n 和不同 m 下求解最小长度分段曲线问题的性能分析

```
[19]: def profiling_minimum_length_piecewise_curve_problem(n, ms, seed=2):
    """
    在固定 n 和不同 m 下求解最小长度分段曲线问题的性能分析
    :param n:
    :param ms:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 8))
    ax1 = plt.subplot(3, 1, 2)
    ax2 = plt.subplot(3, 1, 1)
    ax3 = plt.subplot(3, 1, 3)
    ax1.grid()
    ax2.grid()
    ax3.grid()

    method_names = ['direct inversion', 'block elimination']
    colors = ['black', 'blue']
    markers = [['o', 's', '+', '<', '>', '', '', '^'], ['o', 's', '+', '<', '>', '', '', '^']]
    elapse_time_log = np.zeros((len(method_names), len(ms)))
    for method_i, newton_step_decrement_f in enumerate([my_newton_step_decrement_direct_inversion,
                                                        my_newton_step_decrement_block_elimination]):
        for m_i, m in enumerate(ms):
            np.random.seed(seed)
            A, b, x_asterisk, _ = get_A_b_feasible(n, m)
            fmin = my_f(x_asterisk)
            x0 = get_feasible_start_point(A, x_asterisk, b)

            alpha = 0.5
beta = 0.5
epsilon = 1e-10
max_iter = 40
iteration = 0

x = x0
if not np.allclose(A @ x - b, 0):
    raise RuntimeError('it should be primal feasible.')

fx = [my_f(x)]
start_time = time.time()
x_nt, decrement, condition = newton_step_decrement_f(x, A)
stop_time = time.time()
elapse_time = stop_time - start_time

elapse_times = [elapse_time]
kkt_conditions = [condition]

while decrement / 2 > epsilon:
    #print('Info: m={}, method={}, iteration={}, decrement={}, fx={}'.format(m, method_names[method_i], iteration, decrement, my_f(x)))
    step = backtracking_line_search_newton_method(my_f, my_gradient_f, x, x_nt, alpha, beta)
    x_next = x + step * x_nt
    x = x_next

    fx.append(my_f(x))

    start_time = time.time()
    x_nt, decrement, condition = newton_step_decrement_f(x, A)
    stop_time = time.time()
    elapse_time = stop_time - start_time

    elapse_times.append(elapse_time)
    kkt_conditions.append(condition)

    iteration = iteration + 1
    if iteration > max_iter:
        break

#print('Info: m={}, method={}, iteration={} decrement={}, fx={}, |diff| = {}'.format(m, method_names[method_i], iteration, decrement, my_f(x), np.linalg.norm(x - x_asterisk)))

elapse_time_log[method_i][m_i] = np.average(np.array(elapse_times))
```

```
ax1.semilogy(kkt_conditions, color='{}'.format(colors[method_i]),
    fillstyle='none', marker='{}'.format(markers[method_i][m_i]),
    label='n={},m={}, method={}'.format(n, m, method_names[method_i]))

ax1.set_xlabel('iteration')
ax1.set_ylabel(r'condition number, $\kappa$')
ax1.set_xlim(0, max_iter)
ax1.legend()
ax1.xaxis.set_major_formatter(FormatStrFormatter('%d'))

zeta = 1e-14
ax2.semilogy(np.array(fx) - min(fmin, fx[-1]) + zeta,
    linestyle='dotted', color='{}'.format(colors[method_i]), fillstyle='none',
    marker='{}'.format(markers[method_i][m_i]),
    label='n={},m={}, method={}'.format(n, m, method_names[method_i]))
ax2.set_xlabel('iteration')
ax2.set_ylabel(r'$f(x)-p^*$')
ax2.set_xlim(0, max_iter)
ax2.xaxis.set_major_formatter(FormatStrFormatter('%d'))

ax3.plot(ms, elapse_time_log[method_i], color='{}'.format(colors[method_i]),
    fillstyle='none', marker='o', label=r'n={}, {}'.format(n, method_names[method_i]))
ax3.set_xlabel('m')
ax3.set_ylabel(r'average elapse time (second)')
ax3.legend()

plt.show()
```

```
[20]: if __name__ == "__main__":
    profiling_minimum_length_piecewise_curve_problem(n=200, ms=[5, 50, 100], seed=3)
```

![](img/b015cc96619af130165835e8cb024601_278_0.png)

![](img/b015cc96619af130165835e8cb024601_278_1.png)

![](img/b015cc96619af130165835e8cb024601_278_2.png)

## 第10.4.3节_示例_图10.6_图10.7_图10.8_NL36

2022年5月16日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/16/2022
# version ='1.0'
```

## 1 示例：求解等式约束解析中心问题的三种方法实验

在教材 book-convex-2004 的第10.4.3.2节中，比较了求解等式约束解析中心问题的三种方法，

$$\begin{aligned} \text{minimize} \quad & f(x) = -\sum_{i=1}^{n} \log x_i \\ \text{subject to} \quad & Ax = b \end{aligned}$$

其中 $x \in R^n$ 且 $A \in R^{m \times n}$。其对偶问题为

$$\text{maximize} \quad g(\nu) = -b^T \nu + \sum_{i=1}^{n} \log A^T \nu_i + n$$

第一种方法是带等式约束的牛顿法。

### 1.0.1 带等式约束的牛顿法中用于该问题的牛顿步 $\Delta x_{nt}$

- 给定 $x$ 是可行的，即 $Ax = b$
- 通过求解 $A \text{diag}\{x^2\} A^T w = b$ 得到 $w$
- 得到 $\Delta x_{nt} = -\text{diag}\{x^2\} A^T w + x$

第二种方法是应用于对偶问题的牛顿法：

### 1.0.2 应用于对偶问题的牛顿法中的牛顿步 $\Delta x_{nt}$

- 给定 $\nu$ 是可行的，即 $A^T\nu > 0$
- 令 $y = 1/(A^T\nu)$
- 通过求解 $Adiag(y^2)A^T\Delta\nu_{nt} = -b + Ay$ 得到 $\Delta\nu_{nt}$

第三种方法是不可行初始点牛顿法。

### 1.0.3 应用于该问题的牛顿法中的牛顿步 $\Delta x_{nt}, \Delta\nu_{nt}$

- 给定 $x > 0$ 且 $A^T\nu > 0$
- 通过求解 $Adiag(x^2)A^Tw = 2Ax - b$ 得到 $w$
- 令 $\Delta x_{nt} = x - diag(x^2)A^Tw$, $\Delta\nu_{nt} = w - \nu$

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
```

$f(x) = -\sum_{i=1}^n \log x_i$

$\nabla f(x) = \frac{1}{x}$

$\nabla^2 f(x) = diag(\frac{1}{x^2})$

要求 $x > 0$

```
def my_f(x):
    """
    $f(x)=-\sum_{i=1}^n\log x_i$
    :param x:
    :return:
    """
    return -np.sum(np.log(x))

def my_gradient_f(x):
    """
    $\nabla f(x)=\dfrac{1}{x}$
    :param x:
    :return:
    """
    return -1 / x

def my_hessian_f(x):
    """
    $\nabla^2 f(x)= diag(\dfrac{1}{x^2})$
    :param x:
    :return:
    """
    return np.diag(1 / (np.squeeze(x) ** 2))

def my_f_feasible(x):
    """
    要求 $x\succ 0$
    :param x:
    :return:
    """
    return np.all(x > 0)
```

获取可行模型的参数

更多细节请参考 FlexibleLecture 笔记

```
[17]: def get_feasible_model_parameters(n, m):
    """
    获取可行模型的参数
    更多细节请参考 FlexibleLecture 笔记
    :param n:
    :param m:
    :return:
    """
    A = np.random.rand(m, n)
    nu_asterisk = np.random.rand(m, 1)
    inv_x_asterisk = A.T @ nu_asterisk
    x_asterisk = 1 / inv_x_asterisk
    b = A @ x_asterisk
    return A, b, x_asterisk, nu_asterisk
```

从已知最优解获取一个可行初始点

$x_0 = x^* + x_z$，其中 $Ax_z = 0$，且 $x^* + x_z > 0$

```
[18]: def get_feasible_start_point(A, b, x_asterisk):
    """
    从已知最优解获取一个可行初始点
    $x_0=x_asterisk+x_z$，其中 $Ax_z=0$，且 $x_asterisk+x_z>0$
    :param A:
    :param b:
    :param x_asterisk:
    :return:
    """
    m, n = A.shape
    A_L = A[:, 0: m]
    A_R = A[:, m: n]
    x_r = np.random.uniform(-1, 1, (n-m, 1))
x_l = -1 * np.linalg.inv(A_L) @ (A_R @ x_r)
x_z = np.block([[x_l], [x_r]])
indicator = np.array([np.inf if -x_asterisk[i, 0] / x_z[i, 0] < 0 else -x_asterisk[i, 0] / x_z[i, 0] for i in range(n)])
margin = 0.995
beta = np.min(indicator) * margin
x0 = x_asterisk + x_z * beta

if not np.allclose(A @ x0 - b, 0):
    raise RuntimeError('Ax0 should be feasible')

return x0
```

获取一个对偶可行的 $\nu$，满足 $A\nu > 0$，注意 $A$ 的所有元素都是正的。

```
[19]: def get_dual_feasible_start_point(m):
    """
    获取一个对偶可行的 $\nu$，满足 $A\nu>0$，注意 $A$ 的所有元素都是正的。
    :param m:
    :return:
    """
    scale = 2
    return np.random.rand(m, 1) * scale
```

应用带等式约束的牛顿法求解等式约束解析中心问题

```
[20]: def newton_method_with_equality_constraint(x0, A, b):
    """
    应用带等式约束的牛顿法求解等式约束解析中心问题
    :param x0:
    :param A:
    :param b:
    :return:
    """

    def my_newton_step_decrement(x, A, b):
        """
        通过块消元法计算牛顿步
        :param x:
        :param A:
        :param b:
        :return:
        """
        g = my_gradient_f(x)
        H_inv = np.diag(np.squeeze(x ** 2))
```

## 方法一：使用可行初始点的牛顿法求解等式约束解析中心问题，进行多次迭代

```python
def solve_by_newton_method_with_equality_constraints(ax, n=500, m=100, num_episodes=500, seed=2):
    """
    方法一：使用可行初始点的牛顿法求解等式约束解析中心问题，进行多次迭代
    :param ax:
    :param n:
    :param m:
    :param num_episodes:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    for episode in range(num_episodes):
        #print('Info: episode = {} in solving via newton method with equality constraints'.format(episode))
        A, b, x_asterisk, _ = get_feasible_model_parameters(n, m)
        f_min = my_f(x_asterisk)
        x0 = get_feasible_start_point(A, b, x_asterisk)
        _, _, fx = newton_method_with_equality_constraint(x0, A, b)

        if not np.allclose(f_min, fx[-1]):
            raise RuntimeError('Error: Not correct answer.')
        p = min(f_min, fx[-1])
        zeta = 1e-14
        ax.semilogy(np.array(fx) - p + zeta, marker='+', fillstyle='none',
        linestyle='dashed')

    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.grid()
    ax.set_xlabel(r'迭代次数')
    ax.set_title(r'$f(x)-p^*$')
```

## 将牛顿法应用于无等式约束的对偶问题

```python
def newton_method_applied_to_dual_problem(nu0, A, b):
    """
    将牛顿法应用于无等式约束的对偶问题
    :param nu0:
    :param A:
    :param b:
    :return:
    """
    def my_dual_f(nu, A, b):
        """
        对偶函数，$ f(\nu)=-g(\nu) \leftarrow=-(-b^T\nu+\displaystyle{\sum_{i=1}^{n}\log(A^T\nu)_i+n}) $
        :param nu:
        :param A:
        :param b:
        :return:
        """
        (m, n) = A.shape
        g_nu = -b.T @ nu + np.sum(np.log(A.T @ nu)) + n
        return -g_nu.item()

    def my_gradient_dual_f(nu, A, b):
        """
        对偶函数的梯度，$\nabla f(\nu)=b-Ay$，其中 $y=1/(A^T\nu)$
        :param nu:
        :param A:
        :param b:
        :return:
        """
        y = 1 / (A.T @ nu)
        return b - A @ y

    def my_newton_step_decrement(nu, A, b):
        """
        计算求解对偶问题的牛顿步长
        :param nu:
        :param A:
        :param b:
        :return:
        """
        y = 1 / (A.T @ nu)
        H = A @ np.diag(np.squeeze(y ** 2)) @ A.T
        g = b - A @ y
        nu_nt = -1 * (np.linalg.inv(H) @ g)
        decrement = -1 * g.T @ nu_nt

        return nu_nt, decrement.item()

    def my_dual_f_feasible(nu, A, b):
        """
        要求 $A^T\nu>0$
        :param nu:
        :param A:
        :param b:
        :return:
        """
        return np.all(A.T @ nu > 0)

    def backtracking_line_search(f, df, nu, delta_nu, alpha, beta, args):
        """
        牛顿法的回溯线搜索
        :param f:
        :param df:
        :param nu:
        :param delta_nu:
        :param alpha:
        :param beta:
        :param args:
        :return:
        """
        t = 1
        while (not my_dual_f_feasible(nu + delta_nu * t, *args)) \
            or f(nu + delta_nu * t, *args) > f(nu, *args) + alpha * t * (df(nu, *args).T @ delta_nu).item():
            t = beta * t
        return t

    nu = nu0
    nu_nt, decrement = my_newton_step_decrement(nu, A, b)
    f_nu = [my_dual_f(nu, A, b)]
    iteration = 0
    epsilon = 1e-8
    alpha = 0.1
    beta = 0.5
    args = (A, b)
    while decrement / 2 > epsilon:
        # print('decrement = {}, fx={}'.format(decrement, fx[-1]))
        step = backtracking_line_search(my_dual_f, my_gradient_dual_f, nu, nu_nt, alpha, beta, args)
        nu_next = nu + step * nu_nt
        nu = nu_next
        nu_nt, decrement = my_newton_step_decrement(nu, A, b)

        f_nu.append(my_dual_f(nu, A, b))
        iteration = iteration + 1

    return iteration, nu, f_nu
```

## 方法二：使用可行初始点的牛顿法求解等式约束解析中心问题的对偶问题，进行多次迭代

```python
def solve_by_newton_method_to_dual_problem(ax, n=500, m=100, num_episodes=500, seed=2):
    """
    方法二：使用可行初始点的牛顿法求解等式约束解析中心问题的对偶问题，进行多次迭代
    :param ax:
    :param n:
    :param m:
    :param num_episodes:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    for episode in range(num_episodes):
        #print('Info: episode = {} in solving the dual problem.'.format(episode))
        A, b, x_asterisk, nu_asterisk = get_feasible_model_parameters(n, m)
        f_min = my_f(x_asterisk)
        nu0 = get_dual_feasible_start_point(m)
        _, nu_asterisk, f_nu = newton_method_applied_to_dual_problem(nu0, A, b)

        if not np.allclose(f_min, -f_nu[-1]):
            raise RuntimeError('Not correct answer.')

        fx = -1 * np.array(f_nu)
        p = max(f_min, fx[-1])
        zeta = 1e-14
        ax.semilogy(p - np.array(fx) + zeta, marker='+', fillstyle='none', linestyle='dashed')

    ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax.grid()
    ax.set_xlabel(r'迭代次数')
    ax.set_title(r'$p^*-g(\nu)$')
```

## 非可行初始点牛顿法中的原始-对偶牛顿法

```python
def primal_dual_newton_method(A, b, x0, nu0):
    """
    非可行初始点牛顿法中的原始-对偶牛顿法
    :param A:
    :param b:
    :param x0:
    :param nu0:
    :return:
    """
    def primal_dual_newton_step_opt(x, nu, A, b):
        """
        通过求解非可行初始点牛顿法中的KKT矩阵来计算牛顿步长
        :param x:
        :param nu:
        :param A:
        :param b:
        :return:
        """
        H = my_hessian_f(x)
        g = my_gradient_f(x) + (A.T @ nu)
        h = A @ x - b

        H_inv = np.diag(1 / np.diag(H))
        HiAT = H_inv @ A.T
        c = H_inv @ g
        S = -A @ HiAT
        w = np.linalg.inv(S) @ (A @ c - h)
        v = H_inv @ (-A.T @ w - g)

        primal_step = v
        dual_step = w
        return primal_step, dual_step

    def residual_f(x, nu, A, b):
        """
        $r=\left[\begin{array}{c} r_{dual} \\ r_{pri}\ \end{array} \right]$
        :param x:
        :param nu:
        :param A:
        :param b:
        :return:
        """
        r_dual = my_gradient_f(x) + A.T @ nu
        r_pri = A @ x - b
        return np.block([[r_dual], [r_pri]])

    def residual_dual_primal_norm_f(x, nu, A, b):
        """
        $|r_{pri}|, |r_{dual}|$
        :param x:
        :param nu:
        :param A:
        :param b:
        :return:
        """
        residual = residual_f(x, nu, A, b)
        return np.linalg.norm(residual[0: len(x)]), np.linalg.norm(residual[len(x):])

    def residual_norm_f(x, nu, A, b):
        """
        $|r|=\parallel \left[\begin{array}{c} r_{\text{dual}} \\ r_{\text{pri}}\ \end{array}\right] \parallel _2$
        :param x:
        :param nu:
        :param A:
        :param b:
        :return:
        """
        residual = residual_f(x, nu, A, b)
        return np.linalg.norm(residual)

    def backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args):
        """
        回溯线搜索实现，参见教材中的算法10.2
        :param x:
        :param nu:
        :param d_x:
        :param d_nu:
        :param alpha:
        :param beta:
        :param args:
        :return:
        """
        t = 1
        r = residual_norm_f
        while (not my_f_feasible(x + d_x * t)) \
            or r(x + t * d_x, nu + t * d_nu, *args) > (1 - alpha * t) * r(x, nu, *args):
            t = beta * t
        return t

    alpha = 0.1
    beta = 0.5
    epsilon = 1e-10
    zeta = 1e-10
    x = x0
    nu = nu0
    args = (A, b)
    r_dual_norms = []
```

```
r_prim_norms = []

fx = [my_f(x)]
max_iter = 100
iteration = 0
while True:
    r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
    r_dual_norms.append(r_dual_norm)
    r_prim_norms.append(r_prim_norm)

    d_x, d_nu = primal_dual_newton_step_opt(x, nu, A, b)
    step = backtracking_line_search(x, nu, d_x, d_nu, alpha, beta, args)
    x = x + step * d_x
    nu = nu + step * d_nu

    fx.append(my_f(x))

    if np.linalg.norm(A @ x - b) < zeta and residual_norm_f(x, nu, A, b) <= epsilon:
        break

    iteration += 1
    if iteration >= max_iter:
        break

r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A, b)
r_dual_norms.append(r_dual_norm)
r_prim_norms.append(r_prim_norm)

return fx, r_dual_norms, r_prim_norms
```

方法-3：使用不可行启动牛顿法求解等式约束的解析中心问题，进行多个回合

```
[25]: def solve_by_infeasible_start_newton_method(ax, n=500, m=100, num_episodes=500, seed=2):
    """
    方法-3：使用不可行启动牛顿法求解等式约束的解析中心问题，进行多个回合
    :param ax:
    :param n:
    :param m:
    :param num_episodes:
    :param seed:
    :return:
    """
    np.random.seed(seed)
    for episode in range(num_episodes):
        #print('Info: episode = {} in solving by infeasible start newton method.'.format(episode))
        A, b, x_asterisk, _ = get_feasible_model_parameters(n, m)
        f_min = my_f(x_asterisk)

        x0 = np.ones((n, 1))
        nu0 = np.zeros((m, 1))
        fx, r_dual_norms, r_prim_norms = primal_dual_newton_method(A=A, b=b, x0=x0, nu0=nu0)

        if not np.allclose(f_min, fx[-1]):
            raise RuntimeError('Not correct answer.')

        ax.semilogy(np.array(r_dual_norms) + np.array(r_prim_norms), marker='+', fillstyle='none', linestyle='dashed')

        ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))
        ax.grid()
        ax.set_xlabel(r'iteration')
        ax.set_title(r'$residual$')
```

```
[26]: if __name__ == "__main__":
    plt.figure(figsize=(15, 5))
    ax = plt.subplot(1, 3, 1)
    solve_by_newton_method_with_equality_constraints(ax, n=500, m=100, num_episodes=10, seed=2)

    ax = plt.subplot(1, 3, 2)
    solve_by_newton_method_to_dual_problem(ax, n=500, m=100, num_episodes=10, seed=2)

    ax = plt.subplot(1, 3, 3)
    solve_by_infeasible_start_newton_method(ax, n=500, m=100, num_episodes=10, seed=2)

    plt.show()
```

![](img/b015cc96619af130165835e8cb024601_292_0.png)

![](img/b015cc96619af130165835e8cb024601_292_1.png)

![](img/b015cc96619af130165835e8cb024601_292_2.png)

## 第10.4.3节_示例_最优网络流_1_NL37

2022年5月16日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 2/16/2022
# version ='1.0'
```

## 1 示例：最优网络流的进一步阅读

考虑一个具有 $n$ 条边和 $m$ 个节点的有向图，$x_j$ 是弧 $j$ 上的流量。图的*节点-弧关联矩阵* $A \in R^{m \times n}$ 定义为

$$A_{i,j} = \begin{cases} 1 & \text{弧 } j \text{ 从节点 } i \text{ 流出} \\ -1 & \text{弧 } j \text{ 流入节点 } i \\ 0 & \text{其他情况} \end{cases}$$

弧 $j$ 上流量为 $x_j$ 的成本函数定义为：$\phi_j(x_j) : \mathbf{R} \rightarrow \mathbf{R}$。最优网络问题的一种形式是在满足流量平衡方程 $Ax = b$ 的前提下，选择最佳的流量向量 $x$。

$$\begin{aligned} \text{最小化} \quad & \sum_{i=1}^{n} \phi_i(x_i) \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

这里，如果 $1^T b = 0$（即网络内的总流量守恒），$A$ 可能不是满秩的。在实践中，可能会对 $x$ 施加进一步的界限，即 $\{l \le x \le u\}$。如果成本函数是线性的，$\sum_{i=1}^{n} \phi_i(x_i) = c^T x$，则问题变为最小成本网络流问题：

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b \end{aligned}$$

另一个特例是最大流问题（左），它也等价于最小成本流问题（右）。

```
最大化 $t$
约束条件 $Ax = te$
$l \leq x \leq u$
$e = (1, 0, ..., 0, -1)$

$\Longleftrightarrow$

最小化 $-t$
约束条件 $[A - e] \begin{bmatrix} x \\ t \end{bmatrix} = 0$
$l \leq x \leq u$
$e = (1, 0, ..., 0, -1)$
```

其他特殊例子包括由Ford-Fulkerson算法求解的最小割问题，以及最小成本最大流问题。

值得注意的是，$A$ 是一个**全幺模矩阵**，因为它的所有子式都是 +1、-1 或 0，其中子式是方阵子矩阵的行列式。作为一个全幺模矩阵，可以证明：

## 2 全幺模矩阵的任何非奇异方阵子矩阵的逆矩阵的元素为 +1、-1 或 0。

此外，对于 $\mathbf{R}^n$ 中的多面体 $P = \{x|Ax = b, l \leq x \leq u\}$（其中 $b, l, u$ 是整数向量，$A$ 是全幺模矩阵），其极点的整数性也可以得到保证。

## 3 使用多面体 $\{x|\tilde{A}x \leq \tilde{b}\}$ 上的秩测试，其中 $\tilde{A} = \begin{bmatrix} A \\ I \\ I \end{bmatrix}$，且 $\tilde{b} = \begin{bmatrix} b \\ -l \\ u \end{bmatrix}$，可以证明 $P$ 的所有极点都是整数向量。

当 $A$ 是全幺模矩阵且 $b, l, u$ 是整数时，这种整数性可用于将一些困难的整数线性规划（LP）转化为其松弛形式的一般线性规划。一些例子包括，

-   组合优化 vs. LP 松弛

    最小化 $c^T x$
    约束条件 $Ax = b$
    $l \leq x \leq u, x \in \mathbf{Z}^n$

    $\Longleftrightarrow$

    最小化 $c^T x$
    约束条件 $Ax = b$
    $l \leq x \leq u$

-   最短路径问题 vs. LP 松弛（其最优解是满足 $x_i \in \{0, 1\}$ 的极点）

    最小化 $1^T x$
    约束条件 $Ax = (1, 0, ..., 0, -1)$
    $x \in \{0, 1\}^n$

    vs.

    最小化 $1^T x$
    约束条件 $Ax = (1, 0, ..., 0, -1)$
    $0 \leq x \leq 1$

-   加权二部图匹配问题：(1) 将 $N$ 个人匹配到 $N$ 个任务；(2) 每个人分配一个任务；(3) 每个任务分配一个人；(4) 将人 $i$ 匹配到任务 $j$ 的成本为 $A_{i,j}$。

$$\begin{aligned} \text{最小化} \quad & \sum_{i,j=1}^{N} A_{i,j} X_{i,j} \\ \text{约束条件} \quad & \sum_{i=1}^{N} X_{i,j} = 1, j = 1, ..., N \\ & \sum_{j=1}^{N} X_{i,j} = 1, i = 1, ..., N \\ & X_{i,j} \in \{0, 1\}, i, j = 1, ..., N \end{aligned}$$

其LP松弛为

$$\begin{aligned} \text{最小化} \quad & \sum_{i,j=1}^{N} A_{i,j} X_{i,j} \\ \text{约束条件} \quad & \sum_{i=1}^{N} X_{i,j} = 1, j = 1, ..., N \\ & \sum_{j=1}^{N} X_{i,j} = 1, i = 1, ..., N \\ & 0 \leq X_{i,j} \leq 1, i, j = 1, ..., N \end{aligned}$$

Birkhoff定理证明，$X$ 是 $\mathbf{R}^{N \times N}$ 中的双随机矩阵，并且多面体 $\hat{P} = \{X | \hat{A}X = \mathbf{1}_{2N}\}$ 的极点的元素属于 $\{0, 1\}$（实际上最优解是置换矩阵）。因此，LP松弛的最优解也是加权二部图匹配问题的解。这里，

$$\hat{A} = \left[ \begin{array}{c} \text{diag}_N(\mathbf{1}_N^T, ..., \mathbf{1}_N^T) \\ I_N \odot \mathbf{1}_N^T \end{array} \right]$$

是一个全幺模矩阵。注意，虽然 $\hat{A}$ 不是满秩的；但是，通过移除其任意一行得到的简化形式是满秩的，秩等于 $2N - 1$。

在这个示例中，使用 `scipy.optimize.linprog` 以LP松弛形式求解了 $N = 20$ 和 $N = 30$ 的加权二部图匹配问题。在实验中，$A_{i,j}$ 在 $\mathbf{U}(0, 1)$ 中随机生成。

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.optimize import linprog
```

加权二部图匹配问题是

$$\begin{aligned} \text{最小化} \quad & \sum_{i,j=1}^{N} A_{i,j} X_{i,j} \\ \text{约束条件} \quad & \sum_{i=1}^{N} X_{i,j} = 1, j = 1, ..., N \\ & \sum_{j=1}^{N} X_{i,j} = 1, i = 1, ..., N \\ & X_{i,j} \in \{0, 1\}, i, j = 1, ..., N \end{aligned}$$

其松弛形式通过改变$X_{i,j} \in \{0, 1\}, i, j = 1, ..., N$

变为

$0 \leq X_{i,j} \leq 1, i, j = 1, ..., N$

经过这样的松弛后，它就变成了一个线性规划问题，并可以重写为如下的一般最小化问题

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b \\ & 0 \leq x \leq 1 \end{aligned}$$

这个松弛问题可以直接通过 `scipy.optimize.linprog` 求解。

```python
def solve_weighted_bipartite_matching_problem_by_its_LP_relaxation(N, ax0, ax1, seed):
    """
    加权二部图匹配问题是
        最小化 $\sum_{i,j=1}^N A_{i,j}X_{i,j}$
        约束条件 $\sum_{i=1}^N X_{i,j}=1, j=1,...,N$
                 $\sum_{j=1}^N X_{i,j}=1, i=1,...,N$
                 $X_{i,j} \in \{0, 1\}, i,j=1,...,N$

    其松弛形式通过将 $X_{i,j} \in \{0, 1\}, i,j=1,...,N$
    变为 $0 \leq X_{i,j} \leq 1, i,j=1,...,N$ 而获得。
    经过这样的松弛后，它就变成了一个线性规划问题，并可以重写为如下的一般最小化问题
        最小化 $c^T x$
        约束条件 $Ax=b$
                  $0 \leq x \leq 1$
    这个松弛问题可以直接通过 scipy.optimize.linprog 求解。
    :param N:
    :param ax:
    :param seed:
    :return:
    """
    N2 = N * N
    np.random.seed(2)

    C = np.random.rand(N, N)
    C_v = np.reshape(C, (-1, 1))
    c = np.squeeze(C_v)
    I_N = np.identity(N)
    A1 = np.tile(I_N, N)
    A2 = np.repeat(I_N, N, axis=1)
    A1A2 = np.block([[A1], [A2]])
    A = A1A2[0:-1, :]
    if np.linalg.matrix_rank(A) != 2 * N - 1:
        raise RuntimeError('rank(A) != 2N-1?')

    b = np.ones((2 * N - 1, 1))

    Aeq = A
    beq = np.squeeze(b)
    bound = (0, 1)
    bounds = [bound for _ in range(N2)]
    res = linprog(c, A_ub=None, b_ub=None, A_eq=Aeq, b_eq=beq, bounds=bounds)

    Z = np.reshape(res.x, (N, N))
    ax0.pcolor(Z, edgecolors='k', cmap='RdPu')
    ax0.set_xlabel(r'$X_{:,j}$')
    ax0.set_ylabel(r'$X_{i,:}$')
    ax0.set_title(r'当 N={} 时的最优 $X^*$'.format(N))
    ax0.xaxis.set_major_formatter(FormatStrFormatter('%d'))
    ax0.yaxis.set_major_formatter(FormatStrFormatter('%d'))

    ax1.plot(res.x, marker='+', linestyle='none')
    ax1.set_xlabel('flatten(X)')
    ax1.grid()
```

```python
if __name__ == "__main__":

    Ns = [20, 30]
    plt.figure(figsize=(8, 8))
    for N_i, N in enumerate(Ns):

        ax0 = plt.subplot(2, 2, N_i * 2 + 1)
        ax1 = plt.subplot(2, 2, N_i * 2 + 2)
        solve_weighted_bipartite_matching_problem_by_its_LP_relaxation(N=N,
            ax0=ax0, ax1=ax1, seed=1)

    plt.tight_layout()
    plt.show()
```

![](img/b015cc96619af130165835e8cb024601_298_0.png)

![](img/b015cc96619af130165835e8cb024601_298_1.png)

![](img/b015cc96619af130165835e8cb024601_298_2.png)

![](img/b015cc96619af130165835e8cb024601_298_3.png)

## 第10.4.3节_示例_解析中心_LMI_NL38

2022年5月16日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 3/6/2022
# version ='1.0'
```

## 1 示例：求解线性矩阵等式的解析中心

考虑以下在线性矩阵等式约束下求解解析中心的问题。

$$\begin{aligned}
\text{最小化} \quad & f(X) = -\log \det X \\
\text{约束条件} \quad & \text{tr}(A_i X) = b_i, i = 1, ..., p
\end{aligned}$$
(1)

其中 $X \in \textbf{dom} f = S_{++}^n$, $A_i \in S^n$, $b_i \in R$。

[book-convex-2004] 第10.4节讨论了两种高效的方法。第一种方法是求解对偶问题，

$$\text{最大化} \quad g(\nu) = -b^T \nu + \log \det \left( \sum_{i=1}^p \nu_i A_i \right) + n$$
(2)

其中定义域为 $\textbf{dom} g = \{\nu | \sum_{i=1}^p \nu_i A_i \succ 0\}$。$g$ 的梯度和海森矩阵如下（证明见附录）

$$\begin{aligned}
\nabla g(\nu)_i &= \text{tr}(A^{-1} A_i) - b_i, \quad i = 1, ..., p \\
\nabla^2 g(\nu)_{i,j} &= -\text{tr}(A^{-1} A_i A^{-1} A_j), \quad i, j = 1, ..., p
\end{aligned}$$
(3)

其中 $A = \left( \sum_{i=1}^p \nu_i A_i \right)$。

求解对偶问题的牛顿法如下：

### 1.0.1 求解对偶问题的牛顿法

给定一个起始点 $\nu \in \mathbf{dom}g$，容差 $\epsilon > 0$

重复：

- 1. 计算牛顿步长和衰减量

$$\Delta\nu_{nt} \leftarrow -[\nabla^2 g(\nu)]^{-1}[\nabla g(\nu)] \quad \lambda^2 \leftarrow [\nabla g(\nu)]^T[\nabla^2 g(\nu)]^{-1}[\nabla g(\nu)]$$

- 2. 如果 $\lambda^2/2 \leq \epsilon$，则停止

- 3. 通过回溯线搜索选择步长 $t$，同时确保 $\nu + t\Delta\nu_{nt} \in \mathbf{dom}g$

- 4. 更新 $\nu \leftarrow \nu + t\Delta\nu_{nt}$

另一种方法是通过在可行点 $X$ 处从 KKT 系统推导牛顿步长 $\Delta X_n$ 来求解原始问题。原始问题的 KKT 系统首先用 $X^{-1}$ 的一阶近似来近似，即

$$-(X + \Delta X_{nt})^{-1} + \sum_{i=1}^m w_i A_i = 0 \quad tr(A_i(X + \Delta X_{nt})) = b_i, i = 1, ..., p$$
$$(X + \Delta X_{nt})^{-1} \approx X^{-1} - X^{-1}\Delta X_{nt}X^{-1} \quad tr(A_iX) = b_i, i = 1, ..., p$$

通过使用块消元法，可以解出 $w, \Delta X_{nt}$ 和衰减量：

$$\sum_{j=1}^p w_j tr(A_i X A_j X) = tr(A_i X) \quad i = 1, ..., p$$
$$\Delta X_{nt} = X - \sum_{j=1}^p w_j X A_j X$$
$$\lambda^2 = tr(\Delta X_{nt} X^{-1} \Delta X_{nt} X^{-1})$$

求解原始问题的牛顿法在算法中列出。

### 1.0.2 求解原始问题的牛顿法

给定一个起始可行点 $X$，容差 $\epsilon > 0$

重复

- 1. 根据方程 [??] 计算牛顿步长 $\Delta X_{nt}$ 和衰减量 $\lambda^2$

- 2. 如果 $\lambda^2/2 \leq \epsilon$，则停止

- 3. 通过回溯线搜索选择步长 $t$，同时确保 $X + t\Delta X_{nt} \in \mathbf{dom}f$

- 4. 更新 $X \leftarrow X + t\Delta X_{nt}$

一个挑战是找到一个满足等式约束 $tr(A_i X_0) = b_i, i = 1, ..., p$ 的起始可行点 $X_0$。这需要在 $X_0$ 的 $n(n+1)/2$ 个变量中寻找一个满足 $p$ 个线性方程的解 $X_0$，同时保持 $X_0$ 是正定的。一种启发式方法是首先随机生成 $X_0 \succ 0$，然后调整 $X_0$ 的对角元素以满足 $tr(A_i X_0) = b_i, i = 1, ..., p$；在对 $X_0$ 进行这样的调整后，将再次检查其正定性，如果 $X_0$ 不是正定的，则再次随机重新生成 $X_0$ 并重复该过程。

在这个示例中，模拟了 $n = 6$ 和 $p = 6$ 的一些实验。参数 $A_i, b_i, i = 1, ..., p$ 被生成以满足以下 KKT 条件：

$$-X^{*-1} + \sum_{i=1}^p \nu_i^* A_i = 0 \quad \text{tr}(A_i X^*) = b_i, i = 1, ..., p$$

### 1.0.3 生成可行参数 $A_i, b_i, i = 1, ..., p$ 的步骤

重复

- 1. 生成每个 $A_i \leftarrow U_i^T D_i U_i, i = 1, ..., p$，其中 $U_i$ 是由 `scipy.stats.ortho_group.rvs` 函数生成的随机正交矩阵，$D_i$ 是一个对角矩阵，其元素来自 $\mathbf{U}(0, 1)^n$

- 2. 随机生成 $\nu \in \mathbf{U}(-1, 1)^p$ 并计算 $X^{-1} \leftarrow \sum_{i=1}^p \nu_i A_i$

- 3. 如果 $X^{-1}$ 是一个正定矩阵，则返回 $X$ 并停止

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import FormatStrFormatter
from scipy.stats import ortho_group
```

```python
class Analytic_Center_LMI:

    def get_feasible_pA_b(self, n, p):
        """
        生成可行的模型参数，$A_i, b_i, i=1,2,...,p$
        参考灵活讲义
        :param n:
        :param p:
        :return:
        """
        pA = np.zeros((p, n, n))  # pA 指向一个 A 的数组
        n_drial = 0
        while True:
            for i in range(p):
                R = ortho_group.rvs(n)
                D = np.random.uniform(0, 1, (n,))
                pA[i] = R @ np.diag(D) @ R.T
                if not np.linalg.matrix_rank(pA[i]) == n:
                    raise RuntimeError('Ai 应该是对称的')

            nu_asterisk = np.random.uniform(-1, 1, (p, 1))
            X_asterisk_inv = np.zeros((n, n))
            for i in range(p):
```

X_asterisk_inv = X_asterisk_inv + nu_asterisk[i, 0] * pA[i]
if np.all(np.linalg.eigvals(X_asterisk_inv) > 0):
    print('信息：找到了可行的 Xp')
    X_asterisk = np.linalg.inv(X_asterisk_inv)
    b = np.zeros((p, 1))
    for i in range(p):
        b[i, 0] = np.trace(pA[i] @ X_asterisk)

    A_asterisk = np.zeros((n, n))
    for i in range(p):
        A_asterisk = A_asterisk + nu_asterisk[i, 0] * pA[i]
    if not np.allclose(-np.linalg.inv(X_asterisk) + A_asterisk, 0):
        raise RuntimeError('对偶问题的 KKT 条件不满足')
    if not np.all(np.linalg.eigvals(A_asterisk) > 0):
        raise RuntimeError('A 应为正定矩阵')
    for i in range(p):
        if not np.allclose(np.trace(pA[i] @ X_asterisk), b[i, 0]):
            raise RuntimeError('原始问题的 KKT 条件不满足')

    return pA, b, X_asterisk, nu_asterisk
else:
    print('信息：在构造 A, b 时尝试的次数为 {}'.format(n_drial))
    n_drial = n_drial + 1

class Analytic_Center_LMI_Alg1(Analytic_Center_LMI):

    def get_feasible_nu0(self, n, p, pA):
        """
        搜索一个可行的 $\nu_0$ 以满足

        $$
        \sum_{i=1}^p \nu_i A_i \succ 0
        $$

        :param n:
        :param p:
        :param pA:
        :return:
        """
        n_dial = 0
        while True:
            nu0 = np.random.uniform(-1, 1, (p, 1))
            A = np.zeros((n, n))
            for i in range(p):
                A = A + nu0[i, 0] * pA[i]
            if np.all(np.linalg.eigvals(A) > 0):
                print('信息：找到了可行的 nu0')
                # print('A 的特征值为 ={}'.format(np.linalg.eigvals(A)))
                return nu0
            else:
                print('信息：在搜索起始点 nu0 时尝试的次数为 {}'.format(n_dial))
                n_dial = n_dial + 1

    def my_dual_f(self, nu, pA, b, A, pA_A):
        """
        需要最小化的对偶函数为
        $$
        b^T\nu - \log\text{det}\left(\displaystyle{\sum_{i=1}^p \nu_iA_i}\right) + n
        $$
        :param nu:
        :param pA:
        :param b:
        :param A:
        :param pA_A:
        :return:
        """
        n = pA.shape[1]
        return (b.T @ nu).item() - np.log(np.linalg.det(A)) - n

    def my_feasible_dual_f(self, nu, pA, b, A, pA_A):
        """
        定义域为 $\textbf{dom}g=\{\nu|A=\displaystyle{\sum_{i=1}^p \nu_iA_i \succ 0} \}$
        :param nu:
        :param pA:
        :param b:
        :param A:
        :param pA_A:
        :return:
        """
        return np.all(np.linalg.eigvals(A) > 0)

    def my_dual_gradient_f(self, nu, pA, b, A, pA_A):
        """
        $$
        \nabla g(\nu)_i = \text{tr}(A^{-1}A_i)-b_i , i=1,...,p
        $$
        :param nu:
        :param pA:
        :param b:
        :param A:
        :param pA_A: $A^{-1}A_i, i=1,2,...p$
        :return:
        """
        p = pA.shape[0]
        g = np.zeros((p, 1))
        for i in range(p):
            g[i] = b[i] - np.trace(pA_A[i])
        return g

    def my_dual_hessian_f(self, nu, pA, b, A, pA_A):
        """
        $$
        \nabla^2 g(\nu)_{i,j} = -\text{tr}(A^{-1}A_iA^{-1}A_j), i,j=1,...,p
        $$
        :param nu:
        :param pA:
        :param b:
        :param A:
        :param pA_A:
        :return:
        """
        p = pA.shape[0]
        n = pA.shape[1]
        h = np.zeros((n, n))
        for i in range(n):
            for j in range(n):
                h[i, j] = np.trace(pA_A[i] @ pA_A[j])
        return h

    def my_newton_step_decrement(self, nu, args):
        """
        计算牛顿步长和衰减量
        $$
        \begin{array}{rcl}
            \Delta\nu_{nt} \leftarrow -[\nabla^2 g(\nu)]^{-1} [\nabla g(\nu)] & & \lambda^2\leftarrow [\nabla g(\nu)]^T[\nabla^2 g(\nu)]^{-1}[\nabla g(\nu)] \n    \end{array}
        $$
        :param nu:
        :param args:
        :return:
        """
        gradient = self.my_dual_gradient_f(nu, *args)
        hessian = self.my_dual_hessian_f(nu, *args)
        hessian_inv = np.linalg.inv(hessian)
        nu_nt = -1 * hessian_inv @ gradient
        decrement = -1 * gradient.T @ nu_nt
        return nu_nt, decrement.item()

    def backtracking_line_search(self, f, df, nu, delta_nu, alpha, beta, args):
        """
        回溯线搜索方法的实现
        :param f:
        :param df:
        :param nu:
        :param delta_nu:
        :param alpha:
        :param beta:
        :param args:
        :return:
        """
        (pA, b, A, pA_A) = args

        p = pA.shape[0]
        n = pA.shape[1]
        t = 1
        next_nu = nu + t * delta_nu
        next_A = np.zeros((n, n))

        for i in range(p):
            next_A = next_A + next_nu[i, 0] * pA[i]
        while (not self.my_feasible_dual_f(next_nu, pA, b, next_A, None)) \n                or f(next_nu, pA, b, next_A, None) > f(nu, *args) + alpha * t * \n                ((df(nu, *args).T @ delta_nu).item()):
            t = beta * t
            next_nu = nu + t * delta_nu
            next_A = np.zeros((n, n))
            for i in range(p):
                next_A = next_A + next_nu[i, 0] * pA[i]
        return t

    def plot_convergence_graph(self, n, p, seed, max_iteration=100):
        """
        绘制收敛图，$\lambda^2$ 与迭代次数的关系，以及 \n        $g(\nu)-g(\nu^*)$ 与迭代次数的关系
        :return:
        """
        alpha = 0.01
        beta = 0.5
        epsilon = 1e-12
        np.random.seed(seed)
        pA, b, X_asterisk, nu_asterisk = self.get_feasible_pA_b(n, p)

        A_asterisk = np.zeros((n, n))
        for i in range(p):
            A_asterisk = A_asterisk + nu_asterisk[i, 0] * pA[i]
        g_nu_asterisk = self.my_dual_f(nu_asterisk, pA, b, A_asterisk, None)

        nu0 = self.get_feasible_nu0(n, p, pA)
        A0 = np.zeros((n, n))
        for i in range(p):
            A0 = A0 + nu0[i, 0] * pA[i]

        A0_inv = np.linalg.inv(A0)
        pA_A0 = np.zeros((p, n, n))  # pA_A = $A^{-1}A_i, i=1,2,...p$
        for i in range(p):
            pA_A0[i] = A0_inv @ pA[i]

        args = (pA, b, A0, pA_A0)
        nu_nt, decrement = self.my_newton_step_decrement(nu0, args)
        iteration = 0
        nu = nu0

        decrements = [decrement]
        g_nu = [self.my_dual_f(nu0, pA, b, A0, None)]

        while decrement / 2 > epsilon:
            print(r'信息：迭代次数 = {}, 衰减量 = {}'.format(iteration, decrement))
            t = self.backtracking_line_search(self.my_dual_f, self.my_dual_gradient_f, nu, nu_nt, alpha, beta, args)
            nu_next = nu + t * nu_nt
            nu = nu_next

            A = np.zeros((n, n))
            for i in range(p):
                A = A + nu[i, 0] * pA[i]
            A_inv = np.linalg.inv(A)
            pA_A = np.zeros((p, n, n))  # pA_A[i]=A^{-1}A_i, i=1,...,p
            for i in range(p):
                pA_A[i] = A_inv @ pA[i]

            args = (pA, b, A, pA_A)
            g_nu.append(self.my_dual_f(nu, *args))

            nu_nt, decrement = self.my_newton_step_decrement(nu, args)
            decrements.append(decrement)
            iteration = iteration + 1

            if iteration > max_iteration:
                print('警告：算法未收敛，停止')
                break

        ax = plt.subplot(1, 2, 1)
        ax.semilogy(decrements, marker='+', label=r'$\lambda^2$')
        ax.grid()
        ax.legend()
        ax.set_xlabel('迭代次数')
        ax.set_title('算法 1 中的衰减量')
        ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))

        ax = plt.subplot(1, 2, 2)
        ax.semilogy(np.abs(np.array(g_nu) - g_nu_asterisk), marker='x', label=r'$g(\nu)-g(\nu^*)$')
        ax.grid()
        ax.legend()
        ax.set_xlabel('迭代次数')
        ax.set_title(r'算法 1 中的 $g(\nu)-g(\nu^*)$')
        ax.xaxis.set_major_formatter(FormatStrFormatter('%d'))

        plt.show()

if __name__ == "__main__":
    alg1 = Analytic_Center_LMI_Alg1()
    alg1.plot_convergence_graph(n=6, p=6, seed=1)

信息：在构造 A, b 时尝试的次数为 0
信息：在构造 A, b 时尝试的次数为 1
信息：找到了可行的 Xp
信息：在搜索起始点 nu0 时尝试的次数为 0
信息：在搜索起始点 nu0 时尝试的次数为 1
信息：找到了可行的 nu0
信息：迭代次数 = 0, 衰减量 = 2.8801623610870917
信息：迭代次数 = 1, 衰减量 = 0.619704687589588
信息：迭代次数 = 2, 衰减量 = 0.11200956715227432
信息：迭代次数 = 3, 衰减量 = 0.004487516350173047
信息：迭代次数 = 4, 衰减量 = 8.689799676657469e-06
信息：迭代次数 = 5, 衰减量 = 4.022406022943372e-11

![](img/b015cc96619af130165835e8cb024601_308_0.png)

![](img/b015cc96619af130165835e8cb024601_308_1.png)

## 第10.4.3节_最优控制_NL39_NL40

2022年5月16日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 3/6/2022
# version ='1.0'
```

## 1 示例：从牛顿法到求解线性二次调节器（LQR）的 Riccati 递推

考虑时变最优控制问题，

最小化 $f(x) = \sum_{t=1}^{N} \phi_t(z_t) + \sum_{t=0}^{N-1} \psi_t(u_t)$ (1)
约束条件为 $z(t+1) = A_t z_t + B_t u_t$ $t = 0, 1, ..., N-1$

其中，

- 总的优化变量 $x$ 定义为
  $x = [u_0^T, z_1^T, u_1^T, z_1^T, ..., u_{N-1}^T, z_N^T]^T \in \mathbf{R}^{N(k+l)}$
- $z_t \in \mathbf{R}^k$ 是时刻 $t$ 的系统状态
- $u_t \in \mathbf{R}^l$ 是时刻 $t$ 的输入
- $\phi_t : \mathbf{R}^k \rightarrow \mathbf{R}$ 是状态代价函数
- $\psi_t : \mathbf{R}^l \rightarrow \mathbf{R}$ 是输入代价函数
- $N$ 是离散时间有限时域
- $z_0$ 是给定的初始系统状态

如 [book-convex-2004] 中所讨论的，该最优问题可以通过不可行起始牛顿法求解，其中从先前位置 $x^-$ 出发的牛顿步 $\Delta x$ 由 KKT 系统方程计算得出$$\begin{bmatrix} H(x^-) & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ w \end{bmatrix} = - \begin{bmatrix} \nabla f(x^-) \\ Ax^- - b \end{bmatrix}$$ (2)

其中

$$H(x^-) = \nabla^2 f(x^-) = \text{diag}(R_0, Q_1, R_1, Q_2, ..., R_{N-1}, Q_N)$$

$$Q_t = \nabla^2 \phi_t(z_t^-) \quad t = 1, 2, ..., N, \quad R_t = \nabla^2 \psi_t(u_t^-) \quad t = 0, 1, ..., N-1$$

$$A = \begin{bmatrix} -B_0 & I & 0 & 0 & 0 & \cdots & 0 & 0 & 0 \\ 0 & -A_1 & -B_1 & I & 0 & \cdots & 0 & 0 & 0 \\ 0 & 0 & 0 & -A_2 & -B_2 & \cdots & 0 & 0 & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\ 0 & 0 & 0 & 0 & 0 & \cdots & I & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & \cdots & -A_{N-1} & -B_{N-1} & I \end{bmatrix}, b = \begin{bmatrix} A_0 z_0 \\ 0 \\ 0 \\ \vdots \\ 0 \\ 0 \end{bmatrix}$$

通过利用分块消元法探索 $H(x^-)$ 和 $A$ 的特殊分块结构，牛顿步的计算量可以控制在 $k^3N$ 次浮点运算量级，该计算量随时间范围 $N$ 线性增长。

在 $\phi_t$ 和 $\psi_t$ 为二次函数的特殊情况下，即

$$\phi_t(z_t) = z_t^T Q_t z_t \quad t = 1, ..., N; \quad \psi_t(u_t) = u_t^T R_t u_t \quad t = 0, 1, ..., N-1$$ (3)

这就是离散时间有限时域的线性二次调节器（LQR）。通常，LQR 可以通过由动态规划（DP）原理推导出的 Riccati 递归（[?]）来求解。本文将展示，Riccati 递归也可以通过求解不可行牛顿法中的 KKT 系统来推导。

由于 $\phi_t$ 和 $\psi_t$ 是二次函数，一阶近似变成了精确等式，

$$\nabla f(x^- + \Delta x) = \nabla f(x^-) + \nabla^2 f(x^-) \Delta x$$

因此，无论起始点 $x^-$ 是什么，一旦计算出 $\Delta x$，$x^- + \Delta x$ 就是精确的最优解。特别地，令 $x^- = \mathbf{0}$，则

$$\nabla f(x^-) = 0 \quad Ax^- = 0 \quad H(x^-) = H = \text{diag}(R_0, Q_1, R_1, Q_2, ..., R_{N-1}, Q_N)$$

KKT 解可以简化为

$$\begin{bmatrix} H & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} x \\ w \end{bmatrix} = - \begin{bmatrix} 0 \\ -b \end{bmatrix}$$ (4)

其中，为了方便阅读，$\Delta x$ 被替换为 $x$。求解该方程后，$x$ 将是 LQR 的精确最优解，并且应该与牛顿法（即 $x^- + \Delta x$）得到的结果相同。

$$Hx + A^Tw = 0 \Rightarrow \begin{cases} R_t u_t = B_t^T w_t & t = 0, 1, ..., N-1 \\ Q_t z_t = -(w_{t-1} - A_t^T w_t) & t = 1, 2, ..., N-1 \\ Q_N z_N = -w_{N-1} \end{cases}$$ (5)

$$Ax = b \Rightarrow \begin{cases} z_{t+1} = A_t z_t + B_t u_t & t = 0, 1, ..., N-1 \end{cases}$$ (6)

假设对于某个 $t \leq N-1$，$w_t = P_t z_{t+1}$ 成立，其中 $P_t \in \mathbf{S}^k$。当 $t = N-1$ 时，这是有保证的，因为根据最后一个方程，选择 $P_{N-1} = -Q_N$，则有 $w_{N-1} = P_{N-1} z_N$。将 $z_{t+1} = A_t z_t + B_t u_t$ 代入 $w_t = P_t z_{t+1}$，得到

$$w_t = P_t(A_t z_t + B_t u_t)$$

进一步根据第一个方程代入 $u_t = R_t^{-1} B_t^T w_t$，并经过一些计算，得到

$$w_t = [I - P_t B_t R_t^{-1} B_t^T]^{-1} P_t A_t z_t$$ (7)

然后将 $w_t$ 代入第二个方程，并经过一些推导，得到

$$w_{t-1} = P_{t-1} z_t \quad \text{其中} \quad P_{t-1} = -Q_t + A_t^T [I - P_t B_t R_t^{-1} B_t^T]^{-1} P_t A_t \quad t = 1, ..., N$$ (8)

计算 $P_{t-1}$ 需要两次矩阵求逆，但通过使用以下矩阵恒等式可以进一步减少，代入 $Z \leftarrow R_t, Y \leftarrow B_t^T, X \leftarrow -P_t B_t$：
$$(I + XZ^{-1}Y)^{-1} = I - X(Z + YX)^{-1}Y$$

这导致

$$\begin{aligned} P_{t-1} &= -Q_t + A_t^T [I + P_t B_t (R_t - B_t^T P_t B_t)^{-1} B_t^T] P_t A_t \\ w_{t-1} &= P_{t-1} z_t \quad ,\text{其中 } t = 1, 2, ..., N \end{aligned}$$ (9)

容易验证，如果 $P_t \in \mathbf{S}^k$，则 $P_{t-1} \in \mathbf{S}^k$。

将 $w_t$ 代入第一个方程，得到

$$u_t = R_t^{-1} B_t^T w_t = R_t^{-1} B_t^T [I - P_t B_t R_t^{-1} B_t^T]^{-1} P_t A_t z_t$$

从 $z_t$ 计算 $u_t$ 需要三次矩阵求逆，然而，通过使用以下矩阵恒等式并代入 $Y \leftarrow B_t^T, X \leftarrow P_t B_t R_t^{-1}$，可以将此次数减少到一次。
$$Y(I - XY)^{-1} = (I - YX)^{-1}Y$$

这导致

$$u_t = K_t z_t \quad \text{其中} \quad K_t = [R_t - B_t^T P_t B_t]^{-1} B_t^T P_t A_t \quad t = 0, 1, ..., N-1$$ (10)

总之，通过求解 KKT 系统得到的 LQR 解与以下 Riccati 递归算法相同：

## 2 通过求解 Riccati 递归算法得到的 LQR 解

1.  设置 $P_N \leftarrow -Q_N$
2.  对于 $t = N - 1, N - 2, ..., 1$，
    $$P_{t-1} \leftarrow -Q_t + A_t^T \left[ I + P_t B_t \left( R_t - B_t^T P_t B_t \right)^{-1} B_t^T \right] P_t A_t$$
3.  对于 $t = 0, 1, ..., N - 1$，
    $$K_t \leftarrow \left[ R_t - B_t^T P_t B_t \right]^{-1} B_t^T P_t A_t$$
4.  对于 $t = 0, 1, ..., N - 1$，
    $$u_t \leftarrow K_t z_t$$
    $$z_{t+1} \leftarrow A_t z_t + B_t u_t$$

模拟了一个实验，将结果与直接使用矩阵求逆求解 KKT 系统得到的结果进行比较。在实验中，对于所有 $t$，模型参数为

$$A_t = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \quad B_t = \begin{bmatrix} 0 \\ 1 \end{bmatrix} \quad Q_t = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} \quad R_t = \rho I$$

```python
import numpy as np
from scipy.linalg import block_diag
import matplotlib.pyplot as plt
```

为灵活讲义中描述的特定问题生成参数

```python
def get_problem_parameters(N, k, l, pho):
    """
    为灵活讲义中描述的特定问题生成参数
    :param N:
    :param k:
    :param l:
    :param pho:
    :return:
    """
    if k != 2 or l != 1:
        raise RuntimeError('仅支持 k=2, l=1')
    if l > k:
        raise RuntimeError('k 应大于或等于 l')

    A = np.zeros((N, k, k))
    for i in range(N):
        A[i] = np.array([[1, 1], [0, 1]])

    B = np.zeros((N, k, 1))
    for i in range(N):
        B[i] = np.array([[0], [1]])

    R = np.zeros((N, 1, 1))
    for i in range(N):
        R[i] = pho * np.identity(1)

    Q = np.zeros((N+1, k, k))
    for i in range(1, N+1):
        Q[i] = np.array([[1, 0], [0, 0]])

    z0 = np.array([[1], [0]])

    return A, B, Q, R, z0
```

通过 Riccati 递归求解 LQR 问题，即

$$P_{t-1} = -Q_t + A_t^T \left[I + P_t B_t (R_t - B_t^T P_t B_t)^{-1} B_t^T \right] P_t A_t$$
$$w_{t-1} = P_{t-1} z_t \text{, 其中 } t = 1, 2, ..., N$$
$$u_t = K_t z_t \text{ 其中 } K_t = [R_t - B_t^T P_t B_t]^{-1} B_t^T P_t A_t \quad t = 0, 1, ..., N-1$$

```python
def riccati_recursion(A, B, Q, R, z0):
    """
    通过 Riccati 递归求解 LQR 问题，即
    $$
    \begin{array}{rcl}
    P_{t-1} & = & -Q_t + A_t^T \left[I + P_t B_t (R_t - B_t^T P_t B_t)^{-1} B_t^T \right] P_t A_t \\
    w_{t-1} & = & P_{t-1} z_t \text{, 其中 } t = 1, 2, ..., N \\
    \end{array}

    \begin{array}{rclcl}
    u_t = K_t z_t & \text{其中} & K_t = [R_t - B_t^T P_t B_t]^{-1} B_t^T P_t A_t & & t = 0, 1, ..., N-1 \\
    \end{array}
    $$
    :param A:
    :param B:
    :param Q:
    :param R:
    :param z0:
    :return:
    """
    N = Q.shape[0]-1
    k = Q.shape[1]
    l = R.shape[1]

    Ik = np.identity(k)
    P = np.zeros((N, k, k))
    P[N-1] = -Q[N]

    for t in list(reversed(range(1, N))):
        P[t-1] = -Q[t] + A[t].T @ (Ik + P[t] @ B[t] @ np.linalg.inv(R[t]-B[t].T @ P[t] @ B[t])) @ B[t].T @ P[t] @ A[t]

    K = np.zeros((N, l, k))
    for t in range(N):
        K[t] = np.linalg.inv(R[t] - B[t].T @ P[t] @ B[t]) @ B[t].T @ P[t] @ A[t]

    z = np.zeros((N+1, k, 1))
    z[0] = z0
    u = np.zeros((N, l, 1))
    for t in range(N):
        u[t] = K[t] @ z[t]
        z[t+1] = A[t] @ z[t] + B[t] @ u[t]

    return u, z
```

通过求解 KKT 系统获得 LQR 解

更多细节请参考灵活讲义

```python
def newton_method(A, B, Q, R, z0):
    """
    通过求解 KKT 系统获得 LQR 解
    更多细节请参考灵活讲义
    :param A:
    :param B:
    :param Q:
    :param R:
    :param z0:
    :return:
    """
    N = Q.shape[0] - 1
    k = Q.shape[1]
    l = R.shape[1]
    blocks = []
    for t in range(N):
        blocks.append(R[t])
        blocks.append(Q[t+1])

    H = blocks[0]
    for i in range(1, len(blocks)):
```

## 第11.2.2节_示例11.1_图11.2_NL30

2022年5月17日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/9/2022
# version ='1.0'
```

## 0.1 演示：线性规划不等式形式中的中心路径

在教材《凸优化》（book-convex-2004）的第11.2节中，给出了示例11.1，用以阐释不等式形式线性规划问题中中心性条件的几何解释：

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax \preceq b \end{aligned}$$

相应地，对数障碍函数定义为：

$$\phi(x) = -\sum_{i=1}^m \log(b_i - a_i^T x)$$

因此，引入障碍函数后，最小化问题变为一个无约束问题：

$$\text{最小化} \quad tc^T x + \phi(x) \tag{1}$$

中心性条件为：

$$tc + \nabla \phi(x) = 0 \tag{2}$$

或者，以更紧凑的形式表示：

$$tc + A^T d = 0 \tag{3}$$

因为 $\nabla \phi(x) = A^T d$，其中 $d \in R^m$ 由 $d = \left( \frac{1}{b - Ax} \right)$ 给出。

中心路径 $x^*(t)$ 是对于任意 $t > 0$，方程 (1) 的一系列解。
在实验中，可视化了不同 $c$ 选择下的中心路径。附上实验结果：(1) $c = [1, 1]$，(2) $c = [-1, -1]$，(3) $c = a_i$

```python
import warnings
import numpy as np
import matplotlib.pyplot as plt
import math
```

计算由 $\phi(x) = -\sum_{i=1}^{m} \log(b_i - a_i^T x)$ 给出的对数障碍函数。

```python
def phi(x, A, b):
    """
    计算由 $\phi(x) = -\displaystyle{\sum_{i=1}^{m}\log(b_i-a_i^Tx)}$ 给出的对数障碍函数
    :param x:
    :param A:
    :param b:
    :return:
    """
    m = len(A)
    n = len(x)
    sum = 0
    with warnings.catch_warnings():
        warnings.filterwarnings('error')
        try:
            for mi in range(m):
                sum += -1 * (np.log(b[mi] - A[mi] @ x))
        except RuntimeWarning as e:  # 由于 $b_i-a_i x < 0$ 可能产生运行时警告
            return np.nan
    return sum
```

对于任意给定的 t 值，在范围 [-X1, X1] 和 [-X2, X2] 内穷举搜索满足中心性条件 $tc + A^T d = 0$（或 $c + \frac{A^T d}{t} = 0$）的解 $x^*$，其中 $d = \text{diag}(\frac{1}{b - Ax^*})$。

```python
def search_solver_x(t, c, A, b, X1, X2, dx1, dx2):
    """
    对于任意给定的 t 值，在范围 [-X1, X1] 和 [-X2, X2] 内穷举搜索满足中心性条件 $tc + A^T d = 0$（或 $c + \dfrac{A^T d}{t}=0)$ 的解 $x^*$，
    其中 $d=\text{diag}(\dfrac{1}{b-Ax^*})$
    :param t:
    :param c:
    :param A:
    :param b:
    :param X1: 搜索的 x 范围是 [-X1, X1]
    :param X2: 搜索的 x 范围是 [-X2, X2]
    :param dx1: 第一轴搜索方向的步长
    :param dx2: 第二轴搜索方向的步长
    :return:
    """
    x1_s = np.linspace(-X1, X1, int(2 * X1 / dx1))
    x2_s = np.linspace(-X2, X2, int(2 * X2 / dx2))
    x1_asterisk = 0
    x2_asterisk = 0
    diff_min = np.inf
    for x1 in x1_s:
        for x2 in x2_s:
            x = np.array([[x1], [x2]])
            if not np.all(b - A @ x > 0):
                continue
            d = 1 / (b - A @ x)
            diff = np.linalg.norm(t * c + A.T @ d)
            if diff < diff_min:
                diff_min = diff
                x1_asterisk = x1
                x2_asterisk = x2
    #if not np.allclose(diff_min / t, 0, atol=1e-1):
    #    raise RuntimeError(r'预期 $(c + 1/t A^T d)$ 应趋近于零。')
    return np.array([[x1_asterisk], [x2_asterisk]]), diff_min
```

生成模型参数 A, b，使得 $\{x|Ax \leq b\}$ 是一个六边形。

```python
def generate_model_parameters(m, n, radius, delta, random_seed):
    '''
    生成模型参数 A, b，使得 $\{x|Ax \leq b\}$ 是一个六边形。
    :param m:
    :param n:
    :param radius:
    :param delta:
    :param random_seed:
    :return:
    '''
    if not n == 2:
```

H = block_diag(H, blocks[i])

Ik = np.identity(k)
BIs = []
for t in range(N):
    BIs.append(np.block([[-B[t], Ik]]))
Ar = BIs[0]
for i in range(1, len(BIs)):
    Ar = block_diag(Ar, BIs[i])

Zeros = np.zeros((k, l))
Zero_A = []
for t in range(1, N):
    Zero_A.append(np.block([[Zeros, -A[t]]]))

Al_tmp = Zero_A[0]
for t in range(1, len(Zero_A)):
    Al_tmp = block_diag(Al_tmp, Zero_A[t])

up_left = np.zeros((k, (N - 1) * (k + l)))
down_right = np.zeros(((N - 1) * k, l + k))
up_right = np.zeros((k, k+l))
Al = np.block([[up_left, up_right], [Al_tmp, down_right]])

big_A = Ar + Al
b = np.block([[A[0] @ z0], [np.zeros(((N - 1) * k, 1))]])
KKT = np.block([[H, big_A.T], [big_A, np.zeros((big_A.shape[0], big_A.shape[0]))]])
residual = np.block([[np.zeros((N * (k+l), 1))], [b]])
nu_w = np.linalg.inv(KKT) @ residual
nu = nu_w[0: N * (k+l)]
return nu
```

获取外部成本 $\phi_t(z_t) = z_t^T Q_t z_t$ 和内部状态转移成本 $\psi_t(u_t) = u_t^T R_t u_t$。

```python
def get_external_cost_internal_state_transition_cost(Q, R, u, z):
    """
    获取外部成本 $\phi_t(z_t) = z_t^T Q_t z_t$
    和内部状态转移成本 $\psi_t(u_t) = u_t^T R_t u_t$
    :param Q:
    :param R:
    :param u:
    :param z:
    :return:
    """
    N = Q.shape[0]-1
    J_out = 0
    J_in = 0
    for t in range(1, N+1):
        J_out = J_out + (z[t].T @ Q[t] @ z[t]).item()

    for t in range(N):
        J_in = J_in + (u[t].T @ R[t] @ u[t]).item()

    return J_in, J_out
```

```python
def plot_LQR_optimal_solutions_via_newton_method():
    N = 20
    k = 2
    l = 1
    rhos = [0.1, 10]
    plt.figure(figsize=(8, 4))
    ax1 = plt.subplot(2, 1, 1)
    ax2 = plt.subplot(2, 1, 2)
    markers = ['o', 's']
    for rho_i, rho in enumerate(rhos):

        A, B, Q, R, z0 = get_problem_parameters(N, k, l, rho)
        nu = newton_method(A, B, Q, R, z0)
        u_1 = np.zeros((N, l, 1))
        for t in range(N):
            u_1[t] = nu[(k+l) * t : (k+l) * t + l]

        z_1 = np.zeros((N+1, k, 1))
        z_1[0] = z0
        for t in range(1, N+1):
            z_1[t] = nu[(k+l) * (t-1) + l : (k+l) * t]

        #u_2, z_2 = riccati_recursion(A, B, Q, R, z0)
        # print('{}'.format(np.allclose(u_1, u_2)))
        # print('{}'.format(np.allclose(z_1, z_2)))

        C = np.array([[1, 0]])
        y = [(C @ z).item() for z in z_1]
        ax1.plot(np.squeeze(u_1), marker=markers[rho_i], fillstyle='none', label=r'$\rho$={}'.format(rho))
        ax2.plot(y, marker=markers[rho_i], fillstyle='none', label=r'$\rho$={}'.format(rho))

    ax1.grid()
    ax1.set_xticks(range(len(u_1)))
    ax1.legend()
    ax1.set_xlabel('t')
    ax1.set_ylabel(r'$u(t)$')
    ax2.grid()
    ax2.legend()
    ax2.set_xticks(range(len(z_1)))
    ax2.set_xlabel('t')
    ax2.set_ylabel(r'$y(t)=Q^{1/2}x(t)$')

    plt.show()
```

```python
def plot_pareto_optimal_J_in_J_out():
    N = 10
    k = 2
    l = 1
    rhos = np.exp(np.linspace(-1, 200, num=1000))
    plt.figure(figsize=(8, 4))
    ax1 = plt.subplot(1, 1, 1)

    J_in = []
    J_out = []
    J_in_interior = []
    J_out_interior = []
    for rho_i, rho in enumerate(rhos):

        A, B, Q, R, z0 = get_problem_parameters(N, k, l, rho)
        n_episode = 100
        mu, sigmas = 0, np.linspace(0.01, 0.1, num=5)  # 均值和标准差
        for sigma in sigmas:
            for episode in range(n_episode):
                u = np.zeros((N, l, 1))
                z = np.zeros((N + 1, k, 1))
                z[0] = z0
                for t in range(N):
                    u[t] = np.random.normal(mu, sigma, (l, 1)) # np.random.uniform(-0.25, 0.25, (l, 1))
                    z[t + 1] = A[t] @ z[t] + B[t] @ u[t]

                j_in, j_out = get_external_cost_internal_state_transition_cost(Q, R, u, z)
                if j_in/rho < 0.2 and j_out < 10:
                    J_in_interior.append(j_in/rho)
                    J_out_interior.append(j_out)

        u, z = riccati_recursion(A, B, Q, R, z0)
        j_in, j_out = get_external_cost_internal_state_transition_cost(Q, R, u, z)
        J_in.append(j_in/rho)
        J_out.append(j_out)

    ax1.plot(J_in, J_out, marker='s', label=r'$(J^*_{in}(\rho), J^*_{out}(\rho))$', linestyle='None', marker='+')
    ax1.plot(J_in_interior, J_out_interior, linestyle='None', marker='x')
    ax1.set_xlim(-0.025, 0.2)
    ax1.set_ylim(0, 10)
    ax1.grid()
    ax1.legend()
    ax1.set_xlabel(r'$J_{in}$')
    ax1.set_ylabel(r'$J_{out}$')

    plt.show()
```

```python
if __name__ == "__main__":
    plot_LQR_optimal_solutions_via_newton_method()
```

![](img/b015cc96619af130165835e8cb024601_318_0.png)

```python
if __name__ == "__main__":
    plot_pareto_optimal_J_in_J_out()
```

![](img/b015cc96619af130165835e8cb024601_319_0.png)

抛出 RuntimeError('仅支持 n=2。')
A_l = []  # 保存所有 a_i 的列表，i=1,2,...,m
b_l = []  # 保存所有 b_i 的列表，i=1,2,...,m
np.random.seed(random_seed)

theta_offset = 2 * math.pi / (2 * m)
for i in range(m):
    theta = 2 * math.pi / m * i + theta_offset
    ai1 = radius * math.cos(theta) + delta * np.random.uniform(-1, 1)
    ai2 = radius * math.sin(theta) + delta * np.random.uniform(-1, 1)
    bi = radius ** 2

    A_l.append([ai1, ai2])
    b_l.append([bi])

A = np.array(A_l)
b = np.array(b_l)
return A, b
```

绘制由 $\{x|Ax \leq b\}$ 定义的六边形

```
[18]: def plot_hexagon(X, Np, A, b, ax):
    '''
    绘制由 $\{x|Ax \leq b\}$ 定义的六边形
    :param X:
    :param Np:
    :param A:
    :param b:
    :param ax:
    :return:
    '''
    m = A.shape[0]
    # 绘制由 a_ix=b_i 定义的 m 条直线
    for i in range(m):
        x = np.linspace(-X, X, Np)
        y = [(b[i] - A[i][0] * xt) / A[i][1] for xt in x]
        ax.plot(x, y, color='C{}'.format(i), linestyle='dashed', label=r'$a_{}x=b_{}$'.format(i, i))
    ax.grid()
```

绘制障碍函数（即 $\phi(...)$）的等高线

```
[19]: def plot_barrier_contour(Np, X1, X2, A, b, ax):
    '''
    绘制障碍函数（即 $\phi(...)$）的等高线
    :param Np:
    :param X1:
    :param X2:
    :param A:
    :param b:
    :param ax:
    :return:
    '''
    x1_s = np.linspace(-X1, X1, Np)
    x2_s = np.linspace(-X2, X2, Np)

    X1_grip, X2_grip = np.meshgrid(x1_s, x2_s)
    Z_grip = np.zeros(X1_grip.shape)
    for x1_i, x1 in enumerate(x1_s):
        for x2_i, x2 in enumerate(x2_s):
            Z_grip[x2_i][x1_i] = phi(np.array([[x1], [x2]]), A, b)

    levels = np.arange(-30, -7, 0.25)
    CS = ax.contour(X1_grip, X2_grip, Z_grip, levels=levels)

    ax.clabel(CS, fontsize=6, inline=True)
```

```
[20]: def plot_central_path_Inequality_LP(c):
    m = 6
    n = 2
    radius = 8.0
    delta = 1.0
    random_seed = 1

    A, b = generate_model_parameters(m, n, radius, delta, random_seed)
    print('信息：模型参数 A, b 已成功生成。')

    X1 = 10  # x 的搜索范围在 [-X1, X1] 内
    X2 = 10  # y 的搜索范围在 [-X2, X2] 内
    Np = 100  # 在 [-X1, X2], [-X2, X2] 中采样的点数

    plt.figure(figsize=[9, 9])
    ax = plt.subplot(1, 1, 1)
    ax.set_aspect('equal', 'box')
    ax.set(xlim=(-X1, X1), ylim=(-X2, X2))

    plot_hexagon(X1, Np, A, b, ax)

    t_s = [0.125, 0.25, 0.5, 1, 2, 4, 8, 16, 32]
    x1_asterisk_s = []
    x2_asterisk_s = []

    for t_index, t in enumerate(t_s):
        print(r'信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t={}。'.format(t))

        # 通过穷举搜索求解中心条件方程
        dx1 = 0.05
        dx2 = 0.05
        x_asterisk, diff_min = search_solver_x(t, c, A, b, X1, X2, dx1, dx2)
        x1_asterisk_s.append(x_asterisk[0, 0])
        x2_asterisk_s.append(x_asterisk[1, 0])

        # 绘制通过 x_asterisk 点的直线 $c^Tx$
        x1 = np.linspace(-X1, X1, Np)
        x1_asterisk = x_asterisk[0, 0]
        x2_asterisk = x_asterisk[1, 0]
        ai1 = c[0, 0]
        ai2 = c[1, 0]
        bi = ai1 * x1_asterisk + ai2 * x2_asterisk
        x2 = [(bi - ai1 * xt) / ai2 for xt in x1]
        ax.plot(x1, x2, color='blue', linestyle='dashed')
        # 为选定范围的 t 添加标签
        if t_index < 5 or t_index >= 8:
            ax.text(x1_asterisk, x2_asterisk, 't={}'.format(t))

    ax.plot(x1_asterisk_s, x2_asterisk_s, color='red', marker='+')

    Np = 400  # （更高）在 [-X1, X2], [-X2, X2] 中采样的点数
    plot_barrier_contour(Np, X1, X2, A, b, ax)

    ax.set_xlabel('x')
    ax.set_ylabel('y')
    ax.set_title('c=[{:.3f}, {:.3f}] 的中心路径'.format(c[0, 0], c[1, 0]))
    ax.legend()
    plt.show()
```

```
[21]: import ipywidgets as widgets
from IPython.display import display
```

```
[22]: wid_dropdown = widgets.Dropdown(
    options=[('[1, 1]', 0), ('[-1, -1]', 1), ('[1, -1]', 2), ('[-1, 1]', 3)],
    value=0,
    description='c = ',
)
output = widgets.Output()
display(wid_dropdown, output)
```

Dropdown(description='c = ', options=(('[1, 1]', 0), ('[-1, -1]', 1), ('[1, -1]', 2), ('[-1, 1]', 3)), value=0...

Output()

```
[23]: if __name__ == "__main__":
    c = np.array([[1], [1]])
    if wid_dropdown.value == 0:
        c = np.array([[1], [1]])
    elif wid_dropdown.value == 1:
        c = np.array([[-1], [-1]])
    elif wid_dropdown.value == 2:
        c = np.array([[1], [-1]])
    elif wid_dropdown.value == 3:
        c = np.array([[-1], [1]])
    print('c={}'.format(c))
    plot_central_path_Inequality_LP(c)
```

c=[[1]
 [1]]
信息：模型参数 A, b 已成功生成。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=0.125。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=0.25。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=0.5。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=1。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=2。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=4。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=8。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=16。
信息：正在求解中心条件方程 ($tc + A^Td = 0, d=1/(b-Ax))$)，其中 t=32。

# c=[1.000, 1.000] 的中心路径

![](img/b015cc96619af130165835e8cb024601_327_0.png)

# 第11.3.2节_示例_图11.4_图11.5_NL33

2022年5月17日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By  : FlexibleLecture@Linkedin
# Created Date: 1/15/2022
# version ='1.0'
```

# 1 练习：使用障碍法求解不等式形式线性规划的实验

在教材 book-convex-2004 的第 11.3.2 节中，讨论了一个使用障碍法求解小型等式形式线性规划的示例：

最小化 $f_0(x) = c^T x$
满足 $Ax \preceq b$

其中 $A \in R^{m \times n}, m > n$。障碍法在下文重复，其中对数障碍函数 $\phi(x)$ 由 $\phi(x) = -\sum_{i=1}^{m} \log(b_i - a_i^T x)$ 给出。

**给定凸优化问题**

最小化 $f_0(x)$
满足 $f_i(x) \leq 0 \quad i = 1, 2, ..., n$
$Ax = b$

##### 给定严格可行点 $x = x_0, t = t^{(0)} > 1, \mu > 1$，以及对偶间隙的界限 $\eta$，重复：

+   1. 中心步：通过牛顿法在满足 $Ax = b$ 的条件下最小化 $tf_0(x) + \phi(x)$ 来计算 $x^*(t)$，从 $x$ 开始
2. 更新：$x \leftarrow x^*(t)$
3. 如果 $m/t < \eta$，则中断
4. 增加 $t$：$t \leftarrow \mu t$

为了在起始点 $x_0$ 处实现最优值 $p^* = p_+$ 和对偶间隙 $d_+$，参数 $A, b, c$ 是根据最优性条件并进行一些缩放来构造的：$\exists \lambda, x^*$ 满足

$$\begin{aligned} c + A^T \lambda &= 0 \\ \lambda &\succeq 0 \\ A x^* - b &\preceq 0 \\ \lambda(A x^* - b) &= 0 \end{aligned}$$

**生成具有最优值 $p_+ > 0$ 和对偶间隙 $d_+$ 的模型参数 $A, b, c$ 的过程：**

+   1. 初始化一个最优解 $x^* \in -\mathbf{U}[0, 1]^n$，令 $A \in \mathbf{U}[0, 1]^{m \times n}$，令 $\lambda \in \mathbf{U}[0, 1]^m$
2. 令 $c = -A^T \lambda$。这样，缩放前的最优值为 $p^* = c^T x^* > 0$
3. 通过 $\beta = p_+/p^*$ 缩放 $x^*$，令 $x^* \leftarrow \beta x^*$，使得缩放后 $p^* = c^T x^* = p_+$
4. 选择 $x_0 = -\mathbf{1} \in R^n$（这是严格可行的，因为 $x_0 \preceq x^*$，所以 $A x_0 \preceq A x^* = b$），并进一步通过 $\gamma = (d_+ + p_+)/(c^T x_0)$ 缩放 $c, A, x^*$，即 $c \leftarrow \gamma c$, $A \leftarrow \gamma A$, $x^* \leftarrow x^*/\gamma$，使得缩放后 $c^T x_0 = d_+ + p_+$（即对偶间隙为 $d_+$）
5. 令 $b = A x^* + \mathbf{U}[0, \eta] I(\lambda = 0)$，其中 $I$ 是指示函数，$\eta > 0$ 是一个裕度。

```
import numpy as np
import matplotlib.pyplot as plt
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0_{n \times n}$

```
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^T x$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True

def my_gradient_f_0(x, t, A, b, c):
```

$\nabla f_0(x)=c$

```python
def my_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c
```

```python
def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0_{n\times n}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -\sum_{i=1}^{m} \log(b_i - a_i^T x)$

$\nabla \phi(x) = A^T d$，其中 $d = 1/(b - Ax)$

$\nabla^2 \phi(x) = A^T \text{diag}(d)^2 A$，其中 $d = 1/(b - Ax)$

```python
def my_phi(x, t, A, b, c):
    """
    $\phi(x)=-\displaystyle{\sum_{i=1}^{m}}\log(b_i-a_i^Tx)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 * np.sum(np.log(b - A @ x))
```

```python
def my_phi_feasible(x, t, A, b, c):
    """
    为使 $\phi(x)$ 可行，需要满足 $b\succeq Ax$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.all(b - A @ x > 0)
```

```python
def my_gradient_phi(x, t, A, b, c):
    """
    $\nabla \phi(x)=A^Td$，其中 $d=1/(b-Ax)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return A.T @ (1 / (b - A @ x))
```

```python
def my_hessian_phi(x, t, A, b, c):
    """
    $\nabla^2 \phi(x)=A^T\textbf{diag}(d)^2A$，其中 $d=1/(b-Ax)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return A.T @ np.diag(np.squeeze(1 / ((b - A @ x) ** 2))) @ A
```

$f(x) = tf_0(x) + \phi(x)$
$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$
$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(x, t, A, b, c):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_f_0(x, t, A, b, c) + my_phi(x, t, A, b, c)
```

```python
def my_f_feasible(x, t, A, b, c):
    return my_f_0_feasible(x, t, A, b, c) and my_phi_feasible(x, t, A, b, c)
```

```python
def my_gradient_f(x, t, A, b, c):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)
```

```python
def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

回溯线搜索实现，参见教材中的算法 9.2

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    t = 1
    while (not my_f_feasible(x + delta_x * t, *args)) \
            or f(x + delta_x * t, *args) > f(x, *args) + alpha * t * ((df(x, *args).T @ delta_x).item()):
        t = beta * t
    return t
```

生成模型参数 A, b, c，其最优点为 xp，起始点为 x0，最优值等于 p ($p_+$)，对偶间隙等于 duality_gap ($d_+$)。

参见 FlexibleLecture 笔记中的算法-2

```python
def get_A_b(m, n, p, nI, duality_gap):
    """
    生成模型参数 A, b, c，其最优点为 xp，起始点为 x0，最优值等于 p ($p_+$)，对偶间隙等于 duality_gap ($d_+$)。
    参见 FlexibleLecture 笔记中的算法-2
    :param m:
    :param n:
    :param p:
    :param nI: $\mathcal{I}$，不等式约束激活的数量，即 $|I[Ax^*=b]|_1=|\lambda|neq 0|$
    :param duality_gap:
    :return:
    """
    if nI > m or nI < 0:
        raise RuntimeError('nI 应小于或等于 m，且大于零。')

    x_asterisk_init = -np.random.rand(n, 1)
    A = np.random.rand(m, n)
    b = np.zeros((m, 1))

    # 在实验中，设置 $\lambda [0: (m - nI)]=0, \lambda [m - nI:]>0$
    lambda_ = np.random.rand(m, 1)
    if m - nI > 0:
        lambda_[0:m - nI, 0] = 0

    c = -A.T @ lambda_
    x0 = -1 * np.ones((n, 1))

    f_min = my_f_0(x_asterisk_init, None, None, None, c)
    if not f_min > 0:
        raise RuntimeError('实验中最好使最优值 > 0。')

    # 缩放参数，使原始值 = p
    beta = p / f_min
    xp = x_asterisk_init * beta

    f_min = my_f_0(xp, None, None, None, c)
    # print('fmin={}, p ={}'.format(f_min, p))

    # 重新缩放 C, A, xp，使 x0 处的对偶间隙为 dual_gap
    f_x0 = c.T @ x0
    gamma = (duality_gap + p) / f_x0
    c = gamma * c
    A = gamma * A
    xp = xp / gamma

    Ax = A @ xp
    eta = 1
    for i, lambda_i in enumerate(lambda_):
        if lambda_i > 0:
            b[i] = Ax[i]
        else:
            b[i] = Ax[i] + np.random.rand(1, 1) * eta

    # print('f(x0)={}'.format(c.T @ x0))

    if not (np.linalg.matrix_rank(A) == min(m, n)):
        raise RuntimeError('A 不是满秩？')

    if not np.allclose(A @ xp, b) and not (np.all(A @ xp <= b)):
        raise RuntimeError('问题不可行？ A @ x <=b')

    if not np.all(A @ x0 <= b):
        raise RuntimeError('起始点应在 Ax <= b 处可行')

    if not (np.allclose(c + A.T @ lambda_, 0)):
        raise RuntimeError('问题不可行？ c + A.T @ lambda == 0')

    if not (np.allclose(lambda_.T @ (A @ xp - b), 0)):
        raise RuntimeError('问题不可行？ lambda.T @ (A @ x - b) == 0')

    if not np.allclose(f_min - p, 0):
        raise RuntimeError('要求 f_min = p')

    if not np.allclose(my_f_0(x0, None, A, b, c) - p, duality_gap):
        raise RuntimeError('要求对偶间隙 = {}'.format(duality_gap))

    return A, b, c, xp, x0
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
def centering_step(x0, epsilon, alpha, beta, barrier_t, A, b, c):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t: t
    :param A:
    :param b:
    :param c:
    :return:
    """
    x = x0
    args = (barrier_t, A, b, c)
    x_nt, decrement = my_newton_step_decrement(x, args)

    fx = []
    tx = []
    decrements = []
    fx.append(my_f(x, *args))
    decrements.append(decrement)

    iteration = 0
    while decrement / 2 > epsilon:
        # print(r'Info: t={}, iteration={}, decrement={}'.format(barrier_t, iteration, decrement))
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        tx.append(t)

        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        fx.append(my_f(x, *args))
        decrements.append(decrement)
        iteration = iteration + 1

        # 当迭代次数过多（此处大于 1000）时，
        # 意味着中心化步骤未收敛，则直接中断。
        if iteration > 1000:
            print('警告：中心化步骤在 1000 次牛顿迭代后未收敛。')
            break

    # print(r'Info: t={}, iteration={}, decrement={}'.format(barrier_t, iteration, decrement))
    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrement, tx
```

绘制不同 $\mathcal{I} \in nI\_s$ 的收敛图

```python
def plot_barrier_method_convergence(m, n, nI_s, seed):
    """
    绘制不同 $\mathcal{I} \in nI\_s$ 的收敛图
    :param m:
    :param n:
    :param nI_s:
    :param seed:
    :return:
    """
    markers = ["o", "v", "s", "d", "p", ">", "<"]
    if m < n:
        raise RuntimeError('要求 m > n')

    if len(nI_s) > len(markers):
```

如果 `nI_s` 中的元素数量超过限制，则抛出 `RuntimeError('Error: only support number of elements in nI_s less than {}'.format(len(nI_s)))`。

`plt.figure(figsize=(16, 8))`

对于 `nI_s` 中的每个 `nI`（通过 `enumerate` 获取索引 `z_i`）：
    `np.random.seed(seed)`
    `ax = plt.subplot(len(nI_s), 1, z_i + 1)`
    `p = 1`  # 期望的最优值
    `duality_gap = 100`  # 起始点的对偶间隙
    `A, b, c, xp, x0 = get_A_b(m, n, p, nI, duality_gap)`

    `alpha = 0.01`
    `beta = 0.5`
    `epsilon = 1e-5`  # 牛顿迭代停止的牛顿减量阈值
    `duality_gap_epsilon = 1e-6`

    `mu_s = [2, 8, 32, 128, 512, 1024, 2048]`  # $\mu$

    对于 `mu_s` 中的每个 `mu`（通过 `enumerate` 获取索引 `mu_i`）：
        `t0 = 10`
        `t = t0`

        `n_iterations = []`
        `f0 = []`
        `xt = x0.copy()`

        `n_iterations.append(0)`
        `accumulate_iteration = 0`
        `f0.append(my_f_0(x0, None, A, b, c))`
        `while True:`
            `args = (t, A, b, c)`
            `xt_next, n_iter, fx, decrement, tx = centering_step(xt, epsilon, alpha, beta, *args)`
            # `print('Info: centering step completed at t={}, num iterations={}, f0={}'.format(`
            #     `t, n_iter, my_f_0(xt_next, *args)))`
            `accumulate_iteration = accumulate_iteration + n_iter`

            `n_iterations.append(accumulate_iteration)`
            `f0.append(my_f_0(xt, *args))`
            `n_iterations.append(accumulate_iteration)`
            `f0.append(my_f_0(xt_next, *args))`

            `xt = xt_next`
            `if m / t < duality_gap_epsilon:`
                `break`
            `else:`
                `t = mu * t`

        # `print('Info: Final optimal point difference = |$x^*$ - xp|={}, final optimal value={}'.format(`
        #     `np.linalg.norm(xt_next - xp), my_f_0(xt_next, None, A, b, c)))`

        `ax.semilogy(n_iterations, np.array(f0) - p, linestyle='dashed', fillstyle='none', marker=markers[mu_i],`
                    `label=r'$\mu$={}'.format(mu))`
        `ax.set_xlim(0, 100)`
        `ax.set_ylim(duality_gap_epsilon / 10, 200)`
        `ax.set_ylabel(r'f(x)')`
        `if z_i == len(nI_s) - 1:`
            `ax.set_xlabel('iteration')`
        `if z_i == 0:`
            `ax.legend()`
            `ax.set_title('f(x) vs. iteration, m={},n={}$|I[Ax_p=b]|_1$={}'.format(m, n, nI))`
        `else:`
            `ax.set_title('$|I[Ax_p=b]|_1$={}'.format(nI))`

        `ax.grid()`

`plt.show()`

绘制一个类似于教材图11.5的图表，比较不同 $\mu$ 值下牛顿迭代次数的平均值。

[12]: `def plot_barrier_method_iterations_vs_mu(m, n, n_dials):`
    `"""`
    `绘制一个类似于教材图11.5的图表，`
    `比较不同 $\mu$ 值下牛顿迭代次数的平均值`
    `:param m:`
    `:param n:`
    `:param n_dials:`
    `:return:`
    `"""`
    `if m < n:`
        `raise RuntimeError('Error: it requires m > n')`

    `plt.figure(figsize=(12, 8))`

    `mu_s_list = [np.linspace(1.1, 5, num=40, endpoint=True), np.linspace(5, 200, num=165, endpoint=True)]`
    `major_ticks_list = [np.linspace(1, 5, num=5, endpoint=True), np.linspace(5, 195, num=20, endpoint=True)]`
    `minor_ticks_list = mu_s_list`

    对于 `mu_s_list` 中的每个 `mu_s`（通过 `enumerate` 获取索引 `set_i`）：
        `ax = plt.subplot(len(mu_s_list), 1, set_i + 1)`
        `n_iterations = np.zeros((n_dials, len(mu_s)))`

        对于 `range(n_dials)` 中的每个 `dial`（通过 `enumerate` 获取索引 `dial_i`）：
            `np.random.seed(dial)`

            `nI = m`
            `p = 1`
            `duality_gap = 100`
            `A, b, c, xp, x0 = get_A_b(m, n, p, nI, duality_gap)`

            `alpha = 0.01`
            `beta = 0.5`
            `epsilon = 1e-5`
            `duality_gap_epsilon = 1e-3`

            对于 `mu_s` 中的每个 `mu`（通过 `enumerate` 获取索引 `mu_i`）：
                `t0 = 1`
                `t = t0`

                `xt = x0.copy()`
                `accumulate_iteration = 0`
                `while True:`
                    `args = (t, A, b, c)`
                    `xt_next, n_iter, fx, decrement, tx = centering_step(xt, epsilon, alpha, beta, *args)`
                    # `print('Info: centering step completed at t={}, num.iterations={}, f0={}'.format(`
                    #     `t, n_iter, my_f_0(xt_next, *args)))`
                    `accumulate_iteration = accumulate_iteration + n_iter`

                    `xt = xt_next`
                    `if m / t < duality_gap_epsilon:`
                        `break`
                    `else:`
                        `t = mu * t`

                # `print('Info: Final optimal point difference = |$x^*$ - xp|={}, final optimal value={}'.format(`
                #     `np.linalg.norm(xt_next - xp), my_f_0(xt_next, None, A, b, c)))`
                `n_iterations[dial_i][mu_i] = accumulate_iteration`

        `avg_iterations = np.average(n_iterations, axis=0)`
        `std_iterations = np.std(n_iterations, axis=0)`
        `ax.errorbar(mu_s, avg_iterations, yerr=std_iterations * 1, linestyle='dotted', marker='o', fillstyle='none',`
                    `uplims=False, lolims=False, label=r'mean $\pm 1\sigma$')`
        `ax.set_xticks(major_ticks_list[set_i])`
        `ax.set_xticks(minor_ticks_list[set_i], minor=True)`

        `ax.grid(which='both')`
        `ax.set_xlabel(r'$\mu$')`
        `ax.set_ylabel('#iteration')`
        `ax.legend()`
    `plt.show()`

`import ipywidgets as widgets`
`from IPython.display import display`

`wid_dropdown = widgets.Dropdown(`
    `options=[('[m-n]', 0), ('[m, m - int(m / 4), m - int(m / 2), m - int(3 * m / 4), 1]', 1)],`
    `value=0,`
    `description='nI = ',`
`)`
`output = widgets.Output()`
`display(wid_dropdown, output)`

`Dropdown(description='nI = ', options=(('[m-n]', 0), ('[m, m - int(m / 4), m - int(m / 2), m - int(3 * m / 4),...'`
`Output()`

`if __name__ == "__main__":`
    `m = 10`
    `n = 5`
    `seed = 1`
    `nI_s = [m-n]`
    `if wid_dropdown.value == 0:`
        `nI_s = [m-n]`
    `elif wid_dropdown.value == 1:`
        `nI_s = [m, m - int(m / 4), m - int(m / 2), m - int(3 * m / 4), 1]`
    `print('nI = {}'.format(nI_s))`
    `plot_barrier_method_convergence(m, n, nI_s, seed)`

`nI = [10, 8, 5, 3, 1]`
`Warning: the centering step does not converged after 1000 Newton iterations.`

![](img/b015cc96619af130165835e8cb024601_341_0.png)

`python`
`if __name__ == "__main__":`
    `m = 10`
    `n = 5`
    `n_dials = 10`
    `plot_barrier_method_iterations_vs_mu(m, n, n_dials)`

![](img/b015cc96619af130165835e8cb024601_341_1.png)

![](img/b015cc96619af130165835e8cb024601_341_2.png)

# 第11.3.2节_示例_图11.6_NL41

2022年5月17日

`#!/usr/bin/env python3`
`# -*- coding: utf-8 -*-`

`# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin`
`# All rights reserved.`

`# Created By : FlexibleLecture@Linkedin`
`# Created Date: 1/19/2022`
`# version ='1.0'`

# 1 示例：使用障碍法求解几何规划

在《凸优化》（book-convex-2004）中，讨论了一种使用障碍法求解几何规划的算法。凸形式的几何规划问题为

$$\begin{aligned} \text{最小化} \quad f_0(x) &= \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right) \\ \text{约束条件} \quad f_i(x) &= \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right) \leq 0 \quad i = 1, ..., m \end{aligned}$$

其中 $x \in \mathbf{R}^n$，相关的对数障碍函数为

$$\phi(x) = -\sum_{i=1}^m \log \left( -\log \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right)$$

令

$$\begin{aligned} \beta_{i,k} &= \exp \left( a_{i,k}^T x + b_{i,k} \right) \quad k = 1, ..., K_i \\ r_i &= \sum_{k=1}^{K_i} \beta_{i,k} \quad i = 0, ..., m \end{aligned}$$

$$\begin{aligned} f_i(x) &= \log(r_i) & \nabla r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} \\ \phi(x) &= -\sum_{i=1}^m \log(-\log(r_i)) & \nabla^2 r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} a_{i,k}^T \\ \nabla \beta_{i,k} &= \beta_{i,k} a_{i,k} & \nabla f_i(x) &= \frac{1}{r_i} \nabla r_i \\ \nabla^2 \beta_{i,k} &= \beta_{i,k} a_{i,k} a_{i,k}^T & \nabla^2 f_i(x) &= \frac{-1}{r_i^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{r_i} \nabla^2 r_i \end{aligned}$$

$$\nabla \phi(x) = -\sum_{i=1}^m \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla r_i$$

$$\nabla^2 \phi(x) = -\sum_{i=1}^m \left\{ -\frac{1+\log(r_i)}{r_i^2 (\log(r_i))^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla^2 r_i \right\}$$

在本示例中，模拟了一个使用障碍法求解几何规划的实验。当给定 $K_i, i = 0, 1, ..., m$ 时，参数 $a, b$ 按以下方式生成以满足最优性条件：

$$\frac{\nabla r_0}{r_0} + \sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i} = 0$$
$$\lambda_i \geq 0 \quad i = 1, ..., m$$
$$\lambda_i \log(r_i) = 0 \quad i = 1, ..., m$$

# 1.1 生成模型参数 $a, b$ 的步骤，其中起始点 $x_0$ 的对偶间隙为 $\delta$，最优值 $p^*$ 在最优点 $x^*$ 处；$l$ 是激活约束的数量。

给定 $K_i, i = 0, ..., m$，

1.  随机生成 $x^* \in \mathbf{U}(0, 1)^n$
2.  随机生成 $\lambda = [0_{m-l}, \xi]^T$，其中 $0 \leq l \leq m$，$0 \leq \xi \leq 1$
3.  对于 $i = 1, ..., m$，生成 $r_i = \begin{cases} \mathbf{U}(0, 1) & \lambda_i \neq 0 \\ 1 & \text{如果 } \lambda_i = 0 \end{cases}$
4.  令 $r_0 \leftarrow \exp(p^*)$，使得 $f_0(x^*) = \log(r_0) = p^*$，
5.  对于 $i = 0, 1, ..., m$，随机生成 $\eta_{i,k} \in \mathbf{U}(0, 1), k = 1, ..., K_i$，$\sum_{k=1}^{K_i} \eta_{i,k} = 1$
6.  令 $\beta_{i,k} \leftarrow r_i \eta_{i,k}$，对于 $i = 0, 1, ..., m, k = 1, ..., K_i$，使得 $r_i = \sum_{k=1}^{K_i} \beta_{i,k}$ 对于 $i = 0, ..., m$
7.  随机生成 $a_{i,k} \in \mathbf{U}(0, 1)^n$，并令 $b_{i,k} \leftarrow \log(\beta_{i,k}) - a_{i,k}^T x^*$，对于 $i = 1, ..., m, k = 1, ..., K_i$，使得 $\beta_{i,k} = \exp\left(a_{i,k}^T x^* + b_{i,k}\right)$ 对于 $k = 1, ..., K_i$
8.  随机生成 $a_{0,k} \in \mathbf{U}(0, 1)^n$，对于 $k = 2, ..., K_0$
9.  令 $\theta \leftarrow -\sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i}$，
10. 令 $a_{0,1} \leftarrow \frac{1}{\eta_{0,1}} \left( \theta - \sum_{k=2}^{K_0} \eta_{0,k} a_{0,k} \right)$，使得 $\sum_{k=1}^{K_0} \eta_{0,k} a_{0,k} = \theta$，这也导致 $\frac{\nabla r_0}{r_0} + \sum_{i=1}^m \lambda_i \frac{\nabla r_i}{r_i} = 0$
11. 令 $b_{0,k} \leftarrow \log(\beta_{0,k}) - a_{0,k}^T x^*$，对于 $k = 1, ..., K_0$
12. 容易证明 $x = 0$ 是一个严格可行点。

13. 在射线 $x(t) = x^* + t(0 - x^*)$ 上，寻找 $t_0 > 0$ 使得 $f_0(x(t_0)) = p^* + \delta$，则 $x_0 = x(t_0)$ 是一个具有对偶间隙 $\delta$ 的可行起始点。

在实验中，待求解的几何规划问题规模为 $\{n = 50, m = 100\}$ 或 $\{n = 100, m = 200\}$，且在上述算法中 $K_i = n$（$i = 0, ..., m$），$l = 0$。

```python
import numpy as np
import matplotlib.pyplot as plt
```

$f_0(x) = \log(r_0)$

$\nabla f_0(x) = \frac{\nabla r_0}{r_0}$

$\nabla^2 f_0(x) = \frac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \frac{1}{r_0}\nabla^2 r_0$

```python
def my_f_0(r, g_r, h_r):
    """
    $f_0(x) = \log(r_0)$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.log(r[0])

def my_f_0_feasible(r, g_r, h_r):
    return True

def my_gradient_f_0(r, g_r, h_r):
    """
    $\nabla f_0(x) = \dfrac{\nabla r_0}{r_0}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return g_r[0] / r[0]

def my_hessian_f_0(r, g_r, h_r):
    """
    $\nabla^2 f_0(x) = \dfrac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \dfrac{1}{r_0}\nabla^2 r_0$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    hessian = (-1) / (r[0] ** 2) * (g_r[0] @ g_r[0].T) + 1 / r[0] * h_r[0]

    if not np.all(np.linalg.eigvals(hessian) > 0):
        if not np.allclose(np.min(np.linalg.eigvals(hessian)), 0):
            raise RuntimeError('the hessian of f0 should be semi positive.')
    return hessian
```

$$\phi(x) = -\sum_{i=1}^{m} \log(-\log(r_i))$$

要求 $\log(r_i) < 0$。

$$\nabla \phi(x) = -\sum_{i=1}^{m} \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla r_i$$

$$\nabla^2 \phi(x) = -\sum_{i=1}^{m} \{ -\frac{1+\log(r_i)}{r_i^2(\log(r_i))^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla^2 r_i \}$$

```python
def my_phi(r, g_r, h_r):
    """
    $\phi(x) = -\displaystyle{\sum_{i=1}^{m} \log(-\log(r_i))}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    s = 0
    for i in range(1, m + 1):
        s -= np.log(-np.log(r[i]))
    return s

def my_phi_feasible(r, g_r, h_r):
    """
    要求 $\log(r_i)<0$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.all(np.log(r[1:]) < 0)

def my_gradient_phi(r, g_r, h_r):
    """
    $\nabla \phi(x) = -\displaystyle{\sum_{i=1}^m \dfrac{1}{\log(r_i)}\dfrac{1}{r_i}\nabla r_i}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    gradient = -1 * (1 / (np.log(r[1]))) * (1 / r[1]) * g_r[1]
    for i in range(2, m + 1):
        gradient += -1 * (1 / (-np.log(r[i]))) * (-1 / r[i] * g_r[i])
    return gradient

def my_hessian_phi(r, g_r, h_r):
    """
    $\nabla^2 \phi(x) = \displaystyle{\sum_{i=1}^m}\{-\dfrac{1+\log(r_i)}{r_i^2(\log(r_i))^2}(\nabla r_i)(\nabla r_i)^T + \dfrac{1}{\log(r_i)}\dfrac{1}{r_i}\nabla^2 r_i\}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    hessian = -1 * (-1 * (1 + np.log(r[1])) / ((r[1] ** 2) * (np.log(r[1])) ** 2) * (g_r[1] @ g_r[1].T) + 1 / np.log(
        r[1]) * 1 / r[1] * h_r[1])
    for i in range(2, m + 1):
        hessian += -1 * (
            -1 * (1 + np.log(r[i])) / ((r[i] ** 2) * (np.log(r[i])) ** 2) * (g_r[i] @ g_r[i].T) + 1 / np.log(
                r[i]) * 1 / r[i] * h_r[i])
    return hessian
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(t, r, g_r, h_r):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_f_0(r, g_r, h_r) + my_phi(r, g_r, h_r)

def my_f_feasible(t, r, g_r, h_r):
    """
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return my_f_0_feasible(r, g_r, h_r) and my_phi_feasible(r, g_r, h_r)

def my_gradient_f(t, r, g_r, h_r):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_gradient_f_0(r, g_r, h_r) + my_gradient_phi(r, g_r, h_r)

def my_hessian_f(t, r, g_r, h_r):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_hessian_f_0(r, g_r, h_r) + my_hessian_phi(r, g_r, h_r)
```

关于 $(r,g_r,h_r)$ 的含义，请参考讲义。对于每个 $x$，$(r,g_r,h_r)$ 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。

```python
def my_get_r_gr_hr(x, a, b, K):
    """
    关于 ($r, g_r, h_r$) 的含义，请参考讲义。
    对于每个 $x$，($r, g_r, h_r$) 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。
    :param x:
    :param a:
    :param b:
    :param K:
    :return:
    """
    K_max = np.max(K)
    m = len(a) - 1
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max))
    for i in range(m + 1):
        for k in range(K[i]):
            beta[i][k] = np.exp(a[i][k].T @ x + b[i][k])

        r[i] = beta[i][0]
        for k in range(1, K[i]):
            r[i] += beta[i][k]

        g_r[i] = beta[i][0] * a[i][0]
        for k in range(1, K[i]):
            g_r[i] += beta[i][k] * a[i][k]

        h_r[i] = beta[i][0] * (a[i][0] @ a[i][0].T)
        for k in range(1, K[i]):
            h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

    return r, g_r, h_r
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
def my_newton_step_decrement(args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param args:
    :return:
    """
    gradient = my_gradient_f(*args)
    hessian = my_hessian_f(*args)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

回溯线搜索的实现，参见教材中的算法 9.2。

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, a, b, K, args):
    """
    回溯线搜索的实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param a:
    :param b:
    :param K:
    :param args:
    :return:
    """
    s = 1
    t = args[0]

    next_x = x + s * delta_x
    next_r, next_gr, next_hr = my_get_r_gr_hr(next_x, a, b, K)
    next_args = (t, next_r, next_gr, next_hr)

    while (not my_f_feasible(*next_args)) \
            or f(*next_args) > f(*args) + alpha * s * ((df(*args).T @ delta_x).item()):
        s = beta * s
        next_x = x + s * delta_x
        next_r, next_gr, next_hr = my_get_r_gr_hr(next_x, a, b, K)
        next_args = (t, next_r, next_gr, next_hr)
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
def centering_step(x0, epsilon, t, a, b, K, alpha, beta):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param t:
    :param a:
    :param b:
    :param K:
    :param alpha:
    :param beta:
    :return:
    """
    x = x0
    r0, g_r0, h_r0 = my_get_r_gr_hr(x0, a, b, K)
    args = (t, r0, g_r0, h_r0)

    x_nt, decrement = my_newton_step_decrement(args)

    fx = []
    sx = []
    decrements = []
    fx.append(my_f(*args))
    decrements.append(decrement)

    iteration = 1  # 已执行一次牛顿迭代
    while decrement / 2 > epsilon:

        s = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, a, b, K, args)
        print(r'Info: iteration={}, decrement={}, s={}'.format(iteration, decrement, s))
        sx.append(s)

        x_next = x + s * x_nt
        x = x_next
        next_r, next_gr, next_hr = my_get_r_gr_hr(x_next, a, b, K)
        args = (t, next_r, next_gr, next_hr)
        x_nt, decrement = my_newton_step_decrement(args)

        fx.append(my_f(*args))
        decrements.append(decrement)

        iteration = iteration + 1

    print(r'Info: iteration={}, decrement={}'.format(iteration, decrement))
    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, sx
```

给定 n, m, K, l，生成模型参数 a, b，以及最优值 f_asterisk。参考讲义中的算法-1。

```python
def get_model_parameters(n, m, K, L, f_asterisk):
    """
    给定 n, m, K, L
    生成模型参数 a, b，以及最优值 f_asterisk
    """
```

## 讲义中的算法-1

```python
def get_model_parameters(n, m, K, L, f_asterisk):
    """
    参考讲义中的算法-1
    :param n:
    :param m:
    :param K:
    :param L:
    :param f_asterisk:
    :return:
    """
    num_zero_lambda = m - L
    lambda_ = np.random.rand(m + 1)
    if num_zero_lambda > 0:
        lambda_[1: num_zero_lambda + 1] = 0

    K_max = np.max(K)
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max, 1))

    a = [[]] * (m + 1)
    b = [[]] * (m + 1)

    x_asterisk = np.random.rand(n, 1)
    for i in range(1, m + 1):
        if lambda_[i] != 0:
            r[i] = 1
        else:
            r[i] = np.random.sample()

        eta_i_tmp = np.random.rand(K[i], 1)
        sum_tmp = np.sum(eta_i_tmp)
        beta[i] = r[i] * eta_i_tmp / sum_tmp
        if not np.allclose(np.sum(beta[i]), r[i]):
            raise RuntimeError('beta_i,k 的和应为 r[i]')

        a[i] = [[]] * K[i]
        b[i] = [[]] * K[i]

        for k in range(K[i]):
            a[i][k] = np.random.rand(n, 1)
            b[i][k] = np.log(beta[i][k]) - (a[i][k].T @ x_asterisk).item()
            g_r[i] += beta[i][k] * a[i][k]

        if not np.allclose(np.sum([np.exp(a[i][k].T @ x_asterisk + b[i][k]) for k in range(K[i])]), r[i]):
            raise RuntimeError('exp(a[i][k]x_p + b[i][k]) 的和应为 r[i]。')

    theta = np.zeros((n, 1))
    for i in range(1, m + 1):
        theta = theta - lambda_[i] / r[i] * g_r[i]

    r[0] = np.exp(f_asterisk)
    eta_tmp = np.random.rand(K[0], 1)
    sum_tmp = np.sum(eta_tmp)
    eta = eta_tmp / sum_tmp
    beta[0] = r[0] * eta

    a[0] = [[]] * K[0]
    b[0] = [[]] * K[0]
    a[0][0] = theta / eta[0]
    for k in range(1, K[0]):
        a[0][k] = np.random.rand(n, 1)
        b[0][k] = np.log(beta[0][k]) - (a[0][k].T @ x_asterisk).item()
        a[0][0] -= (eta[k] * a[0][k]) / eta[0]

    b[0][0] = np.log(beta[0][0]) - (a[0][0].T @ x_asterisk).item()

    g_r[0] = np.zeros((n, 1))
    for k in range(K[0]):
        g_r[0] += beta[0][k] * a[0][k]

    for i in range(m + 1):
        h_r[i] = np.zeros((n, n))
        for k in range(K[i]):
            h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

    if not np.allclose(np.log(np.sum([np.exp(a[0][k].T @ x_asterisk + b[0][k]) for k in range(K[0])])), f_asterisk):
        raise RuntimeError('最优值应为 p^asterisk={}'.format(f_asterisk))

    for i in range(m + 1):
        sum_tmp = np.zeros((n, 1))
        for k in range(K[i]):
            sum_tmp += beta[i][k] * a[i][k]
        if not np.allclose(sum_tmp, g_r[i]):
            raise RuntimeError(r'计算 $\nabla$ gamma 时出错')

        if i != 0:
            if not np.allclose(lambda_[i] * np.log(r[i]), 0):
                raise RuntimeError(r'最优条件 $\lambda_i \log(r_i) = 0$ 未满足。')

    grad = 1 / r[0] * g_r[0]
    for i in range(1, m + 1):
        grad += lambda_[i] / r[i] * g_r[i]

    if not np.allclose(grad, np.zeros((n, 1))):
        raise RuntimeError(r'最优条件 $\dfrac{\nabla r_0}{r_0} + \displaystyle{\sum_{i=1}^m\lambda_i \dfrac{\nabla r_i}{r_i}} = 0$ 未满足。')

    return a, b, beta, r, g_r, h_r, x_asterisk
```

```python
def get_feasible_start_at_zeros(xp):
    """
    x=0 始终是一个严格可行点
    :param xp:
    :return:
    """
    return np.zeros(xp.shape)
```

给定 x_asterisk, f_asterisk，寻找一个对偶间隙等于 delta 的起始点
参考讲义中的算法-1

```python
def get_feasible_start_with_duality_gap(a, b, K, x_asterisk, f_asterisk, delta):
    """
    给定 x_asterisk, f_asterisk，寻找一个对偶间隙等于 delta 的起始点
    参考讲义中的算法-1
    :param a:
    :param b:
    :param K:
    :param x_asterisk:
    :param f_asterisk:
    :param delta:
    :return:
    """
    zeros = get_feasible_start_at_zeros(x_asterisk)
    r_zeros, gr_zeros, hr_zeros = my_get_r_gr_hr(zeros, a, b, K)
    f = my_f_0(r_zeros, gr_zeros, hr_zeros)
    x_low = x_asterisk
    x_high = zeros
    x = -x_asterisk
    while f < (f_asterisk + delta):
        x_low = x_high
        x = 2 * x
        x_high = x
        r, gr, hr = my_get_r_gr_hr(x, a, b, K)
        f = my_f_0(r, gr, hr)

    x_mid = (x_low + x_high) / 2
    r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
    f_mid = my_f_0(r, gr, hr)
    while not np.allclose(f_mid, (f_asterisk + delta)):
        if f_mid > f_asterisk + delta:
            x_high = x_mid
        else:
            x_low = x_mid

        x_mid = (x_low + x_high) / 2
        r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
        f_mid = my_f_0(r, gr, hr)

    return x_mid
```

```python
def plot_barrier_method_convergence_fig(m, n, mu, rand_seed):
    """
    绘制 mu 的收敛图
    :param m:
    :param n:
    :param rand_seed:
    :return:
    """
    np.random.seed(rand_seed)

    plt.figure(figsize=(12, 6))

    K = [n] * (m + 1)
    L = 0
    f_asterisk = 0

    a, b, beta, r, g_r, h_r, x_asterisk = get_model_parameters(n, m, K, L, f_asterisk)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1e-3

    ax1 = plt.subplot(2, 1, 1)
    ax1_twin = ax1.twinx()

    ax2 = plt.subplot(2, 1, 2)
    ax2_twin = ax2.twinx()

    t0 = 1

    duality_gap_delta = 100
    x0 = get_feasible_start_with_duality_gap(a, b, K, x_asterisk, f_asterisk, duality_gap_delta)
    r_x0, gr_x0, hr_x0 = my_get_r_gr_hr(x0, a, b, K)
    f_x0 = my_f_0(r_x0, gr_x0, hr_x0)

    t = t0
    x = x0

    n_iters = [0]
    f0_list = [f_x0]
    f_t_list = [[my_f(t, r_x0, gr_x0, hr_x0) / t]]
    total_iter = 0
    decrement_list = []
    while True:
        xt, n_iter, fx, decrement, ts = centering_step(x, epsilon, t, a, b, K, alpha, beta)

        # 保存中间统计信息
        f_t_list.append((np.array(fx) / t).tolist())
        decrement_list.append(decrement)
        total_iter = total_iter + n_iter
        n_iters.append(total_iter)
        n_iters.append(total_iter)

        args = my_get_r_gr_hr(x, a, b, K)

        # 保存中间统计信息
        f0_list.append(my_f_0(*args))
        args = my_get_r_gr_hr(xt, a, b, K)
        f0_list.append(my_f_0(*args))

        x = xt

        if m / t < duality_gap_epsilon:
            break
        else:
            t = mu * t

    r, gr, hr = my_get_r_gr_hr(x, a, b, K)

    print('信息: |x0-x_asterisk|={}'.format(np.linalg.norm(x0 - x_asterisk)))
    print('信息: |xt-x_asterisk|={}'.format(np.linalg.norm(xt - x_asterisk)))

    print('信息: f0={}'.format(f_x0))
    print('信息: f_asterisk={}'.format(f_asterisk))
    print('信息: ft={}'.format(my_f_0(r, gr, hr)))

    zera = 1e-14
    ax1.semilogy(n_iters, np.abs(np.array(f0_list) - f_asterisk) + zera, color='black', linestyle='dashed', fillstyle='none', marker='x', label=r'$f_0(x)-f_0^*$')
    ax1.legend(loc=4)

    all_fx_scaled = np.array([x for y in f_t_list for x in y])
    ax1_twin.plot(all_fx_scaled - f_asterisk + zera, color='blue', linestyle='solid', fillstyle='none', marker='+', label=r'$f_0(x)+\phi(x)/(\mu^kt)-f_0^*$')
    ax1.set_xlim(0, len(all_fx_scaled) + 5)
    ax1_twin.set_xlim(0, len(all_fx_scaled) + 5)
    ax1_twin.legend(loc=1)
    ax1.grid()
    ax1.set_ylabel(r'$f_0(x)-f_0^*$')
    ax1_twin.set_ylabel(r'$f_0(x)+\phi(x)/(\mu^kt)-f_0^*$')
    ax1.set_title('几何规划, n={}, m={}'.format(n, m))

    all_decrement = np.array([x for y in decrement_list for x in y])
    ax2.semilogy(n_iters, np.abs(np.array(f0_list) - f_asterisk) + zera, color='black', linestyle='dashed', fillstyle='none', marker='x', label=r'$f_0(x)-f_0^*$')
    ax2.legend(loc=4)
    ax2_twin.semilogy(range(1, len(all_decrement) + 1), all_decrement, color='blue', linestyle='solid', fillstyle='none', marker='+', label=r'$\lambda^2$')
    ax2.set_xlim(0, len(all_fx_scaled) + 5)
    ax2_twin.set_xlim(0, len(all_fx_scaled) + 5)
    ax2_twin.legend(loc=1)
    ax2.grid()
    ax2.set_xlabel('迭代次数')
    ax2.set_ylabel(r'$f_0(x)-f_0^*$')
    ax2_twin.set_ylabel(r'$\lambda^2$')

    plt.show()
```

```python
if __name__ == "__main__":
    m = 20
    n = 10
    mu = 10
    plot_barrier_method_convergence_fig(m=m, n=n, mu=mu, rand_seed=2)
```

信息: 迭代次数=1, 递减量=622.3073762433676, s=0.0625
信息: 迭代次数=2, 递减量=119.44285156551021, s=0.25
信息: 迭代次数=3, 递减量=0.8410680428184922, s=1
信息: 迭代次数=4, 递减量=0.03960465123765551, s=1
信息: 迭代次数=5, 递减量=0.00011321685087679123, s=1
信息: 迭代次数=6, 递减量=9.521967497477803e-10
信息: 迭代次数=1, 递减量=1409.0790213898867, s=0.0625
信息: 迭代次数=2, 递减量=48.18549478439091, s=0.5
信息: 迭代次数=3, 递减量=3.059840620516933, s=1
信息: 迭代次数=4, 递减量=0.015515724071014661, s=1
信息: 迭代次数=5, 递减量=8.499217182746641e-06
信息: 迭代次数=1, 递减量=50.88643090195252, s=1
信息: 迭代次数=2, 递减量=6.039892988188232, s=1
信息: 迭代次数=3, 递减量=1.9456182435763265, s=1
信息: 迭代次数=4, 递减量=0.6844213414152276, s=1
信息: 迭代次数=5, 递减量=0.04667213685690415, s=1
信息: 迭代次数=6, 递减量=0.0001121403957059694, s=1
信息: 迭代次数=7, 递减量=5.618819588477345e-10
信息: 迭代次数=1, 递减量=34.447409126778254, s=1
信息: 迭代次数=2, 递减量=1.1319836612214447, s=1
信息: 迭代次数=3, 递减量=0.013508562173816963, s=1
信息: 迭代次数=4, 递减量=1.8839692822002204e-06
信息: 迭代次数=1, 递减量=27.347935126001616, s=1
信息: 迭代次数=2, 递减量=0.30531781853766027, s=1
信息: 迭代次数=3, 递减量=0.0007559580645896529, s=1
信息: 迭代次数=4, 递减量=7.607438830683584e-09
信息: 迭代次数=1, 递减量=11.996315439621547, s=1
信息: 迭代次数=2, 递减量=0.0069412652541764736, s=1
信息: 迭代次数=3, 递减量=8.570447377112234e-08
信息: |x0-x_asterisk|=13.522296890234323
信息: |xt-x_asterisk|=0.41396557061040923
信息: f0=100.00021655090885
信息: f_asterisk=0
信息: ft=1.6746570694342076e-06

## 几何规划，n=10，m=20

![](img/b015cc96619af130165835e8cb024601_359_0.png)

## 第11.3.2节_示例_图11.6_NL42

2022年5月18日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/19/2022
# version ='1.0'
```

## 1 演示：求解几何规划中障碍法收敛性的进一步实验

在《凸优化》（2004版）一书中，讨论了一种使用障碍法求解几何规划的算法。凸形式的几何规划问题为

最小化 $f_0(x) = \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right)$
约束条件 $f_i(x) = \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right) \leq 0 \quad i = 1, ..., m$

其中 $x \in \mathbf{R}^n$。

在讨论中，分析了求解问题所需的总牛顿步数随参数 $\mu$ 的变化情况，并且从教科书图11.6可以看出，$\mu$ 越大，收敛速度似乎越快。

然而，收敛速度与最优点处的**有效约束数量**（记为 $L$）之间的关系并未被讨论。在本演示中，我们设计了进一步的实验，以可视化收敛速度与不同 $L$ 值之间的关系。

以下是实验结果，针对一个 $n = 50, m = 100, K_i = n = 50, i = 0, ..., m$ 的几何规划问题，展示了不同有效约束数量（即 $L$）下的情况。

```python
import numpy as np
import matplotlib.pyplot as plt
```

$f_0(x) = \log(r_0)$

$\nabla f_0(x) = \frac{\nabla r_0}{r_0}$

$\nabla^2 f_0(x) = \frac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \frac{1}{r_0}\nabla^2 r_0$

```python
[3]: def my_f_0(r, g_r, h_r):
    """
    $f_0(x)=\log(r_0)$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.log(r[0])

def my_f_0_feasible(r, g_r, h_r):
    return True

def my_gradient_f_0(r, g_r, h_r):
    """
    $\nabla f_0(x)=\dfrac{\nabla r_0}{r_0}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return g_r[0] / r[0]

def my_hessian_f_0(r, g_r, h_r):
    """
    $\nabla^2 f_0(x) = \dfrac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \dfrac{1}{r_0}\nabla^2 r_0$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    hessian = (-1) / (r[0] ** 2) * (g_r[0] @ g_r[0].T) + 1 / r[0] * h_r[0]

    if not np.all(np.linalg.eigvals(hessian) > 0):
        if not np.allclose(np.min(np.linalg.eigvals(hessian)), 0):
            raise RuntimeError('the hessian of f0 should be semi positive.')
    return hessian
```

$\phi(x) = -\sum_{i=1}^{m} \log(-\log(r_i))$

要求 $\log(r_i) < 0$

$\nabla \phi(x) = -\sum_{i=1}^{m} \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla r_i$

$\nabla^2 \phi(x) = -\sum_{i=1}^{m} \{ -\frac{1+\log(r_i)}{r_i^2(\log(r_i))^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{\log(r_i)} \frac{1}{r_i} \nabla^2 r_i \}$

```python
[4]: def my_phi(r, g_r, h_r):
    """
    $\phi(x) = -\displaystyle{\sum_{i=1}^{m} \log(-\log(r_i))}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    s = 0
    for i in range(1, m + 1):
        s -= np.log(-np.log(r[i]))
    return s
```

```python
def my_phi_feasible(r, g_r, h_r):
    """
    要求 $\log(r_i)<0$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.all(np.log(r[1:]) < 0)
```

```python
def my_gradient_phi(r, g_r, h_r):
    """
    $\nabla \phi(x) = -\displaystyle{\sum_{i=1}^{m} \dfrac{1}{\log(r_i)} \dfrac{1}{r_i} \nabla r_i}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    gradient = -1 * (1 / (np.log(r[1]))) * (1 / r[1]) * g_r[1]
    for i in range(2, m + 1):
        gradient += -1 * (1 / (-np.log(r[i]))) * (-1 / r[i] * g_r[i])
    return gradient
```

```python
def my_hessian_phi(r, g_r, h_r):
    """
    $\nabla^2 \phi(x) = \displaystyle{\sum_{i=1}^m} \{-\dfrac{1+\log(r_i)}{r_i^2(\log(r_i))^2}(\nabla r_i)(\nabla r_i)^T + \dfrac{1}{\log(r_i)}\dfrac{1}{r_i}\nabla^2 r_i\}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    m = len(r) - 1
    hessian = -1 * (-1 * (1 + np.log(r[1])) / ((r[1] ** 2) * (np.log(r[1])) ** 2) * (g_r[1] @ g_r[1].T) + 1 / np.log(r[1]) * 1 / r[1] * h_r[1])
    for i in range(2, m + 1):
        hessian += -1 * (-1 * (1 + np.log(r[i])) / ((r[i] ** 2) * (np.log(r[i])) ** 2) * (g_r[i] @ g_r[i].T) + 1 / np.log(r[i]) * 1 / r[i] * h_r[i])
    return hessian
```

$f(x) = tf_0(x) + \phi(x)$
$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$
$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
[5]: def my_f(t, r, g_r, h_r):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_f_0(r, g_r, h_r) + my_phi(r, g_r, h_r)
```

```python
def my_f_feasible(t, r, g_r, h_r):
    """
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return my_f_0_feasible(r, g_r, h_r) and my_phi_feasible(r, g_r, h_r)

def my_gradient_f(t, r, g_r, h_r):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_gradient_f_0(r, g_r, h_r) + my_gradient_phi(r, g_r, h_r)

def my_hessian_f(t, r, g_r, h_r):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param t:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return t * my_hessian_f_0(r, g_r, h_r) + my_hessian_phi(r, g_r, h_r)
```

关于 $(r,g_r,h_r)$ 的含义，请参考讲义。对于每个 $x$，$(r,g_r,h_r)$ 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。

```python
[6]: def my_get_r_gr_hr(x, a, b, K):
    """
    关于 ($r, g_r, h_r$) 的含义，请参考讲义。
    对于每个 $a$，($r, g_r, h_r$) 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。
    :param x:
    :param a:
    :param b:
    :param K:
    :return:
    """
    K_max = np.max(K)
    m = len(a) - 1
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max))
    for i in range(m + 1):
        for k in range(K[i]):
            beta[i][k] = np.exp(a[i][k].T @ x + b[i][k])

        r[i] = beta[i][0]
        for k in range(1, K[i]):
            r[i] += beta[i][k]

        g_r[i] = beta[i][0] * a[i][0]
        for k in range(1, K[i]):
            g_r[i] += beta[i][k] * a[i][k]

        h_r[i] = beta[i][0] * (a[i][0] @ a[i][0].T)
        for k in range(1, K[i]):
            h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

    return r, g_r, h_r
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
[7]: def my_newton_step_decrement(args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param args:
    :return:
    """
    gradient = my_gradient_f(*args)
    hessian = my_hessian_f(*args)
    hessian_inv = np.linalg.inv(hessian)
    x_nt = -1 * hessian_inv @ gradient
    decrement = -1 * gradient.T @ x_nt
    return x_nt, decrement.item()
```

回溯线搜索的实现，参见教科书中的算法9.2

```python
[8]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, a, b, K, args):
    """
    回溯线搜索的实现，参见教科书中的算法9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param a:
    :param b:
    :param K:
    :param args:
    :return:
    """
    s = 1
    t = args[0]

    next_x = x + s * delta_x
    next_r, next_gr, next_hr = my_get_r_gr_hr(next_x, a, b, K)
    next_args = (t, next_r, next_gr, next_hr)

    while (not my_f_feasible(*next_args)) \
            or f(*next_args) > f(*args) + alpha * s * ((df(*args).T @ delta_x).item()):
        s = beta * s
        next_x = x + s * delta_x
        next_r, next_gr, next_hr = my_get_r_gr_hr(next_x, a, b, K)
        next_args = (t, next_r, next_gr, next_hr)
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。

```python
[9]: def centering_step(x0, epsilon, t, a, b, K, alpha, beta):
    """
    中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。
    :param x0:
    :param epsilon:
    :param t:
    :param a:
    :param b:
    :param K:
    :param alpha:
    :param beta:
    :return:
    """
    x = x0
    r0, g_r0, h_r0 = my_get_r_gr_hr(x0, a, b, K)
    args = (t, r0, g_r0, h_r0)

    x_nt, decrement = my_newton_step_decrement(args)
```

## 1. 纠正明显的OCR错误

- **形近字混淆**：无明显错误。
- **标点错误**：无明显错误。
- **数字/字母误判**：无明显错误。

## 2. 合并跨页段落

原始文本中的代码块和注释是连续的，但被分页符 `[PAGE X]` 分隔。在合并时，需要将这些连续的代码块和注释连接起来，并移除分页标记。

## 3. 识别标题和列表项

- **标题**：根据语义和缩进特征，识别出以下标题：
  - `## 1. 纠正明显的OCR错误`
  - `## 2. 合并跨页段落`
  - `## 3. 识别标题和列表项`
  - `## 4. 恢复正常的段落缩进`
  - `## 5. 如果出现表格样式的文本，请将其转换为Markdown表格`
- **列表项**：无明显的列表项。

## 4. 恢复正常的段落缩进

- 代码块保持原样，不进行缩进调整。
- 注释和说明性文字使用空行分隔不同段落。

## 5. 表格转换

- 原始文本中没有表格样式的文本。

## 最终处理后的文本

```
fx = []
sx = []
decrements = []
fx.append(my_f(*args))
decrements.append(decrement)

iteration = 1  # a Newton iteration has been executed
while decrement / 2 > epsilon:

    s = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, a, b, K, args)
    #print(r'Info: iteration={}, decrement={}, s={}'.format(iteration, decrement, s))
    sx.append(s)

    x_next = x + s * x_nt
    x = x_next
    next_r, next_gr, next_hr = my_get_r_gr_hr(x_next, a, b, K)
    args = (t, next_r, next_gr, next_hr)
    x_nt, decrement = my_newton_step_decrement(args)

    fx.append(my_f(*args))
    decrements.append(decrement)

    iteration = iteration + 1

#print(r'Info: iteration={}, decrement={}'.format(iteration, decrement))
n_iter = iteration
xt = x
return xt, n_iter, fx, decrements, sx
```

给定 n, m, K, l，生成模型参数 a, b，其最优值为 f_asterisk
参考讲义中的算法-1

```
[10]: def get_model_parameters(n, m, K, L, f_asterisk):
    """
    Given n, m, K, L
    Generate model parameter, a, b, with optimal value f_asterisk
    Refer to Algorithm-1 in the lecture note
    :param n:
    :param m:
    :param K:
    :param L:
    :param f_asterisk:
    :return:
    """
    num_zero_lambda = m-L
    lambda_ = np.random.rand(m + 1)
    if num_zero_lambda > 0:
        lambda_[1: num_zero_lambda + 1] = 0

    K_max = np.max(K)
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max, 1))

    a = [[]] * (m + 1)
    b = [[]] * (m + 1)

    x_asterisk = np.random.rand(n, 1)
    for i in range(1, m + 1):
        if lambda_[i] != 0:
            r[i] = 1
        else:
            r[i] = np.random.sample()

        eta_i_tmp = np.random.rand(K[i], 1)
        sum_tmp = np.sum(eta_i_tmp)
        beta[i] = r[i] * eta_i_tmp / sum_tmp
        if not np.allclose(np.sum(beta[i]), r[i]):
            raise RuntimeError('sum of beta_i,k should be r[i]')

        a[i] = [[]] * K[i]
        b[i] = [[]] * K[i]

        for k in range(K[i]):
            a[i][k] = np.random.rand(n, 1)
            b[i][k] = np.log(beta[i][k]) - (a[i][k].T @ x_asterisk).item()
            g_r[i] += beta[i][k] * a[i][k]

        if not np.allclose(np.sum([np.exp(a[i][k].T @ x_asterisk + b[i][k]) for k in range(K[i])]), r[i]):
            raise RuntimeError('sum of exp(a[i][k]x_p + b[i][k]) should be r[i].')

    theta = np.zeros((n, 1))
    for i in range(1, m + 1):
        theta = theta - lambda_[i] / r[i] * g_r[i]

    r[0] = np.exp(f_asterisk)
    eta_tmp = np.random.rand(K[0], 1)
    sum_tmp = np.sum(eta_tmp)
    eta = eta_tmp / sum_tmp
    beta[0] = r[0] * eta

    a[0] = [[]] * K[0]
    b[0] = [[]] * K[0]
    a[0][0] = theta / eta[0]
    for k in range(1, K[0]):
        a[0][k] = np.random.rand(n, 1)
        b[0][k] = np.log(beta[0][k]) - (a[0][k].T @ x_asterisk).item()
        a[0][0] -= (eta[k] * a[0][k]) / eta[0]

    b[0][0] = np.log(beta[0][0]) - (a[0][0].T @ x_asterisk).item()

    g_r[0] = np.zeros((n, 1))
    for k in range(K[0]):
        g_r[0] += beta[0][k] * a[0][k]

    for i in range(m + 1):
        h_r[i] = np.zeros((n, n))
        for k in range(K[i]):
            h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

    if not np.allclose(np.log(np.sum([np.exp(a[0][k].T @ x_asterisk + b[0][k]) for k in range(K[0])])), f_asterisk):
        raise RuntimeError('The optimal value should be p^asterisk={}'.format(f_asterisk))

    for i in range(m + 1):
        sum_tmp = np.zeros((n, 1))
        for k in range(K[i]):
            sum_tmp += beta[i][k] * a[i][k]
        if not np.allclose(sum_tmp, g_r[i]):
            raise RuntimeError(r'Something wrong in calculation of $\nabla$ gamma')

        if i != 0:
            if not np.allclose(lambda_[i] * np.log(r[i]), 0):
                raise RuntimeError(r'the optimal condition $\lambda_i\log(r_i)$=0 is not satisfied.')

    grad = 1 / r[0] * g_r[0]
    for i in range(1, m + 1):
        grad += lambda_[i] / r[i] * g_r[i]

    if not np.allclose(grad, np.zeros((n, 1))):
        raise RuntimeError(r'the $\dfrac{\nabla r_0}{r_0} + \displaystyle{\sum_{i=1}^m\lambda_i \dfrac{\nabla r_i}{r_i}} = 0$ optimal condition 1 is not satisfied.')

    return a, b, beta, r, g_r, h_r, x_asterisk
```

```
[11]: def get_feasible_start_at_zeros(xp):
    """
    x=0 is always a string feasible point
    :param xp:
    :return:
    """
    return np.zeros(xp.shape)
```

给定 x_asterisk, f_asterisk，寻找一个对偶间隙等于 delta 的起始点
参考讲义中的算法-1

```
[12]: def get_feasible_start_with_duality_gap(a, b, K, x_asterisk, f_asterisk, delta):
    """
    Given x_asterisk, f_asterisk, to find a start point with a duality gap equal to delta
    Refer to Algorithm-1 in the lecture note
    :param a:
    :param b:
    :param K:
    :param x_asterisk:
    :param f_asterisk:
    :param delta:
    :return:
    """
    zeros = get_feasible_start_at_zeros(x_asterisk)
    r_zeros, gr_zeros, hr_zeros = my_get_r_gr_hr(zeros, a, b, K)
    f = my_f_0(r_zeros, gr_zeros, hr_zeros)
    x_low = x_asterisk
    x_high = zeros
    x = -x_asterisk
    while f < (f_asterisk + delta):
        x_low = x_high
        x = 2 * x
        x_high = x
        r, gr, hr = my_get_r_gr_hr(x, a, b, K)
        f = my_f_0(r, gr, hr)

    x_mid = (x_low + x_high) / 2
    r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
    f_mid = my_f_0(r, gr, hr)
    while not np.allclose(f_mid, (f_asterisk + delta)):
        if f_mid > f_asterisk + delta:
            x_high = x_mid
        else:
            x_low = x_mid

        x_mid = (x_low + x_high) / 2
        r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
        f_mid = my_f_0(r, gr, hr)

    return x_mid
```

```
[13]: def plot_barrier_method_convergence_vs_num_active_constraints(m, n, L, seed):
    """
    Plot the convergence figure versus different value of L (i.e., the number of active constraints at the optimal point)
    :param m:
    :param n:
    :param L:
    :param seed:
    :return:
    """
    np.random.seed(seed)

    plt.figure(figsize=(12, 6))

    K = [n] * (m + 1)
    f_asterisk = 0

    a, b, beta, r, g_r, h_r, x_asterisk = get_model_parameters(n, m, K, L, f_asterisk)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1e-3

    ax1 = plt.subplot(2, 1, 1)
    ax1_twin = ax1.twinx()

    ax2 = plt.subplot(2, 1, 2)
    ax2_twin = ax2.twinx()

    t0 = 1

    duality_gap_delta = 100
    x0 = get_feasible_start_with_duality_gap(a, b, K, x_asterisk, f_asterisk, duality_gap_delta)
    r_x0, gr_x0, hr_x0 = my_get_r_gr_hr(x0, a, b, K)
    f_x0 = my_f_0(r_x0, gr_x0, hr_x0)

    mus = [2, 50, 150]
    colors = ['orange', 'purple', 'green']
    max_iteration = 0
    for mu_i, mu in enumerate(mus):
        t = t0
        x = x0.copy()

        iteration_counter = 0
        f0_x_all = []
        decrement_all = []
        step_t_all = []
        iteration_index_vs_fx = []
        iteration_index_vs_decrement = []
        iteration_index_vs_step_t = []
        while True:
            xt, n_iter, fx, decrement, ts = centering_step(x, epsilon, t, a, b, K, alpha, beta)

            # save the intermediate statistics
            args = my_get_r_gr_hr(x, a, b, K)
            f0_x_all = f0_x_all + [my_f_0(*args)] * n_iter
            decrement_all.append(decrement)
            step_t_all.append(ts)
            iteration_index_vs_decrement = iteration_index_vs_decrement + [x for x in range(iteration_counter, iteration_counter + n_iter)]
            iteration_index_vs_fx = iteration_index_vs_fx + [x for x in range(iteration_counter, iteration_counter + n_iter)]
            iteration_index_vs_step_t = iteration_index_vs_step_t + [x for x in range(iteration_counter + 1, iteration_counter + n_iter)]
            iteration_counter = iteration_counter + n_iter - 1
            x = xt

            if m / t < duality_gap_epsilon:
                args = my_get_r_gr_hr(xt, a, b, K)
                iteration_index_vs_fx.append(max(iteration_index_vs_fx))
                f0_x_all.append(my_f_0(*args))
                break
            else:
                t = mu * t

        r, gr, hr = my_get_r_gr_hr(x, a, b, K)

        #print('Info: |x0-x_asterisk|={}'.format(np.linalg.norm(x0 - x_asterisk)))
        #print('Info: |xt-x_asterisk|={}'.format(np.linalg.norm(xt - x_asterisk)))

        #print('Info: f0={}'.format(f_x0))
        #print('Info: f_asterisk={}'.format(f_asterisk))
        #print('Info: ft={}'.format(my_f_0(r, gr, hr)))

        zera = 1e-14

        all_decrement = np.array([x for y in decrement_all for x in y])
        ax1.semilogy(iteration_index_vs_fx, np.abs(np.array(f0_x_all) - f_asterisk) + zera, color=colors[mu_i],
                     linestyle='solid', fillstyle='none', marker='+',
                     label=r'$f_0(x)-f_0^*(\mu={})$'.format(mu))

        ax1_twin.semilogy(iteration_index_vs_decrement, all_decrement, color=colors[mu_i], linestyle='dashed',
                          fillstyle='none', marker='x',
                          label=r'$\lambda^2(\mu={})$'.format(mu))

        all_ts = np.array([x for y in step_t_all for x in y])
        ax2.semilogy(iteration_index_vs_fx, np.abs(np.array(f0_x_all) - f_asterisk) + zera, color=colors[mu_i],
                     linestyle='solid', fillstyle='none', marker='+',
                     label=r'$f_0(x)-f_0^*(\mu={})$'.format(mu))

        ax2_twin.plot(iteration_index_vs_step_t, all_ts, color=colors[mu_i], linestyle='dashed', fillstyle='none',
                      marker='x',
                      label=r'backtracking line search step: t$(\mu={})$'.format(mu))

        max_iteration = max(max_iteration, max(iteration_index_vs_fx))

        ax1.legend(loc=4)
        ax1.set_xlim(0, max_iteration + 5)
        ax1_twin.set_xlim(0, max_iteration + 5)
        ax1_twin.legend(loc=1)
        ax1.grid()
        ax1.set_xlabel('iteration')
        ax1.set_ylabel(r'$f_0(x)-f_0^*$')
        ax1_twin.set_ylabel(r'$\lambda^2$')
        ax1.set_title('geometric programing, n={},m={},K={},L={}'.format(n, m, K[0], L))

        ax2.legend(loc=4)
```

## 第11.3.2节 示例 图11.7 图11.8 NL43

2022年5月18日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/22/2022
# version ='1.0'
```

## 1 演示：使用内点法求解一族标准形式线性规划问题

在《凸优化》（2004版）一书中讨论了一族标准形式的线性规划问题，以探究所需牛顿步数与问题维度（即 $m$）的函数关系：

$$\begin{aligned} \text{最小化} \quad & c^T x \\ \text{约束条件} \quad & Ax = b \\ & x \succeq 0 \end{aligned}$$

其中 $A \in R^{m \times n}$，$n = 2m$，且 $rank(A) = m$。

生成参数 $(A, b, c)$ 和初始点 $x_0$ 的方法已在文献 [?] 中提供，此处重复说明。

### 1.0.1 生成参数 $(A, b, c)$ 和初始点 $x_0$ 的方法

1.  令 $A = [a_{i,j}]$，其中 $a_{i,j} \in \mathbf{N}(0, 1)$，即均值为零、方差为一的正态分布。
2.  令 $x^* = [x^*_j]$，其中 $x^*_j \in \mathbf{U}(0, 1)$，即0到1之间的均匀分布。
3.  令 $b \leftarrow Ax^*$。
4.  令 $\nu = [\nu_i]$，其中 $\nu_i \in \mathbf{N}(0, 1)$。
5.  令 $\lambda = [\lambda_j]$，其中 $\lambda_j \in \mathbf{U}(0, 1)$。
6.  令 $c = A^T \nu + \lambda$。
7.  使用 $t = 1$ 和初始点 $x^*$ 运行一次中心化步骤，得到中心路径上 $t = 1$ 且对偶间隙 $= m$ 的起始点 $x_0$。

这样，

$$c^T x^* = \lambda^T x^* + \nu^T (Ax^*) = \lambda^T x^* + \nu^T b$$

其中 $x^* \in \{x | Ax = b, x \succeq 0\}$。最优性条件得到满足，因此 $x^*$ 是一个最优解。

由于 $\lambda \succeq 0$ 且 $x^* \succeq 0$，$c^T x^*$ 的下界为 $\nu^T b$。

然而，上述方法未考虑线性规划解是否唯一，以及内点法的数值实现是否稳健。最优解的稳健性和唯一性将为验证Python中内点法的实现提供更多便利。

如果 $x^*$ 是公式1中线性规划问题的唯一可达最优点，将其表示为（忽略零元素的排序）：

$$x^* = \begin{bmatrix} \vec{0}_l \\ \vec{\theta}_{n-l} \end{bmatrix}$$

其中 $\vec{\theta}_{n-l} \succ 0$，$0 \le l \le n$。令 $A = [A_{1,l}; A_{2,n-l}]$，则 $Ax^* = b$ 变为 $A_{2,n-l}\vec{\theta}_{n-l} = b$。如果 $n - l > m$，那么在 $A_{2,n-l}$ 的零空间中，围绕 $\vec{\theta}_{n-l}$ 的一个维度为 $n - l - m$ 的小球也是 $Ax = b$ 的可行解。除非 $c$ 与该小球正交，否则 $x^*$ 不会是最优解。如果 $c$ 与该小球正交，那么该小球内的任何点也是最优解，这与 $x^*$ 是唯一的假设相矛盾。

因此，要获得唯一的最优点，需要满足：

$$n - l \le m \quad \text{即} \quad l \ge n - m$$

在本演示中，使用一种改进的算法来构造线性规划参数 $A, b, c$，使得可行集 $\{x|Ax = b, x \succeq 0\}$ 有界，并且公式1中的线性规划问题有下界。有界性的原因将在下文解释：

在算法中，$c$ 被选择为：

$$c = A^T \nu + \lambda$$

因此，

$$c^T x = \lambda^T x + \nu^T b$$

其下界为 $\nu^T b$。然而，由于数值量化误差，$c$ 可能会受到一个随机误差 $\sigma$ 的影响，即：

$$c = \lambda^T + A^T \nu + \sigma$$

那么，

$$c^T x = \lambda^T x + \mu^T b + \sigma x$$

其中 $\sigma$ 是一个在任何可能方向上的小随机误差向量。如果 $x \in \{x|Ax = b, x \succeq 0\}$ 是无界的，那么 $\sigma x$ 也可能在某些概率下无界，导致线性规划问题收敛失败（注意，收敛失败的概率取决于 $\sigma$ 和 $x$ 的方向）。为了防止这种风险，构造 $A$ 的方式使得 $\{x|Ax = b, x \succeq 0\}$ 有界。

### 1.0.2 一种改进的生成参数 $(A, b, c)$ 和初始点 $x_0$ 的方法，具有唯一最优点和有界可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$

1.  输入：$n - m \le l \le m$ 和 $l$（因为，对于唯一最优点，要求 $n - m \le l \le n$；对于有界可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$，要求 $l \le m$（将在后续步骤中看到））
2.  生成 $x^* = \begin{bmatrix} \vec{0}_l \\ \vec{\theta}_{n-l} \end{bmatrix}$，其中 $\vec{\theta}_{n-l} \in \mathbf{U}[0, 1]^{n-l}$
3.  生成 $\lambda = \begin{bmatrix} \vec{\zeta}_l \\ \vec{0}_{n-l} \end{bmatrix}$，其中 $\vec{\zeta}_l \in \mathbf{U}[0, 1]^l$
4.  对于 $\{i \text{ 从 } 1 \text{ 到 } n - l\}$
    - 令 $d_i \leftarrow \begin{bmatrix} \vec{\xi}_{l,i} (\in \mathbf{U}(0, 1)^l) \\ \vec{0}_{i-1} \\ -0.5 * x^*[l+i] \\ \vec{0}_{n-l-i} \end{bmatrix}$
    - 令 $x_{e,i} \leftarrow x^* + d_i$
5.  结束循环
6.  这样，$\{d_i\}, i = 1, ..., n - l$ 是线性无关的；并且 $\{x|x^* + \sum_{i=1}^{n-l} w_i d_i \succeq 0\}$ 是有界的（至少满足 $-\frac{2(n-l)}{\min(\xi_{l,i})} \leq w_i \leq 2$）
7.  令 $B = [d_1, d_2, ..., d_{n-l}]$，并计算满足 $N_B \times B = \vec{0}_{l \times (n-l)}$ 的 $N_B$，即 $\mathcal{R}(B) \perp \mathcal{R}(N_B^T)$，或 $\mathcal{R}(B) = \mathcal{N}(N_B)$
8.  从 $N_B$ 中选择 $l$ 个行向量，再加上任意其他 $m - l$ 个（要求 $m \geq l$）线性无关的行向量（记为 $D$），创建秩为 $m$ 的 $A = \begin{bmatrix} N_B \\ D \end{bmatrix}$。这样，$Ad_i = 0, i = 1, 2, ..., n - l$，并且 $A$ 的零空间 $\mathcal{N}(A)$ 将满足：

$$\mathcal{N}(A) \subseteq \mathcal{N}(N_B) = \mathcal{R}(B) = \{x|x = \sum_{i=1}^{n-l} w_i d_i\}$$

（$\mathcal{N}(A) \subseteq \mathcal{N}(N_B)$ 是因为，任何满足 $Ay = 0$ 的 $y$ 也必须满足 $N_B y = 0$）。以 $l = m, n = 2m$ 为例，$A = N_B$，且 $rank(A) = m$。
9.  令 $b \leftarrow Ax^*$
10. 这样，$\{x|Ax = b, x \succeq 0\} = \{x^* + y|Ay = 0, x^* + y \succeq 0\} \subseteq \{x|x^* + \sum_{i=1}^{n-l} w_i d_i \succeq 0\}$ 也是有界的。
11. 令 $x_0 = \frac{1}{n-l} \sum_{i=1}^{n-l} (x_{e,i})$
12. 这样，$x_0 \succeq 0$ 且 $Ax_0 = \frac{1}{n-l} \sum_{i=1}^{n-l} Ax_{e_i} = \frac{1}{n-l} \sum_{i=1}^{n-l} (Ax^* + Ad_i) = b$（由于 $Ax^* = b, Ad_i = 0$）
13. 令 $\nu \leftarrow \mathbf{N}(0, 1)^m$
14. 令 $c \leftarrow \lambda - A^T \nu$

在演示中，令 $n = 2m, l = n - m = m$。

在实验中，为了在 $n$ 大到500时仍能完成三次外层迭代，病态KKT矩阵的阈值为：

$$\kappa(H_{KKT}) \geq 10^{30}$$

注意，在数值实验中，牛顿法中的KKT矩阵为：

$$H_{KKT} = \begin{bmatrix} diag[\frac{1}{x^2}] & A^T \\ A & 0 \end{bmatrix}$$

如果令 $B = (-A)diag[x^2]$，那么，

$$\begin{bmatrix} I_n & 0 \\ B & I_m \end{bmatrix} H_{KKT} \begin{bmatrix} I_n & B^T \\ 0 & I_m \end{bmatrix} = \begin{bmatrix} diag[\frac{1}{x^2}] & 0 \\ 0 & -Adiag[x^2]A^T \end{bmatrix}$$

$H_{KKT}$ 的条件数为：

$$\kappa(H_{KKT}) \approx \frac{max_j\{1/x_j^2\}}{min_j\{a_j^T x_j^2 a_j\}}$$

当 $x$ 趋近于 $x^*$ 时，某些元素 $x_j$ 趋近于零（如果 $l > 0$），上述条件数会很大，导致KKT矩阵病态。

进一步注意，$x_{nt}$ 是从KKT系统计算得出的：

$$(\nabla^2 f)x_{nt} + A^T w = -\nabla f \quad Ax_{nt} = 0$$

或，

$$x_{nt}^T(\nabla^2 f)x_{nt} + (Ax_{nt})^T w = -x_{nt}^T \nabla f$$

理论上，$Ax_{nt} = 0$，然而，由于数值量化误差，$(Ax_{nt})^T w$ 不再为零，并且可能为负，导致 $x_{nt}^T(\nabla^2 f)x_{nt} \neq -x_{nt}^T \nabla f$，甚至更糟的是，$x_{nt}^T \nabla > 0$，即 $x_{nt}$ 不是负梯度方向，而是正梯度方向！在这种情况下，在回溯线搜索中：

$$t = min_k\{t = \beta^k | f(x + tx_{nt}) \leq f(x) + \alpha t x_{nt} \nabla f\}$$

对于某些牛顿迭代，所得步长 $t$ 非常接近0；即所得的 $x$ 以微小步长蹒跚前行，直到再次找到正梯度。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
from scipy.linalg import null_space
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```python
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True
```

```python
ax2.set_xlim(0, max_iteration + 5)
ax1_twin.set_xlim(0, max_iteration + 5)
ax2_twin.legend(loc=1)
ax2.grid()
ax2.set_xlabel('iteration')
ax2.set_ylabel(r'$f_0(x)-f_0^*$')
ax2_twin.set_ylabel(r'step t')
ax2_twin.set_ylim(0, 1.5)

plt.show()
```

```python
if __name__ == "__main__":
    seed = 2
    m = 10
    n = 5
    L = 5
    plot_barrier_method_convergence_vs_num_active_constraints(m, n, L, seed)
```

![](img/b015cc96619af130165835e8cb024601_374_0.png)

def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))

$\phi(x) = -1\sum \log x_i$

$\nabla \phi(x) = \frac{-1}{x}$

$\nabla^2 \phi(x) = \frac{1}{x^2}$

[17]: def my_phi(x, t, A, b, c):
    """
    $\phi(x)=-1\sum \log x_i$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 * np.sum(np.log(x))

def my_phi_feasible(x, t, A, b, c):
    return np.all(x > 0)

def my_gradient_phi(x, t, A, b, c):
    """
    $\nabla \phi(x)=\dfrac{-1}{x}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 / x

def my_hessian_phi(x, t, A, b, c):
    """
    $\nabla^2 \phi(x)=\dfrac{1}{x^2}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.diag(np.squeeze(1 / (x ** 2)))

$f(x) = tf_0(x) + \phi(x)$
$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$
$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

[18]: def my_f(x, t, A, b, c):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_f_0(x, t, A, b, c) + my_phi(x, t, A, b, c)

def my_f_feasible(x, t, A, b, c):
    return my_f_0_feasible(x, t, A, b, c) and my_phi_feasible(x, t, A, b, c)

python
def my_gradient_f(x, t, A, b, c):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)

def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

python
[19]: def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param args:
    :return:
    """
    (t, A, b, c) = args
    (m, n) = A.shape
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = np.block([[hessian, A.T], [A, np.zeros((m, m))]])
    residual = np.block([[gradient], [np.zeros((m, 1))]])
    cond = np.linalg.cond(KKT)
    # 放宽条件数限制，使其在该类线性规划问题中可达 1e30
    # 参考 FlexibleLecture 笔记
    if cond < 1e30:
        x_nt_w = np.linalg.inv(KKT) @ (-1 * residual)
        x_nt = x_nt_w[0: n]
        # w = x_nt_w[n:]
        decrement = x_nt.T @ hessian @ x_nt
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invisible')

回溯线搜索实现，参见教材算法 9.2

[20]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索实现，参见教材算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。

[21]: def centering_step(x0, epsilon, alpha, beta, barrier_t, A, b, c, max_newton_iteration=100):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数
    $\alpha$ 和 $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    x = x0
    args = (barrier_t, A, b, c)
    x_nt, decrement = my_newton_step_decrement(x, args)

    tx = []
    fx = [my_f(x, *args)]
    decrements = [decrement]

    iteration = 1  # 已执行一次牛顿迭代
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        #print(r'Info: iteration={}, decrement={}, t={}'.format(iteration, decrement, t))

        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        tx.append(t)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

        if iteration > max_newton_iteration:
            print('Error: Newton method not converged!')
            break

    #print(r'Info: iteration={}, decrement={}'.format(iteration, decrement))
    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, tx

一种改进的方法，用于生成参数 $(A,b,c)$ 和初始起点 $x_0$，要求具有唯一最优解，且可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$ 有界。

[22]: def get_A_b_c(m, n, l):
    """
    一种改进的方法，用于生成参数 $(A, b, c)$ 和初始起点 $x_0$，
    要求具有唯一最优解，且可行集 $\{x|Ax=b,x\succeq 0,rank(A)=m\}$ 有界。
    :param m:
    :param n:
    :param l:
    :return:
    """
    if n != 2*m:
        raise RuntimeError('currently only support n = 2m scenarios')

    x_asterisk = np.random.uniform(low=0, high=1, size=(n, 1))
    x_asterisk[0:l] = 0
    lambda_ = np.random.uniform(low=0, high=1, size=(n, 1))
    lambda_[l:] = 0

    B = np.zeros((n, n-l))
    E = np.zeros((n, n-l))
    for li in range(n-l):
        xe = x_asterisk.copy()
        xe[0:l] = np.random.uniform(low=0, high=1, size=(l, 1))
        xe[l+li] = 0.5 * x_asterisk[l+li]  # $x_{e,i}$
        dx = xe - x_asterisk  # $d_i=x_{e,i}-x^*$
        B[:, li] = np.squeeze(dx)
        E[:, li] = np.squeeze(xe)

    x0 = np.reshape(np.average(E, axis=1), (-1, 1))  # $x_0=\dfrac{1}{n-l}\displaystyle{\sum_{i=1}^{n-l}}(x_{e,i})$

    Ns_B = null_space(B.T)
    A = Ns_B[:, 0:m].T  # 如果 n=2m，则只选择前 m 个

    b1 = A @ x0
    b2 = A @ x_asterisk
    if not np.allclose(b1, b2):
        raise RuntimeError('x0, xp should both satisfy Ax = b')
    b = b1

    nu = np.random.normal(loc=0, scale=1, size=(m, 1))
    c = lambda_ - A.T @ nu

    return A, b, c, x_asterisk, x0, nu

绘制障碍法收敛性随 ms 中 m 变化的图

[23]: def plot_barrier_method_convergence(seed, mu, ms):
    """
    绘制障碍法收敛性随 ms 中 m 变化的图
    :param seed:
    :param mu:
    :return:
    """
    plt.figure(figsize=(12, 9))
    ax1 = plt.subplot(3, 1, 1)
    ax1_twin = ax1.twinx()

    ax2 = plt.subplot(3, 1, 2)
    ax2_twin = ax2.twinx()

    ax3 = plt.subplot(3, 1, 3)
    ax3_twin = ax3.twinx()

    m_s = ms
    colors = ['black', 'purple', 'orange', 'magenta']
    markers = ['o', 's', 'v', '<']
    for m_i, m in enumerate(m_s):
        #print('Info: m={}'.format(m))
        color = colors[m_i]
        marker = markers[m_i]
        n = 2 * m
        np.random.seed(seed)
        if m > n:
            raise RuntimeError('it requires m > n')

        l = n-m
        A, b, c, x_asterisk, x0, nu = get_A_b_c(m, n, l)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-5
        duality_gap_epsilon = n * 1e-6

        f0_asterisk = c.T @ x_asterisk
        #print('Info: optimal f0 = {}'.format(f0_asterisk))

        t0 = 1
        t = t0

        # 运行一次中心化步骤，以确保初始点位于 t_0 = 1 的中心路径上
        args = (t, A, b, c)
        xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
        x0 = xt
        t = mu * t

        accumulate_iteration = 0

        dual_gaps = []
        decrements = []
        iteration_index_vs_decrement = []

tx_list = []
f0_x = []
while True:
    args = (t, A, b, c)

    xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

    # 保存中间统计数据
    f0_x = f0_x + [my_f_0(x0, *args)] * n_iter
    tx_list = tx_list + tx
    dual_gaps = dual_gaps + [m / (t / mu)] * n_iter  # 在中心化步骤前保存对偶间隙
    decrements = decrements + decrement
    iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(accumulate_iteration, accumulate_iteration + n_iter)]
    accumulate_iteration = accumulate_iteration + n_iter-1

    x0 = xt
    if m / t < duality_gap_epsilon:
        break
    else:
        t = mu * t

f0_x = f0_x + [my_f_0(x0, *args)]
dual_gaps = dual_gaps + [m / t]

ax1.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], dual_gaps, color=color, linestyle='solid', label='m={}'.format(m))
ax1_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', color=color, linestyle='dotted')
ax1.xaxis.set_minor_locator(MultipleLocator(1))
ax1.xaxis.grid(True, which='both')
ax1.set_xlabel('迭代次数')
ax1.set_ylabel('对偶间隙')
ax1_twin.set_ylabel(r'$\lambda^2$')

ax2.plot(range(1, len(tx_list) + 1), tx_list, marker=marker, fillstyle='none', color=color, linestyle='solid', label='m={}'.format(m))
ax2_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', color=color, linestyle='dotted')
ax2.xaxis.set_minor_locator(MultipleLocator(1))
ax2.xaxis.grid(True, which='both')
ax2.set_xlabel('迭代次数')
ax2.set_ylabel('牛顿步长: t')
ax2_twin.set_ylabel(r'$\lambda^2$')

ax3.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], np.squeeze(np.abs(np.array(f0_x)-f0_asterisk)), color=color, linestyle='dashed', label='m={},fp={:.3f}'.format(m, f0_asterisk.item()))
ax3_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', color=color, linestyle='dotted')
ax3.xaxis.set_minor_locator(MultipleLocator(1))
ax3.xaxis.grid(True, which='both')
ax3.set_xlabel('迭代次数')
ax3.set_ylabel(r'f0-f^*')
ax3_twin.set_ylabel(r'$\lambda^2$')

ax1.legend()
ax2.legend()
ax3.legend()
plt.show()

绘制关于累积迭代次数与 m 的关系图，每个 m 进行 n_dial 次模拟

```
[24]: def plot_accumulate_iteration_vs_m(n_dial, mu, ms):
    """
    绘制关于累积迭代次数与 m 的关系图，每个 m 进行 n_dial 次模拟
    :param n_dial:
    :param mu:
    :param ms:
    :return:
    """
    n_seed = n_dial
    m_s = ms
    num_total_iterations = np.zeros((n_seed, len(m_s)))
    for seed in range(n_seed):
        np.random.seed(seed)

        for m_i, m in enumerate(m_s):

            n = 2 * m
            if m > n:
                raise RuntimeError('it requires m > n')

            l = n-m
            A, b, c, x_asterisk, x0, nu = get_A_b_c(m, n, l)

            alpha = 0.01
            beta = 0.5
            epsilon = 1e-5
            duality_gap_epsilon = n * 1e-6

            f0_asterisk = c.T @ x_asterisk
            #print('[{},{}] optimal f0 = {}'.format(seed, m, f0_asterisk))

            t0 = 1
            t = t0

            # 确保初始点在 t_0 = 1 的中心路径上
            args = (t, A, b, c)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
            x0 = xt
            t = mu * t

            accumulate_iteration = 0

            while True:
                args = (t, A, b, c)
                
                xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
                x0 = xt
                accumulate_iteration = accumulate_iteration + n_iter
                
                if m / t < duality_gap_epsilon:
                    break
                else:
                    t = mu * t

            num_total_iterations[seed][m_i] = accumulate_iteration

    #fid = open('{}.pickle'.format(np.random.random_sample()), 'wb')
    #pickle.dump(num_total_iterations, fid)
    #fid.close()

    avg_num_iter = np.average(num_total_iterations, axis=0)
    std_num_iter = np.std(num_total_iterations, axis=0)
    plt.figure(figsize=(12, 4))
    x = m_s
    y = avg_num_iter
    yerr = std_num_iter

    plt.errorbar(x, y, yerr=yerr, label=r'mean$\pm\sigma$')
    plt.xlabel('m')
    plt.ylabel('牛顿步数')
    plt.legend()
    plt.grid()
    plt.show()
```

```
[25]: if __name__ == "__main__":
    seed = 1
    ms = [5, 50, 100]
    plot_barrier_method_convergence(seed, mu=100, ms=ms)
```

![](img/b015cc96619af130165835e8cb024601_389_0.png)

```
[26]: if __name__ == "__main__":
    ms = [10 * i for i in range(1, 11)]
    plot_accumulate_iteration_vs_m(n_dial=3, mu=100, ms=ms)
```

错误：牛顿方法未收敛！
错误：牛顿方法未收敛！

![](img/b015cc96619af130165835e8cb024601_390_0.png)

# 第11.4.1节_示例11.4_图11.9_NL44

2022年5月18日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/22/2022
# version ='1.0'
```

## 1 演示：关于第一阶段方法比较的进一步实验

在《凸优化》（2004版）一书中，讨论了两种第一阶段方法。第一种是基本方法，即以下形式的不可行度的“最大值”，

$$\begin{aligned} \text{最小化} \quad & s \ \text{约束条件} \quad & f_i(x) \leq s \quad , i = 1, ..., m \ & Ax = b \end{aligned}$$

另一种方法是以下形式的不可行度的“和”，

$$\begin{aligned} \text{最小化} \quad & 1^T s \ \text{约束条件} \quad & f_i(x) \leq s_i \quad , i = 1, ..., m \ & Ax = b \ & s \succeq 0 \end{aligned}$$

在本演示中，将这两种第一阶段方法应用于一个维度为 $m = 1000, n = 50$ 的不可行不等式组 $Ax \preceq b$。

应用这两种方法后，可行性问题等价于以下具有不同 $\tilde{A}, \tilde{b}, \tilde{c}$ 的线性规划问题，

$$\begin{aligned} \text{最小化} \quad & \tilde{c}^T x \ \text{约束条件} \quad & \tilde{A}x \preceq \tilde{b} \end{aligned}$$

其中对于第一种方法，

$$\begin{aligned} \tilde{A} & \leftarrow [A \quad -1_m] \ \tilde{b} & \leftarrow b \ \tilde{c} & \leftarrow \begin{bmatrix} 0_n \ 1 \end{bmatrix} \end{aligned}$$

对于第二种方法，

$$\tilde{A} \leftarrow \begin{bmatrix} A & -\mathbf{I}_m \ 0_{m \times n} & -\mathbf{I}_m \end{bmatrix}$$
$$\tilde{b} \leftarrow \begin{bmatrix} b \ 0_m \ 0_n \ 1_m \end{bmatrix}$$
$$\tilde{c} \leftarrow \begin{bmatrix} b \ 0_m \ 0_n \ 1_m \end{bmatrix}$$

为了构造一组不可行的不等式 $Ax \preceq b$，可以应用择一定理。考虑线性不等式组 $Ax \preceq b$，其强择一不等式组为，

$$\lambda \succeq 0, \quad A^T \lambda = 0, \quad b^T \lambda < 0 \qquad (4)$$

因此，可以生成满足强择一不等式组的 $A, b$。

```
import numpy as np
from scipy.linalg import null_space
import matplotlib.pyplot as plt
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    参考 FlexibleLecture 笔记
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True

def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -1 \sum (\log(b - Ax)$

$\nabla \phi(x) = A^T \frac{1}{b - Ax}$

$\nabla^2 \phi(x) = A^T \left[ diag(\frac{1}{(b - Ax)^2}) \right] A$

```
[4]: def my_phi(x, t, A, b, c):
    """
    $\phi(x)=-1\sum(\log(b-Ax))$
    参考 FlexibleLecture 笔记
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 * np.sum(np.log(b - A @ x))

def my_phi_feasible(x, t, A, b, c):
    return np.all(b - A @ x > 0)

def my_gradient_phi(x, t, A, b, c):
    """
    $\nabla \phi(x)=A^T \dfrac{1}{b-Ax}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return A.T @ (1 / (b - A @ x))
```

## 函数定义

### 梯度计算

```python
def my_gradient_phi(x, t, A, b, c):
    """
    :param A:
    :param b:
    :param c:
    :return:
    """
    g = A.T @ (1 / (b - A @ x))
    return g
```

### 海森矩阵计算

```python
def my_hessian_phi(x, t, A, b, c):
    """
    $\nabla^2 \phi(x)=A^T \left[diag(\dfrac{1}{(b-Ax)^2})\right] A$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    diag = np.diag(np.squeeze((1 / (b - A @ x) ** 2)))
    hessian = A.T @ diag @ A
    return hessian
```

### 目标函数及其导数

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(x, t, A, b, c):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_f_0(x, t, A, b, c) + my_phi(x, t, A, b, c)
```

```python
def my_f_feasible(x, t, A, b, c):
    return my_f_0_feasible(x, t, A, b, c) and my_phi_feasible(x, t, A, b, c)
```

```python
def my_gradient_f(x, t, A, b, c):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)
```

```python
def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)
```

### 牛顿步长计算

牛顿步长的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
def my_newton_step_decrement(x, args):
    """
    Calculation of the Newton step: $\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    (t, A, b, c) = args
    (m, n) = A.shape
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt_w = np.linalg.inv(KKT) @ (-1 * residual)
        x_nt = x_nt_w[0: n]
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')
        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invisible')
```

### 回溯线搜索

回溯线搜索实现，参见教材中的算法 9.2

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    Backtracking line search implementation, see to Algorithm 9.2 in the textbook
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s
```

## 中心化步骤

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。

```python
def centering_step(x0, epsilon, alpha, beta, barrier_t, A, b, c, max_newton_iteration=100):
    """
    The centering step, to compute $x^*(t)$ by minimizing $tf_0 + \phi$, starting from x0, with the parameters,
    $\alpha$, $\beta$ in the backtracking line search method.
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param A:
    :param b:
    :param c:
    :param max_newton_iteration:
    :return:
    """
    x = x0
    args = (barrier_t, A, b, c)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_searching_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]

    iteration = 0
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        #print(r'iteration={}, decrement={}, t={}'.format(iteration, decrement, t))

        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        line_searching_steps.append(t)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

        if iteration > max_newton_iteration:
            print('Error: Newton method not converged!')
            break

    #print(r'iteration={}, decrement={}'.format(iteration, decrement))
    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_searching_steps
```

### 构造不可行不等式组

通过择一定理构造一组不可行的不等式 $Ax \preceq b$

参考 FlexibleLecture 笔记

```python
def get_infeasible_A_b(n, m):
    """
    To construct a set of infeasible set of inequalities $Ax\preceq b$ by the theorems of alternatives
    Refer to FlexibleLecture note
    :param n: the dimension of x in the inequalities $Ax \preceq b$
    :param m:
    :return:
    """
    if m < n:
        raise RuntimeError('Ax<= b with m < n is not supported.')

    lambda_ = np.random.uniform(low=0, high=1, size=(m, 1))
    ns = null_space(lambda_.T)

    A = ns[:, 0:n]
    if not np.allclose(A.T @ lambda_, 0):
        raise RuntimeError('A^T lambda should be zero')

    dial = 0
    while True:
        b = np.random.uniform(low=-1, high=1, size=(m, 1))
        if (lambda_.T @ b).item() < 0:
            break
        else:
            dial += 1
            print('Info: Here is the {}-th dial in getting b satisfying b^T * lambda < 0'.format(dial))

    return A, b
```

### 获取第一阶段模型参数

从不等式 Ax<b 获取第一阶段方法所需的模型参数 A_hat, b_hat, c_hat, xs

```python
def get_A_b_c_xs_hat(A, b, option):
    """
    Get the model parameter A_hat, b_hat, c_hat, xs for the Phase I method from the inequality Ax<b
    :param A:
    :param b:
    :param option: 'max', 'sum'
    :return:
    """
    (m, n) = A.shape
    if option == "max":
        n_hat = n + 1  # additional variable s
        c_hat = np.zeros((n_hat, 1))
        c_hat[-1] = 1
        A_hat = np.block([[A, -np.ones((m, 1))]])
        b_hat = b
        x0 = np.zeros((n, 1))
        s0 = np.max(-b_hat) + 0.1  # plus 0.1 so that Ax <= d + s is feasible at [x0, s0]
        xs0 = np.block([[x0], [s0]])
        if not np.all(A_hat @ xs0 < b_hat):
            raise RuntimeError('it is requiring the start point is strictly feasible!')
        return A_hat, b_hat, c_hat, xs0
    elif option == "sum":
        c_hat = np.block([[np.zeros((n, 1))], [np.ones((m, 1))]])
        A_hat = np.block([[A, -np.eye(m)], [np.zeros(A.shape), -np.eye(m)]])
        b_hat = np.block([[b], [np.zeros((m, 1))]])
        x0 = np.zeros((n, 1))
        s0 = -b + (np.max(np.abs(b)) + 0.1) * np.ones((m, 1))  # so that Ax <= d + s is feasible at x0, s0
        xs0 = np.block([[x0], [s0]])
        if not np.all(A_hat @ xs0 < b_hat):
            raise RuntimeError('it is requiring the start point is strictly feasible!')
        return A_hat, b_hat, c_hat, xs0
    else:
        raise RuntimeError('only max and sum option is supported.')
```

### 绘制比较结果图

绘制图表，比较一组 m 个不可行不等式 $a_i^T x \leq b_i, x \in \mathbb{R}^n$（其中 n=m/2）的 $b_i - a_i^T x$ 分布

```python
def plot_comparison_result_figure(seed, m, mu=100):
    """
    plot the figure comparing the distributions of the inequalities $b_i - a_i^T x$ for
    an infeasible set of m inequalities $a_i^T x \leq b_i, x \in \mathbb{R}^n$, where n=m/2
    :param mu:
    :param m:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 1, 1)
    options = ["max", "sum"]
    for opt_i, option in enumerate(options):
        np.random.seed(seed)

        n = int(m / 2)
        n_hat = n + 1

        A, b = get_infeasible_A_b(n, m)
        A_hat, b_hat, c_hat, xs0 = get_A_b_c_xs_hat(A, b, option)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-5
        duality_gap_epsilon = n_hat * 1e-6

        t0 = 1
        t = t0

        args = (t, A_hat, b_hat, c_hat)
        xs_t, n_iter, f_xs, decrement, t_xs = centering_step(xs0, epsilon, alpha, beta, *args)
        xs_0 = xs_t
        t = mu * t

        accumulate_iteration = 0

        while True:
            args = (t, A_hat, b_hat, c_hat)

            xs_t, n_iter, f_xs, decrement, t_xs = centering_step(xs_0, epsilon, alpha, beta, *args)
            xs_0 = xs_t
            accumulate_iteration = accumulate_iteration + n_iter

            if m / t < duality_gap_epsilon:
                break
            else:
                t = mu * t

        x = xs_0[0:n]
        d = np.squeeze(A @ x - b)
        ds = np.sort(d)
        ax.plot(ds, np.linspace(0, 1, len(d), endpoint=False), label='method={}'.format(option))

    ax.grid()
    ax.legend()
    ax.set_xlabel(r'$a_ix-b_i$')
    ax.set_ylabel('empirical cdf')
    plt.show()
```

### 主程序入口

```python
if __name__ == "__main__":
    plot_comparison_result_figure(seed=1, m=100)
```

## 第11.4.3节 示例 图11.10 图11.11 NL45

2022年5月18日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By  : FlexibleLecture@Linkedin
# Created Date: 1/23/2022
# version ='1.0'
```

## 1 演示：使用基本第一阶段方法求解一类线性可行性问题的进一步实验

在《凸优化》（2004年版）一书中，基本第一阶段方法被应用于一类线性可行性问题，以评估检测可行性所需的牛顿步数，或证明非常接近可行与不可行边界的问题的不可行性。

$$Ax \preceq b + \gamma \Delta b \quad (1)$$

其中 $A \in \mathbf{R}^{m \times n}$，且 $m > n$。根据择一定理，其强对偶形式为

$$\lambda \succeq 0, \quad A^T \lambda = 0, \quad (b + \gamma \Delta b)^T \lambda < 0 \quad (2)$$

问题参数 $A, b, \Delta b$ 在以下算法中构造，使得：

-   若 $\gamma > 0$，则式(2)不可行，因此式(1)可行。
-   若 $\gamma < 0$，则式(2)可行，因此式(1)不可行。

### 1.0.1 生成参数 $(A, b, \Delta b)$ 的步骤

1.  令 $\lambda \in \mathbf{U}(0, 1)^m$
2.  在 $\lambda$ 的零空间 $\mathcal{N}(\lambda)$（其维度为 $m - 1$）中，选择 $n$ 个基向量作为 $A$ 的列向量，使得 $A \in \mathbf{R}^{m \times n}$ 且 $A^T \lambda = 0$
3.  随机选择 $b \in \mathcal{R}(A)$，即对于任意 $y \in \mathbf{R}^n$，有 $b = Ay$。这样，$b \in \mathcal{R}(A) \perp \mathcal{N}(A^T) \ni \lambda$，因此 $b \perp \lambda$，$b^T \lambda = 0$
4.  选择 $\Delta b = Az + \mathbf{1}$，其中 $z$ 为任意 $z \in \mathbf{R}^n$。这样，$\gamma \Delta b^T \lambda = \gamma \mathbf{1}^T \lambda$。当 $\gamma > 0$ 时，式(2)总是不可行；当 $\gamma < 0$ 时，式(1)总是可行。

对于每个 $\gamma$，基本第一阶段方法是求解以下线性规划：

$$\begin{aligned} \text{minimize} \quad & s \ \text{subject to} \quad & Ax \preceq \hat{b} + s\mathbf{1} \end{aligned}$$

其中，$\hat{b} = b + \gamma \Delta b$。

其对偶问题为

$$\begin{aligned} \text{maximize} \quad & -\hat{b}^T \lambda \ \text{subject to} \quad & A^T \lambda = 0 \ & \mathbf{1}^T \lambda = 1 \ & \lambda \succeq 0 \end{aligned}$$

当使用障碍法对任意 $t$ 求解式(3)时，即通过牛顿法求解以下凸优化问题：

$$\text{minimize} \quad ts - \sum_i \log(s + \hat{b}_i - a_i^T x)$$

可以证明，如果 $(x^*(t), s^*(t))$ 是式(5)的最优解，那么

$$\lambda^*(t) = \frac{1}{t(s + \hat{b}_i - a_i^T x)}$$

是式(4)的对偶可行解，因此 $-\hat{b}^T \lambda^*(t)$ 是 $s$ 的下界，可用于不可行性检测。

检测式(1)可行性或不可行性的算法总结如下：

### 1.0.2 检测式(1)可行性或不可行性的算法

对于 $t=t_0\beta^K$，$K = 0, 1, ..., N - 1$

1.  通过牛顿法求解式(5)中的凸问题，得到最优解 $(x^*(t), s^*(t))$
2.  令 $\lambda^*(t) = \frac{1}{t(s^*(t) + \hat{b}_i - a_i^T x^*(t))}$
3.  如果 $s^*(t) < -\zeta$，则式(1)可行；中断循环
4.  否则，如果 $-\hat{b}^T \lambda^*(t) > \zeta$，则式(1)不可行；中断循环

结束循环

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.offsetbox import AnchoredText
from scipy.linalg import null_space
from scipy.special import exp10
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```python
[18]: def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    参见 FlexibleLecture 笔记
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True

def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -1 \sum (\log(b - Ax))$
$\nabla \phi(x) = A^T \frac{1}{b - Ax}$
$\nabla^2 \phi(x) = A^T \left[ diag(\frac{1}{(b - Ax)^2}) \right] A$

```python
[19]: def my_phi(x, t, A, b, c):
    """
    $\phi(x)=-1\sum(\log(b-Ax))$
    参见 FlexibleLecture 笔记
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 * np.sum(np.log(b - A @ x))

def my_phi_feasible(x, t, A, b, c):
    return np.all(b - A @ x > 0)

def my_gradient_phi(x, t, A, b, c):
    """
    $\nabla \phi(x)=A^T \dfrac{1}{b-Ax}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    g = A.T @ (1 / (b - A @ x))
    return g

def my_hessian_phi(x, t, A, b, c):
    """
    $\nabla^2 \phi(x)=A^T \left[diag(\dfrac{1}{(b-Ax)^2})\right] A$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    diag = np.diag(np.squeeze((1/(b - A @ x) ** 2)))
    hessian = A.T @ diag @ A
    return hessian
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
[20]: def my_f(x, t, A, b, c):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_f_0(x, t, A, b, c) + my_phi(x, t, A, b, c)

def my_f_feasible(x, t, A, b, c):
    return my_f_0_feasible(x, t, A, b, c) and my_phi_feasible(x, t, A, b, c)

def my_gradient_f(x, t, A, b, c):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)

def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
[21]: def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    (t, A, b, c) = args
    (m, n) = A.shape
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt_w = np.linalg.inv(KKT) @ (-1 * residual)
        x_nt = x_nt_w[0: n]
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible')
```

回溯线搜索的实现，参见教材中的算法9.2

```python
[22]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索的实现，参见教材中的算法9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
        or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 从 x0 开始计算 $x^*(t)$，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
[23]: def centering_step(x0, epsilon, alpha, beta, barrier_t, A, b, c, max_newton_iteration=100):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 从 x0 开始计算 $x^*(t)$，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    x = x0
    args = (barrier_t, A, b, c)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_searching_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]

    iteration = 1
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        #print(r'iteration={}, decrement={}, t={}'.format(iteration, decrement, t))
```

x_next = x + t * x_nt
x = x_next
x_nt, decrement = my_newton_step_decrement(x, args)

line_searching_steps.append(t)
fx.append(my_f(x, *args))
decrements.append(decrement)

iteration = iteration + 1

if iteration > max_newton_iteration:
    print('Error: Newton method not converged!')
    break

#print(r'iteration={}, decrement={}'.format(iteration, decrement))
n_iter = iteration
xt = x
return xt, n_iter, fx, decrements, line_searching_steps

生成参数 $(A,b,\Delta b)$ 的流程

参考 FlexibleLecture 笔记

[24]: def get_A_b0_delta_b(m, n):
    """
    生成参数 $(A, b, \Delta b)$ 的流程
    参考 FlexibleLecture 笔记
    :param m:
    :param n:
    :return:
    """
    if m <= n:
        raise RuntimeError('仅支持 m > n 的场景。')
    lambda_ = np.random.uniform(low=0, high=1, size=(m, 1))
    ns = null_space(lambda_.T)
    A = ns[:, 0:n]
    y = np.random.normal(loc=0, scale=1.0, size=(n, 1))
    b0 = A @ y
    if not np.allclose(b0.T @ lambda_, 0):
        raise RuntimeError(r'应保证 $b^T \lambda$ = 0')

    z = np.random.normal(loc=0, scale=1.0, size=(n, 1))
    delta_b = A @ z + np.ones((m, 1))

    return A, b0, delta_b, lambda_

获取线性规划的参数，该方法扩展自基本的第一阶段方法

参考 FlexibleLecture 笔记

[25]: def get_A_b_c_xs0(A, b):
    """
    获取线性规划的参数，该方法扩展自基本的第一阶段方法
    参考 FlexibleLecture 笔记
    :param A:
    :param b:
    :return:
    """
    (m, n) = A.shape
    n_hat = n + 1  # 一个额外的变量 s
    c_hat = np.zeros((n_hat, 1))
    c_hat[-1] = 1
    A_hat = np.block([[A, -np.ones((m, 1))]])
    b_hat = b
    x0 = np.zeros((n, 1))
    s0 = np.max(-b_hat) + 1  # 加1作为余量，使得在 x0, s0 处 Ax <= d + s 可行
    xs0 = np.block([[x0], [s0]])
    if not np.all(A_hat @ xs0 < b_hat):
        raise RuntimeError('要求起始点严格可行！')
    return A_hat, b_hat, c_hat, xs0

运行算法以检测线性规划问题的可行性或不可行性，并绘制图形

[26]: def plot_linear_feasible_LP_figure(m, n, mu, gammas, seed):
    """
    运行算法以检测线性规划问题的可行性或不可行性，并绘制图形
    :param gammas:
    :param m:
    :param n:
    :param mu:
    :return:
    """
    np.random.seed(seed)
    plt.figure(figsize=(12, 6))
    ax = plt.subplot(1, 1, 1)
    A, b0, delta_b, lambda_ = get_A_b0_delta_b(m, n)
    num_iteration = np.zeros((len(gammas), 1))

    for gamma_index, gamma in enumerate(gammas):
        #print('Info: running experiment for gamma ={}'.format(gamma))
        b = b0 + gamma * delta_b

        A_hat, b_hat, c_hat, xs0 = get_A_b_c_xs0(A, b)

alpha = 0.01
beta = 0.5
epsilon = 1e-8
zeta = 1e-8
duality_gap_epsilon = n * 1e-6

t0 = 1
t = t0
xs_0 = xs0
accumulate_iteration = 0

while True:
    args = (t, A_hat, b_hat, c_hat)
    xs_t, n_iter, f_xs, decrement, step_xs = centering_step(xs_0, epsilon, alpha, beta, *args)
    xs_0 = xs_t
    accumulate_iteration = accumulate_iteration + n_iter

    # 检查是否已可行或不可行
    s_p = my_f_0(xs_0, *args)
    if s_p < -zeta:
        #print('Info: It is feasible at iteration = {}, s_p={}'.format(accumulate_iteration, s_p))
        num_iteration[gamma_index] = accumulate_iteration
        # d = b_x - A_x @ (xs_0[0: n_x])
        # print('Info: min diff = {}'.format(np.min(d)))
        # lambda_t = 1 / t * (1 / (s_p + b_x - A_x @ (xs_0[0: n_x])))
        # print('Info: -b_x^T lambda={}'.format(-b_x.T @ lambda_t))
        break
    else:
        lambda_t = 1 / t * (1 / (s_p + b - A @ (xs_0[0: n])))
        if not np.allclose(np.sum(lambda_t), 1, atol=1e-3):
            raise RuntimeError(r'期望 $1^T \lambda = 1$')
        if not np.all(lambda_t > 0):
            raise RuntimeError(r'期望所有 $\lambda \geq 0$')
        if not np.allclose(A.T @ lambda_t, 0, atol=1e-3):
            raise RuntimeError(r'期望 $A^T\lambda=0$')
        if -b.T @ lambda_t > zeta:
            print('Info: It is infeasible at iteration = {}'.format(accumulate_iteration))
            # print('Info: -b_x^T lambda={}'.format(-b_x.T @ lambda_t))
            num_iteration[gamma_index] = accumulate_iteration
            break

if m / t < duality_gap_epsilon:  # 当达到对偶间隙以下时停止，不判断可行性。
    num_iteration[gamma_index] = accumulate_iteration
    break
else:
    t = mu * t

ax.plot(gammas, num_iteration, marker='o', fillstyle='none',
        label=r'#Newton steps for $Ax\preceq b(\gamma),m={},n={}$'.format(m, n))
ax.plot([0, 0], [0, 100], linestyle='dotted')
ax.set_ylim([0, 100])
ax.set_xlabel(r'$\gamma$')
ax.set_ylabel('Newton iteration')
ax.legend()
ax.grid()
# at = AnchoredText(
# "Infeasible", prop=dict(size=15), frameon=True, loc='lower left')
# at.patch.set_boxstyle("round,pad=0.,rounding_size=0.2")
# ax.add_artist(at)
# at = AnchoredText(
# "Feasible", prop=dict(size=15), frameon=True, loc='lower right')
# at.patch.set_boxstyle("round,pad=0.,rounding_size=0.2")
# ax.add_artist(at)
plt.show()

[27]: def plot_pos_neg_gamma():
    gamma_pos = [1 / (2 ** k) for k in range(0, 30)]
    gamma_neg = [-x for x in gamma_pos]
    gammas = np.sort(np.array(gamma_pos + gamma_neg))
    plot_linear_feasible_LP_figure(m=200, n=100, mu=10, gammas=gammas, seed=1)


def plot_pos_gamma():
    gammas = exp10([x for x in np.linspace(start=-6, stop=0, num=13)])
    plot_linear_feasible_LP_figure(m=200, n=100, mu=10, gammas=gammas, seed=1)


def plot_neg_gamma():
    gammas = -1 * exp10([x for x in np.linspace(start=-6, stop=0, num=13)])
    plot_linear_feasible_LP_figure(m=200, n=100, mu=10, gammas=gammas, seed=1)

[28]: if __name__ == "__main__":
    plot_pos_neg_gamma()

Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22

![](img/b015cc96619af130165835e8cb024601_413_0.png)

[29]: if __name__ == "__main__":
        plot_pos_gamma()

![](img/b015cc96619af130165835e8cb024601_414_0.png)

[30]: if __name__ == "__main__":
    plot_neg_gamma()

Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22
Info: It is infeasible at iteration = 22

![](img/b015cc96619af130165835e8cb024601_415_0.png)

## 第11.4.3节 示例 图11.12 NL46

2022年5月18日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/23/2022
# version ='1.0'
```

## 1 演示：使用不可行启动牛顿法进行可行性检测的进一步实验

在《凸优化》（2004版）一书中，不可行启动牛顿法被应用于以下问题集，以检测 $Ax < b + \gamma \Delta b$ 的可行性：

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^{m} \log s_i \\ \text{约束条件} \quad & Ax + s = b_0 + \gamma \Delta b \end{aligned}$$

其中 $A \in \mathbf{R}^{m \times n}$。问题参数 $A, b_0, \Delta b$ 的选取方式是：当 $\gamma > 0$ 时，$Ax < b_0 + \gamma \Delta b$ 是可行的；当 $\gamma < 0$ 时，$Ax < b_0 + \gamma \Delta b$ 是不可行的。

关于构造 $A, b_0, \Delta b$ 的方法，请参考之前的演示。

令 $\hat{A} = [A, I_m]$，$\hat{x} = [x; s]$，并令 $b = b_0 + \gamma \Delta b$，则该问题可以改写为标准形式：

$$\begin{aligned} \text{最小化} \quad & -\sum_{i=1}^{m} \log s_i \\ \text{约束条件} \quad & \hat{A}\hat{x} = b \end{aligned}$$

在本演示中，我们模拟了进一步的实验，以可视化不可行启动方法在不同问题维度（即 $m$ 和 $n$）下的行为。

在实验中，

$$\alpha = 0.01, \beta = 0.9, x^{(0)} = 0, s^{(0)} = \mathbf{1}, \nu^{(0)}$$

在不可行启动牛顿法的回溯线搜索完成后，一旦 $t$ 等于 1，牛顿迭代将停止，因为原始残差为零，即检测到了可行性。

```python
import pickle
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import null_space
from scipy.special import exp10
```

$f([x; s]) = -\sum \log s_i$
$\nabla f([x; s]) = [0; -1/s]$
$\nabla^2 f([x; s]) = [0, 0; 0, 1/(s^2)]$

```python
def my_f(xs, m):
    """
    $f([x; s]) = -\sum \log s_i$
    :param xs:
    :param m:
    :return:
    """
    n_hat = len(xs)
    n = n_hat - m
    s = xs[n:]
    return -np.sum(np.log(s))

def my_gradient_f(xs, m):
    """
    $\nabla f([x; s]) = [0; -1/s]$
    :param xs:
    :param m:
    :return:
    """
    n_hat = len(xs)
    n = n_hat - m
    s = xs[n:]
    g = np.block([[np.zeros((n, 1))], [-1 / s]])
    return g

def my_hessian_f(xs, m):
    """
    $\nabla^2 f([x; s]) = [0, 0; 0, 1/(s^2)]$
    :param xs:
    :param m:
    :return:
    """
    n_hat = len(xs)
    n = n_hat - m
    s = xs[n:]
    H = np.block([[np.zeros((n, n)), np.zeros((n, m))], [np.zeros((m, n)), np.diag(np.squeeze(1 / (s ** 2)))]])
    return H

def my_f_feasible(xs, m):
    """
    It requires s_i > 0 for all i
    :param xs:
    :param m:
    :return:
    """
    n_hat = len(xs)
    n = n_hat - m
    s = xs[n:]
    return np.all(s > 0)
```

求解原始-对偶牛顿步（在不可行启动牛顿法中）

```python
def primal_dual_newton_step_f(xs, nu, A_hat, b_hat):
    """
    solve the primal-dual Newton step (in the infeasible start Newton method)
    :param xs:
    :param nu:
    :param A_hat:
    :param b_hat:
    :return:
    """
    m, n_hat = A_hat.shape
    KKT_matrix = np.block([[my_hessian_f(xs, m), A_hat.T], [A_hat, np.zeros((m, m))]])
    minus_residual_dual_primal = -1 * np.block([[my_gradient_f(xs, m) + (A_hat.T @ nu)], [A_hat @ xs - b_hat]])
    if np.linalg.cond(KKT_matrix) < 1 / sys.float_info.epsilon:
        newton_step = np.linalg.inv(KKT_matrix) @ minus_residual_dual_primal
        primal_step = newton_step[0: len(xs)]
        dual_step = newton_step[len(xs):]
        return primal_step, dual_step
    else:
        raise RuntimeError("KKT matrix is not invertible.")
```

计算 $r_{dual}(x, \nu) = \nabla f(x) + A^T \nu, r_{pri}(x, \nu) = Ax - b$

```python
def residual_f(xs, nu, A_hat, b_hat):
    """
    calculate the $r_{dual}(x, \nu)=\nabla f(x)+A^T\nu$, $r_{pri}(x, \nu)=Ax-b$
    :param xs:
    :param nu:
    :param A_hat:
    :param b_hat:
    :return:
    """
    m, n_hat = A_hat.shape
    r_dual = my_gradient_f(xs, m) + A_hat.T @ nu
    r_pri = A_hat @ xs - b_hat
    return np.block([[r_dual], [r_pri]])
```

获取残差的范数，$|r_{dual}|$ 和 $|r_{pri}|$

```python
def residual_dual_primal_norm_f(xs, nu, A_hat, b_hat):
    """
    get the norm of residual, $|r_{dual}|$, and $|r_{pri}|$
    :param xs:
    :param nu:
    :param A_hat:
    :param b_hat:
    :return:
    """
    residual = residual_f(xs, nu, A_hat, b_hat)
    return np.linalg.norm(residual[0: len(xs)]), np.linalg.norm(residual[len(xs):])
```

获取残差的范数，$|r| = ||[r_{dual}, r_{pri}]||$

```python
def residual_norm_f(xs, nu, A_hat, b_hat):
    """
    get the norm of the residual, $|r|=|[r_{dual}, r_{pri}]|$
    :param xs:
    :param nu:
    :param A_hat:
    :param b_hat:
    :return:
    """
    residual = residual_f(xs, nu, A_hat, b_hat)
    return np.linalg.norm(residual)
```

不可行启动牛顿法中的回溯线搜索方法

参考教科书中的算法 10.2

```python
def backtracking_line_search(xs, nu, d_xs, d_nu, alpha, beta, args):
    """
    backtracking line search method in the infeasible start Newton method
    refer to Algorithm 10.2 in the textbook
    :param xs:
    :param nu:
    :param d_xs:
    :param d_nu:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    m = len(nu)
    t = 1
    r = residual_norm_f
    while (not my_f_feasible(xs + d_xs * t, m)) \
            or r(xs + t * d_xs, nu + t * d_nu, *args) > (1 - alpha * t) * r(xs, nu, *args):
        t = beta * t
    return t
```

关于构造 $A, b_0, \Delta b$ 的方法，请参考之前的演示。

```python
def get_A_b0_delta_b(m, n):
    """
    Refer to prior demo on the method to construct $A, b_0, \Delta b$.
    :param m:
    :param n:
    :return:
    """
    if m <= n:
        raise RuntimeError('only supporting m > n scenario.')
    lambda_ = np.random.uniform(low=0, high=1, size=(m, 1))
    ns = null_space(lambda_.T)
    A = ns[:, 0:n]
    y = np.random.normal(loc=0, scale=1.0, size=(n, 1))
    b0 = A @ y
    if not np.allclose(b0.T @ lambda_, 0):
        raise RuntimeError(r'it should guarantee that $b^T \lambda$ = 0')

    z = np.random.normal(loc=0, scale=1.0, size=(n, 1))
    delta_b = A @ z + np.ones((m, 1))

    return A, b0, delta_b, lambda_
```

根据 FlexibleLecture 笔记中的公式 2 获取模型参数。

```python
def get_A_hat_b_xs0_nu(A, b_0, gamma, delta_b):
    """
    get the model parameter according to Equ. 2 in the FlexibleLecture Note.
    :param A:
    :param b_0:
    :param gamma:
    :param delta_b:
    :return:
    """
    (m, n) = A.shape
    A_hat = np.block([[A, np.eye(m)]])
    b = b_0 + gamma * delta_b
    x0 = np.zeros((n, 1))
    s0 = np.ones((m, 1))
    xs0 = np.block([[x0], [s0]])
    nu0 = np.zeros((m, 1))
    return A_hat, b, xs0, nu0
```

绘制图形，展示对于一组线性不等式 $Ax \preceq b_0 + \gamma \Delta b$，找到可行点所需的迭代次数与 $\gamma$ 的关系

```python
def plot_figure_accumulate_newton_iteration_versus_gamma(ms, ns, gammas, n_dial=3):
    """
    plot the figure in number of iterations required to find a feasible point for a set
    of linear inequalities $Ax \preceq b_0 + \gamma \Delta b$ versus $\gamma$
    :param ms:
    :param ns:
    :param gammas:
    :param n_dial:
    :return:
    """
    if len(ms) != len(ns):
        raise RuntimeError("It requires the size of the list of m and the list of n be the same.")

    n_m = len(ms)
    n_seed = n_dial
    n_gamma = len(gammas)
    n_iterations = np.zeros((n_m, n_gamma, n_seed))
    for mi in range(n_m):
        m = ms[mi]
        n = ns[mi]

        for gamma_index, gamma in enumerate(gammas):
            for seed in range(n_seed):

                np.random.seed(seed)
                A, b0, delta_b, lambda_ = get_A_b0_delta_b(m, n)
                A_hat, b, xs0, nu0 = get_A_hat_b_xs0_nu(A, b0, gamma, delta_b)

                alpha = 0.01
                beta = 0.9
                epsilon = 1e-10
                zeta = 1e-10  # quantization error checking A_hat [x;s] = b_hat

                xs = xs0.copy()
                nu = nu0.copy()
                args = (A_hat, b)
                MAX_ITERATION = 1000
                iteration = 0
                feasible = False
                while True:
                    d_xs, d_nu = primal_dual_newton_step_f(xs, nu, A_hat, b)
                    step_t = backtracking_line_search(xs, nu, d_xs, d_nu, alpha, beta, args)

                    # r_dual_norm, r_prim_norm = residual_dual_primal_norm_f(x, nu, A_hat, b_hat)
                    # print('Info: [{}]: |r_prim|={},|r_dual|={},t={}'.format(iteration, r_prim_norm, r_dual_norm, # step_t))

                    xs = xs + step_t * d_xs
                    nu = nu + step_t * d_nu

                    iteration += 1

                    if step_t == 1:
                        # print('Info: feasibility detected at iteration={}, because found A_hat @ [x;s] = b_hat'.format(iteration))
                        feasible = True
                        break

                    if np.linalg.norm(A_hat @ xs - b) < zeta and residual_norm_f(xs, nu, A_hat, b) <= epsilon:
                        # print(
                        #     'Info: feasibility detected at iteration={}, when the infeasible start Newton method '
                        #     'converged'.format(iteration))
                        break

                    if iteration >= MAX_ITERATION:
```

print('错误：在不可行初始点牛顿法中未能收敛。')
break

n_iterations[mi][gamma_index][seed] = iteration
if feasible:
    #print('信息：[m={}, n={}, gamma={:0.6f}, seed={} 在迭代次数 = {} 时检测到可行性'.format(m, n, gamma, seed, iteration))
    x = xs[0:n]
    if not np.all(b - (A @ x) > 0):
        raise RuntimeError('应该是可行的。')
else:
    print('未检测到可行性')

#fid = open('n_iteration_{}.pickle'.format(np.random.sample()), 'wb')
#pickle.dump(n_iterations, fid)
#fid.close()

avg_num_iter = np.average(n_iterations, axis=2)
std_num_iter = np.std(n_iterations, axis=2)

for mi in range(n_m):
    plt.errorbar(gammas, avg_num_iter[mi], yerr=std_num_iter[mi], label=r'm={},n={}'.format(ms[mi], ns[mi]))

plt.xscale('log')
plt.yscale('log')
plt.xlabel(r'$\gamma$')
plt.ylabel(r'总迭代次数')
plt.legend()
plt.grid()
plt.show()

```
[12]: if __name__ == "__main__":
    ms = [10, 20]
    ns = [5, 10]
    gammas = exp10(np.linspace(start=-2.6, stop=-2, num=6, endpoint=True))
    plot_figure_accumulate_newton_iteration_versus_gamma(ms=ms, ns=ns, gammas=gammas)
```

![](img/b015cc96619af130165835e8cb024601_424_0.png)

# 第11.6.3节_示例_图11.15_图11.16_NL50

2022年5月18日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/24/2022
# version ='1.0'
```

## 1 演示：使用障碍法求解SOCP的进一步实验

在《凸优化》（2004年版）一书中，障碍法被用于求解以下形式的SOCP问题，

$$\begin{aligned}
\text{最小化} \quad & f^T x \\
\text{约束条件} \quad & \begin{pmatrix} A_i x + b_i \\ c_i^T x + d_i \end{pmatrix} \succeq_K 0 \quad i = 1, 2, ..., m
\end{aligned}$$
(1)

其中 $A_i \in R^{p \times n}$，$b_i \in R^p$，$x \in R^n$，$K$ 是欧几里得范数锥中的广义不等式，即二阶锥。

$$K = \{(x, t) \in R^{n+1} \mid \|x\|_2 \le t\}$$

它是一个自对偶锥，即 $K^* = K$

其拉格朗日对偶函数为

$$L(x, w, z) = f^T x - \sum_{i=1}^m \begin{pmatrix} z_i \\ w_i \end{pmatrix}^T \begin{pmatrix} A_i x + b_i \\ c_i^T x + d_i \end{pmatrix}$$

其中 $\begin{pmatrix} z_i \\ w_i \end{pmatrix} \in K^* = K$

最优性条件为

$$\nabla_x L = 0 \implies f = \sum_{i=1}^m A_i^T z_i + w_i c_i$$
$$\begin{pmatrix} z_i \\ w_i \end{pmatrix}^T \begin{pmatrix} A_i x + b_i \\ c_i^T x + d_i \end{pmatrix} = 0 \implies \begin{pmatrix} z_i \\ w_i \end{pmatrix} = 0 \text{ 或 } \begin{pmatrix} A_i x + b_i \\ c_i^T x + d_i \end{pmatrix} = 0, i = 1, 2, ..., m$$
$$\begin{pmatrix} A_i x + b_i \\ c_i^T x + d_i \end{pmatrix} \in K$$
$$\begin{pmatrix} z_i \\ w_i \end{pmatrix} \in K^* = K$$

生成问题参数 $A, b, c, d$（其最优值为 $p^* = 1$）的步骤列于算法 [??] 中。

### 1.0.1 生成最优值为 $p^* = 1$ 的参数 $A, b, c, d$ 的步骤

1.  在 $m$ 个不等式约束中确定 $k$ 个为起作用约束，$k < m$，实际上，$k$ 可以等于 $ceil(n/(p+1))$（稍后解释）
2.  随机生成 $x^* \in \mathbf{N}(0, 1)^n$（即正态分布）
3.  对于 $i = 1, 2, ..., k$，选择 $A_i, b_i, c_i, d_i$ 以满足
$$A_i x^* + b_i = c_i^T x^* + d_i = 0$$
4.  对于 $i = 1, 2, ..., k$，随机生成 $(z_i, w_i) \in K^* = K$
5.  对于 $i = k, k+1, ..., n$，随机生成 $A_i, b_i, c_i, d_i$ 以满足
$$(A_i x^* + b_i, c_i^T x^* + d_i) \in K$$
6.  对于 $i = k, k+1, ..., n$，设 $(z_i, w_i) = 0$
7.  令 $f = \sum_{i=1}^m A_i^T z_i + w_i c_i$
8.  令 $s = f^T x^*$，如果 $s < 0$，重复上述步骤重新生成 $A, b, c, d, w, z$ 直到 $s > 0$
9.  缩放 $z, w$ 和 $f$，使得 $f^T x^* = p^* = 1$

障碍法的初始点可以通过求解第一阶段可行性问题得到，

$$\begin{aligned} \text{最小化} \quad & s \\
\text{约束条件} \quad & \|A_i x + b_i\|_2 \leq s + (c_i^T x + d_i) \end{aligned}$$

这也是一个SOCP问题，其中

$$\begin{aligned} \hat{A}_i &= [A_i, \mathbf{1}_{p \times 1}] \\
\hat{b}_i &= b_i \\
\hat{c}_i &= [c_i, 1] \\
\hat{d}_i &= d_i \end{aligned}$$

相应的对偶问题为

$$\begin{aligned} \text{最大化} \quad & \sum_{i=1}^{m} \hat{b}_i^T \hat{z}_i + \hat{d}_i \hat{w}_i \\
\text{约束条件} \quad & \sum_{i=1}^{m} (\hat{A}_i^T \hat{z}_i + \hat{c}_i \hat{w}_i) = f \\
& \| \hat{z}_i \|_2 \leq \hat{w}_i \quad i = 1, 2, \dots, m \end{aligned}$$

因此，在通过障碍法求解第一阶段可行性问题时，根据（参考教科书中的例11.8），中心路径上的点，

$$\hat{z}_i^*(t) = -\frac{2}{t \hat{\alpha}_i} (\hat{A}_i \hat{x}^*(t) + \hat{b}_i) \quad \hat{w}_i^* = \frac{2}{t \hat{\alpha}_i} (\hat{c}_i^T \hat{x}^*(t) + \hat{d}_i)$$

其中 $\hat{\alpha}_i = (\hat{c}_i^T \hat{x}^*(t) + \hat{d}_i)^2 - \| \hat{A}_i \hat{x}^*(t) + \hat{b}_i \|_2^2$ 是严格对偶可行的，可用于在求解第一阶段可行性问题时检测不可行性。

以下解释为何选择 $k = \text{ceil}(n/(p+1))$。

在障碍法求解公式 [1] 中的SOCP问题时，相应的对数障碍函数为

$$\phi(x) = -\sum_{i=1}^{m} \log((c_i^T x + d_i)^2 - \| A_i x + b_i \|_2^2)$$

$\phi(x)$ 的梯度和海森矩阵可以相应计算。

$$\begin{aligned} \nabla \phi(x) &= -\sum_{i=1}^{m} \frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \| A_i x + b_i \|_2^2} \\
\nabla^2 \phi(x) &= -\nabla \sum_{i=1}^{m} \frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \| A_i x + b_i \|_2^2} = -(\nabla_{part1}^2 + \nabla_{part2}^2) \end{aligned}$$

其中

$$\begin{aligned} \nabla_{part1}^2 &= \sum_{i=1}^{m} \frac{2c_i c_i^T - 2A_i^T A_i}{(c_i^T x + d_i)^2 - \| A_i x + b_i \|_2^2} \\
\nabla_{part2}^2 &= -\sum_{i=1}^{m} \frac{4((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))^T}{((c_i^T x + d_i)^2 - \| A_i x + b_i \|_2^2)^2} \end{aligned}$$

在 $\nabla_{part1}^2$ 中，对于那 $k$ 个起作用的不等式约束，$c_i^T x + d_i \to 0$ 且 $\| A_i x + b_i \| \to 0$，每个约束贡献 $p+1$ 个维度（记住 $A_i \in R^{p \times n}$，且 $c_i c_i^T$ 增加一个维度），因此将有 $k \times (p+1)$ 个主导向量。为了使 $\nabla_{part1}^2$ 为正，最好有 $k \times (p+1) \geq n$，因此为了更好的数值鲁棒性，$k$ 的更好选择是 $\text{ceil}(n/(p+1))$。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

```
[3]: def is_pos_def(x):
    """
    工具函数，检查矩阵x是否正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) > 0)

def is_neg_def(x):
    """
    工具函数，检查矩阵x是否负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) < 0)

def is_semi_pos_def(x):
    """
    工具函数，检查矩阵x是否半正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) >= 0)

def is_semi_neg_def(x):
    """
    工具函数，检查矩阵x是否半负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) <= 0)
```

```
[4]: def my_f_0(x, f, A, b, c, d):
    """
    $f_0(x)=f^Tx$
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return (f.T @ x).item()
```

```
def my_f_0_feasible(x, f, A, b, c, d):
    return True

def my_gradient_f_0(x, f, A, b, c, d):
    """
    $\nabla f_0(x)=f$
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return f

def my_hessian_f_0(x, f, A, b, c, d):
    """
    $\nabla f_0(x)=0$
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$$\phi(x) = -\sum_{i=1}^{m} \log((c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2)$$

$$\nabla \phi(x) = \sum_{i=1}^{m} -\frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|^2}$$

$$\nabla^2 \phi(x) = -\nabla \sum_{i=1}^{m} \frac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|^2} = -(\nabla^2_{part1} + \nabla^2_{part2})$$

其中$$\nabla_{part1}^2 = \sum_{i=1}^m \frac{2c_i c_i^T - 2A_i^T A_i}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|^2}$$
$$\nabla_{part2}^2 = -\sum_{i=1}^m \frac{4((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))((c_i^T x + d_i)c_i - A_i^T(A_i x + b_i))^T}{((c_i^T x + d_i)^2 - \|A_i x + b_i\|^2)^2}$$

详细推导请参考FlexibleLecture笔记

```python
[5]: def my_phi(x, f, A, b, c, d):
    """
    $\phi(x) = \displaystyle{\sum_{i=1}^m} \log((c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2)$
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    sum = 0
    m, p, n = A.shape
    for i in range(m):
        sum -= np.log((c[i].T @ x + d[i]) ** 2 - (A[i] @ x + b[i]).T @ (A[i] @ x + b[i]))
    return sum.item()

def my_phi_feasible(x, f, A, b, c, d):
    feasible = True
    m, p, n = A.shape
    for i in range(m):
        right = c[i].T @ x + d[i]
        left = np.linalg.norm(A[i] @ x + b[i])
        if left > right:
            feasible = False
            break
    return feasible

def my_gradient_phi(x, f, A, b, c, d):
    """
    $\nabla \phi(x) = \displaystyle{\sum_{i=1}^m} \dfrac{2(c_i^T x + d_i)c_i - 2A_i^T(A_i x + b_i)}{(c_i^T x + d_i)^2 - \|A_i x + b_i\|_2^2}$
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    m, p, n = A.shape
    g = np.zeros((n, 1))
    for i in range(m):
        norminator = 2 * (c[i] @ (c[i].T @ x + d[i]) - (A[i].T @ (A[i] @ x + b[i])))
        denominator = (c[i].T @ x + d[i]) ** 2 - (A[i] @ x + b[i]).T @ (A[i] @ x + b[i])
        g -= norminator / denominator
    return g
```

```python
def my_hessian_phi(x, f, A, b, c, d):
    """
    $$
    \begin{array}{rcl}
    \nabla^2 \phi(x) & = & -\nabla \displaystyle{\sum_{i=1}^m}\dfrac{2(c_i^Tx+d_i)c_i-2A_i^T(A_ix+b_i)}{(c_i^Tx+d_i)^2-|Ax_i+b_i|^2} \n    &= -(\nabla^2_{part 1} + \nabla^2_{part 2})
    \end{array}
    $$
    其中
    $$
    \begin{array}{rcl}
    \nabla^2_{part 1} & = & \displaystyle{\sum_{i=1}^m}\dfrac{2c_ic_i^T-2A_i^TA_i}{(c_i^Tx+d_i)^2-|A_ix+b_i|^2} \n    \nabla^2_{part 2} & = & -\displaystyle{\sum_{i=1}^m}\dfrac{4((c_i^Tx+d_i)c_i-A_i^T(A_ix+b_i))((c_i^Tx+d_i)c_i-A_i^T(A_ix+b_i))^T}{((c_i^Tx+d_i)^2-|A_ix+b_i|^2)^2}
    \end{array}
    $$
    详细推导请参考FlexibleLecture笔记
    :param x:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    m, p, n = A.shape
    part1 = np.zeros((n, n))
    part2 = np.zeros((n, n))
    for i in range(m):
        numerator = 2 * (c[i] @ c[i].T - A[i].T @ A[i])
        denominator = (c[i].T @ x + d[i]) ** 2 - (A[i] @ x + b[i]).T @ (A[i] @ x + b[i])
        part1 += numerator / denominator

    for i in range(m):
        tmp = c[i] @ (c[i].T @ x + d[i]) - (A[i].T @ (A[i] @ x + b[i]))
        numerator = -4 * (tmp @ tmp.T)
        tmp = (c[i].T @ x + d[i]) ** 2 - (A[i] @ x + b[i]).T @ (A[i] @ x + b[i])
        denominator = tmp ** 2
        part2 += numerator / denominator

    h = -(part1 + part2)
    if not is_pos_def(h):
        raise RuntimeError('hessian of phi should be positive definite')

    return h
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \phi(x)$

```python
[6]: def my_f(x, t, f, A, b, c, d):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return t * my_f_0(x, f, A, b, c, d) + my_phi(x, f, A, b, c, d)

def my_f_feasible(x, t, f, A, b, c, d):
    return my_f_0_feasible(x, f, A, b, c, d) and my_phi_feasible(x, f, A, b, c, d)

def my_gradient_f(x, t, f, A, b, c, d):
    """
    $\nabla f(x)=t\nabla f_0(x)+\phi(x)$
    :param x:
    :param t:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return t * my_gradient_f_0(x, f, A, b, c, d) + my_gradient_phi(x, f, A, b, c, d)
```

```python
def my_hessian_f(x, t, f, A, b, c, d):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\phi(x)$
    :param x:
    :param t:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :return:
    """
    return t * my_hessian_f_0(x, f, A, b, c, d) + my_hessian_phi(x, f, A, b, c, d)
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
[7]: def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
            if decrement_1 < 0:
                print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')
```

回溯线搜索实现，参见教材中的算法9.2

```python
[8]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \n            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
[9]: def centering_step(x0, epsilon, alpha, beta, barrier_t, f, A, b, c, d, max_iteration=100):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数
    $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :param max_iteration:
    :return:
    """
    x = x0
    args = (barrier_t, f, A, b, c, d)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_search_step_s = []
    fx = [my_f(x, *args)]
    decrements = [decrement]

    iteration = 0
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        #print(r'Info: iteration={}, decrement={}, t={}'.format(iteration, decrement, t))
        x_next = x + t * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        line_search_step_s.append(t)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

        if iteration > max_iteration:
            break

    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_search_step_s
```

生成参数 $A,b,c,d$ 的过程，其最优值为 $p^* = 1$

算法细节请参考FlexibleLecture笔记

```python
[10]: def get_f_A_b_c_d(n, m, p, p_asterisk, k, max_iteration=100):
    """
    生成参数 $A, b, c, d$ 的过程，其最优值为 $p^*=1$
    算法细节请参考FlexibleLecture笔记
    :param n:
    :param m:
    :param p:
    :param p_asterisk: the optimal value
    :param k:
    :param max_iteration:
    :return:
    """
    if not p_asterisk > 0:
        raise RuntimeError('Currently only support fp > 0')

    margin = 1

    n_dial = 0
    while True:
        print('Info: dialing {} in generating model parameters ...'.format(n_dial))
        A = np.zeros((m, p, n))
        b = np.zeros((m, p, 1))
        c = np.zeros((m, n, 1))
        d = np.zeros((m, 1))

        x_asterisk = np.random.normal(loc=0, scale=1.0, size=(n, 1))
        for i in range(k):
            A[i] = np.random.normal(loc=0, scale=1.0, size=(p, n))
            c[i] = np.random.normal(loc=0, scale=1.0, size=(n, 1))
            b[i] = -A[i] @ x_asterisk
            d[i] = -c[i].T @ x_asterisk

        for i in range(k, m):
            A[i] = np.random.normal(loc=0, scale=1.0, size=(p, n))
            c[i] = np.random.normal(loc=0, scale=1.0, size=(n, 1))
            b[i] = np.random.normal(loc=0, scale=1.0, size=(p, 1))
            d[i] = np.linalg.norm(A[i] @ x_asterisk + b[i]) - c[i].T @ x_asterisk + margin

        z = np.zeros((m, p, 1))
        w = np.zeros((m, 1))
        for i in range(k):
            z[i] = np.random.normal(loc=0, scale=1.0, size=(p, 1))
            w[i] = np.linalg.norm(z[i]) + margin
        for i in range(k, m):
            z[i] = np.zeros((p, 1))
            w[i] = 0

        f = np.zeros((n, 1))
        for i in range(m):
            f += A[i].T @ z[i] + c[i] * w[i]
```

```
p_asterisk_tmp = f.T @ x_asterisk
if p_asterisk_tmp == 0:
    raise RuntimeError('it is not support yet.')
if p_asterisk_tmp < 0:
    n_dial = n_dial + 1

    if n_dial > max_iteration:
        raise RuntimeError('Could not find feasible model parameters')
        break
else:
    break

scale = p_asterisk / p_asterisk_tmp
for i in range(m):
    z[i] = z[i] * scale
    w[i] = w[i] * scale
f = f * scale

return f, A, b, c, d, x_asterisk
```
通过求解第一阶段可行性问题来获取内点法的起始点。
详情请参考《FlexibleLecture Note》。

```
[11]: def get_strict_feasible_start_point(f, A, b, c, d, mu):
    """
    通过求解第一阶段可行性问题来获取内点法的起始点。
    详情请参考《FlexibleLecture Note》。
    :param f:
    :param A:
    :param b:
    :param c:
    :param d:
    :param mu:
    :return:
    """
    m, p, n = A.shape
    f_hat = np.zeros((n+1, 1))
    f_hat[-1] = 1

    A_hat = np.zeros((m, p, n+1))
    b_hat = np.zeros((m, p, 1))
    c_hat = np.zeros((m, n+1, 1))
    d_hat = np.zeros((m, 1))
    for i in range(m):
        A_hat[i] = np.block([[A[i], np.zeros((p, 1))]])
        b_hat[i] = b[i].copy()
        c_hat[i] = np.block([[c[i]], [np.ones((1, 1))]])
        d_hat[i] = d[i].copy()

    s0 = 0
    margin = 1
    for i in range(m):
        s0 = max(s0, np.linalg.norm(b[i])-d[i])
    s0 = s0 + margin

    xs0 = np.zeros((n+1, 1))
    xs0[-1] = s0

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-6

    t0 = 1
    t = t0

    # 确保初始点在 t_0 = 1 的中心路径上
    args = (t, f_hat, A_hat, b_hat, c_hat, d_hat)
    xst, n_iter, fx, decrement, tx = centering_step(xs0, epsilon, alpha, beta, *args)
    xs0 = xst
    t = mu * t

    feasible = False
    while True:
        s = my_f_0(xs0, f_hat, A_hat, b_hat, c_hat, d_hat)
        if s < 0:
            print('Info: 第一阶段方法检测到可行性')
            feasible = True
            break
        else:
            w = np.zeros((m, 1))
            z = np.zeros((m, p, 1))
            for i in range(m):
                numerator_w = 2 * (c_hat[i].T @ xs0 + d_hat[i])
                numerator_z = -2 * (A_hat[i] @ xs0 + b_hat[i])
                denominator = (c_hat[i].T @ xs0 + d_hat[i]) ** 2 - (A_hat[i] @ xs0 + b_hat[i]).T @ (A_hat[i] @ xs0 + b_hat[i])
                w[i] = 1/t * numerator_w / denominator
                z[i] = 1/t * numerator_z / denominator
            dual = 0
            for i in range(m):
                tmp = b_hat[i].T @ z[i] + d_hat[i] @ w[i]
                dual -= tmp
            if dual > 0:
                # print('dual={}'.format(dual))
                print('Info: 第一阶段方法检测到不可行性')
                feasible = False
                break

        args = (t, f_hat, A_hat, b_hat, c_hat, d_hat)

        xst, n_iter, fx, decrement, tx = centering_step(xs0, epsilon, alpha, beta, *args)
        xs0 = xst

        if 2 * m / t < duality_gap_epsilon:  # 2 = $\phi$ 的度数
            break
        else:
            t = mu * t

    if feasible:
        return xs0[0:n]
    else:
        return None
```
绘制内点法求解二阶锥规划的收敛过程，展示对偶间隙、牛顿衰减量、牛顿步长、$f_0 - p^*$、$abs(f_0(x) + \frac{\phi(x)}{t})$ 随累计牛顿迭代次数的变化。

```
[12]: def plot_figure_convergence_SOCP(n, p, m, mu_s, seed):
    """
    绘制内点法求解二阶锥规划的收敛过程，展示对偶间隙、牛顿衰减量、
    牛顿步长、$f_0-p^*$、$abs(f_0(x)+\dfrac{\phi(x)}{t})$ 随累计牛顿迭代次数的变化。
    :param mu_s:
    :param n:
    :param p:
    :param m:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 10))
    ax1 = plt.subplot(4, 1, 1)
    ax1_twin = ax1.twinx()

    ax2 = plt.subplot(4, 1, 2)
    ax3 = plt.subplot(4, 1, 3)
    ax4 = plt.subplot(4, 1, 4)

    colors = ['black', 'purple', 'orange', 'magenta']
    markers = ['o', 's', 'v', '<']

    np.random.seed(seed)
    p_asterisk = 1
    k = int(np.ceil(n / (p + 1)))
    f, A, b, c, d, x_asterisk = get_f_A_b_c_d(n, m, p, p_asterisk, k)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4

    for mu_i, mu in enumerate(mu_s):
        color = colors[mu_i]
        marker = markers[mu_i]

        print('Info: 开始求解第一阶段可行性问题 ...')
        x0 = get_strict_feasible_start_point(f, A, b, c, d, mu)

        if x0 is None:
            print('Info: 检测到不可行问题。')
            break

        print('Info: 开始求解小型二阶锥规划 ...')

        t0 = 1
        t = t0

        accumulate_iteration = 0
        dual_gaps = []
        decrements = []
        fx_in_centering_steps = []
        line_search_steps = []
        f0 = []
        iteration_index_vs_decrement = []

        # 确保初始点在 t_0 = 1 的中心路径上
        args = (t, f, A, b, c, d)
        xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

        # 保存统计数据
        f0 = f0 + [my_f_0(x0, f, A, b, c, d)] * len(decrement)
        line_search_steps = line_search_steps + tx
        dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
        decrements = decrements + decrement
        fx_in_centering_steps = fx_in_centering_steps + (np.array(fx) / t).tolist()
        iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(accumulate_iteration,
            accumulate_iteration + n_iter + 1)]
        accumulate_iteration = accumulate_iteration + n_iter

        x0 = xt
        t = mu * t

        while True:
            args = (t, f, A, b, c, d)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

            # 保存统计数据
            f0 = f0 + [my_f_0(x0, f, A, b, c, d)] * len(decrement)
            line_search_steps = line_search_steps + tx
            dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
            decrements = decrements + decrement
            fx_in_centering_steps = fx_in_centering_steps + (np.array(fx) / t).tolist()
            iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(accumulate_iteration,
                accumulate_iteration + n_iter + 1)]
            accumulate_iteration = accumulate_iteration + n_iter

            x0 = xt
            if 2 * m / t < duality_gap_epsilon:
                break
            else:
                t = mu * t

        f0 = f0 + [my_f_0(x0, f, A, b, c, d)]
        dual_gaps = dual_gaps + [p / t]

        ax1.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], dual_gaps, color=color,
            linestyle='solid',
            label=r'$\mu$={}'.format(mu))
        ax1_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', color=color, linestyle='dotted')
        ax1.xaxis.set_minor_locator(MultipleLocator(1))
        ax1.xaxis.set_major_locator(MultipleLocator(5))
        ax1.xaxis.grid(True, which='both')
        ax1.set_xlabel('迭代次数')
        ax1.set_ylabel('对偶间隙')
        ax1_twin.set_ylabel(r'$\lambda^2$')

        ax2.plot(range(1, len(line_search_steps) + 1), line_search_steps, marker=marker, fillstyle='none', color=color, linestyle='solid', label=r'$\mu$={}'.format(mu))
        ax2.xaxis.set_minor_locator(MultipleLocator(1))
        ax2.xaxis.set_major_locator(MultipleLocator(5))
        ax2.xaxis.grid(True, which='both')
        ax2.set_xlabel('迭代次数')
        ax2.set_ylabel('牛顿步长: t')

        p_asterisk = np.min(np.array(f0))
        ax3.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], np.squeeze(np.array(f0) - p_asterisk), color=color, linestyle='dashed', label=r'$\mu$={},fp={:.3f}'.format(mu, p_asterisk))
        ax3.xaxis.set_minor_locator(MultipleLocator(1))
        ax3.xaxis.set_major_locator(MultipleLocator(5))
        ax3.xaxis.grid(True, which='both')
        ax3.set_xlabel('迭代次数')
        ax3.set_ylabel('f0-fp')

        pos_iter = [iteration_index_vs_decrement[i] for i in np.where(np.array(fx_in_centering_steps) > 0)[0].tolist()]
        pos_fx = [fx_in_centering_steps[i] for i in np.where(np.array(fx_in_centering_steps) > 0)[0].tolist()]

        neg_iter = [iteration_index_vs_decrement[i] for i in np.where(np.array(fx_in_centering_steps) < 0)[0].tolist()]
        neg_fx = [fx_in_centering_steps[i] for i in np.where(np.array(fx_in_centering_steps) < 0)[0].tolist()]

        ax4.semilogy(pos_iter, pos_fx, marker='+', color=color, linestyle='dashed', label=r'$\mu$={},fp={:.3f}, 正值'.format(mu, p_asterisk))
        ax4.semilogy(neg_iter, np.abs(np.array(neg_fx)), marker='o', fillstyle='none', color=color, linestyle='dashed', label=r'$\mu$={},fp={:.3f}, 负值'.format(mu, p_asterisk))
        ax4.xaxis.set_minor_locator(MultipleLocator(1))
```

ax4.xaxis.set_major_locator(MultipleLocator(5))
ax4.xaxis.grid(True, which='both')
ax4.set_xlabel('迭代次数')
ax4.set_ylabel(r'$abs(f_0(x)+\phi(x)/t)$')

ax1.legend()
ax2.legend()
ax3.legend()
ax4.legend()
plt.show()

绘制展示参数 $\mu$ 的选择与累积牛顿迭代次数之间权衡关系的图表

```python
[13]: def plot_Newton_iterations_vs_mu(n, p, m, mu_s, n_dial):
    """
    绘制展示参数 $\mu$ 的选择与累积牛顿迭代次数之间权衡关系的图表
    :param n:
    :param p:
    :param m:
    :param mu_s:
    :param n_dial:
    :return:
    """
    n_seed = n_dial
    n_iterations = np.zeros((n_seed, (len(mu_s))))

    for seed in range(n_seed):
        np.random.seed(seed)
        p_asterisk = 1
        k = int(np.ceil(n / (p + 1)))
        f, A, b, c, d, x_asterisk = get_f_A_b_c_d(n, m, p, p_asterisk, k)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-5
        duality_gap_asterisk = 1 * 1e-4

        for mu_i, mu in enumerate(mu_s):
            #print('信息：开始求解第一阶段可行性问题 ...')
            x0 = get_strict_feasible_start_point(f, A, b, c, d, mu)

            if x0 is None:
                #print('信息：检测到不可行问题。')
                break

            #print('信息：开始求解小型 SOCP ...')

            t0 = 1
            t = t0
            accumulate_iteration = 0

            # 确保初始点位于 t_0 = 1 的中心路径上
            args = (t, f, A, b, c, d)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
            x0 = xt
            t = mu * t
            accumulate_iteration = accumulate_iteration + n_iter
            while True:
                args = (t, f, A, b, c, d)
                xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
                x0 = xt
                accumulate_iteration = accumulate_iteration + n_iter

                if 2 * m / t < duality_gap_asterisk:
                    break
                else:
                    t = mu * t

            n_iterations[seed][mu_i] = accumulate_iteration

    avg_num_iter = np.average(n_iterations, axis=0)
    std_num_iter = np.std(n_iterations, axis=0)

    plt.figure(figsize=(12, 4))
    ax = plt.subplot(1, 1, 1)
    ax.errorbar(mu_s, avg_num_iter, yerr=std_num_iter, label=r'n=m={},p={}'.format(n, p))

    ax.set_xlabel(r'$\mu$')
    ax.set_ylabel(r'总迭代次数')
    ax.xaxis.set_minor_locator(MultipleLocator(2))
    ax.xaxis.set_major_locator(MultipleLocator(5))
    plt.legend()
    plt.grid()
    plt.show()
```

```python
[14]: if __name__ == "__main__":
    plot_figure_convergence_SOCP(n=50, p=5, m=50,
                                 mu_s=[5, 50, 100],
                                 seed=4)
```

信息：正在生成模型参数，拨号值为 0 ...
信息：开始求解第一阶段可行性问题 ...
信息：迭代次数=0，递减量=37.95427972647088，t=1
信息：迭代次数=1，递减量=24.749855944073275，t=1
信息：迭代次数=2，递减量=13.77207772993454，t=1
信息：迭代次数=3，递减量=7.368008500356259，t=1
信息：迭代次数=4，递减量=3.8834131358297936，t=1
信息：迭代次数=5，递减量=1.8738461623627936，t=1
信息：迭代次数=6，递减量=0.1949439911058533，t=1
信息：迭代次数=7，递减量=0.0012959664526953625，t=1
信息：迭代次数=0，递减量=1585.5253665526648，t=0.125
信息：迭代次数=1，递减量=209.75268642840064，t=0.25
信息：迭代次数=2，递减量=26.622262227094282，t=1
信息：迭代次数=3，递减量=9.619474800554645，t=1
信息：迭代次数=4，递减量=2.7004656718052096，t=1
信息：迭代次数=5，递减量=0.4827624710708267，t=1
信息：迭代次数=6，递减量=0.05570131446339902，t=1
信息：迭代次数=7，递减量=0.0013274747611801425，t=1
信息：迭代次数=0，递减量=1301.7192411974872，t=0.125
信息：迭代次数=1，递减量=87.73357379713782，t=0.25
信息：迭代次数=2，递减量=14.025951412213734，t=1
信息：迭代次数=3，递减量=4.419978338772544，t=1
信息：迭代次数=4，递减量=0.9758939992119154，t=1
信息：迭代次数=5，递减量=0.08820720938372556，t=1
信息：迭代次数=6，递减量=0.0015052500093123756，t=1
信息：迭代次数=0，递减量=758.9379670503004，t=0.125
信息：迭代次数=1，递减量=71.46448981395139，t=0.5
信息：迭代次数=2，递减量=3.785101121983318，t=1
信息：迭代次数=3，递减量=1.1341398253401813，t=1
信息：迭代次数=4，递减量=0.2222809929313897，t=1
信息：迭代次数=5，递减量=0.02112494329879803，t=1
信息：迭代次数=6，递减量=0.00026981439888489745，t=1
信息：第一阶段方法检测到可行性
信息：开始求解小型 SOCP ...
信息：迭代次数=0，递减量=4.514994575977495，t=1
信息：迭代次数=1，递减量=0.7541755968280872，t=1
信息：迭代次数=2，递减量=0.2196246169626953，t=1
信息：迭代次数=3，递减量=0.03513024184869508，t=1
信息：迭代次数=4，递减量=0.0010939711332807918，t=1
信息：迭代次数=0，递减量=2.0439761651378743，t=1
信息：迭代次数=1，递减量=0.0427500901239739，t=1
信息：迭代次数=2，递减量=0.0001526642914647026，t=1
信息：迭代次数=0，递减量=46.00596053651215，t=0.5
信息：迭代次数=1，递减量=4.376916569277259，t=1
信息：迭代次数=2，递减量=0.6747795470597849，t=1
信息：迭代次数=3，递减量=0.16837037768923002，t=1
信息：迭代次数=4，递减量=0.013845684052914668，t=1
信息：迭代次数=5，递减量=0.00010598331204049154，t=1
信息：迭代次数=0，递减量=329.534343777604，t=0.125
信息：迭代次数=1，递减量=64.95983305810904，t=0.25
信息：迭代次数=2，递减量=11.423961394211156，t=0.5
信息：迭代次数=3，递减量=0.8473257667218933，t=1
信息：迭代次数=4，递减量=0.01362494367013637，t=1
信息：迭代次数=0，递减量=401.7237599771546，t=0.125
信息：迭代次数=1，递减量=41.601422633973385，t=0.25
信息：迭代次数=2，递减量=9.570968736448691，t=0.5
信息：迭代次数=3，递减量=0.4883114075062041，t=1
信息：迭代次数=4，递减量=0.010763484013422019，t=1
信息：迭代次数=0，递减量=330.52208014835065，t=0.125
信息：迭代次数=1，递减量=32.365787443949955，t=0.5
信息：迭代次数=2，递减量=2.516968720077479，t=1
信息：迭代次数=3，递减量=0.8471844098922063，t=1
信息：迭代次数=4，递减量=0.1426394709928495，t=1
信息：迭代次数=5，递减量=0.006068632773264795，t=1
信息：迭代次数=0，递减量=272.99477318586526，t=0.125
信息：迭代次数=1，递减量=40.48646618120061，t=0.5
信息：迭代次数=2，递减量=2.5602355963283765，t=1
信息：迭代次数=3，递减量=0.392766443431672，t=1
信息：迭代次数=4，递减量=0.010276265225146953，t=1
信息：迭代次数=0，递减量=283.7695073410743，t=0.125
信息：迭代次数=1，递减量=40.693069585864265，t=0.5
信息：迭代次数=2，递减量=2.5807330175459136，t=1
信息：迭代次数=3，递减量=0.371243198188165，t=1
信息：迭代次数=4，递减量=0.0077569846391085055，t=1
信息：迭代次数=0，递减量=286.9182799132759，t=0.125
信息：迭代次数=1，递减量=40.55061879816205，t=0.5
信息：迭代次数=2，递减量=2.5439498384126207，t=1
信息：迭代次数=3，递减量=0.35958052887675485，t=1
信息：迭代次数=4，递减量=0.007186656234320226，t=1
信息：迭代次数=0，递减量=287.5582596827113，t=0.125
信息：迭代次数=1，递减量=40.52066532451579，t=0.5
信息：迭代次数=2，递减量=2.5364202667524385，t=1
信息：迭代次数=3，递减量=0.35741428954962307，t=1
信息：迭代次数=4，递减量=0.007097073631884842，t=1
信息：开始求解第一阶段可行性问题 ...
信息：迭代次数=0，递减量=37.95427972647088，t=1
信息：迭代次数=1，递减量=24.749855944073275，t=1
信息：迭代次数=2，递减量=13.77207772993454，t=1
信息：迭代次数=3，递减量=7.368008500356259，t=1
信息：迭代次数=4，递减量=3.8834131358297936，t=1
信息：迭代次数=5，递减量=1.8738461623627936，t=1
信息：迭代次数=6，递减量=0.1949439911058533，t=1
信息：迭代次数=7，递减量=0.0012959664526953625，t=1
信息：迭代次数=0，递减量=237929.37838831448，t=0.015625
信息：迭代次数=1，递减量=7267.615736083456，t=0.03125
信息：迭代次数=2，递减量=2725.310443093986，t=0.0625
信息：迭代次数=3，递减量=584.8594091053845，t=0.125
信息：迭代次数=4，递减量=98.87205576385348，t=0.25
信息：迭代次数=5，递减量=14.430933111407022，t=1
信息：迭代次数=6，递减量=4.680713734559329，t=1
信息：迭代次数=7，递减量=0.903125435729419，t=1
信息：迭代次数=8，递减量=0.048167574447586486，t=1
信息：迭代次数=9，递减量=0.00021045859486518186，t=1
信息：迭代次数=0，递减量=99739.19283911122，t=0.0078125
信息：迭代次数=1，递减量=31933.822655165357，t=0.015625
信息：迭代次数=2，递减量=7796.414546515696，t=0.03125
信息：迭代次数=3，递减量=1687.9014427176203，t=0.0625
信息：迭代次数=4，递减量=337.1449009390198，t=0.125
信息：迭代次数=5，递减量=61.799044456967394，t=0.5
信息：迭代次数=6，递减量=4.950678876774859，t=1
信息：迭代次数=7，递减量=1.283100558949231，t=1
信息：迭代次数=8，递减量=0.12414817140383588，t=1
信息：迭代次数=9，递减量=0.002894717181246839，t=1
信息：第一阶段方法检测到可行性
信息：开始求解小型 SOCP ...
信息：迭代次数=0，递减量=20.08382425079082，t=1
信息：迭代次数=1，递减量=7.509619828205679，t=1
信息：迭代次数=2，递减量=1.7466672636007985，t=1
信息：迭代次数=3，递减量=0.8472901167883874，t=1
信息：迭代次数=4，递减量=0.697667558133126，t=1
信息：迭代次数=5，递减量=0.48050332775918436，t=1
信息：迭代次数=6，递减量=0.22342154518043453，t=1
信息：迭代次数=7，递减量=0.04669824328652322，t=1
信息：迭代次数=8，递减量=0.001966945645947252，t=1
信息：迭代次数=0，递减量=306.7188314540409，t=0.125
信息：迭代次数=1，递减量=164.61715599814457，t=0.25
信息：迭代次数=2，递减量=27.772573578736463，t=0.5
信息：迭代次数=3，递减量=2.343521744815109，t=1
信息：迭代次数=4，递减量=0.0993144435848661，t=1
信息：迭代次数=5，递减量=0.00193633400009714，t=1
信息：迭代次数=0，递减量=58310.04305830455，t=0.0078125
信息：迭代次数=1，递减量=21167.698864649545，t=0.015625
信息：迭代次数=2，递减量=6071.274922829097，t=0.03125
信息：迭代次数=3，递减量=1298.407598056568，t=0.0625
信息：迭代次数=4，递减量=346.0410326605173，t=0.125
信息：迭代次数=5，递减量=44.35733289555058，t=0.25
信息：迭代次数=6，递减量=4.4953199061222655，t=1
信息：迭代次数=7，递减量=1.302688171114463，t=1
信息：迭代次数=8，递减量=0.1582681404784396，t=1
信息：迭代次数=9，递减量=0.004804117989903951，t=1
信息：迭代次数=0，递减量=40837.21725190776，t=0.015625
信息：迭代次数=1，递减量=2499.4896717149823，t=0.0625

信息：迭代次数=2，递减量=84.57197272533757，t=0.25
信息：迭代次数=3，递减量=1.8933557860408818，t=1
信息：迭代次数=4，递减量=0.3623194904122108，t=1
信息：迭代次数=5，递减量=0.02093936839978055，t=1
信息：迭代次数=6，递减量=0.00012777952902744987，t=1
信息：迭代次数=0，递减量=43144.9015803223，t=0.015625
信息：迭代次数=1，递减量=2076.884196703453，t=0.0625
信息：迭代次数=2，递减量=147.1096942917544，t=0.25
信息：迭代次数=3，递减量=0.18893235499743627，t=1
信息：迭代次数=4，递减量=0.002222291836607861，t=1
信息：开始求解第一阶段可行性问题 ...
信息：迭代次数=0，递减量=37.95427972647088，t=1
信息：迭代次数=1，递减量=24.749855944073275，t=1
信息：迭代次数=2，递减量=13.77207772993454，t=1
信息：迭代次数=3，递减量=7.368008500356259，t=1
信息：迭代次数=4，递减量=3.8834131358297936，t=1
信息：迭代次数=5，递减量=1.8738461623627936，t=1
信息：迭代次数=6，递减量=0.1949439911058533，t=1
信息：迭代次数=7，递减量=0.0012959664526953625，t=1
信息：迭代次数=0，递减量=971239.6867716049，t=0.0078125
信息：迭代次数=1，递减量=28815.405802421366，t=0.015625
信息：迭代次数=2，递减量=11222.218642486194，t=0.03125
信息：迭代次数=3，递减量=2590.567078897778，t=0.0625
信息：迭代次数=4，递减量=505.5297765314901，t=0.125
信息：迭代次数=5，递减量=100.5397218598541，t=0.25
信息：迭代次数=6，递减量=13.887612342160372，t=1
信息：迭代次数=7，递减量=4.613040160790737，t=1
信息：迭代次数=8，递减量=0.8634490585079782，t=1
信息：迭代次数=9，递减量=0.03914057657070816，t=1
信息：迭代次数=10，递减量=0.00011581103228482399，t=1
信息：第一阶段方法检测到可行性
信息：开始求解小型二阶锥规划 ...
信息：迭代次数=0，递减量=1.5608044348534071，t=1
信息：迭代次数=1，递减量=0.12528982748135276，t=1
信息：迭代次数=2，递减量=0.005161460877405266，t=1
信息：迭代次数=0，递减量=1252.0666797699444，t=0.0625
信息：迭代次数=1，递减量=775.2688325752499，t=0.125
信息：迭代次数=2，递减量=148.43047985223973，t=0.25
信息：迭代次数=3，递减量=23.445298119625804，t=0.5
信息：迭代次数=4，递减量=3.3558116540127916，t=1
信息：迭代次数=5，递减量=0.7576363311551142，t=1
信息：迭代次数=6，递减量=0.3814361714703183，t=1
信息：迭代次数=7，递减量=0.11496264075989139，t=1
信息：迭代次数=8，递减量=0.010135523353465861，t=1
信息：迭代次数=9，递减量=8.012148257075373e-05，t=1
信息：迭代次数=0，递减量=247596.65625760157，t=0.00390625
信息：迭代次数=1，递减量=82141.80799516634，t=0.0078125
信息：迭代次数=2，递减量=20038.327053031015，t=0.015625
信息：迭代次数=3，递减量=6078.890209998268，t=0.03125
信息：迭代次数=4，递减量=999.4916599649623，t=0.0625
信息：迭代次数=5，递减量=184.66449937360485，t=0.25
信息：迭代次数=6，递减量=2.8606080496206943，t=1
信息：迭代次数=7，递减量=1.0500119045681129，t=1
信息：迭代次数=8，递减量=0.3570997265468012，t=1
信息：迭代次数=9，递减量=0.08932909418717963，t=1
信息：迭代次数=10，递减量=0.007262702611821729，t=1
信息：迭代次数=11，递减量=4.7854027122823586e-05，t=1
信息：迭代次数=0，递减量=172799.58834496298，t=0.0078125
信息：迭代次数=1，递减量=8936.609238305104，t=0.03125
信息：迭代次数=2，递减量=657.6182348079251，t=0.125
信息：迭代次数=3，递减量=12.144370192762452，t=0.5
信息：迭代次数=4，递减量=0.2193704399366727，t=1
信息：迭代次数=5，递减量=0.0044208063879492155，t=1
信息：迭代次数=0，递减量=176293.5901381313，t=0.0078125
信息：迭代次数=1，递减量=8456.9836813303，t=0.03125
信息：迭代次数=2，递减量=718.049343659341，t=0.125
信息：迭代次数=3，递减量=5.250445907150096，t=1
信息：迭代次数=4，递减量=1.532974851092872，t=1
信息：迭代次数=5，递减量=0.1310687820251829，t=1
信息：迭代次数=6，递减量=0.0009701594724666352，t=1

![](img/b015cc96619af130165835e8cb024601_449_0.png)

[15]: plot_Newton_iterations_vs_mu(n=50, p=5, m=50,
    mu_s=[2 * x for x in range(1, 5, 4)] + [10 * x for x in range(2, 12, 4)],
    n_dial=3)

信息：在生成模型参数时，拨号 0 ...
信息：在生成模型参数时，拨号 1 ...
信息：迭代次数=0，递减量=18.800689147433044，t=1
信息：迭代次数=1，递减量=8.13681544291589，t=1
信息：迭代次数=2，递减量=3.069297871388761，t=1
信息：迭代次数=3，递减量=2.2486466918789283，t=1
信息：迭代次数=4，递减量=1.9802072629856307，t=1
信息：迭代次数=5，递减量=1.1391375410579654，t=1
信息：迭代次数=6，递减量=0.250980164163911，t=1
信息：迭代次数=7，递减量=0.007640627511216318，t=1
信息：迭代次数=0，递减量=97.96135757900886，t=0.5
信息：迭代次数=1，递减量=0.09244571890137153，t=1
信息：迭代次数=2，递减量=0.0008658100124455144，t=1
信息：迭代次数=0，递减量=92.30021534803592，t=0.5
信息：迭代次数=1，递减量=0.8592272087557491，t=1
信息：迭代次数=2，递减量=0.11150091195875833，t=1
信息：迭代次数=3，递减量=0.005078636222265145，t=1
信息：迭代次数=0，递减量=78.97895485369506，t=0.5
信息：迭代次数=1，递减量=1.9075418515195202，t=1
信息：迭代次数=2，递减量=0.41721564748258533，t=1
信息：迭代次数=3，递减量=0.0322305327297166，t=1
信息：迭代次数=4，递减量=0.00029907745675717247，t=1
信息：迭代次数=0，递减量=65.21042638800967，t=0.5
信息：迭代次数=1，递减量=1.267324985583807，t=1
信息：迭代次数=2，递减量=0.21296336534759308，t=1
信息：迭代次数=3，递减量=0.019746764114616042，t=1
信息：迭代次数=4，递减量=0.00028315025344221895，t=1
信息：迭代次数=0，递减量=57.647134254129234，t=0.5
信息：迭代次数=1，递减量=0.5985176588764334，t=1
信息：迭代次数=2，递减量=0.025310225032382772，t=1
信息：迭代次数=3，递减量=0.00010218380423313452，t=1
信息：迭代次数=0，递减量=53.75940535407657，t=0.5
信息：迭代次数=1，递减量=0.42506969935181255，t=1
信息：迭代次数=2，递减量=0.009736738549730327，t=1
信息：迭代次数=0，递减量=50.29811132755692，t=0.5
信息：迭代次数=1，递减量=0.5364447119060869，t=1
信息：迭代次数=2，递减量=0.017908039941970433，t=1
信息：迭代次数=3，递减量=4.0679688383249784e-05，t=1
信息：迭代次数=0，递减量=45.81055520234967，t=0.5
信息：迭代次数=1，递减量=0.7619162212765938，t=1
信息：迭代次数=2，递减量=0.08986109359801979，t=1
信息：迭代次数=3，递减量=0.0032624652854115897，t=1
信息：第一阶段方法检测到可行性
信息：迭代次数=0，递减量=9.104651577496988，t=1
信息：迭代次数=1，递减量=1.648447232910209，t=1
信息：迭代次数=2，递减量=0.675124398856386，t=1
信息：迭代次数=3，递减量=0.13816255987853177，t=1
信息：迭代次数=4，递减量=0.005608350789796698，t=1
信息：迭代次数=0，递减量=0.02283619493353047，t=1
信息：迭代次数=0，递减量=0.08905180718133665，t=1
信息：迭代次数=1，递减量=0.00010656473757249084，t=1
信息：迭代次数=0，递减量=0.34762797625238373，t=1
信息：迭代次数=1，递减量=0.0019971210437642636，t=1
信息：迭代次数=0，递减量=1.2815035437857971，t=1
信息：迭代次数=1，递减量=0.03766168948640773，t=1
信息：迭代次数=2，递减量=0.00011439182654464675，t=1
信息：迭代次数=0，递减量=4.144155124580109，t=1
信息：迭代次数=1，递减量=0.5898589938670704，t=1
信息：迭代次数=2，递减量=0.04177178661996125，t=1
信息：迭代次数=3，递减量=0.0002832771743699923，t=1
信息：迭代次数=0，递减量=9.823364669995055，t=0.5
信息：迭代次数=1，递减量=0.40898397469446657，t=1
信息：迭代次数=2，递减量=0.006555887616287998，t=1
信息：迭代次数=0，递减量=13.629837873547322，t=0.5
信息：迭代次数=1，递减量=0.45122744940777526，t=1
信息：迭代次数=2，递减量=0.019435509103360837，t=1
信息：迭代次数=3，递减量=0.00020514141276184805，t=1
信息：迭代次数=0，递减量=15.317943926346043，t=0.5
信息：迭代次数=1，递减量=0.5778625124401464，t=1
信息：迭代次数=2，递减量=0.015320155730062469，t=1
信息：迭代次数=3，递减量=4.720620812873862e-05，t=1
信息：迭代次数=0，递减量=16.63649425832147，t=0.5
信息：迭代次数=1，递减量=0.7223828578422479，t=1
信息：迭代次数=2，递减量=0.10945181301380037，t=1
信息：迭代次数=3，递减量=0.00932264060826192，t=1
信息：迭代次数=4，递减量=7.751466545522443e-05，t=1
信息：迭代次数=0，递减量=18.030809424221907，t=0.5
信息：迭代次数=1，递减量=0.3634815467380793，t=1
信息：迭代次数=2，递减量=0.017088468739622907，t=1
信息：迭代次数=3，递减量=0.00010848209713543179，t=1
信息：迭代次数=0，递减量=18.101068758077368，t=0.5
信息：迭代次数=1，递减量=0.1931238565933786，t=1
信息：迭代次数=2，递减量=0.011208444967945735，t=1
信息：迭代次数=3，递减量=9.792065419988331e-05，t=1
信息：迭代次数=0，递减量=18.077716052641115，t=0.5
信息：迭代次数=1，递减量=0.04181270928511152，t=1
信息：迭代次数=2，递减量=0.00039848804864935365，t=1
信息：迭代次数=0，递减量=18.032881474082927，t=0.5
信息：迭代次数=1，递减量=0.011041583497300993，t=1

信息：迭代次数=0，递减量=17.9655324577983，t=0.5
信息：迭代次数=1，递减量=0.0028704686404969603，t=1
信息：迭代次数=0，递减量=17.990817785677553，t=0.5
信息：迭代次数=1，递减量=0.0007826466973934249，t=1
信息：迭代次数=0，递减量=17.99718126719606，t=0.5
信息：迭代次数=1，递减量=0.00019979665662455467，t=1
信息：迭代次数=0，递减量=17.999133146115547，t=0.5
信息：迭代次数=1，递减量=5.049673375398296e-05，t=1
信息：迭代次数=0，递减量=17.9997063484819，t=0.5
信息：迭代次数=0，递减量=18.000219356303617，t=0.5
信息：迭代次数=0，递减量=17.999781268824446，t=0.5
信息：迭代次数=0，递减量=18.800689147433044，t=1
信息：迭代次数=1，递减量=8.13681544291589，t=1
信息：迭代次数=2，递减量=3.069297871388761，t=1
信息：迭代次数=3，递减量=2.2486466918789283，t=1
信息：迭代次数=4，递减量=1.9802072629856307，t=1
信息：迭代次数=5，递减量=1.1391375410579654，t=1
信息：迭代次数=6，递减量=0.250980164163911，t=1
信息：迭代次数=7，递减量=0.007640627511216318，t=1
信息：迭代次数=0，递减量=35370.111416203654，t=0.03125
信息：迭代次数=1，递减量=3999.9040638512192，t=0.0625
信息：迭代次数=2，递减量=801.4998759364661，t=0.125
信息：迭代次数=3，递减量=130.31153852048882，t=0.25
信息：迭代次数=4，递减量=17.53324933057491，t=1
信息：迭代次数=5，递减量=5.610505160873516，t=1
信息：迭代次数=6，递减量=0.7158478851590755，t=1
信息：迭代次数=7，递减量=0.013797440274516315，t=1
信息：迭代次数=0，递减量=20267.290392937626，t=0.03125
信息：迭代次数=1，递减量=2239.9018985317384，t=0.0625
信息：迭代次数=2，递减量=565.2074534122634，t=0.125
信息：迭代次数=3，递减量=101.09132502459785，t=0.25
信息：迭代次数=4，递减量=12.335914283478708，t=1
信息：迭代次数=5，递减量=4.670602614999503，t=1
信息：迭代次数=6，递减量=1.36711865000325，t=1
信息：迭代次数=7，递减量=0.19462994813720885，t=1
信息：迭代次数=8，递减量=0.007803677767664775，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=14.627492367580151，t=1
信息：迭代次数=1，递减量=2.6964869395594686，t=1
信息：迭代次数=2，递减量=1.0657019099883185，t=1
信息：迭代次数=3，递减量=0.4012350091833395，t=1
信息：迭代次数=4，递减量=0.08181169420981133，t=1
信息：迭代次数=5，递减量=0.005322114499288664，t=1
信息：迭代次数=6，递减量=2.5214662198788804e-05，t=1
信息：迭代次数=0，递减量=8.195298610289594，t=1
信息：迭代次数=1，递减量=1.441473921627634，t=1
信息：迭代次数=2，递减量=0.25906469086184886，t=1
信息：迭代次数=3，递减量=0.011062112646036206，t=1
信息：迭代次数=4，递减量=2.639261385916129e-05，t=1
信息：迭代次数=0，递减量=2069.090182626788，t=0.0625
信息：迭代次数=1，递减量=302.61062614242985，t=0.125
信息：迭代次数=2，递减量=47.30753551650534，t=0.25
信息：迭代次数=3，递减量=12.06497937721427，t=0.5
信息：迭代次数=4，递减量=0.6253426981272658，t=1
信息：迭代次数=5，递减量=0.016965090526546153，t=1
信息：迭代次数=6，递减量=4.053956566743711e-05，t=1
信息：迭代次数=0，递减量=6352.334819761726，t=0.03125
信息：迭代次数=1，递减量=982.490645750181，t=0.0625
信息：迭代次数=2，递减量=235.09838214215836，t=0.125
信息：迭代次数=3，递减量=41.84377599544315，t=0.5
信息：迭代次数=4，递减量=2.9518967560568807，t=1
信息：迭代次数=5，递减量=0.5256354229647753，t=1
信息：迭代次数=6，递减量=0.018583932151872932，t=1
信息：迭代次数=7，递减量=3.349669969521215e-05，t=1
信息：迭代次数=0，递减量=6501.807793643311，t=0.03125
信息：迭代次数=1，递减量=913.1513428318972，t=0.125
信息：迭代次数=2，递减量=0.38748421338238725，t=1
信息：迭代次数=3，递减量=0.016472198340158423，t=1
信息：迭代次数=4，递减量=4.601824516861003e-05，t=1
信息：迭代次数=0，递减量=6497.934919902889，t=0.03125
信息：迭代次数=1，递减量=913.7853552959112，t=0.125
信息：迭代次数=2，递减量=0.2236400108755267，t=1
信息：迭代次数=3，递减量=0.00280268470402837，t=1
信息：迭代次数=0，递减量=18.800689147433044，t=1
信息：迭代次数=1，递减量=8.13681544291589，t=1
信息：迭代次数=2，递减量=3.069297871388761，t=1
信息：迭代次数=3，递减量=2.2486466918789283，t=1
信息：迭代次数=4，递减量=1.9802072629856307，t=1
信息：迭代次数=5，递减量=1.1391375410579654，t=1
信息：迭代次数=6，递减量=0.250980164163911，t=1
信息：迭代次数=7，递减量=0.007640627511216318，t=1
信息：迭代次数=0，递减量=341064.1352052089，t=0.0078125
信息：迭代次数=1，递减量=88355.34380528497，t=0.015625
信息：迭代次数=2，递减量=16862.850503677997，t=0.03125
信息：迭代次数=3，递减量=3118.5054397152267，t=0.0625
信息：迭代次数=4，递减量=669.3830472605998，t=0.125
信息：迭代次数=5，递减量=125.76296037608847，t=0.5
信息：迭代次数=6，递减量=10.489915248387167，t=1
信息：迭代次数=7，递减量=5.616267167668857，t=1
信息：迭代次数=8，递减量=2.545978352501552，t=1
信息：迭代次数=9，递减量=1.0956389564254203，t=1
信息：迭代次数=10，递减量=0.45891393287483884，t=1
信息：迭代次数=11，递减量=0.11491264515926183，t=1
信息：迭代次数=12，递减量=0.007550062648835816，t=1
信息：迭代次数=13，递减量=2.9484571939131388e-05，t=1
信息：迭代次数=0，递减量=176476.54525000064，t=0.0078125
信息：迭代次数=1，递减量=41931.356741807664，t=0.015625
信息：迭代次数=2，递减量=8968.790382749032，t=0.03125
信息：迭代次数=3，递减量=1643.6973481831267，t=0.0625
信息：迭代次数=4，递减量=281.8080091252701，t=0.125
信息：迭代次数=5，递减量=55.16341213288516，t=0.5
信息：迭代次数=6，递减量=4.506168034306186，t=1
信息：迭代次数=7，递减量=1.3123754723534105，t=1
信息：迭代次数=8，递减量=0.16135229925786318，t=1
信息：迭代次数=9，递减量=0.004464259093862898，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=21.9388155744113，t=1
信息：迭代次数=1，递减量=5.5379141992938195，t=1
信息：迭代次数=2，递减量=0.6468937007132791，t=1
信息：迭代次数=3，递减量=0.042186102013134025，t=1
信息：迭代次数=4，递减量=0.0009828336206234665，t=1
信息：迭代次数=0，递减量=79.02439468391567，t=0.25
信息：迭代次数=1，递减量=23.403645905302824，t=0.5
信息：迭代次数=2，递减量=1.9085571865893067，t=1
信息：迭代次数=3，递减量=0.08201279664596815，t=1
信息：迭代次数=4，递减量=0.000643495134003321，t=1
信息：迭代次数=0，递减量=46960.729537435385，t=0.0078125
信息：迭代次数=1，递减量=14023.871806739551，t=0.015625
信息：迭代次数=2，递减量=4535.078061676359，t=0.03125
信息：迭代次数=3，递减量=1272.7276056629594，t=0.0625
信息：迭代次数=4，递减量=300.31457409018077，t=0.125
信息：迭代次数=5，递减量=45.62727381970217，t=0.25
信息：迭代次数=6，递减量=5.6123097949947836，t=1
信息：迭代次数=7，递减量=1.8298141872602531，t=1
信息：迭代次数=8，递减量=0.21966047591061957，t=1
信息：迭代次数=9，递减量=0.004584723804610939，t=1
信息：迭代次数=0，递减量=62772.082100408115，t=0.0078125
信息：迭代次数=1，递减量=17658.53591677425，t=0.03125
信息：迭代次数=2，递减量=3.454507939606806，t=1
信息：迭代次数=3，递减量=1.4383310868519967，t=1
信息：迭代次数=4，递减量=0.7150589244695127，t=1
信息：迭代次数=5，递减量=0.4242247539017841，t=1
信息：迭代次数=6，递减量=0.15605099324147662，t=1
信息：迭代次数=7，递减量=0.0184161383933161，t=1
信息：迭代次数=8，递减量=0.00023136786475926505，t=1
信息：迭代次数=0，递减量=62656.115971786916，t=0.015625
信息：迭代次数=1，递减量=244.90452811470107，t=0.25
信息：迭代次数=2，递减量=7.320157428107242，t=1
信息：迭代次数=3，递减量=3.0680569260398873，t=1
信息：迭代次数=4，递减量=0.5855990242242249，t=1
信息：迭代次数=5，递减量=0.027643135559539324，t=1
信息：迭代次数=6，递减量=0.00010643059010607335，t=1
信息：迭代次数=0，递减量=18.800689147433044，t=1
信息：迭代次数=1，递减量=8.13681544291589，t=1
信息：迭代次数=2，递减量=3.069297871388761，t=1
信息：迭代次数=3，递减量=2.2486466918789283，t=1
信息：迭代次数=4，递减量=1.9802072629856307，t=1
信息：迭代次数=5，递减量=1.1391375410579654，t=1
信息：迭代次数=6，递减量=0.250980164163911，t=1
信息：迭代次数=7，递减量=0.007640627511216318，t=1
信息：迭代次数=0，递减量=960291.218446866，t=0.00390625
信息：迭代次数=1，递减量=338217.7312976448，t=0.0078125
信息：迭代次数=2，递减量=75371.14198445747，t=0.015625
信息：迭代次数=3，递减量=13634.996109115626，t=0.03125
信息：迭代次数=4，递减量=3054.544645259839，t=0.0625
信息：迭代次数=5，递减量=658.2855935262769，t=0.125
信息：迭代次数=6，递减量=122.28869571403004，t=0.25
信息：迭代次数=7，递减量=15.959682955525706，t=1
信息：迭代次数=8，递减量=5.252611812895386，t=1
信息：迭代次数=9，递减量=0.9097790880051101，t=1
信息：迭代次数=10，递减量=0.03465962827931309，t=1
信息：迭代次数=11，递减量=8.198517100091133e-05，t=1
信息：迭代次数=0，递减量=466510.14478017855，t=0.00390625
信息：迭代次数=1，递减量=148486.13738738868，t=0.0078125
信息：迭代次数=2，递减量=32251.208909995526，t=0.015625
信息：迭代次数=3，递减量=5791.247432127631，t=0.03125
信息：迭代次数=4，递减量=1258.4770556392625，t=0.0625
信息：迭代次数=5，递减量=297.23014740329313，t=0.25
信息：迭代次数=6，递减量=9.169130859819212，t=1
信息：迭代次数=7，递减量=5.110405218315192，t=1
信息：迭代次数=8，递减量=2.2220910986200915，t=1
信息：迭代次数=9，递减量=0.6924335069529666，t=1
信息：迭代次数=10，递减量=0.1130065751999327，t=1
信息：迭代次数=11，递减量=0.004358940863246422，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=22.61368506275284，t=1
信息：迭代次数=1，递减量=6.224459463268808，t=1
信息：迭代次数=2，递减量=0.6697081741770681，t=1
信息：迭代次数=3，递减量=0.016735750234934968，t=1
信息：迭代次数=4，递减量=7.876327588362449e-05，t=1
信息：迭代次数=0，递减量=222.49857827896082，t=0.125
信息：迭代次数=1，递减量=109.88076626044351，t=0.25
信息：迭代次数=2，递减量=17.826368963228383，t=0.5
信息：迭代次数=3，递减量=0.7114695348966187，t=1
信息：迭代次数=4，递减量=0.018400393699193565，t=1
信息：迭代次数=5，递减量=3.2123637362149004e-05，t=1
信息：迭代次数=0，递减量=142843.1141125431，t=0.00390625
信息：迭代次数=1，递减量=57065.268668422344，t=0.0078125
信息：迭代次数=2，递减量=17682.023555679014，t=0.015625
信息：迭代次数=3，递减量=5562.515708222118，t=0.03125
信息：迭代次数=4，递减量=1105.6273493468989，t=0.0625
信息：迭代次数=5，递减量=234.78458562921713，t=0.125

信息：迭代次数=6，递减量=41.14426712756938，t=0.5
信息：迭代次数=7，递减量=2.746885820630427，t=1
信息：迭代次数=8，递减量=0.44549330164502965，t=1
信息：迭代次数=9，递减量=0.012452675707843301，t=1
信息：迭代次数=0，递减量=176238.1552173153，t=0.0078125
信息：迭代次数=1，递减量=8482.72722680373，t=0.03125
信息：迭代次数=2，递减量=711.8247597356888，t=0.125
信息：迭代次数=3，递减量=7.046985155783595，t=0.5
信息：迭代次数=4，递减量=0.1500513506502941，t=1
信息：迭代次数=5，递减量=0.0016876339501552598，t=1
信息：迭代次数=0，递减量=176384.40042439566，t=0.0078125
信息：迭代次数=1，递减量=8445.955856907742，t=0.03125
信息：迭代次数=2，递减量=719.2910316625661，t=0.125
信息：迭代次数=3，递减量=5.17503257494402，t=1
信息：迭代次数=4，递减量=1.488036915577413，t=1
信息：迭代次数=5，递减量=0.12308141726140649，t=1
信息：迭代次数=6，递减量=0.000843418459066342，t=1
信息：正在生成模型参数中拨号0 ...
信息：迭代次数=0，递减量=35.238251778350275，t=1
信息：迭代次数=1，递减量=19.79425976754826，t=1
信息：迭代次数=2，递减量=9.287412610611963，t=1
信息：迭代次数=3，递减量=4.704610573533693，t=1
信息：迭代次数=4，递减量=2.6276364247248116，t=1
信息：迭代次数=5，递减量=1.278410260055292，t=1
信息：迭代次数=6，递减量=0.3064446757405267，t=1
信息：迭代次数=7，递减量=0.011333869848932313，t=1
信息：迭代次数=0，递减量=99.03424866737782，t=0.5
信息：迭代次数=1，递减量=0.014899887233102638，t=1
信息：迭代次数=0，递减量=96.46352653865038，t=0.5
信息：迭代次数=1，递减量=0.17236517375184168，t=1
信息：迭代次数=2，递减量=0.0022718059780452013，t=1
信息：迭代次数=0，递减量=88.71986257940218，t=0.5
信息：迭代次数=1，递减量=0.9251638489983651，t=1
信息：迭代次数=2，递减量=0.06505455905300202，t=1
信息：迭代次数=3，递减量=0.0006694795249563857，t=1
信息：迭代次数=0，递减量=74.15206774367674，t=0.5
信息：迭代次数=1，递减量=1.501998313072365，t=1
信息：迭代次数=2，递减量=0.14003560639763818，t=1
信息：迭代次数=3，递减量=0.0019016052350980914，t=1
信息：迭代次数=0，递减量=59.98431724539382，t=0.5
信息：迭代次数=1，递减量=1.20927116815222，t=1
信息：迭代次数=2，递减量=0.09130193189729804，t=1
信息：迭代次数=3，递减量=0.0007784422717880756，t=1
信息：迭代次数=0，递减量=50.50817082578758，t=0.5
信息：迭代次数=1，递减量=0.8981962881982877，t=1
信息：迭代次数=2，递减量=0.06460515301260651，t=1
信息：迭代次数=3，递减量=0.0010390644707527017，t=1
信息：迭代次数=0，递减量=44.705952200625624，t=0.5
信息：迭代次数=1，递减量=0.7309805376520047，t=1
信息：迭代次数=2，递减量=0.04579438435672395，t=1
信息：迭代次数=3，递减量=0.0005476922109493174，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=4.884458680185839，t=1
信息：迭代次数=1，递减量=0.36394934669327716，t=1
信息：迭代次数=2，递减量=0.03148746590978148，t=1
信息：迭代次数=3，递减量=0.0006924489381773935，t=1
信息：迭代次数=0，递减量=0.03459290826990573，t=1
信息：迭代次数=0，递减量=0.13975275376957755，t=1
信息：迭代次数=1，递减量=0.00016336942707634577，t=1
信息：迭代次数=0，递减量=0.5603966874080577，t=1
信息：迭代次数=1，递减量=0.0026916004921988526，t=1
信息：迭代次数=0，递减量=2.1923638304061086，t=1
信息：迭代次数=1，递减量=0.05413949162209435，t=1
信息：迭代次数=2，递减量=0.00026598033467251504，t=1
信息：迭代次数=0，递减量=7.497889600544088，t=1
信息：迭代次数=1，递减量=1.1232497608218082，t=1
信息：迭代次数=2，递减量=0.13168468464863212，t=1
信息：迭代次数=3，递减量=0.003466454898789684，t=1
信息：迭代次数=0，递减量=17.624698371916125，t=0.5
信息：迭代次数=1，递减量=0.7958062332709013，t=1
信息：迭代次数=2，递减量=0.01224517748466884，t=1
信息：迭代次数=0，递减量=24.615709994203762，t=0.5
信息：迭代次数=1，递减量=0.6851506532618612，t=1
信息：迭代次数=2，递减量=0.07002701618275908，t=1
信息：迭代次数=3，递减量=0.002781668797656172，t=1
信息：迭代次数=0，递减量=22.834896480915777，t=0.5
信息：迭代次数=1，递减量=1.5479064040570876，t=1
信息：迭代次数=2，递减量=0.9836656138210066，t=1
信息：迭代次数=3，递减量=0.9241392598512559，t=1
信息：迭代次数=4，递减量=0.8526939057500769，t=1
信息：迭代次数=5，递减量=0.7243839784743651，t=1
信息：迭代次数=6，递减量=0.5183663695357497，t=1
信息：迭代次数=7，递减量=0.2596695339477162，t=1
信息：迭代次数=8，递减量=0.06251483765993335，t=1
信息：迭代次数=9，递减量=0.0034529961782583524，t=1
信息：迭代次数=0，递减量=21.331239867774265，t=0.5
信息：迭代次数=1，递减量=0.49168884367425214，t=1
信息：迭代次数=2，递减量=0.025400730889627007，t=1
信息：迭代次数=3，递减量=0.00020228840025418945，t=1
信息：迭代次数=0，递减量=19.42952466645825，t=0.5
信息：迭代次数=1，递减量=0.3341951215644455，t=1
信息：迭代次数=2，递减量=0.017919110446317145，t=1
信息：迭代次数=3，递减量=0.00013068966730761248，t=1
信息：迭代次数=0，递减量=18.169509554351315，t=0.5
信息：迭代次数=1，递减量=0.13517997902109036，t=1
信息：迭代次数=2，递减量=0.0019408352232602353，t=1
信息：迭代次数=0，递减量=18.131326945513727，t=0.5
信息：迭代次数=1，递减量=0.029891042285577412，t=1
信息：迭代次数=2，递减量=0.0001157389984979837，t=1
信息：迭代次数=0，递减量=18.164583091261747，t=0.5
信息：迭代次数=1，递减量=0.005458150465364593，t=1
信息：迭代次数=0，递减量=18.094914345938136，t=0.5
信息：迭代次数=1，递减量=0.001187997499165356，t=1
信息：迭代次数=0，递减量=18.06282029506042，t=0.5
信息：迭代次数=1，递减量=0.00028632980246047425，t=1
信息：迭代次数=0，递减量=18.03499759619404，t=0.5
信息：迭代次数=1，递减量=7.201087323949535e-05，t=1
信息：迭代次数=0，递减量=18.018374250895114，t=0.5
信息：迭代次数=0，递减量=17.991534095331623，t=0.5
信息：迭代次数=0，递减量=18.01340409208457，t=0.5
信息：迭代次数=0，递减量=17.989006378157285，t=0.5
信息：迭代次数=0，递减量=35.238251778350275，t=1
信息：迭代次数=1，递减量=19.79425976754826，t=1
信息：迭代次数=2，递减量=9.287412610611963，t=1
信息：迭代次数=3，递减量=4.704610573533693，t=1
信息：迭代次数=4，递减量=2.6276364247248116，t=1
信息：迭代次数=5，递减量=1.278410260055292，t=1
信息：迭代次数=6，递减量=0.3064446757405267，t=1
信息：迭代次数=7，递减量=0.011333869848932313，t=1
信息：迭代次数=0，递减量=35759.78766701067，t=0.03125
信息：迭代次数=1，递减量=4597.535785322403，t=0.0625
信息：迭代次数=2，递减量=981.3007627283754，t=0.125
信息：迭代次数=3，递减量=143.93110718604962，t=0.25
信息：迭代次数=4，递减量=16.580967301623616，t=1
信息：迭代次数=5，递减量=5.598374578651362，t=1
信息：迭代次数=6，递减量=0.942580686852828，t=1
信息：迭代次数=7，递减量=0.03295364547305571，t=1
信息：迭代次数=8，递减量=6.0213029035705915e-05，t=1
信息：迭代次数=0，递减量=20371.92753219358，t=0.03125
信息：迭代次数=1，递减量=1526.8761555464448，t=0.0625
信息：迭代次数=2，递减量=471.0740128719801，t=0.125
信息：迭代次数=3，递减量=95.33577863923676，t=0.25
信息：迭代次数=4，递减量=12.139280918122278，t=0.5
信息：迭代次数=5，递减量=0.5671920386046627，t=1
信息：迭代次数=6，递减量=0.007932067742265793，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=14.709432797883949，t=1
信息：迭代次数=1，递减量=2.902287418570158，t=1
信息：迭代次数=2，递减量=0.17366714401591038，t=1
信息：迭代次数=3，递减量=0.011334266604629127，t=1
信息：迭代次数=4，递减量=0.00011037272599166493，t=1
信息：迭代次数=0，递减量=12.483619932922634，t=1
信息：迭代次数=1，递减量=1.5959924787880295，t=1
信息：迭代次数=2，递减量=0.6224628251155161，t=1
信息：迭代次数=3，递减量=0.3189122906879787，t=1
信息：迭代次数=4，递减量=0.08393883334625053，t=1
信息：迭代次数=5，递减量=0.005387548914470276，t=1
信息：迭代次数=6，递减量=2.164677179016925e-05，t=1
信息：迭代次数=0，递减量=3761.4742910404784，t=0.03125
信息：迭代次数=1，递减量=1947.2037370982955，t=0.0625
信息：迭代次数=2，递减量=448.3972744918008，t=0.125
信息：迭代次数=3，递减量=53.11353142754116，t=0.25
信息：迭代次数=4，递减量=10.729542959102279，t=0.5
信息：迭代次数=5，递减量=0.6109500918880966，t=1
信息：迭代次数=6，递减量=0.024787860510132872，t=1
信息：迭代次数=7，递减量=9.621110193103713e-05，t=1
信息：迭代次数=0，递减量=7307.248651702395，t=0.03125
信息：迭代次数=1，递减量=755.3243963116523，t=0.0625
信息：迭代次数=2，递减量=215.19419735653167，t=0.25
信息：迭代次数=3，递减量=4.350401572669739，t=1
信息：迭代次数=4，递减量=1.934979148893256，t=1
信息：迭代次数=5，递减量=0.8519487673983281，t=1
信息：迭代次数=6，递减量=0.4158543963181714，t=1
信息：迭代次数=7，递减量=0.1509895537003364，t=1
信息：迭代次数=8，递减量=0.019957854106922166，t=1
信息：迭代次数=9，递减量=0.00034743174897888124，t=1
信息：迭代次数=0，递减量=6540.522656209778，t=0.03125
信息：迭代次数=1，递减量=912.0175149036836，t=0.125
信息：迭代次数=2，递减量=0.2723731090983743，t=1
信息：迭代次数=3，递减量=0.008505272575793272，t=1
信息：迭代次数=0，递减量=6494.362334307905，t=0.03125
信息：迭代次数=1，递减量=914.0804930142004，t=0.125
信息：迭代次数=2，递减量=0.2279396808727247，t=1
信息：迭代次数=3，递减量=0.0029181609921333615，t=1
信息：迭代次数=0，递减量=35.238251778350275，t=1
信息：迭代次数=1，递减量=19.79425976754826，t=1
信息：迭代次数=2，递减量=9.287412610611963，t=1
信息：迭代次数=3，递减量=4.704610573533693，t=1
信息：迭代次数=4，递减量=2.6276364247248116，t=1
信息：迭代次数=5，递减量=1.278410260055292，t=1
信息：迭代次数=6，递减量=0.3064446757405267，t=1
信息：迭代次数=7，递减量=0.011333869848932313，t=1
信息：迭代次数=0，递减量=344822.5092696942，t=0.0078125
信息：迭代次数=1，递减量=93917.917717777046，t=0.015625
信息：迭代次数=2，递减量=20388.042145124393，t=0.03125
信息：迭代次数=3，递减量=3662.254064625298，t=0.0625
信息：迭代次数=4，递减量=634.2483383349232，t=0.125
信息：迭代次数=5，递减量=108.87176979717641，t=0.25
信息：迭代次数=6，递减量=14.366427548390318，t=1
信息：迭代次数=7，递减量=4.605393753484322，t=1
信息：迭代次数=8，递减量=0.8333219333340169，t=1
信息：迭代次数=9，递减量=0.047381122777997574，t=1

信息：迭代次数=10，递减量=0.0003151723560138951，t=1
信息：迭代次数=0，递减量=157212.42195447927，t=0.0078125
信息：迭代次数=1，递减量=35755.06625898888，t=0.015625
信息：迭代次数=2，递减量=8198.281398504372，t=0.03125
信息：迭代次数=3，递减量=1606.2973239818823，t=0.0625
信息：迭代次数=4，递减量=333.7761027999763，t=0.125
信息：迭代次数=5，递减量=64.16737886113486，t=0.5
信息：迭代次数=6，递减量=5.765073785759871，t=1
信息：迭代次数=7，递减量=1.7872422726632，t=1
信息：迭代次数=8，递减量=0.30263703120923985，t=1
信息：迭代次数=9，递减量=0.030454534609300532，t=1
信息：迭代次数=10，递减量=0.0005603722650339365，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=19.14804201742631，t=1
信息：迭代次数=1，递减量=6.09793788950499，t=1
信息：迭代次数=2，递减量=0.5175883602055498，t=1
信息：迭代次数=3，递减量=0.0032851743467392494，t=1
信息：迭代次数=0，递减量=120.37388657721475，t=0.25
信息：迭代次数=1，递减量=50.41168486746101，t=0.5
信息：迭代次数=2，递减量=4.095995982141378，t=1
信息：迭代次数=3，递减量=0.25496299643291825，t=1
信息：迭代次数=4，递减量=0.0047065109338541985，t=1
信息：迭代次数=0，递减量=84836.18316372218，t=0.0078125
信息：迭代次数=1，递减量=22082.328328100397，t=0.015625
信息：迭代次数=2，递减量=4849.310385403399，t=0.03125
信息：迭代次数=3，递减量=1360.311661508073，t=0.0625
信息：迭代次数=4，递减量=206.61803482626226，t=0.125
信息：迭代次数=5，递减量=40.12439655287233，t=0.5
信息：迭代次数=6，递减量=2.7140388175125274，t=1
信息：迭代次数=7，递减量=0.5698406419652218，t=1
信息：迭代次数=8，递减量=0.034838882776178026，t=1
信息：迭代次数=9，递减量=0.00021835069501609147，t=1
信息：迭代次数=0，递减量=63243.67532908141，t=0.015625
信息：迭代次数=1，递减量=295.5511853665029，t=0.125
信息：迭代次数=2，递减量=23.94985617064404，t=0.5
信息：迭代次数=3，递减量=0.92550181987784，t=1
信息：迭代次数=4，递减量=0.16979365289174483，t=1
信息：迭代次数=5，递减量=0.014713195157755283，t=1
信息：迭代次数=6，递减量=0.00019355799687107258，t=1
信息：迭代次数=0，递减量=62676.77581270359，t=0.015625
信息：迭代次数=1，递减量=243.7715581269483，t=0.25
信息：迭代次数=2，递减量=7.068976741721612，t=1
信息：迭代次数=3，递减量=2.808349328125273，t=1
信息：迭代次数=4，递减量=0.4583436175185123，t=1
信息：迭代次数=5，递减量=0.013754329300033572，t=1
信息：迭代次数=0，递减量=35.238251778350275，t=1
信息：迭代次数=1，递减量=19.79425976754826，t=1
信息：迭代次数=2，递减量=9.287412610611963，t=1
信息：迭代次数=3，递减量=4.704610573533693，t=1
信息：迭代次数=4，递减量=2.6276364247248116，t=1
信息：迭代次数=5，递减量=1.278410260055292，t=1
信息：迭代次数=6，递减量=0.3064446757405267，t=1
信息：迭代次数=7，递减量=0.011333869848932313，t=1
信息：迭代次数=0，递减量=970873.6486589349，t=0.0078125
信息：迭代次数=1，递减量=31720.186268225352，t=0.03125
信息：迭代次数=2，递减量=1680.440553049752，t=0.0625
信息：迭代次数=3，递减量=521.0741642619668，t=0.125
信息：迭代次数=4，递减量=104.51924525447009，t=0.25
信息：迭代次数=5，递减量=14.109231280623806，t=1
信息：迭代次数=6，递减量=4.554486876191499，t=1
信息：迭代次数=7，递减量=0.8538188099758098，t=1
信息：迭代次数=8，递减量=0.04716719173428299，t=1
信息：迭代次数=9，递减量=0.00029800713797810055，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=1.9804503981915234，t=1
信息：迭代次数=1，递减量=0.09452742251543597，t=1
信息：迭代次数=2，递减量=0.002228852231216846，t=1
信息：迭代次数=0，递减量=338.9327887152183，t=0.125
信息：迭代次数=1，递减量=213.7958520735775，t=0.25
信息：迭代次数=2，递减量=34.378661296428255，t=0.5
信息：迭代次数=3，递减量=1.69929054000449，t=1
信息：迭代次数=4，递减量=0.06092857725617868，t=1
信息：迭代次数=5，递减量=0.0004507294941059267，t=1
信息：迭代次数=0，递减量=236965.86729581037，t=0.00390625
信息：迭代次数=1，递减量=67913.96964161233，t=0.0078125
信息：迭代次数=2，递减量=21654.048764733656，t=0.015625
信息：迭代次数=3，递减量=4886.683170314454，t=0.03125
信息：迭代次数=4，递减量=945.2285248676249，t=0.0625
信息：迭代次数=5，递减量=234.20428031327197，t=0.125
信息：迭代次数=6，递减量=43.3841092281907，t=0.5
信息：迭代次数=7，递减量=3.2872783638838667，t=1
信息：迭代次数=8，递减量=0.6348993247225985，t=1
信息：迭代次数=9，递减量=0.028161113211220397，t=1
信息：迭代次数=10，递减量=9.85090980002762e-05，t=1
信息：迭代次数=0，递减量=177405.7110629186，t=0.0078125
信息：迭代次数=1，递减量=8349.280772688744，t=0.03125
信息：迭代次数=2，递减量=728.9013625707615，t=0.125
信息：迭代次数=3，递减量=5.180545212325843，t=0.5
信息：迭代次数=4，递减量=0.20937841359523035，t=1
信息：迭代次数=5，递减量=0.002595277766060271，t=1
信息：迭代次数=0，递减量=176378.95514767646，t=0.0078125
信息：迭代次数=1，递减量=8446.61756002086，t=0.03125
信息：迭代次数=2，递减量=719.2168523240434，t=0.125
信息：迭代次数=3，递减量=5.179387031133911，t=1
信息：迭代次数=4，递减量=1.490428586208946，t=1
信息：迭代次数=5，递减量=0.12344030970997465，t=1
信息：迭代次数=6，递减量=0.0008473535689495408，t=1
信息：正在生成模型参数时拨号 0 ...
信息：正在生成模型参数时拨号 1 ...
信息：正在生成模型参数时拨号 2 ...
信息：正在生成模型参数时拨号 3 ...
信息：迭代次数=0，递减量=33.30287201853591，t=1
信息：迭代次数=1，递减量=20.473565952893587，t=1
信息：迭代次数=2，递减量=10.723224284529262，t=1
信息：迭代次数=3，递减量=5.607140106590978，t=1
信息：迭代次数=4，递减量=3.223435311856586，t=1
信息：迭代次数=5，递减量=1.0681295325380777，t=1
信息：迭代次数=6，递减量=0.18601301704448672，t=1
信息：迭代次数=7，递减量=0.004258887196658221，t=1
信息：迭代次数=0，递减量=99.00181558598976，t=0.5
信息：迭代次数=1，递减量=0.019528231673636938，t=1
信息：迭代次数=2，递减量=2.4146451413459403e-05，t=1
信息：迭代次数=0，递减量=96.1548662500104，t=0.5
信息：迭代次数=1，递减量=0.23706372152245878，t=1
信息：迭代次数=2，递减量=0.006033412474626741，t=1
信息：迭代次数=0，递减量=87.35559730907406，t=0.5
信息：迭代次数=1，递减量=1.099321346018396，t=1
信息：迭代次数=2，递减量=0.10712094950424295，t=1
信息：迭代次数=3，递减量=0.001771953252459357，t=1
信息：迭代次数=0，递减量=71.91772915129711，t=0.5
信息：迭代次数=1，递减量=1.7897517246406913，t=1
信息：迭代次数=2，递减量=0.3684433449062261，t=1
信息：迭代次数=3，递减量=0.028738411600382416，t=1
信息：迭代次数=4，递减量=0.0003305939806042711，t=1
信息：迭代次数=0，递减量=57.40932035851222，t=0.5
信息：迭代次数=1，递减量=1.5212567794940621，t=1
信息：迭代次数=2，递减量=0.41307714754417446，t=1
信息：迭代次数=3，递减量=0.07679876888618406，t=1
信息：迭代次数=4，递减量=0.0038786448770625863，t=1
信息：迭代次数=0，递减量=47.64225178334104，t=0.5
信息：迭代次数=1，递减量=1.0738265329965835，t=1
信息：迭代次数=2，递减量=0.15284419163265395，t=1
信息：迭代次数=3，递减量=0.008823111980556984，t=1
信息：迭代次数=4，递减量=5.423195909277838e-05，t=1
信息：迭代次数=0，递减量=41.19070088838158，t=0.5
信息：迭代次数=1，递减量=0.711477888595907，t=1
信息：迭代次数=2，递减量=0.061043608615770406，t=1
信息：迭代次数=3，递减量=0.0011076580733066707，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=5.083322122780609，t=1
信息：迭代次数=1，递减量=0.49758581568013094，t=1
信息：迭代次数=2，递减量=0.06660230926401536，t=1
信息：迭代次数=3，递减量=0.003329463340138124，t=1
信息：迭代次数=0，递减量=0.01565537652668239，t=1
信息：迭代次数=0，递减量=0.06208385134191123，t=1
信息：迭代次数=1，递减量=2.9310539887759382e-05，t=1
信息：迭代次数=0，递减量=0.24572265912425376，t=1
信息：迭代次数=1，递减量=0.00053606392562165，t=1
信息：迭代次数=0，递减量=0.944776018318536，t=1
信息：迭代次数=1，递减量=0.010635277466171813，t=1
信息：迭代次数=0，递减量=3.3382605150982103，t=1
信息：迭代次数=1，递减量=0.2038298019718094，t=1
信息：迭代次数=2，递减量=0.003611498617714232，t=1
信息：迭代次数=0，递减量=9.543180641882017，t=1
信息：迭代次数=1，递减量=2.4299531087044968，t=1
信息：迭代次数=2，递减量=0.7861213457494522，t=1
信息：迭代次数=3，递减量=0.12880617385367593，t=1
信息：迭代次数=4，递减量=0.004846814141075566，t=1
信息：迭代次数=0，递减量=18.6458415561089，t=0.5
信息：迭代次数=1，递减量=0.6243568716271785，t=1
信息：迭代次数=2，递减量=0.007229909887783359，t=1
信息：迭代次数=0，递减量=23.57287607783646，t=0.5
信息：迭代次数=1，递减量=0.9958975969903027，t=1
信息：迭代次数=2，递减量=0.21591499550955473，t=1
信息：迭代次数=3，递减量=0.023312342513817735，t=1
信息：迭代次数=4，递减量=0.00034066703246262515，t=1
信息：迭代次数=0，递减量=21.172006195887572，t=0.5
信息：迭代次数=1，递减量=1.3997871075186523，t=1
信息：迭代次数=2，递减量=0.5238834548685696，t=1
信息：迭代次数=3，递减量=0.24001838483073112，t=1
信息：迭代次数=4，递减量=0.05422667544298977，t=1
信息：迭代次数=5，递减量=0.0026967115737685054，t=1
信息：迭代次数=0，递减量=21.140730413459103，t=0.5
信息：迭代次数=1，递减量=0.5094020420130296，t=1
信息：迭代次数=2，递减量=0.028626375725236665，t=1
信息：迭代次数=3，递减量=0.0003416832834235155，t=1
信息：迭代次数=0，递减量=19.98995070043459，t=0.5
信息：迭代次数=1，递减量=0.6953487820599751，t=1
信息：迭代次数=2，递减量=0.17402916871638188，t=1
信息：迭代次数=3，递减量=0.022225260770959564，t=1
信息：迭代次数=4，递减量=0.0003820785890869651，t=1
信息：迭代次数=0，递减量=18.064667667613428，t=0.5
信息：迭代次数=1，递减量=0.1954209413166924，t=1
信息：迭代次数=2，递减量=0.008131518728644186，t=1
信息：迭代次数=3，递减量=4.0488987160152784e-05，t=1
信息：迭代次数=0，递减量=17.781212743001998，t=0.5
信息：迭代次数=1，递减量=0.04642690227917205，t=1
信息：迭代次数=2，递减量=0.000251783387701081，t=1
信息：迭代次数=0，递减量=17.818006580104395，t=0.5
信息：迭代次数=1，递减量=0.012554759760743536，t=1
信息：迭代次数=0，递减量=17.838994074965402，t=0.5
信息：迭代次数=1，递减量=0.003353570554773246，t=1

信息：迭代次数=0，递减量=17.925469153871223，t=0.5
信息：迭代次数=1，递减量=0.0008776959676853532，t=1
信息：迭代次数=0，递减量=17.96442331672603，t=0.5
信息：迭代次数=1，递减量=0.00021996383926098639，t=1
信息：迭代次数=0，递减量=17.98271249249651，t=0.5
信息：迭代次数=1，递减量=5.49885646624838e-05，t=1
信息：迭代次数=0，递减量=17.991482903479625，t=0.5
信息：迭代次数=0，递减量=18.00431063241766，t=0.5
信息：迭代次数=0，递减量=33.30287201853591，t=1
信息：迭代次数=1，递减量=20.473565952893587，t=1
信息：迭代次数=2，递减量=10.723224284529262，t=1
信息：迭代次数=3，递减量=5.607140106590978，t=1
信息：迭代次数=4，递减量=3.223435311856586，t=1
信息：迭代次数=5，递减量=1.0681295325380777，t=1
信息：迭代次数=6，递减量=0.18601301704448672，t=1
信息：迭代次数=7，递减量=0.004258887196658221，t=1
信息：迭代次数=0，递减量=35742.8672204884，t=0.03125
信息：迭代次数=1，递减量=4538.323943981982，t=0.0625
信息：迭代次数=2，递减量=952.3210279528922，t=0.125
信息：迭代次数=3，递减量=137.24627920867422，t=0.25
信息：迭代次数=4，递减量=15.765795833148811，t=1
信息：迭代次数=5，递减量=5.28125076843492，t=1
信息：迭代次数=6，递减量=0.9657680628449822，t=1
信息：迭代次数=7，递减量=0.04691916421072537，t=1
信息：迭代次数=8，递减量=0.00026380374411858，t=1
信息：迭代次数=0，递减量=19424.42350084955，t=0.015625
信息：迭代次数=1，递减量=7870.350224750776，t=0.03125
信息：迭代次数=2，递减量=2070.612757148278，t=0.0625
信息：迭代次数=3，递减量=445.324556272248，t=0.125
信息：迭代次数=4，递减量=83.700087616836，t=0.25
信息：迭代次数=5，递减量=10.860140834864728，t=1
信息：迭代次数=6，递减量=3.59234631586739，t=1
信息：迭代次数=7，递减量=0.5081630400388664，t=1
信息：迭代次数=8，递减量=0.012149358313928217，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=13.893105893460714，t=1
信息：迭代次数=1，递减量=2.3831015757418124，t=1
信息：迭代次数=2，递减量=0.09540980706105237，t=1
信息：迭代次数=3，递减量=0.0009645239942753888，t=1
信息：迭代次数=0，递减量=5.643039919046118，t=1
信息：迭代次数=1，递减量=0.3560298728555124，t=1
信息：迭代次数=2，递减量=0.011052824079244673，t=1
信息：迭代次数=3，递减量=2.0274741129567408e-05，t=1
信息：迭代次数=0，递减量=1748.3125992307744，t=0.0625
信息：迭代次数=1，递减量=618.8252773158229，t=0.125
信息：迭代次数=2，递减量=96.98976641598333，t=0.25
信息：迭代次数=3，递减量=9.69008770955569，t=0.5
信息：迭代次数=4，递减量=0.951435137104646，t=1
信息：迭代次数=5，递减量=0.014900579786039845，t=1
信息：迭代次数=0，递减量=7485.454482528331，t=0.03125
信息：迭代次数=1，递减量=1149.3208536693057，t=0.0625
信息：迭代次数=2，递减量=185.66406396430688，t=0.125
信息：迭代次数=3，递减量=39.419161766434094，t=0.5
信息：迭代次数=4，递减量=3.059600457629413，t=1
信息：迭代次数=5，递减量=0.7971774820860805，t=1
信息：迭代次数=6，递减量=0.08089696780665537，t=1
信息：迭代次数=7，递减量=0.0014620386203922082，t=1
信息：迭代次数=0，递减量=6430.669821222426，t=0.03125
信息：迭代次数=1，递减量=916.2722226056947，t=0.125
信息：迭代次数=2，递减量=0.9515798491131046，t=1
信息：迭代次数=3，递减量=0.09290683321769302，t=1
信息：迭代次数=4，递减量=0.0014015583230238538，t=1
信息：迭代次数=0，递减量=6492.071535639996，t=0.03125
信息：迭代次数=1，递减量=914.2574567787408，t=0.125
信息：迭代次数=2，递减量=0.23212466294236073，t=1
信息：迭代次数=3，递减量=0.0031090579709126646，t=1
信息：迭代次数=0，递减量=33.30287201853591，t=1
信息：迭代次数=1，递减量=20.473565952893587，t=1
信息：迭代次数=2，递减量=10.723224284529262，t=1
信息：迭代次数=3，递减量=5.607140106590978，t=1
信息：迭代次数=4，递减量=3.223435311856586，t=1
信息：迭代次数=5，递减量=1.0681295325380777，t=1
信息：迭代次数=6，递减量=0.18601301704448672，t=1
信息：迭代次数=7，递减量=0.004258887196658221，t=1
信息：迭代次数=0，递减量=344657.4569755137，t=0.0078125
信息：迭代次数=1，递减量=93446.44691079299，t=0.015625
信息：迭代次数=2，递减量=19918.278739896567，t=0.03125
信息：迭代次数=3，递减量=3494.882233254156，t=0.0625
信息：迭代次数=4，递减量=599.2533097254892，t=0.125
信息：迭代次数=5，递减量=103.67876085197942，t=0.25
信息：迭代次数=6，递减量=13.500725554637642，t=1
信息：迭代次数=7，递减量=4.444183307868426，t=1
信息：迭代次数=8，递减量=0.7700279880414376，t=1
信息：迭代次数=9，递减量=0.03481360861458819，t=1
信息：迭代次数=10，递减量=0.00016296366226758291，t=1
信息：迭代次数=0，递减量=145088.25609173297，t=0.0078125
信息：迭代次数=1，递减量=32596.042841043047，t=0.015625
信息：迭代次数=2，递减量=7925.59388750399，t=0.03125
信息：迭代次数=3，递减量=1728.585693003005，t=0.0625
信息：迭代次数=4，递减量=361.68859795575065，t=0.125
信息：迭代次数=5，递减量=66.63615279434265，t=0.5
信息：迭代次数=6，递减量=5.558704954909567，t=1
信息：迭代次数=7，递减量=1.6036310236829419，t=1
信息：迭代次数=8，递减量=0.326134482004528，t=1
信息：迭代次数=9，递减量=0.06781109539636888，t=1
信息：迭代次数=10，递减量=0.004525178046320117，t=1
信息：迭代次数=11，递减量=2.0405816307957524e-05，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=18.34718431292801，t=1
信息：迭代次数=1，递减量=5.819820448724447，t=1
信息：迭代次数=2，递减量=0.5854222612934392，t=1
信息：迭代次数=3，递减量=0.004667219591085756，t=1
信息：迭代次数=0，递减量=54.41392199034772，t=0.5
信息：迭代次数=1，递减量=6.482266685915482，t=1
信息：迭代次数=2，递减量=0.4641515577260422，t=1
信息：迭代次数=3，递减量=0.03817802515632566，t=1
信息：迭代次数=4，递减量=0.0008820317929822635，t=1
信息：迭代次数=0，递减量=62155.87714029869，t=0.0078125
信息：迭代次数=1，递减量=26531.707150835282，t=0.015625
信息：迭代次数=2，递减量=5245.970784505786，t=0.03125
信息：迭代次数=3，递减量=1181.2796125945063，t=0.0625
信息：迭代次数=4，递减量=396.53975919214975，t=0.125
信息：迭代次数=5，递减量=40.70180648334882，t=0.25
信息：迭代次数=6，递减量=5.720421674278726，t=1
信息：迭代次数=7，递减量=1.8225651918692387，t=1
信息：迭代次数=8，递减量=0.22916977973319866，t=1
信息：迭代次数=9，递减量=0.005290855209417493，t=1
信息：迭代次数=0，递减量=61895.59549240401，t=0.0078125
信息：迭代次数=1，递减量=17412.432188031296，t=0.015625
信息：迭代次数=2，递减量=4335.876873204974，t=0.0625
信息：迭代次数=3，递减量=4.573124168340266，t=1
信息：迭代次数=4，递减量=1.230429062287638，t=1
信息：迭代次数=5，递减量=0.10336463617469736，t=1
信息：迭代次数=6，递减量=0.001084692223058298，t=1
信息：迭代次数=0，递减量=62615.34124730509，t=0.015625
信息：迭代次数=1，递减量=247.24386339161725，t=0.25
信息：迭代次数=2，递减量=7.9683720365435455，t=1
信息：迭代次数=3，递减量=3.959540296256414，t=1
信息：迭代次数=4，递减量=1.2956602522933367，t=1
信息：迭代次数=5，递减量=0.26906462866427133，t=1
信息：迭代次数=6，递减量=0.027959988890445906，t=1
信息：迭代次数=7，递减量=0.00047022148719924313，t=1
信息：迭代次数=0，递减量=33.30287201853591，t=1
信息：迭代次数=1，递减量=20.473565952893587，t=1
信息：迭代次数=2，递减量=10.723224284529262，t=1
信息：迭代次数=3，递减量=5.607140106590978，t=1
信息：迭代次数=4，递减量=3.223435311856586，t=1
信息：迭代次数=5，递减量=1.0681295325380777，t=1
信息：迭代次数=6，递减量=0.18601301704448672，t=1
信息：迭代次数=7，递减量=0.004258887196658221，t=1
信息：迭代次数=0，递减量=970407.9087530958，t=0.0078125
信息：迭代次数=1，递减量=30165.24016761688，t=0.03125
信息：迭代次数=2，递减量=1507.9202131869865，t=0.0625
信息：迭代次数=3，递减量=487.1838874943208，t=0.125
信息：迭代次数=4，递减量=98.20063512523242，t=0.25
信息：迭代次数=5，递减量=13.163544790765126，t=1
信息：迭代次数=6，递减量=4.295316655030178，t=1
信息：迭代次数=7，递减量=0.7273400469487415，t=1
信息：迭代次数=8，递减量=0.029221096358613526，t=1
信息：迭代次数=9，递减量=0.00012610147349102305，t=1
信息：通过第一阶段方法检测到可行性
信息：迭代次数=0，递减量=2.462065106704603，t=1
信息：迭代次数=1，递减量=0.1790806443879117，t=1
信息：迭代次数=2，递减量=0.00982325404648976，t=1
信息：迭代次数=3，递减量=6.876776141304881e-05，t=1
信息：迭代次数=0，递减量=153.20339464037437，t=0.25
信息：迭代次数=1，递减量=41.90649932545137，t=0.5
信息：迭代次数=2，递减量=2.665926301983286，t=1
信息：迭代次数=3，递减量=0.08508984118898162，t=1
信息：迭代次数=4，递减量=0.0006248829360438604，t=1
信息：迭代次数=0，递减量=223815.27014970584，t=0.00390625
信息：迭代次数=1，递减量=83124.87356972825，t=0.0078125
信息：迭代次数=2，递减量=17064.147381081642，t=0.015625
信息：迭代次数=3，递减量=6064.686274052272，t=0.03125
信息：迭代次数=4，递减量=1453.0965479210395，t=0.0625
信息：迭代次数=5，递减量=192.94150813103596，t=0.125
信息：迭代次数=6，递减量=40.48513257809067，t=0.5
信息：迭代次数=7，递减量=3.3595291447824183，t=1
信息：迭代次数=8，递减量=0.7884188717328963，t=1
信息：迭代次数=9，递减量=0.06167355688994952，t=1
信息：迭代次数=10，递减量=0.0006737252352063876，t=1
信息：迭代次数=0，递减量=174833.97096062143，t=0.0078125
信息：迭代次数=1，递减量=8695.914542745382，t=0.03125
信息：迭代次数=2，递减量=678.6888421808017，t=0.125
信息：迭代次数=3，递减量=12.143674748161095，t=0.5
信息：迭代次数=4，递减量=0.31216856271541443，t=1
信息：迭代次数=5，递减量=0.01123718048877018，t=1
信息：迭代次数=6，递减量=2.8354690271444536e-05，t=1
信息：迭代次数=0，递减量=176395.94495025175，t=0.0078125
信息：迭代次数=1，递减量=8444.559944009627，t=0.03125
信息：迭代次数=2，递减量=719.4467210494144，t=0.125
信息：迭代次数=3，递减量=5.16627483543666，t=1
信息：迭代次数=4，递减量=1.483754417923339，t=1
信息：迭代次数=5，递减量=0.1226231072946436，t=1
信息：迭代次数=6，递减量=0.0008440440679519746，t=1

## 第11.6.3节 示例 图11.17 图11.18 NL47

2022年5月19日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/26/2022
# version ='1.0'
```

## 1 演示：使用障碍法求解小型SDP的进一步实验

在《凸优化》（2004年版）一书中，障碍法被用于求解以下SDP问题：

最小化 $c^T x$
约束条件 $F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0$ (1)

其中 $x \in R^n$，且 $F_i \in S^p, G \in S^p$。本演示将更详细地解释如何运行实验来求解上述SDP问题。

对偶问题为（参考教材中的例11.9），

最大化 $tr(GZ)$
约束条件 $tr(F_i Z) + c_i = 0 \quad i = 1, 2, ..., n$
$Z \succeq 0$ (2)

上述SDP问题的最优性条件是，存在 $x^*, Z^*$ 满足

$c + \begin{bmatrix} \vdots \ tr(Z^* F_i) \ \vdots \end{bmatrix} = 0, \quad F(x^*) \preceq 0, \quad Z^* \succeq 0, \quad tr(Z^* F(x^*)) = 0$ (3)

这要求要么 $Z^* = 0$，要么 $F(x^*) = 0$。然而，如果 $Z^* = 0$，则 $c = 0$，问题变得平凡。在实验中，假设 $F(x^*) = 0$。

问题参数 $c, F, G$ 按以下流程生成，以确保问题是严格原始可行和对偶可行的，并且最优值为 $p^* = 1$。

### 1.0.1 生成参数 $(c, F, G, x^*, Z^*, p^* = 1)$ 和初始起点 $x_0$ 的流程

1.  随机生成 $x^* \in \mathbf{N}(0, 1)^n$（即正态分布）
2.  对于 $i = 1, \dots, n - 1$，随机生成 $F_i \in S^p$
3.  随机生成 $\Delta_x \in \mathbf{N}(0, 1)^n$，以及一个负定矩阵 $R \in S^p_-$
4.  通过满足 $\Delta_{x,1}F_1 + \Delta_{x,2}F_2 + \dots + \Delta_{x,n}F_n = R$ 来确定 $F_n$
5.  通过满足 $F(x^*) = x_1^*F_1 + x_2^*F_2 + \dots + x_n^*F_n + G = 0$ 来确定 $G$。这样，对于任意 $Z$，$tr(ZF(x^*)) = 0$。
6.  确定 $x_0 \leftarrow x^* + \Delta_x$。这样，$F(x_0) = F(x^*) + R \prec 0$，因此 $x_0$ 是一个严格可行点。
7.  随机生成 $Z^* \in S^p_+$，满足 $tr(Z^*G) > 0$，然后缩放 $Z^*$ 以满足 $tr(Z^*G) = p^*$

注意，在生成 $G$ 和 $Z^*$ 时可能需要重复上述步骤数次，直到它们满足 $tr(Z^*G) > 0$

8.  通过满足以下条件确定 $c$

$$c + \begin{bmatrix} \vdots \ tr(Z^*F_i) \ \vdots \end{bmatrix} = 0$$

在障碍法中，对数障碍函数为 $\phi(x) = -\log \det (-F(x))$。其梯度为

$$\nabla \phi(x) = \begin{bmatrix} \vdots \ tr(-F(x)^{-1}F_i) \ \vdots \end{bmatrix} \quad (4)$$

其海森矩阵 $\nabla^2 \phi(x)$ 通过利用以下近似计算

$$(Y + \Delta Y)^{-1} \approx Y^{-1} - Y^{-1}\Delta Y Y^{-1}$$

那么，

$$-F(x + \Delta x_j \vec{e}_j)^{-1} = [-F(x) - \Delta x_j F_j]^{-1} \approx -F(x)^{-1} - (-F(x))^{-1}(-\Delta x_j F_j)(-F(x))^{-1}$$

并且，

$$tr(-F(x + \Delta x_j \vec{e}_j)^{-1}F_i) \approx tr(-F(x)^{-1}F_i) + (\Delta x_j)tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i)$$

因此，

$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{tr(-F(x + \Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} = tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i)$$

障碍法实现中的另一个风险是 $\phi(x) = -\log \det (-F(x))$ 的数值计算。

在Python中，当 $n$ 达到100或200时，$\det(-F(x))$ 可能高达 $10^{300}$ 或低至 $10^{-300}$，这在Python中会导致溢出。当Python中发生溢出时，$\phi(x)$ 将变为 $inf$，牛顿迭代将无法收敛。

缓解此风险的一种方法是，如果 $\phi(x)$ 为 $inf$，则首先将 $-F(x)$ 缩放 $\beta$（例如，$\beta = 2^k$ 或 $\beta = 0.5^k$），然后重新计算 $\phi(x)$。

```python
import warnings
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

```python
def is_pos_def(x):
    """
    utility function, check whether matrix x is positive definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) > 0)

def is_neg_def(x):
    """
    utility function, check whether matrix x is negative definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) < 0)

def is_semi_pos_def(x):
    """
    utility function, check whether matrix x is semi-positive definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) >= 0)

def is_semi_neg_def(x):
    """
    utility function, check whether matrix x is semi-negative definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) <= 0)
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```python
def my_f_0(x, c, F, G):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, c, F, G):
    return True

def my_gradient_f_0(x, c, F, G):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return c

def my_hessian_f_0(x, c, F, G):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -\log \det(-F(x))$
要求 $F(x) \succ 0$
$\phi(x)$ 的梯度

$$\nabla \phi(x) = \begin{bmatrix} \vdots \ tr(-F(x)^{-1}F_i) \ \vdots \end{bmatrix}$$

$\phi(x)$ 的海森矩阵

$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{tr(-F(x + \Delta x_j \vec{e}_j)^{-1} F_i) - tr(-F(x)^{-1} F_i)}{\Delta x_j} = tr((-F(x)^{-1}) F_j (-F(x)^{-1}) F_i)$$

```python
def my_phi(x, c, F, G):
    """
    $\phi(x)=-\log \det(-F(x))$
    If overflow occurs in calculating $\det(-F(x))$,
    then $F(x)$ will be scaled up by 2 or down by 0.5 recursively,
    until no overflow occurs.
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    # print('Debug: trace(-Fx)={}'.format(np.trace(-Fx)))

    with warnings.catch_warnings():
        warnings.filterwarnings('ignore')
        phi = -1 * np.log(np.linalg.det(-Fx))
        if phi < 0 and np.isinf(phi):
            scale = 0.5
            while scale >= 2 ** -30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 1 / 2
            if np.isinf(phi):
                raise RuntimeError('phi = -inf')
            return phi
        elif phi > 0 and np.isinf(phi):
            scale = 2
            while scale <= 2 ** 30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 2
            if np.isinf(phi):
                raise RuntimeError('phi = +inf')
            return phi
        else:
            return phi
```

```python
def my_phi_feasible(x, c, F, G):
    """
    It requires $F(x)\succ 0 $
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    return is_semi_neg_def(Fx)
```

```python
def my_gradient_phi(x, c, F, G):
    """
    gradient of $\phi(x)$
    \begin{equation}
    \begin{array}{rcl}
    \nabla\phi(x) & = & \left[\begin{array}{c}
    \vdots \n
    tr(-F(x)^{-1}F_i) \n
    \vdots \n
    \end{array} \right]
    \end{array}
    \end{equation}
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    g = [np.trace(-1 * np.linalg.inv(Fx) @ F[i]) for i in range(n)]
    return np.reshape(np.array(g), (n, 1))
```

```python
def my_hessian_phi(x, c, F, G):
    """
    Hessian of $\phi(x)$
    $$
    \begin{array}{rcl}
    \nabla^2\phi(x)_{i,j} & = & \displaystyle{\lim_{\Delta x_j\rightarrow 0}}\dfrac{tr(-F(x+\Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} \n
    & = & tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i) \n
    \end{array}
    $$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx)
    H = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            H[i][j] = np.trace(minus_inv_Fx @ F[j] @ minus_inv_Fx @ F[i])

    if not is_pos_def(H):
        raise RuntimeError('Hessian should be positive.')
    return H
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(x, t, c, F, G):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_f_0(x, c, F, G) + my_phi(x, c, F, G)
```

```python
:param G:
:return:
"""
return t * my_f_0(x, c, F, G) + my_phi(x, c, F, G)

def my_f_feasible(x, t, c, F, G):
    return my_f_0_feasible(x, c, F, G) and my_phi_feasible(x, c, F, G)

def my_gradient_f(x, t, c, F, G):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_gradient_f_0(x, c, F, G) + my_gradient_phi(x, c, F, G)

def my_hessian_f(x, t, c, F, G):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_hessian_f_0(x, c, F, G) + my_hessian_phi(x, c, F, G)
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
[77]: def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')
        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')
```

回溯线搜索的实现，参见教材中的算法 9.2

```python
[78]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索的实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
[79]: def centering_step(x0, epsilon, alpha, beta, barrier_t, c, F, G):
    """
    中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数
    $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    x = x0
    args = (barrier_t, c, F, G)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_search_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]
    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        x_next = x + step * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        #print(r'Info: iteration={}, barrier_t={}, decrement={}, line search step ={}'.format(iteration, barrier_t, decrement, step))
        line_search_steps.append(step)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_search_steps
```

生成参数 $(c, F, G, x^*, Z^*, p^* = 1)$ 和初始起点 $x_0$ 的过程

详情请参考 FlexibleLecture Note

```python
[80]: def get_c_F_G_xp_Z(n, p, p_asterisk):
    """
    生成参数 $(c, F, G, x^\ast, Z^\ast, p^\ast=1)$ 和初始起点 $x_0$ 的过程
    详情请参考 FlexibleLecture Note
    :param n:
    :param p:
    :param p_asterisk:
    :return:
    """
    if not p_asterisk > 0:
        raise RuntimeError('Only fp > 0 is supported yet.')

    dial = 0
    while True:
        x_asterisk = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        dx = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        assert (not np.allclose(dx[n - 1][0], 0))
        F = np.zeros((n, p, p))
        Tmp = np.random.rand(p, p)
        R = -1 * (Tmp @ Tmp.T)  # -R is SDP

        for i in range(n - 1):
            Tmp = np.random.normal(loc=0, scale=1.0, size=(p, p))
            F[i] = (Tmp + Tmp.T) / 2  # $F_i$ is symmetric

        Tmp = np.zeros((p, p))
        for i in range(n - 1):
            Tmp += dx[i][0] * F[i]

        F[n - 1] = (R - Tmp) / dx[n - 1][0]

        Tmp = np.zeros((p, p))
        for i in range(n):
            Tmp += dx[i][0] * F[i]
        if not is_neg_def(Tmp):
            raise RuntimeError('F(dx)-G should be negative definite!')

        G = np.zeros((p, p))
        for i in range(n):
            G += -x_asterisk[i][0] * F[i]

        Tmp = np.random.rand(p, p)
        Z_tmp = Tmp @ Tmp.T
        scale = p_asterisk / np.trace(Z_tmp @ G)
        if scale > 0:
            Z = Z_tmp * scale
            #print('Info: model parameters are successfully constructed.')
            break
        else:
            dial += 1
            #print('Info: The {}-th dial to generate Z failed, continue to the next dial'.format(dial))
            continue

    if not np.allclose(np.trace(Z @ G), p_asterisk):
        raise RuntimeError('it is requiring the optimal value is fp.')

    Tmp = G.copy()
    for i in range(n):
        Tmp += x_asterisk[i][0] * F[i]

    if not np.allclose(Tmp, np.zeros((p, p))):
        raise RuntimeError('it should satisfy the optimal condition, F(xp)=0')

    x0 = x_asterisk + dx

    Tmp = G.copy()
    for i in range(n):
        Tmp += x0[i][0] * F[i]
    if not is_neg_def(Tmp):
        raise RuntimeError('it should have F(x0)<0')

    c = np.zeros((n, 1))
    for i in range(n):
        c[i][0] = -np.trace(Z @ F[i])

    return c, F, G, Z, x_asterisk, x0
```

绘制显示对偶间隙、牛顿减量、牛顿步长、$f_0 - f_p (f_p = p^*)$ 与累积牛顿步数关系的图表

```python
[81]: def plot_figure_convergence(n, p, p_asterisk, mu_s, seed):
    """
    绘制显示对偶间隙、牛顿减量、牛顿步长、
    $f_0-f_p (f_p=p^*)$ 与累积牛顿步数关系的图表
    :param n:
    :param p:
    :param p_asterisk:
    :param mu_s:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 9))
    ax1 = plt.subplot(3, 1, 1)
    ax1_twin = ax1.twinx()

    ax2 = plt.subplot(3, 1, 2)
    ax2_twin = ax2.twinx()

    ax3 = plt.subplot(3, 1, 3)
    ax3_twin = ax3.twinx()

    colors = ['black', 'purple', 'orange', 'magenta']
    markers = ['o', 's', 'v', '<']

    np.random.seed(seed)

    c, F, G, Z, x_asterisk, x0 = get_c_F_G_xp_Z(n, p, p_asterisk)

    Fx = G.copy()
    for i in range(n):
        Fx += x_asterisk[i][0] * F[i]
    if not is_semi_neg_def(Fx):
        if not np.allclose(np.linalg.eigvals(Fx), np.zeros((p,))):
            raise RuntimeError('it should be Fx <= 0')
    if not np.allclose(np.trace(Z @ Fx), 0):
        raise RuntimeError('tr(Z @ Fx)=0')
    if not is_semi_pos_def(Z):
        raise RuntimeError('it should be Z >= 0')
    g = np.reshape(np.array([np.trace(Z @ F[i]) for i in range(n)]), (n, 1))
    if not np.allclose(-c, g):
        raise RuntimeError('it should be c+g=0')

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4

    for mu_i, mu in enumerate(mu_s):
        color = colors[mu_i]
        marker = markers[mu_i]

        t0 = 1
        t = t0

        # To ensure that the initial point is on the central path with t_0 = 1
        #print('Info: running the centering step once to ensure that the initial point is on the central path with t_0=1')
        args = (t, c, F, G)
        xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
        x0 = xt
        t = mu * t

        cumulative_iteration = 0
        dual_gaps = []
        decrements = []
        iteration_index_vs_decrement = []
        line_search_steps = []
        f0 = []

        #print("Info: start the barrier method and its iterations ...")
        while True:
            args = (t, c, F, G)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

            f0 = f0 + [my_f_0(x0, c, F, G)] * len(decrement)
            line_search_steps = line_search_steps + tx
            dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
            decrements = decrements + decrement
            iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
            cumulative_iteration = cumulative_iteration + n_iter-1

            x0 = xt
            if p / t < duality_gap_epsilon:  # p - the degree of $\phi$
                break
            else:
                t = mu * t

        f0 = f0 + [my_f_0(x0, c, F, G)]
        dual_gaps = dual_gaps + [p / t]

        ax1.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], dual_gaps, color=color, linestyle='solid',
                     label=r'$\mu$={}'.format(mu))
        ax1_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', color=color, linestyle='dotted')
        ax1.xaxis.set_minor_locator(MultipleLocator(1))
        ax1.xaxis.set_major_locator(MultipleLocator(1))
        ax1.xaxis.grid(True, which='both')
        ax1.set_xlabel('iteration')
        ax1.set_ylabel('duality_gap')
        ax1_twin.set_ylabel(r'$\lambda^2$')

        ax2.plot(range(1, len(line_search_steps) + 1), line_search_steps, marker=marker, fillstyle='none', color=color, linestyle='solid',
                 label=r'$\mu$={}'.format(mu))
```

绘制误差条图，展示在求解一个小型半定规划时，参数 $\mu$ 选择的权衡关系

```python
def plot_figure_Newton_iteration_vs_mu(n, p, p_asterisk, mus, n_dial):
    """
    绘制误差条图，展示在求解一个小型半定规划时，参数 $\mu$ 选择的权衡关系
    :param n:
    :param p:
    :param p_asterisk:
    :param mus:
    :param n_dial:
    :return:
    """
    n_seeds = n_dial
    n_iterations = np.zeros((n_seeds, len(mus)))
    for mu_i, mu in enumerate(mus):
        for seed in range(n_seeds):
            #print('Info: seed={}, mu={}'.format(seed, mu))
            np.random.seed(seed)
            c, F, G, Z, x_asterisk, x0 = get_c_F_G_xp_Z(n, p, p_asterisk)
            Fx = G.copy()
            for i in range(n):
                Fx += x_asterisk[i][0] * F[i]
            if not is_semi_neg_def(Fx):
                if not np.allclose(np.linalg.eigvals(Fx), np.zeros((p, ))):
                    raise RuntimeError('it should Fx <= 0')
            if not np.allclose(np.trace(Z @ Fx), 0):
                raise RuntimeError('tr(Z @ Fx)=0')
            if not is_semi_pos_def(Z):
                raise RuntimeError('it should be Z >= 0')
            g = np.reshape(np.array([np.trace(Z @ F[i]) for i in range(n)]), (n, 1))

            if not np.allclose(-c, g):
                raise RuntimeError('it should c+g=0')

            #print('Info: start solving small SDP...')
            alpha = 0.01
            beta = 0.5
            epsilon = 1e-5
            duality_gap_epsilon = 1 * 1e-4

            t0 = 1
            t = t0
            #print(
            #    'Info: running the centering step once to ensure that the initial point is on the central path with '
            #    't_0=1')
            # To ensure that the initial point is on the central path with t_0 = 1
            args = (t, c, F, G)
            xt, n_iter, _, _, _ = centering_step(x0, epsilon, alpha, beta, *args)
            x0 = xt
            t = mu * t

            cumulative_iteration = 0
            while True:
                args = (t, c, F, G)

                xt, n_iter, _, _, _ = centering_step(x0, epsilon, alpha, beta, *args)
                x0 = xt
                cumulative_iteration = cumulative_iteration + n_iter

                if p / t < duality_gap_epsilon:
                    break
                else:
                    t = mu * t
            n_iterations[seed][mu_i] = cumulative_iteration
    #
    # fid = open('Fig_11_17_{}.pickle'.format(np.random.sample()), 'wb')
    # pickle.dump(n_iterations, fid)
    # fid.close()
    avg_num_iter = np.average(n_iterations, axis=0)
    std_num_iter = np.std(n_iterations, axis=0)

    plt.figure(figsize=(12, 4))

    ax = plt.subplot(1, 1, 1)
    ax.errorbar(mus, avg_num_iter, yerr=std_num_iter, label=r'n=m={},p={}'.format(n, p))
    ax.set_xlabel(r'$\mu$')
    ax.set_ylabel(r'total iterations')
    ax.xaxis.set_minor_locator(MultipleLocator(2))
    ax.xaxis.set_major_locator(MultipleLocator(5))
    plt.legend()
    plt.grid()
    plt.show()
```

```python
if __name__ == "__main__":
    plot_figure_convergence(n=20, p=20, p_asterisk=1, mu_s=[100], seed=2)
```

![](img/b015cc96619af130165835e8cb024601_485_0.png)

```python
if __name__ == "__main__":
    plot_figure_Newton_iteration_vs_mu(n=20, p=20, p_asterisk=1,
                                      mus=[10, 20, 40, 60, 80, 100],
                                      n_dial=3)
```

![](img/b015cc96619af130165835e8cb024601_486_0.png)

# 第11.6.3节_示例_NL48

2022年5月19日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By  : FlexibleLecture@Linkedin
# Created Date: 1/27/2022
# version ='1.0'
```

## 1 演示：使用障碍法求解小型半定规划的进一步实验 – II（续）

在《凸优化》（2004版）一书中，障碍法被用于求解以下半定规划问题：

$$\begin{aligned}
\text{最小化} \quad & c^T x \\
\text{约束条件} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0
\end{aligned}$$
(1)

其中 $x \in R^n$，且 $F_i \in S^p, G \in S^p$。

如[?]中所讨论的，上述半定规划问题的阶段一可行性问题为

$$\begin{aligned}
\text{最小化} \quad & s \\
\text{约束条件} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0
\end{aligned}$$
(2)

这同样是一个半定规划问题，其中

$$\begin{aligned}
\hat{c} &= \begin{bmatrix} \mathbf{0}_n \\ 1 \end{bmatrix} \\
\hat{F} &= R(x, s) \\
\hat{F}_i &= F_i, i = 1, 2, ..., n \\
\hat{F}_{n+1} &= -\mathbf{I}_{p \times p} \\
\hat{G} &= G
\end{aligned}$$

然而，上述可行性问题在 $s \to -\infty$ 时可能无界。可行性问题的一个变体是

$$\begin{aligned}
\text{最小化} \quad & s \\
\text{约束条件} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \\
& s \ge s_{min} \\
& x_i^2 \le M^2, i = 1, 2, ..., n
\end{aligned}$$

相应地，对数障碍函数及其梯度和海森矩阵为

$$\begin{aligned}
\phi_{feas}(x, s) &= \phi_1(x, s) + \phi_2(x, s) + \phi_3(x, s) \\
\nabla_{feas}(x, s) &= \nabla \phi_1(x, s) + \nabla \phi_2(x, s) + \nabla \phi_3(x, s) \\
\nabla^2_{feas}(x, s) &= \nabla^2 \phi_1(x, s) + \nabla^2 \phi_2(x, s) + \nabla^2 \phi_3(x, s)
\end{aligned}$$

其中

$$\begin{aligned}
\phi_1(x, s) &= -\log \det(-R(x, s)) \\
\phi_2(x, s) &= -\log(s - s_{min}) \\
\phi_3(x, s) &= -\sum_{i=1}^n \log(M^2 - s_i^2)
\end{aligned}$$

在使用障碍法（取 $\mu = 50$）求解阶段一可行性问题时，起始点为

$$(x_{feas,0}, s_{feas,0}) = (\vec{0}, \hat{s})$$

其中 $\hat{s} = \max(eig(G)) + 1$。在求解可行性问题的过程中，一旦发现 $s < 0$，可行性问题求解将终止。

```python
import warnings
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

```python
def is_pos_def(x):
    """
    工具函数，检查矩阵 x 是否正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) > 0)

def is_neg_def(x):
    """
    工具函数，检查矩阵 x 是否负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) < 0)
```

```python
def is_semi_pos_def(x):
    """
    工具函数，检查矩阵 x 是否半正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) >= 0)

def is_semi_neg_def(x):
    """
    工具函数，检查矩阵 x 是否半负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) <= 0)
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```python
def my_f_0(x, c, F, G):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, c, F, G):
    return True

def my_gradient_f_0(x, c, F, G):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return c

def my_hessian_f_0(x, c, F, G):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -\log \det(-F(x))$

如果在计算 $\det(-F(x))$ 时发生溢出，则 $F(x)$ 将递归地放大2倍或缩小0.5倍，直到不再发生溢出。

这要求 $F(x) \succ 0$。

$\phi(x)$ 的梯度，

$$\nabla \phi(x) = \begin{bmatrix} \vdots \\ tr(-F(x)^{-1}F_i) \\ \vdots \end{bmatrix}$$ (6)

$\phi(x)$ 的海森矩阵

$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{tr(-F(x + \Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} = tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i)$$

```python
def my_phi(x, c, F, G):
    """
    $\phi(x)=-\log \det(-F(x))$
    如果在计算 $\det(-F(x))$ 时发生溢出，
    则 $F(x)$ 将递归地放大2倍或缩小0.5倍，
    直到不再发生溢出。
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
```

for i in range(n):
    Fx += x[i][0] * F[i]
# print('Debug: trace(-Fx)={}'.format(np.trace(-Fx)))

with warnings.catch_warnings():
    warnings.filterwarnings('ignore')
    phi = -1 * np.log(np.linalg.det(-Fx))
    if phi < 0 and np.isinf(phi):
        scale = 0.5
        while scale >= 2 ** -30:
            scaled_Fx = scale * Fx
            phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
            if not np.isinf(phi):
                break
            scale *= 1 / 2
        if np.isinf(phi):
            raise RuntimeError('phi = -inf')
        return phi
    elif phi > 0 and np.isinf(phi):
        scale = 2
        while scale <= 2 ** 30:
            scaled_Fx = scale * Fx
            phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
            if not np.isinf(phi):
                break
            scale *= 2
        if np.isinf(phi):
            raise RuntimeError('phi = +inf')
        return phi
    else:
        return phi

def my_phi_feasible(x, c, F, G):
    """
    它要求 $F(x)\succ 0 $
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    return is_semi_neg_def(Fx)

def my_gradient_phi(x, c, F, G):
    """
    $\phi(x)$ 的梯度
    \begin{equation}
    \begin{array}{rcl}
    \nabla\phi(x) & = & \left[\begin{array}{c}
    \vdots \\
    tr(-F(x)^{-1}F_i) \\
    \vdots
    \end{array} \right]
    \end{array}
    \end{equation}
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    g = [np.trace(-1 * np.linalg.inv(Fx) @ F[i]) for i in range(n)]
    return np.reshape(np.array(g), (n, 1))

def my_hessian_phi(x, c, F, G):
    """
    $\phi(x)$ 的海森矩阵
    $$
    \begin{array}{rcl}
    \nabla^2\phi(x)_{i,j} & = & \displaystyle{\lim_{\Delta x_j \rightarrow 0}}\dfrac{tr(-F(x+\Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} \\
    & = & tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i)
    \end{array}
    $$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx)
    H = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            H[i][j] = np.trace(minus_inv_Fx @ F[j] @ minus_inv_Fx @ F[i])

    if not is_pos_def(H):
        raise RuntimeError('Hessian should be positive.')
    return H

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

[42]: def my_f(x, t, c, F, G):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_f_0(x, c, F, G) + my_phi(x, c, F, G)

def my_f_feasible(x, t, c, F, G):
    return my_f_0_feasible(x, c, F, G) and my_phi_feasible(x, c, F, G)

def my_gradient_f(x, t, c, F, G):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_gradient_f_0(x, c, F, G) + my_gradient_phi(x, c, F, G)

def my_hessian_f(x, t, c, F, G):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_hessian_f_0(x, c, F, G) + my_hessian_phi(x, c, F, G)

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

[43]: def my_newton_step_decrement(x, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')

回溯线搜索的实现，参见教材中的算法 9.2

[44]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索的实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

[45]: def centering_step(x0, epsilon, alpha, beta, barrier_t, c, F, G):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数，
    $\alpha$, $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    x = x0
    args = (barrier_t, c, F, G)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_search_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]
    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        x_next = x + step * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        #print(r'Info: iteration={}, barrier_t={}, decrement={}, line search step ={}'.format(iteration, barrier_t,
        #                decrement, step))
        line_search_steps.append(step)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_search_steps

对数障碍函数及其梯度和海森矩阵为

$$\begin{aligned}
\phi_{feas}(x, s) &= \phi_1(x, s) + \phi_2(x, s) + \phi_3(x, s) \\
\nabla_{feas}(x, s) &= \nabla \phi_1(x, s) + \nabla \phi_2(x, s) + \nabla \phi_3(x, s) \\
\nabla^2_{feas}(x, s) &= \nabla^2 \phi_1(x, s) + \nabla^2 \phi_2(x, s) + \nabla^2 \phi_3(x, s)
\end{aligned}$$
(7)

其中

$$\begin{aligned}
\phi_1(x, s) &= -\log \det(-R(x, s)) \\
\phi_2(x, s) &= -\log(s - s_{min}) \\
\phi_3(x, s) &= -\sum_{i=1}^n \log(M^2 - x_i^2)
\end{aligned}$$
(8)

[46]: def my_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x,s) & = & \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x,s) & = & -\log \det(-R(x,s)) \\
    \phi_2(x,s) & = & -\log (s-s_{min}) \\
    \phi_3(x,s) & = & -\displaystyle{\sum_{i=1}^n} \log (M^2-x_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]

    with warnings.catch_warnings():
        warnings.filterwarnings('ignore')
        phi_1 = -1 * np.log(np.linalg.det(-Fx_hat))

        if phi_1 < 0 and np.isinf(phi_1):
            scale = 0.5
            while scale >= 2 ** -30:
                scaled_Fx_hat = scale * Fx_hat
                phi_1 = -1 * (np.log(np.linalg.det(-scaled_Fx_hat)) - n_hat * np.log(scale))
                if not np.isinf(phi_1):
                    print('phi_s={}, scale = {}'.format(phi_1, scale))
                    break
                scale *= 1 / 2
            if np.isinf(phi_1):
                raise RuntimeError('phi = -inf')
        elif phi_1 > 0 and np.isinf(phi_1):
            scale = 2
            while scale <= 2 ** 30:
                scaled_Fx_hat = scale * Fx_hat
                phi_1 = -1 * (np.log(np.linalg.det(-scaled_Fx_hat)) - n_hat * np.log(scale))
                if not np.isinf(phi_1):
                    print('phi_s={}, scale = {}'.format(phi_1, scale))
                    break
                scale *= 2
            if np.isinf(phi_1):
                raise RuntimeError('phi = +inf')

    s = xs[-1]
    phi_2 = -1 * np.log(s - s_min)

    phi_3 = 0
    for i in range(n_hat - 1):

## 计算对数障碍函数的梯度

对数障碍函数的梯度为：
$$
\begin{aligned}
\phi_{feas}(x,s) & = \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
\nabla_{feas}(x,s) & = \nabla \phi_{1}(x,s) + \nabla \phi_{2}(x,s) + \nabla \phi_3(x,s)
\end{aligned}
$$
其中
$$
\begin{aligned}
\phi_1(x,s) & = -\log \det(-R(x,s)) \\
\phi_2(x,s) & = -\log (s-s_{min}) \\
\phi_3(x,s) & = -\displaystyle{\sum_{i=1}^n} \log (M^2-s_i^2)
\end{aligned}
$$

```python
def my_phi_feasible_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]
    s = xs[-1]
    return is_semi_neg_def(Fx_hat) and s > s_min and np.all(xs[0:-1] > -x_bound) and np.all(xs[0:-1] < x_bound)


def my_gradient_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数的梯度为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x,s) & = & \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
    \nabla_{feas}(x,s) & = & \nabla \phi_{1}(x,s) + \nabla \phi_{2}(x,s) + \nabla \phi_3(x,s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x,s) & = & -\log \det(-R(x,s)) \\
    \phi_2(x,s) & = & -\log (s-s_{min}) \\
    \phi_3(x,s) & = & -\displaystyle{\sum_{i=1}^n} \log (M^2-s_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]
    g1 = [np.trace(-1 * np.linalg.inv(Fx_hat) @ F_hat[i]) for i in range(n_hat)]
    s = xs[-1]
    g2 = np.zeros((n_hat, 1))
    g2[-1][0] = -1 / (s - s_min)

    g3 = np.zeros((n_hat, 1))
    for i in range(n_hat - 1):
        g3[i][0] = 2 * xs[i] / (x_bound ** 2 - xs[i] ** 2)

    return np.reshape(np.array(g1), (n_hat, 1)) + g2 + g3
```

## 计算对数障碍函数的海森矩阵

对数障碍函数的海森矩阵为：
$$
\begin{aligned}
\phi_{feas}(x,s) & = \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
\nabla^2_{feas}(x,s) & = \nabla^2 \phi_{1}(x,s) + \nabla^2 \phi_{2}(x,s) \\
& + \nabla^2 \phi_3(x,s)
\end{aligned}
$$
其中
$$
\begin{aligned}
\phi_1(x,s) & = -\log \det(-R(x,s)) \\
\phi_2(x,s) & = -\log (s-s_{min}) \\
\phi_3(x,s) & = -\displaystyle{\sum_{i=1}^{n}} \log (M^2-s_i^2)
\end{aligned}
$$

```python
def my_hessian_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数的海森矩阵为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x,s) & = & \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
    \nabla^2_{feas}(x,s) & = & \nabla^2 \phi_{1}(x,s) + \nabla^2 \phi_{2}(x,s) \\
    & + & \nabla^2 \phi_3(x,s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x,s) & = & -\log \det(-R(x,s)) \\
    \phi_2(x,s) & = & -\log (s-s_{min}) \\
    \phi_3(x,s) & = & -\displaystyle{\sum_{i=1}^{n}} \log (M^2-s_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx_hat)
    H1 = np.zeros((n_hat, n_hat))
    for i in range(n_hat):
        for j in range(n_hat):
            H1[i][j] = np.trace(minus_inv_Fx @ F_hat[j] @ minus_inv_Fx @ F_hat[i])

    s = xs[-1]
    H2 = np.zeros((n_hat, n_hat))
    H2[n_hat - 1][n_hat - 1] = 1 / ((s - s_min) ** 2)

    H3 = np.zeros((n_hat, n_hat))
    for i in range(n_hat - 1):
        H3[i][i] = 2 / (x_bound ** 2 - xs[i] ** 2) + 4 * (xs[i] ** 2) / ((x_bound ** 2 - xs[i] ** 2) ** 2)

    if not is_pos_def(H1):
        raise RuntimeError('Hessian I should be positive.')
    if not is_pos_def(H1 + H2 + H3):
        raise RuntimeError('Hessian I+II+III should be positive.')
    return H1 + H2 + H3
```

## Phase-I 问题的目标函数及其导数

```python
def my_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_f_0(xs, c_hat, F_hat, G_hat) + my_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)


def my_f_phase_I_feasible(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return my_f_0_feasible(xs, c_hat, F_hat, G_hat) and my_phi_feasible_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)


def my_gradient_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_gradient_f_0(xs, c_hat, F_hat, G_hat) + my_gradient_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)


def my_hessian_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_hessian_f_0(xs, c_hat, F_hat, G_hat) + my_hessian_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)
```

## 计算牛顿步长

计算牛顿步长：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$，在Phase-I可行性问题中。

```python
def my_newton_step_decrement_phase_I(xs, args):
    gradient = my_gradient_f_phase_I(xs, *args)
    hessian = my_hessian_f_phase_I(xs, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
            if decrement_1 < 0:
                print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')
```

## 回溯线搜索实现

回溯线搜索实现，参见教材中的算法9.2。

```python
def backtracking_line_search_phase_I(f, df, xs, delta_x, alpha, beta, args):
    step = 1
    while (not my_f_phase_I_feasible(xs + delta_x * step, *args)) \
            or f(xs + delta_x * step, *args) > f(xs, *args) + alpha * step * ((df(xs, *args).T @ delta_x).item()):
        step = beta * step
    return step
```

## 中心化步骤

中心化步骤，在求解Phase-I可行性问题时，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 $x_0$ 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```python
def centering_step_phase_I(xs0, epsilon, alpha, beta, barrier_t, c_hat, F_hat, G_hat, s_min, x_bound,
                             max_iteration=100):
    xs = xs0
    args = (barrier_t, c_hat, F_hat, G_hat, s_min, x_bound)
    xs_nt, decrement = my_newton_step_decrement_phase_I(xs, args)

    line_search_steps = []
    fx = [my_f_phase_I(xs, *args)]
    decrements = [decrement]

    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search_phase_I(my_f_phase_I, my_gradient_f_phase_I, xs, xs_nt, alpha, beta, args)
        xs_next = xs + step * xs_nt
        xs = xs_next

        xs_nt, decrement = my_newton_step_decrement_phase_I(xs, args)
        line_search_steps.append(step)
        fx.append(my_f_phase_I(xs, *args))
        decrements.append(decrement)

        iteration = iteration + 1
        if iteration > max_iteration:
            break

    n_iter = iteration
    xst = xs
    return xst, n_iter, fx, decrements, line_search_steps
```

## 获取严格可行初始点

通过求解Phase-I可行性问题来获取严格可行初始点。详情请参考FlexibleLecture Note。

```python
def get_strict_feasible_start_point(c, F, G):
    """
    通过求解Phase-I可行性问题来获取严格可行初始点。
    详情请参考FlexibleLecture Note。
    :param c:
    :param F:
    :param G:
    :return:
    """
    ax0 = plt.subplot(6, 1, 1)
    ax0_twin = ax0.twinx()

    ax1 = plt.subplot(6, 1, 2)
    color = 'black'

    n_hat, p, _ = F.shape
    c_hat = np.zeros((n_hat + 1, 1))
    c_hat[n_hat][0] = 1

    F_hat = np.zeros((n_hat + 1, p, p))
    np.copyto(F_hat[0:n_hat], F)

    F_hat[n_hat] = -np.eye(p)
    G_hat = G.copy()

    x0 = np.zeros((n_hat, 1))
    Tmp = G_hat.copy()
    for i in range(n_hat):
        Tmp += x0[i] * F_hat[i]
    eig_vals = np.linalg.eigvals(Tmp)
    s = np.max(eig_vals) + 1

    xs0 = np.block([[x0], [np.reshape(np.array([s]), (1, 1))]])

    Tmp = G_hat.copy()
    for i in range(n_hat + 1):
        Tmp += xs0[i] * F_hat[i]
    if not is_neg_def(Tmp):
        raise RuntimeError('xs0 should be negative definite.')

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-3
    mu = 50

    t0 = 1
    t = t0

    cumulative_iteration = 0
    dual_gaps = []
    decrements = []
    fx_es = []
    iteration_index_vs_decrement = []

    # 为确保初始点在中心路径上，取 t_0 = 1
    s_min = -100
    x_bound = 100
    args = (t, c_hat, F_hat, G_hat, s_min, x_bound)
    xst, n_iter, fx, decrement, tx = centering_step_phase_I(xs0, epsilon, alpha, beta, *args)
    xs0 = xst

    dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
    decrements = decrements + decrement
    fx_es = fx_es + (np.array(fx) / t).tolist()
    iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
    cumulative_iteration = cumulative_iteration + n_iter - 1
    t = mu * t
    n_hat = len(xst)
    feasible = False
    while True:
        args = (t, c_hat, F_hat, G_hat, s_min, x_bound)
        xst, n_iter, fx, decrement, tx = centering_step_phase_I(xs0, epsilon, alpha, beta, *args)
        xs0 = xst
```

```python
dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
decrements = decrements + decrement
fx_es = fx_es + (np.array(fx) / t).tolist()
iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(cumulative_iteration,
    cumulative_iteration + n_iter)]
cumulative_iteration = cumulative_iteration + n_iter - 1
if my_f_0(xs0, c_hat, F_hat, G_hat) < 0:
    feasible = True
    break

if p / t < duality_gap_epsilon:
    break
else:
    t = mu * t

dual_gaps = dual_gaps + [p / t]
fx_list = np.squeeze(np.array(fx_es)).tolist() + [my_f(x0, t, c, F, G) / t]

ax0.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], dual_gaps, color=color,
    linestyle='solid',
    label=r'$\mu$={}, phase_I feasibility problem'.format(mu))
ax0_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+',
    color=color, linestyle='dotted')
ax0.xaxis.set_minor_locator(MultipleLocator(1))
ax0.xaxis.set_major_locator(MultipleLocator(5))
ax0.xaxis.grid(True, which='both')
ax0.set_ylabel('duality_gap')
ax0_twin.set_ylabel(r'$\lambda^2$')
ax0.legend(loc='lower left')

ax1.plot(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], (np.array(fx_list)), marker='x',
    color=color, linestyle='solid',
    label=r'$\mu$={}, phase_I feasibility problem'.format(mu))
ax1.xaxis.set_minor_locator(MultipleLocator(1))
ax1.xaxis.set_major_locator(MultipleLocator(5))
ax1.xaxis.grid(True, which='both')
ax1.set_ylabel(r'$f_0(x)+\phi(x)/t$')
ax1.legend(loc='upper left')

if feasible:
    return xs0[0:n_hat - 1]
else:
    return None
```

```python
[52]: def get_c_F_G_xp_Z(n, p, p_asterisk):
    """
    生成参数 $(c, F, G, x^*, Z^*, p^*=1)$ 和初始起点 $x_0$ 的过程
    详情请参考 FlexibleLecture Note
    :param n:
    :param p:
    :param p_asterisk:
    :return:
    """
    if not p_asterisk > 0:
        raise RuntimeError('目前仅支持 fp > 0。')

    dial = 0
    while True:
        x_asterisk = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        dx = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        assert (not np.allclose(dx[n - 1][0], 0))
        F = np.zeros((n, p, p))
        Tmp = np.random.rand(p, p)
        R = -1 * (Tmp @ Tmp.T)  # -R 是 SDP

        for i in range(n - 1):
            Tmp = np.random.normal(loc=0, scale=1.0, size=(p, p))
            F[i] = (Tmp + Tmp.T) / 2  # $F_i$ 是对称的

        Tmp = np.zeros((p, p))
        for i in range(n - 1):
            Tmp += dx[i][0] * F[i]

        F[n - 1] = (R - Tmp) / dx[n - 1][0]

        Tmp = np.zeros((p, p))
        for i in range(n):
            Tmp += dx[i][0] * F[i]
        if not is_neg_def(Tmp):
            raise RuntimeError('F(dx)-G 应该是负定的！')

        G = np.zeros((p, p))
        for i in range(n):
            G += -x_asterisk[i][0] * F[i]

        Tmp = np.random.rand(p, p)
        Z_tmp = Tmp @ Tmp.T
        scale = p_asterisk / np.trace(Z_tmp @ G)
        if scale > 0:
            Z = Z_tmp * scale
            #print('信息：模型参数已成功构建。')
            break
        else:
            dial += 1
            #print('信息：第 {} 次生成 Z 失败，继续下一次尝试'.format(dial))
            continue

    if not np.allclose(np.trace(Z @ G), p_asterisk):
        raise RuntimeError('要求最优值为 fp。')

    Tmp = G.copy()
    for i in range(n):
        Tmp += x_asterisk[i][0] * F[i]

    if not np.allclose(Tmp, np.zeros((p, p))):
        raise RuntimeError('应满足最优条件，F(xp)=0')

    x0 = x_asterisk + dx

    Tmp = G.copy()
    for i in range(n):
        Tmp += x0[i][0] * F[i]
    if not is_neg_def(Tmp):
        raise RuntimeError('应有 F(x0)<0')

    c = np.zeros((n, 1))
    for i in range(n):
        c[i][0] = -np.trace(Z @ F[i])

    return c, F, G, Z, x_asterisk, x0
```

```python
[53]: def plot_figure_feasibility_start_convergence(n, p, fp, seed, mu_s):
    """
    绘制关于小型 SDP 的障碍法进展图，展示对偶间隙（包括第一阶段可行性问题）、牛顿衰减量、牛顿步长、
    $f_0-f_p (f_p=p^*)$ 与累积牛顿步数的关系
    :param n:
    :param p:
    :param fp:
    :param seed:
    :param mu_s:
    :return:
    """
    plt.figure(figsize=(12, 10))
    ax2 = plt.subplot(6, 1, 3)
    ax2_twin = ax2.twinx()

    ax3 = plt.subplot(6, 1, 4)
    ax4 = plt.subplot(6, 1, 5)
    ax5 = plt.subplot(6, 1, 6)

    colors = ['black', 'purple', 'orange', 'magenta']
    markers = ['o', 's', 'v', '<']

    np.random.seed(seed)
    c, F, G, Z, xp, _ = get_c_F_G_xp_Z(n, p, fp)

    Fx = G.copy()
    for i in range(n):
        Fx += xp[i][0] * F[i]
    if not is_semi_neg_def(Fx):
        if not np.allclose(np.linalg.eigvals(Fx), np.zeros((p,))):
            raise RuntimeError('应有 Fx <= 0')
    if not np.allclose(np.trace(Z @ Fx), 0):
        raise RuntimeError('tr(Z @ Fx)=0')
    if not is_semi_pos_def(Z):
        raise RuntimeError('应有 Z >= 0')
    g = np.reshape(np.array([np.trace(Z @ F[i]) for i in range(n)]), (n, 1))
    if not np.allclose(-c, g):
        raise RuntimeError('应有 c+g=0')

    # 使用第一阶段方法获取严格可行的起始点 x0
    x0 = get_strict_feasible_start_point(c, F, G)

    print('开始求解小型 SDP...')
    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4

    for mu_i, mu in enumerate(mu_s):
        color = colors[mu_i]
        marker = markers[mu_i]

        t0 = 1
        t = t0

        cumulative_iteration = 0
        dual_gaps = []
        decrements = []
        fx_es = []
        iteration_index_versus_decrement = []

        search_steps = []
        f0 = []

        # 确保初始点在 t_0 = 1 的中心路径上
        args = (t, c, F, G)
        xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

        f0 = f0 + [my_f_0(x0, c, F, G)] * len(decrement)
        search_steps = search_steps + tx
        dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
        decrements = decrements + decrement
        fx_es = fx_es + (np.array(fx) / t).tolist()
        iteration_index_versus_decrement = iteration_index_versus_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
        cumulative_iteration = cumulative_iteration + n_iter - 1

        x0 = xt
        t = mu * t
        while True:
            args = (t, c, F, G)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

            f0 = f0 + [my_f_0(x0, c, F, G)] * len(decrement)
            search_steps = search_steps + tx
            dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
            decrements = decrements + decrement
            fx_es = fx_es + (np.array(fx) / t).tolist()
            iteration_index_versus_decrement = iteration_index_versus_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
            cumulative_iteration = cumulative_iteration + n_iter - 1

            x0 = xt
            if p / t < duality_gap_epsilon:
                break
            else:
                t = mu * t

        f0 = f0 + [my_f_0(x0, c, F, G)]
        dual_gaps = dual_gaps + [p / t]

        ax2.semilogy(iteration_index_versus_decrement + [max(iteration_index_versus_decrement)], dual_gaps, color=color, linestyle='solid',
                     label=r'$\mu$={}'.format(mu))
        ax2_twin.semilogy(iteration_index_versus_decrement, decrements, marker='+', color=color, linestyle='dotted')
        ax2.xaxis.set_minor_locator(MultipleLocator(1))
        ax2.xaxis.set_major_locator(MultipleLocator(5))
        ax2.xaxis.grid(True, which='both')
        ax2.set_ylabel('duality_gap')
        ax2_twin.set_ylabel(r'$\lambda^2$')

        ax3.plot(range(1, len(search_steps) + 1), search_steps, marker=marker, fillstyle='none', color=color, linestyle='solid',
                 label=r'$\mu$={}'.format(mu))
        ax3.xaxis.set_minor_locator(MultipleLocator(1))
        ax3.xaxis.set_major_locator(MultipleLocator(5))
        ax3.xaxis.grid(True, which='both')
        ax3.set_ylabel('newton step length: t')

        ax4.semilogy(iteration_index_versus_decrement + [max(iteration_index_versus_decrement)], np.squeeze(np.abs(np.array(f0) - fp)),
                     color=color, linestyle='dashed', label=r'$\mu$={},fp={:.3f}'.format(mu, fp))
        ax4.xaxis.set_minor_locator(MultipleLocator(1))
        ax4.xaxis.set_major_locator(MultipleLocator(5))
        ax4.xaxis.grid(True, which='both')
        ax4.set_ylabel('f0-fp')

        ax5.semilogy(iteration_index_versus_decrement, abs(np.array(fx_es)) + 1e-14,
                     color=color, linestyle='dashed', label=r'$\mu$={},fp={:.3f}'.format(mu, fp))
        ax5.xaxis.set_minor_locator(MultipleLocator(1))
        ax5.xaxis.set_major_locator(MultipleLocator(5))
        ax5.xaxis.grid(True, which='both')
        ax5.set_xlabel('iteration')
        ax5.set_ylabel(r'$abs(f_0(x)+\phi(x)/t)$')

    ax2.legend()
    ax3.legend()
    ax4.legend()
    ax5.legend()
    plt.show()
```

```python
[54]: if __name__ == "__main__":
    plot_figure_feasibility_start_convergence(n=10, p=10, fp=1, seed=2, mu_s=[5, 50, 100])
```

开始求解小型SDP...

![](img/b015cc96619af130165835e8cb024601_510_0.png)

![](img/b015cc96619af130165835e8cb024601_510_1.png)

![](img/b015cc96619af130165835e8cb024601_510_2.png)

![](img/b015cc96619af130165835e8cb024601_510_3.png)

![](img/b015cc96619af130165835e8cb024601_510_4.png)

![](img/b015cc96619af130165835e8cb024601_510_5.png)

## 第11.6.3节_示例_NL49

2022年5月19日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By  : FlexibleLecture@Linkedin
# Created Date: 1/27/2022
# version ='1.0'
```

## 1 演示：通过障碍法求解小型SDP的进一步实验 – III（续）

在之前的实验中，障碍法被用于求解以下SDP问题，其中问题参数 $c, F, G$ 的构造方式使得该SDP问题是可行的。

$$\begin{aligned}
\text{最小化} \quad & c^T x \\
\text{约束条件} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \preceq 0
\end{aligned}$$
(1)

其中 $x \in R^n$，且 $F_i \in S^p, G \in S^p$。

在本演示中，通过选择特殊的 $F, G$，模拟了SDP问题不可行的进一步实验。

以下是如何构造一个不可行SDP问题的解释。

该SDP问题的不等式系统为

$$\begin{aligned}
\text{最小化} \quad & 0 \\
\text{约束条件} \quad & F(x) \preceq 0
\end{aligned}$$
(2)

上述不等式系统的对偶函数为

$$\begin{aligned}
g(Z) &= \inf_{x \in \mathbb{R}^n} \left( \sum_i x_i \text{tr}(Z F_i) + \text{tr}(Z G) \right) \\
&= \begin{cases} 
-\infty & \text{如果任意 } \text{tr}(Z F_i) \neq 0 \\
\text{tr}(Z G) & \text{如果所有 } \text{tr}(Z F_i) = 0
\end{cases}
\end{aligned}$$
(3)

注意 $g(Z)$ 是齐次的，即如果 $\exists Z \succeq 0$，$g(Z) > 0$，那么当 $\beta \to +\infty$ 时，$g(\beta Z) = \beta g(Z) \to 0$。
根据择一定理，如果能找到 $Z$ 满足以下不等式系统，则该问题将是不可行的。

$$tr(ZF_i) = 0, i = 1, 2, ..., n; \quad tr(ZG) > 0; \quad Z \succeq 0 \tag{4}$$

构造具有参数 $F_i, i = 1, 2, ..., n$ 和 $G$ 的不可行问题的算法如下所列，

### 1.0.1 为不可行SDP问题生成 $F, G$ 的流程

1.  随机生成 $Z \in S^p_{++}$
2.  生成满足 $tr(ZF_i) = 0$ 的 $F_i \in S^p$，对于 $i = 1, 2, ..., n$
3.  重复生成 $G \in S^p$ 直到满足 $tr(ZG) > 0$

感兴趣的读者可以参考之前的演示，了解如何为可行SDP问题构造 $F, G$。
在构造好 $F, G$ 后，它们被应用于以下问题中的标准第一阶段可行性问题，

$$\begin{aligned} \text{最小化} \quad & s \\ \text{约束条件} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \end{aligned} \tag{5}$$

这同样是一个SDP问题，其中

$$\begin{aligned} \hat{c} &= \begin{bmatrix} \mathbf{0}_n \\ 1 \end{bmatrix} \\ \hat{n} &= n + 1 \\ \hat{F} &= R(x, s) \\ \hat{F}_i &= F_i, i = 1, 2, ..., n \\ \hat{F}_{\hat{n}} &= -\mathbf{I}_{p \times p} \\ \hat{G} &= G \end{aligned}$$

其对偶问题（参考教科书中的例11.9）为

$$\begin{aligned} \text{最大化} \quad & tr(\hat{G}\hat{Z}) \\ \text{约束条件} \quad & tr(\hat{F}_i\hat{Z}) + \hat{c}_i = 0 \quad i = 1, 2, ..., \hat{n} \\ & \hat{Z} \succeq 0 \end{aligned}$$

因此，矩阵 $\hat{Z}^*(t) = \frac{1}{t}(-F(x^*(t)))^{-1}$ 对于对偶问题是严格可行的，即第一阶段可行性问题中 $s$ 的一个下界是 $tr(\hat{G}\hat{Z}^*(t))$。在中心化步骤中，如果 $tr(\hat{G}\hat{Z}^*(t)) > 0$，则SDP问题是不可行的，因此障碍法可以在达到收敛之前提前停止。

```python
[90]: import warnings
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import null_space
from matplotlib.ticker import MultipleLocator
```

```python
[91]: def is_pos_def(x):
    """
    工具函数，检查矩阵x是否正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) > 0)

def is_neg_def(x):
    """
    工具函数，检查矩阵x是否负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) < 0)

def is_semi_pos_def(x):
    """
    工具函数，检查矩阵x是否半正定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) >= 0)

def is_semi_neg_def(x):
    """
    工具函数，检查矩阵x是否半负定
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) <= 0)
```

$f_0(x) = c^T x$

$\nabla f_0(x) = c$

$\nabla^2 f_0(x) = 0$

```python
[92]: def my_f_0(x, c, F, G):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, c, F, G):
    return True

def my_gradient_f_0(x, c, F, G):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return c

def my_hessian_f_0(x, c, F, G):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -\log \det(-F(x))$

如果在计算 $\det(-F(x))$ 时发生溢出，则 $F(x)$ 将被递归地放大2倍或缩小0.5倍，直到不再发生溢出。

它要求 $F(x) \succ 0$。

$\phi(x)$ 的梯度，

$$\nabla \phi(x) = \begin{bmatrix} \vdots \\ tr(-F(x)^{-1}F_i) \\ \vdots \end{bmatrix}$$

$\phi(x)$ 的海森矩阵

$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{tr(-F(x + \Delta x_j \vec{e}_j)^{-1} F_i) - tr(-F(x)^{-1} F_i)}{\Delta x_j} = tr((-F(x)^{-1}) F_j (-F(x)^{-1}) F_i)$$

```python
[93]: def my_phi(x, c, F, G):
    """
    $\phi(x) = -\log \det(-F(x))$
    如果在计算 $\det(-F(x))$ 时发生溢出，
    则 $F(x)$ 将被递归地放大2倍或缩小0.5倍，
    直到不再发生溢出。
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]

    with warnings.catch_warnings():
        warnings.filterwarnings('ignore')
        phi = -1 * np.log(np.linalg.det(-Fx))
        if phi < 0 and np.isinf(phi):
            scale = 0.5
            while scale >= 2 ** -30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 1 / 2
            if np.isinf(phi):
                raise RuntimeError('phi = -inf')
            return phi
        elif phi > 0 and np.isinf(phi):
            scale = 2
            while scale <= 2 ** 30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 2
            if np.isinf(phi):
                raise RuntimeError('phi = +inf')
            return phi
        else:
            return phi
```

```python
def my_phi_feasible(x, c, F, G):
    """
    它要求 $F(x)\succ 0 $
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    return is_semi_neg_def(Fx)
```

```python
def my_gradient_phi(x, c, F, G):
    """
    $\phi(x)$ 的梯度
    \begin{equation}
    \begin{array}{rcl}
    \nabla\phi(x) & = & \left[\begin{array}{c}
    \vdots \\
    tr(-F(x)^{-1}F_i) \\
    \vdots \\
    \end{array} \right]
    \end{array}
    \end{equation}
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    g = [np.trace(-1 * np.linalg.inv(Fx) @ F[i]) for i in range(n)]
    return np.reshape(np.array(g), (n, 1))
```

def my_hessian_phi(x, c, F, G):
    """
    $\phi(x)$ 的海森矩阵
    $$
    \begin{array}{rcl}
    \nabla^2\phi(x)_{i,j} & = & \displaystyle{\lim_{\Delta x_j\rightarrow 0}}\dfrac{tr(-F(x+\Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} \\
    & = & tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i) \\
    \end{array}
    $$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx)
    H = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            H[i][j] = np.trace(minus_inv_Fx @ F[j] @ minus_inv_Fx @ F[i])

    if not is_pos_def(H):
        raise RuntimeError('海森矩阵应为正定矩阵。')
    return H

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

def my_f(x, t, c, F, G):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_f_0(x, c, F, G) + my_phi(x, c, F, G)

def my_f_feasible(x, t, c, F, G):
    return my_f_0_feasible(x, c, F, G) and my_phi_feasible(x, c, F, G)

def my_gradient_f(x, t, c, F, G):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_gradient_f_0(x, c, F, G) + my_gradient_phi(x, c, F, G)

def my_hessian_f(x, t, c, F, G):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_hessian_f_0(x, c, F, G) + my_hessian_phi(x, c, F, G)

牛顿步长的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

def my_newton_step_decrement(x, args):
    """
    牛顿步长的计算：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('警告：在计算减量时，两种方式均检测到量化误差')
        if decrement_1 < 0:
            print('警告：检测到量化误差，因为牛顿步长 x_{nt} 不在下降方向上')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('KKT系统不可逆！')

回溯线搜索的实现，参见教材中的算法9.2

def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索的实现，参见教材中的算法9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s

提前退出条件

def exit_condition_f(x0):
    """
    提前退出条件
    :param x0:
    :return:
    """
    s = x0[-1]
    early_exit = False
    if s < 0:
        early_exit = True
    return early_exit

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。
如果满足退出条件，中心化步骤将提前停止。

def centering_step_with_early_exit_condition(x0, epsilon, alpha, beta, barrier_t, c, F, G, early_exit_condition_f):
    """
    中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。
    如果满足退出条件，中心化步骤将提前停止。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param c:
    :param F:
    :param G:
    :param early_exit_condition_f:
    :return:
    """
    x = x0
    args = (barrier_t, c, F, G)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_search_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]
    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        x_next = x + step * x_nt
        x = x_next

        if early_exit_condition_f(x):
            #print('信息：满足提前退出条件。')
            break

        x_nt, decrement = my_newton_step_decrement(x, args)
        #print(r'信息：迭代次数={}, barrier_t={}, 减量={}, 线搜索步长={}, step.s={}, s={}, f={}'.format(iteration, barrier_t, decrement, step, x_nt[-1], x[-1], my_f(x, *args)))
        line_search_steps.append(step)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_search_steps

求解标准阶段-I可行性SDP问题，如果可行，则返回严格可行点。
详情请参考FlexibleLecture笔记。

def solve_phase_I_feasibility_SDP(F, G, mu):
    """
    求解标准阶段-I可行性SDP问题，如果可行，则返回严格可行点。
    详情请参考FlexibleLecture笔记。
    :param F:
    :param G:
    :param mu:
    :return:
    """
    n_hat, p, _ = F.shape
    c_hat = np.zeros((n_hat + 1, 1))
    c_hat[n_hat][0] = 1
    F_hat = np.zeros((n_hat + 1, p, p))
    np.copyto(F_hat[0:n_hat], F)
    F_hat[n_hat] = -np.eye(p)
    G_hat = G.copy()

    x0 = np.random.normal(loc=0, scale=1, size=(n_hat, 1))
    Tmp = G_hat.copy()
    for i in range(n_hat):
        Tmp += x0[i] * F_hat[i]
    eig_vals = np.linalg.eigvals(Tmp)
    s = np.max(eig_vals) + 1

    xs0 = np.block([[x0], [np.reshape(np.array([s]), (1, 1))]])

    Tmp = G_hat.copy()
    for i in range(n_hat + 1):
        Tmp += xs0[i] * F_hat[i]
    if not is_neg_def(Tmp):
        raise RuntimeError('xs0 应为负定矩阵。')

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4

    t0 = 1
    t = t0

    # 确保初始点在 t_0 = 1 的中心路径上
    args = (t, c_hat, F_hat, G_hat)
    xst, n_iter, _, _, _ = centering_step_with_early_exit_condition(xs0, epsilon, alpha, beta, *args, exit_condition_f)
    xs0 = xst
    t = mu * t
    cumulative_iter = n_iter
    n_hat = len(xst)

    feasible = False
    while True:
        args = (t, c_hat, F_hat, G_hat)

        xst, n_iter, _, _, _ = centering_step_with_early_exit_condition(xs0, epsilon, alpha, beta, *args, exit_condition_f)
        xs0 = xst
        cumulative_iter = cumulative_iter + n_iter

        f0 = my_f_0(xs0, c_hat, F_hat, G_hat)
        if f0 < 0:
            #print('信息：由于 s = {} 检测到可行性'.format(my_f_0(xs0, c_hat, F_hat, G_hat)))
            feasible = True
            break

        F_asterisk_t = G_hat.copy()
        for i in range(len(xs0)):
            F_asterisk_t += xs0[i] * F_hat[i]
        Z_asterisk_t = np.linalg.inv(-F_asterisk_t) / t
        dual = np.trace(G_hat @ Z_asterisk_t)
        if dual > 0:
            #print('信息：由于对偶值 = {} 检测到不可行性'.format(dual))
            feasible = False
            break

        if p / t < duality_gap_epsilon:
            break
        else:
            t = mu * t

    if feasible == True:
        return xs0[0:n_hat-1], cumulative_iter
    else:
        return None, cumulative_iter

生成参数 $(c, F, G, x^*, Z^*, p^* = 1)$ 和初始起始点 $x_0$ 的过程。
详情请参考FlexibleLecture笔记。

def get_feasible_c_F_G_xp_Z(n, p, p_asterisk):
    """
    生成参数 $(c, F, G, x^*, Z^*, p^*=1)$ 和初始起始点 $x_0$ 的过程。
    详情请参考FlexibleLecture笔记。
    :param n:
    :param p:
    :param p_asterisk:
    :return:
    """
    if not p_asterisk > 0:
        raise RuntimeError('目前仅支持 fp > 0。')

    count = 0
    while True:
        x_asterisk = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        dx = np.random.uniform(low=-1.0, high=1.0, size=(n, 1))
        assert (not np.allclose(dx[n - 1][0], 0))
        F = np.zeros((n, p, p))
        A = np.random.rand(p, p)
        S = -1 * (A @ A.T)  # -S 是半正定矩阵

        for i in range(n - 1):
            Tmp = np.random.normal(loc=0, scale=1.0, size=(p, p))
            F[i] = (Tmp + Tmp.T) / 2

        Tmp = np.zeros((p, p))
        for i in range(n - 1):
            Tmp += dx[i][0] * F[i]

        F[n - 1] = (S - Tmp) / dx[n - 1][0]

        Tmp = np.zeros((p, p))
        for i in range(n):Tmp += dx[i][0] * F[i]

if not is_neg_def(Tmp):
    raise RuntimeError('F(dx)-G 应为负定矩阵！')

G = np.zeros((p, p))
for i in range(n):
    G += -x_asterisk[i][0] * F[i]

B = np.random.rand(p, p)
Z_tmp = B @ B.T
scale = p_asterisk / np.trace(Z_tmp @ G)
if scale > 0:
    Z = Z_tmp * scale
    # print('信息：Z 已构造。')
    break
else:
    count += 1
    #print('信息：第 {} 次尝试生成 Z 失败，继续下一次尝试'.format(count))
    continue

if not np.allclose(np.trace(Z @ G), p_asterisk):
    raise RuntimeError('要求最优值为 fp。')

Tmp = G.copy()
for i in range(n):
    Tmp += x_asterisk[i][0] * F[i]

if not np.allclose(Tmp, np.zeros((p, p))):
    raise RuntimeError('应满足最优条件，F(xp)=0')

x0 = x_asterisk + dx

Tmp = G.copy()
for i in range(n):
    Tmp += x0[i][0] * F[i]

if not is_neg_def(Tmp):
    raise RuntimeError('应有 F(x0)<0')

c = np.zeros((n, 1))
for i in range(n):
    c[i][0] = -np.trace(Z @ F[i])

return c, F, G, Z, x_asterisk, x0
```

生成使 SDP 不可行的模型参数 $F,G$ 的过程

详情请参考 FlexibleLecture 笔记

```
[101]: def get_infeasible_F_G(n, p):
    """
    生成使 SDP 不可行的模型参数 $F, G$ 的过程
    详情请参考 FlexibleLecture 笔记
    :param n:
    :param p:
    :return:
    """
    Tmp = np.random.rand(p, p)
    Z = Tmp @ Tmp.T
    m = int(p * (p+1) / 2)
    z = np.zeros((m, 1))
    offset = 0
    for i in range(p):
        if i == 0:
            z[offset: offset+(p-i)]= 0.5 * np.reshape(np.diag(Z, k=i), (-1, 1))
        else:
            z[offset: offset + (p - i)] = np.reshape(np.diag(Z, k=i), (-1, 1))
        offset += (p-i)

    ns = null_space(z.T)
    F = np.zeros((n, p, p))
    for i in range(n):
        y = ns[:, i]
        offset = 0
        for j in range(p):
            F[i][np.where(np.eye(p, k=j) == 1)] = np.squeeze(y[offset:offset+(p-j)])
            if j > 0:
                F[i][np.where(np.eye(p, k=-j) == 1)] = np.squeeze(y[offset:offset + (p - j)])
            offset += (p - j)

    n_dial = 0
    G = np.zeros((p, p))
    threshold = 0.1
    while True:
        n_dial = n_dial + 1
        if n_dial > 100:
            raise RuntimeError('信息：经过 100 次尝试后，仍无法构造模型参数。')

        y = np.random.normal(loc=0, scale=1, size=(m, 1))
        offset = 0
        for j in range(p):
            G[np.where(np.eye(p, k=j) == 1)] = np.squeeze(y[offset:offset+(p-j)])
            if j > 0:
                G[np.where(np.eye(p, k=-j) == 1)] = np.squeeze(y[offset: offset+ (p - j)])
            offset += (p - j)
        if np.trace(G @ Z) > threshold:
            break
    return F, G, Z
```

绘制障碍法中用于检测 SDP 问题可行性的牛顿迭代次数平均值

```
[102]: def plot_phase_I_feasibility_detection(n, p, n_dial, mus, ax):
    """
    绘制障碍法中用于检测 SDP 问题可行性的牛顿迭代次数平均值
    :param n:
    :param p:
    :param n_dial:
    :param mus:
    :param ax:
    :return:
    """
    n_seeds = n_dial
    n_iterations = np.zeros((len(mus), n_seeds))
    for mu_i,  mu in enumerate(mus):
        for seed in range(n_seeds):
            #print('信息：可行性检测，seed={}, mu={}'.format(seed, mu))
            np.random.seed(seed)
            p_asterisk = 1.0
            c, F, G, Z, x_asterisk, _ = get_feasible_c_F_G_xp_Z(n, p, p_asterisk)
            x0, n_iter = solve_phase_I_feasibility_SDP(F, G, mu)

            if x0 is not None:
                print('信息：在 {} 次迭代后检测到可行'.format(n_iter))
            else:
                raise RuntimeError('应为可行。')

            n_iterations[mu_i][seed] = n_iter

    avg_iterations = np.average(n_iterations, axis=1)
    ax.plot(mus, avg_iterations.tolist(), marker='x', label='可行性检测，n={}, p={}'.format(n, p))
    ax.grid()
    ax.xaxis.set_minor_locator(MultipleLocator(2))
    ax.xaxis.set_major_locator(MultipleLocator(5))
    ax.legend()
    ax.set_xlabel(r'$\mu$')
    ax.set_ylabel('平均(迭代次数)')
```

绘制障碍法中用于检测 SDP 问题不可行性的牛顿迭代次数平均值

```
[103]: def plot_phase_I_infeasibility_detection(n, p, n_dial, mus, ax):
    """
    绘制障碍法中用于检测 SDP 问题不可行性的牛顿迭代次数平均值
    :param n:
    :param p:
    :param n_dial:
    :param mus:
    :param ax:
    :return:
    """
    n_seeds = n_dial
    n_iterations = np.zeros((len(mus), n_seeds))
    for mu_i, mu in enumerate(mus):
        for seed in range(n_seeds):
            #print('信息：不可行性检测，seed={}, mu={}'.format(seed, mu))
            np.random.seed(seed)
            F, G, Z = get_infeasible_F_G(n, p)
            x0, n_iter = solve_phase_I_feasibility_SDP(F, G, mu)

            if x0 is None:
                print('信息：在 {} 次迭代后检测到不可行'.format(n_iter))
            else:
                raise RuntimeError('应为不可行。')

            n_iterations[mu_i][seed] = n_iter

    avg_iterations = np.average(n_iterations, axis=1)
    ax.plot(mus, avg_iterations.tolist(), marker='+', label='不可行性检测，n={}, p={}'.format(n, p))
    ax.grid()
    ax.xaxis.set_minor_locator(MultipleLocator(2))
    ax.xaxis.set_major_locator(MultipleLocator(5))
    ax.legend()
    ax.set_xlabel(r'$\mu$')
    ax.set_ylabel('平均(迭代次数)')
```

```
[104]: if __name__ == "__main__":
    plt.figure(figsize=(12, 5))
    ax = plt.subplot(2, 1, 1)
    plot_phase_I_feasibility_detection(n=10, p=10, n_dial=3, mus=[2 * x for x in range(1, 5, 5)] + [10 * x for x in range(2, 12, 5)], ax=ax)
    ax = plt.subplot(2, 1, 2)
    plot_phase_I_infeasibility_detection(n=10, p=10, n_dial=3, mus=[2 * x for x in range(1, 5, 5)] + [10 * x for x in range(2, 12, 5)], ax=ax)
    plt.show()
```

信息：在 5 次迭代后检测到可行
信息：在 13 次迭代后检测到可行
信息：在 11 次迭代后检测到可行
信息：在 5 次迭代后检测到可行
信息：在 13 次迭代后检测到可行
信息：在 11 次迭代后检测到可行
信息：在 5 次迭代后检测到可行
信息：在 13 次迭代后检测到可行
信息：在 11 次迭代后检测到可行
信息：在 12 次迭代后检测到不可行
信息：在 11 次迭代后检测到不可行
信息：在 12 次迭代后检测到不可行
信息：在 17 次迭代后检测到不可行
信息：在 16 次迭代后检测到不可行
信息：在 18 次迭代后检测到不可行
信息：在 20 次迭代后检测到不可行
信息：在 18 次迭代后检测到不可行
信息：在 19 次迭代后检测到不可行

![](img/b015cc96619af130165835e8cb024601_528_0.png)

![](img/b015cc96619af130165835e8cb024601_528_1.png)

## 第11.6.3节_示例_图11.19_图11.20_NL51

2022年5月22日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# 保留所有权利。

# 创建者  : FlexibleLecture@Linkedin
# 创建日期: 2022年1月27日
# 版本 ='1.0'
```

## 1 演示：使用障碍法求解一类 SDP 的进一步实验

在《凸优化》（2004）一书中，障碍法被用于求解一类 SDP 问题

$$\begin{aligned}
\text{最小化} \quad & 1^T x \\
\text{约束条件} \quad & A + \text{diag}(x) \succeq 0
\end{aligned}$$

其中 $x \in R^n, A \in S^n$。

最优值的一个上界是

$$\bar{p} = -\min(\text{eig}(A)) * n$$

最优值的一个下界是

$$p_* = -\max(\text{eig}(A)) * n$$

上述 SDP 问题可以重写为先前演示中的标准形式

$$\begin{aligned}
\text{最小化} \quad & c^T x \\
\text{约束条件} \quad & F(x) = \sum_{i=1}^n x_i F_i + G \succeq 0
\end{aligned}$$

其中

$$\begin{aligned}
c &= 1_{n \times 1} \\
F_i & : [F_i]_{k,l} = \begin{cases} -1 & \text{若 } k = l = i \\ 0 & \text{其他情况} \end{cases} \\
G &= -A \in S^n
\end{aligned}$$

然后，可以应用第一阶段可行性问题的变分来获得一个严格可行点，作为障碍法的起始点。请注意，在求解第一阶段可行性问题时，一旦 $s$ 降至零以下，中心化步骤即可停止。

$$\begin{aligned} \text{最小化} \quad & s \ \text{约束条件} \quad & R(x, s) = \sum_{i=1}^n x_i F_i + G - sI \preceq 0 \ & s \ge s_{min} \ & x_i^2 \le M^2, i = 1, 2, ..., n \end{aligned}$$
(6)

在第一个实验中，模拟了 $\mu = 20$ 且 $n = 5, 50, 100, 200$ 的问题。附件是模拟结果，显示了达到最优值所需的迭代次数，不包括第一阶段可行性问题中的迭代。

在第二个实验中，对 $n = [10, 20, ..., 90]$ 的问题进行了多次模拟。

```python
import warnings
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
from scipy.stats import ortho_group
```

```python
def is_pos_def(x):
    """
    utility function, check whether matrix x is positive definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) > 0)


def is_neg_def(x):
    """
    utility function, check whether matrix x is negative definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) < 0)


def is_semi_pos_def(x):
    """
    utility function, check whether matrix x is semi-positive definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) >= 0)


def is_semi_neg_def(x):
    """
    utility function, check whether matrix x is semi-negative definite
    :param x:
    :return:
    """
    return np.all(np.linalg.eigvals(x) <= 0)
```

$f_0(x) = c^T x$
$\nabla f_0(x) = c$
$\nabla^2 f_0(x) = 0$

```python
def my_f_0(x, c, F, G):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, c, F, G):
    return True

def my_gradient_f_0(x, c, F, G):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return c

def my_hessian_f_0(x, c, F, G):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -\log \det(-F(x))$

如果在计算 $\det(-F(x))$ 时发生溢出，则 $F(x)$ 将递归地按 2 倍放大或按 0.5 倍缩小，直到不再发生溢出。

它要求 $F(x) \succ 0$。

$\phi(x)$ 的梯度，

$$\nabla \phi(x) = \begin{bmatrix} \vdots \ tr(-F(x)^{-1}F_i) \ \vdots \end{bmatrix}$$

$\phi(x)$ 的海森矩阵

$$\nabla^2 \phi(x)_{i,j} = \lim_{\Delta x_j \to 0} \frac{tr(-F(x + \Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} = tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i)$$

```python
def my_phi(x, c, F, G):
    """
    $\phi(x)=-\log \det(-F(x))$
    If overflow occurs in calculating $\det(-F(x))$,
    then $F(x)$ will be scaled up by 2 or down by 0.5 recursively,
    until no overflow occurs.
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    # print('Debug: trace(-Fx)={}'.format(np.trace(-Fx)))

    with warnings.catch_warnings():
        warnings.filterwarnings('ignore')
        phi = -1 * np.log(np.linalg.det(-Fx))
        if phi < 0 and np.isinf(phi):
            scale = 0.5
            while scale >= 2 ** -30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 1 / 2
            if np.isinf(phi):
                raise RuntimeError('phi = -inf')
            return phi
        elif phi > 0 and np.isinf(phi):
            scale = 2
            while scale <= 2 ** 30:
                scaled_Fx = scale * Fx
                phi = -1 * (np.log(np.linalg.det(-scaled_Fx)) - n * np.log(scale))
                if not np.isinf(phi):
                    break
                scale *= 2
            if np.isinf(phi):
                raise RuntimeError('phi = +inf')
            return phi
        else:
            return phi
```

```python
def my_phi_feasible(x, c, F, G):
    """
    It requires $F(x)\succ 0 $
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    return is_semi_neg_def(Fx)
```

```python
def my_gradient_phi(x, c, F, G):
    """
    gradient of $\phi(x)$
    \begin{equation}
    \begin{array}{rcl}
    \nabla\phi(x) & = & \left[\begin{array}{c}
    \vdots \ntr(-F(x)^{-1}F_i) \n\vdots
    \end{array}\right]
    \end{array}
    \end{equation}
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]
    g = [np.trace(-1 * np.linalg.inv(Fx) @ F[i]) for i in range(n)]
    return np.reshape(np.array(g), (n, 1))
```

```python
def my_hessian_phi(x, c, F, G):
    """
    Hessian of $\phi(x)$
    $$
    \begin{array}{rcl}
    \nabla^2\phi(x)_{i,j} & = & \displaystyle{\lim_{\Delta x_j\rightarrow 0}}\dfrac{tr(-F(x+\Delta x_j \vec{e}_j)^{-1}F_i) - tr(-F(x)^{-1}F_i)}{\Delta x_j} \n    & = & tr((-F(x)^{-1})F_j(-F(x)^{-1})F_i) \n    \end{array}
    $$
    :param x:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n = len(x)
    Fx = G.copy()
    for i in range(n):
        Fx += x[i][0] * F[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx)
    H = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            H[i][j] = np.trace(minus_inv_Fx @ F[j] @ minus_inv_Fx @ F[i])

    if not is_pos_def(H):
        raise RuntimeError('Hessian should be positive.')
    return H
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(x, t, c, F, G):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_f_0(x, c, F, G) + my_phi(x, c, F, G)


def my_f_feasible(x, t, c, F, G):
    return my_f_0_feasible(x, c, F, G) and my_phi_feasible(x, c, F, G)


def my_gradient_f(x, t, c, F, G):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_gradient_f_0(x, c, F, G) + my_gradient_phi(x, c, F, G)


def my_hessian_f(x, t, c, F, G):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    return t * my_hessian_f_0(x, c, F, G) + my_hessian_phi(x, c, F, G)
```

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
def my_newton_step_decrement(x, args):
    """
    Calculation of the Newton step: $\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param x:
    :param args:
    :return:
    """
    gradient = my_gradient_f(x, *args)
    hessian = my_hessian_f(x, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')
```

回溯线搜索实现，参见教材中的算法 9.2

```python
def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    Backtracking line search implementation, see to Algorithm 9.2 in the textbook
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    step = 1
    while f(x + step * delta_x, *args) > f(x, *args) + alpha * step * df(x, *args).T @ delta_x:
        step *= beta
    return step
```

:param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。

def centering_step(x0, epsilon, alpha, beta, barrier_t, c, F, G):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$ 和 $\beta$。
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param c:
    :param F:
    :param G:
    :return:
    """
    x = x0
    args = (barrier_t, c, F, G)
    x_nt, decrement = my_newton_step_decrement(x, args)

    line_search_steps = []
    fx = [my_f(x, *args)]
    decrements = [decrement]
    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        x_next = x + step * x_nt
        x = x_next
        x_nt, decrement = my_newton_step_decrement(x, args)

        # print(r'Info: iteration={}, barrier_t={}, decrement={}, line search step ={}'.format(iteration, barrier_t,
        line_search_steps.append(step)
        fx.append(my_f(x, *args))
        decrements.append(decrement)

        iteration = iteration + 1

    n_iter = iteration
    xt = x
    return xt, n_iter, fx, decrements, line_search_steps

对数障碍函数为

$$\phi_{feas}(x, s) = \phi_1(x, s) + \phi_2(x, s) + \phi_3(x, s) \quad (8)$$

其中

$$\begin{aligned} \phi_1(x, s) &= -\log \det(-R(x, s)) \\ \phi_2(x, s) &= -\log(s - s_{min}) \\ \phi_3(x, s) &= -\sum_{i=1}^n \log(M^2 - x_i^2) \end{aligned} \quad (9)$$

对数障碍函数的梯度为

$$\nabla_{feas}(x, s) = \nabla \phi_1(x, s) + \nabla \phi_2(x, s) + \nabla \phi_3(x, s) \quad (10)$$

对数障碍函数的海森矩阵为

$$\nabla^2_{feas}(x, s) = \nabla^2 \phi_1(x, s) + \nabla^2 \phi_2(x, s) + \nabla^2 \phi_3(x, s) \quad (11)$$

def my_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x, s) & = & \phi_{1}(x, s) + \phi_{2}(x, s) + \phi_{3}(x, s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x, s) & = & -\log \det(-R(x, s)) \\
    \phi_2(x, s) & = & -\log (s-s_{min}) \\
    \phi_3(x, s) & = & -\displaystyle{\sum_{i=1}^n} \log (M^2-x_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]

    with warnings.catch_warnings():
        warnings.filterwarnings('ignore')
        phi_1 = -1 * np.log(np.linalg.det(-Fx_hat))

        if phi_1 < 0 and np.isinf(phi_1):
            scale = 0.5
            while scale >= 2 ** -30:
                scaled_Fx_hat = scale * Fx_hat
                phi_1 = -1 * (np.log(np.linalg.det(-scaled_Fx_hat)) - n_hat * np.log(scale))
                if not np.isinf(phi_1):
                    # print('phi_s={}, scale = {}'.format(phi_1, scale))
                    break
                scale *= 1 / 2
            if np.isinf(phi_1):
                raise RuntimeError('phi = -inf')
        elif phi_1 > 0 and np.isinf(phi_1):
            scale = 2
            while scale <= 2 ** 30:
                scaled_Fx_hat = scale * Fx_hat
                phi_1 = -1 * (np.log(np.linalg.det(-scaled_Fx_hat)) - n_hat * np.log(scale))
                if not np.isinf(phi_1):
                    # print('phi_s={}, scale = {}'.format(phi_1, scale))
                    break
                scale *= 2
            if np.isinf(phi_1):
                raise RuntimeError('phi = +inf')

    s = xs[-1]
    phi_2 = -1 * np.log(s - s_min)

    phi_3 = 0
    for i in range(n_hat - 1):
        phi_3 += -1 * np.log(x_bound ** 2 - xs[i] ** 2)

    return phi_1 + phi_2 + phi_3

def my_phi_feasible_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    它要求 $F(x)\succeq 0, s>s_{min}, x^2 < M^2$。
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]
    s = xs[-1]
    return is_semi_neg_def(Fx_hat) and s > s_min and np.all(xs[0:-1] > -x_bound) and np.all(xs[0:-1] < x_bound)

def my_gradient_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数的梯度为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x,s) & = & \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
    \nabla_{feas}(x,s) & = & \nabla \phi_{1}(x,s) + \nabla \phi_{2}(x,s) + \nabla \phi_3(x,s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x,s) & = & -\log \det(-R(x,s)) \\
    \phi_2(x,s) & = & -\log (s-s_{min}) \\
    \phi_3(x,s) & = & -\displaystyle{\sum_{i=1}^n} \log (M^2-x_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]
    g1 = [np.trace(-1 * np.linalg.inv(Fx_hat) @ F_hat[i]) for i in range(n_hat)]

    s = xs[-1]
    g2 = np.zeros((n_hat, 1))
    g2[-1][0] = -1 / (s - s_min)

    g3 = np.zeros((n_hat, 1))
    for i in range(n_hat - 1):
        g3[i][0] = 2 * xs[i] / (x_bound ** 2 - xs[i] ** 2)

    return np.reshape(np.array(g1), (n_hat, 1)) + g2 + g3

def my_hessian_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound):
    """
    对数障碍函数的海森矩阵为
    \begin{equation}
    \begin{array}{rcl}
    \phi_{feas}(x,s) & = & \phi_{1}(x,s) + \phi_{2}(x,s) + \phi_{3}(x,s) \\
    \nabla^2_{feas}(x,s) & = & \nabla^2 \phi_{1}(x,s) + \nabla^2 \phi_{2}(x,s) \\
    & + & \nabla^2 \phi_3(x,s) \\
    \end{array}
    \end{equation}
    其中
    \begin{equation}
    \begin{array}{rcl}
    \phi_1(x,s) & = & -\log \det(-R(x,s)) \\
    \phi_2(x,s) & = & -\log (s-s_{min}) \\
    \phi_3(x,s) & = & -\displaystyle{\sum_{i=1}^{n}} \log (M^2-x_i^2) \\
    \end{array}
    \end{equation}
    :param xs:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :return:
    """
    n_hat = len(xs)
    Fx_hat = G_hat.copy()
    for i in range(n_hat):
        Fx_hat += xs[i][0] * F_hat[i]

    minus_inv_Fx = -1 * np.linalg.inv(Fx_hat)
    H1 = np.zeros((n_hat, n_hat))
    for i in range(n_hat):
        for j in range(n_hat):
            H1[i][j] = np.trace(minus_inv_Fx @ F_hat[j] @ minus_inv_Fx @ F_hat[i])

    s = xs[-1]
    H2 = np.zeros((n_hat, n_hat))
    H2[n_hat - 1][n_hat - 1] = 1 / ((s - s_min) ** 2)

    H3 = np.zeros((n_hat, n_hat))
    for i in range(n_hat - 1):
        H3[i][i] = 2 / (x_bound ** 2 - xs[i] ** 2) + 4 * (xs[i] ** 2) / ((x_bound ** 2 - xs[i] ** 2) ** 2)

    # if not is_pos_def(H1):
    #     raise RuntimeError('Hessian I should be positive.')
    if not is_pos_def(H1 + H2 + H3):
        raise RuntimeError('Hessian I+II+III should be positive.')
    return H1 + H2 + H3

def my_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_f_0(xs, c_hat, F_hat, G_hat) + my_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)

def my_f_phase_I_feasible(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return my_f_0_feasible(xs, c_hat, F_hat, G_hat) and my_phi_feasible_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)

def my_gradient_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_gradient_f_0(xs, c_hat, F_hat, G_hat) + my_gradient_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)

def my_hessian_f_phase_I(xs, t, c_hat, F_hat, G_hat, s_min, x_bound):
    return t * my_hessian_f_0(xs, c_hat, F_hat, G_hat) + my_hessian_phi_phase_I(xs, c_hat, F_hat, G_hat, s_min, x_bound)

牛顿步的计算：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$，在第一阶段可行性问题中

## 75: def my_newton_step_decrement_phase_I(xs, args):
    """
    牛顿步的计算：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$，用于第一阶段可行性问题
    :param xs:
    :param args:
    :return:
    """
    gradient = my_gradient_f_phase_I(xs, *args)
    hessian = my_hessian_f_phase_I(xs, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_nt = np.linalg.inv(KKT) @ (-1 * residual)
        decrement_1 = -1 * gradient.T @ x_nt
        decrement_2 = x_nt.T @ hessian @ x_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        return x_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invertible!')

回溯线搜索实现，参见教材中的算法 9.2

## 76: def backtracking_line_search_phase_I(f, df, xs, delta_x, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param xs:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    step = 1
    while (not my_f_phase_I_feasible(xs + delta_x * step, *args)) or f(xs + delta_x * step, *args) > f(xs, *args) + alpha * step * ((df(xs, *args).T @ delta_x).item()):
        step = beta * step
    return step

提前退出条件

## 77: def exit_condition_f(x0):
    """
    提前退出条件
    :param x0:
    :return:
    """
    s = x0[-1]
    early_exit = False
    if s < 0:
        early_exit = True
    return early_exit

中心化步骤，用于求解第一阶段可行性问题，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

## 78: def centering_step_phase_I_with_early_exit_condition(xs0, epsilon, alpha, beta, barrier_t, c_hat, F_hat, G_hat, s_min, x_bound, early_exit_condition_f, max_iteration=100):
    """
    中心化步骤，用于求解第一阶段可行性问题，通过最小化 $tf_0+\phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param early_exit_condition_f:
    :param xs0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param c_hat:
    :param F_hat:
    :param G_hat:
    :param s_min:
    :param x_bound:
    :param max_iteration:
    :return:
    """
    xs = xs0
    args = (barrier_t, c_hat, F_hat, G_hat, s_min, x_bound)
    xs_nt, decrement = my_newton_step_decrement_phase_I(xs, args)
    line_search_steps = []
    fx = [my_f_phase_I(xs, *args)]
    decrements = [decrement]

    iteration = 1
    while decrement / 2 > epsilon:
        step = backtracking_line_search_phase_I(my_f_phase_I, my_gradient_f_phase_I, xs, xs_nt, alpha, beta, args)
        xs_next = xs + step * xs_nt
        xs = xs_next

        if early_exit_condition_f(xs):
            # print('Info: Early exit condition satisfied.')
            break

        xs_nt, decrement = my_newton_step_decrement_phase_I(xs, args)
        line_search_steps.append(step)
        fx.append(my_f_phase_I(xs, *args))
        decrements.append(decrement)

        #print(r'Info: iteration={}, barrier_t={}, decrement={}, line search step={}, step.s={}, s={}, f={}'.format(iteration, barrier_t, decrement, step, xs_nt[-1], xs[-1], my_f_phase_I(xs, *args)))

        iteration = iteration + 1
        if iteration > max_iteration:
            break

    n_iter = iteration
    xst = xs
    return xst, n_iter, fx, decrements, line_search_steps

通过求解第一阶段可行性问题来获得一个严格可行的起始点
详情请参考 FlexibleLecture Note

## 79: def get_strict_feasible_start_point(c, F, G, s_min=-100, x_bound=100):
    """
    通过求解第一阶段可行性问题来获得一个严格可行的起始点
    详情请参考 FlexibleLecture Note
    :param x_bound:
    :param s_min:
    :param c:
    :param F:
    :param G:
    :return:
    """
    n_hat, p, _ = F.shape
    c_hat = np.zeros((n_hat + 1, 1))
    c_hat[n_hat][0] = 1

    F_hat = np.zeros((n_hat + 1, p, p))
    np.copyto(F_hat[0:n_hat], F)

    F_hat[n_hat] = -np.eye(p)
    G_hat = G.copy()

    x0 = np.zeros((n_hat, 1))
    Tmp = G_hat.copy()
    for i in range(n_hat):
        Tmp += x0[i] * F_hat[i]
    eig_vals = np.linalg.eigvals(Tmp)
    s = np.max(eig_vals) + 1

    xs0 = np.block([[x0], [np.reshape(np.array([s]), (1, 1))]])

    Tmp = G_hat.copy()
    for i in range(n_hat + 1):
        Tmp += xs0[i] * F_hat[i]
    if not is_neg_def(Tmp):
        raise RuntimeError('xs0 should be negative definite.')

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-3
    mu = 50

    t0 = 1
    t = t0

    cumulative_iteration = 0

    # 确保初始点在 t_0 = 1 的中心路径上
    args = (t, c_hat, F_hat, G_hat, s_min, x_bound)
    xst, n_iter, fx, decrement, tx = centering_step_phase_I_with_early_exit_condition(xs0, epsilon, alpha, beta, *args, exit_condition_f)
    xs0 = xst
    cumulative_iteration = cumulative_iteration + n_iter - 1
    t = mu * t
    n_hat = len(xst)
    feasible = False
    while True:
        args = (t, c_hat, F_hat, G_hat, s_min, x_bound)
        xst, n_iter, fx, decrement, tx = centering_step_phase_I_with_early_exit_condition(xs0, epsilon, alpha, beta, *args, exit_condition_f)
        xs0 = xst

        cumulative_iteration = cumulative_iteration + n_iter - 1
        if my_f_0(xs0, c_hat, F_hat, G_hat) < 0:
            feasible = True
            break

        if p / t < duality_gap_epsilon:
            break
        else:
            t = mu * t

    if feasible:
        return xs0[0:n_hat - 1]
    else:
        return None

根据 $A + diag(x) \succeq 0$ 生成模型参数 $c, F, G$
详情请参考 FlexibleLecture Note

## 80: def get_c_F_G_11_47(n, p):
    """
    根据 $A+diag(x)\succeq 0$ 生成模型参数 $c, F, G$
    详情请参考 FlexibleLecture Note
    :param n:
    :param p:
    :return:
    """
    if n != p:
        raise RuntimeError('only support n=p scenario.')
    U = ortho_group.rvs(p)
    eig_vals = np.random.uniform(low=-1, high=1, size=(p, 1))
    A = U @ np.diag(np.squeeze(eig_vals)) @ U.T  # $A=U^T \diag{\lambda_i} U$，其中 $U$ 是正交矩阵
    G = -A

    F = np.zeros((n, p, p))
    for i in range(n):
        F[i] = np.zeros((p, p))
        F[i][i][i] = -1
    c = np.ones((n, 1))

    return c, F, G, eig_vals

绘制关于不同维度 SDP 的障碍法进展的图表，显示对偶间隙、牛顿衰减量、牛顿步长、$f_0 - f_p (f_p = p^*)$ 与累积牛顿步数的关系

## 81: def plot_figure_feasibility_start_convergence(n_s, mu, seed):
    """
    绘制关于不同维度 SDP 的障碍法进展的图表，显示对偶间隙、牛顿衰减量、牛顿步长、$f_0-f_p (f_p=p^*)$ 与累积牛顿步数的关系
    :param n_s:
    :param mu:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 10))
    ax0 = plt.subplot(4, 1, 1)
    ax0_twin = ax0.twinx()
    ax1 = plt.subplot(4, 1, 2)
    ax2 = plt.subplot(4, 1, 3)
    ax3 = plt.subplot(4, 1, 4)

    markers = ['o', 's', 'v', '<']

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4

    for n_index, n in enumerate(n_s):
        p = n
        np.random.seed(seed)
        c, F, G, eig_vals = get_c_F_G_11_47(n, p)

        marker = markers[n_index]

        # 使用第一阶段方法获取可行起始点 x0
        #print('Info: start solving the phase I feasibility problem ...')
        x0 = get_strict_feasible_start_point(c, F, G)
        # print('Info: a feasible start point x0 is found.')
        # print('Info: start solving small SDP...')

t0 = 1
t = t0

cumulative_iteration = 0
dual_gaps = []
decrements = []
fx_es = []
iteration_index_vs_decrement = []
line_search_steps = []
f0_es = []

# 为确保初始点位于中心路径上，且 t_0 = 1
args = (t, c, F, G)
xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)

f0_es = f0_es + [my_f_0(x0, c, F, G)] * len(decrement)
line_search_steps = line_search_steps + tx
dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
decrements = decrements + decrement
fx_es = fx_es + (np.array(fx) / t).tolist()
iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
cumulative_iteration = cumulative_iteration + n_iter - 1

x0 = xt
t = mu * t

while True:
    args = (t, c, F, G)
    xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
    f0_es = f0_es + [my_f_0(x0, c, F, G)] * len(decrement)

    line_search_steps = line_search_steps + tx
    dual_gaps = dual_gaps + [p / (t / mu)] * len(decrement)
    decrements = decrements + decrement
    fx_es = fx_es + (np.array(fx) / t).tolist()
    iteration_index_vs_decrement = iteration_index_vs_decrement + [i for i in range(cumulative_iteration, cumulative_iteration + n_iter)]
    cumulative_iteration = cumulative_iteration + n_iter - 1

    x0 = xt
    if p / t < duality_gap_epsilon:
        break
    else:
        t = mu * t

f0_es = f0_es + [my_f_0(x0, c, F, G)]
dual_gaps = dual_gaps + [p / t]

ax0.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], dual_gaps, linestyle='solid',
             label=r'n=p={}'.format(n))
ax0_twin.semilogy(iteration_index_vs_decrement, decrements, marker='+', linestyle='dotted')
ax0.xaxis.set_minor_locator(MultipleLocator(1))
ax0.xaxis.set_major_locator(MultipleLocator(5))
ax0.xaxis.grid(True, which='both')
ax0.set_ylabel('duality_gap')
ax0_twin.set_ylabel(r'$\lambda^2$')

ax1.plot(range(1, len(line_search_steps) + 1), line_search_steps, marker=marker, fillstyle='none', linestyle='solid',
         label=r'n=p={}'.format(n))
ax1.xaxis.set_minor_locator(MultipleLocator(1))
ax1.xaxis.set_major_locator(MultipleLocator(5))
ax1.xaxis.grid(True, which='both')
ax1.set_ylabel('newton step length: t')

fp = np.min(np.array(f0_es))
ax2.semilogy(iteration_index_vs_decrement + [max(iteration_index_vs_decrement)], np.squeeze(np.abs(np.array(f0_es) - fp)),
             linestyle='dashed', label=r'fp={:.3f},n=p={}'.format(fp, n))
ax2.xaxis.set_minor_locator(MultipleLocator(1))
ax2.xaxis.set_major_locator(MultipleLocator(5))
ax2.xaxis.grid(True, which='both')
ax2.set_ylabel('f0-fp')

ax3.semilogy(iteration_index_vs_decrement, abs(np.array(fx_es)) + 1e-14,
             linestyle='dashed', label=r'fp={:.3f},n=p={}'.format(fp, n))
ax3.xaxis.set_minor_locator(MultipleLocator(1))
ax3.xaxis.set_major_locator(MultipleLocator(5))
ax3.xaxis.grid(True, which='both')
ax3.set_xlabel('iteration')
ax3.set_ylabel(r'$abs(f_0(x)+\phi(x)/t)$')

ax2.legend()
ax3.legend()

plt.show()

绘制平均牛顿迭代次数与问题维度 $n$ 的关系图

[82]: def plot_convergence_speed_vs_n(n_s, mu, n_dial):
    """
    绘制平均牛顿迭代次数与问题维度 $n$ 的关系图
    :param n_s:
    :param mu:
    :param n_dial:
    :return:
    """
    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = 1 * 1e-4
    n_seed = n_dial
    cumulative_iterations = np.zeros((len(n_s), n_seed))
    for n_i, n in enumerate(n_s):
        p = n
        for seed in range(n_seed):
            np.random.seed(seed)
            c, F, G, _ = get_c_F_G_11_47(n, p)

            # 使用第一阶段方法获取严格可行的起始点 x0
            # print('Ifo: 开始求解第一阶段可行性问题 ...')
            x0 = get_strict_feasible_start_point(c, F, G)
            # print('Info: 开始求解小型 SDP...')

            t0 = 1
            t = t0

            total_iter = 0
            # 为确保初始点位于中心路径上，且 t_0 = 1
            args = (t, c, F, G)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args)
            x0 = xt
            t = mu * t

            while True:
                args = (t, c, F, G)
                xt, n_iter, _, _, _ = centering_step(x0, epsilon, alpha, beta, *args)
                x0 = xt
                total_iter = total_iter + n_iter

                if p / t < duality_gap_epsilon:
                    break
                else:
                    t = mu * t

            cumulative_iterations[n_i][seed] = total_iter

    avg_num_iter = np.average(cumulative_iterations, axis=1)
    std_num_iter = np.std(cumulative_iterations, axis=1)

    plt.errorbar(n_s, avg_num_iter, yerr=std_num_iter)
    plt.xlabel(r'n')
    plt.ylabel(r'average iterations')
    plt.grid()
    plt.show()

[83]: if __name__ == "__main__":
    plot_figure_feasibility_start_convergence(n_s=[5, 50], mu=20, seed=1)

![](img/b015cc96619af130165835e8cb024601_552_0.png)

[84]: if __name__ == "__main__":
    plot_convergence_speed_vs_n(n_s=[10 * i for i in range(1, 5)], mu=20, n_dial=3)

![](img/b015cc96619af130165835e8cb024601_553_0.png)

# 第11.7.4节_示例_图11.21_NL52

2022年5月23日

```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/28/2022
# version ='1.0'
```

# 1 演示：使用原始-对偶内点法求解小型线性规划的进一步实验

在《凸优化》（2004版）一书中，原始-对偶内点法被应用于以下不等式形式的线性规划问题，

$$
\begin{aligned}
\text{最小化} \quad & c^T x \\
\text{满足} \quad & Ax \preceq b
\end{aligned}
$$

(1)

其中 $A \in R^{m \times n}$。

在之前的演示中，已经讨论了一种随机生成 $A, b, c$ 的方法，使得问题具有严格的原始可行性和对偶可行性，且最优值为 $p^* = 1$。

此处重复原始-对偶内点法，

## 1.0.1 原始-对偶内点法

1. 给定如下凸问题

$$
\begin{aligned}
\text{最小化} \quad & f_0(x) \\
\text{满足} \quad & f_i(x) \leq 0 \quad i = 1, 2, ..., m \\
& Ax = b
\end{aligned}
$$

(2)

2. 给定满足 $f_1(x) < 0, ..., f_m(x) < 0, \lambda \succeq 0, \mu > 1, \epsilon_{feas} > 0, \epsilon > 0$ 的 $x$
3. 重复：
    (a) 通过设置 $t \leftarrow \mu m / \hat{\eta}$ 确定 $t$
    (b) 计算原始-对偶搜索方向 $\Delta y_{pd}$
    (c) 通过确定步长 $s > 0$ 并设置 $y \leftarrow y + s \Delta y_{pd}$ 进行线搜索并更新
    直到 $\| r_{pri} \|_2 \leq \epsilon_{feas}$，$\| r_{dual} \|_2 \leq \epsilon_{feas}$ 且 $\hat{\eta} \leq \epsilon$

当将原始-对偶内点法应用于上述线性规划问题时，原始-对偶搜索方向 $\Delta y_{pd} = (\Delta x_{pd}, \Delta \lambda_{pd})$ 被定义为以下方程的解，

$$H \begin{bmatrix} \Delta x_{pd} \\ \Delta \lambda_{pd} \end{bmatrix} = - \begin{bmatrix} \gamma_{dual} \\ \gamma_{cent} \end{bmatrix} \quad (3)$$

其中

$$H = \begin{bmatrix} \nabla^2 f_0(x) + \sum_{i=0}^m \lambda_i \nabla^2 f_i(x) & Df(x)^T \\ -diag(\lambda)Df(x) & -diag(f(x)) \end{bmatrix}$$

$$f_0(x) = c^T x$$

$$f(x) = \begin{bmatrix} f_1(x) \\ f_2(x) \\ \dots \\ f_m(x) \end{bmatrix} = \begin{bmatrix} a_1^T x - b \\ a_2^T x - b \\ \dots \\ a_m^T x - b \end{bmatrix} = Ax - b \quad (4)$$

$$\nabla f_0(x) = c$$

$$Df(x) = \begin{bmatrix} \nabla f_1(x)^T \\ \nabla f_2(x)^T \\ \dots \\ \nabla f_m(x)^T \end{bmatrix} = A$$

$$\nabla^2 f_0(x) = \mathbf{0}_{n \times n}$$

$$\nabla^2 f_i(x) = \mathbf{0}_{n \times n}$$

经过一些计算，

$$H = \begin{bmatrix} \mathbf{0}_{n \times n} & A^T \\ -diag(\lambda)A & -diag(Ax - b) \end{bmatrix}$$

$$r_{dual} = c + A^T \lambda$$

$$r_{center} = -diag(\lambda)(Ax - b) - \frac{1}{t} \mathbf{1}_m \quad (5)$$

代理对偶间隙（$\hat{\eta}(x, \lambda)$）的计算以及步长的线搜索与《凸优化》（2004版）第11.7.3节中的描述相同。

```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

$f_0(x) = c^T x$

$\nabla f_0(x) = c$

$\nabla^2 f_0(x) = \mathbf{0}_{n \times n}$

```
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param t:
```

```python
def my_f_0(x, t, A, b, c):
    """
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True

def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))

def get_A_b(m, n, p_asterisk, nI, duality_gap):
    """
    生成模型参数 A, b, c，其最优解为 xp，起始点为 x0，
    最优值等于 p ($p_+$)，且
    对偶间隙等于 duality_gap ($d_+$)
    参考 FlexibleLecture 笔记中的算法-2
    :param m:
    :param n:
    :param p_asterisk:
    :param nI: $\mathcal{I}$，不等式约束激活的数量，即 $|I[Ax^*=b]|_1=/\lambda\neq 0/$
    :param duality_gap:
    :return:
    """
    if nI > m or nI < 0:
        raise RuntimeError('nI 应小于或等于 m，且大于零。')

    x_asterisk_init = -np.random.rand(n, 1)
    A = np.random.rand(m, n)
    b = np.zeros((m, 1))

    # 在实验中，设置 $\lambda [0: (m - nI)]=0, \lambda [m - nI:]>0$
    lambda_ = np.random.rand(m, 1)
    if m - nI > 0:
        lambda_[0:m - nI, 0] = 0

    c = -A.T @ lambda_
    x0 = -1 * np.ones((n, 1))

    f_min = my_f_0(x_asterisk_init, None, None, None, c)
    if not f_min > 0:
        raise RuntimeError('实验中最好使最优值 > 0。')

    # 缩放参数，使原始值 = p
    beta = p_asterisk / f_min
    x_asterisk = x_asterisk_init * beta

    f_min = my_f_0(x_asterisk, None, None, None, c)
    # print('fmin={}, p ={}'.format(f_min, p))

    # 重新缩放 C, A, xp，使 x0 处的对偶间隙为 dual_gap
    f_x0 = c.T @ x0
    gamma = (duality_gap + p_asterisk) / f_x0
    c = gamma * c
    A = gamma * A
    x_asterisk = x_asterisk / gamma

    Ax = A @ x_asterisk
    eta = 1
    for i, lambda_i in enumerate(lambda_):
        if lambda_i > 0:
            b[i] = Ax[i]
        else:
            b[i] = Ax[i] + np.random.rand(1, 1) * eta

    if not (np.linalg.matrix_rank(A) == min(m, n)):
        raise RuntimeError('A 不是满秩的？')

    if not np.allclose(A @ x_asterisk, b) and not (np.all(A @ x_asterisk <= b)):
        raise RuntimeError('问题不可行？ A @ x <=b')

    if not np.all(A @ x0 <= b):
        raise RuntimeError('起始点应在 Ax <= b 处可行')

    if not (np.allclose(c + A.T @ lambda_, 0)):
        raise RuntimeError('问题不可行？ c + A.T @ lambda == 0')

    if not (np.allclose(lambda_.T @ (A @ x_asterisk - b), 0)):
        raise RuntimeError('问题不可行？ lambda.T @ (A @ x - b) == 0')

    if not np.allclose(f_min - p_asterisk, 0):
        raise RuntimeError('要求 f_min = p')

    if not np.allclose(my_f_0(x0, None, A, b, c) - p_asterisk, duality_gap):
        raise RuntimeError('要求对偶间隙 = {}'.format(duality_gap))

    return A, b, c, x_asterisk, x0

def my_primal_dual_search_direction(x, lambda_, t, A, b, c):
    """
    通过直接矩阵求逆求解原始-对偶搜索方向
    :param x:
    :param lambda_:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    m, n = A.shape
    H = np.block([[np.zeros((n, n)), A.T], [-np.diag(np.squeeze(lambda_)) @ A, -np.diag(np.squeeze(A @ x - b))]])
    r_dual = my_gradient_f_0(x, t, A, b, c) + A.T @ lambda_
    r_cent = -np.diag(np.squeeze(lambda_)) @ (A @ x - b) - 1 / t * np.ones((m, 1))
    r = np.block([[r_dual], [r_cent]])

    cond = np.linalg.cond(H)
    if cond < 1e30:
        delta_y_pd = np.linalg.inv(H) @ (-r)
        delta_x_pd = delta_y_pd[0:n]
        delta_lambda_pd = delta_y_pd[n:]
        return delta_x_pd, delta_lambda_pd
    else:
        raise RuntimeError('H 不可逆。')

def backtracking_line_search(x, lambda_, delta_x_pd, delta_lambda_pd, alpha, beta, t, args):
    """
    标准回溯线搜索方法
    参考教科书第 11.7.3 节
    :param x:
    :param lambda_:
    :param delta_x_pd:
    :param delta_lambda_pd:
    :param alpha:
    :param beta:
    :param t:
    :param args:
    :return:
    """
    A, b, c = args
    m, n = A.shape
    tmp = [-lambda_[i][0] / delta_lambda_pd[i][0] if delta_lambda_pd[i][0] < 0 else 1 for i in range(m)]
    s_max = min(1, np.min(tmp))
    s = 0.99 * s_max
    while True:
        x_next = x + s * delta_x_pd
        if np.all(A @ x_next - b < 0):
            break
        else:
            s = beta * s

    r_dual_current = my_gradient_f_0(x, t, A, b, c) + A.T @ lambda_
    r_cent_current = -np.diag(np.squeeze(lambda_)) @ (A @ x - b) - 1 / t * np.ones((m, 1))
    r_current = np.block([[r_dual_current], [r_cent_current]])
    r_current_norm = np.linalg.norm(r_current)
    while True:
        x_next = x + s * delta_x_pd
        lambda_next = lambda_ + s * delta_lambda_pd
        r_dual_next = my_gradient_f_0(x_next, t, A, b, c) + A.T @ lambda_next
        r_cent_next = -np.diag(np.squeeze(lambda_next)) @ (A @ x_next - b) - 1 / t * np.ones((m, 1))
        r_next = np.block([[r_dual_next], [r_cent_next]])
        r_next_norm = np.linalg.norm(r_next)

        if r_next_norm <= (1 - alpha * s) * r_current_norm:
            break
        else:
            s = beta * s

    return s

def plot_convergence_speed(m, n, mu, seed, max_iteration=100):
    """
    绘制 $\hat{\eta}$ 和 $r_{feas}$ 的收敛过程
    :param m:
    :param n:
    :param mu:
    :param seed:
    :return:
    """
    plt.figure(figsize=(12, 6))
    ax1 = plt.subplot(3, 1, 1)
    ax2 = plt.subplot(3, 1, 2)
    ax3 = plt.subplot(3, 1, 3)

    if m < n:
        raise RuntimeError('要求 m > n')

    r_pri = 0

    lambda_zeros_num = [0, int(m / 4), int(m / 2), int(3 * m / 4), m - 1]  # [int(3 * m / 4)]#, m-1] #
    for z_i, zero_num in enumerate(lambda_zeros_num):
        nI = m - zero_num
        np.random.seed(seed)

        p_asterisk = 1
        duality_gap = 100
        A, b, c, _, x0 = get_A_b(m, n, p_asterisk, nI, duality_gap)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-8
        epsilon_feas = 1e-8

        lambda_0 = -1 / (A @ x0 - b)
        eta_0 = -(lambda_0.T @ (A @ x0 - b)).item()
        t = m / eta_0

        # 保存统计数据
        eta_s = [eta_0]
        r_dual_0 = my_gradient_f_0(x0, t, A, b, c) + A.T @ lambda_0
        r_dual_0_norm = np.linalg.norm(r_dual_0)
        r_feas = [np.sqrt(r_pri ** 2 + r_dual_0_norm ** 2)]
        f0_s = [my_f_0(x0, t, A, b, c)]

        eta = eta_0
        x = x0
        lambda_ = lambda_0
        args = (A, b, c)
        iteration = 0
        success = False
        while True:
            t = mu * m / eta
            delta_x_pd, delta_lambda_pd = my_primal_dual_search_direction(x, lambda_, t, A, b, c)
            s = backtracking_line_search(x, lambda_, delta_x_pd, delta_lambda_pd, alpha, beta, t, args)
            x_next = x + s * delta_x_pd
            lambda_next = lambda_ + s * delta_lambda_pd
            x = x_next
            lambda_ = lambda_next

            eta = -(lambda_.T @ (A @ x - b)).item()
            r_dual = my_gradient_f_0(x, t, A, b, c) + A.T @ lambda_
            r_dual_norm = np.linalg.norm(r_dual)

            # 保存统计数据
            eta_s.append(eta)
            r_feas.append(np.sqrt(r_pri ** 2 + r_dual_norm ** 2))
            f0_s.append(my_f_0(x, t, A, b, c))

            # print('Info: iteration={}, |r_dual|={}, eta={}, s={}'.format(iteration, r_dual_norm, eta, s))
            iteration += 1

            if r_dual_norm < epsilon_feas and eta < epsilon:
                success = True
                break
            if iteration > max_iteration:
                break

        if success:
            print('信息：最终 fp={}'.format(my_f_0(x, t, A, b, c)))

        ax1.semilogy(eta_s, marker='o', linestyle='solid', fillstyle='none',
                     label=r'$|I[Ax-b=0]|_1$={}'.format(m - zero_num))
        ax1.xaxis.set_major_locator(MultipleLocator(1))
        ax1.set_ylabel(r'$\eta$')
        ax1.grid()
        ax1.legend()

        ax2.semilogy(r_feas, marker='o', linestyle='solid', fillstyle='none',
                     label=r'$|I[Ax-b=0]|_1$={}'.format(m - zero_num))
        ax2.xaxis.set_major_locator(MultipleLocator(1))
        ax2.set_ylabel(r'$\gamma_{feas}$')
        ax2.set_xlabel('迭代次数')
        ax2.grid()
        ax2.legend()

        ax3.semilogy(f0_s, marker='o', linestyle='solid', fillstyle='none',
                     label=r'$|I[Ax-b=0]|_1$={}'.format(m - zero_num))
        ax3.xaxis.set_major_locator(MultipleLocator(1))
        ax3.set_ylabel(r'$f_0(x)$')
        ax3.set_xlabel('迭代次数')
        ax3.grid()
        ax3.legend()

    plt.show()

if __name__ == "__main__":
    plot_convergence_speed(m=200, n=100, mu=10, seed=1)

信息：最终 fp=1.0000000018815178
信息：最终 fp=1.000000001575963
信息：最终 fp=1.0000000045512512
信息：最终 fp=1.0000000017237198
信息：最终 fp=1.0000000007352305
```

## 第 11.7.4 节 示例 图 11.22 NL53

2022年5月23日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/29/2022
# version ='1.0'
```

## 1 演示：通过原对偶内点法求解几何规划的进一步实验

在《凸优化》（2004版）一书中，原对偶内点法被应用于以下凸形式的几何规划问题，

$$\begin{aligned} \text{最小化} \quad f_0(x) &= \log \left( \sum_{k=1}^{K_0} \exp(a_{0,k}^T x + b_{0,k}) \right) \\ \text{约束} \quad f_i(x) &= \log \left( \sum_{k=1}^{K_i} \exp(a_{i,k}^T x + b_{i,k}) \right), i = 1, 2, ..., m \end{aligned}$$

其中 $x \in R^n$。

令

$$\begin{aligned} \beta_{i,k} &= \exp \left( a_{i,k}^T x + b_{i,k} \right) \quad k = 1, ..., K_i \\ r_i &= \sum_{k=1}^{K_i} \beta_{i,k} \quad i = 0, ..., m \end{aligned}$$

则，

$$\begin{aligned} f_i(x) &= \log(r_i) \\ \nabla \beta_{i,k} &= \beta_{i,k} a_{i,k} \\ \nabla^2 \beta_{i,k} &= \beta_{i,k} a_{i,k} a_{i,k}^T \end{aligned} \quad \begin{aligned} \nabla r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} \\ \nabla^2 r_i &= \sum_{k=1}^{K_i} \beta_{i,k} a_{i,k} a_{i,k}^T \\ \nabla f_i(x) &= \frac{1}{r_i} \nabla r_i \\ \nabla^2 f_i(x) &= \frac{-1}{r_i^2} (\nabla r_i)(\nabla r_i)^T + \frac{1}{r_i} \nabla^2 r_i \end{aligned}$$

注意，可以证明：0 是 $\nabla^2 f_i(x)$ 的一个特征值（参见附录）。这一特性可用于检查 Python 实现是否正确。

原对偶搜索方向通过以下公式计算

$$\begin{bmatrix} H_{0,0} & H_{0,1} \\ H_{1,0} & H_{1,1} \end{bmatrix} \begin{bmatrix} \Delta x_{pd} \\ \Delta \lambda_{pd} \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{cent} \end{bmatrix}$$

其中

$$\begin{aligned} H_{0,0} &= \nabla^2 f_0(x) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(x) \\ H_{0,1} &= Df(x)^T \\ H_{1,0} &= -diag(\lambda)Df(x) \\ H_{1,1} &= -diag(f(x)) \\ r_{dual} &= \nabla f_0(x) + Df(x)^T \lambda \\ r_{cent} &= -diag(\lambda)f(x) - (1/t)\mathbf{1} \end{aligned}$$

以及

$$\begin{aligned} f(x) &= \begin{bmatrix} f_1(x) \\ f_2(x) \\ \vdots \\ f_m(x) \end{bmatrix} \\ Df(x) &= \begin{bmatrix} \nabla f_1(x)^T \\ \nabla f_2(x)^T \\ \vdots \\ \nabla f_m(x)^T \end{bmatrix} \end{aligned}$$

生成模型参数 $a, b$（其最优值为1，且起始点的对偶间隙为10）的方法已在前面的演示中描述。

### 1.1 附录

对于任意 $y^T \in R^n$，

$$\begin{aligned} y^T \nabla^2 f_i(x)y &= \frac{-1}{r_i^2}(y^T \nabla r_i)(\nabla r_i)^T y + \frac{1}{r_i} y^T (\nabla^2 r_i)y \\ &= \frac{1}{r_i^2}(r_i y^T (\nabla^2 r_i)y - (y^T \nabla r_i)(\nabla r_i)^T y) \\ &= \frac{1}{r_i^2} \left( \left( \sum_{k=1}^{K_i} \beta_{i,k} \right) \left( \sum_{k=1}^{K_i} \beta_{i,k} [y^T a_{i,k}] [a_{i,k}^T y] \right) - \left( \sum_{k=1}^{K_i} \beta_{i,k} [y^T a_{i,k}] \right)^2 \right) \end{aligned}$$

令 $z_{i,k} = y^T a_{i,k} \in R$，则

$$r_i^2 y^T \nabla^2 f_i(x)y = \left( \sum_{k=1}^{K_i} \beta_{i,k} \right) \left( \sum_{k=1}^{K_i} \beta_{i,k} z_{i,k}^2 \right) - \left( \sum_{k=1}^{K_i} \beta_{i,k} z_{i,k} \right)^2$$

当 $z_{i,k} = 0$（对于 $k = 1, ..., K_i$），即 $y \perp a_{i,k}$；或者当 $z_{i,k} = 1$ 时，上式可以达到零。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
```

$f_0(x) = \log(r_0)$

$f_i(x) = \log(r_i)$

$\nabla f_0(x) = \frac{\nabla r_0}{r_0}$

$\nabla f_i(x) = \frac{\nabla r_i}{r_i}$

$\nabla^2 f_0(x) = \frac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \frac{1}{r_0}\nabla^2 r_0$

$\nabla^2 f_i(x) = \frac{-1}{r_i^2}(\nabla r_i)(\nabla r_i)^T + \frac{1}{r_i}\nabla^2 r_i$

注意，可以证明：0 是 $\nabla^2 f_i(x)$ 的一个特征值（参见附录）。这一特性可用于检查 Python 实现是否正确。

```python
def my_f_0(r, g_r, h_r):
    """
    $f_0(x)=\log (r_0)$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.log(r[0])

def my_f_i(i, r, g_r, h_r):
    """
    $f_i(x)=\log (r_i)$
    :param i:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return np.log(r[i])

def my_f_0_feasible(r, g_r, h_r):
    return True

def my_f_i_feasible(i, r, g_r, h_r):
    return True

def my_gradient_f_0(r, g_r, h_r):
    """
    $\nabla f_0(x)=\dfrac{\nabla r_0}{r_0}$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return g_r[0] / r[0]

def my_gradient_f_i(i, r, g_r, h_r):
    """
    $\nabla f_i(x)=\dfrac{\nabla r_i}{r_i}$
    :param i:
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    return g_r[i] / r[i]

def my_hessian_f_0(r, g_r, h_r):
    """
    $\nabla^2 f_0(x) = \dfrac{-1}{r_0^2}(\nabla r_0)(\nabla r_0)^T + \dfrac{1}{r_0}\nabla^2 r_0$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    hessian = (-1) / (r[0] ** 2) * (g_r[0] @ g_r[0].T) + 1 / r[0] * h_r[0]

    if not np.all(np.linalg.eigvals(hessian) > 0):
        if not np.allclose(np.min(np.linalg.eigvals(hessian)), 0, atol=1e-5):
            raise RuntimeError('the hessian of f0 should be semi positive.')

    return hessian

def my_hessian_f_i(i, r, g_r, h_r):
    """
    $\nabla^2 f_i(x) = \dfrac{-1}{r_i^2}(\nabla r_i)(\nabla r_i)^T + \dfrac{1}{r_i}\nabla^2 r_i$
    :param r:
    :param g_r:
    :param h_r:
    :return:
    """
    hessian = (-1) / (r[i] ** 2) * (g_r[i] @ g_r[i].T) + 1 / r[i] * h_r[i]
    if not np.allclose(np.min(np.linalg.eigvals(hessian)), 0, atol=1e-5):
        raise RuntimeError('the hessian of fi (i={}) should be semi positive with a zero eigen value.'.format(i))
    return hessian
```

关于 $(r, g_r, h_r)$ 的含义，请参考讲义。
对于每个 $x$，$(r, g_r, h_r)$ 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。

```python
def my_get_r_gr_hr(x, a, b, K):
    """
    关于 ($r, g_r, h_r$) 的含义，请参考讲义。
    对于每个 $x$，($r, g_r, h_r$) 会被计算并缓存，以避免在后续计算梯度和海森矩阵时重复计算。
    :param x:
    :param a:
    :param b:
    :param K:
    :return:
    """
    K_max = np.max(K)
    m = len(a) - 1
    n = len(x)
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max))
    for i in range(m + 1):
        for k in range(K[i]):
            beta[i][k] = np.exp(a[i][k].T @ x + b[i][k])

        r[i] = beta[i][0]
        for k in range(1, K[i]):
            r[i] += beta[i][k]

        g_r[i] = beta[i][0] * a[i][0]
        for k in range(1, K[i]):
            g_r[i] += beta[i][k] * a[i][k]

        h_r[i] = beta[i][0] * (a[i][0] @ a[i][0].T)
        for k in range(1, K[i]):
            h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

    return r, g_r, h_r
```

给定 n, m, K, L，生成模型参数 a, b，其最优值为 f_asterisk。
参考讲义中的算法-1。

```python
def get_model_parameters(n, m, K, L, p_asterisk):
    """
    给定 n, m, K, L
    生成模型参数 a, b，其最优值为 f_asterisk。
    参考讲义中的算法-1。
    :param n:
    :param m:
    :param K:
    :param L:
    :param p_asterisk:
    :return:
    """
    num_zero_lambda = m - L
    lambda_ = np.random.rand(m + 1)
    if num_zero_lambda > 0:
        lambda_[1: num_zero_lambda + 1] = 0

    K_max = np.max(K)
    r = np.zeros((m + 1,))
    g_r = np.zeros((m + 1, n, 1))
    h_r = np.zeros((m + 1, n, n))
    beta = np.zeros((m + 1, K_max, 1))

    a = [[]] * (m + 1)
    b = [[]] * (m + 1)

    x_asterisk = np.random.rand(n, 1)
    for i in range(1, m + 1):
        if lambda_[i] != 0:
            r[i] = 1
        else:
            r[i] = np.random.sample()

        eta_i_tmp = np.random.rand(K[i], 1)
        sum_tmp = np.sum(eta_i_tmp)
        beta[i] = r[i] * eta_i_tmp / sum_tmp
        if not np.allclose(np.sum(beta[i]), r[i]):
            raise RuntimeError('sum of beta_i,k should be r[i]')
```

a[i] = [[]] * K[i]
b[i] = [[]] * K[i]

for k in range(K[i]):
    a[i][k] = np.random.rand(n, 1)
    b[i][k] = np.log(beta[i][k]) - (a[i][k].T @ x_asterisk).item()
    g_r[i] += beta[i][k] * a[i][k]

if not np.allclose(np.sum([np.exp(a[i][k].T @ x_asterisk + b[i][k]) for k in range(K[i])]), r[i]):
    raise RuntimeError('exp(a[i][k]x_p + b[i][k))的和应为r[i]。')

theta = np.zeros((n, 1))
for i in range(1, m + 1):
    theta = theta - lambda_[i] / r[i] * g_r[i]

r[0] = np.exp(p_asterisk)
eta_tmp = np.random.rand(K[0], 1)
sum_tmp = np.sum(eta_tmp)
eta = eta_tmp / sum_tmp
beta[0] = r[0] * eta

a[0] = [[]] * K[0]
b[0] = [[]] * K[0]
a[0][0] = theta / eta[0]
for k in range(1, K[0]):
    a[0][k] = np.random.rand(n, 1)
    b[0][k] = np.log(beta[0][k]) - (a[0][k].T @ x_asterisk).item()
    a[0][0] -= (eta[k] * a[0][k]) / eta[0]

b[0][0] = np.log(beta[0][0]) - (a[0][0].T @ x_asterisk).item()

g_r[0] = np.zeros((n, 1))
for k in range(K[0]):
    g_r[0] += beta[0][k] * a[0][k]

for i in range(m + 1):
    h_r[i] = np.zeros((n, n))
    for k in range(K[i]):
        h_r[i] += beta[i][k] * (a[i][k] @ a[i][k].T)

if not np.allclose(np.log(np.sum([np.exp(a[0][k].T @ x_asterisk + b[0][k]) for k in range(K[0])])), p_asterisk):
    raise RuntimeError('最优值应为p^asterisk={}'.format(p_asterisk))

for i in range(m + 1):
    sum_tmp = np.zeros((n, 1))
    for k in range(K[i]):
        sum_tmp += beta[i][k] * a[i][k]
    if not np.allclose(sum_tmp, g_r[i]):
        raise RuntimeError(r'计算$\nabla$ $\gamma$时出错')

if i != 0:
    if not np.allclose(lambda_[i] * np.log(r[i]), 0):
        raise RuntimeError(r'最优条件$\lambda_i \log(r_i) = 0$未满足。')

grad = 1 / r[0] * g_r[0]
for i in range(1, m + 1):
    grad += lambda_[i] / r[i] * g_r[i]

if not np.allclose(grad, np.zeros((n, 1))):
    raise RuntimeError(r'最优条件$\dfrac{\nabla r_0}{r_0} + \displaystyle{\sum_{i=1}^m \lambda_i \dfrac{\nabla r_i}{r_i}} = 0$未满足。')

return a, b, beta, r, g_r, h_r, x_asterisk

x=0始终是一个严格可行点

[6]: def get_feasible_start_at_zeros(xp):
    """
    x=0始终是一个严格可行点
    :param xp:
    :return:
    """
    return np.zeros(xp.shape)

给定x_asterisk, f_asterisk，寻找一个对偶间隙等于delta的起始点

参考讲义中的算法-1

[7]: def get_feasible_start_with_duality_gap(a, b, K, x_asterisk, f_asterisk, delta):
    """
    给定x_asterisk, f_asterisk，寻找一个对偶间隙等于delta的起始点
    参考讲义中的算法-1
    :param a:
    :param b:
    :param K:
    :param x_asterisk:
    :param f_asterisk:
    :param delta:
    :return:
    """
    zeros = get_feasible_start_at_zeros(x_asterisk)
    r_zeros, gr_zeros, hr_zeros = my_get_r_gr_hr(zeros, a, b, K)
    f = my_f_0(r_zeros, gr_zeros, hr_zeros)
    x_low = x_asterisk
    x_high = zeros
    x = -x_asterisk
    while f < (f_asterisk + delta):
        x_low = x_high
        x = 2 * x
        x_high = x
        r, gr, hr = my_get_r_gr_hr(x, a, b, K)
        f = my_f_0(r, gr, hr)

    x_mid = (x_low + x_high) / 2
    r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
    f_mid = my_f_0(r, gr, hr)
    while not np.allclose(f_mid, (f_asterisk + delta), atol=1e-3):
        if f_mid > f_asterisk + delta:
            x_high = x_mid
        else:
            x_low = x_mid

        x_mid = (x_low + x_high) / 2
        r, gr, hr = my_get_r_gr_hr(x_mid, a, b, K)
        f_mid = my_f_0(r, gr, hr)
        #print('fmid={}'.format(f_mid))
    return x_mid

通过直接矩阵求逆求解原始-对偶搜索方向

[8]: def my_primal_dual_search_direction(x, lambda_, t, a, b, K):
    """
    通过直接矩阵求逆求解原始-对偶搜索方向
    :param x:
    :param lambda_:
    :param t:
    :param a:
    :param b:
    :param K:
    :return:
    """
    m = len(a) - 1
    n = len(x)
    r, g_r, h_r = my_get_r_gr_hr(x, a, b, K)
    H_00 = my_hessian_f_0(r, g_r, h_r)
    for i in range(m):
        H_00 += lambda_[i] * my_hessian_f_i(i+1, r, g_r, h_r)

    Df = np.zeros((m, n))
    for i in range(m):
        Df[i] = my_gradient_f_i(i+1, r, g_r, h_r).T
    H_01 = Df.T

    H_10 = -np.diag(np.squeeze(lambda_)) @ Df

    fx = np.zeros((m, 1))
    for i in range(m):
        fx[i] = my_f_i(i+1, r, g_r, h_r)

    H_11 = -np.diag(np.squeeze(fx))

    H = np.block([[H_00, H_01], [H_10, H_11]])

    r_dual = my_gradient_f_0(r, g_r, h_r) + Df.T @ lambda_
    r_cent = -np.diag(np.squeeze(lambda_)) @ fx - 1 / t * np.zeros((m, 1))

    r = np.block([[r_dual], [r_cent]])

    cond = np.linalg.cond(H)
    if cond < 1e30:
        delta_y_pd = np.linalg.inv(H) @ (-r)
        delta_x_pd = delta_y_pd[0:n]
        delta_lambda_pd = delta_y_pd[n:]
        return delta_x_pd, delta_lambda_pd
    else:
        raise RuntimeError('H不可逆。')

标准回溯线搜索方法

参考教材第11.7.3节

[9]: def backtracking_line_search(x, lambda_, delta_x_pd, delta_lambda_pd, alpha, beta, t, args):
    """
    标准回溯线搜索方法
    参考教材第11.7.3节
    :param x:
    :param lambda_:
    :param delta_x_pd:
    :param delta_lambda_pd:
    :param alpha:
    :param beta:
    :param t:
    :param args:
    :return:
    """
    a, b, K = args
    m = len(a) - 1
    n = len(x)

    tmp = [-lambda_[i][0] / delta_lambda_pd[i][0] if delta_lambda_pd[i][0] < 0 else 1 for i in range(m)]
    s_max = min(1, np.min(tmp))
    s = 0.99 * s_max
    while True:
        x_next = x + s * delta_x_pd
        r_next, g_r_next, h_r_next = my_get_r_gr_hr(x_next, a, b, K)

        feasible = True
        for i in range(m):
            if my_f_i(i+1, r_next, g_r_next, h_r_next) >= 0:
                feasible = False
                break

        if feasible:
            break
        else:
            s = beta * s

    r, g_r, h_r = my_get_r_gr_hr(x, a, b, K)
    Df = np.zeros((m, n))
    for i in range(m):
        Df[i] = my_gradient_f_i(i+1, r, g_r, h_r).T

    fx = np.zeros((m, 1))
    for i in range(m):
        fx[i] = my_f_i(i+1, r, g_r, h_r)

    r_dual = my_gradient_f_0(r, g_r, h_r) + Df.T @ lambda_
    r_cent = -np.diag(np.squeeze(lambda_)) @ fx - 1 / t * np.zeros((m, 1))
    r_current = np.block([[r_dual], [r_cent]])
    r_current_norm = np.linalg.norm(r_current)

    while True:
        x_next = x + s * delta_x_pd
        lambda_next = lambda_ + s * delta_lambda_pd
        r_next, g_r_next, h_r_next = my_get_r_gr_hr(x_next, a, b, K)
        Df_next = np.zeros((m, n))
        for i in range(m):
            Df_next[i] = my_gradient_f_i(i + 1, r_next, g_r_next, h_r_next).T

        fx_next = np.zeros((m, 1))
        for i in range(m):
            fx_next[i] = my_f_i(i + 1, r_next, g_r_next, h_r_next)

        r_dual_next = my_gradient_f_0(r_next, g_r_next, h_r_next) + Df_next.T @ lambda_next
        r_cent_next = -np.diag(np.squeeze(lambda_next)) @ fx_next - 1 / t * np.zeros((m, 1))
        r_next = np.block([[r_dual_next], [r_cent_next]])
        r_next_norm = np.linalg.norm(r_next)

        if r_next_norm <= (1 - alpha * s) * r_current_norm:
            break
        else:
            s = beta * s

    return s

绘制$\hat{\eta}$和$r_{feas}$收敛过程的图表

[10]: def plot_convergence_speed(m, n, seed, mu, num_zero_lambda, max_iteration=100):
    """
    绘制$\hat{\eta}$和$r_{feas}$收敛过程的图表
    :param m:
    :param n:
    :param seed:
    :param mu:
    :param num_zero_lambda:
    :param max_iteration:
    :return:
    """
    plt.figure(figsize=(12, 8))
    ax1 = plt.subplot(4, 1, 1)
    ax2 = plt.subplot(4, 1, 2)
    ax3 = plt.subplot(4, 1, 3)
    ax4 = plt.subplot(4, 1, 4)

    np.random.seed(seed)
    K = [n] * (m + 1)
    p_asterisk = 0

    for z_i, zero_num in enumerate(num_zero_lambda):
        print('信息：当lambda中零的个数为{}时运行模拟'.format(zero_num))
        a, b, beta, r, g_r, h_r, x_asterisk = get_model_parameters(n=n, m=m, K=K, L=m-zero_num, p_asterisk=p_asterisk)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-4
        epsilon_feas = 1e-4

        duality_gap = 10
        x0 = get_feasible_start_with_duality_gap(a, b, K, x_asterisk, p_asterisk, duality_gap)

        # 初始化 $\lambda_0 \succ 0, f_i(x)<0, \mu>1$
        r_init, g_r_init, h_r_init = my_get_r_gr_hr(x0, a, b, K)
        Df_init = np.zeros((m, n))
        for i in range(m):
            Df_init[i] = my_gradient_f_i(i+1, r_init, g_r_init, h_r_init).T

        fx_init = np.zeros((m, 1))
        for i in range(m):
            fx_init[i] = my_f_i(i+1, r_init, g_r_init, h_r_init)

        lambda_0 = -1 / (fx_init)
        eta_0 = -(lambda_0.T @ (fx_init)).item()

        # 记录统计数据

        eta_s = [eta_0]
        r_pri = 0
        r_dual = my_gradient_f_0(r_init, g_r_init, h_r_init) + Df_init.T @ lambda_0
        r_dual_norm = np.linalg.norm(r_dual)
        r_feas = [np.sqrt(r_pri ** 2 + r_dual_norm ** 2)]
        f0_es = [my_f_0(r_init, g_r_init, h_r_init)]
        steps = []

        eta = eta_0
        x = x0
        lambda_ = lambda_0

        args = (a, b, K)
        iteration = 0
        success = False
        while True:
            t = mu * m / eta

## 第11.7.4节_示例_图11.23_NL54

2022年5月23日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/29/2022
# version ='1.0'
```

## 1 演示：使用原始-对偶内点法求解一族线性规划问题的进一步实验

在《凸优化》（2004版）一书中，原始-对偶内点法被应用于求解以下具有不同维度的一族线性规划问题：

$$\begin{aligned}
\text{最小化} \quad & c^T x \\
\text{约束条件} \quad & Ax = b, \quad x \succeq 0
\end{aligned}$$
(1)

其中 $x \in R^n, A \in R^{m \times n}$

生成问题参数 $A, b, c$ 的过程已在另一个演示中描述。本演示旨在实现原始-对偶内点法来求解上述一族线性规划问题。

令
$$\begin{aligned}
f_0(x) &= c^T x \\
f(x) &= -x \\
Df(x) &= -I_n
\end{aligned}$$

原始-对偶搜索方向 $\Delta y = (\Delta x, \Delta \lambda, \Delta \nu)$ 定义为以下方程的解：

$$\begin{bmatrix}
\nabla^2 f_0(x) + \sum_{i=1}^m \lambda_i \nabla^2 f_i(x) & Df(x)^T & A^T \\
-diag(\lambda) Df(x) & -diag(f(x)) & 0 \\
A & 0 & 0
\end{bmatrix}
\begin{bmatrix}
\Delta x \\
\Delta \lambda \\
\Delta \nu
\end{bmatrix}
=
-
\begin{bmatrix}
r_{dual} \\
r_{cent} \\
r_{pri}
\end{bmatrix}$$

即

$$\begin{bmatrix} 0_{n \times n} & -I_n & A^T \\ diag(\lambda) & diag(x) & 0 \\ A & 0 & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta \lambda \\ \Delta \nu \end{bmatrix} = - \begin{bmatrix} r_{dual} \\ r_{cent} \\ r_{pri} \end{bmatrix}$$

且

$$\begin{aligned} r_{dual} &= \nabla f_0(x) + Df(x)^T \lambda + A^T \nu = c - \lambda + A^T \nu \\ r_{cent} &= -diag(f(x))f(x) - (1/t)\mathbf{1} = diag(\lambda)x - (1/t)\mathbf{1} \\ r_{pri} &= Ax - b \end{aligned}$$

本演示中使用以下参数：

$$\begin{aligned} m &= round(10^{1:0.1:3}) \\ n &= 2 * m \\ l &= n - m \\ \alpha &= 0.01 \\ \beta &= 0.5 \\ \epsilon &= 1e-8 \\ \epsilon_{feas} &= 1e-8 \\ \mu &= 10 \end{aligned}$$

```python
from scipy.special import exp10
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
from scipy.linalg import null_space
```

$$f_0(x) = c^T x$$

$$\nabla f_0(x) = c$$

$$\nabla^2 f_0(x) = 0$$

```python
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True
```

```python
def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

一种改进的生成参数 $(A,b,c)$ 和初始起点 $x_0$ 的方法，该方法能产生唯一最优解，并且可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$ 是有界的。

```python
def get_A_b_c(m, n, l):
    """
    一种改进的生成参数 $(A, b, c)$ 和初始起点 $x_0$ 的方法，
    该方法能产生唯一最优解，并且可行集 $\{x|Ax=b,x\succeq 0,rank(A)=m\}$ 是有界的。
    :param m:
    :param n:
    :param l:
    :return:
    """
    if n != 2 * m:
        raise RuntimeError('currently only support n = 2m scenarios')

    x_asterisk = np.random.uniform(low=0, high=1, size=(n, 1))
    x_asterisk[0:l] = 0
    lambda_ = np.random.uniform(low=0, high=1, size=(n, 1))
    lambda_[l:] = 0
```

```python
B = np.zeros((n, n - l))
E = np.zeros((n, n - l))
for li in range(n - l):
    xe = x_asterisk.copy()
    xe[0:l] = np.random.uniform(low=0, high=1, size=(l, 1))
    xe[l + li] = 0.5 * x_asterisk[l + li]  # $x_{e,i}$
    dx = xe - x_asterisk  # $d_i=x_{e,i}-x^*$
    B[:, li] = np.squeeze(dx)
    E[:, li] = np.squeeze(xe)

x0 = np.reshape(np.average(E, axis=1), (-1, 1))  # $x_0=\dfrac{1}{n-l}\displaystyle\sum_{i=1}^{n-l}(x_{e,i})$

Ns_B = null_space(B.T)
A = Ns_B[:, 0:m].T  # only the first m is selected if n=2m

b1 = A @ x0
b2 = A @ x_asterisk
if not np.allclose(b1, b2):
    raise RuntimeError('x0, xp should both satisfy Ax = b')
b = b1

nu = np.random.normal(loc=0, scale=1, size=(m, 1))
c = lambda_ - A.T @ nu

return A, b, c, x_asterisk, x0, nu
```

通过直接矩阵求逆求解原始-对偶搜索方向

详情请参阅FlexibleLecture笔记

```python
def my_primal_dual_search_direction(x, lambda_, nu, t, A, b, c):
    """
    通过直接矩阵求逆求解原始-对偶搜索方向
    详情请参阅FlexibleLecture笔记
    :param x:
    :param lambda_:
    :param nu:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    m, n = A.shape
    H_00 = np.zeros((n, n))
    H_01 = -np.eye(n)
    H_02 = A.T
```

```python
H_10 = np.diag(np.squeeze(lambda_))
H_11 = np.diag(np.squeeze(x))
H_12 = np.zeros((n, m))

H_20 = A
H_21 = np.zeros((m, n))
H_22 = np.zeros((m, m))

H = np.block([[H_00, H_01, H_02], [H_10, H_11, H_12], [H_20, H_21, H_22]])

r_pri = A @ x - b
r_dual = c - lambda_ + A.T @ nu
r_cent = np.diag(np.squeeze(lambda_)) @ x - 1 / t * np.ones((n, 1))

r = np.block([[r_dual], [r_cent], [r_pri]])

cond = np.linalg.cond(H)
if cond < 1e30:
    delta_y_pd = np.linalg.inv(H) @ (-r)
    delta_x_pd = delta_y_pd[0:n]
    delta_lambda_pd = delta_y_pd[n:2 * n]
    delta_nu_pd = delta_y_pd[2 * n:]
    return delta_x_pd, delta_lambda_pd, delta_nu_pd
else:
    raise RuntimeError('H is not invertible.')
```

标准回溯线搜索方法

详情请参阅教科书第11.7.3节

```python
def backtracking_line_search(x, lambda_, nu, delta_x_pd, delta_lambda_pd,
    delta_nu_pd, alpha, beta, t, args):
    """
    标准回溯线搜索方法
    详情请参阅教科书第11.7.3节
    :param x:
    :param lambda_:
    :param nu:
    :param delta_x_pd:
    :param delta_lambda_pd:
    :param delta_nu_pd:
    :param alpha:
    :param beta:
    :param t:
    :param args:
    :return:
    """
```

```python
delta_x_pd, delta_lambda_pd, delta_nu_pd = my_primal_dual_search_direction(x, lambda_, nu, t, A, b, c)
s = backtracking_line_search(x, lambda_, nu, delta_x_pd, delta_lambda_pd, delta_nu_pd, alpha, beta, t, args)
x = x + s * delta_x_pd
lambda_ = lambda_ + s * delta_lambda_pd
nu = nu + s * delta_nu_pd

# 记录统计信息
steps.append(s)
r, g_r, h_r = my_get_r_gr_hr(x, a, b, K)
Df = np.zeros((m, n))
for i in range(m):
    Df[i] = my_gradient_f_i(i + 1, r, g_r, h_r).T
fx = np.zeros((m, 1))
for i in range(m):
    fx[i] = my_f_i(i + 1, r, g_r, h_r)
eta = -(lambda_.T @ (fx)).item()
eta_s.append(eta)
r_dual = my_gradient_f_0(r, g_r, h_r) + Df.T @ lambda_
r_dual_norm = np.linalg.norm(r_dual)
r_feas.append(np.sqrt(r_pri ** 2 + r_dual_norm ** 2))
f0_es.append(my_f_0(r, g_r, h_r))

# print('Info: iteration={}, |r_dual|={}, eta={}, s={}'.format(iteration, r_dual_norm, eta, s))
iteration += 1
if r_dual_norm < epsilon_feas and eta < epsilon:
    success = True
    break
if iteration > max_iteration:
    break

if success:
    r, g_r, h_r = my_get_r_gr_hr(x, a, b, K)
    print('Info: final fp={}'.format(my_f_0(r, g_r, h_r)))

ax1.semilogy(eta_s, marker='o', linestyle='solid', fillstyle='none', label=r'$|I[Ax-b=0]|_1$={}'.format(m-zero_num))
ax1.xaxis.set_major_locator(MultipleLocator(5))
ax1.set_ylabel(r'$\eta$')
ax1.legend()

ax2.semilogy(r_feas, marker='o', linestyle='solid', fillstyle='none', label=r'$|I[Ax-b=0]|_1$={}'.format(m-zero_num))
ax2.xaxis.set_major_locator(MultipleLocator(5))
ax2.set_ylabel(r'$\gamma_{feas}$')
ax2.set_xlabel('迭代次数')

ax2.legend()

ax3.semilogy(f0_es, marker='o', linestyle='solid', fillstyle='none',
            label=r'$|I[Ax-b=0]|_1$={}'.format(m-zero_num))
ax3.xaxis.set_major_locator(MultipleLocator(5))
ax3.set_ylabel(r'$f_0(x)$')
ax3.set_xlabel('迭代次数')
ax3.legend()

ax4.plot(steps, marker='o', linestyle='solid', fillstyle='none',
         label=r'$|I[Ax-b=0]|_1$={}'.format(m-zero_num))
ax4.xaxis.set_major_locator(MultipleLocator(5))
ax4.set_ylabel(r'$步长$')
ax4.set_xlabel('迭代次数')
ax4.legend()

ax1.grid()
ax2.grid()
ax3.grid()
ax4.grid()
plt.show()
```

```python
if __name__ == "__main__":
    plot_convergence_speed(m=10, n=5, seed=1, mu=10,
                           num_zero_lambda=[0, 2, 5, 9])
```

信息：正在运行lambda中零值数量为0的模拟
信息：最终fp=2.2923435081137903e-05
信息：正在运行lambda中零值数量为2的模拟
信息：最终fp=2.590047589604466e-07
信息：正在运行lambda中零值数量为5的模拟
信息：最终fp=5.8693997120545646e-05
信息：正在运行lambda中零值数量为9的模拟
信息：最终fp=1.267026380579696e-05

![](img/b015cc96619af130165835e8cb024601_579_0.png)

![](img/b015cc96619af130165835e8cb024601_579_1.png)

![](img/b015cc96619af130165835e8cb024601_579_2.png)

![](img/b015cc96619af130165835e8cb024601_579_3.png)

## 第 11.8.1 节 NL55

2022年5月23日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/29/2022
# version ='1.0'
```

## 1 演示：使用障碍法求解一族线性规划问题的进一步实验

在《凸优化》（2004版）一书中，障碍法被用于求解标准形式的线性规划问题

最小化 $c^T x$
约束条件 $Ax = b \quad x \succeq 0$

其中 $A \in R^{m \times n}$。其对应的中心化问题为

最小化 $tc^T x - \sum_{i=1}^n \log x_i$
约束条件 $Ax = b$

构造参数 $A, b, c$ 的方法已在另一篇文章中描述。
如第 11.8.1 节所述，可以使用块消元法来求解由下式给出的牛顿方程

$\begin{bmatrix} diag(x)^{-2} & A^T \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x_{nt} \\ \nu_{nt} \end{bmatrix} = \begin{bmatrix} -tc + diag(x)^{-1} \mathbf{1} \\ 0 \end{bmatrix}$

在块消元法中，首先求解 $\nu_{nt}$，然后通过以下步骤求解 $\Delta x_{nt}$，

$Adiag(x)^2 A^T \nu_{nt} = -tAdiag(x)^2 c + b$
$\Delta x_{nt} = -tdiag(x)^2 c + x - diag(x)^2 A^T \nu_{nt}$

其中，以下方程可以使用 `scipy.linalg.cho_factor` 和 `scipy.linalg.cho_solve` 通过 Cholesky 分解来求解。

然而，在实验中也发现，当使用块消元法先求得 $\nu_{nt}$ 再求得 $\Delta x_{nt}$ 时，$A\Delta x_{nt} = 0$ 中的数值误差可能会变得很大，这可能导致障碍法中的中心化步骤不收敛。这里的一个技巧是，当块消元算法后 $A\Delta x_{nt} > 0$ 时，则通过直接求逆重新计算 $x_{nt}$。然而，这个技巧并不能完全解决问题，因为即使使用直接矩阵求逆，数值损失仍可能导致 $A\Delta x_{nt} > 0$。在这种情况下，由于其更好的数值鲁棒性，更推荐使用原始-对偶内点法。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import null_space
from scipy.linalg import cho_factor, cho_solve
import time
```

$f_0(x) = c^T x$

$\nabla f_0(x) = c$

$\nabla^2 f_0(x) = 0$

```python
def my_f_0(x, t, A, b, c):
    """
    $f_0(x)=c^Tx$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return (c.T @ x).item()

def my_f_0_feasible(x, t, A, b, c):
    return True

def my_gradient_f_0(x, t, A, b, c):
    """
    $\nabla f_0(x)=c$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return c

def my_hessian_f_0(x, t, A, b, c):
    """
    $\nabla^2 f_0(x)=0$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.zeros((len(x), len(x)))
```

$\phi(x) = -1 \sum \log x_i$

$\nabla \phi(x) = \frac{-1}{x}$

$\nabla^2 \phi(x) = \frac{1}{x^2}$

```python
def my_phi(x, t, A, b, c):
    """
    $\phi(x)=-1\sum \log x_i$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 * np.sum(np.log(x))

def my_phi_feasible(x, t, A, b, c):
    return np.all(x > 0)

def my_gradient_phi(x, t, A, b, c):
    """
    $\nabla \phi(x)=\dfrac{-1}{x}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return -1 / x

def my_hessian_phi(x, t, A, b, c):
    """
    $\nabla^2 \phi(x)=\dfrac{1}{x^2}$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return np.diag(np.squeeze(1 / (x ** 2)))
```

$f(x) = tf_0(x) + \phi(x)$

$\nabla f(x) = t\nabla f_0(x) + \nabla \phi(x)$

$\nabla^2 f(x) = t\nabla^2 f_0(x) + \nabla^2 \phi(x)$

```python
def my_f(x, t, A, b, c):
    """
    $f(x)=tf_0(x)+\phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_f_0(x, t, A, b, c) + my_phi(x, t, A, b, c)

def my_f_feasible(x, t, A, b, c):
    return my_f_0_feasible(x, t, A, b, c) and my_phi_feasible(x, t, A, b, c)

def my_gradient_f(x, t, A, b, c):
    """
    $\nabla f(x)=t\nabla f_0(x)+\nabla \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)

def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)
```

```python
def backtracking_line_search(x, lambda_, nu, delta_x_pd, delta_lambda_pd, delta_nu_pd, alpha, beta, t, args):
    A, b, c = args
    m, n = A.shape

    tmp = [-lambda_[i][0] / delta_lambda_pd[i][0] if delta_lambda_pd[i][0] < 0 else 1 for i in range(n)]
    s_max = min(1, np.min(tmp))
    s = 0.99 * s_max
    while True:
        x_next = x + s * delta_x_pd
        feasible = np.all(x_next > 0)
        if feasible:
            break
        else:
            s = beta * s

    r_pri = A @ x - b
    r_dual = c - lambda_ + A.T @ nu
    r_cent = np.diag(np.squeeze(lambda_)) @ x - 1 / t * np.ones((n, 1))
    r = np.block([[r_dual], [r_cent], [r_pri]])
    r_norm = np.linalg.norm(r)

    while True:
        x_next = x + s * delta_x_pd
        lambda_next = lambda_ + s * delta_lambda_pd
        nu_next = nu + s * delta_nu_pd

        r_pri_next = A @ x_next - b
        r_dual_next = c - lambda_next + A.T @ nu_next
        r_cent_next = np.diag(np.squeeze(lambda_next)) @ x_next - 1 / t * np.ones((n, 1))
        r_next = np.block([[r_dual_next], [r_cent_next], [r_pri_next]])
        r_next_norm = np.linalg.norm(r_next)

        if r_next_norm <= (1 - alpha * s) * r_norm:
            break
        else:
            s = beta * s

    return s
```

```python
def plot_converge_speed_vs_mu(m_s, n_dial, mu, max_iteration=100):
    """
    收敛速度（以牛顿迭代次数的平均值衡量）与不同维度（$n = 2m$）的关系
    :return:
    """
    n_seeds = n_dial
    n_iterations = np.zeros((len(m_s), n_seeds))
    for m_i, m in enumerate(m_s):
        n = 2 * m
        if m > n:
            raise RuntimeError('it requires m > n')

        l = n - m
        for seed in range(n_seeds):
            np.random.seed(seed)
            #print('Info: running simulation for m={}, seed={}'.format(m, seed))
            A, b, c, x_asterisk, _, nu = get_A_b_c(m, n, l)

            alpha = 0.01
            beta = 0.5
            epsilon = 1e-8
            epsilon_feas = 1e-8

            x0 = np.ones((n, 1))  # re-initialization as 1
            lambda_0 = -1 / (-x0)
            nu0 = np.zeros((m, 1))
            eta_0 = -(lambda_0.T @ (-x0)).item()
            p_asterisk = (c.T @ x_asterisk).item()

            eta = eta_0
            x = x0
            lambda_ = lambda_0
            nu = nu0

            args = (A, b, c)
            iteration = 0
            success = False
            while True:
                t = mu * m / eta
                delta_x_pd, delta_lambda_pd, delta_nu_pd = my_primal_dual_search_direction(x, lambda_, nu, t, A, b, c)
                s = backtracking_line_search(x, lambda_, nu, delta_x_pd, delta_lambda_pd, delta_nu_pd, alpha, beta, t, args)
                x = x + s * delta_x_pd
                lambda_ = lambda_ + s * delta_lambda_pd
                nu = nu + s * delta_nu_pd

                eta = -(lambda_.T @ (-x)).item()
                r_pri_next = A @ x - b
                r_dual_next = c - lambda_ + A.T @ nu
                r_feas = np.block([[r_dual_next], [r_pri_next]])
                r_feas_norm = np.linalg.norm(r_feas)

                # print('Info: iteration={}, |r_feas|={}, eta={}, s={}'.format(iteration, r_feas_norm, eta, s))
                iteration += 1
                if r_feas_norm < epsilon_feas and eta < epsilon:
                    success = True
                    break
                if iteration > max_iteration:
                    break

            n_iterations[m_i][seed] = iteration
            #if success:
            #    print('Info: fp={}, {}'.format(p_asterisk, (c.T @ x).item()))

    avg_num_iter = np.average(n_iterations, axis=1)
    std_num_iter = np.std(n_iterations, axis=1)

    plt.figure(figsize=(12, 5))
    ax = plt.subplot(1, 1, 1)
    plt.errorbar(m_s, avg_num_iter, yerr=std_num_iter)
    ax.set_xscale('log')
    ax.set_xlabel(r'm')
    ax.set_ylabel(r'total iterations')
    ax.yaxis.set_major_locator(MultipleLocator(1))
    ax.grid()
    plt.show()
```

```python
if __name__ == "__main__":
    plot_converge_speed_vs_mu(m_s=[int(x) for x in exp10(np.linspace(start=1, stop=2, endpoint=True, num=10))], n_dial=3, mu=10)
```

![](img/b015cc96619af130165835e8cb024601_587_0.png)

```python
:return:
"""
返回 t * my_gradient_f_0(x, t, A, b, c) + my_gradient_phi(x, t, A, b, c)


def my_hessian_f(x, t, A, b, c):
    """
    $\nabla^2 f(x)=t\nabla^2 f_0(x)+\nabla^2 \phi(x)$
    :param x:
    :param t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    return t * my_hessian_f_0(x, t, A, b, c) + my_hessian_phi(x, t, A, b, c)
```

使用 Cholesky 分解计算牛顿步长：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

注意：这里的一个技巧是，当分块消元算法后 $A\Delta x_{nt} > 0$ 时，将通过直接求逆重新计算 $x_{nt}$。然而，这个技巧并不能完全解决问题，因为即使使用直接矩阵求逆，数值损失仍可能导致 $A\Delta x_{nt} > 0$。在这种情况下，由于其更好的数值鲁棒性，更推荐使用原始-对偶内点法。

```python
[18]: def my_newton_step_decrement_cholesky(x, args):
    """
    使用 Cholesky 分解计算牛顿步长：$\Delta x_{nt}=-\nabla^2f(x)^{-1}\nabla f(x)$
    注意：这里的一个技巧是，当分块消元算法后 $A\Delta x_{nt}>0$ 时，将通过直接求逆重新计算 $x_{nt}$。
    然而，这个技巧并不能完全解决问题，因为即使使用直接矩阵求逆，数值损失仍可能导致 $A\Delta x_{nt}>0$。
    在这种情况下，由于其更好的数值鲁棒性，更推荐使用原始-对偶内点法。
    :param x:
    :param args:
    :return:
    """
    (t, A, b, c) = args

    H = A @ np.diag(np.squeeze(x) ** 2) @ A.T
    g = -t * (A @ np.diag(np.squeeze(x) ** 2) @ c) + b

    cholesky_c, cholesky_low = cho_factor(H)
```

```python
nu_nt = np.reshape(cho_solve((cholesky_c, cholesky_low), np.squeeze(g)), (-1, 1))

x_nt = -t * (np.diag(np.squeeze(x) ** 2) @ c) + x - np.diag(np.squeeze(x) ** 2) @ A.T @ nu_nt

gradient = my_gradient_f(x, *args)
hessian = my_hessian_f(x, *args)
decrement_1 = -1 * gradient.T @ x_nt
decrement_2 = x_nt.T @ hessian @ x_nt
# 用于调试目的
# Axnt = np.allclose(A @ x_nt, 0)
# Axb = np.allclose(A @ x, b)
# if Axnt:
# print('DBG: t={}, A x_nt == 0'.format(t))
# else:
# print('DBG: t={}, A x_nt != 0'.format(t))
# if Axb:
# print('DBG: t={}, A x = b'.format(t))
# else:
# print('DBG: t={}, A x != b'.format(t))
# if not np.allclose(decrement_1, decrement_2):
# print('Warning: Quantization error detected in the two ways in calculating the decrement')
# if decrement_1 < 0:
# print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

if decrement_1 < 0:
    # print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction, '
    #       'fall back to direct inversion.')
    return my_newton_step_decrement_direct_inverse(x, args)

decrement = decrement_2
return x_nt, decrement.item()
```

使用直接矩阵求逆计算牛顿步长：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```python
[19]: def my_newton_step_decrement_direct_inverse(x, args):
        """
        使用直接矩阵求逆计算牛顿步长：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
        :param args:
        :return:
        """
        (t, A, b, c) = args
```

```python
(m, n) = A.shape
gradient = my_gradient_f(x, *args)
hessian = my_hessian_f(x, *args)
KKT = np.block([[hessian, A.T], [A, np.zeros((m, m))]])
residual = np.block([[gradient], [np.zeros((m, 1))]])
cond = np.linalg.cond(KKT)
# 在这类线性规划问题中，将条件数放宽至最大 1e30
# 参见 FlexibleLecture 笔记
if cond < 1e30:
    x_nt_w = np.linalg.inv(KKT) @ (-1 * residual)
    x_nt = x_nt_w[0: n]
    decrement = x_nt.T @ hessian @ x_nt
    # decrement_1 = -1 * gradient.T @ x_nt
    # if decrement_1 < 0:
    #     print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')
    return x_nt, decrement.item()
else:
    raise RuntimeError('the KKT system is not invisible')
```

回溯线搜索实现，参见教材中的算法 9.2

```python
[20]: def backtracking_line_search(f, df, x, delta_x, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param delta_x:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, *args)) \
            or f(x + delta_x * s, *args) > f(x, *args) + alpha * s * ((df(x, *args).T @ delta_x).item()):
        s = beta * s
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 从 x0 开始计算 $x^*(t)$，使用回溯线搜索方法中的参数 $\alpha, \beta$。

```python
[21]: def centering_step(x0, epsilon, alpha, beta, barrier_t, A, b, c, cholesky=True, max_newton_iteration=100):
    """
    中心化步骤，通过最小化 $tf_0+\phi$ 从 x0 开始计算 $x^*(t)$，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param cholesky:
    :param max_newton_iteration:
    :param x0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param barrier_t:
    :param A:
    :param b:
    :param c:
    :return:
    """
    x = x0
    args = (barrier_t, A, b, c)
    if cholesky:
        x_nt, decrement = my_newton_step_decrement_cholesky(x, args)
    else:
        x_nt, decrement = my_newton_step_decrement_direct_inverse(x, args)

    iteration = 1  # 已执行一次牛顿迭代
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, x_nt, alpha, beta, args)
        # print(r'Info: iteration={}, decrement={}, t={}'.format(iteration, decrement, t))
        x = x + t * x_nt
        if cholesky:
            x_nt, decrement = my_newton_step_decrement_cholesky(x, args)
        else:
            x_nt, decrement = my_newton_step_decrement_direct_inverse(x, args)

        iteration = iteration + 1
        if iteration > max_newton_iteration:
            #print('Error: Newton method not converged!')
            break

    # print(r'Info: iteration={}, decrement={}'.format(iteration, decrement))
    n_iter = iteration
    xt = x
    return xt, n_iter, None, None, None
```

一种改进的方法，用于生成具有唯一最优解和有界可行集 $\{x|Ax = b, x \succeq 0, rank(A) = m\}$ 的参数 $(A, b, c)$ 和初始起点 $x_0$。

```python
[22]: def get_A_b_c(m, n, l):
    """
    一种改进的方法，用于生成具有唯一最优解和有界可行集 $\{x|Ax=b,x\succeq 0,rank(A)=m\}$ 的参数 $(A, b, c)$ 和初始起点 $x_0$。
    :param m:
    :param n:
    :param l:
    :return:
    """
    if n != 2 * m:
        raise RuntimeError('currently only support n = 2m scenarios')

    x_asterisk = np.random.uniform(low=0, high=1, size=(n, 1))
    x_asterisk[0:l] = 0
    lambda_ = np.random.uniform(low=0, high=1, size=(n, 1))
    lambda_[l:] = 0

    B = np.zeros((n, n - l))
    E = np.zeros((n, n - l))
    for li in range(n - l):
        xe = x_asterisk.copy()
        xe[0:l] = np.random.uniform(low=0, high=1, size=(l, 1))
        xe[l + li] = 0.5 * x_asterisk[l + li]  # $x_{e,i}$
        dx = xe - x_asterisk  # $d_i=x_{e,i}-x^*$
        B[:, li] = np.squeeze(dx)
        E[:, li] = np.squeeze(xe)

    x0 = np.reshape(np.average(E, axis=1), (-1, 1))  # $x_0=\dfrac{1}{n-l}\displaystyle{\sum_{i=1}^{n-l}}(x_{e,i})$

    Ns_B = null_space(B.T)
    A = Ns_B[:, 0:m].T  # 如果 n=2m，则只选择前 m 个

    b1 = A @ x0
    b2 = A @ x_asterisk
    if not np.allclose(b1, b2):
        raise RuntimeError('x0, xp should both satisfy Ax = b')
    b = b1

    nu = np.random.normal(loc=0, scale=1, size=(m, 1))
    c = lambda_ - A.T @ nu
```

```python
return A, b, c, x_asterisk, x0, nu
```

绘制障碍法收敛性与 ms 中 m 的关系图

```python
[23]: def solve_LP_by_barrier_method(seed, mu, ms, cholesky=True):
    """
    绘制障碍法收敛性与 ms 中 m 的关系图
    :param cholesky:
    :param seed:
    :param mu:
    :return:
    """
    m_s = ms
    for m_i, m in enumerate(m_s):
        n = 2 * m
        np.random.seed(seed)
        if m > n:
            raise RuntimeError('it requires m > n')

        l = n - m
        A, b, c, x_asterisk, x0, nu = get_A_b_c(m, n, l)

        alpha = 0.01
        beta = 0.5
        epsilon = 1e-5
        duality_gap_epsilon = n * 1e-6
        t0 = 1
        t = t0

        # 运行一次中心化步骤，以确保初始点位于 t_0 = 1 的中心路径上
        args = (t, A, b, c)
        xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args, cholesky=cholesky)
        x0 = xt
        t = mu * t

        while True:
            args = (t, A, b, c)
            xt, n_iter, fx, decrement, tx = centering_step(x0, epsilon, alpha, beta, *args, cholesky=cholesky)
            x0 = xt
            if m / t < duality_gap_epsilon:
                break
            else:
                t = mu * t
```

## 第 11.8.2 节_NL56

2022年5月23日

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

# Copyright (c) 2021 - 2022. FlexibleLecture@Linkedin
# All rights reserved.

# Created By : FlexibleLecture@Linkedin
# Created Date: 1/29/2022
# version ='1.0'
```

## 1 示例：使用障碍法求解 $l_1$-范数近似问题的进一步实验

在《凸优化》（2004版）一书中，障碍法被用于求解 $l_1$ 范数近似问题

$$\text{minimize} \quad \| Ax - b \|_1$$

其中 $A \in R^{m \times n}$。通过引入辅助变量 $y \in R^m$，$l_1$ 范数近似问题可以表示为一个线性规划（LP）。即

$$\begin{aligned} \text{minimize} \quad & c^T z \\ \text{subject to} \quad & Fz \preceq d \end{aligned}$$

其中

$$F = \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix} \doteq \begin{bmatrix} f_1^T \\ f_2^T \\ \dots \\ f_{2m}^T \end{bmatrix}$$

$$z = \begin{bmatrix} x \\ y \end{bmatrix}$$

$$c = \begin{bmatrix} 0_n \\ 1_1 \end{bmatrix}$$

$$y \in R^m$$

$$d = \begin{bmatrix} b \\ -b \end{bmatrix}$$

那么，障碍法中的中心化问题为

minimize $f(z) = tc^T z - \sum_{i=1}^{2m} \log(d_i - f_i^T z)$

其梯度为

$$\nabla f(z) = tc + \sum_{i=1}^{2m} f_i \frac{1}{(d_i - f_i^T z)}$$
$$= tc + F^T \begin{bmatrix} 1/(d_1 - f_1^T z) \\ \dots \\ 1/(d_{2m} - f_{2m}^T z) \end{bmatrix}$$
$$= tc + \begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} 1/(b - Ax + y) \\ 1/(-b + Ax + y) \end{bmatrix}$$
$$= \begin{bmatrix} A^T g_1 \\ g_2 \end{bmatrix}$$

其中

$$g_1 = \text{diag}(b - Ax + y)^{-1}\mathbf{1} - \text{diag}(-b + Ax + y)^{-1}\mathbf{1}$$
$$g_2 = t\mathbf{1} - \text{diag}(b - Ax + y)^{-1}\mathbf{1} - \text{diag}(-b + Ax + y)^{-1}\mathbf{1}$$

其海森矩阵为

$$\nabla^2 f(z) = \sum_{i=1}^{2m} \frac{f_i f_i^T}{(d_i - f_i^T z)^2}$$
$$= F^T (\text{diag}(\frac{1}{(d - Fz)^2})) F$$
$$= \begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} D_1 & 0 \\ 0 & D_2 \end{bmatrix} \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix}$$

其中

$$D_1 = \text{diag}(b - Ax + y)^{-2}$$
$$D_2 = \text{diag}(-b + Ax + y)^{-2}$$

因此，中心化问题的牛顿方程为

$$\begin{bmatrix} A^T & -A^T \\ -I & -I \end{bmatrix} \begin{bmatrix} D_1 & 0 \\ 0 & D_2 \end{bmatrix} \begin{bmatrix} A & -I \\ -A & -I \end{bmatrix} \begin{bmatrix} \Delta x_{nt} \\ \Delta y_{nt} \end{bmatrix} = - \begin{bmatrix} A^T g_1 \\ g_2 \end{bmatrix}$$

如 [?] 中第 11.8.2 节所述，可以使用分块消元法来加速计算，首先将其简化为

$$A^T D A \Delta x_{nt} = -A^T g$$

其中

$$D = 4D_1 D_2 (D_1 + D_2)^{-1}$$
$$= \text{diag}(2/(y^2 + (b - Ax)^2)))$$
$$g = g_1 + (D_1 - D_2)(D_1 + D_2)^{-1}g_2$$

而 $\Delta y_{nt}$ 可通过下式获得

$$\Delta y_{nt} = (D_1 + D_2)^{-1}(-g_2 + (D_1 - D_2)A\Delta x_{nt})$$

```python
import time
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MultipleLocator
from scipy.linalg import cho_factor, cho_solve
```

$f_0(x,y) = \sum_i y_i$

$\nabla f_0(x,y) = [0_n; 1_m]$

$\nabla f_0(x,y) = 0_{(m+n)\times(m+n)}$

```python
def my_f_0(x, y, t, A, b):
    """
    $f_0(x,y)=\sum_{i} y_i$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    return np.sum(y)

def my_f_0_feasible(x, y, t, A, b):
    return True

def my_gradient_f_0(x, y, t, A, b):
    """
    $\nabla f_0(x,y)=[0_{n}; 1_{m}]$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    m, n = A.shape
    _0n = np.zeros((n, 1))
    _1m = np.ones((m, 1))
    return np.block([[_0n], [_1m]])

def my_hessian_f_0(x, y, t, A, b):
    """
    $\nabla f_0(x,y)=0_{(m+n)\times (m+n)}$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    m, n = A.shape
    return np.zeros((n + m, n + m))
```

$\phi(z=[x,y]) = \sum_i \log(d_i - f_i^T z)$

$\nabla \phi(z=[x,y]) = F^T(1/(d - Fz))$

$\nabla^2 \phi(z=[x,y]) = F^T(diag(1/(d - Fz)^2))F$

```python
def my_phi(x, y, t, A, b):
    """
    $\phi(z=[x,y])=\sum_i \log (d_i-f_i^Tz)$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    m, n = A.shape
    z = np.block([[x], [y]])
    Im = np.eye(m)
    F = np.block([[A, -Im], [-A, -Im]])
    d = np.block([[b], [-b]])
    return -1 * np.sum(np.log(d - F @ z))

def my_phi_feasible(x, y, t, A, b):
    m, n = A.shape
    z = np.block([[x], [y]])
    Im = np.eye(m)
    F = np.block([[A, -Im], [-A, -Im]])
    d = np.block([[b], [-b]])
    if np.all(F @ z <= d):
        return True
    else:
        return False

def my_gradient_phi(x, y, t, A, b):
    """
    $\nabla \phi(z=[x,y])=F^T(1/(d-Fz))$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    m, n = A.shape
    z = np.block([[x], [y]])
    Im = np.eye(m)
    F = np.block([[A, -Im], [-A, -Im]])
    d = np.block([[b], [-b]])
    g = F.T @ (1 / (d - F @ z))
    return g

def my_hessian_phi(x, y, t, A, b):
    """
    $\nabla^2 \phi(z=[x,y])=F^T(diag(1/(d-Fz)^2))F$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    m, n = A.shape
    z = np.block([[x], [y]])
    Im = np.eye(m)
    F = np.block([[A, -Im], [-A, -Im]])
    d = np.block([[b], [-b]])
    hessian = F.T @ np.diag(np.squeeze(1 / ((d - F @ z) ** 2))) @ F
    return hessian
```

$f(x,y) = tf_0(x,y) + \phi(x,y)$

$\nabla f(x,y) = t\nabla f_0(x,y) + \nabla \phi(x,y)$

$\nabla^2 f(x,y) = t\nabla^2 f_0(x,y) + \nabla^2 \phi(x,y)$

```python
def my_f(x, y, t, A, b):
    """
    $f(x,y)=tf_0(x,y)+\phi(x,y)$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    return t * my_f_0(x, y, t, A, b) + my_phi(x, y, t, A, b)

def my_f_feasible(x, y, t, A, b):
    return my_f_0_feasible(x, y, t, A, b) and my_phi_feasible(x, y, t, A, b)

def my_gradient_f(x, y, t, A, b):
    """
    $\nabla f(x,y)=t\nabla f_0(x,y)+\nabla \phi(x,y)$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    return t * my_gradient_f_0(x, y, t, A, b) + my_gradient_phi(x, y, t, A, b)

def my_hessian_f(x, y, t, A, b):
    """
    $\nabla^2 f(x,y)=t\nabla^2 f_0(x,y)+\nabla^2 \phi(x,y)$
    :param x:
    :param y:
    :param t:
    :param A:
    :param b:
    :return:
    """
    return t * my_hessian_f_0(x, y, t, A, b) + my_hessian_phi(x, y, t, A, b)
```

通过直接矩阵求逆计算牛顿步长：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$，使用分块消元法

更多细节请参阅 FlexibleLecture 笔记

```python
def my_newton_step_decrement_block_elimination(x, y, args):
    """
    Calculation of the Newton step by using direct matrix inversion: $\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    by block elimination
    Refer to FlexibleLecture Note for more detail
    :param x:
    :param y:
    :param args:
    """
```

```python
if __name__ == "__main__":
    n_dial = 3
    m_s = [10 * i for i in range(1, 11)]
    run_time_inv = np.zeros((len(m_s), n_dial))
    run_time_cholesky = np.zeros((len(m_s), n_dial))
    for mi, m in enumerate(m_s):
        for dial in range(n_dial):
            start = time.time()
            solve_LP_by_barrier_method(seed=1, mu=50, ms=[m], cholesky=False)
            end = time.time()
            run_time_inv[mi][dial] = end - start
            #print("Info: m={}, dial={}: Runtime of the program inv is {}".format(m, dial, end - start))
            start = time.time()
            solve_LP_by_barrier_method(seed=1, mu=50, ms=[m], cholesky=True)
            end = time.time()
            #run_time_cholesky[mi][dial] = end - start
            #print("Info: m={}, dial={}: Runtime of the program cholesky is {}".format(m, dial, end - start))

    plt.figure(figsize=(12, 5))
    ax = plt.subplot(1, 1, 1)
    avg_num_iter = np.average(run_time_inv, axis=1)
    std_num_iter = np.std(run_time_inv, axis=1)
    plt.errorbar(m_s, avg_num_iter, yerr=std_num_iter, marker='o', fillstyle='none',
                 label=r'direct inversion, mean $\pm \sigma$')

    avg_num_iter = np.average(run_time_cholesky, axis=1)
    std_num_iter = np.std(run_time_cholesky, axis=1)

    plt.errorbar(m_s, avg_num_iter, yerr=std_num_iter, marker='o', fillstyle='none',
                 label=r'block elimination, mean $\pm \sigma$')
    ax.set_yscale('log')
    ax.set_xlabel(r'm')
    ax.set_ylabel(r'solving time per instance of problem (millisecond)')
    ax.grid()
    plt.legend()
    plt.show()
```

![](img/b015cc96619af130165835e8cb024601_600_0.png)

```
:return:
"""
(t, A, b) = args
(m, n) = A.shape
_1m = np.ones((m, 1))

# 以下是未简化的标准操作
# D1 = np.diag(np.squeeze(1 / ((b - A @ x + y) ** 2)))
# D2 = np.diag(np.squeeze(1 / ((-b + A @ x + y) ** 2)))
# D = 2 * np.linalg.inv(np.diag(np.squeeze(y ** 2 + (b - A @ x) ** 2)))
# g1 = 1/(b - A @ x + y) - 1/(-b + A @ x + y)
# g2 = t * _1m - 1/(b - A @ x + y) - 1 / (-b + A @ x + y)
# g = g1 + (D1 - D2) @ np.linalg.inv(D1 + D2) @ g2
# H = A.T @ D @ A
# r = -A.T @ g
#
# cholesky_c, cholesky_low = cho_factor(H)
# x_nt = cho_solve((cholesky_c, cholesky_low), r)
#
# y_nt = np.linalg.inv(D1 + D2) @ (-g2 + (D1-D2) @ A @ x_nt)
# x_y_nt = np.block([[x_nt], [y_nt]])

# 以下是简化后的标准操作
zp = 1/(b - A @ x + y)
zm = 1/(-b + A @ x + y)
z2p = zp ** 2
z2m = zm ** 2
g1 = zp - zm
g2 = t*_1m - zp - zm
g = g1 + (z2p - z2m) / (z2p + z2m) * g2
H = ((2 / (y ** 2 + (b - A @ x) ** 2)) * A).T @ A
r = -A.T @ g

cholesky_c, cholesky_low = cho_factor(H)
x_nt = cho_solve((cholesky_c, cholesky_low), r)
y_nt = (1/(z2p + z2m)) * (-g2 + (z2p - z2m) * (A @ x_nt))
x_y_nt = np.block([[x_nt], [y_nt]])

gradient = my_gradient_f(x, y, *args)
hessian = my_hessian_f(x, y, *args)
decrement_1 = -1 * gradient.T @ x_y_nt
decrement_2 = x_y_nt.T @ hessian @ x_y_nt
if not np.allclose(decrement_1, decrement_2):
    print('Warning: Quantization error detected in the two ways in calculating the decrement')
    if decrement_1 < 0:
        print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

decrement = decrement_2
return x_nt, y_nt, decrement.item()
```

通过直接矩阵求逆计算牛顿步：$\Delta x_{nt} = -\nabla^2 f(x)^{-1}\nabla f(x)$

```
[20]: def my_newton_step_decrement_direct_inv(x, y, args):
    """
    通过直接矩阵求逆计算牛顿步：$\Delta x_{nt}=-\nabla^2 f(x)^{-1}\nabla f(x)$
    :param x:
    :param y:
    :param args:
    :return:
    """
    (t, A, b) = args
    (m, n) = A.shape
    gradient = my_gradient_f(x, y, *args)
    hessian = my_hessian_f(x, y, *args)
    KKT = hessian
    residual = gradient
    cond = np.linalg.cond(KKT)
    if cond < 1e30:
        x_y_nt = np.linalg.inv(KKT) @ (-1 * residual)

        decrement_1 = -1 * gradient.T @ x_y_nt
        decrement_2 = x_y_nt.T @ hessian @ x_y_nt
        if not np.allclose(decrement_1, decrement_2):
            print('Warning: Quantization error detected in the two ways in calculating the decrement')
        if decrement_1 < 0:
            print('Warning: Quantization error detected as the Newton step x_{nt} is not in the descent direction')

        decrement = decrement_2
        x_nt = x_y_nt[0:n]
        y_nt = x_y_nt[n:]
        return x_nt, y_nt, decrement.item()
    else:
        raise RuntimeError('the KKT system is not invisible')
```

回溯线搜索实现，参见教材中的算法 9.2

```
[21]: def backtracking_line_search(f, df, x, y, delta_x, delta_y, alpha, beta, args):
    """
    回溯线搜索实现，参见教材中的算法 9.2
    :param f:
    :param df:
    :param x:
    :param y:
    :param delta_x:
    :param delta_y:
    :param alpha:
    :param beta:
    :param args:
    :return:
    """
    s = 1
    while (not my_f_feasible(x + delta_x * s, y + delta_y * s, *args)) \
            or f(x + delta_x * s, y + delta_y * s, *args) > f(x, y, *args) + \
            alpha * s * (
                df(x, y, *args).T @ np.block([[delta_x], [delta_y]])).item():
        s = beta * s
    return s
```

中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。

```
[22]: def centering_step(x0, y0, epsilon, alpha, beta, block_elimination, barrier_t, A, b):
    """
    中心化步骤，通过最小化 $tf_0 + \phi$ 来计算 $x^*(t)$，从 x0 开始，使用回溯线搜索方法中的参数 $\alpha$, $\beta$。
    :param x0:
    :param y0:
    :param epsilon:
    :param alpha:
    :param beta:
    :param block_elimination:
    :param barrier_t:
    :param A:
    :param b:
    :return:
    """
    x = x0
    y = y0
    args = (barrier_t, A, b)
    if block_elimination:
        x_nt, y_nt, decrement = my_newton_step_decrement_block_elimination(x, y, args)
    else:
        x_nt, y_nt, decrement = my_newton_step_decrement_direct_inv(x, y, args)

    iteration = 0
    while decrement / 2 > epsilon:
        t = backtracking_line_search(my_f, my_gradient_f, x, y, x_nt, y_nt, alpha, beta, args)
        x = x + t * x_nt
        y = y + t * y_nt

        if block_elimination:
            x_nt, y_nt, decrement = my_newton_step_decrement_block_elimination(x, y, args)
        else:
            x_nt, y_nt, decrement = my_newton_step_decrement_direct_inv(x, y, args)

        iteration = iteration + 1

    n_iter = iteration
    xt = x
    yt = y
    return xt, yt, n_iter
```

生成模型参数和起始点 $z0=[x0,y0]=[0_n; abs(b)+1 ]$

```
[23]: def get_A_b_x0_y0(m, n):
    """
    生成模型参数和起始点 $z0=[x0,y0]=[0_n; abs(b)+1 ]
    :param m:
    :param n:
    :return:
    """
    b = np.random.normal(loc=0, scale=1.0, size=(m, 1))
    A = np.random.normal(loc=0, scale=1.0, size=(m, n))
    if np.linalg.matrix_rank(A) != min(m, n):
        raise RuntimeError('A should be full ranked.')
    x0 = np.zeros((n, 1))
    margin = 1
    y0 = np.abs(b) + margin
    return A, b, x0, y0
```

将 L1 范数近似问题作为线性规划求解

```
[24]: def solve_L1_norm_approx_by_barrier_method(m, n, seed, mu, block_elimination=True):
    """
    将 L1 范数近似问题作为线性规划求解
    :param m:
    :param n:
    :param seed:
    :param mu:
    :param block_elimination:
    :return:
    """
    np.random.seed(seed)
    A, b, x0, y0 = get_A_b_x0_y0(m, n)

    alpha = 0.01
    beta = 0.5
    epsilon = 1e-5
    duality_gap_epsilon = m * 1e-6

    t0 = 1
    t = t0

    args = (t, A, b)
    xt, yt, n_iter = centering_step(x0, y0, epsilon, alpha, beta, block_elimination, *args)
    x0 = xt
    y0 = yt
    t = mu * t

    cumulative_iter = 0
    while True:
        args = (t, A, b)

        xt, yt, n_iter = centering_step(x0, y0, epsilon, alpha, beta, block_elimination, *args)
        x0 = xt
        y0 = yt
        cumulative_iter = cumulative_iter + n_iter

        if m / t < duality_gap_epsilon:
            break
        else:
            t = mu * t

    return cumulative_iter, my_f_0(x0, y0, *args)
```

绘制直接矩阵求逆与分块消元法运行时间的对比图

```
[25]: def plot_comparison(ms, n_dial):
    """
    绘制直接矩阵求逆与分块消元法运行时间的对比图
    :param ms:
    :param n_dial:
    :return:
    """
    n_seed = n_dial
    run_time = np.zeros((2, len(ms), n_seed))
    for mi, m in enumerate(ms):
        n = int(m/2)
        for seed in range(n_seed):
            start_time = time.time()
            total_iteration, fp = solve_L1_norm_approx_by_barrier_method(m, n, seed, mu=50, block_elimination=False)
            end_time = time.time()
            run_time[0][mi][seed] = end_time - start_time
            #print('Info: [{}, {}]: block_elimination = {}, total iteration = {}, fp={}, time = {}'.format(m, seed, False, total_iteration, fp, end_time - start_time))

            start_time = time.time()
            total_iteration, fp = solve_L1_norm_approx_by_barrier_method(m, n, seed, mu=50, block_elimination=True)
            end_time = time.time()
            run_time[1][mi][seed] = end_time - start_time
            #print('Info: [{}, {}]: block_elimination = {}, total iteration = {}, fp={}, time = {}'.format(m, seed, True, total_iteration, fp, end_time - start_time))

    plt.figure(figsize=(12, 5))
    ax = plt.subplot(1, 1, 1)

    avg_run_time = np.average(run_time, axis=2)
    std_run_time = np.std(run_time, axis=2)

    labels = [r'direct inversion, mean $\pm \sigma$', r'block elimination, mean $\pm \sigma$']
    for i in range(2):
        plt.errorbar(ms, avg_run_time[i], yerr=std_run_time[i], marker='o', fillstyle='none', label=labels[i])

    ax.set_yscale('log')
    ax.set_xlabel(r'm')
    ax.set_ylabel(r'solving time per instance of problem (second)')
```

ax.xaxis.set_major_locator(MultipleLocator(10))
ax.grid()
plt.legend()
plt.show()

```python
[26]: if __name__ == '__main__':
    plot_comparison(ms=[10 * i for i in range(1, 11)], n_dial=3)
```

![](img/b015cc96619af130165835e8cb024601_613_0.png)