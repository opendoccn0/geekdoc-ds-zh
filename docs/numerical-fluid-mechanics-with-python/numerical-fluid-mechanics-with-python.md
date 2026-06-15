

# 基于Python的数值流体力学

D. Gatti, J. Schmitt, J. Neuhauser, B. Frohnapfel

流体力学研究所 (ISTM),
卡尔斯鲁厄理工学院

工作坊文档

2025年夏季学期

## 目录

- 1 引言
  - 1.1 动机与目标
- 2 Jupyter Notebook与Python入门
  - 2.1 Jupyter Notebook
  - 2.2 Python
- 3 有限差分法
  - 3.1 域的离散化
  - 3.2 导数的离散化
  - 3.3 有限差分的几何解释
  - 3.4 练习
- 4 稳态一维问题
  - 4.1 一维稳态扩散
    - 4.1.1 边界条件
    - 4.1.2 定义系数矩阵与求解
    - 4.1.3 验证与确认
  - 4.2 练习：含热源杆件中的热传导
  - 4.3 稳态对流-扩散方程
    - 4.3.1 中心差分格式在输运项上的不稳定性
    - 4.3.2 迎风格式
    - 4.3.3 组装系数矩阵
  - 4.4 练习：稳态输运-扩散
- 5 非稳态流动问题
  - 5.1 显式欧拉法
  - 5.2 稳定性
  - 5.3 隐式欧拉法
  - 5.4 克兰克-尼科尔森法
  - 5.5 时间离散化的一般形式
  - 5.6 练习
    - 5.6.1 非稳态对流扩散方程
    - 5.6.2 周期性边界条件
    - 5.6.3 具有周期性边界条件的非稳态对流方程
- 6 二维流动问题
  - 6.1 势流理论
  - 6.2 二维拉普拉斯方程的数值解
    - 6.2.1 系数矩阵的稀疏性
    - 6.2.2 多维数组在内存中如何存储？
  - 6.3 练习
    - 6.3.1 二维稳态势流：拉普拉斯方程
    - 6.3.2 使用张量-矩阵乘法的替代解法
    - 6.3.3 非稳态二维问题：波动方程
    - 6.3.4 可选：热传导方程
- 7 求解纳维-斯托克斯方程
  - 7.1 分步法
  - 7.2 交错网格
  - 7.3 纳维-斯托克斯方程的离散化
    - 7.3.1 边界条件
  - 7.4 温度方程的离散化
  - 7.5 练习
    - 7.5.1 方腔流
    - 7.5.2 一种简单的浸没边界法 (IBM)
    - 7.5.3 使用RANS的方腔流
    - 7.5.4 瑞利-贝纳德对流
  - 7.6 进一步优化
    - 7.6.1 向量化数组访问/写入。
    - 7.6.2 使用自动时间步长控制。
    - 7.6.3 在波数空间中求解网格周期方向的泊松方程。
- 参考文献

## 1 引言

### 1.1 动机与目标

流体力学问题的基本方程通常是偏微分方程。对于这些方程，只有在特定情况下才能找到解析解。在所有其他情况下，必须考虑数值求解策略以找到近似解。数值流体力学基于数值方法，这些方法为连续数学问题构建和分析算法。数值流体力学中使用的模型方程包括连续性方程、纳维-斯托克斯方程、势方程和能量守恒方程。

本课程基于数值流体力学理论和不同示例，对流体流动的数值计算进行介绍和概述。为此，我们引入有限差分的概念，并将其应用于不同的流体力学问题。在本课程中，用于求解流体力学问题的数值求解器以及这些结果的可视化，都将使用Python编程语言编写。开始时将考虑简单的一维问题，例如杆件内的一维热传导。在课程结束时，将开发一个用于非稳态和二维流体问题的求解器。为了检查数值结果的有效性，将它们与参考解进行比较，或者在某些情况下与问题的解析解进行比较。此外，我们将介绍网格无关性结果、稳定性准则、方法的验证与确认等概念，以检查数值模拟的质量。

## 参考文献

本课程主要参考Ferzinger和Perić于2008年出版的《流体动力学计算方法》一书。

## 2 Jupyter Notebook与Python入门

在本课程中，Python代码在Jupyter Notebook环境中使用。所有模板都在ILIAS中提供。以下将详细描述如何使用此配置。

### 2.1 Jupyter Notebook

Jupyter Notebook是一种将方程、可视化、叙述性文本和Python代码组合在一个文档中的有用方式。因此，它被用于本课程的模板。以下是在Windows 10上安装和使用Jupyter Notebook软件的说明：

- 从 https://www.anaconda.com/products/individual 下载Anaconda，并使用预定义设置进行安装。
- 要打开Jupyter Notebook，请打开程序“Anaconda Prompt (anaconda3)”并执行命令：
  ```
  jupyter notebook
  ```
- 在打开的浏览器窗口中，导航到所需的.ipynb文件并打开它。

以下是如何安装Jupyter Notebook软件的更多信息：

- 通过终端：https://jupyter.org/install.html
- 传统方式：https://jupyter.readthedocs.io/en/latest/install/notebook-classic.html

### 2.2 Python

在本Python课程中，每个任务都将在Jupyter notebook模板中处理。因此，Jupyter notebook是您首要且最重要的信息来源。然而，本讲义通过提供一些主题的额外信息来支持您完成这些任务。这导致Jupyter notebook中的一些信息被重复，然后在本讲义中进行扩展。

现在让我们开始使用Python进行计算流体动力学课程：在Jupyter Notebook中打开文件 day_0/00_introduction_Python.ipynb。该文件将让您了解Python实现的一些重要方面：变量声明、数组索引和切片、for循环、库和指针。

## 3 有限差分法

要开始本章，请在Jupyter Notebook中打开文件 day_0/0a_intro_to_finite_differences.ipynb。

有限差分是离散化连续微分算子的一种方法。在应用数学中，离散化是将连续函数、模型、变量和方程转换为离散对应物的过程。此过程通常作为使其适合在数字计算机上进行数值评估和实现的第一步。

考虑以下$n$阶导数

$$f^{(n)}(x) = \frac{\mathrm{d}^n f}{\mathrm{d}x^n}$$

其中$f(x) : x \in \mathbb{R} \to \mathbb{R}$是连续的、n次可微函数。从数学角度来看，计算$n$阶导数的操作是一个线性算子（或映射），它接受一个函数$f(x)$并返回其导数函数$f^{(n)}(x)$。我们用$\mathrm{d}^n/\mathrm{d}x^n$表示这个算子。导数出现在描述各种自然规律的大多数微分方程中，例如流体力学的控制方程。

本节描述如何通过有限差分离散化导数算子$\mathrm{d}^n/\mathrm{d}x^n$。结果将是一个矩阵$\mathbf{D}^{(n)}$，当应用于离散函数值的向量$\vec{f}$时，如$\mathbf{D}^{(n)}\vec{f}$，返回离散的$n$阶导数$\vec{f}^{(n)}$。换句话说：

$$\vec{f}^{(n)} = \mathbf{D}^{(n)}\vec{f}.$$

通过有限差分进行离散化包括以下步骤：

1. 域的离散化
2. 导数的离散化

在下文中，我们以定义在域$x \in [0, L]$上的实函数$f(x)$为例。

### 3.1 域的离散化

这是最简单的步骤。必须将实数$x \in [0, L]$的无限（连续）集合$\mathcal{R}$离散化为沿范围$[0, L]$分布的$N$个离散点的有序集合。我们用$i = 1, 2, \ldots, N$表示离散坐标$x_i$。离散点可以等距分布为

$$x_i = (i - 1) \frac{L}{N - 1} \quad \text{其中} \quad i = 1, 2, \ldots, N$$

或者利用更复杂的表达式非等距分布，例如

$$x_i = (\tanh(a(2(i - 1)/(N - 1) - 1))/\tanh(a) + 1)L/2 \quad \text{其中} \quad i = 1, 2, \ldots, N$$

这会在边界附近产生加密。这里，$a$是大于1的实系数。

在任何情况下，生成的离散坐标点集合$x_i$可以按如下方式排列成列向量$\vec{x}$：

$$\vec{x} = (x_1 \quad x_2 \quad \cdots \quad x_{i-1} \quad x_i \quad x_{i+1} \quad \cdots \quad x_N)^T.$$

一旦域$x$被离散化为离散点$x_i$，我们的函数$f$也可以被离散化为离散值

$$f_i = f(x_i),$$

这些值也可以收集到一个列向量中

$$\vec{f} = (f_1 \quad f_2 \quad \cdots \quad f_{i-1} \quad f_i \quad f_{i+1} \quad \cdots \quad f_N)^T.$$

这样，原本连续的坐标$x$和函数$f$就被转换成了离散的点集$\vec{x}$和函数值$\vec{f}$。

图1显示了一个一维等距网格（意味着节点间距$\Delta x$恒定），长度为$L$，有$N$个节点。

![图1：一维有限差分法的空间离散化。](img/2347c40907c7ddacbe13a73429e9e4f7_8_0.png)

每个点$P(i)$由其索引标识，并有两个相邻点（$P(i-1)$，$P(i+1)$）。对于如图2所示的二维空间离散化，给定点$P(i, j)$具有相邻支撑点$P(i-1, j)$、$P(i+1, j)$、$P(i, j-1)$和$P(i, j+1)$（标记为红色）。

### 3.2 导数的离散化

有限差分法将连续算子 $d^n/dx^n$ 转化为离散算子 $\mathbf{D}^{(n)}$（即一个矩阵），从而将 $\vec{f}$ 的 $n$ 阶导数表示为 $\vec{f}^{(n)} = \mathbf{D}^{(n)} \vec{f}$。有限差分背后的思想相当简单。我们试图将点 $x_i$ 处的 $n$ 阶导数值 $f_i^{(n)}$ 计算为已知函数值 $\vec{f}$ 的线性组合（加权和）。用数学表达式表示，我们得到

$$f_i^{(n)} = \sum_{j=1}^N \alpha_{i,j} f_j = \mathbf{D}^{(n)} \vec{f}$$

其中 $\alpha_{i,j}$ 是矩阵 $\mathbf{D}^{(n)}$ 的未知系数，它们仅依赖于网格。如果网格是等距的，这些系数不依赖于所考虑的特定位置 $x_i$。

从现象学的角度来看，可以合理地假设 $x_i$ 处的导数 $f_i^{(n)}$ —— 即 $f(x)$ 在 $x_i$ 处的斜率 —— 仅依赖于 $x_i$ 及其附近少数几个邻近点的函数值。这样，距离 $x_i$ “较远”的点的函数值不会被用于构建导数。通常只考虑 $x_i$ 两侧各 $p$ 个邻近点，因此离散导数的定义变为

$$f_i^{(n)} = \sum_{j=i-p}^{i+p} \alpha_{i,j} f_j. \qquad (1)$$

这种简化带来了一个有益的副作用，即离散算子 $\mathbf{D}^{(n)}$ 是一个 $(2p+1)$ 对角矩阵，我们稍后会讨论这一点。在 $x_i$ 两侧考虑的邻近点数量不需要相等。

现在，缺失的关键部分是如何找到实际能产生所需导数的系数 $\alpha_{i,j}$。这可以通过泰勒展开轻松实现。该过程是将方程 (1) 右侧的每个 $f_j$ 替换为它在点 $x_i$ 处的泰勒展开式，即

$$f_j = f_i + \frac{\mathrm{d}f}{\mathrm{d}x}\bigg|_i (x_j - x_i) + \frac{1}{2} \frac{\mathrm{d}^2f}{\mathrm{d}x^2}\bigg|_i (x_j - x_i)^2 + \frac{1}{6} \frac{\mathrm{d}^3f}{\mathrm{d}x^3}\bigg|_i (x_j - x_i)^3 + \mathcal{O}((x_j - x_i)^4).$$

现在，假设我们想使用点 $x_i$ 两侧各 $p=1$ 个邻近点来计算 $1^{\text{st}}$ 阶导数，因此总共涉及三个点。在这种情况下，我们说微分模板的大小为三。此特定情况下的方程 (1) 为

$$f'_i = \sum_{j=i-1}^{i+1} \alpha_{i,j} f_j$$

或者换句话说：

$$f'_i = \alpha_{i,i-1} f_{i-1} + \alpha_{i,i} f_i + \alpha_{i,i+1} f_{i+1}. \qquad (2)$$

我们可以将 $f_{i-1}$、$f_i$ 和 $f_{i+1}$ 的泰勒展开式写为：

$$f_{i-1} = f_i + \frac{\mathrm{d}f}{\mathrm{d}x}\bigg|_i (x_{i-1} - x_i) + \frac{1}{2} \frac{\mathrm{d}^2f}{\mathrm{d}x^2}\bigg|_i (x_{i-1} - x_i)^2 + \frac{1}{6} \frac{\mathrm{d}^3f}{\mathrm{d}x^3}\bigg|_i (x_{i-1} - x_i)^3 + \mathcal{O}((x_{i-1} - x_i)^4)$$

$$f_i = f_i$$

$$f_{i+1} = f_i + \frac{\mathrm{d}f}{\mathrm{d}x}\bigg|_i (x_{i+1} - x_i) + \frac{1}{2} \frac{\mathrm{d}^2f}{\mathrm{d}x^2}\bigg|_i (x_{i+1} - x_i)^2 + \frac{1}{6} \frac{\mathrm{d}^3f}{\mathrm{d}x^3}\bigg|_i (x_{i+1} - x_i)^3 + \mathcal{O}((x_{i+1} - x_i)^4)$$

如果将泰勒展开式代入方程 (2)，我们得到

$$f'_i = \alpha_{i,i-1} \left[ f_i + \frac{\mathrm{d}f}{\mathrm{d}x}\bigg|_i (x_{i-1} - x_i) + \frac{1}{2} \frac{\mathrm{d}^2f}{\mathrm{d}x^2}\bigg|_i (x_{i-1} - x_i)^2 + \frac{1}{6} \frac{\mathrm{d}^3f}{\mathrm{d}x^3}\bigg|_i (x_{i-1} - x_i)^3 \right]$$
$$\quad + \alpha_{i,i} f_i$$
$$\quad + \alpha_{i,i+1} \left[ f_i + \frac{\mathrm{d}f}{\mathrm{d}x}\bigg|_i (x_{i+1} - x_i) + \frac{1}{2} \frac{\mathrm{d}^2f}{\mathrm{d}x^2}\bigg|_i (x_{i+1} - x_i)^2 + \frac{1}{6} \frac{\mathrm{d}^3f}{\mathrm{d}x^3}\bigg|_i (x_{i+1} - x_i)^3 \right]$$
$$\quad + \mathcal{O}(\max\{\alpha_{i,i-1}(x_{i-1} - x_i), \alpha_{i,i+1}(x_{i+1} - x_i)\}^4) \qquad (3)$$

三个未知系数 $\alpha$ 通过施加以下条件来求得：

1.  所有包含一阶导数的项之和恰好等于一阶导数本身。
2.  只要还有剩余的系数，就将相同阶数的剩余项之和设为零。我们从最高阶项开始这样做。

通过这种方式，我们强制要求函数值的和实际上产生所需的导数。那么让我们尝试应用上述步骤。

步骤 1 得到方程

$$\alpha_{i,i-1} \left. \frac{df}{dx} \right|_i (x_{i-1} - x_i) + \alpha_{i,i+1} \left. \frac{df}{dx} \right|_i (x_{i+1} - x_i) = \left. \frac{df}{dx} \right|_i,$$

两边除以 $\left. \frac{df}{dx} \right|_i$ 可得

$$\alpha_{i,i-1}(x_{i-1} - x_i) + \alpha_{i,i+1}(x_{i+1} - x_i) = 1.$$

步骤 2 得到两个进一步的方程。如果我们令所有包含 $f_i$（零阶）的项为零，我们得到（方程已除以 $f_i$，因为它出现在所有项中）：

$$\alpha_{i,i-1} + \alpha_{i,i} + \alpha_{i,i+1} = 0.$$

如果我们令所有包含 $\left. \frac{d^2f}{dx^2} \right|_i$（二阶）的项为零，我们得到（方程已除以 $\frac{1}{2} \left. \frac{d^2f}{dx^2} \right|_i$）：

$$\alpha_{i,i-1}(x_{i-1} - x_i)^2 + \alpha_{i,i+1}(x_{i+1} - x_i)^2 = 0.$$

现在我们得到了三个关于三个未知系数 $\alpha_{i,i-1}$、$\alpha_{i,i}$ 和 $\alpha_{i,i+1}$ 的方程。这可以改写为以下 $3 \times 3$ 线性方程组

$$\begin{bmatrix} 1 & 1 & 1 \\ (x_{i-1} - x_i) & 0 & (x_{i+1} - x_i) \\ (x_{i-1} - x_i)^2 & 0 & (x_{i+1} - x_i)^2 \end{bmatrix} \begin{bmatrix} \alpha_{i,i-1} \\ \alpha_{i,i} \\ \alpha_{i,i+1} \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}.$$

因此，对于一个具有 $N$ 个网格点的通用非等距网格，需要求解 $N$ 个这样的 $3 \times 3$ 线性方程组（每个网格点一个），以找到矩阵 $\mathbf{D}^{(1)}$ 的系数。对于等距网格，$(x_{i-1} - x_i)$ 和 $(x_{i+1} - x_i)$ 在所有网格点 $i$ 处都相等，特别是：

$$(x_{i-1} - x_i) = -\Delta x,$$

$$(x_{i+1} - x_i) = \Delta x,$$

其中 $\Delta x = L/(N-1)$ 是恒定的网格间距。因此，在这种特殊情况下，只需要一个 $3 \times 3$ 方程组就足以找到有限差分系数。上述方程组对于等距网格变为

$$\begin{bmatrix} 1 & 1 & 1 \\ -\Delta x & 0 & \Delta x \\ \Delta x^2 & 0 & \Delta x^2 \end{bmatrix} \begin{bmatrix} \alpha_{i-1} \\ \alpha_i \\ \alpha_{i+1} \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}.$$

