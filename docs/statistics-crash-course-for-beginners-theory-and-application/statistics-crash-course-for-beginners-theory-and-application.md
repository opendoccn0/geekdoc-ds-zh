# Python 贝叶斯与频率统计理论与应用：初学者速成指南








## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 [contact@aispublishing.net](mailto:contact@aispublishing.net) 告知我们。

我们非常重视您的反馈，并期待收到您的来信。这将有助于我们提升书籍质量。

要获取本书中使用的 Python 代码和材料，请点击以下链接：
[https://www.aispublishing.net/book-sccb](https://www.aispublishing.net/book-sccb)

需要提供订单号。

## 关于出版商

在 AI 出版社，我们建立了一个国际学习平台，专门面向年轻学生、初学者、小型企业、初创公司以及对数据科学和人工智能不熟悉的管理者。

通过我们互动、连贯且实用的书籍和课程，我们帮助初学者学习对开发人工智能和数据科学项目至关重要的技能。

我们的课程和书籍涵盖从基础的语言编程和数据科学入门课程，到机器学习、深度学习、计算机视觉、大数据等高级课程。使用的编程语言包括 Python、R 以及一些数据科学和人工智能软件。

AI 出版社的核心重点是让我们的学习者能够通过最大限度地利用人工智能和数据科学的力量，为数字问题创建和尝试主动解决方案。

此外，我们通过在线内容和电子书提供专业协助，提供有关人工智能实践和数据科学主题的最新且有用的见解，同时消除对人工智能和编程的疑虑和误解。

我们的专家精心开发了内容，并保持其简洁、精炼和全面，以便您能够清晰有效地理解一切，并立即开始实践应用。

我们还为企业提供人工智能和数据科学方面的咨询和企业培训，使其员工能够高效地完成工作流程。

通过 AI 出版社，您始终可以更贴近人工智能和数据科学的创新世界。

如果您渴望学习人工智能和数据科学的方方面面，却不知从何入手，AI 出版社是最佳选择。

请通过电子邮件 contact@aispublishing.net 联系我们。

## AI 出版社正在寻找像您这样的作者

有兴趣成为 AI 出版社的作者吗？请通过 author@aispublishing.net 联系我们。
我们正在与像您一样的开发者和人工智能技术专业人士合作，帮助他们与全球人工智能和数据科学爱好者分享见解。您可以分享关于人工智能和数据科学热门话题的所有知识。


## 第9章：实践项目

9.1 项目1：A/B测试假设——频率派推断 286

9.2 项目2：使用频率派和贝叶斯方法的线性回归 298

9.2.1 频率派方法 302

9.2.2 贝叶斯方法 305

## 练习题答案

## 前言

### 为何要学习统计学？

人工智能（AI）、机器学习（ML）和数据科学（DS）领域在许多现实世界应用中日益普及。这些领域的一个关键部分是处理海量数据，而如今数据正以前所未有的速度产生。这些数据被用于提取有用信息，以便对未见过但类似的数据进行未来预测。

*统计学*是位于人工智能、机器学习和数据科学核心的学科。统计学关注数据的收集、分析和理解。其目标是开发能够在不确定性存在时做出决策的模型。上述领域的众多技术都利用了统计学。因此，掌握统计学知识对于设计智能系统至关重要。

### 频率派统计与贝叶斯统计的区别

本书致力于介绍频率派和贝叶斯统计的技术。这两种统计技术对**概率**概念的解释方式不同。

根据频率派方法，事件的概率是针对结果随机的可重复事件来定义的。统计实验在长期中被反复运行，以获得该事件的概率。因此，事件的概率等于该事件发生的长期**频率**。

例如，掷一个六面骰子可以被视为一个可重复的统计实验。该实验的结果可以是1到6之间的任何数字。由于我们不知道在特定一次掷骰子中结果会是什么，我们称之为随机结果。根据频率派方法，得到1到6中任何特定数字的可能性是相等的。换句话说，任何数字的概率是1/6或六分之一。

再举一个例子，在一副52张的扑克牌中，我们随机抽取一张牌。我们想检查抽到一张K的概率。为了找到我们定义的事件（即抽到一张K）的概率，我们计算有利结果的数量：52张牌中有4张。因此，抽到一张K的概率是通过将有利结果的数量除以所有可能结果的总数得到的：4/52 = 1/13。

频率派的统计方法利用来自当前实验的数据。然而，与频率派方法相反，**贝叶斯**方法将概率解释为**信念程度**。例如，根据之前的一些实验，人们相信正面出现的可能性是反面的两倍。那么，出现正面的概率将是2/3，而出现反面的概率是1/3。在运行实验之前的这种信念，就是我们关于抛硬币实验的**先验**信念。

如果我们反复运行这个实验，这种信念可能会增加、减少，甚至保持不变。这个例子表明，概率的贝叶斯解释利用了实验的先前运行结果，以形成对任何特定实验的信念程度。我们将在本书的后续章节中深入探讨这些概念。

### 本书内容是什么？

本书旨在使用Python编程语言向初学者教授统计学概念。完成本书后，读者将学习如何收集、抽样、处理和分析数据。他们还将进行实验以探索和可视化给定的数据集。本书旨在向读者介绍统计模型中有价值参数的估计和推断技术。

本书采用非常简单的方法。它分为九个章节。

第1章回顾了实现统计技术和进行数据实验所必需的Python概念。它还强调了有助于统计任务的Python库。

第2章介绍了与特定事件发生频率密切相关的概率背后的基本概念。概率论是统计学和数据分析的基础。此外，还讨论了构成贝叶斯统计基础的贝叶斯定理。

第3章涵盖了随机变量和概率分布的主题，以描述统计事件。本章介绍了几种著名的概率分布。

第4章简要介绍了描述性统计，它适用于频率派和贝叶斯统计。

第5章提供了多种技术和方法来探索和可视化离散和连续数据。进行探索性分析以揭示统计数据中的特征和模式。数据可视化步骤在任何统计实验中都很重要，并且几乎总是在任何统计估计或推断技术应用于数据之前执行。

第6章介绍了基于证据从统计数据中进行推断或得出结论的技术。

第7章介绍了使用频率派或经典统计观执行的主要任务。最常用的统计技术与这种概率观一致。

第8章讨论了贝叶斯统计中的主题，该主题将概率概念解释为信念程度。

第9章介绍了两个实践项目，以理解使用统计数据的实际任务。

### 阅读本书的背景知识

本书旨在使用Python函数和库向初学者描述统计概念。它面向那些没有任何统计学和编程语言先前知识的人。虽然编程知识不是本书的先决条件，但具备编程语言——尤其是Python——的基本背景将有助于快速理解本书中提出的思想。本书的第1章包含一个Python速成课程。

读者需要一台配备互联网连接的计算机才能有效地学习本书的内容。另一个要求是具备算术运算（如加法、减法、乘法和除法）的基本知识，以理解众多统计技术的计算。

### 如何使用本书？

本书介绍了多种技术来理解统计学以及两种主要统计技术（频率派和贝叶斯）之间的区别。为了方便阅读过程，本书偶尔会以不同颜色呈现三种类型的框标签：**要求**、**延伸阅读**和**动手实践**。这些框的示例如下所示。

> **要求**
此框列出了在进入下一个主题之前需要完成的所有要求。通常，它作为一个检查清单，用于在教程开始前检查一切是否就绪。

> **延伸阅读**
在这里，你将被指向一些外部参考或来源，这些内容将作为正在学习的特定**主题**的补充内容。通常，它包括软件包、文档和速查表。

> **动手实践**
在这里，你将被指向一个外部文件，以训练和测试关于已学习**工具**的所有知识。通常，这些文件是Jupyter笔记本（.ipynb）、Python（.py）文件或文档（.pdf）。

框标签**要求**列出了读者在阅读一个或多个主题后需要执行的步骤。**延伸阅读**为特定主题提供相关参考，以了解主题的额外内容。**动手实践**指向实用工具，以开始处理指定的主题。请遵循框标签中给出的说明，以更好地理解本书中介绍的主题。

在每一章中，几种技术都通过理论和实际示例进行了解释。每章都包含练习题，可用于评估对章节中解释的概念的理解。本书中使用的Python Jupyter笔记本和数据集在资源中提供。

使用Python练习统计技术至关重要。为此，第一章提供了Python速成课程。在你获得每章中介绍的足够理论背景后，最好自己编写代码，而不是仅仅运行本书附带的源代码。当然，在你遇到困难时，示例代码会有所帮助。此外，强烈建议你完成每章末尾给出的练习题。这些问题的答案也在书末提供。

## 关于作者

![](img/5499a8b94540e39d1fffa1dfcf745679_18_0.png)

M. Wasim Nawaz 拥有澳大利亚卧龙岗大学计算机工程博士学位。他的主要研究领域是机器学习、数据科学、计算机视觉和图像处理。Wasim 在计算机和电气工程领域拥有超过八年的教学经验。他曾与私营和公共部门的组织合作过。

## 联系我们

我们始终欢迎读者的反馈。
如需提供一般性反馈，请发送电子邮件至 contact@aispublishing.net，并在邮件主题中注明书名。
尽管我们已采取非凡措施确保内容的准确性，但错误仍有可能发生。
如果您在本书中发现了错误，我们将非常感激您能尽快告知我们。
如果您有兴趣成为 AI Publishing 的作者，并且您在某个主题上拥有专业知识，同时有兴趣撰写或参与一本书的创作，请发送电子邮件至 author@aispublishing.net。

## 下载 PDF 版本

我们请您在此处下载包含本书中使用的彩色截图/图表的 PDF 文件：
https://www.aispublishing.net/book-sccb
需要订单号。

# 1 Python 统计学快速入门

本章提供 Python 速成课程，以启动使用 Python 进行统计技术。首先，描述了适用于 Windows、Mac OS 和 Linux 操作系统的 Anaconda Python 发行版的完整安装。其次，通过实际示例解释了数学运算符、函数、控制语句和 Python 数据结构。最后，介绍了最常用的统计 Python 库。

## 1.1 Python 环境的安装与设置

本书使用 Python 3，即 Python 的最新版本。我们可以从 Python 软件基金会的官方网站 [https://www.python.org/download](https://www.python.org/download) 下载并安装 Python。但是，如果我们遵循上述安装方法，则必须单独安装库和包。

入门的便捷方法之一是使用 Anaconda 发行版安装 Python。Anaconda 是一个免费且开源的发行版，自带包管理器。

此外，它包含了适用于 Windows、Linux 和 Mac OS 操作系统的多个库。由于库已包含在此发行版中，我们无需单独安装它们。

![](img/5499a8b94540e39d1fffa1dfcf745679_23_0.png)

**图 1.1：** 适用于 Windows、Mac OS 和 Linux 的 Anaconda 安装程序（个人版）。

我们从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载 Anaconda 个人版，如图 1.1 所示。我们从上述链接中选择合适的操作系统及其版本（32 位或 64 位）。以下部分为 Windows、Mac OS 和 Linux 提供了安装 Anaconda 和设置 Python 的分步指南。

### 1.1.1 Windows

1.  从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载图形化 Windows 安装程序。
2.  双击下载的文件。接下来，单击 **Continue** 开始安装。
3.  在后续屏幕上，回答 *Introduction*、*Read Me* 和 *License* 提示。
4.  然后，单击 **Install** 按钮。Anaconda 将安装在安装过程中指定的目录（C:\Anaconda3_Python）中。

![](img/5499a8b94540e39d1fffa1dfcf745679_24_0.png)

**图 1.2：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_24_1.png)

**图 1.3：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_25_0.png)

**图 1.4：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_25_1.png)

**图 1.5：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_26_0.png)

**图 1.6：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_26_1.png)

**图 1.7：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_27_0.png)

**图 1.8：** 在 Windows 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_27_1.png)

**图 1.9：** 在 Windows 上安装 Anaconda。

### 1.1.2 Apple OS X

1.  从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载图形化 MacOS 安装程序。
2.  双击下载的文件。接下来，单击 **Continue** 开始安装。
3.  然后，单击 **Install** 按钮。Anaconda 将安装在指定目录中。

![](img/5499a8b94540e39d1fffa1dfcf745679_28_0.png)

**图 1.10：** 在 Mac OS 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_28_1.png)

**图 1.11：** 在 Mac OS 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_29_0.png)

**图 1.12：** 在 Mac OS 上安装 Anaconda。

![](img/5499a8b94540e39d1fffa1dfcf745679_29_1.png)

**图 1.13：** 在 Mac OS 上安装 Anaconda。

### 1.1.3 GNU/Linux

由于没有图形化安装程序，我们使用 Linux 命令行来安装 Anaconda。从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载安装文件的副本。

我们按照以下步骤在 Linux 系统上安装 Anaconda。

1.  在 Linux 上打开一个终端。
2.  将系统目录更改为下载的 Anaconda 副本。
3.  文件名通常显示为 *Anaconda-3.7.0-Linux-x86.sh*（适用于 32 位系统）和 *Anaconda-3.7.0-Linux-x86_64.sh*（适用于 64 位系统）。版本号出现在文件名中。在我们的例子中，文件名指的是版本 3.7，这是本书使用的版本。
4.  输入 bash ~/Downloads/Anaconda3-2020.02-Linux-x86.sh（适用于 32 位版本）或 bash ~/Downloads/Anaconda3-2020.02-Linux-x86_64.sh（适用于 64 位版本），然后按 **Enter**。
5.  一个安装向导打开，要求您接受使用 Anaconda 的许可条款。
6.  使用 Linux 版本要求的方法接受条款。
7.  向导要求您提供 Anaconda 的安装位置。选择一个位置，然后单击 **Next**。
8.  应用程序开始解压。解压完成后会弹出完成消息。

### 1.1.4 创建和使用笔记本

Python 安装完成后，我们开始探索其功能并编写代码来执行任务。我们启动随 Anaconda 安装附带的 Jupyter Notebook。Jupyter Notebook 是一个 Web 应用程序，允许我们创建 Python 代码、绘图、可视化和方程式。可以通过以下方式启动：

-   通过 Anaconda Navigator，在 *Windows 搜索框* 中搜索它。打开 Jupyter Notebook，如图 1.14 所示。
-   在 *Windows 搜索框* 中输入 *Jupyter Notebook*，如图 1.15 所示。

![](img/5499a8b94540e39d1fffa1dfcf745679_31_0.png)

**图 1.14：** 使用 Anaconda Navigator 启动 Jupyter Notebook。

![](img/5499a8b94540e39d1fffa1dfcf745679_32_0.png)

**图 1.15：** 从 Windows 搜索框启动 Jupyter Notebook。

![](img/5499a8b94540e39d1fffa1dfcf745679_32_1.png)

**图 1.16：** 在 Jupyter Notebook 中创建新的 Python 3 文件。

Jupyter Notebook 在新的浏览器页面中打开，如图 1.16 所示。要创建新的笔记本，请转到页面右上角的 **New**，然后选择 **Python 3**。

图 1.17 底部突出显示的框旁边写着 In [ ]:。这是我们开始输入 Python 代码的地方。可以通过单击笔记本左上角 Jupyter 图标旁边的 **Untitled1** 来为笔记本赋予一个有意义的名称。确保图 1.17 中间突出显示的框已选择为 Code。

![](img/5499a8b94540e39d1fffa1dfcf745679_33_0.png)

**图 1.17：** 开始使用 Jupyter Notebook。

我们现在准备好编写第一个程序了。将光标放在单元格中。输入 **print("Hello World")**，然后单击工具栏上的 **Run** 按钮。这行代码的输出出现在下一行，如图 1.18 所示。

```
In [1]: print("Hello World")
Hello World
```

**图 1.18：** Python 中 print 语句的输出。

运行单元格中代码的快捷方式是同时按 **shift+enter** 键。笔记本在单元格正下方显示运行代码的结果。会自动创建一个新单元格，用于输入下一条命令/代码段。

除了代码，Jupyter Notebook 的单元格还可用于输入文本以详细说明代码。为此，我们使用 markdown 单元格。markdown 单元格显示文本和数学使用 Markdown 语言格式化的方程。要转换为 Markdown 单元格，我们点击单元格菜单并选择 *Markdown*，如图 1.19 所示。`In [ ]` 提示符将消失，表示单元格中写的文本不是可执行的 Python 代码。

![](img/5499a8b94540e39d1fffa1dfcf745679_34_0.png)

**图 1.19：一个 Markdown 单元格**

Python 是一种可解释的语言：Python 代码在 Python 虚拟机上执行，一次一行。解释器充当计算器。我们可以在单元格中输入一个表达式，它会返回给我们输出值。像 Python 这样的解释型语言的意义在于，代码和平台之间存在一个抽象层。这使得 Python 代码可以在不同的平台上移植。例如，在 Windows 上运行的相同代码也可以在 Linux 上运行。

我们可以通过点击 *File* 下拉菜单，选择 *Download as*，然后点击 Notebook (.ipynb) 来下载和保存一个 Notebook，如图 1.20 所示。下载的文件可以在将来通过点击 *File* 下拉菜单并点击打开来使用。

我们为本书中呈现的任务生成的代码位于计算机系统硬盘上的一个仓库中。仓库是一种文件柜或文件夹，我们可以在其中保存我们的代码。我们可以修改和运行文件夹中的单个代码片段，并将新代码添加到现有代码中。

![](img/5499a8b94540e39d1fffa1dfcf745679_35_0.png)

**图 1.20：** 保存 Jupyter Notebook 以备将来使用。

## 1.2 Python 中的数学运算符

数据以多种形式出现，例如数字、逻辑值、特殊符号和文本。数字可以是整数或浮点数，而逻辑值可以是真或假，可用于做出决策。例如，要确定一个量是否大于另一个量，我们可能会使用逻辑值。

Python 中的算术运算符是用于执行算术运算的符号，例如加法、减法、乘法和除法。类似地，逻辑运算符用于执行逻辑运算。首先，我们讨论 Python 用于表示数字和逻辑值的数据类型。接下来，我们讨论算术和逻辑运算符。

Python 提供了多种数据类型来表示数字和逻辑值。这些如下所示。

**整数：** 整数是没有小数部分的整数。例如，5 是一个整数；它是一个整数。相反，5.0 不是整数，因为它有小数部分。整数在 Python 中由数据类型 **int** 表示。

**浮点数：** 浮点数包含小数部分。例如，3.5 是一个浮点数。Python 将浮点值存储在数据类型 **float** 中。

**复数：** 复数由一对数字组成：一个实数和一个虚数。复数的虚部总是与 *j* 一起出现。如果我们创建一个实部为 2，虚部为 8 的复数，我们进行如下赋值：

```
1. cmplx_no = 2 + 8j
```

**布尔值：** 逻辑参数需要布尔值，在 Python 中由数据类型 **Bool** 表示。Bool 类型的变量可以是 **True** 或 **False**。两个关键字的首字母都是大写的。我们可以使用关键字 True 或 False 将布尔值赋给任何变量，如下所示：

```
1. x = True
2. type(x) # 它返回 x 的类型为 bool。
```

或者，要定义一个 Bool 变量，我们创建一个定义逻辑概念的表达式。例如，

```
1. bool_variable = 8 < 4
```

返回 False，因为 8 不小于 4。

### 1.2.1 算术运算符

要执行加法、减法、乘法和除法，我们分别使用算术运算符 +、-、* 和 /。算术运算可以使用括号 ( ) 组合。要理解这些运算符的工作原理，请输入以下代码。

```
1. 3+10-6
输出：
7
1. 30-5*8
输出：
-10
1. (30-5*8)/5
输出：
-2
1. 20 / 8  # 除法返回一个浮点数
输出：
2.5
```

整数，例如数字 20 的类型是 int，而 2.5 的类型是 float。要通过丢弃小数部分从除法中获得整数结果，我们使用 // 运算符。

```
1. 20 // 6
输出：
3
```

要计算余数，我们使用 % 运算符。

```
1. 20%6
输出：
2
```

要在 Python 中计算幂，我们使用 ** 运算符。

```
1. 3**4
输出：
81
```

涉及 int 和 float 类型操作数的运算返回数据类型为 float 的输出。

```
1. type(5 * 4.6)
输出：
float
```

Python 支持复数。它使用后缀 j 或 J 来表示复数的虚部。要创建一个复数，我们输入以下命令。

```
1. 2+7j
输出：
(2+7j)
```

### 1.2.2 位运算符

要理解位运算，我们必须了解数据在计算机中如何以二进制数存储和处理。一个位是一个二进制数字 0 或 1。计算机在其内存中将每个数字表示为一系列 0 和 1。例如，当我们使用 8 位在计算机中表示一个二进制数时，十进制数 5 等于二进制 0000 0101。

负数在计算机中用左侧的前导 1 而不是前导 0 表示。此过程有两个步骤：

1.  反转数字的各个位（这称为取数字的 1 的补码）。运算符 ~ 用于取 1 的补码。
2.  将 1 加到 1 的补码上（这称为取数字的 2 的补码）。

例如，十进制 -4 可以通过首先取 4 (0000 0100) 的 1 的补码来转换为二进制，结果为二进制 1111 1011。现在将 1 加到 1111 1011 上得到 1111 1100，这是 -4 的二进制表示。要在 Python 中取数字 4 的负数，我们可以输入：

```
1. # ~4 计算 1 的补码，将其加 1 得到
   2 的补码或 4 的负数。
2. ~4+1
输出：
-4
```

位运算符对操作数的各个位进行操作。设操作数为

- x = 3 (二进制 0000 0011) 和
- y = 9 (二进制 0000 1001)。

我们讨论位运算符并将其应用于上述操作数。

**按位与( & )：** 如果 x 和 y 的对应位都为 1，则返回 1；否则返回 0。

```
1. x & y
输出：1
```

**按位或(| )：** 如果 x 或 y 的对应位中任一位为 1，则返回 1；否则返回 0。

```
1. x | y
输出：
11
```

**按位非( ~ )：** 对于变量 x，它返回 -(x+1)，即 x 的 1 的补码。换句话说，它反转 x 的所有位。

```
1. ~x
输出：
-4
```

**按位异或( ^ )：** 如果 x 或 y 的对应位中只有一位为 1，则返回 1；否则返回 0。

```
1. x ^ y
输出：
2
```

**按位右移( >>)：** 它将操作数的位向右移动运算符右侧整数指定的位数。在运算符 >> 的右侧指定一个浮点数，例如 y>>3.5，会给出错误消息。

```
1. y >> 2
输出：
2
```

**按位左移(<<)：** 它将操作数的位向左移动运算符左侧整数指定的位数。在运算符 << 的右侧指定一个浮点数，例如 y<<3.5，会给出错误消息。

```
1. x << 2
输出：
12
```

### 1.2.3 赋值运算符

*变量* 用于存储操作数和对这些操作数执行的操作的结果。它可以被视为一个保存我们信息的容器。我们使用变量在 Python Notebook 中存储结果。我们对变量进行赋值以存储我们的数据。Python 支持的各种赋值运算符如下所示。等号 (=) 用于将值赋给变量。

```
1. marks1 = 75
2. marks2 = 85
3. marks1 + marks2
输出：
160
```

Python 中的变量名区分大小写。这意味着变量名 *height* 和 *Height* 不相同。

如果一个变量没有被赋值（未定义），当我们尝试使用它时会得到一个错误：

```
1. Marks1
输出：
NameError: name ‘Marks1’ is not defined
```

以下代码将值 10 赋给 my_var，然后将值 20 加到它上面。因此，存储在 my_var 中的结果变为 30。

```
1. my_var = 10
2. my_var+=20
3. my_var
输出：
30
```

在上述代码中，我们在 my_var+=20 中使用了 += 作为赋值运算符，它等同于 my_var=my_var+20。其他算术运算符，如 -、*、/ 等，可以与 = 一起用作赋值运算符。例如，尝试以下代码以观察输出。

```
1. my_var1 = 10
2. my_var2 = 4
3. my_var1**= my_var2
4. my_var1
输出：
10000
```

### 1.2.4 逻辑运算符

逻辑运算符作用于逻辑操作数，这些操作数可以取两个值之一：True 和 False。Python 中使用的逻辑运算符如下所示。

### 1.2.5 比较运算符

比较运算符用于判断两个操作数之间的关系，例如它们是否相等，或者其中一个操作数是否大于另一个操作数，反之亦然。这些运算符返回 True 或 False，在编程中被广泛用于做出决策。比较运算符的详细信息如下所示。

设 x = 6 和 y = -8 为操作数。

**等于 ==：** 它检查两个操作数 x 和 y 是否相等。

```
1. x==y
Output:
False
```

**不等于 !=：** 它检查两个操作数 x 和 y 是否不相等。

```
1. x!=y
Output:
True
```

**大于 >：** 它检查一个操作数是否大于另一个操作数。

```
1. x > y
Output:
True
```

**小于 <：** 它检查一个操作数是否小于另一个操作数。

```
1. x < y
Output:
False
```

**大于或等于 >=：** 它检查一个操作数是否大于或等于另一个操作数。

```
1. x >= y
Output:
True
```

**小于或等于 <=：** 它检查一个操作数是否小于或等于另一个操作数。

```
1. x <= y
Output:
False
```

### 1.2.6 成员运算符

这些运算符用于判断某个特定项或一组项是否存在于一个集合中。成员运算符是 **in** 和 **not in**。

它们用于测试一个值或变量是否在序列（如字符串、列表、元组、集合和字典）中被找到。这些运算符在以下示例中使用。

```
1. x = 'Hello world' # x is a string of characters
2. print('H' in x)   # returns True if 'H' is in x
3. print('Hello' not in x) # returns True if 'Hello' is not present in x
4.
Output:
True
False
```

## 1.3 字符串操作

文本数据包括数字、字母、空格以及特殊字符，如逗号、句点和冒号。Python 使用 *字符串* 数据类型来表示文本。它为我们提供了丰富的资源来操作字符串。

由于计算机使用二进制数工作，它们使用一种称为 *Unicode* 的标准将字符串字符转换为数字。然后这个数字被存储在内存中。例如，字母 A 被转换为其 Unicode 值 65。在 Jupyter 单元格中输入 `ord("A")` 并按 **Enter** 键，可以观察到输出为 65。如果一个十进制数字被表示为文本，其 Unicode 值将与该数字不同。例如，数字 9 的 Unicode 值是 57。在 Python 中，字符串可以通过以下方式指定：

-   将字符括在单引号（‘…’）中
-   将字符括在双引号（“…”）中

在 Python 中，字符串是表示 Unicode 字符的字节数组。单个字符是长度为 1 的字符串。输入以下代码以观察输出。

```
'An example string in single quotes.'

Output:
'An example string in single quotes.'

"A string in double quotes."

Output:
' A string in double quotes.'
```

可以使用 print 语句指定和打印多个字符串。使用逗号分隔不同的字符串。尝试以下代码来打印多个字符串。

```
print( 'Mango', 'and apple', 'are fruits')

Output:
Mango and apple are fruits
```

当我们尝试在用 ‘...’ 括起来的字符串中打印单引号时，会收到错误消息。如果我们尝试在用 “...” 括起来的字符串中打印双引号，也会显示相同的错误消息。

```
print('Why don’t we visit the museum?')

Output:
File "<ipython-input-96-868ddf679a10>", line 1
    print(' Why don’t we visit the museum?')
    ^
SyntaxError: invalid syntax
```

要打印此类字符，我们使用反斜杠 \，称为转义字符。

```
1. print('Why don\'t we visit the museum?.')

Output:
Why don't we visit the museum?
```

print() 函数在输出中省略了包围的引号。可以使用转义字符执行特殊任务。例如，`\t` 在 print 语句中生成制表符，`\n` 生成换行符。

```
print('Why don\'t we visit \t the museum?')

Output:
Why don't we visit    the museum?

print(' Why don\'t we visit \n the museum?')

Output:
Why don't we visit
    the museum?
```

假设我们想使用 print 语句显示一个目录的路径，例如 *C:\new_directory*。由于目录名中的 `\n` 会产生换行，我们将得到一个新行。要忽略换行，我们在目录名的开头使用字母 r，如下所示：

```
print(r'c:\new_directory')

Output:
c:\new_directory
```

运算符 `+` 可用于将字符串连接在一起。

```
1. mystr1 = 'Statistics'
2. mystr2 = 'using'
3. mystr3 = 'Python'
4. mystr1 + mystr2+ mystr3
Output:
'Statistics using Python'
```

## § 字符串索引

在 Python 中，可以使用正索引和负索引来访问字符串元素、单个字符或子字符串。Python 使用的索引如图 1.21 所示。

![](img/5499a8b94540e39d1fffa1dfcf745679_47_0.png)

使用方括号访问字符串元素。例如：

```
1. x = "This is a test string"
2. print(x[0])
Output:
T
```

在 Python 中，索引从 0 开始。要访问字符串的最后一个字符，我们可以写：

```
print(x[-1])
Output:
g
```

可以使用索引从字符串中提取子字符串。这个过程被称为 **字符串切片**。如果 x 是一个字符串，形式为 `x[i1:i2]` 的表达式返回从位置 i1 到 i2 之前（不包括 i2）的 x。指定索引范围以访问字符串的多个字符。

```
1. print(x[0:7])
Output:
This is
```

上述语句返回 x 中从索引 0 到 6 的字符。索引 7 不包含在内。要获取从特定索引到最后一个索引的字符串字符，我们可以输入以下语句。

```
print(x[8:len(x)])

Output:
a test string
```

即使我们省略第一个索引，字符串切片也从字符串的开头开始：`x[:i2]` 和 `x[0:i2]` 给出相同的结果。

如果我们想获取字符串中每隔 k 个字符，我们在字符串索引中指定一个 **步长** 或 **步幅**。步长或步幅指定了字符串字符之间的步长大小。如果我们在字符串索引中添加一个额外的冒号，则设置步长。例如，要从索引 1 到索引 11 检索字符串 x 的每个第二个字符，我们指定步长为 2，如下所示：

```
1. x = 'This is a test string'
2. x[1:12:2]
Output:
'hsi  e'
```

如果我们使用负步长，我们将向后遍历字符串。负步长要求第一个索引大于第二个索引。要从最后一个索引到索引 1 检索字符串字符，我们可以输入以下内容。

```
1. x = 'This is a test string'
2. x[:0:-2]
Output:
'git stas i'
```

请注意，字符串 x 的第一个字符 T 没有显示，因为我们指定了从末尾到 1 的索引范围（不包括索引 0）。当我们编写以下脚本时，会得到不同的输出。

```
1. x = 'This is a test string'
2. x[::-2]
Output:
'git stas iT'
```

要多次复制字符串，我们使用运算符 `*`。要生成字符串 ‘Hello’ 的五个副本，请输入：

```
1. str = 'Hello ' * 5
2. str
Output:
'Hello Hello Hello Hello Hello '
```

在 Python 中，可以使用许多内置方法（函数）来操作字符串。方法 **strip()** 会删除字符串开头或结尾的任何空白字符。

```
1. str1 = "    This is a text string    "
2. print(str1.strip())
Output:
This is a text string
```

要将字符串转换为小写，我们使用方法 **lower()**。

```
1. str2 = "This is a text string"
2. print(str2.lower())
Output:
this is a text string
```

要将字符串转换为大写，我们使用方法 **upper()**。

```
1. str3 = "This is a text string"
2. print(str3.upper())
Output:
THIS IS A TEXT STRING
```

要替换字符串中的字符，我们使用方法 **replace()**。

## 1.4 条件语句与循环

条件语句用于程序中需要做出决策的场景。只有当满足特定条件时，才会执行一段代码块；否则，将运行另一段不同的代码。Python 提供的条件语句包括：

- if，
- elif，以及
- else。

**If** 语句可以单独使用，但 **elif** 和 **else** 语句总是与相应的 **if** 语句配合使用。我们将在以下章节中详细介绍这些语句的细节和用法。

### 1.4.1 If、Elif 和 Else 语句

If 语句是最简单的条件语句。构成一个正确的 if 语句编程命令的语法、符号的正确排列和关键字如下：

```
if(condition):
    Statement1
```

请注意，`if(condition):` 之后的行是缩进的。我们可以在 `Statement1` 之后指定更多缩进的语句。在冒号（`:`）之后缩进量相同的语句是 if 语句的一部分。当 if 语句的条件为 `True` 时，这些语句会运行。如果条件为 `False`，则 `Statement1` 和其他缩进的语句将不会被执行。图 1.22 展示了 if 语句的流程图。

例如，我们想要记录并显示学生在某一特定科目中获得的分数。总分不应超过 100 分。当分数大于 100 时，程序应显示错误或警告。包含 if 语句的 Python 脚本如下所示。

```
student_marks = 90
if(student_marks > 100):
    print("Marks exceed 100.")
```

`if(student_marks>100)` 之后的冒号（`:`）很重要，因为它将条件与语句分隔开。`if(condition)` 内部的条件会被求值。如果条件满足，则返回 `True`，否则返回 `False`。算术、逻辑和条件运算符都可以用来设计条件。

用户输入也可以用来构成条件。例如，可以要求程序的用户输入 `student_marks`，该值可以在 if 语句内部使用。

```
print('Enter marks obtained by a student')
student_marks = int(input())
if(student_marks > 100):
    print("Marks exceed 100.")
```

请注意，`input()` 函数从用户那里获取输入；它将输入保存为字符串。我们使用 `int(input())` 从字符串中获取一个整数。如果我们执行上述程序，并且输入的分数大于 100，我们会得到警告“Marks exceed 100”。如果输入的分数是 100 或更少，则不会显示警告消息。

#### else 语句

**else** 语句总是与一个伴随的 if 语句一起使用，即 **if-else**。if-else 的语法如下。

```
if(condition):
    条件为 True 时执行的缩进语句
else:
    条件为 False 时执行的缩进语句
```

在我们之前关于学生分数的例子中，让我们在 `student_marks` 为 80 或更高时显示消息“Outstanding”。否则显示消息“Not outstanding”。

```
print('Input marks of a student')
student_marks = int(input())
if(student_marks >= 80):
    print("Outstanding")
else:
    print("Not outstanding")
```

**图 1.23：** if-else 语句的流程图。

图 1.23 展示了 if-else 语句的流程图。可以观察到，根据待评估的条件，两段代码块中的一段将被执行。

#### 嵌套决策

为了在多个条件下做出决策，Python 允许我们执行嵌套决策。**if-elif-else** 语句用于实现嵌套决策。继续学生分数的例子，如果学生的分数大于 100 或小于 0，则应显示警告。此外，如果获得的分数是 80 或更高，应显示 *Outstanding*。否则，应显示 *Not outstanding*。

```
print('Enter marks of a student')
student_marks = int(input())
if(student_marks > 100 or student_marks < 0):
    print("Invalid marks.")
elif(student_marks >= 80):
    print("Outstanding")
else:
    print("Not outstanding")
```

请注意，我们在 if 语句内部使用了逻辑运算符 `or` 来组合两个条件。

**图 1.24：** if-elif-else 语句的流程图。

图 1.24 展示了 if-elif-else 语句的流程图。可以观察到，根据待评估的条件，将执行一段代码块。

延伸阅读
更多关于条件语句的信息可以在 https://bit.ly/38exHbQ 找到。

### 1.4.2 For 循环

Python 提供的迭代语句允许我们多次执行一项任务。for 循环用于将一个任务迭代固定次数。for 循环有明确的开始和结束。我们向循环提供一个序列或变量作为输入，这会导致循环执行固定次数。for 循环的语法如下。

