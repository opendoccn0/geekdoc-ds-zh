

# 面向数据科学的Python

七天内从零开始学习Python、自然语言处理与数据科学的终极分步指南（掌握数据科学基础，提升人工智能能力）

![](img/259313e400cfcc7373b6472d87d88117_0_0.png)

# 理查德·威尔逊

# 版权所有 © 2021 理查德·威尔逊

# 保留所有权利。

未经出版商书面许可，不得以任何形式或任何方式（电子或机械，以及影印、录制或任何数据存储和检索系统）复制或传播本书的任何部分，但允许在评论中包含临时引用。

# 目录

# 第一章

- 数据科学家：这个职业的现状与培养路径
- 什么是数据科学家？
- 如何进行培训？
- 应该学习哪些语言？
- 数据科学的三剑客
- 其他工具

## 第二章

- Python简介
- 下载Python

## 第三章

- 数据科学需要学习的语言
- Python
- SQL
- Java
- Scala
- Julia
- MATLAB

## 第四章

- 机器学习算法
- KNN - 近邻算法
- SVC - 支持向量机
- 径向基核
- 数据分析数学基础

## 第五章

- 为什么选择Python？

## 第六章

- Python中的线程操作

## 第七章

- 在线程中使用with语句

## 第八章

- Python中的进程操作

## 第九章

- Python教程：在Azure搜索索引管道中调用认知服务API

## 结语

# 第一章

## 数据科学家：这个职业的现状与培养路径

普遍的看法很明确：数据科学家是“在旧金山工作的统计学家”。而且，这个职业已经流行了好几年，部分原因要归功于创业世界。但数据科学的意义远不止于此，它正成为当今最有前景的职业之一。

数据热潮让我们开始到处听到这门学科。但是，我们不禁要问，这究竟是一时的风尚，还是数据科学家已经站稳了脚跟？我们来回顾一下数据科学到底是什么，它的就业机会以及现有的培训途径。

### 什么是数据科学家？

另一种看待它的方式是乔希·威尔斯的定义。威尔斯使用了另一个定义，在我看来更准确、更直观：“数据科学家：比任何程序员都更懂统计学，同时又比任何统计学家都更懂编程的人。”更严肃地说，数据科学家就是专门从事大型数据库分析和解读的专业人士。或者换句话说，是当今任何互联网公司中最重要的专业人士之一。

### 为什么它变得流行？

哈维·帕斯托给出了答案：当前的技术不仅需要最优秀的人才，还需要数据，大量的数据。也就是说，对开放性的追求和向数据的转向，不过是企业一贯追求下一个增长点的网络面具。这对人工智能和机器学习领域适用，对几乎任何技术领域都适用。

有趣的是，数据的巨大价值与数据恰恰是地球上最丰富的资源（据估计，每天产生2.5万亿字节的新信息）形成了鲜明对比。这两者似乎很难调和。如此丰富的东西怎么可能如此有价值？即使纯粹是供需关系，积累数据也应该是微不足道的。事实也确实如此，复杂的是处理它们。

直到最近，我们还根本无法做到这一点。在90年代末，机器学习领域开始形成一个独立的实体，我们处理海量数据的能力有限，而互联网的社会性爆发则完成了剩下的工作。几年来，我们见证了这些技术的第一次大“民主化”。随之而来的是数据科学家的繁荣：没有人愿意守着一座未开发的金矿。

### 寻找数据科学家

问题是，突然之间，对一个至今几乎不存在的职位产生了巨大的需求。请记住，这需要统计知识（程序员通常不具备）和计算机知识（统计学家通常甚至无法想象）。

大多数情况下，这通过自学培训来解决，以补充培训计划本应具备但实际缺失的基本技能。因此，今天我们在数据科学领域可以找到非常多样化的职业背景。根据Burtch Works的数据，32%的在职数据科学家来自数学和统计学领域，19%来自计算机工程，16%来自其他工程领域。

### 如何进行培训

#### 学位

如今，一些大学开设了计算机工程与数学（马德里自治大学、格拉纳达大学、马德里理工大学、加泰罗尼亚理工大学、马德里康普顿斯大学、穆尔西亚自治大学、巴塞罗那自治大学）或计算机科学与统计学（巴利亚多利德大学）的双学位，如果我们考虑这个专业方向，这似乎是最佳选择。事实上，这个选项似乎比未来可能出现的“数据科学学位”更有趣：可能性更广泛，培训更多样化，让我们不至于被定型。

#### 研究生教育

研究生教育是一个非常多样化的领域。我们可以在几乎所有大学找到研究生课程、硕士或专业课程，以及数量过多的私立教育机构。举一些例子，我们有格拉纳达大学、巴塞罗那自治大学、马德里自治大学、马德里理工大学或庞培法布拉大学的研究生课程。然而，在研究生课程中，更难推荐具体的课程。关键在于寻求补充我们之前的培训，从这个意义上说，多样性是好消息。

我们在研究生培训中能找到而在之前培训中找不到的是“商业导向”成分。我们不能忘记，数据科学家的大部分工作是在公司中，这些公司希望使其数据库盈利，因此市场导向是非常可取的。事实上，许多“大数据”硕士课程是由商学院提供的，如OEI或IE商学院。

#### MOOCs

你能找到的最有趣的资源之一是MOOCs（你知道，大规模开放在线课程）。事实上，最近我们看到这种自学选项可能有很大的前途。从Coursera的大数据专项课程开始，我们可以找到世界顶尖大学的在线课程。所有这些还不包括众多学习Python或R等语言的工具。

#### 证书和其他选项

还有一系列证书或认证可以让我们保证在数据科学方面的知识：认证分析专业人士（CAP）、Cloudera认证专家：数据科学家（CCP: DS）、EMC：数据科学助理（EMCDSA）或更具体的证书，如SAS的证书。其中一些证书要求非常严格，但如果我们之前在这个领域工作过，它们是一个很好的替代选择。

其他有趣的资源是协会（如R Hispanic或Python Spain）以及像Databeers这样在全国各地非常成功的非正式团体。确实，数据科学领域的活动和会议生态系统正在开始发展，但凭借在其他领域积累的经验，它肯定会很快更新。

### 应该学习哪些语言？

实际上，正如任何初学者所知，在编程中选择哪种语言总是很复杂。在这个选择中，技术或培训因素乃至简单的个人偏好都会介入。但有一点是明确的：有些语言比其他语言更受欢迎。

### 数据科学的三剑客

#### 不可或缺的一位

- SQL：68%的数据科学家使用SQL，如果算上所有数据库，这个比例几乎能达到100%。这不仅是因为我们谈论的数据量巨大，还因为专业数据科学家使用的大部分数据都来自互联网。

#### 伟大的分野

- R：大约52%的数据科学家在日常工作中使用R。它的优势在于多年来一直是统计领域的翘楚，我们几乎可以为任何能想到的事情找到代码和包。它的劣势在于语法比其他一些正在强势崛起的现代语言更陈旧、复杂且不美观。它是那些从科学背景入门者的语言。
- Python：51%的数据科学家定期使用Python。在这种情况下，它是R的劲敌：它拥有非常好且现代的语法，但在开发生态系统方面仍有许多工作要做。然而，公平地说，Python正变得越来越有竞争力，像SciPy这样的项目正让R的日子变得艰难。它是那些从计算机背景入门者的语言。

尽管常识告诉我们每种语言在某些方面更胜一筹，但在实践中存在一定的竞争关系。就个人而言，我使用R，但我通常推荐Python。不仅因为它更美观，还因为它用途广泛，这总是一个优势。

#### 小达达尼昂

- Julia：Julia是数据科学的白色希望（尽管随着时间的推移，它似乎已经错失了良机）。这门语言旨在保留Fortran或C等语言的强大功能，同时结合新语言语法的简便性。如果今天要我打赌，我不会押注Julia。如果它想成为那些最愿意改变的Fortran程序员的避风港之外的存在，它还有很多工作要做。

### 其他工具

#### 坚不可摧的一位

- Excel：它不是一种语言，通常不受那些从事专业数据工作的人喜欢。或者当被问及为何调查显示情况相反时，他们会这么说：59%的受访者经常使用Excel。所以，最终，Office电子表格应用程序仍然很有市场。

#### 企业兄弟及其他语言和程序

- 一些语言或环境在企业惯性的推动下取得了一定成功：经典的Matlab就是如此，但它正逐渐失去分量和使用率，目前仅占6%。
- 如果我们审视调查，可以发现更多满足数据科学家实践特定需求（或他们使用的程序）的语言：Scala（17%）、Slack（10%）、Perl（12%）、C#（6%）、Mahout（3%）、Apache Hadoop（13%）或Java（23%）。
- 此外，尽管我们可能应该单独讨论它们，但在数据科学中使用着许多特定程序（免费或专有），用途各不例如，我们可以谈谈Tableau、RapidMiner或Weka。

### 劳动力市场：薪资与机遇

薪资，就像软件开发领域通常的情况一样，因地点、职能和雇主的不同而有很大差异。然而，目前这是一项报酬丰厚的专业技能。总体而言，根据KdNuggets的年度调查，自由职业者的平均薪资/收入为141,000美元，雇员为107,000美元，政府或非营利部门工作者为90,000美元；大学工作者为70,000美元。

然而，这些平均薪资必须非常谨慎地看待。虽然美国的平均薪资在103,000美元到131,000美元之间，但在西欧，这一数字在54,000美元到82,000美元之间。在西班牙，我们的情况类似，因为尽管我们（越来越小的）产品公司存在缺口，但我们有大型公司（尤其是银行）已经转向了这个领域。

数据科学与其余开发领域的区别或许在于专业人才的短缺。这种现象使得薪资相对虚高，而随着更多数据人才的出现，薪资会进行调整。因此，可以说现在正是乘上数据科学浪潮的时机。几年后，市场将会成熟，机遇将出现在其他地方。

# 第2章

## Python简介

花5分钟快速了解这门科学计算语言

你是否在寻找一门易于学习的编程语言来辅助你的科学工作？那就看看Python吧。我们将向你介绍开始使用这门简单编程语言所需的基本概念，并向你展示如何使用Python完成从执行代数计算到生成数据图形表示等各种任务。

### 科学计算回顾

科学计算涉及使用计算机来解决科学问题。更具体地说，它用于求解各种方程，从简单的非线性方程（求根）到线性代数方程组（线性数值代数），再到非线性偏微分方程组（计算物理）。

历史上，解决这些问题的数值算法是用C/C++和Fortran等语言编写的——现在仍在使用。那么Python适合什么位置呢？Python非常适合快速部署和测试新（或旧）算法，以及整合各种物理代码，这通常是在美国最好的实验室中完成的。Python简单、有趣且功能强大。那么你还等什么呢？让我们开始吧！

### 下载Python

Python完全适用于所有运行Linux或macOS操作系统的计算机。甚至可以通过使用Pythonista在iPad上运行Python。你也可以从Python.org下载Windows版本。但是，如果你打算进行科学计算，即使你不打算这样做，我也建议你下载并安装Anaconda。Anaconda提供了Python的完整安装以及许多用于科学计算的优秀包（或模块，我这样称呼它们）。它还提供了对Spyder集成开发环境的便捷访问。

### Python为你服务

安装Anaconda后，你可以点击Anaconda Navigator图标开始体验乐趣。右下角的窗口是命令提示符。只需将鼠标放在该符号的右侧，然后开始输入Python命令。如果你使用传统方法学习新的编程语言，可以开始输入`print("¡Hola Mundo!")`，然后按回车键。

你可以使用命令提示符输入一个或多个命令，以快速测试代码片段或生成作业结果。当需要使用超过几行代码时，最好单独生成并保存一个程序文件。

另一个选项，至少在Linux和MacOS上，是打开一个终端窗口，在命令提示符中输入`python`。当你这样做时，Python命令提示符就会启动，你可以开始输入命令并执行Python代码。如果相反，在终端窗口中输入`idle`，则会出现一个新窗口，显示Idle Python编辑器——它适合编写新的Python脚本并使用强大的F5命令执行它们。

### 名称包含什么？

现在你已经安装了Python，并且知道如何开始输入命令，你可以继续做一些数学和科学计算。要编程计算机来求解方程，你必须使用变量并操作代表这些变量的数字。例如，在Python中定义一个变量，在命令提示符中输入以下命令：

```
>>> x0 = 1.5
>>> x1 = 2.0
```

恭喜！你同时创建了两个新变量，名称分别为`x0`和`x1`，并分别赋值为1.5和2.0。要查看其实际效果，输入：

```
>>> x0, x1
```

或者你可以使用`print`函数：

```
>>> print(x0, x1)
```

无需将这些变量声明为实数（浮点数）或整数（整数），因为Python是一门动态类型语言；它会根据赋给变量的值动态确定变量的类型。

### 计算机与代数

你有两个变量，它们被赋予了两个数字，所以现在你可以用它们做一些简单的代数计算；你可以根据需要将它们相加、相减、相乘或相除。这是计算机最擅长的事情。要查看这个代数运算的运行，在命令提示符中输入以下命令：

```
>>> yp = x0 + x1
>>> ym = x1 - x0
>>> yt = x0 * x1
>>> yd = x1 / x0
>>> print(yp, ym, yt, yd)
```

现在你正式完成了科学计算。

### 计算机与逻辑

如果计算机只能进行代数计算，它们对科学计算的影响将非常有限。计算机同样擅长逻辑运算，这一事实使得创建复杂程序成为可能。你可能熟悉这种逻辑：如果发生A，那么就会发生B（IFTTT）。我指的并非完全如此，但与之类似。我指的是程序流程控制，即仅在特定条件下执行一行或一段（一组行）代码，而在其他条件下执行其他行或代码块的能力。要理解这真正意味着什么，请输入以下命令：

```python
>>> x1 = 2.0
>>> if x1 < 0:
    x = 0
    print("Negativo Cambiado a cero")
elif x1 == 0:
    print("cero")
else:
    print("x1 Es positivo")
```

这段代码是一个`if`代码块的示例，其中`elif`是`else if`的缩写，而`else`则在前面两个（或你需要的）代码块的测试都失败时执行。更详细的解释，请查阅Python文档中的“更多流程控制工具”。

许多科学计算算法背后的力量，与能够用不同的数据多次执行相同的代码块有关。这就是循环的用武之地。考虑以下代码片段，它使用Python内置函数`range`生成一个从0开始的10个整数的列表：

```python
>>> x0 = 1.5
>>> for i in range(10):
    x1 = x0 + i
```

这段代码执行计算`x1 = x0 + i`共10次，从`i = 0`开始，到`i = 9`结束。

### 你的函数是什么？

函数启动了一个重要的编程过程，即将大量的编程任务分解成小的子任务集，或称为函数。Python拥有内置的外部库和函数，我稍后会解释。你也可以创建自己的函数。函数使用Python关键字`def`创建，如下所示，对于名为`f`的函数，它接收输入变量`x`并返回对编程代数表达式求值的结果：

```python
>>> def f(x):
    return x**3 - 5*x**2 + 5*x + 1
>>> x0 = 1
>>> print("f(x0) = ", f(x0))
```

要创建一个计算上述函数解析导数的函数，请输入：

```python
>>> def fp(x):
    return 3*x**2 - 10*x + 5
>>> x1 = 2
>>> print("La derivada de f (x) Es: ", fp(2))
```

### 归档

到目前为止，你一直在命令提示符下输入所有Python命令，这对于简短且一次性的代码来说是可以的。但如果你正在处理一个更大的项目，或者想保存你的工作以便以后使用，我建议你创建一个新的Python文件或脚本。你可以从终端窗口使用你选择的文本编辑器来完成此操作。例如，使用`vi`，你只需输入`vi newton.py`即可创建一个名为`newton`的空文本文件，将`.py`作为文件扩展名的值，以让所有人（尤其是计算机）知道这是一个Python文件。然后，在文件打开后，你可以开始编写Python命令。

注意：Python使用空格来表示代码块。标准约定是使用四个空格来缩进一个新的代码块，例如构成函数的代码行，或一个`if-then`代码块。

编写程序的另一个重要方面是注释行，它向阅读文件的人解释脚本的作用。单行注释以井号（`#`）开头；要创建多行注释，以反斜杠后跟`#`（`\#`）开头，并写下它们。输入代码后，保存并退出编辑器。然后从终端窗口的命令行运行代码（假设你与保存的文件在同一目录下），输入`python newton.py`。

在科学计算中，通常将问题或任务分解成更小的问题或子任务是一个好主意。在Python中，这些子任务被称为模块。模块只是包含定义和声明的额外Python文件（具有`.py`文件扩展名）。模块模型也是可用的。你可以通过使用关键字`import`导入任何模块来在你的程序中使用它。例如，数学模块包含基本的数学函数，如正弦和余弦；可以通过输入关键字`import math`来使用它。

### 如何将科学计算的力量导入Python

你可能想在Python中使用的两个强大的科学计算模块是NumPy和SciPy。NumPy包含许多强大的功能，但对这个示例来说有趣的是它能够创建相同数据类型的数字集合，并将它们分配给一个称为数组的单一变量。它还具有广泛的线性代数、傅里叶变换和随机数创建功能。SciPy是主要的科学计算生态系统，包含NumPy和许多其他包，如matplotlib。以下代码提供了一个快速示例，展示如何导入NumPy以及如何在代码片段中使用它：

```python
import numpy as np
# Ahora Creamos y asignamos una lista de numeros enteros de 0 a 9 para las
# variables de x[0] a
# x[9], lo que en la practica crea un array unidimensional de Numpy
x = np.linspace(0, 9, 10)
print(x)
```

### 如何使用Python生成图形表示

从科学计算数据生成有效的图形表示是理解和传达结果的关键。实现这一重要目标的标准Python包是`matplotlib`模块。它可以轻松访问和使用，如下所示：

```python
>>> import numpy as np
>>> import matplotlib.pyplot as plt
>>> x = np.arange(0, 5, 0.1)
>>> y = np.sin(x)
>>> plt.plot(x, y)
>>> plt.show()
```

`matplotlib`模块有命令来控制线条类型、颜色和样式，以及保存图表。

## 第三章

### 数据科学需要学习哪些语言

当涉及到高级数据科学时，你不可能每次都重新发明轮子。学会掌握你所选语言提供的不同包和模块。这在多大程度上是可能的，主要取决于你可用的特定领域包！

#### 通用性

高级数据科学家将具备良好的编程技能，以及处理数字的能力。数据科学日常工作的大部分时间都用于研究和处理原始数据或“数据清洗”。为此，再复杂的机器学习包也无济于事。

#### 生产力

在快速变化的商业数据科学世界中，快速完成工作有很多好处。然而，这正是技术债务悄然滋生的原因——只有通过健全的实践才能将其最小化。

#### 性能

在某些情况下，优化代码性能至关重要，尤其是在处理大量关键数据时。编译语言通常比解释语言快得多；同样，静态类型语言比动态类型语言可靠得多。明显的折衷是牺牲生产力。在某种程度上，它们可以被视为一对轴（特异性、通用性、性能-生产力）。下面的每种语言都位于这些光谱的某个位置。记住这些基本原则，让我们看看一些在数据科学中最流行的语言。以下是研究和个人经验的结合，但绝非最终定论！按大致流行度排序如下：

### 你想知道什么？

R于1995年发布，是旧S编程语言的直系后代，它变得越来越强大。用C、Fortran和自身编写，该项目目前由R统计计算基金会支持。

**许可证：** 免费！

#### 优点

- 拥有出色的高质量、特定领域和开源软件包。R为几乎每一个可以想象的定量和统计应用都提供了一个包。这包括神经网络、非线性回归、系统发育、高级绘图等等。
- 基本安装包括全面且集成的统计函数和方法。R在处理矩阵代数方面也非常好。
- 使用`ggplot2`等库进行数据可视化是一个主要优势。

#### 不便之处

### R

#### 你想了解什么？

- 性能。毫无疑问，R 不是一种快速的语言。
- 领域特异性。R 在统计学和数据科学方面表现出色，但不太适合通用编程。
- 特殊性。R 有一些不寻常的特性，可能会吸引其他语言的资深程序员。例如：索引从 1 开始、使用多种赋值运算符、非传统的数据结构。

#### 结论 - “为其设计目的而生的杰出语言”

R 是一种强大的语言，在各种统计和数据可视化应用中表现出色。作为开源软件，它拥有一个非常活跃的贡献者社区。其近期流行度的增长证明了它的有效性。

##### Python

#### 你想了解什么？

Guido van Rossum 于 1991 年推出了 Python 语言。此后，它已成为一种用途广泛、极受欢迎且被 IT 社区广泛使用的语言。目前主要版本是 3.6 和 2.7。

许可证：免费！

#### 优势

- Python 是一种非常流行且广受欢迎的通用编程语言。它提供了大量专门设计的模块和社区支持。许多在线服务都提供 Python API。
- Python 是一种易于学习的语言。低门槛使其成为编程初学者的理想入门语言。
- 像 pandas、scikit-learn 和 Tensorflow 这样的包，使 Python 成为高级机器学习应用的可靠选择。

#### 不足之处

- 安全类型：Python 是一种动态类型语言，这意味着你必须非常小心。类型错误（例如将字符串传递给期望整数的方法作为参数）必须不时预料到。
- 对于统计目的和特定数据分析，R 广泛的包选择使其比 Python 略有优势。对于通用语言，存在比 Python 更快、更安全的替代方案。

#### 结论 - “做任何事都出色”

Python 是数据科学领域非常好的语言选择，不仅适用于初学者。数据科学的大部分过程围绕着 ETL（提取-转换-加载）过程。这使得 Python 的通用性完美适应。像 Google 的 Tensorflow 这样的库使 Python 成为机器学习领域非常有趣的工作语言。

### SQL

#### 你想了解什么？

SQL（“结构化查询语言”）定义、管理和查询关系数据库。该语言于 1974 年出现，此后经历了多次实现，但基本原则保持不变。

许可证：各异 - 一些实现免费，其他则需付费。

#### 优势

- 对于查询、更新和操作关系数据库非常有效。
- 声明式语法使 SQL 成为一种通常非常易读的语言。我们 `SELECT name FROM users WHERE age > 18` 应该做什么，这一点毫无歧义！
- SQL 语言在许多应用中广泛使用，使其成为一门非常有用的语言。像 SQLAlchemy 这样的模块使得将 SQL 与其他语言集成变得容易。

#### 不足之处

- SQL 的分析能力相当有限 - 除了聚合以及求和、计数和平均数据之外，你的选择有限。
- 对于来自命令式编程背景的程序员来说，SQL 的声明式语法可能需要一个学习曲线。
- SQL 有许多不同的实现，例如 PostgreSQL、SQLite、MariaDB。它们之间的差异足够大，使得互操作性成为一个难题。

#### 结论 - “永恒而有效”

SQL 作为计算机语言比作为高级分析工具更有用。然而，数据科学的大部分过程依赖于 ETL，而 SQL 的持久性和效率证明了它是数据专家需要掌握的一门非常有用的语言。

### Java

#### 你想了解什么？

