# Python 数据科学：Python 数据科学基础终极综合分步指南

凯文·克拉克的其他著作

1

[Excel：Excel 编程基础终极综合分步指南](https://www.draft2digital.com/catalog/534418)

2

[Excel：Excel 编程策略终极综合分步指南（公式、快捷键和电子表格）](https://www.draft2digital.com/catalog/534422)

独立著作

[Excel：学习 Excel 编程终极综合完整分步指南](https://www.draft2digital.com/catalog/534425)

[黑客技术：道德黑客基础终极综合分步指南](https://www.draft2digital.com/catalog/534426)

[Python 数据科学](https://www.draft2digital.com/catalog/547194)




| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 引言

![image](img/chapter_title_below.png)

数据科学是结合统计学和计算机科学的思想，以解决数据库中知识发现问题的学科。在这种合作中，统计学负责提供描述、分析、总结、解释数据以及对数据进行推断的工具。而计算机科学则致力于为数据的存储、访问、集成和转换提供高效的技术。

也就是说，计算机科学的作用是通过统计过程，使对通常复杂且庞大的数据库的分析成为可能。在用于科学计算的不同技术中，Python 无疑是最突出的一种。它是一种免费的编程语言，极其通用且功能强大，已被工业界和学术界广泛应用于与数据科学相关的项目中。

本书为那些希望开始使用 Python 进行数据科学工作的人介绍了基本概念和技术。本书涵盖了数据科学的计算方面，这意味着其主要重点是教导读者如何开发能够处理不同大小、格式和复杂程度的数据库的程序。

本书面向所有与数据科学相关的各类专业人士：生物学家、数学家、工程师、化学家、管理人员、物理学家、统计学家、经济学家等等，简而言之，任何想要学习如何开发自己的 Python 脚本以探索与其专业领域相关问题的数据库的人。

重申一下：本书不仅面向具有计算背景的人，也面向所有对 Python 数据科学感兴趣的人。同样重要的是要明确指出，本书并不侧重于教授统计学、机器学习或数据挖掘。事实上，我们的意图是教会读者使用 Python 语言编程，使他们将来能够使用该语言开发任何类型的脚本，包括可以通过统计方法或使用机器学习和数据挖掘算法来分析大型数据库的程序。简而言之，我们希望让读者成为顶尖的 Python 程序员 1！

阅读本书不需要任何先决条件，尽管了解一些编程语言——如 R、MATLAB、C，甚至是 Excel 的宏编程——无疑有助于加快学习过程。本书分为五个非常宽泛的章节。前三章涵盖了该语言的“基本要素”，即开始开发任何类型的 Python 应用程序所需了解的最少知识。接下来的章节则处理与数据科学更直接相关的主题。

*   第 1 章 - 很高兴认识你，Python 语言。本章旨在介绍 Python 环境，并教导读者如何创建他们的第一个程序。

*   第 2 章 - 创建和使用函数。数据分析总是通过使用函数来简化。在本章中，你将发现如何使用 Python 的基本数学和统计函数，并学习如何创建自己的可重用函数和模块。

*   第 3 章 - 原生数据结构。数据结构被编程语言用于在内存中组织相关的数据集，以使操作更简单、更高效。本章介绍了 Python 的四种原生数据结构：列表、元组、集合和字典。

*   第 4 章 - 字符串和文本格式的数据库。在统计技术能够分析数据之前，需要将其加载到 Python 环境中。本章介绍了导入以不同方式结构化的文本数据库的基本技术：CSV、JSON、分隔符文件等。此外，本章还介绍了 Python 提供的众多文本处理工具，从简单的字符串函数到正则表达式。

*   第 5 章 - SQL 数据库和语言。本章的主要目的是教你如何使用 SQL 语言查询、组合和探索存储在关系数据库中的表。尽管 SQL 已有超过 35 年的历史，但它仍然非常相关，目前被认为是数据科学领域的关键技术之一。

本书中的大部分文本都涉及 Python 代码（演示所介绍概念的小程序）以及代码产生的结果（通常以屏幕打印输出的形式）。采用了以下排版约定：

*   等宽字体：用于 Python 程序的清单以及文本文件中结构化数据库内容的展示。

*   等宽粗体：用于表示 Python 语言的保留字、函数和一些运算符的名称。此约定在程序列表和解释其操作的文本中均采用。

*   “双引号中的单词”：用于在解释性文本中突出显示变量、文件和其他对象（DataFrames、数组、数据库表等）的名称。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 第一章：非常高兴，Python 语言

![image](img/chapter_title_below.png)

本章旨在介绍 Python 环境，并教你如何用该语言编写你的第一个程序。我们首先解释什么是 Python，并讨论为什么这项技术对数据科学变得至关重要。然后，我们逐步介绍安装、配置和使用 WinPython 的路线图，这是 Python 科学编程中最简单的环境之一。

从那里开始，本章通过一系列课程来讲解编程本身，旨在介绍 Python 语言的基本特性：变量、算术运算符、输入和输出、分支结构、循环结构和代码块。在本章结尾，我们简要比较了 Python 和 R，这两种技术目前正竞争数据科学领域最重要的编程语言地位。

什么是 Python？

Python 是一种通用编程语言，这意味着它可以用于许多不同类型的项目，从 Web 应用程序到人工智能系统。该语言创建于 1991 年，其主要理念是优先构建简单且可读的程序（Python 程序员称之为“漂亮”的程序），而不是构建虽然快速但复杂且难以阅读的程序（所谓的“丑陋”程序）。

在接下来的十年里，该语言在学术界和企业界都获得了极大的普及。这促使 Python 软件基金会于 2001 年成立，这是一个独立的非营利机构，负责开发该语言的新版本（在撰写本书时，最新版本是 3.7.2）。

近年来，Python 已巩固了其作为数据科学领域最广泛使用的技术之一的地位，尽管它最初并非为此目的而设计。这一成就不仅是因为该语言便于创建“可爱”的程序！事实上，Python 在数据科学方面的成功与其其他特性有关，如下所示：



*   由于 Python 是一种解释型语言，初学者可以立即学习一些命令并开始做一些很酷的事情（例如，对数据集应用数学函数和统计），而不会遇到与代码构建相关的问题。更妙的是，Python 解释器可以交互式使用，你输入的每条命令都会被立即翻译和执行。这为程序员提供了一种敏捷而简单的方法，可以实时检查数据分析过程中任何步骤获得的中间结果。

*   Python 是一种开源语言。在 Python 软件基金会网站上，可以免费下载安装 Python 解释器及其标准库的文件。这些组件共同构成了 Python 环境的“核心”，提供了丰富的数据结构（如列表和字典）。它们还提供了数百个模块，用于执行各种类型的任务，从使用数学和统计函数到处理不同格式的文本文件（CSV、JSON 等）。

*   Python 语言可以通过整合其他包轻松扩展。目前，Python 包索引（PyPI）中央仓库中有数千个包可用。其中许多是面向数据科学的，例如`NumPy`（向量和矩阵操作）、`SciPy`（积分和数值计算）、`pandas`（DataFrame 操作）、`Matplotlib`（图形生成）和`Scikit-learn`（数据挖掘和机器学习算法）。

*   最后，Python 是一种多范式语言，既支持过程式也支持面向对象的程序设计。过程式范式更简单，但非常适合开发数据科学脚本。这是因为它不需要程序员掌握某些非常特定于软件工程领域的概念（如定义类和方法以及开发详细的异常处理例程）。过程式风格的这一特点在数据科学领域非常重要，因为程序员通常不是具有计算背景的人。他们也是生物学家、统计学家、化学家等，他们只想创建一个非常精简和直接的程序来探索特定的数据库。

另一方面，面向对象范式是复杂而精密的，然而，它是构建应用程序和信息系统的最合适的范式。在这类程序中，开发者需要担心几个通常不属于数据分析领域的问题，例如会话管理、菜单创建和访问控制等。正是在面向对象范式中，提供了处理这些问题的最合适工具。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 非常愉快，Python 语言

![image](img/chapter_title_below.png)

*   Python 是一种通用、解释型、交互式、免费和多范式的语言。

*   它是一种极其通用和强大的语言，拥有大量用于数据科学的包（统计包、数学、数据挖掘、人工智能、机器学习、数值计算等）。因此，它已被越来越多的公司采用。

*   尽管标志上有两条小蛇的设计，但“Python”这个名字并不代表对蟒蛇的致敬。事实上，它是对英国喜剧团体`Monty Python`的引用。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# Python 发行版

![image](img/chapter_title_below.png)

作为一种“全能语言”（通用）、免费且非常流行的语言，Python 拥有一个令人印象深刻的包生态系统，这些包的数量已经达到了数万！它们针对最不同类型的问题：有些用于创建游戏，许多用于开发 Web 应用程序，有些用于开发嵌入式系统，还有相当一部分提供机器学习算法，等等。甚至无法尝试制作一个完整的列表，因为 Python 包涵盖的不同问题类别数量确实非常庞大！

这种情况促使了 Python 环境不同发行版的出现。发行版（或 distro）不过是一组精选的包和应用程序，它们被打包在一个安装文件中，因为它们被认为“最适合”特定目的。下表显示了两个著名的发行版示例：`CPython`和`WinPython`。

| `CPython`发行版 | `WinPython`发行版 |

| Python 解释器 | Python 解释器 |

| 标准库 | 标准库 |

| 基本工具（`IPython`、`pip`等） | 基本工具（`IPython`、`pip`等） |

|  | `NumPy` |

|  | `pandas` |

|  | `Matplotlib` |

|  | `Scikit-learn` |

|  | `SciPy` |

|  | `Spyder` |

|  | `Jupyter Notebook` |

|  | ... |

`CPython`是官方的 Python 发行版，由 Python 软件基金会管理，其适用于不同平台（Windows、Mac、Linux）的安装文件可以从`https://www.python.org/`获取。这是 Python 的参考版本，基本上只包含解释器+标准库和一小套基本工具。可以说它是一个“中立”的发行版。这个发行版不安装任何数据科学包。然而，`CPython`提供了一个名为`pip`的应用程序，可以安装任何属于 PyPI 仓库的包。关于`CPython`和`pip`的信息在附录 B 中给出。

另一方面，`WinPython`发行版是专门为 Windows 环境创建的，面向那些希望使用 Python 进行数据科学工作的人。它最吸引人的特点是不需要安装；实际上，只需将安装文件解压到计算机上的某个文件夹，然后就可以开始编程了！`WinPython`已经包含了超过 300 个用于数据科学的包和应用程序：`NumPy`、`pandas`、`Matplotlib`、`Spyder`等，这些都可以立即使用，无需任何额外的安装步骤。

由于其配置过程的简单性以及它是一个以数据科学为导向的发行版，我们决定采用`WinPython`作为执行本书中示例的默认 Python 环境。在下一课中，你将学习下载和安装它的必要步骤。然而，重要的是要注意，这不是最好的 Python 发行版；它只是那些刚开始使用这种语言的人的一个良好起点。

`WinPython`的另一个问题是它不适用于 Linux 和 Mac。如果你使用这些操作系统，一个有趣的替代方案是使用`Anaconda`发行版（`https://www.anaconda.com/download/`），它也专注于数据科学，甚至更全面（包含超过 700 个包）。另一个选择是从`CPython`发行版构建环境，但也使用`pip`安装主要的数据科学包。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## Python 版本 - Python 2 与 Python 3

![image](img/chapter_title_below.png)

*   Python 版本以`x.y.z`的形式编号（例如，`Python 3.7.2`）。在这个编号方案中，我们有：

*   “x”代表主版本号，仅在发生语言极其重大的更改时才递增。




*   “y”是次版本号，当发生较小变更时递增。

*   “z”是微版本号，通常在修复错误（出现问题）时递增。

*   2008 年，Python 软件基金会决定在 Python 3 版本中进行重大变革。这个新系列与 Python 2 系列不完全兼容，这意味着许多用 Python 版本 2.a.b 编写的程序可能无法在 Python 版本 3.c.d 上运行。

*   因此，当你下载发行版时，应该始终选择 Python 3 的安装程序。Python 2 不再值得使用，因为该版本被认为是过时的，并且应该在 2020 年 1 月 1 日停止使用（至少这是 Python 软件基金会的预测）。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## WinPython 安装

![image](img/chapter_title_below.png)

以下是在安装了 Windows 7 或更高版本操作系统的机器上安装 WinPython 的步骤。

在 64 位 Windows 系统上安装

*   访问 WinPython 仓库：`https://sourceforge.net/projects/winpython/`，如下图所示。

*   下载安装文件（64 位版本）：如果你的操作系统是 64 位，点击下载按钮。几秒钟后，安装文件将自动开始下载。在撰写本书时，该软件的最新稳定版本号是 3.6.7（因此文件名为`WinPython64-3.6.7.0Qt5.exe`）。下载过程需要一些时间才能完成，因为安装文件超过 460MB。

*   安装 WinPython：下载完成后，运行下载的文件以在你的机器上开始 WinPython 安装过程。安装有点耗时，但非常简单，采用的是经典的“下一步、下一步、下一步”方案。值得注意的是第二个屏幕（即第一个“下一步”之后出现的屏幕，如下图所示），因为此时你可以指定安装的目标文件夹。在我机器上的安装中，我选择将初始建议更改为更简单的路径（`C:\WPY3670`）。关于磁盘空间，WinPython 有点“贪婪”，需要超过 2GB 的硬盘可用空间。

在 32 位 Windows 系统上安装

*   导航到“Files”文件夹：在 32 位系统上安装 WinPython 的开始方式略有不同，因为首先你需要导航到包含不同发行版版本的页面。因此，在访问 WinPython 仓库（`https://sourceforge.net/projects/winpython/`）后，你应该点击“Files”，如下图所示（不要点击“Download”按钮，而是点击“Files”！！！）。

*   下载安装文件（32 位版本）：将出现下图所示的屏幕，其中列出了发行版的各种版本，每个版本都有其下载链接。请注意，有一个绿色按钮显示最新稳定版本是`WinPython64-3.6.7`（写着“Download Latest Version”的按钮）。不要点击此按钮，因为它将导致下载 64 位版本。相反，点击`WinPython_3.6`链接（如下图所示）以访问 32 位版本的 WinPython 3.6.7。在打开的窗口中，然后点击`3.6.7.0`。最后，点击文件`WinPython32-3.6.7.0Qt5.exe`。好的，好的，好的，好的，好的。文件将开始下载。

*   重要提示：32 位安装的关键在于首先要确定最新稳定版本的版本号（这是通过观察绿色按钮完成的，上面写着“Download Latest Version”）。确定后，你必须点击具有该版本号的链接以访问 32 位安装程序。

*   安装 WinPython：下载完成后，只需按照第 3.1.3 项中的指南安装 WinPython。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 在交互模式下使用 WinPython

![image](img/chapter_title_below.png)

Python 程序可以在两种模式下运行：正常模式和交互模式。在正常模式下，程序首先被完全输入，然后保存，接着由 Python 解释器“从头到尾”（即完全地，没有停顿）运行。相反，当我们在交互模式下工作时，Python 会逐条解释和执行输入的命令。在正常模式下使用 WinPython 将在下一课中处理。在本课中，我们将介绍在交互模式下使用 WinPython 的方法。只需按照以下步骤操作：

*   启动 QtConsole：打开 Windows 资源管理器并访问你选择解压 WinPython 的文件夹。然后双击`IPython Qt Console.exe`程序。这是 IPython 的一个稍微更“友好”的版本，IPython 是 Python 最著名的交互式终端。

*   输入你的第一个命令：我们可以通过输入`1 + 1`来简单测试 WinPython。你将在屏幕显示`In [1]:`（称为输入提示符）的部分输入。只需按照下面的指示操作：

```
In [1]: 1 + 1

Out [1]: 2

In [2]:
```

*   值`2`将在显示`Out [1]:`之后返回，并且一个新的数据输入提示符将出现在其下方，这次由`In [2]:`表示。交互模式总是这样工作：我们输入一行命令，Python 立即处理它，然后准备好，这样我们就可以输入另一个命令。

*   输入另一个命令：这次，我们可以尝试一些更经典的东西：在屏幕上写“Hello Python!”的命令。只需使用`print()`函数，并在括号中用单引号写入消息：

```
In [1]: 1 + 1

Out [1]: 2

In [2]: print('Olá Python!')

Olá Python!

In [3]:
```

*   结束与 Python 的对话：当你想关闭 QtConsole 时，输入`quit()`或直接关闭应用程序窗口。

```
In [1]: 1 + 1

Out [1]: 2

In [2]: print('Hello Python!')

Hello Python!

In [3]: quit()
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 在正常模式下使用 WinPython

![image](img/chapter_title_below.png)

集成开发环境（IDE）是软件工程领域的一个术语，用于标记旨在作为特定语言程序创建、调试和执行环境的应用程序。使用 IDE 的最大优势在于，这类软件通常提供一系列能够提高编程过程效率的功能。一些例子：

*   自动完成 - 允许在输入时自动完成命令

*   内联帮助 - 当鼠标悬停在保留字上时显示帮助文本

*   自动程序格式化 - 对放置在指令块开始和结束之间的命令执行自动对齐。

仅举一些著名的 IDE 例子，我们可以提到用于创建 Java 语言程序的 Eclipse 应用程序，以及用于 R 开发的 RStudio。

有许多许多 IDE 可用于 Python，例如 PyCharm、Rodeo、Jupyter Notebook 和 Spyder。在互联网上，你会找到讨论它们各自优缺点的好文章。在本书中，我们将采用 Spyder，因为这个 IDE 针对数据科学项目进行了优化，而且非常直观，允许在正常和交互模式下使用 Python。该软件的缺点是它有点重，运行需要相当大的内存。然而，如果你有一台处理能力合理的机器，值得使用这个 IDE。以下示例展示了通过 Spyder 在正常模式下使用 Python 的步骤。





## Python 编程：入门指南

### 变量与类型

变量可以理解为一个存放任何数值或非数值的场所的名称。以下代码示例展示了 Python 程序中变量的使用方式，并介绍了该语言提供的基本数据类型。在本示例以及本书后续的所有示例中，程序代码会首先展示，其执行结果则显示在下方。结果总是以红色字母列出，位于 "Output [n]:" 提示符之后，其中 n 是示例程序的编号。

#### 程序 1 - 使用变量存储个人信息

```python
#P001: variables and types; functions type() and print()

#PART 1: variable declaration
first name = 'Jane' last name = 'Austen' age = 41
note = 9.9 approved = True

#PART 2: Printing the content of variables and their types
print(first name, last name, age, grade, approved)
print(type(first)) print(type(last)) print(type(age)) print(type(note)) print(type(approved))

#PART 3: changing the value and type of the "note" variable
note = 'A'
print('changed the value and type of "note" to: ', note, ',', type(note))
```

输出 [1]:

```
Jane Austen 41 9.9 True
<class 'str'>
<class 'str'>
<class 'int'>
<class 'float'>
<bool' class.
I've changed the value and type of "grade" to..: A, <class 'str'>
```

首先需要说明的是，这是一个典型的顺序程序示例，其执行流程（Python 解释器执行命令的顺序）是从上到下依次进行的。程序被分为三个部分。下面对每个部分进行解释：

*   在第一部分中，声明了变量 "first name"、"last name"、"age"、"grade" 和 "approved"。这些变量分别被声明为 `str`（字符串缩写，即字母数字，如 "first name" 和 "last name"）、`int`（整数值）、`float`（实数值）和 `bool`（逻辑值：`True` 或 `False`）类型的值。这些是 Python 的四种基本数据类型。"基本" 一词指的是这些是语言处理的最简单的值类型。

*   赋值运算符由符号 `=` 表示，用于将一个值（等式右侧）赋给一个变量（等式左侧）。例如：`note = 9.9`。关联的值不一定总是固定的；它也可以是另一个变量（例如，`a = b`）或一个表达式（`square_perimeter = 4 * side`）。

*   在 Python 中，变量的声明可以在程序的任何一行进行。变量的类型将根据分配给它的值自动确定，并且如果变量的值在程序执行过程中发生改变，其类型也可能随之改变。

*   字符串值可以用单引号（`first name = 'Jane'`）或双引号（`last name = 'Austen'`）定义。

*   第二部分介绍了 `print()` 的使用，这是用于数据输出的标准函数。要打印多个变量，只需用逗号分隔它们即可。请注意，此命令可以打印任何类型的值。此外，在这一部分，我们使用了 `type()` 函数，这是一个非常有用的函数，它返回存储在变量中的数据类型。

*   在第三部分中，展示了变量如何在执行流程中不仅可以改变其值，还可以改变其类型。在这段代码片段中，"note" 的值从 `9.9`（浮点类型）更改为 `'A'`（字符串类型）。

### 注释

注释是使用 `#` 符号定义的文本或短语。在前面的程序中，请注意第一行包含一个带有注释的文本：

```python
#P001: variables and types; functions type() and print()
```

Python 解释器在处理程序时会忽略注释。它们仅用于文档记录，即供分析或修改程序的人阅读。实际上，它们对于促进理解复杂的例程（指令集）非常有用。

### 变量名

*   如第一节所述，Python 是一种优先考虑代码可读性的语言。因此，鼓励 Python 开发者选择能够清晰表达变量含义的名称（即使它们变得很长）。甚至有一个名为 PEP-8 的风格指南，它提供了一系列程序员可以应用的规则，以使其代码更具可读性。该指南建议所有变量名都应指定为小写，并使用下划线（`_`）字符分隔复合名称。一些示例：
    *   `age`
    *   `annual_median_income`
    *   `code_occupation`
    *   `products_2019`

*   名称可以包含字母、数字和下划线字符；但是，它们不能以数字开头。大小写字母是有区别的，这意味着如果你将一个变量命名为 `"x"`，你就不能将其引用为 `"X"`（但请记住，建议在所有变量名中使用小写字母）。

*   变量名也不能与 Python 语言中的关键字相同，其完整列表如下：

```
and   elif   if   or
the   else   import   pass
assert   except   in   raise
break   False   is   return
class   finally   lambda   True
continue   for   None   try
def   from   nonlocal   while
del   overall   not   with
yield
```

### 表达式




以下程序涵盖了基本的数学运算。分别使用 `+`、`-`、`*`、`/` 和 `**` 运算符来执行加法、减法、乘法、除法和幂运算。运算符 `//` 返回整除的商，而 `%` 返回模（余数）。任何运算都遵循称为 PEMDAS（括号、幂运算、乘法、除法、加法和减法）的基本顺序。

#### 程序 2 - 基本数学运算

##### #P002: 基础数学

##### 加法、减法、乘法和除法

```python
x=5; y=2

print(x+y, x-y, x*y, x/y)

print(y**x)

#quociente and rest (or module)

quotient = x // y module = x % y

print("The quotient of the division of", x, "by", y, "is: ", quotient)

print("The division module of", x, "by", y, "is: ", module) #expression in parentheses

e1 = (1 + 2) * 5**2 / ((5-3) + 1)

print("The value of the expression e1 is: ", e1)

#? the division of two integers always generates a float

##### (even if the division is exact)

a=10; b=5; c=a/b

print(a, b, c)

print(type(a), type(b), type(c))
```

输出 [2]:

```
7 3 10 2.5

32

The division quotient of 5 by 2 is 2 The division module of 5 by 2 is: 1

The value of expression e1 is: 25.0 10 5 2.0

<class 'int'> <class 'int'> <class 'float'>32
```

两个重要观察：

*   可以通过分号分隔在单行上编写多个命令。例如：`a=10; b=5; c=a/b`。但是，根据“良好的编程实践”（PEP-8），你应该避免产生超过 72 个字符的行。

*   如程序最后三行所示，在 Python 3 中，两个整数相除的结果始终是实数（`float`）值。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 键盘数据输入

![image](img/chapter_title_below.png)

Python 语言有一个名为 `input()` 的函数，允许通过键盘输入数据。

#### 程序 3 - 通过键盘接收人名

##### #P003: 数据输入

```python
name = input("What's your name? \n")

print("Hmmm... so you're the famous " + name)
```

输出 [3]:

```
What's your name?

> John Lennon

Hmmm... so you're the famous John Lennon.
```

解释：

*   当调用 `input()` 函数时，程序会“停止”并等待用户输入内容。用户完成输入并按下回车键后，该函数将通过键盘输入的值作为字符串返回。然后可以将此值存储在变量中（在示例中，它存储在变量 `name` 中）。

*   在程序的第一行中，使用了奇怪的 `"\n"` 序列来强制在问题“What's your name?”之后换行。此序列也常用于 `print()` 函数中。事实上，它在用不同编程语言编写的程序中被广泛使用，被称为“换行符”。

*   在程序的第二行中，使用 `+` 运算符连接字符串，即将短语“Hmm... so you're the famous one”与变量 `name` 的值连接起来。

*   在数据科学中，程序通常只接收文件或数据库作为输入，因此 `input()` 函数实际上并不使用。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 条件分支指令：if、else、elif

![image](img/chapter_title_below.png)

在任何数据分析脚本中，总会遇到需要分析条件的情况，以便仅在此之后定义程序的行为。`if` 和 `else` 指令就是用于此目的的指令。它们被称为条件分支指令。

#### 程序 4 - 使用 if: - else 的条件分支

在此示例中，使用 `if-else` 结构检查想要进入派对的人的年龄（值存储在变量 `age` 中），通过与整数值 `18` 进行比较。如果（`if`）年龄为 18 岁或以上，则在屏幕上显示邀请进入的消息。否则（`else`），在屏幕上显示通知该公民被适当禁止的消息（即使他争辩说他 17 岁 11 个月也没用，因为 `age` 是整数类型！！！）。如果有任何疑问，请通过修改变量 `age` 的值在不同时间测试程序。

##### #P004: 使用 if: - else 的条件分支：

```python
age = 17

if (age >= 18) :

print ("Come on in, the party's pumping!")

print("We have a lot of music and special drinks!!!!")

else :

print("You're too young for this club! Only come back when you're 18.")
```

输出 [4]:

```
You're too young for this club! Don't come back until you're 18.
```

请注意，`if` 和 `else` 命令以冒号 `:` 结尾，并且每个命令的从属行（也称为从属代码块）是缩进的。在此示例中，`if` 有两个从属命令，而 `else` 只有一个。下一节详细描述了 Python 用于定义代码块的模式。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 代码块

![image](img/chapter_title_below.png)

首先，一个警告：请注意，非常注意，因为你将看到 Python 的一个非常独特的特性。与任何其他编程语言不同，从属于 `if`、`else` 和其他将要显示的命令（如 `for` 和 `while`）的代码块是通过命令的缩进来定义的 7。Pascal 使用 `begin` 和 `end` 来标记块，而 C、Java 和 R 等语言使用符号 `{` 和 `}`，Python 使用空格或制表符。

没错：空格或制表符。这意味着命令必须以相同的方式对齐，Python 才能将它们识别为块的一部分。惯例是使用四个空格进行缩进（这是 PEP-8 的进一步建议）。但是，该语言允许任何对齐模式（例如，一个制表符、三个空格等），只要它对属于同一块的所有命令重复即可。为了清楚概念，请观察下面的示例：

缩进错误：

```
if (x> 0):

a = 1
```

`IndentationError: expected an indented block`

正确缩进：

```
if (x> 0):

    a = 1
```

小心复制和粘贴！

*   如果你尝试从此 PDF 文件中选择并复制程序代码，请意识到它们在粘贴到目标位置（无论是 Spyder 代码编辑器还是任何其他位置）时会丢失缩进。

*   但是，请不要忘记本书附带一个 ZIP 存档（`CursoPython.zip`），其中包含各章中介绍的所有程序和数据库（无论如何，请阅读“目的”部分）。只需从 ZIP 存档程序中复制并粘贴代码，这样缩进就会被保留。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 关系和逻辑运算符

![image](img/chapter_title_below.png)

`if` 指令在做出决定之前评估一个条件。条件表示一个比较或一组比较，这些比较将始终产生逻辑（布尔）值，即 `TRUE` 或 `FALSE`。在 Python 语言中，条件中使用的运算符 - 称为关系运算符 - 是以下运算符：

| `x` | `==` | `y` | #![image](img/scene_break.png) | `x` | 的值 | 是否 | 等于 | `y` 的值？ |
| `x` | `!=` | `y` | #![image](img/scene_break.png) | `x` | 的值 | 是否 | 不等于 | `y` 的值？ |
| `x` | `>` | `y` | #![image](img/scene_break.png) | `x` | 的值 | 是否 | 大于 | `y` 的值？ |
| `x` | `<` | `y` | #![image](img/scene_break.png) | `x` | 的值 | 是否 | 小于 | `y` 的值？ |




| x | >= y | ![image](img/scene_break.png) | x | 的值 | 是否 | 大于或等于 | y | 的值？ |

| x | <= y | ![image](img/scene_break.png) | x | 的值 | 是否 | 小于或等于 | y | 的值？ |

---

![image](img/scene_break.png)

`x` 等于 `y`

`x` 不等于 `y`

#### `x` 和 `y` 是否指向/不指向同一个内存地址？

（详见第三章）

逻辑运算符 `and`、`or` 和 `not` 可用于连接不同的条件，从而增加测试的复杂性。它们的工作原理如下：

*   `and`：当所有条件都为真时，整个语句为真。
*   `or`：当其中一个条件为真时，整个语句为真。
*   `not`：反转语句的逻辑值（`True` → `False`，`False` → `True`）。

#### 程序 5 - 涉及关系和逻辑运算符的杂项示例

```python
#P005: relational and logical operators
print('* * * * part 1 * * * * * ')
print(4 * 2 == 8) #True.
print(9 ** 2 == 81) #True.
print(5 + 2 < 7) #False.
print(5 + 2 >= 7) #True.
print('Newyork' == 'Newgersey') #False.
print(5 / 2 > 3) #False.
print(7 % 2 != 0) #True.

print('n*n* * * part 2 * * * * * ')
parents = 'Brazil'.
print(parents == 'USA') #True.
print(parents == 'Usa') #False.

media_final = 7.0
if (media_final >= 7.0):
    print('with media', media_final, 'you are approved')
else:
    print('failed')

a=10; b=100
if (a >= b):
    print('the value of "a" is greater than or equal to that of "b"')
else:
    print('the value of "a" is smaller than that of "b"')

print('n*n* * * part 3 * * * * * ')
print((4 * 2 == 8) and (9**2 >= 81)) #True.
print((1 + 1 < 3) and (9**2 > 81)) #False.
print((1 + 1 < 3) or ('flu' == 'fla')) #True.
```

输出 [5]:
```
* * * * part 1 * * * *
True
True
False
True
False
False
True
False
* * * * part 2 * * * *
True
False
with an average of 7.0, you are approved
the value of "a" is less than the value of "b."
* * * * part 3 * * *
True
False
True
```

在需要使用两个以上逻辑运算符来构建逻辑测试的情况下，将采用表 1 中所示的运算符优先级顺序。

| 运算符 | 求值顺序 |
| --- | --- |
| `not` | 1 |
| `and` | 2 |
| `or` | 3 |

`not` 运算符具有最高优先级（它最先被求值），其次是 `and` 和 `or`。这些优先级规则可以通过使用括号来覆盖。为了使概念清晰，请考虑下面描述的场景。假设你正在开发一个处理产品数据库的程序。在此基础上，有五种不同的产品类别：'A'、'B'、'C'、'D' 和 'E'。想象一下，你想要生成一份报告，仅列出价格低于 $500.00 的 'A' 和 'B' 类别产品。在这种情况下，如果你按照下面所示的方式构建你的条件结构，你最终会选中本不应出现在列表中的产品：

```python
price = 999.99; category = 'B'
if category=='B' or category=='A' and price < 500:
    print('selected')
else:
    print('not selected')
```

输出 [1]:
```
Selected
```

因为 `and` 运算符的优先级高于 `or` 运算符，Python 会首先测试加粗红色显示的指定条件。也就是说，Python 会将该测试解释为：“如果类别等于 'A' 且价格小于 500，则选中该产品；或者如果类别是 'B'。”因此，该程序最终会列出所有类别为 'B' 的产品，无论其价格是否低于 500。现在请注意程序的修正，其中使用括号来改变优先级，从而仅将正确的产品包含在列表中：

```python
price = 999.99; category = 'B'
if (category=='B' or category=='A') and price < 500:
    print('selected')
else:
    print('not selected')
```

输出 [1]:
```
not selected
```

![image](img/chapter_title_corner_decoration_left.png) ![image](img/chapter_title_corner_decoration_right.png)

![image](img/chapter_title_above.png)

### Elif 指令

![image](img/chapter_title_below.png)

在许多实际情况下，需要在条件测试中评估两种以上的可能性。在这种情况下，可以使用 `elif` 指令（不是 "else if" 或 "elsif"，该指令的名称是 "elif"）对测试进行逻辑分组。在程序 6 中，使用了 `if-elif-else` 结构来确定数值的类别（这是数据分析程序中该结构的典型应用）。

#### 程序 6 - 根据年龄返回人的年龄范围

```python
#P006: if, elif, else
age = 25
if (age < 18):
    age_group = '<18'
elif (age >= 18 and age < 30):
    age_group = '18-29'
elif (age >= 30 and age < 40):
    age_group = '30-39'
else:
    age_range = '>=40'
print('If age is', age, 'then age range is :', age_range)
```

输出 [6]:
```
If the age is 25, then the age group is: 18-29
```

Python 没有其他编程语言中存在的 `case` 或 `switch` 结构。也就是说：你在其他语言中用 `case-switch` 实现的功能，在 Python 中将使用 `if-elif-else` 来完成。

![image](img/chapter_title_corner_decoration_left.png) ![image](img/chapter_title_corner_decoration_right.png)

![image](img/chapter_title_above.png)

### 嵌套条件指令

![image](img/chapter_title_below.png)

作为本课的结束，以下是一个在 `else` 内部包含 `if` 的示例代码。要实现这样的例程——`else` 内部的 `if`、`if` 内部的 `if`，或任何类似结构——也需要利用缩进。

#### 程序 7 - 两个数据 - 检查哪个更大或两者是否相等

```python
#P007: nested conditional instructions
a=5; b=10
if (a == b):
    print("a and b are equal")
else:
    if (a > b):
        print("a is greater than b")
    else:
        print("a is smaller than b")
```

输出 [7]:
```
a is less than b
```

以下是条件跳转命令的语法总结。

*   单独的 `if`（可以有一个或多个从属命令）
    ```python
    if <condition>:
        command1
        ...
        commandn
    ```
*   带 `else` 的 `if`（两者都可以有一个或多个从属命令）
    ```python
    if <condition>:
        command1
        ...
        commandn
    else:
        command1
        ...
        commandn
    ```
*   `if` + `elif` + `else`（每个都可以有一个或多个从属命令）
    ```python
    if <condition1>:
        command1
        ...
        commandn
    elif <condition2>:
        command1
        ...
        commandn
    ...
    elif <condition>:
        command1
        ...
        commandn
    else:
        command1
        ...
        commandn
    ```

![image](img/chapter_title_corner_decoration_left.png) ![image](img/chapter_title_corner_decoration_right.png)

![image](img/chapter_title_above.png)

### 循环指令 (1)：while

![image](img/chapter_title_below.png)

循环结构（或循环）允许一个指令块执行多次，直到满足某个条件。在 Python 语言中，有两种类型的循环结构：`while` 和 `for`。

在 Python 中，`while` 命令的工作方式与其他编程语言相同：当 `while` 词旁边指定的条件值为真时，执行从属于该命令的代码块。当条件为假时，该命令被放弃。如果在第一次测试时结果为假，则命令根本不会执行。该命令的语法如下所示。

```python
while <condition>:
    command1
    ...
    commandn
```

#### 程序 8 - 摄氏度与华氏度等价表

在此表中，-20ºC 是初始温度值，100ºC 是结束值。摄氏度表的刻度以 10 为单位变化。

```python
#P008: repetition with the while command (first example)
c = -20
print('* * * * Table of conversion from degrees Celsius to degrees Fahrenheit')
while c <= 100:
    f=c*1.8 + 32
    print(c,'ºC——> ',f,'ºF')
    c=c+10
print ('END!!!!!')
```

输出 [8]:
```
* * * Conversion table from degrees Celsius to degrees Fahrenheit
-20 ºC——> -4.0 ºF
-10 ºC——> 14.0 ºF
0 ºC——> 32.0 ºF
10 ºC——> 50.0 ºF
20 ºC——> 68.0 ºF
30 ºC——> 86.0 ºF
40 ºC——> 104.0 ºF
50 ºC——> 122.0 ºF
60 ºC——> 140.0 ºF
70 ºC——> 158.0 ºF
80 ºC——> 176.0 ºF
90 ºC——> 194.0 ºF
```




100 ºC——> 212.0 ºF

结束!!!!

变量 `c` 被称为控制变量，因为它用于控制循环，即在所需的重复次数内保持循环运行。它在循环外初始化，并在循环内更新，这是使用 `while` 时应遵循的模式。循环内执行的每次重复称为一次迭代。因此，上述程序执行了 13 次迭代，因为从属于 `while` 的三条指令被执行了 13 次。

#### 程序 9 - 计算 H 级数的值 = 1 + (1 / 2) + (1 / 3) + ... + (1 / N)

#P009: 使用 `while` 命令进行重复（第二个示例）

```python
N = 5

H = 1

i = 1 #control variable

print('* * * calculation of H = 1 + (1 / 2) + (1 / 3) + ... + (1 / N), data N =',N)

while (i !=N): i = i + 1

H = H + (1 / i)

print('* * * * answer: H = ', H)
```

输出 [9]:

```
* * * calculation of H = 1 + (1 / 2) + (1 / 3) + ... + (1 / N), given N = 5

* * * reply: H = 2.28333333333333333
```

`break` 命令可用于“中途”中断循环，将程序执行流传递到紧随从属于循环的命令块结束之后的那一行。反过来，`continue` 命令用于中断一次迭代，而不是中断循环本身。更清楚地说：每当执行 `continue` 时，程序执行流会自动转移到包含 `while` 命令的那一行。

#### 程序 10 - 使用 Break 中断循环和使用 Continue 中断迭代

#P010: 带 `break` 的 `while` + 带 `continue` 的 `while`

```python
print(' ') print('1-Example of while with break:\n')

n=-1;

while (n < 21): n=n+1;

if n%2 != 0: break # break the loop if n is odd...

print(n)

print('end of the while with \n')

print(' ')

print('2-Example of while with continue:\n') n=-1;

while (n < 21): n=n+1;

if n%2 != 0: continue #breaking the iteration if n is odd...

print(n)

print('end of the while with \n')
```

输出 [10]:

```
—————————————————-—

![image](img/scene_break.png)

1- Example of while with break:

0

end of while with break

—————————————————-—

![image](img/scene_break.png)

2- Example of while com continues:

0

2

4

6

8

10

12

14

16

18

20

end of while com continue
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 向量化

![image](img/chapter_title_below.png)

*   主要的数据科学包允许对数据集进行操作，而无需实现循环。这个过程被称为向量化，将在未来的书中介绍。

*   基于上述原因，尽管 `while` 命令在传统系统编程中被广泛使用，但在数据科学中却很少使用。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 重复指令 (2): for - range ()

![image](img/chapter_title_below.png)

与 `while` 类似，`for` 命令也用于实现代码块的重复。它几乎存在于所有编程语言中，并且由于它比 `while` 更实用，程序员通常在希望将一组命令执行固定次数的情况下选择它。在 Python 语言中，`for` 有一个非常独特（且重要！）的特性：它只能迭代序列。在本课中，我们将向您展示如何使用 `for` 来迭代使用 `range()` 函数创建的序列。从第三章开始，我们将看到如何使用它来迭代更复杂的序列，如 'NumPy' 列表、字典、元组、文件和数组。

#### 程序 11 - 使用 for-range() 结构实现循环的基本方法

注意：如程序所示，在 `range()` 中定义的最终限制不会成为生成序列的一部分（我们将在程序代码后的文本中对此进行更多评论）。

#P011: 使用 `for-range()` 进行重复

```python
print('\n* * printing from 0 to 9') for i in range(10):

print(i)

print('n* * printing from 100 to 105')

for i in range(100, 106):

print(i)

print('\n* * 0 to 15, using 5 as increment')

for i in range(0, 16, 5): print(i)

print('n* * reverse order: 5, 4, 3, 2, 1')

for i in range(5, 0, -1):

print(i)
```

输出 [11]:

```
* printing from 0 to 9 0

1

2

3

4

5

6

7

8

9

* printing from 100 to 105 100

101

102

103

104

105

* * using 5 as 0 increment

5

10

15

* * reverse order 5

4

3

2

1
```

`for-range()` 结构执行固定次数的循环。从属于 `for` 的控制语句必须缩进。您必须指定：

*   一个控制变量（或计数器），即通常所说的“for 变量”，在我们的程序中，四个循环中都称为“i”。

*   上限和下限以及增量值：这些值决定了循环将包含的重复次数，并使用 `range()` 函数设置。该函数的解释如下。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 了解 Range() 函数

![image](img/chapter_title_below.png)

`range()` 函数用于生成一个整数序列，通常用于被 `for` 命令遍历。表 4 提供了其语法和参数的详细信息。

*   语法：`range ([start], end, [increment])`

*   参数：

    *   `start`：序列起始编号（可选）。如果省略，则假定值为 0。

    *   `end`：序列将生成到但不包括此参数中指定的编号（唯一必需的参数）。

    *   `increment`：序列中每个数字之间的差值（可选）。如果省略，则使用值 1。

*   注释：

    *   所有参数必须是整数类型；

    *   所有参数可以是正数或负数；

    *   在 `range()` 函数和 Python 语言中，值集的索引从值 0 开始，而不是从值 1 开始。换句话说：在 Python 中，

    *   序列、列表、向量等的第一个元素的索引始终为 0。这就是为什么像 `range (n)` 这样的命令会产生一个列表，其第一个元素是 0，最后一个元素是 n-1，

*   示例：

    *   `range (3)`   # [0,1,2]

    *   `range (1.4)`   # [1,2,3]

    *   `range (0.10.2)`  # [0,2,4,6,8]

为了结束本课，下面我将提供一个总结，包含实现 `for-range()` 结构最常见用例的“方法”。

*   简单 for：从 0 到 n-1 迭代，增量为 1

```python
for (counter) in range (n):

command1

...

commandn
```

*   基本 for：从 1 到 n 迭代，增量为 1

```python
for (counter) in range (1, n + 1):

command1

...

commandn
```

*   递增 for：从 n 到 m（其中 m ≥ n），增量为 k

```python
for (counter) in range (m, n + 1, k):

command1

...

commandn
```

*   递减 for：从 m 到 n（其中 m ≥ n），递减 k

```python
for (counter) in range (n, m-1, -k):

command1

...

commandn
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### Python 还是 R？

![image](img/chapter_title_below.png)

R 和 Python 语言绝对是数据科学领域最受欢迎的语言。两者之间的选择基本上取决于工作团队的概况和要进行的项目类型。图表 6 对这两种语言进行了简要比较，试图突出每种语言最重要的特征，以及其主要优点、缺点和使用方式。您会在互联网上找到许多比较这些语言的文章。总的来说，人们普遍认为两者都非常重要，并且在实践中观察到许多公司一直在其项目中结合使用这两种语言。

| R | Python |



| R 是一种由统计学家为统计学家创建的语言。其手册使用统计学家的词汇，语言结构也倾向于那些具有统计学家“思维”的人。因此，对于计算机科学家来说，它并不总是容易掌握。 | Python 是一种由计算机科学家为计算机科学家创建的语言。它是一种多范式语言，融合了系统开发的所有现代方面。因此，它通常对计算机科学家更具吸引力。 |

| R 是一种特定用途语言：它服务于数据分析。 | Python 是一种通用语言，不仅服务于数据分析，还服务于任何类型系统的开发，例如网站、游戏、企业系统等。 |

| 用于数据分析的基本数据结构，如数据框和数组，是 R 语言核心的一部分。 | 数据框和数组既不是核心的一部分，也不是标准 Python 库的一部分。它们需要通过安装数据分析包（如 `NumPy` 和 `pandas`）来整合到语言中。同样重要的是要注意，许多流行的 Python 包复制和/或扩展了 R、MATLAB 和其他通常用于科学计算的语言中存在的功能。 |

| 将 R 脚本与公司的其他系统集成更为困难。通常，需要使用一些第三方产品/组件。 | 一些公司更喜欢使用 Python 进行数据科学，正是因为与公司其他系统的集成可以直接完成。 |

| R 是一种解释型和交互式语言。 | Python 也是解释型和交互式语言。 |

| 通常，R 仍然更多地用于进行“经典统计”和数据可视化项目。 | Python 通常用于涉及人工智能/机器学习的项目。 |

| R 中包的安装和管理更简单：一切都通过中央 CRAN 仓库以简单的方式完成。这对于非计算机专业人士来说是一个有吸引力的因素。 | 安装 Python 及其包稍微困难一些。此外，存在许多 Python 发行版的事实常常让人困惑。然而，Python 也有一个名为 PyPi 的中央仓库。 |

| RStudio 是迄今为止使用最广泛的 R 程序开发 IDE。 | 没有哪个 IDE 在 Python 开发者中明显最受欢迎。有许多选择，如 Spyder、Rodeo 和 IPython（常用于数据科学项目）以及 PyDev（更适合通用应用开发）。 |

| R 拥有庞大的用户社区。这个社区在 Stack Overflow 等论坛上非常活跃。 | Python 也拥有庞大的用户社区，在 Stack Overflow 和其他互联网论坛上非常活跃。 |

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 第二章：创建和使用函数

![image](img/chapter_title_below.png)

Python 函数不过是一块被赋予名称的代码，这使得它可以在同一程序中被多次调用（即执行）。函数的创建源于许多系统和应用程序的共同实际需求：在程序的不同部分重复执行一系列特定的指令。

为了使概念清晰，以一个电脑游戏为例，每次玩家过关时都会显示某个动画。由于这种情况在同一场比赛中可能发生多次，负责设计动画的代码片段肯定会实现为一个函数（例如，可以命名为 `animacao_passa_fase()`）。

本章有两个目标。第一个是教你如何编写自己的函数。第二个是介绍标准库中的数学和统计函数，这是一组现成的、对数据科学非常重要的函数，当你安装任何 Python 发行版时，你都会“免费获得”它们！

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 创建函数

![image](img/chapter_title_below.png)

函数是一块命名的代码，它可以接收一个或多个值作为输入，称为参数或实参。它通常根据这些参数返回一些计算结果（尽管在 Python 中，并非所有函数都需要返回结果或接收输入参数）。

保留字 `def` 用于定义函数。更具体地说，要创建一个函数，你必须首先输入 `def` 这个词，然后指定函数的名称、它的参数（如果有的话），最后是对应于函数体的代码块。

### 程序 12 - 定义一个名为 "track_etaria" 的函数

此函数以一个人的年龄（整数）作为输入，并返回其年龄范围（字符串）作为输出。应使用 `return` 命令来返回函数值。

```python
#P012: creating and using a function

def range_etaria(age):

    if (age < 18) :

        return '<18'

    elif (age >= 18 and age < 30) :

        return '18-29'

    elif (age >= 30 and age < 40) :

        return '30-39'

    else :

        return '>=40'

### Calling the function with different values for the parameter "age"

a = age_range(15) b = age_range(50) c = age_range(35)

print(a); print(b); print(c)
```

输出 [12]:

```
<18

>=40

30-39
```

你可能已经注意到，程序以 `range_etaria()` 函数的定义开始（第 2-10 行）。函数定义的第一行包含 `def` 这个词，称为函数头，而后面的几行构成其函数体。函数头应以“:”结尾，函数体应缩进。一旦定义了函数，就可以在程序中的任何地方使用它。这正是我们所做的！在程序 12 中，`range_etaria()` 函数被调用了三次，填充了变量 `a`、`b` 和 `c`：

```python
a = age_range(15)

b = age_range(50)

c = age_range(35)
```

在程序主体中，函数需要在调用之前定义。因此，例如，你不能将 `age_range(35)` 命令放在定义该函数的代码之前。请注意，当你尝试这样做时，Spyder IDE 本身会发出警告。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 模块

![image](img/chapter_title_below.png)

使用函数有两种方式。第一种是在同一个程序中创建并运行它，就像我们刚才做的那样。第二种是在与主程序分开的文件中定义它，然后使用 `import` 命令导入它。在 Python 世界中，一个只包含函数的文件被称为模块。

### 程序 13 - 模块导入

如果你保存一个名为 `my_functions.py` 的文件，其中包含函数 `track_etaria()` 的定义，你可以使用下面程序所示的形式导入它并将其用作 Python 模块。

```python
#P013: Importing and using a function from a module

import my_functions

a = my_functions.age_range(15) b = my_functions.age_range(50) c = my_functions.age_range(35)

print(a); print(b); print(c)
```

输出 [13]:

```
<18

>=40

30-39
```

注释：

*   如图所示，使用模块函数的方式有点不同：你必须先写模块名称，然后是一个点（`.`）和函数名称（例如，`my_functions.file_file(18)`）。

*   文件名必须具有扩展名 `.py`（例如，`my_functions.py`）。但是，在导入模块时，不应指定 `.py`。

*   一个模块可以包含一个或多个函数。

*   文件必须保存在与将使用它的程序相同的文件夹中，或者保存在可以从任何其他文件夹访问的文件夹中（在 Windows 环境中，是在 `PATH` 环境变量中指定的文件夹）。

### 包




Python 允许你将包含相似或相关功能的模块分组到一个称为包的结构中。其他程序也可以通过`import`命令导入这些包。

在本书中，我们将不涉及包的创建。然而，在后续章节中，我们将向你展示如何使用通过 PyPI 获取的 WinPython 提供的几个现成包。

## 可选参数与 None 值

函数可以定义可选参数，如下例所示。

程序 14 - 带可选参数的函数

在这个程序中，`sum_numbers()`函数有三个参数（`x`、`y`和`z`），但第三个参数的默认值是`None`。这允许你通过传递两个或三个数字作为参数来调用该函数。在第一种情况下，它将返回`x + y`，在第二种情况下返回`x + y + z`。

```python
### P014: 带可选参数的函数
def sum_number(x, y, z=None):
    if (z == None):
        return x + y
    else:
        return x + y + z

print(sum_number(1, 2))
print(sum_number(1, 2, 3))
```

输出 [14]:
```
3
6
```

但`None`是什么？这是一个特殊值，它有自己的类型（`NoneType`），可以理解为“没有任何东西”。回到可选参数，重要的是要注意这些参数在函数声明中应始终放在最后一个参数的位置。除了`None`，你还可以为可选参数分配任何其他默认值。参见以下示例。

程序 15 - 带有默认值参数的函数

定义`f_calculate()`函数，其第三个参数（`operation`）的默认值为`"+"`。如果你在调用函数时不传递第三个参数，则自动采用值`"+"`。

```python
### P015: 另一个带默认值参数的函数
def f_calculate(x, y, operation='+'):
    if (operation == '+'):
        return x + y
    elif (operation == '-'):
        return x - y
    elif (operation == '*'):
        return x * y
    elif (operation == '/'):
        return x / y
    else:
        return 'invalid operation!'

print(f_calculate(1, 2))  # 返回 1+2 = 3
print(f_calculate(1, 2, '+'))  # 返回 1+2 = 3
print(f_calculate(1, 2, '-'))  # 返回 1-2 = -1
print(f_calculate(1, 2, '*'))  # 返回 1*2 = 2
print(f_calculate(1, 2, '/'))  # 返回 1/2 = 0.5
print(f_calculate(1, 2, '.'))  # 返回 'invalid operation'
```

输出 [15]:
```
3
3
-1
2
0.5
Invalid operation!
```

## 过程

在前面的例子中，所有定义的函数都使用`return`命令返回某个值。然而，你也可以使用`def`命令创建只执行某种操作但不向用户返回任何值的函数。这些函数没有`return`命令。

程序 16 - 不返回值的函数定义

以下示例说明了一个 Python 程序，其中包含函数声明`print_head()`。考虑它用于将`name`中传递的字符串打印为假设公司报告的标题。调用时不返回任何值！相反，它只是执行一个操作：打印标题。

```python
### P016: 不返回值的函数
def print_header(name):
    print("\n———————————————————-")
    print("* * Report -" + name)
    print("——————————————————-—\n")

print_header('Bestsellers')
print_head('Out of Stock')
```

输出 [16]:
```
———————————————————-
* * Report - Top Selling Products
———————————————————-
———————————————————-
* * Report - Out of Stock Products
———————————————————-
```

在其他编程语言中，不返回值的可重用模块被称为过程或 void。但在 Python 中，无论是否返回值，一切都被视为函数，正如你在进行`print_header()`类型检查时可以确认的那样：

```python
print(type(print_header))
```

输出 [16]:
```
<class 'function'>
```

同样重要的是要明确，你可以创建没有参数的函数。例如，如果公司报告的所有标题都有固定消息，则函数`print_head()`将不需要任何参数，如下所示：

```python
def print_header():
    print("\n———————————————————-")
    print("* * * * Report * * * *")
    print("——————————————————-—\n")
```

## 参数值

在 Python 中，当原始类型（整数、浮点数、字符串或布尔值）的变量作为参数传递给函数，并在函数的代码块内更改其内容时，该更改不会反映到主程序（调用函数的程序）中。为了便于理解这个概念，我们将展示一个示例程序，并对其进行详细注释。

程序 17 - 接收原始类型变量作为参数的函数

```python
### P017: 参数传递 - 原始类型变量
def sum_um(number):
    number = number + 1
    print("I added one inside the function:", number)

k = 100
print('original value of k:', k)
soma_um(k)
print('Finished the function and k didn\'t actually change:', k)
```

输出 [17]:
```
the original value of k: 100
I added one into the function: 101
Finished the function and k did not actually change: 100
```

解释：

*   首先，我们定义了一个非常简单的函数，称为`soma_um(numero)`，这是一个过程风格的函数，即不返回值。该函数接受一个数字作为输入，将该数字加一，然后打印其值。

*   然后开始主程序，指令为`k=100`和`print('original value of k:', k)`。到目前为止没有新内容！让我们借此机会介绍一个新概念：`k`被称为全局变量，因为它是在主程序体中声明的变量。在函数内声明的变量则称为局部变量。

*   接下来是指令：`soma_um(k)`，其中变量`k`作为参数传递给`soma_um(numero)`。这样，`number`的值就与`k`的值相同，即 100。在函数内部，`number`增加一个单位（变为 101...打印`number`的内容以消除疑虑！）。

*   然而，当函数“死亡”（执行结束）时，你会发现这个更改没有反映到`k`（正如主程序的最后一个`print()`所示）。更清楚地说：尽管`number`在`soma_um(numero)`函数内从 100 变为 101，但`k`的值在此函数外仍保持为 100。

但为什么会这样呢？答案很简单。这是因为在 Python 语言中，所有与原始类型关联的函数参数始终被视为值参数。每当一个变量作为值参数传递给函数时，会自动生成它的临时副本。

在函数执行期间，只使用这个临时副本。因此，当参数值被更改时，这只会影响临时存储（效果仅限于函数内部）。过程外的变量（全局变量，我们例子中的`k`）永远不会被触及。




## 预定义函数

![image](img/chapter_title_below.png)

预定义函数（内置函数）是 Python 语言本身的一部分，无需导入任何模块即可使用。在上一章中，我们使用了其中的三个：`type()`、`print()` 和 `input()`。下面再介绍九个预定义函数。在使用的符号中，请考虑 `x` 是整数或浮点数类型的参数，`s` 是字符串类型的参数：

### 数值函数

*   `abs(x)`：返回 `x` 的绝对值；
*   `pow(x, y)`：返回 `x` 的 `y` 次幂。
*   `round(x, d)`：返回 `x` 四舍五入到 `d` 位小数的结果（在这种情况下，`x` 必须是浮点数）。

### 字符串函数

*   `len(s)`：返回 `s` 的长度（字符数）；
*   `max(s)`：返回 `s` 中最大的字符，考虑字典顺序；
*   `min(s)`：返回 `s` 中最小的字符，考虑字典顺序。

### 类型转换函数

*   `float(s)`：将字符串 `s` 转换为浮点数。变量 `s` 必须包含一个有效的数字，整数或浮点数；否则，函数返回错误；
*   `int(s)`：将字符串 `s` 转换为整数。变量 `s` 必须包含一个有效的整数；否则，函数返回错误；
*   `str(n)`：将数字 `n` 转换为字符串。当需要将字符串与数字连接时，必须使用此函数。

### 程序 18 - 预定义函数使用示例

```python
#P018: predefined functions

#Numeric functions
n1=100
n2=3.141592653
n3=9.99

print(abs(1000), abs(-500), abs(2 * -2.5), abs(0)) #0

print(pow(n1,2))#10000

print(round(n2,2))#3.14

print(round(n2), round(n3))#10

#Conversion functions

s1='5'
s2='9.99'

print(int(s1))#converted '5' -> 5

print(float(s2)) #converted '9.99' -> 9.99

print('The value of 10 digit PI is: ' + str(n2))
print('The value of 2 digit PI is: ' + str(round(n2,2)))

#functions of string
s1='python'
s2='unconstitutional'

print(len(s1))#6

print(len(s2))#16

print(max(s1))#'y'

print(min(s1))#'h'
```

输出 [18]：

```
1000 500 5.0 0

10000

3.14

3 10

5

9.99

The value of PI with 10 digits is 3.141592653
The value of PI with 2 digits is: 3.14

6

16

y

h
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 数学模块

![image](img/chapter_title_below.png)

`math` 模块是标准库中众多模块之一。因此，任何 Python 发行版（CPython、Anaconda、WinPython 等）都会自动安装它。该模块提供了许多有用的数学函数和常量，例如取整、三角函数、对数函数等。在使用之前，你需要使用下面所示的命令导入它：

```python
import math
```

下面分别列出了 `math` 模块提供的一些主要常量和函数。以下是一个展示其用法的程序。

### 'Math' 模块常量：

*   `math.pi`：数学常量 3.14159；
*   `math.e`：数学常量 2.718281（欧拉数）；
*   `math.tau`：数学常量 6.283185（等同于 2π）；
*   `math.inf`：表示 + ∞ 的浮点值。对于 – ∞，只需使用 `-math.inf`；
*   `math.nan`：这是著名的 NaN，表示“非数字”的浮点值。每当数字无法表示计算结果时，Python 就会生成此值。任何涉及 NaN 的计算结果始终为 NaN（例如 `1 + NaN = NaN`）。

### 'Math' 模块函数：

#### 取整函数

*   `math.ceil(x)`：“向上”取整，即返回大于或等于 `x` 的最小整数；
*   `math.floor(x)`：“向下”取整，即返回小于或等于 `x` 的最大整数。
*   `math.trunc(x)`：截断，即限制 `x` 的位数。

#### 对数/指数函数

*   `math.exp(x)`：返回 `e` 的 `x` 次幂；
*   `math.log2(x)`：返回 `x` 以 2 为底的对数；
*   `math.log10(x)`：返回 `x` 以 10 为底的对数；
*   `math.log(x, b)`：返回 `x` 以 `b` 为底的对数（根据 Python 文档，仅当 `b` 不同于 2 和 10 时才应使用）。
*   `math.pow(x, y)`：返回 `x` 的 `y` 次幂；
*   `math.sqrt(x)`：返回 `x` 的平方根；

#### 三角函数（在所有函数中，`x` 是必须以弧度为单位给出的角度）

*   `math.acos(x)`：返回 `x` 的反余弦值；
*   `math.asin(x)`：返回 `x` 的反正弦值；
*   `math.atan(x)`：返回 `x` 的反正切值；
*   `math.cos(x)`：返回 `x` 的余弦值；
*   `math.sin(x)`：返回 `x` 的正弦值；
*   `math.tan(x)`：返回 `x` 的正切值；
*   `math.degrees(x)`：将 `x` 角度从弧度转换为度；
*   `math.radians(g)`：将角度 `g` 从度转换为弧度。

#### 双曲函数

*   还有类似的双曲函数，其名称总是以字母 "h" 结尾。例如：`math.tanh(x)` 返回 `x` 的双曲正切值。

#### 值测试函数

*   `math.isnan(x)`：如果 `x` 是 NaN，则返回 `True`；否则返回 `False`；
*   `math.isfinite(x)`：如果 `x` 既不是无限大也不是 NaN，则返回 `True`；否则返回 `False`；
*   `math.isinf(x)`：如果 `x` 是无限大，则返回 `True`；否则返回 `False`。

### 程序 19 - 'math' 模块常量和函数使用示例

```python
#P019: 'math' module

import math

### Constant PI

print('PI=',math.pi)#3.141592653589793

#Rounding functions

x1 = 5.9

print('\n')
print(x1)

print('ceil',math.ceil(x1))
print('floor',math.floor(x1))
print('trunc',math.trunc(x1))

#logarithm
print('\n')
x2 = 1024

print('log of ',x2, 'in base 2: ', math.log2(x2))

#prints table with sine, cosine and tangent of 30, 45 and 60
#note that it is necessary to convert the angles to radian
print('\n')

for angle_degrees in range(30,61,15):
    angle_radians = math.radians(angle_degrees)
    print('\n* * * Angulo=',angle_degrees, ' degrees')

    print('SENO=',round(math.sin(angle_radians),2))
    print('COSSENO=',round(math.cos(angle_radians),2))
    print('TANGENTE=',round(math.tan(angle_radians),2))
```

输出 [19]：

```
PI= 3.141592653589793

5.9

ceil 6

floor 5

truncated 5

log of 1024 in base 2: 10.0

* * * Angle= 30 degrees
SENO= 0.5
COSSENO= 0.87
TANGENT= 0.58

* * * Angle= 45 degrees
SENO= 0.71
COSSENO= 0.71
TANGENT= 1.0

* * * Angle= 60 degrees
SENO= 0.87
COSSENO= 0.5
TANGENT= 1.73
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 统计模块

![image](img/chapter_title_below.png)

该模块提供了对数据集进行基本统计计算的函数。要处理的数据必须指定为值列表。它提供了计算集中趋势和离散程度度量的函数，如下所示（考虑参数 `lst` 是以列表形式表示的数据集）。

### 统计模块函数：

*   `statistics.mean(lst)`：`lst` 值的平均值；
*   `statistics.median(lst)`：`lst` 的中位数（一个优点是不需要对值进行排序）；
*   `statistics.harmonic_mean(lst)`：调和平均数；
*   `statistics.mode(lst)`：离散值列表的众数；
*   `statistics.median_low(lst)`：当 `lst` 具有偶数个值时，返回用于计算中位数的两个值中较小的一个。例如：对于 `[1,2,3,4]`，返回 2；
*   `statistics.median_high(lst)`：当 `lst` 具有偶数个值时，返回用于计算中位数的两个值中较大的一个。例如：对于 `[1,2,3,4]`，返回 4；
*   `statistics.median_grouped(lst)`：返回分组连续数据的中位数，使用插值法计算为第 2 四分位数；
*   `statistics.stdev(lst)`：样本标准差；
*   `statistics.pstdev(lst)`：总体标准差；
*   `statistics.variance(lst)`：样本方差；
*   `statistics.pvariance(lst)`：总体方差；



### 程序 20 - 统计模块函数使用示例

IMDb (https://www.imdb.com/) 是一个知名的电影网站，存储了数十万部电影的完整信息。这些电影中包括米洛斯·福尔曼执导的作品，这位电影导演曾两次获得奥斯卡最佳导演奖。IMDb 允许用户为电影打分，分数范围从 0 到 10。当用户搜索某部电影的信息时，IMDb 还会显示用户的平均评分。对于导演米洛斯·福尔曼，他 1970 年后执导的电影平均评分如下：

| 电影 | 公众评分（平均） |
| :--- | :--- |
| Insatiable Search (1971) | 7.4 |
| A Stranger in the Nest (1975) | 8.7 |
| Hair (1979) | 7.6 |
| In the Ragtime Season (1981) | 7.3 |
| Amadeus (1984) | 8.3 |
| Valmont - A History of Seductions (1989) | 7.0 |
| The People Against Larry Flint (1996) | 7.3 |
| The World of Andy (1999) | 7.4 |
| Shadows of Goya (2006) | 6.9 |
| Double placená procházka (2009) | 6.7 |

下面列出的程序创建了两个值列表，分别称为 `movie_names` 和 `movie_evaluation`，用于接收电影的名称和评分。然后，我们展示如何使用 `statistics` 模块来计算评分的平均值、中位数、方差和标准差。注意，在导入时为 `statistics` 模块指定了一个别名（`import statistics as s`）。这样，只需写字母 `s` 而不是 `statistics` 就可以使用其函数（别名不是必须的，我们这样做只是因为 `statistics` 这个词太长了！）。

```python
#P020: 'statistics' module

import statistics as s

names_films = ['Insatiable Search (1971)', 'A Stranger in the Nest (1975)',
              'Hair (1979)',
              'In Ragtime Time (1981)', 'Amadeus (1984)',
              'Valmont - A History of Seductions (1989)', 'The People Against Larry Flint (1996)',
              'The World of Andy (1999)', 'Shadows of Goya (2006)',
              'Dobre placená procházka (2009)']

evaluation_films = [7.4, 8.7, 7.6, 7.3, 8.3, 7.0, 7.3, 7.4, 6.9, 6.7]

print('mean = ', s.mean(evaluation_films))
print('median = ', s.median(evaluation_films))
print('variance = ', s.variance(evaluation_films))
print('standard deviation = ', s.stdev(evaluation_films))
```

输出 [20]:
```
average = 7.46
median = 7.35
variance = 0.3804444444444443
standard deviation = 0.61680178699842
```

## ‘Random’ 模块

该模块提供了一系列用于生成随机数的函数。以下是一些示例：

Random 模块函数：

*   `random.random()`：返回一个范围在 `[0.0, 1.0)` 内的实数（`float`）。此表示法表示可以生成 0.0，但不能生成 1.0；
*   `random.randint(start, end)`：返回一个范围在 `[start, end)` 内的整数；
*   `random.choice(sequence)`：从序列中抽取一个元素；
*   `random.seed(seed)`：用于在可重复实验中定义种子。当未指定种子时，它会根据系统时间戳（日期和时间，纳秒精度）进行分配；
*   `random.getstate()`：捕获随机数生成器的当前状态（参见程序 21）。
*   `random.setstate(e)`：用于将生成器返回到之前由 `getstate()` 函数捕获的状态。

### 程序 21 - ‘Random’ 模块函数使用示例

请特别注意使用种子时应遵循的步骤。

```python
#P021: 'random' module

import random

#(1)-randint() function

for i in range(6):
    n = random.randint(1,61) #Next mega-seine numbers???
    print(n)

#(2)-function choice()

k = random.choice([1,2,3,4,5])
print(k)

#(3)-working with seeds

#When the seed is not specified, Python uses the system timestamp
#, and the values of n1 and n2 will change whenever the program is run
n1=random.random()
n2=random.random()
print(n1, n2)

#? But if you specify the seed, the series of numbers will always be the same:

state = random.getstate()
random.seed(2019)

x1=random.random()#0.8323...
x2=random.random()#0.7889...

print(x1, x2)
random.setstate(state)

#IMPORTANT: to be able to "disable" the seed (return to the default value, i.e.
#the system timestamp), it is necessary to use the recipe shown above:
#
### 1 -> capture the defaut state of the generator (which is the system timestamp),
### Using getstate()
### 2 -> change the seed with seed()
### 3 -> return to default generator state using setstate
```

输出 [21]:
```
23
42
59
10
33
6
1
0.340729993052193 0.12938782726427955
0.8323024001314224 0.7889290619064494
```

值得查阅 `random` 模块的完整文档 13，以了解其他有趣的函数。此外，重要的是要知道标准库中还有另外两个数学模块：`fractions`（有理数的数值运算实现）和 `decimal`（具有固定或浮点表示的实数算术）。更不用说 `NumPy` 库了，它是本系列下一本书的主题，负责提供一套丰富的工具，用于高效操作向量和矩阵。

## Print() 函数

`print()` 函数用于在默认输出设备（通常是计算机的视频监视器）上打印一个或多个对象（消息、数字、列表等）。此函数在迄今为止的所有代码示例中都已使用过，但仅以基本方式使用。下面是一个展示其他使用可能性的程序。

### 程序 22 - 可用于丰富 Print() 函数功能的参数和运算符

```python
#P022: print() revisited

a=1; b=2; c=3

#Prints values of "a", "b" and "c" separated by space
print(a,b,c)#1 2 3

#sep" parameter: exchange space for specified separator
print(a,b,c,sep=';')#1;2;3

#The special operator %s allows the creation of a formatted output
#It has two operands: the formatted string and a value
v=3.14
print("PI=%s" % v)#PI=3.14

#The escape sign (\) also allows you to print quotes ("Printing quotes \")#printing quotes "
print('Printing quotes \'')# Printing quotes.'

### Adding line breaks with 

print ("line1\nline2\nline3")

### Separating values by tabulation with 	
print("column1\tcolumn2\tcolumn3")
```

输出 [22]:
```
1 2 3
1;2;3
PI=3.14
Printing quotes " Printing quotes '
line1
line2
line3
column1 column2 column3
```

## Help() 函数

`help()` 函数显示有关 Python 语言特定命令、函数或方法的帮助文本。

```python
help(len)#shows the help of the len() function
```

```
Help on built-in function len in module builtins:

len(obj, /)
    Return the number of items in a container.
```

```python
import statistics
help(statistics.median_low) #shows the help of the 'median_low' function of the module
#'statistics' (module needs to be imported)
```

```
Help on function median_low in module statistics:

median_low(date)
    Return the low median of numeric data.

    When the number of data points is odd, the middle value is returned. When it is even, the smaller of the two middle values is returned.

median_low([1, 3, 5])
3
median_low([1, 3, 5, 7])
3
```



![image](img/chapter_title_above.png)

# 第三章：原生数据结构

![image](img/chapter_title_below.png)

数据结构（DS）用于组织和存储相关数据集，以便不同的算法能够高效地处理它们。作为一名数据科学家，你将经常需要使用数据结构来研究或转换数据库。

数据结构可分为两类：原始数据结构和非原始数据结构（也称为复杂或聚合数据结构）。我们已经非常熟悉原始数据结构，它们就是存储原子值（即简单且不可分割的值）的常见变量，类型可以是 `int`、`float`、`string` 或 `boolean`。例如，存储人名的字符串变量和存储其薪水的浮点数变量。

另一方面，聚合数据结构则要高级得多。它们可以存储相关值的集合，并以某种“智能”的方式将它们组织在不同的单元格中。这种结构的一个例子是包含公司所有员工姓名和薪水的内存表，其中数据按薪水升序排列。在现代编程语言（如 Python）中，聚合数据结构通常附带一些有用的方法，以方便操作（“方法”只是函数的一个更时髦的名称！）。

在本章中，你将学习如何使用 Python 语言的四种原生聚合数据结构：列表、元组、集合和字典。完成本章后，你将对每种数据结构的主要特征、主要操作类型以及实际用例有扎实的理解。这些知识对于掌握 Python 的数据科学专用包（如 `NumPy` 和 `pandas`）非常重要，这些包提供了更复杂的聚合数据结构。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 列表

![image](img/chapter_title_below.png)

列表是一个有序的元素序列，每个元素都关联一个数字，用于指示其位置。这个数字称为索引。列表中的第一个关键数字总是 0，第二个是 1，依此类推。Python 的列表类似于其他编程语言（如 Java 或 C）的向量，但更灵活一些。要创建一个列表，只需在方括号中指定一个值序列，值之间必须用逗号分隔。以下是一些示例：

```python
writers = ['Arnest Hemingway', 'Tony Morrison', 'Mark Twain']
sequence_fibonacci = [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
empty_list = []
```

列表的元素不必是相同的类型。例如，以下列表包含字符串、浮点数甚至子列表的值：

```python
mixed_state = ['Anna', 9.5, [10, 20, 30]]
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 列表操作

![image](img/chapter_title_below.png)

程序 23 - 列表中的索引、切片、迭代、搜索和修改操作

该程序定义了一个名为 `lst_bugs` 的列表，其元素是里约热内卢的一些动物，它们不像 Python 蛇那样可怕！该程序展示了访问元素和生成代表列表“剪辑”的子列表的几种不同方式。第一种操作称为索引，第二种称为切片。我们还介绍了按顺序遍历列表（迭代操作）以及搜索和修改其元素的基本方法。

#### P023：基本列表处理

```python
lst_animals = ['I love you', 'otter', 'sanderling', 'iguana']

size_list = len(lst_animals)  # 我们已知的 len() 函数可用于
### 获取列表大小（元素数量）

### (1) - 索引元素
first = lst_animals[0]  # 返回 'I saw you'
last = lst_animals[3]  # 返回 'iguana'
last_too = lst_animals[-1]  # 也返回 'iguana'

print('lst_animals:', lst_animals)
print('data type:', type(lst_animals))
print("total elements:", size_list)
print("first element:" + first)
print("last element:" + last)
print("last element again:" + last_too)
print('———————-')

### (2) - 迭代：使用 for-range() 循环遍历元素
k = 1
for b in lst_animals:
    print('element', k, '=', b)
    k = k + 1
print('———————-')

### (3) - 提取：获取切片
print(lst_animals[0:2])  # ['I love you', 'otter']
print(lst_animals[2:4])  # ['sanderling', 'iguana']
print(lst_animals[:2])  # ['I love you', 'otter']
print(lst_animals[2:])  # ['sanderling', 'iguana']
print('———————-')

### (4) - 运算符 in（搜索）：元素是否属于列表？
tem_otter = 'otter' in lst_animals
tem_python = 'python' in lst_animals
print("'otter' is listed? ->", tem_otter)
print("'python' is listed? ->", tem_python)

### (5) - 修改内容
lst_animals[2] = 'savory'  # 更改索引元素 2
print("new list ->", lst_animals)
lst_animals[:2] = ['weevil', 'guineapig']  # 更改元素 0 和 1
print("brand new list ->", lst_animals)
```

输出 [24]：

```
lst_animals: ['I love you', 'otter', 'sanderling', 'iguana']
data type: <class 'list'>
total elements: 4
first element: I saw you
last element: iguana
last element again: iguana
———————-
![image](img/scene_break.png)
element 1 = I saw you
element 2 = otter
element 3 = sanderling
element 4 = iguana
———————-
![image](img/scene_break.png)
['I have seen you', 'otter']
['sanderling', 'iguana']
['I have seen you', 'otter']
['sanderling', 'iguana']
———————-
![image](img/scene_break.png)
Is 'otter' on the list? -> True
Is 'python' on the list? -> False
new list -> ['I love you', 'otter', 'loons', 'iguana']
Brand New List -> ['weevil', 'guineapig', 'loons', 'iguana']
```

以下是程序的简要说明，分为五个部分：

*   第一部分展示了方括号 `[ ]` 用于访问列表的元素。在方括号内，你指定一个整数，该整数对应于你希望访问的元素的关键数字。如果指定负数，Python 会反向索引，即 -1 取列表中的最后一个元素，-2 取倒数第二个，依此类推。

*   在第二部分中，我们向你展示如何使用 `for...in` 结构来遍历列表。从属于循环的代码块将为列表的每个元素执行一次。请注意，在每次迭代中，变量 `b`（迭代变量）会自动接收列表中的一个元素。

*   第三部分是最有趣的，因此值得详细注释。它演示了 Python 用于切片操作的表示法。在此类操作中，你可以使用下面所示的语法从任何列表中获取子列表。

**列表切片操作语法 - 最常见的实用情况**

*   列表 `lst` 的切片操作：

    *   `lst[i: j]`：从索引元素 `i` 到索引 `j-1`。
    *   `lst[i:]`：从索引元素 `i` 到列表中的最后一个。
    *   `lst[: j]`：从第一个列表元素（索引 0）到索引元素 `j-1`。
    *   `lst[i: j: k]`：从索引元素 `i` 到最大索引 `j-1`，使用步长 `k`。
    *   `lst[-k:]`：获取列表的最后 `k` 个元素。
    *   `lst[:-k]`：在包含 `n` 个元素的列表中，返回前 `n-k` 个元素。

*   在第 4 部分中，我们展示了 `in` 运算符可用于测试特定元素是否属于列表（将返回 `True` 或 `False`）。

*   最后，第 5 部分介绍了更改列表内容的基本过程。请注意，我们可以修改单个元素，只需指定其索引，或者一次修改多个元素，使用与切片操作相同的表示法。

程序 24 - 列表允许的另外两个操作：重复和连接

```python
### P024: 重复和连接列表
lst1 = ['Denver', 'CO']
lst2 = ['USA']

### 重复：运算符 *
print(lst1 * 3)  # ['Denver','CO','Denver','CO','Denver','CO']
```



### 拼接：运算符 `+`

`print(lst1 + lst2)` #['Denver','CO','USA']

['Denver', 'CO', 'Denver', 'CO', 'Denver', 'CO']

['Denver', 'CO', 'USA']

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 方法

![image](img/chapter_title_below.png)

除了是一个 ED（数据结构），Python 列表也是一个对象。顾名思义，对象是与面向对象编程范式相关的概念，在第一章中已简要讨论过。

幸运的是，为了我们的喜悦，我们不需要理解任何关于面向对象编程的知识就能使用 Python 语言的对象。只需知道每个对象都是一个包含数据（对于列表而言，就是其元素）和方法（存在于对象“内部”且始终可供程序员使用的函数）的 ED 即可。

与普通函数（如 `len()`、`type()` 等）一样，方法可以接收零个或多个参数，并返回一个值。不同之处在于，要调用一个方法，我们必须在列表末尾添加一个句点（"."）和方法的名称——在面向对象编程术语中，这被称为“调用”方法（一个有点难听的名字，但不像“缩进”那么糟糕）。下面展示了一些列表可用的最重要方法。在采用的表示法中，请考虑“lst”是一个列表，“e”是一个元素。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 列表可用的方法

![image](img/chapter_title_below.png)

*   `lst.append(e)`：将元素“e”添加到“lst”中；

*   `lst.clear()`：移除列表中的所有元素；

*   `lst.count(e)`：统计“e”在“lst”中出现的次数；

*   `lst.extend(lst2)`：将列表“lst2”插入到“lst”的末尾；

*   `lst.index(e)`：返回“e”在“lst”中的最低索引；

*   `lst.insert(pos, e)`：将对象“e”插入到“lst”的“pos”位置；

*   `lst.remove(e)`：从“lst”中移除元素“e”；

*   `lst.reverse()`：反转列表；

*   `lst.sort()`：对“lst”的元素进行排序。

程序 25 - 示例列表 ED 方法的使用

```
#P025: 可用于数字列表的方法 = [0, 10, 15, 10, 20] print("原始列表: ", numbers)

how many_10 = numbers.count(10) #返回 2

print("值 10 出现的次数: ", quantos_10)

i_10 = numbers.index(10) #返回 1

print("第一次出现 10 的索引: ", i_10)

numbers.append(5)#将值 5 添加到列表末尾

print("修改后的列表 1: ", numbers)

numbers.insert(1,1000) #插入 1000 作为第二个元素

print("修改后的列表 4: ", numbers)

numbers.remove(10) #移除第一个元素 10

print("修改后的列表 3: ", numbers)

numbers.extend([50, 60]) #在末尾添加列表 [50, 60]

print("修改后的列表 5: ", numbers)

numbers.sort() #排序

print("排序后的列表: ", numbers)

numbers.reverse() #反转

print("反转后的列表: ", numbers)

numbers.clear() #清空列表

print("空列表: ", numbers)
```

输出 [25]:

原始列表: 0, 10, 15, 10, 20] 值 10 出现的次数: 2 第一次出现 10 的索引: 1

修改后的列表 1: [0, 10, 15, 10, 20, 5]

修改后的列表 4: [0, 1000, 10, 15, 10, 20, 5]

修改后的列表 3: [0, 1000, 15, 10, 20, 5]

修改后的列表 5: [0, 1000, 15, 10, 20, 5, 50, 60]

排序后的列表: [0, 5, 10, 15, 20, 50, 60, 1000]

反转后的列表: [1000, 60, 50, 20, 15, 10, 5, 0]

空列表: []

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 预定义函数与列表

![image](img/chapter_title_below.png)

一些 Python 预定义函数可以直接应用于列表，允许你执行某些操作而无需创建循环。下面将介绍这些函数。

可用于列表的预定义函数

*   `sum(lst)`：对列表的元素求和（仅适用于包含数字元素的列表）；

*   `min(lst)`、`max(lst)`：分别返回“lst”的最低和最高值（适用于任何类型的列表）；

*   `len(lst)`：返回列表的大小。

程序 26 - 在列表中使用预定义函数

以下是八位参与者在一项研究中的智商测试结果。

受访者    智商

Asif    126

Bill    100

Bob    130

Jim    92

Liu    120

Joan    99

Rakesh    125

Zangh   72

以下程序展示了如何使用预定义函数来计算最大、最小和平均智商。

```
#P026: 在列表上应用预定义函数

lst_qi = [126, 100, 130, 92, 120, 99, 125, 72]

print("智商测试结果: ", lst_qi)

print("最大值: ", max(lst_qi))

print("最小值: ", min(lst_qi))

print("总和: ", sum(lst_qi))

print("平均值: ", sum(lst_qi) / len(lst_qi))
```

输出 [26]:

智商测试结果: [125, 92, 72, 126, 120, 99, 130, 100]

最大值: 130

最小值: 72

总和: 864

平均值: 108.0

列表与统计模块

*   不要忘记，统计模块的所有函数（在‘统计模块’课程中展示）也可以直接应用于列表。其中包括用于计算方差、标准差、中位数、众数等的函数。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 列表比较

![image](img/chapter_title_below.png)

比较运算符可用于列表、元组（见下一节）、字符串和其他类型的序列。比较从每个序列的第一个元素开始。如果它们相等，则比较第二个元素，依此类推，直到找到不同的元素。后续元素将被忽略。示例：

`[1,2,3] > [1, 5, 10]` #返回 False

`[20] > [10, 998, 800]` #返回 True

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 克隆列表

![image](img/chapter_title_below.png)

假设你有一个列表“a”，并想在另一个列表“b”中生成它的副本。在这种情况下，你绝对不应该使用以下命令：

- `b = a`

这是什么意思？发生的情况是，在 Python 中，每个涉及复杂对象（基本上，除了原始 ED 之外的任何东西）的赋值操作都不会导致创建一个新对象。相反，赋值只会创建一个引用原始对象的新变量。用计算机术语来说，这个过程被称为浅拷贝。

然而，在许多实际情况下，你可能对称为深拷贝的操作感兴趣，该操作包括创建对象的真实副本或克隆。在这种情况下，Python 提供了两种解决方案：

*   切片：列表的切片操作总是生成克隆（即，生成的子列表始终是列表数据的真实副本）。这样，使用命令 `b = a[:]`，你可以获得一个实际上是原始列表完整副本的子列表。

*   'copy'模块：提供了一个名为 `deepcopy()` 的函数，用于对列表以及任何复杂对象进行深拷贝：`b = copy.deepcopy(a)`。

程序 27 - 制作列表的干净副本和克隆

```
#P027: 浅拷贝（引用）与深拷贝（克隆）

import copy

#1-浅拷贝

print('* * * 浅拷贝') a = [1,2,3,4,5]

b = a

print('-a=',a)

print('-b=',b)

b[0] = 999

print('t-a',a)

print('\t-b:',b)

print('\t-a is b?',a is b)#True（运算符 "is" 检查两个对象

#是否具有相同的引用）

print('\n ')

#2-使用切片技术进行深拷贝

print('* * * 使用切片进行深拷贝') c = [1,2,3,4,5]

d = c[:]

print('-c=',c)

print('-d=',d) d[0] = 999

print('t-c:',c)

print('\t-d:',d)

print('t-c is d?',c is d)#False

print('\n ')

#3-使用 'copy' 进行深拷贝 print('* * 使用模块 \'copy\' 进行深拷贝') and = copy.deepcopy(c)

print('-c=',c)
```



print('-e=',e) e[0] = 999

print('t-c:',c)

print('t and:',e)

print('t-a is b?',c is d)#False

输出 [27]:

* * 浅拷贝

-a= [1, 2, 3, 4, 5]

-b= [1, 2, 3, 4, 5]

-a [999, 2, 3, 4, 5]

-b: [999, 2, 3, 4, 5]

-a is b? True

—————————————————-—

![image](img/scene_break.png)

* 使用切片进行深拷贝

-c= [1, 2, 3, 4, 5]

-d= [1, 2, 3, 4, 5]

-c: [1, 2, 3, 4, 5]

-d: [999, 2, 3, 4, 5]

-c is d? False

—————————————————-—

![image](img/scene_break.png)

* * 使用 'copy' 模块进行深拷贝

-c= [1, 2, 3, 4, 5]

-e= [1, 2, 3, 4, 5]

-c: [1, 2, 3, 4, 5]

-e: [999, 2, 3, 4, 5]

-a is b? False

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 列表作为函数参数

![image](img/chapter_title_below.png)

在“创建角色”课程中，我们了解到，当一个存储原始值（int、float、string 或 boolean）的变量作为参数传递给函数时，它始终是一个值参数。这意味着在函数代码块内对该变量内容所做的任何更改都不会反映在主程序中。

相反，如果一个复杂对象（如列表、字典、集合等）作为参数传递给函数，它将始终是一个引用参数。这意味着对该对象格式或内容所做的更改将是永久性的，即它们将反映在主程序中。这种行为是自动的，无法修改（与 C 和 Pascal 等“根”语言中的情况不同）。

程序 28 - 将复杂对象类型（列表）作为函数参数传递

#P028: 函数参数：

#原始类型变量 (int) 与 复杂类型对象 (list)

def f_dummy(z):

if type(z) == list: z[0] = 999

else:

z = 999

x = 0

lst = [1,2,3,4,5]

print('x before calling the function f_dummy:',x) f_dummy(x)

print('x after calling the function f_dummy:',x)

print(' ')

print('lst before calling the function f_dummy:',lst) f_dummy(lst)

print('lst after calling function f_dummy:',lst)

输出 [29]:

x before calling function f_dummy: 0 x after calling function f_dummy: 0

———————————————————— 

![image](img/scene_break.png)

lst before calling function f_dummy: [1, 2, 3, 4, 5]

lst after calling function f_dummy: [999, 2, 3, 4, 5]

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 引用参数与值参数

![image](img/chapter_title_below.png)

*   引用参数的更改是永久性的，因为在内部，Python 传递给函数的不是对象的副本，而是对象在内存中的地址。也就是说：函数的参数和作为参数传递的对象共享相同的内存地址。因此，对前者的更改会永久地反映在后者中。

*   值参数的工作方式完全不同：作为参数传递的变量的临时副本存储在某个空闲内存位置。在函数执行期间，仅使用此临时副本。如果参数的值被更改，那只会影响临时存储。过程外部的变量永远不会被触及。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 元组

![image](img/chapter_title_below.png)

与列表一样，元组表示由整数索引的值序列。然而，这两种数据结构之间有一个关键区别：元组是不可变的，即它们的元素不能被更改。因此，它们可以用作字典键（参见紧接下一课的课程），以及其他列表无法扮演的角色类型。

程序 29 - 元组类型 ED 的基本创建和操作

查看应使用哪些括号来创建元组。

#P029: 元组 - 基本创建和操作

#包含 5 个元素的元组

t1 = (10, 20, 30, 40, 50)

### 要创建包含单个元素的元组，

### 在末尾使用逗号

t2 = (100,)

#空元组 - tuple() 是元组构造函数方法。

t3 = tuple()

#如果将序列传递给元组（例如字符串或列表），

#? 则使用序列的元素创建元组

t4 = tuple('DATA')#('D','A','D','O','S')

print('t1: ', t1)

print('data type: ', type(t1)) print('t1[0] -> ', t1[0])#10

print('t1[2:] -> ', t1[2:])#(30,40,50)

print('t2: ', t2)

print('t3: ', t3)

print('t4: ', t4)

输出 [29]:

t1: (10, 20, 30, 40, 50)

data type: <class 'tuple'> t1[0] -> 10

t1[2:] -> (30, 40, 50)

t2: (100,)

t3: ()

t4: ('D', 'A', 'D', 'O', 'S')

运算符 *（重复）、+（连接）、in（归属测试）也适用于元组，函数 len()、min()、max() 和 sum() 也是如此。但是，如果你尝试更改元组，你将得到一个错误，因为元组是不可更改的：

t1[0] = 1000

TypeError: 'tuple' object does not support item assignment

Python 语言的一个有趣特性被称为元组赋值。它对应于在单行中为多个变量赋值的能力，使用如下所示的语法：

a, b = ('Bob', 'Marley')

print(a)

print(b)

Out[1]:

Bob

Marley

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 元组与列表

![image](img/chapter_title_below.png)

*   元组和列表之间的区别在于元组是不可变的，而列表不是。这意味着一旦定义，元组就不能输入、删除或修改值。起初，元组的“不可变性”可能看起来毫无意义。然而，在需要与外部函数或程序共享数据但又不希望数据被修改的情况下，它实际上是一个非常有用的特性。

*   此外，涉及真实和人工数据库的文章中报告的实验表明，对于大多数搜索操作，元组比列表更高效（更快）。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 集合

![image](img/chapter_title_below.png)

集合是元素的无序集合。与列表和元组不同，集合不能有重复元素（即，给定元素在集合中出现 0 次或 1 次）。由于集合排序的概念不存在，因此其元素没有键数字。要创建集合，只需在花括号之间指定一系列值，用逗号分隔。看一些例子：

genres = {'Drama', 'Romance', 'Action', 'Adventure'} numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

set_empty = set()

如果我们尝试创建一个包含重复元素的集合，Python 将自动删除重复项：

x = {1, 1, 1, 1, 2}#结果为 {1, 2}

set() 函数也可用于从序列（列表、元组或字符串）创建集合：

y = set("DATA")#结果为 {'D', 'A', 'O', 'S'}

Python 集合与数学集合具有相同的含义。因此，这种类型 ED 的主要操作是数学的传统操作 - 并集、交集、差集、归属比和包含比（流行的“包含/被包含”）。此外，还有包含和删除元素的方法；最后，我们还可以使用 for 命令迭代集合的元素。

程序 30 - 联合类型 ED 的创建和基本操作

### P030: 集合 - 基本创建和操作

#定义 3 个集合

a = {0,1,2,3}

b = {2,3,4,5}

c = {1,2}

### 交集 (&)、并集 (|)、差集 (-) 和对称差集 (^)

print (a & b) # {2,3}




### 集合操作

```python
print(a | b)  # {0,1,2,3,4,5}

print(a - b)  # {0}

print(a ^ b)  # {0,1,4,5}
```

#### 包含关系（`<=`，`>=`）

```python
print('')

print(c <= a)  # True

print(c <= b)  # False

print(a >= d)  # True
```

#### 成员关系（`in`，`not in`）

```python
print('')

print(0 in a)  # True

print(0 in b)  # False

print(0 not in b)  # True
```

#### 添加与移除元素

```python
print('')

c.add(10)

c.add(20)

print(c)  # {1,2,10,20}
c.remove(10)

print(c)  # {1,2,20}
```

#### 清空集合（`clear`）与深拷贝（`copy`）

```python
print('')

c.clear()

print(c)  # set()

d = a.copy()

print(d)  # {0,1,2,3}
```

#### 迭代

```python
print('')

for item in b:
    print(item)
```

**输出：**
```
{2,3}
{0, 1, 2, 3, 4, 5}
{0, 1}
{0, 1, 4, 5}
```

---

![image](img/scene_break.png)

```
True False True
```

---

![image](img/scene_break.png)

```
True False True
```

---

![image](img/scene_break.png)

```
{1, 2, 10, 20}
{1, 2, 20}
```

---

![image](img/scene_break.png)

```
set()
{0, 1, 2, 3}
```

---

![image](img/scene_break.png)

```
2
3
4
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 字典

![image](img/chapter_title_below.png)

字典是一种数据结构，其中的元素是键值对。键用于标识一个项，值存储其内容。任何存储的值都可以通过其键被极其快速地检索。

字典与列表的一个根本区别在于，在列表中，确定元素位置的索引必须是整数，而在字典中，索引不仅可以是整数，还可以是任何基本不可变类型，例如字符串和元组。另一个区别是，在传统字典中，没有顺序的概念；也就是说，它是一个无序的键值对集合。以下是一些字典语句的示例：

```python
dic_students = {'M01':'Jane','M13':'George','M15':'Thomas','M04':'Aldous'}
dic_titulos = {'Portela':22,'Mangueira':19,'Beija-Flor':14}
dictionary_empty = {}
```

请注意：(i) 使用了 `{}` 来创建字典；(ii) 在键值对中，冒号 `:` 用于分隔键和值；(iii) 不同的元素用逗号分隔。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 基本操作

![image](img/chapter_title_below.png)

**程序 31 - 字典项的插入/删除、搜索和修改操作**

该示例展示了学生字典的基本创建和操作。在这个字典中，键是学号，值是学生姓名。展示了基本的字典操作：添加和删除项、检索值、修改值以及搜索字典中存在的键。

```python
### P031: 字典：基本创建和操作
dic_students = {'M01':'Hane','M13':'George','M15':'Thomas'}
print('dic_students (original): ', dic_students)

### 插入新学生（新的键值对）
dic_students['M04'] = 'Aldous'

### 将键 'M01' 关联的值更改为 Jane
dic_students['M01'] = 'Jane'

### 删除键元素 'M15'
del dic_students['M15']

### 检查键是否存在
has_M13 = 'M13' in dic_students  # 返回 True
has_M99 = 'M99' in dic_students  # 返回 False
print('dic_students (after changes): ', dic_students)

print('data type: ', type(dic_students))
print('exists mat. M13?: ', has_M13)
print('exists mat. M99?: ', has_M99)
```

**输出：**
```
dic_students (original):  {'M01': 'Hane', 'M13': 'George', 'M15': 'Thomas'}
dic_students (after changes):  {'M01': 'Jane', 'M13': 'George', 'M04': 'Aldous'}
data type:  <class 'dict'>
exists mat. M13?:  True
exists mat. M99?:  False
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 方法与迭代技巧

![image](img/chapter_title_below.png)

下面我介绍一些字典可用的主要方法。在下面的表示法中，请考虑 `dic` 是一个字典，`k` 是一个键。

**字典可用的方法**

*   `dic.keys()`：返回对 `dic` 所有键的引用；
*   `dic.values()`：返回对 `dic` 所有值的引用；
*   `dic.items()`：返回一个包含 `dic` 所有 `{key:value}` 对的对象；
*   `dic.clear()`：移除所有元素；
*   `dic.get(k)`：检索键元素 `k` 的值。如果 `k` 不存在，则返回 `None`；
*   `dic.update(d)`：将字典 `d` 的内容链接到字典 `dic`。如果 `d` 中的某个 `key:value` 对已经存在于 `dic` 中，则该信息将被覆盖。

**程序 32 - 字典方法与迭代的使用**

巴西地理统计局（IBGE）的国家网站（https://paises.ibge.gov.br/）允许通过主要的人口、社会、经济和环境指标来比较国家。在可用的不同信息中，有每个国家的总人口。下面的列表展示了一些示例：

```
Belize    179,014
Brazil    204,450,649
France    64,395,345
Mexico    127,017,224
New Zealand  2,213,123
Portugal    10,349,803
Uruguay    3,431,555
```

以下是一个程序，它创建了一个字典，其中键是国家名称，值是其人口。该程序使用了表 15 中描述的方法，并演示了如何遍历字典，即获取其所有的键和值。此操作使用 `items()` 方法和元组赋值特性完成，该特性在元组部分的末尾介绍。

```python
### P032: 字典方法、函数和迭代的使用

### (0)-创建字典（目前没有 Belize 和 New Zealand！）
d = {
    'Brazil': 204450649,
    'France': 64395345,
    'Portugal': 10349803,
    'Mexico': 127017224,
    'Uruguay': 3431555,
}

### (1)-使用方法
print('* * * 1-Methods * * *')
print(d)
print(d.keys())
print(d.values())
print('The estimated population of Brazil is: ', d.get("Brazil"))

### (2)-遍历 "d" 的所有元素
### 在每次迭代中，键存储在 "k" 中，值存储在 "v" 中
print('')
print('* * * 2-Running the dictionary * * *')
for k, v in d.items():
    print(k, '->', v)

### (3)-使用内置函数：
### len(): 计算字典中存储的键的数量
### min(): 最小的键值
### max(): 最大的键值
print(' ')
print('* * * 3-Using built-in functions * * *')
print('Total keys: ', len(d))
print('smallest key: ', min(d))
print('largest key: ', max(d))

### (4)-合并两个字典：
print(' ')
print('* * * 4-Combining Dictionaries * * *')
d2 = {
    'Belize': 179014,
    'New Zealand': 2213123,
}
d.update(d2)
print('dictionary updated: ', d)

### (5)-删除所有字典项
print('')
print('* * * 5-Destroying a dictionary * * *')
d.clear()
print(d)
```

**输出：**
```
* * * 1-Methods * * *
{'Brazil': 204450649, 'France': 64395345, 'Uruguay': 3431555, 'Mexico': 127017224, 'Portugal': 10349803}
dict_keys(['Brazil', 'France', 'Uruguay', 'Mexico', 'Portugal'])
dict_values([204450649, 64395345, 3431555, 127017224, 10349803])
The estimated population of Brazil is:  204450649

* * * 2-Running the dictionary * * *
Brazil -> 204450649
France -> 64395345
Uruguay -> 3431555
Mexico -> 127017224
Portugal -> 10349803

* * * 3-Using built-in functions * * *
Total keys:  5
smallest key:  Brazil
largest key:  Uruguay

* * * 4-Combining Dictionaries * * *
dictionary updated:  {'Brazil': 204450649, 'France': 64395345, 'Uruguay': 3431555, 'Mexico': 127017224, 'Portugal': 10349803, 'Belize': 179014, 'New Zealand': 2213123}

* * * 5-Destroying a dictionary * * *
{}
```




# 第四章：文本格式中的字符串与数据库

地球上大部分数字信息都以文本格式存在：博客、网页、电子书、社交网络、维基百科、电子邮件、CSV 文件、JSON 文件等。因此，近年来数字文本的收集、处理、总结和分析成为数据科学最重要的任务之一，这并不令人意外。

以此为背景，本章致力于介绍 Python 语言提供的基本文本处理技术。内容分为三个部分：

*   第一部分 - 字符串处理。介绍处理字符串变量的不同方法和函数。

*   第二部分 - 文本格式数据库的处理。介绍可用于处理以不同格式和编码标准构建的文本数据库的技术。

*   第三部分 - 正则表达式。简要介绍正则表达式，这是一种允许指定模式（即正则表达式）然后用于扫描文本以提取所有“匹配”该模式的段落的技术。该技术在网络爬虫和文本挖掘过程中非常重要。

## 字符串

虽然字符串是 Python 的基本类型之一，但它也可以像元组一样操作。这正是使 Python 在处理文本数据库时具有巨大优势的特性之一。更具体地说，Python 字符串被视为字符序列。例如，在字符串`'Statistics'`中，字符`'E'`占据索引 0，`'s'`占据索引 1，依此类推。可以使用方括号运算符`"[ ]"`单独访问每个字符。

```
[0] [1] [2] [3] [4] [5] [6] [7] [8] [9] [10] 

| S | t | a | t | i | s | t | i | c | s |
```

### 程序 33 - 字符串处理基础技术

注意，这与我们处理列表和元组的方式完全相同。

```python
#P033: basic string processing

word = 'Thou Blood.'

#(1) indexing characters

prim_letter = word[0]#return 'T' ult_letter = word[len(word)-1]#return 'e' tot_letters = len(word)#return 10 print(prim_letter,ult_letter,tot_letters)

print(' ')

#(2) obtaining segments or slices

print(word[0:3])#'Tie''

print(word[4:11])#'Blood''

print(word[:3])#'Tie''

print(word[4:])#'Blood''

print(word[-1])#'e' (last letter)

print(word[-2])#'u' (penultimate letter)

print(' ')

#(3) scrolling the string letter by letter, through a loop

tot_esp = 0

for letter in word:

print(letter)

if letter == ' ' ':

tot_esp = tot_esp + 1

print('"'' + word + '" has ' + str(tot_esp) + ' space(s)')

print(' ')

#(4) "in" operator

tem_a = 'a' in word #'Tie Blood' has the letter 'a'? tem_b = 'b' in word #'Tie Blood' has the letter 'b'? print(tem_a, tem_b);
```

输出 [33]:

```
T and 10
```

```
Tie Blood Tie Blood and

u
```

```
T i e

Blood

"Tie Blood" has 1 space(s)
```

```
True False
```

与元组一样，字符串是“不可变的”，这意味着无法更改现有字符串。最多只能创建一个基于原始字符串的新字符串。请看下面的示例：

| 错误：`bug = 'Otter'bug [0] = 'K'` | 正确：`Animal = Otternew_big = 'K' + bug [1:]print (new_big)` |
| --- | --- |
| `TypeError: 'str' object does not support item assignment` | `[1]Otter` |

### 方法

下表列出了字符串 15 可用的一些最重要的方法。在表示法中，请考虑`"s"`是任何字符串变量。

### 字符串可用的方法

*   `s.lower()`：返回将`"s"`转换为小写的副本；重要提示：此方法与所有其他方法一样，不会更改原始字符串`"s"`，因为每个字符串都是不可变的！

*   `s.upper()`：返回将`"s"`转换为大写的副本；

*   `s.find(sub, start, end)`：检查`"sub"`是否出现在字符串`"s"`中或特定片段内（如果已定义`"start"`和`"end"`）。如果是，则返回第一次出现的索引。否则，返回-1；

*   `s.rfind(sub, start, end)`：与`find()`方法相同，但向后检查；

*   `s.endswith(suffix, start, end)`：检查`"s"`或`"s"`的已定义部分（如果指定了可选参数`"start"`和`"end"`）是否以`"suffix."`指定的子字符串结尾。返回`True`或`False`；

*   `s.replace(sub_ant, sub_nova, max)`：返回`"s"`字符串的副本，其中`"sub_ant"`子字符串的出现被`"sub_nova."`替换。参数`"max"`可用于确定要进行的最大更改次数。

*   `s.count(sub, start, end)`：计算`"sub"`子字符串在`"s"`部分中出现的次数，该部分由`"start"`和`"end"`标记（如果省略这些参数，则搜索整个字符串）。

*   `s.strip()`：返回`"s"`的副本，不包含左右两侧的空白；

*   `s.lstrip()`：返回`"s"`的副本，不包含左侧的空白；

*   `s.rstrip()`：返回`"s"`的副本，不包含左右两侧的空白；

*   `s.split(d, max)`：根据分隔符`"d"`将字符串分割为字符串列表（如果未提供，则使用空格）。参数`"max"`可用于确定列表中的最大元素数量。

*   `s.translate(table, deletechars)`：此方法用于根据`maketrans()`方法定义的翻译表（`"table"`参数）翻译字符串（这两个方法协同工作）。它的使用有点复杂，在本书中，我们只使用其基本形式，其中`"deletechars"`参数用于从字符串中删除字符。

### 程序 34 - 字符串可用的方法

关于下面程序的说明：没有返回字符串长度的方法！要获取此值，需要使用旧的、良好的预定义函数`len()`。

```python
#P034: string methods

p1 = 'Iguana lizard.'

p1_maius = p1.upper() p1_minusc = p1.lower()

num_letters_p1 = len(p1) num_letters_a = p1.count('a')

front_endswith = p1.endswith('rto', 4, 7) front_find = p1.find('a')

front_rfind = p1.rfind('a')

p1_exchange = p1.replace('a', 'o') p1_split = p1.split()

p2 = 'Otter';

test_strip = p2.strip();

p3 = 'hey, look at that... a otter!'

sem_punctuation = p3.translate(p3.maketrans('', '', ",", .!")) #remove: , . !

print("p1.upper()= " + p1_maiusc) print("p1.lower()= " + p1_minusc) print("len(p1)= " + str(num_letters_p1)) print("p1.count('a')= " + str(num_letters_a)) print("p1.endswith('rto',4,7)= ", front_endswith) print("p1.find('a')= ", front_find) print("p1.rfind('a')= ", front_rfind) print("p1.replace('a','o')= " + p1_troca) print("p1.split()= ", p1_split) print("p2.strip()= *" + teste_strip + "*") print("frase com punctuation= " + p3) print("phrase without punctuation= " + without_point)
```

输出[34]:

```
p1.upper() = LIZARD IGUANA p1.lower() = lizard Iguana len(p1) = 12 p1.count('a') = 2 p1.endswith('rto', 4, 7) = True p1.find('a') = 1 p1.rfind('a') = 3 p1.replace('a', 'o') = LIZARD Iguana p1.split() = ['LIZARD', 'Sanderling'] p2.strip() = * Capivara *
```




带标点的短语 = 嘿，看那只水獭！

不带标点的短语 = 嘿看那只水獭。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 字符串比较

![image](img/chapter_title_below.png)

比较运算符（`==`、`!=`、`<`、`<=`、`>`、`>=`）可以用于字符串。但是，必须遵守以下规则：

*   两个字符串只有在存储相同的单词、书写完全一致（包括大小写字母）时才相等。

*   编程语言在进行字符串比较时，其“行为”方式与人类不同！对于编程语言，大写字母排在小写字母之前。这是因为字符串之间的比较是基于内部字符代码的，而大写字母的代码值比小写字母小。因此，在比较两个字符串之前，我们通常需要使用 `lower()`（或 `upper()`）方法。

*   类似地，带重音的字符比小写字母的代码值大，而数字比任何字母的代码值都小。如果你想了解更多关于这个主题的信息，请在互联网上搜索“完整 ASCII 表”和“Unicode UTF-8 表”。

程序 35 - 字符串比较

#

![image](img/scene_break.png)

P035：字符串比较

```python
p1 = 'bird'

p2 = 'SANDERLING'

p3 = '123'.

print(p1 == 'bird')# True

print(p1 === 'Pause')# False

print(p1 == p2)# False print(p1.lower() == p2.lower())# True print(p3 < p1)# True

p1 = 'aaa'

p2 = 'aaa'

p3 = 'AAA'.

print(p1 == p2)# False

print(p2 < p1)# True

print(p2 < p3)# False
```

输出[35]：True

False False True False True False True False

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### 字符串模块

![image](img/chapter_title_below.png)

`string` 模块是标准库中的一个旧模块，它提供了一系列用于处理字符串的常量。

程序 36 - 字符串模块的一些常量

#

![image](img/scene_break.png)

P036：字符串模块

```python
import string

print(string.ascii_lowercase)# abcdefghijklmnopqrstuvwxyz print(string.ascii_uppercase)# ABCDEFGHIJKLMNOPQRSTUVWXYZ print(string.ascii_letters)# abcdefghijklmnopqrstuvwxyzABCDEFGHIJK# LMNOPQRSTUVWXYZ

print(string.digits) #0123456789

print(string. punctuation) #!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
```

输出[36]：abcdefghijklmnopqrstuvwxyz

ABCDEFGHIJKLMNOPQRSTUVWXYZ

abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ

0123456789

!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：文件句柄

![image](img/chapter_title_below.png)

从现在开始，我们将开始处理文本格式的数据库。为此，我们需要使用 `open()` 函数，该函数允许打开文本文件以进行读取和写入（写入）文件。但是，打开文件意味着什么？这个问题无疑相当重要！因此，你值得一个详细的答案。

作为数据科学家，我们知道处理文件将是我们主要的日常工作之一。每当一个 Python 程序需要访问一个文件——无论是将其完全导入内存还是按顺序（逐行）处理它——首先都需要使用 `open()` 函数来命令其打开。

在内部（在计算机内部发生的那些“神秘”过程中），`open()` 函数在 Python 和计算机操作系统（Windows、Mac、Linux）之间建立了一种“对话”。更准确地说：打开文件意味着请求操作系统在硬盘驱动器、闪存驱动器、SD 卡或存储该文件的设备上找到文件的位置地址。

当操作系统找到文件地址后，它会向 Python 程序返回一个称为文件句柄的东西。文件句柄与文件的内容不同，也就是说，它不包含实际的数据。实际上，它是一种允许你“处理”文件中数据的工具。

在接下来的课程中，我们将向你展示如何使用 Python 及其标准库提供的“基本模式”来处理文本文件。但首先，非常重要的是要明确，有一些库提供了更实用的方法来处理文本数据库，特别是 CSV 格式的结构化文件。`pandas` 库的一个示例将在下一册《Python 数据科学》的开头部分介绍。

无论如何，我们认为你首先了解并学习如何使用 Python 处理文件的标准方式很重要，原因有二：

(i) 基于文件句柄的技术通常是执行文件顺序访问最有效的替代方案，这种过程一次只将一行加载到内存中。在许多实际应用中，要处理的数据库非常大，无法放入内存，顺序访问最终甚至成为唯一可能的访问方法；

(ii) 文件句柄简单，适合处理按列分隔的文件。虽然这种格式今天不太流行，但在一些应用中仍然使用（例如，许多国家采用它来存储人口普查数据）。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：处理列分隔文件

![image](img/chapter_title_below.png)

程序 37 - 读取按列分隔的文件 - 固定大小

下面展示的文件 "ARQ_COLUNAS.txt" 存储了两个变量的信息："n1"，一个数值变量，从第 1 列开始，固定大小为 4 列；以及 "c1"，一个字符类型变量，从第 5 列开始，固定大小为 5 列。

1001 aaaaaa

1002 bbbbb

1003 ccccc

1004 ddddd

1005 eeeeeee

假设此文件存储在 "C:\CursoPython" 文件夹中（从现在开始，我们将在所有示例中使用此假设——如果你使用其他文件夹，请更改代码）。接下来，展示一个程序，该程序打开文件，逐行读取（顺序访问）并捕获这两个变量。

#

![image](img/scene_break.png)

P037：读取按列分隔的文件

```python
nameArq = 'C: /PythonCourse/ARQ_COLUMNS.txt'

f = open(nameArq)

is line in f:

n1 = line[: 4] c1 = line[4: ] print(n1, c1)
```

输出[37]：

1001 yyyyyy

1002 bbbbb

1003 ccccccc

1004 ddddddd

1005 eeeeeee

以下是程序工作原理的解释。首先，使用 `open()` 函数打开文件，其路径存储在字符串变量 `nameArq` 中。变量 `f` 获取 `open()` 函数返回的结果，它并不存储文件本身。相反，它存储操作系统返回的文件句柄，该句柄代表指向实际文件的某种“指针”（指向文件地址）。因此，如果你打印 `f`，你不会在屏幕上看到文件内容，而是会看到描述文件句柄的“奇怪文本”。

命令 `for line in f:` 允许从第一行到最后一行扫描 `f` 指向的文件。换句话说，此命令实现了对文件的顺序访问。在这种技术中，文件不会被导入内存。相反，每次迭代时，只有一行被加载到内存中，其内容被复制到 `line` 变量中。




在每次迭代中，命令 `n1 = line[:4]` 会将 `line` 的前 4 个字符组成的子字符串存储到变量 `n1` 中。请记住，字符串的第一个字符索引总是 0——因此该命令捕获的是索引为 0、1、2 和 3 的字符。类似地，`c1 = line[4:]` 会将从索引 4 开始直到 `line` 最后一个字符的子字符串复制到 `c1` 中。

运行示例时，你可能已经注意到 `print(n1, c1)` 产生的每个结果之间都打印了一个空行。这是因为从文件中读取的一行的最后一个字符实际上是 `"\n"` 字符（它对我们不可见，但确实存在于文件中！）。为了避免打印 `"\n"`（这个产生空行的家伙），只需在程序中进行如下修改：

```
c1 = line[4:9]
```

这样，`c1` 将接收变量 `line` 中第四个到第八个字符之间的子字符串（别忘了切片总是从第一个索引到最后一个索引减一）。

另一个需要提及的重要事项是，在顺序访问中，我们只能在文件中“向前移动”。一旦到达某一行，就无法返回到上一行，除非你关闭并重新打开文件，然后执行另一个命令来扫描文件到所需的行。

### 程序 38 - 按列读取独立文件 - 可变长度

现在考虑文件 `PRODUTOS.txt`，其中包含一些产品的代码和名称。虽然它是一个按列分隔的文件，但它与上一小节中显示的文件不同，因为它的每一行长度是可变的（每个产品的名称长度不同）。

```
1001Lite
1002Biscuit
1003Caffé
1004Rates
1005Tea
```

为了正确处理该文件，关键是使用 `len()` 函数，该函数返回字符串的长度（注意，因为这个大小包括了烦人的 `"\n"`，因为我们处理的是文件行）。

#

![image](img/scene_break.png)

P038：按列读取文件 - 可变长度

```
nameArq = 'C:/CursoPython/PRODUTOS.txt'
f = open(nameArq)
is line in f:
    code = line[: 4]
    name = line[4: len(line) - 1]
    print(code, name)
```

输出[40]：

```
1001 Milk
1002 Biscuit
1003 Coffee
1004 Toast
1005 Tea
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：将整个文件导入字符串

![image](img/chapter_title_below.png)

如果你处理的文件不是很大，可以使用文件句柄对象提供的 `read()` 方法将其完全导入内存（是的，是的，文件句柄是一个 Python 对象！）。当以这种方式读取文件时，其所有字符（包括所有无耻的 `"\n"`！字符）都存储在一个“字符串”中，如下例所示。显然，对于非常大的文件，无法执行此过程。

### 程序 39 - 将整个文件读入字符串

#

![image](img/scene_break.png)

P039：将整个文件导入字符串

```
nameArq = 'C: /CoursePython/PRODUCTS.txt'
f = open(nameArq)
content = f.read()
print(content)
```

输出[39]：

```
1001 Lite
1002 Cookie
1003 Coffee
1004 Rates
1005 Tea
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：处理 CSV 文件

![image](img/chapter_title_below.png)

我们也可以使用标准 Python 读取 CSV 文件（逗号分隔值）和其他基于分隔符的文件类型，正如我们将在以下示例中看到的。

### 程序 40 - 读取 CSV 文件 - 基本过程

`CEPS.csv` 文件存储了东南地区各州使用的 CEP 范围信息。第一个值对应初始 CEP，第二个对应最终 CEP，最后一个对应 UF 名称。文件的第一行包含标题，即变量的描述。

```
zip_ini, zip_ep ,uf_name
20000000.28999999, Colorado
29000000,29999999, California
30000000,39999999, New York
01000000,19999999, New Jersey
```

为了正确分隔变量来读取这个 CSV 文件，我们可以使用 `split()` 方法，该方法自动适用于任何字符串类型的变量。此方法通过简单地将分隔符字符作为参数传递来将字符串分解为单词列表。以下代码给出了一个示例，该代码打开 `CEPS.csv` 文件进行顺序访问，“跳过”标题行，并打印每个 FU 的初始和最终邮政编码。

#

![image](img/scene_break.png)

P040：按分隔符读取文件

```
nameArq = 'C:/CursoPython/CEPS.csv'
f = open(nameeArq)
aux = 0# 辅助变量以允许忽略标题
is line in f:
    if (aux > 0): #忽略标题行
        line = line[: len(line) - 1]# 移除极其烦人的 "\n"
        lstWords = line.split(",") cep_ini = lstWords[0] cep_fim = lstWords[1]
        uf = lstWords[2]
        print(uf + " -> CEPS from " + cep_ini + " a " + cep_fim) aux = aux + 1
```

输出[40]：

```
Colorado - > CEPS from 20000000 to 28999999
California - > CEPS from 29000000 to 29999999
New York - > CEPS from New York to 39999999
New jersey - > CEPS from 01000000 to 19999999
```

### 程序 41 - 类型转换

下面介绍的文件 `EMPLOYEES.csv` 包含了一家假想公司员工的姓名、年龄和工资。

```
Jane;55;2500.00
Gregory;32;1200.50
Rakesh;48;4999.99
Mia;29;1900.00
Pete;50;2900.00
```

假设公司希望向所有 50 岁及以上的员工发放相当于工资 15%的奖金。为了创建一个程序来识别这些员工并确定应支付给每个人的奖金金额，不仅需要读取文件的每一行，将信息分隔为三个不同的变量：“name”、“age”和“salary”。

还需要指定变量 `age` 是 `int` 类型（因为我们需要进行涉及年龄的比较），而 `salary` 是 `float` 类型（因为我们需要基于工资值进行计算）。正如我们在第二章中看到的，Python 语言提供了用于类型转换的预定义函数，可用于此类情况：

*   `int(x)`：将 `x` 转换为 `int`，其中 `x` 可以是字符串或 `float`；
*   `float(x)`：将 `x` 转换为 `float`，其中 `x` 可以是字符串或 `int`。
*   `str(x)`：将 `x` 转换为字符串，其中 `x` 可以是 `int` 或 `float`。

以下代码解决了提出的问题。请仔细分析：

#

![image](img/scene_break.png)

P041：CSV 文件读取和类型转换

```
nameArq = 'C:/CursoPython/EMPLOYEES.csv'
f = open(nameArq)
is line in f:
    line = line[: len(line) - 1]# 移除 "/n"
    烦恼
    lstAux = line.split(";") name = lstAux[0]
    age = int(lstAux[1]) salary = float(lstAux[2]) if (age > 49):
        premium = salary * 0.15
        print(name + " -> won a prize of $ " + str(prize))
```

输出[41]：

```
Jane - > won a prize of $ 375.0 Pete - > won a prize of $ 435.0
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：记录文件

![image](img/chapter_title_below.png)

要保存文件，必须使用 `"w"` 模式作为 `open()` 函数的第二个参数来打开它。记录完成后，必须使用 `close()` 函数关闭文件。

### 程序 42 - 文本文件的记录

#

![image](img/scene_break.png)

P042 - 保存文本文件

```
fout = open('C: / Python_Course / fragile_touch.txt', 'w') msg1 = "The smile \ n"
msg2 = "Do \ n"
msg3 = "Puppy"
msg4 = "Okay"
msg5 = "In the ass ... \ n"
fout write("Touch Fragile (Walter Franco) \ n") fout.write("=========================")
fout write("\ n")
fout write(msg1 + msg2 + msg3 + msg4 + msg5) fout.close()
```



执行后，程序将在文件夹 `C:\PythonCourse` 中生成一个名为 `toque_fragil.txt` 的六行文件。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：了解 Unicode 标准

![image](img/chapter_title_below.png)

### 什么是 Unicode？

Unicode 是一个全球采用的标准，它使得地球上所有书面语言的所有字符都能在计算机上表示。Unicode 的使命在 Unicode 联盟网站（负责其管理的实体）上得到了清晰的阐述：

> Unicode 为每个字符提供一个唯一的编号，
> 无论平台，
> 无论程序，
> 无论语言。

Unicode 标准不仅代表了西方人熟悉的语言（如英语、西班牙语、法语和葡萄牙语）所使用的字母，还代表了任何其他语言（如俄语、日语、中文、希伯来语等）中使用的字母和符号。此外，它还包括标点符号、技术符号以及其他可在书面文本中使用的字符。

### Unicode 是如何工作的？

在 Unicode 中，世界上使用的每种字母表中的每个不同字母或符号都被映射到一个不同的码位。码位是 U 格式 + 十六进制数字的代码。下面的示例展示了组成单词 "BRAZIL"（大写字母）的字母的代码。

- B - U+0042
- R - U+0052
- A - U+0041
- S - U+0053
- I - U+0049
- L - U+004C

需要特别指出的是，大写字母与小写字母具有不同的码位。例如，字母 "A" 的码位是 U+0041，而字母 "a" 的码位是 U+0061。"Ç" 的码位是 U+00C7，而 "ç" 的码位是 U+00E7（以此类推）。另一个重要的观察是，前 127 个码位（直到 U+007F）与旧 ASCII 表中使用的代码兼容，ASCII 表是第一个为标准化字符编码而创建的表。

这 127 个码位基本上代表了与最常见数字、无重音的大写和小写字母以及标点符号相关的代码。

Windows 字符映射表（`charmap`）应用程序可用于查询 Unicode 表。要访问它，只需转到命令提示符并输入 `charmap`。在图 14 中，字符映射表显示了与大写字母 Á（带尖音符的 "A"）关联的码位。

### 编码

根据目前的介绍，我们可以理解 Unicode 不过是一个巨大的表格，它将世界上所有字母表中的每个不同字母或符号与一个唯一的数字（码位）相关联。但是，这些码位如何存储在文本文件或计算机内存中呢？这就是编码的用武之地。

编码是一种在计算机内存中存储构成字符串的字符码位的方案。有多种编码：UTF-8、ISO-8859-1（称为 Latin-1）、UCS-2、ANSI（或 Windows-1252）等。

每种编码使用不同的技术来处理 Unicode 代码。例如，UTF-8 编码能够表示任何 Unicode 字符。为了实现这一点，它使用了一种技术，其中可以使用 1 到 6 个字节来表示每个字符。

也就是说，UTF-8 不使用固定大小的表示。码位从 0 到 127 使用 1 个字节存储。然而，其他的可以在内存中以 2 到 6 个字节的大小存储。UTF-8 是完整的（存储任何 Unicode 字符），并且使用了一种可以被认为是“复杂”的存储技术。

其他编码，如 ISO-8859-1 和 ANSI，不如 UTF-8 完整，它们倾向于只处理 Unicode 表的一个子集（例如，仅西语字符）。另一方面，它们可以使用更简单的存储技术，此外，还可以用更少的字节数来表示字符串。

但是，为什么数据科学家了解 Unicode 是什么、什么编码（UTF-8 标准、Latin-1 标准、ANSI 标准等）如此重要呢？这是因为在许多实际情况下，有必要警告 Python（实际上是任何编程语言）文件的编码，以便能够打开它。

更详细的说明——如果文件只包含常规字符，例如码位从 0 到 127，即无重音字母、数字、最常见的标点符号、制表符、空格、"\n" 等，那么它的编码无关紧要；所有编码都使用相同的内部方案来存储它们。

但是，如果文件包含一些特殊字符，即使是一个无害的软音符或一个带重音的字母 "a"，如果你不输入正确的编码，Python 将无法处理它。这是因为不同的编码使用不同的技术来存储特殊字符。你将在“文本文件：UTF-8 与 ANSI”课程中详细看到这一点！

## 文本文件：'csv' 模块

在“处理 CSV 文件”课程中，我们展示了可以使用 `open()` 函数结合 `split()` 字符串方法来访问 CSV 文件。然而，标准库提供了 `csv` 模块，它具有将 CSV 文件的行与列表和字典相关联的有趣能力。

#### 程序 43 - 列表模式下的 'csv' 模块

`csv` 模块的使用将通过使用文件 `PAISES.csv` 的示例来演示。该文件存储了一个包含 10 个观测值和 5 个变量的小型数据库：国家缩写、国家名称、大洲（'A'=美洲 或 'E'=欧洲）、领土面积（平方公里）和人口规模。

```
abbreviation;name;continent;extension;population
BRA;Brazil;A;8515767;204450649
CUB;Cuba;A;109890;11389562
FRA;France;E;549190;64395345
HUN;Hungary;E;93030;9855023
ITA;Italy;E;301340;59797685
MEX;Mexico;A;1964380;127017224
NOR;Norway;E;323780;5210967
PER;Peru;A;1285220;31376670
PRT;Portugal;E;92090;10349803
URY;Uruguay;A;176220;3431555
```

![image](img/scene_break.png)

**P043：在列表模式下使用 "csv" 模块**

```python
import csv

with open('C:/CursoPython/paises.csv', 'rt') as f:
    meu_csv = csv.reader(f, delimiter = ';')

for line in my_csv:
    print(line)
```

输出[43]：
```
['acronym', 'name', 'continent', 'extension', 'population']
['BRA', 'Brazil', 'A', '8515767', '204450649']
['CUB', 'Cuba', 'A', '109890', '11389562']
['FRA', 'France', 'E', '549190', '64395345']
['HUN', 'Hungary', 'E', '93030', '9855023']
['ITA', 'Italy', 'E', '301340', '59797685']
['MEX', 'Mexico', 'A', '1964380', '127017224']
['NOR', 'Norway', 'E', '323780', '5210967']
['PER', 'Peru', 'A', '1285220', '31376670']
['PRT', 'Portugal', 'E', '92090', '10349803']
['URY', 'Uruguay', 'A', '176220', '3431555']
```

该程序只有 5 行，解释如下：

- `import csv`：导入 `csv` 模块。
- `with open ('C: /PythonCourse/paises.csv', 'rt') as f:`：打开文件进行读取（'rt' 参数），并将其与文件句柄 `f` 关联。
- `my_csv = csv.reader (f, delimiter = ';')`：创建 `my_csv` 对象，类型为 `csv.reader`。这种类型的对象理解什么是 CSV 文件，并允许对其行进行迭代。注意传递了两个参数：文件句柄（`f`）和分隔符（`;`）。
- `for line in my_csv: print (line)`：从第一行到最后一行，顺序扫描整个 CSV 文件。

#### 程序 44 - 选择感兴趣的变量

使用 `csv` 包，文件的每一行都作为列表而不是字符串加载。这大大简化了文件的处理，因为每个变量都与一个特定的索引相关联。在我们的示例中，`acronym` 代表索引 0，`name` 代表索引 1，依此类推，如下所示的程序所示，该程序仅打印每个国家的缩写和人口，并且不打印标题行。

![image](img/scene_break.png)

**P044：读取 CSV 并仅打印 2 个变量**

```python
import csv

with open('C:/CursoPython/paises.csv', 'rt') as f:
    meu_csv = csv.reader(f, delimiter = ';')

i = 0;

for line in my_csv:
```



if i > 0: #忽略表头

print(line[0] + ' -> population = ' + line[4]) i = i + 1

Output[44]:

BRA - > population = 204450649 CUB - > population = 11389562 FRA - > population = 64395345 HUN - > population = 9855023 ITA - > population = 59797685 MEX - > population = 127017224 NOR - > population = 5210967 PER - > population = 31376670 PRT - > population = 10349803 URY - > population = 3431555

### 程序 45 - 字典模式下的 `csv` 模块

使用 `DictReader()` 方法，你可以将 CSV 文件的每一行构建成一个字典，而不是列表。使用此模块：

(i) 表头行会被自动解析并导入；

(ii) 每个变量可以通过其名称而非位置来引用。

#

![image](img/scene_break.png)

#### P045：将 CSV 文件读取为字典

```python
import csv

with open('C:/CursoPython/paises.csv', 'rt') as f:
    meu_csv = csv.DictReader(f, delimiter = ';')
    for linha in meu_csv:
        print(line["acronym"] + ' -> population = ' + line["population"])
```

Output[45]:

BRA - > population = 204450649 CUB - > population = 11389562 FRA - > population = 64395345 HUN - > population = 9855023 ITA - > population = 59797685 MEX - > population = 127017224 NOR - > population = 5210967 PER - > population = 31376670 PRT - > population = 10349803 URY - > population = 3431555

#### `csv` 模块

*   `csv` 模块为解析 CSV 文件提供了许多其他高级功能（例如，方言、格式化参数等）。然而，由于我们的书是入门级的，我们更倾向于只展示“蛋糕配方”。

*   此外，值得一提的是，在后面的章节中，我们将展示如何使用 `NumPy` 和 `pandas` 库将 CSV 文件直接导入到内存中的向量、矩阵和 DataFrame。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：UTF-8 与 ANSI

![image](img/chapter_title_below.png)

正如在“文本文件：csv 模块”一课中介绍的那样，编码常常让使用 Python、R 和其他语言编写脚本的非信息学人员头疼不已。请记住，编码由用于存储字符代码的方案组成。不同的编码，如 UTF-8 和 ANSI，使用不同的存储技术，因此，在 Python 程序中处理文本文件时，识别其编码非常重要，以避免程序处理过程中出现错误。

### 程序 46 - UTF-8 编码的文件（错误打开方式）

假设下面列出的文件 "ARTICLES.csv" 是以 UTF-8 编码保存的。请注意，它表面上与其他任何文件没有区别：

player,goals

Helium,20

Andrey,15

John, 12

Antonio,11

然而，如果你尝试使用 `open()` 命令打开此文件而未指定 UTF-8 编码，可能会发生错误，或者更糟的是，你的程序可能会产生“疯狂”的结果，如下例所示：

#

![image](img/scene_break.png)

#### P046：以 utf-8 编码打开文件时的问题

```python
import csv

with open('C: /PythonCourse / SHARES.csv', 'rt') as f:
    my_csv = csv.reader(f, delimiter = ',')
    for line in my_csv:
        print(line[0] + '->' + line[1])
```

Output[46]:

ï "¿player -> goals Helium -> 20

Andrey - > 15

John - > 12

Antonio - > 11

请注意，名称中的重音字符没有正确打印，并且在单词 "player" 之前出现了一些奇怪的符号。幸运的是，修复问题很简单：应在 `open()` 命令中使用 `encoding` 参数来指示文件是以 "utf-8" 格式编码的。

### 程序 47 - UTF-8 编码的文件（正确打开方式）

#

![image](img/scene_break.png)

#### P047：以 utf-8 编码打开文件的正确方式

```python
import csv

with open('C: /PythonCourse/TARKS.csv', 'rt', encoding = "utf-8") as f:
    my_csv = csv.reader(f, delimiter = ',')
    for line in my_csv:
        print(line[0] + '->' + line[1])
```

Output[47]:

player - > helium goals - > 20

Andrey - > 15

John - > 12

Antonio - > 11

但你可能想知道：我如何知道文本文件的编码方式？一个简单的检查方法如下：用记事本打开文件，然后选择“另存为”选项。在打开的窗口中，如果显示 "UTF-8"，则需要使用参数 `encoding="utf-8"`；如果显示 "ANSI"，则不需要。检查后，只需单击“取消”按钮。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 文本文件：处理 JSON 文件

![image](img/chapter_title_below.png)

JSON（JavaScript 对象表示法）是一种以文本格式存储和传输信息的模板。虽然非常简单，但由于其能够以比其最大竞争对手 XML 模型更紧凑的方式结构化信息，从而加快了信息的解析（处理和解释）速度，因此被 Web 应用程序广泛使用。这解释了为什么 JSON 被 Google 和 Yahoo 等公司采用，这些公司的应用程序需要传输大量数据。

### 语法

JSON 用于表示信息的想法非常简单：对于每个表示的值，都分配一个描述其含义的名称（或标签）。这种语法源自 JavaScript 语言表示信息的方式。例如，要表示年份 2019，使用以下语法：

"year": 2019

你可能已经注意到，这种语法与上一章讨论的 ED 字典所使用的语法非常相似：我们有一个映射到值的键。一个 name:value 对应该用双引号括起来的名称表示，后跟冒号，然后是值。值只能有三种基本类型：数字（整数或实数）、布尔值（true 或 false，小写）和字符串。还有一个 null 值来表示缺失信息。

以下是一些用 JSON 表示的信息示例。请注意，字符串类型的值必须用引号括起来（就像在字典中一样！）

"first name": "Jane": "Last name": "Austen": "Age": 41

"9.9 "approved": true

从基本类型出发，可以构建复杂类型：数组和对象。数组用方括号括起来，元素用逗号分隔。下面是一个字符串数组的示例：

("RJ","SP","MG","ES")

现在是一个整数数组（实际上是 3 阶单位矩阵）的 JSON 表示示例。

[[1,0,0],

[0,1,0],

[0,0,1]]

对象在花括号之间指定，可以由多个 name:value 对、数组以及其他对象组成。这样，一个 JSON 对象几乎可以表示任何类型的信息！下面的示例展示了如何使用 JSON 表示电影数据。

{

"title": "JSON x CSV."

"summary": "the duel between two formats to represent information", "year": 2019,

"gender." ["adventure", "action", "fiction"]

}

你可以一次表示多个对象或记录，只需使用数组。在下面的示例中，展示了用 JSON 表示两部电影的方式：

[

{

"title": "JSON x CSV."

"summary": "the duel between two formats to represent information", "year": 2019,

"gender." ["adventure", "action", "fiction"]

},

{

"title": "JSON James."

"summary": "the story of a legend of the Old West", "year": 2018,

"gender." ["western"]

}

]

### 程序 48 - 导入 JSON 文件

在下面的程序中，我们将使用 `json` 模块（另一个标准库模块）来处理 `cinema.json` 文件。假设文件内容与我们刚刚展示的示例完全相同，包含电影 "JSON x CSV" 和 "JSON James" 的信息。

#

![image](img/scene_break.png)

#### P048：导入 JSON 文件

```python
import json

#(1) - 将 JSON 文件导入内存
nameArq = 'C: /CoursePython/cinema.json'

with open(nameArq) as f:
```




movies = json.load(f)

#(2) - 按顺序处理每部电影

print('')

print('变量 films 的类型:', type(films))
print('电影总数 =', len(films))

for film in movies:

    print('')
    print('变量 film 的类型:', type(film))
    print('标题:', film['title'])
    print('摘要:', film['abstract'])
    print('年份:', movie['year'])
    print('类型:', film['genre'])

输出[48]:

————————————————————

![image](img/scene_break.png)

变量 "films" 的类型: < class 'list' > 电影总数 = 2

————————————————————

![image](img/scene_break.png)

变量 "film" 的类型: < class 'dict' > 标题: JSON x CSV
摘要: 两种信息表示格式的对决 年份: 2019
类型: ['adventure', 'action', 'fiction']

————————————————————

![image](img/scene_break.png)

变量 "film" 的类型: < class 'dict' > 标题: JSON James
摘要: 西部传奇的故事 年份: 2018
类型: ['western']

该程序分为两部分：

*   在第一部分中，我们得到了读取 JSON 文件的“蛋糕配方”：我们使用 `load()` 方法，调用时会将整个文件加载到内存中，并将其结构化为一个字典列表。看看这有多有趣：文件 "cinema.json"（包含两部电影的文件）被完全导入到一个列表中，其中每个元素（电影）都是一个字典。该字典有 4 个键："title"（字符串）、"abstract"（字符串）、"year"（整数）和 "generous"（列表）。这展示了 JSON（和 Python）格式以非常自然的方式表示复杂信息的灵活性。

*   在第二部分中，我们使用它们来遍历我们的电影列表。每次迭代，都会检索一部电影，并可以使用索引字典的常规语法（在字典课程中展示）来显示其属性。

*   一个重要的注释：默认情况下，'json' 模块假定文件具有 ANSI 编码。

### 程序 49 - 写入 JSON 文件

以下是一个使用 `dump()` 方法将字典列表的内容写入 JSON 文件的程序。

#

![image](img/scene_break.png)

P049: 写入 JSON 文件

```python
import json

#(1) - 创建字典列表

movies = []

movies.append({
    "title": "Noel, Poet of the Village.",
    "summary": "The film tells the story of composer Noel Rosa",
    "year": 2006,
    "gender": ['Biography', 'Musical']
})

movies.append({
    'title': 'Edukators',
    "summary": "In a creative way, two young people fight against the system",
    "year": 2004,
    "gender": ['Action', 'Drama', 'Thriller']
})

movies.append({
    "Title": "A Chinese Story.",
    "summary": "grumpy Argentinian decides to help desperate Chinese",
    "year": 2011,
    "gender": ['Comedy', 'Drama']
})

#(2) - 将数据导出到文件

nameArq = 'C:/PythonCourse/tres_movies.json'

with open(filename, 'w') as f_exit:
    json.dump(movies, f_exit, ensure_ascii=False)

print('Successfully saved file ...')
```

输出[49]:

文件成功记录...

### 最终评论

在本课中，我们只讨论了该主题的“豆子配米饭”（基础知识）。一些重要但稍微“密集”的 JSON 主题被省略了，例如序列化和反序列化。最后，总结一下 JSON 格式的主要特点：

*   用于以文本格式表示信息；
*   它具有自描述性（即，只需“扫一眼” JSON 文件就能理解其含义）；
*   它能够以简单自然的方式表示复杂信息。一些例子：复合对象（对象中的对象）、层次关系、数组、缺失数据等。这类信息很难用表格格式表示；
*   它是数据表示的事实标准：已在 RFC 4627 中正式化。
*   它独立于编程语言。JSON 表示的数据可以通过任何编程语言访问，通过特定的库（在 Python 的情况下，我们使用标准库的 'json' 模块）。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 正则表达式

![image](img/chapter_title_below.png)

正则表达式（regexp）可以定义为指定要在文本中搜索的特定模式的规则。不仅是 Python，几乎所有现代编程语言，以及大多数文本编辑器，都向其用户提供此工具。

尽管正则表达式非常强大，但它们有点复杂。说它们几乎是一种编程语言并不夸张（虽然还没到那种程度）。毫无疑问，一个人需要一些时间才能掌握它，并在阅读和编写正则表达式方面变得流利！

但值得学习，因为它是在文本挖掘、网络爬虫和其他与文本文档分析相关的数据科学任务中广泛使用的技术。有整本书都在讨论正则表达式，在本课中，我们将只介绍该主题的“一小部分”，以便您至少能“走出困境”。

在我们开始之前，有一点很清楚：需要将 're' 模块导入到您的程序中，以便您可以使用正则表达式。也就是说，您必须在程序中放入以下命令：

```python
import re
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### search() 函数

![image](img/chapter_title_below.png)

're' 模块有相当多的函数 23，其中 `search()` 是最著名的。顾名思义，它在文本中搜索一个模式，如果找到则返回 `True`（否则返回 `False`）。

#### 程序 50 - 正则表达式 - search() 函数

考虑文本文件 "dez_filmes.txt"，顾名思义，它存储了关于十部不同电影的信息：

Run, Lola, Run (1998) | Action, Adventure, Thriller Educators (2004) | Action, Drama, Thriller
The Belier Family (2014) | Comedy, Drama The Son of the Bride
Hair (1979) | Drama, War, Musical Jane Eyre (1943) | Drama, Romance
La La Land | Comedy, Musical, Romance
Nise: The Heart of Madness (2015) | Biography, History The Bridges of Madison | Drama, Romance
Noel - Poet of the Village | Biography, Music

您会发现这个文件有点乱。它不完全是 CSV，更不是 JSON，也不是按列分隔的。但在某种程度上，它有一些模式。首先，请注意每一行都指代一部不同的电影。其中一些电影有标题、括号中的制作年份，然后是分隔符 "|"，后面跟着类型列表。其他电影只有标题、分隔符 "|" 和类型。还有一部电影没有年份和类型信息（"The Son of the Bride"）。

在下面的示例中，展示了一个程序，它打开文件 "dez_filmes.txt" 并将其所有内容放入一个名为 "content" 的字符串变量中。然后，这个字符串被“拆分”成一个列表（文件的每一行成为列表的一个元素）。最后，对列表进行循环，并使用 `search()` 来识别并打印仅包含单词 'Musical' 的行。

#

![image](img/scene_break.png)

P050 正则表达式基础

```python
import re

#(1) - 将整个文件导入到一个字符串中，然后将其转换为列表
#（文件的每一行成为列表的一个元素）

nameArq = 'C:/PythonCourse/dez_filmes.txt'

f = open(nameArq)
content = f.read()
lst_films = content.split("\n")

#(2) - 使用 search() 查找包含单词 "Musical" 的行

for line in lst_films:
    if re.search('Musical', line):
        print(line)
```

输出[50]:

Hair(1979) | Drama, War, Musical
La La Land | Comedy, Musical, Romance Noel - Poet of the Village | Biography, Musical

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |




![image](img/chapter_title_above.png)

### 元字符

![image](img/chapter_title_below.png)

前面的例子远未展示正则表达式的真正威力，因为我们本可以简单地使用字符串类型变量的 `find()` 方法（参见“字符串”课程）来解决同样的问题。事实上，当我们使用正则表达式时，从定义使用元字符的规则那一刻起，它就很酷了。

元字符是具有特定功能的特殊符号，可以组合生成复杂的表达式。它们可以分为四种不同的类型：锚点、代表符、量词和其他。属于每个类别的元字符将在下面依次介绍、解释并举例说明。

#### 锚点型元字符

用途：用于选择行中的特定位置

`^` 标记行的开头。

*   `^A'`：获取以字母"A"（大写）开头的行。

`$` 标记行的结尾。

*   `"Drama$"`：获取以"Drama"结尾的行。

#### 代表符型元字符

用途：用于表示一个或多个字符

`.` 代表任何字符（通配符）

*   `19.3'`：匹配 '1943'、'1983'、'1903'、'19A3'、'19Z3' 等。

*   `"B.la"`：匹配 "Bela"、"Bala"、"Bola" 等。

*   `Com.dia'`：匹配 'Comedy'、'Comedia'、'Comxdia'、'Com1dia' 等。

`[...]` 代表允许的字符列表。

*   `"Dd]rama"`：仅匹配 "drama" 和 "drama"。

*   `201[123]'`：仅匹配 '2011'、'2012'、'2013'。

*   `"<[Bb]>"`：仅匹配 "<B>" 和 <b>。

`[^...]` 代表不允许的字符列表。

*   `^Dd]rama'`：从不匹配 'Drama' 或 'drama'（但你可以匹配 'Trama'，例如）。

#### 量词型元字符

用途：用于指示给定模式允许的重复次数，应指定在元字符的左侧。

`?` 零次或一次重复。

*   `'Eyr?e'`：匹配 'Eye' 和 'Eyre'。

*   `"Ii]phone[45]?` 匹配 'Iphone'、'iphone'、'Iphone4'、'iphone4'、'Iphone5' 和 'iphone5'。

`*` 零次、一次或多次重复。

*   `Dra*ma'`：匹配 'Drma'、'Drama'、'Draama'、'Draaama' 等。

*   `2*0'`：匹配 '0'、'20'、'220'、'2220' 等。

`+` 一次或多次重复。

*   `Dra+ma'`：匹配 'Drama'、'Draama'、'Draaama' 等。

*   `2+0'`：匹配 '20'、'220'、'2220' 等。

`{n,m}` 最少 n 次，最多 m 次重复。

*   `'dr[a]{2,3}ma'`：仅匹配 'draama' 和 'draaama'。

#### 其他元字符

`|` 当我们想要指定备选项（或）时使用。

*   `'2004 | 2014'`：匹配 '2004' 或 '2014'。

*   `'[Dd] rama | [Rr] omance | [Cc] omedy'`：匹配 'Drama'、'drama'、'Romance'、'romance'、'comedy' 或 'comedy'。

`()` 用于对字符或元字符进行分组，允许指定更复杂的正则表达式（分组）。

*   `'A (n | m) (e | a)'`：匹配 'Ana'、'Ane'、'Ama' 和 'Ame'。

`\` 称为“转义”，用于指示用作元字符的特定符号，如 `"|"`、`"."`、`"^,"` `"$,"` 等，应被视为普通字符（转义）。

*   `'\ | Comedy'`：匹配 '| Comedy'。

`\s` 空白字符

*   `'\ sDrama'`：仅匹配 'Drama'（空白字符 + 'Drama'）。

`\S` 除空白字符外的任何字符

`'\ S` 任何非空白字符

*   `Drama'`：从不匹配 'Drama'（空白字符 + 'Drama'），但匹配 "| Drama"，例如。

#### 区间

`[A-Z]` 无重音字母列表（大写）；

`[a-z]` 无重音字母列表（小写）；

`[A-Za-z]` 所有无重音字母的列表，无论大小写；

`[0-9]` 从 0 到 9 的数字。

正则表达式的巨大威力在于能够将所有这些功能组合成一个规则，如下一个程序所示。

#### 程序 51 - 使用元字符和区间的正则表达式

下面的程序展示了几个使用元字符在电影数据库中搜索非常特定模式的正则表达式示例。

#

![image](img/scene_break.png)

P051 使用元字符的正则表达式

```python
import re

#(1) - 将整个文件导入为字符串，然后转换为列表（文件的每一行成为列表的一个元素）

nameArq = 'C: /PythonCourse/dez_filmes.txt'

f = open(nameArq)

content = f.read()

lst_films = content.split("\ n")

#(2 a) - 查找以 "O" + 空格或 "A" + 空格开头的电影

print('')

print('* * * 以 "O" + 空格或 "A" + 空格开头的电影')

for line in lst_films:

if re.search('^ (O | A) \ s', line):

print(line)

#(2 b) - 查找有注册年份的电影

print('n') print('* * * 有注册年份的电影')

for line in lst_films:

if re.search('\ ([0-9] + \)', line):

print(line)

#? (2 c) - 查找包含某些单词，其中 "a" 后面是 "r" 的电影（无论 "a" 和 "r" 之间有多少个字母）

print('n')

print('* * * 包含 "a" 后面是 "r" 的单词的电影')

for line in lst_films:

if re.search('[A-Za-z] * to [A-Za-z] * r', row):

print(line)
```

输出[51]：

————————————————————

![image](img/scene_break.png)

*

![image](img/scene_break.png)

* 以 "O" + 空格或 "A" + 空格开头的电影 The Bélier Family(2014) | Comedy, Drama The Son of the Bride | Comedy, Drama

————————————————————

![image](img/scene_break.png)

*

![image](img/scene_break.png)

* 有注册年份的电影 Run, Lola, Run(1998) | Action, Adventure, Thriller Edukators(2004) | Action, Drama, Thriller The Belier Family(2014) | Comedy, Drama Hair(1979) | Drama, War, Musical Jane Eyre(1943) | Drama, Romance Nise: The Heart of Madness(2015) | Biography, History

————————————————————

![image](img/scene_break.png)

*

![image](img/scene_break.png)

* 包含 "a" 后面是 "r" 的单词的电影

Educators(2004) | Action, Drama, Thriller Hair(1979) | Drama, War, Musical

#### 解释

*   正则表达式 `'^(O|A)\s'` 匹配任何以字母 'O' 或字母 'A' 开头，然后有一个空白字符的行。注意有一部电影以 "As" 开头，但它被排除了（"The Bridges of Madison"），因为我们只想匹配以 "O"+空格 或 "A"+空格 开头的行。

*   正则表达式 `'\([0-9]+\)'` 匹配任何包含左括号（注意需要使用转义符 "\"，因为括号是元字符），然后是一个或多个数字的序列，最后是右括号（同样用 "\" 转义）的行。这样，正则表达式可以提取出有年份信息的电影。

*   最后，复杂的正则表达式 `'[A-Za-z]*a[A-Za-z]*r'` 匹配任何以零个或多个大写或小写字母（`[A-Za-z]*`）开头，然后是小写字母 "a"，接着是零个或多个大写或小写字母（`[A-Za-z]*`），最后是小写字母 "r" 的行！

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### Findall() 函数

![image](img/chapter_title_below.png)

`findall(r,s)` 函数用于提取字符串 `s` 中所有与 `r` 中指定的正则表达式匹配的子字符串。该函数返回一个包含所有已识别子字符串的列表（如果未找到，则返回空列表）。也就是说：这个函数不仅用于在文本中查找模式，还用于提取它们。

#### 程序 52 - Findall() 函数

文本挖掘应用中最广泛使用的方法之一是所谓的词袋模型。在这种方法中，语料库（文档集合）中的每个单词都被转换为一个变量。下面的代码展示了如何使用 `findall()` 函数来识别和提取每部电影标题中出现的所有单词。所有标点符号都将被丢弃，只保留字母。

#

![image](img/scene_break.png)

P052 使用 findall() 的正则表达式

```python
import re

#(1) - 将整个文件导入为字符串，然后转换为列表（文件的每一行成为列表的一个元素）

nameArq = 'C: /PythonCourse/dez_filmes.txt'

f = open(nameArq)
```



content = f.read()

lst_films = content.split("\ n")

#(2) - 将每部电影标题转换为“词袋”#

print('') print('* * * 每部电影标题中的单词:')

for line in lst_films:

title = line.split("|")[0]# 仅保留标题，丢弃类型 bag_words = re.findall('[A-Za-záéíóúúâêôôõçç] +', title) print(bag_words)

输出[52]:

————————————————————

![image](img/scene_break.png)

*

![image](img/scene_break.png)

* 每部电影标题中的单词: ['Run', 'Lola', 'Run']['Edukators']

['A', 'Family', 'Bélier']

['O', 'Son', 'da', 'Bride']['Hair']

['Jane', 'Eyre']['La', 'La', 'Land']

['Nise', 'O', 'Heart', 'da', 'Madness']

['As', 'Bridges', 'From', 'Madison']

['Noel', 'Poet', 'da', 'Village']

在此程序中，在 for 循环内部，首先使用 `split()` 方法将电影标题与其类型分离。然后，我们让变量 "wordbag" 接收对标题应用 `findall()` 函数并使用正则表达式 `'[A-Za-záéíóúúâêôôõçç]+.'` 的结果。该正则表达式指定了我们希望找到由括号内列表中指定的一个或多个字母组成的所有序列。因此，对于每个标题，程序会生成一个包含找到的序列（这些序列实际上构成一个单词）的列表。

好了，我们就在本章结束。正如课程开始时提到的，正则表达式并非一个简单的主题，我们在此的目的只是对该主题做一个介绍。要成为正则表达式专家，你需要研读一些专门致力于该主题的书籍。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 第五章：SQL 数据库与语言

![image](img/chapter_title_below.png)

尽管大多数数字信息以文本格式（HTML、CSV、JSON、Word 等）提供，但必须考虑到“大多数”并不意味着“全部”！有大量相关数据并非以文本文件形式结构化，而是存储在关系数据库的表中，例如 Oracle、MySQL 和 Microsoft SQL Server。

这是企业系统收集和产生的数据的典型情况——这些应用程序主要是为业务需求而开发的，例如人力资源系统、收款系统、产品目录、供应商系统、库存控制、学术系统、销售系统等。

存储在关系数据库中的数据必须使用一种为此目的专门开发的语言进行查询和更新，这种语言称为 SQL。这基本上是关系数据库唯一能理解的语言！因此，对于每位数据科学家来说，学习一点 SQL 以及如何在 Python 程序中访问关系数据库是很重要的。

在本章中，我们对这些主题进行了简要介绍。你会注意到，文本集中在一个单一（但强大）的 SQL 语句 `SELECT` 上。它可以被认为是数据科学中最重要的 SQL 语句，仅仅因为它的功能是检索存储在表中的数据。

它是一条功能非常强大的指令，允许指定不同的行过滤条件，可以高效地组合存储在不同表中的信息（一种称为连接的操作），甚至可以生成简单的表格。

在本章介绍的示例中，SQLite 将是我们的主要工作工具——一个与 Python 直接集成的小型库，可以非常有效地“模拟”关系数据库管理系统。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 数据库

![image](img/chapter_title_below.png)

简单来说，我们可以将数据库（DB）定义为一个信息的中央存储库，可以由多个用户同时查询和/或更新，通常通过某个应用程序或系统。下图描绘了这种设置。

![image](img/image000.jpg)

*   上图的中心是漫画书本身：由一台称为漫画书服务器的计算机管理的数据集合。通常，服务器是一台具有复杂硬件和大存储容量的机器，或者由计算机集群组成。

*   漫画书几乎总是关于公司或组织运营和业务的数据集合。这些数据由公司/组织的系统产生，例如销售系统、人力资源系统、呼叫中心服务系统、学术系统（在大学的情况下）等。

*   上图还显示了几个在线用户，他们通过远程终端与数据库交互：公司网络计算机、带有互联网浏览器的家庭计算机、手机等。

*   还要注意，一些用户同时访问数据库的相同部分（即，对相同数据执行并发访问）。这种类型情况的一个实际例子发生在，例如，当销售系统的两个或多个用户正在查看同一产品时。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 数据库管理系统 (DBMS)

![image](img/chapter_title_below.png)

数据库管理系统（DBMS）可以被定义为一种特殊且非常复杂的软件，它允许在多个用户和应用程序之间定义、构建、操作和共享数据库。它还用于通过保护数据免受故障（例如硬件故障）或未经授权的访问尝试来确保数据安全。

尽管存在不同的 DBMS 模型，但关系模型是市场的主导标准，被最常用的 DBMS 所采用，例如 Oracle、Microsoft SQL Server、PostgreSQL、MySQL 和 DB2。

DBMS 代表了我们可以对计算机系统进行分类的所有软件类别中，发展最成熟、最可靠的类别之一。从 80 年代开始，DBMS 的使用开始在公司中变得普遍，如今，很难找到一家不使用这种类型软件的公司。

它们变得如此流行，以至于“DBMS”和“数据库”这两个术语经常被用作同义词（但重要的是要澄清这两个概念是不同的——DBMS 实际上是管理数据库的软件，即数据库驻留在 DBMS 中）。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## SQL

![image](img/chapter_title_below.png)

关系型 DBMS 通过一种专门为关系环境开发的标准语言进行操作，称为 SQL（结构化查询语言）。许多数据库领域的研究人员认为，它是关系型 DBMS 在过去 30 年中取得巨大普及的主要原因。

SQL 几乎在所有编程环境中都提供，甚至在 R 和 SAS 等统计软件中也可用。该语言由一组精简的指令组成，允许以不同目的操作数据库。主要的 SQL 语句如下表所示。

主要的 SQL 语句及其不同用途

| 指令 | 用途 | 描述 |

| `SELECT` | 数据检索 | 检索存储在数据库表中的记录。 |

| `INSERT` `DELETE` `UPDATE` | 数据操作 | 向数据库表中插入、更改和删除记录。这组 SQL 语句被称为数据操作语言（DML）。 |

| `CREATE` `ALTER` `DROP` | 数据定义 | 创建、更改和删除数据库中的对象（例如，表、索引等）。这组指令被称为 DDL（数据定义语言）。 |



| `COMMIT ROLLBACK` | 事务控制 | 管理由 HFCK 命令所做的更改。允许您将数据更改分组为逻辑事务。 |

| `GRANT REVOKE` | 访问控制 | 分配或移除对数据库及其对象的访问权限。它们被称为 DCL（数据控制语言）指令。

数据库是一个极其丰富和全面的学科。在计算机科学的本科课程中，对数据库理论和实践方面的研究通常占据两个或更多学科，例如数据库 I、数据库 II、数据库设计、NoSQL 数据库等。大学采用的教材通常超过一千页！

因此，我们在本书中选择了一种更加客观的方法。我们将专注于漫画书宇宙中的一个主题：SQL 语言的 `SELECT` 语句。该指令用于从表中检索数据，允许指定过滤器、连接表，甚至能够产生聚合。`SELECT` 是数据分析过程中最常用的指令！

这是因为在最常见的场景中，数据科学家不会被授权通过创建新表和更改现有数据来“入侵”企业系统的数据库。相反，它只会被授予（`GRANT`）选择其希望执行的研究所需数据集的权限。而唯一用于数据选择的 SQL 命令正是我们所钟爱的 `SELECT`。故事结束！

在接下来的课程中，我们将向您展示如何在 SQLite 中创建的小型数据库（这是我们书籍的背景材料的一部分）上使用 `SELECT` 命令。选择 SQLite 作为我们的工作 DBMS 是因为它具有许多有趣的功能，例如：

(i) 已经自动可用于 Python，无需安装和配置任何库；

(ii) 几乎完全支持 SQL 语言；

(iii) 将数据库生成为单个、可移植的二进制文件，即您可以在 Windows 计算机上创建漫画书，然后在 Linux 机器、iPhone、Android 手机等上使用它（单个 SQLite 文件最多可存储 2 TB 数据！）。

标准库的 `sqlite3` 库允许 Python 程序使用 SQL 语言操作在 SQLite 中创建的数据库。要在您的程序中使用它，请按如下方式执行导入：

```python
import sqlite3
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### SQL：基础 SELECT

![image](img/chapter_title_below.png)

#### 介绍 "Company.db" 数据库

在本课中，您将学习一些基本 `SELECT` 命令用法的示例。我们将使用一个由两个表组成的小型 SQLite 数据库，分别称为 "Profession" 和 "Functional"，如下表所示。

*   "Occupation" 表包含职业的 "ids"（代码）和 "names" 列表，而 "Clerk" 存储公司不同员工的 "registration"、"name"、"age"、"gender" 和 "occupation id"。因此，"Profession" 有两列，而 "Functionary" 有五列。在数据库领域的术语中，表的列被称为属性。

*   "Profession" 的 "id" 列用于唯一标识表中的每条记录（行）。它被称为表的主键。同样，"mat" 列是 "Employee" 的主键。

*   "Function" 的 "id_prof" 列和 "Profession" 的 "id" 列用作两个表之间的链接属性。更具体地说，"Employee" 的 "id_prof" 字段是引用 "Profession" 的 "id" 字段的外键。这意味着存在一个完整性约束，规定员工的职业必须遵守 "Profession" 中注册的某些代码，或者具有 `NULL` 值（SQL `NULL` 基本上与 Python `None` 相同）。

**Profession**

| ID | Name |

| 1 | Engineer |

| 2 | Developer |

| 3 | Data Scientist |

| 4 | Data Miner |

| 5 | Mathematician |

**Employee**

| Mat | Name | Age | Sex | Id_Prof |

| M01 | George | 58 | M | 5 |

| M02 | Jane | 32 | F | 3 |

| M03 | Aldous | 40 | M | 3 |

| M04 | Thomas | 28 | M | 1 |

| M05 | Mary | 43 | F | `NULL` |

这两个表是在一个名为 "RH.db" 的 SQLite 数据库中创建的，该数据库是我们课程支持材料的一部分。如果您尚未下载材料，请立即下载，因为执行本章中的示例将需要它。

#### 程序 53 - 将 Python 连接到 SQLite

此示例展示了将 Python 连接到 SQLite 数据库并通过 SQL 进行查询的基本方法。我们以返回 "Employee" 表所有行和列的 SQL 命令为例：

```sql
SELECT * FROM Functional
```

如上所述，要显示表的所有列，必须将关键字 `SELECT` 与 `*`（星号）一起使用。要查询的表必须在关键字 `FROM` 之后指定。

#

![image](img/scene_break.png)

##### P053 SELECT *

```python
import sqlite3

#(1) - 连接到漫画书数据库

nameBD = 'C: /PythonCourse/RH.db'

my_conn = sqlite3.connect(nameBD)

#(2) - 运行 SQL

c = my_cursor() c.execute('SELECT * FROM Employee')

#(3) - 显示结果

#(3.1) - 获取并显示列名 names_columns = next(zip( * c.description)) print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库记录

for line in c: print(line)

#(4) - 关闭连接

my_conn.close()
```

输出[53]：

```
('mat', 'name', 'age', 'sex', 'id_prof')

('M01', 'George', 58, 'M', 5)

('M02', 'Jane', 32, 'F', 3)

('M03', 'Aldous', 40, 'M', 3)

('M04', 'Thomas', 28, 'M', 1)

('M05', 'Mary', 43, 'F', None)
```

以下是程序每一行的详细说明：

*   `import sqlite3`

*   导入 "sqlite3" 模块。

*   `my_conn = sqlite3.connect('C:/CursoPython/RH.db')`

*   使用 `sqlite3` 模块的 `connect()` 函数创建一个到结构化在 "RH.db" 文件中的 SQLite 数据库的“连接”。

*   使用“连接”这个名称是因为大多数时候——特别是当我们使用像 Oracle 或 SQL Server 这样的“真实” DBMS 时——数据库将存储在数据库服务器上，该服务器对应于与运行 Python 程序不同的机器。但是，当我们使用 SQLite 时，数据库通常由同一台机器上的本地文件组成。

*   `c = my_conn. cursor()`

*   使用 `sqlite3` 模块的 `cursor()` 函数创建一个与连接关联的游标。游标非常类似于文件句柄，但它允许我们对数据库中的数据执行操作，而不是对文件执行操作。因此，打开游标在概念上类似于使用 `open()` 命令打开文本文件。

*   `c. execute('SELECT * FROM Employee')`

*   打开游标后，我们可以使用 `execute()` 函数在数据库上执行任何 SQL 语句。在此示例中，我们使用了 `SELECT` 语句 `*`，它将返回一个由 "Function" 表中所有行和列组成的结果集。请注意，SQL 语句作为参数以字符串形式传递给 `execute()` 函数。

*   `names_columns = next(zip(*c. description))`

*   `print(names_columns)`

*   这里我们使用 `description`（游标类型对象的一个属性）来获取 SQL 命令检索到的列名。我们使用了一个“技巧”，涉及使用 `zip()` 函数将列名放入元组类型的数据结构中。我们不会详细解释 `zip()` 函数，因为它不在我们书籍的范围内。只需使用上面的技巧，您总能获得执行 `SELECT` 语句所得到的结果的列名。

*   `is line in c:`

`print(line)`



*   顺序扫描整个结果集，从第一行到最后一行。很简单直观，对吧？需要注意的是，从表中返回的每一行都存储在一个 Python 元组中。这完全合理，因为元组是不可变的，当我们使用 `SELECT` 时，我们不想更改原始数据库数据，而只想获取一组结果在 Python 程序中进行分析。

*   就像顺序扫描文件一样，游标只知道如何“向前移动”。一旦我们在 `for` 命令中处理完一行，就无法返回到前一行。

*   `c = my_conn.close()`

*   关闭与数据库的连接。

#### 程序 54 - 从表中选择特定列

要从表中选择特定列，必须在 `SELECT` 关键字后立即用逗号分隔相关列的名称。以下示例显示了仅检索员工姓名和年龄的命令。

#

![image](img/scene_break.png)

##### P054 从表中选择特定列

```python
import sqlite3

#(1) - 连接到数据库

nameBD = 'C:/PythonCourse/RH.db'

my_conn = sqlite3.connect(nameBD)

#(2) - 运行 SQL

c = my_conn.cursor()

c.execute('SELECT name, age FROM Functionary')

#(3) - 显示结果

#(3.1) - 获取并显示列名
names_columns = next(zip(*c.description))
print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库数据

for line in c:
    print(line)

#(4) - 关闭连接

my_conn.close()
```

输出[54]：

```
('name', 'age')

('George', 58)

('Jane', 32)

('Aldous', 40)

('Thomas', 28)

('Mary', 43)
```

注意，该程序与前一个几乎相同，只有一个变化：我们将游标要执行的 SQL 字符串从 `'SELECT * FROM Functionary'` 更改为 `'SELECT name, age FROM Functionary'`。在本课的其余程序中，情况将始终如此。我们已经准备好在数据库中使用 `SELECT` 搜索信息的配方了！

#### 程序 55 - 限制返回的行集 (WHERE)

在这个例子中，我们将使用 `SELECT` 指令检索“职位 ID”为 3 的员工（即职业为“数据科学家”的员工）的姓名和年龄。为此，必须使用 `WHERE` 子句，条件为 `id_prof = 3`。

#

![image](img/scene_break.png)

##### P055 限制返回的行集 (WHERE)

```python
import sqlite3

#(1) - 连接到数据库

nameBD = 'C:/CursoPython/RH.db'

my_conn = sqlite3.connect(nameBD)

#(2) - 运行 SQL

c = my_conn.cursor()

c.execute('SELECT name, age FROM Function WHERE id_prof=3')

#(3) - 显示结果

#(3.1) - 获取并显示列名
names_columns = next(zip(*c.description))
print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库数据

for line in c:
    print(line)

#(4) - 关闭连接

my_conn.close()
```

输出[55]：

```
('name', 'age')

('Jane', 32)

('Aldous', 40)
```

更详细地说，本例中使用的 SQL 语句要求检索表 `Function` 中 `name` 和 `age` 列的值，但仅考虑 `id_prof` 列值等于 3 的行。由于只有两行满足此条件，因此响应集中只返回两个结果。

需要注意的是，`WHERE` 子句支持使用逻辑运算符（`AND`、`OR`、`NOT`）连接的复杂条件定义。换句话说，`WHERE` 条件的构建方式与 `if` 命令使用的相同。

#### 程序 56 - 对结果排序 (ORDER BY)

你可以使用 `ORDER BY` 子句指定结果按一列或多列排序。以下示例显示了一个按年龄排序返回员工的查询。

#

![image](img/scene_break.png)

##### P056 带 ORDER BY 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库

nameBD = 'C:/CursoPython/RH.db'

my_conn = sqlite3.connect(nameBD)

#(2) - 运行 SQL

c = my_conn.cursor()

c.execute('SELECT * FROM Functionary ORDER BY age')

#(3) - 显示结果

#(3.1) - 获取并显示列名
names_columns = next(zip(*c.description))
print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库数据

for line in c:
    print(line)

#(4) - 关闭连接

my_conn.close()
```

输出[56]：

```
('mat', 'name', 'age', 'sex', 'id_prof')

('M04', 'Thomas', 28, 'M', 1)

('M02', 'Jane', 32, 'F', 3)

('M03', 'Aldous', 40, 'M', 3)

('M05', 'Mary', 43, 'F', None)

('M01', 'George', 58, 'M', 5)
```

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### SQL：连接表

![image](img/chapter_title_below.png)

连接用于 `SELECT` 语句中，从两个表中检索数据并将它们“连接”在一起以产生组合输出。参与连接的表需要有一个公共属性。在我们的例子中，“职业 ID”是连接“Profession”和“Function”表的“纽带”，即它是公共属性。请注意，SQL 不要求链接属性在要组合的两个表中具有相同的名称。

#### 程序 57 - INNER JOIN

内部连接（`INNER JOIN`）选择两个表中的所有行，只要连接条件中指定的列值匹配即可。在下面的例子中，`INNER JOIN` 用于获取所有员工及其职业名称的列表。

#

![image](img/scene_break.png)

##### P057 带 INNER JOIN 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库

nameBD = 'C:/CursoPython/RH.db'

my_conn = sqlite3.connect(nameBD)

#(2) - 构建并运行 SQL

c = my_conn.cursor()

vSQL = """
SELECT F.*, P.*
FROM Funcionario F INNER JOIN Profession P ON(F.id_prof = P.id)
"""

c.execute(vSQL)

#(3) - 显示结果

#(3.1) - 获取并显示列名
names_columns = next(zip(*c.description))
print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库数据

for line in c:
    print(line)

#(4) - 关闭连接

my_conn.close()
```

输出[57]：

```
('mat', 'name', 'age', 'sex', 'id_prof', 'id', 'name')

('M01', 'George', 58, 'M', 5, 5, 'Mathematician')

('M02', 'Jane', 32, 'F', 3, 3, 'Data scientist')

('M03', 'Aldous', 40, 'M', 3, 3, 'Data scientist')

('M04', 'Thomas', 28, 'M', 1, 1, 'Engineer')
```

在我们介绍 `INNER JOIN` 本身之前，让我们谈谈本程序中引入的一个小新特性：这次 `SELECT` 语句没有直接在 `c.execute()` 中指定，而是在一个名为 `vSQL` 的字符串变量中：

```python
vSQL = """
SELECT F.*, P.*
FROM Employee F INNER JOIN Profession P ON (F.id_prof = P.id)
"""
```

我们采用这个过程是因为这个 `SELECT` 比之前的“更长”！看，我们定义了 3 行！实际上，要使字符串占据多行，有必要使用三个引号 `"""` 来打开和关闭它。Python 就是这样工作的。

现在让我们谈谈 `INNER JOIN`，因为这是一个非常重要的主题。要在 SQL 中执行两个表之间的内部连接，只需遵循相同的配方：

1.  在 `FROM` 子句中指定参与连接的表名。每个表都可以接收一个“昵称”，用于简化对它们的引用。在我们的例子中，“Employee”接收了昵称“F”，“Profession”接收了昵称“P”。

2.  指定两个表之间的 `INNER JOIN` 连接类型。



3.  要使两个表之间的连接有效，需要写入关键字 `ON`，然后在括号中指定两个表之间的连接条件。这简单来说就是指明哪个属性“连接”了两个表，即哪个列同时存在于两个表中。在本例中，这个属性是“职业的 id”，它在 `Profession` 表中称为 `id`，在 `Employees` 表中称为 `id_prof`。

最终的连接定义如下：

```sql
FROM Funcionario F INNER JOIN Profession P ON (F.id_prof = P.id)
```

请注意，在 `SELECT` 关键字旁边，现在每个表的昵称被添加到了所选字段之前，以指明每一列属于哪个表（表 `F` 或表 `P`）。同时请注意，“M05-Mary”员工没有出现在最终结果中，因为她没有关联的职业代码（她在 `id_prof` 列中存储的是 `NULL` 值）。

#### 程序 58 - LEFT JOIN

`LEFT JOIN`（或 `LEFT OUTER JOIN`）操作返回左表中的所有行，即使右表中没有匹配的（等价值）行。在我们的例子中，“M05-Mary”员工没有注册的职业。如果我们希望生成一个包含所有员工及其各自职位名称的列表，包括没有注册职业的员工，就必须使用 `LEFT JOIN`，如下例所示：

![image](img/scene_break.png)

##### P058 使用 LEFT JOIN 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库
nameBD = 'C:/CursoPython/RH.db'
my_conn = sqlite3.connect(nameBD)

#(2) - 构建并执行 SQL
c = my_conn.cursor()
vSQL = """
SELECT F.*, P.*
FROM Functionary F LEFT JOIN Profession P ON(F.id_prof = P.id)
"""
c.execute(vSQL)

#(3) - 显示结果
#(3.1) - 获取并显示列名
names_columns = next(zip(*c.description))
print(names_columns)

#(3.2) - 获取并显示检索到的每一行数据库记录
for line in c:
    print(line)

#(4) - 关闭连接
my_conn.close()
```

输出[58]:

```
('mat', 'name', 'age', 'sex', 'id_prof', 'id', 'name')
('M01', 'George', 58, 'M', 5, 5, 'Mathematician')
('M02', 'Jane', 32, 'F', 3, 3, 'Data scientist')
('M03', 'Aldous', 40, 'M', 3, 3, 'Data scientist')
('M04', 'Thomas', 28, 'M', 1, 1, 'Engineer')
('M05', 'Mary', 43, 'F', None, None, None)
```

在 SQL 中执行两个表之间的 `LEFT JOIN`，其方法与用于 `INNER JOIN` 的方法相同。唯一需要更改的细节是，在 `FROM` 子句中，我们希望将其所有行都包含在最终结果中的那个表必须指定在左侧。

在我们的例子中，我们希望所有员工都出现在最终结果中，无论他们是否有职业，因此将 `Employees` 表指定在 `LEFT JOIN` 关键字的左侧，而 `Profession` 表在右侧。关于连接条件（`ON`），顺序没有任何影响；也就是说，指定 `ON (F.id_prof = P.id)` 还是 `ON (P.id = F.id_prof)` 都无关紧要。

因此，要列出所有职位和员工，即使那些没有关联员工的职位，我们应该将 `Occupation` 指定在左侧。

```sql
SELECT F.*, P.*
FROM Profession P LEFT JOIN Staff F ON (F.id_prof = P.id)
ORDER BY mat;
```

#### RIGHT JOIN 和 FULL JOIN

- SQL 还有 `RIGHT JOIN` 和 `FULL JOIN` 连接类型。然而，SQLite 不支持其中任何一种。`RIGHT JOIN` 连接返回右表中的所有行，即使左表中没有匹配的（等价值）行。也就是说，`LEFT JOIN` 和 `RIGHT JOIN` 的工作方式相同，唯一的区别是，在第一种情况下，我们将希望所有行都出现在结果中的表指定在左侧，而在第二种情况下则指定在右侧。实际上，`LEFT JOIN` 已经被使用 SQL 的程序员更广泛地采用。

- `FULL JOIN` 连接返回左表的所有行和右表的所有行，并根据连接条件规范进行适当组合。如果左表中有与右表不匹配的行，它们会被带入最终结果。如果右表中有与左表不匹配的行，它们也会被带入最终结果。我们将在下一本书中展示一个 `FULL JOIN` 操作的例子，该书将涵盖 'pandas' 库。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

### SQL：生成聚合结果

![image](img/chapter_title_below.png)

`SELECT` 语句不仅支持使用连接进行复杂查询，还支持使用函数来生成聚合结果。将聚合视为一个数据转换过程，它从表中产生标量值，通常使用数学或统计函数（求和、平均值等）。

生成聚合结果的函数将通过示例来介绍，这些示例探索了存储在名为 `Reforms.db` 的 SQLite 数据库中的 `Project` 表，其结构和内容如图 18 所示。

#### Project

| Code | Type | Place | Cost |
|------|------|-------|------|
| P1 | A | NJ | 500.000 |
| P2 | A | NY | 900.000 |
| P3 | B | NJ | 150.000 |
| P4 | A | NY | 1,000.000 |
| P5 | B | CO | NULL |
| P6 | A | NJ | 850.000 |

假设此表存储了一家建筑翻新公司当前进行的项目。它有四列：`code`（项目代码）、`type`（'A'=结构翻新 或 'B'=外墙维护）、`local`（施工所在的州）和 `cost`（以美元计的工程预算）。请注意，项目 'P5' 尚未确定预算（其 `cost` 变量中存储的是 `NULL` 值）。

#### 程序 59 - COUNT

SQL 语言的 `COUNT(v)` 函数确定表中给定列的非空值出现的次数。另一方面，`COUNT(*)` 用于计算表中的总行数（而不是计算特定列没有空值的行数）：

![image](img/scene_break.png)

##### P059 使用 COUNT 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库
nameBD = 'C:/CoursePython/Reforms.db'
my_conn = sqlite3.connect(nameBD)

#(2) - 执行 SQL 并显示结果
c = my_conn.cursor()
vSQL = "SELECT COUNT(code), COUNT(cost), COUNT(*) FROM Project"
c.execute(vSQL)
for line in c:
    print(line)

#(3) - 关闭连接
my_conn.close()
```

输出[59]:

```
(6, 5, 6)
```

第一个值 6 表示 `code` 变量没有 `NULL` 值的记录数。类似地，值 5 表示有五条记录的 `cost` 变量不为零。最后，来自 `COUNT(*)` 的 6 表示 `Design` 表中的行数。请注意，在此示例中，我们没有捕获和显示结果集的列名（我们只显示结果）。

#### 程序 60 - MAX, MIN, AVG, SUM

对于表的给定列，`MIN`、`MAX` 和 `AVG` 函数分别返回表中的最小值、最大值和平均值。`SUM` 函数返回所有行中列值的总和。这些函数忽略 `NULL` 值。

![image](img/scene_break.png)

##### P060 使用 MAX, MIN, AVG, SUM 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库
nameBD = 'C:/CursoPython/Reforms.db'
my_conn = sqlite3.connect(nameBD)

#(2) - 执行 SQL 并显示结果
c = my_conn.cursor()
vSQL = "SELECT MIN(cost), MAX(cost), AVG(cost), SUM(cost) FROM Project"
c.execute(vSQL)
for line in c:
    print(line)

#(3) - 关闭连接
my_conn.close()
```

输出[60]:

```
(150000, 1000000, 680000.0, 3400000)
```

#### 程序 61 - GROUP BY

`GROUP BY` 子句可以与分组函数结合使用，以按一个或多个列生成聚合结果。下面的示例给出了按项目类型分组的成本的最小值、最大值、平均值和总和。

![image](img/scene_break.png)

##### P061 使用 GROUP BY 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库
nameBD = 'C:/CursoPython/Reforms.db'
```




`my_conn = sqlite3.connect(nameBD)`

### (2) - 运行 SQL 并显示结果

`c = my_conn.cursor()` `vSQL = ""`

```sql
SELECT
type, MIN(cost), MAX(cost), AVG(cost), SUM(cost)
FROM Project GROUP BY type
```

`c.execute(vSQL)`
`for line in c: print(line)`

### (3) - 关闭连接

`my_conn.close()`

输出[61]：

```
('A', 500000, 1000000, 812500.0, 3250000)
('B', 150000, 150000, 150000.0, 150000)
```

#### 程序 62 - HAVING

如果你想从 `GROUP BY` 的 `SELECT` 语句产生的最终结果中删除某个分组，就需要使用 `HAVING` 子句。在下面的示例中，所有成本总和小于 600,000 的分组都被删除了。

![image](img/scene_break.png)

##### P062 带有 GROUP BY 和 HAVING 的 SELECT

```python
import sqlite3

#(1) - 连接到数据库
nameBD = 'C:/CursoPython/Reforms.db'
my_conn = sqlite3.connect(nameBD)

#(2) - 运行 SQL 并显示结果
c = my_conn.cursor()
vSQL = """
SELECT
type, site, SUM(cost)
FROM Project
GROUP BY type, location
HAVING SUM(cost) >= 600000
"""
c.execute(vSQL)
for line in c: print(line)

#(3) - 关闭连接
my_conn.close()
```

输出[62]：

```
('A', 'DF', 1900000)
('A', 'SP', 850000)
```

至此，本章以及本书的主体部分就结束了。我们简要介绍了 SQL 语言，重点讲解了 `SELECT` 语句在数据科学程序中最常见的用法。与正则表达式类似，SQL 语言本身就是一个需要一整本书才能详细阐述的主题。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

## 结论

![image](img/chapter_title_below.png)

在这本书中，我们已经动手实践了 Python 数据科学，现在在继续探讨 Python 相对于其他语言的优势之前，我们需要更深入地了解与数据分析相关的概念。纵观文明史，我们拥有的数据大多是结构化的，规模较小，可以用简单的工具进行分析。与传统系统中大多结构化的数据不同，如今，大多数数据是非结构化或半结构化的。

据估计，到 2020 年，超过 80% 的数据将是非结构化的。这些数据来自多种来源，如财务记录、表单、文本文件、传感器和各种仪器。简单的工具无法处理如此巨大种类和数量的数据。这就是为什么我们需要更复杂的解决方案和先进的分析算法来处理、分析和提取有意义的洞察。

然而，这并不是数据科学变得如此流行和重要的唯一原因。如果你能准确理解客户从其现有数据（如浏览历史、购买历史、年龄和收入）中需要什么，你无疑早就拥有了所有这些数据。但现在，你可以更高效地训练模型，并从丰富多样的可用信息中更准确地向客户推荐产品。这很神奇，对吧？

让我们想象一个未来场景，以理解数据科学在决策中的作用。如果你的汽车拥有能将你送回家的智能会怎样？自动驾驶汽车从雷达、摄像头、传感器和激光雷达收集实时数据，以生成周围环境的地图。结合这些数据，它使用先进的 ML（机器学习）算法来决定何时加速、何时减速、超车的最佳时机以及转弯点。

我们还可以在 PA 模型（预测分析模型）中使用数据科学。以天气预报为例。可以收集和分析来自飞机、雷达、船舶和卫星的数据来创建模型。这些模型不仅可以预测气候，还有助于预测任何自然灾害的发生。这将帮助你提前采取适当行动，挽救生命。

本书介绍了 Python 编程的基础知识。它只涵盖了那些被认为与希望在数据科学领域使用 Python 的人相关的话题，从语言的基础方面——变量、数据结构、条件和循环语句以及函数创建，到字符串和文本文件的处理，最后以 SQL 语言的介绍结束。

由于这是一本入门书籍，一些重要问题未能涉及。以下是为那些希望继续学习成为高级 Python 开发者的人广泛涵盖的主题列表：

*   **标准 Python**：因为本书未能涵盖一些比标准 Python 稍微“深入”一些的主题。例如：创建 lambda 表达式并将其与 `map()` 和 `reduce()` 函数结合使用。
*   **配置 Python 环境**：包管理和虚拟环境的创建代表了两个高级但对希望专业使用 Python 的人来说很重要的主题。
*   **pandas**：在《Python 数据科学》系列的下一本书中，我们将概述 'pandas' 库，主要关注导入不同文件类型和执行基本操作（索引、切片、创建/删除列、过滤行、生成聚合、连接和合并 DataFrame）。然而，这个库非常复杂，提供了大量用于数据清洗和转换的工具。老实说，至少还需要 200 页才能涵盖 'pandas' 的所有功能！因此，我们认为你学习和了解更多关于这个库的知识，以便从事专业的数据科学项目是很重要的。
*   **Jupyter Notebook**：是一个用于创建笔记本的 Web 应用程序，它基本上由使用 Python、R 或其他技术开发的数据科学项目组成。Jupyter Notebook 类似于编程 IDE，但它要好得多！这是因为一个笔记本可以存储源代码（程序本身）、使用的数据库以及在特定数据分析过程中获得的结果（图形、表格、报告、模型等）。更棒的是，笔记本可以发布在 Web 上，并以简单快速的方式与其他用户共享。由于这些原因，Jupyter Notebook 已经成为数据科学领域最受欢迎的应用程序之一。
*   **Scikit-learn**：一个包含各种数据挖掘和机器学习算法实现的库（用于分类、聚类分析、回归、属性选择等的算法）。
*   **Scipy**：一个提供高效数值例程用于积分和优化的库。
*   **Keras、FastAI、TensorFlow 和 PyTorch**：特别推荐给那些希望从事神经网络和深度学习工作的人。
*   **NLTK（自然语言工具包）**：用于文本挖掘和自然语言处理的库集合。
*   **Web Scraping**：标准 Python 语言为那些希望从事 Web 抓取工作的人提供了优秀的资源。除了强大的字符串处理函数和 're' 模块（正则表达式）之外，标准库本身还提供了用于 HTTP 连接和从网页恢复数据的 'socket' 模块。而在标准库之外，还有更强大的 Web 抓取包，如 Scrapy 和 Beautiful Soup。
*   **XML**：这是一种可以被视为 JSON “竞争对手”的信息表示方案。在 Python 中，XML 文件可以通过标准库的 'xml' 模块等多种方式进行处理。
*   **Python 中的面向对象**：虽然过程式范式最适合开发数据科学脚本，但有必要明确指出，Python 的面向对象方面在许多实际情况下非常有用。因此，它们也值得有抱负的专业 Python 开发者关注。

最后，向 Python 数据科学世界致以一个大大的拥抱！

## 不要错过！




点击下方按钮，即可注册接收凯文·克拉克发布新书时的邮件通知。完全免费，无需承担任何义务。

![立即注册](https://books2read.com/r/B-A-ENGK-YLDFB)

[`books2read.com/r/B-A-ENGK-YLDFB`](https://books2read.com/r/B-A-ENGK-YLDFB)

![books2read](img/b2r_image.png)

连接独立读者与独立作家。

### 凯文·克拉克的其他作品

1. [Excel：Excel 编程基础终极综合分步指南](https://www.draft2digital.com/catalog/534418)
2. [Excel：Excel 编程策略终极综合分步指南（公式、快捷键与电子表格）](https://www.draft2digital.com/catalog/534422)

#### 独立作品

- [Excel：学习 Excel 编程终极综合分步指南](https://www.draft2digital.com/catalog/534425)
- [黑客技术：道德黑客基础终极综合分步指南](https://www.draft2digital.com/catalog/534426)
- [数据科学 Python 编程](https://www.draft2digital.com/catalog/547194)