其中系数 $\alpha$ 的第一个下标已被省略。该方程组的解如下（试着自己解一下！）：

$$\alpha_{i-1} = \frac{1}{2\Delta x}, \quad (4)$$
$$\alpha_i = 0, \quad (5)$$
$$\alpha_{i+1} = \frac{1}{2\Delta x}. \quad (6)$$

如果我们将这些系数代入等距网格的方程 (3)，我们得到有限差分的一阶导数表达式（试着自己做一下！）：

$$f'_i = \frac{f_{i+1} - f_{i-1}}{2\Delta x} + \mathcal{O}(\Delta x^2). \quad (7)$$

这就是所谓的一阶导数的二阶中心有限差分近似。它是二阶的，因为截断误差 $\mathcal{O}(\Delta x^2)$ 随着网格间距的平方而减小。在这种情况下，我们说精度阶数为 2。它是中心的，因为计算导数所涉及的邻近点数量相对于 $x_i$ 是对称的。

### 3.3 有限差分的几何解释

图 3 展示了一阶导数有限差分近似的几何解释。我们回顾一下，函数 $f(x)$ 在 $x_i$ 处的导数代表曲线 $y = f(x)$ 在该点的局部斜率。

如图 3 所示，我们可以通过形成两个相邻点 $x_{i+1}$ 和 $x_{i-1}$ 之间的变化（红线），或者当前考虑的点与其一个相邻点之间的变化，来局部近似点 $x_i$ 处的精确梯度（黑线）。对于这个例子，结果非常不同。然而，很容易想象，所考虑的三个点彼此越接近，结果就越相似。

为了理解图 3 中所示的三种可能的导数计算选择之间的差异，我们再次利用函数 $f$ 在位置 $x + \Delta x$ 或 $x - \Delta x$ 处的泰勒级数展开，前提是函数值及其导数在位置 $x$ 处已知。

$$f(x + \Delta x) = f(x) + \frac{\Delta x}{1!} f'(x) + \frac{(\Delta x)^2}{2!} f''(x) + \dots, \quad (8)$$
$$f(x - \Delta x) = f(x) - \frac{\Delta x}{1!} f'(x) + \frac{(\Delta x)^2}{2!} f''(x) - \dots. \quad (9)$$

将第一个方程关于 $f'(x)$ 重新整理得到：

$$f'(x) = \frac{f(x + \Delta x) - f(x)}{\Delta x} + \left( -\frac{\Delta x}{2!} f''(x) - \frac{(\Delta x)^2}{3!} f'''(x) - \dots \right). \quad (10)$$

### 3.4 练习

现在，你已经能够按照本节概述的步骤，计算任意阶导数的有限差分系数。尝试使用泰勒展开，计算在等距网格上，三点模板 $p = 1$ 的 $2^{\text{nd}}$ 阶导数的有限差分系数。解为：

$$f''(x) = \frac{f(x + \Delta x) - 2f(x) + f(x - \Delta x)}{(\Delta x)^2} + \mathcal{O}((\Delta x)^2). \tag{14}$$

## 4 稳态一维问题

要开始本章学习，请在 Jupyter Notebook 中打开文件 day_0/0b_stationary_1d.ipynb。

本章将探讨一些简单的、线性的、稳态的一维问题的数值解。这类问题由一个（偏）微分方程和边界条件组成；因此得名*边值问题*。微分方程描述了未知量在定义域内的变化规律，而边界条件则规定了未知量在定义域边界上的行为。

本课程中考虑的所有（偏）微分方程都具有相似的形式，可以看作是规则点上物质场一般输运方程的特例。该方程通常包含时间变化率、对流、扩散和源项，如不可压缩二维能量守恒方程（经 $T$ 改写后）所示：

$$\frac{\partial T}{\partial t} + u \frac{\partial T}{\partial x} + v \frac{\partial T}{\partial y} = \kappa \frac{\partial^2 T}{\partial x^2} + \kappa \frac{\partial^2 T}{\partial y^2} + s$$

为简化起见，本课程仅使用笛卡尔网格。流体属性，如热扩散率 $\kappa$、粘度 $\nu$ 和密度 $\rho$，在本课程中将始终假定为常数。此处，$T$ 是未知量——例如，它可以代表一个温度场。

本课程中用于微分方程数值求解的方法称为*有限差分法*；其出发点是如方程 (15) 所示的微分方程。第一步是离散化定义域，即生成一组属于定义域并均匀覆盖它的点（参见第 3.1 节）；解（或其数值近似）将在这些点上计算。这些点称为节点，其集合也称为网格或网。

接下来的步骤是，将偏导数替换为其离散对应项（参见第 3.2 节），这些对应项是相邻节点值的线性组合。

最终，几乎可以为每个网格点写出一个线性代数方程；每个方程都需要该点以及某些相邻点（取决于方法）的未知量值。通常，在定义域边界上无法写出线性方程，因为它需要不存在的相邻点数据。相反，边界节点用于表达边界条件；这使得我们可以获得一个满秩的线性方程组，从而可以写成矩阵形式：

$$\mathbf{A}\vec{T} = \vec{b}, \tag{16}$$

其中 $\mathbf{A}$ 是系数矩阵，$\vec{T}$ 是未知量向量，$\vec{b}$ 是已知的右端项。所考虑边值问题的数值解由该方程组的求逆给出。

在下一节中，将借助一个简单的扩散问题阐明使用有限差分法求解边值问题的过程；之后，将考虑一个对流-扩散问题。后者展示了某些有限差分格式与粗网格结合如何以及为何会导致数值不稳定；然后将展示如何避免此问题。

### 4.1 一维稳态扩散

接下来，我们将确定热扩散率为 $\kappa$ 的梁中的温度分布，如图 4 所示；定义域，即梁，可视为一维的。因此，温度仅在空间上依赖于 $x$。定义域用 $N$ 个等间距点离散化。梁在给定位置通过局部热源加热。描述温度扩散和产生的方程为：

$$0 = \kappa \frac{\partial^2 T}{\partial x^2} + s(x), \tag{17}$$

其中 $s(x)$ 是温度源项。

让我们首先在任意网格点 $i$ 上评估该方程：

$$0 = \kappa \frac{\partial^2 T}{\partial x^2}(x_i) + s_i. \tag{18}$$

扩散项 $\kappa \frac{\partial^2 T}{\partial x^2}(x_i)$ 中的二阶导数可以用中心差分来离散化：

$$\frac{\partial^2 T}{\partial x^2}(x_i) \approx \frac{T_{i+1} - 2T_i + T_{i-1}}{(\Delta x)^2}, \quad (19)$$

该格式使用三点模板，并且是二阶精度的，因为：

$$\frac{T_{i+1} - 2T_i + T_{i-1}}{(\Delta x)^2} - T''(x_i) = \mathcal{O}((\Delta x)^2) \quad \text{当 } \Delta x \to 0. \quad (20)$$

因此，方程 (17) 可以写成其离散形式：

$$0 = \kappa \frac{T_{i-1} - 2T_i + T_{i+1}}{(\Delta x)^2} + s_i \quad \text{对于 } i = 2, \ldots, N-1, \quad (21)$$

可以方便地重新整理为：

$$-T_{i-1} + 2T_i - T_{i+1} = \frac{(\Delta x)^2 s_i}{\kappa} \quad \text{对于 } i = 2, \ldots, N-1. \quad (22)$$

注意，这个代数方程在未知量 $T_i$ 上是线性的；这意味着左边可以重写为一个系数行向量乘以一个未知量列向量：

$$(0 \quad 0 \quad \cdots \quad -1 \quad 2 \quad -1 \quad \cdots \quad 0) \begin{pmatrix} T_1 \\ T_2 \\ \vdots \\ T_{i-1} \\ T_i \\ T_{i+1} \\ \vdots \\ T_N \end{pmatrix} = \frac{(\Delta x)^2}{\kappa} s_i, \quad (23)$$

其中行向量除了第 $i-1$、$i$ 和 $i+1$ 个元素（分别为 $-1$、$2$ 和 $-1$）外，其余全为零。

最后，请注意，这样的线性方程无法在节点 $i=1$ 和 $i=N$ 上求值。这是因为，以 $i=1$ 为例，需要节点 $i-1=0$ 的数据；然而，该节点不存在。这意味着可以写出 $N-2$ 个方程，对应于节点 $i=2, \ldots, N-1$；然而，未知量 $T_1, \ldots, T_N$ 总共有 $N$ 个。因此，需要再写出两个方程来封闭问题；这就是边界条件的用途。

#### 4.1.1 边界条件

为了获得一个满秩（即有唯一解）的方程组，需要两个额外的方程；这些由位置 $x = 0$ 和 $x = L$ 处的边界条件提供。一般规则是，给定空间方向所需的边界条件数量等于该方向上未知量的最高导数阶数。例如，这里只有一个空间方向（$x$），最高导数阶数为 2（因为我们有二阶导数）；这就是为什么需要两个边界条件。存在多种类型的边界条件，下面将进行讨论。

##### 4.1.1.1 Dirichlet 边界条件

Dirichlet 边界条件指定了未知量在给定点或给定点集上的值。在本例的热传导问题中，这等效于等温边界条件；例如，我们将考虑梁左端（$x = 0$）的固定温度 $T_W$：

$$T(0) = T_R. \tag{24}$$

这可以对应于一个具有无限热容的物体（比如一个无限大的容器），因此尽管有热量输入或损失，它仍能保持温度恒定。注意，这个条件很容易转换为行向量形式：

$$[1 \quad 0 \quad 0 \quad \cdots \quad 0 \quad 0] \cdot \begin{pmatrix} T_1 \\ T_2 \\ \vdots \\ T_N \end{pmatrix} = T_R, \tag{25}$$

其中左边的行向量除第一个元素（与 $T_1$ 相乘，对应 $x = 0$）外，其余全为零。一般地，如果 Dirichlet 边界条件应用于第 $i$ 个点，则该行向量除第 $i$ 个元素外，其余全为零。

##### 4.1.1.2 Neumann 边界条件

Neumann 边界条件指定了未知量沿边界法向量 $\vec{n}$ 的方向导数。这里，Neumann 条件对应于固定的温度梯度；同样作为例子，将其应用于 $x = L$：

$$T'(L) = \left. \frac{dT}{dx} \right|_L = \theta. \tag{26}$$

梁中的热通量可以表示为 $q = -\lambda \frac{dT}{dx}$，其中 $\lambda$ 是热导率，不要与热扩散率 $\kappa$ 混淆。热通量方程表明它与温度梯度成正比。对于 $\theta_L = 0$，梯度变为零，这对应于绝热边缘。从数值角度看，Neumann 边界条件可以使用左差分或右差分来实现，具体取决于存在哪些节点：

$$\frac{T_N - T_{N-1}}{\Delta x} = \theta \quad \text{对于梁的右端 } (x = L). \tag{27}$$

## 4.1 一维、稳态扩散

![](img/2347c40907c7ddacbe13a73429e9e4f7_18_0.png)

同样，行向量表示法也很容易得到：

$(0 \quad 0 \quad \cdots \quad 0 \quad -1 \quad 1) \cdot \begin{pmatrix} T_1 \\ T_2 \\ \vdots \\ T_N \end{pmatrix} = \theta \Delta x.$

##### 4.1.1.3 周期性边界条件

最后一种边界条件是周期性边界条件；它使计算域形成一种循环，意味着在 $x = L$ 处获得的未知量值在 $x = 0$ 处重复出现：

$T(0) = T(L).$

虽然这似乎使计算域在某种意义上具有*无限*分辨率，但事实并非如此：通过考虑解 $T$ 的傅里叶变换 $\hat{T}$ 可以很容易地理解这一点。离散 $\hat{T}$ 的波数分辨率为 $2\pi/L$；任何更小的波数都无法被在尺寸为 $L$ 的周期性域上计算的解所捕获（奈奎斯特-香农采样定理）。注意，解 $T$ 确实是一个周期函数，其周期等于域的长度；这使得傅里叶变换成为可能。

作为周期性的结果，点 1 和点 $N$ 是相同的，并且以点 2 和点 $N - 1$ 为邻居；这意味着任何有限差分也可以在边界点处写出。

### 4.1.2 定义系数矩阵并求解

通过指定两个边界条件（每边一个），我们总共得到 $N$ 个线性方程，对应 $N$ 个变量。为了当前示例，我们将考虑 $x = 0$ 处由方程 (25) 表示的狄利克雷边界条件，以及 $x = L$ 处由方程 (28) 表示的诺伊曼边界条件；注意两者都可以写成行向量形式。因此，它们可以堆叠到方程 (23) 的行向量形式中，得到：

$$\begin{bmatrix} 1 & & & & & \\ -1 & 2 & -1 & & & \\ & -1 & 2 & -1 & & \\ & & -1 & 2 & -1 & \\ & & & \ddots & \ddots & \ddots \\ & & & & -1 & 2 & -1 \\ & & & & & -1 & 1 \end{bmatrix} \cdot \begin{pmatrix} T_1 \\ T_2 \\ T_3 \\ T_4 \\ \vdots \\ T_{N-1} \\ T_N \end{pmatrix} = \begin{pmatrix} T_W \\ (\Delta x)^2 s_1 / \kappa \\ (\Delta x)^2 s_2 / \kappa \\ (\Delta x)^2 s_3 / \kappa \\ \vdots \\ (\Delta x)^2 s_{N-1} / \kappa \\ \theta \cdot \Delta x \end{pmatrix} \quad (30)$$

矩阵 $\mathbf{A}$ 被称为*系数矩阵*；注意它是通过堆叠方程 (25)、(23) 和 (28) 的行构建的，因此第一行和最后一行分别对应于 $x = 0$ 和 $x = L$ 处的边界条件，而中间的所有行对应于点 $x_i$ 处的离散化方程。向量 $\vec{T}$ 是未知量向量，而 $\vec{b}$ 是已知项。因此我们得到了一个方程组：

$$\mathbf{A} \cdot \vec{T} = \vec{b}, \quad (31)$$

该方程组可以使用所选算法轻松求解。

离散化一维问题的一般形式可以是：

$$\begin{bmatrix} \ddots & \ddots & \ddots & & & \\ & A_1 & A_2 & A_3 & & \\ & & \ddots & \ddots & \ddots & \\ & & & \ddots & \ddots & \ddots \\ & & & & A_E & A_P & A_W \\ & & & & & \ddots & \ddots & \ddots \end{bmatrix} \begin{pmatrix} \vdots \\ f_1 \\ f_2 \\ f_3 \\ \vdots \\ f_E \\ f_P \\ f_W \\ \vdots \end{pmatrix} = \begin{pmatrix} \vdots \\ b_1 \\ b_2 \\ \vdots \\ \vdots \\ \vdots \\ b_P \\ \vdots \\ \vdots \end{pmatrix} \quad (32)$$

线性方程组的第 $i$ 行对应于第 $i$ 个网格点的离散化微分方程；令下标 P（代表*点*）表示该点，下标 W（代表*西*）表示前一个点，E（代表*东*）表示后一个点：

$$A_W f_W + A_P f_P + A_E f_E = b_P. \quad (33)$$

在这种情况下，$A_W = -1$，$f_W = T_{i-1}$，$A_P = 2$，$f_P = T_i$，$A_E = -1$，$f_E = T_{i+1}$，$b_P = \frac{(\Delta x)^2 s_i}{\kappa}$。

在 $i = 1$ 处实现狄利克雷边界条件的另一种方法是在每个方程中显式地将 $T_1 = T_R$ 代入，并将包含 $T_R$ 的新项合并到已知项 $\vec{b}$ 中。由于这里 $T_1$ 出现在对应于第二个网格点 $i=2$ 的行中，因此得到：

$$\begin{bmatrix} 2 & -1 & & \\ -1 & 2 & -1 & \\ & -1 & 2 & -1 \\ & & \ddots & \ddots & \ddots \end{bmatrix} \begin{pmatrix} T_2 \\ T_3 \\ T_4 \\ \vdots \end{pmatrix} = \begin{pmatrix} (\Delta x)^2 s_1 / \kappa + T_R \\ (\Delta x)^2 s_2 / \kappa \\ (\Delta x)^2 s_3 / \kappa \\ \vdots \end{pmatrix} . \quad (34)$$

矩阵 $\mathbf{A}$ 现在的大小为 $N-1$。可以对 $i=N$ 处的诺伊曼条件应用类似的处理，唯一的区别是这次 $\mathbf{A}$ 的第 $i-1$ 行以及 $\vec{b}$ 的第 $i-1$ 个条目也会被修改。

### 4.1.3 验证与确认

为了保证模拟和计算代码的质量，必须检查解的正确性。例如，网格收敛性总是需要评估——这意味着有必要检查所获得的结果是否与网格点数量无关。此外，还应验证使用不同的空间离散化是否得到相同（或至少非常相似）的结果。整个过程确保了解与数值方法的独立性；另一方面，还应通过将数值解与解析解或实验结果进行比较来验证其质量。

### 4.2 练习：带热源的杆内热传导

1.  在 Python 中，实现上述扩散问题的求解器。用户应能够指定热扩散率 $\kappa$ 和插值点数 $N$。目前不考虑热源。使用以下边界条件：

    $$T(0) = 50\,\mathrm{K}, \quad \frac{dT}{dn}(L) = 50\,\mathrm{K}\,\mathrm{m}^{-1},$$

    热扩散率为 $10\,\mathrm{m}^2\,\mathrm{s}^{-1}$，总长度 $L=10\,\mathrm{m}$。

2.  为什么两端都是诺伊曼-罗宾边界条件时方程组不可解？手动求解具有 3 个网格点（即两个在边界上，一个在域内）的方程组。

3.  通过与解析解比较来验证求解器（提示：它是分段线性的。从所使用的守恒方程 $\frac{\partial}{\partial x}\left(\frac{\partial T}{\partial x}\right) = s/\kappa$ 得到温度梯度的表达式，然后确定你的温度分布）。

