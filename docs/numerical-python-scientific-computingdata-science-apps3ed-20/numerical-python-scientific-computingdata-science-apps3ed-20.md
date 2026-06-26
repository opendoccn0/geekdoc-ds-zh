# Python 数值计算：科学计算与数据科学应用（第3版）






## 关于作者

![](img/c21a613daf57e966c53c70908dccca0c_13_0.png)

**Robert Johansson** 是一位经验丰富的 Python 程序员和计算科学家，拥有瑞典查尔姆斯理工大学理论物理学博士学位。他在学术界和工业界从事科学计算工作超过15年，并参与了开源和专有的研发项目。他的开源贡献包括参与开发 QuTiP（一个流行的用于模拟量子系统动力学的 Python 框架），并且他还为科学计算领域的其他几个流行 Python 库做出了贡献。Robert 对科学计算和软件开发充满热情，致力于教授和传播将这两个领域结合以获得最佳成果的最佳实践：新颖、可复现、可扩展且具有影响力的计算结果。

## 关于技术审校者

![](img/c21a613daf57e966c53c70908dccca0c_14_0.png)

**Shovon Sengupta** 是一位杰出的数据科学专家，专攻高级预测分析、机器学习、深度学习和强化学习。作为美国富达投资 AI 卓越中心的首席数据科学家，Shovon 处于利用人工智能（特别是生成式 AI）解决复杂业务挑战的创新举措的最前沿。Shovon 持有一项关于使用强化学习进行自动化预测呼叫路由的美国专利。

他还编写了一些机器学习领域的课程。他还在各种国际会议上就机器学习、时间序列预测和构建可信人工智能进行了演讲。他的主要研究集中在深度强化学习、深度学习、自然语言处理、知识图谱、因果分析和时间序列分析。

Shovon 也是一名博士研究生，专攻将机器学习算法应用于金融领域。他的主要研究兴趣包括深度强化学习、自然语言处理、知识图谱、因果分析和时间序列分析。他对推动数据科学领域发展的奉献精神体现在他对知识和创新的持续追求中。

有关 Shovon 工作的更多详情，请查看他的 LinkedIn 页面：[www.linkedin.com/in/shovon-sengupta-272aa917/](https://www.linkedin.com/in/shovon-sengupta-272aa917/)。

## 引言

科学和数值计算是研究、工程和分析领域中一个蓬勃发展的领域。过去几十年计算机行业的革命为计算从业者提供了新的、强大的工具。这使得以前所未有的规模和复杂性进行计算成为可能。整个领域和行业因此而兴起。这种发展仍在继续，随着硬件、软件和算法的不断改进，创造了新的机会。最终，推动这一运动的使能技术是近几十年来开发的强大计算硬件。然而，对于计算从业者来说，用于计算工作的软件环境与执行计算的硬件同样重要，甚至更为重要。本书介绍的是一个流行且快速增长的数值计算环境：Python 编程语言及其充满活力的库和扩展生态系统。

计算是一项跨学科活动，需要理论和实践学科的经验和专业知识：对数学和科学思维的扎实理解是有效计算工作的基本要求。同样重要的是计算机编程和计算机科学方面的扎实训练。本书的作用是通过介绍如何使用 Python 编程语言以及围绕该语言出现的计算环境来进行科学计算，来桥接这两个学科。在本书中，假定读者在数学和数值方法方面有一些先前的训练，并具备 Python 编程的基础知识。本书的重点是提供使用 Python 解决计算问题的实用入门。每章都提供了所涵盖主题的理论简介，以介绍符号并提醒读者基本方法和算法。然而，本书并非数值方法的自洽论述。为了帮助那些尚未熟悉本书某些主题的读者，每章末尾都提供了延伸阅读的参考文献。同样，没有 Python 编程经验的读者会发现，结合一本专注于 Python 编程语言本身的书籍来阅读本书会很有帮助。

## 本书的组织结构

本书的第一章介绍了科学计算的一般原则以及可用于 Python 计算的主要开发环境：重点是 IPython 及其交互式 Python 提示符、出色的 Jupyter Notebook 应用程序和 Spyder IDE。

第2章介绍了 NumPy 库，并总体讨论了基于数组的计算及其优点。第3章将注意力转向符号计算——在许多方面与基于数组的计算相辅相成——使用 SymPy 库。第4章涵盖了使用 Matplotlib 库进行绘图和可视化。这三章提供了本书其余部分用于特定领域问题的基本计算工具：数值计算、符号计算和可视化。

第5章专注于方程求解，并使用 SciPy 和 SymPy 库探索数值和符号方法。第6章探讨优化，这是方程求解的自然延伸。它主要使用 SciPy 库，并简要使用 cvxopt 库。第7章处理插值，这是另一种具有许多应用的基本数学方法，并在更高级的算法和方法中扮演重要角色。第8章涵盖数值和符号积分。第5至8章涵盖了在所有类型计算工作中普遍存在的核心计算技术。这些章节中的大部分方法都可在 SciPy 库中找到。

## 引言

第9章涵盖常微分方程。第10章则绕道介绍稀疏矩阵和图方法，为后续章节铺垫基础。第11章讨论偏微分方程，它在概念上与常微分方程紧密相关，但需要一套不同的技术，这就必须引入第10章的主题——稀疏矩阵。

第12章转换方向，开始探索数据分析与统计。它介绍了Pandas库及其出色的数据分析框架。第13章涵盖基础统计分析以及SciPy stats包中的方法。第14章进而讨论使用statsmodels库进行统计建模。第15章延续统计与数据分析的主题，探讨使用scikit-learn库的机器学习。第16章以贝叶斯统计和PyMC库的讨论，为统计相关章节收尾。第12至16章介绍了统计与数据分析这一广阔领域，近年来它在科学Python社区内外都发展迅速。

第17章简要回归科学计算的一个核心主题：信号处理。第18章讨论数据输入输出，以及多种将数值数据读写到文件的方法，这是大多数计算工作所需的基础主题。第19章介绍使用Numba和Cython库加速Python代码的两种方法。

附录涵盖了本书所用软件的安装。本书使用conda包管理器安装所需软件（主要是Python库）。Conda也可用于创建虚拟且隔离的Python环境，这对于创建稳定且可复现的计算环境是一个重要主题。附录还讨论了如何使用conda包管理器来操作此类环境。

## 源代码清单

本书每一章都配有相应的Jupyter Notebook，其中包含该章的源代码清单。这些Notebook及其运行所需的数据文件，可通过访问本书的GitHub页面下载：https://github.com/Apress/Numerical-Python-3rd-ed。

## 第1章

## Python计算导论

本书是关于使用Python进行数值计算的。Python是一种高级、通用的解释型编程语言，广泛应用于科学计算和工程领域。作为一种通用语言，Python并非专为数值计算设计，但其许多特性使其非常适合这项任务。首先，Python以其清晰易读的代码语法而闻名。良好的代码可读性提高了可维护性，减少了错误，并最终带来更好的应用。它还支持快速的代码开发，因为可读性和表达力在探索性和交互式计算中至关重要，而在这类计算中，快速测试各种想法和模型是关键。

在计算问题求解中，考虑算法的性能和实现方式非常重要。追求高效的高性能代码是自然的，最优性能对许多计算问题至关重要。在这种情况下，可能需要使用低级编程语言（如C或Fortran），以从运行代码的硬件中获得最佳性能。然而，最优运行时性能并非总是最高优先级。同样重要的是要考虑使用某种编程语言或环境解决问题所需的开发时间。虽然在低级编程语言中可以实现最佳的运行时性能，但使用Python等高级语言可以减少开发时间，并且通常能产生更灵活、更可扩展的代码。

这些相互冲突的目标在高性能但开发时间长，与较低性能但开发时间短之间形成了一个权衡。图1-1展示了这一概念的示意图。在为解决特定问题选择计算环境时，考虑这种权衡，并决定是投入人员时间进行开发，还是投入CPU时间进行计算更有价值，这一点很重要。值得注意的是，CPU时间成本低廉且越来越便宜，但人员时间却很昂贵。你自己的时间是非常宝贵的资源。这为通过使用Python及其科学计算库等高级编程语言和环境来最小化开发时间（而非计算运行时间）提供了有力的理由。

## 低级语言与高级语言之间的权衡

![](img/c21a613daf57e966c53c70908dccca0c_18_0.png)

**图1-1.** 低级与高级编程语言之间的权衡。虽然在投入大量开发时间实现问题解决方案时，低级语言通常能提供最佳性能，但获得第一个可运行的、能解决问题的代码所需的开发时间，在Python等高级语言中通常更短

一种部分避免高级与低级语言之间权衡的方法是使用多语言模型，即使用高级语言来接口用低级语言编写的库和软件包。在高级科学计算环境中，与用低级语言（如Fortran、C或C++）编写的软件包进行此类互操作是一个重要要求。Python在集成方面表现出色，因此，Python已成为一种流行的“胶水语言”，用作设置和控制计算的接口，这些计算使用低级编程语言编写的代码进行耗时的数值运算。这是Python在数值计算领域受欢迎的一个重要原因。多语言模型使得在高级语言中快速开发代码成为可能，同时保留了低级语言的大部分性能。

由于多语言模型，使用Python进行科学和技术计算远不止Python语言本身。事实上，Python语言只是整个软件和解决方案生态系统的一部分，该生态系统为科学和技术计算提供了完整的环境。这个生态系统包括开发工具和交互式编程环境，如Spyder和IPython，它们是专门为科学计算设计的。它还包括大量用于科学计算的Python包。这个面向科学的库生态系统范围广泛，从通用核心库（如NumPy、SciPy和Matplotlib）到更特定于问题领域的库。科学Python技术栈中另一个关键层次存在于各种Python模块之下。许多科学Python库与低级、高性能的科学软件包接口，例如用于低级向量、矩阵和线性代数例程的优化LAPACK和BLAS库¹，或用于特定计算任务的其他专用库。这些库通常用编译型低级语言实现，可以高度优化且高效。没有这些库提供的基础，使用Python进行科学计算将不切实际。图1-2是使用Python进行计算的软件栈各层次概览。

¹ 例如，来自Intel的MKL（数学核心库），网址为 https://software.intel.com/en-us/intel-mkl；openBLAS，网址为 www.openblas.net；或ATLAS（自动调优线性代数软件），网址为 http://math-atlas.sourceforge.net

![](img/c21a613daf57e966c53c70908dccca0c_19_0.png)

**图1-2.** *从用户视角自上而下看，Python科学计算环境中各组件和层次的概览。用户通常只与最上面的三层交互，但最底层构成了软件栈中非常重要的一部分*

> 提示 SciPy组织（[www.scipy.org](http://www.scipy.org)）提供了关于科学Python生态系统中核心包的集中信息资源、额外专用包列表以及文档和教程。它是在Python中进行科学和技术计算时的宝贵资源。另一个很好的资源是官方Python Wiki上的“数值与科学”页面（[http://wiki.python.org/moin/NumericAndScientific](http://wiki.python.org/moin/NumericAndScientific)）。

除了Python为计算工作提供良好环境的技术原因外，它及其科学计算库是免费和开源的，这一点也意义重大。这消除了用户在何时以及如何部署和分发使用该环境开发的应用程序方面的经济限制。同样重要的是，它使得专注的用户能够完全了解语言和特定领域包是如何实现的，以及使用了哪些方法。对于以透明度和可复现性为标志的学术工作，这越来越被认为是研究中所用软件的一个重要要求。对于商业用途，它提供了关于如何使用该环境并将其集成到产品中，以及如何将此类解决方案分发给客户的自由。所有用户都受益于无需支付许可费，否则这可能会阻碍在大型计算环境（如集群和云计算平台）上的部署。

科学Python生态系统的社会组成部分是其成功的另一个重要方面。围绕核心包和许多特定领域项目，已经形成了活跃的用户社区。项目特定的邮件列表、Stack Overflow群组和问题跟踪器（例如在GitHub上，[www.github.com](http://www.github.com)）通常非常活跃，为讨论问题和获得帮助提供了论坛，也是参与开发这些工具的一种方式。Python计算社区还在全球许多地方组织年度会议和聚会，例如SciPy（[http://conference.scipy.org](http://conference.scipy.org)）和PyData（[http://pydata.org](http://pydata.org)）会议系列。

## 使用Python进行计算的环境

有几种不同的环境适合使用Python进行科学和技术计算。与专有计算产品中常见的单一官方支持环境相比，这种多样性既有优点也有缺点：多样性提供了灵活性和动态性，有助于针对特定用途进行专业化，但另一方面，它也可能让新用户感到困惑，并且设置一个完整的高效环境可能更为复杂。在此，我将介绍常见的科学计算环境，以便权衡它们的优缺点，并在不同情况和不同目的下做出明智的选择。以下是本章讨论的三种环境。

- Python解释器或IPython控制台以交互方式运行代码。结合用于编写代码的文本编辑器，这提供了一个轻量级的开发环境。
- Jupyter Notebook是一个Web应用程序，可以通过Web浏览器编写和执行Python代码。这个环境非常适合数值计算、分析和问题解决，因为它允许我们将代码、代码产生的输出、相关技术文档以及分析和解释全部收集在一个文档中。
- Spyder集成开发环境可以编写和交互式运行Python代码。像Spyder这样的IDE是开发库和可重用Python模块的绝佳工具。

这些环境都有其合理的用途，选择使用哪一个在很大程度上取决于个人偏好。然而，我建议探索Jupyter Notebook环境，因为它非常适合交互式和探索性计算以及数据分析，在这些场景中，数据、代码、文档和结果紧密相连。对于Python模块和包的开发，我建议使用Spyder IDE，因为它集成了代码分析工具和Python调试器。

Python以及使用Python进行科学计算所需的其余软件栈可以通过多种方式安装和配置，通常，安装细节也因系统而异。附录介绍了一种流行的跨平台方法，用于安装本书所需的工具和库。

### Python

Python编程语言和Python解释器的标准实现会频繁更新，并通过新版本发布。² 目前，可用于生产环境的活跃Python版本是Python 3系列；本书要求Python 3.8或更高版本。请注意，在撰写本文时，Python 3.8之前的版本已经停止生命周期，这意味着它们将不再接收重要的错误修复和安全更新。因此，如果您遇到任何此类旧版Python环境，建议将Python解释器升级到更新的版本。

### 解释器

执行Python代码的标准方式是直接通过Python解释器运行程序。在大多数系统上，Python解释器使用`python`命令调用。当Python源文件作为参数传递给此命令时，文件中的Python代码将被执行。

> ²Python语言和默认的Python解释器由Python软件基金会（www.python.org）管理和维护。

```
$ python hello.py
Hello from Python!
```

这里，`hello.py`文件包含一行代码。

```
print("Hello from Python!")
```

要查看安装了哪个版本的Python，我们可以使用`--version`参数调用`python`命令。

```
$ python --version
Python 3.11.4
```

在同一系统上安装多个Python版本是很常见的。每个Python版本维护自己的库集，并提供自己的解释器命令（因此每个Python环境可以安装不同的库）。在许多系统上，可以通过`python3.11`等命令使用特定版本的Python解释器。也可以设置独立于系统提供的环境的*虚拟*Python环境，这有许多优点。我强烈建议熟悉这种使用Python的方式。附录A描述了如何设置和使用这类环境。

除了执行Python脚本文件外，Python解释器还可以用作交互式控制台（也称为REPL（读取-求值-打印-循环））。在命令提示符下输入`python`（不带任何Python文件作为参数）会以交互模式启动Python解释器。这样做时，您会看到一个提示符。

```
$ python
Python 3.11.4 (main, Jul  5 2023, 08:41:25) [Clang 14.0.6 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

从这里，可以输入Python代码，对于每条语句，解释器会求值代码并将结果打印到屏幕上。Python解释器本身已经提供了一个非常有用的环境来交互式地探索Python代码，特别是自Python 3.4版本发布以来，它包含了命令历史记录和基本自动补全等基本功能。

### IPython控制台

尽管标准Python解释器提供的交互式命令行界面在Python解释器本身中得到了极大改进，但在某些方面仍然比较基础，并且没有提供完整的交互式计算环境。IPython³是一个增强的Python命令行REPL环境，具有额外的交互式和探索性计算功能。例如，IPython提供了改进的命令历史记录浏览（包括会话之间）、输入和输出缓存系统、改进的自动补全、更详细和有用的异常跟踪等。IPython现在不仅仅是一个增强的Python命令行界面，本章后面和全书将更详细地探讨这一点。例如，在底层，IPython是一个客户端-服务器应用程序，它将前端（用户界面）与后端（内核）分离，并执行Python代码。这允许多种类型的用户界面与同一个内核进行通信和工作，并且用户界面应用程序可以使用IPython的并行计算框架连接多个内核。

³有关更多信息和其官方文档，请参阅IPython项目网页，http://ipython.org。

运行`ipython`命令会启动IPython命令提示符。

```
$ ipython
Python 3.11.4 (main, Jul  5 2023, 08:41:25) [Clang 14.0.6 ]
Type 'copyright', 'credits' or 'license' for more information
IPython 8.12.2 -- An enhanced Interactive Python. Type '?' for help
In [1]:
```

> **注意** 每个IPython安装对应一个特定版本的Python。如果您的系统上有多个Python版本，您可能也有多个IPython版本。在许多系统上，Python 3的IPython使用`ipython3`命令调用，尽管确切的设置因系统而异。请注意，这里的“3”指的是Python版本，与IPython本身的版本不同（撰写本文时为8.12.2）。

以下部分简要概述了与交互式计算最相关的IPython功能。值得注意的是，IPython在Python科学计算的许多不同上下文中使用，例如，在Jupyter Notebook应用程序和Spyder IDE中作为内核，本章后面将更详细地介绍。花时间熟悉IPython提供的技巧和技术，以提高您在交互式计算中的工作效率，是值得的。

#### 输入和输出缓存

在IPython控制台中，输入提示符表示为`In [1]:`，相应的输出表示为`Out [1]:`，其中方括号内的数字对于每个新的输入和输出都会递增。这些输入和输出在IPython中称为*单元格*。先前单元格的输入和输出可以通过IPython自动创建的`In`和`Out`变量稍后访问。`In`和`Out`变量分别是一个列表和一个字典，可以用单元格编号进行索引。例如，考虑以下IPython会话。

```
In [1]: 3 * 3
Out[1]: 9
In [2]: In[1]
Out[2]: '3 * 3'
In [3]: Out[1]
Out[3]: 9
In [4]: In
Out[4]: [", '3 * 3', 'In[1]', 'Out[1]', 'In']
In [5]: Out
Out[5]: {1: 9, 2: '3 * 3', 3: 9, 4: [", '3 * 3', 'In[1]', 'Out[1]', 'In', 'Out']}
```

这里，第一个输入是`3 * 3`，结果是9，后来可以通过`In[1]`和`Out[1]`访问。单个下划线`_`是引用最近输出的简写，双下划线`__`引用最近输出之前的输出。输入和输出缓存在交互式和探索性计算中通常很有用，因为即使计算结果没有明确分配给变量，也可以访问它。

请注意，当执行单元格时，输入单元格中最后一条语句的值默认会显示在相应的输出单元格中，除非该语句是赋值语句或该值是Python空值`None`。可以通过在语句末尾添加分号来抑制输出。

#### 自动补全与对象自省

在 IPython 中，按下 TAB 键会激活自动补全功能，它会显示一个符号列表（变量、函数、类等），这些符号的名称是已输入内容的有效补全。IPython 的自动补全是上下文相关的，当在类实例名称后调用时，它会在当前命名空间或类的属性和方法中查找匹配的变量和函数。例如，`os.<TAB>` 会生成 `os` 模块中的变量、函数和类的列表，而在输入 `os.w` 后按下 TAB 键，则会显示 `os` 模块中以 `w` 开头的符号列表。

```
In [10]: import os
In [11]: os.w<TAB>
os.wait  os.wait3  os.wait4  os.waitpid  os.walk  os.write  os.writev
```

此功能称为*对象自省*，是交互式探索 Python 对象属性的强大工具。对象自省适用于模块、类、属性、方法、函数和参数。

#### 文档

对象自省便于探索模块的 API，例如其成员类和函数，并结合 Python 代码中通常提供的文档字符串或 *docstrings*，它为几乎所有已安装且可导入的 Python 模块提供了内置的动态参考手册。在 Python 对象后跟一个问号会显示该对象的文档字符串。这类似于 Python 函数 `help`。对象后也可以跟两个问号，在这种情况下，IPython 会尝试显示更详细的文档，包括 Python 源代码（如果可用）。例如，要显示 `math` 库中 `cos` 函数的帮助信息。

```
In [12]: import math
In [13]: math.cos?
Signature: math.cos(x, /)
Docstring: Return the cosine of x (measured in radians).
Type:      builtin_function_or_method
```

文档字符串可以为 Python 模块、函数、类及其属性和方法指定。一个文档齐全的模块会在代码本身中包含完整的 API 文档。从开发者的角度来看，将文档与实现一起记录代码是很方便的。这鼓励编写和维护文档，因此 Python 模块往往文档齐全。

#### 与系统 Shell 的交互

IPython 还提供了对 Python 语言的扩展，使得与底层系统的交互变得方便。感叹号后的任何内容都会使用系统 shell（如 bash shell）进行评估。例如，在类 Unix 系统（如 Linux 或 macOS）上，可以使用以下命令列出当前目录中的文件。

```
In[14]: !ls
file1.py    file2.py    file3.py
```

在 Microsoft Windows 上，等效的命令是 !dir。这种与操作系统交互的方法是一个强大的功能，可以轻松导航文件系统并将 IPython 控制台用作系统 shell。感叹号后命令生成的输出可以轻松捕获到 Python 变量中。例如，可以使用以下命令将 `!ls` 生成的文件列表存储到 Python 列表中。

```
In[15]: files = !ls
In[16]: len(files)
3
In[17]: files
['file1.py', 'file2.py', 'file3.py']
```

同样，我们可以通过在变量名前加上 $ 符号，将 Python 变量的值传递给 shell 命令。

```
In[18]: file = "file1.py"
In[19]: !ls -l $file
-rw-r--r--  1 rob  staff 131 Oct 22 16:38 file1.py
```

这种与 IPython 控制台和系统 shell 的双向通信可以非常方便，例如在处理数据文件时。

#### IPython 扩展

IPython 提供了扩展命令，在 IPython 术语中称为 *magic functions*。这些命令都以一个或两个 % 号开头。单个 % 号用于单行命令，两个 % 号用于操作单元格（多行）的命令。要获取可用扩展命令的完整列表，请输入 %lsmagic，每个命令的文档可以通过输入 magic 命令后跟问号来获取。

```
In[20]: %lsmagic?
Docstring: List currently available magic functions.
File:      /usr/local/lib/python3.6/site-packages/IPython/core/magics/basic.py
```

> 当 %automagic 被激活时（在 IPython 提示符下输入 %automagic 以切换此功能），IPython 命令前的 % 号可以省略，除非与 Python 变量或函数存在名称冲突。但是，为了清晰起见，这里明确显示了 % 号。

#### 文件系统导航

除了上一节描述的与系统 shell 的交互外，IPython 还提供了用于导航和探索文件系统的命令。这些命令对 Unix shell 用户来说很熟悉：%ls（列出文件）、%pwd（返回当前工作目录）、%cd（更改工作目录）、%cp（复制文件）、%less（在分页器中显示文件内容）和 %%%writefile filename（将单元格内容写入文件 filename）。请注意，IPython 中的自动补全也适用于当前工作目录中的文件，这使得 IPython 像系统 shell 一样方便地探索文件系统。值得注意的是，这些 IPython 命令是系统无关的，可以在类 Unix 操作系统和 Windows 上使用。

#### 从 IPython 控制台运行脚本

%run 命令是一个重要且有用的扩展，也许是 IPython 控制台最重要的功能之一。此命令可以在交互式 IPython 会话中执行外部 Python 源代码文件。在多次运行脚本之间保持会话活动，使得在脚本执行完成后可以交互式地探索脚本中定义的变量和函数。为了演示此功能，请考虑一个包含以下代码的脚本文件 fib.py。

```
def fib(n):
    """
    Return a list of the first n Fibonacci numbers.
    """
    f0, f1 = 0, 1
    f = [1] * n
    for i in range(1, n):
        f[i] = f0 + f1
        f0, f1 = f1, f[i]
    return f

print(fib(10))
```

它定义了一个生成 n 个斐波那契数序列的函数，并将 n = 10 的结果打印到标准输出。它可以从系统终端使用标准 Python 解释器运行。

```
$ python fib.py
[1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

它也可以从交互式 IPython 会话运行，这会产生相同的输出，但还会将文件中定义的符号添加到本地命名空间，以便在发出 %run 命令后，fib 函数在交互式会话中可用。

```
In [21]: %run fib.py
Out[22]: [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
In [23]: %who
fib
In [23]: fib(6)
Out[23]: [1, 1, 2, 3, 5, 8]
```

前面的示例还使用了 `%who` 命令，该命令列出所有已定义的符号（变量和函数）。<sup>5</sup> `%whos` 命令类似，但在适用时还会提供有关每个符号类型和值的更详细信息。

#### 调试器

IPython 包含一个方便的调试器模式，可以在 Python 异常（错误）引发后进行事后调用。在未拦截异常的回溯信息打印到 IPython 控制台后，可以使用 IPython 命令 `%debug` 直接进入 Python 调试器。这种可能性消除了使用调试器从头重新运行程序或采用在代码中插入 print 语句的常见调试方法的需要。如果异常是意外的，并且发生在耗时计算的后期，这可以节省大量时间。

要了解如何使用 `%debug` 命令，请考虑以下对前面定义的 `fib` 函数的不正确调用。它是不正确的，因为传递给函数的是浮点数，而函数的实现假设传递给它的参数是整数。在第 7 行，代码遇到类型错误，Python 解释器引发 `TypeError` 异常。IPython 捕获异常并在控制台上打印有用的调用序列回溯。如果我们对第 7 行代码为何出错毫无头绪，在 IPython 控制台中输入 `%debug` 进入调试器可能会很有用。然后我们可以访问异常源处的本地命名空间，这可以让我们更详细地探索异常引发的原因。

```
In [24]: fib(1.0)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-24-874ca58a3dfb> in <module>()
----> 1 fib.fib(1.0)

/Users/rob/code/fib.py in fib(n)
      5 """
      6     f0, f1 = 0, 1
----> 7     f = [1] * n
      8     for i in range(1, n):
      9     f[n] = f0 + f1

TypeError: can't multiply sequence by non-int of type 'float'
In [25]: %debug
> /Users/rob/code/fib.py(7)fib()
      6     f0, f1 = 0, 1
----> 7     f = [1] * n
      8     for i in range(1, n):
ipdb> print(n)
1.0
```

> **提示** 在调试器提示符下输入问号以显示列出可用命令的帮助菜单。

```
ipdb> ?
```

有关 Python 调试器及其功能的更多信息，请参阅 Python 标准库文档：[http://docs.python.org/3/library/pdb.html](http://docs.python.org/3/library/pdb.html)。

<sup>5</sup> Python 函数 `dir` 提供了类似的功能。

#### 重置

重置 IPython 会话的命名空间通常很有用，可以确保程序在一个干净的环境中运行，不受现有变量和函数的干扰。`%reset` 命令提供了此功能（使用 `-f` 标志可强制重置）。使用此命令通常可以避免控制台常见的退出-重启循环。尽管在使用 `%reset` 命令后需要重新导入模块，但重要的是要知道，即使模块自上次导入以来已发生更改，`%reset` 后的新导入也不会导入新模块，而是重新启用上次导入的模块的缓存版本。在开发 Python 模块时，这通常不是期望的行为。在这种情况下，通常可以通过使用 `IPython.lib.deepreload` 中的 `reload` 函数来重新导入先前导入（且已更新）的模块。然而，这种方法并不总是有效，因为某些库在导入时运行的代码只打算运行一次。在这种情况下，唯一的选择可能是终止并重新启动 IPython 解释器。

#### 代码计时与性能分析

`%timeit` 和 `%time` 命令提供了简单的基准测试功能，在寻找瓶颈和尝试优化代码时非常有用。`%timeit` 命令多次运行一个 Python 语句并估算运行时间（使用 `%%timeit` 可对多行单元格执行相同操作）。除非使用 `-n` 和 `-r` 标志显式设置，否则语句运行的确切次数是通过启发式方法确定的。详情请参阅 `%timeit?`。`%timeit` 命令不返回表达式的结果值。如果需要计算结果，可以使用 `%time` 或 `%%time`（用于多行单元格）命令代替，但 `%time` 和 `%%time` 只运行一次语句，并且对平均运行时间的估算不够准确。

以下示例演示了 `%timeit` 和 `%time` 命令的典型用法。

```
In [26]: %timeit fib(100)
100000 loops, best of 3: 16.9 µs per loop
In [27]: result = %time fib(100)
CPU times: user 33 µs, sys: 0 ns, total: 33 µs
Wall time: 48.2
```

虽然 `%timeit` 和 `%time` 命令对于测量计算的已用运行时间很有用，但它们不提供关于计算的哪个部分花费更多时间的详细信息。此类分析需要更复杂的代码分析器，例如 Python 标准库模块 `cProfile` 提供的分析器。Python 分析器在 IPython 中可通过 `%prun`（用于语句）和带有 `-p` 标志的 `%run` 命令（用于运行外部脚本文件）访问。分析器的输出相当冗长，可以使用 `%prun` 和 `%run -p` 命令的可选标志进行自定义（有关可用选项的详细描述，请参阅 `%prun?`）。

例如，考虑一个模拟 $N$ 个随机游走者，每个游走者走 $M$ 步，然后计算任何随机游走者离起点最远距离的函数。

```
In [28]: import numpy as np
In [29]: def random_walker_max_distance(M, N):
    ...:     """
    ...:     Simulate N random walkers taking M steps, and return the largest
    ...:     Distance from the starting point achieved by any of the random
    ...:     walkers.
    ...:     """
    ...:     trajectories = [np.random.randn(M).cumsum() for _ in range(N)]
    ...:     return np.max(np.abs(trajectories))
```

使用分析器通过 %prun 调用此函数会产生以下输出，其中包括每个函数被调用的次数以及每个函数中花费的总时间和累计时间的细分。根据这些信息，我们可以得出结论，在这个简单的例子中，对 np.random.randn 函数的调用消耗了大部分已用计算时间。

```
In [30]: %prun random_walker_max_distance(400, 10000)

        20011 function calls in 0.285 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
    10000    0.181    0.000    0.181    0.000 {method 'randn' of
                                                  'mtrand.RandomState' objects}
    10000    0.053    0.000    0.053    0.000 {method 'cumsum' of
                                                  'numpy.ndarray' objects}
        1    0.020    0.020    0.277    0.277 2615584822.py:3(
                                                  random_walker_max_distance)
        1    0.019    0.019    0.253    0.253 2615584822.py:8(<listcomp>)
        1    0.008    0.008    0.285    0.285 <string>:1(<module>)
        1    0.004    0.004    0.004    0.004 {method 'reduce' of
                                                  'numpy.ufunc' objects}
        1    0.000    0.000    0.285    0.285 {built-in method builtins.exec}
        1    0.000    0.000    0.004    0.004 fromnumeric.py:71(_wrapreduction)
        1    0.000    0.000    0.004    0.004 fromnumeric.py:2692(max)
        1    0.000    0.000    0.000    0.000 fromnumeric.py:72(<dictcomp>)
        1    0.000    0.000    0.000    0.000 fromnumeric.py:2687(_max_dispatcher)
        1    0.000    0.000    0.000    0.000 {method 'disable' of
                                                  '_lsprof.Profiler' objects}
        1    0.000    0.000    0.000    0.000 {method 'items' of 'dict' objects}
```

### 解释器与文本编辑器作为开发环境

原则上，一个高效的 Python 开发环境需要 Python 或 IPython 解释器以及一个优秀的文本编辑器。这种简单的设置实际上是许多经验丰富的程序员首选的开发环境。然而，以下部分将介绍 Jupyter Notebook 和 Spyder 的集成开发环境。这些环境提供了更丰富的功能，可以提高处理交互式和探索性计算应用时的生产力。

### Jupyter

Jupyter 项目⁷ 是从 IPython 项目衍生出来的一个独立项目，它包括 Python 独立前端——最著名的是笔记本应用程序，将在下一节中更详细地讨论——以及实现前端与计算后端（称为 *内核*）分离的通信框架。在 Jupyter 项目创建之前，笔记本应用程序及其底层框架是 IPython 项目的一部分。然而，由于笔记本前端是语言无关的（它也可以与许多其他语言一起使用，例如 R 和 Julia），因此它被分拆为一个单独的项目，以更好地满足更广泛的计算社区的需求，并避免被认为偏向 Python。现在，IPython 剩余的作用是专注于 Python 特定的应用程序，例如交互式 Python 控制台，并为 Jupyter 环境提供 Python 内核。

在 Jupyter 框架中，前端可以连接到多个计算后端内核，例如，用于不同的编程语言、Python 版本或不同的 Python 环境。内核维护解释器的状态。它执行实际的计算，而前端管理代码的输入和组织方式，以及如何将计算结果可视化给用户。

本节讨论 Jupyter QtConsole 和 Notebook 前端。它简要介绍了它们的一些丰富的显示和交互功能，以及笔记本提供的工作流组织。Jupyter Notebook 是我在本书中通常推荐的用于计算工作的 Python 环境，本书其余部分的代码清单应理解为在笔记本中作为单元格阅读。

#### Jupyter QtConsole

Jupyter QtConsole 是一个增强的控制台应用程序，可以替代标准的 IPython 控制台。通过向 `jupyter` 命令传递 `qtconsole` 参数来启动 QtConsole。

```
$ jupyter qtconsole
```

这将在控制台中打开一个新的 IPython 应用程序，该控制台可以显示丰富的媒体对象，如图像、图形和数学方程式。Jupyter QtConsole 还提供了一个基于菜单的机制来显示自动补全结果，并在输入函数或方法调用的左括号时，在弹出窗口中显示函数的文档字符串。Jupyter Qtconsole 的截图如图 1-3 所示。

![](img/c21a613daf57e966c53c70908dccca0c_29_0.png)

⁷ 有关 Jupyter 的更多信息，请参阅 http://jupyter.org。

## 第1章 ■ Python计算入门

#### Jupyter Notebook

除了交互式控制台，Jupyter还提供了一个基于Web的笔记本应用程序，这使其声名鹊起。在处理数据分析和计算问题解决时，笔记本相比传统开发环境具有诸多优势。特别是，笔记本环境允许我们在一个文档中编写和运行代码、显示代码产生的输出，并记录和解释代码及结果。这意味着整个分析工作流都被捕获在一个文件中，可以保存、恢复并在日后重复使用。相比之下，使用文本编辑器或集成开发环境时，代码、相应的数据文件和图表以及文档分散在文件系统的多个文件中，要保持这样的工作流井然有序需要付出相当大的努力和自律。

Jupyter Notebook具有丰富的显示系统，可以将方程、图表和视频等媒体作为嵌入对象显示在笔记本中。使用Jupyter的部件系统，可以创建使用HTML和JavaScript的用户界面元素。这些部件可用于交互式应用程序，将Web应用程序与在IPython内核（服务器端）执行的Python代码连接起来。Jupyter Notebook的这些以及许多其他特性使其成为交互式和文学化计算的绝佳环境，正如我们在本书的示例中将看到的那样。

要启动Jupyter Notebook环境，需要将`notebook`参数传递给`jupyter`命令行应用程序。

```
$ jupyter notebook
```

这将启动一个笔记本内核和一个Web应用程序，默认情况下，该应用程序在本地主机的8888端口上提供Web服务器，可通过本地地址http://localhost:8888/在Web浏览器中访问。⁸默认情况下，运行`jupyter notebook`会在默认Web浏览器中打开一个网页。该应用程序列出了启动Jupyter Notebook的目录中所有可用的笔记本，以及一个简单的目录浏览器，可用于导航相对于笔记本服务器启动位置的子目录，并从中打开笔记本。图1-4显示了Web浏览器和Jupyter Notebook Web应用程序的屏幕截图。

⁸此Web应用程序默认情况下只能从启动笔记本应用程序的系统本地访问。

![](img/c21a613daf57e966c53c70908dccca0c_31_0.png)

**图1-4.** *Jupyter Notebook Web应用程序的屏幕截图*

点击“New”按钮会创建一个新笔记本，并在浏览器的新页面中打开它（见图1-5）。新创建的笔记本被命名为“Untitled”或“Untitled1”等，具体取决于未使用的文件名的可用性。可以通过点击笔记本页面顶部的标题字段来重命名笔记本。Jupyter Notebook文件以JSON格式存储，使用`.ipynb`文件扩展名。Jupyter Notebook文件不是纯Python代码。必要时，可以使用“File ▶ Download as ▶ Python”或Jupyter实用程序`nbconvert`（见下一节）轻松提取笔记本中的Python代码。

![](img/c21a613daf57e966c53c70908dccca0c_32_0.png)

*图1-5. 一个新创建的空Jupyter Notebook*

#### Jupyter Lab

Jupyter Lab是Jupyter项目提供的另一种开发环境。可以通过在命令行运行`jupyter lab`来启动该应用程序。它将Jupyter Notebook界面与文件浏览器、文本编辑器、Shell和IPython控制台结合在一个基于Web的、类似集成开发环境的环境中；见图1-6。

![](img/c21a613daf57e966c53c70908dccca0c_33_0.png)

Jupyter Lab环境整合了笔记本环境的诸多优势和传统集成开发环境的长处。在同一个Web前端中访问Shell控制台和文本编辑器，在远程系统（如计算集群或云）上运行的Jupyter服务器上工作时也很方便。

##### 单元格类型

笔记本的主要内容位于菜单栏和工具栏下方，组织为输入和输出单元格。单元格可以是几种类型，可以使用工具栏中的单元格类型下拉菜单（最初显示“Code”）更改所选单元格的类型。以下描述最重要的类型。

- **Code（代码）：** 代码单元格可以包含任意数量的多行Python代码。按Shift-Enter会将单元格中的代码发送到内核进程，内核使用Python解释器对其进行求值。结果被发送回浏览器并显示在相应的输出单元格中。
- **Markdown：** Markdown单元格的内容可以包含带标记的纯文本，这些文本使用Markdown语言和HTML进行解释。Markdown单元格还可以包含LaTeX格式的方程，这些方程在笔记本中使用基于JavaScript的LaTeX引擎MathJax进行渲染。
- **Raw（原始）：** 原始文本单元格在不进行任何处理的情况下显示。

##### 编辑单元格

使用菜单栏和工具栏，可以添加、删除、上下移动、剪切和粘贴单元格等。这些功能也映射到键盘快捷键，在使用Jupyter Notebook时既方便又节省时间。笔记本使用双模式输入界面，包括编辑模式和命令模式。可以通过点击单元格或在单元格获得焦点时按键盘上的Enter键进入编辑模式。进入编辑模式后，可以编辑输入单元格的内容。通过按ESC键或使用Shift-Enter执行单元格来退出编辑模式。在命令模式下，可以使用上下箭头在单元格之间移动焦点，并且许多键盘快捷键映射到通过工具栏和菜单栏可用的基本单元格操作。表1-1总结了Jupyter Notebook命令模式下最重要的键盘快捷键。

表1-1. Jupyter Notebook命令模式键盘快捷键摘要

| 键盘快捷键 | 描述 |
| :--- | :--- |
| b | 在当前选定单元格*下方*创建一个新单元格。 |
| a | 在当前选定单元格*上方*创建一个新单元格。 |
| d-d | 删除当前选定的单元格。 |
| 1 到 6 | 1到6级标题单元格。 |
| x | 剪切当前选定的单元格。 |
| c | 复制当前选定的单元格。 |
| v | 从剪贴板粘贴单元格。 |
| m | 将单元格转换为Markdown单元格。 |
| y | 将单元格转换为代码单元格。 |
| Up（上箭头） | 选择上一个单元格。 |
| Down（下箭头） | 选择下一个单元格。 |
| Enter（回车） | 进入编辑模式。 |
| Escape（退出） | 退出编辑模式。 |
| Shift-Enter | 运行单元格。 |
| 0-0 | 重启内核。 |
| i-i | 中断正在执行的单元格。 |
| s | 保存笔记本。 |

当笔记本单元格正在执行时，输入提示号用星号表示，即`In[*]`，并且页面右上角的指示器会发出IPython内核正忙的信号。可以使用菜单选项“Kernel ▶ Interrupt”或在命令模式下输入`i-i`（即连续按两次`i`键）来中断单元格的执行。

##### Markdown单元格

Jupyter Notebook的一个关键特性是，代码单元格和输出单元格可以辅以包含在文本单元格中的文档。文本输入单元格称为*Markdown单元格*。输入文本使用Markdown标记语言进行解释和重新格式化。Markdown语言被设计为一种轻量级排版系统，允许使用简单标记规则的文本转换为HTML和其他格式以进行更丰富的显示。标记规则被设计为用户友好，并且在纯文本格式下可读。例如，可以通过用星号将文本括起来使其变为斜体，即`*text*`。我们可以通过用双星号将其括起来使其变为粗体，即`**text**`。Markdown还支持创建编号和项目符号列表、表格和超链接。Jupyter支持Markdown的一个扩展，允许使用JavaScript LaTeX库MathJax将数学表达式排版为LaTeX格式。慷慨地使用Markdown单元格及其提供的丰富显示选项来记录代码和生成的输出，是利用Jupyter所提供功能的好方法。表1-2介绍了可在Jupyter Notebook Markdown单元格中使用的基本Markdown和方程格式化功能。

表1-2. Jupyter Notebook Markdown单元格的Markdown语法摘要

| 功能 | 语法示例 |
| :--- | :--- |
| 斜体 | `*text*` |
| 粗体 | `**text**` |
| 删除线 | `~~text~~` |
| 固定宽度字体 | `` `text` `` |
| URL | `[URL text](http://www.example.com)` |
| 新段落 | 用空行分隔两个段落的文本。 |
| 原文 | 以四个空格开头的行将按原样显示，不进行任何进一步处理，使用固定宽度字体。这对于类似代码的文本段很有用。 <br> `` `def func(x):` `` <br> `` `    return x ** 2` `` |
| 表格 | `` `| A | B | C |` `` <br> `` `|---|---|---|` `` <br> `` `| 1 | 2 | 3 |` `` <br> `` `| 4 | 5 | 6 |` `` |
| 水平线 | 包含三个破折号的行将被渲染为水平分隔线： <br> `` `---` `` |
| 标题 | `` `# Level 1 heading` `` <br> `` `## Level 2 heading` `` <br> `` `### Level 3 heading` `` <br> `` `...` `` |
| 引用块 | 以“>”开头的行将被渲染为引用块。 <br> `` `> Text here is indented and offset` `` <br> `` `> from the main text body.` `` |

## 第1章 ■ Python计算入门

表1-2.（续）

| 函数 | 语法示例 |
| :--- | :--- |
| 无序列表 | * 项目一<br>* 项目二<br>* 项目三 |
| 有序列表 | 1. 项目一<br>2. 项目二<br>3. 项目三 |
| 图片 | ![替代文本](image-file.png)⁹<br>或<br>![替代文本](http://www.example.com/image.png) |
| 内联LaTeX公式 | $\LaTeX$ |
| 显示的LaTeX公式（居中并另起一行） | $$\LaTeX$$ 或 \begin{env}...\end{env}，其中env可以是LaTeX环境，如equation、eqnarray、align等。 |

Markdown单元格也可以包含HTML代码，Jupyter Notebook界面会将其显示为渲染后的HTML。这是Jupyter Notebook一个非常强大的功能。其缺点是，此类HTML代码无法使用nbconvert工具（参见本章后续章节）转换为其他格式，例如PDF。因此，通常最好尽可能使用Markdown格式，仅在必要时才使用HTML。

关于MathJax和Markdown的更多信息，请分别访问项目网页www.mathjax.com和http://daringfireball.net/projects/markdown。

##### 丰富输出显示

笔记本单元格中最后一条语句产生的结果通常会显示在相应的输出单元格中，就像在标准Python解释器或IPython控制台中一样。默认的输出单元格格式是对象的字符串表示，例如由`__repr__`方法生成。然而，笔记本环境支持更丰富的输出格式，因为它原则上允许在输出单元格区域显示任意HTML。`IPython.display`模块提供了多个类和函数，使得在笔记本中以编程方式呈现格式化输出变得容易。例如，`Image`类提供了一种在笔记本中显示来自本地文件系统或在线资源的图像的方法，如图1-7所示。同一模块中其他有用的类包括用于渲染HTML代码的`HTML`和用于渲染LaTeX表达式的`Math`。`display`函数可以显式请求在输出区域渲染并显示一个对象。

```
[1]: from IPython.display import display, Image, HTML, Math

[2]: Image(url='http://python.org/images/python-logo.gif')

[2]:
```

![](img/c21a613daf57e966c53c70908dccca0c_36_0.png)

图1-7. 一个丰富的Jupyter Notebook输出单元格格式化示例，其中使用`Image`类在单元格输出区域显示了一张图片

⁹路径/文件名相对于笔记本目录。

图1-8展示了如何使用`HTML`类在笔记本中渲染HTML代码的示例。这里，我们首先构建一个包含HTML代码的字符串，该代码用于显示一个包含Python库版本信息的表格。然后，通过创建`HTML`类的实例，将此HTML代码渲染到输出单元格区域。由于此语句是相应输入单元格中的最后一条（也是唯一一条）语句，Jupyter会在输出单元格区域渲染该对象的表示。

```
[3]: import scipy, numpy, matplotlib
modules = [numpy, matplotlib, scipy]
row = "<tr> <td>%s</td> <td>%s</td> </tr>"
rows = "\n".join([row % (module.__name__, module.__version__) for module in modules])
s = "<table> <tr><th>Library</th><th>Version</th> </tr> %s</table>" % rows
```

```
[4]: s
```

```
[4]: '<table> <tr><th>Library</th><th>Version</th> </tr> <tr> <td>numpy</td> <td>1.25.2</td> </tr>\n<tr> <td>matplotlib</td> <td>3.7.1</td> </tr>\n<tr> <td>scipy</td> <td>1.11.1</td> </tr></table>'
```

```
[5]: HTML(s)
```

| 库 | 版本 |
|---|---|
| numpy | 1.25.2 |
| matplotlib | 3.7.1 |
| scipy | 1.11.1 |

**图1-8.** *丰富的Jupyter Notebook输出单元格格式化示例，其中使用`HTML`类渲染并显示了一个包含模块版本信息的HTML表格*

要使对象以HTML格式表示显示，我们只需在类定义中添加一个名为`_repr_html_`的方法。例如，我们可以轻松实现自己原始版本的`HTML`类，并使用它来渲染与前面示例相同的HTML代码，如图1-9所示。

```
[6]: class HTMLDisplayer(object):
        def __init__(self, code):
            self.code = code

        def _repr_html_(self):
            return self.code
```

```
[7]: HTMLDisplayer(s)
```

| 库 | 版本 |
|---|---|
| numpy | 1.25.2 |
| matplotlib | 3.7.1 |
| scipy | 1.11.1 |

**图1-9.** *如何在Jupyter Notebook中渲染HTML代码的示例，使用了一个实现了`_repr_html_`方法的类*

除了前面文本中显示的`_repr_html_`之外，Jupyter还支持大量的表示方法，例如`_repr_png_`、`_repr_svg_`和`_repr_latex_`等。前两者可以在笔记本输出单元格中生成和显示图形，例如Matplotlib库就使用了它们（参见以下交互式示例和第4章）。使用`_repr_latex_`方法的`Math`类可以在Jupyter Notebook中渲染数学公式。这在科学和技术应用中非常有用。图1-10展示了如何使用`Math`类和`_repr_latex_`方法渲染公式的示例。

```
[8]: Math(r'\hat{H} = -\frac{1}{2}\epsilon \hat{\sigma}_z-\frac{1}{2}\delta \hat{\sigma}_x')

[8]: $\hat{H} = -\frac{1}{2}\epsilon\hat{\sigma}_z - \frac{1}{2}\delta\hat{\sigma}_x$

[9]: class QubitHamiltonian(object):
        def __init__(self, epsilon, delta):
            self.epsilon = epsilon
            self.delta = delta

        def _repr_latex_(self):
            return "$\hat{H} = -%.2f\hat{\sigma}_z-%.2f\hat{\sigma}_x$" % \n                (self.epsilon/2, self.delta/2)

[10]: QubitHamiltonian(0.5, 0.25)

[10]: $\hat{H} = -0.25\hat{\sigma}_z - 0.12\hat{\sigma}_x$
```

**图1-10.** 使用`Math`类渲染LaTeX公式的示例，以及如何使用`_repr_latex_`方法生成对象的LaTeX格式表示

通过使用Jupyter识别的各种表示方法或`IPython.display`模块中的便捷类，我们在塑造Jupyter Notebook中结果的可视化方式方面具有极大的灵活性。然而，可能性不止于此：Jupyter Notebook的一个激动人心的特性是，可以创建交互式应用程序，实现前端和后端内核之间的双向通信，例如使用小部件（UI组件）库或直接使用JavaScript和HTML。例如，使用`ipywidgets`库中的`interact`函数，我们可以非常轻松地创建一个交互式图表，该图表接受一个由UI滑块确定的输入参数，如图1-11所示。

```
[11]: import matplotlib.pyplot as plt
import numpy as np
from scipy import stats

def f(mu):
    X = stats.norm(loc=mu, scale=np.sqrt(mu))
    N = stats.poisson(mu)
    x = np.linspace(0, X.ppf(0.999))
    n = np.arange(0, x[-1])

    fig, ax = plt.subplots()
    ax.plot(x, X.pdf(x), color='black', lw=2, label="Normal($\mu=%d, \sigma^2=%d$)" % (mu, mu))
    ax.bar(n, N.pmf(n), align='edge', label=r"Poisson($\lambda=%d$)" % mu)
    ax.set_ylim(0, X.pdf(x).max() * 1.25)
    ax.legend(loc=2, ncol=2)
    plt.close(fig)
    return fig
```

```
[12]: from ipywidgets import interact
import ipywidgets as widgets
```

```
[13]: interact(f, mu=widgets.FloatSlider(min=1.0, max=20.0, step=1.0));
```

![](img/c21a613daf57e966c53c70908dccca0c_39_0.png)

**图1-11.** *使用IPython小部件`interact`创建的交互式应用程序示例。interact小部件提供了一个滑块UI元素，允许更改输入参数的值。当滑块被拖动时，提供的函数会被重新计算，在本例中，这会渲染一个新的图表*

图1-11中的示例绘制了正态分布和泊松分布的分布函数，其中分布的均值和方差取自`interact`函数创建的UI对象的输入。来回移动滑块可以显示正态分布和泊松分布（具有相等的方差）如何随着分布均值的增加而相互接近，以及它们在均值较小时的行为有多么不同。像这样的交互式图表是建立直觉和探索计算问题的绝佳工具，而Jupyter Notebook是此类研究的绝佳推动者。¹⁰

¹⁰ 有关如何使用Jupyter和IPython小部件创建交互式应用程序的更多信息，请参阅ipywidgets库的文档 [https://ipywidgets.readthedocs.io/en/latest](https://ipywidgets.readthedocs.io/en/latest)。

##### nbconvert

Jupyter Notebook 可以使用 `nbconvert` 应用程序转换为多种不同的只读格式，该应用程序可通过在命令行中调用 `nbconvert` 来启动。支持的格式包括但不限于 PDF 和 HTML。当需要与同事共享笔记本或在线发布时，将 Jupyter Notebook 转换为 PDF 或 HTML 非常有用，因为读者不一定需要运行代码，而主要是查看笔记本中包含的结果。

##### HTML

在笔记本 Web 应用程序中，菜单选项 File ▶ Download as ▶ HTML 可以生成一个表示笔记本静态视图的 HTML 文档。也可以使用 `nbconvert` 应用程序从命令提示符生成 HTML 文档。例如，可以使用以下命令将名为 `Notebook.ipynb` 的笔记本转换为 HTML。

```
$ nbconvert --to html Notebook.ipynb
```

这将生成一个 HTML 页面，其样式表和 JavaScript 资源（从公共 CDN 服务器加载）是自包含的，可以直接在线发布。但是，使用 Markdown 或 HTML 标签的图像资源不包含在内，必须与生成的 HTML 文件一起分发。

对于 Jupyter Notebook 的公共在线发布，Jupyter 项目提供了一个名为 `nbviewer` 的便捷网络服务，可在 http://nbviewer.org 访问。通过向其提供公共笔记本文件的 URL，`nbviewer` 应用程序会自动将笔记本转换为 HTML 并显示结果。这种发布 Jupyter Notebook 的方式有许多好处之一是，笔记本作者只需要维护一个文件——笔记本文件本身——当它被更新并上传到其在线位置时，由 `nbviewer` 提供的笔记本静态视图也会自动更新。但是，它需要将源笔记本发布在可公开访问的 URL 上，因此只能用于公共共享。

> 提示 Jupyter 项目维护着一个 Wiki 页面，索引了许多在线发布的有趣 Jupyter Notebook，地址为 http://github.com/jupyter/jupyter/wiki#a-gallery-of-interesting-Jupyter-Notebooks。这些笔记本演示了 IPython 和 Jupyter 的许多更高级功能。它们可以成为学习更多关于 Jupyter Notebook 以及这些笔记本涵盖的许多主题的绝佳资源。

##### PDF

将 Jupyter Notebook 转换为 PDF 格式需要先将笔记本转换为 LaTeX，然后将 LaTeX 文档编译为 PDF 格式。要进行 LaTeX 到 PDF 的转换，系统上必须有可用的 LaTeX 环境（有关如何安装这些工具的说明，请参见附录 A）。`nbconvert` 应用程序可以使用 `--to pdf` 参数一次性完成笔记本到 LaTeX 和 LaTeX 到 PDF 的转换（可以使用 `--to latex` 参数获取中间的 LaTeX 源代码）。

```
$ nbconvert --to pdf Notebook.ipynb
```

生成文档的样式可以使用 `--template` 名称参数指定，其中内置模板包括 `base`、`article` 和 `report`（这些模板可以在安装 Jupyter 的 `nbconvert/templates/latex` 目录中找到）。扩展现有模板之一可以轻松自定义生成文档的外观。例如，在 LaTeX 中，通常包含 Jupyter Notebook 中没有的额外文档信息，例如文档标题（如果与笔记本文件名不同）和文档作者。可以通过创建自定义模板将这些信息添加到由 nbconvert 应用程序生成的 LaTeX 文档中。例如，以下模板扩展了内置模板 article 并覆盖了标题和作者块。

```
((*- extends 'article.tplx' -*))
((* block title *)) \title{Document title} ((* endblock title *))
((* block author *)) \author{Author's Name} ((* endblock author *))
```

假设此模板存储在名为 custom_template.tplx 的文件中，可以使用以下命令使用此自定义模板将笔记本转换为 PDF 格式。

```
$ nbconvert --to pdf --template custom_template.tplx Notebook.ipynb
```

结果是 LaTeX 和 PDF 文档，其中标题和作者字段按照模板中的要求设置。

### Python

使用 nbconvert 应用程序和 python 格式，可以将基于 JSON 文件格式的 Jupyter Notebook 转换为 Python 代码。

```
$ nbconvert --to python Notebook.ipynb
```

这将生成 Notebook.py 文件，该文件仅包含可执行的 Python 代码（或者，如果笔记本中使用了 IPython 扩展，则是一个可通过 ipython 执行的文件）。笔记本的非代码内容也以注释的形式包含在生成的 Python 代码文件中，这些注释不会阻止 Python 解释器解释该文件。将笔记本转换为 Python 代码很有用，例如，当使用 Jupyter Notebook 开发需要导入到其他 Python 文件或笔记本中的函数和类时。

### Spyder：一个集成开发环境

集成开发环境是一个增强的文本编辑器，具有代码执行、文档和调试等功能。许多免费和商业 IDE 环境对基于 Python 的项目都有良好的支持。Spyder¹¹ 是一个优秀的免费 IDE，特别适合使用 Python 进行计算和数据分析。本节的其余部分将重点介绍 Spyder 并进一步探讨其功能。但是，还有许多其他合适的 IDE。例如，Eclipse¹² 是一个流行且功能强大的多语言 IDE，而 Eclipse 的 PyDev¹³ 扩展提供了一个良好的 Python 环境。PyCharm¹⁴ 是另一个强大的 Python IDE，最近在 Python 开发者中获得了显著的欢迎，而 Microsoft 的 Visual Studio Code¹⁵ 是另一个不错的选择。对于之前使用过这些工具中任何一个的读者来说，它们可以成为进行计算工作的高效且熟悉的环境。

¹¹ https://spyder-ide.org
¹² http://www.eclipse.org
¹³ http://pydev.org
¹⁴ http://www.jetbrains.com/pycharm
¹⁵ https://code.visualstudio.com

## 第 1 章 ■ 使用 Python 进行计算简介

然而，Spyder IDE 是专门为 Python 编程创建的，特别是用于使用 Python 进行科学计算。因此，它具有对交互式和探索性计算有用的功能，最显著的是与 IPython 控制台直接集成在 IDE 中。Spyder 用户界面由几个可选窗格组成，可以在 IDE 应用程序中以不同方式排列。以下是最重要的窗格。

- 源代码编辑器
- Python 和 IPython 解释器以及系统 shell 的控制台
- 对象检查器，用于显示 Python 对象的文档
- 变量资源管理器
- 文件资源管理器
- 命令历史记录
- 性能分析器

每个窗格都可以根据用户的偏好和需求，使用 View ▶ Panes 菜单配置为显示或隐藏。此外，窗格可以组织在选项卡组中。在默认布局中，显示三个窗格组。左侧窗格组包含源代码编辑器。右上窗格组包含变量资源管理器、文件资源管理器和对象检查器。右下窗格组包含 Python 和 IPython 控制台。

在 shell 提示符下运行 `spyder` 命令将启动 Spyder IDE。图 1-12 显示了 Spyder 应用程序默认布局的屏幕截图。

![](img/c21a613daf57e966c53c70908dccca0c_42_0.png)

图 1-12. Spyder IDE 应用程序的屏幕截图。代码编辑器在左侧面板，右上侧面板显示对象检查器（帮助查看器），右下侧面板显示 IPython 控制台

#### 源代码编辑器

Spyder 中的源代码编辑器支持代码高亮、智能自动补全、同时处理多个打开的文件、括号匹配、缩进指导以及许多其他现代源代码编辑器应有的功能。使用 IDE 的额外好处是，编辑器中的代码可以运行——整体运行（快捷键 F5）或选择运行（快捷键 F9）——在附加的 Python 或 IPython 控制台中，这些控制台在连续运行之间保持会话。

此外，Spyder 编辑器对使用 pylint、pyflakes 和 pep8 进行静态代码检查提供了非常有用的支持，这些是分析 Python 源代码并报告未定义符号、语法错误、编码风格违规等错误的外部工具。这些警告和错误以黄色三角形加感叹号的形式逐行显示在编辑器的左边缘，紧挨着行号。静态代码检查在 Python 编程中极其重要。由于 Python 是一种解释型和惰性求值的语言，像未定义符号这样的简单错误可能直到有问题的代码行到达运行时才会被发现。对于很少使用的代码路径，有时这样的错误可能很难发现。Spyder 编辑器中的实时静态代码检查和编码风格检查可以在首选项窗口中激活和停用（macOS 上为 Spyder ▶ Preferences，Linux 和 Windows 上为 Tools ▶ Preferences）。在 Completion and Linting 部分，我建议在“Code style and formatting”选项卡中选中“Enable code style linting”。

> **提示** Python 语言功能多样，等效的 Python 源代码可以用各种风格和方式编写。但是，已经实施了 Python 编码风格标准 PEP8，以鼓励 Python 代码具有统一的外观。我强烈建议学习 PEP8 编码风格标准并在你的代码中遵守它。PEP8 在 [www.python.org/dev/peps/pep-0008](http://www.python.org/dev/peps/pep-0008) 中有描述。

#### Spyder 中的控制台

集成的 Python 和 IPython 控制台可用于执行在文本编辑器窗口中编辑的文件或运行交互式输入的 Python 代码。当从编辑器执行 Python 源代码文件时，在脚本中创建的命名空间变量会保留在控制台的 IPython 或 Python 会话中。这是一个重要的特性，使 Spyder 成为一个交互式计算环境，而不仅仅是一个传统的 IDE 应用程序，因为它允许在脚本执行完成后探索变量的值。Spyder 支持同时打开多个 Python 和 IPython 控制台，例如，可以通过菜单选项 Consoles ▶ Open an IPython console 启动一个新的 IPython 控制台。当从编辑器运行脚本时，默认情况下，通过按 F5 或工具栏中的运行按钮，脚本在最近激活的控制台中运行。这使得可以为不同的脚本或项目维护具有独立命名空间的不同控制台。

使用 %reset 命令和 reload 函数来清除命名空间并在可能时重新加载更新的模块。如果这还不够，可以通过控制台面板右上角图标的下拉菜单重启与 IPython 控制台对应的 IPython 内核或 Python 解释器。最后，用于审计跟踪和日志记录的一个有价值的功能是，可以通过右键单击控制台窗口并在弹出菜单中选择 Save as HTML/XML，将 IPython 控制台会话导出为 HTML 文件。

¹⁶ http://www.pylint.org
¹⁷ http://github.com/PyCQA/pyflakes
¹⁸ http://pep8.readthedocs.org

## 第1章 ■ Python计算入门

#### 对象检查器

对象检查器（帮助窗格）是编写Python代码时的得力助手。它能以富文本格式显示文档字符串，这些文档字符串既包括使用编辑器创建的源代码中定义的对象，也包括系统上安装的库模块中定义的符号。对象检查器面板顶部的对象文本框可用于输入模块、函数或类的名称，以显示其文档字符串。模块和符号无需导入本地命名空间，即可使用对象检查器显示其文档字符串。编辑器或控制台中对象的文档也可以通过在对象检查器中打开，只需用光标选中对象并使用快捷键Ctrl-i（macOS中为Cmd-i）。甚至可以在输入可调用对象的左括号时，自动显示其文档字符串。这能立即提醒可调用对象的参数及其顺序，从而极大地提升工作效率。要激活此功能，请导航至“首选项”窗口中的“帮助”页面，并勾选“自动连接”部分中的复选框。

## 总结

本章介绍了用于科学和技术计算的Python环境。实际上，这是一个由计算库和工具组成的生态系统，不仅包括Python软件，还涵盖从底层数值计算库到图形用户界面应用程序和Web应用程序的所有内容。在这个多语言生态系统中，Python是将所有这些整合成一个连贯且高效的计算环境的核心语言。IPython是Python计算环境的核心组件，我们在介绍Jupyter Notebook和Spyder IDE提供的更高级用户环境之前，简要概述了其一些最重要的功能。大多数探索性和交互式计算都是在这些工具中进行的。本书的其余部分将重点介绍使用Python库进行计算，并假设我们正在使用IPython、Jupyter Notebook或Spyder提供的环境之一。

## 延伸阅读

Jupyter Notebook是一个功能特别丰富的交互式计算平台，也是一个开发非常活跃的软件。Jupyter Notebook最近的发展之一是其小部件系统，该系统由用户界面组件组成，可用于在显示笔记本的浏览器中创建交互式界面。本书简要介绍了Jupyter小部件，但它是Jupyter项目中一个非常有趣且发展迅速的部分，我强烈建议探索其在交互式计算中的潜在应用。Jupyter Notebook小部件的文档非常完善，可访问 https://ipywidgets.readthedocs.io/en/latest。Cyrille Rossant关于此主题有两本非常有趣的书，我强烈推荐：*Learning IPython for Interactive Computing and Data Visualization*（Packt，2013）和*IPython Interactive Computing and Visualization Cookbook*（Packt，2014）。

## 第2章

## 向量、矩阵和多维数组

向量、矩阵和更高维度的数组是数值计算中的基本工具。它们使我们能够高效地表示和操作数据，特别是当需要对一组输入值重复进行计算时。通过将计算表述为数组操作，我们可以执行向量化¹计算，通过对数组数据应用批量操作，消除了对数组元素进行许多显式循环的需要。向量化计算产生更简洁、更易于维护的代码，并允许将数组操作的实现委托给更高效的底层库。因此，向量化计算可以比顺序逐个元素的计算快得多。这在像Python这样的解释型语言中尤为重要，因为逐个元素地循环遍历数组会带来显著的性能开销。

在Python的科学计算环境中，NumPy库提供了用于处理数组的高效数据结构。NumPy的核心是用C语言实现的，提供了用于操作和处理数组的高效函数。乍一看，NumPy数组可能类似于Python的列表数据结构。但一个重要的区别是，Python列表是对象的通用容器，而NumPy数组是同质的、固定大小的类型化数组。同质意味着数组中的所有元素都具有相同的数据类型。固定大小意味着数组不能调整大小（除非创建一个新数组）。由于这些以及其他原因，作用于NumPy数组的操作和函数可以比使用Python列表的操作和函数高效得多。除了数组的数据结构外，NumPy还提供了大量可在这些数据结构上操作的基本运算符和函数。它还包括实现更高级算法的子模块，例如线性代数和快速傅里叶变换。

本章首先介绍NumPy中数组的基本数据结构，包括创建它们的几种方式。接下来，让我们看看操作数组和使用数组进行计算的方法。NumPy的多维数据数组是几乎所有Python数值库的基础。因此，花时间熟悉NumPy并理解其工作原理非常重要。

¹ 许多现代处理器提供对数组进行操作的指令。这些也被称为向量化操作，但这里的向量化指的是基于数组的高级操作，无论它们在处理器级别是如何实现的。

NumPy NumPy库提供了用于表示各种丰富数组的数据结构，以及用于操作此类数组的方法和函数。NumPy为几乎所有Python的科学或技术库提供了数值后端。它是科学Python生态系统中非常重要的一部分。在撰写本文时，NumPy的最新版本是1.24.2。有关NumPy的更多信息，请访问 [www.numpy.org](http://www.numpy.org)。

## 导入模块

要使用NumPy库，我们需要将其导入程序中。按照惯例，numpy模块以别名np导入，如下所示。

```
In [1]: import numpy as np
```

之后，我们可以使用np命名空间访问numpy模块中的函数和类。在本书中，假设NumPy模块是以这种方式导入的。

## NumPy数组对象

NumPy库的核心是用于表示同质数据多维数组的数据结构。同质指的是数组中的所有元素都具有相同的数据类型。² NumPy中多维数组的主要数据结构是ndarray类。除了存储在数组中的数据外，该数据结构还包含重要的元数据，例如形状、大小、数据类型和其他属性。表2-1详细描述了这些属性。完整的属性列表及其描述可在ndarray文档字符串中找到，可通过在Python解释器中调用help(np.ndarray)或在IPython控制台中使用np.ndarray?来访问。

表2-1. ndarray类的基本属性

| 属性 | 描述 |
| --- | --- |
| shape | 一个元组，包含数组每个维度（轴）的元素数量（即长度） |
| size | 数组中元素的总数 |
| ndim | 维度（轴）的数量 |
| nbytes | 用于存储数据的字节数 |
| dtype | 数组中元素的数据类型 |

以下示例演示了如何访问ndarray类实例data的这些属性。

```
In [2]: data = np.array([[1, 2], [3, 4], [5, 6]])
```

² 对于Python列表，这不一定是必需的，因此它们可以是异质的。

在 [3] 中：`type(data)`
输出 [3]：`numpy.ndarray`
在 [4] 中：`data`
输出 [4]：`array([[1, 2], [3, 4], [5, 6]])`
在 [5] 中：`data.ndim`
输出 [5]：`2`
在 [6] 中：`data.shape`
输出 [6]：`(3, 2)`
在 [7] 中：`data.size`
输出 [7]：`6`
在 [8] 中：`data.dtype`
输出 [8]：`dtype('int64')`
在 [9] 中：`data.nbytes`
输出 [9]：`48`

这里的 `ndarray` 实例 `data` 是通过 `np.array` 函数从一个嵌套的 Python 列表创建的。本章后续将介绍更多从数据创建 `ndarray` 实例的方法以及各种规则。在前面的示例中，数据是一个二维数组（`data.ndim`），其形状为 3 × 2，如 `data.shape` 所示，总共包含六个元素（`data.size`），类型为 `int64`（`data.dtype`），总大小为 48 字节（`data.nbytes`）。

### 数据类型

在上一节中，我们遇到了 `ndarray` 对象的 `dtype` 属性。该属性描述了数组内元素的数据类型。由于数组是同构的，所有元素都具有相同的数据类型。NumPy 支持的基本数值数据类型如表 2-2 所示。它也支持非数值数据类型，例如字符串、对象和用户定义的复合类型。

*表 2-2. NumPy 中可用的基本数值数据类型*

| dtype | 变体 | 描述 |
| :--- | :--- | :--- |
| int | int8, int16, int32, int64 | 整数 |
| uint | uint8, uint16, uint32, uint64 | 无符号（非负）整数 |
| bool | bool | 布尔值（True 或 False） |
| float | float16, float32, float64, float128 | 浮点数 |
| complex | complex64, complex128, complex256 | 复数浮点数 |

对于数值计算，最重要的数据类型是 `int`（用于整数）、`float`（用于浮点数）和 `complex`（用于复数浮点数）。每种数据类型都有不同的大小，例如 `int32` 表示 32 位整数，`int64` 表示 64 位整数，等等。这比标准 Python 类型提供了更细粒度的数据类型控制，后者仅为整数和浮点数各提供一种类型。在处理数据类型时，通常不必显式选择位大小。然而，通常需要明确选择是使用整数、浮点数还是复数值的数组。

以下示例演示了如何使用 `dtype` 属性生成包含整数、浮点数和复数值元素的数组。

# 第 2 章 ■ 向量、矩阵和多维数组

```
In [10]: np.array([1, 2, 3], dtype=int)
Out[10]: array([1, 2, 3])
In [11]: np.array([1, 2, 3], dtype=float)
Out[11]: array([ 1.,  2.,  3.])
In [12]: np.array([1, 2, 3], dtype=complex)
Out[12]: array([ 1.+0.j,  2.+0.j,  3.+0.j])
```

一旦创建了 NumPy 数组，其 `dtype` 就无法更改，除非创建一个类型转换后的新数组副本。类型转换数组很简单，可以使用 `np.array` 函数完成。

```
In [13]: data = np.array([1, 2, 3], dtype=float)
In [14]: data
Out[14]: array([ 1.,  2.,  3.])
In [15]: data.dtype
Out[15]: dtype('float64')
In [16]: data = np.array(data, dtype=int)
In [17]: data.dtype
Out[17]: dtype('int64')
In [18]: data
Out[18]: array([1, 2, 3])
```

或者，可以使用 `ndarray` 类的 `astype` 方法完成。

```
In [19]: data = np.array([1, 2, 3], dtype=float)
In [20]: data
Out[20]: array([ 1.,  2.,  3.])
In [21]: data.astype(int)
Out[21]: array([1, 2, 3])
```

在使用 NumPy 数组进行计算时，如果操作需要，数据类型可能会从一种类型转换为另一种类型。例如，当将浮点值数组和复数值数组相加时，结果是一个复数值数组。

```
In [22]: d1 = np.array([1, 2, 3], dtype=float)
In [23]: d2 = np.array([1, 2, 3], dtype=complex)
In [24]: d1 + d2
Out[24]: array([ 2.+0.j,  4.+0.j,  6.+0.j])
In [25]: (d1 + d2).dtype
Out[25]: dtype('complex128')
```

在某些情况下，根据应用程序及其要求，必须创建数据类型设置适当的数组，例如 `int` 或 `complex`。默认类型是 `float`。考虑以下示例。

```
In [26]: np.sqrt(np.array([-1, 0, 1]))
Out[26]: RuntimeWarning: invalid value encountered in sqrt
array([ nan,  0.,  1.])
In [27]: np.sqrt(np.array([-1, 0, 1], dtype=complex))
Out[27]: array([ 0.+1.j,  0.+0.j,  1.+0.j])
```

这里，使用 `np.sqrt` 函数计算数组中每个元素的平方根，根据数组的数据类型会得到不同的结果。只有当数组的数据类型为 `complex` 时，-1 的平方根才会得到虚数单位（在 Python 中表示为 `1j`）。

### 实部和虚部

无论 `dtype` 属性的值如何，所有 NumPy 数组实例都具有 `real` 和 `imag` 属性，分别用于提取数组的实部和虚部。

```
In [28]: data = np.array([1, 2, 3], dtype=complex)
In [29]: data
Out[29]: array([ 1.+0.j,  2.+0.j,  3.+0.j])
In [30]: data.real
Out[30]: array([ 1.,  2.,  3.])
In [31]: data.imag
Out[31]: array([ 0.,  0.,  0.])
```

函数 `np.real` 和 `np.imag` 也提供相同的功能，它们也可以应用于其他类数组对象，例如 Python 列表。请注意，Python 支持复数，并且 `imag` 和 `real` 属性也可用于 Python 标量。

### 数组数据在内存中的顺序

多维数组在内存中存储为连续的数据。在这种内存段中安排数组元素有自由选择的空间。考虑一个包含行和列的二维数组：一种可能的存储方式是将行一个接一个地存储，另一种同样有效的方法是将列一个接一个地存储。前者称为行优先格式，后者称为列优先格式。使用行优先还是列优先是一个约定问题。例如，C 编程语言使用行优先格式，而 Fortran 使用列优先格式。在创建或重塑数组时，可以使用关键字参数 `order='C'` 指定 NumPy 数组以行优先格式存储，使用关键字参数 `order='F'` 指定以列优先格式存储。默认格式是行优先。当 NumPy 数组用于与用 C 和 Fortran 编写的软件接口时，NumPy 数组的 'C' 或 'F' 排序特别相关，在使用 Python 进行数值计算时经常需要这样做。

行优先和列优先排序是将用于寻址元素的索引映射到数组内存段中元素偏移量的策略的特殊情况。通常，NumPy 数组属性 `ndarray.strides` 精确定义了这种映射是如何完成的。`strides` 属性是一个元组，其长度与数组的轴（维度）数量相同。`strides` 中的每个值都是在计算给定索引表达式的内存偏移量（以字节为单位）时，相应轴的索引乘以的因子。

例如，考虑一个形状为 (2, 3) 的 C 顺序数组 A，它对应于一个二维数组，第一维和第二维分别有 2 个和 3 个元素。如果数据类型是 `int32`，则每个元素使用 4 字节，因此数组的总内存缓冲区使用 2 × 3 × 4 = 24 字节。该数组的 `strides` 属性是 (4 × 3, 4 × 1) = (12, 4)，因为在 `A[n, m]` 中，`m` 的每次增加都会使内存偏移量增加一个元素，即 4 字节。同样，`n` 的每次增加会使内存偏移量增加三个元素或 12 字节（因为数组的第二维长度为 3）。另一方面，如果相同的数组以 'F' 顺序存储，则 `strides` 将是 (4, 8)。使用 `strides` 来描述数组索引到数组内存偏移量的映射是巧妙的，因为它可以用来描述不同的映射策略，并且许多常见的数组操作，例如转置，可以通过简单地更改 `strides` 属性来实现，这可以消除在内存中移动数据的需要。仅需要更改 `strides` 属性的操作会产生新的 `ndarray` 对象，这些对象引用与原始数组相同的数据。这样的数组称为视图。为了提高效率，NumPy 在对数组应用操作时力求创建视图而不是副本。这通常是一件好事，但重要的是要意识到某些数组操作会产生视图而不是新的独立数组，因为修改它们的数据也会修改原始数组的数据。本章后续将介绍几个这种行为的示例。

## 创建数组

上一节介绍了 NumPy 用于表示数组的基本数据结构 `ndarray` 类及其基本属性。本节重点介绍 NumPy 库中可以创建 `ndarray` 实例的函数。

数组可以通过多种方式生成，具体取决于它们的属性和所使用的应用程序。例如，正如我们在上一节中看到的，初始化 `ndarray` 实例的一种方法是对 Python 列表使用 `np.array` 函数，该列表可以显式定义。然而，这种方法仅限于小数组。在许多情况下，需要生成元素遵循某些给定规则的数组，例如用常数值、递增整数、均匀间隔的数字、随机数等填充。在其他情况下，我们可能需要从存储在文件中的数据创建数组。需求多种多样，NumPy 库提供了一套全面的函数，用于以各种方式创建数组。本节将更详细地介绍其中的许多函数。完整列表请参阅 NumPy 参考手册或通过键入 `help(np)` 或使用自动补全 `np.<TAB>` 获取可用的文档字符串。表 2-3 总结了常用的数组生成函数。

### 表 2-3. NumPy 数组生成函数总结

| 函数名 | 数组类型 |
| :--- | :--- |
| np.array | 创建一个元素由类数组对象提供的数组，该对象可以是（嵌套的）Python 列表、元组、可迭代序列或另一个 ndarray 实例。 |
| np.zeros | 创建一个具有指定维度和数据类型、并用零填充的数组。 |
| np.ones | 创建一个具有指定维度和数据类型、并用一填充的数组。 |
| np.diag | 创建一个对角数组，其对角线上为指定值，其他位置为零。 |
| np.arange | 创建一个在指定起始值、结束值和增量值之间具有均匀间隔值的数组。 |
| np.linspace | 创建一个在指定起始值和结束值之间具有均匀间隔值的数组，使用指定数量的元素。 |
| np.logspace | 创建一个在给定起始值和结束值之间具有对数间隔值的数组。 |
| np.meshgrid | 从一维坐标向量生成坐标矩阵（及更高维坐标数组）。 |
| np.fromfunction | 创建一个数组并用给定函数指定的值填充，该函数针对给定数组大小的每个索引组合进行求值。 |
| np.fromfile | 创建一个包含来自二进制（或文本）文件数据的数组。NumPy 还提供了一个相应的函数 `np.tofile`，用于将 NumPy 数组存储到磁盘，之后可以使用 `np.fromfile` 读回。 |
| np.genfromtxt, np.loadtxt | 从从文本文件（例如逗号分隔值 (CSV) 文件）读取的数据创建数组。`np.genfromtxt` 函数还支持包含缺失值的数据文件。 |
| np.random.rand | 生成一个包含在 0 和 1 之间均匀分布的随机数的数组。`np.random` 模块中还提供其他类型的分布。 |

### 从列表和其他类数组对象创建数组

使用 `np.array` 函数，可以从显式的 Python 列表、可迭代表达式和其他类数组对象（例如其他 ndarray 实例）构建 NumPy 数组。例如，要从 Python 列表创建一维数组，我们只需将 Python 列表作为参数传递给 `np.array` 函数。

```
In [32]: np.array([1, 2, 3, 4])
Out[32]: array([ 1, 2, 3, 4])
In [33]: data.ndim
Out[33]: 1
In [34]: data.shape
Out[34]: (4,)
```

我们可以使用嵌套的 Python 列表来创建一个二维数组，其数据与上一个示例相同。

```
In [35]: np.array([[1, 2], [3, 4]])
Out[35]: array([[1, 2],
               [3, 4]])
In [36]: data.ndim
Out[36]: 2
In [37]: data.shape
Out[37]: (2, 2)
```

### 用常量值填充的数组

函数 `np.zeros` 和 `np.ones` 分别创建并返回用零和一填充的数组。它们的第一个参数是一个整数或一个元组，描述数组每个维度的元素数量。例如，要创建一个 2 × 3 的零填充数组和一个长度为 4 的一填充数组，我们可以使用以下代码。

```
In [38]: np.zeros((2, 3))
Out[38]: array([[ 0., 0., 0.],
               [ 0., 0., 0.]])
In [39]: np.ones(4)
Out[39]: array([ 1., 1., 1., 1.])
```

与其他数组生成函数一样，`np.zeros` 和 `np.ones` 函数也接受一个可选的关键字参数，用于指定数组中元素的数据类型。默认情况下，数据类型为 `float64`，可以通过显式指定 `dtype` 参数更改为所需的类型。

```
In [40]: data = np.ones(4)
In [41]: data.dtype
Out[41]: dtype('float64')
In [42]: data = np.ones(4, dtype=np.int64)
In [43]: data.dtype
Out[43]: dtype('int64')
```

可以通过创建一个用一填充的数组，然后将该数组乘以所需的填充值来生成一个用任意常量值填充的数组。但是，NumPy 还提供了 `np.full` 函数，可以一步完成此操作。以下两种构建包含十个元素的数组的方法（在此示例中初始化为数值 5.4）产生相同的结果。然而，`np.full` 稍微更高效，因为它避免了乘法运算。

```
In [44]: x1 = 5.4 * np.ones(10)
In [45]: x2 = np.full(10, 5.4)
```

也可以使用 `np.fill` 函数用常量值填充现有数组，该函数接受一个数组和一个值作为参数，并将数组中的所有元素设置为给定值。以下两种创建数组的方法给出相同的结果。

```
In [46]: x1 = np.empty(5)
In [47]: x1.fill(3.0)
In [48]: x1
Out[48]: array([ 3., 3., 3., 3., 3.])
In [49]: x2 = np.full(5, 3.0)
In [50]: x2
Out[50]: array([ 3., 3., 3., 3., 3.])
```

最后一个示例还使用了 `np.empty` 函数，该函数生成一个具有未初始化值的给定大小的数组。此函数仅在可以通过其他方式保证所有元素初始化的情况下使用，例如显式循环遍历数组元素或另一个显式赋值。本章后面将更详细地描述此函数。

### 用增量序列填充的数组

在数值计算中，经常需要具有起始值和结束值之间均匀间隔值的数组。NumPy 提供了两个类似的函数来创建此类数组：`np.arange` 和 `np.linspace`。这两个函数都接受三个参数，其中前两个参数是起始值和结束值。`np.arange` 的第三个参数是增量，而对于 `np.linspace`，它是数组中的总点数。

例如，我们可以使用以下任一方法生成值在 0 到 10 之间、增量为 1 的数组。

```
In [51]: np.arange(0.0, 11, 1)
Out[51]: array([ 0., 1., 2., 3., 4., 5., 6., 7., 8., 9., 10.])
In [52]: np.linspace(0, 10, 11)
Out[52]: array([ 0., 1., 2., 3., 4., 5., 6., 7., 8., 9., 10.])
```

但是，请注意 `np.arange` 不包含结束值 (11)，而默认情况下 `np.linspace` 包含（尽管可以使用可选的 `endpoint` 关键字参数更改此行为）。使用 `np.arange` 还是 `np.linspace` 主要是个人偏好的问题，但通常建议在增量为非整数时使用 `np.linspace`。

### 用对数序列填充的数组

`np.logspace` 函数类似于 `np.linspace`，但数组中元素之间的增量是对数分布的，并且起始值和结束值的前两个参数是可选 `base` 关键字参数（默认为 10）的幂。例如，我们可以使用以下代码生成一个在 1 到 100 之间具有对数分布值的数组。

```
In [53]: np.logspace(0, 2, 5)  # 5 data points between 10**0=1 to 10**2=100
Out[53]: array([ 1. , 3.16227766, 10. , 31.6227766 , 100.])
```

### 网格数组

可以使用 `np.meshgrid` 函数生成多维坐标网格。给定两个一维坐标数组（即包含沿给定维度的一组坐标的数组），我们可以使用 `np.meshgrid` 函数生成二维坐标数组。以下示例对此进行了说明。

```
In [54]: x = np.array([-1, 0, 1])
In [55]: y = np.array([-2, 0, 2])
In [56]: X, Y = np.meshgrid(x, y)
In [57]: X
Out[57]: array([[-1,  0,  1],
               [-1,  0,  1],
               [-1,  0,  1]])
In [58]: Y
Out[58]: array([[-2, -2, -2],
               [ 0,  0,  0],
               [ 2,  2,  2]])
```

二维坐标数组（如本例中的 X 和 Y）的一个常见用途是在两个变量 $x$ 和 $y$ 上求值函数。例如，这可用于绘制颜色图和等高线图。要对上一节中 x 和 y 数组的所有值组合求值表达式 $(x + y)^2$，我们可以使用二维坐标数组 X 和 Y。

```
In [59]: Z = (X + Y) ** 2
In [60]: Z
Out[60]: array([[9, 4, 1],
               [1, 0, 1],
               [1, 4, 9]])
```

也可以通过将更多数组作为参数传递给 `np.meshgrid` 函数来生成更高维的坐标数组。或者，函数 `np.mgrid` 和 `np.ogrid` 也可以用于使用基于索引和切片对象的略有不同的语法生成坐标数组。有关详细信息，请参阅它们的文档字符串或 NumPy 文档。

### 创建未初始化数组

要创建一个具有特定大小和数据类型但不将数组中的元素初始化为任何特定值的数组，我们可以使用 `np.empty` 函数。使用此函数（而不是例如创建用零值元素初始化的数组的 `np.zeros`）的优点是，我们可以避免初始化步骤。如果所有元素都保证在代码的后面初始化，这可以节省一点时间，尤其是在处理大型数组时。为了说明 `np.empty` 函数的使用，请考虑以下示例。

```
In [61]: np.empty(3, dtype=float)
Out[61]: array([ 1.28822975e-231,  1.28822975e-231,  2.13677905e-314])
```

这生成了一个包含三个 float 类型元素的新数组。不能保证这些元素具有任何特定值，并且实际值会不时变化。因此，在使用数组之前，必须显式分配所有值；否则，可能会出现不可预测的错误。通常，`np.zeros` 函数是比 `np.empty` 更安全的替代方案，如果性能增益不是必需的，最好使用 `np.zeros`，以最大限度地减少由于 `np.empty` 返回的数组中的未初始化值而导致的难以发现和重现的错误的可能性。

### 创建具有其他数组属性的数组

通常需要创建与另一个数组共享属性（如形状和数据类型）的新数组。NumPy 提供了一系列函数来实现此目的：`np.ones_like`、`np.zeros_like`、`np.full_like` 和 `np.empty_like`。一个典型的用例是一个函数，它接受未指定类型和大小的数组作为参数，并需要相同大小和类型的工作数组。例如，以下函数给出了这种情况的一个典型示例。def f(x):
    y = np.ones_like(x)
    # 使用 x 和 y 进行计算
    return y

在此函数体的第一行，使用 `np.ones_like` 创建了一个新数组 `y`，其结果是一个与 `x` 大小和数据类型相同、且全部填充为 1 的数组。

### 创建矩阵数组

矩阵，或二维数组，是数值计算中的一个重要案例。NumPy 的一个实用功能是能够生成常用矩阵。例如，`np.identity` 函数可以创建一个对角线为 1、其他位置为 0 的方阵。

```
In [62]: np.identity(4)
Out[62]: array([[ 1.,  0.,  0.,  0.],
               [ 0.,  1.,  0.,  0.],
               [ 0.,  0.,  1.,  0.],
               [ 0.,  0.,  0.,  1.]])
```

类似的函数 `np.eye` 可以生成对角线为 1（可选择偏移）的矩阵。以下示例进行了说明，分别生成了对角线上方和下方有非零元素的矩阵。

```
In [63]: np.eye(3, k=1)
Out[63]: array([[ 0.,  1.,  0.],
               [ 0.,  0.,  1.],
               [ 0.,  0.,  0.]])
In [64]: np.eye(3, k=-1)
Out[64]: array([[ 0.,  0.,  0.],
               [ 1.,  0.,  0.],
               [ 0.,  1.,  0.]])
```

要构造一个对角线为任意一维数组的矩阵，我们可以使用 `np.diag` 函数（它也接受可选的关键字参数 `k` 来指定对角线的偏移量），如下所示。

```
In [65]: np.diag(np.arange(0, 20, 5))
Out[65]: array([[ 0,  0,  0,  0],
               [ 0,  5,  0,  0],
               [ 0,  0, 10,  0],
               [ 0,  0,  0,  15]])
```

这里给 `np.arange` 函数提供了第三个参数，它指定了函数返回的数组中元素枚举的步长。因此，生成的数组包含值 `[0, 5, 10, 15]`，这些值通过 `np.diag` 函数插入到二维矩阵的对角线上。

第 2 章 ■ 向量、矩阵和多维数组

## 索引和切片

NumPy 数组的元素和子数组使用与 Python 列表相同的标准方括号表示法进行访问。在方括号内，使用各种不同的索引格式来选择不同类型的元素。通常，方括号内的表达式是一个元组，其中元组的每个项都是对数组每个轴（维度）上要选择的元素的规范。

### 一维数组

沿着单个轴，整数用于选择单个元素，切片用于选择元素的范围和序列。正整数用于从数组开头索引元素（索引从 0 开始），负整数用于从数组末尾索引元素，其中最后一个元素索引为 -1，倒数第二个元素索引为 -2，依此类推。

切片使用与 Python 列表相同的 `:` 符号指定。在此符号中，可以使用像 `m:n` 这样的表达式选择一系列元素，它选择从 `m` 开始到 `n - 1` 结束的元素（注意不包括第 `n` 个元素）。切片 `m:n` 也可以更明确地写为 `m : n : 1`，其中数字 1 指定应选择 `m` 和 `n` 之间的每个元素。要选择 `m` 和 `n` 之间的每隔一个元素，使用 `m : n : 2`；要选择每隔 `p` 个元素，使用 `m : n : p`，依此类推。如果 `p` 为负数，则从 `m` 到 `n + 1` 反向返回元素（这意味着在这种情况下 `m` 必须大于 `n`）。表 2-4 总结了 NumPy 数组的索引和切片操作。

表 2-4. 数组索引和切片表达式示例

| 表达式 | 描述 |
| :--- | :--- |
| a[m] | 选择索引为 `m` 的元素，其中 `m` 是整数（从 0 开始计数）。 |
| a[-m] | 选择从列表末尾数的第 `n` 个元素，其中 `m` 是整数。列表中的最后一个元素地址为 -1，倒数第二个为 -2，依此类推。 |
| a[m:n] | 选择索引从 `m` 开始到 `n - 1` 结束的元素（`m` 和 `n` 是整数）。 |
| a[:] | 选择给定轴上的所有元素。 |
| a[:n] | 选择从索引 0 开始到索引 `n - 1`（整数）的元素。 |
| a[m:] | 选择从索引 `m`（整数）开始到数组最后一个元素的元素。 |
| a[m:n:p] | 选择索引从 `m` 到 `n`（不包括）的元素，增量为 `p`。 |
| a[::-1] | 选择所有元素，顺序反转。 |

以下示例演示了 NumPy 数组的索引和切片操作。首先，考虑一个包含 0 到 10 之间整数序列的单轴（维度）数组。

```
In [66]: a = np.arange(0, 11)
In [67]: a
Out[67]: array([ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
```

注意，结束值 11 不包含在数组中。要从此数组中选择特定元素，例如第一个、最后一个和第五个元素，我们可以使用整数索引。

```
In [68]: a[0] # 第一个元素
Out[68]: 0
In [69]: a[-1] # 最后一个元素
Out[69]: 10
In [70]: a[4]  # 第五个元素，索引为 4
Out[70]: 4
```

要选择一系列元素，例如从第二个到倒数第二个元素，分别选择每个元素和每隔一个元素，我们可以使用索引切片。

```
In [71]: a[1:-1]
Out[71]: array([1, 2, 3, 4, 5, 6, 7, 8, 9])
In [72]: a[1:-1:2]
Out[72]: array([1, 3, 5, 7, 9])
```

要从数组中选择前五个和后五个元素，我们可以使用切片 `:5` 和 `-5:`；因为在 `m:n` 中如果省略 `m` 或 `n`，默认值分别是数组的开头和结尾。

```
In [73]: a[:5]
Out[73]: array([0, 1, 2, 3, 4])
In [74]: a[-5:]
Out[74]: array([6, 7, 8, 9, 10])
```

要反转数组并仅选择每隔一个值，我们可以使用切片 `::-2`，如下例所示。

```
In [75]: a[::-2]
Out[75]: array([10,  8,  6,  4,  2,  0])
```

### 多维数组

对于多维数组，上一节介绍的元素选择可以应用于每个轴（维度）。结果是一个缩减的数组，其中每个元素都符合给定的选择规则。作为一个具体示例，考虑以下二维数组。

```
In [76]: f = lambda m, n: n + 10 * m
In [77]: A = np.fromfunction(f, (6, 6), dtype=int)
In [78]: A
Out[78]: array([[ 0,  1,  2,  3,  4,  5],
       [10, 11, 12, 13, 14, 15],
       [20, 21, 22, 23, 24, 25],
       [30, 31, 32, 33, 34, 35],
       [40, 41, 42, 43, 44, 45],
       [50, 51, 52, 53, 54, 55]])
```

我们可以使用切片和整数索引的组合从此二维数组中提取列和行。

```
In [79]: A[:, 1]  # 第二列
Out[79]: array([ 1, 11, 21, 31, 41, 51])
In [80]: A[1, :]  # 第二行
Out[80]: array([10, 11, 12, 13, 14, 15])
```

通过对数组的每个轴应用切片，我们可以提取子数组（在此二维示例中为子矩阵）。

```
In [81]: A[:3, :3]  # 上半部分对角块矩阵
Out[81]: array([[ 0,  1,  2],
               [10, 11, 12],
               [20, 21, 22]])
In [82]: A[3:, :3]  # 左下非对角块矩阵
Out[82]: array([[30, 31, 32],
               [40, 41, 42],
               [50, 51, 52]])
```

使用非 1 的元素间距，可以提取由非连续元素组成的子矩阵。

```
In [83]: A[::2, ::2]  # 从 0, 0 开始每隔一个元素
Out[83]: array([[ 0,  2,  4],
               [20, 22, 24],
               [40, 42, 44]])
In [84]: A[1::2, 1::3]  # 从 1, 1 开始每隔一个和第三个元素
Out[84]: array([[11, 14],
               [31, 34],
               [51, 54]])
```

从多维数组中提取数据子集的能力是一个简单但非常强大的特性，在数据处理中有许多应用。

### 视图

使用切片操作从数组中提取的子数组是同一底层数组数据的替代*视图*。更具体地说，它们是引用与原始数组相同内存数据的数组，但具有不同的*步幅*配置。当视图中的元素被赋予新值时，原始数组的值也会更新。以下是一个示例。

```
In [85]: B = A[1:5, 1:5]
In [86]: B
Out[86]: array([[11, 12, 13, 14],
               [21, 22, 23, 24],
               [31, 32, 33, 34],
               [41, 42, 43, 44]])
In [87]: B[:, :] = 0
In [88]: A
Out[88]: array([[ 0,  1,  2,  3,  4,  5],
               [10,  0,  0,  0,  0, 15],
               [20,  0,  0,  0,  0, 25],
               [30,  0,  0,  0,  0, 35],
               [40,  0,  0,  0,  0, 45],
               [50, 51, 52, 53, 54, 55]])
```

在将数组A创建的数组B中为元素赋予新值时，我们也会修改A中的值（因为两个数组引用的是内存中的同一数据）。提取子数组得到的是视图而非新的独立数组，这一事实消除了复制数据的需要并提升了性能。当需要副本而非视图时，可以使用ndarray实例的copy方法显式复制视图。

```
In [89]: C = B[1:3, 1:3].copy()
In [90]: C
Out[90]: array([[0, 0],
       [0, 0]])
In [91]: C[:, :] = 1  # 这不会影响B，因为C是视图B[1:3, 1:3]的副本
In [92]: C
Out[92]: array([[1, 1],
       [1, 1]])
In [93]: B
Out[93]: array([[0, 0, 0, 0],
       [0, 0, 0, 0],
       [0, 0, 0, 0],
       [0, 0, 0, 0]])
```

除了ndarray类的copy属性外，还可以使用np.copy函数或等效地使用np.array函数并设置copy=True关键字参数来复制数组。

### 花式索引与布尔值索引

上一节探讨了使用整数和切片对NumPy数组进行索引以提取单个元素或元素范围。NumPy提供了另一种便捷的数组索引方法，称为花式索引。通过花式索引，可以使用另一个NumPy数组、Python列表或整数序列对数组进行索引，这些值用于选择被索引数组中的元素。为阐明此概念，请看以下示例：我们首先创建一个包含11个浮点数的NumPy数组，然后使用另一个NumPy数组（和Python列表）对该数组进行索引，以从原始数组中提取第0、2和4号元素。

```
In [94]: A = np.linspace(0, 1, 11)
Out[94]: array([ 0. ,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1. ])
In [95]: A[np.array([0, 2, 4])]
Out[95]: array([ 0. ,  0.2,  0.4])
In [96]: A[[0, 2, 4]]  # 使用Python列表索引也可以实现相同功能
Out[96]: array([ 0. ,  0.2,  0.4])
```

这种索引方法可用于多维NumPy数组的每个轴（维度）。它要求用于索引的数组或列表中的元素为整数。

NumPy数组索引的另一种变体是使用布尔值索引数组。在这种情况下，每个元素（值为True或False）指示是否从具有相应索引的列表中选择该元素。也就是说，如果布尔值索引数组中的第n个元素为True，则从被索引数组中选择第n个元素；如果值为False，则不选择第n个元素。这种索引方法在从数组中过滤元素时非常方便。例如，要从数组A（如前一节所定义）中选择所有超过0.5的值，我们可以使用以下组合：将比较运算符应用于NumPy数组，并使用布尔值数组进行索引。

## 第2章 ■ 向量、矩阵与多维数组

```
In [97]: A > 0.5
Out[97]: array([False, False, False, False, False, False, True, True, True, True, True],
       dtype=bool)
In [98]: A[A > 0.5]
Out[98]: array([ 0.6,  0.7,  0.8,  0.9,  1. ])
```

与使用切片创建的数组不同，使用花式索引和布尔值索引返回的数组不是视图，而是新的独立数组。尽管如此，仍然可以为使用花式索引选择的元素赋值。

```
In [99]: A = np.arange(10)
In [100]: indices = [2, 4, 6]
In [101]: B = A[indices]
In [102]: B[0] = -1  # 这不会影响A
In [103]: A
Out[103]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
In [104]: A[indices] = -1  # 这会修改A
In [105]: A
Out[105]: array([ 0,  1, -1,  3, -1,  5, -1,  7,  8,  9])
```

布尔值索引同理。

```
In [106]: A = np.arange(10)
In [107]: B = A[A > 5]
In [108]: B[0] = -1  # 这不会影响A
In [109]: A
Out[109]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
In [110]: A[A > 5] = -1  # 这会修改A
In [111]: A
Out[111]: array([ 0,  1,  2,  3,  4,  5, -1, -1, -1, -1])
```

图2-1给出了不同NumPy数组索引方法的视觉总结。请注意，此处讨论的每种索引类型都可以独立应用于数组的每个维度。

## 第2章 向量、矩阵与多维数组

![](img/c21a613daf57e966c53c70908dccca0c_61_0.png)

## 重塑与调整大小

在处理数组形式的数据时，重新排列数组并改变其解释方式通常很有用。例如，一个 $N \times N$ 的矩阵数组可以重新排列为长度为 $N^2$ 的向量，或者一组一维数组可以连接在一起或堆叠起来形成一个矩阵。NumPy为此类操作提供了丰富的函数集。表2-5总结了其中一部分函数。

## 第2章 ■ 向量、矩阵与多维数组

表2-5. NumPy数组维度与形状操作函数总结

| 函数/方法 | 描述 |
|---|---|
| np.reshape, np.ndarray.reshape | 重塑N维数组。元素总数必须保持不变。 |
| np.ndarray.flatten | 创建N维数组的副本，并将其重新解释为一维数组（即所有维度折叠为一个）。 |
| np.ravel, np.ndarray.ravel | 创建N维数组的视图（如果可能，否则为副本），将其解释为一维数组。 |
| np.squeeze | 移除长度为1的轴。 |
| np.expand_dims, np.newaxis | 向数组添加一个长度为1的新轴（维度），其中np.newaxis用于数组索引。 |
| np.transpose, np.ndarray.transpose, np.ndarray.T | 转置数组。转置操作对应于反转（或更一般地，排列）数组的轴。 |
| np.hstack | 水平堆叠数组列表（沿轴1）：例如，给定一个列向量列表，它将列追加以形成矩阵。 |
| np.vstack | 垂直堆叠数组列表（沿轴0）：例如，给定一个行向量列表，它将行追加以形成矩阵。 |
| np.dstack | 沿深度方向堆叠数组（沿轴2）。 |
| np.concatenate | 通过沿给定轴追加数组来创建新数组。 |
| np.resize | 调整数组大小。创建原始数组的新副本，具有请求的大小。如有必要，原始数组将被重复以填充新数组。 |
| np.append | 向数组追加一个元素。创建数组的新副本。 |
| np.insert | 在给定位置插入新元素。创建数组的新副本。 |
| np.delete | 删除给定位置的元素。创建数组的新副本。 |

重塑数组不需要修改底层数组数据；它仅通过重新定义数组的strides属性来改变数据的解释方式。此类操作的一个示例是将一个2×2数组（矩阵）重新解释为一个1×4数组（向量）。在NumPy中，np.reshape函数或ndarray类的reshape方法可以重新配置底层数据的解释方式。它接受一个数组和数组的新形状作为参数。

```
In [112]: data = np.array([[1, 2], [3, 4]])
In [113]: np.reshape(data, (1, 4))
Out[113]: array([[1, 2, 3, 4]])
In [114]: data.reshape(4)
Out[114]: array([1, 2, 3, 4])
```

请求的新数组形状必须与原始大小的元素数量匹配。然而，轴（维度）的数量不需要保持不变，如前例所示，在第一种情况下，新数组维度为2，形状为(1, 4)；而在第二种情况下，新数组维度为1，形状为(4,)。此示例还演示了调用reshape操作的两种方式：`np.reshape`函数和`ndarray.reshape`方法。请注意，重塑数组会产生数组的视图，如果需要数组的独立副本，则必须显式复制视图（例如，使用`np.copy`）。

`np.ravel`（及其对应的`ndarray`方法）是reshape的一种特殊情况，它折叠数组的所有维度并返回一个扁平的一维数组，其长度对应于原始数组中的元素总数。`ndarray`方法`flatten`执行相同功能，但返回副本而非视图。

```
In [115]: data = np.array([[1, 2], [3, 4]])
In [116]: data
Out[116]: array([[1, 2],
       [3, 4]])
In [117]: data.flatten()
Out[117]: array([1, 2, 3, 4])
In [118]: data.flatten().shape
Out[118]: (4,)
```

虽然`np.ravel`和`np.flatten`将数组的轴折叠为一维数组，但也可以向数组引入新轴，可以使用`np.reshape`，或者在添加新的空轴时，使用索引表示法和`np.newaxis`关键字放在新轴的位置。在以下示例中，数组data有一个轴，因此通常应使用包含一个元素的元组进行索引。但是，如果使用包含多个元素的元组进行索引，并且元组中的额外索引值为`np.newaxis`，则会添加相应的新轴。

```
In [119]: data = np.arange(0, 5)
In [120]: column = data[:, np.newaxis]
In [121]: column
Out[121]: array([[0],
       [1],
       [2],
       [3],
       [4]])
In [122]: row = data[np.newaxis, :]
In [123]: row
Out[123]: array([[0, 1, 2, 3, 4]])
```

`np.expand_dims`函数也可用于向数组添加新维度，在前面的示例中，表达式`data[:, np.newaxis]`等效于`np.expand_dims(data, axis=1)`，而`data[np.newaxis, :]`等效于`np.expand_dims(data, axis=0)`。这里`axis`参数指定新轴相对于现有轴的插入位置。

到目前为止，我们已经看到了不影响底层数据的数组重排方法。在本章前面，我们学习了如何使用各种索引技术提取子数组。除了重塑和选择子数组外，通常还需要将数组合并成更大的数组，例如，当将单独计算或测量的数据系列连接成更高维度的数组（如矩阵）时。为此任务，NumPy提供了`np.vstack`函数（用于垂直堆叠，例如将行堆叠成矩阵）和`np.hstack`函数（用于水平堆叠，例如将列堆叠成矩阵）。`np.concatenate`函数提供类似功能，但它接受一个关键字参数`axis`，指定数组将沿哪个轴连接。

## 第2章 ■ 向量、矩阵与多维数组

传递给 `np.hstack`、`np.vstack` 和 `np.concatenate` 的数组形状对于实现所需的数组拼接类型至关重要。例如，考虑以下情况：我们有一维数据数组，并希望将它们垂直堆叠以获得一个由一维数组构成行的矩阵。我们可以使用 `np.vstack` 来实现这一点。

```
In [124]: data = np.arange(5)
In [125]: data
Out[125]: array([0, 1, 2, 3, 4])
In [126]: np.vstack((data, data, data))
Out[126]: array([[0, 1, 2, 3, 4],
       [0, 1, 2, 3, 4],
       [0, 1, 2, 3, 4]])
```

如果我们希望水平堆叠数组以获得一个数组作为列向量的矩阵，我们可能会首先尝试使用 `np.hstack` 进行类似操作。

```
In [127]: data = np.arange(5)
In [128]: data
Out[128]: array([0, 1, 2, 3, 4])
In [129]: np.hstack((data, data, data))
Out[129]: array([0, 1, 2, 3, 4, 0, 1, 2, 3, 4, 0, 1, 2, 3, 4])
```

这确实水平堆叠了数组，但并非我们在此处期望的方式。要使 `np.hstack` 将输入数组视为列并相应地堆叠它们，我们需要将输入数组转换为形状为 (1, 5) 的二维数组，而不是形状为 (5,) 的一维数组。如前所述，我们可以通过使用 `np.newaxis` 进行索引来插入一个新轴。

```
In [130]: data = data[:, np.newaxis]
In [131]: np.hstack((data, data, data))
Out[131]: array([[0, 0, 0],
       [1, 1, 1],
       [2, 2, 2],
       [3, 3, 3],
       [4, 4, 4]])
```

当被堆叠的数组与最终数组具有相同的维数，并且输入数组沿着它们长度为1的轴进行堆叠时，水平和垂直堆叠函数以及使用 `np.concatenate` 连接数组的行为最为清晰。

NumPy 数组中的元素数量一旦创建就无法更改。例如，要使用 `np.append`、`np.insert` 和 `np.delete` 函数从 NumPy 数组中插入、追加和删除元素，必须创建一个新数组并将数据复制到其中。有时人们可能会忍不住使用这些函数来增长或缩小 NumPy 数组的大小。但是，由于创建新数组和复制数据的开销，通常最好预先分配具有适当大小的数组，以便后续无需调整其大小。

# 向量化表达式

将数值数据存储在数组中的目的是能够使用简洁的向量化表达式来处理数据，这些表达式代表应用于数组中所有元素的批量操作。高效使用向量化表达式消除了对许多显式 `for` 循环的需求。这种方法使代码更简洁、更易于维护，并且性能更好。NumPy 实现了与大多数基本数学函数和运算符相对应的函数和向量化操作。其中许多函数和操作以逐元素的方式作用于数组，并且二元运算要求表达式中的所有数组具有兼容的大小。兼容大小的含义通常是指表达式中的变量表示标量或相同大小和形状的数组。更一般地说，如果两个数组可以*广播*成相同的形状和大小，则涉及这两个数组的二元运算是明确定义的。

在标量和数组之间的操作中，广播指的是标量被分发，并且操作应用于数组中的每个元素。当表达式包含大小不等的数组时，如果较小的数组可以根据 NumPy 的广播规则被广播（“有效地扩展”）以匹配较大的数组，则操作可能仍然是明确定义的：如果两个数组的轴逐一比较具有相同的长度，或者其中一个轴的长度为1，则一个数组可以广播到另一个数组上。如果两个数组的轴数不相等，则轴数较少的数组将从左侧填充长度为1的新轴，直到两个数组的维数一致。

图 2-2 展示了两个说明数组广播的简单示例：一个 3 × 3 矩阵分别与一个 1 × 3 行向量和一个 3 × 1 列向量相加，在这两种情况下结果都是一个 3 × 3 矩阵。然而，两个结果矩阵中的元素是不同的，因为根据 NumPy 的广播规则，行向量和列向量的元素被广播到较大数组形状的方式取决于数组的形状。

![](img/c21a613daf57e966c53c70908dccca0c_65_0.png)

## 算术运算

NumPy 数组的标准算术运算执行逐元素操作。例如，考虑大小相等的数组的加法、减法、乘法和除法。

```
In [132]: x = np.array([[1, 2], [3, 4]])
In [133]: y = np.array([[5, 6], [7, 8]])
In [134]: x + y
Out[134]: array([[ 6,  8],
       [10, 12]])
In [135]: y - x
Out[135]: array([[4, 4],
       [4, 4]])
In [136]: x * y
Out[136]: array([[ 5, 12],
       [21, 32]])
In [137]: y / x
Out[137]: array([[ 5.        ,  3.        ],
       [ 2.33333333,  2.        ]])
```

在标量和数组之间的操作中，正如我们所预期的，标量值应用于数组中的每个元素。

```
In [138]: x * 2
Out[138]: array([[2, 4],
       [6, 8]])
In [139]: 2 ** x
Out[139]: array([[ 2,  4],
       [ 8, 16]])
In [140]: y / 2
Out[140]: array([[ 2.5,  3. ],
       [ 3.5,  4. ]])
In [141]: (y / 2).dtype
Out[141]: dtype('float64')
```

请注意，如果计算需要，表达式的结果数组的 dtype 可能会被提升，如前面整数数组与整数标量相除的示例所示，该情况下结果数组的 dtype 为 np.float64。

如果对大小或形状不兼容的数组执行算术操作，将引发 ValueError 异常。

```
In [142]: x = np.array([1, 2, 3, 4]).reshape(2, 2)
In [143]: z = np.array([1, 2, 3, 4])
In [144]: x / z
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-144-b88ced08eb6a> in <module>()
----> 1 x / z

ValueError: operands could not be broadcast together with shapes (2,2) (4,)
```

这里数组 x 的形状为 (2, 2)，数组 z 的形状为 (4,)，它们无法被广播成与 (2, 2) 兼容的形式。另一方面，如果 z 的形状为 (2,)、(2, 1) 或 (1, 2)，那么它可以通过沿着长度为1的轴有效地重复数组 z 来广播到形状 (2, 2)。让我们首先考虑一个形状为 (1, 2) 的数组 z 的例子，其中第一个轴（轴 0）的长度为1。

```
In [145]: z = np.array([[2, 4]])
In [146]: z.shape
Out[146]: (1, 2)
```

用数组 z 除以数组 x 等同于用一个数组 zz 除以 x，该数组 zz 是通过重复（此处使用 np.concatenate）行向量 z 构造的，以获得一个与 x 具有相同维度的数组。

```
In [147]: x / z
Out[147]: array([[ 0.5,  0.5],
       [ 1.5,  1. ]])
In [148]: zz = np.concatenate([z, z], axis=0)
In [149]: zz
Out[149]: array([[2, 4],
       [2, 4]])
In [150]: x / zz
Out[150]: array([[ 0.5,  0.5],
       [ 1.5,  1. ]])
```

让我们也考虑数组 z 形状为 (2, 1) 且第二个轴（轴 1）长度为1的例子。

```
In [151]: z = np.array([[2], [4]])
In [152]: z.shape
Out[152]: (2, 1)
```

在这种情况下，用 z 除以 x 等同于用一个数组 zz 除以 x，该数组 zz 是通过重复列向量 z 直到获得与 x 相同维度的矩阵而构造的。

```
In [153]: x / z
Out[153]: array([[ 0.5 ,  1.  ],
       [ 0.75,  1.  ]])
In [154]: zz = np.concatenate([z, z], axis=1)
In [155]: zz
Out[155]: array([[2, 2],
       [4, 4]])
In [156]: x / zz
Out[156]: array([[ 0.5 ,  1.  ],
       [ 0.75,  1.  ]])
```

总之，这些示例展示了当执行操作 x / z 时，形状为 (1, 2) 和 (2, 1) 的数组如何被广播到数组 x 的形状 (2, 2)。在这两种情况下，操作 x / z 的结果都与首先沿着其长度为1的轴重复较小的数组 z 以获得一个与 x 形状相同的新数组 zz，然后执行大小相等的数组操作 x / zz 相同。然而，广播的实现并未显式执行此扩展和相应的内存复制。但以这种方式思考数组广播可能会有所帮助。

## 第2章 ■ 向量、矩阵与多维数组

表2-6总结了用于NumPy数组算术运算的运算符。这些运算符使用Python中的标准符号。对一个或两个数组进行算术运算的结果是一个新的独立数组，其数据存储在内存中。计算复杂的算术表达式可能会触发多次内存分配和复制操作。处理大型数组可能导致较大的内存占用，并对性能产生负面影响。在这种情况下，原地操作（见表2-6）可以减少内存占用并提高性能。作为原地运算符的示例，考虑以下两个具有相同效果的语句。

```
In [157]: x = x + y
In [158]: x += y
```

表2-6. NumPy数组逐元素算术运算的运算符

| 运算符 | 操作 |
| :--- | :--- |
| +, += | 加法 |
| -, -= | 减法 |
| *, *= | 乘法 |
| /, /= | 除法 |
| //, //= | 整数除法 |
| **, **= | 求幂 |

这两个表达式具有相同的效果，但在第一种情况下，x被重新赋值给一个新数组，而在第二种情况下，数组x的值被原地更新。过度使用原地运算符往往会损害代码可读性，因此只应在必要时使用原地运算符。

### 逐元素函数

除了使用运算符的算术表达式外，NumPy还提供了用于逐元素计算许多基本数学函数和操作的向量化函数。表2-7总结了NumPy中的基本数学函数。³ 这些函数中的每一个都接受一个（任意维度的）数组作为输入，并返回一个相同形状的新数组，其中对于每个元素，该函数已应用于输入数组中的相应元素。输出数组的数据类型不一定与输入数组的数据类型相同。

³ 请注意，这不是NumPy中可用逐元素函数的完整列表。完整的列表请参阅NumPy参考文档。

表2-7. NumPy中用于逐元素基本数学函数的函数选择

| NumPy函数 | 描述 |
|---|---|
| np.cos, np.sin, np.tan | 三角函数 |
| np.arccos, np.arcsin, np.arctan | 反三角函数 |
| np.cosh, np.sinh, np.tanh | 双曲三角函数 |
| np.arccosh, np.arcsinh, np.arctanh | 反双曲三角函数 |
| np.sqrt | 平方根 |
| np.exp | 指数函数 |
| np.log, np.log2, np.log10 | 分别为以e、2和10为底的对数 |

例如，`np.sin`函数（只接受一个参数）用于计算数组中所有值的正弦函数。

```
In [159]: x = np.linspace(-1, 1, 11)
In [160]: x
Out[160]: array([-1. , -0.8, -0.6, -0.4, -0.2,  0. ,  0.2,  0.4,  0.6,  0.8,  1.])
In [161]: y = np.sin(np.pi * x)
In [162]: np.round(y, decimals=4)
Out[162]: array([-0. , -0.5878, -0.9511, -0.9511, -0.5878,  0. ,  0.5878,  0.9511,
        0.9511,  0.5878,  0.])
```

使用了`np.pi`常量和`np.round`函数将y的值四舍五入到四位小数。与`np.sin`函数类似，许多基本数学函数接受一个输入数组并产生一个输出数组。相比之下，许多数学运算符函数（见表2-8）对两个输入数组进行操作并返回一个数组。

```
In [163]: np.add(np.sin(x) ** 2, np.cos(x) ** 2)
Out[163]: array([ 1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.])
In [164]: np.sin(x) ** 2 + np.cos(x) ** 2
Out[164]: array([ 1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.,  1.])
```

表2-8. NumPy中用于逐元素数学运算的函数总结

| NumPy函数 | 描述 |
| :--- | :--- |
| np.add, np.subtract, np.multiply, np.divide | 两个NumPy数组的加法、减法、乘法和除法 |
| np.power | 将第一个输入参数提升到第二个输入参数的幂（逐元素应用） |
| np.remainder | 除法的余数 |
| np.reciprocal | 每个元素的倒数（逆） |
| np.real, np.imag, np.conj | 输入数组中元素的实部、虚部和复共轭 |
| np.sign, np.abs | 符号和绝对值 |
| np.floor, np.ceil, np.rint | 转换为整数值 |
| np.round | 四舍五入到给定的小数位数 |

请注意，在此示例中，`np.add`和`+`运算符是等效的；对于常规使用，应使用运算符。

偶尔，需要定义对NumPy数组进行逐元素操作的新函数。实现此类函数的一种好方法是用现有的NumPy运算符和表达式来表示它。但当这不可能时，`np.vectorize`函数可以成为一个方便的工具。该函数接受一个非向量化函数并返回一个向量化函数。例如，考虑以下Heaviside阶跃函数的实现，它适用于标量输入。

```
In [165]: def heaviside(x):
     ...:     return 1 if x > 0 else 0
In [166]: heaviside(-1)
Out[166]: 0
In [167]: heaviside(1.5)
Out[167]: 1
```

然而，不幸的是，此函数不适用于NumPy数组输入。

```
In [168]: x = np.linspace(-5, 5, 11)
In [169]: heaviside(x)
...
ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()
```

使用`np.vectorize`，可以将标量Heaviside函数转换为适用于NumPy数组输入的向量化函数。

```
In [170]: heaviside = np.vectorize(heaviside)
In [171]: heaviside(x)
Out[171]: array([0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1])
```

尽管`np.vectorize`返回的函数可以处理数组，但它会相对较慢，因为必须为数组中的每个元素调用原始函数。使用布尔值数组进行算术运算有好得多的方法来实现此函数，正如本章后面所讨论的。

```
In [172]: def heaviside(x):
    ...:     return 1.0 * (x > 0)
```

尽管如此，`np.vectorize`通常可以是向量化为标量输入编写的函数的快速便捷方式。

除了表2-7总结的NumPy基本数学函数外，NumPy中还有许多用于数学运算的函数。表2-8总结了其中一部分函数。

### 聚合函数

NumPy提供了另一组函数，用于计算NumPy数组的聚合值，这些函数接受一个数组作为输入，并默认返回一个标量作为输出。例如，输入数组中值的平均值、标准差和方差等统计量，以及计算数组中元素总和和乘积的函数，都是聚合函数。

表2-9总结了聚合函数。所有这些函数也可以作为`ndarray`类的方法使用。例如，以下示例中的`np.mean(data)`和`data.mean()`是等效的。

```
In [173]: data = np.random.normal(size=(15,15))
In [174]: np.mean(data)
Out[174]: -0.032423651106794522
In [175]: data.mean()
Out[175]: -0.032423651106794522
```

表2-9. 用于计算NumPy数组聚合值的NumPy函数

| NumPy函数 | 描述 |
| :--- | :--- |
| `np.mean` | 数组中所有值的平均值 |
| `np.std` | 标准差 |
| `np.var` | 方差 |
| `np.sum` | 所有元素的总和 |
| `np.prod` | 所有元素的乘积 |
| `np.cumsum` | 所有元素的累积和 |
| `np.cumprod` | 所有元素的累积乘积 |
| `np.min`, `np.max` | 数组中的最小值/最大值 |
| `np.argmin`, `np.argmax` | 数组中最小值/最大值的索引 |
| `np.all` | 如果参数数组中的所有元素都非零，则返回True |
| `np.any` | 如果参数数组中的任何元素非零，则返回True |

默认情况下，表2-9中的函数在整个输入数组上进行聚合。通过将`axis`关键字参数与这些函数及其对应的`ndarray`方法一起使用，可以控制在数组的哪个轴上进行聚合。`axis`参数可以是一个整数，指定要聚合值的轴。在许多情况下，`axis`参数也可以是一个整数元组，指定要聚合的多个轴。以下示例演示了如何在形状为(5, 10, 15)的数组上调用聚合函数`np.sum`，并根据`axis`参数的值降低数组的维度。

```
In [176]: data = np.random.normal(size=(5, 10, 15))
In [177]: data.sum(axis=0).shape
Out[177]: (10, 15)
In [178]: data.sum(axis=(0, 2)).shape
Out[178]: (10,)
In [179]: data.sum()
Out[179]: -31.983793284860798
```

图2-3直观地展示了如何对3 × 3数组的所有元素、第一个轴和第二个轴进行聚合。在此示例中，`data`数组填充了1到9之间的整数。

```
In [180]: data = np.arange(1,10).reshape(3,3)
In [181]: data
Out[181]: array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])
```

![](img/c21a613daf57e966c53c70908dccca0c_72_0.png)

我们分别计算整个数组、沿轴0和沿轴1的聚合总和。

```
In [182]: data.sum()
Out[182]: 45
In [183]: data.sum(axis=0)
Out[183]: array([12, 15, 18])
In [184]: data.sum(axis=1)
Out[184]: array([ 6, 15, 24])
```

## 布尔数组与条件表达式

在使用 NumPy 数组进行计算时，经常需要比较不同数组中的元素，并根据比较结果执行条件计算。与算术运算符类似，NumPy 数组可以使用常见的比较运算符，例如 `>`、`<`、`>=`、`<=`、`==` 和 `!=`，并且比较是逐元素进行的。广播规则同样适用于比较运算符。如果两个运算符具有兼容的形状和大小，比较的结果将是一个新的布尔值数组（数据类型为 `np.bool`），其中包含每个元素的比较结果。

```
In [185]: a = np.array([1, 2, 3, 4])
In [186]: b = np.array([4, 3, 2, 1])
In [187]: a < b
Out[187]: array([ True,  True, False, False], dtype=bool)
```

要在例如 `if` 语句中使用数组之间的比较结果，我们需要以某种合适的方式聚合结果数组的布尔值，以获得单个 `True` 或 `False` 值。一个常见的用法是根据情况应用 `np.all` 或 `np.any` 聚合函数。

```
In [188]: np.all(a < b)
Out[188]: False
In [189]: np.any(a < b)
Out[189]: True
In [190]: if np.all(a < b):
    ...:     print("All elements in a are smaller than their corresponding element in b")
    ...: elif np.any(a < b):
    ...:     print("Some elements in a are smaller than their corresponding element in b")
    ...: else:
    ...:     print("All elements in b are smaller than their corresponding element in a")
Some elements in a are smaller than their corresponding element in b
```

然而，布尔值数组的优势在于，它们通常可以完全避免使用条件 `if` 语句。在算术表达式中使用布尔值数组，使得以向量化形式编写条件计算成为可能。当布尔数组与标量数字或另一个具有数值数据类型的 NumPy 数组一起出现在算术表达式中时，布尔数组会被转换为数值数组，其中 `False` 和 `True` 分别被替换为 `0` 和 `1`。

```
In [191]: x = np.array([-2, -1, 0, 1, 2])
In [192]: x > 0
Out[192]: array([False, False, False,  True,  True], dtype=bool)
In [193]: 1 * (x > 0)
Out[193]: array([0, 0, 0, 1, 1])
In [194]: x * (x > 0)
Out[194]: array([0, 0, 0, 1, 2])
```

这对于条件计算非常有用，例如定义分段函数。例如，如果我们需要定义一个描述给定高度、宽度和位置的脉冲函数，我们可以通过将高度（一个标量变量）与两个表示脉冲空间范围的布尔值数组相乘来实现这个函数。

```
In [195]: def pulse(x, position, height, width):
    ...:     return height * (x >= position) * (x <= (position + width))
In [196]: x = np.linspace(-5, 5, 11)
In [197]: pulse(x, position=-2, height=1, width=5)
Out[197]: array([0, 0, 0, 1, 1, 1, 1, 1, 1, 0, 0])
In [198]: pulse(x, position=1, height=1, width=5)
Out[198]: array([0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1])
```

在这个例子中，表达式 `(x >= position) * (x <= (position + width))` 是两个布尔值数组的乘积。在这种情况下，乘法运算符充当逐元素的 AND 运算符。脉冲函数也可以使用 NumPy 的 `np.logical_and` 函数进行逐元素 AND 运算来实现。

```
In [199]: def pulse(x, position, height, width):
    ...:     return height * np.logical_and(x >= position, x <= (position + width))
```

还有其他逻辑运算的函数，例如 NOT、OR 和 XOR，以及根据给定的 `np.where` 条件、`np.select` 条件列表和 `np.choose` 索引数组从不同数组中选择性地选取值的函数。表 2-10 总结了这些函数，以下示例演示了它们的基本用法。`np.where` 函数根据布尔值条件数组（第一个参数）从两个数组（第二个和第三个参数）中选择元素。对于条件为 `True` 的元素，选择第二个参数给出的数组中的相应值。如果条件为 `False`，则选择第三个参数给出的数组中的值。

```
In [200]: x = np.linspace(-4, 4, 9)
In [201]: np.where(x < 0, x**2, x**3)
Out[201]: array([ 16.,  9.,  4.,  1.,  0.,  1.,  8., 27., 64.])
```

表 2-10. NumPy 中用于条件和逻辑表达式的函数

| 函数 | 描述 |
| :--- | :--- |
| np.where | 根据条件数组的值从两个数组中选择值 |
| np.choose | 根据给定索引数组的值从数组列表中选择值 |
| np.select | 根据条件列表从数组列表中选择值 |
| np.nonzero | 返回包含非零元素索引的数组 |
| np.logical_and | 执行逐元素 AND 运算 |
| np.logical_or, np.logical_xor | 逐元素 OR/XOR 运算 |
| np.logical_not | 逐元素 NOT 运算（取反） |

`np.select` 函数的工作方式类似，但它不接受布尔值条件数组，而是接受一个布尔值条件数组列表和一个相应的值数组列表。

```
In [202]: np.select([x < -1, x < 2, x >= 2],
    ...:            [x**2 , x**3 , x**4])
Out[202]: array([ 16.,  9.,  4., -1.,  0.,  1., 16., 81., 256.])
```

`np.choose` 的第一个参数是一个索引列表或数组，用于确定从给定数组列表中的哪个数组中选取元素。

```
In [203]: np.choose([0, 0, 0, 1, 1, 1, 2, 2, 2],
     ...:            [x**2, x**3, x**4])
Out[203]: array([ 16.,   9.,   4.,  -1.,   0.,   1.,  16.,  81., 256.])
```

`np.nonzero` 函数返回一个索引元组，可用于索引数组（例如，条件所基于的数组）。这与直接使用 `abs(x) > 2` 索引数组的结果相同。但它使用的是 `np.nonzero` 返回的索引进行花式索引，而不是布尔值数组索引。

```
In [204]: np.nonzero(abs(x) > 2)
Out[204]: (array([0, 1, 7, 8]),)
In [205]: x[np.nonzero(abs(x) > 2)]
Out[205]: array([-4., -3.,  3.,  4.])
In [206]: x[abs(x) > 2]
Out[206]: array([-4., -3.,  3.,  4.])
```

## 集合运算

Python 语言提供了一个方便的集合数据结构，用于管理无序的唯一对象集合。NumPy 数组类 `ndarray` 也可以描述这样的集合，并且 NumPy 包含用于操作存储为 NumPy 数组的集合的函数。这些函数总结在表 2-11 中。使用 NumPy 数组来描述和操作集合，允许以向量化形式表达某些操作。例如，测试 NumPy 数组中的值是否包含在某个集合中，可以使用 `np.in1d` 函数，该函数测试其第一个参数中的每个元素是否存在于作为第二个参数传递的数组中。为了了解其工作原理，请看以下示例：首先，为确保 NumPy 数组是一个合适的集合，我们可以使用 `np.unique` 函数，它返回一个包含唯一值的新数组。

```
In [207]: a = np.unique([1, 2, 3, 3])
In [208]: b = np.unique([2, 3, 4, 4, 5, 6, 5])
In [209]: np.in1d(a, b)
Out[209]: array([False,  True,  True], dtype=bool)
```

表 2-11. NumPy 中用于集合操作的函数

| 函数 | 描述 |
| :--- | :--- |
| np.unique | 创建一个包含唯一元素的新数组，其中每个值只出现一次 |
| np.in1d | 测试一个数组中的元素是否存在于另一个数组中 |
| np.intersect1d | 返回一个包含两个给定数组中共同元素的数组 |
| np.setdiff1d | 返回一个包含存在于一个数组但不存在于另一个数组中的元素的数组 |
| np.union1d | 返回一个包含存在于两个给定数组中任一或两个数组中的元素的数组 |

这里，测试了 `a` 中的每个元素在集合 `b` 中是否存在，结果是一个布尔值数组。请注意，我们可以使用 `in` 关键字来测试单个元素是否存在于表示为 NumPy 数组的集合中。

## 第2章 ■ 向量、矩阵与多维数组

```python
In [210]: 1 in a
Out[210]: True
In [211]: 1 in b
Out[211]: False
```

要测试 `a` 是否是 `b` 的子集，我们可以使用 `np.in1d`（如前例所示），并结合聚合函数 `np.all`（或相应的 `ndarray` 方法）。

```python
In [212]: np.all(np.in1d(a, b))
Out[212]: False
```

基本的集合操作——并集（包含在任一或两个集合中的元素）、交集（同时包含在两个集合中的元素）和差集（包含在一个集合但不在另一个集合中的元素）——分别由 `np.union1d`、`np.intersect1d` 和 `np.setdiff1d` 提供。

```python
In [213]: np.union1d(a, b)
Out[213]: array([1, 2, 3, 4, 5, 6])
In [214]: np.intersect1d(a, b)
Out[214]: array([2, 3])
In [215]: np.setdiff1d(a, b)
Out[215]: array([1])
In [216]: np.setdiff1d(b, a)
Out[216]: array([4, 5, 6])
```

## 数组操作

除了逐元素和聚合函数外，还有一些操作作用于整个数组，并产生一个大小相同的转换后数组。这类操作的一个例子是转置，它翻转数组的轴顺序。对于二维数组（即矩阵）的特殊情况，转置只是交换行和列。

```python
In [217]: data = np.arange(9).reshape(3, 3)
In [218]: data
Out[218]: array([[0, 1, 2],
               [3, 4, 5],
               [6, 7, 8]])
In [219]: np.transpose(data)
Out[219]: array([[0, 3, 6],
               [1, 4, 7],
               [2, 5, 8]])
```

转置函数 `np.transpose` 也作为 `ndarray` 的一个方法存在，其特殊方法名为 `ndarray.T`。对于任意 N 维数组，转置操作会反转所有轴，如下例所示（注意这里使用了 `shape` 属性来显示数组每个轴上的值数量）。

```python
In [220]: data = np.random.randn(1, 2, 3, 4, 5)
In [221]: data.shape
Out[221]: (1, 2, 3, 4, 5)
In [222]: data.T.shape
Out[222]: (5, 4, 3, 2, 1)
```

`np.fliplr`（左右翻转）和 `np.flipud`（上下翻转）函数执行与转置类似的操作：它们重新排列数组的元素，使得行（`np.fliplr`）或列（`np.flipud`）中的元素顺序反转，而输出数组的形状与输入相同。`np.rot90` 函数将数组前两个轴上的元素旋转 90 度，并且像转置函数一样，它可以改变数组的形状。表 2-12 总结了用于常见数组操作的 NumPy 函数。

**表 2-12. NumPy 数组操作函数总结**

| 函数 | 描述 |
| :--- | :--- |
| `np.transpose`, `np.ndarray.transpose`, `np.ndarray.T` | 转置（反转轴）数组。 |
| `np.fliplr`/`np.flipud` | 反转每行/每列中的元素。 |
| `np.rot90` | 沿前两个轴将元素旋转 90 度。 |
| `np.sort`, `np.ndarray.sort` | 沿指定轴（默认为数组的最后一个轴）对数组元素进行排序。`ndarray` 的 `sort` 方法执行原地排序，修改输入数组。 |

## 矩阵与向量操作

到目前为止，我讨论的是一般的 N 维数组。这类数组的主要应用之一是表示向量、矩阵和张量的数学概念。在这种情况下，我们还经常需要计算向量和矩阵运算，如标量（内）积、点（矩阵）积和张量（外）积。表 2-13 总结了 NumPy 的矩阵操作函数。

**表 2-13. NumPy 矩阵操作函数总结**

| NumPy 函数 | 描述 |
| :--- | :--- |
| `np.dot` | 两个表示向量、数组或张量的给定数组之间的矩阵乘法（点积） |
| `np.inner` | 两个表示向量的数组之间的标量乘法（内积） |
| `np.cross` | 两个表示向量的数组之间的叉积 |
| `np.tensordot` | 沿多维数组的指定轴进行点积 |
| `np.outer` | 两个表示向量的数组之间的外积（向量的张量积） |
| `np.kron` | 表示矩阵和更高维数组的数组之间的克罗内克积（矩阵的张量积） |
| `np.einsum` | 对多维数组应用爱因斯坦求和约定 |

在 NumPy 中，`*` 运算符用于逐元素乘法。对于两个二维数组 `A` 和 `B`，表达式 `A * B` 不计算矩阵乘积（与许多其他计算环境不同）。最初，Python 中没有表示矩阵乘法的运算符。相反，NumPy 函数 `np.dot` 与 `ndarray` 类中的相应方法一起用于此目的。然而，最近引入了 `@` 运算符用于矩阵乘法⁴，虽然 NumPy 支持它，但该运算符尚未广泛使用。因此，熟悉 NumPy 中用于矩阵乘法的显式方法仍然很重要。

要计算两个大小为 N × M 和 M × P 的矩阵 `A` 和 `B` 的乘积（结果为大小为 N × P 的矩阵），我们可以使用 `np.dot`。

```python
In [223]: A = np.arange(1, 7).reshape(2, 3)
In [224]: A
Out[224]: array([[1, 2, 3],
                [4, 5, 6]])
In [225]: B = np.arange(1, 7).reshape(3, 2)
In [226]: B
Out[226]: array([[1, 2],
                [3, 4],
                [5, 6]])
In [227]: np.dot(A, B)  # 或等价地：A @ B
Out[227]: array([[22, 28],
                [49, 64]])
In [228]: np.dot(B, A)  # 或等价地：B @ A
Out[228]: array([[ 9, 12, 15],
                [19, 26, 33],
                [29, 40, 51]])
```

`np.dot` 函数也可用于矩阵-向量乘法（即，表示矩阵的二维数组与表示向量的一维数组的乘法）。以下是一个示例。

```python
In [229]: A = np.arange(9).reshape(3, 3)
In [230]: A
Out[230]: array([[0, 1, 2],
                [3, 4, 5],
                [6, 7, 8]])
In [231]: x = np.arange(3)
In [232]: x
Out[232]: array([0, 1, 2])
In [233]: np.dot(A, x)
Out[233]: array([5, 14, 23])
```

在这个例子中，`x` 可以是形状为 `(1, 3)` 的二维数组，也可以是形状为 `(3,)` 的一维数组。除了 `np.dot` 函数外，`ndarray` 中还有一个相应的 `dot` 方法，如下例所示。

```python
In [234]: A.dot(x)
Out[234]: array([5, 14, 23])
```

> ⁴自 Python 3.5 起，`@` 符号已被采用来表示矩阵乘法。详情请参见 http://legacy.python.org/dev/peps/pep-0465。

不幸的是，当使用 `np.dot` 或 `np.ndarray.dot` 时，非平凡的矩阵乘法表达式通常会变得复杂且难以阅读。例如，即使像相似变换 $A = BAB^{-1}$ 这样相对简单的矩阵表达式，也必须用相对晦涩的嵌套表达式⁵来表示，例如

```python
In [235]: A = np.random.rand(3,3)
In [236]: B = np.random.rand(3,3)
In [237]: Ap = np.dot(B, np.dot(A, np.linalg.inv(B)))
或
In [238]: Ap = B.dot(A.dot(np.linalg.inv(B)))
```

引入 `@` 运算符部分是为了解决这类可读性问题。此外，早在该运算符可用之前，NumPy 就提供了一个名为 `matrix` 的 `ndarray` 数据结构替代方案，对于该结构，像 `A * B` 这样的表达式被实现为矩阵乘法。它还提供了一些方便的特殊属性，如 `matrix.I` 表示逆矩阵，`matrix.H` 表示矩阵的复共轭转置。使用这个 `matrix` 类的实例，我们可以使用可读性大大提高的表达式。

```python
In [239]: A = np.matrix(A)
In [240]: B = np.matrix(B)
In [241]: Ap = B * A * B.I
```

这似乎是一个实用的折衷方案，但不幸的是，使用 `matrix` 类有一些缺点，通常不鼓励使用它。反对使用 `matrix` 的主要理由是，像 `A * B` 这样的表达式是上下文相关的：也就是说，`A * B` 表示逐元素乘法还是矩阵乘法并不立即明确，因为它取决于 `A` 和 `B` 的类型，这造成了另一个代码可读性问题。如果 `A` 和 `B` 是函数的用户提供的参数，这可能是一个特别相关的问题，在这种情况下，必须使用例如 `np.asmatrix` 或 `np.matrix` 函数将所有输入数组显式转换为 `matrix` 实例（因为无法保证用户调用函数时传递的是 `matrix` 类型而不是 `ndarray` 类型的参数）。`np.asmatrix` 函数以 `np.matrix` 实例的形式创建原始数组的视图。这不会增加太多计算成本，但显式地在 `ndarray` 和 `matrix` 之间来回转换数组确实会抵消矩阵表达式可读性提高带来的大部分好处。一个相关的问题是，一些操作数组和矩阵的函数可能不尊重输入的类型，即使使用 `matrix` 类型的输入参数调用，也可能返回 `ndarray`。这样，`matrix` 类型的矩阵可能会无意中转换为 `ndarray`，这将改变像 `A * B` 这样的表达式的行为。当使用 NumPy 的数组和矩阵函数时，这种行为不太可能发生，但当使用其他包的函数时，很可能会发生。然而，尽管有所有不广泛使用 `matrix` 矩阵的论点，我认为对于复杂的矩阵表达式，使用 `matrix` 类实例很重要。在这些情况下，一个好主意是在计算前将数组显式转换为矩阵，并在计算后将结果显式转换回 `ndarray` 类型，遵循以下模式。

```python
In [242]: A = np.asmatrix(A)
In [243]: B = np.asmatrix(B)
In [244]: Ap = B * A * B.I
In [245]: Ap = np.asarray(Ap)
```

> ⁵使用新的中缀矩阵乘法运算符，相同的表达式可以表示为可读性大大提高的：`Ap = B @ A @ np.linalg.inv(B)`。

## 第2章 ■ 向量、矩阵与多维数组

表示向量的两个数组之间的内积（标量积）可以使用 `np.inner` 函数计算。

```
In [246]: np.inner(x, x)
Out[246]: 5
```

或者，等效地，使用 `np.dot`。

```
In [247]: np.dot(x, x)
Out[247]: 5
```

主要区别在于 `np.inner` 期望两个输入参数具有相同的维度，而 `np.dot` 可以分别接受形状为 $1 \times N$ 和 $N \times 1$ 的输入向量。

```
In [248]: y = x[:, np.newaxis]
In [249]: y
Out[249]: array([[0],
               [1],
               [2]])
In [250]: np.dot(y.T, y)
Out[250]: array([[5]])
```

内积将两个向量映射为一个标量，而外积执行互补操作，将两个向量映射为一个矩阵。

```
In [251]: x = np.array([1, 2, 3])
In [252]: np.outer(x, x)
Out[252]: array([[1, 2, 3],
               [2, 4, 6],
               [3, 6, 9]])
```

外积也可以使用克罗内克积（通过 `np.kron` 函数）计算。与 `np.outer` 相比，如果输入数组的形状分别为 $(M, N)$ 和 $(P, Q)$，则 `np.kron` 会产生形状为 $(M*P, N*Q)$ 的输出数组。因此，对于长度分别为 $M$ 和 $P$ 的两个一维数组，结果数组的形状为 $(M*P,)$。

```
In [253]: np.kron(x, x)
Out[253]: array([1, 2, 3, 2, 4, 6, 3, 6, 9])
```

要获得与 `np.outer(x, x)` 对应的结果，输入数组 `x` 必须分别在 `np.kron` 的第一个和第二个参数中扩展为形状 $(N, 1)$ 和 $(1, N)$。

```
In [254]: np.kron(x[:, np.newaxis], x[np.newaxis, :])
Out[254]: array([[1, 2, 3],
               [2, 4, 6],
               [3, 6, 9]])
```

一般来说，虽然 `np.outer` 函数主要用于向量作为输入，但 `np.kron` 函数可用于计算任意维度数组的张量积（但两个输入必须具有相同的轴数）。例如，我们可以使用以下方法计算两个 $2 \times 2$ 矩阵的张量积。

```
In [255]: np.kron(np.ones((2,2)), np.identity(2))
Out[255]: array([[ 1.,  0.,  1.,  0.],
       [ 0.,  1.,  0.,  1.],
       [ 1.,  0.,  1.,  0.],
       [ 0.,  1.,  0.,  1.]])
In [256]: np.kron(np.identity(2), np.ones((2,2)))
Out[256]: array([[ 1.,  1.,  0.,  0.],
       [ 1.,  1.,  0.,  0.],
       [ 0.,  0.,  1.,  1.],
       [ 0.,  0.,  1.,  1.]])
```

在处理多维数组时，通常可以使用爱因斯坦求和约定简洁地表达常见的数组操作，其中假设对表达式中多次出现的每个索引进行隐式求和。例如，两个向量 x 和 y 之间的标量积可以紧凑地表示为 $x_u y_u$，而两个矩阵 A 和 B 的矩阵乘法可以表示为 $A_{uk} B_{ku}$。NumPy 提供了 `np.einsum` 函数来执行爱因斯坦求和。它的第一个参数是一个索引表达式，后面是表达式中包含的任意数量的数组。索引表达式是一个用逗号分隔索引的字符串，其中每个逗号分隔每个数组的索引。每个数组可以有任意数量的索引。例如，标量积表达式 $x_u y_u$ 可以使用索引表达式 "n,n" 通过 `np.einsum` 求值，即使用 `np.einsum("n,n", x, y)`。

```
In [257]: x = np.array([1, 2, 3, 4])
In [258]: y = np.array([5, 6, 7, 8])
In [259]: np.einsum("n,n", x, y)
Out[259]: 70
In [260]: np.inner(x, y)
Out[260]: 70
```

类似地，矩阵乘法 $A_{mk} B_{kn}$ 可以使用 `np.einsum` 和索引表达式 "mk,kn" 求值。

```
In [261]: A = np.arange(9).reshape(3, 3)
In [262]: B = A.T
In [263]: np.einsum("mk,kn", A, B)
Out[263]: array([[  5,  14,  23],
       [ 14,  50,  86],
       [ 23,  86, 149]])
In [264]: np.alltrue(np.einsum("mk,kn", A, B) == np.dot(A, B))
Out[264]: True
```

爱因斯坦求和约定在处理多维数组时尤其方便，因为定义操作的索引表达式明确指出了执行的操作以及执行该操作的轴。例如，使用 `np.tensordot` 进行等效计算可能需要指定点积将沿哪些轴进行评估。

## 总结

本章简要介绍了使用 NumPy 库进行基于数组的编程，这可以作为本书后续章节的参考。NumPy 是 Python 计算的核心库，为几乎所有 Python 计算库提供了基础。熟悉 NumPy 库及其应用模式是使用 Python 进行科学和技术计算的基本技能。我首先介绍了 NumPy 的 N 维数组数据结构——**ndarray** 对象，然后讨论了用于创建和操作数组的函数，包括用于从数组中提取元素的索引和切片。我还讨论了用于对 **ndarray** 对象执行计算的函数和运算符，强调了用于高效数组计算的向量化表达式和运算符。在本书的其余部分，我们将看到使用 NumPy 提供的数组框架的科学计算特定领域的高级库的示例。

## 延伸阅读

NumPy 库是多本书的主题，包括其创建者 Travis E. Oliphant 的 *Guide to NumPy*，可在 [http://web.mit.edu/dvp/Public/numpybook.pdf](http://web.mit.edu/dvp/Public/numpybook.pdf) 获取，以及 Ivan Idris 的一系列书籍：*NumPy Beginner's Guide* (Packt, 2015)、*NumPy Cookbook* (Packt, 2012) 和 *Learning NumPy Array* (Packt, 2014)。Wes McKinney 的 *Python for Data Analysis* (O'Reilly, 2013) 中也相当详细地介绍了 NumPy。

## 第3章

## 符号计算

符号计算与上一章介绍的基于数值数组的计算是完全不同的范式。在符号计算软件（也称为计算机代数系统，CAS）中，数学对象和表达式的表示被解析地操作和转换。符号计算主要是利用计算机自动化那些可以用纸笔手动完成的解析计算。然而，通过使用计算机代数系统自动化数学表达式的簿记和操作，可以将解析计算推进到远超手动现实可行的程度。符号计算是检查和调试手动完成的解析计算的绝佳工具，但更重要的是，它使得进行否则可能无法进行的解析分析成为可能。

解析和符号计算是科学和技术计算领域的重要组成部分。即使对于只能数值求解的问题（这很常见，因为在许多实际问题中解析方法不可行），在诉诸数值技术之前，推动解析方法的极限可以产生很大影响。例如，它可以降低最终需要求解的数值问题的复杂性或规模。换句话说，与其直接使用数值方法处理原始形式的问题，不如先使用解析方法简化问题。

在科学 Python 环境中，符号计算的主要库是 **SymPy**（Symbolic Python）。SymPy 用 Python 编写，为广泛的解析和符号问题提供了工具。本章探讨如何使用 SymPy 进行 Python 符号计算。

> **SymPy** 符号 Python (SymPy) 库旨在提供一个功能齐全的计算机代数系统。然而，SymPy 主要是一个库，而不是一个完整的环境。这使得 SymPy 非常适合集成到使用其他 Python 库的应用和计算中。在撰写本文时，最新版本是 1.12。有关 SymPy 的更多信息，请访问 [www.sympy.org](http://www.sympy.org) 和 [https://github.com/sympy/sympy/wiki/Faq](https://github.com/sympy/sympy/wiki/Faq)。

## 导入 SymPy

SymPy 库提供了名为 `sympy` 的 Python 模块。在使用 SymPy 时，通常使用 `from sympy import *` 从该模块导入所有符号。但为了清晰起见，并避免 SymPy 与 NumPy 等其他包之间的函数和变量命名空间冲突，

## 第三章 符号计算

SciPy（参见后续章节），这里我们以`sympy`为名完整导入该库。在本书的其余部分，假设SymPy均以此方式导入。

```
In [1]: import sympy
In [2]: sympy.init_printing()
```

这也调用了`sympy.init_printing`函数，该函数配置SymPy的打印系统，以美观的格式显示数学表达式，如本章后续示例所示。在Jupyter Notebook中，此设置会配置打印，使MathJax JavaScript库渲染SymPy表达式，并将结果显示在笔记本的浏览器页面上。

为方便阅读本章的示例代码，假设以下常用符号已从SymPy显式导入到本地命名空间。

```
In [3]: from sympy import I, pi, oo
```

> **注意** NumPy和SymPy以及许多其他库提供了许多同名的函数和变量。但这些符号很少可以互换使用。例如，`numpy.pi`是数学符号π的数值近似，而`sympy.pi`是π的符号表示。重要的是不要混淆它们，例如在进行符号计算时，不要用`numpy.pi`代替`sympy.pi`，反之亦然。许多基本数学函数也是如此，例如`numpy.sin`与`sympy.sin`。因此，在使用多个包进行Python计算时，保持一致地使用命名空间非常重要。

## 符号

SymPy的一个核心功能是将数学符号表示为Python对象。在SymPy库中，`sympy.Symbol`类可用于此目的。`sympy.Symbol`实例有一个名称和一组描述其属性的属性，以及用于查询这些属性和操作符号对象的方法。符号本身没有太多实际用途，但符号被用作树中的节点来表示代数表达式（见下一节）。使用SymPy分析问题的第一步通常是为描述问题所需的各种数学变量和量创建符号。

符号名称是一个字符串，可选择包含类似LaTeX的标记，以便符号名称在例如IPython和Jupyter的富显示系统中显示良好。`sympy.Symbol`对象的名称在创建时设置。在SymPy中可以通过几种不同的方式创建符号，例如使用`sympy.Symbol`、`sympy.symbols`和`sympy.var`。通常，最好将SymPy符号与同名或名称与符号名称密切对应的Python变量关联起来。例如，要创建一个名为`x`的符号并将其绑定到同名的Python变量，我们可以使用Symbol类的构造函数，并将包含符号名称的字符串作为第一个参数传递。

```
In [4]: x = sympy.Symbol("x")
```

变量`x`现在表示一个抽象的数学符号`x`，默认情况下对其知之甚少。此时，`x`可以表示例如实数、整数、复数、函数以及许多其他可能性。在许多情况下，用这种抽象的、未指定的Symbol对象表示数学符号就足够了。然而，有时需要给SymPy库更多提示，说明Symbol对象具体表示什么类型的符号。这可能有助于SymPy更有效地操作或简化解析表达式。我们可以通过向创建符号的函数（如`Symbol`）添加可选的关键字参数来添加各种假设，从而缩小符号可能的属性范围。表3-1总结了与`Symbol`类实例相关的常用假设。例如，如果我们有一个已知为实数的数学变量`y`，我们可以在创建相应的符号实例时使用`real=True`关键字参数。我们可以通过使用Symbol类的`is_real`属性来验证SymPy是否识别该符号为实数。

```
In [5]: y = sympy.Symbol("y", real=True)
In [6]: y.is_real
Out[6]: True
```

另一方面，如果我们使用`is_real`查询先前定义的符号`x`，该符号未被明确指定为实数，可以表示实数和非实数变量，我们将得到`None`作为结果。

```
In [7]: x.is_real is None
Out[7]: True
```

请注意，如果符号已知为实数，`is_real`返回`True`；如果符号已知不为实数，返回`False`；如果不知道符号是否为实数，则返回`None`。其他用于查询Symbol对象假设的属性（见表3-1）的工作方式相同。考虑以下示例，演示一个`is_real`属性为`False`的符号。

```
In [8]: sympy.Symbol("z", imaginary=True).is_real
Out[8]: False
```

表3-1. 符号对象的选定假设及其对应的关键字参数*

| 假设关键字参数 | 属性 | 描述 |
| :--- | :--- | :--- |
| real, imaginary | is_real, is_imaginary | 指定符号表示实数或虚数。 |
| positive, negative | is_positive, is_negative | 指定符号为正或负。 |
| integer | is_integer | 符号表示整数。 |
| odd, even | is_odd, is_even | 符号表示奇数或偶数整数。 |
| prime | is_prime | 符号是质数，同时也是整数。 |
| finite, infinite | is_finite, is_infinite | 符号表示有限或无限的量。 |

*完整列表请参见`sympy.Symbol`的文档字符串。

在表3-1的假设中，创建新符号时最重要且需要明确指定的是`real`和`positive`。在适用的情况下，向符号添加这些假设通常可以帮助SymPy比其他情况进一步简化各种表达式。考虑以下简单示例。

```
In [9]: x = sympy.Symbol("x")
In [10]: y = sympy.Symbol("y", positive=True)
In [11]: sympy.sqrt(x ** 2)
Out[11]: √(x²)
In [12]: sympy.sqrt(y ** 2)
Out[12]: y
```

这创建了两个符号`x`和`y`，并使用SymPy函数`sympy.sqrt`计算该符号平方的平方根。如果对计算中的符号一无所知，则无法进行简化。另一方面，如果已知符号表示正数，则√(y²) = y，SymPy在后一个示例中正确识别了这一点。

当使用表示整数而非实数的数学符号时，在创建相应的SymPy符号时明确指定这一点也很有用，例如在适用的情况下使用`integer=True`、`even=True`或`odd=True`。这也可以让SymPy解析地简化某些表达式和函数求值，如以下示例所示。

```
In [13]: n1 = sympy.Symbol("n")
In [14]: n2 = sympy.Symbol("n", integer=True)
In [15]: n3 = sympy.Symbol("n", odd=True)
In [16]: sympy.cos(n1 * pi)
Out[16]: cos(πn)
In [17]: sympy.cos(n2 * pi)
Out[17]: (-1)^n
In [18]: sympy.cos(n3 * pi)
Out[18]: -1
```

为了构建一个非平凡的数学问题，通常需要定义大量符号。使用`sympy.Symbol`逐一指定每个符号可能变得繁琐，为了方便，SymPy提供了一个`sympy.symbols`函数，用于在一次函数调用中创建多个符号。该函数接受一个以逗号分隔的符号名称字符串和任意一组关键字参数（适用于所有符号），并返回一个新创建的符号元组。使用Python的元组解包语法和调用`sympy.symbols`是创建符号的一种便捷方式。

```
In [19]: a, b, c = sympy.symbols("a, b, c", negative=True)
In [20]: d, e, f = sympy.symbols("d, e, f", positive=True)
```

### 数字

为数学符号创建Python对象的目的是使用它们来表示数学表达式。为了能够做到这一点，我们还需要表示其他数学对象，例如数字、函数和常数。本节介绍SymPy中用于表示数字对象的类。这些类与`sympy.Symbol`实例共享许多方法和属性，这使我们能够在表示表达式时平等地处理符号和数字。

例如，在上一节中，我们看到`sympy.Symbol`实例具有用于查询符号对象属性的属性，如`is_real`。我们需要能够对所有类型的对象使用相同的属性，包括例如整数和浮点数等数字，以便在SymPy中操作符号表达式。因此，我们不能直接使用Python内置的整数对象`int`、浮点数对象`float`等。相反，SymPy提供了`sympy.Integer`和`sympy.Float`类，用于在SymPy框架内表示整数和浮点数。在使用SymPy时，了解这种区别很重要，但幸运的是，我们很少需要关心创建`sympy.Integer`和`sympy.Float`类型的对象来表示特定数字，因为当Python数字出现在SymPy表达式中时，SymPy会自动将其提升为这些类的实例。SymPy 表达式。然而，为了展示 Python 内置数字类型与 SymPy 中相应类型之间的区别，以下示例显式创建了 `sympy.Integer` 和 `sympy.Float` 的实例，并使用它们的一些属性来查询其特性。

```
In [19]: i = sympy.Integer(19)
In [20]: type(i)
Out[20]: sympy.core.numbers.Integer
In [21]: i.is_Integer, i.is_real, i.is_odd
Out[21]: (True, True, True)
In [22]: f = sympy.Float(2.3)
In [23]: type(f)
Out[23]: sympy.core.numbers.Float
In [24]: f.is_Integer, f.is_real, f.is_odd
Out[24]: (False, True, False)
```

> **提示** 我们可以使用标准类型转换 `int(i)` 和 `float(f)` 将 `sympy.Integer` 和 `sympy.Float` 的实例转换回 Python 内置类型。

要创建一个数字的 SymPy 表示，或者更一般地，创建一个任意表达式的表示，我们也可以使用 `sympy.sympify` 函数。该函数接受多种输入并生成一个 SymPy 兼容的表达式，从而消除了显式指定要创建的对象类型的需要。对于简单的数字输入情况，我们可以使用以下方法。

```
In [25]: i, f = sympy.sympify(19), sympy.sympify(2.3)
In [26]: type(i), type(f)
Out[26]: (sympy.core.numbers.Integer, sympy.core.numbers.Float)
```

#### 整数

上一节使用了 `Integer` 类来表示整数。值得指出的是，带有假设 `integer=True` 的 `Symbol` 实例与 `Integer` 实例之间存在区别。虽然带有 `integer=True` 的 `Symbol` 表示某个整数，但 `Integer` 实例表示一个特定的整数。对于这两种情况，`is_integer` 属性都是 `True`，但还有一个 `is_Integer` 属性（注意大写的 I），它仅对 `Integer` 实例为 `True`。通常，名称为 `is_Name` 形式的属性表示对象是否为 `Name` 类型，而名称为 `is_name` 形式的属性表示对象是否已知满足条件 `name`。因此，还有一个 `is_Symbol` 属性，它对 `Symbol` 实例为 `True`。

```
In [27]: n = sympy.Symbol("n", integer=True)
In [28]: n.is_integer, n.is_Integer, n.is_positive, n.is_Symbol
Out[28]: (True, False, None, True)
In [29]: i = sympy.Integer(19)
In [30]: i.is_integer, i.is_Integer, i.is_positive, i.is_Symbol
Out[30]: (True, True, True, False)
```

## 第三章 ■ 符号计算

SymPy 中的整数具有任意精度，允许无限的范围，没有固定的下限或上限。这使得它们区别于使用特定位数表示整数的方式，例如在 NumPy 中。因此，SymPy 能够处理极大的数字，如下例所示。

```
In [31]: i ** 50
Out[31]: 8663234049605954426644038200675212212900743262211018069459689001
In [32]: sympy.factorial(100)
Out[32]: 93326215443944152681699238856266700490715968264381621468592963895217599993229915608941463976156518286253697920827223758251185210916864000000000000000000000000
```

#### 浮点数

我们在前面的章节中也已经遇到过 `sympy.Float` 类型。与 `Integer` 类似，`Float` 也是任意精度的，这不同于 Python 的内置 `float` 类型和 NumPy 中的浮点类型。这意味着一个 `Float` 可以表示具有任意小数位数的实数。当使用构造函数创建 `Float` 实例时，有两个参数：第一个参数是 Python 浮点数或表示浮点数的字符串，第二个（可选）参数是 `Float` 对象的精度（有效小数位数）。例如，众所周知，实数 0.3 无法精确表示为常规的固定位数浮点数，当将 0.3 打印到 20 位有效数字时，它显示为 0.2999999999999999888977698。SymPy 的 `Float` 对象可以表示实数 0.3，而不受浮点数的限制。

```
In [33]: "%.25f" % 0.3  # 创建一个具有 25 位小数的字符串表示
Out[33]: '0.2999999999999999888977698'
In [34]: sympy.Float(0.3, 25)
Out[34]: 0.2999999999999999888977698
In [35]: sympy.Float('0.3', 25)
Out[35]: 0.3
```

然而，请注意，要将 0.3 正确表示为 `Float` 对象，必须从字符串 '0.3' 初始化它，而不是从已经包含浮点误差的 Python 浮点数 0.3 初始化。

#### 有理数

有理数是两个整数 $p/q$ 的分数，其中 $p$ 是分子，$q$ 是分母。SymPy 使用 `sympy.Rational` 类表示这种类型的数字。可以使用 `sympy.Rational` 并以分子和分母作为参数显式创建有理数。

```
In [36]: sympy.Rational(11, 13)
Out[36]: 11/13
```

或者它们可以是 SymPy 执行简化的结果。无论哪种情况，有理数与整数之间的算术运算结果仍然是有理数。

```
In [37]: r1 = sympy.Rational(2, 3)
In [38]: r2 = sympy.Rational(4, 5)
In [39]: r1 * r2
Out[39]: 8/15
```

```
In [40]: r1 / r2
Out[40]: 5/6
```

### 常数和特殊符号

SymPy 为数学常数和特殊对象提供了预定义的符号，例如虚数单位 $i$ 和无穷大。这些在表 3-2 中进行了总结，并附有它们在 SymPy 中的相应符号。请注意，虚数单位在 SymPy 中写作 I。

表 3-2. 选定的数学常数和特殊符号及其在 SymPy 中的对应符号

| 数学符号 | SymPy 符号 | 描述 |
| :--- | :--- | :--- |
| $\pi$ | `sympy.pi` | 圆的周长与直径之比 |
| $E$ | `sympy.E` | 自然对数的底数，$e = \exp(1)$ |
| $\gamma$ | `sympy.EulerGamma` | 欧拉常数 |
| $I$ | `sympy.I` | 虚数单位 |
| $\infty$ | `sympy.oo` | 无穷大 |

### 函数

在 SymPy 中，表示函数的对象可以使用 `sympy.Function` 创建。与 `Symbol` 类似，`Function` 对象接受一个名称作为第一个参数。SymPy 区分已定义和未定义的函数，以及已应用和未应用的函数。使用 `Function` 创建的函数是一个未定义（抽象）且未应用的函数，它有一个名称但无法求值，因为它的表达式或主体未定义。这样的函数可以表示任意数量输入变量的任意函数，因为它也尚未应用于任何特定的符号。未应用的函数可以通过使用这些符号作为参数调用函数实例来应用于一组表示函数定义域的输入符号。¹ 结果仍然是一个未求值的函数，但它已应用于指定的输入变量，因此具有一组依赖变量。作为这些概念的一个示例，考虑以下代码清单，我们创建一个未定义的函数 `f`，将其应用于符号 `x`，以及另一个 `g` 函数，我们直接将其应用于符号集 `x`、`y`、`z`。

```
In [41]: x, y, z = sympy.symbols("x, y, z")
In [42]: f = sympy.Function("f")
In [43]: type(f)
Out[43]: sympy.core.function.UndefinedFunction
In [44]: f(x)
Out[44]: f(x)
In [45]: g = sympy.Function("g")(x, y, z)
In [46]: g
```

> ¹ 这里重要的是要记住 Python 函数或可调用 Python 对象（如 `sympy.Function`）与 `sympy.Function` 类实例所表示的符号函数之间的区别。

```
Out[46]: g(x,y,z)
In [47]: g.free_symbols
Out[47]: {x,y,z}
```

这里使用了 free_symbols 属性，该属性返回表达式中包含的唯一符号集合（在本例中是已应用的未定义 g 函数），以证明已应用的函数与特定的输入符号集相关联。这将在本章后面变得重要，例如，在考虑抽象函数的导数时。未定义函数的一个重要应用是用于指定微分方程，或者换句话说，当函数的方程已知但函数本身未知时。

与未定义函数相比，已定义的函数具有特定的实现，并且可以对所有有效的输入参数进行数值求值。可以定义这种类型的函数，例如，通过继承 sympy.Function，但在大多数情况下，使用 SymPy 提供的数学函数就足够了。全局 SymPy 命名空间中有许多标准数学函数的内置函数。有关众多可用函数的完整列表，请参阅 sympy.functions.elementary、sympy.functions.combinatorial 和 sympy.functions.special 及其子模块的模块文档，可以使用 Python 的 help 函数。例如，SymPy 的正弦函数作为 sympy.sin（根据我们的导入约定）可用。请注意，这不是 Python 意义上的函数（实际上，它是 sympy.Function 的一个子类），它表示一个未求值的正弦函数，可以应用于数值、符号或表达式。

```
In [48]: sympy.sin
Out[48]: sympy.functions.elementary.trigonometric.sin
In [49]: sympy.sin(x)
Out[49]: sin(x)
In [50]: sympy.sin(pi * 1.5)
Out[50]: -1
```

当应用于抽象符号（如 x）时，sin 函数保持未求值状态。但在可能的情况下，它会被求值为一个数值，例如，当应用于数字时，或者在某些情况下，当应用于具有某些特性的表达式时，如下例所示。

```
In [51]: n = sympy.Symbol("n", integer=True)
In [52]: sympy.sin(pi * n)
Out[52]: 0
```

SymPy 中的第三种函数是 lambda 函数，或匿名函数，它们没有关联的名称，但有一个可以求值的特定函数体。可以使用 sympy.Lambda 创建 lambda 函数。

```
In [53]: h = sympy.Lambda(x, x**2)
In [54]: h
Out[54]: (x ↦ x²)
In [55]: h(5)
Out[55]: 25
In [56]: h(1 + x)
Out[56]: (1 + x)²
```

## 表达式

前几节介绍的符号是表达数学表达式所需的基本构建块。在 SymPy 中，数学表达式以树的形式表示，其中叶子节点是符号，节点是表示数学运算的类实例。这些类包括用于基本算术运算符的 **Add**、**Mul** 和 **Pow**，以及用于解析数学运算的 **Sum**、**Product**、**Integral** 和 **Derivative**。此外，还有许多其他用于数学运算的类，本章后续示例将进行演示。

例如，考虑数学表达式 $1+2x^2+3x^3$。要在 SymPy 中表示它，我们只需创建符号 $x$ 并将表达式写成 Python 代码。

```
In [54]: x = sympy.Symbol("x")
In [55]: expr = 1 + 2 * x**2 + 3 * x**3
In [56]: expr
Out[56]: $3x^3 + 2x^2 + 1$
```

这里 `expr` 是 **Add** 的一个实例，其子表达式为 `1`、`2*x**2` 和 `3*x**3`。`expr` 的整个表达式树如图 3-1 所示。请注意，我们不需要显式构建表达式树，因为它会自动由符号和运算符表达式构建而成。然而，为了理解 SymPy 的工作原理，了解表达式的表示方式非常重要。

![](img/c21a613daf57e966c53c70908dccca0c_91_0.png)

可以使用 `args` 属性显式遍历表达式树，所有 SymPy 运算符和符号都提供此属性。对于运算符，`args` 属性是一个元组，包含由运算符类实现的规则组合的子表达式。对于符号，`args` 属性是一个空元组，表示它是表达式树中的一个叶子节点。以下示例演示了如何显式访问表达式树。

```
In [57]: expr.args
Out[57]: $(1, 2x^2, 3x^3)$
In [58]: expr.args[1]
Out[58]: $2x^2$
In [59]: expr.args[1].args[1]
Out[59]: $x^2$
```

```
In [60]: expr.args[1].args[1].args[0]
Out[60]: x
In [61]: expr.args[1].args[1].args[0].args
Out[61]: ()
```

在 SymPy 的基本使用中，很少需要显式操作表达式树。但是，当下一节介绍的用于操作表达式的方法不足时，能够使用 `args` 属性实现自己的函数来遍历和操作表达式树就很有用。

### 操作表达式

操作表达式树是 SymPy 的主要工作之一，并提供了大量函数用于不同类型的转换。其基本思想是，表达式树可以通过简化和重写函数在数学等价的形式之间进行转换。这些函数通常不会更改传递给它们的表达式，而是创建一个对应于修改后表达式的新表达式。因此，SymPy 中的表达式应被视为不可变对象（不能或不应就地更改）。本节中的所有函数都将 SymPy 表达式视为不可变对象，并返回新的表达式树，而不是就地修改表达式。

#### 简化

对数学表达式最理想的处理是简化它。这或许也是最模糊的操作，因为通过算法确定一个表达式对人类来说是否比另一个更简单并非易事，而且通常不清楚应该采用哪些方法来得到更简单的表达式。尽管如此，黑盒简化是任何计算机代数系统的重要组成部分，SymPy 包含 `sympy.simplify` 函数，该函数尝试使用各种方法和途径来简化给定的表达式。如下例所示，简化函数也可以通过 `simplify` 方法调用。

```
In [67]: expr = 2 * (x**2 - x) - x * (x + 1)
In [68]: expr
Out[68]: 2x² - x(x+1)-2x
In [69]: sympy.simplify(expr)
Out[69]: x(x-3)
In [70]: expr.simplify()
Out[70]: x(x-3)
In [71]: expr
Out[71]: 2x² - x(x+1)-2x
```

请注意，如前所述，`sympy.simplify(expr)` 和 `expr.simplify()` 都返回新的表达式树，并且保持表达式 `expr` 不变。在此示例中，表达式 `expr` 可以通过展开乘积、消去项，然后再次因式分解来简化。通常，`sympy.simplify` 尝试多种不同的策略，并且也会简化三角函数和幂表达式。以下示例说明了这一点。

```
In [72]: expr = 2 * sympy.cos(x) * sympy.sin(x)
In [73]: expr
Out[73]: 2 sin(x)cos(x)
```

```
In [74]: sympy.simplify(expr)
Out[74]: sin(2x)
```

以下是另一个示例。

```
In [75]: expr = sympy.exp(x) * sympy.exp(y)
In [76]: expr
Out[76]: exp(x)exp(y)
In [77]: sympy.simplify(expr)
Out[77]: exp(x+y)
```

每种特定类型的简化也可以使用更专门的函数来执行，例如 sympy.trigsimp 和 sympy.powsimp，分别用于三角函数和幂的简化。这些函数仅执行其名称所指示的简化，并将表达式的其他部分保持原样。表 3-3 总结了简化函数。当确切的简化步骤已知时，通常最好依赖更具体的简化函数，因为它们的操作定义更明确，并且在 SymPy 的未来版本中不太可能更改。另一方面，`sympy.simplify` 函数依赖于启发式方法，这些方法将来可能会更改，因此对于特定的输入表达式可能会产生不同的结果。

表 3-3. 选定的 SymPy 表达式简化函数摘要

| 函数 | 描述 |
| --- | --- |
| sympy.simplify | 尝试各种方法和途径以获得给定表达式的更简单形式。 |
| sympy.trigsimp | 尝试使用三角恒等式简化表达式。 |
| sympy.powsimp | 尝试使用幂定律简化表达式。 |
| sympy.compsimp | 简化组合表达式。 |
| sympy.ratsimp | 通过通分来简化表达式。 |

#### 展开

当 sympy.simplify 提供的黑盒简化未产生令人满意的结果时，通常可以通过使用更具体的代数操作手动引导 SymPy 来取得进展。此过程中的一个重要工具是以各种方式展开表达式。`sympy.expand` 函数根据可选关键字参数的值执行各种展开。默认情况下，该函数将乘积分配到加法中，形成完全展开的表达式。例如，类型为 (x + 1)(x + 2) 的乘积可以使用以下方式展开为 x² + 3x + 2。

```
In [78]: expr = (x + 1) * (x + 2)
In [79]: sympy.expand(expr)
Out[79]: x² + 3x + 2
```

一些可用的关键字参数包括 mul=True 用于展开乘积（如前面的示例），以及 trig=True 用于三角展开。

```
In [80]: sympy.sin(x + y).expand(trig=True)
Out[80]: sin(x)cos(y) + sin(y)cos(x)
```

log=True 用于展开对数。

```
In [81]: a, b = sympy.symbols("a, b", positive=True)
In [82]: sympy.log(a * b).expand(log=True)
Out[82]: log(a) + log(b)
```

complex=True 用于分离表达式的实部和虚部。

```
In [83]: sympy.exp(I*a + b).expand(complex=True)
Out[83]: ie^b sin(a) + e^b cos(a)
```

而 power_base=True 和 power_exp=True 分别用于展开幂表达式的底数和指数。

```
In [84]: sympy.expand((a * b)**x, power_base=True)
Out[84]: a^x b^x
In [85]: sympy.exp((a-b)*x).expand(power_exp=True)
Out[85]: e^ax e^-bx
```

使用这些关键字参数设置为 True 调用 `sympy.expand` 函数，等效于分别调用更具体的函数 sympy.expand_mul、sympy.expand_trig、sympy.expand_log、sympy.expand_complex、sympy.expand_power_base 和 sympy.expand_power_exp，但 `sympy.expand` 函数的一个优点是可以在一次函数调用中执行多种类型的展开。

#### 因式分解、收集和合并

`sympy.expand` 函数的一个常见使用模式是展开表达式，让 SymPy 消去项或因子，然后再次对表达式进行因式分解或合并。`sympy.factor` 函数尝试尽可能地对表达式进行因式分解，在某种意义上与 mul=True 的 `sympy.expand` 相反。它可用于对代数表达式进行因式分解，例如以下示例。

```
In [86]: sympy.factor(x**2 - 1)
Out[86]: (x - 1)(x + 1)
In [87]: sympy.factor(x * sympy.cos(y) + sympy.sin(z) * x)
Out[87]: x(sin(x) + cos(y))
```

上一节中其他类型展开的逆操作可以使用 sympy.trigsimp、sympy.powsimp 和 sympy.logcombine 来执行，如下例所示。

```
In [90]: sympy.logcombine(sympy.log(a) - sympy.log(b))
Out[90]: log(a/b)
```

处理数学表达式时，通常需要对因式分解进行细粒度控制。SymPy 函数 `sympy.collect` 对包含给定符号或符号列表的项进行因式分解。例如，x + y + xyz 无法完全因式分解，但我们可以对包含 x 或 y 的项进行部分因式分解。

```
In [89]: expr = x + y + x * y * z
In [90]: expr.collect(x)
Out[90]: x(yz + 1) + y
In [91]: expr.collect(y)
Out[91]: x + y(xz + 1)
```

通过将符号或表达式列表传递给 `sympy.collect` 函数，或相应的 `collect` 方法，我们可以在一次函数调用中收集多个符号。此外，当使用返回新表达式的 `collect` 方法时，可以按以下方式链式调用多个方法。

```
In [93]: expr = sympy.cos(x + y) + sympy.sin(x - y)
In [94]: expr.expand(trig=True).collect(
    ...:     [sympy.cos(x), sympy.sin(x)]
    ...: ).collect(
    ...:     sympy.cos(y) - sympy.sin(y)
    ...: )
Out[95]: (sin(x) + cos(x))(-sin(y) + cos(y))
```

#### 分离、合并与约分

这里要考虑的最后一种数学简化类型是分数的重写。函数 `sympy.apart` 和 `sympy.together` 可以分别将分数重写为部分分式，以及将部分分式合并为单个分数，其使用方式如下。

```
In [95]: sympy.apart(1/(x**2 + 3*x + 2), x)
Out[95]: -1/(x+2) + 1/(x+1)

In [96]: sympy.together(1 / (y * x + y) + 1 / (1+x))
Out[96]: (y+1)/(y(x+1))

In [97]: sympy.cancel(y / (y * x + y))
Out[97]: 1/(x+1)
```

第一个示例使用 `sympy.apart` 将表达式 $(x^2+3x+2)^{-1}$ 重写为部分分式 $-\frac{1}{x+2} + \frac{1}{x+1}$，并使用 `sympy.together` 将分数和 $1/(yx+y) + 1/(1+x)$ 合并为单个分数形式的表达式。此示例还使用了 `sympy.cancel` 函数来约去表达式 $y/(yx+y)$ 中分子和分母的公因子。

#### 替换

前面的章节主要关注使用各种数学恒等式重写表达式。另一种常用的数学表达式操作形式是替换表达式中的符号或子表达式。例如，我们可能想执行变量替换，将变量 $x$ 替换为 $y$，或者将一个符号替换为另一个表达式。在 SymPy 中，有两种执行替换的方法：`subs` 和 `replace`。通常，`subs` 是最合适的选择，但在某些情况下，`replace` 提供了更强大的工具，例如，它可以根据通配符表达式进行替换（详见 `sympy.Symbol.replace` 的文档字符串）。

第 3 章 ■ 符号计算

在 **subs** 最基本的用法中，该方法从表达式调用，要被替换的符号或表达式 (x) 作为第一个参数给出，新的符号或表达式 (y) 作为第二个参数给出。结果是表达式中所有出现的 x 都被替换为 y。

```
In [98]: (x + y).subs(x, y)
Out[98]: 2y
In [99]: sympy.sin(x * sympy.exp(x)).subs(x, y)
Out[99]: sin(ye^y)
```

当需要进行多次替换时，我们不必链式调用多个 **subs**，而是可以传递一个字典作为 **subs** 的第一个也是唯一的参数，该字典将旧符号或表达式映射到新符号或表达式。

```
In [100]: sympy.sin(x * z).subs({z: sympy.exp(y), x: y, sympy.sin: sympy.cos})
Out[100]: cos(ye^y)
```

**subs** 方法的一个常见应用是用数值代替符号进行数值求值（详见下一节）。一种便捷的方法是定义一个将符号转换为数值的字典，并将此字典作为参数传递给 **subs** 方法。例如，考虑以下情况。

```
In [101]: expr = x * y + z**2 * x
In [102]: values = {x: 1.25, y: 0.4, z: 3.2}
In [103]: expr.subs(values)
Out[103]: 13.3
```

### 数值求值

即使在使用符号数学时，也几乎总是迟早需要对符号表达式进行数值求值，例如，在生成绘图或具体数值结果时。可以使用 **sympy.N** 函数或 SymPy 表达式实例的 **evalf** 方法来求值 SymPy 表达式。

```
In [104]: sympy.N(1 + pi)
Out[104]: 4.14159265358979
In [105]: sympy.N(pi, 50)
Out[105]: 3.1415926535897932384626433832795028841971693993751
In [106]: (x + 1/pi).evalf(10)
Out[106]: x + 0.3183098862
```

**sympy.N** 和 **evalf** 方法都接受一个可选参数，用于指定表达式求值所需的有效数字位数，如前一个示例所示，其中利用了 SymPy 的任意精度浮点能力来计算 π 的值，精确到 50 位数字。

当我们需要对一系列输入值进行数值求值时，可以循环遍历这些值并执行连续的 **evalf** 调用，如下例所示。

```
In [114]: expr = sympy.sin(pi * x * sympy.exp(x))
In [115]: [expr.subs(x, xx).evalf(3) for xx in range(0, 10)]
Out[115]: [0, 0.774, 0.642, 0.722, 0.944, 0.205, 0.974, 0.977, -0.870, -0.695]
```

然而，这种方法相当慢，SymPy 提供了一种更高效的方法来执行此操作，即使用 `sympy.lambdify` 函数。该函数接受一组自由符号和一个表达式作为参数，并生成一个函数，该函数可以高效地计算表达式的数值。生成的函数接受的参数数量与作为第一个参数传递给 `sympy.lambdify` 的自由符号数量相同。

```
In [109]: expr_func = sympy.lambdify(x, expr)
In [110]: expr_func(1.0)
Out[110]: 0.773942685266709
```

请注意，`expr_func` 函数期望数值（标量）值作为参数，因此我们不能将符号作为参数传递给此函数；它严格用于数值求值。在前面示例中创建的 `expr_func` 是一个标量函数，与第 2 章讨论的 NumPy 数组形式的向量化输入不直接兼容。但是，SymPy 也能够生成支持 NumPy 数组的函数：将 'numpy' 作为可选的第三个参数传递给 `sympy.lambdify`，可以创建一个接受 NumPy 数组作为输入的向量化函数。这通常是对大量输入参数进行符号表达式数值求值的有效方式。以下代码示例展示了如何将 SymPy 表达式 `expr` 转换为支持 NumPy 数组的向量化函数，以便进行高效求值：

```
In [111]: expr_func = sympy.lambdify(x, expr, 'numpy')
In [112]: import numpy as np
In [113]: xvalues = np.arange(0, 10)
In [114]: expr_func(xvalues)
Out[114]: array([ 0.        ,  0.77394269,  0.64198244,  0.72163867,  0.94361635,
       0.20523391,  0.97398794,  0.97734066, -0.87034418, -0.69512687])
```

这种从 SymPy 表达式生成数据的方法对于绘图和许多其他面向数据的应用非常有用。

## 微积分

到目前为止，我们已经了解了如何在 SymPy 中表示数学表达式，以及如何对这些表达式执行基本的简化和变换。有了这个框架，我们现在可以探索符号微积分或分析，这是应用数学的基石，在科学和工程领域有着广泛的应用。微积分的核心概念是函数随输入变量变化而产生的变化，通过导数和微分来量化，以及函数在输入范围上的累积，通过积分来量化。本节将介绍如何在 SymPy 中计算函数的导数和积分。

> 另请参阅 `sympy.utilities.autowrap` 模块中的 `ufuncify` 和 `sympy.printing.aesara` 模块中的 `aesara_function`。它们提供了与 `sympy.lambdify` 类似的功能，但使用不同的计算后端。

### 导数

函数的导数描述了其在给定点的变化率。在 SymPy 中，我们可以使用 `sympy.diff` 或 SymPy 表达式实例的 `diff` 方法来计算函数的导数。这些函数的参数是一个或多个符号，函数或表达式将对这些符号求导。要表示抽象函数 $f(x)$ 关于 $x$ 的一阶导数，我们可以这样做。

```
In [119]: f = sympy.Function('f')(x)
In [120]: sympy.diff(f, x) # equivalent to f.diff(x)
Out[120]: $\frac{d}{dx}f(x)$
```

要表示高阶导数，我们必须在调用 `sympy.diff` 的参数列表中重复符号 $x$，或者在符号后指定一个整数作为参数，该整数定义了表达式应对该符号求导的次数。

```
In [117]: sympy.diff(f, x, x)
Out[117]: $\frac{d^2}{dx^2}f(x)$
In [118]: sympy.diff(f, x, 3) # equivalent to sympy.diff(f, x, x, x)
Out[118]: $\frac{d^3}{dx^3}f(x)$
```

这种方法很容易扩展到多元函数。

```
In [119]: g = sympy.Function('g')(x, y)
In [120]: g.diff(x, y) # equivalent to sympy.diff(g, x, y)
Out[120]: $\frac{\partial^2}{\partial x \partial y}g(x,y)$
In [121]: g.diff(x, 3, y, 2) # equivalent to sympy.diff(g, x, x, x, y, y)
Out[121]: $\frac{\partial^5}{\partial x^3 \partial y^2}g(x,y)$
```

到目前为止，这些示例仅涉及未定义函数的形式导数。当然，我们也可以计算已定义函数和表达式的导数，其结果是对应于所求导数的新表达式。例如，`sympy.diff` 让我们能够轻松计算任意数学表达式（如多项式）的导数。

```
In [122]: expr = x**4 + x**3 + x**2 + x + 1
In [123]: expr.diff(x)
Out[123]: $4x^3 + 3x^2 + 2x + 1$
In [124]: expr.diff(x, x)
Out[124]: $2(6x^2 + 3x + 1)$
In [125]: expr = (x + 1)**3 * y ** 2 * (z - 1)
In [126]: expr.diff(x, y, z)
Out[126]: $6y(x + 1)^2$
```

我们同样可以轻松地计算三角函数以及其他更复杂的数学表达式。

```python
In [127]: expr = sympy.sin(x * y) * sympy.cos(x / 2)
In [128]: expr.diff(x)

Out[128]: $y\cos\left(\frac{x}{2}\right)\cos(xy) - \frac{1}{2}\sin\left(\frac{x}{2}\right)\sin(xy)$
```

```python
In [129]: expr = sympy.functions.special.polynomials.hermite(x, 0)
In [130]: expr.diff(x).doit()

Out[130]: $\frac{2^x \sqrt{\pi} \text{polygamma}\left(0, -\frac{x}{2} + \frac{1}{2}\right)}{2\Gamma\left(-\frac{x}{2} + \frac{1}{2}\right)} + \frac{2^x \sqrt{\pi} \log(2)}{\Gamma\left(-\frac{x}{2} + \frac{1}{2}\right)}$
```

导数通常相对容易计算，`sympy.diff` 应该能够计算 SymPy 中定义的大多数标准数学函数的导数。

请注意，在这些示例中，直接对表达式调用 `sympy.diff` 会得到一个新的表达式。如果我们想符号化地表示一个特定表达式的导数，可以创建一个 `sympy.Derivative` 类的实例，将表达式作为第一个参数传入，后面跟着要对其计算导数的符号。

```python
In [131]: d = sympy.Derivative(sympy.exp(sympy.cos(x)), x)
In [132]: d

Out[132]: $\frac{d}{dx} e^{\cos(x)}$
```

然后可以通过调用 `sympy.Derivative` 实例的 `doit` 方法来计算这个导数的形式表示。

```python
In [133]: d.doit()
Out[133]: $-e^{\cos(x)} \sin(x)$
```

这种延迟求值的模式在 SymPy 中随处可见，并且在许多情况下，完全控制形式表达式何时被计算为特定结果非常有用，特别是对于那些可以在表示为形式表达式时进行简化或操作，而不是在求值之后进行的表达式。

### 积分

SymPy 使用 `sympy.integrate` 函数来计算积分，形式积分可以使用 `sympy.Integral` 表示（与 `sympy.Derivative` 类似，可以通过调用 `doit` 方法显式计算）。积分有两种基本形式：定积分和不定积分，其中定积分具有指定的积分限，可以解释为面积或体积。相比之下，不定积分没有积分限，表示反导数（函数导数的逆运算）。SymPy 使用 `sympy.integrate` 函数处理不定积分和定积分。

如果只向 `sympy.integrate` 函数传递一个表达式作为参数，则计算不定积分。另一方面，如果额外传递一个形如 `(x, a, b)` 的元组给 `sympy.integrate` 函数，则计算定积分，其中 `x` 是积分变量，`a` 和 `b` 是积分限。对于单变量函数 `f(x)`，不定积分和定积分使用以下方式计算。

```python
In [135]: a, b, x, y = sympy.symbols("a, b, x, y")
    ...: f = sympy.Function("f")(x)
In [136]: sympy.integrate(f)
Out[136]: ∫f(x)dx
In [137]: sympy.integrate(f, (x, a, b))
Out[137]: ∫ₐᵇ f(x)dx
```

当这些方法应用于具体函数时，积分会相应地被计算。

```python
In [138]: sympy.integrate(sympy.sin(x))
Out[138]: -cos(x)
In [139]: sympy.integrate(sympy.sin(x), (x, a, b))
Out[139]: cos(a) - cos(b)
```

定积分也可以包含从负无穷延伸到正无穷的极限，使用 SymPy 的无穷大符号 `oo`。

```python
In [139]: sympy.integrate(sympy.exp(-x**2), (x, 0, oo))
Out[139]: √π / 2
In [140]: a, b, c = sympy.symbols("a, b, c", positive=True)
In [141]: sympy.integrate(a * sympy.exp(-((x-b)/c)**2), (x, -oo, oo))
Out[141]: √πac
```

符号化计算积分通常是一个困难的问题，SymPy 无法为我们能想到的任何积分都给出符号结果。当 SymPy 无法计算一个积分时，它会返回一个表示形式积分的 `sympy.Integral` 实例。

```python
In [142]: sympy.integrate(sympy.sin(x * sympy.cos(x)))
Out[142]: ∫sin(x cos(x))dx
```

多变量表达式也可以使用 `sympy.integrate` 进行积分。在多变量表达式的不定积分中，必须显式指定积分变量。

```python
In [140]: expr = sympy.sin(x*sympy.exp(y))
In [141]: sympy.integrate(expr, x)
Out[141]: -e⁻ʸcos(xeʸ)
In [142]: expr = (x + y)**2
In [143]: sympy.integrate(expr, x)
Out[143]: x³/3 + x²y + xy²
```

我们可以通过传递多个符号，或多个包含符号及其积分限的元组来进行多重积分。

```python
In [144]: sympy.integrate(expr, x, y)
Out[144]:
In [145]: sympy.integrate(expr, (x, 0, 1), (y, 0, 1))
Out[145]: 7/6
```

### 级数

级数展开是计算领域许多学科中的重要工具。通过级数展开，任意函数可以写成多项式形式，其系数由函数在展开点处的导数给出。通过在某个阶数 n 处截断级数展开，可以得到函数的 n 阶近似。在 SymPy 中，函数或表达式的级数展开可以使用 `sympy.series` 函数或 SymPy 表达式实例中可用的 `series` 方法来计算。`sympy.series` 的第一个参数是要展开的函数或表达式，后面跟着要对其计算展开的符号（对于单变量表达式和函数可以省略）。此外，还可以指定执行级数展开的特定点（使用 `x0` 关键字参数，默认为 `x0=0`），指定展开的阶数（使用 `n` 关键字参数，默认为 `n=6`），以及指定计算级数的方向（即从 `x0` 的下方或上方计算，使用 `dir` 关键字参数，默认为 `dir='+'`）。

对于未定义的函数 $f(x)$，围绕 $x0=0$ 展开到六阶的计算如下。

```python
In [147]: x, y = sympy.symbols("x, y")
In [148]: f = sympy.Function("f")(x)
In [149]: sympy.series(f, x)
Out[149]: $f(0) + x \frac{d}{dx} f(x) \bigg|_{x=0} + \frac{x^2}{2} \frac{d^2}{dx^2} f(x) \bigg|_{x=0} + \frac{x^3}{6} \frac{d^3}{dx^3} f(x) \bigg|_{x=0} + \frac{x^4}{24} \frac{d^4}{dx^4} f(x) \bigg|_{x=0} + \frac{x^5}{120} \frac{d^5}{dx^5} f(x) \bigg|_{x=0} + \mathcal{O}(x^6)$
```

要更改函数展开的点，我们可以指定 `x0` 参数，如以下示例所示。

```python
In [147]: x0 = sympy.Symbol("{x_0}")
In [151]: f.series(x, x0, n=2)
Out[151]: $f(x_0) + (x - x_0) \frac{d}{d\xi_1} f(\xi_1) \bigg|_{\xi_1=x_0} + \mathcal{O}\left((x - x_0)^2; x \to x_0\right)$
```

这里还指定了 `n=2`，以请求仅包含到二阶及以下的项的级数展开。请注意，阶数对象表示由于截断项引起的误差 $\mathcal{O}(\dots)$。阶数对象在使用级数展开进行计算时（例如乘以或添加不同的展开）对于跟踪表达式的阶数很有用。然而，对于具体的数值计算，需要从表达式中移除阶数项，这可以使用 `removeO` 方法完成。

```python
In [152]: f.series(x, x0, n=2).removeO()

Out[152]: $f(x_0) + (x - x_0) \frac{d}{d\xi_1} f(\xi_1) \bigg|_{\xi_1=x_0}$
```

虽然前面文本中显示的展开是针对未指定的 $f(x)$ 函数计算的，但我们当然也可以计算特定函数和表达式的级数展开。在这些情况下，我们会得到具体的计算结果。例如，我们可以轻松生成许多标准数学函数的著名展开式。

```python
In [153]: sympy.cos(x).series()

Out[153]: $1 - \frac{x^2}{2} + \frac{x^4}{24} + \mathcal{O}(x^6)$

In [154]: sympy.sin(x).series()

Out[154]: $x - \frac{x^3}{6} + \frac{x^5}{120} + \mathcal{O}(x^6)$

In [155]: sympy.exp(x).series()

Out[155]: $1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \frac{x^4}{24} + \frac{x^5}{120} + \mathcal{O}(x^6)$

In [156]: (1/(1+x)).series()

Out[156]: $1 - x + x^2 - x^3 + x^4 - x^5 + \mathcal{O}(x^6)$
```

符号和函数的任意表达式通常可以是多变量函数。

```python
In [157]: expr = sympy.cos(x) / (1 + sympy.sin(x * y))
In [158]: expr.series(x, n=4)

Out[158]: $1 - xy + x^2 \left(y^2 - \frac{1}{2}\right) + x^3 \left(-\frac{5y^3}{6} + \frac{y}{2}\right) + \mathcal{O}(x^4)$

In [159]: expr.series(y, n=4)

Out[159]: $\cos(x) - xy \cos(x) + x^2 y^2 \cos(x) - \frac{5x^3 y^3 \cos(x)}{6} + \mathcal{O}(y^4)$
```

### 极限

微积分中的另一个重要工具是极限，它表示当函数的一个因变量趋近于特定值，或当变量的值趋近于负无穷或正无穷时，函数的值。极限的一个例子是导数的定义之一。

$$\frac{d}{dx} f(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

虽然极限更多是一种理论工具，没有像级数展开那样多的实际应用，但使用 SymPy 计算极限仍然很有用。在 SymPy 中，极限可以使用 `sympy.limit` 函数来计算，该函数接受一个表达式、它所依赖的一个符号以及该符号趋近的值。

### 求和与求积

求和与求积可以使用 SymPy 类 `sympy.Sum` 和 `sympy.Product` 进行符号表示。它们都接受一个表达式作为第一个参数，第二个参数则是一个形如 (n, n1, n2) 的元组，其中 n 是一个符号，n1 和 n2 分别是求和或求积中符号 n 的下限和上限。创建 `sympy.Sum` 或 `sympy.Product` 对象后，可以使用 `doit` 方法对其进行求值。

```
In [171]: n = sympy.symbols("n", integer=True)
In [172]: x = sympy.Sum(1/(n**2), (n, 1, oo))
In [173]: x
Out[173]: $\sum_{n=1}^{\infty} \frac{1}{n^2}$
In [174]: x.doit()
Out[174]: $\frac{\pi^2}{6}$
```

```
In [175]: x = sympy.Product(n, (n, 1, 7))
In [176]: x
Out[176]: $\prod_{n=1}^{7} n$
In [177]: x.doit()
Out[177]: 5040
```

请注意，前一个示例中的求和指定了无穷大的上限。因此，这个求和不是通过显式求和来计算的，而是通过解析计算得出的。SymPy 可以计算许多此类求和，包括当求和项包含求和索引以外的符号变量时，例如以下示例。

```
In [178]: x = sympy.Symbol("x")
In [179]: sympy.Sum((x)**n/(sympy.factorial(n)), (n, 1, oo)).doit().simplify()
Out[179]: $e^x - 1$
```

## 方程

方程求解是数学的一个基本部分，在几乎所有科学和技术分支中都有应用，其重要性不言而喻。SymPy 可以符号化地求解各种各样的方程，尽管许多方程即使在原则上也无法解析求解。如果一个方程或方程组可以解析求解，那么 SymPy 很有可能找到解。否则，数值方法可能是唯一的选择。

最简单的形式是，方程求解涉及一个只有一个未知变量且没有额外参数的单一方程：例如，找到满足二次多项式方程 $x^2 + 2x - 3 = 0$ 的 $x$ 值。这个方程很容易求解，但在 SymPy 中，我们可以使用 `sympy.solve` 函数来找到满足此方程的 $x$ 的解，如下所示。

```
In [170]: x = sympy.Symbol("x")
In [171]: sympy.solve(x**2 + 2*x - 3)
Out[171]: [-3, 1]
```

也就是说，解是 x=-3 和 x=1。`sympy.solve` 函数的参数是一个表达式，该表达式在假设其等于零的条件下进行求解。当此表达式包含多个符号时，必须将要求解的变量作为第二个参数给出。以下是一个示例。

```
In [172]: a, b, c = sympy.symbols("a, b, c")
In [173]: sympy.solve(a * x**2 + b * x + c, x)
Out[173]: $\left[\frac{1}{2 a}\left(-b+\sqrt{-4 a c+b^{2}}\right),-\frac{1}{2 a}\left(b+\sqrt{-4 a c+b^{2}}\right)\right]$
```

在这种情况下，得到的解是依赖于方程中参数符号的表达式。

`sympy.solve` 函数也可以求解其他类型的方程，包括三角表达式。

```
In [174]: sympy.solve(sympy.sin(x) - sympy.cos(x), x)
Out[174]: $\left[-\frac{3 \pi}{4},\right]$
```

`sympy.solve` 函数也可以求解其解可以用特殊函数表示的方程。

```
In [180]: sympy.solve(sympy.exp(x) + 2 * x, x)
Out[180]: [-LambertW(1/2)]
```

然而，在处理一般方程时，即使是单变量情况，遇到无法代数求解或 SymPy 无法求解的方程也并不少见。在这些情况下，SymPy 会返回一个形式解，如果需要，可以对其进行数值计算，或者如果对于该特定类型的方程没有可用的方法，则会引发错误。

```
In [176]: sympy.solve(x**5 - x**2 + 1, x)
Out[176]: [RootOf(x**5 - x**2 + 1, 0), RootOf(x**5 - x**2 + 1, 1), RootOf(x**5 - x**2 + 1, 2), RootOf(x**5 - x**2 + 1, 3), RootOf(x**5 - x**2 + 1, 4)]
In [177]: sympy.solve(sympy.tan(x) + x, x)
NotImplementedError: multiple generators [x, tan(x)] No algorithms are implemented to solve equation x + tan(x)
```

在 SymPy 中求解包含多个未知变量的方程组，是单变量方程求解过程的直接推广。不是将单个表达式作为第一个参数传递给 `sympy.solve`，而是使用一个表示方程组的表达式列表，并且在这种情况下，第二个参数应该是一个要解的符号列表。例如，以下两个示例演示了如何求解两个方程组，分别是关于 x 和 y 的线性方程组和非线性方程组。

```
In [178]: eq1 = x + 2 * y - 1
...: eq2 = x - y + 1
In [179]: sympy.solve([eq1, eq2], [x, y], dict=True)
Out[179]: [{x: -1/3, y: 2/3}]
In [180]: eq1 = x**2 - y
...: eq2 = y**2 - x
In [181]: sols = sympy.solve([eq1, eq2], [x, y], dict=True)
In [182]: sols
Out[182]: [{x: 0, y: 0}, {x: 1, y: 1}, {x: -1/2 + sqrt(3)i/2, y: -1/2 - sqrt(3)i/2}, {x: (1 - sqrt(3)i)^2/4, y: -1/2 + sqrt(3)i/2}]
```

请注意，在这两个示例中，`sympy.solve` 函数都返回一个列表，其中每个元素代表方程组的一个解。还使用了可选的关键字参数 `dict=True` 来请求以字典格式返回每个解，该字典将已解出的符号映射到它们的值。这个字典可以方便地用于，例如，`subs` 调用，如以下代码所示，该代码验证每个解确实满足两个方程。

```
In [183]: [eq1.subs(sol).simplify() == 0 and eq2.subs(sol).simplify() == 0 for sol in sols]
Out[183]: [True, True, True, True]
```

## 线性代数

线性代数是数学的另一个基本分支，在科学和技术计算中有着重要的应用。它涉及向量、向量空间以及向量空间之间的线性映射，这些都可以用矩阵表示。在 SymPy 中，我们可以使用 `sympy.Matrix` 类符号化地表示向量和矩阵，其元素可以由数字、符号或任意符号表达式表示。要创建一个具有数值条目的矩阵——就像第 2 章中的 NumPy 数组一样——将一个 Python 列表传递给 `sympy.Matrix`。

```
In [184]: sympy.Matrix([1, 2])
Out[184]: 
\begin{bmatrix}
1 \n2
\end{bmatrix}

In [185]: sympy.Matrix([[1, 2]])
Out[185]: [1 2]

In [186]: sympy.Matrix([[1, 2], [3, 4]])
Out[186]: 
\begin{bmatrix}
1 & 2 \n3 & 4
\end{bmatrix}
```

如本例所示，单个列表生成一个列向量，而矩阵则需要一个嵌套的值列表。请注意，与第 2 章中讨论的 NumPy 多维数组不同，SymPy 中的 `sympy.Matrix` 对象只能有一维或二维：向量和矩阵。

创建新的 `sympy.Matrix` 对象的另一种方法是传递行数、列数以及一个函数作为参数，该函数以行和列索引作为参数，并返回相应元素的值。

```
In [187]: sympy.Matrix(3, 4, lambda m, n: 10 * m + n)
Out[187]: 
\begin{bmatrix}
0 & 1 & 2 & 3 \n10 & 11 & 12 & 13 \n20 & 21 & 22 & 23
\end{bmatrix}
```

SymPy 矩阵对象最强大的特性（使其区别于例如 NumPy 数组）在于其元素可以是符号表达式。例如，一个任意的 2 × 2 矩阵可以用每个元素的符号变量来表示。

```
In [188]: a, b, c, d = sympy.symbols("a, b, c, d")
In [189]: M = sympy.Matrix([[a, b], [c, d]])
In [190]: M
Out[190]: 
\begin{bmatrix}
a & b \nc & d
\end{bmatrix}
```

这样的矩阵也可以用于计算，计算过程将保持参数化，使用元素的符号值。矩阵对象实现了通常的算术运算符，但请注意乘法运算符 `*` 表示矩阵乘法。

除了算术运算，许多针对向量和矩阵的标准线性代数运算也作为 SymPy 函数和 `sympy.Matrix` 类的方法得以实现。表 3-4 总结了常用的线性代数相关函数（完整列表请参阅 `sympy.Matrix` 的文档字符串）。SymPy 矩阵也可以采用面向元素的方式使用，其索引和切片操作与第 2 章讨论的 NumPy 数组非常相似。

### 表 3-4. 用于操作 SymPy 矩阵的选定函数和方法

| 函数/方法 | 描述 |
| :--- | :--- |
| transpose/T | 计算矩阵的转置。 |
| adjoint/H | 计算矩阵的伴随矩阵。 |
| Trace | 计算矩阵的迹（对角线元素之和）。 |
| Det | 计算矩阵的行列式。 |
| Inv | 计算矩阵的逆。 |
| LUdecomposition | 计算矩阵的 LU 分解。 |
| LUsolve | 使用 LU 分解求解形如 $Mx = b$ 的线性方程组，求未知向量 $x$。 |
| QRdecomposition | 计算矩阵的 QR 分解。 |
| QRsolve | 使用 QR 分解求解形如 $Mx = b$ 的线性方程组，求未知向量 $x$。 |
| diagonalize | 将矩阵 $M$ 对角化，使其可表示为 $D = P^{-1}MP$ 的形式，其中 $D$ 是对角矩阵。 |
| Norm | 计算矩阵的范数。 |
| nullspace | 计算张成矩阵零空间的一组向量。 |
| Rank | 计算矩阵的秩。 |
| singular_values | 计算矩阵的奇异值。 |
| Solve | 求解形如 $Mx = b$ 的线性方程组。 |

## 第 3 章 ■ 符号计算

考虑以下参数化线性方程组，作为可以使用 SymPy 进行符号线性代数求解，但无法直接用纯数值方法解决的问题示例：

$$x + p y = b_1,$$
$$q x + y = b_2,$$

我们希望求解未知变量 $x$ 和 $y$。这里 $p$、$q$、$b_1$ 和 $b_2$ 是未指定的参数。用矩阵形式，我们可以将这两个方程写成如下形式。

$$\begin{pmatrix} 1 & p \\ q & 1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} b_1 \\ b_2 \end{pmatrix}.$$

使用纯数值方法，我们必须先为参数 $p$ 和 $q$ 选择数值，然后才能开始求解此问题，例如，使用方程左侧矩阵的 LU 分解（或计算其逆）。另一方面，使用符号计算方法，我们可以直接进行求解计算，就像手工进行解析计算一样。使用 SymPy，我们可以简单地为未知变量和参数定义符号，并设置所需的矩阵对象。

```
In [195]: p, q = sympy.symbols("p, q")
In [196]: M = sympy.Matrix([[1, p], [q, 1]])
In [203]: M
Out[203]: 
$$\begin{bmatrix} 1 & p \\ q & 1 \end{bmatrix}$$
In [197]: b = sympy.Matrix(sympy.symbols("b_1, b_2"))
In [198]: b
Out[198]: 
$$\begin{bmatrix} b_1 \\ b_2 \end{bmatrix}$$
```

然后我们可以使用，例如，LUsolve 方法来求解线性方程组。

```
In [199]: x = M.LUsolve(b)
In [200]: x
Out[200]: 
$$\begin{bmatrix} b_1 - \frac{p(-b_1 q + b_2)}{-pq + 1} \\ \frac{-b_1 q + b_2}{-pq + 1} \end{bmatrix}$$
```

或者，我们也可以直接计算矩阵 $M$ 的逆，然后将其与向量 $b$ 相乘。

```
In [201]: x = M.inv() * b
In [202]: x
Out[202]: 
$$\begin{bmatrix} b_1 \left( \frac{pq}{-pq + 1} + 1 \right) - \frac{b_2 p}{-pq + 1} \\ -\frac{b_1 q}{-pq + 1} + \frac{b_2}{-pq + 1} \end{bmatrix}$$
```

然而，计算矩阵的逆比执行 LU 分解更困难，因此，如果目标是求解方程 $Mx = b$（如此处所示），那么使用 LU 分解更高效。对于更大的方程组，这一点变得尤为明显。使用此处考虑的两种方法，我们都得到了解的符号表达式，该表达式可以针对任何参数值进行求值，而无需重新计算解。这就是符号计算的优势，也是它有时能超越直接数值计算的一个例子。此处考虑的例子也可以轻松地手工求解。然而，随着方程数量和未指定参数的增加，手工解析处理很快会变得极其冗长和繁琐。借助像 SymPy 这样的计算机代数系统，我们可以突破哪些问题可以进行解析处理的极限。

## 总结

本章介绍了使用 Python 和 SymPy 库进行计算机辅助符号计算。尽管解析方法和数值方法通常被分开考虑，但事实是，解析方法是计算领域一切的基础，并且对于开发算法和数值方法至关重要。无论解析数学是手工进行还是使用像 SymPy 这样的计算机代数系统进行，它都是计算工作的必备工具。

我想鼓励以下方法。解析方法和数值方法紧密交织，通常值得从解析和符号方法开始分析计算问题。当这些方法不可行时，就是使用数值方法的时候了。此外，在分析问题之前直接应用数值方法，很可能会导致解决比必要更困难的计算问题。

## 延伸阅读

Ronan Lamy 所著的 *Instant SymPy Starter*（Packt，2013）是 SymPy 的简短入门介绍。SymPy 官方文档也提供了很好的入门教程；可在 [http://docs.sympy.org/latest/tutorial/index.html](http://docs.sympy.org/latest/tutorial/index.html) 获取。

## 第 4 章

## 绘图与可视化

可视化是研究问题和交流计算结果的通用工具。毫不夸张地说，几乎所有计算——无论是数值计算还是符号计算——的最终产物都是一个图表或图形。当以图形形式可视化时，可以从计算结果中轻松获得知识和见解。可视化是计算研究所有领域工作流程中极其重要的一部分。

在 Python 的科学计算环境中，有许多高质量的可视化库。最受欢迎的通用可视化库是 Matplotlib，它主要专注于生成静态的、出版物质量的 2D 和 3D 图形。许多其他库则专注于可视化的特定领域。一些突出的例子包括 Bokeh (http://bokeh.pydata.org) 和 Plotly (http://plot.ly)，它们都主要关注交互性和网络连接性；Seaborn (http://seaborn.pydata.org) 是一个高级绘图库，针对统计数据分析，并基于 Matplotlib 库；以及 Mayavi 库 (http://docs.enthought.com/mayavi/mayavi)，用于高质量的 3D 可视化，它使用久负盛名的 VTK 软件 (http://www.vtk.org) 进行重型科学可视化。同样值得注意的是，其他基于 VTK 的可视化软件，如 ParaView (http://www.paraview.org)，可以用 Python 编写脚本，也可以从 Python 应用程序进行控制。在 3D 可视化领域，也有更新的参与者，如 VisPy (http://vispy.org)，一个基于 OpenGL 的 2D 和 3D 可视化库，具有出色的交互性，并能与基于浏览器的环境（如 Jupyter Notebook）连接。

Python 科学计算环境中的可视化领域充满活力且多样化，为各种可视化需求提供了充足的选择。本章探讨使用 Matplotlib 库进行 Python 中的传统科学可视化，包括在科学和技术学科中常用于可视化结果和数据的图表和图形，如线图、条形图、等高线图、色图和 3D 曲面图。

**Matplotlib** Matplotlib 是一个用于生成出版物质量 2D 和 3D 图形的 Python 库，支持多种输出格式。在撰写本文时，最新版本是 3.7.2。有关 Matplotlib 的更多信息，请访问 www.matplotlib.org。该网站包含详细的文档和一个丰富的图库，展示了使用 Matplotlib 库可以生成的各种图形，并附有每个示例的代码。这个图库是获取可视化灵感的绝佳来源，我强烈建议通过浏览这个图库来探索 Matplotlib。

创建科学可视化有两种常见方法：使用图形用户界面手动构建图形，以及使用编程方法通过代码创建图形。这两种方法各有优缺点。本章采用编程方法，探讨如何使用 Matplotlib API 创建图形并控制其外观的各个方面。编程方法是为科学领域创建图形特别合适的方法

## 导入模块

与大多数 Python 库不同，Matplotlib 通过不同的应用程序编程接口（API）提供了多个库入口点。具体来说，它提供了一个有状态 API 和一个面向对象的 API，两者都由 `matplotlib.pyplot` 模块提供。我强烈建议只使用面向对象的方法，本章的剩余部分将完全专注于 Matplotlib 的这一部分。¹

要使用面向对象的 Matplotlib API，我们首先需要导入其 Python 模块。以下假设 Matplotlib 是使用以下标准约定导入的。

```
In [1]: %matplotlib inline
In [2]: import matplotlib as mpl
In [3]: import matplotlib.pyplot as plt
In [4]: from mpl_toolkits.mplot3d.axes3d import Axes3D
```

第一行假设我们正在 IPython 环境中工作，特别是在 Jupyter Notebook 或 IPython QtConsole 中。IPython 魔术命令 `%matplotlib inline` 将 Matplotlib 配置为使用“内联”后端，这导致创建的图形直接显示在例如 Jupyter Notebook 中，而不是在新窗口中。语句 `import matplotlib as mpl` 导入了主 Matplotlib 模块，而导入语句 `import matplotlib.pyplot as plt` 则是为了方便访问提供用于创建新 `Figure` 实例的函数的子模块 `matplotlib.pyplot`。

本章频繁使用 NumPy 库，并且与第 2 章一样，假设 NumPy 是使用以下方式导入的。

```
In [5]: import numpy as np
```

SymPy 库也被使用，导入方式如下。

```
In [6]: import sympy
```

## 入门

在深入探讨使用 Matplotlib 创建图形之前，让我们从一个创建简单但典型图形的示例开始。然后，我们将介绍 Matplotlib 库的一些基本原则，以建立对该库如何生成图形的理解。

Matplotlib 中的图形结构基于一个 `Figure` 实例和该图形中的一个或多个 `Axes` 实例。`Figure` 实例提供了一个用于绘图的画布区域，而 `Axes` 实例则提供了分配给整个图形画布固定区域的坐标系；参见图 4-1。

> ¹ 尽管有状态 API 对于小型示例可能方便且简单，但为有状态 API 编写的代码的可读性和可维护性较差，而且此类代码的上下文依赖性使其难以重新排列或重用。因此，我建议完全避免使用它，只使用面向对象的 API。

![](img/c21a613daf57e966c53c70908dccca0c_112_0.png)

**图 4-1.** *Matplotlib Figure 实例和 Axes 实例排列的示意图。Axes 实例提供了一个用于绘图的坐标系，并被分配到图形画布内的一个区域。图形画布有一个简单的坐标系，其中 (0, 0) 是左下角，(1,1) 是右上角。此坐标系仅在将元素（如 Axes）直接放置在图形画布上时使用。*

一个 Figure 可以包含多个 Axes 实例，例如，用于在图形中显示多个面板或在另一个 Axes 实例内显示插图。Axes 实例可以手动分配到图形画布的任意区域，或者可以使用 Matplotlib 提供的几种布局管理器之一自动将 Axes 实例添加到图形画布。Axes 实例提供了一个坐标系，可用于以各种绘图样式（包括折线图、散点图、条形图等）绘制数据。此外，Axes 实例还决定了坐标轴的显示方式，例如，关于轴标签、刻度和刻度标签等。事实上，当使用 Matplotlib 的面向对象 API 时，调整图形外观所需的大多数函数都是 Axes 类的方法。

作为使用 Matplotlib 的一个简单入门示例，假设我们希望绘制函数 $y(x) = x^3+5x^2+10$ 及其一阶和二阶导数在范围 $x \in [-5, 2]$ 上的图形。为此，我们首先为 $x$ 范围创建 NumPy 数组，然后计算我们要绘制的三个函数。当图形数据准备好后，我们需要创建 Matplotlib Figure 和 Axes 实例，然后使用 Axes 实例的 plot 方法绘制数据。我们可以使用 set_xlabel 和 set_ylabel 方法设置基本图形属性，如 x 和 y 轴标签，并使用 legend 方法生成图例。这些步骤在以下代码中执行，生成的图形如图 4-2 所示。

```
In [7]: x = np.linspace(-5, 2, 100)
   ...: y1 = x**3 + 5*x**2 + 10
   ...: y2 = 3*x**2 + 10*x
   ...: y3 = 6*x + 10
   ...:
   ...: fig, ax = plt.subplots()
   ...: ax.plot(x, y1, color="blue", label="y(x)")
   ...: ax.plot(x, y2, color="red", label="y'(x)")
   ...: ax.plot(x, y3, color="green", label="y''(x)")
   ...: ax.set_xlabel("x")
   ...: ax.set_ylabel("y")
   ...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_113_0.png)

**图 4-2.** *使用 Matplotlib 创建的简单图形示例。*

`plt.subplots` 函数生成了 `Figure` 和 `Axes` 实例。此函数可用于在新创建的 `Figure` 实例内创建 `Axes` 实例网格，但在这里，它仅被用作一种方便的方式，在一次函数调用中创建一个 `Figure` 和一个 `Axes` 实例。一旦 `Axes` 实例可用，请注意所有剩余步骤都涉及调用此 `Axes` 实例的方法。要绘制数据，我们使用 `ax.plot`，它将包含图形 x 和 y 值数值数据的 NumPy 数组作为第一个和第二个参数，并绘制连接这些数据点的线。我们还使用了可选的 `color` 和 `label` 关键字参数来指定颜色并为图例中使用的每条线分配文本标签。这几行代码足以生成我们着手制作的图形，但作为最低要求，我们还应该设置 x 和 y 轴上的标签，并在适当时为绘制的曲线添加图例。轴标签使用 `ax.set_xlabel` 和 `ax.set_ylabel` 方法设置，它们接受包含相应标签的文本字符串作为参数。图例使用 `ax.legend` 方法添加，由于在绘制曲线时使用了 `label` 关键字参数，因此不需要任何参数。

这些是使用 Matplotlib 创建图形所需的典型步骤。虽然图 4-2 中的图形完整且功能齐全，但其外观的许多方面肯定还有改进空间。例如，为了满足出版或生产标准，我们可能需要更改轴标签、刻度标签和图例的字体和字体大小，并且我们可能应该将图例移动到图形中不干扰我们正在绘制的曲线的部分。我们甚至可能希望更改轴刻度和标签的数量，并添加注释和辅助线以强调图形的某些方面。通过沿着这些方向进行一些更改，图形可能会，例如，看起来像图 4-3，这显然更加美观。本章的其余部分将探讨如何完全控制使用 Matplotlib 生成的图形的外观。

![](img/c21a613daf57e966c53c70908dccca0c_114_0.png)

**图 4-3.** *图 4-2 的修订版本。*

### 交互式和非交互式模式

Matplotlib 库旨在与许多不同的环境和平台良好协作。因此，该库不仅包含生成图形的例程，还支持在不同的图形环境中显示图形。为此，Matplotlib 提供了用于生成不同格式（例如 PNG、PDF、Postscript 和 SVG）图形的*后端*，以及用于在图形用户界面中使用各种不同的小部件工具包（例如适用于不同平台的 Qt、GTK、wxWidgets 和 macOS 的 Cocoa）显示图形的后端。

后端可以在 Matplotlib 资源文件²中选择，或使用 `mpl.use` 函数，该函数必须在导入 `matplotlib` 之后立即调用，在导入 `matplotlib.pyplot` 模块之前。例如，要选择 Qt5Agg 后端，我们可以使用以下方式。

```
python
import matplotlib as mpl
mpl.use('Qt5Agg')
import matplotlib.pyplot as plt
```

² Matplotlib 资源文件 `matplotlibrc` 可用于设置许多 Matplotlib 参数的默认值，包括使用哪个后端。该文件的位置取决于平台。有关详细信息，请参见 http://matplotlib.org/stable/tutorials/introductory/customizing.html。

## 第四章 ■ 绘图与可视化

![](img/c21a613daf57e966c53c70908dccca0c_115_0.png)

**图 4-4.** Matplotlib 图形用户界面的截图，用于显示图形，使用的是 macOS 上的 Qt5 后端。详细外观因平台和后端而异，但基本功能相同。

如图 4-4 所示的用于显示 Matplotlib 图形的图形用户界面，对于与 Python 脚本文件或 IPython 控制台进行交互式使用非常有用，它允许我们交互式地探索图形，例如，通过缩放和平移。当使用交互式后端（在图形用户界面中显示图形）时，有必要调用 `plt.show` 函数以使窗口出现在屏幕上。默认情况下，`plt.show` 函数调用会挂起，直到窗口关闭。为了获得更交互式的体验，我们可以通过调用 `plt.ion` 函数来激活*交互模式*。这会指示 Matplotlib 接管 GUI 事件循环，并在图形创建后立即显示其窗口，然后将控制流返回给 Python 或 IPython 解释器。要使对图形的更改生效，我们必须使用 `plt.draw` 函数发出重绘命令。我们可以使用 `plt.ioff` 函数来停用交互模式，并且可以使用 `mpl.is_interactive` 函数来检查 Matplotlib 是否处于交互模式或非交互模式。虽然交互式图形用户界面具有独特的优势，但在使用 Jupyter Notebook 或 Qtconsole 时，通常更方便的是将 Matplotlib 生成的图形直接嵌入到笔记本中显示。这种行为是当前版本 Jupyter 的默认设置，但也可以使用 IPython 命令 `%matplotlib inline` 显式激活“内联后端”。这会配置 Matplotlib 使用非交互式后端生成图形图像，然后这些图像作为静态图像显示在例如 Jupyter Notebook 中。Matplotlib 的内联后端可以使用 IPython `%config` 命令进行微调。例如，我们可以使用 `InlineBackend.figure_format` 选项³ 来选择生成图形的输出格式，例如，我们可以将其设置为 'svg' 以生成 SVG 图形而不是 PNG 文件。

³ 对于 macOS 用户，`%config InlineBackend.figure_format='retina'` 是另一个有用的选项，它可以在视网膜显示屏上查看时提高 Matplotlib 图形的质量。

```
In [8]: %matplotlib inline
In [9]: %config InlineBackend.figure_format='svg'
```

采用这种方法，图形用户界面的交互性方面（例如，缩放和平移）会丢失，但将图形直接嵌入笔记本有许多其他优势。例如，将用于生成图形的代码与生成的图形保存在同一文档中，消除了重新运行代码以显示图形的需要，并且 Jupyter Notebook 本身的交互性质取代了 Matplotlib 图形用户界面的部分交互性。

当使用 IPython 内联后端时，无需使用 `plt.show` 和 `plt.draw`，因为 IPython 富显示系统负责触发图形的渲染和显示。本书假设代码示例在 Jupyter Notebooks 中执行，并且代码示例中不包含对 `plt.show` 函数的调用。当使用交互式后端时，在每个示例末尾添加此函数调用是必要的。

### Figure

如上一节所述，`Figure` 对象在 Matplotlib 中用于表示一个图形。除了提供一个用于放置 `Axes` 实例的画布外，`Figure` 对象还提供了对图形执行操作的方法，并且它具有多个可用于配置图形属性的属性。

可以使用 `plt.figure` 函数创建 `Figure` 对象，该函数接受几个可选的关键字参数来设置图形属性。值得注意的是，它接受 `figsize` 关键字参数，该参数应赋值为一个 `(width, height)` 形式的元组，以英寸为单位指定图形画布的宽度和高度。通过设置 `facecolor` 关键字参数来指定图形画布的颜色也可能很有用。

一旦创建了 `Figure`，我们就可以使用 `add_axes` 方法创建一个新的 `Axes` 实例，并将其分配到图形画布上的一个区域。`add_axes` 方法接受一个必需参数：一个包含 `Axes` 左下角坐标以及宽度和高度的列表，格式为 `(left, bottom, width, height)`，坐标系是图形画布坐标系。`Axes` 对象的坐标和宽度、高度表示为画布总宽度和高度的分数；参见图 4-1。例如，一个完全填充画布的 `Axes` 对象对应于 `(0, 0, 1, 1)`，没有为轴标签和刻度留出空间。更实用的尺寸可以是 `(0.1, 0.1, 0.8, 0.8)`，对应于一个居中的 `Axes` 实例，覆盖画布宽度和高度的 80%。`add_axes` 方法接受大量关键字参数来设置新 `Axes` 实例的属性。这些将在本章后面深入讨论 `Axes` 对象时更详细地描述。然而，这里值得强调的一个关键字参数是 `facecolor`，通过它我们可以为 `Axes` 对象分配背景颜色。结合 `plt.figure` 的 `facecolor` 参数，这允许选择画布和 `Axes` 实例覆盖区域的颜色。

通过从 `plt.figure` 和 `fig.add_axes` 获得的 `Figure` 和 `Axes` 对象，我们已经为开始使用 `Axes` 对象的方法绘制数据做好了必要的准备。有关更多详细信息，请参阅本章的下一节。然而，一旦创建了所需的绘图，`Figure` 对象中的更多方法在图形构建工作流中就很重要。例如，要设置整体图形标题，我们可以使用 `suptitle`，它接受一个字符串作为标题参数。要将图形保存到文件，我们可以使用 `savefig` 方法。此方法接受一个包含输出文件名的字符串作为第一个参数，以及几个可选的关键字参数。默认情况下，输出文件格式由文件名参数的文件扩展名决定，但我们也可以使用 `format` 参数显式指定格式。可用的输出格式取决于使用哪个 Matplotlib 后端，但常用选项包括 PNG、PDF、EPS 和 SVG 格式。生成图像的分辨率可以通过 `dpi` 参数设置。DPI 代表“每英寸点数”，由于图形尺寸是使用 `figsize` 参数以英寸为单位指定的，将这些数字相乘即可得到以像素为单位的输出图像尺寸。例如，使用 `figsize=(8, 6)` 和 `dpi=100`，生成的图像尺寸为 800x600 像素。`savefig` 方法还接受一些与 `plt.figure` 函数类似的参数，例如 `facecolor` 参数。最后，可以通过向 `savefig` 传递 `transparent=True` 参数使图形画布透明。以下代码清单说明了这些技术；结果如图 4-5 所示。

> 将坐标和大小元组传递给 `add_axes` 的另一种方法是将现有的 `Axes` 实例传递给它以将其添加到图形中。

```
In [10]: fig = plt.figure(figsize=(8, 2.5), facecolor="#f1f1f1")
    ...: # axes coordinates as fractions of the canvas width and height
    ...: left, bottom, width, height = 0.1, 0.1, 0.8, 0.8
    ...: ax = fig.add_axes((left, bottom, width, height), facecolor="#e1e1e1")
    ...:
    ...: x = np.linspace(-2, 2, 1000)
    ...: y1 = np.cos(40 * x)
    ...: y2 = np.exp(-x**2)
    ...:
    ...: ax.plot(x, y1 * y2)
    ...: ax.plot(x, y2, 'g')
    ...: ax.plot(x, -y2, 'g')
    ...: ax.set_xlabel("x")
    ...: ax.set_ylabel("y")
    ...:
    ...: fig.savefig("graph.png", dpi=100)
```

![](img/c21a613daf57e966c53c70908dccca0c_117_0.png)

**图 4-5.** *图形展示了使用 `figsize` 设置图形大小、使用 `add_axes` 添加新的 Axes 实例、使用 `facecolor` 设置 Figure 和 Axes 对象的背景颜色，以及最后使用 `savefig` 将图形保存到文件的结果。*

### Axes

上一节介绍的 `Figure` 对象提供了 Matplotlib 图形的骨架，但所有有趣的内容都组织在 `Axes` 实例内部或周围。我们在本章中已经遇到过 `Axes` 对象。`Axes` 对象是 Matplotlib 库中大多数绘图活动的核心。它提供了一个用于绘制数据和数学函数的坐标系。此外，它包含轴这些对象决定了坐标轴标签和刻度线的位置。绘制不同类型图表的函数也是这个 Axes 类的方法。本节首先探讨可以使用 Axes 方法绘制的不同类型的图表，以及如何自定义 x 轴和 y 轴的外观以及与 Axes 对象一起使用的坐标系。

我们已经了解了如何使用 `add_axes` 方法显式地将新的 Axes 实例添加到图形中。这是一种灵活而强大的方法，可以将 Axes 对象放置在任意位置，这在本章后面会解释其几个重要应用。然而，对于大多数常见用途，显式指定 Axes 实例在图形画布中的坐标是繁琐的。当在图形中使用多个 Axes 实例面板时尤其如此，例如在网格布局中。Matplotlib 提供了几种 Axes 布局管理器，它们遵循不同的策略在图形画布中创建和放置 Axes 实例。本章后面我们将学习使用这些布局管理器。但是，为了便于后续示例，我们简要介绍其中一种布局管理器：`plt.subplots` 函数。在本章前面，这个函数可以方便地在一次函数调用中生成新的 Figure 和 Axes 对象。然而，`plt.subplots` 函数也能够用一个网格的 Axes 实例填充图形，这可以通过第一个和第二个参数或 `nrows` 和 `ncols` 参数来指定，顾名思义，它们创建一个具有给定行数和列数的 Axes 对象网格。例如，要在新创建的 Figure 对象中生成一个三行两列的 Axes 实例网格，我们可以使用以下代码。

```
fig, axes = plt.subplots(nrows=3, ncols=2)
```

这里，`plt.subplots` 函数返回一个元组 `(fig, axes)`，其中 `fig` 是一个 Figure 实例，`axes` 是一个大小为 `(nrows, ncols)` 的 NumPy 数组，其中每个元素都是一个已适当放置在相应图形画布中的 Axes 实例。此时，我们还可以使用 `sharex` 和 `sharey` 参数指定列和/或行应共享 x 轴和 y 轴，这些参数可以设置为 True 或 False。

`plt.subplots` 函数还接受两个特殊的关键词参数 `fig_kw` 和 `subplot_kw`，它们是分别在创建 Figure 和 Axes 实例时使用的关键词参数字典。这允许使用 `plt.subplots` 设置 Figure 和 Axes 对象的属性，类似于直接使用 `plt.figure` 和 `make_axes` 方法。

## 图表类型

有效的科学和技术数据可视化需要各种各样的绘图技术。Matplotlib 将许多类型的绘图技术实现为 Axes 对象的方法。例如，前面的示例使用了 `plot` 方法，该方法在 Axes 对象提供的坐标系中绘制曲线。以下部分通过在示例图中使用这些函数，更深入地探讨 Matplotlib 的一些绘图函数。常用二维绘图函数的摘要如图 4-6 所示。其他类型的图形，如颜色映射和三维图形，将在本章后面讨论。Matplotlib 中的所有绘图函数都期望数据以 NumPy 数组作为输入，通常是将 x 和 y 坐标作为第一个和第二个参数的数组。有关详细信息，请参见图 4-6 中所示每个方法的文档字符串，例如使用 `help(plt.Axes.bar)`。

![](img/c21a613daf57e966c53c70908dccca0c_119_0.png)

## 线条属性

最基本的图表类型是简单的线图。例如，它可以用于描绘单变量函数的图形，或将数据绘制为控制变量的函数。在线图中，我们经常需要配置图中线条的属性，例如线宽、线条颜色和线条样式（实线、虚线、点线等）。在 Matplotlib 中，我们通过向绘图方法（如 `plot`、`step` 和 `bar`）传递关键词参数来设置这些属性。图 4-6 中显示了一些此类图表类型。许多绘图方法有特定的参数，但基本属性（如颜色和线宽）在大多数绘图方法中是共享的。这些属性及其对应的关键词参数总结在表 4-1 中。

### 表 4-1. Matplotlib 绘图方法使用的基本线条属性及其对应的参数名称

| 参数 | 示例值 | 描述 |
| :--- | :--- | :--- |
| color | 颜色规范可以是带有颜色名称的字符串，如“red”、“blue”，或“#aabbcc”形式的 RGB 颜色代码 | 颜色规范 |
| alpha | 介于 0.0（完全透明）和 1.0（完全不透明）之间的浮点数 | 透明度 |
| linewidth, lw | 浮点数 | 线条宽度 |
| linestyle, ls | “-” – 实线<br>“--” – 虚线<br>“:” – 点线<br>“-.” – 点划线 | 线条样式（即线条是绘制为实线，还是例如点线或虚线） |
| marker | +, o, * = 十字、圆圈、星号<br>s = 方形<br>. = 小点<br>1, 2, 3, 4, ... = 不同角度的三角形符号 | 无论是否连接到相邻数据点，每个数据点都可以用此参数指定的标记符号表示 |
| markersize | 浮点数 | 标记大小 |
| markerfacecolor | 颜色规范 | 标记的填充颜色 |
| markeredgewidth | 浮点数 | 标记边缘的线宽 |
| markeredgecolor | 颜色规范 | 标记边缘颜色 |

为了说明这些属性和参数，请考虑以下代码，它绘制具有不同线宽值、线条样式、标记符号、颜色和大小的水平线。生成的图形如图 4-7 所示。

```
In [11]: x = np.linspace(-5, 5, 5)
    ...: y = np.ones_like(x)
    ...:
    ...: def axes_settings(fig, ax, title, ymax):
    ...:     ax.set_xticks([])
    ...:     ax.set_yticks([])
    ...:     ax.set_ylim(0, ymax+1)
    ...:     ax.set_title(title)
    ...:
    ...: fig, axes = plt.subplots(1, 4, figsize=(16,3))
    ...:
    ...: # Line width
    ...: linewidths = [0.5, 1.0, 2.0, 4.0]
    ...: for n, linewidth in enumerate(linewidths):
    ...:     axes[0].plot(x, y + n, color="blue", linewidth=linewidth)
    ...: axes_settings(fig, axes[0], "linewidth", len(linewidths))
    ...:
    ...: # Line style
    ...: linestyles = ['-', '-.', ':']
    ...: for n, linestyle in enumerate(linestyles):
    ...:     axes[1].plot(x, y + n, color="blue", lw=2, linestyle=linestyle)
    ...:
    ...: # custom dash style
    ...: line, = axes[1].plot(x, y + 3, color="blue", lw=2)
    ...: length1, gap1, length2, gap2 = 10, 7, 20, 7
    ...: line.set_dashes([length1, gap1, length2, gap2])
    ...: axes_settings(fig, axes[1], "linetypes", len(linestyles) + 1)
    ...:
    ...: # marker types
    ...: markers = ['+', 'o', '*', 's', '.', '1', '2', '3', '4']
    ...: for n, marker in enumerate(markers):
    ...:     # lw = shorthand for linewidth, ls = shorthand for linestyle
    ...:     axes[2].plot(x, y + n, color="blue", lw=2, ls='None', marker=marker)
    ...: axes_settings(fig, axes[2], "markers", len(markers))
    ...:
    ...: # marker size and color
    ...: markersizecolors = [(4, "white"), (8, "red"), (12, "yellow"),
    ...:                     (16, "lightgreen")]
    ...: for n, (markersize, markerfacecolor) in enumerate(markersizecolors):
    ...:     axes[3].plot(x, y + n, color="blue", lw=1, ls='-',
    ...:                 marker='o', markersize=markersize,
    ...:                 markerfacecolor=markerfacecolor, markeredgewidth=2)
    ...: axes_settings(fig, axes[3], "marker size/color", len(markersizecolors))
```

![](img/c21a613daf57e966c53c70908dccca0c_121_0.png)

在实践中，使用不同的颜色、线宽和线条样式是使图表易于阅读的重要工具。在包含多条线的图表中，我们可以使用颜色和样式的组合来使每条线具有唯一可识别性，例如通过图例。线宽属性最适合用于强调重要的线条。考虑以下示例，其中绘制了 sin(x) 函数及其在 x = 0 附近的前几项级数展开，如图 4-8 所示。

```
In [12]: # a symbolic variable for x,
    ...: # and a numerical array with specific values of x
    ...: sym_x = sympy.Symbol("x")
    ...: x = np.linspace(-2 * np.pi, 2 * np.pi, 100)
    ...:
    ...: def sin_expansion(x, n):
    ...:     """
```

## 图例

包含多条线的图表通常需要图例，它会在图中为每种线型显示一个标签。如前一个示例所示，使用 `legend` 方法可以为 Matplotlib 图中的 Axes 实例添加图例。只有被分配了标签的线才会包含在图例中（要为线分配标签，请使用例如 `Axes.plot` 的 `label` 参数）。`legend` 方法接受大量可选参数。详情请参阅 `help(plt.legend)`。让我们强调几个更有用的参数。上一节的示例使用了 `loc` 参数，它允许指定图例在 Axes 区域中的位置：`loc=1` 表示右上角，`loc=2` 表示左上角，`loc=3` 表示左下角，`loc=4` 表示右下角，如图 4-9 所示。

上一节的示例还使用了 `bbox_to_anchor` 参数，它有助于将图例放置在图表画布内的任意位置。`bbox_to_anchor` 参数接受一个 `(x, y)` 形式的元组值，其中 `x` 和 `y` 是 Axes 对象内的画布坐标。点 `(0, 0)` 对应左下角，`(1, 1)` 对应右上角。请注意，在这种情况下，`x` 和 `y` 可以小于 0 或大于 1，这表示图例将被放置在 Axes 区域之外，就像上一节那样。

默认情况下，图例中的所有线都以垂直排列显示。使用 `ncol` 参数，可以将图例标签分成多列，如图 4-10 所示。

## 文本格式与注释

文本标签、标题和注释是大多数图表的重要组成部分，要完全控制用于渲染这些文本的字体类型和字体大小等，对于制作出版级质量的图表是必要的。Matplotlib 提供了多种方法来配置字体属性。例如，可以在 Matplotlib 资源文件中设置默认值，并且可以在 `mpl.rcParams` 字典中设置会话范围的配置。这个字典是 Matplotlib 资源文件的缓存，对此字典中参数的更改在 Python 解释器重新启动并再次导入 Matplotlib 之前一直有效。与文本显示方式相关的参数包括例如 `'font.family'` 和 `'font.size'`。

> **提示** 使用 `print(mpl.rcParams)` 可以获取可能的配置参数及其当前值的列表。更新参数就像为字典 `mpl.rcParams` 中的相应项分配新值一样简单，例如，`mpl.rcParams['savefig.dpi'] = 100`。另请参阅 `mpl.rc` 函数，它可用于更新 `mpl.rcParams` 字典，以及 `mpl.rcdefaults` 用于恢复默认值。

也可以通过向创建图表中文本标签的函数传递一组标准关键字参数，来逐个设置文本属性。大多数处理文本标签的 Matplotlib 函数都以某种方式接受表 4-2 中总结的关键字参数（此列表是常见参数的不完整选择；完整参考请参阅 `help(mpl.text.Text)`）。例如，这些参数可以与 `Axes.text` 方法一起使用，该方法在给定坐标处创建新的文本标签。它们也可以与 `set_title`、`set_xlabel`、`set_ylabel` 等一起使用。有关这些方法的更多信息，请参阅下一节。

**表 4-2. 选定字体属性及其对应关键字参数摘要**

| 参数 | 描述 |
| :--- | :--- |
| Fontsize | 字体大小（以磅为单位） |
| family 或 fontname | 字体类型 |
| Backgroundcolor | 文本标签背景颜色的颜色规范 |
| Color | 字体颜色的颜色规范 |
| Alpha | 字体颜色的透明度 |
| Rotation | 文本标签的旋转角度 |

在科学和技术可视化中，能够在文本标签中渲染数学符号和表达式非常重要。Matplotlib 通过其文本标签中的 LaTeX 标记提供了出色的支持：Matplotlib 中的任何文本标签都可以通过将其括在 `$` 符号中来包含 LaTeX 数学表达式，例如，`"Regular text: $f(x)=1-x^2$"`。默认情况下，Matplotlib 使用内部 LaTeX 渲染，它支持 LaTeX 语言的一个子集。但是，通过设置配置参数 `mpl.rcParams["text.usetex"] = True`，也可以使用外部全功能的 LaTeX 引擎（如果您的系统上可用）。

在 Python 中将 LaTeX 代码嵌入字符串时，有一个常见的绊脚石：Python 使用 `\` 作为转义字符，而在 LaTeX 中，它用于表示命令的开始。为了防止 Python 解释器转义包含 LaTeX 表达式的字符串中的字符，使用原始字符串很方便，这些是字面字符串表达式，前面加上 `r`，例如，`r"$\int f(x) dx$"` 和 `r'$x_{\rm A}$'`。

以下示例演示了如何使用 `ax.text` 和 `ax.annotate` 向 Matplotlib 图添加文本标签和注释，以及如何渲染包含 LaTeX 排版方程的文本标签。生成的图表如图 4-11 所示。

```python
fig, ax = plt.subplots(figsize=(12, 3))
ax.set_yticks([])
ax.set_xticks([])
ax.set_xlim(-0.5, 3.5)
ax.set_ylim(-0.05, 0.25)
ax.axhline(0)

### text label
ax.text(0, 0.1, "Text label", fontsize=14, family="serif")

### annotation
ax.plot(1, 0, "o")
ax.annotate("Annotation",
            fontsize=14, family="serif",
            xy=(1, 0), xycoords="data",
            xytext=(+20, +50), textcoords="offset points",
            arrowprops=dict(arrowstyle="->",
                            connectionstyle="arc3,rad=.5"))

### equation
ax.text(2, 0.1, r"Equation: $i\hbar\partial_t \Psi = \hat{H}\Psi$",
        fontsize=14, family="serif")
```

**图 4-11.** 演示使用 `ax.text` 和 `ax.annotate` 添加文本标签和注释以及在 Matplotlib 文本标签中包含 LaTeX 格式化方程的结果示例

## 坐标轴属性

创建 `Figure` 和 `Axes` 对象后，使用 Matplotlib 提供的众多绘图函数之一绘制数据或函数，并自定义线条和标记的外观——图表中最后一个需要配置和微调的主要方面是坐标轴实例。二维图表有两个坐标轴对象：水平 *x 轴* 和垂直 *y 轴*。每个坐标轴都可以单独配置其属性，例如坐标轴标签、刻度和刻度标签的放置，以及坐标轴本身的位置和外观。本节将探讨如何控制图表的这些属性。

### 坐标轴标签与标题

可以说，坐标轴标签是坐标轴最重要的属性，在几乎所有情况下都需要设置。我们可以使用 `set_xlabel` 和 `set_ylabel` 方法来设置坐标轴标签：它们都接受一个包含标签的字符串作为第一个参数。此外，可选的 `labelpad` 参数指定了从坐标轴到标签的间距，单位为点。这种间距有时是必要的，可以避免坐标轴标签与坐标轴刻度标签重叠。`set_xlabel` 和 `set_ylabel` 方法还接受用于设置文本属性的其他参数，例如 `color`、`fontsize` 和 `fontname`。以下代码（生成图 4-12）演示了如何使用 `set_xlabel` 和 `set_ylabel` 方法以及此处讨论的关键字参数。

```
In [14]: x = np.linspace(0, 50, 500)
   ...: y = np.sin(x) * np.exp(-x/10)
   ...:
   ...: fig, ax = plt.subplots(figsize=(8, 2),
   ...:                       subplot_kw={'facecolor': '#ebf5ff'})
   ...:
   ...: ax.plot(x, y, lw=2)
   ...:
   ...: ax.set_xlabel("x", labelpad=5, fontsize=18, fontname='serif',
   ...:              color="blue")
   ...: ax.set_ylabel("f(x)", labelpad=15, fontsize=18, fontname='serif',
   ...:              color="blue")
   ...: ax.set_title("axis labels and title example", fontsize=16,
   ...:              fontname='serif', color="blue")
```

![](img/c21a613daf57e966c53c70908dccca0c_126_0.png)

**图 4-12.** *演示使用 `set_xlabel` 和 `set_ylabel` 设置 x 和 y 轴标签结果的图表*

除了 x 轴和 y 轴上的标签，我们还可以使用 `set_title` 方法设置 Axes 对象的标题。此方法接受的参数与 `set_xlabel` 和 `set_ylabel` 大致相同，除了 `loc` 参数，该参数可以赋值为 'left'、'centered' 或 'right'，用于指定标题是左对齐、居中还是右对齐。

### 坐标轴范围

默认情况下，Matplotlib 的 x 轴和 y 轴范围会自动调整以适应 Axes 对象中绘制的数据。在许多情况下，这些默认范围是足够的，但在某些情况下，可能需要显式设置坐标轴范围。在这种情况下，我们可以使用 Axes 对象的 `set_xlim` 和 `set_ylim` 方法。这两个方法接受两个参数，分别指定要在坐标轴上显示的下限和上限。`set_xlim` 和 `set_ylim` 的替代方法是 `axis` 方法，例如，它接受字符串参数 'tight'，用于紧密拟合其包含线条的坐标范围，以及 'equal'，用于每个轴上单位长度对应相同像素数的坐标范围（即保持比例的坐标系）。

也可以使用 `autoscale` 方法，通过将 `True` 和 `False` 作为第一个参数传递给 x 和/或 y 轴，并将其 `axis` 参数设置为 'x'、'y' 或 'both'，来选择性地开启和关闭自动缩放。以下示例展示了如何使用这些方法来控制坐标轴范围。生成的图表如图 4-13 所示。

```
In [15]: x = np.linspace(0, 30, 500)
    ...: y = np.sin(x) * np.exp(-x/10)
    ...:
    ...:
    ...: fig, axes = plt.subplots(1, 3, figsize=(9, 3),
    ...:                         subplot_kw={'facecolor': "#ebf5ff"})
    ...:
    ...: axes[0].plot(x, y, lw=2)
    ...: axes[0].set_xlim(-5, 35)
    ...: axes[0].set_ylim(-1, 1)
    ...: axes[0].set_title("set_xlim / set_ylim")
    ...:
    ...: axes[1].plot(x, y, lw=2)
    ...: axes[1].axis('tight')
    ...: axes[1].set_title("axis('tight')")
    ...:
    ...: axes[2].plot(x, y, lw=2)
    ...: axes[2].axis('equal')
    ...: axes[2].set_title("axis('equal')")
```

![](img/c21a613daf57e966c53c70908dccca0c_127_0.png)

**图 4-13.** 展示使用 set_xlim、set_ylim 和 axis 方法设置图表中显示的坐标轴范围结果的图表

### 坐标轴刻度、刻度标签和网格

需要指定的坐标轴的最后一个基本属性是坐标轴刻度的位置以及相应刻度标签的位置和格式。坐标轴刻度是图表整体外观的重要组成部分。在准备出版和生产质量的图表时，通常需要对坐标轴刻度进行详细控制。Matplotlib 模块 `mpl.ticker` 提供了一个通用且可扩展的刻度管理系统，可以完全控制刻度的位置。Matplotlib 区分主刻度和次刻度。默认情况下，每个主刻度都有一个对应的标签，主刻度之间的距离可以用没有标签的次刻度进一步标记，尽管此功能必须显式开启。图 4-14 说明了主刻度和次刻度。

![](img/c21a613daf57e966c53c70908dccca0c_128_0.png)

**图 4-14.** *主刻度和次刻度之间的区别*

在配置图表刻度时，一个常见的设计要求是确定带有标签的主刻度应沿坐标轴放置在何处。`mpl.ticker` 模块提供了用于不同刻度放置策略的类。例如，`mpl.ticker.MaxNLocator` 可以设置最大刻度数（位置未指定），`mpl.ticker.MultipleLocator` 可用于在给定基数的倍数处设置刻度，而 `mpl.ticker.FixedLocator` 可用于在显式指定的坐标处放置刻度。要更改刻度策略，请使用 `Axes.xaxis` 和 `Axes.yaxis` 中的 `set_major_locator` 和 `set_minor_locator` 方法。这些方法接受 `mpl.ticker` 中定义的刻度类的实例，或从这些类派生的自定义类。

在显式指定刻度位置时，我们也可以使用 `set_xticks` 和 `set_yticks` 方法，它们接受一个坐标列表，用于指定主刻度的放置位置。在这种情况下，也可以使用 `set_xticklabels` 和 `set_yticklabels` 方法为每个刻度设置自定义标签，这些方法期望一个字符串列表作为相应刻度的标签。使用通用的刻度放置策略（例如 `mpl.ticker.MaxNLocator`）是一个好主意，因为它们会在坐标范围更改时动态调整，而使用 `set_xticks` 和 `set_yticks` 进行显式刻度放置则需要手动更新代码。但是，当必须精确控制刻度位置时，`set_xticks` 和 `set_yticks` 是方便的方法。

以下代码演示了如何使用本节讨论的方法组合来更改默认刻度放置，生成的图表如图 4-15 所示。

```
In [16]: x = np.linspace(-2 * np.pi, 2 * np.pi, 500)
   ...: y = np.sin(x) * np.exp(-x**2/20)
   ...:
   ...: fig, axes = plt.subplots(1, 4, figsize=(12, 3))
   ...:
   ...: axes[0].plot(x, y, lw=2)
   ...: axes[0].set_title("default ticks")
   ...: axes[1].plot(x, y, lw=2)
   ...: axes[1].set_title("set_xticks")
   ...: axes[1].set_yticks([-1, 0, 1])
   ...: axes[1].set_xticks([-5, 0, 5])
   ...:
   ...: axes[2].plot(x, y, lw=2)
   ...: axes[2].set_title("set_major_locator")
   ...: axes[2].xaxis.set_major_locator(mpl.ticker.MaxNLocator(4))
   ...: axes[2].xaxis.set_minor_locator(mpl.ticker.MaxNLocator(8))
   ...: axes[2].yaxis.set_major_locator(mpl.ticker.FixedLocator([-1, 0, 1]))
   ...: axes[2].yaxis.set_minor_locator(mpl.ticker.MaxNLocator(8))
   ...:
   ...: axes[3].plot(x, y, lw=2)
   ...: axes[3].set_title("set_xticklabels")
   ...: axes[3].set_yticks([-1, 0, 1])
   ...: axes[3].set_xticks([-2 * np.pi, -np.pi, 0, np.pi, 2 * np.pi])
   ...: axes[3].set_xticklabels([r'$-2\pi$', r'$-\pi$', 0, r'$\pi$', r'$2\pi$'])
   ...: x_minor_ticker = mpl.ticker.FixedLocator(
   ...:     [-3 * np.pi / 2, -np.pi / 2, 0, np.pi / 2, 3 * np.pi / 2])
   ...: axes[3].xaxis.set_minor_locator(x_minor_ticker)
   ...: axes[3].yaxis.set_minor_locator(mpl.ticker.MaxNLocator(4))
```

![](img/c21a613daf57e966c53c70908dccca0c_129_0.png)

**图 4-15.** 演示沿 x 轴和 y 轴配置主刻度和次刻度位置和外观的不同方式的图表

图表中常用的设计元素是网格线，旨在作为从图表读取值时的视觉指南。网格和网格线与坐标轴刻度密切相关，因为它们绘制在相同的坐标值上，并且本质上是跨越图表的刻度的延伸。在 Matplotlib 中，我们可以使用 axes 对象的 `grid` 方法开启坐标轴网格。`grid` 方法接受可选的关键字参数，用于控制网格的外观。例如，与 Matplotlib 中的许多绘图函数一样，`grid` 方法接受 `color`、`linestyle` 和 `linewidth` 参数来指定网格线的属性。此外，它还接受 `which` 和 `axis` 参数，可以分别赋值为 'major'、'minor' 或 'both'，以及 'x'、'y' 或 'both'。这些参数指示给定的样式应应用于沿坐标轴的哪些刻度。如果需要多种不同的网格线样式，可以多次调用 `grid`，并使用不同的 `which` 和 `axis` 值。有关如何添加网格线并以不同方式设置其样式的示例，请参见以下代码清单，该清单生成图 4-16 中所示的图表。

```
In [17]: fig, axes = plt.subplots(1, 3, figsize=(12, 4))
    ...: x_major_ticker = mpl.ticker.MultipleLocator(4)
    ...: x_minor_ticker = mpl.ticker.MultipleLocator(1)
    ...: y_major_ticker = mpl.ticker.MultipleLocator(0.5)
    ...: y_minor_ticker = mpl.ticker.MultipleLocator(0.25)
    ...:
    ...: for ax in axes:
    ...:     ax.plot(x, y, lw=2)
    ...:     ax.xaxis.set_major_locator(x_major_ticker)
```

### 对数坐标图

在可视化跨越多个数量级的数据时，使用对数坐标系非常有用。在 Matplotlib 中，有多个绘图函数可用于在此类坐标系中绘制函数，例如 `loglog`、`semilogx` 和 `semilogy`，它们分别对 x 和 y 轴、仅 x 轴以及仅 y 轴使用对数刻度。除了对数轴刻度外，这些函数的行为与标准 `plot` 方法类似。另一种方法是使用标准 `plot` 方法，并通过 `set_xscale` 和/或 `set_yscale` 方法（以 `'log'` 作为第一个参数）单独将轴刻度配置为对数刻度。使用这些方法生成对数刻度图的示例如以下代码清单所示，生成的图形如图 4-18 所示。

```python
In [20]: fig, axes = plt.subplots(1, 3, figsize=(12, 3))
...:
...: x = np.linspace(0, 1e3, 100)
...: y1, y2 = x**3, x**4
...:
...: axes[0].set_title('loglog')
...: axes[0].loglog(x, y1, 'b', x, y2, 'r')
...:
...: axes[1].set_title('semilogy')
...: axes[1].semilogy(x, y1, 'b', x, y2, 'r')
...:
...: axes[2].set_title('plot / set_xscale / set_yscale')
...: axes[2].plot(x, y1, 'b', x, y2, 'r')
...: axes[2].set_xscale('log')
...: axes[2].set_yscale('log')
```

![](img/c21a613daf57e966c53c70908dccca0c_132_0.png)

图 4-18. 对数刻度图示例

### 双轴图

Matplotlib 提供了一个有趣的轴技巧，即双轴功能，它允许将两个独立的轴叠加显示。当在同一图表中绘制两个不同的量（例如，具有不同单位）时，这非常有用。一个演示此功能的简单示例如下所示，生成的图形如图 4-19 所示。让我们使用 `twinx` 方法（还有一个 `twiny` 方法）来创建一个共享 x 轴并具有新的独立 y 轴的第二个 `Axes` 实例，该 y 轴显示在图表的右侧。

```python
In [21]: fig, ax1 = plt.subplots(figsize=(8, 4))
...: r = np.linspace(0, 5, 100)
...: a = 4 * np.pi * r ** 2  # 面积
...: v = (4 * np.pi / 3) * r ** 3  # 体积
...:
...: ax1.set_title("球体的表面积和体积", fontsize=16)
...: ax1.set_xlabel("半径 [m]", fontsize=16)
...:
...: ax1.plot(r, a, lw=2, color="blue")
...: ax1.set_ylabel(r"表面积 ($m^2$)", fontsize=16, color="blue")
...: for label in ax1.get_yticklabels():
...:     label.set_color("blue")
...:
...: ax2 = ax1.twinx()
...: ax2.plot(r, v, lw=2, color="red")
...: ax2.set_ylabel(r"体积 ($m^3$)", fontsize=16, color="red")
...: for label in ax2.get_yticklabels():
...:     label.set_color("red")
```

![](img/c21a613daf57e966c53c70908dccca0c_133_0.png)

图 4-19. 双轴图示例

### 轴脊

到目前为止生成的所有图表中，`Axes` 区域周围总有一个方框。这确实是科学和技术图表的常见样式，但在某些情况下，例如在表示示意图时，可能需要移动这些坐标线。构成周围方框的线在 Matplotlib 中称为轴脊，我们可以使用 `Axes.spines` 属性来更改它们的属性。例如，我们可能希望移除顶部和右侧的轴脊，并将轴脊移动到与坐标系原点重合。

`Axes` 对象的 `spines` 属性是一个字典，其键为 `right`、`left`、`top` 和 `bottom`，可用于单独访问每个轴脊。我们可以使用 `set_color` 方法将颜色设置为 `'None'`，以表示不应显示特定的轴脊。在这种情况下，我们还需要使用 `Axes.xaxis` 和 `Axes.yaxis` 的 `set_ticks_position` 方法（分别接受 `'both'`、`'top'` 或 `'bottom'` 以及 `'both'`、`'left'` 或 `'right'` 参数）移除与该轴脊关联的刻度。这些方法允许我们将周围的方框转换为 x 和 y 坐标轴，如下例所示。生成的图形如图 4-20 所示。

```python
In [22]: x = np.linspace(-10, 10, 500)
...: y = np.sin(x) / x
...:
...: fig, ax = plt.subplots(figsize=(8, 4))
...:
...: ax.plot(x, y, linewidth=2)
...:
...: # 移除顶部和右侧轴脊
...: ax.spines['right'].set_color('none')
...: ax.spines['top'].set_color('none')
...:
...: # 移除顶部和右侧轴脊的刻度
...: ax.xaxis.set_ticks_position('bottom')
...: ax.yaxis.set_ticks_position('left')
...:
...: # 将底部和左侧轴脊移动到 x = 0 和 y = 0
...: ax.spines['bottom'].set_position(('data', 0))
...: ax.spines['left'].set_position(('data', 0))
...:
...: ax.set_xticks([-10, -5, 5, 10])
...: ax.set_yticks([0.5, 1])
...:
...: # 为每个标签添加白色实心背景，
...: # 以免与绘图线重叠
...: for label in ax.get_xticklabels() + ax.get_yticklabels():
...:     label.set_bbox({'facecolor': 'white',
...:                    'edgecolor': 'white'})
```

![](img/c21a613daf57e966c53c70908dccca0c_134_0.png)

*图 4-20. 带有轴脊的图表示例*

### 高级坐标轴布局

到目前为止，我们已经使用了 `plt.figure`、`Figure.make_axes` 和 `plt.subplots` 来创建新的 `Figure` 和 `Axes` 实例，然后用于生成图表。在科学和技术可视化中，通常将多个图表打包在不同的面板中，例如在网格布局中。Matplotlib 提供了函数，可以使用各种布局策略自动创建 `Axes` 对象并将其放置在图表画布上。我们已经使用了 `plt.subplots` 函数来生成均匀的 `Axes` 对象网格。本节探讨 `plt.subplots` 函数的附加功能，并介绍 `subplot2grid` 和 `GridSpec` 布局管理器，它们在 `Axes` 对象在图表画布内的分布方式上更加灵活。

#### 插图

在深入使用更高级的坐标轴布局管理器之前，值得退一步考虑将 `Axes` 实例添加到图表画布的第一种方法的一个重要用途：`Figure.add_axes` 方法。这种方法非常适合创建*插图*，即显示在另一个图表区域内的较小图表。插图，例如，经常用于显示较大图表中特别感兴趣的放大区域，或显示一些次要的相关图表。

在 Matplotlib 中，我们可以将额外的 `Axes` 对象放置在图表画布内的任意位置，即使它们与现有的 `Axes` 对象重叠。要创建插图，请使用 `Figure.make_axes` 添加一个新的 `Axes` 对象，并指定插图应放置位置的（图表画布）坐标。以下代码生成了一个带有插图的图表的典型示例，如图 4-21 所示。在为插图创建 `Axes` 对象时，使用 `facecolor='none'` 参数可能很有用，这表示不应有背景颜色，并且插图的 `Axes` 背景应为透明。

## 第四章 ■ 绘图与可视化

```python
In [23]: fig = plt.figure(figsize=(8, 4))
    ...: def f(x):
    ...:     return 1/(1 + x**2) + 0.1/(1 + ((3 - x)/0.1)**2)
    ...: def plot_and_format_axes(ax, x, f, fontsize):
    ...:     ax.plot(x, f(x), linewidth=2)
    ...:     ax.xaxis.set_major_locator(mpl.ticker.MaxNLocator(5))
    ...:     ax.yaxis.set_major_locator(mpl.ticker.MaxNLocator(4))
    ...:     ax.set_xlabel(r"$x$", fontsize=fontsize)
    ...:     ax.set_ylabel(r"$f(x)$", fontsize=fontsize)
    ...: # main graph
    ...: ax = fig.add_axes([0.1, 0.15, 0.8, 0.8], facecolor="#f5f5f5")
    ...: x = np.linspace(-4, 14, 1000)
    ...: plot_and_format_axes(ax, x, f, 18)
    ...: x0, x1 = 2.5, 3.5
    ...: ax.axvline(x0, ymax=0.3, color="grey", linestyle=":")
    ...: ax.axvline(x1, ymax=0.3, color="grey", linestyle=":")
    ...: # inset
    ...: ax_insert = fig.add_axes([0.5, 0.5, 0.38, 0.42], facecolor='none')
    ...: x = np.linspace(x0, x1, 1000)
    ...: plot_and_format_axes(ax_insert, x, f, 14)
```

![](img/c21a613daf57e966c53c70908dccca0c_135_0.png)

图 4-21. 带有插图的图表示例

## 子图

我们已经广泛使用了 `plt.subplots`。它返回一个包含一个 `Figure` 实例和一个 NumPy 数组的元组，该数组包含函数调用中请求的每一行和每一列的 `Axes` 对象。在绘制子图网格时，通常 x 轴或 y 轴，或两者都在子图之间共享。在这种情况下，使用 `plt.subplots` 的 `sharex` 和 `sharey` 参数会很有用，因为它可以防止相同的轴标签在多个 `Axes` 上重复出现。

同样值得注意的是，`plt.subplots` 返回的包含 `Axes` 实例的 NumPy 数组的维度默认是“压缩”的；长度为 1 的维度会从数组中移除。如果请求的列数和行数都大于一，则返回一个二维数组，但如果列数或行数（或两者）为一，则返回一个一维数组（或标量，即唯一的 `Axes` 对象本身）。我们可以通过向 `plt.subplots` 函数传递 `squeeze=False` 参数来关闭 NumPy 数组维度的压缩。在这种情况下，`fig, axes = plt.subplots(nrows, ncols)` 中的 `axes` 变量始终是一个二维数组。

最后的配置调整可以通过 `plt.subplots_adjust` 函数实现，该函数允许显式设置整个 `Axes` 网格的左、右、下、上坐标，以及网格中 `Axes` 实例之间的宽度（`wspace`）和高度间距（`hspace`）。以下代码和相应的图 4-22 提供了一个逐步示例，展示了如何设置一个共享 x 和 y 轴并调整了 `Axes` 间距的 `Axes` 网格。

```python
In [24]: fig, axes = plt.subplots(2, 2, figsize=(6, 6),
   ....:                     sharex=True, sharey=True, squeeze=False)
   ....:
   ....: x1 = np.random.randn(100)
   ....: x2 = np.random.randn(100)
   ....:
   ....: axes[0, 0].set_title("Uncorrelated")
   ....: axes[0, 0].scatter(x1, x2)
   ....:
   ....: axes[0, 1].set_title("Weakly positively correlated")
   ....: axes[0, 1].scatter(x1, x1 + x2)
   ....:
   ....: axes[1, 0].set_title("Weakly negatively correlated")
   ....: axes[1, 0].scatter(x1, -x1 + x2)
   ....:
   ....: axes[1, 1].set_title("Strongly correlated")
   ....: axes[1, 1].scatter(x1, x1 + 0.15 * x2)
   ....:
   ....: axes[1, 1].set_xlabel("x")
   ....: axes[1, 0].set_xlabel("x")
   ....: axes[0, 0].set_ylabel("y")
   ....: axes[1, 0].set_ylabel("y")
   ....:
   ....: plt.subplots_adjust(left=0.1, right=0.95, bottom=0.1, top=0.95,
   ....:                     wspace=0.1, hspace=0.2)
```

![](img/c21a613daf57e966c53c70908dccca0c_137_0.png)

*图 4-22. 使用 plt.subplot 和 plt.subplot_adjust 的示例图*

### Subplot2grid

`plt.subplot2grid` 函数是 `plt.subplots` 和 `gridspec`（见下一节）之间的折中方案，它提供了比 `plt.subplots` 更灵活的 `Axes` 布局管理，同时又比 `gridspec` 更易于使用。特别是，`plt.subplot2grid` 可以创建包含跨越多行和/或多列的 `Axes` 实例的网格。`plt.subplot2grid` 接受两个必需参数：第一个参数是 `Axes` 网格的形状，形式为元组 `(nrows, ncols)`；第二个参数是一个元组 `(row, col)`，用于指定网格内的起始位置。两个可选的关键字参数 `colspan` 和 `rowspan` 可以指示新的 `Axes` 实例应跨越多少行和列。表 4-3 给出了如何使用 `plt.subplot2grid` 函数的示例。请注意，每次调用 `plt.subplot2grid` 函数都会产生一个新的 `Axes` 实例，这与 `plt.subplots` 不同，后者在一次函数调用中创建所有 `Axes` 实例并将其返回在一个 NumPy 数组中。

表 4-3. 使用 plt.subplot2grid 创建的网格布局示例及相应代码

| Axes 网格布局 | 代码 |
| :--- | :--- |
| ![网格布局](image_placeholder) | ax0 = plt.subplot2grid((3, 3), (0, 0))<br>ax1 = plt.subplot2grid((3, 3), (0, 1))<br>ax2 = plt.subplot2grid((3, 3), (1, 0), colspan=2)<br>ax3 = plt.subplot2grid((3, 3), (2, 0), colspan=3)<br>ax4 = plt.subplot2grid((3, 3), (0, 2), rowspan=2) |

### GridSpec

这里介绍的最后一个网格布局管理器是来自 `mpl.gridspec` 模块的 `GridSpec`。这是 Matplotlib 中最通用的网格布局管理器，它允许创建并非所有行和列都具有相同宽度和高度的网格，而这在使用本章前面介绍的网格布局管理器时不易实现。

`GridSpec` 对象仅用于指定网格布局，不创建任何 `Axes` 对象。在创建 `GridSpec` 类的新实例时，我们必须指定网格中的行数和列数。与其他网格布局管理器一样，我们也可以使用关键字参数 `left`、`bottom`、`right` 和 `top` 设置网格的位置，并使用 `wspace` 和 `hspace` 设置子图之间的宽度和高度间距。此外，`GridSpec` 允许使用 `width_ratios` 和 `height_ratios` 参数指定列和行的相对宽度和高度。这两个参数都应该是列表，包含网格中每个列和行大小的相对权重。例如，要生成一个两行两列的网格，其中第一行和第一列的大小是第二行和第二列的两倍，我们可以使用 `mpl.gridspec.GridSpec(2, 2, width_ratios=[2, 1], height_ratios=[2, 1])`。

一旦创建了 `GridSpec` 实例，我们就可以使用 `Figure.add_subplot` 方法创建 `Axes` 对象并将它们放置在图形画布上。作为 `add_subplot` 的参数，我们需要传递一个 `mpl.gridspec.SubplotSpec` 实例，我们可以使用类似数组的索引从 `GridSpec` 对象生成该实例：例如，给定一个 `GridSpec` 实例 `gs`，我们使用 `gs[0, 0]` 获取左上角网格元素的 `SubplotSpec` 实例，使用 `gs[:, 0]` 获取覆盖第一行的 `SubplotSpec` 实例，依此类推。表 4-4 提供了如何使用 `GridSpec` 和 `add_subplot` 创建 `Axes` 实例的具体示例。

表 4-4. 如何使用子图网格管理器 mpl.gridspec.GridSpec 的示例

| Axes 网格布局 | 代码 |
|---|---|
| ![Axes 网格布局](image1) | ```python<br>fig = plt.figure(figsize=(6, 4))<br>gs = mpl.gridspec.GridSpec(4, 4)<br>ax0 = fig.add_subplot(gs[0, 0])<br>ax1 = fig.add_subplot(gs[1, 1])<br>ax2 = fig.add_subplot(gs[2, 2])<br>ax3 = fig.add_subplot(gs[3, 3])<br>ax4 = fig.add_subplot(gs[0, 1:])<br>ax5 = fig.add_subplot(gs[1:, 0])<br>ax6 = fig.add_subplot(gs[1, 2:])<br>ax7 = fig.add_subplot(gs[2:, 1])<br>ax8 = fig.add_subplot(gs[2, 3])<br>ax9 = fig.add_subplot(gs[3, 2])<br>```<br><br>```python<br>fig = plt.figure(figsize=(4, 4))<br>gs = mpl.gridspec.GridSpec(<br>    2, 2,<br>    width_ratios=[4, 1],<br>    height_ratios=[1, 4],<br>    wspace=0.05, hspace=0.05)<br>ax0 = fig.add_subplot(gs[1, 0])<br>ax1 = fig.add_subplot(gs[0, 0])<br>ax2 = fig.add_subplot(gs[1, 1])<br>``` |

## 色彩映射图

到目前为止，我们只处理了单变量函数的图形，或者等效地，x-y 格式的二维数据。用于此目的的二维 `Axes` 对象也可以用于可视化双变量函数或 x-y-z 格式的三维数据，使用色彩映射（或热图），其中 `Axes` 区域中的每个像素根据坐标系中该点对应的 z 值着色。Matplotlib 提供了 `pcolor` 和 `imshow` 函数用于此类绘图，而 `contour` 和 `contourf` 函数通过绘制等高线而非色彩映射来绘制相同格式的数据。使用这些函数生成的图形示例如图 4-23 所示。

![](img/c21a613daf57e966c53c70908dccca0c_139_0.png)

图 4-23. 使用 pcolor、imshow、contour 和 contourf 生成的示例图

要生成一个色彩映射图，例如使用 `pcolor`，我们必须以适当的格式准备数据。虽然标准的二维图形期望使用包含 `x` 和 `y` 值的一维坐标数组，但在当前情况下，我们需要使用二维坐标数组，例如使用 NumPy 的 `meshgrid` 函数生成的数组。要绘制一个二元函数或具有两个因变量的数据，我们首先定义一维坐标数组 `x` 和 `y`，它们跨越所需的坐标范围或对应于有可用数据的值。然后，可以将 `x` 和 `y` 数组传递给 `np.meshgrid` 函数，该函数会生成所需的二维坐标数组 `X` 和 `Y`。如有必要，我们可以使用 NumPy 对 `X` 和 `Y` 进行数组计算，以评估二元函数并获得数据数组 `Z`，如单元格 In [25] 的第 1 至 3 行所示（见下文）。

一旦二维坐标和数据数组准备就绪，就可以轻松地使用例如 `pcolor`、`contour` 或 `contourf` 进行可视化，方法是将 `X`、`Y` 和 `Z` 数组作为前三个参数传递。`imshow` 方法的工作方式类似，但它只期望数据数组 `Z` 作为参数，相关的坐标范围必须使用 `extent` 参数设置，该参数应设置为格式为 `[xmin, xmax, ymin, ymax]` 的列表。其他对控制色彩映射图外观很重要的关键字参数是 `vmin`、`vmax`、`norm` 和 `cmap`：`vmin` 和 `vmax` 可用于设置映射到颜色轴的值范围。这也可以通过设置 `norm=mpl.colors.Normalize(vmin, vmax)` 来实现。`cmap` 参数指定一个颜色映射，用于将数据值映射到图中的颜色。该参数可以是包含预定义颜色映射名称的字符串，也可以是颜色映射实例。Matplotlib 中的预定义颜色映射可在 `mpl.cm` 中找到。尝试 `help(mpl.cm)` 或在 IPython 中对 `mpl.cm` 模块进行自动补全，以获取可用颜色映射的完整列表。

完整色彩映射图所需的最后一个元素是色标，它允许读者读取不同颜色对应的数值。在 Matplotlib 中，我们可以使用 `plt.colorbar` 函数将色标附加到绘制的色彩映射图上。它以绘图的句柄作为第一个参数，并接受两个可选参数 `ax` 和 `cax`，可用于控制色标在图中的出现位置。如果给出了 `ax`，则从此 Axes 对象中为新的色标腾出空间。另一方面，如果给出了 `cax`，则色标绘制在此 Axes 对象上。色标实例 `cb` 有自己的轴对象，可以使用设置轴属性的标准方法来操作 `cb.ax` 对象，例如，我们可以使用 `set_label`、`set_ticks` 和 `set_ticklabels` 方法，其方式与处理 `x` 和 `y` 轴相同。

前面段落概述的步骤在以下代码中展示，生成的图形如图 4-24 所示。`imshow`、`contour` 和 `contourf` 函数可以以几乎相同的方式使用，尽管这些函数接受额外的参数来控制其特性。例如，`contour` 和 `contourf` 函数额外接受一个参数 `N`，用于指定要绘制的等高线数量。

```
In [25]: x = y = np.linspace(-10, 10, 150)
    ...: X, Y = np.meshgrid(x, y)
    ...: Z = np.cos(X) * np.cos(Y) * np.exp(-(X/5)**2-(Y/5)**2)
    ...:
    ...: fig, ax = plt.subplots(figsize=(6, 5))
    ...:
    ...: norm = mpl.colors.Normalize(-abs(Z).max(), abs(Z).max())
    ...: p = ax.pcolor(X, Y, Z, norm=norm, cmap=mpl.cm.bwr)
    ...:
    ...: ax.axis('tight')
    ...: ax.set_xlabel(r"$x$", fontsize=18)
    ...: ax.set_ylabel(r"$y$", fontsize=18)
    ...: ax.xaxis.set_major_locator(mpl.ticker.MaxNLocator(4))
    ...: ax.yaxis.set_major_locator(mpl.ticker.MaxNLocator(4))
    ...: cb = fig.colorbar(p, ax=ax)
    ...: cb.set_label(r"$z$", fontsize=18)
    ...: cb.set_ticks([-1, -.5, 0, .5, 1])
```

所有可用颜色映射的精美可视化可在 http://scipy-cookbook.readthedocs.io/items/Matplotlib_Show_colormaps.html 获取。该页面还描述了如何创建新的颜色映射。

## 三维图

上一节讨论的色彩映射图通过在二维图中对数据进行颜色编码来可视化具有两个因变量的数据。可视化相同类型数据的另一种方法是使用三维图，其中引入了第三个轴 z，并且图形以透视方式显示在屏幕上。在 Matplotlib 中，绘制三维图需要使用不同的轴对象，即 `mpl_toolkits.mplot3d` 模块中可用的 `Axes3D` 对象。我们可以使用 `Axes3D` 类的构造函数显式创建一个支持三维的 Axes 实例，方法是传递一个 Figure 实例作为参数：`ax = Axes3D(fig)`。或者，我们可以使用 `add_subplot` 函数并指定 `projection='3d'` 参数。

```
ax = fig.add_subplot(1, 1, 1, projection='3d')
```

或者使用 `plt.subplots` 并指定 `subplot_kw={'projection': '3d'}` 参数。

```
fig, ax = plt.subplots(1, 1, figsize=(8, 6), subplot_kw={'projection': '3d'})
```

通过这种方式，我们可以使用之前用于二维图的所有轴布局方法，只要我们适当地指定 `projection` 参数即可。请注意，使用 `add_subplot` 时，可以在同一图形中混合使用具有二维和三维投影的轴对象，但使用 `plt.subplots` 时，`subplot_kw` 参数适用于添加到图形的所有子图。

创建并添加支持三维的 Axes 实例到图形后（例如，使用上一段描述的方法之一），`Axes3D` 类的方法（如 `plot_surface`、`plot_wireframe` 和 `contour`）可用于在三维透视图中将数据绘制为曲面。这些函数的使用方式与上一节中使用颜色映射的方式几乎相同：这些三维绘图函数都接受二维坐标和数据数组 `X`、`Y` 和 `Z` 作为前几个参数。每个函数还接受额外的参数来调整特定属性。例如，`plot_surface` 函数接受 `rstride` 和 `cstride` 参数（行和列步长），用于从输入数组中选择数据（以避免数据点过于密集）。`contour` 和 `contourf` 函数接受可选参数 `zdir` 和 `offset`，用于选择投影方向（允许的值为 "x"、"y" 和 "z"）以及显示投影的平面。

除了用于三维曲面绘图的方法外，还有适用于二维轴的线图和散点图函数的直接推广，例如 `plot`、`scatter`、`bar` 和 `bar3d`，在 `Axes3D` 类中可用的版本接受一个额外的参数用于 z 坐标。与它们的二维版本类似，这些函数期望一维数据数组，而不是用于曲面图的二维坐标数组。

至于轴标题、标签、刻度和刻度标签，前面描述的用于二维图的所有方法都可以直接推广到三维图。例如，有新的方法 `set_zlabel`、`set_zticks` 和 `set_zticklabels` 用于操作新 z 轴的属性。`Axes3D` 对象还提供了用于三维特定操作和属性的新类方法。`view_init` 方法可用于更改查看图形的角度，它接受仰角和方位角（以度为单位）作为第一个和第二个参数。

如何使用这些三维绘图函数的示例在下一节中给出，生成的图形如图 4-25 所示。

```
In [26]: fig, axes = plt.subplots(1, 3, figsize=(14, 4),
     ...:                     subplot_kw={'projection': '3d'})
     ...:
     ...: def title_and_labels(ax, title):
     ...:     ax.set_title(title)
     ...:     ax.set_xlabel("$x$", fontsize=16)
     ...:     ax.set_ylabel("$y$", fontsize=16)
     ...:     ax.set_zlabel("$z$", fontsize=16)
     ...:
     ...: x = y = np.linspace(-3, 3, 74)
     ...: X, Y = np.meshgrid(x, y)
     ...:
     ...: R = np.sqrt(X**2 + Y**2)
     ...: Z = np.sin(4 * R) / R
     ...:
     ...: norm = mpl.colors.Normalize(-abs(Z).max(), abs(Z).max())
     ...:
     ...: p = axes[0].plot_surface(
     ...:     X, Y, Z, rstride=1, cstride=1, linewidth=0, antialiased=False,
     ...:     norm=norm, cmap=mpl.cm.Blues)
     ...:
     ...: cb = fig.colorbar(p, ax=axes[0], shrink=0.6)
     ...: title_and_labels(axes[0], "plot_surface")
     ...:
     ...: p = axes[1].plot_wireframe(X, Y, Z, rstride=2, cstride=2,
     ...:                           color="darkgrey")
     ...: title_and_labels(axes[1], "plot_wireframe")
     ...:
     ...: cset = axes[2].contour(X, Y, Z, zdir='z', offset=0, norm=norm,
     ...:                       cmap=mpl.cm.Blues)
     ...: cset = axes[2].contour(X, Y, Z, zdir='y', offset=3, norm=norm,
     ...:                       cmap=mpl.cm.Blues)
     ...: title_and_labels(axes[2], "contour")
```

## 第四章 ■ 绘图与可视化

![](img/c21a613daf57e966c53c70908dccca0c_143_0.png)

![](img/c21a613daf57e966c53c70908dccca0c_143_1.png)

![](img/c21a613daf57e966c53c70908dccca0c_143_2.png)

图 4-25. 使用 `plot_surface`、`plot_wireframe` 和 `contour` 生成的三维曲面图和等高线图

## 总结

本章介绍了使用 Matplotlib 生成二维和三维图形的基础知识。可视化是计算科学家和工程师最重要的工具之一，既可作为处理计算问题时的分析工具，也可用于展示和交流计算结果。可视化是计算工作流程中不可或缺的一部分，能够快速可视化和探索数据，以及能够生成细节可控、完美无瑕的出版级图表，这两者同等重要。Matplotlib 是一个出色的通用工具，既适用于探索性可视化，也适用于生成出版级图形。然而，Matplotlib 在实现某些功能方面存在局限性，尤其是在交互性和高质量三维图形方面。因此，对于更专业的场景，我建议探索科学 Python 生态系统中其他可用的图形库，其中一些在本章开头已简要提及。

## 延伸阅读

专门介绍 Matplotlib 库的书籍包括 S. Tosi 所著的 *Matplotlib for Python Developers*（Packt, 2009）和 A. Devert 所著的 *Matplotlib Plotting Cookbook*（Packt, 2014）。I. Milovanovi 所著的 *Python Data Visualization Cookbook*（Packt, 2013）和 W. McKinney 所著的 *Python for Data Analysis*（O'Reilly, 2013）也广泛涵盖了该库。关于数据可视化、风格指南和可视化良好实践的有趣讨论，请参阅 N. Yau 所著的 *Visualize This*（Wiley, 2011）和 J. Steele 所著的 *Beautiful Visualization*（O'Reilly, 2010）。

128

## 第五章

## 方程求解

前面的章节讨论了通用的方法和技术，即基于数组的数值计算、符号计算和可视化。这些方法是科学计算的基石，构成了我们解决计算问题时可用的基本工具集。

本章开始探索使用这些基本技术解决来自应用数学和计算科学不同领域的问题。本章的主题是代数方程求解。这是一个广泛的主题，需要应用多个数学领域的理论和技术。在讨论方程求解时，我们必须区分单变量方程和多变量方程（即包含一个未知变量或多个未知变量的方程）。此外，我们需要区分线性方程和非线性方程。这种分类很有用，因为求解这些类型的方程需要应用不同的数学方法和途径。

让我们从线性方程组开始，它们非常有用，并在科学的每个领域都有重要应用。线性代数理论使我们能够直接求解线性方程，而非线性方程通常难以求解，并且通常需要更复杂和计算要求更高的方法。线性系统如此普遍的重要原因是它们易于求解，并且可用于更复杂非线性系统的局部近似。例如，通过考虑展开点附近的小变化，非线性系统通常可以在展开点的局部邻域内用线性系统近似。然而，线性化只能描述局部特性，非线性问题的全局分析需要其他技术。这些方法通常采用迭代方法来逐步构建对解的越来越精确的估计。

本章在可能的情况下使用 SymPy 符号化地求解方程，并使用 SciPy 库中的线性代数模块数值化地求解线性方程组。SciPy 的 `optimize` 模块中的求根函数用于处理非线性问题。

> **SciPy** SciPy 是一个 Python 库，是 Python 科学计算环境的统称，也是许多 Python 科学计算核心库的伞形组织。SciPy 库实际上是一个高级科学计算库的集合，这些库彼此之间或多或少是独立的。SciPy 库构建在 NumPy 之上，NumPy 提供了基本的数组数据结构和对这些数组的基本操作。SciPy 中的模块提供了特定领域的高级计算方法，例如线性代数、优化、插值、积分等的例程。在撰写本文时，SciPy 的最新版本是 1.11.1。更多信息请参见 [www.scipy.org](http://www.scipy.org)。

## 导入模块

SciPy 模块 `scipy` 应被视为一个按需选择性导入的模块集合。本章使用 `scipy.linalg` 模块求解线性方程组，使用 `scipy.optimize` 模块求解非线性方程。假设这些 SciPy 模块按如下方式导入。

```
In [1]: from scipy import linalg as la
In [2]: from scipy import optimize
```

本章还使用了前面章节介绍的 NumPy、SymPy 和 Matplotlib 库。假设这些库按以下约定导入。

```
In [3]: import sympy
In [4]: sympy.init_printing()
In [5]: import numpy as np
In [6]: import matplotlib.pyplot as plt
```

### 线性方程组

线性代数的一个重要应用是求解线性方程组。我们已经在第 3 章中遇到了 SymPy 库中的线性代数功能。NumPy 和 SciPy 库中也有线性代数模块，`numpy.linalg` 和 `scipy.linalg`，它们共同为完全由数值因子和参数指定的数值问题提供线性代数例程。

线性方程组通常可以写成以下形式

$$a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n = b_1,$$
$$a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n = b_2,$$
$$\dots$$
$$a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n = b_m.$$

这是一个包含 $m$ 个方程和 $n$ 个未知变量 $\{x_1, x_2, \dots, x_n\}$ 的线性系统，其中 $a_{mn}$ 和 $b_m$ 是已知参数或常数值。处理线性方程组时，将其写成矩阵形式很方便：

$$\begin{pmatrix} a_{11} & a_{12} & \dots & a_{1n} \\ a_{21} & a_{22} & \dots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \dots & a_{mn} \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{pmatrix} = \begin{pmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{pmatrix},$$

或简写为 $Ax = b$，其中 $A$ 是一个 $m \times n$ 矩阵，$b$ 是一个 $m \times 1$ 矩阵（或 $m$ 维向量），$x$ 是未知的 $n \times 1$ 解矩阵（或 $n$ 维向量）。根据矩阵 $A$ 的性质，解向量 $x$ 可能存在也可能不存在，如果解存在，它也不一定是唯一的。然而，如果解存在，那么向量 $b$ 可以解释为矩阵 $A$ 列的线性组合，其系数由解向量 $x$ 中的元素给出。

当 $n < m$ 时，系统被称为欠定系统，因为它包含的方程少于未知数，因此无法完全确定唯一解。另一方面，如果 $m > n$，则方程被称为超定方程。这通常会导致约束冲突，方程组无解。

### 方阵系统

$m = n$ 的方阵系统是一个重要的特例。它对应于方程数量等于未知变量数量的情况，并且可能具有唯一解。为了使唯一解存在，矩阵 $A$ 必须是*非奇异*的，此时 $A$ 的逆存在，解可以写成 $x = A^{-1}b$。如果矩阵 $A$ 是奇异的，即矩阵的秩小于 $n$，$\text{rank}(A) < n$，或者等价地，如果其行列式为零，$\det A = 0$，那么方程 $Ax = b$ 可能无解或有无穷多解，这取决于右端向量 $b$。对于秩亏矩阵，$\text{rank}(A) < n$，某些列或行可以表示为其他列或向量的线性组合。因此，它们对应于没有新约束的方程，系统是欠定的。计算定义线性方程组的矩阵 $A$ 的秩是一种有用的方法，它可以告诉我们矩阵是否奇异以及解是否存在。

当 $A$ 具有满秩时，解保证存在。然而，可能无法精确计算解。矩阵的*条件数* $\text{cond}(A)$ 衡量线性方程组的条件好坏。如果条件数接近 1，则系统是*良态*的（条件数 1 是理想的），如果条件数很大，则系统是*病态*的。病态方程组的解可能有很大的误差。简单的误差分析可以为条件数提供直观的解释。假设一个形式为 $Ax = b$ 的线性方程组，其中 $x$ 是解向量。现在考虑 $b$ 的一个小变化，比如 $\delta b$，它导致解的相应变化 $\delta x$，由 $A(x + \delta x) = b + \delta b$ 给出。由于方程的线性，我们有 $A\delta x = \delta b$。现在要考虑的一个重要问题是：$x$ 的相对变化与 $b$ 的相对变化相比有多大？数学上，我们可以用这些向量的范数之比来表述这个问题。具体来说，我们感兴趣的是比较 $\|\delta x\|/\|x\|$ 和 $\|\delta b\|/\|b\|$，其中 $\|x\|$ 表示 $x$ 的范数。利用矩阵范数关系 $\|Ax\| \leq \|A\| \cdot \|x\|$，我们可以写出以下内容。

$$\frac{\|\delta x\|}{\|x\|} = \frac{\|A^{-1}\delta b\|}{\|x\|} \leq \frac{\|A^{-1}\| \cdot \|\delta b\|}{\|x\|} = \frac{\|A^{-1}\| \cdot \|b\|}{\|x\|} \cdot \frac{\|\delta b\|}{\|b\|} \leq \|A^{-1}\| \cdot \|A\| \cdot \frac{\|\delta b\|}{\|b\|}$$

因此，给定向量 $b$ 的相对误差，解 $x$ 的相对误差的界限由 $\text{cond}(A) \equiv \|A^{-1}\| \cdot \|A\|$ 给出，根据定义，这是矩阵 $A$ 的条件数。这意味着对于以病态矩阵 $A$ 为特征的线性方程组，即使 $b$ 向量中的微小扰动也可能导致解向量 $x$ 中的大误差。这在使用浮点数的数值解中尤为重要，因为浮点数只是实数的近似值。因此，在数值求解线性方程组时，查看条件数以估计解的准确性非常重要。

符号矩阵的秩、条件数和范数可以在 SymPy 中使用 `Matrix` 方法 `rank`、`condition_number` 和 `norm` 计算，对于数值问题，我们可以使用 NumPy 函数 `np.linalg.matrix_rank`、`np.linalg.cond` 和 `np.linalg.norm`。例如，考虑以下两个线性方程的系统。

$$2x_1 + 3x_2 = 4$$
$$5x_1 + 4x_2 = 3$$

这两个方程对应于 $(x_1, x_2)$ 平面上的直线，它们的交点是方程组的解。如图 5-1 所示，该图绘制了对应于两个方程的直线，直线相交于 $(-1, 2)$。

## 第五章 方程求解

我们可以通过为 $A$ 和 $b$ 创建矩阵对象，并使用以下代码计算矩阵 $A$ 的秩、条件数和范数，从而在 SymPy 中定义这个问题。

```
In [8]: A = sympy.Matrix([[2, 3], [5, 4]])
In [9]: b = sympy.Matrix([4, 3])
In [10]: A.rank()
Out[10]: 2
In [11]: A.condition_number()
Out[11]: \frac{\sqrt{27+2\sqrt{170}}}{\sqrt{27-2\sqrt{170}}}
In [12]: sympy.N(_)
Out[12]: 7.58240137440151
In [13]: A.norm()
Out[13]: 3\sqrt{6}
```

我们也可以在 NumPy/SciPy 中做同样的事情，使用 NumPy 数组表示 $A$ 和 $b$，并使用 `np.linalg` 和 `scipy.linalg` 模块中的函数。

```
In [14]: A = np.array([[2, 3], [5, 4]])
In [15]: b = np.array([4, 3])
In [16]: np.linalg.matrix_rank(A)
Out[16]: 2
In [17]: np.linalg.cond(A)
Out[17]: 7.5824013744
In [18]: np.linalg.norm(A)
Out[18]: 7.34846922835
```

求解线性问题的一种直接方法是计算矩阵 $A$ 的逆矩阵，然后将其与向量 $b$ 相乘，例如在之前的解析讨论中就是这样使用的。然而，这不是寻找解向量 $x$ 最有效的计算方法。一种更好的方法是对矩阵 $A$ 进行 LU 分解，使得 $A = LU$，其中 $L$ 是下三角矩阵，$U$ 是上三角矩阵。

给定 $L$ 和 $U$，可以通过首先使用前向代入法求解 $Ly = b$，然后使用后向代入法求解 $Ux = y$ 来高效地构造解向量 $x$。由于 $L$ 和 $U$ 是三角矩阵，这两个过程在计算上是高效的。

在 SymPy 中，我们可以使用 `sympy.Matrix` 类的 `LUdecomposition` 方法执行符号 LU 分解。此方法返回新的 `Matrix` 对象，分别对应 $L$ 和 $U$ 矩阵，以及一个行交换矩阵。当我们需要求解方程组 $Ax = b$ 时，我们不需要显式计算 $L$ 和 $U$ 矩阵。但我们可以使用 `LUsolve` 方法，该方法在内部执行 LU 分解，并使用这些因子求解方程组。回到前面的例子，我们可以使用以下代码计算 $L$ 和 $U$ 因子并求解方程组。

```
In [19]: A = sympy.Matrix([[2, 3], [5, 4]])
In [20]: b = sympy.Matrix([4, 3])
In [21]: L, U, _ = A.LUdecomposition()
In [22]: L
Out[22]: 
\begin{bmatrix}
1 & 0 \n5/2 & 1
\end{bmatrix}
In [23]: U
Out[23]: 
\begin{bmatrix}
2 & 3 \n0 & -7/2
\end{bmatrix}
In [24]: L * U
Out[24]: 
\begin{bmatrix}
2 & 3 \n5 & 4
\end{bmatrix}
In [25]: x = A.solve(b); x # equivalent to A.LUsolve(b)
Out[25]: 
\begin{bmatrix}
-1 \n2
\end{bmatrix}
```

对于数值问题，我们可以使用 SciPy 线性代数模块中的 `la.lu` 函数。它返回一个置换矩阵 $P$ 以及 $L$ 和 $U$ 矩阵，使得 $A = PLU$。与 SymPy 类似，我们可以使用 `la.solve` 函数求解线性系统 $Ax = b$，而无需显式计算 $L$ 和 $U$ 矩阵，该函数以 $A$ 矩阵和 $b$ 向量作为参数。这通常是使用 SciPy 求解数值线性方程组的首选方法。

```
In [26]: A = np.array([[2, 3], [5, 4]])
In [27]: b = np.array([4, 3])
In [28]: P, L, U = la.lu(A)
In [29]: L
Out[29]: array([[ 1. ,  0. ],
       [ 0.4,  1. ]])
In [30]: U
Out[30]: array([[ 5. ,  4. ],
       [ 0. ,  1.4]])
In [31]: P.dot(L.dot(U))
Out[31]: array([[ 2.,  3.],
       [ 5.,  4.]])
In [32]: la.solve(A, b)
Out[32]: array([-1.,  2.])
```

使用 SymPy 的优势在于我们可以获得精确结果，并且还可以在矩阵中包含符号变量。然而，并非所有问题都可以符号求解，或者有些可能会产生极其冗长的结果。另一方面，使用 NumPy/SciPy 进行数值计算的优势在于我们保证能获得结果。然而，由于浮点误差，它将是一个近似解。请参见以下代码（In [38]），其中有一个示例说明了符号方法和数值方法之间的差异，以及数值方法对于条件数较大的方程组可能很敏感。此示例求解方程组

$$\begin{pmatrix} 1 & \sqrt{p} \\ 1 & \frac{1}{\sqrt{p}} \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$$

当 $p=1$ 时该系统是奇异的，当 $p$ 在 1 附近时是病态的。使用 SymPy，可以很容易地找到解如下。

```
In [33]: p = sympy.symbols("p", positive=True)
In [34]: A = sympy.Matrix([[1, sympy.sqrt(p)], [1, 1/sympy.sqrt(p)]])
In [35]: b = sympy.Matrix([1, 2])
In [36]: x = A.solve(b)
In [37]: x
Out[37]: 
$$\begin{pmatrix} \frac{2p-1}{p-1} \\ -\frac{\sqrt{p}}{p-1} \end{pmatrix}$$
```

此符号解与数值解的比较如图 5-2 所示。这里，数值解中的误差是由于数值浮点误差造成的，并且在 $p=1$ 附近（系统具有较大条件数的地方）数值误差显著增大。此外，如果 $A$ 或 $b$ 中存在其他误差源，$x$ 中的相应误差可能更为严重。

```
In [38]: # Symbolic problem specification
    ...: p = sympy.symbols("p", positive=True)
    ...: A = sympy.Matrix([[1, sympy.sqrt(p)], [1, 1/sympy.sqrt(p)]])
    ...: b = sympy.Matrix([1, 2])
    ...:
    ...: # Solve symbolically
    ...: x_sym_sol = A.solve(b)
    ...: Acond = A.condition_number().simplify()
    ...:
    ...: # Numerical problem specification
    ...: AA = lambda p: np.array([[1, np.sqrt(p)], [1, 1/np.sqrt(p)]])
    ...: bb = np.array([1, 2])
    ...: x_num_sol = lambda p: np.linalg.solve(AA(p), bb)
    ...:
    ...: # Graph the difference between the symbolic (exact) and numerical results
    ...: fig, axes = plt.subplots(1, 2, figsize=(12, 4))
    ...:
    ...: p_vec = np.linspace(0.9, 1.1, 200)
    ...: for n in range(2):
    ...:     x_sym = np.array([x_sym_sol[n].subs(p, pp).evalf() for pp in p_vec])
    ...:     x_num = np.array([x_num_sol(pp)[n] for pp in p_vec])
    ...:     axes[0].plot(p_vec, (x_num - x_sym)/x_sym, 'k')
    ...: axes[0].set_title("Error in solution\n(numerical - symbolic)/symbolic")
    ...: axes[0].set_xlabel(r'$p$', fontsize=18)
    ...:
    ...: axes[1].plot(p_vec, [Acond.subs(p, pp).evalf() for pp in p_vec])
    ...: axes[1].set_title("Condition number")
    ...: axes[1].set_xlabel(r'$p$', fontsize=18)
```

**图 5-2.** 相对数值误差（左）和条件数（右）作为参数 $p$ 的函数的图形

### 矩形系统

矩形系统，其中 $m \neq n$，可以是欠定的或超定的。欠定系统的变量多于方程，因此解无法完全确定。因此，对于这样的系统，解必须用剩余的自由变量来表示。这使得在数值上处理这类问题变得困难，但通常可以使用符号方法来代替。

例如，考虑欠定线性方程组

$$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 7 \\ 8 \end{pmatrix}.$$

有三个未知变量，但只有两个方程对这些变量之间的关系施加了约束。通过将此方程写为 $Ax - b = 0$，我们可以使用 SymPy 的 `sympy.solve` 函数获得 $x_1$ 和 $x_2$ 的解，该解由剩余的自由变量 $x_3$ 参数化。

```
In [39]: x_vars = sympy.symbols("x_1, x_2, x_3")
In [40]: A = sympy.Matrix([[1, 2, 3], [4, 5, 6]])
In [41]: x = sympy.Matrix(x_vars)
In [42]: b = sympy.Matrix([7, 8])
In [43]: sympy.solve(A*x - b, x_vars)
Out[43]: {x_1: x_3 - 19/3, 0.5*x_2: -2*x_3 + 20/3}
```

这得到了符号解 $x_1 = x_3 - 19/3$ 和 $x_2 = -2x_3 + 20/3$，它定义了由 $\{x_1, x_2, x_3\}$ 张成的三维空间中的一条直线。因此，这条直线上的任何点都满足这个欠定方程组。

另一方面，如果系统是超定的，即方程多于未知变量（$m > n$），那么我们可能拥有比自由度更多的约束，通常这样的系统没有精确解。然而，寻找超定系统的近似解通常是有意义的。这种情况出现的一个例子是数据拟合：假设我们有一个模型，其中变量 $y$ 是变量 $x$ 的二次多项式，即 $y = A + Bx + Cx^2$。我们希望将此模型拟合到实验数据。这里，$y$ 关于 $x$ 是非线性的，但 $y$ 关于三个未知系数 $A$、$B$ 和 $C$ 是线性的，这一事实可以用来将模型写成一个线性方程组。如果我们收集了 $m$ 对变量 $x$ 和 $y$ 的数据 $\{(x_i, y_i)\}_{i=1}^m$，我们可以将模型写成一个 $m \times 3$ 的方程组：

$$\begin{pmatrix} 1 & x_1 & x_1^2 \\ \vdots & \vdots & \vdots \\ 1 & x_m & x_m^2 \end{pmatrix} \begin{pmatrix} A \\ B \\ C \end{pmatrix} = \begin{pmatrix} y_1 \\ \vdots \\ y_m \end{pmatrix}.$$

如果 $m = 3$，我们可以求解未知的模型参数 $A$、$B$ 和 $C$，假设系统矩阵是非奇异的。然而，直观上很清楚，如果数据有噪声，并且如果我们使用超过三个数据点，我们应该能够获得模型参数的更准确估计。

然而，对于 $m > 3$，通常没有精确解，我们需要引入一个近似解来最佳拟合超定系统 $Ax \approx b$。对于这个系统，最佳拟合的一个自然定义是最小化平方误差之和，$\min_x \sum_{i=1}^m (r_i)^2$，其中 $r = b - Ax$ 是残差向量。这导致了问题 $Ax \approx b$ 的*最小二乘*解，它最小化了数据点与线性解之间的距离。在 SymPy 中，我们可以使用 `solve_least_squares` 方法求解超定系统的最小二乘解；对于数值问题，我们可以使用 SciPy 函数 `la.lstsq`。

以下代码演示了如何使用 SciPy 的 `la.lstsq` 方法来拟合上一节中考虑的示例模型，结果如图 5-3 所示。首先，我们定义模型的真实参数，然后通过向真实模型关系添加随机噪声来模拟测量数据。然后使用 `la.lstsq` 函数求解最小二乘问题，该函数除了返回解向量 $x$ 外，还返回平方误差总和（残差 $r$）、矩阵 $A$ 的秩 `rank` 和奇异值 `sv`。然而，以下示例仅使用解向量 $x$。

```
In [44]: # define true model parameters
    ...: x = np.linspace(-1, 1, 100)
    ...: a, b, c = 1, 2, 3
    ...: y_exact = a + b * x + c * x**2
    ...:
    ...: # simulate noisy data
    ...: m = 100
    ...: X = 1 - 2 * np.random.rand(m)
    ...: Y = a + b * X + c * X**2 + np.random.randn(m)
    ...:
    ...: # fit the data to the model using linear least square
    ...: A = np.vstack([X**0, X**1, X**2])  # see np.vander for alternative
    ...: sol, r, rank, sv = la.lstsq(A.T, Y)
    ...:
    ...: y_fit = sol[0] + sol[1] * x + sol[2] * x**2
    ...: fig, ax = plt.subplots(figsize=(12, 4))
    ...:
```

...: ax.plot(X, Y, 'go', alpha=0.5, label='模拟数据')
...: ax.plot(x, y_exact, 'k', lw=2, label='真实值 $y = 1 + 2x + 3x^2$')
...: ax.plot(x, y_fit, 'b', lw=2, label='最小二乘拟合')
...: ax.set_xlabel(r"$x$", fontsize=18)
...: ax.set_ylabel(r"$y$", fontsize=18)
...: ax.legend(loc=2)

![](img/c21a613daf57e966c53c70908dccca0c_152_0.png)

要使数据与模型良好拟合，所使用的描述数据的模型必须与产生数据的底层过程高度对应。以下示例（In [45]）和图5-4将前一个示例中使用的相同数据分别拟合到一个线性模型和一个高阶多项式模型（最高15阶）。前者对应于**欠拟合**，即对数据使用了过于简单的模型；后者对应于**过拟合**，即对数据使用了过于复杂的模型，因此模型不仅拟合了趋势和相关模式，还拟合了测量噪声。使用适当的模型是数据拟合中一个重要且微妙的方面。

```
In [45]: # 使用线性最小二乘法将数据拟合到模型：
...: # 1阶多项式
...: A = np.vstack([X**n for n in range(2)])
...: sol, r, rank, sv = la.lstsq(A.T, Y)
...: y_fit1 = sum([s * x**n for n, s in enumerate(sol)])
...:
...: # 15阶多项式
...: A = np.vstack([X**n for n in range(16)])
...: sol, r, rank, sv = la.lstsq(A.T, Y)
...: y_fit15 = sum([s * x**n for n, s in enumerate(sol)])
...:
...: fig, ax = plt.subplots(figsize=(12, 4))
...: ax.plot(X, Y, 'go', alpha=0.5, label='模拟数据')
...: ax.plot(x, y_exact, 'k', lw=2, label='真实值 $y = 1 + 2x + 3x^2$')
...: ax.plot(x, y_fit1, 'b', lw=2, label='最小二乘拟合 [1阶]')
...: ax.plot(x, y_fit15, 'm', lw=2, label='最小二乘拟合 [15阶]')
...: ax.set_xlabel(r"$x$", fontsize=18)
...: ax.set_ylabel(r"$y$", fontsize=18)
...: ax.legend(loc=2)
```

![](img/c21a613daf57e966c53c70908dccca0c_153_0.png)

图5-4. 演示使用线性最小二乘法对数据进行欠拟合和过拟合的图表

### 特征值问题

一个具有重大理论和实践意义的特殊方程组是特征值方程 $Ax = \lambda x$，其中 A 是一个 $N \times N$ 的方阵，$x$ 是一个未知向量，$\lambda$ 是一个未知标量。这里 $x$ 是矩阵 $A$ 的一个特征向量，$\lambda$ 是一个特征值。特征值方程 $Ax = \lambda x$ 与线性方程组 $Ax = b$ 非常相似，但请注意，这里的 $x$ 和 $\lambda$ 都是未知的，因此我们不能直接应用相同的技术来求解这个方程。求解这个特征值问题的标准方法是将方程重写为 $(A - I\lambda)x = 0$，并注意到为了存在非平凡解（$x \neq 0$），矩阵 $A - I\lambda$ 必须是奇异的，其行列式必须为零，即 $\det(A - I\lambda) = 0$。这给出了一个 N 阶多项式方程（特征多项式），其 $N$ 个根给出了 $N$ 个特征值 $\{\lambda_n\}_{n=1}^N$。一旦知道了特征值，就可以使用标准的前向代入法求解方程 $(A - I\lambda_n)x_n = 0$ 以得到第 N 个特征向量 $x_n$。

SymPy 和 SciPy 中的线性代数包包含用于求解特征值问题的求解器。在 SymPy 中，我们可以使用 `Matrix` 类的 `eigvals` 和 `eigenvects` 方法，它们可以计算某些元素为符号表达式的矩阵的特征值和特征向量。例如，我们可以使用以下代码计算一个具有符号元素的对称 $2 \times 2$ 矩阵的特征值和特征向量。

```
In [46]: eps, delta = sympy.symbols("epsilon, Delta")
In [47]: H = sympy.Matrix([[eps, delta], [delta, -eps]])
In [48]: H
Out[48]: 
$\begin{pmatrix} \varepsilon & \Delta \\ \Delta & -\varepsilon \end{pmatrix}$

In [49]: H.eigvals()
Out[49]: 
$\{-\sqrt{\varepsilon^2 + \Delta^2} : 1, \sqrt{\varepsilon^2 + \Delta^2} : 1\}$

In [50]: H.eigenvects()
Out[50]: 
$\left[\left(-\sqrt{\varepsilon^2 + \Delta^2}, 1, \left[\begin{bmatrix} -\frac{\varepsilon + \sqrt{\varepsilon^2 + \Delta^2}}{\Delta} \\ 1 \end{bmatrix}\right]\right), \left(\sqrt{\varepsilon^2 + \Delta^2}, 1, \left[\begin{bmatrix} -\frac{\varepsilon - \sqrt{\varepsilon^2 + \Delta^2}}{\Delta} \\ 1 \end{bmatrix}\right]\right)\right]$
```

`eigvals` 方法的返回值是一个字典，其中每个特征值是一个键，对应的值是该特定特征值的重数。这里的特征值是 $-\sqrt{\varepsilon^2 + \Delta^2}$ 和 $\sqrt{\varepsilon^2 + \Delta^2}$，每个的重数都为1。`eigenvects` 的返回值更为复杂：它返回一个列表，其中每个元素是一个元组，包含一个特征值、该特征值的重数以及一个特征向量列表。每个特征值的特征向量数量等于其重数。对于当前示例，我们可以解包 `eigenvects` 返回的值，并使用例如以下方法验证两个特征向量是正交的。

```
In [51]: (eval1, _, evec1), (eval2, _, evec2) = H.eigenvects()
In [52]: sympy.simplify(evec1[0].T * evec2[0])
Out[52]: [0]
```

使用这些方法获得特征值和特征向量的解析表达式通常非常理想，但不幸的是，它只适用于小矩阵。对于任何大于 $3 \times 3$ 的矩阵，解析表达式通常会变得极其冗长且难以处理，即使使用像 SymPy 这样的计算机代数系统也是如此。因此，对于更大的系统，我们必须采用完全数值的方法。我们可以使用 SciPy 线性代数包中的 `la.eigvals` 和 `la.eig` 函数。Hermitian 矩阵或实对称矩阵具有实值特征值。对于这类矩阵，使用 `la.eigvalsh` 和 `la.eigh` 函数更为有利，这保证了函数返回的特征值存储在具有实数值的 NumPy 数组中。例如，要使用 `la.eig` 求解数值特征值问题，我们可以使用以下代码。

```
In [53]: A = np.array([[1, 3, 5], [3, 5, 3], [5, 3, 9]])
In [54]: evals, evecs = la.eig(A)
In [55]: evals
Out[55]: array([ 13.35310908+0.j, -1.75902942+0.j, 3.40592034+0.j])
In [56]: evecs
Out[56]: array([[ 0.42663918, 0.90353276, -0.04009445],
       [ 0.43751227, -0.24498225, -0.8651975 ],
       [ 0.79155671, -0.35158534, 0.49982569]])
In [57]: la.eigvalsh(A)
Out[57]: array([ -1.75902942, 3.40592034, 13.35310908])
```

由于本例中的矩阵是对称的，我们可以使用 `la.eigh` 和 `la.eigvalsh`，它们会给出实数值的特征值数组，如前面代码清单中的 `Out[57]` 单元格所示。

## 非线性方程

本节考虑*非线性*方程。如前面章节所讨论的线性方程组在科学计算中具有根本重要性，因为它们易于求解，并且可以作为许多计算方法和技术的重要构建模块。然而，在自然科学和工程学科中，许多（如果不是大多数）系统本质上是非线性的。

根据定义，一个线性函数 $f(x)$ 满足可加性 $f(x + y) = f(x) + f(y)$ 和齐次性 $f(\alpha x) = \alpha f(x)$，这可以一起写成叠加原理 $f(\alpha x + \beta y) = \alpha f(x) + \beta f(y)$。这给出了线性的精确定义。相比之下，*非线性*函数是不满足这些条件的函数。非线性是一个更广泛的概念；一个函数可以以多种方式是非线性的。然而，包含幂次大于一的变量的表达式是非线性的。例如，$x^2 + x + 1$ 由于 $x^2$ 项而是非线性的。

# 第5章 ■ 方程求解

一个非线性方程总可以写成 $f(x) = 0$ 的形式，其中 $f(x)$ 是一个非线性函数，我们寻求 $x$ 的值（可以是标量或向量）使得 $f(x)$ 为零。这个 $x$ 就是函数 $f(x)$ 的根，方程求解通常被称为*求根*。与本章前一节不同，这里我们需要区分单变量方程求解和多变量方程，以及单个方程和方程组。

### 单变量方程

单变量函数 $f(x)$ 是仅依赖于单个标量变量 $x$ 的函数，相应的单变量方程是 $f(x) = 0$。这类方程的典型例子是多项式，如 $x^2 - x + 1 = 0$，以及包含初等函数的表达式，如 $x^3 - 3 \sin(x) = 0$ 和 $\exp(x) - 2 = 0$。与线性系统不同，没有通用的方法来确定非线性方程是否有解、有多个解，或者给定的解是否是唯一的。这可以从非线性函数的图形可以以任意数量的方式与 $y = 0$ 相交这一事实直观地理解。

由于可能的情况非常多，很难开发出一种完全自动的方法来求解非线性方程。在解析上，只有特殊形式的方程才能精确求解。例如，最高4阶的多项式，以及在某些特殊情况下更高阶的多项式，可以解析求解，一些包含三角函数和其他初等函数的方程也可能解析求解。在 SymPy 中，我们可以使用 `sympy.solve` 函数求解许多可解的单变量和非线性方程。例如，要解标准二次方程 $a + bx + cx^2 = 0$，定义方程的表达式，并将其传递给 `sympy.solve` 函数。

```
In [58]: x, a, b, c = sympy.symbols("x, a, b, c")
In [59]: sympy.solve(a + b*x + c*x**2, x)
Out[59]: [(-b + sqrt(-4*a*c + b**2))/(2*c), -(b + sqrt(-4*a*c + b**2))/(2*c)]
```

这个解就是该方程的著名求解公式。同样的方法可以用来解一些三角方程。

```
In [60]: sympy.solve(a * sympy.cos(x) - b * sympy.sin(x), x)
Out[60]: [-2*atan((b - sqrt(a**2 + b**2))/a), -2*atan((b + sqrt(a**2 + b**2))/a)]
```

然而，一般来说，非线性方程通常无法解析求解。例如，同时包含多项式表达式和初等函数的方程，如 $\sin(x) = x$，通常是超越方程，没有代数解。如果我们尝试使用 SymPy 求解这样的方程，我们会得到一个异常形式的错误。

```
In [61]: sympy.solve(sympy.sin(x)-x, x)
...
NotImplementedError: multiple generators [x, sin(x)]
No algorithms are implemented to solve equation -x + sin(x)
```

在这种情况下，我们必须求助于各种数值技术。第一步，绘制函数图形通常非常有用。这可以为方程解的数量及其近似位置提供重要线索。在应用数值技术寻找方程根的良好近似值时，这些信息通常是必要的。例如，考虑以下示例（In [62]），它绘制了四个非线性函数的例子，如图5-5所示。从这些图中，我们可以立即得出结论：从左到右绘制的函数分别有两个、三个、一个和大量（至少在绘制的区间内）的根。

140

## 第5章 ■ 方程求解

```python
In [62]: x = np.linspace(-2, 2, 1000)
...: # 四个非线性函数示例
...: f1 = x**2 - x - 1
...: f2 = x**3 - 3 * np.sin(x)
...: f3 = np.exp(x) - 2
...: f4 = 1 - x**2 + np.sin(50 / (1 + x**2))
...:
...: # 绘制每个函数
...: fig, axes = plt.subplots(1, 4, figsize=(12, 3), sharey=True)
...:
...: for n, f in enumerate([f1, f2, f3, f4]):
...:     axes[n].plot(x, f, lw=1.5)
...:     axes[n].axhline(0, ls=':', color='k')
...:     axes[n].set_ylim(-5, 5)
...:     axes[n].set_xticks([-2, -1, 0, 1, 2])
...:     axes[n].set_xlabel(r'$x$', fontsize=18)
...:
...: axes[0].set_ylabel(r'$f(x)$', fontsize=18)
...:
...: titles = [r'$f(x)=x^2-x-1$', r'$f(x)=x^3-3\sin(x)$',
...:           r'$f(x)=\exp(x)-2$',
...:           r'$f(x)=\sin\left(50/(1+x^2)\right)+1-x^2$']
...: for n, title in enumerate(titles):
...:     axes[n].set_title(title)
```

为了找到方程根的近似位置，我们可以应用众多数值求根技术中的一种。这些技术通常采用迭代方案，在连续点上计算函数值，直到算法将解缩小到所需的精度。两种说明了许多数值求根方法基本思想的标准方法是二分法和牛顿法。

二分法需要一个起始区间 $[a, b]$，使得 $f(a)$ 和 $f(b)$ 具有不同的符号。这保证了该区间内至少存在一个根。在每次迭代中，计算 $a$ 和 $b$ 中点 $m$ 处的函数值，如果函数在 $a$ 和 $m$ 处的符号不同，则选择新区间 $[a, b = m]$ 进行下一次迭代。否则，选择区间 $[a = m, b]$ 进行下一次迭代。这保证了在每次迭代中，函数在区间的两个端点处具有不同的符号。每次迭代，区间长度减半，并向方程的根收敛。以下代码示例演示了二分法的简单实现，并可视化了每一步，如图5-6所示。

```python
In [63]: # 定义函数、期望容差和起始区间 [a, b]
    ...: f = lambda x: np.exp(x) - 2
    ...: tol = 0.1
    ...: a, b = -2, 2
    ...: x = np.linspace(-2.1, 2.1, 1000)
    ...:
    ...: # 绘制函数 f 的图像
    ...: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
    ...:
    ...: ax.plot(x, f(x), lw=1.5)
    ...: ax.axhline(0, ls=':', color='k')
    ...: ax.set_xticks([-2, -1, 0, 1, 2])
    ...: ax.set_xlabel(r'$x$', fontsize=18)
    ...: ax.set_ylabel(r'$f(x)$', fontsize=18)
    ...:
    ...: # 使用二分法求根并在图中可视化该方法的步骤
    ...: fa, fb = f(a), f(b)
    ...:
    ...: ax.plot(a, fa, 'ko')
    ...: ax.plot(b, fb, 'ko')
    ...: ax.text(a, fa + 0.5, r"$a$", ha='center', fontsize=18)
    ...: ax.text(b, fb + 0.5, r"$b$", ha='center', fontsize=18)
    ...:
    ...: n = 1
    ...: while b - a > tol:
    ...:     m = a + (b - a)/2
    ...:     fm = f(m)
    ...:
    ...:     ax.plot(m, fm, 'ko')
    ...:     ax.text(m, fm - 0.5, r"$m_%d$" % n, ha='center')
    ...:     n += 1
    ...:
    ...:     if np.sign(fa) == np.sign(fm):
    ...:         a, fa = m, fm
    ...:     else:
    ...:         b, fb = m, fm
    ...:
    ...: ax.plot(m, fm, 'r*', markersize=10)
    ...: ax.annotate(
    ...:     "Root approximately at %.3f" % m,
    ...:     fontsize=14, family="serif", xy=(a, fm), xycoords='data',
    ...:     xytext=(-150, +50), textcoords='offset points',
    ...:     arrowprops=dict(arrowstyle="->", connectionstyle="arc3, rad=-.5"))
    ...:
    ...: ax.set_title("Bisection method")
```

**图5-6.** 二分法工作原理的图形可视化

另一种标准的求根方法是牛顿法，它比上一段讨论的二分法收敛得更快。二分法仅使用函数在每个点的符号，而牛顿法使用实际的函数值来获得非线性函数更精确的近似。它用一阶泰勒展开 $f(x + dx) = f(x) + dx f'(x)$ 来近似 $f(x)$ 函数，这是一个线性函数，其根很容易求得为 $x - f(x)/f'(x)$。当然，这不一定是 $f(x)$ 函数的根，但在许多情况下，它是接近 $f(x)$ 根的一个良好近似。通过迭代此方案 $x_{k+1} = x_k - f(x_k)/f'(x_k)$，我们可以逼近函数的根。这种方法的一个潜在问题是，如果在某个点 $x_k$ 处 $f'(x_k)$ 为零，则该方法会失败。在实际实现中，必须处理这种特殊情况。以下示例（In [64]）演示了如何使用此方法求解方程 $\exp(x) - 2 = 0$ 的根，使用 SymPy 计算 $f(x)$ 函数的导数，图5-7可视化了此求根过程的步骤。

```python
# 定义函数、期望容差和起始点 xk
tol = 0.01
xk = 2

s_x = sympy.symbols("x")
s_f = sympy.exp(s_x) - 2

f = lambda x: sympy.lambdify(s_x, s_f, 'numpy')(x)
fp = lambda x: sympy.lambdify(s_x, sympy.diff(s_f, s_x), 'numpy')(x)

x = np.linspace(-1, 2.1, 1000)

# 设置图形以可视化求根步骤
fig, ax = plt.subplots(1, 1, figsize=(12, 4))
ax.plot(x, f(x))
ax.axhline(0, ls=':', color='k')

# 迭代牛顿法直到收敛到所需容差
n = 0
while f(xk) > tol:
    xk_new = xk - f(xk) / fp(xk)
    ax.plot([xk, xk], [0, f(xk)], color='k', ls=':')
    ax.plot(xk, f(xk), 'ko')
    ax.text(xk, -.5, r'$x_%d$' % n, ha='center')
    ax.plot([xk, xk_new], [f(xk), 0], 'k-')

    xk = xk_new
    n += 1

ax.plot(xk, f(xk), 'r*', markersize=15)
ax.annotate(
    "Root approximately at %.3f" % xk,
    fontsize=14, family="serif", xy=(xk, f(xk)), xycoords='data',
    xytext=(-150, +50), textcoords='offset points',
    arrowprops=dict(arrowstyle="->", connectionstyle="arc3, rad=-.5"))

ax.set_title("Newton's method")
ax.set_xticks([-1, 0, 1, 2])
```

**图5-7.** 牛顿法求解方程 exp(x) − 2 = 0 的求根步骤可视化

牛顿法的一个潜在问题是它在每次迭代中都需要函数值和函数导数值。前面的例子使用 SymPy 符号化地计算导数。在全数值实现中，这是不可能的，需要导数的数值近似，这将需要进一步的函数计算。牛顿法的一种变体是割线法，它绕过了计算函数导数的要求，使用两次先前的函数计算来获得函数的线性近似，从而可以计算新的根估计值。割线法的迭代公式为 $x_{k+1} = x_k - f(x_k) \frac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}$。这只是牛顿法基本思想的众多变体和可能改进中的一个例子。最先进的数值求根函数实现通常使用二分法或牛顿法，或两者的组合，但也使用各种额外策略，例如函数的高阶插值，以实现更快的收敛。

SciPy 的 optimize 模块提供了多个用于数值求根的函数。**optimize.bisect** 和 **optimize.newton** 函数实现了二分法和牛顿法的变体。**optimize.bisect** 接受三个参数：第一个是表示要计算根的方程的数学函数的 Python 函数（例如，lambda 函数），第二个和第三个参数是执行二分法的区间的下限和上限值。

请注意，为了使二分法有效，函数在点 $a$ 和 $b$ 处的符号必须不同，正如前面所讨论的。使用 `optimize.bisect` 函数，我们可以计算前面示例中方程 $\exp(x) - 2 = 0$ 的根。

```
In [65]: optimize.bisect(lambda x: np.exp(x) - 2, -2, 2)
Out[65]: 0.6931471805592082
```

只要 $f(a)$ 和 $f(b)$ 符号不同，该方法就能保证在区间 $[a, b]$ 内找到一个根。相比之下，用于牛顿法的 `optimize.newton` 函数将函数作为第一个参数，将函数根的初始猜测值作为第二个参数。可选地，它还可以通过 `fprime` 关键字参数接受一个用于指定函数导数的参数。如果提供了 `fprime`，则使用牛顿法；否则，使用割线法。为了找到方程 $\exp(x) - 2 = 0$ 的根，我们可以分别在指定和不指定其导数的情况下使用以下代码。

```
In [66]: x_root_guess = 2
In [67]: f = lambda x: np.exp(x) - 2
In [68]: fprime = lambda x: np.exp(x)
In [69]: optimize.newton(f, x_root_guess)
Out[69]: 0.69314718056
In [70]: optimize.newton(f, x_root_guess, fprime=fprime)
Out[70]: 0.69314718056
```

请注意，如果函数有多个根，这种方法对我们选择计算哪个根的控制较少。例如，无法保证函数返回的根最接近初始猜测值；我们无法预先知道根是大于还是小于初始猜测值。

SciPy 的 `optimize` 模块提供了用于求根的其他函数。特别是，`optimize.brentq` 和 `optimize.brenth` 函数，它们是二分法的变体，也适用于函数符号发生变化的区间。`optimize.brentq` 函数通常被认为是 SciPy 中首选的通用求根函数。要找到前面考虑的同一个方程的根，可以使用 `optimize.brentq` 和 `optimize.brenth` 函数，如下所示。

```
In [71]: optimize.brentq(lambda x: np.exp(x) - 2, -2, 2)
Out[71]: 0.6931471805599453
In [72]: optimize.brenth(lambda x: np.exp(x) - 2, -2, 2)
Out[72]: 0.6931471805599381
```

请注意，这两个函数将表示方程的 Python 函数作为第一个参数，将符号变化区间的下限和上限值分别作为第二个和第三个参数。

### 非线性方程组

与线性方程组不同，我们通常无法将非线性方程组写成矩阵-向量乘法的形式。相反，我们将多元非线性方程组表示为一个向量值函数，例如 $f: \mathbb{R}^N \rightarrow \mathbb{R}^N$，该函数接受一个 N 维向量并将其映射到另一个 N 维向量。多元方程组的求解比单变量方程复杂得多，部分原因是其可能的行为要多得多。因此，没有方法能严格保证收敛到解，例如单变量非线性方程的二分法，而且现有方法的计算量远大于单变量情况，尤其是随着变量数量的增加。

# 第5章 方程求解

并非所有讨论过的单变量方程求解方法都能推广到多元情况。例如，二分法不能直接推广到多元方程组。另一方面，牛顿法可用于多元问题。在这种情况下，其迭代公式为 $x_{k+1} = x_k - J(x_k)^{-1}f(x_k)$，其中 $J(x_k)$ 是 $f(x)$ 函数的雅可比矩阵，其元素为 $[J(x_k)]_{ij} = \partial f(x_k)/\partial x_j$。无需对雅可比矩阵求逆，只需解线性方程组 $J(x_k)\delta x_k = -f(x_k)$ 并使用 $x_{k+1} = x_k + \delta x_k$ 更新 $x_k$ 即可。与单变量方程组的牛顿法割线变体类似，多元方法也有变体，它们通过从之前的函数评估中估计雅可比矩阵来避免计算它。布罗伊登法是这种用于多元方程组的割线更新法的一个流行例子。在 SciPy 的 optimize 模块中，`broyden1` 和 `broyden2` 使用雅可比矩阵的不同近似提供了布罗伊登法的两种实现，而 `optimize.fsolve` 函数实现了一种类牛顿法，可选择性地指定雅可比矩阵（如果可用）。所有这些函数都有类似的函数签名：第一个参数是表示待求解方程的 Python 函数，它应该接受一个 NumPy 数组作为第一个参数，并返回一个相同形状的数组。第二个参数是解的初始猜测值，作为 NumPy 数组。`optimize.fsolve` 函数还接受一个可选的关键字参数 `fprime`，可用于提供一个返回 $f(x)$ 函数雅可比矩阵的函数。此外，所有这些函数都接受许多可选的关键字参数来调整其行为（详见文档字符串）。

例如，考虑以下两个多元非线性方程组成的方程组

$$
\begin{cases}
y - x^3 - 2x^2 + 1 = 0 \\
y + x^2 - 1 = 0
\end{cases}
$$

它可以由向量值函数 $f([x_1, x_2]) = [x_2 - x_1^3 - 2x_1^2 + 1, x_2 + x_1^2 - 1]$ 表示。要使用 SciPy 求解这个方程组，我们需要为 $f([x_1, x_2])$ 定义一个 Python 函数，并调用，例如，`optimize.fsolve` 函数，传入该函数和解向量的初始猜测值。

```
In [73]: def f(x):
    ...:     return [x[1] - x[0]**3 - 2 * x[0]**2 + 1, x[1] + x[0]**2 - 1]
In [74]: optimize.fsolve(f, [1, 1])
Out[74]: array([ 0.73205081,  0.46410162])
```

`optimize.broyden1` 和 `optimize.broyden2` 可以类似地使用。要为 `optimize.fsolve` 指定雅可比矩阵，我们需要定义一个函数来计算给定输入向量的雅可比矩阵。这要求我们首先手动推导雅可比矩阵，或者例如使用 SymPy。

```
In [75]: x, y = sympy.symbols("x, y")
In [76]: f_mat = sympy.Matrix([y - x**3 - 2*x**2 + 1, y + x**2 - 1])
In [77]: f_mat.jacobian(sympy.Matrix([x, y]))
Out[77]: $\begin{pmatrix} -3x^2 - 4x & 1 \\ 2x & 1 \end{pmatrix}$
```

然后我们可以轻松地将其作为 Python 函数实现，并传递给 `optimize.fsolve` 函数。

```
In [78]: def f_jacobian(x):
    ...:     return [[-3*x[0]**2-4*x[0], 1], [2*x[0], 1]]
In [79]: optimize.fsolve(f, [1, 1], fprime=f_jacobian)
Out[79]: array([ 0.73205081,  0.46410162])
```

与单变量非线性方程组的牛顿法一样，解的初始猜测值很重要，不同的初始猜测值可能导致找到方程的不同解。不能保证找到任何解，尽管初始猜测值接近真实解通常与收敛到该特定解相关。在可能的情况下，绘制待求解方程的图形以直观地显示解的数量及其位置通常是一个好方法。例如，以下代码演示了如何通过使用不同的初始猜测值与 `optimize.fsolve` 函数，找到我们正在考虑的方程组的三个不同解。结果如图 5-8 所示。

```
In [80]: def f(x):
    ...:     return [x[1] - x[0]**3 - 2 * x[0]**2 + 1,
    ...:             x[1] + x[0]**2 - 1]
    ...:
    ...: x = np.linspace(-3, 2, 5000)
    ...: y1 = x**3 + 2 * x**2 -1
    ...: y2 = -x**2 + 1
    ...:
    ...: fig, ax = plt.subplots(figsize=(8, 4))
    ...:
    ...: ax.plot(x, y1, 'b', lw=1.5, label=r'$y = x^3 + 2x^2 - 1$')
    ...: ax.plot(x, y2, 'g', lw=1.5, label=r'$y = -x^2 + 1$')
    ...:
    ...: x_guesses = [[-2, 2], [1, -1], [-2, -5]]
    ...: for x_guess in x_guesses:
    ...:     sol = optimize.fsolve(f, x_guess)
    ...:     ax.plot(sol[0], sol[1], 'r*', markersize=15)
    ...:
    ...:     ax.plot(x_guess[0], x_guess[1], 'ko')
    ...:     ax.annotate("", xy=(sol[0], sol[1]), xytext=(x_guess[0], x_guess[1]),
    ...:                 arrowprops=dict(arrowstyle="->", linewidth=2.5))
    ...:
    ...: ax.legend(loc=0)
    ...: ax.set_xlabel(r'$x$', fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_162_0.png)

**图 5-8.** *两个非线性方程组的图形。解用红色星号表示，初始猜测值用黑点表示，并用箭头指向每个初始猜测值最终收敛到的解*

## 第5章 ■ 方程求解

通过系统地使用不同初始猜测值求解方程组，我们可以构建一个可视化图，展示不同的初始猜测值如何收敛到不同的解。以下代码示例展示了这一过程，结果如图5-9所示。该示例表明，即使对于这个相对简单的例子，收敛到不同解的初始猜测值区域也高度复杂，并且还存在一些缺失的点，对应于算法未能收敛到任何解的初始猜测值。非线性方程求解是一项复杂的任务，不同类型的可视化图在发现特定问题的特征时通常是一个有价值的工具。

```
In [81]: fig, ax = plt.subplots(figsize=(8, 4))
...:     ax.plot(x, y1, 'k', lw=1.5)
...:     ax.plot(x, y2, 'k', lw=1.5)
...:     sol1 = optimize.fsolve(f, [-2, 2])
...:     sol2 = optimize.fsolve(f, [1, -1])
...:     sol3 = optimize.fsolve(f, [-2, -5])
...:     sols = [sol1, sol2, sol3]
...:     colors = ['r', 'b', 'g']
...:     for idx, s in enumerate(sols):
...:         ax.plot(s[0], s[1], colors[idx]+'*', markersize=15)
...:     for m in np.linspace(-4, 3, 80):
...:         for n in np.linspace(-15, 15, 40):
...:             x_guess = [m, n]
...:             sol = optimize.fsolve(f, x_guess)
...:             idx = (abs(sols - sol)**2).sum(axis=1).argmin()
...:             ax.plot(x_guess[0], x_guess[1], colors[idx]+'.')
...:     ax.set_xlabel(r'$x$', fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_163_0.png)

## 总结

本章探讨了使用SymPy和SciPy库求解代数方程的方法。方程求解是计算科学中最基本的数学工具之一，它是许多算法和方法的重要组成部分，并在许多问题解决场景中有直接应用。在某些情况下，存在解析代数解，特别是对于多项式或包含某些初等函数组合的方程。这类方程通常可以使用SymPy进行符号处理。对于没有代数解的方程和更大的方程组，数值方法通常是唯一可行的方法。线性方程组总是可以系统地求解。因此，线性方程组有许多重要的应用，无论是对于原始线性系统，还是作为原始非线性系统的近似。非线性方程求解需要一套不同的方法，与线性方程组相比，它通常更复杂且计算要求更高。求解线性方程组是许多现有非线性方程求解方法中所采用的迭代方法的重要一步。对于数值方程求解，我们可以使用SciPy中的线性代数和优化模块，它们为线性和非线性系统的数值求根和方程求解提供了高效且经过充分测试的方法。

## 延伸阅读

方程求解是一种基本的数值技术，其方法在大多数入门数值分析教材中都有涵盖。一本涵盖这些主题的好书是M. Heath的*Scientific Computing*（McGraw-Hill, 2001），而W. H. Press的*Numerical Recipes: The Art of Scientific Computing*（Cambridge University Press, 2007）则提供了包含实现细节的实用入门。

## 第6章 ■ 优化

本章建立在第5章方程求解的基础上，探讨了求解优化问题的相关主题。优化是从一组可行候选中寻找并选择最优元素的过程。在数学优化中，这个问题通常被表述为确定函数在给定定义域上的极值。极值或最优值可以指函数的最小值或最大值，具体取决于应用和特定问题。本章涵盖了一个或多个变量的实值函数的优化，这些函数可以选择性地受到限制其定义域的约束。

数学优化的应用多种多样，因此解决优化问题所必须采用的方法和算法也各不相同。由于优化是一个普遍重要的数学工具，它已被开发并适用于科学和工程的许多领域，并且用于描述优化问题的术语在不同领域之间有所不同。例如，优化的数学函数可以称为代价函数、损失函数、能量函数或目标函数，仅举几例。这里，我们使用通用术语**目标函数**。

优化与方程求解密切相关，因为在函数的最优值处，其导数（在多元情况下为梯度）为零。然而，反之则不一定成立。但解决优化问题的一种方法是求解导数或梯度的零点，并检验所得候选点是否为最优。尽管这种方法并非总是可行，并且通常需要其他数值技术，但其中许多技术与第5章介绍的数值求根方法密切相关。

本章讨论了使用SciPy的`optimize`优化模块解决非线性优化问题，并简要探讨了使用`cvxopt`（凸优化库）解决具有线性约束的线性优化问题。该库还为二次规划问题提供了强大的求解器。

> **cvxopt** 这个凸优化库为线性和二次优化问题提供求解器。在撰写本文时，最新版本是1.3.2。更多信息，请访问项目网站 [http://cvxopt.org](http://cvxopt.org)。本章使用该库进行约束线性优化。

## 导入模块

让我们再次使用SciPy库的`optimize`模块，假设该模块按以下方式导入。

```
In [1]: from scipy import optimize
```

本章后半部分将介绍使用cvxopt库进行线性规划，假设该库已完全导入且未使用任何别名。

```
In [2]: import cvxopt
```

对于基本数值计算、符号计算和绘图，我们将使用NumPy、SymPy和Matplotlib库，这些库按照前面章节介绍的约定进行导入和初始化。

```
In [3]: import matplotlib.pyplot as plt
In [4]: import numpy as np
In [5]: import sympy
In [6]: sympy.init_printing()
```

## 优化问题的分类

让我们将注意力限制在一个或多个因变量的实值函数的数学优化上。虽然许多数学优化问题可以这样表述，但一个显著的例外是离散变量（例如整数）上的函数优化，这超出了本书的范围。

这里考虑的一般优化问题可以表述为一个最小化问题，$\min_x f(x)$，受制于$m$个等式约束$g(x) = 0$和$p$个不等式约束$h(x) \leq 0$。这里$f(x)$是$x$的实值函数，$x$可以是标量或向量$x = (x_0, x_1, ..., x_n)^T$，而$g(x)$和$h(x)$可以是向量值函数：$f: \mathbb{R}^n \rightarrow \mathbb{R}$，$g: \mathbb{R}^n \rightarrow \mathbb{R}^m$和$h: \mathbb{R}^n \rightarrow \mathbb{R}^p$。注意，最大化$f(x)$等价于最小化$-f(x)$，因此不失一般性，只需考虑最小化问题即可。

根据目标函数$f(x)$以及等式和不等式约束$g(x)$和$h(x)$的性质，这种表述涵盖了各种各样的问题。这种形式的一般数学优化问题很难求解，并且没有高效的方法来解决完全通用的优化问题。然而，对于许多重要的特殊情况，存在高效的方法。因此，在优化中，了解尽可能多的目标函数和约束信息以解决问题非常重要。

优化问题根据$f(x)$、$g(x)$和$h(x)$函数的性质进行分类。首先，如果$x$是标量，$x \in \mathbb{R}$，则问题是*单变量*或*一维*的；如果$x$是向量，$x \in \mathbb{R}^n$，则是*多变量*或*多维*的。对于维度$n$较大的高维目标函数，优化问题更难求解且计算要求更高。如果目标函数和约束都是线性的，则该问题是线性优化问题或*线性规划*问题。¹ 如果目标函数或约束是非线性的，则它是非线性优化问题或*非线性规划*问题。关于约束，优化的重要子类包括无约束问题以及具有线性和非线性约束的问题。最后，处理等式和不等式约束需要不同的方法。

与通常情况一样，非线性问题比线性问题难解得多，因为它们具有更广泛的行为可能性。一个一般的非线性问题可能同时具有局部最小值和全局最小值，这使得找到全局最小值非常困难。迭代求解器可能经常收敛到局部最小值而不是全局最小值，或者如果同时存在局部和全局最小值，甚至可能完全不收敛。然而，一个重要的非线性问题子类是*凸问题*，它可以被高效地求解。凸性与严格局部最小值的不存在以及唯一全局最小值的存在直接相关。

¹ 由于历史原因，优化问题通常被称为*规划*问题，这与现代意义上的计算机编程没有直接关系。

根据定义，如果函数在区间 $[a, b]$ 上的值位于连接端点 $(a, f(a))$ 和 $(b, f(b))$ 的直线下方，则该函数在该区间上是凸的。这个条件可以很容易地推广到多变量情况，并蕴含了几个重要性质，例如在区间上存在唯一最小值。由于具有如此强大的性质，凸问题尽管是非线性的，也可以被高效求解。局部最小值和全局最小值、凸函数和非凸函数的概念如图 6-1 所示。

![](img/c21a613daf57e966c53c70908dccca0c_167_0.png)

**图 6-1.** *凸函数（左）和非凸函数（右）的示意图，其中非凸函数具有一个全局最小值和两个局部最小值*

目标函数 $f(x)$ 以及约束条件 $g(x)$ 和 $h(x)$ 是否连续且光滑，这些性质对可用于求解优化问题的方法和技术有着重大影响。这些函数或其导数或梯度的不连续性，会给许多现有的优化方法带来困难。以下内容假设这些函数是连续且光滑的。相关地，如果函数本身不是精确已知的，而是由于测量或其他原因包含噪声，那么下文讨论的许多方法可能并不适用。

连续光滑函数的优化与非线性方程求解密切相关，因为 $f(x)$ 函数的极值对应于其导数或梯度为零的点。因此，寻找 $f(x)$ 最优值的候选点等价于求解（通常是）非线性的方程组 $\nabla f(x) = 0$。然而，$\nabla f(x) = 0$ 的解，称为驻点，并不一定对应于 $f(x)$ 的最小值；它也可能是最大值或鞍点；参见图 6-2。因此，通过求解 $\nabla f(x) = 0$ 获得的候选点应进行最优性检验。对于无约束目标函数，可以使用高阶导数，或者对于多变量情况使用海森矩阵

$$\{H_f(x)\}_{ij} = \frac{\partial^2 f(x)}{\partial x_i \partial x_j},$$

来确定一个驻点是否为局部最小值。如果在驻点 $x^*$ 处求值时，二阶导数为正，或者海森矩阵为正定，则 $x^*$ 是一个局部最小值。负的二阶导数或负定的海森矩阵对应于局部最大值，而零二阶导数或不定的海森矩阵对应于鞍点。

## 单变量优化

仅依赖于单个变量的函数优化相对容易。除了寻求函数导数根的解析方法外，我们还可以采用类似于单变量函数求根的技术，即区间法和牛顿法。与单变量求根的二分法类似，可以使用区间法，并仅通过函数求值来迭代地细化一个区间。细化包含最小值的区间 $[a, b]$ 可以通过在两个内部点 $x_1$ 和 $x_2$（$x_1 < x_2$）处求函数值来实现，如果 $f(x_1) > f(x_2)$，则选择 $[x_1, b]$ 作为新区间，否则选择 $[a, x_2]$。这个思想被用于*黄金分割搜索*方法，该方法还使用了一个技巧，即选择 $x_1$ 和 $x_2$，使得它们在 $[a, b]$ 区间内的相对位置满足黄金比例。这样做的好处是允许重用前一次迭代中的一个函数求值，因此每次迭代只需要一个新的函数求值，并以一个常数因子缩小区间。这种方法保证对于在给定区间上具有唯一最小值的函数收敛到最优点，但对于更复杂的函数则不保证收敛。因此，仔细选择初始区间非常重要，理想情况下应相对接近一个最优点。在 SciPy 的 `optimize` 模块中，`golden` 函数实现了黄金搜索方法。

与求根的二分法类似，黄金搜索方法是一种（相对）可靠但收敛缓慢的方法。如果使用函数求值的值，而不仅仅是比较它们的大小（类似于二分法中仅使用函数的符号），则可以构造出具有更好收敛性的方法。例如，可以使用函数值来拟合一个多项式，比如二次多项式，然后通过插值找到最小值的新近似值，从而得到一个新的函数求值候选点，之后可以迭代这个过程。这种方法可以收敛得更快，但比区间法风险更大，可能根本不收敛，或者收敛到给定区间外的局部最小值。

用于求根的牛顿法是二次近似方法的一个例子，该方法可以通过应用于导数而不是函数本身来寻找函数最小值。这产生了迭代公式 $x_{k+1} = x_k - f'(x_k)/f''(x_k)$，如果从接近最优点的位置开始，它可以快速收敛，但如果从离最优值太远的位置开始，可能根本不收敛。这个公式还要求在每次迭代中求值导数和二阶导数。如果这些导数的解析表达式可用，这可能是一个合适的方法。如果只有函数求值可用，则可以使用类似于求根的割线法的类比来近似导数。

在单变量优化程序的实际实现中，通常结合使用前两种方法，以兼顾稳定性和快速收敛。在 SciPy 的 optimize 模块中，`brent` 函数就是这样一种混合方法，它通常是使用 SciPy 优化单变量函数的首选方法。这种黄金分割搜索方法的变体使用逆抛物线插值以获得更快的收敛。

直接调用 `optimize.golden` 和 `optimize.brent` 函数并不方便，可以使用统一的接口函数 `optimize.minimize_scalar`，它根据 `method` 关键字参数的值分派到 `optimize.golden` 和 `optimize.brent` 函数，当前允许的选项是 'Golden'、'Brent' 或 'Bounded'。最后一个选项分派到 `optimize.fminbound`，它在有界区间上执行优化，对应于具有限制目标函数 $f(x)$ 定义域的不等式约束的优化问题。请注意，`optimize.golden` 和 `optimize.brent` 函数可能会收敛到初始区间外的局部最小值，但在这种情况下，`optimize.fminbound` 会返回允许范围端点处的值。

作为说明这些技术的一个例子，考虑以下经典的优化问题：最小化单位体积圆柱体的表面积。这里，合适的变量是圆柱体的半径 $r$ 和高度 $h$，目标函数是 $f([r, h]) = 2\pi r^2 + 2\pi rh$，受等式约束 $g([r, h]) = \pi r^2 h - 1 = 0$。这个问题在这里被表述为一个带有等式约束的二维优化问题。然而，我们可以通过代数方法求解约束方程得到一个因变量，例如 $h = 1/\pi r^2$，并将其代入目标函数，得到一个无约束的一维优化问题：$f(r) = 2\pi r^2 + 2/r$。首先，我们可以使用 SymPy 符号化地求解这个问题，方法是将 $f(r)$ 的导数设为零。

```
In [7]: r, h = sympy.symbols("r, h")
In [8]: Area = 2 * sympy.pi * r**2 + 2 * sympy.pi * r * h
In [9]: Volume = sympy.pi * r**2 * h
In [10]: h_r = sympy.solve(Volume - 1)[0]
In [11]: Area_r = Area.subs(h_r)
In [12]: rsol = sympy.solve(Area_r.diff(r))[0]
In [13]: rsol
Out[13]: $\frac{2^{2/3}}{2\sqrt[3]{\pi}}$
In [14]: _.evalf()
Out[14]: 0.541926070139289
```

现在验证二阶导数为正，并且 `rsol` 对应于最小值。

```
In [15]: Area_r.diff(r, 2).subs(r, rsol)
Out[15]: $12\pi$
In [16]: Area_r.subs(r, rsol)
Out[16]: $3\sqrt[3]{2\pi}$
In [17]: _.evalf()
Out[17]: 5.53581044593209
```

这种方法对于简单问题通常是可行的，但对于更实际的问题，我们通常需要借助数值技术。要使用 SciPy 的数值优化函数求解此问题，我们首先定义一个 Python 函数 `f` 来实现目标函数。然后，我们将此函数传递给例如 `optimize.brent` 来求解优化问题。可选地，我们可以使用 `brack` 关键字参数为算法指定一个起始区间。

## 第6章 ■ 优化

```python
In [18]: def f(r):
   ...:     return 2 * np.pi * r**2 + 2 / r
In [19]: r_min = optimize.brent(f, brack=(0.1, 4))
In [20]: r_min
Out[20]: 0.541926077256
In [21]: f(r_min)
Out[21]: 5.53581044593
```

与其直接调用 `optimize.brent`，我们也可以使用标量最小化问题的通用接口 `optimize.minimize_scalar`。注意，在这种情况下，我们必须使用 `bracket` 关键字参数来指定一个起始区间。

```python
In [22]: optimize.minimize_scalar(f, bracket=(0.1, 4))
Out[22]:  nit: 13
         fun: 5.5358104459320856
           x: 0.54192606489766715
         nfev: 14
```

所有这些方法都表明，使圆柱体表面积最小的半径约为 0.54（符号计算的精确结果是 $2^{2/3} / 2\sqrt{\pi}$），最小表面积约为 5.54（精确结果是 $3\sqrt{2\pi}$）。本例中我们最小化的目标函数绘制在图 6-3 中，其中最小值用红色星号标记。在尝试数值优化之前，可视化目标函数是一个好主意，因为它有助于确定合适的初始区间或数值优化程序的起始点。

![](img/c21a613daf57e966c53c70908dccca0c_170_0.png)

**图 6-3.** *单位体积圆柱体的表面积作为半径 r 的函数。星号表示最小值的位置*

## 无约束多变量优化

多变量优化比上一节讨论的单变量优化要复杂得多。特别是，在多变量情况下，通过求解梯度的根的非线性方程的解析方法很少可行，黄金分割搜索法中使用的区间套方案也不直接适用。相反，我们必须采用从坐标空间中的某个点开始，并使用不同策略向最小值点的更好近似移动的技术。这类方法最基本的方法是考虑目标函数 $f(x)$ 在给定点 $x$ 处的梯度 $\nabla f(x)$。通常，梯度的负方向 $-\nabla f(x)$ 总是指向 $f(x)$ 函数下降最快的方向。因此，作为一种最小化策略，沿着这个方向移动一段距离 $\alpha_k$，然后在新点迭代这个方案是合理的。这种方法被称为*最速下降法*，它给出的迭代公式为 $x_{k+1} = x_k - \alpha_k \nabla f(x_k)$，其中 $\alpha_k$ 是一个自由参数，称为*线搜索参数*，它描述了在每次迭代中沿给定方向移动多远。例如，可以通过求解一维优化问题 $\min_{\alpha_k} f(x_k - \alpha_k \nabla f(x_k))$ 来选择合适的 $\alpha_k$。这种方法保证能够进展并最终收敛到函数的最小值。但收敛可能相当慢，因为这种方法倾向于沿梯度方向超调，导致以锯齿形路径接近最小值。尽管如此，最速下降法是许多多变量优化算法的概念基础，通过适当的修改，可以加快收敛速度。

用于多变量优化的牛顿法是最速下降法的一种改进，可以改善收敛性。与单变量情况一样，牛顿法可以看作是函数的局部二次近似，当最小化时，给出一个迭代方案。在多变量情况下，迭代公式为 $x_{k+1} = x_k - H_f^{-1}(x_k) \nabla f(x_k)$，与最速下降法相比，梯度被替换为梯度左乘函数的海森矩阵的逆。$^2$ 通常，这会改变步长的方向和长度，因此这种方法严格来说不是最速下降法，如果起始点离最小值太远，可能不会收敛。然而，当接近最小值时，它收敛很快。通常，收敛速度和稳定性之间存在权衡。如上所述，牛顿法需要函数的梯度和海森矩阵。

在 SciPy 中，牛顿法在 `optimize.fmin_ncg` 函数中实现。该函数接受以下参数：目标函数的 Python 函数、起始点、计算梯度的 Python 函数，以及（可选的）计算海森矩阵的 Python 函数。为了了解如何使用这种方法解决优化问题，考虑以下问题：$\min f(x)$，其中目标函数是 $f(x) = (x_1 - 1)^4 + 5(x_2 - 1)^2 - 2x_1x_2$。要应用牛顿法，我们需要计算梯度和海森矩阵。对于这种情况，可以很容易地手动计算。然而，为了通用性，以下使用 SymPy 计算梯度和海森矩阵的符号表达式。为此，让我们首先定义符号和目标函数的符号表达式，然后对每个变量使用 `sympy.diff` 函数，以符号形式获得梯度和海森矩阵。

```python
In [23]: x1, x2 = sympy.symbols("x_1, x_2")
In [24]: f_sym = (x1-1)**4 + 5 * (x2-1)**2 - 2*x1*x2
In [25]: fprime_sym = [f_sym.diff(x_) for x_ in (x1, x2)]
In [26]: # 梯度
    ...: sympy.Matrix(fprime_sym)
Out[26]: 
$\begin{bmatrix} -2x_2 + 4(x_1 - 1)^3 \\ -2x_1 + 10x_2 - 10 \end{bmatrix}$
In [27]: fhess_sym = [[f_sym.diff(x1_, x2_) for x1_ in (x1, x2)]
    ...:             for x2_ in (x1, x2)]
In [28]: # 海森矩阵
    ...: sympy.Matrix(fhess_sym)
Out[28]: 
$\begin{bmatrix} 12(x_1 - 1)^2 & -2 \\ -2 & 10 \end{bmatrix}$
```

$^2$实际上，不需要计算海森矩阵的逆，而是可以求解线性方程组 $H_f(x_k)y_k = -\nabla f(x_k)$，并使用迭代公式 $x_{k+1} = x_k + y_k$。

现在有了梯度和海森矩阵的符号表达式，我们可以使用 `sympy.lambdify` 为这些表达式创建向量化函数。

```python
In [29]: f_lmbda = sympy.lambdify((x1, x2), f_sym, 'numpy')
In [30]: fprime_lmbda = sympy.lambdify((x1, x2), fprime_sym, 'numpy')
In [31]: fhess_lmbda = sympy.lambdify((x1, x2), fhess_sym, 'numpy')
```

然而，`sympy.lambdify` 生成的函数为相应表达式中的每个变量接受一个参数，而 SciPy 优化函数期望一个向量化函数，其中所有坐标都打包到一个数组中。为了获得与 SciPy 优化程序兼容的函数，我们用一个重新排列参数的 Python 函数包装 `sympy.lambdify` 生成的每个函数。

```python
In [32]: def func_XY_to_X_Y(f):
    ...:     """
    ...:     f(X) -> f(X[0], X[1]) 的包装器
    ...:     """
    ...:     return lambda X: np.array(f(X[0], X[1]))
In [33]: f = func_XY_to_X_Y(f_lmbda)
In [34]: fprime = func_XY_to_X_Y(fprime_lmbda)
In [35]: fhess = func_XY_to_X_Y(fhess_lmbda)
```

现在 `f`、`fprime` 和 `fhess` 函数是 `optimize.fmin_ncg` 期望的形式的向量化 Python 函数，我们可以通过调用此函数继续对当前问题进行数值优化。除了从 SymPy 表达式准备的函数外，我们还必须为牛顿法提供一个起始点。让我们使用 (0, 0) 作为起始点。

```python
In [36]: x_opt = optimize.fmin_ncg(f, (0, 0), fprime=fprime, fhess=fhess)
        Optimization terminated successfully.
                Current function value: -3.867223
                Iterations: 8
                Function evaluations: 10
                Gradient evaluations: 17
                Hessian evaluations: 8
In [37]: x_opt
Out[37]: array([ 1.88292613,  1.37658523])
```

该程序在 $(x_1, x_2) = (1.88292613, 1.37658523)$ 处找到了一个最小值点，并且关于解的诊断信息也打印到了标准输出，包括迭代次数以及到达解所需的函数、梯度和海森矩阵评估次数。通常，可视化目标函数 $g(\beta) = \sum_{i=0}^m r_i(\beta)^2 = \|r(\beta)\|^2$ 和解是具有说明性的（见图 6-4）。

```python
In [38]: fig, ax = plt.subplots(figsize=(6, 4))
    ...: x_ = y_ = np.linspace(-1, 4, 100)
    ...: X, Y = np.meshgrid(x_, y_)
    ...: c = ax.contour(X, Y, f_lmbda(X, Y), 50)
    ...: ax.plot(x_opt[0], x_opt[1], 'r*', markersize=15)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...: plt.colorbar(c, ax=ax)
```

# 第6章 优化

![](img/c21a613daf57e966c53c70908dccca0c_173_0.png)

图6-4. 目标函数 f(x) = (x_1 - 1)^4 + 5(x_2 - 1)^2 - 2x_1x_2 的等高线图。红星标记了最小值点。

在实践中，可能并不总是能够提供用于计算目标函数梯度和海森矩阵的函数，而且通常，使用一个只需要函数评估的求解器会更方便。对于这类情况，存在多种数值方法来估计梯度、海森矩阵或两者。近似海森矩阵的方法被称为拟牛顿法，还有一些替代的迭代方法则完全避免使用海森矩阵。两种流行的方法是Broyden-Fletcher-Goldfarb-Shanno (BFGS) 方法和共轭梯度法，它们在SciPy中分别实现为 `optimize.fmin_bfgs` 和 `optimize.fmin_cg` 函数。BFGS方法是一种拟牛顿法，如果需要，它可以逐步建立海森矩阵和梯度的数值估计。共轭梯度法是最速下降法的一种变体，不使用海森矩阵。它可以与仅从函数评估获得的梯度数值估计一起使用。使用这些方法，求解一个问题所需的函数评估次数比牛顿法多得多，而牛顿法本身也需要评估梯度和海森矩阵。`optimize.fmin_bfgs` 和 `optimize.fmin_cg` 都可以选择性地接受一个用于评估梯度的函数，但如果未提供，则梯度将从函数评估中估计。

前面用牛顿法解决的问题，也可以使用 `optimize.fmin_bfgs` 和 `optimize.fmin_cg` 来解决，而无需提供海森矩阵的函数。

```
In [39]: x_opt = optimize.fmin_bfgs(f, (0, 0), fprime=fprime)
Optimization terminated successfully.
         Current function value: -3.867223
         Iterations: 10
         Function evaluations: 14
         Gradient evaluations: 14
In [40]: x_opt
Out[40]: array([ 1.88292605,  1.37658523])
In [41]: x_opt = optimize.fmin_cg(f, (0, 0), fprime=fprime)
Optimization terminated successfully.
         Current function value: -3.867223
         Iterations: 7
         Function evaluations: 17
         Gradient evaluations: 17
In [42]: x_opt
Out[42]: array([ 1.88292613,  1.37658522])
```

请注意，函数和梯度评估的次数比牛顿法多，如前面示例中优化求解器的诊断输出所示。如前所述，这两种方法也可以在不提供梯度函数的情况下使用，如下一个使用 `optimize.fmin_bfgs` 求解器的示例所示。

```
In [43]: x_opt = optimize.fmin_bfgs(f, (0, 0))
Optimization terminated successfully.
         Current function value: -3.867223
         Iterations: 10
         Function evaluations: 56
         Gradient evaluations: 14
In [44]: x_opt
Out[44]: array([ 1.88292604,  1.37658522])
```

在这种情况下，函数评估的次数甚至更多，但无需实现梯度和海森矩阵的函数是很方便的。

通常，BFGS方法通常是一个很好的首选方法，特别是在梯度和海森矩阵都未知的情况下。如果只知道梯度，那么BFGS方法仍然是通常推荐的方法，尽管共轭梯度法通常是BFGS方法的一个有竞争力的替代方案。如果梯度和海森矩阵都已知，牛顿法通常是收敛最快的方法。然而，应该注意的是，尽管BFGS和共轭梯度法在理论上比牛顿法收敛慢，但它们有时可以提供更好的稳定性，因此可能更可取。与拟牛顿法和共轭梯度法相比，牛顿法的每次迭代在计算上也可能要求更高，特别是对于大型问题，尽管需要更多迭代，但这些方法可能更快。

到目前为止讨论的多变量优化方法收敛到局部最小值。具有许多局部最小值的问题很容易导致求解器陷入局部最小值，即使存在全局最小值。虽然这个问题没有完整且通用的解决方案，但一个部分缓解此问题的实用方法是使用坐标网格上的暴力搜索来为迭代求解器找到一个合适的起点。这至少提供了一种在给定坐标范围内寻找全局最小值的系统方法。在SciPy中，`optimize.brute` 函数可以执行系统搜索。为了说明这种方法，考虑最小化函数 $4 \sin x\pi + 6 \sin y\pi + (x - 1)^2 + (y - 1)^2$ 的问题，该函数具有大量的局部最小值。这可能使得为迭代求解器选择合适的初始点变得棘手。要使用SciPy解决这个优化问题，首先为目标函数定义一个Python函数。

```
In [45]: def f(X):
    ...:     x, y = X
    ...:     return (4 * np.sin(np.pi * x) +
    ...:             6 * np.sin(np.pi * y)) + (x - 1)**2 + (y - 1)**2
```

为了在坐标网格上系统地搜索最小值，我们调用 `optimize.brute`，将目标函数 `f` 作为第一个参数，一个 `slice` 对象的元组作为第二个参数，每个坐标一个。`slice` 对象指定了要搜索最小值的坐标网格。我们还设置关键字参数 `finish=None`，这可以防止 `optimize.brute` 自动优化最佳候选点。

```
In [46]: x_start = optimize.brute(
    ...:     f, (slice(-3, 5, 0.5), slice(-3, 5, 0.5)), finish=None)
In [47]: x_start
Out[47]: array([ 1.5,  1.5])
In [48]: f(x_start)
Out[48]: -9.5
```

在给定的 `slice` 对象元组指定的坐标网格上，最优点是 $(x_1, x_2) = (1.5, 1.5)$，对应的目标函数最小值为 $-9.5$。现在这是一个很好的起点，可以用于更复杂的迭代求解器，例如 `optimize.fmin_bfgs`。

```
In [49]: x_opt = optimize.fmin_bfgs(f, x_start)
Optimization terminated successfully.
         Current function value: -9.520229
         Iterations: 4
         Function evaluations: 28
         Gradient evaluations: 7
In [50]: x_opt
Out[50]: array([ 1.47586906,  1.48365788])
In [51]: f(x_opt)
Out[51]: -9.52022927306
```

这里，BFGS方法给出了最终的最小点 $(x_1, x_2) = (1.47586906, 1.48365788)$，目标函数的最小值为 $-9.52022927306$。对于这类问题，猜测初始起点很容易导致迭代求解器收敛到局部最小值，而 `optimize.brute` 提供的系统方法通常很有用。

一如既往，尽可能可视化目标函数和解决方案是很重要的。以下代码清单绘制了当前目标函数的等高线图，并用红星标记了获得的解决方案（见图6-5）。与前面的示例一样，我们需要一个包装函数来重新排列目标函数的参数，因为坐标向量传递给函数的方式有不同的约定（分别是单独的数组和打包成一个数组）。

```
In [52]: def func_X_Y_to_XY(f, X, Y):
    ...:     """
    ...:     Wrapper for f(X, Y) -> f([X, Y])
    ...:     """
    ...:     s = np.shape(X)
    ...:     return f(np.vstack([X.ravel(), Y.ravel()])).reshape(*s)
In [53]: fig, ax = plt.subplots(figsize=(6, 4))
    ...: x_ = y_ = np.linspace(-3, 5, 100)
    ...: X, Y = np.meshgrid(x_, y_)
    ...: c = ax.contour(X, Y, func_X_Y_to_XY(f, X, Y), 25)
    ...: ax.plot(x_opt[0], x_opt[1], 'r*', markersize=15)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...: plt.colorbar(c, ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_176_0.png)

本节明确调用了特定求解器的函数，例如 `optimize.fmin_bfgs`。然而，与标量优化一样，SciPy也通过 `optimize.minimize` 函数为所有多变量优化求解器提供了一个统一的接口，该函数根据 `method` 关键字参数的值分派到特定于求解器的函数（记住，提供统一接口的单变量最小化函数是 `optimize.scalar_minimize`）。为了清晰起见，这里我倾向于显式调用特定求解器的函数，但通常，使用 `optimize.minimize` 是一个好主意，因为这样更容易在不同的求解器之间切换。例如，前面的示例以以下方式使用了 `optimize.fmin_bfgs`。

```
In [54]: x_opt = optimize.fmin_bfgs(f, x_start)
```

我们同样可以使用以下方式。

```
In [55]: result = optimize.minimize(f, x_start, method='BFGS')
In [56]: x_opt = result.x
```

`optimize.minimize` 函数返回一个 `optimize.OptimizeResult` 实例，该实例表示优化的结果。解决方案可通过该类的 `x` 属性获得。

## 非线性最小二乘问题

在第5章中，我们遇到了线性最小二乘问题，并探讨了如何使用线性代数来解决它们。通常，最小二乘问题可以看作是一个优化问题，其目标函数为 $g(\beta) = \sum_{i=0}^{m} r_i(\beta)^2 = \|r(\beta)\|^2$，其中 $r(\beta)$ 是一个包含残差 $r_i(\beta) = y_i - f(x_i, \beta)$ 的向量，对应于一组 $m$ 个观测值 $(x_i, y_i)$。这里，$\beta$ 是一个包含未知参数的向量，它指定了 $f(x, \beta)$ 函数。如果这个问题在参数 $\beta$ 上是非线性的，它就被称为非线性最小二乘问题，并且由于它是非线性的，因此无法使用第5章讨论的线性代数技术来解决。相反，我们可以使用上一节描述的多变量优化技术，例如牛顿法或

## 第6章 ■ 优化

拟牛顿法。然而，这个非线性最小二乘优化问题具有特定的结构，已经开发了几种方法来解决这个特定的优化问题。一个例子是Levenberg-Marquardt方法，它基于在每次迭代中对问题进行连续线性化。

在SciPy中，`optimize.leastsq`函数提供了一个使用Levenberg-Marquardt方法的非线性最小二乘求解器。为了说明如何使用这个函数，考虑一个形式为 $f(x, \beta) = \beta_0 + \beta_1 \exp(-\beta_2 x^2)$ 的非线性模型和一组观测值 $(x_i, y_i)$。以下示例模拟了在实际值上添加随机噪声的观测值，并求解最小化问题以获得参数 $\beta$ 的最佳最小二乘估计。首先，我们定义一个包含参数向量 $\beta$ 实际值的元组和一个用于模型函数的Python函数。该函数应返回给定 $x$ 值对应的 $y$ 值，其第一个参数是变量 $x$，后续参数是未知的函数参数。

```
In [57]: beta = (0.25, 0.75, 0.5)
In [58]: def f(x, b0, b1, b2):
    ...:     return b0 + b1 * np.exp(-b2 * x**2)
```

一旦定义了模型函数，就生成模拟观测值的随机数据点。

```
In [59]: xdata = np.linspace(0, 5, 50)
In [60]: y = f(xdata, *beta)
In [61]: ydata = y + 0.05 * np.random.randn(len(xdata))
```

准备好模型函数和观测数据后，我们可以开始求解非线性最小二乘问题。第一步是定义一个残差函数，该函数基于数据和指定为待定模型参数 $\beta$ 的模型函数。

```
In [62]: def g(beta):
    ...:     return ydata - f(xdata, *beta)
```

接下来，定义参数向量的初始猜测值，并让 `optimize.leastsq` 函数求解参数向量的最佳最小二乘拟合。

```
In [63]: beta_start = (1, 1, 1)
In [64]: beta_opt, beta_cov = optimize.leastsq(g, beta_start)
In [65]: beta_opt
Out[65]: array([ 0.25733353,  0.76867338,  0.54478761])
```

最佳拟合值接近之前定义的实际参数值 (0.25, 0.75, 0.5)。通过绘制观测数据以及实际和拟合函数参数的模型函数，我们可以直观地确认拟合模型很好地描述了数据（见图6-6）。

```
In [66]: fig, ax = plt.subplots()
    ...: ax.scatter(xdata, ydata, label='samples')
    ...: ax.plot(xdata, y, 'r', lw=2, label='true model')
    ...: ax.plot(xdata, f(xdata, *beta_opt), 'b', lw=2, label='fitted model')
    ...: ax.set_xlim(0, 5)
    ...: ax.set_xlabel(r"$x$", fontsize=18)
    ...: ax.set_ylabel(r"$f(x, \beta)$", fontsize=18)
    ...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_178_0.png)

**图6-6.** 对函数 $f(x, \beta) = \beta_0 + \beta_1 \exp(-\beta_2 x^2)$ 进行非线性最小二乘拟合，其中 $\beta = (0.25, 0.75, 0.5)$

SciPy的 `optimize` 模块通过 `optimize.curve_fit` 函数提供了非线性最小二乘拟合的替代接口。这个围绕 `optimize.leastsq` 的便捷封装消除了为最小二乘问题显式定义残差函数的需要。因此，可以使用以下代码更简洁地解决之前的问题。

```
In [67]: beta_opt, beta_cov = optimize.curve_fit(f, xdata, ydata)
In [68]: beta_opt
Out[68]: array([ 0.25733353,  0.76867338,  0.54478761])
```

## 约束优化

约束为优化问题增加了另一层复杂性，需要对其进行单独分类。约束优化的一种简单形式是坐标变量受到某些界限的约束；例如，$\min f(x)$ 满足 $0 \le x \le 1$。约束 $0 \le x \le 1$ 很简单，因为它只限制了坐标的范围，而不依赖于其他变量。这类问题可以使用SciPy中的L-BFGS-B方法求解，这是之前使用的BFGS方法的一个变体。该求解器可通过 `optimize.fmin_l_bfgs_b` 函数或通过将 `optimize.minimize` 的 `method` 参数设置为 'L-BFGS-B' 来使用。要定义坐标边界，必须使用 `bound` 关键字参数，其值应是一个包含每个受约束变量最小值和最大值的元组列表。如果最小值或最大值设置为 `None`，则解释为无界。

作为使用L-BFGS-B求解器解决有界优化问题的示例，考虑最小化目标函数 $f(x) = (x_1 - 1)^2 - (x_2 - 1)^2$，约束条件为 $2 \le x_1 \le 3$ 和 $0 \le x_2 \le 2$。首先，为了解决这个问题，定义一个用于目标函数的Python函数，以及根据给定约束定义的两个变量边界的元组。为了比较，以下代码还使用相同的目标函数求解了无约束优化问题，并绘制了目标函数的等高线图，其中无约束和约束最小值分别用蓝色和红色星号标记（见图6-7）。

```
In [69]: def f(X):
    ...:     x, y = X
    ...:     return (x - 1)**2 + (y - 1)**2
In [70]: x_opt = optimize.minimize(f, [0, 0], method='BFGS').x
In [71]: bnd_x1, bnd_x2 = (2, 3), (0, 2)
In [72]: x_cons_opt = optimize.minimize(f, [0, 0], method='L-BFGS-B',
    ...:                                 bounds=[bnd_x1, bnd_x2]).x
In [73]: fig, ax = plt.subplots(figsize=(6, 4))
    ...: x_ = y_ = np.linspace(-1, 3, 100)
    ...: X, Y = np.meshgrid(x_, y_)
    ...: c = ax.contour(X, Y, func_X_Y_to_XY(f, X, Y), 50)
    ...: ax.plot(x_opt[0], x_opt[1], 'b*', markersize=15)
    ...: ax.plot(x_cons_opt[0], x_cons_opt[1], 'r*', markersize=15)
    ...: bound_rect = plt.Rectangle(
    ...:     (bnd_x1[0], bnd_x2[0]),
    ...:     bnd_x1[1] - bnd_x1[0], bnd_x2[1] - bnd_x2[0], facecolor="grey")
    ...: ax.add_patch(bound_rect)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...: plt.colorbar(c, ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_179_0.png)

**图6-7.** 目标函数 $f(x)$ 的等高线图，其中无约束最小值（蓝色星号）和约束最小值（红色星号）。约束问题的可行区域用灰色阴影表示

由包含多个变量的等式或不等式定义的约束稍微复杂一些。然而，对于这类问题也有通用的技术。例如，可以通过引入额外变量，使用拉格朗日乘子将约束优化问题转化为无约束问题。例如，考虑优化问题 $\min_x f(x)$ 满足 $g(x) = 0$。在无约束优化问题中，$f(x)$ 的梯度在最优点处消失，即 $\nabla f(x) = 0$。可以证明，约束问题的相应条件是负梯度位于约束法线所支撑的空间中，例如 $-\nabla f(x) = \lambda J_g^T(x)$。这里，$J_g(x)$ 是约束函数 $g(x)$ 的雅可比矩阵，$\lambda$ 是拉格朗日乘子向量（新变量）。这个条件来自于将 $\Lambda(x, \lambda) = f(x) + \lambda^T g(x)$ 函数的梯度设为零，该函数被称为拉格朗日函数。因此，如果 $f(x)$ 和 $g(x)$ 都是连续且光滑的，那么 $\Lambda(x, \lambda)$ 函数的驻点 $(x_0, \lambda_0)$ 对应于原始约束优化问题的最优解 $x_0$。注意，如果 $g(x)$ 是标量函数（即只有一个约束），那么雅可比矩阵 $J_g(x)$ 就简化为梯度 $\nabla g(x)$。

为了说明这种技术，考虑最大化一个边长为 $x_1, x_2$ 和 $x_3$ 的长方体体积的问题，约束条件是总表面积为1：$g(x) = 2x_1x_2 + 2x_1x_3 + 2x_2x_3 - 1 = 0$。为了使用拉格朗日乘子求解这个优化问题，构造拉格朗日函数 $\Lambda(x) = f(x) + \lambda g(x)$ 并寻找 $\nabla \Lambda(x) = 0$ 的驻点。使用SymPy，我们可以通过首先定义问题中变量的符号，然后构造 $f(x)$、$g(x)$ 和 $\Lambda(x)$ 的表达式来完成此任务。

```
In [74]: x = x0, x1, x2, l = sympy.symbols("x_0, x_1, x_2, lambda")
In [75]: f = x0 * x1 * x2
In [76]: g = 2 * (x0 * x1 + x1 * x2 + x2 * x0) - 1
In [77]: L = f + l * g
```

最后，使用 `sympy.diff` 计算 $\nabla \Lambda(x)$，并使用 `sympy.solve` 求解方程 $\nabla \Lambda(x) = 0$。

```
In [78]: grad_L = [sympy.diff(L, x_) for x_ in x]
In [79]: sols = sympy.solve(grad_L)
In [80]: sols
Out[80]: [{\lambda: -\frac{\sqrt{6}}{24}, x_0: \frac{\sqrt{6}}{6}, x_1: \frac{\sqrt{6}}{6}, x_2: \frac{\sqrt{6}}{6}}, {\lambda: \frac{\sqrt{6}}{24}, x_0: -\frac{\sqrt{6}}{6}, x_1: -\frac{\sqrt{6}}{6}, x_2: -\frac{\sqrt{6}}{6}}]
```

这个过程给出了两个驻点。我们可以通过评估每种情况下的目标函数来确定哪个对应于最优解。然而，在这里，只有一个驻点对应于物理上可接受的解：因为在这个问题中 $x_i$ 是长方体边的长度，它必须是正数。因此，我们可以立即识别出对应于直观结果 $x_0 = x_1 = x_2 = \sqrt{6}/6$（一个立方体）的感兴趣解。作为最终验证，使用获得的解评估约束函数和目标函数。

```
In [81]: g.subs(sols[0])
Out[81]: 0
In [82]: f.subs(sols[0])
Out[82]: \frac{\sqrt{6}}{36}
```

使用拉格朗日乘子的方法也可以扩展到处理不等式约束，并且有几种数值方法应用了这种技术。一个例子是序列最小二乘规划方法，缩写为SLSQP，在SciPy中可通过 `optimize.slsqp` 函数以及通过将 `optimize.minimize` 的 `method` 参数设置为 'SLSQP' 来使用。`optimize.minimize` 函数接受关键字参数 `constraints`，它应该是一个字典列表，每个字典指定一个约束。此字典中允许的键（值）是 `type`（'eq' 或 'ineq'）、`fun`（约束函数）、`jac`（约束函数的雅可比矩阵）和 `args`（传递给约束函数及其雅可比矩阵评估函数的额外参数）。例如，描述前一个问题约束的约束字典将是 `dict(type='eq', fun=g)`。

为了使用SciPy的SLSQP求解器数值求解完整问题，我们需要为目标函数和约束函数定义Python函数。

```
In [83]: def f(X):
    ...:     return -X[0] * X[1] * X[2]
```

### 优化

In [84]: def g(X):
    ...:     return 2 * (X[0]*X[1] + X[1] * X[2] + X[2] * X[0]) - 1

请注意，由于 SciPy 的优化函数解决的是最小化问题，而这里我们关注的是最大化，因此函数 `f` 是原始目标函数的负值。接下来，让我们为 `g(x) = 0` 定义约束字典，最后调用 `optimize.minimize` 函数。

In [85]: constraint = dict(type='eq', fun=g)
In [86]: result = optimize.minimize(f, [0.5, 1, 1.5], method='SLSQP',
    ...:                            constraints=[constraint])
In [87]: result
Out[87]: status: 0
        success: True
        njev: 18
        nfev: 95
        fun: -0.068041368623352985
        x: array([ 0.40824187,  0.40825127,  0.40825165])
        message: 'Optimization terminated successfully.'
        jac: array([-0.16666925, -0.16666542, -0.16666527,  0.])
        nit: 18
In [88]: result.x
Out[88]: array([ 0.40824187,  0.40825127,  0.40825165])

正如预期的那样，该解与使用拉格朗日乘子法进行符号计算得到的解析结果非常吻合。

要解决具有不等式约束的问题，我们必须在约束字典中设置 `type='ineq'`，并提供相应的不等式函数。为了演示具有非线性不等式约束的非线性目标函数的最小化，我们回到之前考虑的二次问题，但这次带有不等式约束 `g(x) = x₁ - 1.75 - (x₀ - 0.75)⁴ ≥ 0`。通常，首先定义目标函数、约束函数和约束字典。

In [89]: def f(X):
    ...:     return (X[0] - 1)**2 + (X[1] - 1)**2
In [90]: def g(X):
    ...:     return X[1] - 1.75 - (X[0] - 0.75)**4
In [91]: constraints = [dict(type='ineq', fun=g)]

接下来，我们可以通过调用 `optimize.minimize` 函数来求解优化问题。为了进行比较，我们还求解相应的无约束问题。

In [92]: x_opt = optimize.minimize(f, (0, 0), method='BFGS').x
In [93]: x_cons_opt = optimize.minimize(f, (0, 0), method='SLSQP',
    ...:                                constraints=constraints).x

为了验证所得解的正确性，我们绘制了目标函数的等高线图，并用阴影区域表示可行域（即满足不等式约束的区域）。约束解和无约束解分别用红色和蓝色星号标记（见图 6-8）。

In [94]: fig, ax = plt.subplots(figsize=(6, 4))
In [95]: x_ = y_ = np.linspace(-1, 3, 100)
    ...: X, Y = np.meshgrid(x_, y_)
    ...: c = ax.contour(X, Y, func_X_Y_to_XY(f, X, Y), 50)
    ...: ax.plot(x_opt[0], x_opt[1], 'b*', markersize=15)
    ...: ax.plot(x_, 1.75 + (x_ -0.75)**4, 'k-', markersize=15)
    ...: ax.fill_between(x_, 1.75 + (x_ -0.75)**4, 3, color='grey')
    ...: ax.plot(x_cons_opt[0], x_cons_opt[1], 'r*', markersize=15)
    ...:
    ...: ax.set_ylim(-1, 3)
    ...: ax.set_xlabel(r"$x_0$", fontsize=18)
    ...: ax.set_ylabel(r"$x_1$", fontsize=18)
    ...: plt.colorbar(c, ax=ax)

![](img/c21a613daf57e966c53c70908dccca0c_182_0.png)

对于*仅*包含不等式约束的优化问题，SciPy 提供了另一种求解器，使用线性近似约束优化（COBYLA）方法。该求解器可通过 `optimize.fmin_cobyla` 或使用 `method='COBYLA'` 的 `optimize.minimize` 访问。它本可以通过将 `method='SLSQP'` 替换为 `method='COBYLA'` 来解决前面的示例。

### 线性规划

上一节讨论了目标函数和约束函数可以是非线性的一般优化问题的求解方法。然而，此时值得退一步，考虑一种限制性更强的优化问题类型，即*线性规划*，其中目标函数是线性的，所有约束都是线性等式或不等式约束。这类问题的通用性要小得多。但事实证明，线性规划有许多重要的应用，并且可以比一般的非线性问题求解得高效得多。这是因为线性问题具有允许使用完全不同方法的特性。特别是，线性优化问题的解必然位于约束边界上，因此只需搜索线性约束函数交点的顶点即可。这在实践中可以高效完成。这类问题的一个流行算法是*单纯形法*，它系统地从一个顶点移动到另一个顶点，直到达到最优顶点。更新的内点法也能高效地解决线性规划问题。这些方法使得具有数千个变量和约束的线性规划问题变得容易求解。

线性规划问题通常写成标准形式：min $c^Tx$，其中 $Ax \le b$ 且 $x \ge 0$。这里，$c$ 和 $x$ 是长度为 $n$ 的向量，$A$ 是一个 $m \times n$ 矩阵，$b$ 是一个 $m$ 维向量。例如，考虑最小化函数 $f(x) = -x_0 + 2x_1 - 3x_2$ 的问题，受三个不等式约束 $x_0 + x_1 \le 1$、$-x_0 + 3x_1 \le 2$ 和 $-x_1 + x_2 \le 3$。标准形式中 $c = (-1, 2, -3)$，$b = (1, 2, 3)$，且

$$A = \begin{pmatrix} 1 & 1 & 0 \\ -1 & 3 & 0 \\ 0 & -1 & 1 \end{pmatrix}.$$

要解决此问题，请使用 `cvxopt` 库，它通过 `cvxopt.solvers.lp` 函数提供线性规划求解器。该求解器期望按前文介绍的标准形式中使用的 $c$、$A$ 和 $b$ 向量及矩阵的顺序作为参数。`cvxopt` 库使用自己的类来表示矩阵和向量。幸运的是，它们可以通过数组接口$^3$ 与 NumPy 数组互操作，因此可以使用 `cvxopt.matrix` 和 `np.array` 函数在一种形式和另一种形式之间进行转换。由于 NumPy 数组是科学 Python 环境中的事实标准数组格式，因此尽可能使用 NumPy 数组是合理的，只在必要时（即在调用 `cvxopt.solvers` 中的求解器之前）转换为 cvxopt 矩阵。

要使用 `cvxopt` 库解决所述的示例问题，首先为 $A$ 矩阵以及 $c$ 和 $b$ 向量创建 NumPy 数组，并使用 `cvxopt.matrix` 函数将它们转换为 cvxopt 矩阵。

In [96]: c = np.array([-1.0, 2.0, -3.0])
In [97]: A = np.array([[ 1.0, 1.0, 0.0],
                     [-1.0, 3.0, 0.0],
                     [ 0.0, -1.0, 1.0]])
In [98]: b = np.array([1.0, 2.0, 3.0])
In [99]: A_ = cvxopt.matrix(A)
In [100]: b_ = cvxopt.matrix(b)
In [101]: c_ = cvxopt.matrix(c)

现在可以将与 `cvxopt` 兼容的矩阵和向量 $c\_$、$A\_$ 和 $b\_$ 传递给线性规划求解器 `cvxopt.solvers.lp`。

In [102]: sol = cvxopt.solvers.lp(c_, A_, b_)
In [103]: sol
Out[103]: {'dual infeasibility': 1.4835979218054372e-16,
           'dual objective': -10.0,
           'dual slack': 0.0,
           'gap': 0.0,
           'iterations': 0,
           'primal infeasibility': 0.0,
           'primal objective': -10.0,
           'primal slack': -0.0,
           'relative gap': 0.0,
           'residual as dual infeasibility certificate': None,
           'residual as primal infeasibility certificate': None,
           's': <3x1 matrix, tc='d'>,
           'status': 'optimal',
           'x': <3x1 matrix, tc='d'>,
           'y': <0x1 matrix, tc='d'>,
           'z': <3x1 matrix, tc='d'>}
In [104]: x = np.array(sol['x'])
In [105]: x
Out[105]: array([[ 0.25],
                [ 0.75],
                [ 3.75]])
In [106]: sol['primal objective']
Out[106]: -10.0

优化问题的解由向量 $x$ 给出，在本例中为 $x = (0.25, 0.75, 3.75)$，对应于 $f(x)$ 的值 $-10$。使用这种方法和 `cvxopt.solvers.lp` 求解器，可以轻松解决具有数百或数千个变量的线性规划问题。所需做的就是将优化问题写成标准形式，并创建 $c$、$A$ 和 $b$ 数组。

## 总结

优化——从一组备选方案中选择最佳选项——在科学和工程的许多应用中都是基础性的。如果优化问题可以表述为数学问题，数学优化为系统地处理这些问题提供了一个严格的框架。计算优化方法是实践中解决此类优化问题的工具。因此，在科学计算环境中，优化扮演着非常重要的角色。对于使用 Python 的科学计算，SciPy 库提供了高效的例程来解决许多标准优化问题，可用于解决许多计算优化问题。然而，优化是数学中的一个大领域，需要针对不同类型的问题使用不同的方法，并且有几个 Python 优化库为特定类型的优化问题提供了专门的求解器。SciPy 的 optimize 模块为各种优化问题提供了优秀且灵活的通用求解器。但是，对于特定的优化问题，许多专门的库提供了更好的性能或更多的功能。此类库的一个例子是 `cvxopt`，它通过为线性和二次问题提供高效的求解器，补充了 SciPy 中的通用优化例程。

## 延伸阅读

关于优化的入门介绍，以及对本章介绍的几种方法的数值特性更详细的讨论，请参阅例如 M. Heath 的 *Scientific Computing: An Introductory Survey*（McGraw-Hill, 2002）。关于更严格和深入的优化介绍，请参阅例如 E. K. P. Chong 的 *An Introduction to Optimization*（Wiley, 2013）。`cvxopt` 库的创建者在优秀的书籍 *Convex Optimization*（S. Boyd, Cambridge University Press, 2004）中对凸优化进行了深入的阐述，该书也可在线获取：http://stanford.edu/~boyd/cvxbook。

## 第7章

## 插值

插值是一种从离散数据点构造函数的数学方法。插值函数，或称插值多项式，应与给定的数据点重合，并可在采样范围内的其他中间输入值处进行求值。插值有许多应用。一个提供直观图景的典型用例是通过给定的数据点集绘制平滑曲线。另一个用例是近似复杂函数，例如，这些函数的计算可能非常耗时。在这种情况下，仅在有限数量的点上计算原始函数，并在计算中间点时使用插值来近似该函数，可能是有益的。

插值乍一看可能与我们在第5章（线性最小二乘）和第6章（非线性最小二乘）中看到的最小二乘拟合非常相似。确实，插值与使用最小二乘方法的曲线拟合之间有许多相似之处，但重要的概念差异区分了这两种方法。在最小二乘拟合中，我们感兴趣的是使用许多数据点和一个超定方程组，将一个函数近似拟合到数据点，以最小化平方误差之和。另一方面，在插值中，我们要求一个函数与给定的数据点精确重合，并且仅使用与插值函数中自由参数数量相等的数据点数量。因此，最小二乘拟合更适合将大量数据点拟合到模型函数，而插值是为给定的最少量数据点创建函数表示的数学工具。插值是许多数学方法的重要组成部分，包括第5章和第6章中使用的一些方程求解和优化方法。

外推是一个与插值相关的概念。它指的是在采样范围之外评估估计的函数，而插值仅涉及在给定数据点所跨越的范围内评估函数。外推通常比插值风险更大，因为它涉及在尚未采样的区域中估计函数。在此，我们只关注插值。为了在Python中执行插值，让我们使用NumPy的`polynomial`模块和SciPy的`interpolate`模块。

## 导入模块

让我们继续显式导入SciPy库子模块的惯例。在本章中，我们需要SciPy的`interpolate`模块和NumPy的`polynomial`模块，后者提供了多项式的函数和类。按如下方式导入这些模块。

```
In [1]: from scipy import interpolate
In [2]: from numpy import polynomial as P
```

此外，我们还需要NumPy库的其余部分、SciPy的linalg线性代数模块以及用于绘图的Matplotlib库。

```
In [3]: import numpy as np
In [4]: from scipy import linalg
In [5]: import matplotlib.pyplot as plt
```

## 插值

在深入探讨如何使用NumPy和SciPy执行插值的细节之前，让我们首先以数学形式陈述插值问题。为了符号简洁，我们只考虑一维插值，可以表述如下：对于给定的$n$个数据点集$\{(x_i, y_i)\}_{i=1}^n$，找到一个函数$f(x)$，使得对于$i \in [1, n]$，有$f(x_i) = y_i$。函数$f(x)$被称为插值多项式，并且不是唯一的。有无限多个函数满足插值标准。通常，我们可以将插值多项式写成某些基函数$\phi_j(x)$的线性组合，使得$f(x) = \sum_{j=1}^n c_j \phi_j(x)$，其中$c_j$是未知系数。将给定的数据点代入这个线性组合，会得到一个关于未知系数的线性方程组：$\sum_{j=1}^n c_j \phi_j(x_i) = y_i$。这个方程组可以写成如下的显式矩阵形式：

$$\begin{bmatrix} \phi_1(x_1) & \phi_2(x_1) & \cdots & \phi_n(x_1) \\ \phi_1(x_2) & \phi_2(x_2) & \cdots & \phi_n(x_2) \\ \vdots & \vdots & \ddots & \vdots \\ \phi_1(x_n) & \phi_2(x_n) & \cdots & \phi_n(x_n) \end{bmatrix} \begin{bmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{bmatrix} = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix},$$

或者用更紧凑的隐式矩阵形式表示为$\Phi(x)c = y$，其中矩阵$\Phi(x)$的元素为$\{\Phi(x)\}_{ij} = \phi_j(x_i)$。注意，基函数的数量与数据点的数量相同，并且$\Phi(x)$是一个方阵。假设该矩阵是满秩的，我们可以使用第5章中讨论的标准方法求解唯一的向量$c$。如果数据点的数量大于基函数的数量，则系统是超定的，通常没有满足插值标准的解。在这种情况下，考虑最小二乘拟合比精确插值更合适；参见第5章。

基函数的选择影响所得方程组的性质，而合适的基选择取决于拟合数据的性质。插值中基函数的常见选择是各种类型的多项式，例如幂基$\phi_j(x) = x^{j-1}$，或正交多项式，如勒让德多项式$\phi_j(x) = P_{j-1}(x)$、切比雪夫多项式$\phi_j(x) = T_{j-1}(x)$，或分段多项式。注意，$f(x)$通常不是唯一的，但对于$n$个数据点，无论使用哪种多项式基，都存在唯一的$n-1$阶插值多项式。对于幂基$\phi_j(x) = x^{j-1}$，矩阵$\Phi(x)$是范德蒙德矩阵，我们在第5章的最小二乘拟合中已经见过其应用。对于其他多项式基，$\Phi(x)$是一个广义范德蒙德矩阵，对于每个基，它定义了在插值问题中必须求解的线性方程组矩阵。$\Phi(x)$矩阵的结构因不同的多项式基而异，其条件数和求解插值问题的计算成本也相应变化。因此，多项式在插值中起着至关重要的作用，在我们开始解决插值问题之前，我们需要一种在Python中方便地处理多项式的方法。这是下一节的主题。

### 多项式

NumPy库包含子模块`polynomial`（此处导入为P），它提供了处理多项式的函数和类。特别是，它提供了许多标准正交多项式的实现。这些函数和类在处理插值时非常有用。在查看多项式插值之前，让我们回顾一下如何使用这个模块。

> **注意** NumPy中有两个用于多项式的模块：`numpy.poly1d`和`numpy.polynomial`。这两个模块在功能上有显著重叠，但它们不兼容。具体来说，坐标数组在两种表示中的顺序是相反的。`numpy.poly1d`模块较旧，已被`numpy.polynomial`取代，后者现在推荐用于新代码。在此，我们只关注`numpy.polynomial`，但了解`numpy.poly1d`也是值得的。

`np.polynomial`模块包含多个类，用于在不同的多项式基中表示多项式。标准多项式，用通常的幂基{x^i}书写，用`Polynomial`类表示。我们可以将系数数组传递给其构造函数来创建此类的实例。在系数数组中，第i个元素是x^i的系数。例如，我们可以通过将列表[1, 2, 3]传递给`Polynomial`类来表示多项式1 + 2x + 3x^2。

```
In [6]: p1 = P.Polynomial([1, 2, 3])
In [7]: p1
Out[7]: x→1.0+2.0x+3.0x²
```

或者，我们可以使用`P.Polynomial.fromroots`类方法通过指定其根来初始化多项式。例如，根在x = -1和x = 1的多项式可以使用以下方式创建。

```
In [8]: p2 = P.Polynomial.fromroots([-1, 1])
In [9]: p2.__repr__()
Out[9]: Polynomial([-1., 0., 1.], domain=[-1., 1.], window=[-1., 1.])
```

结果是系数数组为[-1, 0, 1]的多项式，对应于-1 + x^2。多项式的根可以使用`roots`方法计算。例如，先前创建的两个多项式的根如下。

```
In [10]: p1.roots()
Out[10]: array([-0.33333333-0.47140452j, -0.33333333+0.47140452j])
In [11]: p2.roots()
Out[11]: array([-1., 1.])
```

正如预期的那样，多项式p2的根是x = -1和x = 1，这是在使用`fromroots`类方法创建时所要求的。

在前面的示例中，使用`__repr__()`时多项式的表示形式为`Polynomial([-1., 0., 1.], domain=[-1., 1.], window=[-1., 1.])`。此表示中的第一个列表是系数数组。第二个和第三个列表是`domain`和`window`属性，可用于将多项式的输入域映射到另一个区间。具体来说，输入域区间[domain[0], domain[1]]通过

## 第7章 ■ 插值

线性变换（缩放和平移）。默认值为 `domain=[-1, 1]` 和 `window=[-1, 1]`，对应于恒等变换（无变化）。`domain` 和 `window` 参数在处理关于特定区间上定义的标量积的正交多项式时特别有用。此时，需要将输入数据的定义域映射到该区间。这在使用正交多项式（如切比雪夫多项式或埃尔米特多项式）进行插值时非常重要，因为执行此变换可以极大地改善插值问题的范德蒙德矩阵的条件数。

`Polynomial` 实例的属性可以通过 `coeff`、`domain` 和 `window` 属性直接访问。例如，前面示例中定义的 `p1` 多项式如下所示。

```
In [12]: p1.coef
Out[12]: array([ 1., 2., 3.])
In [13]: p1.domain
Out[13]: array([-1, 1])
In [14]: p1.window
Out[14]: array([-1, 1])
```

表示为 `Polynomial` 实例的多项式可以通过将类实例作为函数调用来轻松计算任意 $x$ 值。$x$ 变量可以指定为标量、列表或任意 NumPy 数组。例如，要在点 $x = [1.5, 2.5, 3.5]$ 处计算多项式 `p1`，我们只需将 $x$ 值数组作为参数传递给 `p1` 类实例即可。

```
In [15]: p1(np.array([1.5, 2.5, 3.5]))
Out[15]: array([ 10.75, 24.75, 44.75])
```

`Polynomial` 实例可以使用标准算术运算符 `+`、`-`、`*`、`/` 等进行操作。`//` 运算符用于多项式除法。为了了解其工作原理，考虑多项式 $p_1(x) = (x - 3)(x - 2)(x - 1)$ 除以多项式 $p_2(x) = (x - 2)$。以因式分解形式书写时，答案很明显，即 $(x - 3)(x - 1)$。我们可以使用 NumPy 以如下方式计算并验证：首先，为 `p1` 和 `p2` 创建 `Polynomial` 实例，然后使用 `//` 运算符计算多项式除法。

```
In [16]: p1 = P.Polynomial.fromroots([1, 2, 3])
In [17]: p1
Out[17]: Polynomial([ -6., 11., -6., 1.], domain=[-1., 1.], window=[-1., 1.])
In [18]: p2 = P.Polynomial.fromroots([2])
In [19]: p2
Out[19]: Polynomial([-2., 1.], domain=[-1., 1.], window=[-1., 1.])
In [20]: p3 = p1 // p2
In [21]: p3
Out[21]: Polynomial([ 3., -4., 1.], domain=[-1., 1.], window=[-1., 1.])
```

结果是一个系数数组为 $[3, -4, 1]$ 的新多项式，如果我们计算它的根，会发现它们是 1 和 3，因此这个多项式确实是 $(x - 3)(x - 1)$。

```
In [22]: p3.roots()
Out[22]: array([ 1., 3.])
```

除了用于标准幂基多项式的 `Polynomial` 类之外，`polynomial` 模块还有用于表示切比雪夫、勒让德、拉盖尔和埃尔米特基多项式的类，名称分别为 `Chebyshev`、`Legendre`、`Laguerre`、`Hermite`（物理学家用）和 `HermiteE`（概率学家用）。例如，系数列表为 [1, 2, 3] 的切比雪夫多项式，即多项式 $17T_0(x) + 2T_1(x) + 3T_2(x)$，其中 $T_i(x)$ 是 $i$ 阶切比雪夫多项式，可以使用以下方式创建。

```
In [23]: c1 = P.Chebyshev([1, 2, 3])
In [24]: c1
Out[24]: Chebyshev([ 1., 2., 3.], domain=[-1, 1], window=[-1, 1])
```

它的根可以使用 roots 属性计算。

```
In [25]: c1.roots()
Out[25]: array([-0.76759188, 0.43425855])
```

所有多项式类都具有与 Polynomial 类相同的方法、属性和运算符，并且都可以以相同的方式使用。例如，要创建具有根 $x = -1$ 和 $x = 1$ 的多项式的切比雪夫和勒让德表示，我们可以像使用 Polynomial 类一样使用 fromroots 属性。

```
In [26]: c1 = P.Chebyshev.fromroots([-1, 1])
In [27]: c1
Out[27]: Chebyshev([-0.5, 0., 0.5], domain=[-1., 1.], window=[-1., 1.])
In [28]: l1 = P.Legendre.fromroots([-1, 1])
In [29]: l1
Out[29]: Legendre([-0.66666667, 0., 0.66666667], domain=[-1., 1.], window=[-1., 1.])
```

请注意，同一个多项式（这里根在 $x = -1$ 和 $x = 1$，是一个唯一的多项式）在不同基下表示时具有不同的系数数组。但在特定 $x$ 值处求值时，结果总是相同的。

```
In [30]: c1(np.array([0.5, 1.5, 2.5]))
Out[30]: array([-0.75, 1.25, 5.25])
In [31]: l1(np.array([0.5, 1.5, 2.5]))
Out[31]: array([-0.75, 1.25, 5.25])
```

#### 多项式插值

上一节讨论的多项式类为插值提供了有用的函数。例如，回顾多项式插值问题的线性方程：$\Phi(x)c = y$，其中 $x$ 和 $y$ 是包含 $x_i$ 和 $y_i$ 数据点的向量，$c$ 是未知的系数向量。要解决插值问题，我们必须首先为给定的基计算矩阵 $\Phi(x)$，然后求解所得的线性方程组。`polynomial` 中的每个多项式类都方便地提供了一个函数来计算相应基的（广义）范德蒙德矩阵。例如，对于幂基多项式，我们可以使用 `np.polynomial.polynomial.polyvander`；对于切比雪夫基多项式，我们可以使用相应的 `np.polynomial.chebyshev.chebvander` 函数，依此类推。有关各种多项式基的广义范德蒙德矩阵函数的完整列表，请参阅 `np.polynomial` 及其子模块的文档字符串。

使用生成范德蒙德矩阵的函数，我们可以轻松地在不同基中执行多项式插值。例如，考虑数据点 (1, 1)、(2, 3)、(3, 5) 和 (4, 4)。让我们首先为数据点的 $x$ 和 $y$ 坐标创建一个 NumPy 数组。

```
In [32]: x = np.array([1, 2, 3, 4])
In [33]: y = np.array([1, 3, 5, 4])
```

要通过这些点插值一个多项式，我们需要使用一个三次多项式（数据点数量减一）。对于幂基插值，寻找系数 $c_i$ 使得 $f(x) = \sum_{i=1}^4 c_i x^{i-1} = c_1 x^0 + c_2 x^1 + c_3 x^2 + c_4 x^3$，为了找到这个系数，计算范德蒙德矩阵并求解插值方程组。

```
In [34]: deg = len(x) - 1
In [35]: A = P.polynomial.polyvander(x, deg)
In [36]: c = linalg.solve(A, y)
In [37]: c
Out[37]: array([ 2. , -3.5,  3. , -0.5])
```

所求的系数向量是 [2, -3.5, 3, -0.5]，因此插值多项式为 $f(x) = 2 - 3.5x + 3x^2 - 0.5x^3$。给定系数数组 c，我们现在可以创建一个可用于插值的多项式表示。

```
In [38]: f1 = P.Polynomial(c)
In [39]: f1(2.5)
Out[39]: 4.1875
```

要使用另一个多项式基执行此多项式插值，我们只需更改前面示例中用于生成范德蒙德矩阵 A 的函数名称。例如，要使用切比雪夫基多项式进行插值，我们可以执行以下操作。

```
In [40]: A = P.chebyshev.chebvander(x, deg)
In [41]: c = linalg.solve(A, y)
In [42]: c
Out[42]: array([ 3.5  , -3.875,  1.5  , -0.125])
```

正如预期的那样，系数数组在此基中具有不同的值，切比雪夫基中的插值多项式为 $f(x) = 3.5 T_0(x) - 3.875 T_1(x) + 1.5 T_2(x) - 0.125 T_3(x)$。然而，无论使用哪种多项式基，插值多项式都是唯一的，并且对插值函数求值总是得到相同的值。

```
In [43]: f2 = P.Chebyshev(c)
In [44]: f2(2.5)
Out[44]: 4.1875
```

以下通过将 f1 和 f2 与数据点一起绘制（见图 7-1），演示了使用两种基进行插值得到相同的插值函数。

```
In [45]: xx = np.linspace(x.min(), x.max(), 100)  # supersampled [x[0], x[-1]] interval
In [45]: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
    ...: ax.plot(xx, f1(xx), 'b', lw=2, label='Power basis interp.')
    ...: ax.plot(xx, f2(xx), 'r--', lw=2, label='Chebyshev basis interp.')
    ...: ax.scatter(x, y, label='data points')
    ...: ax.legend(loc=4)
    ...: ax.set_xticks(x)
```

## 第7章 ■ 插值

```python
ax.set_ylabel(r"$y$", fontsize=18)
ax.set_xlabel(r"$x$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_191_0.png)

**图 7-1.** *使用幂基和切比雪夫基对四个数据点进行多项式插值*

虽然使用不同多项式基进行插值很方便，这得益于广义范德蒙德矩阵的函数，但还有一种更简单、更好的方法可用。每个多项式类都提供了一个类方法 `fit`，可用于计算插值多项式。¹ 因此，上一个示例中手动计算的两个插值函数，可以使用幂基及其 `Polynomial` 类按以下方式计算。

```python
In [46]: f1b = P.Polynomial.fit(x, y, deg)
In [47]: f1b
Out[47]: Polynomial([ 4.1875,  3.1875, -1.6875, -1.6875],
           domain=[ 1.,  4.], window=[-1.,  1.])
```

使用 `Chebyshev` 类的 `fit` 类方法则得到以下结果。

```python
In [48]: f2b = P.Chebyshev.fit(x, y, deg)
In [49]: f2b
Out[49]: Chebyshev([ 3.34375 ,  1.921875, -0.84375 , -0.421875],
           domain=[ 1.,  4.], window=[-1.,  1.])
```

请注意，使用此方法时，生成实例的 `domain` 属性会自动设置为数据点的适当 $x$ 值（在此示例中，输入范围为 $[1, 4]$），系数也会相应调整。如前所述，将插值数据映射到最适合特定基的范围可以显著提高插值的数值稳定性。例如，使用切比雪夫基，并将 $x$ 值缩放至 $x \in [-1, 1]$，而不是上一个示例中的原始 $x$ 值，可以将条件数从接近 4660 降低到约 1.85。

¹ 如果请求的插值多项式次数小于数据点数减一，则计算最小二乘拟合而非精确插值。

```python
In [50]: np.linalg.cond(P.chebyshev.chebvander(x, deg))
Out[50]: 4659.7384241399586
In [51]: np.linalg.cond(P.chebyshev.chebvander((2*x-5)/3.0, deg))
Out[51]: 1.8542033440472896
```

对少量数据点进行多项式插值是一种强大且有价值的数学工具，是许多数学方法不可或缺的一部分。然而，当数据点数量增加时，我们需要使用越来越高阶的多项式进行精确插值，这在几个方面都存在问题。首先，随着多项式次数的增加，确定和评估插值多项式变得越来越困难。然而，一个更严重的问题是，高阶多项式插值在插值点之间可能表现出不良行为。尽管插值在给定的数据点上是精确的，但高阶多项式在指定点之间可能会剧烈波动。这在著名的龙格函数 $f(x) = 1/(1 + 25x^2)$ 的多项式插值中得到了体现，该插值使用区间 $[-1, 1]$ 内均匀分布的样本点。结果是一个在区间末端附近的数据点之间几乎发散的插值多项式。

为了说明这种行为，创建一个 Python 函数 `runge` 来实现龙格函数，以及一个 `runge_interpolate` 函数，该函数使用幂基对龙格函数在均匀分布的样本点上进行 n 次多项式插值。

```python
In [52]: def runge(x):
    ...:     return 1/(1 + 25 * x**2)
In [53]: def runge_interpolate(n):
    ...:     x = np.linspace(-1, 1, n + 1)
    ...:     p = P.Polynomial.fit(x, runge(x), deg=n)
    ...:     return x, p
```

接下来，在 $[-1, 1]$ 区间内，使用超采样的 $x$ 值绘制龙格函数以及 13 次和 14 次多项式插值。结果图如图 7-2 所示。

```python
In [54]: xx = np.linspace(-1, 1, 250)
In [55]: fig, ax = plt.subplots(1, 1, figsize=(8, 4))
    ...: ax.plot(xx, runge(xx), 'k', lw=2, label="Runge's function")
    ...: # 13次多项式插值龙格函数
    ...: n = 13
    ...: x, p = runge_interpolate(n)
    ...: ax.plot(x, runge(x), 'ro')
    ...: ax.plot(xx, p(xx), 'r', label='interp. order %d' % n)
    ...: # 14次多项式插值龙格函数
    ...: n = 14
    ...: x, p = runge_interpolate(n)
    ...: ax.plot(x, runge(x), 'go')
    ...: ax.plot(xx, p(xx), 'g', label='interp. order %d' % n)
    ...:
    ...: ax.legend(loc=8)
    ...: ax.set_xlim(-1.1, 1.1)
    ...: ax.set_ylim(-1, 2)
    ...: ax.set_xticks([-1, -0.5, 0, 0.5, 1])
    ...: ax.set_ylabel(r"$y$", fontsize=18)
    ...: ax.set_xlabel(r"$x$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_193_0.png)

**图 7-2.** *龙格函数及其两个高阶多项式插值*

在图 7-2 中，插值多项式在样本点处与龙格函数完全一致，但在这些点之间，它们在区间末端附近剧烈振荡。这是插值多项式的一个不良特性，它违背了插值的目的。解决这个问题的一个方法是在使用大量数据点进行插值时使用分段低阶多项式。换句话说，不是将所有数据点拟合到一个高阶多项式，而是使用不同的低阶多项式来描述由两个连续数据点界定的每个子区间。这是下一节的主题。

### 样条插值

对于一组 $n$ 个数据点 $\{x_i, y_i\}$，在数据的完整范围 $[x_0, x_{n-1}]$ 内有 $n-1$ 个子区间 $[x_i, x_{i+1}]$。连接两个此类子区间的内部数据点在分段多项式插值术语中称为*节点*。为了使用每个子区间上次数为 $k$ 的分段多项式插值 $n$ 个数据点，我们必须确定 $(k+1)(n-1)$ 个未知参数。节点处的值给出了 $2(n-1)$ 个方程。这些方程仅足以确定一阶分段多项式（即分段线性函数）。然而，通过要求导数和高阶导数在节点处连续，可以获得额外的方程。此条件确保生成的分段多项式具有平滑的外观。

样条是一种特殊类型的分段多项式插值：如果一个次数为 $k$ 的分段多项式是 $k-1$ 次连续可微的，则它是一个样条。最受欢迎的选择是三阶样条，$k=3$，它需要 $4(n-1)$ 个参数。对于这种情况，在 $n-2$ 个节点处两个导数的连续性给出了 $2(n-2)$ 个额外方程，使方程总数达到 $2(n-1) + 2(n-2) = 4(n-1) - 2$。因此，必须通过其他方式确定两个剩余的未定参数。一种常见的方法是要求端点处的二阶导数为零（产生*自然样条*）。这给出了两个更多的方程，从而封闭了方程组。

SciPy 的 `interpolate` 模块提供了多个用于执行样条插值的函数和类。例如，我们可以使用 `interpolate.interp1d` 函数，该函数将数据点的 `x` 和 `y` 数组作为第一和第二个参数。可选的关键字参数 `kind` 可用于指定插值的类型和阶数。我们可以设置 `kind=3`（或等效地，`kind='cubic'`）来计算三次样条。此函数返回一个类实例，可以像函数一样调用，并使用函数调用对不同的 $x$ 值进行求值。另一种样条函数是 `interpolate.InterpolatedUnivariateSpline`，它也接受 `x` 和 `y` 数组作为第一和第二个参数，但使用关键字参数 `k`（而不是 `kind`）来指定样条插值的阶数。

为了了解如何使用 `interpolate.interp1d` 函数，再次考虑龙格函数，我们现在想用三阶样条多项式插值这个函数。为此，我们首先为样本点的 x 和 y 坐标创建 NumPy 数组。接下来，使用 `kind=3` 调用 `interpolate.interp1d` 函数，以获得给定数据的三阶样条。

```python
In [56]: x = np.linspace(-1, 1, 11)
In [57]: y = runge(x)
In [58]: f_i = interpolate.interp1d(x, y, kind=3)
```

为了评估这个样条插值有多好（这里由实例 `f_i` 类表示），将插值多项式与原始龙格函数和样本点一起绘制。结果如图 7-3 所示。

```python
In [59]: xx = np.linspace(-1, 1, 100)
In [60]: fig, ax = plt.subplots(figsize=(8, 4))
   ...: ax.plot(xx, runge(xx), 'k', lw=1, label="Runge's function")
   ...: ax.plot(x, y, 'ro', label='sample points')
   ...: ax.plot(xx, f_i(xx), 'r--', lw=2, label='spline order 3')
   ...: ax.legend()
   ...: ax.set_xticks([-1, -0.5, 0, 0.5, 1])
   ...: ax.set_ylabel(r"$y$", fontsize=18)
   ...: ax.set_xlabel(r"$x$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_194_0.png)

**图 7-3.** *使用 11 个数据点和三阶样条对龙格函数进行样条插值。*

图 7-3 使用了 11 个数据点和三阶样条。在图 7-3 中，插值多项式与原始函数非常吻合。通常，三阶或更低阶的样条插值不会出现我们在高阶多项式插值中观察到的同类振荡，并且如果我们有足够数量的数据点，使用三阶样条通常就足够了。

为了说明样条插值阶数的影响，考虑用递增阶数的样条插值数据 (0, 3), (1, 4), (2, 3.5), (3, 2), (4, 1), (5, 1.5), (6, 1.25), 和 (7, 0.9) 的问题。首先，定义 x 和 y 数组，然后循环遍历所需的样条阶数，为每个阶数计算插值并绘制它（见图 7-4）。

In [61]: x = np.array([0, 1, 2, 3, 4, 5, 6, 7])
In [62]: y = np.array([3, 4, 3.5, 2, 1, 1.5, 1.25, 0.9])
In [63]: xx = np.linspace(x.min(), x.max(), 100)
In [64]: fig, ax = plt.subplots(figsize=(8, 4))
    ...: ax.scatter(x, y)
    ...:
    ...: for n in [1, 2, 3, 5]:
    ...:     f = interpolate.interp1d(x, y, kind=n)
    ...:     ax.plot(xx, f(xx), label='order %d' % n)
    ...:
    ...: ax.legend()
    ...: ax.set_ylabel(r"$y$", fontsize=18)
    ...: ax.set_xlabel(r"$x$", fontsize=18)

![](img/c21a613daf57e966c53c70908dccca0c_195_0.png)

**图 7-4.** *不同阶数的样条插值*

图 7-4 所示的样条插值表明，2 阶或 3 阶样条提供了相当好的插值效果，原始函数与插值函数之间的误差相对较小。对于更高阶的样条，我们之前在高阶多项式插值中看到的问题又会重新出现。因此，在实践中，通常适合使用三阶样条插值。

### 多元插值

多项式和样条插值可以很直接地推广到多元情况。与一元情况类似，我们寻求一个函数，其值在一组指定点上给出，并且可以在采样范围内的中间点进行求值。SciPy 提供了多个用于多元插值的函数和类。以下两个示例探讨了双变量插值中最有用的两个函数：**interpolate.interp2d** 和 **interpolate.griddata** 函数。有关其他插值选项的更多信息，请参阅 **interpolate** 模块的文档字符串及其参考手册。

让我们首先看看 **interpolate.interp2d**，它是之前使用的 `interp1d` 函数的直接推广。该函数接受可用数据点的 x 和 y 坐标作为单独的一维数组，然后是每个 x 和 y 坐标组合对应的二维值数组。这假设数据点是在规则且均匀的 x 和 y 坐标网格上给出的。

# 第 7 章 ■ 插值

为了说明如何使用 `interp2d` 函数，我们通过向已知函数添加随机噪声来模拟有噪声的测量，以下示例中该函数取为 $f(x, y) = \exp(-(x + 1/2)^2 - 2(y + 1/2)^2) - \exp(-(x - 1/2)^2 - 2(y - 1/2)^2)$。为了形成一个插值问题，在区间 $[-2, 2]$ 内沿 $x$ 和 $y$ 坐标各取 10 个点对该函数进行采样，然后向精确值添加小的正态分布噪声。首先，为采样点的 $x$ 和 $y$ 坐标创建 NumPy 数组，并定义 $f(x, y)$ 的 Python 函数。

```
In [65]: x = y = np.linspace(-2, 2, 10)
In [66]: def f(x, y):
    ...:     return (np.exp(-(x + .5)**2 - 2*(y + .5)**2) -
    ...:             np.exp(-(x - .5)**2 - 2*(y - .5)**2))
```

接下来，在采样点处计算函数值，并添加随机噪声以模拟不确定的测量。

```
In [67]: X, Y = np.meshgrid(x, y)
In [68]: # 在固定网格点 X, Y 处模拟有噪声的数据
    ...: Z = f(X, Y) + 0.05 * np.random.randn(*X.shape)
```

此时，有一个数据点矩阵 $Z$，其中包含与精确已知且规则间隔的坐标 $x$ 和 $y$ 相关联的有噪声数据。为了获得一个可以在采样范围内的中间 $x$ 和 $y$ 值处求值的插值函数，我们现在可以使用 `interp2d` 函数。

```
In [69]: f_i = interpolate.interp2d(x, y, Z, kind='cubic')
```

这里，$x$ 和 $y$ 是一维数组（长度为 10），$Z$ 是形状为 (10, 10) 的二维数组。`interp2d` 函数返回一个类实例 `f_i`，其行为类似于一个函数，我们可以在任意 $x$ 和 $y$ 坐标（在采样范围内）处对其进行求值。使用插值函数，可以通过以下方式获得原始数据的超采样。

```
In [70]: xx = yy = np.linspace(x.min(), x.max(), 100)
In [71]: ZZi = f_i(xx, yy)
In [72]: XX, YY = np.meshgrid(xx, yy)
```

这里，`XX` 和 `YY` 是超采样点的坐标矩阵，相应的插值为 `ZZi`。例如，这些可以用于绘制描述稀疏且有噪声数据的平滑函数。以下代码绘制了原始函数和插值数据的等高线。图 7-5 显示了生成的等高线图。

```
In [73]: fig, axes = plt.subplots(1, 2, figsize=(12, 5))
    ...: # 作为参考，首先绘制精确函数的等高线
    ...: c = axes[0].contourf(XX, YY, f(XX, YY), 15, cmap=plt.cm.RdBu)
    ...: axes[0].set_xlabel(r"$x$", fontsize=20)
    ...: axes[0].set_ylabel(r"$y$", fontsize=20)
    ...: axes[0].set_title("精确 / 高采样")
    ...: cb = fig.colorbar(c, ax=axes[0])
    ...: cb.set_label(r"$z$", fontsize=20)
    ...: # 接下来，绘制有噪声数据的超采样插值的等高线
    ...: c = axes[1].contourf(XX, YY, ZZi, 15, cmap=plt.cm.RdBu)
    ...: axes[1].set_ylim(-2.1, 2.1)
    ...: axes[1].set_xlim(-2.1, 2.1)
    ...: axes[1].set_xlabel(r"$x$", fontsize=20)
    ...: axes[1].set_ylabel(r"$y$", fontsize=20)
    ...: axes[1].scatter(X, Y, marker='x', color='k')
    ...: axes[1].set_title("有噪声数据的插值 / 低采样")
    ...: cb = fig.colorbar(c, ax=axes[1])
    ...: cb.set_label(r"$z$", fontsize=20)
```

![](img/c21a613daf57e966c53c70908dccca0c_197_0.png)

**图 7-5.** *精确函数（左）和在规则网格上（用叉号标记）从该函数采样的有噪声样本的双变量三次样条插值（右）的等高线*

通过相对稀疏间隔的数据点，我们可以使用 `interpolate.interp2d` 计算双变量三次样条插值来近似底层函数。这给出了底层函数的平滑近似，当处理从时间或其他资源成本高昂的测量或计算中获得的数据时，这通常很有用。对于更高维的问题，有 `interpolate.interpnd` 函数，它是 N 维问题的推广。

需要多元插值的另一种常见情况是，当采样数据在不规则坐标网格上给出时。这种情况经常出现（例如，在实验或其他数据收集过程中），当无法直接控制收集观测值的精确值时。为了使用现有工具轻松绘制和分析此类数据，可能需要将其插值到规则坐标网格上。在 SciPy 中，我们可以使用 `interpolate.griddata` 来完成此任务。该函数的第一个参数是数据值 `zdata` 的一维坐标向量元组（`xdata`, `ydata`），第二个参数是以矩阵形式传递给函数的 `zdata`。第三个参数是用于评估插值的新点的坐标向量或坐标矩阵元组（`X`, `Y`）。可选地，我们还可以使用 `method` 关键字参数（'nearest'、'linear' 或 'cubic'）设置插值方法。

```
In [74]: Zi = interpolate.griddata((xdata, ydata), zdata, (X, Y), method='cubic')
```

为了演示如何使用 `interpolate.griddata` 函数在非结构化坐标点处插值数据，我们取函数 $f(x, y) = \exp(-x^2 - y^2) \cos 4x \sin 6y$，并在区间 $[-1, 1]$ 内沿 $x$ 和 $y$ 坐标随机选择采样点。然后，将生成的 $\{x_i, y_i, z_i\}$ 数据插值并求值在覆盖 $x, y \in [-1, 1]$ 区域的超采样规则网格上。为此，我们首先定义 $f(x, y)$ 的 Python 函数，然后生成随机采样数据。

# 第 7 章 ■ 插值

```
In [75]: def f(x, y):
    ...:     return np.exp(-x**2 - y**2) * np.cos(4*x) * np.sin(6*y)
In [76]: N = 500
In [77]: xdata = np.random.uniform(-1, 1, N)
In [78]: ydata = np.random.uniform(-1, 1, N)
In [79]: zdata = f(xdata, ydata)
```

为了可视化函数和采样点的密度，绘制一个散点图，将采样位置叠加在 $f(x, y)$ 的等高线图上。结果如图 7-6 所示。

```
In [80]: x = y = np.linspace(-1, 1, 100)
In [81]: X, Y = np.meshgrid(x, y)
In [82]: Z = f(X, Y)
In [83]: fig, ax = plt.subplots(figsize=(8, 6))
    ...: c = ax.contourf(X, Y, Z, 15, cmap=plt.cm.RdBu)
    ...: ax.scatter(xdata, ydata, marker='.')
    ...: ax.set_ylim(-1,1)
    ...: ax.set_xlim(-1,1)
    ...: ax.set_xlabel(r"$x$", fontsize=20)
    ...: ax.set_ylabel(r"$y$", fontsize=20)
    ...: cb = fig.colorbar(c, ax=ax)
    ...: cb.set_label(r"$z$", fontsize=20)
```

![](img/c21a613daf57e966c53c70908dccca0c_198_0.png)

从图7-6的等高线图和散点图来看，随机选择的样本点似乎合理地覆盖了感兴趣的坐标区域，并且我们很可能能够通过插值数据相对准确地重建f(x, y)函数。让我们在X和Y坐标数组描述的精细间距（超采样）规则网格上对数据进行插值。为了比较不同的插值方法以及增加样本点数量的效果，定义`z_interpolate`函数，该函数使用最近邻数据点、线性插值和三次样条插值对给定数据点进行插值。

```python
def z_interpolate(xdata, ydata, zdata):
    Zi_0 = interpolate.griddata(
        (xdata, ydata), zdata, (X, Y), method='nearest')
    Zi_1 = interpolate.griddata(
        (xdata, ydata), zdata, (X, Y), method='linear')
    Zi_3 = interpolate.griddata(
        (xdata, ydata), zdata, (X, Y), method='cubic')
    return Zi_0, Zi_1, Zi_3
```

最后，绘制三种不同插值方法应用于总样本点的三个子集（分别使用50、150和全部500个点）后插值数据的等高线图。结果如图7-7所示。

```python
fig, axes = plt.subplots(3, 3, figsize=(12, 12),
                        sharex=True, sharey=True)
np.random.seed(115925231)  # use a random seed for reproducibility
n_vec = [50, 150, 500]
for idx, n in enumerate(n_vec):
    Zi_0, Zi_1, Zi_3 = z_interpolate(xdata[:n], ydata[:n], zdata[:n])
    axes[idx, 0].contourf(X, Y, Zi_0, 15, cmap=plt.cm.RdBu)
    axes[idx, 0].set_ylabel("%d data points\n" % n, fontsize=16)
    axes[idx, 0].set_title("nearest", fontsize=16)
    axes[idx, 1].contourf(X, Y, Zi_1, 15, cmap=plt.cm.RdBu)
    axes[idx, 1].set_title("linear", fontsize=16)
    axes[idx, 2].contourf(X, Y, Zi_3, 15, cmap=plt.cm.RdBu)
    axes[idx, 2].set_title("cubic", fontsize=16)
for m in range(len(n_vec)):
    axes[2, m].set_xlabel("x", fontsize=16)
```

# 第7章 插值

![](img/c21a613daf57e966c53c70908dccca0c_200_0.png)

图7-7表明，只要感兴趣的区域被充分覆盖，就有可能通过插值非结构化样本来相当好地重建一个函数。在这个例子中，并且对于其他情况也相当普遍，很明显三次样条插值远优于最近邻点和线性插值。尽管计算样条插值在计算上要求更高，但通常是值得的。

## 总结

插值是一个基本的数学工具，在科学和技术计算中有着重要的应用。它对许多数学方法和算法至关重要。它也是一个实用的工具，在绘制或分析从实验、观测或计算密集型计算中获得的数据时非常有用。NumPy和SciPy库的组合在一个或多个独立变量的数值插值方法方面提供了良好的覆盖。对于涉及许多数据点的大多数实际插值问题，三次样条插值是最有用的技术。然而，低次多项式插值通常用作其他数值方法（如求根、优化和数值积分）中的工具。本章探讨了使用NumPy的`polynomial`和SciPy的`interpolate`模块对具有一个和两个独立变量的给定数据集进行插值。掌握这些技术是计算科学家的一项基本技能，我鼓励通过学习该模块及其众多函数和类的文档字符串，进一步探索此处未涵盖的`scipy.interpolate`中的内容。

## 延伸阅读

大多数数值方法的教材都涵盖了插值。为了更全面的理论介绍，我推荐J. Stoer等人的《*数值分析导论*》（Springer, 1992）或R. Hamming的《*科学家和工程师的数值方法*》（Dover Publications, 1987）。

## 第8章

### 积分

本章涵盖积分的不同方面，重点是数值积分。由于历史原因，数值积分也被称为*求积*。积分比其逆运算——微分——要复杂得多，虽然许多积分例子可以解析计算，但通常我们必须诉诸数值方法。根据被积函数（被积分的函数）和积分限的性质，数值计算积分可能容易也可能困难。在大多数情况下，连续函数和有限积分限的积分可以在一维中高效计算。但是，具有奇点的可积函数或具有无限积分限的积分，即使在单维情况下，也可能难以数值处理。二维积分（二重积分）和更高阶积分可以通过重复单维积分或使用解决单维积分技术的多维推广来数值计算。然而，计算复杂度随着积分维度的增加而快速增长。这种方法仅适用于低维积分，如二重或三重积分。更高维度的积分通常需要完全不同的技术，例如蒙特卡洛采样算法。

除了具有确定积分限的积分的数值计算（结果是一个数字）之外，积分还有其他重要应用。例如，积分的被积函数是未知量的方程称为积分方程，这类方程在科学和工程应用中经常出现。积分方程通常难以求解，但它们通常可以通过离散化积分转化为线性方程组。然而，本章不涵盖这个主题，但第10章展示了这类问题的例子。积分的另一个重要应用是积分变换，这是在不同域之间转换函数和方程的技术。本章末尾简要讨论了SymPy如何计算一些积分变换，例如拉普拉斯变换和傅里叶变换。

为了进行符号积分，我们可以使用SymPy，如第3章简要讨论的那样；为了计算数值积分，主要使用SciPy中的`integrate`模块。然而，SymPy（通过`mpmath`多精度库）也有数值积分的例程，这些例程补充了SciPy中的例程，例如提供任意精度积分。本章探讨了这两种选择，讨论了它们的优缺点，并简要介绍了使用`scikit-monaco`库进行蒙特卡洛积分。

> **scikit-monaco** scikit-monaco是一个小型库，使蒙特卡洛积分变得方便且易于访问。在撰写本文时，scikit-monaco的最新版本是0.2.1。更多信息请参见[http://scikit-monaco.readthedocs.org](http://scikit-monaco.readthedocs.org)。

## 导入模块

本章通常需要NumPy和Matplotlib库提供基本的数值和绘图支持，此外，还使用SciPy的integrate模块、SymPy库和mpmath任意精度数学库。这里，我们假设这些模块按如下方式导入。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib as mpl
from scipy import integrate
import sympy
import mpmath
```

此外，为了从SymPy获得格式良好的输出，我们必须设置其打印系统。

```python
sympy.init_printing()
```

## 数值积分方法

这里，我们关注的是计算形如$I(f) = \int_a^b f(x) dx$的定积分，其中给定积分限$a$和$b$。区间$[a, b]$可以是有限的、半无限的（其中$a = -\infty$或$b = \infty$），或无限的（其中$a = -\infty$且$b = \infty$）。积分$I(f)$可以解释为被积函数$f(x)$的曲线与$x$轴之间的面积，如图8-1所示。

![](img/c21a613daf57e966c53c70908dccca0c_203_0.png)

**图8-1.** *将积分解释为被积函数曲线与x轴之间的面积，其中当f(x) > 0时面积计为正（绿色/浅色），否则为负（红色/深色）*

数值计算上述形式的积分$I(f)$的一般策略是将积分写成一个离散和，以近似积分的值，如下所示：

$$I(f) = \sum_{i=1}^n w_i f(x_i) + r_n.$$

这里，$w_i$是在点$x_i \in [a, b]$处对$f(x)$进行$n$次求值的权重，$r_n$是由于近似产生的残差。在实践中，假设$r_n$很小可以忽略，但估计$r_n$以了解积分近似的准确程度很重要。$I(f)$的这个求和公式被称为$n$点

## 第8章 ■ 积分

求积规则，以及点数 $n$ 的选择、它们在 $[a, b]$ 中的位置和权重因子 $w_i$ 都会影响其计算的精度和复杂度。求积规则可以从 $f(x)$ 在区间 $[a, b]$ 上的插值得出。如果点 $x_i$ 在区间 $[a, b]$ 内均匀分布，并且使用多项式插值，那么得到的求积规则被称为牛顿-科特斯求积规则。例如，使用中点值 $x_0 = (a+b)/2$ 用零阶多项式（常数值）近似 $f(x)$，我们得到：

$$\int_a^b f(x) \mathrm{d}x \approx f\left(\frac{a+b}{2}\right) \int_a^b \mathrm{d}x = (b-a) f\left(\frac{a+b}{2}\right).$$

这被称为中点法则，它能精确积分最高一阶（线性函数）的多项式，因此被称为一阶多项式精度。用一阶多项式在区间端点处求值来近似 $f(x)$，得到以下结果：

$$\int_a^b f(x) \mathrm{d}x \approx \frac{b-a}{2} (f(a) + f(b)).$$

这被称为梯形法则，也具有一阶多项式精度。使用二阶插值多项式则得到辛普森法则，

$$\int_a^b f(x) \mathrm{d}x \approx \frac{b-a}{6} \left( f(a) + 4f\left(\frac{a+b}{2}\right) + f(b) \right),$$

它使用了区间端点和中点处的函数值。该方法具有三阶多项式精度，意味着它能精确积分最高三阶的多项式。推导此公式的方法可以很容易地用 SymPy 演示。首先，为变量 $a$、$b$、$x$ 和函数 $f$ 定义符号。

```
In [7]: a, b, X = sympy.symbols("a, b, x")
In [8]: f = sympy.Function("f")
```

接下来，定义一个包含采样点（区间 $[a, b]$ 的端点和中点）的元组 $\mathbf{x}$，以及一个用于求积规则的权重因子列表 $\mathbf{w}$，对应于每个采样点。

```
In [9]: x = a, (a+b)/2, b  # for Simpson's rule
In [10]: w = [sympy.symbols("w_%d" % i) for i in range(len(x))]
```

给定 $\mathbf{x}$ 和 $\mathbf{w}$，我们现在可以构建求积规则的符号表达式。

```
In [11]: q_rule = sum([w[i] * f(x[i]) for i in range(len(x))])
In [12]: q_rule
Out[12]: $w_0 f(a) + w_1 f\left(\frac{a}{2} + \frac{b}{2}\right) + w_2 f(b)$
```

为了计算权重因子 $w_i$ 的适当值，选择多项式基函数 $\{\phi_n(x) = x^n\}_{n=0}^2$ 来插值 $f(x)$，这里，我们使用 sympy.Lambda 函数为每个基函数创建符号表示。

```
In [13]: phi = [sympy.Lambda(X, X**n) for n in range(len(x))]
In [14]: phi
Out[14]: $[(x \mapsto 1), (x \mapsto x), (x \mapsto x^2)]$
```

在求积表达式（Out[12]）中找到权重因子的关键是，对于每个基函数 $\phi_n(x)$，积分 $\int_a^b \phi_n(x) dx$ 可以解析计算。通过在求积规则中将 $f(x)$ 函数替换为每个 $\phi_n(x)$ 基函数，可以得到关于未知权重因子的方程组。

$$\sum_{i=0}^2 w_i \phi_n(x_i) = \int_a^b \phi_n(x) dx$$

这些方程等价于要求求积规则精确积分所有基函数，因此（至少）精确积分由基函数张成的所有函数。可以使用 SymPy 通过以下方式构建此方程组。

```
In [15]: eqs = [q_rule.subs(f, phi[n]) - sympy.integrate(phi[n](X), (X, a, b))
   ...:         for n in range(len(phi))]
In [16]: eqs
Out[16]: [a - b + w_0 + w_1 + w_2, a^2/2 + a*w_0 - b^2/2 + b*w_2 + w_1*(a/2 + b/2), a^3/3 + a^2*w_0 - b^3/3 + b^2*w_2 + w_1*(a/2 + b/2)^2]
```

求解这个线性方程组可以得到权重因子的解析表达式。

```
In [17]: w_sol = sympy.solve(eqs, w)
In [18]: w_sol
Out[18]: {w_0: -a/6 + b/6, w_1: -2*a/3 + 2*b/3, w_2: -a/6 + b/6}
```

将解代入求积规则的符号表达式，得到以下结果。

```
In [19]: q_rule.subs(w_sol).simplify()
Out[19]: -1/6*(a - b)*(f(a) + f(b) + 4*f(a/2 + b/2))
```

我们认出这个结果就是前面章节中给出的辛普森求积法则。选择不同的采样点（此代码中的 x 元组）会产生不同的求积规则。

高阶求积规则可以类似地使用高阶多项式插值（在 [a, b] 区间内使用更多采样点）推导出来。然而，如第7章所讨论的，高阶多项式插值在采样点之间可能具有不良行为。因此，与其使用高阶求积规则，通常更好的做法是将积分区间 [a, b] 划分为子区间 [a = x_0, x_1], [x_1, x_2], ..., [x_{N-1}, x_N = b]，并在每个子区间中使用低阶求积规则。这种方法被称为复合求积规则。图8-2显示了在区间 [-1, 1] 上，对于函数 f(x) = 3 + x + x^2 + x^3 + x^4，三种最低阶的牛顿-科特斯求积规则以及将原始区间划分为四个子区间的相应复合求积规则。

![](img/c21a613daf57e966c53c70908dccca0c_206_0.png)

子区间长度 $h = (b - a)/N$ 是表征复合求积规则的一个重要参数。近似求积规则的误差估计以及误差相对于 $h$ 的缩放关系，可以通过被积函数的泰勒级数展开和所得级数中各项的解析积分来获得。另一种技术同时考虑不同阶数或不同子区间长度 $h$ 的求积规则。两个此类结果之间的差异通常可以证明给出了误差估计，这就是许多求积程序在估计积分值的同时产生误差估计的基础，如下一节的示例所示。

我们已经看到，牛顿-科特斯求积规则使用被积函数 $f(x)$ 的均匀分布采样点。这通常很方便，特别是当被积函数是从规定点的测量或观测中获得，并且无法在区间 $[a, b]$ 内的任意点求值时。然而，这不一定是求积节点的最有效选择。如果被积函数是一个可以很容易地在 $x \in [a, b]$ 的任意值处求值的函数，那么使用不使用均匀分布采样点的求积规则可能是有利的。此类方法的一个例子是*高斯求积*，它也使用多项式插值来确定求积规则中的权重因子值，但其中求积节点 $x_i$ 的选择是为了在给定固定数量的求积点的情况下，最大化可以精确积分的多项式阶数（多项式精度）。事实证明，满足这些标准的 $x_i$ 选择是不同正交多项式的根，并且采样点 $x_i$ 通常位于积分区间 $[a, b]$ 内的无理数位置。这对于数值实现通常不是问题。但实际上，它要求 $f(x)$ 函数可以在积分程序决定的任意点处求值，而不是作为规则间隔的 $x$ 值的表格数据或预计算数据给出。如果 $f(x)$ 可以在任意值处求值，高斯求积规则通常更优。然而，由于刚才提到的原因，当被积函数以表格数据形式给出时，牛顿-科特斯求积规则也有重要的用例。

## 使用 SciPy 进行数值积分

SciPy `integrate` 模块中的数值求积程序可以分为两类：一类将被积函数作为 Python 函数，另一类将给定点处被积函数的样本数组作为输入。第一类函数使用高斯求积（`quad`、`quadrature`、`fixed_quad`），而第二类函数使用牛顿-科特斯方法（`trapz`、`simps` 和 `romb`）。

`quadrature` 函数是一个用 Python 实现的自适应高斯求积程序。`quadrature` 反复调用 `fixed_quad` 函数进行固定阶的高斯求积，不断增加阶数直到达到所需的精度。`quad` 函数是 FORTRAN 库 QUADPACK 中程序的包装器，具有更优越的速度性能和更多功能（例如支持无限积分限）。因此，通常更倾向于使用 `quad`，以下将使用此求积函数。然而，所有这些函数接受类似的参数，并且通常可以相互替换。它们接受实现被积函数的函数作为第一个参数，第二个和第三个参数是积分下限和上限。作为一个具体示例，考虑积分 $\int_{-1}^{1} e^{-x^2} dx$ 的数值计算。要使用 SciPy 的 `quad` 函数计算此积分，首先为被积函数定义一个函数，然后调用 `quad` 函数。

```
In [20]: def f(x):
    ...:     return np.exp(-x**2)
In [21]: val, err = integrate.quad(f, -1, 1)
In [22]: val
Out[22]: 1.493648265624854
In [23]: err
Out[23]: 1.6582826951881447e-14
```

`quad` 函数返回一个元组，包含积分的数值估计值 `val` 和绝对误差估计值 `err`。绝对误差和相对误差的容差可以使用可选的关键字参数 `epsabs` 和 `epsrel` 分别设置。如果 `f` 函数接受多个变量，`quad` 程序将对其第一个参数进行积分。我们可以通过将额外参数的值通过 `quad` 函数的关键字参数 `args` 传递给被积函数，来可选地指定这些参数的值。例如，假设我们希望计算 $\int_{-1}^{1} a e^{-(x-b)^2/c^2} dx$，其中参数 $a=1$、$b=2$ 和 $c=3$。我们可以定义一个接受所有这些额外参数的被积函数，并通过向 `quad` 函数传递 `args=(1, 2, 3)` 来指定 $a$、$b$ 和 $c$ 的值。

```
In [24]: def f(x, a, b, c):
    ...:     return a * np.exp(-((x - b)/c)**2)
In [25]: val, err = integrate.quad(f, -1, 1, args=(1, 2, 3))
In [26]: val
Out[26]: 1.2763068351022229
In [27]: err
Out[27]: 1.4169852348169507e-14
```

当处理我们想要积分的变量不是第一个参数的函数时，我们可以使用 `lambda` 函数重新排列参数。例如，如果我们希望计算积分 $\int_{0}^{5} J_0(x) dx$，其中被积函数 $J_0(x)$ 是第一类零阶贝塞尔函数，那么

## 第8章 ■ 积分

使用`scipy.special`模块中的`jv`函数作为被积函数非常方便。`jv`函数接受`v`和`x`参数，是实数阶`v`的第一类贝塞尔函数，并在`x`处求值。要将`jv`函数用作`quad`的被积函数，我们需要重新排列`jv`的参数。通过lambda函数，我们可以按以下方式实现。

```
In [28]: from scipy.special import jv
In [29]: f = lambda x: jv(0, x)
In [30]: val, err = integrate.quad(f, 0, 5)
In [31]: val
Out[31]: 0.7153119177847678
In [32]: err
Out[32]: 2.47260738289741e-14
```

利用这种技术，我们可以任意重新排列任何函数的参数，并始终获得一个函数，其中积分变量是第一个参数，从而可以用作`quad`的被积函数。

`quad`例程支持无限积分限。为了表示无限积分限，我们使用无穷大的浮点表示`float('inf')`，这在NumPy中可以方便地通过`np.inf`获得。

例如，考虑积分 $\int_{-\infty}^{\infty} e^{-x^2} dx$。要使用`quad`计算它，我们可以这样做

```
In [33]: f = lambda x: np.exp(-x**2)
In [34]: val, err = integrate.quad(f, -np.inf, np.inf)
In [35]: val
Out[35]: 1.7724538509055159
In [36]: err
Out[36]: 1.4202636780944923e-08
```

然而，请注意`quadrature`和`fixed_quad`函数仅支持有限积分限。

在额外的指导下，`quad`函数也可以处理许多具有可积奇点的积分。

例如，考虑积分 $\int_{-1}^{1} \frac{1}{\sqrt{|x|}} dx$。被积函数在 $x=0$ 处发散，但积分值并不发散，其值为4。天真地尝试使用`quad`计算此积分可能会失败，因为被积函数发散。

```
In [37]: f = lambda x: 1/np.sqrt(abs(x))
In [38]: a, b = -1, 1
In [39]: integrate.quad(f, a, b)
Out[39]: (NaN, NaN)
```

在这种情况下，绘制被积函数的图形以了解其行为可能会有所帮助，如图8-3所示。

```
In [40]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: x = np.linspace(a, b, 10000)
    ...: ax.plot(x, f(x), lw=2)
    ...: ax.fill_between(x, f(x), color='green', alpha=0.5)
    ...: ax.set_xlabel("$x$", fontsize=18)
    ...: ax.set_ylabel("$f(x)$", fontsize=18)
    ...: ax.set_ylim(0, 25)
    ...: ax.set_xlim(-1, 1)
```

![](img/c21a613daf57e966c53c70908dccca0c_209_0.png)

图8-3. 一个发散被积函数但具有有限积分值（绿色/阴影区域）的示例，可以使用`quad`函数计算

在这种情况下，积分计算失败是因为被积函数恰好在高斯求积规则（中点）的一个样本点处发散。我们可以通过使用`points`关键字参数指定应避免的点列表来指导`quad`例程，在当前示例中使用`points=[0]`允许`quad`正确计算积分。

```
In [41]: integrate.quad(f, a, b, points=[0])
Out[41]: (4.0, 5.684341886080802e-14)
```

### 表格化的被积函数

我们已经看到，当被积函数由例程可以在任意点（由特定求积规则确定）求值的Python函数指定时，`quad`例程适用于计算积分。然而，我们可能有一个仅在预定点指定的被积函数，例如在积分区间[a, b]中的均匀间隔点。例如，当被积函数来自特定积分例程无法控制的实验或观测时，就会出现这种情况。在这种情况下，我们可以使用牛顿-科特斯求积法，例如本章前面描述的中点规则、梯形规则或辛普森规则。

在SciPy的`integrate`模块中，复合梯形规则和辛普森规则在`trapz`和`simps`函数中实现。这些函数将一个数组`y`作为第一个参数，该数组包含积分区间中一组点的被积函数值，并且它们可选地将一个数组`x`作为第二个参数，该数组指定样本点的x值，或者指定每个样本之间的间距`dx`（如果均匀）。请注意，样本点不一定需要均匀间隔，但必须预先知道。

让我们使用积分 $\int_0^2 \sqrt{x} dx$ 来评估一个由采样值给出的函数的积分，在积分区间[0, 2]中取25个被积函数的样本，如图8-4所示。

```
In [42]: f = lambda x: np.sqrt(x)
In [43]: a, b = 0, 2
In [44]: x = np.linspace(a, b, 25)
In [45]: y = f(x)
In [46]: fig, ax = plt.subplots(figsize=(8, 3))
   ...: ax.plot(x, y, 'bo')
   ...: xx = np.linspace(a, b, 500)
   ...: ax.plot(xx, f(xx), 'b-')
   ...: ax.fill_between(xx, f(xx), color='green', alpha=0.5)
   ...: ax.set_xlabel(r"$x$", fontsize=18)
   ...: ax.set_ylabel(r"$f(x)$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_210_0.png)

我们可以将`x`和`y`数组传递给`trapz`或`simps`方法来计算积分。请注意，`y`数组必须作为第一个参数传递。

```
In [47]: val_trapz = integrate.trapz(y, x)
In [48]: val_trapz
Out[48]: 1.88082171605
In [49]: val_simps = integrate.simps(y, x)
In [50]: val_simps
Out[50]: 1.88366510245
```

`trapz`和`simps`函数不提供任何误差估计。对于这个例子，我们可以解析计算积分，并将其与两种方法计算的数值进行比较。

```
In [51]: val_exact = 2.0/3.0 * (b-a)**(3.0/2.0)
In [52]: val_exact
Out[52]: 1.8856180831641267
In [53]: val_exact - val_trapz
Out[53]: 0.00479636711328
In [54]: val_exact - val_simps
Out[54]: 0.00195298071541
```

由于关于被积函数的所有信息都是给定的样本点，我们无法要求`trapz`或`simps`计算更精确的解。提高精度的唯一选择是增加样本点的数量（如果底层函数未知，这可能很困难）或者可能使用更高阶的方法。

`integrate`模块还通过`romb`函数实现了龙贝格方法。龙贝格方法是一种牛顿-科特斯方法，但它使用理查森外推法来加速梯形方法的收敛；然而，这种方法确实要求样本点均匀间隔，并且有 $2^n+1$ 个样本点，其中 $n$ 是整数。与`trapz`和`simps`方法一样，`romb`将包含被积函数样本的数组作为第一个参数，但第二个参数（如果给出）必须是样本点间距`dx`。

```
In [55]: x = np.linspace(a, b, 1 + 2**6)
In [56]: len(x)
Out[56]: 65
In [57]: y = f(x)
In [58]: dx = x[1] - x[0]
In [59]: val_exact - integrate.romb(y, dx=dx)
Out[59]: 0.000378798422913
```

在本文讨论的SciPy积分函数中，`simps`总体上最有用。它在易用性（对样本点没有约束）和相对较好的精度之间取得了良好的平衡。

### 多重积分

多重积分，例如二重积分 $\int_a^b \int_c^d f(x,y)\mathrm{d}x\mathrm{d}y$ 和三重积分 $\int_a^b \int_c^d \int_e^f f(x,y,z)\mathrm{d}x\mathrm{d}y\mathrm{d}z$，可以使用SciPy `integrate`模块中的`dblquad`和`tplquad`函数计算。此外，对 $n$ 个变量 $\int \dots \int_D f(\mathbf{x})\mathrm{d}\mathbf{x}$ 在某个域 $D$ 上的积分可以使用`nquad`函数计算。这些函数是单变量求积函数`quad`的包装器，该函数沿每个积分维度被重复调用。

具体来说，二重积分例程`dblquad`可以计算以下形式的积分

$\int_a^b \int_{g(x)}^{h(x)} f(x,y)\mathrm{d}x\mathrm{d}y,$

其函数签名为`dblquad(f, a, b, g, h)`，其中`f`是被积函数的Python函数，`a`和`b`是沿 $x$ 维度的常数积分限，`g`和`h`是Python函数（以`x`为参数），指定沿 $y$ 维度的积分限。例如，考虑积分 $\int_0^1 \int_0^1 e^{-x^2-y^2} \mathrm{d}x\mathrm{d}y$。要计算它，首先定义被积函数的`f`函数，并绘制函数和积分区域的图形，如图8-5所示。

```
In [60]: def f(x, y):
   ...:     return np.exp(-x**2 - y**2)
In [61]: fig, ax = plt.subplots(figsize=(6, 5))
   ...: x = y = np.linspace(-1.25, 1.25, 75)
   ...: X, Y = np.meshgrid(x, y)
   ...: c = ax.contour(X, Y, f(X, Y), 15, cmap=mpl.cm.RdBu, vmin=-1, vmax=1)
   ...: bound_rect = plt.Rectangle((0, 0), 1, 1, facecolor="grey")
   ...: ax.add_patch(bound_rect)
   ...: ax.axis('tight')
   ...: ax.set_xlabel('$x$', fontsize=18)
   ...: ax.set_ylabel('$y$', fontsize=18)
```

## 第8章 ■ 积分

![](img/c21a613daf57e966c53c70908dccca0c_212_0.png)

图8-5. 二维被积函数的等高线图，积分区域显示为阴影区域

在此示例中，x和y变量的积分限都是常数。但由于`dblquad`函数要求y变量的积分限必须是函数形式，因此我们也必须定义`h`和`g`函数，尽管在此例中，无论x取何值，它们都只返回常数。

```
In [62]: a, b = 0, 1
In [63]: g = lambda x: 0
In [64]: h = lambda x: 1
```

现在，所有参数都已准备就绪，我们可以调用`dblquad`来计算积分。

```
In [65]: integrate.dblquad(f, a, b, g, h)
Out[65]: (0.5577462853510337, 6.1922276789587025e-15)
```

我们也可以使用内联lambda函数定义来更简洁地完成同样的操作，尽管可读性稍差。

```
In [66]: integrate.dblquad(lambda x, y: np.exp(-x**2-y**2), 0, 1, lambda x: 0, lambda x: 1)
Out[66]: (0.5577462853510337, 6.1922276789587025e-15)
```

由于`g`和`h`是函数，我们可以计算沿y维度具有依赖于x的积分限的积分。例如，使用`g(x) = x - 1`和`h(x) = 1 - x`可以得到以下结果。

```
In [67]: integrate.dblquad(f, 0, 1, lambda x: -1 + x, lambda x: 1 - x)
Out[67]: (0.7320931000008094, 8.127866157901059e-15)
```

`tplquad`函数可以计算如下形式的积分

![](img/c21a613daf57e966c53c70908dccca0c_213_0.png)

这是使用`dblquad`计算的二重积分表达式的推广。它额外接受两个Python函数作为参数，用于指定沿z维度的积分限。这些函数接受两个参数x和y，但请注意`g`和`h`只接受一个参数（x）。为了了解如何使用`tplquad`，我们将之前的积分推广到三个变量：$\int_0^1 \int_0^1 \int_0^1 e^{-x^2-y^2-z^2} dxdydz$。我们使用与`dblquad`示例类似的方法来计算这个积分。首先定义被积函数和积分限的函数，然后调用`tplquad`函数。

```
python
In [68]: def f(x, y, z):
   ...:     return np.exp(-x**2-y**2-z**2)
In [69]: a, b = 0, 1
In [70]: g, h = lambda x: 0, lambda x: 1
In [71]: q, r = lambda x, y: 0, lambda x, y: 1
In [72]: integrate.tplquad(f, 0, 1, g, h, q, r)
Out[72]: (0.4165383858866382, 4.624505066515441e-15)
```

对于任意数量的积分，我们可以使用`nquad`函数。它同样接受一个Python函数作为被积函数作为第一个参数。被积函数应具有函数签名`f(x1, x2, ..., xn)`。与`dblquad`和`tplquad`不同，`nquad`函数期望第二个参数是一个积分限规范列表。该列表应包含一个元组，其中包含每个积分变量的积分限，或者一个返回此类限值的可调用函数。例如，我们可以使用以下方式来计算之前用`tplquad`计算的积分。

```
python
In [73]: integrate.nquad(f, [(0, 1), (0, 1), (0, 1)])
Out[73]: (0.4165383858866382, 8.291335287314424e-15)
```

随着积分变量数量的增加，多重积分的计算复杂度会快速增长，例如使用`nquad`时。为了观察这种规模趋势，考虑以下使用`dblquad`和`tplquad`研究的被积函数的推广版本。

```
python
In [74]: def f(*args):
   ...:     """
   ...:     f(x1, x2, ... , xn) = exp(-x1^2 - x2^2 - ... - xn^2)
   ...:     """
   ...:     return np.exp(-np.sum(np.array(args)**2))
```

接下来，让我们评估不同维度（从1到5）的积分。在以下示例中，积分限列表的长度决定了积分的数量。要查看计算时间的粗略估计，请使用IPython的`%time`命令。

```
python
In [75]: %time integrate.nquad(f, [(0,1)] * 1)
CPU times: user 398 µs, sys: 63 µs, total: 461 µs
Wall time: 466 µs
Out[75]: (0.7468241328124271, 8.291413475940725e-15)
In [76]: %time integrate.nquad(f, [(0,1)] * 2)
CPU times: user 6.31 ms, sys: 298 µs, total: 6.61 ms
Wall time: 6.57 ms
Out[76]: (0.5577462853510337, 8.291374381535408e-15)
In [77]: %time integrate.nquad(f, [(0,1)] * 3)
CPU times: user 123 ms, sys: 2.46 ms, total: 126 ms
Wall time: 125 ms
Out[77]: (0.4165383858866382, 8.291335287314424e-15)
In [78]: %time integrate.nquad(f, [(0,1)] * 4)
CPU times: user 2.41 s, sys: 11.1 ms, total: 2.42 s
Wall time: 2.42 s
Out[78]: (0.31108091882287664, 8.291296193277774e-15)
In [79]: %time integrate.nquad(f, [(0,1)] * 5)
CPU times: user 49.5 s, sys: 169 ms, total: 49.7 s
Wall time: 49.7 s
Out[79]: (0.23232273743438786, 8.29125709942545e-15)
```

这里我们看到，将积分数量从一增加到五，计算时间从几百微秒增加到近一分钟。对于更多数量的积分，使用直接求积例程可能变得不切实际，而其他方法，如蒙特卡洛采样技术，通常更优，尤其是在所需精度不高时。蒙特卡洛积分是一种简单但强大的技术，它基于在积分域中随机选择的点对被积函数进行采样，并逐步形成积分的估计值。由于该算法的随机性，收敛速度通常相对较慢，且难以达到非常高的精度。然而，蒙特卡洛积分在维度扩展方面表现非常好，通常是高维积分的有竞争力的方法。

要使用蒙特卡洛采样计算积分，我们可以使用`skmonaco`库（也称为scikit-monaco）中的`mcquad`函数。它接受一个Python函数作为被积函数作为第一个参数；接受一个下限列表作为第二个参数；接受一个上限列表作为第三个参数。请注意，积分限的指定方式与SciPy的`integrate`模块中的`quad`函数不同。让我们首先导入`skmonaco`（scikit-monaco）模块。

```
In [80]: import skmonaco
```

模块导入后，我们可以使用`skmonaco.mcquad`函数执行蒙特卡洛积分。以下示例使用`nquad`计算了与前面示例相同的积分。

```
In [81]: %time val, err = skmonaco.mcquad(f, xl=np.zeros(5), xu=np.ones(5), npoints=100000)
CPU times: user 1.43 s, sys: 100 ms, total: 1.53 s
Wall time: 1.5 s
In [82]: val, err
Out[82]: (0.231322502809, 0.000475071311272)
```

虽然误差无法与`nquad`给出的结果相比，但计算时间要短得多。通过增加采样点数（我们可以使用`npoints`参数指定），可以提高结果的精度。然而，蒙特卡洛积分的收敛速度非常慢，最适合不需要高精度的情况。但是，蒙特卡洛积分的美妙之处在于其计算复杂度与积分数量无关。以下示例说明了这一点，它计算了一个十变量积分，其计算时间和误差水平与之前五变量积分的示例相当。

```
In [83]: %time val, err = skmonaco.mcquad(f, xl=np.zeros(10), xu=np.ones(10), npoints=100000)
CPU times: user 1.41 s, sys: 64.9 ms, total: 1.47 s
Wall time: 1.46 s
In [84]: val, err
Out[84]: (0.0540635928549, 0.000171155166006)
```

## 符号与任意精度积分

第3章介绍了SymPy如何使用`sympy.integrate`函数计算符号函数的定积分和不定积分。例如，要计算积分$\int_{-1}^{1} 2\sqrt{1-x^2}dx$，首先为$x$创建一个符号，并定义被积函数以及积分限$a = -1$和$b = 1$的表达式。

```
In [85]: x = sympy.symbols("x")
In [86]: f = 2 * sympy.sqrt(1-x**2)
In [87]: a, b = -1, 1
```

接下来，我们可以使用以下方式计算积分的闭式表达式。

```
In [88]: val_sym = sympy.integrate(f, (x, a, b))
In [89]: val_sym
Out[89]: π
```

对于此示例，SymPy可以找到积分的解析表达式$\pi$。如前所述，这种情况是例外，通常我们无法找到解析的闭式表达式。然后我们需要借助数值求积，例如使用SciPy的`integrate.quad`，正如本章前面所讨论的。然而，与SymPy紧密集成的`mpmath`库¹提供了使用任意精度计算的数值求积的替代实现。使用此库，我们可以将积分计算到任意精度，而不受浮点数限制的约束。当然，缺点是任意精度计算明显慢于浮点计算。但当我们需要的精度超过SciPy求积函数所能提供的精度时，这种多精度求积提供了一种解决方案。

例如，要将积分$\int_{-1}^{1} 2\sqrt{1-x^2}dx$计算到给定精度²，我们可以使用`mpmath.quad`函数，它接受一个Python函数作为被积函数作为第一个参数，接受积分限元组`(a, b)`作为第二个参数。要指定精度，请将变量`mpmath.mp.dps`设置为所需的有效小数位数。例如，如果我们需要75位有效小数，请设置如下。

```
In [90]: mpmath.mp.dps = 75
```

被积函数必须以Python函数的形式给出，该函数使用`mpmath`库中的数学函数来计算被积函数。从SymPy表达式，我们可以使用`sympy.lambdify`创建这样的函数，其中第三个参数为'mpmath'，表示我们想要一个`mpmath`兼容的函数。或者，

¹ 有关多精度（任意精度）数学库mpmath的更多信息，请参阅项目网页 http://mpmath.org。
² 这里，我特意选择一个具有已知解析值的积分，以便将多精度求积结果与已知精确值进行比较。

我们可以直接使用 SymPy 中 mpmath 模块的数学函数来实现一个 Python 函数，例如 `f_mpmath = lambda x: 2 * mpmath.sqrt(1 - x**2)`。不过，让我们使用 `sympy.lambdify` 来自动化这一步骤。

```python
In [91]: f_mpmath = sympy.lambdify(x, f, 'mpmath')
```

接下来，使用 `mpmath.quad` 计算积分并显示结果值。

```python
In [92]: val = mpmath.quad(f_mpmath, (a, b))
In [93]: sympy.sympify(val)
Out[93]: 3.14159265358979323846264338327950288419716939937510582097494459230781640629
```

为了验证数值计算结果在所需的小数位数（75位）上是精确的，我们将结果与已知的解析值（π）进行比较。误差确实非常小。

```python
In [94]: sympy.N(val_sym, mpmath.mp.dps+1) - val
Out[94]: 6.90893484407555570030908149024031965689280029154902510801896277613487344253e-77
```

这种精度水平无法通过 SciPy 的 integrate 模块中的 `quad` 函数实现，因为浮点数的精度限制了它。mpmath 库的 `quad` 函数也可以计算二重和三重积分。为此，我们只需向其传递一个接受多个变量作为参数的被积函数，并为每个积分变量传递包含积分限的元组。例如，要计算二重积分

$$\int_0^1 \int_0^1 \cos(x)\cos(y)e^{-x^2-y^2} dxdy$$

和三重积分

$$\int_0^1 \int_0^1 \int_0^1 \cos(x)\cos(y)\cos(z)e^{-x^2-y^2-z^2} dxdydz$$

到30位有效数字（此示例无法用 SymPy 进行符号求解），我们可以先为被积函数创建 SymPy 表达式，然后使用 `sympy.lambdify` 创建相应的 mpmath 表达式。

```python
In [95]: x, y, z = sympy.symbols("x, y, z")
In [96]: f2 = sympy.cos(x) * sympy.cos(y) * sympy.exp(-x**2 - y**2)
In [97]: f3 = sympy.cos(x) * sympy.cos(y) * sympy.cos(z) * sympy.exp(-x**2 - y**2 - z**2)
In [98]: f2_mpmath = sympy.lambdify((x, y), f2, 'mpmath')
In [99]: f3_mpmath = sympy.lambdify((x, y, z), f3, 'mpmath')
```

然后可以通过设置 `mpmath.mp.dps` 并调用 `mpmath.quad` 来计算积分到所需的精度。

```python
In [100]: mpmath.mp.dps = 30
In [101]: mpmath.quad(f2_mpmath, (0, 1), (0, 1))
Out[101]: mpf('0.430564794306099099242308990195783')
In [102]: res = mpmath.quad(f3_mpmath, (0, 1), (0, 1), (0, 1))
In [103]: sympy.sympify(res)
Out[103]: 0.282525579518426896867622772405
```

同样，这提供了超越 `scipy.integrate.quad` 能力的精度水平，但这种额外的精度伴随着计算成本的显著增加。请注意，`mpmath.quad` 返回的对象类型是多精度浮点数（mpf）。可以使用 `sympy.sympify` 将其转换为 SymPy 类型。

## 线积分

SymPy 也可以使用 `line_integral` 函数计算形如 $\int_C f(x, y)ds$ 的线积分，其中 $C$ 是 $x-y$ 平面中的一条曲线。该函数接受被积函数（作为 SymPy 表达式）作为第一个参数，一个 `sympy.Curve` 实例作为第二个参数，以及一个积分变量列表作为第三个参数。线积分的路径由 `Curve` 实例指定，该实例描述了一条参数化曲线，其中 $x$ 和 $y$ 坐标由独立参数 $t$ 的函数给出。我们可以使用以下代码创建一个描述沿单位圆路径的 Curve 实例。

```python
In [104]: t, x, y = sympy.symbols("t, x, y")
In [105]: C = sympy.Curve([sympy.cos(t), sympy.sin(t)], (t, 0, 2 * sympy.pi))
```

一旦指定了积分路径，我们就可以使用 `line_integral` 轻松计算给定被积函数的相应线积分。例如，对于被积函数 $f(x, y) = 1$，结果是单位圆的周长。

```python
In [106]: sympy.line_integrate(1, C, [x, y])
Out[106]: 2π
```

对于非平凡的被积函数，结果就不那么明显了，例如下面的例子，它计算被积函数为 $f(x, y) = x^2y^2$ 的线积分。

```python
In [107]: sympy.line_integrate(x**2 * y**2, C, [x, y])
Out[107]: π/4
```

## 积分变换

本章讨论的积分的最后一个应用是积分变换。积分变换是一种以函数作为输入并输出另一个函数的过程。当积分变换可以符号计算时，它们最为有用，这里我们探讨两个可以使用 SymPy 执行的积分变换示例：拉普拉斯变换和傅里叶变换。这两种变换有无数应用，但其基本动机是将问题转化为更容易处理的形式。例如，可以使用拉普拉斯变换将微分方程转化为代数方程，或者使用傅里叶变换将问题从时域转换到频域。

通常，函数 $f(t)$ 的积分变换可以写为

$$T_f(u) = \int_{t_1}^{t_2} K(t, u) f(t) \mathrm{d}t,$$

其中 $T_f(u)$ 是变换后的函数。核 $K(t, u)$ 和积分限的选择决定了积分变换的类型。

积分变换的逆变换由下式给出

$$f(u) = \int_{u_1}^{u_2} K^{-1}(u, t) T_f(u) \mathrm{d}u,$$

其中 $K^{-1}(u, t)$ 是逆变换的核。SymPy 提供了多种类型积分变换的函数。

让我们关注拉普拉斯变换

$$L_f(s) = \int_0^\infty e^{-st} f(t) \mathrm{d}t,$$

及其逆变换

$$f(t) = \frac{1}{2\pi i} \int_{c-i\infty}^{c+i\infty} e^{st} L_f(s) \mathrm{d}s.$$

再关注傅里叶变换

$$F_f(\omega) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^\infty e^{-i\omega t} f(t) \mathrm{d}t,$$

及其逆变换

$$f(t) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^\infty e^{i\omega t} F_f(\omega) d\omega.$$

使用 SymPy，我们可以分别使用 `sympy.laplace_transform` 和 `sympy.fourier_transform` 执行这些变换，相应的逆变换可以使用 `sympy.inverse_laplace_transform` 和 `sympy.inverse_fourier_transform` 计算。这些函数接受要变换的函数的 SymPy 表达式作为第一个参数，要变换的表达式的独立变量的符号作为第二个参数（例如 $t$）。作为第三个参数，它们接受变换变量的符号（例如 $s$）。例如，要计算函数 $f(t) = \sin(at)$ 的拉普拉斯变换，我们首先为变量 $a$、$t$ 和 $s$ 定义 SymPy 符号，并为 $f(t)$ 函数定义一个 SymPy 表达式。

```python
In [108]: s = sympy.symbols("s")
In [109]: a, t = sympy.symbols("a, t", positive=True)
In [110]: f = sympy.sin(a*t)
```

一旦我们有了变量和函数的 SymPy 对象，我们就可以调用 `laplace_transform` 函数来计算拉普拉斯变换。

```python
In [111]: sympy.laplace_transform(f, t, s)
Out[111]: $(\frac{a}{a^2 + s^2}, -\infty, 0 < \Re s)$
```

默认情况下，`laplace_transform` 函数返回一个元组，其中包含结果变换；变换收敛条件中的值 $A$（形式为 $A < \Re s$），以及变换定义良好所需的附加条件。这些条件通常取决于创建符号时指定的约束。例如，创建符号 $a$ 和 $t$ 时使用了 `positive=True` 来表示它们代表正实数。通常，我们只对变换本身感兴趣，这时我们可以使用 `noconds=True` 关键字参数来抑制返回结果中的条件。

```python
In [112]: F = sympy.laplace_transform(f, t, s, noconds=True)
In [113]: F
Out[113]: $\frac{a}{a^2 + s^2}$
```

逆变换的使用方式类似，只是我们需要交换符号 $s$ 和 $t$ 的角色。拉普拉斯变换是唯一的双射映射，因此如果我们计算先前计算的拉普拉斯变换的逆拉普拉斯变换，我们期望恢复原始函数。

```python
In [114]: sympy.inverse_laplace_transform(F, s, t, noconds=True)
Out[114]: $\sin(at)$
```

SymPy 可以计算许多初等数学函数及其组合的变换。在使用拉普拉斯变换手动解决问题时，通常会在参考表中查找具有已知拉普拉斯变换的匹配函数。使用 SymPy，这个过程可以在许多（但不是所有）情况下方便地自动化。以下示例展示了一些在拉普拉斯变换表中常见的著名函数的额外示例。多项式具有简单的拉普拉斯变换。

```python
In [115]: [sympy.laplace_transform(f, t, s, noconds=True) for f in [t, t**2, t**3, t**4]]
Out[115]: $[\frac{1}{s^2}, \frac{2}{s^3}, \frac{6}{s^4}, \frac{24}{s^5}]$
```

我们也可以计算具有任意整数指数的通用结果。

```python
In [116]: n = sympy.symbols("n", integer=True, positive=True)
In [117]: sympy.laplace_transform(t**n, t, s, noconds=True)
Out[117]: $\frac{\Gamma(n+1)}{s^{n+1}}$
```

复合表达式的拉普拉斯变换也可以计算，如以下示例所示，它计算函数 $f(t) = (1 - at)e^{-at}$ 的变换。

```python
In [118]: sympy.laplace_transform((1 - a*t) * sympy.exp(-a*t), t, s, noconds=True)
Out[118]: $\frac{s}{(a+s)^2}$
```

拉普拉斯变换的主要应用是求解微分方程，其中变换可用于将微分方程转化为纯代数形式，然后求解并通过应用逆拉普拉斯变换转换回原始域。第9章提供了该方法的具体示例。傅里叶变换也可用于相同目的。

傅里叶变换函数 `fourier_transform` 及其逆函数 `inverse_fourier_transform` 的使用方式与拉普拉斯变换函数非常相似。例如，要计算函数 $f(t) = e^{-at}$ 的傅里叶变换，我们首先为变量 $a$、$t$ 和 $\omega$ 定义 SymPy 符号，以及 $f(t)$ 函数，然后通过调用 `sympy.fourier_transform` 函数计算傅里叶变换。

In [119]: a, t, w = sympy.symbols("a, t, omega")
In [120]: f = sympy.exp(-a*t**2)
In [121]: F = sympy.fourier_transform(f, t, w)
In [122]: F
Out[122]: $\sqrt{\pi / a} e^{-\pi^2 \omega^2 / a}$

正如预期的那样，对 F 进行逆变换计算可以恢复原始函数。

In [123]: sympy.inverse_fourier_transform(F, w, t)
Out[123]: $e^{-at^2}$

SymPy 可以用于符号化计算各种傅里叶变换，它是在频域中求解含时方程的宝贵工具。遗憾的是，SymPy 目前还不能很好地处理涉及狄拉克δ函数的变换，无论是原始变换还是结果变换。这目前限制了它在许多结果方程包含单频分量的应用中的可用性。

## 总结

积分是数学分析的基本工具之一。数值积分，或积分的数值计算，在许多科学领域都有重要应用，因为实践中出现的积分通常无法解析计算并表示为封闭形式表达式。因此，它们的计算需要数值技术。本章回顾了数值积分的基本技术和方法，并介绍了 SciPy `integrate` 模块中可用于实际计算积分的相应函数。当被积函数以可在任意点求值的函数形式给出时，我们通常更倾向于使用高斯积分法则。

另一方面，当被积函数定义为表格数据时，可以使用更直接的牛顿-科特斯积分法则。我们还研究了符号积分和任意精度积分，它们可以补充浮点积分，用于可以符号化计算的特定积分或需要额外精度的情况。与往常一样，一个好的起点是符号化分析问题，如果某个特定积分可以通过找到其原函数来符号化求解，那通常是最理想的结果。当符号积分失败时，我们必须诉诸数值积分，这应该首先使用基于浮点的实现进行探索，例如 SciPy `integrate` 模块提供的那些。如果需要更高的精度，我们可以回退到任意精度积分。符号积分的另一个应用是积分变换，它可以用于在不同域之间转换问题，例如微分方程。本章简要介绍了如何使用 SymPy 符号化地进行拉普拉斯变换和傅里叶变换。下一章将继续探讨如何利用这些变换来求解某些类型的微分方程。

## 延伸阅读

数值积分在许多数值计算入门教材中都有讨论，例如 M. T. Heath 的 *Scientific Computing: An Introductory Survey*（McGraw-Hill, 2002）和 J. Stoer 等人的 *Introduction to Numerical Analysis*（Springer, 1992）。积分方法和实现在 W. H. Press 的 *Numerical Recipes in C*（Cambridge University Press, 2002）中有讨论。关于积分变换的理论，例如傅里叶变换和拉普拉斯变换，请参阅 G. B. Folland 的 *Fourier Analysis and Its Applications*（American Mathematical Society, 1992）。

# 第 9 章

## 常微分方程

未知量是函数而非变量，并且涉及未知函数导数的方程，被称为微分方程。*常*微分方程是一种特殊情况，其中未知函数只有一个独立变量，导数是关于该变量出现的。另一方面，如果方程中出现多个变量的导数，则称为*偏*微分方程，这是第 11 章的主题。本章重点讨论常微分方程（ODEs），并探讨求解这类方程的符号和数值方法。常微分方程的解析封闭形式解通常不存在。但对于某些特殊类型的常微分方程，存在解析解，在这些情况下，我们有机会使用符号方法找到解。如果失败，我们必须像往常一样诉诸数值技术。

常微分方程在科学、工程以及许多其他领域无处不在，例如它们出现在动力系统的研究中。常微分方程的一个典型例子是描述一个过程时间演化的方程，其中变化率（导数）可以与该过程的其他属性相关联。为了了解给定某个初始状态后过程如何随时间演化，我们必须求解或积分描述该过程的常微分方程。常微分方程应用的例子包括物理学中的机械运动定律、化学和生物学中的分子反应以及生态学中的种群建模等。

本章探讨求解常微分方程问题的符号和数值方法。SymPy 模块用于符号方法；常微分方程的数值积分使用 SciPy 的 `integrate` 模块中的函数。

## 导入模块

这里，NumPy 和 Matplotlib 库用于基本的数值和绘图目的，而求解常微分方程则需要 SymPy 库和 SciPy 的 `integrate` 模块。与往常一样，我们假设这些模块按以下方式导入。

```
In [1]: import numpy as np
In [2]: import matplotlib.pyplot as plt
In [3]: from scipy import integrate
In [4]: import sympy
```

为了获得 SymPy 的美观输出，我们需要初始化其打印系统。

```
In [5]: sympy.init_printing()
```

## 常微分方程

常微分方程的最简单形式是 $\frac{dy(x)}{dx} = f(x, y(x))$，其中 $y(x)$ 是未知函数，$f(x, y(x))$ 是已知的。它是一个微分方程，因为出现了未知函数 $y(x)$ 的导数。方程中只出现一阶导数，这是一阶常微分方程的一个例子。更一般地，我们可以将 $n$ 阶常微分方程写成*显式*形式 $\frac{d^n y}{dx^n} = f\left(x, y, \frac{dy}{dx}, \dots, \frac{d^{n-1}y}{dx^{n-1}}\right)$ 或*隐式*形式 $F\left(x, y, \frac{dy}{dx}, \dots, \frac{d^n y}{dx^n}\right) = 0$，其中 $f$ 和 $F$ 是已知函数。

一阶常微分方程的一个例子是牛顿冷却定律 $\frac{dT(t)}{dt} = -k(T(t) - T_a)$，它描述了在温度为 $T_a$ 的环境中物体的温度 $T(t)$。这个常微分方程的解是 $T(t) = T_0 + (T_0 - T_a)e^{-kt}$，其中 $T_0$ 是物体的初始温度。二阶常微分方程的一个例子是牛顿第二运动定律 $F = ma$，或者更明确地写为 $F(x(t)) = m \frac{d^2 x(t)}{dt^2}$。这个方程描述了质量为 $m$ 的物体在受到位置相关的力 $F(x(t))$ 作用时的位置 $x(t)$。为了完全确定这个常微分方程的解，除了找到其通解外，我们还必须给出物体的初始位置和速度。类似地，$n$ 阶常微分方程的通解有 $n$ 个自由参数，我们需要指定它们，例如作为未知函数及其 $n-1$ 阶导数的初始条件。

常微分方程总可以重写为一阶常微分方程组。具体来说，显式形式的 $n$ 阶常微分方程 $\frac{d^n y}{dx^n} = g\left(x, y, \frac{dy}{dx}, \dots, \frac{d^{n-1}y}{dx^{n-1}}\right)$ 可以通过引入 $n$ 个新函数 $y_1 = y, y_2 = \frac{dy}{dx}, \dots, y_n = \frac{d^{n-1}y}{dx^{n-1}}$ 写成*标准形式*。这给出以下一阶常微分方程组：

$$
\frac{d}{dx} \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_{n-1} \\ y_n \end{bmatrix} = \begin{bmatrix} y_2 \\ y_3 \\ \vdots \\ y_n \\ g(x, y_1, \dots, y_n) \end{bmatrix},
$$

它也可以写成更紧凑的向量形式：$\frac{d}{dx} \mathbf{y}(x) = f(x, \mathbf{y}(x))$。这种规范形式对于常微分方程的数值求解特别有用，通常求解常微分方程的数值方法将 $f = (f_1, f_2, \dots, f_n)$ 函数（在当前情况下是 $f = (y_2, y_3, \dots, g)$）作为指定常微分方程的输入。例如，牛顿第二运动定律的二阶常微分方程 $F(x) = m \frac{d^2 x}{dt^2}$ 可以使用 $\mathbf{y} = \left[y_1 = x, y_2 = \frac{dx}{dt}\right]^T$ 写成标准形式，得到 $\frac{d}{dt} \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} = \begin{bmatrix} y_2 \\ F(y_1)/m \end{bmatrix}$。

如果 $f_1, f_2, \dots, f_n$ 函数都是线性的，那么相应的常微分方程组可以写成简单形式 $\frac{d\mathbf{y}(\mathbf{x})}{dx} = A(x)\mathbf{y}(x) + \mathbf{r}(x)$，其中 $A(x)$ 是一个 $n \times n$ 矩阵，$\mathbf{r}(x)$ 是一个仅依赖于 $x$ 的 $n$ 维向量。在这种形式中，$\frac{dT(t)}{dt} = -k(T(t) - T_a)$ 的 $\mathbf{r}(x)$ 被称为*源项*，而线性如果 $r(x) = 0$，则系统被称为*齐次*的，否则为*非齐次*的。线性常微分方程是一个重要的特例，可以通过例如 $A(x)$ 的特征值分解来求解。同样，对于 $f(x, y(x))$ 函数的某些特性和形式，可能存在已知的解法和求解相应常微分方程问题的特殊方法。但对于任意的 $f(x, y(x))$，除了近似数值方法外，没有通用的求解方法。

除了 $f(x, y(x))$ 函数的特性外，常微分方程的边界条件也影响着该问题的可解性，以及可用的数值方法。边界条件用于确定解中出现的积分常数的值。常微分方程问题主要有两种边界条件：*初值条件*和*边值条件*。对于初值问题，函数及其导数在起始点的值是给定的，问题是从这个起始点出发，沿着自变量（例如表示时间或位置）向前演化函数。对于边值问题，未知函数或其导数在固定点的值是给定的。这些固定点通常是所关注区域的端点。本章主要关注初值问题，适用于边值问题的方法将在关于偏微分方程的第10章中讨论。

### 常微分方程的符号解

SymPy 提供了一个通用的常微分方程求解器 `sympy.dsolve`，它可以找到许多基本常微分方程的解析解。`sympy.dsolve` 函数会尝试自动分类给定的常微分方程，并可能尝试多种技术来找到其解。也可以向 `dsolve` 函数提供提示，引导它选择最合适的求解方法。虽然 `dsolve` 可以用于符号求解许多简单的常微分方程，如下所示，但值得记住的是，大多数常微分方程无法解析求解。可以期望找到符号解的典型常微分方程例子是一阶或二阶常微分方程，或者只有少数未知函数的一阶线性常微分方程组。如果常微分方程具有特殊的对称性或性质，例如可分离变量、具有常系数，或者处于已知解析解存在的特殊形式，也会大有帮助。虽然这些类型的常微分方程是例外和特例，但它们有许多重要的应用。对于这些情况，SymPy 的 `dsolve` 可以成为传统解析方法的非常有用的补充。本节探讨使用 SymPy 及其 `dsolve` 函数来求解简单但常见的常微分方程。

为了说明使用 SymPy 求解常微分方程的方法，让我们从一个简单的问题开始，逐步研究更复杂的情况。第一个例子是牛顿冷却定律的简单一阶常微分方程，$\frac{dT(t)}{dt} = -k(T(t) - T_a)$，初始值为 $T(0) = T_0$。要使用 SymPy 解决这个问题，我们首先需要为变量 $t$、$k$、$T_0$ 和 $T_a$ 定义符号，并且为了表示未知函数 $T(t)$，我们可以使用一个 `sympy.Function` 对象。

```
In [6]: t, k, T0, Ta = sympy.symbols("t, k, T_0, T_a")
In [7]: T = sympy.Function("T")
```

接下来，我们可以非常自然地定义常微分方程，只需为方程 $\frac{dT(t)}{dt} + k(T(t) - T_a) = 0$ 的左侧创建一个 SymPy 表达式。这里，为了表示 $T(t)$ 函数，我们现在可以使用 SymPy 函数对象 `T`。将符号 `t` 应用于它，使用函数调用语法 `T(t)`，会得到一个已应用的函数对象，我们可以使用 `sympy.diff` 或 `T(t)` 表达式上的 `diff` 方法对其求导。

```
In [8]: ode = T(t).diff(t) + k*(T(t) - Ta)
In [9]: sympy.Eq(ode)
Out[9]: $k(-T_a + T(t)) + \frac{dT(t)}{dt} = 0$
```

这里 `sympy.Eq` 用于显示方程，包括等号和右侧为零。给定这个常微分方程的表示，我们可以直接将其传递给 `sympy.dsolve`，它会尝试自动找到该常微分方程的通解。

```
In [10]: ode_sol = sympy.dsolve(ode)
In [11]: ode_sol
Out[11]: T(t) = C_1 e^{-kt} + T_a
```

对于这个常微分方程问题，`sympy.dsolve` 函数确实找到了通解，其中包含一个未知的积分常数 $C_1$，我们需要根据问题的初始条件来确定它。`sympy.dsolve` 的返回值是 `sympy.Eq` 的一个实例，它是等式的符号表示。它具有 `lhs` 和 `rhs` 属性，用于访问等式对象的左侧和右侧。

```
In [12]: ode_sol.lhs
Out[12]: T(t)
In [13]: ode_sol.rhs
Out[13]: C_1 e^{-kt} + T_a
```

一旦找到通解，我们需要使用初始条件来确定尚未确定的积分常数的值。这里，初始条件是 $T(0) = T_0$。为此，我们首先创建一个描述初始条件的字典 `ics = {T(0): T0}`，我们可以使用 SymPy 的 `subs` 方法将其应用于常微分方程的解。这会产生一个关于未知积分常数 $C_1$ 的方程。

```
In [14]: ics = {T(0): T0}
In [15]: ics
Out[15]: {T(0): T_0}
In [16]: C_eq = ode_sol.subs(t, 0).subs(ics)
In [17]: C_eq
Out[17]: T_0 = C_1 + T_a
```

在当前例子中，$C_1$ 的方程很简单，但为了通用性，让我们使用 `sympy.solve` 来求解它。结果是一个解列表（在这种情况下只有一个解）。我们可以将 $C_1$ 的解代入常微分方程问题的通解中，以获得对应于给定初始条件的解。

```
In [18]: C_sol = sympy.solve(C_eq)
In [19]: C_sol
Out[19]: [{C_1: T_0 - T_a}]
In [20]: ode_sol.subs(C_sol[0])
Out[20]: T(t) = T_a + (T_0 - T_a)e^{-kt}
```

这些步骤符号求解了常微分方程问题，并得到了解 $T(t) = T_a + (T_0 - T_a)e^{-kt}$。这个过程涉及的步骤很直接，但应用初始条件和求解未确定的积分常数可能有点繁琐，值得将这些步骤收集到一个可重用的函数中。以下函数 `apply_ics` 是一个基本实现，将这些步骤推广到任意阶的微分方程。

```
In [21]: def apply_ics(sol, ics, x, known_params):
    ...: """
    ...:     将初始条件（ics）应用于具有独立变量 x 的常微分方程的解。
    ...:     初始条件以字典形式给出，如 ics = {y(0): y0, y(x).diff(x).subs(x, 0): yp0, ...}。
    ...:     未确定的积分常数 C1, C2, ... 从常微分方程解的自由符号中提取，
    ...:     排除 known_params 列表中的符号。
    ...:     """
    ...:     free_params = sol.free_symbols - set(known_params)
    ...:     eqs = [(sol.lhs - sol.rhs).diff(x, n).subs(x, 0).subs(ics)
    ...:            for n in range(len(ics))]
    ...:     sol_params = sympy.solve(eqs, free_params)
    ...:     return sol.subs(sol_params)
```

有了这个函数，给定同一个常微分方程的通解，我们可以更方便地找出满足一组初始条件的特解。对于前面的例子，我们得到以下结果。

```
In [22]: ode_sol
Out[22]: T(t) = C_1 e^{-kt} + T_a
In [23]: apply_ics(ode_sol, ics, t, [k, Ta])
Out[23]: T(t) = T_a + (T_0 - T_a)e^{-kt}
```

我们看过的例子几乎是平凡的，但同样的方法可以用于处理任何常微分方程问题，尽管不能保证一定能找到解。作为一个稍微复杂一点的问题的例子，考虑阻尼谐振子的常微分方程，这是一个二阶常微分方程，形式为 $\frac{d^2x(t)}{dt^2} + 2\gamma\omega_0 \frac{dx(t)}{dt} + \omega_0^2 x(t) = 0$，其中 $x(t)$ 是振子在时间 $t$ 的位置，$\omega_0$ 是无阻尼情况下的频率，$\gamma$ 是阻尼比。我们首先定义所需的符号，构建常微分方程，然后通过调用 `sympy.dsolve` 让 SymPy 找到通解。

```
In [24]: t, omega0, gamma = sympy.symbols("t, omega_0, gamma", positive=True)
In [25]: x = sympy.Function("x")
In [26]: ode = x(t).diff(t, 2) + 2*gamma*omega0 * x(t).diff(t) + omega0**2 * x(t)
In [27]: sympy.Eq(ode)
Out[27]: \frac{d^2x(t)}{dt^2} + 2\gamma\omega_0 \frac{dx(t)}{dt} + \omega_0^2 x(t) = 0
In [28]: ode_sol = sympy.dsolve(ode)
In [29]: ode_sol
Out[29]: x(t) = C_1 e^{\omega_0 t (-\gamma - \sqrt{\gamma^2 - 1})} + C_2 e^{\omega_0 t (-\gamma + \sqrt{\gamma^2 - 1})}
```

由于这是一个二阶常微分方程，通解有两个未确定的积分常数。

我们需要指定位置 $x(0)$ 和速度 $\left.\frac{dx(t)}{dt}\right|_{t=0}$ 的初始条件，以找出该常微分方程的特解。为此，创建一个包含这些初始条件的字典，并使用 `apply_ics` 将其应用于通解。

```
In [30]: ics = {x(0): 1, x(t).diff(t).subs(t, 0): 0}
In [31]: ics
```

## 第9章 ■ 常微分方程

```
Out[31]: {x(0): 1, dx(t)/dt|_{t=0}: 0}
```

```
In [32]: x_t_sol = apply_ics(ode_sol, ics, t, [omega0, gamma])
In [33]: x_t_sol
```

```
Out[33]: x(t) = (-gamma/(2*sqrt(gamma^2-1)) + 1/2) * e^(omega0*t*(-gamma+sqrt(gamma^2-1))) + (gamma/(2*sqrt(gamma^2-1)) + 1/2) * e^(omega0*t*(-gamma-sqrt(gamma^2-1)))
```

这是振荡器动力学在任意 t、ω₀ 和 γ 值下的解，其中我使用了初始条件 x(0) = 1 和 dx(t)/dt|_{t=0} = 0。然而，将 γ = 1（对应于临界阻尼）直接代入此表达式会导致除零错误。对于这个特定的 γ 值，我们必须小心计算 γ → 1 时的极限。

```
In [34]: x_t_critical = sympy.limit(x_t_sol.rhs, gamma, 1)
In [35]: x_t_critical
```

```
Out[35]: (omega0*t + 1) / e^(omega0*t)
```

最后，绘制 ω₀ = 2π 和一系列不同阻尼比 γ 值的解。

```
In [36]: fig, ax = plt.subplots(figsize=(8, 4))
...: tt = np.linspace(0, 3, 250)
...: w0 = 2 * sympy.pi
...: for g in [0.1, 0.5, 1, 2.0, 5.0]:
...:     if g == 1:
...:         x_t_expr = x_t_critical.subs({omega0: w0})
...:     else:
...:         x_t_expr = x_t_sol.rhs.subs({omega0: w0, gamma: g})
...:     x_t = sympy.lambdify(t, x_t_expr, 'numpy')
...:     ax.plot(tt, x_t(tt).real, label=r"$\gamma = %.1f$" % g)
...: ax.set_xlabel(r"$t$", fontsize=18)
...: ax.set_ylabel(r"$x(t)$", fontsize=18)
...: ax.legend()
```

阻尼谐振子的常微分方程解如图9-1所示。对于 γ < 1，振荡器处于欠阻尼状态，我们看到振荡解。对于 γ > 1，振荡器处于过阻尼状态，解单调衰减。这两种行为之间的转变发生在临界阻尼比 γ = 1 时。

![](img/c21a613daf57e966c53c70908dccca0c_227_0.png)

**图9-1.** *阻尼谐振子在一系列阻尼比下的常微分方程解*

我们目前看到的两个常微分方程示例都可以通过解析方法精确求解，但情况远非总是如此。即使是许多一阶常微分方程也无法用初等函数精确求解。例如，考虑 $\frac{dy(x)}{dx} = x + y(x)^2$，这是一个没有任何闭式解的常微分方程示例。如果我们尝试使用 `sympy.dsolve` 求解此方程，我们会得到一个幂级数形式的近似解（使用 `hint` 关键字参数，值为 `'1st_power_series'`）。

```
python
In [37]: x = sympy.symbols("x")
In [38]: y = sympy.Function("y")
In [39]: f = y(x)**2 + x
In [40]: sympy.Eq(y(x).diff(x), f)
Out[40]: dy(x)/dx = x + y(x)^2
In [41]: sympy.dsolve(y(x).diff(x) - f, hint='1st_power_series')
Out[41]: y(x) = C_1 + C_1 x + 1/2 (2 C_1 + 1) x^2 + 7 C_1/6 x^3 + C_1/12 (C_1 + 5) x^4 + 1/60 (C_1^2 (C_1 + 45) + 20 C_1 + 3) x^5 + O(x^6)
```

对于许多其他类型的方程，SymPy 根本无法产生任何解。例如，如果我们尝试求解二阶常微分方程 $\frac{d^2 y(x)}{dx^2} = x + y(x)^2$，我们会得到以下错误消息。

```
python
In [42]: sympy.Eq(y(x).diff(x, x), f)
Out[42]: d^2 y(x)/dx^2 = x + y(x)^2
In [43]: sympy.dsolve(y(x).diff(x, x) - f)
------------------------------------------------------------
...
NotImplementedError: solve: Cannot solve -x - y(x)**2 + Derivative(y(x), x, x)
```

这种结果可能意味着该常微分方程没有解析解，或者同样可能的是，SymPy 无法处理它。

`dsolve` 函数接受许多可选参数，通过提示应该使用哪些方法来解决当前的常微分方程问题来引导求解器，通常会产生不同的结果。有关可用选项的更多信息，请参阅 `sympy.dsolve` 的文档字符串。

### 方向场

*方向场图*是一种简单但有用的技术，用于可视化任意一阶常微分方程的可能解。它由短线组成，这些短线显示了 $x-y$ 平面上网格点处未知函数的斜率。该图可以轻松生成，因为 $y(x)$ 在 $x-y$ 平面任意点的斜率由常微分方程的定义给出：$\frac{dy(x)}{dx} = f(x, y(x))$。也就是说，我们只需要遍历感兴趣坐标网格上的 $x$ 和 $y$ 值，并计算 $f(x, y(x))$，即可知道 $y(x)$ 在该点的斜率。方向场图很有用，因为与方向场图中斜率线（在每一点）相切的平滑连续曲线是常微分方程的可能解。

以下函数 `plot_direction_field` 为一阶常微分方程生成方向场图，给定自变量 $x$、未知函数 $y(x)$ 和右侧函数 $f(x, y(x))$。它还接受 $x$ 和 $y$ 轴的可选范围（分别为 `x_lim` 和 `y_lim`）以及一个可选的 Matplotlib 轴实例用于绘制图形。

```
def plot_direction_field(
    x, y_x, f_xy, x_lim=(-5, 5), y_lim=(-5, 5), ax=None):
    f_np = sympy.lambdify((x, y_x), f_xy, 'numpy')
    x_vec = np.linspace(x_lim[0], x_lim[1], 20)
    y_vec = np.linspace(y_lim[0], y_lim[1], 20)

    if ax is None:
        _, ax = plt.subplots(figsize=(4, 4))

    dx = x_vec[1] - x_vec[0]
    dy = y_vec[1] - y_vec[0]

    for m, xx in enumerate(x_vec):
        for n, yy in enumerate(y_vec):
            Dy = f_np(xx, yy) * dx
            Dx = 0.8 * dx**2 / np.sqrt(dx**2 + Dy**2)
            Dy = 0.8 * Dy*dy / np.sqrt(dx**2 + Dy**2)
            ax.plot([xx - Dx/2, xx + Dx/2],
                    [yy - Dy/2, yy + Dy/2], 'b', lw=0.5)
    ax.axis('tight')
    ax.set_title(r"$%s$" %
                 (sympy.latex(sympy.Eq(y(x).diff(x), f_xy))),
                 fontsize=18)
    return ax
```

使用此函数，我们可以为形如 $\frac{dy(x)}{dx} = f(x, y(x))$ 的常微分方程生成方向场图。例如，以下代码为 $f(x, y(x)) = y(x)^2 + x$、$f(x, y(x)) = -x/y(x)$ 和 $f(x, y(x)) = y(x)^2/x$ 生成方向场图。结果如图9-2所示。

```
In [45]: x = sympy.symbols("x")
In [46]: y = sympy.Function("y")
In [47]: fig, axes = plt.subplots(1, 3, figsize=(12, 4))
    ...: plot_direction_field(x, y(x), y(x)**2 + x, ax=axes[0])
    ...: plot_direction_field(x, y(x), -x / y(x), ax=axes[1])
    ...: plot_direction_field(x, y(x), y(x)**2 / x, ax=axes[2])
```

![](img/c21a613daf57e966c53c70908dccca0c_229_0.png)

图9-2中的方向线暗示了作为相应常微分方程解的曲线的行为方式，方向场图是可视化无法解析求解的常微分方程解的宝贵工具。为了说明这一点，再次考虑常微分方程 $\frac{dy(x)}{dx} = x + y(x)^2$，初始条件为 $y(0) = 0$，我们之前看到它可以作为近似幂级数不精确地求解。像之前一样，我们通过定义符号 $x$ 和 $y(x)$ 函数来再次解决这个问题，然后我们用它们来构建和显示常微分方程。

```
In [48]: x = sympy.symbols("x")
In [49]: y = sympy.Function("y")
In [50]: f = y(x)**2 + x
In [51]: sympy.Eq(y(x).diff(x), f)
Out[51]: $\frac{dy(x)}{dx} = x + y(x)^2$
```

我们希望找到满足初始条件的特定幂级数解。对于这个问题，我们可以使用 `dsolve` 函数的 `ics` 关键字参数直接指定初始条件¹。

```
In [52]: ics = {y(0): 0}
In [53]: ode_sol = sympy.dsolve(y(x).diff(x)-f, ics=ics, hint='1st_power_series')
In [54]: ode_sol
Out[54]: y(x) = x²/2 + x⁵/20 + O(x⁶)
```

将解与常微分方程的方向场一起绘制，是快速直观地了解幂级数近似有效范围的一种方法。以下代码绘制了近似解和方向场（见图9-3，左图）。通过使用从前一个幂级数解中获取的、在 x 值递增处的初始条件反复求解常微分方程，还可以获得具有扩展有效范围的解（见图9-3，右图）。

```
In [55]: fig, axes = plt.subplots(1, 2, figsize=(8, 4))
...: # 左图
...: plot_direction_field(x, y(x), f, ax=axes[0])
...: x_vec = np.linspace(-3, 3, 100)
...: axes[0].plot(x_vec,
...:              sympy.lambdify(x, ode_sol.rhs.removeO())(x_vec), 'b', lw=2)
...: axes[0].set_ylim(-5, 5)
...:
...: # 右图
...: plot_direction_field(x, y(x), f, ax=axes[1])
...: x_vec = np.linspace(-1, 1, 100)
...: axes[1].plot(x_vec,
...:              sympy.lambdify(x, ode_sol.rhs.removeO())(x_vec), 'b', lw=2)
...: # 使用更新的初始条件迭代求解常微分方程
...: ode_sol_m = ode_sol_p = ode_sol
...: dx = 0.125
...: # 正 x
...: for x0 in np.arange(1, 2., dx):
...:     x_vec = np.linspace(x0, x0 + dx, 100)
...:     ics = {y(x0): ode_sol_p.rhs.removeO().subs(x, x0)}
...:     ode_sol_p = sympy.dsolve(
...:         y(x).diff(x) - f, ics=ics, n=6, hint='1st_power_series')
...:     axes[1].plot(
...:         x_vec, sympy.lambdify(x, ode_sol_p.rhs.removeO())(x_vec),
...:         'r', lw=2)
...: # 负 x
...: for x0 in np.arange(-1, -5, -dx):
...:     x_vec = np.linspace(x0, x0 - dx, 100)
```

> ¹在当前版本的 SymPy 中，`ics` 关键字参数仅被 `dsolve` 中的幂级数求解器识别。其他类型常微分方程的求解器会忽略 `ics` 参数；因此需要使用本章前面定义和使用的 `apply_ics` 函数。为了引导 `dsolve` 使用幂级数方法，我们可以使用 `hint='1st_power_series'` 参数。

### 使用拉普拉斯变换求解常微分方程

除了使用 SymPy 的“黑箱”求解器 `dsolve` 进行符号化求解常微分方程外，另一种方法是利用 SymPy 的符号计算能力，辅助进行更手动化的求解。一种可用于求解特定常微分方程问题的技术是对常微分方程进行拉普拉斯变换，对于许多问题，这会得到一个更易求解的代数方程。然后，可以通过逆拉普拉斯变换将该代数方程的解转换回原始域，从而得到原问题的解。这种方法的关键在于，函数导数的拉普拉斯变换是函数自身拉普拉斯变换的代数表达式：L[y(t)] = sL[y(t)] - y(0)。然而，尽管 SymPy 擅长对许多类型的初等函数进行拉普拉斯变换，但它并不知道如何变换未知函数的导数。但定义一个执行此任务的函数可以轻松弥补这一缺陷。

例如，考虑以下受驱谐振子的微分方程。

$$\frac{d^2}{dt^2}y(t) + 2\frac{d}{dt}y(t) + 10y(t) = 2\sin 3t$$

要处理这个常微分方程，首先为自变量 $t$ 和函数 $y(t)$ 创建 SymPy 符号，然后使用它们构建常微分方程的符号表达式。

```
In [56]: t = sympy.symbols("t", positive=True)
In [57]: y = sympy.Function("y")
In [58]: ode = y(t).diff(t, 2) + 2 * y(t).diff(t) + 10 * y(t) - 2 * sympy.sin(3*t)
In [59]: sympy.Eq(ode)
```

Out[59]: $10y(t) - 2\sin(3t) + 2\frac{d}{dt}y(t) + \frac{d^2}{dt^2}y(t) = 0$

对该常微分方程进行拉普拉斯变换应该会得到一个代数方程。要使用 SymPy 及其函数 `sympy.laplace_transform` 来实现这一方法，我们首先需要创建一个符号 $s$，用于拉普拉斯变换。此时，我们还创建一个符号 $Y$ 以备后用。

```
In [60]: s, Y = sympy.symbols("s, Y", real=True)
```

接下来，让我们对未知函数 $y(t)$ 以及整个常微分方程进行拉普拉斯变换。

```
In [61]: L_y = sympy.laplace_transform(y(t), t, s)
In [62]: L_y
Out[62]: $\mathcal{L}_t[y(t)](s)$
In [63]: L_ode = sympy.laplace_transform(ode, t, s, noconds=True)
In [64]: sympy.Eq(L_ode)
```

Out[64]: $10\mathcal{L}_t[y(t)](s) + 2\mathcal{L}_t\left[\frac{d}{dt}y(t)\right](s) + \mathcal{L}_t\left[\frac{d^2}{dt^2}y(t)\right](s) - \frac{6}{s^2+9} = 0$

对未知函数 $y(t)$ 进行拉普拉斯变换时，我们得到了未确定的结果 $\mathcal{L}_t[y(t)](s)$，这是意料之中的。然而，对 $y(t)$ 的导数（例如 $\frac{d}{dt}y(t)$）应用 `sympy.laplace_transform` 会得到未求值的表达式 $\mathcal{L}_t\left[\frac{d}{dt}y(t)\right](s)$。这种形式不是我们想要的结果，我们需要绕过这个问题以获得所寻求的代数方程。未知函数导数的拉普拉斯变换有一个众所周知的形式，它涉及函数自身的拉普拉斯变换而非其导数的变换。以下是 $y(t)$ 函数的 $n$ 阶导数的公式：

$$\mathcal{L}_t\left[\frac{d^n}{dt^n}y(t)\right](s) = s^n\mathcal{L}_t[y(t)](s) - \sum_{m=0}^{n-1} s^{n-m-1} \frac{d^m}{dt^m}y(t)\bigg|_{t=0}$$

通过遍历 `L_ode` 的 SymPy 表达式树，并将 $\mathcal{L}_t\left[\frac{d^n}{dt^n}y(t)\right](s)$ 的出现替换为该公式给出的形式，我们可以得到所寻求的常微分方程的代数形式。以下函数接受一个拉普拉斯变换后的常微分方程，并执行对 $y(t)$ 导数的未求值拉普拉斯变换的替换。

```
In [65]: def laplace_transform_derivatives(e):
    """
    Evaluate laplace transforms of derivatives of functions
    """
    if isinstance(e, sympy.LaplaceTransform):
        if isinstance(e.args[0], sympy.Derivative):
            d, t, s = e.args
            n = d.args[1][1]
            return (
                (s**n) * sympy.LaplaceTransform(d.args[0], t, s) -
                sum([s**(n-i) * sympy.diff(d.args[0], t, i-1).subs(t, 0)
                     for i in range(1, n+1)]))

    if isinstance(e, (sympy.Add, sympy.Mul)):
        t = type(e)
        return t(*[laplace_transform_derivatives(arg)
                   for arg in e.args])

    return e
```

将此函数应用于拉普拉斯变换后的常微分方程 L_ode，得到以下结果。

```
In [66]: L_ode_2 = laplace_transform_derivatives(L_ode)
In [67]: sympy.Eq(L_ode_2)
Out[67]: $s^2\mathcal{L}[y(t)](s)+2s\mathcal{L}[y(t)](s)-sy(0)$
$+10\mathcal{L}[y(t)](s)-2y(0)-\frac{d}{dt}y(t)\bigg|_{t=0}-\frac{6}{s^2+9}=0$
```

为简化符号，现在将表达式 $\mathcal{L}[y(t)](s)$ 替换为符号 $Y$。

```
In [68]: L_ode_3 = L_ode_2.subs(L_y, Y)
In [69]: sympy.Eq(L_ode_3)
Out[69]: $s^2Y+2sY-sy(0)+10Y-2y(0)-\frac{d}{dt}y(t)\bigg|_{t=0}-\frac{6}{s^2+9}=0$
```

此时，我们需要指定常微分方程问题的边界条件。这里使用 $y(0)=1$ 和 $y'(t)=0$，创建一个包含这些边界条件的字典后，使用它将值代入拉普拉斯变换后的常微分方程。

```
In [70]: ics = {y(0): 1, y(t).diff(t).subs(t, 0): 0}
In [71]: ics
Out[71]: $\{y(0):1, \frac{d}{dt}y(t)\bigg|_{t=0}:0\}$
In [72]: L_ode_4 = L_ode_3.subs(ics)
In [73]: sympy.Eq(L_ode_4)
Out[74]: $Ys^2+2Ys+10Y-s-2-\frac{6}{s^2+9}=0$
```

这是一个可以求解 $Y$ 的代数方程。

```
In [75]: Y_sol = sympy.solve(L_ode_4, Y)
In [76]: Y_sol
Out[76]: $\left[\frac{s^{3} + 2 s^{2} + 9 s + 24}{s^{4} + 2 s^{3} + 19 s^{2} + 18 s + 90}\right]$
```

结果是一个解列表，在本例中只包含一个元素。对该表达式进行逆拉普拉斯变换，即可得到时域中原问题的解。

```
In [77]: y_sol = sympy.inverse_laplace_transform(Y_sol[0], s, t)
In [78]: sympy.simplify(y_sol)
Out[78]: $\frac{1}{111 e^{t}} \left(6 \left(\sin{3 t} - 6 \cos{3 t}\right) e^{t} + 43 \sin{3 t} + 147 \cos{3 t}\right)$
```

这种对常微分方程进行拉普拉斯变换、求解相应代数方程、然后对结果进行逆拉普拉斯变换以获得原问题解的技术，可以应用于求解许多重要的常微分方程问题，例如出现在电气工程和过程控制应用中的问题。尽管这些问题可以在拉普拉斯变换表的帮助下手工求解，但使用 SymPy 有可能显著简化这一过程。

### 求解常微分方程的数值方法

虽然一些常微分方程问题可以用解析方法求解，如前面的示例所示，但更常见的情况是常微分方程问题无法解析求解。在实践中，常微分方程问题主要用数值方法求解。求解常微分方程的数值方法有很多，其中大多数是为表述为标准形式$^3$的一阶常微分方程组而设计的
$$\frac{dy(x)}{dx} = f(x, y(x))$$
其中 $y(x)$ 是 $x$ 的未知函数向量。SciPy 提供了求解此类问题的函数，但在探索如何使用这些函数之前，让我们简要回顾基本概念并介绍用于常微分方程问题数值积分的术语。

许多常微分方程数值方法的基本思想体现在欧拉方法中。例如，该方法可以从 $y(x)$ 在点 $x$ 处的泰勒级数展开推导出来，
$$y(x+h) = y(x) + \frac{dy(x)}{dx} h + \frac{1}{2} \frac{d^2 y(x)}{dx^2} h^2 + \dots,$$
为简化符号，我们考虑 $y(x)$ 是标量函数的情况。通过舍弃二阶及更高阶项，我们得到近似方程 $y(x+h) \approx y(x) + f(x, y(x))h$，该方程在步长 $h$ 上具有一阶精度。通过离散化 $x$ 变量 $x_0, x_1, \dots, x_n$，选择步长 $h_k = x_{k+1} - x_k$，并记 $y_k = y(x_k)$，可以将此方程转化为迭代公式。得到的迭代公式 $y_{k+1} \approx y_k + f(x_k, y_k) h_k$ 被称为*前向欧拉方法*，它被称为*显式*形式，因为给定 $y_k$ 的值，我们可以直接使用该公式计算 $y_{k+1}$。初值问题数值解的目标是在给定初始条件 $y(x_0) = y_0$ 的情况下，计算某些点 $x_n$ 处的 $y(x)$。因此，一个

$^3$ 回想一下，任何常微分方程问题都可以写成这种标准形式的一阶常微分方程组。

## 第9章 ■ 常微分方程

迭代公式，如前向欧拉法，可用于从 $y_0$ 开始计算 $y_k$ 的连续值。这种方法涉及两种误差。首先，泰勒级数的截断会产生一个误差，限制了该方法的*精度*。其次，在计算 $y_{k+1}$ 时，使用前一次迭代提供的 $y_k$ 近似值会引入额外的误差，该误差可能在连续迭代中累积并影响方法的*稳定性*。

另一种形式，可以用类似方式推导，是*后向欧拉法*，其迭代公式为 $y_{k+1} \approx y_k + f(x_{k+1}, y_{k+1})h_k$。这是*后向差分公式（BDF）*的一个例子，它是*隐式*的，因为 $y_{k+1}$ 出现在方程的两边。为了计算 $y_{k+1}$，我们必须求解一个代数方程（例如，使用牛顿法，见第5章）。隐式方法比显式方法实现起来更复杂，每次迭代需要更多的计算工作。然而，其优势在于隐式方法通常具有更大的稳定区域和更好的精度，这意味着可以使用更大的步长 $h_k$，同时仍能获得准确且稳定的解。显式方法和隐式方法哪个更高效取决于所求解的问题。隐式方法通常对*刚性*问题特别有用，粗略地说，刚性问题是描述具有多个不同时间尺度的动力学的常微分方程问题（例如，包含快速和慢速振荡的动力学）。

有几种方法可以改进一阶欧拉前向和后向方法。一种策略是在 $y(x+h)$ 的泰勒级数展开中保留更高阶项，这给出了可以具有更好精度的更高阶迭代公式，例如二阶方法

$y_{k+1} \approx y(x_k) + f(x_{k+1}, y_{k+1})h_k + \frac{1}{2} y_k''(x) h_k^2$。然而，这类方法需要计算 $y(x)$ 的高阶导数，如果 $f(x, y(x))$ 不是预先已知的（且未以符号形式给出），这可能是个问题。解决此问题的方法包括使用导数的有限差分近似来近似高阶导数，或在区间 $[x_k, x_{k+1}]$ 的中间点对 $f(x, y(x))$ 函数进行采样。这类方法的一个例子是著名的龙格-库塔法，这是一种单步法，使用对 $f(x, y(x))$ 的额外求值。最著名的龙格-库塔法是四阶格式

$y_{k+1} = y_k + \frac{1}{6}(k_1 + 2k_2 + 2k_3 + k_4)$，

其中

$k_1 = f(t_k, y_k)h_k$，

$k_2 = f\left(t_k + \frac{h_k}{2}, y_k + \frac{k_1}{2}\right)h_k$，

$k_3 = f\left(t_k + \frac{h_k}{2}, y_k + \frac{k_2}{2}\right)h_k$，

$k_4 = f(t_k + h_k, y_k + k_3)h_k$。

这里，$k_1$ 到 $k_4$ 是在 $y_{k+1}$ 的显式公式中使用的常微分方程 $f(x, y(x))$ 函数的四个不同求值。由此得到的 $y_{k+1}$ 估计值精确到四阶，误差为五阶。也可以构造使用更多函数求值的更高阶格式。通过组合两种不同阶数的方法，也可以估计近似中的误差。一种流行的组合是龙格-库塔四阶和五阶格式，这产生了一个具有误差估计的四阶精度方法。它被称为 RK45 或龙格-库塔-费尔贝格法。多尔曼-普林斯法是另一个使用自适应步长控制的更高阶方法的例子。例如，8-5-3

方法结合了三阶和五阶格式以产生八阶方法。该方法的一个实现在 SciPy 中可用，我们将在下一节中看到。

另一种方法是使用多个先前的 $y_k$ 值来计算 $y_{k+1}$。这类方法被称为多步法，通常可以写成以下形式。

$$y_{k+s} = \sum_{n=0}^{s-1} a_n y_{k+n} + h \sum_{n=0}^{s} b_n f(x_{k+n}, y_{k+n})$$

使用此公式，要计算 $y_{k+s}$，需要使用前 $s$ 个 $y_k$ 和 $f(x_k, y_k)$ 的值（称为 $s$ 步法）。系数 $a_n$ 和 $b_n$ 的选择产生了不同的多步法。注意，如果 $b_s = 0$，该方法是显式的；如果 $b_s \neq 0$，则是隐式的。

例如，$b_0 = b_1 = \dots = b_{s-1} = 0$ 给出了 $s$ 步 BDF 公式的一般形式，其中 $a_n$ 和 $b_n$ 的选择旨在通过要求该方法对尽可能高阶的多项式精确来最大化精度阶数。这给出了一个可以求解未知系数 $a_n$ 和 $b_n$ 的方程组。例如，一步 BDF 方法，其中 $b_1 = a_0 = 1$，简化为后向欧拉法，$y_{k+1} = y_k + hf(x_{k+1}, y_{k+1})$，而两步 BDF 方法，$y_{k+2} = a_0 y_k + a_1 y_{k+1} + hb_2 f(x_{k+2}, y_{k+2})$，当求解系数（$a_0$，$a_1$ 和 $b_2$）时，变为 $y_{k+2} = -\frac{1}{3}y_k + \frac{4}{3}y_{k+1} + \frac{2}{3}hf(x_{k+2}, y_{k+2})$。也可以构造更高阶的 BDF 方法。SciPy 提供了一个 BDF 求解器，由于其良好的稳定性特性，推荐用于刚性问题。

另一族多步法是亚当斯方法，它们源于选择 $a_0 = a_1 = \dots = a_{s-2} = 0$ 和 $a_{s-1} = 1$，其中同样，剩余的未知系数被选择以最大化方法的阶数。具体来说，显式方法（$b_s = 0$）被称为亚当斯-巴什福斯方法，隐式方法（$b_s \neq 0$）被称为亚当斯-莫尔顿方法。例如，一步亚当斯-巴什福斯和亚当斯-莫尔顿方法分别简化为前向和后向欧拉法，而两步法分别是 $y_{k+2} = y_{k+1} + h\left(-\frac{1}{2}f(x_k, y_k) + \frac{3}{2}f(x_{k+1}, y_{k+1})\right)$ 和 $y_{k+1} = y_k + \frac{1}{2}h(f(x_k, y_k) + f(x_{k+1}, y_{k+1}))$。也可以用这种方式构造更高阶的显式和隐式方法。使用这些亚当斯方法的求解器在 SciPy 中也可用。

通常，显式方法比隐式方法更易于实现，且迭代计算量更小，而隐式方法原则上需要在每次迭代中求解一个（潜在的非线性）方程，并为未知的 $y_{k+1}$ 提供初始猜测。然而，如前所述，隐式方法通常更精确，并具有优越的稳定性特性。一种折衷方案，保留了两种方法的一些优点，是以下列方式结合显式和隐式方法：首先使用显式方法计算 $y_{k+1}$，然后将此 $y_{k+1}$ 作为初始猜测，用于求解由隐式方法给出的 $y_{k+1}$ 方程。此方程不需要精确求解，并且由于来自显式方法的初始猜测应该相当好，可能只需少量迭代就足够了，例如使用牛顿法。像这样的方法，其中显式方法的结果用于预测 $y_{k+1}$，而隐式方法用于*校正*预测，被称为*预测-校正*方法。

最后，许多高级常微分方程求解器采用的一项重要技术是*自适应步长*或*步长控制*：常微分方程的精度和稳定性与迭代公式中使用的步长 $h_k$ 密切相关，计算成本也是如此。如果在计算 $y_{k+1}$ 本身的同时可以估计 $y_{k+1}$ 中的误差，那么就有可能自动调整步长 $h_k$，使得求解器在可能时使用大的经济步长，在需要时使用较小的步长。一种相关技术（某些方法可以实现）是自动调整方法的阶数，以便在可能时使用低阶方法，在必要时使用高阶方法。亚当斯方法就是可以轻松改变阶数的方法的例子。

存在大量高质量的常微分方程求解器实现，很少有必要重新实现此处讨论的任何方法。这样做可能是一个错误，除非是为了教育目的，或者主要兴趣是研究数值常微分方程求解方法。

出于实际考虑，建议使用众多经过高度优化和彻底测试的现有ODE求解套件之一，其中大多数是免费开源的，并打包成SciPy等库。然而，可供选择的求解器数量众多，要能够就特定问题选择合适的求解器并理解其众多选项，熟悉基本思想、方法以及用于讨论它们的术语非常重要。

### 使用SciPy进行ODE的数值积分

在上一节回顾了求解ODE的数值方法后，我们准备探索SciPy中可用的ODE求解器及其使用方法。SciPy的`integrate`模块提供了两个ODE求解器接口：`integrate.odeint`和`integrate.ode`。`odeint`函数是ODEPACK中LSODA求解器的接口，⁴它能自动在用于非刚性问题的Adams预测-校正方法和用于刚性问题的BDF方法之间切换。相比之下，`integrate.ode`类提供了一个面向对象的接口，可访问几种不同的求解器：VODE和ZVODE求解器⁵（ZVODE是VODE用于复值函数的变体）、LSODA求解器，以及dopri5和dop853（它们是具有自适应步长的四阶和八阶Dormand-Prince方法，即Runge-Kutta方法的类型）。虽然`integrate.ode`提供的面向对象接口更灵活，但在许多情况下，`odeint`函数更简单、更方便。让我们从`odeint`函数开始，了解这两个接口。

`odeint`函数接受三个必需参数：一个用于计算标准形式ODE右侧的函数、一个指定未知函数初始条件的数组（或标量），以及一个包含需要计算未知函数值的独立变量值的数组。ODE右侧的函数接受两个必需参数和任意数量的可选参数。必需参数是作为第一个参数的向量y(x)的数组（或标量），以及作为第二个参数的x值。例如，再次考虑标量ODE y(x) = f(x, y(x)) = x + y(x)²。为了能够再次绘制该ODE的方向场，这次结合使用`odeint`通过数值积分获得的特定解，我们首先定义构建f(x, y(x))符号表达式所需的SymPy符号。

```
In [79]: x = sympy.symbols("x")
In [80]: y = sympy.Function("y")
In [81]: f = y(x)**2 + x
```

为了能够使用SciPy的`odeint`求解此ODE，我们首先需要定义一个用于f(x, y(x))的Python函数，该函数接受Python标量或NumPy数组作为输入。从SymPy表达式f，我们可以使用`sympy.lambdify`和'numpy'参数生成这样的函数。⁶

```
In [82]: f_np = sympy.lambdify((y(x), x), f, 'numpy')
```

接下来，我们需要定义初始值y0和一个包含离散x值的NumPy数组，以便计算y(x)函数。让我们从x = 0开始，分别使用NumPy数组xp和xm，在正方向和负方向求解ODE。我们只需要创建一个具有负增量的NumPy数组即可在负方向求解ODE。一旦我们设置了ODE函数f_np、初始值y0和x坐标数组（例如xp），我们就可以通过调用`integrate.odeint(f_np, y0, xp)`来积分ODE问题。

> ⁴关于ODEPACK的更多信息，请访问http://computing.llnl.gov/projects/odepack。
> ⁵VODE和ZVODE求解器可在www.netlib.org/ode获取。
> ⁶在这种特定情况下，对于标量ODE，我们也可以使用'math'参数，它使用标准数学库中的函数生成标量函数，但更常见的是需要支持数组的函数。它们通过使用`sympy.lambdify`的'numpy'参数获得。

## 第9章 ■ 常微分方程

```
In [83]: y0 = 0
In [84]: xp = np.linspace(0, 1.9, 100)
In [85]: yp = integrate.odeint(f_np, y0, xp)
In [86]: xm = np.linspace(0, -5, 100)
In [87]: ym = integrate.odeint(f_np, y0, xm)
```

结果是两个一维NumPy数组ym和yp，其长度与相应的坐标数组xm和xp相同（即100），它们包含在指定点处ODE问题的解。为了可视化解，将ym和yp数组与ODE的方向场一起绘制。结果如图9-4所示。正如预期的那样，解在图中的每个点都与方向场中的线相切。

```
In [88]: fig, ax = plt.subplots(1, 1, figsize=(4, 4))
    ...: plot_direction_field(x, y(x), f, ax=ax)
    ...: ax.plot(xm, ym, 'b', lw=2)
    ...: ax.plot(xp, yp, 'r', lw=2)
```

![](img/c21a613daf57e966c53c70908dccca0c_238_0.png)

前面的例子求解了一个标量ODE问题。更常见的是，我们对向量值ODE问题（ODE系统）感兴趣。为了了解如何使用odeint求解这类问题，考虑Lotka-Volterra方程，它描述了捕食者和猎物种群动态（一个经典的耦合ODE示例）。方程为x(t) = ax - bxy和y(t) = cxy - dy，其中x(t)是猎物数量，y(t)是捕食者数量，系数a、b、c和d描述了模型中过程的速率。例如，a是猎物出生的速率，d是捕食者死亡的速率。系数b和c分别是捕食者消耗猎物的速率以及捕食者种群以牺牲猎物种群为代价增长的速率。注意，由于xy项，这是一个非线性ODE系统。

为了使用odeint求解此问题，我们首先需要以向量形式编写ODE右侧的函数。对于这种情况，我们有 $f(t, [x, y]^T) = [ax - bxy, cxy - dy]^T$，我们可以按以下方式将其实现为Python函数。

```
In [89]: a, b, c, d = 0.4, 0.002, 0.001, 0.7
In [90]: def f(xy, t):
    ...:     x, y = xy
    ...:     return [a * x - b * x * y, c * x * y - d * y]
```

这还定义了系数$a$、$b$、$c$和$d$的变量和值。注意，这里ODE函数$f$的第一个参数是一个包含$x(t)$和$y(t)$当前值的数组。为方便起见，我们首先将这些变量解包为单独的变量$x$和$y$，这使得函数的其余部分更易于阅读。函数的返回值应该是一个包含$x(t)$和$y(t)$导数值的数组或列表。$f$函数还必须接受参数$t$，即独立坐标的当前值。然而，在此示例中未使用$t$。一旦定义了$f$函数，我们必须定义一个数组$xy0$，其中包含初始值$x(0)$和$y(0)$，以及一个数组$t$，其中包含我们希望计算ODE解的点。这里，让我们使用初始条件$x(0) = 600$和$y(0) = 400$，对应于模拟开始时的600只猎物和400只捕食者。

```
In [91]: xy0 = [600, 400]
In [92]: t = np.linspace(0, 50, 250)
In [93]: xy_t = integrate.odeint(f, xy0, t)
In [94]: xy_t.shape
Out[94]: (250,2)
```

调用integrate.odeint(f, xy0, t)积分ODE问题，并返回一个形状为(250, 2)的数组，其中包含$t$中每个250个值对应的$x(t)$和$y(t)$。以下代码将解绘制为时间函数和相空间中的函数。结果如图9-5所示。

```
In [95]: fig, axes = plt.subplots(1, 2, figsize=(8, 4))
    ...: axes[0].plot(t, xy_t[:,0], 'r', label="Prey")
    ...: axes[0].plot(t, xy_t[:,1], 'b', label="Predator")
    ...: axes[0].set_xlabel("Time")
    ...: axes[0].set_ylabel("Number of animals")
    ...: axes[0].legend()
    ...: axes[1].plot(xy_t[:,0], xy_t[:,1], 'k')
    ...: axes[1].set_xlabel("Number of prey")
    ...: axes[1].set_ylabel("Number of predators")
```

## 第9章 ■ 常微分方程

![](img/c21a613daf57e966c53c70908dccca0c_240_0.png)

图9-5. Lotka-Volterra ODE关于捕食者-猎物种群的解，作为时间的函数（左）和在相空间中（右）

在前两个例子中，ODE右侧的函数实现时没有使用额外参数。在Lotka-Volterra方程的例子中，`f`函数使用了全局定义的系数变量。与其使用全局变量，通常更方便和优雅的做法是实现`f`函数，使其接受所有系数或参数作为参数。为了说明这一点，让我们考虑另一个著名的ODE问题：洛伦兹方程，这是一个由三个耦合非线性ODE组成的系统：`x'(t) = σ(y - x)`，`y'(t) = x(ρ - z) - y`，和`z'(t) = xy - βz`。这些方程以其混沌解而闻名，其解对参数`σ`、`ρ`和`β`的值非常敏感。假设我们希望针对这些参数的不同值来求解这些方程。在这种情况下，将ODE函数编写为额外接受这些变量的值作为参数是有用的。在下面的`f`函数实现中，在必需的`y(t)`和`t`参数之后，添加了三个参数`sigma`、`rho`和`beta`，分别对应相应的参数。

```
In [96]: def f(xyz, t, sigma, rho, beta):
    ...:     x, y, z = xyz
    ...:     return [sigma * (y - x),
    ...:             x * (rho - z) - y,
    ...:             x * y - beta * z]
```

接下来，定义具有特定参数值的变量、用于计算解的`t`值数组，以及`x(t)`、`y(t)`和`z(t)`函数的初始条件。

```
In [97]: sigma, rho, beta = 8, 28, 8/3.0
In [98]: t = np.linspace(0, 25, 10000)
In [99]: xyz0 = [1.0, 1.0, 1.0]
```

这次当我们调用`integrate.odeint`时，我们还需要指定`args`参数，它需要是一个列表、元组或数组，其元素数量与上一节中定义的`f`函数中的额外参数数量相同。在这种情况下，有三个参数，我们在调用`integrate.odeint`时通过`args`参数传递一个包含这些参数值的元组。以下代码针对三组不同的参数（但相同的初始条件）求解ODE。

```
In [100]: xyz1 = integrate.odeint(f, xyz0, t, args=(sigma, rho, beta))
In [101]: xyz2 = integrate.odeint(f, xyz0, t, args=(sigma, rho, 0.6*beta))
In [102]: xyz3 = integrate.odeint(f, xyz0, t, args=(2*sigma, rho, 0.6*beta))
```

解存储在NumPy数组`xyz1`、`xyz2`和`xyz3`中。在这种情况下，这些数组的形状为`(10000, 3)`，因为`t`数组有10,000个元素，而ODE问题中有三个未知函数。以下代码将三个解绘制在3D图中，结果如图9-6所示。系统参数的微小变化会导致解产生很大差异。

```
In [103]: from mpl_toolkits.mplot3d.axes3d import Axes3D
In [104]: fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(12, 4),
    ...:                             subplot_kw={'projection':'3d'})
    ...: for ax, xyz, c in [(ax1, xyz1, 'r'), (ax2, xyz2, 'b'),
    ...:                    (ax3, xyz3, 'g')]:
    ...:     ax.plot(xyz[:,0], xyz[:,1], xyz[:,2], c, alpha=0.5)
    ...:     ax.set_xlabel('$x$', fontsize=16)
    ...:     ax.set_ylabel('$y$', fontsize=16)
    ...:     ax.set_zlabel('$z$', fontsize=16)
    ...:     ax.set_xticks([-15, 0, 15])
    ...:     ax.set_yticks([-20, 0, 20])
    ...:     ax.set_zticks([0, 20, 40])
```

![](img/c21a613daf57e966c53c70908dccca0c_241_0.png)

我们看过的三个例子都使用了`odeint`求解器。这个函数接受大量可选参数，可用于微调求解器，包括允许的最大步数（`hmax`）以及Adams（`mxordn`）和BDF（`mxords`）方法的最大阶数等选项。更多信息请参阅`odeint`的文档字符串。

SciPy中`odeint`的替代方案是`integrate.ode`类提供的面向对象接口。与`odeint`函数类似，要使用`integrate.ode`类，我们首先需要定义ODE的右侧函数，并定义初始状态数组和一个用于存储我们希望计算解的独立变量值的数组。然而，一个微小但重要的区别是，虽然与`odeint`一起使用的`f(x, y(x))`函数必须具有`f(y, x, ...)`函数签名，但与`integrate.ode`一起使用的相应函数必须具有`f(x, y, ...)`函数签名（即`x`和`y`的顺序是相反的）。

`integrate.ode`类可以与一组不同的求解器一起工作，并且每个求解器都有特定的选项。`integrate.ode`的文档字符串描述了可用的求解器及其选项。为了说明如何使用`integrate.ode`接口，让我们首先看以下耦合的二阶ODE组。

$m_1 x_1''(t) + \gamma_1 x_1'(t) + k_1 x_1 - k_2 (x_2 - x_1) = 0$

$m_2 x_2''(t) + \gamma_2 x_2'(t) + k_2 (x_2 - x_1) = 0$

这些方程描述了两个耦合弹簧的动力学，其中$x_1(t)$和$x_2(t)$是两个质量分别为$m_1$和$m_2$的物体相对于其平衡位置的位移。位于$x_1$处的物体通过一个弹簧常数为$k_1$的弹簧连接到固定墙壁，并通过一个弹簧常数为$k_2$的弹簧连接到位于$x_2$处的物体。两个物体分别受到由$\gamma_1$和$\gamma_2$表征的阻尼力。要使用SciPy解决这类问题，我们必须首先将其写成标准形式，我们可以通过引入$y_0(t) = x_1(t)$，$y_1(t) = x_1'(t)$，$y_2(t) = x_2(t)$，和$y_3(t) = x_2'(t)$来实现，这导致四个耦合的一阶方程。

$\frac{d}{dt} \begin{bmatrix} y_0(t) \\ y_1(t) \\ y_2(t) \\ y_3(t) \end{bmatrix} = f(t, y(t)) = \begin{bmatrix} y_1(t) \\ (-\gamma_1 y_1(t) - k_1 y_0(t) - k_2 y_0(t) + k_2 y_2(t)) / m_1 \\ y_3(t) \\ (-\gamma_2 y_3(t) - k_2 y_2(t) + k_2 y_0(t)) / m_2 \end{bmatrix}$

第一个任务是编写一个Python函数来实现$f(t, y(t))$函数，该函数也接受问题参数作为额外参数。以下实现将所有参数打包到一个元组中，作为单个参数传递给函数，并在函数体的第一行解包。

```
In [105]: def f(t, y, args):
    ...:     m1, k1, g1, m2, k2, g2 = args
    ...:     return [y[1],
    ...:             - k1/m1 * y[0] + k2/m1 * (y[2] - y[0]) - g1/m1 * y[1],
    ...:             y[3],
    ...:             - k2/m2 * (y[2] - y[0]) - g2/m2 * y[3]]
```

`f`函数的返回值是一个长度为4的列表，其元素是ODE $y_0(t)$到$y_3(t)$函数的导数。接下来，让我们创建具有特定参数值的变量，并将它们打包到一个元组`args`中，以便传递给`f`函数。像之前一样，我们还需要为初始条件`y0`和我们希望计算ODE解的`t`值创建数组。

```
In [106]: m1, k1, g1 = 1.0, 10.0, 0.5
In [107]: m2, k2, g2 = 2.0, 40.0, 0.25
In [108]: args = (m1, k1, g1, m2, k2, g2)
In [109]: y0 = [1.0, 0, 0.5, 0]
In [110]: t = np.linspace(0, 20, 1000)
```

使用`integrate.odeint`和`integrate.ode`的主要区别从这里开始。我们不是调用`odeint`函数，而是需要创建一个`integrate.ode`类的实例，并将ODE `f`函数作为参数传递。

```
In [111]: r = integrate.ode(f)
```

在这里，我们将生成的求解器实例存储在变量`r`中。在使用它之前，我们必须配置它的一些属性。至少，我们需要使用`set_initial_value`方法设置初始状态，如果`f`函数接受额外参数，我们需要使用`set_f_params`方法配置它们。我们还可以使用`set_integrator`方法选择求解器，该方法接受以下求解器名称作为第一个参数：`vode`、`zvode`、`lsoda`、`dopri5`和`dop853`。每个求解器接受额外的可选参数。详情请参阅`integrate.ode`的文档字符串。这里，让我们使用LSODA求解器，并设置初始状态和`f`函数的参数。

```
In [112]: r.set_integrator('lsoda')
In [113]: r.set_initial_value(y0, t[0])
In [114]: r.set_f_params(args)
```

一旦求解器创建并配置好，我们就可以通过调用`r.integrate`方法开始逐步求解ODE，并且可以使用`r.successful`方法查询积分状态（只要积分顺利进行，该方法就返回`True`）。我们需要跟踪要积分到哪个点，并且需要自己存储结果。

```
In [115]: dt = t[1] - t[0]
    ...: y = np.zeros((len(t), len(y0)))
    ...: idx = 0
    ...: while r.successful() and r.t < t[-1]:
    ...:     y[idx, :] = r.y
    ...:     r.integrate(r.t + dt)
    ...:     idx += 1
```

这不像简单地调用`odeint`那样方便，但它提供了有时需要的额外灵活性。这个例子将解存储在数组`y`中，对应于`t`中的每个元素，类似于`odeint`会返回的结果。以下代码绘制了解；结果如图9-7所示。

```
In [116]: fig = plt.figure(figsize=(10, 4))
    ...: ax1 = plt.subplot2grid((2, 5), (0, 0), colspan=3)
    ...: ax2 = plt.subplot2grid((2, 5), (1, 0), colspan=3)
    ...: ax3 = plt.subplot2grid((2, 5), (0, 3), colspan=2, rowspan=2)
    ...: # x_1 vs time plot
    ...: ax1.plot(t, y[:, 0], 'r')
    ...: ax1.set_ylabel('$x_1$', fontsize=18)
    ...: ax1.set_yticks([-1, -.5, 0, .5, 1])
    ...: # x2 vs time plot
    ...: ax2.plot(t, y[:, 2], 'b')
    ...: ax2.set_xlabel('$t$', fontsize=18)
    ...: ax2.set_ylabel('$x_2$', fontsize=18)
    ...: ax2.set_yticks([-1, -.5, 0, .5, 1])
    ...: # x1 and x2 phase space plot
    ...: ax3.plot(y[:, 0], y[:, 2], 'k')
    ...: ax3.set_xlabel('$x_1$', fontsize=18)
    ...: ax3.set_ylabel('$x_2$', fontsize=18)
    ...: ax3.set_xticks([-1, -.5, 0, .5, 1])
    ...: ax3.set_yticks([-1, -.5, 0, .5, 1])
    ...: fig.tight_layout()
```

## 第9章 ■ 常微分方程

除了为ODE函数 $f(t, y(t))$ 提供Python函数外，我们还可以提供一个计算给定 $t$ 和 $y(t)$ 下雅可比矩阵的Python函数。例如，求解器可以利用雅可比矩阵更高效地求解隐式方法中出现的方程组。要使用雅可比函数 `jac`（如为当前问题定义的那样），必须在创建 `integrate.ode` 类时将其与f函数一起传递。如果雅可比函数 `jac` 接受额外参数，这些参数也必须使用生成的 `integrate.ode` 实例中的 `set_jac_params` 方法进行配置。

```python
In [117]: def jac(t, y, args):
    ...:     m1, k1, g1, m2, k2, g2 = args
    ...:     return [[0, 1, 0, 0],
    ...:             [- k1/m2 - k2/m1, - g1/m1, k2/m1, 0],
    ...:             [0, 0, 0, 1],
    ...:             [k2/m2, 0, - k2/m2, - g2/m2]]
In [118]: r = integrate.ode(f, jac)
In [119]: r.set_jac_params(args)
```

只要ODE问题首先可以定义为SymPy表达式，就可以方便地使用SymPy的 `lambdify` 生成 $f(t, y(t))$ 及其雅可比矩阵的Python函数。这种符号-数值混合方法是求解ODE问题的强大方法。为了说明这种方法，考虑一个相当复杂的双摆系统，它由两个耦合的二阶非线性ODE组成。第一个和第二个摆的角偏转 $\theta_1(t)$ 和 $\theta_2(t)$ 的运动方程分别为$^7$

$(m_1 + m_2) \, l_1 \ddot{\theta}_1(t) + m_2 l_2 \ddot{\theta}_2(t) \cos(\theta_1 - \theta_2) + m_2 l_2 (\dot{\theta}_2(t))^2 \sin(\theta_1 - \theta_2) + g(m_1 + m_2) \sin \theta_1 = 0,$

$m_2 l_2 \ddot{\theta}_2(t) + m_2 l_1 \ddot{\theta}_1 \cos(\theta_1 - \theta_2) - m_2 l_1 (\dot{\theta}_1(t))^2 \sin(\theta_1 - \theta_2) + m_2 g \sin \theta_2 = 0.$

第一个摆连接到固定支撑，第二个摆连接到第一个摆。这里 $m_1$ 和 $m_2$ 分别是第一个和第二个摆的质量，$l_1$ 和 $l_2$ 分别是它们的长度。让我们首先为问题中的变量和函数定义SymPy符号，然后构建ODE表达式。

```python
In [120]: t, g, m1, l1, m2, l2 = sympy.symbols("t, g, m_1, l_1, m_2, l_2")
In [121]: theta1, theta2 = sympy.symbols("theta_1, theta_2", cls=sympy.Function)
In [122]: ode1 = sympy.Eq(
    ...:     (m1+m2)*l1 * theta1(t).diff(t,t) +
    ...:     m2*l2 * theta2(t).diff(t,t) * sympy.cos(theta1(t)-theta2(t)) +
    ...:     m2*l2 * theta2(t).diff(t)**2 * sympy.sin(theta1(t)-theta2(t)) +
    ...:     g*(m1+m2) * sympy.sin(theta1(t)), 0)
    ...: ode1
```

$$g(m_1+m_2)\sin\theta_1(t)+l_1(m_1+m_2)\frac{d^2}{dt^2}\theta_1(t)+l_2m_2\sin(\theta_1(t)-\theta_2(t))\left(\frac{d}{dt}\theta_2(t)\right)^2+l_2m_2\frac{d^2}{dt^2}\theta_2(t)\cos(\theta_1(t)-\theta_2(t))=0$$

```python
In [123]: ode2 = sympy.Eq(
    ...:     m2*l2 * theta2(t).diff(t,t) +
    ...:     m2*l1 * theta1(t).diff(t,t) * sympy.cos(theta1(t)-theta2(t))-
    ...:     m2*l1 * theta1(t).diff(t)**2 * sympy.sin(
    ...:         theta1(t) - theta2(t)) + m2*g * sympy.sin(theta2(t)), 0)
    ...: ode2
```

$$gm_2\sin\theta_2(t)-l_1m_2\sin(\theta_1(t)-\theta_2(t))\left(\frac{d}{dt}\theta_1(t)\right)^2+l_1m_2\cos(\theta_1(t)-\theta_2(t))\frac{d^2}{dt^2}\theta_1(t)+l_2m_2\frac{d^2}{dt^2}\theta_2(t)=0$$

现在，ode1和ode2是两个二阶ODE方程的SymPy表达式。尝试用sympy.dsolve求解这些方程是徒劳的，我们需要使用数值方法来继续。然而，这些方程目前的形式并不适合使用SciPy中可用的ODE求解器进行数值求解。首先，我们必须将两个二阶ODE系统改写为标准形式的四个一阶ODE系统。将方程改写为标准形式并不困难，但手动操作可能很繁琐。幸运的是，我们可以利用SymPy的符号功能来自动化这项任务。为此，我们需要引入新函数——$y_1(t)=\theta_1(t)$，$y_2(t)=\theta_1(t)$，$y_3(t)=\theta_2(t)$，和 $y_4(t)=\theta_2(t)$——并用这些函数重写ODE。通过创建一个变量替换字典并使用SymPy函数 `subs` 执行替换，我们可以轻松获得 $y_2(t)$ 和 $y_4(t)$ 的方程。

```python
In [124]: y1, y2, y3, y4 = sympy.symbols("y_1, y_2, y_3, y_4", cls=sympy.Function)
In [125]: varchange = {theta1(t).diff(t, t): y2(t).diff(t),
    ...:             theta1(t): y1(t),
    ...:             theta2(t).diff(t, t): y4(t).diff(t),
    ...:             theta2(t): y3(t)}
In [126]: ode1_vc = ode1.subs(varchange)
In [127]: ode2_vc = ode2.subs(varchange)
```

我们还需要为 $y'_1(t)$ 和 $y'_3(t)$ 引入两个额外的ODE。

```python
In [128]: ode3 = sympy.Eq(y1(t).diff(t), y2(t))
In [129]: ode4 = sympy.Eq(y3(t).diff(t), y4(t))
```

此时，我们有了四个关于 $y_1$ 到 $y_4$ 函数的耦合一阶ODE。剩下的就是求解这些函数的导数，以获得标准形式的ODE。我们可以使用 `sympy.solve` 来完成。

```python
In [130]: y = sympy.Matrix([y1(t), y2(t), y3(t), y4(t)])
In [131]: vcsol = sympy.solve((ode1_vc, ode2_vc, ode3, ode4), y.diff(t), dict=True)
In [132]: f = y.diff(t).subs(vcsol[0])
```

现在，`f` 是ODE函数 $f(t, y(t))$ 的SymPy表达式。我们可以使用 `sympy.Eq(y.diff(t), f)` 显示ODE，但结果相当冗长，为了节省空间，我们不在这里显示输出。这里构建 `f` 的主要目的是将其转换为NumPy感知的函数，以便与 `integrate.odeint` 或 `integrate.ode` 一起使用。ODE现在处于我们可以使用 `sympy.lambdify` 创建此类函数的形式。此外，由于问题目前有符号表示，因此很容易计算雅可比矩阵并创建NumPy感知的函数。当使用 `sympy.lambdify` 为 `odeint` 和 `ode` 创建函数时，我们必须小心地将 `t` 和 `y` 按正确的顺序放在传递给 `sympy.lambdify` 的元组中。这里，让我们使用 `integrate.ode`，因此我们需要一个签名为 `f(t, y, *args)` 的函数，因此我们将元组 `(t, y)` 作为第一个参数传递给 `sympy.lambdify`。我们用一个lambda函数包装生成的函数，以接收额外的参数 `args`，该参数在SymPy表达式中未使用。

```python
In [133]: params = {m1: 5.0, l1: 2.0, m2: 1.0, l2: 1.0, g: 10.0}
In [134]: _f_np = sympy.lambdify((t, y), f.subs(params), 'numpy')
In [135]: f_np = lambda _t, _y, *args: _f_np(_t, _y)
In [136]: jac = sympy.Matrix([[fj.diff(yi) for yi in y] for fj in f])
In [137]: _jac_np = sympy.lambdify((t, y), jac.subs(params), 'numpy')
In [138]: jac_np = lambda _t, _y, *args: _jac_np(_t, _y)
```

在这里，我还在调用 `sympy.lambdify` 之前替换了系统参数的具体值。第一个摆的长度是第二个摆的两倍，重量是第二个摆的五倍。有了 `f_np` 和 `jac_np` 函数，我们现在可以像前面的例子一样使用 `integrate.ode` 求解ODE。这里，让我们取初始状态为 $\theta_1(0) = 2$ 和 $\theta_2(0) = 0$，导数设为零，在时间间隔 $[0, 20]$ 上以1000步求解。

```python
In [139]: y0 = [2.0, 0, 0, 0]
In [140]: tt = np.linspace(0, 20, 1000)
In [141]: r = integrate.ode(f_np, jac_np).set_initial_value(y0, tt[0])
In [142]: dt = tt[1] - tt[0]
    ...: yy = np.zeros((len(tt), len(y0)))
    ...: idx = 0
    ...: while r.successful() and r.t < tt[-1]:
    ...:     yy[idx, :] = r.y
    ...:     r.integrate(r.t + dt)
    ...:     idx += 1
```

ODE的解现在存储在数组 `yy` 中，其形状为 $(1000, 4)$。在可视化此解时，绘制摆锤在 $x-y$ 平面中的位置比绘制其角偏转更直观。角变量 $\theta_1$ 和 $\theta_2$ 与 $x$ 和 $y$ 坐标之间的变换为 $x_1 = l_1 \sin \theta_1$，$y_1 = l_1 \cos \theta_1$，$x_2 = x_1 + l_2 \sin \theta_2$，和 $y_2 = y_1 + l_2 \cos \theta_2$。

In [143]: theta1_np, theta2_np = yy[:, 0], yy[:, 2]
In [144]: x1 = params[l1] * np.sin(theta1_np)
    ...: y1 = -params[l1] * np.cos(theta1_np)
    ...: x2 = x1 + params[l2] * np.sin(theta2_np)
    ...: y2 = y1 - params[l2] * np.cos(theta2_np)

最后，让我们绘制双摆的动力学行为，分别作为时间的函数和在 $x-y$ 平面上的轨迹。结果如图 9-8 所示。正如预期的那样，摆 1 被限制在一个圆周上运动（因为其固定锚点），而摆 2 的轨迹则要复杂得多。

In [145]: fig = plt.figure(figsize=(10, 4))
    ...: ax1 = plt.subplot2grid((2, 5), (0, 0), colspan=3)
    ...: ax2 = plt.subplot2grid((2, 5), (1, 0), colspan=3)
    ...: ax3 = plt.subplot2grid((2, 5), (0, 3), colspan=2, rowspan=2)
    ...:
    ...: ax1.plot(tt, x1, 'r')
    ...: ax1.plot(tt, y1, 'b')
    ...: ax1.set_ylabel('$x_1, y_1$', fontsize=18)
    ...: ax1.set_yticks([-3, 0, 3])
    ...:
    ...: ax2.plot(tt, x2, 'r')
    ...: ax2.plot(tt, y2, 'b')
    ...: ax2.set_xlabel('$t$', fontsize=18)
    ...: ax2.set_ylabel('$x_2, y_2$', fontsize=18)
    ...: ax2.set_yticks([-3, 0, 3])
    ...:
    ...: ax3.plot(x1, y1, 'r')
    ...: ax3.plot(x2, y2, 'b', lw=0.5)
    ...: ax3.set_xlabel('$x$', fontsize=18)
    ...: ax3.set_ylabel('$y$', fontsize=18)
    ...: ax3.set_xticks([-3, 0, 3])
    ...: ax3.set_yticks([-3, 0, 3])

![](img/c21a613daf57e966c53c70908dccca0c_247_0.png)

## 总结

本章探讨了使用 Python 科学计算包求解常微分方程（ODE）的各种方法和工具。ODE 出现在科学和工程的许多领域——特别是动力系统的建模和描述——掌握求解 ODE 问题的技术是计算科学家技能组合的关键部分。本章首先研究了使用 SymPy 符号化求解 ODE，可以使用 `sympy.dsolve` 函数或使用拉普拉斯变换方法。符号化方法通常是一个良好的起点，并且凭借 SymPy 的符号化能力，许多基本的 ODE 问题可以解析求解。然而，对于大多数实际问题，没有解析解，因此符号化方法注定会失败。我们剩下的选择就是转向数值技术。ODE 的数值积分是数学中一个广阔的领域，存在许多可靠的方法来求解 ODE 问题。本章简要回顾了积分 ODE 的方法，旨在介绍 SciPy 求解器中使用的 Adams 和 BDF 多步法背后的概念和思想。最后，我们研究了如何使用 SciPy `integrate` 模块提供的 `odeint` 和 `ode` 求解器来求解一些示例问题。尽管大多数 ODE 问题最终都需要数值积分，但使用混合符号-数值方法（结合 SymPy 和 SciPy 的功能）可能具有显著优势。本章的最后一个示例专门用于演示这种方法。

## 延伸阅读

M. T. Heath 的 *Scientific Computing*（McGraw-Hill, 2002）对许多数值求解 ODE 问题的方法进行了易于理解的介绍。关于带有代码示例的常微分方程综述，请参阅 W. H. Press 等人的 *Numerical Recipes*（Cambridge University Press, 2007）第 11 章。关于 ODE 数值方法的更详细综述，请参阅例如 (Kendall Atkinson (2009)。SciPy 中使用的主要 ODE 求解器实现是 VODE 和 LSODA 求解器。这些方法的源代码可从 Netlib 获取：[www.netlib.org/ode/vode.f](http://www.netlib.org/ode/vode.f) 和 [www.netlib.org/odepack](http://www.netlib.org/odepack)。除了这些求解器，还有一个著名的求解器套件叫做 sundials，由劳伦斯利弗莫尔国家实验室提供，可在 [http://computing.llnl.gov/projects/sundials](http://computing.llnl.gov/projects/sundials) 获取。该套件还包括微分代数方程（DAEs）的求解器。`scikit.odes` 库为 sundials 求解器提供了 Python 接口，可从 [http://github.com/bmcage/odes](http://github.com/bmcage/odes) 获取。`odespy` 库也为许多不同的 ODE 求解器提供了统一接口。有关 `odespy` 的更多信息，请参阅项目网站 [http://hplgit.github.io/odespy/doc/web/index.html](http://hplgit.github.io/odespy/doc/web/index.html)。

# 第 10 章

## 稀疏矩阵与图

我们已经通过了许多数组和矩阵的示例，它们在数值计算的许多方面都至关重要。并且，我们使用 NumPy ndarray 数据结构来表示数组，这是一种异构表示，存储了它所表示的所有数组元素。这通常是表示向量、矩阵或更高维数组等对象的最有效方式。然而，一个显著的例外是大多数元素为零的矩阵。这类矩阵被称为*稀疏矩阵*，它们出现在许多应用中，例如，在连接网络（如电路）和大型代数方程组中，这些方程组在求解偏微分方程时会出现（示例见第 11 章）。

对于以零元素为主的矩阵，在计算机内存中存储所有零是低效的，更合适的做法是只存储非零值及其位置的附加信息。对于非稀疏矩阵，即*稠密矩阵*，这种表示不如在内存中连续存储所有值高效，但对于大型稀疏矩阵，它可能具有巨大的优势。

在 Python 中处理稀疏矩阵有多种选择。本章重点介绍 SciPy 中的稀疏矩阵模块 `scipy.sparse`，它提供了一个功能丰富且易于使用的接口，用于表示稀疏矩阵和对这些对象执行线性代数运算。另一个选择是 PySparse，¹ 它提供类似的功能。对于非常大规模的问题，PyTrilinos² 和 PETSc³ 包具有许多稀疏矩阵操作的强大并行实现。然而，使用这些包需要更多的编程，它们的学习曲线更陡峭，并且更难安装和设置。对于大多数基本用例，SciPy 的 `sparse` 模块是最合适的选择，或者至少是一个合适的起点。

本章末尾简要探讨了使用 SciPy `sparse.csgraph` 模块和 NetworkX 库来表示和处理图。图可以表示为邻接矩阵，在许多应用中，邻接矩阵是非常稀疏的。因此，图和稀疏矩阵是紧密相关的主题。

## 导入模块

本章我们使用的主要模块是 SciPy 库中的 `sparse` 模块。我们假设该模块以 `sp` 名称导入，并且我们还需要显式导入其 `linalg` 子模块，以便通过 `sp.linalg` 访问它。

```
In [1]: import scipy.sparse as sp
In [2]: import scipy.sparse.linalg
```

> ¹ http://pysparse.sourceforge.net
² http://trilinos.org/packages/pytrilinos
³ 参见 http://www.mcs.anl.gov/petsc 及其 Python 绑定 https://bitbucket.org/petsc/petsc4py。

我们还需要 NumPy 库，我们通常以 `np` 名称导入，以及用于绘图的 Matplotlib 库：

```
In [3]: import numpy as np
In [4]: import matplotlib.pyplot as plt
```

本章最后一部分使用了 networkx 模块，我们以 `nx` 名称导入。

```
In [5]: import networkx as nx
```

## SciPy 中的稀疏矩阵

稀疏矩阵表示的基本思想是避免存储稀疏矩阵中过多的零。在稠密矩阵表示中，数组的所有元素连续存储，只需存储值就足够了，因为每个元素的行和列索引可以从数组中的位置隐式得知。然而，如果我们只存储非零元素，我们也必须存储每个元素的行和列索引。组织非零元素及其对应的行和列索引的存储方式有多种方法。这些方法有不同的优缺点，例如，创建矩阵的难易程度，以及更重要的，它们在实现稀疏矩阵数学运算方面的效率。SciPy 稀疏模块中可用的稀疏矩阵格式的总结和比较见表 10-1。

表 10-1. 表示稀疏矩阵的方法总结与比较

| 类型 | 描述 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| 坐标列表 (COO, sp.coo_matrix) | 非零值与其行和列一起存储在列表中。 | 构造简单，添加新元素高效。 | 元素访问效率低。不适合数学运算，如矩阵乘法。 |
| 列表的列表 (LIL, sp.lil_matrix) | 存储每行非零元素的列索引列表和对应的值列表。 | 支持切片操作。 | 不适合数学运算。 |
| 键字典 (DOK, sp.dok_matrix) | 非零值存储在字典中，以 (行, 列) 元组作为键。 | 构造简单，添加、删除和访问元素速度快。 | 不适合数学运算。 |
| 对角矩阵 (DIA, sp.dia_matrix) | 存储矩阵的对角线列表。 | 对对角矩阵高效。 | 不适合非对角矩阵。 |
| 压缩稀疏列 (CSC, sp.csc_matrix) 和压缩稀疏行 (CSR, sp.csr_matrix) | 将值与列或行索引数组一起存储。 | 构造相对复杂。 | 矩阵-向量乘法高效。 |
| 块稀疏矩阵 (BSR, cp.bsr_matrix) | 类似于 CSR，但用于具有稠密子矩阵的稀疏矩阵。 | 对其特定预期目的高效。 | 不适合通用用途。 |

## 第10章 ■ 稀疏矩阵与图

存储稀疏矩阵的一种简单直观的方法是，将列索引和行索引列表与非零值列表一起存储。这种格式称为*坐标列表格式*，在SciPy中缩写为COO。`sp.coo_matrix`类以这种格式表示稀疏矩阵。这种格式初始化起来非常直接。例如，对于矩阵

![](img/c21a613daf57e966c53c70908dccca0c_251_0.png)

我们可以轻松识别出非零值 $[A_{01} = 1, A_{13} = 2, A_{22} = 3, A_{30} = 4]$ 及其对应的行 $[0, 1, 2, 3]$ 和列 $[1, 3, 2, 0]$（注意这里我们使用了Python的零基索引）。要创建一个`sp.coo_matrix`对象，我们可以为值、行索引和列索引创建列表（或数组），并将它们传递给`sp.coo_matrix`。我们还可以选择使用`shape`参数指定数组的形状，这在非零元素不覆盖整个矩阵时很有用（例如，如果存在仅包含零的列或行，因此无法从行和列数组正确推断形状）。

```
In [6]: values = [1, 2, 3, 4]
In [7]: rows = [0, 1, 2, 3]
In [8]: cols = [1, 3, 2, 0]
In [9]: A = sp.coo_matrix((values, (rows, cols)), shape=[4, 4])
In [10]: A
Out[10]: <4x4 sparse matrix of type '<type 'numpy.int64'>'
                with 4 stored elements in Coordinate format>
```

结果是一个表示稀疏矩阵的数据结构。SciPy的`sparse`模块中所有稀疏矩阵表示共享几个通用属性，其中许多源自NumPy的`ndarray`对象。此类属性的示例包括`size`、`shape`、`dtype`和`ndim`，而所有稀疏矩阵表示共有的属性是`nnz`（非零元素数量）和`data`（非零值）。

```
In [11]: A.shape, A.size, A.dtype, A.ndim
Out[11]: ((4, 4), 4, dtype('int64'), 2)
In [12]: A.nnz, A.data
Out[12]: (4, array([1, 2, 3, 4]))
```

除了共享属性外，每种稀疏矩阵表示类型还有特定于存储每个非零值位置的属性。对于`sp.coo_matrix`对象，有`row`和`col`属性用于访问底层的行和列数组。

```
In [13]: A.row
Out[13]: array([0, 1, 2, 3], dtype=int32)
In [14]: A.col
Out[14]: array([1, 3, 2, 0], dtype=int32)
```

还有许多方法可用于操作稀疏矩阵对象。其中许多方法用于对矩阵应用数学函数，例如，逐元素数学方法如`sin`、`cos`、`arcsin`等；聚合方法如`min`、`max`、`sum`等；数学数组运算符如共轭（`conj`）和转置（`transpose`）等；以及用于计算稀疏矩阵之间或稀疏矩阵与稠密向量之间点积的`dot`（`*`运算符也表示稀疏矩阵的矩阵乘法）。更多详细信息，请参阅稀疏矩阵类的文档字符串（在表10-1中总结）。另一个重要的方法族用于在不同格式之间转换稀疏矩阵：例如，`tocoo`、`tocsr`、`tolil`等。还有将稀疏矩阵转换为NumPy `ndarray`和NumPy `matrix`对象（即稠密矩阵表示）的方法：`toarray`和`todense`。

例如，要将稀疏矩阵A分别从COO格式转换为CSR格式和NumPy数组，我们可以使用以下方法。

```
In [15]: A.tocsr()
Out[15]: <4x4 sparse matrix of type '<type 'numpy.int64'>'
         with 4 stored elements in Compressed Sparse Row format>
In [16]: A.toarray()
Out[16]: array([[0, 1, 0, 0],
               [0, 0, 0, 2],
               [0, 0, 3, 0],
               [4, 0, 0, 0]])
```

访问矩阵元素的明显方式，到目前为止已在许多不同上下文中使用过，是使用索引语法（例如，`A[1,2]`）、切片语法（例如，`A[1:3, 2]`）等。我们通常也可以对稀疏矩阵使用这种语法，但并非所有表示都支持索引和切片，即使支持，也可能不是高效的操作。特别是，为零值元素赋值可能代价高昂，因为它可能需要重新排列底层数据结构，具体取决于所使用的格式。要向稀疏矩阵增量添加新元素，LIL（`sp.lil_matrix`）格式是一个合适的选择，但另一方面，这种格式不适合算术运算。

在使用稀疏矩阵时，通常会面临这样的情况：不同的任务——如构建、更新和算术运算——在其他格式中处理最有效。在不同稀疏格式之间转换相对高效，因此在应用程序的不同部分切换不同格式很有用。因此，有效使用稀疏矩阵需要理解不同格式的实现方式及其适用场景。表10-1简要总结了SciPy的`sparse`模块中可用的稀疏矩阵格式的优缺点，并且使用转换方法，可以轻松地在不同格式之间切换。关于各种格式优点的更深入讨论，请参阅SciPy参考手册中的“稀疏矩阵”部分。

对于计算，SciPy的`sparse`模块中最重要的稀疏矩阵表示是CSR（压缩稀疏行）和CSC（压缩稀疏列）格式，因为它们非常适合高效的矩阵算术和线性代数应用。其他格式，如COO、LIL和DOK，主要用于构建和更新稀疏矩阵。一旦稀疏矩阵准备好进行计算，最好将其转换为CSR或CSC格式，分别使用`tocsr`或`tocsc`方法。

在CSR格式中，非零值（`data`）与一个包含每个值的列索引（`indices`）的数组以及另一个存储每行列索引数组偏移量（`indptr`）的数组一起存储。例如，考虑以下矩阵：

![](img/c21a613daf57e966c53c70908dccca0c_252_0.png)

这里的非零值是[1, 2, 3, 4, 5, 6, 7, 8, 9]（`data`），第一行非零值对应的*列索引*是[0, 1]，第二行[1, 2]，第三行[2, 3]，第四行[0, 2, 3]。将这些列索引列表连接起来得到`indices`数组[0, 1, 1, 2, 2, 3, 0, 2, 3]。为了跟踪此列索引数组中的哪些行条目对应，我们可以在第二个数组中存储每行的起始位置。第一行的列索引是元素0到1，第二行元素2到3，第三行元素4到5，最后第四行元素6到9。将起始索引收集到一个数组中得到[0, 2, 4, 6]。为了实现方便，我们还在该数组末尾添加了非零元素的总数，这导致`indptr`数组为[0, 2, 4, 6, 9]。以下代码创建一个对应于矩阵A的稠密NumPy数组，使用`sp.csr_matrix`将其转换为CSR矩阵，然后显示`data`、`indices`和`indptr`属性。

```
In [17]: A = np.array([[1, 2, 0, 0], [0, 3, 4, 0], [0, 0, 5, 6], [7, 0, 8, 9]])
   ...: A
Out[17]: array([[1, 2, 0, 0],
               [0, 3, 4, 0],
               [0, 0, 5, 6],
               [7, 0, 8, 9]])
In [18]: A = sp.csr_matrix(A)
In [19]: A.data
Out[19]: array([1, 2, 3, 4, 5, 6, 7, 8, 9], dtype=int64)
In [20]: A.indices
Out[20]: array([0, 1, 1, 2, 2, 3, 0, 2, 3], dtype=int32)
In [21]: A.indptr
Out[21]: array([0, 2, 4, 6, 9], dtype=int32)
```

使用这种存储方案，索引为i的行中的非零元素存储在`data`数组中索引`indptr[i]`和`indptr[i+1]-1`之间，这些元素的列索引存储在`indices`数组的相同索引处。例如，索引i=2的第三行中的元素从`indptr[2]=4`开始，到`indptr[3]-1=5`结束，这给出了元素值`data[4]=5`和`data[5]=6`，以及列索引`indices[4]=2`和`indices[5]=3`。因此，A[2, 2] = 5 且 A[2, 3] = 6（使用零基索引表示法）。

```
In [22]: i = 2
In [23]: A.indptr[i], A.indptr[i+1]-1
Out[23]: (4, 5)
In [24]: A.indices[A.indptr[i]:A.indptr[i+1]]
Out[24]: array([2, 3], dtype=int32)
In [25]: A.data[A.indptr[i]:A.indptr[i+1]]
Out[25]: array([5, 6], dtype=int64)
In [26]: A[2, 2], A[2,3]  # check
Out[26]: (5, 6)
```

虽然CSR存储方法不如COO、LIL或DOK直观，但它非常适合实现矩阵算术和线性代数运算。因此，与CSC格式一起，它是稀疏矩阵计算中使用的主要格式。CSC格式与CSR几乎相同，只是使用行索引和列指针代替列索引和行指针（即列和行的角色互换）。

### 创建稀疏矩阵的函数

如本章前面的示例所示，构建稀疏矩阵的一种方法是为特定的稀疏矩阵格式准备数据结构，并将这些传递给相应稀疏矩阵类的构造函数。虽然这种方法有时是合适的，但从预定义的模板矩阵组合稀疏矩阵通常更方便。`sp.sparse`模块提供了多种函数用于

## 第10章 ■ 稀疏矩阵与图

生成此类矩阵的函数包括：`sp.eye` 用于创建对角线上为1的对角稀疏矩阵（可选地偏离主对角线），`sp.diags` 用于创建沿对角线具有指定模式的对角矩阵，`sp.kron` 用于计算两个稀疏矩阵的克罗内克（张量）积，以及 `bmat`、`vstack` 和 `hstack`，分别用于从稀疏分块矩阵构建稀疏矩阵，以及垂直和水平堆叠稀疏矩阵。

例如，在许多应用中，稀疏矩阵具有对角形式。要创建一个大小为 $10 \times 10$、具有主对角线以及上对角线和下对角线的稀疏矩阵，我们可以使用三次 `sp.eye` 调用，并通过 `k` 参数指定偏离主对角线的偏移量。

```
In [27]: N = 10
In [28]: A = sp.eye(N, k=1) - 2 * sp.eye(N) + sp.eye(N, k=-1)
In [29]: A
Out[29]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
         with 28 stored elements in Compressed Sparse Row format>
```

默认情况下，生成的对象是 CSR 格式的稀疏矩阵，但使用 `format` 参数，我们可以指定任何其他稀疏矩阵格式。format 参数的值应为字符串，例如 'csr'、'csc'、'lil' 等。`sp.sparse` 中所有创建稀疏矩阵的函数都接受此参数。例如，在前面的例子中，我们可以通过指定模式 $[1, -2, 1]$（前一个表达式中 `sp.eye` 函数的系数）和相应的主对角线偏移量 $[1, 0, -1]$，使用 `sp.diags` 生成相同的矩阵。如果我们希望生成的稀疏矩阵为 CSC 格式，可以设置 `format='csc'`。

```
In [30]: A = sp.diags([1, -2, 1], [1, 0, -1], shape=[N, N], format='csc')
In [31]: A
Out[31]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
         with 28 stored elements in Compressed Sparse Column format>
```

使用稀疏矩阵格式而非稠密矩阵的优势在处理大型矩阵时显现出来。稀疏矩阵本质上是大型的，因此，例如通过在终端打印其元素来可视化矩阵可能具有挑战性。Matplotlib 提供了 `spy` 函数，这是可视化稀疏矩阵结构的宝贵工具。它可作为 `pyplot` 模块中的函数或 `Axes` 实例的方法使用。将其应用于先前定义的 `A` 矩阵，得到如图 10-1 所示的结果。

```
In [32]: fig, ax = plt.subplots()
   ...: ax.spy(A)
```

![](img/c21a613daf57e966c53c70908dccca0c_255_0.png)

**图 10-1.** *稀疏矩阵的结构，非零元素仅位于最靠近主对角线的两条对角线以及主对角线本身上*

稀疏矩阵也常与张量积空间相关联。对于此类情况，我们可以使用 `sp.kron` 函数从其较小的组成部分组合稀疏矩阵。例如，要创建 A 与矩阵

$$B = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix},$$

的张量积的稀疏矩阵，我们可以使用 `sp.kron(A, B)`：

```
In [33]: B = sp.diags([1, 1], [-1, 1], shape=[3,3])
In [34]: C = sp.kron(A, B)
In [35]: fig, (ax_A, ax_B, ax_C) = plt.subplots(1, 3, figsize=(12, 4))
   ...: ax_A.spy(A)
   ...: ax_B.spy(B)
   ...: ax_C.spy(C)
```

作为比较，让我们绘制 *A*、*B* 和 *C* 的稀疏矩阵结构；结果如图 10-2 所示。有关使用 `sp.sparse` 模块构建稀疏矩阵的更多详细信息，请参阅其文档字符串和 SciPy 参考手册中的“稀疏矩阵”部分。

![](img/c21a613daf57e966c53c70908dccca0c_256_0.png)

### 稀疏线性代数函数

稀疏矩阵的主要应用是对使用稠密矩阵表示难以处理或效率低下的大型矩阵执行线性代数运算。SciPy 稀疏模块包含一个 linalg 子模块，实现了许多线性代数例程。并非所有线性代数运算都适用于稀疏矩阵。在某些情况下，稀疏矩阵版本运算的行为需要与稠密对应物进行修改。因此，稀疏线性代数模块 `scipy.sparse.linalg` 和稠密线性代数模块 `scipy.linalg` 之间存在若干差异。例如，稠密问题的特征值求解器通常计算并返回所有特征值和特征向量。这对于稀疏矩阵是不可行的，因为存储大小为 N × N 的稀疏矩阵 A 的所有特征向量通常相当于存储一个大小为 N × N 的稠密矩阵。相反，稀疏特征值求解器通常给出少数特征值和特征向量，例如具有最小或最大特征值的那些。一般来说，稀疏矩阵方法必须保持计算中涉及的矩阵的稀疏性才能高效。一个通常不保持稀疏性的运算示例是矩阵求逆，因此应尽可能避免使用。

### 线性方程组

稀疏矩阵最重要的应用可以说是求解形式为 Ax = b 的线性方程组，其中 A 是稀疏矩阵，x 和 b 是稠密向量。SciPy 的 `sparse.linalg` 模块为此类问题提供了直接和迭代求解器（`sp.linalg.spsolve`），以及分解矩阵 A 的方法，例如使用 LU 分解（`sp.linalg.splu`）和不完全 LU 分解（`sp.linalg.spilu`）。例如，考虑问题 Ax = b，其中 A 是前文讨论的三对角矩阵，b 是填充了负一的稠密向量（有关此方程的物理解释，请参见第 11 章）。要解决系统大小为 10 × 10 的此问题，首先创建稀疏矩阵 A 和稠密向量 b。

```
In [36]: N = 10
In [37]: A = sp.diags([1, -2, 1], [1, 0, -1], shape=[N, N], format='csc')
In [38]: b = -np.ones(N)
```

现在，要使用 SciPy 提供的直接求解器求解方程组，我们可以使用以下代码。

```
In [39]: x = sp.linalg.spsolve(A, b)
In [40]: x
Out[40]: array([  5.,   9.,  12.,  14.,  15.,  15.,  14.,  12.,   9.,   5.])
```

解向量是一个稠密的 NumPy 数组。作为比较，我们也可以使用 NumPy 中的稠密直接求解器 `np.linalg.solve`（或类似地，使用 `scipy.linalg.solve`）来解决此问题。要使用稠密求解器，我们需要使用 `A.todense()` 将稀疏矩阵 A 转换为稠密数组。

```
In [41]: np.linalg.solve(A.todense(), b)
Out[41]: array([  5.,   9.,  12.,  14.,  15.,  15.,  14.,  12.,   9.,   5.])
```

正如预期的那样，结果与从稀疏求解器获得的结果一致。对于像这样的小问题，使用稀疏矩阵几乎没有优势，但随着系统规模的增加，使用稀疏矩阵和稀疏求解器的优点变得明显。对于这个特定问题，稀疏方法优于稠密方法的阈值系统大小约为 $N = 100$，如图 10-3 所示。虽然确切的阈值因问题、硬件和软件版本而异，但这种行为对于矩阵 $A$ 足够稀疏的问题是典型的。⁵

![](img/c21a613daf57e966c53c70908dccca0c_257_0.png)

**图 10-3.** *求解一维泊松问题的稀疏方法与稠密方法的性能比较，作为问题规模的函数*

`spsolve` 接口的替代方案是使用 `sp.sparse.splu` 或 `sp.sparse.spilu`（不完全 LU 分解）显式计算 LU 分解。这些函数返回一个包含 $L$ 和 $U$ 因子的对象，并具有一个方法，用于在给定向量 $b$ 的情况下求解 $LUx = b$。当必须为多个向量 $b$ 求解 $Ax = b$ 时，这特别有用。例如，先前使用的矩阵 $A$ 的 LU 分解使用以下代码计算。

```
In [42]: lu = sp.linalg.splu(A)
In [43]: lu.L
Out[43]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
        with 20 stored elements in Compressed Sparse Column format>
```

## 第10章 ■ 稀疏矩阵与图

```
In [44]: lu.U
Out[44]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
          with 20 stored elements in Compressed Sparse Column format>
```

一旦获得LU分解，我们就可以使用`lu`对象的`solve`方法高效地求解方程 $LUx = b$。

```
In [45]: x = lu.solve(b)
In [46]: x
Out[46]: array([  5.,   9.,  12.,  14.,  15.,  15.,  14.,  12.,   9.,   5.])
```

稀疏矩阵的一个重要考虑因素是，与矩阵 $A$ 相比，$A$ 的LU分解可能会在 $L$ 和 $U$ 中引入新的非零元素，从而使 $L$ 和 $U$ 的稀疏性降低。存在于 $L$ 或 $U$ 中但不在 $A$ 中的元素称为填充元。如果填充元数量很大，使用稀疏矩阵的优势可能会丧失。虽然没有完全消除填充元的解决方案，但通常可以通过置换 $A$ 的行和列来减少填充元，使得LU分解的形式为 $P_r A P_c = LU$，其中 $P_r$ 和 $P_c$ 分别是行置换矩阵和列置换矩阵。有几种这样的置换方法可用。`spsolve`、`splu` 和 `spilu` 函数都接受 `permc_spec` 参数，该参数可以取值 `NATURAL`、`MMD_ATA`、`MMD_AT_PLUS_A` 或 `COLAMD`，表示这些方法内置的不同置换方法。`splu` 和 `spilu` 返回的对象考虑了这种置换，并且置换向量可通过 `perm_c` 和 `perm_r` 属性获得。由于这些置换，`lu.L` 和 `lu.U` 的乘积并不直接等于 $A$，要从 `lu.L` 和 `lu.U` 重建 $A$，我们还需要撤销行和列置换。

```
In [47]: def sp_permute(A, perm_r, perm_c):
    ...:     """ permute rows and columns of A """
    ...:     M, N = A.shape
    ...:     # row permutation matrix
    ...:     Pr = sp.coo_matrix((np.ones(M), (perm_r, np.arange(N)))).tocsr()
    ...:     # column permutation matrix
    ...:     Pc = sp.coo_matrix((np.ones(M), (np.arange(M), perm_c))).tocsr()
    ...:     return Pr.T * A * Pc.T
In [48]: lu.L * lu.U - A  # != 0
Out[48]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
          with 8 stored elements in Compressed Sparse Column format>
In [49]: sp_permute(lu.L * lu.U, lu.perm_r, lu.perm_c) - A  # == 0
Out[49]: <10x10 sparse matrix of type '<class 'numpy.float64'>'
          with 0 stored elements in Compressed Sparse Column format>
```

默认情况下，SciPy中的直接稀疏线性求解器使用SuperLU包。SciPy中可以使用的另一个稀疏矩阵求解器是UMFPACK 7包。但是，该包未与SciPy捆绑，需要安装 `scikit-umfpack` Python库。如果 `scikit-umfpack` 可用，并且 `sp.linalg.spsolve` 函数的 `use_umfpack` 参数为 `True`，则使用UMFPACK代替SuperLU。SuperLU或UMFPACK哪个性能更好因问题而异，因此值得为任何给定问题安装并测试两者。

`sp.spsolve` 函数是直接求解器的接口，其内部执行矩阵分解。另一种方法是使用源自优化的迭代方法。SciPy的 `sparse.linalg` 模块包含用于迭代求解稀疏线性问题的多个函数：例如，`bicg`（双共轭梯度法）、**bicgstab**（双共轭梯度稳定法）、**cg**（共轭梯度法）、**gmres**（广义最小残差法）和 **lgmres**（宽松广义最小残差法）。这些函数（以及其他一些函数）可以通过以A和b作为参数调用函数来求解问题 $Ax = b$。它们都返回一个元组 (x, info)，其中x是解，info包含关于求解过程的附加信息（info=0表示成功，正值表示收敛错误，负值表示输入错误）。以下是一个示例。

```
In [50]: x, info = sp.linalg.bicgstab(A, b)
In [51]: x
Out[51]: array([  5.,   9.,  12.,  14.,  15.,  15.,  14.,  12.,   9.,   5.])
In [52]: x, info = sp.linalg.lgmres(A, b)
In [53]: x
Out[53]: array([  5.,   9.,  12.,  14.,  15.,  15.,  14.,  12.,   9.,   5.])
```

此外，每个迭代求解器都接受其求解器相关的参数。有关详细信息，请参阅每个函数的文档字符串。对于大型问题，迭代求解器可能比直接求解器具有优势，因为直接求解器可能由于不希望的填充元而需要过多的内存使用。相比之下，迭代求解器只需要评估稀疏矩阵-向量乘法，因此不会受到填充元问题的影响。另一方面，对于许多问题，它们可能收敛缓慢，尤其是在没有充分预处理的情况下。

### 特征值问题

稀疏特征值和奇异值问题可以分别使用 **sp.linalg.eigs** 和 **sp.linalg.svds** 函数求解。对于实对称或复Hermitian矩阵，特征值（在这种情况下是实数）和特征向量也可以使用 **sp.linalg.eigsh** 计算。这些函数不计算所有特征值或奇异值，而是计算给定数量的特征值和向量（默认为六个）。使用这些函数的关键字参数 `k`，我们可以定义应计算多少个特征值和向量。我们可以使用 `which` 关键字参数指定要计算的k值。`eigs` 的选项包括最大幅值 LM、最小幅值 SM、最大实部 LR、最小实部 SR、最大虚部 LI 和最小虚部 SI。对于 `svds`，只有 LM 和 SM 可用。

例如，要计算一维泊松问题（系统大小为10x10）的稀疏矩阵的最低四个特征值，我们可以使用 **sp.linalg.eigs(A, k=4, which='LM')**。

```
In [54]: N = 10
In [55]: A = sp.diags([1, -2, 1], [1, 0, -1], shape=[N, N], format='csc')
In [56]: evals, evecs = sp.linalg.eigs(A, k=4, which='LM')
In [57]: evals
Out[57]: array([-3.91898595+0.j, -3.68250707+0.j, -3.30972147+0.j, -2.83083003+0.j])
```

**sp.linalg.eigs**（和 **sp.linalg.eigsh**）的返回值是一个元组 (evals, evecs)，其第一个元素是特征值数组（evals），第二个元素是形状为 $N \times k$ 的数组（evecs），其列是与evals中 $k$ 个特征值对应的特征向量。因此，期望A与evecs中某一列的点积等于evecs中同一列乘以evals中相应的特征值。我们可以直接确认这确实是这种情况。

```
In [58]: np.allclose(A.dot(evecs[:,0]), evals[0] * evecs[:,0])
Out[58]: True
```

对于这个特定示例，稀疏矩阵A是对称的，因此我们可以使用 `sp.linalg.eigsh` 代替 `sp.linalg.eigs`，并由此获得一个具有实数值元素的特征值数组。

```
In [59]: evals, evecs = sp.linalg.eigsh(A, k=4, which='LM')
In [60]: evals
Out[60]: array([-3.91898595, -3.68250707, -3.30972147, -2.83083003])
```

将 `which='LM'`（最大幅值）参数更改为 `which='SM'`（最小幅值），会获得一组不同的特征值和向量（那些幅值最小的）。

```
In [61]: evals, evecs = sp.linalg.eigs(A, k=4, which='SM')
In [62]: evals
Out[62]: array([-0.08101405+0.j, -0.31749293+0.j, -0.69027853+0.j, 1.1691699+0.j])
In [63]: np.real(evals).argsort()
Out[63]: array([3, 2, 1, 0])
```

请注意，尽管我们在上一个示例中请求并获得了四个幅值最小的特征值，但这些特征值和向量彼此之间不一定排序（尽管在这种情况下是排序的）。获得排序后的特征值通常是可取的，这可以通过一个使用NumPy的 `argsort` 方法对特征值进行排序的小而方便的包装函数轻松实现。让我们给出这样一个函数 `sp_eigs_sorted`，它返回按特征值实部排序的特征值和特征向量。

```
In [64]: def sp_eigs_sorted(A, k=6, which='SR'):
    ...:     """ compute and return eigenvalues sorted by the real part """
    ...:     evals, evecs = sp.linalg.eigs(A, k=k, which=which)
    ...:     idx = np.real(evals).argsort()
    ...:     return evals[idx], evecs[idx]
In [65]: evals, evecs = sp_eigs_sorted(A, k=4, which='SM')
In [66]: evals
Out[66]: array([-1.16916997+0.j, -0.69027853+0.j, -0.3174929+0.j, -0.0810140+0.j])
```

作为一个使用 `sp.linalg.eigs` 和包装函数 `sp_eigs_sorted` 的不太简单的示例，考虑随机稀疏矩阵 $M_1$ 和 $M_2$ 的线性组合 $(1-x)M_1 + xM_2$ 的最低特征值谱。我们可以使用 `sp.rand` 函数生成两个随机稀疏矩阵，并通过重复使用 `sp_eigs_sorted` 来查找不同 $x$ 值下 $(1-x)M_1 + xM_2$ 矩阵的最小25个特征值，我们可以构建一个矩阵 `evals_mat`，其中包含作为 $x$ 函数的特征值。

以下使用区间 $[0, 1]$ 中的50个 $x$ 值。

```
In [67]: N = 100
In [68]: x_vec = np.linspace(0, 1, 50)
In [69]: M1 = sp.rand(N, N, density=0.2)
In [70]: M2 = sp.rand(N, N, density=0.2)
In [71]: evals_mat = np.array(
    ...:     [sp_eigs_sorted((1-x)*M1 + x*M2, k=25)[0] for x in x_vec])
```

一旦计算出作为 $x$ 函数的特征值矩阵 `evals_mat`，我们就可以绘制特征值谱。结果如图10-4所示，由于矩阵 $M_1$ 和 $M_2$ 的随机性，这是一个复杂的特征值谱。

In [72]: fig, ax = plt.subplots(figsize=(8, 4))
...: for idx in range(evals_mat.shape[1]):
...:     ax.plot(x_vec, np.real(evals_mat[:,idx]), lw=0.5)
...: ax.set_xlabel(r"$x$", fontsize=16)
...: ax.set_ylabel(r"eig.vals. of $(1-x)M_1+xM_2$", fontsize=16)

![](img/c21a613daf57e966c53c70908dccca0c_261_0.png)

**图 10-4.** 稀疏矩阵 $(1-x)M_1+xM_2$ 的最低25个特征值的谱图，其中 $M_1$ 和 $M_2$ 是两个随机矩阵，横轴为 $x$。

## 图与网络

将图表示为邻接矩阵是稀疏矩阵的另一个重要应用。在邻接矩阵中，一个元素描述了图中哪些节点相互连接。因此，如果每个节点只与一小部分其他节点相连，那么邻接矩阵就是稀疏的。SciPy `sparse` 模块中的 `csgraph` 模块提供了处理此类图的函数，包括使用不同方法（例如，广度优先和深度优先遍历）遍历图的方法，以及计算图中节点间最短路径等方法。有关此模块的更多信息，请参阅其文档字符串：`help(sp.csgraph)`。

对于更全面的图处理框架，可以使用 NetworkX Python 库。它提供了创建和操作无向图和有向图的工具，并实现了许多图算法，例如查找图中节点间的最小路径。这里，假设 NetworkX 库以 `nx` 为名导入。使用此库，我们可以通过实例化 `nx.Graph` 类的对象来创建一个无向图。任何可哈希的 Python 对象都可以作为节点存储在图对象中，这使其成为一种非常灵活的数据结构。然而，在以下示例中，仅使用整数和字符串作为节点标签的图对象。表 10-2 提供了用于创建图以及向图对象添加节点和边的函数摘要。

第 10 章 ■ 稀疏矩阵与图

### 表 10-2. 使用 NetworkX 进行基本图构建的对象和方法摘要

| 对象/方法 | 描述 |
| :--- | :--- |
| nx.Graph | 用于表示无向图的类。 |
| nx.DiGraph | 用于表示有向图的类。 |
| nx.MultiGraph | 用于表示支持多条边的无向图的类。 |
| nx.MultiDiGraph | 用于表示支持多条边的有向图的类。 |
| add_node | 向图中添加一个节点。期望一个节点标签（例如，字符串或可哈希对象）作为参数。 |
| add_nodes_from | 添加多个节点。期望一个节点标签的列表（或可迭代对象）作为参数。 |
| add_edge | 添加一条边。期望两个节点参数，并在这些节点之间创建一条边。 |
| add_edges_from | 添加多条边。期望一个节点标签元组的列表（或可迭代对象）。 |
| add_weighted_edges_from | 添加带有权重因子的多条边。期望一个元组的列表（或可迭代对象），每个元组包含两个节点标签和权重因子。 |

例如，我们可以使用 `nx.Graph()` 创建一个具有整数节点数据的简单图，并使用 `add_node` 方法或 `add_nodes_from` 一次性添加多个节点。`nodes` 方法返回一个节点的迭代器对象，称为 `NodeView`。

```
In [73]: g = nx.Graph()
In [74]: g.add_node(1)
In [75]: g.nodes()
Out[75]: NodeView((1,))
In [76]: g.add_nodes_from([3, 4, 5])
In [77]: g.nodes()
Out[77]: NodeView((1, 3, 4, 5))
```

要连接节点，我们可以使用 `add_edge` 添加边。将要连接的两个节点的标签作为参数传递。要添加多条边，我们可以使用 `add_edges_from`，并向其传递一个要连接的节点元组列表。`edges` 方法返回一个边的迭代器对象，称为 `EdgeView`。

```
In [78]: g.add_edge(1, 2)
In [79]: g.edges()
Out[79]: EdgeView([(1, 2)])
In [80]: g.add_edges_from([(3, 4), (5, 6)])
In [81]: g.edges()
Out[81]: EdgeView([(1, 2), (3, 4), (5, 6)])
```

要表示节点之间带有相关权重（例如，距离）的边，我们可以使用 `add_weighted_edges_from`，向其传递一个元组列表，每个元组除了两个节点外，还包含每条边的权重因子。调用 `edges` 方法时，我们可以额外给出参数 `data=True`，以指示结果视图中也应包含边数据。

```
In [82]: g.add_weighted_edges_from([(1, 3, 1.5), (3, 5, 2.5)])
In [83]: g.edges(data=True)
Out[83]: EdgeDataView([(1, 2, {}),
                      (1, 3, {'weight': 1.5}),
                      (3, 4, {}),
                      (3, 5, {'weight': 2.5}),
                      (5, 6, {})])
```

请注意，如果我们添加的边连接的节点在图中尚不存在，它们会被无缝地添加。例如，在以下代码中，在节点 6 和 7 之间添加一条带权重的边。节点 7 之前在图中不存在，但在添加边时，它会被自动创建并添加。

```
In [84]: g.add_weighted_edges_from([(6, 7, 1.5)])
In [85]: g.nodes()
Out[85]: NodeView((1, 3, 4, 5, 2, 6, 7))
In [86]: g.edges()
Out[86]: EdgeView([(1, 2), (1, 3), (3, 4), (3, 5), (5, 6), (6, 7)])
```

掌握了这些基础知识后，我们可以看一个更复杂的图示例。以下代码从一个名为 `tokyo-metro.json` 的 JSON 文件（随代码清单提供）中存储的数据集构建一个图，我们使用 Python 标准库模块 `json` 加载它。

```
In [87]: import json
In [88]: with open("tokyo-metro.json") as f:
    ...:     data = json.load(f)
```

加载 JSON 文件的结果是一个字典 `data`，其中包含地铁线路描述。每条线路都有一个站点间旅行时间列表 (`travel_times`)、到其他线路的可能换乘点 (`transfer`) 以及线路颜色。

```
In [89]: data.keys()
Out[89]: dict_keys(['C', 'T', 'N', 'F', 'Z', 'M', 'G', 'Y', 'H'])
In [90]: data["C"]
Out[90]: {'color': '#149848',
         'transfers': [['C3', 'F15'], ['C4', 'Z2'], ...],
         'travel_times': [['C1', 'C2', 2], ['C2', 'C3', 2], ...]}
```

这里 `travel_times` 列表的格式是 `[['C1', 'C2', 2], ['C2', 'C3', 2], ...]`，表示在站点 C1 和 C2 之间旅行需要 2 分钟，在 C2 和 C3 之间旅行需要 2 分钟，依此类推。`transfers` 列表的格式是 `[['C3', 'F15'], ...]`，表示可以在 C 线的 C3 站换乘到 F 线的 F15 站。`travel_times` 和 `transfers` 直接适用于传递给 `add_weighted_edges_from` 和 `add_edges_from`，我们可以通过遍历每条地铁线路字典并调用这些方法，轻松创建一个表示地铁网络的图。

```
In [91]: g = nx.Graph()
    ...: for line in data.values():
    ...:     g.add_weighted_edges_from(line["travel_times"])
    ...:     g.add_edges_from(line["transfers"])
```

7 有关 JSON 格式和 `json` 模块的更多信息，请参见第 18 章。

第 10 章 ■ 稀疏矩阵与图

线路换乘边没有边权重，因此我们首先通过向每条边添加一个新的布尔属性 `transfer` 来标记所有换乘边。

```
In [92]: for n1, n2 in g.edges():
    ...:     g[n1][n2]["transfer"] = "weight" not in g[n1][n2]
```

接下来，为了绘图目的，创建两个边列表，分别包含换乘边和列车行驶边，并创建一个列表，其中包含网络中每个节点对应的颜色。

```
In [93]: on_foot = [e for e in g.edges() if g.get_edge_data(*e)["transfer"]]
In [94]: on_train = [e for e in g.edges() if not g.get_edge_data(*e)["transfer"]]
In [95]: colors = [data[n[0].upper()]["color"] for n in g.nodes()]
```

为了可视化该图，我们可以使用 NetworkX 库中基于 Matplotlib 的绘图例程：使用 `nx.draw` 绘制每个节点，使用 `nx.draw_networkx_labels` 绘制节点标签，使用 `nx.draw_networkx_edges` 绘制边。调用 `nx.draw_networkx_edges` 两次，分别传入换乘边 (`on_foot`) 和列车行驶边 (`on_train`) 的边列表，并使用 `edge_color` 参数将链接分别着色为蓝色和黑色。绘图函数的 `pos` 参数决定了图的布局。使用 `networkx.drawing.nx_agraph` 中的 `graphviz_layout` 函数来布局节点。所有绘图函数也通过 `ax` 参数接受一个 Matplotlib axes 实例。生成的图如图 10-5 所示。

```
In [96]: fig, ax = plt.subplots(1, 1, figsize=(14, 10))
    ...: pos = nx.drawing.nx_agraph.graphviz_layout(g, prog="neato")
    ...: nx.draw(g, pos, ax=ax, node_size=200, node_color=colors)
    ...: nx.draw_networkx_labels(g, pos=pos, ax=ax, font_size=6)
    ...: nx.draw_networkx_edges(g, pos=pos, ax=ax, edgelist=on_train, width=2)
    ...: nx.draw_networkx_edges(
    ...:     g, pos=pos, ax=ax, edgelist=on_foot, edge_color="blue")
```

## 第10章 ■ 稀疏矩阵与图

![](img/c21a613daf57e966c53c70908dccca0c_265_0.png)

**图 10-5.** *东京地铁站网络图*

一旦网络构建完成，我们就可以使用 NetworkX 库提供的众多图算法来分析网络。例如，要计算每个节点的度（即连接到该节点的边数），可以使用 `degree` 方法（此处，输出结果被截断以节省空间）。

```
In [97]: g.degree()
Out[97]: DegreeView({'Y8': 3, 'N18': 2, 'M24': 2, 'G15': 3, 'C18': 3, ... })
```

对于这个图，节点的度可以解释为连接到某个车站的线路数：一个车站连接的地铁线路越多，其对应节点的度就越高。我们可以轻松地使用 `degree` 方法和 `max` 函数来搜索网络中连接度最高的车站，找到最高的度值。接下来，遍历 `degree` 方法的结果，并选择具有最大度值（在此网络中为6）的节点。

```
In [98]: d_max = max(d for (n, d) in g.degree())
In [99]: [(n, d) for (n, d) in g.degree() if d == d_max]
Out[99]: [('N7', 6), ('G5', 6), ('Y16', 6), ('M13', 6), ('Z4', 6)]
```

结果显示，连接度最高的车站是N线的7号站、G线的5号站等等。所有这些线路都在同一个车站（永田町站）交汇。我们还可以使用 `nx.shortest_path` 计算网络中两点之间的最短路径。例如，以下代码查找从Y24到C19的最佳旅行路线（假设没有等待时间且换乘瞬时完成）。

```
In [100]: p = nx.shortest_path(g, "Y24", "C19")
In [101]: p
Out[101]: ['Y24', 'Y23', 'Y22', 'Y21', 'Y20', 'Y19', 'Y18', 'C9', 'C10', 'C11',
          'C12', 'C13', 'C14', 'C15', 'C16', 'C17', 'C18', 'C19']
```

给定这样一条路径，我们也可以通过累加路径中相邻节点的权重属性来直接计算旅行时间。

```
In [102]: np.sum([g[p[n]][p[n+1]]["weight"]
     ...:           for n in range(len(p)-1) if "weight" in g[p[n]][p[n+1]]])
Out[102]: 35
```

结果表明，从Y24到C19需要35分钟。由于换乘节点没有关联的权重，因此实际上假设了列车换乘是瞬时完成的。假设列车换乘大约需要5分钟可能是合理的。为了在最短路径和旅行时间计算中考虑这一点，我们可以更新换乘节点并为每个添加权重5。为此，使用 `copy` 方法创建图的副本，遍历所有边，并更新那些 `transfer` 属性设置为 `True` 的边。

```
In [103]: h = g.copy()
In [104]: for n1, n2 in h.edges():
     ...:     if h[n1][n2]["transfer"]:
     ...:         h[n1][n2]["weight"] = 5
```

使用新图重新计算路径和旅行时间，可以得到更现实的旅行时间估计。

```
In [105]: p = nx.shortest_path(h, "Y24", "C19")
In [106]: p
Out[106]: ['Y24', 'Y23', 'Y22', 'Y21', 'Y20', 'Y19', 'Y18', 'C9', 'C10', 'C11', 'C12',
          'C13', 'C14', 'C15', 'C16', 'C17', 'C18', 'C19']
In [107]: np.sum([h[p[n]][p[n+1]]["weight"] for n in range(len(p)-1)])
Out[107]: 40
```

通过这种方法，我们可以计算网络中任意节点之间的最优路径和旅行时间。例如，我们可以计算Z1和H16之间的最短路径和旅行时间（32分钟）。

```
In [108]: p = nx.shortest_path(h, "Z1", "H16")
In [109]: np.sum([h[p[n]][p[n+1]]["weight"] for n in range(len(p)-1)])
Out[109]: 32
```

NetworkX 的图表示可以使用 `nx.to_scipy_sparse_array` 转换为 SciPy 稀疏矩阵形式的邻接矩阵，之后我们也可以使用 `sp.csgraph` 模块中的例程来分析图。作为示例，让我们将东京地铁图转换为邻接矩阵，并计算其逆Cuthill-McKee排序（使用 `sp.csgraph.reverse_cuthill_mckee`，这是一种减少矩阵元素到对角线最大距离的重排序），并使用此排序对矩阵进行置换。使用 Matplotlib 的 `spy` 函数绘制两个矩阵的结果，如图10-6所示。

```
In [110]: A = nx.to_scipy_sparse_array(g)
In [111]: A
Out[111]: <184x184 sparse matrix of type '<class 'numpy.int64'>'
                with 486 stored elements in Compressed Sparse Row format>
In [112]: perm = sp.csgraph.reverse_cuthill_mckee(A)
In [113]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 4))
    ...: ax1.spy(A, markersize=2)
    ...: ax2.spy(sp_permute(A, perm, perm), markersize=2)
```

![](img/c21a613daf57e966c53c70908dccca0c_267_0.png)

## 总结

本章介绍了存储稀疏矩阵的常用方法，并回顾了如何使用 SciPy **sparse** 模块中的稀疏矩阵类来表示这些矩阵。它还回顾了 SciPy **sparse** 模块中的稀疏矩阵构造函数和 **sparse.linalg** 中的稀疏线性代数例程。为了补充 SciPy 内置的线性代数例程，本章简要讨论了 **scikit-umfpack** 扩展包，它使 UMFPACK 求解器可用于 SciPy。SciPy 中的稀疏矩阵库功能多样且使用非常方便。它还提供了良好的性能，因为它使用了高效的底层库进行线性代数运算（SuperLU 或 UMFPACK）。对于需要并行化以将工作负载分配到多个核心甚至多台计算机的大规模问题，PETSc 和 Trilinos 框架（两者都有 Python 接口）提供了在高性能应用中使用 Python 进行稀疏矩阵和稀疏线性代数运算的途径。本章还介绍了使用 SciPy **sparse.csgraph** 和 NetworkX 库的图表示和处理。

## 延伸阅读

T. Davis 的 *Direct Methods for Sparse Linear Systems* (SIAM, 2006) 对稀疏矩阵和稀疏线性方程组的直接求解器进行了良好且易于理解的介绍。W. H. Press 的 *Numerical Recipes in C: The Art of Scientific Computing* (Cambridge University Press, 2007) 对稀疏矩阵和方法进行了详细讨论。关于网络和图论的全面介绍，请参阅 M. Newman 的 *Networks: An Introduction* (Oxford, 2010)。

# 第11章

## 偏微分方程

偏微分方程（PDEs）是多变量微分方程，其中涉及多个因变量的导数。也就是说，方程中的导数是*偏*导数。它们是第9章中涵盖的常微分方程的推广。从概念上讲，常微分方程和偏微分方程之间的差异很小，但处理常微分方程和偏微分方程所需的计算技术非常不同，并且求解偏微分方程通常计算量要大得多。大多数数值求解偏微分方程的技术都基于在偏微分方程中出现的每个独立变量上对问题进行离散化，从而将问题重新表述为代数形式。这通常会导致非常大规模的线性代数问题。将偏微分方程重新表述为代数形式的两种常见技术是有限差分法（FDMs），其中问题中的导数用其有限差分公式近似，以及有限元法（FEMs），其中未知函数被写成可以轻松微分和积分的简单基函数的线性组合。在这种表示中，未知函数由基函数的一组系数描述，通过适当重写偏微分方程，我们可以获得这些系数的代数方程。

对于有限差分法和有限元法，所得的代数方程组通常非常庞大，并且在矩阵形式下，此类方程组通常非常稀疏。因此，有限差分法和有限元法都严重依赖于第10章讨论的代数线性方程的稀疏矩阵表示。大多数用于偏微分方程的通用框架都基于有限元法或其某种变体，因为这种方法可以在复杂的问题域上求解非常通用的问题。

求解偏微分方程问题可能比迄今为止涵盖的其他类型的计算问题（例如，与常微分方程相比）资源消耗大得多。它之所以资源消耗大，部分原因是离散化空间区域所需的点数随维度数量呈指数增长。如果一个一维问题需要100个点来描述，那么具有类似分辨率的二维问题需要 $100^2 = 10^4$ 个点，而三维问题需要 $100^3 = 10^6$ 个点。由于离散化空间中的每个点都对应一个未知变量，因此很容易想象偏微分方程问题可能导致非常庞大的方程组。以编程方式定义偏微分方程问题也可能很复杂。一个原因是偏微分方程的可能形式远远多于常微分方程更有限的可能形式。另一个原因是几何：虽然一维空间中的区间由两个点唯一定义，但二维问题中的面积和三维问题中的体积可以具有由曲线和曲面围成的任意复杂的几何形状。因此，定义偏微分方程的问题域及其在坐标点网格中的离散化可能需要高级工具，并且在定义边界条件方面也有很大的自由度。与常微分方程问题相比，没有标准形式来定义任何偏微分方程问题。

由于这些原因，Python 的偏微分方程求解器只能通过专门致力于偏微分方程问题的库和框架来获得。对于 Python，至少有三个使用有限元法求解偏微分方程问题的重要库：FiPy 库、SfePy 库和 FEniCS 库。这些库内容丰富且功能齐全，深入探讨其中任何一个的使用细节都超出了本书的范围。在这里，我们只能简要介绍偏微分方程问题，并概述偏微分方程可以从Python中使用的库。本章通过几个示例来展示其中一个库（FEniCS）的部分功能。希望这能为有兴趣使用Python求解偏微分方程问题的读者提供一个可用选项的鸟瞰式概览，并给出一些关于何处寻找更多信息的有用指引。

## 导入模块

基本的数值计算和绘图功能需要NumPy和Matplotlib库。对于三维绘图，我们必须显式地从Matplotlib工具库`mpl_toolkits`中导入`mplot3d`模块。通常，假设这些库按以下方式导入。

```
In [1]: import numpy as np
In [2]: import matplotlib.pyplot as plt
In [3]: import matplotlib as mpl
In [4]: import mpl_toolkits.mplot3d
```

我们还将使用SciPy中的`linalg`和`sparse`模块，并且为了使用`sparse`模块的`linalg`子模块，我们需要显式地导入它。

```
In [5]: import scipy.sparse as sp
In [6]: import scipy.sparse.linalg
In [7]: import scipy.linalg as la
```

通过这些导入，我们可以将稠密线性代数模块访问为`la`，而稀疏线性代数模块则访问为`sp.linalg`。此外，在本章后面，我们将使用FEniCS有限元框架，这要求其`dolfin`和`mshr`库按以下方式导入。

```
In [8]: import dolfin
In [9]: import mshr
```

## 偏微分方程

偏微分方程中的未知量是一个多元函数，这里记为$u$。在一个N维问题中，$u$函数依赖于$n$个独立变量：$u(x_1, x_2, \dots, x_n)$。一个一般的偏微分方程可以形式化地写为

$$F\left(x_1, x_2, \dots, x_n, u, \left\{\frac{\partial u}{\partial x_i}\right\}_{1 \le i \le n}, \left\{\frac{\partial^2 u}{\partial x_i \partial x_j}\right\}_{1 \le i, j \le n}, \dots\right) = 0, x \in \Omega$$

其中$\left\{\frac{\partial u}{\partial x_i}\right\}_{1 \le i \le n}$表示关于独立变量$x_1, \dots, x_n$的所有一阶导数，$\left\{\frac{\partial^2 u}{\partial x_i \partial x_j}\right\}_{1 \le i, j \le n}$表示所有二阶导数，依此类推。这里$F$是一个已知函数，描述了偏微分方程的形式，而$\Omega$是偏微分方程问题的定义域。实践中出现的许多偏微分方程只包含到二阶导数，我们通常处理的是两个或三个空间维度以及可能的时间维度的问题。在处理偏微分方程时，通常使用下标表示法来简化关于独立变量$x$的偏导数的符号：$u_x = \frac{\partial u}{\partial x}$。

高阶导数用多个下标表示：$u_{xx} = \frac{\partial^2 u}{\partial x^2}$，$u_{xy} = \frac{\partial^2 u}{\partial x \partial y}$，依此类推。一个典型的偏微分方程例子是热传导方程，在二维笛卡尔坐标系中，其形式为$u_t = \alpha(u_{xx} + u_{yy})$。这里，$u = u(t, x, y)$函数描述了在时间$t$时空间点$(x, y)$处的温度，$\alpha$是热扩散系数。

为了完全确定一个偏微分方程的特定解，我们需要定义其边界条件，即函数在问题定义域$\Omega$边界上的已知值或其导数的组合，以及如果问题与时间相关，则还需要初始值。边界通常记为$\Gamma$或$\partial\Omega$，并且通常可以为边界的不同部分给出不同的边界条件。两种重要的边界条件类型是狄利克雷边界条件，它指定函数在边界上的值，$u(\mathbf{x}) = h(\mathbf{x})$，其中$\mathbf{x} \in \Gamma_D$；以及诺伊曼边界条件，它指定边界上的法向导数，$\frac{\partial u(\mathbf{x})}{\partial \mathbf{n}} = g(\mathbf{x})$，其中$\mathbf{x} \in \Gamma_N$，$\mathbf{n}$是边界的外法向量。这里$h(\mathbf{x})$和$g(\mathbf{x})$是任意函数。

### 有限差分法

有限差分法的基本思想是用离散空间上的有限差分公式来近似偏微分方程中出现的导数。例如，对于连续变量$x$离散化为离散点$\{x_n\}$，普通导数$\frac{du(x)}{dx}$的有限差分公式可以用前向差分公式$\frac{du(x_n)}{dx} \approx \frac{u(x_{n+1}) - u(x_n)}{x_{n+1} - x_n}$、后向差分公式$\frac{du(x_n)}{dx} \approx \frac{u(x_n) - u(x_{n-1})}{x_n - x_{n-1}}$或中心差分公式$\frac{du(x_n)}{dx} \approx \frac{u(x_{n+1}) - u(x_{n-1})}{x_{n+1} - x_{n-1}}$来近似。类似地，我们可以为高阶导数构造有限差分公式，例如二阶导数$\frac{d^2 u(x_n)}{dx^2} \approx \frac{u(x_{n+1}) - 2u(x_n) + u(x_{n-1})}{(x_n - x_{n-1})^2}$。假设连续变量$x$到离散点的离散化足够精细，这些有限差分公式可以给出导数的良好近似。将常微分方程或偏微分方程中的导数替换为它们的有限差分公式，就将方程从微分方程转化为代数方程。如果原始的常微分方程或偏微分方程是线性的，那么代数方程也是线性的，并且可以用标准的线性代数方法求解。

为了使这个方法更具体，考虑区间$x \in [0, 1]$上的常微分方程问题$u_{xx} = -5$，边界条件为$u(x=0) = 1$和$u(x=1) = 2$，例如，这源于一维稳态热传导方程。与第9章考虑的常微分方程初值问题不同，这是一个边值问题，因为$u$的值在$x=0$和$x=1$处被指定。因此，初值问题的方法在这里不适用。相反，我们可以通过将区间$[0, 1]$划分为离散点$x_n$来处理这个问题，问题就变成了在这些点上找到函数$u(x_n) = u_n$。将常微分方程问题写成有限差分形式，对于每个内部点$n$给出一个方程$(u_{n-1} - 2u_n + u_{n+1})/\Delta x^2 = -5$，以及边界条件$u_0 = 1$和$u_{N+1} = 2$。这里，区间$[0, 1]$被离散化为$N+2$个等间距的点，包括边界点，间距为$\Delta x = 1/(N+1)$。由于函数在两个边界点的值是已知的，因此有$N$个未知变量$u_n$对应于内部点的函数值。内部点的方程组可以写成矩阵形式$A\mathbf{u} = \mathbf{b}$，其中$\mathbf{u} = [u_1, \dots, u_N]^T$，$\mathbf{b} = \left[-5 - \frac{u_0}{\Delta x^2}, -5, \dots, -5, -5 - \frac{u_{N+1}}{\Delta x^2}\right]^T$，并且

# 第11章 偏微分方程

$$A = \frac{1}{\Delta x^2} \begin{bmatrix} -2 & 1 & 0 & 0 & \dots \\ 1 & -2 & 1 & 0 & \dots \\ 0 & 1 & -2 & 1 & 0 \\ 0 & 0 & 1 & -2 & \ddots \\ \vdots & \vdots & 0 & \ddots & \ddots \end{bmatrix}$$

这里，矩阵$A$描述了由于用于近似常微分方程中二阶导数的有限差分公式，$u_n$的方程与相邻点值的耦合。边界值包含在向量$b$中，该向量也包含原始常微分方程的常数右端项（源项）。此时，我们可以直接求解线性方程组$Au = b$以获得未知向量$u$，从而得到函数$u(x)$在离散点$\{x_n\}$上的近似值。

在Python代码中，我们可以设置并求解这个问题。首先，定义内部点数量N、边界处的函数值u0和u1以及相邻点间距dx的变量。

```
In [10]: N = 5
In [11]: u0, u1 = 1, 2
In [12]: dx = 1.0 / (N + 1)
```

接下来，按照上一节描述的方式构造矩阵$A$。为此，我们可以使用NumPy中的eye函数，该函数创建一个二维数组，其对角线或上/下对角线上为1，偏移量由参数k指定。

```
In [13]: A = (np.eye(N, k=-1) - 2 * np.eye(N) + np.eye(N, k=1)) / dx**2
In [14]: A
Out[14]: array([[-72.,  36.,   0.,   0.,   0.],
       [ 36., -72.,  36.,   0.,   0.],
       [  0.,  36., -72.,  36.,   0.],
       [  0.,   0.,  36., -72.,  36.],
       [  0.,   0.,   0.,  36., -72.]])
```

接下来，我们需要定义一个数组用于向量$b$，它对应于微分方程中的源项$-5$和边界条件。边界条件通过第一个和最后一个方程（对应于$u_1$和$u_N$）的导数的有限差分表达式进入方程。但这些项在矩阵$A$所表示的表达式中缺失，因此必须添加到向量$b$中。

```
In [15]: b = -5 * np.ones(N)
    ...: b[0] -= u0 / dx**2
    ...: b[N-1] -= u1 / dx**2
```

一旦定义了矩阵$A$和向量$b$，我们就可以使用SciPy中的线性方程求解器来求解方程组（我们也可以使用NumPy提供的np.linalg.solve）。

```
In [16]: u = la.solve(A, b)
```

这就完成了这个常微分方程问题的求解。为了可视化解，我们首先创建一个数组x，其中包含我们求解问题的离散坐标点，包括边界点，我们还创建一个数组U，将边界值和内部点组合在一个数组中。然后绘制结果并显示在图11-1中。

在[17]中：`x = np.linspace(0, 1, N+2)`
在[18]中：`U = np.hstack([[u0], u, [u1]])`
在[19]中：`fig, ax = plt.subplots(figsize=(8, 4))`
    ...: `ax.plot(x, U)`
    ...: `ax.plot(x[1:-1], u, 'ks')`
    ...: `ax.set_xlim(0, 1)`
    ...: `ax.set_xlabel(r"$x$", fontsize=18)`
    ...: `ax.set_ylabel(r"$u(x)$", fontsize=18)`

![](img/c21a613daf57e966c53c70908dccca0c_273_0.png)

有限差分法可以很容易地扩展到更高维度，方法是沿着每个离散化的坐标使用有限差分公式。对于二维问题，存在一个二维数组 `u` 用于表示未知的内部函数值，当使用有限差分公式时，会得到一个关于 `u` 中元素的耦合方程组。我们可以将 `u` 数组重新排列成一个向量，并从有限差分方程组装出相应的矩阵 `A`，从而将这些方程写成标准的矩阵-向量形式。

作为一个例子，考虑以下二维问题的推广：$u_{xx}+u_{yy}=0$，边界条件为 $u(x=0)=3$，$u(x=1)=-1$，$u(y=0)=-5$，以及 $u(y=1)=5$。这里没有源项，但二维问题中的边界条件比之前解决的一维问题更复杂。以有限差分形式，我们可以将偏微分方程写为 $(u_{m-1,n}-2u_{m,n}+u_{m+1,n})/x^2 + (u_{m,n-1}-2u_{m,n}+u_{m,n+1})/y^2 = 0$。如果我们将 $x$ 和 $y$ 区间划分为 $N$ 个内部点（包括边界点共 $N+2$ 个点），那么 $\Delta x = \Delta y = \frac{1}{N+1}$，并且 $u$ 是一个 $N \times N$ 的矩阵。为了将方程写成标准形式 $Av=b$，我们可以通过将矩阵 $u$ 的行或列堆叠成一个大小为 $N^2 \times 1$ 的向量来重新排列它。然后矩阵 $A$ 的大小为 $N^2 \times N^2$，如果我们需要对 $x$ 和 $y$ 坐标进行精细离散化，这个矩阵可能会非常大。例如，沿着 $x$ 和 $y$ 方向各使用100个点，会产生一个包含 $10^4$ 个未知值 $u_{m,n}$ 的方程组，而矩阵 $A$ 则有 $100^4 = 10^8$ 个元素。幸运的是，由于有限差分公式只耦合相邻点，矩阵 $A$ 实际上是非常稀疏的，在这里，我们可以从使用稀疏矩阵中获益匪浅，如下所示。

# 第11章 偏微分方程

要使用Python和有限元法解决这个偏微分方程问题，首先定义内部点数量以及单位正方形四条边界上的值的变量。

```
In [20]: N = 100
In [21]: u0_t, u0_b = 5, -5
In [22]: u0_l, u0_r = 3, -1
In [23]: dx = 1. / (N+1)
```

这还计算了在x和y离散化中均匀间隔坐标点之间的间距 `dx`（假设相等）。由于有限差分公式同时耦合相邻的行和列，因此为这个例子构建矩阵 `A` 稍微复杂一些。然而，一个相对直接的方法是首先定义对应于沿一个坐标（比如x或u_{m,n}中的索引m）的一维公式的矩阵 `A_1d`。为了将这个公式分布到每一行，我们可以取大小为N × N的单位矩阵与 `A_1d` 矩阵的张量积。结果描述了所有索引n沿m索引的所有导数。为了覆盖将u_{m,n}的方程与u_{m,n-1}和u_{m,n+1}耦合的项，即沿索引n的导数，我们需要添加与主对角线相隔N个位置的对角线。以下步骤使用 `scipy.sparse` 模块中的 `eye` 和 `kron` 函数构建 `A`。结果是一个稀疏矩阵 `A`，它描述了此处考虑的二维偏微分方程的有限差分方程组。

```
In [24]: A_1d = (sp.eye(N, k=-1) + sp.eye(N, k=1) - 4 * sp.eye(N))/dx**2
In [25]: A = sp.kron(sp.eye(N), A_1d) + \n   ...:     (sp.eye(N**2, k=-N) + sp.eye(N**2, k=N))/dx**2
In [26]: A
Out[26]: <10000x10000 sparse matrix of type '<type 'numpy.float64'>'
         with 49600 stored elements in Compressed Sparse Row format>
```

`A` 的打印输出显示它是一个具有 $10^8$ 个元素的稀疏矩阵，其中有49,600个非零元素，因此大约每2000个元素中只有1个是非零的，`A` 非常稀疏。为了从边界条件构造向量 `b`，创建一个N × N的零数组并将边界条件赋值给该数组的边缘元素（这些是 `u` 中与边界耦合的对应元素——即与边界相邻的内部点）是很方便的。一旦创建并赋值了这个N × N数组，我们就可以使用 `reshape` 方法将其重新排列成一个 $N^2 \times 1$ 的向量，用于 $Av = b$ 方程。

```
In [27]: b = np.zeros((N, N))
   ...: b[0, :] += u0_b    # 底部
   ...: b[-1, :] += u0_t   # 顶部
   ...: b[:, 0] += u0_l    # 左侧
   ...: b[:, -1] += u0_r   # 右侧
   ...: b = - b.reshape(N**2) / dx**2
```

当 `A` 和 `b` 数组创建完成后，我们可以继续求解向量 `v` 的方程组，并使用 `reshape` 方法将其重新排列回N × N矩阵 `u`。

```
In [28]: v = sp.linalg.spsolve(A, b)
In [29]: u = v.reshape(N, N)
```

为了绘图，创建一个矩阵 `U`，将 `u` 矩阵与边界条件结合起来。使用坐标矩阵 `X` 和 `Y`，绘制解的彩色图和3D表面视图。结果如图11-2所示。

```
In [30]: U = np.vstack([np.ones((1, N+2)) * u0_b,
    ...:                 np.hstack([np.ones((N, 1)) * u0_l, u,
    ...:                           np.ones((N, 1)) * u0_r]),
    ...:                 np.ones((1, N+2)) * u0_t])
In [31]: x = np.linspace(0, 1, N+2)
In [32]: X, Y = np.meshgrid(x, x)
In [33]: fig = plt.figure(figsize=(12, 5.5))
    ...: cmap = mpl.cm.get_cmap('RdBu_r')
    ...:
    ...: ax = fig.add_subplot(1, 2, 1)
    ...: c = ax.pcolor(X, Y, U, vmin=-5, vmax=5, cmap=cmap)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...:
    ...: ax = fig.add_subplot(1, 2, 2, projection='3d')
    ...: p = ax.plot_surface(X, Y, U, vmin=-5, vmax=5, rstride=3, cstride=3,
    ...:                     linewidth=0, cmap=cmap)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...: cb = plt.colorbar(p, ax=ax, shrink=0.75)
    ...: cb.set_label(r"$u(x_1, x_2)$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_275_0.png)

如前所述，有限差分法产生的矩阵 `A` 非常稀疏，使用稀疏矩阵数据结构（如 `scipy.sparse` 提供的）与使用密集NumPy数组相比，可以带来显著的性能提升。为了说明使用稀疏矩阵对于此问题的重要性，我们可以使用IPython命令 `%timeit` 比较求解 $Av = b$ 方程所需的时间，分别针对 $A$ 是稀疏矩阵和密集矩阵的两种情况。

```
In [34]: A_dense = A.todense()
In [35]: %timeit la.solve(A_dense, b)
1 loops, best of 3: 10.8 s per loop
In [36]: %timeit sp.linalg.spsolve(A, b)
10 loops, best of 3: 31.9 ms per loop
```

这些结果表明，对于当前问题，使用稀疏矩阵可以实现几个数量级的加速（本例中加速因子为10.8/0.0319 ≈ 340）。
最后两个例子中使用的有限差分法是求解常微分方程边值问题和具有简单几何形状的偏微分方程问题的强大且相对简单的方法。然而，它不容易适应更复杂区域上的问题或非均匀坐标网格上的问题。对于此类问题，有限元法通常更灵活、更方便。尽管有限元法在概念上比有限差分法更复杂，但它们在计算上可以很高效，并且能很好地适应复杂的问题域和更复杂的边界条件。

### 有限元法

有限元法是一种强大且通用的方法，可以将偏微分方程转化为代数方程。该方法的基本思想是用有限个离散区域（或*单元*）来表示偏微分方程定义的区域，并将未知函数近似为在每个单元（或一小群相邻单元）上具有局部支撑的基函数的线性组合。从数学上讲，这个近似解 $u_h$ 表示精确解 $u$ 在函数空间 $V$（例如，连续实值函数）到与问题域离散化相关的有限子空间 $V_h \subset V$ 的投影。如果 $V_h$ 是 $V$ 的一个合适的子空间，那么可以预期 $u_h$ 可以是 $u$ 的一个良好近似。
为了在简化的函数空间 $V_h$ 上求解近似问题，我们可以首先将偏微分方程从其原始形式（称为*强形式*）改写为相应的变分形式，也称为*弱形式*。为了得到弱形式，将偏微分方程乘以一个任意函数 $v$ 并在整个问题域上积分。函数 $v$ 称为*测试函数*，它通常可以定义在与 $V$ 和 $V_h$ 不同的函数空间上。
例如，考虑本章前面使用有限差分法求解的稳态热方程（也称为泊松方程）：该方程的强形式是 $-Au(\mathbf{x}) = f(\mathbf{x})$，其中我们使用了向量算子表示法。将此方程乘以测试函数 $v$ 并在域 $\mathbf{x} \in \Omega$ 上积分，得到弱形式：

$$-\int_{\Omega} \Delta u \ v \ \mathrm{d}x = \int_{\Omega} f v \ \mathrm{d}x.$$
由于精确解 $u$ 满足强形式，对于任何合理选择的 $v$，它也满足偏微分方程的弱形式。反之不一定成立。但是，如果一个函数 $u_h$（在此上下文中称为*试探函数*）对于一大类适当选择的测试函数 $v$ 满足弱形式，那么可以合理地认为它是精确解 $u$ 的一个良好近似。
为了数值处理这个问题，我们首先需要从无限维函数空间 $V$ 和 $\hat{V}$ 过渡到近似的有限维函数空间 $V_h$ 和 $\hat{V}_h$：

$$-\int_{\Omega} \Delta u_h v_h \ \mathrm{d}x = \int_{\Omega} f v_h \ \mathrm{d}x,$$
其中 $u_h \in V_h$ 且 $v_h \in \hat{V}_h$。这里的关键点是 $V_h$ 和 $\hat{V}_h$ 是有限维的，因此我们可以使用有限组基函数 $\{\phi_j\}$ 和 $\{\hat{\phi}_j\}$（它们分别张成函数空间 $V_h$ 和 $\hat{V}_h$）来描述函数 $u_h$ 和 $v_h$。我们可以将 $u_h$ 表示为张成其函数空间的基函数的线性组合空间，$u_h = \sum U_j \hat{\phi}_j$。将此线性组合代入偏微分方程的弱形式，并对基函数而非直接对偏微分方程中的项进行积分和微分运算，即可得到一组代数方程。

为了得到形如 $AU = b$ 的方程组，我们还必须将偏微分方程的弱形式写成关于 $u_h$ 和 $v_h$ 函数的双线性形式 $a(u_h, v_h) = L(v_h)$，其中 $a$ 和 $L$ 是某些函数。这并非总是可行，但对于当前的泊松方程示例，我们可以通过分部积分得到这种形式：

$$-\int_{\Omega} \Delta u_h v_h \, dx = \int_{\Omega} \nabla u_h \cdot \nabla v_h \, dx - \int_{\Omega} \nabla \cdot (\nabla u_h v_h) \, dx = \int_{\Omega} \nabla u_h \cdot \nabla v_h \, dx - \int_{\partial \Omega} (\nabla u_h \cdot \mathbf{n}) v_h \, d\Gamma.$$

其中在第二个等式中，我们还应用了高斯定理，将第二项转换为域 $\Omega$ 的边界 $\partial \Omega$ 上的积分。这里 $\mathbf{n}$ 是边界 $\partial \Omega$ 的外法向量。将偏微分方程从强形式改写为弱形式没有通用方法，每个问题都必须根据具体情况处理。然而，这里使用的技术——分部积分并使用积分恒等式重写所得积分——可用于许多常见的偏微分方程。

我们还必须处理前述弱形式方程中的边界项，才能得到可用标准线性代数方法处理的双线性形式。为此，假设问题在 $\partial \Omega$ 的 $\Gamma_D$ 部分满足狄利克雷边界条件，在 $\partial \Omega$ 的其余部分 $\Gamma_N$ 满足诺伊曼边界条件：$\{u = h, x \in \Gamma_D\}$ 和 $\{\nabla u \cdot \mathbf{n} = g, x \in \Gamma_N\}$。并非所有边界条件都是狄利克雷或诺伊曼类型，但这些涵盖了许多物理上常见的情况。

由于我们可以选择测试函数 $v_h$，我们可以让 $v_h$ 在满足狄利克雷边界条件的边界部分上为零。在这种情况下，得到偏微分方程问题的以下弱形式。

$$\int_{\Omega} \nabla u_h \cdot \nabla v_h \, dx = \int_{\Omega} f v_h \, dx + \int_{\Gamma_N} g v_h \, d\Gamma$$

如果我们将 $u_h$ 函数替换为其作为基函数线性组合的表达式，并将测试函数替换为其基函数之一，我们就得到一个代数方程。

$$\sum U_j \int_{\Omega} \nabla \phi_j \cdot \nabla \hat{\phi}_i \, dx = \int_{\Omega} f \hat{\phi}_i \, dx + \int_{\Gamma_N} g \hat{\phi}_i \, d\Gamma$$

如果 $V_h$ 中有 $N$ 个基函数，那么就有 $N$ 个未知系数 $U_j$，我们需要 $N$ 个独立的测试函数 $\hat{\phi}_i$ 来获得一个封闭的方程组。这个方程组的形式为 $AU = b$，其中 $A_{ij} = \int_{\Omega} \nabla \phi_j \cdot \nabla \hat{\phi}_i \, dx$，$b_i = \int_{\Omega} f \hat{\phi}_i \, dx + \int_{\Gamma_N} g \hat{\phi}_i \, d\Gamma$。遵循此过程，我们将偏微分方程问题转换为一个线性方程组，可以使用前面章节讨论的技术轻松求解。

实际上，为了获得对精确解的良好近似，可能需要非常多的基函数，因此有限元方法生成的线性方程组通常非常庞大。然而，每个基函数仅在问题域离散化中的一个或少数几个附近单元上具有支撑集，这一事实确保了矩阵 $A$ 是稀疏的，这使得求解相当大规模的有限元问题变得可行。注意，基函数 $\phi_j$ 和 $\hat{\phi}_i$ 的一个重要特性是，应该容易计算问题最终弱形式中出现的表达式的导数和积分，以便能够高效地组装矩阵 $A$ 和向量 $b$。基函数的典型例子是仅在单个单元内非零的低阶多项式函数。图 11-3 是这种类型基函数的一维示例，其中区间 $[0, 6]$ 使用五个内部点进行离散化。一个连续函数（黑色实线曲线）通过适当加权的三角形基本函数（蓝色实线）近似为分段线性函数（红色虚线）。

## 第 11 章 ■ 偏微分方程

![](img/c21a613daf57e966c53c70908dccca0c_278_0.png)

**图 11-3.** *一维域 [0, 6] 上具有局部支撑集的可能基函数（蓝色）示例*

当使用有限元软件求解偏微分方程问题时，通常需要手动将偏微分方程转换为弱形式，并尽可能将其改写为双线性形式 $a(u, v) = L(v)$。还需要提供问题域的合适离散化。这种离散化称为网格，通常由整个域的三角形划分（或其高阶推广）组成。对复杂问题域进行网格划分可能是一个复杂的过程，可能需要使用专门用于网格生成的专用软件。有一些工具可以为简单几何形状程序化生成网格，我们将在下一节中看到示例。

一旦生成了网格，并且偏微分方程问题被写成合适的弱形式，我们就可以将问题输入有限元框架，该框架随后自动组装代数方程组，并应用合适的稀疏方程求解器来找到解。在这个过程中，我们通常可以选择使用哪种类型的基函数以及使用哪种类型的求解器。一旦解出代数方程，我们就可以借助基函数构建偏微分方程的近似解，并且例如，可以可视化解或以其他方式进行后处理。

使用有限元方法求解偏微分方程通常涉及以下步骤。

- 1. 为问题域生成网格。
- 2. 将偏微分方程写成弱形式。
- 3. 在有限元框架中编程问题。
- 4. 求解所得的代数方程。
- 5. 后处理和/或可视化解。

下一节将回顾可用于 Python 的有限元框架，然后看几个示例，这些示例说明了使用有限元方法求解偏微分方程过程中的一些关键步骤。

#### 有限元库概览

对于 Python，至少有三个重要的有限元包：FiPy、SfePy 和 FEniCS。这些都是功能相当齐全的框架，能够解决广泛的偏微分方程问题。从技术上讲，FiPy 库不是有限元软件，而是有限体积法（FVM）软件，但这种方法的要点与有限元方法非常相似。FiPy 框架可以从 [www.ctcms.nist.gov/fipy](http://www.ctcms.nist.gov/fipy) 获取。SfePy 库是一个有限元软件，它在定义偏微分方程问题时采用了略有不同的方法，即使用 Python 文件作为其有限元求解器的配置文件，而不是以编程方式设置有限元问题（尽管 SfePy 在技术上也支持这种操作模式）。SfePy 库可从 [http://sfepy.org](http://sfepy.org) 获取。Python 有限元的第三个主要框架是 FEniCS，它是为 C++ 和 Python 编写的。在 Python 的有限元软件方面，FEniCS 框架是我个人的最爱，因为它为强大的有限元引擎提供了优雅的 Python 接口。与有限差分问题一样，有限元问题通常会导致非常大规模的方程组，需要使用稀疏矩阵技术才能高效求解。因此，有限元框架的一个关键部分是使用稀疏矩阵表示和适用于稀疏系统的直接或迭代求解器（可能使用并行化）来高效求解大规模线性和非线性系统。前面提到的每个框架都支持多个用于此类底层计算的后端。例如，许多有限元框架可以使用 PETSc 和 Trilinos 框架。

虽然我无法在这里全面解释如何使用这些有限元框架，但下一节将介绍使用 FEniCS 求解示例问题，从而介绍其一些基本特性和用法。希望这些示例能让读者感受到在 Python 中处理有限元问题的感觉，并为有兴趣进一步学习 Python 有限元的读者提供一个起点。

#### 使用 FEniCS 求解偏微分方程

本节使用 FEniCS 框架求解一系列日益复杂的偏微分方程，并介绍该有限元软件的工作流程和一些主要特性。有关 FEniCS 框架的全面介绍，请参阅项目网站上的文档和官方 FEniCS 书籍（Anders Logg, 2012）。

**FEniCS** FEniCS 是一个功能强大的有限元框架，由用于求解偏微分方程问题的库和工具集合组成。FEniCS 的大部分是用 C++ 编程的，但提供了官方的 Python 接口。由于 FEniCS 库对外部底层数值库的众多依赖关系的复杂性，FEniCS 通常作为独立环境打包和安装。但是，在某些平台上也可以使用 conda 安装。有关 FEniCS 的更多信息，请参见 http://fenicsproject.org。在撰写本文时，最新版本是 2019.1.0。一个名为 FEniCSx 的新版本也在开发中，但让我们在这里使用稳定的原始 FEniCS。

FEniCS 的 Python 接口由名为 dolfin 的库提供。对于网格生成，让我们使用 mshr 库。以下代码假设这些库已完全导入，如本章开头所示。有关这些库最重要的函数和类的摘要，请参见表 11-1 和表 11-2。

*表 11-1. dolfin 库中选定函数和类的摘要*

| 函数/类 | 描述 | 示例 |
| :--- | :--- | :--- |
| parameters | 保存 FEniCS 框架配置参数的字典 | dolfin.parameters["reorder_dofs_serial"] |
| RectangleMesh | 用于生成矩形二维网格的对象 | mesh = dolfin.RectangleMesh(dolfin.Point(0, 0),dolfin.Point(1, 1), 10, 10) |
| MeshFunction | 在给定网格上定义的函数 | dolfin.MeshFunction("size_t", mesh, mesh.topology().dim()-1) |
| FunctionSpace | 表示函数空间的对象 | V = dolfin.FunctionSpace(mesh, 'Lagrange', 1) |
| TrialFunction | 表示在给定函数空间中定义的试探函数的对象 | u = dolfin.TrialFunction(V) |

# 第11章 偏微分方程

表11-1.（续）

| 函数/类 | 描述 | 示例 |
| :--- | :--- | :--- |
| TestFunction | 表示在给定函数空间中定义的测试函数的对象 | v = dolfin.TestFunction(V) |
| Function | 表示出现在偏微分方程弱形式中的未知函数的对象 | u_sol = dolfin.Function(V) |
| Constant | 表示固定常数的对象 | c = dolfin.Constant(1.0) |
| Expression | 用空间坐标表示的数学表达式 | dolfin.Expression("x[0]*x[0] + x[1]*x[1]") |
| DirichletBC | 表示狄利克雷型边界条件的对象 | dolfin.DirichletBC(V, u0, u0_boundary) |
| Equation | 表示一个方程的对象，例如，通过使用 `==` 运算符与其他 FEniCS 对象生成 | a == L |
| inner | 内积的符号表示 | dolfin.inner(u, v) |
| nabla_grad | 梯度算子的符号表示 | dolfin.nabla_grad(u) |
| dx | 积分体积测度的符号表示 | f*v*dx |
| ds | 积分线测度的符号表示 | g_v * v * dolfin.ds(0, domain=mesh, subdomain_data=boundary_parts) |
| assemble | 通过对基函数进行积分来组装代数方程。 | A = dolfin.assemble(a) |
| solve | 求解代数方程。 | dolfin.solve(A, u_sol.vector(), b) |
| plot | 绘制函数或表达式。 | dolfin.plot(u_sol) |
| File | 将函数写入文件，该文件可以使用 ParaView 等可视化软件打开。 | dolfin.File('u_sol.pvd') << u_sol |
| refine | 通过将选定的现有网格单元分割成更小的部分来细化网格。 | mesh = dolfin.refine(mesh, cell_markers) |
| AutoSubDomain | 表示域的子集，通过传递给它的指示函数从所有元素中选择。 | dolfin.AutoSubDomain(v_boundary_func) |

##### 表11-2. mshr 和 dolfin 库中选定函数和类的摘要

| 函数/类 | 描述 |
|---|---|
| dolfin.Point | 坐标点的表示 |
| mshr.Circle | 表示圆形几何对象，可用于组合二维域 |
| mshr.Ellipse | 表示椭圆形几何对象 |
| mshr.Rectangle | 表示由二维矩形定义的域 |
| mshr.Box | 表示由三维盒子定义的域 |
| mshr.Sphere | 表示由三维球体定义的域 |
| mshr.generate_mesh | 从由几何对象组成的域生成网格，例如前面章节中列出的那些 |

在使用 FEniCS 和 dolfin Python 库之前，我们必须通过 `dolfin.parameters` 字典设置两个配置参数，以获得后续示例所需的行为。

```
In [37]: dolfin.parameters["reorder_dofs_serial"] = False
In [38]: dolfin.parameters["allow_extrapolation"] = True
```

让我们从重新考虑本章前面使用有限差分法（FDM）求解的二维稳态热方程开始，来介绍 FEniCS。这里，考虑问题 $u_{xx} + u_{yy} = f$，其中 $f$ 是源函数。首先，假设边界条件为 $u(x=0, y) = u(x=1, y) = 0$ 和 $u(x, y=0) = u(x, y=1) = 0$。后续示例将演示如何定义狄利克雷和诺伊曼边界条件。

使用有限元法（FEM）求解偏微分方程的第一步是定义一个网格，该网格描述了问题域的离散化。在当前示例中，问题域是单位正方形 $x,y \in [0, 1]$。对于像这样简单的几何形状，dolfin 库中有生成网格的函数。这里，我们使用 `RectangleMesh` 函数，其前两个参数是表示为 `dolfin.Point` 实例的坐标点 $(x_0, y_0)$ 和 $(x_1, y_1)$，其中 $(x_0, y_0)$ 是矩形左下角的坐标，$(x_1, y_1)$ 是右上角的坐标。第五和第六个参数分别是沿 $x$ 和 $y$ 方向的单元数量。生成的网格对象通过 Jupyter Notebook 的富显示系统查看（这里，我们生成一个较粗的网格以显示网格结构），如图11-4所示。

```
In [39]: N1 = N2 = 75
In [40]: mesh = dolfin.RectangleMesh(
   ...:     dolfin.Point(0, 0), dolfin.Point(1, 1), N1, N2)
In [41]: dolfin.RectangleMesh(
   ...:     dolfin.Point(0, 0), dolfin.Point(1, 1), 10, 10) # 用于显示
```

![](img/c21a613daf57e966c53c70908dccca0c_282_0.png)

图11-4. 使用 `dolfin.RectangleMesh` 生成的矩形网格

这个用于问题域的网格是将问题离散化为可使用数值方法处理的形式的关键。下一步是定义试探函数和测试函数的函数空间表示，利用 `dolfin.FunctionSpace` 类。该类的构造函数至少需要三个参数：一个网格对象、基函数类型的名称以及基函数的次数。让我们使用一次拉格朗日类型的基函数（线性基函数）。

```
In [42]: V = dolfin.FunctionSpace(mesh, 'Lagrange', 1)
```

一旦创建了网格和函数空间对象，我们就需要为试探函数 $u$ 和测试函数 $v$ 创建对象，我们可以用它们来定义所关注偏微分方程的弱形式。在 FEniCS 中，我们使用 `dolfin.TrialFunction` 和 `dolfin.TestFunction` 类来实现此目的。它们的构造函数都需要一个函数空间对象作为第一个参数。

```
In [43]: u = dolfin.TrialFunction(V)
In [44]: v = dolfin.TestFunction(V)
```

定义函数空间 V 以及试探函数和测试函数 u 和 v 的表示的目的是能够构建一个通用偏微分方程弱形式的表示。对于我们这里研究的稳态热方程，上一节已经证明其弱形式为（在没有诺伊曼边界条件的情况下）

$$\int_{\Omega} \nabla u \cdot \nabla v \, dx = \int_{\Omega} f v \, dx.$$

得到这种形式通常需要手动重写和变换偏微分方程上的直接积分，通常是通过分部积分来完成。在 FEniCS 中，偏微分方程本身是使用弱形式中出现的被积函数来定义的，包括积分测度（即 dx）。为此，`dolfin` 库提供了几个作用于试探函数和测试函数对象 v 和 u 的函数，这些函数表示在偏微分方程弱形式中常见的对这些函数的操作。例如，在当前情况下，左侧积分的被积函数是 $\nabla u \cdot \nabla v \, dx$。为了表示这个表达式，我们需要内积、$u$ 和 $v$ 的梯度以及积分测度 dx 的符号表示。`dolfin` 库中这些函数的名称分别是 `inner`、`nabla_grad` 和 `dx`，使用这些函数，我们可以创建一个 FEniCS 框架能够理解并可以处理的 $a(u, v) = \nabla u \cdot \nabla v \, dx$ 的表示。

```
In [45]: a = dolfin.inner(dolfin.nabla_grad(u), dolfin.nabla_grad(v)) * dolfin.dx
```

同样，我们需要为右侧项 $b(v) = fv \, dx$ 创建一个表示。此时，我们需要指定 $f$（原始偏微分方程中的源项）的显式形式，以便继续求解问题。这里，让我们看两种类型的函数：$f = 1$（常数）和 $f = x^2 + y^2$（$x$ 和 $y$ 的函数）。为了表示 $f = 1$，我们可以使用 `dolfin.Constant` 对象。它将其表示的常数值作为其唯一参数。

```
In [46]: f1 = dolfin.Constant(1.0)
In [47]: L1 = f1 * v * dolfin.dx
```

如果 $f$ 是 $x$ 和 $y$ 的函数，我们需要使用 `dolfin.Expression` 对象来表示 $f$。该对象的构造函数接受一个字符串作为第一个参数，该字符串包含与函数对应的表达式。此表达式必须使用 C++ 语法定义，因为 FEniCS 框架会自动生成并编译一个 C++ 函数来高效地计算该表达式。在表达式中，我们可以访问一个变量 `x`，它是一个特定点的坐标数组，其中 $x$ 通过 `x[0]` 访问，$y$ 通过 `x[1]` 访问，依此类推。例如，要写出 $f(x, y) = x^2 + y^2$ 的表达式，我们可以使用 `"x[0]*x[0] + x[1]*x[1]"`。请注意，因为我们需要在此表达式中使用 C++ 语法，所以我们不能使用 Python 语法 `x[0]**2`。`Expression` 类还接受关键字参数 `degree`，用于指定基函数的次数，或者关键字参数 `element`，用于描述有限元，例如，可以使用函数空间对象 `V` 的 `ufl_element` 方法获得。

```
In [48]: f2 = dolfin.Expression("x[0]*x[0] + x[1]*x[1]", degree=1)
In [49]: L2 = f2 * v * dolfin.dx
```

此时，我们已经定义了偏微分方程弱形式中各项的符号表示。下一步是定义边界条件。让我们从一个简单的均匀狄利克雷型边界条件开始。`dolfin` 库包含一个 `DirichletBC` 类来表示这种类型的边界条件。我们可以使用这个类来表示问题域边界上的任意函数，但在第一个示例中，考虑整个边界上简单的边界条件 $u = 0$。为了表示边界上的常数值（本例中为零），我们可以再次使用 `dolfin.Constant` 类。

```
In [50]: u0 = dolfin.Constant(0)
```

除了边界条件值，我们还需要定义一个函数（此处称为 `u0_boundary`），用于在创建 `DirichletBC` 类的实例时选择边界的不同部分。此函数接受两个参数：一个坐标数组 `x` 和一个标志 `on_boundary`，该标志指示点是否在网格的物理边界上，如果点 `x` 属于边界，则应返回 `True`，否则返回 `False`。由于此函数针对网格中的每个顶点进行评估，通过自定义该函数，我们可以将问题域任意部分的函数值固定为特定值或表达式。然而，在这里，我们只需要选择物理边界上的所有点，因此我们可以简单地让 `u0_boundary` 函数返回 `on_boundary` 参数。

```
In [51]: def u0_boundary(x, on_boundary):
    ...:     return on_boundary
```

# 第11章 偏微分方程

一旦我们得到了边界值 $u_0$ 的表达式，以及一个用于从网格顶点中选择边界的函数 `u0_boundary`，我们就可以利用函数空间对象 `V`，最终创建 `DirichletBC` 对象。

```python
In [52]: bc = dolfin.DirichletBC(V, u0, u0_boundary)
```

这完成了偏微分方程问题的定义，我们的下一步是通过组装来自偏微分方程弱形式表示的矩阵和向量，将问题转换为代数形式。我们可以使用 `dolfin.assemble` 函数显式地完成此操作。

```python
In [53]: A = dolfin.assemble(a)
In [54]: b = dolfin.assemble(L1)
In [55]: bc.apply(A, b)
```

这将得到一个矩阵 `A` 和一个向量 `b`，它们定义了未知函数的代数方程组。这里使用了 `DirichletBC` 类实例 `bc` 的 `apply` 方法，该方法修改了 `A` 和 `b` 对象，以便在方程中考虑边界条件。

为了最终求解问题，我们需要创建一个用于存储未知解的函数对象，并调用 `dolfin.solve` 函数，提供 `A` 矩阵和 `b` 向量，以及一个 `Function` 对象的底层数据数组。我们可以通过调用对象的 `vector` 方法来获取 `Function` 实例的数据数组。

```python
In [56]: u_sol1 = dolfin.Function(V)
In [57]: dolfin.solve(A, u_sol1.vector(), b)
```

这里，解 `u_sol1` 的 `Function` 对象，以及对 `dolfin.solve` 函数的调用，求解了方程组并填充了 `u_sol1` 对象数据数组中的值。这里，偏微分方程问题是通过显式组装 `A` 和 `b` 矩阵并将结果传递给 `dolfin.solve` 函数来求解的。这些步骤也可以通过 `dolfin.solve` 函数自动执行，方法是将一个 `dolfin.Equation` 对象作为第一个参数传递给该函数，将解的 `Function` 对象作为第二个参数，将边界条件（或边界条件列表）作为第三个参数。我们可以使用例如 `a == L2` 来创建 `Equation` 对象。

```python
In [58]: u_sol2 = dolfin.Function(V)
In [59]: dolfin.solve(a == L2, u_sol2, bc)
```

这比使用 `a == L1` 的等价形式来求解 `u_sol1` 的方法稍微简洁一些。但在某些情况下，当一个问题需要针对多种情况进行求解时，显式组装矩阵 `A` 和/或向量 `b` 可能很有用，因此熟悉这两种方法是值得的。

既然解已经作为 FEniCS `Function` 对象可用，我们就可以通过多种方式进行后处理和可视化。绘制解的一种直接方法是使用内置的 `dolfin.plot` 函数，该函数可用于绘制网格对象、函数对象和其他对象（更多信息请参见 `dolfin.plot` 的文档字符串）。例如，要绘制解 `u_sol2`，请调用 `dolfin.plot(u_sol2)`。生成的图形窗口如图 11-5 所示。

```python
In [60]: dolfin.plot(u_sol2)
```

![图 11-5](img/c21a613daf57e966c53c70908dccca0c_285_0.png)

**图 11-5.** *由 `dolfin` 库中的 `plot` 函数生成的网格函数 `u_sol2` 的图形*

使用 `dolfin.plot` 是快速可视化解或网格的好方法。但为了更好地控制可视化，通常需要将数据导出并在专用的可视化软件（如 ParaView）中绘制。¹ 为了将解 `u_sol1` 和 `u_sol2` 保存为可以使用 ParaView 打开的格式，我们可以使用 `dolfin.File` 对象生成 PVD 文件（VTK 文件的集合），并使用 `<<` 运算符以类似 C++ 流的方式将对象追加到文件中。

```python
In [61]: dolfin.File('u_sol1.pvd') << u_sol1
```

我们也可以使用此方法将多个对象添加到 PVD 文件中。

```python
In [62]: f = dolfin.File('u_sol_and_mesh.pvd')
   ...: f << mesh
   ...: f << u_sol1
   ...: f << u_sol2
```

将 FEniCS 对象的数据导出到可以使用外部可视化软件加载和可视化的文件，这种方法受益于强大可视化软件的诸多优势，例如交互性、并行处理以及对可视化的高度控制等。然而，在许多情况下，可能更倾向于在例如 Jupyter Notebook 中进行解和网格的可视化。对于一维、二维以及在某种程度上三维的相对简单的问题，我们可以使用 Matplotlib 直接可视化网格和解函数。为了能够使用 Matplotlib，我们需要获取一个与 FEniCS 函数对象对应的 NumPy 数组。有几种方法可以构建这样的数组。FEniCS 函数对象可以像函数一样被调用，传入一个坐标值数组（列表）。

```python
In [63]: u_sol1([0.21, 0.67])
Out[63]: 0.0466076997781351
```

这允许我们在问题域内的任意点评估解。我们也可以使用 `vector` 方法获取像 `u_sol1` 这样的函数对象在网格顶点处的值，作为一个 FEniCS 向量，然后可以使用 `np.array` 函数将其转换为 NumPy 数组。生成的 NumPy 数组是扁平的（一维的）。对于二维矩形网格（如当前示例），只需将扁平数组重塑为二维数组，就可以使用例如 Matplotlib 的 `pcolor`、`contour` 或 `plot_surface` 函数进行绘制。以下步骤将 `u_sol1` 和 `u_sol2` 函数对象的底层数据转换为 NumPy 数组，然后使用 Matplotlib 进行绘制。结果如图 11-6 所示。

```python
In [64]: u_mat1 = np.array(u_sol1.vector()).reshape(N1+1, N2+1)
In [65]: u_mat2 = np.array(u_sol2.vector()).reshape(N1+1, N2+1)
In [66]: X, Y = np.meshgrid(np.linspace(0, 1, N1+2), np.linspace(0, 1, N2+2))
In [67]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))
    ...:
    ...: c = ax1.pcolor(X, Y, u_mat1, cmap=mpl.cm.get_cmap('Reds'))
    ...: cb = plt.colorbar(c, ax=ax1)
    ...: ax1.set_xlabel(r"$x$", fontsize=18)
    ...: ax1.set_ylabel(r"$y$", fontsize=18)
    ...: cb.set_label(r"$u(x, y)$", fontsize=18)
    ...: cb.set_ticks([0.0, 0.02, 0.04, 0.06])
    ...:
    ...: c = ax2.pcolor(X, Y, u_mat2, cmap=mpl.cm.get_cmap('Reds'))
    ...: cb = plt.colorbar(c, ax=ax2)
    ...: ax2.set_xlabel(r"$x$", fontsize=18)
    ...: ax2.set_ylabel(r"$y$", fontsize=18)
    ...: cb.set_label(r"$u(x, y)$", fontsize=18)
    ...: cb.set_ticks([0.0, 0.02, 0.04])
```

![图 11-6](img/c21a613daf57e966c53c70908dccca0c_286_0.png)

用于生成图 11-6 的方法简单方便，但仅适用于矩形网格。对于更复杂的网格，顶点坐标不是结构化组织的，简单地重塑扁平数组数据是不够的。然而，表示问题域网格的 `Mesh` 对象包含每个顶点的坐标列表。结合 `Function` 对象的值，这些可以组合成一种可以使用 Matplotlib 的 `triplot` 和 `tripcolor` 函数绘制的形式。要使用这些绘图函数，我们首先需要从网格的顶点坐标创建一个 `Triangulation` 对象。

```python
In [68]: coordinates = mesh.coordinates()
   ...: triangles = mesh.cells()
   ...: triangulation = mpl.tri.Triangulation(
   ...:     coordinates[:, 0], coordinates[:, 1], triangles)
```

定义了三角剖分对象后，我们就可以使用 `triplot` 和 `tripcolor` 直接绘制 FEniCS 函数的数组数据，如下所示。生成的图形如图 11-7 所示。

```python
In [69]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 4))
   ...: ax1.triplot(triangulation)
   ...: ax1.set_xlabel(r"$x$", fontsize=18)
   ...: ax1.set_ylabel(r"$y$", fontsize=18)
   ...: cmap = mpl.cm.get_cmap('Reds')
   ...: c = ax2.tripcolor(triangulation, np.array(u_sol2.vector()), cmap=cmap)
   ...: cb = plt.colorbar(c, ax=ax2)
   ...: ax2.set_xlabel(r"$x$", fontsize=18)
   ...: ax2.set_ylabel(r"$y$", fontsize=18)
   ...: cb.set_label(r"$u(x, y)$", fontsize=18)
   ...: cb.set_ticks([0.0, 0.02, 0.04])
```

![图 11-7](img/c21a613daf57e966c53c70908dccca0c_287_0.png)

为了了解如何处理更复杂的边界条件，让我们再次考虑热传导方程，这次没有源项 $u_{xx} + u_{yy} = 0$，但具有以下边界条件：$u(x=0) = 3$，$u(x=1) = -1$，$u(y=0) = -5$，以及 $u(y=1) = 5$。这个问题在本章前面已经用有限差分法（FDM）求解过。让我们使用有限元法（FEM）再次求解这个问题。与前面的示例一样，让我们定义问题域的网格、函数空间以及试探函数和测试函数对象。

```python
In [70]: V = dolfin.FunctionSpace(mesh, 'Lagrange', 1)
In [71]: u = dolfin.TrialFunction(V)
In [72]: v = dolfin.TestFunction(V)
```

# 第11章 偏微分方程

接下来，定义偏微分方程的弱形式。此处，我们使用一个`dolfin.Constant`对象来表示$f$，并设$f=0$。

```
In [73]: a = dolfin.inner(dolfin.nabla_grad(u), dolfin.nabla_grad(v)) * dolfin.dx
In [74]: f = dolfin.Constant(0.0)
In [75]: L = f * v * dolfin.dx
```

接下来需要根据给定的规范定义边界条件。在本例中，我们不希望使用一个适用于整个边界的统一边界条件，因此需要利用传递给`DirichletBC`类的边界选择函数的第一个参数来区分边界的不同部分。为此，我们定义四个函数来分别选择上、下、左、右边界。

```
In [76]: def u0_top_boundary(x, on_boundary):
    ...:     # 在边界上且 y == 1 -> 上边界
    ...:     return on_boundary and abs(x[1]-1) < 1e-5
In [77]: def u0_bottom_boundary(x, on_boundary):
    ...:     # 在边界上且 y == 0 -> 下边界
    ...:     return on_boundary and abs(x[1]) < 1e-5
In [78]: def u0_left_boundary(x, on_boundary):
    ...:     # 在边界上且 x == 0 -> 左边界
    ...:     return on_boundary and abs(x[0]) < 1e-5
In [79]: def u0_right_boundary(x, on_boundary):
    ...:     # 在边界上且 x == 1 -> 右边界
    ...:     return on_boundary and abs(x[0]-1) < 1e-5
```

未知函数在各边界上的值是简单的常数，我们可以用`dolfin.Constant`的实例来表示。因此，我们可以为每个边界创建`DirichletBC`实例，并将生成的对象收集到一个列表`bcs`中。

```
In [80]: bc_t = dolfin.DirichletBC(V, dolfin.Constant(5), u0_top_boundary)
    ...: bc_b = dolfin.DirichletBC(V, dolfin.Constant(-5), u0_bottom_boundary)
    ...: bc_l = dolfin.DirichletBC(V, dolfin.Constant(3), u0_left_boundary)
    ...: bc_r = dolfin.DirichletBC(V, dolfin.Constant(-1), u0_right_boundary)
In [81]: bcs = [bc_t, bc_b, bc_r, bc_l]
```

通过指定这些边界条件，我们可以继续调用`dolfin.solve`来求解偏微分方程问题。将结果向量转换为NumPy数组后，使用Matplotlib的`pcolor`函数绘制解的图像。结果如图11-8所示。通过与图11-2所示的相应有限差分法计算结果进行比较，我们可以得出结论：两种方法给出了相同的结果。

```
In [82]: u_sol = dolfin.Function(V)
In [83]: dolfin.solve(a == L, u_sol, bcs)
In [84]: u_mat = np.array(u_sol.vector()).reshape(N1+1, N2+1)
In [85]: x = np.linspace(0, 1, N1+2)
    ...: y = np.linspace(0, 1, N1+2)
    ...: X, Y = np.meshgrid(x, y)
In [86]: fig, ax = plt.subplots(1, 1, figsize=(8, 6))
    ...: c = ax.pcolor(X, Y, u_mat, vmin=-5, vmax=5, cmap=mpl.cm.get_cmap('RdBu_r'))
    ...: cb = plt.colorbar(c, ax=ax)
    ...: ax.set_xlabel(r"$x_1$", fontsize=18)
    ...: ax.set_ylabel(r"$x_2$", fontsize=18)
    ...: cb.set_label(r"$u(x_1, x_2)$", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_289_0.png)

**图11-8.** *单位正方形各边具有不同狄利克雷边界条件的热方程稳态解*

到目前为止，我们使用有限元法解决了与有限差分法相同类型的问题，但有限元法的真正优势在考虑具有更复杂问题几何形状的偏微分方程问题时才首次显现。作为一个例证，考虑一个单位圆盘上的热方程，该圆盘被五个小圆穿孔，一个位于原点，另外四个小圆如图11-9所示。我们可以使用FEniCS附带的mshr库为这类几何形状生成网格。它提供了几何基元（Point、Circle、Rectangle等），这些基元可用于代数（集合）运算，以组合出感兴趣问题域的网格。首先，使用mshr.Circle创建一个以(0, 0)为中心的单位圆，然后减去对应于应移除网格部分的其他Circle对象。生成的网格如图11-9所示。

```
In [87]: r_outer = 1
   ...: r_inner = 0.25
   ...: r_middle = 0.1
   ...: x0, y0 = 0.4, 0.4
In [88]: segments = 100
   ...: domain = mshr.Circle(dolfin.Point(.0, .0), r_outer, segments) \
   ...:     - mshr.Circle(dolfin.Point(.0, .0), r_inner, segments) \
   ...:     - mshr.Circle(dolfin.Point( x0,  y0), r_middle, segments) \
   ...:     - mshr.Circle(dolfin.Point( x0, -y0), r_middle, segments) \
   ...:     - mshr.Circle(dolfin.Point(-x0,  y0), r_middle, segments) \
   ...:     - mshr.Circle(dolfin.Point(-x0, -y0), r_middle, segments)
In [89]: mesh = mshr.generate_mesh(domain, 10)
```

![](img/c21a613daf57e966c53c70908dccca0c_290_0.png)

**图11-9.** *由mshr库生成的网格对象*

该网格的一种物理解释是：该几何形状是穿过材料块的五根管道的横截面，例如，内部管道输送热流体，中间管道输送冷流体以冷却材料块（例如，被冷却管道包围的发动机气缸）。基于这种解释，将内部管道的边界条件设置为高值，$u_0(x,y)|_{x^2+y^2=r_{inner}^2} = 10$，将周围较小的管道设置为较低的值，$u_0(x,y)|_{(x-x_0)^2+(y-y_0)^2=r_{middle}^2} = 0$，其中$(x_0, y_0)$是每个小管道的中心。外边界未指定，这等价于诺伊曼边界条件的特殊情况：$\frac{\partial u(x)}{\partial n} = 0$。与之前一样，我们定义函数来筛选边界上的顶点。由于存在不同的边界条件，我们也必须使用坐标参数x来确定哪些顶点属于哪个边界。

```
In [90]: def u0_inner_boundary(x, on_boundary):
    ...:     x, y = x[0], x[1]
    ...:     return on_boundary and abs(np.sqrt(x**2 + y**2) - r_inner) < 5e-2
In [91]: def u0_middle_boundary(x, on_boundary):
    ...:     x, y = x[0], x[1]
    ...:     if on_boundary:
    ...:         for _x0 in [-x0, x0]:
    ...:             for _y0 in [-y0, y0]:
    ...:                 if abs(np.sqrt((x-_x0)**2+(y-_y0)**2) - r_middle) < 5e-2:
    ...:                     return True
    ...:     return False
In [92]: bc_inner = dolfin.DirichletBC(V, dolfin.Constant(10), u0_inner_boundary)
    ...: bc_middle = dolfin.DirichletBC(V, dolfin.Constant(0), u0_middle_boundary)
In [93]: bcs = [bc_inner, bc_middle]
```

一旦指定了网格和边界条件，我们就可以像往常一样继续定义函数空间、试探函数和测试函数，并构建偏微分方程问题的弱形式表示。

```
In [94]: V = dolfin.FunctionSpace(mesh, 'Lagrange', 1)
In [95]: u = dolfin.TrialFunction(V)
In [96]: v = dolfin.TestFunction(V)
In [97]: a = dolfin.inner(dolfin.nabla_grad(u), dolfin.nabla_grad(v)) * dolfin.dx
In [98]: f = dolfin.Constant(0.0)
In [99]: L = f * v * dolfin.dx
In [100]: u_sol = dolfin.Function(V)
```

求解和可视化问题也遵循与之前相同的模式。绘制解的结果如图11-10所示。

```
In [101]: dolfin.solve(a == L, u_sol, bcs)
In [102]: coordinates = mesh.coordinates()
    ...: triangles = mesh.cells()
    ...: triangulation = mpl.tri.Triangulation(
    ...:     coordinates[:, 0], coordinates[:, 1], triangles)
In [103]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 4))
    ...: ax1.triplot(triangulation)
    ...: ax1.set_xlabel(r"$x$", fontsize=18)
    ...: ax1.set_ylabel(r"$y$", fontsize=18)
    ...: c = ax2.tripcolor(
    ...:     triangulation, np.array(u_sol.vector()), cmap=mpl.cm.get_cmap("Reds"))
    ...: cb = plt.colorbar(c, ax=ax2)
    ...: ax2.set_xlabel(r"$x$", fontsize=18)
    ...: ax2.set_ylabel(r"$y$", fontsize=18)
    ...: cb.set_label(r"$u(x, y)$", fontsize=18)
    ...: cb.set_ticks([0.0, 5, 10, 15])
```

![](img/c21a613daf57e966c53c70908dccca0c_291_0.png)

这类几何形状的问题用有限差分法处理起来很困难，但使用有限元法可以相对轻松地解决。一旦我们获得有限元问题的解，即使对于复杂的问题边界，我们也可以相对轻松地以绘图以外的其他方式对解函数进行后处理。例如，我们可能对函数沿某一边界的值感兴趣。例如，在当前问题中，很自然地会查看问题域外半径处的温度，例如，观察由于四根冷却管道导致物体外部温度降低了多少。

要进行此类分析，我们需要一种方法从 `u_sol` 对象中提取边界值。我们可以通过定义一个描述边界的对象（此处使用 `dolfin.AutoSubDomain`）并将其应用于一个新的 `Function` 对象来实现，该对象用作从 `u_sol` 和 `mesh.coordinates()` 中选择所需元素的掩码。以下将此掩码函数称为 `mask_outer`。

```
In [104]: outer_boundary = dolfin.AutoSubDomain(
    ...:     lambda x, on_bnd: on_bnd and
    ...:         abs(np.sqrt(x[0]**2 + x[1]**2) - r_outer) < 5e-2)
In [105]: bc_outer = dolfin.DirichletBC(V, 1, outer_boundary)
In [106]: mask_outer = dolfin.Function(V)
In [107]: bc_outer.apply(mask_outer.vector())
In [108]: u_outer = u_sol.vector()[mask_outer.vector() == 1]
In [109]: x_outer = mesh.coordinates()[mask_outer.vector() == 1]
```

这些步骤创建了外边界条件的掩码，并将其应用于 `u_sol.vector()` 和 `mesh.coordinates()`，从而获得了外边界点的函数值和坐标。接下来，将边界数据绘制为 (x, y) 点与 x 轴之间角度的函数。结果如图 11-11 所示。

```
In [110]: phi = np.angle(x_outer[:, 0] + 1j * x_outer[:, 1])
In [111]: order = np.argsort(phi)
In [112]: fig, ax = plt.subplots(1, 1, figsize=(8, 4))
    ...: ax.plot(phi[order], u_outer[order], 's-', lw=2)
    ...: ax.set_ylabel(r'$u(x,y)$ at $x^2+y^2=1$', fontsize=18)
    ...: ax.set_xlabel(r'$\phi$', fontsize=18)
    ...: ax.set_xlim(-np.pi, np.pi)
```

![](img/c21a613daf57e966c53c70908dccca0c_292_0.png)

使用有限元法计算的偏微分方程解的精度与表示问题域的网格中的单元尺寸密切相关：更精细的网格会给出更精确的解。然而，增加网格中的单元数量也会使问题的计算需求更高。因此，必须在网格精度和可用计算资源之间进行权衡。具有非均匀分布单元的网格是处理这种权衡的重要工具。使用这样的网格，我们可以在未知函数预期值变化较快的地方使用较小的单元，而在不太重要的区域使用较少的单元。`dolfin` 库提供了一种使用 `dolfin.refine` 函数细化网格的简单方法。它以网格作为第一个参数，如果没有给出其他参数，它会均匀地细化网格并返回一个新网格。但是，`dolfin.refine` 函数也接受一个可选的第二个参数，用于描述应细化网格的哪些部分。此参数应是一个布尔值 `dolfin.MeshFunction` 实例，它充当一个掩码，标记哪些单元（cells）应被分割。例如，考虑一个单位圆的网格，但不包括 $x > 0$ 且 $y < 0$ 的象限部分。我们可以使用 `mshr.Circle` 和 `mshr.Rectangle` 为这个几何形状构建一个网格。

```
In [113]: domain = mshr.Circle(dolfin.Point(.0, .0), 1.0) \
    ...:     - mshr.Rectangle(dolfin.Point(0.0, -1.0), dolfin.Point(1.0, 0.0))
In [114]: mesh = mshr.generate_mesh(domain, 10)
```

生成的网格如图 11-12 的左侧部分所示。通常，使用在几何形状尖角附近具有更精细结构的网格是可取的。对于这个例子，尝试细化原点附近边缘周围的网格是合理的。为此，我们需要创建一个 `dolfin.MeshFunction` 实例；使用 `set_all` 方法将其所有元素初始化为 `False`；遍历元素并将靠近原点的元素标记为 `True`；最后调用 `dolfin.refine` 函数，并将网格和 `MeshFunction` 实例作为参数传入。我们可以重复此过程，直到获得足够精细的网格。以下代码以递减的待分割单元数量迭代调用 `dolfin.refine`。

```
In [115]: refined_mesh = mesh
    ...: for r in [0.5, 0.25]:
    ...:     cell_markers = dolfin.MeshFunction("bool", refined_mesh, dim=2)
    ...:     cell_markers.set_all(False)
    ...:     for cell in dolfin.cells(refined_mesh):
    ...:         if cell.distance(dolfin.Point(.0, .0)) < r:
    ...:             # 标记距离原点半径 r 内的单元以进行分割
    ...:             cell_markers[cell] = True
    ...:     refined_mesh = dolfin.refine(refined_mesh, cell_markers)
```

![](img/c21a613daf57e966c53c70908dccca0c_293_0.png)

生成的网格 `refined_mesh` 是原始网格的一个版本，在原点附近具有更精细的单元划分。以下代码绘制了两个网格以供比较，结果如图 11-12 所示。

```
In [116]: def mesh_triangulation(mesh):
    ...:     coordinates = mesh.coordinates()
    ...:     triangles = mesh.cells()
    ...:     triangulation = mpl.tri.Triangulation(
    ...:         coordinates[:, 0], coordinates[:, 1],
    ...:     )
    ...:     return triangulation
In [117]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 4))
    ...:
    ...: ax1.triplot(mesh_triangulation(mesh))
    ...: ax2.triplot(mesh_triangulation(refined_mesh))
    ...:
    ...: # 隐藏坐标轴和刻度
    ...: for ax in [ax1, ax2]:
    ...:     for side in ['bottom','right','top','left']:
    ...:         ax.spines[side].set_visible(False)
    ...:     ax.set_xticks([])
    ...:     ax.set_yticks([])
    ...:     ax.xaxis.set_ticks_position('none')
    ...:     ax.yaxis.set_ticks_position('none')
    ...:
    ...: ax.set_xlabel(r"$x$", fontsize=18)
    ...: ax.set_ylabel(r"$y$", fontsize=18)
```

使用 `dolfin.refine` 细化网格是改进使用几何图元表达式构建的简单网格的实用技术，例如本章中使用的网格。作为使用 FEniCS 的最后一个例子，让我们考虑另一个稳态热方程的例子，使用这个细化后的四分之三单位圆网格，我们在缺失的四分之一单位圆的垂直和水平边界上施加诺伊曼边界条件：对于垂直边缘，假设热流出由 $\nabla u \cdot \mathbf{n} = -2, x = 0, y < 0$ 描述，通过水平边缘，假设热流入由 $\nabla u \cdot \mathbf{n} = 1, x > 0, y = 0$ 描述，而外径向边界假设由狄利克雷边界条件 $u(x, y) = 0, x^2 + y^2 = 1$ 描述。

让我们像往常一样开始，为函数空间、测试函数和试验函数创建对象。

```
In [118]: mesh = refined_mesh
In [119]: V = dolfin.FunctionSpace(mesh, 'Lagrange', 1)
In [120]: u = dolfin.TrialFunction(V)
In [121]: v = dolfin.TestFunction(V)
```

对于具有诺伊曼边界条件的问题，我们需要在偏微分方程的弱形式中包含边界条件。回顾泊松方程的弱形式是 $\int_{\Omega} \nabla u \cdot \nabla v \, dx = \int_{\Omega} f v \, dx + \int_{\Gamma_N} g v \, d\Gamma$，因此与之前的例子相比，我们需要考虑额外的项 $\int_{\Gamma_N} g v \, d\Gamma$，这是在具有诺伊曼边界条件的边界上的积分。为了在弱形式规范中表示此积分的积分度量，我们可以使用 `dolfin.ds`，但为了能够区分边界的不同部分，我们首先需要标记边界部分。在 FEniCS 中实现这一点的一种方法是使用 `dolfin.MeshFunction` 对象，并为边界的每个不同部分分配一个唯一的整数值。首先，创建一个 `dolfin.MeshFunction` 实例。

```
In [122]: boundary_parts = dolfin.MeshFunction(
    ...:     "size_t", mesh, mesh.topology().dim()-1)
```

接下来，定义一个用于选择边界点的函数和一个从边界选择函数初始化的 `dolfin.AutoSubDomain` 实例。然后，`AutoSubDomain` 实例可以用一个标识整数值标记 `MeshFunction`（此处称为 `boundary_parts`）中的相应单元。以下代码行为网格的垂直边缘（其中 x = 0 且 y < 0）执行这些步骤。

```
In [123]: def v_boundary_func(x, on_boundary):
    ...:     """ 网格的垂直边缘，其中 x = 0 且 y < 0 """
    ...:     x, y = x[0], x[1]
    ...:     return on_boundary and abs(x) < 1e-4 and y < 0.0
In [124]: v_boundary = dolfin.AutoSubDomain(v_boundary_func)
In [125]: v_boundary.mark(boundary_parts, 0)
```

对网格的水平边缘（其中 y = 0 且 x > 0）重复相同的过程。

```
In [126]: def h_boundary_func(x, on_boundary):
    ...:     """ 网格的水平边缘，其中 y = 0 且 x > 0 """
    ...:     x, y = x[0], x[1]
    ...:     return on_boundary and abs(y) < 1e-4 and x > 0.0
In [127]: h_boundary = dolfin.AutoSubDomain(h_boundary_func)
In [128]: h_boundary.mark(boundary_parts, 1)
```

我们也可以使用相同的方法定义狄利克雷边界条件。标记由狄利克雷边界条件描述的边界部分，然后使用它创建 `dolfin.DirichletBC` 对象。

```
In [129]: def outer_boundary_func(x, on_boundary):
    ...:     x, y = x[0], x[1]
    ...:     return on_boundary and abs(x**2 + y**2-1) < 1e-2
In [130]: outer_boundary = dolfin.AutoSubDomain(outer_boundary_func)
In [131]: outer_boundary.mark(boundary_parts, 2)
In [132]: bc = dolfin.DirichletBC(V, dolfin.Constant(0.0), boundary_parts, 2)
```

一旦边界被标记，我们就可以创建偏微分方程的弱形式。由于这里使用了分区边界，我们必须使用 `mesh` 和 `boundary_parts` 对象，为积分度量 `dolfin.dx` 和 `dolfin.ds` 指定 `domain` 和 `subdomain` 参数。

```
In [133]: dx = dolfin.dx(domain=mesh, subdomain_data=boundary_parts)
In [134]: a = dolfin.inner(dolfin.nabla_grad(u), dolfin.nabla_grad(v)) * dx
In [135]: f = dolfin.Constant(0.0)
In [136]: g_v = dolfin.Constant(-2.0)
In [137]: g_h = dolfin.Constant(1.0)
In [138]: L = f * v * dolfin.dx(domain=mesh, subdomain_data=boundary_parts)
In [139]: L += g_v * v * dolfin.ds(0, domain=mesh, subdomain_data=boundary_parts)
In [140]: L += g_h * v * dolfin.ds(1, domain=mesh, subdomain_data=boundary_parts)
```

最后两个代码单元为网格的垂直和水平边添加了诺伊曼边界条件的新项。如前一节所定义，这些边界部分分别用整数0和1表示，这些整数作为参数传递给`dolfin.ds`，以选择对边界不同部分的积分。

```python
In [139]: u_sol = dolfin.Function(V)
In [140]: dolfin.solve(a == L, u_sol, bc)
```

一旦定义了偏微分方程弱形式的表示，我们就可以像前面的示例一样，使用`dolfin.solve`来求解问题。最后，使用Matplotlib的三角剖分绘图函数绘制解。结果如图11-13所示。该图显示，正如预期的那样，解在原点附近的边缘处具有更复杂的结构。在该区域使用具有更小单元的网格，是在不因使用均匀细网格而产生过高计算成本的情况下，获得足够分辨率的好方法。

```python
In [141]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 4))
    ...: triangulation = mesh_triangulation(mesh)
    ...: ax1.triplot(triangulation)
    ...: ax1.set_xlabel(r"$x$", fontsize=18)
    ...: ax1.set_ylabel(r"$y$", fontsize=18)
    ...:
    ...: data = np.array(u_sol.vector())
    ...: norm = mpl.colors.Normalize(-abs(data).max(), abs(data).max())
    ...: c = ax2.tripcolor(triangulation, data, norm=norm,
    ...:                   cmap=mpl.cm.get_cmap("RdBu_r"))
    ...: cb = plt.colorbar(c, ax=ax2)
    ...: ax2.set_xlabel(r"$x$", fontsize=18)
    ...: ax2.set_ylabel(r"$y$", fontsize=18)
    ...: cb.set_label(r"$u(x, y)$", fontsize=18)
    ...: cb.set_ticks([-.5, 0, .5])
```

![](img/c21a613daf57e966c53c70908dccca0c_296_0.png)

本节探讨的示例仅仅是FEniCS框架可用于解决的问题类型的一些简单演示。FEniCS中还有许多特性，我甚至无法在此提及。对于特别有兴趣解决偏微分方程问题的读者，我建议学习FEniCS书籍（Anders Logg, 2012）及其众多示例应用。特别是，我无法在此讨论的使用有限元法求解偏微分方程的重要方面包括：非平凡的诺伊曼边界条件（需要包含在偏微分方程弱形式的公式中）、向量值函数的偏微分方程、高维偏微分方程问题（例如，三维热传导方程）以及与时间相关的偏微分方程问题。这些主题以及许多其他主题在FEniCS框架中都得到了很好的支持。

## 总结

本章探讨了求解偏微分方程（PDE）的方法，以及这些方法如何在科学Python环境中应用。具体来说，它介绍了用于求解PDE问题的有限差分法（FDM）和有限元法（FEM），并使用这些方法求解了几个示例问题。FDM的优点是其简单性，并且对于易于应用的问题（简单的问题域、均匀离散化等）是一种非常实用的方法。对于更复杂的PDE问题，例如问题域更复杂的情况，FEM通常更合适。然而，FEM的数学理论更为复杂，实现也远为技术性。虽然Python中可以使用几种先进的FEM框架，但本章重点介绍了一个突出的例子：FEniCS框架。FEniCS是一个功能齐全的FEM软件，可用于广泛的PDE问题。通过这里考虑的示例，我们仅仅触及了该软件所能实现功能的皮毛。然而，希望本章研究的示例能让读者对使用FEM求解PDE问题，特别是使用FEniCS软件时的工作流程有一个大致的了解。

## 延伸阅读

尽管本章讨论了FDM和FEM，但还有其他成功且有用的方法用于数值求解PDE。例如，有限体积法（FVM）是FEM方法的一种变体，常用于流体动力学计算以及其他领域。Python库FiPy提供了一个使用该方法求解PDE问题的框架，P. Wesseling的《计算流体动力学原理》（Springer, 2009）对该方法进行了理论介绍。本章给出的关于FDM和FEM的理论背景信息确实非常简短，它仅仅是为了介绍这里使用的术语和符号。要认真使用FDM，特别是FEM方法，彻底理解这些方法的基础知识非常重要。

M. Gockenbach的《偏微分方程》（SIAM, 2011）和《理解与实现有限元法》（SIAM, 2006）、C. Johnson的《有限元法数值求解偏微分方程》（Dover, 2009）以及R. LeVeque的《常微分方程与偏微分方程的有限差分法：稳态与时间相关问题》（SIAM, 2007）对FDM和FEM提供了很好的介绍。

FEniCS书籍《基于有限元法的微分方程自动求解》（A. Logg等人著，Springer, 2012）可从FEniCS项目网站（[http://fenicsproject.org](http://fenicsproject.org)）免费在线获取，除了FEniCS软件本身的详细文档外，还包含了对FEM方法的精彩介绍。

# 第12章

## 数据处理与分析

前几章涵盖了传统科学计算的主要主题。这些主题为大多数计算工作奠定了基础。从本章开始，让我们继续探索数据处理与分析、统计和统计建模。首先，我们来看Pandas数据分析库。该库提供了方便的数据结构来表示数据序列和表格，并使得数据转换、分割、合并和转换变得容易。这些是将原始数据清洗成适合分析的整洁形式过程¹中的重要步骤。Pandas库建立在NumPy之上。它通过在处理数据时特别有用的特性对其进行了补充，例如带标签的索引、层次化索引、用于数据集比较和合并的数据对齐、缺失数据处理等等。因此，pandas库已成为Python中高级数据处理的事实标准库，特别是对于统计应用。Pandas库仅包含有限的统计建模支持（即线性回归）。其他软件包可用于更复杂的统计分析和建模，例如statsmodels、patsy和scikit-learn，这些将在后面的章节中介绍。然而，对于使用这些软件包进行统计建模，Pandas仍可用于数据表示和准备。因此，Pandas库是使用Python进行数据分析软件栈的关键组成部分。

> **Pandas** Pandas库是一个用于Python数据处理和分析的框架。在撰写本文时，Pandas的最新版本是2.3.1。有关Pandas库及其官方文档的更多信息，请参阅项目网站[http://pandas.pydata.org](http://pandas.pydata.org)。

本章的主要重点是介绍Pandas库的基本特性和用法。在本章末尾，我们将简要探讨建立在Matplotlib之上的统计可视化库Seaborn。该库提供了对表示为Pandas数据结构（或NumPy数组）的数据的快速便捷可视化。可视化是探索性数据分析的重要组成部分，Pandas库本身也提供了基本数据可视化功能（同样建立在Matplotlib之上）。Seaborn库通过提供额外的统计绘图功能和改进的样式更进一步：Seaborn库以其使用默认设置生成美观图形而著称。

> **Seaborn** Seaborn库是一个用于统计图形的可视化库。它建立在Matplotlib之上，并为常见的统计图形提供了易于使用的函数。在撰写本文时，Seaborn的最新版本是0.12.0。有关Seaborn及其官方文档的更多信息，请参阅[https://seaborn.pydata.org/index.html](https://seaborn.pydata.org/index.html)。

¹ 也称为数据整理或数据清洗

# 第12章 数据处理与分析

## 导入模块

本章主要使用 pandas 模块，它以 `pd` 为别名导入。

```python
In [1]: import pandas as pd
```

我们还需要 NumPy 和 Matplotlib，它们的导入方式如下。

```python
In [2]: import numpy as np
In [3]: import matplotlib.pyplot as plt
```

为了使 pandas 库生成的 Matplotlib 图形在视觉上更美观，可以使用 `mpl.style.use` 函数为统计图表选择合适的样式。

```python
In [4]: import matplotlib as mpl
   ...: mpl.style.use('ggplot')
```

本章稍后部分将使用 seaborn 模块，它以 `sns` 为别名导入。

```python
In [5]: import seaborn as sns
```

## Pandas 简介

本章的重点是用于数据分析的 pandas 库。pandas 库主要提供了用于表示和操作数据的数据结构和方法。Pandas 中的两种主要数据结构是 Series 和 DataFrame 对象，它们分别表示数据序列和表格数据。这两个对象都有一个索引，用于访问对象所表示数据中的元素或行。默认情况下，索引是从零开始的整数，类似于 NumPy 数组，但也可以使用任何标识符序列作为索引。

### Series

即使在最简单的例子中，使用标签而非整数来索引数据序列的优势也是显而易见的。考虑以下 Series 对象的构建。向构造函数传递一个整数列表，以创建一个表示所提供数据的 Series 对象。在 IPython 中显示该对象，会揭示 Series 对象的数据及其对应的索引。

```python
In [6]: s = pd.Series([909976, 8615246, 2872086, 2273305])
In [7]: s
Out[7]: 0     909976
        1    8615246
        2    2872086
        3    2273305
        dtype: int64
```

生成的对象是一个数据类型（dtype）为 int64 的 Series 实例，其元素由整数 0、1、2 和 3 索引。使用 `index` 和 `values` 属性，我们可以提取索引和存储在序列中的值的底层数据。

```python
In [8]: s.index
Out[8]: RangeIndex(start=0, stop=4, step=1)
In [9]: s.values
Out[9]: array([ 909976, 8615246, 2872086, 2273305], dtype=int64)
```

虽然使用整数索引的数组或数据序列是数据的完整功能表示，但它并不具有描述性。例如，如果数据代表四个欧洲首都的人口，那么使用城市名称作为索引而不是整数，既方便又具有描述性。使用 Series 对象，这是可以实现的，我们可以通过将 Series 对象的 `index` 属性分配给一个包含新索引的列表来完成此操作。我们还可以设置 Series 对象的 `name` 属性，为其赋予一个描述性名称。

```python
In [10]: s.index = ["Stockholm", "London", "Rome", "Paris"]
In [11]: s.name = "Population"
In [12]: s
Out[12]: Stockholm    909976
         London       8615246
         Rome         2872086
         Paris        2273305
         Name: Population, dtype: int64
```

现在数据所代表的含义一目了然。或者，我们也可以在创建 Series 对象时，通过关键字参数设置 `index` 和 `name` 属性。

```python
In [13]: s = pd.Series([909976, 8615246, 2872086, 2273305], name="Population",
       ...:               index=["Stockholm", "London", "Rome", "Paris"])
```

虽然完全可以直接将这些城市的人口数据存储在 NumPy 数组中，但即使在这个简单的例子中，当数据点用有意义的标签索引时，数据所代表的含义也清晰得多。当数据集的复杂性增加时，将数据的描述与数据本身紧密结合的好处就更加显著。

我们可以通过使用相应的索引（标签）进行索引，或者通过与索引同名的属性（如果索引标签是有效的 Python 符号名称）来直接访问 Series 中的元素。

```python
In [14]: s["London"]
Out[14]: 8615246
In [15]: s.Stockholm
Out[15]: 909976
```

使用索引列表对 Series 对象进行索引，会返回一个新的 Series 对象，其中包含原始数据的子集（对应于提供的索引列表）。

```python
In [16]: s[["Paris", "Rome"]]
Out[16]: Paris    2273305
         Rome     2872086
         Name: Population, dtype: int64
```

当数据序列表示为 Series 对象时，我们可以轻松地使用 Series 方法计算其描述性统计量：`count`（数据点数量）、`median`（计算中位数）、`mean`（计算平均值）、`std`（计算标准差）、`min` 和 `max`（最小值和最大值），以及 `quantile`（用于计算分位数）。

```python
In [17]: s.median(), s.mean(), s.std()
Out[17]: (2572695.5, 3667653.25, 3399048.5005155364)
In [18]: s.min(), s.max()
Out[18]: (909976, 8615246)
In [19]: s.quantile(q=0.25), s.quantile(q=0.5), s.quantile(q=0.75)
Out[19]: (1932472.75, 2572695.5, 4307876.0)
```

所有上述数据都包含在 `describe` 方法的输出中，该方法提供了 `Series` 对象所表示数据的摘要。

```python
In [20]: s.describe()
Out[20]: count    4.000000
mean    3667653.250000
std    3399048.500516
min    909976.000000
25%    1932472.750000
50%    2572695.500000
75%    4307876.000000
max    8615246.000000
Name: Population, dtype: float64
```

使用 `plot` 方法，我们可以快速轻松地生成可视化 `Series` 对象中数据的图表（参见图 12-1）。pandas 库使用 Matplotlib 进行绘图，我们可以通过 `ax` 参数选择性地将 Matplotlib `Axes` 实例传递给 `plot` 方法。图表的类型使用 `kind` 参数指定（有效选项包括 `line`、`hist`、`bar`、`barh`、`box`、`kde`、`density`、`area` 和 `pie`）。

```python
In [21]: fig, axes = plt.subplots(1, 4, figsize=(12, 3))
...: s.plot(ax=axes[0], kind='line', title='line')
...: s.plot(ax=axes[1], kind='bar', title='bar')
...: s.plot(ax=axes[2], kind='box', title='box')
...: s.plot(ax=axes[3], kind='pie', title='pie')
```

![](img/c21a613daf57e966c53c70908dccca0c_301_0.png)

### DataFrame

如前面的示例所示，pandas `Series` 对象为一维数组提供了一个方便的容器，它可以使用描述性标签来标记元素，并提供对描述性统计和可视化的快速访问。对于更高维度的数组（主要是二维数组或表格），相应的数据结构是 Pandas `DataFrame` 对象。它可以被视为具有共同索引的 `Series` 对象的集合。

初始化 DataFrame 的方法有很多种。对于简单的示例，最简单的方法是将嵌套的 Python 列表或字典传递给 DataFrame 对象的构造函数。例如，考虑上一节中使用的数据集的扩展，其中除了每个城市的人口外，我们还添加了一列来指定每个城市所属的国家。我们可以通过以下方式创建相应的 DataFrame 对象。

```python
In [22]: df = pd.DataFrame([[909976, "Sweden"],
       ...:                 [8615246, "United Kingdom"],
       ...:                 [2872086, "Italy"],
       ...:                 [2273305, "France"]])
In [23]: df
Out[23]:
```

|    |        0 | 1              |
|----|----------|----------------|
| 0  | 909976   | Sweden         |
| 1  | 8615246  | United Kingdom |
| 2  | 2872086  | Italy          |
| 3  | 2273305  | France         |

结果是一个具有行和列的表格数据结构。与 Series 对象一样，我们可以通过将标签序列分配给 `index` 属性来为行使用标签索引，此外，我们还可以将 `columns` 属性设置为列的标签序列。

```python
In [24]: df.index = ["Stockholm", "London", "Rome", "Paris"]
In [25]: df.columns = ["Population", "State"]
In [26]: df
Out[26]:
```

|            | Population | State          |
|------------|------------|----------------|
| Stockholm  | 909976     | Sweden         |
| London     | 8615246    | United Kingdom |
| Rome       | 2872086    | Italy          |
| Paris      | 2273305    | France         |

`index` 和 `columns` 属性也可以在创建 DataFrame 对象时使用相应的关键字参数进行设置。

```python
In [27]: df = pd.DataFrame([[909976, "Sweden"],
       ...:                 [8615246, "United Kingdom"],
       ...:                 [2872086, "Italy"],
       ...:                 [2273305, "France"]],
       ...:                index=["Stockholm", "London", "Rome", "Paris"],
       ...:                columns=["Population", "State"])
```

创建相同数据框的另一种方式（有时更方便）是传递一个字典，其中键是列标题，值是列数据。

# 第12章 数据处理与分析

```python
In [28]: df = pd.DataFrame(
    ...:     {"Population": [909976, 8615246, 2872086, 2273305],
    ...:      "State": ["Sweden", "United Kingdom", "Italy", "France"]},
    ...:     index=["Stockholm", "London", "Rome", "Paris"])
```

与之前一样，DataFrame中的底层数据可以通过`values`属性作为NumPy数组获取，而索引和列数组则分别通过`index`和`columns`属性获取。DataFrame中的每一列都可以通过列名作为属性来访问（或者通过列标签进行索引，例如`df["Population"]`）。

```python
In [29]: df.Population
Out[29]: Stockholm    909976
         London       8615246
         Rome         2872086
         Paris        2273305
         Name: Population, dtype: int64
```

从DataFrame中提取一列的结果是一个新的Series对象，我们可以使用上一节讨论的方法对其进行处理和操作。DataFrame实例的行可以通过`loc`索引器属性访问。索引此属性也会得到一个Series对象，它对应于原始数据框的一行。

```python
In [30]: df.loc["Stockholm"]
Out[30]: Population    909976
         State         Sweden
         Name: Stockholm, dtype: object
```

将行标签列表传递给`loc`索引器会得到一个新的DataFrame，它是原始DataFrame的子集，仅包含选定的行。

```python
In [31]: df.loc[["Paris", "Rome"]]
Out[31]: 
         Population State
         Paris      2273305    France
         Rome       2872086    Italy
```

`loc`索引器还可以通过传递行标签（或其列表）和列标签（或其列表）同时选择行和列。结果是一个DataFrame、一个Series或一个元素值，具体取决于选定的列数和行数。

```python
In [32]: df.loc[["Paris", "Rome"], "Population"]
Out[32]: Paris    2273305
         Rome     2872086
         Name: Population, dtype: int64
```

我们可以使用与Series对象相同的方法来计算描述性统计量。当为DataFrame调用这些方法（`mean`、`std`、`median`、`min`、`max`等）时，计算是针对每个具有数值数据类型的列进行的。

```python
In [33]: df.mean()
Out[33]: Population    3667653.25
dtype: float64
```

在这种情况下，两列中只有一列具有数值数据类型（名为Population的那一列）。使用DataFrame的`info`方法和`dtypes`属性，我们可以获取DataFrame内容的摘要以及每列的数据类型。

```python
In [34]: df.info()
<class 'pandas.core.frame.DataFrame'>
Index: 4 entries, Stockholm to Paris
Data columns (total 2 columns):
Population    4 non-null int64
State         4 non-null object
dtypes: int64(1), object(1)
memory usage: 96.0+ bytes
In [35]: df.dtypes
Out[35]: Population    int64
State         object
dtype: object
```

使用pandas的真正优势在处理比目前示例更大、更复杂的数据集时才会显现。这样的数据很少能被定义为可以传递给DataFrame初始化器的显式列表或字典。更现实的情况是，数据必须从文件或其他外部源读取。pandas库支持多种从不同格式文件读取数据的方法。这里，使用`read_csv`函数从CSV文件读取数据并创建DataFrame对象。²此函数接受许多可选参数来调整其行为。详情请参阅文档字符串`help(pd.read_csv)`。一些最有用的参数包括`header`（指定哪一行（如果有）包含列名的标题行）、`skiprows`（在开始读取数据之前要跳过的行数，或要跳过的行号列表）、`delimiter`（用作列值之间分隔符的字符）、`encoding`（文件中使用的编码名称，例如`utf-8`）和`nrows`（要读取的行数）。`pd.read_csv`函数的第一个也是唯一必需的参数是数据源的文件名或URL。例如，要读取存储在名为`european_cities.csv`的文件中的数据集³，其前五行如下所示，我们可以调用`pd.read_csv("european_cities.csv")`，因为默认分隔符是`","`，标题行默认取自第一行。然而，我们也可以明确写出所有这些选项。

```python
In [36]: !head -n 5 european_cities.csv
Rank,City,State,Population,Date of census
1,London, United Kingdom,"8,615,246",1 June 2014
2,Berlin, Germany,"3,437,916",31 May 2014
3,Madrid, Spain,"3,165,235",1 January 2014
4,Rome, Italy,"2,872,086",30 September 2014
In [37]: df_pop = pd.read_csv("european_cities.csv",
...:                     delimiter=",", encoding="utf-8", header=0)
```

²CSV，即逗号分隔值，是一种常见的文本格式，其中行存储在行中，列由逗号（或其他文本分隔符）分隔。有关此格式和其他文件格式的更多详细信息，请参见第18章。
³此数据集来自Wiki页面：http://en.wikipedia.org/wiki/Largest_cities_of_the_European_Union_by_population_within_city_limits

此数据集与本章前面使用的示例数据类似，但现在有额外的列和更多其他城市的行。一旦数据集被读入DataFrame对象，首先检查`info`方法给出的摘要以开始形成对数据集属性的概念是有用的。

```python
In [38]: df_pop.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 105 entries, 0 to 104
Data columns (total 5 columns):
Rank            105 non-null int64
City            105 non-null object
State           105 non-null object
Population      105 non-null object
Date of census  105 non-null object
dtypes: int64(1), object(4) memory usage: 4.9+ KB
```

这里，此数据集有105行，并且有五列。只有Rank列是数值数据类型。特别是，Population列还不是数值数据类型，因为其值的格式是"8,615,246"，因此被`read_csv`函数解释为字符串值。显示数据的表格视图也很有信息量。但是，此数据集太大，无法完整显示。在这种情况下，`head`和`tail`方法对于创建分别包含前几行和后几行的截断数据集非常方便。这些函数接受一个可选参数，指定截断的DataFrame中包含多少行。另请注意，`df.head(n)`等同于`df[:n]`，其中`n`是一个整数。

```python
In [39]: df_pop.head()
Out[39]:
```

| 排名 | 城市 | 国家 | 人口 | 人口普查日期 |
|---|---|---|---|---|
| 1 | 伦敦 | 英国 | 8,615,246 | 2014年6月1日 |
| 2 | 柏林 | 德国 | 3,437,916 | 2014年5月31日 |
| 3 | 马德里 | 西班牙 | 3,165,235 | 2014年1月1日 |
| 4 | 罗马 | 意大利 | 2,872,086 | 2014年9月30日 |
| 5 | 巴黎 | 法国 | 2,273,305 | 2013年1月1日 |

显示截断的DataFrame可以很好地了解数据的样子以及在数据准备好进行分析之前还需要完成哪些工作。通常，会以某种方式转换列，并通过按特定列排序或对索引排序来重新排列表格。以下探讨一些修改DataFrame对象的方法。首先，我们可以通过将Series对象赋值给按列名索引的DataFrame来创建新列和更新DataFrame中的列，并且可以使用Python的`del`关键字删除列。

`apply`方法是转换列内容的强大工具。它创建并返回一个新的Series对象，其中传递给`apply`的函数已应用于原始列中的每个元素。例如，我们可以使用`apply`方法通过传递一个lambda函数将Population列中的元素从字符串转换为整数，该函数从字符串中移除","字符并将结果转换为整数。这里，我们将转换后的列赋值给一个名为`NumericPopulation`的新列。使用相同的方法，通过使用字符串方法`strip`移除其元素中的多余空格来整理State值。

# 第12章 数据处理与分析

```python
In [40]: df_pop["NumericPopulation"] = df_pop.Population.apply(
    ...:     lambda x: int(x.replace(",", "")))
In [41]: df_pop["State"].values[:3]  # contains extra white spaces
Out[41]: array([' United Kingdom', ' Germany', ' Spain'], dtype=object)
In [42]: df_pop["State"] = df_pop["State"].apply(lambda x: x.strip())
In [43]: df_pop.head()
Out[43]:
```

| 排名 | 城市 | 国家 | 人口 | 人口普查日期 | 数值型人口 |
|---|---|---|---|---|---|
| 0 | 1 | 伦敦 | 英国 | 8,615,246 | 2014年6月1日 | 8615246 |
| 1 | 2 | 柏林 | 德国 | 3,437,916 | 2014年5月31日 | 3437916 |
| 2 | 3 | 马德里 | 西班牙 | 3,165,235 | 2014年1月1日 | 3165235 |
| 3 | 4 | 罗马 | 意大利 | 2,872,086 | 2014年9月30日 | 2872086 |
| 4 | 5 | 巴黎 | 法国 | 2,273,305 | 2013年1月1日 | 2273305 |

检查更新后DataFrame各列的数据类型，可以确认新列`NumericPopulation`确实是整数类型（而`Population`列保持不变）。

```python
In [44]: df_pop.dtypes
Out[44]: Rank                    int64
        City                   object
        State                  object
        Population             object
        Date of census         object
        NumericPopulation      int64
        dtype: object
```

我们可能还需要将索引更改为DataFrame的某一列。例如，在当前情况下，我们可以使用`City`列作为索引。这可以通过`set_index`方法实现，该方法接受一个参数，即要用作索引的列名。结果是一个新的DataFrame对象，原始DataFrame保持不变。此外，使用`sort_index`方法，我们可以根据索引对数据框进行排序。

```python
In [45]: df_pop2 = df_pop.set_index("City")
In [46]: df_pop2 = df_pop2.sort_index()
In [47]: df_pop2.head()
Out[47]:
```

| 城市 | 排名 | 国家 | 人口 | 人口普查日期 | 数值型人口 |
|---|---|---|---|---|---|
| 奥胡斯 | 92 | 丹麦 | 326,676 | 2014年10月1日 | 326676 |
| 阿利坎特 | 86 | 西班牙 | 334,678 | 2012年1月1日 | 334678 |
| 阿姆斯特丹 | 23 | 荷兰 | 813,562 | 2014年5月31日 | 813562 |
| 安特卫普 | 59 | 比利时 | 510,610 | 2014年1月1日 | 510610 |
| 雅典 | 34 | 希腊 | 664,046 | 2011年5月24日 | 664046 |

`sort_index`方法也接受一个列名列表，这会创建一个层次化索引。层次化索引使用索引标签的元组来寻址数据框中的行。我们可以使用带有整数值参数`level`的`sort_index`方法，根据层次化索引的第n级对DataFrame的行进行排序，其中`level=n`。以下示例创建了一个以`State`和`City`为索引的层次化索引，并使用`sort_index`方法按第一个索引（`State`）进行排序。

```python
In [48]: df_pop3 = df_pop.set_index(["State", "City"]).sort_index(level=0)
In [49]: df_pop3.head(7)
Out[49]:
```

| 国家 | 城市 | 排名 | 人口 | 人口普查日期 |
|---|---|---|---|---|
| 奥地利 | 维也纳 | 7 | 1794770 | 2015年1月1日 |
| 比利时 | 安特卫普 | 59 | 510610 | 2014年1月1日 |
| | 布鲁塞尔 | 16 | 1175831 | 2014年1月1日 |
| 保加利亚 | 普罗夫迪夫 | 84 | 341041 | 2013年12月31日 |
| | 索非亚 | 14 | 1291895 | 2014年12月14日 |
| | 瓦尔纳 | 85 | 335819 | 2013年12月31日 |
| 克罗地亚 | 萨格勒布 | 24 | 790017 | 2011年3月31日 |

具有层次化索引的DataFrame可以使用其零级索引进行部分索引（`df3.loc["Sweden"]`），或者使用所有层次化索引的元组进行完全索引（`df3.loc[("Sweden", "Gothenburg")]`）。

```python
In [50]: df_pop3.loc["Sweden"]
Out[50]:
In [51]: df_pop3.loc[("Sweden", "Gothenburg")]
Out[51]: Rank 53
Population 528,014
Date of census 31 March 2013
NumericPopulation 528014
Name: (Sweden, Gothenburg), dtype: object
```

| 城市 | 排名 | 人口 | 人口普查日期 | 数值型人口 |
|---|---|---|---|---|
| 哥德堡 | 53 | 528,014 | 2013年3月31日 | 528014 |
| 马尔默 | 102 | 309,105 | 2013年3月31日 | 309105 |
| 斯德哥尔摩 | 20 | 909,976 | 2014年1月31日 | 909976 |

如果我们想按某一列而不是索引进行排序，可以使用`sort_values`方法。它接受一个列名或列名列表，DataFrame将根据这些列进行排序。它还接受关键字参数`ascending`，这是一个布尔值或布尔值列表，用于指定相应列是按升序还是降序排序。

```python
In [52]: df_pop.set_index("City").sort_values(["State", "NumericPopulation"],
...: ascending=[False, True]).head()
Out[52]:
```

| 城市 | 排名 | 国家 | 人口 | 人口普查日期 | 数值型人口 |
|---|---|---|---|---|---|
| 诺丁汉 | 103 | 英国 | 308,735 | 2012年6月30日 | 308735 |
| 威勒尔 | 97 | 英国 | 320,229 | 2012年6月30日 | 320229 |
| 考文垂 | 94 | 英国 | 323,132 | 2012年6月30日 | 323132 |
| 韦克菲尔德 | 91 | 英国 | 327,627 | 2012年6月30日 | 327627 |
| 莱斯特 | 87 | 英国 | 331,606 | 2012年6月30日 | 331606 |

对于像`State`这样的分类数据，通常需要总结某一列包含多少个每个类别的值。这样的计数可以使用`value_counts`方法（Series对象的方法）来计算。例如，我们可以使用以下代码来统计每个国家在欧洲105个最大城市列表中拥有的城市数量。

```python
In [53]: city_counts = df_pop.State.value_counts()
In [54]: city_counts.head()
Out[54]: Germany          19
         United Kingdom    16
         Spain             13
         Poland            10
         Italy             10
         dtype: int64
```

这个例子表明，列表中拥有最多城市的国家是德国，有19个城市，其次是英国有16个城市，依此类推。一个相关的问题是，一个国家所有城市的总人口有多大。要回答这类问题，我们可以采用两种方法：首先，我们可以使用`State`和`City`创建一个层次化索引，并使用`groupby`和`sum`方法沿其中一个索引对DataFrame进行归约。在这种情况下，我们希望对索引级别`State`内的所有条目求和，因此可以使用`groupby(level="State").sum()`，这会消除`City`索引。为了展示，还将结果DataFrame按`NumericPopulation`列降序排序。

```python
In [55]: df_pop3 = df_pop[["State", "City", "NumericPopulation"]].set_index(
    ...:     ["State", "City"])
In [56]: df_pop4 = df_pop3.groupby(level="State").sum().sort_values(
    ...:     "NumericPopulation", ascending=False)
In [57]: df_pop4.head()
Out[57]:
```

| 国家 | 数值型人口 |
|---|---|
| 英国 | 16011877 |
| 德国 | 15119548 |
| 西班牙 | 10041639 |
| 意大利 | 8764067 |
| 波兰 | 6267409 |

其次，我们可以使用`groupby`方法，以列名而不是索引级别作为参数，来获得相同的结果。它允许按给定列的值对DataFrame的行进行分组，并对结果对象应用归约函数（例如，sum、mean、min、max等）。结果是一个新的DataFrame，以分组列为索引。使用这种方法，我们可以按以下方式计算按国家分组的105个城市的总人口。

```python
In [58]: df_pop5 = (df_pop[["State", "NumericPopulation"]]
    ...:             .groupby("State").sum()
    ...:             .sort_values("NumericPopulation", ascending=False))
```

注意，列"State"和"NumericPopulation"是通过使用我们需要在分组聚合中使用的列名列表进行索引从数据框中选择的。带有关键字参数`axis=1`的`drop`方法也可以从DataFrame中删除一列（使用`axis=0`删除行）。最后，使用Series对象的`plot`方法绘制城市数量和总人口的条形图。结果如图12-2所示。

```python
In [59]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))
    ...: city_counts.plot(kind='barh', ax=ax1)
    ...: ax1.set_xlabel("# cities in top 105")
    ...: df_pop5.NumericPopulation.plot(kind='barh', ax=ax2)
    ...: ax2.set_xlabel("Total pop. in top 105 cities")
```

![](img/c21a613daf57e966c53c70908dccca0c_309_0.png)

## 时间序列

时间序列是一种常见的数据形式，其中某个量在例如规则或不规则的时间戳处给出，或者在固定或可变的时间跨度（周期）内给出。在`pandas`中，有专门的数据结构来表示这些类型的数据。`Series`和`DataFrame`可以同时拥有描述时间戳和时间跨度的数据类型的列和索引。在处理时间数据时，使用时间数据类型对数据进行索引特别有用。使用`pandas`的时间序列索引器`DatetimeIndex`和`PeriodIndex`，我们可以执行许多常见的日期、时间、周期和日历操作，例如选择时间范围以及移动和重采样时间序列中的数据点。

要生成一个可以用作`pandas` `Series`或`DataFrame`对象索引的日期序列，我们可以，例如，使用`date_range`函数。它接受起始点作为日期时间字符串（或Python标准库中的`datetime`对象）作为第一个参数，并且可以使用`periods`关键字参数设置范围内的元素数量。

# 第12章 数据处理与分析

```python
In [60]: pd.date_range("2015-1-1", periods=31)
Out[60]: <class 'pandas.tseries.index.DatetimeIndex'>
         [2015-01-01, ..., 2015-01-31]
         Length: 31, Freq: D, Timezone: None
```

要指定时间戳的频率（默认为一天），我们可以使用 `freq` 关键字参数，并且可以不使用 `periods` 来指定点数，而是将起始和结束点作为日期和时间字符串（或 `datetime` 对象）作为第一和第二个参数。例如，我们可以使用以下代码生成2015年1月1日00:00到12:00之间的每小时时间戳。

```python
In [61]: pd.date_range("2015-1-1 00:00", "2015-1-1 12:00", freq="H")
Out[61]: <class 'pandas.tseries.index.DatetimeIndex'>
         [2015-01-01 00:00:00, ..., 2015-01-01 12:00:00]
         Length: 13, Freq: H, Timezone: None
```

`date_range` 函数返回一个 `DatetimeIndex` 实例，例如，它可以用作 `Series` 或 `DataFrame` 对象的索引。

```python
In [62]: ts1 = pd.Series(np.arange(31),
         ...:                index=pd.date_range("2015-1-1", periods=31))
In [63]: ts1.head()
Out[63]: 2015-01-01    0
         2015-01-02    1
         2015-01-03    2
         2015-01-04    3
         2015-01-05    4
         Freq: D, dtype: int64
```

`DatetimeIndex` 对象的元素可以使用日期和时间字符串进行索引访问。`DatetimeIndex` 中的元素是 `Timestamp` 类型，这是一个扩展了标准 Python `datetime` 对象的 pandas 对象（参见 Python 标准库中的 `datetime` 模块）。

```python
In [64]: ts1["2015-1-3"]
Out[64]: 2
In [65]: ts1.index[2]
Out[65]: Timestamp('2015-01-03 00:00:00', offset='D')
```

在许多方面，`Timestamp` 和 `datetime` 对象可以互换使用，并且 `Timestamp` 类与 `datetime` 类一样，具有用于访问时间字段的属性，如 `year`、`month`、`day`、`hour`、`minute` 等。然而，`Timestamp` 和 `datetime` 之间的一个显著区别是，`Timestamp` 存储的是纳秒级精度的时间戳，而 `datetime` 对象仅使用微秒级精度。

```python
In [66]: ts1.index[2].year, ts1.index[2].month, ts1.index[2].day
Out[66]: (2015, 1, 3)
In [67]: ts1.index[2].nanosecond
Out[67]: 0
```

我们可以使用 `to_pydatetime` 方法将 `Timestamp` 对象转换为标准的 Python `datetime` 对象。

```python
In [68]: ts1.index[2].to_pydatetime()
Out[68]: datetime.datetime(2015, 1, 3, 0, 0)
```

我们可以使用 datetime 对象列表来创建 pandas 时间序列。

```python
In [69]: import datetime
In [70]: ts2 = pd.Series(
    ...:     np.random.rand(2),
    ...:     index=[datetime.datetime(2015, 1, 1), datetime.datetime(2015, 2, 1)])
In [71]: ts2
Out[71]: 2015-01-01    0.683801
         2015-02-01    0.916209
         dtype: float64
```

为时间跨度序列定义的数据可以使用以 PeriodIndex 类为索引的 Series 和 DataFrame 对象来表示。我们可以通过传递 Period 对象列表来显式构造 PeriodIndex 类的实例，然后在创建 Series 或 DataFrame 对象时将其指定为索引。

```python
In [72]: periods = pd.PeriodIndex([pd.Period('2015-01'),
    ...:                           pd.Period('2015-02'),
    ...:                           pd.Period('2015-03')])
In [73]: ts3 = pd.Series(np.random.rand(3), index=periods)
In [74]: ts3
Out[74]: 2015-01    0.969817
         2015-02    0.086097
         2015-03    0.016567
         Freq: M, dtype: float64
In [75]: ts3.index
Out[75]: <class 'pandas.tseries.period.PeriodIndex'>
         [2015-01, ..., 2015-03]
         Length: 3, Freq: M
```

我们也可以使用 `to_period` 方法（该方法接受一个指定周期频率的参数，这里 'M' 表示月份）将由 DatetimeIndex 对象索引的 Series 或 DataFrame 对象转换为 PeriodIndex。

```python
In [76]: ts2.to_period('M')
Out[76]: 2015-01    0.683801
         2015-02    0.916209
         Freq: M, dtype: float64
```

本节的剩余部分将通过示例探讨 pandas 时间序列的特定功能。让我们看看如何操作两个包含给定时间戳温度测量序列的时间序列。一个数据集来自室内温度传感器，另一个来自室外温度传感器，观测频率大约为每10分钟一次，覆盖了2014年的大部分时间。这两个数据文件 `temperature_indoor_2014.tsv` 和 `temperature_outdoor_2014.tsv` 是 TSV（制表符分隔值，CSV 格式的一种变体）文件，包含两列：第一列是 Unix 时间戳（自1970年1月1日以来的秒数），第二列是摄氏度测量温度。例如，以下是室外数据集的前五行。

```python
In [77]: !head -n 5 temperature_outdoor_2014.tsv
1388530986    4.380000
1388531586    4.250000
1388532187    4.190000
1388532787    4.060000
1388533388    4.060000
```

我们可以使用 `read_csv` 读取数据文件，并指定列之间的分隔符是 TAB 字符：`delimiter="\t"`。在读取这两个文件时，我们还使用 `names` 关键字参数显式指定了列名，因为本例中的文件没有包含列名的标题行。

```python
In [78]: df1 = pd.read_csv('temperature_outdoor_2014.tsv', delimiter="\t",
   ...:                    names=["time", "outdoor"])
In [79]: df2 = pd.read_csv('temperature_indoor_2014.tsv', delimiter="\t",
   ...:                    names=["time", "indoor"])
```

一旦我们为时间序列数据创建了 DataFrame 对象，通过显示前几行来检查数据是很有信息量的。

```python
In [80]: df1.head()
Out[80]:
```

| | time | outdoor |
|---|---|---|
| 0 | 1388530986 | 4.38 |
| 1 | 1388531586 | 4.25 |
| 2 | 1388532187 | 4.19 |
| 3 | 1388532787 | 4.06 |
| 4 | 1388533388 | 4.06 |

对时间序列数据进行有意义表示的下一步是使用 `to_datetime` 并指定 `unit="s"` 参数将 Unix 时间戳转换为日期和时间对象。此外，我们使用 `tz_localize` 对时间戳进行本地化（分配时区），并使用 `tz_convert` 将时区属性转换为欧洲/斯德哥尔摩时区。我们还使用 `set_index` 将 `time` 列设置为索引。

```python
In [81]: df1.time = (pd.to_datetime(df1.time.values, unit="s")
   ...:             .tz_localize('UTC').tz_convert('Europe/Stockholm'))
In [82]: df1 = df1.set_index("time")
In [83]: df2.time = (pd.to_datetime(df2.time.values, unit="s")
   ...:             .tz_localize('UTC').tz_convert('Europe/Stockholm'))
In [84]: df2 = df2.set_index("time")
In [85]: df1.head()
Out[85]:
```

| Time | outdoor |
|---|---|
| 2014-01-01 00:03:06+01:00 | 4.38 |
| 2014-01-01 00:13:06+01:00 | 4.25 |
| 2014-01-01 00:23:07+01:00 | 4.19 |
| 2014-01-01 00:33:07+01:00 | 4.06 |
| 2014-01-01 00:43:08+01:00 | 4.06 |

显示室外温度数据集数据框的前几行表明索引是一个日期和时间对象。以适当的日期和时间对象表示的时间序列索引（与使用表示 Unix 时间戳的整数相比）使我们能够轻松执行许多面向时间的操作。在更详细地探索数据之前，让我们绘制这两个时间序列以了解数据的样子。我们可以使用 `DataFrame.plot` 方法；结果如图12-3所示。请注意，八月份有一部分数据缺失。不完美的数据是一个常见问题，适当处理缺失数据是 pandas 库使命宣言的重要组成部分。

```python
In [86]: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
   ...: df1.plot(ax=ax)
   ...: df2.plot(ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_313_0.png)

显示 `DataFrame` 对象的 `info` 方法的结果也很有启发性。这样做告诉我们，这个数据集有近50,000个数据点，包含从2014-01-01 00:03:06开始到2014-12-30 23:56:35结束的数据点。

```python
In [87]: df1.info()
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 49548 entries, 2014-01-01 00:03:06+01:00 to 2014-12-30 23:56:35+01:00
Data columns (total 1 columns):
outdoor    49548 non-null float64
dtypes: float64(1) memory usage: 774.2 KB
```

时间序列上的一个常见操作是选择和提取部分数据。例如，从包含整个2014年的完整数据集中，我们可能只对选择和分析一月份的数据感兴趣。在 pandas 中，我们可以通过几种方式实现这一点。例如，我们可以使用 `DataFrame` 的布尔索引要创建一个数据子集的DataFrame。为了创建选择一月份数据的布尔索引掩码，我们可以利用pandas的时间序列特性，它允许我们将时间序列索引与日期时间的字符串表示进行比较。在下面的代码中，像 `df1.index >= "2014-1-1"` 这样的表达式（其中 `df1.index` 是一个 `DateTimeIndex` 时间实例）会生成一个布尔NumPy数组，该数组可用作掩码来选择所需的元素。

```
In [88]: mask_jan = (df1.index >= "2014-1-1") & (df1.index < "2014-2-1")
In [89]: df1_jan = df1[mask_jan]
In [90]: df1_jan.info()
<class 'pandas.core.frame.DataFrame'>
DatetimeIndex: 4452 entries, 2014-01-01 00:03:06+01:00 to 2014-01-31 23:56:58+01:00
Data columns (total 1 columns):
outdoor    4452 non-null float64
dtypes: float64(1) memory usage: 69.6 KB
```

或者，我们可以直接使用切片语法配合日期时间字符串。

```
In [91]: df2_jan = df2["2014-1-1":"2014-1-31"]
```

结果是两个DataFrame对象 `df1_jan` 和 `df2_jan`，它们仅包含一月份的数据。使用 `plot` 方法绘制这个原始数据的子集，得到如图12-4所示的图表。

```
In [92]: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
   ...: df1_jan.plot(ax=ax)
   ...: df2_jan.plot(ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_314_0.png)

与Python标准库中的 `datetime` 类类似，pandas中用于表示时间值的 `Timestamp` 类具有用于访问 `year`、`month`、`day`、`hour`、`minute` 等字段的属性。这些字段在处理时间序列时特别有用。例如，假设我们希望计算一年中每个月的平均温度。在这种情况下，让我们首先创建一个新列 `month`，我们将其赋值给 `DateTimeIndex` 索引器的 `Timestamp` 值的 `month` 字段。为了从每个 `Timestamp` 值中提取 `month` 字段，我们首先调用 `reset_index` 将索引转换为数据框中的一列（在这种情况下，新的DataFrame对象会退回到使用整数索引），之后我们可以在新创建的时间列上使用 `apply` 函数。⁴

> ⁴ 我们也可以直接使用 `DateTimeIndex` 索引对象的 `month` 方法，但为了演示，这里使用了一种更明确的方法。

# 第12章 数据处理与分析

```
In [93]: df1_month = df1.reset_index()
In [94]: df1_month["month"] = df1_month.time.apply(lambda x: x.month)
In [95]: df1_month.head()
Out[95]:
```

| time | outdoor | month |
|---|---|---|
| 0 | 2014-01-01 00:03:06+01:00 | 4.38 | 1 |
| 1 | 2014-01-01 00:13:06+01:00 | 4.25 | 1 |
| 2 | 2014-01-01 00:23:07+01:00 | 4.19 | 1 |
| 3 | 2014-01-01 00:33:07+01:00 | 4.06 | 1 |
| 4 | 2014-01-01 00:43:08+01:00 | 4.06 | 1 |

接下来，我们可以按新的 `month` 字段对DataFrame进行分组，并使用 `mean` 函数对分组值进行聚合，以计算每个组内的平均值。

```
In [96]: df1_month = df1_month[
    ...:     ["month", "outdoor"]].groupby("month").aggregate(np.mean)
In [97]: df2_month = df2.reset_index()
In [98]: df2_month["month"] = df2_month.time.apply(lambda x: x.month)
In [99]: df2_month = df2_month[
    ...:     ["month", "indoor"]].groupby("month").aggregate(np.mean)
```

对第二个DataFrame（室内温度）重复相同的过程后，我们可以使用 `join` 方法将 `df1_month` 和 `df2_month` 合并成一个单独的DataFrame。

```
In [100]: df_month = df1_month.join(df2_month)
In [101]: df_month.head(3)
Out[101]:
```

| time | outdoor | indoor |
|---|---|---|
| 1 | -1.776646 | 19.862590 |
| 2 | 2.231613 | 20.231507 |
| 3 | 4.615437 | 19.597748 |

我们仅用几行代码就利用了Pandas的数据处理能力来转换和计算数据。通常有很多方法可以组合pandas提供的工具来进行相同或类似的分析。对于当前示例，我们可以使用 `to_period` 和 `groupby` 方法以及 `concat` 函数（它与 `join` 类似，将DataFrame组合成一个单独的DataFrame）在单行代码中完成整个过程。

```
In [102]: df_month = pd.concat(
    ...:     [df.to_period("M").groupby(level=0).mean()
    ...:      for df in [df1, df2]], axis=1)
In [103]: df_month.head(3)
Out[103]:
```

| time | outdoor | indoor |
| :--- | :--- | :--- |
| 2014-01 | -1.776646 | 19.862590 |
| 2014-02 | 2.231613 | 20.231507 |
| 2014-03 | 4.615437 | 19.597748 |

为了可视化结果，使用DataFrame方法 `plot` 将月平均温度绘制为条形图和箱线图。结果如图12-5所示。

```
In [104]: fig, axes = plt.subplots(1, 2, figsize=(12, 4))
   ...: df_month.plot(kind='bar', ax=axes[0])
   ...: df_month.plot(kind='box', ax=axes[1])
```

![](img/c21a613daf57e966c53c70908dccca0c_316_0.png)

最后，pandas时间序列对象的一个便捷功能是能够使用 `resample` 方法对时间序列进行上采样和下采样。重采样意味着改变时间序列中的数据点数量。它可以增加（上采样）或减少（下采样）。对于上采样，我们需要选择一种填充缺失值的方法；对于下采样，我们需要选择一种方法来聚合每个新采样点之间的多个采样点。`resample` 方法期望一个字符串作为第一个参数，该字符串指定重采样时间序列中新数据点的周期。例如，字符串 `H` 表示一小时，字符串 `D` 表示一天，字符串 `M` 表示一个月，依此类推。⁵ 我们可以将这些组合在简单的表达式中，例如 `7D`，表示七天。`resample` 方法返回一个重采样器对象，我们可以对其调用聚合方法，如 `mean` 和 `sum`，以获得重采样后的数据。

为了说明 `resample` 方法的使用，考虑前面两个包含温度数据的时间序列。原始采样频率大约为10分钟，这意味着一年中有大量数据点。出于绘图目的或为了比较在略有不同时间戳采样的两个时间序列，通常需要对原始数据进行下采样。这可以得到不那么密集的图表和规则间隔的时间序列，便于相互比较。以下代码将室外温度时间序列重采样为四种不同的采样频率，并绘制结果时间序列。我们还将室外和室内时间序列重采样为每日平均值，然后相减得到全年室内外每日平均温差（见图12-6）。在处理时间序列时，这类操作非常方便，这也是pandas库大放异彩的众多领域之一。

> ⁵ 有大量可用的时间单位代码。更多信息，请参阅Pandas参考手册中的“偏移别名”和“锚定偏移”部分。

# 第12章 数据处理与分析

```
In [105]: df1_hour = df1.resample("H").mean()
In [106]: df1_hour.columns = ["outdoor (hourly avg.)"]
In [107]: df1_day = df1.resample("D").mean()
In [108]: df1_day.columns = ["outdoor (daily avg.)"]
In [109]: df1_week = df1.resample("7D").mean()
In [110]: df1_week.columns = ["outdoor (weekly avg.)"]
In [111]: df1_month = df1.resample("M").mean()
In [112]: df1_month.columns = ["outdoor (monthly avg.)"]
In [113]: df_diff = (df1.resample("D").mean().outdoor -
    ...:            df2.resample("D").mean().indoor)
In [114]: fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 6))
    ...: df1_hour.plot(ax=ax1, alpha=0.25)
    ...: df1_day.plot(ax=ax1)
    ...: df1_week.plot(ax=ax1)
    ...: df1_month.plot(ax=ax1)
    ...: df_diff.plot(ax=ax2)
    ...: ax2.set_title("temperature difference between outdoor and indoor")
    ...: fig.tight_layout()
```

![](img/c21a613daf57e966c53c70908dccca0c_317_0.png)

**图12-6。** *室外温度，重采样为小时、日、周和月平均值（上）。室内外每日温差（下）*

作为上采样的一个示例，考虑以下示例，它将数据框 `df1` 重采样为5分钟的采样频率，使用三种不同的聚合方法（`mean`、`ffill` 前向填充和 `bfill` 后向填充）。原始采样频率约为10分钟，因此这次重采样是上采样。结果是三个新的数据框使用 `concat` 函数组合成一个单独的DataFrame对象。以下示例还显示了数据框的前五行。请注意，每隔一个数据点就是一个新的采样点，根据聚合方法的值，这些值会根据指定的策略进行填充（或不填充）。当未选择填充策略时，相应的值使用 `NaN` 值标记为缺失。In [115]: pd.concat(
    ...:     [df1.resample("5min").mean().rename(columns={"outdoor": 'None'}),
    ...:      df1.resample("5min").ffill().rename(columns={"outdoor": 'ffill'}),
    ...:      df1.resample("5min").bfill().rename(columns={"outdoor": 'bfill'})],
    ...:     axis=1).head()
Out[115]:

| time | None | ffill | bfill |
| :--- | :--- | :--- | :--- |
| 2014-01-01 00:00:00+01:00 | 4.38 | 4.38 | 4.38 |
| 2014-01-01 00:05:00+01:00 | NaN | 4.38 | 4.25 |
| 2014-01-01 00:10:00+01:00 | 4.25 | 4.25 | 4.25 |
| 2014-01-01 00:15:00+01:00 | NaN | 4.25 | 4.19 |
| 2014-01-01 00:20:00+01:00 | 4.19 | 4.19 | 4.19 |

## Seaborn 图形库

Seaborn 图形库构建于 Matplotlib 之上，它提供了用于生成图形的函数，这些函数在处理统计和数据分析时非常有用，包括分布图、核密度图、联合分布图、因子图、热力图、分面图以及多种可视化回归的方法。它还提供了在图形中为数据着色的方法以及众多精心设计的调色板。Seaborn 库的创建非常注重其生成图形的美学效果，因此该库生成的图形往往既美观又信息丰富。Seaborn 库区别于底层的 Matplotlib 库之处在于，它为特定的应用领域——即统计分析和数据可视化——提供了完善的高级图形函数。使用该库可以轻松生成标准统计图形，这使其成为探索性数据分析中的宝贵工具。

要开始使用 Seaborn 库，请使用 `sns.set` 函数为其生成的图形设置样式。让我们使用名为 `darkgrid` 的样式，它会生成带有灰色背景的图形（也可以尝试 `whitegrid` 样式）。

```
In [116]: sns.set(style="darkgrid")
```

导入 seaborn 并为库设置样式会改变 Matplotlib 图形外观的默认设置，包括 pandas 库生成的图形。例如，考虑之前使用的室内和室外温度时间序列的以下绘图。生成的图形如图 12-7 所示，尽管该图形是使用 pandas DataFrame 的 `plot` 方法生成的，但使用 `sns.set` 函数已经改变了图形的外观（与图 12-3 进行比较）。

```
In [117]: df1 = pd.read_csv('temperature_outdoor_2014.tsv', delimiter="\t",
    ...:                   names=["time", "outdoor"])
    ...: df1.time = (pd.to_datetime(df1.time.values, unit="s")
    ...:            .tz_localize('UTC').tz_convert('Europe/Stockholm'))
    ...: df1 = df1.set_index("time").resample("10min").mean()
In [118]: df2 = pd.read_csv('temperature_indoor_2014.tsv', delimiter="\t",
    ...:                   names=["time", "indoor"])
    ...: df2.time = (pd.to_datetime(df2.time.values, unit="s")
    ...:             .tz_localize('UTC').tz_convert('Europe/Stockholm'))
    ...: df2 = df2.set_index("time").resample("10min").mean()
In [119]: df_temp = pd.concat([df1, df2], axis=1)
In [120]: fig, ax = plt.subplots(1, 1, figsize=(8, 4))
    ...: df_temp.resample("D").mean().plot(y=["outdoor", "indoor"], ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_319_0.png)

**图 12-7.** *使用 Pandas 库通过 Matplotlib 生成的时间序列图，采用了 Seaborn 库设置的绘图样式*

除了生成美观的图形外，Seaborn 库的主要优势在于其易于使用的统计图集合。例如 `kdeplot` 和 `histplot`，它们分别绘制核密度估计图和带有叠加核密度估计的直方图。例如，以下两行代码生成了图 12-8 所示的图形。该图中的蓝色和绿色实线是核密度估计，也可以使用 `kdeplot` 函数单独绘制（此处未显示）。

```
In [121]: sns.histplot(
    ...:     df_temp.to_period("M")["outdoor"]["2014-04"].dropna().values,
    ...:     bins=50, kde=True)
    ...: sns.histplot(
    ...:     df_temp.to_period("M")["indoor"]["2014-04"].dropna().values,
    ...:     bins=50, kde=True)
```

![](img/c21a613daf57e966c53c70908dccca0c_320_0.png)

**图 12-8.** *对应于四月份的室内和室外数据子集的直方图（条形）和核密度图（实线）*

kdeplot 函数也可以处理二维数据，显示联合核密度估计的等高线图。我们可以使用 jointplot 函数绘制两个独立数据集的联合分布。以下示例使用 kdeplot 和 jointplot 来显示室内和室外数据序列之间的相关性，在可视化之前，这些数据被重采样为小时平均值。（使用 dropna 方法删除缺失值，因为 seaborn 模块中的函数不接受包含缺失数据的数组。）结果如图 12-9 所示。

```
In [122]: sns.kdeplot(
    ...:     x=df_temp.resample("H").mean()["outdoor"].dropna().values,
    ...:     y=df_temp.resample("H").mean()["indoor"].dropna().values,
    ...:     fill=False)
In [123]: with sns.axes_style("white"):
    ...:     sns.jointplot(x=df_temp.resample("H").mean()["outdoor"].values,
    ...:                   y=df_temp.resample("H").mean()["indoor"].values,
    ...:                   kind="hex")
```

![](img/c21a613daf57e966c53c70908dccca0c_320_1.png)

**图 12-9.** *二维核密度估计等高线（左）和室内与室外温度数据集的联合分布（右）。室外温度显示在 x 轴上，室内温度显示在 y 轴上*

seaborn 库还提供了处理分类数据的函数。对于具有分类变量的数据集，一种常用且简单的图形类型是标准箱线图，用于可视化数据集的描述性统计量（最小值、最大值、中位数和四分位数）。标准箱线图的一个有趣变体是小提琴图，其中核密度估计以箱线图的宽度显示。`boxplot` 和 `violinplot` 函数可以生成此类图形，如下例所示，生成的图形如图 12-10 所示。

```
In [124]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(8, 4))
    ...: sns.boxplot(df_temp.dropna(), ax=ax1, palette="pastel")
    ...: sns.violinplot(df_temp.dropna(), ax=ax2, palette="pastel")
```

![](img/c21a613daf57e966c53c70908dccca0c_321_0.png)

**图 12-10.** 室内和室外温度数据集的箱线图（左）和小提琴图（右）

作为小提琴图的进一步示例，考虑按月份划分的室外温度数据集，这可以通过将数据框索引的月份字段作为第二个参数传递来生成（用于将数据分组到类别中）。生成的图形如图 12-11 所示，它紧凑而信息丰富地可视化了每年每个月的温度分布。

```
In [125]: sns.violinplot(x=df_temp.dropna().index.month,
    ...:                 y=df_temp.dropna().outdoor, color="skyblue")
```

![](img/c21a613daf57e966c53c70908dccca0c_322_0.png)

**图 12-11.** *按月份分组的室外温度小提琴图*

热力图是处理分类变量时另一种方便的图形类型，尤其适用于具有许多类别的变量。Seaborn 库提供了 `heatmap` 函数来生成此类图形。例如，使用室外温度数据集，我们可以通过从索引中提取这些字段并将其分配到数据字段的新列中来创建两个分类列 `month` 和 `hour`。接下来，我们可以使用 `pandas` 中的 `pivot_table` 函数将列转换为表格（矩阵），其中两个选定的分类变量构成新的索引和列。这里，让我们将温度数据集进行透视，使一天中的小时成为列，一年中的月份成为行（索引）。为了聚合落在每个小时-月份类别中的多个数据点，使用 `aggfunc=np.mean` 参数来计算所有值的平均值。

```
In [126]: df_temp["month"] = df_temp.index.month
    ...: df_temp["hour"] = df_temp.index.hour
In [127]: table = pd.pivot_table(
    ...:     df_temp, values='outdoor', index=['month'], columns=['hour'],
    ...:     aggfunc=np.mean)
```

一旦我们创建了透视表，就可以使用 Seaborn 中的 heatmap 函数将其可视化为热力图。结果如图 12-12 所示。

```
In [128]: fig, ax = plt.subplots(1, 1, figsize=(8, 4))
    ...: sns.heatmap(table, ax=ax)
```

## 第12章 ■ 数据处理与分析

Seaborn库包含的统计可视化工具远比我们在此所能介绍的要多。然而，我希望通过展示该库能实现的一些示例，来阐明Seaborn库的精髓——一个用于统计分析和数据探索的便捷工具，能够以最小的努力生成许多标准的统计图形。接下来的章节将展示Seaborn库应用的更多示例。

## 总结

本章探讨了使用Pandas库进行数据表示和处理，并简要介绍了Seaborn可视化库提供的统计图形工具。Pandas库为Python中完成的大量数据整理工作提供了后端支持。它通过在NumPy数组之上的数据表示层添加一个更高级的抽象层，并提供操作底层数据的附加方法来实现这一点。数据加载、转换和操作的简便性使其成为Python数据处理工作流中不可或缺的一部分。Pandas库还包含用于可视化其数据结构所表示数据的基本函数。快速可视化以Pandas序列和数据框表示的数据，是探索性数据分析和数据展示的重要工具。Seaborn库更进一步，提供了丰富的统计图形集合，通常只需一行代码即可生成。Seaborn库中的许多函数可以直接操作Pandas数据结构。

## 延伸阅读

该库的原始创建者W. McKinney在《*Python for Data Analysis*》（O'Reilly 2013）一书中对Pandas库进行了精彩的介绍，该书也对NumPy进行了相当详细的介绍。Pandas官方文档可在 [http://pandas.pydata.org/pandas-docs/stable](http://pandas.pydata.org/pandas-docs/stable) 获取，它提供了该库功能的易懂且详细的描述。另一个学习Pandas的优秀在线资源是 [http://github.com/jvns/pandas-cookbook](http://github.com/jvns/pandas-cookbook)。关于数据可视化，我们介绍了Seaborn库，其网站上的文档对其进行了很好的描述。关于更高级的可视化工具，也值得探索Python的ggplot库，http://ggplot.yhathq.com，它是基于L. Wilkinson（Springer, 2005）著名的《*The Grammar of Graphics*》的实现。该库也与Pandas库紧密集成，在分析数据时提供了便捷的统计可视化工具。有关Python可视化的更多信息，请参阅S. Vaingast的《*Beginning Python Visualization*》（Apress, 2014）。

## 第13章

## 统计学

统计学长期以来一直是数学的一个领域，它与几乎所有科学和工程的应用学科，以及商业、医学和其他使用数据获取知识和做出决策的领域都密切相关。随着近年来数据分析的激增，人们对统计方法重新产生了兴趣。但计算机辅助统计学有着悠久的历史，它是一个传统上由特定领域的软件包和编程环境主导的领域，例如S语言，以及更近期的其开源对应物：R语言。过去几年，使用Python进行统计分析迅速增长，现在Python已经拥有成熟的统计库集合。借助这些库，Python可以在统计学的许多领域（尽管不是全部）匹配特定领域语言的性能和功能，同时还提供Python编程语言及其环境的独特优势。第12章讨论的Pandas库就是一个例子，传统统计软件影响了Python社区，特别是将数据框数据结构引入Python环境。NumPy和SciPy库为许多基本统计概念提供了计算工具，而更高级的统计建模和机器学习则由statsmodels和scikit-learn库涵盖，我们将在后续章节中看到更多相关内容。

本章重点介绍使用Python进行基本统计应用，特别是SciPy中的stats模块。它讨论了计算描述性统计量、随机数、随机变量、分布和假设检验。统计建模和机器学习应用将在接下来的章节中介绍。一些基本的统计函数也可以通过NumPy库获得，例如其用于计算描述性统计量的函数和方法，以及其用于生成随机数的模块。SciPy的stats模块构建在NumPy之上，例如，它提供了具有更专门化分布的随机数生成器。

## 导入模块

本章主要使用SciPy中的stats模块。按照从SciPy中选择性导入模块的惯例，让我们假设该模块和optimize模块以如下方式导入。

```
In [1]: from scipy import stats
   ...: from scipy import optimize
```

像往常一样，我们还需要NumPy和Matplotlib库。

```
In [2]: import numpy as np
In [3]: import matplotlib.pyplot as plt
```

对于统计图形和样式，我们使用Seaborn库。

```
In [4]: import seaborn as sns
In [5]: sns.set(style="whitegrid")
```

## 统计学与概率论回顾

让我们从统计学的简要回顾开始，介绍一些关键概念以及我们在本章和后续章节中使用的符号。统计学涉及收集和分析数据以获得见解、得出结论并支持决策。当我们对某个现象的信息不完整时，统计方法是必要的。通常，我们信息不完整是因为无法从*总体*的所有成员收集数据，或者我们的观察存在*不确定性*（例如，由于测量噪声）。当我们无法调查整个总体时，可以改为研究随机选择的*样本*。我们可以使用统计方法并计算描述性统计量（如均值和方差等参数），以系统地、在可控的错误风险下推断整个总体（也称为*样本空间*）的属性。

统计学方法建立在概率论提供的基础之上，通过概率论，我们可以使用概率随机变量来建模不确定性和不完整信息。例如，通过*随机*选择总体的样本，我们可以获得具有代表性的样本，其属性可用于推断整个总体的属性。在概率论中，观察的每个可能结果都被赋予一个概率，所有可能结果的概率构成了概率分布。给定概率分布，我们可以计算总体的属性，如均值和方差。然而，对于随机选择的样本，我们只知道*期望或平均*结果。

在统计分析中，区分总体统计量和样本统计量非常重要。这里，我们用希腊字母表示总体参数，用相应的总体符号加上下标*x*（或用于表示样本的符号）表示样本参数。例如，总体的均值和方差用$\mu$和$\sigma^2$表示，样本$x$的均值和方差用$\mu_x$和$\sigma_x^2$表示。此外，我们用大写字母表示代表总体的变量（随机变量），例如$X$，用小写字母表示一组样本元素，例如$x$。符号上方的横线表示平均值或均值，$\mu = \bar{X} = \frac{1}{N} \sum_{i=1}^{N} x_i$ 和 $\mu_x = \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$，其中$N$是总体$X$中的元素数量，$n$是样本$x$中的元素数量。这两个表达式之间的唯一区别是求和中的元素数量（$N \ge n$）。方差的情况稍微复杂一些：总体方差是与均值距离的平方的平均值，$\sigma^2 = \frac{1}{N} \sum_{i=1}^{N} (x_i - \mu)^2$，相应的样本方差是$\sigma_x^2 = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \mu_x)^2$。在后一个表达式中，我们用样本均值$\mu_x$代替了总体均值$\mu$，并且用$n - 1$而不是$n$来除总和。这是因为在计算均值$\mu_x$时，样本集中已经消除了一个自由度，因此在计算样本方差时，只剩下$n - 1$个自由度。因此，计算总体方差和样本方差的方法略有不同。这反映在我们可以用来在Python中计算这些统计量的函数中。

第2章演示了我们可以使用NumPy函数或相应的`ndarray`方法来计算数据的描述性统计量。例如，要计算数据集的均值和中位数，我们可以使用NumPy函数`mean`和`median`。

```
In [6]: x = np.array([3.5, 1.1, 3.2, 2.8, 6.7, 4.4, 0.9, 2.2])
In [7]: np.mean(x)
Out[7]: 3.1
In [8]: np.median(x)
Out[8]: 3.0
```

类似地，我们可以使用 `min` 和 `max` 函数或 `ndarray` 方法来计算数组中的最小值和最大值。

```
In [9]: x.min(), x.max()
Out[9]: (0.90, 6.70)
```

要计算数据集的方差和标准差，我们使用 `var` 和 `std` 方法。默认情况下，使用总体方差和标准差公式（即假设数据集是整个总体）。

```
In [10]: x.var()
Out[10]: 3.07
In [11]: x.std()
Out[11]: 1.7521415467935233
```

然而，我们可以使用 `ddof` 参数（自由度增量）来改变此行为。方差表达式中的分母是数组元素数量减去 `ddof`，因此要从样本中计算方差和标准差的无偏估计，我们需要设置 `ddof=1`。

```
In [12]: x.var(ddof=1)
Out[12]: 3.5085714285714293
In [13]: x.std(ddof=1)
Out[13]: 1.8731181032095732
```

接下来的章节将探讨如何使用 NumPy 和 SciPy 的 `stats` 模块来生成随机数、表示随机变量和分布，以及进行假设检验。

## 随机数

Python 标准库包含 `random` 模块，该模块提供了生成具有几种基本分布的单个随机数的函数。NumPy 模块中的 `random` 模块提供类似的功能，但也提供了生成包含随机数的 NumPy 数组的函数，并且支持更全面的概率分布选择。包含随机数的数组通常对计算目的非常实用，因此这里我们重点关注 NumPy 中的 `random` 模块，以及稍后在 `scipy.stats` 中的更高级函数和类，它们建立在 NumPy 之上并对其进行扩展。

在本书前面，我们使用了 `np.random.rand`，它在半开区间 [0, 1)（即 0.0 是可能的结果，但 1.0 不是）内生成均匀分布的浮点数。除了此函数外，`np.random` 模块还包含大量其他生成随机数的函数，这些函数覆盖不同的区间、具有不同的分布，并接受不同类型的值（例如，浮点数和整数）。例如，`randn` 函数生成根据*标准正态分布*（均值为 0、标准差为 1 的正态分布）分布的随机数，而 `randint` 函数生成在给定下限（包含）和上限（排除）值之间均匀分布的整数¹。当不带参数调用 `rand` 和 `randn` 函数时，它们会生成单个随机数。

> ¹ 你可以使用 `np.random.seed` 函数将随机数生成器初始化为一个能产生可重现结果的状态。这里使用了 `np.random.seed(123456789)`。

## 第 13 章 ■ 统计学

```
In [14]: np.random.rand()
Out[14]: 0.532833024789759
In [15]: np.random.randn()
Out[15]: 0.8768342101492541
```

然而，将数组的形状作为参数传递给这些函数会生成随机数数组。例如，这里我们通过传递单个参数 5 使用 `rand` 生成一个长度为 5 的向量，并通过传递 2 和 4 作为参数使用 `randn` 生成一个 2 × 4 的数组（通过传递每个维度的长度作为参数来生成更高维度的数组）。

```
In [16]: np.random.rand(5)
Out[16]: array([ 0.71356403,  0.25699895,  0.75269361,  0.88387918,  0.15489908])
In [17]: np.random.randn(2, 4)
Out[17]: array([[ 3.13325952,  1.15727052,  1.37591514,  0.94302846],
       [ 0.8478706 ,  0.52969142, -0.56940469,  0.83180456]])
```

要使用 `randint`（另见 `random_integers`）生成随机整数，我们需要提供随机数的上限（在这种情况下，下限隐式为零）或同时提供下限和上限。生成的数组大小使用 `size` 关键字参数指定，它可以是一个整数或一个指定多维数组形状的元组。

```
In [18]: np.random.randint(10, size=10)
Out[18]: array([0, 3, 8, 3, 9, 0, 6, 9, 2, 7])
In [19]: np.random.randint(low=10, high=20, size=(2, 10))
Out[19]: array([[12, 18, 18, 17, 14, 12, 14, 10, 16, 19],
       [15, 13, 15, 18, 11, 17, 17, 10, 13, 17]])
```

`randint` 函数在半开区间 [low, high) 内生成随机整数。为了证明 `rand`、`randn` 和 `randint` 产生的随机数分布不同，我们可以绘制每个函数生成的，比如说，10,000 个随机数的直方图。结果如图 13-1 所示。我们注意到 `rand` 和 `randint` 的分布看起来是均匀的，但具有不同的范围和类型。相比之下，`randn` 产生的数字分布类似于以零为中心的高斯曲线，正如预期的那样。

```
In [20]: fig, axes = plt.subplots(1, 3, figsize=(12, 3))
   ...: axes[0].hist(np.random.rand(10000))
   ...: axes[0].set_title("rand")
   ...: axes[1].hist(np.random.randn(10000))
   ...: axes[1].set_title("randn")
   ...: axes[2].hist(np.random.randint(low=1, high=10, size=10000),
   ...:             bins=9, align='left')
   ...: axes[2].set_title("randint(low=1, high=10)")
```

![](img/c21a613daf57e966c53c70908dccca0c_329_0.png)

在统计分析中，生成唯一的整数列表通常是必要的。这对应于从集合（总体）中进行抽样（随机选择）项目，且不放回（这样我们就不会得到相同的项目两次）。我们可以使用 NumPy 随机模块中的 choice 函数来生成这种类型的随机数。作为第一个参数，我们可以提供一个包含总体值的列表（或数组），或者一个对应于总体中元素数量的整数。作为第二个参数，我们给出要抽样的值的数量。replace 关键字参数可以使用布尔值 True 或 False 来指定值是放回抽样还是不放回抽样。例如，要从 0（包含）到 10（排除）之间的整数集合中抽取五个唯一（不放回）的项目，我们可以使用以下方法。

```
In [21]: np.random.choice(10, 5, replace=False)
Out[21]: array([9, 0, 5, 8, 1])
```

在使用随机数生成时，为随机数生成器设置种子可能很有用。种子是一个数字，它将随机数生成器初始化为特定状态。一旦用特定数字设置种子，它总是生成相同的随机数序列。这在测试和重现先前结果时很有用，偶尔在需要重新设置随机数生成器种子的应用程序中也很有用（例如，在分叉进程之后）。要在 NumPy 中为随机数生成器设置种子，我们可以使用 seed 函数，该函数接受一个整数作为参数。

```
In [22]: np.random.seed(123456789)
In [23]: np.random.rand()
Out[23]: 0.532833024789759
```

请注意，在用特定数字（此处为 123456789）为随机数生成器设置种子后，后续对随机数生成器的调用总是产生相同的结果。

```
In [24]: np.random.seed(123456789); np.random.rand()
Out[24]: 0.532833024789759
```

随机数生成器的种子是 np.random 模块的全局状态。可以通过使用 RandomState 类实现对随机数生成器状态的更精细控制，该类可选择性地接受一个种子整数作为其初始化器的参数。RandomState 对象跟踪随机数生成器的状态。它允许在同一程序中维护多个独立的随机数生成器（这在例如使用线程化应用程序时可能很有用）。一旦创建了 RandomState 对象，我们就可以使用该对象的方法来生成随机数。RandomState 类具有与 np.random 模块中可用函数相对应的方法。例如，我们可以使用 RandomState 类的 randn 方法来生成标准正态分布的随机数。

## 第13章 ■ 统计学

```python
In [25]: prng = np.random.RandomState(123456789)
In [26]: prng.randn(2, 4)
Out[26]: array([[ 2.212902,   2.1283978,  1.8417114,  0.08238248],
       [ 0.85896368, -0.82601643,  1.15727052,  1.37591514]])
```

类似地，还有 `rand`、`randint`、`rand_integers` 和 `choice` 等方法，它们也对应于 `np.random` 模块中同名的函数。使用 `RandomState` 实例而不是直接使用 `np.random` 模块中的函数被认为是良好的编程实践，因为它避免了依赖全局状态变量，并提高了代码的隔离性。在开发使用随机数的库函数时，这是一个重要的考虑因素，但在较小的应用程序和计算中则不那么关键。

除了我们目前讨论过的基本随机数分布（离散和连续均匀分布 `randint` 和 `rand`，以及标准正态分布 `randn`）之外，还有许多统计中出现的概率分布的函数和 `RandomState` 方法。这些包括连续 $\chi^2$ 分布 (`chisquare`)、Student's $t$ 分布 (`standard_t`) 和 $F$ 分布 (`f`)。

```python
In [27]: prng.chisquare(1, size=(2, 2))
Out[27]: array([[ 0.78631596,  0.19891367],
       [ 0.11741336,  2.8713997 ]])
In [28]: prng.standard_t(1, size=(2, 3))
Out[28]: array([[ 0.39697518, -0.19469463,  1.15544019],
       [-0.65730814, -0.55125015,  0.13578694]])
In [29]: prng.f(5, 2, size=(2, 4))
Out[29]: array([[ 0.45471421, 17.64891848,  1.48620557,  2.55433261],
       [ 1.21823269,  3.47619315,  0.50835525,  0.70599655]])
```

它还包括离散二项分布 (`binomial`) 和泊松分布 (`poisson`)。

```python
In [30]: prng.binomial(10, 0.5, size=10)
Out[30]: array([4, 5, 6, 7, 3, 5, 7, 5, 4, 5])
In [31]: prng.poisson(5, size=10)
Out[31]: array([3, 5, 5, 5, 0, 6, 5, 4, 6, 3])
```

有关可用分布函数的完整列表，请参阅 `np.random` 模块的文档字符串 (`help(np.random)`) 和 `RandomState` 类。虽然可以使用 `np.random` 中的函数和 `RandomState` 中的方法从许多不同的统计分布函数中抽取随机数，但在处理分布时，`scipy.stats` 模块中有一个更高级的接口，它将随机数抽样与许多其他方便的概率分布函数结合在一起。下一节将更详细地探讨这一点。

## 随机变量与分布

在概率论中，随机过程的可能结果集合称为*样本空间*。样本空间中的每个元素（即实验或观察的一个结果）都可以被赋予一个概率，所有可能结果的概率定义了概率分布。*随机变量*是从样本空间到实数或整数的映射。例如，抛硬币的可能结果是正面和反面，因此样本空间是 {正面, 反面}，一个可能的随机变量将正面的值设为0，反面的值设为1。为给定随机过程的可能结果定义随机变量的方式有很多种。随机变量是与问题无关的随机过程表示。使用随机变量更容易处理，因为它们由数字描述，而不是来自特定问题样本空间的结果。统计问题解决中的一个常见步骤是将结果映射到数值，并找出这些值的概率分布。

因此，随机变量的特征是其可能的值和概率分布，概率分布为每个可能的值分配一个概率。随机变量的每次观察都会产生一个随机数，概率分布描述了观察到的值。分布主要有两种类型：离散分布和连续分布，它们分别是整数值和实数值。在处理统计学时，处理随机变量至关重要，在实践中，这通常意味着处理概率分布。SciPy stats 模块提供了表示具有许多概率分布的随机变量的类。离散和连续随机变量有两个基类：`rv_discrete` 和 `rv_continuous`。这些类不直接使用，而是作为具有特定分布的随机变量的基类，并为 SciPy stats 中的所有随机变量类定义了一个通用接口。表13-1总结了离散和连续随机变量的一些选定方法。

### 表13-1. SciPy stats 模块中离散和连续随机变量的选定方法

| 方法 | 描述 |
| :--- | :--- |
| pdf/pmf | 概率分布函数（连续）或概率质量函数（离散） |
| cdf | 累积分布函数 |
| sf | 生存函数 (1 – cdf) |
| ppf | 百分点函数（cdf 的逆函数） |
| moment | n阶非中心矩 |
| stats | 分布的统计量（通常是均值和方差，有时是额外的统计量） |
| fit | 使用数值最大似然优化将分布拟合到数据（用于连续分布） |
| expect | 关于分布的函数的期望值 |
| interval | 包含给定百分比分布的区间的端点（置信区间） |
| rvs | 随机变量样本。参数是结果样本数组的大小 |
| mean, median, std, var | 描述性统计：分布的均值、中位数、标准差和方差 |

SciPy stats 模块中有许多离散和连续随机变量的类。在撰写本文时，有13个离散分布和98个连续分布的类，包括最常见的分布（以及许多不太常见的分布）。有关完整参考，请参阅 stats 模块的文档字符串：`help(stats)`。以下探讨一些更常见的分布，但所有其他分布的使用遵循相同的模式。

SciPy stats 模块中的随机变量类有多种用途。它们既是分布的表示，可用于计算描述性统计和绘图，也可以使用 `rvs`（随机变量样本）方法生成遵循给定分布的随机数。后一种用例类似于本章前面使用 `np.random` 模块的方式。

为了演示如何在 SciPy `stats` 中使用随机变量类，考虑以下示例，我们创建一个均值为1.0、标准差为0.5的正态分布随机变量。

```python
In [32]: X = stats.norm(1, 0.5)
```

现在 X 是一个表示随机变量的对象，我们可以使用例如 `mean`、`median`、`std` 和 `var` 方法来计算该随机变量的描述性统计量。

```python
In [33]: X.mean()
Out[33]: 1.0
In [34]: X.median()
Out[34]: 1.0
In [35]: X.std()
Out[35]: 0.5
In [36]: X.var()
Out[36]: 0.25
```

任意阶的非中心矩可以使用 `moment` 方法计算。

```python
In [37]: [X.moment(n) for n in range(5)]
Out[37]: [1.0, 1.0, 1.25, 1.75, 2.6875]
```

我们可以使用 `stats` 方法获得依赖于分布的统计量列表（这里，对于正态分布随机变量，我们得到均值和方差）。

```python
In [38]: X.stats()
Out[38]: (1.0, 0.25)
```

我们可以使用 `pdf`、`cdf` 和 `sf` 等方法来评估概率分布函数、累积分布函数和生存函数。这些方法都接受一个值或一个值数组来评估函数。

```python
In [39]: X.pdf([0, 1, 2])
Out[39]: array([ 0.10798193,  0.79788456,  0.10798193])
In [40]: X.cdf([0, 1, 2])
Out[40]: array([ 0.02275013,  0.5,        0.97724987])
```

`interval` 方法可以计算 x 的下限和上限值，使得给定百分比的概率分布落在区间 (lower, upper) 内。此方法有助于计算置信区间和选择用于绘图的 x 值范围。

```python
In [41]: X.interval(0.95)
Out[41]: (0.020018007729972975, 1.979981992270027)
In [42]: X.interval(0.99)
Out[42]: (-0.28791465177445019, 2.2879146517744502)
```

为了建立对概率分布性质的直观理解，将其与相应的累积概率函数和百分点函数一起绘制图表是很有用的。为了更容易地对多个分布重复此操作，我们首先创建一个 `plot_rv_distribution` 函数，该函数绘制 SciPy `stats` 随机变量对象的 `pdf` 或 `pmf`、`cdf` 和 `sf`、以及 `ppf` 方法在某个区间上的结果。包含99.9%的概率分布函数。我们还使用`fill_between`绘图方法高亮显示了包含95%概率分布的区域。

```python
def plot_rv_distribution(X, axes=None):
    """Plot the PDF or PMF, CDF, SF and PPF of a given random variable"""
    if axes is None:
        fig, axes = plt.subplots(1, 3, figsize=(12, 3))

    x_min_999, x_max_999 = X.interval(0.999)
    x999 = np.linspace(x_min_999, x_max_999, 1000)
    x_min_95, x_max_95 = X.interval(0.95)
    x95 = np.linspace(x_min_95, x_max_95, 1000)

    if hasattr(X.dist, "pdf"):
        axes[0].plot(x999, X.pdf(x999), label="PDF")
        axes[0].fill_between(x95, X.pdf(x95), alpha=0.25)
    else:
        # discrete random variables do not have a pdf method,
        # instead use pmf:
        x999_int = np.unique(x999.astype(int))
        axes[0].bar(x999_int, X.pmf(x999_int), label="PMF")
    axes[1].plot(x999, X.cdf(x999), label="CDF")
    axes[1].plot(x999, X.sf(x999), label="SF")
    axes[2].plot(x999, X.ppf(x999), label="PPF")

    for ax in axes:
        ax.legend()
```

接下来，我们使用此函数绘制几个分布示例：正态分布、*F*分布和离散泊松分布。结果如图13-2所示。

```python
fig, axes = plt.subplots(3, 3, figsize=(12, 9))
X = stats.norm()
plot_rv_distribution(X, axes=axes[0, :])
axes[0, 0].set_ylabel("Normal dist.")
X = stats.f(2, 50)
plot_rv_distribution(X, axes=axes[1, :])
axes[1, 0].set_ylabel("F dist.")
X = stats.poisson(5)
plot_rv_distribution(X, axes=axes[2, :])
axes[2, 0].set_ylabel("Poisson dist.")
```

## 第13章 ■ 统计学

![](img/c21a613daf57e966c53c70908dccca0c_334_0.png)

到目前为止的示例都实例化了一个随机变量类，并通过方法调用计算了统计量和其他属性。使用SciPy `stats`模块中随机变量类的另一种方式是使用类方法，例如`stats.norm.mean`，并将分布参数作为参数传递（通常是`loc`和`scale`，如本例中用于正态分布值）。

```python
stats.norm.stats(loc=2, scale=0.5)
```

这与创建实例然后调用相应方法得到的结果相同。

```python
stats.norm(loc=1, scale=0.5).stats()
```

`rv_discrete`和`rv_continuous`类中的大多数方法都可以以这种方式用作类方法。到目前为止，我们只研究了随机变量分布函数的属性。请注意，尽管分布函数描述了随机变量，但分布本身完全是确定性的。要绘制按照给定概率分布分布的随机数，我们可以使用`rvs`（随机变量样本）方法。它接受所需数组的形状作为参数（可以是向量的整数，或高维数组的维度长度元组）。这里，我们使用`rvs(10)`生成一个包含十个值的一维数组。

```python
X = stats.norm(1, 0.5)
X.rvs(10)
```

为了查看生成的随机数确实按照相应的概率分布函数分布，我们可以绘制随机变量许多样本的直方图，并将其与概率分布函数进行比较。同样，为了轻松地对多个随机变量的样本进行此操作，我们创建了一个`plot_dist_samples`函数。此函数使用`interval`方法为随机变量对象获取合适的绘图范围。

```python
def plot_dist_samples(X, X_samples, title=None, ax=None):
    """Plot the PDF and histogram of samples of a continuous
    random variable"""
    if ax is None:
        fig, ax = plt.subplots(1, 1, figsize=(8, 4))

    x_lim = X.interval(.99)
    x = np.linspace(*x_lim, num=100)

    ax.plot(x, X.pdf(x), label="PDF", lw=3)
    ax.hist(X_samples, label="samples", density=1, bins=75)
    ax.set_xlim(*x_lim)
    ax.legend()

    if title:
        ax.set_title(title)
    return ax
```

请注意，在此函数中，我们使用了元组解包语法`*x_lim`，它将元组`x_lim`中的元素分配给函数的不同参数。在这种情况下，它等同于`np.linspace(x_lim[0], x_lim[1], num=100)`。

接下来，我们使用此函数可视化三个具有不同分布的随机变量的2000个样本：这里，我们使用学生t分布、χ²分布和指数分布，结果如图13-3所示。由于2000是一个相当大的样本量，样本的直方图与概率分布函数吻合得很好。可以预期，随着样本数量进一步增加，吻合度会更好。

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 3))
N = 2000
### Student's t distribution
X = stats.t(7.0)
plot_dist_samples(X, X.rvs(N), "Student's t dist.", ax=axes[0])
### The chisquared distribution
X = stats.chi2(5.0)
plot_dist_samples(X, X.rvs(N), r"$\chi^2$ dist.", ax=axes[1])
### The exponential distribution
X = stats.expon(0.5)
plot_dist_samples(X, X.rvs(N), "exponential dist.", ax=axes[2])
```

![](img/c21a613daf57e966c53c70908dccca0c_336_0.png)

**图13-3.** *概率分布函数（PDF）以及来自学生t分布（左）、χ²分布（中）和指数分布（右）的2000个随机样本的直方图*

从已知分布函数中抽取随机样本的反面是，将具有未知参数的给定概率分布拟合到一组数据点。在这种拟合中，我们通常希望优化未知参数，以最大化观察到给定数据的可能性。这称为最大似然拟合。SciPy stats模块中的许多随机变量类实现了`fit`方法，用于对给定数据执行此类拟合。作为第一个示例，考虑从自由度为五（df=5）的χ²分布中抽取500个随机样本，然后使用`fit`方法将随机变量重新拟合到χ²分布。

```python
X = stats.chi2(df=5)
X_samples = X.rvs(500)
df, loc, scale = stats.chi2.fit(X_samples)
df, loc, scale
Y = stats.chi2(df=df, loc=loc, scale=scale)
```

`fit`方法返回给定数据的分布的最大似然参数。我们可以将这些参数传递给`stats.chi2`的初始化器，以创建一个新的随机变量实例`Y`。`Y`的概率分布应该类似于原始随机变量`X`的概率分布。为了验证这一点，我们可以绘制两个随机变量的概率分布函数。结果图如图13-4所示。

```python
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
x_lim = X.interval(.99)
x = np.linspace(*x_lim, num=100)

axes[0].plot(x, X.pdf(x), label="original")
axes[0].plot(x, Y.pdf(x), label="recreated")
axes[0].legend()

axes[1].plot(x, X.pdf(x) - Y.pdf(x), label="error")
axes[1].legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_337_0.png)

本节探讨了如何使用SciPy stats模型中的随机变量对象来描述具有各种分布的随机变量，以及如何使用它们来计算给定分布的属性、生成随机变量样本和执行最大似然拟合。下一节将解释如何使用这些随机变量对象进行假设检验。

## 假设检验

假设检验是科学方法的基石，它要求客观地调查主张，并根据事实观察来拒绝或接受主张。统计假设检验具有更具体的含义。它是一种系统的方法论，用于评估基于数据的主张或假设是否合理。因此，它是统计学的一个重要应用。在此方法论中，我们使用原假设（$H_0$）来表述假设，它代表当前公认的知识状态，以及备择假设（$H_A$），它代表挑战当前知识状态的新主张。原假设和备择假设必须是互斥且互补的，以便其中一个且仅有一个假设为真。

一旦定义了$H_0$和$H_A$，就必须收集支持检验的数据，例如通过测量、观察或调查。下一步是找到一个可以从数据计算的检验统计量，并且其概率分布函数可以在原假设下找到。我们可以通过计算使用原假设所暗示的分布函数获得检验统计量的观测值（或更极端值）的概率（*p值*）来评估数据。如果*p值*小于预定的阈值，称为显著性水平，记为$\alpha$（通常为5%或1%），我们可以得出结论：观测数据不太可能由与原假设相对应的分布来描述。在这种情况下，我们可以因此拒绝原假设，而接受备择假设。进行假设检验的步骤总结在以下列表中。

1.  制定原假设和备择假设。
2.  选择一个检验统计量，使其在原假设下的抽样分布是已知的（精确或近似）。
3.  收集数据。
4.  从数据计算检验统计量，并在原假设下计算其*p值*。
5.  如果*p值*小于预定的显著性水平$\alpha$，我们拒绝原假设。如果*p值*更大，我们未能拒绝原假设。

## 第13章 ■ 统计学

统计假设检验是一种概率方法，这意味着我们无法确定是否拒绝或不拒绝原假设。可能存在两种类型的错误：我们可能在不应拒绝原假设时错误地拒绝了它，也可能在应拒绝原假设时未能拒绝。它们分别被称为第一类错误和第二类错误。通过选择所需的显著性水平，我们可以平衡这两种错误之间的权衡。

在前面章节概述的方法中，最具挑战性的一步是了解检验统计量的抽样分布。幸运的是，许多假设检验属于几个标准类别，其概率分布是已知的。表13-2总结并概述了常见的假设检验案例及其检验统计量的相应分布。关于每种检验为何适用于所述情况的动机以及检验有效性的完整条件集，请参阅统计学教科书，如Wasserman (2004) 或 Rice (1995)。SciPy stats模块中每个列出函数的文档字符串也包含有关每个检验的更多信息。

表13-2. 常见假设检验案例及其相应分布和SciPy函数总结

| 原假设 | 分布 | 用于检验的SciPy函数 |
| :--- | :--- | :--- |
| 检验总体均值是否为给定值。 | 正态分布 (stats.norm)，或学生t分布 (stats.t) | stats.ttest_1samp |
| 检验两个随机变量的均值是否相等（独立或配对样本）。 | 学生t分布 (stats.t) | stats.ttest_ind, stats.ttest_rel |
| 检验连续分布对数据的拟合优度。 | 柯尔莫哥洛夫-斯米尔诺夫分布 | stats.kstest |
| 检验分类数据是否以给定频率出现（正态分布变量的平方和）。 | χ²分布 (stats.chi2) | stats.chisquare |
| 检验列联表中分类变量的独立性。 | χ²分布 (stats.chi2) | stats.chi2_contingency |
| 检验两个或多个变量样本的方差是否相等。 | F分布 (stats.f) | stats.barlett, stats.levene |
| 检验两个变量之间是否不相关。 | Beta分布 (stats.beta, stats.mstats.betai) | stats.pearsonr, stats.spearmanr |
| 检验两个或多个变量是否具有相同的总体均值（方差分析——ANOVA）。 | F分布 | stats.f_oneway, stats.kruskal |

以下内容还将探讨如何使用SciPy stats模块中的相应函数来执行前面程序中的步骤4和步骤5：计算检验统计量和相应的p值。

例如，一个常见的原假设是声称总体的均值μ是某个特定值μ₀。然后我们可以对总体进行抽样，并使用样本均值x̄来形成检验统计量z = (x̄ - μ₀) / (σ / √n)，其中n是样本量。如果总体很大且方差σ已知，那么可以合理地假设检验统计量服从正态分布。如果方差未知，我们可以用样本方差σ²ₓ代替σ²。然后检验统计量服从学生t分布，该分布在样本量很大时趋近于正态分布。无论使用哪种分布，我们都可以使用给定的分布计算检验统计量的*p*值。

作为如何使用SciPy `stats`模块提供的函数进行此类假设检验的一个示例，考虑一个原假设，声称随机变量$X$的均值为$\mu_0 = 1$。给定$X$的样本，我们希望检验样本数据是否与原假设兼容。这里，我们通过从一个与原假设声称的分布略有不同的分布（使用$\mu = 0.8$）中抽取100个随机样本来模拟样本。

```
In [57]: mu0, mu, sigma = 1.0, 0.8, 0.5
In [58]: X = stats.norm(mu, sigma)
In [59]: n = 100
In [60]: X_samples = X.rvs(n)
```

给定样本数据`X_samples`，接下来，我们需要计算一个检验统计量。如果总体标准差$\sigma$已知，如本例所示，我们可以使用$z = \frac{\bar{x} - \mu_0}{\sigma / \sqrt{n}}$，它服从正态分布。

```
In [61]: z = (X_samples.mean() - mu0)/(sigma/np.sqrt(n))
In [62]: z
Out[62]: -2.8338979550098298
```

如果总体方差未知，我们可以使用样本标准差代替：$t = \frac{\bar{x} - \mu}{\sigma_x / \sqrt{n}}$。然而，在这种情况下，检验统计量$t$服从学生$t$分布而不是正态分布。要计算这种情况下的$t$，我们可以使用NumPy方法`std`并设置`ddof=1`参数来计算样本标准差。

```
In [63]: t = (X_samples.mean() - mu0)/(X_samples.std(ddof=1)/np.sqrt(n))
In [64]: t
Out[64]: -2.9680338545657845
```

在任何一种情况下，我们都会得到一个检验统计量，可以与相应的分布进行比较以获得*p*值。例如，对于正态分布，我们可以使用`stats.norm`实例来表示正态分布的随机变量，并使用其`ppf`方法，我们可以查找对应于某个显著性水平的统计量值。对于显著性水平为5%（每侧2.5%）的双侧假设检验，统计量阈值如下。

```
In [65]: stats.norm().ppf(0.025)
Out[65]: -1.9599639845400545
```

由于观察到的统计量约为$-2.83$，小于显著性水平为5%的双侧检验的阈值$-1.96$，在这种情况下我们有充分的理由拒绝原假设。我们可以使用`cdf`方法（对于双侧检验乘以二）显式计算观察到的检验统计量的*p*值。得到的*p*值相对较小，这支持拒绝原假设。

```
In [66]: 2 * stats.norm().cdf(-abs(z))
Out[66]: 0.0045984013290753566
```

如果我们想使用$t$分布，我们可以使用`stats.t`类代替`stats.norm`。计算样本均值$\bar{x}$后，样本数据中只剩下$n - 1$个自由度（df）。自由度的数量是$t$分布的一个重要参数，我们在创建随机变量实例时需要指定它。

```
In [67]: 2 * stats.t(df=(n-1)).cdf(-abs(t))
Out[67]: 0.0037586479674227209
```

同样，p值非常小，表明我们应该拒绝原假设。除了显式执行这些步骤（计算检验统计量，然后计算p值）之外，SciPy的stats模块中还有内置函数可用于执行许多常见检验，如表13-2所总结。对于此处使用的检验，我们可以直接使用stats.ttest_1samp函数计算检验统计量和p值。

```
In [68]: t, p = stats.ttest_1samp(X_samples, mu)
In [69]: t
Out[69]: -2.9680338545657841
In [70]: p
Out[70]: 0.0037586479674227209
```

我们再次看到p值非常小（与前面文本中的值相同），并且我们应该拒绝原假设。绘制与原假设和样本数据对应的分布也具有说明性（见图13-5）。

```
In [71]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: sns.histplot(X_samples, kde=True, stat='density', ax=ax)
    ...: x = np.linspace(*X.interval(0.999), num=100)
    ...: ax.plot(x, stats.norm(loc=mu, scale=sigma).pdf(x))
```

![](img/c21a613daf57e966c53c70908dccca0c_340_0.png)

作为另一个示例，考虑一个双变量问题，其中原假设指出两个随机变量的总体均值相等（例如，对应于接受和未接受治疗的独立受试者）。我们可以通过创建两个具有正态分布的随机变量来模拟此类检验，其总体均值随机选择。这里，我们为每个随机变量选择50个样本。

```
In [72]: n, sigma = 50, 1.0
In [73]: mu1, mu2 = np.random.rand(2)
In [74]: X1 = stats.norm(mu1, sigma)
In [75]: X1_sample = X1.rvs(n)
In [76]: X2 = stats.norm(mu2, sigma)
In [77]: X2_sample = X2.rvs(n)
```

我们希望评估观测样本是否提供了足够的证据来证明两个总体均值不相等（即拒绝原假设）。针对这种情况，我们可以使用两独立样本t检验，该检验在SciPy的`stats.ttest_ind`函数中实现，它返回检验统计量和相应的p值。

```python
In [78]: t, p = stats.ttest_ind(X1_sample, X2_sample)
In [79]: t
Out[79]: -1.4283175246005888
In [80]: p
Out[80]: 0.15637981059673237
```

此处，p值约为0.156，这个值不够小，不足以支持拒绝两个均值不同的原假设。然而，在这个例子中，两个总体均值实际上是不同的。

```python
In [81]: mu1, mu2
Out[81]: (0.24764580637159606, 0.42145435527527897)
```

但是，从这些分布中抽取的样本在统计上未能证明这些均值存在差异（犯了第二类错误）。为了提高统计检验的功效，我们需要增加每个随机变量的样本数量。

SciPy的`stats`模块包含了常见类型假设检验的函数（参见表13-2的总结），其用法与本节示例中展示的非常相似。然而，某些检验需要额外的分布参数作为参数。详情请参阅每个检验函数的文档字符串。

## 非参数方法

到目前为止，我们描述的随机变量，其分布完全由少数几个参数决定，例如正态分布的均值和方差。给定采样数据，我们可以使用最大似然优化来拟合分布函数，优化针对分布参数进行。这类分布函数称为*参数化*的，而基于此类分布函数的统计方法（例如假设检验）则称为*参数化方法*。使用这些方法时，我们强烈假设给定的分布能够描述采样数据。另一种构建未知分布函数表示的方法是*核密度估计*，它可以看作是采样数据直方图的平滑版本（例如，参见图13-6）。在这种方法中，概率分布通过以每个数据点为中心的核函数之和来估计：

$$\hat{f}(x) = \frac{1}{n \cdot \text{bw}} \sum_{i=0}^{n} K\left(\frac{x - x_i}{\text{bw}}\right)$$

其中，bw是一个称为带宽的自由参数，$K$是核函数（归一化后积分为1）。带宽是一个重要参数，它定义了求和中每一项影响的尺度。过宽的带宽会导致概率分布的估计缺乏特征，而过小的带宽则会产生噪声大、结构过于复杂的估计（参见图13-6的中间面板）。核函数的选择也可以不同。高斯核因其平滑的形状和局部支撑特性而成为流行选择，并且计算相对容易。

在SciPy中，使用高斯核的KDE方法在`stats.gaussian_kde`函数中实现，该函数返回一个可调用对象，其行为类似于概率分布函数并可作为概率分布函数使用。例如，考虑一组从具有未知分布的随机变量$X$（此处使用自由度为5的$\chi^2$分布模拟）中抽取的样本`X_samples`。

```python
In [82]: X = stats.chi2(df=5)
In [83]: X_samples = X.rvs(100)
```

要计算给定数据的核密度估计，请将样本点数组作为参数调用`stats.gaussian_kde`函数。

```python
In [84]: kde = stats.gaussian_kde(X_samples)
```

默认情况下，使用一种计算合适带宽的标准方法，通常能得到可接受的结果。但是，我们也可以指定一个计算带宽的函数，或者使用`bw_method`参数直接设置带宽。例如，要选择较小的带宽，我们可以使用以下方式。

```python
In [85]: kde_low_bw = stats.gaussian_kde(X_samples, bw_method=0.25)
```

`gaussian_kde`函数返回分布函数的估计，我们可以将其用于绘图或其他应用。这里，我们绘制数据的直方图和两个核密度估计（默认带宽和显式设置的带宽）。作为参考，我们还绘制了样本的真实概率分布函数。结果如图13-6所示。

```python
In [86]: x = np.linspace(0, 20, 100)
In [87]: fig, axes = plt.subplots(1, 3, figsize=(12, 3))
    ...: axes[0].hist(X_samples, density=True, alpha=0.5, bins=25)
    ...: axes[1].plot(x, kde(x), label="KDE")
    ...: axes[1].plot(x, kde_low_bw(x), label="KDE (low bw)")
    ...: axes[1].plot(x, X.pdf(x), label="True PDF")
    ...: axes[1].legend()
    ...: sns.distplot(X_samples, bins=25, ax=axes[2])
```

seaborn统计图形库提供了一个便捷的函数`histplot`，用于绘制一组数据的直方图和核密度估计。该函数生成的图形如图13-6的右侧面板所示。

有了核密度估计，我们还可以使用`resample`方法生成新的随机数，该方法以数据点的数量作为参数。

```python
In [88]: kde.resample(10)
Out[88]: array([[1.75376869,  0.5812183,  8.19080268,  1.38539326,  7.56980335,
                1.16144715,  3.07747215,  5.69498716,  1.25685068,  9.55169736]])
```

核密度估计对象不直接包含计算累积分布函数及其逆函数（百分位点函数）的方法。然而，存在多种方法可以对概率分布函数的核密度估计进行积分。例如，对于一维KDE，我们可以使用`integrate_box_1d`来获得相应的CDF。

```python
In [89]: def _kde_cdf(x):
    ...:     return kde.integrate_box_1d(-np.inf, x)
In [90]: kde_cdf = np.vectorize(_kde_cdf)
```

我们可以使用SciPy的`optimize.fsolve`函数来求逆（即PPF）。

```python
In [91]: def _kde_ppf(q):
    ...:     return optimize.fsolve(
    ...:         lambda x, q: kde_cdf(x) - q, kde.dataset.mean(), args=(q,))[0]
    ...:
In [92]: kde_ppf = np.vectorize(_kde_ppf)
```

有了核密度估计的CDF和PPF，我们就可以进行统计假设检验和计算置信区间。例如，使用上一节定义的`kde_ppf`函数，我们可以计算样本所来自的总体均值的近似90%置信区间。

```python
In [93]: kde_ppf([0.05, 0.95])
Out[93]: array([  0.39074674,  11.94993578])
```

正如这个例子所示，一旦我们有了代表统计问题概率分布的KDE，我们就可以使用与参数化统计中相同的许多方法。非参数方法的优势在于，我们不一定需要对分布函数的形状做出假设。然而，它们的统计功效较低，因为非参数方法比参数化方法使用的信息更少（假设更弱）。因此，如果我们可以合理地使用参数化方法，那么使用它就是最佳选择。非参数方法提供了一种通用的、灵活的方法，当参数化方法不可行时，我们可以依靠它。

## 总结

本章探讨了如何将NumPy和SciPy的`stats`模块应用于基本的统计应用，包括随机数生成、表示随机变量和概率分布函数、使用最大似然将分布拟合到数据，以及使用概率分布和检验统计量进行假设检验。我们还简要介绍了作为非参数方法示例的未知概率分布的核密度估计。本章讨论的概念和方法是进行统计工作的基础构建块，这里介绍的计算工具也为许多统计应用奠定了基础。后续章节将在此基础上，更深入地探讨统计建模和机器学习。

## 延伸阅读

关于统计学和数据分析基础的优秀入门书籍包括 J. A. Rice 的《*Mathematical Statistics and Data Analysis*》（Duxbury Press, 1995）和 Wasserman 的《*All of Statistics*》（Springer, 2004）。P. Dalgaard 的《*Mathematical Statistics and Data Analysis*》（Springer, 2008）则提供了一种面向计算的统计学入门，尽管它使用 R 语言，但对 Python 中的统计学同样适用。此外，还有免费的在线统计学资源，例如 OpenIntro Statistics，可从 [www.openintro.org/stat/textbook.php](http://www.openintro.org/stat/textbook.php) 获取。

## 第 14 章

## 统计建模

上一章涵盖了基本的统计概念和方法。本章在上一章的基础上，探讨统计建模，即创建试图解释数据的模型。一个模型可以有一个或多个参数，我们可以使用拟合过程来找到参数值，使模型能最好地描述观测数据。一旦模型拟合到数据上，就可以在给定模型自变量值的情况下，用于预测新观测值。我们还可以对数据和拟合模型进行统计分析，并尝试回答诸如模型是否准确解释了数据、模型中哪些因素比其他因素更具相关性（预测性），以及是否存在对模型预测能力没有显著贡献的参数等问题。

本章主要使用 statsmodels 库。它提供了用于定义统计模型、将模型拟合到观测数据、计算描述性统计量以及进行统计检验的类和函数。statsmodels 库与我们上一章介绍的 SciPy stats 模块部分重叠，但它主要是对 SciPy 中可用功能的扩展¹。特别是，statsmodels 库的重点在于将模型拟合到数据，而不是概率分布和随机变量，而在许多情况下，它依赖于 SciPy stats。

**statsmodels** statsmodels 库提供了一套丰富的与统计检验和统计建模相关的功能，包括线性回归、逻辑回归和时间序列分析。有关该项目及其文档的更多信息，请参阅其网页 [www.statsmodels.org](http://www.statsmodels.org)。在撰写本文时，statsmodels 的最新版本是 0.14.0。

statsmodels 库与 Patsy 库紧密集成，这允许我们使用简单的公式编写统计模型。Patsy 库是 statsmodels 库的依赖项之一，但也可以与其他统计库（如 scikit-learn，将在第 15 章讨论）一起使用。然而，本章在介绍 Patsy 库时，是在其与 statsmodels 库一起使用的背景下进行的。

**patsy** patsy 库提供了一种受 R 等统计软件启发的简单公式语言来定义统计模型的功能。patsy 库旨在成为统计建模包（如 statsmodels）的配套库。有关该项目及其文档的更多信息，请参阅网页 [http://patsy.readthedocs.org](http://patsy.readthedocs.org)。在撰写本文时，patsy 的最新版本是 0.5.3。

¹ statsmodels 库最初是 SciPy stats 模块的一部分，但后来被移至一个独立的项目。SciPy stats 库仍然是 statsmodels 的一个重要依赖项。

## 导入模块

本章大量使用 statsmodels 库。该库鼓励一种与我们迄今为止使用的其他库略有不同的导入约定：它提供了 api 模块，收集了库提供的公共可访问符号。在这里，我们假设 `statsmodels.api` 以 `sm` 名称导入，`statsmodels.formula.api` 以 `smf` 名称导入。我们还需要将 `statsmodels.graphics.api` 模块导入为名称 `smg`。

```
In [1]: import statsmodels.api as sm
In [2]: import statsmodels.formula.api as smf
In [3]: import statsmodels.graphics.api as smg
```

由于 statsmodels 库在内部使用 Patsy 库，因此通常不需要直接访问该库的函数。然而，这里我们为了演示目的使用 Patsy，需要显式导入该库。

```
In [4]: import patsy
```

像往常一样，我们还需要导入 Matplotlib、NumPy 和 Pandas 库，如下所示。

```
In [5]: import matplotlib.pyplot as plt
In [6]: import numpy as np
In [7]: import pandas as pd
```

以下是 SciPy `stats` 模块的导入。

```
In [8]: from scipy import stats
```

## 统计建模简介

对于一组响应（因）变量 $Y$ 和解释（自）变量 $X$，让我们找出 $Y$ 和 $X$ 之间的数学关系（模型）。我们通常可以将数学模型写成 $Y = f(X)$ 函数。知道 $f(X)$ 函数将允许我们计算任何 $X$ 值对应的 $Y$ 值。如果我们不知道 $f(X)$ 函数，但我们有观测数据 $\{y_i, x_i\}$，我们可以对 $f(X)$ 函数进行参数化，并将参数值拟合到数据上。$f(X)$ 参数化的一个例子是线性模型 $f(X) = \beta_0 + \beta_1 X$，其中系数 $\beta_0$ 和 $\beta_1$ 是模型的参数。通常，我们的数据点数量远多于模型中的自由参数数量。在这种情况下，例如，我们可以使用最小二乘拟合来最小化残差 $r = Y - f(X)$ 的范数。然而，也可以使用其他最小化目标函数$^2$，例如，取决于残差 $r$ 的统计特性。到目前为止，我们描述的是一个*数学*模型。使模型成为*统计*模型的关键要素是数据 $\{y_i, x_i\}$ 具有不确定性元素，例如，由于测量噪声或其他不可控情况。数据中的不确定性可以在模型中描述为随机变量；例如，$Y = f(X) + \varepsilon$，其中 $\varepsilon$ 是一个随机变量。这是一个统计模型，因为它包含了随机变量。根据随机变量在模型中出现的方式以及随机变量遵循的分布，我们得到不同的统计模型，这些模型可能需要不同的分析和解决方法。

统计模型可以使用的一个典型情况是描述实验中的观测值 $y_i$，其中 $x_i$ 是一个包含控制旋钮的向量，与每个观测值一起记录。$x_i$ 中的某个元素可能与预测观测结果 $y_i$ 相关，也可能不相关，统计建模的一个重要方面是确定哪些解释变量是相关的。当然，也有可能相关因素未包含在解释变量集 $x_i$ 中，但影响了观测结果 $y_i$。在这种情况下，可能无法用模型准确解释数据。确定模型是否准确解释了数据是统计建模的另一个基本方面。

一个广泛使用的统计模型是 $Y = \beta_0 + \beta_1 X + \varepsilon$，其中 $\beta_0$ 和 $\beta_1$ 是模型参数，$\varepsilon$ 服从均值为零、方差为 $\sigma^2$ 的正态分布：$\varepsilon \sim N(0, \sigma^2)$。如果 $X$ 是标量，该模型称为*简单线性回归*；如果 $X$ 是向量，则称为*多元线性回归*；如果 $Y$ 是向量，则称为*多变量线性回归*。因为残差 $\varepsilon$ 服从正态分布，所以对于所有这些情况，都可以使用*普通最小二乘法*（OLS）将模型拟合到数据。放宽多元线性回归中 $Y$ 的元素必须独立且服从等方差正态分布的条件，会产生模型的变体，这些变体可以使用称为*广义最小二乘法*（GLS）和*加权最小二乘法*（WLS）的方法来解决。所有解决统计模型的方法通常都有在应用模型时必须注意的假设。对于标准线性回归，最关键的假设是残差是独立且服从正态分布的。

*广义线性模型*是线性回归模型的扩展，它允许响应变量中的误差服从正态分布以外的分布。特别是，假设响应变量是线性预测器的函数，其中响应变量的方差可以是该变量值的函数。这为线性模型提供了广泛的概括，适用于许多情况。例如，这使得对响应变量取离散值（如二元结果或计数值）的重要问题进行建模成为可能。此类模型中响应变量的误差可能遵循不同的统计分布（例如，二项分布和泊松分布）。这些模型的例子包括用于二元结果的*逻辑回归*和用于正整数结果的*泊松回归*。

以下各节探讨如何使用 Patsy 和 statsmodels 库定义和解决这些类型的统计模型。

### 使用 Patsy 定义统计模型

所有统计建模的共同点是，我们需要对响应变量 $Y$ 和解释变量 $X$ 之间的数学关系做出假设。在大多数情况下，我们对线性模型感兴趣，即 $Y$ 可以写成响应变量 $X_i$ 的线性组合、响应变量的函数，或具有线性分量的模型。例如，$Y = \alpha_1 X_1 + \dots + \alpha_n X_n$、$Y = \alpha_1 X + \alpha_2 X^2 \dots + \alpha_n X^n$ 和 $Y = \alpha_1 \sin X_1 + \alpha_2 \cos X_2$ 都是此类线性模型的例子。请注意，为了使模型是线性的，我们只需要关系相对于未知系数 $\alpha$ 是线性的，而不一定相对于已知的解释变量 $X$。相比之下，非线性模型的一个例子是 $Y = \exp(\beta_0 + \beta_1 X)$，因为在这种情况下，$Y$ 相对于 $\beta_0$ 和 $\beta_1$ 不是线性函数。然而，该模型是*对数线性*的，因为对关系取对数会得到一个线性模型：对于 $\tilde{Y} = \log Y$，有 $\tilde{Y} = \beta_0 + \beta_1 X$。可以以这种方式转换为线性模型的问题，就是广义线性模型可以处理的问题类型。

一旦模型的数学形式确定下来，下一步通常是构造设计矩阵 $y$ 和 $X$，使得回归问题可以写成矩阵形式 $y = X\beta + \varepsilon$，其中 $y$ 是观测值的向量（或矩阵），$\beta$ 是系数向量，$\varepsilon$ 是残差（误差）。设计矩阵 $X$ 的元素 $X_{ij}$ 是与每个系数 $\beta_j$ 和观测值 $y_i$ 对应的解释变量（函数）的值。statsmodels 和其他统计建模库中的许多统计模型求解器都可以将设计矩阵 $X$ 和 $y$ 作为输入。

例如，若观测值为 y = [1, 2, 3, 4, 5]，对应两个自变量的值分别为 x₁ = [6, 7, 8, 9, 10] 和 x₂ = [11, 12, 13, 14, 15]，且考虑的线性模型为 Y = β₀ + β₁X₁ + β₂X₂ + β₃X₁X₂，则右侧的设计矩阵为 X = [1, x₁, x₂, x₁x₂]。我们可以使用 NumPy 的 `vstack` 函数来构建此设计矩阵。

```
In [9]: y = np.array([1, 2, 3, 4, 5])
In [10]: x1 = np.array([6, 7, 8, 9, 10])
In [11]: x2 = np.array([11, 12, 13, 14, 15])
In [12]: X = np.vstack([np.ones(5), x1, x2, x1*x2]).T
In [13]: X
Out[13]: array([[  1.,   6.,  11.,  66.],
       [  1.,   7.,  12.,  84.],
       [  1.,   8.,  13., 104.],
       [  1.,   9.,  14., 126.],
       [  1.,  10.,  15., 150.]])
```

给定设计矩阵 X 和观测向量 y，我们可以求解未知的系数向量 β，例如使用最小二乘拟合（参见第 5 章和第 6 章）。

```
In [14]: beta, res, rank, sval = np.linalg.lstsq(X, y)
In [15]: beta
Out[15]: array([ -5.55555556e-01,  1.88888889e+00, -8.88888889e-01, -1.33226763e-15])
```

这些步骤是统计建模最简单形式的核心。然而，对此基本方法的变体和扩展使得统计建模成为一个独立的领域，并需要诸如 statsmodels 之类的计算框架进行系统分析。例如，尽管在此简单示例中构建设计矩阵 X 很直接，但对于更复杂的模型，这可能变得繁琐，特别是如果我们希望轻松更改模型的定义方式。这就是 Patsy 库的用武之地。它提供了一种方便（尽管不一定直观）的公式语言来定义模型并自动构建相关的设计矩阵。要为 Patsy 公式构建设计矩阵，我们可以使用 `patsy.dmatrices` 函数。它以公式字符串作为第一个参数，以包含响应变量和解释变量数据数组的类字典对象作为第二个参数。Patsy 公式的基本语法是 `"y ~ x1 + x2 + ..."`，这意味着 y 是解释变量 x1 和 x2 的线性组合（隐式包含截距系数）。表 14-1 总结了 Patsy 公式语法。

#### 表 14-1. Patsy 公式语法简化总结

| 语法 | 示例 | 描述 |
| :--- | :--- | :--- |
| lhs ~ rhs | y ~ x (等同于 y ~ 1 + x) | `~` 字符分隔模型方程的左侧（包含因变量）和右侧（包含自变量）。 |
| var * var | x1*x2 (等同于 x1+x2+x1*x2) | 一个交互项，隐式包含其所有低阶交互项。 |
| var + var + ... | x1 + x2 + ... (等同于 y ~ 1 + x1 + x2) | 加号用于表示项的并集。 |
| var:var | x1:x2 | 冒号字符表示纯交互项（例如，$x_1 \cdot x_2$）。 |
| f(expr) | np.log(x), np.cos(x+y) | 任意 Python 函数（通常是 NumPy 函数）可以转换表达式中的项。函数参数的表达式被解释为算术表达式，而不是 Patsy 中通常使用的集合式公式操作。 |
| I(expr) | I(x+y) | `I` 是 Patsy 提供的恒等函数，可用于转义算术表达式，使其被解释为算术运算。 |
| C(var) | C(x), C(x, Poly) | 将变量 x 视为分类变量，并将其值展开为正交的虚拟变量。 |

有关公式语法的完整规范，请参阅 Patsy 文档：http://patsy.readthedocs.org/en/latest

作为入门示例，再次考虑之前使用的线性模型 $Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_3 X_1 X_2$。要使用 Patsy 定义此模型，我们可以使用公式 `"y ~ 1 + x1 + x2 + x1*x2"`。注意，我们在模型公式中省略了系数，因为每个项都隐式地假设有一个模型参数作为系数。除了指定公式外，我们还需要创建一个字典 `data`，将变量名映射到相应的数据数组。

```
In [16]: data = {"y": y, "x1": x1, "x2": x2}
In [17]: y, X = patsy.dmatrices("y ~ 1 + x1 + x2 + x1*x2", data)
```

结果是两个数组 y 和 X，它们是给定数据数组和指定模型公式的设计矩阵。

```
In [18]: y
Out[18]: DesignMatrix with shape (5, 1)
       y
       1
       2
       3
       4
       5
```

## 第 14 章 ■ 统计建模

```
Terms:
    'y' (column 0)
In [19]: X
Out[19]: DesignMatrix with shape (5, 4)
          Intercept  x1  x2  x1:x2
                  1   6  11      66
                  1   7  12      84
                  1   8  13     106
                  1   9  14     126
                  1  10  15     150
    Terms:
        'Intercept' (column 0)
        'x1' (column 1)
        'x2' (column 2)
        'x1:x2' (column 3)
```

这些数组的类型是 `DesignMatrix`，这是 Patsy 提供的标准 NumPy 数组的子类，包含额外的元数据和修改后的打印表示。

```
In [20]: type(X)
Out[20]: patsy.design_info.DesignMatrix
```

请注意，`DesignMatrix` 数组的数值等于我们之前使用 `vstack` 显式构建的数组的数值。
作为 NumPy `ndarray` 的子类，`DesignMatrix` 类型的数组与期望 NumPy 数组作为输入的代码完全兼容。但是，我们也可以使用 `np.array` 函数将 `DesignMatrix` 实例显式转换为 NumPy 数组，尽管这通常不是必需的。

```
In [21]: np.array(X)
Out[21]: array([[  1.,   6.,  11.,  66.],
               [  1.,   7.,  12.,  84.],
               [  1.,   8.,  13., 104.],
               [  1.,   9.,  14., 126.],
               [  1.,  10.,  15., 150.]])
```

或者，我们可以将 `return_type` 参数设置为 `"dataframe"`，在这种情况下，`patsy.dmatrices` 函数将以 Pandas `DataFrame` 对象的形式返回设计矩阵。此外，由于 `DataFrame` 对象的行为类似于字典对象，我们可以使用数据帧来指定模型数据作为 `patsy.dmatrices` 函数的第二个参数。

```
In [22]: df_data = pd.DataFrame(data)
In [23]:
y, X = patsy.dmatrices("y ~ 1 + x1 + x2 + x1:x2", df_data, return_type="dataframe")
In [24]: X
Out[24]:
```

| Intercept | x1 | x2 | x1:x2 |
|---|---|---|---|
| 1 | 6 | 11 | 66 |
| 1 | 7 | 12 | 84 |
| 1 | 8 | 13 | 104 |
| 1 | 9 | 14 | 126 |
| 1 | 10 | 15 | 150 |

借助 Patsy，我们现在可以自动创建求解统计模型所需的设计矩阵，例如使用 `np.linalg.lstsq` 函数（如我们之前所见），或使用 statsmodels 库提供的众多统计模型求解器之一。例如，要执行普通线性回归（OLS），我们可以使用 statsmodels 库中的 OLS 类，而不是更底层的方法 `np.linalg.lstsq`。statsmodels 中几乎所有统计模型类都以设计矩阵 y 和 X 作为第一和第二个参数，并返回一个表示模型的类实例。要将模型拟合到设计矩阵中编码的数据，我们需要调用 `fit` 方法，该方法返回一个包含拟合参数（以及其他属性）的结果对象。

```
In [25]: model = sm.OLS(y, X)
In [26]: result = model.fit()
In [27]: result.params
Out[27]: Intercept    -5.555556e-01
         x1            1.888889e+00
         x2           -8.888889e-01
         x1:x2        -8.881784e-16
         dtype: float64
```

请注意，该结果等同于本章前面计算的最小二乘拟合。使用 statsmodels 公式 API（我们导入为 `smf` 的模块），我们可以在创建模型实例时直接传递模型的 Patsy 公式，从而无需创建设计矩阵。我们不再传递 y 和 X 作为参数，而是传递 Patsy 公式和包含模型数据的类字典对象（例如，Pandas 数据帧）。

```
In [28]: model = smf.ols("y ~ 1 + x1 + x2 + x1:x2", df_data)
In [29]: result = model.fit()
In [30]: result.params
Out[30]: Intercept    -5.555556e-01
         x1            1.888889e+00
         x2           -8.888889e-01
         x1:x2        -8.881784e-16
         dtype: float64
```

使用 statsmodels 而不是显式构建 NumPy 数组并调用 NumPy 最小二乘模型的优势在于，statsmodels 自动化了大部分过程，这使得在统计模型中添加和删除项无需额外工作。此外，使用 statsmodels 时，我们可以访问各种线性模型求解器和统计检验，以分析模型对数据的拟合程度（参见表 14-1）。

既然我们已经研究了如何使用 Patsy 公式构建设计矩阵或直接与 statsmodels 中的众多统计模型类之一一起使用，让我们在继续并更详细地研究不同的统计模型之前，简要回顾一下 Patsy 公式的语法和符号约定。

## 第14章 ■ 统计建模

statsmodels库中可用的模型。如前所述，模型公式的基本语法形式为“LHS ~ RHS”。`~`字符分隔模型方程的左侧（LHS）和右侧（RHS）。LHS指定构成响应变量的项，RHS指定构成解释变量的项。LHS和RHS表达式中的项由`+`或`-`符号分隔。但这些不应被解释为算术运算符，而应视为集合并集和集合差集运算符。例如，`a+b`表示模型中同时包含*a*和*b*，而`-a`表示*不*包含项*a*。`a*b`类型的表达式会自动展开为`a + b + a:b`，其中`a:b`是纯交互项*a · b*。

举一个具体例子，考虑以下公式及其生成的右侧项（我们可以通过`term_names`属性从`design_info`属性中提取）。

```
In [31]: from collections import defaultdict
In [32]: data = defaultdict(lambda: np.array([]))
In [33]: patsy.dmatrices("y ~ a", data=data)[1].design_info.term_names
Out[33]: ['Intercept', 'a']
```

这里，两个项是`Intercept`和`a`，分别对应常数项和对*a*的线性依赖。默认情况下，Patsy总是包含截距常数，在Patsy公式中也可以通过`y ~ 1 + a`显式写出。包含`1`是可选的。

```
In [34]: patsy.dmatrices("y ~ 1 + a + b", data=data)[1].design_info.term_names
Out[34]: ['Intercept', 'a', 'b']
```

在这种情况下，我们多了一个解释变量（`a`和`b`），并且截距在公式中被显式包含。如果我们不想在模型中包含截距，可以使用`-1`表示法来移除该项。

```
In [35]: patsy.dmatrices("y ~ -1 + a + b", data=data)[1].design_info.term_names
Out[35]: ['a', 'b']
```

`a * b`类型的表达式会自动展开以包含所有低阶交互项。

```
In [36]: patsy.dmatrices("y ~ a * b", data=data)[1].design_info.term_names
Out[36]: ['Intercept', 'a', 'b', 'a:b']
```

高阶展开同样适用。

```
In [37]: patsy.dmatrices("y ~ a * b * c", data=data)[1].design_info.term_names
Out[37]: ['Intercept', 'a', 'b', 'a:b', 'c', 'a:c', 'b:c', 'a:b:c']
```

要从公式中移除特定项，可以在该项前加上减号运算符。例如，要从`a*b*c`的自动展开中移除纯三阶交互项`a:b:c`，可以使用以下方式。

```
In [38]: patsy.dmatrices(
    ...:     "y ~ a * b * c - a:b:c", data=data)[1].design_info.term_names
Out[38]: ['Intercept', 'a', 'b', 'a:b', 'c', 'a:c', 'b:c']
```

在Patsy中，`+`和`-`运算符用于对项集进行类似集合的操作；如果我们需要表示算术运算，必须将表达式包装在函数调用中。为方便起见，Patsy提供了一个名为`I`的恒等函数，可用于此目的。为了说明这一点，请看以下两个例子，它们分别展示了`y ~ a + b`和`y ~ I(a + b)`生成的项。

```
In [39]: data = {k: np.array([]) for k in ["y", "a", "b", "c"]}
In [40]: patsy.dmatrices("y ~ a + b", data=data)[1].design_info.term_names
Out[40]: ['Intercept', 'a', 'b']
In [41]: patsy.dmatrices("y ~ I(a + b)", data=data)[1].design_info.term_names
Out[41]: ['Intercept', 'I(a + b)']
```

这里，设计矩阵中对应名称为`I(a+b)`的项的列，是变量`a`和`b`数组的算术和。如果我们想包含表示为变量幂次的项，也必须使用同样的技巧。

```
In [42]: patsy.dmatrices("y ~ a**2", data=data)[1].design_info.term_names
Out[42]: ['Intercept', 'a']
In [43]: patsy.dmatrices("y ~ I(a**2)", data=data)[1].design_info.term_names
Out[43]: ['Intercept', 'I(a ** 2)']
```

这里使用的`I(...)`表示法是函数调用表示法的一个例子。我们可以通过在Patsy公式中包含任意Python函数调用来对输入数据应用转换。特别是，我们可以使用NumPy中的函数来转换输入数据数组。

```
In [44]: patsy.dmatrices("y ~ np.log(a) + b", data=data)[1].design_info.term_names
Out[44]: ['Intercept', 'np.log(a)', 'b']
```

或者我们甚至可以用任意Python函数来转换变量。

```
In [45]: z = lambda x1, x2: x1+x2
In [46]: patsy.dmatrices("y ~ z(a, b)", data=data)[1].design_info.term_names
Out[46]: ['Intercept', 'z(a, b)']
```

到目前为止，我们考虑的是具有数值响应和解释变量的模型。统计建模也经常包括分类变量，这些变量可以取一组离散的值，这些值没有有意义的数值顺序（例如，“女性”或“男性”；类型“A”、“B”或“C”等）。在线性模型中使用此类变量时，我们通常需要通过引入二元虚拟变量对其进行重新编码。在patsy公式中，任何不具有数值数据类型（float或int）的变量都被解释为分类变量，并相应地自动编码。对于数值变量，我们可以使用`C(x)`表示法来显式请求将变量`x`视为分类变量。

例如，比较以下两个例子，它们分别展示了公式`"y ~ - 1 + a"`和`"y ~ - 1 + C(a)"`的设计矩阵，对应于`a`分别是数值和分类解释变量的模型。

```
In [48]: data = {"y": [1, 2, 3], "a": [1, 2, 3]}
In [48]: patsy.dmatrices("y ~ - 1 + a", data=data, return_type="dataframe")[1]
Out[48]:
```

   a
0  1
1  2
2  3

对于数值变量，设计矩阵中对应的列就是数据向量。相反，对于分类变量`C(a)`，设计矩阵中会添加新的二值列，这些列以类似掩码的方式编码原始变量的各个值。

```
In [49]:
patsy.dmatrices("y ~ - 1 + C(a)", data=data, return_type="dataframe")[1]
Out[49]:
```

| | C(a)[1] | C(a)[2] | C(a)[3] |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 2 | 0 | 0 | 1 |

具有非数值的变量会被自动解释并视为分类值。

```
In [50]: data = {"y": [1, 2, 3], "a": ["type A", "type B", "type C"]}
In [51]: patsy.dmatrices("y ~ - 1 + a", data=data, return_type="dataframe")[1]
Out[51]:
```

| | a[type A] | a[type B] | a[type C] |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 2 | 0 | 0 | 1 |

用户可以更改分类变量的默认二值处理字段编码类型。例如，要使用正交多项式而不是处理指示符对分类变量进行编码，我们可以使用`C(a, Poly)`。

```
In [52]: patsy.dmatrices("y ~ - 1 + C(a, Poly)",
   ...:                 data=data, return_type="dataframe")[1]
Out[52]:
```

| | C(a, Poly).Constant | C(a, Poly).Linear | C(a, Poly).Quadratic |
|---|---|---|---|
| 0 | 1 | -7.071068e-01 | 0.408248 |
| 1 | 1 | -5.551115e-17 | -0.816497 |
| 2 | 1 | 7.071068e-01 | 0.408248 |

Patsy对分类变量的自动编码是Patsy公式的一个非常方便的方面，它允许用户轻松地在模型中添加和移除数值和分类变量。可以说，这是使用Patsy库定义模型方程的主要优势之一。

## 线性回归

statsmodels库支持多种类型的统计模型，适用于不同的情况。但几乎所有模型都遵循相同的使用模式，这使得在不同模型之间切换变得容易。statsmodels中的统计模型由模型类表示。这些类可以通过给定线性模型的响应和解释变量的设计矩阵来初始化，或者通过给定一个Patsy公式和一个数据框（或其他类似字典的对象）来初始化。使用statsmodels设置和分析统计模型的基本工作流程包括以下步骤。

1.  创建一个模型类的实例，例如，使用`model = sm.MODEL(y, X)`或`model = smf.model(formula, data)`，其中`MODEL`和`model`是特定模型的名称，如OLS、GLS或Logit。约定是，大写名称用于接受设计矩阵作为参数的类，小写名称用于接受Patsy公式和数据框作为参数的类。
2.  创建模型实例不会执行任何计算。要将模型拟合到数据，我们必须调用`fit`方法，`result = model.fit()`，该方法执行拟合并返回一个结果对象，该对象包含用于进一步分析的方法和属性。
3.  打印`fit`方法返回的结果对象的摘要统计信息。结果对象的内容因统计模型而异。但大多数模型都实现了`summary`方法，该方法生成一个摘要文本，描述拟合结果，包括多种可用于判断统计模型是否成功解释数据的统计量。查看`summary`方法的输出通常是分析拟合过程结果的一个良好起点。
4.  后处理模型拟合结果：除了`summary`方法外，结果对象还包含用于获取拟合参数（`params`）、模型与数据的残差（`resid`）、拟合值（`fittedvalues`）的方法和属性，以及一个用于预测新自变量的响应变量值的方法（`predict`）。
5.  最后，可视化拟合结果可能很有用，例如，使用Matplotlib和Seaborn图形库，或者使用statsmodels库中直接包含的许多绘图例程（参见`statsmodels.graphics`模块）。

为了用一个简单的例子演示这个工作流程，以下考虑将一个模型拟合到生成的数据，其真实值为$y = 1 + 2x_1 + 3x_2 + 4x_1x_2$。我们首先将数据存储在Pandas数据框对象中。

```
In [53]: N = 100
In [54]: x1 = np.random.randn(N)
In [55]: x2 = np.random.randn(N)
In [56]: data = pd.DataFrame({"x1": x1, "x2": x2})
In [57]: def y_true(x1, x2):
    ...:     return 1 + 2 * x1 + 3 * x2 + 4 * x1 * x2
In [58]: data["y_true"] = y_true(x1, x2)
```

## 第14章 ■ 统计建模

在此，我们已将y的真实值存储在DataFrame对象data的y_true列中。我们通过向真实值添加正态分布噪声来模拟y的含噪观测值，并将结果存储在y列中。

```python
In [59]: e = 0.5 * np.random.randn(N)
In [60]: data["y"] = data["y_true"] + e
```

从数据中我们知道，除了响应变量y之外，还有两个解释变量x1和x2。我们可以从最简单的模型开始，即线性模型 $Y = \beta_0 + \beta_1 x_1 + \beta_2 x_2$，我们可以用Patsy公式 "y ~ x1 + x2" 来定义它。由于响应变量是连续的，使用普通最小二乘法将模型拟合到数据是一个很好的起点，为此我们可以使用smf.ols类。

```python
In [61]: model = smf.ols("y ~ x1 + x2", data)
In [62]: result = model.fit()
```

请记住，普通最小二乘回归假设拟合模型的残差与数据是正态分布的。然而，在分析数据之前，我们可能不知道这个条件是否满足。尽管如此，我们可以先将数据拟合到模型，并使用图形方法和统计检验（原假设为残差正态分布）来研究残差的分布。使用summary方法可以显示许多有用的信息，包括多种类型的检验统计量。

```python
In [63]: print(result.summary())
```

```
                        OLS Regression Results                            
==============================================================================
Dep. Variable:                      y   R-squared:                       0.380
Model:                            OLS   Adj. R-squared:                  0.367
Method:                 Least Squares   F-statistic:                     29.76
Date:                Wed, 22 Apr 2015   Prob (F-statistic):           8.36e-11
Time:                        22:40:33   Log-Likelihood:                -271.52
No. Observations:                 100   AIC:                             549.0
Df Residuals:                      97   BIC:                             556.9
Df Model:                           2                                          
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.9868      0.382      2.581      0.011       0.228       1.746
x1             1.0810      0.391      2.766      0.007       0.305       1.857
x2             3.0793      0.432      7.134      0.000       2.223       3.936
==============================================================================
Omnibus:                       19.951   Durbin-Watson:                   1.682
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               49.964
Skew:                          -0.660   Prob(JB):                     1.41e-11
Kurtosis:                       6.201   Cond. No.                         1.32
==============================================================================
Warnings:
[1] Standard errors assume that the covariance matrix of the errors is correctly specified.
```

`summary`方法产生的输出相当冗长，详细描述此方法提供的所有信息超出了本章的范围。因此，这里我们只关注几个关键指标。首先，R平方值是一个统计量，表示模型对数据的拟合程度。它的取值范围在0到1之间，其中R平方统计量为1对应于完美拟合。前面summary方法报告的R平方值为0.380，相当差，表明我们需要改进模型（这是预料之中的，因为我们省略了交互项 $x_1 \cdot x_2$）。我们也可以使用`rsquared`属性从result对象中显式获取R平方统计量。

```python
In [64]: result.rsquared
Out[64]: 0.38025383255132539
```

此外，表格中间的`coef`列提供了拟合的模型参数。假设残差确实是正态分布的，`std err`列提供了模型系数的标准误差估计，`t`和`P>|t|`列是原假设为相应系数为零的统计检验的$t$统计量和相应的$p$值。因此，在记住此分析假设残差正态分布的前提下，我们可以寻找$p$值较小的列，并判断哪些解释变量的系数很可能不为零（意味着它们具有显著的预测能力）。

为了研究正态分布误差的假设是否合理，我们需要查看模型的残差如何拟合数据。残差可以通过result对象的`resid`属性访问。

```python
In [65]: result.resid.head()
Out[65]: 0    -3.370455
         1   -11.153477
         2   -11.721319
         3    -0.948410
         4     0.306215
         dtype: float64
```

使用这些残差，我们可以使用SciPy `stats`模块中的`normaltest`函数来检查正态性。

```python
In [66]: z, p = stats.normaltest(result.fittedvalues.values)
In [67]: p
Out[67]: 4.6524990253009316e-05
```

对于这个例子，得到的$p$值非常小，表明我们可以拒绝残差正态分布的原假设（即我们可以得出结论，残差正态分布的假设被违反了）。检查样本正态性的图形方法是使用`statsmodels.graphics`模块中的`qqplot`。QQ图将样本分位数与理论分位数进行比较，如果样本值是正态分布的，则应接近一条直线。以下对`smg.qqplot`的函数调用生成了图14-1所示的QQ图。

```python
In [68]: fig, ax = plt.subplots(figsize=(8, 4))
         smg.qqplot(result.resid, ax=ax)
```

![一个没有交互项的双解释变量线性模型的QQ图](img/c21a613daf57e966c53c70908dccca0c_358_0.png)

**图14-1.** 一个没有交互项的双解释变量线性模型的QQ图

如图14-1所示，QQ图中的点显著偏离线性关系，表明观测到的残差不太可能是正态分布随机变量的样本。总之，这些指标提供了证据，表明所使用的模型不足，我们可能需要改进模型。我们可以通过将其添加到Patsy公式并重复前面分析的步骤来包含缺失的交互项。

```python
In [69]: model = smf.ols("y ~ x1 + x2 + x1*x2", data)
In [70]: result = model.fit()
In [71]: print(result.summary())
```

```
                        OLS Regression Results                            
==============================================================================
Dep. Variable:                      y   R-squared:                       0.963
Model:                            OLS   Adj. R-squared:                  0.961
Method:                 Least Squares   F-statistic:                     821.8
Date:                Tue, 21 Apr 2015   Prob (F-statistic):           2.69e-68
Time:                        23:52:12   Log-Likelihood:                -138.39
No. Observations:                 100   AIC:                             284.8
Df Residuals:                      96   BIC:                             295.2
Df Model:                           3                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept      1.1023      0.100     10.996      0.000         0.903     1.301
x1             2.0102      0.110     18.262      0.000         1.792     2.229
x2             2.9085      0.095     30.565      0.000         2.720     3.097
x1:x2          4.1715      0.134     31.066      0.000         3.905     4.438
==============================================================================
```

## 统计建模

Omnibus: 1.472 Durbin-Watson: 1.912
Prob(Omnibus): 0.479 Jarque-Bera (JB): 0.937
Skew: 0.166 Prob(JB): 0.626
Kurtosis: 3.338 Cond. No. 1.54

警告：[1] 标准误差假设误差的协方差矩阵被正确指定。

在这种情况下，R平方统计量显著更高，为0.963，表明模型与数据之间存在近乎完美的对应关系。

```
In [72]: result.rsquared
Out[72]: 0.96252198253140375
```

请注意，我们总是可以通过引入更多变量来提高R平方统计量。但我们希望确保不添加预测能力低的变量（系数小且对应的p值高），因为这会使模型容易过拟合。通常，我们要求残差服从正态分布。使用更新后的模型重复之前的正态性检验和QQ图，得到相对较高的p值（0.081）和相对线性的QQ图（见图14-2）。这表明，在这种情况下，残差很可能服从正态分布（正如我们在这个例子中通过设计所知的那样）。

```
In [73]: z, p = stats.normaltest(result.fittedvalues.values)
In [74]: p
Out[74]: 0.081352587523644201
In [75]: fig, ax = plt.subplots(figsize=(8, 4))
...: smg.qqplot(result.resid, ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_359_0.png)

一旦我们对模型的拟合感到满意，就可以使用`params`属性从结果对象中提取模型系数。

```
In [76]: result.params
Out[76]: Intercept    1.102297
         x1           2.010154
         x2           2.908453
         x1:x2        4.171501
         dtype: float64
```

此外，我们可以使用`predict`方法预测新观测值，该方法接受一个包含自变量值（本例中为$x_1$和$x_2$）的NumPy数组或DataFrame对象作为参数。例如，由于当前问题只有两个自变量，我们可以将模型的预测可视化为等高线图。为此，我们首先构建一个DataFrame对象，其中包含我们希望使用拟合模型预测$y$值的$x_1$和$x_2$值。

```
In [77]: x = np.linspace(-1, 1, 50)
In [78]: X1, X2 = np.meshgrid(x, x)
In [79]: new_data = pd.DataFrame({"x1": X1.ravel(), "x2": X2.ravel()})
```

使用从模型拟合获得的结果对象的`predict`方法，我们可以计算响应变量新值集的预测$y$值。

```
In [80]: y_pred = result.predict(new_data)
```

结果是一个与数据向量`X1.ravel()`和`X2.ravel()`长度相同的NumPy数组（向量）。为了能够使用Matplotlib的等高线函数绘制数据，我们首先将`y_pred`向量调整为方阵。

```
In [81]: y_pred.shape
Out[81]: (2500,)
In [82]: y_pred = y_pred.values.reshape(50, 50)
```

真实模型和拟合模型的等高线图如图14-3所示，这表明拟合到100个带噪声的$y$观测值的模型在本例中足以相当准确地重现该函数。

```
In [83]: fig, axes = plt.subplots(1, 2, figsize=(12, 5), sharey=True)
    ...: def plot_y_contour(ax, Y, title):
    ...:     c = ax.contourf(X1, X2, Y, 15, cmap=plt.cm.RdBu)
    ...:     ax.set_xlabel(r"$x_1$", fontsize=20)
    ...:     ax.set_ylabel(r"$x_2$", fontsize=20)
    ...:     ax.set_title(title)
    ...:     cb = fig.colorbar(c, ax=ax)
    ...:     cb.set_label(r"$y$", fontsize=20)
    ...:
    ...: plot_y_contour(axes[0], y_true(X1, X2), "true relation")
    ...: plot_y_contour(axes[1], y_pred, "fitted model")
```

350

![](img/c21a613daf57e966c53c70908dccca0c_361_0.png)

该示例使用普通最小二乘法（ols）将模型拟合到数据。还有其他几种选项可用，例如稳健线性模型（rlm），适用于观测中存在显著异常值的情况；以及广义线性模型的变体，例如适用于响应变量只能取离散值的情况。这是下一节的主题。下一章将介绍正则化回归的示例，其中最小化目标不仅最小化残差的平方，还例如惩罚模型中的大系数。

### 示例数据集

使用统计方法时，拥有可供探索的示例数据集很有帮助。statsmodels包提供了一个接口，用于从R统计软件的广泛数据集仓库³加载示例数据集。sm.datasets模块包含一个get_rdataset函数，可以加载http://vincentarelbundock.github.io/Rdatasets/datasets.html页面上列出的数据集。get_rdataset函数接受数据集的名称，以及可选的包名称（数据集的分组）。

例如，我们可以使用以下命令从Ecdat包加载名为Icecream的数据集。

```
In [84]: dataset = sm.datasets.get_rdataset("Icecream", "Ecdat")
```

结果是一个包含数据集和描述数据集元数据的数据结构。title属性给出数据集的名称，__doc__属性包含描述数据集的说明性文本（此处因太长而未显示）。

```
In [85]: dataset.title
Out[85]: 'Ice Cream Consumption'
```

Pandas DataFrame对象形式的数据可通过data属性访问。

```
In [86]: dataset.data.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 30 entries, 0 to 29
```

³参见 http://vincentarelbundock.github.io/Rdatasets。

```
Data columns (total 4 columns):
cons        30 non-null float64
income      30 non-null int64
price       30 non-null float64
temp        30 non-null int64
dtypes: float64(2), int64(2)
memory usage: 1.2 KB
```

从DataFrame方法info给出的输出中，我们可以看到Icecream数据集包含四个变量：cons（消费量）、income（收入）、price（价格）和temp（温度）。加载数据集后，我们可以按照常规程序探索它并将其拟合到统计模型。例如，要将消费量建模为以价格和温度为自变量的线性模型，我们可以使用以下命令。

```
In [87]: model = smf.ols("cons ~ -1 + price + temp", data=dataset.data)
In [88]: result = model.fit()
```

可以使用描述性统计和统计检验来分析结果对象，例如，从打印summary方法的输出开始，正如我们之前所见。我们也可以采用图形方法并绘制回归图，例如，使用smg模块中的plot_fit函数（见图14-4，以及seaborn库中的regplot函数）。

```
In [89]: fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))
    ...: smg.plot_fit(result, 0, ax=ax1)
    ...: smg.plot_fit(result, 1, ax=ax2)
```

![](img/c21a613daf57e966c53c70908dccca0c_362_0.png)

从图14-4所示的回归图中，我们可以得出结论：根据这个冰淇淋数据集，消费量似乎与温度呈线性相关，但与价格没有明显的依赖关系（可能是因为价格范围相对较小）。像plot_fit这样的图形工具在开发统计模型时可以是一个有用的工具。

## 离散回归

具有离散因变量（例如，二元结果）的回归需要与我们见过的线性回归模型不同的技术。原因是线性回归要求响应变量是正态分布的连续变量，不能直接用于只有少数几个离散可能结果的响应变量，例如二元变量或取正整数值的变量。然而，可以使用适当的变换将线性预测器映射到一个可以解释为不同离散结果概率的区间。例如，在二元结果中，一个流行的变换是逻辑函数$\log(p/(1-p)) = \beta_0 + \beta_1 \cdot x$，或$p = (1 + \exp(-\beta_0 - \beta_1 \cdot x))^{-1}$，它将$x \in [-\infty, \infty]$映射到$p \in [0, 1]$。换句话说，连续或离散的特征向量$x$通过模型参数$\beta_0$和$\beta_1$以及逻辑变换映射到概率$p$。如果$p < 0.5$，可以预测$y = 0$，而$p \geq 0.5$可以预测$y = 1$。这个过程被称为逻辑回归，是二元分类器的一个例子。分类器将在第15章中进一步讨论。

statsmodels库提供了几种离散回归方法，包括`Logit`类、相关的`Probit`类（使用正态分布的累积分布函数而不是逻辑函数将线性预测器转换到[0, 1]区间）、多项逻辑回归类`MNLogit`（用于两个以上的类别）以及用于泊松分布计数变量（正整数）的泊松回归类`Poisson`。

### 逻辑回归

作为如何使用statsmodels执行逻辑回归的示例，我们首先使用`sm.datasets.get_rdataset`函数加载一个经典数据集，该数据集包含鸢尾花样本的花萼和花瓣长度与宽度，以及花的物种分类。这里，我们选择对应于两个不同物种的数据子集，并创建一个逻辑模型，用于根据花瓣长度和宽度值预测物种类型。`info`方法总结了数据集中包含哪些变量。

```
In [90]: df = sm.datasets.get_rdataset("iris").data
In [91]: df.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 150 entries, 0 to 149
Data columns (total 5 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   Sepal.Length    150 non-null    float64
 1   Sepal.Width     150 non-null    float64
 2   Petal.Length    150 non-null    float64
 3   Petal.Width     150 non-null    float64
 4   Species         150 non-null    object 
dtypes: float64(4), object(1)
memory usage: 7.0+ KB
```

要查看`Species`列中存在多少种独特的物种类型，我们可以使用Pandas系列的`unique`方法，该方法在从DataFrame对象中提取列时返回。

```
In [92]: df.Species.unique()
Out[92]: array(['setosa', 'versicolor', 'virginica'], dtype=object)
```

此数据集包含三种不同类型的物种。为了获得一个可以用作逻辑回归中响应变量的二元变量，这里我们只关注*versicolor*和*virginica*这两个物种的数据。为方便起见，我们为对应于这些物种的数据子集创建一个新的数据框`df_subset`。

```
In [93]: df_subset = df[df.Species.isin(["versicolor", "virginica"])].copy()
```

> 逻辑回归属于可以视为广义线性模型的一类模型，其中逻辑变换作为连接函数，因此我们也可以使用`sm.GLM`或`smf.glm`。

要使用逻辑回归，以其他变量作为自变量来预测物种，我们首先需要创建一个对应于两个物种的二元变量。利用 Pandas series 对象的 map 方法，我们可以将两个物种名称映射为二元值 0 和 1。

```python
In [94]: df_subset.Species = df_subset.Species.map(
   ...:     {"versicolor": 1, "virginica": 0})
```

我们还需要将列名中包含句点字符的列重命名为 Python 中有效的符号名称（例如，将 "." 字符替换为 "_"），否则包含这些列名的 Patsy 公式会被错误解释。要重命名 DataFrame 对象中的列，我们可以使用 rename 方法，并将一个包含名称映射的字典作为 columns 参数传递。

```python
In [95]: df_subset.rename(columns={"Sepal.Length": "Sepal_Length",
   ...:                           "Sepal.Width": "Sepal_Width",
   ...:                           "Petal.Length": "Petal_Length",
   ...:                           "Petal.Width": "Petal_Width"}, inplace=True)
```

经过这些转换后，我们得到了一个适合进行逻辑回归分析的 DataFrame 实例。

```python
In [96]: df_subset.head(3)
Out[96]:
```

| | Sepal_Length | Sepal_Width | Petal_Length | Petal_Width | Species |
|---|---|---|---|---|---|
| 50 | 7.0 | 3.2 | 4.7 | 1.4 | 1 |
| 51 | 6.4 | 3.2 | 4.5 | 1.5 | 1 |
| 52 | 6.9 | 3.1 | 4.9 | 1.5 | 1 |

要创建一个逻辑模型，尝试用 `Petal_Length` 和 `Petal_Width` 作为自变量来解释 `Species` 变量的值，我们可以创建一个 `smf.logit` 类的实例，并使用 Patsy 公式 `"Species ~ Petal_Length + Petal_Width"`。

```python
In [97]: model = smf.logit("Species ~ Petal_Length + Petal_Width", data=df_subset)
```

像往常一样，我们需要调用生成的模型实例的 `fit` 方法，将模型拟合到提供的数据上。拟合是通过最大似然优化进行的。

```python
In [98]: result = model.fit()
Optimization terminated successfully.
         Current function value: 0.102818
         Iterations 10
```

与常规线性回归一样，我们可以通过打印 `result` 对象的 `summary` 方法产生的输出来获取模型拟合数据的摘要。我们可以看到拟合的模型参数及其 z 分数估计值和相应的 p 值，这可以帮助我们判断一个解释变量在模型中是否显著。

```python
In [99]: print(result.summary())
```

```
Logit Regression Results
==============================================================================
Dep. Variable:                 Species   No. Observations:                  100
Model:                          Logit   Df Residuals:                       97
Method:                           MLE   Df Model:                             2
Date:                Sun, 26 Apr 2015   Pseudo R-squ.:                  0.8517
Time:                        01:41:04   Log-Likelihood:                -10.282
converged:                       True   LL-Null:                       -69.315
LLR p-value:                 2.303e-26
==============================================================================
                 coef    std err          z      P>|z|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept     45.2723     13.612      3.326      0.001        18.594    71.951
Petal_Length   -5.7545      2.306     -2.496      0.013       -10.274    -1.235
Petal_Width   -10.4467      3.756     -2.782      0.005       -17.808    -3.086
==============================================================================
```

逻辑回归的 `result` 对象还提供了 `get_margeff` 方法，该方法返回一个实现了 `summary` 方法的对象，该方法输出模型中每个解释变量的边际效应信息。

```python
In [100]: print(result.get_margeff().summary())
```

```
Logit Marginal Effects
==============================================================================
Dep. Variable:                 Species
Method:                          dydx
At:                            overall
==============================================================================
                 dy/dx    std err          z      P>|z|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Petal_Length   -0.1736      0.052     -3.347      0.001        -0.275    -0.072
Petal_Width   -0.3151      0.068     -4.608      0.000        -0.449    -0.181
==============================================================================
```

当我们对模型拟合数据的结果满意时，我们可以，例如，用它来预测解释变量取新值时响应变量的值。为此，我们可以使用模型拟合产生的 `result` 对象中的 `predict` 方法，并且需要传递一个包含自变量新值的 DataFrame 对象。

```python
In [101]: df_new = pd.DataFrame({"Petal_Length": np.random.randn(20)*0.5 + 5,
     ...:                     "Petal_Width": np.random.randn(20)*0.5 + 1.7})
In [102]: df_new["P-Species"] = result.predict(df_new)
```

结果是一个数组，包含每个观测值对应于响应 $y = 1$ 的概率，通过将此概率与阈值 0.5 进行比较，我们可以生成响应变量二元值的预测。

## 第 14 章 ■ 统计建模

```python
In [103]: df_new["P-Species"].head(3)
Out[103]: 0    0.995472
          1    0.799899
          2    0.000033
          Name: P-Species, dtype: float64
In [104]: df_new["Species"] = (df_new["P-Species"] > 0.5).astype(int)
```

在由坐标 `Petal_Width` 和 `Petal_Length` 张成的平面中，定义将点分类为 $y=0$ 和 $y=1$ 之间边界的直线的截距和斜率，可以从拟合的模型参数计算得出。模型参数可以使用 `result` 对象的 `params` 属性获得。

```python
In [105]: params = result.params
   ...: alpha0 = -params['Intercept']/params['Petal_Width']
   ...: alpha1 = -params['Petal_Length']/params['Petal_Width']
```

最后，为了访问模型及其对新数据点的预测，我们绘制了拟合数据（方块）和预测数据（圆圈）的散点图，其中对应于物种 *virginica* 的数据用蓝色（深色）编码，物种 *versicolor* 用绿色（浅色）编码。结果如图 14-5 所示。

```python
In [106]: fig, ax = plt.subplots(1, 1, figsize=(8, 4))
   ...: # species virginica
   ...: ax.plot(df_subset[df_subset.Species == 0].Petal_Length.values,
   ...:         df_subset[df_subset.Species == 0].Petal_Width.values,
   ...:         's', label='virginica')
   ...: ax.plot(df_new[df_new.Species == 0].Petal_Length.values,
   ...:         df_new[df_new.Species == 0].Petal_Width.values, 'o',
   ...:         markersize=10, color="steelblue", label='virginica (pred.)')
   ...:
   ...: # species versicolor
   ...: ax.plot(df_subset[df_subset.Species == 1].Petal_Length.values,
   ...:         df_subset[df_subset.Species == 1].Petal_Width.values, 's',
   ...:         label='versicolor')
   ...: ax.plot(df_new[df_new.Species == 1].Petal_Length.values,
   ...:         df_new[df_new.Species == 1].Petal_Width.values, 'o',
   ...:         markersize=10, color="green", label='versicolor (pred.)')
   ...:
   ...: # boundary line
   ...: _x = np.array([4.0, 6.1])
   ...: ax.plot(_x, alpha0 + alpha1 * _x, 'k')
   ...: ax.set_xlabel('Petal length')
   ...: ax.set_ylabel('Petal width')
   ...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_367_0.png)

**图 14-5.** *使用 Logit 回归，以花瓣长度和宽度作为自变量对鸢尾花物种进行分类的结果*

### 泊松模型

离散回归的另一个例子是泊松模型，它可以描述一个过程，其中响应变量是多次尝试中的成功次数，且每次成功的概率都很低。泊松模型也是可以使用广义线性模型处理的模型的一个例子，使用自然对数作为连接函数。为了了解如何使用 statsmodels 库将数据拟合到泊松模型，让我们分析来自 R 数据集仓库的另一个有趣数据集。**discoveries** 数据集统计了 1860 年至 1959 年间重大发现的数量。由于数据的性质，可以合理地假设这些计数可能服从泊松分布。为了探索这个假设，让我们首先使用 `sm.datasets.get_rdataset` 函数加载数据集，并显示前几个值以了解数据格式。

```python
In [107]: dataset = sm.datasets.get_rdataset("discoveries")
In [108]: df = dataset.data.set_index("time").rename(
   ...:     columns={"value": "discoveries"})
In [109]: df.head(10).T
Out[109]:
```

| time | 1860 | 1861 | 1862 | 1863 | 1864 | 1865 | 1866 | 1867 | 1868 | 1869 |
|---|---|---|---|---|---|---|---|---|---|---|
| discoveries | 5 | 3 | 0 | 2 | 0 | 3 | 2 | 3 | 6 | 1 |

这里我们可以看到，数据集在 **discoveries** 序列中包含整数计数，并且该序列的前几年平均有几次重大发现。为了看看这是否是整个序列的典型数据，我们可以绘制每年发现数量的条形图，如图 14-6 所示。

```python
In [109]: fig, ax = plt.subplots(1, 1, figsize=(16, 4))
   ...: df.plot(kind='bar', ax=ax)
```

## 第14章 ■ 统计建模

![](img/c21a613daf57e966c53c70908dccca0c_368_0.png)

图14-6. 每年重大发现的数量

从图14-6来看，重大发现的数量随时间变化似乎相对稳定，尽管可能观察到轻微的下降趋势。尽管如此，最初关于发现数量可能服从泊松分布的假设看起来并非完全不合理。为了更系统地探索这一假设，我们可以将数据拟合到泊松过程，例如，使用`smf.poisson`类和Patsy公式`"discoveries ~ 1"`，这意味着我们仅用一个截距系数（泊松分布参数）来建模`discoveries`变量。

```python
In [110]: model = smf.poisson("discoveries ~ 1", data=df)
```

像往常一样，我们必须调用`fit`方法来执行模型对所提供数据的拟合。

```python
In [111]: result = model.fit()
Optimization terminated successfully.
         Current function value: 2.168457
         Iterations 7
```

结果对象的`summary`方法显示了模型拟合的摘要和若干拟合统计量。

```python
In [122]: print(result.summary())
                  Poisson Regression Results
==============================================================================
Dep. Variable:            discoveries   No. Observations:                  100
Model:                        Poisson   Df Residuals:                       99
Method:                           MLE   Df Model:                             0
Date:                Sun, 26 Apr 2015   Pseudo R-squ.:                  0.000
Time:                        14:51:41   Log-Likelihood:                -216.85
converged:                       True   LL-Null:                       -216.85
LLR p-value:                       nan
==============================================================================
                 coef    std err          z      P>|z|      [95.0% Conf. Int.]
------------------------------------------------------------------------------
Intercept      1.3114      0.057     19.920      0.000         1.020     1.243
==============================================================================
```

模型参数可通过结果对象的`params`属性获得，它们通过指数函数（连接函数的逆）与泊松分布的λ参数相关联。

```python
In [123]: lmbda = np.exp(result.params)
```

一旦我们有了泊松分布的估计λ参数，我们就可以，例如，将观测计数值的直方图与理论计数进行比较，后者可以从SciPy `stats`库中的泊松分布随机变量获得。

```python
In [124]: X = stats.poisson(lmbda)
```

除了拟合参数，我们还可以使用`conf_int`方法获得参数的估计置信区间。

```python
In [125]: result.conf_int()
Out[125]:
```

| | 0 | 1 |
|---|---|---|
| Intercept | 1.020084 | 1.242721 |

为了评估数据对泊松分布的拟合程度，我们还为模型参数的置信区间的下限和上限创建了随机变量。

```python
In [126]: X_ci_l = stats.poisson(np.exp(result.conf_int().values)[0, 0])
In [127]: X_ci_u = stats.poisson(np.exp(result.conf_int().values)[0, 1])
```

最后，我们将观测计数的直方图与对应于拟合模型参数及其置信区间的泊松分布的理论概率质量函数一起绘制出来。结果如图14-7所示。

```python
In [128]: v, k = np.histogram(df.values, bins=12, range=(0, 12), density=True)
In [129]: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
...: ax.bar(k[:-1], v, color="steelblue", align='center',
...:         label='Discoveries per year')
...: ax.bar(k-0.125, X_ci_l.pmf(k), color="red", alpha=0.5, align='center',
...:         width=0.25, label='Poisson fit (CI, lower)')
...: ax.bar(k, X.pmf(k), color="green", align='center', width=0.5,
...:         label='Poisson fit')
...: ax.bar(k+0.125, X_ci_u.pmf(k), color="red", alpha=0.5, align='center',
...:         width=0.25, label='Poisson fit (CI, upper)')
...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_369_0.png)

图14-7所示的结果表明，泊松过程并不能很好地描述重大发现的数据集，因为泊松概率质量函数与观测计数之间的吻合度存在显著偏差。因此，必须拒绝每年重大发现数量是泊松过程的假设。模型无法拟合给定数据集是统计建模过程中的一个自然部分。尽管数据集结果证明不服从泊松分布（可能是因为拥有大量和少量重大发现的年份往往聚集在一起），但通过将其建模为泊松过程的失败尝试，我们仍然获得了洞察力。时间序列分析，如下一节所讨论的，可能是一个更好的方法，因为任何给定年份的发现数量与其近期历史之间存在相关性。

## 时间序列

时间序列分析是统计建模中的一个重要领域，涉及分析和预测作为时间函数观测到的数据的未来值。时间序列建模在几个方面与常规回归模型不同。也许最重要的是，观测的时间序列通常不能被视为来自总体的一系列独立随机样本。相反，在时间上接近的观测之间通常存在相关性成分。此外，时间序列模型中的自变量是同一序列的过去观测值，而不是一组不同的因素。例如，虽然常规回归可以将产品的需求描述为其价格的函数，但在时间序列模型中，通常尝试从过去的观测值预测未来的值。当所考虑的时间序列中存在自相关性（例如趋势）时，这是一种合理的方法（例如，每日或每周周期、稳步增长的趋势或其值变化的惯性）。时间序列的例子包括股票价格、天气和气候观测以及自然界和经济学中的许多其他时间过程。

时间序列的一种统计模型类型是自回归（AR）模型，其中未来值线性依赖于$p$个先前的值：$Y_t = \beta_0 + \sum_{n=1}^{p} \beta_n Y_{t-n} + \varepsilon_t$，其中$\beta_0$是常数，$\beta_n, 1 \le n \le N$是定义AR模型的系数。误差$\varepsilon_t$被假设为没有自相关的白噪声。在此模型内，时间序列中的所有自相关性都应通过对$p$个先前值的线性依赖来捕获。仅线性依赖于一个先前值（在适当的时间单位内）的时间序列可以用$p=1$的AR过程完全建模，记为AR(1)，而线性依赖于两个先前值的时间序列可以用AR(2)过程建模，依此类推。AR模型是ARMA模型的一个特例，ARMA模型是一个更通用的模型，还包括序列的$q$个先前残差的移动平均（MA）：$Y_t = \beta_0 + \sum_{n=1}^{p} \beta_n Y_{t-n} + \sum_{n=1}^{q} \theta_n \varepsilon_{t-n} + \varepsilon_t$，其中模型参数$\theta_n$是移动平均的权重因子。这个模型被称为ARMA模型，记为ARMA($p, q$)，其中$p$是自回归项的数量，$q$是移动平均项的数量。存在许多其他时间序列模型，但AR和ARMA捕捉了许多时间序列应用的基本思想。

`statsmodels`库有一个专门用于时间序列分析的子模块：`statsmodels.tsa`，它实现了几种标准的时间序列分析模型以及用于探索时间序列数据特性的图形和统计分析工具。例如，让我们重新审视第12章中使用的室外温度测量时间序列，并假设我们希望使用AR模型基于先前的观测值预测未来几天的每小时温度。具体来说，让我们取三月份测量的温度，并预测四月前三天的每小时温度。首先，我们将数据集加载到Pandas DataFrame对象中。

```python
In [130]: df = pd.read_csv("temperature_outdoor_2014.tsv", header=None,
     ...:                 delimiter="\t", names=["time", "temp"])
     ...: df.time = pd.to_datetime(df.time, unit="s")
     ...: df = df.set_index("time").resample("H").mean()
```

为方便起见，我们提取三月和四月的观测数据，并分别存储在新的DataFrame对象`df_march`和`df_april`中。

```
In [121]: df_march = df[df.index.month == 3]
In [122]: df_april = df[df.index.month == 4]
```

在此，我们尝试使用AR模型对温度观测的时间序列进行建模，其适用性的一个重要条件是应用于平稳过程，该过程除了模型项所解释的之外，不存在自相关或趋势。`smg.tsa`模块中的`plot_acf`函数是可视化时间序列中自相关性的有用图形工具。它接受一个时间序列观测数组，并绘制自相关性与x轴上递增时间延迟的关系图。可选的`lags`参数可用于确定图中包含多少个时间步长，这对于长时间序列以及我们只想查看有限时间步长的自相关性时非常有用。以下代码使用`plot_acf`函数生成并绘制了温度观测值以及一阶、二阶和三阶差分的自相关函数；生成的图形如图14-8所示。

```
In [123]: fig, axes = plt.subplots(1, 4, figsize=(12, 3))
    ...: smg.tsa.plot_acf(df_march.temp, lags=72, ax=axes[0])
    ...: smg.tsa.plot_acf(df_march.temp.diff().dropna(), lags=72, ax=axes[1])
    ...: smg.tsa.plot_acf(df_march.temp.diff().diff().dropna(),
    ...:                  lags=72, ax=axes[2])
    ...: smg.tsa.plot_acf(df_march.temp.diff().diff().diff().dropna(),
    ...:                  lags=72, ax=axes[3])
```

![](img/c21a613daf57e966c53c70908dccca0c_371_0.png)

我们可以从图14-8最左侧的图中看到时间序列连续值之间存在明显的相关性。但随着阶数的增加，对时间序列进行差分显著降低了自相关性。这表明，虽然每个连续的温度观测值与其前一个值高度相关，但连续观测值之间更高阶*变化*的相关性则没有那么强。对时间序列取差分通常是去除趋势和消除相关性的有用方法。取差分减弱了结构性自相关，这表明足够高阶的AR模型可能能够对该时间序列进行建模。

为了为所考虑的时间序列创建AR模型，我们可以使用`statsmodels.tsa.ar_model`子模块中的`AutoReg`类。例如，它可以使用由`DatetimeIndex`或`PeriodIndex`索引的Pandas序列进行初始化（有关向此类传递时间序列数据的替代方式，请参阅`AutoReg`的文档字符串）。

```
In [124]: from statsmodels.tsa import ar_model
    ...: model = ar_model.AutoReg(df_march.temp, lags=72)
```

我们需要提供AR模型的阶数，这可以通过`AutoReg`类构造函数的`lags`关键字参数来设置。这里，由于我们在图14-8中看到滞后24个周期（24小时）存在强自相关性，因此我们必须至少在模型中包含前24个项。为了安全起见，并且由于我们旨在预测三天（即72小时）的温度，让我们将AR模型的阶数也设置为对应72小时。我们调用模型类中的`fit`方法将模型拟合到数据。

```
In [125]: result = model.fit()
```

AR过程适用的一个重要条件是序列的残差是平稳的（没有剩余的自相关性和趋势）。Durbin-Watson统计检验可用于检验时间序列的平稳性。它返回一个介于0和4之间的值，接近2的值对应于没有剩余自相关性的时间序列。

```
In [126]: sm.stats.durbin_watson(result.resid)
Out[126]: 1.9985623006352975
```

我们也可以使用`plot_acf`函数绘制残差的自相关函数图，并验证不存在显著的自相关性（见图14-9）。

```
In [127]: fig, ax = plt.subplots(1, 1, figsize=(8, 3))
     ...: smg.tsa.plot_acf(result.resid, lags=72, ax=ax)
```

![](img/c21a613daf57e966c53c70908dccca0c_372_0.png)

图14-9. 温度观测值AR(72)模型残差的自相关图

Durbin-Watson统计量接近2以及图14-9中自相关性的缺失表明，当前模型成功解释了拟合数据。我们现在可以使用模型拟合方法返回的结果对象中的`predict`方法来预测未来日期的温度。

```
In [128]: temp_3d_forecast = result.predict("2014-04-01", "2014-04-4")
```

接下来，我们将预测值（绿色）与前三天的温度观测值（蓝色）和实际结果（橙色）一起绘制，结果如图14-10所示。

```
In [129]: fig, ax = plt.subplots(1, 1, figsize=(12, 4))
     ...: ax.plot(df_march.index.values[-72:], df_march.temp.values[-72:],
     ...:         label="train data")
     ...: ax.plot(df_april.index.values[:72], df_april.temp.values[:72],
     ...:           label="actual outcome")
     ...: ax.plot(pd.date_range("2014-04-01", "2014-04-4", freq="H").values,
     ...:         temp_3d_forecast, label="predicted outcome")
     ...:
     ...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_373_0.png)

图14-10显示预测温度与实际结果相当吻合。然而，情况并非总是如此，因为温度不能仅基于先前的观测值进行预测。尽管如此，在稳定的天气系统内，考虑到每日变化和其他稳定趋势，一天的小时温度可以用AR模型准确预测。

除了基本的AR模型，statsmodels还提供了ARMA（自回归移动平均）和ARIMA（自回归积分移动平均）模型。这些模型的使用模式与我们在此使用的AR模型相似，但在细节上存在一些差异。有关更多信息，请参阅`statsmodels.tsa.arima.model.ARIMA`类的文档字符串和statsmodels官方文档。

## 总结

本章简要概述了统计建模，并介绍了statsmodels库的基本统计建模功能以及使用Patsy公式进行模型规范。统计建模是一个广泛的领域，本章我们仅触及了statsmodels库所能实现功能的皮毛。我们首先介绍了如何使用Patsy公式语言规范统计模型，该语言在“线性回归”部分用于响应变量为连续（普通线性回归）和离散（逻辑回归和名义回归）的情况。在介绍线性回归之后，我们简要探讨了时间序列分析，由于时间序列中自然出现的连续观测值之间的相关性，它需要与线性回归略有不同的方法。在这次介绍中，我们没有涉及统计建模的许多方面。然而，我们在此介绍的线性回归和时间序列建模的基础知识应为进一步探索提供背景。第15章将继续讨论机器学习，这是一个在动机和方法上与统计建模密切相关的主题。

## 延伸阅读

G. James的《统计学习导论》（Springer-Verlag，2013年）对统计建模进行了优秀而全面的介绍，该书也可在[https://statlearning.com](https://statlearning.com)获取；M. Kuhn的《应用预测建模》（Springer，2013年）也提供了很好的介绍。R. J. Hyndman的《预测：原理与实践》（OTexts，2013年）提供了易于理解的时间序列分析导论，该书也可在[www.otexts.org/fpp](http://www.otexts.org/fpp)免费在线获取。

## 第15章

## 机器学习

本章探讨机器学习。该主题与我们在第14章讨论的统计建模密切相关，因为两者都使用数据来描述和预测不确定或未知过程的结果。统计建模所采用的方法强调通过设计描述底层过程行为的模型，并将模型参数拟合到观测数据，来理解数据是如何生成的。如果模型能很好地拟合数据并满足相关的模型假设，那么可以认为该模型对过程给出了整体描述。例如，这样的模型可以用于计算具有已知分布的统计量并评估统计检验。然而，如果数据过于复杂，无法用现有的统计模型来解释，这种方法就达到了其极限。另一方面，在机器学习中，生成数据的过程及其潜在模型并非核心。相反，观测数据和解释变量是机器学习应用的基本出发点。给定数据，机器学习方法可用于发现数据中的模式和结构，这些模式和结构可用于预测新观测的结果。因此，机器学习并不提供对数据如何生成的理解。由于对数据的分布和统计特性做出的假设较少，我们通常无法计算统计量或对特定观测的显著性进行统计检验。相反，机器学习非常强调预测新观测的准确性。

尽管统计建模和机器学习在基本方法上存在显著差异，但许多数学方法密切相关，有时甚至相同。本章承认第14章统计建模中使用的几种方法，但它们是以不同的心态和略有不同的目标来使用的。

本章介绍基本的机器学习方法，并概述如何在Python中使用这些方法。重点是在许多科学和技术计算领域具有广泛应用的机器学习方法。Python最著名且最全面的机器学习库是scikit-learn。然而，还有几个替代和互补的库：TensorFlow、Keras和PyTorch，仅举几例。本章专门使用scikit-learn库，它实现了最常见的机器学习算法。然而，鼓励对机器学习感兴趣的读者探索提到的其他库。

**scikit-learn** scikit-learn库包含一系列全面的机器学习相关算法，包括回归、分类、降维和聚类。有关该项目及其文档的更多信息，请参阅其网页 http://scikit-learn.org。在撰写本文时，scikit-learn的最新版本是1.3.0。

## 导入模块

本章使用scikit-learn库，它提供了sklearn Python模块。使用sklearn模块时，我们采用与SciPy库相同的导入策略，从库中显式导入模块。让我们从sklearn库中使用以下模块。

```
In [1]: from sklearn import datasets
In [2]: from sklearn import model_selection
In [3]: from sklearn import linear_model
In [4]: from sklearn import metrics
In [5]: from sklearn import tree
In [6]: from sklearn import neighbors
In [7]: from sklearn import svm
In [8]: from sklearn import ensemble
In [9]: from sklearn import cluster
```

对于绘图和基本数值计算，我们还需要Matplotlib和NumPy库，我们以通常的方式导入它们。

```
In [10]: import matplotlib.pyplot as plt
In [11]: import numpy as np
```

我们还使用Seaborn库进行图形和图表样式设置。

```
In [12]: import seaborn as sns
```

## 机器学习简要回顾

机器学习是计算机科学人工智能领域的一个主题。机器学习可以包括所有将训练数据输入计算机程序使其能够执行给定任务的应用。这是一个非常宽泛的定义，但机器学习通常与一组更具体的技术和方法相关联。在这里，我们采取实用的方法，通过示例探讨机器学习中的几种基本方法和关键概念。让我们从术语和核心概念的简要介绍开始。

在机器学习中，将模型或算法拟合到观测数据的过程称为*训练*。机器学习应用可以大致分为两种类型：*监督*学习和*无监督*学习，它们的区别在于应用所训练的数据类型。在*监督学习*中，数据包括特征变量和已知的响应变量。特征变量和响应变量都可以是连续的或离散的。准备此类数据通常需要人工努力，有时甚至需要专家领域知识。因此，应用是使用手工制作的数据进行训练的，因此训练可以被视为监督机器学习。应用示例包括回归（预测连续响应变量）和分类（预测离散响应变量），其中响应变量的值对于训练数据集是已知的，但对于新样本则未知。

相比之下，*无监督学习*对应于机器学习应用使用未标记或未以其他方式手工准备的原始数据进行训练的情况。无监督学习的一个例子是将数据聚类成组，或者换句话说，将数据分组到最初未知的类别中。与监督分类不同，无监督学习的典型情况是最终类别事先未知，因此训练数据无法相应地标记。也可能是数据的手动标记很困难或成本很高，例如，因为样本数量太大。无监督机器学习比监督机器学习更复杂，其用途也更有限，因此在可能的情况下应优先选择监督学习。然而，当创建标记的训练数据集不可能或不切实际时，无监督机器学习可能是一个强大的工具。

当然，机器学习的复杂性远不止前文概述的基本问题类型所暗示的那样。但这些概念是许多机器学习应用中反复出现的主题。本章将介绍一些基本的机器学习技术，展示几个核心概念。首先，让我们回顾一些常见的机器学习术语。

- *交叉验证*是将可用数据划分为*训练数据*和*测试数据*（也称为*验证数据*），其中仅使用训练数据来训练机器学习模型，而测试数据允许在先前未见过的数据上测试训练好的应用。其目的是衡量模型预测新观测的准确性，并限制过拟合问题。有几种方法可以将数据划分为训练和测试数据集。例如，一种极端的方法是测试所有可能的数据划分方式（*穷举交叉验证*），并使用聚合结果（例如，平均值或最小值，取决于情况）。然而，对于大型数据集，可能的训练和测试数据组合数量变得极其庞大，使得穷举交叉验证不切实际。另一种极端是使用除一个样本外的所有样本作为训练集，剩余样本作为测试集（*留一交叉验证*），并对从可用数据中选择一个样本的所有组合重复训练-测试循环。这种方法的一个变体是将可用数据划分为*k*组，并对*k*组数据集执行留一交叉验证。这种方法被称为*k折交叉验证*，是一种在实践中常用的技术。在scikit-learn库中，`sklearn.model_selection`模块包含用于处理交叉验证的函数。

- *特征提取*是机器学习问题预处理阶段的重要一步。它涉及创建合适的特征变量和相应的特征矩阵，这些矩阵可以传递给scikit-learn库中实现的众多机器学习算法之一。scikit-learn的`sklearn.feature_extraction`模块在许多机器学习应用中扮演着与Patsy公式库在统计建模中相似的角色，特别是对于基于文本和图像的机器学习问题。使用`sklearn.feature_extraction`模块中的方法，我们可以从各种数据源自动组装特征矩阵（设计矩阵）。

- *降维*和*特征选择*是机器学习应用中常用的技术，其中解释变量（特征）数量很多，其中许多可能对应用的预测能力贡献不大。为了降低模型的复杂性，通常需要消除不太有用的特征，从而降低问题的维度。当特征数量与观测数量相当或更大时，这一点尤为重要。scikit-learn的`sklearn.decomposition`和`sklearn.feature_selection`模块包含用于降低机器学习问题维度的函数：例如，主成分分析（PCA）是一种流行的降维技术，它通过对特征矩阵进行奇异值分解，并仅保留对应于最重要奇异向量的维度来工作。

以下各节将介绍如何使用scikit-learn，利用前文讨论的技术来解决机器学习问题的示例。在这里，我们使用生成的数据和内置数据集。与statsmodels库类似，scikit-learn附带了几个内置数据集供探索。

`sklearn` 中的 `datasets` 模块提供了三组函数，用于加载内置数据集（使用 `load_` 前缀；例如 `load_wine`）、获取外部数据集（使用 `fetch_` 前缀；例如 `fetch_california_housing`）以及从随机数生成数据集（使用 `make_` 前缀；例如 `make_regression`）。

### 回归

回归是机器学习和统计建模的核心，如第 14 章所述。在机器学习中，我们主要关注的不是回归模型对数据的拟合程度，而是它对新观测值的预测能力。例如，假设我们有大量的特征和较少的观测值。在这种情况下，我们通常可以将回归模型完美地拟合到数据上，但这对预测新值并无益处。这就是过拟合的一个例子：数据与回归模型之间的残差小，并不能保证模型能够准确预测未来的观测值。在机器学习中，处理这个问题的一个常见方法是将可用数据划分为训练集和测试集，以验证回归结果在未见过的数据上的表现。

为了了解如何拟合训练集并在测试集上验证结果，考虑一个具有 50 个样本和 50 个特征的回归问题，其中只有 10 个特征是信息性的（与响应变量线性相关）。这模拟了我们有 50 个已知特征，但结果发现只有其中 10 个特征对回归模型的预测能力有贡献的场景。`sklearn.datasets` 模块中的 `make_regression` 函数可以生成此类数据。

```
In [13]: X_all, y_all = datasets.make_regression(
   ...:     n_samples=50, n_features=50, n_informative=10)
```

结果是两个数组 `X_all` 和 `y_all`，形状分别为 `(50, 50)` 和 `(50,)`，对应于一个具有 50 个样本和 50 个特征的回归问题的设计矩阵。我们不是在整个数据集上执行回归（由于观测值数量少，会得到完美的拟合），而是使用 `sklearn.model_selection` 模块中的 `train_test_split` 函数将数据集分成两个大小相等的数据集。结果是训练集 `X_train`、`y_train` 和测试集 `X_test`、`y_test`。

```
In [14]: X_train, X_test, y_train, y_test = \
   ...:     model_selection.train_test_split(X_all, y_all, train_size=0.5)
```

在 scikit-learn 中，可以使用 `sklearn.linear_model` 模块中的 `LinearRegression` 类进行普通线性回归，这与 `statsmodels` 库中的 `statsmodels.api.OLS` 类似。要执行回归，我们首先创建一个 `LinearRegression` 实例。

```
In [15]: model = linear_model.LinearRegression()
```

要将模型拟合到数据，我们必须调用 `fit` 方法，该方法将特征矩阵和响应变量向量作为第一和第二个参数。

```
In [16]: model.fit(X_train, y_train)
Out[16]: LinearRegression(copy_X=True, fit_intercept=True, n_jobs=1,
                       normalize=False)
```

请注意，与 `statsmodels` 中的 `OLS` 类相比，特征矩阵和响应变量向量的顺序是相反的，并且在 `statsmodels` 中，数据是在创建类实例时指定的，而不是在调用 `fit` 方法时指定的。此外，在 scikit-learn 中，调用 `fit` 方法不会返回一个新的结果对象；相反，结果直接存储在模型实例中。这些细微的差异在交替使用 statsmodels 和 scikit-learn 模块时会带来一些不便，值得注意。¹

由于回归问题有 50 个特征，而我们只用 25 个样本训练了模型，我们可以预期会出现完全过拟合，从而完美地拟合数据。这可以通过计算模型与数据之间的误差平方和（SSE）来量化。为了评估给定特征集的模型，我们可以使用 `predict` 方法计算残差和 SSE。

```
In [17]: def sse(resid):
    ...:     return np.sum(resid**2)
In [18]: resid_train = y_train - model.predict(X_train)
    ...: sse_train = sse(resid_train)
    ...: sse_train
Out[18]: 8.1172209425431673e-25
```

正如预期的那样，由于特征数量是数据点的两倍，允许了过拟合，训练集的残差基本上都是零。然而，这个过拟合的模型根本不适合预测未见过的数据。这可以通过计算测试集的 SSE 来验证。

```
In [19]: resid_test = y_test - model.predict(X_test)
    ...: sse_test = sse(resid_test)
    ...: sse_test
Out[19]: 213555.61203039082
```

结果是一个非常大的 SSE 值，表明模型对新观测值的预测能力很差。另一种衡量模型对数据集拟合程度的方法是 R 平方分数（见第 14 章），我们可以使用 `score` 方法计算。它接受特征矩阵和响应变量向量作为参数并计算分数。正如预期的那样，我们得到训练集的 R 平方分数为 1.0，但对于测试集，我们得到一个很低的分数。

```
In [20]: model.score(X_train, y_train)
Out[20]: 1.0
In [21]: model.score(X_test, y_test)
Out[21]: 0.31407400675201746
```

训练集和测试集分数之间的巨大差异表明模型过拟合了。

最后，我们也可以采用图形化方法，绘制训练集和测试集的残差，并直观地检查系数和残差的值。从 `LinearRegression` 对象中，我们可以使用 `coef_` 属性提取拟合的参数。为了简化训练和测试残差以及模型参数的重复绘图，我们首先创建一个 `plot_residuals_and_coeff` 函数来绘制这些量。然后，我们使用在训练集和测试集上分别训练和测试的普通线性回归模型的结果调用该函数。结果如图 15-1 所示，对于每个样本，测试集和训练集的残差大小存在显著差异。

> ¹ 在实践中，同时使用 statsmodels 和 scikit-learn 是很常见的，因为它们在许多方面是互补的。然而，本章仅关注 scikit-learn。

第 15 章 ■ 机器学习

```
In [22]: def plot_residuals_and_coeff(resid_train, resid_test, coeff):
    ...:     fig, axes = plt.subplots(1, 3, figsize=(12, 3))
    ...:     axes[0].bar(np.arange(len(resid_train)), resid_train)
    ...:     axes[0].set_xlabel("sample number")
    ...:     axes[0].set_ylabel("residual")
    ...:     axes[0].set_title("training data")
    ...:     axes[1].bar(np.arange(len(resid_test)), resid_test)
    ...:     axes[1].set_xlabel("sample number")
    ...:     axes[1].set_ylabel("residual")
    ...:     axes[1].set_title("testing data")
    ...:     axes[2].bar(np.arange(len(coeff)), coeff)
    ...:     axes[2].set_xlabel("coefficient number")
    ...:     axes[2].set_ylabel("coefficient")
    ...:     fig.tight_layout()
    ...:     return fig, axes

In [23]: fig, ax = plot_residuals_and_coeff(resid_train, resid_test, model.coef_)
```

![](img/c21a613daf57e966c53c70908dccca0c_380_0.png)

**图 15-1.** *普通线性回归模型与训练数据之间的残差（左）、模型与测试数据之间的残差（中），以及 50 个特征的系数值（右）*

本例中的过拟合发生是因为我们的样本太少，一个解决方案可能是收集更多样本，直到过拟合不再是问题。然而，这可能并不总是可行的，因为收集观测值可能成本高昂，并且在某些应用中，我们可能拥有非常多的特征。对于这种情况，我们希望能够以一种尽可能避免过拟合（以不完美拟合训练数据为代价）的方式来拟合回归问题，以便模型能够对新的观测值给出有意义的预测。

*正则化回归*是解决这个问题的一种可能方案。下面将介绍正则化回归的几种变体。在普通线性回归中，模型参数的选择是为了最小化残差平方和。将其视为一个优化问题，目标函数是 $\min_{\beta} \| X\beta - y \|_2^2$，其中 $X$ 是特征矩阵，$y$ 是响应变量，$\beta$ 是模型参数向量，$\| \cdot \|_2$ 表示 L2 范数。在*正则化回归*中，我们在最小化问题的目标函数中添加一个*惩罚项*。不同类型的惩罚项对原始回归问题施加不同类型的正则化。两种流行的正则化是通过将参数向量的 L1 或 L2 范数添加到最小化目标函数中得到的：$\min_{\beta} \{\| X\beta - y \|_2^2 + \alpha \| \beta \|_1\}$ 和 $\min_{\beta} \{\| X\beta - y \|_2^2 + \alpha \| \beta \|_2^2\}$。这些分别被称为 LASSO 回归和岭回归。这里，$\alpha$ 是一个自由参数，决定了正则化的强度。添加 L2 范数 $\| \beta \|_2^2$ 倾向于选择系数较小的模型参数向量，而添加 L1 范数 $\| \beta \|_1$ 则倾向于选择非零元素尽可能少的模型参数向量。哪种类型的正则化更合适取决于手头的问题：当我们希望尽可能消除特征时，可以使用 L1 正则化的 LASSO 回归；当我们想限制模型系数的大小时，可以使用 L2 正则化的岭回归。

## 第15章 ■ 机器学习

使用scikit-learn，我们可以通过`sklearn.linear_model`模块中的`Ridge`类执行岭回归。该类的用法与前文使用的`LinearRegression`类几乎相同，但在初始化类时，我们也可以将决定正则化强度的$\alpha$参数值作为参数传入。这里，我们选择$\alpha = 2.5$。本章稍后将介绍一种更系统化的选择$\alpha$的方法。

```
In [24]: model = linear_model.Ridge(alpha=2.5)
```

为了将回归模型拟合到数据，我们再次使用`fit`方法，将训练特征矩阵和响应变量作为参数传入。

```
In [25]: model.fit(X_train, y_train)
Out[25]: Ridge(alpha=2.5, copy_X=True, fit_intercept=True, max_iter=None,
            normalize=False, solver='auto', tol=0.001)
```

一旦模型拟合到训练数据，我们就可以计算训练集和测试集的模型预测值，并计算相应的SSE值。

```
In [26]: resid_train = y_train - model.predict(X_train)
   ...: sse_train = sse(resid_train)
   ...: sse_train
Out[26]: 178.50695164950841
In [27]: resid_test = y_test - model.predict(X_test)
   ...: sse_test = sse(resid_test)
   ...: sse_test
Out[27]: 212737.00160105844
```

我们注意到，训练数据的SSE不再接近于零，但测试数据的SSE略有下降。为了与普通回归进行比较，我们还使用前文定义的`plot_residuals_and_coeff`函数绘制了训练和测试残差以及模型参数。结果如图15-2所示。

```
In [28]: fig, ax = plot_residuals_and_coeff(resid_train, resid_test, model.coef_)
```

![](img/c21a613daf57e966c53c70908dccca0c_381_0.png)

类似地，我们可以使用`sklearn.linear_model`模块中的`Lasso`类执行L1正则化的LASSO回归。它在初始化类实例时也接受$\alpha$参数值作为参数。这里，我们选择$\alpha = 1.0$，并以与前面描述的相同方式对训练数据进行模型拟合，并计算训练和测试数据的SSE。

```
In [29]: model = linear_model.Lasso(alpha=1.0)
In [30]: model.fit(X_train, y_train)
Out[30]: Lasso(alpha=1.0, copy_X=True, fit_intercept=True, max_iter=1000,
               normalize=False, positive=False, precompute=False,
               random_state=None, selection='cyclic', tol=0.0001,
               warm_start=False)
In [31]: resid_train = y_train - model.predict(X_train)
   ...: sse_train = sse(resid_train)
   ...: sse_train
Out[31]: 309.74971389531891
In [32]: resid_test = y_test - model.predict(X_test)
   ...: sse_test = sse(resid_test)
   ...: sse_test
Out[32]: 1489.1176065002333
```

这里，我们注意到，虽然训练数据的SSE相比普通回归有所增加，但测试数据的SSE显著下降。因此，通过牺牲回归模型对训练数据的拟合程度，我们获得了一个在预测测试数据集能力上显著提升的模型。为了与之前的方法进行比较，我们再次使用`plot_residuals_and_coeff`函数绘制残差和模型参数。结果如图15-3所示。在该图的最右侧面板中，我们看到系数分布与图15-1和图15-2所示的显著不同，并且LASSO回归产生的系数向量大部分为零。这对于当前数据是一个合适的方法，因为在开始生成数据集时，我们选择了50个特征，其中只有10个是有信息量的。如果我们怀疑可能有许多特征对回归模型贡献不大，那么使用LASSO回归的L1正则化可能是一个值得尝试的好方法。

```
In [33]: fig, ax = plot_residuals_and_coeff(resid_train, resid_test, model.coef_)
```

![](img/c21a613daf57e966c53c70908dccca0c_382_0.png)

在前面两个使用岭回归和LASSO回归的例子中，所使用的α值是任意选择的。最合适的α值取决于具体问题，对于每个新问题，我们都需要通过试错法找到合适的值。scikit-learn库提供了辅助此过程的方法。但在我们探索这些方法之前，先看看对于一个特定问题，回归模型参数以及训练和测试数据集的SSE如何依赖于α值，这很有启发性。这里，我们专注于LASSO回归，因为它在当前问题上表现良好，我们使用不同的正则化强度参数α值反复求解相同的问题，同时将系数值和SSE值存储在NumPy数组中。

首先，创建所需的NumPy数组。我们使用`np.logspace`创建一个跨越几个数量级的$\alpha$值范围。

```
In [34]: alphas = np.logspace(-4, 2, 100)
In [35]: coeffs = np.zeros((len(alphas), X_train.shape[1]))
In [36]: sse_train = np.zeros_like(alphas)
In [37]: sse_test = np.zeros_like(alphas)
```

接下来，我们遍历$\alpha$值，并对每个值执行LASSO回归。

```
In [38]: for n, alpha in enumerate(alphas):
   ...:     model = linear_model.Lasso(alpha=alpha)
   ...:     model.fit(X_train, y_train)
   ...:     coeffs[n, :] = model.coef_
   ...:     sse_train[n] = sse(y_train - model.predict(X_train))
   ...:     sse_test[n] = sse(y_test - model.predict(X_test))
```

最后，我们使用Matplotlib绘制系数以及训练和测试数据集的SSE。结果如图15-4所示。我们可以从该图的左侧面板看到，对于非常小的$\alpha$值，许多系数是非零的。这对应于过拟合区域。我们还可以看到，当$\alpha$增加到某个阈值以上时，许多系数降为零，只有少数系数保持非零。在图的右侧面板中，我们看到虽然训练集的SSE随着$\alpha$的增加而稳步上升，但测试数据集的SSE也急剧下降。这是LASSO回归所追求的效果。然而，对于过大的$\alpha$值，所有系数都收敛到零，训练和测试数据集的SSE都变得很大。因此，存在一个最优的$\alpha$区域，可以防止过拟合并提高模型预测未见数据的能力。虽然这些观察结果并非普遍成立，但对于许多问题可以看到类似的模式。

```
In [39]: fig, axes = plt.subplots(1, 2, figsize=(12, 4), sharex=True)
   ...: for n in range(coeffs.shape[1]):
   ...:     axes[0].plot(np.log10(alphas), coeffs[:, n], color='k', lw=0.5)
   ...:
   ...: axes[1].semilogy(np.log10(alphas), sse_train, label="train")
   ...: axes[1].semilogy(np.log10(alphas), sse_test, label="test")
   ...: axes[1].legend(loc=0)
   ...:
   ...: axes[0].set_xlabel(r"${\log_{10}}\alpha$", fontsize=18)
   ...: axes[0].set_ylabel(r"coefficients", fontsize=18)
   ...: axes[1].set_xlabel(r"${\log_{10}}\alpha$", fontsize=18)
   ...: axes[1].set_ylabel(r"sse", fontsize=18)
```

![](img/c21a613daf57e966c53c70908dccca0c_384_0.png)

使用多个α值测试正则化回归可以自动进行，例如，使用RidgeCV和LassoCV类。这些岭回归和LASSO回归变体内部使用交叉验证方法搜索最优的α。默认情况下，使用k折交叉验证，其中k=3，尽管这可以通过这些类的cv参数进行更改。由于内置了交叉验证，我们不需要像之前那样显式地将数据集划分为训练集和测试集。

要使用自动选择α的LASSO方法，我们创建一个LassoCV实例并调用其fit方法。

```
In [40]: model = linear_model.LassoCV()
In [41]: model.fit(X_all, y_all)
Out[41]: LassoCV(alphas=None, copy_X=True, cv=None, eps=0.001, fit_intercept=True,
                max_iter=1000, n_alphas=100, n_jobs=1, normalize=False,
                positive=False, precompute='auto', random_state=None,
                selection='cyclic', tol=0.0001, verbose=False)
```

通过交叉验证搜索选择的正则化强度参数α的值可以通过alpha_属性访问。

```
In [42]: model.alpha_
Out[42]: 0.13118477495069433
```

建议的α值与我们从图15-4中可能猜测的值相当吻合。为了与之前的方法进行比较，我们还计算了训练和测试数据集的SSE（尽管在调用LassoCV.fit时两者都用于训练），并将SSE值与模型参数一起绘图，如图15-5所示。使用交叉验证的LASSO方法获得了一个模型，该模型对训练和测试数据集的预测都具有相对较高的准确性，并且尽管样本数量相对于特征数量较少，我们不再那么容易遭受过拟合问题。²

```
In [43]: resid_train = y_train - model.predict(X_train)
   ...: sse_train = sse(resid_train)
   ...: sse_train
```

² 然而，请注意，在看到应用程序在新观测值上的表现之前，我们永远无法确定机器学习应用程序不会遭受过拟合，并且定期重复评估应用程序是一个好习惯。

最后，另一种流行的正则化回归类型，结合了LASSO和Ridge方法的L1和L2正则化，被称为弹性网络正则化。该方法的最小化目标函数为 $\min_{\beta} \left\{ \|X\beta - y\|_2^2 + \alpha\rho\|\beta\|_1 + \alpha(1-\rho)\|\beta\|_2^2 \right\}$，其中参数 $\rho$（在scikit-learn中为 `l1_ratio`）决定了L1和L2惩罚项的相对权重，从而决定了该方法在多大程度上表现得像LASSO和Ridge方法。在scikit-learn中，我们可以使用 `ElasticNet` 类执行弹性网络回归，可以为其显式指定 $\alpha$（`alpha`）和 $\rho$（`l1_ratio`）参数的值，或者使用交叉验证版本 `ElasticNetCV`，它会自动寻找合适的 $\alpha$ 和 $\rho$ 参数值。

```
In [46]: model = linear_model.ElasticNetCV()
In [47]: model.fit(X_train, y_train)
Out[47]: ElasticNetCV(alphas=None, copy_X=True, cv=None, eps=0.001,
                   fit_intercept=True, l1_ratio=0.5, max_iter=1000,
                   n_alphas=100, n_jobs=1, normalize=False, positive=False,
                   precompute='auto', random_state=None, selection='cyclic',
                   tol=0.0001, verbose=0)
```

交叉验证搜索建议的正则化参数 $\alpha$ 和 $\rho$ 的值可通过 `alpha_` 和 `l1_ratio` 属性获取。

```
In [48]: model.alpha_
Out[48]: 0.13118477495069433
In [49]: model.l1_ratio
Out[49]: 0.5
```

为了与之前的方法进行比较，我们再次计算SSE并绘制模型系数，如图15-6所示。正如预期的那样，当 $\rho = 0.5$ 时，结果兼具LASSO回归（倾向于产生只有少数主导元素的稀疏解向量）和Ridge回归（抑制系数的大小）的特征。

```
In [50]: resid_train = y_train - model.predict(X_train)
   ...: sse_train = sse(resid_train)
   ...: sse_train
Out[50]: 2183.8391729391255
In [51]: resid_test = y_test - model.predict(X_test)
   ...: sse_test = sse(resid_test)
   ...: sse_test
Out[51]: 2650.0504463382508
In [52]: fig, ax = plot_residuals_and_coeff(resid_train, resid_test, model.coef_)
```

![](img/c21a613daf57e966c53c70908dccca0c_386_0.png)

图15-6. 经过交叉验证的弹性网络正则化回归模型的残差：训练数据（左）和测试数据（中）。同时显示了50个特征的系数值（右）

### 分类

与回归类似，分类是机器学习中的一个核心主题。本章使用逻辑回归模型将观测值分类到离散的类别中。逻辑回归在机器学习中也用于相同的任务。但还有多种多样的替代分类算法，例如最近邻方法、支持向量机（SVM）、决策树和随机森林方法。scikit-learn库提供了一个方便的统一API，允许所有这些不同的方法可互换地用于任何分类问题。

为了了解如何使用训练数据集训练分类模型并在测试数据集上测试其性能，让我们再次查看鸢尾花数据集。该数据集提供了鸢尾花样本的特征（花萼和花瓣的宽度与高度），以及每个样本的物种（山鸢尾、变色鸢尾和维吉尼亚鸢尾）。scikit-learn库（以及statsmodels库）中包含的鸢尾花数据集是一个经典数据集，通常用于测试和演示机器学习算法和统计模型。这里，我们重新审视根据花萼和花瓣的宽度与高度对花样本物种进行分类的问题（另见第14章）。首先，调用 `dataset` 模块中的 `load_iris` 函数加载数据集。结果是一个容器对象（在scikit-learn术语中称为Bunch对象），包含数据和元数据。

```
In [53]: iris = datasets.load_iris()
In [54]: type(iris)
Out[54]: sklearn.utils._bunch.Bunch
```

例如，特征和目标类别的描述性名称可通过 `feature_names` 和 `target_names` 属性获取。

```
In [55]: iris.target_names
Out[55]: array(['setosa', 'versicolor', 'virginica'], dtype='|S10')
In [56]: iris.feature_names
Out[56]: ['sepal length (cm)', 'sepal width (cm)', 'petal length (cm)', 'petal width (cm)']
```

实际数据集可通过 `data` 和 `target` 属性获取。

```
In [57]: iris.data.shape
Out[57]: (150, 4)
In [58]: iris.target.shape
Out[58]: (150,)
```

我们首先使用 `train_test_split` 函数将数据集分为训练部分和测试部分。这里，我们将70%的样本包含在训练集中，剩余的30%用于测试和验证。

```
In [59]: X_train, X_test, y_train, y_test = \
    ...:     model_selection.train_test_split(
    ...:         iris.data, iris.target, train_size=0.7)
```

使用scikit-learn训练分类器并执行分类任务的第一步是创建一个分类器实例。如前所述，有众多分类器可用。让我们从逻辑回归分类器开始，它由 `linear_model` 模块中的 `LogisticRegression` 类提供。

```
In [60]: classifier = linear_model.LogisticRegression()
```

分类器的训练通过调用分类器实例的 `fit` 方法进行。参数是特征和目标变量的设计矩阵。这里，我们使用在使用 `load_iris` 函数加载数据集时为我们创建的鸢尾花数据集数组的训练部分。如果设计矩阵尚不可用，我们可以使用第14章中使用的相同技术，例如使用NumPy函数手动构建矩阵，或使用Patsy库自动构建适当的数组。我们还可以使用scikit-learn库中 `feature_extraction` 模块中的特征提取工具。

```
In [61]: classifier.fit(X_train, y_train)
Out[61]: LogisticRegression(C=1.0, class_weight=None, dual=False,
                          fit_intercept=True, intercept_scaling=1, max_iter=100,
                          multi_class='ovr', penalty='l2', random_state=None,
                          solver='liblinear', tol=0.0001, verbose=0)
```

一旦分类器训练完成，我们就可以立即开始使用它通过 `predict` 方法预测新观测值的类别。这里，我们将此方法应用于预测分配给测试数据集的样本的类别，以将预测值与实际值进行比较。

```
In [62]: y_test_pred = classifier.predict(X_test)
```

`sklearn.metrics` 模块包含辅助函数，用于帮助分析分类器的性能和准确性。例如，`classification_report` 函数接受实际值和预测值的数组，返回一个表格摘要，包含与假阴性和假阳性率相关的有用分类指标³。

```
In [63]: print(metrics.classification_report(y_test, y_test_pred))
              precision    recall  f1-score   support

           0       1.00      1.00      1.00        13
           1       1.00      0.92      0.96        13
           2       0.95      1.00      0.97        19

avg / total       0.98      0.98      0.98        45
```

所谓的*混淆矩阵*，可以使用 `confusion_matrix` 函数计算，也以紧凑的形式呈现了有用的分类指标：对角线对应于每个类别变量级别中被正确分类的样本数量，而非对角线元素是被错误分类的样本数量。更具体地说，混淆矩阵 $C$ 的元素 $C_{ij}$ 是类别 $i$ 的样本被归类为 $j$ 的数量。对于当前数据，我们得到混淆矩阵。

```
In [64]: metrics.confusion_matrix(y_test, y_test_pred)
Out[64]: array([[13,  0,  0],
       [ 0, 12,  1],
       [ 0,  0, 19]])
```

这个混淆矩阵显示，第一类和第三类的所有元素都被正确分类，但第二类的一个元素被错误地分类为第三类。请注意，混淆矩阵每一行的元素之和等于相应类别的样本总数。在这个测试样本中，第一类和第二类各有13个元素，第三类有19个元素，这可以通过计算 `y_test` 数组中的唯一值来验证。

```
In [65]: np.bincount(y_test)
Out[65]: array([13, 13, 19])
```

要使用不同的分类器算法执行分类，我们只需要创建相应分类器类的实例。例如，要使用决策树而不是逻辑回归，我们可以使用 `sklearn.tree` 模块中的 `DecisionTreeClassifier` 类。所有分类器的训练和预测新观测值的方式都是相同的。

```
In [66]: classifier = tree.DecisionTreeClassifier()
    ...: classifier.fit(X_train, y_train)
    ...: y_test_pred = classifier.predict(X_test)
    ...: metrics.confusion_matrix(y_test, y_test_pred)
Out[66]: array([[13,  0,  0],
       [ 0, 12,  1],
       [ 0,  1, 18]])
```

使用决策树分类器得到的混淆矩阵有些不同，对应于测试数据集中一个额外的错误分类。

> ³请注意，由于使用 `model_selection.train_test_split` 函数时训练-测试数据分割的随机性，我们每次运行此过程得到的结果并不相同。如果需要可重复性，我们可以使用 `random_state` 关键字参数来确保这一点。

scikit-learn中其他流行的分类器包括来自`sklearn.neighbors`模块的最近邻分类器`KNeighborsClassifier`、来自`sklearn.svm`模块的支持向量分类器（SVC），以及来自`sklearn.ensemble`模块的随机森林分类器`RandomForestClassifier`。由于它们都具有相同的使用模式，我们可以编程方式将一系列分类器应用于同一问题，并比较它们在该特定问题上的性能，例如，作为训练和测试样本大小的函数。为此，我们创建一个NumPy数组，其中训练大小比例从10%到90%。

```
In [67]: train_size_vec = np.linspace(0.1, 0.9, 30)
```

接下来，我们创建一个要应用的分类器类列表。

```
In [68]: classifiers = [tree.DecisionTreeClassifier,
       ...:                neighbors.KNeighborsClassifier,
       ...:                svm.SVC,
       ...:                ensemble.RandomForestClassifier]
```

我们还创建一个数组，用于存储混淆矩阵的对角线，作为训练大小比例和分类器的函数。

```
In [69]: cm_diags = np.zeros((3, len(train_size_vec), len(classifiers)), dtype=float)
```

最后，我们遍历每个训练大小比例和分类器。对于每种组合，我们训练分类器，预测测试数据的值，计算混淆矩阵，并将其对角线除以理想值后存储在`cm_diags`数组中。

```
In [70]: for n, train_size in enumerate(train_size_vec):
       ...:     X_train, X_test, y_train, y_test = \
       ...:         model_selection.train_test_split(iris.data, iris.target,
       ...:                                        train_size=train_size)
       ...:     for m, Classifier in enumerate(classifiers):
       ...:         classifier = Classifier()
       ...:         classifier.fit(X_train, y_train)
       ...:         y_test_p = classifier.predict(X_test)
       ...:         cm_diags[:, n, m] = metrics.confusion_matrix(
       ...:             y_test, y_test_p).diagonal()
       ...:         cm_diags[:, n, m] /= np.bincount(y_test)
```

每个分类器的分类准确率（作为训练大小比例的函数）被绘制出来，如图15-7所示。

```
In [71]: fig, axes = plt.subplots(1, len(classifiers), figsize=(12, 3))
       ...: for m, Classifier in enumerate(classifiers):
       ...:     axes[m].plot(train_size_vec, cm_diags[2, :, m],
       ...:                  label=iris.target_names[2])
       ...:     axes[m].plot(train_size_vec, cm_diags[1, :, m],
       ...:                  label=iris.target_names[1])
       ...:     axes[m].plot(train_size_vec, cm_diags[0, :, m],
       ...:                  label=iris.target_names[0])
       ...:     axes[m].set_title(type(Classifier()).__name__)
       ...:     axes[m].set_ylim(0, 1.1)
       ...:     axes[m].set_ylabel("classification accuracy")
       ...:     axes[m].set_xlabel("training size ratio")
       ...:     axes[m].legend(loc=4)
```

![](img/c21a613daf57e966c53c70908dccca0c_390_0.png)

图15-7显示，每个模型的分类误差不同，但对于这个例子，它们具有可比的性能。哪个分类器最好取决于手头的问题，很难给出哪个更合适的明确答案。幸运的是，在scikit-learn中切换不同的分类器很容易，因此对于给定的分类问题，尝试几个不同的分类器并不费力。除了分类准确率，另一个重要方面是计算性能和对更大问题的扩展性。对于具有许多特征的大型分类问题，决策树方法（如随机森林方法）通常是一个很好的起点。

### 聚类

在前两节中，我们探讨了回归和分类，这两者都是监督学习的例子，因为数据集中的响应变量是已知的。聚类是一种不同类型的问题，也是机器学习中的一个重要主题。它可以被视为一个类别未知的分类问题，这使得聚类成为无监督学习的一个例子。聚类算法的训练数据集仅包含特征变量，算法的输出是一个整数数组，将每个样本分配给一个簇（或类别）。这个输出数组对应于监督分类问题中的响应变量。

scikit-learn库实现了大量的聚类算法，适用于不同类型的聚类问题和不同类型的数据集。流行的通用聚类方法包括*K-means算法*，它将样本分组到簇中，使得组内与组中心的平方偏差之和最小化，以及*均值漂移算法*，它通过将数据拟合到密度函数（例如高斯函数）来对样本进行聚类。

在scikit-learn中，`sklearn.cluster`模块包含几种聚类算法，包括K-means算法`KMeans`和均值漂移算法`MeanShift`，仅举几例。要使用其中一种方法执行聚类任务，我们首先初始化相应类的一个实例，并使用`fit`方法仅用特征数据集对其进行训练，最后通过调用`predict`方法获得聚类结果。许多聚类算法需要将簇的数量作为输入参数，我们可以在创建类实例时使用`n_clusters`参数来指定。

为了演示聚类，让我们再次考虑鸢尾花数据集。在这里，我们不使用在监督分类中使用的响应变量。相反，我们尝试使用*K-means*方法自动发现样本的合适聚类。我们像之前一样开始加载鸢尾花数据，并将特征和目标数据分别存储在变量X和y中。

```
In [72]: X, y = iris.data, iris.target
```

使用K-means聚类方法，我们必须指定输出中想要多少个簇。最合适的簇数并不总是事先显而易见的，通常需要尝试几个不同簇数的聚类。然而，在这里，我们知道数据对应于三种鸢尾花物种，所以我们使用三个簇。为了执行聚类，我们创建一个Kmeans类的实例，使用`n_clusters`参数设置簇的数量。

```
In [73]: n_clusters = 3
In [74]: clustering = cluster.KMeans(n_clusters=n_clusters)
```

为了执行计算，我们以鸢尾花特征矩阵作为参数调用`fit`方法。

```
In [75]: clustering.fit(X)
Out[75]: KMeans(copy_x=True, init='k-means++', max_iter=300, n_clusters=3,
            n_init=10, n_jobs=1, precompute_distances='auto',
            random_state=None, tol=0.0001, verbose=0)
```

聚类结果可通过`predict`方法获得，我们同样向其传递一个特征数据集，该数据集可选择性地包含新样本的特征。然而，并非scikit-learn中实现的所有聚类方法都支持预测新样本的簇。在这种情况下，`predict`方法不可用，我们需要改用`fit_predict`方法。这里，我们使用训练特征数据集的`predict`方法来获得聚类结果。

```
In [76]: y_pred = clustering.predict(X)
```

结果是一个与训练数据集中样本数量相同长度的整数数组。数组中的元素表示每个样本被分配到哪个组（从0到`n_samples-1`）。由于结果数组`y_pred`很长，我们只使用NumPy步长索引`::8`显示数组中的每个第八个元素。

```
In [77]: y_pred[::8]
Out[77]: array([1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 0, 0, 0, 0, 0, 0],
            dtype=int32)
```

我们可以将获得的聚类与鸢尾花样本的监督分类进行比较。

```
In [78]: y[::8]
Out[78]: array([0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2])
```

两者之间有很好的相关性，但聚类输出为组分配的整数值与监督分类中目标向量使用的不同。为了使用诸如`confusion_matrix`函数之类的指标比较这两个数组，我们首先需要重命名元素，以便为相同的组使用相同的整数值。我们可以使用NumPy数组操作来完成此操作。

```
In [79]: idx_0, idx_1, idx_2 = (np.where(y_pred == n) for n in range(3))
In [80]: y_pred[idx_0], y_pred[idx_1], y_pred[idx_2] = 2, 0, 1
In [81]: y_pred[::8]
Out[81]: array([0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2],
            dtype=int32)
```

既然我们用相同的整数表示对应的分组，就可以使用`confusion_matrix`函数来总结Iris样本在监督分类和无监督分类之间的重叠情况。

```
In [82]: metrics.confusion_matrix(y, y_pred)
Out[82]: array([[50,  0,  0],
       [ 0, 48,  2],
       [ 0, 14, 36]])
```

这个混淆矩阵表明，聚类算法正确地将所有对应于第一个物种的样本识别为一个独立的组。但由于第二组和第三组之间存在重叠样本，这些样本无法被完全解析为不同的簇。例如，来自第一组的两个元素被分配到了第二组，而来自第二组的14个元素被分配到了第一组。

聚类结果也可以可视化，例如，通过为每对特征绘制散点图，就像我们接下来做的那样。我们遍历每对特征和每个簇，并为每个簇使用不同的颜色（图15-8中的橙色、蓝色和绿色）绘制散点图，同时为每个聚类结果与监督分类不一致的样本绘制一个红色方框。结果如图15-8所示。

```
In [83]: N = X.shape[1]
    ...: fig, axes = plt.subplots(N, N, figsize=(12, 12),
    ...:                         sharex=True, sharey=True)
    ...: colors = ["coral", "blue", "green"]
    ...: markers = ["^", "v", "o"]
    ...: for m in range(N):
    ...:     for n in range(N):
    ...:         for p in range(n_clusters):
    ...:             mask = y_pred == p
    ...:             axes[m, n].scatter(X[:, m][mask], X[:, n][mask], s=30,
    ...:                             marker=markers[p], color=colors[p],
    ...:                             alpha=0.25)
    ...:         for idx in np.where(y != y_pred):
    ...:             axes[m, n].scatter(X[idx, m], X[idx, n], s=30,
    ...:                             marker="s", edgecolor="red",
    ...:                             facecolor=(1,1,1,0))
    ...:     axes[N-1, m].set_xlabel(iris.feature_names[m], fontsize=16)
    ...:     axes[m, 0].set_ylabel(iris.feature_names[m], fontsize=16)
```

![](img/c21a613daf57e966c53c70908dccca0c_393_0.png)

**图15-8.** *使用K-means算法对Iris数据集特征进行聚类的结果*

图15-8中Iris样本的聚类结果显示，聚类在识别哪些样本属于不同组方面表现得非常出色。当然，由于图中蓝色（深灰色）和绿色（中灰色）所示类别在特征上存在重叠，我们不能期望任何无监督聚类算法都能完全解析数据集中的各个组，因此与监督响应变量存在一些偏差是预料之中的。

## 总结

本章介绍了使用Python进行机器学习，首先对该主题及其术语进行了简要回顾和总结。Python库scikit-learn被应用于三种不同类型的问题，这些问题代表了机器学习的基本主题。我们从机器学习的角度重新审视了回归、分类和聚类。前两个主题是监督机器学习的例子，而聚类方法则是无监督机器学习的例子。除了我们在此所能涵盖的内容之外，机器学习还涵盖了许多其他方法和问题领域。例如，我们在这次简要介绍中未曾涉及的一个机器学习重要部分是基于文本的问题。scikit-learn包含一个广泛的模块（sklearn.text），其中提供了处理基于文本问题的工具和方法，而自然语言工具包（www.nltk.org）则是一个强大的平台，用于处理和加工人类语言文本形式的数据。图像处理和计算机视觉是机器学习中突出的问题领域，例如，可以使用OpenCV（http://opencv.org）及其Python绑定来处理。机器学习中其他重要的主题例子是神经网络和深度学习，它们近年来受到了广泛关注。对这些方法感兴趣的读者应该探索TensorFlow（www.tensorflow.org）和Keras库（https://keras.io）。

## 延伸阅读

机器学习是计算机科学领域人工智能的一部分，这是一个拥有众多技术、方法和应用的广泛领域。本章仅展示了一些基本机器学习方法的例子，这些方法在许多实际应用中都很有用。要更全面地了解机器学习，请参阅T. Hastie的《统计学习基础：数据挖掘、推理与预测》（Springer，2013年），而关于Python环境下机器学习的入门介绍，请参阅R. Garreta的《scikit-learn学习：Python中的机器学习》（Packt，2013年）、G. Hackeling的《精通scikit-learn机器学习》（Packt，2014年）和L. Pedro Coelho的《用Python构建机器学习系统》（Packt，2015年）。

# 第16章

# 贝叶斯统计

本章探讨统计学的另一种解释——贝叶斯统计——以及与之相关的方法。与第13章和第14章中使用的频率统计不同，贝叶斯统计将概率视为信念的程度，而不是观察结果比例的度量。这种不同的观点产生了我们可以用于问题解决的独特统计方法。虽然统计问题原则上都可以使用频率统计或贝叶斯统计来解决，但实际差异使得这两种统计方法适用于不同类型的问题。

贝叶斯统计基于贝叶斯定理，该定理关联了条件概率和无条件概率。贝叶斯定理是概率论中的一个基本结果，它适用于频率统计和贝叶斯统计的解释。在贝叶斯推断的背景下，无条件概率用于描述系统的先验知识，而贝叶斯定理提供了一个在做出新观察后更新此知识的规则。更新后的知识由以观察数据为条件的条件概率描述。*先验概率分布*描述了系统的初始知识，而以观察数据为条件的更新知识是*后验概率分布*。在使用贝叶斯统计解决问题时，后验概率分布是我们寻求的未知量。由此，我们可以计算感兴趣随机变量的期望值和其他统计量。尽管贝叶斯定理描述了如何从先验分布计算后验分布，但对于大多数现实问题，计算涉及评估高维积分，这在解析和数值上都可能极其困难。直到最近，这一直阻碍了贝叶斯统计在实践中的广泛应用。然而，随着计算统计学和高效模拟方法的进步，贝叶斯方法正变得越来越流行，这些方法允许我们直接从后验分布中采样（而不是直接计算它们）。使我们能够从后验分布中采样的方法，首先是马尔可夫链蒙特卡洛（MCMC）方法。有几种MCMC方法的替代实现可用。例如，传统的MCMC方法包括吉布斯采样和Metropolis-Hastings算法，而较新的方法包括哈密顿算法和无U转向算法。本章演示了如何使用其中几种方法。

使用贝叶斯推断方法解决统计问题有时被称为*概率编程*。概率编程的关键步骤如下。

1.  创建一个统计模型。
2.  使用MCMC方法从感兴趣量的后验分布中采样。
3.  使用获得的后验分布计算问题感兴趣的属性，并根据获得的结果做出推断决策。

本章探讨了如何在PyMC库的帮助下，在Python环境中执行这些步骤。

PyMC PyMC库提供了一个概率编程框架——通过贝叶斯方法使用模拟来解决统计问题。在撰写本文时，最新版本是5.6.1。有关该项目的更多信息，请参阅网页 www.pymc.io。

## 导入模块

本章主要使用PyMC库以及一个名为Bambi的、基于PyMC构建的模型库。我们按以下方式导入这些库。

```
In [1]: import pymc as mc
In [2]: import bambi
```

我们还需要NumPy、Pandas和Matplotlib用于基础数值计算、数据分析和绘图。这些库按照惯例导入。

```
In [3]: import numpy as np
In [4]: import pandas as pd
In [5]: import matplotlib.pyplot as plt
```

作为与非贝叶斯统计的对比，我们还使用SciPy的stats模块、statsmodels库以及用于可视化的Seaborn库。

```
In [6]: from scipy import stats
In [7]: import statsmodels.api as sm
In [8]: import statsmodels.formula.api as smf
In [9]: import seaborn as sns
```

## 贝叶斯统计简介

贝叶斯统计的基础是贝叶斯定理，它给出了两个事件A和B的无条件概率与条件概率之间的关系：

$P(A|B)P(B) = P(B|A)P(A)$

其中 $P(A)$ 和 $P(B)$ 是事件A和B的无条件概率，$P(A|B)$ 是在事件B为真的条件下事件A的条件概率，$P(B|A)$ 是在事件A为真的条件下事件B的条件概率。上述等式的两边都等于A和B同时为真的概率：$P(A \cap B)$。换句话说，贝叶斯规则指出，A和B同时为真的概率等于A的概率乘以在A为真的条件下B的概率，$P(A)P(B|A)$，或者等价地，等于B的概率乘以在B为真的条件下A的概率：$P(B)P(A|B)$。

在贝叶斯推断的背景下，当我们对事件A的概率有一个先验信念（由无条件概率 $P(A)$ 表示），并且希望在观察到事件B后更新这个信念时，通常会使用贝叶斯规则。在这种表述下，更新后的信念由给定观察B的A的条件概率表示：$P(A|B)$，我们可以使用贝叶斯规则计算如下：

$P(A|B) = \frac{P(B|A)P(A)}{P(B)}$

这个表达式中的每个因子都有不同的解释和名称：$P(A)$ 是事件 $A$ 的*先验*概率，$P(A|B)$ 是给定观察 $B$ 后 $A$ 的*后验*概率。$P(B|A)$ 是在 $A$ 为真的条件下观察到 $B$ 的*似然*，而无论 $A$ 如何观察到 $B$ 的概率 $P(B)$ 被称为*模型证据*，可以被视为一个归一化常数（相对于 $A$）。

在统计建模中，我们通常关注一组随机变量 $X$，其特征是具有特定参数 $\theta$ 的概率分布。在收集了我们感兴趣建模的过程的数据后，我们希望从数据中推断模型参数的值。在频率主义统计方法中，我们可以最大化给定观测数据的似然函数，并获得模型参数的估计量。贝叶斯方法则将未知模型参数 $\theta$ 本身视为随机变量，并使用贝叶斯规则推导模型参数 $\theta$ 的概率分布。如果我们用 $x$ 表示观测数据，我们可以使用贝叶斯规则将给定观测数据 $x$ 的 $\theta$ 的概率分布表示如下：

$$p(\theta|x) = \frac{p(x|\theta)p(\theta)}{p(x)} = \frac{p(x|\theta)p(\theta)}{\int p(x|\theta)p(\theta)d\theta}.$$

这个等式中的第二个等式源于全概率定律，$p(x) = \int p(x|\theta)p(\theta)d\theta$。一旦我们计算出模型参数的后验概率分布 $p(\theta|x)$，我们就可以，例如，计算模型参数的期望值，并获得类似于我们在频率主义方法中可以计算的估计量的结果。此外，当我们有了 $p(\theta|x)$ 的完整概率分布的估计时，我们还可以计算其他量，例如当 $\theta$ 是多变量时的可信区间和某些模型参数的边缘分布。例如，如果我们有两个模型参数 $\theta = (\theta_1, \theta_2)$，但只对 $\theta_1$ 感兴趣，我们可以通过使用从贝叶斯定理得到的表达式对联合概率分布 $p(\theta_1, \theta_2|x)$ 进行积分，来获得边缘后验概率分布 $p(\theta_1|x)$：

$$p(\theta_1|x) = \int p(\theta_1, \theta_2|x)d\theta_2 = \frac{\int p(x|\theta_1, \theta_2)p(\theta_1, \theta_2)d\theta_2}{\int \int p(x|\theta_1, \theta_2)p(\theta_1, \theta_2)d\theta_1 d\theta_2}.$$

这里，请注意最终表达式包含对已知似然函数 $p(x|\theta_1, \theta_2)$ 和先验分布 $p(\theta_1, \theta_2)$ 的积分，因此我们不需要知道联合概率分布 $p(\theta_1, \theta_2|x)$ 就能计算边缘概率分布 $p(\theta_1|x)$。这种方法为计算模型参数的概率分布以及在新数据可用时连续更新分布提供了一种强大而通用的方法。然而，直接计算 $p(\theta|x)$ 或其边缘分布，要求我们写出似然函数 $p(x|\theta)$ 和先验分布 $p(\theta)$，并且能够计算所得的积分。对于许多简单但重要的问题，可以解析地计算这些积分，并找到后验分布的精确闭式表达式。教科书，如Gelman (2013)，提供了许多可以这样精确求解的问题的例子。然而，对于更复杂的模型，其先验分布和似然函数导致的积分不易计算，或者对于多变量统计模型，其积分可能是高维的，精确和数值计算都可能不可行。

正是对于那些无法用精确方法求解的模型，我们可以受益于使用模拟方法，如马尔可夫链蒙特卡洛，它允许我们对模型参数的后验概率分布进行采样，从而构建联合或边缘后验分布的近似，或者直接计算积分，如期望值。基于模拟的另一个重要优势是建模过程可以自动化。在这里，我们专门关注使用蒙特卡洛模拟方法的贝叶斯统计建模。有关理论和许多可解析求解问题的详细回顾，请参阅本章末尾的参考文献。本章的剩余部分将讨论统计模型的定义，并使用PyMC库作为概率编程框架来采样其后验分布。

在转向计算贝叶斯统计之前，值得花一点时间总结贝叶斯方法与前面章节中使用的经典频率主义方法之间的主要区别。在两种统计建模方法中，我们都用随机变量来表述模型。

定义统计模型的一个关键步骤是对模型中定义的随机变量的概率分布做出假设。在参数化方法中，每个概率分布都由少量参数表征。在频率主义方法中，这些模型参数具有特定的真实值，观测数据被解释为来自真实分布的随机样本。换句话说，模型参数被假定为固定的，而数据被假定为随机的。贝叶斯方法则持相反观点：数据被解释为固定的，而模型参数被描述为随机变量。从模型参数的先验分布开始，我们可以更新分布以考虑观测数据，并最终获得给定观测数据的相关模型参数的条件概率分布。

### 模型定义

统计模型是用一组随机变量来定义的。给定模型中的随机变量可以是独立的，或者更有趣的是，可以相互依赖。PyMC库提供了表示大量概率分布的随机变量的类：例如，`mc.Normal` 的实例可用于表示正态分布的随机变量。其他例子包括 `mc.Bernoulli` 用于表示离散的伯努利分布随机变量，`mc.Uniform` 用于表示均匀分布的随机变量，`mc.Gamma` 用于表示伽马分布的随机变量，等等。有关可用分布的完整列表，请参阅 `dir(mc.distributions)` 以及每个可用分布的文档字符串以了解如何使用它们。也可以使用 `mc.CustomDist` 类定义自定义分布，该类接受一个指定随机变量概率密度函数对数的函数。

在第13章中，我们看到SciPy的 `stats` 模块也包含表示随机变量的类。与SciPy `stats` 中的随机变量类一样，我们可以使用PyMC分布来表示具有固定参数的随机变量。然而，PyMC随机变量的基本特征是，分布参数（例如，遵循正态分布 $\mathcal{N}(\mu, \sigma^2)$ 的随机变量的均值 $\mu$ 和方差 $\sigma^2$）本身可以是随机变量。这允许我们链接随机变量，并构建具有依赖关系和层次结构的随机变量模型。

让我们从最简单的例子开始。在PyMC中，模型由 `mc.Model` 类的实例表示，随机变量使用Python上下文语法添加到模型中：在模型上下文主体内创建的随机变量实例会自动添加到模型中。假设我们对一个由单个随机变量组成的模型感兴趣，该变量遵循固定参数 $\mu = 4$ 和 $\sigma = 2$ 的正态分布。我们首先定义固定的模型参数，然后创建一个 `mc.Model` 实例来表示我们的模型。

```
In [10]: mu = 4.0
In [11]: sigma = 2.0
In [12]: model = mc.Model()
```

接下来，我们可以通过在模型上下文中创建随机变量来将它们附加到模型。这里，我们在模型上下文中创建一个随机变量X，该上下文使用 `with model` 语句激活。

```
In [13]: with model:
    ...:     mc.Normal('X', mu, tau=1/sigma**2)
```

PyMC 中所有随机变量类都以变量名作为第一个参数。对于 `mc.Normal`，第二个参数是正态分布的均值，第三个参数 `tau` 是精度 τ = 1/σ²，其中 σ² 是方差。或者，我们可以使用 `sigma` 关键字参数来指定标准差而非精度：`mc.Normal('X', mu, sigma=sigma)`。

我们可以通过 `continuous_value_vars` 属性来检查模型中存在哪些随机变量。此处，模型中仅有一个随机变量。

```
In [14]: model.continuous_value_vars
Out[14]: [X]
```

要从模型中的随机变量进行采样，我们使用实现了 MCMC 算法的 `mc.sample` 函数。`mc.sample` 函数接受许多参数，但至少需要提供采样数量作为第一个参数。可选地，我们还可以通过 `steps` 关键字参数提供一个 MCMC 步进类实例，并通过 `initvals` 关键字参数提供一个包含采样起始参数值的字典作为初始值。对于步进方法，此处我们使用 `Metropolis` 类的实例，它为 MCMC 采样器实现了 Metropolis-Hastings 步进方法¹。请注意，我们在模型上下文中执行所有与模型相关的代码。

```
In [15]: initvals = dict(X=2)
In [16]: with model:
   ...:     step = mc.Metropolis()
   ...:     trace = mc.sample(10000, initvals=initvals, step=step)
```

通过这些步骤，我们从模型中定义的随机变量（在此简单情况下仅为一个正态分布随机变量）中采样了值。我们请求了 10,000 个样本，但得到了 4 × 10,000 个样本。这是因为每次模拟都在多个运行中进行，在 PyMC 术语中称为链。我们可以通过 `mc.sample` 方法的 `chains` 关键字参数设置链的数量，默认值为四。以下内容继续使用此推荐的默认值，但它会影响我们获得的样本数量。各个采样链将在本章后面以图表形式可视化。

要访问样本数据，我们首先定义一个便捷函数 `get_values`，用于从 `mc.sample` 方法返回的 trace 对象中提取数据。

```
In [17]: def get_values(trace, variable):
   ...:     return trace.posterior.stack(
   ...:         sample=['chain', 'draw']
   ...:     )[variable].values
```

使用此函数，我们可以获取 MCMC 采样中产生的样本，并确认其包含如前所述的 40,000 个样本。

```
In [18]: X = get_values(trace, "X")
In [19]: X.shape
Out[19]: (40000,)
```

> ¹另请参阅 Slice、HamiltonianMC 和 NUTS 采样器，它们或多或少可以互换使用。

当然，正态分布的概率密度函数（PDF）是已知的解析形式。使用 SciPy stats 模块，我们可以通过 `norm` 类实例的 `pdf` 方法访问 PDF，以便与采样的随机变量进行比较。当前模型的采样值和真实 PDF 如图 16-1 所示。

```
In [20]: x = np.linspace(-4, 12, 1000)
In [21]: y = stats.norm(mu, sigma).pdf(x)
In [22]: fig, ax = plt.subplots(figsize=(8, 3))
   ...: ax.plot(x, y, 'r', lw=2)
   ...: sns.histplot(x, ax=ax, kde=True, stat='density')
   ...: ax.set_xlim(-4, 12)
   ...: ax.set_xlabel("x")
   ...: ax.set_ylabel("Probability distribution")
```

![](img/c21a613daf57e966c53c70908dccca0c_400_0.png)

**图 16-1.** *正态分布随机变量的概率密度函数（红色/粗线）和来自 10,000 个 MCMC 样本的直方图*

使用 `mc.plot_trace` 函数，我们可以可视化生成样本的 MCMC 随机游走，如图 16-2 所示。`mc.plot_trace` 函数会自动绘制模型中每个随机变量的核密度估计和采样轨迹。

```
In [23]: fig, axes = plt.subplots(1, 2, figsize=(8, 2.5), squeeze=False)
   ...: mc.plot_trace(trace, axes=axes)
   ...: axes[0, 0].plot(x, y, 'r', lw=0.5)
```

## 第 16 章 ■ 贝叶斯统计

![](img/c21a613daf57e966c53c70908dccca0c_401_0.png)

作为构建更复杂统计模型的下一步，再次考虑一个具有正态分布随机变量 $X \sim \mathcal{N}(\mu, \sigma^2)$ 的模型，但其中参数 $\mu$ 和 $\sigma$ 是随机变量。在 PyMC 中，我们可以通过在创建其他随机变量时将它们作为参数传递来轻松创建依赖变量。例如，对于 $\mu \sim \mathcal{N}(3, 1)$ 和 $\sigma \sim |\mathcal{N}(0, 1)|$，我们可以使用以下模型规范创建依赖随机变量 $X$。

```
In [24]: model = mc.Model()
In [25]: with model:
    ...:     mean = mc.Normal('mean', 3.0)
    ...:     sigma = mc.HalfNormal('sigma', sigma=1.0)
    ...:     X = mc.Normal('X', mean, sigma=sigma)
```

此处，我们使用了 `mc.HalfNormal` 来表示随机变量 $\sigma \sim |\mathcal{N}(0, 1)|$，并且传递给 `mc.Normal` 类的 $X$ 的均值和标准差参数是随机变量实例，而非固定的模型参数。与之前一样，我们可以使用 `continuous_value_vars` 属性检查模型包含哪些随机变量。

```
In [26]: model.continuous_value_vars
Out[26]: [mean, sigma_log__, X]
```

PyMC 库使用对数变换变量 `sigma_log__` 来表示 `sigma` 变量，以处理半正态分布。尽管如此，我们仍然可以直接从模型中访问 `sigma` 变量，如下文所示。

当模型的复杂性增加时，显式选择采样过程的合适起点可能不再那么直接。`mc.find_MAP` 函数可用于找到参数空间中对应于后验分布最大值的点，该点可以作为采样过程的良好起点。

```
In [27]: with model:
    ...:     initvals = mc.find_MAP()
In [28]: initvals
Out[28]: {'X': array(3.0), 'mean': array(3.0),
          'sigma': array(0.70710674), 'sigma_log__': array(-0.34657365)}
```

与之前一样，一旦模型被指定并且计算出起点，我们就可以使用 `mc.sample` 函数从模型中的随机变量进行采样，例如，使用 `mc.Metropolis` 作为 MCMC 采样步进方法。

```
In [29]: with model:
    ...:     step = mc.Metropolis()
    ...:     trace = mc.sample(10000, initvals=initvals, step=step)
```

要获取 `sigma` 变量的采样轨迹，我们可以使用 `get_values(trace, 'sigma')`。结果是一个包含采样值的 NumPy 数组，从中我们可以计算进一步的统计量，例如其样本均值和标准差。

```
In [30]: get_values(trace, 'sigma').mean()
Out[30]: 0.80054476153369014
```

同样的方法可用于获取 X 的样本并从中计算统计量。

```
In [31]: X = get_values(trace, 'X')
In [32]: X.mean()
Out[32]: 2.9993248663922092
In [33]: get_values(trace, 'X').std()
Out[33]: 1.4065656512676457
```

当前模型的轨迹图使用 `mc.plot_trace` 创建，如图 16-3 所示，其中我们使用了 `mc.plot_trace` 的 `var_names` 参数来明确选择要绘制哪些随机变量。

```
In [34]: fig, axes = plt.subplots(3, 2, figsize=(8, 6), squeeze=False)
    ...: mc.plot_trace(trace, var_names=['mean', 'sigma', 'X'], axes=axes)
```

![](img/c21a613daf57e966c53c70908dccca0c_403_0.png)

### 采样后验分布

到目前为止，我们已经定义了模型，并从仅包含随机变量而没有任何观测数据引用的模型中进行了采样。在贝叶斯模型的背景下，这类随机变量代表了未知模型参数的先验分布。在前面的示例中，我们使用了 MCMC 方法从模型的先验分布中进行采样。然而，MCMC 方法的真正优势在于我们可以从后验分布中进行采样，后验分布代表了在更新先验分布以考虑观测影响后，模型变量的概率分布。

要使模型以观测数据为条件，我们只需在模型中创建相应随机变量时使用 `observed` 关键字参数添加数据：例如，`mc.Normal('X', mean, 1/sigma**2, observed=data)` 表示随机变量 X 已被观测到取数组 `data` 中的值。向模型添加观测随机变量会自动导致后续使用 `mc.sample` 进行的采样根据贝叶斯规则和为观测数据选择的分布所隐含的似然函数，适当地以观测数据为条件，采样模型的后验分布。例如，考虑前面文本中使用的模型，其中包含一个正态分布随机变量 X，其均值和标准差是随机变量。此处，我们通过使用 `SciPy stats` 模块中的 `norm` 类从 $\mu = 2.5$ 和 $\sigma = 1.5$ 的正态分布随机变量中抽取样本来模拟 X 的观测值。

## 第16章 ■ 贝叶斯统计

```python
In [35]: mu = 2.5
In [36]: s = 1.5
In [37]: data = stats.norm(mu, s).rvs(100)
```

数据通过在创建观测变量并将其添加到模型时设置关键字参数 `observed=data` 来输入模型。

```python
In [38]: with mc.Model() as model:
   ...:     mean = mc.Normal('mean', 4.0, 1.0) # 真实值 2.5
   ...:     sigma = mc.HalfNormal('sigma', 3.0 * np.sqrt(np.pi/2)) # 真实值 1.5
   ...:     X = mc.Normal('X', mean, 1/sigma**2, observed=data)
```

为 X 提供观测数据的一个结果是，它在模型中不再被视为随机变量。这可以通过使用 `continuous_value_vars` 属性检查模型来观察到，其中 X 现在已不存在。

```python
In [39]: model.continuous_value_vars
Out[39]: [mean, sigma_log_]
```

相反，在这种情况下，X 是一个确定性变量，用于构建似然函数，该函数将由 mean 和 sigma 表示的先验与这些随机变量的后验分布联系起来。与之前一样，我们可以使用 `mc.find_MAP` 函数为采样过程找到一个合适的起点。创建 MCMC 步进实例后，我们可以使用 `mc.sample` 对模型的后验分布进行采样。

```python
In [40]: with model:
   ...:     initvals = mc.find_MAP()
   ...:     step = mc.Metropolis()
   ...:     trace = mc.sample(10000, initvals=initvals, step=step)
```

使用 `mc.find_MAP` 计算的起点最大化了给定观测数据的后验似然，并提供了先验分布未知参数的估计。

```python
In [41]: initvals
Out[41]: {'mean': array(2.506494035976824), 'sigma_log': array(0.39468163345610)}
```

然而，为了获得这些参数分布（它们本身也是随机变量）的估计，我们需要使用 `mc.sample` 函数进行 MCMC 采样，如前文所述。后验分布采样的结果如图 16-4 所示。请注意，由于数据和相应似然函数的影响，mean 和 sigma 变量的分布更接近真实参数值 μ = 2.5 和 σ = 1.5，而不是先验猜测值 4.0 和 3.0。

```python
In [42]: fig, axes = plt.subplots(2, 2, figsize=(8, 4), squeeze=False)
   ...: mc.plot_trace(trace, var_names=['mean', 'sigma'], axes=axes)
```

![](img/c21a613daf57e966c53c70908dccca0c_405_0.png)

为了使用后验分布的样本计算统计量和估计量，我们可以使用 `get_values` 函数访问包含样本的数组，该函数以 trace 对象和随机变量的名称作为参数。例如，以下代码计算模型中两个随机变量均值的估计值，并将它们与数据点所来自分布的相应真实值进行比较。

```python
In [43]: mu, get_values(trace, 'mean').mean()
Out[43]: (2.5, 2.5290001218008435)
In [44]: s, get_values(trace, 'sigma').mean()
Out[44]: (1.5, 1.5029047840092264)
```

PyMC 库还提供了用于分析和总结从 `mc.sample` 函数获得的边际后验分布统计信息的实用工具。例如，`mc.plot_forest` 函数可视化模型中每个随机变量的均值和可信区间（即真实参数值可能位于的区间）。使用 `mc.plot_forest` 函数可视化当前示例样本的结果如图 16-5 所示。

```python
In [45]: mc.plot_forest(trace, var_names=['mean', 'sigma'])
```

![](img/c21a613daf57e966c53c70908dccca0c_406_0.png)

**图 16-5.** *两个参数 mean 和 sigma 的森林图及其可信区间。请注意，每个变量有四条线，对应于模拟中的四个采样链*

类似的信息也可以使用 `mc.summary` 函数以文本形式呈现，例如，该函数包含均值、标准差和后验分位数等信息。

```python
In [46]: mc.summary(trace, var_names=['mean', 'sigma'])
       mean     sd  hdi_3%  hdi_97%  mcse_mean  mcse_sd  ess_bulk  ess_tail  \nmean  2.637  0.143   2.367    2.902      0.002    0.001    6783.0    6542.0   
sigma 1.412  0.091   1.240    1.581      0.001    0.001    4886.0    5138.0   

      r_hat  
mean    1.0  
sigma   1.0  
```

## 线性回归

回归是统计建模中最基本的工具之一，例如，经典统计学框架内的线性回归示例已在第14章和第15章中展示。线性回归也可以用贝叶斯方法来处理，并视为一个建模问题。我们为未知的模型参数（斜率和截距）分配先验概率分布，并根据可用的观测值计算后验分布。为了比较贝叶斯线性回归与频率学派方法（例如使用第14章中的方法）在处理同一问题时的异同，我们首先使用 statsmodels 库对一个线性回归问题进行简要分析。以下使用 PyMC 分析相同的问题。

作为进行线性回归分析的示例数据，我们使用一个包含200名男性和女性身高和体重的数据集，我们可以使用 statsmodels 库中 datasets 模块的 `get_rdataset` 函数加载它。

```python
In [47]: dataset = sm.datasets.get_rdataset("Davis", "carData")
```

为简单起见，我们首先只处理数据集中对应于男性受试者的子集，并且为了避免处理异常值，我们过滤掉所有体重超过110公斤的受试者。这些操作可以使用 Pandas 的布尔掩码过滤数据框的方法轻松完成。

```python
In [48]: data = dataset.data[dataset.data.sex == 'M']
In [49]: data = data[data.weight < 110]
```

生成的 Pandas 数据框对象 data 包含几列。

```python
In [50]: data.head(3)
Out[50]:
```

| | sex | Weight | height | Repwt | repht |
|---|---|---|---|---|---|
| 0 | M | 77 | 182 | 77 | 180 |
| 3 | M | 68 | 177 | 70 | 175 |
| 5 | M | 76 | 170 | 76 | 165 |

这里我们关注数据集中 weight 和 height 列之间关系的线性回归模型。使用 statsmodels 库及其普通最小二乘回归模型和 Patsy 公式语言，我们只需一行代码即可创建该关系的统计模型。

```python
In [51]: model = smf.ols("height ~ weight", data=data)
```

为了将指定的模型拟合到观测数据，我们使用模型实例的 fit 方法。

```python
In [52]: result = model.fit()
```

一旦模型被拟合并且模型结果对象被创建，我们就可以使用 predict 方法计算新观测值的预测，并绘制身高和体重之间的线性关系，如图 16-6 所示。

```python
In [53]: x = np.linspace(50, 110, 25)
In [54]: y = result.predict({"weight": x})
In [55]: fig, ax = plt.subplots(1, 1, figsize=(8, 3))
    ...: ax.plot(data.weight, data.height, 'o')
    ...: ax.plot(x, y, color="blue")
    ...: ax.set_xlabel("weight")
    ...: ax.set_ylabel("height")
```

![](img/c21a613daf57e966c53c70908dccca0c_408_0.png)

图 16-6. 身高与体重的关系图，使用普通最小二乘法拟合的线性模型

图 16-6 所示的线性关系总结了对该数据集进行线性回归的主要结果。它给出了最佳拟合线，由模型参数（截距和斜率）的特定值描述。在频率学派的统计方法中，我们还可以计算许多统计量，例如各种假设的 p 值，例如模型参数为零（无效应）的假设。

贝叶斯回归分析的结果是每个模型参数的边际分布的后验分布。我们可以从这些边际分布中计算模型参数的均值估计，这大致对应于从频率学派分析中获得的模型参数。我们还可以计算其他量，例如可信区间，它表征了估计的不确定性。为了使用贝叶斯模型对身高与体重进行建模，我们可以使用诸如 height ~ N(intercept + β weight, σ²) 的关系，其中 intercept、β 和 σ 是具有未知分布和参数的随机变量。我们还需要为模型中的所有随机变量分配先验分布。根据应用，先验的确切选择可能是一个微妙的问题，因为先验的选择会影响结果。然而，这也是贝叶斯方法的一个优势，它允许我们在有充分理由对问题中随机变量的先验分布做出假设的情况下，处理观测数据较少的情况。当我们有许多观测值和数据用于模型拟合时，先验的确切选择就不那么重要了，通常使用合理的初始猜测就足够了。在这里，我们从代表所有模型参数广泛分布的先验开始。

在 PyMC 中编程该模型，我们使用与本章前面相同的方法。首先，我们为模型的随机分量创建随机变量，并将它们分配给具有特定参数的分布，这些参数代表先验分布。接下来，我们创建一个确定性变量，它是随机变量的函数，但使用 observed 关键字参数附加了观测数据，以及在身高分布的期望值（height_mu）的表达式中。

```python
In [56]: with mc.Model() as model:
    ...:     sigma = mc.Uniform('sigma', 0, 10)
    ...:     intercept = mc.Normal('intercept', 125, sigma=30)
    ...:     beta = mc.Normal('beta', 0, sigma=5)
    ...:     height_mu = intercept + beta * data.weight
    ...:     mc.Normal('height', mu=height_mu, sigma=sigma, observed=data.height)
    ...:     predict_height = mc.Normal('predict_height', mu=intercept + beta * x,
    ...:                              sigma=sigma, shape=len(x))
```

如果我们想利用模型来预测特定体重值下的身高，可以向模型中添加一个随机变量。在前面的模型定义中，`predict_height`变量就是一个例子。这里，x是之前创建的、值在50到110之间的NumPy数组。由于它是一个数组，我们需要将`mc.Normal`类的`shape`属性设置为数组的相应长度。如果我们检查模型的`continuous_value_vars`属性，现在会看到它包含两个模型参数（截距和beta）、模型误差的分布（sigma），以及用于根据x数组中特定体重值预测身高的`predict_height`变量。

```
In [57]: model.continuous_value_vars
Out[57]: [sigma_interval, intercept, beta, predict_height]
```

一旦模型完全定义好，我们就可以转向MCMC算法，在给定观测数据的情况下，对模型的边缘后验分布进行采样。这里，我们使用另一种采样器`mc.NUTS`（No-U-Turn Sampler），这是一种高效的采样器，适用于许多问题。

```
In [58]: with model:
    ...:     step = mc.NUTS()
    ...:     trace = mc.sample(10000, step=step)
```

采样结果存储在`mc.sample`返回的`trace`对象中。我们可以使用`mc.plot_trace`函数来可视化概率分布的核密度估计和生成样本的MCMC随机游走轨迹。这里，我们再次使用`var_names`参数来明确选择要在轨迹图中显示模型中的哪些随机变量。结果如图16-7所示。

```
In [59]: fig, axes = plt.subplots(2, 2, figsize=(8, 4), squeeze=False)
    ...: mc.plot_trace(trace, var_names=['intercept', 'beta'], axes=axes)
```

![](img/c21a613daf57e966c53c70908dccca0c_409_0.png)

## 第16章 ■ 贝叶斯统计

线性模型中截距和系数的值，若要最接近statsmodels分析的结果，可以通过计算贝叶斯模型中随机变量的轨迹均值来获得。

```
In [60]: intercept = get_values(trace, "intercept").mean()
In [61]: intercept
Out[61]: 149.97546241676989
In [62]: beta = get_values(trace, "beta").mean()
In [63]: beta
Out[63]: 0.37077795098761318
```

statsmodels分析的相应结果可以通过访问`fit`方法返回的结果类中的`params`属性来获得（参见前文）。

```
In [64]: result.params
Out[64]: Intercept    152.617348
         weight         0.336477
         dtype: float64
```

通过比较这些截距和系数的值，我们看到两种方法在未知模型参数的最大似然估计上给出了相似的结果。在statsmodels方法中，要预测给定体重（例如90公斤）的预期身高，我们可以使用`predict`方法来获得一个特定的身高值。

```
In [65]: result.predict({"weight": 90}).values
Out[65]: array([ 182.90030002])
```

在贝叶斯模型中，相应的结果是通过计算给定体重下随机变量`predict_height`分布的均值来获得的。

```
In [66]: weight_index = np.where(x == 90)[0][0]
In [67]: get_values(trace, "predict_height")[weight_index, :].mean()
Out[67]: 183.33943635274935
```

同样，两种方法的结果具有可比性。然而，在贝叶斯模型中，我们可以估计每个建模体重下身高的完整概率分布。例如，我们可以使用Seaborn库的`histplot`函数绘制体重90公斤时概率分布的直方图和核密度估计，结果如图16-8所示。

```
In [68]: fig, ax = plt.subplots(figsize=(8, 3))
   ...: height = get_values(trace, "predict_height")[:, weight_index]
   ...: sns.histplot(height, ax=ax, kde=True, stat='density')
   ...: ax.set_xlim(150, 210)
   ...: ax.set_xlabel("height")
   ...: ax.set_ylabel("Probability distribution")
```

![](img/c21a613daf57e966c53c70908dccca0c_411_0.png)

**图16-8.** *体重90公斤时身高预测的概率分布*

MCMC轨迹中的每个样本都代表了我们希望拟合观测数据的线性模型中截距和系数的一个可能值。为了可视化我们可以作为最终线性模型参数估计的平均截距和系数的不确定性，一个说明性的方法是绘制对应于每个样本点的直线，以及作为散点图的数据和对应于平均截距和斜率的直线。这会产生一个类似于图16-9所示的图形。直线的分散程度代表了在给定体重下估计身高的不确定性。在数据点较少的边缘区域，分散程度往往较大，而在数据点云的中间区域则较为集中。

```
In [69]: fig, ax = plt.subplots(1, 1, figsize=(8, 3))
   ...: for n in range(500, 2000, 1):
   ...:     intercept = get_values(trace, "intercept")[n]
   ...:     beta = get_values(trace, "beta")[n]
   ...:     ax.plot(x, intercept + beta * x, color='red', lw=0.25, alpha=0.05)
   ...: intercept = get_values(trace, "intercept").mean()
   ...: beta = get_values(trace, "beta").mean()
   ...: ax.plot(x, intercept + beta * x, color='k',
   ...:         label="Mean Bayesian prediction")
   ...: ax.plot(data.weight, data.height, 'o')
   ...: ax.plot(x, y, '--', color="blue", label="OLS prediction")
   ...: ax.set_xlabel("weight")
   ...: ax.set_ylabel("height")
   ...: ax.legend(loc=0)
```

# 第16章 贝叶斯统计

![](img/c21a613daf57e966c53c70908dccca0c_412_0.png)

这个线性回归问题明确地定义了统计模型和模型中包含的随机变量。这说明了使用贝叶斯方法和PyMC库分析统计模型的一般步骤。然而，对于模型定义，使用像Patsy（参见第14章）这样的公式语言会更方便。Bambi库为PyMC模型提供了这样的模型定义接口。当使用`bambi.Model`类（它接受一个Patsy公式和数据作为参数）时，该库会自动处理模型及其变量的设置。`bambi.Model`类还提供了一个方便且熟悉的`fit`方法来执行MCMC采样，我们可以使用`draws`关键字参数来指定要模拟的样本数量。

```
In [70]: model = bambi.Model('height ~ weight', data)
   ...: trace = model.fit(draws=2000)
```

`fit`方法返回一个采样轨迹对象，我们可以使用相同的方法对其进行分析和可视化。例如，我们可以使用`mc.plot_trace`函数来可视化结果，如图16-10所示。在这些轨迹图中，`height_sigma`对应于前面使用的显式模型定义中的`sigma`变量，它代表了模型残差和观测数据的标准误差。

```
In [71]: fig, axes = plt.subplots(3, 2, figsize=(8, 6), squeeze=False)
   ...: mc.plot_trace(trace, var_names=['Intercept', 'weight', 'height_sigma'],
   ...:               axes=axes)
```

![](img/c21a613daf57e966c53c70908dccca0c_413_0.png)

使用Bambi库，我们可以几乎以与使用statsmodels进行频率派方法相同的方式，使用贝叶斯统计来定义和分析线性模型。对于这里研究的简单示例，两种统计方法的回归分析给出了相似的结果，没有哪种方法优于另一种。然而，存在一些实际差异，根据情况可能有利于其中一种。例如，使用贝叶斯方法，我们可以获得完整边缘后验分布的估计，这对于计算除均值以外的统计量很有用。然而，对像这里考虑的简单模型执行MCMC在计算上比进行普通最小二乘拟合要要求高得多。贝叶斯方法的真正优势在于分析高维（许多未知模型参数）的复杂模型。在这种情况下，定义合适的频率派模型可能很困难，而求解由此产生的模型也具有挑战性。MCMC算法非常有吸引力，因为它能很好地扩展到高维问题，并且对于复杂的统计模型具有很强的竞争力。虽然我们这里考虑的模型很简单，可以很容易地用频率派方法解决，但这里使用的一般方法论保持不变，创建更复杂的模型只是向模型中添加更多随机变量的问题。

最后一个例子说明，当贝叶斯模型的复杂性增加时，同样的通用程序也可以使用。我们回到身高和体重数据集。但这次不是只选择男性受试者，而是在模型中考虑一个额外的层次，该层次考虑了受试者的性别，以便男性和女性都可以用可能不同的斜率和截距进行建模。在PyMC中，我们可以使用`shape`参数为添加到模型中的每个随机变量指定维度，从而创建一个多层模型，如下例所示。

## 第16章 ■ 贝叶斯统计

让我们从准备数据集开始。这里，我们再次将分析限制在体重低于110公斤的受试者，以消除异常值。然后，我们将性别列转换为二元变量，其中0代表男性，1代表女性。

```python
In [72]: data = dataset.data.copy()
In [73]: data = data[data.weight < 110]
In [74]: data["sex"] = data["sex"].apply(lambda x: 1 if x == "F" else 0)
```

接下来，我们定义统计模型，这里我们将其设定为身高~$N(\text{intercept}_i + \beta_i \text{weight}, \sigma^2)$，其中$i$是一个索引，对于男性受试者取值为0，对于女性受试者取值为1。在创建截距和$\beta_i$的随机变量时，我们通过指定`shape=2`来表明其多层结构（因为在这种情况下，我们有两个层级：男性和女性）。与之前的模型定义相比，唯一的另一个区别是，在定义`height_mu`的表达式时，我们还需要使用索引掩码，以便`data.weight`中的每个值都与正确的层级相关联。

```python
In [75]: with mc.Model() as model:
    ...:     intercept_mu, intercept_sigma = 125, 30
    ...:     beta_mu, beta_sigma = 0, 5
    ...:
    ...:     intercept = mc.Normal('intercept', intercept_mu,
    ...:                          sigma=intercept_sigma, shape=2)
    ...:     beta = mc.Normal('beta', beta_mu, sigma=beta_sigma, shape=2)
    ...:     error = mc.Uniform('error', 0, 10)
    ...:
    ...:     sex_idx = data.sex.values
    ...:     height_mu = intercept[sex_idx] + beta[sex_idx] * data.weight
    ...:
    ...:     mc.Normal('height', mu=height_mu, sigma=error, observed=data.height)
```

使用`continuous_value_vars`属性对象检查模型变量，我们再次看到模型中有三个随机变量：`intercept`、`beta`和`error_interval`。然而，与之前的模型相比，`intercept`和`beta`都有两个层级。

```python
In [76]: model.continuous_value_vars
Out[76]: [intercept, beta, error_interval]
```

我们调用MCMC采样算法的方式与本章前面的示例相同。这里，我们使用NUTS采样器并收集5000个样本。

```python
In [77]: with model:
    ...:     initvals = mc.find_MAP()
    ...:     step = mc.NUTS()
    ...:     trace = mc.sample(5000, step=step, initvals=initvals)
```

像之前一样，我们可以使用`mc.plot_trace`函数来可视化采样结果。这使我们能够快速理解模型参数的分布，并验证MCMC采样是否产生了合理的结果。当前模型的轨迹图如图16-11所示。与之前的示例不同，这里我们在`intercept`和`beta`变量的面板中有多条曲线，反映了它们的多层性质：蓝线显示男性受试者的结果，橙线显示女性受试者的结果。

```python
In [78]: mc.plot_trace(trace, figsize=(8, 6))
```

使用trace对象的`get_values`函数，我们可以提取模型变量的采样数据。这里，`intercept`和`beta`的采样数据是形状为(2, 20000)的二维数组：第一维代表变量的层级，第二维代表每个样本（4条链，每条链5000个样本）。这里，我们关注每个性别的截距和斜率，因此我们沿第二轴（所有样本）取平均值。

```python
In [79]: intercept_m, intercept_f = get_values(trace, 'intercept').mean(axis=1)
In [80]: beta_m, beta_f = get_values(trace, 'beta').mean(axis=1)
```

通过对两个维度取平均，我们也可以得到代表整个数据集的截距和斜率，其中男性和女性受试者被归为一组。

```python
In [81]: intercept = get_values(trace, 'intercept').mean()
In [82]: beta = get_values(trace, 'beta').mean()
```

最后，我们通过将数据绘制为散点图，并画出对应于我们为男性和女性受试者以及将所有受试者分组得到的截距和斜率的直线来可视化结果。结果如图16-12所示。

```python
In [83]: fig, ax = plt.subplots(1, 1, figsize=(8, 3))
    ...: mask_m = data.sex == 0
    ...: mask_f = data.sex == 1
    ...: ax.plot(data.weight[mask_m], data.height[mask_m], 'o', color="steelblue",
    ...:         label="male", alpha=0.5)
    ...: ax.plot(data.weight[mask_f], data.height[mask_f], 'o', color="green",
    ...:         label="female", alpha=0.5)
    ...: x = np.linspace(35, 110, 50)
    ...: ax.plot(x, intercept_m + x * beta_m, color="steelblue",
    ...:         label="model male group")
    ...: ax.plot(x, intercept_f + x * beta_f, color="green",
    ...:         label="model female group")
    ...: ax.plot(x, intercept + x * beta, color="black",
    ...:         label="model both groups")
    ...:
    ...: ax.set_xlabel("weight")
    ...: ax.set_ylabel("height")
    ...: ax.legend(loc=0)
```

**图16-12。** *男性（深色/蓝色）和女性（浅色/绿色）受试者的身高与体重关系图*

回归线如图16-12所示，而图16-11所示的分布图表明，通过考虑男性和女性受试者不同的截距和斜率，模型得到了改进。在使用PyMC的贝叶斯模型中，改变分析中使用的基础模型只是添加随机变量、定义它们之间的关系以及为每个随机变量分配先验分布的问题。求解模型所需的MCMC采样与模型细节无关。这是贝叶斯统计建模最吸引人的方面之一。例如，在前面讨论的多层模型中，我们不是将截距和斜率变量的先验指定为独立的概率分布，而是可以将先验的分布参数与另一个随机变量相关联，从而获得一个层次贝叶斯模型，其中描述每个层级截距和斜率分布的模型参数是从一个共同分布中抽取的。层次模型有许多用途，是贝叶斯统计大显身手的众多应用之一。

## 总结

本章探讨了使用PyMC库提供的计算方法进行贝叶斯统计。贝叶斯统计方法在几个基本观点上与经典的频率统计不同。从实际计算的角度来看，贝叶斯方法通常难以解析求解。精确计算贝叶斯模型的后验分布通常成本高昂。然而，我们通常可以应用强大而高效的采样方法，通过模拟找到近似的后验分布。贝叶斯统计框架的关键作用是使我们能够定义统计模型，然后应用采样方法找到模型的近似后验分布。这里，我们使用PyMC库作为Python中的贝叶斯建模框架。我们简要探讨了如何根据具有给定分布的随机变量定义统计模型，以及使用PyMC库中实现的MCMC方法对这些模型的后验分布进行模拟和采样。

## 延伸阅读

关于贝叶斯统计理论的入门读物，请参阅J. Kruschke的《*Doing Bayesian Data Analysis*》（Academic Press, 2014）和A. Downey的《*Think Bayes*》（O'Reilly, 2013）。更技术性的讨论见于A. Gelman的《*Bayesian Data Analysis*》（CRC Press, 2013）。关于使用Python的贝叶斯方法的计算导向入门，请参阅《*Probabilistic Programming and Bayesian Methods for Hackers*》，该书可在线免费获取：[http://dataorigami.net/Probabilistic-Programming-and-Bayesian-Methods-for-Hackers](http://dataorigami.net/Probabilistic-Programming-and-Bayesian-Methods-for-Hackers)。关于贝叶斯和频率统计方法之间差异的有趣讨论，并附有Python示例，请参阅J. VanderPlas的《*Frequentism and Bayesianism: A Python-driven Primer*》（2014），也可在[http://arxiv.org/pdf/1411.5018.pdf](http://arxiv.org/pdf/1411.5018.pdf)获取。

## 第17章

## 信号处理

本章探讨信号处理，这是一个在科学和工程多个分支中都有应用的学科。此处的信号可以是随时间变化的量（时间信号），也可以是随空间坐标变化的函数（空间信号）。音频信号是时间信号的典型例子，而图像则是二维空间信号的典型例子。在实践中，信号通常是连续函数。但在计算应用中，处理离散化信号更为常见，即原始连续信号在均匀间隔的离散点上进行采样。采样定理为离散采样序列何时能准确表示连续信号提供了严格且量化的条件。

信号处理在科学计算中至关重要，这既源于其广泛的适用性，也因为对于基础且高度实用的问题，存在非常高效的计算方法。特别是，快速傅里叶变换（FFT）是解决许多信号处理问题的重要算法。此外，它也是所有计算领域中最重要的数值算法之一。本章将研究如何将FFT用于频谱分析。但除了这一基本应用外，FFT作为其他算法的组成部分，也被广泛直接或间接地使用。其他信号处理方法，如卷积、相关分析和线性滤波器，也有广泛应用，特别是在控制理论等工程领域。

本章将讨论使用SciPy库进行频谱分析和线性滤波器的基本应用。

## 导入模块

本章主要使用SciPy库中的`fftpack`和`signal`模块。与使用SciPy库的其他模块一样，我们使用以下模式导入模块。

```
In [1]: from scipy import fftpack
In [2]: from scipy import signal
```

我们还在一个示例中使用SciPy的`io.wavfile`模块来读写WAV音频文件。我们按以下方式导入此模块。

```
In [3]: import scipy.io.wavfile
In [4]: from scipy import io
```

对于基本的数值计算和图形绘制，我们还需要NumPy、Pandas和Matplotlib库。

```
In [5]: import numpy as np
In [6]: import pandas as pd
In [7]: import matplotlib.pyplot as plt
In [8]: import matplotlib as mpl
```

## 频谱分析

让我们从频谱分析开始探索信号处理。频谱分析是傅里叶变换的一个基本应用，傅里叶变换是一种数学积分变换，它允许我们将信号从时域（描述为时间的函数）转换到频域（描述为频率的函数）。信号的频域表示有许多用途，例如，提取信号的主导频率分量等特征、对信号应用滤波器以及求解微分方程（参见第9章），仅举几例。

### 傅里叶变换

以下是连续信号$f(t)$的傅里叶变换$F(v)$的数学表达式：¹

$$F(v) = \int_{-\infty}^{\infty} f(t)e^{-2\pi ivt} dt,$$

逆傅里叶变换由下式给出：

$$f(t) = \int_{-\infty}^{\infty} F(v)e^{2\pi ivt} dv.$$

这里$F(v)$是信号$f(t)$的复数值幅度谱，$v$是频率。从$F(v)$，我们可以计算其他类型的谱，例如功率谱$|F(v)|^2$。在此公式中，$f(t)$是具有无限持续时间的连续信号。在实际应用中，我们通常更感兴趣的是使用有限时间持续时间内的有限数量样本来近似$f(t)$函数。例如，我们可能在时间间隔$t \in [0, T]$内的$N$个均匀间隔点上对$f(t)$进行采样，得到一个样本序列，我们记为$(x_0, x_1, \dots, x_N)$。上文所示的连续傅里叶变换可以适用于离散情况：均匀间隔样本序列的离散傅里叶变换（DFT）如下：

$$X_k = \sum_{n=0}^{N-1} x_n e^{-2\pi ink/N}.$$

类似地，我们有逆DFT：

$$x_n = \frac{1}{N} \sum_{k=0}^{N-1} X_k e^{2\pi ink/N},$$

其中$X_k$是样本$x_n$的离散傅里叶变换，$k$是频率箱编号，可以与实际频率相关联。样本序列的DFT可以使用快速傅里叶变换（FFT）算法非常高效地计算。SciPy的`fftpack`模块²提供了FFT算法的实现。`fftpack`模块包含适用于各种情况的FFT函数。这里，我们重点演示`fft`和`ifft`函数以及`fftpack`模块中几个辅助函数的用法。然而，表17-1中所有FFT函数的通用用法是相似的。

¹ 傅里叶变换有几种替代定义，它们在指数中的系数和变换积分的归一化方面有所不同。

² FFT也在NumPy的`fft`模块中实现。它提供的函数与我们这里使用的`scipy.fftpack`基本相同。通常，当SciPy和NumPy提供相同的功能时，如果可用，通常首选使用SciPy，当SciPy不可用时再回退到NumPy实现。

表17-1. SciPy中fftpack模块选定函数摘要

| 函数 | 描述 |
| :--- | :--- |
| fft, ifft | 实值或复值信号的通用FFT和逆FFT。结果频谱是复数值。 |
| rfft, irfft | 实值信号的FFT和逆FFT。 |
| dct, idct | 离散余弦变换（DCT）及其逆变换。 |
| dst, idst | 离散正弦变换（DST）及其逆变换。 |
| fft2, ifft2, fftn, ifftn | 复值信号的二维和N维FFT及其逆变换。 |
| fftshift, ifftshift, rfftshift, irfftshift | 分别移动fft和rfft产生的结果向量中的频率箱，使得频谱排列方式为零频率分量位于数组中间。 |
| fftfreq | 计算fft返回结果中FFT箱对应的频率。 |

有关每个函数的详细用法，包括其参数和返回值，请参阅它们的文档字符串，例如，可以使用`help(fftpack.fft)`获取。

DFT以离散样本作为输入，输出离散频谱。为了能够将DFT用于原本连续的过程，我们首先必须使用采样将信号简化为离散值。根据采样定理，带宽为B（即信号不包含高于B的频率）的连续信号可以完全从采样频率$f_s \geq 2B$的离散样本中重建。这是信号处理中的一个重要结果，因为它告诉我们在什么情况下我们可以处理离散信号而非连续信号。它允许我们在测量连续过程时确定合适的采样率，因为通常可以知道或大致猜测过程的带宽，例如，从物理角度推断。虽然采样率决定了我们可以用离散傅里叶变换描述的最大频率，但频率空间中样本的间隔由总采样时间T决定，或者在采样频率确定后，等效地由样本点数决定，$T = N/f_s$。

作为一个入门示例，考虑一个模拟信号，它在正态分布的噪声基底上叠加了1 Hz和22 Hz的纯正弦分量。我们首先定义一个`signal_samples`函数来生成该信号的带噪样本。

```
In [9]: def signal_samples(t):
   ...:     return (2 * np.sin(2 * np.pi * t) + 3 * np.sin(22 * 2 * np.pi * t) +
   ...:             2 * np.random.randn(*np.shape(t)))
```

我们可以通过调用此函数并传入一个包含采样时间的数组作为参数来获得一个样本向量。假设我们对该信号高达30 Hz的频率频谱感兴趣。那么我们需要选择采样频率$f_s = 60$ Hz，如果我们想要获得分辨率为$\Delta f = 0.01$ Hz的频谱，我们需要收集至少$N = f_s/\Delta f = 6000$个样本，对应于采样周期$T = N/f_s = 100$秒。

```
In [10]: B = 30.0
In [11]: f_s = 2 * B
In [12]: delta_f = 0.01
In [13]: N = int(f_s / delta_f); N
```

## 第17章 ■ 信号处理

```
Out[13]: 6000
In [14]: T = N / f_s; T
Out[14]: 100.0
```

接下来，我们通过创建一个包含采样时间的`t`数组，然后用它来评估`signal_samples`函数，从而在时间上均匀分布的N个点对信号函数进行采样。

```
In [15]: t = np.linspace(0, T, N)
In [16]: f_t = signal_samples(t)
```

生成的信号如图17-1所示。在整个采样时间内以及较短的时间段内观察，信号都相当嘈杂，当在时域中观察时，添加的随机噪声大部分掩盖了纯正弦信号。

```
In [17]: fig, axes = plt.subplots(1, 2, figsize=(8, 3), sharey=True)
...: axes[0].plot(t, f_t)
...: axes[0].set_xlabel("time (s)")
...: axes[0].set_ylabel("signal")
...: axes[1].plot(t, f_t)
...: axes[1].set_xlim(0, 5)
...: axes[1].set_xlabel("time (s)")
```

![](img/c21a613daf57e966c53c70908dccca0c_421_0.png)

图17-1. 带有随机噪声的模拟信号。左侧为完整信号，右侧为早期时间的放大图

为了揭示信号中的正弦分量，我们可以使用FFT来计算信号的频谱（或者换句话说，其频域表示）。我们通过对离散样本数组`f_t`应用`fft`函数来获得信号的离散傅里叶变换。

```
In [18]: F = fftpack.fft(f_t)
```

结果是一个`F`数组，它包含由采样率和样本数量决定的频率处的频谱频率分量。在计算这些频率时，使用`fftfreq`辅助函数很方便，它以样本数量和连续样本之间的时间间隔作为参数，并返回一个与`F`大小相同的数组，其中包含与每个频率箱对应的频率。

```
In [19]: f = fftpack.fftfreq(N, 1.0/f_s)
```

`fft`函数返回的幅度值的频率箱包含正频率和负频率，最高可达对应于采样率一半的频率，$f_s/2$。对于实值信号，频谱在正频率和负频率处是对称的，因此我们通常只对正频率分量感兴趣。使用频率数组`f`，我们可以方便地创建一个掩码，用于提取对应于我们感兴趣的频率的那部分频谱。这里，我们创建一个用于选择正频率分量的掩码。

```
In [20]: mask = np.where(f >= 0)
```

正频率分量的频谱如图17-2所示。顶部面板包含整个正频率频谱，并以对数刻度绘制，以增加信号和噪声之间的对比度。我们可以看到在1 Hz和22 Hz附近有尖锐的峰值，对应于信号中的正弦分量。这些峰值在频谱的噪声基底中脱颖而出。尽管噪声掩盖了时域信号中的正弦分量，但我们可以在频域表示中检测到它们的存在。图17-2中的两个下面板分别显示了1 Hz和22 Hz处两个峰值的放大图。

```
In [21]: fig, axes = plt.subplots(3, 1, figsize=(8, 6))
    ...: axes[0].plot(f[mask], np.log(abs(F[mask])))
    ...: axes[0].plot(B, 0, 'r*', markersize=10)
    ...: axes[0].set_ylabel("$\log(|F|)$", fontsize=14)
    ...: axes[1].plot(f[mask], abs(F[mask])/N)
    ...: axes[1].set_xlim(0, 2)
    ...: axes[1].set_ylabel("$|F|/N$", fontsize=14)
    ...: axes[2].plot(f[mask], abs(F[mask])/N)
    ...: axes[2].set_xlim(21, 23)
    ...: axes[2].set_xlabel("frequency (Hz)", fontsize=14)
    ...: axes[2].set_ylabel("$|F|/N$", fontsize=14)
```

![](img/c21a613daf57e966c53c70908dccca0c_423_0.png)

### 频域滤波

就像我们可以使用FFT函数`fft`从时域信号计算频域表示一样，我们也可以使用逆FFT函数`ifft`从频域表示计算时域信号。例如，对`F`数组应用`ifft`函数可以重建`f_t`数组。在应用逆变换之前修改频谱，使我们能够实现频域滤波器。例如，在频谱中仅选择低于2 Hz的频率，相当于应用一个2 Hz的低通滤波器，它抑制信号中的高频分量（在这种情况下高于2 Hz）。

```
In [22]: F_filtered = F * (abs(f) < 2)
In [23]: f_t_filtered = fftpack.ifft(F_filtered)
```

对滤波后的信号计算逆FFT，得到一个没有高频振荡的时域信号，如图17-3所示。这个简单的例子总结了许多频域滤波器的本质。本章后面将介绍信号处理分析中常用的多种滤波器类型中的一部分。

```
In [24]: fig, ax = plt.subplots(figsize=(8, 3))
...: ax.plot(t, f_t, label='original')
...: ax.plot(t, f_t_filtered.real, color="red", lw=3, label='filtered')
...: ax.set_xlim(0, 10)
...: ax.set_xlabel("time (s)")
...: ax.set_ylabel("signal")
...: ax.legend()
```

![](img/c21a613daf57e966c53c70908dccca0c_424_0.png)

**图17-3.** 原始时域信号和对信号的频域表示应用低通滤波器后重建的信号

### 加窗

在上一节中，我们直接对信号应用了FFT。这可以给出可接受的结果，但通常可以通过在应用FFT之前对信号应用*窗函数*来进一步提高频谱的质量和对比度。窗函数是一种函数，当与信号相乘时，会调制其幅度，使其在采样持续时间的开始和结束处趋近于零。有许多可能的窗函数，SciPy的`signal`模块提供了许多常见窗函数的实现，包括Blackman函数、Hann函数、Hamming函数、高斯窗函数（具有可变标准差）和Kaiser窗函数。³这些函数都绘制在图17-4中。该图显示，虽然所有这些窗函数略有不同，但整体形状非常相似。

```
In [25]: fig, ax = plt.subplots(1, 1, figsize=(8, 3))
...: N = 100
...: ax.plot(signal.blackman(N), label="Blackman")
...: ax.plot(signal.hann(N), label="Hann")
...: ax.plot(signal.hamming(N), label="Hamming")
...: ax.plot(signal.gaussian(N, N/5), label="Gaussian (std=N/5)")
...: ax.plot(signal.kaiser(N, 7), label="Kaiser (beta=7)")
...: ax.set_xlabel("n")
...: ax.legend(loc=0)
```

³还有其他几种窗函数可用。有关完整列表，请参阅`scipy.signal`模块的文档字符串。

![](img/c21a613daf57e966c53c70908dccca0c_425_0.png)

不同的窗函数都具有略微不同的特性和目标，但在大多数情况下，它们可以互换使用。窗函数的主要目的是减少相邻频率箱之间的频谱泄漏，当信号包含周期不能被采样周期整除的分量时，在离散傅里叶变换计算中会发生这种情况。因此，具有此类频率的信号分量无法在采样周期内恰好容纳整数个周期。由于离散傅里叶变换假设信号是周期性的，因此在周期边界处产生的不连续性可能导致频谱泄漏。将信号与窗函数相乘可以减少这个问题。或者，我们可以增加采样点（增加采样周期）以获得更高的频率分辨率，但这可能并不总是可行的。

为了了解如何在对时间序列信号应用FFT之前使用窗函数，让我们考虑第12章中我们看过的室外温度测量数据。首先，我们使用Pandas库加载数据集，并使用`fillna`方法将其重新采样为均匀间隔的小时样本，以聚合元素。

```
In [26]: df = pd.read_csv('temperature_outdoor_2014.tsv', delimiter="\t",
    ...:                 names=["time", "temperature"])
In [27]: df.time = (pd.to_datetime(df.time.values, unit="s").
    ...:           tz_localize('UTC').tz_convert('Europe/Stockholm'))
In [28]: df = df.set_index("time")
In [29]: df = df.resample("H").ffill()
In [30]: df = df[(df.index >= "2014-04-01")*(df.index < "2014-06-01")].dropna()
```

一旦Pandas数据框创建并处理完毕，我们提取底层的NumPy数组，以便能够使用`fftpack`模块处理时间序列数据。

```
In [31]: time = df.index.astype('int64')/1.0e9
In [32]: temperature = df.temperature.values
```

现在，我们希望在计算FFT之前，对数组`temperature`中的数据应用窗函数。这里，我们使用Blackman窗函数，它在SciPy的`signal`模块中作为`blackman`函数可用。作为窗函数的参数，我们需要传递样本数组的长度，它返回一个相同长度的数组。

```
In [33]: window = signal.blackman(len(temperature))
```

要应用窗函数，我们将其与包含时域信号的数组相乘，并将结果用于后续的FFT计算。然而，在对加窗后的温度信号进行FFT之前，我们首先绘制原始温度时间序列和加窗版本。结果如图17-5所示。将时间序列与窗函数相乘的结果是，信号在采样周期边界附近趋近于零。它可以被视为一个在周期边界处具有平滑过渡的周期性函数，因此，加窗信号的FFT具有更好的特性。

```python
In [34]: temperature_windowed = temperature * window
In [35]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: ax.plot(df.index, temperature, label="original")
    ...: ax.plot(df.index, temperature_windowed, label="windowed")
    ...: ax.set_ylabel("temperature", fontsize=14)
    ...: ax.legend(loc=0)
```

![](img/c21a613daf57e966c53c70908dccca0c_426_0.png)

图17-5. 加窗与原始温度时间序列信号

准备好加窗信号后，其余的频谱分析将按之前的方式进行：我们可以使用`fft`函数计算频谱，并使用`fftfreq`函数计算每个频率箱对应的频率。

```python
In [36]: data_fft_windowed = fftpack.fft(temperature_windowed)
In [37]: f = fftpack.fftfreq(len(temperature), time[1]-time[0])
```

在这里，我们还通过从数组`f`创建一个掩码数组来选择正频率，并绘制得到的正频率频谱，如图17-6所示。它显示了在对应于1天（1/86,400 Hz）的频率及其高次谐波（2/86,400 Hz, 3/86,400 Hz等）处的峰值。

```python
In [38]: mask = f > 0
In [39]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: ax.set_xlim(0.000005, 0.00004)
    ...: ax.axvline(1./86400, color='r', lw=0.5)
    ...: ax.axvline(2./86400, color='r', lw=0.5)
    ...: ax.axvline(3./86400, color='r', lw=0.5)
    ...: ax.plot(f[mask], np.log(abs(data_fft_windowed[mask])), lw=2)
    ...: ax.set_ylabel("$\log|F|$", fontsize=14)
    ...: ax.set_xlabel("frequency (Hz)", fontsize=14)
```

## 第17章 ■ 信号处理

![](img/c21a613daf57e966c53c70908dccca0c_427_0.png)

为了从给定的样本集中获得最准确的频谱，通常建议在应用FFT之前对时域信号应用窗函数。SciPy中可用的大多数窗函数可以互换使用，窗函数的选择通常并不关键。一个流行的选择是Blackman窗函数，它旨在最小化频谱泄漏。有关不同窗函数特性的更多信息，请参阅S. Smith所著的*《The Scientist and Engineer's Guide to Digital Signal Processing》*第9章。

### 频谱图

作为本节频谱分析的最后一个例子，让我们分析从吉他采样的音频信号的频谱。首先，我们使用SciPy库中的`io.wavfile.read`函数从`guitar.wav`文件加载采样数据。

```python
In [40]: sample_rate, data = io.wavfile.read("guitar.wav")
```

`io.wavfile.read`函数返回一个包含采样率`sample_rate`和一个包含音频强度的NumPy数组的元组。对于这个特定文件，我们得到44.1 kHz的采样率，并且音频信号是以立体声录制的，这由一个具有两个通道的数据数组表示。每个通道包含1,181,625个样本。

```python
In [41]: sample_rate
Out[41]: 44100
In [42]: data.shape
Out[42]: (1181625, 2)
```

在这里，我们只关心分析单个音频通道，因此我们对两个通道取平均值以获得单声道信号。

```python
In [43]: data = data.mean(axis=1)
```

本例中使用的数据来自 https://www.freesound.org/people/guitarguy1985/sounds/52047。

我们可以通过将样本数除以采样率来计算音频录制的总时长。结果表明，录制时长约为26.8秒。

```python
In [44]: data.shape[0] / sample_rate
Out[44]: 26.79421768707483
```

通常，我们喜欢分段计算信号的频谱，而不是一次性计算整个信号的频谱，例如，如果信号的性质在长时间尺度上随时间变化，但在短时间尺度上包含近乎周期性的分量。对于音乐来说尤其如此，从人类感知的角度来看（亚秒时间尺度），它在短时间尺度上可以被认为是近乎周期性的，但在更长的时间尺度上会发生变化。在吉他样本中，我们希望在时域信号上应用滑动窗口进行FFT。结果是一个依赖于时间的频谱，通常在音乐设备和应用程序中可视化为均衡器图。另一种方法是使用二维热图可视化依赖于时间的频谱，在此上下文中称为频谱图。以下计算吉他样本的频谱图。

在进行频谱图可视化之前，我们计算样本一小部分的频谱。让我们首先确定完整数组中的样本数。如果我们想一次分析0.5秒，我们可以使用采样率来计算要使用的样本数。

```python
In [45]: N = int(sample_rate/2.0) # half a second -> 22050 samples
```

接下来，给定样本数和采样率，我们可以计算即将进行的FFT计算结果的频率箱对应的频率`f`，以及时域信号中每个样本的采样时间`t`。我们还创建一个频率掩码，用于选择小于1000 Hz的正频率，这将在稍后用于选择计算频谱的子集。

```python
In [46]: f = fftpack.fftfreq(N, 1.0/sample_rate)
In [47]: t = np.linspace(0, 0.5, N)
In [48]: mask = (f > 0) * (f < 1000)
```

接下来，我们从完整样本数组`data`中提取前N个样本，并应用`fft`函数。

```python
In [49]: subdata = data[:N]
In [50]: F = fftpack.fft(subdata)
```

时域和频域信号如图17-7所示。左侧面板中的时域信号在第一根吉他弦被拨动之前开始时为零。频域频谱显示了几个对应于吉他产生的不同音调的主导频率。

```python
In [51]: fig, axes = plt.subplots(1, 2, figsize=(12, 3))
    ...: axes[0].plot(t, subdata)
    ...: axes[0].set_ylabel("signal", fontsize=14)
    ...: axes[0].set_xlabel("time (s)", fontsize=14)
    ...: axes[1].plot(f[mask], abs(F[mask]))
    ...: axes[1].set_ylabel("$|F|$", fontsize=14)
    ...: axes[1].set_xlabel("Frequency (Hz)", fontsize=14)
```

## 第17章 ■ 信号处理

![](img/c21a613daf57e966c53c70908dccca0c_429_0.png)

图17-7. 吉他声音半秒时长样本的信号和频谱

下一步是对完整样本数组中的连续片段重复分析。频谱的时间演变可以可视化为频谱图，其中x轴为频率，y轴为时间。为了能够使用Matplotlib的`imshow`函数绘制频谱图，我们创建一个二维NumPy数组`spectrogram_data`来存储连续样本片段的频谱。`spectrogram_data`数组的形状为`(n_max, f_values)`，其中`n_max`是样本数组`data`中长度为N的片段数，`f_values`是频率箱的数量，这些频率箱的频率满足用于计算`mask`的条件（小于1000 Hz的正频率）。

```python
In [52]: n_max = int(data.shape[0] / N)
In [53]: f_values = np.sum(mask)
In [54]: spectogram_data = np.zeros((n_max, f_values))
```

为了提高生成的频谱图的对比度，我们在计算FFT之前对每个样本数据子集应用Blackman窗函数。这里，我们选择Blackman窗函数是因为其减少频谱泄漏的特性，但许多其他窗函数也能给出类似的结果。窗数组的长度必须与`subdata`数组的长度相同，因此我们将其长度参数传递给Blackman函数。

```python
In [55]: window = signal.blackman(len(subdata))
```

最后，我们可以通过循环遍历大小为N的数组切片来计算样本中每个片段的频谱，应用窗函数，计算FFT，并将我们感兴趣的频率的结果子集存储在`spectrogram_data`数组中。

```python
In [56]: for n in range(0, n_max):
    ...:     subdata = data[(N * n):(N * (n + 1))]
    ...:     F = fftpack.fft(subdata * window)
    ...:     spectogram_data[n, :] = np.log(abs(F[mask]))
```

当`spectrogram_data`数组计算完成后，我们可以使用Matplotlib的`imshow`函数可视化频谱图。结果如图17-8所示。

```python
In [57]: fig, ax = plt.subplots(1, 1, figsize=(8, 6))
    ...: p = ax.imshow(spectogram_data, origin='lower',
    ...:               extent=(0, 1000, 0, data.shape[0] / sample_rate),
    ...:               aspect='auto',
    ...:               cmap=mpl.cm.RdBu_r)
    ...: cb = fig.colorbar(p, ax=ax)
```

## 信号滤波器

信号处理的主要目标之一是操纵和变换时域或空域信号，以改变其特性。典型应用包括降噪、音频信号中的音效处理，以及图像数据中的模糊、锐化、对比度增强和色彩平衡调整等效果。许多常见的变换可以实现为作用于信号频域表示的滤波器，例如通过抑制特定频率分量。上一节介绍了一个低通滤波器的例子，我们通过对信号进行傅里叶变换、去除高频分量，最后进行逆傅里叶变换来获得新的时域信号。通过这种方法，我们可以实现任意的频率滤波器，但不一定能将其实时应用于流式信号，因为它们需要缓冲足够的样本才能执行离散傅里叶变换。在许多应用中，需要应用滤波器并连续变换信号，例如在传输过程中处理信号或处理实时音频信号时。

### 卷积滤波器

某些频率滤波器可以直接在时域中使用信号与表征滤波器的函数的卷积来实现。傅里叶变换的一个重要性质是，两个函数（例如信号的频谱和滤波器形状函数）乘积的（逆）傅里叶变换是这两个函数（逆）傅里叶变换的卷积。因此，如果我们想将滤波器 $H_k$ 应用于信号 $x_n$ 的频谱 $X_k$，我们可以改为计算 $x_n$ 与 $h_n$ 的卷积，其中 $h_n$ 是滤波器函数 $H_k$ 的逆傅里叶变换。通常，我们可以将卷积形式的滤波器写为：

$$y_n = \sum_{k=-\infty}^{\infty} x_k h_{n-k},$$

其中 $x_k$ 是输入，$y_n$ 是输出，$h_{n-k}$ 是表征滤波器的卷积核。注意，在这种一般形式中，时间步 $n$ 处的信号 $y_n$ 同时依赖于输入 $x_k$ 的早期值和后期值。为了说明这一点，让我们回到本章的第一个例子，我们对一个包含 1 Hz 和 22 Hz 分量的模拟信号应用了低通滤波器。该例子对信号进行了傅里叶变换，并将其频谱与一个抑制所有高频分量的阶跃函数相乘。最后，我们将信号逆傅里叶变换回时域。结果是原始噪声信号的平滑版本（见图 17-3）。使用卷积的另一种方法是，对滤波器 H 的频率响应函数进行逆傅里叶变换，并将结果 h 作为核，与原始时域信号 f_t 进行卷积。

```
In [58]: t = np.linspace(0, T, N)
In [59]: f_t = signal_samples(t)
In [60]: H = abs(f) < 2
In [61]: h = fftpack.fftshift(fftpack.ifft(H))
In [62]: f_t_filtered_conv = signal.convolve(f_t, h, mode='same')
```

为了执行卷积，使用了 SciPy 中 signal 模块的 convolve 函数。它接受两个包含要计算卷积的信号的 NumPy 数组作为参数。使用可选的关键字参数 mode，我们可以将输出数组的大小设置为与第一个输入相同（mode='full'），或者仅包含不依赖于零填充的元素（mode='valid'）。这里，我们使用 mode='same'，以便轻松地将结果与原始信号 f_t 进行比较和绘图。应用此卷积滤波器的结果 f_t_filtered_conv 如图 17-9 所示，同时显示了使用 fft 和 ifft 以及修改后的频谱（f_t_filtered）计算的相应结果。正如预期的那样，两种方法给出了相同的结果。

```
In [63]: fig = plt.figure(figsize=(8, 6))
    ...: ax = plt.subplot2grid((2,2), (0,0))
    ...: ax.plot(f, H)
    ...: ax.set_xlabel("frequency (Hz)")
    ...: ax.set_ylabel("Frequency filter")
    ...: ax.set_ylim(0, 1.5)
    ...: ax = plt.subplot2grid((2,2), (0,1))
    ...: ax.plot(t - t[-1]/2.0, h.real)
    ...: ax.set_xlabel("time (s)")
    ...: ax.set_ylabel("convolution kernel")
    ...: ax = plt.subplot2grid((2,2), (1,0), colspan=2)
    ...: ax.plot(t, f_t, label='original', alpha=0.25)
    ...: ax.plot(t, f_t_filtered.real, 'r', lw=2,
    ...:          label='filtered in frequency domain')
    ...: ax.plot(t, f_t_filtered_conv.real, 'b--', lw=2,
    ...:          label='filtered with convolution')
    ...: ax.set_xlim(0, 10)
    ...: ax.set_xlabel("time (s)")
    ...: ax.set_ylabel("signal")
    ...: ax.legend(loc=2)
```

**图 17-9。** *左上：频率滤波器。右上：对应于频率滤波器的卷积核（其逆离散傅里叶变换）。下方：通过卷积应用的简单低通滤波器*

### FIR 和 IIR 滤波器

在卷积滤波器的例子中，使用卷积来实现滤波器而不是依次调用 `fft`、修改频谱、再调用 `ifft`，并没有计算上的优势。这里的卷积通常比额外的 FFT 变换计算成本更高，而且 SciPy 的 signal 模块甚至提供了一个 `fftconvolve` 函数，它使用 FFT 及其逆变换来实现卷积。此外，滤波器的卷积核具有许多不理想的特性，例如非因果性，即输出信号依赖于未来的输入值（见图 17-9 右上角面板）。然而，卷积类滤波器的重要特例可以使用专用的数字信号处理器（DSP）和通用处理器高效实现。

这类滤波器的一个重要家族是*有限脉冲响应*（FIR）滤波器，其形式为 $y_n = \sum_{k=0}^{M} b_k x_{n-k}$。

这种时域滤波器是因果的，因为输出 $y_n$ 仅依赖于早期时间步的输入值。

另一种类似的滤波器是*无限脉冲响应*（IIR）滤波器，其形式可以写为 $a_0 y_n = \sum_{k=0}^{M} b_k x_{n-k} - \sum_{k=1}^{N} a_k y_{n-k}$。这严格来说不是卷积，因为它在计算新的输出值时还包含了*输出*的过去值（一个反馈项）。但它的形式仍然相似。FIR 和 IIR 滤波器都可以用于根据信号和输出的近期历史来评估新的输出值，因此，如果我们知道 $b_k$ 和 $a_k$ 的有限值序列，就可以在时域中顺序评估它们。

给定一组滤波器特性要求来计算 $b_k$ 和 $a_k$ 的值被称为滤波器设计。SciPy 的 signal 模块为此提供了许多函数。例如，使用 `firwin` 函数，我们可以根据带边界频率计算 FIR 滤波器的 $b_k$ 系数，例如滤波器从通带过渡到阻带（对于低通滤波器）的频率。`firwin` 函数将 $a_k$ 序列中的值的数量作为第一个参数（在此上下文中也称为*抽头数*）。第二个参数 `cutoff` 定义了以奈奎斯特频率（采样率的一半）为单位的低通过渡频率。奈奎斯特频率的尺度可以使用 `nyq` 参数可选地设置，默认为 1。最后，我们可以使用 `window` 参数指定要使用的窗函数类型。

```
In [64]: n = 101
In [65]: f_s = 1 / 3600
In [66]: nyq = f_s/2
In [67]: b = signal.firwin(n, cutoff=nyq/12, nyq=nyq, window="hamming")
```

结果是定义 FIR 滤波器的系数序列 $b_k$，可用于通过时域卷积实现滤波器。给定系数 $b_k$，我们可以使用 `signal` 模块中的 `freqz` 函数评估滤波器的幅度和相位响应。它返回包含频率和相应复数值频率响应的数组，适合用于绘图，如图 17-10 所示。

```
In [68]: f, h = signal.freqz(b)
In [69]: fig, ax = plt.subplots(1, 1, figsize=(12, 3))
    ...: h_ampl = 20 * np.log10(abs(h))
    ...: h_phase = np.unwrap(np.angle(h))
    ...: ax.plot(f/max(f), h_ampl, 'b')
    ...: ax.set_ylim(-150, 5)
```

## 第17章 ■ 信号处理

图17-10所示的低通滤波器旨在通过频率低于 $f_s/24$（用竖线标出）的信号，并抑制更高频率的信号分量。通带和阻带之间有限的过渡区域，以及截止频率之上不完美的抑制，是我们为了能够以FIR形式表示滤波器而必须付出的代价。FIR滤波器的精度可以通过增加系数 $b_k$ 的数量来提高，但这会以更高的计算复杂度为代价。

给定系数 $b_k$ 的FIR滤波器，以及给定系数 $b_k$ 和 $a_k$ 的IIR滤波器，其效果可以使用 `signal` 模块中的 `lfilter` 函数来评估。该函数的第一个参数期望接收包含系数 $b_k$ 的数组，第二个参数则接收IIR滤波器中包含系数 $a_k$ 的数组，或在FIR滤波器中接收标量1。函数的第三个参数是输入信号数组，返回值是滤波器的输出。例如，我们可以使用以下代码将我们在前文中创建的FIR滤波器应用于包含每小时温度测量值的数组 `temperature`。

```
In [70]: temperature_filt = signal.lfilter(b, 1, temperature)
```

将低通FIR滤波器应用于信号的效果是通过消除高频振荡来平滑函数，如图17-11所示。实现类似结果的另一种方法是应用移动平均滤波器，其输出是几个附近输入值的加权平均值或中位数。`signal` 模块中的 `medfilt` 函数对给定的输入信号应用中位数滤波器，使用函数第二个参数指定的过去附近值的数量。

```
In [71]: temperature_median_filt = signal.medfilt(temperature, 25)
```

将FIR低通滤波器和中位数滤波器应用于每小时温度测量数据集的结果如图17-11所示。请注意，FIR滤波器的输出相对于原始信号有一个时间延迟，该延迟对应于FIR滤波器中的抽头数。使用 `medfilt` 实现的中位数滤波器不受此问题影响，因为它同时使用过去和未来的值进行计算，使其成为非因果滤波器，无法在流式输入数据上实时评估。

```
In [72]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: ax.plot(df.index, temperature, label="original", alpha=0.5)
    ...: ax.plot(df.index, temperature_filt, color="red", lw=2, label="FIR")
    ...: ax.plot(df.index, temperature_median_filt, color="green", lw=2,
    ...:         label="median filer")
    ...: ax.set_ylabel("temperature", fontsize=14)
    ...: ax.legend(loc=0)
```

要设计IIR滤波器，我们可以使用 `signal` 模块中的 `iirdesign` 函数，或者使用众多预定义的IIR滤波器类型之一，包括巴特沃斯滤波器（`signal.butter`）、I型和II型切比雪夫滤波器（`signal.cheby1` 和 `signal.cheby2`）以及椭圆滤波器（`signal.ellip`）。例如，我们可以使用以下代码创建一个巴特沃斯高通滤波器，允许频率高于临界频率 7/365 Hz 的信号通过，同时抑制较低频率。

```
In [73]: b, a = signal.butter(2, 7/365.0, btype='high')
```

该函数的第一个参数是巴特沃斯滤波器的阶数，第二个参数是滤波器的临界频率（在此频率处，滤波器从 `bandstop` 功能转变为 `bandpass` 功能）。对于此示例，可选参数 `btype` 可用于指定滤波器是低通滤波器（`low`）还是高通滤波器（`high`）。更多选项在函数的文档字符串中描述：例如，参见 `help(signal.butter)`。输出 `a` 和 `b` 分别是定义IIR滤波器的 $a_k$ 和 $b_k$ 系数。这里，我们计算了一个二阶巴特沃斯滤波器，因此 `a` 和 `b` 各有三个元素。

```
In [74]: b
Out[74]: array([ 0.95829139, -1.91658277,  0.95829139])
In [75]: a
Out[75]: array([ 1.        , -1.91484241,  0.91832314])
```

像之前一样，我们可以将滤波器应用于输入信号（这里，我们再次以每小时温度数据集为例）。

```
In [76]: temperature_iir = signal.lfilter(b, a, temperature)
```

或者，我们可以使用 `filtfilt` 函数应用滤波器，该函数在时间上正向和反向应用滤波器，从而得到一个非因果滤波器。

```
In [77]: temperature_filtfilt = signal.filtfilt(b, a, temperature)
```

两种滤波器的结果如图17-12所示。消除低频分量使时间序列去趋势，只保留高频振荡和波动。因此，滤波后的信号可以被视为测量原始信号的波动性。这个例子突显了春季月份（三月、四月和五月）的日变化比冬季月份（一月和二月）更大。

```
In [78]: fig, ax = plt.subplots(figsize=(8, 3))
    ...: ax.plot(df.index, temperature, label="original", alpha=0.5)
    ...: ax.plot(df.index, temperature_iir, color="red", label="IIR filter")
    ...: ax.plot(df.index, temperature_filtfilt, color="green",
    ...:         label="filtfilt filtered")
    ...: ax.set_ylabel("temperature", fontsize=14)
    ...: ax.legend(loc=0)
```

这些技术可以直接应用于音频和图像数据。例如，要将滤波器应用于吉他样本的音频信号，我们可以使用 `lfilter` 函数。FIR滤波器的系数 $b_k$ 有时可以手动构建。例如，要应用简单的回声效果，我们可以创建一个FIR滤波器，该滤波器以一定的时间延迟重复过去的信号：$y_n = x_n + x_{n-N}$，其中 $N$ 是以时间步为单位的时间延迟。相应的系数 $b_k$ 很容易构建，并可以应用于音频信号 `data`。

```
In [79]: b = np.zeros(10000)
    ...: b[0] = b[-1] = 1
    ...: b /= b.sum()
In [80]: data_filt = signal.lfilter(b, 1, data)
```

要收听修改后的音频信号，我们可以使用SciPy中 `io.wavfile` 模块的 `write` 函数将其写入WAV文件。

```
In [81]: io.wavfile.write("guitar-echo.wav", sample_rate,
       ...:                np.vstack([data_filt, data_filt]).T.astype(np.int16))
```

类似地，我们可以使用 `signal` 模块中的工具实现多种类型的图像处理滤波器。SciPy还提供了一个 `ndimage` 模块，其中包含许多常见的图像操作函数和专门为二维图像数据应用而设计的滤波器。Scikit-Image库[^5]为Python中的图像处理提供了更高级的框架。

## 总结

信号处理是一个广泛的领域，在科学和工程的大多数领域都有应用。因此，本章仅涵盖了信号处理的一些基本应用，重点介绍了使用Python及其科学计算生态系统中的库和工具，以计算方法处理此类问题的方法。特别是，本章探讨了使用快速傅里叶变换对时间相关信号进行频谱分析，以及使用SciPy库中的 `signal` 模块设计和应用线性滤波器。

## 延伸阅读

要全面回顾信号处理理论，请参阅Steven Smith（1999）的《The Scientist and Engineer's Guide to Digital Signal Processing》，可在线查看 [www.dspguide.com/pdfbook.htm](http://www.dspguide.com/pdfbook.htm)。关于面向Python的信号处理讨论，请参阅J. Unpingco的《Python for Signal Processing》（Springer, 2014），其内容可作为IPython笔记本在 [http://nbviewer.org/github/unpingco/Python-for-Signal-Processing](http://nbviewer.org/github/unpingco/Python-for-Signal-Processing) 获取。

## 第18章

## 数据输入与输出

在几乎所有科学计算和数据分析应用中，都需要进行数据输入与输出。这包括加载数据集以及将结果持久化存储到磁盘文件或数据库中。数据的输入与输出是计算工作流中的关键步骤。存储结构化和非结构化数据有许多标准化格式。使用标准化格式的好处显而易见：你可以利用现有的库来读写数据，从而节省时间和精力。在科学和技术计算的工作过程中，通过与同事同行的交流，或从设备、数据库等来源获取数据时，你很可能会遇到各种各样的数据格式。作为计算领域的实践者，无论数据格式如何，都必须高效、无缝地处理数据。这正是本章全部内容都致力于数据输入与输出的原因。

Python 对许多文件格式都有良好的支持。对于处理最常见的格式，存在多种选择。本章将概述在计算应用中使用的数据存储格式，并讨论每种格式适用的典型场景。我们还将介绍用于处理计算中常见数据格式的 Python 库和工具。

数据可以分为几个类别和类型。重要的类别包括结构化数据和非结构化数据，而值可以是分类值（有限值集）、有序值（具有有意义顺序的值）或数值（连续或离散）。值也有类型，如字符串、整数、浮点数等。用于存储或传输数据的数据格式理想情况下应考虑这些概念，以避免数据或元数据的丢失，并且我们经常需要对数据的表示方式进行细粒度的控制。

在计算应用中，我们主要处理结构化数据，例如数组和表格数据。非结构化数据集的例子包括自由格式文本或具有非同质类型的嵌套列表。本章重点介绍用于结构化数据的 CSV 系列格式和 HDF5 格式。在本章末尾，我们将讨论 JSON 格式，这是一种轻量级且灵活的格式，可以存储简单和复杂的数据集，尤其适合存储列表和字典。这种格式非常适合存储非结构化数据。我们还将简要讨论使用 msgpack 格式和 Python 内置的 pickle 格式将对象序列化为可存储数据的方法。

由于数据输入与输出在许多以数据为中心的计算应用中至关重要，已经出现了多个 Python 库来简化和协助处理不同格式的数据以及数据的移动和转换。例如，Blaze 库 (https://blaze.pydata.org) 提供了一个高级接口，用于从不同格式和来源访问数据。在这里，我们主要关注用于读取特定类型文件格式的底层库，这些格式对于存储数值数据和非结构化数据集很有用。然而，我们也鼓励感兴趣的读者探索像 Blaze 这样的高级库。

## 导入模块

本章使用几个不同的库来处理不同类型的数据。首先，我们需要 NumPy 和 Pandas，按照惯例，我们分别将它们导入为 `np` 和 `pd`。

```
In [1]: import numpy as np
In [2]: import pandas as pd
```

我们还使用 Python 标准库中的 `csv` 和 `json` 模块。

```
In [3]: import csv
In [4]: import json
```

为了处理用于数值数据的 HDF5 格式，我们使用 `h5py` 和 `pytables` 库。

```
In [5]: import h5py
In [6]: import tables
```

Parquet 是另一种用于数值数据的格式。我们使用 `pyarrow` 库的 `parquet` 子模块，其导入方式如下。

```
In [7]: import pyarrow.parquet as pq
```

最后，在将对象序列化为可存储数据的背景下，我们探讨 `pickle` 和 `msgpack` 库。

```
In [8]: import pickle
In [9]: import msgpack
```

## 逗号分隔值

逗号分隔值（CSV）是一种直观且定义宽松¹的纯文本文件格式，它简单而有效，广泛用于存储表格数据。在这种格式中，每条记录存储为一行，每个记录字段由分隔符字符（例如逗号）分隔。可选地，每个字段可以用引号括起来，以允许包含分隔符字符的字符串值字段。此外，第一行有时用于存储列名，注释行也很常见。CSV 文件的一个示例如清单 18-1 所示。

**清单 18-1.** 包含注释行、标题行以及混合数值和字符串值数据字段的 CSV 文件示例（数据来源：[www.nhl.com](http://www.nhl.com)）

```
### 2013-2014 / Regular Season / All Skaters / Summary / Points
Rank,Player,Team,Pos,GP,G,A,P,+/-,PIM,PPG,PPP,SHG,SHP,GW,OT,S,S%,TOI/GP,Shift/GP,FO%
1,Sidney Crosby,PIT,C,80,36,68,104,+18,46,11,38,0,0,5,1,259,13.9,21:58,24.0,52.5
2,Ryan Getzlaf,ANA,C,77,31,56,87,+28,31,5,23,0,0,7,1,204,15.2,21:17,25.2,49.0
3,Claude Giroux,PHI,C,82,28,58,86,+7,46,7,37,0,0,7,1,223,12.6,20:26,25.1,52.9
4,Tyler Seguin,DAL,C,80,37,47,84,+16,18,11,25,0,0,8,0,294,12.6,19:20,23.4,41.5
5,Corey Perry,ANA,R,81,43,39,82,+32,65,8,18,0,0,9,1,280,15.4,19:28,23.2,36.0
```

¹ 尽管 RFC 4180 ([http://tools.ietf.org/html/rfc4180](http://tools.ietf.org/html/rfc4180)) 有时被视为非官方规范，但实际上存在许多 CSV 的变体和方言。

CSV 有时也被认为是字符分隔值（character-separated value）的首字母缩写，这反映了 CSV 格式通常指代一系列使用不同字段分隔符的格式。例如，除了逗号，制表符也经常被使用，这种情况下该格式有时被称为 TSV 而不是 CSV。术语分隔符分隔值（delimiter-separated values, DSV）也偶尔被用来指代这些格式。

Python 有多种读写 CSV 格式数据的方式，每种方式都有不同的用途和优点。首先，标准 Python 库包含一个名为 `csv` 的模块，用于读取 CSV 数据。要使用此模块，我们可以调用 `csv.reader` 函数，并将文件句柄作为参数传入。它返回一个类实例，该实例可用作迭代器，将给定 CSV 文件中的行解析为 Python 字符串列表。例如，要将文件 `playerstats-2013-2014.csv`（如清单 18-1 所示）读取为嵌套的字符串列表，我们可以使用以下代码。

```
In [10]: with open("playerstats-2013-2014.csv") as f:
   ....:     csvreader = csv.reader(f)
   ....:     rows = [fields for fields in csvreader]
In [11]: rows[1][1:6]
Out[11]: ['Player', 'Team', 'Pos', 'GP', 'G']
In [12]: rows[2][1:6]
Out[12]: ['Sidney Crosby', 'PIT', 'C', '80', '36']
```

请注意，默认情况下，解析行中的每个字段都是字符串值，即使该字段表示的是数值，例如前面示例中的 80（比赛场次）或 36（进球数）。虽然 `csv` 模块提供了一种灵活的方式来定义自定义 CSV 读取器类，但该模块对于读取具有字符串值字段的 CSV 文件最为方便。

在计算工作中，存储和加载具有数值的数组（如向量和矩阵）是常见的。NumPy 库为此提供了 `np.loadtxt` 和 `np.savetxt` 函数。这些函数接受多个参数来微调要读取或写入的 CSV 格式类型：例如，通过 `delimiter` 参数，我们可以选择用于分隔字段的字符，而 `header` 和 `comments` 参数可用于分别指定标题行和添加在标题之前的注释行。

例如，考虑使用 `np.savetxt` 将一个形状为 (100, 3) 的随机数数组保存到文件 `data.csv`。为了给数据提供一些上下文，我们向文件添加了一个标题和一个注释行，并通过 `delimiter=","` 参数明确请求使用逗号字符作为字段分隔符（默认分隔符是空格字符）。

```
In [13]: data = np.random.randn(100, 3)
In [14]: np.savetxt("data.csv", data, delimiter=",", header="x,y,z",
   ....:            comments="# Random x, y, z coordinates\n")
In [15]: !head -n 5 data.csv
### Random x, y, z coordinates
x,y,z
1.652276634254504772e-01,9.522165919962696234e-01,4.659850998659530452e-01
8.699729536125471174e-01,1.187589118344758443e+00,1.788104702180680405e+00
-8.106725710122602013e-01,2.765616277935758482e-01,4.456864674903074919e-01
```

要将此格式的数据读回 NumPy 数组，我们可以使用 `np.loadtxt` 函数。它接受的参数与 `np.savetxt` 类似：特别是，我们再次将 `delimiter` 参数设置为 `","`，以表示字段由逗号字符分隔。我们还需要使用 `skiprows` 参数跳过文件中的前两行（注释行和标题行），因为它们不包含数值数据。

```
In [16]: data_load = np.loadtxt("data.csv", skiprows=2, delimiter=",")
```

## 第18章 ■ 数据输入与输出

结果是一个新的NumPy数组，等同于使用`np.savetxt`写入`data.csv`文件的原始数组。

```
In [17]: (data == data_load).all()
Out[17]: True
```

请注意，与Python标准库`csv`模块中的CSV读取器不同，默认情况下，NumPy中的`loadtxt`函数会将所有字段转换为数值，结果是一个具有数值数据类型（`float64`）的NumPy数组。

```
In [18]: data_load[1,:]
Out[18]: array([ 0.86997295, 1.18758912, 1.7881047 ])
In [19]: data_load.dtype
Out[19]: dtype('float64')
```

要使用`np.loadtxt`读取包含非数值数据的CSV文件，例如我们在前文中使用Python标准库读取的`playerstats-2013-2014.csv`文件，我们必须使用`dtype`参数显式设置结果数组的数据类型。如果尝试在不设置dtype的情况下读取包含非数值的CSV文件，我们会得到一个错误。

```
In [20]: np.loadtxt("playerstats-2013-2014.csv", skiprows=2, delimiter=",")
---------------------------------------------------------------------------
ValueError: could not convert string to float: b'Sidney Crosby'
```

使用`dtype=bytes`（或`str`或`object`），我们得到一个包含未解析值的NumPy数组。

```
In [21]: data = np.loadtxt("playerstats-2013-2014.csv", skiprows=2, delimiter=",",
   ...:                     dtype=bytes)
In [22]: data[0][1:6]
Out[22]: array([b'Sidney Crosby', b'PIT', b'C', b'80', b'36'], dtype='|S13')
```

或者，如果我们只想读取数值类型的列，可以选择使用`usecols`参数读取列的子集。

```
In [23]: np.loadtxt("playerstats-2013-2014.csv", skiprows=2, delimiter=",",
   ...:             usecols=[6,7,8])
Out[23]: array([[  68.,  104.,   18.],
               [  56.,   87.,   28.],
               [  58.,   86.,    7.],
               [  47.,   84.,   16.],
               [  39.,   82.,   32.]])
```

虽然NumPy的`savetxt`和`loadtxt`函数是可配置且灵活的CSV写入器和读取器，但它们对于全数值数据最为方便。另一方面，Python标准库模块`csv`对于包含字符串值数据的CSV文件最为方便。在Python中读取CSV文件的第三种方法是使用Pandas的`read_csv`函数。该函数的示例在第12章中给出，我们当时用它从TSV格式的数据文件创建Pandas数据框。Pandas中的`read_csv`函数在读取包含数值和字符串值字段的CSV文件时非常方便。在大多数情况下，它会自动确定字段的类型并相应地进行转换。例如，当使用`read_csv`读取`playerstats-2013-2014.csv`文件时，我们获得一个Pandas数据框，其中所有字段都被解析为具有适当类型的列。

```
In [24]: df = pd.read_csv("playerstats-2013-2014.csv", skiprows=1)
In [25]: df = df.set_index("Rank")
In [26]: df[["Player", "GP", "G", "A", "P"]]
Out[26]:
```

| 排名 | 球员 | 场次 | 进球 | 助攻 | 积分 |
|---|---|---|---|---|---|
| 1 | Sidney Crosby | 80 | 36 | 68 | 104 |
| 2 | Ryan Getzlaf | 77 | 31 | 56 | 87 |
| 3 | Claude Giroux | 82 | 28 | 58 | 86 |
| 4 | Tyler Seguin | 80 | 37 | 47 | 84 |
| 5 | Corey Perry | 81 | 43 | 39 | 82 |

使用`DataFrame`实例`df`的`info`方法，我们可以明确看到每列被转换成了什么类型（此处为简洁起见，输出被截断）。

```
In [27]: df.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 5 entries, 1 to 5
Data columns (total 20 columns):
Player      5 non-null object
Team        5 non-null object
Pos         5 non-null object
GP          5 non-null int64
G           5 non-null int64
...
S           5 non-null int64
S%          5 non-null float64
TOI/GP      5 non-null object
Shift/GP    5 non-null float64
FO%         5 non-null float64
dtypes: float64(3), int64(13), object(4)
memory usage: 840.0+ bytes
```

数据框也可以使用`DataFrame`对象的`to_csv`方法写入CSV文件。

```
In [28]: df[["Player", "GP", "G", "A", "P"]].to_csv(
   ...:     "playerstats-2013-2014subset.csv")
In [29]: !head -n 5 playerstats-2013-2014-subset.csv
Rank,Player,GP,G,A,P
1,Sidney Crosby,80,36,68,104
2,Ryan Getzlaf,77,31,56,87
3,Claude Giroux,82,28,58,86
4,Tyler Seguin,80,37,47,84
```

Python标准库、NumPy和Pandas的结合，为读写各种类型的CSV文件提供了强大的工具箱。然而，尽管CSV文件对于表格数据来说方便且有效，但该格式存在明显的缺点。首先，它只能用于存储一维或二维数组，并且不包含有助于解释数据的元数据。此外，它在存储或读写方面效率不高，并且不能用于在一个文件中存储多个数组，即使它们密切相关，也需要多个文件。因此，CSV的使用应限于简单的数据集。下一节将讨论HDF5文件格式，该格式旨在高效存储数值数据，并克服CSV等简单数据格式的所有缺点。

## HDF5

分层数据格式5（HDF5）是一种用于存储数值数据的格式。它由非营利组织The HDF Group²开发，并在BSD开源许可下提供。HDF5格式于1998年发布，其设计和实现旨在高效处理大型数据集，包括支持高性能并行I/O。因此，HDF5格式适用于分布式高性能超级计算机和集群，可用于存储和操作TB级甚至更大的数据集。然而，HDF5的妙处在于它同样适用于小型数据集。因此，它是一种真正通用的格式，对于计算从业者来说是无价的工具。

该格式的分层特性允许在文件内组织数据集，使用类似于文件系统的分层结构。HDF5文件中实体的术语是*组*和*数据集*，对应于文件系统类比中的目录和文件。HDF5文件中的组可以嵌套以创建树结构，因此格式名称中有*分层*一词。HDF5文件中的数据集是具有特定维度和特定类型元素的同质数组。HDF5类型系统支持所有标准基本数据类型，并允许定义自定义复合数据类型。HDF5文件中的组和数据集也可以具有*属性*，可用于存储关于组和数据集的元数据。属性本身可以具有不同的类型，例如数值或字符串值。

除了文件格式本身，The HDF Group还提供了一个库和该格式的参考实现。主库用C语言编写，并且其C API的包装器可用于多种编程语言。用于从HDF5文件访问数据的HDF5库对部分读写操作有复杂的支持，可用于访问整个数据集的一小部分。这一强大功能使得对超出计算机内存容量的数据集进行计算成为可能。³HDF5格式是一种成熟的文件格式，在不同平台和计算环境中得到广泛支持。这也使得HDF5成为长期数据存储的合适选择。作为数据存储平台，HDF5为几个问题提供了解决方案：跨平台存储、高效I/O、可扩展到非常大文件的存储、元数据系统（属性），可用于注释和描述文件中的组和数据集，使数据具有自描述性。总而言之，这些特性使HDF5成为计算工作的优秀工具。

对于Python，有两个库用于使用HDF5文件：h5py和PyTables。这两个库使用HDF5的方法不同，熟悉它们非常值得。h5py库提供了一个相对接近基本HDF5概念的API，专注于组和数据集。它提供了一个受NumPy启发的API来访问数据集，对于熟悉NumPy的人来说很直观。

> **h5py** h5py库为HDF5文件格式提供了Python风格的接口，并为其数据集提供了类似NumPy的接口。有关该项目的更多信息，包括其文档，请参阅其网页[www.h5py.org](http://www.h5py.org)。在撰写本文时，该库的最新版本是3.9.0。

²https://www.hdfgroup.org
³这也称为核外计算。有关另一个最近在Python中提供核外计算能力的项目，请参阅dask库（[https://dask.pydata.org/en/latest](https://dask.pydata.org/en/latest)）。

PyTables库基于HDF5格式提供了更高级别的数据抽象，提供了类似数据库的功能，例如具有易于自定义数据类型的表。它还允许将数据集作为数据库进行查询，并使用高级索引功能。

**PyTables** PyTables库在HDF5之上提供了类似数据库的数据模型。有关该项目及其文档的更多信息，请参阅网页[www.pytables.org](http://www.pytables.org)。在撰写本文时，PyTables的最新版本是3.8.0。

以下两节将探讨h5py和PyTables库如何读写HDF5文件中的数值数据。

### h5py

让我们从h5py库的概览开始。h5py的API出人意料地简单且易于使用，同时功能齐全。这是通过巧妙地运用Python风格的惯用法（如字典和NumPy的数组语义）实现的。h5py库中基本对象和方法的摘要如表18-1所示。以下将通过一系列示例来探索如何使用这些方法。

表18-1. h5py API中主要对象和方法摘要

| 对象 | 方法/属性 | 描述 |
|---|---|---|
| h5py.File | `__init__(name, mode, ...)` | 打开一个现有的HDF5文件，或创建一个新文件，文件名为name。根据mode参数的值，文件可以以只读或读写模式打开（参见正文）。 |
| | `flush()` | 将缓冲区写入文件。 |
| | `close()` | 关闭一个打开的HDF5文件。 |
| h5py.File, h5py.Group | `create_group(name)` | 在当前组内创建一个名为name（可以是路径）的新组。 |
| | `create_dataset(name, data=..., shape=..., dtype=..., ...)` | 创建一个新数据集。 |
| | `[] 字典语法` | 访问组内的项目（组和数据集）。 |
| h5py.Dataset | `dtype` | 数据类型。 |
| | `shape` | 数据集的形状（维度）。 |
| | `value` | 数据集底层数据的完整数组。 |
| | `[] 数组语法` | 访问数据集中的元素或子集。 |
| h5py.File, h5py.Group, h5py.Dataset | `name` | 对象在HDF5文件层次结构中的名称（路径）。 |
| | `attrs` | 类似字典的属性访问。 |

#### 文件

让我们首先看看如何使用h5py.File对象打开现有文件和创建新HDF5文件。该对象的初始化器仅接受一个文件名作为必需参数。但我们通常还需要指定mode参数，通过它我们可以选择以只读或读写模式打开文件，以及打开文件时是否截断文件。mode参数接受的字符串值类似于Python内置函数open："r"用于只读（文件必须存在），"r+"用于读写（文件必须存在），"w"用于创建新文件（如果文件存在则截断），"w-"用于创建新文件（如果文件存在则报错），以及"a"用于读写（如果文件存在则打开，否则创建）。因此，要以读写模式创建一个新文件，我们可以使用以下代码。

```
In [30]: f = h5py.File("data.h5", mode="w")
```

这里，结果是一个赋值给变量f的文件句柄，我们可以用它来访问文件并添加内容。给定一个文件句柄，我们可以使用mode属性查看它以哪种模式打开。

```
In [31]: f.mode
Out[31]: 'r+'
```

请注意，即使我们以"w"模式打开文件，一旦文件被打开，它要么是只读的（"r"），要么是读写的（"r+"）。使用HDF5文件对象可以执行的其他文件级操作包括：使用flush方法刷新包含尚未写入文件的数据的缓冲区，以及使用close方法关闭文件。

```
In [32]: f.flush()
In [33]: f.close()
```

#### 组

File对象在表示HDF5文件句柄的同时，也表示称为根组的HDF5组对象。组的名称可以通过组对象的name属性访问。名称采用路径的形式，类似于文件系统中的路径，它指定了组在文件层次结构中的存储位置。根组的名称是"/"。

```
In [34]: f = h5py.File("data.h5", "w")
In [35]: f.name
Out[35]: '/'
```

组对象具有create_group方法，用于在现有组内创建新组。使用此方法创建的新组将成为调用create_group方法的组实例的子组。

```
In [36]: grp1 = f.create_group("experiment1")
In [37]: grp1.name
Out[37]: '/experiment1'
```

这里，组experiment1是根组的子组，因此它在层次结构中的名称和路径是/experiment1。创建新组时，其直接父组不一定需要事先存在。例如，要创建一个新组/experiment2/measurement，我们可以直接使用根组的create_group方法，而无需先显式创建experiment2组。中间组会自动创建。

```
In [38]: grp2_meas = f.create_group("experiment2/measurement")
In [39]: grp2_meas.name
Out[39]: '/experiment2/measurement'
In [40]: grp2_sim = f.create_group("experiment2/simulation")
In [41]: grp2_sim.name
Out[41]: '/experiment2/simulation'
```

HDF5文件的组层次结构可以使用类似字典的接口进行探索。要检索具有给定路径名的组，我们可以从其某个祖先组（通常是根节点）执行类似字典的查找。

```
In [42]: f["/experiment1"]
Out[42]: <HDF5 group "/experiment1" (0 members)>
In [43]: f["/experiment2/simulation"]
Out[43]: <HDF5 group "/experiment2/simulation" (0 members)>
```

同样类型的字典查找也适用于子组（不仅仅是根节点）。

```
In [44]: grp_experiment2 = f["/experiment2"]
In [45]: grp_experiment2['simulation']
Out[45]: <HDF5 group "/experiment2/simulation" (0 members)>
```

keys方法返回一个迭代器，遍历组内子组和数据集的名称，items方法返回一个迭代器，遍历组中每个实体的（名称，值）元组。这些可以用于以编程方式遍历组的层次结构。

```
In [46]: list(f.keys())
Out[46]: ['experiment1', 'experiment2']
In [47]: list(f.items())
Out[47]: [('experiment1', <HDF5 group "/experiment1" (0 members)>),
         ('experiment2', <HDF5 group "/experiment2" (2 members)>)]
```

要遍历HDF5文件中的组层次结构，我们还可以使用visit方法，该方法接受一个函数作为参数，并使用文件层次结构中每个实体的名称调用该函数。

```
In [48]: f.visit(lambda x: print(x))
experiment1
experiment2
experiment2/measurement
experiment2/simulation
```

visititems方法执行相同的操作，不同之处在于它使用项目名称和项目本身作为参数调用函数。

```
In [49]: f.visititems(lambda name, item: print(name, item))
experiment1 <HDF5 group "/experiment1" (0 members)>
experiment2 <HDF5 group "/experiment2" (2 members)>
experiment2/measurement <HDF5 group "/experiment2/measurement" (0 members)>
experiment2/simulation <HDF5 group "/experiment2/simulation" (0 members)>
```

遵循Python字典的语义，我们还可以使用Python关键字in对Group对象进行集合成员测试。

```
In [50]: "experiment1" in f
Out[50]: True
In [51]: "simulation" in f["experiment2"]
Out[51]: True
In [52]: "experiment3" in f
Out[52]: False
```

使用visit和visititems方法，结合字典风格的方法keys和items，我们可以轻松地探索HDF5文件的结构和内容，即使我们事先不知道它包含什么以及数据在其中如何组织。能够方便地探索HDF5是该格式可用性的一个重要方面。还有一些非Python的外部工具可用于探索HDF5文件的内容，在处理此类文件时通常很有用。h5ls命令行工具对于快速检查HDF5文件的内容特别方便。

```
In [53]: f.flush()
In [54]: !h5ls -r data.h5
/                       Group
/experiment1            Group
/experiment2            Group
/experiment2/measurement Group
/experiment2/simulation Group
```

这里，我们使用了h5ls程序的-r标志来递归显示文件中的所有项目。h5ls程序是名为h5df-tools的软件包提供的一系列HDF5实用程序的一部分（另见h5stat、h5copy、h5diff等）。尽管这些不是Python工具，但在处理HDF5文件时（包括从Python内部）它们都很有用。

#### 数据集

既然我们已经探索了如何在HDF5文件中创建和访问组，现在是时候看看如何存储数据集了。存储数值数据毕竟是HDF5格式的主要目的。使用h5py在HDF5文件中创建数据集有两种主要方法。最简单的方法是使用字典索引语法将NumPy数组赋值给HDF5组内的一个项目。第二种方法是使用create_dataset方法创建一个空数据集，如本节后面的示例所示。

例如，我们可以使用以下代码将两个NumPy数组array1和meas1分别存储到根组和experiment2/measurement组中。

```
In [55]: array1 = np.arange(10)
In [56]: meas1 = np.random.randn(100, 100)
In [57]: f["array1"] = array1
In [58]: f["/experiment2/measurement/meas1"] = meas1
```

为了验证为赋值的NumPy数组创建的数据集已添加到文件中，让我们使用visititems方法遍历文件层次结构。

```
In [59]: f.visititems(lambda name, value: print(name, value))
array1 <HDF5 dataset "array1": shape (10,), type "<i8">
experiment1 <HDF5 group "/experiment1" (0 members)>
```

# 第18章 数据输入与输出

现在，`array1`和`meas1`数据集已添加到文件中。请注意，在赋值语句中用作字典键的路径决定了数据集在文件中的位置。要检索数据集，我们可以使用与检索组相同的类字典语法。例如，要检索存储在根组中的`array1`数据集，我们可以使用`f["array1"]`。

```
In [60]: ds = f["array1"]
In [61]: ds
Out[61]: <HDF5 dataset "array1": shape (10,), type "<i8">
```

结果是一个`Dataset`对象，而不是像我们赋值给`array1`项那样的NumPy数组。`Dataset`对象是HDF5中底层数据的代理。与NumPy数组类似，`Dataset`对象具有多个描述数据集的属性，包括`name`、`dtype`和`shape`。它还有一个`len`方法，返回数据集的长度。

```
In [62]: ds.name
Out[62]: '/array1'
In [63]: ds.dtype
Out[63]: dtype('int64')
In [64]: ds.shape
Out[64]: (10,)
In [65]: ds.len()
Out[65]: 10
```

可以通过使用`np.array`将数据集转换回NumPy数组来提取数据集的实际数据。这将返回整个数据集作为NumPy数组，等同于我们赋值给`array1`数据集的数组。

```
In [66]: np.array(ds)
Out[66]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

我们可以使用类似文件系统的路径名来访问组层次结构中更深层的数据集。例如，要检索组`experiment2/measurement`中的`meas1`数据集。

```
In [67]: ds = f["experiment2/measurement/meas1"]
In [68]: ds
Out[68]: <HDF5 dataset "meas1": shape (100, 100), type "<f8">
```

同样，我们得到一个`Dataset`对象，其基本属性可以使用我们之前介绍的对象属性来检查。

```
In [69]: ds.dtype
Out[69]: dtype('float64')
In [70]: ds.shape
Out[70]: (100, 100)
```

请注意，此数据集的数据类型是`float64`，而对于数据集`array1`，数据类型是`int64`。此类型信息源自分配给两个数据集的原始NumPy数组。我们也可以再次使用`np.array`将数据作为NumPy数组检索。相同操作的另一种语法是使用省略号表示法的括号索引：`ds[...]`。

```
In [71]: data_full = ds[...]
In [72]: type(data_full)
Out[72]: numpy.ndarray
In [73]: data_full.shape
Out[73]: (100, 100)
```

这是NumPy风格数组索引的一个例子。`Dataset`对象支持NumPy中使用的大多数索引和切片类型，为从文件中部分读取数据提供了强大而灵活的方法。例如，我们可以使用以下方式仅从`meas1`数据集中检索第一列。

```
In [74]: data_col = ds[:, 0]
In [75]: data_col.shape
Out[75]: (100,)
```

结果是一个100元素的数组，对应于数据集中的第一列。请注意，此切片是在HDF5库内执行的，而不是在NumPy中。在此示例中，仅从文件中读取了100个元素并存储在结果NumPy数组中，而没有将整个数据集加载到内存中。这是处理无法放入内存的大型数据集时的一个重要特性。

例如，`Dataset`对象也支持步长索引。

```
In [76]: ds[10:20:3, 10:20:3] # 3 stride
Out[76]: array([[-0.22321057, -0.61989199,  0.78215645,  0.73774187],
       [-1.03331515,  2.54190817, -0.24812478, -2.49677693],
       [ 0.17010011,  1.88589248,  1.91401249, -0.63430569],
       [ 0.4600099 , -1.3242449 ,  0.41821078,  1.47514922]])
```

以及“花式索引”，其中为数组的一个维度提供索引列表（不适用于多个索引）。

```
In [77]: ds[[1,2,3], :].shape
Out[77]: (3, 100)
```

我们还可以使用布尔索引，其中使用布尔值的NumPy数组来索引`Dataset`。例如，要为第一列（`ds[:, 0]`）值大于2的每一行，仅选出前五列（第二轴上的索引`:5`），我们可以使用布尔掩码`ds[:, 0] > 2`来索引数据集。

```
In [78]: mask = ds[:, 0] > 2
In [79]: mask.shape, mask.dtype
Out[79]: ((100,), dtype('bool'))
In [80]: ds[mask, :5]
Out[80]: array([[2.1224865 , 0.70447132, -1.71659513, 1.43759445, -0.61080907],
       [2.11780508, -0.2100993 , 1.06262836, -0.46637199, 0.02769476],
       [2.41192679, -0.30818179, -0.31518842, -1.78274309, -0.80931757],
       [2.10030227, 0.14629889, 0.78511191, -0.19338282, 0.28372485]])
```

由于`Dataset`对象使用NumPy的索引和切片语法来选择底层数据的子集，因此对于熟悉NumPy的人来说，使用h5py在Python中处理大型HDF5数据集会很自然。另外，请记住，对于大文件，在`Dataset`对象上进行索引切片与在通过`np.array`函数转换数据集可访问的NumPy数组上进行索引切片有很大区别，因为前者避免了将整个数据集加载到内存中。

我们已经介绍了如何通过显式地将数据赋值给组对象中的项来在HDF5文件中创建数据集。我们也可以使用`create_dataset`方法显式地创建数据集。它以新数据集的名称作为第一个参数，我们可以使用`data`参数设置新数据集的数据，或者通过设置`shape`参数创建一个空数组。例如，除了赋值`f["array2"] = np.random.randint(10, size=10)`，我们也可以使用`create_dataset`方法。

```
In [81]: ds = f.create_dataset("array2", data=np.random.randint(10, size=10))
In [82]: ds
Out[82]: <HDF5 dataset "array2": shape (10,), type "<i8">
In [83]: np.array(ds)
Out[83]: array([2, 2, 3, 3, 6, 6, 4, 8, 0, 0])
```

当显式调用`create_dataset`方法时，我们可以更精细地控制结果数据集的属性。例如，我们可以使用`dtype`参数显式设置数据集的数据类型。我们可以使用`compress`参数选择压缩方法，使用`chunks`参数指定块大小，并使用`maxsize`参数设置可调整大小数据集的最大允许数组大小。还有许多其他与`Dataset`对象相关的高级功能。有关详细信息，请参阅`create_dataset`的文档字符串。

通过指定`shape`参数而不是提供数组来初始化数据集以创建空数组时，我们也可以使用`fillvalue`参数设置数据集的默认值。例如，我们可以使用以下方式创建一个形状为`(5, 5)`、默认值为`-1`的空数据集。

```
In [84]: ds = f.create_dataset("/experiment2/simulation/data1", shape=(5, 5),
    ...:                     fillvalue=-1)
In [85]: ds
Out[85]: <HDF5 dataset "data1": shape (5, 5), type "<f4">
In [86]: np.array(ds)
Out[86]: array([[-1., -1., -1., -1., -1.],
               [-1., -1., -1., -1., -1.],
               [-1., -1., -1., -1., -1.],
               [-1., -1., -1., -1., -1.],
               [-1., -1., -1., -1., -1.]], dtype=float32)
```

HDF5对空数据集的磁盘使用非常巧妙，不会存储超过必要的数据，特别是如果我们使用`compression`参数选择压缩方法。有几种压缩方法可用，例如`'gzip'`。使用数据集压缩，我们可以创建一个非常大的数据集，并逐渐用数据填充它，例如，当测量结果或计算结果可用时，而不会在最初浪费大量存储空间。例如，让我们在组`experiment1/simulation`中创建一个形状为`(5000, 5000, 5000)`的大型数据集`data1`。

```
In [87]: ds = f.create_dataset("/experiment1/simulation/data1",
    ...:                     shape=(5000, 5000, 5000), fillvalue=0,
    ...:                     compression='gzip')
In [88]: ds
Out[88]: <HDF5 dataset "data1": shape (5000, 5000, 5000), type "<f4">
```

# 第18章 数据输入与输出

首先，这个数据集在开始填充数据之前，既不占用内存也不占用磁盘空间。要为数据集赋值，我们可以再次使用类似NumPy的索引语法，为数据集中的特定元素或使用切片语法选择的子集赋值。

```
In [89]: ds[:, 0, 0] = np.random.rand(5000)
In [90]: ds[1, :, 0] += np.random.rand(5000)
In [91]: ds[:2, :5, 0]
Out[91]: array([[ 0.67240328, 0.        , 0.        , 0.        , 0.        ],
       [ 0.99613971, 0.48227152, 0.48904559, 0.78807044, 0.62100351]],
      dtype=float32)
```

请注意，未被赋值的元素被设置为创建数组时指定的`fillvalue`值。如果我们不知道数据集的填充值是什么，可以通过查看`Dataset`对象的`fillvalue`属性来了解。

```
In [92]: ds.fillvalue
Out[92]: 0.0
```

要查看新创建的数据集确实存储在我们打算分配它的组中，我们可以再次使用`visititems`方法列出`experiment1`组的内容。

```
In [93]: f["experiment1"].visititems(lambda name, value: print(name, value))
simulation <HDF5 group "/experiment1/simulation" (1 members)>
simulation/data1 <HDF5 dataset "data1": shape (5000, 5000, 5000), type "<f4">
```

尽管数据集`experiment1/simulation/data1`非常大（4 × 5000³ 字节 ≈ 465 Gb），但由于我们尚未向其填充大量数据，HDF5文件仍然不会占用太多磁盘空间（仅约357 Kb）。

```
In [94]: f.flush()
In [95]: f.filename
Out[95]: 'data.h5'
In [96]: !ls -lh data.h5
-rw-r--r--@ 1 rob staff 357K Apr 5 18:48 data.h5
```

我们已经了解了如何在HDF5文件中创建组和数据集。当然，有时也需要从文件中删除项目。使用h5py，我们可以使用Python的`del`关键字从组中删除项目，这同样遵循Python字典的语义。

```
In [97]: del f["/experiment1/simulation/data1"]
In [98]: f["experiment1"].visititems(lambda name, value: print(name, value))
simulation <HDF5 group "/experiment1/simulation" (0 members)>
```

#### 属性

属性是HDF5格式的一个组成部分，使其成为注释数据和通过元数据提供自描述数据的优秀格式。例如，在存储实验数据时，外部参数和条件通常应与观测数据一起记录。同样，在计算机模拟中，通常需要将额外的模型或模拟参数与生成的模拟结果一起存储。在所有这些情况下，最佳解决方案是确保所需的附加信息作为元数据与主要数据集一起存储。

HDF5格式通过属性支持这种类型的元数据。HDF5文件中的每个组和数据集都可以附加任意数量的属性。使用h5py库，属性通过类似字典的接口访问，就像组一样。`Group`和`Dataset`对象的Python属性`attrs`用于访问HDF5属性。

```
In [99]: f.attrs
Out[99]: <Attributes of HDF5 object at 4462179384>
```

要创建属性，我们将值分配给目标对象的`attrs`字典。例如，我们可以使用以下方式为根组创建一个`description`属性。

```
In [100]: f.attrs["description"] = "Result sets for experiments and simulations"
```

类似地，为`experiment1`和`experiment2`组添加日期属性。

```
In [101]: f["experiment1"].attrs["date"] = "2015-1-1"
In [102]: f["experiment2"].attrs["date"] = "2015-1-2"
```

我们也可以直接向数据集（而不仅仅是组）添加属性。

```
In [103]: f["experiment2/simulation/data1"].attrs["k"] = 1.5
In [104]: f["experiment2/simulation/data1"].attrs["T"] = 1000
```

与组一样，我们可以使用`Attribute`对象的`keys`和`items`方法来检索其包含属性的迭代器。

```
In [105]: list(f["experiment1"].attrs.keys())
Out[105]: ['date']
In [106]: list(f["experiment2/simulation/data1"].attrs.items())
Out[106]: [('k', 1.5), ('T', 1000)]
```

属性的存在可以使用Python的`in`运算符进行测试，这符合Python字典的语义。

```
In [107]: "T" in f["experiment2/simulation/data1"].attrs
Out[107]: True
```

要删除现有属性，我们可以使用`del`关键字。

```
In [108]: del f["experiment2/simulation/data1"].attrs["T"]
In [109]: "T" in f["experiment2/simulation"].attrs
Out[109]: False
```

HDF5组和数据集的属性适合将元数据与实际数据集一起存储。慷慨地使用属性有助于为数据提供上下文，而数据通常必须有上下文才能有用。

### PyTables

PyTables库为Python提供了HDF5的替代接口。该库专注于使用HDF5格式实现的更高级的基于表的数据模型。然而，PyTables也可以像h5py库一样用于创建和读取通用的HDF5组和数据集。在这里，我们使用表数据模型，它补充了上一节讨论的h5py库。为了演示PyTables表对象的使用，让我们使用NHL球员统计数据集从Pandas数据框构建一个PyTables表。我们首先使用read_csv函数将数据集读入DataFrame对象。

```
In [110]: df = pd.read_csv("playerstats-2013-2014.csv", skiprows=1)
     ...: df = df.set_index("Rank")
```

接下来，我们使用`tables.open_file`函数创建一个新的PyTables HDF5文件句柄。该函数以文件名作为第一个参数，文件模式作为可选的第二个参数。结果是一个PyTables HDF5文件句柄（这里赋值给变量f）。

```
In [111]: f = tables.open_file("playerstats-2013-2014.h5", mode="w")
```

与h5py库类似，我们可以使用文件句柄对象的`create_group`方法创建HDF5组。它以父组的路径作为第一个参数，组名作为第二个参数，以及`title`参数，通过该参数可以在组上设置描述性的HDF5属性。

```
In [112]: grp = f.create_group("/", "season_2013_2014",
     ...:                     title="NHL player statistics for the 2013/2014 season")
In [113]: grp
Out[113]: /season_2013_2014 (Group) 'NHL player statistics for the 2013/2014 season'
          children := []
```

与h5py库不同，PyTables中的文件句柄对象并不表示HDF5文件中的根组。要访问根节点，我们必须使用文件句柄对象的`root`属性。

```
In [114]: f.root
Out[114]: / (RootGroup) ""
          children := ['season_2013_2014' (Group)]
```

PyTables库的一个很好的特性是，使用HDF5的类结构复合数据类型，可以轻松创建具有混合列类型的表。使用PyTables定义这种表数据结构的最简单方法是创建一个继承自`tables.IsDescription`类的类。它应包含由`tables`库中的数据类型表示组成的字段。例如，我们可以使用以下方式为球员统计数据集创建表结构规范。

```
In [115]: class PlayerStat(tables.IsDescription):
     ...:     player = tables.StringCol(20, dflt="")
     ...:     position = tables.StringCol(1, dflt="C")
     ...:     games_played = tables.UInt8Col(dflt=0)
     ...:     points = tables.UInt16Col(dflt=0)
     ...:     goals = tables.UInt16Col(dflt=0)
     ...:     assists = tables.UInt16Col(dflt=0)
     ...:     shooting_percentage = tables.Float64Col(dflt=0.0)
     ...:     shifts_per_game_played = tables.Float64Col(dflt=0.0)
```

> 请注意，PyTables库提供的Python模块名为`tables`。因此，`tables.open_file`指的是PyTables库提供的`tables`模块中的`open_file`函数。

这里，`PlayerStat`类表示一个具有八列的表的表结构，其中前两列是固定长度字符串（`tables.StringCol`），接下来的四列是无符号整数（`tables.UInt8Col`和`tables.UInt16Col`，分别为8位和16位大小），最后两列是浮点类型（`tables.Float64Col`）。数据类型对象的可选`dflt`参数指定字段的默认值。一旦使用这种形式的类定义了表结构，我们就可以使用`create_table`方法在HDF5文件中创建实际的表。它以组对象或父节点的路径作为第一个参数，表名作为第二个参数，表规范类作为第三个参数，以及可选的表标题作为第四个参数（作为相应数据集的HDF5属性存储）。

```
In [116]: top30_table = f.create_table(grp, 'top30', PlayerStat,
     ...:                                "Top 30 point leaders")
```

要将数据插入表中，我们可以使用表对象的`row`属性来检索一个`Row`访问器类，该类可以用作字典来用值填充行。当行对象完全初始化后，我们可以使用`append`方法将行插入表中。

```
In [117]: playerstat = top30_table.row
In [118]: for index, row_series in df.iterrows():
     ...:     playerstat["player"] = row_series["Player"]
     ...:     playerstat["position"] = row_series["Pos"]
     ...:     playerstat["games_played"] = row_series["GP"]
     ...:     playerstat["points"] = row_series["P"]
     ...:     playerstat["goals"] = row_series["G"]
     ...:     playerstat["assists"] = row_series["A"]
     ...:     playerstat["shooting_percentage"] = row_series["S%"]
     ...:     playerstat["shifts_per_game_played"] = row_series["Shift/GP"]
     ...:     playerstat.append()
```

`flush`方法强制将表数据写入文件。

```
In [119]: top30_table.flush()
```

要从表中访问数据，我们可以使用`cols`属性将列作为NumPy数组检索。

```
In [120]: top30_table.cols.player[:5]
Out[120]: array([b'Sidney Crosby', b'Ryan Getzlaf', b'Claude Giroux',
            b'Tyler Seguin', b'Corey Perry'], dtype='|S20')
In [121]: top30_table.cols.points[:5]
Out[121]: array([104,  87,  86,  84,  82], dtype=uint16)
```

要按行访问数据，我们可以使用`iterrows`方法创建一个遍历表中所有行的迭代器。在这里，我们使用这种方法遍历所有行并将其打印到标准输出（为简洁起见，此处输出被截断）。

```
In [122]: def print_playerstat(row):
     ...:     print("%20s\t%s\t%s\t%s" %
     ...:           (row["player"].decode('UTF-8'), row["points"],
```

# 第18章 数据输入与输出

```python
In [123]: for row in top30_table.iterrows():
    ....:     print_playerstat(row)
Sidney Crosby   104   36   68
Ryan Getzlaf     87   31   56
Claude Giroux    86   28   58
Tyler Seguin     84   37   47
...
Jaromir Jagr     67   24   43
John Tavares     66   24   42
Jason Spezza     66   23   43
Jordan Eberle    65   28   37
```

PyTables 表接口最强大的功能之一，是能够使用查询从底层的 HDF5 中选择性地提取行。例如，`where` 方法允许我们以表列名的形式传递一个字符串表达式，PyTables 会用它来过滤行。

```python
In [124]: for row in top30_table.where("(points > 75) & (points <= 80)"):
    ....:     print_playerstat(row)
Phil Kessel     80   37   43
Taylor Hall     80   27   53
Alex Ovechkin   79   51   28
Joe Pavelski    79   41   38
Jamie Benn      79   34   45
Nicklas Backstrom 79 18   61
Patrick Sharp   78   34   44
Joe Thornton    76   11   65
```

使用 `where` 方法，我们也可以基于多个列来定义条件。

```python
In [125]: for row in top30_table.where("(goals > 40) & (points < 80)"):
    ....:     print_playerstat(row)
Alex Ovechkin   79   51   28
Joe Pavelski    79   41   38
```

这个功能使我们能够以类似数据库的方式查询表。虽然对于像当前这样的小数据集，我们完全可以直接在内存中使用 Pandas 数据框执行这类操作，但请记住，HDF5 文件是存储在磁盘上的。PyTables 库中高效的 I/O 使用，使我们能够处理无法完全放入内存的超大数据集，而这会阻止我们使用例如 NumPy 或 Pandas 处理整个数据集。

在结束本节之前，让我们检查一下刚刚创建的 PyTables 表所在的 HDF5 文件的结构。

```python
In [126]: f
Out[126]: File(filename=playerstats-2013-2014.h5, title="", mode='w', root_uep='/',
filters=Filters(complevel=0, shuffle=False, fletcher32=False, least_significant_digit=None))
  / (RootGroup) " /season_2013_2014 (Group) 'NHL player stats for the
  2013/2014 season'
  /season_2013_2014/top30 (Table(30,)) 'Top 30 point leaders'
    description := {
    "assists": UInt16Col(shape=(), dflt=0, pos=0),
    "games_played": UInt8Col(shape=(), dflt=0, pos=1),
    "goals": UInt16Col(shape=(), dflt=0, pos=2),
    "player": StringCol(itemsize=20, shape=(), dflt=b"", pos=3),
    "points": UInt16Col(shape=(), dflt=0, pos=4),
    "position": StringCol(itemsize=1, shape=(), dflt=b'C', pos=5),
    "shifts_per_game_played": Float64Col(shape=(), dflt=0.0, pos=6),
    "shooting_percentage": Float64Col(shape=(), dflt=0.0, pos=7)}
byteorder := 'little'
chunkshape := (1489,)
```

从 PyTables 文件句柄及其包含的 HDF5 文件层次结构的字符串表示中，我们可以看到 PyTables 库创建了一个数据集 `/season_2013_2014/top30`，它使用了一个复杂的复合数据类型，该类型是根据我们之前创建的 `PlayerStat` 对象中的规范创建的。最后，当我们完成对文件中数据集的修改时，可以使用 `flush` 方法刷新其缓冲区并强制写入文件；当我们完成对文件的操作时，可以使用 `close` 方法关闭它。

```python
In [127]: f.flush()
In [128]: f.close()
```

虽然我们在此没有涵盖其他类型的数据集，例如规则的同构数组，但值得一提的是 PyTables 库也支持这些类型的数据结构。例如，我们可以使用 `create_array`、`create_carray` 和 `create_earray` 分别来构建固定大小的数组、分块数组和可扩展数组。有关如何使用这些数据结构的更多信息，请参阅相应的文档字符串。

### Pandas HDFStore

使用 Python 将数据存储在 HDF5 文件中的第三种方式是使用 Pandas 中的 `HDFStore` 对象。它可以将数据框和其他 Pandas 对象持久化存储在 HDF5 文件中。要在 Pandas 中使用此功能，必须安装 PyTables 库。我们可以通过向其初始化器传递一个文件名来创建一个 `HDFStore` 对象。结果是一个 `HDFStore` 对象，它可以像字典一样使用，我们可以将 Pandas DataFrame 实例分配给它，以便将它们存储在 HDF5 文件中。

```python
In [129]: store = pd.HDFStore('store.h5')
In [130]: df = pd.DataFrame(np.random.rand(5,5))
In [131]: store["df1"] = df
In [132]: df = pd.read_csv("playerstats-2013-2014-top30.csv", skiprows=1)
In [133]: store["df2"] = df
```

`HDFStore` 对象的行为类似于常规的 Python 字典，例如，我们可以通过调用 `keys` 方法来查看它包含哪些对象。

```python
In [134]: store.keys()
Out[134]: ['/df1', '/df2']
```

我们可以使用 Python 的 `in` 关键字来测试是否存在具有给定键的对象。

```python
In [135]: 'df2' in store
Out[135]: True
```

要从存储中检索对象，我们再次使用类似字典的语义，并使用其对应的键来索引该对象。

```python
In [136]: df = store["df1"]
```

从 `HDFStore` 对象，我们也可以使用 `root` 属性访问底层的 HDF5 句柄。这不过是一个 PyTables 文件句柄。

```python
In [137]: store.root
Out[137]: / (RootGroup) "   children := ['df1' (Group), 'df2' (Group)]
```

一旦我们完成对 `HDFStore` 对象的操作，我们应该使用 `close` 方法关闭它，以确保所有相关数据都写入文件。

```python
In [138]: store.close()
```

由于 HDF5 是一种标准文件格式，没有什么能阻止我们使用任何其他兼容 HDF5 的软件（例如 h5py 库）打开使用 Pandas HDFStore 或 PyTables 创建的 HDF5 文件。如果我们用 h5py 打开由 HDFStore 生成的文件，我们可以轻松地检查其内容，并查看 `HDFStore` 对象如何安排分配给它的 DataFrame 对象的数据。

```python
In [139]: f = h5py.File("store.h5")
In [140]: f.visititems(lambda x, y: print(x, "\t" * int(3 - len(str(x))//8), y))
df1             <HDF5 group "/df1" (4 members)>
df1/axis0       <HDF5 dataset "axis0": shape (5,), type "<i8">
df1/axis1       <HDF5 dataset "axis1": shape (5,), type "<i8">
df1/block0_items <HDF5 dataset "block0_items": shape (5,), type "<i8">
df1/block0_values <HDF5 dataset "block0_values": shape (5, 5), type "<f8">
df2             <HDF5 group "/df2" (8 members)>
df2/axis0       <HDF5 dataset "axis0": shape (21,), type "|S8">
df2/axis1       <HDF5 dataset "axis1": shape (30,), type "<i8">
df2/block0_items <HDF5 dataset "block0_items": shape (3,), type "|S8">
df2/block0_values <HDF5 dataset "block0_values": shape (30, 3), type "<f8">
df2/block1_items <HDF5 dataset "block1_items": shape (14,), type "|S4">
df2/block1_values <HDF5 dataset "block1_values": shape (30, 14), type "<i8">
df2/block2_items <HDF5 dataset "block2_items": shape (4,), type "|S6">
df2/block2_values <HDF5 dataset "block2_values": shape (1,), type "|O8">
```

我们可以看到，`HDFStore` 对象将每个 DataFrame 对象存储在自己的组中，并将每个数据框拆分为几个异构的 HDF5 数据集（块），其中列按其数据类型分组。此外，列名和值存储在单独的 HDF5 数据集中。

```python
In [141]: f["/df2/block0_items"][:]
Out[141]: array([b'S%', b'Shift/GP', b'FO%'], dtype='|S8')
In [142]: f["/df2/block0_values"][:3]
Out[142]: array([[ 13.9,  24. ,  52.5],
       [ 15.2,  25.2,  49. ],
       [ 12.6,  25.1,  52.9]])
In [143]: f["/df2/block1_values"][:3, :5]
Out[143]: array([[  1,  80,  36,  68, 104],
       [  2,  77,  31,  56,  87],
       [  3,  82,  28,  58,  86]])
```

## Parquet

来自 Apache⁵ 的 Parquet 列式存储格式是另一种重要的数值数据格式，近年来日益流行，尤其是在大数据和云存储行业。Parquet 的重点是针对大型数据集的高效存储和检索，包括高效的压缩和允许从多个进程并行访问的设计。虽然 HDF5 采取了一种雄心勃勃的包罗万象的方法，为文件内的数据、元数据以及许多其他高级功能提供了层次结构，但 Parquet 的方法是一种简单的存储模型，它优先考虑可扩展性而非复杂功能。Parquet 数据集对列及其类型具有固定的模式，可以高效地单独检索数据集中的各个列，或作为一组选定的列进行检索。数据以基于数据集中分区列的文件夹和文件结构存储在磁盘上，这使得部分读取、追加和清除数据非常高效。

让我们首先将前面章节中使用的温度数据集读取到一个 Pandas 数据框中。创建数据框后，我们分配一个新列 `dt` 作为测量日期时间列 `time` 的日期部分，以便在将数据集写入 Parquet 格式时将其用作分区列。

```python
In [144]: df = pd.read_csv('temperature_outdoor_2014.tsv',
     ...:                 delimiter="\t", names=["time", "temperature"])
In [145]: df.time = pd.to_datetime(
     ...:     df.time.values, unit="s"
     ...: ).tz_localize('UTC').tz_convert('Europe/Stockholm')
In [146]: df["dt"] = df.time.dt.strftime("%Y-%m-%d")
```

Pandas 具有非常方便的内置功能，用于读取和写入 Parquet 格式的数据集。`DataFrame` 对象的 `to_parquet` 方法可用于此目的。它接受数据集的路径作为第一个参数，`partition_cols` 关键字参数可以指定一组列用作数据集的分区。数据集根据分区列的值被拆分为多个部分，每个分区被写入 Parquet 数据集路径目录内的一个单独文件中。我们还可以使用 `index` 关键字参数来指示是否应将 Pandas 数据框的索引包含在输出中。这里，我们将 `partitions_cols` 参数设置为 `["dt"]`，以便生成的 Parquet 数据集包含每天一个分区，并且在不同日期收集的数据存储在单独的文件中。

```python
In [147]: df.to_parquet("temperature_outdoor_2014.parquet", index=False,
     ...:              partition_cols=["dt"])
```

结果是一个以数据集路径命名的目录，目录内是每个分区的子目录。

```python
In [148]: !ls temperature_outdoor_2014.parquet | head -n 5
dt=2014-01-01
dt=2014-01-02
dt=2014-01-03
dt=2014-01-04
dt=2014-01-05
```

以下显示了其中一个分区目录内的数据文件。

```python
In [149]: !ls temperature_outdoor_2014.parquet/dt=2014-01-01
1dbea7dc6ae549f399053d3852fb67a6-0.parquet
```

⁵有关 Apache Parquet 项目的更多信息，请访问 http://parquet.apache.org。

# 第18章 数据输入与输出

相反，如果我们省略`partitions_cols`关键字参数，那么所有数据将直接写入单个文件。

```
In [150]: df.to_parquet("temperature_outdoor_2014_no_partitions.parquet",
     ...:                 index=None)
In [151]: !ls temperature_outdoor_2014_no_partitions.parquet
temperature_outdoor_2014_no_partitions.parquet
```

我们也可以通过Pandas的`pd.read_parquet`函数从文件中读取Parquet数据集。为了演示我们可以通过选择分区来选择性地读取数据集的一部分，我们通过在数据集路径中添加`dt=2014-04-01`，选择将特定日期分区的数据集读回Pandas数据框。

```
In [152]: df_20140401 = pd.read_parquet(
     ...:     "temperature_outdoor_2014.parquet/dt=2014-04-01")
```

结果是一个仅包含2014-04-01测量值的数据框，这是通过仅读取与该分区相关的数据，从磁盘高效加载的。

```
In [153]: df_20140401.head()
Out[153]:
```

| | time | temperature |
|---|---|---|
| 0 | 2014-04-01 00:00:45+02:00 | 2.62 |
| 1 | 2014-04-01 00:10:45+02:00 | 2.62 |
| 2 | 2014-04-01 00:20:46+02:00 | 2.62 |
| 3 | 2014-04-01 00:30:46+02:00 | 2.50 |
| 4 | 2014-04-01 00:40:47+02:00 | 2.38 |

数据分区对于处理大型数据集时的可扩展性非常重要，而Parquet中明确的分区功能使其成为非常适合大型数据集的存储模型。

我们也可以使用`pyarrow`库的`parquet`模块读取Parquet数据集，这里我们将其导入为`pq`。`read_table`函数允许我们将Parquet数据集读入一个表对象。此函数接受一个可选的`columns`关键字参数，我们可以用它来选择仅需要加载的列。

```
In [154]: table = pq.read_table('temperature_outdoor_2014.parquet',
     ...:                       columns=["time", "temperature"])
In [155]: type(table)
Out[155]: pyarrow.lib.Table
```

`pyarrow`表对象有许多方法和函数。对于`to_pandas`方法，让我们将表转换为Pandas数据框，以便于后续的数据处理。请注意，这里由于我们将`columns`关键字参数设置为`["time", "temperature"]`，因此在结果表和Pandas数据框对象中只有这两列，尽管在此示例中Parquet数据集还包含`dt`列。

```
In [156]: df_table = table.to_pandas()
In [157]: df_table.head()
Out[157]:
```

| time | temperature |
|---|---|
| 0 | 2014-01-01 00:03:06+01:00 | 4.38 |
| 1 | 2014-01-01 00:13:06+01:00 | 4.25 |
| 2 | 2014-01-01 00:23:07+01:00 | 4.19 |
| 3 | 2014-01-01 00:33:07+01:00 | 4.06 |
| 4 | 2014-01-01 00:43:08+01:00 | 4.06 |

使用Parquet数据格式，读取选定分区和列的数据可以高效处理，无需一次性将整个数据集读入内存。这对于大型数据集变得尤为重要，但Parquet对于任何规模的结构化表格数据来说，都是一种方便且高性能的数据存储格式，是计算从业者的优秀工具。

## JSON

JSON（JavaScript对象表示法）是一种人类可读的、轻量级的纯文本格式，适合存储由列表和字典组成的数据集。此类列表和字典的值可以是列表或字典，也可以是以下基本数据类型：字符串、整数、浮点数和布尔值，或值null（类似于Python中的None值）。这种数据模型允许存储复杂且通用的数据集，没有结构限制，例如CSV等格式要求的表格形式。例如，JSON文档可以用作键值存储，其中不同键的值可以具有不同的结构和数据类型。

JSON格式主要被设计为一种数据交换格式，用于在Web服务和JavaScript应用程序之间传递信息。事实上，JSON是JavaScript语言的一个子集，因此是有效的JavaScript代码。然而，JSON是一种与语言无关的数据格式，可以从几乎每种语言和环境中轻松解析和生成，包括Python。JSON语法也几乎是有效的Python代码，使其在Python中使用起来熟悉且直观。

第10章展示了一个JSON数据集的示例，其中包含东京地铁网络的图。在我们重新审视该数据集之前，让我们先简要概述JSON基础知识以及如何在Python中读写JSON。Python标准库提供了`json`模块来处理JSON格式的数据。具体来说，该模块包含用于从Python数据结构（列表或字典）生成JSON数据的函数`json.dump`和`json.dumps`，以及用于将JSON数据解析为Python数据结构的函数：`json.load`和`json.loads`。`loads`和`dumps`函数以Python字符串作为输入和输出，而`load`和`dump`则操作文件句柄，并将数据读写到文件中。

例如，我们可以通过调用`json.dumps`函数生成Python列表的JSON字符串。返回值是给定Python列表的JSON字符串表示，它与可用于创建该列表的Python代码非常相似。然而，一个显著的例外是Python值None，在JSON中表示为null值。

```
In [158]: data = ["string", 1.0, 2, None]
In [159]: data_json = json.dumps(data)
In [160]: data_json
Out[160]: '["string", 1.0, 2, null]'
```

要将JSON字符串转换回Python对象，我们可以使用`json.loads`。

```
In [161]: data = json.loads(data_json)
In [162]: data
Out[162]: ['string', 1.0, 2, None]
In [163]: data[0]
Out[163]: 'string'
```

我们可以使用相同的方法将Python字典存储为JSON字符串。同样，生成的JSON字符串与定义字典的Python代码几乎相同。

```
In [164]: data = {"one": 1, "two": 2.0, "three": "three"}
In [165]: data_json = json.dumps(data)
In [166]: data_json
Out[166]: '{"two": 2.0, "three": "three", "one": 1}'
```

要解析JSON字符串并将其转换回Python对象，我们再次使用`json.loads`。

```
In [167]: data = json.loads(data_json)
In [168]: data["two"]
Out[168]: 2.0
In [169]: data["three"]
Out[169]: 'three'
```

列表和字典的组合构成了通用的数据结构。例如，我们可以存储具有可变数量元素的列表或字典的列表。这类数据很难直接存储为表格数组，而更深层次的嵌套列表和字典将使其变得不切实际。当使用`json.dump`和`json.dumps`函数生成JSON数据时，我们可以选择性地给出`indent=True`参数，以获得更易于阅读的缩进JSON代码。

```
In [170]: data = {"one": [1],
    ...:         "two": [1, 2],
    ...:         "three": [1, 2, 3]}
In [171]: data_json = json.dumps(data, indent=True)
In [172]: data_json
Out[172]: {
    "two": [
        1,
        2
    ],
    "three": [
        1,
        2,
        3
    ],
    "one": [
        1
    ]
}
```

作为更复杂数据结构的一个示例，考虑一个包含列表、字典、元组列表和文本字符串的字典。我们可以使用与前面文本中相同的方法，使用`json.dumps`生成数据结构的JSON表示，但在这里，我们使用`json.dump`函数将内容写入文件。与`json.dumps`相比，它还接受一个文件句柄作为第二个参数，该参数需要预先创建。

```
In [173]: data = {"one": [1],
    ...:         "two": {"one": 1, "two": 2},
    ...:         "three": [(1,), (1, 2), (1, 2, 3)],
    ...:         "four": "a text string"}
In [174]: with open("data.json", "w") as f:
    ...:     json.dump(data, f)
```

结果是Python数据结构的JSON表示被写入`data.json`文件。

```
In [175]: !cat data.json
{"four": "a text string", "two": {"two": 2, "one": 1}, "three": [[1], [1, 2], [1, 2, 3]], "one": [1]}
```

要读取和解析JSON格式的文件为Python数据结构，我们可以使用`json.load`，我们需要向其传递一个已打开文件的句柄。

```
In [176]: with open("data.json", "r") as f:
    ...:     data_from_file = json.load(f)
In [177]: data_from_file["two"]
Out[177]: [1, 2]
In [178]: data_from_file["three"]
Out[178]: [[1], [1, 2], [1, 2, 3]]
```

`json.load`返回的数据结构并不总是与使用`json.dump`存储的完全相同。JSON以Unicode存储，因此`json.load`返回的数据结构中的字符串始终是Unicode字符串。此外，正如我们从前面的示例中看到的，JSON不区分元组和列表，`json.load`总是生成列表而不是元组，并且字典键的显示顺序只有在使用`dumps`和`dump`函数的`sorted_keys=True`参数时才得到保证。

既然我们知道了如何使用`json`模块将Python列表和字典转换为JSON表示以及从JSON表示转换回来，那么值得重新审视第10章中的东京地铁数据集。这是一个更现实的数据集，是一个混合了字典、可变长度列表和字符串值的数据结构的示例。JSON文件的前20行如下所示。

```
In [179]: !head -n 20 tokyo-metro.json
{
    "C": {
        "color": "#149848",
        "transfers": [
            [
                "C3",
                "F15"
            ],
            [
                "C4",
                "Z2"
            ],
```

# 第18章 数据输入与输出

```python
[
    "C4",
    "G2"
],
[
    "C7",
    "M14"
],
```

要将JSON数据加载到Python数据结构中，我们使用`json.load`，其方式与之前相同。

```python
In [180]: with open("tokyo-metro.json", "r") as f:
   ...:     data = json.load(f)
```

结果是一个字典，其中每个地铁线路对应一个键。

```python
In [181]: data.keys()
Out[181]: ['N', 'M', 'Z', 'T', 'H', 'C', 'G', 'F', 'Y']
```

每条地铁线路的字典值本身也是一个字典，包含线路颜色、换乘点列表以及线路上各站之间的行驶时间。

```python
In [182]: data["C"].keys()
Out[182]: ['color', 'transfers', 'travel_times']
In [183]: data["C"]["color"]
Out[183]: '#149848'
In [184]: data["C"]["transfers"]
Out[184]: [['C3', 'F15'], ['C4', 'Z2'], ['C4', 'G2'], ['C7', 'M14'],
          ['C7', 'N6'],
          ['C7', 'G6'], ['C8', 'M15'], ['C8', 'H6'], ['C9', 'H7'],
          ['C9', 'Y18'],
          ['C11', 'T9'], ['C11', 'M18'], ['C11', 'Z8'], ['C12', 'M19'],
          ['C18', 'H21']]
```

将数据集加载为Python字典和列表的嵌套结构后，我们可以遍历并轻松筛选数据结构中的项目，例如，使用Python的列表推导式语法。以下示例演示了如何选择C线上行驶时间为1分钟的连接节点集合。

```python
In [185]: [(s, e, tt) for s, e, tt in data["C"]["travel_times"] if tt == 1]
Out[185]: [('C3', 'C4', 1), ('C7', 'C8', 1), ('C9', 'C10', 1)]
```

字典的层次结构和存储在字典中的列表的可变长度，使得这成为数据集没有严格结构的一个好例子，因此适合存储在像JSON这样通用的格式中。

### 序列化

上一节使用JSON格式生成了内存中Python对象（如列表和字典）的表示。这个过程称为序列化，在这种情况下，它产生了对象的JSON纯文本表示。JSON格式的一个优点是它与语言无关，可以很容易地被其他软件读取。它的缺点是JSON文件空间效率不高，并且只能用于序列化有限类型的对象（列表、字典、基本类型，如上一节所述）。许多替代序列化技术解决了这些问题。这里，我们简要介绍两种解决空间效率问题和可序列化对象类型的替代方案：msgpack库和Python pickle模块。

msgpack是一种用于高效存储类似JSON数据的二进制协议。msgpack软件可用于多种语言和环境。有关该库及其Python绑定的更多信息，请参阅项目网页 http://msgpack.org。类似于JSON模块，msgpack库提供了两组函数，分别操作字节列表（`msgpack.packb`和`msgpack.unpackb`）和文件句柄（`msgpack.pack`和`msgpack.unpack`）。`pack`和`packb`函数将Python数据结构转换为二进制表示，而`unpack`和`unpackb`函数执行相反的操作。例如，东京地铁数据集的JSON文件相对较大，在磁盘上占用约27 KB。

```python
In [186]: !ls -lh tokyo-metro.json
-rw-r--r--@ 1 rob  staff  27K Apr  7 23:18 tokyo-metro.json
```

使用msgpack而非JSON打包数据结构会生成一个更小的文件，大约3 KB。

```python
In [187]: data_pack = msgpack.packb(data)
In [188]: type(data_pack)
Out[188]: bytes
In [189]: len(data_pack)
Out[189]: 3021
In [190]: with open("tokyo-metro.msgpack", "wb") as f:
   ...:     f.write(data_pack)
In [191]: !ls -lh tokyo-metro.msgpack
-rw-r--r--@ 1 rob  staff  3.0K Apr  8 00:40 tokyo-metro.msgpack
```

更准确地说，数据集的字节列表表示仅使用3021字节。在存储空间或带宽至关重要的应用中，这可能是一个显著的改进。然而，我们为这种增加的存储效率付出的代价是必须使用msgpack库来解包数据，并且它使用二进制格式，因此不是人类可读的。这是否是一个可接受的权衡取决于具体的应用程序。要解包二进制msgpack字节列表，我们可以使用`msgpack.unpackb`函数，它会恢复原始数据结构。

```python
In [192]: del data
In [193]: with open("tokyo-metro.msgpack", "rb") as f:
   ...:     data_msgpack = f.read()
   ...:     data = msgpack.unpackb(data_msgpack)
In [194]: list(data.keys())
Out[194]: ['T', 'M', 'Z', 'H', 'F', 'C', 'G', 'N', 'Y']
```

JSON序列化的另一个问题是只有某些类型的Python对象可以存储为JSON。Python pickle模块可以为几乎任何Python对象创建二进制表示，包括类实例和函数。pickle模块遵循与json模块相同的使用模式：我们有`dump`和`dumps`函数用于将对象序列化到字节数组和文件句柄，以及`load`和`loads`用于反序列化pickle对象。

> 7 关于pickle的替代方案，另请参阅dill库 https://pypi.org/project/dill。

```python
In [195]: with open("tokyo-metro.pickle", "wb") as f:
   ...:     pickle.dump(data, f)
In [196]: del data
In [197]: !ls -lh tokyo-metro.pickle
-rw-r--r--@ 1 rob  staff  8.5K Apr  8 00:40 tokyo-metro.pickle
```

pickle对象的大小比JSON序列化小得多，但比msgpack产生的序列化大。我们可以使用`pickle.load`函数恢复pickle对象，该函数需要一个文件句柄作为参数。

```python
In [198]: with open("tokyo-metro.pickle", "rb") as f:
   ...:     data = pickle.load(f)
In [199]: data.keys()
Out[199]: dict_keys(['T', 'M', 'Z', 'H', 'F', 'C', 'G', 'N', 'Y'])
```

`pickle`的主要优点是几乎任何类型的Python对象都可以被序列化。然而，Python pickle不能被非Python编写的软件读取，并且由于Python版本之间以及定义pickle对象的不同库版本之间的兼容性无法始终得到保证，它也不是长期存储的推荐格式。如果可能，使用JSON序列化基于列表和字典的数据结构通常是更好的方法。如果文件大小是个问题，msgpack库提供了一个流行且易于访问的JSON替代方案。

## 总结

本章回顾了用于读写磁盘上数值数据的标准数据格式。我们介绍了一些可用于处理这些格式的Python库。我们首先介绍了无处不在的CSV文件格式，这是一种简单透明的格式，适用于小型和简单的数据集。这种格式的主要优点是它是人类可读的纯文本，直观易懂。然而，在处理数值数据时，它缺乏许多理想的功能，例如描述数据的元数据和对多个数据集的支持。当数据的大小和复杂性增长到超出CSV格式易于处理的范围时，HDF5格式自然成为数值数据的首选格式。HDF5是一种二进制文件格式，因此它不是像CSV那样的人类可读格式。但是有很好的工具可以探索HDF5文件中的内容，无论是通过编程方式还是使用命令行和基于图形用户界面的用户界面。事实上，由于可以在属性中存储元数据，HDF5是自描述数据的绝佳格式。它也是一种非常高效的数值数据文件格式，在I/O和存储方面都很高效，甚至可以用作计算不适合计算机内存的超大数据集的数据模型。

总的来说，HDF5是数值计算的一个奇妙工具，任何从事计算工作的人都应该从中受益匪浅。我们还回顾了Parquet格式，它作为HDF5的补充，为表格数据提供了更直接和高性能的存储解决方案，特别适合大型累积数据集或需要定期修剪的情况。在本章末尾，我们还简要回顾了JSON、msgpack和Python pickle，用于将数据序列化为文本和二进制格式。

## 延伸阅读

CSV文件的非正式规范在RFC 4180中给出，http://tools.ietf.org/html/rfc4180。它概述了CSV格式的许多常用功能，尽管并非所有CSV读取器和写入器都符合本文档的每个方面。A. Collette所著的《Python and HDF5》（O'Reilly，2013）由h5py的创建者提供了关于HDF5格式和h5py库的易懂且信息丰富的介绍。它是同样值得阅读关于NetCDF（网络通用数据格式）的资料，[www.unidata.ucar.edu/software/netcdf](http://www.unidata.ucar.edu/software/netcdf)，这是另一种广泛使用的数值数据格式。Pandas库还提供了我们在此讨论之外的I/O功能，例如读取Excel文件（`pandas.io.excel.read_excel`）和固定宽度格式（`read_fwf`）的能力。

关于JSON格式，该格式的简洁但完整的规范可在网站[https://json.org](https://json.org)上找到。随着数据在计算中扮演日益重要的角色，近年来格式和数据存储技术迅速多样化。作为计算实践者，从数据库（如SQL和NoSQL数据库）读取数据现在也是一项重要任务。Python提供了一个通用的数据库API，用于标准化来自Python应用程序的数据库访问，如PEP 249（[www.python.org/dev/peps/pep-0249](http://www.python.org/dev/peps/pep-0249)）所述。另一个用于从Python读取数据库的著名项目是SQLAlchemy（[www.sqlalchemy.org](http://www.sqlalchemy.org)）。

## 第19章

## 代码优化

本书使用Python及其库生态系统探讨了各种科学和技术计算主题。正如本书第一章所提及的，用于科学计算的Python环境通常在适合探索性计算和快速原型设计（以最小化开发工作量）的高级环境与最小化应用程序运行时间的高性能计算之间取得了良好平衡。高性能数值计算并非通过Python语言本身实现，而是通过利用外部编译库（通常用C或Fortran编写）来实现。因此，在严重依赖NumPy和SciPy等库的计算应用中，大部分数值计算由编译代码执行，其性能远优于纯Python实现的计算。

因此，高性能Python程序的关键在于高效利用NumPy和SciPy等库进行基于数组的计算。绝大多数科学和技术计算都可以用常见的数组操作和基本计算例程来表达。本书大部分内容致力于通过介绍不同科学计算领域的主要Python库来探索这种使用Python进行科学计算的风格。然而，偶尔会遇到无法轻松表述为数组表达式或不符合现有计算模式的计算。在这种情况下，可能需要从头开始实现计算，例如使用纯Python代码。但是，与用编译语言编写的等效代码相比，纯Python代码往往较慢，如果纯Python的性能开销过大，可能需要探索替代方案。传统的解决方案是用C或Fortran等语言编写一个外部库来执行耗时的计算，并使用扩展模块创建与Python代码的接口。

有几种方法可以为Python创建扩展模块。最基本的方法是使用Python的C API构建一个扩展模块，其中包含用C实现的函数，可以从Python调用。这通常非常繁琐且需要大量工作。Python标准库提供了ctypes模块来简化Python与C之间的接口。其他替代方案包括用于将Python与C接口的CFFI（C外部函数接口）库¹，以及用于生成Python与Fortran之间接口的F2PY²程序。这些都是将Python与编译代码接口的有效工具，它们在使Python适用于科学计算方面都发挥着重要作用。然而，使用这些工具需要Python以外的编程技能和努力，并且当处理已经用C或Fortran等语言编写的代码库时，它们最为有用。

对于新的开发，有一些更接近Python的替代方案值得考虑，然后再直接用编译语言完整实现问题。本章探讨了两种这样的方法：Numba和Cython。它们提供了Python和低级语言之间的中间地带，既保留了高级语言的许多优势，又实现了与编译代码相当的性能。

¹https://cffi.readthedocs.org
²https://numpy.org/doc/stable/f2py/index.html

# 第19章 代码优化

Numba是一个用于使用NumPy的Python代码的即时（JIT）编译器，它生成的机器代码比原始Python代码执行效率更高。为了实现这一点，Numba利用了LLVM编译器套件（https://llvm.org），这是一个因其模块化和可重用设计及接口而广受欢迎的编译器工具链，例如，它使得像Numba这样的应用成为可能。Numba是一个相对较新的项目，尚未在许多科学计算库中广泛使用。但它是一个有前景的项目，得到了Continuum Analytics Inc.³的坚实支持，并且很可能在Python科学计算中拥有光明的未来。

**Numba** Numba库提供了一个基于LLVM编译器的Python和NumPy代码的即时编译器。Numba的主要优势在于，它可以在对原始Python代码进行最小或无需更改的情况下生成机器代码。有关该项目及其文档的更多信息，请参阅项目网页 https://numba.pydata.org。在撰写本文时，该库的最新版本是0.58.0。Numba是由Continuum Analytics Inc.创建的开源项目。

Cython是Python语言的超集，可以自动翻译成C或C++并编译成机器代码，其运行速度比Python代码快得多。Cython在面向计算的Python项目中被广泛使用，用于加速代码库中时间关键的部分，而这些代码库的其他部分是用Python编写的。本书前面使用的几个库都严重依赖Cython。这些库包括NumPy、SciPy、Pandas和scikit-learn，仅举几例。

**Cython** Cython库将Python代码或装饰过的Python代码翻译成C或C++，然后可以编译成二进制扩展模块。有关该项目及其文档的更多信息，请参阅项目网页 https://cython.org。在撰写本文时，Cython的最新版本是3.0.0。

本章探讨了Numba和Cython如何加速最初用Python编写的代码。当Python实现速度慢到无法接受时，可以尝试这些方法。然而，在优化任何用Python编写的内容之前，建议首先对代码进行性能分析，例如使用cProfile模块或IPython的性能分析工具（见第1章），并准确识别代码的哪些部分是瓶颈。如果可以识别出明显的瓶颈，它们可能是优化工作的良好候选对象。第一次优化尝试应该是以最有效的方式使用现有库（如NumPy和SciPy）来解决手头的问题，并尽可能高效地使用Python语言本身。⁴只有当现有库没有提供允许我们高效实现计算的函数和方法时，我们才应该考虑使用Numba或Cython来优化我们的代码。代码优化应仅作为最后手段，因为过早优化通常徒劳无功，并且会导致可维护性较差的代码：“过早优化是万恶之源”（Donald Knuth）。

³ Anaconda Python环境的制作商，见第1章和附录。
⁴ 例如，仔细考虑使用哪些数据结构，并充分利用迭代器以避免不必要的内存复制操作。

## 导入模块

本章涉及 Numba 和 Cython。Numba 作为常规 Python 模块使用。我们假设该库已通过以下方式完整导入。

```
In [1]: import numba
```

Cython 可以通过多种方式使用，如本章后续所示。通常，当从 Python 使用 Cython 代码时，我们不需要显式导入 Cython 库，而是导入 Cython 提供的 pyximport 库，并使用 `pyximport.install()` 注册一个导入钩子。

```
In [2]: import pyximport
```

这改变了 Python 模块的导入方式，允许我们直接导入以 `.pyx` 结尾的 Cython 文件，就像它们是纯 Python 模块一样。有时，显式导入 Cython 库也很有用，这种情况下我们假设它是通过以下方式导入的。

```
In [3]: import cython
```

基础数值计算和绘图还需要 NumPy 和 Matplotlib 库。

```
In [4]: import numpy as np
In [5]: import matplotlib.pyplot as plt
```

## Numba

Numba 库最吸引人的特点之一是，它通常可以用来加速使用 NumPy 的 Python 代码，而无需修改目标代码。我们需要做的只是用 `@numba.jit` 装饰器装饰一个函数，这将使该函数被即时编译成比纯 Python 代码快数百倍甚至更多的代码。这种加速主要适用于使用 NumPy 数组的函数，Numba 可以为这些函数自动执行类型推断，并为所需的类型签名生成优化代码。

要开始使用 Numba，考虑以下简单问题：计算数组中所有元素的和。在 Python 中使用 for 循环实现这个计算函数很简单。

```
In [6]: def py_sum(data):
    ...:     s = 0
    ...:     for d in data:
    ...:         s += d
    ...:     return s
```

尽管这个函数几乎微不足道，但它很好地说明了 Numba 的潜力和威力。Python 中的 for 循环由于 Python 的灵活性和动态类型而出了名的慢。为了量化这个说法并基准测试 `py_sum` 函数，我们生成一个包含 50,000 个随机数的数组，并使用 `%timeit` IPython 命令来测量典型的计算时间。

```
In [7]: data = np.random.randn(50000)
In [8]: %timeit py_sum(data)
100 loops, best of 3: 8.43 ms per loop
```

结果表明，在这个特定系统上，使用 `py_sum` 函数对 `data` 数组中的 50,000 个元素求和通常需要 8.43 毫秒。与其他方法相比，这不是一个好的性能。通常的解决方案是使用数组操作，例如 NumPy 提供的操作，而不是手动迭代数组。确实，NumPy 提供了 `sum` 函数，它正是我们这里想要做的。为了验证前面定义的 `py_sum` 函数产生的结果与 NumPy 的 `sum` 函数相同，我们首先发出一个 `assert` 语句来确认这一点。

```
In [9]: assert abs(py_sum(data) - np.sum(data)) < 1e-10
```

由于 `assert` 没有引发错误，我们得出结论，这两个函数产生相同的结果。接下来，我们使用与前面示例相同的方式，使用 `%timeit` 对 NumPy 的 `sum` 函数进行基准测试。

```
In [10]: %timeit np.sum(data)
10000 loops, best of 3: 29.8 µs per loop
```

NumPy 的 `sum` 函数比 `py_sum` 函数快数百倍，这表明使用向量化表达式和操作（例如 NumPy 提供的）是 Python 中获得良好性能的关键。在其他使用 `for` 循环的函数中也会看到同样的现象。例如，考虑累积和 `py_cumsum`，它接受一个数组作为输入并产生一个数组作为输出。

```
In [11]: def py_cumsum(data):
    ...:     out = np.zeros_like(data)
    ...:     s = 0
    ...:     for n in range(len(data)):
    ...:         s += data[n]
    ...:         out[n] = s
    ...:     return out
```

对这个函数进行基准测试也给出了比相应的基于数组的 NumPy 函数慢得多的结果。

```
In [12]: %timeit py_cumsum(data)
100 loops, best of 3: 14.4 ms per loop
In [13]: %timeit np.cumsum(data)
10000 loops, best of 3: 147 µs per loop
```

让我们看看 Numba 如何加速缓慢的 `py_sum` 和 `py_cumsum` 函数。要激活函数的 JIT 编译，我们应用装饰器 `@numba.jit`。

```
In [14]: @numba.jit
    ...: def jit_sum(data):
    ...:     s = 0
    ...:     for d in data:
    ...:         s += d
    ...:     return s
```

接下来，我们验证 JIT 编译的函数产生的结果与 NumPy 的 sum 函数相同，并使用 `%timeit` 函数对其进行基准测试。

```
In [15]: assert abs(jit_sum(data) - np.sum(data)) < 1e-10
In [16]: %timeit jit_sum(data)
10000 loops, best of 3: 47.7 µs per loop
```

与纯 Python 函数相比，`jit_sum` 函数快了大约 300 倍，并且达到了与 NumPy sum 函数相当的性能，尽管它是用纯 Python 编写的。

除了在定义函数时应用 `numba.jit` 装饰器来 JIT 编译函数外，我们还可以事后应用该装饰器。例如，要 JIT 编译我们之前定义的 `py_cumsum` 函数，我们可以使用以下方法。

```
In [17]: jit_cumsum = numba.jit()(py_cumsum)
```

我们验证生成的 `jit_cumsum` 函数产生的结果与相应的 NumPy 函数相同，并使用 `%timeit` 对其进行基准测试。

```
In [18]: assert np.allclose(np.cumsum(data), jit_cumsum(data))
In [19]: %timeit jit_cumsum(data)
10000 loops, best of 3: 66.6 µs per loop
```

在这种情况下，`jit_cumsum` 函数的性能比 NumPy 的 `cumsum` 函数高出两倍。NumPy 的 `cumsum` 函数比 `jit_cumsum` 函数更通用，因此这种比较并不完全公平，但值得注意的是，通过使用单个函数装饰器对 Python 代码进行 JIT 编译，我们可以达到与编译代码相当的性能。这使我们能够在 Python 中使用基于循环的计算而不会出现性能下降，这对于不容易用向量化形式编写的算法特别有用。

这类算法的一个例子是 Julia 分形的计算，它需要对复平面上具有坐标点的矩阵的每个元素进行可变次数的迭代：复平面上的点 z 属于 Julia 集，如果迭代公式 z ← z² + c 在大量迭代后不发散。因此，为了生成 Julia 分形图，我们可以循环遍历一组坐标点，迭代 z ← z² + c，并存储发散超过某个预定界限（在以下实现中绝对值大于 2.0）所需的迭代次数。

```
In [20]: def py_julia_fractal(z_re, z_im, j):
    ...:     for m in range(len(z_re)):
    ...:         for n in range(len(z_im)):
    ...:             z = z_re[m] + 1j * z_im[n]
    ...:             for t in range(256):
    ...:                 z = z ** 2 - 0.05 + 0.68j
    ...:                 if np.abs(z) > 2.0:
    ...:                     j[m, n] = t
    ...:                     break
```

当使用显式循环时，这个实现很简单，但这三个嵌套循环在纯 Python 中慢得令人望而却步。然而，通过使用 Numba 进行 JIT 编译，我们可以获得显著的加速。

默认情况下，Numba 在无法生成优化代码时会优雅地回退到标准 Python 解释器。此规则的一个例外是当给 `numba.jit` 提供 `nopython=True` 参数时，这种情况下，如果 Numba 无法生成静态类型代码，JIT 编译将失败。

当自动类型推断失败时，Numba 生成的 JIT 编译代码通常不会提供任何加速，因此通常建议使用 `nopython=True` 参数给 `jit` 装饰器，以便在生成的 JIT 编译代码不太可能导致加速时快速失败。为了协助 Numba 进行代码生成，有时显式定义函数体中出现的变量类型会很有帮助，我们可以使用 `jit` 装饰器的 `locals` 关键字参数来实现，该参数可以分配给一个将符号名称映射到显式类型的字典。例如，`locals=dict(z=numba.complex)` 指定变量 `z` 是一个复数。然而，在当前示例中，我们不需要显式指定局部变量的类型，因为它们都可以从传递给函数的 NumPy 数组的数据类型推断出来。我们可以通过在装饰 `py_julia_fractal` 函数时使用 `numba.jit` 的 `nopython=True` 参数来验证这一点。

```
In [21]: jit_julia_fractal = numba.jit(nopython=True)(py_julia_fractal)
```

接下来，我们调用生成的 `jit_julia_fractal` 函数来计算 Julia 集。注意，我们在这里编写函数时，所有涉及的 NumPy 数组都在函数外部定义。这有助于 Numba 识别计算中涉及的类型，并允许它在 JIT 编译中生成高效的代码。

```
In [22]: N = 1024
In [23]: j = np.zeros((N, N), np.int64)
In [24]: z_real = np.linspace(-1.5, 1.5, N)
In [25]: z_imag = np.linspace(-1.5, 1.5, N)
In [26]: jit_julia_fractal(z_real, z_imag, j)
```

调用 `jit_julia_fractal` 函数后，计算结果存储在 `j` 数组中。为了可视化结果，我们可以使用 Matplotlib 的 `imshow` 函数绘制 `j` 数组。结果如图 19-1 所示。

```
In [27]: fig, ax = plt.subplots(figsize=(8, 8))
   ...: ax.imshow(j, cmap=plt.cm.RdBu_r, extent=[-1.5, 1.5, -1.5, 1.5])
   ...: ax.set_xlabel("$\mathrm{Re}(z)$", fontsize=18)
   ...: ax.set_ylabel("$\mathrm{Im}(z)$", fontsize=18)
```

# 第19章 代码优化

![](img/c21a613daf57e966c53c70908dccca0c_473_0.png)

图19-1. 由使用Numba的JIT编译Python函数生成的Julia分形

我们可以使用`%timeit`命令来比较纯Python函数`py_julia_fractal`和对应的JIT编译函数`jit_julia_fractal`的速度。

```
In [28]: %timeit py_julia_fractal(z_real, z_imag, j)
1 loops, best of 3: 60 s per loop
In [29]: %timeit jit_julia_fractal(z_real, z_imag, j)
10 loops, best of 3: 140 ms per loop
```

在这种情况下，通过仅为Python函数添加一个装饰器，速度提升达到了惊人的430倍。有了这种程度的加速，Python中的for循环实际上并不需要被刻意避免。

Numba库中另一个有用的装饰器是`numba.vectorize`。它从一个为标量输入和输出编写的内核函数生成并JIT编译一个向量化函数，这与NumPy的`vectorize`函数非常相似。例如，考虑Heaviside阶跃函数：

$$\Theta(x) = \begin{cases} 0, & x < 0 \\ \frac{1}{2}, & x = 0 \\ 1, & x > 0 \end{cases}$$

如果我们想为标量输入$x$实现这个函数，可以使用以下代码。

```
In [30]: def py_Heaviside(x):
    ...:     if x == 0.0:
    ...:         return 0.5
    ...:     if x < 0.0:
    ...:         return 0.0
    ...:     else:
    ...:         return 1.0
```

这个函数只适用于标量输入，如果我们想将其应用于数组或列表，就必须显式地遍历数组并对每个元素应用该函数。

```
In [31]: x = np.linspace(-2, 2, 50001)
In [32]: %timeit [py_Heaviside(xx) for xx in x]
100 loops, best of 3: 16.7 ms per loop
```

这既不方便又很慢。NumPy的vectorize函数通过自动将标量内核函数包装成一个NumPy数组感知的函数来解决不便的问题。

```
In [33]: np_vec_Heaviside = np.vectorize(py_Heaviside)
In [34]: np_vec_Heaviside(x)
Out[34]: array([ 0., 0., ..., 1., 1., 1.])
```

然而，NumPy的vectorize函数并没有解决性能问题。正如我们通过使用%timeit对np_vec_Heaviside函数进行基准测试所看到的，其性能与显式循环遍历数组并连续调用py_Heaviside函数处理每个元素相当。

```
In [35]: %timeit np_vec_Heaviside(x)
100 loops, best of 3: 13.6 ms per loop
```

使用NumPy数组表达式而不是对用Python编写的标量内核使用NumPy vectorize可以获得更好的性能。

```
In [36]: def np_Heaviside(x):
    ...:     return (x > 0.0) + (x == 0.0)/2.0
In [37]: %timeit np_Heaviside(x)
1000 loops, best of 3: 268 µs per loop
```

然而，使用Numba和vectorize装饰器可以获得更好的性能，该装饰器接受一个函数签名列表来生成JIT编译的代码。这里，我们为两个签名生成向量化函数——一个接受32位浮点数数组作为输入和输出，定义为`numba.float32(numba.float32)`；另一个接受64位浮点数数组作为输入和输出，定义为`numba.float64(numba.float64)`。

```
In [38]: @numba.vectorize([numba.float32(numba.float32),
       ...:                   numba.float64(numba.float64)])
       ...: def jit_Heaviside(x):
       ...:     if x == 0.0:
       ...:         return 0.5
       ...:     if x < 0:
       ...:         return 0.0
       ...:     else:
       ...:         return 1.0
```

对生成的`jit_Heaviside`函数进行基准测试，显示了我们所考察方法中的最佳性能。

```
In [39]: %timeit jit_Heaviside(x)
10000 loops, best of 3: 58.5 µs per loop
```

`jit_Heaviside`函数可以像任何NumPy通用函数一样使用，包括支持广播和其他NumPy特性。为了证明该函数确实实现了所需的功能，我们可以在一个简单的输入值列表上进行测试。

```
In [40]: jit_Heaviside([-1, -0.5, 0.0, 0.5, 1.0])
Out[40]: array([ 0. ,  0. ,  0.5,  1. ,  1. ])
```

本节探讨了使用Numba库通过JIT编译来加速Python代码。我们研究了四个例子：两个简单的例子演示了Numba的基本用法，即数组的求和与累积求和。对于一个更实际的Numba案例，它不容易用向量表达式来定义，我们研究了Julia集的计算。最后，我们通过实现Heaviside阶跃函数探讨了标量内核的向量化。这些例子展示了Numba的典型使用模式，但Numba库中还有更多值得探索的内容，例如为GPU生成代码。有关此主题和其他主题的更多信息，请参阅Numba官方文档 https://numba.pydata.org。

## Cython

与Numba类似，Cython是加速Python代码的一种解决方案，尽管Cython采用了一种完全不同的方法来解决这个问题。Numba是一个Python库，它将纯Python代码转换为LLVM代码，然后JIT编译成机器码；而Cython是一种编程语言，是Python编程语言的超集：Cython用类似C的特性扩展了Python。最值得注意的是，Cython允许我们使用显式和静态类型声明。Cython引入的Python扩展的目的是使将代码翻译成高效的C或C++代码成为可能，这些代码可以编译成Python扩展模块，从而可以从常规Python代码中导入和使用。

Cython有两个主要用途：加速Python代码和生成用于与编译库交互的包装器。使用Cython时，我们需要修改目标Python代码，因此与使用Numba相比，涉及的工作稍多一些，并且我们需要学习Cython的语法和行为才能用它来加速Python代码。然而，Cython提供了对Python代码处理方式更细粒度的控制，并且Cython还具有超出Numba范围的功能，例如生成Python与外部库之间的接口，以及加速不使用NumPy数组的Python代码。

虽然Numba使用透明的即时编译，但Cython主要设计为使用传统的提前编译。有几种方法可以将Cython代码编译成Python扩展模块，每种方法都有不同的用途。我们首先回顾编译Cython代码的选项，然后介绍对加速用Python编写的计算有用的Cython特性。本节主要使用与上一节使用Numba时相同的示例，以便我们可以轻松地比较这两种方法和结果。接下来，让我们看看如何加速上一节中定义的`py_sum`和`py_cumsum`函数。

要从Python使用Cython代码，它必须经过Cython编译管道：首先，Cython代码必须被翻译成C或C++代码，然后使用C或C++编译器将其编译成机器码。从Cython代码到C或C++的翻译可以使用`cython`命令行工具完成。它接受一个包含Cython代码的文件（我们通常使用`.pyx`文件扩展名存储），并生成一个C或C++文件。例如，考虑`cy_sum.pyx`文件，其内容如清单19-1所示。要从此Cython文件生成C文件，我们可以运行`cython cy_sum.pyx`命令。结果是`cy_sum.c`文件，我们可以使用标准C编译器将其编译成Python扩展模块。此编译步骤是平台相关的，需要正确的编译器标志和选项才能生成正确的Python扩展。

**清单19-1.** Cython文件`cy_sum.pyx`的内容

```
def cy_sum(data):
    s = 0.0
    for d in data:
        s += d
    return s
```

为了避免与C和C++代码的平台特定编译选项相关的复杂性，我们可以使用`distutils`和Cython库来自动将Cython代码翻译成有用的Python扩展模块。这需要创建一个`setup.py`脚本，该脚本调用`distutils.core`中的`setup`函数（它知道如何将C代码编译成Python扩展）和`Cython.Build`中的`cythonize`函数（它知道如何将Cython代码翻译成C代码），如清单19-2所示。准备好`setup.py`文件后，我们可以使用`python setup.py build_ext --inplace`命令编译Cython模块，该命令指示`distutils`构建扩展模块并将其放置在与源代码相同的目录中。

**清单19-2.** 可用于自动将Cython文件编译成Python扩展模块的`setup.py`脚本

```
from distutils.core import setup
from Cython.Build import cythonize
import numpy as np
setup(ext_modules=cythonize('cy_sum.pyx'),
      include_dirs=[np.get_include()],
      requires=['Cython', 'numpy'])
```

一旦Cython代码被编译成Python扩展模块，无论是手动完成还是使用`distutils`库完成，我们都可以像使用常规Python模块一样导入和使用它。

```
In [41]: from cy_sum import cy_sum
In [42]: cy_sum(data)
Out[42]: -189.70046227549025
```

# 第19章 代码优化

在本例中，使用Cython直接编译清单19-3中的纯Python代码，速度提升约30%。这是一个不错的提升，但考虑到需要经历Cython编译流程，可能并不值得。后续将讨论如何利用其他Cython特性来进一步提升性能。

**清单19-3.** Cython文件`cy_cumsum.pyx`的内容

```python
cimport numpy
import numpy
def cy_cumsum(data):
    out = numpy.zeros_like(data)
    s = 0
    for n in range(len(data)):
        s += data[n]
        out[n] = s
    return out
```

如上所示，将Cython代码显式编译为Python扩展模块，对于分发用Cython编写的预构建模块非常有用，因为使用该扩展模块时无需安装Cython。另一种方式是通过Cython附带的`pyximport`库，在模块导入时隐式调用Cython编译流程。为了能直接从Python无缝导入Cython文件，我们可以先调用`pyximport`库的`install`函数。

```python
In [45]: pyximport.install(setup_args=dict(include_dirs=np.get_include()))
```

这会修改Python `import`语句的行为，并添加对Cython `.pyx`文件的支持。当导入Cython模块时，它首先被编译为C或C++，然后编译成Python解释器可以导入的Python扩展模块格式的机器码。这些隐式步骤有时需要额外的配置，我们可以通过参数传递给`pyximport.install`函数。例如，为了能够导入使用了NumPy相关特性的Cython代码，我们需要生成的C代码针对NumPy的C头文件进行编译。我们可以通过在`install`函数的`setup_args`参数中设置`include_dirs`为`np.get_include()`的值来配置这一点，如上所示。还有其他几个选项可用，我们也可以提供自定义的编译和链接参数。详情请参阅`pyximport.install`的文档字符串。一旦调用了`pyximport.install`，我们就可以使用标准的Python `import`语句从Cython模块导入函数。

```python
In [46]: from cy_cumsum import cy_cumsum
In [47]: %timeit cy_cumsum(data)
100 loops, best of 3: 5.91 ms per loop
In [48]: %timeit py_cumsum(data)
100 loops, best of 3: 13.8 ms per loop
```

本例展示了通过Cython编译流程处理Python代码后，获得了令人欣喜但并非非常惊人的两倍速度提升。

在深入探讨如何利用Cython的详细用法来进一步提升这一加速比之前，我们先快速介绍另一种编译和导入Cython代码的方法。使用IPython，特别是Jupyter Notebook时，我们可以使用便捷的`%%cython`命令，它会自动将代码单元格中的Cython代码编译并加载为Python扩展，并使其在IPython会话中可用。要使用此命令，我们必须先使用`%load_ext cython`命令激活它。

```python
In [49]: %load_ext cython
```

激活`%%cython`命令后，我们可以在IPython会话中交互式地编写和加载Cython代码。

```python
In [50]: %%cython
...: def cy_sum(data):
...:     s = 0.0
...:     for d in data:
...:         s += d
...:     return s
In [51]: %timeit cy_sum(data)
100 loops, best of 3: 5.21 ms per loop
In [52]: %timeit py_sum(data)
100 loops, best of 3: 8.6 ms per loop
```

如前所述，通过在IPython代码单元格的第一行添加`%%cython`命令，可以直接看到速度提升。这让人联想到在函数上添加`@numba.jit`装饰器，但这两种方法的底层机制相当不同。本节的其余部分将使用这种方法来编译和加载Cython代码。使用`%%cython` IPython命令时，添加`-a`参数也很有用。这会导致Cython代码注释作为代码单元格的输出显示，如图19-2所示。注释以黄色阴影显示每一行代码，其中亮黄色表示该行代码被翻译成对Python C/API有强烈依赖的C代码，而白色行代码则直接翻译成纯C代码。在优化Cython代码时，我们通常需要力求将Cython代码翻译成尽可能纯的C代码，因此检查注释输出并寻找黄色行（通常代表代码中的瓶颈）很有帮助。作为额外好处，点击注释输出中的一行代码，可以在我们提供的Cython代码和它被翻译成的C代码之间切换。

![图19-2. 使用`%%cython` IPython命令并带`-a`参数时Cython生成的注释](img/c21a613daf57e966c53c70908dccca0c_478_0.png)

在本节的剩余部分，我们将探索使用Cython引入的语言特性来加速Cython代码的方法，这些特性对于计算问题特别有用。我们首先重新审视前面代码中给出的`cy_sum`的实现。我们第一次尝试加速此函数时使用了原始Python代码并将其通过Cython编译流程，结果我们看到了约30%的加速。要看到更大的加速，关键步骤是为函数的所有变量和参数添加类型声明。通过显式声明变量的类型，Cython编译器可以生成更高效的C代码。要指定变量的类型，我们需要使用Cython关键字`cdef`，它可以与任何标准C类型一起使用。例如，要声明一个整数类型的变量`n`，我们可以使用`cdef int n`。我们也可以使用NumPy库中的类型定义；例如，`cdef numpy.float64_t s`将变量`s`声明为64位浮点数。NumPy数组可以使用格式为`numpy.ndarray[numpy.float64_t, ndim=1] data`的类型规范进行声明，这将`data`声明为一个包含64位浮点数元素、一维（向量）且长度未指定的数组。将这种风格的类型声明添加到前面的`cy_sum`函数中，得到以下代码。

```python
In [53]: %%cython
    ...: cimport numpy
    ...: cimport cython
    ...:
    ...: @cython.boundscheck(False)
    ...: @cython.wraparound(False)
    ...: def cy_sum(numpy.ndarray[numpy.float64_t, ndim=1] data):
    ...:     cdef numpy.float64_t s = 0.0
    ...:     cdef int n, N = len(data)
    ...:     for n in range(N):
    ...:         s += data[n]
    ...:     return s
```

这个`cy_sum`函数的实现应用了两个装饰器：`@cython.boundscheck(False)`和`@cython.wraparound(False)`，它们关闭了对NumPy数组索引的耗时边界检查。这会导致代码安全性降低，但如果我们确信此函数中的NumPy数组不会被索引到其有效范围之外，我们可以通过关闭此类检查来获得额外的加速。既然我们已经显式声明了函数所有变量和参数的类型，Cython就可以生成高效的C代码，当编译成Python模块时，其性能可与使用Numba的JIT编译代码相媲美，并且与NumPy内置的`sum`函数（也是用C实现的）相差不远。

```python
In [54]: %timeit cy_sum(data)
10000 loops, best of 3: 49.2 µs per loop
In [55]: %timeit jit_sum(data)
10000 loops, best of 3: 47.6 µs per loop
In [56]: %timeit np.sum(data)
10000 loops, best of 3: 29.7 µs per loop
```

接下来，让我们将注意力转向`cy_cumsum`函数。与`cy_sum`函数一样，此函数也受益于显式类型声明。为了简化NumPy数组类型的声明，我们使用`ctypedef`关键字为`numpy.float64_t`创建一个更短的别名`FTYPE_t`。另请注意，在Cython代码中，有两种不同的导入语句：`cimport`和`import`。`import`语句可用于导入任何Python模块，但它生成的C代码会回调Python解释器，因此可能较慢。`cimport`语句的工作方式类似于常规导入，但用于导入其他Cython模块。这里`cimport numpy`导入了一个名为`numpy`的Cython模块，该模块提供了Cython

## 第19章 ■ 代码优化

对NumPy的扩展，主要是类型和函数声明。特别是，像`numpy.float64_t`这样的C风格类型是在这个Cython模块中声明的。然而，在以下代码中定义的函数里，对`numpy.zeros`的函数调用会调用NumPy模块中的`zeros`函数，为此，我们需要使用`import numpy`来包含numpy Python模块。

将这些类型声明添加到之前定义的`cy_cumsum`函数中，得到如下所示的实现。

```python
In [57]: %%cython
    ...: cimport numpy
    ...: import numpy
    ...: cimport cython
    ...:
    ...: ctypedef numpy.float64_t FTYPE_t
    ...:
    ...: @cython.boundscheck(False)
    ...: @cython.wraparound(False)
    ...: def cy_cumsum(numpy.ndarray[FTYPE_t, ndim=1] data):
    ...:     cdef int n, N = data.size
    ...:     cdef numpy.ndarray[FTYPE_t, ndim=1] out = \
    ...:         numpy.zeros(N, dtype=data.dtype)
    ...:     cdef numpy.float64_t s = 0.0
    ...:     for n in range(N):
    ...:         s += data[n]
    ...:         out[n] = s
    ...:     return out
```

对于`cy_sum`，我们看到在声明了函数中所有变量的类型后，速度有了显著提升，而`cy_cumsum`的性能现在与JIT编译的`jit_cumsum` Numba函数相当，并且比NumPy内置的`cumsum`函数更快（后者则更通用）。

```python
In [58]: %timeit cy_cumsum(data)
10000 loops, best of 3: 69.7 µs per loop
In [59]: %timeit jit_cumsum(data)
10000 loops, best of 3: 70 µs per loop
In [60]: %timeit np.cumsum(data)
10000 loops, best of 3: 148 µs per loop
```

当添加显式类型声明时，我们通过Cython编译函数获得了性能提升，但失去了通用性，因为该函数现在不能接受任何其他类型的参数。例如，原始的`py_sum`函数和NumPy的`sum`函数接受更广泛的输入类型。我们可以对Python列表以及包含浮点数和整数的NumPy数组进行求和。

```python
In [61]: py_sum([1.0, 2.0, 3.0, 4.0, 5.0])
Out[61]: 15.0
In [62]: py_sum([1, 2, 3, 4, 5])
Out[62]: 15
```

另一方面，带有显式类型声明的Cython编译版本，仅适用于我们声明的精确类型。

```python
In [63]: cy_sum(np.array([1.0, 2.0, 3.0, 4.0, 5.0]))
Out[63]: 15.0
In [64]: cy_sum(np.array([1, 2, 3, 4, 5]))
---------------------------------------------------------------------------
ValueError: Buffer dtype mismatch, expected 'float64_t' but got 'long'
```

通常希望支持多种输入类型，例如能够用同一个函数对浮点数和整数数组求和。Cython通过其`ctypedef fused`关键字提供了解决方案，使用它我们可以定义新类型，该类型是几种提供类型中的一种。例如，考虑此处`py_fused_sum`中给出的对`py_sum`函数的修改。

```python
In [65]: %%cython
    ...: cimport numpy
    ...: cimport cython
    ...:
    ...: ctypedef fused I_OR_F_t:
    ...:     numpy.int64_t
    ...:     numpy.float64_t
    ...:
    ...: @cython.boundscheck(False)
    ...: @cython.wraparound(False)
    ...: def cy_fused_sum(numpy.ndarray[I_OR_F_t, ndim=1] data):
    ...:     cdef I_OR_F_t s = 0
    ...:     cdef int n, N = len(data)
    ...:     for n in range(N):
    ...:         s += data[n]
    ...:     return s
```

这里函数是根据类型`I_OR_F_t`定义的，该类型使用`ctypedef fused`定义为`numpy.int64_t`或`numpy.float64_t`。Cython会自动生成两种类型函数所需的代码，这样我们就可以在浮点数和整数数组上使用该函数（代价是性能略有下降）。

```python
In [66]: cy_fused_sum(np.array([1.0, 2.0, 3.0, 4.0, 5.0]))
Out[66]: 15.0
In [67]: cy_fused_sum(np.array([1, 2, 3, 4, 5]))
Out[67]: 15
```

作为使用Cython加速Python代码的最后一个例子，考虑我们在上一节中看到的生成Julia集的Python代码。为了实现该函数的Cython版本，我们采用原始的Python代码，并按照前文使用的步骤，显式声明函数中使用的所有变量的类型。我们还添加了用于禁用索引边界检查和环绕的装饰器。我们既有NumPy整数数组也有浮点数组作为输入，因此我们将参数分别定义为类型`numpy.ndarray[numpy.float64_t, ndim=1]`和`numpy.ndarray[numpy.int64_t, ndim=2]`。

以下代码中给出的`cy_julia_fractal`实现还包括一个复数绝对值平方的Cython实现。该函数使用`inline`关键字声明为内联函数，这意味着编译器会在每个调用处放置函数体，而不是创建一个从这些位置调用的函数。这会导致代码量增大，但避免了额外函数调用的开销。我们还使用`cdef`而不是通常的`def`关键字来定义此函数。在Cython中，`def`定义了一个可以从Python调用的函数，而`cdef`定义了一个可以从C调用的函数。使用`cpdef`关键字，我们可以同时定义一个既可从C也可从Python调用的函数。按照此处的写法，使用`cdef`，我们无法在执行此代码单元格后从IPython会话中调用`abs2`函数，但如果我们把`cdef`改为`cpdef`，就可以调用了。

```python
In [68]: %%cython
    ...: cimport numpy
    ...: cimport cython
    ...:
    ...: cdef inline double abs2(double complex z):
    ...:     return z.real * z.real + z.imag * z.imag
    ...:
    ...: @cython.boundscheck(False)
    ...: @cython.wraparound(False)
    ...: def cy_julia_fractal(numpy.ndarray[numpy.float64_t, ndim=1] z_re,
    ...:                     numpy.ndarray[numpy.float64_t, ndim=1] z_im,
    ...:                     numpy.ndarray[numpy.int64_t, ndim=2] j):
    ...:     cdef int m, n, t, M = z_re.size, N = z_im.size
    ...:     cdef double complex z
    ...:     for m in range(M):
    ...:         for n in range(N):
    ...:             z = z_re[m] + 1.0j * z_im[n]
    ...:             for t in range(256):
    ...:                 z = z ** 2 - 0.05 + 0.68j
    ...:                 if abs2(z) > 4.0:
    ...:                     j[m, n] = t
    ...:                     break
```

如果我们使用与使用Numba JIT编译的Python实现相同的参数调用`cy_julia_fractal`函数，我们会看到两种实现具有相当的性能。

```python
In [69]: N = 1024
In [70]: j = np.zeros((N, N), dtype=np.int64)
In [71]: z_real = np.linspace(-1.5, 1.5, N)
In [72]: z_imag = np.linspace(-1.5, 1.5, N)
In [73]: %timeit cy_julia_fractal(z_real, z_imag, j)
10 loops, best of 3: 113 ms per loop
In [74]: %timeit jit_julia_fractal(z_real, z_imag, j)
10 loops, best of 3: 141 ms per loop
```

`cy_julia_fractal`实现的微弱优势主要归功于最内层循环对`abs2`函数的内联定义，以及`abs2`避免了计算平方根。在`jit_julia_fractal`中进行类似的更改会提高其性能，并大致解释了此处显示的差异。

到目前为止，我们已经探索了Cython作为一种通过将其编译成机器代码（作为Python扩展模块提供）来加速Python代码的方法。重要的是，Cython还可以创建包装器来轻松编译C和C++库。这里没有深入探讨这一点，但我们确实看一个简单的例子，说明使用Cython，我们只需几行代码就可以调用任意C库。例如，考虑C标准库中的数学库。它提供了与Python标准库中同名函数`math`类似的数学函数。要在C程序中使用这些函数，我们需要包含`math.h`头文件以获取其声明，并针对`libm`库编译和链接程序。从Cython中，我们可以使用`cdef extern from`关键字获取函数声明，之后，我们需要提供C头文件的名称，并在接下来的代码块中列出我们想要使用的函数声明。例如，为了在Cython中使用`libm`库中的`acos`函数，我们可以使用以下代码。

```
In [75]: %%cython
....: cdef extern from "math.h":
....:     double acos(double)
....:
....: def cy_acos1(double x):
....:     return acos(x)
```

这里，我们还定义了Python函数`cy_acos1`，可以从Python中调用它。

```
In [76]: %timeit cy_acos1(0.5)
10000000 loops, best of 3: 83.2 ns per loop
```

使用这种方法，我们可以将任意C函数包装成可以从常规Python代码调用的函数。这对于科学计算应用来说是一个便捷的功能，因为它使得现有的C和C++代码可以轻松地从Python中使用。Cython通过`libc`模块为标准库提供了类型声明，因此我们不需要使用`cdef extern from`来显式定义函数。对于`acos`的例子，我们可以改为使用`cimport`语句直接从`libc.math`导入函数。

```
In [77]: %%cython
....: from libc.math cimport acos
....:
....: def cy_acos2(double x):
....:     return acos(x)
In [78]: %timeit cy_acos2(0.5)
10000000 loops, best of 3: 85.6 ns per loop
```

生成的`cy_acos2`函数与之前显式从`math.h`导入的`cy_acos1`函数完全相同。比较这些C数学库函数与NumPy和Python标准数学库中相应函数的性能是很有启发性的。

```
In [79]: from numpy import arccos
In [80]: %timeit arccos(0.5)
1000000 loops, best of 3: 1.07 µs per loop
In [81]: from math import acos
In [82]: %timeit acos(0.5)
10000000 loops, best of 3: 95.9 ns per loop
```

由于NumPy数组数据结构相关的开销，NumPy版本比Python的`math`函数和Cython包装的C标准库函数大约慢十倍。

## 总结

本章探讨了使用Numba和Cython加速Python代码的方法。Numba使用即时编译生成优化的机器码，而Cython生成C代码，然后可以使用提前编译将其编译成机器码。Numba适用于纯Python代码，但严重依赖于使用NumPy数组的类型推断，而Cython则适用于Python语言的扩展，允许显式类型声明。这些方法的优势在于，我们可以在保持Python或类Python编程环境的同时，获得与编译后的机器码相当的性能。加速Python代码的关键是使用类型化变量，要么通过使用NumPy数组的类型推断（如Numba），要么通过显式声明变量的类型（如Cython）。显式类型化的代码可以翻译成比纯Python中动态类型化代码高效得多的代码，并且可以避免Python中类型查找涉及的许多开销。

Numba和Cython都是获得Python代码显著加速的便捷方式，它们通常产生性能相似的代码。Cython还提供了一种易于使用的方法来创建从Python访问的外部库接口。在Numba和Cython中，共同的主题是使用类型信息（来自NumPy数组或显式声明）来生成更高效的类型化机器码。在Python社区中，最近也出现了一种向Python语言本身添加可选类型提示支持的趋势。有关类型提示的更多详细信息，请参阅PEP 484（[www.python.org/dev/peps/pep-0484](http://www.python.org/dev/peps/pep-0484)），该PEP自Python 3.5版本起已被包含。虽然Python代码中的类型提示越来越受欢迎，但它们尚未在许多科学计算项目中广泛使用。尽管如此，这无疑是一个令人兴奋的功能，也是一个值得关注的重要发展。

## 延伸阅读

K. Smith（O'Reilly，2015）的《*Cython: A Guide for Python Programmers*》和P. Herron（Packt，2013）的《*Learning Cython Programming*》提供了关于使用Cython的详尽指南。有关Numba的更多信息，请参阅其官方文档[https://numba.pydata.org/numba-doc](https://numba.pydata.org/numba-doc)。关于使用Python进行高性能计算的详细讨论，也请参阅M. Gorelick（O'Reilly，2014）的《*High Performance Python: Practical Performant Programming for Humans*》。