```
for loop_variable in sequence:
    要在 for 循环中执行的语句
```

for 循环的流程图如图 1.25 所示。

请注意，要在 for 循环体中执行的 `Statement(s)` 是缩进的。`loop_variable` 在 for 循环内部使用，for 循环运行的次数取决于序列的长度。要实现 for 循环，请输入以下代码。

```
subjects = ["Probability", "Statistics", "Machine Learning", "Data Science", "Artificial Intelligence"]
for k in subjects:
    print(k)

Output:
Probability
Statistics
Machine Learning
Data Science
Artificial Intelligence
```

在这个例子中，"subjects" 是一个包含五个项目的变量。这被用来决定 for 循环的迭代次数。循环运行五次，因为变量 `subjects` 中的项目数量是五。

函数 `range()` 通常在 for 循环中用于生成一个数字序列。例如，`range(5)` 生成从 0 到 4 的数字（五个数字）。以下代码生成前五个数字。

```
for k in range(5):
    print(k)

Output:
0
1
2
3
4
```

我们也可以在 `range()` 函数中指定一个不同于 1 的步长，如下所示。

```
for x in range(3, 12, 3):
    print(x)
Output:
3
6
9
```

在 `range(3, 12, 3)` 中，3 是步长。语句 **break** 和 **continue** 有时在循环内部使用。`break` 语句会终止循环的执行。`continue` 语句会跳过 for 循环中 `continue` 语句之后的所有语句。这两个语句的用法在以下示例中说明。

```
students = ["Adam", "Alice", "Bob", "Emma", "Julia"]

for k in students:
    if k == "Bob":
        continue
    print(k)
    if k == "Emma":
        break
Output:
Adam
Alice
Emma
```

输出中没有打印名字 Bob，因为当 `k` 的值等于 Bob 时，执行了 `continue` 语句。请注意，`print(k)` 语句没有与 if 语句缩进。因此，它不是 if 语句的一部分。此外，代码在打印出名字 Emma 后立即中断。

### 1.4.3 While 循环

while 循环会迭代运行某些语句，直到其条件被满足。while 循环的语法如下。

```
while (condition):
    要在 while 循环中执行的语句
```

例如，要将自然数累加到用户输入的数字，我们使用 while 循环如下：

```
# This program finds the sum of first n natural numbers,
# where the value of n is input by the user.

n = int(input("Input an integer = "))

# initialize variables sum and j (counter)
sum = 0
j = 1
while j <= n:
    sum = sum + j
    j = j+1    # update the counter variable
print("First", n, "natural numbers add up to ", sum)
```

执行此程序时，会要求程序的用户输入一个自然数。如果输入数字 4，则得到总和 10；如果输入数字 10，则返回总和 55。while 循环允许我们在 while 循环内部使用 `break`、`continue` 和 `else` 语句，就像 for 循环一样。图 1.26 展示了 while 循环的流程图。

## § 嵌套循环

一个循环，无论是 `for` 循环还是 `while` 循环，都可以用在另一个循环内部。这就是所谓的嵌套循环，当我们处理二维数据时可以使用它。下面的程序使用了两个 `for` 循环，一个嵌套在另一个内部，来打印两个变量的所有组合。

```
attributes = ["heavy", "wooden", "fast"]
objects = ["chair", "table", "computer"]
for j in attributes:
    for k in objects:
        print(j, k)
```

输出：
```
heavy chair
heavy table
heavy computer
wooden chair
wooden table
wooden computer
fast chair
fast table
fast computer
```

延伸阅读
更多关于迭代语句的信息可以在以下网址找到：
https://bit.ly/2TQeW6j
https://bit.ly/389E68j

## 1.5 Python 中的函数

函数被定义为一段用于执行特定任务的代码。函数在通过其名称调用时执行。Python 允许我们使用关键字 `def` 来定义/创建函数。例如，要定义一个名为 `my_function1` 的函数，我们编写以下代码：

```
def my_function1():
    print("This is a test function")
```

输出：
```
This is a test function.
```

要运行此函数，我们输入其名称。

```
my_function1()
```

输出：
```
This is a test function.
```

函数可以通过在花括号 `( )` 内传递参数或实参来接受一个或多个输入。例如，以下函数接受一个字符串作为其输入。

```
def my_function2(str_in):
    print("This function prints its input that is " + str_in)

my_function2("computer")
my_function2("table")
my_function2("chair")
```

输出：
```
This function prints its input that is computer.
This function prints its input that is table.
This function prints its input that is chair.
```

如果在定义函数时在参数名前添加一个 `*`，则可以将可变大小的输入作为输入/实参传递给函数。因此，该函数能够接收多个输入。以下函数阐述了这个想法。

```
def my_function3(*myfruits):
    print(myfruits[2], "is my favorite fruit.")
my_function3("Mango", "Apple", "Orange") # 3 inputs.
```

输出：
```
Orange is my favorite fruit.
```

```
my_function3("Mango", "Orange","Apricot","Apple" ) # 4 inputs.
```

输出：
```
Apricot is my favorite fruit.
```

当我们使用 `return` 语句时，可以从函数返回数据，如下所示。

```
def mult_by_10(k):
    return 10 * k
print(mult_by_10(2))
print(mult_by_10(-8))
print(mult_by_10(100))
```

输出：
```
20
-80
1000
```

Python 允许我们定义一个没有任何名称的函数。这被称为 **lambda 函数**（匿名函数），它可以接收多个输入参数，但只有一条语句。要定义一个 lambda 函数，我们使用

`lambda *arguments* : *statement*`

为了说明 lambda 函数的创建和使用，我们可以输入以下代码：

```
x = lambda input_number : input_number - 10
print(x(10))
print(x(-10))
print(x(20))
```

输出：
```
0
-20
10
```

上述 lambda 函数从每个输入数字中减去 10。

## 1.6 数据结构

除了常用的数据类型 `int`、`float` 和 `str` 之外，Python 还提供了数据类型来存储来自数字、字母、字母数字、字符串和特殊字符的多个条目的集合。Python 提供的四种常用集合数据类型如下。

- **列表** 是一个可变且有序的集合，允许重复条目。
- **元组** 是一个不可变且有序的集合，也允许重复条目。
- **集合** 是一个无序且无索引的集合，与真实集合一样，禁止重复条目。
- **字典** 是一个可变、无序且带索引的条目集合，禁止重复条目。

以下部分讨论这些数据类型及其用法。

### 1.6.1 列表

列表是一个可变且有序的元素集合。在 Python 中，列表使用方括号指定。例如，要创建一个名为 `item_list` 的列表，输入以下代码：

```
item_list = ["backpack", "laptop", "ballpoint", "sunglasses"]
print(item_list)
```

输出：
```
['backpack', 'laptop', 'ballpoint', 'sunglasses']
```

要访问列表的任何特定元素/项目，我们引用其索引号。例如，要打印列表的第三个项目，我们输入以下代码：

```
print(item_list[2])
```

输出：
```
ballpoint
```

由于 Python 允许负索引，我们可以使用它们来访问列表的元素。例如，以下代码片段打印列表的倒数第三个项目。

```
item_list = ["backpack", "laptop", "ballpoint", "sunglasses"]
print(item_list[-3])
```

输出：
```
laptop
```

要返回第二和第三个列表项，我们输入以下代码。

```
print(item_list[1:3])    # 索引 1 和 2 处的元素，但不包括索引 3 处的元素。
```

输出：
```
['laptop', 'ballpoint']
```

尝试以下操作，并观察输出：

```
print(item_list[:3])    # 返回从开头到 "ball point" 的列表元素

print(item_list[2:])    # 返回从 "ball point" 到最后一个元素的元素

print(item_list[-3:-1])  # 返回从索引 -3 到 -1 的元素
```

特定元素的索引可用于更改该元素的值。例如，要更改 `item_list` 的第二个元素，输入以下内容：

```
item_list[1] = "computer"
print(item_list)
```

输出：
```
['backpack', 'computer', 'ballpoint', 'sunglasses']
```

条件语句可以与列表一起使用。可以使用 `if` 语句和关键字 **in** 来检查列表的元素，如下所示：

```
if "sunglasses" in item_list:
    print("sunglasses is present in the list")
else:
    print("sunglasses is not present in the list")
```

输出：
```
sunglasses is present in the list
```

### 1.6.2 元组

元组是一个不可变且有序的项目集合。在 Python 中，元组使用圆括号 `( )` 指定。以下代码创建一个元组：

```
py_stat = ("Python", "for", "statistics")
print(py_stat)
```

输出：
```
('Python', 'for', 'statistics')
```

元组的元素可以使用 `[ ]` 访问。例如：

```
print(py_stat[2])
```

输出：
```
statistics
```

与列表类似，我们可以使用负索引和索引范围。由于元组是不可变的，一旦创建，元组中存在的值就不会改变。但是，我们可以使用循环来遍历元组的元素。关键字 **in** 可用于确定指定元素是否存在于元组中。方法 `len()` 可以找出元组中存在的项目数量。`+` 运算符可用于将两个或多个元组连接在一起。最后，要删除一个元组，请使用语句 **del py_stat**。

元组方法 **count()** 返回特定值在元组中出现的次数。

```
py_stat2 = ('Python', 'has support for', 'statistics')
print(py_stat2.count('stat'))
print(py_stat2.count('statistics'))
```

输出：
```
0
1
```

元组方法 **index()** 用于在元组中搜索特定值。它返回找到指定值的位置。例如，输入以下代码：

```
print(py_stat2.index('Python'))
print(py_stat2.index('probability'))
```

输出：
```
2
ValueError: tuple.index(x): x not in tuple
```

如果要索引的值在元组中不存在，则会打印 ValueError。

### 1.6.3 集合

集合是一个无索引且无序的项目集合。Python 使用花括号 `{ }` 指定集合。例如，输入以下代码。

```
my_animals = {"cat", "dog", "tiger", "fox"}
print(my_animals)
```

输出：
```
{'dog', 'tiger', 'cat', 'fox'}
```

集合项目没有关联索引，因为集合是无序的。尽管如此，可以使用循环来遍历集合元素。

```
my_animals = {"cat", "dog", "tiger", "fox"}
for x in my_animals:
    print(x)
```

输出：
```
dog
cat
tiger
fox
```

打印的输出没有遵循任何顺序。关键字 **in** 用于检查特定值是否存在于集合中。

### 1.6.4 字典

字典是一种可变、无序且带索引的元素集合。Python 中的字典为每个元素都设有一个键:值对。字典在已知键的情况下检索值。要创建字典，我们使用花括号 `{ }`，并将键:值元素放入这些花括号中，每对之间用逗号分隔。例如，以下代码创建了一个名为 `py_stat_dict` 的字典。

```
1. py_stat_dict = {
2. “name”: “Python”,
3. “purpose”: “Statistics”,
4. “year”: 2020
5. }
6. print(py_stat_dict)
Output:
{‘name’: ‘Python’, ‘purpose’: ‘Statistics’, ‘year’: 2020}
```

字典要求键必须是唯一的、不可变的字符串、数字或元组。另一方面，值可以是任何数据类型，并且可以重复。使用方括号通过键名来访问字典中指定的值。

```
1. print(py_stat_dict['name'])    # accesses value for key 'name'
2. print(py_stat_dict.get('purpose'))  # accesses value for key 'purpose'
Output:
Python
Statistics
```

如果我们尝试访问一个不存在的键，则会显示一条消息：*None*。

```
print(py_stat_dict.get('address'))
Output:
None
```

当我们运行 `print(py_stat_dict['address'])` 时，会得到错误：**KeyError: 'address'**，这表明键 'address' 不存在。可以通过引用其键来更改元素的值，如下所示。

```
1. py_stat_dict["year"] = 2019
2. py_stat_dict
Output:
{'name': 'Python', 'purpose': 'Statistics', 'year': 2019}
```

可以使用 `for` 循环遍历字典；它会返回字典的*键*。

```
1. for k in py_stat_dict:
2.     print(k)
Output:
name
purpose
year
```

也可以返回值。

```
1. for k in py_stat_dict:
2.     print(py_stat_dict[k])
Output:
Python
Statistics
2019
```

使用以下方式也会得到相同的输出：

```
1. for k in py_stat_dict.values():
2.     print(k)
```

要同时访问键和值，我们使用 **items()** 方法，如下所示。

```
1. for x, y in py_stat_dict.items():
2.     print(x, y)
Output:
name Python
purpose Statistics
year 2019
```

要检查一个键是否存在于字典中，我们使用条件 `if` 语句。

```
1. if “year” in py_stat_dict:
2.     print(“‘year’ is one of the valid keys”)
Output:
‘year’ is one of the valid keys
```

我们向字典中添加一个新元素。为此，使用一个新的键，并为该键分配一个值，如下所示。

```
1. py_stat_dict[“pages”] = 300
2. print(py_stat_dict)
Output:
{‘name’: ‘Python’, ‘purpose’: ‘Statistics’, ‘year’: 2019,
    ‘pages’: 300}
```

**pop()** 方法可用于删除特定元素。

```
1. py_stat_dict.pop("year")  # del py_stat_dict["year"] does the same job.
2. print(py_stat_dict)
Output:
{'name': 'Python', 'purpose': 'Data science', 'pages': 300}
```

当我们使用 **del py_stat_dict** 时，关键字 **del** 会删除整个字典。**clear()** 方法会删除字典的所有元素。

```
1. py_stat_dict.clear()
2. py_stat_dict
Output:
{ }
```

**len(dictionary_name)** 方法用于打印字典中存在的键:值对的数量。

```
1. py_stat_dict = {
2. "name": "Python",
3. "purpose": "Statistics",
4. "year": 2020
5. }
6. print(len(py_stat_dict))
Output:
3
```

字典不能通过简单的赋值来复制，例如 **py_stat_dict2 = py_stat_dict**。这是因为 `py_stat_dict2` 只是对原始字典 `py_stat_dict` 的引用。对 `py_stat_dict` 所做的任何更改也会自动应用于 `py_stat_dict2`。要复制字典的元素，我们使用 **copy()** 方法，如下所示。

```
1. py_stat_dict2 = py_stat_dict.copy()
2. print(py_stat_dict)
3. print(py_stat_dict2)
Output:
{'name': 'Python', 'purpose': 'Data science', 'year': 2020}
{'name': 'Python', 'purpose': 'Data science', 'year': 2020}
```

> **延伸阅读**
关于 Python 的详细教程，请参阅：
https://bit.ly/34WfGwY
https://bit.ly/389E68j

## 1.7 用于统计的 Python 库

Anaconda 发行版的 Python 包含适合的包和库，可直接用于统计任务。本书将全程使用以下库：

- 1. NumPy 用于数学函数，
- 2. Pandas 用于数据处理，
- 3. Statistics：Python 的内置统计函数模块，
- 4. Matplotlib 用于可视化和绘图，
- 5. SciPy.stats 模块用于基础和高级统计函数，
- 6. Statsmodels 用于统计模型，
- 7. PyMC 用于贝叶斯建模和推断。

除了 PyMC 库外，所有库都预装在 Anaconda 发行版中。我们将在第 1.7.7 节讨论 PyMC 的安装。这些库的详细信息将在以下各节中给出。

### 1.7.1 用于数学函数的 NumPy

NumPy，即 Numerical Python，是一个支持多维数组和矩阵的 Python 库。它提供了大量的快速数值函数，用于处理这些数组并执行线性代数运算。

在大多数编程语言（包括 Python）中，*数组*用于在变量中存储多个值。数组是一个能够容纳多个值的变量。数组通常用于存储统计数据。在标准 Python 中，列表被用作数组。然而，列表处理速度较慢。如果速度是一个重要因素，我们使用 NumPy 的数组对象，也称为 **ndarray**，它比列表快得多。

要创建和使用 nd 数组，我们首先需要导入 NumPy 库。通常，我们使用别名来引用不同库的名称。NumPy 通常用其定义的别名 `np` 代替。要创建 NumPy 数组，我们输入以下代码。

```
1. import numpy as np
2. my_arr0 = np.array(20)
3. my_arr1 = np.array([10, 20, 30, 40, 50])
4. print(my_arr0)
5. print(my_arr1)
Output:
[20]
[10 20 30 40 50]
```

标量值被视为 0 维数组。标量或 0 维值的数组称为 1 维数组。上述程序中的变量 `my_arr0` 是一个 0 维数组，而变量 `my_arr1` 是一个 1 维数组。

我们可以通过将 1 维数组作为另一个数组的元素来创建 2 维数组。2 维数组用于存储和处理矩阵。

```
1. import numpy as np
2. my_arr2 = np.array([[10, 20, 30, 40], [90, 80, 70, 60]])
3. print(my_arr2)
Output:
[[10 20 30 40]
 [90 80 70 60]]
```

在上述示例中，创建了一个两行四列的矩阵。我们也可以如下创建三维或更高维的 NumPy 数组：

```
1. import numpy as np
2. my_arr3 = np.array([[[10, 20, 30], [40, 50, 60]], [[70, 80, 90], [100, 110, 120]]])
3. print(my_arr3)
Output:
[[[ 10  20  30]
  [ 40  50  60]]

 [[ 70  80  90]
  [100 110 120]]]
```

此代码生成两个矩阵，每个矩阵有两行三列。以下程序在数组上使用了一些 NumPy 数学函数：

```
1. import numpy as np
2. 
3. a = np.array([1,2,3])
4. b = np.array([4,5,6])
5. 
6. print("Addition of a and b :", np.add(a,b))
7. 
8. print("Multiplication of a and b :", np.multiply(a,b))
```

### 1.7.2 用于数据处理的 Pandas

从不同来源获取的统计数据通常是原始形式，需要进行清理和准备，以便进行进一步分析。Pandas 是一个用于数据准备和清理的库。Pandas 主要使用两种数据结构：

1.  **Series**，类似于一个项目列表，以及
2.  **DataFrames**，其作用类似于一个包含多列的表格或矩阵。

Pandas 提供了数据清理功能，例如替换缺失值、连接和合并来自不同来源的数据。我们导入 Pandas 并使用 `pd` 作为其别名。

```python
import pandas as pd
```

**Series：** 类似于一维 NumPy 数组，Series 数据结构能够处理一维数据。然而，与 NumPy 数组不同，它提供了额外的功能来预处理数据。构造函数 `Series()` 用于创建一个 Series 对象。

```python
myseries = pd.Series([-2, -1, 0, 1, 2]) # 注意 Series 中的大写 S
myseries
```

输出：
```
0   -2
1   -1
2    0
3    1
4    2
dtype: int64
```

输出的最后一行 `dtype: int64` 表示我的 Series 的值类型是 64 位整数。

一个 Series 对象包含两个相互关联的数组：索引和值。在上一个程序的输出中，左侧的第一个数组保存数据的索引，而右侧的第二个数组包含 Series 的实际值。

Series 对象可以使用 NumPy 数组生成。除了默认的数字索引外，还可以为值分配描述性索引。以下程序展示了如何使用 NumPy 数组生成一个 Series 对象。

```python
import pandas as pd
import numpy as np

series_list = pd.Series([1,2,3,4,5,6,7,8,9])
series_np = pd.Series(np.array([10,20,30,40,50,60,70,80,90]))

print("A Pandas series list:\n",series_list)
print("\nA Pandas series using numpy array:\n",series_np)

series_index = pd.Series(
    np.array([10,20,30,40,50]),
    index=['a', 'b', 'c', 'd', 'e']
)

print("\nA Pandas series with indexing in letters:\n",series_index)
```

输出：
```
A Pandas series list:
0    1
1    2
2    3
3    4
4    5
5    6
6    7
7    8
8    9
dtype: int64

A Pandas series using a NumPy array:
0    10
1    20
2    30
3    40
4    50
5    60
6    70
7    80
8    90
dtype: int32

A Pandas series with indexing in letters:
a    10
b    20
c    30
d    40
e    50
dtype: int32
```

第 12 行使用了 `pd.Series()` 构造函数中的 `index` 选项，将字母分配为值的索引。

**DataFrame：** Pandas 使用的第二种数据结构 DataFrame，类似于一个二维 NumPy 数组。DataFrame 包含一个有序的列组。每一列包含数值、字符串或布尔值等类型的值。

要创建一个 DataFrame，我们将一个字典传递给构造函数 `DataFrame()`。这个字典由键和相应的值组成。在下面给出的 Python 脚本中，创建了一个名为 `d` 的字典。这个字典被用作 `DataFrame()` 构造函数的输入来创建一个 DataFrame。

```python
d = {'one': pd.Series([1.2, 2.3, 3.4], index=['a', 'b', 'c']),
    'two': pd.Series([1.5, 2.4, 3.2, 4.1], index=['a', 'b', 'c', 'd'])}

df = pd.DataFrame(d)
print("Dataframe from a dict of series is:\n" ,df)

df1 = pd.DataFrame(d, index=['d', 'b', 'a'])
print("Dataframe from a dict of series with custom indexes is:\n" ,df1)
```

输出：
```
Dataframe from a dict of series is:
    one  two
a  1.2  1.5
b  2.3  2.4
c  3.4  3.2
d  NaN  4.1
Dataframe from a dict of series with custom indexes is:
    one  two
d  NaN  4.1
b  2.3  2.4
a  1.2  1.5
```

以下 Python 脚本利用一个字典对象来创建一个 DataFrame，即 `df`。该程序还展示了如何从 DataFrame 中获取数据。

```python
my_dict = {
'name' : ["a", "b", "c", "c", "e"],
'age' : [10,20, 30, 40, 50]
}

df = pd.DataFrame( my_dict,
index = [
"First",
"Second",
"Third",
"Fourth",
"Fifth"])

print("\nThe dataframe is:\n",df)

series_name = df.name
print("\nThe name series is:\n",series_name)

series_age = df.age
# 获取 Series 的平均值
print("\nGetting mean value from a series: ",series_age.mean())

# 获取 Series 的大小
print("\nGetting size of a series: ",series_age.size)

# 获取 Series 中所有唯一的项
print("\nGetting unique values of a series: ",series_name.unique())

# 从 Series 获取一个 Python 列表
print("\nGetting a list of a series: ",series_name.tolist())
```

输出：
```
The dataframe is:
        name  age
First     a   10
Second    b   20
Third     c   30
Fourth    c   40
Fifth     e   50

The name series is:
First     a
Second    b
Third     c
Fourth    c
Fifth     e
Name: name, dtype: object

Getting the mean value from a series: 30.0

Getting the size of a series: 5

Getting the unique values of a series: ['a' 'b' 'c' 'e']

Getting a list of a series: ['a', 'b', 'c', 'c', 'e']
```

### 1.7.3 统计学：Python 的内置模块

Python 提供了一个内置模块，其中包含丰富的函数，用于计算实值数据的统计信息。该模块提供的函数简要列表见表 1.1。

表 1.1：统计模块提供的统计函数。

| 函数名 | 描述 |
|---|---|
| mean() | 计算数据的平均值或算术平均数。 |
| median() | 用于计算数据的中位数或中间值。 |
| mode() | 计算离散或名义数据的单个众数（最常见的值）。 |
| quantiles() | 将数据划分为具有相等概率的区间。 |
| pstdev() | 计算整个总体的标准差。 |
| pvariance() | 计算整个总体的方差。方差是标准差的平方。 |
| stdev() | 计算从总体中抽取的样本的标准差。 |
| variance() | 计算从总体中抽取的样本的方差。 |

样本的标准差/方差与整个总体的标准差/方差之间存在细微差别。在计算样本的统计量时，我们除以 (N-1)，其中 N 代表数据点的数量。然而，在计算总体方差和标准差的情况下，我们除以 (N)。因此，我们得到的结果略有不同。这在以下 Python 脚本中连同其他统计量一起进行了说明：

```python
import numpy as np
import statistics as st

raindata = [2, 5, 4, 4, 0, 2, 7, 8, 8, 8, 1, 3]

# 平均值
print("mean = ", st.mean(raindata))

# 中位数
print("median = ",st.median(raindata))

# 众数
print("mode = ",st.mode(raindata))

# 总体方差
print("pvariance = ", st.pvariance(raindata))

# 总体标准差
print("pstdev = ", st.pstdev(raindata))

# 样本方差
print("variance = ", st.variance(raindata))

# 样本标准差
print("stdev = ", st.stdev(raindata))
```

输出：
```
mean =  4.333333333333333
median =  4.0
mode =  8
pvariance =  7.555555555555555
pstdev =  2.748737083745107
variance =  8.242424242424242
stdev =  2.8709622502610936
```

请注意，我们得到 `pstdev = 2.75` 和 `stdev = 2.87`。函数 `st.mode()` 给出数据中出现次数最多的数据点。

数据集。如果不存在唯一的众数，此函数会返回错误。

### 1.7.4 用于可视化和绘图的 Matplotlib

通常，我们希望绘制数据集及其重要统计量，以便更好地理解数据的分布情况。Matplotlib 是一个 Python 库，它为我们提供了各种交互式工具来绘制数据。以下示例绘制了一个给定的数据集及其均值、中位数和众数：

```python
import matplotlib.pyplot as plt
import statistics as st

month_names = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
months = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]

fig, ax = plt.subplots(nrows=1, ncols=1)

ax.set_title("Measures of Center")
ax.set_xlabel("Month")
ax.set_ylabel("Number of times it rained")

ax.scatter([1,2,3,4,5,6,7,8,9,10,11,12], raindata)

plt.xticks(np.arange(12)+1, month_names, color='black')

# draw points for mean, median, mode
ax.plot([st.mean(raindata)], [st.mean(raindata)], color='r', marker="o", markersize=15)
ax.plot([st.median(raindata)], [st.median(raindata)], color='g', marker="o", markersize=15)
ax.plot([st.mode(raindata)], [st.mode(raindata)], color='k', marker="o", markersize=15)

# Annotation
plt.annotate("Mean", (st.mean(raindata), st.mean(raindata)+0.3), color="r")
plt.annotate("Median", (st.median(raindata), st.median(raindata)-0.7), color="g")
plt.annotate("Mode", (st.mode(raindata), st.mode(raindata)-0.7), color="k")

plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_84_0.png)

### 1.7.5 用于统计函数的 SciPy.stats 模块

SciPy.stats 是一个 Python 模块，除了包含大量统计函数外，还包含多种概率分布。为了生成汇总统计量，我们首先导入 scipy.stats。以下脚本打印了多种统计量：

```python
import scipy.stats as stats
import numpy as np

# Statistical functions applied on an array of data

c = np.array([5, 2, 5, 6, 3, 4, 2, 8, 7])

all = stats.describe(c)
gmean = stats.gmean(c)
hmean = stats.hmean(c)
mode = stats.mode(c)
skewness = stats.skew(c)
iqr = stats.iqr(c)
z_score = stats.zscore(c)

print("\nDescribe\n", all)
print("\nGeometric mean\n", gmean)
print("\nharmonic mean\n", hmean)
print("\nMode\n", mode)
print("\nSkewness\n", skewness)
print("\nInter Quantile Range\n", iqr)
print("\nZ Score\n", z_score)
```

输出：
Describe
DescribeResult(nobs=9, minmax=(2, 8), mean=4.666666666666667, variance=4.5, skewness=0.12962962962962918, kurtosis=-1.1574074074074074)

Geometric mean
4.196001296532889

harmonic mean
3.722304283604136

Mode
ModeResult(mode=array([2]), count=array([2]))

Skewness
0.12962962962962918

Inter Quantile Range
3.0

Z Score
[ 0.16666667 -1.33333333  0.16666667  0.66666667 -0.83333333 -0.33333333 -1.33333333  1.66666667  1.16666667]

Scipy.stats 为我们提供了大量的随机变量以及离散和连续概率分布。

```python
import scipy.stats as stats
from scipy.stats import norm
from scipy.stats import uniform

# Generation of random variables
a = norm.rvs(size=5)
print(a)
b = uniform.cdf([0, 1, 2, 3, 4, 5], loc=1, scale=4)
print(b)
```

输出：
[-0.58508956  1.96115496  1.04615577 -0.0938734   0.91089162]
[0.   0.   0.25 0.5  0.75 1.  ]

我们将在第 3 章详细讨论随机变量和概率分布。

### 1.7.6 用于统计模型的 Statsmodels

Python 模块 statsmodels 提供了众多统计函数，用于创建统计模型并评估其性能。该模块还提供了一系列统计检验，用于探索给定的数据集。

在 statsmodels 中，我们可以使用公式或数组对象来指定统计模型的详细信息。以下是一个使用普通最小二乘法生成回归模型的示例：

```python
import numpy as np
import statsmodels.api as sm

# Generate artificial data (2 regressors + constant)
nobs = 100

X = np.random.random((nobs, 2))
X = sm.add_constant(X)

beta = [1, .1, .5]

e = np.random.random(nobs)

# Dot product of two arrays
y = np.dot(X, beta) + e

# Fit regression model
results = sm.OLS(y, X).fit()

# Inspect the results
print(results.summary())
```

输出：
OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.079
Model:                            OLS   Adj. R-squared:                  0.060
Method:                 Least Squares   F-statistic:                     4.155
Date:                Fri, 04 Sep 2020   Prob (F-statistic):              0.0186
Time:                        22:18:38   Log-Likelihood:                -25.991
No. Observations:                 100   AIC:                             57.98
Df Residuals:                      97   BIC:                             65.80
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          1.6532      0.088     18.781      0.000       1.478       1.828
x1             0.0062      0.120      0.052      0.959      -0.233       0.245
x2             0.3266      0.114      2.856      0.005       0.100       0.553
==============================================================================
Omnibus:                       71.909   Durbin-Watson:                   2.124
Prob(Omnibus):                  0.000   Jarque-Bera (JB):                7.872
Skew:                          -0.133   Prob(JB):                       0.0195
Kurtosis:                       1.651   Cond. No.                         5.72
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

代码的输出描述了与回归模型相关的许多统计量。读者可能对输出中的许多术语不熟悉。然而，在现阶段，理解统计模型的微小细节并不是非常重要。我们将在本书的后续章节中重新讨论这些概念。然而，认识到 statsmodels 库的强大功能是很重要的。

### 1.7.7 用于贝叶斯建模的 PyMC

PyMC3 是一个专门为贝叶斯统计建模和机器学习设计的 Python 包。该包利用马尔可夫链蒙特卡洛和变分算法来创建/训练那些难以用其他方法创建的统计模型。

为了执行贝叶斯统计中经常需要的微分以及计算优化，PyMC3 依赖于另一个 Python 库 Theano。

PyMC 不是 Anaconda 发行版的一部分。因此，我们必须手动安装它。要将 PyMC 安装到 Anaconda 发行版中，我们从 Windows 开始菜单打开 Anaconda 提示符。在提示符中，我们输入以下命令。

```
conda install m2w64-toolchain
```

工具链安装完成后，我们会收到一条“done”的消息。接下来，我们输入以下命令来安装该软件包的最新版本 pymc3。

```
conda install -c conda-forge pymc3
```

我们还需要安装另一个 Python 库 Theano，它是 PYMC3 的依赖项。

```
conda install theano pygpu
```

根据网速，安装此包需要一段时间。

如果安装的 PyMC 包无法工作，我们可能需要通过输入以下命令安装 xarray 依赖项：

```
pip install xarray==0.16.0
```

构建贝叶斯模型的一个关键步骤是描述概率模型。在这个过程中，我们将可以由某些参数描述的统计分布分配给模型中的未知量。因此，PyMC3 提供了广泛的预定义概率分布，用于构建贝叶斯模型。例如，要定义一个具有正态或高斯概率的变量，我们将其指定为 Normal 的一个实例。

```python
with pm.Model():
    x = pm.Normal('x', mu=0, sigma=1)
```

PyMC3 功能的详细信息超出了本章的范围。我们将在第 8 章详细讨论贝叶斯建模。

> 延伸阅读
更多关于 Python 及其常用函数的信息可以在 https://bit.ly/3oQ6LFc 找到

> 动手实践
为了测试你对本章所介绍概念的理解，请完成以下练习。

## 1.8 练习题

**问题 1：**

当我们必须仅基于一个条件做出决策时，通常使用哪种语句？

- A. If 语句
- B. else 语句
- C. For 循环
- D. A 和 B 都是

**问题 2：**

当我们需要迭代执行一段代码固定次数时，通常使用哪种语句？

- A. If 语句
- B. else 语句
- C. For 循环
- D. A 和 B 都是

**问题 3：**

如果我们输入 `19 / 3`，输出会是什么？

- A. 6
- B. 6.333333333333333
- C. 1
- D. 未给出

**问题 4：**

如果我们输入 `17 // 4`，输出会是什么？

- A. 4
- B. 1
- C. 4.25
- D. 68

**问题 5：**

如果我们输入 `45 % 7`，输出会是什么？

- A. 6
- B. 3
- C. 6.428571428571429
- D. 未给出

**问题 6：**

如果我们输入以下代码，输出会是什么？

```
word = 'Python'
word[1]
```

- A. 'P'
- B. 'p'
- C. 'y'
- D. 'Y'

**问题 7：**

如果我们输入以下代码，输出会是什么？

```
word = 'Python'
word[-2]
```

- A. 'n'
- B. 'o'
- C. 'h'
- D. 'P'

**问题 8：**

如果我们运行以下代码并输入 80 作为学生成绩，输出会是什么？

```
1. print('Input marks of a student')
2. student_marks = int(input())
3. if(student_marks > 100 or student_marks < 0):
4.     print("Marks exceed 100.")
5. elif(student_marks >= 80):
6.     print("Excellent")
7. else:
8.     print("Not excellent")
```

- A. 不会打印任何内容
- B. Not excellent
- C. Excellent
- D. Marks exceed 100.

**问题 9：**

假设我们运行了以下代码片段。

```
1. mybirds = ["Parrot", "Sparrow", "Crow", "Eagle"]
2. mybirds.insert(1, 'Crow')
3. mybirds
```

结果会是什么？

- A. ['Parrot', 'Sparrow', 'Crow', 'Eagle']
- B. ['Parrot', 'Sparrow', 'Crow', 'Crow', 'Eagle']
- C. ['Parrot', 'Crow', 'Sparrow', 'Crow', 'Eagle']
- D. ['Crow', 'Parrot', 'Sparrow', 'Crow', 'Eagle']

**问题 10：**

如果我们运行了以下代码片段，结果会是什么？

```
1. mybirds = ["Parrot", "Sparrow", "Crow", "Eagle"]
2. mybirds.remove("Pigeon")
3. mybirds
```

- A. ['Parrot', 'Sparrow', 'Crow', 'Eagle']
- B. ['Parrot', 'Sparrow', 'Crow', 'Eagle', 'Pigeon']
- C. 将显示错误消息
- D. 未给出

# 2 概率入门

## 2.1 概率的定义

统计过程和测量通常是不确定的，因为结果无法精确预测。在收集统计数据的过程中，我们通常假设存在一个真实值，它位于我们所做的测量范围内。这意味着在收集数据时存在不确定性。通常，我们的目标是在不确定性下找到对测量数据的最佳估计。

为了衡量统计过程和事件的不确定性，我们借助于常用于描述不确定量的概率理论。我们将在本章后续部分解释概率的概念。

在许多情况下，我们必须根据事件发生的可能性来描述它。例如，天气预报告诉我们特定某天下雨的可能性。在体育分析中，一支球队获胜的概率会在实际比赛之前或期间给出。