Java 是一种极其流行的多用途语言，运行在 Java 虚拟机（JVM）上。它是一个抽象的计算机系统，允许在平台之间透明地移植。目前由 Oracle 公司支持。

许可证：版本 8 - 免费！旧版本，需付费。

#### 优势

- 无处不在。许多现代系统和应用程序依赖 Java 后端。将数据科学方法直接集成到现有代码库中的能力是一个强大的工具。
- 强类型。Java 是保证类型安全的好方法。对于战略性的大数据应用，这是无价的。
- Java 是一种强大的编译语言，适用于通用用途。这使其适合编写高效的 ETL 生产代码和计算密集型机器学习算法。

#### 不足之处

- 对于临时分析和更专门的统计应用，Java 的冗长使其不太可能成为首选。像 R 和 Python 这样的动态类型脚本语言能带来更高的生产力。
- 与 R 等领域特定语言相比，Java 中可用于高级统计方法的库并不多。

#### 结论 - “数据科学的有力竞争者”

将 Java 作为数据科学首选语言有很多值得称道之处。许多公司会欣赏将数据科学生产代码无缝集成到其现有代码库中的能力。你会发现 Java 的性能和安全性是真正的优势。然而，你将无法获得其他语言中可用的广泛统计特定包。话虽如此，毫无疑问你必须考虑这一点，特别是如果你已经知道 R 和/或 Python。

### Scala

#### 你想了解什么？

Scala 由 Martin Odersky 开发并于 2004 年发布，是一种运行在 JVM 上的语言。它是一种多范式语言，允许面向对象方法和函数式方法。集群计算框架 Apache Spark 就是用 Scala 编写的。

许可证：免费！

#### 优势

- Scala + Spark = 高性能集群计算。对于处理大型数据集的人来说，Scala 是理想的语言选择。
- 多范式：Scala 程序员可以兼得两者之长。函数式和面向对象编程范式触手可及。
- Scala 被编译成 Java 字节码并在 Java 虚拟机上运行。这允许与 Java 语言本身互操作，使 Scala 成为一种非常强大、通用的语言，同时也适合数据科学。

#### 不足之处

如果你是初学者，Scala 并不是一门容易使用的语言。你最好的选择是下载 sbt 并配置一个 IDE，如 Eclipse 或 IntelliJ，并安装特定的 Scala 插件。

语法和类型系统通常被描述为复杂。这为那些来自 Python 等动态语言的人创造了一个陡峭的学习曲线。

#### 结论 - “大数据的完美选择”

当涉及到使用集群计算处理大数据时，Scala + Spark 是极好的解决方案。如果你有 Java 和其他静态语言的经验，你也会欣赏 Scala 的这些特性。然而，如果你的应用程序处理的数据量不足以证明 Scala 额外复杂性的合理性，那么使用其他语言（如 R 或 Python）你的生产力可能会高得多。

### Julia

#### 你想了解什么？

Julia 发布仅 5 年多，在数字计算领域留下了深刻印象。其形象因包括许多金融公司在内的多个大型组织的快速采用而得到加强。

许可证：免费！

#### 优势

- Julia 是一种 JIT 编译语言（“即时编译”），这使其性能出色。它还提供了像 Python 这样的解释型语言的简单性、动态类型和脚本特性。
- Julia 专为数字分析设计。它也能够进行通用编程。
- 可读性。许多语言用户将其列为关键优势。

#### 不足之处

- 成熟度。作为一种新语言，一些 Julia 用户在使用包时遇到了不稳定性。但基本语言本身足够稳定，可用于生产环境。
- 有限的包是语言年轻和开发社区规模小的另一个后果。与 R 和 Python 不同，Julia 目前（暂时）没有同样丰富的包选择。

#### 结论 - "未来可期"

Julia 语言的主要问题在于其本身无法被苛责。作为一种新开发的语言，它尚未像其主要替代品 Python 和 R 那样成熟并准备好投入生产环境。但如果你愿意保持耐心，你完全有理由在未来几年特别关注这门语言的发展。

### MATLAB

#### 你想了解什么？

MATLAB 是一种在学术和工业领域广为人知的数字计算机语言。它由 MathWorks 公司开发并授权使用，该公司成立于 1984 年，旨在将该软件商业化。

许可证
所有者 - 价格因您的使用场景而异

#### 优势

-   专为数字计算设计。MATLAB 非常适合具有复杂数学要求的定量应用，例如信号处理、傅里叶变换、形式化计算和图像处理。
-   数据可视化。MATLAB 拥有出色的内置绘图功能。
-   MATLAB 常在许多定量学科（如物理、工程和应用数学）的本科课程中教授。因此，它在这些领域被广泛使用。

#### 不便之处

-   所有者许可证。根据您的使用场景（学术、个人或商业），您可能需要支付昂贵的许可费用。存在免费的替代品，例如 Octave。这是您应该认真考虑的事情。
-   MATLAB 并非通用编程的明显选择。

#### 结论 - "非常适合数学密集型应用"

MATLAB 在工业和学术界的众多定量和数字领域的广泛应用，使其成为数据科学的一个严肃选项。明确的使用场景是当您的应用程序或日常角色需要高级且密集的数学功能时；事实上，MATLAB 正是为此而专门设计的。

这里的关键是理解您在通用性与专用性方面的需求，以及您偏好的开发风格是性能优先还是生产力优先。

## 第 4 章

### 如何使用 Python 分析 SEO 数据：
一份面向 Web 开发者的参考指南/速查表

主要面向编程新手的 SEO 专业人士；对于那些已有软件或 Python 使用经验，但希望在需要数据分析的项目中获取易于分析的信息的人来说，它也将非常有用。

Python 相当容易学习，我建议您从官方教程开始学习。我将专注于实际的 SEO 应用。

在用 Python 编写程序时，您可以在 Python 2 和 Python 3 之间进行选择。最好用 Python 3 编写新程序，但您的系统可能已经预装了 Python 2，尤其是在使用 Mac 的情况下。请也安装 Python 3，以便能够使用本速查表。

您可以使用以下命令检查您的 Python 版本：

```
$ python --version
```

### 使用虚拟环境

当您完成工作时，确保社区中的其他人能够重现您的结果非常重要。他们将需要能够安装与您使用的相同的第三方库，通常使用完全相同的版本。

Python 为此涉及创建虚拟环境。

如果您的系统预装了 Python 2，请使用 Anaconda 发行版下载并安装 Python 3，并在命令行中执行以下步骤。

```
$ sudo easy_install pip
$ sudo pip install virtualenv
$ mkdir seowork
$ virtualenv -p python3 SEOwork
```

如果您已经在使用 Python 3，请在命令行中执行以下替代步骤：

```
$ mkdir SEOwork
$ python3 -m venv SEOwork
```

以下步骤允许您使用任何版本的 Python 并允许您使用虚拟环境。

```
$ cd SEOwork
$ source bin/activate
(SEOwork) $ deactivate
```

当您停用环境时，您将返回到命令行，并且在此环境中安装的库将无法工作。

### 有用的数据分析库

每当我开始一个数据分析项目时，我希望至少安装以下库：

-   Matplotlib。
-   Requests-html。
-   Pandas。
-   Requests。

其中大部分都包含在 Anaconda 发行版中。让我们将它们添加到我们的虚拟环境中。

```
(SEOwork) $ pip3 install requests
(SEOwork) $ pip3 install matplotlib
(SEOwork) $ pip3 install requests-html
(SEOwork) $ pip3 install pandas
```

您可以在代码开头按如下方式导入它们：

```
import requests
from request_html import HTMLSession
import pandas as pd
```

由于您的程序需要更多的第三方库，您需要一种简单的方法来跟踪它们，并帮助其他人轻松定制您的脚本。

您可以使用以下命令导出虚拟环境中安装的所有库（及其版本号）：

```
(SEOwork) $ pip3 freeze > needs.txt
```

当您将此文件与项目一起分享时，社区中的任何其他成员都可以在他们的虚拟环境中使用这个简单的命令安装所有必要的库：

```
(Peer-SEOwork) $ pip3 install -r needs.txt
```

### 使用 Jupyter Notebooks

在分析数据时，我更喜欢使用 Jupyter Notebooks，因为它们提供了比命令行更方便的环境。您可以检查您处理的数据，并以研究的方式编写程序。

```
(SEOwork) $ pip3 install jupyter
```

然后您可以使用以下命令运行 Jupyter：

```
(SEOwork) $ jupyter notebook
```

您将获得一个 URL，可以在浏览器中打开。
或者，您可以使用 Google Colab Laboratory，它是 Google Docs 的一部分，无需配置。

### 字符串格式化

您将在程序中花费大量时间，为各种函数的输入准备行。有时您需要组合来自不同来源的数据或从一种格式转换为另一种格式。

假设您想以编程方式检索 Google Analytics 数据。您可以使用 Google Analytics Query Explorer 创建一个 API URL，并使用括号替换 API 占位符的参数值。例如：

```
api_uri = "https://www.googleapis.com/analytics/v3/data/ga?ids={gaid}&" \
"start-date={start}&end-date={end}&metrics={metrics}&" \
"dimensions={dimensions}&segment={segment}&access_token={token}&" \
"max-results={max_results}"
```

{gaid} 是一个 Google 帐户，即 "ga:12345678"

{start} - 开始日期，即 "2018-06-01"

{end} 是结束日期，即 "2019-06-30"。

{metrics} 是数字参数列表，即 "ga:users", "ga:newUsers"

{dimensions} 是分类参数列表，即 "ga:landingPagePath", "ga:date"

{segment} 是营销细分。对于 SEO，我们想要一个名为 "gaid::-5" 的有机搜索

{token} 是您从 Google Analytics Query Explorer 获得的最安全的访问令牌。它在一小时后过期，您需要再次运行请求（在身份验证期间）以获取新的令牌。

{max_results} 是要返回的最大结果数，最多 10,000 行。

您可以定义 Python 变量来存储所有这些参数。例如：

```
gaid = "ga:12345678"
start = "2018-06-01"
end = "2019-06-30"
```

这使得从多个网站或数据范围检索数据变得相当容易。

最后，您可以将参数与 API URL 组合，为调用创建一个有效的 API 请求。

```
api_uri = api_uri.format(
    gaid=gaid,
    start=start,
    end=end,
    metrics=metrics,
    dimensions=dimensions,
    segment=segment,
    token=token,
    max_results=max_results
)
```

Python 将用我们传递的变量中的相应值替换每个占位符。

### 字符串编码

编码是另一种常见的字符串操作技术。许多 API 要求字符串以特定方式格式化。
例如，如果您的参数之一是绝对 URL，则必须在将其插入 API 占位符字符串之前对其进行编码。

```
from urllib import parse
url = "https://www.searchenginejournal.com/"
parse.quote(url)
```

输出将如下所示："https%3A//www.searchenginejournal.com/"，这将安全地传递给 API 请求。
另一个例子：假设您想生成包含和号 (&) 或尖括号 (<,>) 的标题标签。必须避免它们，以避免 HTML 解析器混淆。

```
import html
title = "SEO <News & Tutorials>"
html.escape(title)
```

输出将如下所示：
'SEO &lt; News &amp; Tutorials &gt;'
同样，如果您读取的是编码后的数据，可以将其还原。

```
html.unescape(escaped_title)
```

输出将再次读取为原始内容。

### 日期格式化

时间序列数据经常被分析，日期和时间值可以有各种格式。Python 支持将日期转换为

### 发起 API 请求

既然我们已经了解了如何格式化字符串并创建正确的 API 请求，接下来让我们看看如何实际执行这些请求。

```python
r = queries.get(api_uri)
```

我们可以检查响应以确保获取到有效数据。

```python
print(r.status_code)
print(r.headers['content-type'])
```

你应该会看到 200 响应码。大多数 API 的内容类型通常是 JSON。

当你检查重定向链时，可以使用重定向历史参数查看完整链条。

```python
print(r.history)
```

要获取最终 URL，请使用：

```python
print(r.url)
```

### 数据提取

你的大部分工作是获取分析所需的数据。数据可能来自各种来源和格式。让我们看看最常见的几种。

#### 从 JSON 读取

大多数 API 会以 JSON 格式返回结果。我们需要在 Python 字典中分析这种格式的数据。你可以使用标准 JSON 库来完成。

```python
import json
json_response = '{"website_name": "Cheat sheet for web developer", "website_url": "https://www.searchenginejournal.com/"}'
parsed_response = json.loads(json_response)
```

现在你可以轻松访问任何需要的数据。例如：

```python
print(parsed_response["website_name"])
```

输出将是：

```
"Cheat sheet for web developer"
```

当你使用 query 库发起 API 调用时，不需要这样做。响应对象为此提供了便捷的属性。

```python
parsed_response = r.json()
```

#### 从 HTML 页面读取

我们 SEO 所需的大部分数据都在客户网站上。尽管 SEO 解析器不缺，但学习如何根据需求爬取数据很重要，例如按页面类型自动分组。

```python
from requests_html import HTMLSession
session = HTMLSession()
r = session.get('https://www.searchenginejournal.com/')
```

你可以使用以下方式获取所有绝对链接：

```python
print(r.html.absolute_links)
```

部分输出如下：

```
{'http://jobs.searchenginejournal.com/',
'https://www.searchenginejournal.com/what-i-learned-about-seo-this-year/281301/', ...}
```

接下来，让我们使用 XPATH 选择一些常见的 SEO 标签：

##### 页面标题（title）

```python
r.html.xpath('//title/text()')
```

输出：

```
['Softobzor - Cheat Sheet for Web Developer']
```

##### Meta Description

```python
r.html.xpath("//meta[@name='description']/@content")
```

注意我将引号样式从单引号改为双引号，否则会收到编码错误。

输出：

```
['Cheat sheet for web developer']
```

##### rel canonical

```python
r.html.xpath("//link[@rel='canonical']/@href")
```

输出：

```
['https://softobzor.com.ua/']
```

##### AMP URL

```python
r.html.xpath("//link[@rel='amphtml']/@href")
```

Softobzor 没有 AMP URL。

##### Meta Robots

```python
r.html.xpath("//meta[@name='ROBOTS']/@content")
```

输出：

```
['NOODP']
```

##### H1

```python
r.html.xpath("//h1")
```

首页没有 h1。

##### HREFLANG 属性值

```python
r.html.xpath("//link[@rel='alternate']/@hreflang")
```

Softobzor 没有 hreflang 属性。

##### Google 站点验证

```python
r.html.xpath("//meta[@name='google-site-verification']/@content")
```

输出：

Softobzor 没有验证属性，因为它是通过分析工具确认的。

##### Javascript 渲染

如果被分析的页面需要 JavaScript 渲染，你只需添加一行额外的代码来支持。

```python
from requests_html import HTMLSession
session = HTMLSession()
r = session.get('https://www.searchenginejournal.com/')
r.html.render()
```

首次运行 `render()` 会花费一些时间，因为 Chromium 将加载。Javascript 渲染比不渲染慢得多。

#### 从服务器日志读取

Google Analytics 提供了大量数据，但不记录或显示大多数搜索引擎爬虫的访问。我们可以直接从服务器日志文件获取此信息。

让我们看看如何使用 Python 中的正则表达式解析服务器日志文件。

```python
import re
log_line = '66.249.66.1 - - [06/Jan/2019:14:04:19 +0200] "GET / HTTP/1.1" 200 - "" "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"'
regex = r'([\d.]+) - - \[(.*?)\] "(.*?)" (\d+) - "(.*?)" "(.*?)"'
groups = re.match(regex, log_line).groups()
print(groups)
```

输出很好地分解了日志条目的每个元素：

```
('66.249.66.1', '06/Jan/2019:14:04:19 +0200', 'GET / HTTP/1.1', '200', '', 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)')
```

你可以在第六组中访问用户代理字符串，但 Python 中的列表从零开始，所以是第五个。

```python
print(groups[5])
```

输出：

```
'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
```

你可以在这里学习 Python 中的正则表达式。务必查看关于贪婪和非贪婪表达式的部分。我在创建组时使用非贪婪。

#### Googlebot 检查

在执行日志分析以了解搜索机器人行为时，排除任何伪造的查询很重要，因为任何人都可以通过更改用户代理字符串来冒充 Google 机器人。

Google 提供了一种简单的方法来做到这一点。让我们看看如何用 Python 自动化。

```python
import socket
bot_ip = "66.249.66.1"
host = socket.gethostbyaddr(bot_ip)
print(host[0])
```

你将得到 `crawl-66-249-66-1.googlebot.com`。

```python
ip = socket.gethostbyname(host[0])
print(ip)
```

你将得到 `'66.249.66.1'`，这表明我们有一个真实的 Googlebot IP 地址，因为它与我们从服务器日志中提取的原始 IP 地址匹配。

#### 从 URL 读取

一个经常被忽视的信息来源是网页的实际 URL。大多数网站和内容管理系统包含广泛的 URL 信息。让我们看看如何提取这些信息。

你可以使用正则表达式将 URL 分解为其组件，但使用标准 `urllib.parse` 库更简单、更可靠。

```python
from urllib.parse import urlparse
url = "https://www.searchenginejournal.com/?s=google&search-orderby=relevance&searchfilter=0&search-date-from=January+1%2C+2016&search-date-to=January+7%2C+2019"
parsed_url = urlparse(url)
print(parsed_url)
```

输出：

```
ParseResult(scheme='https', netloc='www.searchenginejournal.com', path='/', params='', query='s=google&search-orderby=relevance&searchfilter=0&search-date-from=January+1%2C+2016&search-date-to=January+7%2C+2019', fragment='')
```

例如，你可以轻松获取域名和目录路径：

```python
print(parsed_url.netloc)
print(parsed_url.path)
```

这将输出你期望的内容。

我们可以选择性地分割查询字符串以获取 URL 参数及其值。

```python
from urllib.parse import parse_qs
parsed_query = parse_qs(parsed_url.query)
print(parsed_query)
```

你将得到一个 Python 字典作为输出。

```
{'s': ['google'],
'search-date-from': ['January 1, 2016'],
'search-date-to': ['January 7, 2019'],
'search-orderby': ['relevance'],
'searchfilter': ['0']}
```

我们可以继续分析 Python 日期和时间对象中的日期字符串，这允许你执行日期操作，例如计算范围之间的天数。

分析中使用的另一个常见方法是通过 URL 将路径的一部分按 "/" 分割以获取各部分。使用 split 函数很容易做到。

```python
url = "https://softobzor.com.ua/category/laravel/"
parsed_url = urlparse(url)
parsed_url.path.split("/")
```

输出将是：

```
['', 'category', 'laravel', '']
```

当你以这种方式分离 URL 路径时，可以使用它将大量 URL 分组到其顶级目录中。

例如，如果 URL 结构允许，你可以找到电子商务网站上的所有产品和所有类别。

### 执行基本分析

你将花费大部分时间以正确的格式获取数据以进行分析。如果你知道正确的问题，部分分析相对简单。

让我们首先将 Screaming Frog 扫描加载到 pandas dataframe 中。

```python
import pandas as pd
df = pd.DataFrame(pd.read_csv('internal_all.csv', header=1, parse_dates=['Last Modified']))
print(df.dtypes)
```

输出显示了 Screaming Frog 文件中所有可用的列及其 Python 类型。使用 pandas，我们分析最后

### 顶级目录，分组

首先，我们通过分割URL路径并提取第一个目录名称，创建一个包含页面类型的新列。

```python
df['Page Type'] = df['Address'].apply(lambda x: urlparse(x).path.split("/")[1])
aggregated_df = df[['Page Type', 'Word Count']].groupby(['Page Type']).agg('sum')
print(aggregated_df)
```

创建“页面类型”列后，我们按类型和总字数对所有页面进行分组。输出的分区如下所示：

- SEO-guide 736
- SEO-internal-links-best-practices 2012
- SEO-keyword-audit 2104
- SEO-risks 2435
- SEO-tools 588
- SEO-trends 3448
- SEO-trends-2019 2676
- SEO-value 1528

### 按状态码分组

```python
status_code_df = df[['Status Code', 'Address']].groupby(['Status Code']).agg('count')
print(status_code_df)
```

200 218
301 6
302 5

### 临时重定向枚举

```python
temp_redirects_df = df[df['Status Code'] == 302]['Address']
print(temp_redirects_df)
```

50 https://www.searchenginejournal.com/wp-content ...
116 https://www.searchenginejournal.com/wp-content ...
128 https://www.searchenginejournal.com/feed
154 https://www.searchenginejournal.com/wp-content ...
206 https://www.searchenginejournal.com/wp-content ...

### 无内容页面

```python
no_content_df = df[(df['Status Code'] == 200) & (df['Word Count'] == 0)][['Address', 'Word Count']]
```

7 https://www.searchenginejournal.com/author/cor ... 0
9 https://www.searchenginejournal.com/author/vic ... 0
66 https://www.searchenginejournal.com/author/ada ... 0
70 https://www.searchenginejournal.com/author/ron ... 0

### 发布活动

让我们看看SEJ的文章在一天中的什么时间发布最多。

```python
lastmod = pd.DatetimeIndex(df['Last Modified'])
writing_activity_df = df.groupby([lastmod.hour])['Address'].count()
```

0.0 19
1.0 55
2.0 29
10.0 10
11.0 54
18.0 7
19.0 31
20.0 9
21.0 1
22.0 3

有趣的是，在正常工作时间内，变更并不多。

我们可以直接用pandas构建它。

```python
writing_activity_df.plot.bar()
```

一个显示文章发布时间的柱状图。该柱状图使用Python 3生成。

### 保存和导出结果

现在我们进入简单的部分——保存我们辛勤工作的结果。

```python
#### 保存为Excel
writer = pd.ExcelWriter('no_content.xlsx')
no_content_df.to_excel(writer, 'Results')
writer.save()

#### 保存为CSV
temp_redirects_df.to_csv('temporary_redirects.csv')
```

### 机器学习算法

scikit-learn库实现了多种机器学习算法。

scikit-learn中实现的一些机器学习算法：

实现机器学习算法的类的基本方法

所有算法都以类的形式执行，这些类至少具有以下方法：

请注意，学习算法的参数既可以在类构造函数中设置，也可以使用方法set_params(**params)设置。

基本机器学习算法的方法存在/不存在表：

### KNN - 最近邻方法

让我们从最简单的机器学习算法之一开始——k最近邻方法（kNN）。

对于一个新对象，算法在训练集中寻找k个最接近的对象，并将新对象归类到其中大多数所属的类别。

邻居数k对应于参数n_neighbors。默认n_neighbors = 5。

首先，我们将训练模型：

```python
from sklearn.neighbors import KNeighborsClassifier
knn = KNeighborsClassifier()
knn.fit(X_train, y_train)
KNeighborsClassifier(algorithm='auto', leaf_size=30, metric='minkowski',
                     metric_params=None, n_neighbors=5, p=2, weights='uniform')
```

模型训练完成后，我们可以根据新对象的输入特征预测目标属性的值。这是通过predict方法完成的。

我们关心所构建模型的质量，因此，我们将在已知输出特征值的数据上进行预测：在训练集和（更重要的是）测试集上：

