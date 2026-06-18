

## Python 固体力学：笛卡尔坐标


## 第一章

## 引言

### 1.1 计算方法

本书是探索计算方法这一激动人心领域的系列丛书的一部分。其目标是为这一学科奠定坚实的基础，将理论原理与实际应用相结合。

该系列涵盖了科学、技术、工程和数学（STEM）教育以及各种科学和工程学科研究中使用的通用方法和技术。它是您获取计算方法知识的综合资源，涵盖了入门所需的理论、公式和编程技术。该系列丛书旨在让已完成小学和初中教育（大约九年学校教育）的读者也能轻松阅读，从数学基础卷开始。随着您逐步学习力学卷，您将能够利用计算方法来处理研究和设计项目。

得益于计算机技术的飞速发展，代码示例将贯穿整个系列，使得概念、理论和公式能够通过具有清晰可视化的实际示例生动地展示出来。最初，基础卷将主要使用Python语言，对于更高级的主题，可能会引入其他语言。通过有效利用代码，可以将更多时间用于理解核心原理，因为计算机将处理复杂的计算、繁琐的推导、耗时的操作和大量的数据处理，从而让您能够专注于更广泛的概念。

这种方法让您能够凭借扎实的理论基础和实践技能，探索计算方法的奇妙世界。

### 1.2 为何启动并贡献于本系列丛书

本系列丛书的主编G.R. Liu博士从事计算方法相关领域的工作已超过45年。他于1980年开发了第一个用于非线性问题的有限元（FEM）代码，此后在该领域发表了600多篇期刊论文和十几部专著。在多年研究、使用和开发计算方法之后，他开始思考如何帮助其他感兴趣的人以更有效、系统和顺畅的方式学习计算方法。他得出的结论是，开发本系列丛书是实现这一目标的最佳途径。

### 1.3 固体力学

本系列丛书的第1卷涵盖了计算方法中两个最重要的基石：*《数字与函数：理论、公式与Python代码》* [1]。第2卷涵盖了*《微积分：公式与Python求解》* [2]，它提供了强大的微分和积分工具。第3卷涵盖了*《材料力学：公式与Python求解》* [3]。第4卷涵盖了*《向量微积分：公式、应用与Python代码》*，它提供了强大的工具来研究标量或向量函数的关键影响，并揭示了基本物理定律的数学描述 [4]。本卷（第5卷）专注于固体力学，分析受载线性弹性固体中的应力和位移。

我们日常生活中使用的所有物理设备和结构都是由固体构成的。本书介绍了**固体力学**这一针对线性弹性材料的学科，它对于工程和科学领域的安全有效分析和设计至关重要。当固体材料受到力载荷时，它会经历应力、应变和变形，所有这些都表示为分布函数。如果设备设计不当，它可能无法承受预期的载荷，或者过于笨重，导致固体中的某些材料未被充分利用。固体力学研究固体材料内部力、应力、应变和变形之间的关系。

本书涵盖了固体力学的基本原理，重点分析固体在二维和三维空间中承受各种类型载荷时的力学行为。固体在笛卡尔坐标系中定义，可能具有特定的形状和约束。

本书详细解释了求解固体力学问题的方法和技术，进行了公式化，并通过大量示例和插图进行了演示。将介绍两种主要方法：应力法和位移法。Python既用于推导公式，也用于符号或数值求解，以及图形化绘制结果。

本书的内容可以通过不同的学习过程来消化，包括课堂教学、在线课程和自学。由于提供了Python代码，读者可以轻松地看到理论是如何公式化的，以及如何以公式、数值和图形的形式获得解决方案。读者还可以通过试验代码和进一步开发自己的代码来解决相关问题，从而加深理解。

本书采用Jupyter Notebook格式编写，因此理论、公式和编程都呈现在一个统一的文档中。这提供了一个易于阅读、练习、实践和进一步探索的环境。

本书的编写参考了[5, 6]（作者大学时使用的教材）、[7, 8]（博士和研究期间经常使用的参考书）以及[9, 10]（在大学教学时用作教材和参考书）。此外，维基百科是撰写本书的重要参考。NumPy和SymPy都被用于开发演示示例的代码。与ChatGPT、Gemini和DeepSeek的讨论在编码和准备本书方面也提供了帮助。

本书提供了大量示例；然而，向量微积分的应用非常广泛，所提供的示例和案例研究并非详尽无遗。

### 1.4 谁适合阅读本书

本书面向对学习计算方法以解决科学、工程和自然界问题感兴趣的初学者。目标读者包括任何STEM学科的大学生、研究生、研究人员和专业人士。工程师和从业人员也可能发现本书对于建立计算方法核心概念的坚实基础很有用。

建议读者首先阅读本系列丛书的第3卷*《材料力学》* [3]，或学习材料力学的入门课程。

本书是为人类读者编写的。未经作者许可，不得用于训练或测试任何自动化系统。

### 1.5 本书使用的代码

购买本书的读者可以直接联系作者 liugr100@gmail.com，在注册后请求免费获取包含代码（可能会更新）的Jupyter Notebook格式的软副本，用于学术用途。

**使用条件：** 以下条件适用于使用本书以及作者开发的代码（包括硬拷贝、软拷贝以及任何其他媒体或格式）：

-   **用户责任：** 用户应自行承担使用任何代码和技术部分所带来的任何风险。
-   **代码用途：** 代码主要用于演示概念，可能未针对效率或鲁棒性进行优化。许多代码未经第三方测试。
-   **有限使用：** 本书和代码仅供个人使用。未经作者许可，不得重新分发。
-   **无用户支持：** 不提供代码支持。
-   **引用：** 使用本书、代码、想法和技术时，需要正确引用和致谢。

这些代码通常依赖于各种外部包和模块。它们的行为可能受到Python和这些包版本的影响。版本不匹配可能是代码无法按预期运行的原因。如果遇到运行代码的问题，请检查所使用的包和模块的版本。您可以在Jupyter Notebook的代码单元格中验证版本。例如，要检查当前Python环境版本，您可以使用以下命令：

```
!python -V
```

Python 3.9.16

```
!jupyter notebook --version
```

## 1.6 版本问题排查

如果遇到版本不匹配错误，你可以调整代码以匹配特定版本，或在系统上安装所需版本。通常，使用错误信息在网上搜索可能的解决方案或线索会很有帮助。此外，大型语言模型在这方面也能派上用场。这是作者在处理代码执行问题时的首选方法。

由于我们的描述与代码单元格交织在一起，一个代码单元格通常可能依赖于之前的代码单元格。如果在运行某个单元格时遇到错误，请尝试运行它之前的单元格，以确保所有依赖项都已满足。

## 1.7 学习 Python

本书不涵盖 Python 基础知识，因为网上有许多可用资源。感兴趣的读者可以参考文献 [11] 的第 2 章和第 3 章，以获取关于使用 Python 进行科学计算的简明概述。由于 Python 相对容易学习，你可以在学习技术主题的同时，利用本书中的代码和示例来快速入门 Python。

## 1.8 外部模块或依赖项的使用

### Jupyter Notebook 中的模块导入：

章节中常用的模块在第一个代码单元格中导入，应在开始时执行。如果你遇到 **名称错误**（例如 `NameError: name 'sp' is not defined`），请返回到章节开头并执行该单元格，该单元格通常如下所示：

```
#常用外部模块位于文件夹 grbin 中的 commonImports 中
#将光标置于此单元格，然后按 Ctrl+Enter 以导入依赖项。

import sys                                    # 用于访问计算机系统
sys.path.append('../grbin/')                   # 更改为您系统中的目录

from commonImports import *                    # 从 '../grbin/' 导入依赖项
import grcodes as gr                           # 导入作者的模块
importlib.reload(gr)                           # 以防 grcodes 被修改

from continuum_mechanics import vector
from continuum_mechanics.solids import sym_grad, strain_stress
init_printing(use_unicode=True)                # 用于类似 Latex 的高质量打印

# 打印输出中的数字
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

上述单元格包含一个通用导入文件 `commonImports.py`（如下所示）。该文件包含本书中所有常用模块，有助于避免重复导入冗长的外部模块并减少冗余。通过在每个章节开头执行此单元格，你将确保在整个笔记本中所有必要的模块都可用：

```
# commonImports.py:
from __future__ import print_function
import numpy as np                # 用于数值计算
import sympy as sp                # 用于计算的 sympy 模块
import numpy.linalg as lg         # numpy 线性代数模块
import scipy.linalg as sg         # scipy 线性代数模块
import scipy.integrate as si
from scipy.stats import ortho_group
import importlib
import itertools
import inspect
import csv
import pandas as pd
import random
from IPython.display import display, Math

import autograd.numpy as anp      # 轻量封装的 numpy
from autograd import grad

from grcodes import drawArrow, plotfig, printM, printx # 常用函数

import math as ma
from sympy import sin, cos, exp, symbols, lambdify, init_printing, latex
from sympy import pi, Matrix, sqrt, oo, integrate, diff, Derivative
from sympy import MatrixSymbol, simplify, nsimplify, Function
from sympy import factor, expand, nsimplify, Matrix, ordered, hessian
from sympy.plotting import plot as splt
init_printing(use_unicode=True) # 用于类似 latex 的高质量打印格式

from matplotlib.ticker import MultipleLocator
import matplotlib.pyplot as plt   # 用于绘制图形
import matplotlib as mpl
```

**模块重载：** 虽然多次导入同一模块通常不会引起问题，但 Python 使用缓存，如果模块已加载，则会忽略后续导入。但是，如果你修改了已导入的模块并希望这些更改反映在代码中，则需要重新加载模块。这可以使用 `importlib.reload()` 函数完成：

```
# grcodes 已作为 gr 导入，当 grcodes 被修改时重新加载它
importlib.reload(gr)    # 这也包含在第一个代码单元格中
```

### 检查已导入的模块：

要查看已导入模块中的代码，你可以简单地取消注释以下内容（它可能会产生很长的输出）：

```
import inspect
#source_code = inspect.getsource(gr)   # 查看 gr 模块中的所有内容
source_code = inspect.getsource(gr.displacement2stress)   # 查看一个函数。
print(source_code)
```

```
def displacement2stress(X, G, v, U):
    '''Compute the stresses for given displacements
       U: array like with u, v, w.
       G: shear modulus, v: Poisson's ratio.
       It returns 6 stress components in a list.
    '''
    x, y, z = X
    u, v, w = U
    #G = E/(2*(1+v))                     # Use G for more concise formulas
    e = u.diff(x) + v.diff(y) + w.diff(z)   # volume strain (disp. div.)
    σxx = (2*G*(v/(1-2*v)*e+u.diff(x)))
    σyy = (2*G*(v/(1-2*v)*e+v.diff(y)))
    σzz = (2*G*(v/(1-2*v)*e+w.diff(z)))
    σyz = (G*(w.diff(y)+v.diff(z)))
    σxz = (G*(w.diff(x)+u.diff(z)))
    σxy = (G*(v.diff(x)+u.diff(y)))

    return [σxx, σyy, σzz, σyz, σxz, σxy]
```

### 编辑代码：

- 你可以使用任何文本编辑器查看和修改代码。
- 或者，将代码复制到 Jupyter Notebook 中的单元格并直接编辑。

**使用已导入模块中的函数：** 要使用已导入模块中的函数，你通常使用点 (.) 将模块名与函数名组合。例如，如果你导入一个名为 `gr` 的模块，其中包含一个名为 `printx` 的函数，你可以这样使用它：

```
x = 8
gr.printx('x')       # 当使用 gr. 时，printx() 来自 grcodes 模块
```

x = 8

## 1.9 使用 help()

**探索模块和对象：** 要在导入模块后访问有关模块或模块内对象的详细信息，你可以使用 `help()` 函数。这是探索不同模块中可用功能和属性的有用方法。例如：

```
help(gr.strain2stress)
```

Help on function strain2stress in module grcodes:

strain2stress(E, v, ε)
    3D constitutive equation, from strains to stresses

**代码注释：** 本书中的代码单元格包含用于额外解释的注释。这些注释以井号 (#) 标记，放置在单元格的右侧，以在提供快速参考和指导的同时尽量减少干扰。

## 参考文献

- [1] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [2] G.R. Liu, *Calculus: Formulations and Solutions with Python*, World Scientific, New Jersey, 2025.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Vector Calculus: Formulation, Applications, and Python Codes*, World Scientific, New Jersey, 2025.
- [5] S. Timoshenko and J.N. Goodier, *Theory of Elasticity*, McGraw-Hill, New York, 1970. Available online http://books.google.com/books?id=yFISAAAAIAAJ&dq=theory+of+elasticity&ei=ICiKSsr3G4jwkQSbxMyPCg.
- [6] Z.L. Xu, *Elasticity*, Vol. 1 & 2, People's Publisher, China, 1979.
- [7] J.D. Achenbach, *Wave Propagation in Elastic Solids*, North-Holland, Amsterdam, 1984.
- [8] Y.C. Fung, *Foundations of Solid Mechanics*, Prentice-Hall of India, New Delhi, 1968.
- [9] A.P. Boresi, K. Chong and J.D. Lee, *Elasticity in Engineering Mechanics*, John Wiley & Sons, New York, 2010.
- [10] A.P. Boresi, R.J. Schmidt and O.M. Sidebottom, *Advanced Mechanics of Materials*, John Wiley & Sons, New York, 1985.
- [11] G.R. Liu, *Machine Learning with Python: Theory and Applications*, World Scientific, New Jersey, 2023.

## 第二章

## 二维固体的应力方法

我们导入本章后续使用所需的外部模块和依赖项。

```python
# 将光标置于此单元格，按 Ctrl+Enter 导入依赖项。
import sys
sys.path.append('../grbin/')  # 更改为您系统中的目录

from commonImports import *  # 从 '../grbin/' 导入依赖项
import grcodes as gr          # 导入作者的模块
importlib.reload(gr)          # 当 grcodes 被修改时，重新加载

init_printing(use_unicode=True)  # 用于类似 Latex 的高质量打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

## 2.1 引言

在工程应用中，固体力学中的大多数问题都是在笛卡尔坐标系中建立和求解的。这些问题包括一维（1D）、二维（2D）和三维（3D）情况。求解这些问题涉及确定必须满足控制平衡方程和相容方程的位移和应力，以及应力边界条件（SBCs）和位移边界条件（DBCs）。本章讨论用于解决这些问题的各种技术，重点关注二维问题和在笛卡尔坐标系中定义的应力方法。问题域被限制在楔形的三个边界段或矩形的四个边界段内。

本章写作参考了文献 [1,2]，这是作者大学时的教科书；文献 [3, 4]，作者在博士和研究工作中经常使用的参考书；以及文献 [5,6]，在大学教学时用作补充教科书和参考书。

对于一维问题，我们有系统的方法和代码来求解，如文献 [7] 中详细讨论的那样。本章重点讨论二维问题。过程变得显著复杂，但基本策略是将二维问题转化为类似一维的问题，然后求解。通过这种方法，我们可以更有效地驾驭应力方法的复杂性。

典型的应力方法使用一个称为**应力函数**的函数，它允许将控制方程简化为更简单的形式。在此，我们介绍用于求解几个具有矩形域问题的应力方法，包括著名的经典二维悬臂梁问题 [1]。

## 2.2 基本方程

为了使解析方法有效，我们通常需要单独处理方程。因此，我们将使用这些方程的显式符号，而不是简洁的指标符号。本节列出了本章所需的方程。这些方程的详细推导可在文献 [7] 的第 6 章中找到。

### 2.2.1 平衡方程

考虑一个在笛卡尔坐标 $x$ 和 $y$ 中定义的二维域 $\Omega$ 中的应力分析问题。**平衡方程**用应力显式表示为

$$\frac{\partial}{\partial x}\sigma_{xx}(x, y) + \frac{\partial}{\partial y}\sigma_{yx}(x, y) + b_x = 0 \qquad (2.1\text{a})$$

$$\frac{\partial}{\partial x}\sigma_{xy}(x, y) + \frac{\partial}{\partial y}\sigma_{yy}(x, y) + b_y = 0 \qquad (2.1\text{b})$$

其中 $\sigma_{ij}(i, j = x, y)$ 是作用在 $i$ 平面上沿 $j$ 方向的应力分量，$b_i(i = x, y)$ 是分布在二维域 $\Omega$ 上沿 $i$ 方向的体力分量。方程 (2.1) 是一组关于应力的一阶偏微分方程（PDEs）。

### 2.2.2 边界条件

通常，固体力学问题涉及边界条件，被视为一个边值问题。在包围二维固体域 $\Omega$ 的边界 $\Gamma$ 上，某些部分可能施加牵引力，而其他部分则指定位移。在求解问题时必须强制执行这些条件。因此，边界 $\Gamma$ 通常分为两部分：施加牵引力的 $\Gamma_t$ 和指定位移的 $\Gamma_u$。

#### 2.2.2.1 应力边界条件

二维问题的**应力边界条件**（SBCs）可以写为

$$t_x = n_1\sigma_{xx} + n_2\sigma_{yx}$$
$$t_y = n_1\sigma_{xy} + n_2\sigma_{yy}$$
(2.2)

其中 $t_i$ ($i = x, y$) 是边界 $\Gamma_t$ 上的牵引力，$n_1$ 和 $n_2$ 是边界曲线在感兴趣点处外法线的方向余弦。

为了找到位移解，还必须指定位移边界条件。

#### 2.2.2.2 位移边界条件

**位移边界条件**（DBCs）可以表示如下：

$$u_i = u_{\Gamma i} \quad (i = x, y) \quad \text{on } \Gamma_u \subset \Gamma$$
(2.3)

其中 $u_{\Gamma i}$ 是边界 $\Gamma_u$ 上指定的位移 $u_i$，它们可能为零也可能不为零。

在某些情况下，我们可能在边界的部分区域指定位移分量的导数：

$$\frac{\partial u_i}{\partial x_j} = \frac{\partial u_{\Gamma i}}{\partial x_j} \quad (i, j = x, y) \quad \text{on } \Gamma_u \subset \Gamma$$
(2.4)

其中 $\frac{\partial u_{\Gamma i}}{\partial x_j}$ 是边界 $\Gamma_u$ 上位移 $u_i$ 对 $x_j$ 的指定导数，它们可能为零但不一定为零。

对于二维固体，通常有三个与刚体运动相关的自由度。因此，为了获得静态问题的确定位移，至少需要三个 DBCs。对于我们在本章的研究，我们通常固定一个特定点处的 $u$ 和 $v$ 以及它们的一个偏导数。或者，可以在一个点固定 $u$ 和 $v$，然后在另一个点固定 $u$ 或 $v$。关键点是，在施加 DBCs 后，固体不能发生刚体运动，确保固体中的任何位移都会导致应变，从而产生应力。

### 2.2.3 本构方程

二维固体力学问题主要分为两类：**平面应力**和**平面应变**问题。通常，为一种类型找到的解可以转换为另一种类型。关于它们的差异和转换方法的详细讨论可在文献 [7] 中找到。在此，我们列出两者的**本构方程**。

考虑二维平面应力问题，其中非零应力都在 $x-y$ 平面内。通常，二维固体是一个薄板，仅在 $x-y$ 平面内受力。本构方程，或应变-应力关系，可以写为

$$\varepsilon_{xx} = \frac{1}{E}(\sigma_{xx} - \nu\sigma_{yy})$$
$$\varepsilon_{yy} = \frac{1}{E}(\sigma_{yy} - \nu\sigma_{xx})$$
$$\varepsilon_{xy} = \frac{1}{2G}\sigma_{xy} = \frac{1+\nu}{E}\sigma_{xy}$$

其中 $E$ 是杨氏模量，$G$ 是剪切模量，$\nu$ 是材料的泊松比，$\sigma_{ij}$ ($i,j = x,y$) 是由于 $j$ 方向变形而在 $i$ 方向作用的应力分量 [7]。

对于平面应变问题，其中非零应变都在 $x-y$ 平面内，这种情况通常发生在长而均匀的三维固体中，这些固体受到沿 $z$ 轴保持恒定的力，例如水坝的情况。本构方程可以写为

$$\varepsilon_{xx} = \frac{1}{E}[(1-\nu^2)\sigma_{xx} - \nu(1+\nu)\sigma_{yy}]$$
$$\varepsilon_{yy} = \frac{1}{E}[(1-\nu^2)\sigma_{yy} - \nu(1+\nu)\sigma_{xx}]$$
$$\varepsilon_{xy} = \frac{1+\nu}{E}\sigma_{xy}$$

如方程 (2.5) 和 (2.6) 所示，差异在于与这些正应力相关的材料系数。

对于稳定的弹性固体材料（非零 $E$ 和 $G$），这些**应变-应力**关系可以简单地求逆以获得**应力-应变**关系，详细表达式可在文献 [7] 的第 5 章中找到。

### 2.2.4 *应变-位移关系*

一旦通过本构方程从应力确定了应变，就可以获得位移。这是通过求解**应变-位移关系**来完成的，该关系表示位移梯度的对称部分（参见文献 [7] 的第 4 章）：

$$\varepsilon_{xx} = \frac{\partial u}{\partial x}, \quad \varepsilon_{yy} = \frac{\partial v}{\partial y}$$
$$\varepsilon_{xy} = \frac{1}{2} \left( \frac{\partial u}{\partial y} + \frac{\partial v}{\partial x} \right)$$
(2.7)

这实际上是一组一阶偏微分方程。为了求解位移分量，假设应变已知，我们需要进行积分，这可以使用 SymPy [8] 轻松完成。这种积分引入了**未知常数**或**未知函数**。

### 2.2.5 *应变和应力的相容方程*

**应变相容方程**用应变显式表示为

$$\frac{\partial^2 \varepsilon_{xx}}{\partial y^2} + \frac{\partial^2 \varepsilon_{yy}}{\partial x^2} = 2 \frac{\partial^2 \varepsilon_{xy}}{\partial x \partial y}$$
(2.8)

这可以通过对方程 (2.7) 进行简单的微分推导得出，如文献 [7] 中详细说明的那样。以下过程将其用应力表示。

将方程 (2.5) 代入方程 (2.8) 得到

$$\frac{\partial^2}{\partial y^2}(\sigma_{xx} - \nu \sigma_{yy}) + \frac{\partial^2}{\partial x^2}(\sigma_{yy} - \nu \sigma_{xx}) = 2(1 + \nu) \frac{\partial^2}{\partial x \partial y} \sigma_{xy}$$
(2.9)

将平衡方程 (2.1a) 对 $x$ 求导，将平衡方程 (2.1b) 对 $y$ 求导，然后将所得方程相加得到

$$2 \frac{\partial^2}{\partial x \partial y} \sigma_{xy} = - \frac{\partial^2}{\partial x^2} \sigma_{xx} - \frac{\partial^2}{\partial y^2} \sigma_{yy} - \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} \right)$$
(2.10)

将式 (2.10) 代入式 (2.9) 可得

$$\frac{\partial^2(\sigma_{xx} - \nu\sigma_{yy})}{\partial y^2} + \frac{\partial^2(\sigma_{yy} - \nu\sigma_{xx})}{\partial x^2} = (-1 - \nu)\left(\frac{\partial^2\sigma_{xx}}{\partial x^2} + \frac{\partial^2\sigma_{yy}}{\partial y^2}\right) - (1 + \nu)\left(\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y}\right) \quad (2.11)$$

所有带有红色 $\nu$ 的项相互抵消，从而得到

$$\frac{\partial^2\sigma_{xx}}{\partial y^2} + \frac{\partial^2\sigma_{yy}}{\partial x^2} = -\left(\frac{\partial^2\sigma_{xx}}{\partial x^2} + \frac{\partial^2\sigma_{yy}}{\partial y^2}\right) - (1 + \nu)\left(\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y}\right) \quad (2.12)$$

化简后得到

$$\underbrace{\left(\frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2}\right)}_{\nabla^2} (\sigma_{xx} + \sigma_{yy}) = -(1 + \nu)\left(\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y}\right) \quad (2.13)$$

或

$$\nabla^2(\sigma_{xx} + \sigma_{yy}) = -\underbrace{(1 + \nu)}_{\kappa_\nu} \left(\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y}\right) \quad (2.14)$$

其中 $\nabla^2$ 是 **拉普拉斯算子**。式 (2.14) 是 **平面应力** 问题的 **应力相容方程**，在使用应力法时必须满足此方程。如果体力 ($b_i$) 为零或常数，则有

$$\nabla^2(\sigma_{xx} + \sigma_{yy}) = 0 \quad (2.15)$$

这就是著名的关于 $(\sigma_{xx} + \sigma_{yy})$ 的拉普拉斯方程，它代表了二维应力张量的迹。

类似的过程可用于推导 **平面应变** 问题的 **应力相容方程**。在这种情况下，我们使用式 (2.6) 给出的应变-应力关系。结果如下：

$$\nabla^2(\sigma_{xx} + \sigma_{yy}) = -\underbrace{\frac{1}{1 - \nu}}_{\kappa_\nu} \left(\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y}\right) \quad (2.16)$$

此结果也可以通过将式 (2.14) 中的 $\nu$ 替换为 $\frac{\nu}{(1-\nu)}$ 得到。

此后，我们使用参数 $\kappa_\nu$，它仅取决于材料的泊松比，以确保推导出的表达式同时适用于平面应力和平面应变问题。

$$\kappa_{\nu} = 1 + \nu \quad \text{平面应力}$$
$$\kappa_{\nu} = \frac{1}{1 - \nu} \quad \text{平面应变}$$

统一的应力相容方程如下：

$$\nabla^2(\sigma_{xx} + \sigma_{yy}) = -\kappa_{\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} \right)$$

因此，如果求解了式 (2.18)，则该解同时适用于平面应力和平面应变问题。

请注意，式 (2.14) 和 (2.16) 的右侧是体力矢量的散度（乘以常数 $-\kappa_{\nu}$）。这意味着正应力之和的拉普拉斯量与体力的散度成正比。由于矢量的散度是固体中某一点的固有物理性质——它指示该矢量是向内收敛还是向外发散——因此它不受坐标系选择的影响（参见参考文献 [9] 中的第 2 章）。在进行坐标变换以获得极坐标系中的方程时，可以利用这一特性 [12]。

## 2.3 固体力学问题的应力法

对于给定的固体力学问题，应力法中需要求解的方程包括：

- 微分形式的平衡方程，式 (2.1)，它将体力与内部应力联系起来。
- 应力边界条件 (SBCs)，式 (2.2)，它将边界牵引力与边界上的应力联系起来。
- 相容方程 (2.8) 或 (2.18)，它对应变或应力分量施加约束。
- 积分平衡方程，它将边界上的力与固体内部的内力联系起来。这些也称为力边界条件 (FBCs)。
- 位移边界条件 (DBCs)，式 (2.3) 和 (2.4)，当需要位移解时，它对位移施加约束。

通常，应力边界条件施加在较长的边界上，并且必须在边界的每一点上都成立；而力边界条件则以积分形式（不是在每一点上）施加在较短的边界上。

由于该方程组是用应力表示的，因此有三个未知的应力分量。这种将应力作为主要未知量的方法被称为 **应力法**。它通常引入一个应力函数 $\phi(x, y)$，称为 **艾里应力函数**。所有三个未知的应力分量都通过微分方程用这个单一的应力函数表示，从而将问题转化为求解应力函数的问题。

### 2.3.1 *有势体力*

施加在固体上的力是一个矢量量，它形成一个力场。一种特殊但经常遇到的力场类型称为梯度场。由于这样的场具有一个标量势函数，因此也被称为有势力场。关于梯度场以及与这些场相关的矢量函数类型的研究，可以在参考文献 [9] 中找到。

考虑体力具有势的情况；它们可以写成

$$b_x = -\frac{\partial \varphi}{\partial x}, \quad b_y = -\frac{\partial \varphi}{\partial y} \qquad (2.19)$$

其中 $\varphi(x, y)$ 是体力的势函数。它是一个标量函数，对于任何给定的有势力都可以确定。

对式 (2.19) 取偏导数，我们得到

$$\frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} = -\nabla^2 \varphi \qquad (2.20)$$

这意味着有势体力矢量的散度是其势函数的负拉普拉斯量。

### 2.3.2 *用应力函数表示的应力*

使用式 (2.19)，平衡方程 (2.1) 变为

$$\frac{\partial}{\partial x}(\sigma_{xx} - \varphi) + \frac{\partial}{\partial y}\sigma_{yx} = 0 \qquad (\text{a})$$
$$\frac{\partial}{\partial y}(\sigma_{yy} - \varphi) + \frac{\partial}{\partial y}\sigma_{xy} = 0 \qquad (\text{b}) \qquad (2.21)$$

很明显，如果我们将 $(\sigma_{xx} - \varphi)$、$(\sigma_{yy} - \varphi)$ 和 $\sigma_{xy}$ 视为一组新的应力，我们就得到了一组体力为零的平衡方程。

请注意，上述方程的左侧都是偏导数，右侧为零，因此称为齐次方程。因此，我们可以用一个任意函数 $\phi(x, y)$ 写出一个可能的应力解，如下所示：

$$\sigma_{xx} - \varphi = \frac{\partial^2 \phi}{\partial y^2}, \quad \sigma_{yy} - \varphi = \frac{\partial^2 \phi}{\partial x^2}, \quad \sigma_{xy} = -\frac{\partial^2 \phi}{\partial x \partial y} \qquad (2.22)$$

将式 (2.22) 代回式 (2.21) 可以很容易地验证这一点。上述方程表明，应力可以从应力函数的二阶导数计算得出。

请注意：

> 应力函数中包含的任何线性函数 $ax + by + c$ 由于二阶偏导数，对应力没有任何贡献。

将式 (2.22) 中的前两个方程相加得到

$$\sigma_{xx} + \sigma_{yy} = \frac{\partial^2 \phi}{\partial x^2} + \frac{\partial^2 \phi}{\partial y^2} + 2\varphi = \nabla^2 \phi + 2\varphi \qquad (2.23)$$

应力的迹现在用应力函数表示（$\varphi$ 通常是给定的）。

### 2.3.3 应力函数的控制方程

很明显，式 (2.22) 中的应力满足平衡方程 (2.21)。然而，解还必须满足相容方程。因此，我们也可以用应力函数来表示相容方程。

将式 (2.23) 代入式 (2.18)，我们得到

$$\nabla^2(\sigma_{xx} + \sigma_{yy}) = \nabla^2(\nabla^2 \phi + 2\varphi)$$
$$= \nabla^4 \phi + 2\nabla^2 \varphi = -\kappa_{\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} \right) \qquad (2.24)$$

由此得到（借助式 (2.19) 和 (2.20)）

$$\nabla^4 \phi = -2\nabla^2 \varphi - \kappa_{\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} \right) = -\kappa'_{\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} \right) \qquad (2.25)$$

其中 $\kappa'_{\nu} = \kappa_{\nu} - 2$，仅取决于材料的泊松比。利用式 (2.17)，我们得到

$$\kappa'_{\nu} = \nu - 1 \quad \text{平面应力}$$
$$\kappa'_{\nu} = \frac{2\nu - 1}{1 - \nu} \quad \text{平面应变} \tag{2.26}$$

式 (2.25) 被称为**双调和方程**。对于给定的体力，其右侧是已知的。

双调和算子 $\nabla^4$ 定义如下：

$$\nabla^4 = \left( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \right) \left( \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} \right)$$
$$= \frac{\partial^4}{\partial x^4} + 2\frac{\partial^4}{\partial x^2 \partial y^2} + \frac{\partial^4}{\partial y^4} \tag{2.27}$$

式 (2.25) 表明，应力函数的双调和量与力矢量场的散度成正比。这也可以写成

$$\nabla^4 \phi = \kappa'_{\nu} \nabla^2 \varphi \tag{2.28}$$

式 (2.25) 或 (2.28) 控制着应力函数 $\phi$ 的行为。它表示用 $\phi$ 表达的相容方程。当体力为常数时，式 (2.28) 简化为

$$\nabla^4 \phi = 0 \tag{2.29}$$

这是一个齐次方程，其中 $\nabla^4 \phi$ 是 $\phi$ 的双调和量。这意味着对于常体力（包括零体力）矢量场，$\phi$ 的双调和量必须为零。

## 2.3.4 一些应力函数

现在，我们的问题变成了寻找满足式 (2.29) 的应力函数 $\phi$。如参考文献 [10] 所述，我们可以使用基函数来构造应力函数。因此，我们需要找到 $\phi$ 可能的基函数。我们将此类基函数称为双调和基函数（BBFs）。每个 BBF 都满足双调和方程，因此一组 BBF 的任何线性组合都构成一个满足双调和方程的候选应力函数。可能的 BBF 包括多项式 BBF 和双调和函数 BBF。

## 2.3.5 多项式基函数

下面列出了一些满足式 (2.29) 的已知多项式 BBF。这些 BBF 的任何项都可以用作候选，通过线性组合形成应力函数 $\phi(x, y)$：

$1, x, y, xy, x^2, y^2, x^3, yx^2, xy^2, y^3$ & $\le$ 三阶 \n$(3x^2y^2 - x^4), x^3y, xy^3, (3x^2y^2 - y^4), (x^4 - y^4)$ & 四阶 \n$(5x^2y^3 - y^5), (x^3y^2 - xy^4), (5x^4y - y^5), (x^5 - 5xy^4)$ & 五阶 \n$(5x^3y^3 - 3x^5y), (x^6 - 10x^4y^2 + 5x^2y^4), (xy^5 - x^5y), (2x^6 - 15x^4y^2 + y^6)$ & 六阶 \n$(35x^4y^3 - 42x^2y^5 + 3y^7), (3x^5y^2 - 10x^3y^4 + 3xy^6), (7x^6y - 21x^2y^5 + 2y^7), (x^7 - 35x^3y^4 + 14xy^6)$ & 七阶 \n$(7x^5y^3 - 14x^3y^5 + 3xy^7), (7x^6y^2 - 35x^4y^4 + 21x^2y^6 - y^8), (x^7y - 7x^3y^5 + 2xy^7), (x^8 - 70x^4y^4 + 56x^2y^6 - 3y^8)$ & 八阶 \n$\dots\dots$ &

(2.30)

BBF 是由给定阶数（例如 $n$ 阶）的完全多项式集生成的。这样一组完全多项式将包含 $n + 1$ 个二项式项（参见帕斯卡三角或杨辉三角）。例如，要生成五阶 BBF，我们使用集合

$(y^5, xy^4, x^2y^3, x^3y^2, x^4y, x^5)$ & (2.31)

其中二项式中 $x$ 和 $y$ 的阶数和始终为 5，并且该集合包含所有可能的此类项。我们发现，对于大于或等于 5 的阶数，总是有 4 个满足 $\nabla^4 \phi = 0$ 的基多项式函数。这是因为双调和算子是四阶的完全微分。因此，剩余二项式集合的阶数将始终为 $(n+1) - 4$。条件 $\nabla^4 \phi = 0$ 导致 $n - 3$ 个方程。因此，双调和基多项式函数将始终为 $(n+1) - (n-3) = 4$ 个多项式。

生成和测试 BBF 的过程在下一节的 Python 代码中提供。可以使用 `create_nbf()` 函数生成任意阶的 BBF。我们还注意到以下几点：

1.  应力函数不是唯一的。高达三阶单项式（式 (2.30) 中绿色和蓝色字体）的任何项及其任意线性组合都可以添加到应力函数中。
2.  前三个基函数中的任何一个：1, x, y（式 (2.30) 中绿色字体）及其线性组合不会对任何应力产生贡献，因为应力与 ϕ 的二阶偏导数有关，如式 (2.22) 所示。因此，在将应力函数用于固体力学问题时，可以省略这些项。换句话说，我们只使用蓝色和黑色字体的项。

由三角函数和双曲函数与任意常数 λ 组成的双调和函数也可以用作基函数来构造应力函数。例如：

cos(xλ) cosh(yλ), cos(yλ) cosh(xλ), sin(xλ) cosh(yλ), cos(yλ) sinh(xλ),
x cos(xλ) cosh(yλ), x cos(yλ) cosh(xλ), y cos(xλ) cosh(yλ), y cos(yλ) cosh(xλ),
x sin(xλ) cosh(yλ), x cos(yλ) sinh(xλ), sin(xλ) cosh(yλ), y cos(yλ) sinh(xλ),
......

(2.32)

这些 BBF 满足双调和方程，可以使用以下代码片段进行确认。请注意，前四个也是调和基函数。用于测试调和函数和双调和函数的实用代码片段 `nabla_f()` 如下，其功能不言自明。

```python
def nabla_f(f, X, dfn = 2, smplfy=1):
    '''Compute the nabla operator ∇^2 (dfn = 2) or ∇^4 (dfn = 4) on
       (sympy) function f defined in 2D (dim = 2) or 3D (dim = 3).
       smplfy=1: use sp.simplify(); =2 use sp.expand() for polynomials.
       return: nf - the nabla of f.
    '''
    #x, y, z = sp.symbols("x, y, z")
    dim = len(X)
    smpfy = sp.simplify if smplfy == 1 else sp.expand
    if dim == 2:                                    # 2D
        x, y = X
        if dfn == 2:
            n2f=smpfy((f.diff(x,2)+f.diff(y,2)))   # ∇^2
            nf = n2f
        elif dfn == 4:                              # ∇^4
            n2f=smpfy((f.diff(x,2)+f.diff(y,2)))   # ∇^2
            n4f=smpfy((n2f.diff(x,2)+n2f.diff(y,2)))
            nf = n4f
        else: print(f'dfn must be set either 2 or 4')
    elif dim == 3:                                  # 3D
        x, y, z = X
        if dfn == 2:
            n2f=smpfy((f.diff(x,2)+f.diff(y,2)+f.diff(z,2)))    # ∇^2
            nf = n2f
        elif dfn == 4:                                            # ∇^4
            n2f=smpfy((f.diff(x,2)+f.diff(y,2)+f.diff(z,2)))    # ∇^2
            n4f=smpfy((n2f.diff(x,2)+n2f.diff(y,2)+n2f.diff(z,2)))
            nf = n4f
        else: print(f'dfn must be set either 2 or 4')
    else: print(f'dim must be set either 2 or 3')
    return nf
```

```python
# Perform some tests:

x, y, z = sp.symbols("x, y, z")
λ = sp.symbols("λ", real=True)
X = sp.Matrix([x, y])
BBFs = sp.Matrix([ cos(λ*x)*cosh(λ*y),  cos(λ*y)*cosh(λ*x),    #∇^4 BBFs.
                   sin(λ*x)*cosh(λ*y),  cos(λ*y)*sinh(λ*x),
                   x*cos(λ*x)*cosh(λ*y), x*cos(λ*y)*cosh(λ*x),
                   y*cos(λ*x)*cosh(λ*y), y*cos(λ*y)*cosh(λ*x),
                   x*sin(λ*x)*cosh(λ*y), x*cos(λ*y)*sinh(λ*x),
                   y*sin(λ*x)*cosh(λ*y), y*cos(λ*y)*sinh(λ*x)])
#display(Math(f" \text{{Biharmonic BBFs}}={latex(BBFs.T)}"))

HBFs = sp.Matrix(BBFs[:4])    # first 4 are also harmonic basis functions

# Check whether any f satisfies  ∇^4 f = 0. Example:
d4BBFs = gr.nabla_f(BBFs, X, dfn=4, smplfy=2)
display(Math(f" \text{{$\nabla^4$ (BBFs) = 0? }}{latex(d4BBFs.T)}"))
d2HBFs = nabla_f(HBFs, X, dfn=2, smplfy=2)
display(Math(f" \text{{$\nabla^2$ (HBFs) = 0? }}{latex(d2HBFs.T)}"))
```

$\nabla^4$ (BBFs) = 0? [0 0 0 0 0 0 0 0 0 0 0 0]

$\nabla^2$ (HBFs) = 0? [0 0 0 0]

## 2.3.6 双调和基函数的实用工具

为了高效地开发 `create_nbf()` 函数，我们编写了一些辅助代码。`nabla_f()`（如上所示）计算在 2D 或 3D 中定义的任何给定 SymPy 函数上的纳布拉算子 $\nabla^2$ 或 $\nabla^4$。如上所述，对于生成 BBF，我们只需要 2D 中的 $\nabla^4$。在后面的章节中，这些 Python 函数将用于 3D 问题。

另一个实用代码是用于为 2D 或 3D 函数创建给定阶数的单项式基的 `polyBases()`，其功能也不言自明。

```python
def polyBases(order, X):
    '''Create polynomial bases of a given order for 2D (dim=2)
    or 3D (dim=3)
    '''
    dim = len(X)
    if dim == 2:
        x, y = X
        basis = Matrix([x**i * y**(order-i) for i in range(order+1)])
    elif dim == 3:
        x, y, z = X
        basis = Matrix([x**i*y**j*z**k for i in range(order+1) for j in
            range(order+1) for k in range(order+1) if i+j+k==order])
    else: print(f'dim must be set either 2 or 3')
    #print(f"Polynomials bases, complete order {order}:\n {basis.T}")
    return basis
```

## 2.3.7 创建多项式基函数的代码

以下函数 `create_nbf()` 创建满足 $\nabla^2 f_b = 0$ 或 $\nabla^4 f_b = 0$ 的多项式基函数，定义在 2D 或 3D 域中。它将用于为应力函数创建 BBF，并在第 4 章中用于位移势函数和位移函数。

```python
def create_nbf(order, X, dfn=4, dim=3):
    '''Creates polynomial basis functions that satisfy
    \nabla^2=0  (dfn=2, order>=2) or \nabla^4=0 (dfn=4, order>=4) defined in
    2D (dim=2) or 3D (dim=3).
    return: polynomial basis functions, nbf (sympy Matrix).
    '''
    dim = len(X)
    print(f'Dimension={dim}, order={order}, \nabla^{dfn}')
    if dim == 3:
        x, y, z = X
        \psi = sp.Function("\psi")(x, y, z)           # a displacement-function
    if dim == 2:
        x, y = X
        \psi = sp.Function("\psi")(x, y)             # a displacement-function

    c = sp.symbols("c0:99")    # coeffs., define more than what we need

    # create polynomial bases of the same given order
    basis = polyBases(order, X)
    #print(f"Polynomials bases, complete order {order}:\n {basis.T}")
```

## 2.3.8 示例：生成双调和基函数（BBFs）

以下代码片段使用 `create_nbf()` 函数生成 BBFs：

```python
x, y, z = sp.symbols("x, y, z")
X = sp.Matrix([x, y])
order = 9                     # 双调和基函数的阶数
BBFs = create_nbf(order, X, dfn=4)  # ∇^4 双调和基函数
display(Math(f"\text{{9阶 BBFs, 1, 2}}={latex(BBFs.T[:2])}"))
display(Math(f"\text{{9阶 BBFs, 3, 4}}={latex(BBFs.T[2:])}"))
```

维度=2，阶数=9，∇^4=4
常数数量=10，应为10
∇^4 ψ=0 吗？矩阵([[0]])！基函数数量=4

9阶 BBFs, 1, 2
= [x^6 y^3 - 3x^4 y^5 + \frac{9x^2 y^7}{7} - \frac{y^9}{21}, x^7 y^2 - 7x^5 y^4 + 7x^3 y^6 - xy^8]

9阶 BBFs, 3, 4
= [x^8 y - 14x^4 y^5 + 8x^2 y^7 - \frac{y^9}{3}, x^9 - 126x^5 y^4 + 168x^3 y^6 - 27xy^8]

可以将第一项乘以21，第三项乘以3以消除分数。由于这些项用作基函数，任何常数因子都不会影响其使用。检查一个函数是否为双调和函数是一个好习惯。示例代码片段如下：

```python
# 检查函数 f 是否满足 ∇^4 f = 0。示例：
d4BBFs = nabla_f(BBFs, X, dfn=4, smplfy=2)
display(Math(f"\text{{$∇^4$ (BBFs) = 0? }}{latex(d4BBFs.T)}"))
```

∇^4 (BBFs) = 0? [0 0 0 0]

请注意，公式 (2.30) 中给出的低阶单项式无法使用 `create_nbf()` 生成。这些是直接写出的。我们可以使用以下代码检查这些项是否满足公式 (2.29)：

```python
bfs = polyBases(3, X)                     # 生成基函数
display(Math(f"\text{{ 单项式 = }}{latex(bfs.T)}"))
d4bfs = nabla_f(bfs, X, dfn=4, smplfy=2)  # 检查 ∇^4 f = 0。
display(Math(f"\text{{$∇^4$ (单项式) = 0? }}{latex(d4bfs.T)}"))
```

单项式 = $[y^3 \ xy^2 \ x^2y \ x^3]$
$\nabla^4$ (单项式) = 0? $[0 \ 0 \ 0 \ 0]$

## 2.4 使用应力函数的求解过程

使用应力函数的一般求解过程如下：

1.  通过公式 (2.30) 中给出的一些 BBFs 或使用 `create_nbf()` 生成的 BBFs 的线性组合（包含未知常数）来找到一个应力函数。可以根据问题设置和经验选择更合适的 BBFs。
2.  使用公式 (2.22) 求应力，这仅涉及微分。应力用常数表示。
3.  使用应力边界条件和平衡条件确定这些常数。
4.  使用本构方程和已获得的应力求应变，这仅涉及代数运算。
5.  通过积分，使用应变-位移关系求位移，这会引入积分函数和常数。
6.  使用位移边界条件（DBCs）确定这些常数。

在以下研究中，我们假设问题是二维平面应力问题，深度（垂直于二维平面）方向的尺寸为单位长度：$b = 1$。

我们首先使用以下示例问题，通过编写 Python 代码来演示求解过程。此代码也可用于（经修改后）解决其他类似问题。

我们给出了在笛卡尔坐标系下求解的多个问题的解。这些问题都是经典的，可以在其他教材中找到。本节参考了一本广泛使用的经典教材 [11]。接下来的章节将介绍使用 SymPy 作为系统求解过程来解决这些问题及其他问题的一般方法。

## 2.5 最简单的情况：重力引起的应力状态

考虑在给定重力场 $g$ 中占据二维半空间的固体，其中正 $y$ 方向向下，如图 2.1 所示。

在这种情况下，体力就是重量，并且是常数：

$b_x = 0, \quad b_y = \rho g$

![](img/1efa499e54f125ba967a3ee5769e0525_40_0.png)

**图 2.1.** 密度为 $\rho$ 的二维半空间固体，承受给定的重力场。

其中 $\rho$ 是固体的密度。显然，体力是常数。体力矢量的势函数 $\varphi$ 可以通过公式 (2.19) 积分求得：

$$\varphi = \int b_y \, dy + C = -\rho g y + C \qquad (2.34)$$

其中 $C$ 是积分常数。在体力开始生效的 $y = 0$ 处将 $\varphi$ 设为零，得到 $C = 0$。因此我们有

$$\varphi = -\rho g y \qquad (2.35)$$

对于这个简单问题，我们使用零应力函数 $\phi = 0$，它显然满足公式 (2.29)，应力解通过公式 (2.22) 求得为

$$\sigma_{xx} = -\rho g y; \quad \sigma_{yy} = -\rho g y; \quad \sigma_{xy} = 0 \qquad (2.36)$$

这是在全向压缩（或当 $g$ 为负时为拉伸）下半空间固体中的应力状态。剪应力为零。所有正应力在表面 $y = 0$ 处为零，并向下线性增加，如图 2.1 所示。如果使用地球表面的标准重力常数，例如 $9.807 \text{ m/s}^2$，这代表了地球表面下方及附近土壤/岩石中的理想化应力状态。

公式 (2.36) 给出的应力也代表了在静水压力 $\rho g y$ 下有限固体的应力状态，其中在 $y = 0$ 处应力为零。

![](img/1efa499e54f125ba967a3ee5769e0525_41_0.png)

图 2.2. 承受纯弯曲的矩形固体。

## 2.6 承受纯弯曲的二维矩形固体

### 2.6.1 问题设置

考虑一个占据矩形区域的固体，承受纯弯曲：一个仅关于 $z$ 轴的外力矩 $M$，如图 2.2 所示。

### 2.6.2 带有未知常数的应力

在这种情况下，体力为零。我们从公式 (2.30) 中选择以下两个单项式 BBFs：

$1, x, y, xy, x^2, y^2, x^3, yx^2, xy^2, y^3 \leq \text{三阶}$ (2.37)

应力函数是这两项的线性组合：

$\phi = \frac{a_3}{6}x^3 + \frac{d_3}{6}y^3$ (2.38)

其中 $a_3$ 和 $d_3$ 是常数。应力表达式通过公式 (2.22) 求得为

$\sigma_{xx} = \frac{\partial^2 \phi}{\partial y^2} = d_3 y; \quad \sigma_{yy} = \frac{\partial^2 \phi}{\partial x^2} = a_3 x; \quad \sigma_{xy} = 0$ (2.39)

我们得到 $\sigma_{xy} = 0$ 的纯弯曲应力状态：

-   当 $a_3 = 0$ 且 $d_3 \neq 0$ 时，是具有正应力 $\sigma_{xx}$ 的纯弯曲状态，如图 2.2 所示。
-   当 $d_3 = 0$ 且 $a_3 \neq 0$ 时，是上下表面具有正应力 $\sigma_{yy}$ 的纯弯曲状态。

## 2.6.3 应力解

考虑 $a_3 = 0$ 的情况。我们编写以下 Python 代码来确定正应力 $\sigma_{xx}$ 中的常数 $d_3$。代码包含注释，具有很强的解释性。

```python
# The possible stress components with constant d3 to be determined.
x, y = symbols('x, y')                     # define symbolic variables
E, G, I, h, l, nu, M = sp.symbols('E,G,I,h,l,nu,M', nonnegative=True)
c0, c1, d3, cF = symbols('c0, c1, d3, c_F')  # integral constants

# define stress components as symbolic variable
σxx, σxy, σyy = symbols('σxx, σxy, σyy')
σxx, σyy, σxy = d3*y, 0, 0                  # the possible normal stress
σ = Matrix([σxx, σyy, σxy])
σ.T
```

$[d_3y \ 0 \ 0]$

我们得到了所有应力分量的表达式。唯一的非零应力是正应力 $\sigma_{xx}$。显然，无论 $d_3$ 取何值，这组应力都满足**平衡方程** (2.1) 和上下表面（其中 $n_1 = 0, n_2 = \pm 1$）的**表面边界条件 (SBCs)** (2.2)。

现在让我们计算由正应力引起的合力矩。这涉及对矩形任意横截面上的正应力进行积分。公式如下：

$$M_z = \int_A y\sigma_{xx}\mathrm{d}A = \int_{-h/2}^{h/2} y\sigma_{xx}b\mathrm{d}y \qquad (2.40)$$

这里，我们假设二维固体的深度（在 $z$ 方向）为 $b = 1$。

```python
Mz = sp.integrate(σxx*y, (y, -h/2, h/2))    # find the internal moment

cs = sp.solve([Mz-M], [d3])                 # M: assumed given external moment
cs                                          # the constants in the assumed solution
display(Math(f" \text{{ Coefficient $d_3$}}: {latex(cs)}"))
#display(Math(f" \text{{ Normal stress $\sigma_{xx}$}}=\n#             {latex(σxx.subs(cs))}"))
```

系数 $d_3 : \left\{ d_3 : \frac{12M}{h^3} \right\}$

由于 $M_z$ 不随 $x$ 变化，因此直接使用方程 (2.40) 求解 $d_3$。将 $d_3$ 代回方程 (2.39) 的第一个方程，我们得到正应力为

$$\sigma_{xx} = \frac{12M}{h^3}y \quad (2.41)$$

其分布是线性的，如图 2.2 所示。

## 2.6.4 应变解

得到应力后，我们现在可以使用方程 (2.5) 来确定应变，该方程仅包含二阶导数，适用于平面应力问题。已知 $\sigma_{yy} = \sigma_{xy} = 0$，我们有

```python
# define strain components as symbolic variable
exx, eyy, gxy = symbols('epsilon_xx, epsilon_yy, gamma_xy')
exx, eyy, gxy = sigxx/E, -nu*sigxx/E, 0  # Plane stress and sigyy=sigyy=0
e = Matrix([exx, eyy, gxy])  # strains in the x-y plane
display(Math(f"\text{{ Strains }}={latex(e.T)}"))
```

$$\text{应变} = \left[ \frac{d_3 y}{E} \quad -\frac{d_3 \nu y}{E} \quad 0 \right]$$

这些应变是线性的，因此满足**相容条件**方程 (2.8)。使用单位深度 ($b=1$) 梁的截面惯性矩 $I = h^3/12$，正应力和应变可以写成如下形式：

```python
sigxx = sigxx.subs(d3, M/I)  # substitute the constant back to the stress
exx = exx.subs(d3, M/I)  # I=h^3/12
eyy = eyy.subs(d3, M/I)
display(Math(f"\text{{ Normal stress $\sigma_{{xx}}$}}={latex(sigxx)}"))
display(Math(f"\text{{ Normal strain $\epsilon_{{xx}}$}}={latex(exx)}"))
display(Math(f"\text{{ Normal strain $\epsilon_{{yy}}$}}={latex(eyy)}"))
```

正应力，$\sigma_{xx} = \frac{My}{I}$

正应变，$\epsilon_{xx} = \frac{My}{EI}$

正应变，$\epsilon_{yy} = -\frac{M\nu y}{EI}$

结果与使用欧拉-伯努利梁理论 [7] 得到的结果相同。在这里，我们通过使用应力函数求解二维平面应力问题得到了这些结果。

## 2.6.5 通过积分求解位移

得到应变后，我们现在可以使用方程 (2.7) 中的应变-位移关系来确定位移。由于应变是相容的，位移必然存在。

让我们首先使用方程 (2.7) 的第一个方程找到位移分量 $u(x, y)$。位移可以通过对 $x$ 进行不定积分来确定，这会产生一个关于 $y$ 的任意未知函数。过程如下：

```python
f = sp.Function('f')(y)  # define an arbitrary function of y

dudx = εxx
u_with_f = sp.integrate(dudx,(x)) + f  # f: integral constant w.r.t x
u_with_f = u_with_f.expand().doit()
display(Math(f" \text{{Displacement $u$ with unknown function}}=\n{latex(u_with_f)}"))
```

含未知函数的位移 $u = f(y) + \frac{Mxy}{EI}$

我们找到了位移分量 $u$，但包含 $f(y)$，这是一个仅关于 $y$ 的未知函数。

现在，让我们确定位移分量 $v$。这次，我们使用方程 (2.7) 的第二个方程。位移 $v$ 通过对 $y$ 进行不定积分获得，这会产生另一个仅关于 $x$ 的任意函数：

```python
g = sp.Function('g')(x)  # define an arbitrary function of x

dvdy = εyy
v_with_g = sp.integrate(dvdy,(y)) + g
v_with_g = v_with_g.expand().doit()
display(Math(f" \text{{Displacement $v$ with unknown function}}=\n{latex(v_with_g)}"))
```

含未知函数的位移 $v = g(x) - \frac{Mvy^2}{2EI}$

我们找到了位移分量 $v$，但包含一个未知函数 $g(x)$。

接下来，我们确定未知函数 $g(x)$ 和 $f(y)$。这可以使用 $\gamma_{xy}$ 的应变-位移关系来完成，这是方程 (2.7) 的第三个方程，涉及微分。相应的 Python 代码片段如下：

```python
expr = (diff(u_with_f,y)+diff(v_with_g,x) - \gamma_{xy}).expand()  # the 3rd eq.
display(Math(f" \text{{ Expression from the shear strain}}=\n{latex(expr)}"))
```

由剪切应变得到的表达式 = $\frac{d}{dy}f(y) + \frac{d}{dx}g(x) + \frac{Mx}{EI}$

这是一个包含两个未知函数的二维偏微分方程 (PDE)。为了求解它，我们将其转换为一维微分方程 (DEs)。过程如下。

将给定表达式中的项重新排列为

$$\underbrace{\frac{d}{dy}f(y)}_{F(y)} + \underbrace{\frac{d}{dx}g(x) + \frac{M}{EI}x}_{G(x)} = 0 \qquad (2.42)$$

我们观察到 $F(y)$ 仅依赖于 $y$，而 $G(x)$ 仅依赖于 $x$。由于它们的和为零，$F(y)$ 和 $G(x)$ 必须等于一个符号相反的共同常数。让我们令 $F(y) = c_F$ 和 $G(x) = -c_F$。这给出了以下两个独立的方程：

$$\frac{d}{dx}g(x) = -c_F - \frac{Mx}{EI} \qquad (2.43)$$
$$\frac{d}{dy}f(y) = c_F \qquad (2.44)$$

两个方程现在都是一维的，并且每个方程只包含一个未知函数。我们已成功将原始的二维 PDE 转换为两个一维 DE。我们现在可以使用 SymPy 逐一求解它们。

首先，对方程 (2.43) 进行积分，这会引入一个新的常数：

```python
g = sp.integrate(-cF-expr.args[0],(x))+c0    # add an integral constant
g = g.expand().doit()
display(Math(f" \text{{ Function $g(x)$}}={latex(g)}"))
```

函数 $g(x) = c_0 - c_F x - \frac{Mx^2}{2EI}$

接下来，对方程 (2.44) 进行积分，这会引入另一个常数：

```python
f = sp.integrate(cF, (y)) + c1  # add another integral constant
f = f.expand().doit()
display(Math(f" \text{{ Function $f(x)$}}={latex(f)}"))
```

函数 $f(x) = c_1 + c_F y$

现在两个未知函数都已找到，位移分量 $u$ 和 $v$ 可以写成如下形式：

```python
u = sp.integrate(dudx, (x)) + f  # re-form displacement u
display(Math(f" \text{{ Displacement $u(x,y)$}}={latex(u)}"))

v = sp.integrate(dvdy, (y)) + g  # re-form displacement v
display(Math(f" \text{{ Displacement $v(x,y)$}}={latex(v)}"))
```

位移 $u(x, y) = c_1 + c_F y + \frac{Mxy}{EI}$

位移 $v(x, y) = c_0 - c_F x - \frac{M\nu y^2}{2EI} - \frac{Mx^2}{2EI}$

## 2.6.6 确定位移的常数

我们现在得到了位移 $u$ 和 $v$ 的通解，其中包含积分常数 $c_0$、$c_1$ 和 $c_F$。有三个未知常数。我们需要位移边界条件 (DBCs) 来确定它们。

假设在点 $(x = 0, y = 0)$ 处，我们有（见图 2.2）

$u = 0; \quad v = 0; \quad \frac{\partial v}{\partial x} = 0 \qquad (2.45)$

这给了我们三个条件，提供了足够数量的方程来确定位移表达式中的三个常数。让我们编写一个 SymPy 代码来确定这些常数：

```python
dic = {x:0, y:0}
expressions = [u.subs(dic),v.subs(dic), diff(v,x).subs(dic)]
unknown_cs = [c0,c1,cF]  # unknown_constants
cs=sp.solve(expressions, unknown_constants)
cs
```

$\{c_0 : 0, \ c_1 : 0, \ c_F : 0\}$

发现对于这组边界条件，所有三个常数都为零。我们最终通过将找到的常数代回位移表达式，得到了位移的解：

## 2.7 悬臂矩形二维实体

考虑一个占据矩形区域的二维薄悬臂实体，其单位厚度（或深度）$b = 1$，远小于其高度$h$和长度$l$。如图2.3所示，其右端固定，左端承受向下的剪力$P$。该实体不受体积力作用，且上下表面不受任何外力。

![](img/1efa499e54f125ba967a3ee5769e0525_48_0.png)

**图2.3.** 一个尺寸为$l \times h$、单位厚度$b = 1$的二维矩形薄悬臂梁，左端承受向下的力$P$。

我们的任务是求解应力、应变和位移作为$x$和$y$的函数，假设材料的杨氏模量$E$和泊松比$\nu$已知。

## 2.7.1 应力函数构造

由于体积力为零，应力函数需要满足方程(2.29)。我们将通过以下考虑来选择一个候选应力函数。

考虑一个悬臂薄梁（基于欧拉-伯努利理论），其尖端承受点载荷，我们做出以下观察[7]：

1.  梁横截面上的剪应力$\sigma_{xy}$在$y$方向上呈二次变化，在$x$方向上为常数。由方程(2.22)可知，$\sigma_{xy}$是$\phi$对$y$和$x$的一阶导数。因此，$\phi$在$y$方向上至少是三次的，在$x$方向上是线性的。
2.  正应力$\sigma_{xx}$在$y$和$x$方向上均呈线性变化。由方程(2.22)可知，$\sigma_{xx}$是$\phi$对$y$的二阶导数。因此，$\phi$在$y$方向上也至少是三次的，在$x$方向上是线性的。

基于这个简单的分析，我们考虑从方程(2.30)中选取$x$最高二阶、$y$最高四阶的项。这应该能为我们提供一个足以描述悬臂二维实体的候选$\phi$。所选的BBFs如下所示，其中红色部分为选用项：

$1, x, y, xy, x^2, y^2, x^3, yx^2, xy^2, y^3$ $\le$ 三阶
$(3x^2y^2 - x^4), x^3y, xy^3, (3x^2y^2 - y^4), (x^4 - y^4)$ 四阶

注意，我们排除了线性基函数，因为应力是通过对应力函数进行二阶微分计算得到的。这些线性项对应力没有贡献。因此，我们的应力函数可以表示为这八个选定BBFs的线性组合：

$\varphi = a_0xy + a_1x^2 + a_2y^2 + a_3yx^2 + a_4xy^2 + a_5y^3 + a_6xy^3 + a_7(3x^2y^2 - y^4)$

其中$a_i$ ($i = 0, 1, \dots, 7$)是任意的未知常数。

由于我们仅使用BBFs，方程(2.47)中给出的$\phi$自动满足方程(2.29)。应力函数在Python中使用以下代码片段定义：

```python
E, G, I, h, l, nu, P = sp.symbols('E,G,I,h,l,nu,P', nonnegative=True)
x, y = symbols('x, y') # define symbolic variables

# unknown constants for BBFs:
a0, a1, a2, a3, a4, a5, a6, a7 = symbols('a0,a1,a2,a3,a4,a5,a6,a7')
σxx, σxy, σyy = symbols('σ_xx, σ_xy, σ_yy')

ϕ = sp.Function('ϕ')(x, y) # define symbolic functions
ϕ = a0*x*y + a1*x**2 + a2*y**2 + a3*y*x**2 + a4*x*y**2 + a5*y**3 \
    + a6*x*y**3 + a7*(3*x**2*y**2-y**4)
display(Math(f" \text{{ Candidate ϕ}}={latex(ϕ)}"))
```

候选 $\phi = a_0xy + a_1x^2 + a_2y^2 + a_3x^2y + a_4xy^2 + a_5y^3 + a_6xy^3 + a_7 \cdot (3x^2y^2 - y^4)$

## 2.7.2 应力解

利用应力函数和方程(2.22)，应力的通解表达式如下：

```python
σxx = ϕ.diff(y,2)
σyy = ϕ.diff(x,2)
σxy = -(ϕ.diff(x,1)).diff(y,1)

σ_ai = Matrix([σxx, σyy, σxy]) # Stresses with constants a_i
display(Math(f" \text{{ Vector of stresses}}={latex(σ_ai)}"))
```

应力向量 = $\begin{bmatrix} 2(a_2 + a_4x + 3a_5y + 3a_6xy + 3a_7(x^2 - 2y^2)) \\ 2(a_1 + a_3y + 3a_7y^2) \\ -a_0 - 2a_3x - 2a_4y - 3a_6y^2 - 12a_7xy \end{bmatrix}$

### 左边缘$\sigma_{xx}$的边界条件

对于我们的悬臂实体，左边缘（$x = 0$）不受正应力$\sigma_{xx}$作用：

$\sigma_{xx}|_{x=0}$ 对所有$y$成立 (2.48)

让我们计算沿$x = 0$的$\sigma_{xx}$：

```python
σ_ai[0].subs(x,0).expand() # σ_{xx} at x=0
```

$2a_2 + 6a_5y - 12a_7y^2$

根据方程(2.48)的要求，上述表达式必须对所有$y$都为零。因此，$y^2$、$y^1$和$y^0$的系数必须为零。这导致$a_2 = a_5 = a_7 = 0$：

```python
σ_ai = σ_ai.subs({a2:0, a5:0, a7:0})
display(Math(f" \text{{ Simplified stresses}}={latex(σ_ai)}"))
ϕ_reduced = ϕ.subs({a2:0, a5:0, a7:0})
display(Math(f" \text{{ Reduced ϕ}}={latex(ϕ_reduced)}"))
```

简化应力 = $\begin{bmatrix} 2a_4x + 6a_6xy \\ 2a_1 + 2a_3y \\ -a_0 - 2a_3x - 2a_4y - 3a_6y^2 \end{bmatrix}$

简化后的 $\phi = a_0xy + a_1x^2 + a_3x^2y + a_4xy^2 + a_6xy^3$

我们得到了一个简单得多的应力表达式，但它仍然包含五个未知常数。

### 顶部和底部边缘的边界条件

现在，我们将沿问题域的较长边（即顶部和底部边缘或表面）施加边界条件：

$\sigma_{yy}|_{y=-h/2} = -p; \quad \sigma_{xy}|_{y=-h/2} = 0 \quad \text{在顶部边缘}$

$\sigma_{yy}|_{y=h/2} = 0; \quad \sigma_{xy}|_{y=h/2} = 0 \quad \text{在底部边缘}$

(2.49)

这提供了四个条件，可用于确定四个常数。让我们检查这些条件的表达式：

```python
bc1 = σ_ai[1].subs(y, h/2)
bc2 = σ_ai[1].subs(y, -h/2)
bc3 = σ_ai[2].subs(y, h/2)
bc4 = σ_ai[2].subs(y, -h/2)
bc1, bc2, bc3, bc4
```

$\left(2a_1 + a_3h, \quad 2a_1 - a_3h, \quad -a_0 - 2a_3x - a_4h - \frac{3a_6h^2}{4}, \quad -a_0 - 2a_3x + a_4h - \frac{3a_6h^2}{4}\right)$

由于方程(2.49)需要在梁表面的任何点都满足，所有这些前述表达式必须对任何$x$都为零。因此，$x^1$和$x^0$的系数必须为零。显然，$x$的系数在

## 2.7.3 位移解

第三个（以及第四个）条件必须为零。完成所有这些操作的 Python 代码片段如下：

```python
bc_a3 = bc3.coeff(x,1)
SBCs = [bc1, bc2, bc3, bc4, bc_a3]
unknown_ai = [a0, a1, a3, a4, a6]
a_sln = sp.solve(SBCs, unknown_ai)
display(Math(f" \text{{ Solutions for $a_i$}} ={latex(a_sln)}"))

σ_ai = σ_ai.subs(a_sln)
display(Math(f" \text{{ Constants reduced stresses}}={latex(σ_ai.T)}"))
```

$a_i$ 的解为 $\left\{ a_0 : -\frac{3a_6h^2}{4}, \quad a_1 : 0, \quad a_3 : 0, \quad a_4 : 0 \right\}$

常数简化应力为 $\left[ 6a_6xy \quad 0 \quad \frac{3a_6h^2}{4} - 3a_6y^2 \right]$

应力表达式仍然包含一个常数 $a_6$。我们现在将使用问题域左边缘（通常是在梁的任意横截面上）的边界积分平衡条件。由于沿此边缘的剪应力必须平衡外部施加的力 $P$，公式如下：

$$\int_{-h/2}^{h/2} (\sigma_{xy}|_{x=0}) dy + P = 0 \qquad (2.50)$$

这给出了一个条件，可用于确定常数 $a_6$。代码片段如下：

```python
bc5 = sp.integrate(σ_ai[2].subs(x, 0), (y, -h/2, h/2)) + P

a6_sln = sp.solve([bc5], [a6])
display(Math(f" \text{{ Solutions for $a_6$}} ={latex(a6_sln)}"))

σ = sp.simplify(σ_ai.subs(a6_sln))
display(Math(f" \text{{ Final solution for stresses}}={latex(σ.T)}"))
```

$a_6$ 的解为 $\left\{ a_6 : -\frac{2P}{h^3} \right\}$

应力的最终解为 $\left[ -\frac{12Pxy}{h^3} \quad 0 \quad \frac{3P(-h^2+4y^2)}{2h^3} \right]$

最后，我们得到了所有的应力分量，重写如下：

$$\sigma_{xx} = -\frac{Pxy}{I}; \quad \sigma_{yy} = 0; \quad \sigma_{xy} = -\frac{Ph^2}{8I} \left( 1 - \frac{4y^2}{h^2} \right) \qquad (2.51)$$

其中 $I$ 是悬臂梁（单位厚度）横截面的惯性矩：$I = \frac{h^3}{12}$。我们观察到以下几点：

1.  $\sigma_{xx}$ 在 $x$ 和 $y$ 方向上都是线性的（双线性）。
2.  $\sigma_{yy}$ 在矩形内的任何点都为零。
3.  $\sigma_{xy}$ 与 $x$ 无关，沿 $y$ 方向呈抛物线分布，在上下表面为零，在中线处达到最大值。

这个应力解与薄梁理论的结果非常吻合。如果悬臂梁两端的实际剪应力分布遵循公式 (2.51) 给出的 $\sigma_{xy}$，那么这个解就是精确的。如果应力具有其他分布，根据圣维南原理，该解在远离两端的区域仍然适用。这是因为对于处于平衡状态的同一悬臂梁，所获得的应力解在积分意义上满足任一端的总体平衡，任何其他分布也是如此。

让我们绘制应力分布图：

```python
# 使用获得的解重新定义应力：
σ = sp.Matrix([[-12*P*x*y/h**3], [0], [3*P*(-h**2 + 4*y**2)/(2*h**3)]])

# 生成这些应力的图表：
fij = [1, 1, 1, "x1", "y1"]  # 定义图表网格

plt.ioff()
#plt.ion()  # 取消注释以显示图表
#plt.rcParams.update({'font.size': 5})  # 图表设置
fig_s = plt.figure()#figsize=(4,2.5))

P_val = 1; l_val = 1; h_val = 1
print(f" P = {P_val}, l = {l_val}, h = {h_val}")
dic_ = {P:P_val, l:l_val, h:h_val, x:l_val/2}
np_sxx = sp.lambdify((y), σ[0].subs(dic_),'numpy')
np_sxy = sp.lambdify((y), σ[2].subs(dic_),'numpy')

labels=[r'$\sigma_{xx}$ at $x=l/2$', r'$\sigma_{xy}$ at $x=l/2$']

y_data = np.linspace(-h_val/2, h_val/2, 400)  # 图表中的 y 轴
f_data = [np_sxx(y_data), np_sxy(y_data)]

gr.plot_fij(fig_s, y_data, f_data, labels, '$y$', 'Stresses', fij)
plt.savefig('imagesSM/Canti_stresses_y.png',dpi=500,bbox_inches='tight')
#plt.show()  # 取消注释以显示图表
```

P=1,l=1,h=1

![](img/1efa499e54f125ba967a3ee5769e0525_54_0.png)

**图 2.4.** 尺寸为 $l \times h$ 的二维矩形固体中，沿 $x = l/2$ 处横截面的应力分布。其左边缘顶面（$x = 0$）受到一个垂直向下的力 $P$。使用的参数为 $P = 1, l = 1, h = 1$。

这些应力沿 $x = l/2$ 处横截面的分布绘制在图 2.4 中。可以看出，对于这组参数，最大的应力是正应力 $\sigma_{xx}$。它沿横截面呈线性分布，这与薄梁理论的结果相同。剪应力 $\sigma_{xy}$ 呈抛物线分布，在两个表面上均为零，这也与薄梁理论的结果相同。

我们的下一步是获得位移的解。

由于位移与应变有关，我们首先使用已获得的应力来计算应变。使用本构方程 (2.5) 和应变-位移关系方程 (2.7)，我们有

$$\frac{\partial u}{\partial x} = \varepsilon_{xx} = \frac{1}{E}(\sigma_{xx} - \nu\sigma_{yy}) = -\frac{P}{EI}xy \quad (a)$$

$$\frac{\partial v}{\partial y} = \varepsilon_{yy} = \frac{1}{E}(\sigma_{yy} - \nu\sigma_{xx}) = \frac{\nu P}{EI}xy \quad (b) \quad (2.52)$$

$$\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x} = \gamma_{xy} = \frac{1}{G}\sigma_{xy} = -\frac{Ph^2}{8GI}\left(1 - \frac{4y^2}{h^2}\right) \quad (c)$$

首先，让我们使用获得的应力计算应变：

```python
# 将应力分量定义为符号变量
σxx, σyy, σxy = -P/I*x*y, 0, -P*h**2/(8*I)*(1-4*y**2/h**2)   # 应力
σ = Matrix([σxx, σyy, σxy])
display(Math(f" \text{{ Vector formed by stresses}}={latex(σ.T)}"))

# 将应变分量定义为符号变量
εxx, εyy, γxy = symbols('ε_xx, ε_yy, γ_xy')

# 通过本构方程计算应变
εxx, εyy, γxy = σxx/E, -ν*σxx/E, -P*h**2/(8*G*I)*(1-4*y**2/h**2)
ε = Matrix([εxx, εyy, γxy])
display(Math(f" \text{{ Vector formed by strains}}={latex(ε.T )}"))
```

由应力构成的向量为 $\left[ -\frac{Pxy}{I} \quad 0 \quad -\frac{Ph^2 \cdot \left(1-\frac{4y^2}{h^2}\right)}{8I} \right]$

由应变构成的向量为 $\left[ -\frac{Pxy}{EI} \quad \frac{P\nu xy}{EI} \quad -\frac{Ph^2 \cdot \left(1-\frac{4y^2}{h^2}\right)}{8GI} \right]$

在计算位移之前，最好检查给定的应变是否满足相容性条件方程 (2.8)，因为这是存在与应变场相对应的位移场的必要条件。

```python
comptblty = (εxx.diff(y,2)+εyy.diff(x,2)-γxy.diff(x).diff(y)).simplify()
print(f"Is compatibility condition satisfied? {comptblty==0}")
```

相容性条件是否满足？True

由于相容性条件得到满足，我们现在可以通过对方程 (2.52) 中的前两个方程进行积分来计算位移：

```python
# 通过积分求位移
f = sp.Function('f')(y)                     # 准备一个积分函数
dudx = εxx
u_with_f = sp.integrate(dudx,(x)) + f  # 关于 x 的积分常数：f(y)
u_with_f = u_with_f.expand().doit()
display(Math(f" \text{{ Displacement $u$ with a unknown function}}=\ \small {latex(u_with_f)}"))

g = sp.Function('g')(x)
dvdy = εyy
v_with_g = sp.integrate(dvdy,(y))+ g   # 关于 y 的积分常数：g(x)
v_with_g = v_with_g.expand().doit()
display(Math(f" \text{{ Displacement $v$ with a unknown function}}=\ \small {latex(v_with_g)}"))
```

带有未知函数的位移 $u$ 为 $f(y) - \frac{Px^2y}{2EI}$

带有未知函数的位移 $v$ 为 $g(x) + \frac{P\nu xy^2}{2EI}$

将 $u$ 和 $v$ 代入方程 (2.52) 中的第三个方程，我们得到

```python
expr = (diff(u_with_f,y)+diff(v_with_g,x) - γxy).expand()
display(Math(f"\text{{ Expression from the strain relation}}:\n{latex(expr)}"))
```

来自应变关系的表达式：
$$\frac{d}{dy}f(y) + \frac{d}{dx}g(x) + \frac{Ph^2}{8GI} - \frac{Py^2}{2GI} + \frac{P\nu y^2}{2EI} - \frac{Px^2}{2EI}$$

上述方程必须为零。我们重新组合各项如下：
$$\underbrace{\frac{d}{dy}f(y) - \frac{Py^2}{2GI} + \frac{P\nu y^2}{2EI}}_{F(y)} + \underbrace{\frac{d}{dx}g(x) - \frac{Px^2}{2EI}}_{G(x)} = \underbrace{-\frac{Ph^2}{8GI}}_{\text{常数}} \tag{2.53}$$

可以看出，$F(y)$ 仅是 $y$ 的函数，而 $G(x)$ 仅是 $x$ 的函数。然而，方程的右边是一个常数，除非 $F(y)$ 和 $G(x)$ 都是常数，否则这是不可能的。因此，我们令 $F(y) = c_F$ 和 $G(x) = c_G$。这给出了以下三个独立的方程：

$$\frac{d}{dx}g(x) - \frac{Px^2}{2EI} = c_G \tag{2.54}$$
$$\frac{d}{dy}f(y) - \frac{Py^2}{2GI} + \frac{P\nu y^2}{2EI} = c_F \tag{2.55}$$
$$c_F + c_G = -\frac{Ph^2}{8GI} \tag{2.56}$$

我们观察到方程 (2.54) 和 (2.55) 是一维微分方程，每个方程只包含一个未知函数，而方程 (2.56) 是一个简单的代数方程。我们首先对这两个微分方程进行积分。让我们使用 SymPy 来完成，首先显示表达式的各项：

```python
# 使用 sp.args() 定位 G(x) 的各项：
expr.args
$$\left(-\frac{Px^2}{2EI}, -\frac{Py^2}{2GI}, \frac{Ph^2}{8GI}, \frac{P\nu y^2}{2EI}, \frac{d}{dy}f(y), \frac{d}{dx}g(x)\right)$$

第一个元素 `expr.args[0]` 是我们求解式 (2.54) 所需的项。我们对式 (2.54) 进行积分，这会引入一个新的未知常数：

```python
c0, c1, cF, cG = symbols('c0, c1, c_F, c_G') #integral constants

# find g(x) via integration:
g = sp.integrate(cG-expr.args[0],(x))+c0 # add an integral constant
g = g.expand().doit()
display(Math(f"\text{{ Function $g(x)$}}={latex(g)}"))
```

函数 $g(x) = c_0 + c_G x + \frac{Px^3}{6EI}$

现在我们对式 (2.55) 进行积分，其中涉及 `expr.args[1]` 和 `expr.args[3]`，这会得到另一个未知常数：

```python
# find f(y) via integration:
f = sp.integrate(cF - expr.args[1] - expr.args[3],(y)) + c1
f = f.expand().doit()
display(Math(f"\text{{ Function $f(x)$}}={latex(f)}"))
```

函数 $f(x) = c_1 + c_F y + \frac{Py^3}{6GI} - \frac{P\nu y^3}{6EI}$

现在我们可以构建位移 $u$ 和 $v$ 的表达式：

```python
# Form the expression for displacement $u$:
u = sp.integrate(dudx, (x)) + f
display(Math(f"\text{{ Displacement $u(x,y)$}}={latex(u)}"))

#Form the expression for displacement $v$:
v = sp.integrate(dvdy,(y)) + g
display(Math(f"\text{{ Displacement $v(x,y)$}}={latex(v)}"))
```

位移 $u(x,y) = c_1 + c_F y + \frac{Py^3}{6GI} - \frac{P\nu y^3}{6EI} - \frac{Px^2y}{2EI}$

位移 $v(x,y) = c_0 + c_G x + \frac{P\nu xy^2}{2EI} + \frac{Px^3}{6EI}$

## 2.7.3.1 使用边界条件确定位移，情况 1

我们现在得到了位移 $u$ 和 $v$ 的通解，其中包含积分常数 $c_0$ 和 $c_1$，以及未知常数 $c_F$ 和 $c_G$。总共有四个常数。我们现在需要使用位移边界条件来确定这些常数。

对于边界条件情况 1，我们假设在点 A $(x = l, y = 0)$（见图 2.3）：

$$u = 0; \quad v = 0; \quad \frac{\partial v}{\partial x} = 0 \tag{2.57}$$

这给出了三个条件。结合式 (2.56)，我们就有足够数量的方程来确定这四个常数。让我们编写一个 SymPy 代码来计算这些常数，然后将它们代回位移表达式：

```python
# DBC case 1:
cs=sp.solve([u.subs({x:l,y:0}), v.subs({x:l,y:0}),
             diff(v,x).subs({x:l,y:0}),cF+cG+P*h**2/(8*G*I)],
            [c0, c1, cF, cG])
display(Math(f" \text{{ Constants found}}: {latex(cs)}"))
```

求得的常数：$\left\{ c_0 : \frac{Pl^3}{3EI}, \quad c_1 : 0, \quad c_F : \frac{-EPh^2 + 4GPl^2}{8EGI}, \quad c_G : -\frac{Pl^2}{2EI} \right\}$

```python
# Substitute the constants found back into the displacement expressions:
u_final = u.subs(cs).expand()
display(Math(f" \text{{ Displacement solution $u(x,y)$}}=\n{latex(u_final)}"))
print(f'Is εxx=du/dx? {εxx == diff(u_final,x)}') # check results

v_final = v.subs(cs).expand()
display(Math(f" \text{{ Displacement solution $v(x,y)$}}=\n{latex(v_final)}"))
print(f'Is εyy=dv/dy? {εyy == diff(v_final,y)}') # check results

print(f'γ_xy=du/dy+dv/dx? \n{γxy.expand()==diff(u_final,y)+diff(v_final,x)}')
```

位移解 $u(x,y) = -\frac{Ph^2y}{8GI} + \frac{Py^3}{6GI} + \frac{Pl^2y}{2EI} - \frac{P\nu y^3}{6EI} - \frac{Px^2y}{2EI}$

εxx=du/dx 吗？ True

位移解 $v(x,y) = \frac{Pl^3}{3EI} - \frac{Pl^2x}{2EI} + \frac{P\nu xy^2}{2EI} + \frac{Px^3}{6EI}$

εyy=dv/dy 吗？ True
γ_xy=du/dy+dv/dx 吗？ True

我们已经得到了应力、应变和位移作为 $x$ 和 $y$ 函数的完整解。现在，让我们在一些关键位置检查解：

```python
# Along neutral axis, $y=0$, the deflection (displacement v):
display(Math(f" \text{{ Displacement $v(x,0)$ along the cantilever \n                    axis $y=0$ is}}: {latex(v_final.subs(y,0))}"))
# At $x=0, y=0$, the deflection:
display(Math(f" \text{{ Displacement $v(0,0)$ at tip of the beam is}}:\ 
                    {latex(v_final.subs({x:0,y:0}))}"))
# at x = l, the deflection v:
display(Math(f" \text{{ Displacement $v(l,0)$ at the beam root is}}:\ 
                    {latex(v_final.subs({x:1,y:0}))}"))
```

沿悬臂轴 $y = 0$ 的位移 $v(x,0)$ 为：$\frac{Pl^3}{3EI} - \frac{Pl^2x}{2EI} + \frac{Px^3}{6EI}$

梁尖端 $v(0,0)$ 处的位移为：$\frac{Pl^3}{3EI}$

梁根部 $v(l,0)$ 处的位移为：0

观察到沿梁轴 $y = 0$ 的位移 $v(x,0)$（包括梁尖端的位移 $v(0,0)$）与基于欧拉-伯努利假设的薄梁理论所得结果一致。此外，梁根部的位移 $v(l,0)$ 满足边界条件。这表明欧拉-伯努利假设在此边界条件情况下对于捕捉这些结果是有效的。然而，它无法捕捉整个矩形区域内位移的详细变化。例如：

```python
# at x = l, the displacement u:
display(Math(f" \text{{ Displacement $u(l,y)$ along beam's free end}}:\ 
                    {latex(u_final.subs({x:1}))}"))
# at x = l, the displacement v:
display(Math(f" \text{{ Displacement $v(l,y)$ along beam's free end}}:\ 
                    {latex(v_final.subs({x:1}))}"))
```

沿梁自由端的位移 $u(l,y)$：$-\frac{Ph^2y}{8GI} + \frac{Py^3}{6GI} - \frac{P\nu y^3}{6EI}$

沿梁自由端的位移 $v(l,y)$：$\frac{Pl\nu y^2}{2EI}$

这些结果无法使用欧拉-伯努利假设得到，该假设仅适用于一维梁理论。

## 2.7.3.2 绘制结果的代码

我们现在定义一个 Python 函数来绘制解的分布，并找出解的最大值及其相应位置：

```python
def plot2curveS(u, xL, xR, title="f_title"):
    dx = 0.01
    xi = np.arange(xL, xR+dx, dx)
    uf = lambdify((x), u[0], 'numpy')    # convert SymPy f to numpy f
    yi = uf(xi)
    if type(yi) == int: # or len(yi) == 1:
        yi = float(yi)*np.ones_like(xi)

    fig, ax1 = plt.subplots(figsize=(5.,1.), dpi=300)
    fs = 8    # fontsize
    color = 'black'
    ax1.set_xlabel('location', fontsize=fs)
    ax1.set_ylabel(title[0], color=color, fontsize=fs)
    ax1.plot(xi, yi, color=color)
    ax1.grid(color='r',ls=':',lw=.3, which='both') # Use both tick
    ax1.tick_params(axis='x', labelcolor=color, labelsize=fs)
    ax1.tick_params(axis='y', labelcolor=color, labelsize=fs)

    uf = lambdify((x), u[1], 'numpy')    # convert SymPy f to numpy f
    yi2 = uf(xi)
    if type(yi2) == int: # or len(yi2) == 1:
        yi2 = float(yi2)*np.ones_like(xi)

    m1, m2, m3 = np.partition(abs(yi2), 2)[0:3]
    msl=[np.where(abs(yi2)==m1)[0][0],np.where(abs(yi2)==m2)[0][0],
          np.where(abs(yi2)==m3)[0][0]]

    vmax = yi[yi.argmax()]
    max_l = np.argwhere(yi == vmax)
    ax1.plot(xi[max_l],  yi[max_l], 'r*', markersize=4)
    print(f'Maximum {title[0]} value={vmax:.3e}, at x={xi[max_l][0][0]}')
    vmax = yi2[yi2.argmax()]
    max_l = np.argwhere(yi2 == vmax)
    print(f'Maximum {title[1]} value={vmax:.3e}, at x={xi[max_l][0][0]}')

    if abs(xi[msl[2]]-xi[msl[1]])<2*dx:
        if abs(yi2[msl[2]]-0.)<abs(yi2[msl[1]]-0.): msl.pop(1)
        else: msl.pop(2)
    if len(msl) > 2:
        if abs(xi[msl[2]]-xi[msl[0]])<2*dx:
            if abs(yi2[msl[2]]-0.)<abs(yi2[msl[0]]-0.): msl.pop(0)
            else: msl.pop(2)
    if len(msl) > 1:
        if abs(xi[msl[1]]-xi[msl[0]])<2*dx:
            if abs(yi2[msl[1]]-0.)<abs(yi2[msl[0]]-0.): msl.pop(0)
            else: msl.pop(1)

    ax2 = ax1.twinx() # instantiate second axes sharing the same x-axis

    color = 'blue'
    ax2.set_ylabel(title[1], color=color, fontsize=fs)
    ax2.plot(xi, yi2, color=color)
    ax2.plot(xi[max_l], yi2[max_l], 'r*', markersize=4)
    ax2.plot(xi[msl], yi2[msl], 'r*', markersize=4)
    ax1.plot(xi[msl],  yi[msl], 'r*', markersize=4)
    ax2.plot(xi[0], yi2[0], 'ro', markersize=2)
    ax1.plot(xi[0],  yi[0], 'ro', markersize=2)
    ax2.plot(xi[-1], yi2[-1], 'ro', markersize=2)
    ax1.plot(xi[-1],  yi[-1], 'ro', markersize=2)
    ax2.grid(color='r',ls=':',lw=.5, which='both') # Use both tick
    ax2.tick_params(axis='x', labelcolor=color, labelsize=fs)
    ax2.tick_params(axis='y', labelcolor=color, labelsize=fs)
    np.set_printoptions(formatter={'float': '{: 0.3e}'.format})
    print(f'Extreme {title[0]} values={yi[msl]},\n    at x={xi[msl]}')
    print(f'Critical {title[1]} values={yi2[msl]},\n    at x={xi[msl]}')
    print(f'{title[0]} values at boundary ={yi[0], yi[-1]}')
    print(f'{title[1]} values at boundary ={yi2[0], yi2[-1]}\n')
```

以下代码片段绘制位移分布并打印出最大值及其相应位置：

```python
# compute displacement u(y) at the right end of the cantilever
ul = u_final.subs({x:l})
dict_ = {E:1,I:1,l:1,P:1,nu:1/3,h:1}
uy = nsimplify((ul.subs({G:E/(1+nu)/2})).subs(dict_))
display(Math(f" \text{{Distribution of $u(l,y)$}}=\small{latex(uy)}"))

vl = v_final.subs({x:l})
vy = nsimplify(vl.subs(dict_))
display(Math(f" \text{{Distribution of $v(l,y)$}}=\small{latex(vy)}"))
```

$u(l, y)$ 的分布为 $\frac{7y^3}{18} - \frac{y}{3}$

$v(l, y)$ 的分布为 $\frac{y^2}{6}$

```python
# plot these two curves:
title = ["u(l,y)", "v(l,y)"]
plt.ion()
plot2curveS((uy.subs(y,x),vy.subs(y,x)), -.1, .1, title=title)
```

u(l,y)的最大值=3.294e-02，位于x=-0.1处
v(l,y)的最大值=1.667e-03，位于x=-0.1处
u(l,y)的极值=[ 1.850e-17]，
    位于x=[-5.551e-17]处
v(l,y)的临界值=[ 5.136e-34]，
    位于x=[-5.551e-17]处
边界处的u(l,y)值=(0.03294444444444444, -0.03294444444444441)
边界处的v(l,y)值=(0.0016666666666666667, 0.0016666666666666663)

![](img/1efa499e54f125ba967a3ee5769e0525_62_0.png)

此图显示了在$x = l$处，$u(l, y)$（黑色）和$v(l, y)$（蓝色）沿不同$y$值的分布。

## 2.7.3.3 使用边界条件确定位移，情况2

考虑边界条件情况2：在点A（$x = l, y = 0$，见图2.3），

> $$u = 0; \quad v = 0; \quad \frac{\partial u}{\partial y} = 0 \qquad (2.58)$$

利用这三个条件以及位移的相同通解，可以使用以下方法找到此边界条件情况的特解：

```
# 使用边界条件情况2确定这些常数：
cs=sp.solve([u.subs({x:l,y:0}), v.subs({x:l,y:0}),
             diff(u,y).subs({x:l,y:0}), cF+cG+P*h**2/(8*G*I)],
            [c0,c1,cF,cG])
cs
```

> $$\left\{ c_0 : \frac{3EPh^2l + 8GPl^3}{24EGI}, \quad c_1 : 0, \quad c_F : \frac{Pl^2}{2EI}, \quad c_G : \frac{-EPh^2 - 4GPl^2}{8EGI} \right\}$$

```
# 计算边界条件情况2的位移：
u2_final = u.subs(cs).expand()
display(Math(f" \text{{边界条件情况2的位移，$u(x,y)$}}=\n{latex(u2_final)}"))
print(f'是否 εxx=∂u/∂x? {εxx == diff(u2_final,x)}') # 检查结果

v2_final = v.subs(cs).expand()
display(Math(f" \text{{边界条件情况2的位移，$v(x,y)$}}=\n{latex(v2_final)}"))
print(f'是否 εyy=∂v/∂y? {εyy == diff(v2_final,y)}') # 检查结果
print(f'γ_xy=∂u/∂y+∂v/∂x? '
      f'{γxy.expand()==diff(u2_final,y)+diff(v2_final,x)}')
```

边界条件情况2的位移，$u(x,y) = \frac{Py^3}{6GI} + \frac{Pl^2y}{2EI} - \frac{P\nu y^3}{6EI} - \frac{Px^2y}{2EI}$

是否 εxx=∂u/∂x? True

边界条件情况2的位移，$v(x,y) = \frac{Ph^2l}{8GI} - \frac{Ph^2x}{8GI} + \frac{Pl^3}{3EI} - \frac{Pl^2x}{2EI} + \frac{P\nu xy^2}{2EI} + \frac{Px^3}{6EI}$

是否 εyy=∂v/∂y? True
γ_xy=∂u/∂y+∂v/∂x? True

让我们在一些关键位置检查解：

```
display(Math(f" \text{{ 沿$y=0$的位移$v(x,0)$为}}: \n{latex(v2_final.subs(y,0))}"))
# 在$x=0, y=0$处，挠度为
display(Math(f" \text{{ 梁自由端处的位移$v(0,0)$}}:\n{latex(v2_final.subs({x:0,y:0}))}"))
# 在x = L处，挠度v为：
display(Math(f" \text{{ 梁根部处的位移$v(l,0)$}}:\n{latex(v2_final.subs({x:1,y:0}))}"))
```

沿$y = 0$的位移$v(x,0)$为：$\frac{Ph^2l}{8GI} - \frac{Ph^2x}{8GI} + \frac{Pl^3}{3EI} - \frac{Pl^2x}{2EI} + \frac{Px^3}{6EI}$

梁自由端处的位移$v(0,0)$：$\frac{Ph^2l}{8GI} + \frac{Pl^3}{3EI}$

梁根部处的位移$v(l,0)$：0

这一次，沿梁轴线$y = 0$的位移$v(x,0)$与基于欧拉-伯努利假设的细梁理论预测的不同。这表明欧拉-伯努利假设对于这组边界条件无效。此外，它无法捕捉整个矩形区域上位移的详细变化。例如：

```
# 在x = l处，位移u为：
display(Math(f" \text{{ 沿梁根部边缘的位移$u(l,y)$}}:\ 
{latex(u2_final.subs({x:l}))}"))
# 在x = l处，位移v为：
display(Math(f" \text{{ 沿梁根部边缘的位移$v(l,y)$}}:\ 
{latex(v2_final.subs({x:l}))}"))
```

沿梁根部边缘的位移$u(l,y)$：$\frac{Py^3}{6GI} - \frac{P\nu y^3}{6EI}$

沿梁根部边缘的位移$v(l,y)$：$\frac{Pl\nu y^2}{2EI}$

以下代码段绘制了位移分布，以及最大值及其对应位置：

```
ul2 = u2_final.subs({x:l})
uy2 = nsimplify((ul2.subs({G:E/(1+nu)/2})).subs(dict_))
display(Math(f" \text{{ 沿梁根部边缘的位移$u(l,y)$}}:\ 
{latex(uy2)}"))

vl2 = v2_final.subs({x:l})
vy2 = nsimplify(vl2.subs(dict_))
display(Math(f" \text{{ 沿梁根部边缘的位移$v(l,y)$}}:\ 
{latex(vy2)}"))
```

沿梁根部边缘的位移$u(l,y)$：$\frac{7y^3}{18}$

沿梁根部边缘的位移$v(l,y)$：$\frac{y^2}{6}$

与使用$\frac{\partial v}{\partial x} = 0$获得的$u(x = l, y)$相比，对$y$的线性依赖性消失了，确保了$\frac{\partial u}{\partial y} = 0$。

```
# 生成u和v的图：
title = ["u(1,y)", "v(1,y)"]
plot2curveS((uy2.subs(y,x),vy2.subs(y,x)), -.1, .1, title=title)
```

u(1,y)的最大值=3.889e-04，位于x=0.0999999999999999处
v(1,y)的最大值=1.667e-03，位于x=-0.1处
u(1,y)的极值=[-6.652e-50]，位于x=[-5.551e-17]处
v(1,y)的临界值=[ 5.136e-34]，位于x=[-5.551e-17]处
边界处的u(1,y)值=(-0.000388888888888889, 0.000388888888888876)
边界处的v(1,y)值=(0.00166666666666667, 0.00166666666666663)

![](img/1efa499e54f125ba967a3ee5769e0525_65_0.png)

上图显示了在$x = l$处，对于情况2边界条件（DBCs），$u(l, y)$（黑色）和$v(l, y)$（蓝色）沿不同$y$位置的分布。

## 2.7.4 不同边界条件的比较

接下来，我们在同一张图中绘制两种不同边界条件情况下悬臂梁根部的位移分布，以便于比较：

```
title = ["情况1 u(1,y)", "情况2 u(1,y)"]
plot2curveS((uy.subs(y,x),uy2.subs(y,x)), -.1, .1, title=title)
```

情况1 u(1,y)的最大值=3.294e-02，位于x=-0.1处
情况2 u(1,y)的最大值=3.889e-04，位于x=0.0999999999999999处
情况1 u(1,y)的极值=[ 1.850e-17]，位于x=[-5.551e-17]处
情况2 u(1,y)的临界值=[-6.652e-50]，位于x=[-5.551e-17]处
情况1 u(1,y)边界值=(0.0329444444444444,-0.0329444444444441)
情况2 u(1,y)边界值=(-0.000388888888888889,0.000388888888888876)

![](img/1efa499e54f125ba967a3ee5769e0525_66_0.png)

上图比较了在$x = l$处，情况1 DBCs（黑色）与情况2 DBCs（蓝色）的$u(l, y)$沿不同$y$位置的分布。

```
title = ["情况1 v(l,y)", "情况2 v(l,y)"]  # 这两条曲线重叠
plot2curves((vy.subs(y,x),vy2.subs(y,x)), -.1, .1, title=title)
```

情况1 v(l,y)的最大值=1.667e-03，位于x=-0.1处
情况2 v(l,y)的最大值=1.667e-03，位于x=-0.1处
情况1 v(l,y)的极值=[ 5.136e-34]，位于x=[-5.551e-17]处
情况2 v(l,y)的临界值=[ 5.136e-34]，位于x=[-5.551e-17]处
情况1 v(l,y)边界值=(0.001666666666666667, 0.001666666666666663)
情况2 v(l,y)边界值=(0.001666666666666667, 0.001666666666666663)

![](img/1efa499e54f125ba967a3ee5769e0525_66_1.png)

上图比较了在$x = l$处，情况1 DBCs（黑色）与情况2 DBCs（蓝色）的$v(l, y)$沿不同$y$位置的分布。两条曲线重叠。

## 2.7.5 位移场的等高线图

接下来，我们使用以下代码段以等高线图的形式绘制位移场：

```
def field_plot(sp_f, X, x_mesh, y_mesh, title='', flip='No'):
    """绘制由sympy函数`sp_f`定义的给定场，
    在由X=Matrix([x, y])定义的x-y平面上，
    并网格化为x_mesh, y_mesh。
    """
    np_f = lambdify(X, sp_f, "numpy")  # 转换为numpy
    f_mesh = np_f(x_mesh, y_mesh)

    vmin = np.min(f_mesh); vmax = np.max(f_mesh)  # 寻找极值
    print(f"定义域内的值：最大值={vmax:g}；最小值={vmin:g}")

    fig = plt.gcf()  # 创建绘图
    cntur = plt.contourf(x_mesh, y_mesh, f_mesh, cmap="seismic", levels=50)
    cbar = fig.colorbar(cntur)

    # 如果需要，翻转绘图：
    if flip == 'y':
        plt.gca().invert_yaxis()
    elif flip == 'x':
        plt.gca().invert_xaxis()
    elif flip == 'xy':
        plt.gca().invert_xaxis()
        plt.gca().invert_yaxis()

    plt.axis("equal")
    plt.title(title)
    return cntur
```

```
# 绘制位移的等高线图：

from collections import OrderedDict

# 使用之前获得的解重新定义：
u_final = -P*h**2*y/(8*G*I) + P*y**3/(6*G*I) + P*l**2*y/(2*E*I) \n          - P*nu*y**3/(6*E*I) - P*x**2*y/(2*E*I)
v_final = P*l**3/(3*E*I) - P*l**2*x/(2*E*I) + P*nu*x*y**2/(2*E*I) \n          + P*x**3/(6*E*I)

x, y  = symbols('x, y')
X = sp.Matrix([x, y])
l_val = 2; h_val = 1
# 创建网格：
x_mesh, y_mesh = np.mgrid[0.:l_val:100j, -h_val/2:h_val/2:100j]

dict_= {P:1, E:1, I:1, nu:1/3, G:3/8, l:l_val, h:h_val}
di = sp.nsimplify(u_final.subs(dict_))
#di = sp.nsimplify(v_final.subs(dict_))  # 要绘制位移v
display(Math(f"\text{{ 位移$u(x,y)$}}={latex(di)}"))
```

plt.figure()
plt.ioff()
# plt.ion() # 取消注释以显示绘图
field_plot(di, x, x_mesh, y_mesh, title=' 位移 $u$', flip='y')
plt.savefig('imagesSM/CantiLever2D_u.png', dpi=500, bbox_inches='tight')
# plt.show(); # 取消注释以显示绘图

位移 $u(x, y) = -\frac{x^2 y}{2} + \frac{7 y^3}{18} + \frac{5 y}{3}$

域内值：最大值=0.881944；最小值=-0.881944

二维实体悬臂梁的水平位移 $u$ 的等高线图如图 2.5 所示。如图所示，在 $x = 0$ 处，上表面的水平位移 $u$ 为负值，表示其运动方向与 $x$ 方向相反，这是符合预期的。相反，在下表面，位移方向为正 $x$ 方向。读者可以使用相同的 Python 函数绘制垂直位移 $v$：

![](img/1efa499e54f125ba967a3ee5769e0525_68_0.png)

**图 2.5.** 二维矩形悬臂实体中水平位移解的等高线图。

接下来，让我们使用 `field_plot()` 函数绘制正应力 $\sigma_{xx}$。

```python
# 使用获得的解重新定义应力：
σ = sp.Matrix([[-12*P*x*y/h**3], [0], [3*P*(-h**2 + 4*y**2)/(2*h**3)]])

σ_xxi = sp.nsimplify(σ[0].subs(dict_))
print(f"$\sigma_{xx}(x,y)$ to be plotted = {latex(σ_xxi)}")

plt.figure()
plt.ioff()
#plt.ion()                    # 取消注释以显示绘图
field_plot(σ_xxi, X, x_mesh, y_mesh, title=' 应力 $\sigma_{xx}$')
plt.savefig('imagesSM/CantiLever_Sxx.png', dpi=500, bbox_inches='tight')
#plt.show();                  # 取消注释以显示绘图
```

待绘制的 $\sigma_{xx}(x,y)$ = $-12xy$

域内值：最大值=12；最小值=-12

二维矩形悬臂实体中正应力 $\sigma_{xx}$ 的等高线图如图 2.6 所示。可以观察到，正应力 $\sigma_{xx}$ 在 $x = 0$ 处为零，并随着 $x$ 的增加而逐渐（线性）增大，这符合预期。正应力的最高水平出现在上表面和下表面。

![](img/1efa499e54f125ba967a3ee5769e0525_69_0.png)

**图 2.6.** 二维矩形悬臂实体中正应力解的等高线图。

读者可以通过稍微修改代码来绘制剪应力 $\sigma_{xy}$ 的等高线。

## 2.8 均布载荷下的简支矩形

考虑一个薄矩形二维实体，其上表面承受均布载荷 $p$，如图 2.7 所示。该实体不受体力作用，并且是简支的，这意味着 A 点和 B 点的垂直位移固定为零，且 A 点和 B 点的水平位移之和也为零。

我们的任务是求解应力、应变和位移关于 $x$ 和 $y$ 的函数，假设材料的杨氏模量 $E$ 和泊松比 $\nu$ 已知。

### 2.8.1 应力函数构造

由于没有体力，应力函数必须满足方程 (2.29)。我们将基于以下考虑选择一个候选应力函数。

根据图 2.7 所示的问题设置以及上一节的悬臂矩形问题，我们知道应力函数 $\phi$ 在较短维度 $x$ 上的阶数比在较长维度 $y$ 上的阶数低两阶。对于悬臂梁，$\phi$ 中 $x$ 的阶数为 1，$y$ 的阶数为 3。考虑到均布常力 $p$，我们将函数的阶数至少提高一阶。

因此，我们可以考虑对 $x$ 使用最高二阶项，对 $y$ 使用最高五阶项，如方程 (2.30) 所示。这应该能为 $\phi$ 提供足够数量的基函数。所选的 BBF（基函数）在下文中以红色显示：

$1, x, y, \color{red}{xy}, x^2, y^2, x^3, \color{red}{yx^2}, \color{red}{xy^2}, y^3$ & $\leq$ 三阶
$(3x^2y^2 - x^4), x^3y, xy^3, \color{red}{(3x^2y^2 - y^4)}, (x^4 - y^4)$ & 四阶
$\color{red}{(5x^2y^3 - y^5)}, (x^3y^2 - xy^4), (5x^4y - y^5), (x^5 - 5xy^4)$ & 五阶

再次注意，我们排除了线性基函数，因为这些线性项对应力没有贡献。因此，我们的应力函数可以表示为以下九个选定 BBF 的线性组合：

$\phi = a_0xy + a_1x^2 + a_2y^2 + a_3yx^2 + a_4xy^2 + a_5y^3 + a_6xy^3 + a_7(3x^2y^2 - y^4) + a_8(5x^2y^3 - y^5)$

其中 $a_i$ ($i = 0, 1, \dots, 8$) 是未知常数。

由于我们只使用 BBF，方程 (2.60) 中给出的 $\phi$ 自动满足方程 (2.29)。应力函数使用以下代码片段定义：

```python
E, G, I, h, l, nu, p = sp.symbols('E,G,I,h,l,nu,p', nonnegative=True)
x, y  = symbols('x, y')                    # 定义符号变量
X = sp.Matrix([x, y])

# BBF 的未知常数：
a0, a1, a2, a3, a4, a5, a6, a7, a8=symbols('a0,a1,a2,a3,a4,a5,a6,a7,a8')
σxx, σxy, σyy = symbols('σ_xx, σ_xy, σ_yy')

ϕ = sp.Function('ϕ')(x, y)                # 定义符号应力函数
ϕ = a0*x*y + a1*x**2 + a2*y**2+a3*y*x**2+a4*x*y**2+a5*y**3 \
    +a6*x*y**3+a7*(3*x**2*y**2-y**4)+a8*(5*x**2*y**3-y**5)
ϕ                                        # 构造的应力函数
```

$a_0xy + a_1x^2 + a_2y^2 + a_3x^2y + a_4xy^2 + a_5y^3 + a_6xy^3 + a_7 \cdot (3x^2y^2 - y^4) + a_8 \cdot (5x^2y^3 - y^5)$

### 2.8.2 应力解

使用应力函数和方程 (2.22)，应力的通式如下：

```python
σxx = ϕ.diff(y,2)
σyy = ϕ.diff(x,2)
σxy = -(ϕ.diff(x,1)).diff(y,1)

σ_ai = Matrix([σxx, σyy, σxy])  # 包含常数 a_i 的应力
display(Math(f"\text{{ 应力向量}}={latex(σ_ai)}"))
```

应力向量

$$= \begin{bmatrix} 2\left(a_2 + a_4x + 3a_5y + 3a_6xy + 3a_7\left(x^2 - 2y^2\right) + 5a_8y\left(3x^2 - 2y^2\right)\right) \\ 2\left(a_1 + a_3y + 3a_7y^2 + 5a_8y^3\right) \\ -a_0 - 2a_3x - 2a_4y - 3a_6y^2 - 12a_7xy - 30a_8xy^2 \end{bmatrix}$$

#### 对称条件

为了更简便地确定这些常数，我们首先使用对称条件。根据图 2.7 给出的问题设置，我们知道正应力 $\sigma_{xx}$ 和 $\sigma_{yy}$ 应该关于 $x$ 对称，而剪应力 $\sigma_{xy}$ 应该关于 $x$ 反对称。因此，$a_0$、$a_4$ 和 $a_6$ 必须为零。

```python
σ_ai[0] = σ_ai[0].subs({a4:0, a6:0})
σ_ai[2] = σ_ai[2].subs({a0:0, a4:0, a6:0})
display(Math(f"\text{{ 简化后的应力}}={latex(σ_ai)}"))
```

简化后的应力 = $$\begin{bmatrix} 2a_2 + 6a_5y + 6a_7\left(x^2 - 2y^2\right) + 10a_8y\left(3x^2 - 2y^2\right) \\ 2\left(a_1 + a_3y + 3a_7y^2 + 5a_8y^3\right) \\ -2a_3x - 12a_7xy - 30a_8xy^2 \end{bmatrix}$$

#### 上下边缘的边界条件

我们得到了简化后的应力，其中仍然包含六个未知常数。现在我们可以使用问题域较长边（即上下边缘或表面）的 SBC（应力边界条件）：

$$\sigma_{yy}\big|_{y=-h/2} = -p; \quad \sigma_{xy}\big|_{y=-h/2} = 0 \quad \text{在上边缘}$$
$$\sigma_{yy}\big|_{y=h/2} = 0; \quad \sigma_{xy}\big|_{y=h/2} = 0 \quad \text{在下边缘}$$
(2.61)

这给出了四个 SBC 条件，可用于确定四个常数。代码片段如下：

```python
SBCs = []
SBCs.append(σ_ai[1].subs(y, h/2))
SBCs.append(σ_ai[1].subs(y, -h/2) + p)
SBCs.append(σ_ai[2].subs(y, h/2))
SBCs.append(σ_ai[2].subs(y, -h/2))
display(SBCs[:2])
display(SBCs[2:])
```

$$\left[2a_1 + a_3h + \frac{3a_7h^2}{2} + \frac{5a_8h^3}{4}, \quad 2a_1 - a_3h + \frac{3a_7h^2}{2} - \frac{5a_8h^3}{4} + p\right]$$

$$\left[-2a_3x - 6a_7hx - \frac{15a_8h^2x}{2}, \quad -2a_3x + 6a_7hx - \frac{15a_8h^2x}{2}\right]$$

由于方程 (2.61) 需要在梁表面的任何点都得到满足，因此所有上述表达式对于任何 $x$ 都必须为零。因此，$x^1$ 和 $x^0$ 的系数必须为零。显然，第三和第四个条件中 $x$ 的系数必须为零。完成所有这些操作的 Python 代码片段如下：

```python
SBCs.append(SBCs[ 2].coeff(x,1))  # 添加两个条件
SBCs.append(SBCs[-1].coeff(x,1))

sln_SBC = sp.solve(SBCs, [a1, a2, a3, a5, a7, a8])
display(Math(f"\text{{ $a_i$ 的解}} ={latex(sln_SBC)}"))

σ_ai = σ_ai.subs(sln_SBC)
display(Math(f"\text{{ 常数约化后的应力}}={latex(σ_ai)}"))
```

$a_i$ 的解 = $\left\{a_1 : -\frac{p}{4}, \quad a_3 : \frac{3p}{4h}, \quad a_7 : 0, \quad a_8 : -\frac{p}{5h^3}\right\}$

常数约化后的应力 = $$\begin{bmatrix} 2a_2 + 6a_5y - \frac{2py(3x^2 - 2y^2)}{h^3} \\ -\frac{p}{2} + \frac{3py}{2h} - \frac{2py^3}{h^3} \\ -\frac{3px}{2h} + \frac{6pxy^2}{h^3} \end{bmatrix}$$

应力表达式仍然包含两个常数。这一次，我们将使用问题域较短边（即矩形的左右边缘）的力边界条件（FBCs）。由于这些边缘上的应力是 $x$ 的函数，因此不可能在边缘的每个点都满足 SBCs。因此，我们使用积分形式的条件，这意味着平衡是基于力的。这就是这些条件被称为力边界条件的原因。另外，由于我们之前已经使用了对称条件，现在只需在一个边缘（例如右边缘）施加积分平衡条件。公式如下：

$$\int_{-h/2}^{h/2} \sigma_{xx}|_{x=l} \, dy = 0 \quad \text{总法向应力为零}$$

$$\int_{-h/2}^{h/2} y \sigma_{xx}|_{x=l} \, dy = 0 \quad \text{关于 } z \text{ 的总力矩为零}$$

这给出了两个力边界条件，可用于确定剩余的两个常数。代码片段如下：

```
FBCs = []
FBCs.append(sp.integrate( σ_ai[0].subs(x, l), (y, -h/2, h/2)))
FBCs.append(sp.integrate(y*σ_ai[0].subs(x, l), (y, -h/2, h/2)))

sln_FBC = sp.solve(FBCs, [a2, a5])
display(Math(f"\text{{ Solutions for $a_i$}} ={latex(sln_FBC)}"))

σ = sp.simplify(σ_ai.subs(sln_FBC))
display(Math(f"\text{{ Final solution for stresses}}={latex(σ)}"))
```

$a_i$ 的解为 $\left\{ a_2 : 0, \; a_5 : \frac{-h^2p + 10l^2p}{10h^3} \right\}$

应力的最终解为 $$\begin{bmatrix} \frac{py(-3h^2+30l^2-30x^2+20y^2)}{5h^4} \ \frac{p(-h^3+3h^2y-4y^3)}{2h^3} \ \frac{3px(-h^2+4y^2)}{2h^3} \end{bmatrix}$$

我们已经求出了所有应力的解。它们都是多项式形式。法向应力 $\sigma_{xx}$ 在 $x$ 方向上呈二次变化，在 $y$ 方向上呈三次变化。法向应力 $\sigma_{yy}$ 不随 $x$ 变化，但随 $y$ 呈三次变化。剪应力 $\sigma_{xy}$ 在 $x$ 方向上呈线性变化，在 $y$ 方向上呈二次变化。应力解可以手动重新整理为更易读的形式：

$$\sigma_{xx} = -\frac{6py}{h^3}(l^2 - x^2) + \frac{py}{h}\left(\frac{4y^2}{h^2} - \frac{3}{5}\right)$$

$$\sigma_{yy} = -\frac{p}{2}\left(1 + \frac{y}{h}\right)\left(1 - \frac{2y}{h}\right)^2$$

$$\sigma_{xy} = -\frac{6px}{h^3}\left(\frac{h^2}{4} - y^2\right)$$

这些解应该满足所有必要的条件。在获得应力解后进行验证是一个好习惯，使用 Python 代码很容易做到。

## 2.8.3 解的验证

首先，让我们检查平衡方程：

```
equ_x = (σ[0].diff(x)+σ[2].diff(y)).simplify()
display(Math(f"\text{{Equilibrium in the $x$-direction?}}:\n{latex(equ_x==0)}"))

equ_y = (σ[1].diff(y)+σ[2].diff(x)).simplify()
display(Math(f"\text{{Equilibrium in the $y$-direction?}}:\n{latex(equ_y==0)}"))
```

$x$ 方向平衡？：True
$y$ 方向平衡？：True

接下来，检查相容性条件：

```
Laplacian_σ = (σ[0]+σ[1]).diff(x,2) + (σ[0]+σ[1]).diff(y,2)    # ∇^2σ

display(Math(f"\text{{ Is compatibility holds?}}:\n{latex(Laplacian_σ==0)}"))
```

相容性是否成立？：True

以下代码片段确认了顶部和底部边缘的边界条件均已满足：

```
σ_top = sp.simplify(σ.subs(y,-h/2))
σ_bottom = sp.simplify(σ.subs(y,h/2))
display(Math(f" \text{{ Stresses on top edge}}={latex(σ_top)}; \;\;\;\n\text{{ Stresses on bottom edge}}={latex(σ_bottom)}"))
```

顶部边缘应力 = $\begin{bmatrix} \frac{p(-h^2-15l^2+15x^2)}{5h^2} \ -p \ 0 \end{bmatrix}$;

底部边缘应力 = $\begin{bmatrix} \frac{p(h^2+15l^2-15x^2)}{5h^2} \ 0 \ 0 \end{bmatrix}$

在左右边缘，法向应力的边界条件在积分意义上得到满足。剪应力也是如此。剪应力的积分将给出总垂直剪力（通常称为支反力），可以使用以下表达式计算：

```
F_L = sp.integrate(σ[2].subs(x, -l), (y, -h/2, h/2))    # 左侧力
F_R = sp.integrate(σ[2].subs(x,  l), (y, -h/2, h/2))    # 右侧力
display(Math(f"\text{{Support force at left  edge}}={latex(F_L)}"))
display(Math(f"\text{{Support force at right edge}}={latex(F_R)}"))
```

左侧支反力 = $lp$
右侧支反力 = $-lp$

如图 2.7 所示，平衡要求

$p(2l) - F_L + F_R = 0$

以下代码片段确认了这一点：

```
equ_all = (p*2*l - F_L + F_R).simplify()
display(Math(f"\text{{Equilibrium of all forces in $y$-direction?}}:\{latex(equ_all==0)}"))
```

所有力在 $y$ 方向平衡？：True

以下代码片段显示了固体左边缘的应力分量：

```
σxx_L = sp.simplify(σ[0].subs(x,-l))
σxy_L = sp.simplify(σ[2].subs(x,-l))
display(Math(f"\text{{$σ_{{xx}}$ at left edge}}={latex(σxx_L)};\;"
            f"\text{{$σ_{{xy}}$ at left edge}}={latex(σxy_L)}"))
```

左边缘的 $σ_{xx}$ = $\frac{py(-3h^2 + 20y^2)}{5h^3}$；左边缘的 $σ_{xy}$ = $\frac{3lp(h^2 - 4y^2)}{2h^3}$

从上一个代码单元的输出可以看出，法向应力 $σ_{xx}$ 在左（和右）边缘不为零。但截面上的总法向力（积分）和总力矩为零。这意味着非零应力在局部是平衡的。剪应力 $σ_{xy}$ 也是如此。总剪力与总剪力 $pl$ 平衡，但其分布可能不均匀。根据圣维南原理，所获得的解在远离左（和右）边缘的区域是有效的。

读者可以作为练习，验证积分平衡条件（公式 2.62）是否满足。

## 2.8.4 与薄梁解的比较

如果我们将二维矩形固体视为一根梁（宽度 $b = 1$），其特性如下 [7]：

1. 截面矩形的惯性矩为 $I = \frac{h^3}{12}$。
2. 从顶面到截面上 $y$ 处的面积静矩为 $Q = \frac{h^2}{8} - \frac{y^2}{2}$。

截面上的合力包括（见图 2.7）：

1. $x$ 处的弯矩：$M = pl(l - x) - \frac{p}{2}(l - x)^2 = \frac{p}{2}(l^2 - x^2)$。
2. $x$ 处的剪力：$V = -pl + p(l - x) = -qx$。

在这种情况下，公式 (2.63) 可以改写为

$$\sigma_{xx} = \frac{My}{I} + \frac{py}{h} \left( \frac{4y^2}{h^2} - \frac{3}{5} \right)$$
$$\sigma_{yy} = -\frac{p}{2} \left( 1 + \frac{y}{h} \right) \left( 1 - \frac{2y}{h} \right)^2 \quad (2.65)$$
$$\sigma_{xy} = \frac{VQ}{I}$$

红色的两项与基于欧拉-伯努利理论的薄梁解相同。弹性力学理论给出了其余项。剪应力解完全相同，法向应力 $\sigma_{yy}$ 是完全新增的，而法向应力 $\sigma_{xx}$ 有一个额外的项。对于 $x = 0$ 和 $y = h/2$ 处的 $\sigma_{xx}$ 结果，假设 $l = h$（梁跨度是其高度的两倍），额外项是主导项（红色部分）的 1/15。如果 $l = 2h$，该比例变为 1/60。

```
# 主导项 额外项
#σxx = p*y*(30*l**2-30*x**2 + 20*y**2-3*h**2 )/(5*h**3)
ratio = (20*y**2-3*h**2)/(30*l**2 - 30*x**2)
display(Math(f" \text{{additional_term/leading_term ($l=h$)}}=\n{latex(ratio.subs({x:0, y:h/2}).subs({l:h}))}"))
display(Math(f" \text{{additional_term/leading_term ($l=h$)}}=\n{latex(ratio.subs({x:0, y:h/2}).subs({l:2*h}))}"))
```

额外项/主导项 $(l = h) = \frac{1}{15}$

额外项/主导项 $(l = h) = \frac{1}{60}$

很明显，当梁是细长梁时，薄梁理论能给出更好的近似。

## 2.8.5 应力图

让我们绘制这些应力在承受顶面分布力的矩形截面上的分布。

```
# 绘制 SymPy 表达式（将 sympy 函数转换为 numpy 函数）：

fij = [1, 1, 1, "x1", "y1"] # 定义图形网格
#plt.ioff()
plt.ion()
fig_s = plt.figure(figsize=(4,2.5))

p_val = 1; l_val = 1; h_val = 1
print(f" p = {p_val}, l = {l_val}, h = {h_val}")
dic_ = {p:p_val, l:l_val, h:h_val, x:l_val/2}
np_sxx = sp.lambdify((y), σ[0].subs(dic_),'numpy') # 转换为 numpy
np_syy = sp.lambdify((y), σ[1].subs(dic_),'numpy')
np_sxy = sp.lambdify((y), σ[2].subs(dic_),'numpy')

labels=[r'$σ_{xx}$ at $x=l/2$', r'$σ_{yy}$ at $x=l/2$',
        r'$σ_{xy}$ at $x=l/2$']

y_data = np.linspace(-h_val/2, h_val/2, 400) # 绘图中的 y 轴
f_data = [np_sxx(y_data), np_syy(y_data), np_sxy(y_data)]

gr.plot_fij(fig_s, y_data, f_data, labels, '$y$', 'Stresses', fij)
plt.savefig('imagesSM/stresses_y.png',dpi=500,bbox_inches='tight')
plt.show()
```

p=1,l=1,h=1

这些应力在 $x = l/2$ 处截面上的分布绘制在图 2.8 中。可以看出，最大的应力是法向应力 $σ_{xx}$。它在截面上不是线性分布的，这与薄梁理论不同。线性分布低估了两个表面上的应力水平。剪应力 $σ_{xy}$ 呈抛物线分布，在两个表面上为零，这与结果相同

## 2.8.6 应力的等值线图

简支梁中正应力 $\sigma_{xx}$ 的等值线可以使用前面提供的 `field_plot()` 函数绘制：

```python
# 使用获得的解重新定义应力：
x, y  = symbols('x, y')                     # 定义符号变量
X = sp.Matrix([x, y])

$\sigma$ = sp.Matrix([[p*y*(-3*h**2 + 30*l**2 - 30*x**2 + 20*y**2)/(5*h**3)],\n                [p*(-h**3 + 3*h**2*y - 4*y**3)/(2*h**3)], \n                [3*p*x*(-h**2 + 4*y**2)/(2*h**3)]])
display(Math(f"\text{{ Stresses}}={latex(\sigma.T)}"))

l_val = 1; h_val = 1
dict_ = {p:1, l:l_val, h:h_val}
```

```python
# 创建网格：
x_mesh, y_mesh = np.mgrid[-l_val:l_val:200j, -h_val/2:h_val/2:100j]
σxxi = sp.nsimpify(σ[0].subs(dict_))
display(Math(f" \text{{$\sigma_{{xx}}}(x,y)$ to be plotted}}=\n\scriptsize{{latex(σxxi)}}"))

plt.figure()
plt.ioff()
#plt.ion()                   # 取消注释以显示绘图
field_plot(σxxi, X, x_mesh, y_mesh, title=' Stress $\sigma_{xx}$', flip='y')
plt.savefig('./imagesSM/SS_Rectangle_Sxx.png',dpi=500,bbox_inches='tight')
#plt.show();                 # 取消注释以显示绘图
```

$$Stresses = \left[ \frac{py(-3h^2+30l^2-30x^2+20y^2)}{5h^3} \quad \frac{p(-h^3+3h^2y-4y^3)}{2h^3} \quad \frac{3px(-h^2+4y^2)}{2h^3} \right]$$

$$\sigma_{xx}(x,y) \text{ to be plotted} = \frac{y(-30x^2 + 20y^2 + 27)}{5}$$

定义域内的值：最大值=3.19992；最小值=-3.19992

尺寸为 $l \times h = 2 \times 1$ 的简支矩形二维实体中正应力 $\sigma_{xx}$ 的等值线图绘制在图 2.9 中。可以发现，正如预期的那样，正应力 $\sigma_{xx}$ 在 $x = \pm l$ 处为零，并随着 $|x|$ 的减小而（二次方地）逐渐增大。正应力的最高水平出现在上下表面。同时观察到，正应力 $\sigma_{xx}$ 关于 $x = 0$ 对称，关于 $y = 0$ 反对称。

读者可以通过稍微修改代码来绘制正应力 $\sigma_{xy}$ 的等值线图。

## 2.8.7 应变解

利用已获得的应力和本构方程 (2.5)，可以使用以下代码片段计算矩形实体中的应变：

```python
# 将应力分量重新定义为符号变量
display(Math(f"\text{{ Stresses}}={latex(\sigma.T)}"))

# 应变公式（平面应力问题）：
\epsilon_{xx}, \epsilon_{yy}, \gamma_{xy} = symbols('\epsilon_xx, \epsilon_yy, \gamma_xy')

\epsilon_{xx} = (1/E*(\sigma[0]-\nu*\sigma[1])).expand().simplify()    # 计算应变
\epsilon_{yy} = (1/E*(\sigma[1]-\nu*\sigma[0])).expand().simplify()
\gamma_{xy} = (2*(1+\nu)*\sigma[2]/E).expand().simplify()
\epsilon = Matrix([\epsilon_{xx}, \epsilon_{yy}, \gamma_{xy}])
display(Math(f"\text{{Strains \epsilon}}={latex(\epsilon)}"))
```

$$\text{Stresses} = \left[\begin{array}{ccc} \frac{py(-3h^2+30l^2-30x^2+20y^2)}{5h^3} & \frac{p(-h^3+3h^2y-4y^3)}{2h^3} & \frac{3px(-h^2+4y^2)}{2h^3} \end{array}\right]$$

$$\text{Strains } \epsilon = \left[\begin{array}{c} \frac{p(5h^3\nu-3h^2y(5\nu+2)+20y(3l^2+\nu y^2-3x^2+2y^2))}{10Eh^3} \ \frac{p(-5h^3+3h^2y(2\nu+5)+20y(-3l^2\nu+3\nu x^2-2\nu y^2-y^2))}{10Eh^3} \ \frac{3px(-h^2+4y^2)(\nu+1)}{Eh^3} \end{array}\right]$$

## 2.8.8 位移解

通常，在计算位移之前，让我们检查给定的应变是否满足相容性方程 (2.8)，这是给定应变场存在位移场的必要条件。

```python
comptblty = (\epsilon_{xx}.diff(y,2)+\epsilon_{yy}.diff(x,2)-\gamma_{xy}.diff(x).diff(y)).simplify()
print(f"Is compatibility condition satisfied? {comptblty==0}")
```

Is compatibility condition satisfied? True

相容性条件得到满足，因此我们现在可以继续计算位移。

利用应变-位移关系方程 (2.7)，我们可以通过积分获得位移。该过程与前面示例中使用的方法类似。让我们对方程 (2.7) 中的前两个方程进行积分：

```python
# 通过积分求位移
f = sp.Function('f')(y)  # 准备一个积分函数

u_with_f = sp.integrate(ε[0],(x)) + f  # 关于 x 的积分常数：f(y)
u_with_f = u_with_f.expand().doit()
display(Math(f" \text{{ $u$ with f}}={latex(u_with_f)}"))

g = sp.Function('g')(x)

v_with_g = sp.integrate(ε[1],(y)) + g  # 关于 y 的积分常数：g(x)
v_with_g = v_with_g.expand().doit()
display(Math(f" \text{{ $v$ with g}}={latex(v_with_g)}"))
```

u with $f = f(y) + \frac{\nu p x}{2E} - \frac{3\nu p x y}{2Eh} - \frac{3p x y}{5Eh} + \frac{6l^2 p x y}{Eh^3} + \frac{2\nu p x y^3}{Eh^3} - \frac{2p x^3 y}{Eh^3} + \frac{4p x y^3}{Eh^3}$

v with $g = g(x) - \frac{p y}{2E} + \frac{3\nu p y^2}{10Eh} + \frac{3p y^2}{4Eh} - \frac{3l^2 \nu p y^2}{Eh^3} + \frac{3\nu p x^2 y^2}{Eh^3} - \frac{\nu p y^4}{Eh^3} - \frac{p y^4}{2Eh^3}$

产生了两个未知函数。现在，将 $u$ 和 $v$ 代入方程 (2.7) 中的第三个方程，得到：

```python
expr = (diff(u_with_f,y) + diff(v_with_g,x) - ε[2]).expand()
display(Math(f" \text{{ Expression from the strain relation}}=\n{latex(expr)}"))
```

Expression from the strain relation

$= \frac{d}{dy}f(y) + \frac{d}{dx}g(x) + \frac{3\nu p x}{2Eh} + \frac{12p x}{5Eh} + \frac{6l^2 p x}{Eh^3} - \frac{2p x^3}{Eh^3}$

上述方程必须为零。我们将其各项重新组合如下：

$\underbrace{\frac{d}{dy}f(y)}_{F(y)} + \underbrace{\frac{d}{dx}g(x) + \frac{3\nu p x}{2Eh} + \frac{12p x}{5Eh} + \frac{6l^2 p x}{Eh^3} - \frac{2p x^3}{Eh^3}}_{G(x)} = 0$  (2.66)

可以看出，$F(y)$ 是仅关于 $y$ 的函数，而 $G(x)$ 是仅关于 $x$ 的函数。然而，它们的和必须为零。除非 $F(y)$ 和 $G(x)$ 是常数，否则这是不可能的。因此，我们令 $F(y) = c_F$ 和 $G(x) = c_G$。这给出了以下三个独立的方程：

$$\frac{d}{dx}g(x) + \frac{3\nu px}{2Eh} + \frac{12px}{5Eh} + \frac{6l^2px}{Eh^3} - \frac{2px^3}{Eh^3} = c_G \quad (2.67)$$
$$\frac{d}{dy}f(y) = c_F \quad (2.68)$$
$$c_F + c_G = 0 \quad (2.69)$$

方程 (2.67) 和 (2.68) 是一维微分方程，每个方程只有一个未知函数，而方程 (2.69) 是一个简单的代数方程。我们首先对这两个微分方程进行积分。我们首先识别表达式中的各项：

```python
# 使用 sp.args() 定位表达式中的各项：
display(Math(f" \text{{ Terms in the expression:}}{latex(expr.args)}"))
```

Terms in the expression: $\left(-\frac{2px^3}{Eh^3}, \frac{12px}{5Eh}, \frac{6l^2px}{Eh^3}, \frac{3\nu px}{2Eh}, \frac{d}{dy}f(y), \frac{d}{dx}g(x)\right)$

对方程 (2.67) 关于 $x$ 进行积分：

```python
c0, c1, cF, cG = symbols('c0, c1, c_F, c_G') #积分常数

# 通过积分求 g(x)：
integrand = cG-expr.args[0]-expr.args[1]-expr.args[2]-expr.args[3]
g = sp.integrate(integrand, (x)) + c0 # 添加一个积分常数
g = g.expand().doit()
display(Math(f" \text{{ Function $g(x)$}}={latex(g)}"))
```

Function $g(x) = c_0 + c_Gx - \frac{3\nu px^2}{4Eh} - \frac{6px^2}{5Eh} - \frac{3l^2px^2}{Eh^3} + \frac{px^4}{2Eh^3}$

对方程 (2.68) 关于 $y$ 进行积分：

```python
# 通过积分求 f(y)：
integrand = cF
f = sp.integrate(integrand,(y)) + c1
f = f.expand().doit()
display(Math(f" \text{{ Function $f(x)$}}={latex(f)}"))
```

Function $f(x) = c_1 + c_Fy$

现在，形成位移 $u$ 的一般表达式：

```python
u = sp.integrate(ε[0], (x)) + f
display(Math(f" \text{{ $u$}}=\scriptsize {latex(u)}"))
```

$u = c_1 + c_F y - \frac{2px^3y}{Eh^3} + \frac{x(5h^3\nu p - 15h^2\nu py - 6h^2py + 60l^2py + 20\nu py^3 + 40py^3)}{10Eh^3}$

推导位移 $v$ 的表达式：

```
v = sp.integrate(ε[1], (y)) + g
display(Math(f" \text{{ $v$}}=\scriptsize {latex(v)}"))
```

$v = c_0 + c_G x - \frac{py}{2E} - \frac{3\nu px^2}{4Eh} - \frac{6px^2}{5Eh} - \frac{3l^2px^2}{Eh^3} + \frac{px^4}{2Eh^3} + \frac{y^4(-2\nu p - p)}{2Eh^3} + \frac{y^2 \cdot (6h^2\nu p + 15h^2p - 60l^2\nu p + 60\nu px^2)}{20Eh^3}$

## 利用边界条件确定位移

我们已经得到了位移 $u$ 和 $v$ 的通解，其中包含积分常数 $c_0$ 和 $c_1$，以及未知常数 $c_F$ 和 $c_G$。总共有四个未知常数。因此，我们需要位移边界条件来确定这些常数。

根据我们问题的设定和图 2.7，边界条件为

$u|_{x=-l} + u|_{x=l} = 0; \quad v|_{x=-l} = 0; \quad v|_{x=l} = 0 \qquad (2.70)$

这给出了三个条件。结合方程 (2.69)，我们拥有足够数量的方程来确定这四个常数。让我们编写一个 SymPy 代码来实现：

```
cs=sp.solve([u.subs({x:l,y:0})+u.subs({x:-l,y:0}), v.subs({x:l,y:0}),
             v.subs({x:-l,y:0}),cF+cG], [c0, c1, cF, cG])
display(Math(f" \text{{ Constants found}}: {latex(cs)}"))
```

求得的常数：$\left\{ c_0 : \frac{15h^2l^2\nu p + 24h^2l^2p + 50l^4p}{20Eh^3}, \quad c_1 : 0, \quad c_F : 0, \quad c_G : 0 \right\}$

由于 $c_0$ 是挠度 $v$ 的常数项，我们可以将其赋值给一个变量 $v_0$ 以简化表达式。

```
v0 = sp.symbols('v0')
v0_ = cs[c0]  # use v0_ to store the value for v0
cs[c0] = v0
display(Math(f" \text{{ Constants found}}: {latex(cs)}"))
```

求得的常数：$\{c_0 : v_0, \quad c_1 : 0, \quad c_F : 0, \quad c_G : 0\}$

```
# Substitute the constants back to the displacement expression:
u_final = u.subs(cs).expand().simplify()
display(Math(f"\text{{ Solution $u(x,y)$}}=\n{latex(u_final)}"))
print(f'Is εxx=∂u/∂x? {(ε[0]-diff(u_final,x)).simplify()==0}')  # check

v_final = v.subs(cs).expand().simplify()
display(Math(f"\text{{ Solution $v(x,y)$}}={latex(v_final)}"))
print(f'Is εyy=∂v/∂y? {(εyy-diff(v_final,y)).simplify()==0}')  # check
print(f'γ_xy=∂u/∂y+∂v/∂x? ' \n    f'{(ε[2].expand()-diff(u_final,y)-diff(v_final,x)).simplify()==0}')
```

解 $u(x,y) = \frac{px(5h^3\nu - 3h^2y(5\nu + 2) + 20y(3l^2 + \nu y^2 - x^2 + 2y^2))}{10Eh^3}$

εxx=∂u/∂x 是否成立？ True

解 $v(x,y)$
$= \frac{Eh^3v_0 - \frac{h^3py}{2} + \frac{3h^2p(-5\nu x^2+2\nu y^2-8x^2+5y^2)}{20} + \frac{p(-6l^2\nu y^2-6l^2x^2+6\nu x^2y^2-2\nu y^4+x^4-y^4)}{2}}{Eh^3}$

εyy=∂v/∂y 是否成立？ True
γ_xy=∂u/∂y+∂v/∂x 是否成立？ True

```
# For expression simplification only:
u_numer = sp.numer(u_final)
display(Math(f"\text{{Numer of $u$ }}=\scriptsize {latex(u_numer)}"))
v_numer = sp.numer(v_final)
display(Math(f"\text{{20×$v$Numer}}=\scriptsize {latex(20*v_numer)}"))
```

$u$ 的分子 $= px(5h^3\nu - 3h^2y(5\nu + 2) + 20y(3l^2 + \nu y^2 - x^2 + 2y^2))$

$20 \times v$ 的分子 $= 20Eh^3v_0 - 10h^3py + 3h^2p(-5\nu x^2 + 2\nu y^2 - 8x^2 + 5y^2)$
$+ 10p(-6l^2\nu y^2 - 6l^2x^2 + 6\nu x^2y^2 - 2\nu y^4 + x^4 - y^4)$

位移的最终解现在可以重新整理如下：

$u(x,y) = \frac{px}{10Eh^3}(5h^3\nu - 3h^2y(5\nu + 2) + 20y(3l^2 + \nu y^2 - x^2 + 2y^2))$

$v(x,y) = v_0 - \frac{p}{20Eh^3}\left(-10h^3py + 3h^2(-5\nu x^2 + 2\nu y^2 - 8x^2 + 5y^2)\right.$
$\left.+ (-60l^2\nu y^2 - 60l^2x^2 + 60\nu x^2y^2 - 10\nu y^4 + 20x^4 - 20y^4)\right)$

(2.71)

我们已经得到了应力、应变和位移的所有解。这些解是 $x$ 和 $y$ 的函数。让我们在一些关键位置检查这些解：

```
# Along neutral axis, $y=0$, the deflection (displacement v):
display(Math(f" \text{{ $v(x,0)$ along $y=0$ is}}: \n    {{latex(v_final.subs(y,0).subs(v0,v0_).expand())}}"))
# At $x=0, y=0$, the deflection:
display(Math(f" \text{{ $v(0,0)$ at tip of the beam is}}:\n    \small {{latex(v_final.subs({{x:0,y:0}}).subs(v0,v0_).expand())}}"))
```

沿 $y=0$ 的 $v(x,0)$ 为：$\frac{3l^2\nu p}{4Eh} + \frac{6l^2p}{5Eh} - \frac{3\nu px^2}{4Eh} - \frac{6px^2}{5Eh} + \frac{5l^4p}{2Eh^3} - \frac{3l^2px^2}{Eh^3} + \frac{px^4}{2Eh^3}$

梁尖端 $v(0,0)$ 为：$\frac{3l^2\nu p}{4Eh} + \frac{6l^2p}{5Eh} + \frac{5l^4p}{2Eh^3}$

读者可能会认出，尖端挠度中的项 $\frac{5l^4p}{2Eh^3}$ 实际上与基于欧拉-伯努利假设的细长梁的挠度相同。沿右边缘的位移如下所示：

```
# at $x = l$, the displacement u:
display(Math(f" \text{{ $u(l,y)$ along beam's root edge}}:\n    {{latex(u_final.subs({{x:l}}))}}"))
# at $x = l$, the displacement v:
display(Math(f" \text{{ $v(l,y)$ along beam's root edge}}:\n    {{latex(v_final.subs({{x:l}}))}}"))
```

沿梁根部边缘的 $u(l,y)$：
$$\frac{lp\left(5h^3\nu - 3h^2y\left(5\nu + 2\right) + 20y\left(2l^2 + \nu y^2 + 2y^2\right)\right)}{10Eh^3}$$

沿梁根部边缘的 $v(l,y)$：
$$\frac{Eh^3v_0 - \frac{h^3py}{2} + \frac{3h^2p\left(-5l^2\nu - 8l^2 + 2\nu y^2 + 5y^2\right)}{20} + \frac{p\left(-5l^4 - 2\nu y^4 - y^4\right)}{2}}{Eh^3}$$

读者可以使用上一节给出的相同代码绘制结果。

## 2.9 二维矩形固体的通用应力法

在前面的章节中，我们仔细选择了应力函数的基函数。当能找到一个好的选择时，它可以大大减少确定这些未知常数和推导必要公式的工作量。

当所有这些都需要手动完成时，这尤其有帮助。另一方面，做出这样的选择有时可能很困难。因此，问题自然就产生了：我们能否简单地使用低于某一阶的所有 BBFs，然后找到解？答案是肯定的，并且使用符号计算，这可以成为一种首选方法。

此外，每次我们为需要满足的条件创建表达式时，都需要确保所有阶次的单项式（关于 $x$ 或 $y$）的系数必须为零，并手动创建这些表达式。这也可以自动化。本节将为此目的编写 Python 函数。

我们将通过考虑一个更具挑战性的问题来演示这种**通用方法**：一个承受水压力和重力的坝体。

### 2.9.1 问题设定

考虑一个具有矩形截面的坝体，其底部被约束。坝体左侧表面承受水压力 $p(x)$，整个坝体承受重力 $\rho g$，如图 2.10 所示。顶部、左侧和右侧表面假定为自由表面。由于坝体沿 $z$ 轴方向很长，此问题应视为平面应变问题。

### 2.9.2 应力函数构造

由于体力是常数，应力函数需要满足双调和方程 (2.29)。对于尖端承受集中载荷的悬臂梁问题，我们使用了四阶及以下的 BBFs。由于坝体上的水压力是线性分布的，我们将选择更高阶的基函数，最高到六阶（总阶数）。在这种通用方法中，我们使用以下给出的所有六阶及以下的项，而不进行手动挑选，总共得到 19 个基函数，如下所示：

```
1, x, y, xy, x^2, y^2, x^3, yx^2, xy^2, y^3 \leq \text{third-order}
(3x^2y^2 - x^4), x^3y, xy^3, (3x^2y^2 - y^4), (x^4 - y^4) \quad \text{fourth-order}
(5x^2y^3 - y^5), (x^3y^2 - xy^4), (5x^4y - y^5), (x^5 - 5xy^4) \quad \text{fifth-order}
(5x^3y^3 - 3x^5y), (x^6 - 10x^4y^2 + 5x^2y^4), (xy^5 - x^5y),
(2x^6 - 15x^4y^2 + y^6) \quad \text{sixth-order}
\tag{2.72}
```

注意，我们排除了所有线性及以下的项，因为它们对应力没有贡献。应力函数表示为所有这 19 个 BBFs 的线性组合：

$$\phi(x, y) = a_0xy + a_1x^2 + \cdots + a_{18} \left(x^6 - 15x^2y^4 + 2y^6\right) \quad (2.73)$$

其中 $a_i$ ($i = 0, 1, \ldots, 18$) 是未知常数。这些是需要确定的 19 个常数。注意，在这种通用方法中，我们可以使用更多的 BBFs，但不能更少。另一方面，过多的额外项会导致大量额外的工作。

由于我们只使用 BBFs，方程 (2.73) 中给出的 $\phi$ 自动满足方程 (2.29)。应力函数是自动定义的，无需使用以下代码片段输入。注意，本节给出的代码单元格需要按顺序运行，因为某些变量具有递归性质。这意味着当一个代码单元格需要重新运行时，我们需要重新运行本节中它上方的一些代码单元格。

# 定义本问题涉及的符号变量：
E, G, I, h, l, nu, pg = sp.symbols('E,G,I,h,l,nu,pg', positive=True)
x, y, p = symbols('x, y, p', real=True)
X = sp.Matrix([x, y])

# 双调和基函数的未知常数：
a = sp.symbols("a0:19") # 未知常数
order = 6 # 双调和基函数的阶数
n_terms = 7 + (order-3)*4 # 双调和基函数的总项数
ai = Matrix([a[i] for i in range(n_terms)]) # 将系数构成向量
n_ai = len(ai)
print(f"未知常数的总数 = {n_ai}")

# 自动生成最高至6阶的双调和基函数：
BBFs = Matrix([x*y, x**2, y**2, x**3, x**2*y, x*y**2, y**3])
for i in range(3+1, order+1):
    bbfs = gr.create_nbf(i, X, dfn=4, prnt=False) # 阶数为i的双调和基函数。
    BBFs = BBFs.col_join(bbfs) # 侧向连接

φ0 = ai.T@BBFs # 初始假设的应力函数：φ0
d4φ = gr.nabla_f(φ0, X, dfn=4, smplfy=2)[0] # 检查 ∇^4 φ = 0 是否成立。
display(Math(f"\text{{∇^4 φ = 0 吗？}} {latex(d4φ==0)}"))

φ0 = φ0[0] # 获取函数
#display(Math(f"\text{{初始 φ}}={latex(φ0)}")) # 内容过长

未知常数的总数 = 19

∇^4φ = 0 吗？ True

## 2.9.3 一般应力解

利用式(2.73)和式(2.22)给出的应力函数，可以通过以下代码计算应力的一般表达式：

```
σxx, σxy, σyy = symbols('σ_xx, σ_xy, σ_yy')
σxx = φ0.diff(y,2) - pg*x
σyy = φ0.diff(x,2) - pg*x
σxy = -(φ0.diff(x,1)).diff(y,1)

σ0 = Matrix([σxx, σyy, σxy]) # 包含常数 a_i 的初始应力
#display(Math(f"\text{{ 应力向量}}={latex(σ0)}")) # 内容过长
```

请注意，我们包含了来自重力体力的应力，该应力是常数且与应力函数无关，并且已在第2.3节中获得。

接下来，我们将仅使用可用的力学行为条件来确定这些常数。这将针对不同类型的条件逐步进行，包括每个边界面上的应力条件、平衡条件以及确保应力函数满足双调和条件。

### 步骤-1：顶边 $\sigma_{xx}$ 的应力边界条件

对于我们的悬臂坝，顶边（$x = 0$）没有法向应力 $\sigma_{xx}$：

$$\sigma_{xx}\big|_{x=0} \quad \text{对于所有 } y \qquad (2.74)$$

让我们计算沿 $x = 0$ 的 $\sigma_{xx}$：

```
# $\sigma_{xx}$ 的应力边界条件：
σ_xx_x0 = σ0[0].subs(x,0).expand()
display(Math(f" \text{{ 在 $x=0$ 处，  $\;\sigma_{xx}$}}=\n{latex(σ_xx_x0)}"))  # x=0 处的 $\sigma_{xx}$
```

在 $x = 0$ 处，$\sigma_{xx} = -12a_{10}y^2 - 4a_{11}y^3 - 4a_{13}y^3 + 6a_{16}y^4 + 60a_{18}y^4 + 2a_2 + 6a_6y - 4a_8y^2$

由于 $\sigma_{xx}\big|_{x=0}$ 的表达式是 $y$ 的多项式函数，我们特意根据 $y$ 的单项式阶数对其进行分组：

```
# 收集表达式中单项式的系数：
y_monomials = [y**4, y**3, y**2, y]  # 单项式
coef_y = [σ_xx_x0.coeff(m) for m in y_monomials]  # 获取系数。
coef_y.append(σ_xx_x0.coeff(y,0))

display(Math(f" \text{{ $c_{y4}$}}={latex(coef_y[0])}; \n            \text{{ $c_{y3}$}}={latex(coef_y[1])}; \n            \text{{ $c_{y2}$}}={latex(coef_y[2])}"))
display(Math(f" \text{{ $c_{y1}$}}={latex(coef_y[3])}; \n            \text{{ $c_{y0}$}}={latex(coef_y[4])}"))
```

$c_{y4} = 6a_{16} + 60a_{18}; c_{y3} = -4a_{11} - 4a_{13}; c_{y2} = -12a_{10} - 4a_8$

$c_{y1} = 6a_6; c_{y0} = 2a_2$

为了满足式(2.74)，所有这些 $y$ 的单项式的系数必须为零。这给出了五个用于确定常数的条件。代码片段如下：

```
# coef_y 现在是一个条件列表，可用于求解 ai：
print(f" 条件数量 = {len(coef_y)}")
dic_ai = sp.solve(coef_y, ai)      # 求解部分未知常数
                                    # dic_ai：一个保存当前 ai 的字典
n_ai = n_ai - len(coef_y)           # 更新未知数数量
print(f" 当前未知数数量 = {n_ai}")

σ_ai = σ0.subs(dic_ai)             # 用当前的 ai 更新应力
#display(Math(f" \text{{ 更新后的应力}}={latex(σ_ai)}")) # 内容过长

ϕ_ai = ϕ0.subs(dic_ai).simplify()  # 用当前的 ai 更新 ϕ
#display(Math(f" \text{{ 更新后的 ϕ}}={latex(ϕ_ai)}"))       # 内容过长

# 检查 ϕ_ai 是否满足 ∇^4 ϕ = 0：
d4ϕ_ai = gr.nabla_f(ϕ_ai, X, dfn=4, smplfy=2).simplify()
display(Math(f" \text{{ $ ^4ϕ$ = 0?}}={latex(d4ϕ_ai == 0)}"))
```

条件数量 = 5
当前未知数数量 = 14

∇^4 ϕ = 0? = True

我们特意注释掉了显示新更新应力和应力函数的代码行，因为它们太长了。读者可以取消注释这些代码行来查看它们。请注意，跟踪 ϕ 的双调和条件是一个好习惯，因为在确定常数的过程中，项经常被改变，可能导致违反此条件。如果发生这种情况，我们将予以强调。

这些应力仍然有14个未知常数需要确定。我们使用其他条件进入下一步。

### 步骤-2：左右边缘的应力边界条件

我们现在使用坝体左右边缘（或表面）的应力边界条件，其表达式为：

$$\sigma_{yy}\big|_{y=h/2} = -px; \quad \sigma_{xy}\big|_{y=h/2} = 0 \quad \text{在左边缘}$$
$$\sigma_{yy}\big|_{y=-h/2} = 0; \quad \sigma_{xy}\big|_{y=-h/2} = 0 \quad \text{在右边缘}$$
(2.75)

这给出了另外四个条件，可用于进一步减少常数。

## 2.9.4 求解未知数的 Python 代码

由于该过程与步骤-1相同，我们可以编写一个 Python 函数来完成此操作，然后用于后续步骤。此函数的代码片段不言自明：

```
def unknownFinder(conditions, ai, dic_ai, ϕ0, σ0, prnt=True):
    '''为给定的条件列表 `conditions` 查找未知数；
       更新未知数 `dic_ai`（字典）；计算当前应力 `σ_ai`（sympy 矩阵）；
       以及应力函数 `ϕ_ai`（sympy 函数）
       返回：ϕ_ai, σ_ai, d4ϕ_ai, dic_ai
    '''
    sln_ai = sp.solve(conditions, ai)
    if len(sln_ai) == 0: print('警告：未找到解！')

    dic_ai.update(sln_ai)          # 更新常数字典
    dic_ai={k:v.subs(dic_ai).simplify() for k,v in list(dic_ai.items())}
    σ_ai = sp.simplify(σ0.subs(dic_ai))    # 用 ai 更新应力
    ϕ_ai = ϕ0.subs(dic_ai).simplify()           # 用 ai 更新 ϕ

    if prnt:                       # 如果需要，打印以下内容
        display(Math(f"\text{{$a_i$ 的解}}={latex(dic_ai)}"))
        display(Math(f"\text{{当前 $\sigma$}}={latex(σ_ai)}"))
        display(Math(f"\text{{当前 $\phi$}}={latex(ϕ_ai)}"))

    # 检查 ϕ_ai 是否满足 ∇^4 ϕ = 0：
    d4ϕ_ai = gr.nabla_f(ϕ_ai, X, dfn=4, smplfy=2).simplify()
    display(Math(f" \text{{ $\nabla^4\phi$ = 0?}}={latex(d4ϕ_ai == 0)}"))
    display(Math(f" \text{{ $\nabla^4\phi$}}={latex(d4ϕ_ai)}"))
    return ϕ_ai, σ_ai, d4ϕ_ai, dic_ai
```

我们现在可以创建任何条件集并运行此 Python 函数 unknownFinder()。这会自动更新所有未知常数、应力和应力函数。此外，我们编写了以下 Python 函数 getExprs()，用于在给定方程组中形成阶数小于或等于某个值的单项式系数的表达式。这可以产生大量表达式，其中许多可能为零。零表达式移除也在 getExprs() 中执行。

```
def getExprs(eqns, x, order):
    '''获取给定一维 sympy 方程列表 `eqns` 的表达式。
    返回：exprs - 所有阶数 x 的系数表达式。
    '''
    exprs = []
    for eqn in eqns:
        for i in range(order+1):
            exprs.append(eqn.expand().coeff(x,i))

    exprs = gr.remove_zero_exprs(exprs)
    return exprs
```

```
# 左右边缘的应力边界条件：
bc1 = σ_ai[1].subs(y, h/2) + p*x
bc2 = σ_ai[1].subs(y,-h/2)
bc3 = σ_ai[2].subs(y, h/2)
bc4 = σ_ai[2].subs(y,-h/2)

eqns = [bc1, bc2, bc3, bc4]                    # 将其放入列表
SBC_exprs = getExprs(eqns, x, order)            # 获取最高至指定阶数的表达式

ϕ_ai, σ_ai, d4ϕ_ai, dic_ai = unknownFinder(SBC_exprs, ai, dic_ai, ϕ0, σ0, prnt=False)

display(Math(f" \text{{$\phi$}}=\small {latex(ϕ_ai)}"))
display(Math(f" \text{{当前 $\sigma$}}={latex(σ_ai)}"))
```

表达式总数 = 28
非零表达式数量 = 20

$\nabla^4 \phi = 0? = True$
$\nabla^4 \phi = 0$

$$\phi = \frac{x(h^3 \cdot (240a_7y^3 - 15hy(12a_7h - p) + x^2(-20p + 40\rho g)) - 60h^2px^2y + 16py^3 \cdot (5x^2 - 3y^2))}{240h^3}$$

$$\text{当前 } \sigma = \left[ \begin{array}{c} = \frac{x \left(h^3 \cdot (6a_7y - \rho g) + 2py \left(x^2 - 2y^2\right)\right)}{h^3} \ \frac{px \left(-h^3 - 3h^2y + 4y^3\right)}{2h^3} \ \frac{h^3 \left(-48a_7y^2 + h(12a_7h - p)\right) + 12h^2px^2 - 16py^2 \cdot (3x^2 - y^2)}{16h^3} \end{array} \right]$$

## 步骤三：恢复双调和条件（如需要）

然而，当施加这组条件时，应力函数可能无法满足双调和方程。如果发生这种情况，我们需要再次强化双调和方程。在本例中，双调和条件已满足，无需采取任何措施。

## 步骤四：施加积分平衡条件（FBCs）

这些应力仍包含一个常数 $a_7$。这次，我们将使用（积分）平衡条件，或称FBCs。考虑在任意 $x$ 位置截断的坝体上部的自由体图，如图2.11所示。自由体底部截面的表面具有分布法向应力 $\sigma_{xx}$，它对 $x$ 方向的力和绕 $z$ 轴的力矩有贡献。分布剪应力 $\sigma_{xy}$ 对 $y$ 方向的力有贡献。

平衡要求所有 $x$ 方向的力为零，所有 $y$ 方向的力为零，以及所有绕点 $(x, 0)$ 的 $z$ 轴的力矩为零：

$$\sum F_x = 0 : \quad \int_{-h/2}^{h/2} \sigma_{xx} dy + hx\rho g = 0$$
$$\sum F_y = 0 : \quad \int_{-h/2}^{h/2} \sigma_{xy} dy - \frac{px^2}{2} = 0 \qquad (2.76)$$
$$\sum M_z = 0 : \quad \int_{-h/2}^{h/2} \sigma_{xy} y dy - \frac{px^3}{6} = 0$$

这为我们提供了另一组三个条件，可用于确定剩余的常数。我们将再次使用 `unknownFinder()` 来求解：

```python
# The set of equilibrium conditions:
bcFx = sp.integrate(σ_ai[0], (y, -h/2, h/2)) + h*x*ρg
bcFy = sp.integrate(σ_ai[2], (y, -h/2, h/2)) - p*x**2/2
bcMz = sp.integrate(σ_ai[0]*y, (y, -h/2, h/2)) - p*x**3/6
eqns = [bcFx, bcFy, bcMz] # put to a list
FBC_exprs = getExprs(eqns, x, 4)

ϕ_ai, σ_ai, d4ϕ_ai, dic_ai = \
    unknownFinder(FBC_exprs, ai, dic_ai, ϕ0, σ0, prnt=False)
display(Math(f" \text{{ Final ϕ}}:{latex(ϕ_ai)}"))
display(Math(f" \text{{Final σ}}={latex(σ_ai.expand())}"))
```

总表达式数量 = 15
非零表达式数量 = 2

$\nabla^4 \phi = 0? = \text{True}$

$\nabla^4 \phi = 0$

最终 $\phi$：

$$\frac{x(h^3(-3hpy + 20x^2(-p + 2\rho g)) + 12h^2py(-5x^2 + 2y^2) + 16py^3 \cdot (5x^2 - 3y^2))}{240h^3}$$

最终 $\sigma = \begin{bmatrix} -x\rho g + \frac{3pxy}{5h} + \frac{2px^3y}{h^3} - \frac{4pxy^3}{h^3} \\ -\frac{px}{2} - \frac{3pxy}{2h} + \frac{2pxy^3}{h^3} \\ \frac{hp}{80} + \frac{3px^2}{4h} - \frac{3py}{10h} - \frac{3px^2y^2}{h^3} + \frac{py^4}{h^3} \end{bmatrix}$

最终，我们获得了应力函数和所有相应的应力，且不含任何未知常数。所有相关的非零常数 $a_i$ 现在都已确定。非零值如下所示：

```python
dic_ai = {k: v.subs(dic_ai).simplify() for k, v in list(dic_ai.items())}
dic_a = {key:value for key, value in list(dic_ai.items()) if value != 0}

display(Math(f"\text{{Final nonzero constants}}:{latex(dic_a)}"))
```

最终非零常数：
$$\left\{ a_0 : -\frac{hp}{80}, \ a_{15} : \frac{p}{3h^3}, \ a_3 : -\frac{p}{12} + \frac{\rho g}{6}, \ a_7 : \frac{p}{10h}, \ a_9 : -\frac{p}{4h} \right\}$$

## 2.9.5 最终应力解

最终应力解已找到，并重新整理如下：
$$\begin{bmatrix} \sigma_{xx} \\ \sigma_{yy} \\ \sigma_{xy} \end{bmatrix} = \begin{bmatrix} -\rho g x + \frac{2px^3y}{h^3} + \frac{2p}{h^3} \left( \frac{3h^2xy}{10} - 2xy^3 \right) \\ px \left( -\frac{3y}{2h} + \frac{2y^3}{h^3} \right) - \frac{px}{2} \\ \frac{3p}{10h} \left( \frac{h^2}{4} - y^2 \right) + \frac{3px^2}{h^3} \left( \frac{h^2}{4} - y^2 \right) - \frac{p}{h^3} \left( \frac{h^4}{16} - y^4 \right) \end{bmatrix} \quad (2.77)$$

其中 $\rho$ 是坝体材料的密度，$g$ 是重力加速度，$q$ 是流体的单位体积重量。这是文献[11]中给出的表达式。现在，我们理解了如何使用我们的通用方法推导它。

可以很容易地验证，除了坝顶的剪应力外，所有SBCs都得到满足。该处的非零剪应力未完全满足，其表达式为
$$\sigma_{xy}|_{x=0} = \frac{3p}{10h} \left( \frac{h^2}{4} - y^2 \right) - \frac{p}{h^3} \left( \frac{h^4}{16} - y^4 \right) \quad (2.78)$$

容易确认：
$$\int_{-h/2}^{h/2} \sigma_{xy}|_{x=0} dy = 0 \quad (2.79)$$

此外，与其他应力相比，该剪应力的值相当小，尤其是在 $h$ 较小时。然而，在实际设计中应用这些公式时需要谨慎。

请注意，如果矩形左边缘的压力是常数 $p$，我们可以在顶表面施加自由剪应力条件：$\sigma_{xy}|_{x=0} = 0$。在这种情况下，为了找到解析闭合解，$\sigma_{xx}|_{x=0}$ 应保持未确定。顶表面的法向力总和将为零：$\int_{-h/2}^{h/2} \sigma_{xx}|_{x=0} dy = 0$。此外，当 $h$ 较小时，其值也会很小。鼓励读者进一步探索这一点。

根据作者的经验，这些应力和位移（将在本节推导）的公式对于基准测试数值方法非常有价值，因为它们代表精确解。对于此类基准测试目的，我们可以将坝顶的非零剪应力视为外部施加的分布牵引力。在坝底，我们可以使用下面将推导的公式施加DBC。通过这种设置，可以客观地将数值解与精确解进行评估。

现在，让我们将应力函数和应力都重新定义为已知函数，以便我们可以继续研究，而无需重新运行所有先前的代码单元。

```python
# Re-define stress function explicitly for future use:

ϕ_ai_ = x*(h**3*(-3*h*p*y + 20*x**2*(-p + 2*ρg)) + 12*h**2*p*y*\
        (-5*x**2 + 2*y**2) + 16*p*y**3*(5*x**2 - 3*y**2))/(240*h**3)

# Check whether ϕ_ai satisfies ∇^4 ϕ = 0:
d4ϕ_ai = gr.nabla_f(ϕ_ai_, X, dfn=4, smplfy=2).simplify()
display(Math(f" \text{{ $∇^4ϕ$ = 0?}}={latex(d4ϕ_ai==0)}"))
```

∇^4ϕ = 0? = True

```python
# Re-define symbolic variables involved in this problem:
E, G, I, h, l, nu, ρg = sp.symbols('E,G,I,h,l,nu,ρg', positive=True)
x, y, p = symbols('x, y, p', real=True)
X = sp.Matrix([x, y])

# Re-define the final stresses as known functions:
σxx = x*(-5*h**3*ρg + 3*h**2*p*y + 10*p*y*(x**2 - 2*y**2))/(5*h**3)
σyy = p*x*(-h**3 - 3*h**2*y + 4*y**3)/(2*h**3)
σxy = p*(h**4+h**2*(60*x**2-24*y**2)+y**2*(-240*x**2+80*y**2))/(80*h**3)
σ = Matrix([σxx, σyy, σxy])
```

我们可以使用以下代码来验证获得的应力是否满足应力平衡和相容方程：

```python
# Check stress equilibrium equation (self-weight body force):
print(f"div σ_x+ρg = 0? {(diff(σxx,x)+diff(σxy,y)).simplify()+ρg==0}")
print(f"div σ_y = 0?  {(diff(σxy,x) + diff(σyy,y)).simplify()==0}")

# Check compatibility equation:
compat = diff(diff(σxx,x),x)+diff(diff(σyy,y),y)+2*diff(diff(σxy,x),y)
print(f"Compatable? {compat.simplify()==0}")
```

div σ_x+ρg = 0? True
div σ_y = 0? True
Compatible? True

我们还可以验证所有这些边界条件和自由体图的平衡条件：

```python
# Stresses on the Left and right edges:
print(f"SBCs, left:{σ[1].subs(y,h/2),σ[1].subs(y,-h/2)}, right:",\
      f"{σ[2].subs(y, h/2).simplify(), σ[2].subs(y,-h/2).simplify()}")

σxy_x0 = σ[2].subs(x, 0).simplify().collect(y)      # on the top surface
display(Math(f" \text{{At $x=0$, $σ_{{xy}}$ distribution}}=\
            {{latex(σxy_x0)}}"))

print(f"The integrals of the shear stress on the top surface: "
      f"{sp.integrate(σxy_x0,  (y, -h/2, h/2)).simplify()}, "
      f"{sp.integrate(σxy_x0*y, (y, -h/2, h/2)).simplify()}")

print(f"FBCs:")
print([sp.integrate(σ[0],   (y, -h/2, h/2)),\
       sp.integrate(σ[2],   (y, -h/2, h/2)),\
       sp.integrate(σ[0]*y, (y, -h/2, h/2))])
# should be: -h*x*ρg # p*x**2/2 #p*x**3/6
```

SBCs, left:(-p*x, 0), right: (0, 0)

在 $x = 0$ 处，$σ_{xy}$ 分布 $= \frac{p \left(h^4 - 24h^2y^2 + 80y^4\right)}{80h^3}$

顶表面剪应力的积分：0, 0
FBCs:
[-h*x*ρg, p*x**2/2, p*x**3/6]

我们观察到，除了坝顶表面的剪应力外，所有条件都得到满足。虽然该处的剪应力非零，但其积分和一阶矩均为零。

我们现在准备确定应变解。

## 2.9.6 最终应变解

使用应力解，我们可以通过应用平面应变问题的本构方程（如公式(2.6)所示）来计算应变解：

## 2.9.7 一般位移解

在获得应变解并利用式 (2.7) 中的应变-位移关系后，可以通过积分推导出位移。如前所述，这个过程会产生未知函数。式 (2.7) 中的前两个方程给出了包含这些未知函数的位移：

```python
# Derive formulas for displacements via integration:

f = sp.Function('f')(y) # unknown function of y
u_with_f = (sp.integrate(ε[0],(x)) + f).expand().doit()
#display(Math(f"\text{{$u$ with $f(y)$}}={latex(u_with_f)}")) # Lengthy

g = sp.Function('g')(x) # unknown function of x
v_with_g = (sp.integrate(ε[1],(y)) + g).expand().doit()
#display(Math(f"\text{{$v$ with $g(x)$}}={latex(v_with_g)}")) # Lengthy
```

## 2.9.8 最终位移解

### 2.9.8.1 确定未知函数

接下来，我们将位移函数 $u$ 和 $v$ 代入由式 (2.7) 第三个方程给出的应变相容条件。得到的表达式相当冗长，因此我们使用以下代码片段对其进行简化：

```python
expr3 = (diff(u_with_f, y)+diff(v_with_g, x) - ε[2]).expand()
expr_ = expr3.collect(x).collect(y)          # factor out the monomials
#display(Math(f"\text{{Final compatibility Eq.}}={latex(expr_)}"))

cx4, cx2, cy4, cy2, cy=symbols('c_x4,c_x2,c_y4,c_y2,c_y') # new coeffs.
c = [cx4, cx2, cy4, cy2, cy]
monomials = [x**4, x**2, y**4, y**2, y]  # monomials in the expression
coeff_c=[expr3.collect(m).coeff(m) for m in monomials]#get coefficients

dic_0_3 =dict(list(zip(c[:3], coeff_c[:3])))   # dictionarys for coeffs.
dic_3_  =dict(list(zip(c[3:], coeff_c[3:])))
display(Math(f"\small{{latex(dic_0_3)}}"))
display(Math(f"\small{{latex(dic_3_ )}}"))

exprS = expr_.subs(list(zip(coeff_c,c)))        # Simplified expression
display(Math(f"\text{{Compatibility Eq.}}=\small {latex(exprS)}"))
```

$$\left\{ c_{x2} : \frac{9\nu^2 p}{20Eh} - \frac{3\nu p}{4Eh} - \frac{6p}{5Eh}, \quad c_{x4} : -\frac{\nu^2 p}{2Eh^3} + \frac{p}{2Eh^3}, \right.$$
$$\left. c_{y4} : \frac{\nu^2 p}{2Eh^3} - \frac{\nu p}{Eh^3} - \frac{3p}{2Eh^3} \right\}$$
$$\left\{ c_y : \frac{\nu^2 p}{2E} + \frac{\nu^2 \rho g}{E} + \frac{\nu \rho g}{E} - \frac{p}{2E}, \quad c_{y2} : \frac{9\nu^2 p}{20Eh} + \frac{3\nu p}{10Eh} - \frac{3p}{20Eh} \right\}$$

相容方程 $= c_{x2}x^2 + c_{x4}x^4 + c_y y + c_{y2}y^2 + c_{y4}y^4 + \frac{d}{dy}f(y) + \frac{d}{dx}g(x) - \frac{h\nu p}{40E} - \frac{hp}{40E}$

我们得到了一个显著简化的表达式。这个应变相容表达式必须等于零。遵循与悬臂矩形问题相同的步骤，我们将此表达式分离为两个子表达式：一个是 $x$ 的函数，另一个是 $y$ 的函数。可以使用 `args` 属性来识别这些项：

```python
exprS.args
```

$(c_{x2}x^2, c_{x4}x^4, c_yy, c_{y2}y^2, c_{y4}y^4, -\frac{hp}{40E}, -\frac{hvp}{40E}, \frac{d}{dy}f(y), \frac{d}{dx}g(x))$

此表达式被分为两部分：一部分是仅关于 $x$ 的函数，记为 $G(x)$；另一部分是仅关于 $y$ 的函数，记为 $F(y)$。每个函数都是一个一维微分方程，可以通过积分求解。这个过程引入了新的积分常数：

```python
cF, cG, c0, c1 =symbols('cF, cG, c0, c1')  # variable for new constants

# The expression is grouped into two parts: G(x) is only function of x:
G = sp.integrate(cF-exprS.args[0]-exprS.args[1],(x)) + c0
G = G.expand().doit()
display(Math(f" \text{{ Function of $x$ only $G(x)$}}={latex(G)}"))

# F(y) is only function of y:
F = sp.integrate(cG-exprS.args[2]-exprS.args[3]-exprS.args[4],(y)) + c1
F = F.expand().doit()
display(Math(f" \text{{ Function of $y$ only $F(y)$}}={latex(F)}"))

# The expression for these two constants:
K = exprS.args[5]+exprS.args[6]
display(Math(f" \text{{ Constants $K$}}={latex(K)}"))
```

仅关于 $x$ 的函数 $G(x) = c_0 + c_Fx - \frac{c_{x2}x^3}{3} - \frac{c_{x4}x^5}{5}$

仅关于 $y$ 的函数 $F(y) = c_1 + c_Gy - \frac{c_yy^2}{2} - \frac{c_{y2}y^3}{3} - \frac{c_{y4}y^5}{5}$

常数 $K = -\frac{hvp}{40E} - \frac{hp}{40E}$

利用 $G(x)$ 和 $F(y)$，我们构建位移的一般公式：

```python
# Compute the general formulas for displacements with new constants:
u_general_cs = (sp.integrate(ε[0],(x)) + F).expand().simplify()
#display(u_general_cs)                          # Lengthy

v_general_cs = (sp.integrate(ε[1],(y)) + G).expand().simplify()
#display(v_general_cs)                          # Lengthy
```

### 2.9.8.2 确定常数

我们现在得到了位移 $u$ 和 $v$ 的通解，其中包含积分常数 $c_0$ 和 $c_1$，以及常数 $c_F$ 和 $c_G$。总共有四个未知常数，类似于悬臂问题。为了确定这些常数，我们应用位移边界条件。

假设在点 $(x = l, y = 0)$ 处，如图 2.10 所示，我们设定

$$u = 0; \quad v = 0; \quad \frac{\partial v}{\partial x} = 0 \qquad (2.80)$$

这提供了三个位移边界条件。结合之前得到的方程 $K = -\frac{h\nu q}{40E} - \frac{hq}{40E}$，我们现在有足够数量的方程来确定这四个常数。我们可以编写以下代码片段来求解它们：

```python
cs=sp.solve([u_general_cs.subs({x:l,y:0}),v_general_cs.subs({x:l,y:0}),
             diff(v_general_cs,x).subs({x:l,y:0}),cF+cG+K], [c0,c1,cF,cG])

cs = sp.nsimplify(cs,tolerance=1e-10,rational=True)
display(Math(f" \text{{ Constants $c_0$}}={latex(cs[c0])}"))
display(Math(f" \text{{ Constants $c_1$}}={latex(cs[c1])}"))
display(Math(f" \text{{ Constants $c_F$}}={latex(cs[cF])}"))
display(Math(f" \text{{ Constants $c_G$}}={latex(cs[cG])}"))
```

$$\text{常数 } c_0 = -\frac{2c_{x2}l^3}{3} - \frac{4c_{x4}l^5}{5}$$

$$\text{常数 } c_1 = \frac{-l^2\nu^2p - 2l^2\nu^2\rho g - l^2\nu p + 2l^2\rho g}{4E}$$

$$\text{常数 } c_F = c_{x2}l^2 + c_{x4}l^4$$

$$\text{常数 } c_G = \frac{-40Ec_{x2}l^2 - 40Ec_{x4}l^4 + h\nu p + hp}{40E}$$

### 2.9.8.3 表达式简化

最后，我们将常数代回位移的一般表达式，以获得最终解。相应的代码片段如下：

```python
u_general = u_general_cs.subs(cs).expand() #General expression for u & v
v_general = v_general_cs.subs(cs).expand()
#display(Math(f" \text{{ $u$}}={latex(u_general)}"))           # lengthy
#display(Math(f" \text{{ $v$}}={latex(v_general)}"))           # lengthy
```

这些位移表达式冗长且难以分析。因此，我们用单项式和系数来重写它们，其中系数代表问题的参数。相应的代码片段如下：

```python
def get_coeffs(monomials, expression, prnt=True):
    '''Collect the coefficients of each of the `monomials` in descending
       order in the given `expression`. All in sympy expressions.
       return: coeff - the list of coefficients.
    '''
    coeff = []
    expr = expression
    for i, m in enumerate(monomials):
        coeff.append(expr.collect(m).coeff(m))        #get coefficients
        expr = (expr - coeff[i]*m).simplify().expand()
    coeff.append(expr)                                # The collected coefficients

    if prnt:
        for i in range(len(coeff)):
            display(Math(f" \text{{$c$}}{i}={latex(coeff[i])}"))
    return coeff                                      # the list of coefficients
```

```python
# monomial bases in the expression of displacement u:
ax2y3, ax2y, ax4y, ax2, ay5, ay3, ay2, ay, a0 = symbols(\
    'a_{x2y3}, a_{x2y}, a_{x4y}, a_{x2}, a_{y5}, a_{y3}, a_{y2}, a_y, a_0')
a = [ax2y3, ax2y, ax4y, ax2, ay5, ay3, ay2, ay, a0]  # coefficient list

monomial_u = [x**2*y**3, x**4*y, x**2*y, x**2, y**5, y**3, y**2, y]
coeff_u = get_coeffs(monomial_u, u_general, prnt=False)

dic_u0_3 =dict(list(zip(a[:3 ], coeff_u[:3]))) # dictionarys for coeffs.
dic_u3_7 =dict(list(zip(a[3:7], coeff_u[3:7])))
dic_u7_  =dict(list(zip(a[7: ], coeff_u[7: ])))
display(Math(f" {latex(dic_u0_3)}"))
display(Math(f" {latex(dic_u3_7)}"))
display(Math(f" {latex(dic_u7_ )}"))

# Re-construct the displacement u using these coefficients:
u_g = 0
for i, m in enumerate(monomial_u):
    u_g += a[i]*m                                     # coefficient times the monomial basis
u_g += a[-1]                                          # add in the constant term, d0
display(Math(f" \text{{$Simplified $u$}}={latex(u_g)}"))

# To check: re-construct the displacement u using these coefficients:
u_g = 0
for i, m in enumerate(monomial_u):
    u_g += (coeff_u[i])*m                             # coefficient times the monomial basis
u_g += coeff_u[-1]                                    # add in the constant term, d0
#display(Math(f" \text{{$Simplified $u$}}={latex(u_g)}"))

u_final = u_g.subs(list(zip(a, coeff_u))).expand()    # re-construct
print(f" Simplified formula correct? {(u_final-u_general.subs(cs))==0}")
```

## 2.9.8.4 最终表达式

上一个代码单元中产生的位移最终解，重新整理如下：

$$u = a_0 + a_{x2}x^2 + a_{x2y}x^4y + a_{x2y3}x^2y^3$$
$$\quad + a_{x4y}x^2y + a_{yy}y + a_{y2}y^2 + a_{y3}y^3 + a_{y5}y^5$$
$$v = b_0 + b_x x + b_{x3}x^3 + b_{x3y2}x^3y^2 + b_{x5}x^5$$
$$\quad + b_{xy}xy + b_{xy2}xy^2 + b_{xy4}xy^4 \qquad (2.81)$$

位移是五阶多项式。所有这些系数均在前面代码生成的字典中给出，以大坝问题的给定参数表示。

这些是大坝在水压和重力荷载作用下位移的精确解。尽管表达式冗长，但由于之前所做的简化，它们仍然是可处理的。据作者所知，这是首次获得该问题位移的显式封闭形式解。

现在让我们检查位移解是否满足应变-位移关系：

```
expr1 = (ε[0]-diff(u_final,x)).subs(list(zip(a, coeff_u))).simplify()
print(f'Is εxx=∂u/∂x? {expr1==0}')  # check
expr2 = (ε[1]-diff(v_final,y)).subs(list(zip(b, coeff_v))).simplify()
print(f'Is εyy=∂v/∂y? {expr2==0}')  # check
expr3 = (ε[2]-(diff(u_final,y)+diff(v_final,x)))\
        .subs(list(zip(c,coeff_c))).subs(list(zip(a, coeff_u)))\
        .subs(list(zip(b, coeff_v))).simplify()
print(f'γ_xy=∂u/∂y+∂v/∂x? {expr3==0}')  # check
```

Is εxx=∂u/∂x? True
Is εyy=∂v/∂y? True
γ_xy=∂u/∂y+∂v/∂x? True

## 2.9.9 特殊位置的解

现在让我们计算特定位置的解。沿着通过大坝中心的垂直线 $y = 0$，水平 $y$ 方向的位移变为

```
u_y0 = nsimplify(u_final.subs({y:0})).simplify().factor()
display(Math(f" \\text{{ $u(x,0)$ along the vertical mid line}}=\n{latex(u_y0)}"))
```

$u(x,0)$ 沿垂直中线
$$= \frac{(-l + x)(l + x)(\nu + 1)(\nu p + 2\nu \rho g - 2\rho g)}{4E}$$

如观察到的，$u(x,0)$ 的分布是简单的抛物线。另一方面，位移 $v(x,0)$ 更为复杂。为了简化表达式，我们通过代入将泊松比设为 $\frac{1}{3}$。这需要对所有相关参数和系数进行，因此我们使用字典来完成。代码片段如下：

```
# Set Poisson's ratio to 1/3 to simplify the expressions:

dict_v = {nu:1/3}
v_y0 = nsimplify(v_final.subs({y:0}).subs(list(zip(c,coeff_c)))\
                                        .subs(dict_v))
display(Math(f" \\text{{ $v(x,0)$ along vertical mid line}}=\n{latex(v_y0)}"))
```

$v(x,0)$ 沿垂直中线 $= \frac{14l^3p}{15Eh} - \frac{7l^2px}{5Eh} + \frac{7px^3}{15Eh} - \frac{16l^5p}{45Eh^3} + \frac{4l^4px}{9Eh^3} - \frac{4px^5}{45Eh^3}$

如观察到的，沿垂直中线的位移 $v(x,0)$ 是 $x$ 的五阶多项式。

在 $x = 0$ 和 $y = 0$ 处，即大坝顶部的中点，$y$ 方向的位移变为

```
dict_ = {x:0,y:0, nu:1/3}
u_tip = nsimplify(u_final.subs(dict_)).simplify()
display(Math(f" \\text{{ Tip displacement, $u(0,0)$}}={latex(u_tip)}"))

v_tip = nsimplify(v_final.subs(list(zip(c,coeff_c))).subs(dict_))\
                                                    .simplify()
display(Math(f" \\text{{ Tip displacement, $v(0,0)$}}={latex(v_tip)}"))
```

尖端位移，$u(0,0) = \frac{l^2 (-p + 4\rho g)}{9E}$

尖端位移，$v(0,0) = \frac{2l^3 p \left(21h^2 - 8l^2\right)}{45Eh^3}$

## 2.9.10 解的等高线图

为了更好地理解整个大坝域上的解，我们生成等高线图来可视化位移场。这些图将清晰地概述整个结构中位移的行为。

```
# Create mesh grid for plots:
l_val = 2; h_val = 1
x_mesh, y_mesh = np.mgrid[0.:l_val:500j, -h_val/2:h_val/2:250j]

# Set the parameters to specific values:
dic = {p:1, E:1, nu: 1/3, l:l_val, h:h_val, pg:2}

vi = sp.nsimplify(v_final.subs(list(zip(c,coeff_c))).subs(dict_v)\
                                                    .subs(dic), tolerance=1e-10,rational=True)
display(Math(f" \\text{{$v(x,y)$ to be plotted}}={latex(vi)}"))

plt.figure()
plt.ioff()
#plt.ion()                          # uncomment this to display the plots
gr.field_plot(vi, X, x_mesh, y_mesh, title='Displacement $v$')
plt.xlabel(r"$x$")
plt.ylabel(r"$y$")
plt.savefig('imagesSM/Dam_v.png',dpi=500,bbox_inches='tight')
#plt.show()                         # uncomment this to display the plots
```

![](img/1efa499e54f125ba967a3ee5769e0525_108_0.png)

图 2.12. 大坝中 $y$ 方向位移 $v$ 的等高线图。

$v(x, y)$ 待绘图 $= -\frac{4x^5}{45} - \frac{4x^3y^2}{9} + \frac{7x^3}{15} + \frac{8xy^4}{9} - \frac{4xy^2}{5} + \frac{4xy}{9} + \frac{68x}{45} - \frac{176}{45}$

域内最小值：-3.91111
域内最大值：0.0384129

大坝中 $y$ 方向位移 $v$ 的等高线图绘制在图 2.12 中。分布是五阶多项式，$v$ 的最高值位于大坝的左上点（图逆时针旋转了 90°）。

读者可以通过简单修改代码来绘制 $x$ 方向位移 $u$ 的等高线图。以下代码将绘制大坝中正应力 $\sigma_{xx}$ 的等高线图：

```
sxxi = sp.nsimplify(sxx.subs(dic))
display(Math(f"\\text{{$\sigma_{xx}$(x,y)$ to be plotted}}={latex(sxxi)}"))

#plt.ioff()
plt.ion()
gr.field_plot(sxxi, X, x_mesh, y_mesh, title='Stress $\sigma_{xx}$')
plt.xlabel(r"$x$")
plt.ylabel(r"$y$")
plt.savefig('imagesSM/Dam_Sxx.png', dpi=500, bbox_inches='tight')
plt.show()
```

## 2.10 复习题

1.  求解第2.6节研究的悬臂矩形二维实体的应力和位移问题，假设其为平面应变问题。
2.  将通用方法应用于第2.7节研究的悬臂矩形二维实体问题，使用直至四阶的所有双调和基函数（BBFs）。
3.  求解第2.9节研究的悬臂矩形二维实体大坝问题的应力和位移，假设左边缘承受均匀压力 $p$。根据所有必要条件检查应力解。[提示：使用直至五阶的BBFs，并强制顶面的剪应力（而非正应力）为零。]
4.  考虑图2.7所示的薄矩形二维实体。其顶面承受抛物线分布的载荷 $p$：
    $$p(x) = q(l^2 - x^2) \quad (2.82)$$
    推导矩形内应力、应变和位移的公式。[提示：使用直至七阶的BBFs。]
5.  考虑图2.15所示的理想化楔形大坝。其左边缘承受水压力 $py$，坝体承受重力 $\rho g$。假设右侧倾斜面为自由面。由于大坝沿z轴非常长，此问题可视为平面应变问题。在点 (y = l, x = 0) 处，位移满足以下条件：
    $$u = 0; \quad v = 0; \quad \frac{\partial v}{\partial x} = 0 \qquad (2.83)$$
    使用应力函数推导大坝内应力、应变和位移的公式。[提示：楔体只有两个边界。外力是y的线性函数。应力很可能是线性函数。由于应力是通过应力函数的二阶导数获得的，应力函数的阶次很可能是三阶多项式。因此，我们可以使用三阶BBFs，并使用公式 (2.2) 来处理沿右侧斜面的边界条件。]

## 2.11 结语

本章详细讨论了求解二维固体力学问题的应力法。开发了Python代码，并求解了多个问题以获得应力解，然后是应变解，最后是位移解。我们以以下几点结束本章。

1.  基本求解策略是将二维问题转化为类一维问题，然后进行求解。
2.  应力函数用于将三个应力函数转化为一个单一函数。
3.  应力函数可以使用双调和基函数（BBFs）的线性组合来构造，这些基函数可以使用本章开发的Python函数 `create_nbf()` 生成。
4.  谨慎地初始选择BBFs有助于简化求解过程。这对于手动推导尤其有帮助。
5.  提出了一种通用方法，通过自动构造BBFs并使用条件集来确定未知常数，从而求解给定的二维固体力学问题。无需初始选择BBFs。
6.  应力分布的解适用于远离边界（在这些边界上，应力边界条件在详细分布方面未被完全满足）的区域。
7.  据作者所知，这是首次为矩形大坝问题中的位移找到显式封闭形式解。这些位移是五阶多项式。

下一章将介绍二维问题的位移法。

## 参考文献

[1] S. Timoshenko and J.N. Goodier, *Theory of Elasticity*, McGraw-Hill, New York, 1970. Available online http://books.google.com/books?id=yFISAAAAIAAJ&#38;dq=theory+of+elasticity&#38;ei=ICiKSsr3G4jwkQSbxMyPCg.
[2] Z.L. Xu, *Elasticity*, Vol. 1 & 2, People's Publisher, China, 1979.
[3] J.D. Achenbach, *Wave Propagation in Elastic Solids*, North-Holland, Amsterdam, 1984.
[4] Y.C. Fung, *Foundations of Solid Mechanics*, Prentice-Hall of India, New Delhi, 1968.
[5] A.P. Boresi, K. Chong and J.D. Lee, *Elasticity in Engineering Mechanics*, John Wiley & Sons, New York, 2010.
[6] A.P. Boresi, R.J. Schmidt and O.M. Sidebottom, *Advanced Mechanics of Materials*, John Wiley & Sons, New York, 1985.
[7] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
[8] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
[9] G.R. Liu, *Vector Calculus: Formulation, Applications, and Python Codes*, World Scientific, New Jersey, 2025.
[10] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
[11] S. Timoshenko and J.N. Goodier, *Theory of Elasticity*, McGraw-Hill, New York, 1970. Available online http://books.google.com/books?id=yFISAAAAIAAJ&#38;dq=theory+of+elasticity&#38;ei=ICiKSsr3G4jwkQSbxMyPCg.
[12] G.R. Liu, *Solid Mechanics with Python: Non-Cartesian Coordinates*, World Scientific, New Jersey, 2026.

# 第3章

# 二维实体的位移法

```python
# 将光标置于此单元格，然后按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')    # 更改为您系统中的目录

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者的模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载

from continuum_mechanics.solids import sym_grad
init_printing(use_unicode=True) # 用于类似Latex的高质量打印
np.set_printoptions(precision=4, suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在上一章中，我们详细讨论了在笛卡尔坐标系中求解二维固体力学问题的应力法，其中应力被视为主变量函数。本章讨论另一种方法：位移法。

**位移法**将位移视为主变量函数。它通常从使用某种基函数[1]近似位移开始，并为这些基函数配备可调整的常数。其主要优势在于，固体力学问题的所有其他变量，如应变和应力，都可以仅通过微分从假定的位移中获得，这对于近似中使用的所有基本基函数总是可以确定性地完成[2]。最困难的部分是为位移选择合适的基函数集。本章详细介绍了在笛卡尔坐标系中定义的问题的这一过程。问题域被限制在三个边界段内。呈楔形或矩形四段分布。我们的讨论将集中于使用单项式基函数来假设位移。这意味着待求的位移属于多项式空间。如果我们已知位移具有某些基函数，我们只需在参考文献[1]中添加这些基函数即可。

对于给定的固体力学问题，位移法中需要求解的方程包括：

-   位移边界条件（DBCs），即方程（2.3）和（2.4），它们对位移施加约束。
-   微分形式的平衡方程，即方程（2.1），它将体力与固体内部的应力联系起来。
-   应力边界条件（SBCs），即方程（2.2），它将边界上的牵引力与边界上的应力联系起来。
-   积分平衡方程，或称力边界条件（FBCs），它将边界上的力与固体内部的应力联系起来。
-   协调方程，即方程（2.8），用应变表示，或方程（2.18），用应力表示，它对应变或应力分量施加约束。

与应力法相比，位移法通常不需要考虑协调方程。这是因为当应变（从而应力）由位移得到时，协调性总是得到保证。

## 3.1 位移法的步骤

位移法的一般求解步骤如下：

1.  为每个位移分量 $u$ 和 $v$ 选择一组单项式作为基函数。这些组的阶数可以不同。单项式基的选择应基于问题设置和先验经验。
2.  利用已知条件，如对称条件，排除不必要的基函数。这有助于减轻后续推导的负担。
3.  通过基函数与这些单项式的未知常数的线性组合，为每个分量构造位移函数。
4.  利用给定的位移边界条件（DBCs）确定部分未知常数。
5.  利用应变-位移关系计算应变，这仅涉及微分运算。然后应变用这些常数表示。
6.  利用本构方程计算应力，这仅涉及代数运算，因此总是可行的。然后应力用剩余的未知常数表示。此步骤可以通过直接使用应力-位移关系与步骤5合并。
7.  利用应力边界条件（SBCs）和积分力边界条件（FBCs）确定剩余的未知常数，这些条件也可以应用于自由体图（FBD）截面。
8.  检查是否满足所有必要条件——平衡、应力和位移边界条件。如果不满足，则根据需要加强它们。

与应力法相比，位移法不需要进行不定积分，从而消除了对积分函数和积分常数的担忧。整个过程自然流畅，所有操作都易于管理。最困难的部分是选择合适的基单项式组。

以下章节将通过示例问题详细说明该过程。

## 3.2 悬臂矩形二维固体

首先考虑笛卡尔坐标系下的二维固体悬臂问题，如图3.1所示。

该问题的详细设置和笛卡尔坐标的使用在第2.7节中给出，其位移边界条件最初固定了原点处的位移及其部分斜率。

![](img/1efa499e54f125ba967a3ee5769e0525_117_0.png)

### 3.2.1 假定位移的一般表达式

位移分量 $u(x,y)$ 和 $v(x,y)$ 的一般表达式应是多项式基函数的线性组合。对于特殊类型的问题，如果需要，也可以使用或添加其他特殊基函数，如三角函数和调和基函数。唯一的要求是这些基函数必须是线性无关的，这对于防止求解过程崩溃至关重要。

首先，我们需要定义单项式基函数，生成符号常数，并构造这两个位移函数。在此过程中，我们还可以利用二维悬臂矩形梁问题的已知对称性质：

1.  位移函数 $u(x,y)$ 关于 $y$ 是反对称的。
2.  位移函数 $v(x,y)$ 关于 $y$ 是对称的。

这些条件用于过滤掉不必要的基函数。代码片段如下：

```python
# Define necessary symbolic variables:
x, y, z = sp.symbols("x, y, z ", real=True)
h, l, P, E, G, v, I = sp.symbols("h, l, P, E, G, v, I", positive=True)
σxx, σyy, σxy = sp.symbols("σ_xx, σ_yy, σ_xy")
εxx, εyy, εxy = sp.symbols("ε_xx, ε_yy, ε_xy")

order = 3  # use complete monomial upto `order`
# Generate the complete set of the basis functions (bfs):
bfs_list = [x**i*y**j for i in range(order + 1)
            for j in range(order + 1) if i+j <= order]
bfs = sp.Matrix(bfs_list)  # form sympy vector with these bases
display(Math(f"\\text{{Complete 2D monomials upto order }}{order}:"))
display(Math(f"\\text{{bfs_all}} = {latex(bfs_list)}"))

def is_even_in_y(poly):
    return poly.subs(y, -y) == poly
def is_odd_in_y(poly):
    return -poly.subs(y, -y) == poly

# Select basis functions (bfs) for u(x,y,z), antisymmeteric conditions:
u_bfs = [poly for poly in bfs if -poly.subs(y, -y) == poly]
display(Math(f" \\text{{u_bfs}}={latex(u_bfs)}"))  # Bases for u

# Select bfs for v(x,y,z) using symmeteric conditions:
v_bfs = [poly for poly in bfs if poly.subs(y, -y) == poly]
display(Math(f" \\text{{v_bfs}}={latex(v_bfs)}"))  # Bases for v
```

Complete 2D monomials upto order 3:
bfs_all = [1, y, y^2, y^3, x, xy, xy^2, x^2, x^2y, x^3]
u_bfs = [y, y^3, xy, x^2y]
v_bfs = [1, y^2, x, xy^2, x^2, x^3]

根据所用基函数的数量，我们生成必要数量的符号未知常数。这必须为每个位移分量单独进行。这些位移分量的一般表达式由基函数与其相应常数的点积给出。

```python
# unknown constants for displacements:
ai = sp.symbols(f'a:{len(u_bfs)}')  # unknown constants
display(Math(f"\\text{{Unknown constants for $u$}}={latex(ai)}"))
ai = Matrix([ai[i] for i in range(len(u_bfs))])  # form coeffs. in vector

bi = sp.symbols(f'b:{len(v_bfs)}')  # unknown constants
display(Math(f"\\text{{Unknown constants for $v$}}={latex(bi)}"))
bi = Matrix([bi[i] for i in range(len(v_bfs))])  # form a vector

cs = ai.col_join(bi)  # form a single vector of constants

ug = (ai.T@Matrix(u_bfs))[0]  # Form the general displacements
vg = (bi.T@Matrix(v_bfs))[0]
display(Math(f"\\text{{Assumed displacements, $u(x,y,z)$}}={latex(ug)}"))
display(Math(f"\\hspace{{4cm}} \\text{{ $v(x,y,z)$}}={latex(vg)}"))
print(f" Total number of unknowns {len(cs)}")
```

Unknown constants for u = (a_0, a_1, a_2, a_3)
Unknown constants for v = (b_0, b_1, b_2, b_3, b_4, b_5)
Assumed displacements, u(x, y, z) = a_0y + a_1y^3 + a_2xy + a_3x^2y
v(x, y, z) = b_0 + b_1y^2 + b_2x + b_3xy^2 + b_4x^2 + b_5x^3
Total number of unknowns 10

### 3.2.2 施加位移边界条件

我们假设梁根部 (l, 0) 处的位移受到如下约束：

u = v = 0
\frac{\partial v}{\partial x} = 0

这提供了三个位移边界条件，用于确定部分未知数，如下所示：

```python
dic0 = {x:l, y:0}  # for DBCs at the beam root
DBCs = [ug.subs(dic0), vg.subs(dic0), vg.diff(x).subs(dic0)]
sln_DBC = sp.solve(DBCs, cs)  # solve for unknowns
display(Math(f" \\text{{Conditions for fixed displacements}}=\\n{latex(sln_DBC)}"))

# update the solutions for the unknown constants:
sln_cs = {**sln_DBC}

# update for the displacements:
u = ug.subs(sln_cs).simplify()
v = vg.subs(sln_cs).simplify()
display(Math(f" \\text{{General displacement $u$}}={latex(u)}"))
display(Math(f" \\text{{General displacement $v$}}={latex(v)}"))
display(Math(f" \\text{{Constants found so far}}:{latex(sln_cs)}"))
```

Conditions for fixed displacements = $\{b_0: b_4l^2 + 2b_5l^3, \ b_2: -2b_4l - 3b_5l^2\}$

General displacement $u = y \left(a_0 + a_1y^2 + a_2x + a_3x^2\right)$

General displacement $v = b_1y^2 + b_3xy^2 + b_4l^2 + b_4x^2 + 2b_5l^3 + b_5x^3 - lx(2b_4 + 3b_5l)$

Constants found so far: $\{b_0: b_4l^2 + 2b_5l^3, \ b_2: -2b_4l - 3b_5l^2\}$

我们已经利用位移边界条件找到了两个常数（用其他常数表示）。注意，位移边界条件也可以在最后一步施加。我们选择在这里施加，以稍微缩短表达式的长度。

现在可以使用位移表达式来计算应力，然后用于施加应力边界条件。

### 3.2.3 施加应力边界条件

三个应力分量的一般表达式是利用本构方程和应变-位移关系推导出来的。由于这个二维悬臂被视为平面应力问题，本构方程是方程（2.5）的逆。此计算的代码片段如下：

## 使用当前位移函数计算一般应力：

σxxg = (2*G/(1-ν)*(ug.diff(x)+ν*vg.diff(y))).expand().collect(G*x)
σyyg = (2*G/(1-ν)*(vg.diff(y)+ν*ug.diff(x))).expand().collect(G*x)
σxyg = (G*(vg.diff(x)+ug.diff(y))).expand().collect(G*y)

display(Math(f" \text{{应力的一般表达式}}:"))
display(Math(f" \text{{$σ_{{xx}}$}}=\small {{latex(σxxg)}}"))
display(Math(f" \text{{$σ_{{yy}}$}}=\small {{latex(σyyg)}}"))
display(Math(f" \text{{$σ_{{xy}}$}}=\small {{latex(σxyg)}}"))

应力的一般表达式：

$$σ_{xx} = \frac{2Ga_2y}{1-ν} + \frac{4Gb_1yν}{1-ν} + Gx \left( \frac{4a_3y}{1-ν} + \frac{4b_3yν}{1-ν} \right)$$

$$σ_{yy} = \frac{2Ga_2yν}{1-ν} + \frac{4Gb_1y}{1-ν} + Gx \left( \frac{4a_3yν}{1-ν} + \frac{4b_3y}{1-ν} \right)$$

$$σ_{xy} = Ga_0 + Ga_2x + Ga_3x^2 + Gb_2 + 2Gb_4x + 3Gb_5x^2 + Gy(3a_1y + b_3y)$$

我们现在对矩形梁的上、下表面施加$x-y$平面上的应力边界条件（SBCs）：

在上、下表面，$y = \pm h$：$σ_{yy} = 0$，$σ_{xy} = 0$ (3.2)

这些条件必须对所有$x$成立。因此，这些边界上应力表达式中所有单项式项$x^2$、$x^1$和$x^0$的系数必须为零。这产生了一组新的五个条件，可用于确定部分剩余常数。

display(Math(f" \text{{上表面，$σ_{{yy}}$}}=\n\small {{latex(σyyg.subs(y,h/2))}}"))
display(Math(f" \text{{上表面，$σ_{{xy}}$}}=\n\small {{latex(σxyg.subs(y,h/2))}}"))
SBCs = []
SBCs.append(σyyg.subs(y,h/2).coeff(x,1)) # SBCs的表达式
SBCs.append(σyyg.subs(y,h/2).coeff(x,0))
SBCs.append(σxyg.subs(y,h/2).coeff(x,2))
SBCs.append(σxyg.subs(y,h/2).coeff(x,1))
SBCs.append(σxyg.subs(y,h/2).coeff(x,0))

sln_SBC = sp.solve(SBCs, cs)
display(Math(f" \text{{找到的常数}}:\small {{latex(sln_SBC)}}"))
sln_cs = {**sln_DBC, **sln_SBC} # 更新未知常数
sln_cs = {key: value.subs(sln_cs).simplify() for key, value in sln_cs.items()}

# 使用当前常数更新应力：
σxx = σxxg.subs(sln_cs).simplify(); σyy = σyyg.subs(sln_cs).simplify()
σxy = σxyg.subs(sln_cs).simplify()
display(Math(f"σ_{xx}={latex(σxx)} \hspace{{2cm}} σ_{yy}=\small \ {latex(σyy)}"))
display(Math(f"σ_{xy} =\small {latex(σxy)}"))

# 使用当前常数更新位移：
u = ug.subs(sln_cs).simplify(); v = vg.subs(sln_cs).simplify()
display(Math(f"\text{{一般位移 $u$}}=\small {latex(u)}"))
display(Math(f"\text{{一般位移 $v$}}=\small {latex(v)}"))

上表面，$\sigma_{yy} = \frac{Ga_2h\nu}{1-\nu} + \frac{2Gb_1h}{1-\nu} + Gx \left( \frac{2a_3h\nu}{1-\nu} + \frac{2b_3h}{1-\nu} \right)$

上表面，$\sigma_{xy} = Ga_0 + Ga_2x + Ga_3x^2 + Gb_2 + 2Gb_4x + 3Gb_5x^2 + \frac{Gh \left( \frac{3a_1h}{2} + \frac{b_3h}{2} \right)}{2}$

找到的常数：$\left\{ a_0: -\frac{3a_1h^2}{4} - b_2 - \frac{3b_5h^2\nu}{4}, \ a_2: -2b_4, \ a_3: -3b_5, \right.$
$\left. b_1: b_4\nu, \ b_3: 3b_5\nu \right\}$

$\sigma_{xx} = 4Gy \left( -b_4\nu - b_4 - 3b_5x\nu - 3b_5x \right) \qquad \sigma_{yy} = 0$
$\sigma_{xy} = \frac{3G \left( -a_1h^2 + 4a_1y^2 - b_5h^2\nu + 4b_5y^2\nu \right)}{4}$

一般位移：
$u = \frac{y \left( -3a_1h^2 + 4a_1y^2 + 8b_4l - 8b_4x - 3b_5h^2\nu + 12b_5l^2 - 12b_5x^2 \right)}{4}$

一般位移：
$v = b_4x^2 + b_4y^2\nu + b_5x^3 + 3b_5xy^2\nu + l^2 \left( b_4 + 2b_5l \right) - lx \left( 2b_4 + 3b_5l \right)$

所有应力和位移均已使用目前找到的常数更新。请注意，我们并未在底表面强制执行SBCs，因为我们之前使用了位移的对称条件。因此，当强制执行上表面的SBCs时，底表面的SBCs会自动满足。我们发现，即使我们只在上（和下）表面施加了零SBC条件，应力分量$\sigma_{yy} = 0$在整个区域内都成立。因此，我们现在只关注该问题的两个应力分量$\sigma_{xx}$和$\sigma_{xy}$。

![](img/1efa499e54f125ba967a3ee5769e0525_123_0.png)

**图 3.2.** 长度为$x$的二维矩形梁左部分的自由体图（FBD）。其左边缘受到向下的力。应力分布在底部切割面上示意性地显示。

## 3.2.4 *强制执行积分平衡条件*

接下来，我们对矩形梁在任意位置$x$的横截面施加以下应力积分平衡条件，如图3.2所示。

自由体的横截面表面在$x$方向上有分布的法向应力$\sigma_{xx}$，以及关于$z$轴的力矩。分布的剪应力$\sigma_{xy}$在$y$方向上产生一个力。所有这些力和力矩必须处于平衡状态。公式如下：

$$\sum F_x = 0: \int_A \sigma_{xx} dy = 0$$

$$\sum M_z = 0: -\int_A \sigma_{xx} y dy - Px = 0 \quad (3.3)$$

$$\sum F_y = 0: \int_A \sigma_{xy} dy + P = 0$$

由于$\sigma_{xx}$是$y$的奇函数，第一个方程自动满足。因此，我们只需要强制执行最后两个方程。由于这组方程是用力表示的，因此也被称为力边界条件（FBCs）。边界可以是问题域的实际边界，也可以是从域中切割出的FBD边界，如当前情况。

请注意，通常这些方程可以是$x$的函数。在此问题中，第二个方程显然是$x$的线性函数。因此，所有单项式$x^1$和$x^0$的系数表达式必须为零。我们使用上一章开发的`gr.getExprs()`来生成这些表达式。代码片段如下：

sln_cs = {**sln_DBC, **sln_SBC}  # 当前常数

Int = sp.integrate
FBCs = []
FBCs.append(Int(σxxg.subs(sln_cs), (y, -h/2, h/2)))
FBCs.append(Int(σxxg.subs(sln_cs)*y, (y, -h/2, h/2)) + P*x)
FBCs.append(Int(σxyg.subs(sln_cs), (y, -h/2, h/2)) + P)

# 显示这些FBCs：
display(Math(f"\text{{ΣFx=0 表达式: }}\small {latex(FBCs[0])} "))
display(Math(f"\text{{ΣMz=0 表达式: }}\small {latex(FBCs[1])} "))
display(Math(f"\text{{ΣFy=0 表达式: }}\small {latex(FBCs[2])} "))

ΣFx = 0 表达式: 0

ΣMz = 0 表达式: Px + \frac{h^3 \left( -\frac{4Gb_1\nu}{3} - \frac{4Gb_1}{3} - 4Gb_5x\nu - 4Gb_5x \right)}{4}

ΣFy = 0 表达式: P + \frac{h^3 (Ga_1 + Gb_5\nu)}{4} + h \left( -\frac{3Ga_1h^2}{4} - \frac{3Gb_5h^2\nu}{4} \right)

请注意，通常这些FBCs可以是x的函数。在此问题中，第二个方程显然是x的线性函数，如上面的输出所示。因此，所有单项式x^1和x^0的系数表达式必须为零。我们使用上一章开发的gr.getExprs()来生成这些表达式并求解它们。代码片段如下：

FBC_exprs = gr.getExprs(FBCs, x, 1)

sln_FBC = sp.solve(FBC_exprs, cs)
display(Math(f" \text{{找到的常数}}:\small {latex(sln_FBC)}"))

sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC}  # 更新
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}

## 3.2.5 最终解与验证

我们现在可以将获得的常数代入当前的应力和位移表达式中，以获得最终的解集。代码片段如下：

# 使用当前常数更新应力：
σxx_final = σxxg.subs(sln_cs).simplify()
σyy_final = σyyg.subs(sln_cs).simplify()
σxy_final = σxyg.subs(sln_cs).simplify()
display(Math(f"\text{最终应力: $ \sigma_{\{xx\}}$}= \n            {latex(σxx_final)}; \sigma_{\{yy\}} ={latex(σyy_final)}; \n            \sigma_{\{xy\}} ={latex(σxy_final)}"))

# 使用当前常数更新位移：
u_final = u.subs(sln_cs).simplify()
v_final = v.subs(sln_cs).simplify()
display(Math(f" \text{最终位移 $u$}= {latex(u_final)}"))
display(Math(f" \text{最终位移 $v$}= {latex(v_final)}"))

表达式总数 = 6
非零表达式数 = 3

找到的常数：$\left\{ a_1: \frac{P\nu + 2P}{Gh^3\nu + Gh^3}, b_4: 0, b_5: \frac{P}{Gh^3\nu + Gh^3} \right\}$

最终应力：$\sigma_{xx} = -\frac{12Pxy}{h^3}; \sigma_{yy} = 0; \sigma_{xy} = \frac{3P(-h^2 + 4y^2)}{2h^3}$

最终位移：$u = \frac{Py(-3h^2\nu - 3h^2 + 6l^2 - 6x^2 + 2y^2\nu + 4y^2)}{2Gh^3(\nu + 1)}$

最终位移：$v = \frac{P(2l^3 - 3l^2x + x^3 + 3xy^2\nu)}{Gh^3(\nu + 1)}$

我们最终获得了位移和应力的完整解集，这与上一章使用应力法获得的结果相同。

由于在我们的位移法中，我们没有使用平衡方程的微分形式（体力为零），现在让我们检查获得的应力是否满足这些平衡方程。

display(Math(f" \text{平衡方程 1 = 0?}=\n            {latex((σxx_final.diff(x)+σxy_final.diff(y)).simplify())}"))
display(Math(f" \text{平衡方程 2 = 0?}=\n            {latex((σxy_final.diff(x)+σyy_final.diff(y)).simplify())}"))

平衡方程 1 = 0? = 0
平衡方程 2 = 0? = 0

可以看出，平衡方程全部满足。这是因为：(1) 体力为零，(2) FBCs在所有$x$ 的位置。因此，平衡条件在固体中的每一点都得到满足。验证这一点总是良好的实践。接下来，让我们检查应变是否满足相容方程。

```python
comptblty = ((σxx_final+σyy_final).diff(x,2)+\n            (σxx_final+σyy_final).diff(y,2)).simplify()  #∇^2
print(f"Is compatibility condition satisfied? {comptblty==0}")
```
Is compatibility condition satisfied? True

可以看出，相容方程也得到了满足。读者可以验证这组解的所有其他条件。

假设位移的初始单项式的常数确定如下：

```python
sln_cs = {key: value.subs(sln_cs).simplify() for key, value in
          sln_cs.items()}

n = 3
sln_cs_= gr.split_dict_n(sln_cs, n) # split into n smaller dictionaries
display(sln_cs_[0])
display(sln_cs_[1])
display(sln_cs_[2])
```

$\left\{a_0: \frac{3P\left(-h^2(\nu+1)+2l^2\right)}{2Gh^3(\nu+1)}, b_0: \frac{2Pl^3}{Gh^3(\nu+1)}, b_2: -\frac{3Pl^2}{Gh^3(\nu+1)}\right\}$

$\left\{a_2: 0, a_3: -\frac{3P}{Gh^3(\nu+1)}, b_1: 0\right\}$

$\left\{a_1: \frac{P(\nu+2)}{Gh^3(\nu+1)}, b_3: \frac{3P\nu}{Gh^3(\nu+1)}, b_4: 0, b_5: \frac{P}{Gh^3(\nu+1)}\right\}$

可以看出，其中三个常数被确定为零。

至此，我们完成了使用位移法对二维悬臂梁问题的研究。现在，让我们将相同的方法应用于一个具有三个边界段的问题。

## 3.3 楔形坝

### 3.3.1 问题设置

考虑图 3.3 所示的理想化楔形坝。其高度为 $H$，斜面与 $y$ 轴的夹角为 $\alpha$。它在左侧垂直边缘承受水压力 $p_y$，在整个坝体承受重力 $\rho g$。假设右侧斜面为自由边界，底部边缘受约束。在点 $(y = H, x = 0)$ 处，我们假设以下位移条件：

$$u = 0; \quad v = 0; \quad \frac{\partial u}{\partial y} = 0 \qquad (3.4)$$

由于坝体沿 $z$ 轴非常长，此问题可视为平面应变问题。我们的任务是使用位移法推导楔形坝中应力和位移的公式。

**图 3.3.** 一个理想化的二维楔形坝，高度为 $H$，尖角为 $\alpha$。它沿垂直边缘承受水压力，并在整个坝体承受重力。

### 3.3.2 假设位移的一般表达式

楔形体只有三个边界。外部施加的水压力是 $y$ 的线性函数，几何尺寸也线性变化。应力很可能是线性函数。由于应力与位移函数的一阶导数相关，位移函数很可能是二次多项式。因此，我们可以使用完整的二阶单项式基函数 [1]，并遵循前面给出的位移法流程来求解问题。

对于楔形体，我们需要定义其角度，并用它来计算斜面的方向余弦，以便在该表面上施加应力边界条件。我们将使用以下代码逐步完成此操作：

```python
# Define necessary symbolic variables for coordinates and parameters:
x, y = sp.symbols("x, y", real=True)
H, p, ρg, E, G, ν = sp.symbols("H, p, ρg, E, G, ν ", positive=True)

# Symbolic variables for the orientation of the slope surface:
n1, n2, α, tα = sp.symbols("n1, n2, α, tα", real=True)
n1_=cos(α); n2_=-sin(α) # direction cosines
tα_= sin(α)/cos(α)

σxx, σyy, σxy = sp.symbols("σ_xx, σ_yy, σ_xy")
εxx, εyy, εxy = sp.symbols("ε_xx, ε_yy, ε_xy")

order = 2 # Set to use upto complete 2nd order monomials:
# Generate the complete set of monomial basis functions in 2D:
bfs_list = [x**i*y**j for i in range(order + 1)
            for j in range(order + 1) if i+j <= order]

bfs = sp.Matrix(bfs_list) # form sympy vector with these bases
display(Math(f"\text{{Complete 2nd order monomials in 2D}}: \n            \text{{bfs}} = {latex(bfs_list)}"))
u_bfs = bfs # Bases for u
v_bfs = bfs # Use the same bases for v
```

二维完整二阶单项式：bfs = [1, y, y², x, xy, x²]。

根据所用基函数的数量，这些位移分量的一般表达式通过基函数与相应常数的点积形成。

```python
# unknown constants for displacements:
ai = sp.symbols(f'a:{len(u_bfs)}') # unknown constants
display(Math(f"\text{{Unknown constants for $u$}}={latex(ai)}"))
ai = Matrix([ai[i] for i in range(len(u_bfs))]) # form a vector

bi = sp.symbols(f'b:{len(v_bfs)}') # unknown constants
display(Math(f"\text{{Unknown constants for $v$}}={latex(bi)}"))
bi = Matrix([bi[i] for i in range(len(v_bfs))]) # form a vector

cs = ai.col_join(bi) # form a single vector of using all constants

ug = (ai.T@Matrix(u_bfs))[0] # Form general expressions of displacements
vg = (bi.T@Matrix(v_bfs))[0]
display(Math(f"\text{{Assumed displacements, $u(x,y)$}}={latex(ug)}"))
display(Math(f"\hspace{{4cm}} \text{{ $v(x,y)$}}={latex(vg)}"))
```

$u$ 的未知常数 = $(a_0, a_1, a_2, a_3, a_4, a_5)$
$v$ 的未知常数 = $(b_0, b_1, b_2, b_3, b_4, b_5)$
假设位移，$u(x, y) = a_0 + a_1y + a_2y^2 + a_3x + a_4xy + a_5x^2$
$v(x, y) = b_0 + b_1y + b_2y^2 + b_3x + b_4xy + b_5x^2$

### 3.3.3 施加位移边界条件

我们假设在 $(0, H)$ 处的位移固定如下：
$$u = v = 0$$
$$\frac{\partial u}{\partial y} = 0$$
这给出了三个位移边界条件，可以使用以下代码片段来求解部分未知常数：

```python
dic0 = {x:0, y:H} # for DBCs
DBCs = [ug.subs(dic0), vg.subs(dic0), ug.diff(y).subs(dic0)]
sln_DBC = sp.solve(DBCs, cs)
display(Math(f" \text{{Conditions for fixed displacements}}=\n{latex(sln_DBC)}"))
# update the solutions for the unknown constants:
sln_cs = {**sln_DBC}
u = ug.subs(sln_cs).simplify(); v = vg.subs(sln_cs).simplify()
display(Math(f" \text{{Current displacement $u$}}={latex(u)}"))
display(Math(f" \text{{Current displacement $v$}}={latex(v)}"))
```

固定位移条件 = $\{a_0: H^2a_2, a_1: -2Ha_2, b_0: -H^2b_2 - Hb_1\}$
当前位移：$u = H^2a_2 - 2Ha_2y + a_2y^2 + a_3x + a_4xy + a_5x^2$
当前位移：$v = -H^2b_2 - Hb_1 + b_1y + b_2y^2 + b_3x + b_4xy + b_5x^2$
我们已经使用这些位移边界条件找到了三个常数（用其他常数表示）。现在可以使用位移表达式来计算应力，然后用于施加应力的应力边界条件。

### 3.3.4 施加应力边界条件

三个应力分量的一般表达式是通过本构方程和应变-位移关系获得的。由于此楔形坝被视为平面应变问题，本构方程由方程 (2.6)（其逆形式）给出。此计算的代码片段如下：

```python
# Compute stresses using displacement-function, plane strain:

σxxg = (2*G/(1-2*ν))*((1-ν)*u.diff(x)+ν*v.diff(y))).simplify()
σyyg = (2*G/(1-2*ν))*(ν*u.diff(x)+(1-ν)*v.diff(y))).simplify()
σxyg = (G*(v.diff(x)+u.diff(y))).expand().collect(G)

display(Math(f" \text{{General expressions for stresses}}:"))
display(Math(f" \text{{$\sigma_{{xx}}$}}={latex(σxxg)}"))
display(Math(f" \text{{$\sigma_{{yy}}$}}={latex(σyyg)}"))
display(Math(f" \text{{$\sigma_{{xy}}$}}={latex(σxyg)}"))
```

应力的一般表达式：

$$\sigma_{xx} = -\frac{2G(\nu(b_1 + 2b_2y + b_4x) - (\nu - 1)(a_3 + a_4y + 2a_5x))}{2\nu - 1}$$

$$\sigma_{yy} = -\frac{2G(\nu(a_3 + a_4y + 2a_5x) - (\nu - 1)(b_1 + 2b_2y + b_4x))}{2\nu - 1}$$

$$\sigma_{xy} = G(-2Ha_2 + 2a_2y + a_4x + b_3 + b_4y + 2b_5x)$$

我们现在可以对楔形坝的这两个边缘施加应力的应力边界条件。在左侧垂直表面，即 $x = 0$ 处，我们有

$$\sigma_{xx} = -py, \quad \sigma_{xy} = 0 \tag{3.6}$$

在楔形坝的斜面上，即 $x = y \tan \alpha$ 处，我们有

$$n_1\sigma_{xx}\big|_{x=y\tan\alpha} + n_2\sigma_{xy}\big|_{x=y\tan\alpha} = 0$$
$$n_1\sigma_{yy}\big|_{x=y\tan\alpha} + n_2\sigma_{xy}\big|_{x=y\tan\alpha} = 0 \tag{3.7}$$

其中 $n_1$ 和 $n_2$ 是外法线相对于 $x$ 轴和 $y$ 轴的方向余弦。因此，$n_1 = \cos \alpha$，$n_2 = -\cos \alpha$。这些条件必须在任何 $y$ 处都得到满足。因此，这些表达式中单项式 $y^1$ 和 $y^0$ 的所有系数必须为零。这给出了一组新的七个条件，可用于求解部分剩余常数。

```python
SBCs = []
SBCs.append((σxxg.subs(x,0)+p*y))
SBCs.append((σxxg.subs(x,0)+p*y))
SBCs.append(σxyg.subs(x,0))
SBCs.append(σxyg.subs(x,0))
SBCs.append((n1*σxxg.subs(x,y*tα)+n2*σxyg.subs(x,y*tα)))
SBCs.append((n1*σxxg.subs(x,y*tα)+n2*σxyg.subs(x,y*tα)))
SBCs.append((n2*σyyg.subs(x,y*tα)+n1*σxyg.subs(x,y*tα)))
SBCs.append((n2*σyyg.subs(x,y*tα)+n1*σxyg.subs(x,y*tα)))
```

## 3.3.5 强制平衡方程

利用更新后的应力，我们现在可以计算平衡方程 (2.1)。对于楔形坝，其自重作为体力。因此，我们有

$$\frac{\partial \sigma_{xx}(x, y)}{\partial x} + \frac{\partial \sigma_{yx}(x, y)}{\partial y} + 0 = 0 \quad (3.8a)$$
$$\frac{\partial \sigma_{xy}(x, y)}{\partial x} + \frac{\partial \sigma_{yy}(x, y)}{\partial y} + \rho g = 0 \quad (3.8b)$$

由于应力是线性的，这两个方程变为常数，可以使用以下代码片段施加：

```python
sln_cs = {**sln_DBC, **sln_SBC}
expr1 = (σxx.diff(x)+σxy.diff(y)).expand()
expr2 = (σxy.diff(x)+σyy.diff(y)).expand() + ρg
sln_eq = sp.solve([expr1,expr2],cs)

sln_cs = {**sln_DBC, **sln_SBC, **sln_eq}        # update the constants
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}

# Using the current constants to update the stresses:
dicα = {n1:n1_, n2:n2_, α:α_}
σxx_final = σxxg.subs(sln_cs).subs(dicα).simplify()
σyy_final = σyyg.subs(sln_cs).subs(dicα).simplify().expand().simplify()
σxy_final = σxyg.subs(sln_cs).subs(dicα).simplify()

print(f"σxx={σxx_final}, \nσyy={σyy_final}, \nσxy={σxy_final}")
#display(Math(f"\text{{Stresses found: $σ_{{xx}}$}}={latex(σxx_final)};\n#     ; σ_{{yy}} ={latex(σyy_final)}; ; σ_{{xy}} ={latex(σxy_final)}"))
```

σxx=-p*y,
σyy=-2*p*x/tan(α)**3 + p*y/tan(α)**2 + x*ρg/tan(α) - y*ρg,
σxy=-p*x/tan(α)**2

## 3.3.6 最终应力解

最终的应力解已求得并整理如下：

$$\sigma_{xx} = -py$$

$$\sigma_{yy} = -\frac{2px}{\tan^3(\alpha)} + \frac{py}{\tan^2(\alpha)} + \frac{x\rho g}{\tan(\alpha)} - y\rho g$$

$$\sigma_{xy} = -\frac{px}{\tan^2(\alpha)}$$

显然，左侧垂直面上的应力边界条件（SBCs）得到满足。我们可以使用以下代码片段进一步验证斜面上的应力边界条件并检查平衡方程：

```python
dicn = {**{x:y*ta_}, **dicα}    # for checking BCs on the slope surface
slopeBC1 = (n1*σxx_final+n2*σxy_final).subs(dicn).trigsimp().simplify()
slopeBC1 = (n2*σyy_final+n1*σxy_final).subs(dicn).trigsimp().simplify()
display(Math(f" \text{{Is BCs at the slope surface satisfied? }} \n            {latex(slopeBC1==0)} \text{{ and }} {latex(slopeBC1==0)}"))

#σyy = (ρg/sp.tan(α)-2*p/sp.tan(α)**3)*x + (p/sp.tan(α)**2-ρg)*y
display(Math(f" \text{{Is equilibrium Eq. 1 = 0?}}=\n            {latex((σxx_final.diff(x)+σxy_final.diff(y)).simplify())}"))
display(Math(f" \text{{Is equilibrium Eq. 2 = 0?}}=\n            {latex((σxy_final.diff(x)+σyy_final.diff(y)+ρg).simplify())}"))
```

斜面上的边界条件是否满足？True and True
平衡方程 1 = 0？= 0
平衡方程 2 = 0？= 0

## 3.3.7 最终位移解

最终的位移可以使用以下代码计算：

```python
# Using the current constants to update the displacements:
u_final = u.subs(sln_cs).subs(dica).simplify().expand().trigsimp()
v_final = v.subs(sln_cs).subs(dica).expand().simplify()
#display(u_final, v_final) # Lengthy
```

由于表达式冗长且复杂，我们编写以下实用代码函数，根据各项对力项的贡献对它们进行分组并简化表达式。

```python
def reform_expr(expr, terms):
    '''Re-write the expr by grouping based on the terms given.'''
    expr = expr.simplify()
    de_expr=sp.denom(expr) # get the denominator of the expr
    nu_expr=sp.numer(expr) # get the numerator of the expr
    reformed_term = []
    for term in terms: # group the items of a term in the numerator
        reformed_term.append((nu_expr.expand().coeff(term)/de_expr)\n                             .simplify())
    return reformed_term
```

```python
# Define symbolic variables for function of force contributors:
fp, fg =sp.symbols("fp, fg")

contributors = [p, pg] # contributors to results
f_contributors=[fp, fg] # functions of contributors

# get the functions of contributors to u:
u_terms = reform_expr(u_final, contributors)
u_terms = list(zip(f_contributors, u_terms))
display(Math(f"\text{{Contributions to $u$}}:"))
display(Math(f"\hspace{{0.1cm}} \scriptsize {latex(u_terms[0])}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize {latex(u_terms[1])}"))

# get the functions of contributors to v:
v_terms = reform_expr(v_final, contributors)
v_terms = list(zip(f_contributors, v_terms))
display(Math(f"\text{{Contributions to $v$}}:"))
display(Math(r"\;\scriptsize"+latex(v_terms[0]).replace('- 2 x^{2}',\n             ' \ - 2 x^{2}')+"}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize {latex(v_terms[1])}"))
```

对 $u$ 的贡献：

$$\left( fp, \frac{-H^2\nu + H^2 + 2Hy\nu - 2Hy + x^2\nu + xy\nu \tan^3(\alpha) - xy\nu \tan(\alpha) - xy\tan^3(\alpha) - y^2\nu + y^2}{2G\tan^3(\alpha)} \right)$$

$$\left( fg, \frac{H^2\nu - H^2 - 2Hy\nu + 2Hy - x^2\nu + 2xy\nu \tan(\alpha) + y^2\nu - y^2}{4G\tan(\alpha)} \right)$$

对 $v$ 的贡献：

$$\left( fp, \frac{-H^2\nu \tan^3(\alpha) + H^2\nu \tan(\alpha) - H^2\tan(\alpha) - 4Hx\nu + 4Hx - x^2\nu \tan^3(\alpha) + x^2\nu \tan(\alpha) + x^2\tan^3(\alpha) - 2x^2\tan(\alpha) + 4xy\nu - 4xy + y^2\nu \tan^3(\alpha) - y^2\nu \tan(\alpha) + y^2\tan(\alpha)}{4G\tan^3(\alpha)} \right)$$

$$\left( fg, \frac{-H^2\nu + H^2 + \frac{2Hx\nu}{\tan(\alpha)} - \frac{2Hx}{\tan(\alpha)} - x^2\nu - \frac{2xy\nu}{\tan(\alpha)} + \frac{2xy}{\tan(\alpha)} + y^2\nu - y^2}{4G} \right)$$

最终位移解的简化公式写成以下统一形式：

$$u \text{ or } v = pf_p + \rho g f_g \quad (3.10)$$

其中 $f_p$ 表示来自压力项 $p$ 的贡献函数，$f_g$ 表示来自重力项 $\rho g$ 的贡献函数。所有这些贡献函数都在前一个代码单元的输出中提供，分别对应 $u$ 和 $v$。

位移解也可以手动整理如下：

$$u = \frac{-p}{2G\tan^3\alpha} \left[ H(H - 2y)(\nu - 1) - x^2\nu + xy(\nu + (1 - \nu)\tan^2\alpha) \times \tan\alpha + y^2(\nu - 1) \right] + \frac{\rho g}{4G\tan\alpha} \left[ H(H - 2y)(\nu - 1) - x^2\nu + 2xy\nu \tan\alpha + y^2(\nu - 1) \right]$$

$$v = \frac{-p}{4G\tan^3\alpha} \left[ 4x(H - y)(\nu - 1) + \left[ H^2(\nu \tan^2\alpha - \nu + 1) + x^2((\nu - 1)\tan^2\alpha + 2 - \nu) + y^2(\nu - 1 - \nu \tan^2\alpha) \right] \tan\alpha \right] - \frac{\rho g}{4G\tan\alpha} \left[ 2x(-H + y)(\nu - 1) + (H^2(\nu - 1) + x^2\nu + y^2(1 - \nu)) \tan\alpha \right] \quad (3.11)$$

位移在 $x$ 和 $y$ 方向上都是二次的。据作者所知，这可能是首次获得楔形体位移的封闭形式解。最大位移发生在坝顶。

```python
#u_final.subs(dic0),v_final.subs(dic0),u_final.diff(y).subs(dic0) #check

dic_tip = {x:0,y:0}           # the largest displacements at the tip
u_tip = u_final.subs(dic_tip).collect(H**2).collect(tan(α)).simplify()
v_tip = v_final.subs(dic_tip).collect(H**2).collect(tan(α)**2)

display(Math(f"\text{{At the dam tip, }} u= {latex(u_tip)}"))
display(Math(f"\text{{At the dam tip, }} v= {latex(v_tip)}"))
u_tip_ = H**2*(-2*p*(v - 1) - ρg*(1 - v)*tan(α)**2)/(4*G*tan(α)**3)
v_tip_ = H**2*(-p*v - v*ρg + ρg + (p*v - p)/tan(α)**2)/(4*G)

# Other interest Locations:
#dicx0 = {x:0}  # for computing the displacement along the vertical edge
#u_final.subs(dicx0).simplify(),v_final.subs(dicx0).simplify()
#dic_slope = {x:y*ta_}      # for the displacement along the slope edge
#u_final.subs(dic_slope),v_final.subs(dic_slope).subs(dic_slope)
```

在坝顶，$u = \frac{H^2 \left(-2p(\nu - 1) - \rho g(1 - \nu)\tan^2(\alpha)\right)}{4G\tan^3(\alpha)}$

在坝顶，$v = \frac{H^2 \left(-p\nu - \nu\rho g + \rho g + \frac{p\nu - p}{\tan^2(\alpha)}\right)}{4G}$

## 3.3.8 检查积分平衡条件

考虑楔形坝顶部部分的自由体图（FBD），在任意 $y$ 位置切割，如图 3.4 所示。FBD 底部的表面具有分布的法向应力 $\sigma_{yy}$，它对 $y$ 方向的力以及对点 $(y, 0)$ 关于 $z$ 轴的力矩有贡献。分布的剪应力 $\sigma_{xy}$ 对 $x$ 方向的力有贡献。

积分平衡要求所有 $x$ 方向的力为零，所有 $y$ 方向的力为零，以及所有对点 $(y, 0)$ 关于 $z$ 轴的力矩为零：

$\sum F_x = 0: \int_0^{y \tan \alpha} \sigma_{xy} dx + \frac{py^2}{2} = 0$

$\sum F_y = 0: \int_0^{y \tan \alpha} \sigma_{yy} dx + \frac{\rho g y^2 \tan(\alpha)}{2} = 0$

## 3.4 一种通用的位移法

本节介绍一种用于求解定义在二维矩形域中的固体力学问题的通用位移法。该方法是自动化的，只要问题定义良好，即可应用。我们以一个承受高阶分布力的二维矩形悬臂梁为例，因其应用广泛。

### 3.4.1 问题设置与坐标系

考虑一个长度为 $L$ 的二维矩形悬臂梁，如图 3.5 所示。其高度为 $h$，底边承受分布力 $q$，右端承受力 $P$ 和力矩 $M$，整个梁体承受重力 $\rho g$。由于其在 $x$ 方向相对较长且厚度较小（假设为单位厚度），该问题可视为平面应力问题。在根部点（$y = 0, x = 0$）处，假设满足以下位移条件：

$$u = 0, \quad v = 0, \quad \frac{\partial v}{\partial x} = 0 \qquad (3.13)$$

![](img/1efa499e54f125ba967a3ee5769e0525_138_0.png)

图 3.5. 一个长度为 $L$、高度为 $h$ 的二维悬臂梁，承受多种载荷。

我们的目标是利用位移法推导出悬臂梁中应力和位移的计算公式。

### 3.4.2 假定位移的一般表达式

该悬臂梁有四个边界。由于其在 $x$ 方向相对较长，上下边缘被视为主要的应力边界，将严格施加应力边界条件（SBCs）。对于右边缘，我们将使用力边界条件（FBCs）的积分形式来确保平衡。左边缘由根部点的位移条件定义。一旦问题求解完成，按照位移法的一般流程，即可获得沿左边缘的位移和应力分布。

在本研究中，我们假设分布力 $q$ 在 $y$ 方向上呈二次变化（可根据需要调整）。鉴于位移函数应比无分布力情况下的函数高三阶，我们使用最高至六阶的单项式基函数。由于载荷是多元的，预测位移的对称性具有挑战性。因此，我们将使用所有这些单项式基函数。

以下代码定义了问题并创建了位移的基函数：

```python
# Define necessary symbolic variables for coordinates and parameters:
x, y = symbols("x, y", real=True)
h, L = symbols("h, L", positive=True) # Geometry
E, G, v = symbols("E, G, v", positive=True) # Property
```

```python
# Parameters for Loads:
q0, q1, q2, P, M, \rho g = symbols("q0, q1, q2, P, M, \rho g", positive=True)
q = q0 + q1*x + q2*x**2 # distributed load, quadratic

\sigma_{xx}, \sigma_{yy}, \sigma_{xy} = sp.symbols("\sigma_{xx}, \sigma_{yy}, \sigma_{xy}")
\epsilon_{xx}, \epsilon_{yy}, \epsilon_{xy} = sp.symbols("\epsilon_{xx}, \epsilon_{yy}, \epsilon_{xy}")

order = 6 # Set to use upto complete 6th order monomials
# Generate the complete set of monomial basis functions in 2D:
bfs_list = [x**i*y**j for i in range(order + 1)
            for j in range(order + 1) if i+j <= order]
ij = [(i, j) for i in range(order + 1)
      for j in range(order + 1) if i+j <= order-2]
bfs = sp.Matrix(bfs_list) # form sympy vector with these bases

u_bfs = bfs_list # all bfs for u(x,y) do not use any symmetry condition
display(Math(f" \text{{u_bfs}}={latex(u_bfs[:15])}...")) # Bases for u

v_bfs = bfs_list # all bfs for u(x,y)
display(Math(f" \text{{v_bfs}}={latex(v_bfs[:15])}...")) # Bases for v

#display(Math(f" \text{{Complete 6th order monomials in 2D}}:"))
#display(bfs_list); display(ij)
```

u_bfs = [1, y, y^2, y^3, y^4, y^5, y^6, x, xy, xy^2, xy^3, xy^4, xy^5, x^2, x^2y] ...

v_bfs = [1, y, y^2, y^3, y^4, y^5, y^6, x, xy, xy^2, xy^3, xy^4, xy^5, x^2, x^2y] ...

根据所使用的基函数数量，我们使用 SymPy 以矩阵形式生成必要的符号未知常数。此步骤对每个位移分量重复进行。这些位移分量的一般表达式由基函数与其相应常数的点积构成。由于未应用对称性条件，得到的表达式预计会很长。

```python
# unknown constants for displacements:
ai = sp.symbols(f'a:{len(u_bfs)}') # unknown constants
print(f'Number of terms used = {len(u_bfs)}')
print(f'Total number of unknown constants = {2*len(u_bfs)}')

display(Math(f" \text{{constants for $u$}}={latex(ai[:10])}..."))
ai = Matrix([ai[i] for i in range(len(u_bfs))]) # form coeffs. in vector

bi = sp.symbols(f'b:{len(v_bfs)}') # unknown constants
display(Math(f" \text{{constants for $v$}}={latex(bi[:10])}..."))
bi = Matrix([bi[i] for i in range(len(v_bfs))]) # form coeffs. in vector

cs = ai.col_join(bi) # form a single vector of constants
```

```python
cs = ai.col_join(bi) # form a single vector of constants
ug = (ai.T@Matrix(u_bfs))[0] # Form the general displacements
vg = (bi.T@Matrix(v_bfs))[0]
display(Math(f"\text{{Assumed displacements,$\;u(x,y)$}}=\n{latex(ug.args[:7])}..."))
display(Math(f"\hspace{{4cm}}\text{{$v(x,y)$}}=\n{latex(vg.args[:8])}..."))
```

Number of terms used = 28
Total number of unknown constants = 56

Constants for $u = (a_0, a_1, a_2, a_3, a_4, a_5, a_6, a_7, a_8, a_9)...$
Constants for $v = (b_0, b_1, b_2, b_3, b_4, b_5, b_6, b_7, b_8, b_9)...$

Assumed displacements,
$u(x,y) = (a_0, a_1y, a_{13}x^2, a_{18}x^3, a_2y^2, a_{22}x^4, a_{25}x^5)...$
$v(x,y) = (b_0, b_1y, b_{13}x^2, b_{18}x^3, b_2y^2, b_{22}x^4, b_{25}x^5, b_{27}x^6)...$

### 3.4.3 施加位移边界条件

该问题的位移边界条件（DBCs）由公式 (3.13) 给出。可以使用以下代码片段施加：

```python
# Solve for unknown constants using DBCS and update:
dic0 = {x:0, y:0}
DBCs = [ug.subs(dic0), vg.subs(dic0), ug.diff(y).subs(dic0)] # DBCs
sln_DBC = sp.solve(DBCs, cs)

sln_cs = {**sln_DBC} # update the solutions for the unknown constants
print(f" Len of sln_cs (number of constants found) = {len(sln_cs)}")

u = ug.subs(sln_cs).simplify() # update the displacements
v = vg.subs(sln_cs).simplify()
display(Math(f" \text{{Current $u$}}={latex(u.args[:8])}..."))
display(Math(f" \text{{Current $v$}}={latex(v.args[:8])}..."))
display(Math(f" \text{{Constants found using displacement BCs}}=\n{latex(sln_cs)}"))
```

Len of sln_cs (number of constants found) = 3

Current $u = (a_{13}x^2, a_{18}x^3, a_2y^2, a_{22}x^4, a_{25}x^5, a_{27}x^6, a_3y^3, a_4y^4)...$
Current $v = (b_1y, b_{13}x^2, b_{18}x^3, b_2y^2, b_{22}x^4, b_{25}x^5, b_{27}x^6, b_3y^3)...$

Constants found using displacement BCs = $\{a_0: 0, a_1: 0, b_0: 0\}$

我们已经利用位移边界条件（DBCs）确定了三个常数（可能以其他常数表示）。现在可以使用位移表达式来计算应力，进而施加应力边界条件（SBCs）。

## 3.4.4 施加应力边界条件

三个应力分量的一般表达式是通过本构方程和应变-位移关系获得的。由于该悬臂梁被视为平面应力问题，应采用平面应力本构方程。此计算的代码片段如下：

```python
# Use the Stress-Displacement relations:
plane_stress = True
if plane_stress:
    # Compute stresses using displacement-function, plane stress:
    σxxg=(2*G/(1-v)*(ug.diff(x)+v*vg.diff(y))).simplify()
    σyyg=(2*G/(1-v)*(vg.diff(y)+v*ug.diff(x))).simplify()
    σxyg=(G*(vg.diff(x)+ug.diff(y))).expand().collect(G*y)
else:
    # Compute stresses using displacement-function, plane strain:
    σxxg=(2*G/(1-2*v)*((1-v)*u.diff(x)+v*v.diff(y))).simplify()
    σyyg=(2*G/(1-2*v)*(v*u.diff(x)+(1-v)*v.diff(y))).simplify()
    σxyg=(G*(v.diff(x)+u.diff(y))).simplify().cancel().expand()

#display(Math(f"\text{{Stress general expressions (few terms)}}:"))
#display(Math(f"\text{{$\sigma_{{xx}}$}}={latex(σxxg)}")) # lengthy
#display(Math(f"\text{{$\sigma_{{yy}}$}}={latex(σyyg)}"))
#display(Math(f"\text{{$\sigma_{{xy}}$}}={latex(σxyg)}"))
```

这些应力的当前表达式相当冗长。读者可以通过取消注释显示结果的行来查看它们。

我们现在可以对悬臂梁的上、下边缘施加应力边界条件。在上边缘（$y = -h/2$），两个应力分量 $\sigma_{yy}$ 和 $\sigma_{xy}$ 必须为零。在下边缘（$y = h/2$），法向应力 $\sigma_{yy}$ 必须等于外部施加的向下载荷 $q$（它是 $x$ 的二次函数），而剪应力 $\sigma_{xy}$ 应为零。因此，需要满足以下应力边界条件：

$$\sigma_{yy} = 0, \quad \sigma_{xy} = 0 \quad \text{在 } y = -h/2 \text{ 处}$$
$$\sigma_{yy} = q, \quad \sigma_{xy} = 0 \quad \text{在 } y = h/2 \text{ 处}$$

这些条件必须在任意 $x$ 处都成立。因此，这些应力边界条件表达式中所有 $x$ 的各阶单项式的系数必须为零。

这提供了一组可用于求解部分剩余常数的条件。

```python
# Stress BCs on the top and bottom edges, y = ±h/2:

eqn1 = (σyyg.subs(y, h/2) - q).simplify().cancel().expand()
eqn2 = (σyyg.subs(y, -h/2)).simplify().cancel().expand()
eqn3 = (σxyg.subs(y, h/2)).simplify().cancel().expand()
eqn4 = (σxyg.subs(y, -h/2)).simplify().cancel().expand()

SBCs = []
for i in range(order):
    SBCs.append(eqn1.coeff(x, i))
    SBCs.append(eqn2.coeff(x, i))
    SBCs.append(eqn3.coeff(x, i))
    SBCs.append(eqn4.coeff(x, i))
```

由于这些表达式是自动生成的，其中一些应力边界条件表达式可能结果为零。为此，我们编写以下实用代码片段来移除任何可能的零表达式。如果没有找到零表达式，代码将不做任何操作：

```python
def remove_zero_exprs(exprs):
    print(f" Total number of expressions = {len(exprs)}")
    expr0s = [i for i, expr in enumerate(exprs) if expr == 0]
    print(f" The Index of the zero expressions: {expr0s}")
    exprs = [exprs[i] for i in range(len(exprs)) if i not in expr0s]
    print(f" Number of nonzero expressions = {len(exprs)}")
    return exprs
```

```python
# Use SBCs to solve for unknown constants and update:

SBCs = remove_zero_exprs(SBCs)

sln_cs = {**sln_DBC} # update the solutions for the unknown constants
print(f" Current length of sln_cs = {len(sln_cs)}")

sln_SBC = sp.solve(SBCs, cs)  # solve for unknown constants and update
if len(sln_SBC)==0: print("Alert: no solution is found!")
sln_SBC = {key: value.subs(sln_cs).simplify().cancel() \
                    for key, value in sln_SBC.items()}
print(f" Number of stress BCs = {len(SBCs)}")
#display(Math(f" \text{{Constants found}}: {latex(sln_SBC)}")) #Lengthy
sln_cs = {**sln_DBC, **sln_SBC}        # update the unknown constants
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
```

```python
# Using the current constants to update the stresses:
σxx = σxxg.subs(sln_cs).simplify()
σyy = σyyg.subs(sln_cs).simplify()
σxy = σxyg.subs(sln_cs).simplify()
#display(Math(f"σ_{xx}}={latex(σxx)};\;\;\;\; σ_{yy}}={latex(σyy)}"))
#display(Math(f"σ_{xy}} ={latex(σxy)}")) # Lengthy
```

表达式总数 = 24
零表达式的索引：[]
非零表达式数量 = 24
sln_cs 的当前长度 = 3
应力边界条件数量 = 24

```python
# Check SBCs on top and bottom surfaces:
σyy.subs(y, h/2).simplify(), σxy.subs(y, h/2).simplify(),\
σyy.subs(y,-h/2).simplify(), σxy.subs(y,-h/2).simplify()
```

$(q_0 + q_1x + q_2x^2, 0, 0, 0)$

我们得到了更新后的应力和位移（它们相当冗长），并且边界条件得到了满足。

## 3.4.5 施加平衡方程

利用更新后的应力，我们现在可以计算平衡方程 (2.1) 的微分形式。对于悬臂梁，重力作为体力作用。因此，我们有

$$\frac{\partial \sigma_{xx}(x, y)}{\partial x} + \frac{\partial \sigma_{yx}(x, y)}{\partial y} + 0 = 0 \quad (3.15a)$$
$$\frac{\partial \sigma_{xy}(x, y)}{\partial x} + \frac{\partial \sigma_{yy}(x, y)}{\partial y} + \rho g = 0 \quad (3.15b)$$

这两个平衡方程通过以下代码片段施加。与之前一样，由于这些条件必须在任意 $x$ 和 $y$ 处都成立，所有单项式（包括之前生成基函数时记录的混合项 $x^i y^j$）的系数都必须为零。这导致了一组新的方程，其数量可能相当大。

130 使用 Python 进行固体力学：笛卡尔坐标系

```python
# Enforce the differential equilibrium equations:

sln_cs = {**sln_DBC, **sln_SBC} # solve and update
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
σxx = σxxg.subs(sln_cs).simplify().cancel()
σyy = σyyg.subs(sln_cs).simplify().cancel().expand().simplify()
σxy = σxyg.subs(sln_cs).simplify().cancel()

# The equilibrium equations:
eqn1 = (σxx.diff(x)+σxy.diff(y)).simplify().cancel().expand()
eqn2 = (σxy.diff(x)+σyy.diff(y)+ρg).simplify().cancel().expand()

print(f" Number of monomials in stress PDEs = {len(ij)}")
Equils = []
for i in range(len(ij)):
    Equils.append(eqn1.coeff(x,ij[i][0]).coeff(y,ij[i][1]))
for i in range(len(ij)):
    Equils.append(eqn2.coeff(x,ij[i][0]).coeff(y,ij[i][1]))

Equils = remove_zero_exprs(Equils)

sln_Equil = sp.solve(Equils, cs) # solve for unknown constants & update
```

应力偏微分方程中的单项式数量 = 15
表达式总数 = 30
零表达式的索引：[27, 29]
非零表达式数量 = 28

```python
# Update the stresses:

sln_cs = {**sln_DBC, **sln_SBC, **sln_Equil}
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f" Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")

# Using the current constants to update the stresses:
σxx = σxxg.subs(sln_cs).simplify().cancel()
σyy = σyyg.subs(sln_cs).simplify().cancel().expand().simplify()
σxy = σxyg.subs(sln_cs).simplify().cancel()

#display(Math(f"\text{{Stresses found: $σ_{{xx}}$}}={latex(σxx)};\n#           σ_{{yy}} ={latex(σyy)}; σ_{{xy}} ={latex(σxy)}")) # Lengthy

# Check how many constants are found and how many unknowns remain:
list_keys = list(sln_cs.keys())
Cs_Eql = list(set(list(cs))-set(list_keys))
print(f" Constants yet to be found: {Cs_Eql}")
```

sln_cs 的当前长度 = 52；总常数数量 = 56
待求常数：[b13, b1, b18, b7]

我们已经使用目前找到的常数更新了所有应力和位移。然而，仍有四个未知常数有待确定。

## 3.4.6 施加积分平衡条件

接下来，我们应用右边缘的积分平衡条件。悬臂梁横截面上的分布法向应力 $\sigma_{xx}$ 对 $x$ 方向的力和绕 $z$ 轴的力矩 $M$ 有贡献。横截面上的分布剪应力 $\sigma_{xy}$ 对 $y$ 方向的力 $P$ 有贡献，如图 3.6 所示。因此，在任意 $x$ 处，我们有

$$\sum F_x = 0: \int_{-h/2}^{h/2} \sigma_{xx} dy = 0$$

$$\sum F_y = 0: \int_{-h/2}^{h/2} \sigma_{xy} dy + P + \int_{x}^{L} (q + \rho g h) dt = 0 \quad (3.16)$$

$$\sum M_z = 0: \int_{-h/2}^{h/2} \sigma_{xx} y dy + P(L - x) + M + \int_{x}^{L} (q + \rho g h) t dt = 0$$

注意，压力和体力必须包含在这些力边界条件（FBCs）中，如上述方程所示。我们需要沿 $x$ 在区间 $(x, L)$ 上进行积分，其中使用积分变量 $t$ [2]。这些方程可以

通常，它会是 $x$ 的函数。在我们的问题中，第二个方程显然是关于 $x$ 的线性方程。因此，我们需要所有关于单项式 $x^1$ 和 $x^0$ 的系数表达式都为零。我们应该使用上一章开发的 `gr.getExprs()` 来形成所有这些表达式。这给了我们另一组三个条件，这恰好是确定剩余三个常数所需的数量。代码片段如下：

```python
# Integral equilibrium equations on cross-section at x:
t = sp.symbols('t')                     # variable for integration only
pt = (q + ρg*h).subs(x, x+t)
Int = sp.integrate
interval_y = (y, -h/2, h/2)
interval_x = (t, 0, L-x)
FBC_ΣFx = Int(σxx,   interval_y).simplify() - 0
FBC_ΣFy = (-Int(σxy, interval_y) + Int(pt,  interval_x) + P ).simplify()
FBC_ΣMz = (Int(σxx*y,interval_y) + Int(pt*t,interval_x) \
                                + P*(L-x) - M).expand()
#display(Math(f"\text{{Integral equilibrium on cross-section at $x$:\n#             }} {Latex(FBC_ΣFx)}; {Latex(FBC_ΣFy)}; {Latex(FBC_ΣMz)}"))

FBC_exprs = gr.getExprs([FBC_ΣFx, FBC_ΣFy, FBC_ΣMz], x, 1)
sln_FBC = sp.solve(FBC_exprs, cs)
if len(sln_FBC)==0: print("Alert: no solution is found!")

sln_cs = {**sln_DBC, **sln_SBC, **sln_Equil, **sln_FBC}
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f" Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")
cs_final = {key: value.simplify() \
                    for key, value in sln_cs.items() if value != 0}
print(f" Number of nonzero constants = {len(cs_final)}")
#display(Math(f" \text{{ Nonzero constants}}= {Latex(cs_final)}"))
```

表达式总数 = 6
非零表达式数 = 4
当前 sln_cs 的长度 = 55；总常数 cs = 56
非零常数数量 = 35

我们已经成功找到了所有未知常数。对于这个悬臂梁问题，我们从总共 56 个常数开始：其中 35 个是非零的，其余为零。请注意，所有这些都是自动完成的，无需太多手动操作，这与应力方法有显著不同。这是因为位移法通常不使用任何不定积分，不定积分会引入额外的未知函数和常数。

## 3.4.7 应力的最终解

我们现在可以生成完整的解集。以下代码片段首先生成位移的最终公式，然后生成二维悬臂梁的应力公式：

```python
# Using the obtained constants to produce the displacement formulas:
u_final = ug.subs(sln_cs).simplify()
v_final = vg.subs(sln_cs).simplify()

# Using the obtained constants to produce the stress formulas:
σxx_final = σxxg.subs(sln_cs).simplify()
σyy_final = σyyg.subs(sln_cs).simplify()
σxy_final = σxyg.subs(sln_cs).simplify()
```

应力的公式相当冗长，并以以下统一形式表示：

$$\sigma_{ij} = M f_M + P f_P + \rho g f_g + q_0 f_{q0} + q_1 f_{q1} + q_2 f_{q2} \qquad (3.17)$$

其中 $M, P, \rho g, q_0, q_1, q_2$ 是定义作用在悬臂梁上的力的项，$i, j = x, y$，而 $f_k$ 是表示来自力项 $k$ 的贡献的函数。

所有这些贡献函数都使用以下代码片段对每个应力分量进行计算。由于表达式相当冗长和复杂，我们提供以下实用函数，根据这些力项的贡献对项进行分组并简化表达式：

```python
# Define symbolic variables for function of force contributors:
fM, fP, fg, fq0, fq1, fq2=sp.symbols("f_M, f_P, f_g, f_q0, f_q1, f_q2")

contributors = [ M,  P,  ρg,  q0,  q1,  q2]    # contributors to results
f_contributors=[fM, fP, fg, fq0, fq1, fq2]  # functions of contributors

# get the functions of contributors to σxx:
σxx_terms_ = reform_expr(σxx_final, contributors)
σxx_terms = list(zip(f_contributors, σxx_terms_))    # convert to tuple
display(Math(f"\text{{Contributions to $\sigma_{{xx}}$}}:"))
display(Math(f"\hspace{{0.1cm}} \small {latex(σxx_terms[:3])}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize {latex(σxx_terms[3:5])}"))
display(Math(r"\;\small {"+latex(σxx_terms[5]).replace('y^{2} -',\ \n    'y^{2} -\')+'}"))
```

$\sigma_{xx}$ 的贡献：

$$\left[\left(f_M, \frac{12y}{h^3}\right), \left(f_P, \frac{12y(-L+x)}{h^3}\right), \left(f_g, \frac{y(-30L^2+60Lx-3h^2-30x^2+20y^2)}{5h^2}\right)\right]$$
$$\left[\left(f_{q0}, \frac{y(-30L^2+60Lx-3h^2-30x^2+20y^2)}{5h^3}\right), \left(f_{q1}, \frac{y(-20L^3+30L^2x-3h^2x-10x^3+20xy^2)}{5h^3}\right)\right]$$
$$\left(f_{q2}, \frac{-25200L^4y+33600L^3xy+350h^5+261h^4y-4200h^3y^2-5040h^2x^2y-840h^2y^3-8400x^4y+33600x^2y^3-5040y^5}{8400h^3}\right)$$

一旦我们以这种方式对解进行分组，我们从这些结果中发现以下几点：

1. 应力的最高（组合）阶数为 4，由 $q_1$ 贡献，它是分布力 $q$ 中的二阶项。
2. 当分布力的阶数降低一阶时，应力的阶数也随之降低。对于点力 $M$ 和 $P$，它们的贡献是线性的。
3. 我们可以预期，如果分布力的阶数进一步增加，我们需要在求解过程的开始阶段增加近似位移时的单项式基函数的阶数。
4. $x$ 的阶数至少比 $y$ 的阶数低一阶。

```python
# Functions of contributors to σyy:
σyy_terms_ = reform_expr(σyy_final, contributors)
σyy_terms = list(zip(f_contributors, σyy_terms_))
display(Math(f"\text{{Contributions to $\sigma_{{yy}}$}}:"))
display(Math(f"\hspace{{0.5cm}}\small {latex(σyy_terms[:-2])}"))
display(Math(f"\hspace{{0.5cm}}\small {latex(σyy_terms[-2:])}"))
```

$\sigma_{yy}$ 的贡献：

$$\left[(f_M, 0), (f_P, 0), \left(f_g, \frac{y}{2} - \frac{2y^3}{h^2}\right), \left(f_{q0}, \frac{1}{2} + \frac{3y}{2h} - \frac{2y^3}{h^3}\right)\right]$$
$$\left[\left(f_{q1}, \frac{x\left(h^3+3 h^2 y-4 y^3\right)}{2 h^3}\right),\left(f_{q2}, \frac{h y}{40}+\frac{x^2}{2}+\frac{3 x^2 y}{2 h}-\frac{y^3}{5 h}-\frac{2 x^2 y^3}{h^3}+\frac{2 y^5}{5 h^3}\right)\right]$$

从这组 $\sigma_{yy}$ 的结果中，我们发现以下几点：

1. 只有 $y$ 方向的力对 $\sigma_{yy}$ 有贡献。
2. $x$ 的阶数至少比 $y$ 的阶数低两阶。

```python
# Functions of contributors to $\sigma_{xy}$:

σxy_terms_ = reform_expr(σxy_final, contributors)
σxy_terms = list(zip(f_contributors, σxy_terms_))
display(Math(f"\text{{Contributions to $\sigma_{{xy}}$}}:"))
display(Math(f"\hspace{{0.1cm}}\scriptsize{{latex(σxy_terms[:4])}}"))
display(Math(f"\hspace{{0.1cm}}\small{{latex(σxy_terms[4])}}"))
display(Math(f"\hspace{{0.1cm}}\small{{latex(σxy_terms[5])}}"))
```

$\sigma_{xy}$ 的贡献：

$$\left[\left(f_M, 0\right),\left(f_P, \frac{3}{2 h}-\frac{6 y^2}{h^3}\right),\left(f_g, \frac{3 L}{2}-\frac{6 L y^2}{h^2}-\frac{3 x}{2}+\frac{6 x y^2}{h^2}\right),\left(f_{q0}, \frac{3\left(L h^2-4 L y^2-h^2 x+4 x y^2\right)}{2 h^3}\right)\right]$$
$$\left(f_{q1}, \frac{60 L^2 h^2-240 L^2 y^2-h^4-60 h^2 x^2+24 h^2 y^2+240 x^2 y^2-80 y^4}{80 h^3}\right)$$
$$\left(f_{q2}, \frac{20 L^3 h^2-80 L^3 y^2-h^4 x-20 h^2 x^3+24 h^2 x y^2+80 x^3 y^2-80 x y^4}{40 h^3}\right)$$

从这组 $\sigma_{xy}$ 的结果中，我们发现以下几点：

1. 弯矩对剪应力 $\sigma_{xy}$ 没有贡献。
2. 其他发现与 $\sigma_{xx}$ 的情况大体相似。

让我们在 Python 中明确地重新定义这些应力解，以便将来使用，无需重新运行上面的代码。如果需要，读者也可以简单地将这些公式复制到他们的代码中。

```python
# The obtained stress formulas for are defined in Python for future use:
#print("σxx_terms_ =", σxx_terms_, "\n")
#print("σyy_terms_ =", σyy_terms_, "\n"); print("σxy_terms_ =", σxy_terms_)
σxx_terms_ = [12*y/h**3, 12*y*(-L+x)/h**3,
              y*(-30*L**2+60*L*x-3*h**2-30*x**2+20*y**2)/(5*h**2),
              y*(-30*L**2+60*L*x-3*h**2-30*x**2+20*y**2)/(5*h**3),
              y*(-20*L**3+30*L**2*x-3*h**2*x-10*x**3+20*x*y**2)/(5*h**3)),
              (-25200*L**4*y+33600*L**3*x*y+350*h**5+261*h**4*y-
              4200*h**3*y**2-5040*h**2*x**2*y-840*h**2*y**3-8400*x**4*y+
              33600*x**2*y**3-5040*y**5)/(8400*h**3)]
σxx_ = sp.Matrix(contributors).T @ sp.Matrix(σxx_terms_)
#display(Math(f"\text{{ The final expression for $σ_{{xx}}$}}=\n#                                                  \small{{latex(σxx_ )}}"))
σyy_terms_ = [0, 0, y/2-2*y**3/h**2, 1/2+3*y/(2*h)-2*y**3/h**3,
              x*(h**3+3*h**2*y-4*y**3)/(2*h**3), h*y/40+x**2/2+
              3*x**2*y/(2*h)-y**3/(5*h)-2*x**2*y**3/h**3+2*y**5/(5*h**3)]
σyy_ = sp.Matrix(contributors).T @ sp.Matrix(σyy_terms_)
#display(Math(f"\text{{ The final expression for $σ_{{yy}}$}}=\n#                                                  \small{{latex(σyy_ )}}"))
σxy_terms_ = [0, 3/(2*h)-6*y**2/h**3, 3*L/2-6*L*y**2/h**2-3*x/2+
              6*x*y**2/h**2, 3*(L*h**2-4*L*y**2-h**2*x+4*x*y**2)/(2*h**3),
              (60*L**2*h**2-240*L**2*y**2-h**4-60*h**2*x**2+24*h**2*y**2+
              240*x**2*y**2-80*y**4)/(80*h**3),
              (20*L**3*h**2-80*L**3*y**2-h**4*x-20*h**2*x**3+
              24*h**2*x*y**2+80*x**3*y**2-80*x*y**4)/(40*h**3)]
σxy_ = sp.Matrix(contributors).T @ sp.Matrix(σxy_terms_)
#display(Math(f"\text{{ The final expression for $σ_{{xy}}$}}=\n#                                                  \small{{latex(σxy_ )}}"))
```

## 3.4.8 位移的最终解

以下代码单元生成二维悬臂梁的位移公式。位移表达式被重写为以下统一形式：

$$u \text{ or } v = M f_M + P f_P + \rho g f_g + q_0 f_{q0} + q_1 f_{q1} + q_2 f_{q2} \quad (3.18)$$

其中 $f_k$ 是来自力项 $k$ 的贡献的函数。所有这些贡献函数都使用以下代码片段对每个位移分量分别进行计算。首先，对于位移分量 $u$：

```python
# Using the obtained constants produce the displacement formulas, u:
u_final = ug.subs(sln_cs).simplify()    # u
u_terms_ = reform_expr(u_final, contributors)
u_terms = list(zip(f_contributors, u_terms_))
```

$u$ 的贡献函数：

$$\left[\left(f_M, \frac{6xy}{Gh^3(\nu + 1)}\right), \left(f_P, \frac{y(-12Lx + 3h^2\nu + 3h^2 + 6x^2 - 2y^2\nu - 4y^2)}{2Gh^3(\nu + 1)}\right)\right]$$

$$\left(f_g, \frac{y\left(-60L^2x + 30Lh^2\nu + 30Lh^2 + 60Lx^2 - 20Ly^2\nu - 40Ly^2 - 5h^2x\nu - 6h^2x - 20x^3 + 20xy^2\nu + 40xy^2\right)}{20Gh^3(\nu + 1)}\right)$$

$$\left(f_{q0}, \frac{-60L^2xy + 30Lh^2y\nu + 30Lh^2y + 60Lx^2y - 20Ly^3\nu - 40Ly^3 - 5h^3x\nu - 15h^2xy\nu - 6h^2xy - 20x^3y + 20xy^3\nu + 40xy^3}{20Gh^3(\nu + 1)}\right)$$

$$\left(f_{q1}, \frac{-160L^3xy + 60L^2h^2y\nu + 60L^2h^2y + 120L^2x^2y - 40L^2y^3\nu - 80L^2y^3 - h^4y\nu - h^4y - 10h^3x^2\nu - 10h^3y^2 - 30h^2x^2y\nu - 12h^2x^2y + 4h^2y^3\nu - 2h^2y^3 - 20x^4y + 40x^2y^3\nu + 80x^2y^3 - 8y^5\nu - 12y^5}{80Gh^3(\nu + 1)}\right)$$

$$\left(f_{q2}, \frac{-25200L^4xy + 8400L^3h^2y\nu + 8400L^3h^2y + 16800L^3x^2y - 5600L^3y^3\nu - 11200L^3y^3 + 350h^5x - 210h^4xy\nu + 261h^4xy - 1400h^3x^3\nu - 4200h^3xy^2 - 4200h^2x^3y\nu - 1680h^2x^3y + 1680h^2xy^3\nu - 840h^2xy^3 - 1680x^5y + 5600x^3y^3\nu + 11200x^3y^3 - 3360xy^5\nu - 5040xy^5}{16800Gh^3(\nu + 1)}\right)$$

基于Python的固体力学：笛卡尔坐标系

$v$ 的贡献函数：

$$\left[\left(f_M, \frac{3\left(-x^2 - y^2 \nu\right)}{G h^3 (\nu + 1)}\right), \left(f_P, \frac{3 L x^2 + 3 L y^2 \nu - x^3 - 3 x y^2 \nu}{G h^3 (\nu + 1)}\right)\right]$$

$$\left(f_g, \frac{60 L^2 x^2 + 60 L^2 y^2 \nu - 40 L x^3 - 120 L x y^2 \nu - 25 h^2 x^2 \nu - 24 h^2 x^2 + 6 h^2 y^2 \nu + 5 h^2 y^2 + 10 x^4 + 60 x^2 y^2 \nu - 20 y^4 \nu - 10 y^4}{40 G h^2 (\nu + 1)}\right)$$

$$\left(f_{q0}, \frac{60 L^2 x^2 + 60 L^2 y^2 \nu - 40 L x^3 - 120 L x y^2 \nu + 10 h^3 y - 15 h^2 x^2 \nu - 24 h^2 x^2 + 6 h^2 y^2 \nu + 15 h^2 y^2 + 10 x^4 + 60 x^2 y^2 \nu - 20 y^4 \nu - 10 y^4}{40 G h^3 (\nu + 1)}\right)$$

$$\left(f_{q1}, \frac{40 L^3 x^2 + 40 L^3 y^2 \nu - 20 L^2 x^3 - 60 L^2 x y^2 \nu + 10 h^3 x y - 5 h^2 x^3 \nu - 8 h^2 x^3 + 6 h^2 x y^2 \nu + 15 h^2 x y^2 + 2 x^5 + 20 x^3 y^2 \nu - 20 x y^4 \nu - 10 x y^4}{40 G h^3 (\nu + 1)}\right)$$

$$\left(f_{q2}, \frac{25200 L^4 x^2 + 25200 L^4 y^2 \nu - 11200 L^3 x^3 - 33600 L^3 x y^2 \nu - 700 h^5 y \nu - 210 h^4 x^2 \nu - 681 h^4 x^2 - 261 h^4 y^2 \nu + 210 h^4 y^2 + 8400 h^3 x^2 y + 2800 h^3 y^3 \nu - 2100 h^2 x^4 \nu - 3360 h^2 x^4 + 5040 h^2 x^2 y^2 \nu + 12600 h^2 x^2 y^2 + 420 h^2 y^4 \nu - 840 h^2 y^4 + 560 x^6 + 8400 x^4 y^2 \nu - 16800 x^2 y^4 \nu - 8400 x^2 y^4 + 1680 y^6 \nu + 1120 y^6}{33600 G h^3 (\nu + 1)}\right)$$

## 3.4.9 位移的贡献项

位移的表达式要复杂和全面得多。仔细检查可以得出以下观察结果：

1.  在假设的表达式中，我们使用了完整的六阶单项式。虽然像 $x^6$ 这样的项已经消失，但单项式的组合阶数仍然是六。
2.  如果 $q_2 = 0$，意味着分布力是线性的，那么位移函数是五阶的，这对应于第2.9节研究的水坝问题。
3.  此外，如果 $q_1 = 0$，意味着分布力或体力是常数，那么位移函数是四阶的，这对应于第2.8节研究的简支悬臂梁问题。
4.  如果 $q_0 = 0$，意味着没有分布力，那么位移函数是三阶的，这对应于第2.7节研究的端部受载悬臂梁问题。
5.  最后，如果 $P = 0$，意味着只施加纯弯矩，那么位移函数是二阶的，这对应于第2.6节研究的悬臂梁问题。

我们的通用位移方法揭示了在矩形域中定义的二维固体力学问题在使用多项式基函数时的这些重要性质。如果分布力是三次的，很容易预测位移的阶数。

据作者所知，这是首次推导出多载荷悬臂梁问题中位移的封闭形式解。

## 3.4.10 结果验证

我们现在将通过从最终位移计算应力来验证结果。然后，我们可以将这些应力代入平衡方程，检查它们是否满足。由于位移最初是用未知常数假设的，并且所有这些常数都是使用应力的平衡和边界条件确定的，因此将确定的常数代回假设的位移中，可以重新计算应力。如果这些重新计算的应力仍然满足所有条件，那么我们的应力和位移解必定是正确的。代码片段如下：

平衡方程 1 = 0 吗？ True

平衡方程 2 = 0 吗？ True

底面的应力边界条件：$(q_0 + q_1x + q_2x^2, 0)$

顶面的应力边界条件：$(0, 0)$

任意截面的力边界条件：$(0, 0, 0)$

$x = L$ 处的力边界条件：$(0, P, M)$

得到的结果都是正确的。读者可以进一步验证位移边界条件。请注意，我们不需要检查相容方程，因为我们的方法是基于位移的，因此总是确保相容性。如果需要，读者可以进一步探索这一点。

## 3.4.11 特殊位置处的解

让我们检查特殊位置处的解。首先，在 $x = L$ 处：

```python
# Stresses on the cross-section at x=L:
sxx_xL_terms = reform_expr(sxx_final.subs(x,L), contributors)
sxx_xL_terms = list(zip(f_contributors, sxx_xL_terms))
display(Math(f"\text{{Contributor functions for $\sigma_{xx}$ \nat $x=L$:}}"))
display(Math(f"\hspace{{0cm}} \scriptsize {latex(sxx_xL_terms[:4])}"))
display(Math(f"\hspace{{0cm}} \scriptsize {latex(sxx_xL_terms[4:])}"))

sxy_xL = sxy_final.subs(x,L).simplify().collect(q1).collect(q2).collect(P).collect(L)
display(Math(f"\text{{ At $x=L$: }}"))
display(Math(f"\text{{ $\sigma_{xy}$}}=\small {latex(sxy_xL)}"))
```

在 $x = L$ 处，$\sigma_{xx}$ 的贡献函数为：

$\left[\left(f_M, \frac{12y}{h^3}\right), (f_P, 0), \left(f_g, -\frac{3y}{5} + \frac{4y^3}{h^2}\right), \left(f_{q0}, -\frac{3y}{5h} + \frac{4y^3}{h^3}\right)\right]$

$\left[\left(f_{q1}, \frac{Ly(-3h^2 + 20y^2)}{5h^3}\right), \left(f_{q2}, -\frac{3L^2y}{5h} + \frac{4L^2y^3}{h^3} + \frac{h^2}{24} + \frac{87hy}{2800} - \frac{y^2}{2} - \frac{y^3}{10h} - \frac{3y^5}{5h^3}\right)\right]$

在 $x = L$ 处：

$\sigma_{xy} = \frac{Lq_2(-2h^4 + 48h^2y^2 - 160y^4) + P(120h^2 - 480y^2) + q_1(-h^4 + 24h^2y^2 - 80y^4)}{80h^3}$

我们发现，横截面上的正应力 $\sigma_{xx}$ 是 $y$ 的五次函数，而一维细梁理论预测的是线性分布。横截面上的剪应力 $\sigma_{xy}$ 是 $y$ 的四次函数，而一维细梁理论预测的是二次分布。剪应力 $\sigma_{xy}$ 在横截面上的积分结果为 $P$。

让我们计算 $y = 0$ 处的应力解：

```python
# Stresses along the axial-axis, y=0:
display(Math(f"\text{{ $\sigma_{{xx,y=0}}$}}=\n\small{latex(σxx_final.subs(y, 0).simplify())}"))
display(Math(f"\text{{ $\sigma_{{yy,y=0}}$}}=\n\small{latex(σyy_final.subs(y, 0).simplify())}"))

σxy_y0= σxy_final.subs(y, 0).simplify().collect(q0).collect(q1).collect(q2).collect(ρg).collect(h).collect(120*(L-x)).collect(120)
display(Math(f"\text{{ $\sigma_{{xy,y=0}}$}}=\small {latex(σxy_y0)}"))
```

$$\sigma_{xx,y=0} = \frac{h^2 q_2}{24}$$

$$\sigma_{yy,y=0} = \frac{q_0}{2} + \frac{q_1 x}{2} + \frac{q_2 x^2}{2}$$

$$\sigma_{xy,y=0} = \frac{120P + q_1 \left(60L^2 - h^2 - 60x^2\right) + q_2 \left(40L^3 - 2h^2x - 40x^3\right) + 120 \left(L - x\right) \left(h \rho g + q_0\right)}{80h}$$

我们观察到，沿轴向的正应力 $\sigma_{xx}$ 并不为零，而是相对于 $x$ 保持恒定。力项 $q_2$ 有贡献。正应力 $\sigma_{yy}$ 随 $x$ 呈二次变化，以响应沿底边的分布力。剪应力 $\sigma_{xy}$ 随 $x$ 呈三次变化，同样响应沿底边的分布力。项 $1.5P/h$（$\sigma_{xy,y=0}$ 中的第一项）与一维细梁理论给出的值相符。换句话说，如果分布力为零，则沿梁轴的应力与一维细梁理论预测的应力相同。

```python
# Displacements along the axial axis, y=0:
display(Math(f"\text{{ $u_{{y=0}}$}}=\n\small {latex(u_final.subs(y, 0).simplify())}"))

v0_terms = reform_expr(v_final.subs(y, 0), contributors)
v0_terms = list(zip(f_contributors, v0_terms))
display(Math(f"\text{{Contributor to $v_{{y=0}}$}}:"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(v0_terms[:3])}}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(v0_terms[3:5])}}"))
display(Math(f"\hspace{{0.1cm}} \small {latex(v0_terms[5])}"))
```

$$u_{y=0} = \frac{x \left(h^2 q_2 - 12 q_0 \nu - 6 q_1 x \nu - 4 q_2 x^2 \nu\right)}{48 G (\nu + 1)}$$

$v_{y=0}$ 的贡献项：

$\left[\left(f_M, -\frac{3x^2}{Gh^3(\nu+1)}\right), \left(f_P, \frac{x^2(3L-x)}{Gh^3(\nu+1)}\right), \left(f_g, \frac{x^2(60L^2-40Lx-25h^2\nu-24h^2+10x^2)}{40Gh^2(\nu+1)}\right)\right]$

$\left[\left(f_{q0}, \frac{x^2(60L^2-40Lx-15h^2\nu-24h^2+10x^2)}{40Gh^3(\nu+1)}\right), \left(f_{q1}, \frac{x^2\left(L^3-\frac{L^2x}{2}-\frac{h^2x\nu}{8}-\frac{h^2x}{5}+\frac{x^3}{20}\right)}{Gh^3(\nu+1)}\right)\right]$

$\left(f_{q2}, \frac{x^2(25200L^4-11200L^3x-210h^4\nu-681h^4-2100h^2x^2\nu-3360h^2x^2+560x^4)}{33600Gh^3(\nu+1)}\right)$

注意，由 $M$ 和 $P$ 贡献的项与一维细梁理论给出的项相同。

```python
# Displacements at the root edge, x=0. Component u:
u0_terms = reform_expr(u_final.subs(x, 0), contributors)
u0_terms = list(zip(f_contributors, u0_terms))
display(Math(f"\text{{Contributor to $u_{{x=0}}$}}:"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(u0_terms[:3])}}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(u0_terms[3:6:2])}}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(u0_terms[4])}}"))
```

$u_{x=0}$ 的贡献项：

$\left[(f_M, 0), \left(f_P, \frac{y(3h^2\nu+3h^2-2y^2\nu-4y^2)}{2Gh^3(\nu+1)}\right), \left(f_g, \frac{Ly(3h^2\nu+3h^2-2y^2\nu-4y^2)}{2Gh^2(\nu+1)}\right)\right]$

$\left[\left(f_{q0}, \frac{Ly(3h^2\nu+3h^2-2y^2\nu-4y^2)}{2Gh^3(\nu+1)}\right), \left(f_{q2}, \frac{L^3y(3h^2\nu+3h^2-2y^2\nu-4y^2)}{6Gh^3(\nu+1)}\right)\right]$

$\left( f_{q1}, \frac{y(60L^2h^2\nu + 60L^2h^2 - 40L^2y^2\nu - 80L^2y^2 - h^4\nu - h^4 - 10h^3y + 4h^2y^2\nu - 2h^2y^2 - 8y^4\nu - 12y^4)}{80Gh^3(\nu + 1)} \right)$

```python
# Displacement component v:
v0_terms = reform_expr(v_final.subs(x, 0), contributors)
v0_terms = list(zip(f_contributors, v0_terms))
display(Math(f"\text{{Contributor to $v_{{x=0}}$}}:"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(v0_terms[:3])}}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(v0_terms[3:5])}}"))
display(Math(f"\hspace{{0.1cm}} \scriptsize{{latex(v0_terms[5])}}"))
```

$v_{x=0}$ 的贡献项：

$$\left[ \left( f_M, -\frac{3y^2\nu}{Gh^3(\nu + 1)} \right), \left( f_P, \frac{3Ly^2\nu}{Gh^3(\nu + 1)} \right), \left( f_g, \frac{y^2 \cdot (60L^2\nu + 6h^2\nu + 5h^2 - 20y^2\nu - 10y^2)}{40Gh^2(\nu + 1)} \right) \right]$$

$$\left[ \left( f_{q0}, \frac{y(60L^2y\nu + 10h^3 + 6h^2y\nu + 15h^2y - 20y^3\nu - 10y^3)}{40Gh^3(\nu + 1)} \right), \left( f_{q1}, \frac{L^3y^2\nu}{Gh^3(\nu + 1)} \right) \right]$$

$$\left( f_{q2}, \frac{y(25200L^4y\nu - 700h^5\nu - 261h^4y\nu + 210h^4y + 2800h^3y^2\nu + 420h^2y^3\nu - 840h^2y^3 + 1680y^5\nu + 1120y^5)}{33600Gh^3(\nu + 1)} \right)$$

当使用解来验证数值模型时，悬臂梁根部的位移分布非常有用。这些位移可以用作位移边界条件（DBC），而左边缘的应力可以用作数值模型中的外部载荷，从而可以比较应力结果 [4]。

位移表达式太长。读者运行本节中的代码来获得这些公式会更容易。

## 3.5 复习题

1.  求解第 2.5 节研究的半空间问题，假设它是平面应力问题，并且在 $y = d$ 处位移设为零。
2.  求解第 2.6 节研究的纯弯曲问题，假设点 ($y = 0, x = 0$) 处的位移满足以下条件：
    $$u = 0; \quad v = 0; \quad \frac{\partial v}{\partial x} = 0 \qquad (3.19)$$
3.  求解第 2.8 节研究的简支梁问题，使用那里给出的所有条件，包括相同的位移条件。
4.  求解第 2.9 节研究的水坝问题，使用那里给出的所有条件，包括相同的位移条件。

## 3.6 总结性评述

本章详细讨论了求解在笛卡尔坐标系中定义的二维固体力学问题的位移法。我们求解了多个问题，提供了应力、应变和位移的完整解集。我们以以下评述结束本章：

1.  基本求解策略是将位移作为主要未知函数，并假设它们是单项式的线性组合。然后，可以利用微分平衡方程以及各种类型的边界条件——位移边界条件（DBC）、应力边界条件（SBC）和力边界条件（FBC）——来确定这些未知常数。
2.  我们的位移法中的操作涉及微分、定积分和代数运算。因此，对于可以找到合适基函数集的问题，该方法总是可行、直接且强大的。
3.  为此类问题提供了一组 Python 脚本，以自动求解它们。

请注意，施加各种类型边界条件——DBC、SBC 和 FBC——的顺序可以根据方便性而变化。此外，微分平衡方程也可以使用。关键是确保所有这些条件都得到满足。

还请注意，如果需要，二维固体的刚体运动总是可以添加到位移解中。公式如下：
$$u_0 = a - by; \quad v_0 = c - bx \qquad (3.20)$$

其中 $u_0$ 和 $v_0$ 是刚体位移的两个分量，$a$、$b$ 和 $c$ 是三个任意常数，代表三种刚体运动。利用应变-位移关系，可以很容易地确认这些位移不会对应变产生贡献，因此也不会对应力解产生影响。它们只影响测量位移的参考系。

下一章将介绍三维问题的应力方法。

## 参考文献

- [1] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [2] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [3] Z.L. Xu, *Elasticity*, Vol. 1 & 2, People's Publisher, China, 1979.
- [4] G.R. Liu and T.T. Nguyen, *Smoothed Finite Element Methods*, Taylor & Francis Group, New York, 2010.

## 第4章

## 三维固体的应力方法

```python
# 将光标置于此单元格，然后按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 更改为您系统中的目录

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者的模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载它

from continuum_mechanics.solids import sym_grad
init_printing(use_unicode=True) # 用于类似 LaTeX 质量的打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

本章讨论在笛卡尔坐标系中使用应力方法解决三维（3D）固体力学问题。如第2章所述，典型的应力方法将应力作为主要变量，并试图首先找到这些变量的解。它通常使用应力函数，其微分给出应力分量。本章将这种应力方法扩展到三维固体，所谓的**流函数**，也称为应力函数，在推导过程中经常使用。本章的撰写参考了文献 [1–4]。

### 4.1 三维固体的基本方程

让我们列出求解所需的基本方程和条件。这些方程的推导可以在文献 [5] 中找到。我们直接使用这些方程，仅考虑静态情况。

#### 4.1.1 平衡方程

以应力表示

用指标符号表示，平衡方程可以用应力张量简洁地写为

$$\sigma_{ji,j} + b_i = 0 \quad \in \Omega \qquad (4.1)$$

其中 $\sigma_{ij}$ 是应力张量，有六个分量 $\sigma_{ij}(i, j = x, y, z)$，每个分量**表示**在 $i$ 平面上沿 $j$ 方向的应力分量。应力张量是对称的，$\sigma_{ij} = \sigma_{ji}$。项 $\sigma_{ji,j}$ 是 $\frac{\partial \sigma_{ij}}{\partial x_j}$ 的简写，$b_i(i = x, y, z)$ 是第 $i$ 个体力分量。显式地，方程 (4.1) 可以写为

$$\begin{aligned} \frac{\partial \sigma_{xx}}{\partial x} + \frac{\partial \sigma_{yx}}{\partial y} + \frac{\partial \sigma_{zx}}{\partial z} + b_x &= 0 \\ \frac{\partial \sigma_{xy}}{\partial x} + \frac{\partial \sigma_{yy}}{\partial y} + \frac{\partial \sigma_{zy}}{\partial z} + b_y &= 0 \qquad (4.2) \\ \frac{\partial \sigma_{xz}}{\partial x} + \frac{\partial \sigma_{yz}}{\partial y} + \frac{\partial \sigma_{zz}}{\partial z} + b_z &= 0 \end{aligned}$$

方程 (4.1) 和 (4.2) 构成了一组关于应力的三个一阶偏微分方程（PDEs）。它被称为受外部体力作用的三维固体的平衡方程，这些体力可以是坐标的函数。这些偏微分方程中的未知量是应力，共有**六个**。

#### 4.1.2 本构方程

假设应变分量 $\varepsilon_{ij}$ 已知，应力分量 $\sigma_{ij}$ 可以使用（参见文献 [5] 第5章）计算

$$\sigma_{ij} = 2G\varepsilon_{ij} + \lambda\delta_{ij}e \qquad (4.3)$$

其中 $G$ 是剪切模量，$\lambda$ 是材料的拉梅常数，$\delta_{ij}$ 是克罗内克 delta 符号。项 $e$ 表示**位移矢量的散度**，也称为**体积应变**或**应变张量的迹**。它由下式给出

$$e = \frac{\partial u_x}{\partial x} + \frac{\partial u_y}{\partial y} + \frac{\partial u_z}{\partial z} = \varepsilon_{xx} + \varepsilon_{yy} + \varepsilon_{zz} = \varepsilon_{kk} \qquad (4.4)$$

其中 $u_i(x, y, z) (i = x, y, z)$ 是位移分量，通常写为 $u(x, y, z)$、$v(x, y, z)$ 和 $w(x, y, z)$。

显式展开方程 (4.3)，我们得到

$$\sigma_{xx} = \frac{E}{(1+\nu)(1-2\nu)} [(1-\nu)\varepsilon_{xx} + \nu(\varepsilon_{yy} + \varepsilon_{zz})]$$

$$\sigma_{yy} = \frac{E}{(1+\nu)(1-2\nu)} [(1-\nu)\varepsilon_{yy} + \nu(\varepsilon_{xx} + \varepsilon_{zz})]$$

$$\sigma_{zz} = \frac{E}{(1+\nu)(1-2\nu)} [(1-\nu)\varepsilon_{zz} + \nu(\varepsilon_{xx} + \varepsilon_{yy})]$$

$$\sigma_{yz} = \frac{E}{(1+\nu)}\varepsilon_{yz}; \quad \sigma_{xz} = \frac{E}{(1+\nu)}\varepsilon_{xz}; \quad \sigma_{xy} = \frac{E}{(1+\nu)}\varepsilon_{xy}$$

(4.5)

其中 $E$ 是杨氏模量，$\nu$ 是泊松比，它们与剪切模量的关系为 $G = \frac{E}{2(1+\nu)}$，与拉梅常数的关系为 $\lambda = \frac{E\nu}{(1-2\nu)(1+\nu)}$。

本构方程也可以写成逆形式（参见文献 [5] 第5.13节）

$$\varepsilon_{ij} = \frac{1}{2G}\sigma_{ij} - \frac{\lambda\delta_{ij}}{2G(2G+3\lambda)}\sigma_{kk} = \frac{1}{2G}\sigma_{ij} - \frac{\nu}{E}\delta_{ij}\sigma_{kk}$$

(4.6)

其中 $\sigma_{kk} = \sigma_{xx} + \sigma_{yy} + \sigma_{zz}$ 是应力张量的迹。以下代码片段进一步简化了方程 (4.6)：

```python
E, v, oxx, oyy, ozz = symbols("E, v, \sigma_{xx}, \sigma_{yy}, \sigma_{zz} ")

\lambda = E*v/((1+v)*(1-2*v))
G = E/(2*(1+v))
un_E = \lambda/(2*G*(2*G+3*\lambda)).simplify()
display(Math(f"\small \frac{{\lambda}}{{2G(2G+3\lambda)}} = {latex(un_E)}"))

exx = (oxx/(2*G) - un_E*(oxx+oyy+ozz)).simplify()
eyy = (oyy/(2*G) - un_E*(oxx+oyy+ozz)).simplify()
ezz = (ozz/(2*G) - un_E*(oxx+oyy+ozz)).simplify()
display(Math(f" \text{{$(\varepsilon_{{xx}},\varepsilon_{{yy}},\varepsilon_{{zz}})$}}=\ 
\small {latex((exx, eyy, ezz))}"))
```

$$\frac{\lambda}{2G(2G+3\lambda)} = -\frac{\nu(2\nu-1)}{E(1-2\nu)}$$

$$(\varepsilon_{xx}, \varepsilon_{yy}, \varepsilon_{zz})$$

$$= \left( \frac{-\nu\sigma_{yy} - \nu\sigma_{zz} + \sigma_{xx}}{E}, \frac{-\nu\sigma_{xx} - \nu\sigma_{zz} + \sigma_{yy}}{E}, \frac{-\nu\sigma_{xx} - \nu\sigma_{yy} + \sigma_{zz}}{E} \right)$$

因此，方程 (4.6) 可以显式地重写为

$$\varepsilon_{xx} = \frac{1}{E} [\sigma_{xx} - \nu(\sigma_{yy} + \sigma_{zz})]$$

$$\varepsilon_{yy} = \frac{1}{E} [\sigma_{yy} - \nu(\sigma_{xx} + \sigma_{zz})]$$

$$\varepsilon_{zz} = \frac{1}{E} [\sigma_{zz} - \nu(\sigma_{xx} + \sigma_{yy})]$$

$$\varepsilon_{yz} = \frac{1}{2G} \sigma_{yz} = \frac{1+\nu}{E} \sigma_{yz}$$

$$\varepsilon_{xz} = \frac{1}{2G} \sigma_{xz} = \frac{1+\nu}{E} \sigma_{xz}$$

$$\varepsilon_{xy} = \frac{1}{2G} \sigma_{xy} = \frac{1+\nu}{E} \sigma_{xy}$$

(4.7)

这个方程清楚地显示了杨氏模量和泊松比的作用。剪切模量、杨氏模量和泊松比之间关系的证明可以在文献 [5] 第5.15.10节中找到。

#### 4.1.3 应变-位移关系

方程 (4.3) 中的应变是从位移梯度的对称部分获得的。它们可以简单地表示为 [5]

$$\varepsilon_{ij} = \frac{1}{2} \left( \frac{\partial u_i}{\partial x_j} + \frac{\partial u_j}{\partial x_i} \right)$$

(4.8)

矩阵形式的显式应变-位移关系如下所示：

$$\begin{bmatrix} \varepsilon_{xx} & \varepsilon_{xy} & \varepsilon_{xz} \\ \varepsilon_{yx} & \varepsilon_{yy} & \varepsilon_{yz} \\ \varepsilon_{zx} & \varepsilon_{zy} & \varepsilon_{zz} \end{bmatrix} = \frac{1}{2} \begin{bmatrix} 2\frac{\partial u_x}{\partial x} & \frac{\partial u_x}{\partial y} + \frac{\partial u_y}{\partial x} & \frac{\partial u_x}{\partial z} + \frac{\partial u_z}{\partial x} \\ \frac{\partial u_x}{\partial y} + \frac{\partial u_y}{\partial x} & 2\frac{\partial u_y}{\partial y} & \frac{\partial u_y}{\partial z} + \frac{\partial u_z}{\partial y} \\ \frac{\partial u_x}{\partial z} + \frac{\partial u_z}{\partial x} & \frac{\partial u_y}{\partial z} + \frac{\partial u_z}{\partial y} & 2\frac{\partial u_z}{\partial z} \end{bmatrix}$$

(4.9)

如清楚所示，应变张量也是对称的。

## 4.1.4 相容方程

对于三维问题，存在三个位移分量，但我们有六个应变-位移关系方程，如式 (4.9) 所示。因此，这些应变分量也必须是相容的。这些相容方程可以按照与二维情况类似的步骤推导出来，但总共有六个方程 [2, 5, 6]：

$$\frac{\partial^2 \varepsilon_{kl}}{\partial x_i \partial x_j} + \frac{\partial^2 \varepsilon_{ij}}{\partial x_k \partial x_l} = \frac{\partial^2 \varepsilon_{ik}}{\partial x_j \partial x_l} + \frac{\partial^2 \varepsilon_{jl}}{\partial x_i \partial x_k} \quad (4.10)$$

或简写为

$$\varepsilon_{kl,ij} + \varepsilon_{ij,kl} = \varepsilon_{ik,jl} + \varepsilon_{jl,ik} \quad (4.11)$$

或显式地写为

$$\begin{aligned} \frac{\partial^2 \varepsilon_{xx}}{\partial y^2} + \frac{\partial^2 \varepsilon_{yy}}{\partial x^2} &= 2 \frac{\partial^2 \varepsilon_{xy}}{\partial x \partial y} \\ \frac{\partial^2 \varepsilon_{xx}}{\partial z^2} + \frac{\partial^2 \varepsilon_{zz}}{\partial x^2} &= 2 \frac{\partial^2 \varepsilon_{xz}}{\partial x \partial z} \\ \frac{\partial^2 \varepsilon_{yy}}{\partial z^2} + \frac{\partial^2 \varepsilon_{zz}}{\partial y^2} &= 2 \frac{\partial^2 \varepsilon_{yz}}{\partial y \partial z} \\ \frac{\partial^2 \varepsilon_{xy}}{\partial z^2} + \frac{\partial^2 \varepsilon_{zz}}{\partial x \partial y} &= \frac{\partial^2 \varepsilon_{yz}}{\partial x \partial z} + \frac{\partial^2 \varepsilon_{xz}}{\partial y \partial z} \\ \frac{\partial^2 \varepsilon_{xz}}{\partial y^2} + \frac{\partial^2 \varepsilon_{yy}}{\partial x \partial z} &= \frac{\partial^2 \varepsilon_{xy}}{\partial y \partial z} + \frac{\partial^2 \varepsilon_{yz}}{\partial x \partial y} \\ \frac{\partial^2 \varepsilon_{yz}}{\partial x^2} + \frac{\partial^2 \varepsilon_{xx}}{\partial y \partial z} &= \frac{\partial^2 \varepsilon_{xz}}{\partial x \partial y} + \frac{\partial^2 \varepsilon_{xy}}{\partial x \partial z} \end{aligned} \quad (4.12)$$

必须满足这些相容方程，以确保位移解的存在性。由于这些方程涉及应变的二阶微分，如果应变场是线性的，则这些方程会自动满足。

利用本构方程，这些相容方程可以用应力来表示 [2]：

$$\nabla^2 \sigma_{ij} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial x_i \partial x_j} = -\frac{\nu}{1-\nu} \frac{\partial b_k}{\partial x_k} \delta_{ij} - \left( \frac{\partial b_i}{\partial x_j} + \frac{\partial b_j}{\partial x_i} \right) \quad (4.13)$$

其中 $\sigma_{kk}$ 是应力张量的迹。式 (4.13) 可以显式地写为

$$\nabla^2 \sigma_{xx} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial x^2} = -\frac{\nu}{1-\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} + \frac{\partial b_z}{\partial z} \right) - 2 \frac{\partial b_x}{\partial x}$$

$$\nabla^2 \sigma_{yy} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial y^2} = -\frac{\nu}{1-\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} + \frac{\partial b_z}{\partial z} \right) - 2 \frac{\partial b_y}{\partial y}$$

$$\nabla^2 \sigma_{zz} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial z^2} = -\frac{\nu}{1-\nu} \left( \frac{\partial b_x}{\partial x} + \frac{\partial b_y}{\partial y} + \frac{\partial b_z}{\partial z} \right) - 2 \frac{\partial b_z}{\partial z}$$

$$\nabla^2 \sigma_{xy} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial x \partial y} = -\left( \frac{\partial b_x}{\partial y} + \frac{\partial b_y}{\partial x} \right)$$

$$\nabla^2 \sigma_{xz} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial x \partial z} = -\left( \frac{\partial b_z}{\partial x} + \frac{\partial b_x}{\partial z} \right)$$

$$\nabla^2 \sigma_{yz} + \frac{1}{1+\nu} \frac{\partial^2 \sigma_{kk}}{\partial z \partial y} = -\left( \frac{\partial b_z}{\partial y} + \frac{\partial b_y}{\partial z} \right)$$

(4.14)

## 4.1.5 位移形式的平衡方程

将式 (4.8) 代入 (4.3)，然后代入 (4.13)，我们得到用位移表示的平衡方程：

$$Gu_{i,jj} + (G + \lambda)u_{j,ji} + b_i = \rho \ddot{u}_i$$

(4.15)

其中两个点表示对时间的二阶微分，$\rho \ddot{u}_i$ 是加速度（单位体积）。这仅在问题为动态时才需要。如果我们显式地写出式 (4.15)，它采取以下形式：

$$G \left[ \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2} \right) + \frac{1+\nu}{1-\nu} \left( \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 v}{\partial x \partial y} + \frac{\partial^2 w}{\partial x \partial z} \right) \right] + b_x = \rho \ddot{u}$$

$$G \left[ \left( \frac{\partial^2 v}{\partial x^2} + \frac{\partial^2 v}{\partial y^2} + \frac{\partial^2 v}{\partial z^2} \right) + \frac{1+\nu}{1-\nu} \left( \frac{\partial^2 u}{\partial x \partial y} + \frac{\partial^2 v}{\partial y^2} + \frac{\partial^2 w}{\partial y \partial z} \right) \right] + b_y = \rho \ddot{v}$$

$$G \left[ \left( \frac{\partial^2 w}{\partial x^2} + \frac{\partial^2 w}{\partial y^2} + \frac{\partial^2 w}{\partial z^2} \right) + \frac{1+\nu}{1-\nu} \left( \frac{\partial^2 u}{\partial x \partial z} + \frac{\partial^2 v}{\partial y \partial z} + \frac{\partial^2 w}{\partial z^2} \right) \right] + b_z = \rho \ddot{w}$$

(4.16)

这组方程也可以写为

$$G\nabla^2 u + (G + \lambda)\frac{\partial e}{\partial x} + b_x = \rho \ddot{u}$$
$$G\nabla^2 v + (G + \lambda)\frac{\partial e}{\partial y} + b_y = \rho \ddot{v}$$
$$G\nabla^2 w + (G + \lambda)\frac{\partial e}{\partial z} + b_z = \rho \ddot{w}$$
(4.17)

其中 $\nabla^2$ 是拉普拉斯算子。在三维中，它是

$$\nabla^2 = \frac{\partial^2}{\partial x_i \partial x_i} = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$$
(4.18)

式 (4.17) 可以用指标符号写成一个方程：

$$G \left( \nabla^2 u_i + \frac{1}{1 - 2\nu} \frac{\partial e}{\partial x_i} \right) + b_i = \rho \ddot{u}_i \quad \text{for } i = 1, 2, 3$$
(4.19)

或用矢量形式表示：

$$\mathbf{grad} \operatorname{div} \mathbf{u} + (1 - 2\nu)\nabla^2 \mathbf{u} + \frac{1 - 2\nu}{G} \mathbf{b} = \frac{\rho(1 - 2\nu)}{G} \ddot{\mathbf{u}}$$
(4.20)

其中 $\mathbf{u} = [u_x \ u_y \ u_z]^\top$ 是这些位移分量的矢量，$\mathbf{b} = [b_x \ b_y \ b_z]^\top$ 是体力分量的矢量。**Grad** 是梯度算子，div 是矢量的散度，其详细定义可在参考文献 [7] 中找到。式 (4.15)–(4.20) 是关于位移的二阶偏微分方程组。

从显式形式可以看出，式 (4.16) 确实是一组“庞大”的方程。求解位移的解析解是困难的。我们将在本章中针对一些问题进行求解。

## 4.1.6 应力-位移关系

将式 (4.9) 代入式 (4.3)，应力可以用位移表示为：

$$\sigma_{xx} = 2G \frac{\partial u_x}{\partial x} + \lambda e, \quad \sigma_{yy} = 2G \frac{\partial u_y}{\partial y} + \lambda e, \quad \sigma_{zz} = 2G \frac{\partial u_z}{\partial z} + \lambda e$$
$$\sigma_{zy} = 2G \left( \frac{\partial u_z}{\partial y} + \frac{\partial u_y}{\partial z} \right)$$
$$\sigma_{zx} = 2G \left( \frac{\partial u_z}{\partial x} + \frac{\partial u_x}{\partial z} \right)$$
$$\sigma_{xy} = 2G \left( \frac{\partial u_x}{\partial y} + \frac{\partial u_y}{\partial x} \right)$$
(4.21)

## 4.1.7 边界条件

平衡方程（无论是应力形式还是位移形式）控制着域内固体材料的力学行为。在涉及固体材料力学的实际工程问题中，域的边界上总是给定一些条件。通常，固体的边界条件主要有两种类型：位移边界条件（DBCs）和应力边界条件（SBCs）。因此，问题域 Ω 的边界 Γ 通常被分为两部分。一部分是位移给定的边界 Γ_u，另一部分是面力给定的边界 Γ_t。

通常，在边界上的每一点都精确满足应力边界条件可能很困难。因此，我们可以使用基于应力的边界曲面上的积分平衡条件。由于应力的积分结果是力，这类边界条件被称为力边界条件（FBCs），类似于第 2 章研究的二维问题。

### 4.1.7.1 位移边界条件

位移边界条件可以表示如下：

$$u_i = u_{\Gamma i} \quad \text{on } \Gamma_u \in \Gamma \qquad (4.22)$$

其中 $i = 1, 2, 3$，$u_{\Gamma i}$ 是边界 $\Gamma_u$ 上给定的位移 $u_i$，它可以为零，但不一定为零。

在某些情况下，我们可能指定边界部分上位移分量的导数：

$$\frac{\partial u_i}{\partial x_j} = \frac{\partial u_{\Gamma i}}{\partial x_j} \quad \text{on } \Gamma_u \in \Gamma \qquad (4.23)$$

其中 $j = 1, 2, 3$，$\frac{\partial u_{\Gamma i}}{\partial x_j}$ 是边界 $\Gamma_u$ 上给定的位移 $u_i$ 对 $x_j$ 的导数，它可以为零，但不一定为零。

### 4.1.7.2 应力边界条件

应力边界条件可以表示如下：

$$\sigma_{ij} n_j = t_{\Gamma j} \quad \text{on } \Gamma_t \in \Gamma \qquad (4.24)$$

其中 $n_j$ 是边界 $\Gamma_t$ 上某点处外法向单位矢量的第 $j$ 个分量，通常称为方向余弦。$t_{\Gamma j}$ 是边界 $\Gamma_t$ 上给定的面力 $t_j$，它可以为零，但不一定为零。

## 4.2 纯弯曲梁

方程 (4.24) 可以显式地写为

$$
\begin{aligned}
\sigma_{xx}n_1 + \sigma_{yx}n_2 + \sigma_{zx}n_3 &= t_{\Gamma 1} \\
\sigma_{xy}n_1 + \sigma_{yy}n_2 + \sigma_{zy}n_3 &= t_{\Gamma 2} \quad (4.25) \\
\sigma_{xz}n_1 + \sigma_{yz}n_2 + \sigma_{zz}n_3 &= t_{\Gamma 3}
\end{aligned}
$$

本章的任务是确定承受各种类型力的三维固体中应力和位移的解。我们选择使用应力法，推导出的解必须满足平衡方程、应力边界条件 (SBCs)、力边界条件 (FBCs)、位移边界条件 (DBCs) 和相容方程。其基本概念和步骤与第2章研究的二维问题所用的方法大体相似。

考虑一个具有均匀横截面的三维梁。它承受纯弯曲力矩，如图 4.1 所示。假设体力为零。我们的目标是在笛卡尔坐标系中获得梁内应力、应变和位移的解。

为方便起见，我们将坐标原点设在横截面的形心和梁长度的中点，$x$ 轴与通过梁各横截面形心的轴线对齐。关于 $z$ 轴的弯矩记为 $M_z$。我们还要求 $x-y$ 和 $x-z$ 平面是主平面，这意味着横截面的惯性积为零：$\int_A yz \, dA = 0$（参见参考文献 [5] 的第10章）。

### 4.2.1 纯弯曲三维梁中的应力

在应力法中，我们假设应力分量具有某种形式，然后确保这些假设的应力满足平衡方程、应力边界条件和应变相容方程。基于细梁理论（参见参考文献 [5] 的第8章），该问题的应力可以假设如下：

$$
\sigma_{xx} = \frac{M_z y}{I}
$$
$$
\sigma_{yy} = \sigma_{zz} = \sigma_{xz} = \sigma_{yz} = \sigma_{xy} = 0
$$

其中 $I = \int_A y^2 dA$ 是横截面的惯性矩，对于给定的梁是已知的。这种应力状态很简单，只有一个非零的正应力。显然，这组应力满足平衡方程 (4.2)。

在梁的圆周表面上，表面法向分量为 $n_1 = 0$，且所有 $j = 1, 2, 3$ 的外加应力 $t_{\Gamma j} = 0$。因此，方程 (4.25) 在圆周表面上的边界条件得到满足。

在梁的右端面上，$n_1 = 1$，$n_2 = n_3 = 0$，且 $t_{\Gamma 2} = t_{\Gamma 3} = 0$。因此，方程 (4.25) 的第二和第三个方程得到满足。方程 (4.25) 的第一个方程只能在积分意义上得到满足。

$$
\int_A \sigma_{xx} dA = \int_A t_{\Gamma 1} dA = 0 \quad (a)
$$
$$
\int_A \sigma_{xx} z dA = \int_A t_{\Gamma 1} z dA = 0 \quad (b)
$$
$$
\int_A \sigma_{xx} y dA = \int_A t_{\Gamma 1} y dA = M_z \quad (c)
$$

这些是力边界条件 (FBCs)。使用方程 (4.26) 给出的应力，方程 (4.27a) 要求

$$
\frac{M_z}{I} \int_A y dA = 0
$$

由于坐标原点设在横截面的形心，我们有 $\int_A y dA = 0$。因此，方程 (4.27a) 得到满足。

方程 (4.27b) 要求

$$
\frac{M_z}{I} \int_A y z dA = 0
$$

由于 $x-y$ 和 $x-z$ 平面是主平面，$\int_A yz dA = 0$，确保方程 (4.27b) 得到满足。

方程 (4.27c) 要求

$$
\frac{M_z}{I} \int_A y^2 dA = M_z \quad (4.30)
$$

这个方程也得到满足。可以对梁的左端面进行类似的分析。这证实了所有应力边界条件都得到满足。因此，方程 (4.26) 给出的应力解是正确的。

梁左端或右端 $\sigma_{xx}$ 的实际分布可能偏离方程 (4.26) 中的线性分布。在这种情况下，根据圣维南原理，应力解仅在远离端部的区域有效。

这个问题很直接，应力很容易确定。

### 4.2.2 纯弯曲三维梁中的应变

使用本构方程 (4.7) 和方程 (4.26) 给出的应力，应变可以写为

$$
\varepsilon_{xx} = \frac{M_z y}{EI}, \quad \varepsilon_{yy} = -\frac{\nu M_z y}{EI}, \quad \varepsilon_{zz} = -\frac{\nu M_z y}{EI} \quad (4.31)
$$
$$
\varepsilon_{xz} = \varepsilon_{yz} = \varepsilon_{xy} = 0
$$

这个应变场是线性的，因此满足方程 (4.12) 给出的相容条件。因此，方程 (4.31) 中的应变解是有效的，允许我们从这些应变确定相应的位移场。

### 4.2.3 纯弯曲三维梁中的位移

使用这些应变和方程 (4.9) 中的应变-位移关系，我们得到以下六个偏微分方程 (PDEs)：

$$
\frac{\partial u}{\partial x} = \frac{M_z y}{EI}, \quad \frac{\partial v}{\partial y} = -\frac{\nu M_z y}{EI}, \quad \frac{\partial w}{\partial z} = -\frac{\nu M_z y}{EI} \quad (4.32)
$$
$$
\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x} = 0, \quad \frac{\partial u}{\partial z} + \frac{\partial w}{\partial x} = 0, \quad \frac{\partial v}{\partial z} + \frac{\partial w}{\partial y} = 0
$$

我们可以通过对方程 (4.32) 的前三个方程进行积分，以类似于第2章研究的二维问题的方式，获得三个位移分量的一般表达式。这个积分引入了三个未知的积分函数。

三维情况的关键区别在于，这些未知函数依赖于两个变量——要么是 $(y, z)$，$(z, x)$，要么是 $(x, y)$。因此，确定这些函数需要更仔细的操作。关键点是，例如，当对 $x$ 进行不定积分时，它会引入一个仅依赖于 $(y, z)$ 的未知函数。

代码片段如下：

```python
# Define symbolic variables and functions:
x, y, z = sp.symbols('x, y, z', real=True)
EI, v = sp.symbols('EI, v', positive=True)    # properties of the beam
Mz = sp.symbols('M_z', real=True)              # applied moment

f1 = sp.Function('f1')(y, z)                   # integral function, f1 of y and z
f2 = sp.Function('f2')(z, x)                   # integral function, f2 of z and x
f3 = sp.Function('f3')(x, y)                   # integral function, f3 of x and y

exx, eyy, ezz = symbols('\u03b5_xx, \u03b5_yy, \u03b5_zz')  # variables for strains
ezx, eyz, exy = symbols('\u03b5_zx, \u03b5_yz, \u03b5_xy ')

exx = Mz/EI*y; eyy = -v*Mz/EI*y; ezz = -v*Mz/EI*y # strains in the beam

ug = sp.integrate(exx, x) + f1                 # general displacement u with f1
vg = sp.integrate(eyy, y) + f2                 # general displacement v with f2
wg = sp.integrate(ezz, z) + f3                 # general displacement w with f3
display(Math(f" \text{{ General displacement solution $u_{{g}}$}}=\n            {latex(ug)}"))

display(Math(f" \text{{ General displacement solution $v_{{g}}$}}=\n            {latex(vg)}"))

display(Math(f" \text{{ General displacement solution $w_{{g}}$}}=\n            {latex(wg)}"))
```

一般位移解 $u_g = f_1(y, z) + \frac{M_zxy}{EI}$

一般位移解 $v_g = f_2(z, x) - \frac{M_zy^2\nu}{2EI}$

一般位移解 $w_g = f_3(x, y) - \frac{M_zyz\nu}{EI}$

### 4.2.4 未知函数的确定

为了确定这三个积分函数 $f_1$、$f_2$ 和 $f_3$，我们将使用应变-位移关系方程 (4.32) 的最后三个方程，它们给出

```python
εyz = vg.diff(z) + wg.diff(y)
εzx = ug.diff(z) + wg.diff(x)
εxy = ug.diff(y) + vg.diff(x)
display(Math(f" \text{{ $\varepsilon_{{yz}}$}}= {latex(εyz)}=0"))
display(Math(f" \text{{ $\varepsilon_{{zx}}$}}= {latex(εzx)}=0"))
display(Math(f" \text{{ $\varepsilon_{{xy}}$}}= {latex(εxy)}=0"))
```

$$
\varepsilon_{yz} = \frac{\partial}{\partial z}f_2(z, x) + \frac{\partial}{\partial y}f_3(x, y) - \frac{M_z z \nu}{EI} = 0
$$

$$
\varepsilon_{zx} = \frac{\partial}{\partial z}f_1(y, z) + \frac{\partial}{\partial x}f_3(x, y) = 0
$$

$$
\varepsilon_{xy} = \frac{\partial}{\partial y}f_1(y, z) + \frac{\partial}{\partial x}f_2(z, x) + \frac{M_z x}{EI} = 0
$$

我们有三个包含三个未知函数 $f_1$、$f_2$ 和 $f_3$ 的方程，可用于求解这三个未知函数。求解这个方程组的策略类似于我们通过隔离未知变量来求解代数方程组的方法。由于这些方程是偏微分方程，求解过程更为复杂，需要通过微分操作逐一隔离这些未知函数。此外，还将使用不定积分，这会引入任意的未知常数。完成此操作的代码片段如下。

执行微分 $\frac{\partial}{\partial z}\varepsilon_{zx}$ 和 $\frac{\partial}{\partial y}\varepsilon_{xy}$，这应该在两个偏微分方程中隔离出 $f_1(y, z)$：

```python
display(Math(f" \frac{{\partial}}{{\partial z}}\text{{$\varepsilon_{{zx}}$}} = \n{latex(εzx.diff(z))}=0"))
display(Math(f" \frac{{\partial}}{{\partial y}}\text{{$\varepsilon_{{xy}}$}} = \n{latex(εxy.diff(y))}=0"))
```

$$
\frac{\partial}{\partial z}\varepsilon_{zx} = \frac{\partial^2}{\partial z^2}f_1(y, z) = 0
$$

$$
\frac{\partial}{\partial y}\varepsilon_{xy} = \frac{\partial^2}{\partial y^2}f_1(y, z) = 0
$$

为满足上述两个方程，$f_1(y, z)$ 必须具有以下一般形式：

$$f_1(y, z) = a_1 + b_1y + c_1z + d_1yz \tag{4.33}$$

其中 $a_1, b_1, c_1$ 和 $d_1$ 为任意常数。

接下来，进行微分运算 $\frac{\partial}{\partial y}\varepsilon_{yz}$ 和 $\frac{\partial}{\partial x}\varepsilon_{zx}$，这将在两个偏微分方程中分离出 $f_3(x, y)$：

$$\frac{\partial}{\partial y}\varepsilon_{yz} = \frac{\partial^2}{\partial y^2}f_3(x, y) = 0$$

$$\frac{\partial}{\partial x}\varepsilon_{zx} = \frac{\partial^2}{\partial x^2}f_3(x, y) = 0$$

因此，$f_3$ 必须具有以下一般形式：

$$f_3(x, y) = a_3 + b_3x + c_3y + d_3xy \tag{4.34}$$

将 $f_3(x, y)$ 代入 $\varepsilon_{yz}$ 的表达式，并将 $f_1(y, z)$ 代入 $\varepsilon_{xy}$ 的表达式。然后，进行两次积分以找到仅关于 $f_2(x, y)$ 的两个表达式。此过程将引入一维（1D）的附加积分函数。代码片段如下：

```python
a1, b1, c1, d1 = symbols('a1, b1, c1, d1')  # constants
a3, b3, c3, d3 = symbols('a3, b3, c3, d3')  # constants

f1_ = a1 + b1*y + c1*z + d1*y*z
f3_ = a3 + b3*x + c3*y + d3*x*y

h = sp.Function('h')(x)  # integral function of x
\varepsilon_{yz_h} = Mz*z*v/EI - f3_.diff(y)  # shear strain with h(x)
f2_h = (sp.integrate(\varepsilon_{yz_h}, z) + h).expand()  # f2(x, z) with h(x)
display(Math(f" \text{{$f_2(x, z)$}}={latex(f2_h)}"))

s = sp.Function('s')(z)  # integral function of z
\varepsilon_{xy_s} = -Mz*x/EI - f1_.diff(y)  # shear strain with s(z)
f2_s = (sp.integrate(\varepsilon_{xy_s}, x) + s).expand()  # f2(x, z) with s(z)
display(Math(f" \text{{$f_2(x, z)$}}={latex(f2_s)}"))
```

$f_2(x, z) = -c_3 z - d_3 x z + h(x) + \frac{M_z z^2 \nu}{2EI}$

$f_2(x, z) = -b_1 x - d_1 x z + s(z) - \frac{M_z x^2}{2EI}$

这两个表达式必须相等。这只有在设定 $d_1 = d_3$ 并将积分函数 $h(x)$ 定义为

$h(x) = -b_1 x - \frac{M_z x^2}{2EI}$ (4.35)

时才能成立。

因此，$f_2(x, y)$ 可以写成一般形式：

$f_2(x, y) = a_2 + b_2 z + c_2 x + d_3 x z - \frac{M_z x^2}{2EI} + \frac{M_z z^2 \nu}{2EI}$ (4.36)

以下代码片段定义了 $f_2(x, y)$，然后使用公式 (4.32) 更新了这三个位移和剪应力的表达式：

```python
a2, b2, c2 = symbols('a2, b2, c2')  # constants

f2_ = a2 + b2*z + c2*x + d3*z*x + Mz*\nu*z**2/EI/2 - Mz*x**2/EI/2
ug = sp.integrate(\epsilon_{xx}, x) + f1_  # general displacements
vg = sp.integrate(\epsilon_{yy}, y) + f2_
wg = sp.integrate(\epsilon_{zz}, z) + f3_

\epsilon_{yz} = (vg.diff(z)+wg.diff(y)).collect(x).collect(y).collect(z)
\epsilon_{zx} = (ug.diff(z)+wg.diff(x)).collect(x).collect(y).collect(z)
\epsilon_{xy} = (ug.diff(y)+vg.diff(x)).collect(x).collect(y).collect(z)
display(Math(f" \text{{ $\epsilon_{{yz}}$}}= {latex(\epsilon_{yz})}=0"))
display(Math(f" \text{{ $\epsilon_{{zx}}$}}= {latex(\epsilon_{zx})}=0"))
display(Math(f" \text{{ $\epsilon_{{xy}}$}}= {latex(\epsilon_{xy})}=0"))
```

$\epsilon_{yz} = b_2 + c_3 + 2d_3 x = 0$

$\epsilon_{zx} = b_3 + c_1 + y(d_1 + d_3) = 0$

$\epsilon_{xy} = b_1 + c_2 + z(d_1 + d_3) = 0$

这三个方程对于任意 $x$, $y$ 和 $z$ 都必须为零。因此，我们必须设定 $d_1 = 0$ 和 $d_3 = 0$ 以满足此条件。

现在，我们再次使用这三个剪应力表达式来确定常数 $a_i$, $b_i$ 和 $c_i$ 之间的关系：

```python
dic_d = {d1:0, d3:0}
ug = ug.subs(dic_d); vg = vg.subs(dic_d); wg = wg.subs(dic_d)

abc = [a1, b1, c1, a2, b2, c2, a3, b3, c3 ]
eqn1 = vg.diff(z)+wg.diff(y)
eqn2 = ug.diff(z)+wg.diff(x)
eqn3 = ug.diff(y)+vg.diff(x)

abc_sln = sp.solve([eqn1, eqn2, eqn3], abc)
abc_sln
```

$\{b_1 : -c_2, b_2 : -c_3, c_1 : -b_3\}$

将这些关系代回位移表达式，我们得到位移的一般表达式如下：

```python
ug = ug.subs(abc_sln).expand()
vg = vg.subs(abc_sln).expand()
wg = wg.subs(abc_sln).expand()
display(Math(f" \text{{ General displacement solution $u_{g}$}}=\n{latex(ug)}"))
display(Math(f" \text{{ General displacement solution $v_{g}$}}=\n{latex(vg)}"))
display(Math(f" \text{{ General displacement solution $w_{g}$}}=\n{latex(wg)}"))
```

一般位移解，$u_g = a_1 - b_3z - c_2y + \frac{M_zxy}{EI}$

一般位移解，$v_g = a_2 + c_2x - c_3z - \frac{M_zx^2}{2EI} - \frac{M_zy^2\nu}{2EI} + \frac{M_zz^2\nu}{2EI}$

一般位移解，$w_g = a_3 + b_3x + c_3y - \frac{M_zyz\nu}{EI}$

## 4.2.5 位移边界条件，最终解

这些表达式中仍有六个未知常数。该梁具有六个自由度（DOFs），对应于不引起应变或应力的刚体运动：三个平移，由 $a_1, a_2$ 和 $a_3$ 表示；三个转动，由 $b_3, c_2$ 和 $c_3$ 表示。假设梁在 $(0,0,0)$ 处被约束，原点处的位移和位移梯度均为零，我们有

$$u = v = w = 0$$
$$\frac{\partial u}{\partial z} = \frac{\partial v}{\partial x} = \frac{\partial w}{\partial y} = 0 \quad (4.37)$$

这六个条件可用于确定这六个常数：

```python
# Use DBCs:
dic0 = {x:0, y:0, z:0}
abc_sln = sp.solve([ug.subs(dic0), vg.subs(dic0), wg.subs(dic0),
                   ug.diff(z).subs(dic0),  vg.diff(x).subs(dic0),
                   wg.diff(y).subs(dic0)],  [a1, a2, a3, b3, c2, c3 ])
display(Math(f"\text{{Constants found using DBCs}}={latex(abc_sln)}"))

# Update the displacements:
u = ug.subs(abc_sln).expand()
v = vg.subs(abc_sln).expand().collect(Mz/(2*EI))
w = wg.subs(abc_sln).expand()
display(Math(f"\text{{Final displacement solution $u$}}={latex(u)}"))
display(Math(f"\text{{Final displacement solution $v$}}={latex(v)}"))
display(Math(f"\text{{Final displacement solution $w$}}={latex(w)}"))
display(Math(f"\text{{Deflection of the centroid axis, $v(x,0,0)$}}=\n            {latex(v.subs({y:0, z:0}))}"))
```

使用位移边界条件（DBCs）找到的常数 = $\{a_1 : 0, \ a_2 : 0, \ a_3 : 0, \ b_3 : 0, \ c_2 : 0, \ c_3 : 0\}$

最终位移解，$u = \frac{M_z x y}{EI}$

最终位移解，$v = \frac{M_z (-x^2 - y^2 \nu + z^2 \nu)}{2EI}$

最终位移解，$w = -\frac{M_z y z \nu}{EI}$

形心轴的挠度，$v(x,0,0) = -\frac{M_z x^2}{2EI}$

第一个和最后一个表达式是使用细长梁理论 [5] 推导出来的。另外两个只能从当前的三维弹性力学公式推导出来。

## 4.2.6 梁的曲率

变形梁的曲率可以从挠度 $v$ 的二阶导数确定：

$$\frac{1}{R_x} = -\frac{\partial^2 v}{\partial x^2} = \frac{M_z}{2EI}$$
$$\frac{1}{R_y} = -\frac{\partial^2 v}{\partial y^2} = \frac{\nu M_z}{2EI} \quad (4.38)$$
$$\frac{1}{R_z} = -\frac{\partial^2 v}{\partial z^2} = -\frac{\nu M_z}{2EI}$$

其中 $R_x$, $R_y$ 和 $R_z$ 是弯曲梁沿 $x$-、$y$- 和 $z$-轴的曲率半径。这些曲率都是常数。公式 (4.38) 中的第一个表达式是使用细长梁理论 [5] 推导出来的。另外两个只能从当前的三维弹性力学公式获得。

# 4.3 端部受力下三维梁的一般公式

## 4.3.1 问题设定

考虑一个长度为 $L$ 的三维梁，其具有任意形状的均匀横截面 $A$ 和光滑的环向表面。它在右端受到一个沿 $x$ 方向的力，如图 4.2 所示。假设体力为零。我们的目标是在笛卡尔坐标系中确定梁内的应力、应变和位移。

为方便起见，我们将坐标系的原点设置在横截面的形心和梁长度的中点，$x$ 轴与通过梁形心的轴向轴对齐。我们还要求 $x$-$y$ 和 $x$-$z$ 平面为主平面，这意味着 $\int_A yz dA = 0$。

## 4.3.2 端部受力下三维梁中的应力

通常，在应力法中，我们将假设应力分量具有某种形式，然后确保这些假设的应力满足平衡方程和应力边界条件。基于上述设定，

![](img/1efa499e54f125ba967a3ee5769e0525_178_0.png)

应力可假设遵循薄梁理论，如参考文献[5]第8章所述。

$$\begin{aligned}
\sigma_{zz} &= P(q_0 + q_1x + q_2y)(L - z), \quad \text{在梁横截面上} \\
\sigma_{zx} &= \text{非零未知量，在梁横截面上} \\
\sigma_{zy} &= \text{非零未知量，在梁横截面上} \\
\sigma_{xx} &= \sigma_{yy} = \sigma_{xy} = 0
\end{aligned}$$
(4.39)

其中 $q_i (i = 0, 1, 2)$ 是待确定的未知常数。此问题与先前纯弯曲问题的区别如下：

1.  外力不是力矩，且梁横截面上的力矩沿轴向线性变化。因此，梁横截面上的正应力包含 $(L - z)$ 项。
2.  剪应力 $\sigma_{zx}$ 和 $\sigma_{zy}$ 将为非零未知量。因此，我们有三个非零应力分量。

这些差异显著增加了求解应力和位移的难度。下面将利用平衡方程和应力边界条件推导解。

## 4.3.3 通过平衡确定正应力

首先，在三维梁的任意横截面上，应力必须满足以下积分平衡方程或力边界条件：

$$\begin{aligned}
\sum F_z &= 0 : \iint_A \sigma_{zz} dxdy = 0 \\
\sum M_x &= 0 : \iint_A \sigma_{zz} y dxdy = 0 \\
\sum M_y &= 0 : \iint_A \sigma_{zz} x dxdy = -P(L - z) \\
\sum F_x &= 0 : \iint_A \sigma_{zx} dxdy = P \\
\sum F_y &= 0 : \iint_A \sigma_{zy} dxdy = 0 \\
\sum M_z &= 0 : \iint_A (\sigma_{zy} x - \sigma_{zx} y) dxdy = 0
\end{aligned}$$
(4.40)

这些是任意 $z$ 处横截面上的力边界条件。将式(4.39)给出的正应力表达式 $\sigma_{zz}$ 代入式(4.40)的前三个方程，我们得到

$$\begin{aligned}
\iint_A P(q_0 + q_1 x + q_2 y) dx dy &= 0 \\
\iint_A P(q_0 + q_1 x + q_2 y) y dx dy &= 0 \\
\iint_A P(q_0 + q_1 x + q_2 y) x dx dy &= -P
\end{aligned}$$
(4.41)

由此可得

$$\begin{aligned}
q_1 \underbrace{\iint_A x dx dy}_{Q_y} + q_2 \underbrace{\iint_A y dx dy}_{Q_x} + q_0 \underbrace{\iint_A dx dy}_{A} &= 0 \\
q_1 \underbrace{\iint_A xy dx dy}_{I_{xy}} + q_2 \underbrace{\iint_A y^2 dx dy}_{I_{xx}} + q_0 \underbrace{\iint_A y dx dy}_{Q_x} &= 0 \\
q_1 \underbrace{\iint_A x^2 dx dy}_{I_{yy}} + q_2 \underbrace{\iint_A xy dx dy}_{I_{xy}} + q_0 \underbrace{\iint_A x dx dy}_{Q_y} &= -1
\end{aligned}$$
(4.42)

或

$$\begin{aligned}
q_1 Q_y + q_2 Q_x + q_0 A &= 0 \\
q_1 I_{xy} + q_2 I_{xx} + q_0 Q_x &= 0 \\
q_1 I_{yy} + q_2 I_{xy} + q_0 Q_y &= -1
\end{aligned}$$
(4.43)

其中 $I_{xx}, I_{yy}, I_{xy}$ 是截面的二阶矩，$Q_x, Q_y$ 是截面的一阶矩。对于给定的均匀截面梁，所有这些都是已知的（参见参考文献[5]第10章）。由式(4.43)可解出未知常数 $q_0, q_1$ 和 $q_2$：

$$q_1 = \frac{-A I_{xx} + Q_x^2}{D}; \quad q_2 = \frac{A I_{xy} - Q_x Q_y}{D}; \quad q_0 = \frac{I_{xx} Q_y - I_{xy} Q_x}{D}$$
(4.44)

其中分母项为

$$D = A I_{xx} I_{yy} - A I_{xy}^2 - I_{xx} Q_y^2 + 2 I_{xy} Q_x Q_y - I_{yy} Q_x^2$$
(4.45)

因此，$q_i$（其中 $i = 0, 1, 2$）都是根据梁截面的面积特性计算出的常数。如果梁的截面是对称的，我们可以方便地选择 $x$ 轴和 $y$ 轴作为对称轴，形心位于原点。求解任意截面梁的 $q_0, q_1$ 和 $q_2$ 的代码片段如下：

```python
# Define symbolic variables and functions:
x, y, z = sp.symbols('x, y, z', real=True)
q0, q1, q2, D = sp.symbols('q0, q1, q2, D', real=True)
A = sp.symbols('A', positive=True)       # Length and area of the beam
P = sp.symbols('P', real=True)            # applied moment
Ixx, Iyy, Ixy = symbols('I_{xx}, I_{yy}, I_{xy}') # 2nd moments of area
Qx, Qy = symbols('Q_x, Q_y')             # 1st moments of area

eqn1 = q1* Qy + q2*Qx  + q0*A
eqn2 = q1*Ixy + q2*Ixx + q0*Qx
eqn3 = q1*Iyy + q2*Ixy + q0*Qy + 1
abc_sln = sp.solve([eqn1, eqn2, eqn3], [q0, q1, q2])

D_ = abc_sln[q1].as_numer_denom()[1]
display(Math(f" \text{{Denominator of coefficients, $D$}}{latex(D_)}"))
abc_sln = {k: v.subs(D_,D) for k, v in abc_sln.items()}
display(Math(f" \text{{Coefficients found}}=\small {latex(abc_sln)}"))
```

系数分母，$D = AI_{xx}I_{yy} - AI_{xy}^2 - I_{xx}Q_y^2 + 2I_{xy}Q_xQ_y - I_{yy}Q_x^2$

求得的系数

$= \left\{ q_0 : \frac{I_{xx}Q_y - I_{xy}Q_x}{D}, \quad q_1 : \frac{-AI_{xx} + Q_x^2}{D}, \quad q_2 : \frac{AI_{xy} - Q_xQ_y}{D} \right\}$

由式(4.44)给出 $q_i$（其中 $i = 0, 1, 2$）后，**正应力** $\sigma_{zz}$ 现已完全确定，并由式(4.39)给出，该式适用于任何具有任意形状截面的三维梁。

## 4.3.4 流函数中的剪应力

接下来，让我们求解**剪应力** $\sigma_{zx}$ 和 $\sigma_{zy}$。利用无体力的平衡方程(4.2)和式(4.39)的第一个方程，我们有

$$\frac{\partial\sigma_{zx}}{\partial z} = 0; \quad \frac{\partial\sigma_{zy}}{\partial z} = 0$$

$$\frac{\partial\sigma_{xz}}{\partial x} + \frac{\partial\sigma_{yz}}{\partial y} = P(q_1x + q_2y + q_0)$$
(4.46)

这意味着剪应力 $\sigma_{zx}$ 和 $\sigma_{zy}$ 与 $z$ 无关，因此只是 $(x, y)$ 的函数。人们可能会注意到式(4.46)给出的这组方程与参考文献[5]中式(9.59)的相似性和差异性，这有助于理解相关技术：将问题转化为求解由泊松方程控制的流函数问题。详细内容如下所述。

## 4.3.5 流函数的推导

式(4.46)中的最后一个方程可以改写为

$$\frac{\partial}{\partial x}\left[\frac{2}{P}\sigma_{zx}-(q_1 x^2+q_0 x)\right]=\frac{\partial}{\partial y}\left[-\frac{2}{P}\sigma_{zy}+(q_2 y^2+q_0 y)\right] \quad (4.47)$$

这意味着向量场 $[V_x \quad V_y]^\top$ 是一个**梯度场**，并且该向量场必然存在一个势函数 $\phi$，使得 [7]

$$V_x = \frac{\partial \phi}{\partial x} = -\frac{2}{P}\sigma_{zy} + (q_2 y^2 + q_0 y)$$
$$V_y = \frac{\partial \phi}{\partial y} = \frac{2}{P}\sigma_{zx} - (q_1 x^2 + q_0 x) \quad (4.48)$$

如果能找到这样的势函数，那么剪应力就可以表示为

$$\sigma_{zx} = \frac{P}{2}\frac{\partial \phi}{\partial y} + \frac{P}{2}(q_1 x^2 + q_0 x)$$
$$\sigma_{zy} = -\frac{P}{2}\frac{\partial \phi}{\partial x} + \frac{P}{2}(q_2 y^2 + q_0 y) \quad (4.49)$$

很明显，剪应力由两部分组成：第一部分与未知函数 $\phi$ 相关，另一部分是已知函数，即式(4.49)中的最后一项。由于 $[\sigma_{zx} \quad \sigma_{zy}]^\top$ 可以视为梁横截面上的剪应力向量，因此函数 $\phi$ 实际上是剪应力向量第一部分的**流函数** [7]。

## 4.3.6 流函数的控制方程

由于这些剪应力与 $z$ 无关，流函数 $\phi$ 只能是 $x$ 和 $y$ 的函数：$\phi(x, y)$。其控制方程可以利用相容性方程推导。利用式(4.14)的最后两个方程（无体力）以及 $I_1 = \sigma_{zz} + \sigma_{xx} + \sigma_{yy} = P(q_0 + q_1x + q_2y)(L - z)$，我们得到

$$\frac{\partial}{\partial y}(\nabla^2 \phi) = -\frac{2\nu q_1}{(1 + \nu)}$$
$$\frac{\partial}{\partial x}(\nabla^2 \phi) = \frac{2\nu q_2}{(1 + \nu)}$$
(4.50)

对两个方程分别积分一次，得到

$$\nabla^2 \phi = -\frac{2\nu}{(1 + \nu)}q_1y + C_y(x)$$
$$\nabla^2 \phi = \frac{2\nu}{(1 + \nu)}q_2x + C_x(y)$$
(4.51)

其中 $C_y$ 是仅关于 $x$ 的任意函数（对 $y$ 为常数），$C_x$ 是仅关于 $y$ 的任意函数（对 $x$ 为常数）。由于上述两个方程必须相等，我们设

$$C_y(x) = \frac{2\nu}{(1 + \nu)}q_2x - C_0$$
$$C_x(y) = -\frac{2\nu}{(1 + \nu)}q_1y - C_0$$
(4.52)

其中 $C_0$ 是一个任意常数。因此我们得到

$$\nabla^2 \phi = \frac{2\nu}{(1 + \nu)}(q_2x - q_1y) - C_0, \quad \text{在 } \Omega \text{ 内}$$
(4.53)

这意味着横截面上剪应力向量的流函数满足一个非齐次拉普拉斯方程，即泊松方程。

其边界条件基于梁横截面边界曲线 $\Gamma$ 上的应力条件。利用式(4.25)的第三个方程，并注意到在 $\Gamma$ 上 $n_3 = 0$，我们得到

$$\sigma_{zx}n_1 + \sigma_{zy}n_2 = 0$$
(4.54)

在 $\Gamma$ 上的任意点，我们还有

$$n_1 = \frac{dy}{ds}; n_2 = -\frac{dx}{ds}$$
(4.55)

式(4.54)变为

$$\sigma_{zx}\frac{dy}{ds} - \sigma_{zy}\frac{dx}{ds} = 0$$
(4.56)

## 4.3.7 流函数的分解

将式 (4.49) 代入式 (4.56) 可得

$$\frac{\partial \phi}{\partial s} = -(q_1 x^2 + q_0 x) \frac{dy}{ds} + (q_2 y^2 + q_0 y) \frac{dx}{ds}, \quad \text{在 } \Gamma \text{ 上} \qquad (4.57)$$

流函数的控制方程是 $\Omega$ 域内的泊松方程 (4.53)，其边界条件为 $\Gamma$ 上的式 (4.57)。我们现在需要找到这样一个流函数。

寻找这样一个 $\phi$ 的一种方法是将其分解为两个函数：

$$\phi = \phi_B + C_0 \phi_T \qquad (4.58)$$

由式 (4.53) 和 (4.57) 定义的问题可以分解为一个由 $\phi_T$ 描述的扭转问题：

$$\begin{aligned} \nabla^2 \phi_T &= -1 \quad \in \Omega \\ \frac{\partial \phi_T}{\partial s} &= 0 \quad \in \Gamma \end{aligned} \qquad (4.59)$$

和一个由 $\phi_B$ 描述的弯曲问题：

$$\begin{aligned} \nabla^2 \phi_B &= \frac{2\nu}{(1+\nu)}(q_2 x - q_1 y) \quad \in \Omega \\ \frac{\partial \phi_B}{\partial s} &= -(q_1 x^2 + q_0 x) \frac{dy}{ds} + (q_2 y^2 + q_0 y) \frac{dx}{ds} \quad \in \Gamma \end{aligned} \qquad (4.60)$$

这种分解揭示了该三维悬臂梁问题被分为两个问题：

1.  一个是梁的扭转问题，由函数 $\phi_T$ 表示，它实际上是普朗特应力函数或扭转剪应力矢量的流函数。此类扭转问题可以通过参考文献 [5] 第 9 章介绍的技术求解。我们在此不再重复。
2.  另一个是梁的弯曲问题，具体是其横截面上的剪应力问题，由函数 $\phi_B$ 表示，这需要在此处确定。

式 (4.58) 中的积分常数 $C_0$ 必须与扭转问题相关。因此，在求解悬臂梁的弯曲效应时，它不再是我们的关注点。

我们现在的任务是求解式 (4.60) 以得到 $\phi_B$。一旦找到 $\phi_B$，就可以使用式 (4.49) 计算这些剪应力。为了简化问题，我们仅考虑具有对称横截面的梁，这在工程应用中很常见。在这种情况下，$x$ 轴和 $y$ 轴成为主轴，我们有（参考文献 [5] 第 10 章）

$$Q_x = 0; \quad Q_y = 0; \quad I_{xy} = 0 \tag{4.61}$$

由此可得

$$q_1 = \frac{-1}{I_{yy}}; \quad q_2 = 0; \quad q_0 = 0 \tag{4.62}$$

正应力变为

$$\sigma_{zz} = \frac{-P}{I_{yy}} x(L - z) \tag{4.63}$$

应力的表达式相应简化，式 (4.60) 变为

$$\nabla^2 \phi_B = \frac{2\nu}{(1 + \nu) I_{yy}} y \quad \in \Omega$$
$$\frac{\partial \phi_B}{\partial s} = \frac{x^2}{I_{yy}} \frac{dy}{ds} \quad \in \Gamma \tag{4.64}$$

此外，式 (4.58) 中的积分常数 $C_0$ 可以设为零，因为我们可以特意让力 $P$ 通过剪切中心 [5]，确保 $P$ 不会对梁横截面引入任何扭矩。这导致了一个纯弯曲问题。

这个泊松方程仍然具有非零边界条件。因此，铁木辛柯建议 [2] 进一步将 $\phi_B$ 分解为

$$\phi_B = \frac{1}{P} [\psi(x, y) + F(y)] \tag{4.65}$$

其中 $\psi(x, y)$ 仍然是 $(x, y)$ 的函数，而 $F(y)$ 仅依赖于 $y$。这种变换不损失一般性。将式 (4.65) 代入式 (4.64) 可得

$$\nabla^2 \psi = \frac{2\nu P}{(1 + \nu) I_{yy}} y - \frac{df}{dy} \quad \in \Omega$$
$$\frac{\partial \psi}{\partial s} = \left( \frac{P}{I_{yy}} x^2 - f \right) \frac{dy}{ds} \quad \in \Gamma \tag{4.66}$$

其中 $f = \frac{dF}{dy}$，它是一个仅依赖于 $y$ 的函数。

如果我们能在式 (4.66) 中选择一个 $f(y)$，使得

$$\left(\frac{P}{I_{yy}}x^2 - f\right)\frac{dy}{ds} = 0 \qquad (4.67)$$

那么我们就可以得到 $\psi$ 的以下齐次边界条件：

$$\frac{\partial \psi}{\partial s} = 0 \quad \in \Gamma \qquad (4.68)$$

一旦找到 $\psi$，就可以使用以下公式计算剪应力

$$\sigma_{zx} = \frac{1}{2}\frac{\partial \psi}{\partial y} - \frac{Px^2}{2I_{yy}} + \frac{f}{2}$$
$$\sigma_{zy} = -\frac{1}{2}\frac{\partial \psi}{\partial x} \qquad (4.69)$$

显然，$\psi$ 作为剪应力矢量一部分的流函数，需要被确定。剩余的贡献来自函数 $-\frac{Px^2}{2I_{yy}} + \frac{f}{2}$，它只影响 $\sigma_{zx}$，其中 $f(y)$ 必须针对给定的梁横截面形状来确定。

我们现在准备分析具有特定横截面几何形状的梁。

## 4.4 具有椭圆横截面的悬臂梁

### 4.4.1 问题设置

考虑一个具有均匀椭圆横截面的三维悬臂梁，如图 4.3 所示。梁在其右端受到一个向下的力，且不受体力作用。我们的目标是使用笛卡尔坐标系确定梁内的应力分布。

椭圆横截面的边界方程为

$$\frac{x^2}{r_a^2} + \frac{y^2}{r_b^2} = 1 \qquad (4.70)$$

其中 $r_a$ 和 $r_b$ 分别是椭圆的长半轴和短半轴。在这种情况下，满足式 (4.67) 的函数 $f(y)$ 由下式给出

$$f(y) = -\frac{Pr_a^2}{I_{yy}r_b^2}(y^2 - r_b^2) \qquad (4.71)$$

![图 4.3. 具有均匀椭圆横截面的三维梁示意图，其右端受力。z 平面上的三个非零未知应力分量如图所示。](img/1efa499e54f125ba967a3ee5769e0525_187_0.png)

### 4.4.2 椭圆梁的流函数

将式 (4.71) 代入式 (4.66) 可得

$$\nabla^2 \psi = \frac{2Py}{I_{yy}} \left( \frac{r_a^2}{r_b^2} + \frac{\nu}{1+\nu} \right) \quad \in \Omega$$
$$\psi = 0 \quad \in \Gamma$$
(4.72)

这里，我们将边界条件从 $\frac{\partial \psi}{\partial s} = 0$ 修改为 $\psi = 0$。此调整的理由如下：

1.  条件 $\frac{\partial \psi}{\partial s} = 0$ 意味着 $\psi$ 在 $\Gamma$ 上的所有点处保持常数。
2.  由于椭圆横截面形成一个单连通域，这个常数仅仅是在整个 $\Omega$ 域内均匀地平移 $\psi$。
3.  当使用式 (4.69) 计算剪应力时，$\psi$ 中的任何常数都没有影响，可以省略。

经过此修改，满足式 (4.72) 的函数很容易找到为

$$\psi = q \left( \frac{x^2}{r_a^2} + \frac{y^2}{r_b^2} - 1 \right) y$$
(4.73)

其中 $q$ 是一个仅依赖于施加力和问题横截面特性的参数。

$$q = \frac{P}{I_{yy}} \left( \frac{r_a^2 r_b^2}{3r_a^2 + r_b^2} \right) \left( \frac{r_a^2}{r_b^2} + \frac{\nu}{1+\nu} \right)$$
(4.74)

我们观察到函数 $\psi$ 是 $y$ 的奇函数，这确保了在应用式 (4.69) 的第一个方程时，$\sigma_{zx}$ 具有对称解。类似地，$\psi$ 是 $x$ 的偶函数，这导致在使用式 (4.69) 的第二个方程时，$\sigma_{zy}$ 具有反对称解。这种行为与椭圆横截面关于 $x$ 轴和 $y$ 轴的对称性以及施加的力 $P$ 沿 $x$ 轴作用的事实相符。

### 4.4.3 椭圆梁中的应力

现在可以使用式 (4.69) 推导出剪应力表达式。结果在下一节中给出。

```python
# 定义符号变量和函数：
x, y, z = sp.symbols('x, y, z', real=True)
v = sp.symbols('v', positive=True) # 泊松比
ra, rb, A, L = sp.symbols('r_a, r_b, A, L', positive=True) # 几何参数
P = sp.symbols('P', positive=True) # 右端施加的力
Iyy = symbols('I_{yy}', positive=True) # 面积的二阶矩
Iyy_ = A*ra**2/4 # 椭圆的 Iyy
A_ = pi*ra*rb

f_ellipse = x**2/ra**2 + y**2/rb**2 - 1
f_y = -P*ra**2/(Iyy*rb**2)*(y**2-rb**2)
q = P/Iyy*(ra**2*rb**2/(3*ra**2+rb**2))*(ra**2/rb**2+v/(1+v))

\psi = q*f_ellipse*y
d2\psi = sp.nsimplify((\psi.diff(x,2) + \psi.diff(y,2))).simplify()
display(Math(f" \text{{ $\nabla^2\psi$}}={latex(d2\psi)}"))

\sigma_{zx} = sp.nsimplify(1/2*(\psi.diff(y))).simplify() \n    + sp.nsimplify(1/2*f_y - P*x**2/Iyy/2).simplify()
\sigma_{zy} = sp.nsimplify(-1/2*\psi.diff(x)).simplify()

\sigma_{zz} = P*(q0+q1*x+q2*y)*(L-z)
\sigma_{zz\_sym} = \sigma_{zz}.subs({q1:-1/Iyy, q2:0, q0:0})
display(Math(f" \text{{ 剪应力 $\sigma_{zx}$}}={latex(\sigma_{zx})}"))
display(Math(f" \text{{ 剪应力 $\sigma_{zy}$}}={latex(\sigma_{zy})}"))
display(Math(f" \text{{ 正应力 $\sigma_{zz}$}}={latex(\sigma_{zz\_sym})}"))
```

$\nabla^2\psi = \frac{2Py \left(r_a^2 (\nu + 1) + r_b^2 \nu\right)}{I_{yy} r_b^2 (\nu + 1)}$

剪应力，

$\sigma_{zx} = \frac{P \left(r_a^2 \left(r_b^2 - y^2\right) - r_b^2 x^2\right)}{2 I_{yy} r_b^2} + \frac{P \left(r_a^2 (\nu + 1) + r_b^2 \nu\right) \left(-r_a^2 r_b^2 + 3 r_a^2 y^2 + r_b^2 x^2\right)}{2 I_{yy} r_b^2 \cdot \left(3 r_a^2 + r_b^2\right) (\nu + 1)}$

剪应力，$\sigma_{zy} = -\frac{Pxy \left(r_a^2 (\nu + 1) + r_b^2 \nu\right)}{I_{yy} \left(3r_a^2 + r_b^2\right) (\nu + 1)}$

正应力，$\sigma_{zz} = -\frac{Px (L - z)}{I_{yy}}$

## 4.4.4 FBCs 的验证

在上述推导中，我们使用了方程 (4.40) 的前三个方程，而未处理最后三个方程。我们现在将验证所得到的应力解是否也满足最后三个方程。

首先，由于 $\sigma_{zy}$ 的反对称性，方程 (4.40) 的第五个方程显然得到满足。它在椭圆对称区域上的积分始终为零。

其次，出于类似的对称性原因，方程 (4.40) 的第六个方程也得到满足。$\sigma_{zy}x$ 和 $\sigma_{zx}y$ 都是关于 $y$ 的反对称函数，这意味着它们在椭圆对称区域上的积分结果为零。

最后，方程 (4.40) 的第四个方程的被积函数是关于 $x$ 和 $y$ 的偶函数，因此其积分可能产生非零值。让我们进行积分以确定该值。

```
Int = sp.integrate
yb = rb*sqrt(1-x**2/ra**2)
fourth_eq = Int(Int(σzx, (y, -yb, yb)), (x, -ra, ra)).subs(Iyy, Iyy_)\n            .subs(A, A_).simplify()
display(Math(f"\text{{The 4th Eq. of FBCs}}={latex(fourth_eq)}"))
```

FBCs 的第四个方程 = $P$

这意味着所有 FBCs 都得到满足。我们得出结论，所获得的解是正确的。它也与参考文献 [2] 中提供的公式一致。

## 4.4.5 椭圆梁中的应变

利用本构方程 (4.7) 和正应力，可以使用以下公式计算应变：

```
E, G, L = sp.symbols('E, G, L', positive=True) # beam parameters
#σzz, σzx, σzy, q1 = symbols('σ_{zz}, σ_{zx}, σ_{zy}, q1')
dicG = {G:E/(2*(1+ν))}

σzz = -P/Iyy*x*(L-z) # P*q1*x*(L-z) #symmetric, q1=-1/Iyy,q2=q0=0
σxx = -ν*σzz; σyy = -ν*σzz

εxx = σxx/E; εyy = σyy/E; εzz = σzz/E # strains
γzx = 2*(1+ν)*σzx/E # γzx = σzx/G
γzy = 2*(1+ν)*σzy/E # γzy = σzy/G
γxy = 0*x
εzx = γzx/2; εzy = γzy/2; εxy = γxy/2

display(Math(f"\text{{$\varepsilon_{{xx}}$}}={latex(εxx)}; \text{{ $\varepsilon_{{yy}}$}}\n= {latex(εyy)}; \text{{ $\varepsilon_{{zz}}$}}= {latex(εzz)}"))
display(Math(f"\text{{$\gamma_{{zy}}$}}={latex(γzy.simplify())}"))
display(Math(f"\text{{$\gamma_{{zx}}$}}={latex(γzx.simplify())}"))
display(Math(f"\text{{$\gamma_{{xy}}$}}={latex(γxy)}"))
```

$$\varepsilon_{xx} = \frac{Px\nu(L-z)}{EI_{yy}}; \varepsilon_{yy} = \frac{Px\nu(L-z)}{EI_{yy}}; \varepsilon_{zz} = -\frac{Px(L-z)}{EI_{yy}}$$

$$\gamma_{zy} = -\frac{2Pxy\left(r_a^2(\nu+1)+r_b^2\nu\right)}{EI_{yy}\left(3r_a^2+r_b^2\right)}$$

$$\gamma_{zx} = \frac{P\left(2r_a^4\nu+2r_a^4+r_a^2r_b^2-2r_a^2x^2\nu-2r_a^2x^2+2r_a^2y^2\nu-r_a^2y^2-r_b^2x^2\right)}{EI_{yy}\left(3r_a^2+r_b^2\right)}$$

$$\gamma_{xy} = 0$$

我们可以确认这些应变满足六个相容方程 (4.11)：

```
εxx.diff(y,2) + εyy.diff(x,2) - γxy.diff(x).diff(y),\nεxx.diff(z,2) + εzz.diff(x,2) - γzx.diff(x).diff(z),\nεyy.diff(z,2) + εzz.diff(y,2) - γzy.diff(y).diff(z),\nεxy.diff(z,2) + εzz.diff(x).diff(y) \n- εzy.diff(x).diff(z)- εzx.diff(y).diff(z),\n(εzx.diff(y,2) + εyy.diff(x).diff(z) \n- εxy.diff(y).diff(z)- εzy.diff(x).diff(y)).simplify(),\n(εzy.diff(x,2) + εxx.diff(y).diff(z) \n- εzx.diff(x).diff(y)- εxy.diff(x).diff(z)).simplify()
```

(0, 0, 0, 0, 0, 0)

这意味着这组应力和应变是正确的，并且存在与这组应变相对应的位移场。

最大剪应力 $\sigma_{zx}$ 出现在 $x = y = 0$ 处：

```
display(Math(f" \text{{ Maximum $\sigma_{zx}$}}=\n{latex(σzx.subs({x:0,y:0}))}"))
```

最大值，$\sigma_{zx} = \frac{Pr_a^2}{2I_{yy}} - \frac{Pr_a^2(r_a^2(\nu + 1) + r_b^2\nu)}{2I_{yy}(3r_a^2 + r_b^2)(\nu + 1)}$

可以看出，正应力与使用细梁理论得到的结果相同。然而，两个剪应力有所不同。当 $r_b \ll r_a$ 时，对应于一个非常高的梁，剪应力变为：

```
σzxoo = sp.limit(σzx.subs(y,0), rb, 0).simplify().collect(ra).collect(x)
display(Math(f" \text{{ When $r_b\to0$: $\sigma_{zx}$}}={latex(σzxoo)}"))
display(Math(f" \text{{ When $r_b\to0$, x=0: $\sigma_{zx}$}}=\n{latex(σzxoo.subs(Iyy,Iyy_).subs({x:0,rb:0}).simplify())}"))
σzyoo = sp.limit(σzy, rb, 0).simplify()
display(Math(f" \text{{ When $r_b\to0$: $\sigma_{zy}$}}={latex(σzyoo)}"))
```

当 $r_b \to 0 : \sigma_{zx} = \frac{P(r_a^2 - x^2)}{3I_{yy}}$

当 $r_b \to 0, x = 0 : \sigma_{zx} = \frac{4P}{3A}$

当 $r_b \to 0 : \sigma_{zy} = -\frac{Pxy}{3I_{yy}}$

$\sigma_{zx}$ 的结果与细梁理论的结果相同。然而，$\sigma_{zy}$ 无法使用细梁理论获得。

当 $r_a \ll r_b$ 时，我们得到一个非常宽的梁，剪应力变为：

```
σzxoo = sp.limit(σzxoo, rb, oo).simplify()
display(Math(f" \text{{ When $r_b\to\infty$: $\sigma_{zx}$}}={latex(σzxoo)}"))

σzyoo = sp.limit(σzy, rb, oo).simplify()
display(Math(f" \text{{ When $r_b\to\infty$: $\sigma_{zy}$}}={latex(σzyoo)}"))
```

当 $r_b \to \infty : \sigma_{zx} = \frac{P(r_a^2 - x^2)}{3I_{yy}}$

当 $r_b \to \infty : \sigma_{zy} = -\frac{Pxy\nu}{I_{yy}(\nu + 1)}$

在 $\sigma_{zy}$ 中观察到泊松效应，因为梁在 $y$ 方向上受到约束。

## 4.4.6 圆形截面悬臂梁

对于在梁右端受力的圆形截面悬臂梁，通过设置 $r_a = r_b$ 可以轻松找到其剪应力。代码片段如下：

```
A_ = sp.pi*ra**2 # used for expressions in radius only:
szx_circ = szx.subs(rb,ra).simplify() #.subs({Iyy:Iyy_}).subs({A:A_})
display(Math(f"\text{{ Shear stress $\sigma_{zx}$}}={latex(szx_circ)}"))
display(Math(f"\text{{ Maximum $\sigma_{zx,x=0,y=0}$}}=\n{latex(szx_circ.subs({x:0,y:0}).simplify())}"))
szy_circ = szy.subs(rb,ra).simplify() #.subs({Iyy:Iyy_}).subs({A:A_})
display(Math(f"\text{{ Shear stress $\sigma_{zy}$}}={latex(szy_circ)}"))
```

剪应力

$\sigma_{zx} = \frac{P(-4(\nu+1)(-r_a^2+x^2+y^2)+(2\nu+1)(-r_a^2+x^2+3y^2))}{8I_{yy}(\nu+1)}$

最大值 $\sigma_{zx,x=0,y=0} = \frac{Pr_a^2\cdot(2\nu+3)}{8I_{yy}(\nu+1)}$

剪应力 $\sigma_{zy} = -\frac{Pxy(2\nu+1)}{4I_{yy}(\nu+1)}$

正应力没有变化。

## 4.5 矩形截面悬臂梁

### 4.5.1 问题设定

假设三维悬臂梁具有均匀的矩形截面，尺寸为 $2b \times 2h$，如图 4.4 所示。它在梁的右端受到向下的力作用，且不受体力作用。截面区域 $\Omega$ 是一个由两对平行直边 $\Gamma$ 界定的矩形。我们希望在笛卡尔坐标系中获得梁的应力解。

梁截面边界 $\Gamma$ 的几何表达式可以写为

$(x^2 - h^2)(y^2 - b^2) = 0$ (4.75)

其中 $h$ 和 $b$ 是梁截面的半高和半底宽。我们特意让 $P$ 沿 $x$ 轴方向并通过右端截面的形心，这样悬臂梁中就不会产生扭转变形。

![](img/1efa499e54f125ba967a3ee5769e0525_193_0.png)

如果 $P$ 不通过形心，则 $P$ 产生的扭矩（关于 $z$ 轴）可以单独作为一个扭转问题处理，其解可以在参考文献 [5] 的第 9 章中找到。因此，我们的重点将仅放在 $P$ 引起的弯曲效应上。

由于矩形截面是对称的，我们的推导从方程 (4.66) 开始。因此，我们需要找到一个满足方程 (4.67) 的函数 $f(y)$。然而，矩形截面边界由线段组成，这使得找到一个单片函数 $f(y)$ 变得困难。因此，我们将分阶段进行。

### 4.5.2 流函数的确定

首先，考虑边界 $y = \pm b$，其中 $\frac{dy}{ds} = 0$。我们简单地设 $f(y) = \frac{Ph^2}{I_{yy}}$，这是一个常数。方程 (4.66) 变为

$$\nabla^2 \psi = \frac{2\nu P}{(1+\nu)I_{yy}} y \quad \in \Omega$$
$$\frac{\partial \psi}{\partial s} = 0 \quad \text{at } y = \pm b \quad \text{on } \Gamma$$
(4.76)

使用方程 (4.69)，剪应力可以表示为

$$\sigma_{zx} = \frac{1}{2} \frac{\partial \psi}{\partial y} + \frac{P(h^2 - x^2)}{2I_{yy}}$$
$$\sigma_{zy} = -\frac{1}{2} \frac{\partial \psi}{\partial x}$$
(4.77)

其中 $\psi$ 满足方程 (4.76)。由于矩形截面关于 $x$ 轴和 $y$ 轴均对称，且力沿 $x$ 轴方向，因此函数 $\psi$ 必须是 $y$ 的奇函数，以确保 $\sigma_{zx}$ 的解对称；同时必须是 $x$ 的偶函数，以确保 $\sigma_{zy}$ 的解反对称。此外，$\nabla^2\psi$ 是 $y$ 的线性函数。因此，方程 (4.76) 中第一个方程的一个特解可以写成如下形式：

$$\psi = c_3 y^3 + c_1 y \qquad (4.78)$$

将方程 (4.78) 代入方程 (4.76)，可得：

$$c_3 = \frac{\nu P}{3(1+\nu)I_{yy}} \qquad (4.79)$$

现在，我们可以将函数 $\psi$ 写为：

$$\psi = \Theta + \frac{\nu P}{3(1+\nu)I_{yy}} y^3 + c_1 y \qquad (4.80)$$

其中 $\Theta$ 是 $(x, y)$ 的任意未知函数。

将方程 (4.80) 代入方程 (4.76)，我们得到：

$$\nabla^2 \Theta = 0 \quad \in \Omega$$
$$\Theta = -\frac{\nu P}{3(1+\nu)I_{yy}} y^3 - c_1 y \quad \in \Gamma \qquad (4.81)$$

我们现在得到了一个关于 $\Theta$ 的标准拉普拉斯方程。为了确保在边界 $y = \pm b$ 上 $\Theta = 0$，我们设定 $c_1$ 如下：

$$c_1 = -\frac{\nu P b^2}{3(1+\nu)I_{yy}} \qquad (4.82)$$

方程 (4.80) 变为：

$$\psi = \Theta + \frac{\nu P}{3(1+\nu)I_{yy}} (y^3 - b^2 y) \qquad (4.83)$$

显然，$\psi$ 和 $\Theta$ 仅相差一个已知函数。如果能找到 $\Theta$，我们就能确定 $\psi$。函数 $\Theta$ 更容易求解，因为它满足以下方程：

$$\nabla^2 \Theta = 0 \quad \in \Omega$$
$$\Theta = \begin{cases} 0 & \text{当 } y = \pm b \\ \frac{\nu P}{3(1+\nu)I_{yy}} (b^2 y - y^3) & \text{当 } x = \pm h \end{cases} \qquad (4.84)$$

这样的 $\Theta$ 确保了 $\psi$ 在矩形截面的所有边上均为零。我们现在的任务变成了寻找一个满足方程 (4.84) 的 $\Theta$。

由于 $\Theta$ 满足拉普拉斯方程，它必须是一个调和函数，可以使用**分离变量法**求解，因为它可以写成两个未知函数的乘积形式：

$$\Theta(x, y) = g_1(x)g_2(y) \tag{4.85}$$

其中第一个函数仅是 $x$ 的函数，第二个函数仅是 $y$ 的函数。将方程 (4.85) 代入方程 (4.84) 的第一个方程，我们得到：

$$\nabla^2\Theta = g_2(y)g_1''(x) + g_1(x)g_2''(y) = 0 \tag{4.86}$$

它可以改写为：

$$\frac{g_1''(x)}{g_1(x)} = -\frac{g_2''(y)}{g_2(y)} = \lambda^2 \tag{4.87}$$

第一项仅是 $x$ 的函数，第二项仅是 $y$ 的函数。因此，$\lambda$ 只能是一个与 $x$ 和 $y$ 均无关的未知常数。方程 (4.87) 给出两个独立的方程：

$$g_1''(x) - \lambda^2 g_1(x) = 0 \tag{4.88}$$
$$g_2''(y) + \lambda^2 g_2(y) = 0 \tag{4.89}$$

每个方程都是一个一维微分方程 (DE)。它们的解分别为：

$$g_1(x) = A \cosh(\lambda x) + B \sinh(\lambda x) \tag{4.90}$$
$$g_2(y) = C \cos(\lambda y) + D \sin(\lambda y) \tag{4.91}$$

解中包含四个常数。由于我们知道 $\psi$ 是 $y$ 的奇函数且是 $x$ 的偶函数，$\Theta$ 应具有相同的性质。因此，$g_1(x)$ 必须是偶函数，$g_2(y)$ 必须是奇函数。于是，$B = C = 0$。将方程 (4.90) 和方程 (4.91) 代入方程 (4.85)，我们得到：

$$\Theta(x, y) = A \cosh(\lambda x) \sin(\lambda y) \tag{4.92}$$

其中 $A$（吸收了 $C$）是一个待定常数，此外还有常数 $\lambda$。这通过使用方程 (4.84) 给出的边界条件来完成。上述推导可以使用以下代码片段进行验证：

```python
x, y, λ, A, B, C, D = symbols("x, y, λ, A, B, C, D")
g1 = A*sp.cosh(λ*x) + B*sp.sinh(λ*x)
g2 = C*sp.cos(λ*y) + D*sp.sin(λ*y)
θ = g1*g2
print((g1.diff(x,2)-λ**2*g1).simplify(),
      (g2.diff(y,2)+λ**2*g2).simplify(),
      (θ.diff(x,2)+θ.diff(y,2)).simplify())  # Laplace of θ
```

0 0 0

接下来，为了满足 $y = \pm b$ 处的边界条件，我们设定：

$$\lambda = \frac{n\pi}{b}, \quad n = 1, 2, 3, \dots \tag{4.93}$$

方程 (4.92) 变为：

$$\Theta(x, y) = \sum_{n=1}^{\infty} A_n \cosh \frac{n\pi x}{b} \sin \frac{n\pi y}{b} \tag{4.94}$$

利用 $x = \pm h$ 处的边界条件，我们有：

$$\sum_{n=1}^{\infty} A_n \cosh \frac{n\pi h}{b} \sin \frac{n\pi y}{b} = -\frac{\nu P}{3(1+\nu)I_{yy}}(y^3 - b^2 y) \tag{4.95}$$

为了求解上述方程中的 $A_n$，我们在两边乘以 $\sin \left(\frac{m\pi y}{b}\right)$ 并沿 $y$ 从 $-b$ 到 $b$ 积分，得到：

$$\left(A_n \cosh \frac{n\pi h}{b}\right) \underbrace{\int_{-b}^{b} \sin \frac{n\pi y}{b} \sin \frac{m\pi y}{b} dy}_{b}$$
$$= \frac{-\nu P}{3(1+\nu)I_{yy}} \int_{-b}^{b} (y^3 - b^2 y) \sin \frac{m\pi y}{b} dy$$
$$= -\frac{4\nu P}{(1+\nu)I_{yy}} \frac{(-1)^n b^4}{n^3 \pi^3} \tag{4.96}$$

这里，我们使用了 $\sin \left(\frac{n\pi y}{b}\right)$ 和 $\sin \left(\frac{m\pi y}{b}\right)$ 的积分正交性：当 $n \neq m$ 时，左边的积分为零；当 $n = m$ 时，积分为 $b$。上述方程中的积分可以使用以下代码片段完成：

```python
x, y, b = symbols("x, y, b", real=True)
m, n = symbols('m, n', integer=True, positive=True)

# The integral on the left-hand side
I_left = integrate(sp.sin(m*sp.pi*y/(b))*sp.sin(n*sp.pi*y/(b)),(y,-b,b))

# The integral on the right-hand side
I_right = integrate((y**3-b**2*y)*sp.sin(n*sp.pi*y/(b)), (y, -b, b))

display(Math(f" \\text{{Integral on the left }}={latex(I_left) }; \\;\\;\\n\\text{{Integral on the right}}}={latex(I_right)}"))
```

左侧积分 = \begin{cases} 0 & \text{当 } m \neq n \\ b & \text{否则} \end{cases}

右侧积分 = \frac{12(-1)^n b^4}{\pi^3 n^3}

因此，求得 $A_n$ 为：

$$A_n = -\frac{4\nu P b^3 (-1)^n}{(1+\nu) I_{yy} n^3 \pi^3 \cosh \frac{n\pi h}{b}} \tag{4.97}$$

## 4.5.3 流函数 $\psi$ 的最终解

函数 $\Theta$ 求得为：

$$\Theta = -\frac{4\nu P b^3}{(1+\nu) I_{yy} \pi^3} \sum_{n=1}^{\infty} \frac{(-1)^n \cosh \frac{n\pi x}{b} \sin \frac{n\pi y}{b}}{n^3 \cosh \frac{n\pi h}{b}} \tag{4.98}$$

流函数 $\psi$ 可以使用方程 (4.83) 求得：

$$\psi = \frac{\nu P}{3(1+\nu) I_{yy}} \left( (y^3 - b^2 y) - \frac{12b^3}{\pi^3} \sum_{n=1}^{\infty} \psi_n \right) \tag{4.99}$$

其中 $\psi_n$ 是无穷级数中的第 $n$ 个基项：

$$\psi_n = \frac{(-1)^n \cosh \frac{n\pi x}{b} \sin \frac{n\pi y}{b}}{n^3 \cosh \frac{n\pi h}{b}} \tag{4.100}$$

注意，在 $\psi_n$ 的分母中有一个 $n^3$ 项，这意味着它随 $n$ 立方衰减。最重要的是，双曲余弦函数具有以下泰勒展开：

$$\cosh x = 1 + \frac{x^2}{2!} + \frac{x^4}{4!} + \cdots \tag{4.101}$$

因此，方程 (4.99) 中的 $\psi_n$ 随着 $n$ 的增加而极快地趋近于零，因为阶乘的衰减速度比指数更快。所以，该级数收敛非常快。这意味着在实际计算中，我们只需要取非常少的项。此外，由于 $\psi_n$ 是一个调和函数，它关于 $x$ 和 $y$ 都是无限光滑、可微和可积的，这样的微分或积分不会影响级数的收敛性。这一性质对于我们后续需要对该级数进行微分和积分的操作非常重要。由于这种优异的收敛性，我们可以在需要时交换求和与积分或微分的顺序。

让我们用 Python 编写这些函数：

```python
x, y, z = symbols("x, y, z ", real=True)
h, b, P, v, Iyy = symbols("h, b, P, v, I_{yy}", positive=True)
n = symbols('n', integer=True, positive=True)
Sum = sp.summation; Int = sp.integrate    # re-define the operators

psi_n = sp.Function('psi_n')(x, y)    # symbol of the base function psi_n
Sigma_psi_n = sp.Function('Sigma_psi_n')(x, y)  # symbol of Sum of the base function

# define these functions (denoted with _):
psi_n_ = (-1)**n*sp.cosh(n*sp.pi/b*x)*sp.sin(n*sp.pi/b*y) / (n**3*sp.cosh(n*sp.pi/b*h))
display(Math(f"\\text{{Series term $\\psi_{{{n}}}$}}={latex(psi_n_)}"))
Sigma_psi_n_ = Sum(psi_n_, (n, 1, oo))
display(Math(f"\\text{{Summation of terms $\\Sigma\\psi_{{{n}}}$}}={latex(Sigma_psi_n_)}"))

C = v*P/(3*(1+v)*Iyy)
psi_final = C*(y**3-b**2*y - 12*b**3/sp.pi**3*Sigma_psi_n)
display(Math(f" \\text{{Final stream function $\\psi(x,y)$}}=\\n{latex(psi_final)}"))
```

级数项，$\psi_n = \frac{(-1)^n \sin\left(\frac{\pi n y}{b}\right) \cosh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}$

项的求和，$\sum \psi_n = \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{\pi n y}{b}\right) \cosh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}$

最终流函数，$\psi(x, y) = \frac{P \nu \left(-\frac{12 b^3 \sum \psi_n(x,y)}{\pi^3} - b^2 y + y^3\right)}{I_{yy} (3\nu + 3)}$

以下是级数项微分和积分的示例。需要注意的是，对 $\psi_n$ 进行不同运算的结果可能非常相似。例如：

$$\int \frac{\partial \psi_n}{\partial x} dy = -\int \frac{\partial \psi_n}{\partial y} dx \quad (4.102)$$

这个等式源于级数项函数的周期性。这种性质将在后续推导中频繁使用。读者可以花点时间研究一下代码中使用的这些运算和符号：

```python
ψndx = sp.Function('ψ_ndx')(x,y)  # define as a function
ψndx_ = ψn_.diff(x)               # with _: the expression of the function

display(Math(f" \frac{{\partial \psi_n}}{{\partial x}}={latex(ψndx_)}"))
display(Math(f" \nabla^2 \psi_n ={latex(ψn_.diff(x,2)+ψn_.diff(y,2))}"))
display(Math(f"\nabla^2 z\psi_n={latex((z*ψn_).diff(x,2)+(z*ψn_).diff(y,2))}"))

ψndxIy = sp.Function('ψ_ndxIy')(x,y)
ψndxIy_ = sp.integrate(ψn_.diff(x), y)

ψndyIx = sp.Function('ψ_ndyIx')(x,y)
ψndyIx_ = sp.integrate(ψn_.diff(y), x)

ψndxIy_, ψndyIx_  # display the expressions, both differ only by a sign
```

$$\frac{\partial \psi_n}{\partial x} = \frac{(-1)^n \pi \sin\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{b n^2 \cosh\left(\frac{\pi h n}{b}\right)}$$

$$\nabla^2 \psi_n = 0$$

$$\nabla^2 z \psi_n = 0$$

$$\left( -\frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}, \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)} \right)$$

## 4.5.4 最终剪应力解

求得 $\psi$ 后，利用公式 (4.77) 和 $f(y) = \frac{Ph^2}{I_{yy}}$，可以得到这些剪应力的最终表达式，以及之前获得的正应力：

$$\sigma_{zz} = -\frac{Px(L-z)}{I_{yy}}$$

$$\sigma_{zx} = \frac{P(h^2-x^2)}{2I_{yy}} + \frac{\nu P}{6(1+\nu)I_{yy}} \left(3y^2 - b^2 - \frac{12b^2}{\pi^2} \sum_{n=1}^{\infty} \frac{(-1)^n \cosh \frac{n\pi x}{b} \cos \frac{n\pi y}{b}}{n^2 \cosh \frac{n\pi h}{b}}\right)$$

$$\sigma_{zy} = \frac{2\nu Pb^2}{\pi^2(1+\nu)I_{yy}} \sum_{n=1}^{\infty} \frac{(-1)^n \sinh \frac{n\pi x}{b} \sin \frac{n\pi y}{b}}{n^2 \cosh \frac{n\pi h}{b}} \quad (4.103)$$

这就是承受通过形心的竖向力作用于右端的、具有均匀矩形截面的三维梁横截面上剪应力的最终解。$\sigma_{zy}$ 分量是由泊松比引起的。如果材料的泊松比为零，则该分量为零。

获取这些剪应力的 Python 表达式的代码片段如下所示。正应力与之前获得的椭圆截面梁的正应力相同：

```python
szx_final = (psi_final.diff(y)/2).simplify() + P/2/Iyy*(h**2-x**2)
szy_final = (-psi_final.diff(x)/2).simplify()
```

## 4.5.5 应力边界条件检查

在悬臂梁表面，由公式 (4.103) 可知，在 $x = \pm h$ 处 $\sigma_{zy} = 0$。然而，剪应力 $\sigma_{zx} = 0$ 在 $y = \pm b$ 处则不那么明显。其第一项显然为零。要使第二项为零，公式 (4.103) 中大括号内的项必须为零。这取决于以下无穷级数的收敛结果：

$$\sum_{n=1}^{\infty} \frac{(-1)^n \cos \frac{n\pi y}{b}}{n^2} \quad (4.104)$$

然而，SymPy 无法给出该级数的封闭形式。我们怀疑这个无穷级数收敛于以下简单的多项式：

$$\sum_{n=1}^{\infty} \frac{(-1)^n \cos \frac{n\pi y}{b}}{n^2} = \frac{\pi^2}{12} \left(3\frac{y^2}{b^2} - 1\right) \quad (4.105)$$

让我们通过数值方法验证这个等式。用于此数值“证明”的代码片段如下：

```python
# Define the series:
analytic_result = Sum((-1)**n*cos(pi*n*y/b)/(n**2), (n, 1, oo))
#display(analytic_result)  # failed to evaluate, returns the expression
N = symbols('N', integer=True, positive=True)        # use finite terms
series_N = Sum((-1)**n*cos(pi*n*y/b)/(n**2), (n, 1, N))

# Compute a numerical value of the series with finite terms:
y_val = random.random()                    # random number between 0 and 1
b_val = y_val + random.random()/2  # be sure b_val >= y_val
dic_yb = {b:b_val, N:2000}
np_series_N = lambdify(y, series_N.subs(dic_yb), "numpy")    # to numpy

numer_result = np_series_N(y_val) - np.pi**2/12*(3*(y_val/b_val)**2-1)
print('Is it close to zero?', numer_result )  # should be close to zero
```

Is it close to zero? -1.6634228612588675e-07

可以看到，应力边界条件得到了满足。在前面的代码单元中，我们使用了随机数。因此，每次执行上述代码都会产生不同的值，但都接近于零。读者可以尝试一下。这不是一个严格的证明，但应该是一个有说服力的验证。

公式 (4.105) 将在后续推导和下一章中使用。

## 4.5.6 力边界条件检查

在获得上述解的过程中，我们使用了公式 (4.40) 中的前三个方程，而忽略了其中的后三个方程。我们现在将检查所获得的应力解是否也满足后三个方程。

公式 (4.40) 中的第五和第六个方程显然满足，原因与之前提到的椭圆梁的对称性类似。

公式 (4.40) 中第四个方程的被积函数是 $\sigma_{zx}$，它是 $x$ 和 $y$ 的偶函数。其积分可能是一个值。我们需要进行积分并求出它。首先，让我们对包含级数的项和包含 $(3y^2 - b^2)$ 的项进行积分：

```python
term_coshcos = (-1)**n*sp.cosh(n*sp.pi/b*x)*sp.cos(n*sp.pi/b*y)\n/(n**2*sp.cosh(n*sp.pi/b*h))
#display(Math(f"\text{{Series term}}={term_coshcos}"))
Int = sp.integrate
int_coshcos = Int(Int(term_coshcos, (y, -b, b)), (x,-h, h)).simplify()
display(Math(f"\text{{Integral of the series}}={latex(int_coshcos)}"))

term_yb = 3*y**2 - b**2
int_yb = Int(Int(term_yb, (y, -b, b)), (x,-h, h)).simplify()
display(Math(f"\text{{Integral of $(3y^2 - b^2)$}}={latex(int_yb)}"))
```

Integral of the series = 0
Integral of $(3y^2 - b^2) = 0$
两者都为零。这意味着这个修正项不影响轴向力。让我们对公式 (4.103) 中的第一项进行积分：

```python
Iyy_ = (2*b)*(2*h)**3/12
term_1st = P/2/Iyy*(h**2-x**2)
int_1st = Int(Int(term_1st, (y, -b, b)), (x,-h,h)).subs(Iyy, Iyy_)
display(Math(f"\text{{Integral of the 1st term}}={latex(int_1st)}"))
```

Integral of the 1st term = $P$
这意味着所有的力边界条件都得到了满足。我们得出结论，所获得的解是正确的。

## 4.5.7 中性轴处的剪应力

### 4.5.7.1 通用公式

对于矩形截面，中性轴（正应力为零的位置）位于 $x = 0$。该处的剪应力变为

$$\sigma_{zx} = \frac{Ph^2}{2I_{yy}} \left\{ 1 - \frac{\nu}{3(1+\nu)} \left[ \left(\frac{b}{h}\right)^2 - 3\left(\frac{y}{h}\right)^2 + \frac{12}{\pi^2} \left(\frac{b}{h}\right)^2 \sum_{n=1}^{\infty} \frac{(-1)^n \cos \frac{n\pi y}{b}}{n^2 \cosh \frac{n\pi h}{b}} \right] \right\}$$
$$\sigma_{zy} = 0$$
(4.106)

对于高梁，最大剪应力出现在 $x = 0$ 沿线。
第一项 $\frac{Ph^2}{2I_{yy}}$ 与薄梁理论的结果相同。附加项是三维梁严格理论的修正。它代表了泊松效应。如果泊松比为零，该项消失。

当 $h \gg b$ 时，修正项相对于 $b/h$ 二次趋近于零，解趋近于薄梁理论的结果。

### 4.5.7.2 在截面中心处

在 $x = y = 0$ 处，剪应力 $\sigma_{zx}$ 为

$$\sigma_{zx} = \frac{Ph^2}{2I_{yy}} \left\{ 1 - \underbrace{\frac{\nu}{3(1+\nu)} \left(\frac{b}{h}\right)^2 \left[ 1 + \frac{12}{\pi^2} \sum_{n=1}^{\infty} \frac{(-1)^n}{n^2 \cosh \frac{n\pi h}{b}} \right]}_{\alpha, \text{ correction term}} \right\} \quad (4.107)$$

这些公式可以使用以下代码片段推导。读者可以取消注释这些行以显示公式：

```python
#display(Math(f" \text{{$x=0$}}: {latex(σzx_final.subs({x:0}))}"))
#display(Math(f" \text{{$x=0$}}: {latex(σzy_final.subs({x:0}))}"))
σzx_finalx0y = σzx_final.subs({x:0,y:0})
display(Math(f" \text{{$x=y=0$}}: {latex(σzx_finalx0y)}"))
α_correction = -ν*σzx_finalx0y.args[1].args[6]/3/pi**2/(1+ν)/h**2
display(Math(f" \text{{The correction term}}: {latex(α_correction)}"))

ν_ = 1/3; N = 100
α_correction = -ν/3/(ν + 1)*(b/h)**2*(1+12/pi**2\n    *Sum((-1)**n/(n**2*cosh(n*pi*h/b)),(n,1,N)))
print(α_correction.subs({ν:ν_, b:h    }).evalf())
print(α_correction.subs({ν:ν_, b:h/2}).evalf())
print(α_correction.subs({ν:ν_, b:h*2}).evalf())
```

$$x = y = 0: \frac{Ph^2}{2I_{yy}} - \frac{P\nu \left( 12b^3 \frac{d}{dy} \sum \psi_n(0, y) \bigg|_{y=0} + \pi^3 b^2 \right)}{6\pi^3 I_{yy} (\nu + 1)}$$

The correction term: $- \frac{\nu \left( 12b^3 \frac{d}{dy} \sum \psi_n(0, y) \bigg|_{y=0} + \pi^3 b^2 \right)}{3\pi^2 h^2 (\nu + 1)}$

-0.0746855166864324
-0.0207387720403617
-0.179827690893943

如图所示，对于泊松比为 1/3 的材料，我们发现：

- 当 $h/b = 1$ 时，修正约为 $-7.5\%$。
- 当 $h/b = 2$（非常高梁）时，修正约为 $-2.07\%$。
- 当 $h/b = 0.5$（非常宽梁）时，修正约为 $-18\%$。

薄梁理论是一种高估（偏保守）。

## 4.5.7.3 在截面的垂直边缘处

在 $x = 0$ 和 $y = b$ 处，即截面的右边缘，剪应力 $\sigma_{zx}$ 由下式给出

$$\sigma_{zx} = \frac{Ph^2}{2I_{yy}} \left\{ 1 - \frac{\nu}{3(1+\nu)} \left(\frac{b}{h}\right)^2 \left[ \frac{1}{4} - \frac{12}{\pi^2} \sum_{n=1}^{\infty} \frac{1}{n^2 \cosh \frac{n\pi h}{b}} \right] \right\} \quad (4.108)$$

这些公式可以使用以下代码片段推导出来。读者可以取消这些行的注释来显示公式：

```python
szx_finalx0yb = szx_final.subs({x:0,y:b})
display(Math(f"\text{{$x=y=b$}}: {latex(szx_finalx0yb)}"))
α_correction = -v*szx_finalx0yb.args[1].args[6]/3/pi**2/(1+v)/h**2
display(Math(f"\text{{$The correction term$}}: {latex(α_correction)}"))
#display(ψn_.diff(y).subs({x:0,y:b}))

v_ = 1/3; N = 100          # Examine special cases:
α_correction = -v/3/(v + 1)*(b/h)**2*(-2 + 12/pi**2\n                    *Sum(1/(n**2*cosh(n*pi*h/b)),(n,1,N)))
print(α_correction.subs({v:v_, b:h    }).evalf())
print(α_correction.subs({v:v_, b:h/2}).evalf())
print(α_correction.subs({v:v_, b:h*2}).evalf())
```

$$x = y = b: \frac{Ph^2}{2I_{yy}} - \frac{P\nu \left(12b^3 \frac{d}{db} \sum \psi_n(0, b) - 2\pi^3 b^2\right)}{6\pi^3 I_{yy} (\nu + 1)}$$

修正项：$- \frac{\nu \left(12b^3 \frac{d}{db} \sum \psi_n(0, b) - 2\pi^3 b^2\right)}{3\pi^2 h^2 (\nu + 1)}$

0.157829550762841
0.0415720170382042
0.495486792419625

如上所示，对于泊松比为 1/3 的材料，我们在 $x = 0$ 和 $y = b$ 处发现：

- 当 $h/b = 1$ 时，修正量约为 15.8%。
- 当 $h/b = 2$（非常高的梁）时，修正量约为 4.14%。
- 当 $h/b = 0.5$（非常宽的梁）时，修正量约为 49.5%！

换句话说，最大剪应力并不在截面的形心处，而是在两个侧边缘。如果梁很宽，这一点尤其明显！这一事实只有使用当前的三维理论才能揭示。

梁的薄梁理论严重低估了（在非常不安全的一侧）。读者可以查看本节末尾给出的截面上的剪力流。

## 4.5.8 梁中的应变

使用本构方程 (4.7) 以及正应力和剪应力，可以通过以下公式获得应变

$$\varepsilon_{zz} = \frac{\sigma_{zz}}{E} = -\frac{Px}{EI_{yy}}(L-z)$$
$$\varepsilon_{xx} = \frac{\sigma_{xx}}{E} = \frac{\nu\sigma_{zz}}{E} = -\frac{\nu Px}{EI_{yy}}(L-z)$$
$$\varepsilon_{yy} = \frac{\sigma_{yy}}{E} = \frac{\nu\sigma_{zz}}{E} = -\frac{\nu Px}{EI_{yy}}(L-z)$$
$$\gamma_{xy} = 0; \quad \gamma_{zx} = \frac{\sigma_{zx}}{G}; \quad \gamma_{zy} = \frac{\sigma_{zy}}{G}$$
(4.109)

```python
E, G, L = sp.symbols('E, G, L', positive=True) # beam parameters

σzz_final = -P/Iyy*x*(L-z) # P*q1*x*(L-z) #symmetric, q1=-1/Iyy,q2=q0=0
σxx_final = -ν*σzz_final; σyy_final = -ν*σzz_final

εxx_final = σxx_final/E # strains
εyy_final = σyy_final/E
εzz_final = σzz_final/E

γzx_final = 2*(1+ν)*σzx_final/E # γzx = σzx_final/G
γzy_final = 2*(1+ν)*σzy_final/E # γzy = σzy_final/G
γxy_final = 0*x
εzx_final = γzx_final/2
εzy_final = γzy_final/2
εxy_final = γxy_final/2
display(Math(f" \text{{ $\gamma_{{zy}}$}}= {latex(γzy_final.simplify())}"))
display(Math(f" \text{{ $\gamma_{{zx}}$}}= {latex(γzx_final)}"))
display(Math(f" \text{{ $\gamma_{{xy}}$}}= {latex(γxy_final)}"))
```

$$\gamma_{zy} = \frac{4Pb^3\nu \frac{\partial}{\partial x} \sum \psi_n(x,y)}{\pi^3 EI_{yy}}$$
$$(2\nu + 2) \left( -\frac{P\nu \left( 12b^3 \frac{\partial}{\partial y} \sum \psi_n(x,y) + \pi^3(b^2 - 3y^2) \right)}{6\pi^3 I_{yy}(\nu+1)} + \frac{P(h^2 - x^2)}{2I_{yy}} \right)$$
$$\gamma_{zx} = \frac{\dots}{E}$$
$$\gamma_{xy} = 0$$

我们确认这些应变满足这六个相容方程 (4.11)：

```python
# six compatibility equations:
εxx_final.diff(y,2) + εyy_final.diff(x,2) - γxy_final.diff(x).diff(y),\nεxx_final.diff(z,2) + εzz_final.diff(x,2) - yzx_final.diff(x).diff(z),\nεyy_final.diff(z,2) + εzz_final.diff(y,2) - yzy_final.diff(y).diff(z),\nεxy_final.diff(z,2) + εzz_final.diff(x).diff(y) \n    - εzy_final.diff(x).diff(y)- εzx_final.diff(y).diff(z),\n(εzx_final.diff(y,2) + εyy_final.diff(x).diff(z) \n    - εxy_final.diff(y).diff(z)- εzy_final.diff(x).diff(y)).simplify(),\n(εzy_final.diff(x,2) + εxx_final.diff(y).diff(z) \n    - εzx_final.diff(x).diff(y)- εxy_final.diff(x).diff(z)).simplify()
```

$$\left(0, 0, 0, 0, \frac{2Pb^3\nu \left(-\frac{\partial^3}{\partial y^3} \sum \psi_n(x, y) - \frac{\partial^3}{\partial y\partial x^2} \sum \psi_n(x, y)\right)}{\pi^3 EI_{yy}}, \frac{2Pb^3\nu \left(\frac{\partial^3}{\partial x^3} \sum \psi_n(x, y) + \frac{\partial^3}{\partial y^2\partial x} \sum \psi_n(x, y)\right)}{\pi^3 EI_{yy}}\right)$$

很容易确认最后两项也为零：

```python
(-Σψn_.diff(y,3)-Σψn_.diff(x,2).diff(y)).simplify(),\n(-Σψn_.diff(x,3)-Σψn_.diff(y,2).diff(x)).simplify()
```

(0, 0)

这意味着这组应力和应变是正确的。我们现在可以为这组给定的相容应变场找到位移。

## 4.5.9 三维梁中的位移

使用这些应变和应变-位移关系 (4.9)，我们得到以下六个偏微分方程 (PDEs)，它们将位移与获得的这些应变联系起来：

$$\frac{\partial u}{\partial x} = \varepsilon_{xx}, \quad \frac{\partial v}{\partial y} = \varepsilon_{yy}, \quad \frac{\partial w}{\partial z} = \varepsilon_{zz}$$
$$\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x} = \gamma_{xy} = 0, \quad \frac{\partial u}{\partial z} + \frac{\partial w}{\partial x} = \gamma_{zx}, \quad \frac{\partial v}{\partial z} + \frac{\partial w}{\partial y} = \gamma_{zy}$$

首先，我们可以通过使用方程 (4.32) 中的前三个方程进行积分来获得三个位移分量的一般表达式，这将引入三个未知的积分函数。代码片段如下：

```python
# Computing the displacements:

f1 = sp.Function('f1')(y,z) # integral functions
f2 = sp.Function('f2')(z,x)
f3 = sp.Function('f3')(x,y)

ug = sp.integrate(exx_final, x).collect(P*v) + f1
display(Math(f"\text{{General displacement $u_g(x,y,z)$}}={latex(ug)}"))
vg = sp.integrate(eyy_final, y).collect(P*v) + f2
display(Math(f"\text{{General displacement $v_g(x,y,z)$}}={latex(vg)}"))
wg = sp.integrate(ezz_final, z).collect(P*x*z/E/Iyy) + f3
display(Math(f"\text{{General displacement $w_g(x,y,z)$}}={latex(wg)}"))
```

一般位移 $u_g(x,y,z) = f_1(y,z) + \frac{Px^2\nu(L-z)}{2EI_{yy}}$

一般位移 $v_g(x,y,z) = f_2(z,x) + \frac{Pxy\nu(L-z)}{EI_{yy}}$

一般位移 $w_g(x,y,z) = f_3(x,y) + \frac{Pxz(-L+\frac{z}{2})}{EI_{yy}}$

接下来，为了确定这三个积分函数 $f_1(y,z)$、$f_2(z,x)$ 和 $f_3(x,y)$，我们将使用方程 (4.110) 中的最后三个方程，它们给出

```python
γzy_ = vg.diff(z)+wg.diff(y)-γzy_final
γzx_ = ug.diff(z)+wg.diff(x)-γzx_final
γxy_ = (ug.diff(y)+vg.diff(x)-γxy_final).expand() # γxy=0
display(Math(f"\text{{ $γ_{zy}$}}=\scriptsize {latex(γzy_)}=0"))
display(Math(f"\text{{ $γ_{zx}$}}=\scriptsize {latex(γzx_)}=0"))
display(Math(f"\text{{ $γ_{xy}$}}=\scriptsize {latex(γxy_)}=0"))
```

$\gamma_{zy-} = \frac{\partial}{\partial z}f_2(z,x) + \frac{\partial}{\partial y}f_3(x,y) - \frac{2Pb^3\nu(2\nu+2)\frac{\partial}{\partial x}\sum \psi_n(x,y)}{\pi^3EI_{yy}(\nu+1)} - \frac{Pxy\nu}{EI_{yy}} = 0$

$\gamma_{zx-} = \frac{\partial}{\partial z}f_1(y,z) + \frac{\partial}{\partial x}f_3(x,y)$

$-\frac{(2\nu+2)\left(-\frac{P\nu(12b^3\frac{\partial}{\partial y}\sum \psi_n(x,y)+\pi^3(b^2-3y^2))}{6\pi^3I_{yy}(\nu+1)} + \frac{P(h^2-x^2)}{2I_{yy}}\right)}{E}$

$-\frac{Px^2\nu}{2EI_{yy}} + \frac{Pz(-L+\frac{z}{2})}{EI_{yy}} = 0$

$\gamma_{xy-} = \frac{\partial}{\partial y}f_1(y,z) + \frac{\partial}{\partial x}f_2(z,x) + \frac{LPy\nu}{EI_{yy}} - \frac{Pyz\nu}{EI_{yy}} = 0$

## 4.5.10 未知函数的确定

执行微分 $\frac{\partial}{\partial z}\gamma_{zx}$ 和 $\frac{\partial}{\partial y}\gamma_{xy}$，得到关于 $f_1(y, z)$ 的两个偏微分方程：

```python
yzx_dz = yzx_.diff(z).simplify().expand()
yxy_dy = yxy_.diff(y).expand()
display(Math(f" {latex(yzx_dz)}=0"))
display(Math(f" {latex(yxy_dy)}=0"))
```

$$\frac{\partial^2}{\partial z^2}f_1(y, z) - \frac{LP}{EI_{yy}} + \frac{Pz}{EI_{yy}} = 0$$
$$\frac{\partial^2}{\partial y^2}f_1(y, z) + \frac{LP\nu}{EI_{yy}} - \frac{Pz\nu}{EI_{yy}} = 0$$

现在，对两个方程都进行两次积分，将得到函数 $f_1$ 的两个表达式，这引入了四个积分函数：

```python
h0  = sp.Function('h0')(y)
h1  = sp.Function('h1')(y)
s0  = sp.Function('s0')(z)
s1  = sp.Function('s1')(z)
f1_h = (sp.integrate(sp.integrate(yzx_dz, z) + h1, z) + h0).expand()
f1_s = (sp.integrate(sp.integrate(yxy_dy, y) + s1, y) + s0).expand()

display(f1_h.args)          # to locate these terms in the expression
display(f1_s.args)
display(Math(f" {latex(f1_h)}=0"))
display(Math(f" {latex(f1_s)}=0"))
```

$$\left( zh_1(y), \frac{Pz^3}{6EI_{yy}}, -\frac{LPz^2}{2EI_{yy}}, f_1(y, z), h_0(y) \right)$$
$$\left( ys_1(z), \frac{LPy^2\nu}{2EI_{yy}}, -\frac{Py^2z\nu}{2EI_{yy}}, f_1(y, z), s_0(z) \right)$$
$$zh_1(y) + f_1(y, z) + h_0(y) - \frac{LPz^2}{2EI_{yy}} + \frac{Pz^3}{6EI_{yy}} = 0$$
$$ys_1(z) + f_1(y, z) + s_0(z) + \frac{LPy^2\nu}{2EI_{yy}} - \frac{Py^2z\nu}{2EI_{yy}} = 0$$

为了同时满足上述两个方程，$f_1(y, z)$ 必须具有以下一般形式：

$$f_1(y, z) = a_1 + b_1y + c_1z + d_1yz - \frac{LPy^2\nu}{2EI_{yy}} + \frac{LPz^2}{2EI_{yy}} + \frac{Py^2z\nu}{2EI_{yy}} - \frac{Pz^3}{6EI_{yy}}$$

其中 $a_1, b_1, c_1$ 和 $d_1$ 是任意常数。这可以通过以下代码片段进行验证：

```python
a1, b1, c1, d1 = symbols('a1, b1, c1, d1')  # constants
f1_ = a1 + b1*y + c1*z + d1*y*z - f1_h.args[1] - f1_h.args[2] - f1_s.args[1] - f1_s.args[2]
f1_.diff(y,2).expand(), f1_.diff(z,2).expand()
```

$\left( -\frac{LP\nu}{EI_{yy}} + \frac{Pz\nu}{EI_{yy}}, \frac{LP}{EI_{yy}} - \frac{Pz}{EI_{yy}} \right)$

这与通过计算 $\frac{\partial}{\partial z}\gamma_{zx}$ 和 $\frac{\partial}{\partial y}\gamma_{xy}$ 得到的结果相同。这意味着式 (4.111) 给出的 $f_1(y, z)$ 是正确的。

类似地，进行微分 $\frac{\partial}{\partial y}\gamma_{zy}$ 和 $\frac{\partial}{\partial x}\gamma_{zx}$，应得到关于 $f_3(y, z)$ 的两个偏微分方程：

```python
yzy_dy = yzy_.diff(y).simplify().expand()
yzx_dx = yzx_.diff(x).simplify().expand()
display(yzy_dy.args)  # to locate these terms in the expression
display(yzx_dx.args)
display(Math(f"{latex(yzy_dy)}=0"))
display(Math(f"{latex(yzx_dx)}=0"))
```

$\left( -\frac{Px\nu}{EI_{yy}}, -\frac{4Pb^3\nu \frac{\partial^2}{\partial y\partial x} \sum \psi_n(x, y)}{\pi^3 EI_{yy}}, \frac{\partial^2}{\partial y^2} f_3(x, y) \right)$

$\left( \frac{2Px}{EI_{yy}}, \frac{Px\nu}{EI_{yy}}, \frac{4Pb^3\nu \frac{\partial^2}{\partial y\partial x} \sum \psi_n(x, y)}{\pi^3 EI_{yy}}, \frac{\partial^2}{\partial x^2} f_3(x, y) \right)$

$\frac{\partial^2}{\partial y^2} f_3(x, y) - \frac{4Pb^3\nu \frac{\partial^2}{\partial y\partial x} \sum \psi_n(x, y)}{\pi^3 EI_{yy}} - \frac{Px\nu}{EI_{yy}} = 0$

$\frac{\partial^2}{\partial x^2} f_3(x, y) + \frac{4Pb^3\nu \frac{\partial^2}{\partial y\partial x} \sum \psi_n(x, y)}{\pi^3 EI_{yy}} + \frac{Px\nu}{EI_{yy}} + \frac{2Px}{EI_{yy}} = 0$

现在，对上述两个方程进行两次积分，将得到函数 $f_3$ 的两个表达式。为简化此积分过程，涉及级数 $\sum \psi_n(x, y)$ 的项被分离出来单独积分。我们注意到

$\int \int \frac{\partial^2}{\partial y\partial x} \sum \psi_n(x, y) dydy = - \int \int \frac{\partial^2}{\partial x\partial y} \sum \psi_n(x, y) dxdx \quad (4.112)$

或

$$\underbrace{\int \frac{\partial}{\partial x} \sum \psi_n(x, y) dy}_{\psi_{ndxIy}} = - \int \frac{\partial}{\partial y} \sum \psi_n(x, y) dx \qquad (4.113)$$

这可以通过以下代码片段进行确认：

```python
\psi_{ndxIy\_} = Int(\psi_{n\_}.diff(x), y)
\psi_{ndyIx\_} = Int(\psi_{n\_}.diff(y), x)
\psi_{ndxIy\_}, \psi_{ndyIx\_
```

$$\left( -\frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}, \quad \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)} \right)$$

```python
# Define the integrated isolated term:
\Sigma\psi_{ndxIy} = sp.Function('\Sigma\psi_{\{ndxIy\}}')(x,y)
term_\psi_{ndxIy} = 4*P*b**3*\nu*\Sigma\psi_{ndxIy}/pi**3/E/Iyy
term_\psi_{ndxIy} = 4*P*b**3*\nu*Sum(\psi_{ndxIy\_},(n,1,oo))/pi**3/E/Iyy
display(Math(f" \text{{The integrated isolated term: $\Sigma\psi_{\{ndxIy\}}$}}=\n{latex(term_\psi_{ndxIy})}"))
```

积分后的分离项：

$$\sum \psi_{ndxIy} = \frac{4Pb^3\nu \sum_{n=1}^{\infty} -\frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}}{\pi^3 EI_{yy}}$$

我们稍后需要将此项加回到 $f_3(x, y)$ 的表达式中。

其余项的积分如下进行，这同样引入了四个积分函数：

```python
h0 = sp.Function('h0')(x) # integral functions
h1 = sp.Function('h1')(x)
s0 = sp.Function('s0')(y)
s1 = sp.Function('s1')(y)
f3_h = (Int(Int(\gamma_{zy\_dy}.args[0]+\gamma_{zy\_dy}.args[2], y)+h1, y) + h0).expand()
f3_s = (Int(Int(\gamma_{zx\_dx}.args[0]+\gamma_{zx\_dx}.args[1]+\gamma_{zx\_dx}.args[3], x)+s1, x) + s0).expand()
display(f3_h.args) # to locate these terms in the expression
display(f3_s.args)
display(Math(f" {latex(f3_h)}=0"))
display(Math(f" {latex(f3_s)}=0"))
```

$$\left( yh_1(x), \quad -\frac{Pxy^2\nu}{2EI_{yy}}, \quad f_3(x, y), \quad h_0(x) \right)$$

$\left(xs_1(y), \frac{Px^3}{3EI_{yy}}, \frac{Px^3\nu}{6EI_{yy}}, f_3(x, y), s_0(y)\right)$

$yh_1(x) + f_3(x, y) + h_0(x) - \frac{Pxy^2\nu}{2EI_{yy}} = 0$

$xs_1(y) + f_3(x, y) + s_0(y) + \frac{Px^3\nu}{6EI_{yy}} + \frac{Px^3}{3EI_{yy}} = 0$

$f_3(x, y)$ 必须同时满足上述两个方程（包括涉及 $\sum \psi_n(x, y)$ 的项），其形式必须如下：

$f_3(x, y) = a_3 + b_3x + c_3y + d_3xy - \frac{4Pb^3\nu \sum \psi_{nd}xI_y}{\pi^3EI_{yy}} - \frac{Pax^3\nu}{6E} - \frac{Paxy^2\nu}{2E} - \frac{Px^3\nu}{3EI_{yy}} - \frac{Px^3}{3EI_{yy}}$

这里，我们已将积分后的分离项加回。以下代码片段定义了 $f_3(x, y)$ 并进行了验证：

```python
# Define $f_3(x, y)$:
a3, b3, c3, d3 = symbols('a3, b3, c3, d3') # constants

f3_ = a3 + b3*x + c3*y + d3*x*y + term_\psi ndxIy_ - f3_h.args[1] -f3_s.args[1]-f3_s.args[2]

# Validation:
display(Math(f"\frac{{\partial^2f_3}}{{\partial y^2}}={latex(f3_.diff(y,2).expand())}}"))
display(Math(f"\frac{{\partial^2f_3}}{{\partial x^2}}={latex(f3_.diff(x,2).expand())}}"))
```

$\frac{\partial^2 f_3}{\partial y^2} = \frac{4Pb\nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{n \cosh\left(\frac{\pi hn}{b}\right)}}{\pi EI_{yy}} + \frac{Px\nu}{EI_{yy}}$

$\frac{\partial^2 f_3}{\partial x^2} = -\frac{4Pb\nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{n \cosh\left(\frac{\pi hn}{b}\right)}}{\pi EI_{yy}} - \frac{Px\nu}{EI_{yy}} - \frac{2Px}{EI_{yy}}$

结果与之前使用 $\frac{\partial}{\partial y}\gamma_{zy}$ 和 $\frac{\partial}{\partial x}\gamma_{zx}$ 得到的结果相同。

将 $f_3(x, y)$ 代入 $\gamma_{zy}$ 的表达式，将 $f_1(x, y)$ 代入 $\gamma_{xy}$ 的表达式。然后，进行两个积分，我们得到 $f_2(x, y)$ 的两个表达式。此过程将引入新的积分函数。代码片段如下：

```python
display(γzy_.args)
display(γxy_.args)
display(Math(f" \text{{ $\gamma_{{zy}}$_}}= {latex(γzy_)}=0"))
display(Math(f" \text{{ $\gamma_{{xy}}$_}}= {latex(γxy_)}=0"))
```

$$\left( -\frac{Pxy\nu}{EI_{yy}}, -\frac{2Pb^3\nu(2\nu+2)\frac{\partial}{\partial x}\sum \psi_n(x,y)}{\pi^3 EI_{yy}(\nu+1)}, \frac{\partial}{\partial z}f_2(z,x), \frac{\partial}{\partial y}f_3(x,y) \right)$$

$$\left( \frac{LPy\nu}{EI_{yy}}, -\frac{Pyz\nu}{EI_{yy}}, \frac{\partial}{\partial y}f_1(y,z), \frac{\partial}{\partial x}f_2(z,x) \right)$$

$$\gamma_{zy} = \frac{\partial}{\partial z}f_2(z,x) + \frac{\partial}{\partial y}f_3(x,y) - \frac{2Pb^3\nu(2\nu+2)\frac{\partial}{\partial x}\sum \psi_n(x,y)}{\pi^3 EI_{yy}(\nu+1)} - \frac{Pxy\nu}{EI_{yy}} = 0$$

$$\gamma_{xy-} = \frac{\partial}{\partial y}f_1(y,z) + \frac{\partial}{\partial x}f_2(z,x) + \frac{LPy\nu}{EI_{yy}} - \frac{Pyz\nu}{EI_{yy}} = 0$$

```python
h0 = sp.Function('h0')(x) # integral function of x
# f2(z,x) with h(x):
f2_h = (sp.integrate(-γzy_.args[0]-γzy_.args[1]-f3_.diff(y), z) + h0)
display(Math(f" \text{{$f_2(x, z)$}}={latex(f2_h.simplify())}"))

s0 = sp.Function('s0')(z) # integral function of z
# f2(x, z) with s(z)
f2_s = (sp.integrate(-γxy_.args[0]-γxy_.args[1] - f1_.diff(y), x) + s0)
display(Math(f" \text{{$f_2(x, z)$}}={latex(f2_s.expand())}"))
```

$$f_2(x, z) = -c_3z - d_3xz + h_0(x) + \frac{4Pb^3z\nu\frac{\partial}{\partial x}\sum \psi_n(x,y)}{\pi^3 EI_{yy}}$$
$$- \frac{4Pb^2z\nu \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n z}{b}\right)}{n^2 \cosh\left(\frac{\pi h n}{b}\right)}}{\pi^2 EI_{yy}}$$

$$f_2(x, z) = -b_1x - d_1xz + s_0(z)$$

这两个涉及 $\psi_n$ 的项相互抵消。这是因为

```python
display(Math(f"\frac{{\partial}}{{\partial x}}\sum\psi_n(x,y)={latex(\psi_n_.diff(x))}"))
```

$$\frac{\partial}{\partial x} \sum \psi_n(x,y) = \frac{(-1)^n \pi \sin\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{b n^2 \cosh\left(\frac{\pi h n}{b}\right)}$$

$f_2(x, z)$ 的这两个表达式必须相等。这只有在我们设定 $d_1 = d_3$ 并设定积分函数 $h(x) = -b_1x$ 时才能成立。

因此，$f_2(x, z)$ 可以写成

$$f_2(x, z) = a_2 - b_1x - c_3z - d_1xz \quad (4.115)$$

以下代码片段定义了 $f_2(x, y)$。由于我们已经得到了所有积分函数 $f_1$、$f_2$ 和 $f_3$，我们现在可以更新位移的表达式：

```python
a2 = symbols('a2 ')  # constant

f2_ = a2 -b1*x - c3*z - d1*x*z
ug =  sp.integrate(exx_final, x) +  f1_  # general displacements
vg =  sp.integrate(eyy_final, y) +  f2_
wg = (sp.integrate(ezz_final, z) +  f3_).subs(d3,d1)
display(Math(f" \text{{ $u_g$}}= \scriptsize {latex(ug)}"))
display(Math(f" \text{{ $v_g$}}= \scriptsize {latex(vg)}"))
display(Math(f" \text{{ $w_g$}}= \scriptsize {latex(wg)}"))
```

$$u_g = a_1 + b_1y + c_1z + d_1yz - \frac{LPy^2\nu}{2EI_{yy}} + \frac{LPz^2}{2EI_{yy}} + \frac{Py^2z\nu}{2EI_{yy}} - \frac{Pz^3}{6EI_{yy}} + \frac{x^2(LP\nu - Pz\nu)}{2EI_{yy}}$$

$$v_g = a_2 - b_1x - c_3z - d_1xz + \frac{Pxy\nu(L-z)}{EI_{yy}}$$

$$w_g = a_3 + b_3x + c_3y + d_1xy - \frac{LPxz}{EI_{yy}} + \frac{4Pb^3\nu \sum_{n=1}^{\infty} - \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{n^3 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^3 EI_{yy}} - \frac{Px^3\nu}{6EI_{yy}} - \frac{Px^3}{3EI_{yy}} + \frac{Pxy^2\nu}{2EI_{yy}} + \frac{Pxz^2}{2EI_{yy}}$$

这三个剪切应变的表达式可以使用方程 (4.110) 中的最后三个方程进行更新：

```python
\gamma_{zy} = (vg.diff(z)+wg.diff(y)).collect(x).collect(y).collect(z)
\gamma_{zx} = (ug.diff(z)+wg.diff(x)).collect(x).collect(y).collect(z)
\gamma_{xy} = (ug.diff(y)+vg.diff(x)).collect(x).collect(y).collect(z)
display(Math(f" \text{{ $\gamma_{zy}$}}= {latex(\gamma_{zy})}"))
display(Math(f" \text{{ $\gamma_{zx}$}}= {latex(\gamma_{zx}.simplify())}"))
display(Math(f" \text{{ $\gamma_{xy}$}}= {latex(\gamma_{xy}.simplify())}"))
```

$$\gamma_{zy} = \frac{4Pb^3\nu \sum_{n=1}^{\infty} \frac{(-1)^n \pi \sin\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{bn^2 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^3 EI_{yy}}$$

$$\gamma_{zx} = b_3 + c_1 + 2d_1y - \frac{4Pb^2\nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \cosh\left(\frac{\pi nx}{b}\right)}{n^2 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^2 EI_{yy}} - \frac{Px^2\nu}{EI_{yy}} - \frac{Px^2}{EI_{yy}} + \frac{Py^2\nu}{EI_{yy}}$$

$$\gamma_{xy} = 0$$

应变 $\gamma_{zy}$ 和 $\gamma_{xy}$ 与我们之前得到的最终应变相同。然而，$\gamma_{zx}$ 不同。它包含三个带有未知常数的项，这些常数是在计算位移的积分过程中引入的。由于应变必须与最终应变匹配，我们可以利用这个条件来确定这三个常数之间的关系：

```python
b3_c1 = (yzx_final - yzx).subs({x:0,y:0}).simplify().expand()
display(b3_c1)
```

$$-b_3 - c_1 - \frac{4Pb^3\nu \frac{d}{dy} \sum \psi_n(0,y) \bigg|_{y=0}}{\pi^3 EI_{yy}} + \frac{4Pb^2\nu \sum_{n=1}^{\infty} \frac{(-1)^n}{n^2 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^2 EI_{yy}} - \frac{Pb^2\nu}{3EI_{yy}} + \frac{Ph^2\nu}{EI_{yy}} + \frac{Ph^2}{EI_{yy}}$$

涉及 $\psi_n$ 的这两项相互抵消，因为

```python
psi_n_.diff(y).subs({x:0,y:0})
```

$$\frac{(-1)^n \pi}{bn^2 \cosh\left(\frac{\pi hn}{b}\right)}$$

我们通过排除这两项找到了 $b_3$。这些项可以通过以下方式查看：

```python
b3_c1.args  # to view these terms
```

$$\left(-b_3, -c_1, \frac{Ph^2}{EI_{yy}}, \frac{Ph^2\nu}{EI_{yy}}, -\frac{Pb^2\nu}{3EI_{yy}}, -\frac{4Pb^3\nu \frac{d}{dy} \sum \psi_n(0,y) \bigg|_{y=0}}{\pi^3 EI_{yy}}, \frac{4Pb^2\nu \sum_{n=1}^{\infty} \frac{(-1)^n}{n^2 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^2 EI_{yy}}\right)$$

$b_3$ 的表达式是使用以下代码片段形成的，然后用于计算剪切应变 $\gamma_{zx}$：

```python
b3_ = b3_c1.args[1] + b3_c1.args[2] + b3_c1.args[3] + b3_c1.args[4]
display(Math(f" \text{{$b_{{3}}$}}={latex(b3_)}"))
\gamma zx = \gamma zx.subs({b3:b3_})
display(Math(f" \text{{$\gamma_{{zx}}$}}=\scriptsize {latex(\gamma zx)}"))
```

$$b_3 = -c_1 - \frac{Pb^2\nu}{3EI_{yy}} + \frac{Ph^2\nu}{EI_{yy}} + \frac{Ph^2}{EI_{yy}}$$

$$\gamma_{zx} = 2d_1y + x^2 \left( -\frac{P\nu}{EI_{yy}} - \frac{P}{EI_{yy}} \right) + \frac{4Pb^3\nu \sum_{n=1}^{\infty} \frac{(-1)^n \pi \cos\left(\frac{\pi ny}{b}\right) \cosh\left(\frac{\pi nx}{b}\right)}{bn^2 \cosh\left(\frac{\pi hn}{b}\right)}}{\pi^3 EI_{yy}} - \frac{Pb^2\nu}{3EI_{yy}} + \frac{Ph^2\nu}{EI_{yy}} + \frac{Ph^2}{EI_{yy}} + \frac{Py^2\nu}{EI_{yy}}$$

应变 $\gamma_{zx}$ 仍然有一项 $2d_1y$，这在它的最终解中并不存在。因此，$d_1$ 必须设为零。

```python
\gamma zx = \gamma zx.subs({d1:0})
(\gamma zx_final - \gamma zx).simplify()  # Check again
```

$$-\frac{4Pb^2\nu \left( b\frac{\partial}{\partial y}\sum \psi_n(x, y) - \pi \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \cosh\left(\frac{\pi nx}{b}\right)}{n^2 \cosh\left(\frac{\pi hn}{b}\right)} \right)}{\pi^3 EI_{yy}}$$

这是零，因为：

```python
\psi n_.diff(y)
```

$$\frac{(-1)^n \pi \cos\left(\frac{\pi ny}{b}\right) \cosh\left(\frac{\pi nx}{b}\right)}{bn^2 \cosh\left(\frac{\pi hn}{b}\right)}$$

现在，从位移的一般表达式中获得的所有应变都是正确的。

## 4.5.11 最终位移解

接下来，我们需要确定位移表达式中常数 $a_i$、$b_i$ 和 $c_i$ 的关系。将这些常数的关系代回位移表达式，我们得到位移的一般形式如下：

```python
ug = ug.subs({d1:0, b3:b3_}).expand()
vg = vg.subs({d1:0, b3:b3_}).expand()
wg = wg.subs({d1:0, b3:b3_}).expand().collect(E*Iyy)
display(Math(f" \text{{ Displacement $u_{g}$}}=\small {latex(ug)}"))
display(Math(f" \text{{ Displacement $v_{g}$}}=\small {latex(vg)}"))
wg_ = r"\small{\text{Displacement $w_{g}$}=" + latex(wg)\n    .replace('+ P h^{2} x v', '\ + P h^{2} x v') + "}"
display(Math(wg_))
```

位移，$u_g = a_1 + b_1y + c_1z + \frac{LPx^2\nu}{2EI_{yy}} - \frac{LPy^2\nu}{2EI_{yy}} + \frac{LPz^2}{2EI_{yy}} - \frac{Px^2z\nu}{2EI_{yy}} + \frac{Py^2z\nu}{2EI_{yy}} - \frac{Pz^3}{6EI_{yy}}$

位移，$v_g = a_2 - b_1x - c_3z + \frac{LPxy\nu}{EI_{yy}} - \frac{Pxyz\nu}{EI_{yy}}$

位移，
$w_g = a_3 - c_1x + c_3y + \frac{-LPxz + \frac{4Pb^3\nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos(\frac{\pi n y}{b}) \sinh(\frac{\pi n x}{b})}{n^3 \cosh(\frac{\pi h n}{b})}}{\pi^3} - \frac{Pb^2z\nu}{3} + Ph^2x\nu + Ph^2x - \frac{Px^3\nu}{6} - \frac{Px^3}{3} + \frac{Pxy^2\nu}{2} + \frac{Pxz^2}{2}}{EI_{yy}}$

这些表达式中仍然有六个未知常数。它们代表了三维梁的刚体运动。它有六个自由度：三个平移自由度，由 $a_1$、$a_2$ 和 $a_3$ 表示；三个旋转自由度，由 $b_1$、$c_1$ 和 $c_3$ 表示。假设梁在 $(0,0,0)$ 处不移动，并且位移的斜率在原点处也为零，我们有以下位移边界条件：

$u = v = w = 0$
$\frac{\partial u}{\partial z} = \frac{\partial v}{\partial x} = \frac{\partial w}{\partial y} = 0$

这六个条件可以用来确定这六个常数：

```python
# enforcing DBCs:
dic0 = {x:0, y:0, z:0}
abc_sln = sp.solve([ug.subs(dic0), vg.subs(dic0), wg.subs(dic0),
                    ug.diff(z).subs(dic0), vg.diff(x).subs(dic0),
                    wg.diff(y).subs(dic0)], [a1, a2, a3, b1, c1, c3 ])
abc_sln
```

$\{a_1 : 0, a_2 : 0, a_3 : 0, b_1 : 0, c_1 : 0, c_3 : 0\}$

位移的最终解通过以下方式找到：

```python
abc_sln[a3] = 0; abc_sln[c3] = 0
u = ug.subs(abc_sln).simplify().collect(3*L).collect(v)
v = vg.subs(abc_sln).expand().simplify()
w = wg.subs(abc_sln).expand().collect(P/E/Iyy).collect(h**2)

#display(Math(f"\text{{Final displacement solution $u$}}={latex(u)}"))
#display(Math(f"\text{{Final displacement solution $v$}}={latex(v)}"))
#display(Math(f"\text{{Final displacement solution $w$}}="))
#display(w)
```

最终的位移结果重新整理如下：

$$u(x, y, z) = \frac{Pz^2}{6EI_{yy}}(3L - z) + \frac{P\nu}{2EI_{yy}}(x^2 - y^2)(L - z)$$

$$v(x, y, z) = \frac{P\nu xy(L - z)}{EI_{yy}}$$

$$w(x, y, z) = \frac{P}{EI_{yy}} \left( -\frac{4b^3\nu}{\pi^3} \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{n^3 \cosh\left(\frac{\pi hn}{b}\right)} \right)$$
$$+ \frac{P}{EI_{yy}} \left( -Lxz - \frac{b^2x\nu}{3} + h^2x(\nu + 1) - \frac{x^3}{6}(\nu + 2) + \frac{x}{2}(y^2\nu + z^2) \right)$$

$$(4.117)$$

梁挠度 $u$ 表达式中的第一项是使用薄梁理论 [5] 找到的。$u$ 中的另一项以及 $v$ 和 $w$ 的表达式只能从我们的三维理论中获得。梁轴向位移 $w$ 由两项组成：一项是标准多项式形式，另一项是快速收敛级数中的谐波项。多项式项是三阶的，这与上一章研究的二维悬臂梁类似。三维严谨理论导致轴向位移相当复杂。基于我们的三维理论，平面保持平面假设是不正确的。

## 4.5.12 支撑端沿向的位移

支撑端沿向的位移分布可以通过设置 $z = 0$ 来计算：

## 4.5.13 三维梁的曲率

与之前类似，弯曲梁的曲率可以通过挠度 $u$ 的二阶导数来计算：

$$\frac{\partial^2 u}{\partial z^2} = \frac{P(L-z)}{EI_{yy}}; \quad \frac{\partial^2 u}{\partial y^2} = -\frac{P\nu(L-z)}{EI_{yy}}; \quad \frac{\partial^2 u}{\partial x^2} = \frac{P\nu(L-z)}{EI_{yy}}$$

第一个表达式与细梁理论的曲率相同。另外两个表达式只能从三维弹性理论中获得，它们源于泊松比。

我们最终找到了受端部力作用的矩形截面三维梁的完整解集，包括应力、应变和位移。这组精确解可作为评估数值方法的基准。

## 4.5.14 流函数的绘制

我们编写以下代码，使用公式 (4.99) 计算梁矩形截面上的流函数：

```python
def sf_Psi(b, h, nu, P, x, y, n_end = 21):
    '''Compute the steam function Psi for shear stresses on a
       rectangular cross-section of a cantilever with end load P.
       It is effectively a series solution to a 2D Laplace PDE with
       boundary conditions.
    b:        half-height of the domain
    h:        half-width  of the domain
    P:        constant - force P at the end of the cantilever
    n_end:    terms used in the series of the solution
    x and y: point at which the solution to be found.'''

    I = (2*b)*(2*h)**3/12
    C = nu*P/(3*(1+nu)*I)
    sum1 = 0.0
    for n in range(1, n_end):
        sum1 += (-1)**n/(n**3*np.cosh(n*np.pi*h/b))*\
                np.cosh(n*np.pi*x/b)*np.sin(n*np.pi*y/b)

    Psi = C*(y**3-b**2*y)-12*b**3/sp.pi**3*sum1
    return C*sum1
```

```python
# 流函数的绘制：

plt.rcParams['figure.dpi'] = 500
h, b, L, z = 2., 1., 1., 1/2              # 定义几何值
P, E, v, n_end = 100, 1., 1/3, 21        # 定义参数

xl, xr, dx = -h, h, 0.09
yl, yr, dy = -b, b, 0.09

X = np.arange(xl, xr+dx, dx)
Y = np.arange(yl, yr+dy, dy)
X, Y = np.meshgrid(X, Y)
xn, yn = X.shape
ψ = X*0
W = X*0
```

![](img/1efa499e54f125ba967a3ee5769e0525_220_0.png)

图 4.5. 矩形截面上剪应力矢量流函数的示意图。

```python
for xk in range(xn):
    for yk in range(yn):
        ψ[xk, yk] = sf_Psi(b, h, v, P, X[xk,yk], Y[xk,yk], n_end=n_end)

fig = plt.figure()      # 创建一个3D图
plt.ioff()
#plt.ion()              # 取消注释以显示绘图
ax = fig.add_subplot(211, projection='3d')
surf = ax.plot_surface(X,Y,ψ-0.7,rstride=1,cstride=1,cmap='viridis')
ax.set_xlim(-4, 2)
ax.set_ylim(-3.5, 1.)
ax.set_zlim(-5, 2.5)
ax.zaxis.line.set_visible(False)
ax.yaxis.pane.fill = False  # 移除z轴的背景面板
ax.grid(False);
#plt.show()             # 取消注释以显示绘图
```

图 4.5 绘制了受右端力作用的悬臂梁截面上剪应力矢量的流函数。

## 4.6 复习题

- 1. 考虑一个具有任意几何区域（可能包含孔洞）的三维实体，其边界为光滑边界或分段光滑凸边界。该实体不受体力作用，并在所有这些边界上受到压力 $p$。证明应力状态

$$\sigma_{xx} = \sigma_{yy} = \sigma_{zz} = -p$$
$$\sigma_{yz} = \sigma_{xz} = \sigma_{yz} = 0$$

满足所有必要的方程和条件，因此是该问题的精确应力解。

- 2. 考虑一个具有椭圆截面的三维梁。使用公式 (4.116) 给出的位移边界条件，推导位移一般形式的公式。

## 4.7 结束语

本章详细讨论了求解受不同载荷作用的三维梁的应力法。对于受端部力作用的梁这一具有挑战性的问题，可以提出以下几点说明：

- 1. 一般问题被分为两部分：由扭转引起的剪应力和由弯曲引起的剪应力。扭转问题已在先前解决 [5]，使我们能够专注于求解由弯曲引起的剪应力。
- 2. 基本的求解策略是使用流函数来构造部分剪应力。
- 3. 为了找到位移解，介绍了处理二维未知函数的技术。
- 4. 据作者所知，本章首次获得了矩形截面三维梁中位移和应力的完整闭合形式精确公式集。这些公式部分与参考文献 [2] 第7章给出的公式一致。
- 5. 所获得的应力和位移的精确解可作为评估数值方法的基准。在现有文献中，三维问题的精确解非常罕见。因此，我们相信本章提出的精确解是宝贵的补充。

下一章将介绍三维问题的位移法。

## 参考文献

- [1] Z.L. Xu, *Elasticity*, Vol. 1 & 2, People's Publisher, China, 1979.
- [2] A.P. Boresi, K. Chong and J.D. Lee, *Elasticity in Engineering Mechanics*, John Wiley & Sons, New York, 2010.
- [3] A.I. Lure, *Theory of Elasticity. Foundations of Engineering Mechanics*, Springer, Berlin, 2005.
- [4] S. Timoshenko and J.N. Goodier, *Theory of Elasticity*, McGraw-Hill, New York, 1970. Available online http://books.google.com/books?id=yFISAAAAIAAJ&dq=theory+of+elasticity&ei=ICiKSsr3G4jwkQSbxMyPCg.
- [5] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [6] A.P. Boresi, R.J. Schmidt and O.M. Sidebottom, *Advanced Mechanics of Materials*, John Wiley & Sons, New York, 1985.
- [7] G.R. Liu, *Vector Calculus: Formulation, Applications, and Python Codes*, World Scientific, New Jersey, 2025.

# 第5章

# 三维固体的位移法

```python
# 将光标放在此单元格中，然后按 Ctrl+Enter 导入依赖项。
import sys
sys.path.append('../grbin/')  # 更改为您系统中的目录

from commonImports import *  # 从 '../grbin/' 导入依赖项
import grcodes as gr  # 导入作者的模块
importlib.reload(gr)  # 当 grcodes 被修改时，重新加载它

from continuum_mechanics.solids import sym_grad
init_printing(use_unicode=True)  # 用于类似Latex的高质量打印
np.set_printoptions(precision=4, suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

本章讨论在笛卡尔坐标系下使用位移法求解三维（3D）固体力学问题。

位移法将位移作为主要变量。它们首先构建位移解，然后用它来推导应变和应力。因此，这个过程更直接，因为应变和应力可以通过微分获得，这比不定积分容易得多。此外，微分不会引入额外的未知量（如应力法中的积分函数和常数）。

位移法在一维问题中效果极佳，如参考文献 [1] 所示。然而，对于更高维度（二维和三维）的问题，由于存在多个未知位移分量，再加上应力边界条件（SBCs），挑战随之而来。位移的控制方程构成一组偏微分方程（PDEs）。关键思想是避免直接求解这组PDE，而是通过假设位移是具有未知常数的已知基函数的线性组合[2]，然后用于求应力。这些未知常数可以通过各种条件逐步确定。这一过程在第3章中已针对二维固体进行了详细阐述。

本章讨论的有限三维域的位移法由作者提出。其过程与二维固体大体相同，但除了多项式基函数外，我们还需要特殊的基函数作为增强。我们将演示如何将此方法应用于求解具有有限尺寸的三维问题。这一思想类似于现代数值方法中使用的思想，例如有限元法[3]、光滑有限元法[4]和无网格法[5]。

还有一些特殊技术可以将问题简化为类一维问题。一种有效的方法是找到一个或多个适当的特殊函数，例如位移势函数或位移函数。然后，位移分量可以写成这些函数的导数。这与使用应力函数的应力方法有些相似。我们将演示如何将其应用于求解具有无限尺寸的三维问题。关于这些技术，我们参考教材[6]。

处理此问题所需的必要方程在上一章开头给出。我们将直接使用它们，而不在此推导。感兴趣的读者请参阅[1]了解推导过程。

## 5.1 受压的三维半空间

让我们从一个可以简化为一维问题的简单三维问题开始。然后，我们将使用类似于第3章中针对二维问题提出的位移法，逐步求解它。

### 5.1.1 问题设置

考虑一个三维（3D）半空间。它在整个顶表面承受分布力 $q$ 和垂直体力 $b_z$，如图5.1所示。我们的目标是找到半空间中的应力和位移分布。

### 5.1.2 问题分析

由于压力在三维半空间的整个无限表面上是均匀的，并且重力在任何平行于 $x$-$y$ 平面的平面内都不变化，因此任何垂直平面都是对称平面。因此，位移 $u$ 和 $v$ 在整个域内将为零。

$$u(x, y, z) = 0; \quad v(x, y, z) = 0 \tag{5.1}$$

唯一的非零位移是 $w$，它在任何 $x$-$y$ 平面内都不变化。因此，$w$ 仅是 $z$ 的函数。前两个平衡方程（方程4.16）自动满足，第三个方程变为

$$(2G + \lambda) \frac{\partial^2 w}{\partial z^2} + b_z(z) = 0 \tag{5.2}$$

或

$$\frac{\partial^2 w}{\partial z^2} = -\frac{b_z(z)}{2G + \lambda} \tag{5.3}$$

这个三维半空间问题本质上是一维的。它类似于参考文献[1]第7章讨论的杆的一维应变问题。唯一的区别是，一维应变问题在一个方向上有约束，而这里在 $x$ 和 $y$ 方向（因此在所有方向）都存在约束。由于方程（5.3）是一维的，对于任何可积的体力 $b_z$，都可以解析求解。

### 5.1.3 通过不定积分的标准方法

让我们使用标准方法来解决这个问题，假设 $b_z$ 是常数。对方程（5.3）积分两次，我们得到

$$w = -\frac{b_z}{2(2G + \lambda)} z^2 + c_0 z + c_1 \tag{5.4}$$

其中 $c_0$ 和 $c_1$ 是在两个积分阶段引入的两个积分常数。这些常数可以使用半空间顶表面的应力边界条件（SBC）和位移边界条件（DBC）来确定。这个过程直接得出解。这里的关键点是，这种标准方法适用于用位移表示的一维偏微分方程（PDE）。当PDE是多维时，积分过程可能变得复杂，因为这些未知常数变成了未知函数。此外，由于有多个位移分量，分离积分变量可能具有挑战性。因此，需要替代方法。

### 5.1.4 无需不定积分的位移法

在我们的位移法中，我们不对用位移表示的偏微分方程（5.3）进行不定积分。求解过程包括以下四个主要步骤。

#### 5.1.4.1 步骤1：假设位移

我们直接假设位移 $w$ 具有以下一般形式：
$$w = c_0 + c_1 z + c_2 z^2 \tag{5.5}$$
其中 $[1 \quad z \quad z^2]^\top$ 是单项式基函数，$c_0$、$c_1$ 和 $c_2$ 是未知常数。换句话说，位移 $w$ 是多项式基函数的线性组合。以下代码片段构建了位移：

```python
z, d = sp.symbols('z, d', nonnegative=True) # Coordinate
G, λ, ν = sp.symbols('G, λ, ν', positive=True) # Material constants
c0, c1, c2 = sp.symbols('c0, c1, c2', real=True) # unknown constants
bz, q, n3 = sp.symbols('b_z, q, n_3') # forces

σxx, σyy, σzz = sp.symbols('σ_xx, σ_yy, σ_zz') # stresses
cs = sp.Matrix([c0, c1, c2]) # unknown constants
w_bfs = sp.Matrix([1, z, z**2]) # Basis functions for displacement
display(Math(f"\text{{Basis function for w, w_bfs}}={latex(w_bfs.T)}"))

wg = (cs.T@Matrix(w_bfs))[0] # assumed displacement
display(Math(f"\text{{Assumed general displacement $w_g(z)$}}=\n{latex(wg)}"))
```

w 的基函数，w_bfs = $[1 \quad z \quad z^2]$

假设的一般位移 $w_g(z) = c_0 + c_1 z + c_2 z^2$

假设的位移包含三个未知常数。

#### 5.1.4.2 步骤2：使用位移边界条件

假设 $w(z)|_{z=d} = 0$，这意味着深度 $z = d$ 处的点作为测量位移的参考点，如图5.1所示。那么我们有

$$w(z)\bigg|_{z=d} = c_2 d^2 + c_1 d + c_0 = 0 \qquad (5.6)$$

这个位移边界条件给出

$$c_0 = -c_1 d - c_2 d^2 \qquad (5.7)$$

我们已经用其他常数表示了 $c_0$。然后我们可以更新常数和位移的值。Python代码如下：

```python
sln_DBC = sp.solve([wg.subs(z,d)], cs)
sln_DBC

display(Math(f" \text{{Conditions for fixed displacements}}=\n{latex(sln_DBC)}"))
sln_cs = {**sln_DBC}  # update the solutions for the unknown constants
w = wg.subs(sln_cs).simplify()  # update the displacement
display(Math(f" \text{{General displacement $w_g$}}= {latex(w)}"))
```

固定位移的条件 $= \{c_0 : -c_1 d - c_2 d^2\}$

一般位移 $w_g = -c_1 d + c_1 z - c_2 d^2 + c_2 z^2$

位移现在包含两个未知常数。

#### 5.1.4.3 步骤3：使用位移计算应力

使用方程（5.5），体积应变或位移向量的散度变为

$$e = \underbrace{\varepsilon_{xx}}_{=0} + \underbrace{\varepsilon_{yy}}_{=0} + \underbrace{\varepsilon_{zz}}_{=\partial w/\partial z} = -\frac{b_z}{2G + \lambda} z + c_0 \qquad (5.8)$$

将方程（5.8）和（5.5）代入本构方程（4.21），我们得到

$$\sigma_{xx} = \lambda e + 2G \underbrace{\varepsilon_{xx}}_{=0} = -\lambda \frac{b_z}{2G + \lambda} z + \lambda c_0 = -\frac{\nu}{1 - \nu} b_z z + \lambda c_0$$

$$\sigma_{yy} = \lambda e + 2G \underbrace{\varepsilon_{yy}}_{=0} = -\lambda \frac{b_z}{2G + \lambda} z + \lambda c_0 = -\frac{\nu}{1 - \nu} b_z z + \lambda c_0$$

$$\sigma_{zz} = \lambda e + 2G \underbrace{\varepsilon_{zz}}_{e} = (\lambda + 2G)e = -b_z z + (\lambda + 2G)c_0$$

$$\sigma_{yz} = 0; \quad \sigma_{xz} = 0; \quad \sigma_{xy} = 0$$

很明显，非零应力是三个正应力。以下代码片段计算这些应力：

```python
# Compute the stresses:
e = w.diff(z,1) # the volume strain for 1D
σxxg = λ*e; σyyg = λ*e # general stresses
σzzg = (λ+2*G)*e
display(Math(f"σ_{{xx}} ={latex(σxxg)}; σ_{{yy}} ={latex(σyyg)}; \nσ_{{zz}} ={latex(σzzg)}"))
```

$$\sigma_{xx} = \lambda(c_1 + 2c_2z); \quad \sigma_{yy} = \lambda(c_1 + 2c_2z); \quad \sigma_{zz} = (2G + \lambda)(c_1 + 2c_2z)$$

我们已经找到了应力，但它们仍然包含未知常数。接下来，我们使用半空间顶表面的应力边界条件来求解其中一个常数。

#### 5.1.4.4 步骤4：使用应力边界条件

在半空间的顶表面，牵引力给定为

$$t_{\Gamma 1} = 0; \quad t_{\Gamma 2} = 0; \quad t_{\Gamma 3} = q \quad \text{at } z = 0$$

其中 $q$ 是表面载荷。由于顶表面的方向余弦为

$$n_1 = 0; \quad n_2 = 0; \quad n_3 = -1 \quad \text{at } z = 0$$

牵引力边界条件方程（4.25）中的前两个方程自动满足。第三个条件变为

$$\sigma_{zz}n_3 = -\sigma_{zz} = q$$

此边界条件（SBC）使我们能够确定另一个常数：

```python
n3 = -1                     # q=t_{Γ3} on the top surface where n_3=-1
sln_SBC = sp.solve([(σzzg.subs({z:0})*n3 - q)], cs)
display(sln_SBC)
sln_cs = {**sln_DBC, **sln_SBC}    # update the unknown constants
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f"Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")

# Update the displacement:
w = wg.subs(sln_cs).expand().simplify()
display(Math(f"\text{{ Current displacement $w$}}=\small {latex(w)}"))
# Update the stresses:
e = w.diff(z,1).simplify()
σxx = λ*e; σyy = λ*e              # stresses
σzz = (λ+2*G)*e
display(Math(f"\text{{ Current stresses:}}"))
display(Math(f" σ_{{xx}}=\small {latex(σxx)}; \n              σ_{{yy}}=\small {latex(σyy)}; σ_{{zz}}=\small {latex(σzz)}"))
```

$$\left\{c_1 : -\frac{q}{2G + \lambda}\right\}$$

当前解的数量 `sln_cs` = 2；总常数 `cs` = 3

当前位移 $w = \frac{c_2 (2G + \lambda) (-d^2 + z^2) + dq - qz}{2G + \lambda}$

当前应力：

$$\sigma_{xx} = \frac{\lambda (2c_2 z (2G + \lambda) - q)}{2G + \lambda}; \quad \sigma_{yy} = \frac{\lambda (2c_2 z (2G + \lambda) - q)}{2G + \lambda};$$

$$\sigma_{zz} = 2c_2 z (2G + \lambda) - q$$

这些更新后的解仍然包含一个未知常数 $c_2$。接下来，我们使用半空间中任意水平面 $z$ 处的力边界条件（FBC）。

## 5.1.4.5 步骤 5：使用积分平衡条件

积分平衡提供了半空间中任意水平面 $z$ 处的力边界条件。其积分形式可写为

$$\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (\sigma_{zz} + z b_z + q) \, dx \, dy = 0 \qquad (5.13)$$

其中 $b_z$ 是体力。方程 (5.13) 意味着，在 $z$ 处的自由体图上，总力必须与 $z$ 处表面上由 $\sigma_{zz}$ 引起的总力平衡，如图 5.2 所示。

![](img/1efa499e54f125ba967a3ee5769e0525_230_0.png)

为确保满足方程 (5.13)，我们必须有

$$\sigma_{zz} = -zb_z - q \qquad (5.14)$$

此力边界条件确定了最后一个常数 $c_2$。Python 代码片段如下：

```python
# Enforce the force boundary condition at free-body diagram cut:

sln_FBC = sp.solve([(sigma_zz + z*bz + q)], cs)
display(sln_FBC)
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC}  # update unknown constants
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f"Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")

# Update the displacement:
w_final = wg.subs(sln_cs).expand().simplify().expand()
display(Math(f" \text{{ Final displacement solution $w$}}=\n{latex(w_final)}"))

# Update the stresses:
lambda_ = 2*G*v/(1-2*v)  # relation of elastic constants
e_final = w_final.diff(z,1).simplify()
sigma_xx_final = (lambda_*e_final).subs(lambda,lambda_).simplify()  # stresses
sigma_yy_final = (lambda_*e_final).subs(lambda,lambda_).simplify()
sigma_zz_final = ((lambda+2*G)*e_final).subs(lambda,lambda_).simplify()
display(Math(f" \text{{ Final stress solution:}} "))
display(Math(f" \sigma_{{xx}} ={latex(sigma_xx_final)}; \n\sigma_{{yy}} ={latex(sigma_yy_final)}; \sigma_{{zz}} ={latex(sigma_zz_final)}"))

# put all solution in a list for later use:
slns = [w_final.subs(lambda,lambda_), sigma_xx_final, sigma_yy_final, sigma_zz_final]
```

$$\left\{ c_2 : -\frac{b_z}{4G + 2\lambda} \right\}$$

当前解的数量 `sln_cs` = 3；总常数 `cs` = 3

最终位移解 $w = \frac{b_z d^2}{4G + 2\lambda} - \frac{b_z z^2}{4G + 2\lambda} + \frac{dq}{2G + \lambda} - \frac{qz}{2G + \lambda}$

最终应力解：

$\sigma_{xx} = \frac{\nu(b_z z + q)}{\nu - 1}; \sigma_{yy} = \frac{\nu(b_z z + q)}{\nu - 1}; \sigma_{zz} = -b_z z - q$

所有常数现已确定。

## 5.1.5 位移和应力的最终解

完整的最终解集重写如下。位移解为

$w = \frac{1}{2G + \lambda} \left[ q(d - z) + \frac{b_z}{2}(d - z)^2 \right]$ (5.15)

垂直位移是 $z$ 的二次函数。最大位移显然出现在半空间的顶表面 $z = 0$ 处（以 $z = d$ 为参考）。

$w_{\max} = \frac{1}{2G + \lambda} \left[ -qd + \frac{b_z}{2}d^2 \right]$ (5.16)

应力解为

$\sigma_{xx} = \sigma_{yy} = -\frac{\nu}{1 - \nu}(b_z z + q)$
$\sigma_{zz} = -(b_z z + q)$ (5.17)
$\sigma_{yz} = 0; \quad \sigma_{xz} = 0; \quad \sigma_{xy} = 0$

我们观察到所有这些应力都是 $z$ 的线性函数，因此应变也是 $z$ 的线性函数。因此，相容方程自动满足。对于正的 $b_z$ 和 $q$，固体被压缩。此外，如果 $b_z = 0$，应力和应变都保持恒定。

还需注意以下应力的比值是常数：

$\frac{\sigma_{xx}}{\sigma_{zz}} = \frac{\sigma_{yy}}{\sigma_{zz}} = \frac{\nu}{1 - \nu}$ (5.18)

这表明侧向压力与垂直压力的比值是恒定的，仅取决于材料的泊松比。由于 $\nu < 0.5$，侧向压力总是小于垂直压力。假设 $\nu = \frac{1}{3}$，

我们有 $\frac{\sigma_{xx}}{\sigma_{zz}} = \frac{\sigma_{yy}}{\sigma_{zz}} = \frac{1}{2}$，这意味着侧向压力是垂直压力的一半。

## 5.1.6 绘制解的分布图

所有解都是 $z$ 的函数。我们编写以下代码来绘制这些解。由于我们只对解的分布模式感兴趣，我们将所有相关参数设为 1：

```python
# Set the parameters to unity:
dic_ = {q:1,bz:1,G:1,v:sp.Rational(1,3),d:1}
slnz=[slns[i].subs(dic_).simplify() for i in range(len(slns))]
display(Math(f" \text{{ Displacement function}}:{latex(slnz[0])}"))
display(Math(f" \text{{ Stress functions}}:{latex(slnz[1:])}"))
```

位移函数：$-\frac{z^2}{8} - \frac{z}{4} + \frac{3}{8}$

应力函数：$\left[ -\frac{z}{2} - \frac{1}{2}, -\frac{z}{2} - \frac{1}{2}, -z - 1 \right]$

```python
np.set_printoptions(formatter={'float': '{: 0.4e}'.format})

dE = 2.0; dz = 0.002
Z  = np.arange(0.001, dE, dz)        # coordinate z in depth-direction

# convert SymPy solution func. to numpy arrays.
n = len(slnz)
z = symbols("z")
slnx = [sp.lambdify(z, slnz[i], 'numpy') for i in range(n)]
sz   = [slnx[i](Z) for i in range(n)]

sz_max = [np.max(abs(sz[i])) for i in range(n)]  # absolute max values
print(f"Absolute maximum values: {np.array(sz_max)}")
```

绝对最大值：[ 6.2425e-01  1.4995e+00  1.4995e+00  2.9990e+00]

```python
# Plot the distribution curves:
y_data = [sz[i]/sz_max[i] for i in range(n)]  # list of function values
labels=["Displacement w", "$\sigma_{xx}$", "$\sigma_{yy}$", "$\sigma_{zz}$"]
x_data = [Z for i in range(n)]

sc = sz_max[3]                                # stress scalar
y_data = [sz[0]/sz_max[0], sz[1]/sc, sz[2]/sc, sz[3]/sc]
gr.plot_fs(x_data,y_data,labels,'z','Solutions','imagesSM/w_s_3D_HS',\nioff=True)
```

![](img/1efa499e54f125ba967a3ee5769e0525_233_0.png)

**图 5.3.** 在承受表面压力和恒定垂直体力的三维半空间中，垂直位移和三个正应力的分布。

在承受表面压力和恒定垂直体力的三维半空间中，垂直位移 $w$ 和三个正应力 $\sigma_{zz}$、$\sigma_{xx}$ 和 $\sigma_{yy}$ 的分布如图 5.3 所示。位移已根据其在该范围内的最大值进行了归一化。所有这些应力都根据 $\sigma_{zz}$ 的最大值进行了归一化。位移随深度 $z$ 呈二次变化，应力随深度 $z$ 呈线性变化。

## 5.1.7 非恒定体力

如前所述，此三维半空间问题本质上是一维的，允许体力 $b_z$ 是 $z$ 的任意函数。假设体力呈线性分布：

$$b_z = q_0 + q_1 z \qquad (5.19)$$

其中 $q_0$ 和 $q_1$ 是常数。

在这种情况下，假设的位移 $w$ 需要一个额外的高阶基函数：

$$w = c_0 + c_1 z + c_2 z^2 + c_3 z^3 \qquad (5.20)$$

其中 $c_0$、$c_1$、$c_2$ 和 $c_3$ 是未知常数。

所有步骤和代码与先前研究的恒定体力情况保持一致，得到位移解：

$$w = \frac{1}{2G + \lambda} \left( \frac{d^3 q_1}{6} + \frac{d^2 q_0}{2} + dq - qz - \frac{q_0 z^2}{2} - \frac{q_1 z^3}{6} \right) \quad (5.21)$$

应力解为：

$$\sigma_{xx} = \sigma_{yy} = \frac{-\lambda}{2G + \lambda} \left( q + q_0 z + \frac{q_1 z^2}{2} \right)$$
$$\sigma_{zz} = -q - q_0 z - \frac{q_1 z^2}{2} \quad (5.22)$$
$$\sigma_{yz} = 0; \quad \sigma_{xz} = 0; \quad \sigma_{xy} = 0$$

对读者而言，推导这些解是一个很好的练习。如果读者能将所有这些代码片段整合起来，为可简化为一维的类似问题创建一个通用求解器，那就更好了。

这个三维半空间问题很直接，本质上是一维的。有几种简单的方法可以求解。例如，可以使用微分方程求解器 `sp.dsolve()`，只需几行代码就能获得解。对于这个简单问题，我们的四步位移法并非必需。然而，对于复杂的三维问题，偏微分方程求解器可能会失败，并不总是有效。在这种情况下，位移法可能非常强大。

尽管简单，这个一维问题阐明了位移法的原理和主要步骤，该方法在二维和三维问题中大体遵循相同的思路。第3.1节概述了二维问题的一般步骤，下面总结三维问题的步骤。

## 5.2 使用基函数的位移法步骤

位移法的一般求解步骤与第3.1节给出的二维问题大体相同。主要区别如下：

1.  对于三维问题，有三个位移分量：$u$、$v$ 和 $w$，因此需要对每个分量进行假设。
2.  三维问题的位移场要复杂得多。因此，通常除了标准的单项式基函数外，还需要添加特殊的基函数，例如无穷级数形式的调和函数、有理调和函数和对数调和函数。

本章介绍的位移法具有第3.1节所述的特点。由于解的构造从位移开始，应变（和应力）由位移计算得出，因此从一开始就自然满足应变相容性。然而，在后续强制施加各种应力条件的过程中，应力可能会被改变，这可能导致不满足相容方程。因此，在这种情况下，我们应该加强这些方程。

在接下来的研究中，我们首先考察几根三维梁，这些梁在前一章中使用应力法和流函数进行了研究。然而，我们只得到了它们的应力解。在本研究中，我们的目标是获得完整的解集，包括位移、应变和应力。

由于三维问题在编码上要复杂得多，我们首先编写以下实用代码来处理一些标准操作，包括根据给定的位移计算应力、本构方程、检查微分平衡方程，以及检验给定的一组位移、应力、应变等的相容性条件。这些实用代码不言自明，并附有相当详细的注释。读者可以跳过阅读这些代码，并在使用时参考它们。

```python
def displacement2stress(X, G, v, U):
    '''Compute the stresses for given displacements in 3D.
       U: array like with u, v, w.
       G: shear modulus, v: Poisson's ratio.
       It returns 6 stress components in a list.
    '''
    x, y, z = X
    u, v, w = U
    #G = E/(2*(1+v))                     # Use G for more concise formulas
    e = u.diff(x) + v.diff(y) + w.diff(z)   # volume strain (disp. div.)
    σxx = (2*G*(v/(1-2*v)*e+u.diff(x))).expand().collect(G*x).collect(z)
    σyy = (2*G*(v/(1-2*v)*e+v.diff(y))).expand().collect(G*x).collect(z)
    σzz = (2*G*(v/(1-2*v)*e+w.diff(z))).simplify()
    σyz = (G*(w.diff(y)+v.diff(z)))
    σxz = (G*(w.diff(x)+u.diff(z))).simplify()
    σxy = (G*(v.diff(x)+u.diff(y))).expand().collect(G*y).collect(z)

    return [σxx, σyy, σzz, σyz, σxz, σxy]
```

```python
def stress2strain(E, v, σ):
    '''3D constitutive equation, from stresses to strains'''
    εxx = ((σxx - v*σyy - v*σzz)/E).simplify()
    εyy = ((σyy - v*σxx - v*σzz)/E).simplify()
    εzz = ((σzz - v*σxx - v*σyy)/E).simplify()
    εyz = (1+v)*σyz/E; εxz = (1+v)*σxz/E; εxy = (1+v)*σxy/E
    return [εxx,εyy,εzz,εyz,εxz,εxy]

def strain2stress(E, v, ε):
    '''3D constitutive equation, from strains to stresses'''
    E_ = E/((1+v)*(1-2*v))
    σxx = E_*( (1-v)*εxx + v*(εyy + εzz) ).simplify()
    σyy = E_*( (1-v)*εyy + v*(εxx + εzz) ).simplify()
    σzz = E_*( (1-v)*εzz + v*(εxx + εyy) ).simplify()
    σyz = E*εyz/(1+v); σxz = E*εxz/(1+v); σxy = E*εxy/(1+v)
    return [σxx,σyy,σzz,σyz,σxz,σxy]
```

```python
def comptblty_check(E, v, U, ε, σ, given = 'E'):
    '''Check compatibility conditions for given a displacement, stress,
       or strain fields in 3D. It returns the compatibility expressions.
    '''
    if given == "U":        # If the displacement expressions are given
        u, v, w = U
        εxx = u.diff(x); εyy=v.diff(y); εzz= w.diff(z) # compute strains
        εyz = ((w.diff(y)+v.diff(z))/2).simplify()
        εxz = ((w.diff(x)+u.diff(z))/2).simplify()
        εxy = ((v.diff(x)+u.diff(y))/2).simplify()
    elif given == "S":      # If the stress expressions are given
        σxx, σyy, σzz, σyz, σxz, σxy = σ
        εxx = (σxx - v*σyy - v*σzz)/E
        εyy = (σyy - v*σxx - v*σzz)/E
        εzz = (σzz - v*σxx - v*σyy)/E
        εyz = (1+v)*σyz/E; εxz = (1+v)*σxz/E; εxy = (1+v)*σxy/E
    else:                   # If the strain expressions are given
        εxx, εyy, εzz, εyz, εxz, εxy = ε

    exprs = []
    exprs.append((εxx.diff(y,2)+εyy.diff(x,2) - 2*εxy.diff(x).diff(y))\n                 .simplify())
    exprs.append((εxx.diff(z,2)+εzz.diff(x,2) - 2*εxz.diff(x).diff(z))\n                 .simplify())
    exprs.append((εyy.diff(z,2)+εzz.diff(y,2) - 2*εyz.diff(y).diff(z))\n                 .simplify())
    exprs.append((εxy.diff(z,2) + εzz.diff(x).diff(y) \n    - εyz.diff(x).diff(z)- εxz.diff(y).diff(z)).expand().simplify())
    exprs.append((εxz.diff(y,2) + εyy.diff(x).diff(z) \n    - εxy.diff(y).diff(z)- εyz.diff(x).diff(y)).expand().simplify())
    exprs.append((εyz.diff(x,2) + εxx.diff(y).diff(z) \n    - εxz.diff(x).diff(y)- εxy.diff(x).diff(z)).expand().simplify())
    return exprs
```

```python
def equilibrium_check(X, σ):
    '''Check the differential equilibrium equations for a given set
    of stresses in 3D.'''
    x, y, z = X
    σxx, σyy, σzz, σyz, σxz, σxy = σ
    eqn1 = (σxx.diff(x) + σxy.diff(y) + σxz.diff(z)).simplify()
    eqn2 = (σxy.diff(x) + σyy.diff(y) + σyz.diff(z)).simplify()
    eqn3 = (σxz.diff(x) + σyz.diff(y) + σzz.diff(z)).simplify()
    return [eqn1, eqn2, eqn3]
```

## 5.3 椭圆截面梁

本节研究一根具有**椭圆**截面的三维梁。该问题的详细设置以及笛卡尔坐标的使用在第4.3节中给出。我们的目标是获得完整的解集，包括位移、应变和应力。位移的一般表达式利用多项式基函数。

### 5.3.1 构造一般位移

以下代码定义了单项式基，生成符号常数，并构造这三个位移函数。在此过程中，我们利用了该问题的已知对称性质：

1.  位移函数 $u(x, y, z)$ 关于 $x$ 对称，关于 $y$ 反对称。
2.  位移函数 $v(x, y, z)$ 关于 $x$ 和 $y$ 均反对称。
3.  位移函数 $w(x, y, z)$ 关于 $x$ 反对称，关于 $y$ 对称。

这些条件用于过滤掉不必要的基函数。代码片段如下：

# 定义必要的符号变量：
x, y, z = symbols("x, y, z ", real=True)
X = sp.Matrix([x, y, z])
ra, rb, L, Iyy = symbols("r_a,r_b, L, I_{yy}",positive=True) # 几何参数
P, E, G, v = symbols("P, E, G, v ",positive=True)            # 材料参数
Iyy_ = pi/4*ra**3*rb                                        # 椭圆截面的惯性矩

σxx,σyy,σzz,σyz,σxz,σxy = sp.symbols("σ_xx,σ_yy,σ_zz,σ_yz,σ_xz,σ_xy")
σ = sp.Matrix([σxx, σyy, σzz, σyz, σxz, σxy])              # 应力向量

εxx,εyy,εzz,εyz,εxz,εxy = sp.symbols("ε_xx,ε_yy,ε_zz,ε_yz,ε_xz,ε_xy")
ε = sp.Matrix([εxx, εyy, εzz, εyz, εxz, εxy])              # 应变向量

order = 3                                                    # 设置使用到完整的三阶单项式：
# 生成基函数（单项式）的完整集合：
bfs_list = [x**i*y**j*z**k for i in range(order + 1)
                        for j in range(order + 1)
                        for k in range(order + 1) if i+j+k <= order]

bfs = sp.Matrix(bfs_list)                                   # 用这些基函数构成 sympy 向量
display(Math(f" \text{{三维空间中的完整三阶单项式}}:"))
display(Math(f" \text{{bfs_all}} = {latex(bfs_list)}"))

# 使用对称性条件选择用于 u(x,y,z) 的基函数 (bfs)：
def is_even_in_x_and_y(poly):
    return poly.subs(x, -x) == poly and poly.subs(y, -y) == poly
u_bfs = [poly for poly in bfs if is_even_in_x_and_y(poly)]
display(Math(f" \text{{u_bfs}}={latex(u_bfs)}"))            # u 的基函数

# 使用对称性条件选择用于 v(x,y,z) 的基函数 (bfs)：
def is_odd_in_x_and_y(poly):
    return -poly.subs(x, -x) == poly and -poly.subs(y, -y) == poly
v_bfs = [poly for poly in bfs if is_odd_in_x_and_y(poly)]
display(Math(f" \text{{v_bfs}}={latex(v_bfs)}"))            # v 的基函数

# 使用对称性条件选择用于 w(x,y,z) 的基函数 (bfs)：
def is_odd_in_x_and_even_y(poly):
    return -poly.subs(x, -x) == poly and poly.subs(y, -y) == poly
w_bfs = [poly for poly in bfs if is_odd_in_x_and_even_y(poly)]
display(Math(f" \text{{w_bfs}}={latex(w_bfs)}"))            # w 的基函数

三维空间中的完整三阶单项式：

$$bfs\_all = [1, z, z^2, z^3, y, yz, yz^2, y^2, y^2z, y^3, x, xz, xz^2, xy,$$
$$xyz, xy^2, x^2, x^2z, x^2y, x^3]$$

$u\_bfs = [1, z, z^2, z^3, y^2, y^2z, x^2, x^2z]$

$v\_bfs = [xy, xyz]$

$w\_bfs = [x, xz, xz^2, xy^2, x^3]$

根据要使用的基函数数量，我们生成相应数量的符号未知常数。此过程对每个位移分量分别进行。这些位移分量的一般表达式是基函数与其对应系数的点积。

# 位移的未知常数：
ai = sp.symbols(f'a:{len(u_bfs)}')  # 未知常数
display(Math(f"\text{{u 的未知常数}}={latex(ai)}"))
ai = Matrix([ai[i] for i in range(len(u_bfs))])  # 构成一个向量

bi = sp.symbols(f'b:{len(v_bfs)}')  # 未知常数
display(Math(f"\text{{v 的未知常数}}={latex(bi)}"))
bi = Matrix([bi[i] for i in range(len(v_bfs))])  # 构成一个向量

ci = sp.symbols(f'c:{len(w_bfs)}')  # 未知常数
display(Math(f"\text{{w 的未知常数}}={latex(ci)}"))
ci = Matrix([ci[i] for i in range(len(w_bfs))])  # 构成一个向量

cs = ai.col_join(bi).col_join(ci)  # 构成一个单一的常数向量

ug = (ai.T@Matrix(u_bfs))[0]  # 构成一般位移表达式
vg = (bi.T@Matrix(v_bfs))[0]
wg = (ci.T@Matrix(w_bfs))[0]
print(f"未知常数的总数: {len(cs)}")
display(Math(f"\text{{位移的一般表达式:}}"))
display(Math(f" $$u\_g$$ ={latex(ug)}"))
display(Math(f" $$v\_g$$ ={latex(vg)}"))
display(Math(f" $$w\_g$$ ={latex(wg)}"))

u 的未知常数 = $(a_0, a_1, a_2, a_3, a_4, a_5, a_6, a_7)$

v 的未知常数 = $(b_0, b_1)$

w 的未知常数 = $(c_0, c_1, c_2, c_3, c_4)$

未知常数的总数: 15

位移的一般表达式:

$u_g = a_0 + a_1z + a_2z^2 + a_3z^3 + a_4y^2 + a_5y^2z + a_6x^2 + a_7x^2z$

$v_g = b_0xy + b_1xyz$

$w_g = c_0x + c_1xz + c_2xz^2 + c_3xy^2 + c_4x^3$

假设的位移共有 15 个需要确定的未知常数。

## 5.3.2 施加位移边界条件

我们假设在 (0,0,0) 处的位移固定如下：

$$u = v = w = 0$$
$$\frac{\partial u}{\partial z} = \frac{\partial v}{\partial x} = \frac{\partial w}{\partial y} = 0 \qquad (5.23)$$

这些条件对位移施加了六个位移边界条件 (DBCs)。使用以下代码片段施加这些条件：

# 施加位移边界条件 (DBCs):
dic0 = {x:0, y:0, z:0} # DBCs
sln_cs_u0 = sp.solve([ug.subs(dic0), vg.subs(dic0), wg.subs(dic0),
    ug.diff(z).subs(dic0),vg.diff(x).subs(dic0),wg.diff(y).subs(dic0)],cs)

display(Math(f" \text{{固定位移的条件}}=\n    {{latex(sln_cs_u0)}}"))
sln_cs = {**sln_cs_u0} # 更新未知常数的解
ug = ug.subs(sln_cs).simplify()
vg = vg.subs(sln_cs).simplify()
wg = wg.subs(sln_cs).simplify()
display(Math(f" \text{{一般位移 $u$}}= {{latex(ug)}}")) #例如

固定位移的条件 = $\{a_0 : 0, a_1 : 0\}$

一般位移 $u = a_2z^2 + a_3z^3 + a_4y^2 + a_5y^2z + a_6x^2 + a_7x^2z$

我们已使用位移边界条件确定了其中两个常数。

## 5.3.3 施加应力边界条件

六个应力分量的一般表达式可以使用公式 (4.21) 和前面提供的实用 Python 函数 `displacement2stress()` 计算。代码片段如下：

# 根据位移计算应力的一般表达式：

U = sp.Matrix([ug, vg, wg])
σxxg, σyyg, σzzg, σyzg, σxzg, σxyg = displacement2stress(X, G, ν, U)

display(Math(f" \text{{应力的一般表达式:}}"))
display(Math(f" \text{{$σ_{{xx}}$}}=\small {latex(σxxg)}"))
display(Math(f" \text{{$σ_{{yy}}$}}=\small {latex(σyyg)}"))
display(Math(f" \text{{$σ_{{xy}}$}}=\small {latex(σxyg)}"))
display(Math(f" \text{{$σ_{{zz}}$}}=\small {latex(σzzg)}"))
display(Math(f" \text{{$σ_{{yz}}$}}=\small {latex(σyzg)}"))
display(Math(f" \text{{$σ_{{xz}}$}}=\small {latex(σxzg)}"))

应力的一般表达式:

$$\sigma_{xx} = Gx \left( \frac{4a_6\nu}{1-2\nu} + 4a_6 + \frac{2b_0\nu}{1-2\nu} + \frac{2c_1\nu}{1-2\nu} \right) + z \left( \frac{4a_7\nu}{1-2\nu} + 4a_7 + \frac{2b_1\nu}{1-2\nu} + \frac{4c_2\nu}{1-2\nu} \right)$$

$$\sigma_{yy} = Gx \left( \frac{4a_6\nu}{1-2\nu} + \frac{2b_0\nu}{1-2\nu} + 2b_0 + \frac{2c_1\nu}{1-2\nu} \right) + z \left( \frac{4a_7\nu}{1-2\nu} + \frac{2b_1\nu}{1-2\nu} + 2b_1 + \frac{4c_2\nu}{1-2\nu} \right)$$

$$\sigma_{xy} = Gy (2a_4 + b_0 + z (2a_5 + b_1))$$

$$\sigma_{zz} = \frac{2Gx (-\nu (2a_6 + 2a_7z + b_0 + b_1z + c_1 + 2c_2z) + (c_1 + 2c_2z) (2\nu - 1))}{2\nu - 1}$$

$$\sigma_{yz} = G (b_1xy + 2c_3xy)$$

$$\sigma_{xz} = G (2a_2z + 3a_3z^2 + a_5y^2 + a_7x^2 + c_0 + c_1z + c_2z^2 + c_3y^2 + 3c_4x^2)$$

这些应力包含未知常数。我们现在可以使用公式 (4.25) 对梁圆周表面上 $x$-$y$ 平面内的应力施加应力边界条件 (SBCs)。为此，我们需要计算圆周表面上单位外法线的方向余弦。对于具有椭圆截面的三维梁，截面由光滑的单片函数定义：

$$f(x, y) = \frac{x^2}{r_a^2} + \frac{y^2}{r_b^2} - 1 \qquad (5.24)$$

其中 $r_a$ 和 $r_b$ 分别是椭圆长半轴和短半轴的长度。椭圆的外法线由 $f(x, y)$ 的梯度给出：

$$\nabla f(x, y) = \left[\frac{\partial f}{\partial x} \quad \frac{\partial f}{\partial y}\right]^\top = \left[\frac{2x}{r_a^2} \quad \frac{2y}{r_b^2}\right]^\top \quad (5.25)$$

**单位法向量**变为

$$\frac{\nabla f(x, y)}{|\nabla f(x, y)|} = \left[\begin{array}{c} \frac{r_b^2 x}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \\ \frac{r_a^2 y}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \end{array}\right] \quad (5.26)$$

它表示椭圆上任意点 $(x, y)$ 处的笛卡尔坐标系下的单位法向量。

对于梁圆周表面的单位外法向量，我们需要添加分量 $n_3$，由于整个表面平行于 $z$ 轴（见图 4.3），该分量简单地为 0。因此我们有

$$\mathbf{N}(x, y) = \left[\begin{array}{c} \frac{r_b^2 x}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \\ \frac{r_a^2 y}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \\ 0 \end{array}\right] \quad (5.27)$$

此计算的代码片段如下：

# 计算椭圆边缘上某点的方向余弦：

f_ellipse = (x**2/ra**2) + (y**2/rb**2) - 1  # 椭圆方程

# 计算法向量 N (f_ellipse 的梯度):
N = sp.Matrix([sp.diff(f_ellipse, x), sp.diff(f_ellipse, y)])
magnitude_N = sp.sqrt(N[0]**2 + N[1]**2)  # N 的模

N = sp.simplify(N/magnitude_N)  # 单位法向量
N = N.col_join(sp.Matrix([sp.S.Zero]))  # 向 N 添加 n_3=0
display(Math(f" \text{{椭圆表面上的单位法向量 \$\mathbf{{N}}^T$}}= {latex(N.T)}"))

椭圆表面上的单位法向量 $\mathbf{N}^T = \left[\frac{r_b^2 x}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \quad \frac{r_a^2 y}{\sqrt{r_a^4 y^2 + r_b^4 x^2}} \quad 0\right]$

获得单位外法线后，我们可以在圆周表面上施加公式 (4.25)，其中 $x = r_a \sqrt{1 - \frac{y^2}{r_b^2}}$。代码片段如下：

## 5.3.4 强制力平衡条件

接下来，我们对三维梁的任意 $z$ 平面上的应力施加平衡条件：

$$\sum F_z = 0 : \iint_A \sigma_{zz} dxdy = 0$$

$$\sum M_x = 0 : \iint_A \sigma_{zz} y dxdy = 0$$

$$\sum M_y = 0 : \iint_A \sigma_{zz} x dxdy + P(L - z) = 0$$

$$\sum F_x = 0 : \iint_A \sigma_{zx} dxdy - P = 0$$

$$\sum F_y = 0 : \iint_A \sigma_{zy} dxdy = 0$$

$$\sum M_z = 0 : \iint_A (\sigma_{zy} x - \sigma_{zx} y) dxdy = 0$$

(5.28)

让我们强制执行这六个方程：

```python
# 强制积分平衡方程 (Ieq):
sln_cs = {**sln_cs_u0, **sln_SBC} # 更新常数

# 更新应力
σ = sp.Matrix([σxxg, σyyg, σzzg, σyzg, σxzg, σxyg]).subs(sln_cs).applyfunc(sp.simplify)
σxx, σyy, σzz, σyz, σxz, σxy = σ

# 定义x方向的积分限：
x_limits = (x, -ra*sqrt(1-y**2/rb**2), ra*sqrt(1-y**2/rb**2))
exprs = []
Int = sp.integrate
exprs.append(Int(Int(σzz, x_limits),(y,-rb,rb)))
exprs.append(Int(Int(σzz*y, x_limits),(y,-rb,rb)))
exprs.append(Int(Int(σzz*x, x_limits),(y,-rb,rb))+P*(L-z))
exprs.append(Int(Int(σxz, x_limits),(y,-rb,rb))-P)
exprs.append(Int(Int(σyz, x_limits),(y,-rb,rb)))
exprs.append(Int(Int((σyz*x-σxz*y),x_limits),(y,-rb,rb)))

sln_FBC = sp.solve(exprs, cs)
sln_FBC
sln_cs = {**sln_cs_u0, **sln_SBC, **sln_FBC}
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f"Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")
#display(sln_cs) # 内容冗长
```

```python
# 更新应力
σ = sp.Matrix([σxxg,σyyg,σzzg,σyzg,σxzg,σxyg]).subs(sln_cs).applyfunc(sp.simplify)
σxx, σyy, σzz, σyz, σxz, σxy = σ
display(Math(f"\text{{Final $σ_{zz}$}}=\scriptsize {latex(σzz)}"))
display(Math(f"\text{{Current $σ_{xz}$}}=\scriptsize {latex(σxz)}"))
display(Math(f"\text{{Current $σ_{yz}$}}=\scriptsize {latex(σyz)}"))

# 更新位移
U = sp.Matrix([ug, vg, wg]).subs(sln_cs).applyfunc(sp.simplify)
#display(U) # 内容冗长
```

当前 sln_cs 的长度 = 14；总常数 = 15

最终 $σ_{zz} = \frac{4Px(-L+z)}{\pi r_a^3 r_b}$

当前 $σ_{xz} = \frac{2(-3\pi Gc_4 r_a^5 r_b^3 + 9\pi Gc_4 r_a^5 r_b y^2 + 3\pi Gc_4 r_a^3 r_b^3 x^2 + 2Pr_a^4 + Pr_a^2 r_b^2 - 2Pr_a^2 x^2 + 3Pr_a^2 y^2 - Pr_b^2 x^2)}{3\pi r_a^3 r_b (r_a^2 + r_b^2)}$

当前 $σ_{yz} = \frac{4xy(-3\pi Gc_4 r_a^3 r_b^3 - Pr_a^2 - 2Pr_b^2)}{3\pi r_a^3 r_b (r_a^2 + r_b^2)}$

我们得到了更新后的应力和位移（现已显示），但仍有一个未知常数。然而，我们已经用尽了所有可用条件。这种情况发生是因为修改后的应力可能不再满足相容方程。让我们检查一下：

为了检查相容方程是否满足，我们需要验证由这些应力推导出的应变分量是否满足必要条件。如果不满足，我们将需要修改应力或位移假设，可能通过引入额外的高阶项或修正边界条件。

```python
# 检查相容条件：
ε = sp.Matrix(stress2strain(E, ν, σ)) # 使用应力计算应变
exprs = comptblty_check(E, ν, U, ε, σ, given = 'E')
display(Math(f"\text{{$σ_{xx}$}}=\scriptsize {latex(exprs)}"))
```

$σ_{xx} = \left[ 0, 0, 0, 0, \frac{4(9\pi Gc_4 r_a^5 r_b \nu + 9\pi Gc_4 r_a^5 r_b + 3\pi Gc_4 r_a^3 r_b^3 \nu + 3\pi Gc_4 r_a^3 r_b^3 + Pr_a^2 \nu + 4Pr_a^2 - Pr_b^2 \nu + 2Pr_b^2)}{3\pi E r_a^3 r_b (r_a^2 + r_b^2)}, 0 \right]$

正如所料，第五个相容方程被违反了。让我们强制执行它：

```python
sln_c4=sp.solve([exprs[4]], cs)
display(Math(f" \text{{The last constant $c_{{4}}$}}=\ 
\small {latex(sln_c4)}"))
```

最后一个常数

$$c_4 = \left\{ c_4 : \frac{-Pr_a^2\nu - 4Pr_a^2 + Pr_b^2\nu - 2Pr_b^2}{9\pi Gr_a^5r_b\nu + 9\pi Gr_a^5r_b + 3\pi Gr_a^3r_b^3\nu + 3\pi Gr_a^3r_b^3} \right\}$$

我们现在可以更新常数、应力和位移了。

```python
sln_cs = {**sln_cs_u0,**sln_SBC,**sln_FBC,**sln_c4}  # 更新常数
sln_cs = {key: value.subs(sln_cs) for key, value in sln_cs.items()}
print(f" Current len of sln_cs = {len(sln_cs)}; Total cs = {len(cs)}")
#display(sln_cs)                                    # 内容冗长

# 更新应力
σ = sp.Matrix([σxxg,σyyg,σzzg,σyzg,σxzg,σxyg]).subs(sln_cs).applyfunc(sp.simplify)
σxx, σyy, σzz, σyz, σxz, σxy = σ
display(Math(f" \text{{Final $\sigma_{zz}$}}=\small {latex(σzz)}"))
display(Math(f" \text{{Final $\sigma_{xz}$}}=\small {latex(σxz)}"))
display(Math(f" \text{{Final $\sigma_{yz}$}}=\small {latex(σyz)}"))

# 最终位移：
U = sp.Matrix([ug, vg, wg]).subs(sln_cs).applyfunc(sp.simplify)
display(Math(f" \text{{Final }} \mathbf{{U}}=\small{latex(U)}"))
```

当前 sln_cs 的长度 = 15；总常数 = 15

最终 $\sigma_{zz} = \frac{4Px(-L+z)}{\pi r_a^3r_b}$

最终

$$\sigma_{xz} = \frac{2P\left(2r_a^4\nu + 2r_a^4 + r_a^2r_b^2 - 2r_a^2x^2\nu - 2r_a^2x^2 + 2r_a^2y^2\nu - r_a^2y^2 - r_b^2x^2\right)}{\pi r_a^3r_b\left(3r_a^2\nu + 3r_a^2 + r_b^2\nu + r_b^2\right)}$$

最终 $\sigma_{yz} = \frac{4Pxy\left(-r_a^2\nu - r_a^2 - r_b^2\nu\right)}{\pi r_a^3r_b\left(3r_a^2\nu + 3r_a^2 + r_b^2\nu + r_b^2\right)}$

最终 $\mathbf{U} = \left[ \begin{array}{c} \frac{P(3Lx^2\nu - 3Ly^2\nu + 3Lz^2 - 3x^2z\nu + 3y^2z\nu - z^3)}{3\pi G r_a^3 r_b(\nu+1)} \\ \frac{2Pxy\nu(L-z)}{\pi G r_a^3 r_b(\nu+1)} \\ \frac{Px(-18Lr_a^2z - 6Lr_b^2z + 12r_a^4\nu + 12r_a^4 + 6r_a^2r_b^2 - r_a^2x^2\nu - 4r_b^2x^2 + 3r_a^2y^2\nu - 6r_a^2y^2 + 9r_a^2z^2 + r_b^2x^2\nu - 2r_b^2x^2 - 3r_b^2y^2\nu + 3r_b^2z^2)}{3\pi G r_a^3 r_b(3r_a^2\nu + 3r_a^2 + r_b^2\nu + r_b^2)} \end{array} \right]$

最终，我们得到了完整的解集。这些应力与第4.3节使用应力法得到的结果完全相同。$\sigma_{xz}$ 的分布在 $x$ 和 $y$ 方向上均遵循抛物线模式。$\sigma_{yz}$ 的分布在 $x$ 和 $y$ 方向上均为双线性。

位移是使用位移法新得到的。挠度 $u$ 在 $z$ 方向上是三次的，在 $x$ 和 $y$ 方向上是二次的。位移 $v$（在深度方向）在 $z$ 方向上是线性的，在 $x$ 和 $y$ 方向上是二次的。位移 $w$（在轴向）在 $x$ 方向上是三次的，在 $z$ 和 $y$ 方向上是二次的。

以下代码验证了所得解：

```
# Check on stress boundary conditions (SBCs) over the free surface:

SBCs=(SBC1.subs(sln_cs).simplify(), SBC2.subs(sln_cs).simplify(),
                                SBC3.subs(sln_cs).simplify())
print(f" Confirm free SBCs on the lower surface: {SBCs}")

# Confirmation free SBCs on the ellipse upper surface:
x_ = - sqrt(1 - y**2/rb**2)*ra                          # SBCs:
SBC1 = sp.numer((N[0]*σxx + N[1]*σxy + N[2]*σxz).subs(x,x_)
                                                    .simplify()).expand()
SBC2 = sp.numer((N[0]*σxy + N[1]*σyy + N[2]*σyz).subs(x,x_)
                                                    .simplify()).expand()
SBC3 = sp.numer((N[0]*σxz + N[1]*σyz + N[2]*σzz).subs(x,x_)
                                                    .simplify()).expand()
print(f" Confirm free SBCs on the upper surface: {(SBC1, SBC2, SBC3)}")
```

确认下表面自由边界条件：(0, 0, 0)
确认上表面自由边界条件：(0, 0, 0)

```
# Check the displacement boundary conditions at (0, 0, 0):
u, v, w = U
u.subs(dic0), v.subs(dic0), w.subs(dic0), u.diff(z).subs(dic0),
                                    v.diff(x).subs(dic0), w.diff(y).subs(dic0)
```

(0, 0, 0, 0, 0, 0)

```
# Compute the stresses using the final displacements:
σxx, σyy, σzz, σyz, σxz, σxy = displacement2stress(X, G, ν, U)
display(Math(f" \text{{Final $σ_{zz}$}}={latex(σzz.simplify())}"))
display(Math(f" \text{{Current $σ_{xz}$}}={latex(σxz.simplify())}"))
display(Math(f" \text{{Current $σ_{yz}$}}={latex(σyz.simplify())}"))
```

最终 $σ_{zz} = \frac{4Px(-L+z)}{\pi r_a^3 r_b}$

当前
$σ_{xz} = \frac{2P(2r_a^4ν + 2r_a^4 + r_a^2r_b^2 - 2r_a^2x^2ν - 2r_a^2x^2 + 2r_a^2y^2ν - r_a^2y^2 - r_b^2x^2)}{\pi r_a^3r_b(3r_a^2ν + 3r_a^2 + r_b^2ν + r_b^2)}$

当前 $σ_{yz} = \frac{4Pxy(-r_a^2ν - r_a^2 - r_b^2ν)}{\pi r_a^3r_b(3r_a^2ν + 3r_a^2 + r_b^2ν + r_b^2)}$

我们还可以检查微分平衡方程，这些方程在推导这些解的过程中并未使用。我们希望确认所有这些方程都得到满足：

```
# Check the differential equilibrium equations:
eqn1, eqn2, eqn3 = equilibrium_check(X, [σxx, σyy, σzz, σyz, σxz, σxy])
display(Math(f" \text{{Is equilibrium Eq. 1 = 0? }}{latex(eqn1)}"))
display(Math(f" \text{{Is equilibrium Eq. 2 = 0? }}{latex(eqn2)}"))
display(Math(f" \text{{Is equilibrium Eq. 3 = 0? }}{latex(eqn3)}"))
```

平衡方程 1 = 0？ 0

平衡方程 2 = 0？ 0

平衡方程 3 = 0？ 0

```
# Check on integral force boundary conditions:
FBC1 = (Int(Int(σzz, x_limits),(y,-rb,rb))).simplify()
FBC2 = (Int(Int(σzz*y, x_limits),(y,-rb,rb))).simplify()
FBC3 = (Int(Int(σzz*x, x_limits),(y,-rb,rb))+P*(L-z)).simplify()
FBC4 = (Int(Int(σxz, x_limits),(y,-rb,rb))-P).simplify()
FBC5 = (Int(Int(σyz, x_limits),(y,-rb,rb))).simplify()
FBC6 = (Int(Int((σyz*x-σxz*y),x_limits),(y,-rb,rb))).simplify()
FBC1, FBC2, FBC3, FBC4, FBC5, FBC6
```

(0, 0, 0, 0, 0, 0)

让我们看看特殊位置的解：

```
display(Math(f" \text{{At $x=y=0$: $\sigma_{{xz}}$}}=\n{latex(\sigma_{xz}.subs({x:0,y:0}))}"))
display(Math(f" \text{{At $x=y=0, \nu=0$: $\sigma_{{xz}}$}}=\n{latex(\sigma_{xz}.subs({x:0,y:0,\nu:0}))}"))
display(Math(f" \text{{For circular cross-section, at $x=y=0$: \n$\sigma_{{xz}}$}}={latex(\sigma_{xz}.subs({x:0,y:0,r_b:r_a}).simplify())}"))
display(Math(f" \text{{For circular cross-section, at $x=y=0, \nu=0$: \n$\sigma_{{xz}}$}}={latex(\sigma_{xz}.subs({x:0,y:0,r_b:r_a,\nu:0}))}"))
display(Math(f" \text{{At $x=y=0$: $\sigma_{{yz}}$}}=\n{latex(\sigma_{yz}.subs({x:0,y:0}))}"))
```

在 $x = y = 0$ 处：$\sigma_{xz} = \frac{2P \left(2r_a^4 \nu + 2r_a^4 + r_a^2 r_b^2\right)}{\pi r_a^3 r_b \left(3r_a^2 \nu + 3r_a^2 + r_b^2 \nu + r_b^2\right)}$

在 $x = y = 0, \nu = 0$ 处：$\sigma_{xz} = \frac{2P \left(2r_a^4 + r_a^2 r_b^2\right)}{\pi r_a^3 r_b \left(3r_a^2 + r_b^2\right)}$

对于圆形截面，在 $x = y = 0$ 处：$\sigma_{xz} = \frac{P (2\nu + 3)}{2\pi r_a^2 (\nu + 1)}$

对于圆形截面，在 $x = y = 0, \nu = 0$ 处：$\sigma_{xz} = \frac{3P}{2\pi r_a^2}$

在 $x = y = 0$ 处：$\sigma_{yz} = 0$

最后，让我们将应力解与第4章给出的应力法解进行比较：

```
# Compare the solution with that from the stress method (Chapter 4):
Iyy_=pi/4*ra**3*rb
\sigma_{yz}_ = -P*x*y*(ra**2*(\nu + 1) + rb**2*\nu)/(Iyy_*(3*ra**2 + rb**2)*(\nu + 1))
display(Math(f" \text{{Stress $\sigma_{{yz}}$ same as that from stress \nmethod?}}=\small{{latex((\sigma_{yz}_-\sigma_{yz}).simplify()==0)}}"))
```

应力 $\sigma_{yz}$ 与应力法结果相同？ = True

已确认所有得到的解都是正确的。让我们绘制剪应力的结果。

## 5.3.5 截面上剪应力的绘制

```
from matplotlib import cm
import matplotlib.patches as patches

plt.rcParams['figure.dpi'] = 500
ra_, rb_ = 2., 1.
h, b, P_, v_ = 2., 1., 1., 0.3  # arbitrarily set values

xl, xr, dx = -h, h, 0.1
yl, yr, dy = -b, b, 0.05

X = np.arange(xl, xr+dx, dx)
Y = np.arange(yl, yr+dy, dy)
X, Y = np.meshgrid(X, Y)
xn, yn = X.shape
Szx = X*0; Szy = Y*0

dicE = {ra:ra_,rb:rb_,P:P_, v:v_}
np_sxz = lambdify((x,y), sxz.subs(dicE),'numpy')
np_syz = lambdify((x,y), syz.subs(dicE),'numpy')
for xk in range(xn):
    for yk in range(yn):
        Szx[xk, yk] = np_sxz(X[xk,yk],Y[xk,yk])
        Szy[xk, yk] = np_syz(X[xk,yk],Y[xk,yk])

#Elliptic mask to-be-used in plot, print nothing outside the ellipse:
mask = (X/ra_)**2 + (Y/rb_)**2 >= 1
Szx[mask] = np.nan; Szy[mask] = np.nan

plt.ioff()
#plt.ion()  # uncomment this to display the plots
mag = np.sqrt(Szx**2 + Szy**2)
fig = plt.figure(figsize=(8, 4))
ax = fig.add_subplot(131)
ax.quiver(Y,-X, Szy,-Szy*0, mag,scale=1,label='Component $5\times\sigma_{zy}$',
          cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
                             edgecolor='b', facecolor='none'))
plt.axis('equal')
plt.ylabel('Major radius $r_a$')
plt.xlabel('Minor radius $r_b$'); plt.legend()

ax = fig.add_subplot(132)
ax.quiver(Y,-X, Szx*0,-Szx, mag, scale=5,label='Component $\sigma_{zx}$',
          cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
                            edgecolor='b', facecolor='none'))
plt.axis('equal')
plt.xlabel('Minor radius $r_b$'); plt.legend()

ax = fig.add_subplot(133)
ax.quiver(Y,-X, Szy,-Szx, mag, scale=5,label='Shear Flow',cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
                            edgecolor='b', facecolor='none'))
plt.axis('equal')
plt.xlabel('Minor radius $r_b$'); plt.legend()
plt.savefig('imagesSM/shearOnEllipseP.png', dpi=500) #save plot to a file
#plt.show()                       # uncomment this to display the plots
```

图5.4绘制了具有椭圆截面的三维悬臂梁截面上剪应力的分布，其中长半轴在垂直方向。$r_a/r_b = 2$（高梁）。左侧显示了剪应力 $\sigma_{zx}$（放大了五倍），中间是 $\sigma_{zx}$，右侧是代表剪流方向的剪应力向量 $[\sigma_{zx}; \sigma_{zy}]^\top$。可以看出 $\sigma_{zy}$ 远小于 $\sigma_{zx}$。剪流主要由分量 $\sigma_{zx}$ 主导，该分量沿高度和宽度均呈抛物线分布。这种分布与薄梁理论对此高梁情况预测的剪力大体相同。

![](img/1efa499e54f125ba967a3ee5769e0525_252_0.png)

**图5.4.** 具有椭圆截面的三维悬臂梁截面上剪应力的分布。长半轴为高度（高梁），且 $r_a/r_b = 2$。

让我们使用以下代码片段，为宽椭圆梁绘制相同的分布图：

```python
from matplotlib import cm
import matplotlib.patches as patches

plt.rcParams['figure.dpi'] = 500
ra_, rb_ = 1., 2.
h, b, P_, v_ = 1., 2., 1., 0.3  # 任意设定的值

xl, xr, dx = -h, h, 0.05
yl, yr, dy = -b, b, 0.1

X = np.arange(xl, xr+dx, dx)
Y = np.arange(yl, yr+dy, dy)
X, Y = np.meshgrid(X, Y)
xn, yn = X.shape
Szx = X*0; Szy = Y*0

dicE = {ra:ra_,rb:rb_,P:P_, v:v_}
np_sxz = lambdify((x,y), sxz.subs(dicE),'numpy')
np_syz = lambdify((x,y), syz.subs(dicE),'numpy')
for xk in range(xn):
    for yk in range(yn):
        Szx[xk, yk] = np_sxz(X[xk,yk],Y[xk,yk])
        Szy[xk, yk] = np_syz(X[xk,yk],Y[xk,yk])

# 椭圆掩膜，用于绘图，椭圆外不打印任何内容：
mask = (X/ra_)**2 + (Y/rb_)**2 >= 1
Szx[mask] = np.nan; Szy[mask] = np.nan

plt.ioff()
#plt.ion()  # 取消注释以显示绘图
mag = np.sqrt(Szx**2 + Szy**2)
fig = plt.figure(figsize=(6, 9))
ax = fig.add_subplot(311)
ax.quiver(Y,-X, Szy,-Szy*0, mag,scale=10,label='分量 $2x\sigma_{zy}$',
          cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
                             edgecolor='b', facecolor='none'))
plt.axis('equal'); plt.legend()
plt.ylabel('短半轴 $r_b$')

ax = fig.add_subplot(312)
ax.quiver(Y,-X, Szx*0,-Szx, mag, scale=20,label='分量 $\sigma_{zx}$',
          cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
            edgecolor='b', facecolor='none'))
plt.axis('equal'); plt.legend()
plt.ylabel('短半轴 $r_b$')

ax = fig.add_subplot(313)
ax.quiver(Y,-X, Szy,-Szx, mag, scale=20,label='剪力流',cmap=cm.jet)
ax.add_patch(patches.Ellipse((0,0), width=2*rb_, height=2*ra_,
                            edgecolor='b', facecolor='none'))
plt.axis('equal')
plt.xlabel('长半轴 $r_a$')
plt.ylabel('短半轴 $r_b$'); plt.legend()
plt.savefig('imagesSM/shearOnEllipsePW.png', dpi=500) # 将绘图保存到文件
#plt.show()                    # 取消注释以显示绘图
```

图5.5绘制了具有椭圆截面的三维悬臂梁横截面上的剪应力分布，其中短半轴为高度（宽梁）。$r_a/r_b = 2$。顶部显示了剪应力 $\sigma_{zy}$，中部显示了 $\sigma_{zx}$，底部显示了剪应力向量 $[\sigma_{zx} \sigma_{zy}]^\top$。在这种情况下，观察到 $\sigma_{zy}$ 与 $\sigma_{zx}$ 相当。剪力流由两个分量共同控制。应力的分布与薄梁理论对此宽梁情况的预测完全不同。

研究发现：1. 剪力流具有循环分量。2. 对于宽椭圆梁，最大剪应力可能不在中间截面，而是在左右边缘。这是薄梁理论无法预测的。3. 在大约2点、4点、8点和10点方向的表面附近存在显著的剪应力（$\sigma_{zy}$）。在上部截面，$\sigma_{yz}$ 指向远离 $x$ 轴的方向，而在下部截面，$\sigma_{yz}$ 指向 $x$ 轴的方向。应力 $\sigma_{xz}$ 始终向下。这些特征都无法被薄梁理论预测。

根据我们的讨论，薄梁理论的结果仅作为高梁的近似适用。

## 5.4 矩形截面梁

考虑图5.6所示的相同问题，该问题在第4.5节中已研究过。该三维梁在右端受到向下的力，且不受体力作用。我们希望通过为此三维问题开发位移法，在笛卡尔坐标系中获得梁内应力的解。

![](img/1efa499e54f125ba967a3ee5769e0525_255_0.png)

**图5.5.** 三维悬臂梁横截面上的剪应力分布。短半轴为高度（宽梁），且 $r_a/r_b = 2$。

### 5.4.1 *构造一般位移*

位移的一般表达式应由多项式基函数和其他取决于问题类型的特殊基函数组成。

![](img/1efa499e54f125ba967a3ee5769e0525_256_0.png)

**图5.6.** 具有均匀矩形截面的三维梁在右端受力的示意图。显示了z平面上三个非零的未知应力分量，需要确定它们。

#### 5.4.1.1 使用多项式基函数

以下代码定义了单项式基，生成符号常数，并构造了这三个位移函数。在此过程中，我们利用了该问题的已知对称性质：

- 1. 位移函数 $u(x, y, z)$ 关于 $x$ 对称，关于 $y$ 反对称。
- 2. 位移函数 $v(x, y, z)$ 关于 $x$ 和 $y$ 均反对称。
- 3. 位移函数 $w(x, y, z)$ 关于 $x$ 反对称，关于 $y$ 对称。

这些条件与上一节研究的椭圆梁问题所使用的条件相同。让我们用它们来过滤掉不必要的基函数。代码片段如下：

```python
# 定义必要的符号变量：
x, y, z = symbols("x, y, z ", real=True)
h, b, L, P, E, G, v, Iyy = symbols("h,b,L,P,E,G,v,I_{yy}",positive=True)
dic_I = {h**3:3*Iyy/(4*b)}
# Iyy = (2b)(2h)^3/12
σxx,σyy,σzz,σyz,σxz,σxy = sp.symbols("σ_xx,σ_yy,σ_zz,σ_yz,σ_xz,σ_xy")
εxx,εyy,εzz,εyz,εxz,εxy = sp.symbols("ε_xx,ε_yy,ε_zz,ε_yz,ε_xz,ε_xy")
n = symbols('n', integer=True, positive=True)
order = 3 # 设置为使用完整的3阶单项式：
# 生成完整的基函数（单项式）集合：
bfs_list = [x**i*y**j*z**k for i in range(order + 1)
            for j in range(order + 1)
            for k in range(order + 1) if i+j+k <= order]
bfs = sp.Matrix(bfs_list) # 用这些基形成sympy向量
display(Math(f"\text{{三维完整3阶单项式, bfs_all:}}"))
display(Math(f"\small {latex(bfs_list)}"))

# 使用对称条件为u(x,y,z)选择基函数：
def is_even_in_x_and_y(poly):
    return poly.subs(x, -x) == poly and poly.subs(y, -y) == poly
u_bfs = [poly for poly in bfs if is_even_in_x_and_y(poly)]
display(Math(f" \text{{u_bfs}}={latex(u_bfs)}")) # u的基

# 使用对称条件为v(x,y,z)选择基函数：
def is_odd_in_x_and_y(poly):
    return -poly.subs(x, -x) == poly and -poly.subs(y, -y) == poly
v_bfs = [poly for poly in bfs if is_odd_in_x_and_y(poly)]
display(Math(f" \text{{v_bfs}}={latex(v_bfs)}")) # v的基

# 使用对称条件为w(x,y,z)选择基函数：
def is_odd_in_x_and_even_y(poly):
    return -poly.subs(x, -x) == poly and poly.subs(y, -y) == poly
w_bfs = [poly for poly in bfs if is_odd_in_x_and_even_y(poly)]
display(Math(f" \text{{w_bfs}}={latex(w_bfs)}")) # w的基
```

三维完整3阶单项式，bfs_all：

$[1, z, z^2, z^3, y, yz, yz^2, y^2, y^2z, y^3, x, xz, xz^2, xy, xyz, xy^2, x^2, x^2z, x^2y, x^3]$

$u\_bfs = [1, z, z^2, z^3, y^2, y^2z, x^2, x^2z]$

$v\_bfs = [xy, xyz]$

$w\_bfs = [x, xz, xz^2, xy^2, x^3]$

根据要使用的基函数数量，我们生成所需数量的符号未知常数。这必须为每个位移分量单独完成。这些位移分量的一般表达式是基函数与其相应常数的点积。

```python
# 位移的未知常数：
ai = sp.symbols(f'a:{len(u_bfs)}') # 未知常数
display(Math(f" \text{{u的未知系数}}={latex(ai)}"))
ai = Matrix([ai[i] for i in range(len(u_bfs))]) # 将系数形成向量

bi = sp.symbols(f'b:{len(v_bfs)}') # 未知常数
display(Math(f" \text{{v的未知系数}}={latex(bi)}"))
bi = Matrix([bi[i] for i in range(len(v_bfs))]) # 将系数形成向量

ci = sp.symbols(f'c:{len(w_bfs)}') # 未知常数
display(Math(f" \text{{w的未知系数}}={latex(ci)}"))
ci = Matrix([ci[i] for i in range(len(w_bfs))]) # 将系数形成向量

cs = ai.col_join(bi).col_join(ci) # 形成单个常数向量

ug = (ai.T@Matrix(u_bfs))[0] # 形成一般位移
vg = (bi.T@Matrix(v_bfs))[0]
```

$u$ 的未知系数 = $(a_0, a_1, a_2, a_3, a_4, a_5, a_6, a_7)$

$v$ 的未知系数 = $(b_0, b_1)$

$w$ 的未知系数 = $(c_0, c_1, c_2, c_3, c_4)$

#### 5.4.1.2 添加特殊基函数

对于我们这个具有矩形截面和端部载荷的三维悬臂梁问题，位移函数 $w(x, y, z)$ 应包含一个额外的谐波项，其中带有一个额外的未知常数。这基于我们之前使用应力法研究同一问题的经验。附加项采用以下无穷级数形式：

$$\Sigma w_n = \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)} \quad (5.29)$$

定义该术语的代码片段如下：

```python
d0 = sp.symbols('d0')   # unknown constant for the biharmonic base Σψn
wn = sp.Function('w_n')(x, y)   # symbol of the base function w_n
Σwn = sp.Function('Σw_n')(x, y)   # symbol of Sum of the base function

# define the nth harmonic basis function (denoted with _):
wn_ = (-1)**n*sp.cos(n*sp.pi/b*y)*sp.sinh(n*sp.pi/b*x) \
      /(n**3*sp.cosh(n*sp.pi/b*h))

Sum = sp.summation
Σwn_ = Sum(wn_, (n, 1, oo))   # sum of these harmonic basis functions
display(Math(f"\text{{Summation of terms $Σw_{{{n}}}$}}={latex(Σwn_)}"))
wg = (ci.T@Matrix(w_bfs))[0] + d0*Σwn_   # add to the monomial bases
display(Math(f"\text{{Assumed displacements:}}"))
display(Math(f"\;\;\; \text{{ $u(x,y,z)$}}={latex(ug)}"))
display(Math(f"\;\;\; \text{{ $v(x,y,z)$}}={latex(vg)}"))
display(Math(f"\;\;\; \text{{ $w(x,y,z)$}}=\small {latex(wg)}"))
```

项 $Σw_n$ 的求和公式为：
$Σw_n = \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}$

假设位移：

$u(x, y, z) = a_0 + a_1 z + a_2 z^2 + a_3 z^3 + a_4 y^2 + a_5 y^2 z + a_6 x^2 + a_7 x^2 z$

$v(x, y, z) = b_0 xy + b_1 xyz$

$w(x, y, z) = c_0 x + c_1 xz + c_2 xz^2 + c_3 xy^2 + c_4 x^3$
$\quad + d_0 \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^3 \cosh\left(\frac{\pi h n}{b}\right)}$

## 5.4.2 施加位移边界条件

我们假设在 $(0, 0, 0)$ 处的位移是固定的。其方程与式 (5.23) 中给出的相同。这为这些位移提供了六个位移边界条件。分量 $w$ 在 $(0, 0, 0)$ 处的值均为零：

```python
# Enforce DBCs, for w:
dic0 = {x:0, y:0, z:0}   # for DBCs
wg.subs(dic0), wg.diff(y).subs(dic0)   # 2 BCs automatically satisfied
```

$\left( d_0 \sum_{n=1}^{\infty} 0, \quad d_0 \sum_{n=1}^{\infty} 0 \right)$

因此，$w$ 的零条件已经满足（由于基函数的对称性）。$u$ 和 $v$ 的条件可以使用以下代码片段求得：

```python
# Enforce DBCs, for u and v:
sln_DBC = sp.solve([ug.subs(dic0), vg.subs(dic0),
                    ug.diff(z).subs(dic0), vg.diff(x).subs(dic0)], cs)
display(Math(f" \text{{Conditions for fixed displacements}}=\n{latex(sln_DBC)}"))
sln_cs = {**sln_DBC}  # update the solutions for the unknown constants
```

固定位移的条件 = {a_0 : 0, a_1 : 0}

我们已使用这些位移边界条件求出了两个常数。

## 5.4.3 施加应力边界条件

六个应力分量的一般表达式可以使用位移和式 (4.21) 计算：

```python
# Compute stresses using displacement-function:
e = ug.diff(x) + vg.diff(y) + wg.diff(z)  # volume strain (disp. div.)
σxxg = (2*G*(ν/(1-2*ν)*e+ug.diff(x))).expand().collect(G*x).collect(z)
σyyg = (2*G*(ν/(1-2*ν)*e+vg.diff(y))).expand().collect(G*x).collect(z)
σzzg = (2*G*(ν/(1-2*ν)*e+wg.diff(z))).simplify()
σyzg = (G*(wg.diff(y)+vg.diff(z)))
σxzg = (G*(wg.diff(x)+ug.diff(z))).simplify()
σxyg = (G*(vg.diff(x)+ug.diff(y))).expand().collect(G*y).collect(z)

display(Math(f" \text{{General expressions for stresses}}:"))
display(Math(f" \text{{$\sigma_{{xx}}$}}=\scriptsize {latex(σxxg)}"))
display(Math(f" \text{{$\sigma_{{yy}}$}}=\scriptsize {latex(σyyg)}"))
display(Math(f" \text{{$\sigma_{{xy}}$}}=\scriptsize {latex(σxyg)}"))
display(Math(f" \text{{$\sigma_{{zz}}$}}=\scriptsize {latex(σzzg)}"))
display(Math(f" \text{{$\sigma_{{yz}}$}}=\scriptsize {latex(σyzg)}"))
display(Math(f" \text{{$\sigma_{{xz}}$}}=\scriptsize {latex(σxzg)}"))
```

应力的一般表达式：

$$\sigma_{xx} = Gx \left( \frac{4a_6\nu}{1-2\nu} + 4a_6 + \frac{2b_0\nu}{1-2\nu} + \frac{2c_1\nu}{1-2\nu} \right) + z \left( \frac{4a_7\nu}{1-2\nu} + 4a_7 + \frac{2b_1\nu}{1-2\nu} + \frac{4c_2\nu}{1-2\nu} \right)$$

$$\sigma_{yy} = Gx \left( \frac{4a_6\nu}{1-2\nu} + \frac{2b_0\nu}{1-2\nu} + 2b_0 + \frac{2c_1\nu}{1-2\nu} + z \left( \frac{4a_7\nu}{1-2\nu} + \frac{2b_1\nu}{1-2\nu} + 2b_1 + \frac{4c_2\nu}{1-2\nu} \right) \right)$$

$$\sigma_{xy} = Gy (2a_4 + b_0 + z(2a_5 + b_1))$$

$$\sigma_{zz} = \frac{2Gx (-\nu (2a_6 + 2a_7z + b_0 + b_1z + c_1 + 2c_2z) + (c_1 + 2c_2z)(2\nu - 1))}{2\nu - 1}$$

$$\sigma_{yz} = G \left( b_1xy + 2c_3xy + d_0 \sum_{n=1}^{\infty} -\frac{(-1)^n \pi \sin\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{bn^2 \cosh\left(\frac{\pi hn}{b}\right)} \right)$$

$$\sigma_{xz} = G \left( a_1 + 2a_2z + 3a_3z^2 + a_5y^2 + a_7x^2 + c_0 + c_1z + c_2z^2 + c_3y^2 + 3c_4x^2 + \frac{\pi d_0 \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi ny}{b}\right) \cosh\left(\frac{\pi nx}{b}\right)}{n^2 \cosh\left(\frac{\pi hn}{b}\right)}}{b} \right)$$

我们现在可以对梁的环向表面上 $x-y$ 平面内的应力施加应力边界条件：

$$\begin{aligned} \text{在顶部和底部，} \quad & x = \pm h : \sigma_{xx} = 0 \\ \text{在左侧和右侧，} \quad & y = \pm b : \sigma_{yy} = \sigma_{xy} = 0 \end{aligned}$$

这些条件必须在任意 $z$ 处的 $x-y$ 平面上得到满足。因此，$z^1$ 和 $z^0$ 的所有系数必须为零。这给出了新的一组六个条件。然后我们使用这些条件来求解常数：

```python
SBCs = []
SBCs.append(σxxg.subs(x,h).coeff(G*h).coeff(z,1))
SBCs.append(σxxg.subs(x,h).coeff(G*h).coeff(z,0))
SBCs.append(σyyg.subs(y,b).coeff(G*x).coeff(z,1))
SBCs.append(σyyg.subs(y,b).coeff(G*x).coeff(z,0))
SBCs.append(σxyg.subs(y,b).coeff(G*b).coeff(z,1))
SBCs.append(σxyg.subs(y,b).coeff(G*b).coeff(z,0))
#display(expr1,expr2,expr3,expr4,expr5,expr6) #lengthy, one may display
```

```python
sln_SBC = sp.solve(SBCs, cs)
display(sln_SBC)
sln_cs = {**sln_DBC, **sln_SBC} # update the unknown constants

# Using the current constants to update the stresses:
σxx = σxxg.subs(sln_cs).simplify(); σyy = σyyg.subs(sln_cs).simplify()
σzz = σzzg.subs(sln_cs).simplify(); σxy = σxyg.subs(sln_cs).simplify()
σyz = σyzg.subs(sln_cs).simplify(); σxz = σxzg.subs(sln_cs).simplify()

display(Math(f" σ_{{xx}} ={latex(σxx)}; σ_{{yy}} ={latex(σyy)}; \n σ_{{xy}} ={latex(σxy)}"))
display(Math(f" \text{{General stress $σ_{{zz}}$}}={latex(σzz)}"))
display(Math(f" \text{{General stress $σ_{{yz}}$}}={latex(σyz)}"))
#display(Math(f" \text{{General stress $σ_{{xz}}$}}={latex(σxz)}"))

# Using the current constants to update the displacements:
u = ug.subs(sln_cs).simplify(); v = vg.subs(sln_cs).simplify()
w = wg.subs(sln_cs).simplify()
display(Math(f" \text{{General displacement $u$}}={latex(u)}"))
```

$\left\{a_4 : \frac{c_1 \nu}{2}, a_5 : c_2 \nu, a_6 : -\frac{c_1 \nu}{2}, a_7 : -c_2 \nu, b_0 : -c_1 \nu, b_1 : -2c_2 \nu\right\}$

$\sigma_{xx} = 0; \sigma_{yy} = 0; \sigma_{xy} = 0$

一般应力 $\sigma_{zz} = 2Gx(c_1 \nu + c_1 + 2c_2 z \nu + 2c_2 z)$

一般应力

$\sigma_{yz} = -G \left( 2c_2 xy \nu - 2c_3 xy + \frac{\pi d_0 \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^2 \cosh\left(\frac{\pi h n}{b}\right)}}{b} \right)$

一般位移 $u = a_2 z^2 + a_3 z^3 - \frac{c_1 x^2 \nu}{2} + \frac{c_1 y^2 \nu}{2} - c_2 x^2 z \nu + c_2 y^2 z \nu$

我们已使用目前找到的常数更新了所有应力和位移。我们没有全部显示它们，因为其中一些表达式过于冗长。

我们发现，尽管我们只在环向表面上施加了零条件，但整个梁中的应力分量 $\sigma_{xx} = \sigma_{yy} = \sigma_{xy} = 0$。因此，我们现在只关注 $z$ 平面上的三个应力分量：$\sigma_{xz}$、$\sigma_{yz}$ 和 $\sigma_{zz}$。

## 5.4.4 施加积分平衡条件

接下来，我们对 $z$ 平面上的应力施加式 (5.28) 中给出的积分平衡条件。注意，由于 $\sigma_{zz}$ 是 $x$ 的奇函数，前两个方程自动满足。同样，由于 $\sigma_{yz}$ 是 $x$ 和 $y$ 的奇函数，第五和第六个方程也自动满足。因此，我们需要施加第三个和第四个方程，这需要逐步进行。

现在让我们施加第三个方程：

```python
sln_cs = {**sln_DBC, **sln_SBC}
Int = sp.integrate
eqn3rd = Int(Int(σzzg.subs(sln_cs)*x, (x,-h,h)),(y,-b,b)) + P*(L-z)
eqn3_c1 = eqn3rd.expand().coeff(z,0)
eqn3_c2 = eqn3rd.expand().coeff(z,1)

sln_FBC = sp.solve([eqn3_c1, eqn3_c2], cs)
display(sln_FBC)
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC}

σzz = σzzg.subs(sln_cs).simplify()  # update stresses
σyz = σyzg.subs(sln_cs).simplify()
σxz = σxzg.subs(sln_cs).expand().simplify()

display(Math(f"\text{{Final $\sigma_{zz}$}}=\small {latex(σzz)}"))
#display(Math(f"\text{{Current $\sigma_{xz}$}}={latex(σxz)}")) # Lengthy
display(Math(f"\text{{Current $\sigma_{yz}$}}=\small {latex(σyz)}"))

u = ug.subs(sln_cs).simplify()  # update the displacements
v = vg.subs(sln_cs).simplify()
w = wg.subs(sln_cs).simplify()
#display(u, v, w)  # Lengthy
```

$$\left\{ c_1 : -\frac{3LP}{8Gbh^3\nu + 8Gbh^3}, \quad c_2 : \frac{3P}{16Gbh^3\nu + 16Gbh^3} \right\}$$

最终 $\sigma_{zz} = \frac{3Px(-L+z)}{4bh^3}$

当前 $\sigma_{yz} = \frac{2Gc_3xy\nu}{\nu+1} + \frac{2Gc_3xy}{\nu+1} - \frac{\pi Gd_0 \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{\pi ny}{b}\right) \sinh\left(\frac{\pi nx}{b}\right)}{n^2 \cosh\left(\frac{\pi hn}{b}\right)}}{b} - \frac{3Pxy\nu}{8bh^3(\nu+1)}$

我们找到了法向应力 $\sigma_{zz}$ 的最终解。然而，$\sigma_{yz}$ 和 $\sigma_{xz}$ 中仍然存在未知常数。

## 5.4.5 为剪应力施加边界条件

接下来，我们需要为 $\sigma_{xz}$ 和 $\sigma_{yz}$ 在圆周表面上施加以下简支边界条件：

在顶部和底部，$x = \pm h : \sigma_{xz} = 0$
在左侧和右侧，$y = \pm b : \sigma_{yz} = 0$

当前 $\sigma_{xz}$ 在 $x = h$ 处的表达式非常冗长。以下代码片段显示了其中的两项：

```python
display(σxz.subs(x,h).args[4].args[6]+σxz.subs(x,h).args[4].args[12])
```

$16\pi G d_0 h^3 \nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right)}{n^2} + 16\pi G d_0 h^3 \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right)}{n^2}$

这两个无穷级数项阻碍了 SymPy 为我们进行进一步的推导。因此，我们需要简化它们。根据上一章得到的公式 (5.32)，我们有以下恒等式：

$\sum_{n=1}^{\infty} \frac{(-1)^n \cos \frac{n \pi y}{b}}{n^2} = \frac{\pi^2}{12} \left(3 \frac{y^2}{b^2} - 1\right)$

因此，我们可以使用这个恒等式来替换无穷级数。
这些条件必须对任何 $z$ 和任何 $y$ 都成立。因此，所有单项式 $z^2$、$z^1$、$z^0$ 和 $y^2$ 的系数必须为零。这给出了另一组四个表达式，可用于确定一些剩余的未知常数。代码片段如下：

```python
σxz_xh_ = pi**2/12*(3*(y/b)**2-1)          # the polynomial term
Sum_cos = Sum((-1)**n*cos(pi*n*y/b)/n**2, (n, 1, oo))   # the summation

# Substitution and collect the coefficients:
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC}
σxz = σxzg.subs(sln_cs).expand().simplify()
σxz_xh = σxz.subs({x:h}).subs(Sum_cos, σxz_xh_).expand().\
                                collect(z**2).collect(z).collect(y**2)

# 4 expressions:
SBC_xh = []
SBC_xh.append(σxz_xh.coeff(z**2))
SBC_xh.append(σxz_xh.coeff(z))
SBC_xh.append(σxz_xh.coeff(y**2))
SBC_xh.append(σxz_xh.coeff(y,0).coeff(z,0))
```

```python
sln_SBC_xh = sp.solve(SBC_xh, cs)
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC, **sln_SBC_xh}
#display(sln_SBC_xh)

σyz = σyzg.subs(sln_cs).simplify()
σxz = σxzg.subs(sln_cs).expand().simplify()

display(Math(f"\text{{General stress $σ_{yz}$}}=\small {latex(σyz)}"))
display(Math(f"\text{{Shear stress $σ_{xz}|_{x=h}$}}=\n\small {latex(σxz.subs(x,h).simplify())}"))
u = ug.subs(sln_cs).simplify()
v = vg.subs(sln_cs).simplify()
w = wg.subs(sln_cs).simplify()
#u, v, w
```

一般应力

$$σ_{yz} = -\frac{\pi Gd_0 \sum_{n=1}^{\infty} \frac{(-1)^n \sin(\frac{\pi n y}{b}) \sinh(\frac{\pi n z}{b})}{n^2 \cosh(\frac{\pi h n}{b})} + \frac{\pi^3 Gd_0 x y \nu}{2b^2(\nu+1)} + \frac{\pi^3 Gd_0 x y}{2b^2(\nu+1)} + \frac{3Pxy\nu}{4h^3(\nu+1)}}{b}$$

剪应力 $σ_{xz}|_{x=h} = \frac{\pi Gd_0 \left(\sum_{n=1}^{\infty} \frac{(-1)^n \cos(\frac{\pi n y}{b})}{n^2} + \frac{\pi^2}{12} - \frac{\pi^2 y^2}{4b^2}\right)}{b}$

$σ_{xz}$ 的表达式非常冗长。我们将其显示在三维梁的顶面上。从公式 (5.32) 可以清楚地看出 $σ_{xz}$ 为零，这意味着公式 (5.31) 中的第一个方程得到满足。

我们现在准备施加公式 (5.31) 中的第二个方程：

```python
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC, **sln_SBC_xh}
σyz_yb = σyzg.subs(sln_cs).subs({y:b}).expand().collect(x).coeff(x)

sln_SBC_yb = sp.solve([σyz_yb], d0)
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC, **sln_SBC_xh, **sln_SBC_yb}
display(sln_SBC_yb)

σyz = σyzg.subs(sln_cs).simplify()
σxz = σxzg.subs(sln_cs).expand().simplify().expand()

display(Math(f"\text{{General stress $σ_{yz}$}}=\small {latex(σyz)}"))
#display(Math(f"\text{{General stress $σ_{xz}$}}={latex(σxz)}"))
# Lengthy, display only one term:
display(Math(f"\text{{Two terms in $σ_{xz}$}}=\n\small {latex(σxz.args[0])}+...{latex(σxz.args[6])}+..."))
u = ug.subs(sln_cs).simplify()
v = vg.subs(sln_cs).simplify()
w = wg.subs(sln_cs).simplify()
#u, v, w
```

$$\left\{d_0 : -\frac{3Pb^2\nu}{2\pi^3 Gh^3\nu + 2\pi^3 Gh^3}\right\}$$

一般应力 $\sigma_{yz} = \frac{3Pb\nu \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{\pi n y}{b}\right) \sinh\left(\frac{\pi n x}{b}\right)}{n^2 \cosh\left(\frac{\pi h n}{b}\right)}}{2\pi^2 h^3 (\nu + 1)}$

$\sigma_{xz}$ 中的两项 $= -\frac{24Pb^2\nu \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{\pi n y}{b}\right) \cosh\left(\frac{\pi n x}{b}\right)}{n^2 \cosh\left(\frac{\pi h n}{b}\right)}}{16\pi^2 b h^3 \nu + 16\pi^2 b h^3} + \cdots$

$-\frac{48\pi^2 G b c_4 h^5 \nu}{16\pi^2 b h^3 \nu + 16\pi^2 b h^3} + \cdots$

## 5.4.6 横截面上的力平衡

我们已经找到了 $\sigma_{yz}$ 的最终解。$\sigma_{xz}$ 的表达式仍然包含一个未知常数 $c_4$。我们准备应用公式 (5.28) 中给出的第四个积分平衡条件（FBC），该条件涉及梁横截面上的施加端力 $P$：

$\sum F_x = 0 : \iint_A \sigma_{zx} \, dx \, dy = P$ (5.33)

由于 $\sigma_{xz}$ 的表达式包含一个带有无穷级数的谐波项，因此必须手动进行积分。积分代码片段如下：

```python
#expr_harmonic_ = sxz.expand().args[0]  # to get the harmonic term
harmonic = (-1)**n*cos(pi*n*y/b)*cosh(pi*n*x/b)/(n**2*cosh(pi*h*n/b))

harmonic_basis_I = pi*G*d0*Sum(Int(Int(harmonic,(x,-h,h)),(y,-b,b)),\
    (n, 1, oo))
display(Math(f"\text{{Integral of the harmonic term }}=\n    {{latex(harmonic_basis_I)}}"))
```

谐波项的积分 $= 0$

这个无穷级数的积分结果为零。因此，公式 (5.33) 中的积分可以在不包含此项的情况下进行计算。

```python
expr_poly_ = (σxz - σxz.expand().args[0]).simplify() # exclude the sum
expr_poly = sp.integrate(sp.integrate(expr_poly_,(x,-h,h)),(y,-b,b)) -P

sln_FBC_P = sp.solve([expr_poly], cs)
sln_cs = {**sln_DBC, **sln_SBC, **sln_FBC, **sln_SBC_xh, **sln_SBC_yb,\
          **sln_FBC_P}

#display(sln_FBC_P); display(sln_cs)

σyz_final = σyzg.subs(sln_cs).simplify()                  # update
σxz_final = σxzg.subs(sln_cs).expand().simplify().expand().\
            collect(8*pi**2*b*h**3).collect(3*h**2).collect(-3*x**2).\
            collect(pi**2*P).collect(ν+1)

display(Math(f"\text{{Final stress $σ_{{zz}}$}}={latex(σzz)}"))
display(Math(f"\text{{Final stress $σ_{{yz}}$}}={latex(σyz_final)}"))
display(Math(f"\text{{Final stress $σ_{{xz}}$}}=\n            \scriptsize {latex(σxz_final.collect(ν+1).collect(3))}"))
u = ug.subs(sln_cs).simplify()
v = vg.subs(sln_cs).simplify()
w = wg.subs(sln_cs).simplify()
display(Math(f"\text{{Final displacements, $u$}}=\small {latex(u)}"))
display(Math(f"\text{{ $v$}}=\small {latex(v)}"))
display(Math(f"\text{{ $w$}}=\scriptsize {latex(w.collect(sp.pi))}"))
```

最终应力 $σ_{zz} = \frac{3Px(-L+z)}{4bh^3}$

最终应力 $σ_{yz} = \frac{3Pbν \sum_{n=1}^{\infty} \frac{(-1)^n \sin\left(\frac{πny}{b}\right) \sinh\left(\frac{πnx}{b}\right)}{n^2 \cosh\left(\frac{πhn}{b}\right)}}{2π^2h^3(ν+1)}$

最终应力 $σ_{xz} = \frac{-12Pb^2ν \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{πny}{b}\right) \cosh\left(\frac{πnx}{b}\right)}{n^2 \cosh\left(\frac{πhn}{b}\right)} + π^2P(-b^2ν + 3y^2ν + 3(h^2 - x^2)(ν+1))}{8π^2bh^3(ν+1)}$

最终位移，$u = \frac{P(3Lx^2ν - 3Ly^2ν + 3Lz^2 - 3x^2zν + 3y^2zν - z^3)}{16Gbh^3(ν+1)}$

$v = \frac{3Pxyν(L-z)}{8Gbh^3(ν+1)}$

$w = -\frac{P\left(24b^3ν \sum_{n=1}^{\infty} \frac{(-1)^n \cos\left(\frac{πny}{b}\right) \sinh\left(\frac{πnx}{b}\right)}{n^3 \cosh\left(\frac{πhn}{b}\right)} + π^3(6Lxz + 2b^2xν - 6h^2xν - 6h^2x + x^3ν + 2x^3 - 3xy^2ν - 3xz^2)\right)}{16π^3Gbh^3(ν+1)}$

得到的解与上一章的解完全相同——应力对应公式 (4.103)，位移对应公式 (4.117)——尽管它们的形式略有不同。

## 5.4.7 横截面变形图

以下代码使用公式 (4.117) 计算梁矩形横截面的变形或翘曲：

```python
def section_warp(b, h, E, v, P, x, y, z, L, n_end = 21):
    '''Compute the warp (displacement in the axial-direction) of a
    rectangular cross-section of a 3D cantilever with end load P.
    b:       half-height of the domain
    h:       half-width  of the domain
    v:       Poisson's ratio
    E:       Young's modulus
    P:       constant - force P at the end of the cantilever
    n_end:   terms used in the series of the solution
    x, y, z: point (x,y) at cross-section at z.'''

    I = (2*b)*(2*h)**3/12
    C = P/(E*I)
    sum1 = 0.0
    for n in range(1, n_end):          # the series
        sum1 += (-1)**n/(n**3*np.cosh(n*np.pi*h/b))\
                *np.cos(n*np.pi*x/b)*np.sinh(n*np.pi*y/b)

    poly = -L*x*z-b**2*2*x*v/3+h**2*2*x*(v+1)-x**3/6*(v+2)+x/2*(y**2*2*v+z**2)
    warp = C*(-4*P*b**3*v/sp.pi**3*sum1 + poly)
    return warp
```

## 5.4.8 截面翘曲图

```python
plt.rcParams['figure.dpi'] = 500
h, b, L, z = 2., 1., 1., 1/2          # define geometry values
P, E, v, n_end = 100., 1., 1/3, 21   # define parameters

xl, xr, dx = -h, h, 0.09
yl, yr, dy = -b, b, 0.09
```

## 5.4.9 绘制矩形截面上的剪应力

以下代码使用先前推导的公式，计算右端受向下力作用的矩形截面梁的剪应力：

```python
def shearS_rectP(b, h, nu, P, x, y, n_end = 21):
    '''Compute the shear stresses on a 3D rectangular cross-section
    beam under end force P.
    b:        half-height of the beam
    h:        half-width  of the beam
    P:        constant - force P at the end of the cantilever
    n_end:    terms used in the series of the solution
    x and y: point at which the solution to be found.

    Return: sigma_zx, sigma_zy
    '''
    I = (2*b)*(2*h)**3/12  # second moment of area of the cross-section
    C = nu*P/((1+nu)*I)    # coefficient

    sum_x = 0.0;    sum_y = 0.0
    for n in range(1, n_end):
        sum_x += (-1)**n/(n**2*np.cosh(n*np.pi*h/b))*\
                 np.cosh(n*np.pi*x/b)*np.cos(n*np.pi*y/b)
        sum_y += (-1)**n/(n**2*np.cosh(n*np.pi*h/b))*\
                 np.sinh(n*np.pi*x/b)*np.sin(n*np.pi*y/b)

    s_zx = P*(h**2-x**2)/(2*I)+C/6*(3*y**2-b**2-12*b**2/np.pi**2*sum_x)
    s_zy = 2*C*b**2/np.pi**2*sum_y

    return s_zx, s_zy
```

**图 5.7.** 三维悬臂梁跨中截面的翘曲（轴向位移），该梁具有矩形截面，高宽比为 2。

图 5.7 展示了一个高宽比为 $h/b = 2$ 的矩形截面三维悬臂梁的截面翘曲（位移分量 $w$）。变形后的截面并非平面，这表明细梁理论中“平截面保持平面”的假设对于三维梁并不成立。

```python
# Generate a plot of Shear Stresses on Rectangular Cross-section:
from matplotlib import cm
plt.rcParams['figure.dpi'] = 500
h, b, P, v, n_end = 2., 1., 100, 0.3, 21    # arbitrarily set values
xl, xr, dx = -h, h, 0.2
yl, yr, dy = -b, b, 0.1

X = np.arange(xl, xr+dx, dx)
Y = np.arange(yl, yr+dy, dy)
X, Y = np.meshgrid(X, Y)
xn, yn = X.shape
Szx = X*0
Szy = Y*0

for xk in range(xn):
    for yk in range(yn):
        Szx[xk, yk],Szy[xk,yk] = shearS_rectP(b,h,v,P,X[xk,yk],Y[xk,yk])

mag = np.sqrt(Szx**2 + Szy**2)
fig = plt.figure(figsize=(8, 4))            # Create a 3D plot
plt.ioff()
#plt.ion()                       # uncomment this to display the plots
ax = fig.add_subplot(131)       #-90 degree rotate!  U_rot=V; V_rot=-U
ax.quiver(Y,-X, Szy,-Szy*0,mag,scale=4,label='$50\sigma_{zy}$',cmap=cm.jet)
plt.axis('equal')
plt.ylabel('Height $h$')
plt.xlabel('Base $b$')
plt.legend()

ax = fig.add_subplot(132)
ax.quiver(Y,-X, Szx*0,-Szx, mag, scale=200,label='$\sigma_{zx}$',cmap=cm.jet)
plt.axis('equal')
plt.xlabel('Base $b$')
plt.legend()

ax = fig.add_subplot(133)
ax.quiver(Y,-X, Szy,-Szx, mag, scale=200,label='Shear Flow',cmap=cm.jet)
plt.axis('equal')  #plt.colorbar()
plt.xlabel('Base $b$')
plt.legend()
plt.savefig('imagesSM/shearOnRectTP.png', dpi=500)  # save plot to a file

#plt.show()                       # uncomment this to display the plots
```

**图 5.8.** 高矩形截面（高宽比为 2）三维悬臂梁截面上的剪应力分布。

图 5.8 展示了一个高宽比为 $h/b = 2$（高梁）的矩形截面三维悬臂梁截面上的剪应力分布。左侧显示了剪应力 $\sigma_{zy}$（放大了 50 倍），中间是 $\sigma_{zx}$，右侧是表示剪流方向的剪应力向量 $[\sigma_{zx} \quad \sigma_{zy}]^\top$。$\sigma_{zy}$ 远小于 $\sigma_{zx}$。剪流主要由 $\sigma_{zx}$ 分量主导，该分量沿高度呈抛物线分布。这种分布与细梁理论对此高梁预测的剪力非常吻合。

接下来，我们使用以下代码片段绘制宽梁的相同内容：

```python
from matplotlib import cm
plt.rcParams['figure.dpi'] = 500
h, b, P, v, n_end = 1., 2., 100, 0.3, 21    # arbitrarily set values
xl, xr, dx = -h, h, 0.1
yl, yr, dy = -b, b, 0.2

X = np.arange(xl, xr+dx, dx)
Y = np.arange(yl, yr+dy, dy)
X, Y = np.meshgrid(X, Y)#Y, -X )
xn, yn = X.shape
Szx = X*0
Szy = Y*0

for xk in range(xn):
    for yk in range(yn):
        Szx[xk, yk],Szy[xk,yk] = shearS_rectP(b,h,v,P,X[xk,yk],Y[xk,yk])

mag = np.sqrt(Szx**2 + Szy**2)
fig = plt.figure(figsize=(6, 9)) # Create a 3D plot
plt.ioff()
#plt.ion() # uncomment this to display the plots
ax = fig.add_subplot(311) #-90 degree rotate! U_rot=V; V_rot=-U
ax.quiver(Y, -X, Szy,-Szy*0, mag,scale=200,label='$\sigma_{zy}$',cmap=cm.jet)
plt.axis('equal')
plt.ylabel('Base $b$')
plt.legend()

ax = fig.add_subplot(312)
ax.quiver(Y, -X, Szx*0,-Szx, mag, scale=200,label='$\sigma_{zx}$',cmap=cm.jet)
plt.axis('equal')
plt.ylabel('Base $b$')
plt.legend()

ax = fig.add_subplot(313)
ax.quiver(Y, -X, Szy,-Szx, mag, scale=200,label='Shear Flow',cmap=cm.jet)
plt.axis('equal') #plt.colorbar()
plt.xlabel('Height $h$')
plt.ylabel('Base $b$')
plt.legend()
plt.savefig('imagesSM/shearOnRectWP.png', dpi=500) # save plot to a file

#plt.show() # uncomment this to display the plots
```

**图 5.9.** 宽矩形截面（高宽比为 1/2）三维悬臂梁截面上的剪应力分布。

图 5.9 展示了一个高宽比为 $h/b = 1/2$（宽梁）的矩形截面三维悬臂梁截面上的剪应力分布。顶部显示了剪应力 $\sigma_{zy}$，中间是 $\sigma_{zx}$，底部是剪应力向量 $[\sigma_{zx} \quad \sigma_{zy}]^\top$。在这种情况下，$\sigma_{zy}$ 与 $\sigma_{zx}$ 大小相当，剪流受两个分量共同影响。应力分布与细梁理论对此宽梁的预测有显著差异。

主要观察结果包括：

1.  剪流具有环流分量。
2.  最大剪应力并非出现在截面中部，而是出现在左右边缘，这是细梁理论无法预测的。
3.  在顶部和底部表面出现了显著的剪应力 $\sigma_{yz}$，特别是在 2 点、4 点、8 点和 10 点钟方向附近。在上半部分，$\sigma_{yz}$ 背离 $x$ 轴，而在下半部分，它指向 $x$ 轴。应力 $\sigma_{xz}$ 始终向下。这些行为都无法被细梁理论捕捉到。

这些发现证实，细梁理论仅提供了一种近似，主要适用于高梁。

## 5.4.10 刚体位移

如果需要，三维实体的刚体运动总是可以纳入位移解中。公式如下：

$$u_0 = a_0 - b_1 y - c_1 z$$
$$v_0 = b_0 + b_1 x - c_2 z$$
$$w_0 = c_0 + c_1 y + c_2 x$$
(5.34)

其中 $u_0, v_0, w_0$ 是刚体位移的三个分量，$a_0, b_0, c_0, b_1, c_1, c_2$ 是六个任意常数，代表可能的刚体运动。

利用应变-位移关系可以确认，这些位移不会产生应变，也不会影响应力解。它们只改变测量位移的参考系。

公式 (5.34) 的推导只是识别了不引起应变的位移。这些位移必须是线性的，因为任何高阶项都会产生应变。

以下代码片段计算这些刚体位移：

```python
x, y, z = sp.symbols("x, y, z", real = True)
bfs = sp.Matrix([1, x, y, z])    # form sympy vector with linear bases
u_bfs = v_bfs = w_bfs = bfs    # possible bases for linear displacements

ai = sp.symbols(f'a:{len(u_bfs)}')    # unknown constants
bi = sp.symbols(f'b:{len(v_bfs)}')
ci = sp.symbols(f'c:{len(w_bfs)}')

ai = sp.Matrix(ai); bi = sp.Matrix(bi); ci = sp.Matrix(ci)
cs = ai.col_join(bi).col_join(ci)    # form a single vector of constants

u0 = (ai.T@Matrix(u_bfs))[0]    # all possible linear displacements
v0 = (bi.T@Matrix(v_bfs))[0]
w0 = (ci.T@Matrix(w_bfs))[0]

# Use strain-displacement relations to find zero strain contributors:
eqns =[u0.diff(x), v0.diff(y), w0.diff(z), v0.diff(z)+w0.diff(y),
       u0.diff(z)+w0.diff(x),  u0.diff(y)+v0.diff(x)]
s_d0 = sp.solve(eqns, cs)
display(Math(f"\text{{Rigid body displacements: $u_0$}}\n             ={latex(u0.subs(s_d0))}"))
display(Math(f"\hspace{{4.8cm}}\text{{$v_0$}}={latex(v0.subs(s_d0))}"))
display(Math(f"\hspace{{4.8cm}}\text{{$w_0$}}={latex(w0.subs(s_d0))}"))
```

刚体位移：$u_0 = a_0 - b_1y - c_1z$

$v_0 = b_0 + b_1x - c_2z$

$w_0 = c_0 + c_1x + c_2y$

## 5.5 位移势函数

本节介绍通过位移势函数（DPFs）和位移函数来表示位移，从而求解三维问题的技术。

假设位移分量可以从一个势函数导出。该势函数记为 $\psi$，定义在由 $\Gamma$ 边界限定的三维域 $\Omega$ 内，并且是连续可微的。那么，我们可以将位移分量表示为位移势函数的导数：

$$u = \frac{1}{2G} \frac{\partial \psi}{\partial x}; \quad v = \frac{1}{2G} \frac{\partial \psi}{\partial y}; \quad w = \frac{1}{2G} \frac{\partial \psi}{\partial z} \qquad (5.35)$$

如果能找到一个单一的函数 $\psi$，它就能让我们用一个标量函数来表示所有三个位移分量。一旦确定了势函数，所有位移分量——进而所有应变和应力——都可以通过微分得到。

### 5.5.1 位移势函数的条件

利用公式 (5.35)，很明显位移分量的拉普拉斯算子是 $\nabla^2 \psi$ 的梯度。此外，$e$ 可以写成 $\psi$ 的拉普拉斯算子：

$$e = \frac{1}{2G} \nabla^2 \psi \qquad (5.36)$$

因此，公式 (4.4) 中 $e$ 的梯度与 $\nabla^2 \psi$ 的梯度一致。所以，为了满足公式 (4.19) 中的平衡条件，位移势函数必须满足：

$$\frac{\partial}{\partial x} \nabla^2 \psi = 0; \quad \frac{\partial}{\partial y} \nabla^2 \psi = 0; \quad \frac{\partial}{\partial z} \nabla^2 \psi = 0 \qquad (5.37)$$

这意味着 $\nabla^2 \psi$ 的梯度在整个定义域内必须为零。因此，$\nabla^2 \psi$ 必须是常数：

$$\nabla^2 \psi = C \tag{5.38}$$

公式 (5.38) 提供了寻找位移势函数 $\psi$ 的条件。

由于 $\psi$ 满足公式 (5.38)，并利用公式 (5.36)，我们发现 $e$ 必须是常数。这意味着固体的体积变形受到约束。此外，如果 $\nabla^2 \psi = 0$，则 $e = 0$，表明固体的体积保持不变。这一点必须牢记。

### 5.5.2 一些位移势函数

满足公式 (5.38)（其中 $C = 0$）的函数被称为调和函数。对于一般的固体力学问题，手动寻找一个满足公式 (5.38)（其中 $C = 0$）的合适 $\psi$ 并不容易。如参考文献 [2] 所述，可以通过简单的线性组合，利用基函数来构造一个函数。以下是一些迄今为止已发现的调和基函数，可用于构成位移势函数 $\psi(x, y, z)$：

**1. 多项式调和基：**

$1, x, y, z, xz, xy, yz, x^2 - y^2, y^2 - z^2, x^2 - z^2$

这些多项式基函数是使用第2章中开发的`gr.create_nbf()`生成的。如果需要，可以使用`gr.create_nbf()`生成更多基函数。

请注意，`gr.create_nbf()`也可用于生成二维情况下的调和基函数，并在参考文献[7]中用于构造势函数和流函数。

## 2. 有理调和基：

$$\frac{1}{\sqrt{x^2 + y^2 + z^2}}$$

$$\frac{x}{z + \sqrt{x^2 + y^2 + z^2}}, \quad \frac{y}{z + \sqrt{x^2 + y^2 + z^2}}$$

$$\frac{y}{x + \sqrt{x^2 + y^2 + z^2}}, \quad \frac{z}{x + \sqrt{x^2 + y^2 + z^2}}$$

$$\frac{x}{y + \sqrt{x^2 + y^2 + z^2}}, \quad \frac{z}{y + \sqrt{x^2 + y^2 + z^2}}$$

(5.40)

## 3. 对数调和基：

$$\ln(x + \sqrt{x^2 + y^2 + z^2})$$

$$\ln(y + \sqrt{x^2 + y^2 + z^2})$$

$$\ln(z + \sqrt{x^2 + y^2 + z^2})$$

(5.41)

这些基函数的线性组合可用于构成位移势函数。在下一节给出的示例问题中，我们将使用方程(5.40)中的第二项和第三项。

## 5.5.3 生成多项式位移势函数的示例

以下代码片段演示了如何使用`gr.create_nbf()`生成可用于构造位移势函数的调和基函数：

```
# 生成一些用于位移势函数的多项式调和基函数：
x, y, z = symbols('x, y, z')
X = sp.Matrix([x, y, z])
order = 6  # 定义基函数的阶数
DPFs = gr.create_nbf(order, X, dfn=2, prnt=True)
DPFs.T[:3]  # 打印几个示例
```

Dimension=3, order=6, ∇^2
No. of constants=28, should be 28.0
Is ∇^2 ψ=0? Matrix([[0]])! Number of bases=13

$$\left[y^5z - \frac{10y^3z^3}{3} + yz^5, y^6 - 15y^4z^2 + 15y^2z^4 - z^6, xy^4z - 2xy^2z^3 + \frac{xz^5}{5}\right]$$

请注意，方程(5.39)中给出的低阶调和基函数无法完全使用`gr.nabla_f()`生成。我们可以使用`gr.nabla_f()`检查这些基函数是否满足∇^2ψ = 0：

```
bfs = Matrix([x*z, x*y, y*z, x**2-y**2, y**2-z**2, x**2-z**2])
bfs2 = gr.nabla_f(bfs, X, dfn=2, smplfy=2)  # 检查 ∇**2
bfs2.T
```

[0 0 0 0 0 0]

以下代码片段检查用于位移势函数的有理和对数基函数：

```
x, y, z = sp.symbols("x, y, z")
R = sp.sqrt(x**2 + y**2 + z**2)

basis = Matrix([sp.log(R+x), sp.log(R+y), sp.log(R+z)])  # 是
#basis=Matrix([1/R,x/(R+z),y/(R+z),y/(R+x),z/(R+x),x/(R+y),z/(R+y)])# 是
#basis = Matrix([R, R**2, x/R, y/R, sp.log(R)])  # 否

bfs2 = gr.nabla_f(basis, X, dfn=2, smplfy=1)  # 检查 ∇**2=0?
simplify(bfs2).T
```

[0 0 0]

## 5.5.4 位移势函数的局限性

方程(5.38)给出的位移势函数ψ的条件意味着固体中的体积应变在整个问题域内是常数。如果常数C为零，则材料是不可压缩的。这类材料的典型代表是橡胶和软生物组织。通常，许多材料不一定表现出恒定的体积应变。为了避免对固体施加这种人为的约束，我们可以将位移势函数与所谓的位移函数（如Love位移函数和Galerkin位移函数）结合使用。

## 5.6 Galerkin位移函数

Galerkin位移函数通常由三部分函数组成。位移分量可写为：

$$u = \frac{1}{2G} \left[ 2(1 - \nu)\nabla^2\xi - \frac{\partial}{\partial x} \left( \frac{\partial\xi}{\partial x} + \frac{\partial\eta}{\partial y} + \frac{\partial\zeta}{\partial z} \right) \right]$$

$$v = \frac{1}{2G} \left[ 2(1 - \nu)\nabla^2\eta - \frac{\partial}{\partial y} \left( \frac{\partial\xi}{\partial x} + \frac{\partial\eta}{\partial y} + \frac{\partial\zeta}{\partial z} \right) \right] \quad (5.42)$$

$$w = \frac{1}{2G} \left[ 2(1 - \nu)\nabla^2\zeta - \frac{\partial}{\partial z} \left( \frac{\partial\xi}{\partial x} + \frac{\partial\eta}{\partial y} + \frac{\partial\zeta}{\partial z} \right) \right]$$

其中$\xi(x, y, z)$、$\eta(x, y, z)$和$\zeta(x, y, z)$表示三个Galerkin位移函数。显然，这些不是位移场的势函数。

将方程(5.42)代入用位移表示的平衡方程(4.19)，我们得到这些函数的条件：

$$\nabla^4\xi = 0; \quad \nabla^4\eta = 0; \quad \nabla^4\zeta = 0 \quad (5.43)$$

这些是齐次双调和方程，类似于应力方法中使用的应力函数方程，只是现在是在三维情况下。有许多函数满足这些条件。以下是一些示例。

### 5.6.1 一些Galerkin位移函数

满足方程(5.43)的函数本质上是调和的，类似于前面讨论的应力函数。以下是一些已知的三维基函数，可以通过线性组合构成位移函数$\xi(x, y, z)$、$\eta(x, y, z)$或$\zeta(x, y, z)$。

## 1. 多项式基：

$1, x, y, z, xy, xz, yz, x^2, y^2, z^2,$

$\leq$ 二阶

$x^3, y^3, z^3, yzx^3, xyz^3, xy^3z, y^2(z^2 - x^2), x^2(z^2 - y^2),$

$y^3(x^2 - z^2), x^3(y^2 - z^2), z^3(x^2 - y^2)$

三阶

$yz^3, y^2z^2 - \frac{z^4}{3}, y^3z, y^4 - z^4, xz^3, xyz^2, xy^2z, xy^3,$

$x^2z^2 - \frac{z^4}{3}, x^2yz, x^2y^2 - \frac{z^4}{3}, x^3z, x^3y, x^4 - z^4$

四阶

$y^2z^3 - \frac{z^5}{5}, y^3z^2 - yz^4, y^4z - \frac{z^5}{5}, y^5 - 5yz^4,$

$xyz^3, xy^2z^2 - \frac{xz^4}{3}, xy^3z, xy^4 - xz^4, x^2z^3 - \frac{z^5}{5},$

$x^2yz^2 - \frac{yz^4}{3}, x^2y^2z - \frac{z^5}{15}, x^2y^3 - yz^4, x^3z^2 - xz^4,$

$x^3yz, x^3y^2 - xz^4, x^4z - \frac{z^5}{5}, x^4y - yz^4, x^5 - 5xz^4$

五阶

......

(5.44)

请注意，这包括了方程(5.39)中给出的所有项，因为任何满足$\nabla^2 f = 0$的函数$f$也满足$\nabla^4 f = 0$。

## 2. 有理基：

方程(5.40)中的所有项以及

$R, R^2$

(5.45)

$\frac{x}{R}, \frac{y}{R}, \frac{z}{R}$

## 3. 对数基：

方程(5.41)中的所有项以及

$x \ln(R + z), y \ln(R + z), z \ln(R + z)$

(5.46)

$x \ln(R + x), y \ln(R + x), z \ln(R + x)$

$x \ln(R + y), y \ln(R + y), z \ln(R + y)$

其中$R = \sqrt{x^2 + y^2 + z^2}$。文本内容看起来基本清晰。

请注意，位移函数可以使用任何基项的线性组合构成。无需使用所有这些项，并且$\xi(x, y, z)$、$\eta(x, y, z)$或$\zeta(x, y, z)$不必相同。通常，位移函数所需的项是根据经验手动挑选的。

### 5.6.2 生成位移函数的示例

以下是一个简单的Python代码，可用于生成或检查位移函数。我们以$\xi(x, y, z)$为例：

```
x, y, z = symbols('x, y, z')
X = sp.Matrix([x, y, z])
order = 4  # 定义基函数的阶数
DFs = gr.create_nbf(order, X, dfn=4, prnt=True)
display(DFs.T[:11])  # 显示示例项

order = 5  # 定义基函数的阶数
DFs = gr.create_nbf(order, X, dfn=4, prnt=True)
display(DFs.T[:8])  # 显示示例项
```

Dimension=3, order=4, $\nabla^4$
No. of constants=15, should be 15.0
Is $\nabla^4 \psi=0$? Matrix([[0]])! Number of bases=14

$\left[ yz^3, y^2z^2 - \frac{z^4}{3}, y^3z, y^4 - z^4, xz^3, xyz^2, xy^2z, xy^3, x^2z^2 - \frac{z^4}{3}, x^2yz, x^2y^2 - \frac{z^4}{3} \right]$

Dimension=3, order=5, $\nabla^4$
No. of constants=21, should be 21.0
Is $\nabla^4 \psi=0$? Matrix([[0]])! Number of bases=18

$\left[ y^2z^3 - \frac{z^5}{5}, y^3z^2 - yz^4, y^4z - \frac{z^5}{5}, y^5 - 5yz^4, xyz^3, xy^2z^2 - \frac{xz^4}{3}, xy^3z, xy^4 - xz^4 \right]$

```
# 检查函数f是否满足 $
abla^4 f = 0$。示例：
DFs4 = gr.nabla_f(DFs, X, dfn=4, smplfy=2)
display(Math(f"\text{{对于多项式位移函数，$\nabla^4f = 0$？}} \ 
{latex(DFs4.T[:18])}"))

# 检查有理和对数位移函数。
R = sp.sqrt(x**2 + y**2 + z**2)
#basis=Matrix([R, R**2, x/R, y/R, z/R])  # $\nabla^4=0$, $\nabla^2\neq0$
basis=Matrix([x*sp.log(R+z), y*sp.log(R+z), z*sp.log(R+z)])  # $\nabla^4=0$, $\nabla^2\neq0$

bfs4 = gr.nabla_f(basis, X, dfn=4, smplfy=1)  # 检查 $\nabla^4$
display(Math(f"\text{{对于有理和对数位移函数，$\nabla^4f=0$？}} \ 
{latex(sp.simplify(bfs4).T)}"))
```

对于多项式位移函数（DFs），

$\nabla^4 f = 0? [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]$

对于有理和对数位移函数（DFs），$\nabla^4 f = 0? [0 \quad 0 \quad 0]$

## 5.6.3 使用位移函数的求解过程

使用伽辽金位移函数的求解过程如下：

1.  找到满足方程 (5.43) 的基函数的线性组合，作为伽辽金位移函数。通常，位移函数是根据问题设置和已知经验假设的。
2.  使用方程 (5.42) 推导位移，仅涉及微分运算。
3.  应用方程 (4.21) 中的应力-位移关系来计算应力，同样仅涉及微分运算。
4.  位移函数中的常数将出现在位移和应力表达式中。然后可以使用边界条件来确定这些常数。

我们通过以下示例问题来演示此过程，并编写了 Python 代码以辅助求解。相同的方法可以（经过修改）应用于其他类似问题。

## 5.7 受剪切力的三维半空间

### 5.7.1 问题设置

考虑一个由均匀各向同性线性弹性材料制成的三维（3D）半空间。该半空间在其表面受到一个沿给定方向的点/集中剪切力，如图 5.10 所示。目标是找到三维空间中任意点位移和应力的解析公式。为简单起见且不失一般性，我们使用笛卡尔坐标系，原点位于力作用点，并使 $x$ 方向与剪切力方向对齐。

这是一个非轴对称的三维问题（不同于第 5 章讨论的点垂直力问题）。因此，解需要使用位移势函数和伽辽金位移函数。

![img/1efa499e54f125ba967a3ee5769e0525_284_0.png](img/1efa499e54f125ba967a3ee5769e0525_284_0.png)

**图 5.10.** 一个在其表面 $x$ 方向受剪切力的三维半空间。

该问题的条件如下：

1.  **上表面的应力边界条件**：

    $$\sigma_{zx} = \sigma_{zy} = \sigma_{zz} = 0 \quad \text{在 } z = 0 \text{ 且 } R \neq 0 \text{ 处} \qquad (5.47)$$

2.  **域内的积分平衡条件**：

    由于外力是点力，作用点处的解是奇异的。平衡条件必须用积分形式表示，定义在远离奇异点的地方。为方便起见，我们选择一个平行于表面的任意平面，位于非零正 $z > 0$ 处。该平面上所有应力的积分必须满足以下平衡条件：

    $$\sum F_x = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \sigma_{zx} dxdy + P = 0$$
    $$\sum F_y = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \sigma_{zy} dxdy = 0$$
    $$\sum F_z = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \sigma_{zz} dxdy = 0$$
    $$\sum M_x = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (y\sigma_{zz} - z\sigma_{zy}) dxdy = 0$$
    $$\sum M_y = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (x\sigma_{zz} - z\sigma_{zx}) dxdy = 0$$
    $$\sum M_z = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} (y\sigma_{zx} - x\sigma_{zy}) dxdy = 0$$

### 5.7.2 位移函数（DFs）和位移势函数（DPFs）的选择

对于此问题，我们使用以下位移函数（DFs）：

$$\xi(x, y, z) = c_0 R$$
$$\eta(x, y, z) = 0$$
$$\zeta(x, y, z) = c_1 x \ln(R + z)$$

其中 $R = \sqrt{x^2 + y^2 + z^2}$。位移函数有两个系数 $c_0$ 和 $c_1$。

由于问题有六个边界条件，如方程 (5.47) 和 (5.48) 所示，我们需要额外的系数。因此，我们引入方程 (5.40) 中的第二项作为位移势函数（DPF）的基函数：

$$\psi(x, y, z) = c_2 \frac{x}{R + z}$$

此项增加了系数 $c_2$。因此，我们在假设的位移函数中总共有三个系数。

位移将通过将使用方程 (5.42) 和 (5.35) 推导出的位移相加来计算。然后我们按照前面概述的步骤来求解，并编写以下 Python 代码来逐步实现：

请注意，此过程中推导出的表达式可能变得相当冗长和复杂，特别是当使用有理调和和对数调和基函数时。复杂性往往会累积，可能导致表达式过于繁琐。为了缓解这种情况，我们经常手动简化表达式。虽然简化过程的细节可能并不总是提供，但会立即进行后续检查，以确保手动简化的表达式与使用 SymPy 推导出的表达式相匹配。

### 5.7.3 求解技巧和 Python 代码

让我们从定义必要的变量开始。

```python
G, v, P = sp.symbols("G, v, P", nonnegative=True)
x, y, z = sp.symbols("x, y, z")
c0, c1, c2 = sp.symbols("c0, c1, c2")

ux, uy, uz = sp.symbols("u_x, u_y, u_z")
σxx,σyy,σzz,σyz,σxz,σxy = sp.symbols("σ_xx,σ_yy,σ_zz,σ_yz,σ_xz,σ_xy")
```

#### 5.7.3.1 步骤 1：来自位移函数（DF）的解

第一步是计算位移和应力 $\sigma_{zz},\sigma_{zy}$ 和 $\sigma_{zx}$，因为我们有这些应力的边界条件，这将有助于确定系数。

首先，构建并检查基函数。

```python
R = sp.sqrt(x**2 + y**2 + z**2)
ξ = c0*R                                    # 位移函数
ζ = c1*x*sp.log(R+z)

div_df=(ξ.diff(x,1)+ζ.diff(z,1)).simplify()  # 位移函数的散度
nab2ξ =(ξ.diff(x,2)+ξ.diff(y,2)+ξ.diff(z,2)).simplify()  # ∇^2ξ
#nab2η= η.diff(x,2)+η.diff(y,2)+η.diff(z,2)    # 此问题中 η = 0
nab2ζ = (ζ.diff(x,2)+ζ.diff(y,2)+ζ.diff(z,2)).factor()    # ∇^2ζ

nab4ξ=(nab2ξ.diff(x,2)+nab2ξ.diff(y,2)+nab2ξ.diff(z,2)).simplify()  #∇^4
nab4ζ=(nab2ζ.diff(x,2)+nab2ζ.diff(y,2)+nab2ζ.diff(z,2)).simplify()
print(nab4ξ, nab4ζ)                          # 检查  ^4ξ=0,  ^4ζ=0 ?
```

```
0 0
```

可以观察到，对于 $c_0$ 和 $c_1$ 的任何值，齐次双调和方程都得到满足。

接下来，通过微分计算位移分量：

```python
ux1 = (1/(2*G)*(2*(1-ν)*nab2ζ-div_df.diff(x,1))).simplify()
#ux1                     # 1：来自位移函数的位移

uy1 = (1/(2*G)*(-div_df.diff(y,1))).simplify()                     # 计算

uz1_=(1/(2*G)*(2*(1-ν)*nab2ζ-div_df.diff(z,1))).simplify()   # 已计算
uz1 = 1/(2*G)*(-4*x*c1*(ν-1)/((z+R)*R) + x*z*(c0+c1)/R**3) # 已简化
# 检查简化公式的正确性：
print(f" 简化后的公式是否正确？ {(uz1-uz1_).simplify()==0}")

display(Math(f" \text{{来自 DF 的位移，$u_{{x1}}$}}=\n{latex(ux1)}"))
display(Math(f" \text{{来自 DF 的位移，$u_{{y1}}$}}=\n{latex(uy1)}"))
display(Math(f" \text{{来自 DF 的位移，$u_{{z1}}$}}=\n{latex(uz1)}"))
```

```
简化后的公式是否正确？ True
```

来自 DF 的位移，
$$u_{x1} = \frac{x^2 (c_0 + c_1) - (x^2 + y^2 + z^2) (4c_0 (\nu - 1) + c_0 + c_1)}{2G (x^2 + y^2 + z^2)^{\frac{3}{2}}}$$

来自 DF 的位移，$u_{y1} = \frac{xy (c_0 + c_1)}{2G (x^2 + y^2 + z^2)^{\frac{3}{2}}}$

来自 DF 的位移，$u_{z1} = \frac{-\frac{4c_1 x(\nu-1)}{(z+\sqrt{x^2+y^2+z^2})\sqrt{x^2+y^2+z^2}} + \frac{xz(c_0+c_1)}{(x^2+y^2+z^2)^{\frac{3}{2}}}}{2G}$

在前面的代码单元格中，我们简化了位移 $u_{z1}$，以便于后续推导。

现在，使用方程 (4.21) 计算应力 $\sigma_{zz}$、$\sigma_{zy}$ 和 $\sigma_{zx}$。

```python
#使用位移函数计算体积应变 e（位移散度）：
e =(ux1.diff(x,1).simplify()+uy1.diff(y,1).simplify()+uz1.diff(z,1))

σzz1 = (2*G*(ν/(1-2*ν)*e+uz1.diff(z,1)))
σyz1 = (G*(uz1.diff(y,1)+uy1.diff(z,1)))
σxz1 = (G*(uz1.diff(x,1)+ux1.diff(z,1)))
#σzz1.simplify()                     # 1：来自 DF 的应力，表达式很长
```

请注意，这些来自势函数的解包含未知常数 $c_0$ 和 $c_1$。

## 5.7.3.2 第二步：来自位移势函数的解

我们使用位移势函数来计算位移以及 $\sigma_{zz}$、$\sigma_{zy}$ 和 $\sigma_{zx}$。

```python
$\psi$ = sp.symbols("$\psi$")
$\psi$ = c2*x/(R+z)
nab2$\psi$ = $\psi$.diff(x,2)+$\psi$.diff(y,2)+$\psi$.diff(z,2)
#nab2$\psi$.simplify()

ux2 = 1/(2*G)*$\psi$.diff(x,1)
#ux2

uy2 = 1/(2*G)*$\psi$.diff(y,1)
uz2 = 1/(2*G)*$\psi$.diff(z,1)

display(Math(f" \text{{Displacement from DPF, $u_{{x2}}$}}=\n{latex(ux2)}"))
display(Math(f" \text{{Displacement from DPF, $u_{{y2}}$}}=\n{latex(uy2)}"))
display(Math(f" \text{{Displacement from DPF, $u_{{z2}}$}}=\n{latex(uz2)}"))
```

来自位移势函数的位移，

$$u_{x2} = \frac{-\frac{c_2 x^2}{\left(z+\sqrt{x^2+y^2+z^2}\right)^2 \sqrt{x^2+y^2+z^2}} + \frac{c_2}{z+\sqrt{x^2+y^2+z^2}}}{2G}$$

来自位移势函数的位移，$u_{y2} = -\frac{c_2 x y}{2G\left(z+\sqrt{x^2+y^2+z^2}\right)^2 \sqrt{x^2+y^2+z^2}}$

来自位移势函数的位移，$u_{z2} = \frac{c_2 x\left(-\frac{z}{\sqrt{x^2+y^2+z^2}}-1\right)}{2G\left(z+\sqrt{x^2+y^2+z^2}\right)^2}$

```python
# e =(ux2.diff(x,1)+uy2.diff(y,1)+uz2.diff(z,1))
#e.simplify()

$\sigma_{zz2}$ = $\psi$.diff(z,2)
$\sigma_{yz2}$ = $\psi$.diff(y,1).diff(z,1)
$\sigma_{xz2}$ = $\psi$.diff(x,1).diff(z,1)

$\sigma_{zz2}$.simplify()
```

$$\frac{c_2 x \left( -\left(x^2+y^2\right) \left(x^2+y^2+z^2\right) + 2 \left(z + \sqrt{x^2+y^2+z^2}\right) \left(x^2+y^2+z^2\right)^{\frac{3}{2}} \right)}{\left(z + \sqrt{x^2+y^2+z^2}\right)^2 \left(x^2+y^2+z^2\right)^{\frac{5}{2}}}$$

请注意，这些来自势函数的解仅包含未知常数 $c_2$。

## 5.7.3.3 第三步：使用应力边界条件

我们现在可以利用半空间表面的应力边界条件来求解常数，这些条件由公式 (5.47) 给出。

```python
sln = sp.solve([(σzz1+σzz2).subs({z:0}),(σxz1+σxz2).subs({z:0}),
                (σyz1+σyz2).subs({z:0})], [c0, c1, c2])
sln                # should be: c0 = c2/(2*(1-ν)*(1-2*ν)); c1=-c2/(2*ν-2)
```

$$\left\{ c_0 : \frac{c_2}{4\nu^2 - 6\nu + 2}, \quad c_1 : -\frac{c_2}{2\nu - 2} \right\}$$

我们已经用 $c_2$ 表示了 $c_0$ 和 $c_1$。现在我们可以将 $c_0$ 和 $c_1$ 代回解中，并将所有内容仅用 $c_2$ 表示。这在下面的代码片段中完成。由 SymPy 计算的解表达式用下划线 "_" 表示，这些表达式可能相当复杂。因此，我们进行了手动简化以产生更简单的表达式，然后确认手动简化的表达式与代码找到的原始表达式相同。

```python
#c0_c2 = sln[c0].simplify()                # c0 expressed in c2
#c1_c2 =sln[c1]                            # c1 expressed in c2; c1_c2 = -c2/(2*ν - 2)
                                           # Note: 4ν^2-6ν + 2 = c2*(2*(1-ν)*(1-2*ν))
c0_c2 = c2/(2*(1-ν)*(1-2*ν))              # set the relationship of the coeffs.
c1_c2 = -c2/(2*ν - 2)

ux1c2_ = ux1.subs({c0:c0_c2, c1:c1_c2})   # compute displacements in c2
ux1c2 = -c2/(2*G*(2*ν-1))*(x**2/R**3 + 1/R) # simplified
# Check correctness of the simplified formula:
print(f" Is the simplified one correct ? "
      f"{(ux1c2_.simplify()-ux1c2.simplify()).simplify()==0}")
```

```python
uy1c2_ = uy1.subs({c0:c0_c2, c1:c1_c2})
uy1c2 = -c2*x*y/(2*G*(2*v - 1)*(x**2 + y**2 + z**2)**(3/2))
print(f" Is the simplified one correct ? " # check
    f"{(uy1c2_.simplify()-uy1c2.simplify()).simplify()==0}")

uz1c2_ = uz1.subs({c0:c0_c2, c1:c1_c2})
uz1c2=c2*x/((1-2*v)*(1-v)*4*G)*(z/R**3 + 4*(-v+1)*(1-2*v)/((R+z)*R
    + (1-2*v)*z/R**3)
print(f" Is the simplified one correct ? " # check
    f"{(uz1c2_.simplify()-uz1c2.simplify()).simplify()==0}")

display(Math(f" \text{{From DF with c2, $u_{{x1}}$}}=\n    {latex(ux1c2)}"))
display(Math(f" \text{{From DF with c2, $u_{{y1}}$}}=\n    {latex(uy1c2)}"))
display(Math(f" \text{{From DF with c2, $u_{{z1}}$}}=\n    {latex(uz1c2)}"))
```

Is the simplified one correct ? True
Is the simplified one correct ? True
Is the simplified one correct ? True

来自位移函数（含 c2），$u_{x1} = -\frac{c_2 \left(\frac{x^2}{(x^2+y^2+z^2)^{\frac{3}{2}}} + \frac{1}{\sqrt{x^2+y^2+z^2}}\right)}{2G(2\nu - 1)}$

来自位移函数（含 c2），$u_{y1} = -\frac{c_2xy}{2G(2\nu - 1)(x^2 + y^2 + z^2)^{1.5}}$

来自位移函数（含 c2），
$u_{z1} = \frac{c_2x \left(\frac{z(1-2\nu)}{(x^2+y^2+z^2)^{\frac{3}{2}}} + \frac{z}{(x^2+y^2+z^2)^{\frac{3}{2}}} + \frac{(1-2\nu)(4-4\nu)}{(z+\sqrt{x^2+y^2+z^2})\sqrt{x^2+y^2+z^2}}\right)}{4G(1-2\nu)(1-\nu)}$

## 5.7.3.4 合并解

让我们合并从伽辽金位移函数和位移势函数得到的解。同样，我们进行了手动简化，并将解表示为更简单的形式。

```python
ux12 = ux1c2 + ux2  # ux2 is already expressed in c0

uy12_ = uy1c2 + uy2  # computed
uy12=-c2/(2*G*(2*v-1))*(x*y/R**3+x*y*(2*v-1)/((z+R)**2*R)) # simplified
print(f" Is the simplified one correct ? "  # check
      f"{(uy12_-uy12).factor().evalf().simplify().subs(1.0,1)==0}")

uz12_ = uz1c2 + uz2
uz12 = c2/(2*G*(2*v - 1))*(-x*z/R**3 + (2*v - 1)*x/((z+R)*R))
print(f" Is the simplified one correct ? "  # check
      f"{(uz12_.simplify()-uz12.simplify()).simplify()==0}")

σxz_c2_=(G*(uz12.diff(x,1).simplify()+ux12.diff(z,1).simplify()))
σxz_c2 = 3*c2*x**2*z/((2*v-1)*R**5)  # simplified
print(f" Is the simplified one correct ? "  # check
      f"{(σxz_c2_.simplify()-σxz_c2.simplify()).simplify()==0}")

display(Math(f" \text{{Stress with c2, $\sigma_{{xz}}$}}={latex(σxz_c2)}"))
```

Is the simplified one correct ? True
Is the simplified one correct ? True
Is the simplified one correct ? True

应力（含 c2），$\sigma_{xz} = \frac{3c_2x^2z}{(2\nu - 1)(x^2 + y^2 + z^2)^{\frac{5}{2}}}$

请注意，手动简化给定的表达式可能相当具有挑战性。有用的 SymPy 方法包括 `simplify()`、`factor()`、`expand()`、`sp.apart()`、`collect()` 等。一个有效的技巧是定义一个新的变量名，并用它来替换表达式中的长项。以下是一个示例：

```python
q = symbols('q', positive=True)
dict_ = {x**2 + y**2 + z**2: q**2}  # replace x**2+y**2+z**2 by q
temp_ = σxz_c2_.subs(dict_).simplify()  # σxz_c2_ is very long
temp_ = temp_.subs(q**2, x**2 + y**2 + z**2)  # substitute back

display(Math(f" \text{{simplified expression}}:\small{{latex(temp_)}}"))
```

simplified expression: $\frac{3c_2x^2z}{(2\nu - 1)(x^2 + y^2 + z^2)^{\frac{5}{2}}}$

这在前面的代码片段中使用了。使用类似的方法，通常可以推导出更简单的公式。

## 5.7.3.5 使用积分平衡条件

我们现在使用公式 (5.48) 中的第一个方程来确定 $c_2$：

$$\sum F_x = 0 : \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \sigma_{zx} dx dy + P = 0 \quad (5.51)$$

为了避免奇点，我们对 $\sigma_{zx}$ 设置 $z = 1$。由于公式 (5.51) 必须在任何 $z$ 处都满足，因此除了 0 之外的任何 $z$ 值都是可接受的。由于这是在整个 $x-y$ 平面 $(-\infty, \infty) \times (-\infty, \infty)$ 上的二重积分，并且被积函数关于 $x$ 和 $y$ 对称，我们对第一象限 $(0, \infty) \times (0, \infty)$ 进行积分，然后将结果乘以 4。然后可以分两阶段进行域缩减的二重积分。首先，让我们沿 $y$ 轴积分：

```python
sxz_z1 = sxz_c2.subs(z,1)
sxz_intx = sp.integrate(sxz_z1, (y, 0, oo))  # integrate along y
sxz_intx
```

$$\frac{2c_2x^2}{(x^2 + 1)^2 (2\nu - 1)}$$

接下来，沿 $x$ 轴积分：

```python
sxz_int = (4*sp.integrate(sxz_intx, (x, 0, oo))).evalf() # int. along x
display(Math(f"\text{{Stress $\sigma_{{xz}}$ integrated}}=\{latex(sxz_int)}"))
```

Stress $\sigma_{xz}$ integrated $= \frac{6.28318530717959c_2}{2.0\nu - 1.0}$

请注意 $2\pi = 6.28318530717959$；我们可以将这个值代回，然后使用公式 (5.51) 求解 $c_2$。找到 $c_2$ 后，$c_0$ 和 $c_1$ 都可以通过代入来确定。

```python
sxz_int= (2*sp.pi)*c2/(2*v-1)  # write in pi value
sln_c2 = sp.solve(sxz_int+P, c2)[0]
sln_c2  # solution for coefficient c2
display(Math(f"\text{{Coefficient $c_2$ found}}= {latex(sln_c2)}"))
c0_ = c0_c2.subs(c2,sln_c2)
display(Math(f"\text{{Coefficient $c_0$ found}}= {latex(c0_)}"))
c1_ = c1_c2.subs(c2,sln_c2)
display(Math(f"\text{{Coefficient $c_1$ found}}= {latex(c1_)}"))
```

Coefficient $c_2$ found $= \frac{P(1 - 2\nu)}{2\pi}$

系数 $c_0$ 求得 = $\frac{P}{2\pi (2 - 2\nu)}$

系数 $c_1$ 求得 = $-\frac{P (1 - 2\nu)}{2\pi (2\nu - 2)}$

## 5.7.3.6 最终解集

既然所有系数都已求得，我们可以将这些值代入公式，以获得完整的解集。

### 位移解：

```python
#R_ = symbols('R', positive=True)  # R:symbol (not variable) in formulas
sln_c2 = (1-2*v)*P/(2*sp.pi)
dict_c2 = {c2:sln_c2}
R = sp.symbols("R", positive=True)
dict_R = {x**2 + y**2 + z**2: R**2}

ux = ux12.subs(dict_c2)
ux_ = ux.subs(dict_R).simplify()
display(Math(f"\text{{Final displacement $u_x$}}= {latex(ux_)}"))

uy = uy12.subs(dict_c2)
uy_ = uy.subs(dict_R).simplify()
display(Math(f"\text{{Final displacement $u_y$}}= {latex(uy_)}"))

uz = uz12.subs(dict_c2)
uz_ = uz.subs(dict_R).simplify()
display(Math(f"\text{{Final displacement $u_z$}}= {latex(uz_)}"))
```

最终位移
$$u_x = \frac{P \left(R^2 (2\nu - 1) \left(-R(R + z) + x^2\right) + (R + z)^2 \left(R^2 + x^2\right)\right)}{4\pi G R^3 (R + z)^2}$$

最终位移 $u_y = \frac{Pxy \left(R^2 (2\nu - 1) + (R + z)^2\right)}{4\pi G R^3 (R + z)^2}$

最终位移 $u_z = -\frac{Px \left(R^2 (2\nu - 1) - z(R + z)\right)}{4\pi G R^3 (R + z)}$

**应力解：** 应力分量可以通过使用公式 (4.21) 对位移解进行微分得到。相应的代码片段如下：

```python
# use displacement expression ux,..., NOT ux_,...:
# Compute the volume strain (disp. divergence)
e =(ux.diff(x,1) + uy.diff(y,1) + uz.diff(z,1))
σxx = (2*G*(v/(1-2*v)*e + ux.diff(x,1)))
#σxx.factor() #numerator, denominator = σxx.as_numer_denom()

σyy = (2*G*(v/(1-2*v)*e + uy.diff(y,1)))
σzz = (2*G*(v/(1-2*v)*e + uz.diff(z,1)))
σyz = ( G*(uy.diff(z,1) + uz.diff(y,1)))
σxy = ( G*(ux.diff(y,1) + uy.diff(x,1)))
```

**注意：** 由于位移函数的复杂性，得到的应力表达式可能相当复杂和冗长。因此，需要仔细且费力地进行简化——既使用 SymPy 也使用手动方法——以尽可能地简化表达式。我们将不再深入探讨这个冗长的过程。相反，我们将在以下更易读的公式中总结位移和应力解，如参考文献 [6] 所示。鉴于这本教科书出版于近 50 年前，这些公式很可能是手工推导的，尽管确切的来源尚不确定：

$$u_x = \frac{P}{4\pi G} \left\{ \frac{2(1-\nu)R+z}{R(R+z)} + \frac{[2R(\nu R+z)+z^2]x^2}{R^3(R+z)^2} \right\}$$

$$u_y = \frac{P}{4\pi G} \left\{ \frac{[2R(\nu R+z)+z^2]xy}{R^3(R+z)^2} \right\}$$

$$u_z = \frac{P}{4\pi G} \left\{ \frac{(1-2\nu)x}{R(R+z)} + \frac{xz}{R^3} \right\}$$

$$\sigma_{xx} = \frac{Px}{2\pi R^3} \left\{ \frac{1-2\nu}{(R+z)^2} \left( R^2-y^2-\frac{2Ry^2}{R+z} \right) - \frac{3x^2}{R^2} \right\} \quad (5.52)$$

$$\sigma_{yy} = \frac{Px}{2\pi R^3} \left\{ \frac{1-2\nu}{(R+z)^2} \left( 3R^2-x^2-\frac{2rx^2}{R+z} \right) - \frac{3y^2}{R^2} \right\}$$

$$\sigma_{zz} = -\frac{3Pxz^2}{2\pi R^5}; \quad \sigma_{zy} = -\frac{3Pxyz}{2\pi R^5}; \quad \sigma_{zx} = -\frac{3Px^2z}{2\pi R^5}$$

$$\sigma_{xy} = \frac{Py}{2\pi R^3} \left\{ \frac{1-2\nu}{(R+z)^2} \left( -R^2+x^2+\frac{2rx^2}{R+z} \right) - \frac{3x^2}{R^2} \right\}$$

**注意：** 变量 $R$ 定义为 $R = \sqrt{x^2+y^2+z^2}$。需要提及的是，即使借助 SymPy，获得精确且简洁的公式也可能具有挑战性。为了验证手写公式与使用上述代码计算的公式的准确性，可以使用以下代码片段作为示例：

```python
# An example: check the correctness of displacement ux:
ux_ = P/(4*sp.pi*G)*((2*(1 - v)*R + z)/(R*(R + z))+  # textbook formula
    (2*R*(v*R + z) + z**2)*x**2/(R**3*(R + z)**2))

dictR = {R**2: x**2 + y**2 + z**2}
print(f" Is the simplified one correct ? "          # substitute and check
    f"{(ux-ux_.subs(dictR)).simplify()==0}")
```

Is the simplified one correct ? True

```python
# An example: check the correctness of stresses:
σxx_ = P*x/(2*sp.pi*R**3)*(((1-2*v)/(R + z)**2)*(R**2 - y**2 - \
    2*R*y**2/(R + z))-3*x**2/R**2)  # textbook formulas
σzz_ = -3*P*x*z**2/(2*sp.pi*R**5)

print(f" Is the simplified one correct ? "          # check
    f"{(σxx - σxx_.subs(dictR)).simplify()==0}")
print(f" Is the simplified one correct ? "          # check
    f"{(σzz - σzz_.subs(dictR)).simplify()==0}")
#executed in 47.8s, finished 09:30:21 2025-02-21
```

Is the simplified one correct ? True
Is the simplified one correct ? True

从公式 (5.52) 可以明显看出，在半空间顶面 ($z = 0$) 上的三个应力 $\sigma_{zz}$、$\sigma_{zy}$ 和 $\sigma_{zx}$ 均为零。通过简单检查应力的对称性，并将 $\sigma_{zz}$、$\sigma_{zy}$ 和 $\sigma_{zx}$ 代入公式 (5.48)，可以很容易地验证平衡条件得到满足。值得注意的是，任何反对称函数在对称域上的积分结果为零。

## 5.7.4 其他方向的力

如果剪力作用在 $y$ 方向，我们可以用完全相同的方式获得解。所需做的只是使用以下位移函数代替：

$\xi(x, y, z) = 0, \quad \eta(x, y, z) = c_0 R, \quad \zeta(x, y, z) = c_1 y \ln(R + z) \qquad (5.53)$

以及位移势函数：

$\psi(x, y, z) = c_2 \frac{y}{R + z} \qquad (5.54)$

事实上，没有必要重复整个求解过程。我们只需取 $x$ 方向剪力的解，并交换 $x$ 和 $y$ 坐标即可。

读者可能会考虑，如果点力是 $z$ 方向的垂直力，应该使用什么位移函数和位移势函数。这类问题是轴对称的，在柱坐标系中更容易求解，如参考文献 [6] 所示。

值得注意的是，只要表达式不是过长，获得应力的解析闭式解是首选。然而，这并不像获得位移的闭式解那样关键。这是因为应力可以通过微分轻松获得，并且只要位移有闭式解，就可以始终使用数值方法高效地计算精确解（达到机器精度）。

## 5.8 给定位移的数值应力分析

如前所述，当位移函数过于复杂时，即使借助 SymPy，推导应力公式也可能成为一项艰巨的任务。在这种情况下，使用数值方法获得解通常更有效。本节将演示这一过程。我们将使用参考文献 [8] 中的代码并进行修改来完成此任务。

我们将考虑相同的半空间固体，其顶面作用有点力。在本研究中，我们将使用上一节通过叠加 $P_x$、$P_y$ 和 $P_z$ 的位移解推导出的解析位移解。这个解是经典的，也可以在各种书籍和论文中找到，例如教科书 [6, 9]。位移的完整公式集由 [9] 给出

$$u_x = \frac{(1+\nu)}{2\pi E} \left\{ \left[ \frac{xz}{R^3} - \frac{(1-2\nu)x}{R(R+z)} \right] P_z + \frac{2(1-\nu)R+z}{R(R+z)} P_x + \frac{[2R(\nu R+z)+z^2]x}{R^3(R+z)^2}(xP_x+yP_y) \right\}$$

$$u_y = \frac{(1+\nu)}{2\pi E} \left\{ \left[ \frac{yz}{R^3} - \frac{(1-2\nu)y}{R(R+z)} \right] P_z + \frac{2(1-\nu)R+z}{R(R+z)} P_y + \frac{[2R(\nu R+z)+z^2]y}{R^3(R+z)^2}(xP_x+yP_y) \right\}$$

$$u_z = \frac{(1+\nu)}{2\pi E} \left\{ \left[ \frac{2(1-\nu)}{R} - \frac{z^2}{R^3} \right] P_z + \left[ \frac{1-2\nu}{R(R+z)} + \frac{z}{R^3} \right] (xP_x+yP_y) \right\}$$

其中 $E$ 是杨氏模量，$E = 2(1+\nu)G$，$R = \sqrt{x^2+y^2+z^2}$，$P_i(i=x,y,z)$ 是作用点力向量的三个分量

在原点 (0,0,0) 处。定义这些位移的 Python 代码如下：

```python
# 以下代码片段用于格式化图形。
repo = "https://raw.githubusercontent.com/nicoguaro/matplotlib_styles/master"
style = repo + "/styles/minimalist.mplstyle"
plt.style.use(style)

# 定义符号变量：
x, y, z, R, E, v, Px, Py, Pz = symbols('x y z R E v P_x P_y P_z')

# x, y, z 方向的位移
ux = (1+v)/(2*pi*E)*((x*z/R**3 - (1-2*v)*x/(R*(R+z)))*Pz +
    (2*(1-v)*R+z)/(R*(R+z))*Px +
    ((2*R*(v*R+z) + z**2)*x)/(R**3*(R+z)**2)*(x*Px + y*Py))

uy = (1+v)/(2*pi*E)*((y*z/R**3 - (1-2*v)*y/(R*(R+z)))*Pz +
    (2*(1-v)*R+z)/(R*(R+z))*Py +
    ((2*R*(v*R+z) + z**2)*y)/(R**3*(R+z)**2)*(x*Px + y*Py))

uz = (1+v)/(2*pi*E)*((2*(1-v)/R + z**2/R**3)*Pz +
    ((1-2*v)/(R*(R+z)) + z/R**3)*(x*Px + y*Py))
display(Math(f" \\text{{$u_x$}}= {latex(ux)}"))    # 显示一个示例
```

$$u_x = \frac{(\nu + 1) \left(\frac{P_x(R(2-2\nu)+z)}{R(R+z)} + P_z \left(-\frac{x(1-2\nu)}{R(R+z)} + \frac{xz}{R^3}\right) + \frac{x(P_x x+P_y y)(2R(R\nu+z)+z^2)}{R^3(R+z)^2}\right)}{2\pi E}$$

不失一般性，我们可以设 $P_y = 0$，这意味着我们特意将 $x$ 轴与力的方向对齐。

```python
ux = ux.subs(Py, 0); uy = uy.subs(Py, 0); uz = uz.subs(Py, 0)
display(Math(f" \\text{{$u_x (P_y=0)$ }}= {latex(ux)}"))
```

$$u_x(P_y=0) = \frac{(\nu + 1) \left(\frac{P_x(R(2-2\nu)+z)}{R(R+z)} + \frac{P_x x^2(2R(R\nu+z)+z^2)}{R^3(R+z)^2} + P_z \left(-\frac{x(1-2\nu)}{R(R+z)} + \frac{xz}{R^3}\right)\right)}{2\pi E}$$

然后我们可以构建位移向量并分析其性质，包括其在原点的奇点和在无穷远处的行为。

```python
# 构建位移向量
u = Matrix([ux, uy, uz])

display(Math(f" \\text{{无穷远处的位移}}=\n                            {latex(u.limit(R, oo).T)}"))
display(Math(f" \\text{{原点处的位移}}=\n                            {latex(sp.simplify(u.subs({x:0, y:0}).limit(z, 0)).T)}"))
```

无穷远处的位移 = $[0 \quad 0 \quad 0]$

原点处的位移 = $\left[\frac{P_x(1-\nu^2)}{\pi ER} \quad 0 \quad \frac{P_z(1-\nu^2)}{\pi ER}\right]$

可以观察到，位移在无穷远处消失，并在原点处表现出 $1/r$ 的奇异性。在 $x = z$ 平面（$y = 0$）上，$y$ 方向的位移分量为零。

现在，让我们使用位移来计算应变，然后计算应力。

## 5.8.1 应变与应力

我们使用位移的对称梯度（`vector.sym_grad()`）和应变-应力函数（`solids.strain()`）来计算应变和应力张量，两者均从 `continuum_mechanics.solids` 导入。以下源代码演示了如何使用公式 (4.3) 从应变计算应力：

```python
def strain_stress(strain, parameters):  # 参数为元组
    '''来自 continuum_mechanics 的 strain_stress() 源代码。'''
    λ, G = parameters  # 拉梅常数
    strain_trace = strain.trace()
    stress = Matrix(3, 3, lambda i, j:
        λ*np.eye(3)[i,j]*strain_trace+2*G*strain[j,i])
    return stress
```

让我们用它来计算应力张量：

```python
# 计算应变和应力：
λ = E*v/((1 + v)*(1 - 2*v))
G = E/(2*(1 + v))
u = Matrix([ux, uy, uz]).subs(R, (x**2+y**2+z**2)**sp.S.Half)

strain = sym_grad(u)  # 使用 u 的对称梯度计算应变
stress = strain_stress(strain, [λ, G])
#stress  # 可以查看这个（非常冗长）
```

在前面的代码单元格中，我们使用了公式 (4.8) 来计算应变。

得到的应力表达式很长。因此，更实际的做法是在固定坐标下，针对特定参数集计算应力。

```python
simplify(stress.subs({x: 1, y: 1, z: 1, E: 1, v: sp.S(1)/4, Px: 0}))
```

$$\begin{bmatrix} \frac{P_z(-6.75-3.75\sqrt{3})}{\pi(90.0+54.0\sqrt{3})} & \frac{P_z(-27-13\sqrt{3})}{72\pi(5+3\sqrt{3})} & \frac{P_z(-2\sqrt{3}-3)}{18\pi(\sqrt{3}+2)} \\ \frac{P_z(-27-13\sqrt{3})}{72\pi(5+3\sqrt{3})} & \frac{P_z(-6.75-3.75\sqrt{3})}{\pi(90.0+54.0\sqrt{3})} & \frac{P_z(-2\sqrt{3}-3)}{18\pi(\sqrt{3}+2)} \\ \frac{P_z(-2\sqrt{3}-3)}{18\pi(\sqrt{3}+2)} & \frac{P_z(-2\sqrt{3}-3)}{18\pi(\sqrt{3}+2)} & \frac{P_z(-9.0-5.0\sqrt{3})}{\pi(90.0+54.0\sqrt{3})} \end{bmatrix}$$

如果我们检查 $x-z$ 平面中的解，可以设 $y = 0$ 并找到应力的表达式：

```python
sij = simplify(stress.subs({y:0, E:1, v:sp.S(1)/4, Px:0, Py:0, Pz:1}))
sij[:,0] # 打印第一列以查看
```

$$\begin{bmatrix} \frac{0.25x^6-2.25x^4z^2-1.25x^4z\sqrt{x^2+z^2}-2.25x^2z^4-2.5x^2z^3\sqrt{x^2+z^2}+0.25z^6+0.25z^5\sqrt{x^2+z^2}}{\pi\left(1.0x^8+5.0x^6z^2+2.0x^6z\sqrt{x^2+z^2}+9.0x^4z^4+6.0x^4z^3\sqrt{x^2+z^2}+7.0x^2z^6+6.0x^2z^5\sqrt{x^2+z^2}+2.0z^8+2.0z^7\sqrt{x^2+z^2}\right)} \\ 0 \\ \frac{3xz^2(-z-\sqrt{x^2+z^2})}{2\pi(x^6+3x^4z^2+x^4z\sqrt{x^2+z^2}+3x^2z^4+2x^2z^3\sqrt{x^2+z^2}+z^6+z^5\sqrt{x^2+z^2})} \end{bmatrix}$$

## 5.8.2 位移分布图

我们现在准备可视化位移和应力解的分布。第一步是为这些图形创建网格。网格允许我们在空间域上评估和可视化位移和应力场。

```python
x_mesh, z_mesh = np.mgrid[-1.:1.:400j, 0.001:1.1:200j]
print(f"绘图网格：{x_mesh.shape}")

ui = sp.simplify(u.subs({y:0, E:1, v:sp.S(1)/4, Px:0, Py:0, Pz:1}))
display(Math(f"\\text{{典型位移函数}}={latex(ui.T)}"))
```

绘图网格：(400, 200)

典型位移函数 = $$\begin{bmatrix} \frac{5x(-x^2-z^2+2z(z+\sqrt{x^2+z^2}))}{16\pi(x^2+z^2)^{\frac{3}{2}}(z+\sqrt{x^2+z^2})} & 0 & \frac{5(3x^2+5z^2)}{16\pi(x^2+z^2)^{\frac{3}{2}}} \end{bmatrix}$$

以下实用函数可用于绘制解：

```python
def field_plot(expr, x_mesh, z_mesh, c_norm=0.5, title=''):
    """绘制场，由 Guarín-Zapata, Nicolás 提供，采用 MIT 许可证。
    位于 https://github.com/nicoguaro/continuum_mechanics
    """
    # 将函数向量化
    var = [x, z]
    arr = [x_mesh, z_mesh]
    vals = OrderedDict(zip(var, arr)).values()
    expr_fun = lambdify(var, expr, "numpy")
    expr_mesh = expr_fun(*vals)

    # 确定极值
    vmin = np.min(expr_mesh)
    vmax = np.max(expr_mesh)
    print("域中的最小值：{:g}".format(vmin))
    print("域中的最大值：{:g}".format(vmax))
    vmax = max(np.abs(vmax), np.abs(vmin))
    #print(f"log10(vmax)={vmax},{float(vmax)}")
    vmax = float(vmax)

    fig = plt.figure(dpi=500)#; plt.ioff()
    fig = plt.gcf()
    levels = np.logspace(-1, np.log10(vmax), 20)
    levels = np.hstack((-levels[-1::-1], [0], levels))
    cbar_ticks = ["{:.2g}".format(level) for level in levels]
    cont = plt.contourf(x_mesh, z_mesh, expr_mesh, levels=levels,
            cmap="seismic", norm=colors.SymLogNorm(c_norm)) #,base=10))
    cbar = fig.colorbar(cont, ticks=levels[::4])
    cbar.ax.set_yticklabels(cbar_ticks[::4], fontsize=5)
    plt.axis("image")
    plt.gca().invert_yaxis()
    plt.xticks(fontsize=5)
    plt.yticks(fontsize=5)
    plt.xlabel(r"$x$")
    plt.ylabel(r"$z$")
    plt.title(title)
    #print("图形 DPI:", fig.get_dpi())
    return cont
```

```python
from collections import OrderedDict
from matplotlib import colors
plt.ioff()
#plt.ion()                       # 取消注释以显示图形
field_plot(ui.norm(), x_mesh, z_mesh, c_norm=0.5, title=r"u$_{norm}$")
plt.savefig('imagesSM/DispNorm.png', dpi=500)  # 保存到文件
#plt.show()                      # 取消注释以显示图形
```

域中的最小值：0.277018
域中的最大值：120.716

### 位移范数分布

固体中的位移向量代表点的移动，其范数是一个标量函数，用于衡量这种移动的大小。在顶表面受单位垂直点力作用的半空间中，位移范数的分布如图 5.11 所示。该图清楚地展示了点载荷位置处的奇异性，该处位移大小最大。正如预期的那样，当我们远离点力时，位移大小迅速衰减。

```python
# 在 $x-z$ 平面上绘制位移分量 ux：
plt.figure()
plt.ioff()
#plt.ion()                     # 取消注释以显示图形
field_plot(ui[0], x_mesh, z_mesh, c_norm = 0.1, title=r"$u_x$")
plt.savefig('imagesSM/Disp_ux.png', dpi=500)  # 保存到文件
#plt.show();                   # 取消注释以显示图形
```

域中的最小值：-8.05779
域中的最大值：8.05779

![](img/1efa499e54f125ba967a3ee5769e0525_301_0.png)

图 5.11. 在顶表面受单位垂直点力作用的半空间中，位移范数的分布。

## 位移分量 $u_x$ 的分布

在半空间顶面施加单位垂直点力时，位移分量 $u_x$ 的分布如图 5.12 所示。该图清晰地展示了载荷作用点处的奇异性，随着与点力距离的增加，位移分量迅速衰减。

读者可以通过取消注释以下代码行，在 $x-z$ 平面上绘制位移分量 $u_z$。

```python
# Plot the displacement component uz over the $x-z$ plane:
#plt.figure()
#field_plot(ui[2], x_mesh, z_mesh, c_norm = 0.5, title=r"u$_z$")
#plt.show()
```

## 5.8.3 应力分布图

现在，让我们绘制 $x-z$ 平面内的应力分布。由于应力构成一个张量并存储在矩阵中，我们需要通过引用各自的行和列索引来访问各个应力分量。代码片段如下：

```python
# Plot norm stress σxx (or σ11) on $y=0$ plane:
plt.figure()
plt.ioff()
#plt.ion()                          # uncomment this to display the plots
row, col = 0, 0
field_plot(sij[row, col], x_mesh, z_mesh, c_norm=0.1,
           title=r"$\sigma_{%i%i}$"%(row+1, col+1))
plt.savefig('imagesSM/Stress_xx.png', dpi=500)  # save to file
#plt.show();                         # uncomment this to display the plot
```

域内最小值：-12989.6
域内最大值：227.629

在半空间顶面施加单位垂直点力时，应力分量 $\sigma_{xx}$ 的分布如图 5.13 所示。点载荷处的奇异性清晰可见。随着与点力距离的增加，应力迅速衰减。

```python
# Plot norm stress σyy (or σ22) on $y=0$ plane:
plt.figure()
plt.ioff()
#plt.ion()                     # uncomment this to display the plots
row, col = 1, 1
field_plot(sij[row, col], x_mesh, z_mesh, c_norm=0.1,
           title=r"$\sigma_{%i%i}$"%(row+1, col+1))
plt.savefig('imagesSM/Stress_yy.png', dpi=500)  # save to file
#plt.show();                   # uncomment this to display the plot
```

域内最小值：-3923.73
域内最大值：678.422

在半空间顶面施加单位垂直点力时，应力分量 $\sigma_{yy}$ 的分布如图 5.14 所示。应力在载荷作用点处具有奇异性，并随着与该点距离的增加而迅速衰减。

```python
# Shear stresses σxy (or σ12) and σyz (or σ33) is zero on $y=0$ plane:
row, col = 1, 0
print('\u03C3_%i%i='%(row+1, col+1),sij[1,0])
row, col = 2, 1
print('\u03C3_%i%i='%(row+1, col+1),sij[1,0])
```

σ_21= 0
σ_32= 0

**图 5.15.** 在半空间顶面施加单位垂直点力时，$x-z$ 平面内应力分量 $\sigma_{xz}$ 的分布。

```python
# Plot shear stress σxz (or σ13) on $y=0$ plane:
plt.figure()
plt.ioff()
#plt.ion()                     # uncomment this to display the plots
row, col = 0, 2
field_plot(sij[row, col], x_mesh, z_mesh, c_norm=0.1,
           title=r"$\sigma_{%i%i}$"%(row+1, col+1))
plt.savefig('imagesSM/Stress_xz.png', dpi=500)  # save to file
#plt.show();                   # uncomment this to display the plot
```

域内最小值：-8364.43
域内最大值：8364.43

在半空间顶面施加单位垂直点力时，应力分量 $\sigma_{xz}$ 的分布如图 5.15 所示。它在载荷作用点处具有奇异性，并随着与该点距离的增加而迅速衰减。最大值出现在 $45^\circ$ 线附近。

我们还可以绘制给定应力张量 $\sigma$ 的三个应力不变量。这些不变量的详细定义如下 [1]：

$I_1 = \sigma_{11} + \sigma_{22} + \sigma_{33}$

$I_2 = \sigma_{11}\sigma_{22} + \sigma_{11}\sigma_{33} + \sigma_{22}\sigma_{33} - \sigma_{12}^2 - \sigma_{13}^2 - \sigma_{23}^2$
$= \begin{vmatrix} \sigma_{11} & \sigma_{12} \\ \sigma_{12} & \sigma_{22} \end{vmatrix} + \begin{vmatrix} \sigma_{11} & \sigma_{13} \\ \sigma_{13} & \sigma_{33} \end{vmatrix} + \begin{vmatrix} \sigma_{22} & \sigma_{23} \\ \sigma_{23} & \sigma_{33} \end{vmatrix}$
$= \frac{1}{2} \left[ (\text{tr}(\boldsymbol{\sigma}))^2 - \text{tr}(\boldsymbol{\sigma}^2) \right]$

$I_3 = \begin{vmatrix} \sigma_{11} & \sigma_{12} & \sigma_{13} \\ \sigma_{12} & \sigma_{22} & \sigma_{23} \\ \sigma_{12} & \sigma_{23} & \sigma_{33} \end{vmatrix}$

计算和绘制不变量的代码片段如下。这里，我们只绘制 $I_3$。读者可以通过取消注释相应的代码行来绘制任何其他不变量。首先，让我们使用应力分量计算这些不变量：

```python
# Plot three invariants on $y=0$ plane:
I1 = sp.S(1)/3 * sij.trace()

I2 = sij[0,0]*sij[1,1] + sij[0,0]*sij[2,2] + sij[1,1]*sij[2,2] \
    -sij[0,1]**2 - sij[0,2]**2 - sij[1,2]**2
I2_ = sp.S(1)/2 * (sij.trace()**2 - (sij**2).trace())
print(f" I2 = I2_? {abs((I2-I2_).subs({x:1, y:1, z:1}).evalf())<1e-12}")

I3 = sij.det()
```

I2 = I2_? True

```python
# Plot the first invariant, I3, on $y=0$ plane:
plt.figure()
plt.ioff()
#plt.ion()                          # uncomment this to display the plots

#field_plot(I1, x_mesh, z_mesh, c_norm=0.1, title=r"$I_1$")
#plt.savefig('imagesSM/Stress_I1.png', dpi=500)  # save to file

#field_plot(I2, x_mesh, z_mesh, c_norm=0.1, title=r"$I_2$")
#plt.savefig('imagesSM/Stress_I2.png', dpi=500)  # save to file

field_plot(I3, x_mesh, z_mesh, c_norm=0.1, title=r"$I_3$")
plt.savefig('imagesSM/Stress_I3.png', dpi=500)  # save to file
#plt.show();                         # uncomment this to display the plot
```

域内最小值：-4.54869e+09
域内最大值：1.04419e+11

**图 5.16.** 在半空间顶面施加单位垂直点力时，$x$-$z$ 平面内应力不变量 $I_3$ 的分布。

在半空间顶面施加单位垂直点力时，应力不变量 $I_3$ 的分布如图 5.16 所示。应力不变量在载荷作用点处也具有奇异性。

最后，我们将计算并绘制 von Mises 应力，其定义为

$$\sigma_{vm} = \sqrt{\frac{1}{2}\left[(\sigma_{11} - \sigma_{22})^2 + (\sigma_{22} - \sigma_{33})^2 + (\sigma_{33} - \sigma_{11})^2 + 6(\sigma_{12}^2 - \sigma_{13}^2 - \sigma_{23}^2)\right]}$$

计算和绘制它的代码片段如下：

```python
# Compute and plot the von Mises stress:

Mises = sqrt(((sij[0,0]-sij[1,1])**2 + (sij[1,1]-sij[2,2])**2 +
              (sij[2,2]-sij[0,0])**2 +
              6*(sij[0,1]**2 + sij[1,2]**2 + sij[0,2]**2))/2)
plt.figure()
plt.ioff()
#plt.ion()                     # uncomment this to display the plots
field_plot(Mises, x_mesh, z_mesh, c_norm=0.1, title=r"$von Mises$")
plt.savefig('imagesSM/Stress_Mises.png', dpi=500)
#plt.show();                   # uncomment this to display the plot
```

域内最小值：0.0496518
域内最大值：17255.1

**图 5.17.** 在半空间顶面施加单位垂直点力时，$x-z$ 平面内 von Mises 应力的分布。

在半空间顶面施加单位垂直点力时，von Mises 应力的分布如图 5.17 所示。应力在载荷作用点处也具有奇异性，材料将首先在此处发生屈服。

## 5.9 半空间表面的线载荷

### 5.9.1 问题设置

当求得点载荷的解（应力或位移）后，可以利用叠加原理轻松获得任何类型分布载荷的解。点载荷解也称为格林函数，它提供了一个基本解；其他类型载荷的解可以通过积分求得。如果载荷函数与格林函数的乘积是可积的，我们就可以解析地求得解。否则，可以通过数值积分求得。

考虑一个例子：一个垂直线载荷 $q$ 沿 $x$ 轴均匀分布在半空间表面上，长度为 $[-l/2, l/2]$，中心位于 $x=0$，如图 5.18 所示。

## 5.9.2 线荷载的积分公式

位于半空间内 $x$ 处的点 A 的位移，可以利用点力的解来计算。设 $u$ 为单位点力 $P_z = 1$ 在 $x$ 处引起的无穷小位移。那么，$du$ 就是由微小力 $dP = q \, dx$ 引起的微分位移。$x$ 处的总位移 $u$ 则通过积分计算得到。

由于 $q$ 是均匀分布的，它关于 $z$ 轴对称。位移分量的场应该是对称的 $u_z$ 或反对称的 $u_x$。首先考虑对称位移 $u_z$；由分布线荷载引起的位移应为

$$d_z(x) = q \int_{-l/2}^{l/2} u_z(x - x') \, dx' \qquad (5.58)$$

其中 $x'$ 是积分参数。这是一个典型的卷积积分。引入新参数 $\xi = x - x'$，则有 $d\xi = -dx'$。上述方程变为

$$d_z(x) = -q \int_{x+l/2}^{x-l/2} u_z(\xi) \, d\xi \qquad (5.59)$$

假设 $u_z$ 的原函数记为 $U_z$，则上述积分可求得为 [10]

$$d_z(x) = q \left( U_z(x + l/2) - U_z(x - l/2) \right) \qquad (5.60)$$

接下来，考虑反对称位移 $u_x$。A 点左侧的分布荷载 $q$ 对正的 $q$ 产生正的 $u_x$，而右侧的分布荷载产生负的 $u_x$。因此，积分应分为两部分：

$$d_x(x) = -q \int_{-l/2}^{x} u_x(x - x')dx' + q \int_{x}^{l/2} u_x(x - x')dx' \quad (5.61)$$

或

$$d_x(x) = q \int_{x+l/2}^{0} u_x(\xi)d\xi + q \int_{0}^{x-l/2} u_x(\xi)d\xi \quad (5.62)$$

假设 $u_x$ 的原函数记为 $U_x$，则上述积分可求得为

$$d_x(x) = -q[U_x(x + l/2) + U_x(x - l/2)] \quad (5.63)$$

因此，我们只需要找到所讨论位移分量的原函数，这可以使用 Sympy 方便地完成。

我们现在可以编写以下 Python 代码来执行此计算并生成绘图：

```python
# Use the displacement vector u obtained earlier, and set parameters as:
ui = sp.simplify(u.subs({y:0, E:1, v:sp.S(1)/4, Px:0, Py:0, Pz:1}))
display(Math(f"\text{{ Fundamental solution for u}}={latex(ui.T)}"))
```

$u$ 的基本解为 $u = \left[\frac{5x(-x^2-z^2+2z(z+\sqrt{x^2+z^2}))}{16\pi(x^2+z^2)^{\frac{3}{2}}(z+\sqrt{x^2+z^2})} \quad 0 \quad \frac{5(3x^2+5z^2)}{16\pi(x^2+z^2)^{\frac{3}{2}}}\right]$

```python
# Integrate ui(x) to obtain the antiderivatives Ui(x):
Ui = integrate(ui,(x))

l = symbols('l')                    # coverage length of the line load
l_h = 1                              # half-Length of the line-load
dx_asym = (-Ui[0].subs(x,x+l/2) + Ui[0].subs(x,x-l/2)).subs(l,l_h)
dz_sym  = ( Ui[2].subs(x,x+l/2) - Ui[2].subs(x,x-l/2)).subs(l,l_h)
display(Math(f"\text{{Displacement by a line load $d_{{x}}$}}:"))
display(Math(f"\scriptsize {latex(dx_asym.simplify())}"))
```

线荷载引起的位移 $d_x$：

$$\frac{5z}{4\pi\sqrt{4z^2+(2x+1)^2}} - \frac{5z}{4\pi\sqrt{4z^2+(2x-1)^2}} - \frac{5\log\left(z+\frac{\sqrt{4z^2+(2x-1)^2}}{2}\right)}{16\pi} + \frac{5\log\left(z+\frac{\sqrt{4z^2+(2x+1)^2}}{2}\right)}{16\pi}$$

**图 5.19.** 半空间顶面在 $x \in [-l/2, l/2]$ 上受单位垂直线力作用时，$x$-$z$ 平面内位移 $u_x$ 的分布。

```python
# Plot the results, for Pz, ux is antisymmetric: uz is symmetric:
plt.figure()
plt.ioff()
# plt.ion() # uncomment this to display the plots
# field_plot(dz_sym, x_mesh, z_mesh, c_norm=0.1, title=r"$d_z$")
field_plot(dx_asym, x_mesh, z_mesh, c_norm=0.5, title=r"$d_x$")
plt.savefig('imagesSM/LineLoad_ux.png', dpi=500)
# plt.show(); # uncomment this to display the plot
```

半空间顶面受单位垂直线力作用时，位移 $u_x$ 的分布如图 5.19 所示。

## 5.10 复习题

1.  假设一个线性分布的体力，定义见式 (5.19)。使用位移法，求解第 5.1 节研究的同一半空间问题的位移和应力解。
2.  考虑一个具有椭圆截面的三维梁。使用式 (5.23) 给出的位移边界条件，推导位移一般形式的公式。
3.  考虑一个在 $y$ 方向受剪力作用的三维半空间。使用式 (5.52) 写出位移和应力的解。
4.  考虑一个在 $y$ 方向受剪力作用的三维半空间。按照第 5.7 节概述的类似步骤，使用式 (5.53) 和 (5.54) 推导位移和应力的解。

## 5.11 结语

本章讨论了两种在笛卡尔坐标系下求解三维固体力学问题的位移法。基本的求解策略是将位移作为主要未知函数，假设它们是基函数的线性组合。然后使用各种类型的边界条件——位移边界条件、应力边界条件和力边界条件——来确定未知常数。我们位移法中的操作涉及微分、定积分和代数运算。理论上，这种方法对于本质上具有挑战性的三维问题总是可行、直接且强大的。条件是能够找到一组合适的基函数。

据作者所知，第一种方法是本章首次提出的。它使用由调和基函数无穷级数增强的多项式基函数，并应用于具有有限尺寸的三维梁。提供了一组 Python 代码片段来解决这类问题。通过适当处理调和无穷级数项，求解过程可以自动化。

第二种方法是经典的，可以在多种文献中找到。它使用位移势函数以及位移函数，应用于具有无限域的三维半空间问题。由于这些函数涉及有理函数，推导过程变得更加复杂，通常需要手动操作进行简化。也提供了一组 Python 代码片段来解决这类问题。

请注意，施加各种类型边界条件的顺序可能因推导过程中的便利性而异。此外，可以使用应力或位移的微分平衡方程。关键是确保所有这些条件都得到满足。

## 参考文献

- [1] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu and S.S. Quek, *The Finite Element Method: A Practical Course*, Butterworth-Heinemann, New York, 2013.
- [4] G.R. Liu and T.T. Nguyen, *Smoothed Finite Element Methods*, Taylor & Francis Group, New York, 2010.
- [5] G.R. Liu, *Mesh Free Methods: Moving Beyond the Finite Element Method*, Taylor & Francis Group, New York, 2010.
- [6] Z.L. Xu, *Elasticity*, Vols. 1 & 2, People's Publisher, China, 1979.
- [7] G.R. Liu, *Vector Calculus: Formulation, Applications, and Python Codes*, World Scientific, New Jersey, 2025.
- [8] N. Guarín-Zapata, *Continuum Mechanics: Continuum Mechanics Calculations in Python*, 2020. Online https://github.com/nicoguaro/continuum_mechanics.
- [9] L.D. Landau, E.N. Lifsic, E.M. Lifshitz et al., *Theory of Elasticity: Volume 7*, Elsevier, London, 1986.
- [10] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.

## 第六章

## 层状固体

让我们导入本章后续所需的外部模块或依赖项。

```
# 将光标置于此单元格，然后按 Ctrl+Enter 导入依赖项。
import sys                                    # 用于访问计算机系统
sys.path.append('../grbin/')   # 更改为您系统中的目录

from commonImports import *       # 从 '../grbin/' 导入依赖项
import grcodes as gr                        # 导入作者的模块
importlib.reload(gr)                        # 当 grcodes 被修改时，重新加载它

init_printing(use_unicode=True)      # 用于类似 Latex 的高质量打印

np.set_printoptions(precision=4,suppress=True,   # 打印输出中的数字位数
                    formatter={'float_kind': lambda x: f"{x:10.3e}"})
```

层状半空间是一种理想化的固体域，常用于自然界和工程中的许多实际问题，例如地球表面附近的结构或涂有薄膜的固体。本章研究两个可以简化为一维问题的典型问题，这些问题随后可以使用位移法求解，以获得精确的解析解。

## 6.1 半空间上的有限层

考虑一层厚度为 $d$ 的固体材料，它完美地粘合在一个三维（3D）半空间的顶部。该层在其整个顶表面受到分布力 $q$ 的作用，同时在层内受到垂直体力 $b_1$

![](img/1efa499e54f125ba967a3ee5769e0525_316_0.png)

在半空间内受到体力 $b_2$，如图 6.1 所示。顶层的材料常数表示为 $E_1$ 和 $\nu_1$，可用于计算 $G_1$ 和 $\lambda_1$。半空间的材料常数为 $E_2$ 和 $\nu_2$，可用于计算 $G_2$ 和 $\lambda_2$。我们的目标是确定层状半空间中的应力和位移分布。

### 6.1.1 *分析问题*

由于压力均匀分布在三维层状半空间的整个表面上，并且重力在任何平行于 $x-y$ 平面的平面内都是不变的，因此任何垂直平面都是对称的。因此，位移 $u$ 和 $v$ 在整个域内将为零：

$$u(x, y, z) = 0; \quad v(x, y, z) = 0 \qquad (6.1)$$

唯一的非零位移是 $w$，它在任何 $x-y$ 平面内都不变化。因此，$w$ 仅是 $z$ 的函数。平衡方程的前两个方程（方程 4.16）自动满足，第三个方程变为

$$\frac{\partial^2 w}{\partial z^2} = -\frac{b_z(z)}{2G + \lambda} \qquad (6.2)$$

显然，这个三维半空间问题实际上是一个一维问题，类似于第 5.1 节讨论的一维应变问题。关键区别在于我们现在有两个 $z$ 子域：一个用于顶层，一个用于半空间。方程 (6.1) 和 (6.2) 适用于这两个子域。

为了简化公式，我们使用两个独立的 $z$ 坐标。对于层，我们引入 $z_1$，其原点位于层的顶表面。对于半空间，我们引入 $z_2$，其原点位于半空间的顶表面。该问题的解由第 5.1 节的解给出，表示如下。

### 6.1.2 位移和应力的解

我们现在重写层中的完整最终解集。位移解为

$$w = \frac{1}{2G + \lambda} \left[ q(d - z_1) + \frac{b_1}{2}(d - z_1)^2 \right], \quad 0 \le z_1 \le d \text{ 在顶层中}$$

$$w = \frac{1}{2G + \lambda} \left[ -q(z_2) + \frac{b_2}{2}(z_2)^2 \right], \quad 0 \le z_2 \le \infty \text{ 在半空间中}$$

这里，位移的参考点设置在 $z_1 = d$ 或 $z_2 = 0$。

应力解如下。在顶层 $0 \le z_1 \le d$ 中：

$$\sigma_{xx} = \sigma_{yy} = -\frac{\nu_1}{1 - \nu_1}(b_1 z_1 + q)$$

$$\sigma_{zz} = -(b_1 z_1 + q)$$

$$\sigma_{yz} = 0; \quad \sigma_{xz} = 0; \quad \sigma_{xy} = 0$$

在半空间 $0 \le z_2 \le \infty$ 中：

$$\sigma_{xx} = \sigma_{yy} = -\frac{\nu_2}{1 - \nu_2}(b_2 z_2 + q + q_L)$$

$$\sigma_{zz} = -(b_2 z_2 + q + q_L)$$

$$\sigma_{yz} = 0; \quad \sigma_{xz} = 0; \quad \sigma_{xy} = 0$$

其中 $q_L = b_1 d$，这是顶层对半空间顶表面的附加压力。

可以看出，层状半空间中的所有这些应力都是 $z$ 的线性函数，因此应变也将是 $z$ 的线性函数。因此，相容方程自动满足。对于正的 $b_1$、$b_2$ 和 $q$，固体被压缩。此外，如果 $b_1 = b_2 = 0$，应力和应变都是常数。

## 6.2 基础上的细长梁

### 6.2.1 问题的设置

考虑一个二维（2D）弹性基础上的无限长细长梁，如参考文献 [2] 中所研究。它受到一个垂直力 $P$ 的作用，如图 6.2 所示。让笛卡尔坐标的原点 0 位于梁横截面的形心处。垂直载荷 $P$ 施加在 $x = 0$ 处。梁的底表面与基础的表面完美连接。在这些设置下，梁将发生变形，导致基础中产生位移场，并且梁和基础之间将产生分布力。我们旨在找到该问题的解，包括以下内容：

- 1. 梁的挠度、转角。
- 2. 梁横截面上的弯矩、剪力和应力。
- 3. 梁和基础之间的界面分布力。

我们假设小变形，所有涉及的材料都是线弹性的。梁很细，因此欧拉-伯努利梁理论成立。此外，所有位移都很小。参考文献 [1] 第 8 章中为梁开发的公式适用。

我们还假设所有变量都与 $z$（深度方向）无关。显然，解取决于梁和基础的刚度。

![](img/1efa499e54f125ba967a3ee5769e0525_318_0.png)

![](img/1efa499e54f125ba967a3ee5769e0525_319_0.png)

图 6.3. 从基础上的梁取出的自由体图。

### 6.2.2 分析此问题的策略

我们使用通常的方法，从梁中取出一个长度为 $dx$ 的无穷小自由体，如图 6.2 所示。包含所有这些力的自由体图如图 6.3 所示，其中定义了所有与力相关的变量。

假设梁受到分布体力 $b_y(x)$ 的作用，它是 $x$ 的函数。基于欧拉-伯努利梁理论，梁挠度的**斜率**与梁横截面绕 $z$ 轴的转角相同，即

$$\theta = \frac{\partial v}{\partial x} \qquad (6.6)$$

其中 $v$ 表示梁的挠度，$\theta$ 是梁横截面的转角。使用应变-位移关系和胡克定律，梁横截面上的弯矩 $M_z$（绕 $z$ 轴）可以使用挠度的二阶导数计算：

$$M_z = EI_z \frac{d^2 v}{dx^2} \qquad (6.7)$$

其中 $E$ 是梁材料的杨氏模量，$I_z$ 是梁横截面绕 $z$ 轴的**面积二次矩**。使用平衡条件，剪力可以使用以下公式计算：

$$V = -EI_z \frac{d^3 v}{dx^3} \qquad (6.8)$$

梁的挠度由以下微分方程控制：

$$b_y = EI_z \frac{d^4v}{dx^4} \quad (6.9)$$

上述方程的详细推导可以在参考文献 [1] 的第 8 章中找到。在接下来的研究中，我们直接使用这些方程。需要注意的是，所有这些重要变量（转角、弯矩、剪力和体力）都取决于梁的挠度。换句话说，如果找到挠度 $v(x)$，我们就找到了一切。这是位移法的一个典型特征。

然而，在我们的问题中，梁上的分布体力 $b_y$ 是未知的。它是梁和基础之间的界面力，而界面力又取决于梁的挠度。

假设界面力和梁的挠度是线性相关的，我们有

$$b_y = -kv \quad (6.10)$$

其中 $k$ 是基础每单位深度的弹性弹簧常数，它是正的。不同基础类型（如砂土和粘土）的此类常数列表在参考文献 [2] 的表 10.1 中给出。数据来源于另一资源，一本关于基础分析和设计的完整书籍 [3]。

使用这个弹簧常数 $k$ 来模拟梁下方固体的影响，基础可以是任何类型，包括半空间、具有有限深度的块状固体或另一根刚性梁，只要 $k$ 可用。

方程 (6.10) 中的负号出现是因为正的挠度 $v$（在 $y$ 方向）导致基础在负 $y$ 方向上拉梁。

### 6.2.3 弹性基础上梁的控制方程

使用方程 (6.10) 和 (6.9)，得到弹性基础上梁的控制方程为

$$EI_z \frac{d^4v}{dx^4} = -kv \quad (6.11)$$

请注意，未知的梁挠度出现在方程的两边。该方程可以简化为

$$\frac{d^4v}{dx^4} = -4\beta^4 v \qquad (6.12)$$

其中 $\beta$ 是一个常数，由下式给出

$$\beta = \sqrt[4]{\frac{k}{4EI_z}} \qquad (6.13)$$

它是地基刚度与梁刚度的比值，显然为正。其单位为 [1/L]。当 $\beta$ 和 $k$ 已知时，弯曲刚度（单位长度）$EI_z$ 为

$$EI_z = \frac{k}{4\beta^4} \qquad (6.14)$$

方程 (6.11) 是一个四阶微分方程 (DE)。它非常特殊：挠度函数的四阶导数与函数本身成正比。这意味着挠度必须是某种双调和函数。让我们使用 SymPy 来求解。

## 6.2.4 梁挠度的通解

我们编写以下代码来求解在弹性半空间地基上、弹簧常数为 $k$ 并承受集中力 $P$ 的梁的挠度。

我们首先在 SymPy 中定义符号变量和微分方程 (6.12)。

```python
β, k = sp.symbols('β, k', positive=True)
c0, c1 = symbols('c0, c1')  # integration constant
x, P = symbols('x, P')
v = sp.Function('v')(x)  # deflection function
deq = sp.diff(v,(x,4)) + 4*β**4*v  # define the differential equation
display(Math(f"\text{{ Governing equation for the beam: }}\n{latex(deq)}=0"))
```

梁的控制方程：$4\beta^4 v(x) + \frac{d^4}{dx^4} v(x) = 0$

```python
# Solve the Governing DE for deflection v(x)
sp.dsolve(deq,v)
```

$$v(x) = (C_1 \sin(x\beta) + C_2 \cos(x\beta)) e^{-x\beta} + (C_3 \sin(x\beta) + C_4 \cos(x\beta)) e^{x\beta}$$

我们得到了梁挠度的通解。它确实是一个双调和函数，并包含四个积分常数。我们将解重写为以下更易读的形式：

$$v(x) = e^{-x\beta}(c_0 \sin \beta x + c_1 \cos \beta x) + e^{x\beta}(c_2 \sin \beta x + c_3 \cos \beta x) \quad (6.15)$$

我们还将 SymPy 生成的四个自由变量 $C_i$ 替换为之前定义的未知常数 $c_i$，以便于后续管理。

## 6.2.5 承受集中力的无限长梁

我们考虑一根承受集中力的无限长梁。我们将坐标原点选在梁的中性轴上，且正好位于集中力正下方，如图 6.2 所示。在这种情况下，问题关于 $y$ 轴对称，因此我们只需考虑一半。此外，当 $x \to \infty$ 时，挠度应趋于零。因此，对于 $x \ge 0$ 的右半部分梁，我们只能取含有 $e^{-x\beta}$ 的项，因为 $\beta$ 是一个正常数。通解写为

$$v(x) = e^{-x\beta}(c_0 \sin \beta x + c_1 \cos \beta x) \quad (6.16)$$

为了确定通解 (6.16) 中的这两个常数，我们遵循以下步骤。

### 6.2.5.1 确定未知常数

挠度 $v$ 的斜率，即梁截面的转角，可以通过对挠度求一次导数得到（参见参考文献 [1] 的第 8 章）。

```python
# Re-define the deflection function:
v  = sp.exp(-beta*x)*(c0*sp.sin(beta*x) + c1*sp.cos(beta*x))

dvdx = diff(v, x)                     # the slope of the deflection
display(Math(f"\text{{ Slope: }}\frac{{dv}}{{dx}}= {latex(dvdx)}"))
```

斜率：$$\frac{dv}{dx} = -\beta (c_0 \sin (x\beta) + c_1 \cos (x\beta)) e^{-x\beta} + (c_0\beta \cos (x\beta) - c_1\beta \sin (x\beta)) e^{-x\beta}$$

由于对称性，挠度 $v$ 的斜率在 $x = 0$ 处必须为零。因此我们有以下条件：

```python
dvdx_0 = dvdx.subs({x:0})
display(Math(f" \text{{ Zero slope condition at $x=0$: }}}\n{latex(dvdx_0)}=0"))
```

$x = 0$ 处的零斜率条件：$c_0\beta - c_1\beta = 0$

这个在 $x = 0$ 处的零斜率条件给出 $c_0 = c_1$。因此，方程 (6.16) 变为

$$v(x) = c_0 e^{-x\beta} (\sin \beta x + \cos \beta x) \qquad (6.17)$$

我们现在只有一个常数 $c_0$ 需要确定。

接下来，利用平衡条件，梁上分布力（来自地基）的积分应与施加在梁上的外力 $P$ 平衡。这给出

$$2 \int_0^\infty k v dx = P \qquad (6.18)$$

由此可得

$$c_0 = \frac{P\beta}{2k} \qquad (6.19)$$

这可以通过使用以下代码片段进行积分来确认：

```python
v  = c0*sp.exp(-β*x)*(sp.sin (β*x) + sp.cos(β*x))
k, β = sp.symbols('k, β', positive=True)
P_ = 2*integrate(k*v,(x,0,oo))
display(Math(f" \text{{ Equilibrium condition for the beam: }}}\n{latex(P_)}=P"))
```

梁的平衡条件：$\frac{2c_0k}{\beta} = P$

### 6.2.5.2 集中力的最终解

利用方程 (6.17) 和 (6.19)，我们得到问题挠度的最终解：

```python
v = (P*β)/(2*k)*sp.exp(-β*x)*(sp.sin (β*x) + sp.cos(β*x))
```

对于 $x \geq 0$，挠度的解变为

$$v(x) = \underbrace{\frac{P\beta}{2k}}_{\text{振幅}} \underbrace{e^{-\beta x}}_{\text{衰减}} \underbrace{(\sin \beta x + \cos \beta x)}_{\text{正弦}} \qquad (6.20)$$

**挠度**有一个重要特征：它是**正弦**的，被一个快速指数**衰减**函数调制，并具有一个**振幅**。这是许多工程问题中典型的、表现良好的函数。它具有许多可预测的特性。挠度及其所有相关导数（转角、弯矩、剪力和界面力）都将呈指数衰减。

利用挠度关于 $y$ 的对称性，整个一维域上的挠度解可以写成如下形式：

$$v(x) = \begin{cases} \frac{P\beta}{2k}e^{-x\beta}(\sin \beta x + \cos \beta x) & \text{当 } x \geq 0 \\ \frac{P\beta}{2k}e^{x\beta}(-\sin \beta x + \cos \beta x) & \text{当 } x < 0 \end{cases} \qquad (6.21)$$

从上述方程中，我们发现梁挠度具有以下附加特性：

1.  它在 $\pm \frac{3\pi}{4}$ 处有最小的根，此时 $v = 0$。我们将其记为

$$L_0 = \frac{3\pi}{4\beta}, \quad \text{其中 } v(L_0) = 0 \qquad (6.22)$$

2.  在 $x = 0$ 处（施加 $P$ 的位置），峰值挠度为 $\frac{P\beta}{2k}$。我们将其记为

$$v_{\max 0} = \frac{P\beta}{2k} \qquad (6.23)$$

3.  挠度以 $e^{-x\beta}$ 的速率指数衰减。在 $x = \pm \frac{3\pi}{2\beta}$ 处，挠度的振幅小于 $v_{\max 0}$ 的 0.9%：

```python
ratio = (v.subs(x,3*sp.pi/2/beta)/v.subs(x,0)).evalf()
display(Math(f"\text{{ The ratio of deflection}}={latex(ratio)}"))
```

挠度比 $= -0.00898329102112943$

因此，如果以 0.9% 的挠度误差作为判据，那么全长大于 $3\pi/\beta$ 的梁可以被视为无限长梁。我们将此临界长度记为

$$L_c = \frac{3\pi}{2\beta} \quad (6.24)$$

> 长度大于 $2L_c$ 的梁可以被视为无限长梁。挠度振幅的误差小于 0.9%。

4.  在 $x = \pm \frac{9\pi}{8\beta}$ 处，挠度的振幅约为 $v_{\text{max}0}$ 的 3.8%。

```python
ratio = (v.subs(x,9*sp.pi/8/\beta)/v.subs(x,0)).evalf()
display(Math(f"\text{{ The ratio of deflection}}={latex(ratio)}"))
```

挠度比 $= -0.0381247448354074$

请注意，由于集中力的不连续性，解只能以分段函数的形式给出。在编写这类分段函数时需要格外小心。

得到挠度后，可以使用挠度函数的不同阶导数来推导其他变量（参见参考文献 [1] 的第 8 章），使用以下代码片段可以轻松获得：

```python
\theta = diff(v, x).simplify()
display(Math(f"\text{{ Rotation of the cross-section of the beam:\n}}\theta=\frac{{dv}}{{dx}}= {latex(\theta)}"))
```

梁截面的转角：$\theta = \frac{dv}{dx} = -\frac{P\beta^2 e^{-x\beta} \sin(x\beta)}{k}$

我们得到了整个一维域上**转角**的公式：

$$\theta(x) = \frac{dv(x)}{dx} = \begin{cases} -\frac{P\beta^2}{k} e^{-\beta x} \sin \beta x & \text{当 } x \geq 0 \\ \frac{P\beta^2}{k} e^{\beta x} \sin \beta x & \text{当 } x < 0 \end{cases} \quad (6.25)$$

这里，我们利用了转角的反对称性。我们注意到以下几点：

1.  在 $x = 0$ 处，转角为零，此时挠度达到最大值，这符合预期。它在 $x = \pm \frac{n\pi}{\beta}$ 处周期性地为零。下一个零点出现在 $x = \pm \frac{\pi}{\beta}$，此时挠度达到第二个峰值。

2. 最大（或最小）转角为 $\theta_{\text{max}} = \pm \frac{P\beta^2}{\sqrt{2}e^{\frac{\pi}{4}}k}$，发生在 $x = \pm \frac{\pi}{4\beta}$ 处。
3. 在 $x = L_c$ 处，转角的幅值约为 $\theta_{\text{max}}$ 的 2.8%。

```python
theta_max = theta.subs(x, sp.pi/4/beta)
display(Math(f"\text{{ The maximum rotation of the beam cross-section\n}}={latex(theta_max)}"))

ratio = (theta.subs(x, 3*sp.pi/2/beta)/theta.subs(x, sp.pi/4/beta)).evalf()
display(Math(f"\text{{ The ratio of rotation}}={latex(ratio)}"))
```

梁横截面的最大转角 $= -\frac{\sqrt{2}P\beta^2}{2ke^{\frac{\pi}{4}}}$

转角比 $= -0.0278640701953884$

横截面上的**弯矩**由挠度的二阶导数给出，使用公式 (6.7)：

```python
EI = sp.symbols('EI', positive=True)
Mz = (EI*diff(v, (x, 2))).subs({EI: k/(4*beta**4)})
display(Math(f"\text{{ Moment on the cross-section of the beam:\n}} M_z =EI\frac{{d^2v}}{{dx^2}}= {latex(Mz)}"))
```

梁横截面上的弯矩：

$M_z = EI \frac{d^2v}{dx^2} = \frac{P(\sin(x\beta) - \cos(x\beta))e^{-x\beta}}{4\beta}$

我们得到

$M_z = EI_z \frac{d^2v}{dx^2} = \begin{cases} \frac{P}{4\beta}e^{-x\beta}(\sin \beta x - \cos \beta x) & \text{当 } x \geq 0 \\ \frac{P}{4\beta}e^{x\beta}(-\sin \beta x - \cos \beta x) & \text{当 } x < 0 \end{cases}$ (6.26)

此处，我们利用了弯矩的对称性。由上述方程，我们发现弯矩具有以下附加特征：

1. 弯矩在 $\pm \frac{\pi}{4}$ 处有最小根，此时 $M_z = 0$，而转角达到最大（或最小）。
2. 峰值弯矩在 $x = 0$ 处为 $\frac{P}{4\beta}$，此处施加了力 $P$。我们将其记为

$M_{\text{max}0} = \frac{P}{4\beta}$ (6.27)

3. 弯矩以 $e^{-x\beta}$ 的速率指数衰减。在 $L_c$ 处，弯矩的幅值小于 $M_{\text{max}0}$ 的 0.9%。

```python
ratio = (Mz.subs(x,3*sp.pi/2/beta)/Mz.subs(x,0)).evalf()
display(Math(f"\text{{ The ratio of moment}}={latex(ratio)}"))
```

弯矩比 = 0.00898329102112943

横截面上的**剪力**由挠度的三阶导数给出，使用公式 (6.8)：

```python
Vy = (-EI*diff(v, (x,3))).subs({EI:k/(4*beta**4)})
Vy = Vy.simplify()
Vy
```

$-\frac{Pe^{-x\beta}\cos(x\beta)}{2}$

我们得到：

$$V_y = -EI_z \frac{d^3v}{dx^3} = \begin{cases} -\frac{P}{2}e^{-\beta x}\cos\beta x & \text{当 } x \geq 0 \\ \frac{P}{2}e^{\beta x}\cos\beta x & \text{当 } x < 0 \end{cases} \quad (6.28)$$

此处，我们利用了剪力的反对称性。由上述方程，我们观察到剪力具有以下特征：

1. 剪力在 $x = \pm \frac{\pi}{2\beta}$ 处有最小根，此时弯矩达到最大或最小。
2. 峰值剪力在 $x = 0$ 处为 $V_{\text{max}} = \frac{P}{2}$，此处施加了集中力 $P$。由于集中力的作用，在 $x = 0$ 处发生大小为 $P$ 的不连续（跳跃）。
3. 剪力以 $e^{-x\beta}$ 的速率指数衰减。
4. 在 $x = \pm \frac{9\pi}{8\beta}$ 处，剪力的幅值约为 $V_{\text{max}}$ 的 2.7%。

```python
ratio = (Vy.subs(x,9*sp.pi/8/beta)/Vy.subs(x,0)).evalf()
display(Math(f"\text{{ The ratio of shear force}}={latex(ratio)}"))
```

剪力比 = $-0.0269582656041234$

梁上的**界面力**由挠度的四阶导数给出，使用公式 (6.9)：

```python
qy = (EI*diff(v, (x,4))).subs({EI:k/(4*beta**4)})
qy
```

$$\frac{P\beta(-\sin(x\beta)-\cos(x\beta))e^{-x\beta}}{2}$$

它等于 $-kv$，我们恢复了公式 (6.10)。这表明我们的解被验证为正确。请注意，一旦已知挠度，获得界面分布力就很简单：只需将公式 (6.21) 乘以地基刚度 $k$ 并反转符号即可。

公式 (6.21, 6.25-6.28) 是弹簧常数为 $k$ 的弹性地基梁的完整解集。我们现在总结如下：

1. 所有解都呈指数衰减。
2. 长度超过 $2L_c$ 的梁可以视为无限长梁，其解幅值误差小于 1%。
3. 这些解的幅值分别为 $\frac{P\beta}{2k}$、$\frac{P\beta^2}{k}$、$\frac{P}{4\beta}$ 和 $\frac{P}{2}$，分别对应挠度、转角、弯矩和剪力。
4. 有四个重要的参考点：

   $\frac{\pi}{4}$：零弯矩，最大转角

   $\frac{\pi}{2}$：零剪力，最大弯矩

   $\frac{3\pi}{4}$：零挠度

   $\pi$：零剪应力，第二大弯矩

   $\frac{3\pi}{2}$：$L_c\beta$，误差小于 1% 的无限长梁的半长度

   (6.29)
5. 由于此解是针对集中力的，因此它是一个**基本解**。其他分布力的解可以通过使用基本解进行积分获得。

## 6.2.5.3 基本解的绘图

我们现在使用以下代码来绘制所有这些解的分布：

```python
slns = [v, θ, Mz, Vy]       # 将所有解放入一个列表
s_Amp = [P*β/(2*k), P*β**2/k, P/(4*β), P/2]       # 幅值
```

为了绘制这些解的分布曲线，我们将所有涉及的变量设为 1。

```python
# 为绘图将所有系数设为单位值：
slns1 = [slns[i].subs({P:1,β:1,k:1}) for i in range(len(slns))]
print(f"  Solutions as function of x:")
slns1
```

作为 x 函数的解：

$$\left[\frac{(\sin(x) + \cos(x))e^{-x}}{2}, -e^{-x}\sin(x), \frac{(\sin(x) - \cos(x))e^{-x}}{4}, -\frac{e^{-x}\cos(x)}{2}\right]$$

在此设置下，解的幅值可以使用以下方式计算：

```python
s_Amp1 = [s_Amp[i].subs({P:1,β:1,k:1}) for i in range(len(s_Amp))]
display(Math(f"\text{{The amplitudes of the solution functions}}=\n{latex(s_Amp1)}"))
```

解函数的幅值 = $$\left[\frac{1}{2}, 1, \frac{1}{4}, \frac{1}{2}\right]$$

现在解只是 $x$ 的函数。例如，我们可以确定它们的一些最大值和最小值。

```python
gr.maxminS0(slns1[0], x, title="deflection")
gr.maxminS0(slns1[1], x, title="rotation")
```

挠度的驻点：[0, 3.14159265]
在 x=0 处，局部最大挠度=0.50000000
在 x=3.14159265 处，局部最小挠度=-0.02160696

在 x=[0, 0] 处，最大挠度=0.50000000

转角的驻点：[0.78539816]
在 x=0.78539816 处，局部最小转角=-0.32239694

在 x=[0] 处，最大转角=0

```python
gr.maxminS0(slns1[2], x, title="moment")
gr.maxminS0(slns1[3], x, title="shear force")
```

弯矩的驻点：[1.57079633, 4.71238898]
在 x=1.57079633 处，局部最大弯矩=0.05196989
在 x=4.71238898 处，局部最小弯矩=-0.00224582

在 x=[1.57079633] 处，最大弯矩=0.05196989

剪力的驻点：[-0.78539816]
在 x=-0.78539816 处，局部最小剪力=-0.77544160

在 x=[1] 处，最大剪力=-0.09938306

让我们绘制所有解的分布曲线。

```python
title = [["Deflection", "Rotation"], ["Moment", "Shear force"]]

for i in range(len(title)):
    gr.plot2curveS(slns1[2*i:2*(i+1)], xL=0., xR=5., title=title[i])

#fig.tight_layout()
#plt.savefig('imagesSM/beam_cq.png', dpi=500)    # 将绘图保存到文件
plt.show()
```

最大挠度值=5.000e-01，在 x=0.0 处
最大转角值=1.393e-02，在 x=3.93 处
挠度极值=[ 5.000e-01 -2.161e-02]，在 x=[ 0.000e+00  3.140e+00] 处

转角临界值=[-0.000e+00 -6.893e-05]，在 x=[ 0.000e+00  3.140e+00] 处

边界处的挠度值 =(0.5, -0.0022749400837603654)
边界处的转角值 =(-0.0, 0.006461180938816702)

最大弯矩值=5.197e-02，在 x=1.57 处
最大剪力值=3.351e-02，在 x=2.36 处
弯矩极值=[-2.246e-03]，在 x=[ 4.710e+00] 处

剪力临界值=[ 1.076e-05]，在 x=[ 4.710e+00] 处

边界处的弯矩值 =(-0.25, -0.002093120427528168)
边界处的剪力值 =(-0.5, -0.0009556503856479853)

![](img/1efa499e54f125ba967a3ee5769e0525_330_0.png)

## 6.2.5.4 用于数值计算的 NumPy 代码

SymPy 对于推导公式很有用。一旦获得公式，通常更方便、高效且稳健的方法是数值计算解，特别是对于复杂情况。例如，处理多个载荷或具有复杂函数的分布载荷时。我们编写以下 NumPy 函数用于此目的：

```python
def beamOnFndn_s(x, P, β, k, side='R'):
    '''compute the numerical solutions in a beam on foundation of
    spring k, subject to point force P. β = sqrt[4](k/(4*EI))
    if side="R" solution in the right side, otherwise left side of P.
    Return: array v, t, M, V -deflection, rotation, moment, shear force.
    '''
    bx = β*x
    cbx = np.cos(bx); sbx = np.sin(bx)
    if side == "R":
        ebx = np.exp(-bx)
        v = (P*β)/(2*k)* ebx*( sbx+cbx)    # deflection
        t = -(P*β**2)/k* ebx*sbx            # rotation
        M = P/(4*β)*     ebx*( sbx-cbx)     # moment
        V = -P/2*        ebx*cbx            # shear force
    elif side == "L":
        ebx = np.exp( bx)
        v = (P*β)/(2*k)* ebx*(-sbx+cbx)    # deflection
        t = -(P*β**2)/k* ebx*sbx            # rotation
        M = P/(4*β)*     ebx*(-sbx-cbx)     # moment
        V =  P/2*        ebx*cbx            # shear force
    else: print('set side to "R" or "L"')
    return np.array([v, t, M, V]) #(v, t, M, V)
```

## 6.2.5.5 示例：一维域上的解

```python
# Set parameters for the problem:
P = -1.0; β = 1.0; k = 1.0 # ALL unit values

# The amplitudes of the solutions:
s_Amp = [abs(P)*β/(2*k), abs(P)*β**2/k, abs(P)/(4*β), abs(P)/2]
print(f"The amplitudes of the solutions: {s_Amp}")

# Compute the solution and plot the results:
labels=['deflection','rotation','moment','shear force']
xL = -5; xR = 5; dx = 0.1

x_dataL = np.arange(xL, 0., dx) # domain for computation and plot
x_dataR = np.arange(0., xR+dx, dx)
x_data = np.concatenate((x_dataL, x_dataR), axis=0)

slnL = beamOnFndn_s(x_dataL, P, β, k, side="L")
slnR = beamOnFndn_s(x_dataR, P, β, k, side="R")

slnx = [np.concatenate((slnL[i], slnR[i])) for i in range(len(slnL))]

f_data = slnx #[vx, tx, Mx, Vx]
f_ij=[[1, 1, 1, "x1", "y1"]] # define figure grids
fij=f_ij[0] # only one figure

plt.ioff()
#plt.ion() # uncomment this to display the plots
fig_s = plt.figure()
gr.plot_fij(fig_s, x_data, f_data, labels, '$x$', '$v$', fij)

# Key Locations:
kLL = np.array([-np.pi/4,-np.pi/2,-np.pi,-3*np.pi/4,-3*np.pi/2 ])
kLR = np.array([ np.pi/4, np.pi/2, np.pi, 3*np.pi/4, 3*np.pi/2, 0])
plt.scatter(kLL, [0]*len(kLL), c='r', marker='*', s=20)
plt.scatter(kLR, [0]*len(kLR), c='r', marker='*', s=20)

kSL = beamOnFndn_s(kLL, P, β, k, side="L") # solutions at key locs.
kSR = beamOnFndn_s(kLR, P, β, k, side="R")
plt.scatter([kLL[0],kLR[0]], [kSL[1,0],kSR[1,0]],c='r', marker='o',s=20)
plt.scatter([kLL[1],kLR[1],kLR[-1]], [kSL[2,1],kSR[2,1],kSR[2,-1]],
            c='g', marker='o',s=20)
plt.scatter([kLR[-1],kLR[-1]],[kSR[0,-1],kSR[3,-1]],
            c='b', marker='o',s=20)

plt.savefig('imagesSM/beamOnFndn_sP.png',dpi=500,bbox_inches='tight')
#plt.show() # uncomment this to display the plots
```

解的幅值：[0.5, 1.0, 0.25, 0.5]

**图 6.4.** 弹性地基梁在 $x = 0$ 处受单位点力作用的基本解。关键位置的解已标出。所有涉及的参数均设为单位值。

图 6.4 绘制了弹性地基梁的基本解。数值结果证实了以下几点：

1.  在点力附近，解的值显著较大。
2.  解曲线呈正弦形，并随 $x$ 迅速衰减。
3.  关键值出现在关键位置，如公式 (6.29) 所示。
4.  所有超出 $\pm \frac{3\pi}{2}$ 或 $\pm L_c$ 的值都非常小。

## 6.2.6 *分布载荷作用下的梁*

### 6.2.6.1 *求解策略，基本解*

考虑在梁表面跨度 $[-L/2, L/2]$ 上施加分布载荷 $p$，如图 6.5 所示。为方便起见，我们将 $x$ 轴的原点选在分布载荷的中心。我们的目标是求解梁中的挠度、转角、弯矩和剪力。

利用公式 (6.21–6.28) 中找到的基本解，我们现在可以使用叠加技术来获得任意分布载荷的解。这是通过将 $p(x)dx$ 视为一个小点力来实现的，解应该是对分布载荷跨度的积分。

**图 6.5.** 弹性地基上薄梁的示意图，承受垂直分布力 $p$，该力不一定是均匀的。

注意，力在 $x = \pm L/2$ 处通常是不连续的。因此，积分需要分段进行。

当观察点 $x$ 位于分布载荷跨度内时，有两个贡献：一个来自左侧载荷，我们将使用 $x \ge 0$ 的基本解；另一个来自右侧载荷，我们将使用 $x < 0$ 的基本解。

当观察点 $x$ 超出分布载荷跨度时，例如在 $x'$ 处，只有一个来自左侧载荷的贡献，我们只需要使用对应于 $x \ge 0$ 的基本解。

让我们以挠度解为例来详细说明计算过程。

首先假设观察点 $x$ 位于分布载荷跨度内。积分变为

$$v(x) = \int_{0}^{L/2+x} \left[ \frac{p(x)\beta}{2k} e^{-x\beta} (\sin \beta x + \cos \beta x) \right] dx + \int_{x-L/2}^{0} \left[ \frac{p(x)\beta}{2k} e^{x\beta} (-\sin \beta x + \cos \beta x) \right] dx \quad (6.30)$$

如果观察点位于分布载荷跨度内，例如在 $x'$ 处，我们只需要一个积分，如下所示：

$$v(x) = \int_{x-L/2}^{x+L/2} \left[ \frac{p(x)\beta}{2k} e^{-x\beta} (\sin \beta x + \cos \beta x) \right] dx \quad (6.31)$$

对于其他解，转角、弯矩和剪力，公式完全相同。唯一需要改变的是相应地替换基本解。如果 $p(x)$ 是一个简单的函数，例如常数或线性函数，上述积分可以解析求解，例如使用 SymPy。得到的解析表达式可能相当冗长。

由于 $p(x)$ 通常可以是复杂的函数，上述积分可以使用 NumPy 中现成的高斯积分技术进行数值计算，并且可以访问积分误差。此外，它非常快。我们之前给出的代码函数 `beamOnFndn_s()` 可以用于积分。

### 6.2.6.2 示例：地基梁，均布载荷

考虑教科书 [2]（示例 10.4）中给出的一个例子。一根由木材制成的薄梁，杨氏模量 $E = 10.0$ GPa，具有矩形截面，高度 $h = 200$ mm，底边 $b = 100$ mm。它位于弹簧常数为 $k_0 = 0.040$ N/mm$^3$ 的土壤地基上。均布载荷 $p = -35.0$ N/mm 覆盖跨度 $L = 3.61$ m（见图 6.5）。

1.  确定梁中的最大挠度和梁与地基之间的分布力。
2.  确定梁中的最大弯矩和最大正应力。
3.  绘制挠度、转角、弯矩和剪力的分布图。

**解：**

我们编写以下 Python 代码来求解。首先，准备数据：

```python
b = .100; h=.200                # m
I = b*h**3/12

k0 = 0.04e9                    # N/mm^3 -> N/m^3
E = 10.0e9                      # Pa
k = b * k0                      # N/m^2

β = (k/(4*E*I))**0.25           # 1/m
print(f"β value = {β} [1/m]")

L = 3.61                        # m
p = -35.0e3                     # N/m    (p)
```

β value = 1.1066819197003215 [1/m]

**对于问题1：** 显然，最大挠度应出现在分布力的中心，即 $x = 0$ 处。由于观测点位于分布载荷的跨度内，我们需要使用公式 (6.30) 进行两次积分。代码如下：

```python
# 定义计算由 p 引起的点 x 处的 v 的函数：
# 对于 x 左侧的 p 部分：
vR = lambda x: beamOnFndn_s(x, p, β, k, side='R')[0]

# 对于 x 右侧的 p 部分：
vL = lambda x: beamOnFndn_s(x, p, β, k, side='L')[0]

# 计算叠加解，当 x=0 时：
vxR, error = si.quad(vR, 0, L/2)  # vR 的贡献
vxL, error = si.quad(vL,-L/2, 0)  # vL 的贡献

vmax = vxR+vxL
print(f"Maximum deflection is at x=0 (center of p) ={vmax:.4e} [m]")

pmax = vmax * k0
print(f"Maximum interfacial distributed force is at x=0:{pmax:.4e} [Pa]")
```

Maximum deflection is at x=0 (center of p) = -9.2414e-03 [m]
Maximum interfacial distributed force is at x=0: -3.6965e+05 [Pa]

**对于问题2：** 最大弯矩的位置尚不清楚。一种方法是在足够宽的范围内计算以定位它。我们为此目的编写以下代码。通过这种方式，我们希望在一次运行中获得所有解，包括 $x \geq 0$ 时的挠度、转角、弯矩和剪力。该代码也可能对其他相关问题有用。

我们首先编写一个通用的代码函数，为任何给定的 $x > 0$ 计算这些解。

```python
def beamOnFndn_sp(x, p, L, β, k):
    '''compute the numerical solutions at any given x in a beam on
    foundation of spring k, subject to distributed pressure p∈[-L/2, L/2].
    β = sqrt[4](k/(4*EI))
    return: solutions s = [v, t, M, V], np.array.
           -- deflection, rotation, moment, shear force, at x.
    '''
    s = []
    for n in range(4):
        # functions for solution s caused by p at observation point ξ:
        sR = lambda ξ: beamOnFndn_s(ξ,p,β,k,side='R')[n] # x on right
        sL = lambda ξ: beamOnFndn_s(ξ,p,β,k,side='L')[n]  # x on left
        if x <= L/2:
            # Compute superimposed solution using Gauss integration:
            sxR = si.quad(sR, 0., L/2+x)[0] # contrib by p on left of x
            sxL = si.quad(sL, x-L/2, 0.)[0] # contrib by p on right of x
            s.append(sxR+sxL)
        else:
            sxR = si.quad(sR,x-L/2,x+L/2)[0] # contrib by p on left of x
            s.append(sxR)
    #print(si.quad(sR, 0., L/2+x)[1])    # check integral accuracy
    return np.array(s) #s
```

```python
# 查看 x = 0 处的解：
x = 0
s = beamOnFndn_sp(x, p, L, β, k)
print(f"Solution at x {s}")
```

Solution at x [-9.241e-03 0.000e+00 1.765e+03 0.000e+00]

挠度解与之前相同。其他解也合理：在 $x = 0$ 处，转角和剪力为零，弯矩为正值。让我们使用 beamOnFndn_sp() 计算 $x > 0$ 在一个宽范围内的解。代码如下：

```python
# Functions for v caused by p at observation point H: x for load center:
xL = 0;  xR = L
x_data = np.linspace(xL, xR, 200)
s = np.zeros((len(x_data),len(slnR))) # dtype=np.float64)

for i in range(len(x_data)):
    xi = x_data[i]
    s_ = beamOnFndn_sp(xi, p, L, β, k)
    s[i] = np.array(s_)

step = max(int(len(s)/5), 1)
print(f"A glance of some solutions:\n{s[::step]}")
```

A glance of some solutions:
[[-3.634e+04 0.000e+00 2.800e+03 0.000e+00]
 [-3.334e+04 8.391e+03 3.021e+03 -2.482e+02]
 [-2.414e+04 1.653e+04 2.089e+03 3.931e+03]
 [-1.146e+04 1.609e+04 -2.314e+03 3.415e+03]
 [-2.663e+03 8.018e+03 -2.678e+03 -1.347e+03]]

```python
# Functions for v caused by p at observation point H: x for load center:
xL = 0;  xR = L
x_data = np.linspace(xL, xR, 200)
s = np.zeros((len(x_data),len(s1nR))) # dtype=np.float64

for i in range(len(x_data)):
    xi = x_data[i]
    s_ = beamOnFndn_sp(xi, p, L, β, k)
    s[i] = np.array(s_)

step = max(int(len(s)/5), 1)
print(f"A glance of some solutions:\n{s[::step]}")
```

A glance of some solutions:
[[-9.241e-03  0.000e+00  1.765e+03  0.000e+00]
 [-8.514e-03  2.081e-03  2.157e+03 -7.336e+02]
 [-6.123e-03  4.451e-03  1.756e+03  2.998e+03]
 [-2.673e-03  4.298e-03 -1.977e+03  2.643e+03]
 [-4.414e-04  1.859e-03 -2.022e+03 -1.440e+03]]

计算耗时不到一秒。让我们找出所有解的最大值及其位置：

```python
smax = s.max(axis=0)
print(f"Maximum values for  [v, t, M, V]: {smax}")
max_id = np.argmax(s,axis=0)
print("Location of the maximum values x:", x_data[max_id])

smin = s.min(axis=0)
print(f"Minimum values for  [v, t, M, V]: {smin}")
min_id = np.argmin(s,axis=0)
print("Location of the minimum values x:", x_data[min_id])
```

Maximum values for  [v, t, M, V]: [ 2.561e-04  4.968e-03  2.293e+03  7.737e+03]
Location of the maximum values x: [ 3.610e+00  1.796e+00  1.034e+00  1.796e+00]
Minimum values for  [v, t, M, V]: [-9.241e-03  0.000e+00 -2.364e+03 -1.687e+03]
Location of the minimum values x: [ 0.000e+00  0.000e+00  2.503e+00  3.211e+00]

我们找到了一组完整的解。最大弯矩（第三列）为 $M_{\text{max}} = -2.3636 \text{ kNm}$，位于 $x = 2.5034 \text{ m}$。这与 $x = 1.034$ 处的弯矩 $M_{\text{max}} = 2.2931 \text{ kNm}$ 非常接近。

利用最大弯矩，我们现在可以计算正应力。只需一行代码：

```python
σmax = smin[2]*(h/2)/I
print(f"Maximum normal stress ={σmax*1e-6} or {-σmax*1e-6} [MPa]")
```

Maximum normal stress = -3.545347325951943 or 3.545347325951943 [MPa]

**对于问题3：** 我们编写以下代码来绘制所有解的分布曲线。为了将它们全部绘制在一个图中，我们使用它们的绝对最大值进行了归一化。因此，每条曲线的单位是其对应的最大值。

```python
s_abs_max = abs(s).max(axis=0)
print(f"Abs max values for  [v, t, M, V]: {s_abs_max}")
s_scaled = s/s_abs_max

f_data = [s_scaled[:,0], s_scaled[:,1], s_scaled[:,2], s_scaled[:,3]]

labels=['deflection','rotation','moment','shear force']
f_dataij=[[1, 1, 1, "x1", "y1"]]           # define figure grids
fij=f_ij[0]

plt.ioff()
#plt.ion()                       # uncomment this to display the plots
fig_s = plt.figure()
gr.plot_fij(fig_s, x_data, f_data, labels, '$x$', '$v$', fij)

plt.scatter(x_data[max_id], smax/s_abs_max, c='r', marker='*', s=20)
plt.scatter(x_data[min_id], smin/s_abs_max, c='k', marker='o', s=10)

plt.savefig('imagesSM/BeamOnFnd_sp.png',dpi=500,bbox_inches='tight')
#plt.show()                       # uncomment this to display the plots
```

Abs max values for  [v, t, M, V]: [ 9.241e-03  4.968e-03  2.364e+03  7.737e+03]

图 6.6 绘制了弹性地基上薄梁的所有归一化解的分布：挠度、转角、弯矩和剪力。剪力在 $x = 1.805$ 处存在不连续性，此处分布载荷突然降为零。

上述代码可以修改以计算更复杂分布力 $p(x)$ 的解。我们只需要将 $p(x)$ 定义为所需函数的形式。由于我们的代码是用 NumPy 编写的数值计算，$p(x)$ 甚至可以是数值数据集。

![](img/1efa499e54f125ba967a3ee5769e0525_340_0.png)

**图 6.6.** 弹性地基上薄梁的挠度、转角、弯矩和剪力分布。梁在其顶面 $[-1.805, 1.805]$ 跨度上承受均布载荷。$x = 0$ 位于分布载荷跨度的中心。红色星号标记这些解的最大值，黑点标记最小值。

## 6.2.7 *端部受载的半无限长梁*

### 6.2.7.1 *问题设定*

考虑一个弹性地基上的半无限长梁。其左端承受弯矩 $M_0$ 和点力 $P_0$，如图 6.7 所示。我们希望找到梁中挠度、转角、弯矩和剪力的解。这次，将 $x$ 轴的原点选在梁的左端更为方便。

### 6.2.7.2 *确定积分常数*

这类问题的通解由公式 (6.16) 给出，其中包含两个常数 $c_0$ 和 $c_1$。梁左端的边界条件如下（另见图 6.7）：

$$EI_z \frac{d^2v}{dx^2} = M = -M_0, \quad \text{at } x = 0 \qquad (6.32)$$

以及

$$-EI_z \frac{d^3v}{dx^3} = V_y = -P_0, \quad \text{at } x = 0 \qquad (6.33)$$

## 6.2.7.3 最终解

将 $c_0$ 和 $c_1$ 代回挠度表达式 $v$（公式 (6.16)），我们得到：

```python
v = v.subs({c0:sc0, c1:sc1})
v
```

$$\left(\frac{2M_0\beta^2 \sin(x\beta)}{k} + \left(-\frac{2M_0\beta^2}{k} + \frac{2P_0\beta}{k}\right) \cos(x\beta)\right) e^{-x\beta}$$

我们得到了挠度解。将其重新整理为：

$$v(x) = \frac{2\beta}{k} e^{-x\beta} (M_0\beta \sin \beta x + (-M_0\beta + P_0) \cos \beta x))$$

(6.35)

```python
# 在 Python 中重新定义挠度表达式：
v = (2*β/k)*sp.exp(-x*β)*(M0*β*sp.sin(x*β) + (-M0*β + P0)*sp.cos(x*β))
```

一旦获得挠度，就可以通过对挠度函数求高阶导数来找到其他变量。这些导数可以使用以下代码轻松计算。梁截面的转角由挠度的一阶导数给出，如公式 (6.6) 所示：

```python
θ = diff(v, x).simplify()
display(Math(f" \text{{Rotation found: }}{latex(θ)}"))
```

转角结果：$\frac{2\beta^2 \left(2M_0\beta \cos(x\beta) - \sqrt{2}P_0 \sin\left(x\beta + \frac{\pi}{4}\right)\right) e^{-x\beta}}{k}$

截面上的弯矩由挠度的二阶导数给出，如公式 (6.7) 所示：

```python
Mz = (EI*diff(v, (x,2))).subs({EI:k/(4*β**4)})
display(Math(f"\text{{Moment found: }}{latex(Mz)}"))
```

弯矩结果：$-\frac{(M_0\beta\cos(x\beta) + (M_0\beta - P_0)\sin(x\beta))e^{-x\beta}}{\beta}$

显然，在 $x = 0$ 时，它变为 $-M_0$，满足公式 (6.32) 中的条件。截面上的剪力由挠度的三阶导数给出，如公式 (6.8) 所示：

```python
Vy = (-EI*diff(v, (x,3))).subs({EI:k/(4*β**4)}).simplify()
display(Math(f"\text{{Shear force found: }}{latex(Vy)}"))
```

剪力结果：$-\left(2M_0\beta\sin(x\beta) + \sqrt{2}P_0\cos\left(x\beta + \frac{\pi}{4}\right)\right)e^{-x\beta}$

显然，在 $x = 0$ 时，它是 $-P_0$，满足公式 (6.33) 中的条件。最后，梁上的界面力由挠度的四阶导数给出，使用公式 (6.9)：

```python
qy = (EI*diff(v, (x,4))).subs({EI:k/(4*β**4)})
qy.simplify() #expand().factor(P)
```

$-2\beta(M_0\beta\sin(x\beta) - (M_0\beta - P_0)\cos(x\beta))e^{-x\beta}$

它等于 $-kv$，我们恢复了公式 (6.10)。因此，我们的解被验证为正确的。

我们现在获得了弹性地基上半无限梁的完整解集，当梁的左端受到 $M_0$ 和 $P_0$ 载荷时。

## 6.2.7.4 解的绘图

我们现在使用以下代码来绘制所有这些解的分布，将所有参数设置为单位值，以便我们可以查看所有这四个解的轮廓：

```python
slns = [v, θ, Mz, Vy] # 将解放入列表

# 将所有参数设置为单位值用于绘图：
slns1 = [slns[i].subs({M0:1,P0:1,β:1,k:1}) for i in range(len(slns))]
display(Math(f" \text{{$v(x)$}}={latex(slns1[0])}"))
display(Math(f" \text{{$θ(x)$}}={latex(slns1[1])}"))
display(Math(f" \text{{$M_z(x)$}}={latex(slns1[2])}"))
display(Math(f" \text{{$V_y(x)$}}={latex(slns1[3])}"))
```

$v(x) = 2e^{-x} \sin(x)$

$θ(x) = 2 \left(-\sqrt{2} \sin\left(x + \frac{\pi}{4}\right) + 2 \cos(x)\right) e^{-x}$

$M_z(x) = -e^{-x} \cos(x)$

$V_y(x) = -\left(2 \sin(x) + \sqrt{2} \cos\left(x + \frac{\pi}{4}\right)\right) e^{-x}$

```python
title = [["Deflection", "Rotation"], ["Moment", "Shear force"]]

for i in range(len(title)):
    gr.plot2curveS(slns1[2*i:2*(i+1)], xL=0., xR=5., title=title[i])

#fig.tight_layout()
#plt.savefig('imagesSM/beam_cq.png', dpi=500) # 将绘图保存到文件
plt.show()
```

最大挠度值=6.448e-01，在 x=0.79 处
最大转角值=2.000e+00，在 x=0.0 处
极值挠度值=[-2.786e-02]，在 x=[ 3.930e+00] 处

临界转角值=[ 1.672e-04]，在 x=[ 3.930e+00] 处

边界处的挠度值=(0.0, -0.012922361877633404)
边界处的转角值=(1.9999999999999996, 0.016744963420225346)

最大弯矩值=6.702e-02，在 x=2.36 处
最大剪力值=4.321e-02，在 x=3.14 处
极值弯矩值=[ 6.702e-02]，在 x=[ 2.360e+00] 处

临界剪力值=[ 5.081e-04]，在 x=[ 2.360e+00] 处

边界处的弯矩值=(-1.0, -0.0019113007712959706)
边界处的剪力值=(-1.0000000000000002, 0.004549880167520731)

## 6.2.7.5 弹性地基上半无限梁的代码

我们编写以下通用代码，用于计算弹簧常数为 $k$ 的弹性地基上半无限梁的数值解，在 $x = 0$ 处受到力 $M_0$ 和/或 $P_0$ 的作用：

```python
def semiBmOnFndn_P(x, M0, P0, β, k):
    '''计算弹性地基上半无限梁的数值解
    弹簧常数为 k，在 x=0 处受到力 P0 的作用。β = sqrt[4](k/(4*EI))
        返回：v, t, M, V -- 挠度、转角、弯矩、剪力
    '''
    bx = β*x
    ebx = np.exp(-bx); cbx = np.cos(bx); sbx = np.sin(bx)
    sbx4 = np.sin(bx+np.pi/4); cbx4 = np.cos(bx+np.pi/4)
    v = 2*β/k * ebx*(M0*β*sbx+(-M0*β+P0)*cbx)    # 挠度
    t = (2*β**2)/k* ebx*(2*M0*β*cbx-np.sqrt(2)*P0*sbx4)    # 转角
    M = -ebx/β*(M0*β*cbx+(M0*β-P0)*sbx)    # 弯矩
    V = -ebx*(2*M0*β*sbx+np.sqrt(2)*P0*cbx4)    # 剪力

    return np.array([v, t, M, V]) #(v, t, M, V)
```

## 6.2.7.6 示例：半无限梁，端部受集中力

考虑教材 [2]（示例 10.5）中研究的一个例子。一根由钢制成的薄 I 型梁，杨氏模量为 $E = 200$ GPa。其高度 $h = 102$ mm，底宽 $b = 68$ mm，长度为 4 m。梁的惯性矩为 $I_z = 2.53 \times 10^6$ mm$^4$。它完全附着在弹簧常数为 $k_0 = 0.350$ N/mm$^3$ 的橡胶地基上。在梁的左端施加集中载荷 $P_0 = 30.0$ kN 和 $M_0 = 0$（见图 6.7）。

1.  确定梁中的最大挠度以及梁与地基之间的界面力。
2.  确定梁中的最大弯矩和最大正应力。
3.  绘制挠度、转角、弯矩和剪力的分布图。

```python
b = .068; h=.102                # m
I = 2.53e-6                     # m^4

k0 = 0.350e9                    # N/mm^3 -> N/m^3
k = b * k0                      # N/m^2
E = 200.0e9                     # Pa
β = (k/(4*E*I))**0.25           # 1/m
print(f"β value = {β} [1/m]; k value = {k} [N/m^2]")  # 1.852  #23.8e6

L = 4.0                         # m
P0 = -30.0e3                    # N/m  (p)
M0 = 0.
```

β value = 1.8517894786230953 [1/m]; k value = 23800000.0 [N/m^2]

```python
# 计算解：
x = 0
s = semiBmOnFndn_P(x, M0, P0, β, k)
print(f"solution at x = {x}:  {np.array(s)} ")
print(f"The maximum deflection is at x = {x}:  {s[0]:.4e} [m]")
print(f"The maximum interfacial force is at x = {x}: {s[0]*k:.4e} [N/m]")

# 同时查看 x = 处的解：
x = np.pi/(4*β)
s = semiBmOnFndn_P(x, M0, P0, β, k)
print(f"solution at x = {x:.3e}:  {np.array(s)} ")

σ = s[2]*(h/2)/I
print(f"normal stress at x = {x:.3e}:  {(σ*1e-6):.3e} [MPa]")
```

solution at x = 0:  [-4.668e-03  8.645e-03 -0.000e+00  3.000e+04]
The maximum deflection is at x = 0:  -4.6684e-03 [m]
The maximum interfacial force is at x = 0: -1.1111e+05 [N/m]
solution at x = 4.241e-01:  [-1.505e-03  5.574e-03 -5.223e+03  1.184e-12]

normal stress at x = 4.241e-01:  -1.053e+02 [MPa]

## 部分解的概览：
```python
xL = 0.;  xR = 3.0; dx = 0.001 # 待绘制解的定义域
x_data = np.arange(xL, xR, dx)

s = np.array(semiBmOnFndn_P(x_data, M0, P0, β, k)).T

step = max(int(len(s)/5), 1)
print(f"部分解的概览：\n{s[::step]}")
```

部分解的概览：
[[-4.668e-03  8.645e-03 -0.000e+00  3.000e+04]
 [-6.819e-04  3.813e-03 -4.780e+03 -4.469e+03]
 [ 3.067e-04  1.771e-04 -1.396e+03 -4.557e+03]
 [ 1.635e-04 -3.615e-04  1.101e+02 -8.469e+02]
 [ 1.452e-05 -1.248e-04  1.835e+02  2.464e+02]]

```python
# 计算最大值和最小值：
smax = s.max(axis=0)
print(f"[v, t, M, V] 的最大值：{smax}")
max_id = np.argmax(s,axis=0)
print("最大值的位置，x：", x_data[max_id])

smin = s.min(axis=0)
print(f"[v, t, M, V] 的最小值：{smin}")
min_id = np.argmin(s,axis=0)
print("最小值的位置，x：", x_data[min_id])
```

[v, t, M, V] 的最大值：[ 3.129e-04  8.645e-03  2.257e+02  3.000e+04]
最大值的位置，x：[ 1.272e+00  0.000e+00  2.121e+00  0.000e+00]
[v, t, M, V] 的最小值：[-4.668e-03 -3.736e-04 -5.223e+03 -6.236e+03]
最小值的位置，x：[ 0.000e+00  1.697e+00  4.240e-01  8.480e-01]

计算耗时仅需毫秒。最大挠度和界面力出现在 $x = 0$ 处，即施加点力 $P_0$ 的位置。这是因为挠度通常在荷载作用点处最大，因此传递到地基的力也应最大。然而，最大弯矩（第三列）为 $M_{\text{max}} = -5.223$ kNm，出现在 $x = 0.424$ m 处。

利用最大弯矩，我们现在可以计算最大正应力。这只需要一行代码：

```python
σmax = smin[2]*(h/2)/I
print(f"最大正应力 = {σmax*1e-6} 或 {-σmax*1e-6} [MPa]")
```

最大正应力 = -105.28589329151455 或 105.28589329151455 [MPa]

对于问题3：我们编写以下代码来绘制所有解的分布曲线。为了将它们全部绘制在一个图中，我们使用它们的绝对最大值进行归一化。因此，每条曲线的单位是其对应的最大值。

```python
s_abs_max = abs(s).max(axis=0)
print(f"[v, t, M, V] 的绝对最大值：{s_abs_max}")
s_scaled = s/s_abs_max

f_data = [s_scaled[:,0], s_scaled[:,1], s_scaled[:,2], s_scaled[:,3]]

labels=['挠度','转角','弯矩','剪力']
f_ij=[[1, 1, 1, "x1", "y1"]]           # 定义图形网格
fij=f_ij[0]

plt.ioff()
#plt.ion()                       # 取消注释以显示图形
fig_s = plt.figure()
gr.plot_fij(fig_s, x_data, f_data, labels, '$x$', '$v$', fij)

plt.scatter(x_data[max_id], smax/s_abs_max, c='r', marker='*', s=20)
plt.scatter(x_data[min_id], smin/s_abs_max, c='k', marker='o', s=10)

plt.savefig('imagesSM/semiBmOnFnd_Sp.png',dpi=500,bbox_inches='tight')
#plt.show()                      # 取消注释以显示图形
```

[v, t, M, V] 的绝对最大值：[ 4.668e-03  8.645e-03  5.223e+03  3.000e+04]

图6.8绘制了弹性地基上细长半无限梁的所有解的分布：挠度、转角、弯矩和剪力。

## 6.2.8 受内部点力作用的半无限梁

### 6.2.8.1 求解策略

考虑一个弹性地基上的半无限梁。它在梁跨度内距离左端 $d$ 处受到一个点力 $P$ 的作用，如图6.9所示。为了求解此问题，可以使用叠加法，其步骤如下：

1.  使用半无限梁在点力 $P$ 作用下的解，该解在第6.2.7节中给出。利用 $x < 0$ 的解公式（公式(6.26)和(6.28)），计算在 $x = -d$ 位置处产生的内力 $M_z$ 和 $V_y$。如图6.9(a)所示。结果可使用代码函数 `beamOnFndn_s()` 计算。

![](img/1efa499e54f125ba967a3ee5769e0525_349_0.png)

**图6.8.** 弹性地基上细长半无限梁的归一化解分布：挠度、转角、弯矩和剪力。梁在左端受到点力作用。$x = 0$ 位于左端。红色星号标记这些解的最大值，黑点标记最小值。

![](img/1efa499e54f125ba967a3ee5769e0525_349_1.png)

**图6.9.** 弹性地基上的半无限梁：(a) 在梁跨度内距离左端 $d$ 处受到点力 $P$ 作用；(b) 在左端受到点力和力矩作用。

2.  将这些内力作为外力施加到弹性地基上的半无限梁上，如图6.9(b)所示。然后，使用公式(6.35)求解。结果可使用代码函数 `semiBmOnFndn_P()` 计算。

3.  结合步骤1和2的解，得到最终解。

### 6.2.8.2 计算解的Python代码

我们编写以下代码以简化所推导公式的应用：

```python
def beamOnFndn_sPd(x, d, P, β, k):
    '''计算弹性地基上无限梁在任意给定x数组处的解，该梁受点力P作用。x的原点设置在点力P左侧距离d处。β = sqrt[4](k/(4*EI))。
    返回：s= v, t, M, V -- 挠度、转角、弯矩、剪力，存储在形状为(4, len(x))的numpy数组中。
    设置d=0时，其功能与beamOnFndn_s()相同。
    效率低于beamOnFndn_s()，但更易于使用。
    '''
    s = np.zeros((4, len(x)))
    for i in range(len(x)):
        if x[i] <= d:
            s[:,i] = beamOnFndn_s(d-x[i],P,β,k, side='L')
        else:
            s[:,i] = beamOnFndn_s(x[i]-d,P,β,k, side='R')
    return s
```

用户无需担心 $x$ 是在点力的右侧还是左侧。效率损失是由内部 `if` 语句引起的，它破坏了NumPy的向量化操作。然而，由于这是一维问题，计算时间不是主要问题。在作者的旧戴尔笔记本电脑上，计算时间通常以毫秒计。此代码也将用于其他示例。

以下单行代码结合了无限梁和半无限梁的解：

```python
def semiBmOnFndn_sPa(x, d, P, M0, P0, β, k):
    '''来自无限梁和半无限梁解的叠加解。P距离半无限梁左端d。
    返回：s= v, t, M, V -- 挠度、转角、弯矩、剪力，存储在形状为(4, len(x))的numpy数组中。
    '''
    s = beamOnFndn_sPd(x, d, P, β, k) + semiBmOnFndn_P(x, M0, P0, β, k)
    return s
```

### 6.2.8.3 示例：半无限梁，内部点力

考虑教材[2]（示例10.6）中研究的一个例子。一个细长半无限工字梁在距离其左端 $d = 500$ mm 处受到点力 $P$ 的作用，如图6.9(a)所示。所有数据与前一个示例相同。

1.  确定梁中的最大挠度。
2.  确定梁中的最大弯矩和最大正应力。
3.  绘制挠度、转角、弯矩和剪力的分布图。

#### 问题1和2的解答：

```python
# 数据从前一个示例复制：
k = 23.8e6                # N/m^2
β = 1.852                 # 1/m
L = 3.61                  # m
P = -35.0e3               # N/m  (p)
h = 0.102                 # m
I = 2.53e-6               # m^4

d = 0.5                   # m   新数据
```

```python
# 计算无限梁上距离P点d处的内力：

x = np.array([0.])
Mz_d = beamOnFndn_sPd(x, d, P, β, k)[2]   # 在P点左侧d处
Vy_d = beamOnFndn_sPd(x, d, P, β, k)[3]
print(f"内力：在d处：Mz_d = {Mz_d}, Vy_d = {Vy_d}")
```

内力：在d处：Mz_d = [ 1.670e+04], Vy_d = [-2.655e+04]

```python
M0 = Mz_d[0]; P0 = Vy_d[0]  # 在左端，内力是外力的负值。
x = np.array([d])
s = semiBmOnFndn_sPa(x, d, P, M0, P0, β, k).T
print(f"在 x = {x} 处的所有解：\n {s} ")
print(f"在 x = {x} 处的挠度为：{s[0,0]:.4e} [m]")
print(f"在 x = {x} 处的界面力为：{(s[0,0]*k):.4e} [N/m]\n")
```

# 也可参考以下解法：
x = np.array([np.pi/(4*β)])  #x = np.array([.424])
s = semiBmOnFndn_sPa(x, d, P, M0, P0, β, k).T
print(f"All solution at x = {x}:\n {s} ")
print(f"The deflection is at x = {x}: {s[0,0]:.4e} [m]")
print(f"The interfacial force is at x = {x}: {(s[0,0]*k):.4e} [N/m]\n")

σ = s[0,2]*(h/2)/I
print(f"normal stress at x = {x}:  {(σ*1e-6):.4e} [MPa]")

All solution at x = [ 5.000e-01]:
 [[-1.968e-03  8.490e-03 -9.078e+03 -3.917e+04]]
The deflection is at x = [ 5.000e-01]: -1.9677e-03 [m]
The interfacial force is at x = [ 5.000e-01]: -4.6832e+04 [N/m]

All solution at x = [ 4.241e-01]:
 [[-2.664e-03  1.150e-02 -9.244e+03 -3.989e+04]]
The deflection is at x = [ 4.241e-01]: -2.6645e-03 [m]
The interfacial force is at x = [ 4.241e-01]: -6.3414e+04 [N/m]

normal stress at x = [ 4.241e-01]:  -1.8635e+02 [MPa]

这些解是在教材[2]（例10.6）中用于计算的位置找到的。部分结果有所不同。我们将使用以下代码进行更详细的分析：

xL = 0.;  xR = 3.0; dx = 0.001
x_data = np.arange(xL, xR, dx)

s = np.array(semiBmOnFndn_sPa(x_data, d, P, M0, P0, β, k)).T

step = max(int(len(s)/5), 1)
print(f"A glance of some solutions:\n{s[::step]}")

A glance of some solutions:
[[-8.265e-03  3.566e-02  0.000e+00  7.276e-12]
 [-1.207e-03  6.750e-03 -8.459e+03 -7.912e+03]
 [ 5.431e-04  3.129e-04 -2.470e+03 -8.064e+03]
 [ 2.893e-04 -6.400e-04  1.951e+02 -1.498e+03]
 [ 2.565e-05 -2.208e-04  3.246e+02  4.364e+02]]

计算耗时仅毫秒。现在让我们找出所有解的最大值及其位置：

smax = s.max(axis=0)
print(f"Maxima for [v, t, M, V]: {smax}")
max_id = np.argmax(s,axis=0)
print("Locations of Maxima,  x:", x_data[max_id])

smin = s.min(axis=0)
print(f"\nMinima for [v, t, M, V]: {smin}")
min_id = np.argmin(s,axis=0)
print("Locations of Maxima,  x:", x_data[min_id])

Maxima for [v, t, M, V]: [ 5.539e-04  3.566e-02  3.995e+02  4.770e+02]
Locations of Maxima,  x: [ 1.272e+00  0.000e+00  2.120e+00  2.544e+00]

Minima for [v, t, M, V]: [-8.265e-03 -6.614e-04 -9.244e+03 -3.989e+04]
Locations of Maxima,  x: [ 0.000e+00  1.696e+00  4.240e-01  4.240e-01]

我们找到了一组完整的解。最大挠度（第一列）为 $v_{\text{max}} = -8.265$ mm，位于 $x = 0$ m 处。最大弯矩（第三列）为 $M_{\text{max}} = -9.244$ kNm，位于 $x = 0.424$ m 处。

利用最大弯矩，我们现在可以计算正应力。

σmax = smin[2]*(h/2)/I
print(f"Maximum normal stress ={σmax*1e-6} or {-σmax*1e-6} [MPa]")

Maximum normal stress = -186.3479239530342 or 186.3479239530342 [MPa]

**问题3的解答：** 我们编写以下代码来绘制所有解的分布曲线。我们使用其绝对最大值进行归一化。因此，每条曲线的单位是其对应的最大值。

s_abs_max = abs(s).max(axis=0)
print(f"Abs max values for  [v, t, M, V]: {s_abs_max}")
s_scaled = s/s_abs_max

f_data = [s_scaled[:,0], s_scaled[:,1], s_scaled[:,2], s_scaled[:,3]]

labels=['deflection','rotation','moment','shear force']
f_ij=[[1, 1, 1, "x1", "y1"]]              # define figure grids
fij=f_ij[0]

#plt.ioff()
plt.ion()
fig_s = plt.figure()
gr.plot_fij(fig_s, x_data, f_data, labels, '$x$', '$v$', fij)

plt.scatter(x_data[max_id], smax/s_abs_max, c='r', marker='*', s=20)
plt.scatter(x_data[min_id], smin/s_abs_max, c='k', marker='o', s=10)

plt.savefig('imagesSM/semiBmOnFnd_sPd.png',dpi=500,bbox_inches='tight')
plt.show()

Abs max values for [v, t, M, V]: [ 8.265e-03 3.566e-02 9.244e+03 3.989e+04]

图6.10绘制了弹性地基上细长半无限梁所有解的分布：挠度、转角、弯矩和剪力。显然，梁左端的自由边界条件得到了满足。我们还观察到剪力曲线在 $x = 0.5$ 处有一个跳跃。这是由于在该处施加了点力 $P$。该点力也导致了转角曲线的斜率变化。

![](img/1efa499e54f125ba967a3ee5769e0525_354_0.png)

**图6.10.** 弹性地基上细长半无限梁的归一化解分布：挠度、转角、弯矩和剪力。梁在距其左端500 mm处受到点力 $P$ 的作用。$x = 0$ 设置在其左端。红色星号标记这些解的最大值，黑点标记最小值。剪力的跳跃是由点力 $P$ 引起的。

上述代码可以稍作修改，以计算分布力作用下的解，正如我们之前所做的那样。

## 6.3 练习

1.  考虑一个长度为 $L$ 的有限长梁置于弹性地基上。它在跨中受到一个点力 $P$ 的作用。确定挠度、转角、弯矩和剪力的解表达式。[一种可能方法的提示：式(6.15)给出的通解有四个常数。有限长梁有两个边界，每个边界有两个自由力条件。这总共给出四个条件。由于这些条件都是齐次的，这四个常数中的三个可以表示为一个常数。利用力平衡条件，就可以确定这个常数。一个很好的参考文献是[4]。]
2.  考虑一个半无限梁，分别在其左端距离 $d_1$ 和 $d_2$ 处受到两个点力 $P_1$ 和 $P_2$ 的作用。使用所有变量的单位数据，绘制挠度、转角、弯矩和剪力的归一化解。讨论所得结果。

## 6.4 结语

本章详细讨论了两种位移法，用于求解在笛卡尔坐标系下定义的层状半空间或地基上梁的固体力学问题。研究了两个典型问题：

-   半空间上的无限层固体。
-   二维地基上的梁。

这两个问题都足够简单，可以转化为一维问题，并使用位移法求得精确的闭合形式解。

对于更复杂的层状固体，闭合形式解可能非常具有挑战性。需要使用诸如傅里叶变换[5]和通用数值方法[6]等技术。

叠加技术被用来利用基本解和其他可用解获得解，这对于解决复杂的实际问题非常有用。

## 参考文献

[1] A. P. Boresi and R. J. Schmidt, *Advanced Mechanics of Materials*, Scientific, John Wiley & Sons, New Jersey, 2002.
[2] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
[3] Joseph E. Bowles, *Foundation Analysis and Design, 5th Ed.*, McGraw-Hill, New York, 1996.
[4] M. Hetenyi, *Beams on Elastic Foundation: Theory with Applications in the Fields of Civil and Mechanical Engineering*, University of Michigan, Michigan, 1946.
[5] G.R. Liu and Z.C. Xi, *Elastic waves In Anisotropic Laminates*, RC press, New York, 2001.
[6] G.R. Liu and Siu Sin Quek, *The Finite Element Method: A Practical Course*, Butterworth-Heinemann, London, 2013.

## 索引

**A**
绝对最大值, 325
艾里应力函数, 16
代数方程, 69
挠度幅值, 311
转角幅值, 312
反对称解, 174
反对称性, 311, 313
任意函数, 30
任意未知函数, 180
人工约束, 266
假定位移, 104, 113, 124, 212, 219, 226
双调和条件的保证, 76
轴对称, 269

**B**
基本解策略, 145
基函数, 20, 57, 102, 125, 220, 225, 229, 244
梁挠度, 307, 327
弹性地基上的梁, 320
地基上的梁, 304, 321
无穷远处行为, 283
数值方法基准测试, 83
弯曲问题, 170
弯曲刚度, 307
双调和基, 19
双调和基函数 (BBFs), 18–19, 21, 24, 35, 57, 73–74
双调和条件, 77
双调和方程, 18, 20
双调和函数, 20, 307, 308
应力函数的双调和, 18
双调和算子, 19
体力, 25–26, 216
边界条件, 11, 37, 58, 84, 326
边界方程, 172
边值问题, 11

**C**
悬臂矩形二维固体, 34, 103
形心, 178
梁横截面的形心, 304
圆形横截面, 178
环向表面, 156, 164, 227–228
闭合形式解, 91, 121
单项式的系数表达式, 109, 116, 127, 132, 250
组合解, 276
公共常数, 31
相容性条件, 29, 41, 67
应变相容方程, 13
应力相容方程, 14

## 索引

相容方程，13, 15, 102, 112, 151, 192, 232

位移边界条件（DBCs），11, 32, 102, 115, 154, 162

相容应变场，192

位移分量，30, 32, 102, 104, 125, 153, 220, 225, 244

完全解，44

位移分布，47, 285

集中载荷，331

位移场，52

本构方程，12, 103, 148, 191

位移函数（DFs），102, 266, 268–269, 271, 281

贡献函数，136

位移的贡献者，139

位移法，101–102, 113, 209, 212, 306

收敛性，184

卷积积分，295

位移法流程，220

修正项，188–189

位移势函数（DPF），262, 265, 271, 281

临界长度，311

横截面，256

位移解，30, 40, 67, 120, 201, 217, 220, 279, 303

横截面变形，254

任意形状的横截面，155, 164

三维梁中的位移，157, 192

三维梁的横截面，165

分布载荷，295

横截面形状，172

分布曲线，316

横截面翘曲，254

挠度分布，326

横截面表面，109

解的分布，218

横截面翘曲，256

应力分布，80, 109

三维梁的曲率，204

位移的分布，288, 297

梁的曲率，163

## D

剪应力的分布，238, 241, 258, 260

一维微分方程，42

应力分量的分布，289–291

类一维问题，10

类一维问题，210

应力不变量的分布，293

二维问题，10

冯·米塞斯应力的分布，294

二维矩形薄悬臂梁，34

二维实体，101

这些应力的分布，64

三维梁，155

分布剖面，315

三维半空间问题，210–211, 216, 219–220

向量的散度，153

指数衰减，310, 313–314

位移向量的散度，148, 213

梁的挠度，305–306

挠度解，328

点积，125, 225, 244

自由度（DOFs），202

二重积分，278

位移的导数，154

## E

挠度的导数，328

弹性地基，304, 340

流函数的确定，179

弹性半空间地基，307

未知函数的确定，194

弹性弹簧常数，306

确定常数，87

弹性理论，63

椭圆横截面，172–173, 223, 227, 238, 240

平衡方程，10, 117, 129, 148, 235

零体力下的平衡方程，17

位移平衡，152

欧拉-伯努利假设，45, 50, 72

欧拉-伯努利梁理论，304–305

欧拉-伯努利理论，35, 63

欧拉-伯努利薄梁理论，29, 34

精确解，204

指数衰减，310

几何表达式，178

位移表达式，43

外部模块，5

外部包，4

通解，307–308

一般应力法，72

一般应力解，75

应力函数的控制方程，17, 306

梯度场，16, 168

梯度算子，153

重力，302

重力常数，26

重力，73, 113, 122

格林函数，294

## F

最终位移解，86

位移的最终解，91

最终应变解，84

最终应力解，82, 118

一次矩，166

一阶偏微分方程，10

力边界条件（FBCs），15, 59, 131, 156, 165, 175, 187, 215

力平衡条件，230

旋转公式，311

四阶微分方程，307

自由剪应力条件，82

自由体图（FBD），80, 84, 103, 109, 121, 305

基本解，294, 314, 319–320

## H

半空间固体，25–26, 214, 295

调和基函数，184, 221, 263

齐次双调和方程，266, 272

齐次方程，18

胡克定律，305

双曲函数，20

## G

伽辽金位移函数，266

高斯积分技术，321

一般位移法，123, 139

一般位移解，85

一般位移，223, 241

应力的一般表达式，116, 225

三维梁的一般公式，164

## I

工字梁，331, 337

施加积分平衡条件，80

不定积分，211–212

无限长梁，308, 311

无穷级数，221

无穷求和，244, 250

无穷光滑，184

积分常数，87, 103

积分平衡条件（FBC），60, 109, 121, 131, 215, 248, 252, 270, 278

积分平衡方程，165

积分力边界条件（FBCs），103

积分公式，295

积分函数，103, 193, 196, 199

分布力的积分，309

积分正交性，182

法向应力的积分，28

界面分布力，304

界面力，306, 314, 329, 333

内部点力，334, 337

## J

剪力跳跃，340

Jupyter Notebook，3–4

## L

拉梅常数，149

拉普拉斯方程，169, 180

拉普拉斯算子，14, 153

拉普拉斯算子，16

层状半空间，301–303

线载荷，294

线性组合，57, 74, 102, 264, 269

局部平衡，62

对数基函数，265, 267

对数调和基，264

对数调和函数，221

## M

材料常数，302

最大（或最小）旋转，312

最大挠度，322, 333

最大弯矩，322, 324

最大法向应力，333

最小值，326

模块重载，6

单项式基函数，22, 124, 134, 221, 223, 242

多载荷，124

## N

纳布拉算子，21

中性轴，188

非齐次，169

法向应力，95–96, 171, 214

归一化解，335

数值计算，317

数值积分，294

数值方法，204

数值解，83, 331

数值应力分析，282

## O

观测点，320

外法向，116, 228

## P

抛物线分布，40, 64

偏微分方程（PDEs），31, 148

帕斯卡三角，19

峰值挠度，310

完全连接，304

分段函数，311

平面应变问题，12, 14

平面应力问题，12, 14, 29

平截面假设，203

点力，308, 327, 334

点/集中剪力，269

泊松效应，177, 188

泊松方程，168–169

泊松比，12, 149–150, 204, 217

多项式基函数，19, 22, 223, 242, 267

多项式DPFs，264

多项式函数，19

多项式调和基，263

多项式空间，102

势体力，16

势场力，16

势函数，16, 26, 168, 266

普朗特应力函数，170

位移法流程，102

纯弯曲，27, 34, 155

Python，5

## R

刚度比，307

有理基，267

有理调和基，264

有理调和函数，221

矩形横截面，178–179, 186, 240, 242

矩形坝，74

矩形薄悬臂梁，103

矩阵形式的关系，150

恢复双调和条件，80

合力矩，28

刚体位移，261

刚体运动，12, 145, 162

横截面旋转，305

## S

圣维南原理，39, 62, 157

挠度的二阶导数，305

应力函数的二阶导数，17

截面二次矩，29, 305

横截面的二次矩，39

二次矩，166

二阶偏微分方程，153

应变的二阶微分，151

截面翘曲，254

半无限长梁，326, 331, 334, 340

弹性地基上的半无限长梁，327

分离方程，181

分离变量法，181

剪力，269–270, 313

剪切模量，12, 149–150

剪应力解，96, 167, 178, 185, 237

简支矩形，56

奇点，283

旋转曲线中的斜率变化，340

挠度斜率，305

固体力学问题，15

解的不连续性，325

挠度解，310

位移解，136

应力解，133

剪应力解，186

求解流程，25, 269

解的验证，234

解的验证，110

特殊位置的解，92

来自DF的解，272

来自DPF的解，274

特殊基函数，220, 244

流函数的分解，170

弹簧常数，307

应变相容条件，85

应变解，29, 67

应变-位移关系，13, 30, 40, 85, 103, 150

应变-应力关系，13

三维梁中的应变，157

椭圆梁中的应变，175

流函数，147, 167–168, 172, 183, 205–206

应力边界条件（SBCs），11, 15, 76–77, 103, 106, 115–116, 127, 154, 214, 226, 246–247, 250, 270, 275

应力分量，148, 133, 246

应力分布，40, 65, 288

应力平衡，83

应力表达式，27

应力函数构造，10, 20, 35, 56, 73

应力函数，25, 147

应力不变量，291

应力法，10, 15–16

应力解，36, 57, 279, 303

重力引起的应力状态，25

三维梁中的应力，156, 164

椭圆梁中的应力，174

叠加位移解，282

叠加技术，294, 319

表面压力，302

表面牵引力，216

交换顺序，184

对称条件，58

对称横截面，171

对称性条件，102

位移的对称性，124

应力的对称性，281

弯矩的对称性，310, 312

## T

高梁，238, 258

高矩形横截面，258

薄梁，304

薄梁解，63

薄梁理论，188–189, 258–259

三维（3D）半空间，210, 269–270, 301

三维（3D）固体，147, 209

扭转问题，170
总力矩，62
总法向力，62
应变张量的迹，148
应力张量的迹，149
牵引力，154
三角函数，20

垂直点力，291
体积应变，148
冯·米塞斯应力，293

## U

待定常数，230
均布荷载，56
单位法向量，228
未知常数，74, 105, 227
未知函数，30–31, 159
未知积分函数，158

## W

翘曲，254
水坝，73
水压力，73, 113, 122
楔形坝，97, 112–113, 122
楔形坝，112
宽梁，241, 259
宽矩形截面，260

## V

结果验证，139
解验证，61
垂直线力，297

## Y

杨辉三角，19
杨氏模量，12, 149–150, 305

## Z

零斜率条件，309