概率的定义是一个哲学辩论的主题。概率是一个介于 0 到 1 之间的单一数字。事件概率的高值表明该事件发生的可能性更大。

在输出为随机的可重复实验中，例如抛硬币或从一副牌中抽牌，一个理想事件发生的概率可以定义为期望结果的数量除以实验所有重复的总结果数。

例如，当我们抛一枚均匀的硬币时，两种结果——正面或反面——都可能发生。得到正面的机会等于得到反面的机会。我们说正面和反面的概率各为 0.5。

在另一个抛硬币三次的实验中，我们可能得到八种可能结果中的一种：HHH、HHT、HTH、HTT、THH、THT、TTH 或 TTT。这里，H 和 T 分别代表正面和反面。得到特定结果（例如，全部正面 HHH）的概率是 8 种结果中的 1 种。数值上，我们报告概率为 1/8 或 0.125。当进行此类实验时，特定结果发生的可能性可能与计算不符。

有两个对立的派别对概率概念有不同的解释。其中一个派别被称为**频率学派**，他们将概率解释为在实验一次又一次重复的情况下，某一结果发生的**相对频率**。这在某种程度上是概率的客观观点，因为基本假设是实验的重复。上述实验中的概率计算遵循频率学派的方法。

第二个主要派别，也被称为**贝叶斯学派**，将概率解释为对事件的**信念程度**。这种信念程度通常基于对事件的专家知识，该知识来自先前实验的结果，并由**先验**概率分布表示。先验与**似然**函数的结合产生**后验**概率分布，该分布结合了所有信息以获得事件作为信念程度的概率。这种对概率的理解相当主观，它不同于频率学派的解释。我们将在同一章讨论贝叶斯定理时深入探讨贝叶斯解释的细节。

## 2.2 一些重要定义

在统计研究或实验中，要测量的量被称为**随机变量**。观察是实验的一个特定结果。从研究中收集的众多观察构成了**数据**，而实验所有可能结果的集合称为**总体**。

实际上，我们无法观察整个**总体**。作为替代，我们取一个**样本**，即总体的一小部分。我们试图以能够代表整个总体的方式从总体中获取样本。因此，我们进行随机抽样，其中总体的所有成员被纳入样本的可能性是相等的。

例如，如果我们要进行一项关于人们在线时间的调查，我们将选择并观察一些个体。这个人群子集可能为我们提供一个有偏差的总体样本，从这样的调查中获得的结果将无法推广到整个总体。因此，收集一个具有代表性且规模相当大的样本非常重要。

## 2.3 样本空间与事件

统计实验的结果通常是随机的。概率理论被用来研究统计实验的随机行为。实验所有可能结果的集合构成了该实验特有的**样本空间**。我们通常用 $S$ 表示样本空间。作为 $S$ 结果的一个元素用 $s$ 表示。选择样本空间是为了从实验的一次运行中获得一个结果。样本空间可以是有限的或无限的。

例如，如果我们掷一个骰子，我们会得到 1 到 6 中的一个数字。该实验的样本空间为：

$S = \{1, 2, 3, 4, 5, 6\}$。

再举一个例子，抛两次硬币将构成以下样本空间：

$S = \{HH, HT, TH, TT\}$。

我们可以从稍微不同的角度看待上述实验。例如，当我们对正面数量感兴趣时，样本空间将为：

$S = \{0, 1, 2\}$。

所有上述样本空间都是**可数有限**的。

从指定时间点到特定事件发生的时间称为生存时间。例如，从蜜蜂出生开始的生存时间（以小时为单位）具有以下样本空间：

$S = \{0, 1, 2, 3, 4, ...\}$

实际上，这个生存时间存在一个上限，但我们事先并不知道它。因此，我们将所有非负整数都包含在样本空间中。这是一个**可数无限**样本空间的例子。最后，灯泡的寿命可以是任何正实数，其样本空间为：

$S = [0, \infty)$，

其中 [ 表示集合包含 0，而 ) 表示集合不包含无穷大 $\infty$。这是一个**不可数无限**样本空间的例子，因为灯泡可能的生存时间可以是任何正实数。

**事件**是样本空间的一个子集。样本空间的空子集被称为**空事件**。整个样本空间是另一种类型的事件。只包含样本空间中单个元素的事件称为**基本事件**，而由样本空间中多个结果构成的事件称为**复合事件**。

在抛硬币两次的例子中，我们定义一个没有出现正面的事件：$E = \{0\}$。

这构成了一个基本事件。另一方面，定义一个最多出现一次正面的事件，则构成一个复合事件，其样本空间如下：

$E = \{0, 1\}$。

事件可以像我们组合不同集合那样组合在一起。例如，在掷骰子时，事件 1，$E_1$，可以定义为得到奇数，事件 2，$E_2$，可以定义为得到小于 4 的数字。

$E_1 = \{1, 3, 5\}$。

$E_2 = \{1, 2, 3\}$。

事件 $E_1$ 和 $E_2$ 的**交集**是另一个事件 $E_3$，即小于 4 的奇数。

$$E_3 = E_1 \cap E_2 = \{1, 3\}$$

此外，还可以定义事件的**并集**。例如，我们定义 $E_4$ 为结果是奇数或小于 4 的事件。

$$E_4 = E_1 \cup E_2 = \{1, 2, 3, 5\}.$$

适用于集合论的定律同样适用于事件。这些定律包括交换律、结合律和分配律。

不同事件之间的关系通常用逻辑图或集合图来图形化表示，这种图称为**维恩图**。事件用封闭曲线（如圆）表示的区域来展示。

圆内的点表示事件的元素，而圆外的点表示样本空间中不在该事件内的元素。例如，同时属于事件 $E_1$ 和 $E_2$ 的所有元素的集合，即 $E_1$ 和 $E_2$ 的交集，在维恩图中显示为重叠区域。图 2.1 显示了两个事件的交集，即棕色高亮区域。

![](img/5499a8b94540e39d1fffa1dfcf745679_99_0.png)

**图 2.1：** 显示两个事件 $E_1, E_2$ 交集的维恩图。

图 2.2 将两个事件的并集描绘为高亮区域。

![](img/5499a8b94540e39d1fffa1dfcf745679_100_0.png)

**图 2.2：** 显示两个事件 $E_1, E_2$ 并集的维恩图。

通常，当两个事件有重叠时，我们计算它们并集的概率为：

$P(E_1 \cup E_2) = P(E_1) + P(E_2) - P(E_1 \cap E_2)$。

从 $P(E_1) + P(E_2)$ 中减去 $P(E_1 \cap E_2)$ 或交集的概率，是因为 $P(E_1)$ 和 $P(E_2)$ 的和包含了两次公共区域。

不相交或互斥事件没有来自样本空间的任何公共元素。图 2.3 用维恩图显示了两个不相交事件。

![](img/5499a8b94540e39d1fffa1dfcf745679_100_1.png)

**图 2.3：** 显示两个不相交或互斥事件的维恩图，它们没有样本空间的任何公共元素。

## 2.4 概率公理

通常，我们使用集合来理解从样本空间中抽取的事件。集合论也可用于理解概率论。基于集合论，可以推导出一些关于概率的命题。这些命题被称为概率公理，其中公理是其真实性不言自明的命题。这些公理如下：

1.  $P(S) = 1$。
    样本空间 $S$ 中所有可能结果中至少有一个发生的概率为 1。或者，当进行一个实验时，该实验样本空间中的某些事件总会发生。

2.  $P(E) \geq 0$
    如果 $E$ 是一个事件（$S$ 的子集），其概率等于或大于零。

3.  对于互斥或不相交事件 $E_1$ 和 $E_2$，$P(E_1 \cup E_2) = P(E_1) + P(E_2)$。
    符号 $\cup$ 表示集合的并集。我们可以将其重新定义为：如果 $E_1$ 和 $E_2$ 没有共同点，即它们是互斥的，那么 $E_1$ 或 $E_2$ 发生的概率等于 $E_1$ 发生的概率加上 $E_2$ 发生的概率。

## 2.5 通过计数计算概率

统计实验及其使用的数据通常具有随机性元素。我们采用概率论作为基础来理解这种随机行为。

频率统计将概率解释为相对频率。在这种解释中，概率是为那些可以在相似条件下重复进行的实验中的事件定义的。

频率方法将事件的概率解释为事件发生的次数与实验运行总次数的比率，前提是实验在相同条件下运行了大量次数。概率也可以定义为长期比例，即事件发生次数与实验总运行次数（一个很大的数）的比率。

在这种情况下，我们计算要找概率的事件的发生次数。从数学上讲，事件 $E$ 的概率 $p$ 定义为：

$$p = \lim_{n \to \infty} \frac{m}{n}$$

其中 $m$ 是事件 $E$ 在 $n$ 次重复实验中发生的次数。概率的频率解释通常被大多数统计学家所接受。然而，这种解释的问题在于它假设实验是可重复的。对于许多只发生一次的真实世界自然事件，例如特定地理区域第二天降雨的发生，这种解释就失效了。

为了通过计数计算概率，让我们考虑一个实验。假设抛掷一枚公平的硬币两次。该实验的样本空间为：

$$S = \{HH, HT, TH, TT\}$$

在等可能结果的假设下，每个结果的概率为 ¼。我们将事件 *A* 定义为得到两个反面，事件 *B* 定义为第二次抛掷得到正面，如下所示：

*A* = {TT} 且
*B* = {HH, TH}。

两个事件的概率可以给出为：

*P*(*A*) = *A* 发生的次数 / 结果总数
*P*(*A*) = 1/4
*P*(*B*) = *B* 发生的次数 / 结果总数
*P*(*B*) = 2/4

在另一个例子中，进行了大量次统计实验。从实验中获得的数据总结在下表中。根据收集到的样本数据，下一次实验结果为 5 的合理概率估计是多少？

| 结果 | 频数 | 相对频率 |
| :---: | :---: | :---: |
| 1 | 200 | 0.0513 |
| 2 | 100 | 0.0256 |
| 3 | 900 | 0.2307 |
| 4 | 500 | 0.1282 |
| 5 | 1200 | 0.3077 |
| 6 | 500 | 0.1282 |
| 7 | 200 | 0.0513 |
| 8 | 300 | 0.0769 |

频率方法通过计算相对频率来计算事件的概率，相对频率是通过将事件发生的频数除以实验的总运行次数得到的。

尽管上表中给出的数据有限，我们仍然可以估计结果 5 发生的概率。结果 5 的相对频率是数字 1,200 除以实验的总运行次数，即 3,900。因此，我们对结果 5 的概率估计约为 1200/3900≈0.30。在 Python 中，我们输入以下代码。

```python
# Calculating probability of events

# Sample Space
num_cards = 52

# Favorable Outcomes
num_aces = 4

num_hearts = 13
num_diamonds = 13

# Divide favorable outcomes by the total number of
# elements in the sample space
prob_ace = num_aces / num_cards

prob_red_card = (num_hearts + num_diamonds) / num_cards

# Print probability rounded to two decimal places
print('The probability of getting an ace =', round(prob_ace, 3))
print('The probability of getting a red card =', round(prob_red_card, 3))

# to print the probability in percentage
prob_ace_percent = prob_ace * 100
```

## 2.6 多个事件概率的组合

让我们定义事件 A 和事件 B：

- **事件 A：** 外面在下雨。假设今天下雨的概率为 40%。事件 A 的概率为 P(A) = 0.4。
- **事件 B：** 某人需要外出。假设此人外出的概率为 30%。事件 B 的概率为 P(B) = 0.3。

**联合概率：** 假设两个事件同时发生的概率为 0.2 或 20%。它被写作 P(A and B) 或 P(A∩B)，被称为 A 和 B 的联合概率。符号 ∩ 表示事件的交集。

## 2.7 条件概率与独立事件

假设我们想知道在已知此人外出的情况下，下雨的概率或可能性。在已知此人外出的情况下下雨的概率就是**条件概率**，记作 $P(A|B)$。

条件概率可以通过考虑一个缩小的样本空间来理解，即当其中一个事件（在我们这里是 $B$）已经发生时。由于我们确定 $B$ 已经发生，我们不需要在整个样本空间中寻找来计算条件概率 $P(A|B)$。因此，我们是在 $B$ 已经发生的条件下，寻找 $A$ 和 $B$ 交集的概率。数学上可以表示为：

$$P(A|B) = P(A \cap B) / P(B)$$
$$= 0.2/0.3 = 0.66 = 66.6\%.$$

有些事件依赖于其他事件。例如，设事件 $A$ 为“购买彩票”，事件 $B$ 为“中奖”。事件 $B$ 依赖于事件 $A$，因为不购买彩票就无法中奖。

相反，如果两个事件中一个的发生不影响另一个事件的发生，则称这两个事件是**独立的**。例如，掷骰子和抛硬币是两个独立事件，因为这些事件可以以任何顺序发生，并且一个事件的发生不影响另一个事件的发生。

因此，对于任意两个独立事件 $A$ 和 $B$，在事件 $B$ 已经发生的情况下事件 $A$ 的概率 $P(A|B)$ 为：

$$P(A|B) = P(A)$$

在事件 $A$ 已经发生的情况下事件 $B$ 的概率 $P(B|A)$ 为：

$$P(B|A) = P(B)$$

$$P(A \cap B) = P(A|B) P(B) = P(A) P(B)$$

从最后一个表达式可以明显看出，对于独立事件，两个事件的联合概率等于各个事件概率的乘积。

为了确定事件是依赖的还是独立的，我们进行一些简单的测试。

- 如果两个事件发生的顺序很重要，那么其中一个事件就依赖于另一个事件。例如，停车和拿停车票是依赖事件。
- 如果事件的顺序不重要，我们检查一个事件的发生是否影响第二个事件的结果。如果是，则事件是依赖的；否则，事件是独立的。

从一副 52 张的牌中抽取一张牌，将其放回牌堆，然后从同一副牌中再抽取一张牌，这构成了两次独立的抽牌事件。由于我们将牌放回，我们没有改变任何东西。抽到第一张牌的概率是 1/52，抽到第二张牌的概率也是 1/52。

然而，如果我们抽一张牌，然后**不放回**第一张牌再抽另一张牌，那么抽到第一张牌的概率是 1/52，抽到第二张牌的概率是 1/51，因为第二次抽取是从 51 张牌中抽取，而不是 52 张。这是依赖事件的一个例子。

![](img/5499a8b94540e39d1fffa1dfcf745679_108_0.png)

**图 2.4：** 联合概率和条件概率的解释。

我们在 Python 中实现这些概念如下。

```python
### 独立事件和依赖事件的概率

# 样本空间
total_cards = 52
cards_drawn = 1
# 当第一次抽出的牌未放回时剩余的牌数
rem_cards = total_cards - cards_drawn

# 计算在有放回的情况下，第一次抽到皇后后抽到国王的联合概率
num_queens = 4
num_kings = 4
prob_king1 = num_kings / total_cards
prob_queen1 = num_queens / total_cards

# 事件交集的概率
prob_king_and_queen1 = prob_king1 * prob_queen1

# 确定在无放回的情况下，第一次抽到皇后后抽到国王的联合概率
prob_king2 = num_kings / rem_cards
prob_queen2 = num_queens / total_cards

# 事件交集的概率
prob_king_and_queen2 = prob_king2 * prob_queen2

# 打印每个概率
print('抽到国王的概率与抽到皇后的概率的乘积 = ',round(prob_king1 * prob_queen1,5))
print('在有放回的情况下，第一次抽到皇后后抽到国王的概率 = ',round(prob_king_and_queen1,5))
print('在无放回的情况下，第一次抽到皇后后抽到国王的概率 = ',round(prob_king_and_queen2,5))
```

输出：
抽到国王的概率与抽到皇后的概率的乘积 =  0.00592

在有放回的情况下，第一次抽到皇后后抽到国王的概率 =  0.00592

在无放回的情况下，第一次抽到皇后后抽到国王的概率 =  0.00603

上述例子表明，如果第一次抽出的牌被放回，然后从牌堆中再抽一张牌，那么这两个事件就变成了相互独立的。两个概率的乘积等于在有放回的情况下第一次抽到皇后后抽到国王的概率。输出的最后一行显示了不同的概率值，因为第一张牌没有被放回。

## 2.8 贝叶斯定理

除了 $P(A|B)$，还有一个与事件相关的条件概率：在已知 $A$ 已经发生的情况下事件 $B$ 发生的概率，即 $P(B|A)$。**贝叶斯定理**将一个条件概率转换为另一个条件概率。因为

$$P(A \cap B) = P(A|B) P(B)$$

并且

$$P(A \cap B) = P(B|A) P(A).$$

将这两个等式联立，我们得到

$$P(B|A) = [ P(A|B) P(B) ] / P(A).$$

对于第 2.7 节中定义的事件 A 和 B，

$$P(B|A) = (0.66)(0.3)/0.4$$
$$= 0.495 = 49.5\%.$$

回想一下，我们在第 2.7 节中计算出 $P(A|B) = 0.66 = 66.6\%$。从这个例子可以明显看出，通常 $P(A|B)$ 不等于 $P(B|A)$。

贝叶斯定理通常在我们拥有数据并希望从数据中找出一些未知参数时使用。假设事件 $A$ 代表数据，事件 $B$ 代表需要从数据中估计的某个未知参数。我们可以将贝叶斯定理中使用的概率解释如下。

- **P(B)**：事件 $B$（有时称为未知参数或假设）的概率，与数据无关。这被称为 $B$ 的**先验**概率或无条件概率。
- **P(A)**：数据的概率，与事件 $B$ 无关。这被称为**证据**。
- **P(A|B)**：在假设或假定参数 $B$ 为真的情况下数据 $A$ 的概率。这被称为数据 $A$ 在假设 $B$ 条件下的**似然**。
- **P(B|A)**：在数据 $A$ 的情况下事件 $B$ 的概率。这被称为**后验**概率。通常，我们感兴趣的是找出这个概率。

重要的是要认识到，如果一个条件概率被用作似然函数，那么另一个条件概率就是后验概率。使用 $P(B|A)$ 作为似然函数会使 $P(A|B)$ 成为后验概率。

## 2.9 将概率计算为信念程度

在概率的贝叶斯解释中，概率被计算为信念程度。假设在雨季，某个地理区域的某个月份大部分日子都在下雨。该地区的居民相信下雨天的概率是 80% 或 0.8。这成为了基于居民信念程度的先验概率。我们写作，

*P(下雨天 = 真) = 0.8*，

其中，随机选择的一天会下雨的信念程度为 80%，这是在没有任何其他证据或数据的情况下，下雨天的先验概率。

需要指出的是，信念程度表示在我们实际观察事件之前，特定事件发生的概率。显然，当我们观察到实际结果或事件时，事件的先验概率可能会改变。换句话说，证据的存在可能导致我们对事件的信念程度发生变化。这意味着从先验概率、似然和证据会改变我们的信念，这可能在后续类似类型的实验中被使用。

举一个实际的例子，我们可能想计算一个肥胖患者患有心脏病的概率。

- 我们将事件 $A$ 定义为“患者患有心脏病”。根据以往经验和从不同医院收集的数据，据信有 15% 的患者患有心脏病，即 $P(A) = 0.15$。
- 我们将事件 $B$ 定义为“患者肥胖”。根据过去收集的数据，我们相信有 10% 的患者是肥胖的，即 $P(B) = 0.1$。
- 假设我们从医院测试数据中得知，被诊断患有心脏病的患者中有 20% 是肥胖的，即 $P(B|A) = 0.2$。已知患者患有心脏病，其肥胖的概率为 20%。$P(B|A)$ 被称为似然函数。
- 现在，我们感兴趣的是找出如果患者肥胖，其患有心脏病的概率，即 $P(A|B)$。这个在证据（肥胖）存在下的新概率被称为后验概率。它使用贝叶斯定理计算如下：

```
$P(A|B) = P(B|A) \times P(A) / P(B)$
$P(A|B) = 0.2 \times 0.15 / 0.1 = 0.3$。
```

这意味着，如果一个患者是肥胖的，他们患有心脏病的几率是 0.3 或 30%，而根据过去收集的数据，在没有证据的情况下，几率是 15%。因此，一个事件的证据存在改变了另一个事件的后验概率。

```
# 将概率计算为信念程度
# 计算患者肥胖时患心脏病的概率

# 定义一个函数，根据给定的 P(A), P(B), P(B|A) 求出 P(A|B)
def bayes_rule(p_a, p_b, p_b_over_a):
    # 计算 P(A|B)
    p_a_over_b = (p_b_over_a * p_a) / p_b
    return p_a_over_b


### 测试使用贝叶斯规则从先验概率得到后验概率的函数
p_a = 0.15
p_b_over_a = 0.2
p_b= 0.1

# 计算后验概率 P(A|B)
p_a_over_b = bayes_rule(p_a, p_b, p_b_over_a)
# 总结
print('The posterior probability P(A|B) = %.1f%%' % (p_a_over_b * 100))
Output:
The posterior probability P(A|B) = 30.0%
```

在第 5 到 8 行，我们定义了一个名为 bayes_rule() 的函数，它接受给定的概率 P(A)、P(B) 和 P(B|A) 作为输入，并产生 P(A|B) 作为输出。第 12 到 19 行测试了我们的函数。我们定义了 P(A)、P(B) 和 P(B|A) 的任意值，并在 print 语句中调用了函数 bayes_rule()。请注意，我们使用了字符串格式化运算符 % 为 %.1f%%，它指定了要打印的浮点数的格式。此格式应用于 (p_a_over_b * 100) 返回的浮点数，以按照 .1f 指定的精度给出一位小数的结果。

## 要求

本章介绍的 Python 脚本是使用 Jupyter notebook 执行的。因此，要实现这些 Python 脚本，你应该安装 Jupyter notebook。由于 Jupyter notebook 具有内置库，我们不需要单独安装它们。

## 延伸阅读

有关概率论相关问题的练习，请访问以下链接：
https://bit.ly/2l3YQDM
有关贝叶斯定理的详细信息和应用，请访问
https://bit.ly/3mT9lDi

## 动手实践 - 源代码

包含本章给出的源代码的 Jupyter notebook 可以在 Resources/Chapter 2.ipynb 中找到。我们建议读者编写本章给出的所有代码，以验证本章中提到的输出。

## 2.10 练习题

问题 1：

在一个实验中，同时抛掷两枚硬币。两枚硬币都正面朝上的概率是多少？

- A. 1/2
- B. 1/4
- C. 1/8
- D. 1

问题 2：

假设我们从一副 52 张的牌中随机抽取一张牌。从以下选项中，选择抽到的牌是黑色的正确概率？

- A. 1/2
- B. 1/4
- C. 1/8
- D. 1

问题 3：

假设我们从一副 52 张的牌中随机抽取一张牌。从以下选项中，选择抽到的牌是黑桃 K 的正确概率？

- A. 1/13
- B. 1/4
- C. 1/52
- D. 4/52

问题 4：

以下哪一项不是独立事件的例子？

- A. 掷骰子，然后抛硬币
- B. 买一辆新车，然后买一双鞋
- C. 从一副牌中抽一张牌，然后不放回第一张牌再抽一张牌
- D. 从一副牌中抽一张牌，然后放回第一张牌后再抽一张牌

问题 5：

如果一个事件的概率 $P(E) = 0.4$，那么 $P(\text{not } E)$ 将是：

- A. 0.4
- B. 0.5
- C. 0.6
- D. 1

问题 6：

从一副 52 张的牌中抽到一张 A 的概率是：

- A. 1/52
- B. 1/26
- C. 4/13
- D. 1/13

问题 7：

掷一个骰子。求得到 2 或 3 的概率？

- A. 1/6
- B. 2/6
- C. 1/3
- D. 1/2

问题 8：

如果从一副 52 张的牌中选择一张牌，得到一张 A 或一张 2 的概率是多少？

- A. 4/52
- B. 1/26
- C. 8/52
- D. 1/169

问题 9：

一名足球运动员在 30 场比赛中至少有 6 场比赛进球。求他没有进球的比赛的概率？

- A. 1/5
- B. 2/5
- C. 3/5
- D. 4/5

问题 10：

掷两次骰子，得到总和为 10 的概率是多少？

- A. 1/36
- B. 2/36
- C. 3/36
- D. 4/36

# 3 随机变量与概率分布

## 3.1 随机变量：不确定性的数值描述

处理不确定性时的一个基本概念是*随机变量*。从大学班级中随机挑选一名学生并测量其身高或体重是一个随机过程。我们事先不确定这个过程的结果。测量的身高可以被视为一个随机变量。因此，我们可以将随机变量定义为“*样本空间的实值函数*”。样本空间是实验所有可能结果的分组。例如，从 1 到 6 的数字集合是掷一次骰子的样本空间。在这种情况下，随机变量可以取 1 到 6 之间的任何值。

再举一个例子，公交车从 A 站到 B 站所需的时间是一个随机变量。如果两辆连续公交车之间的最大时间间隔为 *T*，那么这个实验的样本空间将是区间 [0, *T*] = {*t*: 0 ≤ *t* ≤ *T*}。这意味着随机变量 *t* 可以取区间 [0, *T*] 内的任何时间长度。在这种情况下，样本空间是连续的，这与涉及骰子的实验的离散样本空间形成对比。

通常，通过查字典来定义“随机”一词会是“缺乏任何明确的计划、顺序或目的”，或“没有特定的模式或目标”。从统计学的角度来看，这不是正确的定义。统计学中的随机一词意味着一个过程或变量，其输出不是预先确定的，或者其值不是确定性的。随机过程的输出可以由概率分布给出。

此外，随机过程可能使某些结果比其他结果有更高的发生机会。在这种情况下，不同结果发生的可能性会彼此不同。例如，如果我们反复抛掷一枚偏向正面的不公平硬币，正面出现的频率会高于反面。即使在这种情况下，我们仍将抛掷有偏硬币视为一个随机过程。

随机变量可以是**定性**的或**定量**的。

- 定性变量不被测量或计数。它们具有非数字的结果，且没有顺序。例如，动物的名称、汽车的类型和性别都是定性变量。
- 定量变量是可测量或可计数的。这些变量的结果是数字。例如，身高、体重、时间量、年龄和足球比赛中的进球数都是定量变量。定量变量主要有两类：**离散**和**连续**随机变量。

## 3.2 随机数与随机变量的生成

离散随机变量具有可数个可能的结果。例如，锦标赛中的获胜次数和由10个物品组成的一批产品中的次品数量都是离散随机变量。

连续随机变量可以在连续尺度上取任何有效值。例如，体重、身高、年龄和时间都是连续随机变量。

在本节中，我们将使用Python处理随机数。随机数的生成是产生随机变量的基础。要生成一个0到50之间的随机整数和一个0到1之间的随机浮点数，请输入以下代码：

```python
from numpy import random

# Generate a random integer from 0 to 100
x = random.randint(50)
print(x, '\n')

# Generate a random floating point number from 0 to 1:
y = random.rand()

print('%0.2f' %y)
```

输出：
```
39

0.55
```

程序第1行从NumPy库导入了`random`模块。函数`randint(50)`用于生成一个0到50范围内的随机整数。此外，在代码的第8行，函数`rand()`用于生成一个0到1范围内的随机浮点数。

我们也可以生成随机数数组。以下程序展示了这一概念：

```python
# Generating a 1-D array containing 10 random integers in the range 0 to 50
from numpy import random

x1d = random.randint(50, size=(10))

print(x1d)

# Generating a 2-D array containing 4x3 random integers in the range 0 to 50
x2d = random.randint(50, size=(4, 3))

print('\n\n', x2d)
```

输出：
```
[ 1 43 27 30 37 14 19 20 20 31]

[[43 20 36]
 [41 48 24]
 [28 48  3]
 [35 25  2]]
```

在代码的第4行，函数`randint(50, size=(10))`生成一个包含10个0到50范围内随机整数的数组。在第9行，`randint(50, size=(4, 3))`生成一个0到50范围内的随机数矩阵。矩阵的大小由选项`size = (4, 3)`指定。

通过在`random.rand(x_size, y_size)`中指定数组的大小，也可以生成多维随机浮点数数组。例如，`x_size = 5`和`y_size = 6`将生成一个包含5 x 6 = 30个元素的二维浮点数数组。

在讨论了使用NumPy的random模块生成随机数之后，现在是时候使用Python生成随机变量了。随机变量有不同的类型，将在本章后续章节中讨论。这里，我们生成一种常见的连续随机变量：均匀随机变量。

均匀随机变量是为连续数据定义的。它可以在某个范围[a, b]内以相等的概率取任何值。Python函数`random.uniform(a, b)`用于生成一个随机变量。

```python
# Generation of uniform random variable
from numpy import random
b = 20
a = 10
uni_rv = np.zeros(10)
for i in np.arange(10):
    uni_rv[i] = random.uniform(a, b)

uni_rv
```

输出：
```
array([16.56806644, 19.4409342 , 19.16584349, 12.66223275,
       16.05819612, 16.92521575, 11.31674717, 10.34496818,
       17.61196685, 14.86797476])
```

上面的程序使用`np.zeros(10)`初始化一个数组`uni_rv`，用于保存10个均匀随机变量的值。程序使用for循环将均匀随机变量的值保存到数组`uni_rv`的不同索引位置。

## 3.3 概率质量函数（PMF）

如前所述，随机变量可以是离散的或连续的。离散随机变量以一定的概率取其每个值。例如，如果我们抛两次硬币，我们可能得到四种结果中的一种：$S = \{HH, HT, TH, TT\}$。

因此，样本空间包含4个元素。描述反面数量的随机变量$X$以概率$1/4$取值0，因为有一个结果$HH$没有出现反面。变量$X$以概率$1/2$取值1，因为有两个结果恰好有一个反面：$HT$和$TH$。最后，结果$TT$有两个反面，导致$P(X=2)$的概率为$1/4$。这可以总结在下表中：

| $X$ | 0 | 1 | 2 |
| :--- | :--- | :--- | :--- |
| $P(X=x)$ | 1/4 | 2/4 | 1/4 |

请注意，随机变量$X$的值可以是样本空间元素中反面数量的任何可能值。因此，随机变量所有值的概率之和始终为1。如果这些值的总和不为1，我们必须检查概率计算中可能存在的错误。

由于上述随机变量只能取**离散**值，所有值对$(X, P(X=x))$的集合称为离散随机变量的**概率质量函数**或**概率分布**。因此，描述随机变量每个可能结果的概率被称为概率分布。在上述抛硬币的例子中，$(0, 1/4)$、$(1, 2/4)$和$(2, 1/4)$构成了一个概率质量函数。该实验的概率质量函数（PMF）如下图3.2所示。

**图3.2：** 抛两次硬币时，表示反面数量的随机变量的概率质量函数（PMF）。

以下Python脚本展示了我们如何运行统计实验，计算离散随机变量的概率和概率质量函数，并绘制结果。

```python
### Computing and Plotting probability mass function of a discrete random variable

import numpy as np
import matplotlib.pyplot as plt

# inline magic function makes the plots to be stored in the notebook document
%matplotlib inline

# We repeat the experiment multiple times to get a better result of probabilities
num_rep_exp = 100

# variable num_tails_rep saves the number of tails got from each run of the experiment
num_tails_rep = np.zeros(num_rep_exp)

for i in range(num_rep_exp):
    #
    outcome1 = np.random.choice(['H', 'T'])
    outcome2 = np.random.choice(['H', 'T'])

    ### counting the number of tails from outcome1 and outcome2
    if outcome1 == 'H' and outcome2 == 'H':
        num_tails = 0
    elif outcome1 == 'H' and outcome2 == 'T':
        num_tails = 1
    elif outcome1 == 'T' and outcome2 == 'H':
        num_tails = 1
    else:
        num_tails = 2

    # Saving the number of tails from each experiment at different indices of num_tails_rep.
    num_tails_rep[i] = num_tails

outcome_value, outcome_count = np.unique(num_tails_rep,
    return_counts=True)
prob_count = outcome_count / len(num_tails_rep)

# Now that we have tossed the coin twice for 1000 times,
# we plot the results
plt.bar(outcome_value, prob_count)
plt.ylabel("Probability")
plt.xlabel("Outcome")
plt.title("Probability Mass Function")
plt.show()
```

该程序将多个概念整合在一起。在第3行和第4行导入库之后，我们在第7行使用了Matplotlib的内联函数，该函数允许程序生成的绘图与notebook一起存储。

我们多次重复实验，以便在多次试验后绘制概率质量函数。第14行初始化了变量`num_tails_rep`的值，该变量用于保存每次实验重复中的结果（反面数量）。我们使用for循环重复运行实验。NumPy库的random模块中的函数`choice()`在第18行和第19行被用来从指定的结果（['H', 'T']）中随机选择。变量`outcome1`和`outcome2`在for循环的每次迭代后保存H或T的值。

然后，第22行到第29行用于计算第18行和第19行输出产生的反面数量。输出`num_tails`被存储在`num_tails_rep[i]`中，直到for循环完成执行。请注意，for循环从第16行开始，到第32行结束。

变量`num_tails_rep`保存了100次实验运行的100个结果。我们使用函数`unique()`，它在变量`outcome_value`中给出唯一值（即0、1和2），并在变量`outcome_count`中给出每个值的出现次数。我们在第36行计算每个结果的概率。最后，第39行到第43行使用Matplotlib库的bar函数绘制我们实验的概率质量函数。

请注意，如果实验只运行，比如说10次，我们可能无法得到代码输出中那样的PMF形状。在这种情况下，原因是我们没有遵循概率频率解释背后的基本假设，该假设要求我们运行大量次数的实验。例如，如果实验只运行两次，我们可能在第一次运行中得到1个反面，在第二次运行中得到0个反面。因此，计算出的概率将是P(X=0)=1/2，P(X=1)=1/2，和P(X=2)=0，这与实验的真实PMF不符。

## 3.4 概率密度函数（PDF）

与连续函数类似，连续随机变量具有无限多个点。要获得恰好一个值出现的概率，结果将是0。因此，与概率质量函数（PMF）不同，我们无法用表格形式描述连续随机变量的分布。连续随机变量的概率分布是一个连续函数，也称为概率密度函数（PDF）。

描述大学生身高的变量是连续随机变量的一个典型例子。身高通常以米或厘米为单位测量。因此，在任何两个身高之间，例如170厘米和171厘米之间，会有无限多个实数值。即使在170.28厘米和170.29厘米之间，也有无限多个身高值。因此，随机选择一个身高恰好为170.284厘米的学生的概率会非常低，因为在感兴趣的身高（即170.284厘米）附近会有很多点。

由于我们的样本空间中有无限多个身高，我们将获得170.284厘米身高测量值的事件概率赋值为0。在这类情况下，我们通常感兴趣的不是单个值，而是一个值的范围。例如，我们可能对选择身高在165厘米到175厘米之间的人感兴趣。

因此，对于连续随机变量，我们处理的是区间而不是单个点。要生成连续随机变量，我们可以使用NumPy库或SciPy.Stats。这里，我们使用后者来生成正态分布连续随机变量的PDF。