```python
y_train_predict = knn.predict(X_train)
y_test_predict = knn.predict(X_test)
```

```python
err_train = np.mean(y_train != y_train_predict)
err_test = np.mean(y_test != y_test_predict)
print(err_train, err_test)
```

0.146997929607 0.169082125604

err_train和err_test是训练集和测试集上的误差。如我们所见，它们分别为14.7%和16.9%。

对我们来说，测试集上的误差更为重要，因为我们必须能够在训练期间未见过的新对象上预测出正确的（如果可能的话）值。

让我们尝试通过改变方法参数来减少测试误差。

k最近邻方法的主要参数是k。

最优参数值的搜索可以通过GridSearchCV类完成——搜索最小化交叉验证误差的最佳参数集。默认情况下，进行3折交叉验证。

例如，在值[1, 3, 5, 7, 10, 15]中找到最佳的k值：

```python
from sklearn.grid_search import GridSearchCV
n_neighbors_array = [1, 3, 5, 7, 10, 15]
knn = KNeighborsClassifier()
grid = GridSearchCV(knn, param_grid={'n_neighbors': n_neighbors_array})
grid.fit(X_train, y_train)
```

```python
best_cv_err = 1 - grid.best_score_
best_n_neighbors = grid.best_estimator_.n_neighbors
print(best_cv_err, best_n_neighbors)
```

0.207039337474 7

作为最优方法，我选择了k值等于7。交叉验证的误差为20.7%，甚至高于5个最近邻在测试集上的误差。这可能是因为在交叉验证方案中，并非所有数据都用于构建模型。

让我们检查一下对于这个参数值，训练集和测试集上的误差是多少

```python
knn = KNeighborsClassifier(n_neighbors=best_n_neighbors)
knn.fit(X_train, y_train)
```

```python
err_train = np.mean(y_train != knn.predict(X_train))
err_test = np.mean(y_test != knn.predict(X_test))
print(err_train, err_test)
```

0.151138716356 0.164251207729

正如我们所看到的，最近邻方法在这个问题上给出的结果并不十分令人满意。

### SVC - 支持向量机

我们将尝试的下一个方法——支持向量机（SVM - 支持向量机或SVC - 支持向量分类器）——立即带来了更乐观的结果。

即使使用默认参数值（特别是，核函数为径向基函数rbf），我们在训练集上也得到了更低的误差：

```python
from sklearn.svm import SVC
svc = SVC()
svc.fit(X_train, y_train)

err_train = np.mean(y_train != svc.predict(X_train))
err_test = np.mean(y_test != svc.predict(X_test))
print(err_train, err_test)
```

0.144927536232 0.130434782609

因此，测试集上的误差为13%。

通过参数选择，我们将尝试进一步降低它。

#### 径向核

首先，让我们尝试为径向核找到最佳的参数值。

```python
from sklearn.grid_search import GridSearchCV
C_array = np.logspace(-3, 3, num=7)
gamma_array = np.logspace(-5, 2, num=8)
svc = SVC(kernel='rbf')
grid = GridSearchCV(svc, param_grid={'C': C_array, 'gamma': gamma_array})
grid.fit(X_train, y_train)
print('CV error =', 1 - grid.best_score_)
print('best C =', grid.best_estimator_.C)
print('best gamma =', grid.best_estimator_.gamma)
```

CV error = 0.138716356108
best C = 1.0
best gamma = 0.01

得到的交叉验证误差为13.9%。

让我们看看对于找到的算法参数值，测试集上的误差是多少：

```python
svc = SVC(kernel='rbf', C=grid.best_estimator_.C, gamma=grid.best_estimator_.gamma)
svc.fit(X_train, y_train)

err_train = np.mean(y_train != svc.predict(X_train))
err_test = np.mean(y_test != svc.predict(X_test))
print(err_train, err_test)
```

#### 线性核

现在考虑线性核。

```python
from sklearn.grid_search import GridSearchCV
C_array = np.logspace(-3, 3, num=7)
svc = SVC(kernel='linear')
grid = GridSearchCV(svc, param_grid={'C': C_array})
grid.fit(X_train, y_train)
print 'CV error =', 1 - grid.best_score_
print 'best C =', grid.best_estimator_.C
```

CV error = 0.151138716356

best C = 0.1

交叉验证误差为15.1%。

让我们看看在找到的算法参数值下，测试样本的误差是多少：

```python
svc = SVC(kernel='linear', C=grid.best_estimator_.C)
svc.fit(X_train, y_train)

err_train = np.mean(y_train != svc.predict(X_train))
err_test = np.mean(y_test != svc.predict(X_test))
print err_train, err_test
```

0.151138716356 0.125603864734

测试样本的误差为12.6%。

#### 多项式核

我们也来试试多项式核：

```python
from sklearn.grid_search import GridSearchCV
C_array = np.logspace(-5, 2, num=8)
gamma_array = np.logspace(-5, 2, num=8)
degree_array = [2, 3, 4]
svc = SVC(kernel='poly')
grid = GridSearchCV(svc, param_grid={'C': C_array, 'gamma': gamma_array, 'degree': degree_array})
grid.fit(X_train, y_train)
print 'CV error =', 1 - grid.best_score_
print 'best C =', grid.best_estimator_.C
print 'best gamma =', grid.best_estimator_.gamma
print 'best degree =', grid.best_estimator_.degree
```

CV error = 0.138716356108
best C = 0.0001
best gamma = 10.0
best degree = 2
交叉验证误差为13.9%。

让我们看看在找到的算法参数值下，测试样本的误差是多少：

```python
svc = SVC(kernel='poly', C=grid.best_estimator_.C,
          gamma=grid.best_estimator_.gamma, degree=grid.best_estimator_.degree)
svc.fit(X_train, y_train)

err_train = np.mean(y_train != svc.predict(X_train))
err_test = np.mean(y_test != svc.predict(X_test))
print err_train, err_test
```

0.0973084886128 0.12077294686

测试样本的误差为12.1%。

### 数据分析的数学基础

我们将向你展示如何在不参加冗长昂贵课程的情况下，学习数据分析和机器学习所需的数学知识。
日常工作中遇到的数学问题数量，很大程度上取决于你作为分析师所担任的职位。继续阅读，了解为了达成目标，你需要掌握哪些概念。

### 前提条件：基本的Python技能

要完成本教程，你至少需要具备基本的Python编程技能。我们将在应用和实践层面学习数学。

### 数据分析所需的数学知识

首先，每个数据分析师都需要了解统计学。为此，我们有一份单独的指南《数据分析统计学》。
那么还需要学什么呢？这里有一些细微差别：这完全取决于你所处理的任务的多样性。
在实践中，尤其是在初始阶段，你最常使用的是现成的解决方案。对于数据分析，许多编程语言都编写了许多库（包）。
然而，在面试中，你可能会被测试线性代数和多维分析的基础知识。这是因为，在某些时候，你的团队可能需要为技术栈调整解决方案或扩展其功能。为此，你需要理解机器学习算法的工作原理。

### 开发任务

有些任务需要更广泛的知识。例如，如果你需要将纸上的数学想法转化为可运行的代码。或者如果你面临非同寻常的任务。
换句话说，你将从头开始开发算法。在这种情况下，线性代数和多元分析的知识是必须的。

### 学习数据分析数学的正确方法

我们将通过在实际算法中应用来学习线性代数问题。
你需要熟悉或复习基础理论。不必阅读整本教科书，专注于关键概念。
以下是学习分析和机器学习所需数学的3个步骤：

- 数据分析的线性代数：矩阵和特征向量
- 数学分析：导数和梯度
- 梯度下降：从头构建一个简单的神经网络

### 步骤1：数据分析的线性代数

许多机器学习概念都与线性代数相关。例如，对于主成分分析，你需要知道特征向量；对于回归分析，则需要矩阵乘法。
此外，机器学习经常处理高维数据（具有各种变量的数据）。这类数据最适合用矩阵表示。
以下是我们找到的一些学习数据分析线性代数的最佳免费资源：
1. 可汗学院提供简短实用的线性代数课程。涵盖了最重要的主题。
2. 麻省理工学院开放课程提供线性代数课程。包含所有视频讲座和教学材料。
3. 机器学习线性代数复习（视频系列）- 这些是总结机器学习课程线性代数概念的补充视频。整个6部分系列可以在不到1小时内看完。如果你只需要复习线性代数知识，推荐观看。
4. 矩阵手册（PDF）- 一本优秀的矩阵代数参考资源。

### 步骤2：数学分析

数学分析是许多机器学习算法的基础。导数和梯度是优化问题所需要的。
例如，最常见的优化方法之一就是梯度下降。
以下是我们找到的一些学习数学分析的最佳免费资源：
1. 可汗学院有一门关于数据分析的简短实用课程。足以让你熟悉基本概念。
2. 麻省理工学院开放课程提供数学分析课程。包含所有视频讲座和教学材料。
3. 多变量微积分复习（视频）- 这是一门以解决实际问题为形式的简短数学分析课程。如果你之前学过这门课，只是想复习知识，推荐观看。

### 步骤3：从头构建一个简单的神经网络

这是整个指南中最有趣的部分。
学习分析和机器学习数学的正确方法之一，就是从头构建一个简单的神经网络。
你将使用线性代数来表示网络，使用数学分析来优化它。你将从头创建一个梯度下降算法。

不要担心神经网络的细节。如果你只是按照说明编写代码，那就很好。我们将在另一份指南中更深入地探讨机器学习。而这里我们更侧重于数学实践。

按照分步说明操作并学习理论。最终，你将拥有一个可以添加到简历中的很棒的项目。

以下是一些优秀的实践指南：

- Python中的神经网络 - 这是一个很棒的教程，你可以从头到尾构建一个简单的神经网络。其中包含有用的插图，并学习梯度下降是如何拟合的。
- 识别手写数字的神经网络 - 推荐此资源！这是一本免费的在线书籍，向你介绍神经网络的使用。阅读后，你将在直观层面理解算法的工作原理，这是本列表中最详细的教科书。
- 从头实现神经网络 - 一个更简短的教程，也将帮助你逐步学习神经网络。

总结：数据分析师是一个独特且非常有趣的专业。在你的工作中，你经常会遇到需要成功解决的问题，这些问题一方面需要你研究理论，另一方面需要你开始实践使用各种方法和模型。

数据科学社区由于来自完全不同领域的人的加入而不断壮大。他们因对解决复杂和非标准问题的兴趣而团结在一起。我们公司也为社区的发展做出贡献，我们发布文章，以及在我们的群组中发布职位空缺和活动信息。对我们来说，最重要的是学习和学习新事物的意愿。

## 第五章

### 为何选择 Python？

开发者在使用 Python 编程语言（特别是用 C 编写的 Python 参考实现 CPython）进行并发处理时，面临的困难之一是 GIL。GIL 机制是一种死锁机制，用于保护对 Python 对象的访问，防止多个线程同时执行 Python 字节码。这种锁定主要是因为 CPython 的内存管理不是线程安全的。CPython 使用引用计数来实现其内存管理。这导致多个线程可以同时访问和执行 Python 代码；这种情况是不可取的，它可能导致数据处理错误，我们说这种内存管理方式并非面向多线程管理。为了解决这个问题，就有了 GIL，顾名思义，它是一种特定的锁，只允许一个线程访问代码和 Python 对象。然而，这也意味着，为了在 CPython 中实现多线程程序，开发者必须了解 GIL 并设法绕过它。正是由于这个原因，许多人在 Python 中实现并发系统时遇到了问题。

那么，我们为什么还要使用 Python 进行并发处理呢？尽管 GIL 在某些情况下不允许 CPython 多线程程序获得多处理器系统的所有优势，但大多数阻塞或长时间运行的操作，例如输入/输出、图像处理以及在 NumPy 中进行数值计算，都发生在 GIL 之外。因此，GIL 本身只对那些在 GIL 内部花费大量时间的多线程程序成为潜在的瓶颈。正如你将在后续章节中看到的，多线程只是并发编程的一种形式，虽然 GIL 确实对 CPython 多线程程序施加了某些限制，使得超过一个线程无法同时访问共享资源，但其他形式的并行编程没有这个问题。例如，许多进程之间不共享任何公共资源的应用程序，如输入/输出、图像处理或 NumPy 数值计算，可以在 GIL 下无缝运行。我们将在第 15 章“全局解释器锁”中更详细地讨论 GIL 本身及其在 Python 生态系统中的地位。

此外，Python 在编程社区中日益普及。得益于其用户友好的语法和普遍的可读性，越来越多的人认为在开发中使用 Python 相对容易，无论是学习新编程语言的初学者、寻求可用现代 Python 功能的中等水平用户，还是使用 Python 解决复杂问题的资深程序员。据估计，Python 代码的开发速度可以比 C/C++ 编码快 10 倍。

大量开发者使用 Python 是一个强大且仍在增长的社区带来的结果。每天都有新的 Python 库和包被开发和发布，以支持各种任务和技术。目前，Python 支持极其广泛的编程领域——即软件开发、图形用户界面工作站、视频游戏设计、Web 和互联网开发，以及科学和数值计算。近年来，Python 也发展成为数据科学、大数据和机器学习领域的顶级工具之一，与该领域的长期参与者 R 竞争。

Python 中可用的大量开发工具促使越来越多的开发者开始使用 Python 编程，这使得 Python 更加流行和易于使用；我称之为 Python 的恶性循环。DataCamp 的研究主管 David Robinson 写了一篇关于 Python 惊人增长的博客文章，并称其为最受欢迎的编程语言。

然而，Python 很慢，至少比其他流行的编程语言慢。这是因为 Python 是一种动态类型语言，其解释执行方式使得值不是存储在紧凑的缓冲区中，而是存储在分散的对象中。这是 Python 可读性和易用性的直接结果。幸运的是，有各种方法可以让你的 Python 程序运行得更快，其中并发是最困难的方法之一；而这正是我们将在本书中要掌握的内容。

### 自定义你的 Python 环境

在继续之前，让我们先了解一些关于如何配置本书中将使用的必要工具的说明。具体来说，我们将讨论为你的系统获取 Python 发行版和合适开发环境的过程，以及如何下载本书所有章节示例中使用的代码。

### 通用安装

让我们看看为你的系统获取特定 Python 发行版和相应开发环境的实际过程：

所有开发者都可以从 https://www.python.org/downloads/ 获取他们自己的 Python 发行版。

尽管 Python 2 和 Python 3 两个版本都得到支持和维护，但在本书中，我们将使用 Python 3。

对于本书，一个灵活的选择是 IDE（集成开发环境）。虽然从技术上讲，可以使用像 Notepad 或 TextEdit 这样的最小文本编辑器来开发 Python 应用程序，但通常使用专门为 Python 开发的 IDE 来读写代码要容易得多。它们包括：IDLE、PyCharm、Sublime Text 和 Atom。

### 示例代码下载

要获取本书中使用的代码，你可以从 GitHub 下载包含本书所有示例和项目代码的仓库：

首先，访问 https://github.com/PacktPublishing/Mastering-Concurrency-in-Python。

要上传相应的仓库，只需点击窗口右上角的“Clone or download”按钮。选择“Download ZIP”将必要的压缩仓库下载到你的计算机：

点击“Download ZIP”下载必要的仓库

解压下载的文件以创建我们正在寻找的文件夹。该文件夹的名称应为 Mastering-Concurrency-in-Python。

在生成的文件夹内，将包含名为 ChapterXX 的单独文件夹，表示该文件夹中包含相应章节的代码。

### 总结

现在你已经了解了并发和并行编程概念的基础知识。所有这些都与命令和指令的设计和结构化编程有关，以便程序的不同部分可以以某种有效的方式执行，同时共享相同的资源。由于当一些命令和指令同时执行时，时间得以节省，与传统的顺序编程相比，并行编程显著提高了程序的执行时间。

然而，在设计并行程序时，应考虑各种因素。虽然有些特殊任务可以轻松地划分为可以并行执行的独立部分（令人惊叹的并行任务），但其他任务则需要现有程序命令之间的不同类型协调，以便正确有效地应用此类共享资源。还有一些任务本质上具有顺序处理特性，无法应用并发处理和并行性来获得程序加速。你应该意识到这些任务之间的根本区别，以便仔细设计你的并发程序。

最近，发生了一种范式转变，促进了在现有编程宇宙的大多数方面实现并发处理。现在，并发处理无处不在：桌面和移动应用程序、视频游戏、Web 和互联网开发、人工智能等等。并发处理仍在增长，并预计未来将继续增长。因此，对于任何经验丰富的程序员来说，理解并发处理及相关概念，以及知道如何将这些概念集成到他们的应用程序中，都是极其重要的。

另一方面，Python 是最流行（即使不是最流行）的编程语言之一。它在大多数编程子领域都提供了选项。将并发处理与 Python 结合起来，是编程中学习和掌握的最重要主题之一。

## 第六章

### Python中的线程操作

在《联合与并行编程高级导论》中，你已经看到了线程在联合处理和并行编程中的应用示例。在本章中，你将了解到线程的实际形式化定义，以及Python的`threading`模块。我们将探讨在Python程序中操作线程的多种方式，包括创建新线程、同步线程、使用带优先级的多线程队列等操作，并辅以具体示例。我们还将讨论线程同步时阻塞的基本概念，并实现某种带阻塞的多线程应用，以更好地理解线程同步的优势。

#### 低级概念

在计算机科学领域，执行流是调度程序（通常是操作系统的一部分）能够处理和管理的最小编程命令（代码）单元。根据具体操作系统的不同，线程和进程（我们将在下一章讨论）的实现方式各异，但线程通常是任何进程中的一个组件。

#### 线程与进程的映射

在同一进程内，可以实现多个线程，它们很可能协同运行并访问/共享相同的资源。同一进程中的线程共享所有后续指令（其代码）和上下文（在任何给定时刻其变量所引用的值）。

这两个概念的主要区别在于，线程通常是任何进程的一个组件。因此，一个进程可以包含多个可以同时执行的线程。线程通常也允许共享资源，如内存和数据，而进程则很少这样做。简而言之，线程是某种独立的计算组件，类似于进程，然而，特定进程内的线程可以共享地址空间，从而共享该进程本身的数据：

![](img/259313e400cfcc7373b6472d87d88117_73_0.png)

在同一处理器上运行两个线程的进程

首次提及在OS/360多道程序设计中使用线程处理可变数量的任务，该系统是IBM于1967年开发后停产的批处理系统。当时，开发者将线程称为任务，而“线程”一词后来才流行起来，归功于Victor A. Vysotsky，他是一位数学家和计算领域的研究科学家，也是剑桥数字研究实验室的创始主任。

### 多线程

在计算机科学中，单线程类似于传统的顺序处理，在特定时间点执行某个单独的命令。多线程则实现在某个独立进程中存在并同时执行多个线程。通过允许多个线程访问和共享资源/上下文并独立执行，这种技术可以帮助应用程序加速其独立任务。

多线程最初可以通过两种方式实现。在单处理器系统中，多线程通常通过时间分片实现，这种技术允许现有的CPU在不同线程中运行的不同软件之间切换。在时间分片时，CPU本身切换执行的速度如此之快、频率如此之高，以至于用户通常认为他们的软件在并行运行（例如，当您在单处理器计算机上同时打开两个不同的程序时）：

![](img/259313e400cfcc7373b6472d87d88117_74_0.png)

时间分片的示例，称为轮转调度

与单处理器系统相比，具有多个处理器或核心的系统可以轻松实现多线程，甚至可以在单独的处理器或核心中同时执行每个线程。此外，时间分片也是一个选项，因为具有多个处理器和多个核心的系统可以只有一个处理器/单核在任务之间切换——尽管这通常不是最实用的技术。

多线程应用程序相比传统串行应用程序具有多项优势，其中一些包括：

- 更快的执行时间：多线程协作的主要优势之一是实现的加速。同一程序中的独立线程可以在彼此足够独立时协同或并行执行。
- 响应速度：单线程程序一次只能处理一个输入；因此，如果其主线程在某个执行时间较长的任务中被阻塞（例如，需要密集计算和处理的某些输入部分），整个程序将无法继续处理其他输入，因此会显得冻结。通过使用单独的线程执行计算，同时保持可执行状态以接收另一个用户输入，多线程程序可以提供更好的响应能力。
- 资源消耗效率：如前所述，同一进程中的多个线程可以共享相同的资源并访问它们。因此，多线程程序可以使用比单线程或多进程程序少得多的资源来服务和处理多个客户端的数据请求以进行联合处理。这也导致线程之间更快的交互。

与此同时，多线程程序也有其缺点，即：

- 崩溃：即使一个进程可以包含多个线程，同一线程中的单个无效操作也可能对该进程中所有其他线程的处理产生不利影响，并可能导致整个程序崩溃。
- 同步：即使共享相同资源可能比常规顺序编程或多进程程序具有某种优势，但这种资源共享也需要仔细考虑细节，以确保联合数据被正确计算和处理。由粗心协调线程引起的直观上模糊的问题包括死锁、冻结和竞争状态，这些都将在后续章节中讨论。

### 一些Python示例

为了演示在同一进程中启动多个线程的概念，让我们看一些快速的Python示例。让我们查看下面的文件Chapter03/my_thread.py：

```python
# Chapter03/my_thread.py
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        threading.Thread.__init__(self)
        self.name = name
        self.delay = delay

    def run(self):
        print('Starting thread %s.' % self.name)
        thread_count_down(self.name, self.delay)
        print('Finished thread %s.' % self.name)

def thread_count_down(name, delay):
    counter = 5

    while counter:
        time.sleep(delay)
        print('Thread %s counting down: %i...' % (name, counter))
        counter -= 1
```

在这个文件中，我们使用Python的相应模块`threading`作为我们类`MyThread`的必要基础。这个类的实例对象具有`name`和`delay`参数。现有的`run()`函数在新线程初始化并启动时被调用，打印开始消息，并依次调用相应的函数`thread_count_down()`。该函数从5倒数到0，并在迭代之间休眠几秒钟，由定义的`delay`参数决定。

这个示例的重点是通过同时启动多个我们类`MyThread`的对象来展示联合处理的现有性质。我们知道，一旦每个线程启动，基于时间的倒计时也开始。在传统的顺序程序中，单独的倒计时将按顺序单独执行（即，新的倒计时不会在当前倒计时完成之前开始）。你会发现，所有单独线程的单独倒计时都是一起执行的。

让我们查看以下文件Chapter03/example1.py：

```python
# Chapter03/example1.py

from my_thread import MyThread

thread1 = MyThread('A', 0.5)
thread2 = MyThread('B', 0.5)

thread1.start()
thread2.start()

thread1.join()
thread2.join()
```

print('Finished.')

在此，我们执行了初始化并同时启动了两个线程，每个线程都以秒数作为参数。使用你的 Python 解释器运行此脚本。你应该会得到以下输出：

```
> python example1.py
Starting thread A.
Starting thread B.
Thread A counting down: 5...
Thread B counting down: 5...
Thread B counting down: 4...
Thread A counting down: 4...
Thread B counting down: 3...
Thread A counting down: 3...
Thread B counting down: 2...
Thread A counting down: 2...
Thread B counting down: 1...
Thread A counting down: 1...
Finished thread B.
Finished thread A.
Finished.
```