4.  扩展求解器以处理流动区域内的热源，在左边界使用等温边界条件 $T_W = 300$ K，在右边界使用绝热边界条件。热源在流动区域内应具有恒定值。

5.  使用 $N = 6, 11$ 和 $21$ 个节点进行网格独立性研究。可视化结果。

6.  计算每个节点的误差 $\epsilon_i$

    $$\epsilon_i = T_{i,exact} - T_{i,num} \qquad (35)$$

    并计算局部误差的平均值，用于全局比较不同的计算：

    $$\epsilon_{mean} = \frac{\sum_i^N |T_{i,exact} - T_{i,num}|}{N}. \qquad (36)$$

### 4.3 稳态、对流-扩散方程

现在让我们改变所考虑的边值问题。让我们消除热源，并引入一个输运项 $U \frac{\partial T}{\partial x}$。梁的两端都使用狄利克雷边界条件；为简单起见，使用 0 和 1 的值。完整问题如下：

$$\begin{cases} U \frac{\partial T}{\partial x} = \kappa \frac{\partial^2 T}{\partial x^2}, \\ T(0) = 0, \\ T(L) = 1, \end{cases} \qquad (37)$$

其中 $U$ 是某个常数速度。在上一节中，扩散项使用二阶中心格式进行离散化。现在我们也必须对输运项进行离散化：再次使用二阶中心格式似乎很方便。这是因为局部离散化误差$^1$ $E_\partial$ 可以写成由扩散项离散化引起的项 $E_d$ 和由输运项引起的项 $E_t$ 之和：

$$E_\partial = E_d + E_t. \qquad (38)$$

由于二阶导数使用中心格式，当 $\Delta x \to 0$ 时，$E_d = \mathcal{O}(\Delta x^2)$；为了保持相同的收敛阶，我们希望 $E_t$ 也是 $\mathcal{O}(\Delta x^2)$，这样 $E_\partial$ 也是 $\mathcal{O}(\Delta x^2)$。输运项的中心格式满足这一点。如果改用向前或向后差分，则会得到 $E_t = \mathcal{O}(\Delta x)$，这将使整体收敛速率降为一阶（$E_\partial = \mathcal{O}(\Delta x)$）。

> $^1$请注意，离散化并非局部误差的唯一来源；例如，机器截断误差也会导致与精确解的偏差。

## 4.3 定常对流-扩散方程

#### 4.3.1 对流项中心格式的不稳定性

中心格式的表达式为：

$$\left(U\frac{\partial T}{\partial x}\right)_i \approx U\frac{T_{i+1} - T_{i-1}}{2\Delta x}.$$

因此，将中心格式应用于方程 (37) 中的两项后，得到：

$$\begin{cases} U\frac{T_{i+1} - T_{i-1}}{2\Delta x} = \kappa\frac{T_{i+1} - 2T_i + T_{i-1}}{\Delta x^2} & \text{对于 } i = 2, \dots, N-1, \ T_1 = 0, \ T_N = 1. \end{cases}$$

可以证明，该格式的离散解为：

$$T_i = \frac{\exp\left(\mathcal{P}e\frac{x_i}{L}\right) - 1}{\exp(\mathcal{P}e) - 1}$$

其中 $\mathcal{P}e$ 是佩克莱特数 $\mathcal{P}e = \frac{UL}{\kappa}$。就稳定性而言，局部佩克莱特数 $\mathcal{P}e_L$ 起着重要作用$^2$。其定义为：

$$\mathcal{P}e_L = \frac{|U|\Delta x}{\kappa}$$

注意，当 $\mathcal{P}e_L > 2$ 时，该解会变得振荡——这意味着它变得不稳定。因此，如果想继续使用中心格式，必须提高网格分辨率（即减小 $\Delta x$），直到局部佩克莱特数足够小。

#### 4.3.2 迎风格式

现在让我们看看中心格式使用的模板，如图 6 所示；它使用相邻单元 $i-1$ 和 $i+1$ 的信息来计算 $i$ 处的导数。

![](img/2347c40907c7ddacbe13a73429e9e4f7_22_0.png)

**图 6：** 中心格式的模板。

虽然这对于扩散项来说是合理的，因为它是各向同性的，但对于对流项则不然——对流项显然具有一个方向，由 $U$ 的符号决定。

> $^2$佩克莱特数是在特征长度（此处为网格间距 $\Delta x$）内对流通量与扩散通量的比值。

例如，正的 $U$ 将速度输运到域的右侧；因此，从风的方向（此处为左侧）获取信息来计算导数可能是有意义的。模板将类似于图 7。

![](img/2347c40907c7ddacbe13a73429e9e4f7_23_0.png)

这种技术称为迎风格式，它能够以降低精度为代价来稳定系统。

对流项变为：

$$\left(U\frac{\partial T}{\partial x}\right)_i \approx \begin{cases} U\frac{T_i - T_{i-1}}{x_i - x_{i-1}} & \text{如果 } U > 0, \ U\frac{T_{i+1} - T_i}{x_{i+1} - x_i} & \text{如果 } U < 0. \end{cases} \quad (43)$$

注意，该格式是一阶的，因为它依赖于向前或向后差分。从现在起，假设 $U > 0$；方程 (37) 给出的完整问题变为：

$$\begin{cases} U\frac{T_i - T_{i-1}}{h} = \kappa\frac{T_{i+1} - 2T_i + T_{i-1}}{h^2} & \text{对于 } i = 2, \dots, N-1, \ T_1 = 0, \ T_N = 1. \end{cases} \quad (44)$$

然而，对流项可以改写为：

$$U\frac{T_i - T_{i-1}}{h} = U\frac{T_{i+1} - T_{i-1}}{2h} - \frac{U\Delta x}{2}\frac{T_{i+1} - 2T_i + T_{i-1}}{h^2}, \quad (45)$$

也就是说，迎风对流项可以解释为中心对流项加上人工扩散项的和，因此方程 (45) 给出的离散化问题变为：

$$\begin{cases} U\frac{T_{i+1} - T_{i-1}}{2h} = \kappa^*\frac{T_{i+1} - 2T_i + T_{i-1}}{h^2} & \text{对于 } i = 2, \dots, N-1, \ T_1 = 0, \ T_N = 1, \end{cases} \quad (46)$$

其中：

$$ \kappa^* = \kappa + \frac{U \Delta x}{2} = \kappa + \frac{\kappa \mathcal{P}e_L}{2} \qquad (47) $$

因此，迎风格式等价于一个具有修正扩散系数的中心格式（比较方程 (45) 和 (40)）；这种扩散系数的修正足以稳定问题。事实上，与方程 (46) 给出的修正问题相关的有效局部佩克莱特数 $\mathcal{P}e_L^*$ 始终小于 2：

$$ \mathcal{P}e_L^* = \frac{U \Delta x}{\kappa^*} = 2 \frac{\mathcal{P}e_L}{1 + \mathcal{P}e_L/2} \qquad (48) $$

总结一下，我们已经证明：

- 1. 对流项的中心格式是稳定的，当且仅当 $\mathcal{P}e_L < 2$；这也取决于网格分辨率。
- 2. 迎风格式等价于一个中心格式加上人工粘性项。
- 3. 人工粘性总能稳定问题，因为它将有效局部佩克莱特数 $\mathcal{P}e_L^*$ 降低到小于 2 的值。

#### 4.3.3 组装系数矩阵

现在让我们像处理简单扩散情况一样，得到一个待求解的线性系统。方程组 (37) 中的微分方程可以改写为离散形式：

$$ \mathbf{A}_{conv} \vec{T} + \mathbf{A}_{diff} \vec{T} = 0 \qquad (49) $$

其中 $\mathbf{A}_{diff}$ 与方程 (30) 中的完全相同，只是符号和一个乘法系数不同：

$$ \mathbf{A}_{diff} = \frac{\kappa}{(\Delta x)^2} \begin{bmatrix} \dots & & & & \ -1 & 2 & -1 & & \ & -1 & 2 & -1 & \ & & -1 & 2 & -1 \ & & & \ddots & \ddots & \ddots \ & & & & -1 & 2 & -1 \ & & & & & \dots \end{bmatrix} \qquad (50) $$

注意，对应于边界条件的行目前被有意省略了。至于对流矩阵，可以写成：

$$\mathbf{A}_{conv} = \left[ \begin{array}{ccccc} \dots & & & & \ A_W & A_P & A_E & & \ & A_W & A_P & A_E & \ & & \ddots & \ddots & \ddots \ & & & A_W & A_P & A_E \ & & & & \dots \end{array} \right].$$

其中系数 $A_W$、$A_P$ 和 $A_E$ 的值取决于所使用的离散化方案；对于中心格式，它们将是：

$$A_E = \frac{U}{2\Delta x}; \quad A_W = -\frac{U}{2\Delta x}; \quad A_P = -(A_E + A_W) = 0 \quad \text{中心格式},$$

而对于迎风格式：

$$A_E = \frac{\min(U, 0)}{\Delta x}; \quad A_W = -\frac{\max(U, 0)}{\Delta x}; \quad A_P = -(A_E + A_W) \quad \text{迎风格式}.$$

如果没有边界条件，可以写出一个系统 $\mathbf{A}\vec{T} = 0$，其中 $\mathbf{A} = \mathbf{A}_{conv} + \mathbf{A}_{diff}$；然而，该系统的第一行和最后一行需要修改以真正考虑边界值。这意味着最终的系统将是：

$$\mathbf{A}\vec{T} = \vec{b},$$

其中向量 $\vec{b}$ 除了第一个和最后一个元素外，其余全为零。

### 4.4 练习：定常对流-扩散问题

- 1. 用 Python 实现一个对流扩散问题的求解器，具有狄利克雷边界条件 $T_{left}$ 和 $T_{right}$。用户应能指定网格点数 $N$、域长度 $L$、佩克莱特数 $\mathcal{P}e = \frac{LU}{\kappa}$（这决定了对流速度 $U$）、$T_{left}$ 和 $T_{right}$ 的值，以及对流项是使用中心格式还是迎风格式。
- 2. 对于练习的求解，使用以下值：$T_{left} = 0$、$T_{right} = 10$、$L = 10$ 和 $\kappa = 10$。
- 3. 将求解器与解析解进行比较

$$T(x) = T_{left} + \frac{\exp(\mathcal{P}e \, x/L) - 1}{\exp(\mathcal{P}e) - 1} (T_{right} - T_{left}).$$

- 4. 比较使用 5、11、50 和 51 个节点时，分别采用中心差分和迎风方法处理对流项所获得的结果。即总共进行八次模拟。
- 5. 计算局部误差 $\epsilon_i$ 和全局误差 $\epsilon_{mean}$，并将不同模拟的总误差绘制在 $\epsilon_{mean}, N$ 图中。
- 6. 为什么迎风差分的结果具有强烈的扩散性？注意：考虑向前差商关于误差项的泰勒级数：

$$U\frac{\partial T}{\partial x} = U\frac{T_{i+1} - T_i}{\Delta x} - \underbrace{U\frac{\Delta x}{2} \frac{d^2T}{dx^2}\bigg|_{x_i}}_{\epsilon_{conv. \text{ } upwind}} .$$

## 5 非定常流动问题

到目前为止，只处理了定常的，即与时间无关的流动问题。在非定常问题中，解随时间变化；例如，想想卡门涡街。微分方程扩展了对时间的依赖性，即引入了另一个坐标方向：时间 $t$。空间坐标和时间坐标之间的主要区别在于作用方向：空间中任何一点的力都可以影响不可压缩流体在任何地方的流动（椭圆型问题），而某一时刻的力效应只影响流动的未来发展。因此，它对流动没有追溯影响。因此，非定常流动问题是抛物型的。定常流动问题是边值问题，即解仅取决于边界条件。相反，非定常流动问题取决于边界条件和流动区域内的初始值$^3$。下面以不可压缩二维 $(x, y)$ 流动的非定常能量方程为例：

$$\frac{\partial T}{\partial t} = -U \frac{\partial T}{\partial x} - V \frac{\partial T}{\partial y} + \kappa \left( \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} \right) = R(T), \quad (57)$$

其中 $U$ 和 $V$ 是恒定速度。所有空间导数项在右侧汇总为 $T$ 的一个算子 $R$。非定常方法需要一个合理的初始条件——即一个描述未知量在整个区域上初始状态的函数；对于传热问题，一个满足边界条件的等温温度分布可以作为一个例子。然后，从初始条件开始，计算未知函数在给定时刻集合上的进一步时间发展。

我们将时间轴划分为等间距的时间间隔 $\Delta t$，并使用 $n$ 作为时间索引，如图 8 所示。这样，我们将连续的时间和空间离散化为离散的时间点和空间点。作为一般约定，对于位置 $x = x_i$ 和时间步 $t = t_n$ 处的未知变量 $T$，我们引入以下符号：

$$T_i^n = T(x_i, t^n). \quad (58)$$

在下文中，我们通过在不同时间点对方程 (57) 进行求值——并相应地进行离散化，来引入不同的时间积分格式。

![](img/2347c40907c7ddacbe13a73429e9e4f7_27_0.png)

$^3$ 不过，有人可能会认为初始条件也是时空域上的边界条件。

### 5.1 显式欧拉法

**图 9：** 使用不同时间积分方案对时间间隔 $\Delta t$ 内的 $T(t)$ 进行时间积分的近似。左：显式欧拉法；中：隐式欧拉法；右：Crank-Nicolson 法。

例如，方程 (57) 可以在时间 $t^n$ 处求值；此时，时间导数 $(\partial T/\partial t)^n$ 用前向有限差分近似。微分方程的右端项 $R$ 由前一时间步的函数值 $T(t^n)$ 确定，这些值假定为已知。由此得到：

$$\left.\frac{\partial T}{\partial t}\right|_i^n \approx \frac{T_i^{n+1} - T_i^n}{\Delta t} = R(T^n). \qquad (59)$$

该方案如图 9 左侧所示，被称为显式欧拉法。前向有限差分的截断误差在时间上是一阶的（$\mathcal{O}(\Delta t)$）。将其应用于对流扩散方程 (57) 的一维形式，并对空间导数使用中心有限差分，可得（对于 $2 \le i \le N-1$）：

$$\frac{T_i^{n+1} - T_i^n}{\Delta t} \doteq -U \frac{T_{i+1}^n - T_{i-1}^n}{2\Delta x} + \kappa \frac{T_{i-1}^n - 2T_i^n + T_{i+1}^n}{(\Delta x)^2} = R(T_i^n, T_{i+1}^n, T_{i-1}^n). \qquad (60)$$

前一时间步的温度值 $T^n$ 被代入右端算子 $R$。因此，温度值 $T_i^{n+1}$ 受前一时间步的值 $T_i^n$、$T_{i-1}^n$ 和 $T_{i+1}^n$ 的影响，这在图 10 左侧有所表示。

将方程 (60) 用矩阵-向量表示法表示，其中 $\mathbf{D}^{(1)}$ 和 $\mathbf{D}^{(2)}$ 分别是用于一阶和二阶导数的微分矩阵，得到：

$$\vec{T}^{n+1} = \Delta t \left( -U \mathbf{D}^{(1)} + \kappa \mathbf{D}^{(2)} \right) \vec{T}^n + \vec{T}^n. \qquad (61)$$

括号内的矩阵之和可以合并为一个矩阵 $\mathbf{B}$：

$$\mathbf{B} = -U \mathbf{D}^{(1)} + \kappa \mathbf{D}^{(2)}, \qquad (62)$$

**图 10：** 不同时间积分方案中，空间中心差分对应的空间和时间影响域，从左到右依次为：显式欧拉法、隐式欧拉法和 Crank-Nicholson 法。

从而得到方程：

$$\vec{T}^{n+1} = \Delta t \mathbf{B} \vec{T}^{n} + \vec{T}^{n}. \tag{63}$$

因此，为了获得新时间步的值 $\vec{T}^{n+1}$，我们需要将前一时间步的值 $\vec{T}^{n}$ 加上矩阵-向量乘积 $\Delta t \mathbf{B} \vec{T}^{n}$。

我们可以用指标表示法将矩阵-向量乘积表示为：

$$T_i^{n+1} = \Delta t \left[ \left( \frac{\kappa}{(\Delta x)^2} - \frac{U}{2\Delta x} \right) T_{i+1}^n - \frac{2\kappa}{(\Delta x)^2} T_i^n + \left( \frac{\kappa}{(\Delta x)^2} + \frac{U}{2\Delta x} \right) T_{i-1}^n \right] + T_i^n. \tag{64}$$

矩阵 $\mathbf{B}$ 的系数可以总结为：

$$B_W = \frac{\kappa}{(\Delta x)^2} + \frac{U}{2\Delta x}; \quad B_P = -\frac{2\kappa}{(\Delta x)^2}; \quad B_E = \frac{\kappa}{(\Delta x)^2} - \frac{U}{2\Delta x}, \tag{65}$$

因此，矩阵-向量乘积采用以下形式：

$$\Delta t \mathbf{B} \vec{T}^n = \Delta t \begin{bmatrix} ? & ? & & & \\ & \ddots & \ddots & & \\ & & \ddots & \ddots & \\ & & B_W & B_P & B_E \\ & & & \ddots & \ddots \\ & & & & ? & ? \end{bmatrix} \begin{pmatrix} T_1^n \\ \vdots \\ T_{i-1}^n \\ T_i^n \\ T_{i+1}^n \\ \vdots \\ T_N^n \end{pmatrix}. \tag{66}$$

系数矩阵 $\mathbf{B}$ 中的问号表示边界条件的指定，这取决于所考虑的流动情况。

### 5.2 稳定性

如果一个方法对小扰动不敏感，则称其为稳定的。这意味着小扰动，例如初始条件中的噪声，在应用时间积分方案时不会发散：误差在时间上保持有界。

库朗-弗里德里希-勒维数（称为 CFL 数或库朗数）在数值计算中用于评估具有对流项的时间相关偏微分方程的稳定性。方程 (57) 的对流项以速度 $C_{physical} = |U|$ 在空间和时间上传输信息，其中 $U$ 确实是对流速度。数值方案也可以被简单地认为具有信息传播速度，由 $C_{numerical} = \Delta x / \Delta t$ 给出。CFL 数表示这两个量之间的比率：

