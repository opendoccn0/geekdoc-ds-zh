
![](img/cover.jpg)

![封面：《Python 数学编程》，Chapman & Hall/CRC Python 系列丛书，作者 Julien Guillod，CRC Press 出版，Taylor and Francis Group，Boca Raton, London, New York，CRC Press 是 Taylor and Francis Group 旗下品牌，一家 informa business，一本 Chapman and Hall 图书。](img/cover.jpg)

# Chapman & Hall/CRC

**Python 系列丛书**

**关于本系列**

Python 已被评为最受欢迎的编程语言，并在教育和工业界得到广泛应用。本系列丛书将为学生和专业人士提供一系列关于 Python 的书籍。丛书中的书目将帮助用户在入门和高级水平上学习这门语言，并探索其在数据科学、人工智能和机器学习等领域的众多应用。丛书书目还可配合 Jupyter 笔记本进行补充学习。

**《Python 图像处理与获取，第二版》**

*Ravishankar Chityala 和 Sridevi Pudipeddi*

**《Python 包》**

*Tomas Beuzen 和 Tiffany-Anne Timbers*

**《Python 统计与数据可视化》**

*Jesús Rogel-Salazar*

**《面向人文学者的 Python 入门》**

*William J.B. Mattingly*

**《Python 科学计算与人工智能》**

*Stephen Lynch*

**《专业 Python 学习 第一卷：基础》** *Usharani Bhimavarapu 和 Jude D. Hemanth*

**《专业 Python 学习 第二卷：进阶》**

*Usharani Bhimavarapu 和 Jude D. Hemanth*

**《从开源项目学习高级 Python》**

*Rongpeng Li*

**《Python 数据科学基础》**

*John Mark Shea*

**《Python 数据挖掘：理论、应用与案例研究》**

*Di Wu*

***《Python 简易入门》***

*Stephen Lynch*

**《Python 入门：涵盖优化、图像与视频处理及机器学习应用》**

*David Baez-Lopez 和 David Alfredo Báez Villegas*

**《Python 整洁金融》**

*Christoph Frey, Christoph Scheuch, Stefan Voigt 和 Patrick Weiss*

**《Python 定量社会科学导论》**

*Weiqi Zhang 和 Dmitry Zinoviev*

**《Python 数学编程》**

*Julien Guillod*

欲了解本系列更多信息，请访问：[`www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH`](https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH)

封面设计：Julien Guillod

第一版于 2025 年出版

由 CRC Press 出版

地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及 CRC Press 出版

地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press 是 Taylor & Francis Group, LLC 旗下品牌*

© 2025 Julien Guillod

我们已尽合理努力确保所发布数据和信息的可靠性，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尽力追溯本出版物中所有复制材料的版权持有者，若未获得以本形式出版的许可，特此向版权持有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在任何未来的重印中予以更正。

除美国版权法允许的情况外，本书任何部分不得以任何形式（无论是电子、机械或其他方式，包括影印、缩微拍摄和录音，或任何信息存储或检索系统）进行转载、复制、传播或利用，无论现在已知或未来发明，均需获得出版商的书面许可。

如需获得影印或电子使用本作品材料的许可，请访问[www.copyright.com](https://www.copyright.com)或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于 CCC 未提供的作品，请联系 mpkbookspermissions@tandf.co.uk

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-93338-2 (精装)

ISBN: 978-1-032-91011-6 (平装)

ISBN: 978-1-003-56545-1 (电子书)

DOI: [10.1201/9781003565451](https://doi.org/10.1201/9781003565451)

使用 Stix 字体排版

由 KnowledgeWorks Global Ltd.制作

*出版者注*：本书由作者提供的可直接印刷的稿件编制而成。

# 第 1 章 引言

DOI: [10.1201/9781003565451-1](https://doi.org/10.1201/9781003565451-1)

Python 是科学界领先的编程语言。它非常适合用于编写解决数学问题的程序。本书重点介绍 Python 语言在数学不同领域的实际应用：数列、线性代数、积分、图论、函数求零点、概率、统计、微分方程、符号演算和数论。通过 55 个难度递增并附有详细解答的练习，本书全面概述了利用编程解决复杂数学问题的可能性。

无需按照建议的顺序完成练习，尽管某些练习有时会用到前面练习中涉及的概念。较难的练习用感叹号标出：

*   !：较长或较难；

*   !!：相当长且复杂；

*   !!!：提出的挑战，不附解答。

本书是 2024 年由 Dunod 出版的法文第二版《Programmation Python par la pratique》的英文翻译版。这些练习是索邦大学本科数学课程实践作业的基础。

本书的完整源代码可在以下网址在线获取：[`python.guillod.org/`](https://python.guillod.org/)。该网站会定期更新，因此未来可能与本书内容有所不同。

## 致谢

感谢 Marie Postel 和 Nicolas Lantos 对本手稿初稿的仔细校对以及众多的修正和建议。特别感谢 Johann Faouzi 和 Louis Thiry。

同时感谢索邦大学教学团队的成员们，他们使用了这些练习并提供了反馈和贡献：Mathieu Barré, Constantin Bône, Jules Bonnard, Cédric Boutillier, Thibault Cimic, Jeanne Decayeux, Cécile Della Valle, Guillaume Duboc, Jean-Jil Duchamps, Jean-Merwan Godon, Elise Grosjean, Cindy Guichard, Sidi-Mahmoud Kaber, Nicolas Lantos, Mathieu Mari, David Michel, Leo Miolane, Anouk Nicolopoulos, Arnaud Padrol, Diane Peurichard, Marie Postel, Xavier Poulot-Cazajous, Alexandre Rege, Othmane Safsafi, Emmanuel Schertzer, Agustín Somacal, Didier Smets, Robin Strudel, Gauthier Tallec, Nicolas Thomas, Paul Vernhet, Jules Vidal, 和 Raphaël Zanella。

最后，我要感谢那些完成这些练习的学生们，他们建设性的反馈有助于改进本练习集。

提前感谢细心的读者指出印刷错误或其他错误。

## 1.1 为什么选择 Python？

Python 是一种通用的解释型编程语言，其特点是可读性强且实用。它拥有庞大的外部模块库，尤其是科学计算模块，这使其在解决数学问题的编程中极具吸引力。Python 作为解释型语言，其运行速度比编译型语言慢，但它确保了极高的开发效率，使得人类可以少工作一点，而计算机则需要多工作一点。这一特性使得 Python 成为科学家们使用的主要编程语言之一。

## 1.2 前提条件

本书旨在不解释 Python 语言的语法和原理，因此前提是需要了解基础知识。如果需要，有许多资源可以更新您的知识，例如：




*   赫尔辛基大学的在线课程*Python Programming MOOC*（[`programming-22.mooc.fi/`](https://programming-22.mooc.fi/)）；

*   Charles R. Severance 所著的书籍*Python for Everybody*（[`www.py4e.com/`](https://www.py4e.com/)）；

*   各种在线课程，例如*Crash Course on Python*（[`www.coursera.org/learn/python-crash-course`](https://www.coursera.org/learn/python-crash-course)）。

此外，完成练习需要一台计算机或在线服务，该环境需安装 Python 3.6（或更新版本）并包含以下模块：`NumPy`、`SciPy`、`SymPy`、`Matplotlib`、`Numba`、`NetworkX`和`Pandas`。强烈建议使用支持 Python 编写的代码编辑器。此处推荐使用`Jupyter Lab`，它既能编写交互式笔记本和脚本，也允许在题目下方直接添加自己的解决方案，非常实用。当然，不一定要使用`Jupyter Lab`，其他环境如`Spyder`或`Jupyter Notebook`也同样适用。

以下章节将介绍如何安装和运行 Python 环境，或如何在线使用而无需安装。

## 1.3 文档

对于偶尔使用 Python 的人来说，了解其所有函数和细微之处通常既无必要也不可取。然而，掌握如何高效使用文档至关重要。官方文档可在[`docs.python.org/`](https://docs.python.org/)获取。语言和版本可在左上角选择。强烈建议查看文档的编写方式并学习如何使用它。

## 1.4 安装

无法或不想安装 Python 的人可以直接跳转到第 1.5 节了解无需安装的在线替代方案。

安装 Python 及完成练习所需模块主要有四种方式：

*   **Anaconda**是一个完整的 Python 发行版，*即*它直接安装了大量模块（远超完成后续练习所需）。此安装方式的优点是简单；缺点是占用大量磁盘空间。如果您使用 Windows 或 MacOS 且磁盘空间充足，这是首选方法。

*   **Miniconda**是 Anaconda 的轻量级版本，默认只安装基础环境。优点是占用磁盘空间小，但需要额外操作来安装完成练习所需的模块。如果您使用 Windows 或 MacOS 且磁盘空间有限，这是首选方法。

*   **Linux 软件仓库：**大多数 Linux 发行版允许您直接从其自带的软件包仓库安装 Python 和核心模块。这是在 Linux 下的首选方法。

*   **Pip**是 Python 的包管理器。如果 Python 已由操作系统安装，且所需模块未包含在您的发行版软件包中，这是添加模块的首选方法。与前述方法相比，此方法允许对已安装模块进行更详细和高级的管理。

**使用 Anaconda 安装：**在 Windows 和 MacOS 上安装 Python 3 及所有必要依赖项的最简单方法是安装 Anaconda。Anaconda 的缺点是安装占用大量磁盘空间，因为默认安装了许多模块。每个操作系统的详细安装步骤请参见：[`docs.anaconda.com/anaconda/install/`](https://docs.anaconda.com/anaconda/install/)。简要安装步骤如下：

1.  从以下地址下载适用于 Python 3 的 Anaconda：[`www.anaconda.com/download`](https://www.anaconda.com/download)。

2.  双击下载的文件启动 Anaconda 安装程序，然后按照安装步骤操作（无需安装 VS Code）。

**使用 Miniconda 安装：**Miniconda 发行版相比 Anaconda 的优点是占用磁盘空间小，代价是需要手动安装必要的模块。快速安装步骤如下：

1.  从以下地址下载适用于 Python 3 的 Miniconda：[`docs.anaconda.com/miniconda/`](https://docs.anaconda.com/miniconda/)。

2.  双击下载的文件启动 Miniconda 安装程序，然后按照安装步骤操作。

3.  安装完成后，从开始菜单或应用程序列表中启动 Anaconda Prompt。

4.  在终端中，输入命令：

    并确认安装依赖项。

5.  可选（但推荐），使用以下命令安装 LSP（语言服务器协议）接口：

**从软件仓库安装：**大多数 Linux 发行版允许直接从发行版软件仓库轻松安装 Python 和最标准的模块。以下步骤适用于 Ubuntu，但可以轻松调整以适应其他发行版。

1.  安装 Python 3：

2.  更新 Pip：

3.  安装模块`NumPy`、`SciPy`、`SymPy`、`Matplotlib`、`Numba`、`NetworkX`和`Pandas`：

4.  `Jupyter Lab`不在 Ubuntu 软件包中，因此必须使用 Pip 安装：

5.  可选（但推荐），使用以下命令安装 LSP（语言服务器协议）接口：

如果最后一条命令无效，请参阅以下关于 Pip 的说明。

**使用 Pip 进行高级安装：**以下步骤描述了使用 Pip 管理器手动安装模块。

1.  从以下地址安装 Python：[`www.python.org/downloads/`](https://www.python.org/downloads/)。

2.  从以下地址安装 Pip：[`pip.pypa.io/en/stable/installation/`](https://pip.pypa.io/en/stable/installation/)。

3.  在终端中输入以下命令行安装所需模块：

4.  可选（但推荐），使用以下命令安装 LSP（语言服务器协议）接口：

**说明：**根据操作系统，命令`pip`可能需要替换为`pip3`。如果在执行这些命令时遇到权限问题，您可能需要在前面的命令末尾添加`--user`。

## 1.5 启动 Jupyter Lab

**使用 Anaconda Navigator：**如果已安装 Anaconda Navigator（Anaconda 会自带），只需从开始菜单或应用程序列表启动 Anaconda Navigator，然后点击“jupyterlab”图标。

**在命令行上：**使用 Anaconda 或 Miniconda 时，从开始菜单或应用程序列表启动 Anaconda Prompt。其他情况下，只需打开终端（如果创建了虚拟环境，别忘了激活它）。要从命令行启动 Jupyter Lab，请在终端中输入`jupyter lab`。要退出，请在 Jupyter Lab 窗口的“文件”菜单中点击“Shutdown”。也可以在执行`jupyter lab`命令的终端中输入`Ctrl+C`，然后输入`y`。

**在线无需安装：**对于无法或不想在自己电脑上安装 Python 及必要依赖项的人，可以使用 GESIS 在线 Jupyter Lab：[`notebooks.gesis.org/binder/v2/gh/guillod/python-book/HEAD`](https://notebooks.gesis.org/binder/v2/gh/guillod/python-book/HEAD)。无需账户，但修改后的文档在退出时会自动删除，因此务必在离开前将其保存到自己的电脑上。否则，各种服务在创建账户后提供免费使用 Jupyter Lab 的可能性：

*   CoCalc ([`cocalc.com/`](https://cocalc.com/))

*   Google Colaboratory ([`colab.research.google.com/`](https://colab.research.google.com/))

## 1.6 使用 Jupyter Lab

启动 Jupyter Lab 后，浏览器中应出现如图 1.1 所示的窗口。

![Jupyter Lab 启动窗口的截图，包含按钮说明。](img/fig1_1.jpg)




图 1.1 Jupyter Lab 启动窗口。

Jupyter Lab 本质上允许我们处理三种类型的文档：`notebooks`、`scripts` 和 `terminals`。一个 notebook 由单元格组成，这些单元格可以包含代码或 Markdown 格式的文本。代码单元格可以根据需要交互式地执行，这提供了极大的灵活性。文本单元格可以包含注释、标题或 LaTeX 公式，如 图 1.2 所示。

![一张使用 Jupyter Lab 打开的 notebook 截图，展示了不同类型的单元格：代码和文本。](img/fig1_2.jpg)

图 1.2 一个 Jupyter notebook 由多个单元格组成。这里，一个代码单元格后面跟着一个未执行的文本单元格，然后是同一个单元格（已执行），最后是一个代码单元格。

Python 脚本只是一个包含 Python 指令的文本文件。它从头到尾完整执行，在执行过程中无法与其交互（除非经过明确编程）。要执行 Python 脚本，需要打开一个终端。

**基本命令：**

*   创建新文件：点击左上角的“+”按钮，然后选择要创建的文件类型。

*   重命名文件：在 notebook 的标题上（在标签页或文件列表中）点击鼠标右键。

*   更改单元格类型：下拉菜单选择“Code”或“Markdown”。

*   执行代码单元格：组合键 `SHIFT+ENTER`。

*   格式化文本单元格：组合键 `SHIFT+ENTER`。

*   编辑文本单元格：双击单元格。

*   运行脚本：在终端中输入 `python scriptname.py` 来运行脚本 `scriptname.py`。

*   重新排列单元格：点击并拖动。

*   并排标签页：点击并拖动。

Jupyter Lab 的详细文档可在以下地址获取：[`jupyterlab.readthedocs.io/`](https://jupyterlab.readthedocs.io/)。

## 1.7 Jupyter Lab 的高级用法

Jupyter Lab 的较新版本（3 及更高版本，`ipykernel` 大于 6）具有特别有用的调试器和 LSP（语言服务器协议）接口。调试器允许你通过在特定点停止程序来查找代码中的错误，以了解发生了什么。有关如何使用调试器的文档和教程可在以下地址获取：[`jupyterlab.readthedocs.io/en/stable/user/debugger.html`](https://jupyterlab.readthedocs.io/en/stable/user/debugger.html)。LSP 接口提供对文档和函数签名的访问，提供代码诊断和自动补全。有关安装和使用 LSP 接口的信息可在以下地址获取：[`github.com/jupyter-lsp/jupyterlab-lsp/blob/master/README.md`](https://github.com/jupyter-lsp/jupyterlab-lsp/blob/master/README.md)。

**调试器：** 编写代码时，犯错是很自然的，而一个重要的方面是高效地定位和识别它们。为此，可以在适当的位置放置打印命令，但更合适的是使用调试器。要激活 Jupyter Lab 的调试器，点击右上角的甲虫图标，使其变为橙色。当调试器激活时，全局变量列表在专用栏中可用。调试器最有用的方面是定义断点，它允许你执行代码到某一行，并检查该点的程序状态。为此，请考虑以下将两个数字相加的函数：

```python
def add(a, b):
    res = a + b
    return res
```

点击代码行号左侧会放置一个由红点指示的断点。这里，我们建议点击执行加法的第二行。通过执行以下函数调用代码：

```python
resultat = add(1, 2)
print(resultat)
```

程序将在 `add` 函数的第二行停止。你可以在“Variables”标签页中查看变量 `a` 和 `b` 的值，并在“Sources”标签页中查看相关源代码。断点在“Breakpoints”标签页中分组。通过导航“Callstack”标签页，你可以继续执行程序直到下一个断点。

**悬停：** 当鼠标悬停在代码的任何部分时，如果代码的某部分变为下划线，则可以按 `CTRL` 键获取有关该函数的信息。例如，将鼠标悬停在以下代码上：

```python
from numpy import linalg
```

并在 `numpy` 或 `linalg` 上按住 `CTRL` 键，将显示一个包含有关这些模块说明的窗口。对于手动定义的函数，如果它们包含 docstring，情况也是如此：

```python
def square(x):
    """Definition of the function x -> x²"""
    return x*x
```

将鼠标移到单词 `square` 上：

```python
r = square(4)
```

会将其下划线，并按 `CTRL` 键会显示定义。

**诊断：** 关键错误或警告由红色或橙色下划线指示，例如，在未定义变量的情况下：

```python
def f(x):
    if x:
        undefined_variable
    return x
```

**建议：** 在单元格中输入 `linalg.` 时，会显示该模块中可用函数的建议。在其他情况下，建议通过 `TAB` 键激活。例如，对于手动定义的字典：

```python
dic = {'key1':3, 'key2':5}
```

在单元格中输入 `dic[` 后跟 `TAB` 键，建议 `'key1'` 和 `'key2'` 就会出现。

**签名：** 输入 `linalg.solve(` 后，会出现该函数的帮助和签名，*即*，该函数中参数的使用方式。将鼠标放在单词 `solve` 上并按 `CTRL` 键，也会出现函数的描述。

**引用：** 点击一个符号，其其他用法会高亮显示。

**定义：** 右键点击一个符号，然后点击“Jump to definition”，可以跳转到该函数的定义。例如，可以在以下代码上测试：

```python
f(None)
```

**重命名：** 可以通过右键点击相关变量并选择“Rename symbol”来智能地重命名变量（*即*，例如不重命名局部变量）。

**诊断面板：** 可以使用“Diagnostics panel”对诊断进行排序和导航。要打开它，只需从单元格的上下文菜单（鼠标右键）中选择“Show diagnostics panel”。

**个性化：** Jupyter Lab 的“Settings”菜单允许你自定义工作环境，特别是选择主题、字体大小、默认缩进，以及许多其他更高级的选项。

# 第 2 章 数据结构

DOI: [10.1201/9781003565451-2](https://doi.org/10.1201/9781003565451-2)

为了表示数据结构，Python 提供了四种基本类型：列表（类型 `list`）、元组（类型 `tuple`）、集合（类型 `set`）和字典（类型 `dict`）。本章的目的是展示这些数据结构之间的根本区别，并解释它们最适合用于什么。有关数据结构的详细文档可在以下地址获取：[`docs.python.org/3/tutorial/datastructures.html`](https://docs.python.org/3/tutorial/datastructures.html)。

## 涵盖的概念

*   数据结构（`list`、`tuple`、`set`、`dictionary`）

*   可变和不可变类型

*   可哈希类型

*   `list`、`set` 和 `dictionary` 推导式

*   数值序列

## 练习

## 练习 2.1 列表

列表是一种允许存储异构元素的结构：

```python
list0 = [0, 5.4, "string", True]
```

列表是可变的，*即*，可以修改元素、添加或删除元素，而无需重新定义整个列表。

```python
list0[3] = False # 将 True 替换为 False
list0.append("new") # 将字符串 "new" 添加到列表
list0.insert(2, 34) # 在位置 2 插入 34
list0.remove(0) # 移除 0
```

特别是，在复制列表时必须小心。如果我们执行以下代码：



```
list1 = list0
list1[2] = "change"
list0
```

那么`list0`也会被修改，并且与`list1`相等。要创建一个真正的副本，你必须使用以下代码：

```
list2 = list0.copy()
list2[2] = "rechange"
list0
```

这不会修改`list0`。请注意，可以在函数内部修改列表的元素：

```
def f(l):
    l[0] = 0
f(list0)
```

最后，可以借助列表推导式来创建列表：

```
list1 = [2*i+1 for i in range(10)]
```

*   **a.** 在文档中查找连接两个列表的语法。

    *提示：* 参见地址处的文档：[`docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range`](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range)。

*   **b.** 在文档中查找从列表中提取切片的语法，*即*，如果`a`是一个长度为 10 的列表，返回从第 6 到第 9 个元素。

    *提示：* 参见地址处的文档：[`docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range`](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range)。

*   **c.** 在文档中查找返回列表长度的语法。

*   **d.** 编写一个函数`fibonacci(N)`，返回由*u*[*n* + 2] = *u*[*n* + 1] + *u*[*n*]定义的斐波那契数列的前*N*项列表，其中*u*[0] = 0 且*u*[1] = 1。

*   **e.** 编写一个函数`pascal(N)`，返回帕斯卡三角形的第*N*行：

    ![帕斯卡三角形，一个数字的三角形排列，其中每个数字是其正上方两个数字之和。第一行包含一个单独的 1，第二行是 1 和 1。第三行是 1, 2, 1，第四行是 1, 3, 3, 1。第五行的数字是 1, 4, 6, 4, 1，第六行包含 1, 5, 10, 10, 5, 1。](img/ufig2_1.jpg)

*   **f.** 设(*u*[*n*])[*n* ∈ ℕ]和(*v*[*n*])[*n* ∈ ℕ]是由*u*[0] = 1, *v*[0] = 1 以及以下公式定义的序列：

    $$\begin{matrix} u_{n + 1} & {= u_{n} + v_{n}\ ,} & v_{n + 1} & {= 2u_{n} - v_{n}\ ,} \end{matrix}$$

    对于*n* ≥ 0。计算*u*[100]和*v*[100]。

    *答案：* *u*[100] = *v*[100] = 717897987691852588770249。

*   **g.** 编写一个函数`vk(n0,K)`，对于两个整数*n*[0]和*K* ≥ 1，计算由*v*[0] = *n*[0]和以下公式定义的值序列*v*[*k*]：

    $$\begin{array}{l} {v_{k + 1} = \left\{ \begin{matrix} {3v_{k} + 1} & {\text{如果~}v_{k}\ \text{是奇数},} \\ \frac{v_{k}}{2} & {\text{如果~}v_{k}\ \text{是偶数},} \end{matrix} \right.} \end{array}$$

    对于 0 ≤ *k* < *K*。对于*K* = 1000 和不同的*n*[0] ∈ {10, 100, 1000, 10000}值，显示最后计算的五个值，*即*，(*v*[*K* − 4], *v*[*K* − 3], *v*[*K* − 2], *v*[*K* − 1], *v*[*K*])。

    *答案：* 以下陈述是正确的：

    ```
    vk(10,1000) == [1, 4, 2, 1, 4]
    vk(100,1000) == [2, 1, 4, 2, 1]
    vk(1000,1000) == [1, 4, 2, 1, 4]
    vk(10000,1000) == [4, 2, 1, 4, 2]
    ```

## 练习 2.2 元组

元组与列表一样，允许存储异构元素：

```
tuple0 = (0, 5.4, "string", True)
```

但与列表不同，元组是不可变的。无法修改、添加或删除一个元素，除非重新定义整个元组。元组相对于列表的优势在于它是可哈希的，*即*，它可以用作字典中的键。

最后，可以在元组内赋值变量，例如：

```
(a,b) = (1,9)
```

这对于在不使用额外变量的情况下交换两个变量特别有用：

```
(a,b) = (b,a)
```

*   **a.** 验证元组是不可变的。

*   **b.** 定义一个函数`mdlast(lst,val)`，其参数是一个整数元组列表`lst`和一个整数`val`，并返回一个新列表，其中每个元组的最后一个元素被替换为`val`。例如，如果`lst = [(10, 20), (30, 40, 50, 60), (70, 80, 90)]`，那么`mdlast(lst,100)`应该返回`[(10, 100), (30, 40, 50, 100), (70, 80, 100)]`。

*   **c.** 如何将元组转换为列表，反之亦然？

## 练习 2.3 集合

集合用于存储集合论意义上的异构元素：

```
set0 = {0, 5.4, "string", True}
```

可以测试一个元素是否属于一个集合：

```
if "string" in set0:
    print("inside")
```

集合是可变的，因此可以向集合中添加或删除元素：

```
set0.add(18) # 向集合中添加 18
set0.add(0) # 向集合中添加 0（这没有任何作用，因为 0
↪  已经属于该集合）
set0.remove("string") # 从集合中移除"string"
```

另一方面，集合只能包含可哈希的元素，*即*不可变的。特别地，一个集合不能包含另一个集合：

```
set1 = {{1,2},{3},{4}}
TypeError: unhashable type: 'set'
```

请注意，在 Python 中也有不可变的集合，称为`frozenset`：

```
frozenset0 = frozenset([0, 5.4, "string", True])
```

字符串可以转换为集合：

```
set1 = set('abracadabra')
```

与列表一样，可以使用集合推导式：

```
set2 = {x for x in 'abracadabra' if x not in 'abc'}
```

在这个例子中，字符串被自动转换为集合。请注意，空集由`set()`定义。

*   **a.** 定义一个函数`divisible(n)`，返回小于或等于 100 且能被`n`整除的整数集合。

*   **b.** 查阅文献以找到两个集合的交集、并集和差集。确定小于或等于 100 且不能被 2 整除但能被 3 和 5 整除的数字。

    *提示：* 参见地址处的集合文档：[`docs.python.org/3/library/stdtypes.html#set`](https://docs.python.org/3/library/stdtypes.html#set)。

## 练习 2.4 字典

字典是一种允许存储由键（也是异构的）索引的异构元素的结构：

```
dict0 = {"apples": 0, "pears": 4, 12: 2}
```

字典的元素可以通过键访问：

```
dict0["apples"]
dict0[12]
```

字典可以看作是一个关联数组，将每个键与一个值相关联。键列表和值列表分别可以通过`dict0.keys()`和`dict0.values()`访问。字典是可变的，因此可以修改键值关联，也可以添加或删除一个：

```
dict0["apples"] = 3 # 修改与 apples 关联的值
dict0["oranges"] = "many" # 添加 oranges 作为键，值为
↪  "many"
del dict0["pears"] # 移除键 pears，因此也移除了其值
dict0.pop("apples") # 移除键 apples，因此也移除了其值
```

尽管字典是可变的，但构成它的键必须是可哈希的对象，*即*不可变的。因此，列表或集合不能用作字典中的键：

```
dict0[list0] = "test"
TypeError: unhashable type: 'list'
dict0[set0] = "retest"
TypeError: unhashable type: 'set'
```

另一方面，可以使用元组或`frozenset`作为键：

```
dict0[tuple0] = "test"
dict0[frozenset0] = "rest"
```

因此`frozenset`很有用。与列表和集合一样，可以使用字典推导式：

```
dict1 = {x: x**2 for x in range(5)}
```

最后，字典的一个有趣特性是解包，如下例所示：

```
def add(a=0, b=0):
    return a + b
d = {'a': 2, 'b': 3}
add(**d)
```

*   **a.** 如何定义一个空字典？

*   **b.** 如何将多个字典连接在一起？

*   **c.** 我们考虑一个单词列表：

    ```
    words = ['Apricot', 'Cranberry', 'Pineapple', 'Banana',
    ↪  'Blackcurrant', 'Cherry', 'Lemon', 'Clementine',
    ↪  'Quince', 'Date', 'Strawberry', 'Raspberry',
    ↪  'Pomegranate', 'Gooseberry', 'Persimmon', 'Kiwi',
    ↪  'Litchi', 'Mandarin', 'Mango', 'Melon', 'Mirabelle',
    ↪  'Nectarine', 'Orange', 'Grapefruit', 'Papaya', 'Peach',
    ↪  'Pear', 'Apple', 'Plum', 'Grape']
    ```



编写一个函数 `position(words, x, n)`，该函数返回一个单词列表，其中这些单词的第 `n` 个字母（从零开始计数，与 Python 一致）是字符 `x`。

*答案：* 例如，`position(words,'e',4)` 应返回以下列表：

```
['Clementine', 'Gooseberry', 'Grapefruit', 'Apple', 'Grape']
```

*   **d.** 假设单词列表非常长，那么每次计算 `position` 函数时，都需要搜索整个单词集合，这会花费相当长的时间。为了改进这一点，构建一个字典 `mots_dict`，其键为元组 `(x,n)`，值为第 `n` 个字母是字符 `x` 的单词列表，*即*，使得 `mots_dict[x,n]` 返回与 `position(words, x, n)` 相同的结果，只是顺序可能不同。这样，在构建字典时只需遍历一次单词列表，之后对于任何查询，字典的评估都极其快速。

## 解答

## 解答 2.1 列表

`+` 运算符允许列表的连接：

```
list1 = [1,3,4,"a",29]
list2 = ["e",37,2]
list1 + list2
```

你需要使用 `list` 将 `range` 类型转换为列表：

```
a = list(range(10))
a[6:10]
```

`len` 函数返回列表的长度：

```
list3 = [2,5,"19",4,8,"R"]
len(list3)
```

其思想是从前两个元素开始，逐个元素构建列表：

```
def fibonacci(N):
    # 初始化
    out = [0,1]
    for i in range(2,N):
        # 将前两个元素的和添加到列表 out 中
        out.append(out[i-1]+out[i-2])
    return out
```

通过使用递归函数，问题简化为编写从一行移动到下一行的逻辑：

```
def pascal(N):
    # 递归的初始化
    if N == 1:
        return [1]
    else:
        # 前一行
        previous = pascal(N-1)
        # 返回由前一行组成的新行
        return [1] + [previous[i] + previous[i+1] for i in
        range(N-2)] + [1]
```

以下技巧允许我们同时设置 `u` 和 `v` 的新值，否则你需要使用一个额外的变量来保存其中一个旧值：

```
def uv(n):
    # 初始值
    u = 1
    v = 1
    for i in range(n):
        # 这允许同时定义新的 u 和 v
        u,v = u+v, 2*u-v
    return [u,v]
print(uv(100))
```

由于只要求最后五个值，存储所有值是没有用的。由于只有偶数被 2 整除，该序列仍然是一个整数序列。为了在 Python 中保持这个性质，你必须使用整数除法：

```
def vk(n0,K):
    # 初始化
    v = int(n0)
    # 存储最后 5 个结果的列表
    out = []
    for i in range(K):
        # 如果 vk 是偶数
        if v % 2 == 0:
            v = v//2
        else:
            v = 3*v+1
        # 返回最后 5 个值
        if i in range(K-5,K):
            out.append(v)
    return out
for n0 in [10,100,1000,10000]:
    print(vk(n0,1000))
```

## 解答 2.2 元组

如果你尝试修改一个元组，会出现错误：

```
tuple0 = (0, 5.4, "string", True)
tuple0[3] = False # 无法修改值
TypeError: 'tuple' object does not support item assignment
del tuple0[1] # 无法删除值
TypeError: 'tuple' object doesn't support item deletion
```

由于元组是不可变的，一个简单的方法是选择元组中除最后一个元素外的所有元素，然后将元组与一个元素 `(100,)` 连接：

```
def mdlast(lst,val):
    return [t[:-1] + (100,) for t in lst]
lst = [(10, 20), (30, 40, 50, 60), (70, 80, 90)]
mdlast(lst,100)
```

运算符 `list` 和 `tuple` 允许转换为各自的类型：

```
list0 = [0, 5.4, "string", True]
tuple0 = (0, 5.4, "string", True)
list0 == list(tuple0)
tuple0 == tuple(list0)
```

## 解答 2.3 集合

集合推导式允许简单地返回 `n` 的倍数的整数：

```
def divisible(n):
    return {n*i for i in range(100//n+1)}
```

我们计算能被 3 和 5 整除的数字的交集，然后减去能被 2 整除的数字：

```
inter = divisible(3).intersection(divisible(5)) # 能被 3 和 5 整除的数字
inter = inter.difference(divisible(2))
inter
```

或等效地：

```
( divisible(3) & divisible(5) ) - divisible(2)
```

## 解答 2.4 字典

有两种方法定义空字典，可以使用 `dict()` 或：

```
empty_dict = dict()
empty_dict = {}
```

一种方法是创建一个空字典，然后从其他字典向其添加数据：

```
dic1={1:10, 2:20}
dic2={2:20, 3:30, 4:40}
dic3={5:50, 6:60, 3:99}
out = {}
for d in (dic1, dic2, dic3): out.update(d)
```

也可以使用解包：

```
out = {**dic1, **dic2, **dic3}
```

或从 Python 3.9 开始：

```
out = dic1 | dic2 | dic3
```

其思想是在遍历所有单词时逐步填充一个列表：

```
def position(words, x, n) :
    out = [ ]
    # 遍历单词
    for word in words :
        # 如果第 n 个字母存在且是 x，则添加该单词
        if n < len(word) and word[n] == x :
            out.append(word)
    return out
print(position(words,'e',4))
```

我们注意到，在由多个谓词的合取形成的条件中，一旦一个谓词为假，后续的谓词就不会被执行。因此，谓词的顺序很重要，例如，之前的代码在使用 `if word[n] == x and n < len(word):` 时会返回错误。

使用 `get` 允许在尝试访问不存在的键时返回一个可选参数：

```
words_dict = {}
for word in words:
    for i,c in enumerate(word) :
        words_dict[(c,i)] = words_dict.get((c,i), []) +
        [word]
print(words_dict['e',4])
```

# 第 3 章 同构结构

DOI: [10.1201/9781003565451-3](https://doi.org/10.1201/9781003565451-3)

Python 的默认数据结构可以处理异构数据（例如，整数和字符串）。这一特性使得 Python 数据结构极其灵活，但代价是性能。确实，由于必须支持异构数据，无法为数据结构分配固定的内存范围，这会减慢其使用速度。特别是在数学中，固定大小的同构数据集（整数列表、实数或复数向量、矩阵……）非常常见。NumPy 模块定义了 `ndarray` 类型，该类型针对此类固定大小的同构数据结构进行了优化。NumPy 文档可在以下地址获取：[`numpy.org/doc/stable/`](https://numpy.org/doc/stable/)。

要加载 NumPy 模块，通常按如下方式进行：

```
import numpy as np
```

## 涵盖的概念

*   同构数据表

*   切片

*   向量运算

*   索引和选择

## 练习

## 练习 3.1 Numpy 入门

**创建：** NumPy 数组的元素的大小和类型必须预先知道。创建 NumPy 数组的第一种方法是通过指定大小和类型来构造一个填充零的数组：

```
array0 = np.zeros(3, dtype=int) # 3 个整数的向量
array1 = np.zeros((2,4), dtype=float) # 大小为 2x4 的浮点数数组
array2 = np.zeros((2,2), dtype=complex) # 大小为 2x2 的复数方阵
array3 = np.zeros((5,6,4)) # 三维浮点数数组
```

第二种方法是直接传递数据：

```
array4 = np.array([1,4,5]) # 整数向量
array5 = np.array([[1.1,2.2,3.3,4.4],[1,2,3,4]]) # 大小为 2x4 的浮点数矩阵
array6 = np.array([[1+1j,0.4],[3,1.5]]) # 大小为 2x2 的复数矩阵
```

然后 NumPy 将自行确定数组的类型和大小。注意，可以强制指定类型：

```
array0 = np.array([1,4,5], dtype=complex) # 复数向量
```



NumPy 数组 `array1` 的元素类型可以通过 `array1.dtype` 来确定。该数组的大小由 `array1.shape` 给出。以下命令用于访问数组元素：

```
array4[1] # 返回 4
array5[1,3] # 返回 4.0
```

请注意，索引从 0 开始，而不是从 1 开始。NumPy 数组是可变的，这意味着可以在保持相同类型和大小的同时修改数据：

```
array0[1] = 4
array1[1,3] = 3.3
array3[3,4,2] = 3
```

**切片：** 切片允许你访问表格的特定部分：

```
array4[2:3] # 返回索引在 2 和 3 之间的元素
array1[0,:] # 返回 array1 的第一行
array1[:,-1] # 返回 array1 的最后一列
array3[3,3:5,1:4] # 返回相应的子矩阵
```

**迭代：** 可以在数组的第一个维度上进行迭代，例如，返回各行的总和：

```
for i in array5:
    print(np.sum(i))
```

**a.** 研究 `arange` 函数的文档，并使用此函数生成向量 (5, 6, 7, 8, 9) 和 (3, 5, 7, 9)。

*提示：`arange` 函数的文档可在以下地址找到：* [`numpy.org/doc/stable/reference/generated/numpy.arange.html`](https://numpy.org/doc/stable/reference/generated/numpy.arange.html)。

**b.** 研究 `linspace` 函数的文档，并使用它在区间 [2,5] 内生成 10 个均匀分布的数字。

**c.** 阅读 `reshape` 函数的文档，并依次执行以下转换：

$$\begin{array}{l} {(1,2,3,4,5,6) \rightarrow \begin{pmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{pmatrix} \rightarrow \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix} \rightarrow \begin{pmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{pmatrix}} \end{array}$$

## 练习 3.2 数组运算

NumPy 数组的基本算术运算是逐元素执行的：

```
mat1 = np.array([[1,2.5,3],[5,6.1,8],[3,2,5]])
mat2 = np.array([[1,0.5,0],[0,0.9,8],[2,0,0]])
mat1 + mat2 # 逐元素求和
mat1 * mat2 # 逐元素求积（不是矩阵乘积）
10*mat1**2 # 返回 mat1 元素平方的 10 倍
```

NumPy 定义的大多数数学函数（参见 [`numpy.org/doc/stable/reference/routines.math.html`](https://numpy.org/doc/stable/reference/routines.math.html)）也是逐元素执行的：

```
np.cos(mat1) # 返回 mat1 的逐元素余弦值
np.exp(mat1) # 返回 mat1 的逐元素指数值
```

矩阵乘积可以通过以下三种方式之一执行：

```
np.dot(mat1,mat2)
mat1.dot(mat2)
mat1 @ mat2
```

*   **a.** 给定一个向量 (`v[0]`, `v[1]`, …, `v[n-1]`)，该向量的离散导数定义为向量 (`d[0]`, `d[1]`, …, `d[n-2]`)，其中 `d[i] = v[i+1] - v[i]`，对于 `i = 0, 1, …, n-2`。

    编写一个函数 `diff_list` 来计算列表的离散导数，以及一个函数 `diff_np` 来对 NumPy 向量执行相同的操作，但使用切片。

*   **b.** 设 `a_list` 和 `a_np` 分别是一个列表和一个数组，包含 1000 个在区间 [0,1] 内随机抽取的元素：

    ```
    a_list = [np.random.random() for _ in range(1000)]
    a_np = np.random.random(1000)
    ```

    比较 `diff_list(a_list)` 和 `diff_np(a_np)` 的执行时间。

    *提示：在 Jupyter Lab 中，确定单元格执行所需的时间非常容易，只需在单元格开头使用 `%%time`，例如：*

    ```
    %%time
    result = diff_list(a_list)
    ```

    要多次评估单元格并平均执行时间以获得更准确的结果，请将 `%%time` 替换为 `%%timeit`。文档可在以下地址找到：[`ipython.readthedocs.io/en/stable/interactive/magics.html#magic-timeit`](https://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-timeit)。

    *答案：使用 NumPy 数组的执行时间应该比使用列表快大约 50 到 100 倍！*

## 练习 3.3 范德蒙德矩阵

对于 `p`, `n` ∈ ℕ* 和 **x** = (`x[1]`, …, `x[p]`) 一个大小为 `p` 的向量，相应的范德蒙德矩阵定义为：

$$\begin{array}{l} {V(\mathbf{x},n) = \begin{pmatrix} 1 & x_{1} & x_{1}^{2} & \cdots & x_{1}^{n - 1} & x_{1}^{n} \\ 1 & x_{2} & x_{2}^{2} & \cdots & x_{2}^{n - 1} & x_{2}^{n} \\ \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\ 1 & x_{p - 1} & x_{p - 1}^{2} & \cdots & x_{p - 1}^{n - 1} & x_{p - 1}^{n} \\ 1 & x_{p} & x_{p}^{2} & \cdots & x_{p}^{n - 1} & x_{p}^{n} \end{pmatrix}.} \end{array}$$

*   **a.** 编写一个函数，使用双重循环逐元素构造矩阵 `V(x, n)`。

*   **b.** 在建立将 `V(x, n)` 的第 `k` 列仅表示为 **x** 和 `k` 的函数的关系后，编写第二个函数，使用此关系逐列构造矩阵 `V(x, n)`。

*   **c.** 在建立 `V(x, n)` 的第 `k` 列、其第 (`k-1`) 列和向量 **x** 之间的关系后，编写第三个函数，使用此关系逐列构造矩阵 `V(x, n)`。

*   **d.** 对于 `n = 150`、`p = 100` 和随机生成的 **x**，比较这三个函数的执行时间。

## 练习 3.4 数组索引 (!)

切片允许你选择数组中的块，但也可以使用数组作为索引来选择不相邻的元素：

```
a = np.arange(12)**2 # 完全平方数数组
i = np.array([1,3,8,5]) # 索引数组
a[i] # 索引为 i 的元素数组
```

请注意，也可以使用更高维度的数组进行索引。结果是一个与索引形状相同的数组：

```
j = np.array([[3,4],[9,7]]) # 二维索引数组
a[j] # 选择索引为 j 的元素
```

对于多维数组：

```
b = np.array([[0,1,2,3],[4,5,6,7],[8,9,10,11]])
i = np.array([0,1,2,2]) # 第一维索引数组
j = np.array([1,0,3,1]) # 第二维索引数组
b[i,j] # 选择索引为 ij 的元素
```

最后，可以使用布尔数组对数组进行索引：

```
c = np.array([[0,1,2,3],[4,5,6,7],[8,9,10,11]])
cond = (c >= 5) # 布尔数组，如果 >= 5 则为 True，否则为 False
c[cond] = 5 # 将所有大于 5 的条目赋值为 5
```

对于以下内容，我们考虑以下数字：

```
[0.9602, -0.99, 0.2837, 0.9602, 0.7539, -0.1455, -0.99,
 -0.9111, 0.9602, -0.1455, -0.99, 0.5403, -0.99, 0.9602,
 0.2837, -0.99, 0.2837, 0.9602]
```

作为在 2 到 3.7 秒之间每 0.1 秒进行一次测量的结果。

*   **a.** 由于测量值应为正数，当值为负数时，将数据更改为 0。

*   **b.** 计算前一次测量值为最大值的时间点。

*   **c.** 对于每个最大测量值，返回前一次测量值、最大测量值和下一次测量值。如果前一次或下一次测量值不存在，则用 `np.nan` 替换它们。

## 解答

## 解答 3.1 NumPy 简介

`arange` 函数类似于 `range` 函数，但返回一个 NumPy 数组：

```
np.arange(5,10) # 向量 (5,6,7,8,9)
np.arange(3,10,2) # 向量 (3,5,7,9)
```

`linspace` 函数允许在区间内生成一定数量的点：

```
np.linspace(2,5,10)
```

转换依次由以下给出：

```
mat0 = np.arange(1,7)
mat1 = mat0.reshape(3,2)
mat2 = mat1.reshape(2,3)
mat3 = mat2.T
```

可以直接从第一个矩阵转换到最后一个矩阵：

```
mat0.reshape(3,2,order='F')
```

## 解答 3.2 数组运算

列表的定义：

```
def diff_list(lst):
    out = []
    for i in range(len(lst)-1):
        out.append(lst[i+1]-lst[i])
    return out
```

以及使用索引的 NumPy 数组的定义：

```
def diff_np(vec):
    return vec[1:] - vec [:-1]
```

对于列表：



```
%%timeit
result = diff_list(a_list)
```

执行时间为 197 µs ± 5.48 µs。对于 NumPy 数组：

```
%%timeit
result = diff_np(a_np)
```

执行时间为 2.07 µs ± 42.9 ns。

## 解决方案 3.3 范德蒙德矩阵

这是一个通过双重循环逐个填充矩阵元素的方法：

```
def vdm_1(x,n):
    p = np.size(x)
    vdm = np.empty((p,n+1))
    for i in range(p):
        for j in range(n+1):
            vdm[i,j] = x[i]⁎⁎j
    return vdm
```

*V*(**x**, *n*) 的第 *k* 列是向量 **x** 的元素提升到 *p* 次幂，因此可以逐列填充矩阵：

```
def vdm_2(x,n):
    p = np.size(x)
    vdm = np.empty((p,n+1))
    for k in range(n+1):
        vdm[:,k] = x⁎⁎k
    return vdm
```

为了避免将向量 **x** 提升到 *p* 次幂，可以利用前一列：

```
def vdm_3(x,n):
    p = np.size(x)
    vdm = np.ones((p,n+1))
    for j in range(1,n+1):
        vdm[:,j] = vdm[:,j-1]⁎x
    return vdm
```

执行时间可以很容易地用 `%%timeit` 确定：

```
n, p = 150, 100
x = np.random.rand(p)
```

```
%%timeit
vdm_1(x,n)
```

```
%%timeit
vdm_2(x,n)
```

```
%%timeit
vdm_3(x,n)
```

毫不奇怪，执行时间在递减，因为双重循环比单循环慢，而乘法比幂运算更快。

## 解决方案 3.4 数组索引 (!)

最简单的方法是使用索引：

```
# 时间和测量值的数组
time = np.arange(2,3.8,0.1)
data = np.cos([6,3,5,6,7,8,3,9,6,8,3,1,3,6,5,3,5,6]).round(4)
# 通过将负值替换为零来修正
data[data < 0] = 0
```

索引可以轻松返回最大测量值对应的时间：

```
# 由最大测量值的布尔数组索引的时间
time[data == data.max()]
```

为了避免过于手动地管理副作用，模运算对于选择有意义的元素很有用，即使你稍后必须替换它们：

```
# 测量次数
nb = len(time)
# 最大测量值的索引
ind = np.arange(nb)[data == np.max(data)]
# 最大测量值前后元素的索引
tab = np.array([ind-1,ind, ind+1])
# 相邻测量值的数组（模运算允许我们为
↪  测量范围之外的值赋值）
adjacents = data[tab % nb]
# 修改范围之外的值
adjacents[tab < 0] = np.nan
adjacents[tab >= nb] = np.nan
```

# 第 4 章 绘图

DOI: [10.1201/9781003565451-4](https://doi.org/10.1201/9781003565451-4)

绘制数值或符号计算的结果对于分析或解释它们至关重要。Matplotlib 模块允许进行非常多样化的可视化。Matplotlib 的文档可在以下地址获取：[`matplotlib.org/users/`](https://matplotlib.org/users/)。

要使用它，通常这样导入：

```
import matplotlib.pyplot as plt
```

并且 NumPy 通常也非常有用：

```
import numpy as np
```

## 涵盖的概念

*   一维绘图

*   二维和三维绘图

*   蛛网图

*   分岔图

*   通过并行化进行优化

## 练习

## 练习 4.1 绘图

例如，`plot` 函数可用于表示函数 *x*²：

```
x = np.linspace(0,1,50)
y = x⁎⁎2
plt.plot(x,y)
plt.show()
```

为了定义一个漂亮的图形，可以像 图 4.1 那样导出，语法如下：

```
plt.figure(figsize=(8,5)) # 图形尺寸（英寸）
plt.title(r'Plot of $x²$') # 图形标题（可以包含
↪  LaTeX 代码）
plt.xlabel(r'$x$') # 水平轴标签
plt.ylabel(r'$y$') # 垂直轴标签
plt.plot(x, y, marker='o', label=r"$x²$") # 图例
plt.legend() # 显示图例
plt.savefig("test.pdf") # 将图形导出为 PDF
plt.savefig("test.png", dpi=100) # 将图形导出为 PNG
plt.show()
```

![函数 x 平方在区间 0 到 1 上使用 50 个点的图形表示。](img/fig4_1.jpg)

图 4.1 *x*² 的绘图。

*   **a.** 在同一图形中绘制 *k* = 1, 2, 3 时 *x* ∈ [0, 2*π*] 上的函数 sin (*k**x*) 和 cos (*k**x*)。使水平轴上的刻度都为 $\frac{\pi}{2}$，如 图 4.2 所示。

    ![函数 sin(kx) 和 cos(kx) 在区间 [0,2π] 上对于 k=1,2,3 的图形表示。](images/fig4_2.jpg)

    图 4.2 *k* = 1, 2, 3 时 sin (*k**x*) 和 cos (*k**x*) 的绘图。

    *提示：使用地址中描述的* `xticks` *函数：* [`matplotlib.org/api/_as_gen/matplotlib.pyplot.xticks.html`](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.xticks.html)。

*   **b.** 查看 `imshow` 函数的帮助，并使用它绘制一个大小为 10 × 10 的 [0,1] 范围内的随机数矩阵，如 图 4.3 所示。

    ![一个大小为 10×10 的随机矩阵的图形表示，带有颜色条。](img/fig4_3.jpg)

    图 4.3 随机矩阵的绘图。颜色对应于矩阵元素的值。

*   **c.** 绘制函数 $f(x,y) = \frac{- y}{5} + e^{- x^{2} - y^{2}}$ 在 *x* ∈ [−3, 3] 和 *y* ∈ [−3, 3] 上的密度图和等高线图，如 图 4.4 所示。

    ![左侧是函数 f(x,y) 等于 -y/5 加上 exp(-x² - y²) 在正方形 -3 到 3 乘以 -3 到 3 上的密度图，带有颜色条。右侧是同一函数在同一定义域上的大约 10 条等高线。](img/fig4_4.jpg)

    图 4.4 函数 *f* 的密度图和等高线图。

## 练习 4.2 确定性混沌

目标是研究一个极其简单的种群演化模型。尽管其特征过于简化，但该模型呈现了许多非常有趣的性质，特别是混沌性质。

离散时间 *i* ∈ ℕ 时种群的比例记为 *x*[*i*] ∈ [0, 1]。种群的演化由 *x*[*i* + 1] = *f* *μ* 给出，其中 *f*[ *μ*] : [0, 1] → [0, 1] 是由以下公式定义的函数：

$$\begin{array}{l} {f_{\!\mu}(x) = \mu x(1 - x)\ .} \end{array}$$

参数 *μ* ∈ [0, 4] 描述种群增长。映射 *f*[ *μ*] 称为参数 *μ* 的逻辑斯谛映射。

*   **a.** 在 Python 中定义函数 *f*[ *μ*] 为 `f`(`x`, `m``u`) = *f* *μ*，并绘制它在几个不同 *μ* 值下的图形。

*   **b.** 为什么在模型中 *μ* 的值不能大于 4？

*   **c.** 定义一个函数，它以 *μ* 的值、初始数据 *x*[0] ∈ [0, 1] 和一个数 *n* ∈ ℕ 作为参数，并返回列表 *S*[*μ*]^(*n*) = (*x*[0], *x*[1], *x*[2], *x*[*n*])。修改此函数，使其可以接受一个可选参数 *m* ∈ ℕ，并返回列表 *S*[*μ*]^(*m*, *n*) = (*x*[*m*], *x*[*m* + 1], …, *x*[*n*])，即从 *S*[*μ*]^(*n*) 中移除前 *m* − 1 个元素。

*   **d.** 通过为参数 *x*[0] 和 *μ* 的不同值绘制列表 *S*[*μ*]^(*n*) 的图形表示来测试此函数。观察序列的不同行为。

    **蛛网图：** 更具体地研究当 *μ* 变化时发生什么的一种方法是绘制蛛网图，它由用直线连接以下点组成：

    $$\begin{array}{l} {\left\{ (x_{0},0),(x_{0},x_{1}),(x_{1},x_{1}),(x_{1},x_{2}),(x_{2},x_{2}),\ldots,(x_{n},x_{n}),(x_{n},x_{n + 1}) \right\}.} \end{array}$$

*   **e.** 定义一个函数，返回构建蛛网图所需的点列表。

    *提示：为了之后使用 Matplotlib，有时将点列表* {(*x*[0], *y*[0]), (*x*[1], *y*[1]), …, (*x*[*n*], *y*[*n*])} *表示为 x 坐标向量和 y 坐标向量会更简单，即* (*x*[0], *x*[1], …, *x*[*n*]) *和* (*y*[0], *y*[1], …, *y*[*n*])。



## 练习 4.2 Logistic 映射

*   **f.** 定义一个函数，用于绘制函数 `f[μ]` 的图像、恒等函数的图像，以及连接前一个列表中各点的线段。

*   **g.** 通过实验，定性研究参数和 `x[0]` 的影响。描述当 `μ` 增加时观察到的行为。

    **分岔图：** 之前的实验表明，序列 `x[i]` 在长时间（*即*，当 `i` 很大时）的行为与初始条件 `x[0]` 的选择无关，但很大程度上取决于参数 `μ` 的值。本节的目标是为每个 `μ` 值图形化地表示点集 `S[μ]^(m, n) = (x[m], x[m + 1], …, x[n])`，*即*，将 `μ` 放在横轴上，将 `S[μ]^(m, n)` 的所有值放在纵轴上。为了清理图表并仅保留系统的长期行为，一个很好的参数选择是 `n = 200` 和 `m = 100`。

*   **h.** 定义一个函数，对于给定的 `μ` 值列表 `L`、初始数据 `x[0] ∈ [0, 1]` 和整数 `m, n ∈ ℕ`，返回点列表 `{(μ, x) : x ∈ S[μ]^(m, n) for μ ∈ L}`。

*   **i.** 定义一个函数来绘制这个点列表。建议取 `L` 为区间 `[0, 4]` 内的 1000 个值的列表。

    *提示：* 使用 Matplotlib 的 scatter 函数，设置 `s=1` 和 `edgecolor='none'`。

*   **j.** 解释得到的图表，特别是它关于系统长期行为的说明。近似确定在哪些 `μ` 值下，系统：

    *   以零为唯一不动点；

    *   具有唯一的非零不动点；

    *   在两个不同的值之间振荡（长度为 2 的周期）；

    *   在四个不同的值之间振荡（长度为 4 的周期）；

    *   在三个不同的值之间振荡（长度为 3 的周期）。

    **吸引子的表示：** 对于接近 4 的 `μ` 值，种群 `x[i]` 的值看起来或多或少是随机的。然而，系统是纯确定性的，因为对于给定的初始值 `x[0]`，种群 `x[i]` 的定义没有随机性。这种*先验*的随机行为被称为确定性混沌。为了注意到点 `x[i]` 并非随机确定，目标是图形化地表示点 `(x[n], x[n + 1])`，以观察 `x[n + 1]` 相对于 `x[n]` 并非完全随机。

*   **k.** 对于每个给定的 `μ` 值，定义一个函数，返回点列表：

    $$\begin{array}{l} {\left\{ (x_{m},x_{m + 1}),(x_{m + 1},x_{m + 2}),\ldots,(x_{n},x_{n + 1}) \right\}\ ,} \end{array}$$

*   **l.** 对于不同的 `μ` 值绘制这些点。例如，`n = 5000` 和 `m = 100` 是一个很好的参数选择。

*   **m.** 如果每个 `x[i]` 都是在区间 `[0, 1]` 内独立于 `x[i − 1]` 随机抽取的，那么之前的图看起来会是什么样子？

## 练习 4.3 Mandelbrot 集

Mandelbrot 集定义为复数 `c ∈ ℂ` 的集合，其中由 `z[0] = 0` 和

$$\begin{array}{l} {z_{n + 1} = z_{n}^{2} + c\ ,} \end{array}$$

递归定义的复数序列是有界的。可以证明，`c ∈ ℂ` 属于 Mandelbrot 集当且仅当对于任何整数 `n`，`|z[n]| ≤ 2`。

*   **a.** 编写一个函数 `mandelbrot(c)`，通过测试前一百次迭代来近似检查点 `c ∈ ℂ` 是否在 Mandelbrot 集中。

*   **b.** 使用 `c = 0` 和 `c = 1 + i` 测试前一个函数。理论上预期的结果是什么？

    *提示：* 例如，复数 `2 + 3i` 在 Python 中定义为 `2+3j`。

*   **c.** 编写一个函数 `mandelbrot_set(N)`，生成一个大小为 `N` 的数组，表示集合 `c ∈ {x + iy : x ∈ [−2, 2] and y ∈ [−2, 2]}`，并返回一个大小为 `N` 的布尔数组，确定关联的点是否在 Mandelbrot 集中。

*   **d.** 使用前一个函数，设置 `N = 100`，用 `imshow` 绘制属于 Mandelbrot 集的点集的近似图。

*   **e.** 通过调整前几个函数，绘制在 `|z[n]| ≤ 2` 不再满足之前所需迭代次数的对数，而不是布尔值，如 图 4.5 所示。

    ![Mandelbrot 集的图形表示，颜色为迭代次数的对数。](img/fig4_5.jpg)

    图 4.5 Mandelbrot 集的图形表示，其中颜色表示离开直径为二的圆盘所需的迭代次数的对数。

*   **f.** !! 前一种方法的缺点是顺序计算每个 `c` 值，这使得评估相当慢。提出一种新的实现，允许使用 NumPy 索引并行计算所有值。

## 练习 4.4 高级图形 (!)

本练习的目的是探索 Matplotlib 提供的一系列可能性。

*   **a.** 绘制 Van der Pol 振荡器的向量场的流线：

    $$\begin{array}{l} \begin{pmatrix} y \\ {- x + \mu(1 - x^{2})y} \end{pmatrix} \end{array}$$

    对于不同的 `μ ∈ ℝ` 值。

*   **b.** 绘制参数曲线：

    $$\begin{array}{l} \begin{pmatrix} {\left( 1 + t^{2} \right)\sin(2\pi t)} \\ {\left( 1 + t^{2} \right)\cos(2\pi t)} \\ t \end{pmatrix} \end{array}$$

    对于 `t ∈ [−2, 2]`。

*   **c.** 绘制二元函数：

    $$\begin{array}{l} {f(x,y) = \sin\left( \sqrt{x^{2} + y^{2}} \right)} \end{array}$$

    在三维空间中，对于 `x ∈ [−5.5]` 和 `y ∈ [−5.5]`。

*   **d.** !! 将给定的 Möbius 带表示为参数曲面：

    $$\begin{array}{l} \begin{pmatrix} {\left( 3 + v\cos(u/2) \right)\cos u} \\ {\left( 3 + v\cos(u/2) \right)\sin u} \\ {v\sin(u/2)} \end{pmatrix} \end{array}$$

    对于 `u ∈ [0, 2π]` 和 `v ∈ [−1, 1]`。

*   **e.** !! 查看地址 [`matplotlib.org/tutorials/introductory/sample_plots.html`](https://matplotlib.org/tutorials/introductory/sample_plots.html) 上的示例，并选择两个进行理解和修改。

## 解答

## 解答 4.1 绘图

为了减少代码重复，明智的做法是使用循环来获得 图 4.1：

```
x = np.linspace(0,2⁎np.pi,100)
plt.figure(figsize=(8,5))
plt.title(r'Trigonometric functions')
plt.xlabel(r'$x$')
plt.ylabel(r'$y$')
plt.xticks([0,np.pi/2, np.pi, 3⁎np.pi/2,2⁎np.pi],
 ↪  [r'$0$',r'$\frac{\pi}{2}$', r'$\pi$',
 ↪  r'$\frac{3\pi}{2}$', r'$2\pi$'])
for k in range(1,4):
    plt.plot(x, np.sin(k⁎x), label=r"$\sin({}x)$".format(k))
    plt.plot(x, np.cos(k⁎x), label=r"$\cos({}x)$".format(k))
plt.legend()
```

`imshow` 的 `vmin` 和 `vmax` 参数用于指定图例条的范围：

```
A = np.random.rand(10,10)
plt.figure(figsize=(5,4))
plt.imshow(A, vmin=0, vmax=1)
plt.colorbar()
plt.xticks(range(A.shape[0]))
plt.yticks(range(A.shape[1]))
plt.show()
```

函数 `meshgrid` 允许将两个表示坐标的一维数组转换为两个表示二元函数 `(x, y) ↦ x` 和 `(x, y) ↦ y` 的二维数组。然后只需组合这两个二维数组：



## 解 4.2 确定性混沌

我们需要定义函数 `f[μ]`：

```python
def f(x, mu):
    return mu * x * (1 - x)
```

然后定义一个函数来绘制它：

```python
def plot_f(mu):
    x = np.linspace(0, 1, 100)
    fx = f(x, mu)
    plt.plot(x, fx)
```

测试：

```python
plot_f(2)
```

当 `μ ≥ 4` 时，函数 `f[μ]` 的值大于 1，因此在下一次迭代时会超出定义域：

```python
plot_f(5)
```

思路是定义一个空向量，然后逐个元素填充，最后选取所需部分：

```python
def simulate(mu, x0, n, m=0):
    vec = np.zeros(n + 1)
    vec[0] = x0
    for i in range(n):
        vec[i + 1] = f(vec[i], mu)
    return vec[m:]
```

最简单的方法是绘制不同 `μ` 值对应的曲线：

```python
plt.figure(figsize=(8, 5))
plt.title(r"Evolution of $x_{i+1}=f_\mu(x_i)$")
plt.xlabel("$i$")
plt.ylabel("$x_i$")
for mu in (0.5, 1, 1.5, 2, 2.5, 3, 3.5, 3.9, 3.90001):
    data = simulate(mu, 0.1, 50)
    plt.plot(data, label=r"$\mu={}$".format(mu))
plt.legend()
```

从图 4.6 可以观察到，当 `μ` 值低于约 1 时，序列稳定在 0 附近。当 `μ` 值在 1 到 3 之间时，序列似乎稳定在一个非零值附近。当 `μ` 值更大时，序列开始振荡。

![逻辑斯蒂序列前 50 项的演化图，μ 分别为 0.5、1、1.5、2、2.5、3、3.5、3.9 和 3.90001，起始值 x0 = 0.1。当 μ 值低于约 1 时，序列趋向于 0。当 μ 值在 1 到 3 之间时，序列似乎趋向于一个非零值。当 μ 值更大时，序列开始振荡。](img/fig4_6.jpg)

图 4.6 不同 `μ` 值下逻辑斯蒂序列的演化，起始值 `x[0] = 0.1`。

构建这个点列表的一种快速而优雅的方法是使用 NumPy 的 `repeat` 函数：

```python
def cobweb(data):
    x = np.repeat(data, 2)[:-1]
    y = np.repeat(data, 2)[1:]
    y[0] = 0
    return (x, y)
```

之前定义的函数需要组合起来以获得蛛网图：

```python
def plot_cobweb(mu, x0, n):
    plt.title(f"Cobweb diagram for $\\mu={mu}$")
    # 绘制 f_mu
    x = np.linspace(0, 1, 100)
    fx = f(x, mu)
    plt.plot(x, fx)
    # 绘制恒等线
    plt.plot([0, 1], [0, 1])
    # 绘制线段
    data = simulate(mu, x0, n)
    segments = cobweb(data)
    plt.plot(segments[0], segments[1])
```

我们选择不同的 `μ` 值来获得图 4.7 中的蛛网图：

```python
fig = plt.figure(figsize=(8, 8))
for i, mu in enumerate([2.5, 3.2, 3.5, 3.8]):
    plt.subplot(2, 2, i + 1)
    plot_cobweb(mu, 0.1, 100)
```

![逻辑斯蒂序列的四个蛛网图，μ 分别为 2.5、3.2、3.5 和 3.8。](img/fig4_7.jpg)

图 4.7 当 `μ = 2.5` 时，序列收敛到一个不动点；当 `μ = 3.2` 时，序列在两个值之间振荡。对于最后两个 `μ` 值，序列似乎在多个值之间振荡，甚至呈现随机性。

当 `0 < μ < 3` 时，序列收敛到 `f[μ]` 的两个不动点之一，即 `fμ = x` 的解。当 `3 < μ < 3.45` 时，序列在两个值之间振荡，然后似乎在多个值之间振荡或以非常随机的方式振荡。

`full` 函数可以构建一个常数向量，在本例中等于 `mu`：

```python
def simulate_range(L, x0=0.5, n=200, m=100):
    all_x = []
    all_y = []
    for mu in L:
        y = simulate(mu, x0, n, m=m)
        x = np.full(len(y), mu)
        all_x.append(x)
        all_y.append(y)
    return (np.array(all_x), np.array(all_y))
```

`scatter` 函数用于表示点云。选项 `s=1` 和 `edgecolor='none'` 可以减小点的大小，使它们重叠较少。以下代码可以得到图 4.8 中的分岔图：

![逻辑斯蒂序列在 μ 区间 [0,4] 内的累积点表示。当 μ 小于 1 时，点为零；然后直到 μ = 3 有一个累积点；从 μ 大于 3 开始有两个累积点，然后是四个，依此类推。](images/fig4_8.jpg)

图 4.8 逻辑斯蒂映射的分岔图，依赖于 `μ`。

```python
def plot_bif(points, xlim=(0, 4), ylim=(0, 1), **options):
    plt.figure(figsize=(8, 5))
    plt.title("Bifurcation diagram")
    plt.xlabel(r"$\mu$")
    plt.scatter(points[0], points[1], c=points[0], s=1,
                edgecolor='none', cmap='jet', **options)
    plt.xlim(xlim)
    plt.ylim(ylim)
```

测试：

```python
points = simulate_range(np.linspace(0, 4, 1000))
plot_bif(points, xlim=(0, 4))
```

当 `0 < μ < 1` 时，序列收敛到零不动点。当 `1 < μ < 3` 时，序列收敛到唯一的非零不动点。当 `$3 < \mu < 1 + \sqrt{6}$` 时，序列在两个不同的值之间振荡。当 `$1 + \sqrt{6} < \mu < 3.54409$` 时，序列在四个不同的值之间振荡。最后，序列在三个值之间振荡的最小 `μ` 值是 `$\mu = 1 + \sqrt{8}$`。

以下函数旨在作用于 `simulate_range` 函数的输出。我们选择也返回对应的 `μ` 值：

```python
def attr(points):
    data = points[1]
    x = data[:, :-1]
    y = data[:, 1:]
    c = points[0][:, :-1]
    return (x, y, c)
```

`attr` 返回的点根据 `μ` 值着色，这允许表示图 4.9 中的吸引子：

```python
data = simulate_range(np.linspace(3.5, 4, 10), x0=0.5, n=5000, m=100)
pts = attr(data)
c = np.linspace(0, 4, 100)
plt.figure(figsize=(8, 5))
plt.title("Plot of the attractor")
plt.xlabel("$x_n$")
plt.ylabel("$x_{n+1}$")
plt.xlim(0, 1); plt.ylim(0, 1)
plt.scatter(pts[0], pts[1], c=pts[2], s=2, edgecolor='none')
plt.colorbar()
```

![逻辑斯蒂映射吸引子的图形表示，x0 在水平轴上，不同 μ 值用不同颜色表示。吸引子看起来像抛物线。](img/fig4_9.jpg)

图 4.9 不同 `μ` 值下逻辑斯蒂映射的吸引子图。

对于给定的 `μ` 值，点正如预期，位于函数 `f[μ]` 的图像上。`μ` 值越大，吸引子（即极限点集）就越大。

这些点不会对齐在函数 `f[μ]` 的图像上。

## 解 4.3 曼德博集合

我们必须迭代递推关系，并每次检查条件 `|z[n]| ≤ 2` 是否满足：

```python
def mandelbrot(c, max=100):
    z = 0
    for i in range(max):
        z = z ** 2 + c
        if abs(z) > 2:
            return False
    return True
```



点 `c = 0` 显然属于曼德博集合，因为对所有 `n` 都有 `z[n] = 0`：

```
mandelbrot(0)
```

对于 `c = 1 + i`，则 `z[1] = 1 + i` 且 `z[2] = 1 + 3i`，其模大于 2，因此 `c` 不属于曼德博集合：

```
mandelbrot(1+1j)
```

第一步是生成网格；第二步是构建所需的表格：

```
def mandelbrot_set(N):
    # construct the grid
    lst = np.linspace(-2,2,N)
    x, y = np.meshgrid(lst,lst)
    c = x + 1j*y
    # define the result array with adapted type
    out = np.zeros_like(c, dtype=type(mandelbrot(0)))
    # fill the result array
    for i in range(N):
        for j in range(N):
            out[i,j] = mandelbrot(c[i,j])
    return out
```

这表示先前构建的数组以得到图 4.10：

```
plt.figure(figsize=(6,6))
plt.title("Mandelbrot set")
plt.xlabel(r"$\Re(c)$")
plt.ylabel(r"$\Im(c)$")
plt.imshow(mandelbrot_set(100), extent=[-2,2,-2,2])
```

![曼德博集合的像素化表示，使用两种颜色：一种表示点属于该集合，另一种表示不属于。](img/fig4_10.jpg)

图 4.10 曼德博集合近似的图形表示。

只需对 `mandelbrot` 函数进行轻微修改：

```
def mandelbrot(c,max=100):
    z = 0
    for i in range(1,max+1):
        z = z**2+c
        if abs(z)>2:
            return np.log(i)
    return np.log(max)
```

即可绘制相同内容：

```
plt.figure(figsize=(6,6))
plt.title("Mandelbrot set with number of iterations")
plt.xlabel(r"$\Re(c)$")
plt.ylabel(r"$\Im(c)$")
plt.imshow(mandelbrot_set(200), extent=[-2,2,-2,2])
```

其思想是同时迭代对应于网格的整个数组，除了那些已经发散的值：

```
def mandelbrot_plot(N, max=1000):
    # construct the grid
    lst = np.linspace(-2,2,N)
    x, y = np.meshgrid(lst,lst)
    c = x + 1j*y
    # output array
    out = np.zeros_like(c, dtype=float)
    # current iteration
    z = np.zeros_like(c, dtype=complex)
    # Boolean array of the z that have not diverged
    cond = np.abs(z) <= 2
    # iterations
    for i in range(1,max+1):
        # iteration on the z that have not diverged
        z[cond] = z[cond]**2 + c[cond]
        # update the condition
        cond[cond] = np.abs(z[cond]) <= 2
        # add the logarithm for the z that diverged at this
        # iteration
        div = np.logical_and(~cond,out==0)
        out[div] = np.log(i)
    # add the logarithm for the remaining z
    out[cond] = np.log(max)

    # plot
    plt.figure(figsize=(6,6))
    plt.title("Mandelbrot set with the number of iterations")
    plt.xlabel(r"$\Re(c)$")
    plt.ylabel(r"$\Im(c)$")
    plt.imshow(out, extent=[-2,2,-2,2])
```

图 4.5 表示了该函数在 `N=1000` 时的评估结果。

## 解答 4.4 高级图形 (!)

`streamplot` 函数允许绘制流线，如图 4.11 所示：

![范德波尔振荡器在 μ = -1, 0, 1 和 5 时的四种流线表示。](img/fig4_11.jpg)

图 4.11 范德波尔振荡器的流线。

```
fig = plt.figure(figsize=(8,8))
fig.suptitle("Streamlines for the Van der Pol oscillator")
# discretization in space
l = np.linspace(-3,3,100)
X, Y = np.meshgrid(l,l)
for i,mu in enumerate([-1,0,1,5]):
    sub = fig.add_subplot(2,2,i+1)
    sub.set_title(f"$\\mu = {mu}$")
    # definition of the vector field
    U   = Y
    V   = -X + mu*(1-X**2)*Y
    # definition of the color
    C   = np.sqrt(U**2+V**2) # color

    # streamlines
    plt.streamplot(X, Y, U, V, color=C)
    sub.set_xlim([-3,3])
    sub.set_ylim([-3,3])
    sub.set_aspect('equal')
fig.tight_layout()
fig.subplots_adjust(top=0.91)
```

需要初始化一个 3d 图形，然后使用带有三个参数的 `plot` 函数来得到图 4.12：

![参数曲线在盒子 [-4,4]x[-4,4]x[-2,2] 内的 3d 图形表示。](images/fig4_12.jpg)

图 4.12 三维空间中参数曲线的绘图。

```
fig = plt.figure(figsize=(6,5.5))
# initialization of a 3d plot
ax = fig.add_subplot(111, projection='3d')
ax.set_title("Parametric curve", y=1.02)
ax.set_xlabel("$x$")
ax.set_ylabel("$y$")
ax.set_zlabel("$z$")

# discretization of the parameter
t   = np.linspace(-2, 2, 200, endpoint=True)
# definition of the points corresponding to the curve
r   = t**2 + 1
x   = r*np.sin(2*np.pi*t)
y   = r*np.cos(2*np.pi*t)
z   = t

# plot the parametric curve
ax.plot(x, y, z)
```

函数 `plot_surface` 允许在三维中表示二元函数，如图 4.13 所示：

![函数 f(x,y) 在盒子 [-4,4]x[-4,4]x[-1,1] 内的 3d 图形表示。](images/fig4_13.jpg)

图 4.13 二元函数的三维表示。

```
fig = plt.figure(figsize=(7,5.8))
# initialization of a 3d plot
ax = fig.add_subplot(111, projection='3d')
ax.set_title("Plot of the function $f(x,y)$", y=1.02)
ax.set_xlabel("$x$")
ax.set_ylabel("$y$")
# construction of the coordiantes
xy = np.linspace(-5, 5, 100, endpoint=True)
X, Y = np.meshgrid(xy,xy)
# construction of the function
R = np.sqrt(X**2 + Y**2)
Z = np.sin(R)
# plot the surface with data between -1 and 1
surf = ax.plot_surface(X, Y, Z, vmin=-1, vmax=1,
                       cmap="coolwarm")
# range of vertical axis between -1 and 1
ax.set_zlim(-1, 1)
# legend bar
fig.colorbar(surf)
```

要表示参数曲面，必须首先定义参数空间，然后对其进行三角剖分，最后定义曲面本身，以生成图 4.14：

![莫比乌斯带在盒子 [-3,3]x[-3,3]x[-2,2] 内的 3d 图形表示。](images/fig4_14.jpg)

图 4.14 莫比乌斯带作为参数曲面的表示。

```
# import triangulation module
import matplotlib.tri as mtri

fig = plt.figure(figsize=(6.5,6))
ax = fig.add_subplot(111, projection='3d')
ax.set_title("Parametric surface: the Mbius strip", y=1.02)
ax.set_xlabel("$x$")
ax.set_ylabel("$y$")
ax.set_zlabel("$z$")
# meshing of the parameters
u = np.linspace(0, 2*np.pi, 50, endpoint=True)
v = np.linspace(-1, 1, 10, endpoint=True)
u, v = np.meshgrid(u, v)
u, v = u.flatten(), v.flatten()

# definition of the Mbius strip
x   = (3 + v*np.cos(u/2))*np.cos(u)
y   = (3 + v*np.cos(u/2))*np.sin(u)
z   = v*np.sin(u/2)
# triangulation of the parameters space
tri = mtri.Triangulation(u, v)

# plot the strip and adjust the axes
ax.plot_trisurf(x, y, z, triangles=tri.triangles,
                cmap="viridis")
ax.set_xlim(-3.2,3.2)
ax.set_ylim(-3.2,3.2)
ax.set_zlim(-2,2)
```

# 第 5 章 积分

DOI: [10.1201/9781003565451-5](https://doi.org/10.1201/9781003565451-5)

目标是获得以下类型定积分的近似值：

$$\begin{array}{l} {J = \int_{a}^{b}f(x)\ dx} \end{array}$$

其中函数 `f : [a, b] → ℝ` 过于复杂，无法*先验地*通过手工确定 `J` 的值。将介绍确定性和概率近似方法，以获得 `J` 的近似值 `~J`。

## 涵盖的概念

*   经典方法（矩形法、梯形法和辛普森法）

*   蒙特卡洛方法

*   收敛速度

*   统计学

## 练习

## 练习 5.1 矩形法

矩形法基于黎曼意义下的积分定义。第一步是将区间 `[a,b]` 分割成 `N` 个大小相同的区间 `[x[n], x[n+1]]`，即 `δ = (b - a) / N`，*也就是说*，`x[n] = a + nδ`，其中 `n ∈ {0, 1, …, N−1}`。第二步是假设函数 `f` 在每个区间 `[x[n], x[n+1]]` 上是常数，从而进行近似：



## 矩形法

$$\begin{array}{l} {J_{n} = \int_{x_{n}}^{x_{n + 1}}f(x)\ dx \approx \delta f({\overset{\sim}{x}}_{n}),} \end{array}$$

其中 `${\overset{\sim}{x}}_{n}$` 是在区间 `[x[n], x[n+1]]` 中选择的某个值。`${\overset{\sim}{x}}_{n}$` 的选择可以通过 `${\overset{\sim}{x}}_{n} = x_{n} + \alpha\delta$` 来完成，其中 `α ∈ [0, 1]`。最后，`J` 的近似值由 `J[n]` 的近似值之和给出：

$$\begin{array}{l} {\overset{\sim}{J} = \sum\limits_{n = 0}^{N - 1}\delta f({\overset{\sim}{x}}_{n})\ .} \end{array}$$

假设 `f ∈ C¹([a, b])`，则可以证明矩形法收敛，且其收敛速度为一阶。一个数值方法是 `k` 阶的，如果数值近似与精确结果之间的误差为 `N^(-k)` 阶。

*   **a.** 选择一个连续函数 `f : [a, b] → ℝ` 并定义相应的 Python 函数 `f(x)`。为了测试代码，明智的做法是选择一个积分可以很容易手动计算的函数 `f`。

    *提示：Python 中 `math` 模块提供的基本数学函数列表可在以下地址找到：* [`docs.python.org/3/library/math.html`](https://docs.python.org/3/library/math.html)。*注意 NumPy 也定义了数学函数，请参阅以下地址的文档：* [`numpy.org/doc/stable/reference/routines.math.html`](https://numpy.org/doc/stable/reference/routines.math.html)。

*   **b.** 编写一个函数 `rectangles(f,a,b,N)`，该函数通过矩形法返回积分 `J` 的近似值，例如，选择 `${\overset{\sim}{x}}_{n} = x_{n}$`，即区间 `[x[n], x[n+1]]` 的左端点。

    *提示：不必存储所有 `J[n]` 的近似值，但可以为每个 `J[n]` 的近似值递增一个变量。*

*   **c.** 修改前面的函数，使其接受一个可选参数 `alpha`，用于确定参数 `α ∈ [0, 1]` 的选择。

*   **d.** 编写一个函数 `plot_rectangles(f,a,b,N,alpha=0.5)`，以图形方式表示矩形法的近似。

*   **e.** 经验性地确定矩形法的收敛速度与 `N` 的关系。

*   **f.** 分析性地确定矩形法的收敛性。对 `f` 有哪些必要的假设？

    *提示：使用中值定理。*

## 练习 5.2 梯形法

梯形法基于每个区间 `[x[n], x[n+1]]` 上的线性近似，更具体地说：

$$\begin{array}{l} {J_{n} = \int_{x_{n}}^{x_{n + 1}}f(x)\ dx \approx \delta\frac{f(x_{n}) + f(x_{n + 1})}{2}\ .} \end{array}$$

*   **a.** 编写一个 Python 函数 `trapezes(f,a,b,N)`，该函数通过梯形法返回积分 `J` 的近似值。对不同的函数 `f` 测试函数 `trapezes(f,a,b,N)`。

*   **b.** 你实现的函数 `trapezes(f,a,b,N)` 在 `f` 的求值次数方面是否最优？与所需求值次数相比，函数 `trapezes(f,a,b,N)` 的最优实现应执行 `N + 1` 次 `f` 的求值。

*   **c.** 经验性地确定梯形法的收敛速度与 `N` 的关系。

*   **d.** ! 分析性地确定梯形法的收敛性。对 `f` 有哪些必要的假设？

## 练习 5.3 蒙特卡洛方法

蒙特卡洛方法（以赌场命名，而非人名）是一种近似积分值的概率方法。基本思想是积分 `J` 可以看作是区间 `[a,b]` 上均匀随机变量 `X` 的期望：

$$\begin{array}{l} {J = \int_{a}^{b}f(x)\ dx = (b - a)\mathbb{E}(f(X))\ .} \end{array}$$

根据大数定律，这个期望可以用经验均值来近似：

$$\begin{array}{l} {\overset{\sim}{J} = \frac{b - a}{N}\sum\limits_{i = 0}^{N - 1}f(x_{i})\ ,} \end{array}$$

其中 `x[i]` 是在区间 `[a,b]` 内以均匀概率分布随机抽取的。

*   **a.** 编写一个函数 `montecarlo(f,a,b,N)`，该函数通过蒙特卡洛方法确定 `J` 的近似值 `${\overset{\sim}{J}}$`。

    *提示：要生成随机数向量，NumPy 的 `random` 子模块可能很有用，请参阅以下地址的文档：* [`numpy.org/doc/stable/reference/random/`](https://numpy.org/doc/stable/reference/random/)。

*   **b.** 修改前面的函数，使其除了返回均值 `${\overset{\sim}{J}}$` 外，还返回经验方差：

    $$\begin{array}{l} {\overset{\sim}{V} = \frac{(b - a)^{2}}{N}\sum\limits_{i = 0}^{N - 1}\left( f(x_{i}) - \frac{\overset{\sim}{J}}{b - a} \right)^{2}\ .} \end{array}$$

*   **c.** 通过为每个 `N` 值对 `k` 次执行进行统计，经验性地研究蒙特卡洛方法的收敛性与 `N` 的关系。更准确地说，这包括通过蒙特卡洛方法对 `${\overset{\sim}{J}}$` 进行 `k` 次评估，并计算所获得的 `k` 个结果的均值和方差。

*   **d.** 分析性地确定蒙特卡洛方法的收敛性。对 `f` 有哪些必要的假设？

    *提示：使用中心极限定理。*

## 练习 5.4 辛普森法 (!)

辛普森法通过在每个区间 `[x[n], x[n+1]]` 上用一个 2 次多项式来近似函数 `f`。最自然的选择是通过点 `(*x*[*n*], *f*(*x*[*n*]))`、`$(\frac{x_{n} + x_{n + 1}}{2},f(\frac{x_{n} + x_{n + 1}}{2}))$` 和 `(*x*[*n* + 1], *f*(*x*[*n* + 1]))` 的 2 次多项式 `*p*[*n*]`。

*   **a.** 确定多项式 `*p*[*n*]` 的显式形式。

    *提示：多项式* `$L(x) = \frac{(x - c)(x - b)}{(a - c)(a - b)}$` *在* *x* = *a* *处取值 1，在* *x* = *b* *和* *x* = *c* *处取值 0。* *对三个这样的多项式进行线性组合。*

*   **b.** 计算由 `*J*[*n*] ≈ ∫[*x*[*n*]]^(*x*[*n* + 1])*p**n* *d**x*` 给出的近似值。

    *提示：可以手动计算此积分，也可以使用 SymPy 模块完成，请参阅以下地址的文档：* [`docs.sympy.org/latest/modules/integrals/integrals.html`](https://docs.sympy.org/latest/modules/integrals/integrals.html)。

*   **c.** 手动简化 `J[n]` 近似值的和 `${\overset{\sim}{J}}$`。

    *答案：结果为：*

    $$\begin{array}{l} {\overset{\sim}{J} = \frac{\delta}{3}\left\lbrack \frac{f(b) - f(a)}{2} + \sum\limits_{n = 0}^{N - 1}\left( f(x_{n}) + 2f\left( \frac{x_{n} + x_{n + 1}}{2} \right) \right) \right\rbrack\ .} \end{array}$$

*   **d.** 编写一个函数 `simpson(f,a,b,N)`，用辛普森法近似 `J`。

*   **e.** 对于一个光滑函数和函数 `$f(x) = \sqrt{1 - x^{2}}$` 在 `[0,1]` 上（其积分为 `$\frac{\pi}{4}$`），比较矩形法、梯形法和辛普森法的精度，即收敛速度与 `N` 的关系。

*   **f.** 如果尚未完成，提出使用 NumPy 索引的辛普森法并行实现。

## 练习 5.5 使用 SciPy 积分 (!!)

上述及其他积分方法在 SciPy 的 `integrate` 模块中定义。该模块特别允许处理更复杂的情况：奇异、广义或多维积分。

*   **a.** 定义一个函数 `E(n,x)`，数值计算以下积分：

    $$\begin{array}{l} {E_{n}(x) = \int_{1}^{\infty}\frac{e^{- xt}}{t^{n}}dt\ .} \end{array}$$

    *提示：阅读 SciPy* `integrate` *子模块的文档，地址如下：* [`docs.scipy.org/doc/scipy/tutorial/integrate.html`](https://docs.scipy.org/doc/scipy/tutorial/integrate.html)。

*   **b.** 确定以下二重积分的近似值：

    $$\begin{array}{l} {I = \int_{0}^{\pi}\left( \int_{0}^{y}x\sin(xy)\ dx \right)dy\ .} \end{array}$$

## 解答

## 解答 5.1 矩形法



# 矩形法则与梯形法则

我们选择一个在区间 [0,1] 上积分为 2 的函数：

```python
import numpy as np
def f(x):
    return 3*x**2 + 2*x - 1 + np.sin(2*np.pi*x) + np.exp(-x)*np.e/(np.e-1)
Jexact = 2
```

求和是通过迭代计算的：

```python
def rectangles(f,a,b,N):
    delta = (b-a)/N
    J = 0
    for i in range(N):
        x = a + delta*i
        J += f(x)*delta
    return J
```

我们得到了预期的结果：

```python
rectangles(f,0,1,100)
```

这只需要对前面的函数进行微小的修改：

```python
def rectangles(f,a,b,N,alpha=0.5):
    delta = (b-a)/N
    J = 0
    for i in range(N):
        x = a + delta*(i+alpha)
        J += f(x)*delta
    return J
```

我们得到了预期的结果：

```python
rectangles(f,0,1,100,alpha=0.5)
```

使用 NumPy 来计算点是很方便的：

```python
import matplotlib.pyplot as plt
def plot_rectangles(f,a,b,N,alpha=0.5):
    plt.figure(figsize=(8,5))
    plt.title(f"Rectangle rule for $\\alpha = {alpha}$ and $N = {N}$")
    # vectorize f
    f = np.vectorize(f)
    # plot the function f
    delta = (b-a)/N
    x = np.linspace(a+alpha*delta, b+alpha*delta, N, endpoint=False)
    y = f(x)
    plt.plot(x,y,"bo-")
    # plot the boxes
    bx = np.linspace(a, b, N+1, endpoint=True)
    for i in range(N):
        # abscissa and ordinate of rectangles
        x_rect = [bx[i], bx[i], bx[i+1], bx[i+1], bx[i]]
        y_rect = [0, y[i], y[i], 0, 0]
        plt.plot(x_rect, y_rect,"r")
```

以下命令允许你测试并获得 图 5.1：

```python
plot_rectangles(f,0,1,10,alpha=0.2)
```

![函数 f 在区间 [0,1] 上的图形表示，每个点 (x̃ₙ, f(x̃ₙ)) 处有一个点，并且有宽度 Δ = 0.1 的矩形通过这些点。](images/fig5_1.jpg)

图 5.1 矩形法则的图形表示，矩形的高度取自每个区间的五分之一处。

为了确定收敛速度，我们计算精确积分值与通过 *N* 个细分找到的值之间的误差 $E_{N} = |\overset{\sim}{J} - J|$。然后，我们绘制 *N*^(*k*)*E*[*N*] 作为 *N* 的函数，并找到使图形渐近常数的 *k*：

```python
# list of values of N
list_N = np.arange(10,1000)
# apply the function on each element of the list
data = np.vectorize(lambda N: rectangles(f,0,1,N,alpha=0))(list_N)
plt.figure(figsize=(8,5))
plt.title("Convergence of order one of the rectangle rule")
plt.xlabel("$N$")
plt.ylabel(r"$N \times E_N$")
plt.ylim(0,3)
plt.plot(list_N, np.abs(data-Jexact)*list_N)
```

图 5.2 允许得出结论：该方法的误差至少在 *α* = 0 的这个例子中是 *E*[*N*] ∝ *N*^(−1)。

![矩形法则在 N 小于 1000 时的收敛图：函数 N × Eₙ 类似于一个常数函数。](img/fig5_2.jpg)

图 5.2 误差 $E_{N} = |\overset{\sim}{J} - J|$ 乘以 *N* 作为 *N* 的函数，允许得出结论：当 *α* = 0 时，矩形法则是一阶的。

另一种更标准的方法是绘制 *E*[*N*] 作为 *N* 的函数，并使用对数坐标：

```python
plt.figure(figsize=(8,5))
plt.title("Order of convergence of the rectangle rule")
plt.xlabel("$N$")
for alpha in (0,0.7,0.5):
    data = np.vectorize(lambda N: rectangles(f,0,1,N,alpha=alpha))(list_N)
    plt.loglog(list_N, np.abs(data-Jexact), label=f"$E_N$ for $\\alpha={alpha}$")
for i in (1,2):
    plt.loglog(list_N, 1/list_N**i, label=f"$N^{{-{i}}}$")
plt.legend()
```

在 图 5.3 的表示中，经验直线的斜率对应于方法的收敛阶。此外，函数 *N*^(−1) 和 *N*^(−2) 也被表示出来，这使得可以比较斜率并推断出矩形法则通常是一阶的，除了 *α* = 0.5 时是二阶的。*α* = 0.5 的情况称为中点法则。也可以执行线性回归以获得斜率的精确值。

![在对数坐标下，矩形法则在 α = 0, 0.5, 0.7 时的收敛图。误差 Eₙ 在 α = 0, 0.7 时表现得像直线 N⁻¹，但在 α = 0.5 时表现得像直线 N⁻²。](img/fig5_3.jpg)

图 5.3 误差 *E*[*N*] 作为 *N* 的函数，在对数坐标下，对应于不同的 *α* 值。因此，矩形法则通常是一阶的，但在 *α* = 0.5 时是二阶的。

对于每个 *n* 和 *x* ∈ [*x*[*n*], *x*[*n* + 1]] 的值，根据中值定理，存在 *c*[*n*] 使得：

$$\begin{array}{l} {f(x) - f({\overset{\sim}{x}}_{n}) = (x - {\overset{\sim}{x}}_{n})f^{\prime}(c_{n})\ .} \end{array}$$

如果 *f*^′ 在 *[a,b]* 上连续，那么：

$$\begin{array}{l} {\sup\limits_{x \in \lbrack a,b\rbrack}|f^{\prime}(x)| \leq M\ ,} \end{array}$$

因此：

$$\begin{array}{l} {|f(x) - f({\overset{\sim}{x}}_{n})| \leq M|x - {\overset{\sim}{x}}_{n}| \leq M\delta \leq \frac{M(b - a)}{N}\ .} \end{array}$$

因此：

$$\begin{array}{ll} E_{N} & {= \left| \overset{\sim}{J} - J \right| = \left| \sum\limits_{n = 0}^{N - 1}\left( \int_{x_{n}}^{x_{n + 1}}f(x)\ dx - \delta f({\overset{\sim}{x}}_{n}) \right) \right|} \\ & {\leq \sum\limits_{n = 0}^{N - 1}\left| \int_{x_{n}}^{x_{n + 1}}\left( f(x) - f({\overset{\sim}{x}}_{n}) \right)\ dx \right| \leq \sum\limits_{n = 0}^{N - 1}\int_{x_{n}}^{x_{n + 1}}|f(x) - f({\overset{\sim}{x}}_{n})|\ dx} \\ & {\leq \sum\limits_{n = 0}^{N - 1}\int_{x_{n}}^{x_{n + 1}}\frac{M(b - a)}{N}\ dx \leq \frac{M(b - a)^{2}}{N}\ .} \end{array}$$

因此，如果 *f* ∈ *C*¹([*a*, *b*])，那么矩形法则收敛且是一阶的。

## 解 5.2 梯形法则

与矩形法则类似：

```python
def trapezes(f,a,b,N):
    delta = (b-a)/N
    J = 0
    for i in range(N):
        x = a + delta*i
        J += delta*(f(x)+f(x+delta))/2
    return J
```

这给出：

```python
trapezes(f,0,1,100)
```

对于 *J*[*n*] 的计算，需要计算 *f*(*x*[*n*]) 和 *f*(*x*[*n* + 1])，但对于 *J*[*n* + 1]，可以重用 *f*(*x*[*n* + 1]) 的计算。将所有 *J*[*n*] 求和，我们得到：

$$\begin{array}{l} {\overset{\sim}{J} = \sum\limits_{n = 0}^{N - 1}J_{n} = \frac{\delta}{2}\sum\limits_{n = 0}^{N - 1}(f(x_{n}) + f(x_{n + 1})) = \delta\left( \frac{f(x_{0})}{2} + \sum\limits_{n = 1}^{N - 1}f(x_{n}) + \frac{f(x_{N})}{2} \right)} \end{array}$$

因此，以下函数只执行所需的 *N* + 1 次 *f* 的计算，而不是像前面的版本那样执行 2*N* 次：

```python
def trapezes2(f,a,b,N):
    delta = (b-a)/N
    J = delta*(f(a)+f(b))/2
    for i in range(1,N):
        x = a + delta*i
        J += delta*f(x)
    return J
```

结果是相同的：

```python
trapezes(f,0,1,100) - trapezes2(f,0,1,100)
```

这归因于舍入误差。

与矩形法则类似：

```python
# list of values of N
list_N = np.arange(10,1000)
# apply the function on each element of the list
data = np.vectorize(lambda N: trapezes2(f,0,1,N))(list_N)
plt.figure(figsize=(8,5))
plt.title("Second-order convergence of the trapezoidal rule")
plt.xlabel("$N$")
plt.ylabel(r"$N² \times E_N$")
plt.ylim(0,1)
plt.plot(list_N, np.abs(data-Jexact)*list_N**2)
```

或者在对数坐标下：

```python
plt.figure(figsize=(8,5))
plt.title("Order of convergence of the trapezoidal rule")
plt.xlabel("$N$")
plt.loglog(list_N, np.abs(data-Jexact), label="$E_N$")
plt.loglog(list_N, 1/list_N**2, label="$N^{-2}$")
plt.legend()
```

图 5.4 和 5.5 表明梯形法则的收敛速度是二阶的：*E*[*N*] ∝ *N*^(−2)。



![梯形法则在 N 小于 1000 时的收敛图：函数 N 的平方乘以 E 下标 N 近似为常数函数。](img/fig5_4.jpg)

图 5.4 梯形法则的误差 $E_{N} = |\overset{\sim}{J} - J|$ 乘以 *N*² 随 *N* 变化的函数：该方法为二阶方法。

![梯形法则在对数尺度下的收敛图：误差 E 下标 N 的行为类似于直线 N 的负二次方。](img/fig5_5.jpg)

图 5.5 梯形法则的误差 *E*[*N*] 与函数 *N*^(−2) 的比较：梯形法则确实是二阶的。

在区间 [*x*[*n*], *x*[*n* + 1]] 上逼近 *f* 的线性函数为：

$$\begin{array}{l} {L_{n}(x) = \frac{x - x_{n}}{\delta}f(x_{n + 1}) + \frac{x_{n + 1} - x}{\delta}f(x_{n})\ ,} \end{array}$$

因此：

$$\begin{array}{l} {J_{n} = \int_{x_{n}}^{x_{n + 1}}L_{n}(x)\ dx = \frac{f(x_{n}) + f(x_{n + 1})}{2}\ .} \end{array}$$

根据拉格朗日逼近定理，对于 *x* ∈ [*x*[*n*], *x*[*n* + 1]]：

$$\begin{array}{l} {\left| f(x) - L_{n}(x) \right| \leq \frac{(x - x_{n})(x_{n + 1} - x)}{2}M^{\prime}\ ,} \end{array}$$

其中

$$\begin{array}{l} {M^{\prime} = \sup\limits_{x \in \lbrack a,b\rbrack}|f^{\prime\prime}(x)|\ .} \end{array}$$

因此：

$$\begin{array}{ll} E_{N} & {= \left| \int_{a}^{b}f(x)\ dx - \sum\limits_{n = 0}^{N - 1}J_{n} \right| \leq \sum\limits_{n = 0}^{N - 1}\int_{x_{n}}^{x_{n + 1}}|f(x) - L_{n}(x)|\ dx} \\ & {\leq \frac{M^{\prime}}{2}\sum\limits_{n = 0}^{N - 1}\int_{x_{n}}^{x_{n + 1}}(x - x_{n})(x_{n + 1} - x) \leq \frac{NM^{\prime}\delta^{3}}{12} \leq \frac{M^{\prime}(b - a)^{3}}{12N^{2}}\ ,} \end{array}$$

因此，如果 *f* ∈ *C*²([*a*, *b*])，梯形法则是二阶的：*E*[*N*] ∝ *N*^(−2)。

## 解 5.3 蒙特卡洛方法

我们使用 NumPy 生成 *N* 个随机值并计算平均值：

```python
def montecarlo(f,a,b,N):
    # 在[a,b]中抽取 N 个值
    x = a + (b-a)⁎np.random.random(N)
    y = np.vectorize(f)(x)
    # 平均值
    mean = (b-a)⁎np.mean(y)
    return mean
```

测试：

```python
montecarlo(f,0,1,10⁎⁎4)
```

通过修改前面的函数：

```python
def montecarlo(f,a,b,N):
    # 在[a,b]中抽取 N 个值
    x = a + (b-a)⁎np.random.random(N)
    y = np.vectorize(f)(x)
    # 平均值
    mean = (b-a)⁎np.mean(y)
    # 方差
    var = (b-a)⁎⁎2⁎np.var(y)
    return (mean,var)
```

测试：

```python
montecarlo(f,0,1,10⁎⁎4)
```

首先，我们定义一个函数，该函数允许我们对 `montecarlo(f,a,b,N)` 的 *k* 次评估进行统计，返回找到的 $\overset{\sim}{J}$ 值的平均值以及方差：

```python
def stats(f,a,b,N,k):
    # 蒙特卡洛结果的列表
    lst = np.zeros(k)
    for i in range(k):
        lst[i],_ = montecarlo(f,0,1,N)
    return np.array([np.mean(lst), np.var(lst)])
```

使用此函数，可以确定 $\overset{\sim}{J}$ 的平均值和方差在 *k* 次运行中随 *N* 变化的收敛速度：

```python
Nmax = 1000; k = 100
# N 值的列表
N = np.arange(1,Nmax)
# 平均值和方差的数组
mean = np.zeros(len(N))
var = np.zeros(len(N))
for i in range(len(N)):
    mean[i],var[i] = stats(f,0,1,N[i],k)
# 图
plt.figure(figsize=(8,5))
plt.title(f"蒙特卡洛方法在$k =
 ↪  {k}$次评估下的收敛性")
plt.plot(3⁎N⁎⁎(1/2)⁎np.abs(mean-Jexact),
 ↪  label=r"$3N^{1/2}\,|\mathrm{\mathbb{E}}(\tilde{J})-J|$")
plt.plot(N⁎var, label=r"$N\,\mathrm{Var}(\tilde{J})$")
plt.xlabel("$N$")
plt.ylim(0,1)
plt.legend()
```

图 5.6 表明 $\overset{\sim}{J}$ 的平均值收敛到 *J*，其收敛速度为 $|\mathbb{E}(\overset{\sim}{J}) - J| \propto N^{- 1/2}$，方差收敛速度为 ${Var}(\overset{\sim}{J}) \propto N^{- 1}$。

![蒙特卡洛方法在 N 小于 1000 时的收敛图：积分期望值与精确值之差乘以 N 的二分之一次方在 0.2 附近快速振荡，方差乘以 N 在 0.6 附近以相同方式振荡。](img/fig5_6.jpg)

图 5.6 表示 $\overset{\sim}{J}$ 的平均值收敛到精确值 *J* 以及 $\overset{\sim}{J}$ 的方差在蒙特卡洛方法的 *k* = 100 次运行中的情况。

前面的实现实际上并不十分巧妙，因为对于 1 到 *N*[*m**a**x*] 之间的每个 *N* 值，都会生成新的随机数并在其上评估函数。另一种方法是生成 *N*[*m**a**x*] × *k* 个随机值，在其上评估 *f*，然后仅考虑其中的 *N* 个来计算对 *N* 的依赖性。显然，这种方法下不同 *N* 值的实现不再独立。此外，最好计算误差 $E_{N} = |\overset{\sim}{J} - J|$ 在 *k* 次评估上的平均值，而不是 $\overset{\sim}{J}$ 的平均值与精确值 *J* 的偏差。以下函数返回 *k* 次评估的平均值 $\mathbb{E}(\overset{\sim}{J})$、方差 ${Var}(\overset{\sim}{J})$ 和平均误差 𝔼(*E*[*N*])：

```python
def allstats(f,a,b,Nmax,k):
    fv = np.vectorize(f)
    # 定义一个大小为 Nmax x nb 的数组，其中包含 v 在[a,b]中的 f(v)
    x = fv(a + (b-a)⁎np.random.random((Nmax, k)))
    # 计算每列的累积和除以 1/N
    y = 1/np.arange(1, Nmax+1)[:, None] ⁎ np.cumsum(x,
     ↪  axis=0)
    # 计算每列的平均值
    mean = (b-a)⁎np.mean(y, axis=1)
    # 计算每列的方差
    var = (b-a)⁎⁎2⁎np.var(y, axis=1)
    # 计算每列的平均误差
    error = np.mean(np.abs((b-a)⁎y-Jexact), axis=1)
    return (mean,var,error)
```

这允许对更多实现进行统计，如图 5.7 或 5.8 所示，并确保先前找到的收敛速度是正确的：

```python
Nmax = 10⁎⁎5; k = 100;
# N 值
N = np.arange(1,Nmax+1)
# 相关的平均值、方差和误差
mean,var,error = allstats(f,0,1,Nmax,k)
# 图
plt.figure(figsize=(8,5))
plt.title(f"蒙特卡洛方法在$k =
 ↪  {k}$次评估下的收敛性")
plt.plot(N⁎⁎(1/2)⁎error,
 ↪  label=r"$N^{1/2}\,\mathrm{\mathbb{E}}(E_N)$")
plt.plot(var⁎N, label=r"$N\,\mathrm{Var}(\tilde{J})$")
plt.xlabel("$N$")
plt.ticklabel_format(style='sci', axis='x', scilimits=(0,0))
plt.ylim(0,1)
plt.legend()
```

![100 次实现的统计图：期望值和方差看起来像在 0.6 值附近的随机游走。](img/fig5_7.jpg)

图 5.7 误差 $E_{N} = |\overset{\sim}{J} - J|$ 的平均值和 $\overset{\sim}{J}$ 的方差随 *N* 变化的 100 次实现的统计。很明显，误差平均值的收敛速度为 *N*^(−1/2)，方差的收敛速度为 *N*^(−1)。

![蒙特卡洛方法在 N 小于 10 的 5 次方时的对数尺度收敛图：期望值遵循直线 N 的负二分之一次方，而方差遵循直线 N 的负一次方，两者都有一些轻微的随机振荡。](img/fig5_8.jpg)

图 5.8 在对数尺度下，平均误差 *E*[*N*] 和 $\overset{\sim}{J}$ 的方差的收敛阶数更加明显。

或在对数尺度下：

```python
plt.figure(figsize=(8,5))
plt.title(f"蒙特卡洛方法在$k={k}$次评估下的收敛阶数")
plt.xlabel("$N$")
plt.loglog(N, error, label="$\mathrm{\mathbb{E}}(E_N)$")
plt.loglog(N, var, label=r"$\mathrm{Var}(\tilde{J})$")
plt.loglog(N, 1/N⁎⁎(1/2), label="$N^{-1/2}$")
plt.loglog(N, 1/N, label="$N^{-1}$")
plt.legend()
```



# 第五章：数值积分

## 解答 5.4：辛普森法则

根据中心极限定理，如果 `Y[i]` 是一个期望为 `μ`、方差为 `σ²` 的独立随机变量序列，那么随机变量：

$$\begin{array}{l} {S_{N} = \frac{1}{N}\sum\limits_{i = 0}^{N - 1}Y_{i}\ ,} \end{array}$$

的期望为 `μ`，方差为：

$$\begin{array}{l} {{Var}(S_{N}) = \frac{\sigma^{2}}{N}\ .} \end{array}$$

取 `Y[i] = f(X[i])`，其中 `X[i]` 是在 `[a,b]` 上均匀分布的独立随机变量序列，那么 `Y[i]` 的期望就是 `f` 的均值，因此 `S[N]` 的期望由下式给出：

$$\begin{array}{l} {\mathbb{E}(S_{N}) = \frac{1}{b - a}\int_{a}^{b}f(x)\ dx\ .} \end{array}$$

`Y[i]` 的方差也是 `f` 的方差，即 `σ² = Var(f(X))`，因此 `S[N]` 的方差为：

$$\begin{array}{l} {{Var}(S_{N}) = \frac{{Var}(f(X))}{N}\ .} \end{array}$$

因此，这表明 $\overset{\sim}{J}$ 以 `N^(-1/2)` 的速度收敛到 `J`，因为方差与 `N^(-1)` 成正比。

请注意，要建立这个结果，不需要对 `f` 施加任何正则性条件，可积性就足够了。

在实践中，`f` 的方差可以通过经验方差来估计。

**备注：** 尽管在一维情况下用处不大，但蒙特卡洛方法在计算高维积分时极其高效，因为该方法的收敛速度与维度无关。

根据提示，注意到 $m_{n} = \frac{x_{n} + x_{n + 1}}{2}$，则：

$$\begin{array}{ll} {p_{n}(x) = \frac{(x - m_{n})(x - x_{n + 1})}{(x_{n} - m_{n})(x_{n} - x_{n + 1})}f(x_{n}) +} & {\frac{(x - x_{n})(x - x_{n + 1})}{(m_{n} - x_{n})(m_{n} - x_{n + 1})}f(m_{n})} \\ & {\ \ + \frac{(x - x_{n})(x - m_{n})}{(x_{n + 1} - x_{n})(x_{n + 1} - m_{n})}f(x_{n + 1})\ .} \end{array}$$

手动积分 `p[n]`，我们得到：

$$\begin{array}{ll} J_{n} & {\approx \int_{x_{n}}^{x_{n + 1}}p_{n}(x)\ dx} \\ & {\approx \frac{x_{n + 1} - x_{n}}{6}f(x_{n}) + \frac{2(x_{n + 1} - x_{n})}{3}f(m_{n}) + \frac{x_{n + 1} - x_{n}}{6}f(x_{n + 1})} \\ & {\approx \frac{\delta}{6}\left( f(x_{n}) + 4f(m_{n}) + f(x_{n + 1}) \right)\ .} \end{array}$$

也可以使用 SymPy 自动完成：

```python
import sympy as sp
sp.init_printing()
# define the symbols
func = sp.Function("f")
x = sp.Symbol("x")
xn = sp.Symbol("x_{n}")
xp = sp.Symbol("x_{n+1}")
m = (xn+xp)/2
# define the polynomial
pn = (x-m)*(x-xp)/(xn-m)/(xn-xp)*func(xn) +
     (x-xn)*(x-xp)/(m-xn)/(m-xp)*func(m) +
     (x-xn)*(x-m)/(xp-xn)/(xp-m)*func(xp)
# calculate and simplify the integral
integral = sp.simplify(sp.integrate(pn,(x,xn,xp)))
sp.simplify(integral.subs(xp,xn+sp.Symbol(r"\delta")))
```

通过对 `J[n]` 的近似值求和：

$$\begin{array}{ll} \overset{\sim}{J} & {= \frac{\delta}{6}\sum\limits_{n = 0}^{N - 1}\left\lbrack f(x_{n}) + 4f(m_{n}) + f(x_{n + 1}) \right\rbrack} \\ & {= \frac{\delta}{6}\left\lbrack \sum\limits_{n = 0}^{N - 1}f(x_{n}) + 4\sum\limits_{n = 0}^{N - 1}f(m_{n}) + \sum\limits_{i = 1}^{N}f(x_{n}) \right\rbrack} \\ & {= \frac{\delta}{6}\left\lbrack \sum\limits_{n = 0}^{N - 1}f(x_{n}) + 4\sum\limits_{n = 0}^{N - 1}f(m_{n}) + \sum\limits_{n = 0}^{N - 1}f(x_{n}) - f(a) + f(b) \right\rbrack} \end{array}$$

$$\begin{array}{ll} & {= \frac{\delta}{3}\left\lbrack \frac{f(b) - f(a)}{2} + \sum\limits_{n = 0}^{N - 1}\left( f(x_{n}) + 2f\left( \frac{x_{n} + x_{n + 1}}{2} \right) \right) \right\rbrack\ .} \end{array}$$

该公式的实现很直接：

```python
def simpson(f,a,b,N):
    delta = (b-a)/N
    J = delta/6*(f(b)-f(a))
    for i in range(0,N):
        x = a + delta*i
        J += delta/3*f(x) + 2*delta/3*f(x+delta/2)
    return J
```

测试：

```python
simpson(f,0,1,10)
```

请注意，在以下示例中，辛普森法则精确到最近的数值精度：

```python
simpson(lambda x: 3*x**2 + 2*x - 1 + np.sin(2*np.pi*x), 0, 1,
        10) - 1
```

因为它是关于区间 `[0,1]` 中点对称的二阶多项式与一个奇函数的和。

以下代码允许比较不同方法在 `N` 变化时对光滑函数和仅连续但不可导函数（如图 5.9 所示）的表现：

```python
# create a new figure with a title
fig = plt.figure(figsize=(14,5))
fig.suptitle(r"Comparison of numerical integration methods")
# list of the values of N
list_N = np.arange(1,1000)
# functions and methods
functions = [{"f": f, "J": Jexact, "label": "smooth"}, \
             {"f": lambda x: np.sqrt(1-x**2), "J": np.pi/4,
              "label": "non-smooth"},]
methods = [(lambda *args: rectangles(*args,alpha=0),
            r"Rectangle rule with $\alpha=0$"), \
           (trapezes2, "Trapezoidal rule"), \
           (simpson,"Simpson's rule")]
for i,dic in enumerate(functions):
    # create a subfigure
    sub = fig.add_subplot(1,2,i+1)
    sub.set_title(f"for a {dic['label']} function")
    plt.xlabel("$N$")
    plt.ylabel(r"$E_N$")
    plt.ylim(1e-16,2)
    # iterate over the methods
    for method,label in methods:
        data = np.vectorize(lambda N:
            method(dic['f'],0,1,N))(list_N)
        plt.loglog(list_N, np.abs(data-dic['J']),
                   label=label)
    plt.legend()
```

![左侧是光滑函数在对数尺度下的收敛表示。右侧是同一图但针对非光滑函数。](img/fig5_9.jpg)

图 5.9 矩形法、梯形法和辛普森法则的比较。对于光滑函数，收敛阶分别为 `N^(-1)`、`N^(-2)` 和 `N^(-3)`。一方面，对于在 `x = 1` 处不可导的函数 $f(x) = \sqrt{1 - x^{2}}$，矩形法以 `N^(-1)` 的速度良好收敛。另一方面，另外两种方法仅以 `N^(-3/2)` 的速度收敛：收敛阶受限于函数的正则性。当 `N` 较大时，辛普森法则曲线上观察到的振荡源于浮点数的表示极限，约为 `10^(-16)`。

其思想是计算函数将被求值的点，*即*，在 `2*N + 1` 个等距点 `(x[0], m[0], x[1], m[1], x[N-1], m[N-1], x[N])` 上。然后使用切片来选择奇数点（`x[n]`）或偶数点（`m[n]`）：

```python
def simpson2(f,a,b,N):
    delta = (b-a)/N
    # points where f is evaluated
    x = np.linspace(a,b,2*N+1)
    # evaludate f on these points
    y = f(x)
    # Simpson sum
    J = np.sum(y[:-2:2] + 4*y[1:-1:2] + y[2::2])
    J *= delta/6
    return J
```

例如，对于 `N=1000`，此实现大约快 50 倍。

## 解答 5.5：使用 SciPy 进行积分

示例在文档中；需要定义被积函数，然后将固定参数传递给 `quad` 函数：

```python
import math, scipy.integrate
def integrand(t, n, x):
    return math.exp(-x*t)/t**n
def E(n, x):
    return scipy.integrate.quad(integrand, 1, math.inf,
                                args=(n, x))[0]
E(4,2)
```

SciPy 的 `dblquad` 函数允许直接计算所请求的积分：

```python
scipy.integrate.dblquad(lambda x, y: x*math.sin(x*y), 0,
                        math.pi, 0, lambda x: x)
```

# 第六章：代数

DOI: [10.1201/9781003565451-6](https://doi.org/10.1201/9781003565451-6)

首先，研究一种通过直接算法求解线性系统的方法；然后，将使用迭代方法来确定与矩阵最大特征值相关的特征向量。最后，将研究由一组置换生成的群。

## 涵盖的概念

*   直接求解器（LU 分解）

*   *原地*算法

*   迭代求解器（幂迭代）

*   置换群

*   轨道与稳定子

## 练习

### 练习 6.1：LU 分解



# LU 分解与矩阵指数

## LU 分解

LU 分解将一个大小为`n × n`的矩阵`A`分解为`A = LU`的形式，其中`L`是对角线为 1 的下三角矩阵，`U`是上三角矩阵。一旦矩阵的`A = LU`分解已知，就可以通过先解`Ly = b`再解`Ux = y`来轻松求解线性问题`Ax = b`。LU 分解相对于高斯算法的优势在于，一旦 LU 分解已知，就可以快速求解具有不同右端项的线性系统。

由于当`k > i`时`l[ik] = 0`，我们有：

$$\begin{array}{l} {a_{ij} = \sum\limits_{k = 1}^{n}l_{ik}u_{kj} = l_{ii}u_{ij} + \sum\limits_{k = 1}^{i - 1}l_{ik}u_{kj}\ ,} \end{array}$$

因此，由于`l[ii] = 1`：

$$\begin{array}{l} {u_{ij} = a_{ij} - \sum\limits_{k = 1}^{i - 1}l_{ik}u_{kj}\ .} \end{array}$$

相反，由于当`k > j`时`u[kj] = 0`，则：

$$\begin{array}{l} {a_{ij} = \sum\limits_{k = 1}^{n}l_{ik}u_{kj} = l_{ij}u_{jj} + \sum\limits_{k = 1}^{j - 1}l_{ik}u_{kj}\ ,} \end{array}$$

因此，如果`u[jj] ≠ 0`：

$$\begin{array}{l} {l_{ij} = \frac{1}{u_{jj}}\left( a_{ij} - \sum\limits_{k = 1}^{j - 1}l_{ik}u_{kj} \right)\ .} \end{array}$$

因此，如果已知`U`的前`(i-1)`行和`L`的前`(i-1)`列，则可以通过以下方式确定`U`的第`i`行：

$$\begin{array}{l} {u_{ij} = a_{ij} - \sum\limits_{k = 1}^{i - 1}l_{ik}u_{kj}\ ,\quad j \geq i\ ,} \end{array}$$

然后，通过以下方式确定`L`的第`i`列：

$$\begin{array}{l} {l_{ji} = \frac{1}{u_{ii}}\left( a_{ji} - \sum\limits_{k = 1}^{i - 1}l_{jk}u_{ki} \right)\ ,\quad j > i\ \ .} \end{array}$$

这个矩阵`A`的 LU 分解算法要求`u[ii]`永远不为零。当矩阵`A`及其所有主子矩阵都可逆时，确实如此。

*   **a.** 编写一个函数`LU(A)`，返回矩阵 LU 分解的结果。

*   **b.** 给定矩阵`A`的 LU 分解，编写一个函数`solve(L,U,b)`来求解线性系统`Ax = b`。

*   **c.** 编写一个函数`LU_inplace(A)`，它不为`L`和`U`创建新数组，而是修改`A`，使其下三角部分（不含对角线）与`L`匹配，上三角部分（含对角线）与`U`匹配。同时创建一个版本`solve_inplace`，它以`LU_inplace`的输出作为输入，并在不使用任何新数组的情况下返回解`x`。

*   **d.** 使用矩阵`A`的 LU 分解，编写一个函数`det(A)`来返回其行列式。

## 练习 6.2 幂迭代法

本练习的目标是确定与最大特征值（按模）相关联的矩阵的特征向量，假设该特征值是唯一的。给定一个大小为`n × n`的实矩阵`A`和一个向量`x[0] ∈ ℝ^n`，向量序列`(x[k])[k ∈ ℕ]`定义为：

$$\begin{array}{l} {\mathbf{x}_{k + 1} = \frac{A\mathbf{x}_{k}}{\parallel A\mathbf{x}_{k} \parallel}\ .} \end{array}$$

假设，例如矩阵`A`是可对角化的，那么可以证明序列`(x[k])[k ∈ ℕ]`收敛到与`A`的绝对值最大特征值相关联的特征向量（符号可能不同）。对于`x[0]`的几乎所有选择，收敛几乎必然发生。

*   **a.** 定义一个函数`power(A, x0, k)`，返回`x[k]`。使用此函数，确定以下矩阵的最大特征向量：

    $$\begin{array}{l} {A = \begin{pmatrix} 0.5 & 0.5 \\ 0.2 & 0.8 \end{pmatrix}\ .} \end{array}$$

    *答案：最大特征向量是* ±(0.70710678, 0.70710678)。

*   **b.** 确定与上述特征向量相关联的特征值。

    *提示：如果* `v` *是 A 的归一化特征向量，则相关联的特征值由* `λ = Av · v` *给出。*

*   **c.** 编写一个函数，自动计算方阵的最大特征值（按模）和相关联的特征向量，并达到给定精度。我们将随机选择初始向量`x[0]`。

*   **d.** 假设矩阵`A`是可对角化的，并且只有一个最大模的特征值，证明对于`x[0]`的几乎所有选择，序列`x[k]`收敛到与该最大特征值相关联的特征向量（符号可能不同）。

    *提示：将* `x[0]` *分解在 A 的特征向量基中。为简单起见，我们可以假设最大模的特征值是正的。*

*   **e.** 查阅 NumPy 文档，找到计算矩阵特征向量和特征值的函数。

*   **f.** 比较上述代码和 NumPy 函数对于大小为`n × n`（`n = 10, 100, 1000`）的矩阵的速度。

    *提示：例如，取系数在区间* `(0, 1)` *内随机生成的矩阵，Perron-Frobenius 定理确保存在一个正的最大模特征值。*

## 练习 6.3 矩阵指数

本练习的目标是开发一个算法来计算实方阵的指数。如果`A`是一个实方阵，其指数由级数定义：

$$\begin{array}{l} {\exp(A) = \sum\limits_{k = 0}^{\infty}\frac{A^{k}}{k!}\ ,} \end{array}$$

通过与实数的指数类比。这里，`A^(k)`表示`A`与自身相乘`k`次的矩阵乘积。

*   **a.** 定义与以下定义的矩阵`A[1]`和`A[2]`相对应的 NumPy 数组：

    $$\begin{matrix} A_{1} & {= \begin{pmatrix} 1 & 0.8 & 0.6 \\ 0.8 & 0.2 & 0.8 \\ 0 & 1.2 & 0.9 \end{pmatrix},} & A_{2} & {= \begin{pmatrix} 2 & 3 & 2 \\ 1 & 2 & 3 \\ 4 & 3 & 5.2 \end{pmatrix}.} \end{matrix}$$

*   **b.** 定义一个函数`matrix_power(A,n=20)`，通过仅保留级数的前`n+1`项（即从`k=0`到`k=n`的项）来返回`exp(A)`的近似值。

*   **c.** 在矩阵`A[1]`和`A[2]`上进行测试，并与 SciPy 的`linalg`模块的`expm`函数的结果进行比较。

*   **d.** 不使用 NumPy 或 SciPy 的`norm`函数，定义一个函数来计算矩阵`A`（大小为`m × m`）的 Frobenius 范数`∥A∥_F`：

    $$\begin{array}{l} {\parallel A \parallel_{F}^{2} = {tr}(AA^{t}) = \sum\limits_{i = 1}^{m}\sum\limits_{j = 1}^{m}|a_{ij}|^{2}\ .} \end{array}$$

    计算矩阵`A[1]`和`A[2]`的 Frobenius 范数。

*   **e.** 对于矩阵`A[1]`和`A[2]`，绘制`matrix_power`结果与`expm`结果之间在 Frobenius 范数下的误差，作为保留项数`n`的函数。在 y 轴上使用对数刻度。

    从理论上讲，可以证明误差是有界的：

    $$\begin{array}{l} {\left\| \exp(A) - \sum\limits_{k = 0}^{n}\frac{A^{k}}{k!} \right\|_{F} \leq \frac{e^{\parallel A \parallel_{F}}}{(n + 1)!} \parallel A \parallel_{F}^{n + 1}\ .} \end{array}$$

*   **f.** 绘制该界限作为`n`的函数，对于`∥A∥_F`从 2 到 20 的不同值，y 轴也使用对数刻度。粗略推断，如果`∥A∥_F = 20`，需要保留多少项才能使界限低于`10^(-15)`的机器精度。将理论界限与上一问题中观察到的结果进行比较。

    当矩阵的范数很大时，改进级数收敛的一个基本思想是使用以下关系进行缩放：

    $$\begin{array}{l} {\exp A = \left( \exp(A/p) \right)^{p}\ ,} \end{array}$$

    其中`p ≥ 1`是一个精心选择的整数，使得`∥A/p∥_F`很小，例如小于 1。

*   **g.** 使用上述性质，编写一个基于此性质的函数`matrix_power_opt(A,n=20)`。

*   **h.** 使用这个新函数重做与点**e**相同的图形，并进行评论。

## 练习 6.4 置换群



目标是通过开发算法来刻画置换群，从而研究置换群。置换群 `G` ⊂ `S[n]` 被定义为由若干个置换生成：`G = ⟨g[1], g[2], …, g[k]⟩`，其中 `g[i]` ∈ `S[n]` 是集合 {1, 2, …, n} 的一个置换。一个置换：

$$\begin{array}{l} {g = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 1 & 2 & 3 \end{pmatrix},} \end{array}$$

在 Python 中可以用元组 `g = (0, 4, 1, 2, 3)` 表示。添加零是为了符合 Python 从零开始的索引方式，从而稍微简化实现。这仅仅意味着顶点 0 映射到顶点 0。请注意，这个练习特别适合面向对象的实现，在这种情况下，问题可以相应地进行调整。

*   **a.** 编写一个函数 `product(g1,g2)` 来计算两个置换的乘积。

*   **b.** 编写一个函数 `inverse(g)` 来计算一个置换的逆。

*   **c.** 编写一个函数，返回一个置换分解为循环的表示，用一个元组列表表示。

*   **d.** 编写一个函数，返回对应于一个循环列表的置换，*即*，执行前一个函数的逆操作。

*   **e.** ! 在 Python 中，由一组置换生成的群 `G = ⟨g[1], g[2], …, g[k]⟩` 可以用一个置换列表 `G = [g1,g2,...,gk]` 表示。编写一个函数 `orbit(G,x)`，返回点 `x` ∈ {1, 2, …, n} 的轨道：

    $$\begin{array}{l} {O_{x} = Gx = \{ gx,g \in G\}\ .} \end{array}$$

    *提示：不要计算群的元素集合，那会使列表过长。构造由* `X⁰ = {x}` *和* `X^(n)` *递归定义的互不相交集合的列表* (`X⁰`, `X¹`, `X^(N)`)，其中 `X^(n)` *是形如* `g[i]y` *的新元素集合，其中* 1 ≤ i ≤ k *且* y ∈ `X^(n − 1)`：

    $$\begin{array}{l} {X^{n} = \left( \bigcup\limits_{i = 1}^{k}g_{i}X^{n - 1} \right) \smallsetminus \left( \bigcup\limits_{i = 1}^{n - 1}X^{i} \right)\ .} \end{array}$$

*   **f.** !! 定义一个函数 `stabilizer(G,x)`，返回点 `x` ∈ {1, 2, …, n} 的稳定子：

    $$\begin{array}{l} {G_{x} = \{ g \in G:gx = x\}\ ,} \end{array}$$

    以一组生成元的形式返回。

    *提示：使用 Schreier 引理。*

## 解答

## 解答 6.1 LU 分解

应用前面的公式，并注意必须强制 `L` 对角线上的元素为 1：

```python
import numpy as np
def LU(A):
    # dimensions
    n = A.shape[0]
    # initialization of the matrices L and U
    L = np.identity(n)
    U = np.zeros((n,n))
    # loop on i i
    for i in range(n):
        # calculate the i-th row of U
        for j in range(i,n):
            U[i,j] = A[i,j] - np.dot(L[i,:],U[:,j])
        # stop if U_ii is too small
        if abs(U[i,i]) < 1e-16:
            raise Exception("Zero pivot")
        # calculate the i-th column of L
        for j in range(i+1,n):
            L[j,i] = (A[j,i] - np.dot(L[j,:],U[:,i]))/U[i,i]
    return (L,U)
```

我们验证乘积是否符合预期：

```python
A = np.random.random((10,10))
L,U = LU(A)
np.linalg.norm(A - L @ U)
```

我们首先通过以下公式求解 `L`**y** = **b**：

$$\begin{array}{l} {y_{i} = b_{i} - \sum\limits_{j = 1}^{i - 1}l_{ij}y_{j}\ ,} \end{array}$$

然后通过以下公式求解 `U`**x** = **y**：

$$\begin{array}{l} {x_{i} = \frac{1}{u_{ii}}\left( y_{i} - \sum\limits_{j = i + 1}^{n}u_{ij}x_{j} \right)\ .} \end{array}$$

实现如下：

```python
def solve(L,U,b):
    n = L.shape[0]
    # solve Ly = b
    y = np.zeros(n)
    for i in range(n):
        y[i] = b[i] - np.dot(L[i,:],y)
    # solve Ux = y
    x = np.zeros(n)
    for i in reversed(range(n)):
        x[i] = (y[i] - np.dot(U[i,:],x))/U[i,i]
    return x
```

它返回正确的解：

```python
A =   np.random.random((4,4))
b =   np.random.random(4)
L,U   = LU(A)
A @   solve(L,U,b) - b
```

思路完全相同，但必须小心限制索引范围：

```python
def LU_inplace(A):
    # dimensions
    n = A.shape[0]
    for i in range(n):
        # calculate the i-th row ofU
        for j in range(i,n):
            A[i,j] = A[i,j] - np.dot(A[i,0:i],A[0:i,j])
        # stop if A_ii is too small
        if abs(A[i,i]) < 1e-16:
            raise Exception("Zero pivot")
        # calculate the i-th column of L
        for j in range(i+1,n):
            A[j,i] = (A[j,i] -
             ↪   np.dot(A[j,0:i],A[0:i,i]))/A[i,i]
    return A
```

请注意，由于矩阵 `A` 是*就地*修改的，因此前一个函数不需要返回它。你必须非常小心，矩阵 `A` 不再是原始矩阵。我们验证上三角和下三角部分与之前计算的结果相同：

```python
A = np.random.random((4,4))
L,U = LU(A)
A = LU_inplace(A)
A-L, A-U
```

为了避免为 **x** 和 **y** 创建新数组，可以在 **b** 中完成所有操作，给定由 `solve_inplace` 返回的矩阵 `A`：

```python
def solve_inplace(A,b):
    n = A.shape[0]
    # solve Ly = b in place
    for i in range(n):
        b[i] = b[i] - np.dot(A[i,:i],b[:i])
    # solve Ux = y in place
    for i in reversed(range(n)):
        b[i] = (b[i] - np.dot(A[i,i+1:],b[i+1:]))/A[i,i]
    return b
```

测试：

```python
A = np.random.random((4,4))
b = np.random.random(4)
# to check the correctness of the results, one keep the
 ↪  values of A and b (which will be overwritten)
Akeep = A.copy()
bkeep = b.copy()
# solve in place and overwrite A and b
A = LU_inplace(A)
Akeep @ solve_inplace(A,b) - bkeep
```

由于 `L` 是对角线为 1 的下三角矩阵：

$$\begin{array}{l} {\det(A) = \det(L)\det(U) = \det(U) = \prod\limits_{i = 1}^{n}u_{ii}\ ,} \end{array}$$

因此，使用传统方法或*就地*方法：

```python
def det(A):
    L,U = LU(A)
    return U.diagonal().prod()
def det_inplace(A):
    LU_inplace(A)
    return A.diagonal().prod()
```

## 解答 6.2 幂迭代法

只需用矩阵 `A` 作用 k 次，并在每一步用范数归一化：

```python
def power(A, x0, k):
    # define a new vector initialized with x0
    xk = x0.copy()
    for _ in range(k):
        # calculate the matrix product of A with xk
        xk = np.dot(A, xk)
        # calculate the norm
        norm = np.sqrt(np.dot(xk,xk))
        # normalize the vector xk
        xk /= norm
    return xk
```

为了避免找到一个方法不收敛的特例，最简单的方法是随机绘制向量 **x**[0]：

```python
x0 = np.random.random(2)
A = np.array([[0.5, 0.5], [0.2, 0.8]])
v1 = power(A, x0, 100)
```

这大约给出向量 (0.70710678, 0.70710678)。

计算与给定归一化特征向量相关的特征值的最简单方法是取标量积：

```python
lambda1 = np.dot(A @ v1,v1)
A @ v1 - lambda1⁎v1
```

思路是将所有内容整合在一起，并在达到所需精度时停止迭代：

```python
def maxeig(A, precision=1e-8, maxiter=1000, verbose=False):
    # initialization with a random vector
    x = np.random.random(A.shape[1])
    # fix a maximal number of iterations in case the method
     ↪  diverges
    for i in range(maxiter):
        # calculate the matrix product of A with x
        Ax = np.dot(A, x)
        # determine the associated eigenvalue
        val = np.dot(Ax, x)
        # determine the error
        error = np.linalg.norm(Ax - val⁎x)
        # exit the loop if enough iterations
        if error < precision:
            if verbose: print(f"Converged in {i} iterations")
            break
        # new iteration
        norm = np.linalg.norm(Ax)
        x = Ax/norm
    # is not converged
    if verbose and i == maxiter-1:
        print(f"Not converged within {maxiter} iterations,
         ↪  the error is {error}.")
    return (val,x)
```

第一步是注意到：



## 特征值与特征向量的幂迭代

$$\begin{array}{l} {\mathbf{x}_{k} = \frac{A^{2}\mathbf{x}_{k - 2}}{\parallel A^{2}\mathbf{x}_{k - 2} \parallel} = \cdots = \frac{A^{k}\mathbf{x}_{0}}{\parallel A^{k}\mathbf{x}_{0} \parallel}\ .} \end{array}$$

由于 *A* 是可对角化的，令 (**v**[1], **v**[2], …, **v**[*n*]) 为 *A* 的特征向量基，对应的特征值为 *λ*[1], *λ*[2], …, *λ*[*n*]。不失一般性，我们假设 *λ*[1] 是模最大的特征值，即 |*λ*[1]| > max (|*λ*[2]|,|*λ*[3]|,…, |*λ*[*n*]|)。注意这意味着 *λ*[1] 是实数。向量 **x**[0] 在该基下分解为：

$$\begin{array}{l} {\mathbf{x}_{0} = \sum\limits_{i = 1}^{n}c_{i}\mathbf{v}_{i}\ ,} \end{array}$$

因此，假设 *c*[1] ≠ 0：

$$\begin{array}{l} {A^{k}\mathbf{x}_{0} = \sum\limits_{i = 1}^{n}c_{i}\lambda_{i}^{k}\mathbf{v}_{i} = c_{1}\lambda_{1}^{k}\left( \mathbf{v}_{1} + \sum\limits_{i = 2}^{n}\frac{c_{i}}{c_{1}}\left( \frac{\lambda_{i}}{\lambda_{1}} \right)^{k}\mathbf{v}_{i} \right).} \end{array}$$

由于对于 *i* ≥ 2，|*λ*[1]| > |*λ*[*i*]|，则：

$$\begin{array}{l} {\lim\limits_{k \rightarrow \infty}\left( \frac{A^{k}\mathbf{x}_{0}}{\lambda_{1}^{k}} \right) = c_{1}\lim\limits_{k \rightarrow \infty}\left( \mathbf{v}_{1} + \sum\limits_{i = 2}^{n}\frac{c_{i}}{c_{1}}\left( \frac{\lambda_{i}}{\lambda_{1}} \right)^{k}\mathbf{v}_{i} \right) = c_{1}\mathbf{v}_{1}\ ,} \end{array}$$

因为 $\left| \frac{\lambda_{i}}{\lambda_{1}} \right| < 1$。因此，

$$\begin{array}{l} {\lim\limits_{k \rightarrow \infty}{sign}{(\lambda_{1})}^{k}\mathbf{x}_{k} = \lim\limits_{k \rightarrow \infty}\left( \frac{|\lambda_{1}|}{\lambda_{1}} \right)^{k}\frac{A^{k}\mathbf{x}_{0}}{\parallel A^{k}\mathbf{x}_{0} \parallel} = {sign}c_{1}\frac{\mathbf{v}_{1}}{\parallel \mathbf{v}_{1} \parallel}\ .} \end{array}$$

通过随机选择 **x**[0]，则 *c*[1] ≠ 0 几乎必然成立，因此序列 (**x**[*k*])[*k* ∈ ℕ] 收敛到一个与最大模特征值相关的归一化特征向量（符号可能不同）。

函数 `eig` 返回由特征值和特征向量组成的元组：

```python
A = np.array([[0.5, 0.5], [0.2, 0.8]])
eigenvalues, eigenvectors = np.linalg.eig(A)
eigenvectors[:,1] # 返回第二个特征向量
```

为了确定两种方法的速度：

```python
%%timeit
n=10
A = np.random.random((n,n))
np.linalg.eig(A)
```

以及：

```python
%%timeit
n=10
A = np.random.random((n,n))
maxeig(A)
```

结果如下：

| *n* | `np.linalg.eig` | `maxeig` |
| --- | --- | --- |
| 10 | 225 µs ± 9.76 µs | 811 µs ± 74.4 µs |
| 100 | 22.1 ms ± 2.47 ms | 750 µs ± 100 µs |
| 1 000 | 2.01 s ± 254 ms | 27.5 ms ± 2.38 ms |

对于小矩阵，NumPy 算法更快，而对于大矩阵则相反。原因是我们的方法只计算一个特征向量，而 NumPy 计算所有特征向量。但对于某些应用，确定所有特征值和所有特征向量并非必要。

## 解决方案 6.3 矩阵指数

只需复制数值：

```python
A1 = np.array([[1,0.8,0.6],[0.8,0.2,0.8],[0,1.2,0.9]])
A2 = np.array([[2,3,2],[1,2,3],[4,3,5.2]])
```

思路是定义一个矩阵 `S` 用于存放和，以及一个矩阵 `Ak` 用于存放 $\frac{A^{k}}{k!}$；因此，阶乘被包含在计算中：

```python
def matrix_exp(A, n=20):
    # 用于累加和
    S = np.identity(A.shape[0])
    # 用于累加 A^k/k!
    Ak = np.identity(A.shape[0])
    # 执行求和的循环
    for k in range(1,n+1):
        Ak = np.dot(Ak,A)/k
        S += Ak
    return S
```

首先，必须从 `scipy.linalg` 导入函数 `expm`：

```python
from scipy.linalg import expm
```

这允许将函数 `matrix_exp` 与 SciPy 提供的函数进行比较，对于矩阵 *A*[1]：

```python
matrix_exp(A1)-expm(A1)
```

以及对于矩阵 *A*[2]：

```python
matrix_exp(A2)-expm(A2)
```

对于第二个矩阵，结果精度较低。

只需复制定义，不要忘记平方根：

```python
def norm(A):
    return np.sqrt(np.trace(A@A.T))
```

两个矩阵的 Frobenius 范数为：

```python
(norm(A1), norm(A2))
```

只需改变 `n` 参数以获得 图 6.1：

```python
import matplotlib.pyplot as plt
plt.figure(figsize=(8,5))
plt.title("Error between matrix_exp and expm as function of
 ↪  the truncation order")
plt.xlabel("Truncation order $n$")
plt.ylabel("Empirical error in Frobenius norm")
for i,A in enumerate([A1,A2]):
    error = [norm(matrix_exp(A,n=n)-expm(A)) for n in
     ↪  range(1,51)]
    plt.semilogy(range(1,51), error, label=f"$A_{i+1}$")
plt.legend()
```

![A convergence plot of the empirical error in terms of the truncation order for n less than 50\. The vertical axis has a logarithmic scale. The curve for A1 decay an reach 10 negative 14 for n equals 22 and than keeps constant. For A subscript 2 the curve keeps constant at 10 superscript negative 11 for n greater that 40.](img/fig6_1.jpg)

图 6.1 以对数尺度绘制了我们的矩阵指数实现与 SciPy 实现之间的误差。

目的是绘制指定的界作为 *n* 的函数，针对不同的 *A* 的 Frobenius 范数值：

```python
plt.figure(figsize=(8,5))
plt.title("Theoretical bound as a function of the truncation
 ↪  order")
plt.xlabel("Truncation order $n$")
plt.ylabel("Theoretical error in Frobenius norm")
for a in np.linspace(2,20,10):
    val = [np.exp(a)⁎a⁎⁎(n+1)/np.math.factorial(n+1) for n in
     ↪  range(101)]
    plt.semilogy(range(101), val, label=f"$\Vert
     ↪  A\Vert_F={a}$")
plt.ylim([1e-15,1])
plt.legend()
```

图 6.2 的结论是，当矩阵 *A* 的范数增加时，我们必须在级数中保留越来越多的项。当  ∥ *A*∥[*F*] = 20 时，大约需要一百项。理论界与之前观察到的结果相当，对于范数约为 2 的 *A*[1]，我们需要大约 20 项，而对于范数接近 9 的 *A*[2]，则需要大约 50 项。

![A theoretical convergence plot in terms of the truncation order n for n less than 100\. The vertical axis has a logarithmic scale. Various curves are plotted depending on the values of the Frobenius norm of the matrices. For example when the norm is 2, the curve reach 10 superscript negative 15 around n equals 20 whereas when the norm is 20 is reaches the same values only around n equals 90.](img/fig6_2.jpg)

图 6.2 表示不同范数矩阵的误差理论界。

第一步是计算 *p*，然后像之前一样计算 *A*/*p* 的指数，最后计算 *p* 次幂：

```python
def matrix_exp_opt(A, n=20):
    # 缩放参数
    p = max(1,int(norm(A)))
    # 缩放后的矩阵
    Ap = A/p
    # 用于累加和
    S = np.identity(A.shape[0])
    # 用于累加 A^k/k!
    Ak = np.identity(A.shape[0])
    # 执行求和的循环
    for k in range(1,n+1):
        Ak = np.dot(Ak,Ap)/k
        S += Ak
    # 缩放回去的循环
    out = np.identity(A.shape[0])
    for _ in range(p):
        out = np.dot(out,S)
    return out
```

与之前相同的代码：

```python
plt.figure(figsize=(8,5))
plt.title("Error between matrix_exp and expm as function of
 ↪  the truncation order")
plt.xlabel("Truncation order $n$")
plt.ylabel("Empirical error in Frobenius norm")
for i,A in enumerate([A1,A2]):
    error = [norm(matrix_exp_opt(A,n=n)-expm(A)) for n in
     ↪  range(1,51)]
    plt.semilogy(range(1,51), error, label=f"$A_{i+1}$")
plt.legend()
```

允许在 图 6.3 中观察到，现在收敛仅需 20 项即可完成，与矩阵的范数无关。

![A similar convergence plot as in Figure 6.1, but for the new implementation: now both curves reach a constant near n = 20.](img/fig6_3.jpg)



图 6.3 我们的优化算法与 SciPy 之间的差异。无论矩阵的范数如何，我们的算法现在似乎只需 20 项就能正常工作。

请注意，为了获得强大的算法，*p* 次幂计算的第二步可以通过对项进行分组来优化。如果 *p* = 2^(*s*)，其中 *s* 为整数，这将特别容易实现。

## 解决方案 6.4 置换群

这涉及两个置换的复合：

```python
def product(g1,g2):
    return tuple(g1[g2i] for g2i in g2)
```

以及测试：

```python
g1 = (0, 5, 4, 3, 2, 1)
g2 = (0, 2, 4, 1, 3, 5)
product(g1,g2)
product(g2,g1)
```

一种方法是取索引：

```python
def inverse(g):
    n = len(g)
    return tuple(g.index(i) for i in range(n))
```

这验证了逆元的定义：

```python
product(inverse(g1),g1)
product(g1,inverse(g1))
```

其思想是创建一个包含尚未属于任何循环的元素的列表：

```python
def to_cycle(g):
    n = len(g)
    # 尚未属于任何循环的顶点列表
    lst = list(range(n))
    # 循环列表
    out = []
    # 分类
    while lst:
        # 开始一个新的循环
        i = lst.pop()
        cycle = (i,)
        new = g[i]
        # 结束循环
        while new != i:
            # 添加到循环
            cycle = cycle + (new,)
            # 从列表中移除 new
            if new in lst: lst.remove(new)
            # 为下一次迭代准备
            new = g[new]
        # 将循环添加到循环列表
        out.append(cycle)
    return out
```

测试：

```python
to_cycle(g1)
to_cycle(g2)
```

置换首先被构建为列表以便可变：

```python
def to_perm(cycles):
    # 维度
    n = 0
    for c in cycles:
        n = max(n,max(c)+1)
    # 作为列表的置换，否则不可变
    out = list(range(n))
    for c in cycles:
        for i in range(len(c)):
            out[c[i-1]] = c[i]
    # 转换为元组
    return tuple(out)
```

测试：

```python
to_perm(to_cycle(g1)) == g1
to_perm(to_cycle(g2)) == g2
```

其思想是在每次迭代中，为任何 1 ≤ *i* ≤ *k* 和 *y* 属于上一步生成的元素列表，生成元素 *g*[*i*]*y*：

```python
def orbit(G,x):
    # 存储最终轨道
    out = {x}
    # 存储由生成元作用获得的新元素
    Xn = {x}
    # 循环直到找不到新元素
    while Xn:
        # 本次迭代找到的新元素集合
        new = set()
        # 在生成元和上一次迭代找到的元素上循环
        for g in G:
            for i in Xn:
                gi = g[i]
                # 如果不在轨道中
                if gi not in out:
                    new.add(gi)
        # 为下一次迭代找到的新元素
        Xn = new
        # 添加到最终轨道
        out = out.union(Xn)
    return out
```

测试：

```python
g1 = to_perm([(1, 28, 5, 3, 13, 25, 27, 8, 4, 17, 11, 29, 7,
    2, 21, 23, 10, 6), (9, 16, 22, 30, 18, 15, 20, 19, 14)])
g2 = to_perm([(1, 4), (2, 5, 3),(30,)])
G = {g1,g2}
orbit(G,1)
```

在前面的算法中，对于 1 ≤ *i* ≤ *k* 和 *y* ∈ *X*^(*n* − 1)，元素 *g*[*i*]*y* 已经属于之前的某个集合 *X*^(*i*)，这显然与稳定子中存在一个元素有关。更准确地说，如果：

$$\begin{array}{l} {z \in \left( \bigcup\limits_{i = 1}^{k}g_{i}X^{n - 1} \right) \cap \left( \bigcup\limits_{i = 1}^{n - 1}X^{i} \right)\ ,} \end{array}$$

那么存在 *I* = (*i*[1], *i*[2], …, *i*[*n*]) 和 *J* = (*j*[1], *j*[2], …, *j*[*l*])，其中 *l* ≤ *n* − 1，使得：

$$\begin{matrix} z & {= g_{I}x\ ,} & z & {= g_{J}x\ ,} \end{matrix}$$

其中

$$\begin{matrix} g_{I} & {= \prod\limits_{i \in I}g_{i}\ ,} & g_{J} & {= \prod\limits_{i \in J}g_{i}\ ,} \end{matrix}$$

因此：

$$\begin{array}{l} {(g_{J})^{- 1}g_{I}x = x\ ,} \end{array}$$

从而 (*g*[*J*])^(−1)*g*[*I*] ∈ *G*[*x*]。Schreier 引理表明 *G*[*x*] 由通过上述过程获得的元素集合生成。为了实现这一点，我们需要为 *X*^(*n*) 的每个元素在内存中保留一个置换，该置换允许通过作用于 *x* 来到达该元素。这是通过使用字典完成的：

```python
def stabilizer(G,x):
    # 基础群 Sym(n) 的维度
    n=0
    for g in G:
        n = max(n,len(g))
    # 单位元
    identity = tuple(range(n))
    # 形如 gx:g 的字典
    orb = {x:identity}
    # 稳定子
    stab = set()
    # 由生成元作用获得的新元素
    Xn = {x:identity}
    # 循环直到找不到新元素
    while Xn:
        # 本次迭代要找到的新元素
        new = dict()
        # 在生成元和上一次迭代找到的元素上循环
        for y in Xn:
            for i,g in enumerate(G):
                 gy = g[y]
                 # 如果已在轨道中
                 if gy in orb.keys():
                     # 新的稳定子元素
                     newstab = product(inverse(orb[gy]),
                         product(g,orb[y]))
                     stab.add(newstab)
                 else:
                     # 添加尚未在轨道中的元素
                     new[gy] = product(g,orb[y])
        # 为下一次迭代找到的新元素
        Xn = new
        # 添加到最终轨道
        orb.update(Xn)
    return stab
```

测试：

```python
for g in stabilizer(G,1):
    assert g[1] == 1
```

# 第 7 章 图论

DOI: [10.1201/9781003565451-7](https://doi.org/10.1201/9781003565451-7)

图是一个对 *G* = (*X*, *E*)，由一个有限非空集合 *X* 和一个由 *X* 中元素对组成的集合 *E* 构成。*X* 的元素是图 *G* 的顶点，*E* 的元素是图 *G* 的边。如果边有方向，即如果 *E* 中的元素对是有序列表，使得 (*i*, *j*) ∈ *E* 不等价于 (*j*, *i*) ∈ *E*，则图是有向的。这里只考虑无向图，即 *X* 中的元素对是无序集合 ((*i*, *j*) ∈ *E*)。

例如，具有 *n* 个顶点的完全图 *K*[*n*] 被定义为顶点 *X* = {1, 2, …, *n*} 的图，其边是 *X* 的幂集中的二元子集。特别地，*K*[4] = (*X*, *E*)，其中 *X* = {1, 2, 3, 4}，*E* = {{1, 2}, {1, 3}, {1, 4}, {2, 3}, {2, 4}, {3, 4}}。

## 涵盖的概念

*   无向图

*   图作为字典

*   frozenset 的使用

*   邻接矩阵

*   路径和三角形的搜索

*   递归函数

## 练习

## 练习 7.1 图作为字典

表示图 *G* 的一种方法是使用一个字典，其键是顶点，与每个键 *x* ∈ *X* 关联的值是一个包含 *x* 的邻居的集合。

*   **a.** 以字典形式构建以下图：

    ![三种类型的图：(a) 一个具有 6 个顶点的图，其中六个编号顶点通过边连接，尽管并非所有顶点都直接相互连接，形成一个简单的非完全图。(b) 一个完全图，其中每个顶点都与其他每个顶点相连，显示了一个具有五个顶点的完全连通网络。(c) Petersen 图，由十个顶点组成，五个外部顶点形成一个五边形，五个内部顶点以星形结构连接，每个顶点连接到另外三个顶点，创建了一个复杂的非完全配置。](img/ufig7_1.jpg)

*   **b.** 编写一个函数 `complete(n)`，以字典形式构建完全图 *K*[*n*]。



## 练习 7.1 图作为字典

*   **c.** 以字典形式给出的图包含重复信息。编写一个函数 `correct(graph)`，为定义不正确的图添加缺失的元素，使得对于任意顶点 `x`，如果 `y` 属于 `graph[x]`，那么 `y` 也是一个键，并且 `x` 属于 `graph[y]`。请特别针对定义不正确的图 `{1:{3,4,2},3:{2}}` 测试此函数。

*   **d.** 编写一个函数，返回以字典表示的图的所有边的集合（类型为 `set`）。

    *提示：集合是可变的，因此不可哈希。*

*   **e.** ! 编写一个函数，判断两个顶点是否通过路径相连，如果相连则返回该路径。

    *提示：使用递归函数。*

*   **f.** ! 编写一个函数，返回两个顶点之间的所有路径（无环）。

## 练习 7.2 图中的三角形

图中的三角形是由三条边连接的三个顶点的集合。在图中寻找和分析三角形对于理解其结构很重要。

*   **a.** 从数学上确定一个顶点集 `X` 的基数为三的子集数量。遍历这些元素是否合理？

*   **b.** 编写一个函数，返回图中所有三角形的集合。每个图 `G = (X, E)` 对应一个唯一的对称矩阵 `A`，大小为 `n × n`，其中 `n = |X|`，定义如下：

    $$\begin{array}{l} {A_{ij} = \left\{ \begin{matrix} {1\ ,} & {\text{if}\;\{ i,j\} \in E\ ,} \\ {0\ ,} & {\text{if}\;\{ i,j\} \notin E\ .} \end{matrix} \right.} \end{array}$$

    该矩阵称为图 `G` 的邻接矩阵。

*   **c.** 定义一个函数，返回图的邻接矩阵。

    *提示：注意字典中的顶点不一定由 0 到 n 的整数索引。*

*   **d.** 定义一个函数，以邻接矩阵为参数，返回对应的图（以字典形式表示）。

*   **e.** 使用邻接矩阵 `A` 和矩阵 `B = A²`，编写一个函数返回图的三角形集合。

*   **f.** 使用邻接矩阵 `A`，编写一个函数计算三角形的数量。

    *提示：解释矩阵 `A^n` 的条目。*

## 练习 7.3 Networkx 模块 (!!)

许多图论算法在 NetworkX 模块中实现，参见文档地址：[`networkx.org/documentation/`](https://networkx.org/documentation/)。

*   **a.** 按照 NetworkX 教程进行操作，地址：[`networkx.org/documentation/stable/tutorial.html`](https://networkx.org/documentation/stable/tutorial.html)。

*   **b.** 分析以下地址之一的可下载图：[`github.com/gephi/gephi/wiki/Datasets`](https://github.com/gephi/gephi/wiki/Datasets) 或 [`snap.stanford.edu/data/`](https://snap.stanford.edu/data/)。

## 解答

### 解答 7.1 图作为字典

可以手动定义这些图，或利用其结构来构建它们：

```python
Ga = {1: {2,5}, 2:{1,3,5}, 3:{2,4}, 4:{3,5,6}, 5:{1,2,4},
      6:{4}}
Gb = {i: {(a+i) % 5 for a in {1,2,3,4}} for i in range(5)}
Gc = {}
# 外部顶点
Gc1 = {i: {(a+i) % 5 for a in {1,4}}.union({i+5}) for i in
        range(5)}
Gc.update(Gc1)
# 内部顶点
Gc2 = {i: {5 + (a+i) % 5 for a in {2,3}}.union({i-5}) for i
        in range(5,10)}
Gc.update(Gc2)
```

我们构建所有顶点的集合，然后移除当前顶点：

```python
def complet(n):
    all = set(range(0,n))
    return {i: all-{i} for i in range(n)}
```

输入的图必须被复制，以便在循环中修改它：

```python
def correct(graph):
    # 输出图
    out = graph.copy()
    # 遍历所有边
    for s in graph:
        for a in graph[s]:
            # 如果对应的键不存在
            if a not in out:
                # 添加键和对应的值
                out[a] = {s}
            # 如果对应的键存在
            else:
                # 添加值
                out[a].add(s)
    return out
```

测试：

```python
correct({1:{3,4,2},3:{2}})
```

由于集合是可变的，一个集合不能包含另一个集合。为此，必须使用元组（但要注意顺序）或不可变集合 `frozenset`：

```python
def aretes(graph):
    # 边的集合
    out = set()
    # 遍历所有边
    for s in graph:
        for a in graph[s]:
            out.add(frozenset((s,a)))
    return out
```

思路是在递归函数中添加可选变量 `path`，以便在递归调用期间记住已探索路径的第一部分：

```python
def find_path(graph, start, end, path=[]):
    # 添加到路径中，而不修改参数
    path = path + [start]
    # 如果路径结束则退出
    if start == end:
        return path
    # 如果起点是孤立的则退出
    if start not in graph:
        return None
    # 遍历尚未在路径中的相邻顶点
    for node in graph[start]:
        if node not in path:
            # 从这里开始搜索新路径
            newpath = find_path(graph, node, end, path)
            # 如果新路径有效则退出
            if newpath: return newpath
    return None
```

例如：

```python
find_path(Ga,1,6)
find_path(Gc,0,7)
```

**注意：** 如果我们将第三行 `path = path + [start]` 替换为 `path += [start]` 或 `path.append(start)`，代码将无法工作，因为它修改了函数参数本身。例如，测试函数：

```python
def append_to(element, to=[]):
    to.append(element)
    return to
```

执行：

```python
print(append_to(1))
print(append_to(2))
print(append_to(2,[]))
```

结论是永远不要修改可变的可选参数（除非你有意这样做，例如制作缓存）。前面的函数应该写成：

```python
def append_to(element, to=None):
    if to is None:
        to = []
    to.append(element)
    return to
```

思路与前面的函数几乎相同：

```python
def find_paths(graph, start, end, path=[]):
    # 如果路径结束则退出
    if start == end:
        return [path+[start]]
    # 如果起点是孤立的则退出
    if start not in graph:
        return []
    # 路径列表
    paths = []
    # 遍历尚未在路径中的相邻顶点
    for node in graph[start]:
        if node not in path and node!=start:
            # 从这里开始搜索新路径
            newpaths = find_paths(graph, node, end,
                                  path+[start])
            paths += newpaths
    return paths
```

例如：

```python
find_paths(Ga,1,6)
find_paths(Gc,0,7)
```

### 解答 7.2 图中的三角形

为了避免将每个三元素集合计算两次，我们必须对它们进行分类。因此，`X = {1, 2, …, n}` 的基数为三的子集集合是：

$$\begin{array}{l} \left\{ (i,j,k):1 \leq i < j < k \leq n\}\ , \right. \end{array}$$

其基数为：

$$\begin{array}{l} {\sum\limits_{i = 1}^{n}\sum\limits_{j = i + 1}^{n}\sum\limits_{k = j + 1}^{n}1 = \sum\limits_{i = 1}^{n}\sum\limits_{j = i + 1}^{n}(n - j) = \sum\limits_{i = 1}^{n}\frac{(n - i)(n - i - 1)}{2} = \frac{n(n - 1)(n - 2)}{6}\ .} \end{array}$$

也可以从几何角度将这个基数视为立方体的六分之一，但要注意相等的元素。这也是二项式系数：

$$\begin{array}{l} {\left( \frac{n}{3} \right) = \frac{n!}{(n - 3)!\ 3!} = \frac{n(n - 1)(n - 2)}{6}\ .} \end{array}$$

即使对于中等大小的图，可能的三角形数量也相当大，因此需要使用更好的方法。

对于每条边 `{i, j}`，我们测试从 `i` 开始的边集 `{i, k}`，并查看 `{j, k}` 是否是一条边：



# 图论与 NetworkX 模块

## 图的三角形检测

```python
def triangles(graph):
    # set of triangles
    out = set()
    # loop on the edges
    for i in graph:
        for j in graph[i]:
            # loop on the flower of i
            for k in graph[i]:
                # if this is a triangle
                if k in graph[j]:
                    out.add(frozenset((i,j,k)))
    return out
```

测试：

```python
triangles(Ga), triangles(Gb), triangles(Gc)
```

为了确保即使具有非整数键的图也能被处理，我们定义了一个顶点与集合 {0, 1, …, *n* − 1} 之间的对应字典：

```python
import numpy as np
def adjacency(graph):
    # dimension of the graph
    n = len(graph)
    # adjacency matrix
    A = np.zeros((n,n), dtype=int)
    # define the correspondence dictionary vertex -> index
    # between 0 and n
    dico = {i: idx for idx,i in enumerate(graph)}
    for i in graph:
        for j in graph[i]:
            A[dico[i],dico[j]] = 1
    return A
```

测试：

```python
adjacency(Ga), adjacency(Gb), adjacency(Gc)
```

一个非常简单的方法是使用字典推导式：

```python
def graph(A): # A is supposed to be a square matrix
    n = len(A)
    return {i: {j for j in range(n) if A[i][j]==1} for i in
     range(n)}
```

另一种方法是使用 NumPy 的`where`函数，它允许返回值为 1 的条目的索引（在长度为 1 的元组中）：

```python
def graph(A):
    graph = dict()
    for i,line in enumerate(A):
        # indices with 1 one this row
        indices, = np.where(line)
        # add the key and corresponding indices as value
        graph[i] = set(indices)
    return graph
```

测试：

```python
graph(adjacency(Ga)) == Ga, \
graph(adjacency(Gb)) == Gb, \
graph(adjacency(Gc)) == Gc
```

注意，`graphe(adjacence(Ga))`不等于`Ga`，因为编号一次从 0 开始，一次从 1 开始。

边 {*i*, *j*} 是三角形的成员当且仅当 *A*[*i**j*] ≠ 0 且 *B*[*i**j*] ≠ 0。确实，

$$\begin{array}{l} {B_{ij} = \sum\limits_{k = 1}^{n}A_{ik}A_{kj}\ ,} \end{array}$$

因此，如果 *B*[*i**j*] ≠ 0，则存在至少一个 *k* 使得 *A*[*i**k*]*A*[*k**j*] = 1，所以 {*i*, *j*, *k*} 是一个三角形。因此：

```python
def triangles2(A):
    # set of triangles
    out = set()
    # matrix product
    B = A @ A
    # matrix defined by True if A_ij \neq 0 and B_ij \neq 0
    cond = (A !=0) & (B !=0)
    # indices of edges from which a triangle exists
    lst_i,lst_j = np.where(cond)
    for i,j in zip(lst_i,lst_j):
        # indices k such that A_ik=1 and A_jk=1
        indices, = np.where( (A[i]==1) & (A[j]==1) )
        # al these indices are triangles
        for k in indices:
            out.add(frozenset((i,j,k)))
    return out
```

使用随机矩阵测试：

```python
# random matrix of 0 and 1
A = np.random.binomial(1,0.5,(100,100))
# symmetrize the matrix
A = A & A.T
# test
triangles2(A) == triangles(graph(A))
```

*i* 和 *j* 之间长度为 *n* 的不同路径的数量由 *C*[*i**j*] 给出，其中 *C* = *A*^(*n*)。因此，*A*³ 的迹表示图中三角形的数量（考虑其重数）。由于三角形可以从三个不同的顶点开始，并且有两个不同的方向，不同三角形的数量是 $\frac{{tr}(A^{3})}{6}$：

```python
def nb_triangles(A):
    # calculate A³ in the matrix sense
    B = np.linalg.matrix_power(A,3)
    return np.trace(B)//6
```

测试：

```python
nb_triangles(adjacency(Ga)), nb_triangles(adjacency(Gb)),
 nb_triangles(adjacency(Gc))
```

## 解决方案 7.3 NetworkX 模块

我们选择分析一个表示大学在给定时间内交换的电子邮件的图，如描述所示：[`snap.stanford.edu/data/email-EuAll.html`](https://snap.stanford.edu/data/email-EuAll.html)。对于给定的电子邮件，节点是电子邮件地址。如果 *i* 向 *j* 发送了至少一封电子邮件，则在节点 *i* 和 *j* 之间创建一条边。这里，图被视为无向图。

首先，加载`NetworkX`模块（版本 2）和`Matplotlib`：

```python
import networkx as nx
import matplotlib.pyplot as plt
```

然后，下载图并用`NetworkX`打开它。`read_edgelist`函数允许从边列表定义图：

```python
import urllib.request, gzip, io
# url to download
url = "https://snap.stanford.edu/data/email-EuAll.txt.gz"
# download the gz file
file = urllib.request.urlopen(url)
# extract the compressed gz
dat = gzip.GzipFile(fileobj=io.BytesIO(file.read()))
# import the list of edges
g = nx.read_edgelist(dat)
```

一旦定义了图，我们就可以，例如，确定节点的数量：

```python
g.number_of_nodes()
```

或其密度：

```python
nx.density(g)
```

为了了解图的外观，我们绘制节点的度分布，如图 7.1 所示：

```python
degree = dict(g.degree())
degree = sorted(degree.values(), reverse=True)
plt.figure(figsize=(8,5))
plt.title("Degree distribution")
plt.xlabel("Rank")
plt.ylabel("Degree")
plt.loglog(degree)
```

![对数尺度中度分布的图形表示。](img/fig7_1.jpg)

图 7.1 图中节点度的分布。

找出相关组件的数量：

```python
nx.number_connected_components(g)
```

为了获得更合理的图大小，我们选择具有 50 到 100 个元素的相关组件：

```python
subgraphs = []
for s in nx.connected_components(g):
    if 50 <= len(s) <= 100:
        h = nx.convert_node_labels_to_integers(g.subgraph(s))
        subgraphs.append(h)
```

并如图 7.2 所示进行图形表示：

```python
fig = plt.figure(figsize=(12,5))
fig.suptitle(r'Connected components with 50 to 100 elements')
for i,s in enumerate(subgraphs):
    sub = fig.add_subplot(1,2,i+1)
    nx.draw(s, with_labels=True)
```

![带有标签和节点之间链接的图的图形表示。该图有两个连通分量。](img/fig7_2.jpg)

图 7.2 图中具有 50 到 100 个节点的两个连通分量的图形表示。

确定第二个的直径：

```python
nx.diameter(subgraphs[1])
```

可以检测社区，如图 7.3 所示：

```python
from networkx.algorithms import community
fig = plt.figure(figsize=(12,5))
fig.suptitle(r'Communities detection')
for i,s in enumerate(subgraphs):
    partition = community.greedy_modularity_communities(s)
    color = [0]*s.number_of_nodes()
    for c,p in enumerate(partition):
        for j in p:
            color[j] = c
    sub = fig.add_subplot(1,2,i+1)
    nx.draw(s, node_color=color, with_labels=True)
```

![与前一个图类似的表示，但社区用不同颜色表示。第一个连通分量有两个社区，而第二个有五个社区。](img/fig7_3.jpg)

图 7.3 构成两个子图的社区的表示。

我们还可以计算每个节点的*PageRank*，如图 7.4 所示：

```python
fig = plt.figure(figsize=(12,5))
fig.suptitle(r'PageRank')
for i,s in enumerate(subgraphs):
    pk = nx.pagerank(s)
    sub = fig.add_subplot(1,2,i+1)
    nx.draw(s, node_color=list(pk.values()),
     with_labels=True)
```

![类似于图 7.2 的图表示，但颜色是 PageRank：连接最多的节点具有更高的 PageRank。](img/fig7_4.jpg)

图 7.4 确定两个子图中每个节点的*PageRank*。

最后，我们选择节点度在 50 到 100 之间的子图：

```python
h = g.subgraph([x for x in g.nodes() if 50 <= g.degree(x)
 <=100])
len(h),nx.number_connected_components(h)
```

并选择主要的相关组件：



# 第 8 章 符号计算

DOI: [10.1201/9781003565451-8](https://doi.org/10.1201/9781003565451-8)

作为一种通用语言，Python 默认并不包含某些数学概念。一个已经见过的例子是向量和数值矩阵，它们在 NumPy 模块中实现。这里的目标是介绍 SymPy 模块，它允许进行符号计算。

例如，数字 $\sqrt{8}$ 在 Python 中默认表示为浮点数。SymPy 的优势在于 $\sqrt{8}$ 被保留为根式，甚至会自动简化：

```python
import sympy as sp
sp.init_printing()
sp.sqrt(8)
```

请注意，第二条指令并非必需，但它允许在 Jupyter Lab 中以更优雅的方式呈现结果。SymPy 文档可在以下地址获取：[`docs.sympy.org/`](https://docs.sympy.org/)。

## 涵盖的概念

*   符号与符号表达式

*   简化

*   无穷小分析（极限、导数、积分、级数）

*   计算机辅助证明

*   病态函数

*   格林函数

*   球坐标

## 练习

### 练习 8.1 SymPy 入门

在使用符号变量之前，必须将它们声明为符号：

```python
x = sp.Symbol("x") # 定义符号 x
y = sp.Symbol("y", real=True) # 定义一个实变量 y
e = sp.Symbol(r"\varepsilon", real=True, positive=True) #
# 定义一个正变量
```

然后，就可以在符号之间执行运算了：

```python
x + 2*y + e/4 + x**2 + 3*x + 2*y
```

大多数数学函数在 SymPy 中都是以符号方式实现的，并且也可以对它们进行简化：

```python
expr = sp.cos(x)**2 + sp.sin(x)**2 + (y**3 + y**2 - y -
# 1)/(y**2 + 2*y + 1) + sp.exp(-e)
sp.simplify(expr)
```

最后，可以进行替换：

```python
expr.subs(x,y) # 用 y 替换 x
expr.subs({y:x, e:y}) # 用 x 替换 y，用 y 替换 e
```

然后，例如，简化表达式并绘制其关于 x 的函数图像，如 图 8.1 所示：

![函数 f 在 [-2,6] 上的图形表示，带有标签。](images/fig8_1.jpg)

图 8.1 SymPy 函数的绘图。

```python
f = sp.simplify(expr.subs({y:x, e:y}))
sp.plot(f,(x,-2,6), title=f"Plot of ${sp.latex(f)}$")
```

*   **a.** 阅读 `solve` 函数的文档，并用它来计算一个一般二次多项式，然后是三次多项式的根。

    *提示：关于求解代数方程的文档可在以下地址获取：* [`docs.sympy.org/latest/modules/solvers/solvers.html#algebraic-equations`](https://docs.sympy.org/latest/modules/solvers/solvers.html#algebraic-equations)。

*   **b.** 阅读 `evalf` 和 `N` 函数的文档，以数值方式计算表达式 $\frac{\pi^{2}}{4}$。

    *提示：关于数值计算的文档可在以下地址获取：* [`docs.sympy.org/latest/modules/evalf.html`](https://docs.sympy.org/latest/modules/evalf.html)。

*   **c.** 阅读 `Rational` 函数的文档，并将有理数 $\frac{43609}{999}$ 数值计算到 50 位小数。

*   **d.** 确定以下表达式的实部和虚部：

    $$\begin{array}{l} {\left( \frac{1 + i\sqrt{3}}{1 + i} \right)^{20}\ .} \end{array}$$

    *提示：请参阅以下地址的文档：* [`docs.sympy.org/latest/modules/functions/elementary.html`](https://docs.sympy.org/latest/modules/functions/elementary.html)。

*   **e.** 阅读 `diff` 函数的文档，并计算 *x**e*^(*x*^(*x*^(*x*))) 关于 *x* 的导数。

    *提示：关于导数的文档可在以下地址获取：* [`docs.sympy.org/latest/tutorial/calculus.html#derivatives`](https://docs.sympy.org/latest/tutorial/calculus.html#derivatives)。

*   **f.** 阅读 `integrate` 函数的文档，并计算以下积分：

    $$\begin{matrix} I_{1} & {= \int x^{5}\sin(x)\ dx\ ,} & I_{2} & {= \int_{0}^{\infty}\sin(x^{2})\ dx\ .} \end{matrix}$$

*   **g.** 使用 SymPy 计算以下极限：

    $$\begin{matrix} L_{1} & {= \lim\limits_{x \rightarrow 0}\frac{\sin(x)}{x}\ ,} & L_{2} & {= \lim\limits_{x \rightarrow 0}\sin\left( \frac{1}{x} \right)\ ,} & L_{3} & {= \lim\limits_{x \rightarrow \infty}\frac{5x^{2} + 3x + 2y}{y(x - 4)(x - y)}\ .} \end{matrix}$$

*   **h.** 计算 tan (*x*) 在 *x* = 0 处的 10 阶级数展开，以及 $\left( 1 + \frac{1}{n} \right)^{n}$ 在 *n* → ∞ 时的 5 阶渐近展开。

*   **i.** 确定以下矩阵的特征值：

    $$\begin{array}{l} {\begin{pmatrix} 1 & a & 0 \\ a & 2 & a \\ 0 & a & 3 \end{pmatrix}.} \end{array}$$

    *提示：关于符号矩阵的文档可在以下地址获取：* [`docs.sympy.org/latest/tutorial/matrices.html`](https://docs.sympy.org/latest/tutorial/matrices.html)。

### 练习 8.2 应用

目标是使用 SymPy 通过尽可能少的手工计算来符号化地解决不同的数学问题。

*   **a.** 确定整数 123! 中零的个数。

*   **b.** 确定圆柱体高度与半径的比值，以在固定体积下使其表面积最小。

*   **c.** 对于 *x*, *y* ∈ ℝ 且 *x**y* < 1，证明

    $$\begin{array}{l} {\arctan(x) + \arctan(y) = \arctan\left( \frac{x + y}{1 - xy} \right)\ .} \end{array}$$

    *提示：对等式两边关于 x 求导并证明*。

*   **d.** 证明以下高斯公式：

    $$\begin{array}{l} {\frac{\pi}{4} = 12\arctan\left( \frac{1}{38} \right) + 20\arctan\left( \frac{1}{57} \right) + 7\arctan\left( \frac{1}{239} \right) + 24\arctan\left( \frac{1}{268} \right)\ .} \end{array}$$

    必须使用 SymPy，因为高斯的原始证明长达 25 页，参见其全集第二卷第 477 至 502 页，地址为：[`gallica.bnf.fr/ark:/12148/bpt6k99402s`](https://gallica.bnf.fr/ark:/12148/bpt6k99402s)。

    *提示：对等式两边应用正切函数并简化。关于不同简化函数的文档可在以下地址获取：* [`docs.sympy.org/latest/tutorial/simplification.html`](https://docs.sympy.org/latest/tutorial/simplification.html)。

*   **e.** 确定以下区域的体积：

    $$\begin{array}{l} {\left\{ (x,y,z) \in \mathbb{R}^{3}:x^{2} + y^{2} < z < 2x^{2} + 4xy + 6y^{2},|y| < 5,|x| < 4 \right\}\ .} \end{array}$$

*   **f.** 确定 2*π* 周期函数 *f*（定义为 *f*(*x*) = |sin (*x*)|）的实傅里叶系数的表达式。

### 练习 8.3 欧拉猜想

欧拉在 1769 年猜想，至少需要 *k* 个严格正整数的 *k* 次幂之和才能本身是一个 *k* 次幂。换句话说，如果 *n* ≥ 2, *k* ≥ 1, *a*[1], *a*[2], …, *a*[*n*] ≥ 1 和 *b* ≥ 1 是满足以下条件的整数：

$$\begin{array}{l} {\sum\limits_{i = 1}^{n}(a_{i})^{k} = b^{k}} \end{array}$$

那么必然有 *n* ≥ *k*。这个猜想在 1966 年被 Lander & Parkin (doi:[10.1090/S0002-9904-1966-11654-3](https://doi.org/10.1090/S0002-9904-1966-11654-3)) 推翻，这似乎是史上最短的数学论文，其中给出了 *k* = 5 的反例：

$$\begin{array}{l} {27^{5} + 84^{5} + 110^{5} + 133^{5} = 144^{5}\ .} \end{array}$$

目标是证明这个反例是最简单的，即它是 *k* ≤ 5 且 *b* ≤ 144 时唯一的反例。

*   **a.** 证明欧拉猜想对于 *k* = 1 和 *k* = 2 成立。

*   **b.** 用 Python 验证上述反例。

*   **c.** 编写一个函数 `powers(bmax,k)`，返回从 1 到 `bmax` 的所有整数的 `k` 次幂的集合（类型为 `set`）。

*   **d.** 验证当 *k* = 3 且 *b* ≤ 144 时没有反例。




### e.
编写一个函数 `combinations(lst,n)`，对于整数列表 `lst` 和整数 `n`，返回 `lst` 中所有 `n` 个整数的组合列表，并按升序排列。例如，`combinations([1,2,3,4],2)` 应返回 `[(1,1), (1,2), (1,3), (1,4), (2,2), (2,3), (2,4), (3,3), (3,4), (4,4)]`。

*提示：使用一个关于* `n` *的递归函数。*

### f.
编写一个函数 `test(bmax,n,k)`，对于三个给定的整数 `bmax`、`n` 和 `k`，遍历由 `combinations` 返回的所有 `n` 个整数的组合，并检查这些 `n` 个整数的和的 `k` 次幂是否是列表 `powers(bmax,k)` 中存在的整数。使用此函数检查对于 `k=4` 和 `b≤144`，欧拉猜想没有反例。根据计算机的性能，也可以选择 `k=5`，从而检查引言中的反例确实是最简单的。

对于 `k=5`，遍历所有组合的先前方法相当慢。一种更快的方法是观察以下类型的和的集合：

$$\begin{array}{l} {(a_{1})^{5} + (a_{2})^{5} + (a_{3})^{5} + (a_{4})^{5}\ ,} \end{array}$$

可以写成 `S[1]+S[2]`，其中 `S[1]` 和 `S[2]` 是两个整数的 5 次幂的和。

### g.
编写一个函数 `sum2(bmax,k)`，返回一个字典，其键为和 `(a[1])^(k)+(a[2])^(k)`，关联值为 `(a[1], a[2])`，其中 `0≤a[1]≤a[2]≤bmax`。我们将注意从字典中移除平凡元素零。构建字典时，确保其唯一定义，即对于现有键没有其他可能的值。测试 `sum2(300,5)` 和 `sum2(300,3)`。

### h.
使用之前构建的字典，通过遍历 `powers(bmax,5)` 和 `sum2(bmax,5)` 的所有元素，确定 `k=5` 和 `b≤300` 的反例集合。

*提示：一个最优实现最多需要几秒钟运行。*

## 练习 8.4 病态函数

目标是构造一个视觉上看起来规则但实际上不是的函数。设函数 `f: ℝ→ℝ` 定义为：

$$\begin{array}{l} {f(x) = \sum\limits_{k = 1}^{\infty}\frac{\sin(k^{2}x)}{k^{5}}\ .} \end{array}$$

由于级数绝对收敛，函数 `f` 是良定义的。

### a.
借助 SymPy 计算函数 `g: ℝ`，它保留级数的前一百项：

$$\begin{array}{l} {g(x) = \sum\limits_{k = 1}^{100}\frac{\sin(k^{2}x)}{k^{5}}\ ,} \end{array}$$

并绘制函数 `g` 的图像。

### b.
手动估计函数 `f` 和 `g` 之间的绝对误差。

### c.
计算 `g` 的一阶导数和二阶导数，并绘制这两个导数的图像。你能得出什么结论？

### d.
从数学上解释正在发生的事情。

## 练习 8.5 拉普拉斯算子的格林函数 (!)

本练习的目标是完全自动地计算 ℝ³ 中拉普拉斯算子的格林函数，即满足以下条件的解：

$$\begin{array}{l} {\Delta G(\mathbf{x}) = \delta(\mathbf{x})\ ,} \end{array}$$

在 ℝ³ 中，其中 `δ(x)` 是狄拉克分布。

为此，我们引入球坐标 `x'=(r,θ,φ)`，其中 `r>0`，`0≤θ≤π` 和 `0≤φ<2π`，其特征为：

$$\begin{array}{ll} x_{1} & {= r\cos\varphi\sin\theta} \\ x_{2} & {= r\sin\varphi\sin\theta} \\ x_{3} & {= r\cos\theta\ .} \end{array}$$

### a.
定义一个函数 `to_spherical(expr)`，将笛卡尔坐标给出的表达式转换为球坐标。

### b.
定义一个函数 `to_cartesian(expr)`，将球坐标给出的表达式转换为笛卡尔坐标。为简单起见，我们只处理表达式 `expr` 调用变量 `r` 和 `θ` 但不调用 `φ` 的情况。

### c.
计算球坐标的尺度因子：

$$\begin{array}{l} {h_{i} = \left\| \frac{\partial\mathbf{x}}{\partial x_{i}^{\prime}} \right\|.} \end{array}$$

### d.
定义一个函数 `gradient(f)`，用于计算函数 `f: ℝ³→ℝ` 在球坐标中的梯度：

$$\begin{array}{l} {\mathbf{\nabla}f = \left( \frac{1}{h_{i}}\frac{\partial f}{\partial x_{i}^{\prime}} \right)_{i = 1}^{3}\ .} \end{array}$$

### e.
同样地，定义球坐标中的拉普拉斯算子：

$$\begin{array}{l} {\Delta f = \sum\limits_{i = 1}^{3}\frac{1}{J}\frac{\partial}{\partial x_{i}^{\prime}}\left( \frac{J}{h_{i}^{2}}\frac{\partial f}{\partial x_{i}^{\prime}} \right)\quad\text{where}\quad J = \prod\limits_{i = 1}^{3}h_{i}\ .} \end{array}$$

### f.
找到方程 `ΔG=0` 在 ℝ³∖{0} 中的径向解（即仅依赖于变量 `r` 的解）。

*提示：查看函数* `dsolve` *的文档以求解微分方程。*

### g.
确定积分常数必须满足的方程，以便上述解在笛卡尔坐标中满足：

$$\begin{array}{l} {\lim\limits_{|\mathbf{x}| \rightarrow \infty}G(\mathbf{x}) = 0\quad\text{and}\quad\Delta G(\mathbf{x}) = \delta(\mathbf{x})\ .} \end{array}$$

*提示：我们必须将两个条件转换为球坐标。第一个条件在球坐标中表示为：*

$$\begin{array}{l} {\lim\limits_{r \rightarrow \infty}G(r) = 0\ ,} \end{array}$$

第二个条件等价于：

$$\begin{array}{l} {\lim\limits_{r \rightarrow 0}\int_{0}^{\pi}\int_{0}^{2\pi}\left( \mathbf{\nabla}G(r) \cdot \mathbf{e}_{r} \right)\ J(r,\theta,\varphi)\ d\varphi d\theta = 1\ .} \end{array}$$

### h.
求解关于积分常数的方程，并将其代入 `ΔG=0` 的径向解中，以获得球坐标中拉普拉斯算子的格林函数的表达式。最后，确定 ℝ³ 中笛卡尔坐标中拉普拉斯算子的格林函数 `G`。

### i.
!! 设 `g: ℝ³→ℝ` 是一个光滑函数，具有紧支集，并且关于垂直轴旋转不变。确定方程解在大距离处的渐近行为：

$$\begin{array}{l} {\Delta f(\mathbf{x}) = g(\mathbf{x})\ } \end{array}$$

直到二阶，即递减为 `|x|^(−1)` 和 `|x|^(−2)` 的项。

*提示：解由格林公式给出：*

$$\begin{array}{l} {f(\mathbf{x}) = \int_{\mathbb{R}^{3}}G(\mathbf{x} - \mathbf{x}_{0})g(\mathbf{x}_{0})\ d^{3}\mathbf{x}_{0} = \int_{B_{R}}G(\mathbf{x} - \mathbf{x}_{0})g(\mathbf{x}_{0})\ d^{3}\mathbf{x}_{0}\ ,} \end{array}$$

*其中 R 的选择使得 g 的支集包含在 B[R] 中。要计算此积分的渐近展开，第一步是将* `G(x−x[0])` *转换为* `x` *和* `x[0]` *的球坐标。由于 g 关于垂直轴旋转不变，因此在球坐标中 g 与 φ 无关，并由* `g(r,θ)` *给出。第二步是将积分转换为球坐标中的三重积分，对* `r[0]`、`θ[0]` *和* `φ[0]` *进行积分。第三步是计算被积函数在* `r→∞` *时的渐近展开，直到二阶。最后，由于* `r[0]`、`θ[0]` *和* `φ[0]` *是有界的，因此积分与渐近展开可交换，最终结果由渐近展开的两项的单独积分给出。*

## 解答

## 解答 8.1 SymPy 入门

只需定义符号，然后使用 `solve` 函数求解方程：

```
a,b,c,d = sp.symbols("a b c d")
sp.solve(a*x**2+b*x+c,x)
sp.solve(a*x**3+b*x**2+c*x+d,x)
```

你的选择：

```
(sp.pi**2/4).evalf()
sp.N(sp.pi**2/4)
```

有理数使用 `Rational` 函数定义，然后计算到 50 位小数：

```
frac = sp.Rational(43609, 999)
frac.evalf(50)
```

有两种可能性：





## 解答 8.2 应用

```python
expr = sp.simplify(((1+sp.I*sp.sqrt(3))/(1+sp.I))**20)
(sp.re(expr),sp.im(expr))
expr.as_real_imag()
```

函数`diff`允许符号化地计算符号表达式的导数：

```python
sp.diff(x*sp.exp(x**x**x),x)
```

可以计算定积分或不定积分：

```python
I1 = sp.integrate(x**5*sp.sin(x),x)
I2 = sp.integrate(sp.sin(x**2), (x,0,sp.oo))
```

注意，在`SymPy`中，无穷大由符号`oo`表示。

请求表达式的极限：

```python
L1 = sp.limit(sp.sin(x)/x, x, 0)
L2 = sp.limit(sp.sin(1/x), x, 0)
L3 = sp.limit((5*x**2+3*x+2*y)/(y*(x-4)*(x-y)),x,sp.oo)
```

极限或渐近展开使用`series`函数计算：

```python
S1 = sp.series(sp.tan(x), x, 0, 10)
S2 = sp.series((1+1/x)**x, x, sp.oo, 5)
```

首先，我们需要构造符号矩阵，然后计算其特征值：

```python
M = sp.Matrix([[1,a,0],[a,2,a],[0,a,3]])
M.eigenvals()
```

注意，特征值的重数也会被返回。

## 解答 8.2 应用

一种方法是计算`123!`，然后将其转换为字符串以计算零的个数：

```python
fact = sp.factorial(123)
str(fact).count('0')
```

发现有 42 个零。

定义问题的变量和方程：

```python
r = sp.Symbol("r", real=True, positive=True) #   radius
h = sp.Symbol("h", real=True, positive=True) #   height
V = sp.Symbol("V", real=True, positive=True) #   volume
volume = sp.pi*r**2*h # volume of the cylinder
surface = 2*sp.pi*r**2 + 2*sp.pi*r*h # area of the cylinder
```

第一步是从第一个方程中消去`h`，并将其替换为`V`代入第二个方程：

```python
solh = sp.solve(volume-V,h)[0]
S = surface.subs(h,solh)
```

最后，我们需要最小化`S`关于`r`的函数，并求解`r`：

```python
rmin = sp.solve(sp.diff(S,r),r)[0]
sp.solve(rmin.subs(V,volume)-r,r)
```

因此，固定体积下最小面积的圆柱体满足$r = \frac{h}{2}$。

函数`f`由方程两边的差构成：

$$\begin{array}{l} {f(x,y) = \arctan(x) + \arctan(y) - \arctan\left( \frac{x + y}{1 - xy} \right)\ ,} \end{array}$$

定义在所有满足$xy \neq 1$的$x, y \in \mathbb{R}$上。通过对$f$关于$x$求偏导：

```python
x = sp.Symbol("x", real=True)
y = sp.Symbol("y", real=True)
f = sp.atan(x) + sp.atan(y) - sp.atan((x+y)/(1-x*y))
sp.simplify(sp.diff(f,x))
```

我们得到后者在其定义域上为零。对于任何固定的$y \in \mathbb{R}$，由于$f(0, y) = 0$且$f(x, y)$在$xy < 1$时关于$x$连续可微且导数为零，因此对于$xy < 1$，$f(x, y) = 0$，证明结束。

第一步是定义方程的右边，记为$\Theta$：

```python
T = 12*sp.atan(sp.Rational(1,38)) +
    20*sp.atan(sp.Rational(1,57)) \
    + 7*sp.atan(sp.Rational(1,239)) +
    24*sp.atan(sp.Rational(1,268))
```

为了保持表达式的符号特性，必须使用`Rational`函数，否则`1/38`会被 Python 直接计算为浮点数。第二步是对$\Theta$应用正切函数，并使用`expand_trig`进行化简：

```python
sp.expand_trig(sp.tan(T))
```

这表明$\tan(\Theta) = 1$。这个最后的方程有无穷多个解，但验证$0 < \Theta < \frac{\pi}{2}$：

```python
0 < T < sp.pi/2
```

那么由于正切函数在$\rbrack 0,\frac{\pi}{2}\lbrack$上是双射的，所以$\Theta = \arctan(1) = \frac{\pi}{4}$。

一种方法是在指定区域上对常数函数 1 进行积分：

```python
x,y,z = sp.symbols("x y z")
sp.integrate(1,(z,x**2+y**2,2*x**2+4*x*y+6*y**2),(y,-5,5),(x,-4,4))
```

我们定义函数`f`，然后定义对应于$n \geq 1$的符号，以计算定义傅里叶系数的积分：

```python
x = sp.Symbol("x", real=True)
n = sp.Symbol("n", integer=True, positive=True)
f = abs(sp.sin(x))
a0 = sp.integrate(f,(x,-sp.pi,sp.pi))/(2*sp.pi)
an = sp.integrate(f*sp.cos(n*x),(x,-sp.pi,sp.pi))/sp.pi
bn = sp.integrate(f*sp.sin(n*x),(x,-sp.pi,sp.pi))/sp.pi
sp.simplify((a0,an,bn))
```

## 解答 8.3 欧拉猜想

由于假设$n \geq 2$，那么必然有$n \geq k$。

列表推导式允许计算五次幂的和：

```python
sum([i**5 for i in [27,84,110,133]]) == 144**5
```

最简单的方法是使用集合推导式：

```python
def powers(bmax,k):
    return {i**k for i in range(1,bmax+1)}
```

如果我们想找到$k=3$的反例，那么必然有$n=2$。所以，我们只需要测试两个整数$a_1$和$a_2$的所有组合：

```python
def check3(bmax):
    out = set()
    integers3 = powers(bmax,3)
    for a1 in range(1,bmax+1):
        for a2 in range(a1,bmax+1):
            s = a1**3 + a2**3
            if s in integers3:
                out.add(s)
    return out
```

对于$b \leq 144$，这给出一个空集：

```python
check3(144)
```

思路是创建一个递归函数，将新情况添加到输出列表中：

```python
def combinations(lst,n):
    if n==1:
        return [(i,) for i in lst]
    else:
        out = []
        for l in combinations(lst,n-1):
            for i in lst:
                if i >= l[-1]: out.append(l+(i,))
        return out
```

例如：

```python
combinations([1,2,3,4],2)
```

只需迭代组合：

```python
def test(bmax,n,k):
    out = set()
    p = powers(bmax,k)
    for c in combinations(range(1,bmax+1),n):
        s = sum([i**k for i in c])
        if s in p:
            out.add(c)
    return out
```

对于$k=3, 4$，我们没有找到解：

```python
test(144,2,3) | test(144,2,4) | test(144,3,4)
```

对于$k=5$，我们找到了预期的解：

```python
test(144,2,5) | test(144,3,5) | test(144,4,5)
```

注意，可以通过对`powers(bmax,k)`而不是整数进行组合来稍微提高此算法的性能。此算法将所有组合存储在内存中，但使用`itertools`的`combinations_with_replacement`函数可以摆脱这个问题。

思路是遍历所有$a_1 \leq a_2$的值，并测试键是否已经存在：

```python
def sum2(bmax,k):
    out = dict()
    for i in range(0,bmax+1):
        for j in range(i,bmax+1):
            s = i**k + j**k
            # this should never happen, otherwise the
            # dictionary is not uniquely defined
            if s in out: raise ValueError("Dictionary not unique")
            out[s] = (i,j)
    del out[0] # remove 0:(0,0) from the dictionary
    return out
```

对于$k=5$，字典似乎是唯一定义的：

```python
sum2(300,5)
```

而对于$k=3$，则不是：

```python
sum2(300,3)
```

注意，对于$k=5$和任何`bmax`值，字典的唯一定义是一个开放的数学问题。

重要的是只遍历一次`sum2(bmax,5)`，并测试差值是否属于`sum2(bmax,5)`：

```python
def test5(bmax):
    # list of counter-examples
    out = set()
    # dictionary of the sum of two 5th power
    s2 = sum2(bmax,5)
    # loop on the 5th powers
    for p in powers(bmax,5):
        for s in s2:
            if p - s in s2:
                # sort the counter-example values
                l = sorted(s2[s] + s2[p-s])
                out.add(tuple(l))
    return out
```

这使我们发现了第二个反例：

```python
test5(300)
```

由下式给出：

$$\begin{array}{l} {54^{5} + 168^{5} + 220^{5} + 266^{5} = 288^{5}\ .} \end{array}$$

注意，可以通过预先对`sum2(bmax,5)`的结果进行排序来优化此代码，以便在不再有用时退出循环。




## 解 8.4 病态函数

我们定义变量、级数项以及前一百项的和：

```python
x = sp.Symbol("x")
k = sp.Symbol("k")
g = sp.summation(sp.sin(k**2*x)/k**5, (k,1,100))
```

注意，使用 `summation` 函数而不是 `Sum` 很重要，后者会保持求和的符号形式。为了以图形方式表示函数 `g`，如 图 8.2 所示：

![函数 g 在 [0,1] 上的图形表示：该函数看起来是一个平滑的递增函数。](images/fig8_2.jpg)

图 8.2 函数 `g` 的图像。

```python
sp.plot(g,(x,0,1), ylabel=r"$g(x)$")
```

误差的上界为：

$$\begin{array}{l} {|f(x) - g(x)| \leq \left| \sum\limits_{k = 101}^{\infty}\frac{\sin(k^{2}x)}{k^{5}} \right| \leq \sum\limits_{k = 101}^{\infty}\frac{1}{k^{5}} \leq \int_{100}^{\infty}\frac{1}{k^{5}}dk \leq 2.5 \times 10^{- 9}\ ,} \end{array}$$

因此 `g` 似乎是 `f` 的一个非常好的近似。

只需使用 SymPy 求导并绘图即可得到 图 8.3：

![左侧是函数 g 的导数的图形表示：导数递减且看起来不太平滑。右侧是 g 的二阶导数的表示：二阶导数高度振荡，看起来一点也不平滑。](img/fig8_3.jpg)

图 8.3 函数 `g` 的导数图像。一阶导数看起来仍然规则，而二阶导数看起来不连续。

```python
gp = sp.diff(g,x)
gpp = sp.diff(gp,x)
sp.plot(gp,(x,0,1), ylabel=r"$g^{\prime}(x)$")
sp.plot(gpp,(x,0,1), ylabel=r"$g^{\prime\prime}(x)$")
```

结论是 `g'` 似乎是连续的，而 `g''` 则不是。

由于定义 `f` 的级数是一致收敛的，因此 `f` 是连续的。通过逐项形式求导：

$$\begin{array}{l} {f^{\prime}(x) = \sum\limits_{k = 1}^{\infty}\frac{\cos(k^{2}x)}{k^{3}}\ ,} \end{array}$$

并且由于该级数一致收敛，因此 `f` 是连续可导的，其导数由上述级数给出。再次形式求导：

$$\begin{array}{l} {f^{\prime\prime}(x) = \sum\limits_{k = 1}^{\infty}\frac{- \sin(k^{2}x)}{k}\ .} \end{array}$$

然而，该级数不是一致收敛的，因为它甚至对所有 `x` 值都不收敛（例如取 $x = \frac{\pi}{2}$）。因此，`f'` 不可微。

## 解 8.5 拉普拉斯算子的格林函数 (!)

首先，我们需要定义笛卡尔坐标的符号 `x,y,z`：

```python
x, y, z = sp.symbols("x y z", real=True)
xyz = [x,y,z]
```

然后是球坐标的符号：

```python
r, t, p = sp.symbols(r"r \theta \varphi", real=True,
    positive=True)
rtp = [r,t,p]
```

通过字典定义球坐标：

```python
coords = {x: r*sp.cos(p)*sp.sin(t), y: r*sp.sin(p)*sp.sin(t),
    z: r*sp.cos(t)}
```

编写一个将表达式转换为球坐标的函数非常容易：

```python
def to_spherical(expr):
    return sp.simplify(expr.subs(coords))
```

为此，有必要反转定义球坐标的方程。由于角度的多解性，SymPy 很难单独正确地解出这些方程。理想情况下，只需这样做：

```python
eqn = [i-v for i,v in coords.items()]
inversecoords = sp.solve(eqn, rtp, dict=True)[0]
```

不幸的是，根据 SymPy 的版本，这要么给出一个仅对 `x` 和 `y` 的某些符号正确的解，要么根本不给出答案。第一步是解最后一个方程求 `θ`：

```python
sol_t = sp.solve(eqn[2], t, dict=True)
```

然后选择位于区间 [0, *π*] 内的解：

```python
inversecoords = sol_t[1]
```

第二步是将此解代入前两个方程并求解 `r` 和 `φ`：

```python
eqn12 = [sp.simplify(e.subs(inversecoords)) for e in
    eqn[0:2]]
sol_rphi = sp.solve(eqn12, (r,p), dict=True)
inversecoords.update(sol_rphi[0])
```

注意，为 `φ` 返回的解是唯一解，该解仅对 `x` > 0 正确。为了获得角度 `φ` 的正确解，思路是先求解 `cos(φ)` 和 `sin(φ)`：

```python
sol_cosp_sinp = sp.solve([e.subs({r:sol_rphi[0][r]}) for e in
    eqn12], (sp.cos(p),sp.sin(p)), dict=True)
```

然后使用 `atan2` 函数手动求解：

```python
sol_p = sp.atan2(sp.cos(p),sp.sin(p)).subs(sol_cosp_sinp[0])
```

最后一步是创建一个简化规则：

```python
a,b,c = map(sp.Wild, "abc")
sol_p = sol_p.replace(sp.atan2(b/a,c/a), sp.atan2(b,c))
inversecoords[p] = sol_p
```

最终获得逆坐标：

```python
inversecoords = {k: v.subs(inversecoords) for k,v in
    inversecoords.items()}
inversecoords
```

结果应为：

$$\begin{array}{l} {\left\{ \theta:{acos}\left( \frac{z}{\sqrt{x^{2} + y^{2} + z^{2}}} \right),\ \varphi:{atan_{2}}(x,y),\ r:\sqrt{x^{2} + y^{2} + z^{2}} \right\}.} \end{array}$$

因此，将球坐标表达式转换为笛卡尔坐标的函数与执行相反操作的函数相同：

```python
def to_cartesian(expr):
    return sp.simplify(expr.subs(inversecoords))
```

例如，测试它：

```python
to_cartesian(r*sp.sin(t))
```

第一步是计算雅可比矩阵 $\frac{\partial x_{j}}{\partial x_{i}^{\prime}}$。

```python
Jac = [[sp.diff(c,v) for c in coords.values()] for v in rtp]
sp.Matrix(Jac)
```

这允许我们定义比例因子：

```python
h = [sp.Matrix(line).norm() for line in Jac]
```

为了简化它们，我们必须告诉 SymPy `sin(θ) ≥ 0`：

```python
assumption = sp.Q.positive(sp.sin(t))
h = [sp.refine(sp.simplify(i), assumption) for i in h]
```

另一种方法是取度量对角线元素的根：

```python
metric = [[sum([sp.diff(c,v)*sp.diff(c,w) for c in
    coords.values()]) for v in rtp] for w in rtp]
metric = sp.simplify(sp.Matrix(metric))
```

根据比例因子定义的梯度：

```python
def gradient(expr):
    gradient = [sp.diff(expr,v)/h[i] for i,v in
        enumerate(rtp)]
    return sp.simplify(sp.Matrix(gradient))
```

测试此函数：

```python
f = sp.Function("f")(r,t,p)
gradient(f)
```

对于拉普拉斯算子，我们首先计算因子 `h[i]` 的乘积以应用定义：

```python
J = sp.prod(h)
def laplacian(expr):
    laplacian =
        1/J*sum([sp.diff(J/(h[i]**2)*sp.diff(expr,v),v) for
        i,v in enumerate(rtp)])
    return sp.expand(sp.simplify(laplacian))
```

验证结果是否正确：

```python
f = sp.Function("f")(r,t,p)
laplacian(f)
```

我们需要定义一个仅依赖于径向变量 `r` 的函数，然后计算其拉普拉斯算子：

```python
G_radial = sp.Function("G")(r)
equation = laplacian(G_radial)
```

最后，`dsolve` 函数允许求解这个常微分方程：

```python
G_sol = sp.dsolve(equation, G_radial)
```

第一个条件很容易转换为球坐标：

```python
cond1 = sp.limit(G_sol.rhs, r, sp.oo)
```

第二个条件在分布意义上等价于：

$$\begin{array}{l} {\lim\limits_{\varepsilon \rightarrow 0}\int_{B_{\varepsilon}}\Delta G(\mathbf{x})\ d^{3}\mathbf{x} = 1\ ,} \end{array}$$

其中 `B[ε]` 表示以原点为中心、半径为 `ε` 的 ℝ³ 球。通过对左边进行分部积分：



$$\begin{array}{l} {\lim\limits_{\varepsilon \rightarrow 0}\int_{\partial B_{\varepsilon}}\mathbf{\nabla}G(\mathbf{x}) \cdot \mathbf{n}\ d^{3}\mathbf{x} = 1\ ,} \end{array}$$

最后，将这个积分用球坐标表示：

$$\begin{array}{l} {\lim\limits_{\varepsilon \rightarrow 0}\int_{0}^{\pi}\int_{0}^{2\pi}\left( \mathbf{\nabla}G(\varepsilon) \cdot \mathbf{e}_{r} \right)\ J(\varepsilon,\theta,\varphi)\ d\varphi d\theta = 1\ .} \end{array}$$

由于在这个最终表达式中 `ε` 可以被 `r` 替换，我们定义球坐标下的表面法向量，然后计算球坐标下的积分，最后求极限：

```python
normal = sp.Matrix([1,0,0])
integral = sp.integrate(normal.dot(gradient(G_sol.rhs))⁎J,
 ↪  (t,0,sp.pi), (p,0,2⁎sp.pi))
cond2 = sp.limit(integral, r, 0) - 1
```

只需解由前两个条件给出的方程即可：

```python
constants = sp.solve([cond1, cond2], [sp.Symbol('C1'),
 ↪  sp.Symbol('C2')])
```

然后将解代入：

```python
G_spherical = G_sol.rhs.subs(constants)
```

为了获得笛卡尔坐标下的格林函数，我们使用之前定义的函数：

```python
G = to_cartesian(G_spherical)
```

首先，我们定义一组新的笛卡尔坐标 `x`[0] 和球坐标 (`r`[0], *θ*[0], *φ*[0])：

```python
x0, y0, z0 = sp.symbols("x_0 y_0 z_0", real=True)
xyz0 = [x0,y0,z0]
r0, t0, p0 = sp.symbols(r"r_0 \theta_0 \varphi_0", real=True,
 ↪  positive=True)
rtp0 = [r0,t0,p0]
coords0 = {i.subs({x:x0, y:y0, z:z0}): v.subs({r:r0, t:t0,
 ↪  p:p0}) for i,v in coords.items()}
inversecoords0 = {i.subs({r:r0, t:t0, p:p0}): v.subs({x:x0,
 ↪  y:y0, z:z0}) for i,v in inversecoords.items()}
```

然后，我们定义格林函数 `G`(**x** − **x**[0]) 并将其转换为球坐标：

```python
green_cartesian = G.subs({x: x-x0, y:y-y0, z:z-z0})
green_spherical =
 ↪  sp.simplify(green_cartesian.subs(coords).subs(coords0))
```

进行渐近展开：

```python
serie = sp.series(green_spherical, r, sp.oo, 3)
```

然后，我们定义一个仅依赖于 `r`[0] 和 `θ`[0] 的函数 `g` 以及因子 `J`(`r`[0], *θ*[0], *φ*[0])：

```python
g = sp.Function("g")(r0,t0)
J0 = J.subs({r:r0, t:t0, p:p0})
```

计算随 `r`^(−1) 递减的一阶渐近项：

```python
int1 = serie.coeff(r,-1)
asy1 = sp.integrate(int1⁎g⁎J0, (p0,0,2⁎sp.pi))
sp.expand(asy1)
```

同理，计算随 `r`^(−2) 递减的二阶渐近项：

```python
int2 = serie.coeff(r,-2)
asy2 = sp.integrate(int2⁎g⁎J0, (p0,0,2⁎sp.pi))
sp.trigsimp(sp.expand(asy2), method='combined')
```

因此，最终结果可以用数学形式写为：

$$\begin{array}{l} {f(r,\theta,\varphi) = \frac{M_{0}}{r} + \frac{M_{1}\cos(\theta)}{r^{2}} + O\left( \frac{1}{r^{3}} \right)\ ,} \end{array}$$

其中 `M`[0] 和 `M`[1] 是由以下公式给出的实数：

$$\begin{array}{ll} M_{0} & {= \frac{- 1}{2}\int_{0}^{\infty}\int_{0}^{\pi}g(r,\theta)r^{2}\sin(\theta)\ d\theta dr\ ,} \\ M_{1} & {= \frac{- 1}{4}\int_{0}^{\infty}\int_{0}^{\pi}g(r,\theta)r^{3}\sin(2\theta)\ d\theta dr\ .} \end{array}$$

最后这两个实数也可以在笛卡尔坐标下计算：

```python
car = [sp.simplify(asy/J0/g/(4⁎sp.pi)) for asy in [asy1,
 ↪  asy2]]
[x.subs(inversecoords0).subs(inversecoords) for x in car]
```

其数学形式为：

$$\begin{matrix} M_{0} & {= \frac{- 1}{8\pi}\int_{\mathbb{R}^{3}}g(\mathbf{x})\ d^{3}\mathbf{x}\ ,} & M_{1} & {= \frac{- 1}{8\pi}\int_{\mathbb{R}^{3}}x_{3}\ g(\mathbf{x})\ d^{3}\mathbf{x}\ .} \end{matrix}$$

# 第 9 章 求根

DOI: [10.1201/9781003565451-9](https://doi.org/10.1201/9781003565451-9)

本系列练习的目标是近似地确定函数的根，特别是通过牛顿法。这尤其有助于找到非线性方程的近似解。这种方法从数值和解析的角度来看都是基础性的。

## 涵盖的概念

*   一维和多维牛顿法

*   雅可比矩阵

*   牛顿法吸引子

*   分形集

*   并行化优化

*   非线性微分方程

*   有限差分

## 练习

## 练习 9.1 一维牛顿法

在一维情况下，牛顿法用于寻找单个方程的近似解。该方程可以写成一般形式 `F(x) = 0`，其中 `F` : ℝ → ℝ 是一个相当规则的函数；因此，目标是找到函数 `F` 的一个零点。方程 `F(x) = 0` 等价于（如果 `F'(x) ≠ 0`）方程 `G(x) = x`，其中 `G` 是由以下公式定义的函数：

$$\begin{array}{l} {G(x) = x - \frac{F(x)}{F^{\prime}(x)}\ .} \end{array}$$

牛顿法就是寻找 `G` 的一个不动点，即通过连续迭代求解 `G(x) = x`：

$$\begin{array}{l} {x_{i + 1} = G(x_{i}) = x_{i} - \frac{F(x_{i})}{F^{\prime}(x_{i}),}} \end{array}$$

从一个初始值 `x`[0] ∈ ℝ 开始。当序列 (`x`[*i*])[*i* ∈ ℕ] 收敛时，极限 `x` 是 `G(x) = x` 的解，因此也是 `F(x) = 0` 的解。

*   **a.** 编写一个函数 `newton1d(F, DF, x0, eps=1e-10, N=1000)`，给定函数 `F`、其导数 `F'` 和初始值 `x`[0]，计算牛顿迭代直到 |`F(x[i])`| < `ε` 并返回 `x[i]`。如果 `N` 次迭代不足以达到此收敛标准，则返回错误。

*   **b.** 使用上面定义的函数，找到方程 `e^(-x) = x` 的一个近似解。

    *答案：解近似为* `x` = 0.56714。

*   **c.** 不使用函数 `sqrt`、`log` 或分数幂，定义一个函数 `root(x,n)` 来计算 $\sqrt[n]{x}$。

    有时，函数 `F` 的导数无法解析计算，因此需要数值近似：

    $$\begin{array}{l} {F^{\prime}(x_{i}) \approx \frac{F(x_{i}) - F(x_{i - 1})}{x_{i} - x_{i - 1}},} \end{array}$$

    这引出了割线法：

    $$\begin{array}{l} {x_{i + 1} = x_{i} - F(x_{i})\frac{x_{i} - x_{i - 1}}{F(x_{i}) - F(x_{i - 1})} = \frac{x_{i - 1}F(x_{i}) - x_{i}F(x_{i - 1})}{F(x_{i}) - F(x_{i - 1})},} \end{array}$$

    其中必须选择 `x`[0] 和 `x`[1]。

*   **d.** 编写一个方法 `secant1d(F, x0, x1, eps=1e-10, N=1000)` 实现割线法，并在前面的例子上进行测试。

## 练习 9.2 多维牛顿法

一维牛顿法很容易推广到多维情况，用于求解形式为 `F(x) = 0` 的方程，其中 `F` : ℝ^(*n*) → ℝ^(*n*) 是一个相当规则的函数。从概念上讲，该方法是相同的：方程 `F(x) = 0` 等价于 `G(x) = x`，其中函数 `G` 定义为：

$$\begin{array}{l} {G(\mathbf{x}) = \mathbf{x} - \left( F^{\prime}(\mathbf{x}) \right)^{- 1}F(\mathbf{x}),} \end{array}$$

其中 `F'(x)` 表示 `F` 在 `x` 处的 *n* × *n* 雅可比矩阵。因此，牛顿迭代写为：

$$\begin{array}{l} {\mathbf{x}_{i + 1} = \mathbf{x}_{i} - \left( F^{\prime}(\mathbf{x}_{i}) \right)^{- 1}F(\mathbf{x}_{i}).} \end{array}$$

*   **a.** 编写一个函数 `newton(F, DF, x0, eps=1e-12, N=10000)` 实现多维牛顿法。

    *提示：为了获得最佳性能，不应求逆雅可比矩阵，而应求解以* `F(x[i])` *为右端项的线性系统。*

*   **b.** 使用前面的函数求解以下方程组：

    $$\begin{matrix} {\cos(x)} & {= \sin(y)\ ,} & e^{- x} & {= \cos(y)\ .} \end{matrix}$$

    *答案：一个解近似为* `x` = 0.58853 和 `y` = 0.98226。

## 练习 9.3 牛顿法吸引子

本练习的目标是使用牛顿法在复平面上求解方程 `z³ = 1`，并分析根据初始点 `z`[0] 的选择，该方法将收敛到三个单位根中的哪一个。



## 练习 9.3 牛顿法吸引子

*   **a.** 如有必要，调整函数 `newton1d` 使其也适用于复数，并测试它从不同的 `z[0]` 值求解 *z*³ = 1。

*   **b.** 对于每个 `z[0]` ∈ {*x*[0] + *i**y*[0] : *x*[0] ∈ [−3, 3] and *y*[0] ∈ [−3, 3]}，确定牛顿法将收敛到哪个单位根。如图 9.1 所示，将该集合图形化表示。

    ![牛顿法收敛的图形表示，初始值的实部在水平轴上，虚部在垂直轴上。有三种颜色，具有三重对称性，每种颜色区域都像一个楔形，但颜色之间的界面是分形的。](img/fig9_1.jpg)

    图 9.1 牛顿法收敛的图形表示，作为初始值 `z[0]` 的函数。

    *提示：NumPy 的* `meshgrid` *函数可用于构建对应于* `z[0]` *集合的矩阵。*

*   **c.** ! 上述方法的缺点是需要依次计算每个 `z[0]` 的值，这使得评估相当缓慢。提出一种新的实现方式，允许使用 NumPy 索引并行计算所有 `z[0]` 的值。

    *提示：为了进一步加速该方法，* *F*(*z*) = *z*³ − 1 *的牛顿迭代可以手动计算：*

    $$\begin{array}{l} {z_{n + 1} = \frac{1}{3z_{n}^{2}} + \frac{2z_{n}}{3}\ .} \end{array}$$

## 练习 9.4 非线性微分方程 (!!)

目标是在区间 [0, 2*π*] 上求解具有边界条件的以下微分方程：

$$\begin{matrix} {u^{\prime\prime}(x) + u^{3}(x)} & {= \sin(x)\ ,} & {u(0)} & {= u(2\pi) = 0\ ,} \end{matrix}$$

该方程是非线性薛定谔方程的简化模型。

使用的方法是有限差分法，即在点 $x_{n} = \frac{2\pi n}{N}$（*n* = 0, 1, …, *N*）处寻找 *u* 的值。未知数是数字 `u[n]` = *u*(*x*[*n*])，并形成一个维度为 *N* + 1 的向量。有限差分法通过以下方式近似二阶导数：

$$\begin{array}{l} {u^{\prime\prime}(x) \approx \frac{u(x + h) - 2u(x) + u(x - h)}{h^{2}}\ ,} \end{array}$$

当 *h* 很小时。取 $h = \frac{2\pi}{N}$，则：

$$\begin{array}{l} {u^{\prime\prime}(x_{n}) \approx \frac{u_{n + 1} - 2u_{n} + u_{n - 1}}{h^{2}}\ ,} \end{array}$$

因此，初始方程近似为：

$$\begin{matrix} {\frac{u_{n + 1} - 2u_{n} + u_{n - 1}}{h^{2}} + u_{n}^{3}} & {= \sin(x_{n})\ ,} & u_{0} & {= u_{N} = 0\ ,} \end{matrix}$$

对于 *n* = 1, 2, …, *N* − 1。该方程可以看作是 *F*(**u**) = 0 类型的方程，其中 **u** = (*u*[*n*])[*n* = 0]^(*N* + 1)，因此可以通过牛顿法求解。

*   **a.** 证明以下近似：

    $$\begin{array}{l} {u^{\prime\prime}(x) = \frac{u(x + h) - 2u(x) + u(x - h)}{h^{2}} + O(h^{2})\quad\text{as}\quad h \rightarrow 0\ .} \end{array}$$

    *提示：使用泰勒定理。*

*   **b.** 定义一个向量 `x`，表示 [0, 2*π*] 中 *N* + 1 个均匀分布的点，以及 `h` 表示点之间的距离，例如 *N* = 200。

*   **c.** 定义一个函数 `F(u)`，表示函数 *F* : ℝ^(*N* + 1) → ℝ^(*N* + 1)，允许将近似方程写成 *F*(**u**) = 0 的形式。

    *提示：为了获得快速实现，必须使用 NumPy 切片而不是循环来构建* `F`。

*   **d.** 定义一个函数 `DF(u)`，表示前一个函数的雅可比矩阵。

    *提示：雅可比矩阵是* *F*(**u**) = *F*(*u*[0], *u*[1], …, *u*[*N*]) *相对于* **u** = (*u*[0], *u*[1], …, *u*[*N*]) *的导数，即：*

    $$\begin{array}{l} {F^{\prime}(\mathbf{u}) = \begin{pmatrix} {\partial_{0}F(\mathbf{u})} & {\partial_{1}F(\mathbf{u})} & {\partial_{2}F(\mathbf{u})} & \cdots & {\partial_{N - 1}F(\mathbf{u})} & {\partial_{N}F(\mathbf{u})} \end{pmatrix}\ ,} \end{array}$$

    并且可以手动显式计算。

*   **e.** 使用之前定义的 `newton` 函数计算方程的近似解。通过改变初始值，是否可能找到其他解？

    *提示：尝试使用初始数据* *u*0 = (1 + *k*)sin (*k**x*)（*k* = 1, 2, 3, 4）作为牛顿法的起点。

## 解答

## 解答 9.1 一维牛顿法

为了防止牛顿法不收敛时创建无限 while 循环，最简单的方法是使用 for 循环，即使必须在达到收敛时退出它：

```python
def newton1d(F, DF, x0, eps=1e-12, N=10000):
    x = x0
    for i in range(N):
        # calculate F(x) and DF(x)
        Fx = F(x)
        DFx = DF(x)
        # test if the precision is sufficient
        if abs(Fx) < eps:
            return x
        # test that the derivative is not too small
        if abs(DFx) < eps:
            raise Exception(f"Derivative DF = {DFx} too small")
        # otherwise Newton's iteration
        x -= Fx/DFx
    # if the loop ends, one has not converged (yet)
    raise Exception(f"The error after {N} iterations is {abs(Fx)} > {eps}")
```

方程 *e*^(−*x*) = *x* 可以写成 *F*(*x*) = 0 的形式，其中 *F*(*x*) = *e*^(−*x*) − *x*：

```python
import math
F = lambda x: math.exp(-x)-x
DF = lambda x: -math.exp(-x)-1
newton1d(F, DF, 1)
```

只需用牛顿法求解方程 *t*^(*n*) = *x*：

```python
def racine(x,n):
    F = lambda t: t**n - x
    DF = lambda t: n*t**(n-1)
    return newton1d(F, DF, x)
```

测试：

```python
[racine(17,i) for i in range(1,17)]
```

元组的赋值允许摆脱临时变量：

```python
def secant1d(F, x0, x1, eps=1e-12, N=10000):
    x_ = x0 # old x
    x = x1 # new x
    for i in range(N):
        # calculate F(x)
        Fx = F(x)
        Fx_ = F(x_)
        # test if the precision is sufficient
        if abs(Fx) < eps:
            return x
        # test that the derivative is not too small
        if abs(Fx-Fx_) < eps:
            raise Exception(f"Approximate derivative {Fx-Fx_} too small")
        # otherwise secant iteration
        x, x_ = (x_*Fx - x*Fx_)/(Fx - Fx_), x
    # if the loop ends, one has not converged (yet)
    raise Exception(f"The error after {N} iterations is {abs(Fx)} > {eps}")
secant1d(F, 0, 1)
```

## 解答 9.2 多维牛顿法

选择将 **x** 视为 NumPy 向量，这允许使用 NumPy 线性系统求解器：

```python
import numpy as np
def newton(F, DF, x0, eps=1e-12, N=10000):
    x = x0.copy()
    for i in range(N):
        # calculate F(x) and DF(x)
        Fx = F(x)
        DFx = DF(x)
        # test if the precision is sufficient
        if np.linalg.norm(Fx) < eps:
            return x
        # test that the derivative is not too small
        if np.linalg.norm(DFx) < eps:
            raise Exception(f"Derivative |DF| = {np.linalg.norm(DFx)} too small")
        # solve d = DFx^{-1} Fx then Newton's iteration
        x -= np.linalg.solve(DFx, Fx)
    # if the loop ends, one has not converged (yet)
    raise Exception(f"The error after {N} iterations is {np.linalg.norm(Fx)} > {eps}")
```

前面的方程可以写成 *F*(**x**) = 0，其中：

$$\begin{array}{l} {F(x,y) = \begin{pmatrix} {\cos x - \sin y} \\ {e^{- x} - \cos y} \end{pmatrix}\ ,} \end{array}$$

因此：

$$\begin{array}{l} {F^{\prime}(x,y) = \begin{pmatrix} {- \sin x} & {- \cos y} \\ {- e^{- x}} & {\sin y} \end{pmatrix}\ ,} \end{array}$$

所以：

```python
F = lambda x: np.array([np.cos(x[0]) - np.sin(x[1]),
    np.exp(-x[0]) - np.cos(x[1])])
DF = lambda x: np.array([[-np.sin(x[0]), -np.cos(x[1])],
    [-np.exp(-x[0]), np.sin(x[1])]])
newton(F, DF, np.array([0.,0.]))
```

## 解答 9.3 牛顿法吸引子

之前定义的函数不需要修改：



# 第 9 章 牛顿法

## 解答 9.3 分形

首先，我们定义 `z0` 的集合：

```python
nb = 100
lst = np.linspace(-3,3,nb)
x0, y0 = np.meshgrid(lst,lst)
z0 = x0 + 1j*y0
```

然后，我们构建牛顿迭代的结果集合：

```python
out = z0.copy()
for i in range(nb):
    for j in range(nb):
        out[i,j] = newton1d(F, DF, z0[i,j])
```

最后，使用 Matplotlib，我们表示每个复数的辐角以得到图 9.1：

```python
import matplotlib.pyplot as plt
plt.figure(figsize=(6,6))
plt.title("Newton's method as a function of $z_0$")
plt.xlabel(r"$\Re(z_0)$")
plt.ylabel(r"$\Im(z_0)$")
plt.imshow(np.angle(out), extent=[-3,3,-3,3])
```

结论是，在三个根的每个根的邻域内，牛顿法都能很好地收敛到该根；相反，一旦离某个根太远，牛顿法就会以分形的方式收敛到其中一个或另一个根。

一个与 `z0` 大小相同的数组被依次迭代。为了进一步提高速度，只迭代数组中尚未收敛的元素：

```python
def parallel(z0, eps=1e-12, N=1000):
    z = z0.copy()
    # boolean array of the z that have not diverged
    cond = np.abs(z**3-1) > eps
    # iterations
    for i in range(N):
        # select the z that have not converged
        cond[cond] = np.abs(z[cond]**3-1) > eps
        # terminate when all z have converged
        if cond.any() == False:
            return z
        # Newton's iteration
        z[cond] = 1/(3*z[cond]**2) + 2*z[cond]/3
    # some z have not converged
    raise Exception("Some z have not converged")
```

对于 1000 × 1000 个 `z0` 值，分别依次计算每个 `z0` 的迭代值的方法大约需要 10 秒完成。当前方法计算结果大约需要 0.4 秒：

```python
out = parallel(z0)
```

这可以用来生成高分辨率分形：

```python
# calculate the points
nb = 4000
lst = np.linspace(-3,3,nb)
x0, y0 = np.meshgrid(lst,lst)
z0 = x0 + 1j*y0
out = parallel(z0)
# create the figure with 1 pixel per calculated point
fig = plt.figure(figsize=(nb/100,nb/100))
ax = fig.add_axes([0, 0, 1, 1])
ax.axis('off')
ax.imshow(np.angle(out))
ax.set(xlim=[0, nb], ylim=[nb, 0], aspect=1)
plt.savefig('newton.png', dpi=100, transparent=True)
plt.clf()
```

## 解答 9.4 非线性微分方程 (!!)

根据泰勒定理，

$$\begin{array}{ll} {u(x + h)} & {= u(x) + u^{\prime}(x)h + \frac{1}{2}u^{\prime\prime}(x)h^{2} + \frac{1}{6}u^{\prime\prime\prime}(x)h^{3} + O(h^{4})\ ,} \\ {u(x - h)} & {= u(x) - u^{\prime}(x)h + \frac{1}{2}u^{\prime\prime}(x)h^{2} - \frac{1}{6}u^{\prime\prime\prime}(x)h^{3} + O(h^{4})\ ,} \end{array}$$

因此：

$$\begin{array}{l} {u(x + h) - 2u(x) + u(x - h) = u^{\prime\prime}(x)h^{2} + O(h^{4})\ .} \end{array}$$

这是如何使用 NumPy 的 `linspace` 函数的绝佳示例：

```python
N = 200
x = np.linspace(0,2*np.pi,N+1)
h = x[1]-x[0]
```

从数学上讲，函数 `F` 定义为：

$$\begin{array}{l} {F(\mathbf{u}) = \begin{pmatrix} u_{0} \\ {\frac{u_{0} - 2u_{1} + u_{2}}{h^{2}} + u_{1}^{3} - \sin(x_{1})} \\ {\frac{u_{1} - 2u_{2} + u_{3}}{h^{2}} + u_{2}^{3} - \sin(x_{2})} \\ \vdots \\ {\frac{u_{N - 2} - 2u_{N - 1} + u_{N}}{h^{2}} + u_{N - 1}^{3} - \sin(x_{N - 1})} \\ u_{N} \end{pmatrix}} \end{array}$$

因此其实现方式如下：

```python
def F(u):
    # result
    out = np.zeros_like(u)
    # second order finite difference
    upp = (u[:-2] - 2*u[1:-1] + u[2:])/h**2
    # define F inside the interval
    out[1:-1] = upp + u[1:-1]**3 - np.sin(x[1:-1])
    # force zero on the boundaries of the interval (this
    # should always be the case)
    out[0] = u[0]
    out[-1] = u[-1]
    return out
```

从数学上讲，雅可比矩阵由下式给出：

$$\begin{array}{l} {F^{\prime}(\mathbf{u}) = \begin{pmatrix} 1 & 0 & 0 & 0 & 0 & 0 \\ \frac{1}{h^{2}} & {- \frac{2}{h^{2}} + 3u_{1}^{2}} & \frac{1}{h^{2}} & 0 & 0 & 0 \\ 0 & \frac{1}{h^{2}} & {- \frac{2}{h^{2}} + 3u_{2}^{2}} & \ddots & 0 & 0 \\ 0 & 0 & \ddots & \ddots & \frac{1}{h^{2}} & 0 \\ 0 & 0 & 0 & \frac{1}{h^{2}} & {- \frac{2}{h^{2}} + 3u_{N - 1}^{2}} & \frac{1}{h^{2}} \\ 0 & 0 & 0 & 0 & 0 & 1 \end{pmatrix}} \end{array}$$

因此：

```python
def DF(u):
    # matrix of the second order derivative
    A = -2*np.eye(N+1) + np.eye(N+1,k=1) + np.eye(N+1,k=-1)
    A /= h**2
    # add the nonlinear parts on the diagonal
    A += np.diag(3*u**2)
    # corrections due to boundary conditions
    A[0,0] = 1 ; A[0,1] = 0 ; A[-1,-1] = 1 ; A[-1,-2] = 0
    return A
```

请注意，当 `N` 非常大时，此实现并非最优。实际上，雅可比矩阵是三对角矩阵，因此存储整个矩阵是无用的；存储三条对角线就足够了。这可以使用 SciPy 的 `sparse` 模块中定义的稀疏矩阵来完成。

从牛顿法的初始数据 `u0(x) = 0` 开始，我们找到一个解：

```python
u0 = np.zeros(N+1)
sol = newton(F, DF, u0, eps=1e-8)
plt.plot(x,sol)
```

通过将初始数据更改为 `u0(x) = (1 + k)sin(kx)`，其中 `k = 1, 2, 3, 4`，我们得到如图 9.2 所示的其他解：

```python
plt.figure(figsize=(8,5))
plt.title(r"Solutions of the ODE $u^{\prime\prime} + u³ =
\sin(x)$")
for k in range(1,5):
    u0 = (1+k)*np.sin(k*x)
    sol = newton(F, DF, u0, eps=1e-8)
    plt.plot(x, sol, label = f"{k}")
    plt.xticks([0,np.pi/2, np.pi, 3*np.pi/2,2*np.pi],
    [r'$0$',r'$\frac{\pi}{2}$', r'$\pi$',
    r'$\frac{3\pi}{2}$', r'$2\pi$'])
    plt.xlim([0,2*np.pi])
plt.legend()
```

![非线性微分方程在 [0,2π] 上的前几个解的图形表示。所有解在边界处都消失，第一个解有一个零点，第二个有三个零点，第三个有六个零点，第四个有八个零点，因此振荡越来越剧烈。](images/fig9_2.jpg)

图 9.2 非线性微分方程 `u'' + u³ = 0` 的前几个解。似乎存在离散无穷多个解。

# 第 10 章 概率与统计

DOI: [10.1201/9781003565451-10](https://doi.org/10.1201/9781003565451-10)

第一步，将研究以某个数字开头的数字比例的统计。然后在第二步，将介绍并模拟重要的概率模型，如随机游走、中心极限定理的图示或渗流。

## 涵盖的概念

*   统计与概率

*   随机调和级数

*   随机游走

*   中心极限定理

*   随机向量

*   渗流

*   相变

*   直方图

*   通过编译进行优化

## 练习

### 练习 10.1 随机符号的调和级数

本练习的目标是模拟一个符号随机抽取的调和级数的收敛性。更准确地说，如果 `X[i]` 是一个独立随机变量序列，其值为 −1 或 1，概率均为 $\frac{1}{2}$，那么我们定义部分和：

$$\begin{array}{l} {W_{0} = 0\ ,\qquad\qquad W_{n} = \sum\limits_{i = 1}^{n}\frac{X_{i}}{i}\ ,} \end{array}$$

问题是确定序列 `W[n]` 是否收敛，如果收敛，收敛到什么值。

*   **a.** 编写一个函数 `sign()` 来模拟随机变量 `X[i]`。

*   **b.** 编写一个函数 `simulate(n)`，返回 `(W[0], W[1], …, W[n])` 的一个实现。

*   **c.** 对于不同的实现，例如 `0 ≤ n ≤ 1000`，绘制函数 `n ↦ W[n]` 的图像，并对序列 `W[n]` 的收敛性做出猜想。

*   **d.** ! 对于 `10⁴` 或 `10⁵` 次实现，确定 `W[1000]` 的直方图，以了解极限随机变量的分布规律。

### 练习 10.2 赌徒破产



目标是模拟一个玩抛硬币游戏的赌徒的金额演变过程。每次抛掷，若为正面玩家赢得一欧元，若为反面则输掉一欧元。反面出现的概率记为 `p`，正面出现的概率记为 `q`。特别地，若硬币均匀，则 $p = q = \frac{1}{2}$。

从数学上看，玩家在时间 `i` 拥有的总和 `S[i]` 由一个随机游走给出：

$$\begin{array}{l} {S_{i} = \left\{ \begin{matrix} {0\ ,} & {\text{if}\ S_{i - 1} = 0\ ,} \\ {S_{i - 1} + X_{i}\ ,} & {\text{if}\ S_{i - 1} \geq 1\ ,} \end{matrix} \right.} \end{array}$$

其中 `(X[i])[i]` 是独立的随机变量，其分布为 $\mathbb{P}(X[i] = 1) = p$ 和 $\mathbb{P}(X[i] = -1) = q$。

*   **a.** 编写一个函数 `simulate(p,k,N)`，生成从 `S[0] = k` 开始的长度为 `N` 的过程的一个实现，*即*，返回 `(S[0], S[1], S[2], …, S[N])`。用图形表示几个实现。

*   **b.** 模拟一个从总和 `k` 开始的玩家，直到他输光一切或拥有金额 `n ≥ k` 为止。

*   **c.** 如果 `T` 是游戏停止的时间，*即*，当 `S[T] = 0` 或 `S[T] = n` 时，通过模拟恢复关于平均时间的理论结果：

    $$\begin{array}{l} {\mathbb{E}(T) = \left\{ \begin{matrix} {k(n - k)\ ,} & {\text{if}\ p = q\ ,} \\ {\frac{n}{p - q}\frac{1 - \rho^{k}}{1 - \rho^{n}} - \frac{k}{p - q}\ ,} & {\text{if}\ p \neq q\ ,} \end{matrix} \right.} \end{array}$$

    以及退出位置：

    $$\begin{array}{l} {\mathbb{P}(S_{T} = 0) = \left\{ \begin{matrix} {\frac{n - k}{n}\ ,} & {\text{if}\ p = q\ ,} \\ {\frac{\rho^{k} - \rho^{n}}{1 - \rho^{n}}\ ,} & {\text{if}\ p \neq q\ ,} \end{matrix} \right.} \end{array}$$

    其中 `ρ = q/p`。为此，我们可以绘制这些量作为 `p` 的函数，或者只考虑 $p = q = \frac{1}{2}$ 的情况。

## 练习 10.3 波利亚罐子

一个罐子最初（在 `t = 0` 时）包含 `r[0]` 个红球和 `b[0]` 个白球。在每个时间点，我们从罐子中均匀随机地抽取一个球。然后将该球放回罐子，并添加一个相同颜色的球。这样的系统称为 *波利亚罐子*。本练习的目的是研究罐子中红球比例的行为，*即*，红球数量占总球数的比例。我们将分别用 `r[n]` 和 `b[n]` 表示时间 `n` 时罐子中红球和白球的数量。

*   **a.** 编写一个函数 `density`，其参数是一个表示罐子中红球和白球数量的元组，并返回红球的密度。

    我们希望递归地构建时间 `n` 时红球数量的分布，*即*，红球数量等于给定整数 `k`（这将是列表的索引）的概率列表。这通过编写两个函数来完成：`next_dist_red`，它以时间 `n` 的分布作为参数并返回时间 `n + 1` 的分布，因此是完成所有工作的函数；以及 `dist_red`，它是一个包装函数，以 `r[0]`、`b[0]` 和时间 `n` 作为参数，并通过递归调用返回时间 `n` 的分布。我们将使用以下有用的事实（画一个小图）：

    *   传递给 `next_dist_red` 的参数分布是一个列表 `r`，`r[k]` 表示在时间 `n` 时罐子中有 `k` 个红球的概率。`r` 的索引从 0 到时间 `n` 时的总球数 `s`。

    *   在时间 `n + 1`，要有 `k` 个红球，我们需要：

        *   要么在前一个时间有 `k` 个红球且没有抽到红球；

        *   要么在前一个时间有 `k - 1` 个红球且抽到了一个红球。

    *   如果 `n = 0`，`dist_red` 的结果是完全确定的，列表的系数仅为 0 和 1，具体取决于 `r[0]` 和 `b[0]`。

*   **b.** 使用提供的指导编写函数 `next_dist_red` 和 `dist_red`。查看 `dist_red(0,1,n)` 和 `dist_red(1,1,n)` 对于不同的 `n` 值（1, 2, 5, 10, 20, …）的结果并进行评论。

    与其理论上计算每个 `n` 的理论概率序列，我们将在大量步骤后对大量波利亚罐子实现进行统计。为此，我们需要一个函数来演化波利亚罐子。

*   **c.** 定义一个函数 `polya_step(r,b)`，该函数给定作为两个参数 `r` 和 `b` 传递的罐子组成，返回一步演化后罐子组成的（随机）元组。同时定义一个函数 `polya(r0,b0,N)`，该函数以 `r[0]`、`b[0]` 和 `N` 作为参数，并返回波利亚罐子在 `N` 步后的（随机）组成，同样以元组形式返回。

*   **d.** 编写一个函数 `data_rdens_polya(r0,b0,N,nbexp)`，该函数返回一个长度为 `nbexp` 的列表，其中包含 `nbexp` 个波利亚罐子在时间 `N` 时的密度，这些罐子初始化时有 `r0` 个红球和 `b0` 个白球。

*   **e.** 将 `data_rdens_polya(2,3,1000,10_000)` 的结果存储在一个变量中，并绘制直方图以查看密度的分布。注意，我们希望条形的高度被归一化，使得它们的面积代表点的比例，而不是给出每个箱中的点数。

    *提示：一个好的经验法则是为直方图选择箱的数量，其数量级为点数的平方根。请参阅 Matplotlib 的 `hist` 函数的文档。*

## 练习 10.4 中心极限定理

中心极限定理确立了随机变量序列之和向正态分布的收敛。直观地说，这个结果表明，在相同且独立的随机变量之和（在某些条件下）趋向于一个高斯随机变量。以下是其工作原理：

**定理：** 设 `(X[n])` 是一个独立实随机变量序列，具有相同的分布，期望为 `μ`，标准差为 `σ ≠ 0`。设 $({\overline{X}}_{n})$ 是由以下定义的序列：

$$\begin{array}{l} {{\overline{X}}_{n} = \frac{1}{n}\sum\limits_{k = 1}^{n}X_{k}\ .} \end{array}$$

对于足够大的 `n`，${\overline{X}}_{n}$ 的分布可以用正态分布 $\mathcal{N}(\mu,\frac{\sigma^{2}}{n})$ 来近似。

本练习的目的是验证该定理对于不同的概率分布是否有效：

*   **泊松分布**：ℕ 上的离散分布，参数为 `λ`，定义为：

    $$\begin{array}{l} {\mathbb{P}(X = k) = \exp( - \lambda)\frac{\lambda^{k}}{k!}\ ,\quad\forall k \in \mathbb{N}\ .} \end{array}$$

*   **正态分布**：ℝ 上的连续分布，参数为 `m` 和 `σ`，由密度定义：

    $$\begin{array}{l} {\frac{1}{\sqrt{2\pi\sigma^{2}}}\exp\left( - \frac{(x - m)^{2}}{2\sigma^{2}} \right)\ ,\quad\forall x \in \mathbb{R}\ .} \end{array}$$

*   **柯西分布**：ℝ 上的连续分布，参数为 `a` 和 `γ`，由密度定义：

    $$\begin{array}{l} {\frac{1}{\pi\gamma\left( 1 + \left( \frac{x - a}{\gamma} \right)^{2} \right)}\ ,\quad\forall x \in \mathbb{R}\ .} \end{array}$$

*   **a.** 定义一个函数 `normal_density(x, mu, var)`，其参数为：

    *   `x`（数组）：一个浮点数数组；

    *   `mu`（浮点数）：平均值 `μ`；

    *   `var`（严格正的浮点数）：方差 `σ²`；

    并返回正态分布的密度在 `x` 中每个数字 `x` 处的评估值：

    $$\begin{array}{l} {\mathcal{N}(\mu,\sigma^{2}) = \frac{1}{\sqrt{2\pi\sigma^{2}}}\exp\left( - \frac{(x - \mu)^{2}}{2\sigma^{2}} \right)\ .} \end{array}$$

*   **b.** 查看 `numpy.random.poisson` 函数的文档，并生成 10 个参数为 `λ = 2` 的泊松分布随机值。

*   **c.** 编写一个函数 `samples_poisson(lam, N, M)`，其参数为：

    *   `lam`（严格正的实数）：泊松分布的参数 `λ`；

    *   `N`（严格正的整数）：实验次数；



## 练习 10.4 中心极限定理

*   `M`（严格正整数）：每次实验生成的随机变量数量；

该函数生成 `N` 次实验，每次实验生成 `M` 个随机变量，并返回：

*   生成的 `N * M` 个随机变量的平均值（浮点数）；

*   生成的 `N * M` 个随机变量的标准差（浮点数）；

*   一个大小为 `N` 的 numpy 向量，其中每个元素是一次实验中随机变量的均值。

对于 `lam=2` 和 `N=10_000`，对 `M` ∈ {10, 100, 1000} 运行 `samples_poisson(lam, N, M)` 并将结果保存在变量中。

*   **d.** 对于每个 `M` 值，显示包含每次实验均值的 numpy 向量的分布，以及如果中心极限定理成立时的期望正态分布。你可以使用 `Matplotlib` 的 `hist` 函数来显示表格的直方图，使用 `bins=50` 参数设置列数，使用 `density=True` 显示概率分布。使用 `samples_poisson` 函数返回的经验均值和标准差作为正态分布参数。为 x 轴边界值选择相关值。对泊松分布的中心极限定理有效性做出假设。

*   **e.** 对正态分布重复问题 **c.** 和 **d.**。使用函数 `numpy.random.normal`，生成 `loc=2`、`scale=1`、`N=10_000` 和 `M` ∈ {10, 100, 1000} 的均值。绘制直方图并对正态分布的中心极限定理有效性做出假设。

*   **f.** 对 `a` = 0 和 `γ` = 1 的柯西分布重复问题 **c.** 和 **d.**。为此，使用函数 `numpy.random.standard_cauchy`。使用 `bins=np.arange(-10, 10.1, 0.1)` 并对柯西分布的中心极限定理有效性做出假设。

## 练习 10.5 单位向量的随机生成

本练习的目标是找到一种高效的方法，根据均匀分布随机生成 ℝ^(*n*) 中的单位向量。我们将从 `n` = 2 的情况开始，其中实向量可以用复数表示。

*   **a.** 考虑以下在 ℝ² 中随机生成单位向量的策略：

    1.  根据 [-1, 1] 上的均匀分布随机生成 `x`；

    2.  根据 [-1, 1] 上的均匀分布随机生成 `y`；

    3.  返回单位复数 $z = \frac{x}{\sqrt{x^{2} + y^{2}}} + \frac{y}{\sqrt{x^{2} + y^{2}}}i$。

    编写一个函数 `generate_complex`，该函数接受一个正整数 `N` 作为参数，并返回一个大小为 `N` 的 NumPy 数组，其中每个元素是通过上述策略生成的复数。

    *提示：使用函数 `numpy.random.uniform` 的 `size` 参数直接生成 `N` 个随机变量比使用 for 循环逐个生成要高效得多。*

*   **b.** 对于 `n` = 2，检查向量分布是否均匀的一种方法是查看复数的角度/辐角分布（即 `arg z`）：这应该是均匀的。使用 `generate_complex` 函数，`N` = 10⁶，并显示角度/辐角分布。上一题中描述的策略是否均匀地生成单位向量？

    *提示：你可以使用函数 `numpy.angle`。*

*   **c.** 提出了对先前策略的以下修改：

    1.  根据 [-1, 1] 上的均匀分布随机生成 `x`；

    2.  根据 [-1, 1] 上的均匀分布随机生成 `y`；

    3.  如果 `x² + y² ≤ 1`，则返回单位复数 $z = \frac{x}{\sqrt{x^{2} + y^{2}}} + \frac{y}{\sqrt{x^{2} + y^{2}}}i$（否则什么都不返回）。

    编写一个函数 `generate_complex_monte_carlo`，该函数接受一个正整数 `N` 作为参数，对应于候选向量的数量，并返回一个大小为 `n` ≤ `N` 的 NumPy 数组，其中每个元素是通过上述策略生成的复数。**警告：** `n` 是随机的，因此无法提前确定。

    重复上一题，并显示此策略生成的复数的角度/辐角分布。此策略是否均匀地生成单位向量？

*   **d.** 我们现在问平均需要生成多少个候选复数才能接受其中的 `n` 个，这等价于确定从 `N` 个候选中平均接受多少个复数。大数定律意味着该比率收敛于候选向量被接受的概率。该概率等于包含面积 `π`（单位圆）与总面积 4（正方形 [-1, 1]²）的比率，*即* $\frac{\pi}{4}$。比较比率 $\frac{n}{N}$ 与 $\frac{\pi}{4}$。

*   **e.** 我们现在考虑一般情况 `n` ≥ 2。考虑的策略与问题 **c.** 相同：

    1.  生成一个向量 **x** = (`x[1]`, …, `x[n]`)，其中每个 `x[k]` 根据 [-1, 1] 上的均匀分布随机独立生成；

    2.  如果 ∥ **x**∥₂ ≤ 1，则返回单位向量 $\frac{\mathbf{x}}{\parallel \mathbf{x} \parallel_{2}}$。

    ℝ^(*n*) 中单位球的体积由下式给出：

    $$\begin{array}{l} {V_{n} = \frac{\pi^{n/2}}{\Gamma(\frac{n}{2} + 1)}} \end{array}$$

    而立方体 [-1, 1]^(*n*) 的体积是 2^(*n*)。绘制此策略第 2 步中向量被接受的概率，其中 `n` ∈ {2, …, 20}。你认为此策略对于大的 `n` 值有效吗？

    *提示：我们可以使用 `scipy.special.gamma` 计算 Γ 函数，并使用 `Matplotlib` 的 `scatter` 函数以适当的刻度图形化显示序列的值*。

*   **f.** 可以证明以下策略在 ℝ^(*n*) 上生成随机向量：

    1.  生成一个向量 **x** = (`x[1]`, …, `x[n]`)，其中每个 `x[k]` 根据标准正态分布随机独立生成：`x[k]` ∼ 𝒩(0, 1)；

    2.  返回单位向量 $\frac{\mathbf{x}}{\parallel \mathbf{x} \parallel_{2}}$。

    通过显示 `N` = 10⁶ 个向量的角度分布（将向量表示为复数），验证对于 `n` = 2，此策略确实根据均匀分布随机生成单位向量。

    *提示：你可以使用函数 `numpy.random.standard_normal`。*

## 练习 10.6 渗透 (!!)

目标是研究多孔介质中的渗透模型。该介质由一个布尔随机矩阵建模，该矩阵确定哪些位置可以被水侵入，哪些是不可渗透的。如果存在从顶行到底行的水路径，则矩阵发生渗透。在 图 10.1 的示例中，可以渗透的矩阵条目被着色，而实际被水填充的条目为蓝色。

![左侧是一个非渗透矩阵的图形表示，蓝色表示的水被困在矩阵的上部。右侧是一个渗透矩阵，存在从顶部到底部的水路径。](img/fig10_1.jpg)

图 10.1 左侧的矩阵不渗透，而右侧的矩阵渗透。

*   **a.** 编写一个函数 `generate(n,p)`，生成一个大小为 `n` × `n` 的布尔矩阵，使得每个条目为正确的概率为 `p`，为错误的概率为 1 − `p`。

    *提示：NumPy 的 `random.binomial` 函数可能有用。*

*   **b.** 定义一个函数 `fill(isopen)`，该函数对于给定的布尔矩阵返回另一个布尔矩阵，其中包含被水侵入的条目。

    *提示：定义一个布尔矩阵* `isfull` *来存储输入是否被水填充，然后定义一个递归函数* `flow(isopen, isfull, i, j)` *来从* (`i`, `j`) *侵入所有可能的输入。*

*   **c.** 使用 `Matplotlib` 表示不同随机生成矩阵的填充情况。




*   **d.** 定义一个函数`percolate(isopen)`来判断一个布尔矩阵是否渗透。

*   **e.** !! 计算一个大小为 50×50、*p* = 0.9 的矩阵是否渗透所需的时间。阅读 Numba 模块的文档以通过编译其中一个函数来减少计算时间：[`numba.pydata.org/`](https://numba.pydata.org/)。

    *提示：最常用的函数是递归函数，因此在编译时应该优化它*。

*   **f.** 通过统计，确定一个大小为*n* × *n*、概率为*p*的布尔随机矩阵渗透的概率。研究该概率作为*p*和*n*的函数。

    *提示：绘制该渗透概率作为 p 的函数，针对不同的 n 值*。

    *答案：在 n 非常大的极限情况下，如果* *p* > 0.592746 *，矩阵几乎必然渗透，否则几乎从不渗透*。

*   **g.** !!I 上一点中执行的统计是典型的可以轻松并行执行的计算示例，因为每个案例彼此独立。将前面的算法并行化，以便使用处理器的所有核心，例如，借助`mpi4py`模块。

    *提示：使用 Jupyter Lab 进行并行计算实现起来相当复杂，最好使用命令行来并行运行脚本，例如，对于四个核心：*`mpirun -n 4 script.py`。*注意，计算机上必须安装 Open MPI 或 MPICH*。

## 解答

## 解答 10.1 随机符号的调和级数

只需测试在[0,1]中均匀生成的数字是小于还是大于$\frac{1}{2}$：

```
import random
random.seed(1234567)
def sign():
    if random.random() < 1/2:
        return 1
    else:
        return -1
```

使用定义：

```
def simulate(n):
    W = [0]
    for i in range(1,n+1):
        W.append(W[i-1]+sign()/i)
    return W
```

取*n* ≤ 1000，序列(*W*[*n*])[*n* ∈ ℕ]似乎收敛，如图 10.2 所示，但在每次实现中收敛到不同的极限：

```
n = 1000
plt.figure(figsize=(8,5))
plt.title(f"Simulations of $W_n$ of length {n}")
plt.xlabel("$n$")
for i in range(5):
    plt.plot(simulate(n), label=f"Realization {i}")
plt.legend()
```

![不同长度为 1000 的模拟实现的图形表示：不同的实现开始振荡，然后迅速稳定到某个常数值，该常数值对于每次实现都不同。](img/fig10_2.jpg)

图 10.2 随机符号序列不同实现的模拟。序列似乎收敛，但极限值取决于实现。

我们首先生成*k*个*W*[*n*]实现的列表：

```
n = 1000; k = 10**5
lst = [simulate(n)[-1] for i in range(k)]
```

然后我们绘制图 10.3 中的直方图以了解极限：

```
plt.figure(figsize=(8,5))
plt.title(f"Law of $W_{{{n}}}$ for {k} realizations")
plt.xlabel(f"$W_{{{n}}}$")
plt.hist(lst, bins=100, density=True)
```

![100000 次实现的分布的图形表示：分布几乎在[-3,3]中支撑，看起来像一个以零为中心、中间更平坦的高斯分布。](images/fig10_3.jpg)

图 10.3 *W*[1000]的 10⁵次实现的近似分布的表示。

## 解答 10.2 赌徒破产

首先，我们定义一个表示随机变量*X*的函数：

```
def rand(p):
    if random.random() < p:
        return 1
    else:
        return -1
```

然后定义一个模拟赌徒总和的函数：

```
def simulate(p,k,N):
    S = [k]
    for i in range(N):
        X = rand(p)
        Snew = S[-1] + X
        S.append(Snew)
        if Snew == 0: break
    return S
```

最后，表示几个轨迹，如图 10.4 所示：

![五个不同实现的图形表示：一些实现结束于零，一些持续到 1000。](img/fig10_4.jpg)

图 10.4 赌徒破产的一些时间轨迹图。在所选的时间窗口内，一些实现已经结束于零，而其他实现尚未失去一切。

```
p = 1/2; k = 10; N = 1000
plt.figure(figsize=(8,5))
plt.title(f"Processes of length $N$ with p = {p} and k =
 ↪  {k}")
for i in range(5):
    plt.plot(simulate(p,k,N), label=f"Realization {i}")
plt.legend()
```

思路几乎相同：

```
def process(p,k,n):
    S = [k]
    while True:
        X = rand(p)
        Snew = S[-1] + X
        S.append(Snew)
        if Snew == 0 or Snew == n: break
    return S
```

这生成了图 10.5：

![与上一个图类似的表示，除了游走通过达到 20 而结束。](img/fig10_5.jpg)

图 10.5 当玩家赢得超过*n* = 20 时停止的破产轨迹。

```
p = 1/2; k = 10; n = 20
plt.figure(figsize=(8,5))
plt.title(f"Process with p = {p}, k = {k} and n = {n}")
for i in range(5):
    plt.plot(process(p,k,n), label=f"Realization {i}")
plt.legend()
```

首先，我们定义一个返回过程退出时间和位置的函数：

```
def len_last(sim):
    return [len(sim), sim[-1]]
```

因此，使用 NumPy，我们定义一个执行*N*次模拟并返回平均退出时间和平均退出位置的函数：

```
def experimental(p,k,n,N):
    lst = np.array([len_last(process(p,k,n)) for _ in
     ↪  range(N)])
    mean_time = np.mean(lst[:,0])
    exit_proba = 1 - np.mean(lst[:,1])/n
    return [mean_time, exit_proba]
```

然后，我们定义相同内容的理论值：

```
def theory(p,k,n):
    if p == 0.5:
        mean_time = k*(n-k)
        exit_proba = (n-k)/n
    else:
        q = 1-p
        rho = q/p
        mean_time = n/(p-q)*(1-rho**k)/(1-rho**n) - k/(p-q)
        exit_proba = (rho**k-rho**n)/(1-rho**n)
    return [mean_time,exit_proba]
```

模拟整个过程：

```
k =   10; n = 20; N = 1000;
p =   np.linspace(1/1000,1-1/1000,100)
exp   = np.array([experimental(v,k,n,N) for v in p])
the   = np.array([theory(v,k,n) for v in p])
```

经验平均吸收时间和破产概率与理论值吻合良好，如图 10.6 所示：

![左边是理论与 1000 次模拟的平均吸收时间的图形比较，对于 k = 10 和 n = 20：结果是一个在 p = 0.5 附近达到峰值的曲线。右边是理论与 1000 次模拟的破产概率的图形比较，对于 k = 10 和 n = 20：结果是一个在 1 和 0 之间的过渡曲线，过渡发生在 p = 0.5 附近。](img/fig10_6.jpg)

图 10.6 游戏持续时间以及破产的经验和理论概率。

```
fig = plt.figure(figsize=(16,6))
plt.suptitle(f"For k = {k} and n = {n}")
# generate the two figures at the same time
for i,title in [(0, "Mean absorption time"), \
                 (1, "Probability of ruin")]:
    sub = fig.add_subplot(1,2,1+i)
    sub.set_title(title)
    sub.set_xlabel("p")
    sub.plot(p,exp[:,i], label=f"{N} simulations")
    sub.plot(p,the[:,i], label="Theory")
    sub.legend()
```

## 解答 10.3 波利亚瓮

只需将红球的数量除以球的总数：

```
def density(nb_boules):
    r,b = nb_boules
    return r/(r+b)
```

允许时间前进的函数：




```
def dist_next_red(r):
    s = len(r) # 时间 n+1 时的球数
    rnext = [0.0]*(s+1)
    rnext[0] = r[0] # 除非没有红球，否则为 0
    rnext[s] = r[s-1] # 实际上除非至少有一个白球，否则为 0
    for i in range(1,s):
        rnext[i] = r[i-1]*(i-1)/(s-1)+r[i]*(s-1-i)/(s-1)
    return rnext
```

以及获取时间 *n* 时分布的递归函数：

```
def dist_red(r0,b0,n):
    if n==0:
        res = [0.0]*(r0+b0+1)
        res[r0] = 1
        return res
    else:
        return dist_next_red(dist_red(r0,b0,n-1))
```

结论是，当我们从一个红球和一个白球开始时，红球数量的分布似乎在 1 到 *n* − 1 的值上是均匀的：

```
dist_red(1,1,20)
```

为了说明这一点，可以绘制不同情况下的分布，如 图 10.6 所示：

```
plt.figure(figsize=(8,5))
for i in (0, 1):
    for j,n in enumerate([1, 2, 5, 10]):
        plt.subplot(4, 2, 1+2*j+i)
        plt.bar(np.arange(n+i+2), dist_red(i,1,n))
        plt.xticks(np.arange(n+i+2))
        plt.title(f'dist_red({i}, 1, {n})')
```

![左侧四幅图表示从单个蓝球开始的理论分布：在任何时间，分布仅在 k = 0 时为 1。右侧四幅图表示从每种颜色各一个球开始的理论分布：在任何时间，分布均匀分布在 k = 1 到 s-1 之间，两端（0 和 s）为零。](img/fig10_7.jpg)

图 10.7 从单个蓝球或每种颜色各一个球开始，表示 Pólya 罐在时间 1、2、5 和 10 的理论分布。

回溯时间的函数：

```
def polya_step(r,b):
    u = random.random()
    if u<r/(r+b): # 已经选中一个红球
        return (r+1,b)
    else:
        return (r,b+1)
```

以及模拟 Pólya 罐的函数：

```
def polya(r0,b0,N):
    r,b = r0,b0
    for i in range(N):
        r,b = polya_step(r,b)
    return (r,b)
```

只需运行 `nbexp` 个 Pólya 罐并将结果放入列表：

```
def data_rdens_polya(r0,b0,N,nbexp):
    return [density(polya(r0,b0,N)) for _ in range(nbexp)]
```

Matplotlib 的 `hist` 函数允许比较经验分布和理论分布，如 图 10.8 所示：

![初始有两个红球和三个白球时，红球比例的经验分布与理论分布的比较：分布的支撑集在 [0,1] 内，并在 0.3 附近达到峰值。](images/fig10_8.jpg)

图 10.8 初始有两个红球和三个白球时，红球比例的经验分布与理论分布的比较。经验分布确实遵循理论分布。

```
r0 = 2; b0 = 3; N = 1000;
data = data_rdens_polya(r0,b0,N,10_000)
theory = np.array(dist_red(r0,b0,N))
plt.figure(figsize=(8,5))
plt.title(f"红球数量的分布\n 初始有 {r0} 个红球和 {b0} 个白球")
plt.hist(data, 100, density=True, label="经验分布")
plt.plot(np.linspace(0,1,len(theory)), len(theory)*theory,
label="理论分布")
plt.legend()
```

## 解答 10.4 中心极限定理

本质上，这是使用 NumPy 函数复制公式的问题：

```
def normal_density(x, mu, var):
    return 1 / (np.sqrt(2*np.pi*var)) * np.exp(-(x-mu)**2 /
    (2*var))
```

传统方式是使用：

```
np.random.poisson(lam=2, size=10)
```

现代方式是使用生成器：

```
rng = np.random.default_rng()
rng.poisson(lam=2, size=10)
```

这涉及使用 `mean` 函数并指定 `axis=1` 参数来对第二维度求平均：

```
def samples_poisson(lam, N, M):
    sim = rng.poisson(lam=lam, size=(N, M))
    return sim.mean(), sim.std(), sim.mean(axis=1)

lam = 2 ; N = 10_000 ; Mliste = (10,100,1000)
poisson = [samples_poisson(lam, N, M) for M in Mliste]
```

获取先前生成的数据并绘制直方图和具有经验参数（均值和标准差）的正态分布：

```
plt.figure(figsize=(8, 2.5))
for i,result in enumerate(poisson):
        plt.subplot(1, 3, i+1)
        M = Mliste[i]
        mean,std,data = result
        rstd = std/np.sqrt(M) # 重新标准化的标准差
        plt.title(f"M = {M}")
        plt.hist(data, bins=50, density=True)
        x = np.linspace(0, 4, 501)
        y = normal_density(x, mean, rstd**2)
        plt.plot(x, y)
        plt.xlim((2-5*rstd,2+5*rstd))
```

结论似乎是，对于泊松分布，中心极限定理得到满足，如 图 10.9 所示。

![对于 M = 10、100 和 1000 的泊松分布及其相关正态分布的三个直方图：正态分布越来越拟合数据。](img/fig10_9.jpg)

图 10.9 对于不同数量 *M* 的模拟随机变量，泊松分布的直方图及相应的正态分布。

第一步是生成样本：

```
def samples_normal(loc, scale, N, M):
    sim = rng.normal(loc=loc, scale=scale, size=(N, M))
    return sim.mean(), sim.std(), sim.mean(axis=1)

loc = 2 ; scale = 1
normal = [samples_normal(loc, scale, N, M) for M in Mliste]
```

第二阶段是相同的：

```
plt.figure(figsize=(8, 2.5))
for i,result in enumerate(normal):
        plt.subplot(1, 3, i+1)
        M = Mliste[i]
        plt.title(f"M = {M}")
        mean,std,data = result
        rstd = std/np.sqrt(M)
        plt.hist(data, bins=50, density=True)
        x = np.linspace(0, 4, 501)
        y = normal_density(x, mean, rstd**2)
        plt.plot(x, y)
        plt.xlim((2-5*rstd,2+5*rstd))
```

结论是，对于正态分布，中心极限定理似乎得到了非常好的验证，如 图 10.10 所示，这与 *M* 的选择无关。

![对于 M = 10、100 和 1000 的正态分布及其相关正态分布的三个直方图：正态分布始终拟合数据。](img/fig10_10.jpg)

图 10.10 对于不同数量 *M* 的模拟随机变量，正态分布的直方图。

第一步几乎相同：

```
def echantillons_cauchy(N, M):
    sim = rng.standard_cauchy(size=(N, M))
    return sim.mean(), sim.std(), sim.mean(axis=1)

cauchy = [echantillons_cauchy(N, M) for M in Mliste]
```

要绘制区间长度为 0.1 的直方图，必须显式设置 `bins`：

```
plt.figure(figsize=(8, 2.5))
for i,result in enumerate(cauchy):
        plt.subplot(1, 3, i+1)
        M = Mliste[i]
        plt.title(f"M = {M}")
        mean,std,data = result
        rstd = std/np.sqrt(M)
        plt.hist(data, bins=np.arange(-10, 10.1, 0.1),
        density=True)
        x = np.linspace(0, 4, 501)
        y = normal_density(x, mean, rstd**2)
        plt.plot(x, y)
```

图 10.11 中显示的这些结果似乎表明，中心极限定理对于柯西分布无效。确实如此，因为柯西分布没有期望值，所以即使是弱大数定律也无效。

![对于 M = 10、100 和 1000 的柯西分布及其相关正态分布的三个直方图：正态分布从未拟合数据。](img/fig10_11.jpg)

图 10.11 对于不同数量 *M* 的模拟随机变量，柯西分布的直方图。中心极限定理未得到验证。

## 解答 10.5 单位向量的随机生成

只需复制上面的公式：

```
def generate_complex(N):
    V = rng.uniform(-1, 1, N) + 1j * rng.uniform(-1, 1, N)
    V /= np.abs(V)
    return V
```

最简单的方法是使用 Matplotlib 的 `hist` 函数绘制直方图：




# 第 10 章

## 解答 10.6 渗流 (!!)

我们使用 NumPy 创建一个由零和一组成的随机矩阵，然后将其转换为布尔矩阵：

```python
rng = np.random.default_rng(123456)
def generate(n,p):
    # random matrix of 0 and 1 with probability p and (1-p)
    A = rng.binomial(1,p,(n,n))
    # convert to Boolean matrix
    return A==1
```

首先，我们定义一个递归函数，允许从位置 `(i, j)` 侵入所有站点：

```python
def flow(isopen, isfull, i, j):
    m,n = isopen.shape
    # invalid row
    if i < 0 or i >= m: return
    # invalid column
    if j < 0 or j >= n: return

   # site not open
   if not isopen[i,j]: return
   # site already filled
   if isfull[i,j]: return
   # mark the site as filled
   isfull[i,j] = True
   # invades adjacent sites
   flow(isopen, isfull, i, j+1)
   flow(isopen, isfull, i, j-1)
   flow(isopen, isfull, i+1, j)
   flow(isopen, isfull, i-1, j)
```

最后，我们只需初始化一个 `isfull` 矩阵，并用第一行的元素填充它：

```python
def fill(isopen):
    # generate a matrix of False of the size of isopen
    isfull = np.zeros_like(isopen, dtype=bool)
    # flow starting from each element of the first row
    for j in range(isopen.shape[1]):
        flow(isopen, isfull, 0, j)
    return isfull
```

定义一个新的颜色条，将未侵入的元素着色为黑色，已侵入的元素着色为蓝色，如 图 10.13 所示：

```python
import matplotlib
cmap = matplotlib.colors.ListedColormap(['w','k','b'])
fig = plt.figure(figsize=(8,5))
for i in range(6):
    sub = fig.add_subplot(2,3,i+1)
    A = generate(10,0.6)
    sub.matshow(1*A+1*fill(A), cmap=cmap)
fig.tight_layout()
```

![六个矩阵的图形表示，第一个、第五个和第六个没有发生渗流，而另外三个发生了渗流。](img/fig10_13.jpg)

图 10.13 在这个例子中，三个矩阵发生了渗流，另外三个没有。

要判断一个矩阵是否发生渗流，我们只需要测试最后一行中是否至少有一个元素被填充：

```python
def percolate(isopen):
    # fill the matrix
    isfull = fill(isopen)
    # test if a site of the last row is filled
    for j in range(isfull.shape[1]):
        if isfull[-1,j]: return True
    # if no filled sites on last row
    return False
```

以下代码的典型执行时间：

```python
%%timeit
A = generate(50,0.9)
percolate(A)
```

大约为 16 毫秒。递归函数 `flow` 显然是使用最频繁的，让我们看看如果决定用 Numba 编译它会发生什么：

```python
from numba import jit
@jit
def flow(isopen, isfull, i, j):
    m,n = isopen.shape
    # invalid row
    if i < 0 or i >= m: return
    # invalid column
    if j < 0 or j >= n: return
   # site not open
   if not isopen[i,j]: return
   # site already filled
   if isfull[i,j]: return
   # mark the site as filled
   isfull[i,j] = True

   # invades adjacent sites
   flow(isopen, isfull, i, j+1)
   flow(isopen, isfull, i, j-1)
   flow(isopen, isfull, i+1, j)
   flow(isopen, isfull, i-1, j)
```

然后：

```python
%%timeit
A = generate(50,0.9)
percolate(A)
```

执行时间为 590 微秒，大约快了 30 倍。

使用 Numba 可以大大提高无法使用 NumPy 并行化的函数的效率。

首先，定义一个函数来确定大小为 `n × n`、概率为 `p` 的矩阵在 `N` 次实现上的平均渗流概率：

```python
def stats(n,p,N):
    out = np.zeros(N, dtype=bool)
    for i in range(N):
        out[i] = percolate(generate(n,p))
    return np.mean(out)
```

然后，如 图 10.14 所示，绘制其作为 `p` 的函数的图像：

```python
N = 10_000
# list of probabilities
p = np.linspace(0,1,100)
# list of n
n = [10,50,100]
plt.figure(figsize=(8,5))
plt.title(f"Percolation probability for $N = {N}$")
plt.xlabel(r"$p$")
plt.ylim(-0.1,1.1)
# new curve for each value of n
for i in n:
    data = np.vectorize(lambda p: stats(i,p,N))(p)
    plt.plot(p, data, label=f"n = {i}")
plt.legend()
```

![三个不同 n 值（n=10, 50 和 100）下渗流概率关于 p 的图形表示：在每种情况下，这都是一个从 0 到 1 的跃迁，随着 n 的增加，跃迁变得更加陡峭。](img/fig10_14.jpg)

图 10.14 在 `N = 10⁴` 次大小为 `n × n` 的矩阵实现上，渗流的经验概率作为填充概率 `p` 的函数。`n` 越大，过渡越陡峭。

我们可以清楚地看到，`n` 越大，渗流概率的跳跃就越明显。在 `n` 非常大的极限情况下，这个概率是一个跳跃函数：这是一个相变。

# 第 11 章 微分方程

DOI: [10.1201/9781003565451-11](https://doi.org/10.1201/9781003565451-11)

目标是介绍求解以下类型的一阶常微分方程的基本方法：

$$\begin{matrix} {\overset{˙}{\mathbf{x}}(t)} & {= f(t,\mathbf{x}(t))\ ,} & {\mathbf{x}(0)} & {= \mathbf{x}_{0}\ ,} \end{matrix}$$

其中 `f : ℝ⁺ × ℝⁿ → ℝⁿ` 是一个足够光滑的函数，`x₀ ∈ ℝⁿ` 是初始数据。注意，高阶常微分方程可以化为上述一阶形式。

## 涵盖的概念

*   欧拉方法

*   龙格-库塔方法

*   非线性偏微分方程

*   有限差分

*   自适应方法

## 练习

## 练习 11.1 欧拉方法

近似常微分方程最简单的思想是用步长 `h` 离散化时间，并在每个长度为 `h` 的区间上近似时间导数。有两种简单的方法来近似时间导数。第一种是向前有限差分近似：

$$\begin{array}{l} {\overset{˙}{\mathbf{x}}(t) \approx \frac{\mathbf{x}(t + h) - \mathbf{x}(t)}{h}\ ,} \end{array}$$

第二种是向后有限差分：




## 欧拉方法

$$\begin{array}{l} {\overset{˙}{\mathbf{x}}(t) \approx \frac{\mathbf{x}(t) - \mathbf{x}(t - h)}{h}\ .} \end{array}$$

未知数是解 **x** 在时间 *t*[*i*] = *i**h*（*i* ≥ 0）处的值，即 **x**[*i*] = **x**(*t*[*i*])。因此，微分方程可以用前向有限差分近似为：

$$\begin{array}{l} {\frac{\mathbf{x}_{i + 1} - \mathbf{x}_{i}}{t_{i + 1} - t_{i}} = f(t_{i},\mathbf{x}_{i})\ ,} \end{array}$$

由此得到显式欧拉公式：

$$\begin{array}{l} {\mathbf{x}_{i + 1} = \mathbf{x}_{i} + (t_{i + 1} - t_{i})f(t_{i},\mathbf{x}_{i})\ .} \end{array}$$

使用后向有限差分近似，我们得到隐式欧拉方法（也称为后向欧拉方法）：

$$\begin{array}{l} {\mathbf{x}_{i} = \mathbf{x}_{i - 1} + (t_{i} - t_{i - 1})f(t_{i},\mathbf{x}_{i})\ .} \end{array}$$

一方面，显式欧拉公式允许在已知 **x**[0] 的情况下，通过递推直接计算所有 **x**[*i*]。另一方面，隐式欧拉公式在每个时间步都需要求解关于 **x**[*i*] 的非线性方程，例如使用牛顿法。

*   **a.** 编写一个函数 `euler_explicit(f,x0,t)`，给定初始数据 `x0`，返回在时间向量 `t` 表示的时刻 (*t*[*i*])[*i* = 0]^(*m*) 上，使用显式欧拉方法计算得到的值 **x**[0], **x**[1], …, **x**[*m*]。

*   **b.** 使用显式欧拉方法求解微分方程：

    $$\begin{array}{l} {\overset{˙}{x}(t) + x(t) = \sin(t)\ ,\quad x(0) = 1\ ,} \end{array}$$

    其中 *t* ∈ [0, 10]。将结果与精确解进行比较：

    $$\begin{array}{l} {x(t) = \frac{1}{2}\left( \sin(t) - \cos(t) + 3e^{- t} \right)\ ,} \end{array}$$

    比较不同的时间离散化结果。

*   **c.** 使用隐式欧拉方法求解上述问题。

    *提示：由于上述方程是线性的，我们实际上可以通过手动求解隐式方程，使隐式欧拉方法显式化。*

*   **d.** !! 定义一个函数 `euler_implicit(f, Dxf, x0, t)`，实现用于非线性方程的隐式欧拉方法。注意，要使用牛顿法求解非线性问题，需要 *f* 关于 **x** 的导数。

    *提示：也可以使用 SciPy 中的根查找算法 `optimize.fsolve`，它不需要知道 `f` 的导数。*

*   **e.** ! 使用上述方法求解以下系统的近似解：

    $$\begin{matrix} {\overset{˙}{x}(t) + \cos(y(t))} & {= \sin(t)\ ,} & {x(0)} & {= 1\ ,} \\ {\overset{˙}{y}(t) + \cos(x(t))} & {= 0\ ,} & {y(0)} & {= 0\ .} \end{matrix}$$

## 练习 11.2 龙格-库塔方法

本练习的目的是介绍一类比欧拉方法更精确的求解常微分方程的方法。其思想不是在 *h* 上进行一阶近似，而是对导数进行更高阶的近似。

基本思想是构造一个序列 **x**[*i*]，给出 $\overset{˙}{\mathbf{x}}(t) = f(t,\mathbf{x})$ 在时间 *t*[*i*]（*i* ∈ ℕ）处的解的近似。该序列定义为：

$$\begin{array}{l} {\mathbf{x}_{i + 1} = \mathbf{x}_{i} + M(t_{i},\mathbf{x}_{i},t_{i + 1} - t_{i})\ ,} \end{array}$$

其中 *M* 是一个称为方法的函数。例如，对于显式欧拉方法，函数 *M* 由下式给出：

$$\begin{array}{l} {M(t,\mathbf{x},h) = hf(t,\mathbf{x})\ .} \end{array}$$

二阶龙格-库塔方法由下式给出：

$$\begin{array}{l} {M(t,\mathbf{x},h) = hf\left( t + \frac{h}{2},\mathbf{x} + \frac{h}{2}f(t,\mathbf{x}) \right)\ .} \end{array}$$

四阶龙格-库塔方法由下式给出：

$$\begin{array}{l} {M(t,\mathbf{x},h) = \frac{h}{6}\left( \mathbf{k}_{1} + 2\mathbf{k}_{2} + 2\mathbf{k}_{3} + \mathbf{k}_{4} \right)\ ,} \end{array}$$

其中

$$\begin{array}{ll} \mathbf{k}_{1} & {= f(t,\mathbf{x})\ ,} \\ \mathbf{k}_{2} & {= f\left( t + \frac{h}{2},\mathbf{x} + \frac{h}{2}\mathbf{k}_{1} \right)\ ,} \\ \mathbf{k}_{3} & {= f\left( t + \frac{h}{2},\mathbf{x} + \frac{h}{2}\mathbf{k}_{2} \right)\ ,} \\ \mathbf{k}_{4} & {= f(t + h,\mathbf{x} + h\mathbf{k}_{3})\ .} \end{array}$$

注意，更一般地，*s* 阶龙格-库塔方法由下式给出：

$$\begin{array}{l} {M(t,\mathbf{x},h) = h\sum\limits_{i = 1}^{s}b_{i}\mathbf{k}_{i}\ ,} \end{array}$$

其中

$$\begin{array}{ll} \mathbf{k}_{1} & {= f(t,\mathbf{x})\ ,} \\ \mathbf{k}_{2} & {= f(t + c_{2}h,\mathbf{x} + ha_{21}\mathbf{k}_{1})\ ,} \\ \mathbf{k}_{3} & {= f(t + c_{3}h,\mathbf{x} + h(a_{31}\mathbf{k}_{1} + a_{32}\mathbf{k}_{2}))\ ,} \\ & {\vdots} \\ \mathbf{k}_{s} & {= f(t + c_{s}h,\mathbf{x} + h(a_{s1}\mathbf{k}_{1} + a_{s2}\mathbf{k}_{2} + \cdots + a_{s,s - 1}\mathbf{k}_{s - 1}))\ .} \end{array}$$

系数 *a*[*i**j*]（对于 1 ≤ *j* < *i* ≤ *s*）、*c*[*i*]（对于 2 ≤ *i* ≤ *s*）和 *b*[*i*]（对于 1 ≤ *i* ≤ *s*）通常在布彻表中表示：

$$\begin{array}{l} \begin{matrix} 0 & & & & & \\ c_{2} & a_{21} & & & & \\ c_{3} & a_{31} & a_{32} & & & \\ \vdots & \vdots & & \ddots & & \\ c_{s} & a_{s1} & a_{s2} & \cdots & a_{s,s - 1} & \\ & b_{1} & b_{2} & \cdots & b_{s - 1} & b_{s} \end{matrix} \end{array}$$

例如，上述二阶方法的布彻数组为：

$$\begin{array}{l} \begin{matrix} 0 & & \\ \frac{1}{2} & \frac{1}{2} & \\ & 0 & 1 \end{matrix} \end{array}$$

四阶方法的布彻数组为：

$$\begin{array}{l} \begin{matrix} 0 & & & & \\ \frac{1}{2} & \frac{1}{2} & & & \\ \frac{1}{2} & 0 & \frac{1}{2} & & \\ 1 & 0 & 0 & 1 & \\ & \frac{1}{6} & \frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{matrix} \end{array}$$

*   **a.** 定义一个函数 `integrate(f, x0, t, M)`，对于给定的时间列表 (*t*[*i*])[*i* = 0]^(*N*)，使用方法 `M` 返回相应的值 **x**[0], **x**[1], …, **x**[*N*]。

*   **b.** 实现显式欧拉方法和二阶龙格-库塔方法的函数 `M(f,t,x,h)`。比较这两种方法。

*   **c.** 实现四阶龙格-库塔方法的函数 `M(f,t,x,h)`。与二阶方法进行比较。

## 练习 11.3 行星的运动

目标是模拟行星绕固定恒星运动的二维运动。假设恒星固定在原点，行星在平面中的位置由向量 **x** ∈ ℝ² 描述。假设恒星与行星通过以下势能相互作用：

$$\begin{array}{l} {V(\mathbf{x}) = \frac{1}{\alpha}|\mathbf{x}|^{\alpha}\ ,} \end{array}$$

其中 *α* ∈ ℝ，|**x**| 表示向量 **x** 的欧几里得范数。注意，引力势对应于 *α* = −1。行星在此力场中的运动方程由下式给出：

$$\begin{array}{l} {\overset{¨}{\mathbf{x}} = - \mathbf{\nabla}V(\mathbf{x}) = - \mathbf{x}|\mathbf{x}|^{\alpha - 2}\ .} \end{array}$$

*   **a.** 将二阶微分方程改写为关于 **x** 和 $\mathbf{p} = \overset{˙}{\mathbf{x}}$ 的一阶微分方程。

*   **b.** 实现对应于上一点中找到的方程的函数 `f(t,xp)`。

*   **c.** 使用四阶龙格-库塔方法，针对不同的初始数据和不同的 *α* 值求解微分方程，并在平面上绘制 **x**(*t*) 轨迹。解释结果，特别是解释为什么 *α* = −1 和 *α* = 2 的情况与其他情况不同。

## 练习 11.4 洛伦兹吸引子

洛伦兹模型是一个由三个耦合微分方程组成的系统，形式如下：

$$\begin{array}{ll} \overset{˙}{x} & {= \sigma(y - x)\ ,} \\ \overset{˙}{y} & {= x(\rho - z) - y\ ,} \\ \overset{˙}{z} & {= xy - \beta z\ ,} \end{array}$$

其中 *ρ*, *σ*, *β* 是三个实参数。这是爱德华·洛伦兹在 1963 年提出的一个非常简化的大气与海洋耦合模型。



## 练习 11.4 洛伦兹系统

*   **a.** 用数学形式写出函数 `f` : ℝ × ℝ³ 的表达式，使得洛伦兹系统可以表示为

    $$\begin{array}{l} {\overset{˙}{\mathbf{x}} = f(t,\mathbf{x})\ ,} \end{array}$$

    其中 `x` 是向量 (`x`, `y`, `z`)。实现一个函数 `f(t,x,rho,sigma,beta)`，对应于函数 `f`。

*   **b.** 编写一个函数 `plot_lorenz(rho,sigma,beta)`，对于给定的参数 `ρ`、`σ`、`β`，绘制从初始数据 `x`[0] = (`x`[0], `y`[0], `z`[0]) = (1, 1, 1) 出发，在 `t` ∈ [0, 20] 区间内的轨迹 (`x`(`t`), `z`(`t`))。例如，使用四阶龙格-库塔法，时间步长 `Δt` = 0.001。用 `σ` = 10、`β` = 8/3 以及 `ρ` = 10、15、20、25 的值进行测试，并描述观察到的现象。

*   **c.** 使用 SymPy，根据参数 `ρ`、`σ`、`β` 确定定常解，即对所有 `t` > 0 满足 `f`(`t`, `x`) = 0 的解。根据此结果解释前面的图形。

## 练习 11.5 三次波动方程 (!!)

目标是在 ℝ 上数值求解非线性波动方程：

$$\begin{matrix} {- \frac{\partial^{2}u}{\partial t^{2}} + \frac{\partial^{2}u}{\partial x^{2}}} & {= u^{3}\ ,} & {u(0, \cdot )} & {= u_{0}\ ,} & {\frac{\partial u}{\partial t}(0, \cdot )} & {= v_{0}\ ,} \end{matrix}$$

其中 `u` : ℝ⁺ × ℝ → ℝ，`u`[0]、`v`[0] : ℝ → ℝ 是两个给定的函数。

**注：** 这个看似简单的方程的性质在数学上理解得非常少，更多细节请参见以下研究文章：doi:[10.2140/apde.2012.5.411](https://doi.org/10.2140/apde.2012.5.411)。

*   **a.** 将上述方程改写为关于 `u` 和 `v` = ∂u/∂t 的两个一阶时间微分方程。

*   **b.** 通过像练习 9.4 那样用有限差分近似空间二阶导数，证明方程可以近似为：

    $$\begin{matrix} \frac{\partial u_{n}}{\partial t} & {= v_{n}\ ,} & {u_{n}(0)} & {= u_{0}(x_{n})\ ,} \\ \frac{\partial v_{n}}{\partial t} & {= \frac{u_{n - 1} - 2u_{n} + u_{n + 1}}{h^{2}} - u_{n}^{3}\ ,} & {v_{n}(0)} & {= v_{0}(x_{n})\ ,} \end{matrix}$$

    其中 (`x`[`n`])[`n` = 0]^(N) 表示区间 [−L, L] 内从 `h` 开始的 N + 1 个等距点，且 `u``n` = `u`(`t`, `x`[`n`])，`v``n` = `v`(`t`, `x`[`n`])。对于定义域边界处的条件，即当 `n` = 0 或 `n` = N 时，我们取：

    $$\begin{array}{l} {\frac{\partial v_{0}}{\partial t} = 0\ ,\qquad\frac{\partial v_{N}}{\partial t} = 0\ .} \end{array}$$

*   **c.** 确定函数 `f` : ℝ^(2N + 2) → ℝ^(2N + 2)，使得上述近似可以表示为 `u` = `f`(`t`, `u`)，其中 `u` = (`u`, `v`)，并实现此函数。

*   **d.** 求解由 `u` = `f`(`t`, `u`) 给出的微分方程，例如使用四阶龙格-库塔法。一个好的参数选择是 L = 100，N = 1000，初始数据为 `u`0 = e^(−x²) 和 `v`0 = 0。波的传播速度为 1，因此，在时间大于 L 后，波离开盒子 [−L, L]，不再对应于初始方程的良好近似。

*   **e.** 使用 Matplotlib 的动画模块，制作一个视频，展示波随时间的演化。

    *提示：例如，使用 `FFMpegWriter` 函数*。

## 练习 11.6 Bogacki-Shampine 方法 (!!!)

通过组合两个不同阶数的龙格-库塔方法（例如 (2,3) 或 (4,5)），可以得到一个时间步长上误差的经验估计。利用这个误差估计，可以调整时间步长，增加或减少它，从而适应方程。

对于一个 `s` 阶的龙格-库塔方法，一个较低阶（通常是 `s` − 1）的内部方法由下式给出：

$$\begin{array}{l} {M^{\ast}(t,\mathbf{x},h) = h\sum\limits_{i = 1}^{s}b_{i}^{\ast}\mathbf{k}_{i}\ ,} \end{array}$$

其中 `k`[`i`] 与 `s` 阶方法的相同。误差估计由下式给出：

$$\begin{array}{l} {E(t,\mathbf{x},h) = M(t,\mathbf{x},h) - M^{\ast}(t,\mathbf{x},h) = h\sum\limits_{i = 1}^{s}(b_{i} - b_{i}^{\ast})\mathbf{k}_{i}\ .} \end{array}$$

这样的方法由一个扩展的 Butcher 表给出：

$$\begin{array}{l} \begin{matrix} 0 & & & & & \\ c_{2} & a_{21} & & & & \\ c_{3} & a_{31} & a_{32} & & & \\ \vdots & \vdots & & \ddots & & \\ c_{s} & a_{s1} & a_{s2} & \cdots & a_{s,s - 1} & \\ & b_{1} & b_{2} & \cdots & b_{s - 1} & b_{s} \\ & b_{1}^{\ast} & b_{2}^{\ast} & \cdots & b_{s - 1}^{\ast} & b_{s}^{\ast} \end{matrix} \end{array}$$

*   **a.** 实现 (4,5) 阶的 Bogacki-Shampine 方法。原始文章可在 doi:[10.1016/0898-1221(96)00141-1](https://doi.org/10.1016/0898-1221(96)00141-1) 获取。

    *提示：Butcher 表的系数在* `nodepy` *包中实现，其文档可在以下地址获取：* [`nodepy.readthedocs.io/`](https://nodepy.readthedocs.io/)。*该包中此方法的名称为“BS5”*。

## 解答

## 解答 11.1 欧拉方法

首先，加载 NumPy 和 Matplotlib：

```python
import numpy as np
import matplotlib.pyplot as plt
```

以下实现允许处理方程组，因此 `x` 是一个矩阵：

```python
def euler_explicit(f, x0, t):
    # initialize the vector solution
    x = np.zeros((len(t),len(x0)))
    # initial data
    x[0] = x0
    # time stepping
    for i in range(len(t)-1):
        x[i+1] = x[i] + (t[i+1]-t[i])⁎f(t[i],x[i])
    return x
```

对于这个方程，函数 `f` 由下式给出：

$$\begin{array}{l} {f(t,x) = \sin(t) - x\ .} \end{array}$$

离散化越精细，近似解就越接近精确解，如 图 11.1 所示：

```python
# define problem data
f = lambda t,x : np.sin(t) - x
x0 = np.array([1])
# figure
plt.figure(figsize=(8,5))
plt.title(r"Solution of $\dot{x} + x = \sin(t)$ using the
 ↪  explicit Euler method")
# various discretizations
for N in [10,20,50,100]:
    t = np.linspace(0,10,N)
    sol = euler_explicit(f, x0, t)
    plt.plot(t, sol, label=f"solution with {N} points")
exact = (np.sin(t) - np.cos(t) + 3⁎np.exp(-t))/2
plt.plot(t, exact, label="exact solution")
plt.legend()
```

![常微分方程精确解与使用显式欧拉方法的各种近似解的图形表示：随着点数的增加，数值解更接近精确解。](img/fig11_1.jpg)

图 11.1 使用显式欧拉方法对微分方程 `x` + `x` = sin 的解在不同离散化下的近似。

隐式欧拉迭代由下式给出：

$$\begin{array}{l} {x_{i} = x_{i - 1} + (t_{i} - t_{i - 1})(\sin(t_{i}) - x_{i})\ ,} \end{array}$$

即显式地表示为：

$$\begin{array}{l} {x_{i} = \frac{1}{1 + t_{i} - t_{i - 1}}\left( x_{i - 1} + (t_{i} - t_{i - 1})\sin(t_{i}) \right)\ .} \end{array}$$

然后只需实现这个递推关系：

```python
def solve_eq(t):
    # define problem data
    f = lambda x,t : np.sin(t) - x
    x0 = 1
    # initialize the vector solution
    x = np.zeros(len(t))
    # initial data
    x[0] = x0
    # time loop
    for i in range(1,len(t)):
        x[i] = (x[i-1] + (t[i]-t[i-1])⁎np.sin(t[i])) / (1 +
         ↪  t[i] - t[i-1])
    return x
```

通过测试，我们在 图 11.2 中注意到，对于大的时间步长，隐式欧拉方法并不比显式方法精确多少：



# 隐式欧拉法与 Runge-Kutta 方法

## 隐式欧拉法求解线性微分方程

首先，我们回顾练习 9.2 中用于求解非线性方程的牛顿算法：

```python
def newton(F, DF, x0, eps=1e-12, N=10000):
    x = x0.copy()
    for i in range(N):
        # calculate F(x) and DF(x)
        Fx = F(x)
        DFx = DF(x)
        # test if the precision is sufficient
        if np.linalg.norm(Fx) < eps:
            return x
        # test that the derivative is not too small
        if np.linalg.norm(DFx) < eps:
            raise Exception(f"Derivative |DF| = {np.linalg.norm(DFx)} too small")
        # solve d = DFx^{-1} Fx then Newton's iteration
        x -= np.linalg.solve(DFx, Fx)
    # if the loop ends, one has not converged (yet)
    raise Exception(f"The error after {N} iterations is {np.linalg.norm(Fx)} > {eps}")
```

需要求解的非线性方程由 `F(x[i]) = 0` 给出，其中 `F: R^n -> R^n` 定义为：

$$\begin{array}{l} {F(\mathbf{x}_{i}) = \mathbf{x}_{i} - \mathbf{x}_{i - 1} - (t_{i} - t_{i - 1})f(t_{i},\mathbf{x}_{i})\ .} \end{array}$$

因此，`F` 的导数为：

$$\begin{array}{l} {F^{\prime}(\mathbf{x}) = I_{n} - (t_{i} - t_{i - 1})D_{\mathbf{x}}f(t_{i},\mathbf{x}_{i})\ ,} \end{array}$$

其中 `I_n` 表示 `n x n` 的单位矩阵，`D_x f` 是 `f` 仅对 `x` 的导数。然后，隐式欧拉方法由以下代码给出：

```python
def euler_implicit(f, Dxf, x0, t):
    # initialize the vector solution
    x = np.zeros((len(t),len(x0)))
    # intitial data
    x[0] = x0
    # time loop
    for i in range(1,len(t)):
        # function whose zero must be found
        F = lambda xi: xi - x[i-1] - (t[i]-t[i-1])*f(t[i],xi)
        # derivative of this function
        DF = lambda xi: np.identity(len(x0)) - (t[i]-t[i-1])*Dxf(t[i],xi)
        # solution using Newton's method
        x[i] = newton(F, DF, x[i-1])
    return x
```

函数 `f` 由下式给出：

$$\begin{array}{l} {f(t,x,y) = \begin{pmatrix} {\sin(t) - \cos(y)} \\ {- \cos(x)} \end{pmatrix}\ ,} \end{array}$$

因此，它对 `x = (x, y)` 的导数为：

$$\begin{array}{l} {D_{\mathbf{x}}f(t,x,y) = \begin{pmatrix} 0 & {\sin(y)} \\ {\sin(x)} & 0 \end{pmatrix}\ .} \end{array}$$

使用上述定义的函数，我们得到图 11.3：

```python
# define problem data
f = lambda t,x : np.array([np.sin(t)-np.cos(x[1]), -np.cos(x[0])])
Dxf = lambda t,x : np.array([[0, np.sin(x[1])],[np.sin(x[0]),0]])
x0 = np.array([1,0])
# figure
plt.figure(figsize=(8,5))
plt.title(r"Solution of $\dot{x}+\cos(y)=\sin(t)$ and $\dot{y}+\cos(x)=0$")
# resolution
t = np.linspace(0,10,101)
sol = euler_explicit(f, x0, t)
plt.plot(t, sol[:,0], label=r"explicit Euler: $x(t)$")
plt.plot(t, sol[:,1], label=r"explicit Euler: $y(t)$")
sol = euler_implicit(f, Dxf, x0, t)
plt.plot(t, sol[:,0], label=r"implicit Euler: $x(t)$")
plt.plot(t, sol[:,1], label=r"implicit Euler: $y(t)$")
plt.legend()
```

![显式欧拉法和隐式欧拉法在时间区间[0,10]上的图形比较：曲线非常接近。](images/fig11_3.jpg)

图 11.3 显式欧拉法和隐式欧拉法在时间步长 `h = 0.1` 下对微分方程组的比较。

## 解 11.2 Runge-Kutta 方法

代码与用于显式欧拉法的代码几乎相同：

```python
def integrate(f,x0,t,M):
    # initialize vector solution
    x = np.zeros((len(t),) + x0.shape)
    # initial data
    x[0] = x0
    # time stepping
    for i in range(len(t)-1):
        x[i+1] = x[i] + M(f, t[i], x[i], t[i+1]-t[i])
    return x
```

此实现允许 `x` 也可以是具有多个维度的数组。

显式欧拉法的方法是：

```python
def euler(f,t,x,h):
    return h*f(t,x)
```

二阶 Runge-Kutta 方法是：

```python
def rk2(f,t,x,h):
    return h*f(t+h/2, x+h/2*f(t,x))
```

如图 11.4 所示，二阶方法比一阶的显式欧拉法精确得多：

```python
f = lambda t,x: np.sin(t) - x
x0 = np.array([1])
t = np.linspace(0,10,21)
plt.figure(figsize=(8,5))
plt.title("Comparison between explicit Euler and RK2")
for M in [euler,rk2]:
    sol = integrate(f,x0,t,M)
    plt.plot(t,sol,label=M.__name__)
t = np.linspace(0,10,200)
exact = (np.sin(t) - np.cos(t) + 3*np.exp(-t))/2
plt.plot(t,exact,label="exact")
plt.legend()
```

![显式欧拉法和 RK2 方法精度的图形比较，如预期，对于相同的时间步长，RK2 方法更接近精确解。](img/fig11_4.jpg)

图 11.4 如预期，对于相同的时间步长 `h = 0.5`，二阶 Runge-Kutta 方法比显式欧拉法更精确。

只需计算 `k_i` 然后求和：

```python
def rk4(f,t,x,h):
    k1 = f(t,x)
    k2 = f(t+h/2, x+h/2*k1)
    k3 = f(t+h/2, x+h/2*k2)
    k4 = f(t+h, x+h*k3)
    return h/6*(k1+2*k2+2*k3+k4)
```

四阶方法即使在较大的时间步长下也能非常接近精确解，如图 11.5 所示：

```python
f = lambda t,x: np.sin(t) - x
x0 = np.array([1])
t = np.linspace(0,10,10)
plt.figure(figsize=(8,5))
plt.title("Comparison between RK2 and RK4")
for M in [rk2,rk4]:
    sol = integrate(f,x0,t,M)
    plt.plot(t,sol,label=M.__name__)
t = np.linspace(0,10,200)
exact = (np.sin(t) - np.cos(t) + 3*np.exp(-t))/2
plt.plot(t,exact,label="exact")
plt.legend()
```

![显式欧拉法和 RK4 方法在时间区间[0,10]上精度的图形比较：即使时间步长相当大（0.5），RK4 方法也几乎与精确解无法区分。](images/fig11_5.jpg)

图 11.5 四阶 Runge-Kutta 方法即使在 `h = 1` 时也提供了与精确解几乎无法区分的近似。

## 解 11.3 行星运动

方程被重写为一个四维的一阶系统：

$$\begin{matrix} \overset{˙}{\mathbf{x}} & {= \mathbf{p}\ ,} & \overset{˙}{\mathbf{p}} & {= - \mathbf{x}|\mathbf{x}|^{\alpha - 2}\ .} \end{matrix}$$

向量 `xp` 表示向量 `x` 和 `p` 的连接，因此索引 0 和 1 对应于 `x`，索引 2 和 3 对应于 `p`：

```python
def f(t,xp):
    # result dxp=(\dot{x},\dot{p})
    dxp = xp.copy()
    # derivative of x
    dxp[0:2] = xp[2:4]
    # derivative of p
    dxp[2:4] = -xp[0:2]*np.linalg.norm(xp[0:2])**(alpha-2)
    return dxp
```

对于 `α = -1` 和 `α = 2`，轨迹是椭圆、圆或双曲线。例如，当 `x[0] ∝ (1, 0)` 和 `p[0] = (0, 1)` 时，我们得到图 11.6：

```python
# figure
plt.figure(figsize=(8,5))
plt.title(r"Solution of $\dot{x} + x = \sin(t)$ using the implicit Euler method")
# various discretizations
for N in [10,20,50,100]:
    t = np.linspace(0,10,N)
    sol = solve_eq(t)
    plt.plot(t, sol, label=f"solution with {N} points")
exact = (np.sin(t) - np.cos(t) + 3*np.exp(-t))/2
plt.plot(t, exact, label="exact solution")
plt.legend()
```

![隐式欧拉法求解常微分方程精确解和各种近似的图形表示：随着点数的增加，数值解更接近精确解。](img/fig11_2.jpg)

图 11.2 通过隐式欧拉法求解线性微分方程，因此不需要求解代数方程。



```
fig = plt.figure(figsize=(12,5))
fig.suptitle(r'Closed bounded orbits for $\alpha=-1$ and
 ↪  $\alpha=2$')
# alpha=-1 and alpha=2
for i,alpha in enumerate([-1,2]):
    sub = fig.add_subplot(1,2,i+1)
    sub.set_title(f"$\\alpha = {alpha}$")
    for s in [0.2,0.5,0.8,1,1.2,1.5,2]:
        x0 = np.array([s,0,0,1])
        # adapt time intervals on the cases
        if alpha==-1:
            t = np.linspace(0,10*s**2,10000)
        elif alpha==2:
            t = np.linspace(0,10,10000)
        sol = integrate(f, x0, t, rk4)
        sub.plot(sol[:,0], sol[:,1], label=f"$x_0={s}$")
    sub.set_xlim([-2,2])
    sub.set_ylim([-2,2])
    sub.set_aspect('equal')
    sub.legend()
```

![左侧是引力势轨道的图形表示。右侧是谐振势的相同表示。在这两种情况下，轨道都是闭合的椭圆。](img/fig11_6.jpg)

图 11.6 对于引力势（`α = -1`）和谐振势（`α = 2`），轨迹是闭合的。

对于其他 `α` 值，结果如图 11.7 所示：

```
fig = plt.figure(figsize=(12,12))
fig.suptitle(r'Bounded unclosed orbits for $\alpha\neq-1$ or
 ↪  $\alpha\neq2$')

alpha = -1.5
sub = fig.add_subplot(2,2,1)
sub.set_title(f"$\\alpha = {alpha}$")
x0 = np.array([1.1,0,0,1])
t = np.linspace(0,500,10000)
sol = integrate(f, x0, t, rk4)
sub.plot(sol[:,0], sol[:,1])
sub.set_xlim([-3,3])
sub.set_ylim([-3,3])
sub.set_aspect('equal')

alpha = -0.5
sub = fig.add_subplot(2,2,2)
sub.set_title(f"$\\alpha = {alpha}$")
x0 = np.array([2,0,0,1])
t = np.linspace(0,500,10000)
sol = integrate(f, x0, t, rk4)
sub.plot(sol[:,0], sol[:,1])
sub.set_xlim([-4,4])
sub.set_ylim([-4,4])
sub.set_aspect('equal')
alpha = 1.5
sub = fig.add_subplot(2,2,3)
sub.set_title(f"$\\alpha = {alpha}$")
x0 = np.array([0.1,0,0,1])
t = np.linspace(0,95,10000)
sol = integrate(f, x0, t, rk4)
sub.plot(sol[:,0], sol[:,1])
sub.set_xlim([-1,1])
sub.set_ylim([-1,1])
sub.set_aspect('equal')

alpha = 4
sub = fig.add_subplot(2,2,4)
sub.set_title(f"$\\alpha = {alpha}$")
x0 = np.array([2,0,0,1])
t = np.linspace(0,95,10000)
sol = integrate(f, x0, t, rk4)
sub.plot(sol[:,0], sol[:,1])
sub.set_xlim([-2.5,2.5])
sub.set_ylim([-2.5,2.5])
sub.set_aspect('equal')
```

![α = -1.5, -0.5, 1.5 和 4 时轨道的图形表示。在所有这些情况下，轨道是有界的但不闭合，轨道形成某种花朵形状。](img/fig11_7.jpg)

图 11.7 对于由不同于 −1 或 2 的 `α` 值给出的非物理势，轨道不再闭合，而是形成玫瑰线。

这里的轨道形式更为多样，虽然有界但不一定是周期性的。这是伯特兰定理的一个例证，该定理指出，在所有中心势中，只有引力势（`α = -1`）和谐振势（`α = 2`）具有所有有界轨道都是闭合的性质。

## 解答 11.4 洛伦兹吸引子

我们需要定义函数 `f`：

```
def f(t, vec, rho=28, sigma=10, beta=8/3):
    x = vec[0]
    y = vec[1]
    z = vec[2]
    return np.array([sigma*(y-x), x*(rho-z)-y, x*y-beta*z])
```

为了能够使用前面的函数，你必须手动传递 `f` 函数的参数：

```
def plot_lorenz(rho=28, sigma=10, beta=8/3):
    t = np.linspace(0,20,20*1000)
    x0 = np.array([1,1,1])
    sol = integrate(lambda t,x: f(t,x,rho,sigma,beta), x0, t,
     ↪  rk4)
    plt.title(f"$\\rho={rho}$, $\\sigma={sigma}$, and
     ↪  $\\beta={beta:.4f}$")
    plt.xlabel("$x$")
    plt.ylabel("$z$")
    plt.plot(sol[:, 0], sol[:,2])
```

这允许绘制图 11.8 中表示的四个请求的轨迹：

```
fig = plt.figure(figsize=(12,10))
for i,rho in enumerate([10,15,20,25]):
    sub = fig.add_subplot(2,2,i+1)
    plot_lorenz(rho=rho, sigma=10, beta=8/3)
```

![洛伦兹吸引子在不同 π 值下的轨迹的四个图形表示：轨迹在某个不动点附近振荡并靠近，或在两个不动点之间振荡。](img/fig11_8.jpg)

图 11.8 洛伦兹模型在不同参数选择下，从初始数据 (`x[0]`, `y[0]`, `z[0]`) = (1, 1, 1) 出发的轨迹。对于 `ρ = 10`，轨迹似乎收敛到一个点。对于 `ρ = 15`, `20`，轨迹似乎收敛到另一个点。对于 `ρ = 25`，轨迹在两个区域之间振荡。

需要开始加载 SymPy：

```
import sympy as sp
sp.init_printing()
```

然后定义必要的符号并求解方程 `f(t, x) = 0`：

```
rho = sp.Symbol(r"\rho")
sigma = sp.Symbol(r"\sigma")
beta = sp.Symbol(r"\beta")
x,y,z,t = sp.symbols("x y z t")
vec = sp.Matrix([x,y,z])
steady = sp.solve(f(t, vec, rho=rho, sigma=sigma, beta=beta),
 ↪  vec)
steady
```

结论是，对于 `ρ > 1`，存在三个不动点。这三个不动点通过图 11.9 所示的分岔出现：

```
plot = None
for s in steady:
    cp = sp.plot(s[0].subs(beta,8/3),(rho,0,10), show=False,
     ↪  xlabel=r"$\rho$", ylabel="$x$")
    if plot:
        plot.extend(cp)
    else:
        plot = cp
plot.show()
```

![分岔图的图形表示：当 π 小于 1 时，零是唯一的稳态，而当 π 大于 1 时，存在三个不动点。](img/fig11_9.jpg)

图 11.9 作为 `ρ` 函数的分岔图。当 `ρ > 1` 时，存在两个额外的不动点，解可以收敛到其中一个或另一个，或者以混沌方式围绕两者振荡。

## 解答 11.5 三次波动方程 (!!)

该方程等价于以下系统：

$$\begin{matrix} \frac{\partial u}{\partial t} & {= v\ ,} & {u(0, \cdot )} & {= u_{0}\ ,} \\ \frac{\partial v}{\partial t} & {= \frac{\partial^{2}u}{\partial x^{2}} - u^{3}\ ,} & {v(0, \cdot )} & {= v_{0}\ .} \end{matrix}$$

这是练习 9.4 的直接应用。

函数 `f` 定义为：

$$\begin{array}{l} {f(t,u,v) = \begin{pmatrix} v_{0} \\ v_{1} \\ \vdots \\ v_{N - 1} \\ v_{N} \\ 0 \\ {\frac{u_{0} - 2u_{1} + u_{2}}{h^{2}} - u_{1}^{3}} \\ {\frac{u_{1} - 2u_{2} + u_{3}}{h^{2}} - u_{2}^{3}} \\ \vdots \\ {\frac{u_{N - 2} - 2u_{N - 1} + u_{N + 1}}{h^{2}} - u_{N - 1}^{3}} \\ 0 \end{pmatrix}} \end{array}$$

因此：

```
def f(t,uv):
    # number of discretizations
    N = len(uv)//2 -1
    # time derivative duv = {\dot{u}, \dot{v}}
    duv = np.zeros_like(uv)
    # derivative of u
    duv[:N+1] = uv[N+1:]
    # derivative of v
    duv[N+1] = 0
    duv[N+2:-1] = (uv[2:N+1] -2*uv[1:N] + uv[0:N-1])/h**2 -
     ↪  uv[1:N]**3
    duv[-1] = 0
    return duv
```

使用欧拉法，时间步长必须严格小于空间步长，以满足 Courant-Friedrichs-Lewy 条件并保证格式的稳定性。这里，我们选择四阶龙格-库塔法，时间步长为空间步长的 90%：

```
N = 1000 ; L = 100
x = np.linspace(-L,L,N+1)
h = x[1]-x[0]
t = np.arange(0,L,0.9*h)
# initial data
uv0 = np.zeros(2*N+2)
uv0[0:N+1] = np.exp(-x**2)
# resolution
sol = integrate(f,uv0,t,rk4)
```

Matplotlib 的动画模块允许通过在循环中捕获每一帧来创建视频：

```
import matplotlib.animation as manimation
# create empty figure
fig,ax = plt.subplots(figsize=(8,5))
plot, = ax.plot([], [])
ax.set_xlim(-L, L)
ax.set_ylim(-1, 1)
# write the movie at 200dpi and 15fps
writer = manimation.FFMpegWriter(fps=15)
with writer.saving(fig, "nonlinear-wave.mp4", 200):
    for i in range(len(t)):
        ax.set_title(r"Solution of the non-linear wave
         ↪  equation $t = {:.2f}$".format(t[i]))
        plot.set_data(x, sol[i][0:N+1])
        writer.grab_frame()
```



第 100 张图像如图 11.10 所示。

![三次波动方程的图形表示：解的支撑区间为[-25,25]。](images/fig11_10.jpg)

图 11.10 初始数据为 *u*0 = *e*^(−*x*²) 和 *v*0 = 0 时，*t* = 18 时刻的三次波动方程解。

# 第 12 章 数据科学

DOI: [10.1201/9781003565451-12](https://doi.org/10.1201/9781003565451-12)

数据科学的方法论是利用可用数据（通常是大量数据）来回答问题。使用 Python 的默认数据结构或 NumPy 处理大量数据并不十分实用。首先，将介绍专为数据分析设计的 Pandas 模块。Pandas 文档可在以下地址获取：[`pandas.pydata.org/docs/`](https://pandas.pydata.org/docs/)。

要加载 Pandas 模块，通常按如下方式操作：

```python
import pandas as pd
```

接下来，将通过统计以特定数字开头的数字比例以及确定趋势来分析真实数据。最后，将探讨机器学习的三个方面，包括手写数字识别、自动微分和神经网络的使用。

## 涵盖的概念

*   数据导入与分析

*   Pandas 的使用

*   本福特定律

*   最小二乘法

*   图像分类

*   自动微分

*   神经网络

## 练习

## 练习 12.1 Pandas 入门

**创建：** 在 Pandas 中，数据表是一个 `DataFrame`，可以从字典手动构建一个表，例如：

```python
df = pd.DataFrame(
    {
        "Name": [
            "Braund, Mr. Owen Harris",
            "Allen, Mr. William Henry",
            "Bonnell, Miss. Elizabeth",
        ],
        "Age": [22, 35, 58],
        "Sex": ["male", "male", "female"],
    }
)
```

在 Jupyter Lab 中，只需执行单元格：

```python
df
```

即可显示该表。可以看到，它由三列（带有给定标签）和三行组成，默认情况下行由整数标记。

**列提取：** `DataFrame` 的单列称为 `Series`，可以轻松提取：

```python
df["Age"]
```

可以对这样的列进行简单的统计，例如，确定最年长的人和平均年龄：

```python
df["Age"].max(), df["Age"].mean()
```

也可以提取两列：

```python
df[["Age", "Sex"]]
```

**创建新列：** 也可以添加额外的数据，例如，一个包含年龄倒数乘以 100 的新列：

```python
df["Age inv"] = 100/df["Age"]
df
```

我们注意到，此类操作是逐元素的，因此不需要循环，与 NumPy 的精神相同，即使对于更复杂的逻辑也是如此：

```python
def myfunction(l):
    if l["Sex"] == "male":
        return l["Age"]+5
    else:
        return l["Age"]+2
df["Age new"] = df.apply(myfunction, axis=1)
```

**行提取：** 选择满足某些条件的行非常重要且相当简单，例如，年龄超过 30 岁的人：

```python
df[df["Age"]>30]
```

或年龄超过 30 岁的女性：

```python
df[(df["Age"]>30) & (df["Sex"]=="female")]
```

这个概念与 NumPy 索引非常相似。对于更复杂的选择，我们可以使用以下语法：

```python
value=3
df.query(''Age inv''>@value and Sex=="male"')
```

**切片：** 与 NumPy 类似，可以使用切片来选择表的一部分：

```python
df.loc[0:1, "Sex":"Age new"]
```

注意，端点包含在内，这与标准 Python 方法不同。但是，以下是不包含端点的切片：

```python
df.iloc[0:2,3:5]
```

**绘图：** 最后，数据可以用多种方式以图形方式表示。最简单的方法是：

```python
df.plot(x="Name", y=["Age","Age inv"])
```

*   **a.** 在以下地址下载世界银行的教育数据（CSV 格式）：[`data.worldbank.org/topic/education`](https://data.worldbank.org/topic/education)。

*   **b.** 通过检查前面的文件，提取创建两列表格所需的数据，第一列包含国家代码，第二列包含国家名称。

    *提示：使用 `read_csv` 函数通过 Pandas 读取 CSV 文件*。

*   **c.** 查阅 `rename` 和 `set_index` 函数的文档，将列标签重命名为 `code` 和 `country`，然后将国家代码设置为行索引。目标是之后可以通过函数 `loc["FRA"]` 从代码确定国家名称。

*   **d.** 从上表中确定津巴布韦的代码。

*   **e.** 从上面下载的数据中确定与失业率和至少拥有硕士学位的人口比例相关的代码。

    *提示：在文件 `Metadata_Indicator…` 中搜索“Unemployment”和“Master”字符串*。

*   **f.** 绘制法国失业率的演变图。

    *提示：文件 `API…` 包含一个标题，实际上从第 5 行开始；使用 `skiprows=4` 选项忽略标题*。

*   **g.** 编写一个函数 `time_plot(code, countries)` 来绘制 `countries` 列表中各国 `code` 指标的时间演变。在不同国家的失业率和至少拥有硕士学位的人口比例上测试它。

## 练习 12.2 本福特定律

本福特定律预测，在统计上，在一个给定数字列表中，其中一个数字以数字 1 开头的概率大于以数字 9 开头的概率。更准确地说，本福特定律预测一个数字以数字 *d* 开头的概率为：

$$\begin{array}{l} {p_{d} = \log_{10}\left( 1 + \frac{1}{d} \right)\ ,} \end{array}$$

其中 `log[10]` 是以 10 为底的对数。可以验证，本福特定律是唯一在单位变化下保持不变的定律，*即*，通过将列表中的数字乘以一个常数，前面的概率保持不变。

*   **a.** 编写一个函数 `firstdigit(n)`，对于给定的数字 `n` 返回其第一位数字，以及一个函数 `occurrences(lst)`，返回 `lst` 中第一位数字的出现次数。

    *提示：使 `occurrences` 函数即使在列表包含零时也能工作，方法是忽略它们*。

*   **b.** 通过将经验直方图与本福特定律进行比较，检查本福特定律是否似乎适用于数字序列 (2^(*n*))[*n* ∈ ℕ]。

*   **c.** 检查本福特定律是否似乎适用于数字序列 (3*n* + 1)[*n* ∈ ℕ]。

*   **d.** 访问 INSEE 网站，地址为：[`www.insee.fr/fr/statistiques/7631680`](https://www.insee.fr/fr/statistiques/7631680)，下载包含按性别和年龄分组的法国人口数据的 CSV 格式文件 (`POP1A`)。导入这些数据以获得按邮政编码、性别和年龄组划分的人口。

    *提示：有关如何读取文件的文档可在以下地址获取：* [`docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files`](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)。

*   **e.** 确定所有按邮政编码、性别和年龄划分的人口列表是否遵循本福特定律。

*   **f.** 将前面的数据求和，得到按邮政编码划分的人口列表，并确定它是否遵循本福特定律。

*   **g.** 重复前面两个问题，但使用未分组年龄的人口文件 `POP1B` 并使用 Pandas。

*   **h.** !! 访问 INSEE 网站或其他地方，下载您喜欢的数据集，并测试它是否遵循本福特定律。

    *提示：例如，使用可在以下地址获取的法国政府详细账户数据：* [`www.data.gouv.fr/fr/datasets/donnees-de-comptabilite-generale-de-letat/`](https://www.data.gouv.fr/fr/datasets/donnees-de-comptabilite-generale-de-letat/)。

## 练习 12.3 最小二乘法




## a. 人口数据重用与函数编写

重用法国国家统计局（INSEE）按性别和年龄划分的人口数据 `POP1B`。编写一个函数 `pop(code)`，该函数以邮政编码 `code` 为参数，返回该市镇按年龄划分的人口列表或 NumPy 向量（不区分男女）。使用此函数确定居住在邮政编码 `75102` 的总人口数。

## b. 人口比例绘图与最小二乘拟合

编写一个函数 `plot_pop(code)`，用于绘制邮政编码为 `code` 的市镇中，按年龄划分的人口比例（按市镇总人口归一化）曲线（不区分男女）。测试邮政编码为 `13201` 和 `75102` 的市镇。

对于给定的市镇，若用 *p*(*a*) 表示年龄为 *a* 的人口比例，我们寻找系数 *r*[0], *r*[1], *r*[2]，使得以下规律：

$$\begin{array}{l} {p(a) = r_{0} + r_{1}a + r_{2}a^{2}} \end{array}$$

在年龄 *a* ≥ 25 时得到最佳拟合。为此，我们求解最小二乘问题：

$$\begin{array}{l} {\min\limits_{\mathbf{r} \in \mathbb{R}^{3}} \parallel X\mathbf{r} - \mathbf{p} \parallel^{2}\ ,} \end{array}$$

其中，记年龄向量 **a** = (25, 26, …, 100)，`X` 是大小为 76 × 3 的矩阵，满足 `X[i, 1] = 1`，`X[i, 2] = a[i]`，`X[i, 3] = a[i]²`，而 **p** 是按年龄划分的人口向量 `p[i] = p(a[i])`。该问题的解为 **r** = (*r*[0], *r*[1], *r*[2]) ∈ ℝ³。此解满足方程：

$$\begin{array}{l} {X^{\mathsf{T}}X\mathbf{r} = X^{\mathsf{T}}\mathbf{p},} \end{array}$$

其中 `X^T` 是 `X` 的转置。

## c. 矩阵构建与求解

对于邮政编码为 `13201` 的市镇，构建矩阵 `X` 和向量 **p**，然后求解 **r**。

## d. 理论曲线绘制

对于邮政编码为 `13201` 和 `75102` 的市镇，绘制理论曲线 `r[0] + r[1]a + r[2]a²` 随年龄变化的图像，并叠加在数据上。

## 练习 12.4 手写数字识别

本练习的目标是对图像中的手写数字进行分类，*即*，识别手写数字。这是机器学习的一个简单示例，也是自动读取支票或邮政编码的首批工业应用之一。

扫描的手写数字数据集来自 UCI ML 仓库。有两种方法导入此数据集。如果已安装 `scikit-learn` 包（导入名为 `sklearn`），只需运行：

```
from sklearn.datasets import load_digits
digits = load_digits()
X, y = digits.data, digits.target
```

如果 `sklearn` 模块不可用，可以使用以下命令加载数据：

```
import urllib.request, gzip, io
# download link
url = "https://raw.githubusercontent.com/scikit-learn/ ⌋
 ↪  scikit-learn/main/sklearn/datasets/data/digits.csv.gz"
# download gz file
file = urllib.request.urlopen(url)
# extracts the gz file
file = gzip.GzipFile(fileobj=io.BytesIO(file.read()))
# import txt file
digits = np.loadtxt(file, delimiter =',')
# extract images and labels
X, y = digits[:,:-1], digits[:,-1]
```

在两种情况下，`X` 都是一个 NumPy 数组，包含大量手写数字化数字的示例，存储在 8 × 8 像素的图像中，表示为 64 个浮点数的数组。变量 `y` 包含对应于数字化数字的 0 到 9 之间的整数。这被称为 *标签*。

### a. 数据维度与样本数量

确定 `X` 和 `y` 的维度，并推断数据库中包含的示例数量。

### b. 显示特定索引数据

显示与索引 `idx=12` 关联的 `X` 中的数据。这是 `X` 表的第 12 行（从零开始编号）。

### c. 图像显示与数字识别

使用 NumPy 函数 `reshape` 和 Matplotlib 函数 `imshow`，显示索引 `idx=12` 的图像。你可以在 `imshow` 调用中使用参数 `cmap='gray'` 以灰度显示结果。这种方式编码的是哪个数字？

对于每个数字类别（从 0 到 9），思路是计算其质心，*即*，该类别的“平均”表示。

### d. 定义特定数字子表

定义对应于所有数字化 0 数字的 `X` 和 `y` 子表。

### e. 计算“平均零”

对于上一题中的所有零，计算每个像素的平均值，以定义“平均零”。

### f. 绘制所有数字的平均图像

对于从 0 到 9 的所有数字，将相关的平均图像绘制在同一行，如 图 12.1 所示。

![一行中，数字化十个数字的平均值表示。](img/fig12_1.jpg)

图 12.1 数字化图形的平均值。

*提示：使用 Matplotlib 的* `subplot` *函数*。

最后，我们将实现自己的分类器：对于一个新的数字化数字图像，我们将预测其平均数字最接近的类别。为此，我们将数据集分成大小相似的两部分：第一部分用作训练数据（`X_train` 和 `y_train`），第二部分用作测试数据（`X_test` 和 `y_test`）。

### g. 定义训练集与测试集变量

定义变量：`X_train`、`y_train`、`X_test` 和 `y_test`。

### h. 计算训练集各类别质心

对于训练集中的每个数字，计算从 0 到 9 各类别的质心（*即*，平均数字）。注意包含所有平均值的变量名为 `centroids_train`。

### i. 编写最近质心分类函数

编写一个函数，给定测试集（`X_test`）中的一个数字，返回在欧几里得范数下最接近的 `centroids_train` 中的质心。

### j. 评估分类准确率

最后，使用 `y_test` 评估获得的数字是否对应于真实数字，并推断测试集上正确预测的百分比估计值。

## 练习 12.5 自动微分 (!)

本练习的目标是介绍机器学习的基本构建模块之一：自动微分。这是一种以对用户几乎透明的方式计算 Python 函数导数或梯度的技术。给定某个 Python 函数 `f(x)`，自动微分的目标是使用户计算 `f` 在点 `x=1` 处的导数，与计算 `f(1)` 一样容易，即使函数 *f* 很复杂。这是使机器学习能够通过优化复杂的非线性函数来学习参数的基本构建模块。

自动微分背后的思想是使用复合函数的求导法则和基本函数的导数知识。实际上，一个 Python 函数“只是”基本函数（或指令）的复合。

为简单起见，我们这里只关注 ℝ 上函数的复合。对于任意 *i* ∈ {0, 1, …, *n*}，令 *f*[*i*] : ℝ 是一个导数已知的初等函数。考虑前 *i* ≤ *n* 个函数的复合：

$$\begin{array}{l} {F_{i} = f_{i} \circ f_{i - 1} \circ \cdots \circ f_{1} \circ f_{0}\ .} \end{array}$$

其导数由复合函数法则（或链式法则）给出：

$$\begin{array}{l} {F_{i}^{\prime} = (f_{i} \circ F_{i - 1})^{\prime} = (f_{i}^{\prime} \circ F_{i - 1}) \cdot F_{i - 1}^{\prime}\ .} \end{array}$$

这提供了一种递归计算 *F*[*n*]^′ 的方法，锚点为 *F*[0]^′ = *f*[0]^′。为了计算给定 *x* 时 *F**n* 的值，Python 会依次计算 *F*0，然后 *F*1，*F*2，直到 *F**n*。自动微分包括同时或稍后计算 *F*[0]^′(*x*)，*F*[1]^′(*x*) 直到 *F*[*n*]^′(*x*)。

请注意，自动微分既不是数值近似，也不是符号计算。事实上，导数值是精确确定的（达到机器精度），而数值近似则不然：

$$\begin{array}{l} {f^{\prime}(x) \approx \frac{f(x + h) - f(x)}{h}\ ,} \end{array}$$

其中 *h* > 0 很小。它也不是符号计算，因为自动微分中没有符号，只有实数。自动微分计算给定点处的导数值，而符号微分则对任何符号进行此操作。





## a. 第一步是定义初等函数的导数。为此，需要为初等函数 `sin`、`cos`、`op : x ↦ -x`、`inv : x ↦ x^(-1)` 和 `square : x ↦ x²` 手动构建元组 $\overset{\sim}{f} = (f,f^{\prime})$。

## b. 函数的复合 $F[n] = f[n] \circ f[n-1] \circ \cdots \circ f[1] \circ f[0]$ 在 Python 中将存储为元组列表 $\lbrack{\overset{\sim}{f}}_{0},{\overset{\sim}{f}}_{1},\ldots,{\overset{\sim}{f}}_{n}\rbrack$。在 Python 中，定义对应于以下函数的复合：

$$\begin{array}{l} {F(x) = \cos\left( \frac{1}{\sin( - \cos x^{2})^{2}} \right).} \end{array}$$

## c. 编写一个函数 `eval(list, x)`，该函数给定一个定义函数复合 $F[n]$ 的元组列表，返回 $Fn$。在前面的示例上进行测试。

## d. 编写一个函数 `autodiff(list, x)`，该函数给定一个定义函数复合 $F[n]$ 的元组列表，返回 $Fn$ 和 $F[n]^{\prime}(x)$。再次在同一个示例上进行测试。

前面的方法只允许单变量函数的复合，这非常有限，因为加法和乘法是双变量函数。其思想是能够考虑更复杂的函数，例如：

$$\begin{array}{l} {G(x) = \frac{\cos(x)}{\sin(x) + \cos(x)\sin(x^{2})}\ .} \end{array}$$

## e. 与之前一样，以元组形式实现加法函数 `add : x, y ↦ x + y` 和乘法函数 `mult : x, y ↦ xy`。

## f. 前面的函数 $G$ 不能再在 Python 中表示为复合列表，因为它具有图的结构：

![一个表示数学运算的树状结构图。它以乘法为根节点，分支为两个操作：余弦和逆。逆分支连接到加法，加法进一步分支为正弦和另一个乘法。第二个乘法操作有两个分支：余弦和正弦。正弦分支最终指向平方。](img/ufig12_1.jpg)

我们选择将其在 Python 中存储为列表的列表，其中每个列表的第一个元素是要应用的函数，参数是后续的子节点。对于上面的示例 $G$：

```
myG = [mult, [cos], [inv, [add, [sin], [mult, [cos], [sin,
↪  [square]]]]]]
```

将前面的简单复合 $F$ 以及以下函数写成这种新形式：

$$\begin{array}{l} {H(x) = \frac{\cos(x^{2}) + \sin x}{\cos x + 2\sin(x^{- 1})}\ .} \end{array}$$

## g. 编写一个函数 `eval(list,x)`，用于计算上述列表形式的表达式在 x 处的值。在函数 `F`、`G` 和 `H` 上进行测试。

## h. !! 编写一个函数 `autodiff(list,x)`，除了返回函数在 x 处的值外，还返回其导数在 x 处的值。

## i. !! 前面的实现具体使用起来不太方便。实际上，自动微分是通过重载基本操作来编码的，以便对用户相对透明。使用 JAX 或 PyTorch 包，通过自动微分确定以下函数在 x=0.4 处的导数：

```python
def f(x):
    for i in range(50):
        if x>0.5:
            x = 3.7*x*(1-x)
        else:
            x = 3*x*(1-x)
    return x
```

最后，与数值微分进行比较。

*提示：关于使用 JAX 进行自动微分的文档地址为：* [`jax.readthedocs.io/en/latest/automatic-differentiation.html`](https://jax.readthedocs.io/en/latest/automatic-differentiation.html)，关于使用 PyTorch 的文档地址为：[`pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html`](https://pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html)。

## 练习 12.6 神经网络 (!)

本练习的目的是介绍神经网络的概念，用于寻找一个仅已知其带噪声评估的实函数。更具体地说，考虑由以下公式定义的函数 $f : [0, 1] \rightarrow \mathbb{R}$：

$$\begin{array}{l} {f(x) = 1 + \sin(4\cos x)^{2}\ ,} \end{array}$$

并考虑由 $f$ 的 500 次带噪声评估生成的数据：

```python
rng = np.random.default_rng(123456)
f = lambda x: 0.1 + np.sin(4*np.cos(x))**2
x = rng.random(500)
y = f(x) + rng.normal(0,0.1,500)
```

目标是忘记数据是以这种方式生成的，并仅从 x 和 y 中找到一个近似 $f$ 的函数。为此，将使用单层神经网络，我们称之为从数据中学习函数。其原理是将学习到的函数构造为以下形式：

$$\begin{array}{l} {f_{\mathbf{\omega}}(x) = \frac{1}{n}\sum\limits_{i = 0}^{n - 1}w_{i}\sigma(a_{i}x + b_{i})\ ,} \end{array}$$

其中 $\mathbf{\omega} = (\mathbf{a}, \mathbf{b}, \mathbf{w}) \in \mathbb{R}^{(n)} \times \mathbb{R}^{(n)} \times \mathbb{R}^{(n)}$ 是待确定的参数，$\sigma$ 是 sigmoid 函数：

$$\begin{array}{l} {\sigma(x) = \frac{1}{1 + e^{- x}}\ .} \end{array}$$

这是一个具有 $n$ 个神经元的单层神经网络。其原理是将 $n$ 个非线性函数（sigmoid 函数）求和，这些函数具有输入权重 $\mathbf{a} = (a[i])_{i=0}^{n-1}$、偏置 $\mathbf{b} = (b[i])_{i=0}^{n-1}$ 和输出权重 $\mathbf{w} = (w[i])_{i=0}^{n-1}$。选择参数以最小化以下代价函数：

$$\begin{array}{l} {J(\mathbf{\omega}) = \sum\limits_{k = 0}^{499}\left( f_{\mathbf{\omega}}(x_{k}) - y_{k} \right)^{2}\ .} \end{array}$$

在参数 $\mathbf{\omega}$ 上最小化 $J$ 的策略是执行梯度下降，从参数的随机值 $\mathbf{\omega}[0]$ 开始，然后依次定义：

$$\begin{array}{l} {\mathbf{\omega}_{i + 1} = \mathbf{\omega}_{i} - \eta J^{\prime}(\mathbf{\omega}_{i})\ ,} \end{array}$$

其中 $J^{\prime}(\mathbf{\omega})$ 是 $J(\mathbf{\omega})$ 关于参数的梯度，$\eta \in (0, 1]$ 是一个称为学习率的参数。梯度下降算法的思想是沿着梯度最大的方向移动参数，以最小化 $J(\mathbf{\omega})$。这被称为参数学习。

## a. 绘制数据 x 和 y 以及函数 $f$。

## b. 计算函数 $f$ 的代价函数 $J$ 的值：

$$\begin{array}{l} {J_{f} = \sum\limits_{k = 0}^{499}\left( f(x_{k}) - y_{k} \right)^{2}\ .} \end{array}$$

## c. 在 Python 中定义 sigmoid 函数 $\sigma$ 及其导数 $\sigma^{\prime}$，并图形化表示 sigmoid 函数。

## d. 在 Python 中实现一个函数 `F(x,omega)`，对应于函数 $f[\mathbf{\omega}}(x)$。使函数 `F(x,omega)` 向量化，*即*，如果 $x = (x[0], x[1], \ldots, x[k-1]) \in \mathbb{R}^{(k)}$，则该函数应返回 $(f[\mathbf{\omega}}(x[0]), f[\mathbf{\omega}}(x[1]), \ldots, f[\mathbf{\omega}}(x[k-1]))$。

## e. 手动计算 $f[\mathbf{\omega}}(x)$ 关于 $\mathbf{\omega}$（而不是关于 $x$）的梯度，并在 Python 中实现该梯度，注意它也应该是向量化的。

## f. 在 Python 中实现 $J(\mathbf{\omega})$ 及其梯度 $J^{\prime}(\mathbf{\omega})$。

## g. 使用学习率 $\eta = 0.01$ 和四个神经元，学习参数 $\mathbf{\omega} \in \mathbb{R}^{(12)}$，使其趋于最小化 $J$。将学习到的函数 $f[\mathbf{\omega}}$ 的代价函数 $J(\mathbf{\omega})$ 的值与函数 $f$ 的代价函数 $J[f]$ 的值进行比较。绘制这些参数下函数 $f[\mathbf{\omega}}$ 关于 $x$ 的图像，并与函数 $f$ 进行比较。

## 解答

## 解答 12.1 Pandas 入门

你可以使用计算机的浏览器下载文件，然后解压缩，但也可以用 Python 来完成：




```
import urllib.request, zipfile, io
url = "https://api.worldbank.org/v2/en/topic/4?downloadformat=csv"
# 下载 zip 文件
file = urllib.request.urlopen(url)
# 解压 zip 文件
# （io.BytesIO 创建一个用于内存解压的伪文件）
zipper = zipfile.ZipFile(io.BytesIO(file.read()))
# 列出存在的文件
zipper.namelist()
```

文件 `Metadata_Country…` 包含国家信息。只需提取该文件并导入即可：

```python
# 打开包含国家的 csv 文件
filename = [l for l in zipper.namelist() if l.startswith("Metadata_Country")][0]
f = zipper.open(filename)
meta_country = pd.read_csv(f)
meta_country
```

最后提取所需数据：

```python
countries = meta_country[["Country Code", "TableName"]]
```

首先，重命名列，然后将第一列转换为索引：

```python
countries = countries.rename(columns={"Country Code": "code", "TableName": "country"})
countries = countries.set_index("code")
countries
```

然后，根据国家代码确定其全名：

```python
countries.loc["FRA"]
```

首先，选择包含津巴布韦的行，然后取第一行并提取代码：

```python
countries[countries["country"] == "Zimbabwe"].iloc[0].name
```

第一步是导入文件 `Metadata_Indicator…`：

```python
filename = [l for l in zipper.namelist() if l.startswith("Metadata_Indicator")][0]
meta = pd.read_csv(zipper.open(filename))
meta
```

然后在 `INDICATOR_NAME` 列中搜索 "Unemployment"：

```python
meta[meta['INDICATOR_NAME'].str.contains('Unemployment')]
```

因此，与失业率相关的代码是 `SL.UEM.TOTL.ZS`。同样，拥有至少硕士学位的人口比例代码为：

```python
meta[meta['INDICATOR_NAME'].str.contains('Master')]
```

我们找到 `SE.TER.CUAT.MS.ZS`。

第一步是导入数据，忽略前几行标题：

```python
filename = [l for l in zipper.namelist() if l.startswith("API")][0]
data = pd.read_csv(zipper.open(filename), skiprows=4)
data
```

然后，选择法国的失业数据：

```python
df = data.query('`Country Code` == "FRA" and `Indicator Code` == "SL.UEM.TOTL.ZS"')
df
```

现在的问题是数据都在一行中，而我们希望将年份作为一列。为此，选择要提取的年份范围并进行转置：

```python
df = df.loc[:,"1990":"2022"].T
df
```

最后，图形化表示就很容易了：

```python
df.columns = ["France"]
df.plot()
```

第一条指令只是将列名重命名为 "France"，从而在图表上显示正确的标签。

以下函数可用于图形化表示多个国家某个指标的时间演变：

```python
def time_plot(code, countries, title=""):
    df = data.query('`Country Code` in @countries and `Indicator Code` == @code')
    df = df.set_index('Country Name')
    df = df.loc[:,"1990":"2022"].T
    df.plot(title=title)
```

最后，测试失业率：

```python
time_plot("SL.UEM.TOTL.ZS", ["FRA", "USA", "CHE", "ZWE"], title="失业率的演变")
```

以及硕士学位比例：

```python
time_plot("SE.TER.CUAT.MS.ZS", ["FRA", "USA", "CHE", "ZWE"], title="硕士学位比例的演变")
```

其中一些数据不幸缺失。

## 解答 12.2 本福特定律

只需将数字转换为字符串，然后选择第一个字符并将其转换回整数：

```python
def firstdigit(n):
    return int(str(n)[0])
```

确定每个数字的出现次数：

```python
def occurrences(lst):
    out = 9*[0]
    for d in lst:
        if d != 0:
            out[d-1] += 1
    return out
```

生成序列前 10⁴ 个数字的首位数：

```python
N = 10_000
liste = [2**n for n in range(N)]
freq = occurrences(map(firstdigit, liste))
```

这种方法相当慢，几乎不适用于更多项。原因是将大整数转换为十进制表示所需的时间。要对更多项进行统计，一种可能性是使用 `decimal` 模块，它保持数字的十进制表示，并轻松允许考虑 10⁵ 项或更多：

```python
import decimal
N = 100_000
liste = [decimal.Decimal(2)**n for n in range(N)]
freq = occurrences(map(firstdigit, liste))
```

最后，我们定义一个函数，用于生成频率列表的直方图：

```python
import numpy as np
import matplotlib.pyplot as plt

def compare(freq, title=""):
    N = sum(freq)
    plt.figure(figsize=(8,5))
    plt.title(title)
    # 根据本福特定律的出现次数
    benford = [N*np.log10(1+1/d) for d in range(1,10)]
    # 条形宽度
    width = 0.3
    plt.bar(np.arange(1,10)-width/2, benford, width, label="本福特定律")
    plt.bar(np.arange(1,10)+width/2, freq, width, label="数据")
    plt.xticks(range(1,10))
    plt.legend()
```

这使我们能够在 图 12.2 中看到，序列 2^(*n*) 极好地满足了本福特定律：

```python
compare(freq, title=r"$2^n$ 在 $0\leq n \leq 10⁵$ 时的频率")
```

![十个数字的频率与本福特定律的直方图图形比较：两者几乎无法区分。](img/fig12_2.jpg)

图 12.2 序列 2^(*n*) 中每个数字的出现次数。对于此序列，本福特定律得到了非常好的满足。

在这种情况下，本福特定律似乎不成立，如 图 12.3 所示：

```python
N = 100_000
liste = [3*n+1 for n in range(N)]
freq = occurrences(map(firstdigit, liste))
compare(freq, r"$3n+1$ 在 $0\leq n \leq 10⁵$ 时的频率")
```

![3n+1 的十个首位数的频率与本福特定律的直方图图形比较：1 和 2 的频率高且相等，其他数字的频率低且也相等。](img/fig12_3.jpg)

图 12.3 序列 3*n* + 1 的前几个数字不满足本福特定律。

以下实现自动下载文件，将其解压到内存中并读取：

```python
import urllib.request, zipfile, io
# 要下载的文件
url = "https://www.insee.fr/fr/statistiques/fichier/7631680/TD_POP1A_2020_csv.zip"
# 下载 zip 文件
file = urllib.request.urlopen(url)
# 解压 zip 文件
# （io.BytesIO 创建一个虚拟文件以在内存中解压）
zipper = zipfile.ZipFile(io.BytesIO(file.read()))
# 打开 CSV 文件
f = zipper.open("TD_POP1A_2020.csv")
```

等效地，可以手动将下载并解压的文件放在当前目录中并使用它：

```python
f = open("TD_POP1A_2020.csv", "rb")
```

然后，必须循环将数据导入列表：

```python
# 存储结果（邮政编码、年龄、人口）的列表
data = []
# 读取带有标签的第一行
f.readline()
# 循环所有剩余行
for line in f:
    # 以 UTF-8 解码行并分割字段
    line = line.decode().split(";")
    # 仅考虑有效行
    if len(line)==6:
        code = line[1] # 邮政编码
        sex = int(line[3]) # 性别
        age = int(line[4]) # 年龄
        pop = float(line[5]) # 人口
        # 添加到数据列表
        data.append((code,sex,age,pop))
```

数据相当好地遵循本福特定律，如 图 12.4 所示：

```python
lst = [firstdigit(v[-1]) for v in data]
freq = occurrences(lst)
compare(freq, "按邮政编码、性别和年龄组划分的人口")
```

![十个数字的频率与本福特定律的直方图图形比较：两者非常相似。](img/fig12_4.jpg)

图 12.4 每个市镇和每个年龄组的法国人口遵循本福特定律。

当按市镇聚合时，数据仍然很好地遵循本福特定律：



```
dic = {}
for v in data:
    # 索引邮政编码字典，并对相同编码的人口进行求和
    dic[v[0]] = dic.get(v[0],0) + v[-1]
lst = [firstdigit(p) for p in dic.values()]
freq = occurrences(lst)
compare(freq, "按邮政编码划分的人口")
```

使用 Pandas，导入操作是即时的：

```python
import pandas as pd
# 要下载的文件
url = "https://www.insee.fr/fr/statistiques/fichier/7631680/TD_POP1B_2020_csv.zip"
# pandas 自动下载并解压文件
data = pd.read_csv(url, sep=";", dtype={"CODGEO":str})
```

按未分组年龄划分的人口对本福特定律的遵循程度较差，如图 12.5 所示，因为在小城镇中，小数字被过度代表：

![与上图类似的表示，但数据与本福特定律之间的差异更大。](img/fig12_5.jpg)

图 12.5 通过获取按城镇和出生年份划分的人口列表，本福特定律的满足程度较低。实际上，数据的聚合度不够。

```python
freq = occurrences(data["NB"].apply(firstdigit))
compare(freq, "按邮政编码、性别和年龄划分的人口")
```

使用 Pandas，按城镇聚合数据得以简化：

```python
s = data.groupby(["CODGEO"])["NB"].sum()
freq = occurrences(s.apply(firstdigit))
compare(freq, "按邮政编码划分的人口")
```

例如，对于详细的法国政府账户：

```python
url = "https://www.data.gouv.fr/fr/datasets/r/f2b03519-de6f-4ca3-9eee-6a6004a414c9"
f = urllib.request.urlopen(url)
data = []
# 读取带标签的第一行
f.readline()
for line in f:
    # 以 ISO-8859-1 解码行并分割字段
    line = line.decode("iso-8859-1").split(";")
    # 2022 年账户
    val = line[8]
    # 移除标点符号和减号
    for c in [",", "-", " "]:
        val = val.replace(c,"")
    # 不保留缺失值
    if val != "":
        data.append(int(val))
```

图 12.6 显示 2022 年账户遵循本福特定律：

```python
liste = [firstdigit(v) for v in data]
freq = occurrences(liste)
compare(freq, "法国政府 2022 年账户")
```

![以直方图形式将十个数字的频率与本福特定律进行图形比较：两者非常相似。](img/fig12_6.jpg)

图 12.6 法国的总账户惊人地遵循本福特定律。

## 解决方案 12.3 最小二乘法

与之前一样，使用 Pandas 导入是即时的：

```python
url = "https://www.insee.fr/fr/statistiques/fichier/7631680/TD_POP1B_2020_csv.zip"
data = pd.read_csv(url, sep=";", dtype={"CODGEO":str})
```

然后，编写按邮政编码分组所需的函数：

```python
def pop(code):
    return data[data['CODGEO'] ==
     code].groupby('AGED100')['NB'].sum().values
```

获取所请求城镇的总人口非常简单：

```python
pop('75102').sum()
```

这将显示先前计算的数据：

```python
import matplotlib.pyplot as plt
def plot_pop(code):
    pop_code = pop(code)
    plt.plot(pop_code/pop_code.sum(),'.',label=code)
    plt.legend()
plot_pop('13201')
plot_pop('75102')
```

使用 NumPy 提取所请求的年龄范围：

```python
agemin = 25
a = np.arange(agemin,101)
pop_code = pop('13201')
frac_code = pop_code/pop_code.sum()
p = frac_code[agemin:]
X = np.array([np.ones(len(a)),a,a**2]).T
r = np.linalg.solve(np.dot(X.T,X),np.dot(X.T,p))
```

这完全是为了包装前面的代码以获得图 12.7：

```python
def plot_reg(code):
    agemin = 25
    a = np.arange(agemin,101)
    pop_code = pop(code)
    frac_code = pop_code/pop_code.sum()
    p = frac_code[agemin:]
    X = np.array([np.ones(len(a)),a,a**2]).T
    r = np.linalg.solve(np.dot(X.T,X),np.dot(X.T,p))
    plt.plot(a, p,'.', label=f"Data {code}")
    plt.plot(a, np.dot(X,r), label=f"Regression {code}")
    plt.legend()
plt.figure(figsize=(8,5))
plt.title("Second-order regression on population density by municipality")
plot_reg('13201')
plot_reg('75102')
```

![两个城镇中年龄的图形表示，以点形式与二阶回归曲线一起显示：可以看到回归曲线试图尽可能接近数据。](img/fig12_7.jpg)

图 12.7 两个法国城镇人口年龄结构的二阶回归。

## 解决方案 12.4 手写数字识别

`len` 函数可用于确定数组维度：

```python
len(X)
len(y)
len(X[0])
```

或使用 NumPy 数组的 `shape` 属性：

```python
X.shape
y.shape
```

这意味着数据库中有 1797 个示例。

只需显示 `X` 的第 12 个元素：

```python
idx=12
X[idx]
```

我们需要将大小为 64 的向量转换为大小为 8 × 8 的矩阵以进行显示：

```python
plt.imshow(X[idx].reshape(8,8),cmap='gray')
plt.title(f'Chiffre {y[idx]}')
```

因此，编码的数字确实是一个二，如 `y[idx]` 所示。

使用索引，这很简单：

```python
X0 = X[y==0]
y[y==0]
```

使用 `mean` 函数仅沿一个轴求平均值，以给出“平均零”：

```python
X0mean = np.mean(X0, axis=0)
plt.imshow(X0mean.reshape(8,8),cmap='gray')
plt.title('mean 0')
```

遍历数字 0 到 9：

```python
plt.figure(figsize=(8,1))
for i in range(10):
    mean=np.mean(X[y==i],axis=0)
    plt.subplot(1,10,i+1)
    plt.imshow(mean.reshape(8,8),cmap='gray')
    plt.title(f'mean {i}')
    plt.axis('off')
plt.tight_layout()
```

我们计算半长度，保持在整数范围内，然后计算所请求的变量：

```python
L = len(X)//2
X_train = X[:L]
y_train = y[:L]
X_test = X[L:]
y_test = y[L:]
```

以上几乎完成了：

```python
centroids_train = [np.mean(X_train[y_train==i],axis=0) for i
 in range(10)]
```

以下函数估计 `xt` 向量最接近哪个数字：

```python
def estimation(xt):
    dist = np.array([np.linalg.norm(xt-c) for c in
     centroids_train])
    chiffre = np.argmin(dist)
    return chiffre
```

我们定义带有测试数字估计值的向量：

```python
y_estim = np.apply_along_axis(estimation,1,X_test)
```

这允许将 `y_estim` 与 `y_test` 进行比较：

```python
np.mean(y_estim==y_test)
```

以确定算法在近 90% 的情况下预测正确。

## 解决方案 12.5 自动微分 (!)

所请求的元组使用 NumPy 函数定义：

```python
sin = (np.sin, np.cos)
cos = (np.cos, lambda x: -np.sin(x))
op = (lambda x: -x, lambda x: -1)
inv = (lambda x: 1/x, lambda x: -1/x**2)
square = (lambda x: x**2, lambda x: 2*x)
```

请注意，`-np.sin` 在 Python 中未定义，并且 *x* ↦ −*x* 的导数是函数 *x* ↦ −1，而不仅仅是数字 −1。

这仅仅是列出操作序列的问题：

```python
myF = [square, cos, op, sin, square, inv, cos]
```

这涉及遍历元组列表并每次应用函数：

```python
def eval(liste, x):
    for f,fp in liste:
        x = f(x)
    return x
```

在前面的示例中，这给出：

```python
eval(myF,2)
```

这对应于经典的 NumPy 求值：

```python
F = lambda x: np.cos(1/np.sin(-np.cos(x**2))**2)
F(2)
```

这涉及实现递推公式 *F*[*i*]^′ = (*f*[*i*]^′ ∘ *F*[*i* − 1]) ⋅ *F*[*i* − 1]^′：

```python
def autodiff(liste, x):
    Fi = x
    Fpi = 1
    for f,fp in liste:
        Fpi = fp(Fi)*Fpi
        Fi = f(Fi)
    return Fi,Fpi
```

在同一个示例上：

```python
autodiff(myF,2)
```

导数的数值近似给出类似结果：

```python
h = 1e-10
(F(2+h)-F(2))/h
```

其思想是将它们实现为两个变量的函数，元组的第二部分是梯度：

```python
add = (lambda x,y: x+y, lambda x,y: [1,1])
mult = (lambda x,y: x*y, lambda x,y: [y,x])
```



与之前`F`的表示相比，顺序被颠倒了，并且需要更多的括号：

```
myF = [cos, [inv, [square, [sin, [op, [cos, [square]]]]]]]
```

对于函数`H`，其图形为：

![一个表示一系列数学运算的树状结构。根节点标记为乘法，它分出两条路径。第一条路径通向加法，进一步分支为余弦和正弦，其中余弦通向平方。从根节点出发的第二条路径通向逆运算，分支到另一个加法运算。这个加法进一步分支为余弦和乘法。乘法分支又分为余弦、正弦和数字 2。正弦分支通向逆运算，展示了数学运算的层次结构。](img/ufig12_2.jpg)

因此：

```
two = (lambda x: 2*x, lambda x: 2)
myH = [mult, [add, [sin], [cos, [square]]], [inv, [add,
  [cos], [mult, [two], [sin, [inv]]]]]]
```

最简单的方法是定义一个递归函数，先在叶子节点（*即*，没有子节点的节点）上求值函数，然后在子节点上求值：

```
def eval(liste, x):
  # 函数及其导数
  f, fp = liste[0]
  # 叶子节点：在 x 上求值 f
  if len(liste) == 1:
      return f(x)
  # 否则在子节点上求值 f
  else:
      Fi = [eval(liste[i], x) for i in range(1,
        len(liste))]
      return f(*Fi)
```

在函数`F`上，我们恢复了之前的结果：

```
eval(myF,2)
```

对于函数`G`，我们得到：

```
eval(myG,2)
```

这与经典评估一致：

```
G = lambda x: np.cos(x) / (np.sin(x) +
  np.cos(x)*np.sin(x**2))
G(2)
```

同样适用于`H`：

```
H = lambda x: (np.sin(x)+np.cos(x**2)) / (np.cos(x) +
  2*np.sin(1/x))
eval(myH,2) - H(2)
```

元组（`f[i]`, `f[i]`'）每次都被求值，链式法则变成了矩阵乘法：

```
def autodiff(liste, x):
  # 函数及其导数
  f, fp = liste[0]
  # 叶子节点：在 x 上求值 f 和 f'
  # x 此时是一个实数
  if len(liste) == 1:
      return f(x), fp(x)
  # 否则在子节点上求值 f
  # x 此时是一个元组 (Fi, Fpi)
  else:
      # 在子节点上进行自动微分
      out = [autodiff(liste[i], x) for i in range(1,
        len(liste))]
      # 子节点值的列表
      Fi = [t[0] for t in out]
      # 子节点导数的列表
      Fpi = [t[1] for t in out]
      # 单变量函数的情况
      if len(out) == 1: Fpi = Fpi[0]
      # 应用链式法则
      return f(*Fi), np.dot(fp(*Fi), Fpi)
```

然后，我们在`G`上测试：

```
autodiff(myG,2)
```

这与导数的数值近似非常吻合：

```
(G(2+h)-G(2))/h
```

最后，在`H`上测试：

```
autodiff(myH,2)[0] - H(2), autodiff(myH,2)[1] -
  (H(2+h)-H(2))/h
```

使用 JAX，你只需要导入`grad`：

```
from jax import grad
```

然后结果可以轻松获得：

```
grad(f)(0.4)
```

使用 PyTorch，则稍微复杂一些：你需要将`x`定义为一个启用了自动微分的张量：

```
import torch
x = torch.tensor(0.4, requires_grad=True)
```

下一步是在`x`上求值函数`f`，然后计算导数值：

```
fx = f(x)
fx.backward()
x.grad
```

注意，数值微分在这个例子上非常不稳定：

```
h=1e-14
(f(0.4+h)-f(0.4))/h
```

因为该函数包含一个由 50 次组合而成的跳跃。

## 解答 12.6 神经网络 (!)

只需使用 Matplotlib：

```
xx = np.linspace(0,1,100)
plt.plot(x, y, ".")
plt.plot(xx, f(xx))
```

我们观察到数据遵循`f`函数，但噪声相对较高。

问题在于取平方和：

```
np.sum((f(x) - y)**2)
```

Sigmoid 函数只需用 NumPy 定义：

```
def sigmoid(z):
   return 1/(1 + np.exp(-z))
```

导数通过手工计算：

```
def Dsigmoid(z):
   return np.exp(-z)/(1 + np.exp(-z))**2
```

最后，sigmoid 的图形表示是一个函数，当`x` → −∞时为 0，当`x` → ∞时为 1，并在两者之间平滑且递增地插值：

```
xx = np.linspace(-10,10,100)
plt.plot(xx,sigmoid(xx))
```

对于实数`x`，对应于`fω`的函数在 Python 中由以下给出：

```
def F(x, omega):
   a, b, w = omega
   return np.sum(sigmoid(a*x + b)*w)/len(w)
```

当`x`是 NumPy 向量时，必须扩展参数维度，并仅在第一个轴上求和：

```
def F(x, omega):
   a, b, w = omega[..., np.newaxis]
   return np.sum(sigmoid(a*x + b)*w, axis=0)/len(w)
```

`fω`关于`ω = (a, b, w)`的梯度是：

$$\begin{array}{l} {\frac{\partial f_{\mathbf{\omega}}(x)}{\partial\mathbf{\omega}} = \left( \frac{\partial f_{\mathbf{\omega}}(x)}{\partial\mathbf{a}},\frac{\partial f_{\mathbf{\omega}}(x)}{\partial\mathbf{b}},\frac{\partial f_{\mathbf{\omega}}(x)}{\partial\mathbf{w}} \right)\ ,} \end{array}$$

其中

$$\begin{array}{ll} \frac{\partial f_{\mathbf{\omega}}(x)}{\partial a_{i}} & {= \frac{1}{n}w_{i}\sigma^{\prime}(a_{i}x + b_{i})x\ ,} \\ \frac{\partial f_{\mathbf{\omega}}(x)}{\partial b_{i}} & {= \frac{1}{n}w_{i}\sigma^{\prime}(a_{i}x + b_{i})\ ,} \\ \frac{\partial f_{\mathbf{\omega}}(x)}{\partial w_{i}} & {= \frac{1}{n}\sigma^{\prime}(a_{i}x + b_{i})\ .} \end{array}$$

在 Python 中，对于 NumPy 向量`x`，思路是将关于三个参数向量的梯度连接起来：

```
def DF(w, omega):
   a, b, w = omega[..., np.newaxis]
   return np.stack([Dsigmoid(a*x + b)*w*x, Dsigmoid(a*x +
     b)*w, Dsigmoid(a*x + b)])/len(w)
```

`J`的实现是直接的：

```
def J(omega):
   return np.sum((F(x,omega) - y)**2)
```

`J`的梯度由以下给出：

$$\begin{array}{l} {J^{\prime}(\mathbf{\omega}) = \sum\limits_{k = 0}^{499}\left( f_{\mathbf{\omega}}(x_{k}) - y_{k} \right)\frac{\partial f_{\mathbf{\omega}}(x_{k})}{\partial\mathbf{\omega}}\ ,} \end{array}$$

这给出了以下实现，注意仅在最后一个轴上求和：

```
def DJ(omega):
   return np.sum(2*(F(x,omega) - y)*DF(x,omega), axis=-1)
```

首先，一个实现梯度下降算法并每`monitor`次迭代监控一次代价函数的函数：

```
def optimize(DJ, omega, eta=0.01, steps=100_000,
  monitor=1000):
   print(f"J = {J(omega)}")
   for i in range(steps):
       domega = DJ(omega)
       omega -= eta*domega
       if i % monitor == 0: print(f"J = {J(omega)}")
   return omega
```

接下来，我们随机初始化参数，然后执行梯度下降来学习参数：

```
nb_para = 4
omega = rng.random((3,nb_para))
omega = optimize(DJ,omega, steps=20_000)
```

代价函数确实下降了，然后停滞在与函数`f`的代价`J[f]`相当的水平。注意，学习到的函数的代价甚至略低于`f`的代价。最后，绘制数据、函数`f`和学习到的函数`f[ω]`：

```
xx = np.linspace(0,1,100)
plt.figure(figsize=(8,5))
plt.title("学习一个实函数")
plt.plot(x, y, ".")
plt.plot(xx, f(xx), label='$f$')
plt.plot(xx, F(xx,omega), label=r'$f_{\omega}$')
plt.legend()
```

即使只有一层四个神经元，学习到的函数也非常接近原始函数，如图 12.8 所示。

![数据点、函数 f 和学习到的函数 f sub omga 的图形表示：即使数据噪声相当大，学习到的函数也非常接近 f。](img/fig12_8.jpg)

图 12.8 函数`f`、由`f`的带噪声评估生成的数据，以及由单层四个神经元网络学习到的函数`f[ω]`的表示。

# 第 13 章 密码学

DOI: [10.1201/9781003565451-13](https://doi.org/10.1201/9781003565451-13)



自凯撒密码以来，允许传输秘密信息的密码学方法随着破解它们的技术进步而不断演进。我们将研究作为凯撒密码改进版的维吉尼亚密码，并探讨如何破解这种加密方法。随后，将介绍当今最常用的非对称加密方法之一——RSA 加密方法。

## 涵盖的概念

*   维吉尼亚密码

*   最大公约数

*   文本导入

*   素数与伪素数

*   费马小定理

*   欧几里得算法

*   米勒-拉宾算法

*   装饰器优化

*   非对称 RSA 加密

## 练习

### 练习 13.1 维吉尼亚密码

维吉尼亚密码包括选择一个由秘密单词（大写字母）组成的密钥，并将其转换为一个向量，该向量的元素是这些字母在字母表中的位置。例如，“ASECRET”对应于 (0, 18, 4, 2, 17, 4, 19)。要使用“ASECRET”密钥加密文本（大写字母，无空格或标点符号），只需将第一个字母移动 0 位，第二个移动 18 位，第三个移动 4 位，依此类推，并循环重复。详细信息，尤其是历史信息，可在维基百科上找到。

*   **a.** 编写一个函数 `to_int(s)`，将字符转换为其在字母表中的位置，并编写反函数 `to_chr(i)`。

    *提示：参见 `ord` 和 `chr` 函数的文档*。

*   **b.** 编写一个函数 `crypt(text, key)`，使用秘密单词 `key` 加密 `text`。

*   **c.** 编写一个函数，通过已知密钥来解密文本。

### 练习 13.2 破解维吉尼亚密码 (!)

查尔斯·巴贝奇是第一个破解维吉尼亚密码的人。其思想是，密文中多次出现的三个连续字母很可能是用密钥的相同字母加密消息中相同字母的结果。对于四个字母的组合，这种可能性更大。因此，两个相同密文分组之间的间距是密钥长度的倍数。例如，如果一个分组的重复间隔为 28 个字母，而另一个分组的重复间隔为 91 个字母，那么 28 和 91 的最大公约数（GCD）是 7。因此，密钥很可能有 7 个字母。然后，在知道密钥大小的情况下，只需基于字母“E”在英语中最常见这一事实即可。为了使此策略有机会成功，文本的大小必须足够大。

*   **a.** 编写一个函数来计算两个数之间的最大公约数。再编写一个函数来计算一组数之间的最大公约数。

*   **b.** 访问古登堡计划网站（[`www.gutenberg.org/`](https://www.gutenberg.org/)），选择你最喜欢的英文文本并以“纯文本”格式下载。编写一个函数，将文本转换为大写并去除所有标点符号和其他特殊字符。

    *提示：要将文本转换为大写（转换重音符号）并删除所有标点符号和其他字符，可以使用以下函数：*

    ```python
    import unicodedata, re
    def convert_upper(text):
        # convert to upper case
        text = text.upper()
        # convert accents
        text = unicodedata.normalize('NFKD', text)
        # delete special characters
        regex = re.compile('[^a-zA-Z]')
        text = regex.sub('', text)
        return text
    ```

*   **c.** 从所选文本的中间部分保留大约几千个字符，并用密钥对其进行加密。然后，编写一个函数，通过查看加密消息中三个或更多字符的相同字符串来确定密钥的长度。

    *提示：首先，构建一个字典，其键是所有三个字母的出现位置，值是这些出现的位置。然后，确定三个字母出现位置之间的距离列表，接着计算这些距离的最大公约数。如果此最大公约数等于 1 或太小，则尝试使用超过三个字符的字符串再次计算。*

*   **d.** 编写一个函数，通过返回密钥来解密加密消息。尝试使用此函数解密你最喜欢的作者的文本。

    *提示：要找到密钥的第一个字母，需要计算加密消息中用密钥第一个字符加密的 26 个字母的出现次数。原则上，出现次数最多的字母对应于字母“E”。然后只需对其他字母执行相同操作即可找到密钥的其他字母。*

### 练习 13.3 生成素数

当前大多数加密算法都基于使用大素数。目标是编写一个函数来生成素数。第一步是生成一个大的随机数，即具有一定数量的位。然后，素性测试允许决定这个数是否是素数。如果 *π*(*n*) 表示小于或等于 *n* 的素数数量，那么渐近地有 $\pi(n) \approx \frac{n}{\ln n}$。对于一个随机抽取的小于 *n* 的数，它是素数的概率大约是 1/ln (*n*)。例如，要生成一个 1024 位的素数（目前保证合理安全性的最小位数），即大约 2¹⁰²⁴，必须尝试 ln (2¹⁰²⁴) ≈ 710 个随机数才能找到一个素数。由于所有偶数显然都不是素数，因此平均只需测试 355 个。

*   **a.** 编写一个程序来生成一个 *k* 位的奇数随机数，即介于 2^(*k* − 1) 和 2^(*k*) 之间。

    *提示：实现此功能最快的方法是使用此处解释的位操作：* [`docs.python.org/3/reference/expressions.html#binary-bitwise-operations`](https://docs.python.org/3/reference/expressions.html#binary-bitwise-operations)。

    确定一个数 *n* 是否是素数的最简单方法是尝试用所有整数 1 < *d* < *n* 去除它。不测试 2 到 *n* − 1 之间的所有 *d* 有两个原因。第一个是没必要测试大于 2 的偶数 *d*。第二个是测试大于 $\sqrt{n}$ 的数没有意义。

*   **b.** 编写一个算法 `isprime(n)` 来确定一个数是否是素数。

*   **c.** 编写一个函数 `generate(k,primality)`，使用素性测试生成一个 `k` 位的随机素数。使用素性测试 `isprime` 进行测试。使用此算法生成一个 1024 位的素数是否合理？

### 练习 13.4 生成伪素数

由于前述生成素数的算法对于生成大素数不可用，因此提倡另一种概率方法。概率素性测试在数以极高概率为素数时判定其为素数。这样的数被称为伪素数。因此，概率测试可能会出错，并在数实际上不是素数时假设它是素数。

最简单的素性测试基于费马小定理：如果 *n* 是素数，那么对于所有 1 ≤ *a* ≤ *n* − 1，有 *a*^(*n* − 1) = 1 (*m**o**d* *n*)。因此，如果我们找到一个 *a* 使得 *a*^(*n* − 1) ≠ 1 (*m**o**d* *n*)，那么 *n* 就不是素数。费马素性测试测试 *N* 个随机选择的 *a* 值，如果对于这些 *N* 个值都有 *a*^(*n* − 1) = 1 (*m**o**d* *n*)，那么它宣布 *n* 可能是素数。卡迈克尔数不是素数，但对于所有与 *n* 互质的 *a*，都满足 *a*^(*n* − 1) = 1 (*m**o**d* *n*)。素数卡迈克尔数是 561、1105 和 1729。如果 *n* 不是卡迈克尔数，那么费马测试出错的概率是 2^(−*N*)。例如，选择 *N* = 128，我们得到出错的概率小于 3 × 10^(−39)。

*   **a.** 编写一个实现费马素性测试的函数。使用此测试生成随机伪素数。



## 练习 13.5 RSA 加密

RSA 算法，以其发明者 Ronald Rivest、Adi Shamir 和 Leonard Adleman 的首字母命名，于 1983 年提出，是当今仍在广泛使用的非对称加密算法之一。非对称加密允许将加密消息传输给 Alice，而无需先将密钥传输给 Bob 来加密消息。Alice 创建一个公钥，Bob 就可以用它加密消息，而 Alice 可以用自己的私钥解密。RSA 算法主要有三个步骤：

**密钥生成：** Alice 想要接收一条秘密消息，她选择两个非常大的素数 `p` 和 `q` 并将其保密。然后她计算 `n = p * q` 和欧拉函数 `φ(n) = (p - 1)(q - 1)`，该函数计算 1 到 `n` 之间与 `n` 互质的整数个数。接着，她选择一个与 `φ(n)` 互质的加密指数 `e`。Alice 的公钥由数对 `(n, e)` 给出。最后，Alice 计算解密指数 `d`，它是 `e` 模 `φ(n)` 的逆元，*即* 满足 `e * d = 1 (mod φ(n))`。Alice 的私钥是 `(p, q, d)`。

**消息加密：** 要加密她的消息，Bob 首先将其转换为一个整数 `M < n`。加密后的消息由以下公式给出：

$$\begin{array}{l} {C = M^{e}\quad({mod}\mspace{6mu} n)\ .} \end{array}$$

**消息解密：** 加密后的消息 `C` 随后被传输给 Alice。要解密它，Alice 计算：

$$\begin{array}{l} {M = C^{d}\quad({mod}\mspace{6mu} n)\ ,} \end{array}$$

这再次得到了原始消息。

**备注：** 素数 `p` 和 `q` 必须是真正随机的，否则它们的值可能被猜出。`random` 模块生成的随机数是使用梅森旋转算法生成的。该算法在密码学意义上不被认为是安全的，因为观察大约一千个由该算法生成的随机数就足以预测所有未来的迭代。要生成密码学安全的随机数，必须使用 `secrets` 模块。

*   **a.** 从数学上证明解码后的消息对应于原始消息。

    *提示：如果* `a = b (mod φ(n))` 且 `M` 与 `n` 互质，则 `M^a = M^b (mod n)`。

*   **b.** 给定 `e` 和 `φ(n)`，编写一个函数 `bezout(e, phi)` 来确定 `d`，使得 `e * d = 1 (mod φ(n))`。

    *提示：使用扩展欧几里得算法来确定两个数 a 和 b 的最大公约数 g，以及满足* `a*x + b*y = g` 的 x 和 y。

*   **c.** 编写一个算法 `generate_keys(length)`，生成素数 `p` 和 `q`，使得 `n` 有 `length` 位，然后确定 `φ(n)`、`e` 和 `d`，最后返回公钥 `(n, e)` 和私钥 `(p, q, d)`。

*   **d.** 通过选择用 8 位编码每个字符，长度为 ℓ 的字符串被写成一个列表 `(a[0], a[1], …, a[ℓ])`，其中每个 `0 ≤ a[i] ≤ 255`。这个列表可以按以下方式转换为一个整数 `k`：

    $$\begin{array}{l} {k = \sum\limits_{i = 0}^{\ell}a_{i}256^{i}.} \end{array}$$

    编写一个函数 `toint` 和一个函数 `tostr`，分别允许将字符串转换为此整数，反之亦然。

*   **e.** 编写一个函数用公钥加密文本，另一个函数用私钥解密它。为此，我们必须确保文本可以转换为小于 `n` 的整数，否则我们必须将其分成块并分别加密。

## 练习 13.6 破解 RSA 加密 (!!!)

这是一个公钥：

```
(68117338482399392463470612359918949867243158421743691127857737867721430816193,
 8574804889772039379584963728913511545285333461429022558358093567068308193213)
```

以及一条用此公钥加密的消息：

```
[58596475619506534790513764457287009750782774091650513492129616474442548981218,
 63104441776088042791326380939334783287587514668094966738945085681279666911085,
 28554071027878428355220078106239724269975910095918920153395621402277475101298,
 59741501338113334375364443871445379652906086792175677977732561102242895663472,
 58112750329964299619137149248787612030029527546642617307333293076280314987312,
 35797889480880131361419044106285382024227752245483928531935179265371527989598,
 40720672564903953103257522703989328334587437415699233514026965026895256621366]
```

*   **a.** 解密上述消息！

    *提示：可能需要选择合适的算法，例如使用二次筛法（QS, MPQS, SIQS）*。

## 解答

## 解答 13.1 维吉尼亚密码

`ord` 函数返回字符的 Unicode 编号，而 `chr` 函数执行相反的操作。因此，只需进行偏移，使字母“A”对应于 0：

```python
def to_int(s):
    return ord(s.upper()) - ord('A')
def to_chr(i):
    return chr(i+ord('A'))
```

加密时，确定文本中每个字母的偏移量，然后进行偏移：

```python
def crypt(text, key):
    out = ""
    for i,c in enumerate(text):
        # 由密钥给出的偏移量
        shift = to_int(key[i % len(key)])
        # 添加加密后的字母
        out += to_chr((to_int(c)+shift) % 26)
    return out
```

解密与加密相同，只是在字母表中向后移动而不是向前，因此只需修改前面的函数：

```python
def crypt(text, key, reverse=False):
    out = ""
    for i,c in enumerate(text):
        # 由密钥给出的偏移量
        shift = to_int(key[i % len(key)])
        # 反转偏移量以进行解密
        if reverse: shift = -shift
        # 添加加密后的字母
        out += to_chr((to_int(c)+shift) % 26)
    return out
```

测试其是否正常工作：

```python
crypt("UNSUPERBEMESSAGECODE", "ASECRET")
crypt("UFWWGIKBWQGJWTGWGQUI", "ASECRET", reverse=True)
```

## 解答 13.2 破解维吉尼亚密码 (!)

计算两个数的最大公约数：

```python
def gcd(a, b):
    if a == 0:
        return b
    else:
        return gcd(b % a, a)
```

计算一组数的最大公约数：

```python
def lgcd(lst):
    if len(lst) == 0:
        raise Exception("无法确定最大公约数")
    out = lst[0]
    for i in lst:
        out = gcd(out,i)
    return out
```

可以手动下载文件，然后用 `open` 函数打开它，但也可以直接从 Python 下载：

```python
import urllib.request
# 下载刘易斯·卡罗尔的《爱丽丝梦游仙境》的 UTF8 版本
url = "https://www.gutenberg.org/files/11/11-0.txt"
text = urllib.request.urlopen(url).read().decode('utf-8')
# 转换为大写，不含标点
text = convert_upper(text)
```

以下函数构建一个字典，键是三个字母的单词集合，值是这些三个字母出现的位置，然后计算这些位置集合之间的距离并返回最大公约数：



```
def length_key(text, mot=3):
    # 构建一个字典，其键为三个字母的单词集合，
    # 值为这些三个字母出现的位置
    d = {}
    for i in range(0, len(text)-mot+1):
        t = text[i:i+mot]
        if t in d:
            d[t].append(i)
        else:
            d[t] = [i]
    # 列出相同字母出现位置之间的距离
    distances = []
    for p in d.values():
        # 如果元素多于一个
        if len(p) > 1:
            for i in range(0, len(p)-1):
                distances.append (p[i+1] - p[i])
    # 密钥应该是这些距离的最大公约数
    return lgcd(distances)
```

为了测试，我们保留大约五千个字符的文本，对其进行加密，然后尝试确定密钥的长度：

```
# 保留 5000 个字符并加密
cypher = crypt(text[10000:15000], "ASECRET")
# 确定密钥的长度
for mot in [3,4,5,6,7,8,9,10]:
    length = length_key(cypher, mot=mot)
    print(f"mot = {mot} => length = {length}")
```

我们可以看到，密钥的长度如预期为 7。

另一方面，如果我们尝试确定一个随机生成消息的密钥，它将不起作用：

```
import random
random.seed(1234567)
# 生成一个 1000 个字符的随机消息
random_text = "".join([to_chr(random.randint(0,25)) for _ in
    range(1000)])
random_cypher = crypt(random_text, "ASECRET")
# 尝试猜测密钥的长度
for mot in [3,4,5,6,7,8,9,10]:
    length = length_key(random_cypher, mot=mot)
    print(f"mot = {mot} => length = {length}")
```

以下函数返回加密消息中每个字母的出现次数的字典，这些字母是用密钥的第 i 个字母编码的：

```
def occurrences(text, length, i):
    # 用于包含 26 个字母出现次数的字典
    d = {to_chr(i):0 for i in range(26)}
    # 从 i 开始，按密钥长度模提取字母
    subtext = text[i:len(text):length]
    # 统计每个字母的出现次数
    for c in subtext:
        d[c] += 1
    return d
```

要在不知道密钥的情况下解密消息，第一步是使用`length_key`函数确定密钥的长度。为此，我们设定一个最小密钥长度`key_min`和一个最大单词长度`word_max`：

```
def decrypt(text, key_min = 5, mot_max=10):
    # 循环以找到密钥的长度
    for mot in range(3, mot_max+1):
        length = length_key(text, mot)
        # 如果找到的密钥足够长，那么可能是正确的
        if length > key_min:
            print(f"The key is apparently of length {length}
                with words to length {mot}.")
            break
        # 无法确定足够长的密钥
        if mot == mot_max:
            raise Exception("Impossible to decrypt the
                message")
    # 循环以找到密钥的每个字母
    key=""
    for i in range(length):
        # 计算每个字母的出现次数
        occ = occurrences(text, length, i)
        # 返回出现次数最多的字母
        c = max(occ, key=occ.get)
        # 这个字母应该对应于"E"
        key += to_chr((to_int(c)-to_int("E")) % 26)
    return key
```

尝试解密密文：

```
decrypt(cypher)
```

这将返回加密密钥。由于该算法使用了英语中最常用字母的统计数据，因此密钥可能并不总是能被正确找到。

## 解决方案 13.3 生成素数

以下算法生成一个介于`2^(k-1)`和`2^k`之间的随机数，如果是偶数，则加 1 使其变为奇数：

```
def rand(k):
    p = random.randrange(2**(k-1),2**(k))
    if p % 2 == 0:
        p = p+1
    return p
```

生成此类数字的更快方法是生成一个`k`位的数字，然后将最高有效位设置为 1 以确保该数字大于`2^(k-1)`，并将最低有效位也设置为 1 以确保该数字为奇数：

```
def rand(k):
    p = random.getrandbits(k)
    # 应用掩码
    p |= (1 << k - 1) | 1
    return p
```

其思想是测试该数字是否能被 2 整除，然后测试从 3 到该数字平方根的所有奇数的整除性。注意使用`&`运算符执行逐位“与”运算，这允许以比模运算稍快的方式确定一个数字是否能被 2 整除。

```
import math
def isprime(n):
    # 测试 n 是否为偶数
    if n &  1 == 0:
        return False
    # 测试从 3 到 sqrt(n)的所有奇数
    for d in range(3, math.floor(math.sqrt(n))+1, 2):
        if n % d == 0:
            return False
    # 如果没有找到除数，则 n 是素数
    return True
```

生成一个`k`位的随机数，然后测试它是否为素数，如果不是则重复：

```
def generate(k, primality):
    while True:
        n = rand(k)
        if primality(n):
            return n
```

通过测试，使用此算法可以快速生成 32 位数字，但对于 64 位数字则变得非常慢（几分钟）。因此，想要用此算法生成 1024 位的素数是不切实际的。

## 解决方案 13.4 生成伪素数

测试`N`个`a`值以确定`n`是否为素数。

```
def fermat(n, N=128):
    # 测试 N 个 a 值
    for _ in range(N):
        a = random.randint(2,n-2)
        # 如果不是素数
        if pow(a, n-1, n) != 1:
            return False
    # 没有 a 值能确定 n 是合数
    return True
```

使用费马素性测试，现在可以在几秒钟内生成 1024 位的伪素数：

```
generate(1024, fermat)
```

构建小于 1000 的素数列表：

```
low = []
for i in range(3,1000):
    if isprime(i):
        low.append(i)
```

这是一个优化素性测试`test`的函数，它首先测试能否被小于 1000 的素数整除：

```
def optimize(test, low=low):
    def testopt(n):
        # 如果已经在列表中
        if n in low:
            return True
        # 如果是偶数
        if n &  1 == 0:
            return False
        # 如果能被整除
        for i in low:
            if n % i == 0:
                return False
        # 否则进行其他素性测试
        return test(n)
    return testopt
```

这可以将执行速度提高约两倍：

```
generate(1024, optimize(fermat))
```

由于`optimize`函数用于优化测试，因此可以直接使用装饰器定义优化的`miller_rabin`函数：

```
@optimize
def miller_rabin(n, N=128):
    # 将 n-1 写成 d*2^r
    d = n-1
    r = 0
    while r &  1 == 0:
        r += 1
        d //= 2
    # 测试 N 个 a 值
    for _ in range(N):
        a = random.randint(2, n-2)
        x = pow(a, d, n)
        # 如果 a^d = 1，则测试为假，并继续使用另一个 a
        if x == 1:
            continue
        # 确定对于 s=0,…,r-1，x^(2s) = -1
        s=0
        while x != (n-1):
            # Miller-Rabin 测试完成，因此 n 不是素数
            if s == r-1:
                return False
            else:
                s += 1
                x = pow(x, 2, n)
    return True
```

测试 Miller-Rabin 算法：

```
generate(1024, miller_rabin)
```

## 解决方案 13.5 RSA 加密

首先：

$$C^{d} = M^{ed}\quad({mod}\mspace{6mu} n)$$

然后，我们区分两种情况：

*   如果`M`与`n`互质，那么由于`ed = 1 (mod φ(n))`，则`M^(ed) = M (mod n)`；

*   如果`M`与`n`不互质，那么`M`是`p`或`q`或两者的倍数，我们必须区分这三种情况：



# RSA 加密算法实现

## 理论证明

*   如果 `M` 是 `p` 的倍数但不是 `q` 的倍数，则 `M` 与 `q` 互质。由于 `φ(n) = φ(p)φ(q)`，因此 `e*d = 1 (mod φ(q))`，从而 `M^(e*d) = M (mod q)`。由于 `M = 0 (mod p)`，这表明 `M^(e*d) = M (mod n)`。

*   如果 `M` 是 `q` 的倍数但不是 `p` 的倍数，则证明与前一种情况相同，只需交换 `p` 和 `q`。

*   如果 `M` 是 `p` 和 `q` 的倍数，则 `M = 0 (mod n)`，结果是平凡的。

## 广义欧几里得算法

广义欧几里得算法对于给定的 `a` 和 `b`，返回 `g, x` 和 `y`，使得 `a*x + b*y = g = GCD(a, b)`：

```python
def egcd(a, b):
    if a == 0:
        return (b, 0, 1)
    else:
        g, x, y = egcd(b % a, a)
        return (g, y - (b//a)*x, x)
```

然后，模逆元可以轻松计算：

```python
def bezout(e, phi):
    g, d, _ = egcd(e, phi)
    assert g==1, "e has to be prime with phi"
    return d % phi
```

## 密钥生成

生成数字 `p` 和 `q`，然后确定一个可能的 `e` 并使用 `bezout` 函数计算 `d`：

```python
def generate_keys(length):
    # generates two pseudoprime numbers p and q of size
    # length/2
    p = generate(length//2, miller_rabin)
    q = generate(length//2, miller_rabin)
    # as such n should have length bits
    n = p*q
    phi = (p-1)*(q-1)
    # find e prime to phi
    while True:
        e = random.randrange(1, phi)
        if gcd(e, phi) == 1:
            break
    # determine d
    d = bezout(e, phi)
    public_key = (n,e)
    private_key = (p,q,d)
    return (public_key, private_key)
```

## 字符串与整数转换

将字符串转换为整数类似于将基数为 256 的数字转换为基数为 10：

```python
def toint(string, bit=8):
    # base
    base = 2**bit
    # list of characters converted in the base according to
    # their position
    lst = [ord(c)*base**i for i,c in enumerate(string)]
    # the sum is the representation in the base
    return sum(lst)
```

要转换回来，必须将整数分解为基数为 256：

```python
def tostr(integer, bit=8):
    # base
    base = 2**bit
    # number of letters
    size = integer.bit_length()//bit+1
    # gives the list of letters by converting from the base
    lst = [chr((integer//base**i) % base) for i in
           range(size)]
    return ''.join(lst)
```

## 加密与解密函数

使用公钥加密的函数：

```python
def encrypt(public_key, text):
    # unpack public key
    n,e = public_key
    # length of the key
    bits = n.bit_length()
    # blocksize by encoding each character on 8 bits
    blocksize = bits//8
    # list of groups of blocksize letters
    groups = [text[i:i+blocksize] for i in range(0,
             len(text), blocksize)]
    # list of integers associated with groups of letters
    integers = map(toint, groups)
    # encrypt each integer in the list of integers
    return [pow(i, e, n) for i in integers]
```

使用私钥解密的函数：

```python
def decrypt(private_key, text):
    # unpack private key
    p,q,d = private_key
    # calculate n
    n = p*q
    # length of the key
    bits = n.bit_length()
    # blocksize by encoding each character on 8 bits
    blocksize = bits//8
    # decrypt each integer
    integers = [pow(i, d, n) for i in text]
    # convert integers to groups of letters
    groups = map(tostr, integers)
    return ''.join(groups)
```

## 测试

测试一切是否正常工作：

```python
public_key, private_key = generate_keys(256)
cypher = encrypt(public_key, "This is a top-secret message!")
decrypt(private_key, cypher)
```

# 索引

## A

*   邻接矩阵，95

*   代数，74

*   吸引子，
    *   逻辑斯蒂映射，35
    *   洛伦兹，170
    *   牛顿法，129

*   自动微分，195

## B

*   巴贝奇，221

*   本福特定律，192

*   贝祖方法，224

*   分岔图，34

*   博加基-尚平方法，172

## C

*   卡迈克尔数，223

*   中心极限定理，142

*   分类器，195

*   蛛网图，34

*   欧拉猜想，109

*   库朗-弗里德里希-列维条件，186

*   密码学，220

*   三次波动方程，171

## D

*   数据科学，189

*   数据结构，11

*   确定性混沌，34

*   字典，15

*   微分，
    *   自动，195
    *   数值，196
    *   符号，108

*   微分方程，166
    *   带边界条件，130

*   微分，
    *   数值，130

## E

*   特征值，76

*   特征向量，76

*   欧几里得算法，224

*   欧拉猜想，109

*   欧拉方法，167

*   执行时间，24

*   矩阵指数，77

## F

*   费马素性测试，223

*   有限差分，130

*   分形，35

*   函数，
    *   `animate`，186
    *   `arange`，27
    *   `chr`，221
    *   `colorbar`，38
    *   `contour`，38
    *   `imshow`，38
    *   `len`，17
    *   `linalg.solve`，133
    *   `linspace`，27
    *   `meshgrid`，38
    *   `nan`，29
    *   `open`，192
    *   `ord`，221
    *   `plot`，31
    *   `plot 3d`，49
    *   `plot_surface`，50
    *   `plot_trisurf`，51
    *   `read_csv`，191
    *   `reshape`，27
    *   `scatter`，41
    *   `streamplot`，47
    *   `timeit`，24

## G

*   赌徒破产，140

*   最大公约数，221

*   梯度下降，197

*   图形，30
    *   分岔，34
    *   蛛网，34
    *   一维，31
    *   参数曲线，49
    *   流线，47
    *   三维，37，49
    *   二维，38，47

*   图，93

*   格林函数，111

*   置换群，78

## H

*   手写数字，194

*   调和级数，140

*   齐次结构，21

## I

*   *原地*算法，76

*   索引，25

*   安装，3

*   积分，
    *   符号，108

## J

*   JAX，197

*   Jupyter Lab，6

## L

*   兰德-帕金，110

*   拉普拉斯算子，111

*   最小二乘，193

*   列表，12

*   逻辑斯蒂映射，34




## L

*   洛伦兹，170
*   洛伦兹吸引子，170
*   LSP，8
*   LU 分解，75

## M

*   机器学习，197
*   曼德博，35
*   Matplotlib，30
*   矩阵，21
*   矩阵乘积，24
*   米勒-拉宾素性检验，223
*   莫比乌斯带，51
*   蒙特卡洛方法，55
*   行星运动，170

## N

*   NetworkX，95
*   神经网络，197
*   牛顿法，127
*   不可导函数，111
*   Numba，147
*   数值，
    *   积分，53
*   数值微分，196
*   数值微分，130
*   NumPy，21

## O

*   轨道，78
    *   行星，170

## P

*   Pandas，189，190
*   并行化，47，129
*   参数曲线，49
*   图中的路径，94
*   病态函数，111
*   渗流，146
*   波利亚罐，141
*   幂迭代法，76
*   前提条件，2
*   素数生成器，222
*   素数，222
*   概率，139
*   伪素数生成器，223
*   公钥和私钥，223
*   PyTorch，197

## R

*   随机单位向量，144
*   随机游走，140
*   手写数字识别，194
*   矩形法则，54
*   递归函数，17
*   Rivest-Shamir-Adleman，223
*   求根，127
*   RSA，223
*   龙格-库塔法，168

## S

*   割线法，128
*   级数，108
*   集合，14
*   辛普森法则，56
*   切片，22，190
*   收敛速度，54
*   球坐标，111
*   稳定器，79
*   统计学，139
*   符号，
    *   计算，106
    *   微分，108
    *   积分，108
*   符号，107
*   SymPy，106

## T

*   梯形法则，55
*   三角剖分，51
*   元组，13
*   类型，
    *   dict，15
    *   frozenset，14，97
    *   不可变，13
    *   list，12
    *   可变，12，14，15
    *   ndarray，22，190
    *   set，14
    *   tuple，13

## V

*   范德蒙德矩阵，24
*   向量，21
*   维吉尼亚密码，221