正如预期的那样，我们得到的结论告诉我们，两个现有流程的倒计时是同时执行的；我们的程序并非先完成第一个倒计时流程，然后再启动第二个可用的倒计时流程，而是几乎同时执行了这两个倒计时。在不引入任何开销和各种声明的情况下，这种组织线程的技术几乎可以使我们之前程序的运行速度提升一倍。

在我们之前的结论中，还有一点需要考虑。在数字 5 的第一次倒计时之后，我们可以注意到线程 B 实际上在执行中超过了线程 A，尽管我们知道线程 A 是在启动线程 B 之前初始化和启动的。这种变化实际上使得线程 B 比线程 A 更早完成。这种现象是与多线程协作的直接结果；由于这两个线程几乎是同时初始化和启动的，因此一个线程在执行中领先于另一个线程的可能性很高。

如果你多次运行此脚本，很可能会在倒计时的执行顺序和完成情况上得到不同的输出。以下是我反复运行此脚本时得到的两个输出片段。第一个结论显示了执行和完成顺序的某种一致性和不变性，其中这两个倒计时是齐头并进执行的。第二个结论显示了一个变体，其中线程 A 的执行速度略快于线程 B；甚至在线程 B 倒数到数字 1 之前就结束了。这个输出选项将进一步说明我们的线程被 Python 以相同方式感知和执行的事实。

## 以下代码展示了我们程序的一种可能输出：

```
> python example1.py
Starting thread A.
Starting thread B.
Thread A counting down: 5...
Thread B counting down: 5...
Thread A counting down: 4...
Thread B counting down: 4...
Thread A counting down: 3...
Thread B counting down: 3...
Thread A counting down: 2...
Thread B counting down: 2...
Thread A counting down: 1...
Thread B counting down: 1...
Finished thread A.
Finished thread B.
Finished.
```

## 以下是另一种可能的结论：

```
> python example1.py
Starting thread A.
Starting thread B.
Thread A counting down: 5...
Thread B counting down: 5...
Thread A counting down: 4...
Thread B counting down: 4...
Thread A counting down: 3...
Thread B counting down: 3...
Thread A counting down: 2...
Thread B counting down: 2...
Thread A counting down: 1...
Finished thread A.
Thread B counting down: 1...
Finished thread B.
Finished.
```

### 可用线程模块概述

在 Python 中实现多线程程序时，有多种选择。在 Python 中处理线程的最常见方法之一是使用 `threading` 模块。在我们深入探讨现有的应用模型及其语法之前，让我们先检查一下模型本身 `thread`，它最初是 Python 中最基本的基于线程的开发模块。

### Python 2 中的 Thread 模块

在 `threading` 模块流行之前，主要的基于线程的开发模块是 `thread`。如果你使用的是较旧版本的 Python 2，你可以直接使用此模块。然而，根据该模块的文档页面，该模块实际上在 Python 3 中被重命名为 `_thread`。

对于那些使用过 `thread` 模块构建多线程应用程序并考虑将其代码从 Python 2 移植到 Python 3 的读者来说，`2to3` 工具可能是一种解决方案。`2to3` 工具处理不同版本 Python 之间发现的大多数不兼容性，同时解析生成的源代码并遍历此源树以将 Python 2.x 代码转换为 Python 3.x 代码。实现转换的另一个技巧是将你的导入代码从 `import thread` 更改为 `import _thread as thread`。

`thread` 模块的主要特性是其速度以及创建新线程来执行函数的方法的充分性：相应的函数 `thread.start_new_thread()`。此外，还提供了简单的锁定对象用于同步目的（例如，互斥锁 - mutexes 和信号量 - semaphores）。

### Python 3 的 threading 模块

Python 开发者认为旧的 `thread` 模块早已失去其相关性，主要是因为其功能相当底层且使用受限。另一方面，`threading` 模块构建在现有的 `thread` 模块之上，通过强大的顶层 API 提供了更简单的线程处理方式。Python 用户实际上认可在他们的程序中使用这个新的 `threading` 模块而不是 `thread` 模块。

此外，`thread` 模块本身将每个线程视为一个函数；当调用 `thread.start_new_thread()` 时，它实际上获取某种独立的函数作为其主要参数来生成一个新线程。然而，新的 `threading` 模块旨在为那些来自面向对象软件范式的人提供用户友好的接口，将每个创建的流视为一个对象。

除了 `thread` 模块提供的所有处理流的功能外，新的 `threading` 模块还支持许多额外的方法，例如：

- `Threading.ActiveCount()`：此函数返回当前程序中活动流对象的总数。
- `Threading.CurrentThread()`：此函数返回当前由调用方控制的流中的流对象总数。
- `Threading.Enumerate()`：此函数返回给定程序中所有当前活动流对象的列表。

遵循面向对象软件开发的范式，新的 `threading` 模块还提供了一个特定的 `Thread` 类，该类支持线程的必要面向对象实现。此类支持以下方法：

- `Run()`：当新线程被初始化和启动时执行此方法。
- `Start()`：此方法通过调用相应的方法 `Run()` 来启动初始化的线程调用者。
- `Join()`：此方法等待相应的调用线程对象完成，然后再继续程序的其余部分。
- `IsAlive()`：此方法返回一个布尔值，指示调用线程对象当前是否正在执行。
- `GetName()`：此方法返回流调用者的实际名称。
- `SetName()`：此方法将此调用者的相应名称设置为线程。

### 在 Python 中创建新线程

在本节中，我们提供了一些关于新 `threading` 模块及其与现有旧 `thread` 模块区别的概述，我们将研究一些使用这些工具在 Python 中创建新线程的示例。如前所述，新的 `threading` 模块可能是 Python 中处理线程的最常见方式。特殊情况需要使用旧的 `thread` 模块，可能还有其他工具，我们能够识别这种情况很重要。

### 使用 thread 启动线程

在 `thread` 模块中，新线程是通过联合创建来执行函数的。正如我们已经提到的，实现这一点的主要方法是使用函数 `thread.start_new_thread()`：

```
Thread.start_new_thread(function, args[, kwargs])
```

当调用此函数时，会生成一个新线程来执行在传递参数中定义的函数，当此函数完成执行时，会返回创建线程的标识符值。参数 `function` 的值是要执行的函数的名称，参数列表 `args`（必须是列表或元组）包含必须传递给此定义函数的那些参数。另一方面，可选参数 `kwargs` 包含一个带有关键字的额外参数的单独字典。之后，从生成的函数 `thread.start_new_thread()` 返回，此线程也将静默结束。

让我们来看一些在Python程序中使用模块线程的示例。如果你已经从我们的GitHub网站下载了本书所需的代码，请继续导航到文件夹Chapter03中的Chapter03/example2.py。在这个示例中，我们将查看一个函数is_prime()，这个函数我们在前面的章节中已经使用过：

```python
# Chapter03/example2.py
from math import sqrt

def is_prime(x):
    if x < 2:
        print('%i is not a prime number.' % x)
    elif x == 2:
        print('%i is a prime number.' % x)
    elif x % 2 == 0:
        print('%i is not a prime number.' % x)
    else:
        limit = int(sqrt(x)) + 1
        for i in range(3, limit, 2):
            if x % i == 0:
                print('%i is not a prime number.' % x)
                return
        print('%i is a prime number.' % x)
```

你可能注意到，这个函数is_prime(x)的计算结果返回方式完全不同；它没有返回true或false来指示参数是否为质数，而是直接打印结果。正如我们之前所说，我们的函数thread.start_new_thread()通过生成一个新线程来执行参数接收的函数，但实际上它返回的是接收到的线程标识符的值。通过打印函数is_prime()的结果，我们绕过了在模块线程中获取该函数结果的任务。

在我们程序的最基本部分，我们根据一些潜在的质数候选列表组织一个循环，并将为每个数字调用我们的函数thread.start_new_thread()来执行计算函数is_prime()，如下所示：

```python
# Chapter03/example2.py
import _thread as thread

my_input = [2, 193, 323, 1327, 433785907]

for x in my_input:
    thread.start_new_thread(is_prime, (x, ))
```

你可以注意到，在文件Chapter03/example2.py的末尾有一行代码用于接收客户端输入：

```python
a = input('Type something to quit: \n')
```

现在让我们注释掉这最后一行。然后，当我们执行整个Python程序时，会发现程序在没有打印任何结果的情况下就结束了；换句话说，程序在它的线程完成执行之前就结束了。这是因为当从函数thread.start_new_thread()生成一个新线程来处理输入列表中的一个数字时，程序本身会继续循环处理所有后续数字，而这些新创建的线程则在后台执行。

因此，当我们的Python解释器到达程序末尾时，如果没有线程完成执行（在我们的例子中，就是所有线程），这样的线程将被忽略并终止，不会打印任何输出。然而，有时会输出"2 is a prime number"，这是在程序完成之前打印的结果，因为处理数字2的线程有能力在程序结束前完成。

代码的最后一行是针对模块线程的另一个变通方法，这次是为了解决上述问题。这行代码会阻止我们的程序退出，直到用户输入任何按键以完成所有正在运行的线程（即完成输入列表中所有数字的处理）。取消最后一行的注释并执行此文件，你将得到如下输出：

```
> python example2.py
Type something to quit:
2 is a prime number.
193 is a prime number.
1327 is a prime number.
323 is not a prime number.
433785907 is a prime number.
```

正如你所注意到的，对应于程序最后一行代码的"Type something to quit"行是在我们从函数is_prime()获得输出之前输出的；这与该行在大多数情况下是在所有其他线程完成执行之前执行的事实一致。我特别指出"在大多数情况下"，因为当处理第一个输入（数字2）的线程在Python解释器到达最后一行之前完成执行时，我们的输出有时可能看起来像这样：

```
> python example2.py
2 is a prime number.
Type something to quit:
193 is a prime number.
323 is not a prime number.
1327 is a prime number.
433785907 is a prime number.
```

### 使用threading启动线程

现在你知道如何使用模块thread启动某个线程，也了解了它的局限性以及在底层使用线程的情况，此外在使用它时还需要考虑一个直观的变通方法。在本节中，我们将研究更推荐的模块threading及其相对于thread在Python中实现多线程程序的优势。

为了使用新模块threading创建和定制某个新线程，需要遵循某些步骤，如下所示：

- 在你的程序中，定义一个通用类threading.Thread的子类
- 在生成的子类内部，重写默认方法__init__(self [,args])以向该类添加必要的单独参数
- 在同一个子类内部，重写默认方法run(self [,args])以个性化此类线程在初始化和启动某个新线程时的现有行为

事实上，你已经在本章的第一个示例中看到了某个例子。回想一下，以下是我们必须使用的，用于个性化子类threading.Thread以执行五步倒计时，并在每个步骤之间有特定个人延迟：

```python
# Chapter03/my_thread.py
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        threading.Thread.__init__(self)
        self.name = name
        self.delay = delay

    def run(self):
        print('Starting thread %s.' % self.name)
        thread_count_down(self.name, self.delay)
        print('Finished thread %s.' % self.name)

def thread_count_down(name, delay):
    counter = 5
    while counter:
        time.sleep(delay)
        print('Thread %s counting down: %i...' % (name, counter))
        counter -= 1
```

在我们的下一个示例中，我们将考虑识别给定数字是否为质数的任务。这次我们通过新模块threading实现某种多线程Python程序。转到文件夹Chapter03中的文件example3.py。让我们首先关注我们的子类MyThread：

```python
# Chapter03/example3.py
import threading

class MyThread(threading.Thread):
    def __init__(self, x):
        threading.Thread.__init__(self)
        self.x = x

    def run(self):
        print('Starting processing %i...' % self.x)
        is_prime(self.x)
```

我们类MyThread的每个实例都有一个名为x的参数，该参数定义了要检查的候选数字。正如你所看到的，当这个类的某个实例被初始化和启动（或者更确切地说，在函数run(self)中），我们的函数is_prime()（与我们在前面示例中使用的检查数字是否为质数的函数相同）将使用指定的参数x执行，并且在此之前，在我们的函数run()中也会打印一条消息以指示此过程的开始。

在我们的主程序中，我们仍然有相同的输入列表来检查是否为质数。我们打算遍历此列表中的所有数字，生成并启动一个新的MyThread类实例，并将此MyThread实例添加到一个单独的列表中。这样的已创建线程列表是必要的，因为之后我们将必须对所有这些线程调用join()方法，该方法将证明所有这些线程已成功完成其执行：

```python
my_input = [2, 193, 323, 1327, 433785907]

threads = []

for x in my_input:
    temp_thread = MyThread(x)
    temp_thread.start()
    threads.append(temp_thread)

for thread in threads:
    thread.join()

print('Finished.')
```

请注意，与我们使用旧模块thread的情况不同，这次我们不需要发明某种变通方法来确保所有线程成功完成其执行。同样，这是通过新模块threading提供的指定join()方法完成的。这只是使用新模块threading更强大的顶层API相对于使用传统模块thread的众多优势之一。

### 线程同步

正如你在我们之前的示例中所看到的，新模块threading在功能和顶层API调用方面比其前身传统模块thread具有许多优势。尽管有些人建议经验丰富的Python开发人员了解如何使用这两个模块实现多线程应用程序，但你很可能会使用模块threading来处理Python线程。我们将研究在同步线程时使用模块threading。

#### 线程同步的概念

在我们跳到一些实际的Python示例之前，让我们探讨一下计算机科学中同步的概念。正如你在前面章节中所看到的，有时不希望程序的所有部分并行执行。事实上，在大多数现代联合程序中，即使在某个联合部分内，也需要不同线程/进程之间的某种形式的协调。

线程/进程同步是计算机科学中的一个特定概念，它定义了各种机制，以保证在任何时刻不会有多于一个线程同时已执行的线程/进程可以处理并执行代码的特定部分；这部分代码被称为临界区。

在特定程序中，当一个线程访问/执行给定程序的相应临界区时，所有其他线程必须等待，直到该线程完成执行。线程同步的最典型目标是避免在组织多个线程访问其共享资源时可能出现的数据不一致；一次只允许一个线程执行程序的这个临界区，以确保在多线程应用程序中不会发生数据冲突。{ 注：译者注：在我们翻译的《Python 3 异步机器人餐厅》一节中，给出了一个说明此类冲突的例子。}

### threading.Lock 类

使用线程同步最常见的方法之一是实现某种锁定机制。在我们的 `threading` 模块中，`threading.Lock` 类提供了一种创建锁和使用锁的直观方法的示例。其主要用途包括以下方法：

- `threading.Lock()`：此方法初始化并返回一个锁对象。
- `acquire(blocking)`：调用此方法时，所有可用的线程将同步启动（即，在某个时间点只能有一个线程执行此临界区）：
  - 可选参数 `blocking` 允许我们确定给定的当前线程是否应该等待获取给定的锁。
  - 当 `blocking = 0` 时，此当前线程不等待此锁，如果该线程无法获取此锁则简单返回 0，否则返回 1。
  - 当 `blocking = 1` 时，此当前线程执行阻塞并等待，直到此锁被释放，然后获取它。
- `release()`：调用此方法时，其阻塞被释放。

### 一些 Python 示例

让我们看一个具体的例子。在这个例子中，我们将查看我们的文件 `Chapter03/example4.py`。我们将回到本章开头已经研究过的从五倒数到一的例子；趁此机会回顾一下问题陈述。在这个例子中，我们将调整我们的 `MyThread` 类如下：

```python
# Chapter03/example4.py

import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        threading.Thread.__init__(self)
        self.name = name
        self.delay = delay

    def run(self):
        print('Starting thread %s.' % self.name)
        thread_lock.acquire()
        thread_count_down(self.name, self.delay)
        thread_lock.release()
        print('Finished thread %s.' % self.name)

def thread_count_down(name, delay):
    counter = 5
    while counter:
        time.sleep(delay)
        print('Thread %s counting down: %i...' % (name, counter))
        counter -= 1
```

与本章第一个例子相比，`MyThread` 类在其 `run()` 函数内部应用了某种对象锁（其变量名为 `thread_lock`）。具体来说，此锁对象在调用 `thread_count_down()` 函数之前立即获取（即，当倒计时开始时），并且在完成后立即释放此锁定对象。理论上，这个规范将允许我们改变我们在第一个例子中看到的缺陷行为；我们的程序现在将分别执行可用的流，而不是同时进行可用的倒计时，并且每个后续的倒计时将在前一个之后进行。

最后，我们初始化变量 `thread_lock`，并运行两个独立的 `MyThread` 类实例：

```python
thread_lock = threading.Lock()

thread1 = MyThread('A', 0.5)
thread2 = MyThread('B', 0.5)

thread1.start()
thread2.start()

thread1.join()
thread2.join()

print('Finished.')
```

输出将如下所示：

```
> python example4.py
Starting thread A.
Starting thread B.
Thread A counting down: 5...
Thread A counting down: 4...
Thread A counting down: 3...
Thread A counting down: 2...
Thread A counting down: 1...
Finished thread A.
Thread B counting down: 5...
Thread B counting down: 4...
Thread B counting down: 3...
Thread B counting down: 2...
Thread B counting down: 1...
Finished thread B.
Finished.
```

### 优先级多线程队列

在非并行和联合编程中广泛使用的一个信息学概念是使用队列。队列是一种抽象数据结构，它是一个遵循特定既定顺序的各种元素的集合；这些元素可能是某些程序中的其他对象。

### 现实世界与可编程队列的关系

队列是一个直观的概念，可以很容易地与日常实践联系起来，例如，当你在机场排队站在柜台前时。在真实的人群链中，你会观察到以下情况：

- 人们通常从这个链的一侧进入，从另一侧离开。
- 如果 A 人在 B 人之前进入这个链，那么 A 人也会在 B 人之前离开这个链（除非 B 人有更高的优先级）。
- 当所有人都登上飞机后，这个队列中就不会剩下任何人。换句话说，这个链将是空的。

在计算机科学中，队列的工作方式大致相同：

- 元素可以添加到某个队列的末尾；这个任务被称为入队（enqueue）。
- 元素也可以从这样一个队列的开头删除；这个任务被称为从队列中取出（dequeue）。
- 在 FIFO 队列（先进先出，First In First Out）中，首先添加的元素也将首先被删除（位置和名称，FIFO）。这与计算机科学中另一种称为栈的常见数据结构相反，在栈中，最近添加的项目首先被删除。这也被称为 LIFO（后进先出，Last In, First Out，后进先出）。
- 如果队列中的所有元素都已被删除，这样的队列将是空的，并且无法从这样的队列中删除更多元素。类似地，如果给定队列在可容纳的元素数量方面达到其最大容量，则无法向此队列添加任何元素：

![](img/259313e400cfcc7373b6472d87d88117_96_0.png)

### queue 模块

Python 的 `queue` 模块提供了这种队列数据结构的一些简单实现。来自现有类 `queue.Queue` 的每个队列可以包含一定数量的元素，并且可以具有以下方法作为其顶级 API：

- `get()`：此方法通过调用队列对象并从该对象队列中移除它来返回下一个元素。
- `put()`：此方法将新项目添加到给定的调用对象队列中。
- `qsize()`：此方法返回给定调用对象队列中当前元素的总数（即其大小）。
- `empty()`：此方法返回一个布尔值，指示调用对象队列是否为空。
- `full()`：此方法返回一个布尔值，指示调用对象队列是否已满。

### 并行编程中的队列

所讨论的队列概念在联合编程的子领域中更为常见，特别是当我们需要在程序中实现固定数量的线程与可变数量的共享资源进行交互时。

在我们之前的例子中，我们研究了将某个特定任务分配给某个新线程的目的。这意味着需要处理的任务总数将由我们的程序应该生成的线程总数决定（例如，在其文件 `Chapter03/example3.py` 中，我们有五个数字作为输入，因此我们创建了五个线程——每个线程从输入中获取一个数字并进行处理。）

有时，拥有与要处理的任务一样多的线程是不明智的。假设你有大量的进程需要处理，那么生成相同数量的线程并让每个线程只执行一个任务是不够的。拥有固定数量的线程（通常称为某个线程池）可以基于协作处理现有任务，可以提供更多的优势。

这里队列的概念就登场了。我们有机会设计一种结构，其中我们的线程池不会保存任何与其应执行任务相关的信息，而是任务本身存储在队列中（换句话说，创建一个任务队列），并且该队列中的相应元素将为现有线程池的个人参与者提供信息。当所选任务由我们线程池的某个成员完成时，如果当前任务队列仍然包含待处理的元素，那么该队列中的下一个元素将被发送给刚刚释放的线程。

## 下图说明了这种设置：

### 线程处理中的队列

让我们看一个快速的Python示例来说明这一点。请浏览到相应文件 `Chapter03/example5.py`。在这个例子中，我们将考虑从给定正整数列表中推导出某些元素的所有正因子的问题。我们仍然坚持使用我们的 `MyThread` 类，但进行了一些设置：

```python
# Chapter03/example5.py
import queue
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name):
        threading.Thread.__init__(self)
        self.name = name

    def runs(self):
        print('Starting thread %s.' % self.name)
        process_queue()
        print('Exiting thread %s.' % self.name)
```

```python
def process_queue():
    while True:
        try:
            x = my_queue.get(block=False)
        except queue.Empty:
            return
        else:
            print_factors(x)

    time.sleep(1)

def print_factors(x):
    result_string = 'Positive factors of %i are: ' % x
    for i in range(1, x + 1):
        if x % i == 0:
            result_string += str(i) + ' '
    result_string += '\n' + '_' * 20

    print(result_string)

# setting up variables
input_ = [1, 10, 4, 3]

# filling the queue
my_queue = queue.Queue()
for x in input_:
    my_queue.put(x)

# initializing and starting 3 threads
```

```python
thread1 = MyThread('A')
thread2 = MyThread('B')
thread3 = MyThread('C')

thread1.start()
thread2.start()
thread3.start()

# joining all 3 threads
thread1.join()
thread2.join()
thread3.join()

print('Done.')
```

这里有很多内容需要查看，所以让我们把这个程序分解成更小的部分。首先，让我们看看我们的关键函数：

```python
# Chapter03/example5.py

def print_factors(x):
    result_string = 'Positive factors of %i are: ' % x
    for i in range(1, x + 1):
        if x % i == 0:
            result_string += str(i) + ' '
    result_string += '\n' + '_' * 20

    print(result_string)
```

这个函数接收一个参数 `x`，然后遍历从1到其值之间的所有正数，以检查该数字是否是 `x` 的因子。最后，打印一条格式化的消息，其中包含我们在循环中积累的所有必要信息。

在我们的新类 `MyThread` 中，初始化并启动一个新实例后，将调用相应的函数 `process_queue()`。此函数将首先尝试从现有的队列对象（包含在变量 `my_queue` 中）获取下一个所需的元素，通过调用相应的方法 `get(block=False)` 来实现非阻塞获取。如果发生特定的异常情况 `queue.Empty`（表示此队列不包含值），则我们完成此函数的执行。否则，我们只需将刚刚接收到的元素传递给我们的函数 `print_factors()`。