$$CFL = \frac{C_{physical}}{C_{numerical}} = \frac{|U|}{\frac{\Delta x}{\Delta t}}. \tag{67}$$

除非 CFL 保持在阈值 $CFL_{crit.}$ 以下，否则该方案不可能稳定；对于方程 (60) 中使用空间中心差分的显式欧拉法，临界 CFL 数为 $CFL_{crit.} = 1$。

另一个稳定性判据由方程 (57) 中扩散项的存在给出：扩散不应传播信息过快，以至于方案无法跟上。该判据用一个数 $\sigma$ 表示，称为数值扩散数或数值傅里叶数，其定义为：

$$\sigma = \frac{\kappa \Delta t}{\Delta x^2}. \tag{68}$$

对于使用空间中心差分的显式欧拉法，时间积分保持稳定的必要条件是 $\sigma \leq \sigma_{crit.} = 0.5$。

CFL 数和数值傅里叶数的判据都可以重新表述，例如，以获得时间步长值的上限。对于傅里叶数的情况：

$$\Delta t \leq \frac{1}{2} \frac{\Delta x^2}{\kappa}; \tag{69}$$

对于 CFL 也可以写出类似的条件。两者都需要满足才能保持稳定性。

一般来说，临界 CFL 数和扩散数取决于所使用的时间积分方案、空间离散化、空间导数的近似以及流动特性。

### 5.3 隐式欧拉法

或者，方程 (57) 可以在 $t^{n+1}$ 处求值；此时，时间导数在时间上向后求值（相对于 $t^{n+1}$）。

$$\left. \frac{\partial T}{\partial t} \right|_i^{n+1} \approx \frac{T_i^{n+1} - T_i^n}{\Delta t} = R(T^{n+1}) \tag{70}$$

这就是隐式欧拉法，它在时间上也是一阶的。使用这种方法，每个时间步都必须求解一个线性方程组，因为右端项也包含下一时间步 $n + 1$ 的未知值 $T^{n+1}$。将此方案应用于方程 (60) 中的对流扩散方程，得到：

$$\frac{T_i^{n+1} - T_i^n}{\Delta t} \stackrel{!}{=} -U \frac{T_{i+1}^{n+1} - T_{i-1}^{n+1}}{2\Delta x} + \kappa \frac{T_{i-1}^{n+1} - 2T_i^{n+1} + T_{i+1}^{n+1}}{(\Delta x)^2} = R(T_i^{n+1}, T_{i+1}^{n+1}, T_{i-1}^{n+1}). \quad (71)$$

对于隐式欧拉法，温度值 $T_i^{n+1}$ 受值 $T_i^n$、$T_{i-1}^{n+1}$ 和 $T_{i+1}^{n+1}$ 的影响。这在图 10 的中间图像中显示。

方程 (71) 用矩阵-向量表示法表示为：

$$\vec{T}^{n+1} = \Delta t \left( -U \mathbf{D}^{(1)} + \kappa \mathbf{D}^{(2)} \right) \vec{T}^{n+1} + \vec{T}^n, \quad (72)$$

将未知向量 $\vec{T}^{n+1}$ 移到左边，并引入第 5.1 节的系数矩阵 $\mathbf{B}$，得到：

$$\vec{T}^{n+1} = \Delta t \mathbf{B} \vec{T}^{n+1} + \vec{T}^n \quad (73)$$
$$(\mathbf{I} - \Delta t \mathbf{B}) \vec{T}^{n+1} = \vec{T}^n, \quad (74)$$

其中 $\mathbf{I}$ 是单位矩阵。矩阵之和可以合并为一个系数矩阵 $\mathbf{A}$：

$$\mathbf{A} \vec{T}^{n+1} = \vec{T}^n. \quad (75)$$

现在很明显，对于隐式欧拉法，我们必须求解一个线性方程组，以确定下一时间步的未知值 $\vec{T}^{n+1}$。由于我们必须求解一个线性方程组，该方法的数值计算量显著高于显式欧拉法。然而，与显式欧拉法不同，隐式欧拉法是无条件稳定的。

将方程 (75) 用指标表示法表示，得到：

$$\left( \frac{U \Delta t}{\Delta x} - \frac{\kappa \Delta t}{(\Delta x)^2} \right) T_{i+1}^{n+1} + \left( 1 + \frac{2\kappa \Delta t}{(\Delta x)^2} \right) T_i^{n+1} - \left( \frac{U \Delta t}{\Delta x} + \frac{\kappa \Delta t}{(\Delta x)^2} \right) T_{i-1}^{n+1} = T_i^n. \quad (76)$$

因此，系数矩阵 $\mathbf{A}$ 由下式给出：

$$\mathbf{A} = \begin{bmatrix} ? & ? & & & \\ \ddots & \ddots & \ddots & & \\ & A_W & A_P & A_E & \\ & & \ddots & \ddots & \ddots \\ & & & ? & ? \end{bmatrix}, \quad (77)$$其系数为

$$A_W = \frac{U \Delta t}{\Delta x} - \frac{\kappa \Delta t}{(\Delta x)^2}; \quad A_P = 1 + \frac{2\kappa \Delta t}{(\Delta x)^2}; \quad A_E = \frac{U \Delta t}{\Delta x} - \frac{\kappa \Delta t}{(\Delta x)^2}. \tag{78}$$

### 5.4 克兰克-尼科尔森方法

对于克兰克-尼科尔森方法，用于时间导数的有限差分形式可能看起来相同；然而，其右端项是在时间 $t^{n+0.5}$ 处计算的。这意味着该导数实际上是在 $t^{n+0.5}$ 处计算的中心差分：

$$\left. \frac{\partial T}{\partial t} \right|_i^{n+0.5} = \frac{T_i^{n+1} - T_i^n}{2\Delta t/2} + O(\Delta t^2) = R(\vec{T}^{n+0.5}). \tag{79}$$

右端项通过时间点 $n$ 和 $n+1$ 之间的算术平均来近似，如右图（图10）所示：

$$\frac{T_i^{n+1} - T_i^n}{\Delta t} = R(\vec{T}^{n+0.5}) = \frac{1}{2} \left( R(\vec{T}^{n+1}) + R(\vec{T}^n) \right). \tag{80}$$

该方法形式上源于隐式欧拉法和显式欧拉法的平均；它是隐式的，并且具有二阶精度。因此，在此方法中，函数值 $T_i^{n+1}$ 是从 $T_i^n$、$T_{i-1}^{n+1}$、$T_{i+1}^{n+1}$、$T_{i-1}^n$ 和 $T_{i+1}^n$ 计算得出的。

将克兰克-尼科尔森方法应用于方程 (57)，使用方程 (62) 中系数矩阵 $\mathbf{B}$ 的定义，并用矩阵向量符号表示，可得

$$\vec{T}^{n+1} - \vec{T}^n = \frac{1}{2} \Delta t \left( \mathbf{B} \vec{T}^{n+1} + \mathbf{B} \vec{T}^n \right) \tag{81}$$

$$\left( \mathbf{I} - \frac{1}{2} \Delta t \mathbf{B} \right) \vec{T}^{n+1} = \left( \mathbf{I} + \frac{1}{2} \Delta t \mathbf{B} \right) \vec{T}^n. \tag{82}$$

这样，我们同样需要求解一个线性方程组，但与隐式欧拉法不同的是，我们需要对右端项执行矩阵向量乘法。

### 5.5 时间离散化的一般形式

上述三种时间步进方法可以通过引入参数 $\theta$ 转换为一般形式：

$$\frac{T_i^{n+1} - T_i^n}{\Delta t} = \theta \cdot R(T^{n+1}) + (1 - \theta) \cdot R(T^n). \tag{83}$$

当 $\theta = 0$ 时，得到显式欧拉法；当 $\theta = 1$ 时，得到隐式欧拉法；当 $\theta = 0.5$ 时，得到克兰克-尼科尔森方法。通过这种方法，求解器可以针对不同的时间积分方法进行通用化；这种格式通常称为 $\theta$-方法。所有 $\theta$-方法都是一阶的，除了 $\theta = 0.5$（即克兰克-尼科尔森法）；除了 $\theta = 0$ 之外，所有方法都是隐式的。

这种一般形式可以写成矩阵向量符号，类似于克兰克-尼科尔森方法中方程 (82) 的推导。最终结果为

$$(\mathbf{I} - \Delta t \theta \mathbf{B}) \vec{T}^{n+1} = (\mathbf{I} + \Delta t (1 - \theta) \mathbf{B}) \vec{T}^n. \quad (84)$$

### 5.6 练习

#### 5.6.1 非定常对流扩散方程

在以下任务中，我们考虑一维非定常温度方程，

$$\frac{\partial T}{\partial t} = -U \frac{\partial T}{\partial x} + \kappa \frac{\partial^2 T}{\partial x^2}, \quad (85)$$

并附加狄利克雷边界条件：

$$\begin{cases} T(x = 0, t) = 0, \\ T(x = L, t) = 1. \end{cases} \quad (86)$$

该方程通过显式欧拉法求解，空间导数用中心有限差分近似。定义域 $x \in [0, L]$，域长 $L = 1$，用 200 个网格点进行离散。温度的初始条件为 $T(x, t = 0) = 0$，但在右端点 $T(x = L, t = 0) = 1$，以满足边界条件。

1. 主要目标是使用显式欧拉格式编写一个求解非定常温度方程的求解器。为了构建你的求解器，请熟悉第 5.1 节中矩阵向量符号的推导，并弄清楚哪些矩阵和向量可以重用，哪些需要在每个时间步更新；不要忘记边界条件。使用时间步长 $\Delta t = 0.0005$，参数 $Pe = 5$ 和 $\kappa = 0.1$。

    由于我们将要对绘图进行动画处理，请遵循以下说明：

    - 分配所有需要的矩阵和向量。*提示：为了计算 $\theta$-方法的时间导数，你需要在内存中存储多少个场？*
    - 使用与非定常问题相同的空间离散化计算稳态解。这将用于验证你的代码。
    - 绘制稳态解和初始条件；**重要**的是，初始条件应按如下方式绘制：

        ```python
        fig, ax = plt.subplots()
        # 如何绘制稳态解无关紧要
        curve = ax.plot(x, initial_condition) # 这很重要
        ```

        其中 `plt` 是 `matplotlib.pyplot` 的缩写，因此需要通过 `import matplotlib.pyplot as plt` 导入。如果你知道自己在做什么，这里重要的部分是变量 `curve` 的分配。

    - 定义一个函数 `time_step(ii)`，它**只接受一个**参数 `ii`；这个参数实际上**从未被使用**。此函数计算一个时间步，即根据当前内存中的场计算下一个时间步的场。新场计算完成后，当前存储在内存中的场会被更新（即新场成为当前场）。

        注意 `time_step(ii)` 具有固定的输入和输出；因此，你不能传递所需的参数。假设你想在函数内部使用数组 `current_field`——换句话说，你有类似这样的代码：

        ```python
        # current_field 在这里定义，
        # 在函数外部
        current_field = np.ones(...)

        def time_step(ii):
            # 你想在这里使用 current_field，
            # 在函数内部
        ```

        在不改变任何内容的情况下，你可以*读取* `current_field` 的内容：

        ```python
        current_field = np.ones(...)

        def time_step(ii):
            print(current_field[0])
        ```

        然而，如果你还想*写入*该数组，则需要使用关键字 `global`，否则 `current_field` 将成为局限于 `time_step` 方法作用域的新变量：

        ```python
        current_field = np.ones(...)

        def time_step(ii):
            global current_field
            # 现在你可以写入 current_field 了
            current_field[0] = 'some value'
        ```

    - 现在是棘手的部分：在返回之前，`time_step(ii)` 应更新变量 `curve` 中绘制的数组，然后返回 `curve` 本身。这通过以下代码片段完成：

        ```python
        curve[0].set_ydata(current_field)
        return curve
        ```

        其中 `current_field` 是新计算的场。这种特定结构是我们将用于创建动画的函数所需要的。

    - 现在，让我们为一切添加动画！我们将使用一个名为 `FuncAnimation` 的包。确保在脚本开头包含以下代码：

        ```python
        from matplotlib.animation import FuncAnimation
        ```

        然后，仍然在开头：

        ```python
        %matplotlib notebook
        ```

        这基本上导入了所需的包并预配置了 matplotlib 以按预期工作。现在，在代码的最末尾添加：

        ```python
        animation = FuncAnimation(fig, func=time_step)
        ```

        这既在时间上演进解，又对其进行动画处理；它在某种程度上等同于以下代码：

        ```python
        while True:
            time = t0 + delta_t
            time_step(time)
            # 对解进行动画处理的代码
        ```

        你可以尝试 FuncAnimation 的可选参数（在 matplotlib 文档中查看它们）；例如，你可以使用参数 `interval=5` 将每个新场显示的时间间隔（换句话说，帧率）更改为 5 毫秒。

    - 运行求解器并检查它是否收敛到稳态解。

2. 使用时间离散化的一般 $\theta$-形式扩展求解器，参见第 5.5 节。用户应能从三种不同方法中进行选择。

    - 保持与之前相同的 $\Delta x$ 和 $\Delta t$；评估求解器对于不同 $\theta$ 值收敛到稳态解的情况。
    - 现在，再次选择前向欧拉格式（$\theta = 0$）；将 $\Delta t$ 增加到 0.005。CFL 值是多少？它高于还是低于稳定性阈值？系统是否稳定？为什么？
    - 现在设置 $\Delta t = 0.1$ 并使用后向欧拉格式；非定常问题需要多长时间才能收敛到稳态？

#### 5.6.2 周期性边界条件

1. 从上一个练习的求解器开始，以用户友好的方式应用周期性边界条件。

2. 研究佩克莱数 $Pe = 5$（如前）和 $Pe = 150$ 时的方程。

#### 5.6.3 具有周期性边界条件的非定常对流方程

接下来，我们将研究纯平流方程：

$$\frac{\partial T}{\partial t} = -U \frac{\partial T}{\partial x}.$$

因此，该方程没有扩散项：$\kappa = 0$。

1.  修改之前的求解器，以求解以下初始温度分布的问题：

    $$T(x) = 16x^2(L-x)^2/L^4.$$

    使用周期性边界条件和 $\theta = 1$（欧拉隐式）。使用欧拉隐式时不应出现稳定性问题。

    - 如果你的代码运行正常，切换到欧拉显式（$\theta = 0$）。结合欧拉显式和空间中心差分的格式被称为 *FTCS*（时间前向，空间中心）。
    - 使用 FTCS 时，采用与之前练习相同的 $\Delta x$ 和 $U$。将时间步长设置为 $\Delta t = 0.001$；将解至少演化到 $t = 1$。会发生什么？CFL 数的值是多少？
    - 事实证明，对于纯输运方程，*FTCS* 是无条件**不稳定**的。

2.  在每个时间步，计算精确的解析解并将其添加到动画中。*提示：在每个时间步，精确解与初始解类似，只是发生了平移。注意区域的周期性：你不能简单地平移解！NumPy 函数 `np.roll` 可能会有所帮助。*

3.  使用迎风格式近似对流项来计算解。将解添加到动画中，以便动画同时显示精确解以及使用中心差分和迎风差分计算的解。

4.  现在切换到 Crank-Nicolson 时间积分格式（$\theta = 0.5$）并增加时间步长（例如，使用 $\Delta t = 0.01$）。你注意到了什么？

    - 由于没有物理扩散发生，所有的扩散或色散效应都是数值性的。
    - 一般来说，空间阶数为奇数的方法（如迎风，$1^{st}$ 阶）会引入数值扩散；另一方面，阶数为偶数的方法（如中心差分，$2^{nd}$ 阶）会引入色散。

5.  随着 CFL 数的增加，数值误差是变小还是变大？

## 6 二维流动问题

在本章中，我们将探讨二维问题；虽然在理论方面没有引入实质性新主题，但第二个空间维度将在数据存储方式方面引入复杂性。因此，我们将展示如何做到这一点，并快速介绍一些关于矩阵和内存的技术细节。

### 6.1 势流理论

不可压缩欧拉方程用于模拟无粘、不可压缩流动；对于二维问题的动量守恒，它们表示为：

$$u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} = -\frac{1}{\rho}\frac{\partial p}{\partial x},$$
$$u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} = -\frac{1}{\rho}\frac{\partial p}{\partial y},$$
(89)

而连续性方程为：

$$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0.$$
(90)

这里的未知数 $u$ 和 $v$ 分别表示两个空间方向 $x$ 和 $y$ 上的速度分量。压力（它不过是一个拉格朗日乘子）用 $p$ 表示。

在势流理论中，假设速度 $\vec{u} = (u, v)^T$ 是一个标量量——势 $\phi$ 的梯度。这导致：

$$u = \frac{\partial \phi}{\partial x} \quad \text{and} \quad v = \frac{\partial \phi}{\partial y}.$$
(91)

注意，这样的假设自动意味着速度场是无旋的，即：$\nabla \times \vec{u} = 0$（由于二阶导数的对称性）。因此，二维连续性方程可以写为：

$$\frac{\partial^2 \phi}{\partial x^2} + \frac{\partial^2 \phi}{\partial y^2} = \Delta \phi = 0.$$
(92)

这个方程，结合适当的边界条件，可以直接求解势 $\phi$；然后可以从动量方程 (89) 中恢复压力场（或者实际上是其梯度）。至于边界条件，由于忽略了粘性效应，在壁面上仅施加不可渗透性条件（而不是无滑移条件）：

$$\nabla \phi \cdot \vec{n} = \vec{u} \cdot \vec{n} = 0 \quad \text{at the wall},$$
(93)

其中 $\vec{n}$ 是壁面的法向量；按照惯例定义为指向区域外部。这是势 $\phi$ 的诺伊曼条件；而在入口处则提供狄利克雷条件。例如，为了指定自由流条件，可以使用：