```python
from scipy.stats import norm
# 从均值为0、标准差为1的正态概率密度函数（PDF）生成随机数：N(0,1)
norm_pdf = norm.rvs(size=10000,loc=0,scale=1)
plt.hist(norm_pdf, bins=100, density=1)
plt.xlabel('Random variable value')
plt.ylabel('Relative Frequency')
plt.title('Probability Density Function (PDF) for a Normal Random Variable')
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_129_0.png)

在导入必要的包`norm`之后，我们在代码的第3行使用`norm.rvs()`来生成一个正态分布的连续随机变量。选项`loc=0`和`scale=1`分别指定了密度函数的中心和展布。代码的第4行使用`Matplotlib.pyplot`模块中的`hist()`函数来生成生成的随机变量的**直方图**。

直方图是使用条形绘制的数据图，其中条形的高度代表一组数据点的频率或相对频率。在直方图中，较高的条形表示大量数据落在该范围内。直方图用于显示连续随机变量的形状、中心和展布。选项**bins**指定了数据的条形或组数。在这个例子中，我们使用了100个bins或100个条形来对正态随机变量可以取值的整体范围进行分组。

以下代码使用NumPy生成连续随机变量的PDF。尝试通过更改代码第4行中`number_of_data`的值来观察以下代码输出的变化。此外，更改代码第8行中`bins`的值也会改变输出的形状。鼓励读者在以下代码中尝试这些值，以观察输出的变化。

```python
import numpy as np
import matplotlib.pyplot as plt

number_of_data = 10000
random_data_set = np.random.randn(number_of_data)

### 将生成的数据形状绘制为直方图
plt.hist(random_data_set, bins=100)
plt.show()
```

> **延伸阅读**
> Python模块SciPy.Stats提供了多种连续和离散随机变量，以及用于处理这些分布的有用函数。有关SciPy.Stats函数的详细信息，请访问 https://bit.ly/3jYIMQs

## 3.5 随机变量的期望

**统计量**是总结我们的数据集或数据集一部分的数值。某些数据点或随机变量的期望值、平均值或均值是最常用的统计量之一。

随机变量的期望值或均值、数学期望，或简称期望，是该随机变量所属实验重复进行的长期平均值。期望也称为一阶矩。

例如，抛掷一枚公平硬币两次的样本空间是

$$S = \{HH, HT, TH, TT\}.$$

所有四种可能的结果都是等可能的。对于表示两次抛掷中反面次数的随机变量$X$，有：

$$P(X = 0) = P(HH) = 1/4,$$
$$P(X = 1) = P(TH) + P(HT) = 1/2, \text{ 且}$$
$$P(X = 2) = P(TT) = 1/4.$$

结果HH表示两次抛掷都是正面，而HT表示第一次抛掷是正面，第二次抛掷是反面。概率是长期的相对频率。因此，为了找到记为$\mu$的期望值，我们取所有可能结果的平均值如下：

$$\mu = E(X) = \sum x \cdot P(X=x)$$
$$\mu = E(X) = (0)(1/4) + (1)(1/2) + (2)(1/4) = 1.$$

掷一个六面骰子的期望值可以计算如下：

$$\mu = E(X) = (1)(1/6) + (2)(1/6) + (3)(1/6) + (4)(1/6) + (5)(1/6) + (6)(1/6) = 3.5.$$

要计算随机变量的期望值，我们输入以下代码：

```python
import numpy as np
sample_space = np.arange(6)+1
print("\nArray of numbers representing a sample space", sample_space)
print("The mean of the random variable is", np.mean(sample_space))
print("The average of the random variable is", np.average(sample_space))
```

输出：
```
Array of numbers representing a sample space [1 2 3 4 5 6]
The mean of the random variable is 3.5
The average of the random variable is 3.5
```

## 3.6 概率分布

概率分布给出了数据集中不同值出现的概率。由于随机变量可以是离散的或连续的，我们有相应的离散分布和连续分布。如前所述，离散随机变量的概率分布称为PMF，而连续随机变量的分布称为PDF。

存在众多连续和离散值分布。在本节中，我们详细介绍统计学家和数据科学家经常遇到和使用的一些分布。

### 3.6.1 伯努利分布和二项分布

伯努利分布是一种离散概率分布，只能取两个可能的值、输出或结果：1表示成功，概率为$p$；0表示失败，概率为$q = (1-p)$。该分布假设实验只进行一次，产生0或1。因此，伯努利随机变量取值为1（成功）或0（失败）。

成功的概率 = $p$，且
失败的概率 = $q$ 或 $1-p$。

伯努利随机变量可以由其参数$p$完全指定。数学上，伯努利随机变量的概率函数给出为：

$$f(x) = \begin{cases} p^x(1-p)^{(1-x)} & \text{如果 } x = 0, 1 \\ 0 & \text{其他情况} \end{cases}$$

具有两个可能结果的单次实验称为伯努利试验，而一系列结果称为伯努利过程。

![](img/5499a8b94540e39d1fffa1dfcf745679_133_0.png)

**图 3.3：** 伯努利分布。

在图3.3中，成功的概率$p = 0.15$，失败的概率$q = 0.85$。期望值是分布中所有数据值的平均值。伯努利随机变量的期望值等于$p$。

$$E(X) = \sum x \cdot P(X=x)$$
$$= 0(1-p) + 1(p) = p$$

要实现和可视化公平硬币和不公平硬币的伯努利分布结果，请编写以下Python程序：

```python
from scipy.stats import bernoulli
from matplotlib import pyplot as plt

num_tosses = 1000
# p=0.5 用于公平硬币，p的任何其他值都会导致不公平硬币
fair_coin = bernoulli.rvs(p=0.5,size=num_tosses)
plt.hist(fair_coin)

plt.title('Bernoulli Distribution for a fair coin')
plt.xlabel('Value of Bernoulli RV')
plt.ylabel('Frequency of occurrence')
plt.show()

# 绘制不公平硬币的分布
unfair_coin = bernoulli.rvs(p=0.2,size=num_tosses)
plt.hist(unfair_coin)

plt.title('Bernoulli Distribution for an unfair coin')
plt.xlabel('Value of Bernoulli RV')
plt.ylabel('Frequency of occurrence')
plt.show()
```

![](img/5499a8b94540e39d1fffa1dfcf745679_135_0.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_135_1.png)

如程序第5行所述，我们将实验运行了1,000次。代码第7行中的概率值 $p = 0.5$ 指定了一个公平的硬币，其正反面出现的概率相等。然而，第16行中的 $p = 0.2$ 则指定了一个偏向某一结果的不公平硬币。程序输出中的图表验证了我们的结果。

#### 二项分布

二项分布可以看作是单次实验向多次实验的扩展。对于单次试验，即 $n = 1$，二项分布就是伯努利分布。二项分布是流行的统计显著性二项检验的基础。

该分布旨在找出在一系列实验中，一个事件在两种可能结果之一中取得成功的概率。例如，我们抛硬币时总是得到正面或反面。例如，要找出在重复抛掷硬币20次的实验中恰好得到10次正面的概率，我们使用二项分布。这里，我们假设出现正面对应于成功事件。数学上，二项分布表示为：

$$f(k, n, p) = P(X = k) = \binom{n}{k} p^k (1 - p)^{(n - k)}$$

其中 $n$ 表示实验的运行次数，$k$ 是表示成功次数的参数。表达式

$$p^k (1 - p)^{(n - k)}$$

与伯努利分布的类似。为了找出在 $n$ 次运行中成功的总次数 $k$，我们使用以下公式计算成功组合的数量：

$$\binom{n}{k} = \frac{n!}{k!(n - k)!}$$

其中 $n!$ 表示数字 $n$ 的阶乘。

$$n! = n (n-1) (n-2) \dots 3.2.1.$$

例如，数字5的阶乘是 5.4.3.2.1 = 120。

在下面的Python示例中，我们利用SciPy.Stats包来创建一个二项分布。虽然可以使用Matplotlib库的hist()函数来可视化概率分布，但这里我们导入了基于Matplotlib库的**Seaborn**库，以利用其高级内置可视化函数来生成概率分布图。

```
#### 二项随机变量
import numpy as np
import seaborn as sns
from scipy.stats import binom

## n 对应于每次实验中的试验次数，size 指的是实验的总运行次数，p 是成功概率。
binom_rv = binom.rvs(n=20,p=0.5,loc=0,size=100)

print('每次包含20次抛硬币的试验中的成功次数 =', binom_rv)

## 使用 seaborn 库的 distplot 来可视化概率分布
ax = sns.distplot(binom_rv, color='blue', hist_kws={"linewidth": 10,'alpha':1})
# hist_kws 指定与直方图一起使用的关键字，linewidth 指定条形的宽度，alpha 用于调整颜色强度
ax.set(xlabel='二项随机变量的值', ylabel='相对频率（概率）', title ='二项分布')
```

输出：
每次包含20次抛硬币的试验中的成功次数 = [10 13 9 9 16 7 6 9 11 10 9 13 11 10 10 8 10 13 11 7 12 10 9 12 9 12 10 13 9 8 13 6 10 8 8 11 10 11 11 6 13 11 10 7 8 7 8 14 10 10 10 7 8 11 10 10 17 8 6 10 10 14 11 10 10 10 13 11 11 12 5 10 8 11 9 10 9 7 9 10 11 7 10 5 15 10 11 9 7 14 12 9 12 10 7 11 10 6 10 9]

![](img/5499a8b94540e39d1fffa1dfcf745679_138_0.png)

在此代码中，我们指定 $n = 20$，对应于每次实验中的试验次数，第7行中的选项 size = 100 指的是实验的总运行次数，而成功概率 $p$ 的值设置为0.5。从输出中，我们可以观察到在20次抛硬币中得到10次正面的概率约为0.30。请注意，如果我们再次运行实验，这个值可能会改变，因为在20次试验中，我们是随机获得结果的。因此，如果我们再次运行相同的程序，在20次试验中恰好得到10次正面的事件将会变化。因此，为了获得二项随机变量概率分布的可靠估计，进行大量次数的实验非常重要。

在第12行，我们使用sns.distplot来绘制随机变量的分布。这里，选项hist_kws指定了与直方图一起使用的关键字，linewidth指定了条形的宽度，alpha用于调整颜色强度。

如果我们以2,000次的大小运行相同的代码，会得到以下输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_139_0.png)

我们观察到，当实验运行次数足够多时，二项分布近似于一条钟形曲线。本章后面将讨论的连续正态或高斯随机变量也具有钟形曲线。

### 3.6.2 均匀分布

均匀分布适用于连续值数据。它在某个范围 [a,b] 内有一个单一值 1/(b-a)，而在该范围之外则为零。我们可以将其视为一个具有两个类别（0或该值）的分类变量的指示。该分类变量在某个数字a和b之间的连续范围内可能有多个值。

![](img/5499a8b94540e39d1fffa1dfcf745679_140_0.png)

图 3.4：均匀分布。

数学上，均匀分布表示为：

![](img/5499a8b94540e39d1fffa1dfcf745679_140_1.png)

为了实现均匀分布并可视化结果，我们使用以下Python脚本。

```
from scipy.stats import uniform
from matplotlib import pyplot as plt

#### 生成100个均匀随机变量的样本
uniform_rv1 = uniform.rvs(size = 100)
plt.hist(uniform_rv1, bins = 10, density = 1)
plt.title('均匀分布')
plt.xlabel('均匀随机变量的值')
plt.ylabel('出现的相对频率')
plt.show()

#### 生成1000个均匀随机变量的样本
uniform_rv2 = uniform.rvs(size = 1000)
plt.hist(uniform_rv2, bins = 50, density=1)
plt.title('均匀分布')
plt.xlabel('均匀随机变量的值')
plt.ylabel('出现的相对频率')
plt.show()

#### 生成100000个均匀随机变量的样本
uniform_rv3 = uniform.rvs(size = 100000)
plt.hist(uniform_rv3, bins = 100, density=1)
plt.title('均匀分布')
plt.xlabel('均匀随机变量的值')
plt.ylabel('出现的相对频率')
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_141_0.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_141_1.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_142_0.png)

在第6、14和23行，选项 density = 1 将每个结果的出现频率归一化，从而给出出现的相对频率，而不是频率。选项 bins 指定了数据的分组数量。

第一张输出图像由于随机变量的样本数量不足（即100），显示了理想均匀分布的粗略近似。一些分组/组显示的相对频率值大于1，而另一些则显示小于1的相对频率。然而，任何概率分布曲线下的面积始终等于1。

可以观察到，当随机变量的大小增加时，我们得到了理想均匀分布的更好近似，如最后一张输出所示，其中我们使用了100,000个随机变量的样本。

### 3.6.3 正态（高斯）分布

正态或高斯分布由其均值和标准差定义。数据值分布在均值周围，标准差控制着分布的离散程度。高斯分布的大部分数据值集中在均值或中心值附近。较小的标准差值表示数据高度集中，反之亦然。

![](img/5499a8b94540e39d1fffa1dfcf745679_143_0.png)

图 3.5：高斯（正态）分布。高斯随机变量的值在x轴上，而y轴代表概率密度。

在图3.5中，显示了一个以MEAN为中心的正态或高斯分布。请注意，正态分布数据的68.3%的样本位于均值两侧各一个标准差（−1SD 到 +1SD）的范围内。此外，95.5%的样本位于均值两侧各两个标准差（−2SD 到 +2SD）的范围内。数学上，高斯分布表示为：

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}$$

其中 e、π、μ 和 σ 分别是自然常数（e = 2.718...）、圆周率（π = 3.14159...）、均值和标准差。如果我们绘制这个函数，会得到一条钟形曲线，如图 3.5 所示。如果一个正态分布以值 0 为中心，且标准差为 1，则称为**标准正态分布**。

要实现高斯随机变量及其分布，请输入以下 Python 代码：

```python
from scipy.stats import norm
import matplotlib.pyplot as plt
import numpy as np

# 生成一个包含 50 个样本的高斯随机变量
norm_rv1 = norm.rvs(size=50)
print(norm_rv1)
print('正态随机变量 1 的均值为 = %0.3f' % np.mean(norm_rv1))
print('正态随机变量 2 的标准差为 = %0.3f' %np.std(norm_rv1))

# 绘制生成的随机变量的概率分布
plt.hist(norm_rv1)
plt.title('正态（高斯）分布')
plt.xlabel('高斯随机变量的值')
plt.ylabel('出现频率')
plt.show()

# 生成一个包含 5000 个样本的高斯随机变量
norm_rv2 = norm.rvs(loc= 10, scale = 5, size=5000)
#print(norm_rv2)
print('正态随机变量 2 的均值为 = %0.3f' %np.mean(norm_rv2))
print('正态随机变量 2 的标准差为 = %0.3f' %np.std(norm_rv2))

# 绘制生成的随机变量的概率分布
plt.hist(norm_rv2, bins=100)
plt.title('正态（高斯）分布')
plt.xlabel('高斯随机变量的值')
plt.ylabel('出现频率')
plt.show()
```

输出：
[ 0.37376069 -0.93269653  1.79103153 -0.17525239  0.7234985  0.4447245
  0.58314568  0.06923583  1.76857662  0.02561472 -0.4693774 -0.87189776
  0.46097479  0.46539548  0.53569866 -1.94335259  0.18735439  0.08020707
  0.61002039 -0.03137532  0.51216684 -0.34661192 -0.67804504  1.17631318
 -0.29321776 -0.78823176 -1.65098939  1.38928274  0.24679901  0.06046885
 -0.18963214 -0.21655229  0.44973762 -0.5473701  0.17112014 -0.53245687
 -0.92840228 -0.53733909 -0.55721695  1.30647944 -0.46756945 -0.2043573
  1.55485863 -0.3008035  0.22704038  0.58550703  0.18858938  0.83405865
  0.73521948 -0.93849856]

正态随机变量 1 的均值为 = 0.082
正态随机变量 2 的标准差为 = 1.041

![](img/5499a8b94540e39d1fffa1dfcf745679_145_0.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_146_0.png)

我们在代码的第 6 行生成了一个包含 50 个样本的高斯随机变量。这些值通过第 7 行的 print 命令以数字数组的形式打印出来。第 8 行和第 9 行用于计算生成的随机变量的均值和标准差。生成分布的代码在第 12 到 16 行。由于点数有限，我们得到的是理想正态分布的粗略近似。

我们在代码的第 19 行生成了另一个包含 5,000 个样本的正态随机变量。它的中心和离散程度分别通过选项 `loc` 和 `scale` 指定。该随机变量的均值和标准差分别为 9.99 和 4.95，接近理想值 10 和 5。输出中的第二个图显示了对理想正态分布的合理近似。

### 3.6.4 泊松分布

泊松分布是一种离散分布。它的形状类似于连续的正态分布，但带有一些*偏度*。泊松分布与正态分布一样，在各个方向上的分布相对均匀；然而，随着偏度值的增加，分布会变得不均匀。

均值较低的泊松分布具有高度偏斜性。数据的尾部向右延伸。然而，如果均值较大，分布会扩散开来，趋于更加对称，并变得更像高斯分布。从数学上讲，泊松分布的概率质量函数（PMF）表示为：

$$f(k, \mu) = P(X = k) = \frac{\mu^k e^{-\mu}}{k!}$$

其中参数 $\mu$ 和 $k$ 分别表示事件的预期（平均）发生率和发生次数，而 $e$ 是自然常数（$e = 2.718...$），$k!$ 是 $k$ 的阶乘。

![](img/5499a8b94540e39d1fffa1dfcf745679_148_0.png)

**图 3.6：** 不同均值下的泊松分布。

泊松分布用于估计某个特定时间内事件可能发生的次数。它适用于在给定时间间隔内以恒定速率发生的独立事件。

要找出在某个间隔内观察到 $k$ 个事件的概率，可由上述方程给出。例如，在给定间隔内访问网站的用户数量可以视为一个泊松过程。在给定时间间隔内通过道路特定路段的汽车数量是另一个泊松过程的例子。如果一小时内通过的汽车数量为 1,000 辆，则每分钟通过的平均汽车数量为 $\mu = 1000/60$。要找出一分钟内通过的汽车不超过 10 辆的概率，就是 0、1、2、3、...、10 辆车的概率之和。

输入以下 Python 脚本来模拟泊松分布：

```python
from scipy.stats import poisson
import matplotlib.pyplot as plt

poisson_rv1 = poisson.rvs(mu=2, size=10000)
plt.hist(poisson_rv1,bins=100, density = 1)
plt.title('泊松分布')
plt.xlabel('泊松随机变量的值')
plt.ylabel('出现频率')
plt.show()

poisson_rv2 = poisson.rvs(mu=10, size=10000)
plt.hist(poisson_rv2,bins=100, density = 1)
plt.title('泊松分布')
plt.xlabel('泊松随机变量的值')
plt.ylabel('出现频率')
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_149_0.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_150_0.png)

从输出的第一个图中可以观察到，随着平均速率（即泊松随机变量的均值）的降低，会导致偏斜分布。由于观测数量有限，第一个图是对泊松分布的粗略近似。第二个图显示的分布比第一个图偏斜程度小，因为它使用了 10 而不是 2 的平均速率。

> **延伸阅读**

关于 SciPy.Stats 提供的函数以及使用 Python 进行概率分布的更多信息，请参阅 [https://bit.ly/3lb6JFX](https://bit.ly/3lb6JFX)

## 3.7 练习题

**问题 1：**
数字 15、11、9、5、15、13、17 的中位数和众数分别是：

- A. 13, 6
- B. 13, 18
- C. 13, 15
- D. 15, 16

**问题 2：**
一枚硬币抛掷三次。描述正面朝上次数的随机变量，出现 0 次正面的概率为 ________。

- A. 1/8
- B. 2/8
- C. 3/8
- D. 0

**问题 3：**
以下哪种分布用于离散随机变量？

- A. 高斯分布
- B. 泊松分布
- C. 均匀分布
- D. 以上都不是。

**问题 4：**
当我们展示一个离散随机变量的所有可能值及其对应的概率时，这被称为：

- A. 概率密度函数（PDF）
- B. 概率质量函数（PMF）
- C. 累积分布函数
- D. 以上所有。

**问题 5：**
离散随机变量 $X$ 的期望或均值可以表示为：

- A. $P(X)$
- B. $\sum P(X)$
- C. $\sum X P(X)$
- D. 1

**问题 6：**
如果 $X$ 的期望是 $E(X) = 10$，$Y$ 的期望是 $E(Y) = -2$，那么 $E(X -Y) =?$

- A. 8
- B. -12
- C. 12
- D. 无法确定。

**问题 7：**
如果一个随机变量取所有负值，它将导致 __________

- A. 正概率
- B. 负概率
- C. 负概率和正概率
- D. 以上所有选项都有可能。

**问题 8：**
如果对于随机变量 X，Σ P(X) = N² – 15，那么 N 的值将是：

- A. 1
- B. 0
- C. 4
- D. 无法确定。

**问题 9：**
如果随机变量 X 的概率为 P(X=0) = 0.9，且该随机变量只取值 0 或 1，那么 X 的期望 E(X) 将是：

- A. 1
- B. 0.1
- C. 4
- D. 0

## 问题 10：

正态分布关于什么对称？

- A. 方差
- B. 均值
- C. X轴
- D. 协方差

## 问题 11：

对于标准正态随机变量，其均值的值为：

- A. 无穷大
- B. 0
- C. 1
- D. 数据不足

## 问题 12：

正态分布曲线的离散程度取决于其：

- A. 均值
- B. 标准差
- C. 相关系数
- D. 未给出。

## 描述性统计：集中趋势与离散程度的度量

描述性统计描述了样本数据或统计实验中测量/观测值的基本特征。结合可视化工具，描述性统计提供了数据的定量摘要。

与推断性统计相反，描述性统计描述的是数据中已有的内容。它不用于基于观测数据得出结论。推断性统计（第6章及以后的主题）用于在从数据中得出结论后做出决策。

通过使用描述性统计，例如简单的平均值或数据的均值，我们可以以有意义的方式总结大量的观测数据。然而，当数据被汇总时，我们可能会丢失数据中存在的细节。

## 4.1 度量数据的集中趋势

统计数据或概率分布的集中趋势为我们提供了数据或概率分布中间（中心）的估计。集中趋势有三种主要的统计量：

- 均值，
- 中位数，
- 众数。

我们将在以下小节中描述它们。

### 4.1.1 均值

给定统计数据的均值或平均值是通过将所有值求和，然后除以值的总数来计算的。对于数字列表：[3, 8, 1, 3, 6, 21, −4]，

均值 = [3, 8, 1, 3, 6, 21, −4] / 7 = 5.43。

我们也可以使用第3章中描述的期望公式来计算随机变量的均值或期望值。我们取随机变量所有可能结果的平均值来找到期望值 μ，如下所示：

μ = E(X) = Σx.P(X=x)

μ = E(X) = (0) (1/4) + (1) (1/2) + (2) (1/4) = 1。

掷一个六面骰子的期望值或均值可以计算如下：

μ = E(X) = (1) (1/6) + (2) (1/6) + (3) (1/6) + (4) (1/6) + (5) (1/6) + (6) (1/6) = 3.5。

### 4.1.2 中位数

中位数是描述中间值的集中趋势统计量。要找到数值数据的中位数，我们将数字从小到大排序。当数据点的数量为奇数时，中位数为 **(数据点数量 // 2) +1**，其中 // 代表整数除法。因此，在7个排序值中，中位数将是第4个值。

中位数 [-4, 1, 3, 3, 6, 8, 21] = 3

如果值的数量为偶数，则没有中间数字。在这种情况下，列表的中位数将是列表中中间两个值的平均值。

中位数 [10, 12, 14, 18, 20, 24, 28, 40]
= (18+20) / 2 = 19

### 4.1.3 众数

众数是观测数据中出现次数最多的值。如果列表中没有任何数字重复，则该列表没有众数。

众数 [-4, 1, 3, 3, 6, 8, 21] = 3

要找到数据的集中趋势统计量，我们可以编写以下 Python 脚本：

```python
import statistics as st

raindata = [2, 5, 4, 4, 0, 2, 7, 8, 8, 8, 1, 3]

# Printing the Mean, Median and the Mode of the data
print("mean = %0.3f" % st.mean(raindata))
print("median = %0.3f" % st.median(raindata))
print("mode = %0.3f" % st.mode(raindata))
```

输出：
mean = 4.333
median = 4.000
mode = 8.000

NumPy 库也有计算均值和中位数的函数，即 np.mean() 和 np.median()。它们的使用也会给出与 st.mean() 和 st.median() 相同的结果。但是，NumPy 库没有用于找出数据众数的函数。

## 4.2 度量数据的离散程度

统计数据的离散程度或分散程度度量了数据围绕集中趋势（如均值）的变化。数据离散程度的三个常用度量是：

- 极差，
- 方差，和
- 标准差。

### 4.2.1 极差

极差是度量数据离散程度的简单描述性统计量。它可以通过数据中的最大值减去最小值来找到。例如，如果数据中的最高值是80，最低值是25，则给定数据的极差是80 – 25 = 55。

### 4.2.2 四分位距 (IQR)

与简单的极差相比，四分位距 (IQR) 让我们对底层数据有更好的了解。在 IQR 中，我们将数据按升序排序后分成四个四分位数。显示这些四分位数的常用图表称为箱线图，如图4.1所示。

![](img/5499a8b94540e39d1fffa1dfcf745679_160_0.png)

**图 4.1：** 箱线图。箱子的长度代表 IQR。

简单来说，IQR 是第三四分位数和第一四分位数之间的差值，或图中箱子的长度：

IQR = Q3 – Q1

要计算 IQR，我们可以输入以下脚本。

```python
#### InterQuartile Range

import pandas as pd
student_frame = pd.DataFrame({'Student Name':
    ['A','B','C', 'D','E','F','G'],
                    'Sex': ['M','F','M','F','F','M','M'],
                    'Age': [10, 14, 18, 15, 16, 15, 11],
                    'School': ['Primary','High', 'High',
    'High', 'High','High','Primary']})

# 25% or quartile 1 (Q1)
Q1 = student_frame.quantile(0.25)
# 75% or quartile 3 (Q3)
Q3 = student_frame.quantile(0.75)
# InterQuartile Range (IQR)
IQR = Q3 - Q1
print('The Q1 = %.3f, Q3 = %.3f and the InterQuartile Range (IQR) = %0.3f' %(Q1, Q3, IQR))
```

输出：
The Q1 = 12.500, Q3 = 15.500 and the InterQuartile Range (IQR) = 3.000

我们数据中唯一的数值变量是“年龄”，其 IQR 使用 Pandas 库的 quantile() 函数计算。我们在第4到7行将数据存储在 Pandas DataFrame 中。

将任何分位数（如 0.25 (25%)、0.5 (50%) 和 0.75 (75%)）作为参数指定给 quantile() 函数（第10和12行），会给出值的第25百分位数（第一四分位数 – Q1）、第50百分位数（中位数 – Q2）和第75百分位数（第三四分位数 – Q3）。代码第14行的差值 Q3 – Q1 给出了 IQR。

### 4.2.3 方差

假设我们正在测量一组人的身高。大多数测量值都在可接受的范围内。然而，由于测量尺度或人为错误，有一个测量值被记录为300厘米。如果数据中的最小身高是150厘米，那么极差将是300–150 = 150厘米，这在这种情况下是不正确的。收集的数据中一个非常小或非常大的不可接受的值被称为**异常值**。极差对数据中的异常值非常敏感，并且极差会被显著夸大。

在可能存在异常值的情况下，度量数据离散程度的一个更好、更详细的描述性统计量是方差。方差显示了数据中每个观测值与数据均值之间的关系。方差 σ² 是数据围绕均值的变异性的度量。随机变量 $X$ 的方差可以计算如下：

$$\sigma^2 = E[(X - \mu)^2] = \sum_{x} (x - \mu)^2 f(x)$$

其中 $E$ 代表均值或期望值，$\mu$ 是数据点的均值，$f(x)$ 代表概率分布。

例如，我们有以下随机变量的概率分布：

| $x$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $f(x)$ | 0.2 | 0.1 | 0.3 | 0.3 | 0.1 |

要计算随机变量的方差，我们：

1. 计算其均值，
2. 找出随机变量所有可能值与均值的平方偏差，
3. 计算第2步中平方差的期望或均值。

均值 $\mu = \sum x f(x)$
$= (0)(0.2) + (1)(0.1) + (2)(0.3) + (3)(0.3) + (4)(0.1) = 2.0$。

$E[(X-\mu)^2] = \sum (x - \mu)^2 f(x)$
$= (0 - 2)^2(0.2) + (1 - 2)^2(0.1) + (2 - 2)^2(0.3) + (3 - 2)^2(0.3) + (4 - 2)^2(0.1) = 1.6$。

对于连续随机变量或连续范围的数据，我们无法对无限多个值求和。在这种情况下，我们用积分代替求和来找出均值或方差。

正如第2.3节所述，在统计研究或实验中，从研究中收集到的大量观察结果构成了数据，而实验所有可能结果的集合被称为**总体**。由于我们无法观察整个总体，因此我们选取一个**样本**，即总体的一小部分。

样本的方差与总体的方差之间存在细微差别。在计算总体方差时，我们除以 $N$。然而，在计算样本方差时，我们除以 $(N-1)$，其中 $N$ 代表数据点的数量。因此，我们得到的结果会略有不同。为了求出总体的方差，我们使用以下公式：

$$\sigma^2 = \sum_{x} (x - \mu)^2 / N$$

对于样本方差，我们使用下面给出的公式：

$$\sigma^2 = \sum_{x} (x - \mu)^2 / (N - 1)$$

我们除以 $(N-1)$ 而不是 $N$ 的原因是，从总体中抽取的样本无法为我们提供总体的完整信息。我们只能基于样本数据来估计总体的方差。因此，统计研究表明，从数据点总数中减去一，即使用 $(N-1)$，与除以 $N$ 相比，能给出对总体方差更好的估计。

### 4.2.4 标准差

标准差就是方差的平方根。

$$STD = \sqrt{\sigma^2} = \sigma$$

为了求出这些量的范围、方差和标准差，我们可以编写以下Python脚本：

```python
import statistics as st

raindata = [2, 5, 4, 4, 0, 2, 7, 8, 8, 8, 1, 3]

data_range = max(raindata)-min(raindata)
# Range of the data
print("The range of the data is = %0.3f" % data_range)

# population variance
print("population variance = %0.3f" %st.pvariance(raindata))
# population standard deviation
print("population standard deviation = %0.3f" %st.pstdev(raindata))

# sample variance
print("variance = %0.3f" %st.variance(raindata))
# sample standard deviation
print("standard deviation = %0.3f" %st.stdev(raindata))
```

输出：
The range of the data is = 8.000
population variance = 7.556
population standard deviation = 2.749
variance = 8.242
standard deviation = 2.871

如果统计数据包含多个属性/特征，我们仍然可以计算每个特征的方差和标准差。例如，我们已知多个学生的姓名、年龄和成绩。我们创建一个Pandas DataFrame来一起存储数据的多个特征。然后使用Pandas内置的统计函数来计算数据的简单描述性统计量。以下Python脚本说明了这个概念：

```python
import pandas as pd
#Create a Dictionary of series
mydata = {'Name':pd.Series(['Liam', 'Olivia', 'Noah',
'Emma', 'Oliver', 'Ava',
'William','Sophia', 'Elijah',
'Isabella', 'James', 'Charlotte']),
'Age':pd.Series([20,24,21,23,32,25,23,31,30,32,26,22]),
'Grades':pd.Series([3.23,3.24,3.98,2.56,3.20,3.6,3.8,3.7,2.98,3.8,
3.10,3.65])}
#Creating a Pandas DataFrame
my_df = pd.DataFrame(mydata)

# Calculating the variance and the standard deviation of the data
print('The variance of the data is', my_df.var())

print('\nThe standard deviation of the data is', my_df.std())
```

输出：
The variance of the data is Age    19.295455
Grades    0.174115
dtype: float64
The standard deviation of the data is Age    4.392659
Grades    0.417271
dtype: float64

在第3到6行，我们将数据的特征指定为Pandas Series对象。第8行从多个Series对象创建Pandas DataFrame。最后，第11和13行计算数据中每个数值特征的样本方差和样本标准差。请注意，对于非数值数据（如学生姓名），方差和标准差等描述性统计量是未定义的。

## 4.3 协方差与相关性

到目前为止，本章我们已经为单变量数据提供了简单的描述性统计。这意味着我们讨论了数据的集中趋势度量（如均值、中位数和众数）以及数据的离散程度度量（如范围、标准差和方差）。这些统计量应用于数据的*单个变量/特征/属性*；因此，被称为单变量描述性统计。

假设我们想知道数据中两个变量之间的关系，例如学生年龄和他们取得的成绩。在这种情况下，我们诉诸于*双变量描述性统计*。最常见的双变量统计量是：

- 1. 协方差，
- 2. 相关性。

**协方差**用于找出两个变量之间的关系/依赖性。其定义为：

$$Cov(x, y) = E[(x - \mu_x)(y - \mu_y)]$$

其中 x 和 y 是数据中存在的两个特征，$\mu_x$ 和 $\mu_y$ 是 x 和 y 的均值或期望值，$E$ 代表期望算子。两个特征之间的协方差可以是正数或负数。

对于每个数据点，计算项 $(x-\mu_x)$ 和 $(y-\mu_y)$。将它们相乘，最后计算所有乘积的均值或平均值，得到一个单一的数字，作为特征 x 和 y 之间的协方差。

考虑这样一种情况：大多数数据点使得两个项 (x-μₓ) 和 (y-μᵧ) 的结果都为正。在这种情况下，乘积 (x-μₓ) (y-μᵧ) 将为正。此外，如果大多数数据点使得项 (x-μₓ) 和 (y-μᵧ) 的结果都为负。在这种情况下，乘积 (x-μₓ) (y-μᵧ) 也将为正。我们将得到一个正的协方差值。我们说特征之间存在正相关关系。

相反，如果正的 (x-μₓ) 值对应负的 (y-μᵧ) 值，反之亦然，那么乘积 (x-μₓ) (y-μᵧ) 将为负。因此，协方差将为负。当我们计算协方差得到负结果时，表明特征之间存在负相关关系。

**相关性**或相关系数是通过对协方差进行归一化得到的。它是通过将协方差除以各个变量标准差的乘积得到的。

$$\rho(x, y) = \frac{\text{Cov}(x, y)}{(\sigma_x)(\sigma_y)}$$

虽然协方差可以是任意正或负的实数，但由于被各个标准差归一化，相关性始终在 -1 到 1 之间。因此，相关性主要用于识别两个特征之间关系的强度。

为了找出两个不同特征之间的协方差和相关性，我们可以使用以下代码：

```python
import numpy as np
npmycov = np.cov([1, 2, 3], [1.0, 2.5, 7.5])
print('The covariance between x and y is \n')
mycov
```

输出：
array([[ 1.        ,  3.25      ],
       [ 3.25      , 11.58333333]])

```python
mycorr = np.corrcoef([1, 2, 3], [1.0, 2.5, 7.5])
print('The correlation between x and y is \n')
mycorr
```

输出：
array([[1.        , 0.95491911],
       [0.95491911, 1.        ]])

这段代码的输出显示了四个值，而不是协方差和相关性的单个值。原因是NumPy函数 `cov()` 和 `corrcoef()` 分别在对角线条目上给出方差和归一化方差，在非对角线条目上给出协方差和相关系数。我们看到非对角线条目上的值相同，是因为 x 和 y 之间的协方差和相关系数与 y 和 x 之间的相同。

> **延伸阅读**
> 关于描述性统计以及实现这些统计的Python代码的更多信息，可以在 https://bit.ly/3kZcwOW 找到。

## 4.4 练习题

**问题 1：**
异常值可以定义为：

- A. 无法观察到的变量
- B. 难以量化的变量
- C. 缺失的数据值
- D. 一个极端值

**问题 2：**
数据的方差是根据以下哪个计算的：

- A. 众数
- B. 均值
- C. 中位数
- D. 以上都不是

**问题 3：**
数据的方差和标准差：

- A. 可以是负数
- B. 总是正数
- C. 可以是负数也可以是正数
- D. 永远不可能为零。

**问题 4：**
数据两个特征之间的协方差和相关性：

- A. 可以是负数
- B. 总是正数
- C. 可以是负数也可以是正数
- D. 永远不可能为零。

## 问题 5：

数据 [5, −9, 7, 6, −20, 20] 的中位数是：

- A. 5
- B. 6
- C. 5.5
- D. 未给出

## 问题 6：

数据 [18, 11, 10, 12, 14, 4, 5, 11, 5, 8, 6, 3, 12, 11, 5] 的众数是：

- A. 11
- B. 5
- C. 0
- D. 无唯一众数

## 问题 7：

数据 [21, 18, 9, 12, 8, 14, 23] 的极差是：

- A. 23
- B. 8
- C. 15
- D. 7

## 问题 8

如果数据 [21, 18, 23] 的样本方差为 2.51，那么总体方差将是：

- A. 小于样本方差
- B. 大于样本方差
- C. 等于样本方差
- D. 无法确定。

# 5 探索性分析：数据可视化

## 5.1 简介

在上一章中，我们已经看到描述性统计通过探索潜在的统计数据提供了有用的摘要。在本章中，我们将使用绘图和可视化工具进行进一步的探索。

探索性分析的目的是熟悉数据的结构和重要特征。在探索性分析中，我们采用多种技术来揭示数据的结构。这些技术包括：

- **单变量可视化**用于为数据的每个数值变量生成摘要统计量。我们通过使用各种统计测量来更好地理解数据集的描述性统计来总结我们的数据集。条形图和直方图等可视化工具用于单变量可视化。
- **双变量可视化**用于发现数据中两个变量之间的关系。它使用相关性、散点图和折线图来揭示数据中两个变量之间的关系。
- **多变量可视化**用于理解数据中多个变量之间的关系。它使用折线图、散点图和多色矩阵。

可视化工具帮助我们揭示变量的结构、发现数据模式、发现异常值（如缺失值和离群点），并检查关于数据的假设。

在接下来的章节中，我们将介绍不同类型的可视化工具，并结合实际的 Python 示例解释探索性分析的过程。

## 5.2 条形图（柱状图）

如果我们有可以取少量值的分类或离散数据，我们使用条形图将类别显示为矩形条，其长度与这些类别的值成正比。条形图通常被称为柱状图。

例如，要将学习不同科目的学生人数显示为条形图，请输入以下 Python 脚本：

```python
import matplotlib.pyplot as plt