```python
# Chapter03/example5.py
def process_queue():
    while True:
        try:
            x = my_queue.get(block=False)
        except queue.Empty:
            return
        else:
            print_factors(x)

    time.sleep(1)
```

变量 `my_queue` 在我们的主函数中定义为来自 `queue` 模块的 `Queue` 对象，它包含其列表 `input_` 中的所有元素：

```python
# setting up variables
input_ = [1, 10, 4, 3]
```

```python
# filling the queue
my_queue = queue.Queue(4)
for x in input_:
    my_queue.put(x)
```

在主程序的剩余部分，我们只需启动并运行这些独立的线程，直到它们都完成各自的执行。在这种情况下，我们只创建了三个线程来模拟我们上面讨论的架构——一个固定数量的输入队列处理线程，其元素数量可以独立更改：

```python
# initializing and starting 3 threads
thread1 = MyThread('A')
thread2 = MyThread('B')
thread3 = MyThread('C')

thread1.start()
thread2.start()
thread3.start()

# joining all 3 threads
thread1.join()
thread2.join()
thread3.join()

print('Done.')
```

运行此程序，得到以下输出：

```
> Python example5.py
Starting thread A.
Starting thread B.
Starting thread C.
Positive factors of 1 are: 1

Positive factors of 10 are: 1 2 5 10

Positive factors of 4 are: 1 2 4

Positive factors of 3 are: 1 3

Exiting thread C.
Exiting thread A.
Exiting thread B.
Done.
```

在这个例子中，我们实现了之前讨论的结构：一个存储所有待执行任务的任务队列，以及一个与现有队列交互以处理其元素的线程池（线程A、B和C）。

### 优先级多线程队列

队列中的所有元素都按照它们被添加到该队列的顺序进行处理；换句话说，最先添加到队列的项目最先离开该队列（FIFO）。尽管这种抽象数据结构在许多情况下模仿了现实生活，但根据应用程序本身及其目标，有时我们需要动态地重新定义/更改队列中元素的现有顺序。正是在这种情况下，优先级队列的概念变得方便起来。

优先级队列是一种抽象数据结构，类似于已经讨论过的队列数据结构（甚至前面提到的栈概念），但优先级队列中的每个元素，正如其名称所预期的那样，都与某个优先级相关联；换句话说，当一个元素被添加到优先级队列时，需要确定其优先级。与普通队列不同，从优先级队列中选择的原则依赖于可用元素的优先级值：优先级较高的元素比优先级较低的竞争对手更早被处理。

这种优先级队列概念用于各种不同的应用——即带宽管理、Dijkstra算法、最佳优先搜索算法等。这些应用中的每一个通常使用一个具有有限数量值/函数的点系统来确定其元素的优先级值。例如，在管理带宽时，优先级交换（如实时流中的交换）以最小的延迟和最低的失败概率进行处理。在用于查找图中两个定义节点之间最短路径的最佳搜索算法中，实现了优先级队列来跟踪未探索的路径；在这样一个队列中，估计长度较短的路径具有更高的优先级。

### 发现

某些线程执行是命令编程的最小元素。在计算机科学中，多线程应用程序允许多个线程同时存在于同一进程中，以实现同时处理和并行性。多线程在运行时提供了各种优势，包括响应性以及资源利用的有效性。

Python 3 中的 `threading` 模块（通常被视为覆盖了早期的 `thread` 模块）在实现多线程 Python 应用程序时，为处理线程提供了一个高效、强大且顶层的 API，包括动态生成新线程的选项，以及通过各种机制同步线程的选项。

队列和带优先级的队列是信息产业中的重要数据结构，它们是同步处理和并行编程中的基本概念。它们使多线程应用程序能够高效地执行和准确地终止其线程，确保以特殊方式动态处理共享资源。

# 第7章

## 在线程中使用 with 语句

Python 中的 `with` 运算符有时会让初学者和经验丰富的 Python 程序员都感到困惑。本章深入解释了 `with` 运算符作为上下文管理器背后的主要思想，及其在联合和并行编程中的应用，特别是关于用于线程同步的锁的具体使用。本节还提供了该运算符最常用方式的具体实例。

本节将涵盖以下主题：
- 上下文管理的概念以及 `with` 运算符作为上下文管理器提供的选项，特别是在联合和并行编程中。
- 实际的 `with` 运算符语法以及如何高效有效地应用它。
- 在协同编程中使用 `with` 运算符的不同方式。

### 技术要求

以下是本章的先决条件列表：
- 确保您的计算机上已安装 Python 3
- 从 GitHub 下载所需的仓库
- 在整个第4章中，我们将使用名为 `Chapter04` 的子文件夹
- 查看以下“代码实战”视频

### 上下文管理

`with` 操作符最早在 Python 2.5 中提出，并已使用了相当长一段时间。然而，即使是经验丰富的 Python 程序员，在使用它时仍然存在困惑。这个 `with` 操作符主要用作上下文管理器，以恰当地管理资源，这在并发和并行编程中尤为重要，因为资源在特定的并发或并行应用程序中由各种实体共享。

### 我们从控制文件开始

作为一名经验丰富的 Python 用户，你可能已经见过这个 `with` 操作符用于在 Python 程序中打开和读取外部文件。从某个较低的层面考虑这个任务，在 Python 中打开某个外部文件的操作会消耗一定的资源——在这种情况下，是某个文件描述符——而你的操作系统会对这个资源设置一定的限制。这意味着，对于在你的系统上运行的单个进程，可以同时打开的文件数量存在某个上限。

让我们快速看一个例子来进一步说明这一点。请看下面代码中显示的文件 `Chapter04/example1.py`：

```python
# Chapter04/example1.py

n_files = 10
files = []

for i in range(n_files):
    files.append(open('output1/sample%i.txt' % i, 'w'))
```

这个程序匆忙地在相应的文件夹 `output1` 中创建了 10 个文本文件：`sample0.txt`、`sample1.txt`、...、`sample9.txt`。对我们来说可能更有趣的是，这些文件是在我们的 `for` 循环中打开的，但没有关闭——这是一种糟糕的编程实践，稍后会讨论。现在，假设我们想将变量 `n_files` 重新赋值为一个更大的数字——比如 10,000——如这段代码所示：

```python
# Chapter04/example1.py

n_files = 10000
files = []

# 方法 1
for i in range(n_files):
    files.append(open('output1/sample%i.txt' % i, 'w'))
```

我们将得到类似以下的错误：

```
> python example1.py
Traceback (most recent call last):
  File "example1.py", line 7, in <module>
OSError: [Errno 24] Too many open files: 'output1/sample253.txt'
```

仔细查看此错误消息，我们可以看到我的笔记本电脑一次只能处理 253 个打开的文件（注意：如果你在类 UNIX 操作系统中工作，`ulimit -n` 命令将告诉你系统可以处理的文件数量 {注意：对于 Windows，使用 `Testlimit.exe -h`，更多信息... }）。更一般地说，这种情况的出现是由于所谓的文件描述符泄漏。当 Python 在程序中打开某个文件时，这个打开的文件实际上由某个整数值表示。整个过程充当一种指针，程序可以使用它来访问这个文件，并且该程序完成对底层文件本身的管理。

同时打开大量文件时，我们的程序分配了太多的文件描述符来管理这些打开的文件，因此出现了相应的错误消息。泄漏文件描述符可能导致许多复杂的问题——尤其是在并发或并行编程中——即对已打开文件的未授权 I/O 操作。对此的主要解决方案是以某种一致的方式简单地关闭打开的文件。让我们看看你的文件 `Chapter04/example1.py` 及其第二种方法。在我们的 `for` 循环中，我们将执行以下操作：

```python
# Chapter04/example1.py
n_files = 1000
files = []

# 方法 2
for i in range(n_files):
    f = open('output1/sample%i.txt' % i, 'w')
    files.append(f)
    f.close()
```

### `with` 语句作为上下文管理器

在实际应用中，更容易失去对程序中打开文件的控制，忘记关闭它们；有时这也可能发生在无法确定给定程序是否已完成处理某个文件的情况下，而我们程序员将无法决定在何处以适当的方式放置该文件的 `close` 语句。这种情况在并发和并行编程中更为常见，其中执行顺序经常在不同元素之间变化。

解决此问题的一种可能方案（在其他编程语言中也很常见）是，每当我们想与某个外部文件交互时，使用 `try...except...finally` 块。此解决方案仍然需要相同级别的管理和显著的开销，甚至没有在程序的简单性和可读性方面提供值得改进的地方。这就是 Python `with` 操作符发挥作用的地方。

这个 `with` 操作符为我们提供了一种简单的方法，以确保当我们的程序停止使用所有打开的文件时，它们都能得到适当的管理和清理。使用 `with` 操作符最显著的优势在于，即使我们的代码成功完成或返回某种错误，`with` 操作符本身总是通过上下文处理打开的文件并对其进行适当的管理。例如，让我们更详细地看一下文件 `Chapter04/example1.py`：

```python
# Chapter04/example1.py

n_files = 254
files = []

# 方法 3
for i in range(n_files):
    with open('output1/sample%i.txt' % i, 'w') as f:
        files.append(f)
```

虽然此方法执行的任务与我们之前看到的第二种方法相同，但它额外执行了一些清理工作，并为管理我们的程序交互的打开文件提供了更好的可读性。更具体地说，这个 `with` 操作符帮助我们指明某些变量的范围——在这种情况下，是指向我们打开文件的那些变量——因此也指明了它们的上下文。

例如，在我们之前代码中的这个第三种方法中，变量 `f` 的值在总体 `for` 循环的每次迭代中指示此 `with` 块内的特定当前打开文件，一旦我们的程序离开此 `with` 块（这发生在变量 `f` 作用的范围之外），因此就没有其他方法可以访问它。这样的构造确保与某个文件描述符相关的所有清理工作都能正确进行。因此，这个 `with` 操作符被称为某种上下文管理器。

### `with` 的语法

`with` 语句的语法可以是直观且相当简单的。为了包装一个给定的执行单元，`with` 方法由某个上下文管理器定义，并且它以如此简单的方式编译：

```python
with [expression] as [target]:
    [Code]
```

请注意，我们正在讨论的 `with` 操作符的 `as [target]` 部分实际上不是必需的，正如我们稍后将发现的那样。此外，给定的 `with` 操作符也可以在同一行上处理多个元素。特别是，相应的上下文管理器被视为一组嵌套的 `with` 操作符。例如，以下代码：

```python
with [expression1] as [target1], [expression2] as [target2]:
    [Code]
```

可以解释如下：

```python
with [expression1] as [target1]:
    with [expression2] as [target2]:
        [Code]
```

### 并行编程中的 `with` 语句

显然，打开和关闭外部文件与并发处理不太相似。然而，我们之前提到过，我们的 `with` 操作符作为上下文管理器，不仅用于管理文件描述符，而且通常用于管理大多数资源。如果你在学习第 2 章阿姆达尔定律时，已经实际发现控制像 `threading.Lock()` 这样的类的对象的锁定类似于管理外部文件，那么使用它们的比较就很方便。

提醒一下，锁是并发和并行编程中的机制，通常用于在多线程应用程序中同步线程（即防止多个线程同时访问临界区）。然而，正如我们在第 12 章挂起中再次讨论的那样，锁也是死锁的常见来源，在死锁期间，线程由于无法处理的情况而持有某种阻塞但从不释放它，从而完全停止整个程序。

### 互斥锁处理示例

让我们看一个快速的例子。为此，请查看相应的文件 `Chapter04/example2.py`，该文件在以下代码中显示：

```python
# Chapter04/example2.py
from threading import Lock

my_lock = Lock()

def get_data_from_file_v1(filename):
    my_lock.acquire()

    with open(filename, 'r') as f:
        data.append(f.read())

    my_lock.release()

data = []

try:
    get_data_from_file('output2/sample0.txt')
except FileNotFoundError:
    print('Encountered an exception...')

my_lock.acquire()
```

print('Lock can still be acquired.')

在这个示例中，我们有一个特定的函数 `get_data_from_file_v1()`，它获取某个外部文件的对应路径，从中读取数据，并将先前定义的名为 `data` 的列表中的数据附加到其末尾。在此函数内部，借助 `my_lock` 对某个对象（该对象也在调用此函数之前定义）进行特定的阻塞操作，该操作在读取给定参数文件之前和之后分别被获取和释放。

在我们的主程序中，我们将尝试为某个不存在的文件调用 `get_data_from_file_v1()`，这是最常见的编程错误之一。在程序的最后，我们还将再次获取相应的对象锁。主要目的是查明我们的程序是否能够仅通过应用我们已有的 `try...except` 块，来正确且准确地处理读取不存在文件时的错误。

运行此脚本后，你会观察到程序将按预期打印出 `try...except` 块中定义的任何错误消息，例如 `Encountered an exception...`，因为文件无法找到。然而，此程序还将拒绝执行所有剩余的代码；它将永远无法到达最后一行代码——`print('Lock acquired.')`——并永久挂起（或者直到你按 Ctrl + C 强制退出此程序）。

这正是互斥死锁的情况，它再次发生在我们在函数 `get_data_from_file_v1()` 内部获取 `my_lock` 时，但由于程序在执行 `my_lock.Release()` 之前遇到了某些错误，此阻塞永远不会被释放。这反过来又导致程序末尾的相应行 `my_lock.Acquire()` 挂起，因为无法以任何方式获取阻塞。因此，我们的程序将无法到达其最后一行代码 `print('Lock acquired.')`。

然而，这个问题可以借助 `with` 运算符快速且轻松地解决。在你的文件 `example2.py` 中，只需在调用行 `get_data_from_file_v1()` 上设置注释，并从行 `get_data_from_file_v2()` 上移除注释，你将得到以下内容：

```python
# Chapter04/example2.py

from threading import Lock

my_lock = Lock()

def get_data_from_file_v2(filename):
    with my_lock, open(filename, 'are') as f:
        data.append(f.read())

data = []

try:
    get_data_from_file_v2('output2/sample0.txt')
except:
    print('Encountered an exception...')
my_lock.acquire()
print('Lock acquired.')
```

在我们的函数 `get_data_from_file_v2()` 中，我们有了这样一对嵌套 `with` 运算符的必要等效形式：

```python
with my_lock:
    with open(filename, 'are') as f:
        data.append(f.read())
```

由于 `Lock` 对象是上下文管理器，简单地应用 `with my_lock:` 将保证获取和释放必要的阻塞，即使在此块内引发某个异常。运行此脚本后，你将得到以下输出：

```
> Python example2.py
Encountered an exception...
Lock acquired.
```

我们可以确认，这次我们的程序能够成功获取必要的锁，并顺利到达此场景的最后，没有任何错误。

### 发现

Python 的 `with` 运算符提供了一种直观的方式来管理资源，同时确保错误和异常得到正确处理。这种资源管理能力对于协作和并行编程等场景更为重要，这些场景中不同的实体使用不同的资源——特别是，通过使用相应的 `with` 运算符和用于在多线程应用程序中同步不同线程的 `threading.Lock` 对象。

除了更好的错误处理和保证任务清理外，所讨论的 `with` 运算符还为你的程序提供了额外的可读性，这是 Python 为其开发者提供的优势之一。

# 第 8 章

## 在 Python 中使用进程

本章将介绍使用 `multiprocessing` 模块 API 处理进程的一些最常见方式，例如 `Process` 类、`Pool` 类以及进程间通信工具，如 `Queue` 类。本章还将探讨协作编程中多线程与多进程之间的关键区别。

本章将涵盖以下主题：
- 计算机科学协作编程背景下进程的概念
- Python `multiprocessing` 模块 API 基础
- 如何与进程交互以及该模块提供的高级功能
- `multiprocessing` 模块如何支持进程间通信
- 协作编程中多进程与多线程的关键区别
- 技术要求

以下是本章的先决条件列表：
- 确保你的计算机上已安装 Python 3
- 从 GitHub 下载所需的仓库
- 在整个本章中，我们将使用名为 Chapter06 的子文件夹
- 查看以下“代码实战”视频

### 进程概念

在信息学领域，某个执行过程是某个计算机程序或软件的某种实例，由操作系统执行。某个过程既包含程序代码本身，也包含其当前操作以及与其他实体的交互。根据操作系统，过程本身的实现可以从多个执行线程执行，这些线程可以一起或并行执行指令。

需要注意的是，某个过程不等同于任何计算机程序。虽然某个程序只是一些静态的指令集（程序代码），但某个过程则是这些指令的实际执行。这也意味着同一个程序可以通过生成多个过程同时启动。这些过程执行来自一个父程序的相同代码。

例如，互联网浏览器 Google Chrome 通常控制一个名为 Google Chrome Helper 的特定过程作为其主程序，以提供网页浏览和其他过程的各种辅助功能。查看系统各种过程的最简单方法是启动和管理，涉及使用 Windows 的任务管理器、iOS 的活动监视器和 Linux 操作系统的系统监视器。

下面是我的活动监视器的屏幕截图。在此列表中，你可以找到许多名为 Google Chrome Helper 的过程。PID 列（是 process ID 的缩写）报告每个此类过程具有的唯一标识符的值：一个简单的过程列表

![](img/259313e400cfcc7373b6472d87d88117_118_0.png)

### 进程与线程映射

程序员在开发协作或并行应用程序时最常犯的错误之一是混淆进程和线程的现有结构和功能。正如我们在第 3 章“在 Python 中使用线程”中所看到的，线程是程序代码的最小部分，通常它是某种过程组件。此外，可以在同一过程内实现多个线程以访问和共享内存和其他资源，而不同的过程则不会以这种方式交互。这种密切关系如下图所示：

![](img/259313e400cfcc7373b6472d87d88117_119_0.png)

在一个过程中执行两个线程的示意图

由于某个过程是比线程更大的元素，它也更复杂，并由更多的软件组件组成。因此，一个过程也需要更多的资源，而在线程中则不是这样，有时它被称为轻量级过程。在计算系统的典型过程中，有以下列表中显示的一些基本资源：

- 必须从其父程序执行的代码的某个图像（或副本）。
- 与程序的某个实例相关联的内存。它应包含可执行代码、此特定过程的输入和输出数据、用于管理程序事件的调用堆栈，以及包含此过程在执行期间生成的计算数据和使用的数据的某个堆。
- 由其操作系统分配给此特定过程的资源的描述符。我们在第 4 章“在线程中使用 with 运算符”中看到了一些例子——文件描述符。

某个进程的安全组件，即该进程的所有者及其权限，以及有效操作。

处理器的实际状态，也称为该进程的上下文。进程上下文的数据通常存在于处理器的寄存器、该处理器使用的RAM或其操作系统用于控制进程本身的控制寄存器中。

由于每个进程都分配了特定的状态，进程比线程支持更多关于状态的信息；而进程中的许多线程反过来共享进程状态、内存和各种其他资源。出于类似的原因，进程之间只能通过系统提供的进程间通信方法进行交互，而线程则可以通过共享资源轻松地相互交互。

此外，上下文切换——一种将进程或线程的数据当前状态保存以中断任务执行并在稍后恢复的操作——在不同进程之间比在同一进程内的不同线程之间需要更多时间。尽管如此，尽管我们已经观察到线程之间的交互需要仔细的内存同步以保证数据的正确处理，但由于独立进程之间存在交互，进程如果并非完全没有这种交互，则需要较少的内存同步。

### 进程的多重性

多任务处理是计算机科学中的一个常见概念。一个多任务操作系统只是在不同进程之间高速切换，给人一种这些进程同时执行的印象，尽管通常在任何给定时间只有一个进程在单个CPU（CPU，中央处理单元）上执行。相比之下，多进程方法使用多个CPU来执行任务。

尽管应用多处理这个术语有多种不同的方式，但在我们关于联合执行和并行的上下文中，多处理指的是在操作系统中执行多个联合进程，其中每个进程在单独的CPU上执行，与在某个时间点只执行一个单独进程的事实相反。根据该过程的本质，操作系统需要拥有两个或多个CPU才能执行具有多个进程的任务，因为它需要同时支持多个处理器并相应地将它们分配给任务。

## 这种紧密的关系在下图中显示：

使用两个核心的进程交互方案示例

![](img/259313e400cfcc7373b6472d87d88117_121_0.png)

我们在第3章《在Python中使用线程》中已经看到，多线程与多处理的定义有相似之处。多线程意味着只使用一个处理器，系统本身在该处理器内的任务之间切换（这也称为时间片），而多处理通常通过使用多个处理器来实现多个进程的实际联合/并行执行。

具有多个进程的应用程序在联合和并行编程领域越来越受欢迎。以下列出了一些原因：

- 更快的执行时间：正如我们已经知道的，适当的联合处理总是为你的程序提供额外的加速，前提是某些部分能够独立执行。
- 免于同步：鉴于在具有多个进程的任何应用程序中，各个进程之间不共享资源，并且开发人员经常不得不花费时间协调这些共享资源并同步它们，与具有多个进程的应用程序不同，后者不需要努力来保证正确的数据处理。
- 崩溃安全性：由于进程在计算过程和输入/输出方面都是相互独立的，在具有多个进程的程序中，一个进程的故障不会影响其他进程的执行，只要处理得当。这意味着程序员可能能够生成大量进程（他们的系统仍然能够处理），并且导致整个应用程序崩溃的机会不会增加。

话虽如此，也值得提及使用多个进程的缺点，这些缺点应该加以考虑，列举如下：

- 需要多个处理器：同样，多处理要求操作系统拥有多个CPU。尽管如今许多处理器在计算机系统中相当常见，但如果你没有多个可用的，那么这种多进程的实现将是不可能的。
- 处理时间和空间：如前所述，进程及其资源的实现涉及许多复杂的组件。因此，与使用线程的相同任务相比，生成和控制进程需要相当大的计算时间和能力。

### Python入门示例

为了说明在操作系统上启动多个进程的示例，让我们看一个快速的Python示例。让我们详细查看下面显示的文件Chapter06/example1.py：

```python
# Chapter06/example1.py

from multiprocessing import Process
import time

def count_down(name, delay):
    print('Process %s starting...' % name)

    counter = 5

    while counter:
        time.sleep(delay)
        print('Process %s counting down: %i...' % (name, counter))
        counter -= 1

    print('Process %s exiting...' % name)

if __name__ == '__main__':
    process1 = Process(target=count_down, args=('A', 0.5))
    process2 = Process(target=count_down, args=('B', 0.5))

    process1.start()
    process2.start()

    process1.join()
    process2.join()

    print('Done.')
```

在这个文件中，我们打算回到我们的倒计时示例，这在第3章《在Python中使用线程》中当我们研究线程概念时已经介绍过。我们的函数count_down()接收一个特定的字符串作为进程标识符和某种延迟范围。然后它从5倒数到1，在迭代之间休眠由其参数delay确定的秒数。该函数还在每次迭代时打印一条带有相应进程标识符的特定消息。