$$\phi(x, y) = u_{\infty}x + v_{\infty}y \quad \text{at the inflow} \tag{94}$$

这等价于：

$$\vec{u} = (u_{\infty}, v_{\infty})^T \quad \text{at the inflow.} \tag{95}$$

注意 $\phi$ 的边界条件对 $(x, y)$ 的依赖性。势解的一个最终性质是 $\phi$ 的等值线——即 $\phi = const.$ 的曲线——与流线正交；这对于后处理和避免速度场积分可能很有用。

### 6.2 二维拉普拉斯方程的数值解

接下来，我们考虑势形式的不可压缩欧拉方程（其形式为二维拉普拉斯方程）：

$$\Delta \phi = 0 \tag{96}$$

在矩形区域 $\mathcal{D}$ 上，边界条件为

$$\begin{cases} \nabla \phi \cdot \vec{n} = 0 & \text{on } \partial \mathcal{D}_N, \\ \phi(x, y) = u_{\infty}x + v_{\infty}y & \text{on } \partial \mathcal{D}_D, \end{cases} \tag{97}$$

其中区域的边界 $\partial \mathcal{D}$ 被分为施加诺伊曼条件（不可渗透性）的子集 $\partial \mathcal{D}_N$ 和施加狄利克雷（入口）条件的子集 $\partial \mathcal{D}_D$。假设 $\partial \mathcal{D}_N$ 和 $\partial \mathcal{D}_D$ 是已知的。

与往常一样，第一步是区域的离散化。这是通过笛卡尔等间距网格（两个方向的间距分别为 $\Delta x$ 和 $\Delta y$）完成的，如图 12 所示；设 $N_x$ 和 $N_y$ 为每个方向上的点数，因此网格点总数为 $N_x \cdot N_y$。

接下来，对方程进行离散化；它在给定点 $(P)$ 处求值，空间导数用相对于东 $(E)$、西 $(W)$、北 $(N)$ 和南 $(S)$ 点的中心有限差分近似：

$$\frac{(\phi_W - 2\phi_P + \phi_E)}{(\Delta x)^2} + \frac{(\phi_S - 2\phi_P + \phi_N)}{(\Delta y)^2} = 0. \tag{98}$$

这种用基本方向（北、西、南、东）引用相邻点的方式被称为*罗盘表示法*，在图 11 中有更清楚的说明。

![](img/2347c40907c7ddacbe13a73429e9e4f7_39_0.png)

**图 11：** 用于识别点 $P$ 邻居的罗盘表示法示意图。

因此，这个问题再次导致一个线性系统，因为方程 (98) 对未知数是线性的；这意味着可以将其转化为矩阵求逆问题，形式为

$$\mathbf{A}\vec{f} = \vec{b}, \tag{99}$$

就像之前的问题一样。然而，这需要将离散化的势写成向量 $\vec{f}$，这并非易事：未知数 $\phi$ 确实是二维的，因此将其存储为条目 $\phi_{ij}$ 的矩阵是自然的，使得每个条目 $(i, j)$ 对应网格上的一个点：

$$\phi_{ij} = \phi(x_i, y_j). \tag{100}$$

现在，为了得到如方程 (99) 所示的公式，我们必须将每个 $\phi_{ij}$ 唯一地映射到 $\vec{f}$ 的一个条目 $f_k$；因此，$\vec{f}$ 的大小将为 $N_x \cdot N_y$。这将按如下方式执行：起点（$k = 1$）是西南角；从那里开始，随着 $k$ 的增加向北移动（增加 $j$），直到达到北边界（$j = N_y$）。然后将 $i$ 增加一并将 $j$ 重置为 $j = 1$，这意味着跳到位于初始点东侧的南边界上的点。重复此过程，直到覆盖整个网格。在过程结束时，向量 $\vec{f}$ 将如下所示：

$$\vec{f} = \begin{pmatrix} \vdots \\ \phi_{i,j-1} \\ \phi_{i,j} \\ \phi_{i,j+1} \\ \vdots \\ \phi_{i+1,j-1} \\ \phi_{i+1,j} \\ \phi_{i+1,j+1} \\ \vdots \end{pmatrix}. \tag{101}$$

图 12 在 $N_y = 5$ 的网格上展示了这一点；这里，$\phi_{1,1}$ 将对应于向量的第一个条目 $f_1$，而 $\phi_{3,2}$ 将对应于 $f_{12}$。表 1 提供了从罗盘表示法到网格位置 $i, j$ 和向量位置 $k$ 的便捷转换。

### 6.2 二维拉普拉斯方程的数值解

![](img/2347c40907c7ddacbe13a73429e9e4f7_40_0.png)

**图 12：** 用于系数矩阵的替代数值网格及索引。黑色圆圈表示边界网格点，白色圆圈表示内部网格点。每个方向上的网格点数分别为 $n_x = 7$ 和 $n_y = 5$。

| 网格位置 | 罗盘表示法 | 向量位置 |
| :--- | :---: | :---: |
| i, j | P | $l = in_y + j$ |
| i-1, j | W | $l - n_y$ |
| i, j-1 | S | $l - 1$ |
| i, j+1 | N | $l + 1$ |
| i+1, j | E | $l + n_y$ |

**表 1：** 线性方程组向量和系数矩阵的网格表示法到一维内存表示法的转换。

最终，在边界条件的帮助下，可以得到如下形式的系统

![](img/2347c40907c7ddacbe13a73429e9e4f7_41_0.png)

其中，暂且不考虑对应边界条件的第一行和最后一行，系数矩阵 **A** 的每一行在对角线上有系数 $A_P$，在对角线前后紧邻位置分别是 $A_S$ 和 $A_N$，在对应西边和东边相邻点的索引位置分别是 $A_W$ 和 $A_E$。

#### 6.2.1 系数矩阵的稀疏性

先前得到的系数矩阵 **A** 将是一个稀疏矩阵，这意味着其大部分元素为零；特别地，该矩阵具有带状对角结构。事实上，对于不对应边界条件的给定行，只有5个元素非零——即对应对角线条目的元素，以及北、南、西、东方向的元素。由于矩阵相当大（维度为 $N_yN_x \times N_yN_x$），只存储少数非零元素而非完整矩阵将非常高效：这将需要在内存中只存储 $5N_yN_x$ 个变量，外加一个转换表来恢复这些变量在实际矩阵中的位置。实践中有很多方法可以实现这一点；两个常见的例子是 *CSC* 和 *CSR* 格式。两者都可以通过 Python 包 *Scipy* 使用。

此外，矩阵的稀疏性影响求解过程。一些算法的创建旨在加速稀疏矩阵的求逆；矩阵的结构（带状、对称等）也影响算法的选择。例如，托马斯算法可用于快速求解矩阵为三对角的线性系统。虽然很容易做出有根据的猜测，但很难先验地确定哪种算法对给定问题最快；矩阵形状和大小的不同组合可能导致不同的求解成本。因此，基准测试是可行的方法。

$^4$对于笛卡尔网格的特殊情况，**A** 也可以存储为四维矩阵 $N_x \times N_y \times N_x \times N_y$。这对于一般网格是不可能的，因此为了练习，矩阵被重塑了。

### 6.2 二维拉普拉斯方程的数值解

![](img/2347c40907c7ddacbe13a73429e9e4f7_42_0.png)

#### 6.2.2 多维数组在内存中如何存储？

由于计算机的内存可以有效地视为一维数组（即向量），因此不可能将多维数组原样存储。每种编程语言隐式做的是将多维数组的索引映射到一维数组——类似于我们在6.2节中所做的。在 Python⁵ 中——就像在许多其他语言（如 C）中一样——最后一个索引在内存中变化最快；这意味着，给定一个通用的三维数组 `array`，并将其元素表示为

```
array[i,j,k] # 这是伪代码
```

Python 将从 `array[0,0,0]` 开始在内存中存储它，直到找到索引 $k$ 的最大值 $k_{max}$，即 `array[0,0,kmax]`。然后，索引 $j$ 增加1，$k$ 重置为0；接着，$k$ 再次增加到 $k_{max}$，过程重复。当 $j$ 也达到最大值时，索引 $i$ 增加1，其右侧的所有索引重置为0。

对于对应矩阵的二维数组 `array[i,j]`，这意味着每个第 $i$ 行 `array[i,:]` 作为内存中的连续部分保存，如图13所示。

这有一个非常实际的效果：按行访问矩阵比按列更快。在这方面，尝试比较以下代码的执行时间：

```
array = np.random.rand(Nx,Ny)

for i in range(Nx):
    for j in range(Ny):
        print(array[i,j])
```

![](img/2347c40907c7ddacbe13a73429e9e4f7_43_0.png)

它逐行打印，而

```
for j in range(Ny):
    for i in range(Nx):
        print(array[i,j])
```

它连续打印矩阵的列。

#### 是否总是需要将变量显式存储为向量？

当不需要求解线性系统时，例如使用显式时间推进方案求解非定常问题时，不一定需要将变量存储为数组。练习6.3.3就是这种情况。但是，请记住，矩阵在计算机内存中表示为一维向量——正如刚才解释的那样。

### 6.3 练习

#### 6.3.1 二维定常势流：拉普拉斯方程

在下文中，我们考虑一个具有一个入口和出口的二维矩形容器内的势流，如图14所示。关于边界，对壁面使用诺伊曼边界条件 $\frac{\partial \phi}{\partial n} = 0$，入口 $\frac{\partial \phi}{\partial n} = -C$，出口 $\frac{\partial \phi}{\partial n} = C$。例如，选择 $C = 1$。注意，法向导数用一阶有限差分近似，可以写成

$$\frac{\partial \phi}{\partial n} \approx \frac{\phi_{out} - \phi_{in}}{\Delta n} = 0, \quad (103)$$

其中下标 *in* 和 *out* 表示位于边界法线方向上的两个点，*out* 是最外侧的点（因此在边界上），*in* 是域内的点；$\Delta n$ 由 $\Delta x$ 或 $\Delta y$ 给出，取决于法线的方向。对于位于角落的点，它们从不被任何模板使用。因此，它们可以从变量集中消除，或者可以设置为与边界上相邻点相同的值。

由于未指定狄利克雷条件，需要势 $\phi$ 的参考值。因此，必须提供内部网格点 $P(i, j)$ 处势的参考值 $\phi_{ref}$。例如，选择 $\phi_{ref} = 100$。这意味着系数矩阵 $\mathbf{A}$ 的相应行 $(i - 1) \cdot n_y + j$ 只有一个条目 $A((i - 1) \cdot n_y + j), (i - 1) \cdot n_y + j) = 1$；对于已知项，分配 $b((i - 1) \cdot n_y + j) = \phi_{ref}$。

首先，我们需要处理问题的几何形状。编写一个名为 `rectangular_mesh` 的类，使得：

1.  构造函数接受域尺寸 $L$ 和 $H$ 作为参数，以及每个方向上的点数 $N_x$、$N_y$，并将它们保存为属性 lx、ly、nx、ny；
2.  构造函数生成对应于两个方向上网格点位置的向量（每个向量的长度为 $N_x$ 或 $N_y$），并将它们保存为属性 x、y；
3.  构造函数还计算网格间距，将其存储为属性 dx 和 dy；
4.  该类有一个方法 `get_mem_pos`，接受二维数组的索引 ix 和 iy 作为输入，返回对应于输入索引描述的点的内存位置的索引 ik（建议：参考表1，但**注意**：在 Python 中，索引从0开始！）；
5.  该类有一个方法 `get_mat_pos`，它是 `get_mem_pos` 的逆操作（接受 ik 作为输入并返回 ix、iy）；
6.  该类有一个方法 `get_compass`，它接受给定点的内存位置作为输入，并返回北、南、西、东方向相邻点的内存位置；
7.  该类有一个方法 `is_boundary`，接受给定点的内存位置作为输入，并返回一个字符串 `boundary`、两个整数 nout、nin 和一个浮点数 dn；
    - 如果点不在边界上，`boundary` 是空字符串 ('')，因此在 if 语句中使用时计算为 `False`（`if boundary: ...`）；
    - `boundary` 包含一个或多个字母，对应于点所在的边界——例如，如果点在北边界上，则 `boundary = 'n'`，如果在西北角，则 `boundary = 'nw'`；

##### 6.3.1 势流求解器

-   如果所考虑的点位于边界上，**nout** 和 **nin** 是用于计算法向导数的两个点的内存位置；
-   如果所考虑的点位于边界上，**dn** 在点位于东侧或西侧边界时为 $\Delta x$，在点位于北侧或南侧边界时为 $\Delta y$。

现在，我们已经创建了一个可用于任何矩形网格问题的通用类。然而，我们仍然缺少一些特定于问题的信息——即，入流和出流的位置。因此，创建 **rectangular_mesh** 的子类 **potential_mesh**，该子类仅添加一个方法 **is_inout**。该方法以给定点的内存位置和 **is_boundary** 在该点输出的字符串 **boundary** 作为输入；它返回一个字符串 **inout**，如果该点在入流处则等于 'in'，如果在出流处则等于 'out'，否则为空 ('')。

现在我们准备好为这里提出的问题编写求解器；使用罗盘表示法填充系数矩阵 $\mathbf{A}$ 和向量 $\vec{b}$。为此，遍历每个网格点并检查它是哪种类型的点（边界点、角点、内点、内部参考点）。如果它在边界上，则区分入口、出口和壁面点（北侧、南侧、东侧、西侧）以写出边界条件。$^6$

计算势函数并绘制它，以及流线和速度矢量。

##### 6.3.2 使用张量-矩阵乘法的替代解决方案

在代码中处理二维几何还有另一种方法。与其手动将网格转换为向量（和二维系数矩阵），你也可以将位置以及右端项存储为二维矩阵——至少对于笛卡尔网格的情况是如此。显然，在这种情况下，系数矩阵必须是一个四维矩阵（或四阶张量）。

虽然这乍一看可能很复杂，但它提供了一种更直观的编程问题的方式，并将繁重的索引工作留给了 NumPy。确实

> $^6$如果你熟悉面向对象编程，可以选择另一种方法。为 **BoundaryConditions** 创建一个类结构。让它们存储所需的信息（即，它们适用的点及其值）。这些类还有一个 **apply(self, A, b)** 方法，该方法接受解矩阵和右端向量，并将边界条件应用于两者。然后，首先为流体内部的所有点填充矩阵，然后应用问题给定的所有边界条件。为了进一步抽象，创建一个子类 **LineBoundaryCondition(BoundaryCondition)**，它存储一个 **primitive** 边界条件、一个起点和一个终点；它的 **apply** 将 **primitive** 应用于沿线的所有点。这将导致更多的代码，但也具有更高的抽象级别——允许你更改边界条件的拓扑结构而无需接触求解器。

### 6.3 练习

我们有

$$\mathbf{A}\mathbf{f} = \mathbf{b}, \quad \mathbf{A} \in \mathbb{R}^{N_x \times N_y \times N_x \times N_y}, \quad \mathbf{f}, \mathbf{b} \in \mathbb{R}^{N_x \times N_y} \qquad (104)$$

因此，条目 $\mathbf{A}[i\_1, j\_1, i\_2, j\_2]$ 对应于点 $(i_1, j_1)$ 的方程中 $(f_2, f_2)$ 的系数——也就是说，通常对于 NESWP 点非零，其他地方为零。所以如果你想显示一个点方程的所有依赖关系，只需执行 `plt.imshow(A[i_1, i_2, :, :])`。

虽然这意味着你可以跳过任务 6.3.1 中的子任务 4–6，但你必须将这些（超）矩阵转换为熟悉的向量矩阵表示法。这可以通过以下方式完成

```
A_flattened = A.reshape((N_x * N_y, N_x * N_y))
b_flattened = b.reshape((N_x * N_y))
```

在此步骤之后，你可以将 A 转换为稀疏矩阵或直接调用求解算法。

请注意，这种优雅的方法不会带来显著的内存惩罚。内存中的任何矩阵都只是一列数字——无论 NumPy 将它们作为二维还是四维矩阵暴露给用户都无关紧要。`np.reshape` 也不会创建矩阵存储的内存缓冲区的副本，而是创建一个指向相同内存的新 `view`——因此对 `A_flattened` 所做的任何更改也会影响 `A`。上面的索引计算随后由 NumPy 处理。

#### 6.3.3 非定常二维问题：波动方程

非定常二维波动方程的形式为

$$\frac{\partial^2 u}{\partial t^2} = c^2 \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right), \qquad (105)$$

其中常数 $c$ 是传播速度。例如，$c$ 可以表示给定材料中的声速。

下面，将模拟扰动在二维空间中的时间波动传播。考虑一个具有等间距笛卡尔网格的正方形区域 $\mathcal{D}$；在任何时刻，边界 $\partial\mathcal{D}$ 上的任何地方都应满足无滑移条件：

$$u(x, y, t) = 0 \quad \text{在 } \partial\mathcal{D} \text{ 上}, \forall t. \qquad (106)$$

变量 $u$ 的场最初在所有地方都为 0；然后在时间 $t = 0$ 时对内部流动区域的一部分施加扰动。这可以，例如，具有正弦曲线的形式或是一个点状扰动。

按如下步骤进行：

1.  使用中心差分法离散化所有导数。使用时间上的显式过程，使得
$$\frac{\partial^2 u}{\partial t^2} \approx \frac{u_{i,j}^{n-1} - 2u_{i,j}^n + u_{i,j}^{n+1}}{\Delta t^2} = R(u^n).$$ (107)
2.  每个时间步的速度场是一个矩阵；每一行对应于平行于 x 轴的一条线（意味着，每一行上 y 是常数）。*提示：你需要在内存中存储多少个场来计算二阶时间导数？*
3.  分配初始条件并施加扰动；注意，在施加扰动之前，无需随时间演化初始条件。
4.  由于我们将要对解进行动画处理，请绘制（受扰动的）初始条件；**重要**的是使用以下命令完成此操作：
    ```python
    fig = plt.figure()
    ax = fig.add_subplot(111, aspect='equal')
    canvas = ax.pcolormesh(your_u, shading='gouraud')
    ```
    其中 `plt` 是 `matplotlib.pyplot` 的简写，因此需要导入为 `import matplotlib.pyplot as plt`。如果你知道自己在做什么，这里重要的部分是变量 `canvas` 的分配。