fig = plt.figure()
ax = fig.add_axes([0,0,1,1])

name_of_class = ['Python', 'Statistics', 'Machine Learning', 'Data Science', 'Big Data']
students = [33,27,25,39,32]

ax.bar(name_of_class,students)
plt.ylabel('Number of students')
plt.title('Subjects enrolled by students')

plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_174_0.png)

第 3 行创建了一个图形对象，可以设置其选项。我们使用第 4 行来设置图形的大小和子图之间的间距。`add_axes (x0, y0, dx, dy)` 方法接受一个包含四个值的列表：子图的 x0、y0、dx 和 dy。值 x0 和 y0 是子图左下角的坐标，dx 和 dy 是子图的宽度和高度，所有值均以相对单位指定：0 代表左下角，1 代表右上角。在第 9 行，我们使用轴对象 `ax` 调用 `bar()` 函数来绘制条形图。

要在条形图上绘制多个变量，我们可以输入以下 Python 脚本：

```python
import numpy as np
import matplotlib.pyplot as plt

scores_Jack = ( 95 , 85 , 74 , 75 , 80 )
scores_John = ( 85 , 82 , 64 , 70 , 82 )

# create plot
fig, ax = plt.subplots ()
indexes = np.arange (len (scores_Jack))

bar_width = 0.4

data1 = plt.bar (indexes, scores_Jack, bar_width, color = 'b' , label = 'Jack' )

data2 = plt.bar (indexes + bar_width, scores_John, bar_width, color = 'r' , label = 'John' )

plt.ylabel ( 'Scores' )
plt.title ( 'Scores by Students' )
plt.xticks (indexes + bar_width / 2 , ( 'Maths' , 'Statistics' , 'Python' , 'Data Science' , 'English' ))
plt.legend ()

plt.tight_layout ()
plt.show ()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_176_0.png)

在上面给出的条形图中，我们绘制了两名学生在五个不同科目中获得的分数。我们创建了变量 *indexes*，用作自变量来跟踪 x 轴上的位置，以绘制不同科目中获得的分数。请注意，在第 16 行，我们使用 *indexes + bar_width* 而不是第 14 行中使用的 *indexes* 来指定学生 John 的条形位置。这样做是为了将两个学生的条形彼此分开。第 20 行展示了 `xticks()` 方法的使用，用于将科目名称指定在两个条形的中间，即 *indexes + bar_width / 2*。

我们可以为生成的图表添加标题、标签和图例。要向图表添加标题、标签和图例，我们分别使用 `pyplot` 模块的 `title`、`xlabel`、`ylabel` 和 `legend` 方法。我们将字符串值传递给这些方法，它们会出现在图表上，如输出所示。

## 5.3 饼图

饼图是一种圆形统计图，用于显示**分类变量**的百分比分布。分类变量是代表类别的变量，例如性别、国家名称和宠物类型。整个图表的面积代表 100% 或全部数据。图表中各个扇形的面积表示类别在数据中所占的份额百分比。

饼图在商业沟通中很受欢迎，因为它们可以快速总结业务事件，例如销售和运营。例如，饼图可用于总结调查结果和计算机系统中的内存使用情况。

要绘制饼图，我们使用 `pyplot` 模块中的 `pie()` 函数。以下 Python 代码绘制了一个显示按类型划分的汽车数量的饼图。

```python
# Import libraries
from matplotlib import pyplot as plt
import numpy as np

cars = ['FORD', 'TESLA', 'JAGUAR','AUDI', 'BMW', 'MERCEDES']

numbers_cars = [13, 26, 39, 13, 39, 78]

fig = plt.figure(figsize =(10, 7))
plt.pie(numbers_cars, labels=cars, autopct='%1.1f%%')

plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_178_0.png)

**autopct='%1.1f%%'** 字符串格式用于设置百分比在饼图上的显示格式。

> **延伸阅读——Matplotlib 绘图**

要了解更多关于 Matplotlib 绘图的信息，请查看 Matplotlib 的官方绘图文档。

[https://bit.ly/3jQTBUQ](https://bit.ly/3jQTBUQ)

您可以通过搜索和阅读此文档来探索 Matplotlib 的更多功能。

## 5.4 连续数据的折线图

折线图对于传达一个或多个随空间或时间变化的变量的行为非常有用。折线图显示数据沿划分为等间隔的刻度的趋势。让我们生成一个简单的折线图。

```python
import matplotlib.pyplot as plt

Year = [2000,2001,2002,2003,2004,2005,2006,2007,2008,2009]
inflation_rate = [2.8, 3.2, 4, 3.7, 1.2, 6.9, 7, 6.5, 6.23, 4.5]

plt.plot(Year, inflation_rate, color='red', marker='o')
plt.title('Inflation Rate Vs Year', fontsize=14)
plt.xlabel('Year', fontsize=14)
plt.ylabel('Inflation Rate', fontsize=14)
plt.grid(True)
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_179_0.png)

在这个图表中，我们绘制了某个任意地点的成年人失业率与 2000 年至 2009 年年份的关系。我们使用 Matplotlib 的 `pyplot` 模块中的 `plot()` 函数，将年份值和失业率分别作为 x 轴和 y 轴的值传递给它，以生成折线图。

可以在同一图形上绘制多个图表，如下方的 Python 脚本所示：

## 5.5 散点图

散点图用于在二维平面上可视化两个变量之间的关系。它使用点或标记来绘制两个变量的值，一个变量沿 x 轴，另一个沿 y 轴。

如果一个变量的增加导致另一个变量的增加，反之亦然，我们可以得出结论：两个变量之间存在正线性关系。然而，如果第一个变量的增加导致第二个变量的减少，我们说两个变量之间存在负线性关系。

要绘制散点图，请输入以下代码：

```python
import matplotlib.pyplot as plt
import statistics as st

month_names = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
months = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]

fig, ax = plt.subplots(nrows=1, ncols=1)

ax.set_title("Measures of Center")
ax.set_xlabel("Month")
ax.set_ylabel("Number of times it rained")

ax.scatter([1,2,3,4,5,6,7,8,9,10,11,12], raindata)

plt.xticks(np.arange(12)+1, month_names, color='black')

# draw points for mean, median, mode
ax.plot([st.mean(raindata)], [st.mean(raindata)],
    color='r', marker="o", markersize=15)
ax.plot([st.median(raindata)], [st.median(raindata)],
    color='g', marker="o", markersize=15)
ax.plot([st.mode(raindata)], [st.mode(raindata)],
    color='k', marker="o", markersize=15)

# Annotation
plt.annotate("Mean", (st.mean(raindata),
    st.mean(raindata)+0.3), color="r")
plt.annotate("Median", (st.median(raindata),
    st.median(raindata)-0.7), color="g")
plt.annotate("Mode", (st.mode(raindata), st.mode(raindata)-
    0.7), color="k")

plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_182_0.png)

我们在此图中绘制了给定数据的中心度量。在第 7 至 11 行设置显示选项后，第 13 行的 `scatter()` 函数绘制了一年中 12 个月的降雨天数。

我们还使用第 18 至 20 行给出的命令绘制了给定数据的均值、中位数和众数。第 23 至 25 行用于标注数据的中心度量。

## 5.6 直方图

直方图是一种条形图，它显示数据中数值特征的频率分布或形状。这使我们能够通过视觉检查来发现数据的潜在分布。要绘制直方图，我们将一组数值传递给 `Matplotlib.pyplot` 包的 `hist()` 方法。

例如，以下代码绘制了正态随机变量值的分布。

```python
import matplotlib.pyplot as plt
import numpy as np

# Creating a normal random variable
randomNumbers = np.random.normal(size=10000)

# Draw a histogram
plt.figure(figsize=[10,8])

plt.hist(randomNumbers)
plt.title("Histogram")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_184_0.png)

`SciPy.Stats` 包可用于生成随机变量。然而，这里我们使用了 NumPy 的 `random.normal()` 方法来生成正态分布的数据。此方法的默认设置生成一个均值为零、标准差为 1 的随机变量。

程序输出中显示的图表揭示了 10,000 个数据点中，有超过 2,500 个数据点的值在 0 附近。少数值小于 -3 且大于 3。默认情况下，`hist()` 方法使用 10 个箱（bins）或组来绘制数据的分布。我们可以通过在代码的第 10 行使用 **bins** 选项来更改箱的数量。

```python
plt.hist(randomNumbers, bins=100)
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_185_0.png)

此图比使用 10 个箱生成的前一个图更平滑。从该图可以明显看出，生成的数据遵循正态或高斯分布（钟形曲线）。

也可以在同一图上生成多个直方图。以下示例说明了此概念。

```python
plt.figure(figsize=[10,8])

# Creating random numbers using numpy
x = 0.75 * np.random.randn(10000)
y = 1.5 * np.random.randn(10000) + 5

plt.hist([x, y], bins=100, label=['Zero mean, 0.75 STD', 'Five mean, 1.5 STD'])
plt.xlabel('Value', fontsize=12)
plt.ylabel('Frequency', fontsize=12)
plt.title('Two Histograms Together', fontsize=12)
plt.legend()

plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_186_0.png)

在代码的第 1 行，我们调整了图形的大小。第 4 和 5 行创建了两个正态随机变量。乘数因子 0.75 和 1.5 分别指定了变量 x 和 y 的标准差。第 5 行中的加法 5 将 y 的中心从 0 移动到 5。我们在第 7 行的 `plt.hist()` 函数中指定了标签。调用 `plt.legend()` 将这些标签放置在生成的图上。

## 5.7 创建频率分布

频率分布表示样本数据中各种结果出现的频率。有时，频率分布显示为图表或图形。我们可以使用条形图或直方图来绘制频率分布。此分布的每个条目显示特定组内不同值的出现频率。例如，下表显示了体重在指定范围内的人数频率。

表 5.1：体重在指定范围内的人数出现频率。

| 体重范围 | 频率 |
|---|---|
| 小于 50 kg | 4 |
| 50–60 kg | 15 |
| 60–70 kg | 20 |
| 70–80 kg | 22 |
| 80–90 kg | 5 |
| 90–100 kg | 2 |

以下代码使用条形图绘制表 5.1 中给出的频率分布。

```python
import numpy as np
import matplotlib.pyplot as plt

weight_range = ['less than 50 kg', '50-60 kg', '60-70 kg',
    '70-80 kg', '80-90 kg', '90-100 kg']
num_students = [4, 15, 20, 22, 5, 2]

# plotting the frequency distribution
plt.figure(figsize=[10,8])

plt.bar(weight_range, num_students)
plt.xlabel('Range of weights', fontsize=12)
plt.ylabel('Frequency', fontsize=12)
plt.title('Number of students in different ranges of weight', fontsize=12)
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_188_0.png)

`bar()` 方法接受 x 轴和 y 轴的值，并将 y 的值绘制为垂直条。

当我们同时拥有 x 轴和 y 轴的信息时，我们使用条形图来显示频率分布。然而，有些情况下我们确实有 y 轴的值，但不知道它们属于 x 的哪些值。在这种情况下，使用直方图绘制频率分布更为方便。直方图将数据分成小的等大小的箱，并将 y 变量的出现频率放入相应的箱中。我们确实可以选择更改箱的数量以更好地显示数据。以下代码将频率分布绘制为直方图：

```python
# Plotting the Frequency Distribution with Histogram
import numpy as np
import matplotlib.pyplot as plt

# Creating a normal random variable
randomNumbers = np.random.normal(size=1000)

plt.figure(figsize=[8,6])
plt.hist(randomNumbers, width=0.5, color='r', alpha=0.7)
plt.grid(axis='y', alpha=0.5)
plt.xlabel('Value', fontsize=12)
plt.ylabel('Frequency', fontsize=12)
plt.title('Normal Distribution Histogram', fontsize=12)
plt.show()
```

![](img/5499a8b94540e39d1fffa1dfcf745679_190_0.png)

在此示例中，我们在第6行从正态分布中生成了1,000个数据点。由于我们不知道将数据分成多少组，因此我们使用直方图而不是简单的条形图。我们在代码的第9行使用`hist()`函数绘制直方图。选项`width`、`color`和`alpha`分别用于调整条形的宽度、颜色和颜色透明度。

## 5.8 PMF、PDF与频率分布之间的关系

重要的是要知道，频率分布与概率质量函数和概率密度函数之间存在密切联系。如果我们对频率分布图（无论是条形图还是直方图）的y轴上给出的出现频率进行归一化，就会得到归一化或相对频率。所有事件或数据组的相对频率之和等于1。

我们也知道，与随机变量值相关的所有可能结果的概率之和也为1。因此，一旦我们有了随机变量的频率分布图，我们就可以对其y轴进行归一化，即得到相对频率。通过这种方式，我们获得了随机变量的概率函数。现在，如果随机变量是离散的，我们就得到概率质量函数（PMF）。对于连续随机变量，我们得到概率密度函数（PDF）。

## 5.9 累积频率分布与累积分布函数（CDF）

累积频率分布表示频率分布中一个组及其下方所有组的频率之和。这意味着我们将某个组下方所有组的频率相加，以找到该组的累积频率。我们继续使用表5.1中给出的示例来绘制累积频率分布。

表5.2：体重等于或低于特定范围的人的累积出现频率。

| 体重范围 | 频率 | 累积频率 |
|---|---|---|
| 小于50公斤 | 4 | 4 |
| 50-60公斤 | 15 | 19 |
| 60-70公斤 | 20 | 39 |
| 70-80公斤 | 22 | 61 |
| 80-90公斤 | 5 | 66 |
| 90-100公斤 | 2 | 68 |

如果我们需要找出体重达到70公斤的人数，我们必须将体重在小于50公斤、50-60公斤和60-70公斤范围内的人的频率相加。在这种情况下，我们将得到表5.2第3列中给出的累积频率39。

以下代码将累积频率分布绘制为条形图：

```python
1. import matplotlib.pyplot as plt
2. import numpy as np
3.
4. weight_range = ['less than 50 kg', 'up to 60 kg', 'up to 70 kg',
5.                 'up to 80 kg', 'up to 90 kg', 'up to 100 kg']
6.
7. num_students = [4, 15, 20, 22, 5, 2]
8. cum_freq_students = np.cumsum(num_students)
9.
10. # plotting the frequency distribution
11. plt.figure(figsize=[10,8])
12.
13. plt.bar(weight_range, cum_freq_students)
14. plt.xlabel('Range of weights',fontsize=12)
15. plt.ylabel('Frequency',fontsize=12)
16. plt.title('Number of students up to a specific weight', fontsize=12)
17. plt.show()
```

![](img/5499a8b94540e39d1fffa1dfcf745679_193_0.png)

程序的输出表明，累积频率分布是一个递增函数，因为出现频率永远不会为负。

为了完整性，我们将累积频率分布绘制为连续线。假设我们想知道一个群体中拥有至少特定数量汽车的人数/百分比。我们总共有600人至少拥有一辆汽车。我们使用Pandas存储数据，并首先计算其频率分布，如下所示：

```python
1. import pandas as pd
2. import matplotlib.pyplot as plt
3. 
4. count_people = 600
5. 
6. people_car_data = {'Number of cars': [1, 2, 3, 4, 5, 6, 7,
7.                                       8, 9, 10],
8.                     'People having number of cars': [300,
9.                                                      150, 100, 15, 10, 8, 6, 5, 4, 2]}
10. 
11. df = pd.DataFrame(data=people_car_data)
12. print(df)
13. 
14. df.plot(kind='bar', x='Number of cars', y='People having number of cars',
15.         figsize=(8, 6), color='r');
16. 
17. plt.grid(axis='y', alpha=1)
18. plt.title("Count of People for Number of cars they own",
19.            y=1.01, fontsize=12)
20. plt.ylabel("Count of People", fontsize=12)
21. plt.xlabel("Number of Cars", fontsize=12)
```

输出：

| 汽车数量 | 拥有该数量汽车的人数 |
| :--- | :--- |
| 1 | 300 |
| 2 | 150 |
| 3 | 100 |
| 4 | 15 |
| 5 | 10 |
| 6 | 8 |
| 7 | 6 |
| 8 | 5 |
| 9 | 4 |
| 10 | 2 |

Text(0.5, 0, 'Number of Cars')

![](img/5499a8b94540e39d1fffa1dfcf745679_195_0.png)

根据此频率分布，我们计算并绘制累积频率分布，如下所示。

```python
1. # Cumulative Frequency Graph
2. 
3. df['totalPeople'] = df['People having number of cars'].cumsum()
4. print(df)
5. 
6. df.plot(x='Number of cars', y='totalPeople', kind='line',
7.         figsize=(8, 6))
8. 
9. plt.axhline(y=count_people, color='green', linestyle='--')
10. plt.title("Cumulative Frequency of People having a certain number of cars", fontsize=12)
11. plt.ylabel("Total of People having a certain number of cars", fontsize=12)
12. plt.xlabel("Number of Cars", fontsize=12)
```

输出：

| | 汽车数量 | 拥有该数量汽车的人数 | 总人数 |
|---|---|---|---|
| 0 | 1 | 300 | 300 |
| 1 | 2 | 150 | 450 |
| 2 | 3 | 100 | 550 |
| 3 | 4 | 15 | 565 |
| 4 | 5 | 10 | 575 |
| 5 | 6 | 8 | 583 |
| 6 | 7 | 6 | 589 |
| 7 | 8 | 5 | 594 |
| 8 | 9 | 4 | 598 |
| 9 | 10 | 2 | 600 |

Text(0.5, 0, 'Number of Cars')

![](img/5499a8b94540e39d1fffa1dfcf745679_196_0.png)

随机变量的累积频率分布图，其y轴归一化（即相对频率），给出了累积分布函数（CDF）。将上一个程序第3行给出的命令`df['totalPeople'] = df['People having number of cars'].cumsum()`的右侧除以总数，就得到了归一化的y轴。因此，我们得到了累积分布函数（CDF）。数学上，

$$F(x) = P(X \leq x)$$

其中$F(x)$是CDF，等式的右边表示随机变量$X$取任何小于或等于值$x$的概率。

## 5.10 分位数函数

分位数是一个分割点，它将概率分布或样本观测值的范围划分为具有相等概率的等大小区间。一个著名的分位数例子是数据或概率分布的中位数。中位数是这样一个点：一半的数据值小于中位数，另一半数据值大于中位数。中位数也被称为2-分位数。

将分布划分为四个相等的部分构成四个**四分位数**，而划分为100个相等的部分则构成100个百分位数。当分布被划分为10个相等的部分时，我们得到10个**十分位数**。

**分位数函数**，也称为**逆CDF**或**百分点函数（PPF）**，与随机变量的分布相关。CDF告诉我们随机变量$X$取小于或等于特定值$x$的概率，而分位数函数告诉我们随机变量的值，使得变量小于或等于该值的概率等于给定的概率。数学上，分位数函数$Q(P)$定义为

$$Q(P) = x$$

或

$$Q(P) = \min \{x : F(x) \geq p\} \quad \forall p \in (0, 1)$$

其中等式右边的min表示分位数函数返回所有满足其分布$F(x)$等于或超过概率$p$的x值中的最小值，而"$p$"表示所有概率值都在0到1的范围内。$Q(P)$返回的值$x$服从CDF方程。

$$F(x) = P(X \leq x)$$

PPF或分位数函数可用于从给定分布中获取变量$X$的值/样本。如果$F(x)$是分布函数，我们可以使用分位数函数来生成以$F(x)$为其分布函数的随机变量。

**示例：** 假设随机变量$X$具有以下概率质量$P(X)$和概率分布$F(X)$

$$X=[-2 \quad 0 \quad 1 \quad 3]$$

$$P(X)=[0.2 \quad 0.1 \quad 0.3 \quad 0.4]$$

$$F(X)=[0.2 \quad 0.3 \quad 0.6 \quad 1]$$

我们使用以下Python脚本绘制$F(X)$和分位数函数。

```python
1. ## Quantile function
2. 
3. import numpy as np
4. import matplotlib.pyplot as plt
5. 
6. x = [-2, 0, 1, 3]
7. cdf_func = [0.2, 0.3, 0.6, 1]
```

## 5.11 经验分布函数

经验分布函数（EDF）或简称经验分布，用于描述一个变量的观测样本。该分布在给定点的值等于样本中小于或等于该点的观测值的比例。

EDF是与样本相关联的累积分布函数。它在每个观测点处增加1/n。在任何指定的测量变量值处，其值是小于或等于该指定值的测量变量观测值的比例。

假设一个大小为n的样本具有以下观测值：S = [x₁, x₂, ..., xₙ]。整个样本的经验分布函数由下式给出：

$$F_n(x) = \frac{1}{n} \sum_{i} (1) \quad \text{if } x_i \leq x$$

在特定点$x$处的经验分布值可以通过计算小于或等于$x$的观测值数量来获得。最后，将计算出的数量除以观测值总数。这样，我们就得到了小于或等于$x$的观测值的比例。

我们为以下样本计算经验分布函数：

$S = [0.3 \quad 0.4 \quad 0.3 \quad 0.0 \quad 0.5 \quad 0.6 \quad 0.8 \quad -0.5]$

我们将$S$的元素排序如下：

$S = [-0.5 \quad 0.0 \quad 0.3 \quad 0.3 \quad 0.4 \quad 0.5 \quad 0.6 \quad 0.8]$

该样本的EDF由下式给出：

$F_n(X) = [1/8 \quad 2/8 \quad 3/8 \quad 4/8 \quad 5/8 \quad 6/8 \quad 7/8 \quad 1]$

EDF为我们提供了样本点所来自的累积分布函数的估计。

下面是一个估计EDF的Python脚本：

```python
from matplotlib import pyplot
from numpy.random import normal
from statsmodels.distributions.empirical_distribution import ECDF
import numpy as np

# generate a sample
sample1 = normal(loc=40, scale=5, size=700)
sample2 = normal(loc=20, scale=5, size=1400)
sample = np.concatenate((sample1, sample2))

# plot the histogram
pyplot.hist(sample, bins=50)
pyplot.show()

# fit a edf
ecdf = ECDF(sample)

# get the cumulative probability for values
print('P(x<25): %.3f' % ecdf(25))
print('P(x<50): %.3f' % ecdf(50))
print('P(x<75): %.3f' % ecdf(75))

# plot the edf
pyplot.plot(ecdf.x, ecdf.y)
pyplot.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_204_0.png)

P(x<25): 0.569
P(x<50): 0.993
P(x<75): 1.000

![](img/5499a8b94540e39d1fffa1dfcf745679_204_1.png)

程序的输出首先显示了生成样本的直方图。该样本由两个正态分布组成。我们在输出中显示了x = 25、50和75值的累积概率。可以看出，超过99%的样本的x值小于或等于50。最终的图显示了估计的经验分布函数，该函数收敛于1。

> **动手时间 - 练习**

为了检验你对探索性分析中数据绘图和可视化的理解，请完成以下练习题。问题的答案在本书末尾给出。

## 5.12 练习题

**问题 1：**

我们生成一个 __________ 来绘制数据变量的频率分布。

+   A. 条形图
B. 饼图
C. 直方图
D. 以上任意一种

**问题 2：**

当我们减少直方图中的分箱数量时，图形会变得：

+   A. 扩展
B. 收缩
C. 平滑
D. 粗糙

**问题 3：**

Matplotlib的函数plt.plot()用于创建：

+   A. 散点图
B. 折线图
C. 饼图
D. 以上任意一种

**问题 4：**

累积分布图y轴上绘制的值的范围是

+   A. 0 - 1
B. -3 - 3
C. 0 - 无穷大
D. 取决于随机变量的值

**问题 5：**

分位数图y轴上绘制的值的范围是：

+   A. 0 - 1
B. -3 - 3
C. 0 - 无穷大
D. 取决于随机变量的值

**问题 6：**

当我们有 __________ 数据时，使用饼图。

+   A. 连续型
B. 离散型
C. 连续型或离散型，一次一种类型。
D. 连续型和离散型同时存在。

**问题 7：**

Matplotlib的函数plt.plot()可以绘制 _______________

+   A. 随时间变化的数据
B. 随空间变化的数据
C. 随时间和空间变化的数据
D. 任何两个变量，其中一个依赖于另一个。

**问题 8：**

y轴上具有归一化值的 _______________ 图为我们提供了概率密度函数或概率质量函数。

+   A. 折线图
B. 条形图
C. 直方图
D. 以上所有。

# 统计推断

## 6.1 统计推断基础及其工作原理？

在大多数现实世界的情况下，我们拥有样本数据，但我们无法访问我们感兴趣的整个总体。例如，我们想计算参加某个考试的所有城市学生的平均分数。通常，收集所有学生的分数并不容易。在这种情况下，我们测量/抽取一小部分学生的样本，这部分样本代表了参加该特定考试的所有城市学生的总体。

描述性统计为我们提供了关于样本数据的信息。例如，我们抽取某个考试中100名学生的分数样本。我们计算样本的属性，如均值和标准差，以获得关于这100名学生的有价值信息。这些属性被称为**统计量**。第4章讨论了如何从样本数据计算统计量。

总体的属性被称为总体的**参数**。**统计推断**（或推断统计）包括允许

## 6.1 统计推断

统计推断使我们能够利用总体样本的信息，对总体做出决策（即进行推广）。因此，拥有一个能够以相当高的精度代表总体的样本非常重要。

统计推断技术主要处理以下两方面：

- (1) 参数估计（学习）和
- (2) 假设检验。

在参数估计中，我们假设样本数据来自某个统计模型或特定的概率分布。通过分析样本，来估计所假设模型或概率分布的参数。例如，如果我们假设数据服从正态分布，我们就必须估计该正态分布的均值和标准差。

在假设检验中，我们需要检验关于所研究总体的某些假设。

例如，在医学研究中，研究人员可能需要根据实验数据和证据，判断某种特定食物或药物是否对疾病有影响。因此，会提出食物或药物对疾病有显著影响的假设。这个假设可能成立，也可能不成立，需要检验其真实性。假设检验用于接受或拒绝这些假设。

## 6.2 统计模型与学习

统计推断的方法对可用数据做出合理的假设。统计模型是关于观测数据生成过程的一组假设。

例如，一家公司花钱为其产品做广告，以提高不同门店的销售额。该公司广告支出（美元）与销售额（美元）之间的关系如图6.1所示。因此，上述问题的模型可以是广告与销售额之间的线性关系或一条直线。一个对数据做出准确假设的良好模型对于统计推断至关重要。

![](img/5499a8b94540e39d1fffa1dfcf745679_210_0.png)

**图6.1：** 广告支出（美元）与销售额（美元）之间的关系。图上的每个点代表一家门店的数据。这条线捕捉了数据的整体趋势。

统计模型是从观测数据中构建的，这些数据有时被称为**训练数据**。模型创建后，用于对未来数据（或**测试数据**）进行推断或预测。推断模型参数（例如，简单线性模型的斜率和截距）的过程有时被称为**学习**（或学习模型的参数）。

**回归**是一种统计方法，它寻找输入变量和输出变量之间的关系，以便利用这种关系预测给定输入值下输出变量最可能的值。回归假设输出变量是连续的，这与处理离散输出变量的**分类**方法相反。

线性回归模型的目标是找到一个或多个独立输入特征与一个依赖于这些输入特征的连续目标变量之间的关系。当只有一个特征时，称为**单变量或简单线性回归**。

普通最小二乘法（OLS）是求解回归模型产生的数学方程的众多数学技术之一。求解的结果就是回归模型的未知参数。

假设我们只有一个输入变量 $x$，例如图6.1中的广告支出。我们假设线性回归模型。那么，这个模型可以用一条直线的方程来数学描述。

$$f(x) = mx + c$$

参数 $m$ 是直线的斜率，参数 $c$ 是在纵轴上的截距。$f(x)$ 是待估计的函数，它近似输出变量，例如销售额（美元）。线性模型的参数 $m$ 和 $c$ 需要通过学习来确定，以找到通过数据点的最优直线，使得直线与数据点之间的误差最小。

考虑有多个输入特征 $x_1, x_2, x_3$ ... 的情况。以图6.1为例，这些特征可以是不同的广告媒介：电视、新闻、社交媒体等。假设所有输入特征与目标变量 $y$ 都存在线性关系。仍然可以假设一个线性模型如下：

$$f(x) = m_1x_1 + m_2x_2 + m_3x_3 + \cdots + c.$$

在这种情况下，需要学习的参数是 $c$, $m_1$, $m_2$, $m_3$ 等等。由于存在多个特征，这是一个多变量参数学习问题。这种情况下的回归被称为**多元线性回归**。

## 6.3 推断的基本概念

### 6.3.1 点估计

点估计的过程利用观测数据来计算与未知总体相关的一个点或单个值。这个点通常是一个参数，例如总体的均值或标准差。

在下面的例子中，我们从样本均值估计总体均值。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.stats as stats

np.random.seed(12345)
population = stats.poisson.rvs(loc=12, mu=24, size=10000)
print('The population mean is', population.mean())
pd.Series(population).hist(density=True, z-order = 1,
   alpha=1, label = 'Population Histogram')

# We estimate mean by taking a sample out of original population
np.random.seed(12345)
sample = np.random.choice(a= population, size=500)  # Sample 500 values
print ('The sample mean is', sample.mean())
pd.Series(sample).hist(density=True, z-order = 2,
    alpha=0.5, label = 'Sample Histogram')
plt.legend()

# We check the difference between two means
print("Difference of the means is " ,population.mean() -
    sample.mean() )  # difference between means
```

输出：
The population mean is 35.9784
The sample mean is 35.544
The difference of the means is 0.43440000000000367

![](img/5499a8b94540e39d1fffa1dfcf745679_213_0.png)

代码的第6行和第12行使用了种子值12345，以确保每次运行代码时得到相似的结果。我们生成了一个包含10,000个样本的泊松随机变量，其预期（平均）发生率为24，起始点为12，如代码第7行所指定。

在代码的第13行，我们使用NumPy库的random.choice()函数从生成的泊松分布中抽取了500个样本。从输出可以看出，样本均值对总体均值提供了非常好的近似，因为均值之间的差异非常小。如果我们减小样本量，可能就无法得到对总体均值的良好估计。

类似地，总体方差或标准差的点估计可以从样本方差或样本标准差计算得出。

### 6.3.2 区间估计

与点估计相反，区间估计旨在找到未知总体中感兴趣值的一个范围。

![](img/5499a8b94540e39d1fffa1dfcf745679_214_0.png)

**图6.2：** 一个正态分布总体的点估计和区间估计，其真实均值 μ 位于分布的中心。

估计的准确性通常随着样本量的增大而提高。然而，给定样本的点估计恰好对应于真实总体均值的情况非常罕见。因此，在许多情况下，更倾向于计算一个区间，我们期望感兴趣的参数落在这个区间内。这种区间的估计称为区间估计。

例如，对学生考试成绩的随机抽样可能给出一个从65到75的区间，我们期望所有成绩的真实平均值落在这个区间内。端点值65和75取决于样本和计算出的样本均值。随着样本量的增加和我们抽取大量样本，不同样本计算出的均值之间的变异性会减小。因此，估计的均值（总体参数 μ）很可能更接近参加该特定考试的所有学生总体的真实均值。

设 θ 为待估计的参数。它可以是均值、标准差或任何其他点。设 θ_L 和 θ_U 为区间的下限和上限。差值 θ_U - θ_L 给出了我们期望真实总体参数以一定概率落入的范围。区间估计技术试图找到这个差值 θ_U - θ_L。区间估计分为：

- 置信区间（频率派推断）或
- 可信区间（贝叶斯推断）。

我们将在第7章和第8章讨论这些内容。

## 6.4 假设检验

有时，统计学家需要检验关于所研究总体的某些假设，也称为**统计假设**。例如，在分析患者的样本数据时，研究人员可能需要研究某种特定疾病的起源。

根据实验数据和证据，研究人员可能需要做出判断，例如，COVID-19是否通过穿山甲传播给人类。在此案例中，假设是COVID-19通过穿山甲在人类中传播。这个假设或假定可能成立，也可能不成立。因此，必须检验其真实性。**假设检验**的过程，作为一种统计推断方法，被统计学家用来接受或拒绝统计假设。

必须收集患者的数据，以研究某种食物与疾病之间的关系。例如，一个统计假设可以是“*摄入过多咖啡因会增加患癌风险*”。现在，这个假设可能成立，也可能不成立。基于数据分析，我们必须判断上述假设的真实性。

为了检验一个假设是否成立，我们必须研究整个总体。由于我们通常无法获得总体数据，我们分析来自总体的随机样本。如果发现观测数据与假设不一致，则拒绝该假设。