正如我们在第3章《在Python中使用线程》中所说，这个示例的主要点是演示同时执行单个任务的性质。而这一次是通过使用multiprocessing模块中的Process类来实现优秀的进程。在我们的主程序中，我们同时初始化两个进程，以实现两个基于时间的同步独立倒计时。

运行此Python脚本后，你将获得一些输出，应类似于以下内容：

```
> Python example1.py
Process A starting...
Process B is starting...
Process B is counting down: 5...
Process A counting down: 5...
Process B is counting down: 4...
Process A counting down: 4...
Process B is counting down: 3...
Process A counting down: 3...
Process B counting down: 2...
Process A counting down: 2...
Process A counting down: 1...
Process B counting down: 1...
Process A exiting...
```

正如预期的那样，这个结论告诉我们这两个倒计时是同时执行的；而不是先完成第一个倒计时然后启动第二个，我们的程序几乎同时执行了这两个倒计时。尽管进程比线程成本更高并且包含更多额外开销，但多处理在程序执行速度方面也显示出比之前（线程）的双重改进。

请记住，使用多个线程时，我们观察到一种现象，即打印顺序随着程序的不同启动而改变。特别是，有时进程B可以在其倒计时期间超过进程A并在进程A之前结束，即使它初始化较晚。这再次是两个执行相同功能的进程几乎同时实现和启动的直接影响。多次运行此场景，你将观察到很可能你会得到各种结果，即倒计时执行的顺序和此类倒计时完成的顺序。

### 多处理模块概述

multiprocessing模块是Python中最常见的多进程编程实现之一。它提供了生成进程和使用与API模块API threading相同的API与它们交互的方法（正如我们在前面的示例中已经发现的start()和join()方法）。根据其网站上的文档，该方法允许本地和远程联合处理，并通过使用子进程而不是线程有效地避免了Python中的全局解释器锁（GIL）（这将在第15章《全局解释器锁》中更详细地讨论）。

### 类进程

在模块中，多处理进程通常在类 `Process` 中生成并由其控制。每个 `Process` 对象代表一个执行独立进程的特定操作。为方便起见，类对象 `Process` 等同于可在相应类 `threading.Thread` 中找到的方法和 API。

特别是，使用面向对象编程方法，`multiprocessing` 的 `Process` 类提供以下资源：

- `run()`：此方法在初始化和启动新进程时执行。
- `start()`：此方法通过调用对象 `Process` 来启动和初始化，并调用相应的方法 `run()`。
- `join()`：此方法等待此调用对象 `Process` 完成，然后再继续程序的其余部分。
- `is_alive()`：此方法返回一个布尔值，指示此调用对象是否正在执行 `Process`。
- `name`：此属性包含此调用对象 `Process` 的实际名称。
- `pid`：此属性包含被调用对象 `Process` 的进程标识符。
- `terminate()`：此方法终止此调用对象 `Process` 的执行。

正如您在前面的示例中所看到的，在初始化对象时，`Process` 我们可以向某些函数传递参数并在单独的进程中执行它，定义自身 `target`（用于此类目标函数）和参数 `args`（作为目标函数的参数）。另请注意，您可以覆盖默认构造函数 `Process()` 并实现自己的函数 `run()`。

由于它是模块 `multiprocessing` 中的主要参与者，并且在 Python 的整体联合处理中，我们将在下一节中首先查看类 `Process`。

### Pool 类

在模块中，`multiprocessing` 类 `Pool` 主要用于实现某个进程池，每个进程池将负责分配给某个对象 `Pool` 的任务。通常，类 `Pool` 比类 `Process` 更方便，特别是当您需要组织从联合应用程序接收的数据时。

特别是，我们看到，当您一次又一次地运行程序时，列表中各种元素的最终完成顺序在高度概率上会发生变化，被放置在联合处理的某个函数中。这导致在相对于其接收的输入数据的初始顺序对程序的最终输出进行排序时出现困难。一种可能的解决方案是创建进程元组及其结论，然后按进程标识符进行排序。

类讨论 `Pool` 解决了这个问题：可用的技术 `Pool.map()` 和 `Pool.apply()` 遵循传统 Python 方法 `map()` 和 `apply()` 的约定，确保所有返回值都按照它们输入的确切顺序排列。然而，这些方法会阻塞其主程序，直到进程完成处理。因此，类 `Pool` 还具有函数 `map_async()` 和 `apply_async()`，以更好地服务于同时处理和并行性。

#### 确定当前进程的值、等待和终止进程

类 `Process` 提供了多种方法，以便在协同处理程序中更轻松地与进程交互。在本节中，我们将通过确定当前进程的值、等待和终止进程来研究各种进程的控制参数。

#### 确定当前进程的值

处理进程有时非常复杂，因此需要大量的调试。调试程序的主要方法之一是识别遇到错误的进程。提醒一下，在我们之前的倒计时示例中，我们向函数 `count_down()` 传递了一个参数 `name`，以确定每个进程在特定倒计时期间的位置。

然而，每个对象 `Process` 都不需要有一个特定的参数 `name`（具有一些默认值），该参数可以更改。命名进程是将可执行进程保留在眼中的最佳方式，而不是自己向其目标函数传递某个标识符（就像我们之前所做的那样），特别是在同时运行不同类型进程的应用程序中。模块 `multiprocessing` 提供的一个强大功能是其方法 `current_process()`，它将返回当前在程序中任何位置执行的对象 `Process`。这是高效且轻松跟踪运行进程的另一种方式。

让我们通过一些示例更仔细地了解这一点。浏览到文件 `Chapter06/example2.py`，如以下代码所示：

```python
# Chapter06/example2.py
from multiprocessing import Process, current_process
import time

def f1():
    pname = current_process().name
    print('Starting process %s...' % pname)
    time.sleep(2)
    print('Exiting process %s...' % pname)

def f2():
    pname = current_process().name
    print('Starting process %s...' % pname)
    time.sleep(4)
    print('Exiting process %s...' % pname)

if __name__ == '__main__':
    p1 = Process(name='Worker 1', target=f1)
    p2 = Process(name='Worker 2', target=f2)
    p3 = Process(target=f1)

    p1.start()
    p2.start()
    p3.start()

    p1.join()
    p2.join()
    p3.join()
```

在这个例子中，我们有两个虚拟函数 `f1()` 和 `f2()`，每个函数在休眠给定时间前后都会打印执行此函数的进程的名称。在我们的主程序中，我们初始化了三个独立的进程。我们将前两个命名为 `Worker 1` 和 `Worker 2`，最后一个我们故意留空，为其提供默认名称（即 'Process-3'）。运行此脚本后，您应该获得类似于以下内容的输出：

```
> python example2.py
Starting process Worker 1...
Starting process Worker 2...
Starting process Process-3...
Exiting process Worker 1...
Exiting process Process-3...
Exiting process Worker 2...
```

我们可能会发现，我们的 `current_process()` 成功地帮助我们访问了执行所有函数的正确进程，以及默认分配了默认名称 `Process-3` 的第三个进程。跟踪程序中所有运行进程的另一种方法是使用模块 `os` 查看相应的单个进程标识符。让我们看一个来自文件 `Chapter06/example3.py` 的修改示例，如以下代码所示：

```python
# Chapter06/example3.py
from multiprocessing import Process, current_process
import time
import os

def print_info(title):
    print(title)

    if hasattr(os, 'getppid'):
        print('Parent process ID: %s.' % str(os.getppid()))

    print('Current Process ID: %s.\n' % str(os.getpid()))

def f():
    print_info('Function f')

    pname = current_process().name
    print('Starting process %s...' % pname)
    time.sleep(1)
    print('Exiting process %s...' % pname)

if __name__ == '__main__':
    print_info('Main program')

    p = Process(target=f)
    p.start()
    p.join()

    print('Done.')
```

我们本例的重点是函数 `print_info()`，它应用函数 `os.getpid()` 和 `os.getppid()` 来使用其进程 ID 识别当前进程。特别是，它 `os.getpid()` 返回进程标识符本身，而 `os.getppid()`（仅在 Unix 系统上可用）返回其父进程标识符的值。以下是我运行此脚本后的结论：

```
> python example3.py
Main program
Parent process ID: 14806.
Current Process ID: 29010.

Function f
Parent process ID: 29010.
Current Process ID: 29012.

Starting process Process-1...
Exiting process Process-1...
Done.
```

进程标识符的值可能因系统而异，但它们的相对交互应保持不变。特别是，在我的结论中，我们可以看到，虽然主程序的标识符是 29010，但其父进程的标识符是值 14806。使用活动监视器，我以不同的方式执行了检查，并将其连接到我的终端和 Bash 配置文件，这是有道理的，因为我是从我的终端运行此 Python 脚本的。在下面的图片中，您可以看到显示的结果：

| 进程名称 | % CPU | CPU 时间 | 线程 | 空闲唤醒 | PID ^ | 用户 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 终端 | 0.0 | 41.16 | 6 | 0 | 14803 | quannguyen |
| MTLCompilerService | 0.0 | 0.13 | 2 | 0 | 14804 | quannguyen |
| bash | 0.0 | 0.39 | 1 | 0 | 14806 | quannguyen |

活动监视器截图，用于从替代来源检查 PID

除了我们的主程序外，我们还可以在函数 `f()` 内部调用 `print_info()`，其进程标识符的值为 29012。我们还可以发现，启动执行函数 `f()` 的进程实际上是我们主进程，其标识符的值为 29010。

#### 进程挂起

通常，我们希望等待所有同时处理进程完成，然后再继续程序的下一节。如前所述，来自模块 `multiprocessing` 的类 `Process` 提供了相应的模块 `join()`，用于实现某种等待方式，直到某个进程完成其任务并退出。

但是，有时开发人员希望实现后台运行的进程，并且不阻塞其主程序退出。当主程序没有简单的方法来判断在给定时间是否正确中断某个进程，或者在未完成其执行器的情况下退出主程序不影响最终结果时，通常会应用此规定。

此类进程称为守护进程。类 `Process` 还提供了一些简单的参数，用于使用相应的属性 `daemon` 确定某个进程是否将成为守护进程，该属性采用布尔值。此类属性 `daemon` 的默认值为 `False`，因此，将其设置为值 `True` 将打开

#### 进程终止

所讨论类 `multiprocessing.Process` 中的 `terminate()` 方法提供了一种快速终止进程的方式。调用此方法时，对应类 `Processor` 或某些重叠类中规定的完成位置或类似资源的退出处理程序将不会执行。然而，后代进程不会被停止。此类进程被称为孤儿进程。

尽管终止进程有时被视为不妥，但这种态度有时是不可避免的，因为某些进程与进程间通信资源（如锁、信号量、管道或队列）进行通信，强制关闭此类进程将导致该资源被破坏或无法被其他进程访问。但是，如果你的程序中的进程从不与上述资源交互，那么 `terminate()` 方法就非常有用，特别是在某个进程似乎无响应或陷入死锁时。

应用 `terminate()` 方法时需要注意的一点是，即使调用此方法后相应的 `Process` 对象已被有效销毁，你也必须同时调用 `join()` 方法。因为 `Process` 活跃对象的状态有时不会在调用 `terminate()` 方法后立即更新，这种做法使其系统能够在后台响应进程的停止而进行自我更新。

### 进程交互

虽然锁是用于线程间交互的常见同步原语之一，但管道和队列是各种进程交互的主要方式。特别是，它们提供了消息传递功能以促进进程间的交互——管道用于两个进程之间的交互，而队列用于多个生产者和消费者。

在本页中，我们将研究队列的使用，特别是所讨论模块 `multiprocessing` 中的 `Queue` 类。`Queue` 类的现有实现实际上同时支持线程和进程，我们已经在第3章“Python中的线程操作”中看到了队列的使用。`Queue` 对象可以传递任何可序列化的Python对象；在本节中，我们将使用队列在进程之间来回发送消息。

使用消息队列在进程间通信优于拥有共享资源，因为如果某些进程在共享这些资源时管理不善并破坏了共享内存和资源，那么将会产生许多不良且不可预测的后果。但是，如果一个进程未能正确处理其消息；该队列中的其他消息将保持不变。下图展示了在进程交互期间使用队列和共享资源（特别是内存）在架构上的差异：

![使用消息队列和进程间共享资源的解决方案示例](img/259313e400cfcc7373b6472d87d88117_138_0.png)

#### 向单个工作者发送消息

在我们深入Python示例代码的深渊之前，我们首先需要特别讨论如何在我们的多进程应用程序中使用 `Queue` 对象。假设我们有一个执行繁重计算且不需要大量共享和交互资源的 `worker` 类。然而，这些工作者实例在执行过程中仍然需要不时接收信息的可能性。

这就是某个队列发挥作用的地方：当我们把所有的工作者放入一个特定的队列中。同时，我们还将有一系列已完成初始化的进程，每个进程都将遍历此队列并处理一个工作者。回顾前面的图示，我们可以发现有两个独立的进程持续地从队列中抓取并处理消息。

在 `Queue` 对象中，我们将使用两个主要方法，它们列在以下列表中：

---

让我们通过文件 `Chapter06/example4.py` 中的示例更仔细地研究这一点，该示例在以下代码中展示：

```python
# Chapter06/example4.py
from multiprocessing import Process, current_process
import time

def f1():
    p = current_process()
    print('Starting process %s, ID %s...' % (p.name, p.pid))
    time.sleep(4)
    print('Exiting process %s, ID %s...' % (p.name, p.pid))

def f2():
    p = current_process()
    print('Starting process %s, ID %s...' % (p.name, p.pid))
    time.sleep(2)
    print('Exiting process %s, ID %s...' % (p.name, p.pid))

if __name__ == '__main__':
    p1 = Process(name='Worker 1', target=f1)
    p1.daemon = True
    p2 = Process(name='Worker 2', target=f2)

    p1.start()
    time.sleep(1)
    p2.start()
```

在这个例子中，我们有一个生命周期较长的函数（由 `f1()` 表示，其休眠期为4秒）和一个更快的函数（由 `f2()` 表示，休眠期仅为2秒）。我们还有两个独立的进程，它们列在以下列表中：

-   一个进程 `p1`，它是一个守护进程，被分配执行 `f1()`。
-   一个进程 `p2`，它是一个守护进程，被分配执行 `f2()`。

在我们的主程序中，我们启动了两个进程，但在程序结束时没有对任何一个调用相应的 `join()` 方法。由于进程 `p1` 的生命周期较长，它很可能在 `p2`（两者中较快的进程）完成之前不会完成其执行。我们也知道 `p1` 是一个守护进程，所以我们的程序必须在它完成执行之前退出。运行此Python脚本后，你的输出应如下所示：

```
> Python example4.py
Starting process Worker 1, ID 33784...
Starting process Worker 2, ID 33788...
Exiting process Worker 2, ID 33788...
```

再次强调，即使你自己运行此脚本时进程标识符可能不同，输出的通用格式将是相同的。正如我们所见，得出的结论与我们一直在讨论的事实一致：两个进程 `p1` 和 `p2` 已经初始化并正在运行我们的主程序，而这个主程序在释放相应进程后就停止了执行，没有等待守护进程完成其执行。

这种无需等待特定任务（即处理守护进程）即可终止主程序的可能性实际上非常有用。然而，我们有时希望等待守护进程执行规定的次数后再退出；因此，如果该程序的相应指令在执行我们的进程之前允许一定的等待时间，我们就可以结束某个潜在的守护进程，而不是过早地终止它。

守护进程与模块 `multiprocessing` 中相应 `join()` 方法的这种组合可以帮助我们实现这样的解决方案，特别是考虑到虽然我们的 `join()` 方法会无限期地阻塞我们程序的执行（或至少直到相应的任务完成），但也可以传递一个超时参数来确定退出前需要等待的秒数。让我们看看 `Chapter06/example5.py` 中我们之前示例的某个修改版本。在其后续示例中具有相同的 `f1()` 和 `f2()` 特性，我们改变了在主程序中处理守护进程的方式：

```python
# Chapter06/example5.py
if __name__ == '__main__':
    p1 = Process(name='Worker 1', target=f1)
    p1.daemon = True
    p2 = Process(name='Worker 2', target=f2)

    p1.start()
    time.sleep(1)
    p2.start()

    p1.join(1)
    print('Whether Worker 1 is still alive:', p1.is_alive())
    p2.join()
```

在这个例子中，我们没有在不等待其进程的情况下停止守护进程，而是为两个进程都调用了 `join()` 方法：我们给 `p1` 一秒钟来完成，同时阻塞我们的主程序直到 `p2` 完成。如果 `p1` 在这一秒后没有完成执行，我们的主程序将继续执行剩余部分，同时我们看到 `p1`（即 Worker 1）仍然存活。执行此Python脚本后，你的输出将如下所示：

```
> python example5.py
Starting process Worker 1, ID 36027...
Starting process Worker 2, ID 36030...
Whether Worker 1 is still alive: True
Exiting process Worker 2, ID 36030...
```

我们看到 `p1` 事实上仍然存活，而主程序在等待一秒钟后继续执行了。

#### 多个工作者之间的消息传递

如前所述，我们的目标是建立一种结构，其中包含多个进程，它们不断从某个队列中启动执行器，当某个进程完成一个执行器的执行后，它会再取一个新的。为此，我们将使用一个名为 `JoinableQueue` 的 `Queue` 特定子类，它将提供其附加方法 `task_done()` 和 `join()`，定义如下：

- `task_done()`：此方法告知我们的程序，被调用的对象 `JoinableQueue` 已完成。
- `join()`：此方法会阻塞，直到其被调用对象 `JoinableQueue` 中的所有元素都被处理完毕。

现在这里的主要目标，再次强调，是拥有某种包含所有必须完成任务的对象 `JoinableQueue`——我们称之为任务队列——以及一定数量的进程。只要我们的任务队列中存在元素（消息），现有的进程就会依次执行这些元素。我们还将有一个用于保存从可执行进程返回的所有结果的 `Queue` 对象——我们称之为结果队列。

让我们继续查看文件 `Chapter06/example7.py`，并转向对 `Consumer` 类和 `Task` 类的讨论，它们在以下代码中展示：

正如我们之前所说，在我们的主程序中，我们创建了一个任务队列和一个结果队列。我们还创建了一些 `Consumer` 对象列表并启动了它们；创建的进程总数对应于我们系统中可用的 CPU 总数。此外，从需要在我们的 `Task` 类中进行大量计算的输入数据列表中，我们为每个输入数据初始化一个 `Task` 对象，并将它们全部放入任务队列。此时，我们的进程——我们的 `Consumer` 工具——将开始执行这些任务。

最后，在主程序的最末尾，我们调用任务队列的 `join()` 方法，以确保所有元素都已完成，并遍历结果队列打印结果。执行此场景后，你的结论应该如下：

一切似乎都正常工作，但如果我们仔细观察进程打印的消息，我们会注意到大多数任务是由 `Consumer-2` 或 `Consumer-3` 执行的，而 `Consumer-4` 只完成了一个任务，`Consumer-1` 则完全拒绝了。这是怎么回事？

本质上，当我们的一个消费者——假设是 `Consumer-3`——完成一个任务后，它会立即尝试寻找另一个任务来执行。在大多数情况下，它会比其他消费者获得优先权，因为它已经被我们的主程序执行过。因此，当 `Consumer-2` 和 `Consumer-3` 不断完成任务执行并抢占其他任务时，`Consumer-4` 只能“挤出”一次，而 `Consumer-1` 则完全拒绝这样做。

反复运行此场景，你会注意到类似的趋势：只有一两个消费者完成了大部分任务，而其他消费者则拒绝这样做。这种情况对我们来说是不可取的，因为该程序没有使用在程序开始时创建的所有可用进程。

为了解决这个问题，开发了一种特定的技术来阻止消费者立即获取我们任务队列中的下一个可用元素，称为毒丸。主要思想是，在将我们的真实任务设置到现有的任务队列之后，我们还添加一些包含值“停止”的虚拟任务，这将使当前消费者暂停，并允许其他消费者首先获取此任务队列中的下一个可用项目；这解释了“毒丸”这个名称。

为了实现此技术，我们需要在主程序中为每个消费者添加一个特殊对象到我们的值中。此外，我们的 `Consumer` 类还需要实现处理此类特殊对象的特殊逻辑。让我们查看文件 `example8.py`（我们之前示例版本的修改，包含毒丸技术的相应实现），特别是我们的 `Consumer` 类和主程序，如以下代码所示：

我们的 `Task` 类与之前的示例保持不变。我们可以发现：我们的毒丸是值 `None`：在我们的主程序中，我们向任务队列中添加了数量等于我们生成的消费者总数的 `None` 值；在 `Consumer` 类中，如果当前要执行的任务包含值 `None`，那么该类的对象将打印一条指示毒丸的消息，它将调用 `task_done()` 并完成执行。

运行此脚本，你的输出应该如下：

```
> python example8.py
Spawning 4 consumers...
Consumer-1 processing task: Checking if 2 is a prime or not.
Consumer-2 processing task: Checking if 36 is a prime or not.
Consumer-3 processing task: Checking if 101 is a prime or not.
Consumer-4 processing task: Checking if 193 is a prime or not.
Consumer-1 processing task: Checking if 323 is a prime or not.
Consumer-2 processing task: Checking if 513 is a prime or not.
Consumer-3 processing task: Checking if 1327 is a prime or not.
Consumer-1 processing task: Checking if 100000 is a prime or not.
Consumer-2 processing task: Checking if 9999999 is a prime or not.
Consumer-3 processing task: Checking if 433785907 is a prime or not.
Exiting Consumer-1...
Exiting Consumer-2...
Exiting Consumer-4...
Exiting Consumer-3...
Result: 2 is a prime number.
Result: 36 is not a prime number.
Result: 323 is not a prime number.
Result: 101 is a prime number.
Result: 513 is not a prime number.
Result: 1327 is a prime number.
Result: 100000 is not a prime number.
Result: 9999999 is not a prime number.
Result: 193 is a prime number.
Result: 433785907 is a prime number.
Done.
```

这一次，除了我们看到关于毒丸的消息被打印出来之外，我们的输出还反映了在哪个消费者执行哪个任务方面有了更好的分配。

### 发现

在计算机科学领域，进程是由现有操作系统执行的特殊计算程序或软件的实例。某个进程包含程序代码及其当前活动以及与其他实体的交互。为了在同一进程内实现内存或其他资源的访问和分离，可以实现多个线程，而不同的进程则不会以这种方式交互。

在讨论的联合处理和并行性背景下，进程的多重性指的是某个操作系统同时执行进程的具体情况，其中每个进程在单独的 CPU 中执行，这与在给定时间点执行的单独进程完全不同。Python 的 `multiprocessing` 模块为在多进程应用程序中生成进程和管理它们提供了强大而灵活的 API。它还允许通过其 `Queue` 类实现复杂的进程间通信技术。

## 第9章

### Python教程：Azure Search索引管道中的认知服务API调用

在本教程中，你将学习如何在Azure Search中使用认知技能来实现编程数据丰富机制。这些功能由认知服务中的自然语言处理（NLP）和图像分析特性支持。你可以通过技能组合与配置，从图像或扫描文档文件中提取文本及其文本表示。你还可以识别语言、资产、关键短语等。最终结果将在一个通过AI丰富内容创建的Azure Search索引中，包含丰富的附加内容。