5.  根据给定的最大 CFL 数值计算时间步长。对于二维问题，CFL 条件为：
    $$\frac{U_x \Delta t}{\Delta x} + \frac{U_y \Delta t}{\Delta y} \leq CFL_{crit.},$$ (108)
    其中 $U_x$ 和 $U_y$ 分别是 x 和 y 方向的传播速度；在这里，它们都对应于 $c$。
6.  定义一个函数 `time_step(ii)`，就像在练习 5.6.1 中一样。注意，现在更新绘图的命令是：
    ```python
    canvas.set_array(new_array.ravel())
    return canvas
    ```
    其中 `new_array` 是新计算的场。注意方法 `set_array` 需要一个一维数组作为输入，这就是为什么我们调用 `new_array.ravel()`。始终记得返回 `canvas`。

你现在准备好对绘图进行动画处理了，就像在练习 5.6.1 中一样。

#### 6.3.4 可选：热传导方程

求解以下边值问题：

$$\frac{\partial T}{\partial t} = \kappa \left( \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} \right), \quad (109)$$

边界条件为

$$\begin{cases} T(x, y, t) = -\bar{T} \sin(8t) & \text{在 } \partial \mathcal{D}_D \text{ 上}, \\ \frac{\partial T}{\partial n} = -q & \text{在 } \partial \mathcal{D}_N \text{ 上}, \\ T(x, y, t=0) = T_0 & \forall x, y \end{cases} \quad (110)$$

在正方形空间区域 $\mathcal{D} = 10 \times 10$ 上；狄利克雷条件应用于底边 $\partial \mathcal{D}_D$，而诺伊曼条件应用于其他所有地方。使用以下常数值：

$$\begin{aligned} \kappa &= 10 \\ \bar{T} &= 50 \\ T_0 &= 50 \\ q &= 5 \end{aligned} \quad (111)$$

空间和时间离散化的选择由你决定；如果使用显式方法，请注意傅里叶数（参见第 5.2 节）。

## 7 求解纳维-斯托克斯方程

纳维-斯托克斯方程构成了描述不可压缩牛顿流体流动的基础。它们由所有相关空间方向上的动量守恒方程和连续性方程组成。对于二维流动，在体积力 $\vec{f} = (f_x, f_y)$ 作用下，它们可表示为

$$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0, \quad (112)$$
$$\frac{\partial u}{\partial t} + u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} = -\frac{1}{\rho}\frac{\partial p}{\partial x} + \nu \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right) + f_x, \quad (113)$$
$$\frac{\partial v}{\partial t} + u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} = -\frac{1}{\rho}\frac{\partial p}{\partial y} + \nu \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right) + f_y. \quad (114)$$

为了研究传热问题，必须求解二维温度方程，即

$$\frac{\partial T}{\partial t} + u\frac{\partial T}{\partial x} + v\frac{\partial T}{\partial y} = \kappa \left( \frac{\partial^2 T}{\partial x^2} + \frac{\partial^2 T}{\partial y^2} \right). \quad (115)$$

除了上一章的内容，我们现在还必须处理动量方程中的压力梯度。这给数值求解不可压缩纳维-斯托克斯方程带来了一些数值挑战，这将在下一节关于“分步”方法中进行解释。随后，将介绍动量方程和温度方程的离散化，其中将详细解释使用“交错”网格。在这些章节之后，我们将能够数值求解二维纳维-斯托克斯方程，并将通过空腔流动和瑞利-贝纳德问题进行演示。

### 7.1 分步法

纳维-斯托克斯方程包含速度场的时间导数，并且需要压力场的知识——压力场与速度分量 $u$ 和 $v$ 一样，也是一个未知量。虽然速度场的时间演化由两个动量方程显式描述，但压力场的情况并非如此。理想情况下，人们希望有一个额外的压力演化方程，但我们得到的是一个额外的方程，即连续性方程，它不显式包含压力。实际上，压力的作用是拉格朗日乘子，它使得施加不可压缩约束成为可能：例如考虑一个二维问题。如果没有压力，我们将有三个方程和两个未知数 $(u, v)$；这显然是一个超定系统。添加第三个未知数 $(p)$ 使得方程组变得适定。然而，其结果是压力场仅通过连续性方程间接给出，这使得不可压缩纳维-斯托克斯方程的数值求解变得复杂。

分步法通过两阶段方法将压力和速度场的计算解耦。为了更简洁地说明分步算法的过程，以下方程以矢量形式给出。因此，矢量形式的动量方程为

$$\frac{\partial \vec{u}}{\partial t} + (\vec{u} \cdot \nabla) \vec{u} = -\frac{1}{\rho} \nabla p + \nu \nabla^2 \vec{u}, \quad (116)$$

对流项通常用算子 $H(\vec{u}) = (\vec{u} \cdot \nabla) \vec{u}$ 简写，因此动量方程可以重写为

$$\frac{\partial \vec{u}}{\partial t} = -H(\vec{u}) - \frac{1}{\rho} \nabla p + \nu \nabla^2 \vec{u}. \quad (117)$$

时间积分采用显式欧拉方法——因此右端包含上一时间步的速度场：

$$\frac{\vec{u}^{n+1} - \vec{u}^n}{\Delta t} = -H(\vec{u}^n) - \frac{1}{\rho} \nabla p^{n+1} + \nu \nabla^2 \vec{u}^n, \quad (118)$$

然而，右端的压力项是在下一个时间步 $t^{n+1}$ 计算的。这是压力梯度作为拉格朗日乘子以施加不可压缩约束这一事实的结果：时间 $t^{n+1}$ 的压力 $p^{n+1}$ 确保 $\vec{u}^{n+1}$ 是无散的。只有一个压力场 $p^{n+1}$ 满足此条件：因此，由于 $p^{n+1}$ 是一个未知数且没有其演化方程，它将被计算为满足条件 $\nabla \cdot \vec{u}^{n+1} = 0$ 的压力场。

为此，引入了一个额外的中间速度场。它是通过将前向欧拉方法正确应用于动量方程（也包括压力项）来确定的：

$$\frac{\vec{u}^* - \vec{u}^n}{\Delta t} = -H(\vec{u}^n) - \frac{1}{\rho} \nabla p^n + \nu \nabla^2 \vec{u}^n. \quad (119)$$

由于右端的所有项都是已知的，因此可以计算 $\vec{u}^*$。鉴于我们已经成功地使用前向欧拉格式计算了速度场的演化，人们可能认为时间步已经结束，我们已经成功地将速度场在时间上推进了。然而，这样得到的场 $\vec{u}^*$ 不一定满足不可压缩约束，即 $\nabla \cdot \vec{u}^* \neq 0$；因此我们将计算 $p^{n+1}$，并用它来修正 $\vec{u}^*$ 以满足约束。

将方程 (119) 从方程 (118) 中减去，得到

$$\frac{\vec{u}^{n+1} - \vec{u}^*}{\Delta t} = -\frac{1}{\rho} \nabla (p^{n+1} - p^n). \quad (120)$$

我们可以引入压力修正的定义

$$p^c = p^{n+1} - p^n, \quad (121)$$

从而得到

$$\frac{\vec{u}^{n+1} - \vec{u}^*}{\Delta t} = -\frac{1}{\rho} \nabla p^c. \quad (122)$$

求解最终速度需要知道压力修正 $p^c$。通过对方程 (122) 取散度，可以得到一个关于它的方程

$$\nabla \cdot \left[ \frac{\vec{u}^{n+1} - \vec{u}^*}{\Delta t} \right] = -\frac{1}{\rho} \nabla \cdot \nabla p^c, \quad (123)$$

现在可以利用最终速度场必须满足连续性方程 $\nabla \cdot \vec{u}^{n+1} = 0$ 这一信息，这简化了方程，从而可以求解压力修正 $p^c$：

$$\frac{\nabla \cdot \vec{u}^*}{\Delta t} = \frac{1}{\rho} \nabla^2 p^c. \quad (124)$$

利用方程 (121) 和 (122)，最终的速度和压力场可以通过压力修正和中间速度场来计算：

$$\vec{u}^{n+1} = \vec{u}^* - \Delta t \frac{1}{\rho} \nabla p^c, \quad (125)$$
$$p^{n+1} = p^n + p^c. \quad (126)$$

![](img/2347c40907c7ddacbe13a73429e9e4f7_51_0.png)

**图 15：** 分步法的图形表示。

### 7.2 交错网格

数值网格可以区分为共置网格和交错网格。对于共置网格，所有变量，如速度分量、压力和温度，都存储在相同的网格位置，如图 16 的上半部分所示。然而，共置网格可能导致数值不稳定和压力的棋盘格模式。交错网格通过将速度和压力存储在不同的网格位置来规避这个问题，如图 16 的下半部分所示。

![](img/2347c40907c7ddacbe13a73429e9e4f7_52_0.png)

棋盘格问题在图 16 中通过共置网格的一维 $x$ 方向动量方程进行了说明。压力梯度用中心差分格式离散，对流项和扩散项未显示

$$\frac{u_i^{n+1} - u_i^n}{\Delta t} = -\frac{1}{\rho} \frac{p_{i+1} - p_{i-1}}{2\Delta x} + \dots$$

这表明在网格位置 $i$，速度场 $u_i$ 不直接受到压力 $p_i$ 的影响，而是受到其相邻点 $p_{i+1}$ 和 $p_{i-1}$ 的影响。对于相邻网格点也是如此，因此动量方程包含非相邻网格点之间的压力差；注意压力的绝对值无关紧要，因为唯一相关的数据是差值。不仅如此：差值总是在奇数点之间或偶数点之间计算。如果将——比如说——所有偶数点（且仅偶数点）的压力增加一个常数，速度场的时间演化将不会受到影响。这实际上就是使用共置网格时发生的情况；这种数值伪影被称为棋盘格问题，因为在二维中压力场看起来会像棋盘格。共置网格的另一个问题是它导致动量方程内的压力网格更粗糙。

![](img/2347c40907c7ddacbe13a73429e9e4f7_53_0.png)

**图 17：** 二维交错网格。蓝色、红色和黑色的虚线框分别是 $u$、$v$ 和 $p$ 的控制体积。

为避免此问题，可以采用交错网格，其中如图 16 下部所示的动量方程为

$$ \frac{u_i^{n+1} - u_i^n}{\Delta t} = -\frac{1}{\rho} \frac{p_i - p_{i-1}}{\Delta x} + \dots \quad (128) $$

使用交错网格会导致动量方程与连续性方程或压力泊松方程具有不同的控制体积。在图 16 中，控制体积由虚线标出。蓝线表示用于 $x$-动量方程的控制体积，其中心位于 $u_{i,j}$；黑框对应于 $y$-动量方程，其中心位于 $v_{i,j}$。最后，红线代表压力泊松方程的控制体积，其中心位于压力点。对于二维交错网格，这在图 17 中进行了说明，其中还用点划黑线标出了 $y$-动量方程的控制体积。

### 7.3 纳维-斯托克斯方程的离散化

在离散化中，使用了右侧重新排列了对流项的无量纲形式的纳维-斯托克斯方程：

$$ \frac{\partial u}{\partial t} = -\frac{\partial uu}{\partial x} - \frac{\partial uv}{\partial y} - \frac{\partial p}{\partial x} + \frac{1}{Re} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right), \quad (129) $$
$$ \frac{\partial v}{\partial t} = -\frac{\partial uv}{\partial x} - \frac{\partial vv}{\partial y} - \frac{\partial p}{\partial y} + \frac{1}{Re} \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right). \quad (130) $$

![](img/2347c40907c7ddacbe13a73429e9e4f7_54_0.png)

注意，在上述方程中，$u_i \partial u_j / \partial x_i$ 利用连续性被改写为 $\partial (u_i u_j) / \partial x_i$。纳维-斯托克斯方程中的时间导数通过显式欧拉方法进行离散，空间梯度则使用中心有限差分进行离散。以下的离散化是针对分数步方法中方程 (119) 的中间速度场的求解而提出的。离散化首先通过使用罗盘表示法进行说明，如图 18 所示，该图说明了每个控制体积的导数和变量值的计算。根据图 17 中选择的控制体积，罗盘表示法会相应平移，使得点 P 位于所选控制体积的中心，例如 $u_{i,j}$。

以罗盘表示法给出的方程 (161) 中的 x-动量方程，并针对图 17 中所示的 u 的控制体积进行计算，得到

$$\frac{u_{i,j}^* - u_{i,j}^n}{\Delta t} = - \left[ \left( \frac{\partial u u}{\partial x} \right)_P^n + \left( \frac{\partial u v}{\partial y} \right)_P^n \right] - \left( \frac{\partial p^n}{\partial x} \right)_P + \frac{1}{Re} \left[ \left( \frac{\partial^2 u^n}{\partial x^2} \right)_P + \left( \frac{\partial^2 u^n}{\partial y^2} \right)_P \right], \quad (131)$$

其中下标 P 表示变量在控制体积单元中心处的计算值，在此情况下是针对 $u_{i,j}$ 控制体积。一阶空间导数通过控制体积边缘处的值进行近似，而二阶导数则通过相邻单元中心控制体积的值进行近似：

$$\frac{u_{i,j}^* - u_{i,j}^n}{\Delta t} = - \left( \frac{(uu)_e^n - (uu)_w^n}{\Delta x} \right) - \left( \frac{(uv)_n^n - (uv)_s^n}{\Delta y} \right)$$
$$- \left( \frac{p_e^n - p_w^n}{\Delta x} \right) + \frac{1}{Re} \left[ \frac{u_E^n - 2u_P^n + u_W^n}{\Delta x^2} + \frac{u_N^n - 2u_P^n + u_S^n}{\Delta y^2} \right]. \quad (132) \quad (133)$$

由于在罗盘位置 $n$、$s$、$w$ 和 $e$ 处没有存储速度分量值，因此这些位置的速度值通过周围单元中心的值进行线性插值。对于右侧的第一个对流项，插值由下式给出

$$(uu)_e^n = (u_e^n)^2 = \left(\frac{u_E^n + u_P^n}{2}\right)^2 = \frac{(u_E^n + u_P^n)^2}{4}, \quad (134)$$
$$(uu)_w^n = (u_w^n)^2 = \left(\frac{u_P^n + u_W^n}{2}\right)^2 = \frac{(u_P^n + u_W^n)^2}{4}. \quad (135)$$

对于第二个对流项，两个速度分量需要在不同方向上进行插值。$u$ 分量在 $y$ 方向上插值，而 $v$ 分量在 $x$ 方向上插值，结果为

$$(uv)_n^n = u_n^n v_n^n = \left(\frac{u_N^n + u_P^n}{2}\right)\left(\frac{v_{ne}^n + v_{nw}^n}{2}\right), \quad (136)$$
$$(uv)_s^n = u_s^n v_s^n = \left(\frac{u_P^n + u_S^n}{2}\right)\left(\frac{v_{se}^n + v_{sw}^n}{2}\right). \quad (137)$$

将插值后的对流项代入离散化的 $x$-动量方程，得到

$$\frac{u_{i,j}^* - u_{i,j}^n}{\Delta t} = -\left(\frac{(u_E^n + u_P^n)^2 - (u_P^n + u_W^n)^2}{4\Delta x}\right)$$
$$\quad -\left(\frac{(u_N^n + u_P^n)(v_{ne}^n + v_{nw}^n) - (u_P^n + u_S^n)(v_{se}^n + v_{sw}^n)}{4\Delta y}\right) \quad (138)$$
$$\quad -\left(\frac{p_e^n - p_w^n}{\Delta x}\right) + \frac{1}{Re}\left[\frac{u_E^n - 2u_P^n + u_W^n}{\Delta x^2} + \frac{u_N^n - 2u_P^n + u_S^n}{\Delta y^2}\right].$$

通过比较图 18 的罗盘表示法与图 17 中索引表示法的变量位置，离散化的动量方程可以用索引表示法表示为

$$\frac{u_{i,j}^* - u_{i,j}^n}{\Delta t} = -\left(\frac{(u_{i,j+1}^n + u_{i,j}^n)(v_{i,j+1}^n + v_{i-1,j+1}^n) - (u_{i,j}^n + u_{i,j-1}^n)(v_{i,j}^n + v_{i-1,j}^n)}{4\Delta y}\right)$$
$$\quad -\left(\frac{(u_{i+1,j}^n + u_{i,j}^n)^2 - (u_{i,j}^n + u_{i-1,j}^n)^2}{4\Delta x}\right) - \left(\frac{p_{i,j}^n - p_{i-1,j}^n}{\Delta x}\right)$$
$$\quad + \frac{1}{Re}\left[\frac{u_{i+1,j}^n - 2u_{i,j}^n + u_{i-1,j}^n}{\Delta x^2} + \frac{u_{i,j+1}^n - 2u_{i,j}^n + u_{i,j-1}^n}{\Delta y^2}\right]. \quad (139)$$

利用此方程，可以根据前一时间步 $t^n$ 的值计算离散化的 $x$ 方向中间速度分量。只需在靠近边界的单元中指定速度分量的边界条件处理方法，这将在下一节中描述。

采用相同的步骤，从方程 (162) 得到中间速度分量 $v^*$ 的离散化 $y$-动量方程，其罗盘表示法为

$$\frac{v_{i,j}^* - v_{i,j}^n}{\Delta t} = -\left[\left(\frac{\partial uv}{\partial x}\right)_P + \left(\frac{\partial vv}{\partial y}\right)_P\right] - \left(\frac{\partial p}{\partial y}\right)_P + \frac{1}{Re}\left[\left(\frac{\partial^2 v}{\partial x^2}\right)_P + \left(\frac{\partial^2 v}{\partial y^2}\right)_P\right]$$ (140)