### 6.4.1 原假设与备择假设

假设检验需要一个统计模型来解释数据。在频率推断中，待估计的参数被假定为服从正态分布。现在，观测数据可能与假设的数据分布一致，也可能矛盾。基于数据分析，我们定义两个不同的统计假设：

1.  **原假设**，记为 H₀，意味着观测数据与假设的分布一致。原假设通常描述结果仅由偶然因素造成。这意味着我们必须检验数据与我们假设的一致性。除非观测数据/证据显示不同，否则原假设被假定为真。如果观测数据与原假设一致，则接受原假设。

2.  **备择假设**，记为 H₁，表明观测数据与我们的假设矛盾。在这种情况下，我们拒绝原假设并接受备择假设。

例如，在抛硬币实验中，我们想确定一枚硬币是否公平。原假设将是：当这枚硬币被多次抛掷时，正面和反面出现的次数相等。备择假设将是：正面和反面出现的次数不同。我们可以用数学方式表达这些假设为：

原假设 = H₀: P = 0.5
备择假设 = H₁: P ≠ 0.5

现在，硬币被抛掷100次，结果是70次反面，30次正面。根据这个实验数据，我们倾向于拒绝原假设。因此，基于观测数据的证据，我们可能判定这枚硬币不公平。

此外，在法律原则中，*无罪推定*，在被证明有罪之前，嫌疑人被假定为无罪。在这种情况下，原假设和备择假设将是：

原假设 = H₀: 嫌疑人无罪，
备择假设 = H₁: 嫌疑人有罪。

如果证据有利于嫌疑人，则宣布其无罪（不拒绝原假设）。另一方面，如果证据不利于嫌疑人，则定罪（拒绝原假设，选择备择假设）。

### 6.4.2 假设检验的步骤

在**假设检验**中，遵循一个程序来拒绝或接受原假设。

1.  建立原假设和备择假设，使得如果一个假设为真，另一个必须为假。
2.  阐述使用观测数据评估原假设的计划。这个计划通常使用一个单一的检验统计量，例如样本数据的均值。
3.  检查观测数据以计算检验统计量的值，例如均值。
4.  应用决策规则，从结果中推断是接受还是拒绝原假设。样本数据中检验统计量的值如果不太可能出现，可能导致拒绝原假设。

## 6.5 假设检验中使用的重要术语

### 6.5.1 抽样分布

让我们从感兴趣的总体中抽取所有可能的特定大小的样本，并为每个抽取的样本计算一个统计量，例如样本均值或标准差。自然地，计算出的统计量会因样本而异。如果我们绘制这个统计量的概率分布，会得到一个称为该统计量的**抽样分布**的分布。

统计学中一个重要的定理是**中心极限定理**，它涉及抽样分布。假设我们从感兴趣的总体中抽取足够大的随机样本。每次我们需要抽取一个样本时，我们将前一个样本放回总体中。这称为有放回抽样。中心极限定理指出，即使原始总体可能服从也可能不服从正态分布，各个样本计算出的均值的抽样分布将近似服从正态分布。

### 6.5.2 假设检验中的错误

执行假设检验可能导致两种类型的错误之一：

1.  **第一类错误**通常发生在我们拒绝一个实际上为真的原假设时。发生这种错误的概率称为**显著性水平**，记为 Alpha α。α的值由统计学家在调查数据之前根据手头的问题设定。通常，它被设定为0.005、0.01或0.05。
2.  **第二类错误**发生在原假设为假时我们未能拒绝它。犯第二类错误的概率记为 Beta β。不犯第二类错误或正确拒绝原假设的概率称为**检验功效**。

表6.1：假设检验总结。

| 决策 | 原假设 H₀ 为真 | 原假设 H₀ 为假 |
| :--- | :--- | :--- |
| 接受 H₀ | (1- α) 置信水平 | β (第二类错误) |
| 拒绝 H₀ | α (第一类错误) | (1- β) 检验功效 |

### 6.5.3 统计假设检验

统计假设检验中有两种常见的检验。它们如下所示：

**单侧检验**的拒绝域仅位于抽样分布的一侧。例如，如果原假设是均值大于或等于2，备择假设是均值小于2。拒绝域是抽样分布中2左侧的数字范围，即小于2。

**双侧检验**的拒绝域位于抽样分布的两侧。例如，原假设是均值等于2。备择假设是均值小于或大于2。拒绝域是抽样分布两侧的数字范围。

如果我们有足够大的样本可用，我们假设抽样分布为正态分布。在这种情况下，我们使用z分数进行检验。然而，当我们无法获得大样本量时，例如超过30个样本，我们则借助t分布进行检验。

t分布，也称为学生t分布，与正态分布相似，但尾部比正态分布更重。这意味着t分布比正态分布有更大的概率观测到极端值，因为它有更重的尾部。当我们的样本量较小且总体方差未知时，我们进行t检验而不是z检验来进行假设检验。

### 6.5.4 z值（z分数）

**z值**，也称为z分数，是标准差的度量。它衡量观测值在正态分布中距离均值有多少个标准差。例如，z值 = 2 表示观测值距离均值2个标准差。以下是计算z值的公式：

$$z = \frac{(x - \mu)}{\sigma}$$

其中x、μ和σ分别是曲线上的数据点、均值和标准差。z分数表示从负无穷到z值的正态分布曲线下的面积。回顾第3.6.3节关于正态分布的内容，曲线从-σ到+σ下的面积占总面积的68.3%。此外，曲线从-2σ到+2σ下的面积占总面积的95.5%。

![](img/5499a8b94540e39d1fffa1dfcf745679_221_0.png)

**图6.3：** 正态分布中的z分数。

z值的计算首先是从数据点x中减去分布的均值μ。此操作将分布中心化到0。其次，我们将x与μ的差值除以标准差σ，以获得单位标准差的标准正态分布。然后，通过计算正态曲线下直到z值的面积来计算z分数。

z分数等于、小于和大于0分别表示元素等于、小于和大于均值。z分数等于−2 / 2分别表示数据点比均值低2个标准差 / 高2个标准差。

当样本数据点数量较大时，约68%的元素z分数在−1和1之间；约95%的z分数在−2和2之间；约99%的z分数在−3和3之间。

### 6.5.5 p值

对观测数据的检验利用了拒绝或接受原假设的决策规则。这些决策规则通过一个称为p值的概率值来描述。

为了理解p值，我们首先描述一些重要的术语。

- 1. **接受域**描述了一个值的范围。如果检验统计量落在此范围内，则不拒绝原假设。接受域的选择方式使得犯第一类错误的概率等于显著性水平。
- 2. **临界域**或**拒绝域**包含接受域之外的值的集合。如果检验统计量落在拒绝域内，则在α显著性水平下拒绝原假设。
- 3. **显著性水平**是当原假设为真时拒绝它的概率。显著性水平α用于假设检验，以找出数据支持的假设。例如，0.05的显著性水平表示，当实际没有差异时，存在5%的概率认为样本与我们的原假设所代表的总体之间存在实际差异。较低的显著性水平意味着需要更强的证据来拒绝原假设。

**图6.4：** 对于95%置信区间，(a) 单尾（左尾）、(b) 单尾（右尾）和 (c) 双尾检验的接受域（未阴影）和拒绝域（阴影）。如果p值落在阴影区域，则认为拒绝原假设是显著的。

**p值**是在原假设正确的前提下，获得至少与实际观测结果一样极端的检验结果的概率。它衡量了支持原假设的证据强度。如果p值小于显著性水平，我们拒绝原假设。

非常小的p值意味着在原假设下，如此极端的观测结果不太可能出现。p值与显著性水平α进行比较。如果p值小于α，我们得到了一个非常不可能的观测值。因此，我们说结果在统计上是显著的，因为样本数据为我们提供了这一证据。

在这种情况下，我们拒绝原假设，因为在原假设下，观测到与检验统计量的抽样分布一致的数据的可能性非常小。

在正态分布的尾部，我们得到高幅度的z值，对应于小的p值。获得这些值表明，观测到的样本来自我们原假设所代表的模式的可能性非常小，即我们拒绝原假设。

例如，假设总体均值为10，均值的范围是从9.5到10.5。如果我们发现样本平均值超出给定范围，则拒绝原假设。否则，差异被认为仅由偶然因素造成。

让我们使用95%的置信水平，相关的显著性水平α为0.05（5%）。对应于0.025（2.5%）、0.05（5%）、0.95（95%）和0.975（97.5%）的z分数分别为−1.96、−1.64、1.64和+1.96。

**表6.1：** 95%置信水平（显著性水平α为5%）的z分数。

| 检验类型 | 接受域中的z分数范围 |
| :--- | :--- |
| 左尾 | −∞（负无穷）到 +1.64 |
| 右尾 | −1.64 到 ∞（正无穷） |
| 双尾 | −1.96 到 +1.96 |

对于双尾检验的95%置信区间，如果z分数在−1.96和+1.96之间，p值将大于0.025。我们不拒绝原假设。

当z分数超出-1.96 - 1.96范围时，例如2.8，相应的p值将小于0.025。在这种情况下，可以立即拒绝原假设。

请注意，z值和p值都与标准正态分布相关。这些方法不适用于其他分布。因此，由于中心极限定理，我们假设我们的抽样分布是正态分布。

假设我们有500名学生的成绩，平均分为60。我们想知道获得某个分数（例如85分）的概率。让我们将学生成绩绘制为直方图。

```python
1. np.random.seed(123)
2. student_score = np.random.normal(60, 10, 500).round()
3. plt.hist(student_score, bins = 10, density=True)
4. plt.show()
5. print('The mean student score is', student_score.mean())
6. print('The mean student score is', student_score.mean())
7.
```

输出：

The mean student score is 59.626

代码第1行使用随机种子以重现结果。第2行生成500个正态分布的随机数，并通过使用round()函数四舍五入为整数。这些数字的平均值设置为60，而标准差使用10。

输出显示平均学生成绩为59.626，直方图显示成绩近似正态分布。可以使用scipy.stats函数z-score()将学生成绩标准化，以获得均值为零、单位标准差的标准正态分布。这里，我们使用公式：

$$z = \frac{(x - \mu)}{\sigma}$$

来获得与特定值对应的z值。例如，我们已知一个班级学生的平均分数为85。我们想找出在另一个有500名学生、平均分为60的班级中，获得85分的概率。首先，我们计算与85分对应的z值。

```python
1. z-score = ( 85 - student_score.mean() ) / student_score.std()
2. z-score
Output:
2.5215872335107994
```

由于概率分布下的面积为1，假设概率为0.95，对应于分布下95%的面积。因此，在分位数函数（也称为逆累积分布函数或百分点函数）中，我们指定概率值以获得点的百分比。

在标准正态分布中，95%的点对应于z值1.645，使用以下命令。从概率或点的百分比查找此z值的Python代码如下：

```python
1. stats.norm.ppf(0.95)
Output:
1.6448536269514722
```

如果我们需要找出，例如，前5%学生的分数以上是多少，我们输入以下代码：

```python
1. stats.norm.ppf(0.95)*student_score.std()+student_score.mean()
Output:
76.17768434215024
```

此代码使用以下公式将z值转换为正态分布中对应的x值，该公式直接来自计算z值的公式。

$x = z\sigma + \mu$

代码的输出意味着，如果一个学生的分数高于76.178，他们就属于前5%的分数。我们使用以下Python脚本从我们第二个班级85分平均分对应的z分数中找出p值。

```python
1. marks_to_check = 85
2. z-score = ( marks_to_check - student_score.mean() ) / student_score.std()  # getting z-score
3. p_val = 1 - stats.norm.cdf(z-score)  # getting the p-value
4. print(f'The z-score = {z-score:0.3f} and the p-value = {p_val:0.3f}')
Output:
The z-score = 2.522 and the p-value = 0.006
```

第2行将x值转换为对应的z分数，而第3行计算p值。stats.norm.cdf(z-score)计算z分数左侧正态曲线下的面积。我们从1中减去此面积，以获得z分数右侧曲线下的面积。第4行使用f-string格式，0.3f将浮点数显示为3位小数。

正的z分数2.522意味着85分距离均值约2.5个标准差。此外，p值0.006意味着从平均分为60分、标准差为10分的500名学生样本中获得这些分数的概率约为0.6%。

现在，如果我们设定5%的显著性水平，我们可以将其与计算出的0.6%的p值进行比较。如果我们假设获得85分是常见的，我们可以拒绝我们的假设，因为0.6%小于5%的显著性水平。

我们在第7章中利用z值和p值进行假设检验。

> **延伸阅读**
> 关于点估计和区间估计的更多信息，请参阅：
> https://bit.ly/365cSNu
> 有关假设检验的更多信息，请访问：
> https://bit.ly/38bWyNm

## 6.6 练习题

**问题1：**
以下哪种检验用于根据观测数据做出决策？

- A. 概率
- B. 假设
- C. 统计
- D. 以上都不是

**问题2：**
以下哪个值最常用于衡量统计显著性？

- A. p
- B. μ
- C. σ
- D. 以上都是

**问题3：**
使用样本来估计总体参数被称为：

- A. 统计干扰
- B. 统计推断
- C. 统计应用
- D. 以上都不是

**问题4：**
一个较大的正z分数，例如3，意味着所考虑的值是__________，相应的p值将是__________。

- A. 高度可能，小
- B. 高度可能，大
- C. 不太可能，小
- D. 不太可能，大

**问题5：**
一个较小的正z分数，例如0.5，意味着所考虑的值是__________，相应的p值将是__________。

- A. 高度可能，小
- B. 高度可能，大
- C. 不太可能，小
- D. 不太可能，大

**问题6：**
在单尾检验中，置信水平设置为90%。如果p值小于__________，我们拒绝原假设。

- A. 0.01
- B. 0.5
- C. 0.05
- D. 0.1

**问题7：**
在双尾检验中，置信水平设置为90%。如果p值小于__________，我们拒绝原假设。

- A. 0.05
- B. 0.5
- C. 0.025
- D. 0.25

# 7 频率派推断

第6章指出，大多数统计推断技术要么是：

1. 参数估计（学习），要么是
2. 假设检验。

在参数估计中，我们必须估计统计模型或分布的参数。在假设检验中，我们必须检查关于所考虑总体的某些假设。

这些假设必须被检验其真实性。假设检验的方法用于接受或拒绝这些假设。在接下来的章节中，我们将介绍参数和非参数估计方法以及假设检验的方法。

## 7.1 参数推断

**参数模型**属于一类统计模型，通过它我们可以使用**有限集合**的固定参数来表示总体。参数模型也可以用概率分布来定义，这些分布可以由有限数量的参数表示。

线性模型可以用直线的参数来描述：斜率和截距。为了估计对应于未见未来测试数据的目标变量，我们只需要模型的参数。

此外，如果假设一个总体服从正态分布，它可以用正态分布的两个参数来定义：均值和标准差。因此，假设正态分布的模型被称为参数模型。利用参数模型的学习算法示例包括：

- 线性**回归**，
- 逻辑回归（**分类**），以及
- 朴素贝叶斯分类。

线性回归使用输入变量来估计连续的输出目标变量，而逻辑回归试图估计离散的输出变量。我们估计离散输出标签或类别的问题被称为分类问题。

为了在Python中实现线性回归（一种参数模型），我们使用以下程序：

```python
from pandas import DataFrame
import statsmodels.api as sm
import seaborn as sns
import matplotlib.pyplot as plt

StockMarketData = {
    'Year': [2001,2002,2003,2004,2005,2006,2007,2008,2009,
             2010,2011,2012,2013,2014,2015,2016,2017,2018,2019,2020,2021],
    'InterestRate': [2, 2.15, 2.45, 2.75, 2.3, 2.65, 3.5,
                     3.15,3.25,4.15,4.5,3.45,3.75,5.25,5.75,5.5,3.05,6,6.2,6.05,6.3],
    'UnemploymentRate': [5.1,5.1,5.3,5.2, 5.7, 4.9,
                         6, 4.9, 4.8, 4.1, 3.2 ,3.1, 4.1, 4.1, 3.9, 3.2, 3.2,
                         4.1,4.2,4.4,4.6],
    'StockPrice': [30000,30010,30500,32104,27098,28459, 33512,29565,30931,34958,33211,34293,36384,38866,38776,40822,
                   35704,36719,40000,40500,42300]
}

df = DataFrame(StockMarketData,columns=['Year',
'InterestRate','UnemploymentRate','StockPrice'])
print(df)

# here we have 2 variables for the multiple linear regression.
#If you just want to use one variable for simple linear regression,
#then use X = df['Interest_Rate'] or X = df['UnemploymentRate']
X = df[['InterestRate', 'UnemploymentRate'] ]
Y = df['StockPrice']

sns.regplot(x=X['InterestRate'],y=Y)
plt.show()
sns.regplot(x=X['UnemploymentRate'],y=Y,color='r')
plt.show()

X = sm.add_constant(X) # adding a constant for y-intercept

model = sm.OLS(Y, X).fit()

predictions = model.predict(X)
print("Predictions:\n",predictions)
print_model = model.summary()
print(print_model)
```

输出：

| | Year | InterestRate | UnemploymentRate | StockPrice |
|---|---|---|---|---|
| 0 | 2001 | 2.00 | 5.1 | 30000 |
| 1 | 2002 | 2.15 | 5.1 | 30010 |
| 2 | 2003 | 2.45 | 5.3 | 30500 |
| 3 | 2004 | 2.75 | 5.2 | 32104 |
| 4 | 2005 | 2.30 | 5.7 | 27098 |
| 5 | 2006 | 2.65 | 4.9 | 28459 |
| 6 | 2007 | 3.50 | 6.0 | 33512 |
| 7 | 2008 | 3.15 | 4.9 | 29565 |
| 8 | 2009 | 3.25 | 4.8 | 30931 |
| 9 | 2010 | 4.15 | 4.1 | 34958 |
| 10 | 2011 | 4.50 | 3.2 | 33211 |
| 11 | 2012 | 3.45 | 3.1 | 34293 |
| 12 | 2013 | 3.75 | 4.1 | 36384 |
| 13 | 2014 | 5.25 | 4.1 | 38866 |
| 14 | 2015 | 5.75 | 3.9 | 38776 |
| 15 | 2016 | 5.50 | 3.2 | 40822 |
| 16 | 2017 | 3.05 | 3.2 | 35704 |
| 17 | 2018 | 6.00 | 4.1 | 36719 |
| 18 | 2019 | 6.20 | 4.2 | 40000 |
| 19 | 2020 | 6.05 | 4.4 | 40500 |
| 20 | 2021 | 6.30 | 4.6 | 42300 |

![](img/5499a8b94540e39d1fffa1dfcf745679_237_0.png)

![](img/5499a8b94540e39d1fffa1dfcf745679_238_0.png)

**预测结果：**

```
0     28900.344332
1     29278.508818
2     29868.786739
3     30708.141239
4     29158.520145
5     30705.108162
6     31934.759459
7     31965.656451
8     32300.791636
9     35150.957245
10    36780.570789
11    34216.444907
12    34142.518613
13    37924.163482
14    39350.762825
15    39301.667368
16    33124.980749
17    39814.985916
18    40236.179705
19    39691.964165
20    40156.187256
dtype: float64
```

```
OLS Regression Results
==============================================================================
Dep. Variable:              StockPrice   R-squared:                       0.837
Model:                            OLS   Adj. R-squared:                  0.819
Method:                 Least Squares   F-statistic:                     46.28
Date:                Tue, 29 Sep 2020   Prob (F-statistic):           8.04e-08
Time:                        12:28:34   Log-Likelihood:                -186.95
No. Observations:                  21   AIC:                             379.9
Df Residuals:                      18   BIC:                             383.0
Df Model:                           2                                          
Covariance Type:            nonrobust                                          
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const       2.809e+04   3439.149      8.168      0.000    2.09e+04    3.53e+04
InterestRate  2521.0966    327.644      7.695      0.000    1832.742    3209.451
UnemploymentRate -830.2553    583.165     -1.424      0.172   -2055.439     394.929
==============================================================================
Omnibus:                        2.076   Durbin-Watson:                   1.924
Prob(Omnibus):                  0.354   Jarque-Bera (JB):                1.594
Skew:                          -0.509   Prob(JB):                        0.451
Kurtosis:                       2.114   Cond. No.                         51.0
==============================================================================

Warnings:
[1] Standard Errors assume that the covariance matrix of the errors is correctly specified.
```

在这个程序中，我们想要基于两个独立变量——利率和失业率——来预测股价。首先，我们导入Pandas、Statsmodels.api、Seaborn和Matplotlib库。我们在第6到11行将数据保存在一个字典中。接下来，我们在第13行从保存的字典构建一个Pandas DataFrame。

我们使用代码的第14行显示完整的数据，该行打印DataFrame df。输出中有四列：年份、利率、失业率和股价。

线性回归中的X和Y变量分别在第19行和第20行构建。请注意，变量X包含了两个自变量——利率和失业率——的数据。由于我们使用多个（2个）输入变量来估计输出变量股票价格，这就变成了一个**多元线性回归**问题。

第22至25行使用Seaborn库的回归图绘制数据，以找出因变量相对于自变量的总体趋势。输出的图表用于直观地观察数据的总体趋势。例如，第一张图的趋势显示利率与股票价格之间存在正相关关系，而第二张图则显示失业率与股票价格之间存在负相关关系。

第27行用于向变量X添加一个常数列。statsmodel.api模块需要这个常数来求取y轴截距项。最后，第29行使用普通最小二乘法（OLS）这一数学算法来拟合数据，以求出多元线性回归模型的参数（系数）。

普通最小二乘法（OLS）回归结果展示了大量关于所学模型的统计信息和有用信息。模型的参数以系数形式给出：

const = 2.809e+04,
Interest Rate = 2521.0966 和
Unemployment Rate = −830.2553。

请注意，利率的正参数（斜率）表明因变量/目标变量股票价格与此自变量存在正相关关系，而负值——830.2553——则表明失业率与股票价格成反比。这一点从程序生成的图中也可以明显看出。

参数模型更简单且更容易解释。由于固定参数数量有限，它们通常比非参数模型更快。学习这些模型的参数所需的数据量也较少。但缺点是，它们通常适用于底层数据结构不太复杂的问题。

## 7.2 置信区间

区间估计通过指定一个值来形成。0.95的值表示，如果实验重复进行，并绘制样本统计量的抽样分布，那么在95%的情况下，这些分布会在感兴趣的区间内捕获真实参数。

由于这个值给了我们一种关于真实参数的确定性，我们称这个值为**置信水平**。由于我们处理的是置信水平，我们将感兴趣的区间称为**置信区间**。最好选择一个具有高置信水平或置信度的短区间。与其有99%的把握认为某电子设备的平均寿命是1到10年，不如有95%的把握认为其平均寿命是4到5年。

由于我们假设抽样过程重复进行并相应地绘制抽样分布，我们是在**频率统计学**的框架下解释概率。

置信区间的Python实现如下：

```python
import numpy as np
import scipy.stats as stats

N=1000     # 样本大小
gamma=0.95 # gamma = 1-alpha (也称为置信水平)
alpha = 1 - gamma

# 总体的均值和标准差
mu=5
sigma=3

# 大小为N的正态分布样本数据
x=np.random.randn(N)*sigma+mu

# 计算样本数据的均值和标准差
mu_sample=np.mean(x)
sigma_sample=np.std(x, ddof=1) # 自由度差ddof=1表示样本标准差除以N-1而不是N。

print('样本均值: mu_sample : %f' % mu_sample)
print('样本标准差: sigma_sample : %f' % sigma_sample)


# 使用正态分布计算95%置信水平
l1=stats.norm.ppf(0.025) # 下百分位数
u1=stats.norm.ppf(0.975) # 上百分位数
print('使用正态分布的mu_sample置信区间 : (%f, %f)' %
    (mu_sample+l1*sigma_sample/np.sqrt(N), mu_sample+u1*sigma_sample/np.sqrt(N)))
```

输出：
```
样本均值: mu_sample : 3.940637
样本标准差: sigma_sample : 2.758312
使用正态分布的mu_sample置信区间
: (2.859398, 5.021875)
```

我们指定了1,000个样本点和0.95的置信水平。数据在代码的第13行进行采样。这些数据来自一个均值为5、标准差为3的正态分布，如代码第9行和第10行所指定。样本均值和标准差使用代码的第19行和第20行打印。由于百分点函数或分位数函数用于在给定概率作为函数输入时获取随机变量的值。

因此，我们使用`stats.norm.ppf`并在正态曲线上指定下点α/2 = (1-.95)/2 = 0.05/2 = 0.025或2.5%和上点1-α/2 = 1- (1-.95)/2 = 1- 0.05/2 = 1- 0.025 =0.975或97.5%。作为回报，我们得到对应于2.5%和97.5%的z分数-1.96和1.96。这在代码的第24行和第25行完成。最后，我们使用代码第27行的公式打印置信区间。

> 置信区间 = ($\bar{\mu} - z_{\frac{\alpha}{2}} \frac{\sigma}{\sqrt{n}}$) 到 ($\bar{\mu} + z_{\frac{\alpha}{2}} \frac{\sigma}{\sqrt{n}}$)

其中$\bar{\mu}$表示均值的点估计，$z_{\alpha/2}$是接受域和拒绝域交界处的z分数，$\sigma/\sqrt{n}$是均值抽样分布的标准差，也称为标准误（SE）。

## 7.3 非参数推断

在**非参数模型**中，模型的结构不是预先定义的。相反，它取决于数据。随着收集到越来越多的数据，模型的参数数量会相应变化以拟合数据。并非非参数模型没有任何参数，而是参数数量不固定。

利用非参数模型的学习算法示例包括：

- 直方图
- 核密度估计（KDE）
- 非参数回归和
- K近邻（KNN）。

直方图和核密度估计（KDE）方法都为我们提供了随机变量概率密度函数（PDF）的估计。在非参数回归中，参数大小取决于可用数据。KNN在可用数据中寻找与测试数据点最近的$K$个点用于估计。它可用于回归和分类问题。

非参数方法如KDE从有限的数据样本对总体进行推断。这些方法使用众多非负对称数学函数之一的核函数。核函数的例子包括均匀分布、三角分布、高斯分布和余弦函数。

![核函数示例。](img/5499a8b94540e39d1fffa1dfcf745679_245_0.png)

图7.1：核函数示例。

直方图通过计算不同区域的数据点数量来估计PDF，而KDE是一个定义为每个数据点上核函数之和的函数。与直方图相比，KDE能给出更好的PDF估计。

![Statsmodels库中可用的核函数。](img/5499a8b94540e39d1fffa1dfcf745679_245_1.png)

图7.2：Statsmodels库中可用的核函数。

为了使用KDE估计单变量情况下的PDF，我们使用**sm.nonparametric.KDEUnivariate**。

为了在Python中实现非参数核密度估计，我们首先导入必要的包。

```python
%matplotlib inline
import numpy as np
from scipy import stats
import statsmodels.api as sm
import matplotlib.pyplot as plt
from statsmodels.distributions.mixture_rvs import mixture_rvs

# 为可重现的结果设置随机数生成器种子
np.random.seed(12345)
```

我们使用函数**%matplotlib inline**来渲染图形，使其成为notebook的一部分。

当我们提到seed()并输入一个特定数字，比如0或12345时，我们确保总是生成相同的随机数集。因此，它用于重现结果。

我们从已知分布中采样如下：

```python
# 两个分布的位置（中心）、尺度（离散度）和权重
pdf1_loc, pdf1_scale, pdf1_weight = -1 , .5, .25
pdf2_loc, pdf2_scale, pdf2_weight = 1 , .5, .75

# 从混合分布中采样
sample_dist = mixture_rvs(prob=[pdf1_weight, pdf2_weight],
                           size=250,
                           dist=[stats.norm, stats.norm],
                           kwargs = (dict(loc=pdf1_loc, scale=pdf1_scale),
                                     dict(loc=pdf2_loc, scale=pdf2_scale)))
```

首先，我们在代码的第2行和第3行指定两个分布的中心、离散度和概率权重。0.25的权重表示我们从第一个PDF中取25%的样本。为了从混合分布中获取样本，我们使用函数**mixture_rvs**，它在代码的第6到8行接受概率权重、大小和分布类型作为输入。

我们为两种情况都指定了正态分布，并按照第6行的说明取了250个样本。选项`kwargs`（关键字参数）与选项`args`类似，允许我们向函数传递可变数量的参数作为输入。通常，我们使用字典对象与`kwargs`配合。

接下来，我们通过以下代码绘制样本及其直方图：

```python
fig = plt.figure(figsize=(12, 5))
ax = fig.add_subplot(111)

# Scatter plot of data samples and histogram
ax.scatter(sample_dist, np.abs(np.random.randn(sample_dist.size)),
           zorder=2, color='g', marker='+', alpha=0.5, label='Samples')

lines = ax.hist(sample_dist, bins=20, color='r', edgecolor='k', label='Histogram', zorder=1)

ax.legend(loc='best')
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_247_0.png)

程序的第一行调整了图形的大小，而第二行指定了我们需要多少个子图。我们在第2行指定了`111`。前两位数字`11`表示一个包含一行一列的子图矩阵，而最后一位数字`1`表示子图编号为1。第5行和第6行用于将分布的样本绘制为绿色标记`+`，而直方图则通过第8行统计每个区间对应的样本数量来绘制。可以看出，大约25%和75%的样本分别属于第一个和第二个分布。

```python
kde = sm.nonparametric.KDEUnivariate(sample_dist)
kde.fit() # Estimate the densities
```

上述两行代码用于估计两个分布混合的概率密度函数。最后，我们按如下方式绘制结果：

```python
fig = plt.figure(figsize=(12, 5))
ax = fig.add_subplot(111)

# Plot the histogram of samples
ax.hist(sample_dist, bins=20, density=True,
        label='Histogram from samples',
        zorder=1, color='r', edgecolor='k', alpha=0.8)

# Plot the KDE as fitted using the default arguments
ax.plot(kde.support, kde.density, lw=3, label='KDE from samples', zorder=2)

# Plot the true distribution
true_values = (stats.norm.pdf(loc=pdf1_loc, scale=pdf1_scale, x=kde.support)*pdf1_weight
               + stats.norm.pdf(loc=pdf2_loc, scale=pdf2_scale, x=kde.support)*pdf2_weight)
ax.plot(kde.support, true_values, lw=3, label='True distribution', zorder=3)

# Plot the samples
ax.scatter(sample_dist, np.abs(np.random.randn(sample_dist.size))/40,
           marker='+', color='g', zorder=4,
           label='Samples', alpha=0.9)

ax.legend(loc='best')
ax.grid(True)
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_249_0.png)

该程序的输出显示了实际样本（绿色`+`标记）、直方图（红色条形）、从样本估计的KDE（蓝色）以及真实分布（橙色）。

代码第5行的选项`density = True`对直方图进行了归一化处理。

所有四个图中的选项`z-order`定义了绘图的显示顺序。例如，具有较大`z-order`值的图会显示在具有较小`z-order`值的图的前面。

代码第9行中的选项`kde.support`提供了x轴的值，估计的密度`kde.density`就是针对这些值绘制的。

为了绘制真实分布（一个权重为25%和75%的两个正态分布的混合），我们在代码的第13行和第14行将两个真实分布混合在一起。请注意，真实分布与从KDE估计的密度之间存在细微差异。这部分是因为我们使用了有限数量的观测值进行核密度估计。

非参数模型的好处包括其灵活性，能够学习输入和输出数据之间非常复杂的关系形式，因为它们不假设将输入映射到输出的函数形式。

这些模型的缺点包括需要大量训练数据来估计映射函数。此外，由于存在大量参数，这些模型的学习速度较慢。

> **延伸阅读**

有关Statsmodel包稳定版和核密度估计的官方文档，请访问以下网页：
https://bit.ly/32avvhC
https://bit.ly/3mLm4gy

## 7.4 使用z检验进行假设检验

如第6章所述，当样本量大于30个观测值且总体标准差已知时，我们进行z检验进行假设检验。否则，我们进行t检验。在本节中，我们介绍单尾和双尾z检验。

### 7.4.1 单尾z检验

假设待检验的假设如下：
原假设 : $H_0$: 样本均值 < 19
备择假设 : $H_1$: 样本均值 > 19

在这种情况下，备择假设仅位于原假设的一侧，即样本均值大于19。可以执行来检验这些假设的检验称为单尾z检验。

我们假设置信区间为95%。计算相应的z值。将p值与显著性水平$\alpha$（0.05或5%）进行比较。如果发现z值大于对应于接受区域和拒绝区域边界的临界z值，我们则接受原假设。

要实现单尾z检验，请输入以下Python脚本：

```python
import numpy as np
from numpy import random
import math
import scipy.stats as st

population = np.array([20,12,22,32,52,1,22,30,40,50,6,12,
    32,52,1,22,3,7,12,32,52,62,12,32,52,11,22,3])
sample_size = 12
sample = random.choice(population, sample_size)

population_mean = population.mean()
print("Population Mean: ", population_mean)

sample_mean = sample.mean()
print("Sample Mean: ", sample_mean)

# Null Hypothesis
# sample_mean < 19
# Alternate Hypothesis
# sample_mean > 19

pop_stdev = population.std()
print("Population Standard Deviation:", pop_stdev)
z_test = (sample_mean - population_mean)/ (pop_stdev/math.sqrt(sample_size))
print("Z test value: ",z_test)

confidence_level = 0.95
z_critical_val = st.norm.ppf(confidence_level)
print("Z critical value: ", z_critical_val)

if(z_test > z_critical_val):
    print("Null Hypothesis is rejected.")
else:
    print("Null Hypothesis is accepted.")
```

输出：
Population Mean:  25.214285714285715
Sample Mean:  24.083333333333332
Population Standard Deviation:  18.020538169498916
Z test value:  -0.21740382738025502
Z critical value:  1.6448536269514722
Null Hypothesis is accepted.

在第9行，从代码第7行定义的总体中抽取了一个大小为12的样本。在代码的第24行，将样本均值与总体（真实）均值进行比较以获得z值。对应于特定p值的z临界值使用SciPy.stats函数`norm.ppf()`计算。

如果z临界值小于z检验值，我们则拒绝原假设。由于z检验值（-0.217）小于z临界值（1.645），我们接受原假设。

### 7.4.2 双尾z检验

假设待检验的假设如下：

原假设 : $H_0$: 样本均值 = 23
备择假设 : $H_1$: 样本均值 != 23

在这种情况下，备择假设位于原假设的两侧，即样本均值不等于23。可以执行来检验这些假设的检验称为双尾z检验。

要实现双尾z检验，请输入以下Python脚本：

```python
import numpy as np
from numpy import random
import math
import scipy.stats as st

population = np.array([20,12,22,32,52,1,22,30,40,50,6,12,
    32,52,1,22,3,7,12,32,52,62,12,32,52,11,22,3])
sample_size = 12
sample = random.choice(population,12)

population_mean = population.mean()
print("Population Mean: ", population_mean)

sample_mean = sample.mean()
print('Sample Mean:' , sample_mean)

# Null Hypothesis
# sample_mean = 23.5
# Alternate Hypothesis
# sample_mean != 23.5

pop_stdev = population.std()
print("Population Standard Deviation: ", pop_stdev)
```

## 7.5 练习题

**问题 1：**