输出结果是一个可在Azure Search上进行全文搜索的目录。你可以使用其他标准功能来增强索引，如同义词库、评分配置文件、解析器和筛选器。

本教程运行在免费服务上，但免费事务数量限制为每天20个文档。如果你想在同一天多次运行本教程，请使用较小的文件集，以便能够进行更多次操作。

#### 注意

当你通过增加处理频率、添加更多文档或添加更多AI算法来扩大范围后，必须添加一个可计费的认知服务资源。在Azure Search的文档解码阶段调用认知服务API和提取图像会产生累积费用。从文档中提取文本则不收费。

内置功能的执行按照现有认知服务的“按使用付费”价格计费。图像提取的定价在Azure Search定价页面上说明。

如果你没有Azure订阅，请在开始之前创建一个免费账户。

#### 先决条件

本教程使用以下服务、工具和数据。

- 创建一个Azure存储账户来存储示例数据。确保存储账户与Azure Search位于同一区域。
- Anaconda 3.x，它提供Python 3.x和Jupyter notebooks。
- 示例数据由一组不同类型的小文件组成。
- 在你当前的订阅上创建一个Azure Search服务，或查找一个现有服务。你可以使用免费服务来完成本教程。

#### 获取密钥和URL

要与你的Azure Search服务交互，你需要服务URL和访问密钥。搜索服务包含这两者。因此，如果你已将Azure Search服务添加到你的订阅中，请按照以下步骤获取所需信息：

1. 登录到Azure门户，在搜索服务概览页面上获取URL。示例可能显示为端点。https://mydemo.search.windows.net
2. 在“设置” > “密钥”中，获取一个具有完全权限的管理员密钥。为了业务连续性，有两个可互换的管理员密钥，你需要购买一个。你可以在添加、修改和删除对象的请求中使用主密钥或辅助密钥。

所有请求都需要一个API密钥，用于发送到你的服务。一个有效的密钥，每次请求，会在发送请求的应用程序和处理它的服务之间建立信任。

#### 准备示例数据

丰富管道从Azure数据源中拉取数据。源数据必须来自Azure Search索引器支持的数据源类型。Azure表存储不支持认知搜索。在本练习中，我们使用Blob存储来展示多种内容类型。

1. 登录到Azure门户，转到你的Azure存储账户，单击“Blob”，然后单击“+ 容器”。
2. 创建一个包含示例数据的Blob容器。你可以将其公共访问级别设置为任何当前值。
3. 容器创建后，打开文件并选择命令栏上的“上传”，以上传你在上一步中下载的示例文件。

| AD | 最后修改时间 | BLOB类型 | 内容类型 |
|---|---|---|---|
| 10-K-FY16.html | 2018-04-02T21:10:35.000Z | 块 Blob | text/html |
| 5074.clip_image002_6FE27E85.png | 2018-04-02T21:10:39.000Z | 块 Blob | image/png |
| Cognitive Services and Content Intelligence.pptx | 2018-04-02T21:10:50.000Z | 块 Blob | application/vnd.openxmlformats-officedo... |
| Cognitive Services and Bots (spanish).pdf | 2018-04-02T21:10:41.000Z | 块 Blob | application/pdf |
| guthrie.jpg | 2018-04-02T21:10:23.000Z | 块 Blob | image/jpeg |
| MSFT_cloud_architecture_contoso.pdf | 2018-04-02T21:10:35.000Z | 块 Blob | application/pdf |
| MSFT_FY17_10K.docx | 2018-04-02T21:10:36.000Z | 块 Blob | application/vnd.openxmlformats-officedo... |
| NYSE_LNKD_2015.PDF | 2018-04-02T21:10:35.000Z | 块 Blob | application/pdf |
| redshirt.jpg | 2018-04-02T21:10:31.000Z | 块 Blob | image/jpeg |
| satyanadellalinux.jpg | 2018-04-02T21:10:33.000Z | 块 Blob | image/jpeg |
| satyasletter.txt | 2018-04-02T21:10:22.000Z | 块 Blob | text/plain |

4. 示例文件加载后，获取你的Blob存储的连接字符串和容器名称。你可以通过在Azure门户中转到你的存储账户来完成此操作。单击“访问密钥”，然后复制连接字符串字段。

连接字符串将具有以下格式：`DefaultEndpointsProtocol=https;AccountName=<YOUR-STORAGE-ACCOUNT-NAME>;AccountKey=<YOUR-STORAGE-ACCOUNT-KEY>;EndpointSuffix=core.windows.net`

请妥善保管连接字符串。后续步骤将需要它。

还有许多其他方法可以指定连接字符串，例如提供共享访问签名。

#### 创建Jupyter notebook

注意：

本文演示了如何使用一系列Python脚本创建数据源、索引、索引器和技能。请访问Azure-Search-Python-Samples仓库下载完整的notebook示例。

使用Anaconda资源管理器启动Jupyter Notebook并创建一个新的Python 3笔记本。

#### 连接Azure Search

在你的笔记本中，运行此脚本以加载用于处理JSON和添加HTTP请求的库。

```python
import json
import requests
from pprint import pprint
```

然后，定义数据源、索引、索引器和技能的名称。运行此脚本以设置本教程的名称。

```python
# Define the names for the data source, skillset, index and indexer
datasource_name = "cogsrch-py-datasource"
skillset_name = "cogsrch-py-skillset"
index_name = "cogsrch-py-index"
indexer_name = "cogsrch-py-indexer"
```

提示
在免费服务中，你最多只能创建三个索引、索引器和数据源。在本教程中，每种各创建一个。在继续之前，请确保你有足够的空间来创建新对象。

在下面的脚本中，将搜索服务（-SEARCH-SERVICE-NAME）和管理员API密钥（-ADMIN-API-KEY）的占位符替换为你的实际值，然后运行以设置搜索服务端点。

```python
# Setup the endpoint
endpoint = 'https://<YOUR-SEARCH-SERVICE-NAME>.search.windows.net/'
headers = {'Content-Type': 'application/json',
          'api-key': '<YOUR-ADMIN-API-KEY>'}
params = {
    'api-version': '2019-05-06'
}
```

#### 创建数据源

现在你的服务和源文件已准备就绪，你可以开始编译索引管道的组件了。首先从一个数据源对象开始，它告诉Azure Search如何导入外部源数据。

在下面的脚本中，将-BLOB-RESOURCE-CONNECTION-STRING占位符替换为你在上一步中创建的Blob连接字符串。然后，运行脚本以创建一个名为cogsrch-py-datasource的数据源。

```python
# Create a data source
datasource_connection_string = "<YOUR-BLOB-RESOURCE-CONNECTION-STRING>"
datasource_payload = {
    "name": datasource_name,
    "description": "Demo files to demonstrate cognitive search capabilities.",
    "type": "azureblob",
    "credentials": {
        "connectionString": datasource_connection_string
    },
    "container": {
        "name": "basic-demo-data-pr"
    }
}
r = requests.put(endpoint + "/datasources/" + datasource_name,
                  data=json.dumps(datasource_payload),
                  headers=headers, params=params)
print(r.status_code)
```

# 请求必须返回状态码201，这表示成功。

在Azure门户搜索服务仪表板页面上，验证cogsrch-py-datasource是否出现在数据源列表中。单击“刷新”以更新页面。

#### 创建技能集

在此步骤中，你将定义一系列要应用于数据的丰富步骤。你可以将每个丰富步骤命名为一个技能，将丰富步骤的集合称为技能集。本教程使用内置认知技能作为技能：

#### 语言检测以定义内容的语言。

-   分割文本：在调用关键短语提取之前，将大块内容分割成较小的部分。关键短语提取接受50,000个字符或更少的条目。为遵守此限制，必须分割多个示例文件。
-   实体识别：从 Blob 容器中包含的内容中提取组织名称。
-   提取关键表达式：提取顶级关键短语。

#### Python 脚本

Cogsrch-pay-skillset 运行以下脚本以创建一个名为 skillset 的技能集。

```python
# Create a skillset
skillset_payload = {
    "Name": skillset_name,
    "Description":
    "Extract entities, detect the language and extract key-phrases",
    "Skills":
    [
        {
            "@odata.type":
            "#Microsoft.Skills.Text.EntityRecognitionSkill",
            "Categories": ["Organization"],
            "defaultLanguageCode": "en",
            "Inputs": [
                {
                    "Name": "text", "source": "/document/content"
                }
            ],
            "outputs": [
                {
                    "name": "organizations",
                    "targetName": "organizations"
                }
            ]
        },
        {
            "@odata.type": "#Microsoft.Skills.Text.LanguageDetectionSkill",
            "inputs": [
                {
                    "name": "text",
                    "source": "/document/content"
                }
            ],
            "outputs": [
                {
                    "name": "languageCode",
                    "targetName": "languageCode"
                }
            ]
        },
        {
            "@odata.type": "#Microsoft.Skills.Text.SplitSkill",
            "textSplitMode": "pages",
            "maximumPageLength": 4000,
            "inputs": [
                {
                    "name": "text",
                    "source": "/document/content"
                },
                {
                    "name": "languageCode",
                    "source": "/document/languageCode"
                }
            ],
            "outputs": [
                {
                    "name": "textItems",
                    "targetName": "pages"
                }
            ]
        },
        {
            "@odata.type": "#Microsoft.Skills.Text.KeyPhraseExtractionSkill",
            "context": "/document/pages/*",
            "inputs": [
                {
                    "name": "text", "source": "/document/pages/*"
                },
                {
                    "name": "languageCode", "source": "/document/languageCode"
                }
            ],
            "outputs": [
                {
                    "name": "keyPhrases",
                    "targetName": "keyPhrases"
                }
            ]
        }
    ]
}
```

```python
r = requests.put(endpoint + "/skillsets/" + skillset_name,
    data=json.dumps(skillset_payload), headers=headers,
    params=params)
print(r.status_code)
```

请求必须返回状态码 201，这表示成功。

关键短语提取能力应用于每个页面。通过设置其上下文，你可以为文档/页面数组的每个成员（文档中的每一页）运行这个更丰富的技能。"Document/pages/*"

每个技能都在文档的上下文中执行。在处理过程中，Azure Search 会解码每个文档以从不同的文件格式中读取内容。源文件中的文本被放置在每个文档的一个字段中。因此，将输入设置为 "/document/content"。

技能集的图形表示如下所示。

![](img/259313e400cfcc7373b6472d87d88117_156_0.png)

输出可以在两种情况下匹配：既可以作为下游技能输入的目录的一部分，也可以与语言代码相关联。目录中的语言代码对于筛选很有用。作为介绍，语言代码被文本分析技能用于报告与单词分割相关的语法规则。

#### 索引

在本节中，你通过指定要包含在可搜索索引中的字段并为每个字段设置搜索属性来定义索引架构。字段具有一个类型，并可以采用决定字段使用方式（可搜索、可排序等）的属性。索引中的字段名称不必与源中的字段名称完全相同。在下一步中，你在索引器中添加字段映射以将源字段链接到目标字段。对于此步骤，请使用搜索应用程序的字段命名约定来定义索引。

本研究中使用了以下字段和字段类型：

| 域名 | ID | 内容 | languageCode | keyphrases | Organizations |
|---|---|---|---|---|---|
| 字段类型 | edm.string | edm.string | edm.string | List<edm.string> | List<edm.string> |

Cogsrch-py-index 运行此脚本以创建名为 index 的索引。

```python
# Create an index
index_payload = {
    "name": index_name,
    "fields": [
        {
            "name": "id",
            "type": "Edm.String",
            "key": "true",
            "searchable": "true",
            "filterable": "false",
            "facetable": "false",
            "sortable": "true"
        },
        {
            "name": "content",
            "type": "Edm.String",
            "sortable": "false",
            "searchable": "true",
            "filterable": "false",
            "facetable": "false"
        },
        {
            "name": "languageCode",
            "type": "Edm.String",
            "searchable": "true",
            "filterable": "false",
            "facetable": "false"
        },
        {
            "name": "keyPhrases",
            "type": "Collection(Edm.String)",
            "searchable": "true",
            "filterable": "false",
            "facetable": "false"
        },
        {
            "name": "organizations",
            "type": "Collection(Edm.String)",
            "searchable": "true",
            "sortable": "false",
            "filterable": "false",
            "facetable": "false"
        }
    ]
}
```

```python
r = requests.put(endpoint + "/indexes/" + index_name,
                  data=json.dumps(index_payload),
                  headers=headers,
                  params=params)
print(r.status_code)
```

请求必须返回状态码 201，这表示成功。

#### 创建索引器、映射字段并执行转换

到目前为止，你已经创建了数据源、技能和索引。这三个组件成为索引器的一部分，索引器将每个部分组合成一个单一的多阶段过程。要将这些对象在索引器中链接在一起，你必须定义字段映射。

-   如果字段映射在技能元素之前处理，则源字段从数据源映射到索引中的目标字段。如果两端的字段名称和类型相同，则不需要映射。
-   OutputFieldMappings 在技能之后处理，并引用在展开或丰富文档之前不存在的 sourceFieldNames。TargetFieldName 是目录中的一个字段。

除了将输入附加到输出之外，你还可以使用字段映射来展平数据结构。有关更多信息，请参阅将丰富字段映射到可搜索目录。

Cogsrch-pay-indexer 运行此脚本以创建名为 indexer 的索引器。

```python
# Create an indexer
indexer_payload = {
    "name": indexer_name,
    "dataSourceName": datasource_name,
    "targetIndexName": index_name,
    "skillsetName": skillset_name,
    "fieldMappings": [
        {
            "sourceFieldName": "metadata_storage_path",
            "targetFieldName": "id",
            "mappingFunction":
            {"name": "base64Encode"}
        },
        {
            "sourceFieldName": "content",
            "targetFieldName": "content"
        }
    ],
    "outputFieldMappings": [
        {
            "sourceFieldName": "/document/organizations",
            "targetFieldName": "organizations"
        },
        {
            "sourceFieldName": "/document/pages/*/keyPhrases/*",
            "targetFieldName": "keyPhrases"
        },
        {
            "sourceFieldName": "/document/languageCode",
            "targetFieldName": "languageCode"
        }
    ],
    "parameters": {
        "maxFailedItems": -1,
        "maxFailedItemsPerBatch": -1,
        "configuration": {
            "dataToExtract": "contentAndMetadata",
            "imageAction": "generateNormalizedImages"
        }
    }
}
```

```python
r = requests.put(endpoint + "/indexers/" + indexer_name,
                  data=json.dumps(indexer_payload), headers=headers,
                  params=params)
print(r.status_code)
```

请求应快速返回状态码 201，但可能需要几分钟才能完成。尽管数据集很小，但图像分析等分析功能计算密集且耗时。

使用下一节中的检查索引器状态脚本来了解索引器进程何时完成。

**提示：** 创建索引器时，会调用处理管线。如果输入和输出的映射或处理顺序存在问题，此时会显示对数据的访问。你可能需要删除对象，然后才能使用代码或脚本更改重新运行处理管线。有关更多信息，请参阅重置和重启。

#### 探索请求正文

通过将 "maxFailedItems" 设置为 -1，脚本指示索引引擎在数据导入期间忽略错误。这很有用，因为演示数据源中的文档非常少。对于较大的数据源，你将该值设置为大于 0 的值。

此外，配置参数中还有 `"dataToExtract":"contentAndMetadata"` 这一语句。该语句指示索引器从不同文件格式中提取内容，并为每个文件提取元数据。

当内容被提取后，你可以设置 `imageAction` 的值，以从数据源的图像中提取文本。当与配置、OCR 能力和文本拼接结合使用时，它会指示索引器从图像中提取文本（例如，将交通标志上的 "Stop" 文字提取出来），并将其作为内容区域的一部分传递给嵌入。此行为适用于文档中的嵌入图像（例如 PDF 中的图像）以及驻留在数据源中的图像（例如 JPG 文件）。`"imageAction":"generateNormalizedImages"`

#### 检查索引器状态

一旦定义了索引器，当你提交请求时它将自动运行。根据你定义的认知技能，索引所需的时间可能比预期的要长。运行以下脚本以查看索引器处理是否完成。

##### Python

##### 获取索引器状态

```python
r = requests.get(endpoint + "/indexers/" + indexer_name + 
                "/status", headers=headers, params=params)
pprint(json.dumps(r.json(), indent=1))
```

在响应中，查看 `"lastResult"` 下的 `"status"` 和 `"End Time"` 值。定期运行脚本以检查状态。当索引器完成时，状态设置为 `"success"`，指定了 `"End Time"`，并且响应将包含在充实过程中发生的所有错误和警告。

警告是针对某些源文件和技能组合的全局性提示，并不总是表示存在问题。在本教程中，警告是无害的。例如，一个不包含文本的 JPEG 文件在此屏幕图像上显示了一个警告。

#### 查询目录

索引过程完成后，运行查询以返回各个字段的内容。默认情况下，Azure Search 返回前 50 个结果。示例数据量较小，因此默认值可以正常工作。但是，当处理大型数据集时，你可能需要在查询字符串中包含参数以返回更多结果。有关说明，请参阅在 Azure Search 中创建结果页。

作为验证步骤，查询索引的所有字段。

```python
# Query the index for all fields
r = requests.get(endpoint + "/indexes/" + index_name,
                headers=headers, params=params)
print(json.dumps(r.json(), indent=1))
```

结果应类似于以下示例。屏幕截图仅显示了响应的一部分。

输出是一个索引模式，其中包含每个字段的名称、类型和属性。

提交第二个查询以返回单个字段的所有内容，例如 organizations。

##### Python

##### 查询索引以返回 organizations 的内容

```python
r = requests.get(endpoint + "/indexes/" + index_name + "/docs?&search=*&$select=organizations", headers=headers, params=params)
print(json.dumps(r.json(), indent=1))
```

结果应类似于以下示例。屏幕截图仅显示了响应的一部分。

对 content、languageCode、keyPhrases 和 organizations 重复此练习。你可以通过在 `$select` 中使用逗号分隔的列表来返回多个字段。

#### 重置和重启

在流程线开发的早期阶段，设计迭代最实用的方法是从 Azure Search 中删除对象，并让你的代码重新构建它们。资源名称是唯一的。当你删除一个对象时，你可以使用相同的名称重新创建它。

要使用新定义重新索引你的文档：
- 通过删除目录来移除持久数据。
- 通过删除它来在你的服务上重新创建索引器。
- 更改技能和索引定义。
- 要运行流程线，请在服务上重新创建索引和索引器。

你可以使用门户来删除目录、索引器和技能。当你删除索引器时，你可以选择性地同时删除索引、技能和数据源。

![](img/259313e400cfcc7373b6472d87d88117_166_0.png)

你也可以使用脚本来删除它。以下脚本将删除我们已创建的技能。你可以轻松地修改请求以删除索引、索引器和数据源。

Python:

```python
# delete the skillset
r = requests.delete(endpoint + "/skillsets/" + skillset_name,
                   headers=headers, params=params)
pprint(json.dumps(r.json(), indent=1))
```

### 总结

本教程演示了通过创建数据源、技能集、索引和索引器等组件部分来创建充实索引流程线的基本步骤。

介绍了预定义的能力、技能定义以及通过输入和输出链接技能的方法。你已经了解到，为了将流程线上的充实值路由到 Azure Search 服务中的可搜索目录，你需要在索引器定义中进行设置。`OutputFieldMappings`

最后，你了解了如何测试结果以及如何重置系统以进行更多迭代。你已经了解到，当对索引的查询被编辑时，充实索引处理流程线生成的输出将被返回。此发布提供了一种查看内部结构（由系统创建的充实文档）的机制。你还了解了索引器状态以及在再次运行流程线之前需要删除哪些对象。

### 清理资源

教程完成后，清理资源最快的方法是删除包含 Azure Search 服务和 Azure Blob 服务的资源组。当你将这两个服务放在同一个组中时，你可以通过删除资源组来永久删除其中的所有内容，包括服务以及你为本教程创建的任何存储内容。在门户中，资源组名称位于每个服务的“概述”页面上。

### 后续步骤

使用特殊技能自定义或扩展处理线。创建自定义技能并将其添加到技能集，允许你添加自己的文本或图像分析。

### Python 中的自动机器学习超参数设置

使用贝叶斯优化在 Python 中进行自动超参数调整的完整指南

设置机器学习超参数非常繁琐但非常重要，因为算法的性能可能高度依赖于超参数的选择。机器学习远离了学习管道中的重要步骤，例如手动调整、特征工程和结果解释。网格搜索和随机搜索非常方便，但需要较长的运行时间，因为它们花费时间评估未违反搜索区域的区域。越来越多地，超参数设置通过自动化方法完成，旨在使用最合适的超参数在更少的时间内找到最优超参数，而无需在初始设置知情搜索之外进行手动操作。

贝叶斯优化是一种基于模型的方法，用于寻找函数的最小值，最近已被应用于机器学习超参数设置，结果表明这种方法可能比随机搜索需要更少的迭代，同时在测试集上实现更好的性能。更重要的是，现在有许多 Python 库简化了任何机器学习模型的贝叶斯超参数设置。

在本指南中，我们将使用 Hyperopt 库检查一个使用梯度提升机进行完整贝叶斯超参数调整的示例。在之前的文章中，我解释了这种方法背后的概念，因此我们将在此继续应用它。与大多数机器学习主题一样，你不需要理解所有细节，但了解基本思想可以帮助你更有效地使用该技术！

### 贝叶斯优化方法

简要来说，贝叶斯优化通过创建一个代理函数（概率模型）来找到使目标函数最小化的值，该代理函数基于目标的历史评估结果。代理比目标更容易改进，因此通过将标准应用于代理（通常是预期改进）来选择下一个要评估的输入值。贝叶斯方法使用过去的评估结果来选择下一个要评估的值，而不是随机选择或从网格搜索中的不同值中选择。其概念是：通过基于过去的好结果选择下一个输入值，来限制目标函数的昂贵评估。

在超参数优化的情况下，目标函数是使用一系列超参数的机器学习模型的验证误差。目标是找到使设备上的最低误差。验证集我们希望这些结果能推广到测试集。目标函数的评估代价高昂，因为它需要使用特定的超参数集来训练机器学习模型。理想情况下，我们希望有一种方法能够在搜索空间中进行搜索，同时限制对较差超参数选项的评估。贝叶斯超参数设置使用一个持续更新的概率模型，根据过去的结果“专注于有前景的超参数”。

### Python 选项

在 Python 中，有几个贝叶斯优化库，它们在目标函数代理的算法上有所不同。在本文中，我们将使用 Hyperopt 并采用树结构 Parzen 估计器（TPE）。其他 Python 库包括 Spearmint（高斯过程代理）和 SMAC（随机森林回归）。这个领域有许多有趣的研究。如果你对某个库不满意，可以看看替代方案！问题的一般结构（下文）只是库之间语法上的细微差别。有关超参数的基本介绍，请参阅本文。