其索引表示法的最终离散化结果为

$$\frac{v_{i,j}^* - v_{i,j}^n}{\Delta t} = -\left(\frac{(u_{i+1,j}^n + u_{i+1,j-1}^n)(v_{i+1,j}^n + v_{i,j}^n) - (u_{i,j}^n + u_{i,j-1}^n)(v_{i-1,j}^n + v_{i,j}^n)}{4\Delta x}\right)$$
$$-\left(\frac{(v_{i,j+1}^n + v_{i,j}^n)^2 - (v_{i,j}^n + v_{i,j-1}^n)^2}{4\Delta y}\right) - \left(\frac{p_{i,j}^n - p_{i,j-1}^n}{\Delta y}\right)$$
$$+ \frac{1}{Re}\left[\frac{v_{i+1,j}^n - 2v_{i,j}^n + v_{i-1,j}^n}{\Delta x^2} + \frac{v_{i,j+1}^n - 2v_{i,j}^n + v_{i,j-1}^n}{\Delta y^2}\right].$$ (141)

一旦从前面的离散方程中确定了中间速度分量 $u_{i,j}^*$ 和 $v_{i,j}^*$，就可以确定校正压力。压力校正的泊松方程在压力控制体积中进行离散化，如图 19 中红色虚线所示。泊松方程的罗盘表示法离散化结果为

$$\frac{\nabla \cdot \vec{u}^*}{\Delta t} = \nabla^2 p^c$$ (142)

$$\frac{1}{\Delta t}\left[\left(\frac{\partial u^*}{\partial x}\right)_P + \left(\frac{\partial v^*}{\partial y}\right)_P\right] = \left(\frac{\partial^2 p^c}{\partial x^2}\right)_P + \left(\frac{\partial^2 p^c}{\partial y^2}\right)_P$$ (143)

切换到索引表示法得到

$$\frac{1}{\Delta t}\left[\frac{u_{i+1,j}^* - u_{i,j}^*}{\Delta x} + \frac{v_{i,j+1}^* - v_{i,j}^*}{\Delta y}\right] = \frac{p_{i+1,j}^c - 2p_{i,j}^c + p_{i-1,j}^c}{\Delta x^2}$$
$$+ \frac{p_{i,j+1}^c - 2p_{i,j}^c + p_{i,j-1}^c}{\Delta y^2}.$$ (144)

离散化的泊松方程需要求解一个关于未知校正压力项的线性方程组。

#### 7.3.1 边界条件

为了求解上一节的离散方程，我们需要指定动量方程和泊松方程的边界条件。在图 19 中，

### 7.3 纳维-斯托克斯方程的离散化

交错网格在靠近域底部和左侧的两面墙附近表示。对于狄利克雷边界条件，放置在墙上的速度分量（例如 $u_{1,1}, u_{2,1}, \dots$ 或 $v_{1,1}, v_{1,2}, \dots$）可以直接用所需的边界条件 $u_{BC}$ 或 $v_{BC}$ 来指定，而无需为这些网格点求解动量方程。

![](img/2347c40907c7ddacbe13a73429e9e4f7_57_0.png)

**图 19：** 在 $x$ 和 $y$ 方向上靠近固体壁面边界条件的交错网格表示。固体域中的额外单元用于说明如何在边界附近求解泊松方程。

对于压力泊松方程，域边界上没有压力节点，因此必须间接施加边界条件。例如，在单元 $p^c_{2,1}$ 处评估压力修正的泊松方程，得到方程 (144) 的离散化方程：

$$\frac{p^c_{3,1} - 2p^c_{2,1} + p^c_{1,1}}{\Delta x^2} + \frac{p^c_{2,2} - 2p^c_{2,1} + p^c_{2,0}}{\Delta y^2} = \frac{u^*_{3,1} - u^*_{2,1}}{\Delta x \Delta t} + \frac{v^*_{2,2} - v^*_{2,1}}{\Delta y \Delta t}. \quad (145)$$

有一个压力值 $p^c_{2,0}$ 位于域外。这个值是未知的，并且没有明确的边界条件适用于它。然而，我们可以通过在壁面法向速度分量 $v_{2,1}$ 处评估方程 (122) 来替换这个值，结果如下：

$$\frac{v^{n+1}_{2,1} - v^*_{2,1}}{\Delta t} = \frac{p^c_{2,1} - p^c_{2,0}}{\Delta y}. \quad (146)$$

利用这个表达式，方程 (145) 可以重新整理为

$$\frac{p_{3,1}^c - 2p_{2,1}^c + p_{1,1}^c}{\Delta x^2} + \frac{p_{2,2}^c - p_{2,1}^c}{\Delta y^2} - \frac{v_{2,1}^{n+1} - v_{2,1}^*}{\Delta y \Delta t} = \frac{u_{3,1}^* - u_{2,1}^*}{\Delta x \Delta t} + \frac{v_{2,2}^* - v_{2,1}^*}{\Delta y \Delta t} \quad (147)$$

$$\frac{p_{3,1}^c - 2p_{2,1}^c + p_{1,1}^c}{\Delta x^2} + \frac{p_{2,2}^c - p_{2,1}^c}{\Delta y^2} = \frac{u_{3,1}^* - u_{2,1}^*}{\Delta x \Delta t} + \frac{v_{2,2}^* - 2v_{2,1}^* + v_{2,1}^{n+1}}{\Delta y \Delta t}. \quad (148)$$

假设我们在壁面处有无滑移边界条件（例如 $v_{2,1} = 0$），方程简化为

$$\frac{p_{3,1}^c - 2p_{2,1}^c + p_{1,1}^c}{\Delta x^2} + \frac{p_{2,2}^c - p_{2,1}^c}{\Delta y^2} = \frac{u_{3,1}^* - u_{2,1}^*}{\Delta x \Delta t} + \frac{v_{2,2}^*}{\Delta y \Delta t}. \quad (149)$$

使用相同的程序，例如可以在压力节点 $p_{1,2}^c$ 处评估泊松方程，结果为

$$\frac{p_{2,2}^c - p_{1,2}^c}{\Delta x^2} + \frac{p_{1,3}^c - 2p_{1,2}^c + p_{1,1}^c}{\Delta y^2} = \frac{u_{2,2}^*}{\Delta x \Delta t} + \frac{v_{1,3}^* - v_{1,2}^*}{\Delta y \Delta t}. \quad (150)$$

对于所有其他不与域边界相邻的压力节点，可以使用完整的离散化泊松方程，无需任何边界处理。

由于显式时间积分，施加动量方程的边界条件更为简单。正如我们在前面章节中讨论的，显式时间积分允许在时间推进解之后，通过修正边界值来后验地施加边界条件。在所考虑的例子中，速度分量 $u$ 和 $v$ 始终服从狄利克雷边界条件。这仅仅意味着 $u$ 和 $v$ 的边界值需要调整并设置为给定的狄利克雷值。这里唯一的困难源于交错网格的使用。由于交错，$u$ 或 $v$ 的配置点可能不完全位于壁面上，如图 19 所示。当这种情况发生时，需要在计算域外添加一个额外的计算单元——一个所谓的幽灵单元。然后通过线性外推在幽灵单元上应用边界条件。例如，如果使用等距网格，幽灵单元被放置在使得幽灵单元上的配置点与边界内第一个单元的中点正好位于壁面上的位置。例如，在图 19 中，对于底部边界的 $u$ 速度分量就是这样做的。在底部边界下方添加了一个额外的单元。狄利克雷边界条件则为

$$\frac{u_{i,0} + u_{i,1}}{2} = C \quad (151)$$

其中 $C$ 是给定的狄利克雷值，对于无滑移边界为零。方程 (151) 可以很容易地解出 $u_{i,0}$，从而得到要在幽灵单元上设置的值，以满足边界条件。

### 7.4 温度方程的离散化

离散化的温度值存储在交错网格配置中，与压力节点处于相同位置，如图 20 所示。

![](img/2347c40907c7ddacbe13a73429e9e4f7_59_0.png)

温度方程通过时间步 $t^n$ 的速度值进行积分。使用显式欧拉方法和空间导数的中心有限差分，罗盘表示法的离散化温度方程为

$$\frac{T_{i,j}^{n+1} - T_{i,j}^n}{\Delta t} = - u_P^n \frac{T_e^n - T_w^n}{\Delta x} - v_P^n \frac{T_n^n - T_s^n}{\Delta y} + \kappa \left[ \frac{T_E^n - 2T_P^n + T_W^n}{\Delta x^2} + \frac{T_N^n - 2T_P^n + T_S^n}{\Delta y^2} \right].$$

类似于第 7.3 节中纳维-斯托克斯方程离散化的程序，速度分量必须插值到温度节点上，同样，单元表面点（罗盘点：$w$, $n$, $e$, $s$）的温度值也需要插值：

$$T_e^n = \frac{T_E^n + T_P^n}{2} \qquad T_w^n = \frac{T_W^n + T_P^n}{2}$$
$$T_n^n = \frac{T_N^n + T_P^n}{2} \qquad T_s^n = \frac{T_S^n + T_P^n}{2}.$$

最后，切换到索引表示法，离散化的温度方程为

$$\frac{T_{i,j}^{n+1} - T_{i,j}^{n}}{\Delta t} = -\frac{u_{i,j}^{n} + u_{i+1,j}^{n}}{2} \frac{T_{i+1,j}^{n} - T_{i-1,j}^{n}}{2\Delta x} - \frac{v_{i,j}^{n} + v_{i,j+1}^{n}}{2} \frac{T_{i,j+1}^{n} - T_{i,j-1}^{n}}{2\Delta y} + \kappa \left[ \frac{T_{i+1,j}^{n} - 2T_{i,j}^{n} + T_{i-1,j}^{n}}{\Delta x^2} + \frac{T_{i,j+1}^{n} - 2T_{i,j}^{n} + T_{i,j-1}^{n}}{\Delta y^2} \right].$$

温度的边界条件在评估与边界相邻的温度单元上的这个离散化方程时施加。例如，考虑一个狄利克雷边界条件；假设一个给定的单元在边界上的位置为 $s$。那么，在评估方程 (152) 时，$T_s^n$ 直接由边界条件规定的值给出（因此它不是插值得到的）。这导致边界单元上的离散化温度方程的表述略有不同。

### 7.5 练习

#### 7.5.1 空腔流动

![](img/2347c40907c7ddacbe13a73429e9e4f7_61_0.png)

在一个二维正方形域 $[L \times L] = [1\,\mathrm{m} \times 1\,\mathrm{m}]$ 中，使用等距网格（$\Delta x = const, \Delta y = const$），如图 21 所示，通过以恒定速度 $U_N = 1\,\mathrm{m}\,\mathrm{s}^{-1}$ 移动上壁来诱导流动。粘度设置为 $\nu = 0.01\,\mathrm{m}\,\mathrm{s}^{-2}$，使得雷诺数为 $Re = 100$。

- 1. 阅读纳维-斯托克斯方程分数步方法的相关章节。思考涉及的步骤以及你将如何构建程序来建立这些步骤。
- 2. 熟悉图 21 中用于空腔流动的交错网格，以及这如何转化为二维纳维-斯托克斯方程的离散化。速度分量需要应用哪些边界条件？创建适当的矩阵来存储未知变量。
- 3. 分别绘制 $x$ 和 $y$ 动量方程的控制体积草图，并确定所需变量的内存位置。建立如第 7.3 节所示的中间速度分量 $u^*$ 和 $v^*$ 的方程，并在代码中实现它们。
- 4. 实现压力修正的泊松方程。为了求解泊松方程的线性方程组，需要指定一个网格点上的压力值。
- 5. 利用确定的压力修正，可以执行从中间速度分量到最终速度的投影。检查最终速度的散度条件。
- 6. 在每个时间步结束时应用速度分量的边界条件。
- 7. 每隔 ? 个时间步保存速度分量，以便将可视化为视频。压力可用于等高线图，而速度则用矢量图表示。

#### 7.5.2 一个简单的浸没边界方法 (IBM)

我们为第 7.5.1 节的空腔练习开发的纳维-斯托克斯求解器基于结构化的笛卡尔正交网格。这极大地限制了我们可以用它解决的问题范围，仅限于简单的典型流动，例如层流或湍流情况下的空腔、通道和平板边界层中的流动。虽然这个问题范围在研究中已经非常重要，但能够将更复杂的边界和几何形状包含在我们的计算域中将是非常有趣的。

这可以通过所谓的浸没边界方法 (IBMs) 来实现。IBM 的思想是近似地在浸入描述我们流体域的笛卡尔网格中的固体边界上指定无滑移和不可渗透边界条件，即使没有明确的网格点位于这样的边界上。

让我们考虑图 22 中所示的情况，我们想在空腔中心插入一个半径为 $R$ 的圆形物体 $\mathcal{B}$。在下文中，我们将

### 7.5 练习

考虑两种不同精度的方法来实现这一目标。下面我们将介绍两种你可以尝试实现的方法。

第一种方法是最简单的，因为物体将通过“阶梯近似”来描述，该近似在空间上是一阶精度的，其时间精度与所采用的时间格式相同。对于阶梯近似，在每个时间步结束时，在对速度和压力都施加压力修正之后，只需将位于物体内部的每个节点的速度分量设置为零，即：

$$u_{i,j} = \begin{cases} 0, & \text{if } (x_{u,i}, y_{u,j}) \in \mathcal{B} \\ u_{i,j}, & \text{otherwise} \end{cases} \quad (154)$$

其中 $x_{u,i}$ 和 $y_{u,i}$ 是变量 $u_{i,j}$ 所在位置的 $x$ 和 $y$ 坐标。对于 $v_{i,j}$ 也有类似的表达式。请记住，由于交错网格，$u_{i,j}$ 和 $v_{i,j}$ 位于不同的位置，因此在某些情况下，对于给定的 $(i,j)$ 对，只有其中一个位于物体内部。为了实现这一点，在 `fractional_step.py` 中定义一个函数 `isInBody(x,y)`，该函数获取所考虑点的坐标 $(x,y)$，如果该点位于物体 $\mathcal{B}$ 内则返回 `True`，否则返回零。第二个函数名为 `simpleIBM(un,vn,m)`，它获取解 $u^n$ 和 $v^n$ 以及网格类的实例 $m$。`simpleIBM(un,vn,m)` 将遍历变量 $u_{i,j}$ 和 $v_{i,j}$ 所在的所有位置，并利用函数 `isInBody(x,y)` 施加方程 154 的条件。使用与空腔练习相同的参数运行你的空腔代码，并验证物体是否按预期出现！你可能需要减小时间步长以获得稳定的解。

上述方法有效，但有些不尽如人意。事实上，我们意识到我们并非在物体 $\mathcal{B}$ 的表面 $\mathcal{S}$ 上施加无滑移边界条件，而是在物体内部实际网格点所在的位置施加。这样，我们引入了与 $\max(\Delta x, \Delta y)$ 成正比的误差，即我们的方法是一阶精度的。我们可以通过修正之前的方法并尝试在物体表面 $\mathcal{S}$ 的精确位置施加边界条件来尝试改进结果。让我们首先建立理论背景，以理解如何实现这一目标。我们首先认识到，在固体边界附近，粘性效应将占主导地位，而对流效应可以忽略不计。换句话说，在 $\mathcal{S}$ 附近，项 $\nu \nabla^2 \vec{u}$ 将占主导地位。因此，我们将只致力于使项 $\nu \nabla^2 \vec{u}$ 意识到浸没边界的存在。

让我们从考虑出现在 $u$-动量方程中的项 $\nu \nabla^2 u^n$ 开始，其中 $u_{i,j}$ 位于靠近边界的一个点（该值在图 23 中用 $u_\bullet$ 表示）。再考虑一个相邻点，例如北侧的点（用 $u_\bullet$ 表示），位于 $\mathcal{B}$ 内部。我们希望修正离散拉普拉斯算子，使得边界条件 $u_\times = 0$ 在有限差分分子臂与物体相交的精确位置被施加。这很容易通过使用已知值 $u_\bullet$ 和 $u_{\times} = 0$ 的线性外推来表示 $u_{\bullet}$ 来实现，如下所示：

$$u_{\bullet} = u_{\bullet} + \frac{u_{\times} - u_{\bullet}}{\delta y} \Delta y. \quad (155)$$

我们认识到 $u_{\times}$，即固体表面 $\mathcal{S}$ 处的速度，显然为零。如果我们施加这个边界条件，方程 155 的线性外推简化为：

$$u_{\bullet} = u_{\bullet} \left( 1 - \frac{\Delta y}{\delta y} \right). \quad (156)$$

这意味着我们可以将 $u^*$-动量方程 139 中的拉普拉斯算子重写如下（为方便起见，我们在此重新列出）：

$$\nabla^2 u^n = \frac{1}{Re} \left[ \frac{u_{i+1,j}^n - 2u_{i,j}^n + u_{i-1,j}^n}{\Delta x^2} + \frac{u_{i,j+1}^n - 2u_{i,j}^n + u_{i,j-1}^n}{\Delta y^2} \right] \quad (157)$$

如下所示：

$$\nabla^2 u^n = \frac{1}{Re} \left[ \frac{u_{i+1,j}^n - 2u_{i,j}^n + u_{i-1,j}^n}{\Delta x^2} + \frac{\left( 1 - \frac{\Delta y}{\delta y} \right) u_{i,j}^n - 2u_{i,j}^n + u_{i,j-1}^n}{\Delta y^2} \right]. \quad (158)$$

项 $u_{i,j+1}^n$ 被其方程 156 的线性外推所替代。结果只是乘以 $u_{i,j}^n$ 的系数的一个简单改变，因为如果之前已经应用了简单的浸没边界方法，项 $u_{i,j+1}^n$ 已经为零。如果我们重命名系数 $\text{imbc}_{u; i,j} = \left( 1 - \frac{\Delta y}{\delta y} \right) / \Delta y^2$，方程 158 变为：