当原假设为假时，拒绝原假设的概率对应于：

- A. α
- B. β
- C. 第一类错误
- D. 第二类错误

**问题 2：**

由于 α 对应于第一类错误的概率，那么 1–α 对应于：

- A. 当 H₀ 为真时拒绝 H₀ 的概率
- B. 当 H₀ 为真时接受 H₀ 的概率
- C. 当 H₁ 为真时接受 H₀ 的概率
- D. 当 H₁ 为真时拒绝 H₀ 的概率

**问题 3：**

在假设检验中，如果 β 是第二类错误，而 1–β 是检验的功效，那么哪个陈述对应于 1–β？

- A. 当 H₁ 为真时拒绝 H₀ 的概率
- B. 当 H₁ 为真时未能拒绝 H₀ 的概率
- C. 当 H₀ 为真时未能拒绝 H₀ 的概率
- D. 当 H₀ 为真时拒绝 H₀ 的概率。

**问题 4：**

在假设检验中，当显著性水平 α 降低时，对拒绝域有什么影响？

- A. 拒绝域的大小减小
- B. 拒绝域的大小增大
- C. 拒绝域保持不变
- D. 答案取决于备择假设

**问题 5：**

哪个陈述是正确的？

- A. 非常小的 p 值表明实际数据与原假设下的预期数据存在差异
- B. p 值衡量假设为真的概率
- C. p 值衡量第二类错误的概率
- D. 大的 p 值表明数据与备择假设一致

**问题 6：**

某种特定树木的年平均生长量为 5.3 英寸。一位研究者假设该树的一个新品种应具有更大的年生长量。对 100 棵新树的随机抽样结果显示，年平均生长量为 5.9 英寸，标准差为 1.5 英寸。用于检验该假设的适当原假设和备择假设是：

- A. H₀: μ=5.9 对 H₁: μ>5.9
- B. H₀: μ=5.9 对 H₁: μ≠5.9
- C. H₀: μ=5.3 对 H₁: μ>5.3
- D. H₀: μ=5.3 对 H₁: μ≠5.3

# 8 贝叶斯推断

与频率学派统计学相反，贝叶斯统计学将概率解释为基于先验知识的信念程度。使用关于事件发生的先验信息使得这是一种主观的概率观，因为先验知识可能因专家而异。

先验知识也用于将概率与待估计的参数或待检验的假设相关联。随着新证据/数据的出现，我们的信念程度会发生变化。信念可以被定义为一个概率分布。例如，关于欧洲男性平均身高的信念可以表述为“平均身高在 175 至 185 厘米之间的概率为 80%”。贝叶斯推断利用贝叶斯定理，根据证据或可用数据来更新假设的概率。

贝叶斯统计主要应用于我们必须根据动态数据或一系列数据来更新某些参数的情况。在后续章节中，我们将复习贝叶斯法则，并介绍基于贝叶斯推断的方法。

## 8.1 条件概率

我们周围发生的事件可能是独立的，例如抛掷一枚硬币。然而，许多事件依赖于其他事件，以至于它们会受到先前事件的影响。条件概率是描述事件依赖性的一种方法。基于另一个事件/以另一个事件为条件的事件概率称为条件概率。

例如，假设我们有一个袋子，里面有 5 个球，其中 2 个是蓝色的，3 个是红色的。我们定义以下事件：

1. 事件 A：摸到一个蓝球
   摸到蓝球的概率是 5 分之 2：
   P(A) = 2/5

2. 事件 B：摸到一个红球
   摸到红球的概率是 5 分之 3：
   P(B) = 3/5。

当我们从袋中摸出一个球，然后再摸另一个球时会发生什么？第二次摸球现在取决于（以...为条件）第一次摸球。因此，这是一个依赖事件。假设我们在第一次摸球时摸到了一个蓝球，即 P(A) = 2/5，然后在第二次摸球时摸到了一个红球。摸到第二个红球的概率不再是 3/5。它将是 3/4，因为我们没有将第一个球放回。第二次摸球时袋中球的总数是 4。

如果我们需要计算第一次摸到蓝球且第二次摸到红球的概率，我们必须将两个事件同时发生的概率结合起来。这被称为 A 和 B 的**联合概率**，记为 P(A∩B)：

P(A∩B) = 2/5 x 3/4 = 6/20 = 3/10。

符号 ∩ 表示事件的交集。P(A∩B) 的表达式结合了事件 A 的概率 P(A) 和在 A 发生后事件 B 的概率 P(B|A)。

P(A∩B) = P(A). P(B|A)
P(B|A)= P(A∩B) / P(A)

**图 8.1** 联合概率 P(A∩B) 的解释。

因此，条件概率可以定义为基于先前事件发生而发生某一事件的可能性。条件概率通过将前一事件的概率乘以条件事件的更新概率来计算。再举一个例子：

- 事件 A 是外面在下雨，今天下雨的概率是 40%。事件 A 的概率是 P(A) = 0.4。
- 事件 B 是一个人需要外出，其概率是 30%，即 P(B) = 0.3。

假设两个事件同时发生的概率是 P(A∩B) = 0.2 或 20%。

现在，我们想知道在已知这个人外出的情况下，下雨的概率或可能性。在已知这个人外出的情况下下雨的概率是条件概率 P(A|B)，可以表示为：

$P(A|B) = P(A \cap B)/P(B) = 0.2/0.3 = 0.66 = 66.6\%$。

## 8.2 贝叶斯定理与贝叶斯哲学

在许多情况下，事件或实验是不可重复的。例如，找出下个月即将举行的选举中候选人获胜的概率？显然，选举事件下个月只会发生一次。它是不可重复的。频率学派方法在此类场景中失效。贝叶斯方法将利用关于候选人的先验知识，例如候选人的受欢迎程度、以往选举的结果等，从可用数据中进行推断。

在许多科学实验案例中，通常可以获得关于实验的一些先验知识。丢弃这些先验信息可能会影响推断的结果。贝叶斯统计利用关于决策过程的这些已有信息。这个先验信息与当前信息结合使用贝叶斯定理。

频率学派推断处理的是在假设 $P(D|H)$ 为真时数据的概率。与频率学派方法相反，贝叶斯推断专注于 $P(H|D)$，即在给定数据的情况下假设的概率。这意味着数据被视为固定的，而不是随机变量。然而，假设被视为随机变量。

因此，概率与待检验的假设相关联。

贝叶斯概率被解释为一种**信念程度**。假设在雨季，某个地理区域的大多数日子都会下雨。该地区的居民相信下雨天的概率是80%或0.8。这成为基于居民信念程度的**先验概率**。我们写作：

$P(\text{rainy day} = \text{true}) = 0.8,$

其中，随机选择的一天会下雨的80%信念程度，是在没有任何其他证据的情况下，下雨天的先验概率。需要指出的是，信念程度表示在我们实际观察事件之前，特定事件发生的概率。

显然，当我们观察到实际结果或事件时，事件的先验概率可能会改变。换句话说，证据的出现可能导致我们对事件的信念程度发生变化。

作为一个实际例子，我们可能想计算一个肥胖患者患有心脏病的概率。我们将事件$A$定义为“患者患有心脏病”。根据以往经验和从不同医院收集的数据，已知作为**先验**信念，15%的患者患有心脏病，即$P(A) = 0.15$。此外，我们将事件$B$定义为“患者肥胖”。根据过去收集的数据，10%的患者肥胖，即$P(B) = 0.1$。

现在，假设我们从医院测试数据中得知，20%被诊断患有心脏病的患者是肥胖的，即$P(B|A) = 0.2$。在患者患有心脏病的前提下，患者肥胖的概率是20%。$P(B|A)$被称为**似然**函数。现在，我们感兴趣的是找出如果患者肥胖，他们患有心脏病的概率，即$P(A|B)$。这个在**证据**（事件B：肥胖）存在下的新条件概率，被称为**后验**概率。

贝叶斯定理根据似然、证据和先验计算后验概率，如下所示：

$$P(A|B) = \frac{P(B|A)P(A)}{P(B)}$$

$$P(A|B) = \frac{(0.2)(0.15)}{0.1} = 0.3$$

这意味着，如果一个患者肥胖，他们患有心脏病的概率是0.3或30%，而根据过去的数据，在没有证据的情况下，这个概率是15%。因此，一个事件的证据的存在改变了另一个事件的后验概率。

就假设检验而言，与贝叶斯定理相关的一些术语如下：

- **P(A)**：假设A为真的概率，与数据无关。这是A的**先验**概率或无条件概率。
- **P(B)**：数据的概率，与假设无关。这被称为**证据**。
- **P(B|A)**：在假设A为真的前提下，数据B的概率。这被称为数据B在假设A条件下的**似然**。
- **P(A|B)**：在给定数据B的前提下，假设A的概率。这被称为**后验**概率。

## 8.3 贝叶斯推断中的计算

假设我们想估计成年人的平均身高。我们假设身高服从正态分布。频率学派估计成年人身高的方法可能如下。

身高被假定为一个固定值，而不是随机数。因此，我们不能为平均身高等于某个特定值分配概率。接下来，我们将收集一个由成年人组成的人口样本。然后，将总体均值估计为与数据一致的样本均值。平均身高最可能/一致的值是通过一种称为**最大似然估计**的方法获得的。在频率统计中，总体均值的最大似然估计通常等于样本均值。

贝叶斯方法估计成年人身高的方法可能如下。平均值或均值，一个固定值，被描述为在平均身高的可能值上具有概率分布。样本数据从总体中获得。这些数据用于更新这个分布。随着新的样本数据被贝叶斯规则用于更新成年人平均身高的估计，参数的更新分布变得越来越窄。

### 8.3.1 计算证据：全概率公式

贝叶斯定理中后验概率的计算涉及先验、似然和证据的计算。证据通常通过全概率公式计算。

假设我们有一个样本空间，如图8.2 (a)所示，用一个矩形表示。由于三个互斥事件$B_1$、$B_2$和$B_3$覆盖了整个样本空间，它们是完备的。现在，任何事件$A$都可以被视为该事件与所有三个互斥完备事件的交集。

![](img/5499a8b94540e39d1fffa1dfcf745679_265_0.png)

为了找到$A$的概率，我们可以计算并相加事件$A$的互斥部分的概率：$A_1$、$A_2$和$A_3$，如下所示：

$$P(A) = P(A_1) + P(A_2) + P(A_3)$$

其中

$$A_1 = A \cap B_1, \quad A_2 = A \cap B_2 \quad \text{and} \quad A_3 = A \cap B_3.$$

因此，

$$P(A) = P(A \cap B_1) + P(A \cap B_2) + P(A \cap B_3)$$

现在，根据条件概率的定义，

$$P(A \cap B) = P(A|B)P(B)$$

事件$A$相对于互斥事件的条件概率的概率现在表示为：

$$P(A) = P(A|B_1)P(B_1) + P(A|B_2)P(B_2) + P(A|B_3)P(B_3)$$

这可以简洁地写为：

$$P(A) = \sum_{i} P(A \cap B_i) = \sum_{i} P(A|B_i)P(B_i)$$

最后一个方程被称为“**全概率公式**”，其意义在于任何事件$A$的总概率可以通过其部分$A_1$、$A_2$和$A_3$来计算，而这些部分又可以通过条件概率来计算。这个方程表明，证据的计算需要与样本空间的分区数量相当的计算量。当分区变大时，这相当于大量的计算。

对于连续随机变量$B$，求和被其连续对应物——积分所取代。由于分母中证据计算带来的巨大计算开销，大多数贝叶斯后验计算变得难以处理。因此，我们不是计算精确的和（离散情况）或积分（连续情况），而是从后验中采样，以获得其良好的近似值。第8.4节讨论的蒙特卡洛方法用于对后验进行采样。

### 8.3.2 贝叶斯推断的步骤

我们必须根据先验、证据和似然函数计算后验概率。我们遵循以下步骤来估计贝叶斯推断中的后验概率：

- 在观察数据之前，建立关于先验的信念。此外，假设一个似然函数。这相当于为先验和似然假设一些概率分布。
- 使用数据更新我们对模型的信念。这对应于根据可用数据计算后验概率。
- 如果数据是顺序获得的，我们根据新的证据不断更新我们的信念。

## 8.4 蒙特卡洛方法

蒙特卡洛方法是依赖于重复随机抽样以获得近似结果的算法。蒙特卡洛抽样的基本概念是利用随机性来近似解决那些精确解难以计算的问题。这些方法被广泛用于寻找近似的（数值）积分，以及从概率分布中生成随机抽样。

蒙特卡洛抽样特别有用，可以在合理的时间内计算出后验的近似解，否则这很难计算。蒙特卡洛方法可以通过使用不同的随机输入多次计算结果来预测实验的预期结果。

蒙特卡洛方法依赖于随机性和*大数定律*，后者可以解释如下：对于样本量*n*，样本统计量（如均值）随着*n*趋近于无穷大而收敛于总体均值。换句话说，当*n*非常大时，样本均值非常接近总体均值的概率非常高。

假设我们想找出抛硬币实验中出现反面的概率。我们称这个概率为*p*。最初，我们对这个数字*p*没有任何想法或先验信息。我们开始抛硬币，并记录每次抛掷的结果。这成为我们的观测数据。当我们一次又一次地重复抛硬币实验时，我们对概率 $p$ 的推断可能会改变。要在 Python 中实现这一点，请输入以下脚本：

```python
# Import required libraries
import random
import matplotlib.pyplot as plt

# Let Heads = 0 and Tails = 1
# Definition of function that randomly gives us either 0 or 1 as the output.
def coin_flip():
    return random.randint(0, 1)

# Check the return value of coin_flip()
coin_flip()

# Monte Carlo Simulation
# Empty list to store the probability values.
list1 = []

def monte_carlo(n):
    results = 0
    for i in range(n):
        flip_result = coin_flip()
        results = results + flip_result

        # Calculating probability value:
        prob_value = results / (i + 1)

        # Append the probability values to the list:
        list1.append(prob_value)

        # Plot the results:
        plt.axhline(y=0.5, color='r', linestyle='-')
        plt.xlabel("Iterations")
        plt.ylabel("Probability")
        plt.plot(list1)

    return results / n

# Calling the function:
answer = monte_carlo(100)
print("Final value :", answer)
```

输出：
抛硬币的值为 1
最终值 : 0.49

这段代码分别导入了 `random` 和 `matplotlib` 库，用于生成随机数和绘制结果。我们在代码的第 7 行定义了一个函数 `coin_flip()`。该函数使用另一个函数 `random.randint()` 来生成一个随机整数，要么是 0，要么是 1。

接下来，为了保存每次抛硬币的结果，我们在代码的第 15 行创建了一个空列表。这个列表在另一个函数 `monte_carlo(n)` 中被更新，该函数以实验的重复次数 `n` 作为输入。我们使用一个 `for` 循环迭代 `n` 次，每次调用 `coin_flip()` 函数，并将其随机结果（0 或 1）追加到列表中。因此，列表的大小会增长，直到等于实验的重复次数。

概率值（得到反面的概率）在代码的第 25 行计算。请注意，我们将保存了 1（反面）之和的 `results` 除以 $(i+1)$ 而不是 $i$。这是因为 `for` 循环从 0 开始，到 $n-1$ 结束（总共 $n$ 次）。

接下来，我们使用代码的第 31 到 34 行绘制结果。最后，函数在代码的第 36 行返回经过 $n$ 次实验后的最终概率值。

设计的函数 `monte_carlo(n)` 在代码的第 40 行被调用，输入为 100。输出显示 `coin_flip` 的初始结果是 1。这在输出图中有所描绘。随着抛硬币次数的增加，计算出的概率趋近于 0.5，这符合我们的预期。

## 8.5 最大后验估计 (MAP)

模型的最大后验估计是后验分布的众数，其中众数是概率质量（或密度）函数取最大值时的随机变量值。

分布的众数通过数值优化方法找到。PyMC3 允许我们使用 `find_MAP()` 函数计算分布的 MAP。MAP 作为一个参数点返回，它始终由一个 Python 字典表示，其中变量名作为键，参数值的 NumPy 数组作为值。

在下面的代码中，我们找到模型的 MAP 估计。

```python
import pymc3 as pm
import numpy as np

# True parameter values
alpha, sigma = 1, 1
beta = [1, 2.5]

# Size of dataset
size = 100

# Predictor variable
X1 = np.random.randn(size)
X2 = np.random.randn(size) * 0.2

# Simulate outcome variable
Y = alpha + beta[0] * X1 + beta[1] * X2 + np.random.randn(size) * sigma

# Initialize a PyMC model
basic_model = pm.Model()

# Define model parameters
with basic_model:
    # Priors for unknown model parameters, create Normal variables
    # These are stochastic variables
    alpha = pm.Normal("alpha", mu=0, sigma=10)
    beta = pm.Normal("beta", mu=0, sigma=10, shape=2)
    sigma = pm.HalfNormal("sigma", sigma=1)

    # Expected value of outcome, completely deterministic variable
    mu = alpha + beta[0] * X1 + beta[1] * X2

    # Likelihood of observations in the model
    Y_obs = pm.Normal("Y_obs", mu=mu, sigma=sigma, observed=Y)

# Use find_MAP to find maximum a posteriori from a pymc model
map_estimate = pm.find_MAP(model=basic_model)
print(map_estimate)
```

输出：
100.00% [19/19 00:00<00:00 logp = -163.64, ||grad|| = 11.014]
{'alpha': array(1.03540327), 'beta': array([0.85459263, 2.29026671]), 'sigma_log__': array(0.0619924), 'sigma': array(1.06395426)}

输出显示了参数 alpha、beta 和 sigma 的估计值。可以观察到，估计的 MAP 值更接近代码第 5 和第 6 行定义的实际值。我们在代码的第 12 和 13 行生成输入（预测）变量 X1 和 X2。输出被假设为输入变量的线性组合加上一些噪声，如第 16 行所定义。基本的 PyMC 模型使用 `pm.Model()` 函数初始化。第 22 行使用关键字 “with” 来指定模型参数。

我们将参数 alpha 和 beta 定义为正态分布，而参数 sigma 定义为半正态分布。半正态分布只有正态分布的一半。例如，如果任何参数（如标准差）仅假设正值并遵循高斯分布，我们可以将其建模为半正态分布。观测的似然也在第 34 行被建模为正态分布。最后，第 38 行的函数 `find_MAP()` 找到了参数的 MAP 估计。

有时，模型的 MAP 估计是不可接受的，特别是当分布是多峰的（具有多个有意义的不同的众数）或处于极端情况时。PyMC3 的 `find_MAP()` 函数在许多情况下使用较少。如果我们希望得到一个点估计（如众数），我们通常使用蒙特卡洛采样方法从后验分布中获得。

## 8.6 可信区间估计

可信区间是频率学派方法中置信区间的贝叶斯对应物。

请记住，在频率统计学中，我们通过实验的频繁运行来定义概率。假设总体参数（如平均身高和身高的标准差）是固定的。这个参数，例如样本均值，是从样本中计算出来的，其抽样分布用于推断总体均值。由于通常很难进行多次实验，我们诉诸于*中心极限定理*，该定理告诉我们，从总体中进行有放回的大规模随机抽样会导致样本均值呈正态分布。频率学派方法通常选择一个区间，总体参数（如分布的均值）有 95% 的时间落在该区间内。

在可信区间的贝叶斯推断中，不使用抽样分布。关于总体参数的信念程度被建模为后验分布。例如，在第 8.4 节介绍的抛硬币实验中，随着越来越多的抛硬币结果呈现给我们，我们关于得到反面或正面的信念程度或概率会不断更新。

例如，我们想使用贝叶斯推断来估计抛硬币实验中得到正面的后验概率。回顾第 3 章，这种类型的实验被称为二项实验。

### 8.6.1 Beta 分布作为先验

在贝叶斯统计中，我们必须为要估计的参数假设一个先验分布。当每个可能结果的发生概率相等时，均匀分布可以用作先验（平坦先验）。如果硬币是公平的，得到正面的概率等于得到反面的概率，那么可以假设正面和反面都服从均匀分布。然而，情况可能并非如此，特别是当某些事件的发生比其他事件更可能发生时。在这种情况下，**Beta 分布**通常用作伯努利试验和二项模型的共轭先验。共轭一词意味着先验和后验将导致相似类型的分布，即 Beta 先验导致 Beta 后验。

**图 8.3：** 不同 α 和 β 值的 Beta 分布。

从数学上讲，Beta分布定义为：

$$Beta(\alpha, \beta): Prob(x|\alpha, \beta) = \frac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha, \beta)} \quad 0 < x < 1$$

其中$B$是Beta函数，它对Beta分布进行归一化，使其成为一个有效的概率分布。从上述公式和图8.3中可以观察到，随着$\alpha$和$\beta$取值的变化，Beta分布的形状也会改变。如果在Beta分布中将$\alpha$和$\beta$都设置为1，我们会得到一个均匀分布，这是Beta分布的一个特例。$\alpha$和$\beta$之间的差异越大，得到的Beta分布就越*偏斜*。

因此，即使结果具有不同的概率，Beta分布也能够捕捉二项实验重复试验中$x$次成功的概率。

假设我们对抛硬币的初始先验信念是正面和反面出现的可能性相等。因此，我们可以假设两个参数$\alpha$和$\beta$的先验值均为1。然而，当我们抛了100次硬币后，观察到正面出现的次数多于反面。以下Python代码展示了抛硬币实验的模拟。

```
#### 估算多次抛硬币实验的后验概率
import numpy as np
from scipy.stats import beta, t, norm
from scipy.special import btdtri
import matplotlib.pyplot as plt

p = 0.7
n = 100
np.random.seed(5)  # 用于重现结果
num_heads = np.random.binomial(p=p, n=n)
num_tails = n - num_heads
print("成功（正面）= %i, 失败（反面）= %i"%(num_heads, num_tails))
```

输出：
成功（正面）= 72, 失败（反面）= 28

在这段代码中，我们假设成功对应于正面，失败对应于反面。我们在代码的第7行将正面出现的概率建模为$p = 0.7$。当二项实验运行$n=100$次时，我们观察到72次正面和28次反面。第9行使用np.random.seed(5)来确保每次运行代码时得到相同的结果，以便重现。

我们关于公平硬币的初始信念（先验）得到了更新。由于Beta分布被用作二项模型的先验，以下Python代码展示了我们的信念如何作为后验分布进行更新。

```
## 实验前对正面和反面的初始假设先验
prior_a = 1
prior_b = 1

a = prior_a + num_heads
b = prior_b + num_tails
rv = beta(a, b)

x = np.linspace(0, 1, 100)
plt.plot(x, rv.pdf(x))
plt.title("公平硬币抛掷100次后的后验分布（%i次正面，%i次反面）" %(num_heads,num_tails))
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_277_0.png)

代码的第2和第3行显示了我们在实验运行前的初始信念。我们通过在代码的第5和第6行简单地将正面次数加到α上，将反面次数加到β上，来更新我们的信念。第9到12行用于绘制后验分布。可以看到，由于α的值大于β的值，分布向右偏斜。

要找到可信区间，我们输入以下代码：

```
# Beta分布的p分位数。
b_up = btdtri(a, b, 0.975)
b_lo = btdtri(a, b, 0.025)

plt.plot(x, rv.pdf(x))

right_line = plt.axvline(b_up, lw=2, color='blue')
left_line = plt.axvline(b_lo, lw=2, color='blue')
fill = plt.axvspan(b_lo, b_up, alpha=0.1, color='green')

plt.title("95%% 可信区间: [%.3f, %.3f]"%(b_lo, b_up))
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_278_0.png)

代码的第2和第3行使用了SciPy.special包中的btdtri()函数。该函数计算由输入a和b（对应于α和β）指定的Beta分布的分位数。这意味着它使用了Beta分布的逆累积分布函数（分位数函数）。分位数函数的详细信息在第5章中给出。例如，这些行中的0.025和0.975值计算了Beta分布上对应于分布的97.5百分位数和2.5百分位数的点。差值97.5–2.5 = 95给出了95%的可信区间。95%的可信区间意味着我们的参数（成功或正面的概率）落在0.625到0.799范围内的概率是95%。

### 8.6.2 Gamma分布作为先验

具有正形状参数α和正速率参数β的Gamma分布Γ(α, β)可以表示为：

$\Gamma(\alpha, \beta) : Prob(x|\alpha, \beta) = \frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\beta x} \quad \alpha > 0, \beta > 0$

Gamma分布定义在随机变量$x$的正值上。速率参数$\beta$可以被视为尺度参数$\theta$的倒数，即$\theta = 1/\beta$。$\Gamma(\alpha)$称为Gamma函数。其定义为：

$\Gamma(\alpha) = \int_{0}^{\infty} t^{\alpha-1} e^{-t} dt$

Gamma函数计算正实数的阶乘。记住，阶乘仅对整数有定义。然而，Gamma函数中给出的积分也为正的非整数插值了阶乘。例如，

$5! = 5 \times 4 \times 3 \times 2 \times 1 = 120$。

浮点数（非整数）如$5.2!$的阶乘是未定义的。然而，由于计算积分的Gamma函数，$\Gamma(5.2)$是有定义的。

以下Python代码绘制了形状或alpha参数为5，速率或beta参数为2.5的Gamma分布。

```
# 先验Gamma分布的参数。
a = 5 # 形状或alpha
b = 2.5 # 速率 = 1/尺度 或 beta

x = np.linspace(start=0, stop=10, num=100)
plt.figure(figsize=(8, 6))
plt.plot(x, stats.gamma.pdf(x,a=a,scale=1/b), 'r-')
plt.title('a={} 和 b={} 的Gamma密度函数'.format(a,b))
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_280_0.png)

指数函数、形状参数和速率参数的存在使得Gamma分布能够在贝叶斯统计中作为指数族分布（如**泊松分布**）的共轭先验。

假设人们相信一场足球比赛的平均进球数是2.5。我们想找出一场比赛中恰好进$k$个球的概率。这可以建模为泊松分布，其表达式为：

$$f(k|\lambda) : P(X = k|\lambda) = \frac{e^{-\lambda} \lambda^k}{k!}$$

其中$\lambda$表示速率，e是欧拉数（e=2.71828...），$k$表示事件发生的次数。例如，要找出一场比赛中恰好进1、2和5个球，我们可以进行如下计算：

$P(X = 1|2.5) = \frac{e^{-2.5} 2.5^1}{1!} = 0.205$

$P(X = 2|2.5) = \frac{e^{-2.5} 2.5^2}{2!} = 0.256$

$P(X = 5|2.5) = \frac{e^{-2.5} 2.5^5}{5!} = 0.067$

现在，假设我们观察了100场足球比赛的结果，并打印出所有100场比赛中发生的平均进球数。以下Python脚本模拟了100个样本。

```
import numpy as np
import scipy.stats as stats

np.random.seed(5)      # 使用种子以重现结果
n = 100                # 样本数量。
actual_lambda = 2.5    # 真实参数。
# 样本数组。
y = np.random.poisson(lam=actual_lambda, size=n)
print('生成的泊松样本为:', y)
print('\n样本均值为 %0.3f' %y.mean())
```

输出：
生成的泊松样本为: [2 5 1 2 3 3 1 1 3 0 3 1 4
 2 4 2 1 4 5 1 2 1 2 5 2 3 0 2 4 4 2 4 2 8 2 1 2 3 1 2 4 6
 3 0 3 5 3 3 2 2 1 4 5 3 1 1 1 2 2 5 4 4 2 1 3 5 3 2 2 3 3
 3 3 6 3 1 2 1 3 0 1 0 3 5 3 2 2 2 0 1 1 6 7 1 2 4 5 2 3 4]

样本均值为 2.640

我们使用np.random.seed(5)来重现结果。100场比赛的平均进球数等于2.64，这与泊松分布的实际参数actual_lambda 2.5非常接近。我们如下绘制100个样本的直方图：

## 8.7 朴素贝叶斯分类

分类是当输出目标变量为离散值时，对其进行估计的问题。回归与分类的区别在于，前者的输出变量是连续的，而后者的输出变量是离散的，代表类别或分类。

朴素贝叶斯是最简单的分类算法之一，它基于概率的贝叶斯定理。朴素贝叶斯分类器使用的一个基本假设是输入变量/特征的独立性。这个假设被认为是朴素的，它简化了计算。在概率术语中，这个假设被称为类条件独立性。

假设根据天气条件，我们想预测某一天是否适合进行某项活动。我们有一些历史数据以及对应的输出标签，表明活动是否进行。我们使用朴素贝叶斯算法来预测/分类输出变量。

要在Python中实现朴素贝叶斯算法，我们可以编写以下脚本：

```python
#Import Gaussian Naive Bayes model
from sklearn.naive_bayes import GaussianNB
from sklearn import preprocessing

# Assigning features and label variables
weather=['Sunny','Sunny','Overcast','Rainy','Rainy',
         'Rainy','Overcast','Sunny','Sunny',
         'Rainy','Sunny','Overcast','Overcast','Rainy']
temp=['Hot','Hot','Hot','Mild','Cool','Cool','Cool','Mild',
      'Cool','Mild','Mild','Mild','Hot','Mild']
play=['No','No','Yes','Yes','Yes','No','Yes','No','Yes',
      'Yes','Yes','Yes','Yes','No']

#creating label Encoder
le = preprocessing.LabelEncoder()
# Converting string labels into numbers.
weather_encoded=le.fit_transform(weather)
print ("Weather:",weather_encoded)

# Encode temp and play columns to convert string labels into numbers
temp_encoded=le.fit_transform(temp)
label=le.fit_transform(play)
print ("Temp:",temp_encoded)
print ("Play:",label)

#Combining features weather and temp in a single variable (list of tuples).
features=np.column_stack((weather_encoded,temp_encoded))
print ("Combined feature:",features)

# Generate a model using naive Bayes' classifier in the following steps:
# 1. Create naive Bayes' classifier
# 2. Fit the dataset on classifier
# 3. Perform prediction

#Create a Gaussian Classifier
model = GaussianNB()

# Train the model using the training sets
model.fit(features,label)

#Predict Output for input 0:Overcast, 2:Mild
predicted= model.predict([[0,2]])
print ("Predicted Value:", predicted)
```

输出：
```
Weather: [2 2 0 1 1 1 0 2 2 1 2 0 0 1]
Temp: [1 1 1 2 0 0 0 2 0 2 2 2 1 2]
Play: [0 0 1 1 1 0 1 0 1 1 1 1 1 0]
Combined feature: [[2 1]
 [2 1]
 [0 1]
 [1 2]
 [1 0]
 [1 0]
 [0 0]
 [2 2]
 [2 0]
 [1 2]
 [2 2]
 [0 2]
 [0 1]
 [1 2]]
Predicted Value: [1]
```

该程序使用了包含众多机器学习算法的scikit-learn库。第7到11行用于输入输入和输出变量。由于字符串难以直接处理，我们使用标签编码方法`preprocessing.LabelEncoder()`将字符串特征值和输出标签转换为整数。第16、20和21行中的`fit_transform()`函数将字符串标签转换为数字。

在直方图中可以观察到2和3之间有一个峰值，这表明在超过25场比赛中出现了2到3个进球。

由于每场比赛相互独立，观测值或每场比赛的进球数也是相互独立的。因此，给定泊松模型参数λ的似然函数为：

$$f(X|\lambda) = \prod_{i=1}^{n} \frac{e^{-\lambda} \lambda^{X_i}}{X_i!} = \frac{e^{-n\lambda} \lambda^{\sum_{i=1}^{n} X_i}}{\prod_{i=1}^{n} X_i!}$$

其中符号Π表示各个概率的乘积。例如，如果我们想求在前5场比赛中观察到2个进球的事件概率，上述方程变为

$$P(X = 2, 2, 2, 2, 2|2.5) = \left(\frac{e^{-2.5} 2.5^2}{2!}\right) \left(\frac{e^{-2.5} 2.5^2}{2!}\right) \left(\frac{e^{-2.5} 2.5^2}{2!}\right) \left(\frac{e^{-2.5} 2.5^2}{2!}\right) \left(\frac{e^{-2.5} 2.5^2}{2!}\right) = 0.256^5 = 0.001$$

因此，在5场比赛中恰好观察到2个进球的概率非常低，仅为0.001。如果我们要求在所有100场比赛中观察到2个进球的概率，我们将得到一个非常小的数字 $0.256^{100} \sim 0$。由于这个原因，由于概率非常小，我们通常使用**对数似然**而不是简单的似然。对数函数放大了小数字。因此，我们摆脱了处理极小数字的问题。

当观测值很多时，贝叶斯模型中概率的计算变得非常庞大。此外，证据（分母）的计算通常并不容易。因此，我们不是直接从证据、似然和先验计算后验，而是通过使用**蒙特卡洛技术**对其采样来构建后验。

我们假设伽马分布作为先验，以及与足球比赛平均进球数相关的上述泊松过程的似然。

以下代码展示了如何使用Python的PyMC3包来执行此操作。

```python
import pymc3 as pm
model = pm.Model()
with model:
    # Define the prior of the parameter lambda.
    lam = pm.Gamma('lambda', alpha=a, beta=b)
    # Define the likelihood function.
    y_obs = pm.Poisson('y_obs', mu=lam, observed=y)
    # Consider 1000 draws and 2 chains.
    trace = pm.sample(draws=1000, chains=2)
```

输出：
```
Auto-assigning NUTS sampler...
Initializing NUTS using jitter+adapt_diag...
Multiprocess sampling (2 chains in 4 jobs)
NUTS: [lambda]
100.00% [4000/4000 00:02<00:00 Sampling 2 chains, 0 divergences]
Sampling 2 chains for 1_000 tune and 1_000 draw iterations (2_000 + 2_000 draws total) took 12 seconds.
```

代码第2行初始化了一个PyMC模型，而贝叶斯模型的参数则使用关键字“with”和模型名称来指定。我们为我们的过程定义了伽马先验和泊松似然，因为观测数据被假定来自泊松分布。

代码第6行中伽马分布的参数由变量a和b指定，而泊松分布的参数mu对应于λ，并且被假定为伽马分布，因为在贝叶斯推断中，参数被视为随机变量。这与频率派推断形成对比，在频率派推断中，模型的参数被认为是固定的，不分配任何概率。

代码第10行中的PyMC函数`sample()`基于定义的先验和似然对后验进行采样。要抽取的样本数量由选项draws指定，而选项chains指定要从中抽取样本的马尔可夫链的数量。这些样本在PyMC中被称为trace。马尔可夫链是蒙特卡洛方法通常用于从后验获取样本的过程。由于链的数量为2，在代码输出中，我们看到2,000次抽取，其中1,000次好的抽取返回给我们。

要绘制输出trace和后验，我们可以输入以下命令：

```python
pm.traceplot(trace)
pm.plot_posterior(trace, hdi_prob=.95)
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_285_0.png)

代码第1行绘制了lambda参数的后验，该参数在PyMC模型中被假定为伽马分布。选项hdi_prob绘制了所选密度百分比的后验**最高密度区间 (HDI)**。HDI指的是后验具有高密度的区域。在我们的例子中，我们绘制了95%的HDI，对应于0.95的可信区间。可以观察到，后验lambda的均值为2.6，0.95的可信区间介于2.3和2.9之间。