#### 优化问题的四个部分

贝叶斯优化问题有四个部分：

- 目标函数：我们想要最小化的是机器学习模型根据超参数在验证集上的误差
- 搜索空间：要搜索的超参数值范围
- 优化算法：构建代理模型并选择下一个要评估的超参数值的方法
- 结果历史：超参数的目标函数评估结果和验证损失

有了这四个部分，我们可以优化任何返回实数值的函数（我们可以找到最小值）。这是一个强大的抽象，使我们能够解决许多问题，以及调整机器学习超参数。

### 数据集

在这个例子中，我们将使用 Caravan Insurance 数据集，该数据集旨在预测客户是否会购买保险单。这是一个有监督的分类问题，有 5800 个训练观测值和 4000 个测试样本。我们将用来评估性能的指标是 ROC AUC，这是一个不平衡的分类问题。（ROC AUC 越高越好，1 分表示模型优秀）。数据集如下所示：

由于 Hyperopt 需要一个最小化的值，我们将从目标函数返回 1-ROC AUC，从而最大化 ROC AUC。

### 梯度提升模型

本文不需要梯度提升机（GBM）的详细知识，我们需要理解的基础是：GBM 是一种基于使用弱学习器（几乎总是决策树）的集成提升方法，这些弱学习器按顺序训练以形成一个强大的模型。GBM 中有许多超参数，控制着整个集成和单个决策树。选择树的数量（估计器）最有效的方法之一是早停法。LightGBM 允许在 Python 中快速简单地实现 GBM。

超越必要的背景知识，让我们为超参数设置编写贝叶斯优化问题的四个部分。

### 目标函数

目标是我们试图最小化的。它接受一系列值——在这种情况下是 GBM 的超参数——并给出一个实数值来最小化交叉验证损失。Hyperopt 将目标函数视为一个黑盒，因为它只考虑输入和输出。算法不需要知道目标函数的内容就能找到最小化损失的输入值！在非常高的层次上（在所谓的伪代码中），我们的目标函数应该是：

```
def target(hyperparameters):
    """Returns the validation score from hyperparameters"""
    
    model = Classifier(hyperparameters)
    validation_loss = cross_validation(model, training_data)
    
    return validation_loss
```

我们需要小心不要使用测试集。由于我们只能使用测试集进行一次性测试，考虑到最新的模型，我们改为在验证集上评估超参数。我们还使用 K 折交叉验证，这应该能给我们一个对测试集误差的更无偏估计，同时保留宝贵的训练数据，而不是将训练数据分离成不同的验证集。

超参数设置的目标函数的基本结构在不同模型之间是相同的：函数接受超参数并返回使用这些超参数的交叉验证误差。虽然这个例子是针对 GBM 的，但该结构可以应用于其他方法。

使用 10 折交叉验证和早停法的梯度提升机的完整目标函数如下所示。

主行 cv_results = lgb.cv (...)。我们使用 LightGBM 函数来实现带有早停的交叉验证，包括超参数、训练集、用于交叉验证的曲线集以及其他几个参数。我们确定估计器的数量（num_boost_round）从 10000 开始，但这个数字不会用完，因为 early_stopping_rounds 在验证分数在 100 个估计器内没有改善时停止训练。早停法是选择预测器数量的有效方法，而不是将其设置为另一个需要设置的超参数！

交叉验证完成后，我们得到最佳分数（ROC AUC），然后我们想要一个最小化的值，所以我们得到 1 减去最佳分数。然后返回这个值。输入返回字典。

我们返回一个字典值，因为这个目标函数实际上比它应该的要复杂一点。对于 Hyperopt 中的目标函数，我们可以返回一个带有单个值、loss 或最小化键的字典。"loss" 和 "status"。返回超参数允许我们调查每组超参数的损失。

### 搜索空间

搜索空间代表我们希望为每个超参数评估的值范围。对于搜索的每次迭代，贝叶斯优化算法将从搜索空间中为每个超参数选择一个值。当我们进行随机搜索或网格搜索时，搜索空间是一个网格。贝叶斯优化中这个空间的概念是每个超参数使用概率分布而不是离散值。

确定搜索空间是贝叶斯优化问题中最困难的部分。如果我们有机器学习方法的经验，我们可以用它来声明我们的超参数分布选择，在我们认为最佳值所在的地方放置更大的可能性。然而，最佳模型设置会在不同数据集之间变化，并且在高维问题（许多超参数）中可能很难找到超参数之间的交互作用。如果我们不确定最佳值，我们可以使用宽分布，并让贝叶斯算法为我们做出合理的判断。

#### 首先，我们应该看看 GBM 中的所有超参数：

```python
import lgb

# 默认梯度提升机分类器
model = lgb.LGBMClassifier()
model

LGBMClassifier(boosting_type='gbdt', n_estimators=100,
               class_weight=None, colsample_bytree=1.0,
               learning_rate=0.1,
               max_depth=-1, min_child_samples=20,
               min_child_weight=0.001, min_split_gain=0.0,
               n_jobs=-1, num_leaves=31, objective=None,
               random_state=None, reg_alpha=0.0, reg_lambda=0.0,
               silent=True, subsample=1.0,
               subsample_for_bin=200000, subsample_freq=1)
```

我不确定有谁能知道所有这些参数是如何一起交互的！我们不必设置其中一些（例如 random_state），我们将使用早停法来找到最佳的 n_estimators。然而，我们仍然有 10 个超参数需要优化！当第一次设置模型时，我通常创建一个围绕默认值的较大空间，并在后续搜索中进行细化。

例如，让我们在 Hyperopt 中定义一个简单的搜索空间，它是每棵树叶子数量的独立均匀分布

## GBM:

从HP导入的Hyperopt

```python
# 离散均匀分布
num_leaves = {'num_leaves': hp.quniform('num_leaves', 30, 150, 1)}
```

这是一个离散均匀分布，因为叶子数必须是整数（离散），且该字段中的每个值出现的可能性大致相等（均匀）。

另一种分布选项是对数均匀分布，它在对数尺度上均匀分布值。我们将对学习率使用对数均匀分布（0.005到0.2），因为它的变化跨越了几个数量级：

```python
# 学习率对数均匀分布
learning_rate = {'learning_rate': hp.loguniform('learning_rate',
                                                np.log(0.005),
                                                np.log(0.2))}
```

由于这是对数均匀分布，其值绘制在 exp(low) 和 exp(high) 之间。左侧的图显示了均匀分布的分布情况，右侧的图是对数均匀分布。这些是核心密度预测图，因此y轴是密度，而不是数量！

现在让我们定义整个搜索空间：

这里我们使用了几种不同的搜索空间分布类型：

- `choice`：分类变量
- `quniform`：离散均匀（等间隔的整数）
- `uniform`：连续均匀（等间隔的浮点数）
- `loguniform`：连续对数均匀（在对数尺度上等间隔的浮点数）
（文档中还列出了其他分布。）

定义升级类型时的一个重要考虑是：

这里我们使用条件字段，表示一个超参数的值取决于另一个超参数的值。对于支持类型 "Goss"，GBM不能使用子采样（仅使用每次迭代中训练观测值的 `subsample` 比例）。因此，`subsample` 类型设置为1.0（不进行子采样）。对于 "Goss" 以外的类型，则设置为0.5-1.0。这是通过使用嵌套搜索空间来实现的。

当使用具有完全独立参数的不同机器学习模型时，条件嵌套非常有用。条件嵌套允许我们根据一个值使用不同的超参数集。`choice`。

现在我们的搜索空间已定义，我们可以抽取一个样本，看看典型的样本是什么样子。当我们抽取样本时，因为它需要分配给一个最初嵌套的高级开关。这是通过使用Python字典来完成的。默认值是1.0。

```python
{'boosting_type': 'gbdt',
 'class_weight': 'balanced',
 'subsample': 0.8111305579351727,
 'learning_rate': 0.16186471096789776,
 'min_child_samples': 470.0,
 'num_leaves': 88.0,
 'reg_alpha': 0.8554826167886239,
 'subsample_for_bin': 280000.0,
 'reg_lambda': 0.6318665053932255}
```

（这需要重新分配嵌套键，因为梯度提升机无法处理嵌套的超参数字典。）

### 优化算法

尽管这是贝叶斯优化中概念上最困难的部分，但在Hyperopt中创建优化算法只需一行代码。使用树形Parzen估计器的代码：

```python
from hyperopt import tpe

# 算法
tpe_algorithm = tpe.suggest
```

就是这样！尽管Hyperopt目前只有TPE选项用于随机搜索，但GitHub页面表示其他方法将会出现。在优化过程中，TPE算法使用过去的结果构建概率模型，并通过最大化预期改进来决定下一组要评估目标函数的超参数。

### 结果历史

由于Hyperopt会在内部为算法执行此操作，因此绝对没有必要跟踪结果。但是，如果我们想知道幕后发生了什么，`Trials` 对象将存储基本的教育信息，以及从目标函数返回的损失和参数。我创建的一行代码是测试对象：

```python
from hyperopt import Trials

# 用于监控进度的Trials对象
Bayes_trials = Trials()
```

另一个允许我们监控长时间训练运行进度的选项是，在每次搜索迭代时将一行写入csv文件。这也会将所有结果保存到磁盘，以防发生灾难性事件导致我们丢失试验对象（根据经验）。我们可以使用 `csv` 库来完成此操作。在训练之前，我们打开一个新的csv文件并写入标题：

然后我们可以在目标函数的每次迭代中添加行写入csv（所有目标函数都在书中）：

写入csv意味着我们可以在训练期间通过打开文件来检查进度（不要在Excel中打开，因为这会导致Python错误。使用 `tail -f out_file.csv` 来显示文件的最后几行）。

### 优化

放置好这四个部分后，执行优化。`fmin`：

每次迭代，算法根据之前的结果从代理函数中选择新的超参数值，并在目标函数中评估这些值。这个过程持续进行。`MAX_EVALS` 次对目标函数的评估，代理函数会随着每个新结果不断更新。

### 结果

返回的对象 `fmin` 包含使目标函数损失最小的超参数：

```python
{'boosting_type': 'gbdt',
 'class_weight': 'balanced',
 'subsample': 0.7125187075392453,
 'learning_rate': 0.022592570862044956,
 'min_child_samples': 250,
 'num_leaves': 49,
 'reg_alpha': 0.20352,
 'reg_lambda': 0.6455131715928091,
 'subsample': 0.983566228071919,
 'subsample_for_bin': 200000}
```

一旦我们有了这些超参数，就可以使用它们在完整的训练数据上训练一个模型，然后我们可以在测试数据上进行评估（记住，在评估最终模型时，我们只能使用一次测试集）。对于估计器的数量，我们可以使用在早停和交叉验证中损失最小的估计器数量。最终结果如下：

最佳模型在测试集上得分为0.72506 AUC ROC。
最佳交叉验证得分为0.77101 AUC ROC。
这是在进行了413次搜索迭代后完成的。

作为参考，500次迭代返回的随机评分模型，在测试集上得分为0.7232 ROC AUC，在交叉验证中得分为0.76850。未经优化的默认模型得分为0.7143 ROC AUC测试集。

### 当我们查看结果时，有几个重要的注意事项需要记住：

最佳超参数是那些在交叉验证中表现最好的，而不一定是在测试数据上表现最好的。当我们使用交叉验证时，我们希望这些结果能够泛化到测试数据。

即使使用了10次交叉验证，超参数设置也可能对训练数据过拟合。交叉验证的最佳分数远高于测试数据。

随机搜索只能给出更好的超参数，这取决于运气（重启笔记本电脑可能会改变结果）。贝叶斯优化不能保证找到更好的超参数，并且目标函数可能陷入局部最小值。

贝叶斯优化是有效的，但并不能解决我们所有的调优问题。随着搜索的进行，算法从探索——尝试新的超参数值——转向利用——使用导致目标函数损失最低的超参数值。如果算法找到了目标函数的局部最小值，它可能会专注于局部最小值周围的超参数值，而不是尝试搜索空间中的不同值。不要专注于任何值，因为随机搜索不会受到这个问题的影响！

另一个重要的点是，超参数优化的收益会因数据集而异。这是一个相对较小的数据集（约6000个训练观测值），调整超参数的回报很小（获取更多数据需要更多时间！）。考虑到所有这些注意事项，在这种情况下，通过贝叶斯优化我们可以实现：

### 在测试集上获得更好的性能

设置超参数所需的迭代次数更少

贝叶斯方法可以比随机搜索给出更好的调优结果（尽管并非总是如此）。在接下来的几章中，我们将研究贝叶斯超参数搜索的演变，并将其与随机搜索进行比较，以了解贝叶斯优化的工作原理。

### 可视化搜索结果

绘制结果图是理解超参数搜索过程中发生情况的直观方式。它也有助于比较贝叶斯优化与随机搜索，从而让我们看到这两种方法的不同之处。要了解地形是如何构建的以及随机搜索是如何进行的，请参阅笔记本，但我们将在此处回顾结果（请注意，确切的结果在每次迭代中会有所不同，因此如果您运行笔记本，得到不同的图像请不要惊讶。所有这些图形都是使用500次迭代完成的）。

首先，我们可以绘制随机搜索和贝叶斯优化的核心密度估计图。作为参考，我们还可以显示采样分布。垂直虚线表示学习率的最佳值（相对于交叉验证）。

我们将学习率定义为0.005到0.2之间的对数正态分布，贝叶斯优化的结果与采样分布相似。这告诉我们，我们定义的分布似乎适合该任务，但最优值略高于我们放置最高概率的位置。这可以用来为后续搜索提供定义域信息。

另一个超参数是提升类型，下图显示了在随机搜索和贝叶斯优化期间评估的每种类型的条形图。由于随机搜索不关注历史结果，我们预计每种升级类型的数量大致相同。

根据贝叶斯算法，gbdt类型的提升比dart或goss更有前景。同样，这可以帮助进行更多搜索，例如贝叶斯方法或网格搜索。如果我们想进行更有意识的网格搜索，我们可以使用这些结果来定义一个更小的网格，集中在最有前景的超参数值周围。

既然我们有了这些数据，让我们看看来自参考分布、随机搜索和贝叶斯优化的所有数值超参数。垂直线再次显示每次搜索中超参数的最佳值：

![](img/259313e400cfcc7373b6472d87d88117_181_0.png)

![](img/259313e400cfcc7373b6472d87d88117_181_1.png)

![](img/259313e400cfcc7373b6472d87d88117_182_0.png)

![](img/259313e400cfcc7373b6472d87d88117_182_1.png)

在大多数情况下（除了`subsample_for_bin`），贝叶斯优化研究倾向于集中在提供最低交叉验证损失的超参数值附近。这证明了使用贝叶斯方法设置超参数的基本思想：花更多时间评估有前景的超参数值。

还有一些有趣的结果可以在未来定义要研究的领域时帮助我们。举个例子，`reg_alpha`和`reg_lambda`似乎互补：如果一个值高（接近1.0），另一个应该较低。虽然不能保证这适用于所有问题，但通过研究结果，我们可以对未来机器学习问题获得洞察！

### 搜索的演进

随着优化的进行，我们期望贝叶斯方法专注于有前景的超参数值：那些在交叉验证中给出最低误差的值。我们可以根据迭代绘制超参数值，以查看是否有显著的趋势。

![](img/259313e400cfcc7373b6472d87d88117_183_0.png)

黑色星号表示最优值。`colsample_bytree`和学习率会随时间减少，这可以指导我们未来的搜索。

![](img/259313e400cfcc7373b6472d87d88117_183_1.png)

最后，如果贝叶斯优化正在运行，我们期望平均验证分数随时间增加（相反，损失减少）：

![](img/259313e400cfcc7373b6472d87d88117_184_0.png)

来自贝叶斯超参数优化的验证分数随时间增加，表明该方法尝试“更好”的超参数值（请注意，这些仅比验证分数更好）。随机搜索在迭代中没有显示出改进。

### 继续搜索

如果我们对模型的性能不满意，我们可以使用Hyperopt从上次停止的地方继续搜索。我们只需要切换到相同的实验对象，算法就会继续搜索。

随着算法的进行，更多的利用——价值收集——和更少的发现——那些在过去产生良好结果的，收集新值。与其恢复搜索，不如开始一个完全不同的搜索可能是个好主意。如果第一次搜索中的最佳超参数确实是“最优的”，我们期望后续搜索集中在相同的值上。考虑到问题的高维度和超参数之间的复杂交互，另一次研究不太可能导致相似的超参数组。

经过500次重新训练，最新模型在测试集上的ROC AUC为0.72736。（我们真的应该首先，模型评估应仅依赖于测试集和验证点。测试集应仅用作理想情况。一次是衡量算法部署到新数据时的性能）。同样，由于数据集规模小，这个问题可能对超参数优化的回报递减，因此验证误差会出现平台期（由于隐藏的数据变量，任何模型在数据集上的性能都有自然极限。测量和非噪声数据，贝叶斯错误）。

### 结果

可以使用贝叶斯优化对机器学习模型进行自动超参数调整。与随机搜索相比，贝叶斯优化以知情的方式选择后续超参数，花更多时间评估有前景的值。最终结果可能在目标函数的评估上更少，并且可能在测试集上比随机或网格搜索具有更好的泛化性能。

### 结论

最好定义数据科学家是什么，以及理想情况下它应该具有的特征。我不打算详细阐述这一部分，因为有许多网站涉及这个主题，而且这不是本文的目标。

我们可以将数据科学家定义为使用大量不同类型信息来解决业务问题并从数据中获取答案的专业人士。

尽管没有“典型”的数据科学项目，因为每个项目都是一个世界，但公司通常从类似这样的结构开始：

需要解决一个业务问题或回答一个问题。

数据科学家应从旨在解决该问题的来源获取数据。结构化数据（例如，SQL等数据库）、非结构化数据（例如，图像、音频）和半结构化数据（例如，具有一定结构的文本）开始发挥作用。在刚开始的公司中，通常只使用结构化数据，并通过典型的查询语言（如SQL）访问。

将一系列技术、算法等应用于这些数据。它们试图解决这个问题。这里使用Python、R、SAS等工具。

获得的最终结果可以是分析、某些统计模型的生产力、业务结果等。

数据科学家应具备的主要特征体现在Drew Conway于2010年发布的下图中：

首先，有所谓的“黑客技能”，涉及计算机技能、数据操作、命令行、编程等。

其次，是数学和统计学知识。成为优秀的数据科学家不需要数学或统计学博士学位，但需要掌握基本的统计概念并知道如何解释所使用的算法。

最后，也是通常不被重视的一点，是业务知识。与知道使用什么算法或如何编程同样重要的是知道要解决什么业务问题、什么带来价值、什么不带来价值，或者我们想要解决的问题在多大程度上是可行的。在本文中，我们讨论了可以使用机器学习技术解决的不同类型的问题。

这三种类型的技能是一个好的数据科学家应该具备的。数据科学家首先应该知道如何编程，以及掌握一些SQL操作。

### 我推荐进入数据科学领域的步骤如下：

- 学习用R或Python编程。我更喜欢Python，因为它更通用，学习编程概念相对简单。了解如何使用命令终端也非常有用。
- 学习SQL和统计学的基础知识。通常不需要成为Don Chamberlin，但必须知道如何进行查询以连接表、进行分组、过滤等。同样，开始数据科学家不需要广泛的知识，但离散度、中心性或假设检验等概念非常有用。
- 了解机器学习算法并开始编程它们，使用公开的开放数据、竞赛等。

### 我不会编程，从哪里开始？

对于不会编程但想进入数据科学领域的人，我建议他们从某种编程语言开始，如果可能的话，选择像Python这样的通用语言。R和

Python 和 R 是数据科学领域使用最广泛的两种语言。R 在数学家和统计学家中应用广泛，而 Python 则更多地被工程背景的从业者所使用。

在这两种语言之间，我选择 Python，因为它比 R 用途更广泛，所学的概念也能更好地迁移到其他类型的编程语言中。诚然，Python 起初可能比 R 稍难一些，但从长远来看，这是值得的。

我整理了一些相当有趣的资料，供那些需要从零开始自学 Python 和 SQL 的人参考。

### 自学 Python 和 SQL 的资料：

#### 在线课程：

- DataCamp 的 Python 入门课程：DataCamp 是一个我强烈推荐的数据科学课程平台。它提供各种级别和主题（编程、算法理论等）的课程，既有免费的也有付费的。

- 免费基础 Python 课程：这是一门基础课程，使用西班牙语授课，涵盖了该语言的主要内容。

- DataCamp 数据科学 SQL 入门：另一门 DataCamp 课程，这次是关于 SQL 的。

- SQLBolt：一门互动课程，通过示例讲解 SQL 基础知识。

#### 书籍：

关于学习 Python，我推荐两本书：《Python Crash Course》和《Python 3 基础》。

还有《周末学 Python》和《周末学 SQL》这两本书，虽然我个人没有读过，但作为入门书籍，它们的口碑很好。

要学习如何用 Python 编程，我建议安装 Anaconda（包含 Python）并使用 Jupyter Notebook 作为开发环境。

### 我现在会编程了，接下来该做什么？

一旦你掌握了编程和 SQL 知识，在开始学习算法之前，复习一下基础统计概念会很有帮助。

要了解统计学基础，像《概率与统计导论》这样的书籍，或者像斯坦福大学的《概率与统计》这样的课程，都会很有用。

### 算法学习的时刻到了

此时，我们已经具备了编程和 SQL 的基础知识，可以开始编写第一个机器学习算法了。在开始编程之前，我建议先学习机器学习模型的概念。为此，有大量课程和书籍可以教我们它们的用途、原理以及如何使用它们。

#### 作为理论入门材料，我推荐以下两本书：

- 《统计学习导论》：这本书很基础，以清晰简单的方式解释了概念。它涉及不同类型的学习以及底层的算法本身。

- 《统计学习要素》：与前一本类似，但在数学上更严谨，内容也更广泛。

最重要的是，我推荐从这两门在线课程开始：

- 斯坦福统计学习：这门课程遵循前两本书的内容，是一门非常好的入门课程。

- 机器学习：这门课程堪称经典，由吴恩达（Andrew Ng）讲授，他可以说是人工智能领域的诺贝尔奖得主。他以非常清晰简单的方式讲解基本概念，是必学课程。

在学习这些课程的同时，使用 Scikit-Learn 来编程实现算法会很有趣。Scikit-Learn 是一个主要面向统计学习算法的 Python 库。它的文档解释得非常好，并且充满了示例。

### 我该如何继续学习？

此时，我们已经能够编写自己的基础算法了。在此基础上，可以通过更高级的书籍和课程来扩展知识。

此外，你还可以利用 Kaggle 数据科学竞赛网站，向其他数据科学家学习。我强烈推荐这个网站，你可以通过竞赛、内核（其他用户上传的代码）甚至学习板块学到很多东西。

最后，我想指出三个我经常用来了解最新动态的网站：一个是 Analytics Vidhya，另一个是 Towards Data Science，最后是 KDnuggets。在这些网站上，你可以找到非常有价值的资料。