$$\nabla^2 u^n = \frac{1}{Re} \left[ \frac{u_{i+1,j}^n - 2u_{i,j}^n + u_{i-1,j}^n}{\Delta x^2} + \frac{u_{i,j+1}^n - 2u_{i,j}^n + u_{i,j-1}^n}{\Delta y^2} + u_{i,j}^n \text{imbc}_{u; i,j} \right] \quad (159)$$

附加项 $\text{imbc}_{u; i,j}$ 对于其邻居不位于物体内部或位于物体内部的点为零；否则，它包含为有限差分分子的每个与浸没边界相交的臂获得的所有修正因子。对于非移动浸没边界，修正项 $\text{imbc}_{u;i,j}$ 在时间上是恒定的，可以在进入推进流动的时间循环之前一次性计算出来。如果为 $v^*$-动量方程计算并添加类似的项 $\text{imbc}_{v;i,j}$（请记住 $u$ 和 $v$ 存储在不同的位置），我们在粘性项主导近壁区域流动的合理假设下，获得二阶精度的浸没边界近似。事实上，我们成功地在浸没物体表面的位置施加了边界条件，至少达到二阶精度，因为我们利用了线性外推。如果你理解了上述理论，你现在准备好实现浸没了。你可以按如下步骤进行：

1.  首先在纸上进行分析，并重新进行方程 155-159 的步骤，考虑有限差分分子的不同臂可能与边界相交的情况。
2.  为了确定浸没边界系数 $\text{imbc}_{u;i,j}$ 和 $\text{imbc}_{u;i,j}$，有必要实现一个函数，该函数能够找到当前点 $(i,j)$ 与物体交点 $\times$ 之间的距离 $\delta x$ 或 $\delta y$（参见图 23 的示例）。这可以通过一个 `bisect(fun)` 函数优雅地实现，该函数可以找到单参数函数 `fun` 的零点。例如，如果我们以图 23 为例，并且知道北侧邻居位于物体内部，我们可以定义单行 lambda 函数
    `fun = lambda yy : isInBody(x,y+yy) - 0.5`
    其中 `x` 和 `y` 是分子中心点 $(i,j)$ 的坐标，而 `yy` 是函数 `fun` 的实际参数。如果将该函数 `fun` 传递给二分法例程，例如 `scipy.optimize.bisect`，找到的零点将对应于所搜索的 $\delta_y$ 值。为你选择的一个示例点尝试一下。
3.  你准备好实现例程 `calcimbc(uimbc, vimbc, m)`，该例程接受初始为空的数组 `uimbc` 和 `vimbc`（对应于 $\text{imbc}_{u;i,j}$ 和 $\text{imbc}_{v;i,j}$）以及矩形网格类的实例 `m`。请注意，`uimbc` 和 `vimbc` 可以与 `un` 和 `vn` 具有相同的大小。该例程将按照上述理论在两对嵌套 for 循环内填充并返回数组 `uimbc` 和 `vimbc`，类似于 `get_star` 中的做法，每对用于一个速度分量，因为网格交错。
4.  你现在可以修改例程 `get_star` 以接受数组 `uimbc` 和 `vimbc`，并使用它来修正所需的拉普拉斯算子。
5.  再次运行模拟。你应该仍然能看到浸没物体，这次由于浸没边界方法的二阶精度，它被表示得稍微更好一些。

#### 7.5.3 使用RANS的空腔流动

本任务的模板需要Python 3.10或更高版本，以及numpy、matplotlib、scipy和progressbar2等包及其依赖项！

无量纲、等温、不可压缩的URANS方程如下：

$$0 = \frac{\partial \overline{u}}{\partial x} + \frac{\partial \overline{v}}{\partial y}, \tag{160}$$

$$\frac{\partial \overline{u}}{\partial t} = -\frac{\partial \overline{uu}}{\partial x} - \frac{\partial \overline{uv}}{\partial y} - \frac{\partial \overline{p}}{\partial x} + \frac{1}{Re} \left( \frac{\partial^2 \overline{u}}{\partial x^2} + \frac{\partial^2 \overline{u}}{\partial y^2} \right) - \left( \frac{\partial \overline{u'v'}}{\partial x} + \frac{\partial \overline{v'u'}}{\partial y} \right), \tag{161}$$

$$\frac{\partial \overline{v}}{\partial t} = -\frac{\partial \overline{uv}}{\partial x} - \frac{\partial \overline{vv}}{\partial y} - \frac{\partial \overline{p}}{\partial y} + \frac{1}{Re} \left( \frac{\partial^2 \overline{v}}{\partial x^2} + \frac{\partial^2 \overline{v}}{\partial y^2} \right) - \left( \frac{\partial \overline{u'v'}}{\partial x} + \frac{\partial \overline{v'v'}}{\partial y} \right). \tag{162}$$

将使用无量纲形式的普朗特混合长度 $l_M$，并采用布辛涅斯克简化涡粘性模型，通过以下雷诺应力近似来很好地适配交错网格：

$$-\frac{\partial \overline{u'u'}}{\partial x} = \frac{\partial}{\partial x} \left( l_M^2 \left| \frac{\partial \overline{u}}{\partial x} \right| \left( 2 \frac{\partial \overline{u}}{\partial x} \right) \right) \tag{163}$$

$$-\frac{\partial \overline{v'u'}}{\partial y} = \frac{\partial}{\partial y} \left( l_M^2 \sqrt{\left( \frac{\partial \overline{v}}{\partial x} \right)^2 + \left( \frac{\partial \overline{u}}{\partial y} \right)^2} \left( \frac{\partial \overline{v}}{\partial x} + \frac{\partial \overline{u}}{\partial y} \right) \right) \tag{164}$$

$$-\frac{\partial \overline{u'v'}}{\partial x} = \frac{\partial}{\partial x} \left( l_M^2 \sqrt{\left( \frac{\partial \overline{u}}{\partial y} \right)^2 + \left( \frac{\partial \overline{v}}{\partial x} \right)^2} \left( \frac{\partial \overline{u}}{\partial y} + \frac{\partial \overline{v}}{\partial x} \right) \right) \tag{165}$$

$$-\frac{\partial \overline{v'v'}}{\partial y} = \frac{\partial}{\partial y} \left( l_M^2 \left| \frac{\partial \overline{v}}{\partial y} \right| \left( 2 \frac{\partial \overline{v}}{\partial y} \right) \right) \tag{166}$$

$$\tag{167}$$

在一个具有等距网格的二维正方形区域中，如图24所示，通过上壁以恒定速度 $U_N$ 运动来诱导流动。相应的雷诺数为 $Re = \frac{L_x U_N}{\nu} = 22000$。

1.  在纸上，根据第7.3节一致地离散上述雷诺应力，使其能够被纳入分数步算法和交错网格中。

### 7.5 练习

2.  在代码中实现一个函数，该函数提供图24中圆圈标记的每个位置处的普朗特混合长度。混合长度 $l_M$ 可以近似为给定点到最近壁面距离的0.4倍。

3.  将速度梯度和混合长度的平方存储在适当的数组中。

4.  在 $u^*$ 和 $v^*$ 的方程中实现上述简化的涡粘性模型。

5.  以 $100 \times 100$ 个单元的分辨率保存速度分量，在总无量纲时长 $t = 25$ 内，每160个时间步保存一次用于可视化。无量纲时间步长可设置为0.00125。压力可用于等高线图，而速度则以矢量图形式展示。

![](img/2347c40907c7ddacbe13a73429e9e4f7_69_0.png)

**图24：** 带有交错网格的空腔流动示意图。

#### 7.5.4 瑞利-贝纳德对流

瑞利-贝纳德对流是两个水平板之间的流动，下壁以恒定壁温 $T_b$ 加热，上壁以恒定壁温 $T_t$ 冷却。因此，这种类型的对流属于自然对流，因为不涉及强制对流，如运动的板。纳维-斯托克斯方程针对不可压缩流动求解，然而浮力被表示为依赖于温度的体积力。因此，由于浮力项的存在，温度场对速度场存在反馈。瑞利-贝纳德对流的构型如图25所示，其中单元高度为 $L_y$，单元宽度为 $L_x$。

### 7.5 练习

![](img/2347c40907c7ddacbe13a73429e9e4f7_70_0.png)

该流动的特征由两个无量纲数表征：普朗特数 $Pr = \nu/\kappa$，其中 $\kappa$ 是热扩散率，以及瑞利数

$$Ra = \frac{L_y^3 \beta g \Delta T}{\kappa \nu}, \quad (168)$$

其中 $\beta$ 是热膨胀系数，$g$ 是重力加速度，$\Delta T = T_b - T_t$ 是上下板之间的温差。此外，引入了无量纲温度 $\theta$，它是相对于上壁温度的无量纲温度扰动

$$\theta = \frac{T - T_t}{T_b - T_t}. \quad (169)$$

瑞利-贝纳德对流的无量纲纳维-斯托克斯方程最终由$^7$给出

$$\frac{\partial u}{\partial t} + \frac{\partial u u}{\partial x} + \frac{\partial u v}{\partial y} = -\frac{\partial p'}{\partial x} + \sqrt{\frac{Pr}{Ra}} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} \right), \quad (170)$$

$$\frac{\partial v}{\partial t} + \frac{\partial u v}{\partial x} + \frac{\partial v v}{\partial y} = -\frac{\partial p'}{\partial y} + \sqrt{\frac{Pr}{Ra}} \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} \right) + \theta, \quad (171)$$

$$\frac{\partial \theta}{\partial t} + \frac{\partial u \theta}{\partial x} + \frac{\partial v \theta}{\partial y} = \sqrt{\frac{1}{Pr \cdot Ra}} \left( \frac{\partial^2 \theta}{\partial x^2} + \frac{\partial^2 \theta}{\partial y^2} \right), \quad (172)$$

其中修正压力 $p' = p+gy$ 是压力与重力引起的静水压力之和。$^8$ 法向动量方程中的最后一项对应于浮力，它仅依赖于无量纲温度 $\theta$。

使用以下常数：

$$L_y = 1 \text{ m} \quad L_x = 2 \text{ m} \quad \beta g = 1 \text{ ms}^4\text{K} \quad \nu = 1 \times 10^{-3} \text{ ms}^2$$

$$T_b = 301 \text{ K} \quad T_t = 300 \text{ K} \quad Pr = 1$$

注意，在水平方向上应用了周期性边界条件。

1.  重用空腔流动中已实现的程序。修改代码以实现 $x$ 方向的周期性边界条件。

2.  弄清楚如何将速度-温度耦合放置在法向动量方程中。对于离散的动量方程，浮力项使用上一时间步的温度 $\theta^n$。

3.  绘制离散的温度输运方程草图，并考虑如何在离散方程中施加恒定的壁温。

4.  实现温度方程。注意，离散的温度方程使用时间 $t^n$ 的速度分量求解。

5.  在动量方程和温度方程的时间积分之后，对两个场都应用边界条件。

6.  作为初始温度场，在稳态热传导解上施加一个小的（随机）扰动。合适的时间步长是多少？

7.  以适当的间隔保存速度分量和温度，以便制作视频进行可视化。

> $^7$参考量：$u_0 = \sqrt{h\beta g\Delta T}$，$t_0 = h/U_0$，$p_0 = \rho_0 u_0^2$，$T_0 = \Delta T$
> $^8$你应该直接求解修正压力。

### 7.6 进一步优化

8.  一旦你的代码能够运行，你可以尝试向你选择的大型语言模型（LLM）（如 ChatGPT、Gemini 等）询问如何优化它以使其运行得更快。将代码上传给 LLM，提供一些上下文，并请求可能的优化建议。尝试批判性地评估 LLM 的回答，选择一个可能的优化方案并实施它！

如果你在解决上述任务时遇到问题，以下提示可能会有所帮助：

- 1. 通过模拟一个受重力作用的库埃特流来验证水平周期性边界条件是否有效，该流动具有与腔体流动类似的边界条件。
- 2. 问题域的哪些区域决定了网格的大小？你能否通过在一个方向上使用更粗的网格来节省计算量？
- 3. 方程的哪些项决定了时间步长？思考一下数值傅里叶数和 CFL 数。你能动态地改变时间步长吗？时间步长如何依赖于瑞利数？
- 4. 流动达到稳态的合适判据是什么？

如果你想进一步优化代码以模拟更高的 $Ra$ 数，务必通过性能分析查看当前的瓶颈。你可以使用

```
pip install snakeviz
python -m cProfile -o temp.dat <PROGRAM>.py
snakeviz temp.dat
```

来探索代码的 CPU 使用情况。以下提示可能有助于你加速它。

#### 7.6.1 向量化数组访问/写入。

Python 是一种解释型语言。因此，`for` 循环效率极低。如果可能，始终尝试使用 Numpy 切片。

特别是对于大型数组，由于需要为中间结果分配数组，向量化的 NumPy 操作也可能比需要的慢。这可以通过使用 `numexpr` 库来避免，该库可以将诸如动量方程积分之类的操作加速一个数量级。

#### 7.6.2 使用自动时间步长控制。

为了在相同的计算量下覆盖更大的模拟时间，可以使用动态时间步长。这种方法在每个时间步长之前计算可能的最大时间步长大小，并相应地改变它。

为了确保稳定性，必须遵守 CFL 和傅里叶数。需要满足以下条件：

$$CFL_{x,\max} = |u|\Delta t/\Delta x \le 1.0,$$
$$CFL_{y,\max} = |v|\Delta t/\Delta y \le 1.0,$$
$$\sigma_{x,\max} = \nu\Delta t/\Delta x^2 \le 0.4,$$
$$\sigma_{y,\max} = \nu\Delta t/\Delta y^2 \le 0.4.$$

#### 7.6.3 在波数空间中求解网格周期性方向的泊松方程。

求解大型方程组效率相对较低。泊松方程的有限差分矩阵是稀疏的，但其中一些元素远离对角线，这排除了更高效的数值方法。

周期性方向上的傅里叶变换可用于在水平方向上解耦方程组，这样就不需要求解一个包含 $N_x \cdot N_y$ 个方程的大型系统，而是需要求解 $N_x$ 个由 $N_y$ 个方程组成的三对角系统。这要高效得多，因为三对角系统可以使用托马斯算法在 $\mathcal{O}(n)$ 时间内求解，而方程组求解器需要 $\mathcal{O}(n^3)$ 次运算。

回顾泊松方程 (144) 的中心差分离散化：

$$\frac{p^e_{i+1,j} - 2p^e_{i,j} + p^e_{i-1,j}}{\Delta x^2} + \frac{p^e_{i,j+1} - 2p^e_{i,j} + p^e_{i,j-1}}{\Delta y^2} = r_{i,j} \qquad (173)$$

其中 $r_{i,j}$ 是连续性方程的残差除以时间步长。

向量 $p_m$ 的离散傅里叶变换由下式给出

$$\hat{p}_k = \mathcal{F}(k) = \sum_{m=0}^{n-1} p_m \exp\left(-2\pi i \frac{mk}{n}\right) \qquad (174)$$

（其中 $i$ 是虚数单位）。我们现在使用离散傅里叶变换对于*周期性输入数据*的移位性质，该性质继承自连续傅里叶变换的卷积性质：

$$\hat{p}_{k+l} = \mathcal{F}(k+l) = \exp\left(\frac{2\pi}{n}ikl\right)\mathcal{F}(k) = \exp\left(\frac{2\pi}{n}ikl\right)\hat{p}_k \qquad (175)$$

对方程 (173) 沿索引 $i$ 进行傅里叶变换（利用傅里叶变换的线性性质）得到：

$$\frac{\hat{p}^c_{k+1,j} - 2\hat{p}^c_{k,j} + \hat{p}^c_{k-1,j}}{\Delta x^2} + \frac{\hat{p}^c_{k,j+1} - 2\hat{p}^c_{k,j} + \hat{p}^c_{k,j-1}}{\Delta y^2} = \hat{r}_{k,j}$$
$$\Leftrightarrow \frac{\exp\left(\frac{2\pi}{n_x}ik\right) - 2 + \exp\left(-\frac{2\pi}{n_x}ik\right)}{\Delta x^2}\hat{p}^c_{k,j} + \frac{\hat{p}^c_{k,j+1} - 2\hat{p}^c_{k,j} + \hat{p}^c_{k,j-1}}{\Delta y^2} = \hat{r}_{k,j}$$
$$\Leftrightarrow \frac{2\cos\left(\frac{2\pi}{n_x}k\right) - 2}{\Delta x^2}\hat{p}^c_{k,j} + \frac{\hat{p}^c_{k,j+1} - 2\hat{p}^c_{k,j} + \hat{p}^c_{k,j-1}}{\Delta y^2} = \hat{r}_{k,j} \qquad (176)$$

代入 $k = 0..n_x - 1$, $j = 0..n_y - 1$，这是关于压力修正的傅里叶变换的方程组。注意，方程组现在在第一个坐标上解耦了，即波数 $k$ 可以独立处理。

同样的过程可以应用于上边界和下边界的节点，其中规定了零壁面法向梯度（例如在 $j = 0$ 处）

$$\frac{p^c_{i+1,0} - 2p^c_{i,0} + p^c_{i-1,0}}{\Delta x^2} + \frac{p^c_{i,1} - p^c_{i,0}}{\Delta y} = r_{i,0} \qquad (177)$$
$$\Leftrightarrow \frac{2\cos\left(\frac{2\pi}{n_x}k\right) - 2}{\Delta x^2}\hat{p}^c_{k,0} + \frac{\hat{p}^c_{k,1} - \hat{p}^c_{k,0}}{\Delta y} = \hat{r}_{k,0} \qquad (178)$$

你可以使用 `np.fft.fft()` 对残差进行傅里叶变换。带状方程组可以使用 `scipy.linalg.solve_banded()` 高效求解（注意，系统矩阵 $A$ 需要采用特定格式）。在为每个波数求解得到的方程组后，使用 `np.fft.ifft()` 进行逆变换。确保将波数空间的解存储在复数 `np.ndarray` 中。

## 参考文献

Ferziger, J. H. and M. Perić (2008). *Computational Methods for Fluid Dynamics*. Springer Verlag.