```python
import matplotlib.pyplot as plt
%matplotlib inline
# Histogram of the sample data
plt.figure(figsize=(7, 5))
plt.hist(y, bins=8, color='b')
plt.title('Histogram of the Generated Data')
plt.show()
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_282_0.png)

我们在第36行创建了一个高斯朴素贝叶斯分类器模型，并在第39行使用`model.fit()`利用可用的观测数据/训练数据对该模型进行训练。为了预测对应于输入0：阴天和2：温和温度的新测试点，我们使用`predict()`函数，其预测结果为1：进行游戏。

朴素贝叶斯算法易于实现和解释。当输入特征相互独立时，其性能优于其他类似模型。它只需要少量的训练数据即可估计测试数据。

朴素贝叶斯的主要局限性在于其假设自变量之间相互独立。如果特征存在依赖关系，则无法应用此算法。在应用朴素贝叶斯分类器之前，可以使用降维技术将特征转换为一组独立的特征。

## 8.8 频率学派推断与贝叶斯推断的比较

频率学派推断假设样本数据是随机且不完整的。它来自一个未知的总体，其参数需要被估计。样本数据用于对未知的总体参数进行推断。频率学派推断假设未知参数存在一个单一的固定真实值。

频率学派推断使用置信陈述，而不是关于参数的直接概率。参数通常根据我们对其真实值范围的置信水平来指定。重要的是要认识到，例如0.95或95%的置信水平并不意味着0.95的概率。

频率学派推断的主要优势在于，它不需要关于需要进行推断的总体的任何过程或实验的先验知识。频率学派方法的主要弱点在于其对概率的解释以及特定事件在长期试验中发生的频率。

在频率学派统计中，我们不能为那些无法重复的事件分配概率。然而，在贝叶斯统计中，为不可重复的事件分配概率是正常的。

贝叶斯推断使用单一工具——贝叶斯定理，而频率学派推断则必须使用许多不同的工具，如z值、p值和临界区域等，从数据中进行推断。

在贝叶斯统计中，通过从联合后验分布中边缘化掉困难的参数，可以很容易地摆脱它们。此外，贝叶斯统计为我们提供了确定未来观测值分布的方法。如果我们以频率学派的方式处理，这并非易事。

贝叶斯推断的主要缺点是其对概率的主观看法。关于一个事件或过程的先验可能因专家而异，这将导致后验估计的不同。

## 8.9 练习题

**问题 1：**
哪种分布通常用作伯努利试验和二项实验的先验分布？

- A. 正态分布
- B. 泊松分布
- C. 贝塔分布
- D. 伽马分布

**问题 2：**
哪种分布通常用作涉及与某个事件平均发生率相关参数的分布的先验分布？

- A. 正态分布
- B. 泊松分布
- C. 贝塔分布
- D. 伽马分布

**问题 3：**
以下哪个关于分布特定参数的可信区间宽度最小？

- A. 99%
- B. 90%
- C. 95%
- D. 100%

**问题 4：**
假设我们有以下可信区间。哪一个更好？

- A. 95% 可信区间，范围 [2, 4]
- B. 90% 可信区间，范围 [2, 4]
- C. 95% 可信区间，范围 [3, 3.5]
- D. 90% 可信区间，范围 [3, 3.5]

**问题 5：**
分类是在变量 __________ 时估计其 __________ 的问题。

- A. 输出目标，离散的。
- B. 输出目标，连续的。
- C. 输入目标，离散的。
- D. 输入目标，连续的。

**问题 6：**
为什么对数似然比简单似然更受青睐？

- A. 避免概率值过高
- B. 避免概率值过小
- C. 避免计算证据
- D. 后验概率的抽样

**问题 7：**
最大似然估计（MLE）用于 _______________，而最大后验估计（MAP）用于 _______________ 推断？

- A. 贝叶斯，频率学派
- B. 频率学派，贝叶斯
- C. 先验，后验
- D. 后验，先验

**问题 8：**
蒙特卡洛方法用于 _______________ _______________ 分布？

- A. 随机化，似然
- B. 随机化，后验
- C. 抽样，后验
- D. 抽样，似然

**问题 9：**
假设我们有10名学生，其中7名是女性，3名是男性。我们定义以下事件：

1. 事件 A：为体育活动选择一名女学生；
2. 事件 B：为体育活动选择一名男学生。

同时选择一名女学生和一名男学生的概率是多少？

**提示：** 找出事件 A 和 B 同时发生的概率。

- A. 21/90
- B. 70/90
- C. 7/10
- D. 21/100

**问题 10：**
假设我们有10名学生，其中7名是女性，3名是男性。我们定义以下事件：

1. 事件 A：为体育活动选择一名女学生；
2. 事件 B：为体育活动选择一名男学生。

如果我们已经选择了一名男学生，那么选择一名女学生的概率是多少？

**提示：** 找出在 B 已经发生的情况下，事件 A 发生的概率？

- A. 21/90
- B. 70/90
- C. 7/10
- D. 3/9

# 9 实践项目

本章介绍两个项目，以帮助读者更好地理解前面章节介绍的概念。

第一个项目执行 A/B 测试，这是一种统计实验，我们测试两个或多个备选方案，以决定哪个方案比另一个表现更好。这是一个经典的假设检验问题，我们陈述原假设和备择假设。分析置信区间以拒绝或接受原假设，从而支持或反对备择假设。

第二个项目涉及使用频率学派和贝叶斯方法进行线性回归。对于线性回归参数的频率学派推断，我们使用普通最小二乘法（OLS），而对于贝叶斯推断，我们利用蒙特卡洛模拟对后验概率进行抽样，并使用可信区间做出决策。

我们将在以下各节中详细介绍这些项目。

## 9.1 项目 1：A/B 测试假设 – 频率学派推断

A/B 测试用于测试产品功能的变化或其新功能。我们将产品用户分为两类：

- **实验组或测试组**，由那些接触到产品新功能的用户组成；
- **对照组**，使用没有新功能的产品。

我们对这两组进行比较，以决定产品的功能是否比原来旧的功能更好。

A/B 测试允许我们根据统计检验选择更好的选项。A/B 测试可能不适合测试重大变化，例如全新的产品。设计 A/B 测试时，我们可能需要查看外部历史数据，以获取类似实验的见解。

应为 A/B 测试选择合适的指标。这些指标包括总和和计数，例如，每天有多少用户访问特定网页。其他指标包括概率或概率比、均值、中位数和四分位数等。例如，某个产品或其功能的平均或均值用户数。另一个例子可能是访问网页的访客中，跟随链接访问其他特定网站的百分比。

在第一步中，我们确定一个特定的指标，例如，访问在线产品或技术的活跃用户的平均数量。这里，活跃可以定义为每周至少访问网页两次的用户。下一步是确定进行 A/B 测试所需的最小观测数量。

### A/B 测试

测试。应牢记以下测试参数，以便计算合适的样本量：

-   **基线转化率**是我们正在测试的在线网页的当前转化率。转化率可定义为转化次数（例如，转化为高级内容）除以访客总数。该比率对应于产品或网页进行任何更改之前的时间段。
-   **显著性水平**是基线比率的最小变化。例如，转化率提高 2% 可能对业务有利。
-   **置信水平**是我们期望包含真实总体参数的合理值范围。

基线转化率根据历史数据估算。显著性水平取决于业务需求，而置信水平通常设置为 95%。

一旦我们确定了上述步骤，就该在 Python 中实施 A/B 测试了。我们从 *Kaggle* 下载一个公开可用的数据集，该数据集用于测试与旧网页和新网页分别相关的对照组和处理（测试）组的转化率。该数据集可从 [https://www.kaggle.com/zhangluyuan/ab-testing](https://www.kaggle.com/zhangluyuan/ab-testing) 下载。

该数据集包含 294,478 行观测值。我们将原假设和备择假设定义如下：

```
$$H_0 : p = p_0$$
$$H_a : p \neq p_0$$
```

其中 $p_0$ 和 $p$ 分别是旧设计和新设计的转化率。原假设 $H_0$ 可以解释为对照组和测试组的转化概率相等。备择假设 $H_a$ 表明对照组和测试组的转化概率不相等。

我们设置 95% 的置信水平，即

$\alpha = (1-0.95) = 0.05$。

用户定义的阈值 $\alpha$ 意味着如果 p 值低于 $\alpha$，我们就拒绝原假设。

换句话说，我们观察到的测试组的转化率应在统计上与对照组的转化率不同，且置信度为 95%。如果是这种情况，我们决定拒绝原假设 $H_0$，即我们接受新设计。

**效应量**是评估统计主张强度的度量。它通常指根据样本数据计算出的统计量，例如两个变量之间的相关性和均值差。效应量用于统计假设检验中计算统计检验的效力。效应量的[标准差](https://example.com)表示测量中的不确定性程度。

效应量与我们预期的对照组和处理组之间的转化率差异直接相关。在本项目中，我们将效应量设置为 2.5%。因此，我们使用例如 13% 的基线转化率和处理组预期 15.5% 的转化率（15.5–13 = 2.5%）来计算效应量。

A/B 测试所需的最小样本量使用**检验效力**来估算。回顾第 6.5.2 节，检验效力定义为 (1–β)。这对应于当差异实际存在时，发现对照组和处理组之间存在统计差异的概率。该值的典型值通常设置为 0.8。Alpha α 的值先前根据 95% 置信区间设置为 0.05。

导入必要的包和库后，以下 Python 代码计算效应量，然后使用检验效力计算所需的样本量。

```
# Importing Packages and Libraries
import numpy as np
import pandas as pd
import scipy.stats as stats
import statsmodels.stats.api as sms
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

# Calculating effect size based on our expected rates
effect_size = sms.proportion_effectsize(0.13, 0.155)
# Calculation of the required sample size
required_sample_size = sms.NormalIndPower().solve_power(effect_size, alpha=0.05, power=0.8, ratio=1)
required_sample_size = np.ceil(required_sample_size)
print(required_sample_size)
Output:
3064.0
```

代码第 11 行指定的 Statsmodel.stats.api 中的函数 proportion_effectsize() 接受两个转化率作为输入，并计算用于检验效力的效应量。函数 NormalIndPower().solve_power() 接受以下参数中的任意三个作为输入，并计算第四个参数：

-   **Effect_size** 与我们预期的对照组和处理组之间的转化率差异有关。
-   **Alpha (α)** 是第一类错误的概率，即如果原假设为真时错误拒绝的概率。
-   **Nobs1** 是样本的观测数量。
-   **检验效力 (1-β)** 是 1 减去第二类错误的概率。它是当备择假设为真时，检验正确拒绝原假设的概率。
-   **Ratio** 是样本 2 相对于样本 1 的观测数量。通常设置为 1。

这里，我们打算找出样本 1 的观测数量。程序的输出表明，每组至少需要 3,064 个观测值。

上述参数设置表明，当效力参数设置为 0.8 时，如果两个转化率之间存在实际差异，即 2.5%（15.5%–13%），我们有大约 80% 的机会在计算出的样本量下，在我们的测试中将其检测为具有统计显著性。

我们按如下方式将下载的数据集加载为 Pandas DataFrame：

```
df = pd.read_csv('ab_data.csv')
df.info()
df.head(10)
Output:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 294478 entries, 0 to 294477
Data columns (total 5 columns):
 #   Column           Non-Null Count   Dtype 
---  ------           --------------   ----- 
 0   user_id          294478 non-null  int64 
 1   timestamp        294478 non-null  object
 2   group            294478 non-null  object
 3   landing_page     294478 non-null  object
 4   converted        294478 non-null  int64 
dtypes: int64(2), object(3)
memory usage: 11.2+ MB
```

| | user_id | timestamp | group | landing_page | converted |
|---|---|---|---|---|---|
| 0 | 851104 | 11:48.6 | control | old_page | 0 |
| 1 | 804228 | 01:45.2 | control | old_page | 0 |
| 2 | 661590 | 55:06.2 | treatment | new_page | 0 |
| 3 | 853541 | 28:03.1 | treatment | new_page | 0 |
| 4 | 864975 | 52:26.2 | control | old_page | 1 |
| 5 | 936923 | 20:49.1 | control | old_page | 0 |
| 6 | 679687 | 26:46.9 | treatment | new_page | 1 |
| 7 | 719014 | 48:29.5 | control | old_page | 0 |
| 8 | 817355 | 58:09.0 | treatment | new_page | 1 |
| 9 | 839785 | 11:06.6 | treatment | new_page | 1 |

第一行读取我们的数据集，该数据集保存为逗号分隔值文件（.csv 扩展名）。第二行检查加载数据集的信息。最后，代码的第三行显示数据集的前 10 行条目（每行是一个观测值）。可以观察到总共有 294,478 个观测值，每个观测值有五列或特征变量。列 **user_id** 和 **timestamp** 分别显示每个会话的用户 ID 和会话时间。

列 **group** 显示两种不同的用户类别：分配给对照组或处理组的用户。**landing_page** 列显示用户访问的是旧网页还是新网页的设计。名为 **converted** 的列显示用户的状态，是否进行了转化，其中 0=未转化，1=已转化。

我们通过 Pandas crosstab() 函数检查对照组和处理组的交叉表。

```
# Computing cross-tabulation or frequency table of groups.
pd.crosstab(df['group'], df['landing_page'])
Output:

landing_page  new_page  old_page
         group
      control      1928    145274
    treatment    145311      1965
```

可以观察到，对照组中的一些用户被错误地暴露于 new_page，而处理组的用户被错误地暴露于 old_page。

我们检查是否有用户出现多次，以检查数据集中的重复条目。

```
# Checking users who appear multiple times in the dataset.
num_sessions = df['user_id'].value_counts()
user_mul_times = num_sessions[num_sessions > 1].count()

print('There are %s users that appear multiple times in the dataset' %user_mul_times)
Output:
There are 3894 users that appear multiple times in the dataset.
```

我们移除这些重复条目，以避免对同一用户进行多次采样。

```python
remove_users = num_sessions[num_sessions > 1].index
df = df[~df['user_id'].isin(remove_users)]
print(f'''The updated dataset has {df.shape[0]} observations
    after we have removed the users who appear multiple times.''')
```

输出：
移除多次出现的用户后，更新后的数据集包含 286,690 条观测记录。

第一行代码获取了出现在多个会话中的用户索引。这些索引被用于 `isin()` 函数，该函数返回 `df['user_id']` 中存在于给定列表中的值，而开头的 `~` 是一个非运算符。

`df['user_id'].isin(remove_users)` 返回对应于待移除 ID 的索引。然而，`~ df['user_id'].isin(remove_users)` 用于查找对应于待保留 ID 的索引。因此，在移除数据集中多次出现的用户后，我们得到了 286,690 条观测记录。

由于我们已经计算出了 A/B 测试所需的样本量，因此无需使用数据集的所有观测记录。我们在以下 Python 脚本中，按照所需的样本量对对照组和实验组进行抽样。

```python
control_sample = df[df['group'] == 'control'].sample(n=int(required_sample_size), random_state=5)
treatment_sample = df[df['group'] == 'treatment'].sample(n=int(required_sample_size), random_state=5)

ab_test = pd.concat([control_sample, treatment_sample], axis=0)
ab_test.reset_index(drop=True, inplace=True)

ab_test.info()
print('\n \n')
ab_test['group'].value_counts()
```

输出：
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 6128 entries, 0 to 6127
Data columns (total 5 columns):
 #   Column          Non-Null Count  Dtype 
---  ------          --------------  ----- 
 0   user_id         6128 non-null   int64 
 1   timestamp       6128 non-null   object
 2   group           6128 non-null   object
 3   landing_page    6128 non-null   object
 4   converted       6128 non-null   int64 
dtypes: int64(2), object(3)
memory usage: 239.5+ KB

treatment    3064
control      3064
Name: group, dtype: int64
```

在第 2 和第 3 行，我们分别选取了对应于对照组和实验组的观测记录。`sample()` 函数用于抽取一个大小等于变量 `required_sample_size` 的随机样本。请注意，我们已将此变量转换为整数，因为 `sample()` 需要整数输入而非浮点数。

在第 4 和第 5 行，我们首先将两个组连接成一个名为 `ab_test` 的单一 DataFrame，然后重置 DataFrame 的索引。这是就地操作，旨在更新 DataFrame 而不创建新的临时对象。输出显示总共有 6,128 条记录，其中一半属于对照组，另一半属于实验组。

完成抽样后，我们可视化结果，即两组的转化率。

```python
conversion_rates = ab_test.groupby('group')['converted']
# Std. deviation of the proportion
std_p = lambda x: np.std(x, ddof=0)
# Std. error of the proportion
se_p = lambda x: stats.sem(x, ddof=0)

conversion_rates = conversion_rates.agg([np.mean, std_p, se_p])

conversion_rates.columns = ['conversion_rate', 'std_deviation', 'std_error']

conversion_rates.style.format('{:.4f}')
```

输出：

| group | conversion_rate | std_deviation | std_error |
|---|---|---|---|
| control | 0.1237 | 0.3292 | 0.0059 |
| treatment | 0.1270 | 0.3329 | 0.0060 |

我们计算了两组的标准差和标准误差 [σ/√n]。此外，这些结果在代码的第 7 行基于均值、标准差和标准误差进行了汇总。

这些结果表明，两种网页设计的表现非常相似——对照组和实验组的转化率分别为 12.37% 和 12.7%。我们绘制这些结果。

```python
# plotting the results
plt.figure(figsize=(6,6))
sns.barplot(x=ab_test['group'], y=ab_test['converted'])

plt.ylim(0, 0.15)
plt.title('Conversion Rate of Control and Treatment Groups')
plt.xlabel('Group')
plt.ylabel('Converted (proportion)')
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_307_0.png)

两个柱状图中的黑色垂直线代表 95% 置信区间。实验组的转化率略高于对照组。我们检查这一微小增长是否具有统计显著性。

最后，我们检验我们的假设。我们使用正态近似来计算 z 检验中的 p 值。我们导入 `statsmodels.stats.proportion` 模块以获取 p 值和置信区间。

我们还按如下方式计算了对照组和实验组的转化数量。

```python
from statsmodels.stats.proportion import proportions_ztest, proportion_confint
converted_control = ab_test[ab_test['group'] == 'control']['converted']
converted_treatment = ab_test[ab_test['group'] == 'treatment']['converted']

n_control = converted_control.count()
n_treatment = converted_treatment.count()
successes = [converted_control.sum(), converted_treatment.sum()]
nobs = [n_control, n_treatment]

z_stat, pval = proportions_ztest(successes, nobs=nobs)
(lower_con, lower_treat), (upper_con, upper_treat) = proportion_confint(successes, nobs=nobs, alpha=0.05)

print(f'z statistic: {z_stat:.2f}')
print(f'p-value: {pval:.3f}')
print(f'95% confidence interval for control group: [{lower_con:.3f}, {upper_con:.3f}]')
print(f'95% confidence interval for treatment group: [{lower_treat:.3f}, {upper_treat:.3f}]')
```

输出：
```
z statistic: -0.39
p-value: 0.700
95% confidence interval for control group: [0.112, 0.135]
95% confidence interval for treatment group: [0.115, 0.139]
```

在第 2 和第 3 行，我们从 DataFrame `ab_test` 中分离出那些导致转化的对照组和实验组观测记录。代码的第 6 和第 7 行计算了两组的转化数量。代码的第 11 行根据成功次数计算了 z 统计量和 p 值。第 12 行使用 `proportion_confint()` 函数来获取**二项比例的置信区间。**

结果显示，p 值 = 0.700 大于设定的显著性水平 α = 0.05。这意味着观察到极端结果的概率很小。因此，我们不应拒绝原假设 H₀。总之，新网页（新设计）的表现并未显著优于旧设计。

实验组 95% 置信区间的上下限（[0.115, 0.139]）包含了基线 13% 的转化率。然而，它并未包含 15.5% 的目标值。因此，新设计未能达到我们的预期。

## 9.2 项目 2：使用频率学派和贝叶斯方法的线性回归

监督学习算法主要分为两类：分类和回归。如果输出标签具有连续的值范围，则这是一个回归问题。例如，从给定数据集预测房价就是一个回归问题。

如果假设输入特征与输出目标变量之间的关系是线性的，则回归是线性的。否则，就是非线性的。这里，我们讨论比非线性回归更普遍的线性回归。

线性回归模型的关键目标是找到一个或多个独立输入特征与一个依赖于输入特征的连续目标变量之间的关系。当只有一个特征时，称为单变量或简单线性回归问题，而多个输入特征的情况则称为**多元线性回归**。以下方程说明了线性回归模型：

$$f(x) = \theta_0 x_0 + \theta_1 x_1 + \theta_2 x_2 + \theta_3 x_3 + \cdots + \theta_n x_n + \varepsilon$$

其中 $f(x)$ 是预测值，$\theta_0$ 是偏置项，$[\theta_1 \theta_2 \theta_3 \dots]$ 是模型参数，$[x_0 \ x_1 x_2 x_3 \dots x_n]$ 是 $(n+1)$ 个输入特征，$x_0 = 1$，$\varepsilon$ 表示测量中的噪声。该回归模型可以紧凑地表示为：

$$f(x) = \theta^T \mathbf{x} + \varepsilon$$

其中 $\theta^T = [\theta_0 \theta_1 \theta_2 \theta_3 \dots]$ 是包含模型所有参数的向量，$\mathbf{x} = [x_0 x_1 x_2 x_3 \dots]$ 是特征向量。学习到的函数 $f(x)$ 作为输出目标变量 $y$ 的估计值。线性回归问题的解可以表示为：

$$\theta = (\mathbf{x}^T \mathbf{x})^{-1} \mathbf{x}^T y$$

这个解是通过一种称为普通最小二乘法（OLS）的数学技术获得的，它给出了参数向量 $\theta$ 的最大似然估计。

如果我们只有一个特征，参数 $\theta_0$ 和 $\theta_1$ 分别对应于直线的 y 截距和斜率。然而，在有多个输入特征的情况下，如上述模型，直线的概念被扩展到平面或超过两个维度的超平面。

为了在 Python 中实现线性回归，我们首先将数据集加载到 Pandas DataFrame 中。

### 9.2.1 频率学派方法

```python
# 导入包
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import seaborn as sns
import scipy          # 用于统计的Scipy
# 用于贝叶斯推断的PyMC3
import pymc3 as pm

# 加载并显示数据集
exercise = pd.read_csv('exercise.csv')    # 给出数据集文件的路径
calories = pd.read_csv('calories.csv')
df = pd.merge(exercise, calories, on = 'User_ID')
df = df[df['Calories'] < 300]
df = df.reset_index()
df['Intercept'] = 1
df.head(10)
```

| index | User_ID | Gender | Age | Height | Weight | Duration | Heart_Rate | Body_Temp | Calories | Intercept |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 14733363 | male | 68 | 190.0 | 94.0 | 29.0 | 105.0 | 40.8 | 231.0 | 1 |
| 1 | 14861698 | female | 20 | 166.0 | 60.0 | 14.0 | 94.0 | 40.3 | 66.0 | 1 |
| 2 | 11179863 | male | 69 | 179.0 | 79.0 | 5.0 | 88.0 | 38.7 | 26.0 | 1 |
| 3 | 16180408 | female | 34 | 179.0 | 71.0 | 13.0 | 100.0 | 40.5 | 71.0 | 1 |
| 4 | 17771927 | female | 27 | 154.0 | 58.0 | 10.0 | 81.0 | 39.8 | 35.0 | 1 |
| 5 | 15130815 | female | 36 | 151.0 | 50.0 | 23.0 | 96.0 | 40.7 | 123.0 | 1 |
| 6 | 19602372 | female | 33 | 158.0 | 56.0 | 22.0 | 95.0 | 40.5 | 112.0 | 1 |
| 7 | 11117088 | male | 41 | 175.0 | 85.0 | 25.0 | 100.0 | 40.7 | 143.0 | 1 |
| 8 | 12132339 | male | 60 | 186.0 | 94.0 | 21.0 | 97.0 | 40.4 | 134.0 | 1 |
| 9 | 17964668 | female | 26 | 146.0 | 51.0 | 16.0 | 90.0 | 40.2 | 72.0 | 1 |

导入所需包后，我们加载已下载的数据集**exercise.csv**和**calories.csv**。这两个数据集可以从[https://www.kaggle.com/fmendes/exercise-and-calories](https://www.kaggle.com/fmendes/exercise-and-calories)下载。

**exercise**数据集包含以下8列：User_ID、Gender、Age、Height、Weight、Duration、Heart_Rate和Body_Temp，而**calorie**数据集仅包含2列：User_ID和Calories。我们在代码的第14行将这两个数据集合并在一起，以找出运动时长与消耗卡路里之间的关系。

以下代码绘制了消耗卡路里与运动时间的关系图。

```python
plt.figure(figsize=(8, 8))

plt.plot(df['Duration'], df['Calories'], 'rx');
plt.xlabel('Duration (min)', size = 15); plt.ylabel('Calories', size = 15);
plt.title('Calories burned vs Duration of Exercise', size = 15);
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_312_0.png)

此图上的每个红色x标记代表合并数据集中的一个数据点（观测值）。时间以整数分钟值测量。因此，我们在此处看不到连续的图。相反，我们在图上观察到与运动时长（以分钟为单位）的整数值相对应的离散点。

我们创建特征X和输出目标变量y，如下所示：

```python
# 创建特征和响应
X = df.loc[:, ['Intercept', 'Duration']]
y = df.loc[:, 'Calories']
X.head(8)
```

输出：

| Intercept | Duration |
|---|---|
| 1 | 29.0 |
| 1 | 14.0 |
| 1 | 5.0 |
| 1 | 13.0 |
|1 | 10.0 |
| 1 | 23.0 |
| 1 | 22.0 |
| 1 | 25.0 |

请注意，由于存在项 $\theta_0 x_0$，X中需要一个截距 = 1。截距对应于我们模型中的 $x_0$。

我们如下找到特征duration和响应calories burnt之间线性回归模型的OLS解。

```python
# 普通最小二乘计算
ols_coefs = np.matmul(np.matmul(np.linalg.inv(X.T.dot(X)), X.T), y)
print(f'计算的截距: {ols_coefs[0]}')
print(f'计算的斜率: {ols_coefs[1]}')
```

输出：

计算的截距: -21.828102526050735
计算的斜率: 7.16978334958786

代码第2行中的X.T计算矩阵的转置，X.T.dot(X)计算项XᵀX，NumPy线性代数函数np.linalg.inv()计算矩阵逆，np.matmul()执行矩阵乘法。输出显示两个估计参数：截距（θ₀）和斜率（θ₁）。

我们如下绘制估计参数以及数据点。

```python
xs = np.linspace(4, 30, 1000)
ys = ols_coefs[0] + ols_coefs[1] * xs

plt.figure(figsize=(8, 8))

plt.plot(df['Duration'], df['Calories'], 'rx', label='observations', alpha=0.8)
plt.xlabel('Duration (min)', size=15); plt.ylabel('Calories', size=15)
plt.plot(xs, ys, 'b--', label='OLS Fit', linewidth=3)
plt.legend(prop={'size': 14})
plt.title('Calories burned vs Duration of Exercise', size=16);
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_315_0.png)

几乎穿过观测数据点中间的蓝线是数据的OLS拟合线。请注意，二维空间中的线由两个参数描述，如简单线性回归模型中所示。如果我们使用多个输入特征，我们将不得不在更高维度中估计线性回归模型的两个以上的参数。

现在，要检查特定输入点（duration）的估计输出（calories burnt），我们输入以下代码：

```python
# 指定一个点，用于计算OLS估计值。
specific_point = 20

OLS_estimate = ols_coefs[0] + ols_coefs[1] * specific_point

print('运动{:.0f}分钟预计会消耗{:.2f}卡路里。'.
      format(specific_point, OLS_estimate))
```

输出：

运动20分钟预计会消耗121.57卡路里。

代码第4行使用specific_point作为估计模型的输入。针对20分钟时长的OLS估计值为121.57卡路里。这就是我们在学习模型参数后进行测试的方式。每个未来的测试点都通过代码第4行给出的方程传递，以找到其估计的输出目标变量。

### 9.2.2 贝叶斯方法

上述线性回归模型是使用**频率学派**方法计算的。OLS给出了模型参数的最大似然估计（MLE）。要找到贝叶斯解，我们必须指定一个先验以及似然函数。

我们借助PyMC模块来指定贝叶斯模型的参数。假设我们只能访问少量观测值。设观测值数量为500。以下代码使用PyMC指定一个具有500个观测值的贝叶斯线性回归模型。

```python
with pm.Model() as linear_model_500:
    # 截距建模为正态分布
    intercept = pm.Normal('Intercept', mu = 0, sd = 10)
    # 斜率建模为正态分布
    slope = pm.Normal('slope', mu = 0, sd = 10)
    # 标准差建模为半正态分布
    sigma = pm.HalfNormal('sigma', sd = 10)

    # 均值估计
    mean = intercept + slope * X.loc[0:499, 'Duration']

    # 观测值
    Y_obs = pm.Normal('Y_obs', mu = mean, sd = sigma,
                      observed = y.values[0:500])

    # 采样器
    step = pm.NUTS()

    # 后验分布
    linear_trace_500 = pm.sample(1000, step)
```

输出：

多进程采样（2个作业中的2条链）
NUTS: [sigma, slope, Intercept]

100.00% [4000/4000 00:23<00:00 采样2条链，0次发散]
对2条链进行1_000次调整和1_000次抽样迭代（共2_000 + 2_000次抽样）耗时71秒。
接受概率与目标不符。它是0.886405005570454，但应接近0.8。尝试增加调整步数。

在贝叶斯推断中，模型的参数不被视为固定值；因此，我们将截距和斜率两个参数都建模为均值为零、标准差为10的正态分布。标准差只能为正。因此，它被建模为仅具有正值的半正态分布。第10行使用第3行和第5行分别定义的截距和斜率，从线性回归模型估计目标变量的均值。

代码第13行将观测变量建模为正态分布，其均值在第10行估计，标准差在代码第7行建模为半正态分布。它使用了输出变量的500个观测值。

代码第19行使用内置的无U型转弯采样器（NUTS）从后验分布中抽取1,000个样本，该采样器被指定为sample()函数的一个选项。

在PyMC中，样本后验分布被称为trace。我们如下绘制trace：

```python
pm.traceplot(linear_trace_500, figsize = (10, 10))
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_318_0.png)

输出中的三个图分别对应截距、斜率和标准差。图的右侧显示样本，而左侧显示这些样本的直方图。从图中左侧的输出图可以看出，所有三个后验分布都是正态分布的。

此外，这些分布的峰值对应于分布的众数，即模型参数的**最大后验估计**。例如，斜率的峰值在7.3到7.4之间。

为了更好地理解后验分布，我们按如下方式绘制后验分布：

```
1. pm.plot_posterior(linear_trace_500, figsize = (10, 8))
```

![](img/5499a8b94540e39d1fffa1dfcf745679_319_0.png)

这三个图显示了估计的后验分布的均值以及默认的94%置信区间。

我们将这些估计与频率主义估计一起绘制在原始数据集的图上。

```
1. plt.figure(figsize = (8, 8))
2. pm.plot_posterior_predictive_glm(linear_trace_500, samples = 100, eval=np.linspace(2, 30, 100), linewidth = 1,
3.                     color = 'blue', alpha = 0.8, label = 'Bayesian Posterior Fits',
4.                     lm = lambda x, sample: sample['Intercept'] + sample['slope'] * x)
5. plt.scatter(X['Duration'][:500], y.values[:500], s = 12, alpha = 0.8, c = 'red', label = 'Observations')
6. plt.plot(X['Duration'], ols_coefs[0] + X['Duration'] * ols_coefs[1], 'k--', label = 'OLS Fit', linewidth = 1.4)
7. plt.title('Posterior Predictions with Limited Observations', size = 15); plt.xlabel('Duration (min)', size = 15)
8. plt.ylabel('Calories', size = 15)
9. plt.legend(prop={'size': 12})
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_320_0.png)

为了评估贝叶斯后验拟合，我们通过从后验分布中获取回归参数并为每个参数绘制一条回归线来绘制后验预测回归线。函数 `plot_posterior_predictive_glm()` 绘制广义线性模型的预测后验线。

黑线对应于OLS拟合，而蓝线对应于贝叶斯后验拟合线。可以看出，参数的贝叶斯估计正确地对应于频率主义估计。

为了检查目标变量（卡路里）在特定输入点（例如20分钟持续时间）的后验分布，我们使用以下Python脚本：

```
1. specific_point = 20   # this corresponds to the value in terms of minutes exercised
2. bayes_prediction = linear_trace_500['Intercept'] + linear_trace_500['slope'] * specific_point
3. 
4. 
5. # plotting the results
6. plt.figure(figsize = (8, 8))
7. plt.style.use('fivethirtyeight')
8. sns.kdeplot(bayes_prediction, label = 'Bayes Posterior Prediction')
9. plt.vlines(x = ols_coefs[0] + ols_coefs[1] * specific_point,
10.            ymin = 0, ymax = 2.5,
11.            label = 'OLS Prediction',
12.            colors = 'red', linestyles='--')
13. plt.legend();
14. plt.xlabel('Calories Burned', size = 15), plt.ylabel('Probability Density', size = 15);
15. plt.title(f'Posterior Prediction for {specific_point} Minutes', size = 16)
```

输出：

![](img/5499a8b94540e39d1fffa1dfcf745679_322_0.png)

输出图显示了贝叶斯后验预测作为正态曲线，并与频率主义估计进行比较。贝叶斯预测的峰值与频率主义估计有些距离。这是因为我们使用了500个样本而不是1000个。贝叶斯推断的后验分布报告了目标变量的离散度（标准差），以指示我们估计的变异性。这是频率主义估计所不具备的特性，因为在频率主义推断中，估计的均值被认为是固定的，并报告为单个点。

## 练习题答案

### 第1章

-   问题1：A
-   问题2：C
-   问题3：B
-   问题4：A
-   问题5：B
-   问题6：C
-   问题7：B
-   问题8：C
-   问题9：C
-   问题10：C

### 第2章

-   问题1：B
-   问题2：A
-   问题3：C
-   问题4：C
-   问题5：C
-   问题6：D
-   问题7：B
-   问题8：C
-   问题9：D
-   问题10：D

### 第3章

-   问题1：C
-   问题2：A
-   问题3：B
-   问题4：B
-   问题5：C
-   问题6：C
-   问题7：A
-   问题8：C
-   问题9：B
-   问题10：B
-   问题11：B
-   问题12：B

### 第4章

-   问题1：D
-   问题2：B
-   问题3：B
-   问题4：C
-   问题5：C
-   问题6：D
-   问题7：C
-   问题8：A

### 第5章

-   问题1：C
-   问题2：D
-   问题3：B
-   问题4：A
-   问题5：D
-   问题6：B
-   问题7：D
-   问题8：C

### 第6章

-   问题1：B
-   问题2：A
-   问题3：B
-   问题4：C
-   问题5：B
-   问题6：D
-   问题7：A

### 第7章

-   问题1：A
-   问题2：B
-   问题3：A
-   问题4：A
-   问题5：A
-   问题6：C

### 第8章

-   问题1：C
-   问题2：D
-   问题3：B
-   问题4：C
-   问题5：A
-   问题6：B
-   问题7：B
-   问题8：C
-   问题9：A
-   问题10：B

## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 contact@aispublishing.net 告知我们。

您的反馈对我们极其宝贵，我们期待您的来信。这将有助于我们提高书籍的质量。