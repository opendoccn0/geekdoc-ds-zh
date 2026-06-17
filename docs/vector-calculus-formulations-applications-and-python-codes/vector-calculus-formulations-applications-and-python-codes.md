

# 向量微积分：公式、应用与Python代码



## 关于作者

**桂荣·刘** 于1991年获得日本东北大学博士学位。1991年至1993年在美国西北大学从事博士后研究。2010年之前担任新加坡国立大学教授。现任美国辛辛那提大学航空航天工程与工程力学系教授。他是新加坡计算力学协会（SACM）的创始人，并担任SACM主席直至2010年。他曾担任亚太计算力学协会（APACM）主席（2010–2013年），以及国际计算力学协会（IACM）执行理事会成员（2005–2010年；2020–2026年）。他撰写了大量期刊论文和书籍，包括两本畅销书：*无网格方法：超越有限元法* 和 *光滑粒子流体动力学：一种无网格粒子方法*。他是《国际计算方法杂志》的主编，并曾担任《IPSE》和《MANO》的副编辑。他获得了众多奖项，包括新加坡国防科技奖、NUS杰出大学研究员奖、NUS最佳教师奖、APACM计算力学奖、JSME计算力学奖、ASME Ted Belytschko应用力学奖、APACM Zienkiewicz奖章、AJCM计算力学奖、洪堡研究奖、新加坡计算力学协会SACM奖章以及工程教育大师奖（UC, CEAS）。他连续多年被汤森路透列为全球前1%最具影响力科学家（高被引研究员）之一。


## 第一章

## 引言

### 1.1 计算方法

本书是探索计算方法这一激动人心领域的系列丛书的一部分。其目标是通过将理论原理与实际应用相结合，为这一学科奠定坚实的基础。

该系列丛书涵盖了科学、技术、工程和数学（STEM）教育以及跨多个科学与工程学科研究中使用的通用方法和技术。可将其视为计算方法的综合百科全书，涵盖了入门所需的理论、公式化和编码技术。该系列丛书旨在易于理解：已完成小学和初中教育（约九年学校教育）的读者可以从数学基础卷开始学习。通过逐步学习力学卷，读者将能够利用计算方法来应对研究和设计项目。

得益于计算机技术的飞速发展，代码示例在本系列丛书中被大量整合。这种整合使得概念、理论和公式能够通过具有清晰可视化的实际示例生动地展示出来。最初，Python 将是基础卷中使用的主要语言，对于更高级的主题，可能会引入其他语言。通过有效利用代码，读者可以将更多时间用于理解核心原理，因为计算机负责处理复杂的计算、繁琐的公式推导、耗时的操作和大量的数据处理。这种方法使得重点能够保持在更广泛的概念上。

这种方法使读者能够在扎实的理论基础和实践技能的支撑下，探索计算方法的迷人世界。

### 1.2 为何启动并贡献于本系列丛书

本系列丛书的主编刘桂荣博士在计算方法相关领域工作了40多年。他于1980年开发了第一个用于非线性问题的有限元（FEM）代码，此后在该领域发表了600多篇期刊论文和十几部专著。在数十年研究、使用和发展计算方法之后，他开始构想一种帮助他人更有效、系统、无缝地学习计算方法的方法。他得出结论，开发本系列丛书将是实现这一目标的最佳途径。

### 1.3 向量微积分

本系列丛书的第一卷涵盖了计算方法中两个最重要的基石：*《数与函数：理论、应用与Python代码》* [2]。第二卷涵盖了*《微积分：公式化、应用与Python代码》* [3]，它提供了强大的微分和积分工具。本卷专注于向量微积分，它提供了检查关键效应、提取标量或向量函数的重要特征以及揭示基本物理定律的数学描述的基本工具。这是通过使用各种微分运算和积分来实现的。

向量函数在其定义域内的任何一点都具有大小和方向。它描述了定义域上的一个场，通常被称为**向量场**。为了检查关键效应并提取关键特征，我们使用强大的微分和积分工具。根据导数的执行方式，我们可以确定给定场函数的**散度**、**旋度**和**梯度**，这些揭示了向量场的数学行为。通过以适当设计的方式进行积分，并结合积分域的几何特征，可以评估向量场的效应，例如，沿曲线或曲面所做的功，以及穿过曲线或曲面的通量。这些数学行为——散度、旋度和梯度——在由曲线或曲面围成的区域上的积分也可以被评估。这些曲线或曲面积分与相应区域积分之间的重要关系由格林、高斯、斯托克斯等人发现，现在被称为格林定理、斯托克斯定理和高斯公式。这些基础性发现是微积分的瑰宝，为现代计算方法奠定了基础。本书详细介绍了所有这些定理和公式。

本质上，向量微积分使用微分算子（散度、旋度和梯度）以及向量算子作为“搅拌”工具，积分算子作为总效应的总结工具。这些定理说明了这些效应是如何相互关联的。

与这些定理和公式相关的理论和概念将被详细阐述。将为各种类型的向量函数和区域引入或开发计算关键效应以及检验这些定理和公式的技术和Python代码。还将探讨这些定理和公式的技术和工具的应用。开发了用于检验和创建特殊向量场（如势场、无散场以及既是保守场又是无散场的场）的技术和工具。还将介绍无需微分即可近似函数的梯度、旋度和散度的技术，称为梯度平滑方法（GSMs），这补充了第一卷和第二卷中讨论的函数近似。

本书提供并使用了Python代码，允许读者在学习过程中进行实践和互动。这种互动方法使得更容易理解与这些定理和公式相关的理论、概念、公式化和技术。

通过大量的例子，建立了理论与现实世界工程问题之间的紧密联系。

本书的内容适用于各种学习方法，包括课堂教学、在线课程和自学。借助提供的Python代码，读者可以轻松观察理论是如何公式化的，以及如何以公式、数值结果和图形的形式获得解决方案。读者还可以通过试验代码甚至为相关问题开发自己的解决方案来加深理解。

本书采用Jupyter Notebook格式编写，允许在单个文档中无缝集成理论、公式化、编码和实时交互。这种格式提供了一个易于阅读、练习、实践和进一步探索的环境。

本书参考了作者在大学期间学习的文献，如参考文献[4-7]，而参考文献[8]则作为自学和研究的参考书。这些教科书中的一些例题也包含在本书中。在开发演示示例的代码时，同时使用了NumPy和SymPy。维基百科是一个宝贵的参考来源，与ChatGPT、Gemini和Bing的互动对一些代码的开发和本卷的准备做出了重大贡献。作者的研究经验、见解、新视角、理论、公式化、算法、技术和实用代码也整合到了本书中。因此，尽管向量微积分是一个经典主题，但本书以新颖的讨论和现代工具呈现，旨在为科学和工程中先进系统的分析和设计建立有效的计算方法的坚实基础。

本书提供了大量的例子；然而，向量微积分的应用非常广泛，所提供的例子和案例研究并非详尽无遗。

一般来说，除非另有说明，本书侧重于实函数。

### 1.4 谁可以阅读本书

本书是为有兴趣学习计算方法以解决科学、工程和自然现象问题的初学者编写的。目标读者包括高中生、大学生、研究生、研究人员以及任何STEM学科的专业人士。工程师和从业者也可能发现本书对于建立核心计算方法和概念的坚实基础很有用。

对于初学者，建议首先阅读或浏览本系列丛书的第一卷*《数与函数：理论、应用与Python代码》* [2]，然后是第二卷*《微积分：公式化、应用与Python代码》* [3]。

本书是为人类读者编写的。未经作者许可，不得用于训练或测试任何自动化系统。

### 1.5 本书中使用的代码

购买本书的读者可以直接联系作者 liugr100@gmail.com，以请求免费的Jupyter格式电子版书籍。

包含代码的笔记本格式（代码可能会更新），注册后可供学术使用。

**使用条件：** 以下条件适用于本书以及作者开发的代码在纸质版、电子版及任何其他媒体和格式中的使用：

- **用户责任：** 用户需自行承担使用任何部分代码和技术所带来的任何风险。
- **代码用途：** 代码主要用于演示概念，可能未针对效率或鲁棒性进行优化。许多代码未经第三方测试。
- **使用限制：** 本书和代码仅供个人使用。未经作者许可，不得重新分发。
- **无用户支持：** 不提供代码支持。
- **引用要求：** 使用本书、代码、想法和技术时，需进行适当的引用和致谢。

这些代码通常依赖于各种外部包和模块，其行为可能受 Python 版本及这些包版本的影响。如果代码未按预期运行，版本不匹配可能是原因。要进行故障排除，请检查所使用的包和模块的版本。您可以在 Jupyter Notebook 的代码单元格中验证版本。例如，要检查当前 Python 环境版本，您可以使用以下命令：

```
!python -V #! 用于执行外部命令
```

Python 3.9.16

```
!jupyter notebook --version
```

6.1.5

## 1.6 排查版本问题

如果遇到版本不匹配错误，您可以调整代码以匹配特定版本，或在系统上安装所需版本。使用错误信息进行网络搜索可能会提供潜在的解决方案或线索。此外，大型语言模型对于故障排除也很有帮助。

这是作者解决代码执行问题的首选方法。

## 1.7 学习 Python

本书不涵盖 Python 基础知识，因为网上有许多可用资源。感兴趣的读者可以参考文献 [1] 的第 2 章和第 3 章，以获取关于使用 Python 进行科学计算的简明概述。由于 Python 相对容易学习，您可以利用本书中的代码和示例，在学习技术主题的同时开始学习 Python。

## 1.8 外部模块或依赖项的使用

### 1.8.1 Jupyter notebooks 中的模块导入

章节中常用的模块在第一个代码单元格中导入，应在开始时执行。如果遇到名称错误（例如 `NameError: name 'sp' is not defined`），请返回章节开头执行该单元格，该单元格通常如下所示：

```
#常用外部模块位于文件夹 grbin 中的 commonImports 中
#将光标置于此单元格，按 Ctrl+Enter 导入依赖项。

import sys                        # 用于访问计算机系统
sys.path.append('../grbin/')      # 添加系统路径

from commonImports import *       # 从 '../grbin/' 导入依赖项
import grcodes as gr              # 导入作者的模块
importlib.reload(gr)              # 以防 grcodes 被修改

from continuum_mechanics import vector
from continuum_mechanics.solids import sym_grad, strain_stress
init Printing(use_unicode=True)  # 用于类似 LaTeX 的高质量打印

# 打印输出中的数字
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

上述单元格包含一个通用导入文件 `commonImports.py`，其中包含本书中所有常用模块，以避免重复导入冗长的外部模块并减少冗余：

```
# commonImports.py:
from __future__ import print_function
import numpy as np                    # 用于数值计算
import sympy as sp                    # 用于计算的 sympy 模块
import numpy.linalg as lg             # numpy 线性代数模块
import scipy.linalg as sg             # scipy 线性代数模块
import scipy.integrate as si
from scipy.stats import ortho_group
import importlib
import itertools
import inspect
import csv
import pandas as pd
import random
from IPython.display import display, Math

import autograd.numpy as anp          # 轻量封装的 numpy
from autograd import grad

from grcodes import drawArrow, plotfig, printM, printx # 常用函数

import math as ma
from sympy import sin, cos, tan, sinh, cosh, exp, log, symbols, lambdify
from sympy import pi, Matrix, sqrt, oo, integrate, diff,Derivative,latex
from sympy import MatrixSymbol,simplify,nsimplify,Function,init_printing
from sympy import factor, expand, nsimplify, Matrix, ordered, hessian
from sympy.plotting import plot as splt
init_printing(use_unicode=True) # 用于类似 LaTeX 的高质量打印格式

from matplotlib.ticker import MultipleLocator
import matplotlib.pyplot as plt       # 用于绘制图形
import matplotlib as mpl
from mpl_toolkits.mplot3d import Axes3D

#np.set_printoptions(formatter={'float': '{: 0.4f}'.format})
#np.set_printoptions(precision=8#, suppress=True)
#cmap = {'complex_kind': '{:>6.3f}'.format}
#cmap = {'complex_kind': '{:13.3f}'.rstrip('0').rstrip('.').format}
#with np.printoptions(suppress=True,formatter=cMap):
#    print(f"Eigenvalues of skew-sy. part of random matrix A:\n{e}")
```

**模块重载：** 虽然多次导入同一模块通常不会引起问题，但 Python 使用缓存，如果模块已加载，则会忽略后续导入。但是，如果您修改了导入的模块并希望这些更改反映在代码中，则需要重新加载模块。这可以使用 `importlib.reload()` 函数完成：

```
# grcodes 已作为 gr 导入，当 grcodes 被修改时重新加载它
importlib.reload(gr)    # 这也包含在第一个代码单元格中
```

要查看导入模块中的代码，只需取消注释以下内容即可（可能会产生较长的输出）：

```
import inspect
#source_code = inspect.getsource(gr)   # 查看 gr 模块中的所有内容
source_code = inspect.getsource(gr.curl_vf) # 查看 gr 中的任何函数
print(source_code)
```

```
def curl_vf(vf, X):
    '''计算给定向量函数 vf 在 Sympy 中关于 X 的旋度。
    适用于 2D 和 3D。
    '''
    if len(vf) == 2:
        return sp.diff(vf[1], X[0]) - sp.diff(vf[0], X[1])

    curl_f = sp.Matrix([sp.diff(vf[2], X[1]) - sp.diff(vf[1], X[2]),
                        sp.diff(vf[0], X[2]) - sp.diff(vf[2], X[0]),
                        sp.diff(vf[1], X[0]) - sp.diff(vf[0], X[1])])
    return curl_f
```

## 编辑代码：

- 您可以使用任何文本编辑器查看和修改代码。
- 或者，将代码复制到 Jupyter Notebook 中的单元格内并直接编辑。

**使用导入模块中的函数：** 要使用导入模块中的函数，通常使用点 (.) 将模块名与函数名组合。例如，如果您导入了一个名为 `gr` 的模块，其中包含一个名为 `printx` 的函数，您可以这样使用它：

```
x = 8
gr.printx('x')    # 当使用 gr. 时，printx() 来自 grcodes 模块
```

x = 8

## 1.9 使用 help()

**探索模块和对象：** 要在导入模块后访问有关模块或模块内对象的详细信息，可以使用 `help()` 函数。这是探索不同模块中可用功能和属性的有用方法。例如：

```
help(gr.gsm_polygon)
```

Help on function gsm_polygon in module grcodes:

```
gsm_polygon(f, X, nodes, p_out=True)
    计算给定标量函数 f (Sympy) 在由其节点定义的通用多边形区域上的平滑梯度。示例：
    nodes = np.array([[-1,-1], [ 1,-1], [ 1, 1], [-1, 1]]).
    返回：s_gradf - f 的平滑梯度。
           gradf - f 的精确梯度。
```

**代码注释：** 本书中的代码单元格包含注释以提供额外的解释。这些注释以井号 (#) 开头，放置在单元格的右侧，以尽量减少对代码的干扰，同时在需要时提供快速参考和指导。

## 参考文献

- [1] G.R. Liu, *Machine Learning with Python: Theory and Applications*, World Scientific, New Jersey, 2023.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [4] Y.C. Fan, *Advanced Mathematics*, 1979.
- [5] L.X. Yang and B.Y. Bi, *Analytic Mathematics Practices*, by Boris Demidovich, 2005.
- [6] S. Timoshenko and J.N. Goodier, *Theory of Elasticity*, 1970. 在线获取 http://books.google.com/books?id=yFISAAAAIAAJ&dq=theory+of+elasticity&ei=ICiKSsr3G4jwkQSbxMyPCg.
- [7] Z.L. Xu, *Elasticity*, Vol. 1 & 2, People's Publisher, China, 1979.
- [8] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.

## 第2章

## 预备知识：向量与算子

```python
# Import necessary dependences.
import sys
sys.path.append('../grbin/')
from commonImports import * # import dependences
import grcodes as gr # import own modules
importlib.reload(gr) # when grcodes is modified
np.set_printoptions(precision=4,suppress=True, # Digits in print-outs
formatter={'float_kind': '{:.4e}'.format})
```

在参考文献[1]中，我们讨论了标量函数的微分与积分，其中每个函数对给定的独立变量产生一个单一的标量值。本卷将探讨向量函数的微分与积分，其中函数本身是由多个分量函数组成的向量。向量函数描述了一个“场”；每个分量值和向量的方向随坐标变化，类似于标量函数的变化方式。这形成了一个定义域上的向量场，通常称为**向量场**。

请注意，我们并非仅仅单独处理每个分量函数，因为这样做与参考文献[1]中的讨论并无区别。相反，我们关注的是分量函数以有意义的方式相互作用的情况，正如在科学和工程中常见的向量场那样。

对向量函数的操作可以采取多种形式。例如，两个向量的乘法可以涉及点积、叉积、逐元素乘积或外积。根据所应用的导数类型，我们得到**散度**、**旋度**和**梯度**，它们分别揭示了向量函数的不同方面。除了计算面积和体积外，我们还关注向量场所做的功以及由此产生的通量。

这些效应通常依赖于路径和方向。本章介绍了将在本书中使用的各种向量函数操作。

本章参考了参考文献[2-4]中的教科书。维基百科是一个宝贵的资源，NumPy和SymPy也被用于开发演示示例的代码。与ChatGPT、Gemini和Bing的讨论在编码和准备本章时也有所帮助。

## 2.1 向量的表示

由于我们的目标是讨论向量场，因此最有效的方法是首先介绍与向量和向量操作相关的预备知识。我们不会深入探讨大量细节，但会列出本书中使用的主要公式和概念。更多信息，读者可以参考参考文献[4]中的第2章。在本书中，我们假设向量的每个分量通常是一个函数。即使分量是常数，也将其视为常数函数。向量既有大小也有方向，并且这些性质在定义域内变化。

在一般的$n$维正交坐标空间中，向量场$\mathbf{v}$表示为

$$\mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{bmatrix} = v_1 \mathbf{i}_1 + v_2 \mathbf{i}_2 + \cdots + v_n \mathbf{i}_n \qquad (2.1)$$

其中$v_i$是$\mathbf{v}$的第$i$个分量，$\mathbf{i}_i$是沿$x_i$轴的**标准单位向量**：

$$\mathbf{i}_1 = \begin{bmatrix} 1 \\ 0 \\ \vdots \\ 0 \end{bmatrix} ; \quad \mathbf{i}_2 = \begin{bmatrix} 0 \\ 1 \\ \vdots \\ 0 \end{bmatrix} ; \quad \cdots \quad \mathbf{i}_n = \begin{bmatrix} 0 \\ 0 \\ \vdots \\ 1 \end{bmatrix} \qquad (2.2)$$

三维（3D）坐标空间中的向量场$\mathbf{v}$通常在笛卡尔坐标$(x, y, z)$中更明确地表示，如图2.1(a)所示。

![](img/8b8f943276b1bc59714398e29e4a5e06_27_0.png)

在3D情况下，向量场**v**通常表示为

$$\mathbf{v} = \begin{bmatrix} v_x \\ v_y \\ v_z \end{bmatrix} = v_x \mathbf{i} + v_y \mathbf{j} + v_z \mathbf{k} \quad (2.3)$$

其中$v_x$、$v_y$和$v_z$是**v**的分量，通过将**v**正交投影到$x$、$y$和$z$轴上获得。向量**i**、**j**和**k**分别是沿$x$、$y$和$z$轴的三个单位向量，

$$\mathbf{i} = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} ; \quad \mathbf{j} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} ; \quad \mathbf{k} = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} \quad (2.4)$$

这些是3D空间的基向量。

在二维（2D）坐标空间中，向量**v**如图2.1(b)所示。它表示为

$$\mathbf{v} = \begin{bmatrix} v_x \\ v_y \end{bmatrix} = v_x \mathbf{i} + v_y \mathbf{j} \quad (2.5)$$

其基向量为

$$\mathbf{i} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} ; \quad \mathbf{j} = \begin{bmatrix} 0 \\ 1 \end{bmatrix} \quad (2.6)$$

本书遵循所有这些符号约定。

## 2.2 两个向量的点积：标量

两个长度相同为$n$的向量**u**和**v**的点积（或内积）定义为

> $$\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u} = \mathbf{u}^\top \mathbf{v} = \|\mathbf{u}\| \|\mathbf{v}\| \cos \theta = u_1 v_1 + u_2 v_2 + \cdots + u_n v_n$$

其中$\theta$是两个向量之间的夹角。点积的一个显著特点是它是两个向量对应分量乘积之和，结果是一个标量。点积是对称的；因此，两个向量的顺序无关紧要。

> 两个向量的点积结果是一个**标量**。两个平行向量的点积是这两个向量长度的标量积。如果它们方向相同，标量积为正；否则为负。

> 点积提供了关于两个向量如何对齐或相似的重要信息。它是衡量两个向量**相似性**的便捷方法。

点积无疑是最重要的算子之一，在计算方法中被广泛使用。许多计算机架构专门设计用于快速计算点积。

### 2.2.1 向量的范数：非负，平方根

向量的范数实际上是由向量自身的点积导出的：

> $$\|\mathbf{v}\| = \sqrt{\mathbf{v} \cdot \mathbf{v}} = \sqrt{v_1 v_1 + v_2 v_2 + \cdots + v_n v_n} = \sqrt{\sum_{i=1}^n v_i^2}$$

因此，它总是非负的。范数为零当且仅当**v**的所有分量都为零。当使用向量的分量计算其范数时，引入平方根有时会在操作中引起困难，例如在积分中。

### 2.2.2 两个向量的正交性：点积为零

两个向量的正交性也源于点积。假设**u**与**v**正交（垂直），它们之间的夹角将是$\pm 90^\circ$，

导致$\cos \theta = \cos(\pm 90^\circ) = 0$。因此我们有

$$\mathbf{u} \cdot \mathbf{v} = \|\mathbf{u}\| \|\mathbf{v}\| \times 0 = 0 \qquad (2.9)$$

这意味着：

> 两个正交向量的点积为零，这是一个经常被利用的有用性质。

让我们看一些例子：

```python
# Definition of variables and vectors in Sympy:

ux, uy, uz = sp.symbols('u_x, u_y, u_z', real=True) # define components
vx, vy, vz = sp.symbols('v_x, v_y, v_z', real=True)
u = sp.Matrix([ux, uy, uz]) # define column vectors
v = sp.Matrix([vx, vy, vz])

display(Math(f"\text{{Vector u = }}{latex(u)}"))
display(Math(f"\text{{Dot-product of u and v = }}{latex(u.dot(v))}"))
display(Math(f"\text{{Norm of vector u = }}{latex(u.norm())}"))
display(Math(f"\text{{Norm of vector u =}}{latex(sqrt(sum(u.T@u)))}"))
```

$$\text{向量 } \mathbf{u} = \begin{bmatrix} u_x \\ u_y \\ u_z \end{bmatrix}$$

$$\text{向量 } \mathbf{u} \text{ 和 } \mathbf{v} \text{ 的点积} = u_x v_x + u_y v_y + u_z v_z$$

$$\text{向量 } \mathbf{u} \text{ 的范数} = \sqrt{u_x^2 + u_y^2 + u_z^2}$$

$$\text{向量 } \mathbf{u} \text{ 的范数} = \sqrt{u_x^2 + u_y^2 + u_z^2}$$

### 2.2.3 示例：3D空间中相互正交的向量

考虑以下3D空间中的向量。检查它们的相互正交性：

$$\mathbf{v}_1 = \begin{bmatrix} 0 \\ -z \\ y \end{bmatrix} ; \quad \mathbf{v}_2 = \begin{bmatrix} 0 \\ y \\ z \end{bmatrix} ; \quad \mathbf{v}_3 = \begin{bmatrix} -y \\ 0 \\ x \end{bmatrix} ; \quad \mathbf{v}_4 = \begin{bmatrix} x \\ 0 \\ y \end{bmatrix} \qquad (2.10)$$

我们使用以下Python代码来完成：

## 2.3 两个向量的叉积：一个新向量

两个向量的叉积定义为 [4]

> $$\mathbf{w} = \mathbf{u} \times \mathbf{v} = \underbrace{(u_y v_z - u_z v_y)}_{w_x} \mathbf{i} + \underbrace{(u_z v_x - u_x v_z)}_{w_y} \mathbf{j} + \underbrace{(u_x v_y - u_y v_x)}_{w_z} \mathbf{k}$$
> $$= \begin{bmatrix} w_x \\ w_y \\ w_z \end{bmatrix} = \begin{bmatrix} u_y v_z - u_z v_y \\ u_z v_x - u_x v_z \\ u_x v_y - u_y v_x \end{bmatrix}$$
> (2.11)

请注意以下几点：

> 两个向量的叉积产生一个**向量**。这个新向量的模长代表由这两个向量构成的平行四边形的面积。新向量的方向垂直于这两个向量构成的平面，并遵循右手定则。因此，我们有 $\mathbf{u} \times \mathbf{v} = -\mathbf{v} \times \mathbf{u}$。

如果这两个向量 $\mathbf{u}$ 和 $\mathbf{v}$ 是二维的，它们的叉积就变成了一个标量 $c$：

> $$c = \mathbf{u} \times \mathbf{v} = u_x v_y - u_y v_x$$
> (2.12)

这个标量 $c$ 对应于三维情况下 $\mathbf{u} \times \mathbf{v}$ 的第三个分量。
叉积的一个显著特点是，结果的每个分量都是向量分量叉积的差。当我们在表达式中遇到这个特点时（本书中经常出现），它很可能源于叉积运算。

要计算三维中两个向量的叉积，我们只需使用以下代码：

```python
display(Math(f" \\text({{u×v = }}){latex(u.cross(v))}"))
print(f" Is u×v=-v×u? {u.cross(v)== -v.cross(u)}")
```

$$\mathbf{u} \times \mathbf{v} = \begin{bmatrix} u_y v_z - u_z v_y \\ -u_x v_z + u_z v_x \\ u_x v_y - u_y v_x \end{bmatrix}$$

$\mathbf{u} \times \mathbf{v} = -\mathbf{v} \times \mathbf{u}$ 吗？True

也可以使用 `gr.cross2v()`，它同时接受三维和二维向量：

```python
display(Math(f" \\text({{u×v = }}){latex(gr.cross2v(u, v))}"))
print(f" Is u×v=-v×u? {gr.cross2v(u,v)== -gr.cross2v(v,u)}")
```

$$\mathbf{u} \times \mathbf{v} = \begin{bmatrix} u_y v_z - u_z v_y \\ -u_x v_z + u_z v_x \\ u_x v_y - u_y v_x \end{bmatrix}$$

$\mathbf{u} \times \mathbf{v} = -\mathbf{v} \times \mathbf{u}$ 吗？True

```python
# 使用切片生成二维向量并计算它们的叉积：
display(Math(f" \\text({{2D: u×v = }}){latex(gr.cross2v(u[:2], v[:2]))}"))
```

二维：$\mathbf{u} \times \mathbf{v} = u_x v_y - u_y v_x$

两个向量的内积产生一个标量，如上一节所述。相比之下，两个向量的外积产生一个矩阵。它在线性代数中有应用，特别是在矩阵运算中。在本书中，我们用它来生成雅可比矩阵，该矩阵将用于研究向量场。以下是其一般定义 [4]。

设两个向量 $\mathbf{u} \in \mathbb{R}^m$ 和 $\mathbf{v} \in \mathbb{R}^n$ 为

$$\mathbf{u} = \begin{bmatrix} u_1 \\ u_2 \\ \vdots \\ u_m \end{bmatrix} ; \quad \mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{bmatrix} \qquad (2.13)$$

外积 $\mathbf{u} \otimes \mathbf{v}$ 成为 $\mathbb{R}^{m \times n}$ 中的一个矩阵：

$$\mathbf{A} = \mathbf{u} \otimes \mathbf{v} = \begin{bmatrix} u_1 \\ u_2 \\ \vdots \\ u_m \end{bmatrix} \begin{bmatrix} v_1 & v_2 & \cdots & v_n \end{bmatrix} = \begin{bmatrix} u_1v_1 & u_1v_2 & \cdots & u_1v_n \\ u_2v_1 & u_2v_2 & \cdots & u_2v_n \\ \vdots & \vdots & \ddots & \vdots \\ u_mv_1 & u_mv_2 & \cdots & u_mv_n \end{bmatrix} \quad (2.14)$$

$\mathbf{A}$ 中的第 $(i, j)$ 个元素是 $u_i v_j$。外积等价于矩阵乘法 $\mathbf{u}\mathbf{v}^\top$。因此，$\mathbf{u}$ 和 $\mathbf{v}$ 的形状对于此运算总是兼容的。这种类型的矩阵被称为**秩一矩阵**，因为它本质上只有一个独立的行或列。

让我们看几个例子：

```python
# 示例：三维中的外积：
u0v = u@v.T
display(Math(f"\\text{{Outer-product in 3D, u\\otimes v = }}{latex(u0v)}"))
```

三维中的外积，$\mathbf{u} \otimes \mathbf{v} = \begin{bmatrix} u_x v_x & u_x v_y & u_x v_z \\ u_y v_x & u_y v_y & u_y v_z \\ u_z v_x & u_z v_y & u_z v_z \end{bmatrix}$

```python
# 示例：二维向量与三维向量的外积：
u0v = u[:2,0]@v.T
display(Math(f"\\text{{Outer-product of u in 2D and v in 3D, u\\otimes v = }}{latex(u0v)}"))
```

二维向量 $\mathbf{u}$ 与三维向量 $\mathbf{v}$ 的外积，$\mathbf{u} \otimes \mathbf{v} = \begin{bmatrix} u_x v_x & u_x v_y & u_x v_z \\ u_y v_x & u_y v_y & u_y v_z \end{bmatrix}$

## 2.4 旋转矩阵，改变方向

考虑一个二维向量 $\mathbf{v}$ 被旋转 $\theta$ 角（逆时针为正），新向量 $\mathbf{v}'$ 通过以下公式计算

$$\mathbf{v}' = \mathbf{R}\mathbf{v} \quad (2.15)$$

其中 $\mathbf{R}$ 是旋转矩阵，由下式给出

$$\mathbf{R} = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \quad (2.16)$$

如果 $\theta = \pm 90^\circ$，$\mathbf{v}'$ 将与 $\mathbf{v}$ 正交。这是生成与给定向量正交的向量的一种快速方法。以下是一个示例：

```python
def rotationR(θ):
    '''创建一个二维的sympy旋转矩阵。
    输入 θ：旋转角度，符号变量。
    返回：形状为 (2,2) 的旋转矩阵 R'''
    R = sp.Matrix([[ sp.cos(θ), -sp.sin(θ)],
                   [ sp.sin(θ),  sp.cos(θ)]])
    return R
```

```python
def np_R(θ):
    '''创建一个二维的numpy旋转矩阵。
    输入 θ：角度，旋转角度。
    返回：形状为 (2,2) 的旋转矩阵 R'''
    R = np.array([[np.cos(np.deg2rad(θ)), -np.sin(np.deg2rad(θ))],
                  [np.sin(np.deg2rad(θ)),  np.cos(np.deg2rad(θ))]])
    return R
```

```python
θ = symbols('θ', real=True)                # 定义一个角度变量
vx, vy = symbols('v_x, v_y ', real=True)   # 定义分量
v = sp.Matrix([vx, vy])                    # 定义列向量

#R=Matrix([[cos(θ),-sin(θ)],[sin(θ),cos(θ)]])  # 定义旋转矩阵

vp = gr.rotationR(θ)@v                     # 直接使用 rotationR()
v90 = vp.subs(θ, sp.pi/2)
v90dot_v = (vp.dot(v)).subs(θ, sp.pi/2)    # 点积
display(Math(f" \\text{{Vector v = }}{latex(v)}"))
display(Math(f" \\text{{v rotated by $90^\circ$ = }}{latex(v90)}"))
print(f" Is v90 orthogonal to v? {v90dot_v==0}")  # 检查正交性
```

向量 $\mathbf{v} = \begin{bmatrix} v_x \\ v_y \end{bmatrix}$

$\mathbf{v}$ 旋转 $90^\circ$ 后 = $\begin{bmatrix} -v_y \\ v_x \end{bmatrix}$

v90 与 v 正交吗？True

如二维向量所示，当一个向量被旋转 ($90^\circ$) 时，其分量会交换，并且第一个分量的符号会改变。这是推导公式时一个有用的事实。

## 2.5 梯度算子：一个向量

梯度算子 $\nabla$ 被视为一个向量，具有以下形式：

$$\nabla \equiv \begin{bmatrix} \frac{\partial}{\partial x} \\ \frac{\partial}{\partial y} \\ \frac{\partial}{\partial z} \end{bmatrix} \quad (2.17)$$

它的分量是微分算子（不是数字或函数）。标量函数 $u$ 的梯度变为

$$\nabla u = \begin{bmatrix} \frac{\partial u}{\partial x} \\ \frac{\partial u}{\partial y} \\ \frac{\partial u}{\partial z} \end{bmatrix} \quad (2.18)$$

我们注意到以下几点：

> 标量函数的梯度变成一个（函数）向量。

## 2.6 向量的散度：一个标量

点积 $\nabla \cdot \mathbf{v}$ 变成一个标量函数，称为 $\mathbf{v}$ 的散度，记为 $\text{div}; \mathbf{v}$：

$$\text{div } \mathbf{v} \equiv \nabla \cdot \mathbf{v} = \frac{\partial v_x}{\partial x} + \frac{\partial v_y}{\partial y} + \frac{\partial v_z}{\partial z} \quad (2.19)$$

> 向量的散度 $\nabla \cdot \mathbf{v}$ 变成一个标量函数。它量化了向量场在场中发散（从某点扩散出去或汇聚到某点）的程度。因此，它与基于物理守恒定律的特定物理问题中，向量场在某点的源或汇的强度有关。

对于二维情况，$\mathbf{v}$ 的散度变为

$$\text{div } \mathbf{v} \equiv \nabla \cdot \mathbf{v} = \frac{\partial v_x}{\partial x} + \frac{\partial v_y}{\partial y} \quad (2.20)$$

由于向量的散度在定义域内的任何点都是一个标量，它代表了该点向量的一个标量属性。因此，它的值不应依赖于用于描述它的坐标系。这个属性在计算方法中进行坐标变换时通常很有用，尽管我们不会在本书中使用它。

## 2.7 三维空间中向量的旋度：一个新的向量

考虑一个向量 **v**。三维空间中 **v** 的旋度定义为 ∇ 与 **v** 的叉积：

$$\nabla \times \mathbf{v} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ v_x & v_y & v_z \end{vmatrix} = \begin{bmatrix} \frac{\partial v_z}{\partial y} - \frac{\partial v_y}{\partial z} \\ \frac{\partial v_x}{\partial z} - \frac{\partial v_z}{\partial x} \\ \frac{\partial v_y}{\partial x} - \frac{\partial v_x}{\partial y} \end{bmatrix}$$ (2.21)

我们注意到以下几点：

> 旋度 **v** 是一个向量。它度量了向量场中某一点处**环流率**相对于 *x*、*y* 和 *z* 轴的分量。其显著特征是每个分量都是交叉偏导数的差，这是叉积运算的结果。

### 2.7.1 二维空间中向量的旋度：标量

考虑二维空间（具体为 *x*–*y* 平面）中的一个向量 **v**。**v** 的旋度定义为

$$\text{curl}_z \mathbf{v} = \frac{\partial v_y}{\partial x} - \frac{\partial v_x}{\partial y}$$ (2.22)

这得到一个标量值，即三维旋度的 *z* 分量，记为 $\text{curl}_z \mathbf{v}$。

类似地，对于其他二维平面，我们有

$$\text{curl}_y \mathbf{v} = \frac{\partial v_x}{\partial z} - \frac{\partial v_z}{\partial x}$$
$$\text{curl}_x \mathbf{v} = \frac{\partial v_z}{\partial y} - \frac{\partial v_y}{\partial z}$$ (2.23)

这些也都是标量。

### 2.7.2 示例：旋度的物理意义

为了更好地理解旋度究竟是什么，让我们考虑一个在 *x*–*y* 平面内以角速度 $\omega_z$ 逆时针旋转的粒子，如图 2.2 所示。根据简单的几何知识，我们知道位于 (*x*, *y*, 0) 的粒子应具有线速度 $v = r\omega_z$，并且它应保持在 *x*–*y* 平面内。

![](img/8b8f943276b1bc59714398e29e4a5e06_36_0.png)

为了在三维空间中对粒子进行系统分析，我们可以使用向量计算，这将导出以下结果。首先，定义粒子的位置向量 **r**：

$$\mathbf{r} = [x \ y \ 0]^\top \qquad (2.24)$$

接下来，定义角速度向量：

$$\omega = [0 \ 0 \ \omega_z]^\top \qquad (2.25)$$

其中 $\omega_z$ 是关于 $z$ 轴的角速度。

现在，计算向量 $\omega$ 和 $\mathbf{r}$ 之间的叉积，得到速度向量 $\mathbf{v}$：

$$\mathbf{v} = \omega \times \mathbf{r} = [-y\omega_z \ x\omega_z \ 0]^\top \qquad (2.26)$$

让我们使用公式 (2.21) 计算速度向量 $\mathbf{v}$ 的旋度，得到：

$$\text{curl } \mathbf{v} = \begin{bmatrix} \frac{\partial v_z}{\partial y} - \frac{\partial v_y}{\partial z} \\ \frac{\partial v_x}{\partial z} - \frac{\partial v_z}{\partial x} \\ \frac{\partial v_y}{\partial x} - \frac{\partial v_x}{\partial y} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 2\omega_z \end{bmatrix} \qquad (2.27)$$

很明显，一个在 $x$-$y$ 平面内绕 $z$ 轴旋转的粒子的速度向量 $\mathbf{v}$ 的旋度是其角速度的两倍。它捕捉了粒子速度向量的角向或旋转特性。实现此计算的 Python 代码片段如下：

```python
x, y, z = symbols('x, y, z', real=True)          # define variables
X = sp.Matrix([x, y, z])                          # coordinate vector
r = sp.Matrix([x, y, z])

ωz = symbols('ω_z', real=True)                    # angular velocity about z-axis
ω  = sp.Matrix([0, 0, ωz])                        # vector function

v = ω.cross(r)                                    # cross-product
curl_v = gr.curl_vf(v, X)                         # The curl of a vector function

display(Math(f" \text{{Velocity v =}}{latex(v)};\;\;\;\n             \text{{Curl of v =}}{latex(curl_v)}"))
```

速度 $\mathbf{v} = \begin{bmatrix} -y\omega_z \\ x\omega_z \\ 0 \end{bmatrix}$ ; $\mathbf{v}$ 的旋度 = $\begin{bmatrix} 0 \\ 0 \\ 2\omega_z \end{bmatrix}$

如果我们计算旋转粒子速度向量的散度，将得到以下结果：

```python
div_v  = gr.div_vf(v, X)                          # Divergence of a vector function
display(Math(f" \text{{Divergence of v =}}{latex(div_v)}"))
```

$\mathbf{v}$ 的散度 = 0

我们得到了零。这是因为粒子绕 $z$ 轴旋转，不会从原点发散出去。

读者可以花时间研究这个例子，以便很好地理解叉积、旋度和散度的概念。我们鼓励读者对绕 $x$ 轴旋转的粒子进行同样的分析，并注意方向问题。

有了这些初步的概念和公式，我们应该能够轻松地研究向量场。唯一需要注意的是，向量的每个分量现在都是坐标的函数，因此可以进行微分和积分运算。

让我们看一些涉及各种算子的例子。

## 2.8 示例：梯度、散度和旋度算子

以下代码演示了所有这些操作：

```python
x, y, z = symbols('x, y, z', real=True) # define variables
X = sp.Matrix([x, y, z]) # coordinate vector

u = Function('u', real=True)(x, y, z) # scalar function

vx = Function('v_x', real=True)(x, y, z)
vy = Function('v_y', real=True)(x, y, z)
vz = Function('v_z', real=True)(x, y, z)
v = sp.Matrix([vx, vy, vz]) # vector function

grad_u = gr.grad_f(u, X) # Gradient of a scalar function
div_v = gr.div_vf(v, X) # Divergence of a vector function
curl_v = gr.curl_vf(v, X) # The curl of a vector function

display(Math(f"\text{{Gradient of u =}}{latex(grad_u)}"))
display(Math(f"\text{{Divergence of v =}}{latex(div_v)}"))
display(Math(f"\text{{Curl of v =}}{latex(curl_v)}"))
```

u 的梯度 = \begin{bmatrix} \frac{\partial}{\partial x}u(x, y, z) \\ \frac{\partial}{\partial y}u(x, y, z) \\ \frac{\partial}{\partial z}u(x, y, z) \end{bmatrix}

v 的散度 = \frac{\partial}{\partial x}v_x(x, y, z) + \frac{\partial}{\partial y}v_y(x, y, z) + \frac{\partial}{\partial z}v_z(x, y, z)

v 的旋度 = \begin{bmatrix} -\frac{\partial}{\partial z}v_y(x, y, z) + \frac{\partial}{\partial y}v_z(x, y, z) \\ \frac{\partial}{\partial z}v_x(x, y, z) - \frac{\partial}{\partial x}v_z(x, y, z) \\ -\frac{\partial}{\partial y}v_x(x, y, z) + \frac{\partial}{\partial x}v_y(x, y, z) \end{bmatrix}

## 2.9 示例：标量函数梯度的旋度

如前所述，标量函数的梯度是一个向量。因此，研究标量函数梯度的旋度是很有趣的：

```python
curl_grad_u = gr.curl_vf(grad_u, X) # curl of gradient of a function
curl_grad_u
```

\begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}

我们得到了向量微积分中广泛使用的恒等式：

$$\nabla \times \nabla u = \mathbf{0} \quad (2.28)$$

> 任何标量函数梯度的旋度都是零向量。换句话说，**梯度场**（一种分量来自标量函数导数的特殊场）是无旋的。

因此，梯度场也被称为无旋场。

## 2.10 示例：拉普拉斯算子——梯度的散度

```python
gr.div_vf(grad_u, X) # divergence of the gradient of a function
```

$$\frac{\partial^2}{\partial x^2}u(x,y,z) + \frac{\partial^2}{\partial y^2}u(x,y,z) + \frac{\partial^2}{\partial z^2}u(x,y,z)$$

这就是著名的拉普拉斯算子 $\nabla^2 \equiv \nabla \cdot \nabla = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}$ 作用于标量函数，它将许多物理问题（如热源）的源项与温度场（参考文献 [5] 第 14 章）、应力场的体力 [4] 以及电荷密度与电场联系起来。

## 2.11 示例：向量函数旋度的散度

如前所述，向量函数的旋度是一个向量。因此，研究旋度的散度是很有趣的：

```python
curl_v = gr.curl_vf(v, X) # The curl of the vector function
# should produce a vector function
gr.div_vf(curl_v, X) # The divergence of the curl of a vector function
# should produce a scalar
```

0

我们得到了另一个广泛使用的微积分恒等式：

$$\nabla \cdot \nabla \times \mathbf{v} = 0$$ (2.29)

> 任何向量函数旋度的散度都为零。换句话说，螺线管场或旋量场（一种分量来自向量函数旋度的特殊场）是无散的。

螺线管场也被称为不可压缩场，因为其在任何方向上的散度均为零，这意味着体积没有变化。

这些恒等式在标量函数和向量函数的推导中非常有用。

## 2.12 向量函数的梯度

向量函数的散度产生一个标量，而向量函数的旋度产生一个向量。如果将梯度算子应用于向量，我们会得到什么？答案是一个矩阵。

### 2.12.1 定义

考虑一个在三维笛卡尔坐标系中定义的通用可微向量场，它由三个标量函数组成的向量定义：

$$\mathbf{v}(\mathbf{x}) = v_x(\mathbf{x})\mathbf{i} + v_y(\mathbf{x})\mathbf{j} + v_z(\mathbf{x})\mathbf{k} = \begin{bmatrix} v_x(\mathbf{x}) \\ v_y(\mathbf{x}) \\ v_z(\mathbf{x}) \end{bmatrix} \quad (2.30)$$

其中 $v_i(\mathbf{x})$ ($i = x, y, z$) 是向量函数 $\mathbf{v}(\mathbf{x})$ 的分量。该向量函数在其定义域内创建了一个向量场。每个分量函数都是坐标的函数，并且可以进行偏微分。因此，向量函数的梯度是通过 $\nabla$ 和 $\mathbf{v}(\mathbf{x})$ 的**外积**来定义的，这样所有这些分量函数都可以被偏微分：

$$\nabla \mathbf{v}(\mathbf{x}) := \underbrace{\begin{bmatrix} \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \end{bmatrix}}_{\nabla} \otimes \underbrace{\begin{bmatrix} v_x(\mathbf{x}) \\ v_y(\mathbf{x}) \\ v_z(\mathbf{x}) \end{bmatrix}}_{\mathbf{v}(\mathbf{x})}$$
$$= \begin{bmatrix} \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \end{bmatrix} \begin{bmatrix} v_x(\mathbf{x}) & v_y(\mathbf{x}) & v_z(\mathbf{x}) \end{bmatrix} \quad (2.31)$$
$$= \begin{bmatrix} \frac{\partial}{\partial x}v_x(\mathbf{x}) & \frac{\partial}{\partial x}v_y(\mathbf{x}) & \frac{\partial}{\partial x}v_z(\mathbf{x}) \\ \frac{\partial}{\partial y}v_x(\mathbf{x}) & \frac{\partial}{\partial y}v_y(\mathbf{x}) & \frac{\partial}{\partial y}v_z(\mathbf{x}) \\ \frac{\partial}{\partial z}v_x(\mathbf{x}) & \frac{\partial}{\partial z}v_y(\mathbf{x}) & \frac{\partial}{\partial z}v_z(\mathbf{x}) \end{bmatrix}$$

这导致了一个（函数）矩阵。对于给定的向量函数，可以使用以下代码生成它：

```python
g_vf = gr.grad_vf(v, X)
display(Math(f" \\text{{Gradient of vector function v}}={latex(g_vf)}"))
```

Gradient of vector function v = \begin{bmatrix} \frac{\partial}{\partial x} v_x(x, y, z) & \frac{\partial}{\partial x} v_y(x, y, z) & \frac{\partial}{\partial x} v_z(x, y, z) \\ \frac{\partial}{\partial y} v_x(x, y, z) & \frac{\partial}{\partial y} v_y(x, y, z) & \frac{\partial}{\partial y} v_z(x, y, z) \\ \frac{\partial}{\partial z} v_x(x, y, z) & \frac{\partial}{\partial z} v_y(x, y, z) & \frac{\partial}{\partial z} v_z(x, y, z) \end{bmatrix}

### 2.12.2 Python 示例

让我们计算一个向量函数的梯度，假设每个分量函数都是可微的，例如以下给出的向量函数：

```python
vf = Matrix([y*sp.sin(x), z*sp.sin(y), x*sp.cos(z)])
display(Math(f" \\text{{Example vector function = }}{latex(vf)}"))
```

Example vector function = \begin{bmatrix} y \sin(x) \\ z \sin(y) \\ x \cos(z) \end{bmatrix}

```python
# The gradient of the vector function:
g_vf = gr.grad_vf(vf, X)    # produces 3 column vectors of 3 functions
display(Math(f" \\text{{Gradient of a vector function=}}{latex(g_vf)}"))
```

Gradient of a vector function = \begin{bmatrix} y \cos(x) & 0 & \cos(z) \\ \sin(x) & z \cos(y) & 0 \\ 0 & \sin(y) & -x \sin(z) \end{bmatrix}

它是一个 $3 \times 3$ 矩阵。这是因为我们有三个分量函数，而每个函数的梯度都是一个向量。这三个向量构成了一个矩阵。

### 2.12.3 雅可比矩阵

矩阵计算是一个庞大的主题，值得单独成书。这里，我们只介绍本书中将频繁使用的一种矩阵：**雅可比矩阵**。它是计算方法中最常用的矩阵之一。

对于向量场 $\mathbf{v}(\mathbf{x}) = [v_x(x, y, z); v_y(x, y, z); v_z(x, y, z)]^\top$，在点 $\mathbf{x}_0 = (x_0, y_0, z_0)$ 处的雅可比矩阵 $\mathbf{J}$ 定义为

$$\mathbf{J}(\mathbf{x}_0) = \begin{bmatrix} \frac{\partial v_x}{\partial x} & \frac{\partial v_x}{\partial y} & \frac{\partial v_x}{\partial z} \\ \frac{\partial v_y}{\partial x} & \frac{\partial v_y}{\partial y} & \frac{\partial v_y}{\partial z} \\ \frac{\partial v_z}{\partial x} & \frac{\partial v_z}{\partial y} & \frac{\partial v_z}{\partial z} \end{bmatrix}_{\mathbf{x}_0} \quad (2.32)$$

显然，雅可比矩阵是向量函数梯度的转置。因此，对于给定的向量场，我们可以使用 `gr.grad_vf()` 来生成它。我们将在后面的章节中频繁这样做。

雅可比矩阵包含了向量场每个分量函数的偏导数。因此，它整体上提供了关于向量场在该点附近如何变化的见解。对于给定的向量函数，可以形成方程 (2.32)，然后用于计算 $\mathbf{J}$ 在感兴趣点 $\mathbf{x}_0$ 处的特征值。这些特征值揭示了向量场在该点的以下性质：

- 如果特征值是实数且为正，则向量场从该点流出。它是排斥性的。
- 如果它们是实数且为负，则向量场流入该点。它是吸引性的。
- 如果特征值是实数且符号相反，则向量场在某些方向上流入该点，在其他方向上流出。该点是一个鞍点 [1]。
- 如果场中某点的特征值是复数值，则该点是一个螺旋点。
- 如果所有特征值都为零，这意味着该点既不是鞍点、吸引点，也不是排斥点或螺旋点。仅从雅可比矩阵无法确定向量场在该点附近的行为。可能需要进行非线性分析。

对于二维向量场，在点 $\mathbf{x}_0 = (x_0, y_0)$ 处的雅可比矩阵 $\mathbf{J}$ 变为

$$\mathbf{J}(\mathbf{x}_0) = \begin{bmatrix} \frac{\partial v_x}{\partial x} & \frac{\partial v_x}{\partial y} \\ \frac{\partial v_y}{\partial x} & \frac{\partial v_y}{\partial y} \end{bmatrix}_{\mathbf{x}_0} \quad (2.33)$$

雅可比矩阵将在后续章节中频繁用于检查向量场。请注意，对于上述分析，可以简单地使用向量函数的梯度矩阵，因为矩阵的转置不影响矩阵的特征值。

## 2.13 结语

本章简要介绍了本书将使用的一些最基本的向量算子。值得注意的是，点积产生标量，叉积产生向量，外积产生矩阵。这个简单的事实表明，数学除了有用之外，还可以是有趣的。

向量的另一个乘积是所谓的**逐元素乘积**，意味着两个向量中的每个元素分别相乘。它产生一个向量。向量中元素的和就是点积。它是 Python 中的标准操作之一，在计算中经常使用，包括机器学习 [6]。它在 NumPy 中使用得更频繁。

**点积**、**叉积**、**外积**、**散度**、**旋度**、**梯度**和**雅可比矩阵**是我们用于操作和检查向量场的基本工具。

下一章将讨论向量函数的曲线积分，并介绍如何将向量函数转换为标量函数，并沿给定曲线进行积分，最终得到一个标量数。

## 参考文献

- [1] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [2] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [3] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [5] G.R. Liu and T.T. Nguyen, *Smoothed Finite Element Methods*, Taylor and Francis Group, New York, 2010.
- [6] G.R. Liu, *Machine Learning with Python: Theory and Applications*, World Scientific, New Jersey, 2023.

## 第三章

## 沿曲线的向量场积分

```python
# 将光标置于此单元格，按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 添加系统路径

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载

init_printing(use_unicode=True) # 用于类似 Latex 的高质量打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

本章首先介绍本书中将频繁使用的一些典型向量场。将展示通过沿曲线积分来检查和提取这些场特征的技术和 Python 代码。我们考虑两种重要情况：向量场沿曲线的作用，称为**做功**；以及穿过定义在域内的曲线的作用，称为**通量**。这两种情况在科学和工程应用中都具有重要意义。

本章的撰写参考了文献 [1–3] 中的教科书。维基百科页面，特别是关于积分 (https://en.wikipedia.org/wiki/Integral) 的页面，是宝贵的补充参考。

演示示例的代码开发同时使用了 NumPy 和 SymPy。与 ChatGPT、Gemini 和 Bing 的讨论也极大地帮助了编码和本章的准备工作。

## 3.1 向量函数

考虑一个在三维笛卡尔坐标空间中定义的向量场，它由三个标量函数组成的向量表示：

$$\mathbf{f}(\mathbf{x}) = f_x(\mathbf{x})\mathbf{i} + f_y(\mathbf{x})\mathbf{j} + f_z(\mathbf{x})\mathbf{k} = \begin{bmatrix} f_x(\mathbf{x}) \\ f_y(\mathbf{x}) \\ f_z(\mathbf{x}) \end{bmatrix} \quad (3.1)$$

其中 $\mathbf{i}$、$\mathbf{j}$ 和 $\mathbf{k}$ 分别是 $x$、$y$ 和 $z$ 轴上的单位基向量，$f_i(\mathbf{x})$；$(i = x, y, z)$ 是向量函数 $\mathbf{f}(\mathbf{x})$ 的分量，其中 $\mathbf{x} = (x, y, z)$。对于二维问题，我们只需去掉所有与 $z$ 轴相关的内容。

所有向量和矩阵都用粗体书写，包括坐标向量。当说一个向量场具有某种性质（如可微性或可积性）时，意味着其每一个分量函数都具有该性质。该向量函数在其所有分量函数都有定义的域 $\mathcal{D}$ 中创建了一个向量场。每个分量函数通常是多个坐标的函数。

这里，我们使用通用名称 $\mathbf{f}$ 表示向量场。根据向量场的特征，我们可能会给它不同的命名。例如，对于力场，我们可能使用 $\mathbf{F}$；对于速度场，我们可能使用 $\mathbf{V}$，依此类推。

让我们从位置场（记为 $\mathbf{r}$）开始，介绍一些有用的向量场。

### 3.1.1 位置向量场

在笛卡尔坐标系中定义的域 $\mathcal{D}$ 中的位置向量场表示为

$$\mathbf{r}(x, y) = \begin{bmatrix} r_x \\ r_y \end{bmatrix} = x\mathbf{i} + y\mathbf{j} = \begin{bmatrix} x \\ y \end{bmatrix} \quad \text{二维情况}$$
$$\mathbf{r}(x, y, z) = \begin{bmatrix} r_x \\ r_y \\ r_z \end{bmatrix} = x\mathbf{i} + y\mathbf{j} + z\mathbf{k} = \begin{bmatrix} x \\ y \\ z \end{bmatrix} \quad \text{三维情况} \quad (3.2)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_47_0.png)

**图 3.1.** 在 (a) 二维和 (b) 三维笛卡尔坐标系中定义的位置向量，辐射中心设在原点。位置向量也可以用极坐标（二维）和球坐标（三维）系表示。

这些向量如图 3.1 所示。在三维情况下，分量函数非常简单：$r_x(x, y, z) = x$，$r_y(x, y, z) = y$，$r_z(x, y, z) = z$。位置向量场定义了三维空间中点 $(x, y, z)$ 的位置，如图 3.1 所示。对于二维情况，我们只需去掉所有与 $z$ 相关的内容。

向量 $\mathbf{r}$ 也简称为**位置场**。当 $\mathbf{r}$ 的参考点设在笛卡尔坐标系的原点 $(0, 0, 0)$ 时，位置向量 $\mathbf{r}$ 与坐标向量 $\mathbf{x}$ 相同。位置向量的长度（其端点在 $(x, y, z)$）是其范数：

$$|\mathbf{r}(x, y, z)| = \sqrt{x^2 + y^2 + z^2} = r \qquad (3.3)$$

注意 $\mathbf{r}$ 是向量，而 $r$ 是标量（径向坐标）。由于位置向量从其中心向外辐射，它也是一个**径向场**。请注意，位置向量的参考点（或辐射中心）不一定在 $(0, 0, 0)$。我们通常选择一个便于运算的参考点。

### 3.1.2 绘制向量场的 Python 代码

让我们编写一个 Python 函数来绘制向量场，该函数将被多次使用（读者现在可以跳过阅读，如果在使用时遇到问题，可以稍后返回查看）：

```python
def plotField(a, b, fx, fy, *p_name, scale=10):
    '''
    使用给定的两个分量 numpy 函数 f=(fx, fy) 在域 [-a, a]x[-b, b] 中绘制向量场
    p_name: 保存绘图到文件时的文件名（字符串）。
    scale: 用于调整箭头大小。
    '''
    dx = a/10.; dy = b/10.

    X = np.arange(-a, a+dx, dx)
    Y = np.arange(-b, b+dy, dy)
    X, Y = np.meshgrid(X, Y)

    plt.figure(); plt.ioff()
    mag = np.sqrt(X**2 + Y**2)                    # 大小
    plt.quiver(X, Y, fx(X,Y), fy(X,Y), mag, scale=scale, cmap=cm.jet)

    # 在场中绘制一条圆形曲线：
    θ = np.linspace(0, 2*np.pi, 200)
    r_circle = 0.9*a
    plt.plot(r_circle*np.cos(θ), r_circle*np.sin(θ))

    # 曲线上的箭头，法向 n 和切向 t 方向：
    α = 0.3; n = np.pi/6
    nx_a = r_circle*np.cos(n); ny_a = r_circle*np.sin(n)
    nx_b = α*nx_a;            ny_b = α*ny_a
    plt.arrow(nx_a, ny_a, nx_b, ny_b, width=0.004, lw=2, color='r')
    plt.text(nx_a+nx_b,.8*(ny_a+ny_b),r'$\mathbf{n}$',c='r',fontsize=10)

    tx_b, ty_b = gr.np_R(90)@np.array([nx_b, ny_b]) # 旋转 n 得到 t
    plt.arrow(nx_a, ny_a, tx_b, ty_b, width=0.004, lw=2, color='r')
    plt.text(1.1*(nx_a+tx_b),ny_a+ty_b,r'$\mathbf{t}$',c='r',fontsize=10)

    plt.axis('equal')  #plt.colorbar()
    plt.savefig('imagesVC/'+p_name[0]+'.png', dpi=500)   # 保存到文件
    return plt
```

让我们绘制公式 (3.2) 中定义的二维位置场：

```python
from matplotlib import cm                    # 绘图所需
plt.rcParams.update({'font.size': 8})
plt.rcParams['figure.dpi'] = 500
a, b = 1., 1.                                # 绘图域 [-a, a]x[-b, b]

fx = lambda x, y: x + y*0   # 位置场作为 x 和 y 的函数
fy = lambda x, y: x*0 + y   # 使用 0，使 f 同时包含 x,y 变量

plt = plotField(a, b, fx, fy, 'positionField')  # 绘图文件名（字符串）
# fig, ax = plt.gca().figure, plt.gca()    # 如需修改
#plt.show()
```

![](img/8b8f943276b1bc59714398e29e4a5e06_49_0.png)

图 3.2. 从中心向外辐射的位置向量场。

位置向量场最显著的特征是它从中心向外辐射，如图 3.2 所示。因此，在整个域中没有环流。

我们还在场中绘制了一条圆形曲线。曲线上某点的单位法向量 **n** 和切向量 **t** 也已显示。可以看出，场向量与 **n** 方向相同。场向量在圆的切向方向上的分量为零。

让我们计算位置场的旋度及其散度：

```python
x, y = symbols('x, y ', real=True)           # 定义变量
X = sp.Matrix([x, y])                        # 二维坐标向量
r = sp.Matrix([x, y])                        # 二维位置向量

display(Math(f" \text{{位置向量的旋度 = }}\n               {{latex(gr.curl_vf(r, X))}}"))
display(Math(f" \text{{位置向量的散度 = }}\n               {{latex(gr.div_vf(r, X))}}"))
```

位置向量的旋度 = 0
位置向量的散度 = 2

发现位置向量的旋度为零。这是预期的，因为位置（径向）向量在任何以 (0, 0) 为中心的圆的切向方向上都没有环流。

另一方面，位置向量的散度是常数 2。这意味着位置向量场正在从在径向方向上，场中任意一点的变化率为2。这也意味着，如果该场存在，则场中每一点都必须有源，以确保物理守恒定律成立。

现在让我们检查其在公式(2.33)中定义的雅可比矩阵。我们将使用梯度来生成雅可比矩阵（带转置）：

```python
J = gr.grad_vf(r, X).T   # use gradient to generate the Jacobian matrix
display(Math(f"\text{{Jacobian matrix of r = }}{latex(J)}"))
```

$\mathbf{r}$ 的雅可比矩阵 = $\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$

这个矩阵非常简单，其两个特征值位于对角线上。在整个场的任意一点，它们都是正的，表明这是一个排斥性向量场（参见第2.12.3节）。如果该向量场代表流体流动，则任意一点的流体会远离该点。如果该向量场代表力场，则任意一点的粒子会被推离该点。

如果位置场的符号反转，

$\mathbf{r}(x, y) = \begin{bmatrix} -x \\ -y \end{bmatrix}$ (3.4)

那么我们有：

```python
r = sp.Matrix([-x,-y])                     # a reversed radial field
J = gr.grad_vf(r, X).T
display(Math(f"\text{{Jacobian matrix of reversed r = }}{latex(J)}"))
```

反转后 $\mathbf{r}$ 的雅可比矩阵 = $\begin{bmatrix} -1 & 0 \\ 0 & -1 \end{bmatrix}$

在这种情况下，整个场中任意一点的两个特征值都是负的，表明这是一个吸引性向量场。如果该向量场代表流体流动，则任意一点的流体会流入该点。如果该向量场代表力场，则任意一点的粒子会被吸引向该点。

对于一个取反的位置（或向内径向）场，向量场会辐射向其中心，如图3.3所示。

![](img/8b8f943276b1bc59714398e29e4a5e06_51_0.png)

取反的位置场使用以下代码片段绘制：

```python
fx = lambda x, y: -x + y*0     # inward radial field, functions of x & y
fy = lambda x, y: x*0 - y
plt = plotField(a, b, fx, fy, 'positionFieldn')
#plt.show()
```

### 3.1.3 旋转向量场

旋转向量 **s** 是一个围绕原点 (0, 0) 旋转的旋转向量。其方向遵循逆时针约定，关于 (z) 轴的旋转向量表示为

$$\mathbf{s} = -y\mathbf{i} + x\mathbf{j} = \begin{bmatrix} -y \\ x \end{bmatrix} \quad (3.5)$$

在这种情况下，$s_x = -y$ 且 $s_y = x$。**s** 的方向是圆周方向，因此与位置向量 **r** 垂直（或正交）。因此，**r** 和 **s** 的点积为零：

$$\mathbf{r} \cdot \mathbf{s} = x(-y) + yx = 0 \quad (3.6)$$

三维空间中的旋转向量场可以表示为

$$\mathbf{s}_x = \begin{bmatrix} 0 \\ -z \\ y \end{bmatrix}; \quad \mathbf{s}_y = \begin{bmatrix} z \\ 0 \\ -x \end{bmatrix}; \quad \mathbf{s}_z = \begin{bmatrix} -y \\ x \\ 0 \end{bmatrix} \quad (3.7)$$

在这种情况下，我们有三个可能的旋转场，$\mathbf{s}_x$、$\mathbf{s}_y$ 和 $\mathbf{s}_z$，分别围绕 $x$、$y$ 和 $z$ 轴旋转。很容易确认这三个向量中的每一个都与 $\mathbf{r}$ 正交。以下代码片段说明了这一确认：

```python
x, y, z = symbols('x, y, z', real=True)  # define variables
r = sp.Matrix([x, y, z])  # the 3D position vector
sx = sp.Matrix([0, -z, y])  # the 3D spin vector

display(Math(f"\text{{Is r and s$_x$ orthogonal? }}\n{latex(r.dot(sx)==0)}"))
```

r 和 $\mathbf{s}_x$ 正交吗？ True

让我们绘制二维旋转场：

```python
fx = lambda x, y: x*0 - y  # define the spin field
fy = lambda x, y: x + y*0

plt = plotField(a, b, fx, fy, 'spinField')  # plot name as str
#plt.show()
```

旋转向量场最显著的特征是它围绕一个点循环，如图3.4所示。因此，它具有环流但没有辐射，并且是无散的。它也被称为螺线管向量场。如果它代表流体流动，则称为不可压缩流动，因为其体积变化（由散度衡量）为零：

![](img/8b8f943276b1bc59714398e29e4a5e06_52_0.png)

**图3.4.** 旋转向量场，围绕一个点循环。

```python
X = sp.Matrix([x, y]) # the 2D coordinate vector
sx2D = sp.Matrix([-y, x]) # the 2D spin vector

display(Math(f" \text{{curl of the spin vector = }}\n{latex(gr.curl_vf(sx2D, X).simplify())}"))
display(Math(f" \text{{divergence of the spin vector = }}\n{latex(gr.div_vf(sx2D, X))}"))
```

旋转向量的旋度 = 2
旋转向量的散度 = 0

这一次，我们发现旋转向量的旋度是常数2。这是预期的，因为整个场在相对于 (0,0) 的切线方向上旋转（循环）。旋转速率为2。

另一方面，旋转向量场的散度为零。这意味着旋转场没有发散（向内或向外扩散）。这也意味着，如果该场存在，任何以 (0,0) 为中心的圆形曲线上都不会有物质离开。这是守恒定律数学描述的另一个例子。

让我们计算这个旋转场的雅可比矩阵及其特征值：

```python
J = gr.grad_vf(sx2D, X).T
display(Math(f" \text{{Jacobian matrix of s$_{{x2D}}$ = }}{latex(J)}"))
eigsJ = J.eigenvals()
display(Math(f" \text{{Eigenvalues of J = }}{latex(eigsJ)}"))
```

$\mathbf{s}_{x2D}$ 的雅可比矩阵 = $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$
$\mathbf{J}$ 的特征值 = $\{-i : 1, i : 1\}$

我们发现雅可比矩阵 $\mathbf{J}$ 的特征值是复数值。这意味着场中的每一个点都是一个螺旋点，这是旋转场的典型特征。由于位置和旋转向量场的这些独特特性，它们将在我们的研究中频繁用作各种目的的基向量场。

旋转场在径向方向上可以具有任意变化的幅度，这意味着循环速率不一定是恒定的。例如，以下（归一化的）旋转场具有恒定的幅度：

$$\mathbf{s}_n = \begin{bmatrix} \frac{-y}{\sqrt{x^2+y^2}} \\ \frac{x}{\sqrt{x^2+y^2}} \end{bmatrix} \quad (3.8)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_54_0.png)

图3.5. 具有恒定幅度的旋转向量场，围绕一个点循环。

以下代码片段绘制了归一化的旋转场：

```python
snx = lambda x, y: (x*0 - y)/np.sqrt(x**2+y**2) # define the spin field
sny = lambda x, y: (x + y*0)/np.sqrt(x**2+y**2)
plt = plotField(a, b, snx, sny, 'spin_rField') # plot name as str
#plt.show()
```

图3.5显示了具有恒定幅度的旋转场。该旋转场的旋度和散度使用以下代码计算：

```python
X = sp.Matrix([x, y]) # the 2D coordinate vector
s_n = sp.Matrix([-y/sqrt(x**2+y**2),x/sqrt(x**2+y**2)]) # a spin vector

display(Math(f"\text{{curl of the normalized spin vector = }}\n{latex(gr.curl_vf(s_n, X).simplify())}"))
display(Math(f"\text{{divergence of the normalized spin vector = }}\n{latex(gr.div_vf(s_n, X))}"))
```

归一化旋转向量的旋度 = $\frac{1}{\sqrt{x^2 + y^2}}$

归一化旋转向量的散度 = 0

在这种情况下，旋转向量的旋度是 $\frac{1}{r}$。当 $r$ 趋近于零时，循环速率趋近于无穷大；当 $r$ 趋近于无穷大时，它趋近于零。散度保持为零。

让我们计算其雅可比矩阵的特征值：

```python
J = sp.simplify(gr.grad_vf(s_n, X).T)    # Generate the Jacobian matrix
display(Math(f" \text{{Jacobian matrix of s$_{{x2D}}$ = }}{latex(J)}"))
eigsJ = J.eigenvals()
display(Math(f" \text{{Eigenvalues of J = }}{latex(eigsJ)}"))
```

$\mathbf{s}_{x2D}$ 的雅可比矩阵 = $\begin{bmatrix} \frac{xy}{(x^2+y^2)^{\frac{3}{2}}} & -\frac{x^2}{(x^2+y^2)^{\frac{3}{2}}} \\ \frac{y^2}{(x^2+y^2)^{\frac{3}{2}}} & -\frac{xy}{(x^2+y^2)^{\frac{3}{2}}} \end{bmatrix}$

$\mathbf{J}$ 的特征值 = $\{0 : 2\}$

这一次，我们为整个场获得了两个零特征值。这意味着该场既不是纯粹的排斥、吸引、鞍点，也不是螺旋点。相反，该场表现出径向场和旋转场的特征。它展示了旋转行为，同时也具有势分量。

### 3.1.4 任意向量场

通常，科学和工程中遇到的向量场可以是任意的。它通常是径向和旋转分量的组合。以下是一个任意构造的向量场：

$\mathbf{f} = \begin{bmatrix} -xy \\ x + y \end{bmatrix}$ (3.9)

使用相同的代码绘制场向量：

```python
from matplotlib import cm
plt.rcParams.update({'font.size': 8})
plt.rcParams['figure.dpi'] = 500
a, b = 1., 1.                    # domain [-a, a]x[-b, b] for plots

fx = lambda x,y: -x*y  #x*y-y          # one may try alternatives
fy = lambda x,y:  x+y  #x**2 + y**2 + x

plt = plotField(a, b, fx, fy, 'generalField')    # plot name as str
#plt.show()
```

这个向量场向各个方向辐射，并且在不同位置包含环流，如图3.6所示。此图仅针对二维；可以想象三维空间中一般向量场的复杂性。

对于这类场，通常同时存在旋度和散度。让我们通过以下计算来确认：

```python
x, y = symbols('x, y', real=True)  # 定义变量
X = sp.Matrix([x, y])              # 二维坐标向量
f = sp.Matrix([-x*y, x+y])          # 一个二维任意向量
display(Math(f"\\text{{curl of the arbitrary field = }}\n             {{latex(gr.curl_vf(f, X).simplify())}}"))
display(Math(f"\\text{{divergence of the arbitrary field = }}\n             {{latex(gr.div_vf(f, X))}}"))
```

任意场的旋度 $= x + 1$

任意场的散度 $= 1 - y$

对于这个任意向量场，我们同时找到了旋度和散度；它们是坐标的函数，这意味着两者都随位置变化。这也意味着，如果这个场存在，必然存在分布源，并且流体有进有出，方向各异。

事实上，在单连通三维空间中，任何足够光滑的向量场都可以分解为一个无旋场和一个无散场的和。这就是著名的**亥姆霍兹分解**，我们将在本章最后一节详细讨论。

让我们计算式 (3.9) 所给场的雅可比矩阵及其特征值：

```python
J = sp.simplify(gr.grad_vf(f, X).T)    # 生成雅可比矩阵
display(Math(f"\\text{{Jacobian matrix J = }}}{latex(J)}"))
eigsJ = J.eigenvals()
display(Math(f"\\text{{Eigs = }}}{latex(eigsJ)}"))
```

雅可比矩阵 $\mathbf{J} = \begin{bmatrix} -y & -x \\ 1 & 1 \end{bmatrix}$

$\text{Eigs} = \left\{ -\frac{y}{2} - \frac{\sqrt{-4x + y^2 + 2y + 1}}{2} + \frac{1}{2} : 1, \right.$
$\left. -\frac{y}{2} + \frac{\sqrt{-4x + y^2 + 2y + 1}}{2} + \frac{1}{2} : 1 \right\}$

对于这个任意向量场，特征值可以是实数或复数，具体取决于位置 $(x, y)$。这意味着场中的一个点可能表现出排斥、吸引、鞍点或螺旋行为。

因此，不同类型的向量场可以表现出各种行为，其效应需要被恰当地度量。这通常通过使用许多涉及偏导数和向量场各种类型积分的**数学算子**来实现。为了捕捉向量场的特征，也发展出了若干重要的**定理**。接下来的章节将详细讨论这些内容。

## 3.2 向量场沿曲线所做的功

如这些向量场图所示，向量函数既有方向又有幅值，两者都在定义域内变化。向量场的效应自然取决于向量的位置和方向，无论它们是沿曲线作用、穿过曲面，还是在区域内作用。

这里，我们考虑两种重要情况：向量场沿曲线的效应，以及穿过定义域内曲线的效应。这两种情况在科学和工程应用中都非常重要。

### 3.2.1 向量场沿曲线的效应

考虑在笛卡尔坐标系 $(x, y)$ 中定义的二维区域 $\mathcal{D}$ 内的一个任意向量场 $\mathbf{V}$：

$\mathbf{V} = \begin{bmatrix} V_x(x, y) \\ V_y(x, y) \end{bmatrix} = \begin{bmatrix} M(x, y) \\ N(x, y) \end{bmatrix}$ (3.10)

它有两个分量函数 $V_x(x, y)$ 和 $V_y(x, y)$，在文献中通常分别记为 $M(x, y)$ 和 $N(x, y)$。向量场沿区域 $\mathcal{D}$ 内给定曲线 $\mathcal{C}$ 的切向效应 (E) 可以用线积分来度量：

$$E = \int_{\mathcal{C}} \mathbf{V} \cdot \mathbf{t} \, \mathrm{d}s \qquad (3.11)$$

其中 $\mathbf{t}$ 是沿 $\mathcal{C}$ 在点 $(x, y)$ 处的**单位切向量**，如图 3.7 所示。这里，我们要求被积函数是可积的。$\mathbf{V}$ 和 $\mathbf{t}$ 都是二维空间中的向量：前者是给定的向量场，后者取决于所选的曲线。它们的点积产生一个标量函数，度量了 $\mathbf{V}$ 在 $\mathcal{C}$ 上某点沿 $\mathbf{t}$ 方向的效应。积分将沿曲线 $\mathcal{C}$ 的所有这些效应求和，得到一个净效应。这里使用位置向量 $\mathbf{r}$ 是为了方便地定位 $\mathcal{C}$ 上的点。

式 (3.11) 揭示了以下几点：

1.  如果 $(x, y)$ 处的 $\mathbf{V}$ 垂直于 $\mathbf{t}$，则向量场沿曲线的效应 $E$ 为零。
2.  如果 $\mathbf{V}$ 与 $\mathbf{t}$ 方向相同，则效应就是 $\|\mathbf{V}\|\mathrm{d}s$，且值为正。

![](img/8b8f943276b1bc59714398e29e4a5e06_58_0.png)

**图 3.7.** 二维平面上曲线 $\mathcal{C}$ 上的场向量 $\mathbf{V}$ 和点 $(x, y)$ 处的位置向量 $\mathbf{r}$。

3.  如果 $\mathbf{V}$ 与 $\mathbf{t}$ 方向相反，则效应为 $-\|\mathbf{V}\|\mathrm{d}s$，且值为负。

4.  在任何情况下，只有 $\mathbf{V}$ 在 $\mathbf{t}$ 方向上的分量才会产生效应。式 (3.11) 中给出的点积在曲线的不同位置自动捕捉了这一点。

效应 $E$ 将是沿 $\mathcal{C}$ 对点积进行积分得到的标量值。

如图 3.7 所示，由于 $\mathrm{d}s$ 在沿 $\mathcal{C}$ 的点 $(x, y)$ 处位置变化，位置向量 $\mathbf{r}$ 应有相应的变化 $\mathrm{d}\mathbf{r}$。因此我们有 $\mathbf{t}\mathrm{d}s = \mathrm{d}\mathbf{r}$，式 (3.11) 变为

$$E = \int_{\mathcal{C}} \mathbf{V} \cdot \mathrm{d}\mathbf{r} \qquad (3.12)$$

位置向量 $\mathbf{r}$ 由式 (3.2) 给出，因此 $\mathrm{d}\mathbf{r}$ 变为

$$\mathbf{t}\mathrm{d}s = \mathrm{d}\mathbf{r} = \begin{bmatrix} \mathrm{d}x \\ \mathrm{d}y \end{bmatrix} \qquad (3.13)$$

利用式 (3.10) 和 (3.13)，式 (3.12) 可以重写为

$$E = \int_{\mathcal{C}} V_x \mathrm{d}x + V_y \mathrm{d}y \qquad (3.14)$$

这使我们能够使用给定向量场的分量来计算效应。

通常，$\mathbf{r}$ 可以参数化（参见参考文献 [4] 第 4.14 节）为 $\mathbf{r}(t) = [x(t)\ y(t)]^\top$，因此式 (3.13) 可以写为

$$\mathbf{t}\mathrm{d}s = \mathrm{d}\mathbf{r} = \begin{bmatrix} \frac{\partial x}{\partial t} \\ \frac{\partial y}{\partial t} \end{bmatrix} \mathrm{d}t \qquad (3.15)$$

这些恒等式在沿曲线 $\mathcal{C}$ 进行积分时很有用，这将在示例部分进行演示。

### 3.2.2 力场沿曲线所做的功

现在，假设向量场 $\mathbf{V}$ 是在笛卡尔坐标系 $(x, y)$ 中定义的力场 $\mathbf{F}$，因此它有两个分量函数 $F_x$ 和 $F_y$：

$$\mathbf{F} = \begin{bmatrix} F_x \\ F_y \end{bmatrix} \qquad (3.16)$$

力向量场的效应将是所做的功 $W$，由式 (3.14) 给出，只需将 $V_x$ 和 $V_y$ 分别替换为 $F_x$ 和 $F_y$：

$$W = \int_C \mathbf{F} \cdot \mathbf{t} \, \mathrm{d}s = \int_C \mathbf{F} \cdot \mathrm{d}\mathbf{r} = \int_C F_x \, \mathrm{d}x + F_y \, \mathrm{d}y \qquad (3.17)$$

很明显，所做的功是由这两个力分量在其各自方向上的微分距离贡献的，这对读者来说可能是一个熟悉的事实。

让我们看一个例子。

### 3.2.3 示例：重力场做的功

考虑地球表面附近的重力场。作用在质量为常数 $m$ 的小球上的力向量由下式给出：

$$\mathbf{F} = \begin{bmatrix} 0 \\ -mg \end{bmatrix} \qquad (3.18)$$

其中 $g$ 是重力加速度。由于我们考虑的是地球表面附近的场，它可以被视为一个二维问题。力的方向是垂直向下的，重力值可以假定为常数 $9.8 \, \mathrm{m/s^2}$。

假设小球从高度 $H = 100 \, \mathrm{m}$ 处下落。让我们计算重力场做的功。我们考虑两条路径：一条是垂直向下的路径 $\mathcal{C}_1$，另一条是半径为 $R = H/2$ 的半圆形路径 $\mathcal{C}_2$（由某些水平力引起），如图 3.8 所示。

**解：**

**情况 I：沿垂直向下的路径 $\mathcal{C}_1$。** 在这种情况下，引入参数 $t$：$x = 0 \times t$，$y = t$，位置向量为

$$\mathbf{r} = \begin{bmatrix} 0 \\ y \end{bmatrix} = \begin{bmatrix} 0 \\ t \end{bmatrix} \qquad (3.19)$$

且 $\mathrm{d}\mathbf{r}$ 变为

$$\mathrm{d}\mathbf{r} = \begin{bmatrix} 0 \\ 1 \end{bmatrix} \, \mathrm{d}t \qquad (3.20)$$

## 3.2.4 示例：自旋场沿曲线所做的功

考虑一个由公式 (3.5) 定义的自旋场作为力场。我们有

$$\mathbf{F} = \begin{bmatrix} -y \\ x \end{bmatrix} \quad (3.23)$$

我们将计算这个特殊力场所做的功，考虑与前一个示例相同的两条路径。

**解：** 我们将使用公式 (3.17) 和相同的代码来计算所做的功。首先，考虑情况 I：

```python
Fx = -y # force in the x-direction
Fy = x # force in the y-direction, (kg m/s^2 = N)
Fv = sp.Matrix([Fx, Fy]) # force vector

x_ = 0*t # use parameter t
y_ = t
dic = {x:x_, y:y_, R:50}
dRdt = sp.Matrix([x_.diff(t), y_.diff(t)])

# use the two components:
W_C1 = integrate(Fx.subs(dic),(x,0,0))+integrate(Fy.subs(dic),(y,H,0))
display(Math(f" \text{{Work done (Nm) by the spin field along C1,\nvia component formula = }} {latex(W_C1)}"))
# use the dot-product:
W_C1 = integrate((Fv.T@dRdt).subs(dic), (y, H, 0))[0]
display(Math(f" \text{{Work done (Nm) by the spin field along C1,\nvia dot-product = }} {latex(W_C1)}"))
```

自旋场沿 $C_1$ 所做的功（$Nm$），通过分量公式计算 = 0
自旋场沿 $C_1$ 所做的功（$Nm$），通过点积计算 = 0

这一次，我们得到的功为零。这是合理的，因为沿垂直线的旋转力场作用在水平方向上。在这种情况下，这种旋转力无法做功。

现在让我们求情况 II 的结果：

```python
R, y0 = symbols('R, y0', positive=True)
θ = symbols('θ ', real=True)
x_ = R*sp.cos(θ) # use parameter θ; Cartesian-polar mapping
y_ = y0 + R*sp.sin(θ)

dRdt = sp.Matrix([x_.diff(θ), y_.diff(θ)]) # θ in [pi/2,-pi/2]
dic = {x:x_, y:y_, R:50}
W_C2 = sp.integrate((Fv.T@dRdt).subs(dic), (θ, sp.pi/2, -sp.pi/2))[0]
display(Math(f" \text{{Work done (Nm) by the spin field along C2,\nvia dot-product = }} {latex(W_C2)}"))
```

自旋场沿 $C_2$ 所做的功（$Nm$），通过点积计算 = $-50\pi R$

在这种情况下，自旋力场做了一些功。功为负值，因为自旋力的方向与半圆路径的切线方向（向下）大体相反。如果我们对区间 $[\pi/2, 3\pi/2]$ 进行积分，该区间对应左侧的半圆，我们将得到一个正值：

```python
W_C3 = sp.integrate((Fv.T@dRdt).subs(dic), (θ, sp.pi/2, 3*sp.pi/2))[0]
display(Math(f" \text{{Work done (Nm) by the spin field along C3,\n(θ from π/2 to 3π/2) = }} {latex(W_C3)}"))
```

自旋场沿 $C_3$ 所做的功（$Nm$）（$\theta$ 从 $\pi/2$ 到 $3\pi/2$）= $50\pi R$

## 3.3 向量场沿三维曲线所做的功

### 3.3.1 公式化

我们在参考文献 [4] 中讨论了三维曲线积分。处理此类积分的一种有效技术是通过引入参数对曲线进行参数化。这种方法与上面讨论的二维情况非常相似，公式是二维情况的直接扩展。

公式 (3.11) 在三维中仍然成立，但 $d\mathbf{r}$ 变为

$$\mathbf{t}ds = d\mathbf{r} = \begin{bmatrix} dx \\ dy \\ dz \end{bmatrix} \quad (3.24)$$

通常，$\mathbf{r}$ 可以参数化（参见参考文献 [4] 第 4.14 节）为 $\mathbf{r}(t) = [x(t)\ y(t)\ z(t)]^\top$，因此公式 (3.13) 可以写为

$$\mathbf{t}ds = d\mathbf{r} = \begin{bmatrix} \frac{\partial x}{\partial t} \\ \frac{\partial y}{\partial t} \\ \frac{\partial z}{\partial t} \end{bmatrix} dt \quad (3.25)$$

公式 (3.12) 可以改写为

$$E = \int_C V_x dx + V_y dy + V_z dz = \int_C \mathbf{V} \cdot d\mathbf{r} \quad (3.26)$$

### 3.3.2 示例：重力场沿螺旋线所做的功

考虑一个三维椭圆螺旋线。本示例计算前一个示例中研究的重力场沿椭圆螺旋线所做的功。螺旋线可以使用参数 $\theta$ 进行参数化：

$$x = a \cos(\theta) - a$$
$$y = b \sin(\theta) \quad (3.27)$$
$$z = h\theta + H$$

其中 $a$ 是椭圆的半长轴，$b$ 是半短轴，$h$ 是螺距（每圈 $z$ 的增量），$H$ 是螺旋线的总高度。为了更好地可视化这种曲线，以下代码片段绘制了一个典型的螺旋线：

## 3.3.3 示例：自旋场沿螺旋线所做的功

现在，考虑三维空间中相同的椭圆螺旋线。本示例计算由公式 (3.7) 定义的自旋场所做的功。

**解：** 我们可以使用相同的代码片段来计算结果：

```python
sx = sp.Matrix([0, -z, y])          # 3D spin field with respect to x-axis
#sy = sp.Matrix([z, 0, -x])          # w.r.t y-axis
#sz = sp.Matrix([-y, x, 0])          # w.r.t z-axis

dRdθ = sp.Matrix([x_.diff(θ), y_.diff(θ), z_.diff(θ)])
integrand = (sx.T@dRdθ).subs(dic)
display(Math(f" \text{{The integrand along the helix = }} \n {latex(integrand.evalf(4))}"))
W_Helix = sp.integrate((sx.T@dRdθ).subs(dic), (θ, 0, θU))[0]
display(Math(f" \text{{Work done by the spin field along helix = }} \n {latex(W_Helix)}"))
```

沿螺旋线的被积函数 = $[-4.0 \cdot (100.0 - 7.958\theta)\cos(\theta) - 31.83\sin(\theta)]$

自旋场沿螺旋线所做的功 = 0

如观察到的，尽管被积函数非零，但所做的功为零。此结果对其他两个自旋场同样成立。读者可以取消定义这些其他自旋场的代码行注释并运行代码来验证这一点。造成此结果的原因是，当投影到 $x-y$ 平面时，螺旋线实际上形成了一个闭合路径。如果结束的 $\theta$ 是 $\pi$ 的偶数倍，此结果将始终成立。然而，如果我们把终点改为奇数倍，例如 $3\pi$，我们将得到一个非零值。让我们用以下代码确认这一点：

```python
W_Helix = sp.integrate((sx.T@dRdθ).subs(dic), (θ, 0, 3*sp.pi))[0]
display(Math(f"\text{{Work done by the spin field along helix = }} \n {latex(W_Helix)}"))
```

自旋场沿螺旋线所做的功 = $-127.323954473516$

正如预期，我们得到了一个非零值。

从上面的例子中，我们观察到重力场做的功与路径无关，而自旋场做的功与路径有关。这引出了一个重要问题：一个场表现出路径无关功的条件是什么？答案在于一种特殊类型的场，称为**梯度场**。

## 3.4 梯度场

### 3.4.1 定义与势函数

如第 2.5 节所讨论的，一个标量连续可微函数 $\phi(x, y, z)$ 的梯度是一个具有三个分量函数的向量场，记为 $\nabla\phi$。这个场被称为**梯度场**，其表达式为

$$\nabla\phi = \frac{\partial\phi}{\partial x}\mathbf{i} + \frac{\partial\phi}{\partial y}\mathbf{j} + \frac{\partial\phi}{\partial z}\mathbf{k} = \begin{bmatrix} \frac{\partial\phi}{\partial x} \ \frac{\partial\phi}{\partial y} \ \frac{\partial\phi}{\partial z} \end{bmatrix} \quad (3.28)$$

### 3.4.2 势函数等值线

需要注意以下几点：

> 向量场 $\nabla \phi$ 在定义域内的任何点都垂直于等值线 $\phi(x, y, z) = \text{constant}$。

这可以通过以下步骤来确认，我们考虑一个二维情况。

图 3.10 示意性地展示了一个二维函数 $\phi$ 的三条等值线，分别为 $\phi(x, y) = c_1$、$\phi(x, y) = c_2$ 和 $\phi(x, y) = c_3$，其中 $c_i$（$i = 1, 2, \dots$）是常数。

在等值线 $\phi(x, y) = c_1$ 上的一点 $(x, y)$，切线方向 $\mathbf{t}$ 与 $d\mathbf{r}$ 的方向一致，$d\mathbf{r}$ 由 $[dx; dy]^\top$ 给出。$\nabla \phi$ 与 $d\mathbf{r}$ 的点积表示如下：

$$\nabla \phi \cdot d\mathbf{r} = \frac{\partial \phi}{\partial x} dx + \frac{\partial \phi}{\partial y} dy = d\phi = 0 \qquad (3.29)$$

在最后一步中，我们利用了 $\phi$ 沿等值线保持不变的事实，因此它关于 $d\mathbf{r}$ 的全微分为零。公式 (3.29) 表明，在等值线上的任何点 $(x, y)$，$\nabla \phi$ 和 $d\mathbf{r}$ 是正交的。

长度 $\|\nabla\phi\|$ 表示 $\phi(x, y, z)$ 在 $\nabla\phi$ 方向上的变化率。这是 $\phi$ 变化最快的方向。这个概念构成了梯度上升（或下降）算法的基础，在这些算法中，沿着梯度方向移动以最大化（或最小化）函数 [4, 5]。

梯度场是一种特殊类型的向量场，其特征是分量函数是一个标量函数 $\phi$ 的偏导数。具体来说，梯度场的分量如下：

$$V_x = \frac{\partial\phi}{\partial x}; \quad V_y = \frac{\partial\phi}{\partial y}; \quad V_z = \frac{\partial\phi}{\partial z} \qquad (3.30)$$

这意味着向量场 $\mathbf{V}$ 可以表示为一个标量**势函数** $\phi$ 的梯度。换句话说，如果存在这样的势函数 $\phi$，那么 $\mathbf{V}$ 确实是一个梯度场。

在二维情况下，向量场分量 $\frac{\partial\phi}{\partial x}$ 和 $\frac{\partial\phi}{\partial y}$ 表示一个标量势函数 $\phi$ 的梯度，描述了二维梯度场。

显然，并非所有向量场都是梯度场；这取决于势函数的存在性。

### 3.4.3 梯度场做的功：保守场

让我们使用公式 (3.17) 计算二维梯度场沿曲线 $\mathcal{C}$ 所做的功：

$$W = \int_{\mathcal{C}} \mathbf{V} \cdot \mathrm{d}\mathbf{r} = \int_{\mathcal{C}} \begin{bmatrix} V_x \ V_y \end{bmatrix} \cdot \begin{bmatrix} \mathrm{d}x \ \mathrm{d}y \end{bmatrix} = \int_{\mathcal{C}} \begin{bmatrix} \frac{\partial\phi}{\partial x} \ \frac{\partial\phi}{\partial y} \end{bmatrix} \cdot \begin{bmatrix} \mathrm{d}x \ \mathrm{d}y \end{bmatrix} \qquad (3.31)$$
$$= \int_{\mathcal{C}} \frac{\partial\phi}{\partial x}\mathrm{d}x + \frac{\partial\phi}{\partial y}\mathrm{d}y = \int_{\mathcal{C}} \mathrm{d}\phi = \phi(b) - \phi(a)$$

很明显，无论 $\mathcal{C}$ 如何选择，线积分的结果总是 $\phi(b) - \phi(a)$。公式 (3.31) 代表了**线积分基本定理**。对于任何闭合路径 $\mathcal{C}$，其中 $b = a$，所做的功总是零。由于这个性质，梯度场也被称为**保守场**。

此外，如果 $\mathcal{C}$ 对应于 $\phi$ 的一条等值线，所做的功为零，如公式 (3.29) 所示。这意味着当沿着等势线移动时，力向量不做功，表明能量守恒行为。

例如，在平坦的水平面上行走时，无论行进距离多远，重力场都不做功。

总结来说，任何保守场 **V** 都具有以下性质：

1.  **V** 是一个梯度场，这意味着可以找到一个势函数 $\phi$，使得 $V_x = \frac{\partial \phi}{\partial x}$ 且 $V_y = \frac{\partial \phi}{\partial y}$。
2.  $\frac{\partial V_y}{\partial x} = \frac{\partial V_x}{\partial y}$。这意味着分量函数是可微的。在 $\phi$ 连续可微的条件下，此关系可以从第1点推导出来：
    $$\frac{\partial V_y}{\partial x} = \frac{\partial}{\partial x} \frac{\partial \phi}{\partial y} = \frac{\partial^2 \phi}{\partial x \partial y}$$
    $$\frac{\partial V_x}{\partial y} = \frac{\partial}{\partial y} \frac{\partial \phi}{\partial x} = \frac{\partial^2 \phi}{\partial y \partial x} = \frac{\partial^2 \phi}{\partial x \partial y} = \frac{\partial V_y}{\partial x}$$
3.  沿任何闭合路径所做的功为零：$\oint_C \mathbf{V} \cdot d\mathbf{r} = 0$。当 $b = a$ 时，从公式 (3.31) 可以明显看出这一点。
4.  所做的功仅取决于起点 $a$ 和终点 $b$，而与所选路径无关。这由公式 (3.31) 描述。
5.  沿任何 $\mathcal{C}$（即 $\phi$ 的等值线）所做的功为零：$\int_C \mathbf{V} \cdot d\mathbf{r} = 0$。

请注意，势函数 $\phi$ 中的常数在计算向量分量时无关紧要，因为分量函数是通过其偏导数获得的。任何附加常数只会改变势函数的等值线。因此，如果给定向量场存在势函数 $\phi$，我们只需要找到其非常数部分。

让我们看一些例子。

## 3.4.4 示例：一个非保守的自旋场

此示例表明自旋场

$$\mathbf{s} = -y\mathbf{i} + x\mathbf{j} = \begin{bmatrix} -y \\ x \end{bmatrix}$$

是非保守的，并且无法找到其势函数。

首先，我们知道分量函数都是多项式且可微。因此，我们使用以下代码片段进行微分，并证明第2点不成立：

```python
# To begin with, check if item 2 is satisfied:
x, y = symbols('x, y', real=True) # define variables
X = sp.Matrix([x, y])

Vx = -y # a spin field sz
Vy = x
dVydx = Vy.diff(x)
dVxdy = Vx.diff(y)
display(Math(f" \frac{{\partial V_x}}{{\partial y}}=\frac{{\partial V_y}}{{\partial x}}?\;\; \n{latex((dVxdy-dVydx).simplify()==0)}"))
```

$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}$? False

```python
# Optional check:
curl_sz = sp.simplify(gr.curl_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Curl of $s_z$}}={latex(curl_sz)}"))

div_sz = sp.simplify(gr.div_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Divergence of $s_z$}}={latex(div_sz)}"))
```

Curl of $s_z = 2$
Divergence of $s_z = 0$

它不是一个保守场。它具有恒定的旋度和零散度，这是自旋场的典型特征。然而，让我们看看是否能找到这个场的势函数：

```python
#First, use ∂φ/∂x = -y:
C = sp.Function('C')(y) # define symbolic integral function
φ_C = integrate(-y, x) + C
φ_C # possible potential function
```

$-xy + C(y)$

```python
#Next, use ∂φ/∂y = x:
D = sp.Function('D')(x) # define symbolic integral function
φ_D = integrate(x, y) + D
φ_D # possible potential function
```

$xy + D(x)$

由于 $C(y)$ 仅是 $y$ 的函数，而 $D(x)$ 仅是 $x$ 的函数，因此不可能找到使 $\phi_C$ 等于 $\phi_D$ 的 $C(y)$ 和 $D(x)$。因此，无法找到势函数 $\phi$。另一方面，正如我们将在下一章看到的，对于无散场（包括自旋场），可以找到所谓的流函数。

由于自旋场是非保守的，它所做的功将依赖于路径，正如之前使用图 3.8 中给出的两条路径和图 3.9 中给出的椭圆螺旋路径所示。

## 3.4.5 示例：一个保守的位置场

由于 $\mathbf{r} = x\mathbf{i} + y\mathbf{j}$，要证明 $\mathbf{r}$ 是一个梯度场，我们需要找到一个标量势函数 $\phi(x, y)$，使得

$$\frac{\partial \phi}{\partial x} = x; \quad \frac{\partial \phi}{\partial y} = y \qquad (3.34)$$

位置场也是可微的。以下代码片段用于执行微分并证明第2点成立：

```python
# To begin with, check if item 2 is satisfied:
Vx = x; Vy = y # position field
dVydx = Vy.diff(x)
dVxdy = Vx.diff(y)
display(Math(f" \frac{{\partial V_x}}{{\partial y}}=\frac{{\partial V_y}}{{\partial x}}?\;\; \n{latex((dVxdy-dVydx).simplify()==0)}"))
```

$$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}? \quad \text{True}$$

接下来，我们使用以下代码，根据公式 (3.30)（或第1点中的条件）找到这样的 $\phi(x, y)$：

```python
# First, use condition: x = \partial\phi/\partial x to find possible \phi:
C = sp.Function('C')(y) # define symbolic integral function
φ_C = integrate(Vx, (x)) + C # add an unknown integral function
φ_C # possible potential function
```

$$\frac{x^2}{2} + C(y)$$

我们需要确定作为 $y$ 函数的 $C(y)$：

```python
# Next, use condition: y = \partial\phi/\partial y to find C(y)
φ_C.diff(y)
```

$$\frac{\mathrm{d}}{\mathrm{d}y} C(y)$$

由于 $\frac{\partial C(y)}{\partial y} = y$，我们有 $C(y) = \frac{1}{2}y^2$。这里，我们基本上是手动求解了微分方程 $\frac{\partial C(y)}{\partial y} = y$。现在，将 $C(y)$ 代入 $\phi_C$ 的表达式，我们得到：

```python
φ = φ_C.subs(C, y**2/2)
display(Math(f"\text{{The potential function found = }}{latex(φ)}"))
```

The potential function found $= \frac{x^2}{2} + \frac{y^2}{2}$

最后，我们检查找到的势函数是否满足第1点中的条件：

```python
print(f"Is x = φ.diff(x)? {Vx == φ.diff(x)}")
print(f"Is y = φ.diff(y)? {Vy == φ.diff(y)}")
```

Is x = φ.diff(x)? True
Is y = φ.diff(y)? True

最终，位置场（或径向场）的势函数可以表示为

$\phi(x, y) = \frac{1}{2}(x^2 + y^2)$

它在整个定义域内连续可微。势函数的等值线是以原点为中心的圆。具有这样的势，位置向量场呈辐射状，如图 3.2 所示。

总之，这个位置场是一个梯度场，并且是保守的，具有圆形的势等值线：

```python
# Optional check:
curl_r = sp.simplify(gr.curl_vf(Matrix([Vx, Vy]), X))
display(Math(f"\text{{ Curl of r}}={latex(curl_r)}"))

div_r = sp.simplify(gr.div_vf(Matrix([Vx, Vy]), X))
display(Math(f"\text{{ Divergence of r}}={latex(div_r)}"))
```

Curl of r = 0
Divergence of r = 2

它是无旋的，并且具有恒定的散度，这是位置场的典型特征。

## 3.4.6 示例：径向场 r/r，一个梯度场

考虑一个定义为

$$\mathbf{r}_1 = \begin{bmatrix} \frac{x}{r} \\ \frac{y}{r} \end{bmatrix} \quad (3.36)$$

的径向场，其中 $r = \sqrt{x^2 + y^2}$。这个径向场具有单位幅度。

证明这个径向场是一个梯度场。

**解：** 步骤与前一个示例大致相同：

```python
# To begin with, check if item 2 is satisfied:
x, y = symbols('x, y', real=True)  # define variables
X = sp.Matrix([x, y])

Vx = x/sp.sqrt(x**2+y**2)  # a position field r1
Vy = y/sp.sqrt(x**2+y**2)
dVydx = Vy.diff(x)
dVxdy = Vx.diff(y)
display(Math(f"\frac{{\partial V_x}}{{\partial y}}=\frac{{\partial V_y}}{{\partial x}}?\;\; \ {{latex((dVxdy-dVydx).simplify()==0)}}"))
```

$$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}? \quad \text{True}$$

我们使用以下代码为这个径向场找到势函数 $\phi$。步骤与前一个示例大致相同：

```python
# First, use condition: r_x = \partial\phi/\partial x to find a possible \phi:

C = sp.Function('C')(y)  # define symbolic integral function
φ_C = integrate(Vx, x) + C  # add unknown integral func.
φ_C  # possible potential function
```

$$\sqrt{x^2 + y^2} + C(y)$$

```python
# Second: use condition: r_y = \partial\phi/\partial y to find possible \phi:

D = sp.Function('D')(x)  # define symbolic integral function
φ_D = integrate(Vy, y) + D  # add unknown integral func.
φ_D  # possible potential function
```

$$\sqrt{x^2 + y^2} + D(x)$$

由于 $C(x)$ 仅是 $x$ 的函数，而 $D(y)$ 仅是 $y$ 的函数，为了找到一个共同的 $\phi$，我们将 $C(x)$ 和 $D(y)$ 都设为零，从而得到

$$\phi(x, y) = \sqrt{x^2 + y^2} \quad (3.37)$$

我们已经成功找到了势函数 $\phi(x, y)$，因此这个径向场是一个梯度场，并且是保守的。势函数的等值线是以原点为圆心的圆（圆锥的截面）。对于这样的势函数，径向场以类似图 3.2 所示的方式辐射，具有相等的空间振幅。

最后，让我们检查条件项 2 是否满足：

```python
phi = sp.sqrt(x**2 + y**2)
Vy = phi.diff(y); Vx = phi.diff(x)

print(f"Is item 2 true: {(Vy.diff(x)-Vx.diff(y)).simplify()==0}")
display(Math(f" \frac{{\partial\phi}}{{\partial x}}={latex(phi.diff(x))}; \;\; \n\frac{{\partial\phi}}{{\partial y}}={latex(phi.diff(y))}"))
```

Is item 2 true: True

$$\frac{\partial\phi}{\partial x} = \frac{x}{\sqrt{x^2 + y^2}}; \quad \frac{\partial\phi}{\partial y} = \frac{y}{\sqrt{x^2 + y^2}}$$

```python
# Optional check:
curl_r1 = sp.simplify(gr.curl_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Curl of r$_1$}}={latex(curl_r1)}"))

div_r1 = sp.simplify(gr.div_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Divergence of r$_1$}}={latex(div_r1)}"))
```

$\mathbf{r}_1$ 的旋度为 $0$

$\mathbf{r}_1$ 的散度为 $\frac{1}{\sqrt{x^2 + y^2}}$

它是无旋的，并且散度随 $r$ 衰减。

## 3.4.7 示例：径向场 $\mathbf{r}/r^2$，一个梯度场

考虑一个定义为

$$\mathbf{r}_2 = \begin{bmatrix} \frac{x}{r^2} \\ \frac{y}{r^2} \end{bmatrix} \quad (3.38)$$

的径向场，其中 $r = \sqrt{x^2 + y^2}$。

证明该径向场是一个梯度场。

**解：** 显然，该场在原点处有一个奇点。它在该点不可微。让我们检查该场（不包括原点）的条件项 2：

```python
# To begin with, check if item 2 is satisfied:
x, y = symbols('x, y', real=True)  # define variables
X = sp.Matrix([x, y])

Vx = x/(x**2+y**2)  # a position field r2
Vy = y/(x**2+y**2)
dVydx = Vy.diff(x)
dVxdy = Vx.diff(y)
display(Math(f"\frac{{\partial V_x}}{{\partial y}}=\frac{{\partial V_y}}{{\partial x}}?;\; \ {latex((dVxdy-dVydx).simplify()==0)}"))
```

$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}$? True

我们使用以下代码来寻找该径向场的势函数：

```python
# First, use condition: r2_x = ∂ϕ/∂x to find a possible ϕ:

C = Function('C')(x)
r2x = x/(x**2+y**2)
ϕC = integrate(r2x, x) + C
ϕC
```

$C(x) + \frac{\log(x^2 + y^2)}{2}$

```python
# Second, use condition: r2_y = ∂ϕ/∂y to find a possible ϕ:

D = Function('D')(y)
r2y = y/(x**2+y**2)
ϕD = integrate(r2y, y) + D
ϕD
```

$D(y) + \frac{\log(x^2 + y^2)}{2}$

将 $C(x)$ 和 $D(y)$ 都设为零，我们得到

$\phi(x, y) = \frac{1}{2} \log(x^2 + y^2)$

我们已经找到了势函数 $\phi(x, y)$，因此该径向场是一个梯度场。势函数的等值线是以原点为圆心的圆，径向矢量场以类似图 3.2 所示的方式辐射，具有快速衰减的空间振幅。

让我们检查条件项 2 是否满足：

```python
phi = sp.log(x**2 + y**2)/2
Vy = phi.diff(y); Vx = phi.diff(x)

print(f"Is item 2 true: {(Vy.diff(x)-Vx.diff(y)).simplify()==0}")
display(Math(f" \frac{{\partial\phi}}{{\partial x}}={latex(phi.diff(x))}; \;\; \ \frac{{\partial\phi}}{{\partial y}}={latex(phi.diff(y))}"))
```

Is item 2 true: True

$\frac{\partial \phi}{\partial x} = \frac{x}{x^2 + y^2}; \quad \frac{\partial \phi}{\partial y} = \frac{y}{x^2 + y^2}$

```python
# Optional check:
curl_r2 = sp.simplify(gr.curl_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Curl of r$_2$}}={latex(curl_r2)}"))

div_r2 = sp.simplify(gr.div_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Divergence of r$_2$}}={latex(div_r2)}"))
```

$\mathbf{r}_2$ 的旋度为 $0$
$\mathbf{r}_2$ 的散度为 $0$

该场是无旋的，也是无散的，这是一种可疑的行为，或者该场必定非常特殊。原因在于 $(0,0)$ 处的奇点，在该点场不可微。我们将在第 4 章的 4.4.7 节中更详细地讨论。

## 3.4.8 示例：旋转场 $/r^2$，一个梯度场

考虑一个定义为

$$\mathbf{s}_{r2} = \begin{bmatrix} -\frac{y}{r^2} \\ \frac{x}{r^2} \end{bmatrix} \quad (3.40)$$

的旋转场，其中 $r = \sqrt{x^2 + y^2}$。这是旋转场 $\mathbf{s}_z$（它不是梯度场）除以 $r^2$ 的结果。

证明该旋转场是一个梯度场。

**解：** 显然，该场在原点处有一个奇点。它在该点不可微。让我们检查该场（不包括原点）的条件项 2：

```python
# To begin with, check if item 2 is satisfied:

Vx = -y/(x**2+y**2)                # a position field sr2
Vy =  x/(x**2+y**2)
dVydx = Vy.diff(x).simplify()
dVxdy = Vx.diff(y).simplify()
display(Math(f" \frac{{\partial V_x}}{{\partial y}}=\frac{{\partial V_y}}{{\partial x}}?\;\; \n            {latex((dVxdy-dVydx).simplify()==0)}"))
```

$$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}? \quad \text{True}$$

```python
# Optional check:
curl_s2 = sp.simplify(gr.curl_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Curl of s$_2$}}={latex(curl_s2)}"))

div_s2 = sp.simplify(gr.div_vf(Matrix([Vx, Vy]), X))
display(Math(f" \text{{ Divergence of s$_2$}}={latex(div_s2)}"))
```

$s_2$ 的旋度为 $0$
$s_2$ 的散度为 $0$

该旋转场也相当特殊。它的旋度和散度都为零。
我们使用以下代码片段来寻找该场的势函数。
过程与前面的示例相同：

```python
# First, use condition: sr2_x = \partial\phi/\partial x to find a possible \phi:

x, y = symbols('x, y', real=True)
s2x = -y/(x**2+y**2)
phi_C = integrate(s2x, x) + C
phi_C
```

$$C(x) - \text{atan}\left(\frac{x}{y}\right)$$

```python
# Second, use condition: sr2_y = \partial\phi/\partial y to find a possible \phi:

s2y = x/(x**2+y**2)
phi_D = integrate(s2y, y) + D
phi_D
```

$$D(y) + \text{atan}\left(\frac{y}{x}\right)$$

将 $C(x)$ 和 $D(y)$ 都设为零，我们得到
$$\phi(x, y) = \arctan\left(\frac{y}{x}\right) \qquad (3.41)$$

势函数实际上是极角 $\theta = \arctan(\frac{y}{x})$，它驱动着这个场。让我们使用该势函数生成的场来检查条件项 2：

```python
phi = sp.atan(y/x)
Fx = phi.diff(x).simplify(); Fy = phi.diff(y).simplify()
print(f"Is item 2 true: {(Fy.diff(x)-Fx.diff(y)).simplify()==0}")
display(Math(f"\frac{{\partial\phi}}{{\partial x}}={latex(Fx)}; \;\; \n\frac{{\partial\phi}}{{\partial y}}={latex(Fy)}"))
```

Is item 2 true: True
$$\frac{\partial\phi}{\partial x} = -\frac{y}{x^2 + y^2}; \quad \frac{\partial\phi}{\partial y} = \frac{x}{x^2 + y^2}$$

尽管旋转场 $\mathbf{s}_z$ 不是梯度场，但当它除以 $r^2$ 后，它就变成了梯度场。它在原点处有一个奇点，从中心产生强烈的辐射。这将其转化为径向场，因此它变成了梯度场。让我们绘制它来看看：

```python
from matplotlib import cm                    # needed for the plot
plt.rcParams.update({'font.size': 8})
plt.rcParams['figure.dpi'] = 500
a, b = 1., 1.                                # domain [-a, a]x[-b, b] for plots

fx = lambda x,y: -y/(x**2+y**2);             # need to use numpy function
fy = lambda x,y:  x/(x**2+y**2)

plt = plotField(a, b, fx, fy, 's_r2_Field',scale=30) # plot name as str
#plt.show()
```

矢量场 $\mathbf{s}_{r2}$ 是径向的，并且实际上是保守的（不包括中心的奇点）。这种行为归因于它的奇点，如图 3.11 所示：

> 奇点通常会改变场的特性。因此，在分析具有奇点的场时需要谨慎。

该场将在下一章研究格林环流定理时进一步考察。

## 3.4.9 示例：重力场的势函数

我们使用以下代码片段首先确认条件项 2，然后使用条件项 1 来寻找方程 (3.18) 中定义的重力场的势函数 $\phi(x, y)$：

## 3.4.10 求解向量场势函数的代码

```python
def find_potential_f2D(Vx, Vy, X):
    """
        求解给定二维向量场分量的势函数 φ。该向量场必须是梯度场。
        返回：φ，势函数。
    """
    x, y = X
    # 使用条件：∂φ/∂x = Vx
    C = sp.Function('C')(y)           # 定义符号积分函数
    φC = sp.integrate(Vx, (x)) + C    # 包含 C(y) 的 φ；使用 Vx = ∂φ/∂x

    # 使用条件：Vy = ∂φ/∂y
    eqn = φC.diff(y)- Vy              # 创建待求解的方程
    sln_C = sp.dsolve(eqn, C)         # 求解关于 C(y) 的方程

    φC = φC.subs(C, sln_C.args[1])   # 将 C(y) 的解代回 φC
    φ  = φC.subs(φC.args[0],0).simplify() # 将积分常数设为 0
    gr.printx('φ')

    # 检查所有条件：
    gr.printx('(φ.diff(x)-Vx).simplify()') # 检查条件：Vx=∂φ/∂x
    gr.printx('(φ.diff(y)-Vy).simplify()') # 检查条件：Vy=∂φ/∂y

    return φ
```

让我们使用 `find_potential_f2D()` 来求解重力场的势函数：

```python
ϕ = find_potential_f2D(Gx, Gy, X)
gr.printM(ϕ, ' The potential function ϕ found is: ')
```

```
ϕ = -g*m*y
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0
The potential function ϕ found is:

$-gmy$
```

我们得到了与之前相同的结果。我们还对之前研究过的场 $\mathbf{s}_{r2}$ 进行了测试：

```python
ϕ = find_potential_f2D(s2x, s2y, X)
gr.printM(ϕ, ' The potential function ϕ found is: ')
```

```
ϕ = -atan(x/y)
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0
The potential function ϕ found is:

$-\text{atan}\left(\frac{x}{y}\right)$
```

这个结果与我们之前得到的结果一致。读者可以测试其他情况。

使用 `find_potential_f2D()` 时必须小心。如果该场是非保守场，代码可能仍然会生成一个函数，但测试输出将会失败。例如，对于已被证明是非保守场的旋转场，结果如下：

```python
ϕ = find_potential_f2D(-y, x, X)
```

```
ϕ = x*y
(ϕ.diff(x)-Vx).simplify() = 2*y
(ϕ.diff(y)-Vy).simplify() = 0
```

如观察到的，所找到的函数未能通过测试，表明它不是一个真正的势函数。

还需注意，`find_potential_f2D()` 首先对 $x$ 积分，然后对 $y$ 积分，这可能并非总是最优的顺序。对于某些场，通过颠倒积分顺序可能找到正确的势函数。这可以通过交换分量 $V_x$ 和 $V_y$ 而无需修改代码来实现。

## 3.4.11 案例研究：构建梯度场

假设二维场的分量函数具有以下特征：

-   情况 1：其中一个分量是常数。
-   情况 2：两个分量函数都是线性的。

确定这两种情况下梯度场和势函数的可能公式。

**解：考虑情况 1。** 假设向量场的 x 分量是常数，用符号变量 c 表示，y 分量是用符号函数 $F_y$ 表示的未知函数。使用 `find_potential_f2D()`，我们可以找到势函数。以下代码片段执行此任务：

```python
x, y, c = symbols('x, y, c', real=True) # 定义变量
Fy = sp.Function('F_y')(y) # 定义未知函数
Fx = sp.Function('F_x')(x)

Vx = c; Vy = Fy # 定义向量场
ϕ = find_potential_f2D(c, Fy, X)
display(Math(f"\text{{The potential function ϕ}}={latex(ϕ)}"))
```

```
ϕ = c*x + Integral(F_y(y), y)
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0
```

势函数 $\phi = cx + \int F_y(y) dy$

情况 1 的梯度场的势函数为

$\phi(x, y) = cx + \int F_y(y) dy$
或 $\phi(x, y) = cy + \int F_x(x) dx$

其中 c 是任意常数。对应的向量场函数为

$F(x, y) = [c, F_y]$ 或 $F(x, y) = [F_x, c]$

```python
# 检查：
Vx = Fx; Vy = c # 定义向量场
ϕ = find_potential_f2D(Vx, Vy, X) # 求其势函数
display(Math(f" \text{{The potential function ϕ}}={latex(ϕ)}"))
```

```
ϕ = c*y + Integral(F_x(x), x)
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0
```

势函数 $\phi = cy + \int F_x(x) dx$

我们得出以下**结论**：

> 如果任一分量函数是常数，则该场是梯度场，势函数将是 cx 加上 $F_y$ 的反导数，或 cy 加上 $F_x$ 的反导数，前提是反导数存在。

**解：考虑情况 2。** 假设向量场的两个分量是独立的、一般的线性函数。我们可以符号化地定义这些函数，并使用 `find_potential_f2D()` 来确定势函数。以下代码片段完成了此任务：

```python
x, y = symbols('x, y', real=True) # 定义变量
X = sp.Matrix([x, y])
a1, b1, c1 = symbols('a1, b1, c1', real=True) # 定义常数
a2, b2, c2 = symbols('a2, b2, c2', real=True)
Fx = sp.Function('F_x')(x,y) # 定义未知函数
Fy = sp.Function('F_y')(x,y)

Fx = a1*x + b1*y + c1
Fy = a2*x + b2*y + c2
ϕ = find_potential_f2D(Fx, Fy, X)
display(Math(f" \text{{The potential function ϕ}}={latex(ϕ)}"))
```

```
ϕ = a1*x**2/2 + a2*x*y + b2*y**2/2 + c1*x + c2*y
(ϕ.diff(x)-Vx).simplify() = y*(a2 - b1)
(ϕ.diff(y)-Vy).simplify() = 0
```

势函数 $\phi = \frac{a_1 x^2}{2} + a_2 xy + \frac{b_2 y^2}{2} + c_1 x + c_2 y$

结果表明，如果 $a_2 = b_1$，则找到的函数是势函数。由于对称性，我们知道如果 $b_2 = a_1$，相应的函数也必须是一个势函数。因此，我们有

$$\phi(x, y) = \frac{a_1 x^2}{2} + \frac{b_2 y^2}{2} + c_2 y + x (b_1 y + c_1)$$

或

$$\phi(x, y) = \frac{a_2 x^2}{2} + \frac{b_1 y^2}{2} + c_1 y + x (a_1 y + c_2)$$

对应的向量场函数为

$$\mathbf{F}(x, y) = \begin{bmatrix} a_1 x + b_1 y + c_1 \\ b_1 x + b_2 y + c_2 \end{bmatrix} \quad \text{或} \quad \mathbf{F}(x, y) = \begin{bmatrix} a_2 x + a_1 y + c_2 \\ a_1 x + b_1 y + c_1 \end{bmatrix}$$

其中 $a_1, b_1, c_1$ 和 $a_2, b_2, c_2$ 是任意常数。让我们使用以下代码片段来确认这一切：

```
1 # Check:
2 Vx = a1*x + b1*y + c1 # define vector field
3 Vy = b1*x + b2*y + c2 # set a2 = b1
4 ϕ = find_potential_f2D(Vx, Vy, X) # find its potential
5 display(Math(f"\text{{The potential function ϕ}}={latex(ϕ)}"))
```

$$\phi = a1*x**2/2 + b2*y**2/2 + c2*y + x*(b1*y + c1)$$
$$(\phi.diff(x)-Vx).simplify() = 0$$
$$(\phi.diff(y)-Vy).simplify() = 0$$

势函数 $\phi = \frac{a_1 x^2}{2} + \frac{b_2 y^2}{2} + c_2 y + x (b_1 y + c_1)$

```
1 # Check:
2 Vx = a2*x + a1*y + c2 # swap Vx with Vy, and set b2 = a1
3 Vy = a1*x + b1*y + c1
4 ϕ = find_potential_f2D(Vx, Vy, X) # find its potential
5 display(Math(f"\text{{The potential function ϕ}}={latex(ϕ)}"))
```

$$\phi = a2*x**2/2 + b1*y**2/2 + c1*y + x*(a1*y + c2)$$
$$(\phi.diff(x)-Vx).simplify() = 0$$
$$(\phi.diff(y)-Vy).simplify() = 0$$

势函数 $\phi = \frac{a_2 x^2}{2} + \frac{b_1 y^2}{2} + c_1 y + x (a_1 y + c_2)$

我们得出以下结论：

> 如果分量函数是线性的，那么当第二个分量函数中 $x$ 的系数等于第一个分量函数中 $y$ 的系数时，该向量场就是梯度向量场。

## 3.4.12 常用梯度场列表

以下是 ChatGPT 提供的常用梯度场列表：

| 场 | 梯度场 |
| :--- | :--- |
| 静电场（电场） | $\mathbf{E} = -\nabla\phi(\mathbf{r})$ |
| 引力场 | $\mathbf{g} = -\nabla V(\mathbf{r})$ |
| 热传导中的温度场 | $\mathbf{q} = -k\nabla T(\mathbf{r}, t)$ |
| 流体动力学中的压力梯度 | $\nabla P(\mathbf{r}, t)$ |
| 扩散中的浓度梯度 | $\mathbf{J} = -D\nabla C(\mathbf{r}, t)$ |
| 力学中的势能梯度 | $\mathbf{F} = -\nabla U(\mathbf{r})$ |
| 磁标量势 | $\mathbf{B} = -\nabla\phi_m(\mathbf{r})$ |
| 热力学中的化学势 | $\mathbf{F}_{\text{diffusion}} = -\nabla\mu(\mathbf{r}, t)$ |
| 地理学中的高度或海拔梯度 | $\nabla h(\mathbf{r})$ |
| 光学中的波前梯度（程函方程） | $\mathbf{k} = \nabla S(\mathbf{r})$ |

## 3.5 总能量守恒

当引力场对质量 ($m$) 做功时，质量速度的变化会导致其动能的变化。根据牛顿定律，力所做的功可以计算为

$$\int_a^b \mathbf{F} \cdot d\mathbf{R} = \int m \frac{d\mathbf{v}}{dt} \cdot \mathbf{v} dt = \frac{1}{2} m [\mathbf{v} \cdot \mathbf{v}]_a^b = \frac{1}{2} m \|\mathbf{v}(b)\|^2 - \frac{1}{2} m \|\mathbf{v}(a)\|^2$$

另一方面，所做的功也可以使用引力场的势函数来求得：

$$\int_a^b \mathbf{F} \cdot d\mathbf{R} = -\int_a^b d\phi = \phi(a) - \phi(b)$$

其中 $\phi$ 是势函数。负号是因为引力所做的功会减少势能。

由于公式 (3.47) 和 (3.48) 必须相等，我们得到

$$\frac{1}{2}m\|\mathbf{v}(b)\|^2 - \frac{1}{2}m\|\mathbf{v}(a)\|^2 = \phi(a) - \phi(b) \quad (3.49)$$

重新整理可得

$$\underbrace{\frac{1}{2}m\|\mathbf{v}(b)\|^2 + \phi(b)}_{\text{b 点的总能量}} = \underbrace{\frac{1}{2}m\|\mathbf{v}(a)\|^2 + \phi(a)}_{\text{a 点的总能量}} \quad (3.50)$$

其中总能量是动能 $\frac{1}{2}m\|\mathbf{v}(\cdot)\|^2$ 和势能 $\phi(\cdot))$ 之和。公式 (3.50) 表明 **总能量是守恒的**。

## 3.6 向量场穿过曲线的通量

我们已经知道如何测量力场沿曲线所做的功，如图 3.12(a) 所示。这次，我们将测量向量场（例如速度场）穿过曲线的通量。通量是在旋转 $90^\circ$ 的方向上测量的，如图 3.12(b) 所示。

考虑一个流动介质的速度场。穿过曲线 $\mathcal{C}$ 的流量，称为通量 $q$，应该是点积的积分：

$$q = \int_{\mathcal{C}} \mathbf{V} \cdot \mathbf{n} \, \mathrm{d}s \quad (3.51)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_89_0.png)

其中 **n** 是 $\mathcal{C}$ 上点 $(x, y)$ 处的向外单位法向量，$\mathrm{d}s$ 是 $\mathcal{C}$ 上点 $(x, y)$ 处的微分长度。公式 (3.51) 阐明了以下几点：

1.  如果 $(x, y)$ 处的 **V** 垂直于 **n**，则不会有物质流过 $\mathcal{C}$，因此穿过 $\mathcal{C}$ 的通量为零。
2.  如果 **V** 与 **n** 方向相同，则通量为 $|\mathbf{V}|\mathrm{d}s$（流出区域 $\mathcal{D}$），方向为 **n** 的方向。
3.  如果 **V** 与 **n** 方向相反，则通量为 $-|\mathbf{V}|\mathrm{d}s$（流入区域 $\mathcal{D}$），方向与 **n** 相反。
4.  否则，只有 **V** 在 **n** 方向上的分量对穿过 $\mathcal{C}$ 的通量有贡献。因此，公式 (3.51) 中给出的点积产生一个标量 $q$。如果 $q$ 为正，则介质流出；否则，介质流入。

### 3.6.1 曲线上的法向量

如图 3.12(b) 所示，法向量 **n** 是切向量 **t**（或 $\mathrm{d}\mathbf{r}/\mathrm{d}s$）顺时针旋转 $90^\circ$ 得到的。因此，**n** 可以使用旋转矩阵 **R** 来获得，如公式 (2.16) 所示：

$$\mathbf{R} = \begin{bmatrix} \cos(-90^\circ) & -\sin(-90^\circ) \\ \sin(-90^\circ) & \cos(-90^\circ) \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} \quad (3.52)$$

因此，法向量 **n** 通过以下方式获得：

$$\mathbf{n}\mathrm{d}s = \mathbf{R}(\mathrm{d}\mathbf{r}) = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} \begin{bmatrix} \mathrm{d}x \\ \mathrm{d}y \end{bmatrix} = \begin{bmatrix} \mathrm{d}y \\ -\mathrm{d}x \end{bmatrix} \quad (3.53)$$

注意，这里的旋转导致 $\mathrm{d}x$ 和 $\mathrm{d}y$ 交换了位置，并且 $\mathrm{d}x$ 的符号发生了变化。

接下来，使用公式 (3.53)，公式 (3.51) 变为

$$q = \int_{\mathcal{C}} \mathbf{V} \cdot \mathbf{n}\mathrm{d}s = \int_{\mathcal{C}} V_x \mathrm{d}y - V_y \mathrm{d}x \quad (3.54)$$

它测量的是从区域 $\mathcal{D}$ 的曲线 $\mathcal{C}$ 流出的总通量 $q$。这里的通量是一个标量，这与传输问题中的通量概念不同，后者的通量可以是标量函数的梯度，因此是一个向量。

让我们看一些例子。

### 3.6.2 示例：引力场穿过曲线的通量

考虑在第 3.2.3 节示例中研究的引力场和图 3.8 中显示的相同曲线。向量场由公式 (3.18) 给出，那里定义的所有变量都可以使用（你可能需要先回顾第 3.2.3 节中的示例，然后执行以下代码片段）。引力场的通量可以使用以下代码片段计算。首先，考虑垂直曲线 $C_1$：

```
1 # Curve C1:
2 x_ = 0*t                                    # x_: x given in t
3 y_ = t                                      # y_: y given in t
4 dic = {x:x_, y:y_}                          # for later substitution
5 dnds = sp.Matrix([y_.diff(t), -x_.diff(t)]) # normal vector on C
6
7 # Use the components formula:
8 q_C1 = integrate(Gx.subs(dic),(t, H, 0))    # only need the y-component
9 display(Math(f" \text{{Flux of the gravity force across C1, \n10                                        via components formula = }} {latex(q_C1)} "))
11
12 # Use the dot-product formula:
13 q_C1 = integrate((Gv.T@dnds).subs(dic), (t, H, 0))[0]
14 display(Math(f" \text{{Flux of the gravity force across C1, \n15                                        via dot-product formula = }} {latex(q_C1)} "))
```

通过分量公式计算的引力穿过 $C_1$ 的通量 = 0
通过点积公式计算的引力穿过 $C_1$ 的通量 = 0

我们得到了预期的零，因为引力场是垂直的，曲线 $C_1$ 也是垂直的。不可能有任何通量穿过这条曲线。

接下来，考虑曲线 $C_2$，它是上半平面右侧的一个半圆：

```
1 R, y0 = symbols('R, y0', positive=True)
2 θ = symbols('θ ', real=True)
3 H = 100; R = H/2  #(m)
4 x_ = R*sp.cos(θ)                          # Cartesian-polar mapping
5 y_ = y0 + R*sp.sin(θ)
6
7 dnds = sp.Matrix([y_.diff(θ), -x_.diff(θ)])
8 q_C2 = sp.integrate((Gv.T@dnds).subs(dic), (θ, sp.pi/2, -sp.pi/2))[0]
9 display(Math(f" \text{{Flux of the gravity force across C2,\n10                                        via dot-product formula = }} {latex(q_C2)}"))
```

通过点积公式计算的引力穿过 $C_2$ 的通量 = 0

通量仍然为零。垂直的引力场流入曲线的上半部分，并从下半部分流出（见图 3.8）。因此，净通量变为零。

如果半圆曲线只包括上半部分（圆的四分之一）或下半部分，我们得到以下结果：

## 3.6.3 示例：自旋场穿过曲线的通量

考虑与公式 (3.23) 中定义的相同自旋场。我们希望计算该场的通量，考虑图 3.8 中给出的相同曲线。

**解：** 我们使用公式 (3.54) 和第 3.2.4 节示例中的相同数据。首先，对于曲线 $C_1$，我们使用以下代码片段计算通量：

```python
Fx = -y                                    # force in the x-direction
Fy =  x                                    # force in the y-direction
Fv = sp.Matrix([Fx, Fy])                   # force vector

x_ = 0*t                                   # use parameter t
y_ = t                                     # y = t
dic = {x:x_, y:y_, R:50}
dnds = sp.Matrix([y_.diff(t), -x_.diff(t)]) # normal vector on C

# use the two components:
q_C1 = integrate(Fx.subs(dic),(y,H,0))-integrate(Fy.subs(dic),(x,0,0))
q_C1 = q_C1.subs(t, y)                     # substitute t back with y
display(Math(f"\text{{Flux of the spin field across C$1$,\nvia component formula = }} {latex(q_C1)}"))

# use the dot-product:
q_C1 = integrate((Fv.T@dnds).subs(dic), (y, H, 0))[0]
q_C1 = q_C1.subs(t, y)                     # substitute t back with y
display(Math(f"\text{{Flux of the spin field across C$1$,\nvia dot-product = }} {latex(q_C1)}"))
```

通过分量公式计算的自旋场穿过 $C_1$ 的通量 = $100y$
通过点积计算的自旋场穿过 $C_1$ 的通量 = $100y$

我们使用两种公式得到了相同的正值。结果是合理的，因为自旋场确实沿着其法线方向穿过曲线 $C_1$，并流出由曲线 $C_1$ 和 $C_2$ 所围成的区域。

让我们将半圆 $C_2$ 的中心改为 $(0,0)$，然后使用以下代码片段计算通量：

```python
Fx = -y # force in the x-direction
Fy = x # force in the y-direction
Fv = sp.Matrix([Fx, Fy]) # force vector

x_ = R*sp.cos(theta) # Cartesian-polar mapping
y_ = R*sp.sin(theta) # y0=0, semi-circle center is moved to (0,0)

dnds = sp.Matrix([y_.diff(theta), -x_.diff(theta)])

# Use the semi-circle curve with center at (0,0):
Q_C2 = sp.integrate((Gv.T@dnds).subs(dic), (theta, sp.pi/2, -sp.pi/2))[0]
display(Math(f" \text{{Flux of the spin field across C$_2$ with (0,0)
as its center, via dot-product formula = }} {latex(Q_C2)}"))
```

以 $(0,0)$ 为中心的自旋场穿过 $C_2$ 的通量（通过点积公式计算）= 0

这次我们得到了零，因为自旋场是沿着半圆曲线旋转的。没有任何东西穿过它。

这些例子引出了以下理解：

> 在评估穿过曲线的通量时，除了曲线的大小外，矢量场的方向和曲线的方向对于确定其值也至关重要。

## 3.7 亥姆霍兹分解

亥姆霍兹分解被视为矢量微积分的基本定理。它指出，在单连通三维域中足够光滑的任何矢量场 $\mathbf{F}$ 都可以分解为一个无旋分量和一个无散分量。无旋场可以写成标量势 $\phi$ 的梯度，无散场可以写成矢量势 $\mathbf{A}$ 的旋度。因此，亥姆霍兹分解可以表示为

$$\mathbf{F}(x, y, z) = -\underbrace{\nabla \phi(x, y, z)}_{\text{无旋}} + \underbrace{\nabla \times \mathbf{A}(x, y, z)}_{\text{无散}} \quad (3.55)$$

其中 $\phi$ 是标量势，$\mathbf{A}$ 是给定 $\mathbf{F}$ 的矢量势。使用公式 (2.28)，很容易确认 $\nabla \phi(x, y, z)$ 确实是无旋的；使用公式 (2.29)，可以轻松确认 $\nabla \times \mathbf{A}(x, y, z)$ 是无散的。

公式 (3.55) 是一组偏微分方程。求解 $\phi$ 和 $\mathbf{A}$ 的解析形式可能具有挑战性；因此，我们通常采用数值方法。以下介绍了一种基于 ChatGPT 建议修改的代码和流程，用于数值求解给定二维矢量场的 $\phi$ 和 $\mathbf{A}$。它使用了一种称为快速傅里叶变换（FFT）的技术，这是一种广泛用于求解偏微分方程（以及其他应用）的方法 [6]。我们尚未讨论它，将直接使用 SymPy 提供的 FFT 方法。其核心思想是将给定的矢量场变换到频域，在频域中求解标量势，然后通过逆变换获得散度分量。最后，无旋分量是原始场与无散场之差。详细流程在下一节中描述。

### 3.7.1 求解标量势和矢量势的流程

1.  **网格和矢量场设置**
    -   代码使用 `numpy.meshgrid` 定义了一个具有 `nx` 乘以 `ny` 个点的二维网格。`X` 和 `Y` 是分别对应于 `x` 和 `y` 坐标的坐标网格。
    -   给定的矢量场 $\mathbf{F}$ 表示为一个形状为 `(nx, ny, 2)` 的单一三维 numpy 数组，其中前两个维度对应于空间维度，最后一个维度表示矢量分量 $F_x$ 和 $F_y$。

2.  **FFT**
    -   使用 `scipy.fftpack.fftn` 计算矢量场 $\mathbf{F}$ 的傅里叶变换。这将矢量场变换到频域，在频域中微分和积分等操作变为代数（乘法）运算。
    -   使用 `scipy.fftpack.fftfreq` 计算频率分量。这给出了 $x$ 和 $y$ 方向的波数 $k_x$ 和 $k_y$。

3.  **计算标量势 $\phi$**
    -   在频域中，矢量场的散度（需要微分）就是波数矢量 $\mathbf{k}$ 与傅里叶变换后的矢量场分量的点积。
    -   标量势 $\phi$ 通过将散度除以波数幅值的平方 $k^2 = k_x^2 + k_y^2$ 获得。此步骤得到 $\phi$ 的傅里叶变换。

4.  **计算无旋分量（$\phi$ 的梯度）**
    -   $\phi$ 在频域中的梯度通过将 $\phi$ 乘以波数分量 $k_x$ 和 $k_y$ 获得。
    -   无旋分量（$\phi$ 的梯度）通过使用逆傅里叶变换 `ifftn` 变换回空间域获得。

5.  **计算无散分量（矢量势的旋度）**
    -   无散分量通过在频域中从原始矢量场减去无旋分量来计算。
    -   最后，使用 `ifftn` 变换回空间域以获得无散分量。

6.  **可视化**
    -   使用 `plt.quiver` 绘制原始矢量场、无旋分量和无散分量，该函数将矢量场显示为网格上的箭头。

请注意，当使用 FFT 时，它假设场具有周期性。因此，需要注意，违反此假设可能导致错误。在流程中始终包含检查所获得解的方法总是一个好习惯。

让我们看一些例子。首先，给出一个 Python 函数如下：

## 3.7.2 示例：矢量场的亥姆霍兹分解

本示例计算一个由径向场和自旋场组合而成的矢量场的亥姆霍兹分解：

$$\mathbf{F}_{rs} = \begin{bmatrix} x \\ y \end{bmatrix} + \begin{bmatrix} -y \\ x \end{bmatrix} = \begin{bmatrix} x - y \\ y + x \end{bmatrix} \qquad (3.56)$$

对于这个简单的场，我们已知无旋场和无散场的预期结果。因此，它为我们的代码提供了一个良好的测试。我们将使用 `helmholtz_decomposition_2d()` 来执行分解。以下代码片段定义了一个标准的正方形区域，然后执行分解：

```python
# Examples: 2D vector field F (2D grid, 2 components)
nx, ny = 32, 32 # 64, 64    # mesh grid density, multiples of 8 for FFT
d = 1 # np.pi/2
x = np.linspace(-d, d, nx)                    # domain of F
y = np.linspace(-d, d, nx)
X, Y = np.meshgrid(x, y, indexing='ij')        # generate mesh grid

# The given vector field (you may use your own vector field)
F = np.zeros((nx, ny, 2))
F[..., 0] = X-Y # np.sin(Y)                   # an r + s field, F_x component
F[..., 1] = X+Y # np.cos(X)                   # F_y component

# Decomposition using FFT:
dx = x[1] - x[0]; dy = y[1] - y[0]            # Grid spacing
grad_ϕ, curl_A = helmholtz_decomposition_2d(F, dx)
F_recov = grad_ϕ + curl_A                     # compute the recovered field
```

以下 Python 函数将四个矢量场绘制在一起：原始场、无旋分量、无散分量以及恢复场（即无旋分量和无散分量之和）：

```python
# Function to plot the vector fields:
def plot_vector_field(X, Y, U, V, k, title, scale=5):
    plt.subplot(2, 2, k)
    mag = np.sqrt(U**2 + V**2)                  # to normalize the arrows
    plt.quiver(X, Y, U, V, mag, scale=scale, scale_units='xy')
    plt.title(title)                            #,cmap=cm.jet)
    if k==3 and k==4: plt.xlabel('x')
    if k==1 and k==3: plt.ylabel('y')
    plt.axis('equal')
    plt.grid(True)
```

以下代码片段绘制这四幅图：

```python
from matplotlib import cm # needed for the plots
plt.figure(figsize=(6, 6)) # plot the results
plt.ioff() #plt.ion()#
plot_vector_field(X, Y, F[..., 0], F[..., 1], \
                 1, 'Original Field', scale=5)
plot_vector_field(X, Y, F_recov[..., 0], F_recov[..., 1], \
                 2, 'Recovered Field', scale=5)

plot_vector_field(X, Y, grad_ϕ[..., 0], grad_ϕ[..., 1], \
                 3, 'Curl-Free', scale=5)
plot_vector_field(X, Y, curl_A[..., 0], curl_A[..., 1], \
                 4, 'Divergence-Free', scale=5)

plt.savefig('imagesVC/HelmDecomp_rs.png', dpi=500) # save to file
#plt.show()
```

这四个矢量场——原始场、无旋场、无散场和恢复场——绘制在图 3.13 中。

如图所示，我们获得了无旋和无散矢量场的正确分布。这些分量的和恢复了原始矢量场。

为了定量检查分解场的准确性，我们计算了区域内无旋场的最大旋度和无散场的最大散度。我们期望这些值很小，并且随着网格密度的增加而减小。计算按以下步骤进行：

1.  使用以下公式计算区域内原始场的范数：

$$\|\mathbf{F}\| = \sqrt{F_x^2 + F_y^2}$$

这用作计算相对误差的基准。

2.  使用以下公式计算区域内某点的最大旋度和散度：

$$\text{curl}_{\text{max}} = \max |\text{curl}(\text{grad}\_\phi)|$$
$$\text{div}_{\text{max}} = \max |\text{div}(\text{curl}\_\mathbf{A})|$$

![](img/8b8f943276b1bc59714398e29e4a5e06_99_0.png)

图 3.13. 组合径向场和自旋场的亥姆霍兹分解结果：(a) 原始场，(b) 恢复场，(c) 无旋场，(d) 无散场。

3.  使用以下公式计算最大相对误差 $E$：

$$E_{\text{curl-free}} = \frac{\text{curl}_{\text{max}}}{\text{mean}(\|\mathbf{F}\|)}$$
$$E_{\text{divergence-free}} = \frac{\text{div}_{\text{max}}}{\text{mean}(\|\mathbf{F}\|)}$$
(3.59)

以下是用于上述计算的两个实用函数：

```python
def compute_curl_2d(F, dx):
    # Compute the partial derivatives
    dFy_dx = np.gradient(F[..., 1], dx, axis=0)
    dFx_dy = np.gradient(F[..., 0], dx, axis=1)
    curl_F = dFy_dx - dFx_dy  # Curl in 2D

    return curl_F

def compute_divergence_2d(F, dx):
    # Compute the partial derivatives
    dFx_dx = np.gradient(F[..., 0], dx, axis=0)
    dFy_dy = np.gradient(F[..., 1], dx, axis=1)
    div_F = dFx_dx + dFy_dy  # Divergence

    return div_F
```

计算误差的代码片段如下：

```python
# Compute relative errors:
norm_F = np.sqrt(F[..., 0]**2 + F[..., 1]**2)
mean_norm_F = np.mean(norm_F)  # the base for comparison

curl_of_curl_free = compute_curl_2d(grad_phi, dx)
curl_max = np.max(np.abs(curl_of_curl_free))

div_of_div_free = compute_divergence_2d(curl_A, dx)
div_max = np.max(np.abs(div_of_div_free))

E_curl_free = curl_max / mean_norm_F
E_div_free = div_max / mean_norm_F

# Output the results
print("Relative Error for the curl-free component = ", E_curl_free)
print("Relative Error for the divergence-free component = ", E_div_free)
```

Relative Error for the curl-free component = 3.082170560448474e-15
Relative Error for the divergence-free component = 4.623255840672711e-15

发现的误差水平接近机器精度。

此外，我们知道无旋分量和无散分量应该是正交的。这可以通过以下步骤验证：

$$\langle \mathbf{F}_{\text{curl-free}}, \mathbf{F}_{\text{div-free}} \rangle = \int \mathbf{F}_{\text{curl-free}} \cdot \mathbf{F}_{\text{div-free}} \, dV = 0 \qquad (3.60)$$

其中 $\mathbf{F}_{\text{curl-free}}$ 是无旋分量场，$\mathbf{F}_{\text{div-free}}$ 是无散分量场。这意味着无旋分量和无散分量的点积在整个区域上积分应等于零。

以下代码片段检查这一点：

```python
# Compute the dot product at each grid point
dot_product = np.sum(grad_ϕ*curl_A, axis=-1)

# Integrate over the domain (sum all values, multiply by dx*dy)
orthogonality = np.sum(dot_product) * dx*dy

print(" Orthogonality check (close to zero?):", orthogonality)
```

Orthogonality check (close to zero?): 4.285272420182241e-16

如图所示，亥姆霍兹分解已成功分离了混合的径向场和自旋场，达到了接近机器精度的准确性。

现在，让我们分解一个更复杂的场。

## 3.7.3 示例：正弦场的亥姆霍兹分解

在本示例中，我们计算一个由正弦和余弦函数组成的正弦场的亥姆霍兹分解：

$$\mathbf{F}_{sc} = \begin{bmatrix} \sin(y) \cos(x) \\ \cos(x) \sin(y) \end{bmatrix} \quad (3.61)$$

对于这个场，我们没有无旋分量或无散分量的精确形式。让我们使用以下代码片段进行数值亥姆霍兹分解：

```python
# Examples: 2D vector field F (2D grid, 2 components)
nx, ny = 256,256 #1024, 1024 # 512, 512 #128, 128 #32, 32 #64, 64 #
d = 2*np.pi
x = np.linspace(0, d, nx) # domain of F, must match the
y = np.linspace(0, d, ny) # periodicity of the field
X, Y = np.meshgrid(x, y, indexing='ij') # generate mesh grid

# The given vector field (you may use your own vector field)
F = np.zeros((nx, ny, 2))
F[..., 0] = np.sin(Y) * np.cos(X) # np.sin(Y)
F[..., 1] = np.cos(X) * np.sin(Y) # np.cos(X)

# Numerical decomposition
dx = x[1] - x[0] # Grid spacing needed for FFT
grad_ϕ, curl_A = helmholtz_decomposition_2d(F, dx)
F_recov = grad_ϕ + curl_A
```

plt.figure(figsize=(6, 6)) # 绘制结果
plt.ioff() #plt.ion()#

hx = int((nx+1)/2); hy = int((ny+1)/2)
k = 4 # 跳过点，减少要打印的箭头数量
Xh = X[:hx:k, :hy:k]; Yh = Y[:hx:k, :hy:k]
plot_vector_field(Xh, Yh, F[:hx:k, :hy:k, 0], F[:hx:k, :hy:k, 1], 1, '原始场', scale=2)
plot_vector_field(Xh, Yh, F_recov[:hx:k, :hy:k, 0], F_recov[:hx:k, :hy:k, 1], 2, '恢复场', scale=2)

plot_vector_field(Xh, Yh, grad_phi[:hx:k, :hy:k, 0], grad_phi[:hx:k, :hy:k, 1], 3, '无旋场', scale=1)
plot_vector_field(Xh, Yh, curl_A[:hx:k, :hy:k, 0], curl_A[:hx:k, :hy:k, 1], 4, '无散场', scale=1)

plt.savefig('imagesVC/HelmDecomp_sc.png', dpi=500) # 保存到文件
#plt.show()

这四个向量场：原始场、无旋场、无散场和恢复场，绘制在图3.14中。

以下代码片段计算分解场的相对误差：

```python
# 计算相对误差：
norm_F = np.sqrt(F[..., 0]**2 + F[..., 1]**2)
mean_norm_F = np.mean(norm_F) # 用于比较的基准

curl_of_curl_free = compute_curl_2d(grad_phi, dx)
curl_max = np.max(np.abs(curl_of_curl_free))

div_of_div_free = compute_divergence_2d(curl_A, dx)
div_max = np.max(np.abs(div_of_div_free))

E_curl_free = curl_max / mean_norm_F
E_div_free = div_max / mean_norm_F

# 输出结果
print("无旋分量的相对误差 = ", E_curl_free)
print("无散分量的相对误差 = ", E_div_free)
```

无旋分量的相对误差 = 0.010610733652569617
无散分量的相对误差 = 0.010610733652571588

对于这个正弦向量场，在256 × 256的网格下，误差水平约为1.06%。可以通过增加网格密度来降低此误差。当使用更密集的$512 \times 512$网格时，误差降至$0.53\%$。进一步将网格增加到$1024 \times 1024$，误差降至$0.267\%$。鼓励读者尝试不同的网格密度。请注意，计算速度非常快——即使在$1024 \times 1024$的网格上，在作者的旧笔记本电脑上完成计算也只需不到一秒钟。

接下来，让我们验证无旋分量和无散分量的正交性：

```python
# 计算每个网格点的点积
dot_product = np.sum(grad_phi * curl_A, axis=-1)

# 在整个区域上积分（求和所有值，乘以dx*dy）
orthogonality = np.sum(dot_product) * dx * dy

print(" 正交性检查（接近零？）:", orthogonality)
```

正交性检查（接近零？）: 1.4784748852176195e-11

如上所示，正交性非常好，Helmholtz分解已成功分离了正弦向量场。

以上示例表明，Helmholtz分解可以应用于光滑向量场。鼓励读者使用提供的代码分解其他场。由于我们采用的是数值方法，只要函数足够光滑，向量场的复杂性就不是主要问题。然而，验证所获得的数值解至关重要。

需要指出的是，使用示例进行的数值研究并不能构成对该定理的证明。无论检查了多少正例，我们都无法最终证明该定理在所有情况下都成立。关于Helmholtz分解及其唯一性的严格理论证明可以在Helmholtz分解（https://en.wikipedia.org/wiki/Helmholtz_decomposition）中找到。

直观上，Helmholtz分解定理非常合理。我们知道任何向量都可以分解为两个正交的向量分量。只要函数足够光滑以进行微分，就没有理由认为一个向量函数不能分解为两个正交的向量分量函数（无旋和无散）。

## 3.8 结语

本章详细探讨了二维向量函数的曲线积分。介绍了各种公式、技术和Python代码，用于分析向量函数沿其定义域内曲线或穿过曲线的效果。特别考察了两种主要效应：功和通量。前者衡量梯度场（无旋场）的效果，后者衡量螺线管场（无散场）的效果。我们还讨论了将任意场分解为正交的无旋和无散分量的Helmholtz分解技术。本章以以下几点作为总结：

- 1. 向量场沿曲线所做的功，是通过向量场与曲线切向量的点积沿曲线积分得到的。这产生一个标量被积函数，可以使用参数化技术进行计算。
- 2. 向量场穿过曲线的通量，是通过向量场与曲线法向量的点积沿曲线积分得到的。这也产生一个标量被积函数，可以使用参数化技术进行计算。
- 3. 功和通量在数学上衡量了给定向量场相对于给定曲线的两个重要特征，直接与质量守恒定律相关联。
- 4. 向量场的方向和曲线的方向对于确定沿曲线的效果至关重要，曲线的大小也很重要。
- 5. 存在特殊且有用的场，例如梯度场，它具有势函数，其中势函数的梯度就是向量场本身。梯度场是保守的，这意味着场对运动粒子所做的功仅取决于粒子的初始和最终位置，而与所采取的路径无关。沿任何闭合曲线所做的功为零。
- 6. 在保守力场中，运动粒子的总能量（动能加势能）保持不变。
- 7. 提供了一个Python函数，用于在给定向量场是保守场的情况下，找到其势函数。
- 8. 提供了将任意光滑场数值分解为正交的无旋场和无散场的Helmholtz分解代码，以及误差评估方法。

下一章将讨论向量场的曲线积分如何与区域积分相关联，特别关注格林定理和守恒定律。

## 参考文献

- [1] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [5] G.R. Liu, *Machine Learning with Python: Theory and Applications*, World Scientific, New Jersey, 2023.
- [6] G.R. Liu and Z.C. Xi, *Elastic Waves in Anisotropic Laminates*, CRC Press, New York, 2001.

# 第4章

# 格林定理及其应用

```python
# 将光标放在此单元格中，然后按Ctrl+Enter导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 添加系统路径

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者的模块
importlib.reload(gr)           # 当grcodes被修改时，重新加载

init_printing(use_unicode=True) # 用于类似Latex的高质量打印
np.set_printoptions(precision=4, suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在上一章中，我们详细探讨了二维向量函数的曲线积分。我们推导了公式、技术和Python代码，使用曲线积分来评估两个主要效应：功和通量。本章讨论向量场的曲线积分如何与曲线所围成的区域积分相关联，重点介绍格林定理和守恒定律。

格林定理有两个版本：一个将沿曲线所做的功与向量场环量的区域积分联系起来，另一个将穿过曲线的通量与向量场散度的区域积分联系起来。前者对应于能量守恒定律，而后者对应于质量守恒定律。为方便讨论，前者称为格林环量定理，后者称为格林散度定理。本章将介绍这两个版本，并考察它们的共同点和差异。

此外，我们将利用格林定理，开发一种计算任意边数多边形面积的技术和代码。

我们还将研究无散度矢量场的特性，并提供寻找流函数的代码，这与上一章讨论的势函数相辅相成。这将引出对一种非常特殊类型的场的讨论，该场既是保守场又是无散度场。

本章的撰写参考了文献[1-3]中的教科书。维基百科页面，特别是关于积分（https://en.wikipedia.org/wiki/Integral）、曲面积分（https://en.wikipedia.org/wiki/Surface_integral）和格林定理（https://en.wikipedia.org/wiki/Green%27s_theorem）的页面，作为宝贵的补充参考。

演示示例的代码开发同时使用了NumPy和SymPy。与ChatGPT、Gemini和Bing的讨论也极大地帮助了编码和本章的准备工作。

## 4.1 沿边界和在区域上的格林定理

我们在文献[4]的第4章学习一维积分时讨论了微积分基本定理，其中一维积分被转换为原函数在两个边界点处的值。格林定理将这一基本概念扩展到二维积分，通过将二维区域积分转换为沿其边界的闭合曲线积分。

考虑两个任意可微函数 $M(x, y)$ 和 $N(x, y)$，定义在**单连通区域** $\mathcal{D}$ 中，该区域由闭合边界曲线 $\mathcal{C}$ 围成。格林定理表示为

$$\oint_{\mathcal{C}} (M \, \mathrm{d}x + N \, \mathrm{d}y) = \iint_{\mathcal{D}} \left( \frac{\partial N}{\partial x} - \frac{\partial M}{\partial y} \right) \mathrm{d}x \, \mathrm{d}y \qquad (4.1)$$

通常，我们还要求所有涉及的被积函数是可积的。由于假设函数 $M(x, y)$ 和 $N(x, y)$ 是可微的，这些被积函数通常是（黎曼）可积的，尽管我们可能并不总能找到它们原函数的解析形式。

由于方程(4.1)右侧的区域积分表示环量，方程(4.1)被称为**格林环量定理**。

### 4.1.1 区域及其边界曲线的条件

格林定理在以下条件下成立：

1.  **单连通区域**：该定理适用于单连通区域。如果一个区域内的任何闭合曲线都可以在不离开该区域的情况下收缩为一个点，则称该区域是单连通的。本质上，这意味着该区域没有孔洞，可以是凸的或凹的。
2.  **分段光滑边界曲线**：区域必须具有分段光滑的边界曲线。这要求边界由有限数量的光滑段组成，没有间隙或重叠。每一段都是光滑的，尽管在连接点处不要求光滑；但是，曲线必须保持连续。
3.  **扩展到三维**：分段光滑边界的概念自然地扩展到三维问题，其中区域具有分段光滑的边界曲面。该曲面由有限数量的光滑曲面段组成，虽然每一段都是光滑的，但连接曲线不需要是光滑的，但曲面必须是连续的。这个条件也将在第6章关于三维问题中使用。

附加说明：

-   函数 $M(x, y)$ 和 $N(x, y)$ 是任意的，不需要与矢量函数相关。唯一的要求是它们是（分段）可微的。虽然它们可以是矢量场的分量函数，但这并非必要。

### 4.1.2 格林定理的证明

证明分两步完成。首先，我们证明

$$\oint_C M \, dx = \iint_{\mathcal{D}} \left( -\frac{\partial M}{\partial y} \right) dx \, dy \quad (4.2)$$

然后使用类似的技巧和过程证明

$$\oint_C N \, dy = \iint_{\mathcal{D}} \frac{\partial N}{\partial x} dx \, dy \quad (4.3)$$

将 $M(x, y)$ 和 $N(x, y)$ 的两个已证明表达式相加，即可得到格林定理，如方程(4.1)所示。这支持了我们的论点，即 $M(x, y)$ 和 $N(x, y)$ 不一定需要相关，并且方程(4.2)和(4.3)各自独立成立。

**对方程的直观理解：** 这两个方程中存在一个清晰的模式，有助于直观理解。方程(4.2)中 $M(x, y)$ 在二维区域上的二重积分首先对 $y$ 积分，留下一个关于 $x$ 的单积分。由于这个积分现在是沿着二维区域的边界曲线进行的，在方程(4.3)中观察到类似的过程，其中 $N(x, y)$ 的二重积分首先对 $x$ 积分，留下一个沿边界曲线关于 $y$ 的单积分。

**严格证明：** 对于更严格的证明，考虑区域是凸的情况。围成区域 $\mathcal{D}$ 底部部分的边界曲线记为 $\mathcal{C}_B$，其曲线函数为 $S_B(x)$。围成 $\mathcal{D}$ 顶部部分的边界曲线是 $\mathcal{C}_T$，其曲线函数为 $S_T(x)$，如图4.1(a)所示。

方程(4.2)右侧的二重积分变为

$$\iint_{\mathcal{D}} \left(-\frac{\partial M}{\partial y}\right) \mathrm{d}x \mathrm{d}y = \int_{a}^{b} -\left[\int_{S_{B}(x)}^{S_{T}(x)} \frac{\partial M}{\partial y}(x, y) \mathrm{d}y\right] \mathrm{d}x$$
$$= \int_{a}^{b}\left[-M\left(x, S_{T}(x)\right)+M\left(x, S_{B}(x)\right)\right] \mathrm{d}x \quad (4.4)$$
$$= \int_{a}^{b} M\left(x, S_{B}(x)\right) \mathrm{d}x + \int_{b}^{a} M\left(x, S_{T}(x)\right) \mathrm{d}x$$

![](img/8b8f943276b1bc59714398e29e4a5e06_110_0.png)

**标准符号约定：** 注意我们始终遵循线积分的**标准符号约定**：正方向是逆时针方向，区域在左侧。

**分割闭合曲线积分：** 方程(4.2)左侧的闭合曲线积分可以分割成两个独立的曲线积分：一个沿边界曲线 $\mathcal{C}_B$，另一个沿边界曲线 $\mathcal{C}_T$。这种分解如下所示：

$$\oint_C M \, \mathrm{d}x = \int_{C_B} M \, \mathrm{d}x + \int_{C_T} M \, \mathrm{d}x$$
$$= \int_a^b M(x, S_B(x)) \, \mathrm{d}x + \int_b^a M(x, S_T(x)) \, \mathrm{d}x$$

这与方程(4.4)中得到的结果相同。因此，方程(4.2)得证。

为了证明方程(4.3)，我们使用类似的技巧。我们现在考虑 $\mathcal{D}$ 的左边界为 $\mathcal{C}_L$，边界函数为 $S_L(y)$，右边界为 $\mathcal{C}_R$，边界函数为 $S_R(y)$，如图4.1(b)所示。方程(4.3)右侧的二重积分可以转换为

$$\iint_{\mathcal{D}} \frac{\partial N}{\partial x} \, \mathrm{d}x \, \mathrm{d}y = \int_c^d \left[ \int_{S_L(y)}^{S_R(y)} \frac{\partial N}{\partial x}(x, y) \, \mathrm{d}x \right] \, \mathrm{d}y$$
$$= \int_c^d [N(S_R(y), y) - N(S_L(y), y)] \, \mathrm{d}y$$
$$= \int_c^d [N(S_R(y), y) + \int_d^c N(S_L(y), y)] \, \mathrm{d}y$$

接下来，方程(4.3)左侧的曲线积分为

$$\oint_C N \, \mathrm{d}y = \int_{C_R} N \, \mathrm{d}y + \int_{C_L} N \, \mathrm{d}y$$
$$= \int_c^d N(S_R(y), y) \, \mathrm{d}y + \int_d^c N(S_L(y), y) \, \mathrm{d}y$$

这与方程(4.6)中得到的结果相同，从而证明了方程(4.3)。这完成了在区域为凸的假设下格林定理的证明。

### 4.1.3 *子区域划分*

上述证明假设区域 $\mathcal{D}$ 是凸的，这允许我们沿单一方向进行积分而不离开区域。然而，对于凹区域，我们需要将区域划分为凸子区域，如图4.2(a)所示。

**凹转凸：** 分割过程始终允许格林定理应用于每个凸子区域。该定理的可加性和一致的符号约定确保了在整个凹区域上积分的结果与在各个凸子区域上积分的结果相同。当沿切割线积分时，相反方向的贡献相互抵消，如图4.2(a)所示。这种分割主要是证明格林定理对凹区域有效性的概念工具。在实际计算中，这种划分可能并不总是必要的。

**形成单连通子区域：** 对于带有孔洞的区域，它们不满足格林定理的条件，必须将区域划分为单连通子区域，如图4.2(b)所示。然后可以将格林定理分别应用于每个单连通子区域。沿孔洞边界的积分单独计算，并根据标准符号约定（逆时针方向为正，区域在左侧）进行适当的抵消。

**分段可微函数的区域细分：** 如果函数 $M$ 或 $N$ 是分段可微的，则积分区域应沿分隔各段的边界进行细分，以便在每个子区域内函数是可微的。在这种情况下，我们仍然要求

![](img/8b8f943276b1bc59714398e29e4a5e06_112_0.png)

**图4.2.** 子区域划分：(a) 一个凹区域被分割成两个凸子区域，以及 (b) 一个带孔的区域被分割成两个单连通子区域。

该函数在整个定义域上连续。这种定义域细分技术适用于所有涉及积分的分段可微函数，包括线积分、曲线积分、面积分和体积分。

式 (4.1) 左侧的线积分可以使用参数化技术来计算，如第 3 章所述。该积分表示向量场做的功。

右侧的体积分可以使用参考文献 [4] 第 5 章中的技术来计算。由于格林定理将这两个积分等同起来，因此可以根据具体问题选择更简单的方法。

## 4.1.4 格林定理的物理意义

这些积分的物理意义取决于问题的类型。例如，如果向量场 $\mathbf{V}$ 是一个力场 $\mathbf{F}$，其有两个分量函数 $F_x$ 和 $F_y$，则格林定理可以表示为

$$\oint_{\mathcal{C}} (F_x \, \mathrm{d}x + F_y \, \mathrm{d}y) = \iint_{\mathcal{D}} \left( \frac{\partial F_y}{\partial x} - \frac{\partial F_x}{\partial y} \right) \mathrm{d}x \, \mathrm{d}y \qquad (4.8)$$

如第 3 章所述，式 (4.8) 的左侧是力场沿闭合曲线 $\mathcal{C}$ 所做的功，该曲线包围了定义域 $\mathcal{D}$。问题是式 (4.8) 右侧的项代表什么。

## 4.1.5 力场的旋度

如第 2.8 节所述，式 (4.8) 的右侧代表旋度 $\mathbf{F}$ 的第三个分量，它对应于力场相对于 $z$ 轴的环量。由于我们考虑的是二维 $(x, y)$ 平面，对于式 (4.8) 唯一相关的旋度分量是 $(x, y)$ 平面内（相对于 $z$ 轴）的旋度。力场的格林定理的物理意义可以总结为

$$\underbrace{\oint_{\mathcal{C}} (F_x \, \mathrm{d}x + F_y \, \mathrm{d}y)}_{\text{沿 } \mathcal{C} \text{ 的总功}} = \underbrace{\iint_{\mathcal{D}} \left( \frac{\partial F_y}{\partial x} - \frac{\partial F_x}{\partial y} \right) \mathrm{d}x \, \mathrm{d}y}_{\text{在 } \mathcal{D} \text{ 内的总环量}} \qquad (4.9)$$

一个简单的例子在第 2 章中给出，其中二维 $(x, y)$ 平面中速度向量的旋度是相对于 $z$ 轴的角速度的两倍。另一个例子可以在参考文献 [3] 的第 9 章中找到，关于承受扭矩的圆形截面长杆，其中剪应力场的旋度是杆的扭转角（对于单位剪切模量）的两倍。

## 4.1.6 格林环量定理的图示证明

我们证明了格林环量定理，即式 (4.1)。本节提供了一个图示描述，以明确展示对积分域内向量函数环量相消的洞察，只留下沿边界曲线的向量函数的积分。

图 4.3 显示了一个离散化的定义域 $\mathcal{D}$，由 $\mathcal{C}$ 边界和小单元格组成。箭头表示沿每个单元格边的环量。很明显，同一边上的所有红色和蓝色箭头将相互抵消，因为每对红色和蓝色箭头具有相同的值（尽管我们不知道确切值）但方向相反。这种抵消发生在所有内部边上，只留下沿 $\mathcal{C}$ 边上的绿色箭头，如图 4.3 所示。

基于图 4.3，第 4.1 节中给出的严格证明可以轻松应用于由一列单元格（或一行单元格）形成的每个子域。注意，如果向量函数是分段可微的，那么划分两个分段的线应该是图 4.3 中的细分线之一。

## 4.1.7 检验格林环量定理的代码

为了高效地检验不同向量场的格林环量定理，我们编写了以下 Python 函数。该函数旨在执行的任务列在其文档字符串中：

![](img/8b8f943276b1bc59714398e29e4a5e06_114_0.png)

```python
def exam_GreensTheorem1(V, X, a):
    '''Examine a given vector field V that is differentiable over
    a circular domain. The code prints out:
    1 The circulation of the vector field V.
    2 The total circulation of the field over the circle.
    3 The total work by V along the boundary curve of the circle.
    4 Whether or not the Green's circulation theorem holds.
    The size of the circular domain is controlled by the radius a.
    '''
    r, θ = symbols('r, θ', real=True) # for integration in polar coord.
    x, y = X                          # unpack the Cartesian coordinates

    # Coordinate transformation, for integral on the closed circle C:
    xC = a*cos(θ);  yC = a*sin(θ)     # xC, yC are x,y on curve C
    dicC = {x:xC, y:yC}

    tds = Matrix([xC.diff(θ), yC.diff(θ)])  # tds = dr
    fIC = V.⊤tds                            # integrand for the curve integral
    fIC = fIC.subs(dicC)
    display(Math(f"\text{{ Integrand of the curve integral}}=\n    {latex(sp.simplify(fIC)[0])}"))
    Int = integrate
    Vts = Int(fIC, (θ,0,2*sp.pi)).simplify()[0]

    # Integral over the circular domain D:
    xD = r*cos(θ)                    # xD, yD are x,y in the circular Domain
    yD = r*sin(θ)
    dicD = {x:xD, y:yD}
    curl_V = gr.curl_vf(V, X).simplify()  # the curl in the Domain
    display(Math(f" \text{{ curl of the field}}={latex(curl_V)}"))

    fID = (curl_V*r).simplify()  # integrand in circular domain, detJ=r
    circulVD = Int(Int(fID.subs(dicD),(θ,0,2*sp.pi)),(r,0,a)).simplify()

    # print out the results:
    display(Math(f" \text{{Total work of the vector field along the \n    circular boundary}} = {latex(Vts)}"))
    display(Math(f" \text{{Total circulation over the circular domain\n    }}= {latex(circulVD)}"))
    print(f" Does Green's circulation theorem hold?{Vts==circulVD}")
```

## 4.1.8 示例：环量为零的位置场

考虑以下位置场：

$$\mathbf{r}_1 = \begin{bmatrix} x \\ y \end{bmatrix}; \quad \mathbf{r}_2 = \begin{bmatrix} x \\ y + 2a \end{bmatrix} \tag{4.10}$$

其中 $a$ 是用于评估格林定理的给定圆的半径。

证明以下内容：

1. 这些场是无旋的，且环量为零。
2. 以原点为中心的圆边界上的曲线积分等于圆域上的积分，格林定理成立。

**解：** 我们使用 `exam_GreensTheorem1()` 和以下代码片段来完成任务：

```python
x, y = symbols('x, y ', real=True)            # define variables
a = symbols('a', nonnegative=True)            # define variables
X = sp.Matrix([x, y])                         # the 2D coordinate vector

r1 = Matrix([x, y ])                           # the given vector field
exam_GreensTheorem1(r1, X, a)
```

曲线积分的被积函数 = 0
场的旋度 = 0
向量场沿圆边界的总功 = 0
圆域上的总环量 = 0
**格林环量定理成立吗？ True**

```python
r2 = Matrix([x, y+2*a ])                       # the given vector field
exam_GreensTheorem1(r2, X, a)
```

曲线积分的被积函数 = $2a^2 \cos(\theta)$
场的旋度 = 0
向量场沿圆边界的总功 = 0
圆域上的总环量 = 0
**格林环量定理成立吗？ True**

我们发现：

1. 二维位置场（径向流）的环量为零，因为整个空间的旋度为零。
2. 沿闭合圆所做的功也为零，等于定义域内的总环量。格林定理成立，因为 $0 = 0$。

这些发现也适用于 $\mathbf{r}_2$，这意味着在这些情况下径向流的中心无关紧要。这是因为这些位置场在整个空间中产生的旋度为零。

## 4.1.9 示例：二维引力场的检验

考虑第 3.6.2 节中研究的引力场。这里，我们检验一个圆域及其边界曲线。让我们使用相同的代码进行与前面示例相同的检验：

```python
m, g = symbols('m, g', positive=True) # mass and gravity

GFv = sp.Matrix([0*g, -m*g]) # vertical gravity field
exam_GreensTheorem1(GFv, X, a)
```

曲线积分的被积函数 = $-agm \cos(\theta)$
场的旋度 = 0
向量场沿圆边界的总功 = 0
圆域上的总环量 = 0
格林环量定理成立吗？ True

我们发现旋度为零，因此环量为零，因为引力场是常数，导致整个二维空间的环量为零。这导致体积分项的被积函数为零。曲线积分也为零（即使被积函数本身非零），因为曲线是闭合的，并且梯度场是保守的，如第 3 章所述。无论如何，格林定理成立。

## 4.1.10 示例：自旋场上的格林定理

考虑自旋场

$$\mathbf{s}_z = \begin{bmatrix} -y \\ x \end{bmatrix}; \quad \mathbf{s}_{r1} = \begin{bmatrix} -\frac{y}{r} \\ \frac{x}{r} \end{bmatrix}; \quad \mathbf{s}_{r2} = \begin{bmatrix} -\frac{y}{r^2} \\ \frac{x}{r^2} \end{bmatrix} \qquad (4.11)$$
其中 $r = \sqrt{x^2 + y^2}$。

对于每个场，执行以下**任务**：

1. 计算场的旋度。
2. 计算场沿以原点为中心的圆域的圆边界所做的功。
3. 计算旋度在圆域上的体积分。
4. 检查格林环量定理是否成立。

**场 $\mathbf{s}_z$ 的解：** 我们使用 `exam_GreensTheorem1()` 和下面的代码片段来完成任务。

## 4.1.11 违反可微性条件的后果

这一次，我们发现格林环量定理不再成立。原因是场 $\mathbf{s}_{r,2} = \left[-\frac{y}{r^2} \quad \frac{x}{r^2}\right]^\top$ 在 $(0, 0)$ 处存在奇点（也称为极点）。由于这个奇点，该向量场在原点处不可微，违反了我们最初为该定理设定的条件。在 `exam_GreensTheorem1()` 函数中，我们仍然计算了它的旋度，这错误地得出了一个零值。这个结果是不正确的，因为该定理本不应适用于不可微的向量函数，而代码反映了这一后果。

值得注意的是，曲线积分正确地捕捉到了极点的影响，其值为 $2\pi$，因为所使用的圆形曲线路径包围了极点。如果将区域 $\mathcal{D}$ 放置在除原点外的任何位置，该向量函数就变得可微，从而导致旋度为零，区域积分为零。在这种情况下，曲线积分也将为零，因为该场是一个梯度场，任何不包围任何极点的闭合曲线的通量都将为零，从而确保格林环量定理成立。

鼓励读者修改 `exam_GreensTheorem1()` 函数，使用排除原点的圆形区域进行检验，以进一步探索该定理在不同条件下的行为。

## 4.1.12 关于格林环量定理的注记

最后，有人可能会问，为什么场 $\mathbf{s}_{r1} = \left[-\frac{y}{r} \quad \frac{x}{r}\right]^\top$ 即使在 $r = 0$ 处也有一个极点，却仍然遵循格林环量定理。原因是这个极点是**可去的**。在这种情况下，分子 $x$ 和 $y$ 在 $r$ 趋近于零时以相同的速率趋近于零，有效地抵消了原点处的奇点。这使得该场表现良好，除了在原点处可能存在问题外，其他地方都是可微的，奇点在此处得到了缓解，从而允许格林环量定理在此背景下成立 [4]。

## 4.1.13 示例：混合场的格林定理

考虑一个由位置场和自旋场混合而成的场：

$$\mathbf{V} = \begin{bmatrix} x - y \\ y + x \end{bmatrix} \quad (4.12)$$

检验它的代码片段如下：

```python
Vx, Vy = symbols('V_x, V_y', real=True)
Vx = x-y; Vy = y+x
V = Matrix([Vx, Vy]) # an arbitrary field
exam_GreensTheorem1(V, X, a)
```

曲线积分的被积函数 = $a^2$
场的旋度 = 2
向量场沿圆形边界的总功 = $2\pi a^2$
圆形区域上的总环量 = $2\pi a^2$
**格林环量定理是否成立？成立**

可以看出，这些积分只捕捉到了场的环量部分。

## 4.1.14 示例：任意场的格林定理

考虑一个任意构造的向量场：

$$\mathbf{V} = \begin{bmatrix} -x^2y + x \\ x^2y \end{bmatrix} \quad (4.13)$$

检验它的代码如下：

```python
Vx, Vy = symbols('V_x, V_y', real=True)
Vx = -x**2*y+x; Vy = x**2
V = Matrix([Vx, Vy]) # an arbitrary field
exam_GreensTheorem1(V, x, a)
```

曲线积分的被积函数 =
$a^2 \left( a \cos^2(\theta) + \left( \frac{a^2 \sin(2\theta)}{2} - 1 \right) \sin(\theta) \right) \cos(\theta)$

场的旋度 = $x(x+2)$

向量场沿圆形边界的总功 = $\frac{\pi a^4}{4}$

圆形区域上的总环量 = $\frac{\pi a^4}{4}$

**格林环量定理是否成立？** 成立

这个非线性向量场具有复杂的、在区域内变化的环量，但格林定理仍然成立。曲线积分捕捉了场沿圆形边界所做的功，而区域积分捕捉了场的总环量。这两个积分是相等的。

上述示例得出的结论是，格林环量定理对任何可微的向量函数都成立。

## 4.2 格林定理的应用：面积计算

如前所述，函数 $N(x,y)$ 和 $M(x,y)$ 是任意的，唯一的条件是它们是可微的。因此，我们可以将它们设置为所需的形式。令 $M(x,y) = -y$ 和 $N(x,y) = x$，这代表一个旋度恒为 2 的自旋场。在这种情况下，格林定理，即公式 (4.1)，变为

$\oint_C (x \, dy - y \, dx) = 2 \iint_{\mathcal{D}} dx \, dy = 2A$ (4.14)

显然，右边仅仅是区域 $\mathcal{D}$ 面积 $A$ 的两倍。这意味着自旋场的旋度是场覆盖面积的两倍，这也是总环量。这为理解向量场的旋度提供了一个很好的视角。

现在，公式 (4.14) 左边的曲线积分可以用来计算给定区域的面积。

或者，也可以设置 $M(x, y) = 0$ 和 $N(x, y) = x$ 或 $M(x, y) = -y$ 和 $N(x, y) = 0$ 来计算 $A$。相应的公式分别为，

$$A = \oint_C x \, dy$$
$$A = \oint_C -y \, dx$$
(4.15)

让我们看一些例子。

### 4.2.1 示例：圆和椭圆的面积

以下代码使用公式 (4.15) 基于格林定理计算圆的面积：

```python
R = symbols('R ', positive=True)
x, θ = symbols('x, θ ', real=True)

# parameterize the circular curve with θ:
x = R*sp.cos(θ) # Cartesian-polar transformation
y = R*sp.sin(θ)

fI =-y*(-R*sin(θ)) # use A = ∮-ydx; dx = (-R*sin(θ))dθ
#fI = x*(R*cos(θ)) # or use A = ∮ xdy; dy = (R*cos(θ))dθ

A = sp.integrate(fI, (θ, 0, 2*sp.pi))
display(Math(f" \text{{Area of the circle of radius R = }}{latex(A)}"))
```

半径为 $R$ 的圆的面积 = $\pi R^2$

椭圆的曲线可以用角度参数 $\theta$ 表示：

$$x = a \cos(\theta); \quad y = b \sin(\theta)$$
(4.16)

其中 $a$ 和 $b$ 分别是椭圆的半长轴和半短轴。

计算椭圆面积的代码同样简单：

```python
a, b = symbols('a, b', positive=True)
x, θ = symbols('x, θ ', real=True)

# parameterize the ellipic curve with θ:
x = a*sp.cos(θ) # dx = (-a*sin(θ))dθ
y = b*sp.sin(θ) # dy = (b*cos(θ))dθ

fI =(x*(b*cos(θ)) - y*(-a*sin(θ)))/2
A = sp.integrate(fI, (θ, 0, 2*sp.pi))
display(Math(f" \text{{Area of the ellipse with radia a and b = }}\n{latex(A)}"))
```

半轴为 $a$ 和 $b$ 的椭圆的面积 = $\pi ab$

## 4.2.2 多边形面积公式

由于多边形由连接在一起的直边构成，公式 (4.14) 中的积分可以利用多边形的顶点或节点转换为离散形式。过程如下。

考虑一个具有 $n$ 条直边的多边形，按逆时针方向编号，多边形方向如图所示。节点和边的编号遵循相同的约定，如图 4.4 所示。

公式 (4.14) 可以写为

$$A = \frac{1}{2} \oint_C (x \, dy - y \, dx)$$
$$= \frac{1}{2} \sum_{i=1}^{n} \left( \underbrace{\frac{x_{i+1} + x_i}{2}}_{\text{边 } i \text{ 上的平均 } x} (dy)_i - \underbrace{\frac{y_{i+1} + y_i}{2}}_{\text{边 } i \text{ 上的平均 } y} (dx)_i \right) \quad (4.17)$$

其中 $n$ 是多边形的边数。对于第 $i$ 条边，因为它是直的，我们有

$$(dy)_i = y_{i+1} - y_i; \quad (dx)_i = x_{i+1} - x_i \quad (4.18)$$

这一关系在图 4.4 中清晰地展示出来。

将公式 (4.18) 代入公式 (4.17)，我们得到

$$A = \frac{1}{2} \sum_{i=1}^{n} \left( \frac{x_{i+1} + x_i}{2} (y_{i+1} - y_i) - \frac{y_{i+1} + y_i}{2} (x_{i+1} - x_i) \right)$$
$$= \frac{1}{2} \sum_{i=1}^{n} (x_i y_{i+1} - y_i x_{i+1}) \quad (4.19)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_123_0.png)

推导出公式 (4.19) 最终结果的过程使用了以下代码片段：

```
1 xi, xi1, yi, yi1 = symbols('x_i, x_i1, y_i, y_i1', real=True)
2 ((xi + xi1)*(yi1 - yi)/2 - (yi + yi1)*(xi1 - xi)/2).simplify()
```

$x_i y_{i1} - x_{i1} y_i$

使用公式 (4.19) 的 Python 函数将在下一节给出。

## 4.2.3 任意多边形面积的代码

```
1 def polygon_area_green(vertices):
2     """
3     使用格林定理，根据多边形顶点计算其面积。
4     输入：vertices - 元组/列表的列表，每个包含多边形一个顶点的 x 和 y
5                             坐标，例如：
6                             [(-1, -1), (1, -1), (3, -1), (1, 1), (-1, 1)]
7     返回：多边形的面积。
8     代码由 ChatGPT 提供。
9    """
10    n = len(vertices)
11    area = 0.0
12
13    for i in range(n):
14        x1, y1 = vertices[i]
15        x2, y2 = vertices[(i+1)%n]  # 下一个顶点，并
16                                    # 循环回到第一个顶点
17        area += (x1*y2 - y1*x2)
18
19    return area/2
```

## 4.2.4 点积公式

公式 (4.19) 可以表示为两个独立的求和项：

$A = \frac{1}{2} \sum_{i=1}^{n} (x_i y_{i+1} - y_i x_{i+1}) = \frac{1}{2} \sum_{i=1}^{n} x_i y_{i+1} - \frac{1}{2} \sum_{i=1}^{n} y_i x_{i+1}$ (4.20)

我们现在可以在公式 (4.20) 中观察到一个清晰的模式：第一项表示向量 $[x_1, x_2, \dots, x_n]^\top$ 与向量 $[y_2, y_3, \dots, y_n, y_1]^\top$（向后移位一个位置）的点积。类似地，第二项是向量 $[y_1, y_2, \dots, y_n]^\top$ 与向量 $[x_2, x_3, \ldots, x_n, x_1]^\top$（同样向后移位一个位置）的点积。这种计算可以使用以下公式高效地表达：

$$A_{\text{polygon}} = (\mathbf{x} \cdot \text{roll}(\mathbf{y}, -1) - \mathbf{y} \cdot \text{roll}(\mathbf{x}, -1)) / 2. \tag{4.21}$$

这里，$\text{roll}(\mathbf{v}, n)$ 是现代编程语言（如 Python）中常用的内置函数。它对数组 $\mathbf{v}$ 中的元素执行循环移位 $n$ 个位置。例如，对于数组 $\mathbf{v} = (1, 2, 3, 4)$，$\text{roll}(\mathbf{v}, -1)$ 将元素左移 1 位，得到新向量 $\mathbf{v} = (2, 3, 4, 1)$。此操作与公式 (4.20) 所需的操作完全一致。点积操作通常可以针对并行处理进行优化，从而实现更快的计算。

这个点积公式是在参考文献 [4] 中针对四边形单元 (Q4) 推导出来的。当作者观察到 Q4 公式中的模式时，他们预期该公式也应该适用于具有任意边数的通用多边形。这一假设在参考文献 [4] 中通过 T3 和 P5 的示例进行了测试，但未给出证明。现在，公式 (4.20) 作为其证明。请注意，`gr.polygonA_xy()` 与 `polygon_area_green()` 产生相同的结果，这将在下面的示例中演示。数据格式略有不同，需要进行数据转换。以下代码说明了这两个公式产生相同的结果：

```python
# 测试具有 4 个节点的 Q4 多边形：

n = 4
xn=sp.symbols(f'x:{n}')  # 对于具有 n 条边的多边形
yn=sp.symbols(f'y:{n}')

A_roll  = (xn@np.roll(yn,-1)-yn@np.roll(xn,-1))/2
display(Math(f"\text{{{A_roll}}}  = {latex(A_roll)}"))

A_green = polygon_area_green([(xi, yi) for xi, yi in zip(xn,yn)])
display(Math(f"\text{{{A_green}}} = {latex(A_green)}"))
```

$$A_{\text{roll}} = \frac{x_0 y_1}{2} - \frac{x_0 y_3}{2} - \frac{x_1 y_0}{2} + \frac{x_1 y_2}{2} - \frac{x_2 y_1}{2} + \frac{x_2 y_3}{2} + \frac{x_3 y_0}{2} - \frac{x_3 y_2}{2}$$

$$A_{\text{green}} = \frac{x_0 y_1}{2} - \frac{x_0 y_3}{2} - \frac{x_1 y_0}{2} + \frac{x_1 y_2}{2} - \frac{x_2 y_1}{2} + \frac{x_2 y_3}{2} + \frac{x_3 y_0}{2} - \frac{x_3 y_2}{2}$$

等价性显而易见。

## 4.2.5 示例：多边形的面积

以下代码使用按逆时针方向编号的顶点计算三角形的面积：

```
1 T3_vertices = [(0, 0), (1, 0), (0, 1)]     # 三角形的 3 个顶点
2 A_T3 = polygon_area_green(T3_vertices)
3 print(f"三角形的面积为：{A_T3}")
4 
5 x_=[]; y_=[]
6 for xi, yi in T3_vertices:
7     x_.append(xi); y_.append(yi)
8 
9 A_T3_ = gr.polygonA_xy(x_, y_)
10 print(f"使用 gr.polygonA_xy() 得到的面积为：{A_T3_}")
```

三角形的面积为：0.5
使用 gr.polygonA_xy() 得到的面积为：0.5

以下代码使用按逆时针方向编号的顶点计算一个具有五个节点 (P5) 的五边形的面积。节点坐标以以下格式给出：

```
1 # P5 的坐标，使用 x-y 坐标：
2 
3 # 节点：     1   2   3   4   5
4 x_CCW=np.array([-1, 1, 3, 1,-1])
5 y_CCW=np.array([-1,-1,-1, 1, 1])
6 
7 P5_vertices=[(xi,yi) for xi,yi in zip(x_CCW, y_CCW)] # 数据转换
8 P5_vertices
```

[(-1, -1), (1, -1), (3, -1), (1, 1), (-1, 1)]

```
1 # 计算面积：
2 
3 A_P5 = polygon_area_green(P5_vertices)
4 print(f"五边形的面积为：{A_P5}")
5 
6 A_P5_ = gr.polygonA_xy(x_CCW, y_CCW)
7 print(f"使用 gr.polygonA_xy() 得到的面积为：{A_P5_}")
```

五边形的面积为：6.0
使用 gr.polygonA_xy() 得到的面积为：6.0

我们得到了相同的结果。请注意，在参考文献 [4] 的第 5 章中开发的 `polygonA_xy()`，当边数较多时，可能比 `polygon_area_green()` 更高效。这种效率源于我们利用了内置的 `roll()` 函数，使得计算可以作为点积执行。

此外，由于格林定理中的闭合曲线积分和既定的符号约定，公式 (4.19) 也可以自然地使用 roll() 函数表示为相同的形式。两个公式完全相同。

## 4.3 使用格林定理证明保守场

如第 3 章所述，保守场具有连续可微的势函数 $\phi(x, y)$。力向量 $\mathbf{F}$ 的分量可以表示为 $F_x = \frac{\partial \phi}{\partial x}$ 和 $F_y = \frac{\partial \phi}{\partial y}$。将这些表达式代入公式 (4.1)，我们得到

$$\oint_{\mathcal{C}} (F_x \, dx + F_y \, dy) = \iint_{\mathcal{D}} \left( \frac{\partial^2 \phi}{\partial y \partial x} - \frac{\partial^2 \phi}{\partial x \partial y} \right) dx \, dy = 0 \quad (4.22)$$

沿曲线 $\mathcal{C}$ 所做的总功

$\mathcal{D}$ 中的总环量

这是因为 $\phi(x, y)$ 是连续可微的，因此混合偏导数与求导顺序无关：$\frac{\partial^2 \phi}{\partial y \partial x} = \frac{\partial^2 \phi}{\partial x \partial y}$。这意味着任何保守力场沿闭合曲线所做的功必须为零。从公式 (4.22) 也可以清楚地看出：

> 保守场的旋度为零。

在公式 (4.22) 的左侧，对于任意 $a$ 和 $b$，所做的功表示为 $W = \phi(b) - \phi(a)$。当曲线闭合时，$a = b$，因此我们有 $\phi(b) - \phi(a) = 0$。由于 $\phi$ 是可微的，这意味着连续性，因此 $W = 0$。

我们之前已经看到过这样的例子。格林定理将所有这些部分整合在一起。这也意味着格林定理对于非保守场是有用的，在这些场中，积分值不为零但相等。域积分度量了向量场的旋度分量。它提供了使用曲线积分或二维域积分来评估积分的选项。

## 4.4 跨越边界的格林定理与域上的格林定理

格林定理对于跨越边界的曲线积分和域上的域积分也成立。为了便于讨论，我们称之为**格林散度定理**。

考虑一个在域 $\mathcal{D}$ 中定义的可微向量场，表示为

$$\mathbf{V} = \begin{bmatrix} M(x, y) \\ N(x, y) \end{bmatrix} \quad (4.23)$$

在界定区域 $\mathcal{D}$ 的边界 $\mathcal{C}$ 处，介质可以自由进出。对于跨越区域边界和区域本身的曲线积分，格林散度定理表达为

$$\oint_{\mathcal{C}} (M \, dy - N \, dx) = \iint_{\mathcal{D}} \left( \frac{\partial M}{\partial x} + \frac{\partial N}{\partial y} \right) dx \, dy \qquad (4.24)$$

比较式 (4.1) 和式 (4.24)，可见这两个方程在数学上是等价的。如果我们将式 (4.1) 中的 $-M$ 和 $N$ 分别替换为 $N$ 和 $M$，即可得到式 (4.24)。因此，式 (4.24) 的证明本质上与式 (4.1) 相同。故此处不再重复。

主要区别在于应用。式 (4.24) 中的闭合曲线积分度量的是跨越边界 $\mathcal{C}$ 的介质流量。因此，我们关注的流动方向是法向 $\mathbf{n}$，它由切向 $\mathbf{t}$ 顺时针旋转 $90^\circ$ 得到，如前一章所述。

让我们通过考虑一个具有速度场的流动介质（如水）来考察式 (4.24) 右侧项的物理意义：$M(x, y) = V_x(x, y)$ 和 $N(x, y) = V_y(x, y)$。

## 4.4.1 向量场的散度

考虑一个在区域 $\mathcal{D}$ 内可微的任意向量场 $\mathbf{V}$，其定义如式 (4.23) 所示。

让我们考察 $\mathcal{D}$ 中一个无限小的矩形单元 $dx \, dy$，如图 4.5 所示。

在单元的左边缘，场强为 $V_x \, dy$。在单元的右边缘，场强为 $(V_x + dV_x) \, dy$，其中 $dV_x$ 是由 $dx$ 的增量引起的。因此，我们有

$$dV_x = \frac{\partial V_x}{\partial x} dx \qquad (4.25)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_128_0.png)

这是因为假设 $V_x(x, y)$ 是可微的。在单元的底边缘，场强为 $V_y \, dx$，在顶边缘，场强为 $(V_y + dV_y) \, dx$，其中 $dV_y$ 是由 $dy$ 引起的，因此应为

$$dV_y = \frac{\partial V_y}{\partial y} dy \quad (4.26)$$

场向量在 $x$ 方向上的净变化为

$$dV_x \, dy = \frac{\partial V_x}{\partial x} dx \, dy \quad (4.27)$$

同理，场向量在 $y$ 方向上的净变化为

$$dV_y \, dx = \frac{\partial V_y}{\partial y} dy \, dx \quad (4.28)$$

单元内场强的总变化为

$$dV_x \, dy + dV_y \, dx = \underbrace{\left( \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} \right)}_{\text{向量 } \mathbf{V} \text{ 的散度}} dy \, dx \quad (4.29)$$

其中

$$\text{div}V = \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} \quad (4.30)$$

这被称为向量 $\mathbf{V}$ 在区域点 $(x, y)$ 处无限小单元内的**散度**。它度量了 $\mathcal{D}$ 内点 $(x, y)$ 处的分布源。因此，式 (4.24) 右侧的积分给出了速度场在区域 $\mathcal{D}$ 内的总散度。它成为一个标量，与式 (4.24) 左侧的标量值相匹配。这代表了某点处流体量的净变化。积分后，我们得到向量 $\mathbf{V}$ 在 $\mathcal{D}$ 内的总散度：

$$\iint_{\mathcal{D}} \left( \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} \right) dx \, dy \Rightarrow \text{向量 } \mathbf{V} \text{ 在 } \mathcal{D} \text{ 内的总散度} \quad (4.31)$$

因此，式 (4.24) 是质量**守恒定律**的数学描述：

> > 跨越区域闭合边界的总通量等于该区域上场的总散度。

![](img/8b8f943276b1bc59714398e29e4a5e06_130_0.png)

**图 4.6.** 积分区域内向量函数散度的相互抵消，仅留下沿边界曲线的向量函数积分。

## 4.4.2 *格林定理（散度形式）的图示证明*

本节提供图示描述，以明确说明积分区域内向量函数散度的相互抵消，仅留下沿边界曲线的向量函数积分。

图 4.6 显示了一个由 $\mathcal{C}$ 界定的离散化区域 $\mathcal{D}$，其中包含非常小的单元。箭头表示沿每个单元边缘的散度。显然，同一边缘上的所有红色和蓝色箭头将相互抵消，因为每对红蓝箭头具有完全相同的值（即使我们可能不知道该值）但方向相反。这种抵消发生在所有内部边缘上，仅留下沿 $\mathcal{C}$ 边缘的绿色箭头，如图 4.6 所示。

严格的证明与第 4.1 节中给出的证明非常相似，因此此处不再重复。读者仔细遵循区域积分和曲线积分的方向规则，推导出详细的证明，是一个有益的练习。

## 4.4.3 *二维微积分基本定理*

读者可以将散度定理与我们在参考文献 [4] 第 4.1.7 节中学习的**微积分第一基本定理**进行比较。这种比较有助于理解一维情况下的散度是如何求和的，以及为什么它等于边界上的通量。散度定理可以看作是基于一维积分的微积分第一基本定理的维度扩展。

## 4.4.4 检验格林定理的 Python 代码

为了高效地检验不同向量场的格林定理，我们提供以下 Python 函数。该函数旨在执行的任务列在其文档字符串中：

```
def exam_GreensTheorem2(V, X, a):
    '''Examine a given vector field V that is differentiable over
       a circular domain. The code prints out:
       1 The divergence of the vector field V.
       2 The total divergence of the field over a circular domain.
       3 The total flux of V across the boundary curve of the circle.
       4 Whether or not the Green's divergence theorem holds.
       The size of the domain is controlled by the radius a.
    '''
    r, θ = symbols('r, θ', real=True) # for integration in polar coord.
    x, y = X                          # unpack the Cartesian coordinates

    # Coordinate transformation, for integral over the closed circle C:
    xC = a*cos(θ); yC = a*sin(θ)      # xC, yC are x,y on curve C
    dicC = {x:xC, y:yC}

    nds = Matrix([yC.diff(θ), -xC.diff(θ)])
    fIC = V.T@nds                     # integrand for the curve integral
    fIC = fIC.subs(dicC)
    display(Math(f"\text{{ Integrand of the curve integral}}=\n                                        {latex(sp.simplify(fIC[0]))}"))
    Int = integrate
    Vns = Int(fIC, (θ,0,2*sp.pi)).simplify()[0]

    # Integral over the circle D:
    xD = r*cos(θ)                     # xD, yD are x,y in the circular Domain
    yD = r*sin(θ)
    dicD = {x:xD, y:yD}
    div_V = gr.div_vf(V, X).simplify() # the divergence in the Domain
    display(Math(f" \text{{ Divergence of the field}}={latex(div_V)}"))

    fID = (div_V*r).simplify() # integrand in circular domain, detJ=r
    divVD = Int(Int(fID.subs(dicD),(θ,0,2*sp.pi)),(r,0,a)).simplify()

    display(Math(f" \text{{Total flux of the vector field across the \n                                        circular boundary}} = {latex(Vns)}"))
    display(Math(f" \text{{Total divergence over the circle}} \n                                        = {latex(divVD)}"))
    print(f" Does Green's divergence theorem hold?{Vns==divVD}")
```

## 4.4.5 示例：无散旋量场的格林定理

考虑之前研究过的旋量场 $\mathbf{s}_z = [-y \quad x]^\top$。计算以下内容：

- 1. 场的散度，
- 2. 场跨越以原点为中心的圆形区域边界的总通量，
- 3. 场在圆形区域内的总散度，
- 4. 检验格林定理是否成立。

**解：** 我们使用 `exam_GreensTheorem2()` 和以下代码片段来执行这些任务：

```
1 x, y = symbols('x, y', real=True)
2 a = symbols('a', positive=True)           # radius of the circle
3 X = Matrix([x, y])
4 
5 sz = Matrix([-y, x])                      # the given vector field
6 exam_GreensTheorem2(sz, X, a)
```

曲线积分的被积函数 = 0
场的散度 = 0
向量场跨越圆形边界的总通量 = 0
圆上的总散度 = 0
**格林散度定理成立吗？** True

如观察到的，旋量场的散度为零，这在前一章中已发现。通量也为零，因为旋量场的分量函数在整个区域上的偏导数为零。格林定理成立，因为 $0 = 0$。

## 4.4.6 示例：具有常散度的位置场

考虑式 (4.10) 给出的相同位置场。
证明以下内容：

- 1. 这些场具有常散度。
- 2. 跨越以原点为中心的圆形边界的通量曲线积分等于以该圆形为边界的区域上的散度积分，格林定理成立。

**解：** 我们使用相同的 Python 函数和以下代码片段来执行这些任务：

```python
# 考虑 r1：
r1 = Matrix([x, y])  # 给定的向量场
exam_GreensTheorem2(r1, X, a)
```

曲线积分的被积函数 = $a^2$
场的散度 = 2
向量场穿过圆形边界的总通量 = $2\pi a^2$
圆上的总散度 = $2\pi a^2$
**格林散度定理成立吗？** 成立

```python
# 考虑 r2：
r2 = Matrix([x, y+2*a])
exam_GreensTheorem2(r2, X, a)
```

曲线积分的被积函数 = $a^2 \cdot (2\sin(\theta) + 1)$
场的散度 = 2
向量场穿过圆形边界的总通量 = $2\pi a^2$
圆上的总散度 = $2\pi a^2$
**格林散度定理成立吗？** 成立

我们发现以下几点：

1. 二维位置场（径向流）的散度为 2。
2. 圆上的总散度是圆面积的两倍。这个结果也可以用来计算区域的面积，如前所述。
3. 穿过闭合圆的通量等于区域内的总散度，格林定理成立。

这些发现对于 $\mathbf{r}_2$ 也同样成立，这意味着在这些情况下，径向流的中心位置无关紧要。这是因为位置场的构造在整个空间中产生了相同的恒定散度 2。无论区域形状如何，任何区域的总散度都是其面积的两倍。

## 4.4.7 示例：奇异位置场上的格林定理

考虑以下位置场：
$$\mathbf{r}_{r2} = \left[\frac{x}{r^2} \quad \frac{y}{r^2}\right]^\top \tag{4.32}$$
其中 $r = \sqrt{x^2 + y^2}$。

执行以下**任务**：

1. 计算场的散度。
2. 计算场穿过以原点为中心的圆形区域的圆形边界的通量。
3. 计算散度在圆形区域上的区域积分。
4. 检查格林散度定理是否成立。

**场 $\mathbf{r}_{r2}$ 的解：** 这是位置场 $\mathbf{r}$ 除以 $r^2$，在原点有一个奇点。我们使用 `exam_GreensTheorem2()` 和以下代码片段来完成任务：

```python
rr2x = x/(x**2+y**2)
rr2y = y/(x**2+y**2)
V = Matrix([rr2x, rr2y])
exam_GreensTheorem2(V, X, a)
```

曲线积分的被积函数 = 1
场的散度 = 0
向量场穿过圆形边界的总通量 = $2\pi$
圆上的总散度 = 0
**格林散度定理成立吗？** 不成立

这次，我们发现格林散度定理不成立。原因与之前研究的场 $\mathbf{s}_{r2} = \left[-\frac{y}{r^2} \quad \frac{x}{r^2}\right]^\top$ 的情况类似。这两个场在 $(0, 0)$ 处都有奇点。“不成立”的评估具有误导性，因为该定理不适用于不可微的向量函数。如果将圆放置在区域内的任何位置（不包括原点），格林散度定理将成立。

## 4.4.8 示例：二维重力场上的格林定理

考虑第 3.6.2 节中研究的重力场。这里，我们使用一个圆形区域及其边界曲线，并使用相同的代码进行与前一个示例相同的检查：

```python
m, g = symbols('m, g', positive=True)          # 质量与重力

GFv = sp.Matrix([0*g, -m*g])                   # 垂直重力场
exam_GreensTheorem2(GFv, X, a)
```

曲线积分的被积函数 = $-agm\sin(\theta)$
场的散度 = 0
向量场穿过圆形边界的总通量 = 0
圆上的总散度 = 0
**格林散度定理成立吗？** 成立

我们发现散度为零，因为重力场是一个常场，在整个二维空间中的散度始终为零，导致区域积分部分的被积函数为零。曲线积分也为零（尽管被积函数非零），因为曲线是闭合的，并且梯度场是保守的，如第 3 章所述。无论如何，格林定理成立。

## 4.4.9 示例：混合场的格林定理

考虑一个由式 (4.12) 定义的位置场和自旋场混合而成的场。

检查它的代码片段如下：

```python
Vx, Vy = symbols('V_x, V_y', real=True)
Vx = x-y; Vy = y+x                          # 一个混合场
V = Matrix([Vx, Vy])
exam_GreensTheorem2(V, X, a)
```

曲线积分的被积函数 = $a^2$
场的散度 = 2
向量场穿过圆形边界的总通量 = $2\pi a^2$
圆上的总散度 = $2\pi a^2$
**格林散度定理成立吗？** 成立

观察到这些积分捕捉了场的散度部分，而忽略了环流部分。

## 4.4.10 示例：任意场的格林定理

考虑式 (4.13) 中给出的任意构造的向量场。

检查它的代码片段如下：

```python
Vx, Vy = symbols('V_x, V_y', real=True)
Vx = -x**2*y+x; Vy = x**2    # 一个任意场
V = Matrix([Vx, Vy])
exam_GreensTheorem2(V, X, a)
```

曲线积分的被积函数 = $a^2 \left( -\frac{a^2 \sin(2\theta)}{2} + a \sin(\theta) + 1 \right) \cos^2(\theta)$

场的散度 = $-2xy + 1$

向量场穿过圆形边界的总通量 = $\pi a^2$

圆上的总散度 = $\pi a^2$

**格林散度定理成立吗？** 成立

这个非线性向量场的散度在区域内是变化的。格林定理也成立。曲线积分捕捉了场穿过圆形边界的通量，而区域积分捕捉了场的总散度。它们是相等的。

总之，我们注意到以下几点：

> 两个定理对于可微向量场都成立。

格林环量定理捕捉了向量场在区域内的环量，这对应于它沿区域边界所做的功。

格林散度定理捕捉了向量场在区域内的散度，这对应于它穿过区域边界的通量。

让我们总结一下两个格林定理表达式的主要区别。

## 4.5 两个格林定理表达式之间的区别

这两个格林定理表达式两边的区别如下：

沿 $\mathcal{C}$ 所做的功 与 穿过 $\mathcal{C}$ 的通量

$\oint_{\mathcal{C}} (M \, dx + N \, dy)$ 与 $\oint_{\mathcal{C}} (M \, dy - N \, dx)$

$\mathcal{D}$ 上的旋度 与 $\mathcal{D}$ 上的散度

$\iint_{\mathcal{D}} \left( \frac{\partial N}{\partial x} - \frac{\partial M}{\partial y} \right) dx \, dy$ 与 $\iint_{\mathcal{D}} \left( \frac{\partial M}{\partial x} + \frac{\partial N}{\partial y} \right) dx \, dy$

对于**力场**，我们有

$$\oint_{\mathcal{C}} (F_x \, dx + F_y \, dy) = \iint_{\mathcal{D}} \left( \frac{\partial F_y}{\partial x} - \frac{\partial F_x}{\partial y} \right) \, dx \, dy \quad (4.34)$$
*沿 $\mathcal{C}$ 的总功*
*$\mathcal{D}$ 中的总环量*

或简写为

$$\oint_{\mathcal{C}} \mathbf{V} \cdot \mathbf{t} ds = \iint_{\mathcal{D}} \text{curl} \, \mathbf{V} \, dA \quad (4.35)$$

其中 $\text{curl}\mathbf{V}$ 是二维旋度，即三维旋度的第三个分量。

对于**速度场**，我们有：

$$\oint_{\mathcal{C}} (-V_y \, dx + V_x \, dy) = \iint_{\mathcal{D}} \left( \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} \right) \, dx \, dy \quad (4.36)$$
*穿过 $\mathcal{C}$ 的总通量*
*$\mathcal{D}$ 中的总散度*

或简写为

$$\oint_{\mathcal{C}} \mathbf{V} \cdot \mathbf{n} ds = \iint_{\mathcal{D}} \nabla \cdot \mathbf{V} \, dA \quad (4.37)$$

这些格林定理表达式都是守恒定律，但适用于不同的量和向量场。

由于这些区别，保守场和无散场的特性通常是相反的。例如，位置场（径向、无旋）是保守的但不是无散的。自旋场（旋转）是无散的但不是保守的。

## 4.6 无散向量场

存在一些特殊且重要的场。保守场是其中之一，我们在第 3 章中研究过。另一个重要的类型是无散场。

### 4.6.1 流函数的推导

顾名思义，无散场是一个在区域内任何点散度都为零的向量场：

$$\nabla \cdot \mathbf{V} = \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} + \frac{\partial V_z}{\partial z} = 0 \quad (4.38)$$

## 4.6.1 矢量势与流函数

一个矢量场 **V** 无散的条件是存在一个连续可微的**矢量势函数**，记为

$$\mathbf{A} = [A_x \ A_y \ A_z]^\top \quad (4.39)$$

使得

$$\mathbf{V} = \nabla \times \mathbf{A} = \begin{bmatrix} \frac{\partial A_z}{\partial y} - \frac{\partial A_y}{\partial z} \\ \frac{\partial A_x}{\partial z} - \frac{\partial A_z}{\partial x} \\ \frac{\partial A_y}{\partial x} - \frac{\partial A_x}{\partial y} \end{bmatrix} \quad (4.40)$$

这里，我们使用了公式 (2.21)。显然，如果能找到这样的 **A**，我们就自动满足了无散条件：

$$\nabla \cdot \mathbf{V} = \nabla \cdot (\nabla \times \mathbf{A}) = 0 \quad (4.41)$$

其中我们使用了公式 (2.29) 中给出的恒等式。

与具有势函数的势场不同，无散场具有流函数。

考虑一个更简单的情况，其中矢量场描述的是 $x-y$ 平面上的二维流动。在这种情况下，所有涉及的函数都不依赖于 $z$ 轴（尽管该场可能有 $z$ 分量）。矢量场可以表示为

$$\mathbf{V} = \begin{bmatrix} V_x(x, y) \\ V_y(x, y) \\ c \end{bmatrix} \quad (4.42)$$

其中 $c$ 是一个常数。由于所有函数，包括矢量势的分量，都不随 $z$ 变化，公式 (4.40) 简化为

$$\mathbf{V} = \begin{bmatrix} -\frac{\partial A_z}{\partial y} \\ -\frac{\partial A_z}{\partial x} \\ \frac{\partial A_y}{\partial x} - \frac{\partial A_x}{\partial y} \end{bmatrix} \quad (4.43)$$

比较公式 (4.42) 和 (4.43)，我们得到

$$V_x = \frac{\partial A_z}{\partial y}; \quad V_y = -\frac{\partial A_z}{\partial x} \quad (4.44)$$

其中 $A_z$ 被称为二维无散矢量场的**流函数**，其偏导数给出了矢量场的分量函数。

实际上，它是三维情况下矢量势场的第三个分量。按照惯例（在流体力学中），它通常记为 $\psi(x, y)$：

$$V_x = \frac{\partial \psi}{\partial y}; \quad V_y = -\frac{\partial \psi}{\partial x} \qquad (4.45)$$

最后，很容易验证，由公式 (4.45) 给出分量的矢量场 $\mathbf{V}$ 满足（二维情况下的）公式 (4.38)：

$$\nabla \cdot \mathbf{V} = \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} = \frac{\partial^2 \psi}{\partial x \partial y} - \frac{\partial^2 \psi}{\partial y \partial x} = 0 \qquad (4.46)$$

这里，我们使用了流函数的连续可微性质。

注意，对于公式 (4.42) 中定义的二维矢量场，如果我们需要确定这些分量，矢量势的前两个分量应满足

$$\frac{\partial A_y}{\partial x} - \frac{\partial A_x}{\partial y} = c \qquad (4.47)$$

## 4.6.2 流线

将 $\psi(x, y)$ 称为流函数的原因是它表征了流体流动中的流线。流线被定义为流场中的一条线，该线在场中任何点处始终与速度矢量相切，如图 4.7 所示。这些线可以通过向流动中滴入一些墨水来观察。墨水的轨迹线就是流线。

现在考虑定义域中流线上一点 $(x, y)$ 处的一个微分线段矢量 $d\mathbf{r} = [dx \ dy]^\top$。利用流线的定义，我们有

$$\mathbf{V} \times d\mathbf{r} = 0 \qquad (4.48)$$

这是由于 $\mathbf{V}$ 和 $d\mathbf{r}$ 的方向对齐，如图 4.8 所示。

公式 (4.48) 给出

$$\mathbf{V} \times d\mathbf{r} = V_x dy - V_y dx = 0 \qquad (4.49)$$

![](img/8b8f943276b1bc59714398e29e4a5e06_140_0.png)

**图 4.7.** 绕圆柱不可压缩势流的流线。这些线在定义域内任何点处始终与流动速度相切。沿流线，流函数值为常数。
*来源：* 图片来自 Wikimedia Commons，遵循 CC BY-SA 3.0 许可证，以及 Kraaiennest 的作品。

![](img/8b8f943276b1bc59714398e29e4a5e06_140_1.png)

**图 4.8.** 流线上的一个微分线段矢量。流线构成了流函数的等值线。图中显示了二维函数 $\psi$ 的三条流线，分别为 $\psi(x, y) = c_1$、$\psi(x, y) = c_2$ 和 $\psi(x, y) = c_3$，其中 $c_i(i = 1, 2, \dots)$ 是常数。

这里，我们使用了二维中两个向量的叉积公式（公式 (2.12)）。
将公式 (4.45) 代入公式 (4.49)，我们得到

$$\frac{\partial \psi}{\partial y} \mathrm{d}y + \frac{\partial \psi}{\partial x} \mathrm{d}x = \mathrm{d}\psi = 0 \qquad (4.50)$$

这意味着 $\psi(x, y)$ 沿流线是常数；因此，它被称为流函数。这些流线构成了流函数的等值线。图 4.8 示意性地显示了三条这样的线。

## 4.6.3 无散场的性质

我们已经看到，如果矢量场是常数，例如二维重力场，其散度为零。有许多非常数的矢量场也具有零散度。无散场的性质如下：

- 1. 穿过任何闭合曲线的净通量 $\oint_C \mathbf{V} \cdot \mathbf{n} \, ds$ 为零。
- 2. 通量 $\int_a^b \mathbf{V} \cdot \mathbf{n} \, ds$ 仅取决于点 $a$ 和 $b$。它不依赖于从 $a$ 到 $b$ 积分所选择的路径。
- 3. 存在一个连续可微的流函数 $\psi(x, y)$，其偏导数给出了矢量场的分量函数：
$$V_x = \frac{\partial \psi}{\partial y}; \quad V_y = -\frac{\partial \psi}{\partial x} \tag{4.51}$$
- 4. 定义域内任何点的散度为零：
$$\frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} = 0 \tag{4.52}$$

一个无散场只要具备这些性质中的一个，就具备所有这些性质。

注意，流函数 $\psi$ 中的常数对于生成场的分量来说无关紧要，因为分量函数是通过其偏导数获得的。因此，如果给定的矢量场存在流函数，我们通常只需要找到其非常数部分。一旦找到，加上一个常数就会得到一条额外的流线（或等值线）。

## 4.6.4 示例：自旋场及其流函数

本例证明非保守自旋场 $[-y \quad x]^T$ 是无散的，因此是无源的。然后我们继续寻找它的流函数。

首先，我们使用以下代码来展示性质 4 可以被满足：

```python
x, y = symbols('x, y', real=True) # define variables
Sx = -y; Sy = x # spin field
# Check item 4:
display(Math(f"\frac{{\partial V_x}}{{\partial x}}+\frac{{\partial V_y}}{{\partial y}}=0?;\; \n {latex((Sx.diff(x)+Sy.diff(y)).simplify()==0)}"))
print(f"Equations to use to find $\psi$: $\partial\psi/\partial x = {-Sy}; \partial\psi/\partial y = {Sx}$")
```

$\frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} = 0$? True

Equations to use to find $\psi$: $\partial\psi/\partial x = -x$; $\partial\psi/\partial y = -y$

性质 4 得到满足。因此，我们可以为它找到流函数：

```python
# First, use condition: $\partial\psi/\partial x = -y$ to find possible $\psi$:

C = sp.Function('C')(y) # define symbolic integral function
$\psi$C = integrate(-y, (x)) + C # add an unknown integral function
$\psi$C # possible stream function
```

$-\frac{x^2}{2} + C(y)$

```python
# Next, use condition: $\partial\psi/\partial y = x=-y$ to find $C(y)$:

$\psi$C.diff(y)
```

$\frac{d}{dy}C(y)$

由于 $\frac{\partial C(y)}{\partial y} = -y$，我们有 $C(y) = -\frac{1}{2}y^2$。现在，将 $C(y)$ 代入 $\psi$C 的表达式，我们得到：

```python
$\psi$ = $\psi$C.subs(C, -y**2/2)
display(Math(f"\text{{The stream function found = }}{latex($\psi$)}"))
```

The stream function found = $-\frac{x^2}{2} - \frac{y^2}{2}$

最后，我们检查找到的势函数是否满足性质 1 中的条件：

```python
print(f"Is -y = $\psi$.diff(x)? {-y == $\psi$.diff(x)}")
print(f"Is x = $\psi$.diff(y)? {x == $\psi$.diff(y)}")
```

Is -y = $\psi$.diff(x)? True
Is x = $\psi$.diff(y)? True

最终，自旋场的流函数可以表示为

$$\psi(x, y) = -\frac{1}{2}(x^2 + y^2) \tag{4.53}$$

## 4.6.5 示例：位置场，非无散场

让我们证明保守的位置场 $\mathbf{r} = [x \quad y]^\top$ 不是无散场，并且无法找到流函数：

```python
x, y = symbols('x, y', real=True) # 定义变量
rx = x; ry = y # 位置场
# 检查第4项：
display(Math(f" \frac{{\partial V_x}}{{\partial x}}+\frac{{\partial V_y}}{{\partial y}}=0?\; \n {latex((rx.diff(x)+ry.diff(y)).simplify()==0)}"))
print(f"用于求 ψ 的方程：∂ψ/∂x = {-ry}; ∂ψ/∂y = {rx}")
```

$\frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} = 0?$ 为假

用于求 $\psi$ 的方程：$\partial\psi/\partialx = -y$; $\partial\psi/\partialy = x$

```python
# 使用 ∂ψ/∂x = -y：
C = sp.Function('C')(y) # 定义符号积分函数
ψC = integrate(-y, x) + C
ψC # 可能的流函数
```

$-xy + C(y)$

```python
# 使用 ∂ψ/∂y = x：
D = sp.Function('D')(x)
ψD = integrate(x, y) + D
ψD # 可能的流函数
```

$xy + D(x)$

由于 $C(y)$ 仅是 $y$ 的函数，而 $D(x)$ 仅是 $x$ 的函数，因此不可能找到这样的 $C(y)$ 和 $D(x)$ 使得 $\psi_C$ 等于 $\psi_D$。

由于位置场不是无散场，它产生的通量将是路径相关的。

从这些示例可以看出，分析、测试和寻找流函数的过程与寻找势函数的过程非常相似，只是关键公式有所不同。在不过多重复详细讨论的情况下，我们将在下一节提供系统地寻找无散向量场流函数的代码。

## 4.6.6 寻找流函数的 Python 代码

```python
def find_stream_f2D(Vx, Vy, X):
    '''
        为给定的向量场分量寻找流函数 ψ。该向量场必须是无散场。
        返回：ψ - 找到的流函数。
    '''
    x, y = X
    # 使用条件：∂ψ/∂x = -Vy
    C = sp.Function('C')(y)        # 定义符号积分函数
    ψC = integrate(-Vy, (x)) + C   # 包含 C(y) 的 ψ；使用 -Vy = ∂ψ/∂x

    # 使用条件：Vx = ∂ψ/∂y
    eqn = ψC.diff(y)- Vx           # 创建一个待求解的方程
    sln_C = sp.dsolve(eqn, C)      # 求解关于 C(y) 的方程

    ψC = ψC.subs(C, sln_C.args[1]) # 将 C(y) 的解代回 ψC
    ψ  = ψC.subs(ψC.args[0],0).simplify() # 将积分常数设为 0
    gr.printx('ψ')

    # 检查所有条件：
    gr.printx('(ψ.diff(x)+Vy).simplify()')  # 检查条件
    gr.printx('(ψ.diff(y)-Vx).simplify()')  # 检查条件

    return ψ
```

让我们用之前研究的 $s_z$ 场来测试它：

```python
ψ = find_stream_f2D(Sx, Sy, X)
gr.printM(ψ, ' 找到的流函数 ψ 是： ')
```

ψ = -x**2/2 - y**2/2
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0
找到的流函数 ψ 是：

$$-\frac{x^2}{2} - \frac{y^2}{2}$$

找到的流函数与我们之前得到的相同。读者可以测试其他情况。

使用 `find_stream_f2D()` 时需要谨慎。如果场不是无散场，代码可能仍然会产生一个函数；然而，这个输出将无法通过无散测试。例如，对于已被证明不是无散场的位置场，结果如下：

```python
ψ = find_stream_f2D(rx, ry, X)
```

ψ = x*y
(ψ.diff(x)+Vy).simplify() = 2*y
(ψ.diff(y)-Vx).simplify() = 0

如上所示，找到的函数未能通过测试；它不是该场的有效流函数。

还需注意，`find_stream_f2D()` 首先对 $x$ 积分，然后对 $y$ 积分，这可能并不总是最优的顺序。在某些情况下，可能需要颠倒顺序来寻找流函数。这可以通过简单地交换分量 $V_x$ 和 $V_y$ 而无需修改代码来实现。

## 4.6.7 案例研究：构造无散场

假设二维场的分量函数具有以下特征：

- **情况 1：** 其中一个分量是常数。
- **情况 2：** 两个分量函数都是线性的。

我们的目标是为这两种情况找到无散场的可能公式及其对应的流函数。

**解：** 在情况 1 中，让我们假设向量场的 $x$ 分量是常数，将其表示为符号变量 $c$，而 $y$ 分量是由符号函数 $F_y$ 定义的未知函数。然后我们可以利用 `find_stream_f2D()` 来确定流函数。以下是执行此任务的代码片段：

```python
x, y, c = symbols('x, y, c', real=True) # 定义变量
Fy = sp.Function('F_y')(y) # 定义未知函数
Fx = sp.Function('F_x')(x)
Vx = c; Vy = Fy
ψ = find_stream_f2D(Vx, Vy, X)
display(Math(f"\text{{流函数 \psi}}={latex(ψ)}"))
```

ψ = c*y
(ψ.diff(x)+Vy).simplify() = F_y(y)
(ψ.diff(y)-Vx).simplify() = 0

流函数 $\psi = cy$

显然，当 $F_y = 0$ 时，找到的函数可作为该场的流函数。因此，流函数可以表示为

$$\psi(x, y) = cy \quad \text{或} \quad \psi(x, y) = -cx \qquad (4.54)$$

其中 $c$ 是任意常数。第二个方程中的负号是由于公式 (4.51) 中定义的关系。对应的向量场函数由下式给出

$$\mathbf{F}(x, y) = \begin{bmatrix} c \\ 0 \end{bmatrix} \quad \text{或} \quad \mathbf{F}(x, y) = \begin{bmatrix} 0 \\ c \end{bmatrix} \qquad (4.55)$$

让我们使用以下代码片段确认所有这些结果：

```python
Vx = c; Vy = 0
ψ = find_stream_f2D(Vx, Vy, X)
display(Math(f"\text{{流函数 $\psi$}}={latex(ψ)}"))
```

ψ = c*y
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0

流函数 $\psi = cy$

```python
Vx = 0; Vy = c
ψ = find_stream_f2D(Vx, Vy, X)
display(Math(f"\text{{流函数 $\psi$}}={latex(ψ)}"))
```

ψ = -c*x
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0

流函数 $\psi = -cx$

我们得出以下结论：

> 如果向量场的任何一个分量函数是常数，而另一个分量为零，则该场符合无散场的条件。在这种情况下，流函数可以表示为 $-cx$ 或 $cy$。

**解：** 现在，让我们考虑情况 2。我们将假设向量场的两个分量是独立的通用线性函数。我们可以符号化地定义这些函数，然后使用 `find_stream_f2D()` 函数来确定流函数。以下是此操作的代码片段：

```python
x, y = symbols('x, y', real=True) # 定义变量
a1, b1, c1 = symbols('a1, b1, c1', real=True) # 定义常数
a2, b2, c2 = symbols('a2, b2, c2', real=True)
Fx = sp.Function('F_x')(x,y) # 定义未知函数
Fy = sp.Function('F_y')(x,y)

Fx = a1*x + b1*y + c1
Fy = a2*x + b2*y + c2
ψ = find_stream_f2D(Fx, Fy, X)
display(Math(f"\text{{流函数 ψ}}={latex(ψ)}"))
```

ψ = a1*x*y - a2*x**2/2 + b1*y**2/2 + c1*y - c2*x
(ψ.diff(x)+Vy).simplify() = y*(a1 + b2)
(ψ.diff(y)-Vx).simplify() = 0

流函数 ψ = a1xy - \frac{a2x^2}{2} + \frac{b1y^2}{2} + c1y - c2x

结果表明，如果 a1 = -b2，则推导出的函数符合流函数的条件。由于对称性，如果 b1 = -a2，则相应的函数也将作为流函数。因此，我们得到以下流函数的表达式：

ψ(x, y) = -\frac{a2x^2}{2} + \frac{b1y^2}{2} + c1y + x(a1y - c2)

或 (4.56)

ψ(x, y) = -\frac{a1x^2}{2} + \frac{a1y^2}{2} + c2y - x(b1y + c1)

对应的向量场函数由下式给出

F(x, y) = \begin{bmatrix} a1x + b1y + c1 \\ a2x - a1y + c2 \end{bmatrix} \quad \text{或} \quad F(x, y) = \begin{bmatrix} -b1x + b2y + c2 \\ a1x + b1y + c1 \end{bmatrix} \quad (4.57)

其中 a1, b1, c1 和 a2, b2, c2 是任意常数。我们将使用以下代码片段验证这些发现：

```python
Fx = a1*x + b1*y + c1
Fy = a2*x - a1*y + c2
ψ = find_stream_f2D(Fx, Fy, X)
display(Math(f"\text{{流函数 ψ}}={latex(ψ)}"))
```

ψ = -a2*x**2/2 + b1*y**2/2 + c1*y + x*(a1*y - c2)
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0

流函数 ψ = -\frac{a2x^2}{2} + \frac{b1y^2}{2} + c1y + x(a1y - c2)

## 4.6.8 常用无散度场列表

以下是 ChatGPT 提供的常用无散度场列表：

| 场 | 应用背景 |
|---|---|
| 磁场 **B** | 不存在磁单极子 |
| 不可压缩流体流速场 **v** | 流体动力学 |
| 稳态电流中的电场 **E** | 无自由电荷，稳态 |
| 涡量场 **ω** | 流体动力学 |
| 磁感应强度场 **H** | 静磁学 |
| 电流密度场 **J** | 稳态条件 |
| 矢量势场 **A** | 电磁学 |
| 超导体中的磁通密度场 | II型超导体 |
| 动量密度场 **p** | 不可压缩稳态流动 |
| 磁化场 **M** | 铁磁材料 |

(4.58)

## 4.7 结语

本章详细研究了二维向量场的格林定理及其应用。我们提出了多种公式、技巧和 Python 代码来检验格林定理。本章最后总结如下：

1.  格林定理有两种形式。格林环量定理描述了向量场在区域内的环量，该环量等于场沿区域边界所做的功。另一方面，格林散度定理描述了向量场在区域内的散度，该散度等于场穿过区域边界的通量。从数学上看，两者是等价的。
2.  格林定理是守恒定律的数学表述。例如，环量定理代表能量守恒定律，而散度定理代表质量守恒定律。
3.  我们提供了 Python 函数，用于使用圆形区域及其边界检验给定向量场的两种形式的格林定理。
4.  利用格林定理，可以通过曲线积分计算二维区域的面积。我们提出了计算具有任意边数的多边形面积的公式和算法。
5.  讨论了无散度向量场的条件，包括一个用于寻找给定无散度向量场的流函数的 Python 函数，这补充了上一章讨论的势函数。

本章内容密集，但为后续章节奠定了坚实的基础。下一章将讨论定义在三维空间中的向量函数的面积分。

存在一些既是保守场又是无散度场的特殊向量场，这将在第9章详细讨论。

## 参考文献

- [1] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.

# 第5章

# 面积分

```python
# 将光标置于此单元格，按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 添加路径到你的系统

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者的模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载

init_printing(use_unicode=True) # 用于类似 Latex 的高质量打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在前面的章节中，我们详细讨论了二维向量场的格林定理及其在曲线积分和二维区域积分中的应用。本章将详细研究各种类型的三维标量和向量函数的面积分及其应用。这补充了参考文献 [1] 第5章中讨论的标量函数的面积分。本章的重点将是计算三维曲面法向量以及向量场穿过三维曲面的通量的技术。

本章的写作参考了参考文献 [2–4] 中的教科书。维基百科页面，特别是关于积分 (https://en.wikipedia.org/wiki/Integral)、面积分 (https://en.wikipedia.org/wiki/Surface_integral) 和格林定理 (https://en.wikipedia.org/wiki/Green%27s_theorem) 的页面，是宝贵的补充参考。

在开发演示示例的代码时，同时使用了 NumPy 和 SymPy。与 ChatGPT、Gemini 和 Bing 的讨论也极大地帮助了编码和本章的准备工作。

## 5.1 向量函数的面积分

如果被积函数是向量函数，面积分必须考虑其方向效应。图5.1显示了曲面 $S$ 上向量场的示意图，我们考虑向量场与曲面法向量的点积来度量这些效应。

### 5.1.1 公式化

考虑一个定义在光滑（可微）曲面 $S$ 上的向量场 $\mathbf{V}$。位置向量 $\mathbf{r} = (x, y, z)$ 用于定义曲面 $S$ 上的任意点，如图5.2所示。

![](img/8b8f943276b1bc59714398e29e4a5e06_152_0.png)

![](img/8b8f943276b1bc59714398e29e4a5e06_152_1.png)

位置向量可以一般性地写为

$$\mathbf{r}(x, y, z) = \mathbf{r}(x(s, t), y(s, t), z(s, t)) = \mathbf{r}(s, t) \quad (5.1)$$

在这种情况下，给定的向量函数可以表示为位置向量的函数：$\mathbf{V}(\mathbf{r})$。假设 $\mathbf{V}$ 代表一个速度场，穿过曲面 $\mathcal{S}$ 的通量，记为 $q$，可以定义为

$$q = \iint_{\mathcal{S}} \mathbf{V} \cdot \mathbf{n} dS = \iint_{\mathcal{S}} (\mathbf{V} \cdot \mathbf{n}) dS$$
$$= \iint_{D_p} \left( \mathbf{V}(\mathbf{r}(s, t)) \cdot \frac{\frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t}}{\left\| \frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t} \right\|} \right) \left\| \frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t} \right\| ds dt \quad (5.2)$$
$$= \iint_{D_p} \mathbf{V}(s, t) \cdot \left( \frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t} \right) ds dt = \iint_{D_p} \mathbf{V}(s, t) \cdot \mathbf{n} ds dt$$

这是第3.6节讨论的二维对应情况的一维推广。

区域 $D_p$ 是用与曲面 $\mathcal{S}$ 对应的 $(s, t)$ 坐标定义的。为了确定曲面上的微分面积，我们使用两个向量 $\frac{\partial \mathbf{r}}{\partial s} ds$ 和 $\frac{\partial \mathbf{r}}{\partial t} dt$ 的叉积。这个叉积给出了微分平行四边形的面积，记为 $dS$，如图5.2所示。这里，$\left\| \frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t} \right\|$ 表示这个平行四边形的标量面积。

使用公式 (5.1)，我们有

$$\frac{\partial \mathbf{r}}{\partial s} = \begin{bmatrix} \frac{\partial x}{\partial s} \ \frac{\partial y}{\partial s} \ \frac{\partial z}{\partial s} \end{bmatrix} ; \quad \frac{\partial \mathbf{r}}{\partial t} = \begin{bmatrix} \frac{\partial x}{\partial t} \ \frac{\partial y}{\partial t} \ \frac{\partial z}{\partial t} \end{bmatrix} \quad (5.3)$$

法向量 $\mathbf{n}$ 由叉积给出 [4]：

$$\mathbf{n} = \frac{\partial \mathbf{r}}{\partial s} \times \frac{\partial \mathbf{r}}{\partial t} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \ \frac{\partial x}{\partial s} & \frac{\partial y}{\partial s} & \frac{\partial z}{\partial s} \ \frac{\partial x}{\partial t} & \frac{\partial y}{\partial t} & \frac{\partial z}{\partial t} \end{vmatrix} = \begin{bmatrix} \frac{\partial y}{\partial s} \frac{\partial z}{\partial t} - \frac{\partial z}{\partial s} \frac{\partial y}{\partial t} \ \frac{\partial z}{\partial s} \frac{\partial x}{\partial t} - \frac{\partial x}{\partial s} \frac{\partial z}{\partial t} \ \frac{\partial x}{\partial s} \frac{\partial y}{\partial t} - \frac{\partial y}{\partial s} \frac{\partial x}{\partial t} \end{bmatrix} \quad (5.4)$$

关于 $\mathbf{n}$ 表达式通过叉积的详细推导可以在参考文献 [1] 中找到。

公式 (5.2) 的结果是一个标量。这意味着以下几点：

1.  如果 $\mathbf{V}$ 在某点与 $\mathcal{S}$ 相切，则在该点没有通量穿过曲面 $\mathcal{S}$，导致该点的通量为零。

## 5.1.2 示例：常向量场在球面上的通量

首先考虑一个简单的常向量场，表示为

$$\mathbf{V} = [c_x \ c_y \ c_z]^\top \quad (5.7)$$

其中 $c_x$、$c_y$ 和 $c_z$ 是给定的常数。假设曲面 $\mathcal{S}$ 是球面：

$$x^2 + y^2 + z^2 = a^2 \quad (5.8)$$

其中 $a$ 是球的半径。

1.  计算该向量场通过球面上半部分和下半部分的通量。
2.  计算该向量场通过整个球面的通量。

**解：** 由于曲面是球面，我们应使用球坐标进行计算。球坐标与笛卡尔坐标之间的映射在参考文献 [1] 中有详细讨论。然后可以使用公式 (5.4)，以 $\theta$ 和 $\phi$ 作为球坐标来计算单位法向量 **n**。这些公式在以下代码中直接使用：

```python
# Define variables and vector function:
x, y, z, θ, φ = symbols('x, y, z, θ, φ', real=True)
cx, cy, cz = symbols('c_x, c_y, c_z ', real=True)
a = symbols('a', positive=True)

Vc = Matrix([cx, cy, cz])                # the constant vector field
```

为了计算积分，我们编写以下 Python 函数以供重复使用：

```python
def flux_sphere(V, a, x, y, z, θ, φ):
    """
    Compute the flux of a given vector V across a spherical surface
    with radius a.
        inputs: V - sympy, the given vector function
                x, y, z - symbolic variables for Cartesian coordinates
                θ, φ - symbolic variables for spherical coordinates
                a - radius of the sphere
        return: n - normal vector on S
                I_f_U - Flux of V through upper spherical surface
                I_f_L - Flux of V through lower spherical surface
                I_f_F - Flux of V through entire spherical surface
    """
    # Sphere - Cartesian coordinates mapping:
    x_ = a*sin(θ)*cos(φ)   # x_, y_, z_ are x,y,z on the sphere surface
    y_ = a*sin(θ)*sin(φ)
    z_ = a*cos(θ)

    r_θ = Matrix([x_.diff(θ), y_.diff(θ), z_.diff(θ)])       # Jacobian
    r_φ = Matrix([x_.diff(φ), y_.diff(φ), z_.diff(φ)])
    n = gr.cross2vectors(r_θ, r_φ, sympy=True)       # normal vector on S

    dic = {x:x_, y:y_, z:z_}; pi = sp.pi
    I_f_U = integrate(integrate(V.subs(dic).T@n, (φ,0,2*pi)),(θ,0,pi/2))
    display(Math(f" \text{{Flux of V through upper spherical surface\n = }}{latex(I_f_U[0])}"))

    I_f_L = integrate(integrate(V.subs(dic).T@n,(φ,0,2*pi)),(θ,pi/2,pi))
    display(Math(f" \text{{Flux of V through lower spherical surface\n = }}{latex(I_f_L[0])}"))

    I_f_F = integrate(integrate(V.subs(dic).T@n, (φ,0,2*pi)),(θ,0,pi))
    display(Math(f" \text{{Flux of V through entire spherical surface\n = }}{latex(I_f_F[0])}"))
    return n, I_f_U, I_f_L, I_f_F
```

现在，我们使用 `flux_sphere()` 来求解：

```python
n_sphere, _, _, _ = flux_sphere(Vc, a, x, y, z, θ, φ)
```

$V$ 通过上半球面的通量 $= \pi a^2 c_z$
$V$ 通过下半球面的通量 $= -\pi a^2 c_z$
$V$ 通过整个球面的通量 $= 0$

我们发现：

1.  常向量场通过球面上半部分的通量等于该场在垂直 $z$ 方向上的强度 $c_z$，乘以半球面沿 $z$ 方向投影到 $(x, y)$ 平面上的面积。
2.  常向量场通过球面下半部分的通量等于该场在负垂直 $z$ 方向上的强度 $-c_z$，乘以半球面沿 $z$ 方向投影到 $(x, y)$ 平面上的面积。
3.  常向量场通过整个球面的通量为零。

这是因为球面上的外法向量方向在变化，而常向量场保持不变。这两个向量的点积解释了方向上的差异。或者，常向量场相对于 $x$-$y$ 平面是反对称的，而整个球面（包括其方向）是对称的，根据参考文献 [1] 第 4 章讨论的对称性性质，导致积分值为零。

在下一章讨论三维问题的散度定理时，可以给出另一种（或更好的）解释。

鼓励读者探索通过球面左半部分和右半部分的通量差异。

## 5.1.3 示例：位置向量场通过球面的通量

考虑位置向量场，表示为

$$\mathbf{V} = [x \quad y \quad z]^\top \qquad (5.9)$$

所有其他设置与前一个示例保持不变。让我们进行与之前相同的研究。

**解：问题分析。** 由于唯一的变化是向量场，许多代码行可以直接重用。此外，这个位置向量场相对于坐标原点是点对称的。鉴于球面也是点对称的，我们可以预期：

1.  只要被积曲面面积不为零，积分结果将始终为正值。
2.  通量应与被积曲面的面积成正比。

这个分析提供了部分解答。让我们编写以下代码片段来计算精确结果：

```python
Vp = Matrix([x, y, z]) # the position vector field

n_sphere, _, _, _ = flux_sphere(Vp, a, x, y, z, θ, φ)
```

$V$ 通过上半球面的通量 $= 2\pi a^3$
$V$ 通过下半球面的通量 $= 2\pi a^3$
$V$ 通过整个球面的通量 $= 4\pi a^3$

从这些结果中，我们观察到：

1.  无论积分的是上半球面还是下半球面，我们都得到了预期的相同结果。
2.  当使用整个球面时，积分值加倍，这也是预期的。

位置向量场像点光源一样向所有方向辐射。通过球面一部分的通量应与该部分曲面的面积成正比。这表明向量场的方向以及曲面的方向和面积对于确定积分值都至关重要。

下一节中的示例将进一步说明这一点。

## 5.1.4 示例：计算流出锥体的通量

考虑与公式 (5.9) 中相同的位矢场，将其作为矢量速度场。

这次，我们考虑一个**锥面**作为积分曲面 $\mathcal{S}$。其定义为

$$z = \sqrt{x^2 + y^2} \qquad (5.10)$$

计算速度场通过该锥面的通量。

**解：** 在这种情况下，曲面由 $z$ 定义。我们将使用公式 (5.6) 来计算法向量。所有其他计算与前一种情况类似。我们编写以下代码来求解：

```python
x, y, z = symbols('x, y, z', real=True)

Vp = Matrix([x, y, z])                     # the vector field
z_ = sp.sqrt(x**2 + y**2)   # x_, y_, and z_ are x,y,z on the surface
n = Matrix([-z_.diff(x), -z_.diff(y), 1])

dic = {z:z_}
I_f = integrate(integrate(Vp.subs(dic).T@n, (x, 0, 1)), (y, 0, 1))
print(f" Flux out of the cone surface = {I_f[0]}")
display(Math(f" \\text{{The dot-product is: }}\n    {latex((Vp.subs(dic).T@n)[0].simplify())}"))
```

Flux out of the cone surface = 0

The dot product: 0

我们发现通过锥面的通量为零。这是因为速度场垂直于锥面的法向量。场沿着锥面流动，因此没有通量穿过锥面。这再次证明了场相对于曲面法线的方向至关重要。

为了进一步强调这一点，让我们稍微改变矢量场的方向并计算通量：

```python
Vp2 = Matrix([x, y, z/2])                 # the direction changed vector field

I_f = integrate(integrate(Vp2.subs(dic).T@n, (x, 0, 1)), (y, 0, 1))
print(f" Flux out of the cone surface = {I_f[0].evalf(5)}")
display(Math(f" \\text{{The dot-product is: }}\n    {latex((Vp2.subs(dic).T@n)[0].simplify())}"))
```

Flux out of the cone surface = -0.38260

The dot product is $-\frac{\sqrt{x^2+y^2}}{2}$

我们发现点积不再为零，曲面积分得到了一个非零值。

现在，让我们考虑一个使用柱坐标的例子。

## 5.1.5 示例：速度场通过圆柱体的通量

考虑与公式 (5.9) 中相同的位矢作为速度场。

积分曲面是一个定义为

$x^2 + y^2 = a^2$ (5.11)

的圆柱体，其中 $a$ 是圆柱体的半径。

计算速度场在区域 $0 \le z \le h$ 内通过圆柱体的通量，其中 $h$ 是高度。

**解：** 由于积分曲面现在是一个圆柱体，我们将使用柱坐标 [1] 来完成此任务。我们编写以下代码来计算通过圆柱体的通量：

```python
x, y, θ, t = symbols('x, y, θ, t', real=True)
a, h = symbols('a, h', positive=True)

Vp = Matrix([x, y, z]) # the vector integrand

# Cylindric - Cartesian coordinate mapping:
x_ = a*cos(θ) # x_, y_, and z_ are x,y,z on the cylinder surface
y_ = a*sin(θ)
z_ = t

r_θ = Matrix([x_.diff(θ), y_.diff(θ), z_.diff(θ)]) # Jacobian
r_t = Matrix([x_.diff(t), y_.diff(t), z_.diff(t)])
n = gr.cross2vectors(r_θ, r_t, sympy=True) # normal vector on S

dic = {x:x_, y:y_, z:z_}
I_f = integrate(integrate(Vp.subs(dic).T@n, (θ,0,2*sp.pi)), (t, 0, h))

display(Math(f"\\text{{Flux through a cylinder = }}{latex(I_f[0])}"))
```

Flux through a cylinder = $2\pi a^2 h$

结果表明，通过圆柱体侧面的通量是场强 $a$（其中 $a = \sqrt{x^2 + y^2}$）乘以侧面积 $2\pi a h$。

## 5.1.6 关于不可微曲面上的积分

在计算通过圆柱体顶面的通量时，我们不能使用与侧面相同的 **n** 公式，因为顶面是平坦的，由 $z = h$ 定义。圆柱体的完整表面（包括顶部）在圆形边缘（这是一条带有折点的曲线）处不可微。因此，我们必须将顶面作为一个单独的部分处理，并进行分段积分。

对于 $z = h$ 的圆柱体顶面，单位法向量是 $\mathbf{n} = [0, 0, 1]^\top$。因此，$\mathbf{V} \cdot \mathbf{n} = h$。通过顶面的通量是 $h$ 乘以顶圆的面积 $\pi a^2$，得到 $\pi a^2 h$。对于 $z = 0$ 的底面，通量为零：$\pi a^2 \times 0 = 0$。

因此，通过圆柱体组合表面（包括顶盖和底盖）的总通量是 $2\pi a^2 h + \pi a^2 h + 0 = 3\pi a^2 h$。

## 5.1.7 示例：自旋场流出球体的通量

考虑定义为

$$\mathbf{s}_x = [0 \quad -z \quad y]^\top \qquad (5.12)$$

的速度场。

积分曲面仍然是之前定义的球面。

计算速度场通过球体上表面的通量。

**解：** 我们编写以下代码来完成此任务：

```python
Vsx = Matrix([0, -z, y]) # the spin vector field

n_sphere, _, _, _ = flux_sphere(Vsx, a, x, y, z, θ, φ)
```

Flux of $V$ through upper spherical surface $= 0$

Flux of $V$ through lower spherical surface $= 0$

Flux of $V$ through entire spherical surface $= 0$

我们发现所有这些计算情况下的通量都为零。这是因为自旋场平行于任何球面的表面旋转。自然没有通量穿过表面。

如果速度场是位矢场和自旋场的混合，例如，

$$\mathbf{s}_x = [x \quad -z \quad y]^\top \qquad (5.13)$$

第一个分量 $x$ 是位矢场的一个分量，而其余两个分量对应于自旋场。通量应该包含来自位矢场的贡献。以下代码证实了这一预测：

```python
Vps = Matrix([x, -z, y]) # the spin vector field

n_sphere, _, _, _ = flux_sphere(Vps, a, x, y, z, θ, φ)
```

Flux of $V$ through upper spherical surface = $\frac{2\pi a^3}{3}$

Flux of $V$ through lower spherical surface = $\frac{2\pi a^3}{3}$

Flux of $V$ through entire spherical surface = $\frac{4\pi a^3}{3}$

这些通量是前一个例子中获得的完整位矢场通量的三分之一。没有捕获到任何自旋分量。

我们将在下一章讨论矢量场的散度时看到更多例子，因为区域内的散度与穿过区域边界曲面的通量直接相关，类似于前一章的讨论。

## 5.2 结语

本章详细研究了各种类型的三维标量和矢量函数的曲面积分及其应用。提出了许多用于计算曲面积分的公式、技术和 Python 代码。这些积分产生了三维曲面的重要几何特征以及矢量场穿过三维曲面的通量。我们已经为以下任务制定了公式和 Python 代码：

- 1. 矢量场穿过三维曲面的通量，包括圆形、球形和圆柱形曲面；
- 2. 除了参考文献 [1] 中给出的标量函数在连续曲面上的积分示例外，还给出了大量示例。

下一章将讨论矢量场的曲面积分如何与三维区域积分相关：散度定理，这是二维格林散度定理的扩展。

## 参考文献

- [1] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [2] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [3] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.

# 第6章

# 散度定理

```python
# Place cursor in this cell, and press Ctrl+Enter to import dependences.
import sys
sys.path.append('../grbin/')

from commonImports import *
import grcodes as gr
importlib.reload(gr)

init_printing(use_unicode=True)
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在前一章中，讨论了三维标量和矢量函数的曲面积分，以及计算矢量场穿过三维曲面通量的技术和代码。本章探讨了矢量场的曲面积分如何与三维区域积分相关，从而引出散度定理，这是第4章讨论的二维格林定理的扩展。将介绍用于检验各种类型矢量场散度定理的技术和代码。

本章的编写参考了参考文献 [1–3] 中的教科书。维基百科页面，特别是关于曲面积分 (https://en.wikipedia.org/wiki/Green%27s_theorem) 和散度定理 (https://en.wikipedia.org/wiki/Divergence_theorem) 的页面，作为有价值的补充参考。

在开发演示示例的代码时，同时使用了 NumPy 和 SymPy。与 ChatGPT、Gemini 和 Bing 的讨论也极大地帮助了编码和本章的准备工作。

## 6.1 表达式

考虑一个可微向量场，定义在由光滑（或分段光滑且具有有限段数）曲面边界 $\mathcal{S}$ 所包围的三维区域 $\mathcal{D}$ 内，如图 6.1 所示。

该向量场的表达式为

$$ \mathbf{V} = \begin{bmatrix} V_x(x, y, z) \\ V_y(x, y, z) \\ V_z(x, y, z) \end{bmatrix} = \begin{bmatrix} M(x, y, z) \\ N(x, y, z) \\ P(x, y, z) \end{bmatrix} \quad (6.1) $$

其中 $V_x$、$V_y$ 和 $V_z$ 是三个分量函数。在文献中，它们通常分别记为 $M$、$N$ 和 $P$。在曲面边界 $\mathcal{S}$ 上，介质可以流入和流出。散度定理将向量场在三维区域上的体积分与该场穿过区域边界的面积分联系起来。其表达式为

$$ \oint_{\mathcal{S}} (\mathbf{V} \cdot \mathbf{n}) \mathrm{d}S = \iiint_{\mathcal{D}} \underbrace{\left( \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} + \frac{\partial V_z}{\partial z} \right)}_{\mathrm{div} \mathbf{V}} \mathrm{d}x \, \mathrm{d}y \, \mathrm{d}z \quad (6.2) $$

或简写为

$$ \underbrace{\oint_{\mathcal{S}} \mathbf{V} \cdot \mathbf{n} \mathrm{d}S}_{\text{总通量}} = \underbrace{\iiint_{\mathcal{D}} \nabla \cdot \mathbf{V} \, \mathrm{d}V}_{\text{总散度}} \quad (6.3) $$

此处，我们要求所有被积函数可积，等式才能成立。我们还要求区域是单连通的，如第 4 章第 4.1.1 节所述。如果区域是多连通的，则需要进行切割使其变为单连通。

![](img/8b8f943276b1bc59714398e29e4a5e06_164_0.png)

在解释上述方程中的各项之前，让我们进行一个简单的分析：

1.  如果 $\mathbf{V} = 0$，则有 $0 = 0$。该方程显然成立。
2.  如果 $\mathbf{V} = \mathbf{c}$，其中 $\mathbf{c}$ 是一个常向量，则该方程成立，原因如下。在右侧，由于求导，$\nabla \cdot \mathbf{V} = 0$。在左侧，$\oint_S \mathbf{c} \cdot \mathbf{n} dS$ 为零，因为边界积分是封闭的，其结果是所有法向量的总和。当在整个光滑曲面上积分时，它消失。这代表一个简单的**无散**场，这在上一章中已详细讨论。

方程 (6.3) 是二维版本方程 (4.37) 的推广。让我们考察方程 (6.3) 中各项的含义。

## 6.1.1 三维守恒定律的陈述

左侧表示在区域 $\mathcal{D}$ 的曲面边界 $S$ 上的闭合曲面积分，$\mathbf{n}$ 是 $S$ 上的外法向量。通常，$\mathbf{n} dS$ 被写作 $d\mathbf{S}$。这一项的物理意义取决于物理问题的类型。例如，如果向量场是速度场，$\oint_S \mathbf{V} \cdot \mathbf{n} dS$ 表示向量场穿过包围区域 $\mathcal{D}$ 的曲面 $S$ 的通量（流量）。由于点积运算，沿边界曲面（沿边界循环）的流动不被计入。因此，它代表穿过曲面的净流入和流出，并且是一个标量值，这在第 4 章中已进行了详细研究。

右侧是区域 $\mathcal{D}$ 上的体积分。它度量 $\mathcal{D}$ 中所有散度的总和。如果向量场是速度场，它度量的是 $\mathcal{D}$ 中分布源的强度。因此，这必须等于穿过闭合边界 $S$ 的通量。本质上，散度定理是质量守恒定律的数学描述，类似于第 4 章第 4.5 节讨论的二维情况。

二维情况下守恒定律的严格证明在第 4 章第 4.5 节给出，可以推广到三维。因此，我们在此不再重复。

## 6.1.2 三维微积分基本定理

读者可以将散度定理与参考文献 [4] 第 4.1.9 节中研究的**微积分第一基本定理**及其在第 4 章第 4.4 节（特别是图 4.6）中讨论的二维推广进行比较。

这种比较可以很好地理解一维和二维情况下的散度如何在区域内部相互抵消，以及为什么它只在边界上等于通量。比较可能得出结论：散度定理是微积分第一基本定理应用于二维积分的维度推广。

散度定理的直观解释和证明可以在维基百科的散度定理页面 (https://en.wikipedia.org/wiki/Divergence_theorem) 找到。我们在此不再重复。相反，让我们看一些例子。

## 6.2 案例研究：球体上的散度定理

在这个案例研究中，我们旨在考察以下内容：

- 给定向量场 **V** 在区域内任意一点的散度，
- 半径为 $a$ 的球形区域内向量场的总散度，
- 向量场散度在球体上的体积分，
- 向量场从球面流出的总通量，
- 检验各种类型向量场是否满足散度定理。

### 6.2.1 检验向量场的 Python 代码

为了方便我们的研究，我们编写了以下 Python 函数来检验给定向量场是否满足散度定理。代码通过注释使其自解释：

```python
def exam_DivThm_sphere(V, X, a):
    '''Examine a given vector field V that is differentiable over
    a spherical domain with radius a. The code prints out
    1 The divergence of the vector field in the domain.
    2 The total divergence of V over spherical domain with radius a.
    3 The total flux of the vector field across the sphere surface.
    4 Whether or not the divergence theorem holds.
    '''
    r = sp.symbols('r', nonnegative=True)  # radial coordinate, spheres
    θ, φ = symbols('θ, φ', real=True)
    x, y, z = X
    #V_ball = 4*sp.pi*a**3/3 # volume of sphere of a; used for checking
    div_V = (gr.div_vf(V, X)).simplify()    # divergence of the vector field
    display(Math(f" \text{{Divergence of the vector field}}\
```

解答：我们使用 exam_DivThm_sphere() 和以下代码片段来执行任务：

```python
x, y, z = symbols('x, y, z', real=True)
a = symbols('a', nonnegative=True)            # radius of the sphere
X = Matrix([x, y, z])

sx = Matrix([0,-z, y])
# the given vector field
exam_DivThm_sphere(sx, X, a)
```

Divergence of the vector field = 0
Integrand of the domain integral = 0
Total flux of the vector field across the sphere surface = 0
Total divergence over the sphere = 0
Does the divergence theorem hold? True

```python
# For sy:
sy = Matrix([z, 0, -x])            # the given vector field
exam_DivThm_sphere(sy, X, a)
```

Divergence of the vector field = 0
Integrand of the domain integral = 0
Total flux of the vector field across the sphere surface = 0
Total divergence over the sphere = 0
Does the divergence theorem hold? True

```python
# For sz:
sz = Matrix([-y, x, 0])            # the given vector field
exam_DivThm_sphere(sz, X, a)
```

Divergence of the vector field = 0
Integrand of the domain integral = 0
Total flux of the vector field across the sphere surface = 0
Total divergence over the sphere = 0
Does the divergence theorem hold? True

```python
## For sz with the spin center is shifted:
c = symbols('c', real=True)
sx = Matrix([-y+2*c, x+3*c, 4*c])
# the given vector field
exam_DivThm_sphere(sx, X, a)
```

Divergence of the vector field = 0
Integrand of the domain integral = 0
Total flux of the vector field across the sphere surface = 0
Total divergence over the sphere = 0
Does the divergence theorem hold? True

如所见，自旋场的散度为零，自旋场在任何闭合球体上的通量为零，并且散度定理成立。这是因为场的构造导致这些分量函数的偏导数为零。自旋流循环流动，净流入和流出为零，无论自旋中心是否偏移，这都保持不变。散度算子消除了分量函数中任何常数项的影响。

我们注意到以下几点：

> 无论自旋场的中心位于何处，自旋场都是无散的。

### 6.2.3 示例：位置场，常散度

考虑位置场

$$\mathbf{r}_1 = \begin{bmatrix} x \\ y \\ z \end{bmatrix}; \quad \mathbf{r}_2 = \begin{bmatrix} x \\ y \\ z + c/2 \end{bmatrix}; \quad \mathbf{r}_3 = \begin{bmatrix} x \\ y \\ z + 2c \end{bmatrix} \qquad (6.5)$$

其中 $c$ 是用于平移场中心的任意常数。

证明以下内容：

1.  这些场具有常散度。
2.  以原点为中心的球体上的面积分等于体积分，并且散度定理成立。

**解答：** 我们使用以下代码来执行任务：

```python
# Consider r1:

x, y, z = symbols('x, y, z', real=True)
a = symbols('a', positive=True)          # radius of the sphere

r1 = Matrix([x, y, z])                   # the given vector field
exam_DivThm_sphere(r1, X, a)
```

向量场的散度 = 3
域积分的被积函数 = $3r^2 \sin(\theta)$
向量场穿过球面的总通量 = $4\pi a^3$
球体上的总散度 = $4\pi a^3$
**散度定理是否成立？是**

```
1 # 考虑 r2：
2 r2 = Matrix([x,y,z+c/2]) # 给定的向量场
3 exam_DivThm_sphere(r2, X, a)
```

向量场的散度 = 3
域积分的被积函数 = $3r^2 \sin(\theta)$
向量场穿过球面的总通量 = $4\pi a^3$
球体上的总散度 = $4\pi a^3$
**散度定理是否成立？是**

```
1 # 考虑 r3：
2 r3 = Matrix([x,y,z+2*c]) # 给定的向量场
3 exam_DivThm_sphere(r3, X, a)
```

向量场的散度 = 3
域积分的被积函数 = $3r^2 \sin(\theta)$
向量场穿过球面的总通量 = $4\pi a^3$
球体上的总散度 = $4\pi a^3$
**散度定理是否成立？是**

我们发现以下结论：

- 1. 位置（径向流）场的散度为 3。
- 2. 球体上的总散度是球体体积的三倍。这一发现可用于计算域的体积，类似于我们计算二维域面积的方法。
- 3. 闭合球面上的通量等于总散度，散度定理成立。

这一发现对于 $\mathbf{r}_2$ 和 $\mathbf{r}_3$ 同样成立，意味着在这些情况下径向流的中心位置无关紧要。这是因为位置场的构造导致整个空间具有相同的恒定散度 3。散度算子中的微分消除了平移常数。任何域的总散度都是其体积的三倍，无论其形状如何。

## 6.2.4 示例：三维引力场的检验

考虑定义为以下形式的三维**引力场**

$$\mathbf{r}_g = \begin{bmatrix} -x/r^3 \\ -y/r^3 \\ -z/r^3 \end{bmatrix} \quad (6.6)$$

其中 $r$ 由下式给出

$$r = \sqrt{x^2 + y^2 + z^2} \quad (6.7)$$

检验以原点为中心的球面上的面积分是否等于同一球体上的体积分，以及散度定理是否成立。

**解：** 我们使用相同的代码执行此任务：

```
1 x, y, z = symbols('x, y, z', real=True)
2 a = symbols('a', positive=True) # 球体半径
3 r_ = sp.sqrt(x**2 + y**2 + z**2)
4 V = Matrix([-x/r_**3, -y/r_**3, -z/r_**3]) # 引力场
5 exam_DivThm_sphere(V, X, a)
```

向量场的散度 = 0
域积分的被积函数 = 0
向量场穿过球面的总通量 = $-4\pi$
球体上的总散度 = 0
**散度定理是否成立？** 否

这次观察到散度定理在此情况下不成立。尽管球面上的通量计算是正确的，但问题出在引力场散度的计算上。由于 $r^3$ 位于向量场函数的分母中，在 $(0,0,0)$ 处存在一个奇点，也称为极点。场函数在该点不可微。在 `exam_DivThm_sphere()` 函数中，我们仍然计算了其散度，结果得到了一个错误的零值！这个结果是不正确的。这违反了公式 (6.3) 中为散度定理设定的条件。散度定理本不应成立，代码也反映了这一点。请注意，极点的影响被面积分所捕捉。这种情况与第 4 章讨论的二维中的奇异位置场和自旋场非常相似。

对于定义为 $[x/r^3, y/r^3, z/r^3]^\top$（符号相反）的静电场，也会出现相同的问题。在波传播问题中经常出现类似问题，需要使用复围道积分来处理此类情况。由于对于具有极点的域，解可能不唯一，因此必须考虑问题的物理背景，以确定具有物理意义的适当解。感兴趣的读者可参考文献 [5]。我们将在本卷中不再进一步讨论，但请注意以下一点：

> 散度定理要求向量场是可微的。

## 6.2.5 示例：太阳中热通量向量的检验

假设太阳是一个理想的球体，其内部温度相对于中心是点对称的，可表示为

$$T = \ln \frac{1}{r} \quad (6.8)$$

其中 $r$ 是径向坐标：$r = \sqrt{x^2 + y^2 + z^2}$。

根据傅里叶定律，热通量向量由下式给出

$$\mathbf{q} = -\nabla T \quad (6.9)$$

检验热通量向量 $\mathbf{q}$ 在球面上的面积分是否等于其散度在同一球体上的体积分，以及散度定理是否成立。

**解：** 我们使用相同的代码执行此任务：

```
1 r, x, y, z = symbols('r, x, y, z', real=True)
2 a = symbols('a', positive=True) # 球体半径
3 X = Matrix([x, y, z])
4 r_ = sp.sqrt(x**2 + y**2 + z**2)
5 
6 T = sp.log(1/r_)
7 q = -gr.grad_f(T, X)
8 display(Math(f"\ q=-∇T = {latex(q)} "))
9 exam_DivThm_sphere(q, X, a)
```

$$q = -\nabla T = \begin{bmatrix} \frac{x}{x^2+y^2+z^2} \\ \frac{y}{x^2+y^2+z^2} \\ \frac{z}{x^2+y^2+z^2} \end{bmatrix}$$

向量场的散度 $= \frac{1}{x^2 + y^2 + z^2}$

域积分的被积函数 = $\sin(\theta)$
向量场穿过球面的总通量 = $4\pi a$
球体上的总散度 = $4\pi a$
**散度定理是否成立？是**

请注意，在这种情况下，温度在 $r = 0$ 处是奇异的，热通量向量 $\mathbf{q}$ 在 $r = 0$ 处也未定义。然而，这种奇异性是可去的，因为 $\mathbf{q}$ 各分量的分子之和在 $r=0$ 处趋近于零的速率与分母相同 [4]。散度（偏导数之和）变为 $\frac{1}{x^2+y^2+z^2} = \frac{1}{r^2}$（见上述结果），它在球域内是可积的。体积标量（见参考文献 [4]）为 $r^2 \sin \theta$，它与 $1/r^2$ 相消，有效地消除了奇异性，因此可以积分。由于这一特性，散度定理对于这个热通量向量场成立。

## 6.3 应用：偏微分方程的推导

散度定理的另一个重要应用是推导控制重要实际问题的偏微分方程（PDE）。作为示例，本节介绍一个推导质量守恒定律 PDE 的过程，这是最基本的定律之一。

### 6.3.1 积分形式的物理定律

物理学中的许多定律通常可以很容易地写成积分形式。例如，质量守恒定律可以表述为

$$\oint_S \rho \mathbf{F} \cdot \mathbf{n} dS = - \frac{d}{dt} \iiint_D \rho dV \quad (6.10)$$

这是质量守恒的物理陈述。离开表面的质量等于体积内质量变化率的负值。它代表了物理质量守恒定律的积分形式。

使用公式 (6.3) 中的散度定理，上述方程的左侧可以写为

$$\oint_S \rho \mathbf{F} \cdot \mathbf{n} dS = \iiint_D \nabla \cdot (\rho \mathbf{F}) dV \quad (6.11)$$

由公式 (6.10) 和 (6.11) 得到

$$ \iiint_{\mathcal{D}} \nabla \cdot (\rho \mathbf{F}) \mathrm{d}V = -\frac{\mathrm{d}}{\mathrm{d}t} \iiint_{\mathcal{D}} \rho \mathrm{d}V \qquad (6.12) $$

整理后，我们得到

$$ \iiint_{\mathcal{D}} \left[ \frac{\mathrm{d}\rho}{\mathrm{d}t} + \nabla \cdot (\rho \mathbf{F}) \right] \mathrm{d}V = 0 \qquad (6.13) $$

## 6.4 偏微分方程形式的物理定律

现在，由于上述方程中的域 $\mathcal{D}$ 是任意的——意味着它可以是任何大小和形状——公式 (6.13) 必须普遍成立。这只有在方括号内的项为零时才可能发生。反之，如果方括号内的项在某个域内非零，我们总能在该域内找到一个更小的域，使得方括号内的项全为正或全为负，这将导致积分非零。因此，为了使公式 (6.13) 对任何 $\mathcal{D}$ 成立，方括号内的项必须为零。我们最终得到

$$ \frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{F}) = 0 \qquad (6.14) $$

这就是质量守恒定律的偏微分方程，通常称为质量连续性方程。我们可以看到，散度定理是推导物理问题控制偏微分方程的有用工具，前提是它们具有相应的积分形式的物理定律。它适用于推导各种物理现象的偏微分方程，包括传热和固体力学问题 [3]。

为什么我们需要偏微分方程？我们要求解问题的偏微分方程的原因是，已经开发了有效的计算方法来求解它们并找到有用的解。值得注意的是，本卷将不深入探讨求解偏微分方程的技术，因为我们计划在未来的卷中专门讨论这个主题。

## 6.5 结束语

本章重点介绍了三维向量函数的体积分。我们给出了计算体积的公式、技术和 Python 代码

## 第7章

## 斯托克斯定理

第4章详细讨论了二维向量场的格林定理，涉及曲线积分和二维区域积分。本章研究斯托克斯定理，它是格林环量定理在三维（3D）空间中的推广，导出了三维空间中一个曲面上的能量守恒定律。本章的重点将放在检验斯托克斯定理的技术和代码上。同时，也将介绍为保守场生成势函数的技术和代码。

本章的写作参考了文献[1-3]中的教科书。维基百科页面，特别是关于积分（https://en.wikipedia.org/wiki/Integral）、曲面积分（https://en.wikipedia.org/wiki/Surface_integral）、格林定理（https://en.wikipedia.org/wiki/Green%27s_theorem）和斯托克斯定理（https://en.wikipedia.org/wiki/Stokes%27_theorem）的页面，作为宝贵的补充参考。

演示示例的代码开发同时使用了NumPy和SymPy。与ChatGPT、Gemini和Bing的讨论也极大地帮助了编码和本章的准备工作。

### 7.1 公式表述

考虑一个定义在三维空间中单连通曲面 $\mathcal{S}$ 上的可微向量场 $\mathbf{V}$，该曲面由一条光滑（或至少分段光滑且段数有限）曲线 $\mathcal{C}$ 围成。它表示为

$$\mathbf{V} = \begin{bmatrix} V_x(x, y, z) \\ V_y(x, y, z) \\ V_z(x, y, z) \end{bmatrix} = \begin{bmatrix} M(x, y, z) \\ N(x, y, z) \\ P(x, y, z) \end{bmatrix} \quad (7.1)$$

其中 $V_x$、$V_y$ 和 $V_z$ 是 $\mathbf{V}$ 的分量函数。在文献中，它们通常分别记为 $M$、$N$ 和 $P$。

斯托克斯定理指出

$$\underbrace{\oint_{\mathcal{C}} (V_x \, dx + V_y \, dy + V_z \, dz)}_{\text{沿曲线 } \mathcal{C} \text{ 的总功}}$$

$$= \iint_{\mathcal{S}} \left[ \underbrace{\left( \frac{\partial V_z}{\partial y} - \frac{\partial V_y}{\partial z} \right) \, dy dz}_{n_x dS} + \underbrace{\left( \frac{\partial V_x}{\partial z} - \frac{\partial V_z}{\partial x} \right) \, dx dz}_{n_y dS} + \underbrace{\left( \frac{\partial V_y}{\partial x} - \frac{\partial V_x}{\partial y} \right) \, dx dy}_{n_z dS} \right] \quad (7.2)$$

或简写为

$$\oint_{\mathcal{C}} \mathbf{V} \cdot \mathbf{t} ds = \iint_{\mathcal{S}} (\text{旋度 } \mathbf{V}) \cdot \mathbf{n} dS \quad (7.3)$$

其中旋度 $\mathbf{V}$ 的定义见公式 (2.21)，且 $\mathbf{n} dS = d\mathbf{r}$，其中 $\mathbf{r}$ 是位置向量（参见第4章）。

这里，我们还要求曲面 $\mathcal{S}$ 是单连通的，如第4章第4.1.1节所述。如果区域是多连通的，则需要进行切割使其变为单连通。

通常，我们还要求所有这些被积函数都是可积的。由于假设向量函数是可微的，这些被积函数通常是（黎曼）可积的，尽管我们可能无法找到原函数的解析形式。

在公式 (7.3) 中，$\mathcal{C}$ 和 $\mathcal{S}$ 通常都在三维空间中，如图 7.1 所示。

![](img/8b8f943276b1bc59714398e29e4a5e06_179_0.png)

**图 7.1.** 三维空间中由边界曲线 $\mathcal{C}$ 围成的曲面 $\mathcal{S}$。

曲线积分遵循标准的逆时针（CCW）和右手定则约定。然而，由于所有内容都在三维空间中，我们需要更加小心：当沿着 $\mathcal{C}$ 行走时，必须始终保持 $\mathcal{S}$ 在左侧，并确保头部方向与 $\mathcal{S}$ 的单位法向量 $\mathbf{n}$ 的方向一致。为方便起见，我们将此称为逆时针右手头部朝上规则。

以下代码在Python中定义了公式 (7.2) 中使用的向量：

```python
# Define variables and functions:

x, y, z = sp.symbols('x, y, z ')
X = sp.Matrix([x, y, z])
nx, ny, nz = sp.symbols('n_x, n_y, n_z')

Vx = Function('V_x')(x, y, z)
Vy = Function('V_y')(x, y, z)
Vz = Function('V_z')(x, y, z)
V = sp.Matrix([Vx, Vy, Vz])

V = sp.Matrix([Vx, Vy, Vz])
n = sp.Matrix([nx, ny, nz])
curl_V = gr.curl_vf(V, X)
display(Math(f"\text{{curl_V = }}{latex(curl_V)};\;\;\n\text{{n on surface $S$ = }}{latex(n)}"))
```

$$\text{旋度\_V} = \begin{bmatrix} -\frac{\partial}{\partial z}V_y(x,y,z) + \frac{\partial}{\partial y}V_z(x,y,z) \\ \frac{\partial}{\partial z}V_x(x,y,z) - \frac{\partial}{\partial x}V_z(x,y,z) \\ -\frac{\partial}{\partial y}V_x(x,y,z) + \frac{\partial}{\partial x}V_y(x,y,z) \end{bmatrix} ; \quad \mathbf{n} \text{ 在曲面 } S \text{ 上} = \begin{bmatrix} n_x \\ n_y \\ n_z \end{bmatrix}$$

```python
# curl_V.dot(n) # one may take a look at the integrand, long expression
```

### 7.2 与格林定理的比较

为了理解上述方程，让我们将其与二维区域中沿曲线的格林定理进行比较：

$$\oint_{\mathcal{C}} \mathbf{V} \cdot \mathbf{t} \, \mathrm{d}s = \iint_{\mathcal{D}} \mathrm{curl}_z \mathbf{V} \, \mathrm{d}A \qquad (7.4)$$

其中 $\mathrm{curl}_z\mathbf{V}$ 是二维旋度，即公式 (2.22) 中定义的三维旋度的 $z$ 分量，因此是一个标量。

主要区别如下：

- 1. 公式 (7.3) 中的 $\mathcal{C}$ 是三维空间中的一条曲线，而公式 (7.4) 中的 $\mathcal{C}$ 是二维空间中的一条曲线。
- 2. 公式 (7.3) 中的 $\mathcal{S}$ 是三维空间中的一个曲面，而公式 (7.4) 中的 $\mathcal{D}$ 是一个二维平面。

将公式 (7.4) 与公式 (7.3) 进行更详细的比较，有助于更好地理解斯托克斯定理：

- 1. 假设 $\mathcal{S}$ 位于 $(x, y)$ 平面内，此时 $\mathbf{n}$ 指向 $z$ 方向。这两个方程的左边显然是相同的。此外，$\mathbf{V}$ 的三维旋度投影到 $\mathbf{n}$ 上（即公式 (7.4) 右边的点积），变成了 $\mathrm{curl}_z \mathbf{V}$。这意味着这两个方程的右边也是相同的，使得公式 (7.3) 成为公式 (7.4) 的一个特例。两个方程都表明，力场 $\mathbf{V}$ 沿闭合曲线 $\mathcal{C}$ 所做的功等于 $\mathbf{V}$ 关于 $z$ 轴在曲面 $\mathcal{S}$ 上的总环量。
- 2. 在三维情况下，我们使用公式 (7.3)。公式 (7.4) 左边的功的度量仍然应该使用点积，但沿着三维曲线 $\mathcal{C}$。三维曲面 $\mathcal{S}$ 上微分面积的局部环量的度量应该是局部旋度投影到局部法向量 $\mathbf{n}$ 上，而 $\mathbf{n}$ 随位置变化。总环量是所有这些局部环量的积分。因此，公式 (7.3) 为三维空间中的曲面提供了一个正确的守恒定律度量。

更详细的证明可以在文献[1]和维基百科的斯托克斯定理页面（https://en.wikipedia.org/wiki/Stokes%27_theorem）上找到。

让我们看一些使用Python的例子。首先，我们将编写以下代码来检验给定的向量场是否满足斯托克斯定理：

## 参考文献

- [1] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [5] G.R. Liu and Z.C. Xi, *Elastic Waves in Anisotropic Laminates*, CRC Press, New York, 2001.

![](img/8b8f943276b1bc59714398e29e4a5e06_181_0.png)

图 7.2. (a) 一个由圆（红色）围成的球面（阴影部分），以及 (b) 一个由同一圆（红色）围成的平面圆盘（阴影部分）。

## 7.3 用于检验斯托克斯定理的 Python 函数

让我们编写以下 Python 代码，以检验任意给定向量场的斯托克斯定理。此代码将帮助我们研究多种情况。为了便于创建曲面及其边界曲线，我们使用球体的上半部分来创建一个部分球面 $\mathcal{S}$ 及其圆形边界曲线 $\mathcal{C}$，如图 7.2(a) 所示。

该 Python 函数可以执行的任务在代码的文档字符串中有详细说明：

```python
def exam_StokesThm_sphere(V, X, a, polarθ):
    """Examine a given vector field V that is differentiable over
    a spherical domain. The code prints out
    1 curl vector of the vector field V.
    2 The total circulation of the field over a partial surface of
      a sphere controled by polarθ.
    3 The total work done by V along the circular boundary curve of
      the partial surface.
    4 Whether or not the Stokes' theorem holds.
    The code uses a upper part of a sphere to create a partial
    spheric surface S with a circular boundary curve C. The size of
    the surface and curve is controled by the polar angle: polar θ.
    Positive n is outwords from the sphere.
    """
```

```python
θ, φ = symbols('θ, φ', real=True)
x, y, z = X

# 对闭合底圆 C 的积分：
θ_ = polarθ
xC = a*sin(θ_)*cos(φ)           # xC, yC, 和 zC 是曲线上的 x,y,z 坐标
yC = a*sin(θ_)*sin(φ)
zC = a*cos(θ_)
dicC = {x:xC, y:yC, z:zC}

dr = Matrix([xC.diff(φ), yC.diff(φ), zC.diff(φ)])
fIC = V.T@dr                     # dr = ndS 是曲线积分的被积函数
Int = integrate
Fdr = Int(fIC.subs(dicC), (φ,0,2*sp.pi)).simplify()

# 对部分球面 S 的积分：
xS = a*sin(θ)*cos(φ)            # xS, yS, 和 zS 是曲面上的 x,y,z 坐标
yS = a*sin(θ)*sin(φ)
zS = a*cos(θ)
dicS = {x:xS, y:yS, z:zS}
curl_V = gr.curl_vf(V, X)
display(Math(f"\text{{Curl.T of the vector field}} = \n{latex(curl_V.T)}"))
fIS = (curl_V.T@X/sp.sqrt(x**2+y**2+z**2))*(a**2 *sin(θ)).simplify()
# 曲面积分的被积函数，detJ = a**2 *sin(θ)
curlFS = Int(Int(fIS.subs(dicS),(φ,0,2*sp.pi)),(θ,0,θ_)).simplify()

Fdr = Fdr.extract([0],[0])[0,0] if Fdr else Fdr # 用于打印结果
curlFS = curlFS.extract([0],[0])[0,0] if curlFS else curlFS
display(Math(f"\text{{Work done by the field along base circle}}\n= {latex(Fdr)}"))
display(Math(f"\text{{Total circulation over spheric surface}} \n= {latex(curlFS)}"))
print(f" Does the Stokes' theorem hold?{Fdr==curlFS}")
```

### 7.3.1 示例：旋转场、环量与斯托克斯定理

考虑由公式 (3.7) 给出的旋转场。这些场表示相对于 $x$、$y$ 和 $z$ 轴的三维旋转效应。曲面 $\mathcal{S}$ 是球体的上半部分，曲线 $\mathcal{C}$ 是 $\mathcal{S}$ 的圆形边界，如图 7.2 所示。

**任务：**

- 1. 通过沿 $\mathcal{C}$ 的曲线积分，求出向量场所做的功。
- 2. 证明该旋转场具有旋度。
- 3. 使用旋度，通过曲面积分求出场的总环量。
- 4. 证明斯托克斯定理成立：通过旋度在球面 $S$ 的任意部分上的曲面积分得到的总环量，应等于通过向量场沿 $C$ 的曲线积分得到的功。

**解答：** 我们使用 `exam_StokesThm_sphere()` 和以下代码片段来执行任务。使用不同的极角 $\theta$ 来创建各种大小的曲面（和曲线）：

```python
# 定义变量：
x, y, z = symbols('x, y, z', real=True)
X = Matrix([x, y, z])
a = symbols('a', positive=True)          # 球体的半径

sx = Matrix([0, -z, y])                  # 给定的向量场
sy = Matrix([z, 0, -x])
sz = Matrix([-y, x, 0])
exam_StokesThm_sphere(sz, X, a, sp.pi/2) # 使用上半球
```

向量场的旋度转置 = $[0\ 0\ 2]$
场沿底圆所做的功 = $2\pi a^2$
球面上的总环量 = $2\pi a^2$
**斯托克斯定理成立吗？ True**

我们发现旋转场 $\mathbf{s}_z$ 具有环量。通过曲面积分计算的总环量与沿曲线所做的功相同，这证实了斯托克斯定理成立。还请注意，总环量与投影到 $x-y$ 平面上的面积成正比。如果通过改变极角来减小投影面积，总环量应按比例减小。以下代码片段证实了这一点：

```python
exam_StokesThm_sphere(sz, X, a, sp.pi/3)       # 使用上部 1/3 球体
#exam_StokesThm_sphere(sz, X, a, 2*sp.pi/3)    # 或上部 2/3 球体
```

向量场的旋度转置 = $[0\ 0\ 2]$
场沿底圆所做的功 = $\frac{3\pi a^2}{2}$
球面上的总环量 = $\frac{3\pi a^2}{2}$
**斯托克斯定理成立吗？ True**

让我们使用半球来检验 $s_y$：

```python
exam_StokesThm_sphere(sy, X, a, sp.pi/2)
```

向量场的旋度转置 = $[0\ 2\ 0]$
场沿底圆所做的功 = 0
球面上的总环量 = 0
**斯托克斯定理成立吗？ True**

这一次，尽管场的旋度非零，但总环量为零。这是因为该旋转场是相对于 $y$ 轴旋转的，而其第二个分量非零。由球体上半部分形成的任何曲面都无法捕捉到这种旋转场的环量。如果使用适当水平定向的部分球体，则应能捕捉到环量。$s_x$ 的情况也类似。无论如何，斯托克斯定理都成立。我们注意到以下几点：

> 斯托克斯定理捕捉了向量场的旋转行为。它是关于向量场旋度的定理。由于任何向量场的旋度都是一个向量，因此曲面除了大小之外，还必须具有正确的方向才能捕捉到旋转行为。

### 7.3.2 示例：位置场，无环量

考虑公式 (3.2) 中定义的位置场；通过使用相同的 Python 函数，我们可以轻松地检验环量：

```python
r1 = Matrix([x, y, z])  # 给定的向量场
exam_StokesThm_sphere(r1, X, a, sp.pi/3)
```

向量场的旋度转置 = $[0\ 0\ 0]$
场沿底圆所做的功 = 0
球面上的总环量 = 0
**斯托克斯定理成立吗？ True**

我们发现环量为零。这是因为位置（径向）场是无环量场。斯托克斯定理的右边始终为零，因为被积函数（旋度）为零。因此，无论使用何种形状的曲面，这都成立。左边显然不为零，但斯托克斯定理指出它必须为零。

对于其他两个径向场或任何中心偏移的径向场也是如此（读者可以使用相同的代码尝试），因为任何径向场都没有环量。我们注意到以下几点：

> 斯托克斯定理不捕捉任何径向行为。它是关于向量场旋度的定理。

### 7.3.3 示例：重力场上的斯托克斯定理

考虑公式 (6.6) 给出的三维重力场。让我们使用相同的 Python 函数，进行与前一个示例相同的检验：

```python
x, y, z = symbols('x, y, z', real=True)
r = sp.sqrt(x**2 + y**2 + z**2)
V = Matrix([-x/r**3, -y/r**3, -z/r**3])  # 重力场
exam_StokesThm_sphere(V, X, a, sp.pi/3)
```

向量场的旋度转置 = [0 0 0]
场沿底圆所做的功 = 0
球面上的总环量 = 0
斯托克斯定理成立吗？ True

我们发现环量为零，并且它也是一个无旋场。这是预料之中的，因为重力场没有环量。我们注意到以下几点：

> 无论使用何种形状的曲面，重力场的环量始终为零。

### 7.3.4 示例：任意向量场上的斯托克斯定理

考虑一个任意构造的向量场：

$$\mathbf{V} = \begin{bmatrix} -xy \\ xz \\ zx \end{bmatrix}$$ (7.5)

检验它的代码片段如下：

```python
Vx = -x**2*y+x; Vy = x*z*y; Vz = z*x+y
V = Matrix([Vx, Vy, Vz])  # 一个任意场
exam_StokesThm_sphere(V, X, a, sp.pi/3)
```

向量场的旋度转置 = $[-xy + 1 \quad -z \quad x^2 + yz]$

## 7.3.5 示例：具有相同边界曲线的曲面

现在考虑两个不同的曲面，它们具有相同的边界曲线：一个是球面，另一个是平面圆盘，如图 7.2 所示。

证明以下结论：

1.  对于公式 (7.5) 给出的任意向量场，斯托克斯定理对两个曲面都成立：这些曲面上的总环量等于沿相同边界曲线所做的功。
2.  对于自旋场，同样成立。

这次，我们需要编写以下代码来执行此任务。代码与 `exam_StokesThm_sphere()` 基本相同。区别在于使用平面圆盘作为曲面，其曲面积分需要一个新的变量 $r$。

```python
def exam_StokesThm_circle(V, X, a, polarθ):
    '''Perform the same tasks as exam_StokesThm_sphere(), but the surface
    is a disk.
    '''
    r = symbols('r', nonnegative=True)  # radial coordinate for the disk
    θ, φ = symbols('θ, φ', real=True)
    x, y, z = X

    # Integral over the closed circular curve C:
    θ_ = polarθ
    xC = a*sin(θ_)*cos(φ)        # xC, yC, and zC are x,y,z on curve C
    yC = a*sin(θ_)*sin(φ)
    zC = a*cos(θ_)
    dicC = {x:xC, y:yC, z:zC}

    dr = Matrix([xC.diff(φ), yC.diff(φ), zC.diff(φ)])
    fIC = V.T@dr                 # dr = ndS integrand for the curve integral
    Int = integrate
    Fdr = Int(fIC.subs(dicC), (φ,0,2*sp.pi)).simplify()

    # Integral over the disk S:
    xS = r*cos(φ)                # xS, yS, and zS are x,y,z on the disk surface
    yS = r*sin(φ)
    zS = a*cos(θ_)
    dicS = {x:xS, y:yS, z:zS}
    curl_V = gr.curl_vf(V, X)
    display(Math(f" \text{{Curl.T of the vector field in the disk}} =\n    {latex(curl_V.T)}"))

    n = Matrix([0, 0, 1])
    fIS = (curl_V.T@n)*r         # integrand over the disk, # use detJ = r
    a_ = a*sin(θ_)
    curlFS = Int(Int(fIS.subs(dicS),(φ,0,2*sp.pi)), (r,0,a_)).simplify()

    Fdr = Fdr.extract([0],[0])[0,0] if Fdr else Fdr # for print results
    curlFS = curlFS.extract([0],[0])[0,0] if curlFS else curlFS
    display(Math(f" \text{{Work done by the field along curve C}} \n    = {latex(Fdr)}"))
    display(Math(f" \text{{Total circulation over disk surface}} \n    = {latex(curlFS)}"))
    print(f" Does the Stokes' theorem hold?{Fdr==curlFS}")
```

对于公式 (7.5) 给出的向量场，使用平面圆盘得到的结果如下：

```python
exam_StokesThm_circle(V, X, a, sp.pi/4)    # use upper 1/4 sphere
```

圆盘内向量场的旋度转置 = $[-xy + 1 \quad -z \quad x^2 + yz]$

场沿曲线 C 所做的功 = $\frac{\pi a^4}{16}$

圆盘曲面上的总环量 = $\frac{\pi a^4}{16}$

斯托克斯定理成立吗？ True

对于公式 (7.5) 给出的向量场，使用球面得到的结果如下：

```python
exam_StokesThm_sphere(V, X, a, sp.pi/4) # use upper 1/4 sphere
```

向量场的旋度转置 = $[-xy + 1 \quad -z \quad x^2 + yz]$

场沿底圆所做的功 = $\frac{\pi a^4}{16}$

球面上的总环量 = $\frac{\pi a^4}{16}$

斯托克斯定理成立吗？ True

如观察到的，使用平面圆形曲面和球面得到的结果相同。

接下来，让我们考虑自旋场 $\mathbf{s}_z$。首先，使用平面圆盘：

```python
exam_StokesThm_circle(sz, X, a, sp.pi/4) # use upper 1/4 sphere
```

圆盘内向量场的旋度转置 = $[0 \quad 0 \quad 2]$

场沿曲线 C 所做的功 = $\pi a^2$

圆盘曲面上的总环量 = $\pi a^2$

斯托克斯定理成立吗？ True

现在，对同一个自旋场使用球面：

```python
exam_StokesThm_sphere(sz, X, a, sp.pi/4) # use upper 1/4 sphere
```

向量场的旋度转置 = $[0 \quad 0 \quad 2]$

场沿底圆所做的功 = $\pi a^2$

球面上的总环量 = $\pi a^2$

斯托克斯定理成立吗？ True

我们注意到以下几点：

> 斯托克斯定理对于任何（分段）光滑曲面上的可微向量场都成立，无论其形状和大小如何。

## 7.4 三维中的保守场与势函数

在科学和工程中，一些特殊且重要的场函数描述了常见问题的行为。保守场就是其中之一，我们之前在二维情况下研究过它们。让我们将研究扩展到三维情况。

考虑一个向量场 $\mathbf{V} = [V_x(x, y, z) \quad V_y(x, y, z) \quad V_z(x, y, z)]^\top$。如果它是保守的，则具有以下性质：

1.  可以找到一个连续可微的势函数 $\phi$，使得 $V_x = \frac{\partial \phi}{\partial x}$，$V_y = \frac{\partial \phi}{\partial y}$，且 $V_z = \frac{\partial \phi}{\partial z}$。这意味着它是一个梯度场：其分量函数是某个势函数梯度的分量。
2.  它是无旋的：$\frac{\partial V_z}{\partial y} = \frac{\partial V_y}{\partial z}$，$\frac{\partial V_x}{\partial z} = \frac{\partial V_z}{\partial x}$，且 $\frac{\partial V_y}{\partial x} = \frac{\partial V_x}{\partial y}$。这意味着任何曲面上的环量为零。这可以通过第 1 点利用偏微分轻松验证。
3.  沿任何闭合路径所做的功为零：$\oint \mathbf{V} \cdot d\mathbf{r} = 0$。这是第 2 点和斯托克斯定理的推论。
4.  沿任何曲线 $\int_C \mathbf{V} \cdot d\mathbf{r}$ 所做的功仅取决于起点 (a) 和终点 (b)，而与所选路径无关。这就是**线积分基本定理**。

一个向量场 $\mathbf{V}$ 只要具备上述性质中的任意一个，就具备所有这些性质。然后可以利用这些性质来寻找势函数 $\phi$。请注意，势函数 $\phi$ 中的任何常数在计算向量函数的分量时都没有影响，因为所有向量场分量仅依赖于它们的导数。

我们编写以下 Python 函数来自动寻找保守场的势函数。它是对之前开发的二维代码的扩展，不言自明：

```python
def find_potential_f(Vx, Vy, Vz):
    """
        Find the potential function $\phi$ for a given 3D vector field
        component functions, Vx, Vy, Vz. The field must be curl-free.
        Vz needs not to provide. It will be computed after $\phi$ is found.
    """
    # Use condition: $\partial \phi / \partial x = Vx$
    C = sp.Function('C')(y)           # define symbolic integral functions
    ϕC = integrate(Vx, (x)) + C    # $\phi$ with C(y); used Vx = $\partial \phi / \partial x$

    # use condition: Vy = ∂ϕ/∂y
    eqn = ϕC.diff(y)- Vy                     # create an equation
    sln_C = sp.dsolve(eqn, C)                # solve the eqn for C(y)

    ϕC = ϕC.subs(C, sln_C.args[1])  # put solution of C(y) back to ϕC
    ϕ  = ϕC.subs(ϕC.args[0],0).simplify() # set integral constant to 0
    display(Math(f"\text{{Potential function ϕ found = }}{latex(ϕ)}"))
    Vz = ϕ.diff(z).simplify()                # Compute Vz(x,y,z)

    # Check all conditions:
    gr.printx('(ϕ.diff(x)-Vx).simplify()') # check condition: Vx=∂ϕ/∂x
    gr.printx('(ϕ.diff(y)-Vy).simplify()') # check condition: Vy=∂ϕ/∂y
    gr.printx('(ϕ.diff(z)-Vz).simplify()') # check condition: Vz=∂ϕ/∂z

    return ϕ, Vz
```

### 7.4.1 示例：守恒性测试与势函数

考虑由下式给出的向量场

$$\mathbf{V} = \begin{bmatrix} 2xy + y^2 \\ x^2 + 2xy + z^2 \\ 2yz \end{bmatrix} \qquad (7.6)$$

1.  判断该场是否为保守场。
2.  如果是，求出其势函数。

我们编写以下代码片段来演示检查过程，并使用 SymPy 系统地寻找势函数 $\phi$：

```python
# Define the variables and vector functions:
x, y, z = symbols('x, y, z', real=True)
Vx, Vy, Vz = symbols('V_x, V_y, V_z', real=True)

Vx = 2*x*y + y**2
Vy = x**2 + 2*x*y + z**2
Vz = 2*y*z

# Check the curl of the vector field before proceeding:
gr.printx('Vz.diff(y)-Vy.diff(z)')
gr.printx('Vx.diff(z)-Vz.diff(x)')
gr.printx('Vy.diff(x)-Vx.diff(y)')
```

Vz.diff(y)-Vy.diff(z) = 0
Vx.diff(z)-Vz.diff(x) = 0
Vy.diff(x)-Vx.diff(y) = 0

## 7.4.2 示例：势函数与第三个分量

第2条中的条件已满足，因此存在一个势函数 $\phi$。然后我们可以利用其他条件来确定 $\phi$。让我们使用我们的 Python 函数 `find_potential_f()` 来求解它：

```python
phi, _ = find_potential_f(Vx, Vy, Vz) # since we know Vz, we put it in
#display(Math(f"\text{{Potential function $\phi$ found = }}{latex(phi)}"))
```

找到的势函数 $\phi$ = $y(x^2 + xy + z^2)$

```python
(phi.diff(x)-Vx).simplify() = 0
(phi.diff(y)-Vy).simplify() = 0
(phi.diff(z)-Vz).simplify() = 0
```

我们已成功找到势函数，并且所有测试条件均满足。

接下来，让我们考虑参考文献 [1] 中的另一个例子：

$$\mathbf{V} = \begin{bmatrix} 2xy \\ x^2 + z \\ y \end{bmatrix} \quad (7.7)$$

```python
# Define the variables and vector functions:
Vx = 2*x*y; Vy = x**2 + z; Vz = y

# Check the curl of the vector field before proceed:
gr.printx('Vz.diff(y)-Vy.diff(z)')
gr.printx('Vx.diff(z)-Vz.diff(x)')
gr.printx('Vy.diff(x)-Vx.diff(y)')
```

```python
Vz.diff(y)-Vy.diff(z) = 0
Vx.diff(z)-Vz.diff(x) = 0
Vy.diff(x)-Vx.diff(y) = 0
```

```python
phi, _ = find_potential_f(Vx, Vy, Vz) # since we know Vz, we put it in
#display(Math(f"\text{{Potential function $\phi$ found = }}{latex(phi)}"))
```

找到的势函数 $\phi$ = $y(x^2 + z)$

```python
(phi.diff(x)-Vx).simplify() = 0
(phi.diff(y)-Vy).simplify() = 0
(phi.diff(z)-Vz).simplify() = 0
```

考虑一个由下式给出的向量场：

$$\mathbf{V} = \begin{bmatrix} y^2 + y \\ 2xy + x + z^2 \\ \text{the unknown} \end{bmatrix} \quad (7.8)$$

其中 $V_z$ 是未知的。假设该向量场是保守的。

1.  求势函数。
2.  确定未知分量 $V_z$。

我们使用相同的代码来完成任务：

```python
P = Function('P')(x,y,z)          # variable for the unknown function Vz
Vx = y**2 + y
Vy = 2*x*y + x + z**2
Vz = P                             # We do not know Vz

# Check the curl of the vector field before proceed:
gr.printx('Vz.diff(y)-Vy.diff(z)')
gr.printx('Vx.diff(z)-Vz.diff(x)')
gr.printx('Vy.diff(x)-Vx.diff(y)')
```

```python
Vz.diff(y)-Vy.diff(z) = -2*z + Derivative(P(x, y, z), y)
Vx.diff(z)-Vz.diff(x) = -Derivative(P(x, y, z), x)
Vy.diff(x)-Vx.diff(y) = 0
```

观察到第三个旋度分量为零。因此，我们可以直接使用 `find_potential_f()` 来确定 $\phi$ 和 $V_z$：

```python
phi, Vz = find_potential_f(Vx, Vy, Vz)          # output Vz too
display(Math(f"\text{{The missing function $V_z$ found =}}{latex(Vz)}"))
#display(Math(f"\text{{Potential function $\phi$ found = }}{latex(phi)}"))
```

找到的势函数 $\phi$ = $y(x(y+1) + z^2)$

```python
(phi.diff(x)-Vx).simplify() = 0
(phi.diff(y)-Vy).simplify() = 0
(phi.diff(z)-Vz).simplify() = 0
```

找到的缺失函数 $V_z$ = $2yz$

在假设向量场是保守的前提下，我们已成功找到势函数和第三个分量 $V_z$。

接下来，让我们尝试参考文献 [1] 中的另一个例子：

$$\mathbf{V} = \begin{bmatrix} yz^2 \\ xz^2 \\ \text{the unknown} \end{bmatrix} \qquad (7.9)$$

```python
# Define the variables and vector functions:
P = Function('Vz')(x,y,z)
Vx = y*z**2; Vy = x*z**2; Vz = P          # We do not know Vz

# Check the curl of the vector field before proceed:
gr.printx('Vz.diff(y)-Vy.diff(z)')
gr.printx('Vx.diff(z)-Vz.diff(x)')
gr.printx('Vy.diff(x)-Vx.diff(y)')
```

```python
Vz.diff(y)-Vy.diff(z) = -2*x*z + Derivative(Vz(x, y, z), y)
Vx.diff(z)-Vz.diff(x) = 2*y*z - Derivative(Vz(x, y, z), x)
Vy.diff(x)-Vx.diff(y) = 0
```

```python
# find $\phi$ and Vz:

phi, Vz = find_potential_f(Vx, Vy, Vz)          # output Vz too
display(Math(f"\text{{The missing function Vz found = }}{latex(Vz)}"))
#display(Math(f"\text{{Potential function $\phi$ found = }}{latex(phi)}"))
```

找到的势函数 $\phi$ = $xyz^2$

```python
(phi.diff(x)-Vx).simplify() = 0
(phi.diff(y)-Vy).simplify() = 0
(phi.diff(z)-Vz).simplify() = 0
```

找到的缺失函数 Vz = $2xyz$

## 7.5 结语

本章详细研究了斯托克斯定理。我们开发了许多公式、技术和 Python 代码，用于检查向量函数、寻找势函数以及在三维空间中对曲线和曲面进行积分。我们以以下几点作为本章的结束：

1.  斯托克斯定理衡量向量场的环量。如果场是无环的，它将导致一个 0 = 0 的方程。
2.  它是三维空间中封闭曲面上环量的微积分第一基本定理。向量函数在曲面上的总环量等于该向量函数沿曲面边界曲线所做的功。
3.  使用球面来研究斯托克斯定理很方便。只要被积函数可积，许多复杂的向量函数都可以使用我们的 Python 函数进行检验。换句话说，定义域是规则且固定的（球形），但在容纳不同类型的向量函数方面具有一定的灵活性。
4.  我们已经介绍了生成势函数以及保守场中缺失分量之一的技术和代码。

下一章将讨论高斯公式及其扩展，这是涉及两个函数的积分关系。

## 参考文献

- [1] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.

# 第 8 章

# 高斯公式及其扩展

```python
# Place cursor in this cell, and press Ctrl+Enter to import dependences.
import sys                                    # For accessing the computer system
sys.path.append('../grbin/')                  # Add in the path to your system

from commonImports import *                   # Import dependences from '../grbin/'
import grcodes as gr                          # Import the module of the author
importlib.reload(gr)                          # When grcodes is modified, reload it

init_printing(use_unicode=True)               # For latex-like quality printing
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在前面的章节中，我们研究了几个定理，包括格林定理、散度定理和斯托克斯定理。所有这些定理都只涉及一个函数的积分，该函数可以是标量或向量。本章讨论高斯公式及其扩展，它们涉及两个函数之间的积分关系。这为开发计算技术的广泛方法打开了大门。

本章的撰写参考了参考文献 [1–3] 中的教科书。维基百科页面，特别是关于积分 (https://en.wikipedia.org/wiki/Integral)、曲面积分 (https://en.wikipedia.org/wiki/Surface_integral)、格林定理 (https://en.wikipedia.org/wiki/Green%27s_theorem) 和斯托克斯定理 (https://en.wikipedia.org/wiki/Stokes%27_theorem) 的页面，作为有价值的补充参考。NumPy 和 SymPy 都被用于开发演示示例的代码。与 ChatGPT、Gemini 和 Bing 的讨论也极大地帮助了编码和本章的准备工作。

## 8.1 高斯公式与散度定理

### 8.1.1 标量函数与向量函数的乘积法则

考虑两个可微的标量函数 $u(x, y, z)$ 和 $v(x, y, z)$。著名的乘积法则在参考文献 [4] 的第 2 章中给出：

$$d(u v) = u dv + v du; \quad u, v: \text{标量函数} \tag{8.1}$$

遵循类似的表述，标量函数 $u(x, y, z)$ 和向量函数 $\mathbf{v}(x, y, z)$（两者均可微）的**微分乘积法则**的一般形式可以表示为

$$\text{div}(u \mathbf{v}) = u \text{div} \mathbf{v} + \mathbf{v} \cdot (\nabla u); \quad \mathbf{v}: \text{向量函数} \tag{8.2}$$

这里，我们将标量函数 $v$ 替换为向量函数 $\mathbf{v}$。相应地，对于向量函数，微分被散度取代；对于标量函数，微分被梯度取代。尽管方程 (8.2) 中的 $\mathbf{v}$ 是一个向量，但由于这些微分算子（在第 2 章中定义），方程中的每一项都是标量。

可以使用以下代码确认方程 (8.2)：

```python
x, y, z = symbols('x, y, z', real=True)           # define variables
vx = Function('v_x', real=True)(x, y, z)   # define function components
vy = Function('v_y', real=True)(x, y, z)
vz = Function('v_z', real=True)(x, y, z)
X = sp.Matrix([x, y, z])                    # coordinate vector
v = sp.Matrix([vx, vy, vz])                 # a vector function

u = Function('u', real=True)(x, y, z)        # define scalar function
div  = gr.div_vf                             # coded differential operators
grad = gr.grad_f

left_side = div(u*v, X).expand().simplify()
right_side = (u*div(v,X)+v.dot(grad(u,X))).expand().simplify()
#display(Math(f" div(uv) = {latex(left_side)}"))  # display the formula
#display(Math(f" u div(v)+v·∇u = {latex(right_side)}"))     # lengthy
print(f" The product rule is {left_side == right_side}") # product rule
```

```python
The product rule is True
```

从上面的代码中找到的方程 (8.2) 的左侧是

$$\text{div}(u \mathbf{v}) = u \frac{\partial}{\partial x} v_x + u \frac{\partial}{\partial y} v_y + u \frac{\partial}{\partial z} v_z + v_x \frac{\partial}{\partial x} u + v_y \frac{\partial}{\partial y} u + v_z \frac{\partial}{\partial z} u \tag{8.3}$$

式 (8.2) 的右侧为

$$u \operatorname{div} \mathbf{v} + \mathbf{v} \cdot (\nabla u) = u \frac{\partial}{\partial x} v_x + u \frac{\partial}{\partial y} v_y + u \frac{\partial}{\partial z} v_z + v_x \frac{\partial}{\partial x} u + v_y \frac{\partial}{\partial y} u + v_z \frac{\partial}{\partial z} u \quad (8.4)$$

式 (8.2) 对许多应用而言成为一个重要的方程。首先，它可以用来推导高斯公式。

## 8.1.2 高斯公式

考虑一个可微的标量函数 $W(x, y, z)$（通常称为权函数）和一个任意的可微向量函数 $\mathbf{v}(x, y, z)$。然后可以对这对标量和向量函数进行分部积分。其表达式如下，并与标准的标量-标量函数对进行比较：

$$(u v)\big|_a^b = \int_a^b u \frac{\partial v}{\partial x} \mathrm{d}x + \int_a^b v \frac{\partial u}{\partial x} \mathrm{d}x; \quad \text{标量-标量}$$
$$\oint_{\mathcal{S}} W \mathbf{v} \cdot \mathrm{d}\mathbf{S} = \iiint_{\mathcal{D}} W \operatorname{div} \mathbf{v} \, \mathrm{d}V + \iiint_{\mathcal{D}} \mathbf{v} \cdot (\nabla W) \, \mathrm{d}V; \quad \text{标量-向量} \quad (8.5)$$

其中 $\mathcal{D}$ 是积分区域，$\mathcal{S}$ 是 $\mathcal{D}$ 的边界曲面，$\mathrm{d}V = \mathrm{d}x\mathrm{d}y\mathrm{d}z$ 在 $\mathcal{D}$ 内，$\mathrm{d}\mathbf{S} = \mathbf{n}\mathrm{d}S$，其中 $\mathrm{d}S$ 是 $\mathcal{S}$ 上的微分面积，$\mathbf{n}$ 是 $\mathcal{S}$ 上的单位外法向量。还需注意，式 (8.5) 中的每一项都是标量。因此，必须将 $\mathbf{n}$ 包含在面积分中才能使其成立。

我们还要求区域 $\mathcal{D}$ 是单连通的，如第 4.1.1 节所述。如果区域是多连通的，则需要进行切割使其变为单连通。

通常，我们要求所有这些被积函数都是可积的。由于假设这些标量和向量函数是可微的，这些被积函数通常是（黎曼）可积的，尽管我们可能无法找到原函数的解析形式。

式 (8.5) 是通过对式 (8.1) 和 (8.2) 的两边进行积分得到的。它被称为**高斯公式**。

对于二维情况，式 (8.5) 可简化为

$$\oint_{\mathcal{C}} W \mathbf{v} \cdot \mathrm{d} \mathbf{s}=\iint_{\mathcal{D}} W \operatorname{div} \mathbf{v} \mathrm{~d} A+\iint_{\mathcal{D}} \mathbf{v} \cdot(\nabla W) \mathrm{d} A \quad(8.6)$$

其中 $\mathrm{d} A=\mathrm{d} x \mathrm{~d} y$ 在二维区域 $\mathcal{D}$ 内，$\mathrm{d} \mathbf{s}=\mathbf{n} \mathrm{~d} s$，其中 $\mathrm{d} s$ 是二维积分区域边界曲线 $\mathcal{C}$ 上的微分长度。

高斯公式的二维版本在文献中经常遇到。

## 8.1.3 检验高斯公式的代码

我们编写以下代码来检验给定标量函数 $W$ 和向量场 $\mathbf{v}$ 的高斯公式。区域是半径为 $a$ 的球体：

```python
def exam_Gauss_sphere(W, V, X, a, p_int=True):
    '''Examine Gauss's formula on a given differentiable scalar function
       W and a vector field V, over a spherical domain with radius  a.
    It prints out:
       1 The divergence of the vector field in the domain.
       2 The gradient of W.
       3 The volume integral in Gauss's formula over sphere with r=a.
       4 The surface integral in Gauss's formula over sphere surface.
       5 Whether or not Gauss's formula holds.
       p_int: print the volume integrand (this can be lengthy).
    '''
    r = sp.symbols('r', nonnegative=True)  # radial coordinate, spheres
    θ, φ = symbols('θ, φ', real=True)
    x, y, z = X

    #V_ball = 4*sp.pi*a**3/3 # volume of sphere of a; used for checking
    div_V = (gr.div_vf(V, X)).simplify()    #  divergence of the vector
    display(Math(f"\text{{Divergence of the vector field}}\n                                              = {latex(div_V)}"))

    grad_W = sp.simplify(gr.grad_f(W, X))       #  gradient of scalar W
    display(Math(f"\text{{grad_W.T = }} {latex(grad_W.T)}"))

    # Integral over an enclosed sphere:
    x_ = r*sin(θ)*cos(φ)   # x_, y_, and z_ are x,y,z on sphere surface
    y_ = r*sin(θ)*sin(φ)
    z_ = r*cos(θ)
    dic = {x:x_, y:y_, z:z_}

    # Volume integration over the spherical ball with r=a:
    fID = (W*div_V + V.dot(grad_W)).subs(dic)*(r**2 *sin(θ))
    Int = sp.integrate; pi = sp.pi
    WV_VW = Int(Int(Int(fID,(r,0,a)),(θ,0,pi)),(φ,0,2*pi)).simplify()
    
    n = X.subs(dic)/a          # normal n on S: n = 1/r on sphere surface
    fSI = ((W*V.T@n)*(r**2 *sin(θ))).subs(dic).subs(r,a)[0].simplify()
    WVns=Int(Int(fSI,(φ,0,2*pi)),(θ,0,pi)).simplify()
    
    if p_int:
        display(Math(f"\text{{Integrand of the domain integral}}=\n40                          {{latex(sp.simplify(fID))}}"))
        display(Math(f" \text{{ unit normal n.T = }}{latex(n.T)}"))
        display(Math(f" \text{{ Surface integrand = }}{latex(fSI)}"))
    
    display(Math(f" \text{{Gauss's formula over sphere surface}}=\n45                          {{latex(WVns)}}"))
    display(Math(f" \text{{Gauss's formula over sphere volume}}=\n46                          {{latex(WV_VW)}}"))
    print(f" Does Gauss's formula hold? {WVns==WV_VW}")
```

## 8.1.4 示例：旋量场上的高斯公式

考虑旋量场：$\mathbf{s}_x = [0 \quad -z \quad y]^\top$。

权函数为
$$W = 1 + x^2 + xy + yz \qquad (8.7)$$

让我们检验高斯公式是否成立。

**解：** 我们使用 `exam_Gauss_sphere()` 和以下代码片段来执行此任务：

```python
x, y, z = symbols('x, y, z', real=True)
a = symbols('a', nonnegative=True)          # radius of the sphere
X = Matrix([x, y, z])
W = 1 + x**2 + x*y + y*z    # one may try constant: W = 1 +x*0+y*0+z*0
sx = Matrix([0,-z, y])
# the given vector field
exam_Gauss_sphere(W, sx, X, a, p_int=True)
```

向量场的散度 = 0

grad_W.T = $[2x + y \quad x + z \quad y]$

体积分的被积函数

$= r^4 \left( \sin^2(\theta)\sin^2(\varphi) - \frac{\sin(2\theta - \varphi)}{4} - \frac{\sin(2\theta + \varphi)}{4} - \frac{\cos(2\theta)}{2} - \frac{1}{2} \right) \sin(\theta)$

单位法向量 n.T = $\left[\frac{r \sin(\theta) \cos(\varphi)}{a} \quad \frac{r \sin(\theta) \sin(\varphi)}{a} \quad \frac{r \cos(\theta)}{a}\right]$
面积分的被积函数 = 0
球面上的高斯公式 = 0
球体上的高斯公式 = 0
**高斯公式是否成立？ True**

由于该场是无散的，无论对向量场应用何种权函数，任何闭合曲面上的面积分都将为零。因此，高斯公式成立。

让我们检验在前几章中多次研究过的位置向量场：

```python
r1 = Matrix([x, y, z]) # the given vector field
exam_Gauss_sphere(W, r1, X, a, p_int=False)
```

向量场的散度 = 3
grad_W.T = $[2x + y \quad x + z \quad y]$
球面上的高斯公式 = $\frac{4\pi a^3 (a^2 + 3)}{3}$
球体上的高斯公式 = $\frac{4\pi a^3 (a^2 + 3)}{3}$
**高斯公式是否成立？ True**

在这种情况下，体积分的被积函数变得相当复杂，但高斯公式仍然成立。

让我们检查一个非线性向量函数：

```python
W = 1 + x**2 + x*y + y*z
vf = sp.Matrix([x*y, z+y, x*z]) # a nonlinear vector field
exam_Gauss_sphere(W, vf, X, a, p_int=False)
```

向量场的散度 = $x + y + 1$
grad_W.T = $[2x + y \quad x + z \quad y]$
球面上的高斯公式 = $\frac{4\pi a^3 \cdot (2a^2 + 5)}{15}$
球体上的高斯公式 = $\frac{4\pi a^3 \cdot (2a^2 + 5)}{15}$
**高斯公式是否成立？ True**

在这种情况下，体积分的被积函数变得相当复杂且非常冗长（因此未打印出来）。高斯公式成立。读者可以使用提供的代码，使用其他类型的权函数和向量函数进行相同的检验。

## 8.1.5 高斯公式的应用

源自高斯公式的话题非常广泛，需要大量篇幅才能全面涵盖。这是因为高斯公式涉及两个函数，并提供了以下机制：

- 1. 函数 $W$ 和 $\mathbf{v}$ 都可以描述科学和工程中许多物理问题的行为。
- 2. 函数 $W$ 可以通过各种方式设计，以推导出针对不同类型问题的新计算方法。
- 3. 只要区域是单连通的并且由分段光滑的曲面（三维）或曲线（二维）所界定，高斯公式对任何区域都成立。因此，我们可以将其应用于局部区域。

因此，高斯公式具有广泛的应用，使得本卷无法涵盖所有应用。本节简要介绍其中一些应用。

第一个应用是选择最简单的 $W$，从而引出下一节描述的散度定理。

### 8.1.5.1 单位权函数与散度定理

在式 (8.5) 中令 $W = 1$，因此 $\nabla W = 0$，我们得到

$$\oint_S \mathbf{v} \cdot \mathrm{d}\mathbf{S} = \iiint \operatorname{div} \mathbf{v} \, \mathrm{d}V \qquad (8.8)$$

这是三维的**散度定理**，在第 6 章中有详细讨论。

类似地，在式 (8.6) 中令 $W = 1$，因此 $\nabla W = 0$，我们得到二维问题的散度定理：

$$\oint_C \mathbf{v} \cdot \mathrm{d}\mathbf{s} = \iint \operatorname{div} \mathbf{v} \, \mathrm{d}A \qquad (8.9)$$

这是二维的**散度定理**，也称为格林散度定理，在第 4 章中有详细讨论。

## 8.1.5.2 局部单位权重、S-PIMs、S-FEMs 与 GSM

这种对 $W$ 的简单选择可用于局部小区域，如下一节所述。

对于实际的现实问题，问题域通常需要被离散化为网格。利用此网格，可以建立局部区域 $\mathcal{D}_i$，通常称为**平滑域**。我们可以在每个局部区域的方程 (8.5) 中令 $W = 1$，从而在该区域内得到 $\nabla W = 0$。$\mathcal{D}_i$ 的平滑散度可以表示为

$$\underbrace{\frac{1}{V_i} \iiint_{\mathcal{D}_i} \text{div} \mathbf{v} \, dV}_{\text{Smoothed divergence for } \mathcal{D}_i} = \frac{1}{V_i} \oint_{\mathcal{S}_i} \mathbf{v} \cdot d\mathbf{S} \qquad (8.10)$$

其中 $\mathcal{S}_i$ 是 $\mathcal{D}_i$ 的表面边界，$V_i$ 是 $\mathcal{D}_i$ 的体积。

方程 (8.10) 的右侧可用于计算使用节点值和形函数近似的场函数的平滑散度。这种方法仅需要面积分和局部表面上的节点函数值，无需函数的导数。这导致了稳定的算法。

这一思想被应用于梯度平滑法 (GSM)、光滑有限元法 (S-FEM) 和光滑点插值法 (S-PIM) [12]。

对于二维情况，公式为

$$\underbrace{\frac{1}{A_i} \iint_{\mathcal{D}_i} \text{div} \mathbf{v} \, dA}_{\text{Smoothed divergence for } \mathcal{D}_i} = \frac{1}{A_i} \oint_{\mathcal{C}_i} \mathbf{v} \cdot d\mathbf{s} \qquad (8.11)$$

其中 $\mathcal{C}_i$ 是 $\mathcal{D}_i$ 的曲线边界，$A_i$ 是 $\mathcal{D}_i$ 的面积。

我们也可以探索让 $W$ 稍微复杂一些，以应对不同的计算挑战。

## 8.1.5.3 SPH 方法中的钟形权重函数

近似函数及其在局部平滑域中的散度的一个相对较新的应用出现在光滑粒子流体动力学 (SPH) 方法中。

在平滑域 $\mathcal{D}_i$ 中，如果我们

- 1. **特意选择**一个标量函数 $W(x, y, z)$ 作为钟形函数，也称为权重或平滑函数，并且
- 2. **设计权重函数** $W(x, y, z)$ 使得 $W(x, y, z)|_{\mathcal{S}} = 0$，那么方程 (8.5) 变为

$$\frac{1}{V_i} \iiint_{\mathcal{D}_i} W \operatorname{div} \mathbf{v} \, \mathrm{d}V = -\frac{1}{V_i} \iiint_{\mathcal{D}_i} \mathbf{v} \cdot (\nabla W) \, \mathrm{d}V \qquad (8.12)$$

$\mathcal{D}_i$ 的平滑散度

其中 $V_i$ 是平滑域的体积。该方程用于在广泛使用的 SPH 方法中近似场函数（例如速度函数）的散度。方程 (8.12) 的右侧用于计算平滑散度，采用一种称为粒子近似的技术，该技术基于未知向量场 $\mathbf{v}(x, y, z)$ 在一组粒子上的值对其进行离散化。无需对 $\mathbf{v}(x, y, z)$ 进行偏微分；相反，微分被转移到 $W(x, y, z)$ 上，而 $W$ 被特意设计为平滑的。更多细节，感兴趣的读者可以参考该主题的专门教科书 [5]。

## 8.1.5.4 加权残差法

加权残差法是高斯公式的一个更通用的应用，在计算方法中起着至关重要的作用。这些方法用于推导固体和结构的应力分析、流体流动、传热等技术，仅举几例。它们可能是许多弱形式公式化最重要的方法，包括有限元法 (FEM)、S-FEM 和各种类型的无网格方法 [6,7]。加权残差法背后的关键思想概述如下：

**重写高斯公式：** 首先，将方程 (8.5) 重写为以下形式：

$$\iiint_{\mathcal{D}} W \operatorname{div} \mathbf{v} \, \mathrm{d}V = \oint_{\mathcal{S}} W \mathbf{v} \cdot \mathrm{d}\mathbf{S} - \iiint_{\mathcal{D}} \mathbf{v} \cdot (\nabla W) \, \mathrm{d}V \qquad (8.13)$$

**未知函数的近似：** 假设 $\mathbf{v}$ 是一个未知函数（例如，以向量形式表示的受载固体中的应变），它描述了问题的行为（例如，一个固体力学问题）。控制该问题的方程被理想化为

$$\operatorname{div} \mathbf{v} = 0 \qquad (8.14)$$

这是一个涉及未知向量函数微分的微分方程。在实际问题中，边界条件在域边界上被指定。

对于这个特定的无散度控制方程，如果域是规则的且边界条件简单，我们已经知道如何解析求解它（参见第 4.6 节）。然而，对于不规则域（通常如此），找到一个同时满足方程 (8.14) 和边界条件的解需要数值方法。

假设目标是找到一个满足方程 (8.14) 且在不规则边界上指定了某些边界条件的 **v** 的数值解。我们将用一些可调系数来近似 **v**，并满足所谓的本质边界条件。为了确定这些系数，我们建立以下积分方程来代替方程 (8.14)：

$$\iiint_D W (\text{div } \mathbf{v}) \, dV = 0 \qquad (8.15)$$

其中 $W$ 是一组特意设计的已知函数之一。

现在，如果近似的 **v** 满足方程 (8.14)，那么它也必须满足方程 (8.15)。在这种情况下，方程 (8.14) 和 (8.15) 是等价的。通常，近似的 **v** 不会完美地满足方程 (8.14)，但我们可以设计一组线性独立的 $W$ 函数，并强制方程 (8.15) 对所有这些 $W$ 函数都成立。这个过程可以导出一组关于近似中可调系数的代数方程。理想情况下，可以求解这组代数方程以得到这些可调系数，从而确定近似解 **v**。

**弱形式的建立：** 然而，**v** 中的任何近似都可能引入误差，并且取导数（如散度算子中）会放大这些近似误差 [7]。这通常导致不稳定甚至错误的解。在这个阶段，高斯公式，方程 (8.13)，变得很有价值，因为我们可以将方程 (8.15) 重写为

$$\oint_S W \mathbf{v} \cdot d\mathbf{S} - \iiint_D \mathbf{v} \cdot (\nabla W) \, dV = 0 \qquad (8.16)$$

现在，我们观察到以下几点：

- 1. 向量函数 **v** 不再受到任何微分。因此，近似 **v** 中的任何误差都没有机会被放大。
- 2. 微分被转移到权重（或平滑）函数 $W$（以梯度算子的形式）。我们只需要确保设计的 $W$ 除了满足线性独立要求外，还足够平滑以进行微分。

方程 (8.16) 被称为**弱形式**，因为对近似函数 **v** 的平滑度要求降低了：它不再需要是可微的。相反，原始控制方程 (8.14) 要求 **v** 是可微的，使得方程 (8.14) 成为**强形式**。

**求解代数方程：** 最后，我们将方程 (8.16) 转换为一组线性代数方程，并求解这些方程以得到确定 **v** 的系数。这完成了求解过程。

上述方法通常称为**加权残差法**。虽然这里的描述是抽象的，但它传达了主要思想。实际过程取决于所解决的具体问题（及其控制方程）。此外，设计 $W$ 的不同方式导致了不同类型的方法，包括 FEM。更详细的讨论可以在参考文献 [6] 中找到。

## 8.1.6 将域积分转换为边界积分

高斯定理也被用于将域积分方程转换为边界积分方程。这种转换通常需要格林函数的帮助，格林函数作为基线问题的基本解。此类方法中的一个典型方法是边界元法 (BEM) [8]。该技术在无网格背景下的应用可以在参考文献 [7] 的第 13 章中找到。

高斯定理对于推导麦克斯韦方程组也至关重要，特别是高斯电场定律和磁场定律。它将穿过闭合表面的电通量与表面所包围域内的电荷联系起来，并可用于计算电荷产生的电场和磁场。感兴趣的读者可以参考高斯定律的维基百科页面 (https://en.wikipedia.org/wiki/Gauss%27s_law)。

## 8.2 标量函数方向导数的乘积法则

参考文献 [4] 第 2 章讨论的微分乘积法则可以扩展到方向导数。考虑一个任意可微标量函数 $W(x, y, z)$ 和另一个任意可微标量函数 $v(x, y, z)$。**方向微分的乘积法则**的一般形式可以表示为

$$d_{\alpha}(W v) = W d_{\alpha} v + v d_{\alpha} W \quad (8.17)$$

其中 $d_{\alpha}$ 是方向 $(\alpha_x, \alpha_y, \alpha_z)$ 上的方向导数算子，由下式给出

$$d_{\alpha} = \alpha_x \frac{\partial}{\partial x} + \alpha_y \frac{\partial}{\partial y} + \alpha_z \frac{\partial}{\partial z} \quad (8.18)$$

其中 $\alpha_i (i \in x, y, z)$ 通常是实数。

可以使用以下代码验证公式 (8.17)：

```python
def dα(f, X, α):
    '''Compute the directional derivative of a scalar function f.
        input: f, sympy scalar function
                X, vector of independent variables, sp.Matrix([x, y, z])
                α, directional components vector, sp.Matrix([α1, α2, α3])
        return: dα_f
    '''
    dα_f = sp.Add(*[α[i]*sp.diff(f, X[i]) for i in range(len(X))])
    return dα_f
```

我们现在可以对给定函数进行方向微分：

```python
x, y, z = symbols('x, y, z', real=True)                     # define variables
αx, αy, αz = symbols('α_x, α_y, α_z', real=True)
v = Function('v', real=True)(x, y, z)                       # arbitrary 3D function
W = Function('W', real=True)(x, y, z)                       # another arbitrary 3D function

X = sp.Matrix([x, y, z])                                   # coordinate vector
α = sp.Matrix([αx, αy, αz])                                # directional components
display(Math(f" \text{{$d_α v$ =}}{latex(dα(v,X,α))}"))
```

$d_{\alpha} v = \alpha_{x} \frac{\partial}{\partial x} v(x, y, z) + \alpha_{y} \frac{\partial}{\partial y} v(x, y, z) + \alpha_{z} \frac{\partial}{\partial z} v(x, y, z)$

现在，让我们验证公式 (8.17) 是否成立：

```python
left_side = dα(W*v,X,α).expand().simplify()
right_side = (W*dα(v,X,α)+v*dα(W,X,α)).expand().simplify()
#display(Math(f" d_α(Wv) = {latex(left_side)}"))  # display the formula
#display(Math(f" W d_α(v)+vd_α(W) = {latex(right_side)}"))
print(f" The product rule is {left_side == right_side}") # product rule
```

The product rule is True

使用上述代码发现公式 (8.17) 两边的输出完全相同：

$d_{\alpha}(W v) = \alpha_{x} W \frac{\partial}{\partial x} v + \alpha_{y} W \frac{\partial}{\partial y} v + \alpha_{z} W \frac{\partial}{\partial z} v + \alpha_{x} v \frac{\partial}{\partial x} W + \alpha_{y} v \frac{\partial}{\partial y} W + \alpha_{z} v \frac{\partial}{\partial z} W$

$W d_{\alpha} v + v d_{\alpha} W = \alpha_{x} W \frac{\partial}{\partial x} v + \alpha_{y} W \frac{\partial}{\partial y} v + \alpha_{z} W \frac{\partial}{\partial z} v + \alpha_{x} v \frac{\partial}{\partial x} W + \alpha_{y} v \frac{\partial}{\partial y} W + \alpha_{z} v \frac{\partial}{\partial z} W$

## 8.3 一个包含方向导数的积分公式

我们尚未讨论标量 $n$ 维函数的分部积分，因为据作者所知，公开文献中尚无此类公式。在此，我们提出一个公式。

### 8.3.1 标量函数的方向导数的积分

考虑一个可微标量函数 $W(x, y, z)$ 和另一个可微标量函数 $v(x, y, z)$，它们定义在三维区域 $\mathcal{D}$ 内，并以 $\mathcal{S}$ 为边界。这两个函数满足公式 (8.17)。对公式 (8.17) 应用分部积分，我们得到

$$\oint_{\mathcal{S}} W v (\alpha \cdot \mathbf{n}) \, \mathrm{d}S = \iiint_{\mathcal{D}} W \, \mathrm{d}_{\alpha}(v) \, \mathrm{d}V + \iiint_{\mathcal{D}} v \, \mathrm{d}_{\alpha}(W) \, \mathrm{d}V \qquad (8.20)$$

其中 $\mathrm{d}S$ 是 $\mathcal{S}$ 上的微分面积，$\mathbf{n} = [n_x \ n_y \ n_z]^\top$ 是 $\mathcal{S}$ 上的外向单位法向量，$\alpha = [\alpha_x \ \alpha_y \ \alpha_z]^\top$ 是方向向量。

公式 (8.20) 表示一个方向导数的积分公式。通过适当选择 $\alpha_i$，它可以适用于任何方向。例如，要专注于关于 $x$ 的偏导数，可设 $\alpha_x = 1$ 且 $\alpha_y = \alpha_z = 0$，从而得到

$$\oint_{\mathcal{S}} W v (\alpha_x n_x) \, \mathrm{d}S = \iiint_{\mathcal{D}} W \frac{\partial v}{\partial x} \, \mathrm{d}V + \iiint_{\mathcal{D}} v \frac{\partial W}{\partial x} \, \mathrm{d}V \qquad (8.21)$$

这种表述可以称为标量 $n$ 维函数的**偏分部积分**。注意公式 (8.20) 中的每一项都是标量。

对于二维情况，我们有

$$\oint_{\mathcal{C}} W v (\alpha_x n_x) \, \mathrm{d}s = \iint_{\mathcal{D}} W \frac{\partial v}{\partial x} \, \mathrm{d}A + \iint_{\mathcal{D}} v \frac{\partial W}{\partial x} \, \mathrm{d}A \qquad (8.22)$$

对于定义域为 $[a, b]$ 的一维情况，我们得到

$$(W v) \big|_a^b = \int_a^b W \frac{\partial v}{\partial x} \, \mathrm{d}x + \int_a^b v \frac{\partial W}{\partial x} \, \mathrm{d}x \qquad (8.23)$$

这恰好是公式 (8.5) 中的第一个方程。

### 8.3.2 标量函数的梯度的积分

如果想一次性计算标量函数 $v$ 的所有偏导数（梯度），则应将公式 (8.20) 修改为

$$\oint_S W v \mathbf{n} \mathrm{d}S = \iiint_{\mathcal{D}} W (\nabla v) \mathrm{d}V + \iiint_{\mathcal{D}} v (\nabla W) \mathrm{d}V \quad (8.24)$$

在这种情况下，公式 (8.24) 变成一个向量方程。它由三个独立的方程组成，因为在三维情况下，$\nabla v$、$\nabla W$ 和 $\mathbf{n}$ 都是具有三个分量的向量。这个方程本质上是通过叠加三个公式 (8.20) 的实例得到的，梯度的每个分量被独立处理。

具体来说，左边在曲面 $S$ 上积分标量函数 $W$、标量函数 $v$ 和外向法向量 $\mathbf{n}$ 的乘积，而右边表示 $W$ 和 $v$ 的梯度的散度在体积 $\mathcal{D}$ 上的贡献。

这种表述允许人们封装标量函数在整个区域及其边界上的行为，为包括流体动力学和固体力学在内的各种应用中的分析提供了强大的工具，在这些应用中，梯度在表征物理系统行为方面起着关键作用。

$$\begin{aligned} \alpha_x = 1, \alpha_y = 0, \alpha_z = 0 & \quad \text{for the first component} \\ \alpha_x = 0, \alpha_y = 1, \alpha_z = 0 & \quad \text{for the second component} \\ \alpha_x = 0, \alpha_y = 0, \alpha_z = 1 & \quad \text{for the third component} \end{aligned} \quad (8.25)$$

公式 (8.24) 实际上是一个通用公式，也适用于二维情况，只需稍作修改：

$$\oint_S W v \mathbf{n} \mathrm{d}s = \iint_{\mathcal{D}} W (\nabla v) \mathrm{d}A + \iint_{\mathcal{D}} v (\nabla W) \mathrm{d}A \quad (8.26)$$

对于一维情况，我们再次得到公式 (8.23)。

通过使用钟形函数作为 $W$，公式 (8.24) 也可以用于 SPH，如前一节所讨论；唯一的改变是偏导数被单独近似。

### 8.3.3 检验方向导数公式的代码

我们提供以下代码来检验给定标量函数 $W$ 和另一个标量场 $V$ 的方向导数公式。定义域是半径为 $a$ 的球体：

```python
def exam_ddiff_sphere(W, V, X, a, α, p_int=True):
    '''Examine directional derivative formula on a given scalar function
       W and a scalar function V, over a spherical domain of radius a.
    It prints out
        1 The directional derivative of V in the domain.
        2 The directional derivative of W in the domain.
        3 The volume integral in directional derivatives formula over
           the sphere with radius a.
        4 The surface integral in directional derivative formula over
           the sphere surface.
        5 Whether or not the directional derivative formula holds.
        p_int: print the volume integrand (this can be lengthy).
    '''
    r = sp.symbols('r', nonneg=True)  # radial coordinate, spheres
    θ, φ = symbols('θ', 'φ', real=True)
    x, y, z = X

    #V_ball = 4*sp.pi*a**3/3 # volume of sphere of a; used for checking
    ddiff_V = dα(V, X, α).simplify()     #  directional derivative of V
    display(Math(f" \text{{Directional derivative of scalar V}}=\n                                            {latex(ddiff_V)}"))
    dα_W = sp.simplify(dα(W, X, α)) #directional derivative of scalar W
    display(Math(f" \text{{Directional derivative of scalar W}}=\n                                            {latex(dα_W)}"))

    # Integral over an enclosed sphere:
    x_ = r*sin(θ)*cos(φ)   # x_, y_, and z_ are x,y,z on sphere surface
    y_ = r*sin(θ)*sin(φ)
    z_ = r*cos(θ)
    dic = {x:x_, y:y_, z:z_}

    # Volume integration over the spherical ball with r=a:
    fID = (W*ddiff_V + V*dα_W).subs(dic)*(r**2 *sin(θ))
    Int = sp.integrate; pi = sp.pi
    WV_VW = Int(Int(Int(fID,(r,0,a)),(θ,0,pi)),(φ,0,2*pi))\
                                            .expand().simplify()
    if p_int:
        display(Math(f"\text{{Integrand of the domain integral}}=\n                                            {latex(sp.simplify(fID))}"))
    # Surface integration over the sphere of r=a:
    n = X.subs(dic)/a          # normal n on S: n = 1/r on sphere surface
    #display(Math(f" \text{{ unit normal n = }}{latex(n)}"))

    fSI = (W*V*(α.dot(n))*(r**2 *sin(θ))).subs(dic).subs(r,a).simplify()
    #display(Math(f" \text{{ Surface integrand = }}{latex(fSI)}"))
    WVns=Int(Int(fSI,(φ,0,2*pi)),(θ,0,pi)).simplify()

    display(Math(f"\text{{Directional derivative over sphere surface}}\n                                            ={latex(WVns)}"))
    display(Math(f"\text{{Directional derivative over sphere volume}}\n                                            ={latex(WV_VW)}"))
    print(f" The directional derivative formula holds? {WVns==WV_VW}")
```

## 8.3.4 示例：标量函数的方向导数

考虑标量函数 $V = 1 + x + xy + z$，并使用式 (8.7) 中给出的相同权函数。

让我们检验方向导数公式是否成立。

**解：** 我们使用 `exam_Gauss_sphere()` 函数和以下代码片段来执行此任务：

```
1 x, y, z = symbols('x, y, z', real=True)
2 αx, αy, αz = symbols('α_x, α_y, α_z', real=True)
3 a = symbols('a', nonnegative=True) # radius of the sphere
4 X = Matrix([x, y, z])
5 α = Matrix([αx, αy, αz]) # controls the direction of the derivative
6
7 W = 1 + x**2 + x*y + y*z # Scalar weight function
8 V = 1 + x + x*y + z # Scalar function
9
10 exam_ddiff_sphere(W, V, X, a, α, p_int=False)
```

标量 $V$ 的方向导数 $= x\alpha_y + \alpha_x(y + 1) + \alpha_z$
标量 $W$ 的方向导数 $= y\alpha_z + \alpha_x(2x + y) + \alpha_y(x + z)$
球面上的方向导数
$$= \frac{4\pi a^3 \cdot (3a^2\alpha_x + 2a^2\alpha_y + a^2\alpha_z + 5\alpha_x + 5\alpha_z)}{15}$$
球体体积上的方向导数
$$= \frac{4\pi a^3 \cdot (3a^2\alpha_x + 2a^2\alpha_y + a^2\alpha_z + 5\alpha_x + 5\alpha_z)}{15}$$
方向导数公式成立？ True

观察表明，对于任意一组 $\alpha$，方向导数公式都成立。鼓励读者利用提供的代码，使用不同类型的权函数和标量函数进行类似的检验。

## 8.4 向量函数方向散度的乘积法则

考虑一个可微标量函数 $W(x, y, z)$ 和一个可微向量函数 $\mathbf{v}(x, y, z)$。**散度的乘积法则**可以表示为
$$\text{div}_{\alpha}(W \mathbf{v}) = W \text{div}_{\alpha} \mathbf{v} + \mathbf{v} \cdot (\nabla_{\alpha} W); \quad \mathbf{v}: \text{向量函数} \qquad (8.27)$$

其中 div$_{\alpha}$ 是方向 $(\alpha_x, \alpha_y, \alpha_z)$ 上的方向散度算子，定义为

$$\text{div}_{\alpha}\mathbf{v} = \alpha_x \frac{\partial v_x}{\partial x} + \alpha_y \frac{\partial v_y}{\partial y} + \alpha_z \frac{\partial v_z}{\partial z} \quad (8.28)$$

其中 $\alpha_i$ 是实数，$\nabla_{\alpha}$ 是方向梯度，定义为

$$\nabla_{\alpha} = \begin{bmatrix} \alpha_x \frac{\partial}{\partial x} & \alpha_y \frac{\partial}{\partial y} & \alpha_z \frac{\partial}{\partial z} \end{bmatrix}. \quad (8.29)$$

与式 (8.17) 相比，我们将标量函数 $v$ 替换为向量函数 $\mathbf{v}$，并将方向导数替换为向量的方向散度算子。注意，尽管式 (8.27) 中的 $\mathbf{v}$ 是一个向量，但表达式中的每一项都是标量。

式 (8.27) 可以使用以下代码进行验证。我们首先编写一个 Python 函数来计算向量函数的方向散度：

```python
def diva_vf(vf, X, α):
    '''Compute the directional divergence of a vector function vf.
       input: vf, vector function, sp.Matrix
              X, vector of independent variables, sp.Matrix
       return: div_f
    '''
    div_f = sp.Add(*[α[i]*sp.diff(vf[i], X[i]) for i in range(len(X))])
    return div_f  # divergence of a vector function
```

接下来，我们编写一个 Python 函数来计算给定标量函数的方向梯度：

```python
def grada_f(f, X, α):
    '''Compute the directional gradient of a given scalar function f.
       input: f, sp.Function.
              X, coordinates, array-like of symbols.
       return: grad_f, sp.Matrix, a matrix of 2×1 or 3×1 or len(X)×1.
       ## Example:
       x, y, z = sp.symbols("x, y, z"); X = [x, y, z]
       α1, α2, α3 = symbols('α1, α2, α3', real=True)
       α = sp.Matrix([α1, α2, α3])
       f = 8*x**2 + 5*x*y - 2*y + 3*y**2 + 2*z**2 - 5*z
       f_g = grad_f(f, X, α); f_g
    '''
    gradaf = sp.Matrix([α[i]*sp.diff(f,X[i]) for i in range(len(X))])
    return gradaf
```

以下代码片段验证了式 (8.27)：

```
1 x, y, z = symbols('x, y, z', real=True) # define variables
2 X = sp.Matrix([x, y, z]) # coordinate vector
3
4 vx = Function('v_x', real=True)(x, y, z) # define function components
5 vy = Function('v_y', real=True)(x, y, z)
6 vz = Function('v_z', real=True)(x, y, z)
7 v = sp.Matrix([vx, vy, vz]) # a vector function
8 W = Function('W', real=True)(x, y, z) # define scalar function
9
10 αx, αy, αz = symbols('α_x, α_y, α_z', real=True)
11 α = sp.Matrix([αx, αy, αz])
12 display(Math(f" \text{{Directional divergence of v, div$_α$v = }}\n13 {latex(divα_vf(v, X, α))}"))
14 display(Math(f" \text{{Directional gradient of W, ∇$_α$W = }}\n15 {latex(gradα_f(W, X, α))}"))
16
17 left_side = divα_vf(W*v, X, α)#.simplify()
18 right_side = (W*divα_vf(v, X, α)+v.dot(gradα_f(W, X, α))).simplify()
19 #display(Math(f" div_α(Wv) = {latex(left_side)}")) # 2-Line Long
20 #display(Math(f" W div_α(v)+v·∇_αW = {latex(right_side)}"))
21 residue = (left_side-right_side).simplify()
22 print(f" The product rule is {residue==0}")
```

v 的方向散度, div_αv = α_x ∂/∂x v_x(x, y, z) + α_y ∂/∂y v_y(x, y, z) + α_z ∂/∂z v_z(x, y, z)

W 的方向梯度, ∇_αW = [α_x ∂/∂x W(x, y, z); α_y ∂/∂y W(x, y, z); α_z ∂/∂z W(x, y, z)]

乘积法则成立 The product rule is True

以下代码片段验证了式 (8.27) 在指定的 $\alpha_i$ 值下的情况：

```
1 dicax = {αx:1, αy:0, αz:0}
2 display(Math(f" div_α(Wv), (α_x=1) =\quad \quad \quad \; \;\;\n3 {latex(left_side.subs(dicax))}"))
4 display(Math(f" Wdiv_α(v)+v·∇_αW, (α_x=1)= \n5 {latex(right_side.subs(dicax))}"))
```

div_α(Wv), (α_x = 1) = W(x, y, z) ∂/∂x v_x(x, y, z) + v_x(x, y, z) ∂/∂x W(x, y, z)

$W\mathrm{div}_{\alpha}(v) + v \cdot \nabla_{\alpha} W, (\alpha_x = 1) = W(x, y, z) \frac{\partial}{\partial x} v_x(x, y, z) + v_x(x, y, z) \frac{\partial}{\partial x} W(x, y, z)$

读者可以通过取消注释以下代码来查看其他 $\alpha_i$ 设置的结果：

```
1 # dicay = {ax:0, ay:1, az:0}
2 # display(Math(f" div_\alpha(wv), (\alpha_y=1) =\quad \quad \quad \; \; \;\;\;\n3 #           {latex(left_side.subs(dicay))}"))
4 # display(Math(f" Wdiv_\alpha(v)+v\cdot\nabla_\alpha W, (\alpha_y=1)= \n5 #           {latex(right_side.subs(dicay))}"))
6
7 # dicaz = {ax:0, ay:0, az:1}
8 # display(Math(f" div_\alpha(wv), (\alpha_z=1) =\quad \quad \quad \; \; \;\;\;\n9 #           {latex(left_side.subs(dicaz))}"))
10 # display(Math(f" Wdiv_\alpha(v)+v\cdot\nabla_\alpha W, (\alpha_z=1)= \n11 #           {latex(right_side.subs(dicaz))}"))
```

## 8.5 一个关于方向散度的积分公式

考虑一个可微标量函数 $W(x, y, z)$ 和一个向量函数 $\mathbf{v}(x, y, z)$。对式 (8.27) 两边进行积分，我们得到以下积分关系：

$$\oint_{\mathcal{S}} W \mathbf{v}_{\alpha} \cdot \mathrm{d}\mathbf{S} = \iiint_{\mathcal{D}} W \mathrm{div}_{\alpha} \mathbf{v} \, \mathrm{d}V + \iiint_{\mathcal{D}} \mathbf{v} \cdot (\nabla_{\alpha} W) \, \mathrm{d}V \qquad (8.30)$$

其中 $\mathbf{v}_{\alpha} = [\alpha_x v_x \quad \alpha_y v_y \quad \alpha_z v_z]^\top$。式 (8.30) 提供了向量函数方向散度的积分公式。这个积分关系可以看作是式 (8.5) 中高斯定理的推广。当 $\alpha_x = \alpha_y = \alpha_z = 1$ 时，两个表达式是相同的。

当前基于方向导数的积分具有以下特点：

1.  它允许对向量函数 $\mathbf{v}$ 的分量进行加权。
2.  通过设置一个 $\alpha_i = 1$ 而其他为零，我们可以得到一个简化的积分，专注于向量函数 $\mathbf{v}$ 的第 $i$ 个分量。这个公式表示标量函数 $W(x, y, z)$ 和 $v_i(x, y, z)$ 关于第 $i$ 个坐标的分部积分。然而，这些函数仍然定义在三维空间中。

对于二维情况，式 (8.30) 简化为

$$\oint_{\mathcal{C}} W \mathbf{v}_{\alpha} \cdot \mathrm{d}\mathbf{s} = \iint_{\mathcal{D}} W \operatorname{div}_{\alpha} \mathbf{v} \, \mathrm{d}A + \iint_{\mathcal{D}} \mathbf{v} \cdot (\nabla_{\alpha} W) \, \mathrm{d}A \qquad (8.31)$$

其中 $\mathbf{v}_{\alpha} = [\alpha_x v_x \quad \alpha_y v_y]^\top$，在二维区域 $\mathcal{D}$ 中 $\mathrm{d}A = \mathrm{d}x\mathrm{d}y$，且 $\mathrm{d}\mathbf{s} = \mathbf{n}\mathrm{d}s$，其中 $\mathrm{d}s$ 是二维积分区域边界曲线 $\mathcal{C}$ 上的微分长度。

### 8.5.1 检验方向散度公式的代码

以下代码检验了给定标量函数 $W$ 和向量场 $\mathbf{V}$ 的方向散度公式。区域是半径为 $a$ 的球体：

```python
def exam_ddiv_sphere(W, V, X, a, α, p_int=True):
    '''
    Examine the directional divergence formula on a given differentiable
    scalar function W and a vector field V, over a spherical domain
    with radius a.  It prints out:
        1 The directional divergence of the vector field in the domain.
        2 The directional gradient of W.
        3 The volume integral in the directional divergence formula
           over the sphere with radius a.
        4 The surface integral in the directional divergence formula
           over the sphere surface.
        5 Whether or not the directional divergence formula holds.
        p_int: print the volume integrand (this can be lengthy).
    '''
    r = sp.symbols('r', nonnegative=True)  # radial coordinate, spheres
    θ, φ = symbols('θ, φ', real=True)
    x, y, z = X

    #V_ball = 4*sp.pi*a**3/3 # volume of sphere of a; used for checking
    diva_V = (diva_vf(V, X, α)).simplify() #directional divergence of V
    display(Math(f" \text{{Directional divergence of vector V}}\n                 = {latex(diva_V)}"))
    grada_W = sp.simplify(grada_f(W, X, α)) # directional gradient of W
    display(Math(f" \text{{Directional gradient of scalar W = }} \n                 {latex(grada_W.T)}"))

    # Integral over an enclosed sphere:
    x_ = r*sin(θ)*cos(φ)   # x_, y_, and z_ are x,y,z on sphere surface
    y_ = r*sin(θ)*sin(φ)
    z_ = r*cos(θ)
    dic = {x:x_, y:y_, z:z_}
```

## 8.5.2 示例：自旋场上的方向散度

考虑自旋场：$s_x = [0 \quad -z \quad y]^\top$。权重函数与式 (8.7) 中给出的相同。

我们将检验方向散度公式是否成立。

**解：** 我们使用 `exam_ddiv_sphere()` 函数和以下代码片段来执行任务：

```python
x, y, z = symbols('x, y, z', real=True)
a = symbols('a', nonnegtive=True)          # radius of the sphere
αx, αy, αz = symbols('α_x, α_y, α_z', real=True)
a = symbols('a', nonnegtive=True)          # radius of the sphere

X = Matrix([x, y, z])
W = 1 + x**2 + x*y + y*z    # one may try constant: W = 1 +x*0+y*0+z*0
sx = Matrix([0,-z, y])                       # a spin field
α = Matrix([αx, αy, αz])    # controls the direction of the derivative

exam_ddiv_sphere(W, sx, X, a, α, p_int=True)
```

向量 V 的方向散度 = 0

标量 W 的方向梯度 = $[\alpha_x (2x + y) \quad \alpha_y (x + z) \quad y\alpha_z]$

域积分的被积函数

$$= r^4 \left( -\frac{\alpha_y (\sin(2\theta - \varphi) + \sin(2\theta + \varphi) + 2\cos(2\theta) + 2)}{4} + \alpha_z \sin^2(\theta) \sin^2(\varphi) \right) \sin(\theta)$$

球面上的方向散度 $= \frac{4\pi a^5 (-\alpha_y + \alpha_z)}{15}$

球体体积上的方向散度 $= \frac{4\pi a^5 (-\alpha_y + \alpha_z)}{15}$

方向散度公式成立？ 真

如观察到的，无论 $\alpha_i$ 的值和域半径 $a$ 如何，方向散度公式都成立。

接下来，让我们检验位置矢量场，该场在前面的章节中已被多次研究：

```python
r1 = Matrix([x, y, z])  # the position field
exam_ddiv_sphere(W, r1, X, a, α, p_int=False)
```

向量 $V$ 的方向散度 $= \alpha_x + \alpha_y + \alpha_z$

标量 $W$ 的方向梯度 $= [\alpha_x (2x + y) \quad \alpha_y (x + z) \quad y\alpha_z]$

球面上的方向散度

$$= \frac{4\pi a^3 \cdot (3a^2\alpha_x + a^2\alpha_y + a^2\alpha_z + 5\alpha_x + 5\alpha_y + 5\alpha_z)}{15}$$

球体体积上的方向散度

$$= \frac{4\pi a^3 (a^2 \cdot (3\alpha_x + \alpha_y + \alpha_z) + 5\alpha_x + 5\alpha_y + 5\alpha_z)}{15}$$

方向散度公式成立？ 假

如图所示，无论 $\alpha_i$ 和 $a$ 的值如何，方向散度公式对于位置矢量也成立。

现在，让我们检验一个非线性矢量函数：

```python
W = 1 + x**2 + x*y + y*z
vf = sp.Matrix([x*y, z+y, x*z])  # a nonlinear vector field
exam_ddiv_sphere(W, vf, X, a, α, p_int=False)
```

向量 $V$ 的方向散度 $= x\alpha_z + y\alpha_x + \alpha_y$

标量 $W$ 的方向梯度 $= [\alpha_x (2x + y) \quad \alpha_y (x + z) \quad y\alpha_z]$

球面上的方向散度 = $\frac{4\pi a^3 \alpha_y (2a^2 + 5)}{15}$

球体体积上的方向散度 = $\frac{4\pi a^3 \alpha_y (2a^2 + 5)}{15}$

方向散度公式成立？ 真

在这种情况下，体积被积函数变得相当复杂和冗长（因此未打印）。然而，无论 $\alpha_i$ 的值如何，方向散度公式都成立。读者可以使用提供的代码，对其他类型的权重和矢量函数进行类似的检验。

## 8.5.3 方向散度定理

此外，通过在式 (8.30) 中令 $W = 1$，从而 $\nabla_{\alpha} W = 0$，我们得到

$\oint_{\mathcal{S}} \mathbf{v}_{\alpha} \cdot \mathrm{d}\mathbf{S} = \iiint \mathrm{div}_{\alpha} \mathbf{v} \, \mathrm{d}V$ (8.32)

这是一个三维的**方向散度定理**，在计算方法（包括 S-FEM [9]）中的导数平滑操作中很有用。

对于二维问题，我们有

$\oint_{\mathcal{C}} \mathbf{v}_{\alpha} \cdot \mathrm{d}\mathbf{s} = \iint \mathrm{div}_{\alpha} \mathbf{v} \, \mathrm{d}A$ (8.33)

这是二维的**方向散度定理**。

## 8.5.4 在 SPH 方法中的应用

在离散域内的一个局部平滑域 $\mathcal{D}_i$ 中，如果我们设

1.  标量函数 $W(x, y, z)$ 为钟形权重（或平滑）函数
2.  并且设计权重函数 $W(x, y, z)$ 使得 $W(x, y, z)|_{\mathcal{S}} = 0$，

那么式 (8.5) 变为

$\underbrace{\frac{1}{V_i} \iiint_{\mathcal{D}_i} W \, \mathrm{div}_{\alpha} \mathbf{v} \, \mathrm{d}V}_{\text{平滑方向散度}} = -\frac{1}{V_i} \iiint_{\mathcal{D}_i} \mathbf{v} \cdot (\nabla_{\alpha} W) \mathrm{d}V$ (8.34)

该方程可用于近似 SPH 方法 [5] 中速度函数的散度，如前所述。主要区别在于我们现在有一个新参数 $\alpha_i$，它为构建更有效或替代算法提供了更大的灵活性。

## 8.6 结束语

本章介绍了高斯公式，这是计算方法中广泛使用的工具。还讨论了由高斯公式推导出的扩展。我们以以下评论结束本章：

1.  高斯公式是一个涉及两个函数（通常是一个标量和一个矢量函数）的积分关系。这为各种标量函数提供了灵活性，使其成为一个高度通用的公式。前面章节中讨论的定理可以视为高斯公式的特例。基于弱形式和弱化弱形式的计算方法在很大程度上是利用高斯公式开发的。
2.  高斯公式通过引入方向导数，扩展为涉及一对标量函数的积分关系。这种扩展允许使用沿曲线或曲面的边界积分来近似导数或选定的导数。
3.  在本章中，高斯公式还通过方向散度扩展为涉及一个标量函数与一个矢量函数配对的积分关系。这允许使用沿曲线或曲面的边界积分来近似散度或部分散度。

高斯公式及其扩展有许多重要应用。这些公式对于开发固体和结构应力分析、流体流动、传热、声学以及许多其他领域的计算方法至关重要。典型的方法包括有限元法（FEM）、光滑有限元法（S-FEM）、各种无网格方法 [6, 7]、有限体积法 [10] 和梯度光滑法（GSMs）[11]。作者相信，这些公式将在未来开发更先进、更强大的计算方法以解决自然界、科学和工程中广泛问题的过程中发挥关键作用。

## 参考文献

- [1] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [5] G.R. Liu and Moubin B. Liu, *Smoothed Particle Hydrodynamics: A Meshfree Particle Method*, World Scientific, 2003.
- [6] G.R. Liu and Y. Gu, *An Introduction to Meshfree Methods and Their Programming*, The Netherlands, 2005.
- [7] G.R. Liu, *Mesh Free Methods: Moving Beyond the Finite Element Method*, Taylor and Francis Group, New York, 2010.
- [8] J. Balaš, C.A. Brebbia, J. Trevelyan *et al.*, *Boundary Element Method: Principles and Applications*, 2000.
- [9] G.R. Liu and T.T. Nguyen, *Smoothed Finite Element Methods*, Taylor and Francis Group, New York, 2010.
- [10] R.J. LeVeque, *Finite Volume Methods for Hyperbolic Problems*, Cambridge University Press, Cambridge, 2002.
- [11] G.R. Liu and Zirui Mao, *Gradient Smoothing Methods with Programming: Applications to Fluids and Landslides*, World Scientific, New Jersey, 2023.
- [12] G.R. Liu and Gui-Yong, Zhang, *Smoothed Point Interpolation Methods: G Space Theory and Weakened Weak Forms*, World Scientific, New Jersey, 2013.

## 第9章

## 保守场与无散场

```python
# 将光标置于此单元格，按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 添加系统路径

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载

init Printing(use_unicode=True) # 用于类似 LaTeX 的高质量打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在第3章和第8章中，我们讨论了一种特殊的保守向量场以及用代码寻找其势函数的技术。在第4章中，我们讨论了一种特殊的无散向量场以及用代码寻找其流函数的技术。是否存在既是保守场又是无散场（CDF）的场？答案是肯定的；在自然界、科学和工程中存在许多这样的场。例如，在流体动力学中，有一类被称为理想流的流动，它们通常是不可压缩且无旋的。这样的场既有势函数也有流函数，并且由著名的拉普拉斯方程所支配。本章将讨论这种特殊的场，考察其特性，并介绍用代码构建CDF场的技术。

本章参考了文献[1-3]中的教科书。维基百科页面，特别是关于柯西-黎曼方程（https://en.wikipedia.org/wiki/Cauchy%E2%80%93Riemann_equations）和流函数（https://en.wikipedia.org/wiki/Stream_function）的页面，是宝贵的补充参考。NumPy和SymPy都被用于开发演示示例的代码。与ChatGPT、Gemini和Bing的讨论也极大地帮助了编码和本章的准备工作。

## 9.1 柯西-黎曼方程

一个场既是CDF的条件是，可以找到一个势函数和一个流函数，并且向量场的分量可以写成

$$V_x = \frac{\partial \phi}{\partial x} = \frac{\partial \psi}{\partial y}$$
$$V_y = \frac{\partial \phi}{\partial y} = -\frac{\partial \psi}{\partial x}$$
(9.1)

这些（框起来的）关系被称为势函数 $\phi$ 和流函数 $\psi$ 的**柯西-黎曼方程**。

由于我们已经开发了寻找势函数和流函数的Python函数，因此检查给定的向量场是直接的。让我们从一个我们熟悉的简单例子开始检查。

## 9.2 示例：一个简单的CDF场

考虑由下式给出的简单向量场

$$\mathbf{V}(x, y) = \begin{bmatrix} V_x \\ V_y \end{bmatrix} = \begin{bmatrix} y \\ x \end{bmatrix}$$
(9.2)

我们将证明这个场既是CDF的，并且我们将找到它的势函数和流函数，它们遵循方程(9.1)。确认这一点的代码片段如下：

```python
x, y = symbols('x, y', real=True)          # 定义变量
X = sp.Matrix([x, y])

# 一个无旋且不可压缩的向量场：
Vx = y; Vy = x

ϕ = gr.find_potential_f2D(Vx, Vy, X)
display(Math(f"\text{{找到的势函数 ϕ}}={latex(ϕ)}"))

ψ = gr.find_stream_f2D(Vx, Vy, X)
display(Math(f"\text{{找到的流函数 ψ}}={latex(ψ)}"))
```

```python
phi = x*y
(phi.diff(x)-Vx).simplify() = 0
(phi.diff(y)-Vy).simplify() = 0
```

找到的势函数 $\phi$ = $xy$

```python
psi = -x**2/2 + y**2/2
(psi.diff(x)+Vy).simplify() = 0
(psi.diff(y)-Vx).simplify() = 0
```

找到的流函数 $\psi$ = $-\frac{x^2}{2} + \frac{y^2}{2}$

## 9.3 拉普拉斯方程

拉普拉斯方程是微积分中最常遇到的偏微分方程之一。它支配着科学和工程中的许多问题。在这里，它可以利用CDF场的性质推导出来。

### 9.3.1 向量分量关系

方程(9.1)给出的CDF向量场满足以下方程：

$$\frac{\partial V_x}{\partial y} = \frac{\partial V_y}{\partial x}$$
$$\frac{\partial V_x}{\partial x} = -\frac{\partial V_y}{\partial y}$$
(9.3)

这定义了**向量分量关系**。它进一步导致

$$\underbrace{\frac{\partial^2 \phi}{\partial x^2} + \frac{\partial^2 \phi}{\partial y^2}}_{\partial^2 \phi} = \frac{\partial V_x}{\partial x} + \frac{\partial V_y}{\partial y} = 0$$
$$\underbrace{\frac{\partial^2 \psi}{\partial x^2} + \frac{\partial^2 \psi}{\partial y^2}}_{\partial^2 \psi} = \frac{\partial V_x}{\partial y} - \frac{\partial V_y}{\partial x} = 0$$
(9.4)

这是两个**拉普拉斯方程**：第一个是关于势函数 $\phi$ 的，第二个是关于流函数 $\psi$ 的。可以使用以下代码片段对方程(9.2)给出的向量场确认这些方程：

```python
(phi.diff(x,2)+phi.diff(y,2)),(psi.diff(x,2)+psi.diff(y,2))
```

(0, 0)

### 9.3.2 势函数与流函数的正交性

很容易确认方程(9.2)给出的CDF场的势函数和流函数是正交的。这意味着 $\phi$ 的梯度和 $\psi$ 的梯度的点积为零：

```python
gr.grad_f(ϕ, x).T@gr.grad_f(ψ, x)
```

[0]

事实上，对于任何既是CDF的向量场，势函数 $\phi$ 和流函数 $\psi$ 的正交性都可以很容易地证明。这是因为这样的场满足柯西-黎曼方程，如方程(9.1)所示，该方程可以改写为

$$\nabla \phi = \begin{bmatrix} \frac{\partial \phi}{\partial x} \\ \frac{\partial \phi}{\partial y} \end{bmatrix} = \begin{bmatrix} V_x \\ V_y \end{bmatrix}; \quad \nabla \psi = \begin{bmatrix} \frac{\partial \psi}{\partial x} \\ \frac{\partial \psi}{\partial y} \end{bmatrix} = \begin{bmatrix} V_y \\ -V_x \end{bmatrix} \qquad (9.5)$$

因此，$\nabla \phi$ 和 $\nabla \psi$ 的点积为零：

$$\nabla \phi \cdot \nabla \psi = V_x V_y - V_y V_x = 0 \qquad (9.6)$$

这是CDF场中势函数 $\phi$ 和流函数 $\psi$ 之间的**正交关系**。

### 9.3.3 案例研究：一个势场、不可压缩场

考虑由下式给出的流体流动场

$$\mathbf{V}(x, y) = \begin{bmatrix} V_x \\ V_y \end{bmatrix} = \begin{bmatrix} -x \\ y \end{bmatrix} \qquad (9.7)$$

这是一个势场、不可压缩场，是典型的CDF场。本研究的任务如下：

- 1. 证明该场是无旋的，这意味着其旋度为零。
- 2. 证明该流动是势流，因此是保守的，这意味着可以找到该场的势函数。然后，找到势函数。
- 3. 证明该场是无散的。这意味着流体是不可压缩的，并且流体单元的体积不会改变——它可能在一个方向上被压缩，但在另一个方向上被拉伸，从而保持体积。然后，找到流函数。
- 4. 绘制势函数和流函数的等高线图并讨论结果。

**解答：** 我们编写以下代码片段来执行任务：

```python
# 定义向量场：

x, y = symbols('x, y', real=True)          # 定义变量
X = sp.Matrix([x, y])

# 一个无旋且不可压缩的流动：
Vx = -x; Vy = y
V = sp.Matrix([Vx, Vy])

# 问题1的答案：
curl_V = gr.curl_vf(V, X).simplify()       # 场的旋度
display(Math(f"\text{{ 场的旋度}}={latex(curl_V)}"))

# 问题2的答案：
ϕ = gr.find_potential_f2D(Vx, Vy, X)
display(Math(f"\text{{找到的势函数 ϕ = }}{latex(ϕ)}"))
```

场的旋度 = 0
ϕ = -x**2/2 + y**2/2
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0

找到的势函数 ϕ = $-\frac{x^2}{2} + \frac{y^2}{2}$

该场的旋度为零，表明流动场是无旋的，这回答了问题1。

此外，该场是势流且是保守的，并且已经找到了势函数，解决了问题2。

**问题3的解答：**

```python
# 问题3-1的答案：
div_V = gr.div_vf(V, X)
display(Math(f"\text{{ 场的散度}}={latex(div_V)}"))

# 问题3-2的答案：
ψ = gr.find_stream_f2D(Vx, Vy, X)
display(Math(f"\text{{ 找到的流函数 ψ }}={latex(ψ)}"))
```

场的散度 = 0
ψ = -x*y
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0

找到的流函数 ψ = $-xy$

这完成了问题3的解答。

**问题4的解答：** 最后，让我们绘制该流场的势函数和流函数的等高线。为了便于后续使用，我们编写了以下Python函数，它可以为给定的CDF矢量场绘制势函数和流函数的等高线。该函数绘制流场的上半部分：

```python
def draw_Ellipse(center, a, b, θ, lw=2, alpha=0.6):
    '''绘制一个椭圆并将其添加到图中，参数如下（附示例）：
        center = (0, 0)   # 椭圆中心
        a  = 1.5          # 长轴长度
        b  = 0.5          # 短轴长度
        θ  = 30           # 旋转角度（度）
        lw = 2            # 线宽
        alpha             # 透明度因子
    需要 "from matplotlib.patches import Ellipse"
    基于ChatGPT的建议编写。
    '''
    # 将椭圆添加到图中
    ellipse = Ellipse(xy=center, width=a, height=b, angle=θ,
                      edgecolor='g', fc='g', lw=lw, alpha=alpha)
    plt.gca().add_patch(ellipse)

    # 计算长轴和短轴的端点
    theta = np.radians(θ)
    major_axis_length = a / 2
    minor_axis_length = b / 2

    # 绘制长轴
    major_x = [center[0] - major_axis_length * np.cos(theta),
               center[0] + major_axis_length * np.cos(theta)]
    major_y = [center[1] - major_axis_length * np.sin(theta),
               center[1] + major_axis_length * np.sin(theta)]

    # 绘制短轴
    minor_x = [center[0] - minor_axis_length * np.sin(theta),
               center[0] + minor_axis_length * np.sin(theta)]
    minor_y = [center[1] + minor_axis_length * np.cos(theta),
               center[1] - minor_axis_length * np.cos(theta)]

    plt.plot(major_x, major_y, 'b', label='Major Axis')
    plt.plot(minor_x, minor_y, 'b--', label='Minor Axis')
```

```python
def plot_potentialStream_f(ϕ, ψ, C, xL, xR, yL, yU, contourδ=0.0005):
    '''绘制势函数ϕ和流函数ψ的等高线，
       均使用sympy，在定义域 [xL, xR]x[yL, yU] 内。
       contourδ 用于放置流函数ψ切线方向的箭头。
    '''
    plt.figure(figsize=(7, 4))                     # 单位：英寸
    c = sp.symbols("c", real=True)
    ϕ = ϕ - c                                      # 势函数
    ψ = ψ - c                                      # 流函数

    n_points = 200                                 # 创建网格
    x_ = np.linspace(xL, xR, n_points)
    y_ = np.linspace(yL, yU, n_points)
    X_, Y_ = np.meshgrid(x_, y_)

    for c_ in C:                                   # 遍历所有等高线常数
        np_ϕ = lambdify((x,y), ϕ.subs(c,c_), 'numpy') # 将函数转换为numpy
        np_ψ = lambdify((x,y), ψ.subs(c,c_), 'numpy')
        Zϕ = np_ϕ(X_, Y_)                         # 在网格上计算Z值
        Zψ = np_ψ(X_, Y_)

        # 计算ψ的梯度：∇ψ=[dψ/dx, dψ/dy]，并转换为numpy
        dψdx = lambdify((x,y), (ψ.diff(x)).subs(c,c_), 'numpy')
        dψdy = lambdify((x,y), (ψ.diff(y)).subs(c,c_), 'numpy')

        # 计算切向量 t (-dfdy, dfdx)，垂直于 ∇ψ
        Tψx = -dψdy(X_, Y_); Tψy = dψdx(X_, Y_)

        magnitude = np.sqrt(Tψx**2 + Tψy**2)       # 单位向量 t
        Tψx /= magnitude;   Tψy /= magnitude

        mask = np.abs(Zψ) < contourδ
        plt.contour(X_, Y_, Zϕ, levels=[0], linewidths=0.5, colors='m')
        plt.contour(X_, Y_, Zψ, levels=[0], linewidths=0.5, colors='b')

        # 绘制切线方向的箭头：
        plt.quiver(X_[mask], Y_[mask], Tψx[mask], Tψy[mask],
                   color='b', scale=60, width=0.01)

    plt.axis('equal') #plt.xLim(-2, 2); plt.yLim(0.5, 1.5)
    plt.axvline(x=0, c="k", lw=0.6); plt.axhline(y=0, c="k", lw=0.2)
    plt.xlabel('x'); plt.ylabel('y'); #plt.grid(True)
```

以下代码片段绘制了势函数ϕ和流函数ψ的等高线，并用箭头指示了沿等高线的切线方向：

```python
from matplotlib.patches import Ellipse  # 用于在图中绘制椭圆

x, y = sp.symbols("x, y",real=True)
ϕ = -x**2/2 + y**2/2
ψ = -x*y
display(Math(f"\text{{势函数 = }} {latex(ϕ)}; \;\;\;\;\text{{流函数 = }} {latex(ψ)}"))

Vx = ϕ.diff(x); Vy = ϕ.diff(y);
display(Math(f"\text{{通过势函数得到的流场 $V_{{x}}$=}} {latex(Vx)}; \;\;\;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))

Vx = ψ.diff(y); Vy = -ψ.diff(x);
display(Math(f"\text{{通过流函数得到的流场 $V_{{x}}$=}} {latex(Vx)}; \;\;\;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))

plt.ioff() # plt.ion()          # 使用 plt.ion() 生成新图
C = np.arange(-2, 2.0, 0.2)     # 等高线常数
xL = -2; xR = 2
yL = 0.01; yU = 2
plot_potentialStream_f(ϕ, ψ, C, xL, xR, yL, yU, contourδ=0.0005)

# 在无旋不可压缩流中添加一个椭圆单元：
a = 0.5; b = 0.2
r = np.sqrt(a*b)                # 确保面积相同
draw_Ellipse((0.4, 1.5), r, r, 0, lw=2, alpha=0.6) # 一个面积为A=πr^2的圆
draw_Ellipse((1.2, 0.5), a, b, 0, lw=2, alpha=0.6) # 一个面积相同的椭圆

plt.scatter((0),(0), color='r', s=30, zorder=3)      # 一个鞍点
plt.savefig('imagesVC/potentialStream_z2.png', dpi=500)  # 保存到文件
#plt.show()
```

势函数 = $-\frac{x^2}{2} + \frac{y^2}{2}$；流函数 = $-xy$

通过势函数得到的流场 $V_x = -x$；$V_y = y$

通过流函数得到的流场 $V_x = -x$；$V_y = y$

使用势函数和流函数计算得到的流场是相同的。两个函数的绘图如下所示。

我们发现以下几点：

1.  从图9.1可以观察到，势函数 $\phi(x,y) = \text{常数}$ 的等高线与流函数 $\psi(x,y) = \text{常数}$ 的等高线在场中的任何点都相互正交。
2.  势函数驱动流体沿流线流动。
3.  由于该场是无散的，流体中一个单元的体积不会改变。例如，上游的一个圆在下游可能变成一个椭圆，但其面积将保持不变。

![](img/8b8f943276b1bc59714398e29e4a5e06_229_0.png)

**图9.1.** 矢量场 $[-x \quad y]^\top$ 的势函数（品红色）和流函数（蓝色）示意图。这些等高线在定义域内的任何点都相互正交。

4.  由于该场是无旋的，上游圆的方向与下游椭圆的方向保持一致。没有观察到旋转。
5.  在原点 (0,0)，我们观察到流体在垂直方向流入，但在水平方向流出。这是一个典型的鞍点，如参考文献[4]中所讨论的。

矢量场在某点的特征可以通过其偏导数来分析。第一种方法使用雅可比矩阵，它由分量函数的偏导数组成。

### 使用雅可比矩阵分析

矢量场在某点的雅可比矩阵提供了该点附近矢量场如何变化的见解，如第2.12.3节所述。

让我们计算公式(9.7)给出的势函数、不可压缩流场的雅可比矩阵：

```python
# 生成雅可比矩阵，使用矢量场的导数：

J = sp.simplify(gr.grad_vf(Matrix([Vx, Vy]), X).T)   # 需要转置
display(Math(f"\text{{雅可比矩阵 J = }}{latex(J)}"))
```

雅可比矩阵 $\mathbf{J} = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$

这个矩阵很简单，其特征值直接出现在对角线上。一个特征值为正，另一个为负。因此，场中的每个点都是鞍点。作为一个典型例子，图9.1中标记的红点清楚地表明了一个鞍点：流体垂直流入原点，水平流出。

### 使用海森矩阵分析

或者，我们可以分析标量势函数的海森矩阵，类似于参考文献[4]中描述的方法。对于这个特定情况，标量势函数 $\phi$ 的海森矩阵为

$$\mathbf{H}(\phi) = \begin{bmatrix} \frac{\partial^2 \phi}{\partial x^2} & \frac{\partial^2 \phi}{\partial x \partial y} \\ \frac{\partial^2 \phi}{\partial y \partial x} & \frac{\partial^2 \phi}{\partial y^2} \end{bmatrix} \quad (9.8)$$

然后我们可以计算某点处 $\mathbf{H}$ 的行列式 $\det(\mathbf{H})$ 和迹 $\text{tr}(\mathbf{H})$。

-   如果 $\det(\mathbf{H}) > 0$ 且 $\text{tr}(\mathbf{H}) > 0$，则该点是势函数的局部最小值。该点对应的矢量场是排斥的。
-   如果 $\det(\mathbf{H}) > 0$ 且 $\text{tr}(\mathbf{H}) < 0$，则该点是势函数的局部最大值。该点对应的矢量场是吸引的。
-   如果 $\det(\mathbf{H}) < 0$，则该点是鞍点。对应的矢量场在某些方向流入该点，在其他方向流出。

让我们计算公式(9.7)给出的势函数、不可压缩流场的海森矩阵：

```python
Hessian = sp.hessian(ϕ, X)
Hessian
```

$$\begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$$

海森矩阵的行列式和迹都很简单，表明该场中的任何点都是鞍点。

事实上，对于任何潜在的不可压缩流场，雅可比矩阵和海森矩阵本质上是相同的。向读者证明这一点是一个很好的练习。

## 9.3.4 示例：重力场 — CDF

这是另一个典型的CDF场。我们之前研究过重力场是保守场。这里我们将证明它也是无散场。我们可以同时找到它的势函数和流函数。

让我们使用 `find_potential_f2D()` 来寻找重力场的势函数：

```python
1 m, g, H = symbols('m, g, H', positive=True)
2 Gx = 0*y; Gy = -m*g # the gravity field
3 ϕ = gr.find_potential_f2D(Gx, Gy, X)
4 gr.printM(ϕ, ' The potential function ϕ found is: ')
```

```
ϕ = -g*m*y
(ϕ.diff(x)-Vx).simplify() = 0
(ϕ.diff(y)-Vy).simplify() = 0
The potential function ϕ found is
-gmy
```

接下来，使用 `find_stream_f2D()` 来寻找重力场的流函数：

```python
1 ψ = gr.find_stream_f2D(Gx, Gy, X)
2 gr.printM(ψ, ' The stream function ψ found is: ')
```

```
ψ = g*m*x
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0
The stream function ψ found is:
gmx
```

正如在重力场示例中所见，势函数的等高线是水平线，而流函数的等高线是垂直线，类似于表示降雨的线条。这为这两个函数的物理意义提供了清晰的直观理解。代表重力场势能的水平线将水滴垂直向下拉动。

让我们看看重力场的雅可比矩阵：

```python
1 J = sp.simplify(gr.grad_vf(Matrix([Gx, Gy]), X).T)  # need a transpose
2 display(Math(f"\text{{Jacobian matrix J = }}{latex(J)}"))
```

雅可比矩阵 $\mathbf{J} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$

它是一个零矩阵，因为重力场是一个常数场。其分量的导数都为零。

## 9.4 用于CDF场的复变函数

### 9.4.1 解析函数及其性质

如果一个复变函数在某点附近可以局部表示为一个收敛的幂级数，则称该函数在该点是**解析的**。因此，解析函数在该点及其邻域内是复可微的。解析函数有几个重要性质，其中两个与我们这里的讨论相关。第一是函数的实部和虚部满足柯西-黎曼方程。

考虑一个定义为

$$f(z) = u(x, y) + iv(x, y) \tag{9.9}$$

的一般解析函数，其中 $z = x + iy$，$i$ 是虚数单位，$i = \sqrt{-1}$。那么我们有

$$\frac{\partial u}{\partial x} = \frac{\partial v}{\partial y}, \quad \frac{\partial u}{\partial y} = -\frac{\partial v}{\partial x} \tag{9.10}$$

这与式 (9.1) 中给出的关系完全相同，如果我们令 $\phi = u$ 和 $\psi = v$！

式 (9.10) 提供了必要条件，当这些偏导数都连续时，复变函数 $f(z)$ 将是解析的。

其次，解析函数也是全纯的，这意味着解析函数的实部和虚部是调和函数。这意味着它们满足拉普拉斯方程：$\nabla^2 u = 0$ 和 $\nabla^2 v = 0$。这也在式 (9.4) 中得到了展示。

### 9.4.2 典型解析函数列表

复解析函数的示例如下：

1.  **多项式函数**（在整个复平面上解析）：
    $$f(z) = c_0 + c_1 z + c_2 z^2 + \cdots + c_n z^n \quad (9.11)$$
    其中 $c_i$（$i = 0, \dots, n$）是复常数。
2.  **幂函数**（具有非整数幂 $c$）：$z^c$
    此函数在避开分支点（通常沿负实轴上的分支切割）的区域中是解析的。
3.  **有理函数**：$\frac{P(z)}{Q(z)}$
    其中 $P(z)$ 和 $Q(z)$ 是多项式，并且在感兴趣的定义域内 $Q(z) \neq 0$。有理函数在除 $Q(z) = 0$ 的极点外都是解析的。
4.  **指数函数**（在整个复平面上解析）：$e^z$
5.  **对数函数**（指数函数的反函数）：$\log(z)$
    它在避开分支切割的区域中是解析的。
6.  **三角函数**（在整个复平面上解析）：$\sin(z), \cos(z)$
7.  **反三角函数**：$\arcsin(z), \arccos(z), \arctan(z)$
    这些函数在避开其分支点的区域中是解析的。
8.  **双曲函数**（在整个复平面上解析）：$\sinh(z), \cosh(z)$
    这些函数由指数函数构成。

### 9.4.3 势函数和流函数的构造

有了这种理解，我们可以利用解析函数的性质来生成势函数和流函数。为此，我们需要创建一个解析函数，然后将其拆分为实部和虚部。将复变函数拆分为实部和虚部的封闭形式并不总是直接的，但在许多情况下可以做到 [2]。当这种拆分可行时，解析函数就变成了一个复势函数，它为向量场提供了势函数和流函数的封闭形式。

以下是一个使用简单复变函数演示此过程的示例：

$$f(z) = z^2$$

此函数是复多项式函数中的单项，并且是解析的。我们可以使用其实部作为势函数，虚部作为流函数（反之亦然）。这个过程很直接，代码片段如下：

```python
1  x, y = sp.symbols("x, y",real=True)
2  X = sp.Matrix([x, y])
3  z = x + sp.I*y                 # sp.I: imaginary number defined in SymPy.
4  
5  fz = -z**2/2                   # Complex potential function
6  φ = sp.re(fz)                  # get the real part of fz
7  ψ = sp.im(fz)
8  orth_φψ = gr.grad_f(φ,X).T@gr.grad_f(ψ,X)
9  display(Math(f" \text{{Orthogonal?}} \;{latex(orth_φψ[0]==0)}"))
10 
11 display(Math(f" \text{{Potential function: Real part of}} {latex(fz)}\n12                                             = {latex(φ)}"))
13 display(Math(f" \text{{Stream function: Imaginary part of}}{latex(fz)}\n14                                             = {latex(ψ)}"))
15 Vx = ψ.diff(y);  Vy = -ψ.diff(x);
16 display(Math(f" \text{{Flow field $V_{{x}}$ = }}{latex(Vx)}; \;\;\;\n17                \text{{ $V_{{y}}$ = }}{latex(Vy)}"))
```

正交？ True

势函数：$-\frac{(x+iy)^2}{2}$ 的实部 $= -\frac{x^2}{2} + \frac{y^2}{2}$

流函数：$-\frac{(x+iy)^2}{2}$ 的虚部 $= -xy$

流场 $V_x = -x; \quad V_y = y$

我们成功地拆分了这个复势函数，并获得了这个简单CDF流的势函数和流函数。结果与第9.3.3节中获得的结果完全相同。

### 9.4.4 CDF流的周期性向量场

现在让我们使用复正弦函数创建一个新场：
势函数：$\sin(\omega(x+iy))$ 的实部 $= \sin(x\omega)\cosh(y\omega)$

```python
1 x, y = sp.symbols("x, y",real=True)
2 z = x + sp.I*y # sp.I: imaginary number defined in SymPy.
3 
4 ω = sp.symbols("ω",real=True) # a parameter for the sine function
5 fz = sin(ω*z) # Complex potential function, it is analytic
6 
7 ϕ = sp.re(fz) # get the real part of fz
8 ψ = sp.im(fz)
9 display(Math(f" \text{{Potential function: Real part of}} {latex(fz)}\n10 = {latex(ϕ)}"))
11 orth_ϕψ = gr.grad_f(ϕ,X).T@gr.grad_f(ψ,X)
12 display(Math(f" \text{{Orthogonal?}} \;\;{latex(orth_ϕψ[0]==0)}"))
13 
14 display(Math(f" \text{{Stream function: Imaginary part of}}{latex(fz)}\n15 = {latex(ψ)}"))
16 Vx = ϕ.diff(x); Vy = ϕ.diff(y)
17 display(Math(f" \text{{Flow field via ϕ, $V_{{x}}$ = }}{latex(Vx)};\n18 \;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))
19 Vx = ψ.diff(y); Vy = -ψ.diff(x)
20 display(Math(f" \text{{Flow field via ψ, $V_{{x}}$ = }}{latex(Vx)};\n21 \;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))
```

正交？ True

流函数：$\sin(\omega(x+iy))$ 的虚部 $= \cos(x\omega)\sinh(y\omega)$

通过 $\phi$ 得到的流场，$V_x = \omega\cos(x\omega)\cosh(y\omega)$；$V_y = \omega\sin(x\omega)\sinh(y\omega)$

通过 $\psi$ 得到的流场，$V_x = \omega\cos(x\omega)\cosh(y\omega)$；$V_y = \omega\sin(x\omega)\sinh(y\omega)$

我们再次成功地拆分了这个复势函数，并获得了一个CDF流的势函数和流函数。计算这个新向量场的分量函数是直接的，因为它只涉及偏微分，并且总是可以完成的。

让我们检查它们是否满足拉普拉斯方程：

```python
1 (ϕ.diff(x,2)+ϕ.diff(y,2)), (ψ.diff(x,2)+ψ.diff(y,2))
```

(0, 0)

是的，它们满足。这个场是正弦的。周期是 $\frac{2\pi}{\omega}$。

让我们使用之前编写的同一个Python函数来绘制这个向量场：

## 9.5 CDF 场的雅可比矩阵

从前面的例子中，我们发现 CDF 场的雅可比矩阵的两个特征值大小相等但符号相反。这并非巧合，可以从理论上证明。

由于 CDF 场满足方程 (9.3)，其雅可比矩阵变为

$$J_{CDF} = \begin{bmatrix} \frac{\partial V_x}{\partial x} & \frac{\partial V_x}{\partial y} \\ \frac{\partial V_x}{\partial y} & -\frac{\partial V_x}{\partial x} \end{bmatrix} \quad (9.13)$$

特征值如下：

$$\lambda_1 = -\sqrt{\left(\frac{\partial V_x}{\partial x}\right)^2 + \left(\frac{\partial V_x}{\partial y}\right)^2}$$
$$\lambda_2 = \sqrt{\left(\frac{\partial V_x}{\partial x}\right)^2 + \left(\frac{\partial V_x}{\partial y}\right)^2} \quad (9.14)$$

可以使用以下代码片段获得：

```python
Vx = sp.Function("V_x")(x, y)
J_CDF = sp.Matrix([[Vx.diff(x), Vx.diff(y)],
                   [Vx.diff(y), -Vx.diff(x)]])
#display(Math(f"\text{{Jacobian matrix Jvx = }}{latex(J_CDF)}"))
J_CDF.eigenvals()
```

$$\left\{ -\sqrt{\left(\frac{\partial}{\partial x}V_x(x,y)\right)^2 + \left(\frac{\partial}{\partial y}V_x(x,y)\right)^2} : 1, \right.$$
$$\left. \sqrt{\left(\frac{\partial}{\partial x}V_x(x,y)\right)^2 + \left(\frac{\partial}{\partial y}V_x(x,y)\right)^2} : 1 \right\}$$

从方程 (9.14) 可以清楚地看出，无论 $V_x$ 在向量函数的定义域内如何变化，这两个特征值的大小总是相等但符号相反。当 $V_x$ 为常数时，这两个特征值变为零，这正是前面研究的重力场的情况。我们注意到以下重要性质：

> CDF 场中的任何点都是鞍点，除非该场是常数场。

## 9.6 构造 CDF 场的一般方法

本节提出一种构造 CDF 场的一般方法。该方法的关键思想如下：

1.  **生成调和基函数：** 使用调和基函数创建势函数和流函数的初始形式，因为它们都满足拉普拉斯方程。势函数和流函数的初始形式可以表示为这些基函数的线性组合，并带有一组未知常数。这遵循参考文献 [2] 中概述的函数构造的一般流程。

2.  **确定未知常数：** 使用 CDF 场的向量场分量关系（如方程 (9.3) 所示）来确定这些未知常数。这将得到势函数和流函数的一般形式。

3.  **为特定 CDF 场设置常数：** 通过为势函数和流函数的一般形式中的常数赋予特定值，可以生成一个特定的 CDF 场。

### 9.6.1 *调和基函数*

任何调和基函数都满足拉普拉斯方程。参考文献 [5] 提供了其中一些基函数。以下是一些在二维中定义的调和基函数：

1.  **多项式调和基：**

```
1,  x,  y,  xy,  x^2 - y^2 \leq \text{二阶}

x^2y - \frac{y^3}{3},  x^3 - 3xy^2 \quad \text{三阶}

x^3y - xy^3,  x^4 - 6x^2y^2 + y^4 \quad \text{四阶}

x^4y - 2x^2y^3 + \frac{y^5}{5},  x^5 - 10x^3y^2 + 5xy^4 \quad \text{五阶} \tag{9.15}

x^5y - \frac{10x^3y^3}{3} + xy^5,  x^6 - 15x^4y^2 + 15x^2y^4 - y^6 \quad \text{六阶}

\cdots
```

-   这些多项式基是使用参考文献 [5] 中开发的 `gr.create_nbf()` 生成的。如果需要，可以使用 `gr.create_nbf()` 生成额外的基。
-   这些多项式基也可以使用复势函数获得：$\text{Im}(z^n)$ 和 $\text{Re}(z^n)$，其中 $z = x + iy$，$n$ 是整数。所有这些都将在示例部分进行说明。

另一个有用的工具是 `gr.nabla_f()`，可用于检查函数是否满足拉普拉斯方程，包括多项式基以及下文提到的任何其他基：

2.  **有理调和基：**

$$\frac{x}{x^2 + y^2}, \quad \frac{y}{x^2 + y^2} \qquad (9.16)$$

这两个构成势函数和流函数的一对。

3.  **对数调和基：**

$$\ln(x^2 + y^2), \quad i \log(x - iy) - i \log(x + iy) \qquad (9.17)$$

这两个构成势函数和流函数的一对。注意第二个是复数。

4.  **双曲调和基：**

$$\cos(x\omega) \cosh(y\omega), \quad \cos(y\omega) \cosh(x\omega),$$
$$\sin(x\omega) \cosh(y\omega), \quad \cos(y\omega) \sinh(x\omega) \qquad (9.18)$$

正弦和余弦函数，以及双曲正弦和双曲余弦函数，也可以配对。

5.  **幂律型基：**

$$|z|^n \cos(n\theta), \quad |z|^n \sin(n\theta) \qquad (9.19)$$

其中 $z = x + iy$，$\theta = \arg(z)$，$n$ 是不等于 1 的正实数。

这些函数广泛应用于流体流动、静电学和引力势等应用中，其中拉普拉斯方程的解描述了稳态势场。

可以使用其中一些基函数的线性组合来构成势函数或流函数。显然，如果使用双曲调和基，我们应该能够生成使用前面给出的复函数生成的 CDF 场。

### 9.6.2 *示例：生成多项式调和基函数*

以下代码片段使用我们的 `gr.create_nbf()` 方法生成七阶多项式调和基函数：

```python
omega_ = 1.0                     # set the parameter to a fixed value
phi = phi.subs(omega, omega_)    # potential function
psi = psi.subs(omega, omega_)    # stream function

plt.ioff()
#plt.ion()                     # use plt.ion() to generate a new plot
C = np.arange(-2, 2.0, 0.2)    # contours for potential & stream f
xL = -3.2; xR = 3.2
yL = 0.01; yU = 4.5
plot_potentialStream_f(phi, psi, C, xL, xR, yL, yU, contour_delta=0.0005)

# Two saddle points:
plt.scatter((-np.pi/2, np.pi/2),(0., 0.), color='r', s=30, zorder=3)

# Two black holes:
plt.scatter((-np.pi/2, np.pi/2),(yU, yU), color='k', s=60, zorder=3)
plt.savefig('imagesVC/potentialStream_sinz.png', dpi=500) #save to file

#plt.show()
```

我们发现了一个新的势不可压缩向量场。该向量场的势函数和流函数绘制在图 9.2 中。它具有以下特征：

1.  在定义域内的任何点，势函数和流函数的等值线彼此正交。

![](img/8b8f943276b1bc59714398e29e4a5e06_236_0.png)

2.  有两个用红色标记的鞍点。流体在一个方向上流入该点，在另一个方向上流出。
3.  这些函数是周期性的。在绘制的定义域中，有两个用黑点标记的“黑洞”：左边的一个吞噬流体，右边的一个喷出流体。

让我们检查这个势流场的雅可比矩阵的特征值：

```python
J = sp.simplify(gr.grad_vf(Matrix([Vx, Vy]), X).T)    # Jacobian matrix
display(Math(f" \text{{Jacobian matrix J = }}}{latex(J)}"))
eigsJ = J.eigenvals()                                # compute the eigenvalues
eigsJ = [e for e in eigsJ]                            # convert the solution to list
# Two eigenvalues:
display(Math(f" \text{{1st eigenvalue of J = }}}{latex(eigsJ[0])}"))
display(Math(f" \text{{2nd eigenvalue of J = }}}{latex(eigsJ[1])}"))
```

雅可比矩阵 $\mathbf{J} = \begin{bmatrix} -\omega^2 \sin(x\omega) \cosh(y\omega) & \omega^2 \cos(x\omega) \sinh(y\omega) \\ \omega^2 \cos(x\omega) \sinh(y\omega) & \omega^2 \sin(x\omega) \cosh(y\omega) \end{bmatrix}$

$\mathbf{J}$ 的第一个特征值 $= -\omega^2 \sqrt{\sin^2(x\omega) \cosh^2(y\omega) + \cos^2(x\omega) \sinh^2(y\omega)}$

$\mathbf{J}$ 的第二个特征值 $= \omega^2 \sqrt{\sin^2(x\omega) \cosh^2(y\omega) + \cos^2(x\omega) \sinh^2(y\omega)}$

观察到我们得到了两个实特征值：一个为正，一个为负。这对于整个场中的任何点都成立。这表明该向量场中的每个点都是鞍点。图 9.2 中标记的两个红点是明显的例子。如图所示，在流线上的任何点，流体都沿着流线流动。同时，由于该场的无旋和不可压缩性质，在垂直于流线的方向上必然有流体流向该点。

读者可以使用前面提供的代码验证向量函数的行列式和势函数的海森矩阵。

也鼓励读者使用提供的代码，通过其他解析函数生成新的 CDF 流场。如果奇点（极点）不可移除，应注意避免它们。

## 9.6.3 示例：验证调和基函数

```python
#验证有理调和基与对数调和基：
x, y = sp.symbols("x, y")
X = sp.Matrix([x, y])
R2 = x**2 + y**2
Rbases = Matrix([x/R2, y/R2, sp.log(R2)])   # 将这些基函数放入列表

nabla2_Rbases = gr.nabla_f(Rbases, X, dfn=2, smplfy=1)   # 验证 ∇²=0？
display(Math(f"\text{{$\nabla^2$(Rbases)=$0$?}}{latex(nabla2_Rbases.T)}"))

# 验证双曲调和基函数（HBFs）：
ω = sp.symbols("ω", real=True)
X = sp.Matrix([x, y])
HBFs = sp.Matrix([ cos(ω*x)*cosh(ω*y),   cos(ω*y)*cosh(ω*x), #∇² HBFs
                   sin(ω*x)*cosh(ω*y),   cos(ω*y)*sinh(ω*x)])
#display(Math(f" \text{{Harmonic basis functions (HBFs)}}=\n#             {latex(HBFs.T)}"))
HBFs = sp.Matrix(HBFs)
# 验证是否满足 ∇² f = 0：
nabla2_HBFs = gr.nabla_f(HBFs, X, dfn=2, smplfy=2)
display(Math(f" \text{{$\nabla^2$ (HBFs) = 0? }}{latex(nabla2_HBFs.T)}"))
```

$\nabla^2$(Rbases)= 0? [0 0 0]

$\nabla^2$ (HBFs) = 0? [0 0 0 0]

## 9.6.4 示例：生成多项式 CDF 场

我们现在展示一个创建 CDF 场的示例。我们首先使用 `gr.create_nbf()` 方法生成不同阶数的多项式基函数，然后将它们组合起来。在此示例中，我们通过设置 `order = 3` 使用完整的三阶基函数集。接着，我们通过引入未知常数，构建势函数和流函数的初始表达式。这些任务的代码片段如下所示：

```python
# 为势函数和流函数生成多项式调和基
x, y = symbols('x, y')
X = sp.Matrix([x, y])

bfs1 = Matrix([[x], [y]]) # 一阶调和基（不含常数项）
display(Math(f"\text{{1st-order harmonic bases=}}{latex(bfs1.T)}"))
bfsD2 = gr.nabla_f(bfs1, X, dfn=2, simplify=2) # 验证 ∇²
display(Math(f"\text{{$\nabla^2$ = }}{latex(bfsD2.T)}"))

order = 3 # 定义基函数的阶数
H_bases = [bfs1]
for i in range(2, order+1): # 从二阶开始累加
    #display(gr.create_nbf(i, X, dfn=2, prnt=False).T)
    H_bases.append(gr.create_nbf(i, X, dfn=2, prnt=False)) # 累加

H_bases = Matrix([H_bases])
H_bases = H_bases.reshape(H_bases.rows*H_bases.cols, 1)
display(Math(f"\text{{Harmonic bases = }}{latex(H_bases.T)}"))

ai = sp.symbols(f'a:{len(H_bases)}') # φ 的未知常数
bi = sp.symbols(f'b:{len(H_bases)}') # ψ 的未知常数
ai = Matrix([ai[i] for i in range(len(H_bases))]) # 构建系数向量
bi = Matrix([bi[i] for i in range(len(H_bases))]) # 构建系数向量

cs = ai.col_join(bi) # 构建单一常数向量

φg = (ai.T@Matrix(H_bases))[0] # 构建通解函数
ψg = (bi.T@Matrix(H_bases))[0]

display(Math(f"\text{{Initial potential function, $\phi_g$}:"))
display(Math(f"\text{{ }} {latex(φg)}"))
display(Math(f"\text{{Initial stream function, $\psi_g$}}"))
display(Math(f"\text{{ }} {latex(ψg)}"))
```

一阶调和基 = $[x \quad y]$

$\nabla^2 = [0 \quad 0]$

调和基 = $\left[x \quad xy \quad x^2y - \frac{y^3}{3} \quad y \quad x^2 - y^2 \quad x^3 - 3xy^2\right]$

初始势函数，$\phi_g$：

$a_0x + a_1xy + a_2\left(x^2y - \frac{y^3}{3}\right) + a_3y + a_4\left(x^2 - y^2\right) + a_5\left(x^3 - 3xy^2\right)$

初始流函数，$\psi_g$：

$b_0x + b_1xy + b_2\left(x^2y - \frac{y^3}{3}\right) + b_3y + b_4\left(x^2 - y^2\right) + b_5\left(x^3 - 3xy^2\right)$

## 9.6.5 势函数与流函数的一般表达式

每个初始函数都包含六个未知常数，总计十二个未知常数。下一步是确定这些常数。这通过柯西-黎曼方程（公式 (9.1)）和 CDF 向量分量关系式（公式 (9.3)）来实现。

由于这些方程必须在场域内的任意点都成立，我们需要强制要求这些方程中所有单项式的系数都等于零。这会产生大量的表达式，其中一些可能为零。我们将过滤掉这些零表达式，然后求解非零表达式。求解结果提供了未知常数之间的关系，随后用于更新势函数和流函数的公式。

也有可能——尽管不太可能——某些表达式不包含任何未知常数。这意味着无论未知常数取何值，这些表达式都无法满足，在这种情况下，我们必须保持警惕以便调试。

上述所有任务的代码片段如下所示：

```python
ij = [(i, j) for i in range(order + 1)  # 用于可能的单项式阶数
                for j in range(order + 2) if i+j <= order-1]
exprs = []
for i in range(len(ij)):           # 使用向量分量关系式：
    exprs.append((φg.diff(x)-ψg.diff(y)).coeff(x,ij[i][0])\
                  .coeff(y,ij[i][1]))
    exprs.append((φg.diff(y)+ψg.diff(x)).coeff(x,ij[i][0])\
                  .coeff(y,ij[i][1]))
exprs = gr.remove_zero_exprs(exprs)

# 查找可能不包含未知常数的表达式：
for i, expr in enumerate(exprs):
    if len(set(cs) & expr.free_symbols)==0:
        print(f"Alert: expression cannot be zero: i={i}, expr={expr}")

display(Math(f" \text{{Conditions for constants:}}"))
display(Math(f" \text{{ }}{latex(exprs)}"))

sln_ab = sp.solve(exprs, cs)
display(Math(f" \text{{Constant relations found:}}\;{latex(sln_ab)}"))

display(Math(f" \text{{General potential function, $\phi_g$:}}"))
display(Math(f" \;{latex(φg.subs(sln_ab))}"))
display(Math(f" \text{{General stream function, $\psi_g$}}"))
display(Math(f" \;\; {latex(ψg.subs(sln_ab))}"))
```

表达式总数 = 12
零表达式的索引：[4, 5, 10, 11]
非零表达式数量 = 8

常数条件：
$[a_0 - b_3, a_3 + b_0, a_1 + 2b_4, -2a_4 + b_1, 2a_4 - b_1, a_1 + 2b_4, 2a_2 + 6b_5, -6a_5 + 2b_2]$

发现的常数关系：
$\left\{ a_0 : b_3, a_1 : -2b_4, a_2 : -3b_5, a_3 : -b_0, a_4 : \frac{b_1}{2}, a_5 : \frac{b_2}{3} \right\}$

一般势函数，$\phi_g$：
$-b_0y + \frac{b_1(x^2 - y^2)}{2} + \frac{b_2(x^3 - 3xy^2)}{3} + b_3x - 2b_4xy - 3b_5\left(x^2y - \frac{y^3}{3}\right)$

一般流函数，$\psi_g$：
$b_0x + b_1xy + b_2\left(x^2y - \frac{y^3}{3}\right) + b_3y + b_4(x^2 - y^2) + b_5(x^3 - 3xy^2)$

## 9.6.6 特定 CDF 场的势函数与流函数

一般势函数和流函数满足 CDF 场的所有必要条件。然而，它们仍然包含常数，这意味着可以使用任何一组指定的常数来生成 CDF 场。因此，我们得到了所有（无限多个）可能的 3 阶以下多项式 CDF 场的一般表达式。例如：

- 1. 设置 $b_0 = gm$ 且所有其他 $b_i = 0$，得到第 9.3.4 节讨论的恒定重力场。
- 2. 设置 $b_1 = -1$ 且所有其他 $b_i = 0$，得到第 9.3.3 节涵盖的线性场。

读者可以通过取消注释此处相应的代码行来尝试此操作。在以下示例中，我们设置 $b_2 = -1, b_5 = 1$，且所有其他 $b_i = 0$。这将使用如下提供的代码片段生成一个特定的二次 CDF 场：

```python
# The gravity CDF field: [0  -g*m]^T :
#dic_ab = {bi[0]:g*m,bi[1]:0,bi[2]:0,bi[3]:0,bi[4]:0,bi[5]:0}

# The linear CDF field: [-x  y]^T :
#dic_ab = {bi[0]:0,bi[1]:-1,bi[2]:0,bi[3]:0,bi[4]:0,bi[5]:0}

# Parameters for a quadratic CDF field (this example):
dic_ab = {bi[0]:0,bi[1]:0,bi[2]:-1,bi[3]:0,bi[4]:0,bi[5]:1}

phi = phi_g.subs(sln_ab).subs(dic_ab)
psi = psi_g.subs(sln_ab).subs(dic_ab)
display(Math(f"\text{{Potential function = }}} {latex(phi)}; \;\;\;
                    \text{{Stream function = }}} {latex(psi)}"))

Vx = psi.diff(y); Vy = -psi.diff(x);
display(Math(f"\text{{Flow field $V_{{x}}$ = }}}{latex(Vx)}; \;\;\;
                    \text{{ $V_{{y}}$ = }}}{latex(Vy)}"))
orth_phi_psi = gr.grad_f(phi,X).T@gr.grad_f(psi,X)
display(Math(f"\text{{Orthogonal?}}\;
                    {latex(orth_phi_psi[0].simplify()==0)}"))

Vx = phi.diff(x); Vy = phi.diff(y)
display(Math(f"\text{{Flow field via phi, $V_{{x}}$ = }}}{latex(Vx)};\;
                    \;\;\; \text{{ $V_{{y}}$ = }}}{latex(Vy)}"))
Vx = psi.diff(y); Vy = -psi.diff(x)
display(Math(f"\text{{Flow field via psi, $V_{{x}}$ = }}}{latex(Vx)};\;
                    \;\;\; \text{{ $V_{{y}}$ = }}}{latex(Vy)}"))
```

势函数 = $-\frac{x^3}{3} - 3x^2y + xy^2 + y^3$;

流函数 = $x^3 - x^2y - 3xy^2 + \frac{y^3}{3}$

流场 $V_x = -x^2 - 6xy + y^2$; $V_y = -3x^2 + 2xy + 3y^2$

正交？ 真

通过 $\phi$ 得到的流场，$V_x = -x^2 - 6xy + y^2$; $V_y = -3x^2 + 2xy + 3y^2$

通过 $\psi$ 得到的流场，$V_x = -x^2 - 6xy + y^2$; $V_y = -3x^2 + 2xy + 3y^2$

## 9.6.7 绘制创建的二次 CDF 场

最后，我们使用 `plot_potentialStream_f()` 来绘制上面创建的二次 CDF 场：

```python
# Plot the vector field:
plt.ioff()
#plt.ion()                    # use plt.ion() to generate a new plot
C = np.arange(-2, 2.0, 0.2)  # constants for potential & stream f
xL = -2.0; xR = 2.0
yL = 0.01; yU = 2.0
plot_potentialStream_f(ϕ, ψ, C, xL, xR, yL, yU, contourδ=0.0005)

# Two saddle points:
plt.scatter(0, 0, color='r', s=30, zorder=3)

plt.savefig('imagesVC/potentialStream_3rd.png', dpi=500) #save to file
#plt.show()
```

我们发现了一个新的多项式势无旋向量场。该向量场的势函数和流函数如图 9.3 所示。该场的关键特征如下：

- 1. 势函数和流函数的等值线在定义域内的每一点都相互正交。
- 2. CDF 向量函数定义域内的每个点都是一个鞍点，流体从一个方向流入该点，并从另一个方向流出。
- 3. 这些函数本质上是二次的。

![](img/8b8f943276b1bc59714398e29e4a5e06_248_0.png)

接下来，让我们检查该势流场的雅可比矩阵的特征值：

```python
J_3rd = sp.Matrix([[Vx.diff(x), Vx.diff(y)],
                    [Vx.diff(y),-Vx.diff(x)]])
display(Math(f"\text{{Jacobian matrix using 3rd-order bases = }}\n                                        {{latex(J_3rd)}}"))
J_3rd.eigenvals()
```

使用三阶基的雅可比矩阵 = $\begin{bmatrix} -2x - 6y & -6x + 2y \\ -6x + 2y & 2x + 6y \end{bmatrix}$

$\{-2\sqrt{10}\sqrt{x^2 + y^2} : 1, 2\sqrt{10}\sqrt{x^2 + y^2} : 1\}$

我们再次得到两个符号相反的相等特征值。这些特征值仅在原点处为零。

鼓励读者使用多项式基生成额外的 CDF 场，并探索有趣的配置。

此外，我们邀请读者尝试其他基，例如双曲调和基，以创建新的 CDF 场。然后可以与使用复函数 $\sin(\omega z)$ 生成的场进行比较。

## 9.7 通过有理调和基函数得到的 CDF 场

```python
# Generate polynomial harmonic bases for potential and stream functions
x, y = symbols('x, y')
X = sp.Matrix([x, y])

RBFs = Matrix([x/(x**2 + y**2), y/(x**2 + y**2)])    # Rational bases
#RBFs = Matrix([sp.log(x**2 + y**2)])                 # Logarithmic bases

display(Math(f"\text{{Rational bases=}}{latex(RBFs.T)}"))
nabla2_RBFs = gr.nabla_f(RBFs, X, dfn=2, smplfy=1)    # Check nabla**2
display(Math(f"\text{{nabla**2 = }}{latex(nabla2_RBFs.T)}"))

ai = sp.symbols(f'a:{len(RBFs)}')                     # unknown constants for phi
bi = sp.symbols(f'b:{len(RBFs)}')                     # unknown constants for psi
ai = Matrix([ai[i] for i in range(len(RBFs))])        # form coeffs vector
bi = Matrix([bi[i] for i in range(len(RBFs))])        # form coeffs vector

cs = ai.col_join(bi)                                  # form a single vector of constants

phi_g = (ai.T@Matrix(RBFs))[0]                       # Form the general functions
psi_g = (bi.T@Matrix(RBFs))[0]

display(Math(f"\text{{Initial potential function, $phi_g$}}=\n                                        {latex(phi_g)}"))
display(Math(f"\text{{Initial stream function, $psi_g$}}={latex(psi_g)}"))
```

有理基 = $\left[\frac{x}{x^2+y^2} \quad \frac{y}{x^2+y^2}\right]$

$\nabla^2 = [0 \quad 0]$

初始势函数，$\phi_g = \frac{a_0 x}{x^2+y^2} + \frac{a_1 y}{x^2+y^2}$

初始流函数，$\psi_g = \frac{b_0 x}{x^2+y^2} + \frac{b_1 y}{x^2+y^2}$

### 9.7.1 势函数与流函数的一般表达式

可以观察到，这些初始函数中的每一个都与两个未知常数相关联，总共需要确定四个未知常数。此过程使用柯西-黎曼方程 (9.1) 和 CDF 向量分量关系方程 (9.3) 来执行，类似于前面的示例。

由于这些函数是有理函数，我们必须简化它们以确保表达式具有公分母。一旦实现这一点，我们就可以强制分子中所有单项式的系数等于零。执行所有上述任务的代码片段如下：

```python
eqn1 = (phi_g.diff(x)-psi_g.diff(y)).simplify()
display(Math(f"\text{{An example of rational equation=}}{latex(eqn1)}"))
numer_eqn1 = sp.numer((phi_g.diff(x)-psi_g.diff(y)).simplify()).expand()
display(Math(f"\text{{ Numerator (must be 0) =}}{latex(numer_eqn1)}"))
```

有理方程示例

$= \frac{-2a_0 x^2 - 2a_1 xy + 2b_0 xy + 2b_1 y^2 + (a_0 - b_1)(x^2 + y^2)}{(x^2 + y^2)^2}$

分子（必须为 0）$= -a_0 x^2 + a_0 y^2 - 2a_1 xy + 2b_0 xy - b_1 x^2 + b_1 y^2$

## 9.7.2 特定 CDF 场的势函数与流函数

先前推导出的通用势函数和流函数满足 CDF 场的所有必要条件；然而，它们仍包含两个常数。这意味着可以选择任意一组常数来生成一个特定的 CDF 场。因此，我们得到了一个适用于无限多种可能的多项式 CDF 场的通用表达式。在此示例中，我们设 $b_0 = b_1 = 1$。然后可以使用以下代码片段生成一个特定的 CDF 场：

```python
# Parameters for a quadratic CDF field (this example):
dic_ab = {bi[0]:1,bi[1]:1}

ϕ = ϕg.subs(sln_ab).subs(dic_ab)
ψ = ψg.subs(sln_ab).subs(dic_ab)
display(Math(f"\text{{Potential function = }} {latex(ϕ)}; \;\;\;\;
                    \text{{Stream function = }} {latex(ψ)}"))

orth_ϕψ = gr.grad_f(ϕ,X).T@gr.grad_f(ψ,X)
display(Math(f"\text{{Orthogonal?}}\;\;
                            {latex(orth_ϕψ[0].simplify()==0)}"))

Vx = ϕ.diff(x).expand().simplify()
Vy = ϕ.diff(y).expand().simplify()
display(Math(f"\text{{Flow field via $\phi$, $V_{{x}}$ = }}{latex(Vx)};\;
                    \;\;\;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))
Vx = ψ.diff(y).expand().simplify()
Vy = -ψ.diff(x).expand().simplify()
display(Math(f"\text{{Flow field via $\psi$, $V_{{x}}$ = }}{latex(Vx)};\;
                    \;\;\;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))
```

势函数 = $-\frac{x}{x^2 + y^2} + \frac{y}{x^2 + y^2}$；
流函数 = $\frac{x}{x^2 + y^2} + \frac{y}{x^2 + y^2}$
正交？ True
通过 $\phi$ 得到的流场，$V_x = \frac{x^2 - 2xy - y^2}{x^4 + 2x^2y^2 + y^4}$；$V_y = \frac{x^2 + 2xy - y^2}{x^4 + 2x^2y^2 + y^4}$
通过 $\psi$ 得到的流场，$V_x = \frac{x^2 - 2xy - y^2}{x^4 + 2x^2y^2 + y^4}$；$V_y = -\frac{-x^2 - 2xy + y^2}{x^4 + 2x^2y^2 + y^4}$

```python
# The eigenvalues of the Jacobian matrix:
J_Rational = sp.Matrix([[Vx.diff(x).simplify(), Vx.diff(y).simplify()],
                       [Vx.diff(y).simplify(),-Vx.diff(x).simplify()]])
display(Math(f"\text{{Jacobian matrix using Rational bases = }}\n                            {latex(J_Rational)}"))
J_Rational.eigenvals()
```

使用有理基的雅可比矩阵
$= \begin{bmatrix} \frac{2(-x^3+3x^2y+3xy^2-y^3)}{x^6+3x^4y^2+3x^2y^4+y^6} & \frac{2(-x^3-3x^2y+3xy^2+y^3)}{x^6+3x^4y^2+3x^2y^4+y^6} \\ \frac{2(-x^3-3x^2y+3xy^2+y^3)}{x^6+3x^4y^2+3x^2y^4+y^6} & -\frac{2(-x^3+3x^2y+3xy^2-y^3)}{x^6+3x^4y^2+3x^2y^4+y^6} \end{bmatrix}$
$\left\{-2\sqrt{2}\sqrt{\frac{1}{(x^2+y^2)^3}}:1, 2\sqrt{2}\sqrt{\frac{1}{(x^2+y^2)^3}}:1\right\}$

我们再次得到两个符号相反的相等特征值。此 CDF 场在原点处存在奇点。

## 9.7.3 绘制所创建的有理 CDF 场

最后，我们使用 `plot_potentialStream_f()` 函数来绘制上面创建的 CDF 场：

```python
# Plot the vector field:
plt.ioff()
#plt.ion()                     # use plt.ion() to generate a new plot
C = np.arange(-2, 2.0, 0.15)  # constants for potential & stream f
xL = -2.6; xR = 2.6 # xL = -2.0; xR = 2.0
yL = -1.5; yU = 1.5 # yL = 0.01; yU = 2.0
plot_potentialStream_f(ϕ, ψ, C, xL, xR, yL, yU, contourδ=0.0005)

plt.savefig('imagesVC/potentialStream_Rational.png', dpi=500)
#plt.show()
```

我们又识别出了一个新的 CDF 场。该矢量场的势函数和流函数均绘制在图 9.4 中。它表现出以下特征：

1.  势函数和流函数的等值线在定义域内的任何点都彼此正交，这是任何 CDF 场的典型特征。

![](img/8b8f943276b1bc59714398e29e4a5e06_253_0.png)

2.  除了原点处的奇点外，CDF 矢量函数定义域内的每个点都是鞍点。流体从一个方向流入这些鞍点，从另一个方向流出。
3.  奇点既发射流体也吞噬流体。

## 9.8 对数调和函数

在第 9.6.1 节中，列出了一对对数调和函数。一个是实函数，另一个是复函数。实函数是众所周知的，可以在文献中找到。复函数是在本文中推导出来的，作为流函数，其推导基于假设由实势函数生成的矢量场是一个 CDF 场。代码片段如下：

```python
# Generate polynomial harmonic bases for potential and stream functions
x, y = symbols('x, y')
X = sp.Matrix([x, y])

LBFs = sp.log(x**2 + y**2)                     # Logarithmic basis

display(Math(f" \text{{Rational bases=}}{latex(LBFs)}"))
nabla2_LBFs = gr.nabla_f(LBFs, X, dfn=2, smplfy=1)   # Check ∇**2
display(Math(f" \text{{$∇^2$(LBFs)= }}{latex(nabla2_LBFs)}"))

a = sp.symbols('a')                              # unknown constants for ϕ
ϕg = a*LBFs                                      # Form the general functions

display(Math(f" \text{{Initial potential function, $ϕ_g$}}=\n{latex(ϕg)}"))
Vx = ϕg.diff(x).expand().simplify()
Vy = ϕg.diff(y).expand().simplify()
display(Math(f" \text{{Flow field via ϕ, $V_{{x}}$ = }}{latex(Vx)};\n\;\; \text{{ $V_{{y}}$ = }}{latex(Vy)}"))

ψ = gr.find_stream_f2D(Vx, Vy, X)                # Assume [Vx  Vy] a CDF field
display(Math(f" \text{{The stream function ψ found}}={latex(ψ)}"))
nabla2_ψ = gr.nabla_f(ψ, X, dfn=2, smplfy=1)     # Check ∇^2=0?
display(Math(f" \text{{Does ψ satisfy $∇^2ψ$=0?}}=\n{latex(nabla2_ψ==0)}"))
Vx = ψ.diff(y).simplify();  Vy = -ψ.diff(x).simplify()   # vector field
display(Math(f" \text{{Vector field found via ψ}}={latex((Vx, Vy))}"))
```

有理基 = log $(x^2 + y^2)$

$∇^2$(LBFs)= 0

初始势函数，$ϕ_g = a \log (x^2 + y^2)$

通过 $ϕ$ 得到的流场，$V_x = \frac{2ax}{x^2 + y^2}$；$V_y = \frac{2ay}{x^2 + y^2}$

```python
ψ = I*a*(log(x - I*y) - log(x + I*y))
(ψ.diff(x)+Vy).simplify() = 0
(ψ.diff(y)-Vx).simplify() = 0
```

找到的流函数 ψ = ia (log (x − iy) − log (x + iy))

ψ 是否满足 ∇²ψ=0？ True

通过 ψ 找到的矢量场 = (2ax/(x² + y²), 2ay/(x² + y²))

我们已经推导出了此 CDF 场的势函数和流函数的通用表达式，其中仅包含一个常数 a。通过将 a 设置为特定值，我们可以生成一个特定的 CDF 场。

此 CDF 场与前面讨论的其他场之间的显著区别在于，流函数是一个复函数。因此，流线不在实空间中，而是在扩展的复空间中，这使得将势函数和流函数一起绘制变得具有挑战性。

读者可以计算此场的雅可比矩阵的特征值。

## 9.9 结束语

本章重点介绍了一种特殊类型的矢量场：CDF 场。我们研究了 CDF 场的独特特征以及所呈现的构建技术，并附有代码。我们以以下几点结束本章：

1.  CDF 场是保守的、无旋的且无散度的。它同时具有势函数和流函数。
2.  势函数和流函数在定义域内的每一点都彼此正交，这是 CDF 场的特征。
3.  除了奇点外，CDF 矢量函数定义域内的每个点都是鞍点。流体从一个方向流入这些鞍点，从另一个方向流出。
4.  存在发射流体的点和吞噬流体的点。
5.  柯西-黎曼方程和矢量分量关系被用于生成由各种调和基函数支持的 CDF 场。
6.  已经发现并绘制了许多有趣的 CDF 场。

接下来的章节将讨论利用向量场定理来近似函数导数的技术。

## 参考文献

- [1] G. Strang, *微积分*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [2] G.R. Liu, *数与函数：理论、公式与Python代码*, World Scientific, New Jersey, 2024.
- [3] G.R. Liu, *材料力学：公式与Python求解*, World Scientific, New Jersey, 2024.
- [4] G.R. Liu, *微积分：Python实践教程*, World Scientific, New Jersey, 2025.
- [5] G.R. Liu, *Python固体力学：笛卡尔坐标系*, World Scientific, New Jersey, 2024.

## 第10章

## 梯度平滑方法

```python
# 将光标置于此单元格，按 Ctrl+Enter 导入依赖项。
import sys                     # 用于访问计算机系统
sys.path.append('../grbin/')   # 添加路径到你的系统

from commonImports import *    # 从 '../grbin/' 导入依赖项
import grcodes as gr           # 导入作者的模块
importlib.reload(gr)           # 当 grcodes 被修改时，重新加载

init_printing(use_unicode=True) # 用于类似 LaTeX 质量的打印
np.set_printoptions(precision=4,suppress=True,
                    formatter={'float_kind': '{:.4e}'.format})
```

在前面的章节中，我们研究了几个定理，包括格林定理、散度定理、斯托克斯定理、高斯公式以及从高斯公式扩展而来的公式。我们还讨论了这些公式的各种应用。本章重点介绍它们的一个应用：计算平滑后的导数、旋度、散度或梯度。这种技术被称为梯度平滑方法（GSM）[1–3]，因为它利用了标量函数的梯度，该梯度包含了所有偏导数。GSM 无需微分运算即可计算函数的偏导数，而是利用沿平滑域边界的积分。这种方法为近似函数的偏导数提供了一种精确且稳定的技术，尤其当函数是近似的甚至可能不可微时。GSM 在计算方法中有着广泛的应用。

本章的编写参考了文献 [4–6] 中的教科书。同时查阅了维基百科页面，特别是关于积分（https://en.wikipedia.org/wiki/Integral）、曲面积分（https://en.wikipedia.org/wiki/Surface_integral）和格林定理（https://en.wikipedia.org/wiki/Green%27s_theorem）的页面。在开发演示示例的代码时，同时使用了 NumPy 和 SymPy。与 ChatGPT、Gemini 和 Bing 的讨论对编码和本章的准备工作大有裨益。

### 10.1 标量场平滑梯度的计算

如前所述，函数 $M$ 和 $N$ 之间没有任何关系；唯一的条件是它们必须是可微的。使用公式 (4.2) 和 (4.3)，并将 $M$ 和 $N$ 都设为二维空间中的通用函数 $f(x, y)$，我们有

$$\frac{1}{A} \oint_C f \, \mathrm{d}y = \underbrace{\frac{1}{A} \iint_{\mathcal{D}} \left( \frac{\partial f}{\partial x} \right) \mathrm{d}A}_{\text{f 对 x 的平滑偏导数, } \overline{\frac{\partial f}{\partial x}}}$$

$$-\frac{1}{A} \oint_C f \, \mathrm{d}x = \underbrace{\frac{1}{A} \iint_{\mathcal{D}} \left( \frac{\partial f}{\partial y} \right) \mathrm{d}A}_{\text{f 对 y 的平滑偏导数, } \overline{\frac{\partial f}{\partial y}}}$$

(10.1)

其中 $A$ 是区域 $\mathcal{D}$ 的面积。公式 (10.1) 可以写成

$$\overline{\nabla f} = \underbrace{\begin{bmatrix} \overline{\frac{\partial f}{\partial x}} \ \overline{\frac{\partial f}{\partial y}} \end{bmatrix}}_{\text{平滑梯度, } \overline{\nabla f}} = \begin{bmatrix} \frac{1}{A} \oint_C f \, \mathrm{d}y \ -\frac{1}{A} \oint_C f \, \mathrm{d}x \end{bmatrix}$$

(10.2)

我们使用上划线来表示平滑后的量。可以观察到，函数 $f$ 的平滑梯度或偏导数可以通过曲线积分（而非微分）仅使用边界曲线上的 $f$ 值来计算。

还需注意，公式 (10.2) 中的曲线 $C$ 可以具有任意形状和大小，并且可以位于区域内的任何位置。对 $C$ 的唯一要求是它至少是分段光滑的。由曲线 $C$ 所围成的区域 $\mathcal{D}$ 通常被称为**平滑域**。

### 10.1.1 案例研究：函数的平滑梯度

考虑在二维中定义为多项式的标量函数

$f_1(x, y, z) = x + 2y + 8; \quad \text{线性}$

$f_2(x, y, z) = 11x^2 + 22y^2 + x + 2y + 8; \quad \text{二次} \qquad (10.3)$

$f_3(x, y, z) = 11x^3 + 22y^2 + x + 2y + 8; \quad \text{三阶}$

这些函数的梯度可以通过微分轻松计算。然而，我们的目标是在不使用微分的情况下计算它们的平滑梯度。我们考虑两种不同的平滑域：一个圆形，如图 10.1(a) 所示；一个多边形，如图 10.1(b) 所示。

本研究的任务如下：

- 1. 计算给定函数的精确梯度。
- 2. 使用图 10.1(a) 所示的圆形平滑域，计算线性函数 $f_1(x, y)$ 在圆心处的平滑梯度。
- 3. 对二次函数 $f_2(x, y)$ 重复第 2 项。
- 4. 对三次（三阶）函数 $f_3(x, y)$ 重复第 2 项。
- 5. 使用图 10.1(b) 所示的五边形作为平滑域，重复第 2–4 项。
- 6. 讨论所得结果。

**问题 1 的解答：** 这很简单，因为它只涉及函数的偏微分。我们在文献 [7] 中为此开发了 Python 函数 `gr.grad_f()`。以下代码片段计算了这三个函数的精确梯度。所得结果将用于与稍后获得的平滑梯度进行比较：

```python
# 函数梯度的精确解：

x, y = symbols('x, y ', real=True)
X = Matrix([x, y ])

f1 = 1*x + 2*y + 8                                    # 线性
f2 = 11*x**2 + 22*y**2 + 1*x+ 2*y + 8                 # 二次
f3 = 11*x**3 + 22*y**2 + 1*x+ 2*y + 8                 # 三次

display(Math(f" \text{{这些函数的精确梯度：}}"))
display(Math(f" \text{{(V)}}({{latex(f1)}}) = {{latex(gr.grad_f(f1, X))}}"))
display(Math(f" \text{{(V)}}({{latex(f2)}}) = {{latex(gr.grad_f(f2, X))}}"))
display(Math(f" \text{{(V)}}({{latex(f3)}}) = {{latex(gr.grad_f(f3, X))}}"))
```

这些函数的精确梯度：

$$\nabla(x + 2y + 8) = \begin{bmatrix} 1 \ 2 \end{bmatrix}$$

$$\nabla(11x^2 + x + 22y^2 + 2y + 8) = \begin{bmatrix} 22x + 1 \ 44y + 2 \end{bmatrix}$$

$$\nabla(11x^3 + x + 22y^2 + 2y + 8) = \begin{bmatrix} 33x^2 + 1 \ 44y + 2 \end{bmatrix}$$

正如预期的那样，线性函数的梯度是一个常向量函数；二次函数的梯度是一个线性向量函数，而三次函数的梯度是一个二次向量函数。

为了解决其他问题，我们在下一节提供了一个 Python 函数，该函数可以在我们的研究中多次使用。

### 10.1.2 圆形域上平滑梯度的代码

以下 Python 函数计算给定标量函数 $f(x, y)$ 在半径为 $a$ 的圆形域上的平滑梯度。代码的描述和任务列在文档字符串中：

```python
def gsm_circle(f, X, center, a):
    '''
    使用半径为 r=a 的圆形曲线计算标量函数 f 的平滑梯度。它打印出
        1 f 的梯度。
        2 f 的平滑梯度。
        3 center：圆心。
    '''
    θ = symbols('θ', real=True)            # 极角作为参数
    x, y = X                                # 解包笛卡尔坐标
    A = sp.pi*a**2                           # 圆的面积

    dicX0 = {x:center[0], y:center[1]}
    gradf = gr.grad_f(f, X).subs(dicX0)     # f 的精确梯度
    display(Math(f"\text{{f 的精确梯度 = }}{latex(gradf)}"))

    # 坐标变换，用于在闭合圆 C 上积分：
    xC = a*cos(θ) + center[0]                # xC, yC 是曲线 C 上的 x,y
    yC = a*sin(θ) + center[1]
    dicC = {x:xC, y:yC}

    fIC = f.subs(dicC)
    #display(Math(f"\text{{ 曲线积分的被积函数}}=\n24   #                                    {latex(sp.simplify(fIC))}"))
    dx = xC.diff(θ); dy = yC.diff(θ)
    Int = integrate
    s_dfdx =  (Int(fIC*dy, (θ,0,2*sp.pi))/A).simplify() #平滑后的微分
    s_dfdy = -(Int(fIC*dx, (θ,0,2*sp.pi))/A).simplify()
    s_gradf = Matrix([s_dfdx, s_dfdy])       # 平滑梯度

    display(Math(f"\text{{f 的平滑梯度}}=\n32                                    {latex(s_gradf)}"))
```

**问题 2 的解答：** 我们使用 gsm_circle() 来计算线性函数的平滑梯度：

```python
a, c = symbols('a, c', nonnegative=True)    # 圆的半径和圆心

center = Matrix([2*c, 5*c])                 # 将球心放置于此
gsm_circle(f1, X, center, a)
```

f 的精确梯度 = $\begin{bmatrix} 1 \ 2 \end{bmatrix}$

f 的平滑梯度 = $\begin{bmatrix} 1 \ 2 \end{bmatrix}$

可以发现，无论平滑域的大小和位置如何，线性函数的平滑梯度都与精确梯度相匹配。

**问题 3 的解答：** 使用相同的 Python 函数计算二次函数的平滑梯度：

```python
gsm_circle(f2, X, center, a)
```

f 的精确梯度 = $\begin{bmatrix} 44c + 1 \\ 220c + 2 \end{bmatrix}$

f 的平滑梯度 = $\begin{bmatrix} 44c + 1 \\ 220c + 2 \end{bmatrix}$

在提供的结果中，$c$ 控制圆的位置，而 $a$ 控制其大小。观察到二次函数的平滑梯度与圆的大小 $a$ 无关，但取决于中心的位置 $c$。这是合理的，因为改变位置会影响函数的梯度。然而，平滑梯度在平滑域的中心处与精确梯度保持一致。无论平滑域的大小和位置如何，这都成立，表明当采用圆形平滑域时，公式 (10.2) 对于线性和二次标量函数都能给出精确梯度。

**问题 4 的解答：** 使用相同的 Python 函数计算三阶函数的平滑梯度：

```
gsm_circle(f3, x, center, a) # one may try to replace f3 with x**5+y**5
```

f 的精确梯度 = $\begin{bmatrix} 132c^2 + 1 \\ 220c + 2 \end{bmatrix}$

f 的平滑梯度 = $\begin{bmatrix} \frac{33a^2}{4} + 132c^2 + 1 \\ 220c + 2 \end{bmatrix}$

这次，我们发现平滑梯度与精确梯度不同。平滑梯度取决于圆的半径 $a$。当我们缩小圆时，两个梯度会收敛，并在 $a = 0$ 时变得相同。这表明公式 (10.2) 是对于高于 2 阶函数的精确梯度的近似。

需要注意的是，误差对平滑域尺寸 $a$ 的依赖是二次的，这反映了函数的三阶性质。对于四阶函数，依赖可能是 $a$ 的三次方；对于五阶函数，可能是四次方，依此类推。你可以使用上面提供的代码进一步探索这一点。

此外，GSM 可以通过使用平滑域的边界积分并将平滑域的尺寸设置为零来产生精确梯度。

**问题 5 的解答：** 为了计算这些函数在多边形域上的平滑梯度，我们在下一节编写 Python 函数。这里，我们利用沿直线的曲线积分技术以及使用 `polygon_area_green()` 计算具有任意边数的多边形面积的技术。

## 10.1.3 多边形上平滑梯度的代码

以下 Python 函数计算给定标量函数 $f(x, y)$ 在仅由直线构成的一般多边形域上的平滑梯度。代码执行的任务在函数的文档字符串中有详细说明：

```python
def gsm_polygon(f, X, nodes, p_out=True):
    '''Computes the smoothed gradient of a given scalar function f
    (Sympy) over a general polygonal domain defined by its nodes.
    Example: nodes = np.array([[-1,-1], [ 1,-1], [ 1, 1], [-1, 1]]).
    return: s_gradf - smoothed gradient of f.
            gradf - exact gradient of f.
    '''
    x, y = X
    t = sp.symbols('t')                    # parameter for line integration

    #A = gr.polygon_area(nodes)            # area of the polygon, alternative
    A = gr.polygon_area_green(nodes)
    gradf = gr.grad_f(f, X).subs(dict(zip(X, np.mean(nodes, axis=0))))
    gradf = sp.simplify(gradf.expand()).evalf(6)

    # We roll the nodes back by 1, and use it to form the polygon edges.
    nodes_r1 = np.roll(nodes, -1, axis=0)
    r = nodes + t*(nodes_r1-nodes)          # parameterization with t for edges
    drdt = sp.diff(sp.Matrix(r), t)        # drdt[i,0]=dxdt; drdt[i,1]=dydt
    t_limits = (t, 0, 1)                   # Limits for t (0-1 for each edge)

    Int = sp.integrate
    s_dfdx = 0; s_dfdy = 0
    for i in range(len(nodes)):            # Line integrals over dt along each edge
        s_dfdx += Int((f*drdt[i,1]).subs({x:r[i,0], y:r[i,1]}),t_limits)
        s_dfdy += Int((f*drdt[i,0]).subs({x:r[i,0], y:r[i,1]}),t_limits)

    s_gradf = sp.simplify(sp.Matrix([s_dfdx,-s_dfdy])/A).expand()
    s_gradf = sp.nsimplify(s_gradf, tolerance=1e-9).evalf(6)
    if p_out:
        display(Math(f"\text{{Exact gradient of f at polygon center}}=\n"
                                         f"{{latex(gradf)}}"))
        display(Math(f"\text{{Smoothed gradient of f using polygon}}=\n"
                                         f"{{latex(s_gradf)}}"))
    return s_gradf, gradf
```

在为计算准备数据时，我们设计了两个多边形。第一个是正方形，一个具有四个节点（Q4）的四边形，其特点是几何对称性和四条对称线。第二个是不规则五边形，具有五个节点（P5），没有几何对称性。两个多边形的数据如下：

```python
#nodes22 = np.array([[-1,-1], [ 1,-1], [ 1, 1], [-1, 1]]) # Alternative
nodesQ4 = np.array([[-1,-1],  # node 0, quad. with 4 nodes, Q4 (square)
                    [ 1,-1],                     # node 1
                    [ 1, 1],                     # node 2
                    [-1, 1]])                    # node 3
                                            # A = 4
nodesP5 = np.array([[-1.1, -1.1],    # node 0 on Pentagon with 5 nodes
                    [ 0.4, -1.1],                    # node 1 on P5
                    [0.85,  0.3],                    # node 2 on P5
                   [-0.1,  1.3],                    # node 3 on P5
                   [-1.6,  0.3]])                   # node 4 on P5
                                           # A = 3.99
np_cntr = np.array([10, 10])          # the center of the polygon
```

为了研究平滑域大小的影响，我们为多边形引入一个特征边长，将其定义为符号变量 p。然后，我们将此变量乘以多边形的节点坐标。这种方法允许获得的梯度将 p 作为参数，反映其对平滑域大小的依赖性。代码片段如下：

```python
# smoothed gradient of the linear function:
x, y = symbols('x, y ', real=True)
p = symbols('p', real=True)    # introduce a characteristic edge length
X = Matrix([x, y ])

nodes = nodesP5*p + np_cntr     # using P5 as the smoothing domain
s_gradf, gradf = gsm_polygon(f1, X, nodes, p_out=True)
```

f 在多边形中心的精确梯度 = $\begin{bmatrix} 1.0 \\ 2.0 \end{bmatrix}$

使用多边形的 f 的平滑梯度 = $\begin{bmatrix} 1.0 \\ 2.0 \end{bmatrix}$

观察到，无论平滑域的大小和位置如何，线性函数的梯度和平滑梯度都是相同的。这一发现与使用圆形曲线获得的结果一致。

以下代码片段使用 `gsm_polygon()` 函数计算二次函数的梯度和平滑梯度：

```python
# smoothed gradient of the quadratic function using P5:

s_gradf, gradf = gsm_polygon(f2, X, nodesP5*p+np_cntr, p_out=True)
display(Math(f"\text{{Difference}}={latex((s_gradf-gradf).evalf(6))}"))
```

f 在多边形中心的精确梯度 = $\begin{bmatrix} 221.0 - 6.82p \\ 442.0 - 2.64p \end{bmatrix}$

使用多边形的 f 的平滑梯度 = $\begin{bmatrix} 221.0 - 7.45556p \\ 442.0 - 1.92982p \end{bmatrix}$

差异 = $\begin{bmatrix} -0.635556p \\ 0.710175p \end{bmatrix}$

这次，我们发现二次函数的平滑梯度和精确梯度之间存在差异。差异取决于特征边长 $p$。如果我们缩小多边形，这两个梯度会收敛，并在 $p = 0$ 时变得相同。这表明公式 (10.2) 是对于高于 1 阶函数的精确梯度的近似。我们注意到以下几点：

> 如果目标是获得一个紧密近似高于 1 阶函数精确梯度的平滑梯度，则应减小平滑域的大小。

这一发现与我们使用圆形域观察二次函数时的结果形成对比。差异是由于平滑域的不对称性造成的。为了确认这一点，我们将使用正方形平滑域 Q4 代替不规则五边形 P5，并执行相同的分析：

```python
# smoothed gradient of the quadratic function using Q4:

s_gradf, gradf = gsm_polygon(f2, X, nodesQ4*p+np_cntr, p_out=True)
display(Math(f"\text{{Difference}}={latex((s_gradf-gradf).evalf())}"))
```

f 在多边形中心的精确梯度 = $\begin{bmatrix} 221.0 \\ 442.0 \end{bmatrix}$

使用多边形的 f 的平滑梯度 = $\begin{bmatrix} 221.0 \\ 442.0 \end{bmatrix}$

差值 = \begin{bmatrix} 0 \\ 0 \end{bmatrix}

正如预期，我们发现差值为零。

现在让我们继续处理三次（三阶）函数：

```python
# 使用 Q4 计算三阶函数的平滑梯度：
s_gradf, gradf = gsm_polygon(f3, X, nodesQ4*p+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_gradf-gradf).evalf())}"))
```

函数 f 在多边形中心的精确梯度 = \begin{bmatrix} 3301.0 \\ 442.0 \end{bmatrix}

使用多边形计算的 f 的平滑梯度 = \begin{bmatrix} 11.0p^2 + 3301.0 \\ 442.0 \end{bmatrix}

差值 = \begin{bmatrix} 11.0p^2 \\ 0 \end{bmatrix}

这次，我们发现平滑梯度与精确梯度之间存在差异，因为该函数是三阶的。无论使用何种类型的平滑域（圆形、Q4 或 P5），总会存在一些误差。如果我们缩小多边形，当 $p = 0$ 时，这两个梯度会收敛并变得相同。这再次表明，公式 (10.2) 可作为高于一阶函数精确梯度的近似。

当然，我们可以通过减小平滑域的尺寸来减小差异。让我们确认这一点：

```python
# 使用 P5 计算三阶函数的平滑梯度，尺寸缩小 10 倍：
s_gradf, gradf = gsm_polygon(f3, X, nodesP5*p/10+np_cntr, p_out=True)
Difference = (s_gradf-gradf).simplify().evalf(6)
display(Math(f" \text{{Difference}}={latex(Difference)}"))
```

函数 f 在多边形中心的精确梯度 = \begin{bmatrix} 0.031713p^2 - 20.46p + 3301.0 \\ 442.0 - 0.264p \end{bmatrix}

使用多边形计算的 f 的平滑梯度 = \begin{bmatrix} 0.142761p^2 - 22.3667p + 3301.0 \\ 442.0 - 0.192982p \end{bmatrix}

差值 = \begin{bmatrix} p(0.111048p - 1.90667) \\ 0.0710175p \end{bmatrix}

正如预期，即使使用 P5 平滑域，差异也减小了。如果我们进一步减小多边形的尺寸，差异会变得更小，最终在 $p = 0$ 时为零。

需要注意的是，当使用圆形平滑域时，能够进行解析积分的函数类型相当有限。例如，如果我们使用正弦或余弦函数，`gsm_circle()` 函数可能无法得出解。在这种情况下，应改用 `gsm_polygon()` 函数。

让我们考虑两个例子：一个使用大的 P5 多边形，另一个使用缩小 10 倍的 P5 多边形，来计算一个结合了多项式和正弦分量的函数的平滑梯度：

```python
f = y*sin(x) + x*cos(y)
s_gradf, gradf = gsm_polygon(f, X, nodesP5+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_gradf-gradf).evalf())}"))
```

函数 f 在多边形中心的精确梯度 = $\begin{bmatrix} -10.4626 \\ 4.51241 \end{bmatrix}$

使用多边形计算的 f 的平滑梯度 = $\begin{bmatrix} -8.94207 \\ 3.93274 \end{bmatrix}$

差值 = $\begin{bmatrix} 1.52055168151855 \\ -0.579667568206787 \end{bmatrix}$

我们再次观察到一些差异。让我们缩小平滑域的尺寸：

```python
f = y*sin(x) + x*cos(y)
s_gradf, gradf = gsm_polygon(f, X, nodesP5/10+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_gradf-gradf).evalf())}"))
```

函数 f 在多边形中心的精确梯度 = $\begin{bmatrix} -9.39249 \\ 4.85531 \end{bmatrix}$

使用多边形计算的 f 的平滑梯度 = $\begin{bmatrix} -9.39281 \\ 4.86182 \end{bmatrix}$

差值 = $\begin{bmatrix} -0.000318527221679688 \\ 0.00651168823242188 \end{bmatrix}$

我们发现差异显著减小了。

**问题 6 的解答：** 我们现在可以将本案例研究的结果总结如下：

1.  对于线性标量函数，公式 (10.2) 在所使用的平滑域中心产生精确梯度。无论平滑域的形状、大小或位置如何，这都成立。
2.  对于某些二次标量函数，当平滑域具有特定的对称性时，公式 (10.2) 能产生精确梯度。
3.  通常，公式 (10.2) 为高于一阶的函数或非多项式类型的函数提供近似梯度。这种近似的精度取决于平滑域的形状和大小。要提高精度，应减小平滑域的尺寸。
4.  GSM 直接利用函数值来计算梯度，从而避免了微分。因此，它非常稳定且鲁棒。

此外，我们注意到公式 (10.2) 为 GSM 提供了理论基础。它提供了一种近似函数梯度（导数）的有效方法，是对文献 [5, 7] 中讨论的函数近似技术的有益补充。

梯度平滑技术已被应用于广泛的问题。在大多数实际应用中，多边形平滑域更为常用。这种偏好源于域离散化，它生成网格，导致平滑域形成具有任意边数的多边形形状。

## 10.2 向量场平滑旋度的计算

GSM 也可以扩展到计算向量场的平滑旋度。在这种情况下，对于二维情况，结果将是一个标量。考虑一个向量场 $\mathbf{F} = [F_x \ F_y]^\top$。利用格林环量定理，我们有

$$\underbrace{\frac{1}{A} \iint_{\mathcal{D}} \left( \frac{\partial F_y}{\partial x} - \frac{\partial F_x}{\partial y} \right) \mathrm{d}x \, \mathrm{d}y}_{\text{在 } \mathcal{D} \text{ 上的平滑旋度}, \overline{\text{curl}}\mathbf{F}} = \frac{1}{A} \oint_{\mathcal{C}} (F_x \, \mathrm{d}x + F_y \, \mathrm{d}y) \qquad (10.4)$$

其中 $A$ 是域 $\mathcal{D}$ 的面积。公式 (10.4) 也可以表示为

$$\overline{\text{curl}}\mathbf{F} = \frac{1}{A} \oint_{\mathcal{C}} (F_x \, \mathrm{d}x + F_y \, \mathrm{d}y) = \frac{1}{A} \oint_{\mathcal{C}} \mathbf{F} \, \mathrm{d}\mathbf{r} \qquad (10.5)$$

这里，$\overline{\text{curl}}\mathbf{F}$ 被称为向量 $\mathbf{F}$ 在平滑域 $\mathcal{D}$ 上（关于 $z$ 轴）在 $(x, y)$ 平面内的平滑旋度。

值得注意的是，平滑旋度仅通过曲线积分（而非微分）使用向量 $\mathbf{F}$ 中分量函数的值来计算。公式 (10.5) 中的曲线 $\mathcal{C}$ 可以取任何形状，并位于域内的任何位置。对 $\mathcal{C}$ 的唯一要求是它必须至少是分段光滑的，并且包围域 $\mathcal{D}$。

### 10.2.1 案例研究：向量场的平滑旋度

考虑在二维空间中定义的具有多项式分量的向量函数：

$$\mathbf{s}_z = [-y \ x]^\top; \quad \text{自旋场}$$
$$\mathbf{F}_2 = \begin{bmatrix} -y^2 \\ x^2 \end{bmatrix}; \quad \text{二次} \tag{10.6}$$
$$\mathbf{F}_3 = \begin{bmatrix} -y^3 \\ x^3 \end{bmatrix}; \quad \text{三阶}$$

这些函数的旋度可以通过微分轻松计算。然而，我们的目标是在不使用微分的情况下计算它们的平滑旋度。我们将考虑两种不同的平滑域：如图 10.1(a) 所示的圆形，以及如图 10.1(b) 所示的多边形。

本研究的任务如下：

1.  计算这些向量函数的精确旋度。
2.  使用图 10.1(a) 所示的圆形平滑域，计算线性函数 $\mathbf{s}_z(x, y)$ 在圆心处的平滑旋度。
3.  对二次向量函数 $\mathbf{F}_2(x, y)$ 重复第 2 项。
4.  对三次（三阶）向量函数 $\mathbf{F}_3(x, y)$ 重复第 2 项。
5.  使用图 10.1(b) 所示的五边形作为平滑域，重复第 2-4 项。
6.  讨论所得结果。

**问题 1 的解答：** 这很简单，因为它只涉及函数的偏微分。我们将使用 Python 函数 `gr.curl_vf()` 来完成此目的。以下代码片段生成答案：

```python
# 向量函数旋度的精确解：
x, y = symbols('x, y ', real=True)
X = sp.Matrix([x, y])

sz = sp.Matrix([-y, x])  # 线性，自旋场
F2 = sp.Matrix([-y**2, x**2])  # 二次
F3 = sp.Matrix([-y**3, x**3])  # 三阶

display(Math(f"\text{{这些场的精确旋度：}}"))
display(Math(f"\text{{curl}}({latex(sz)})={latex(gr.curl_vf(sz, X))};\ \; \; \text{{curl}}({latex(F2)})={latex(gr.curl_vf(F2, X))};\ \; \; \text{{curl}}({latex(F3)})={latex(gr.curl_vf(F3, X))}"))
```

这些场的精确旋度：
$$\text{curl}\left(\begin{bmatrix}-y\\x\end{bmatrix}\right) = 2; \quad \text{curl}\left(\begin{bmatrix}-y^2\\x^2\end{bmatrix}\right) = 2x+2y; \quad \text{curl}\left(\begin{bmatrix}-y^3\\x^3\end{bmatrix}\right) = 3x^2+3y^2$$

正如预期，线性向量函数的旋度是常数函数，二次向量函数的旋度是线性函数，而三阶向量函数的旋度是二次函数。

为了回答其他问题，我们在下一节编写了Python函数，以便在我们的研究中多次使用。

## 10.2.2 圆形区域上的平滑旋度计算代码

以下Python函数计算给定向量函数在半径为 $a$ 的圆形区域上的平滑旋度。代码的描述和任务列在文档字符串中：

```python
def csm_circle(vf, X, center, a, p_out=True):
    '''Compute the smoothed curl of a 2D vector function vf using a
    circular curve with radius of r=a. It prints out
    1 The curl of f.
    2 Smoothed curl of f.
    3 center: the center of the circle (controls the location of it)
    return: s_curlf, curlf - smoothed curl, exact curl of vf.
    '''
    θ = symbols('θ', real=True)          # polar angle as the parameter
    x, y = X                             # unpack the Cartesian coordinates
    A = sp.pi*a**2                       # area of the circle

    dicX0 = {x:center[0], y:center[1]}
    curlf = gr.curl_vf(vf, X).subs(dicX0) # exact curl of vf

    # Coordinate transformation, for integral over the closed circle C:
    xC = a*cos(θ) + center[0]            # xC, yC are x,y on curve C
    yC = a*sin(θ) + center[1]
    dicC = {x:xC, y:yC}

    fIC = vf.subs(dicC)
    #display(Math(f"\text{{ Integrand of the curve integral}}=\n    #             {latex(sp.simplify(fIC))}"))
    dr = sp.Matrix([xC.diff(θ), yC.diff(θ)])

    # Compute the smoothed curl:
    s_curlf=(sp.integrate(fIC.dot(dr),(θ,0,2*sp.pi))/A).simplify()

    if p_out:                            # print out the results
        display(Math(f" \text{{Exact curl of vf = }}{latex(curlf)}"))
        display(Math(f"\text{{Smoothed curl of vf}}={latex(s_curlf)}"))

    return s_curlf, curlf
```

**问题2的解答：** 我们使用 `csm_circle()` 来计算线性向量函数（旋转场）的平滑旋度：

```python
a, c = symbols('a, c', nonnegative=True)    # circle radius and center

center = Matrix([2*c, 5*c])    # place the center of the sphere here
s_curlf, curlf = csm_circle(sz, X, center, a, p_out=True)
```

精确旋度 vf = 2

平滑旋度 vf = 2

我们发现，线性向量函数的平滑旋度与精确旋度相同。

**问题3的解答：** 使用相同的Python函数计算二次向量函数的平滑旋度：

```python
s_curlf, curlf = csm_circle(F2, X, center, a, p_out=True)
```

精确旋度 vf = 14c

平滑旋度 vf = 14c

我们发现，二次向量函数的平滑旋度再次与精确旋度相同。无论平滑区域的大小和位置如何，这都成立，这意味着公式 (10.5) 使用圆形平滑区域对线性和二次向量函数都能产生精确的旋度。

**问题4的解答：** 使用相同的Python函数计算三阶向量函数的平滑旋度：

```python
s_curlf, curlf = csm_circle(F3, X, center, a, p_out=True)
display(Math(f"\text{{Difference}}={latex((s_curlf-curlf))}"))
```

精确旋度 vf = 87c²

平滑旋度 vf = $\frac{3a^2}{2} + 87c^2$

差值 = $\frac{3a^2}{2}$

这次，我们发现平滑旋度与精确旋度不同。平滑旋度依赖于圆的半径 a（呈二次关系）。如果我们缩小圆，差值会变小，当 a = 0 时差值为零。这意味着公式 (10.5) 对于分量函数为高于2阶多项式的向量函数，是精确旋度的一个近似。我们注意到以下几点：

> 如果目的是获得一个接近精确旋度的平滑旋度（针对分量函数为高于2阶多项式的向量函数），我们应当减小平滑区域。

**问题5的解答：** 为了计算这些向量函数在五边形区域上的平滑旋度，我们在下一节编写了Python函数。

## 10.2.3 多边形区域上的平滑旋度计算代码

以下Python函数计算给定向量函数在仅由直线构成的一般多边形区域上的平滑旋度。代码执行的任务列在代码的文档字符串中：

```python
def csm_polygon(vf, X, nodes, p_out=True):
    '''Computes the smoothed curl of a given scalar function f in 2D
    over a general polygonal domain, defined by its nodes.
    return: s_curlf, curlf -  smoothed curl, exact curl of vf.
    '''
    x, y = X
    t = sp.symbols('t')                    # parameter for line integration

    #A = gr.polygon_area(nodes)            # area of the polygon, alternative
    A = gr.polygon_area_green(nodes)
    curlf = gr.curl_vf(vf, X).subs(dict(zip(X, np.mean(nodes, axis=0))))

    # We roll the nodes back by 1, and use it to form the polygon edges.
    nodes_r1 = np.roll(nodes, -1, axis=0)
    r = nodes + t*(nodes_r1-nodes)          # parameterizaton with t for edges
    drdt = sp.diff(sp.Matrix(r), t)        # drdt[i,0]=dxdt; drdt[i,1]=dydt
    t_ab = (t, 0, 1)                       # limits for t (0-1 for each edge)

    Int = sp.integrate; s_curlf = 0
    for i in range(len(nodes)):            # Line integrals over dt along each edge
        s_curlf += Int(vf.dot(drdt[i,:]).subs({x:r[i,0],y:r[i,1]}),t_ab)

    s_curlf = sp.simplify(s_curlf/A)
    if p_out:
        display(Math(f"\text{{Exact curl of vf = }}{latex(curlf)}"))
        display(Math(f"\text{{Smoothed curl of vf}}=\n{latex(s_curlf)}"))
    return s_curlf, curlf
```

在接下来的研究中，我们使用前一个案例研究中的两个多边形：一个是正方形 Q4，另一个是不规则五边形 P5。这些平滑区域的数据与之前相同：

```python
# smoothed curl of the linear vector funciton:

x, y = symbols('x, y ', real=True)
X = Matrix([x, y ])

s_curlf, curlf = csm_polygon(sz, X, nodesP5+np_cntr, p_out=True)
```

精确旋度 vf = 2
平滑旋度 vf = 2.0

我们发现，线性向量函数的旋度和平滑旋度是相同的，这与使用圆形区域得到的结果一致。

以下代码片段使用 `csm_polygon()` 计算二次向量函数的平滑旋度：

```python
# smoothed curl of the quadratic funciton using P5:

s_curlf, curlf = csm_polygon(F2, X, nodesP5+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

精确旋度 vf = 39.26
平滑旋度 vf = 39.2345029239767
差值 = -0.0254970760233348

这次，我们发现二次向量函数的平滑旋度和精确旋度之间存在差异，这与使用圆形区域得到的结果形成对比。这些差异是由于平滑区域的对称性造成的。为了确认这一点，我们使用正方形平滑区域 Q4 代替 P5，并再次执行相同的分析：

```python
# smoothed gradient of the quadratic funciton using Q4:

s_curlf, curlf = csm_polygon(F2, X, nodesQ4+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

精确旋度 vf = 40.0
平滑旋度 vf = 40.0
差值 = 0

正如预期，我们发现差值为零。

让我们继续处理三阶向量函数：

```python
# smoothed curl of the cubic (third-order) vector funciton using Q4:

s_curlf, curlf = csm_polygon(F3, X, nodesQ4+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

精确旋度 vf = 600.0
平滑旋度 vf = 602.0
差值 = 2.0

我们发现平滑旋度与精确旋度之间存在差异，因为该函数是三阶的。无论使用何种类型的平滑域（圆形、Q4或P5），都会存在一些误差。在这种情况下，我们可以通过减小平滑域的尺寸来减小差异。让我们来验证这一点：

```python
# 使用P5平滑域计算三阶向量函数的平滑旋度，尺寸缩小10倍：
s_curlf, curlf = csm_polygon(F3, X, nodesP5/10+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

vf的精确旋度 = 597.782991

vf的平滑旋度 = 597.726481798202

差异 = −0.0565092017982352

正如预期的那样，即使使用P5平滑域，差异也显著减小了。

请注意，当使用圆形平滑域时，可以积分的函数范围相当有限。对于更复杂的函数，应使用`gsm_polygon()`函数。让我们来看两个例子：一个使用大的P5，另一个使用缩小10倍的P5，来计算一个由多项式和正弦分量复合而成的函数的平滑旋度：

```python
F = sp.Matrix([y*sin(x), x*cos(y)])
s_curlf, curlf = csm_polygon(F, X, nodesP5+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

vf的精确旋度 = −0.60805978869881

vf的平滑旋度 = −0.526658859514634

差异 = 0.0814009291841759

```python
# 平滑域尺寸缩小10倍：
s_curlf, curlf = csm_polygon(F, X, nodesP5/10+np_cntr, p_out=True)
display(Math(f" \text{{Difference}}={latex((s_curlf-curlf).evalf())}"))
```

vf的精确旋度 = −0.324567854707539

vf的平滑旋度 = −0.325594499919807

差异 = −0.00102664521226764

**问题6的解答：** 我们现在可以将本案例研究的结果总结如下：

1.  公式(10.5)在平滑域的中心处，对于线性向量函数能产生精确的旋度。无论平滑域的形状、大小或位置如何，这一点都成立。
2.  公式(10.5)对于线性或非多项式类型之外的函数，会产生近似的旋度。近似的精度取决于所使用的平滑域的形状和大小。为了提高精度，应减小平滑域的尺寸。

我们还注意到，公式(10.5)为旋度平滑方法提供了理论基础。它为近似计算向量函数的旋度提供了一种有效的方法。

在大多数涉及域离散化的实际应用中，多边形平滑域是首选。

平滑技术也可用于近似计算向量函数的散度。读者可以基于公式(8.10)或公式(8.11)，通过修改`csm_circle()`和`csm_polygon()`函数来计算向量函数的平滑散度，这是一个很好的练习。

## 10.3 三维平滑梯度的计算

考虑一个体积为$V$的三维平滑域$\mathcal{D}$。在平滑域内令$W = \frac{1}{V}$，这导致$\nabla W = \mathbf{0}$。梯度积分公式(8.24)变为

$$\begin{bmatrix} \overline{\frac{\partial v}{\partial x}} \\ \overline{\frac{\partial v}{\partial y}} \\ \overline{\frac{\partial v}{\partial z}} \end{bmatrix} \equiv \underbrace{\frac{1}{V} \iiint_{\mathcal{D}} (\nabla v) \, \mathrm{d}V}_{\text{包含平滑偏导数的向量}} = \frac{1}{V} \oint_{\mathcal{S}} v \mathbf{n} \, \mathrm{d}S \quad (10.7)$$

上述方程中间的项是域$\mathcal{D}$上的平均梯度$\nabla v$或平滑梯度。它包含三个平滑导数。为了计算它们，我们使用右侧的面积分。

因此，平滑梯度或导数可以显式地写为

$$\begin{bmatrix} \overline{\frac{\partial v}{\partial x}} \\ \overline{\frac{\partial v}{\partial y}} \\ \overline{\frac{\partial v}{\partial z}} \end{bmatrix} = \begin{bmatrix} \frac{1}{V} \oint_{\mathcal{S}} v n_x \, \mathrm{d}S \\ \frac{1}{V} \oint_{\mathcal{S}} v n_y \, \mathrm{d}S \\ \frac{1}{V} \oint_{\mathcal{S}} v n_z \, \mathrm{d}S \end{bmatrix} \quad (10.8)$$

其中$n_x, n_y, n_z$是表面$\mathcal{S}$上点$(x, y, z)$处的外向单位法向量的分量。通常，所有这些都是坐标的函数。

可以看出，函数$v$的平滑偏导数可以仅使用函数$v$在边界表面上的值来计算。这是对前面讨论的二维情况的扩展。公式(10.8)中的表面$S$可以具有任意形状和大小，但需要至少是分段光滑的。

### 10.3.1 案例研究：函数的平滑梯度

考虑定义在三维空间中的标量函数：

$$
\begin{aligned}
f_1(x, y, z) &= x + 2y + 3z + 8; \quad \text{线性} \\
f_2(x, y, z) &= 11x^2 + 22y^2 + 33z^2 + x + 2y + 3z + 8; \quad \text{二次} \\
f_3(x, y, z) &= 11x^3 + 22y^3 + 33z^3 + x + 2y + 3z + 8; \quad \text{三阶} \\
f_{np}(x, y, z) &= y \sin(x) + z \cos(y); \quad \text{非多项式}
\end{aligned}
$$

这些函数的梯度可以通过微分轻松计算。然而，我们希望在不使用微分的情况下计算它们的平滑梯度。我们考虑两种不同的平滑域：图10.2(a)所示的球体和图10.2(b)所示的长方体或盒子。

本研究的任务如下：

1.  计算这些函数梯度的精确解。
2.  使用图10.2(a)所示的球形平滑域，计算$f_1(x, y, z)$在球心处的平滑梯度。
3.  重复第2项，但针对函数$f_2(x, y, z)$。
4.  重复第2项，但针对函数$f_3(x, y, z)$。
5.  重复第2-4项，但使用图10.2(b)所示的长方体作为平滑域。
6.  重复第5项，但针对函数$f_{np}(x, y, z)$。
7.  讨论所得结果。

![](img/8b8f943276b1bc59714398e29e4a5e06_276_0.png)

**问题1的解答：** 这很简单，因为它只涉及函数的偏微分。我们使用以下代码片段来生成答案：

```python
# 函数梯度的精确解：
x, y, z = symbols('x, y, z', real=True)
X = Matrix([x, y, z])

f1 = 1*x + 2*y + 3*z + 8                     # 线性
f2 = 11*x**2 + 22*y**2 + 33*z**2 + 1*x+ 2*y + 3*z + 8   # 二次
f3 = 11*x**3 + 22*y**3 + 33*z**3 + 1*x+ 2*y + 3*z + 8   # 三阶
fnp = y*sin(x) + z*cos(y)                     # 非多项式

display(Math(f" \text{{这些函数的精确梯度：}}"))
display(Math(f" \text{{(∇)}}({{latex(f1)}}) = {{latex(gr.grad_f(f1, X))}}"))
display(Math(f" \text{{(∇)}}({{latex(f2)}}) = {{latex(gr.grad_f(f2, X))}}"))
display(Math(f" \text{{(∇)}}({{latex(f3)}}) = {{latex(gr.grad_f(f3, X))}}"))
display(Math(f" \text{{(∇)}}({{latex(fnp)}})= {{latex(gr.grad_f(f3, X))}}"))
```

这些函数的精确梯度：

$$\nabla(x + 2y + 3z + 8) = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}$$

$$\nabla(11x^2 + x + 22y^2 + 2y + 33z^2 + 3z + 8) = \begin{bmatrix} 22x + 1 \\ 44y + 2 \\ 66z + 3 \end{bmatrix}$$

$$\nabla(11x^3 + x + 22y^3 + 2y + 33z^3 + 3z + 8) = \begin{bmatrix} 33x^2 + 1 \\ 66y^2 + 2 \\ 99z^2 + 3 \end{bmatrix}$$

$$\nabla(y \sin(x) + z \cos(y)) = \begin{bmatrix} y \cos(x) \\ \sin(x) - z \sin(y) \\ \cos(y) \end{bmatrix}$$

为了回答剩余的问题，我们在下一节编写Python函数。

### 10.3.2 球体上平滑梯度的代码

以下Python函数计算给定标量函数$f(x, y, z)$在半径为$a$的球形域上的平滑梯度。代码的任务在文档字符串中列出：

```python
def gsm_sphere(f, X, a, center, p_int=True):
    '''使用半径为a的球面计算标量函数f的平滑梯度。它打印输出：
    1 f的梯度。
    2 f的平滑梯度。
    center: 球心。
    p_int: 控制打印输出。
    返回：s_gradf - f的平滑梯度
           gradf - f的梯度
    '''
    r = sp.symbols('r', nonnegative=True)  # 径向坐标，球坐标
    θ, φ = symbols('θ, φ', real=True)
    x, y, z = X

    # 在封闭球体上的积分：
    x_ = r*sin(θ)*cos(φ) # x_, y_, 和 z_ 是球面上的x,y,z
    y_ = r*sin(θ)*sin(φ)
    z_ = r*cos(θ)
    dic = {x:x_, y:y_, z:z_}

    #V_ball = 4*sp.pi*a**3/3 # 半径为a的球体体积；用于检查
    # 在半径为r=a的球体上的体积分：
    fID = r**2 *sin(θ)        # 用于计算体积的单位函数
    Int = sp.integrate; pi = sp.pi
    V_ball = Int(Int(Int(fID,(r,0,a)),(θ,0,pi)),(φ,0,2*pi)).simplify()

    dicX0 = {x:center[0], y:center[1], z:center[2]}
    gradf = gr.grad_f(f, X).subs(dicX0)

    n = X.subs(dic)/a    # S上的法向量n：在球面上n = 1/r
    dicX = {x:x_+center[0], y:y_+center[1], z:z_+center[2]}
    f_shift = f.subs(dicX)
    fSI = sp.simplify((f_shift*n*r**2*sin(θ)).subs(dic).subs(r,a))

    s_gradf = (Int(Int(fSI,(φ,0,2*pi)),(θ,0,pi))/V_ball).simplify()

    if p_int:                          # 打印输出结果
        display(Math(f" \text{{f的梯度 = }}{latex(gradf.T)}"))
        display(Math(f" \text{{f的平滑梯度}}=\n            {latex(s_gradf.T)}"))
    return s_gradf, gradf
```

**问题2的解答：** 使用Python函数`gsm_sphere()`计算线性函数的梯度和平滑梯度：

```python
x, y, z = symbols('x, y, z', real=True)
a = symbols('a', nonnegative=True)        # 球体半径
X = Matrix([x, y, z])

center = Matrix([2*a, 5*a, 3*a])  # 将球心放置在此处
s_gradf, gradf = gsm_sphere(f1, X, a, center, p_int=True)
```

## 问题5的解答：为了计算这些函数在长方体域上的平滑梯度，我们在下一节编写Python函数。

## 10.3.3 长方体域上的平滑梯度代码

以下Python函数计算给定标量函数 $f(x, y, z)$ 在长方体域上的平滑梯度。代码执行的任务在代码的文档字符串中列出。它将在我们的研究中被多次使用：

```python
def gsm_brick(f, X, node_000, node_abc, p_int=True):
    '''Compute the smoothed gradient of a scalar function f using the
    six surfaces of a brick defined by:
        node_000: the node at back, left, bottom of the brick
        node_abc: the node at front, right, top of the brick
    It prints out:
        1 The gradient of f at the center of the brick.
        2 Smoothed gradient of f.
        p_int: controls printing outs.
        return: s_gradf - smoothed gradient of f.
               gradf - gradient of f.
    '''
    x, y, z = X
    x1, y1, z1 = node_000           # node at back, left, bottom
    x2, y2, z2 = node_abc           # node at front, right, top

    gradf = gr.grad_f(f, X).subs({x:(x1+x2)/2,y:(y1+y2)/2,z:(z1+z2)/2})

    V_brick = (x2-x1)*(y2-y1)*(z2-z1)           # Brick volume

    Int = sp.integrate                            # Face at x = x1
    I1 = Int(Int(f.subs(x,x1)*sp.Matrix([-1,0,0]), (y,y1,y2)),(z,z1,z2))
    # Face at x = x2
    I2 = Int(Int(f.subs(x,x2)*sp.Matrix([1, 0,0]), (y,y1,y2)),(z,z1,z2))
    # Face at y = y1
    I3 = Int(Int(f.subs(y,y1)*sp.Matrix([0,-1,0]), (x,x1,x2)),(z,z1,z2))
    # Face at y = y2
    I4 = Int(Int(f.subs(y,y2)*sp.Matrix([0, 1,0]), (x,x1,x2)),(z,z1,z2))
    # Face at z = z1
    I5 = Int(Int(f.subs(z,z1)*sp.Matrix([0,0,-1]), (x,x1,x2)),(y,y1,y2))
    # Face at z = z2
    I6 = Int(Int(f.subs(z,z2)*sp.Matrix([0,0, 1]), (x,x1,x2)),(y,y1,y2))

    # Sum all Is to get the total surface integral:
    s_gradf = ((I1 + I2 + I3 + I4 + I5 + I6)/V_brick).simplify()

    if p_int:                                      # print out the results
        display(Math(f" \text{{Gradient of f = }}{latex(gradf.T)}"))
        display(Math(f" \text{{Smoothed gradient of f}}=\n                    {latex(s_gradf.T)}"))
    return s_gradf, gradf
```

## 问题6的解答：以下代码片段使用Python函数 `gsm_brick()` 计算线性函数的梯度和平滑梯度：

```python
# smoothed gradient of the linear function:
a, b, c = symbols('a, b, c', nonnegative=True) # Control the brick size

node_0 = np.array([-a,-b,-c]) # node at back, left, bottom
node_1 = np.array([ a, b, c]) # node at front, right, top
cntr = np.array([10, 10, 10]) # brick center, controls the location

s_gradf, gradf = gsm_brick(f1, X, node_0+cntr, node_1+cntr, p_int=True)
```

Gradient of f = [1 2 3]
Smoothed gradient of f = [1 2 3]

可以发现，无论平滑域的大小和位置如何，线性函数的梯度和平滑梯度都是相同的。这与之前使用球形域的情况一致。

以下代码片段使用 `gsm_brick()` 计算二次函数的平滑梯度：

```python
# smoothed gradient of the quadratic function:
s_gradf, gradf = gsm_brick(f2, X, node_0+cntr, node_1+cntr, p_int=True)
```

Gradient of f = [221 442 663]
Smoothed gradient of f = [221 442 663]

结果仍然相同。这是由于使用了对称的平滑域。

让我们看看三阶函数的情况：

```python
# smoothed gradient of the third-order function:
s_gradf, gradf = gsm_brick(f3, X, node_0+cntr, node_1+cntr, p_int=True)
display(Math(f" \text{{Difference}}={latex((s_gradf-gradf).T)}"))
```

Gradient of f = [3301 6602 9903]
Smoothed gradient of f = [11a^2 + 3301 22b^2 + 6602 33c^2 + 9903]
Difference = [11a^2 22b^2 33c^2]

这次出现了差异。然而，这些差异取决于长方体的大小（也是二次关系）。如果我们减小长方体的大小，差异就会减小。如果 a = b = c = 0，差异将为零。因此，一般来说，平滑梯度的精度取决于所使用的平滑域的大小。

使用球形平滑域时，可以积分的函数类型有限（除非我们采用数值积分）。对于更复杂的函数，应使用 `gsm_brick()` 函数。

让我们看一个由多项式和正弦项组成的复合函数的例子：

```python
fnp = y*sin(x) + z*cos(y)  # nonpolynomial

s_gradf, gradf = gsm_brick(fnp, X, node_0+cntr, node_1+cntr, p_int=True)
display(Math(f"\text{{Difference}}={latex((s_gradf-gradf))}"))
```

Gradient of f = $[10\cos(10) \quad -9\sin(10) \quad \cos(10)]$

Smoothed gradient of f

$= \left[ \frac{10\sin(a)\cos(10)}{a} \quad \frac{(-10a\sin(b)+b\sin(a))\sin(10)}{ab} \quad \frac{\sin(b)\cos(10)}{b} \right]$

Difference = $\left[ \begin{array}{c} -10\cos(10) + \frac{10\sin(a)\cos(10)}{a} \\ 9\sin(10) + \frac{(-10a\sin(b)+b\sin(a))\sin(10)}{ab} \\ -\cos(10) + \frac{\sin(b)\cos(10)}{b} \end{array} \right]$

在这种情况下，结果相当复杂，但我们可以如下检查它们是否正确。首先，检查当长方体大小趋近于零时的平滑梯度：

```python
[sp.limit(sgf.subs({b:a, c:a}), a, 0) for sgf in s_gradf]
```

$[10\cos(10), \quad -9\sin(10), \quad \cos(10)]$

观察到在极限情况下它与精确梯度匹配。我们也可以使用一个大的长方体来计算差异：

```python
(s_gradf-gradf).subs({a:1, b:1, c:1}).evalf()
```

$\left[ \begin{array}{c} 1.33017183180222 \\ -0.776188178577053 \\ 0.133017183180222 \end{array} \right]$

差异如预期的那样相当大。让我们减小长方体的大小：

```python
(s_gradf-gradf).subs({a:0.01, b:0.01, c:0.01}).evalf()
```

$$\begin{bmatrix} 0.000139844555621405 \\ -8.16027586187979 \cdot 10^{-5} \\ 1.39844555621591 \cdot 10^{-5} \end{bmatrix}$$

差异显著减小。

## 问题7的解答：我们现在将本案例研究的发现总结如下：

1. 方程 (10.8) 在平滑域的中心为线性标量函数产生精确的梯度。无论平滑域的形状、大小和位置如何，这都成立。
2. 方程 (10.8) 为线性以外的多项式函数或非多项式函数产生近似梯度。近似的精度取决于平滑域的形状和大小。为了提高精度，应减小平滑域的大小。当域的大小趋近于零时，平滑梯度趋近于精确梯度。
3. GSM直接使用函数值来计算梯度，避免了微分。因此，对于不规则网格，它非常稳定和鲁棒。

我们还要提到，方程 (10.8) 为三维GSM提供了理论基础。它提供了一种有效的方法来近似函数的梯度（导数）。

## 10.4 结束语

本章研究了基于高斯公式的GSM。我们以以下评论结束本章：

- GSM通过边界积分然后让域的大小趋近于零，在不进行微分的情况下产生函数的精确偏导数。
- 使用不同类型的平滑域，详细介绍了带有Python代码的梯度和平滑技术。
- GSM是在小平滑域内近似函数偏导数而不必诉诸微分的宝贵工具。

它是对参考文献 [5, 7] 中讨论的函数近似的重要补充。

梯度平滑技术已应用于三维域中的广泛问题，包括传热 [1,2]、声学 [1,2]、流体流动 [8] 和固体力学 [1–3]。在大多数实际应用中，多面体平滑域更为常用。

借助梯度平滑方法，我们可以轻松近似高阶偏导数。我们只需将低阶偏导数视为给定函数即可。

既然我们已经拥有了近似未知函数的强大工具（在前一章及参考文献 [5, 7] 中讨论），以及本章讨论的近似函数导数的强大工具，再结合前一章讨论的高斯公式及其扩展，我们就拥有了一个构建现代计算方法的强大框架，例如光滑有限元法 [2] 和光滑点插值法 [9]。

## 参考文献

- [1] G.R. Liu, *Mesh Free Methods: Moving Beyond the Finite Element Method*, Taylor and Francis Group, New York, 2010.
- [2] G.R. Liu and T.T. Nguyen, *Smoothed Finite Element Methods*, Taylor and Francis Group, New York, 2010.
- [3] G.R. Liu and Y. Gu, *An Introduction to Meshfree Methods and Their Programming*, The Netherlands, 2005.
- [4] G. Strang, *Calculus*, Wellesley-Cambridge Press, Massachusetts, 1991.
- [5] G.R. Liu, *Numbers and Functions: Theory, Formulation, and Python Codes*, World Scientific, New Jersey, 2024.
- [6] G.R. Liu, *Mechanics of Materials: Formulations and Solutions with Python*, World Scientific, New Jersey, 2024.
- [7] G.R. Liu, *Calculus: A Practical Course with Python*, World Scientific, New Jersey, 2025.
- [8] G.R. Liu and Zirui Mao, *Gradient Smoothing Methods with Programming: Applications to Fluids and Landslides*, World Scientific, New Jersey, 2023.
- [9] G.R. Liu and Gui-Yong, Zhang, *Smoothed point interpolation methods: G space theory and weakened weak forms*, World Scientific, New Jersey, 2013.

## 索引

**A**
- 解析函数, 218-219
- 角速度, 22
- 近似高阶偏导数, 270
- 近似散度, 189
- 近似偏导数, 243, 269
- 未知函数的近似, 189
- 任意向量场, 42, 171
- 面积计算, 107
- 多边形面积, 109
- 椭圆面积, 108
- 闭合曲面积分, 151
- 用于 CDF 的复函数, 218
- 复调和基函数, 227
- 复势函数, 228
- 凹域, 98
- 从凹到凸, 98
- 无散条件, 135
- 锥面, 144
- 守恒律, 151
- 质量守恒定律, 115
- 总能量守恒, 74
- 守恒测试, 176
- 保守且无散 (CDF), 207
- 保守场, 56-57, 113, 175
- 保守力场, 91
- 保守位置场, 59
- 保守、无旋且无散, 241
- 构造 CDF 场, 224
- 构造无散场, 131
- 连续可微, 57, 113, 125
- 连续可微流函数, 127
- 凸域, 96
- 凸子域, 98
- 叉积, 16, 22, 139
- 力场的旋度, 99
- 向量场的旋度, 21, 171
- 梯度的旋度, 24-25

**B**
- 边界元法 (BEM), 191
- 边界积分, 191
- 砖块域, 262

**C**
- 散度的抵消, 116
- 柯西-黎曼方程, 208, 218, 231
- CDF 流, 220
- CDF, 构造, 207
- CDF 的特征, 241
- 检查调和基, 229
- 闭合曲线积分, 97
- 矢量势的旋度, 81
- 无旋, 42, 64
- 无旋分量, 79, 81

**D**
- 偏微分方程的推导, 159
- 可微向量场, 122
- 微分平行四边形, 139
- 方向导数公式, 194
- 基于方向导数的积分, 199
- 方向微分, 191
- 方向散度, 196
- 方向散度公式, 200, 202
- 旋转场上的方向散度, 201
- 方向散度定理, 203
- 方向梯度, 197
- 向量场的散度, 20, 114
- 梯度的散度, 25
- 旋度的散度, 25
- 旋转向量的散度, 39
- 速度向量的散度, 23
- 域上的散度, 118
- 散度定理, 150, 157, 182, 187
- 球体上的散度定理, 152
- 无散, 38, 42, 64
- 无散分量, 79, 81
- 无散场, 127, 132, 134, 151
- 无散控制方程, 189
- 无散旋转场, 153
- 无散测试, 131
- 无散向量场, 123, 129
- 域积分, 150, 191
- 点积, 14-15, 140
- 点积公式, 110

**E**
- J 的特征值, 28
- 雅可比矩阵的特征值, 39
- 逐元素乘积, 29
- 椭圆螺旋线, 52
- 本质边界条件, 190
- 弱形式的建立, 190
- 重力场的检验, 103
- 斯托克斯定理的检验, 167

**F**
- 快速傅里叶变换 (FFT), 80
- 具有奇点的场, 66
- 寻找流函数, 130
- 微积分第一基本定理, 116, 151, 179
- 穿过曲线的通量, 79
- 穿过曲面的通量, 139
- 旋转场的通量, 78, 146
- 向量场的通量, 75, 91
- 重力场的通量, 76
- 位置向量场的通量, 143
- 速度场的通量, 145
- 穿出锥体的通量, 144
- 圆形边界上的通量, 118
- 力场, 123
- 自由旋转场, 118
- 线积分基本定理, 175

**G**
- 高斯公式, 182-184
- 旋转场上的高斯公式, 185
- 高斯公式的应用, 187
- 生成多项式 CDF, 229
- 梯度上升（或下降）算法, 56
- 梯度场, 25, 54, 61-62, 64, 71, 74
- 标量函数的梯度, 20
- 向量的梯度, 26
- 梯度算子, 20
- 梯度平滑方法 (GSM), 188, 243
- 梯度平滑技术, 270
- 引力场, 69
- 引力场, 48
- 重力场, 120, 157, 217
- 格林环量定理, 93-94, 100, 135
- 格林散度定理, 93, 113-114, 135
- 格林定理, 93, 95, 99, 102, 117, 166
- 格林定理表达式, 122
- 混合场的格林定理, 106
- 任意向量场的格林定理, 106, 121
- 旋转场上的格林定理, 103

**H**
- 调和基函数, 224–225
- 调和函数, 218
- 调和多项式基函数, 234
- 热通量向量, 158
- 亥姆霍兹分解, 42, 79–80, 82, 87, 90
- 海森矩阵, 216
- 双曲调和基, 226

**I**
- 不可压缩流, 38, 215
- 不可压缩势流, 126
- 带方向导数的积分公式, 193
- 带方向散度的积分公式, 199
- 方向导数的积分, 193
- 梯度的积分, 194
- 点积的积分, 75
- 沿曲线的积分, 45
- 点积的积分, 45
- 直观理解, 96
- 无旋且不可压缩, 223

**J**
- 雅可比矩阵, 27–28, 36, 43, 215, 223, 228, 235, 241
- CDF 的雅可比矩阵, 223

**L**
- 拉普拉斯方程, 209
- 拉普拉斯算子, 25
- 线积分, 56
- 对数调和基, 226
- 对数调和函数, 240

**M**
- 质量守恒定律, 135, 151, 159
- 混合场, 121
- 多连通域, 150

**N**
- 牛顿定律, 74
- 非保守旋转场, 57
- 不可微曲面, 146
- 不可微向量函数, 105
- 向量的范数, 14, 76
- 数值亥姆霍兹分解, 91

**O**
- 与顺序无关, 113
- 正交向量, 15
- 正交性, 89
- 两个向量的正交性, 14
- 正交关系, 210
- 外积, 18, 26

**P**
- 参数化技术, 91, 99
- 分部积分, 193
- 路径无关, 48
- 周期性向量场, 220
- 旋度的物理意义, 21
- 分段光滑边界曲线, 95
- 分段可微函数, 98
- 分段光滑曲面, 187
- 多项式调和基, 225
- 位置场, 33, 129, 155, 170
- 位置向量场, 32, 35, 37
- 势函数与流函数, 219, 231, 237, 239
- 势函数与流函数的正交性, 210
- 势函数, 55–56, 66, 69, 91, 124, 135, 175–176, 178, 213, 215, 222, 234
- 重力场的势函数, 74
- 势不可压缩向量场, 222
- 势、不可压缩场, 210

幂律型基函数，226
散度的乘积法则，196
微分的乘积法则，182

光滑点插值法（S-PIM），188
光滑域，188，244
无源，127
球形域，262
球形光滑域，268
球面，141
自旋场，127，168
自旋矢量场，37
标准单位矢量，12
斯托克斯定理，164，166
重力场中的斯托克斯定理，171
流函数，123–124，126，213，215，222，234
流体流动中的流线，125
强形式，190
面积分，138，140，150

## Q

二次累积分布函数场，233

## R

径向行为，171
径向场，33
秩一矩阵，18
环流率，21
有理调和基函数，226
有理调和基函数，235
可去奇点，106
矢量的表示，12
排斥、吸引、鞍点或螺旋，41
右手定则，165
旋转矩阵，18，76
旋转特性，23

## S

光滑有限元法（S-FEMs），188
鞍点，223，241
标量积，14
符号约定，97–98
相似性，14
单连通域，94–95，150
奇点，66，157，241
奇异位置场，120
正弦场，87
矢量场的光滑旋度，254
圆上的光滑旋度，256
多边形上的光滑旋度，258
光滑梯度，244，262
三维光滑梯度，261
长方体上的光滑梯度，266
球体上的光滑梯度，263
函数的光滑梯度，245，262
光滑偏导数，244

## T

三维广义光滑方法的理论基础，269

## U

单位切向矢量，44

## V

矢量分量关系，209
矢量场，11
矢量函数，32
速度场，123
速度矢量，22
体积分，151

## W

弱形式，190
弱形式公式，189
权函数，187
加权残值法，189，191
重力场做的功，46
所做的功，45，48，51，53
自旋场做的功，49
矢量场做的功，43，91
重力场做的功，53