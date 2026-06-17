
# 数学的 Python


**面向数学的 Python** 向读者介绍了使用 Python 编程语言进行数学计算的有效方法。大多数编程教材会先向读者介绍编程的基本构件，然后逐步引导他们使用更复杂的工具来完成特定目的，比如执行特定的数学任务。这就像先教人如何锻造金属来制作钉子，然后才慢慢学习使用复杂的电动工具来真正建造东西。本书则采取了不同的方式：首先让读者开始使用并理解那些对他们作为数学家有帮助的工具，然后再深入到细节。通过这种方式，工具的实际应用可以帮助理解理论。

**特色**

- 包含引人入胜、实用的练习
- 提供许多有用且详细的编码示例
- 适合数学及其他定量科学专业的本科生
- 赋能读者设计和创建自己的 Python 工具。

**文森特·奈特**是卡迪夫大学数学学院的数学教授。他的研究兴趣包括涌现行为、概率建模、在医疗保健中的应用以及教学法。他维护着多个开源研究软件项目，曾担任英国 Python 协会的理事，是《开源软件期刊》的编辑，因对 Python 社区的贡献获得了 2017 年 John Pinner 奖，并且是可持续软件研究所的会士。他经常因其在数学学院的教学而获奖。他不仅在世界各地的会议上演讲，还持续组织会议，将开源软件的力量带给尽可能多的人。


# 前言

欢迎阅读本书。
本书并非一本教授如何通过编程来学习数学的书。这方面已有许多优秀的著作[1, 6, 10]。本书面向的是那些希望学习如何使用编程工具来辅助数学工作的人。
数学常被视为解决问题的学科。在中学阶段，这可能意味着求解二次方程组或计算特定牌型的概率。
随着数学学习的深入，这门学科的重点逐渐从通过机械计算解决问题，转向运用我们的数学知识和洞察力来选择**要解决哪些问题**。
这正是本书试图探讨的内容。它旨在成为一本用户指南，介绍如何利用Python编程语言来减少机械计算，从而为真正的数学思考留出更多空间。
尽管任何书籍都不应试图阻止数学家拿起笔和纸思考问题，但本书确实旨在展示现代数学家如何用公开可用的Python工具来替代部分笔头工作。例如，[第3章](Chapter 3)介绍了如何通过基本只写下方程来求解它。[第7章](Chapter 7)则模拟了特定事件的概率。
在本书的第二部分，采用了更传统的Python编程方法来展示如何构建工具。这不仅涵盖了常见的编程技术，还深入介绍了工业界使用的软件开发原则。例如，[第16章](Chapter 16)介绍了编写软件文档的现代方法，[第17章](Chapter 17)则介绍了如何编写测试软件的代码。
无论你是希望了解使用Python最佳实践的资深专业数学家，还是更典型地，一名对本书涵盖的数学主题有基本理解的大学一年级学生，本书都适合你。希望你能喜欢它。

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# I
概述

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 引言

## 1.1 本书适合谁？

本书旨在向读者介绍**用于**数学的编程。
假定读者习惯于解决如下形式的中学数学问题：
给定函数 $f : \mathbb{R} \rightarrow \mathbb{R}$，定义为 $f(x) = x^2 - 3x + 1$，求该函数的全局最小值。
要解决这个问题，你需要运用**数学知识**：

1. 对 $f(x)$ 求导，得到 $\frac{df}{dx}$；
2. 令 $\frac{df}{dx} = 0$；
3. 对上一步方程的解使用二阶导数检验。

对于这三个步骤中的每一步，你通常都会运用我们的**数学技巧**：

1. 对 $f(x)$ 求导：
$$\frac{df}{dx} = 2x - 3$$
2. 令 $\frac{df}{dx} = 0$：
$$2x - 3 = 0 \Rightarrow x = 3/2$$
3. 对解使用二阶导数检验：
$$\frac{d^2f}{dx^2} = 2 > 0 \text{ 对所有 } x \text{ 值成立}$$

因此 $x = 3/2$ 是该函数的全局最小值。
随着你作为数学家的成长，**数学知识**比**数学技巧**更为重要：通常，知道该做什么才是真正的难题，而不是拥有执行它的技术能力。
这正是本书将要涵盖的内容：**编程**允许你指示计算机执行数学技巧。

# 4 ■ 用于数学的Python

例如，你将学习如何通过指示计算机执行特定的**数学技巧**来解决上述问题。
**本书涵盖了如何向计算机发出正确的指令。**
以下是一个示例；现在不必过于担心所使用的具体代码：
对 $f(x)$ 求导，得到 $\frac{df}{dx}$

```python
import sympy as sym

x = sym.Symbol("x")
sym.diff(x ** 2 - 3 * x + 1, x)
```

$2x - 3$

**令** $\frac{df}{dx} = 0$

```python
sym.solveset(2 * x - 3, x)
```

$\left\{\frac{3}{2}\right\}$

**对解使用二阶导数检验**

```python
sym.diff(x ** 2 - 3 * x + 1, x, 2)
```

2

图1.1展示了一个总结。

### 1.1.1 本书与同类书籍有何不同？

本书的传统结构可能会将章节重新排序如下：

1. 第2章
2. 关于变量的章节（见第11章）
3. 关于条件语句的章节（见第11章）
4. 关于循环的章节（见第11章）

问题
给定函数 $f : \mathbb{R} \to \mathbb{R}$，定义为 $f(x) = x^2 - 3x + 1$，求该函数的全局最小值。

知识（*什么？*）
1. 对 $f(x)$ 求导，得到 $\frac{df}{dx}$
2. 令 $\frac{df}{dx} = 0$
3. 使用二阶导数检验

技巧（*如何做？*）

手工计算
$$\frac{df}{dx} = 2x - 3$$
$$2x - 3 = 0 \Rightarrow x = 3/2$$
$$\frac{d^2f}{dx^2} = 2 > 0$$

```
In [1]:
import sympy as sym

x = sym.Symbol("x")
sym.diff(x ** 2 - 3 * x + 1, x)
Out [1]:
2 * x - 3

In [2]:
sym.solveset(2 * x - 3, x)
Out [2]:
{3/2}

In [3]:
sym.diff(x ** 2 - 3 * x + 1, x, 2)
Out [3]:
2
```

图1.1 本书中的知识与技巧。

5. 关于函数的章节（见第12章）
6. 关于数据结构的章节（见第12章）
7. 第13章
8. 关于Sympy的章节（概述第3-5章和第10章的主题）
9. 第6章
10. 第7章
11. 第8章
12. 第9章
13. 第14章
14. 第15章
15. 第16章
16. 第17章

选择*颠倒*这种结构，从实际用例（而非代码片段）开始，是刻意为之的。第3-10章涵盖的工具可以在几乎没有编程知识的情况下使用，只需要理解数学。之后，第11-13章涵盖的主题让读者扩展知识并学习编程基础。第14-17章涵盖的主题和技术展示了现代研究软件是如何设计的。

## 1.2 本书包含什么？

大多数编程书籍向读者介绍编程的构建模块，并逐步构建用于特定目的的更复杂工具。
这类似于教人如何锻造金属来制作钉子，然后慢慢过渡到使用更复杂的工具（如电动工具）来建造房屋。
本书将采取不同的方式：你将从使用和理解对数学家有帮助的工具开始。在本书的后半部分，你将学习构建模块，并能够构建自己的复杂工具。

### 1.2.1 本书如何组织？

本书分为两部分：

1. 数学工具，以及
2. 构建工具。

本书的第一部分不会使用任何新颖的数学知识。相反，你将考虑一些通常在中学涵盖的数学主题。

- 代数操作
- 微积分（微分和积分）
- 组合数学（排列和组合）
- 概率
- 线性代数
- 数列
- 统计学
- 微分方程

你将处理的问题在呈现和描述上力求熟悉。**不同之处**在于，不会进行任何**手工**计算。你将使用编程语言来执行所有这些计算。
在本书的第二部分，你将被鼓励构建自己的工具来解决你选择的问题。
每章将包含四个部分：

- 教程：你将被引导解决一个问题。会明确告诉你该做什么以及预期什么。
- 操作指南部分：这将是一个更简短、更简洁的部分，详细说明如何执行特定操作。
- 进一步信息部分：这部分将包含进一步资源的参考文献，以及章节中特定内容的背景信息和常见问题的答案。
- 练习部分：这将是一些你可以练习的习题。

本书涵盖了多种不同的Python库、编程技术和框架：

- Diátaxis（第16章）
- 递归（第8章）；
- itertools（第6章）
- random（第7章）
- statistics（第9章）
- sympy（第3-5章，第10章）；

### 1.2.2 如何使用本书？

欢迎读者以任何他们认为有用的方式使用本书；然而，本书的设计考虑了以下建议：

- 从跟随教程开始。执行步骤并观察结果。不期望读者在完成教程时对给定主题有深入的理解。这里的目标是达到一定程度的熟悉。
- 完成教程后，学习操作指南部分。通过这一部分，通过与教程中采取的步骤建立联系来获得更深入的理解。**完成操作指南部分后，希望读者能够理解教程中采取的所有步骤。**
- 练习部分是读者练习操作指南部分主题的机会。
- 完成这三个部分后，一些读者可能有进一步的问题或想找到关于给定主题的更多信息。这在进一步信息部分中有所涵盖。

### 1.2.3 本书中的代码如何显示？

在本书中，你将看到代码以多种不同的格式显示。最常见的是以下格式：

## 8 ■ 用于数学的Python

```
Jupyter输入
1  2 + 2
```

4

这展示了输入到编程工具“Jupyter”中的内容，该工具在第2章中有详细描述。除了输入，它还会显示输出（如上所示）。你会看到特定代码命令的典型使用说明：

```
用法
1  sym.solveset(<equation>)
```

你会看到如何编写一种称为“markdown”的特定语言（在第2章和第16章中介绍）：

```
Markdown输入
1  # 使用Python进行代数
```

在第14-17章中，你还会看到保存到Python文件中的Python代码：

```
Python文件
1  print(2 + 2)
```

你还会看到为命令行工具编写的命令。这是你在第2章中启动“Jupyter”的方式，但会在第14章中更正式地介绍。

```
命令行输入
1  $ ls
```

请注意，当某些代码行很长时，它们可能包含回车符（↵）：

```
Jupyter输入
1  123456789 + 123456789 + 123456789 + 123456789 + 123456789 +
   ↵ 123456789 + 123456789
```

864197523

回车符应被忽略，因为它在书中出现仅仅是由于页面宽度的物理限制。代码仍应写成一行。

## 1.3 本书**不**包含什么？

感谢出版商的开明理解，本书有一个在线版本。因此，有两件特定的事情不在本书中，但在线版本中可用：

1. 练习题的解答；
2. 一系列补充信息章节；这涵盖了特定的工具，如用于数值数学的numpy，以及关于使用Jupyter内核的更详细描述。

除了这两件事，写作修正、更多练习和新的补充信息章节将继续添加到在线版本中。

![](img/f23ddd09adb792a043b70e73c01feaa1_26_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# II
数学工具

![](img/f23ddd09adb792a043b70e73c01feaa1_28_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 第2章
使用笔记本

## 2.1 引言

在微积分诞生之际，有两位数学家因其形式化/发明而受到赞誉：

- 艾萨克·牛顿
- 戈特弗里德·莱布尼茨

牛顿和莱布尼茨所采取方法的一个区别在于他们的符号。牛顿将函数$f$的导数表示为：

$Df$

莱布尼茨用现在更常用的符号表示导数：

$\frac{df}{dx}$

数学本身没有改变：改变的是用于交流它的语言/符号。同样，当通过代码向计算机发出指令时，有许多符号，更常被称为语言可用。本书将使用一种名为**Python**的语言。Python最初是作为一种教学语言设计的，但现在在学术界和工业界都很流行。

> 在本章中，你将涵盖：
- 在你的计算机上安装特定的Python发行版。
- 使用称为Jupyter笔记本的东西来编写和运行Python代码。
- 使用markdown和$\text{\LaTeX}$（发音为Lay-tech）编写描述性笔记。

## 2.2 教程

本教程将引导读者了解使用Jupyter笔记本的示例。Jupyter是本书第一部分使用的Python编程语言的接口。

### 2.2.1 安装

1. 导航到 https://www.anaconda.com/products/individual。
2. 识别并下载适用于你的操作系统（Windows、MacOS、Linux）的Python 3版本。
3. 运行安装程序。我建议在安装过程中使用默认选项。

> 如果你已经使用过Python，仍然建议你使用Anaconda发行版。对此的解释可在第2.5.1节中找到。如果你使用的是Chromebook或平板电脑，有一些网站和应用程序可以代替Anaconda来跟随本书学习。有关此方面的最新信息，请参阅本书的在线版本。

### 2.2.2 启动Jupyter笔记本服务器

打开一个命令行工具：

1. 在**MacOS**上搜索终端。参见图2.1。
2. 在**Windows**上搜索Anaconda Prompt（安装Anaconda后应该可用）。参见图2.2。

在命令行工具中输入（不带$）：

```
命令行输入
$ jupyter notebook
```

按键盘上的Enter键。

> 在整本书中，当有命令需要在命令行中输入时，它们将以$为前缀。不要输入$。

这将在你的浏览器中打开一个新页面。顶部的URL栏应该显示类似以下内容：http://localhost:8888/tree。这是Jupyter服务器的通用界面。它显示了你计算机上的通用文件结构，如图2.3所示。

### 2.2.3 创建新笔记本

在右上角，单击“New”按钮（图2.4），然后单击“Notebook”。接下来会提示你选择要使用的编程语言，这被称为内核：选择Python 3。通过单击“Untitled”并更改名称来更改笔记本的名称。你将把它命名为“introduction”，如图2.5所示。

### 2.2.4 组织你的文件

打开你的文件浏览器：

1. **Windows**上的文件资源管理器（参见图2.7）
2. **MacOS**上的Finder（参见图2.6）

![](img/f23ddd09adb792a043b70e73c01feaa1_31_0.png)

图2.1 在MacOS上启动笔记本服务器。

![](img/f23ddd09adb792a043b70e73c01feaa1_31_1.png)

图2.2 在Windows上启动笔记本服务器。

16 ■ 用于数学的Python

![](img/f23ddd09adb792a043b70e73c01feaa1_32_0.png)

图2.3 Jupyter笔记本界面。

![](img/f23ddd09adb792a043b70e73c01feaa1_32_1.png)

图2.4 创建新笔记本。

![](img/f23ddd09adb792a043b70e73c01feaa1_33_0.png)

图2.5 更改笔记本名称。

导航到你的笔记本所在的位置（这可能不会立即显现）：你应该会看到一个`introduction.ipynb`文件。使用你的文件浏览器，在计算机上找到一个你想保存本书文件的位置：

1. 创建一个名为`pfm`的新目录（“Python for Mathematics”的缩写）；
2. 在该目录内创建一个名为`nbs`的新目录（“Notebooks”的缩写）；
3. 将`introduction.ipynb`文件移动到这个`nbs`目录。

![](img/f23ddd09adb792a043b70e73c01feaa1_33_1.png)

图2.6 在MacOS上创建新目录。

### 2.2.5 编写一些基本的Python代码

返回到Jupyter笔记本服务器（在你的浏览器中）。使用界面导航到`pfm`目录，然后进入其中的`nbs`目录，并打开`introduction.ipynb`笔记本。

18 ■ 用于数学的Python

![](img/f23ddd09adb792a043b70e73c01feaa1_34_0.png)

图2.7 在Windows上创建新目录。

![](img/f23ddd09adb792a043b70e73c01feaa1_34_1.png)

图2.8 打开笔记本。

在第一个可用的“单元格”中编写以下计算：

```
python
2 + 2
```

完成后，单击图2.9所示的“Run”按钮。你也可以使用Shift + Enter作为键盘快捷键。

```
python
2 + 2
```

![](img/f23ddd09adb792a043b70e73c01feaa1_35_0.png)

图2.9显示了两个不同的东西：

1. 输入：这是指示Python使用加法的数学技术来计算2 + 2。
2. 输出：显示Python作为指令结果返回的输出。

### 2.2.6 编写markdown

使用Jupyter笔记本的原因之一是它允许用户使用称为markdown的东西同时包含代码和交流。创建一个新单元格，并将单元格类型更改为Markdown。现在在其中编写以下内容：

```
除了在Jupyter笔记本中使用Python，你还可以使用Markdown编写。这允许我们使用基本的\LaTeX\;作为显示数学的方式。例如：

1. $\frac{2}{3}$
2. $\sum_{i=0}^n i$
```

运行后，它应该看起来像图2.10。

![](img/f23ddd09adb792a043b70e73c01feaa1_36_0.png)

### 2.2.7 将笔记本保存为不同格式

单击“File”和“Download As”，这会显示Jupyter笔记本可以导出的多种格式。其中一些可能需要在你的计算机上安装其他工具，但一个便携的选择是HTML。单击“HTML (.html)”。现在使用你的文件浏览器打开下载的文件。这将在你的浏览器中打开你正在处理的文件的静态版本。这是一种与可能没有Jupyter（甚至没有Python）的人分享你的工作的好方法。

## 2.3 如何操作

### 2.3.1 安装 Anaconda

1.  访问 https://www.anaconda.com/download/success
2.  下载适用于您操作系统的 Anaconda 发行版
3.  运行安装程序

### 2.3.2 启动 Jupyter notebook 服务器

1.  在 Windows 上打开命令行工具（Anaconda prompt），在 OS X 上打开终端；
2.  输入 `jupyter notebook` 并按回车键

### 2.3.3 创建新的 notebook

1.  使用 Jupyter 界面导航到您想要的位置；
2.  点击右上角的“新建”按钮；
3.  重命名 notebook（将左上角的 `Untitled` 更改为您的选择）。

### 2.3.4 查找/打开 notebook

使用文件浏览器，您可以浏览计算机上的目录和文件。Jupyter notebook 显示为带有 `.ipynb` 扩展名的通用文件。
您不能双击打开它们，需要通过 Jupyter 界面导航到它们。

### 2.3.5 运行 Python 代码

在 Jupyter notebook 单元格中编写指令，例如：

```
Usage
1 3 / 5
```

然后点击“运行”按钮或使用键盘快捷键 `Shift + Enter`。

### 2.3.6 执行基本算术运算

以下算术运算的 Python 代码是：

1.  加法，2 + 2：`2 + 2`；
2.  减法，3 – 1：`3 - 1`；
3.  乘法，3 × 5：`3 * 5`；
4.  除法，20/5：`20 / 5`；
5.  求幂，2^4：`2 ** 4`；
6.  整数余数，5 mod 2：`5 % 2`；
7.  组合运算，(2^3+1)/4：`(2 ** 3 + 1) / 4`；

**请注意**，给计算机的指令（通过您编写的代码）需要非常具体。例如，Python 中的 ^ 符号并不表示求幂。如果您输入 `2 ^ 4`，将会得到一个错误。在后面的章节中，您将看到执行更复杂运算的具体指令是什么。

### 2.3.7 编写 markdown

要编写 markdown，请点击一个单元格并将其类型更改为 Markdown，您可以通过点击“单元格”、“单元格类型”或使用菜单栏中的滚轮来完成此操作。Markdown 是一种轻量级标记语言，允许您编写并包含各种类型的格式，包括：

1.  标题；
2.  粗体和斜体；
3.  有序和无序列表；
4.  代码（仅显示但不运行）；
5.  超链接

更详细的 markdown 编写指南请参见 [第 16.2.2 节](Section 16.2.2)。

### 2.3.8 编写基本 LaTeX

Jupyter notebook 允许 markdown 单元格不仅包含 markdown，还可以使用另一种称为 LaTeX 的标记语言包含数学公式。以下是算术运算语法的简要概述：

-   `$a+b$` 得到：$a + b$
-   `$a-b$` 得到：$a - b$
-   `$-a$` 得到：$-a$
-   `$ab$` 得到 $ab$
-   `$a\cdot b$` 得到 $a \cdot b$
-   `$a\times b$` 得到 $a \times b$
-   `$a/b$` 得到 $a/b$
-   `$\frac{a}{b}$` 得到 $\frac{a}{b}$
-   `$a ^ b$` 得到 $a^b$

`$<expression>$` 分隔符创建所谓的“内联”数学环境。您可以将其更改为 `$$<expression>$$` 以得到“显示数学”。

您可以编写矩阵：

```
\begin{pmatrix}
    a&b\\
    c&d\\
    e&f\\
\end{pmatrix}
```

得到：

![](img/f23ddd09adb792a043b70e73c01feaa1_39_0.png)

您可以编写积分：

```
$$
\int_{0}^{\infty}x\ dx
$$
```

得到：

![](img/f23ddd09adb792a043b70e73c01feaa1_39_1.png)

您可以编写求和：

```
$$
\sum_{0}^{n}i
$$
```

得到：

![](img/f23ddd09adb792a043b70e73c01feaa1_39_2.png)

### 2.3.9 将输出保存为其他格式

点击“文件”，然后点击“下载为”，并选择您想要使用的格式。HTML 是一种可移植的选项，可以在大多数设备上查看，但请注意，您无法运行单元格：您下载的是 notebook 的静态版本。

## 2.4 练习

1.  创建一个新的 notebook 并将其重命名为“exercises”。使用文件浏览器导航到它，确保您能找到它。
2.  编写并运行一些 Python 代码来执行以下计算。
    (a) $3 + 8$
    (b) $3/7$
    (c) $456/21$
    (d) $\frac{4^3+2}{2\times5} - 5\frac{1}{2}$
3.  编写一个包含以下内容的 markdown 单元格并查看渲染版本：
    ```markdown
    # Euler's equation

    $$
    e ^ {i\pi} = -1
    $$
    ```
4.  通过编写 markdown 来渲染以下表达式。
    (a) $\frac{4^3+2}{2\times5}$
    (b) $-5\frac{1}{2}$
    (c) $\frac{df}{dx}$
    (d) $\int_5^{12} x^2dx$
    (e) $\begin{pmatrix} 4 & 12 & 3 \\ 2 & x & i \end{pmatrix}$
5.  将您的 notebook 保存为 HTML 并打开查看。
6.  下载 10.5281/zenodo.7118738 处的 notebook 并检查您是否能够打开它。

## 2.5 更多信息

### 2.5.1 为什么使用 Anaconda？

Python 是一款免费且开源的软件。其流行的主要原因之一是有许多独立的工具可以与之良好配合，这些工具被称为库。有时安装这些库可能需要了解一些潜在的陷阱。在科学界，开发 Anaconda 发行版是为了提供一个单一的下载包，其中不仅包含 Python，还包含许多常用的库。

### 2.5.2 为什么使用 Jupyter？

编写和运行 Python 有多种方式：

1.  使用像 Jupyter 这样的交互式 notebook 环境；
2.  使用集成开发环境和/或编辑器。

本书的第二部分将使用编辑器。Jupyter 的一个优势是它允许您在代码中包含交流（通过 markdown 书写）。这使您可以使用代码并描述您使用它的目的。另一个优点是它允许您立即将输出放在输入旁边。Jupyter 作为编辑器有一些局限性，这就是为什么您将在课程的第二部分探索使用一个强大的编辑器。总的来说：

1.  Jupyter 是交互式使用和交流代码的绝佳方式；
2.  集成开发环境和/或编辑器是编写软件的正确工具。

在本书中，您将学习如何针对正确的任务以适当的方式使用这两种方法。对于第一部分，代码将以交互方式使用，因此您将使用 Jupyter notebook。

### 2.5.3 为什么我不能双击 Jupyter notebook 文件？

当您双击一个文件时，您的计算机会在应用程序中打开它，因为为特定文件扩展名设置了默认值。例如，双击 main.docx 将自动使用文字处理器（如 Microsoft Word）打开文档。这是因为文件具有 .docx 扩展名，并且您的操作系统已设置任何具有该扩展名的文件都将在该特定应用程序中打开。您也可以打开应用程序并导航到文件并直接打开它。
对于 Jupyter notebook，操作系统没有设置默认值，因为打开它的应用程序实际上是在您浏览器中的本地 Web 服务器。因此，您没有选择，需要在 Jupyter 界面中打开它。

### 2.5.4 在哪里可以找到使用 Jupyter 的键盘快捷键

在 notebook 中，如果您转到菜单栏并点击“帮助”，然后点击“键盘快捷键”，您会找到许多有用的键盘快捷键。
例如，当在一个单元格上时，按 Esc 然后按 m 将把单元格变成 markdown 单元格。

### 2.5.5 什么是 markdown？

如 https://www.markdownguide.org/getting-started/ 所述：

> “Markdown 是一种轻量级标记语言，您可以使用它向纯文本文档添加格式元素。由 John Gruber 于 2004 年创建，Markdown 现在是世界上最流行的标记语言之一。”

### 2.5.6 什么是 LaTeX？

如 https://www.latex-project.org/about/ 所述：

> “LaTeX（发音为‘Lah-tech’或‘Lay-tech’（与‘blech’或‘Bertolt Brecht’押韵））是一个用于高质量排版的文档准备系统。它最常用于中大型技术或科学文档，但几乎可以用于任何形式的出版。”

“LaTeX 不是文字处理器！相反，LaTeX 鼓励作者不要过多担心文档的外观，而要专注于获取正确的内容。”

### 2.5.7 我可以使用 \( 和 \) 代替 $ 作为 LaTeX 吗？

您会在某些地方看到，当在 Jupyter notebook 之外使用 LaTeX 时，可以使用 \(, \) 或 \[, \] 作为分隔符。这实际上是推荐的，原因有几个，其中之一在 https://vknight.org/tex/ 中给出：

> “请注意，使用 \( 和 \) 优于 $。原因之一是它更容易让人（和机器）找到数学表达式的开始和结束。”

> 如果您想在 Jupyter notebook 中使用 \(, \) 或 \[, \] 作为数学分隔符，您需要转义 \ 并使用：\(, \) 或 \[, \] 代替。

### 2.5.8 什么是标记语言？

LaTeX 和 markdown 都是所谓的**标记语言**的例子。标记语言的另一个常见例子是 html（网页的编写方式）。标记语言是一种系统，允许我们编写内容以及注释来指定内容应如何显示。来自 https://www.markdownguide.org/getting-started/ 的这段关于 markdown 的描述适用于任何标记语言：

> “使用 Markdown 与使用所见即所得编辑器不同。在像 Microsoft Word 这样的应用程序中，您点击按钮来格式化单词和短语，更改会立即可见。Markdown 不是这样的。当您创建一个 Markdown 格式的文件时，您向文本添加 Markdown 语法以指示哪些单词和短语应该看起来不同。”

总的来说，虽然学习标记语言的所有复杂性可能需要一些时间，但它允许更高的可移植性和精确性。标记语言在复杂性上有所不同：

-   LaTeX 非常复杂，具有巨大的功能范围。
-   Markdown 设计为基础，只有几个特定的注释需要记住。

## 代数

## 3.1 引言

典型的中学课程包含代数，A-level教学大纲将其描述为：

> “代数：这是支持和表达数学推理的基本工具，并提供了一种在多种情境中进行概括的方法。”

在实践中，这通常意味着：

- 操作数值表达式；
- 操作符号表达式；
- 解方程。

你可以使用计算机来执行其中一些技巧。

> 本章涵盖：
- 操作数值和符号表达式。
- 解方程。

## 3.2 教程

为了演示计算机辅助代数的方式，在本教程中，你将解决以下两个问题：

1.  将 $\frac{1}{\sqrt{2}+1}$ 的分母有理化。
2.  考虑函数：$f(x) = 2x^2 + x + 1$：
    (a) 计算方程 $2x^2 + x + 1 = 0$ 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 $f(x)$ 图像的什么信息？
    (b) 通过配方法，证明 $f(x)$ 的最小值点是 $(-\frac{1}{4}, \frac{7}{8})$。

为此，将使用 Python 中特定的工具集合。通常，特定的工具集被分离到称为**库**的东西中。首先告诉 Python 你想使用**符号数学**的特定库：

```python
import sympy
```

这将使你能够解决问题的第一部分。创建一个变量 **expression** 并**赋值**为 $\frac{1}{\sqrt{2}+1}$。

```python
expression = 1 / (sympy.sqrt(2) + 1)
expression
```

$\frac{1}{1+\sqrt{2}}$

> 如果你将上述内容输入基本计算器，情况会不同，它会给你一个值：

```python
float(expression)
```

0.41421356237309503

sympy 库提供了多种工具，其中之一是算法化地尝试简化表达式。以下是操作方法：

```python
sympy.simplify(expression)
```

$-1+\sqrt{2}$

这意味着：

$\frac{1}{\sqrt{2}+1} = -1+\sqrt{2}$

两边同时乘以 $\sqrt{2}+1$ 得到：

$1 = \frac{1}{\sqrt{2}+1} \times (\sqrt{2}+1) = (-1+\sqrt{2}) \times (\sqrt{2}+1)$

`sympy.simplify` 命令没有提供太多关于发生了什么的见解，但你可以通过展开 $(-1 + \sqrt{2}) \times (\sqrt{2} + 1)$ 来确认上述操作。以下是操作方法：

```python
sympy.expand((-1 + sympy.sqrt(2)) * (1 + sympy.sqrt(2)))
```

1

sympy 库允许你执行基本的表达式操作。现在考虑问题的第二部分：

1.  考虑函数：$f(x) = 2x^2 + x + 1$：
2.  计算方程 $2x^2 + x + 1 = 0$ 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 $f(x)$ 图像的什么信息？
3.  通过配方法，证明 $f(x)$ 的最小值点是 $(-\frac{1}{4}, \frac{7}{8})$。

首先，将变量 `expression` 的值重新赋值为表达式：$2x^2+x+1$。

```python
x = sympy.Symbol("x")
expression = 2 * x ** 2 + x + 1
expression
```

$2x^2 + x + 1$

第一行向代码传达了 x 将是一个符号变量。

> **回顾**一下，`**` 符号是你传达指数运算的方式。

你可以立即使用它来计算判别式：

```python
sympy.discriminant(expression)
```

$-7$

现在，用数学知识来补充：如果一个二次方程的判别式为负，那么它没有实数根，并且所有值的符号与 $x^2$ 的系数相同。在本例中，系数为 $2 > 0$。通过直接创建方程来确认这一点。通过创建一个变量 `equation` 并将其赋值为具有 `lhs`（左边）和 `rhs`（右边）的方程来实现：

```python
equation = sympy.Eq(lhs=expression, rhs=0)
equation
```

$$2x^2 + x + 1 = 0$$

现在让 sympy 来解它：

```python
sympy.solveset(equation)
```

$$\left\{-\frac{1}{4} - \frac{\sqrt{7}i}{4}, -\frac{1}{4} + \frac{\sqrt{7}i}{4}\right\}$$

确实，唯一的解是虚数：这证实了 $f(x)$ 的图像是一个凸抛物线，位于 $y = 0$ 线之上。现在进行配方，以便你可以写成：

$$f(x) = a(x - b)^2 + c$$

其中 $a, b, c$ 是某些值。创建以这3个常数为值的变量，同时创建一个变量 `completed_square` 并将其赋值为一般表达式：

```python
a, b, c = sympy.Symbol("a"), sympy.Symbol("b"), sympy.Symbol("c")
completed_square = a * (x - b) ** 2 + c
completed_square
```

$$a(-b + x)^2 + c$$

展开它：

```python
sympy.expand(completed_square)
```

$$ab^2 - 2abx + ax^2 + c$$

使用 sympy 来解通过比较系数得出的各种方程：

$f(x) = 2x^2 + x + 1$

与配方法的结果。首先，你看到 $x^2$ 的系数给出了一个方程：

$a = 2$

为完整起见，写出解这个简单方程的代码：

```python
equation = sympy.Eq(a, 2)
sympy.solveset(equation, a)
```

$\{2\}$

现在将这个 $a$ 的值代入配方法表达式，并用新值更新变量：

```python
completed_square = completed_square.subs({a: 2})
completed_square
```

$c + 2(-b + x)^2$

> 这里使用了不同类型的括号：() 和 {}。这很重要，在 Python 中有特定的含义，将在未来的章节中介绍。

现在查看包含两个剩余常数的表达式：

```python
sympy.expand(completed_square)
```

$2b^2 - 4bx + c + 2x^2$

比较 $x$ 的系数得到：

$-4b = 1$

```python
equation = sympy.Eq(-4 * b, 1)
sympy.solveset(equation, b)
```

$$\left\{-\frac{1}{4}\right\}$$

将这个 $b$ 的值代回我们的表达式。注意要告诉 sympy 将 1/4 视为符号，而不是计算数值：

```python
completed_square = completed_square.subs({b: -1 / sympy.S(4)})
completed_square
```

$$c + 2\left(x + \frac{1}{4}\right)^2$$

展开它，查看包含最后一个常数的表达式：

```python
sympy.expand(completed_square)
```

$$c + 2x^2 + x + \frac{1}{8}$$

这给出了常数项的最终方程：

$$c + 1/8 = 1$$

现在使用 sympy 来找到 $c$ 的值：

```python
sympy.solveset(sympy.Eq(c + sympy.S(1) / 8, 1), c)
```

$$\left\{\frac{7}{8}\right\}$$

像之前一样代入并更新 `completed_square` 的值：

```python
completed_square = completed_square.subs({c: 7 / sympy.S(8)})
completed_square
```

$$2\left(x+\frac{1}{4}\right)^{2}+\frac{7}{8}$$

使用这个表达式表明，确实没有 $x$ 的值能使 $f(x)$ 为负，因为 $f(x)$ 是一个平方项加上一个常数。最小值出现在 $x = -1/4$ 时，此时：$f(-1/4) = 7/8$：

```python
completed_square.subs({x: -1 / sympy.S(4)})
```

$$\frac{7}{8}$$

本教程涵盖了：

- 创建符号表达式。
- 获取数值符号表达式的近似值。
- 展开和简化符号表达式。
- 创建符号方程。
- 解符号方程。
- 将值代入符号表达式。

## 3.3 操作指南

### 3.3.1 创建符号数值

要创建符号数值，请使用 `sympy.S`。

```python
sympy.S(a)
```

例如：

```python
import sympy

value = sympy.S(3)
value
```

3

如果你将符号值与非符号值组合，它将自动给出符号值：

```python
1 / value
```

$\frac{1}{3}$

### 3.3.2 获取符号表达式的数值

你可以使用 `float` 或 `int` 来获取符号值的数值：

- `float` 将给出 $\mathbb{R}$ 中的数值近似值

```python
float(x)
```

- `int` 将给出整数值

```python
int(x)
```

例如，要创建一个值为 $\frac{1}{5}$ 的符号数值变量：

```python
value = 1 / sympy.S(5)
value
```

### 3.3.3 因式分解表达式

使用 `sympy.factor` 工具对表达式进行因式分解。

```python
sympy.factor(expression)
```

例如：

```python
x = sympy.Symbol("x")
sympy.factor(x ** 2 - 9)
```

$(x - 3)(x + 3)$

### 3.3.4 展开表达式

使用 `sympy.expand` 工具展开表达式。

```python
sympy.expand(expression)
```

例如：

```python
sympy.expand((x - 3) * (x + 3))
```

$x^2 - 9$

### 3.3.5 简化表达式

使用 `sympy.simplify` 工具简化表达式。

```python
sympy.simplify(expression)
```

例如：

```python
sympy.simplify((x - 3) * (x + 3))
```

$x^2 - 9$

> 这并不总是能得到预期的（或任何）结果。有时使用 `sympy.expand` 和/或 `sympy.factor` 可能更有益。

### 3.3.6 求解方程

使用 `sympy.solveset` 工具求解方程。它接受两个输入值。第一个是：

- 需要求根的表达式
- 或一个方程

第二个是你想要求解的变量。

### 用法

```python
sympy.solveset(equation, variable)
```

以下是如何使用 sympy 求解一般二次方程的根：

$ax^2 + bx + c$

### Jupyter 输入

```python
a = sympy.Symbol("a")
b = sympy.Symbol("b")
c = sympy.Symbol("c")
quadratic = a * x ** 2 + b * x + c
sympy.solveset(quadratic, x)
```

$\left\{ -\frac{b}{2a} - \frac{\sqrt{-4ac + b^2}}{2a}, -\frac{b}{2a} + \frac{\sqrt{-4ac + b^2}}{2a} \right\}$

以下是求解同一个方程，但不是对 $x$ 求解，而是对 $b$ 求解：

### Jupyter 输入

```python
sympy.solveset(quadratic, b)
```

$\left\{ -\frac{ax^2 + c}{x} \right\}$

然而，更清晰的做法是明确写出要解的方程：

### Jupyter 输入

```python
equation = sympy.Eq(a * x ** 2 + b * x + c, 0)
sympy.solveset(equation, x)
```

$\left\{ -\frac{b}{2a} - \frac{\sqrt{-4ac + b^2}}{2a}, -\frac{b}{2a} + \frac{\sqrt{-4ac + b^2}}{2a} \right\}$

### 3.3.7 将值代入表达式

给定一个 sympy 表达式，可以使用 `.subs()` 工具将值代入其中。

```python
expression.subs({variable: value})
```

可以一次传递多个变量。例如，将 $a, b, c$ 的值代入二次表达式：

```python
quadratic = a * x ** 2 + b * x + c
quadratic.subs({a: 1, b: sympy.S(7) / 8, c: 0})
```

$x^2 + \frac{7x}{8}$

## 3.4 练习

如果你不确定如何操作，请查看“操作指南”部分。

1. 简化以下表达式。
    (a) $\frac{3}{\sqrt{3}}$
    (b) $\frac{2^{78}}{2^{12}2^{-32}}$
    (c) $8^0$
    (d) $a^4b^{-2} + a^3b^2 + a^4b^0$
2. 求解以下方程。
    (a) $x + 3 = -1$
    (b) $3x^2 - 2x = 5$
    (c) $x(x - 1)(x + 3) = 0$
    (d) $4x^3 + 7x - 24 = 1$
3. 考虑方程：$x^2 + 4 - y = \frac{1}{y}$。
    (a) 求此方程关于 $x$ 的解。
    (b) 当 $y = 5$ 时，求得具体解。用两种方法完成：将值代入你的方程，以及将值代入你的解。
4. 考虑：$f(x) = 4x^2 + 16x + 25$
    (a) 计算方程 $4x^2 + 16x + 25 = 0$ 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 $f(x)$ 图像的什么信息？
    (b) 通过配方法，证明 $f(x)$ 的最小点是 $(-2, 9)$。
5. 考虑：$f(x) = -3x^2 + 24x - 97$
    (a) 计算方程 $-3x^2 + 24x - 97 = 0$ 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 $f(x)$ 图像的什么信息？
    (b) 通过配方法，证明 $f(x)$ 的最大点是 $(4, -49)$。
6. 考虑函数 $f(x) = x^2 + ax + b$。
    (a) 已知 $f(0) = 0$ 且 $f(3) = 0$，求出 $a$ 和 $b$ 的值。
    (b) 通过配方法，确认 $f(x)$ 的图像关于直线 $x = \frac{3}{2}$ 对称。

## 3.5 补充信息

### 3.5.1 为什么有些代码在单独的库中？

当你运行 `import sympy` 命令时，你是在告诉 Python 你想使用一组特定的工具。你将在本书中看到更多这样的例子。将代码放在库中的一个优点是，Python 只使用所需的部分会更高效。Python 库有两种类型：

- 那些是所谓“标准库”一部分的：这些是 Python 本身的一部分。
- 那些完全独立的：sympy 就是这样一个例子。

这种分离使得工具的开发可以相互独立。sympy 的开发者不需要与 Python 的开发者协调来发布软件的新版本。

### 3.5.2 为什么我需要使用 sympy？

sympy 是用于符号数学的库。还有其他 Python 库可以在 Python 中进行数学运算。例如，计算以下表达式的值：

$$(\sqrt{2} + 2)^2 - 2$$

你可以使用 `math` 库（用于平方根工具）来计算：

```python
import math

(math.sqrt(2) + 2) ** 2 - 2
```

9.65685424949238

你也可以利用你根本不需要平方根工具这一事实：

$$(\sqrt{2} + 2)^2 - 2 = (2^{1/2} + 2)^2 - 2$$

```python
(2 ** (1 / 2) + 2) ** 2 - 2
```

9.65685424949238

你会看到在这两种情况下，你都得到了一个数值，看起来精确到小数点后 14 位。然而，这**不是**该表达式的精确值。表达式的精确值需要通过符号计算来获得：

```python
import sympy

expression = (sympy.sqrt(2) + 2) ** 2 - 2
sympy.expand(expression)
```

4 + 4√2

这是 sympy 成为数学家有效工具的一个例子。本章中看到的另一个例子是能够计算完全没有数值的表达式：

```python
a = sympy.Symbol("a")
b = sympy.Symbol("b")
sympy.factor(a ** 2 - b ** 2)
```

(a - b)(a + b)

### 3.5.3 为什么我有时会看到 `from sympy import *`？

有许多资源可供你学习使用 sympy。在某些情况下，你不会看到 `import sympy`，而是会看到 `from sympy import *`。**这不是一个好的做法。** 这样做会将 sympy 内部的所有工具与你可用的所有其他工具放在同一级别。这样做的问题是它不再使你的代码清晰。一个例子是三角函数。这些函数存在于多个库中：

```python
import math
```

```python
import sympy
```

```python
sympy.cos(0)
```

1

```python
math.cos(0)
```

1.0

其中一个工具允许你进行精确计算：

```python
sympy.cos(sympy.pi / 4)
```

$\frac{\sqrt{2}}{2}$

```python
math.cos(math.pi / 4)
```

0.7071067811865476

如果你选择使用 `from sympy import *` 导入所有功能，那么你无法立即分辨出你正在使用哪个函数（除非从其输出判断）：

```python
from sympy import *
```

```python
from math import *
```

```python
cos(pi / 4)
```

0.7071067811865476

在这种情况下，第二次导入覆盖了第一次导入。

> **永远不建议使用** `import *`，这会使你的代码清晰度降低，并且当你的代码不清晰时，你更容易犯错。

### 3.5.4 如何从 `sympy.solveset` 的输出中提取解？

在某些情况下，你可能希望直接访问解集中的项目。例如，考虑方程 $(x - 1)(x - 2) = 0$。

```python
import sympy

x = sympy.Symbol("x")
expression = (x - 1) * (x - 2)
equation = sympy.Eq(expression, 0)
set_of_solutions = sympy.solveset(equation, x)
set_of_solutions
```

{1, 2}

`set_of_solutions` 的值是方程解的**集合**。如果你想直接访问它们，可以使用以下方法：

### 3.5.5 为什么我有时会看到 `import sympy as sym`？

在一些资料中，你会看到人们使用 `import sympy as sym` 而不是 `import sympy`。这被称为**别名**。这种做法很常见，它利用了 Python 可以在导入库的同时为其指定一个别名/昵称的特性：

```
import <library> as <nickname>
```

因此，对于 sympy，你可以使用：

```
import sympy as sym

sym.cos(sym.pi / 4)
```

$$\frac{\sqrt{2}}{2}$$

没有任何规定阻止你使用任何你想要的别名：

```
import sympy as a_poor_name_choice

a_poor_name_choice.cos(a_poor_name_choice.pi / 4)
```

$$\frac{\sqrt{2}}{2}$$

> **重要**的是，在使用别名时，要遵循公认的命名约定。对于 sympy，公认的约定确实是 `import sympy as sym`。

## 微积分

A-level 教学大纲将微积分描述为：

> “微积分：这是一个基本要素，它描述了动态情况下的变化，并强调了函数与图形之间的联系。”

在实践中，这通常意味着：

- 函数的求导；
- 函数的积分；
- 函数的极限。

在这里，你将看到如何指示计算机执行这些技术。

> 在本章中，你将学习：
- 求函数的极限。
- 对函数求导。
- 计算定积分和不定积分。

## 4.1 教程

你将使用计算机辅助解决以下技术问题：
考虑函数 $f(x) = \frac{24x(a-4x)+2(a-bx)(b-4x)}{(b-4x)^4}$

1.  已知 $\frac{df}{dx}|_{x=0} = 0$，$\frac{d^2f}{dx^2}|_{x=0} = -1$ 且 $b > 0$，求 $a$ 和 $b$ 的值。
2.  对于特定的 $a$ 和 $b$ 值，求：
    (a) $\lim_{x\to 0} f(x)$；
    (b) $\lim_{x\to \infty} f(x)$；
    (c) $\int f(x)dx$；
    (d) $\int_5^{20} f(x)dx$。

你将再次使用 sympy 库来完成此任务。你将首先创建一个变量表达式，其值为 $f(x)$ 的表达式：

```python
import sympy as sym

x = sym.Symbol("x")
a = sym.Symbol("a")
b = sym.Symbol("b")
expression = (24 * x * (a - 4 * x) + 2 * (a - 8 * x) * (b - 4 * x)) / ((b - 4 * x) ** 4)
expression
```

$$\frac{24x(a-4x)+(2a-16x)(b-4x)}{(b-4x)^4}$$

你将使用 `sympy.diff` 来计算导数。此工具接受两个输入：

-   第一个是你要求导的表达式。本质上，这是 $\frac{df}{dx}$ 的分子。
-   第二个是你对其求导的变量。这是 $\frac{df}{dx}$ 的分母。

你已经导入了 `import sympy as sym`，所以你将编写 `sym.diff`：

```python
derivative = sym.diff(expression, x)
derivative
```

$$\frac{16a-16b-64x}{(b-4x)^4} + \frac{16 \cdot (24x(a-4x)+(2a-16x)(b-4x))}{(b-4x)^5}$$

对其进行因式分解，使其更清晰一些：

```python
sym.factor(derivative)
```

$$\frac{16(-3ab-12ax+b^2+16bx+16x^2)}{(-b+4x)^5}$$

现在你将创建第一个方程，该方程是通过将 $x=0$ 代入导数值并令其等于 0 得到的：

```python
first_equation = sym.Eq(derivative.subs({x: 0}), 0)
first_equation
```

$$\frac{32a}{b^4} + \frac{16a - 16b}{b^4} = 0$$

对该方程进行因式分解：

```python
sym.factor(first_equation)
```

$$\frac{16 \cdot (3a - b)}{b^4} = 0$$

现在你将创建第二个方程，将 $x = 0$ 代入二阶导数值。通过向 sym.diff 传递第三个（可选）输入来计算二阶导数：

```python
second_derivative = sym.diff(expression, x, 2)
second_derivative
```

$$64 \left( -1 - \frac{8(-a+b+4x)}{b-4x} + \frac{10 \cdot (12x(a-4x)+(a-8x)(b-4x))}{(b-4x)^2} \right) \over (b-4x)^4$$

将此表达式等于 $-1$：

```python
second_equation = sym.Eq(second_derivative.subs({x: 0}), -1)
second_equation
```

$$\frac{64 \cdot \left( \frac{10a}{b} - 1 - \frac{8(-a+b)}{b} \right)}{b^4} = -1$$

现在解第一个方程以获得 $a$ 的值：

```python
sym.solveset(first_equation, a)
```

$$\left\{\frac{b}{3}\right\}$$

现在将该值代入 $a$ 并解第二个方程求 $b$：

```python
second_equation = second_equation.subs({a: b / 3})
second_equation
```

$$-\frac{192}{b^4} = -1$$

```python
sym.solveset(second_equation, b)
```

$$\left\{-2\sqrt{2} \cdot \sqrt[4]{3}, 2\sqrt{2} \cdot \sqrt[4]{3}, -2\sqrt{2} \cdot \sqrt[4]{3}i, 2\sqrt{2} \cdot \sqrt[4]{3}i\right\}$$

回顾题目，你知道 $b > 0$，因此 $b = 2\sqrt{2}\sqrt[4]{3}$ 且 $a = \frac{2\sqrt{2}\sqrt[4]{3}}{3}$。你将把这些值代回并完成问题：

```python
expression = expression.subs(
    {
        a: 2 * sym.sqrt(2) * sym.root(3, 4) / 3,
        b: 2 * sym.sqrt(2) * sym.root(3, 4),
    }
)
expression
```

$$\frac{24x\left(-4x + \frac{2\sqrt{2}\cdot\sqrt[4]{3}}{3}\right) + \left(-16x + \frac{4\sqrt{2}\cdot\sqrt[4]{3}}{3}\right)\left(-4x + 2\sqrt{2}\cdot\sqrt[4]{3}\right)}{\left(-4x + 2\sqrt{2}\cdot\sqrt[4]{3}\right)^4}$$

你正在使用 `sym.root` 命令来表示通用的 $n$ 次方根。你可以确认这一点：

```python
sym.diff(expression, x).subs({x: 0})
```

0

```python
sym.diff(expression, x, 2).subs({x: 0})
```

-1

现在你将使用 `sym.limit` 计算极限，它接受三个输入：

-   你要求极限的表达式。
-   正在变化的变量。
-   变量趋近的值。

```python
sym.limit(expression, x, 0)
```

$\frac{\sqrt{3}}{36}$

```python
sym.limit(expression, x, sym.oo)
```

0

现在你将使用 `sympy.integrate` 计算**不定**积分。此工具接受两个输入：

-   第一个是你要求积分的表达式。这是 $\int_a^b f dx$ 中的 $f$。
-   第二个是计算积分所需的剩余信息：$x$。

```python
sym.factor(sym.integrate(expression, x))
```

$$\frac{x \left(6 x - \sqrt{2} \cdot \sqrt[4]{3}\right)}{12 \cdot \left(4 x^{3} - 6 \sqrt{2} \cdot \sqrt[4]{3} x^{2} + 6 \sqrt{3} x - \sqrt{2} \cdot 3^{\frac{3}{4}}\right)}$$

如果你想计算**定**积分，那么你需要传递一个元组，其中包含作为积分上下限的变量，而不是单个变量：

```python
sym.factor(sym.integrate(expression, (x, 5, 20)))
```

$$-\frac{5 \left(-5000 \sqrt{2} \cdot \sqrt[4]{3} - 1200 \sqrt{3} + 75 \sqrt{2} \cdot 3^{\frac{3}{4}} + 119997\right)}{2 \left(-32000 - 120 \sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 2400 \sqrt{2} \cdot \sqrt[4]{3}\right) \left(-500 - 30 \sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 150 \sqrt{2} \cdot \sqrt[4]{3}\right)}$$

> 本教程涵盖了：
*   简化有理商；
*   对符号表达式求导；
*   求解代数方程。

## 4.2 操作指南

### 4.2.1 计算表达式的导数。

你可以使用 `sympy.diff` 来计算表达式的导数，它接受一个表达式、一个变量和一个阶数。

```
用法
1 sympy.diff(expression, variable, degree=1)
```

阶数的默认值为 1。例如，计算 $\frac{d\left(4 x^{3}+2 x+1\right)}{d x}$：

### 4.2.2 计算表达式的不定积分

你可以使用 `sympy.integrate` 来计算表达式的不定积分，该函数接受一个表达式和一个变量作为参数。

```python
sympy.integrate(expression, variable)
```

例如，计算 $\int 4x^3 + 2x + 1dx$：

```python
sym.integrate(expression, x)
```

$x^4 + x^2 + x$

### 4.2.3 计算表达式的定积分

你可以使用 `sympy.integrate` 来计算表达式的定积分。第一个参数是表达式，但第二个参数不是传递一个变量，而是传递一个包含变量以及积分上下限的元组。

```
用法
1 sympy.integrate(expression, (variable, lower_bound, upper_bound))
```

例如，计算 $\int_{0}^{4} 4x^3 + 2x + 1dx$：

```
Jupyter 输入
1 sym.integrate(expression, (x, 0, 4))
```

276

## 4.2.4 使用 $\infty$

在 sympy 中，你可以使用 `sym.oo` 来表示 $\infty$：

```
用法
1 sympy.oo
```

例如：

```
Jupyter 输入
1 sym.oo
```

$\infty$

### 4.2.5 计算表达式的极限

你可以使用 `sympy.limit` 来计算极限。第一个参数是表达式，然后是变量，最后是变量趋近的表达式。

```
用法
1 sympy.limit(expression, variable, value)
```

例如，计算 $\lim_{h \to 0} \frac{4x^3+2x+1-4(x-h)^3-2(x-h)-1}{h}$：

```python
h = sym.Symbol("h")
expression = (4 * x ** 3 + 2 * x + 1 - 4 * (x - h) ** 3 - 2 * (x - h) - 1) / h
sym.limit(expression, h, 0)
```

$12x^2 + 2$

## 4.3 练习

1.  对于以下每个函数，计算 $\frac{df}{dx}$、$\frac{d^2f}{dx^2}$ 和 $\int f(x)dx$。
    (a) $f(x) = x$
    (b) $f(x) = x^{\frac{1}{3}}$
    (c) $f(x) = 2x(x - 3)(\sin(x) - 5)$
    (d) $f(x) = 3x^3 + 6\sqrt{x} + 3$

2.  考虑函数 $f(x) = 2x + 1$。通过**从第一性原理出发**进行微分，证明 $f'(x) = 2$。

3.  考虑某个三次函数 $f(x)$ 的二阶导数 $f''(x) = 6x + 4$。
    (a) 求 $f'(x)$
    (b) 已知 $f(0) = 10$ 且 $f(1) = 13$，求 $f(x)$。
    (c) 求 $f(x)$ 的所有驻点并判断其性质。

4.  考虑函数 $f(x) = \frac{2}{3}x^3 + bx^2 + 2x + 3$，其中 $b$ 是某个待定系数。
    (a) 求 $f'(x)$ 和 $f''(x)$。
    (b) 已知 $f(x)$ 在 $x = 2$ 处有一个驻点。利用此信息求 $b$。
    (c) 求另一个驻点的坐标。
    (d) 判断所有驻点的性质。

5.  考虑函数 $f(x) = -x^2 + 4x + 4$ 和 $g(x) = 3x^2 - 2x - 2$。
    (a) 创建一个变量 `turning_points`，其值为 $f(x)$ 的拐点。
    (b) 创建一个变量 `intersection_points`，其值为 $f(x)$ 和 $g(x)$ 的交点。
    (c) 利用你在 b 部分的答案，计算 $f$ 和 $g$ 之间区域的面积。将此值赋给变量 `area_betyouen`。

## 4.4 补充信息

### 4.4.1 如何绘制函数图像

可以使用 `sympy.plot` 函数来绘制函数图像：

# 用法

```
sympy.plot(expression)
```

例如，以下是 $f(x) = x^2 + 3x + 1$ 的图像：

# Jupyter 输入

```python
import sympy as sym

x = sym.Symbol("x")
sym.plot(x ** 2 + 3 * x + 1)
```

![](img/f23ddd09adb792a043b70e73c01feaa1_70_0.png)

可以指定 $x$ 的范围并与其他绘图结合：

# Jupyter 输入

```python
sym.plot(x ** 2 + 3 * x + 1, xlim=(-5, 5))
```

![](img/f23ddd09adb792a043b70e73c01feaa1_71_0.png)

**如果你想快速查看一个函数，这种绘图方法很好，但不推荐使用。** 主要的 Python 绘图库叫做 matplotlib，在本书的在线版本中有专门章节介绍。

# 矩阵

矩阵是被称为线性代数的数学领域的基本构建块。矩阵的字典定义是：

> > “一组数字或其他符号排列成矩形，可以作为一个整体来解决特定的数学问题。”

所指的特定数学问题通常对应于求解大型线性方程组。然而，它们本身已经成为一个研究领域，操作矩阵通常对应于：

- 计算矩阵的行列式
- 计算矩阵的逆

在这里，你将看到如何指示计算机执行这些技术。在本章中，你将涵盖：

- 创建矩阵。
- 操作矩阵。
- 使用矩阵求解线性方程组。

## 5.1 教程

你将使用计算机来协助处理技术方面的问题，以解决以下问题：

矩阵 $A$ 由 $A = \begin{pmatrix} a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & 2 \end{pmatrix}$ 给出。

1.  求 $A$ 的行列式
2.  由此求出使 $A$ 为奇异矩阵的 $a$ 值。
3.  对于以下 $a$ 值，在可能的情况下求出 $A^{-1}$ 并通过计算 $AA^{-1}$ 来确认结果：
    (a) $a = 0$;
    (b) $a = 1$;
    (c) $a = 2$;
    (d) $a = 3$.

你将再次使用 sympy 库来完成此操作。你将从定义矩阵 $A$ 开始：

```python
import sympy as sym

a = sym.Symbol("a")
A = sym.Matrix([[a, 1, 1], [1, a, 1], [1, 1, 2]])
```

现在你可以创建一个变量并将其赋值为 $A$ 的行列式：

```python
determinant = A.det()
determinant
```

$2a^2 - 2a$

如果矩阵的行列式为 0，则该矩阵是奇异的。你可以找到发生这种情况的 $a$ 值：

```python
sym.solveset(determinant, a)
```

$\{0, 1\}$

因此，对于 $a \in \{0, 1\}$，无法找到 $A$ 的逆矩阵。然而，对于 $a = 2$：

```python
A.subs({a: 2})
```

$\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$

```python
A.subs({a: 2}).inv()
```

$$\begin{bmatrix} \frac{3}{4} & -\frac{1}{4} & -\frac{1}{4} \\ -\frac{1}{4} & \frac{3}{4} & -\frac{1}{4} \\ -\frac{1}{4} & -\frac{1}{4} & \frac{3}{4} \end{bmatrix}$$

要执行矩阵乘法，你使用 @ 符号：

```python
A.subs({a: 2}).inv() @ A.subs({a: 2})
```

$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

对于 $a = 3$：

```python
A.subs({a: 3}).inv()
```

$$\begin{bmatrix} \frac{5}{12} & -\frac{1}{12} & -\frac{1}{6} \\ -\frac{1}{12} & \frac{5}{12} & -\frac{1}{6} \\ -\frac{1}{6} & -\frac{1}{6} & \frac{2}{3} \end{bmatrix}$$

```python
A.subs({a: 3}).inv() @ A.subs({a: 3})
```

$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

在本教程中，你已经：

- 创建了一个矩阵；
- 计算了矩阵的行列式；
- 在矩阵中替换了值；以及
- 求了矩阵的逆。

## 5.2 操作指南

### 5.2.1 创建矩阵

你可以使用 `sympy.Matrix` 工具来创建矩阵。将其与嵌套的方括号 [] 结合使用，使每一行也位于方括号内。

```
用法
1 sympy.Matrix([[values]])
```

例如，以下代码创建矩阵：

$$B = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{pmatrix}$$

```
Jupyter 输入
1 import sympy as sym
2 
3 B = sym.Matrix([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
4 B
```

$$\begin{bmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{bmatrix}$$

> 只要未完成的行以开括号结尾，就可以用更易读的方式编写代码：

```python
B = sym.Matrix(
    [
        [1, 2, 3, 4],
        [5, 6, 7, 8],
        [9, 10, 11, 12],
    ]
)
```

### 5.2.2 计算矩阵的行列式

要计算矩阵的行列式，请使用 `.det` 工具。

```python
matrix = sympy.Matrix([values])
matrix.det()
```

例如，以下矩阵的行列式：

$$\begin{pmatrix} 1 & 5 \\ 5 & 1 \end{pmatrix}$$

```python
matrix = sym.Matrix([[1, 5], [5, 1]])
matrix.det()
```

### 5.2.3 计算矩阵的逆

要计算矩阵的逆，请使用 `.inv` 工具。

```python
matrix = sympy.Matrix([values])
matrix.inv()
```

例如，计算以下矩阵的逆：

$$\begin{pmatrix} 1/2 & 1 \\ 5 & 0 \end{pmatrix}$$

### 5.2.4 标量乘矩阵

要将矩阵乘以标量，请使用 `*` 运算符。例如，将以下矩阵乘以 6：

$$\begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix}$$

```python
matrix = sym.Matrix([[sym.S(1) / 5, 1], [1, 1]])
6 * matrix
```

$$\begin{bmatrix} \frac{6}{5} & 6 \\ 6 & 6 \end{bmatrix}$$

### 5.2.5 矩阵相加

要将矩阵相加，请使用 `+` 运算符。例如，计算：

$$\begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix} + \begin{pmatrix} 4/5 & 0 \\ 0 & 0 \end{pmatrix}$$

```python
matrix = sym.Matrix([[sym.S(1) / 5, 1], [1, 1]])
other_matrix = sym.Matrix([[sym.S(4) / 5, 0], [0, 0]])
matrix + other_matrix
```

$$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$$

### 5.2.6 矩阵相乘

要将矩阵相乘，请使用 `@` 运算符。例如，计算：

$$\begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 4/5 & 0 \\ 0 & 0 \end{pmatrix}$$

```python
matrix @ other_matrix
```

$$\begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix}$$

### 5.2.7 创建向量

向量本质上是只有一行或一列的矩阵。例如，创建向量：

$$\begin{pmatrix} 3 \\ 2 \\ 1 \end{pmatrix}$$

```python
vector = sym.Matrix([[3], [2], [1]])
vector
```

$$\begin{bmatrix} 3 \\ 2 \\ 1 \end{bmatrix}$$

### 5.2.8 求解线性方程组

要求解一个可以用矩阵形式表示的给定线性方程组，请创建相应的矩阵和向量。例如，求解以下方程组：

$$\begin{aligned} x + 2y &= 3 \\ 3x + y + 2z &= 4 \\ -y + z &= 1 \end{aligned}$$

```python
A = sym.Matrix([[1, 2, 0], [3, 1, 2], [0, -1, 1]])
b = sym.Matrix([[3], [4], [1]])
A.inv() @ b
```

$$\begin{bmatrix} -\frac{5}{3} \\ \frac{7}{3} \\ \frac{10}{3} \end{bmatrix}$$

## 5.3 练习

1.  求以下矩阵的行列式和逆矩阵：

    (a) $A = \begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix}$

    (b) $B = \begin{pmatrix} 1/5 & 1 & 5 \\ 3 & 1 & 6 \\ 1 & 2 & 1 \end{pmatrix}$

    (c) $C = \begin{pmatrix} 1/5 & 5 & 5 \\ 3 & 1 & 7 \\ a & b & c \end{pmatrix}$

2.  计算以下表达式：

    (a) $500 \begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix}$

    (b) $\pi \begin{pmatrix} 1/\pi & 2\pi \\ 3/\pi & 1 \end{pmatrix}$

    (c) $500 \begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix} + \pi \begin{pmatrix} 1/\pi & 2\pi \\ 3/\pi & 1 \end{pmatrix}$

    (d) $500 \begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1/\pi & 2\pi \\ 3/\pi & 1 \end{pmatrix}$

3.  矩阵 $A$ 由 $A = \begin{pmatrix} a & 4 & 2 \\ 1 & a & 0 \\ 1 & 2 & 1 \end{pmatrix}$ 给出。

    (a) 求 $A$ 的行列式。

    (b) 进而求出使 $A$ 为奇异矩阵的 $a$ 值。

    (c) 说明在每种情况下，联立方程组

    $$\begin{aligned} ax + 4y + 2z &= 3a \\ x + ay &= 1 \\ x + 2y + z &= 3 \end{aligned}$$

    i. $a = 3$
    ii. $a = 2$
    是否有解，并简要说明理由。

4.  矩阵 $D$ 由 $D = \begin{pmatrix} a & 2 & 0 \\ 3 & 1 & 2 \\ 0 & -1 & 1 \end{pmatrix}$ 给出，其中 $a \neq 2$。

    (a) 求 $D^{-1}$。
    (b) 进而或用其他方法求解方程组：
    $$ax + 2y = 3$$
    $$3x + y + 2z = 4$$
    $$-y + z = 1$$

## 5.4 补充信息

### 5.4.1 为什么本书不讨论代码注释？

在 Python 中，可以使用 `#` 符号编写被忽略的语句。这会创建所谓的“注释”。例如：

```python
import sympy as sym  # Importing the sympy library using an alias
```

像这样的注释通常不会增加代码的可读性。事实上，它们可能会降低代码的可读性，甚至更糟，造成混淆 [4]。

在本书的这一部分，实际上不需要这样的注释，因为你主要使用的是文档齐全的工具。此外，使用 Jupyter notebooks 时，通过在代码旁添加散文而不是使用简短的内联注释，可以大大提高代码的可读性。

这并不意味着代码的可读性不重要。

> 能够阅读和理解编写的代码很重要。

在第 12 章中，你将开始编写函数，重点将放在代码的可读性和文档编写（与注释相对）上。将具体讨论使用一种称为 **docstring** 的工具而不是注释。

在第 15 章和第 17 章中，有关于如何确保代码可读和易懂的更多信息。

### 5.4.2 为什么矩阵乘法使用 @ 而不是 *？

使用 sympy，实际上可以使用 `*` 运算符进行矩阵乘法：

```python
import sympy as sym

matrix = sym.Matrix([[sym.S(1) / 5, 1], [1, 1]])
other_matrix = sym.Matrix([[sym.S(4) / 5, 0], [0, 0]])
matrix * other_matrix
```

$$\begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix}$$

然而，还有其他可用于线性代数的库，在这些库中，`*` 不执行矩阵乘法，而是执行逐元素乘法。因此，为了清晰起见，最好在整个过程中使用 `@`。

### 5.4.3 Numpy 是一个可用于线性代数的库吗？

numpy 是 Python 生态系统中最流行和最重要的库之一。事实上，它是进行线性代数运算的最佳库，因为它计算效率高，**然而**，它不能处理符号变量，这就是为什么你在这里学习如何使用 Sympy。本书的在线版本中有一章介绍了 numpy。

# 组合数学

组合数学是研究特定有限集合的数学领域。在很多情况下，这归结为计数问题，数学家通常通过组合和排列首次接触到它。计算机在执行此操作时很有用，因为它们可用于生成所考虑的有限集合。你基本上可以“手动”（使用计算机）计数来验证理论结果。

> 在本章中，你将涵盖：
* 生成对应于排列和/或组合的元素配置。
* 计算这些配置的数量。
* 直接计算 $^nC_i = \binom{n}{i}$。
* 直接计算 $^nP_i$。

## 6.1 教程

你将使用计算机解决以下问题，以说明如何使用计算机解决组合问题：

数字 1、2、3、4 和 5 以随机顺序排列，形成一个五位数。

1.  可以形成多少个不同的五位数？
2.  有多少个不同的五位数是：
    (a) 奇数
    (b) 小于 23000

首先，你将获取这 5 个数字。Python 有一个名为 `range` 的工具，可以直接给出从一个给定界限到另一个界限的整数：

```python
digits = range(1, 6)
digits
```

```
range(1, 6)
```

目前，这只是生成从 1 到 5 的整数的指令（6 是严格上界）。你可以使用 `tuple` 工具将其转换为元组：

```python
tuple(range(1, 6))
```

```
(1, 2, 3, 4, 5)
```

问题要求的是该集合的所有大小为 5 的排列。主要工具是一个专门设计用于以不同方式迭代对象的库：`itertools`。

```python
import itertools

permutations = itertools.permutations(digits)
permutations
```

```
<itertools.permutations at 0x103a548b0>
```

这又只是一组指令，要查看实际的排列，你需要将其转换为元组。你将覆盖 `permutations` 的值，使其不是指令而是所有排列的实际元组：

```python
permutations = tuple(permutations)
permutations
```

```
((1, 2, 3, 4, 5),
(1, 2, 3, 5, 4),
(1, 2, 4, 3, 5),
(1, 2, 4, 5, 3),
...
(5, 4, 2, 3, 1),
(5, 4, 3, 1, 2),
(5, 4, 3, 2, 1))
```

现在要回答问题，你需要找出该元组中有多少个元组。你可以使用 Python 的 `len` 工具来完成，它返回某物的长度：

```python
len(permutations)
```

```
120
```

你可以确认这是正确的，因为你知道排列这些数字有 5! 种方式。`math` 库有一个 `factorial` 工具：

```python
import math

math.factorial(5)
```

```
120
```

为了找出有多少个五位数是奇数，你将计算以下求和：

$\sum_{\pi \in \Pi} \pi_5 \mod 2$

其中 $\Pi$ 是排列的集合，$\pi_5$ 表示排列的第 5 个（也是最后一个）元素。例如，如果 $\Pi$ 的第一个元素是 $(1, 2, 3, 4, 5)$，那么 $\pi_5 = 5$ 且 $5 \mod 2 = 1$。为此，你使用 python 中的 `sum` 工具以及 for 和 in 表达式。你还使用 `[4]` 访问给定排列的第 5 个元素（第一个元素的索引为 0，所以第 5 个的索引为 4）：

```python
sum(permutation[4] % 2 for permutation in permutations)
```

```
72
```

你也可以从理论上检查这一点，对于一个给定的元组，其最后一位数字为奇数有三种有效选择：1、3 和 5。对于每种情况，其余数字有四种选择：

```python
math.factorial(4) * 3
```

```
72
```

要计算小于或等于23000的数字位数，你需要计算一个类似的求和，但使用`<=`运算符，并将数字元组转换为十进制数：

$$(\pi_1, \pi_2, \pi_3, \pi_4, \pi_5) \rightarrow \pi_1 10^4 + \pi_2 10^3 + \pi_3 10^2 + \pi_4 10 + \pi_5$$

因此，你需要计算以下求和：

$$\sum_{\pi \in \Pi \text{ if } \pi_1 10^4 + \pi_2 10^3 + \pi_3 10^2 + \pi_4 10 + \pi_5 \leq 23000} 1$$

```python
sum(
    1
    for permutation in permutations
    if permutation[0] * 10 ** 4
    + permutation[1] * 10 ** 3
    + permutation[2] * 10 ** 2
    + permutation[3] * 10
    + permutation[4]
    <= 23000
)
```

30

你也可以从理论上再次确认，对于一个给定的元组要小于23000，只有当第一位数字是1或2时才有可能：

- 如果是1，那么其他4个数字的任何4!种排列都是有效的；
- 如果是2，那么第二位数字必须是1，其他3个数字的任何3!种排列都是有效的。

```python
(math.factorial(4) + math.factorial(3))
```

30

> 在本教程中，你已经
- 创建了给定元组的排列；
- 创建了遵循给定条件的给定元组的排列；
- 计算了存在多少种排列；以及
- 直接计算了排列的期望数量。

## 6.2 操作指南

### 6.2.1 创建元组

要创建一个元组，即一个不可更改的有序对象集合，请使用`()`括号。

```python
collection = (value_1, value_2, value_3, ..., value_n)
```

例如：

```python
basket = ("Bread", "Biscuits", "Coffee")
basket
```

('Bread', 'Biscuits', 'Coffee')

### 6.2.2 如何访问元组中的特定元素

如果需要，你可以使用`[]`括号访问集合的元素。第一个元素的索引为0：

```python
tuple[index]
```

例如：

```python
basket[1]
```

'Biscuits'

### 6.2.3 创建布尔变量

布尔变量有两个值之一：`True`或`False`。
要创建布尔变量，你可以使用以下一些方法：

- 相等性：`value == other_value`
- 不等性：`value != other_value`
- 严格小于：`value < other_value`
- 小于或等于：`value <= other_value`
- 包含：`value in iterable`

这只是可用运算符的一个子集。例如：

```python
value = 5
other_value = 10

value == other_value
```

False

```python
value != other_value
```

True

```python
value <= other_value
```

True

```python
value < value
```

False

```python
value <= value
```

True

```python
value in (1, 2, 4, 19)
```

False

也可以组合布尔值来创建新的布尔值：

- 与：`first_boolean and second_boolean`
- 或：`first_boolean or second_boolean`
- 非：`not boolean`

```python
# Jupyter input
True and True
```

True

```python
# Jupyter input
False and True
```

False

```python
# Jupyter input
True or False
```

True

```python
# Jupyter input
False or False
```

False

```python
# Jupyter input
not True
```

False

```python
not False
```

True

### 6.2.4 创建具有给定项目数量的可迭代对象

`range`工具提供给定数量的整数。

```python
range(number_of_integers)
```

例如：

```python
tuple(range(10))
```

(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

`range(N)`给出从0到N - 1（包含）的整数。
也可以传递两个值作为输入，以便有不同的下界：

```python
tuple(range(4, 10))
```

(4, 5, 6, 7, 8, 9)

也可以传递第三个值作为步长：

```python
tuple(range(4, 10, 3))
```

(4, 7)

### 6.2.5 创建给定元素集的排列

Python的`itertools`库有一个`permutations`工具，它将生成给定集合的所有排列。

**用法**

```python
itertools.permutations(iterable)
```

**Jupyter输入**

```python
import itertools

basket = ("Bread", "Biscuits", "Coffee")
tuple(itertools.permutations(basket))
```

(('Bread', 'Biscuits', 'Coffee'),
('Bread', 'Coffee', 'Biscuits'),
('Biscuits', 'Bread', 'Coffee'),
('Biscuits', 'Coffee', 'Bread'),
('Coffee', 'Bread', 'Biscuits'),
('Coffee', 'Biscuits', 'Bread'))

可以将大小限制为仅为大小为r的排列：

**Jupyter输入**

```python
tuple(itertools.permutations(basket, r=2))
```

(('Bread', 'Biscuits'),
('Bread', 'Coffee'),
('Biscuits', 'Bread'),
('Biscuits', 'Coffee'),
('Coffee', 'Bread'),
('Coffee', 'Biscuits'))

### 6.2.6 创建给定元素集的组合

Python的`itertools`库有一个`combinations`工具，它将生成给定集合的所有大小为r的组合：

**用法**

```python
itertools.combinations(iterable, r)
```

例如：

```python
basket = ("Bread", "Biscuits", "Coffee")
tuple(itertools.combinations(basket, r=2))
```

(('Bread', 'Biscuits'), ('Bread', 'Coffee'), ('Biscuits', 'Coffee'))

组合不关心顺序，因此默认生成的组合是排序的。

### 6.2.7 对可迭代对象中的项目求和

你可以使用`sum`工具计算可迭代对象中项目的总和：

```python
sum((1, 2, 3))
```

6

你也可以直接使用`sum`，而无需专门创建可迭代对象。这对应于以下数学符号：

$$\sum_{s \in S} f(s)$$

并使用以下方式完成：

```python
sum(f(object) for object in old_list)
```

以下是计算以下求和的示例：

$$\sum_{n=0}^{10} n^2$$

```python
sum(n ** 2 for n in range(11))
```

385

你可以通过仅对满足给定条件的元素求和来计算条件求和，使用以下方法：

**用法**

```python
sum(f(object) for object in old_list if condition)
```

以下是计算以下求和的示例：

$$\sum_{n=0}^{10} n^2$$
如果$n$为奇数

**Jupyter输入**

```python
sum(n ** 2 for n in range(11) if n % 2 == 1)
```

165

### 6.2.8 直接计算$n!$

`math`库有一个`factorial`工具。

**用法**

```python
math.factorial(N)
```

**Jupyter输入**

```python
import math

math.factorial(5)
```

120

### 6.2.9 直接计算$inom{n}{i}$

`scipy.special`库有一个`comb`工具。

**用法**

```python
scipy.special.comb(n, i)
```

例如：

```python
import scipy.special

scipy.special.comb(3, 2)
```

3.0

### 6.2.10 直接计算$^n P_i$

`scipy.special`库有一个`perm`工具。

```python
scipy.special.perm(n, i)
```

例如：

```python
scipy.special.perm(3, 2)
```

6.0

## 6.3 练习

1. 使用`range`命令获取以下元组：
    (a) $(0, 1, 2, 3, 4, 5)$
    (b) $(2, 3, 4, 5)$
    (c) $(2, 4, 6, 8)$
    (d) $-1, 2, 5, 8$
2. 通过**同时**生成和直接计算，获取以下内容的**数量**：
    (a) $(0, 1, 2, 3, 4, 5)$的所有排列。
    (b) $(A, B, C)$的所有排列。
    (c) $(0, 1, 2, 3, 4, 5)$中大小为3的排列。
    (d) $(0, 1, 2, 3, 4, 5, 6)$中大小为2的排列。
    (e) $(0, 1, 2, 3, 4, 5)$中大小为3的组合。
    (f) $(0, 1, 2, 3, 4, 5)$中大小为2的组合。
    (g) $(0, 1, 2, 3, 4, 5)$中大小为5的组合。
3. 一个班级由3名来自Ashville的学生和4名来自Bewton的学生组成。从班级中随机选出一个由5名学生组成的委员会。
    (a) 找出包含2名来自Ashville的学生和3名来自Bewton的学生的委员会数量。
    (b) 事实上，选出了2名来自Ashville的学生和3名来自Bewton的学生。为了观看视频，所有5名委员会成员坐成一排。如果没有2名来自Bewton的学生相邻，他们可以有多少种不同的坐法？
4. 从单词COMPUTER的8个字母中随机选出3个字母，不考虑顺序。
    (a) 找出3个字母的可能选择数量。
    (b) 找出包含字母P的3个字母的选择数量。
    (c) 找出3个字母组成单词TOP的选择数量。

## 6.4 补充信息

### 6.4.1 还有其他方法可以访问元组中的元素吗？

你在本章中已经看到了如何访问元组中的单个元素。索引元组有多种方式：

1. 索引（在第6.2.2节中见过）。
2. 负索引（见第12.2.13节）
3. 切片（见第12.2.14节）

### 6.4.2 为什么`range`、`itertools.permutations`和`itertools.combinations`不直接给出元素？

当你运行`range`、`itertools.permutations`或`itertools.combinations`这三个工具中的任何一个时，这是创建一个**生成器**的例子。这允许在不实际构建的情况下创建构建某物的指令。
在实践中，这意味着你可以创建大型集合，而无需在需要之前生成它们。

### 6.4.3 求和符号$\sum$如何对应代码？

`sum`命令对应于数学符号$\sum`。以下是几个示例，展示了`sum`命令、$\sum`符号以及描述性文字：

- 从1到100（包含）的整数平方和：

$$\sum_{i=1}^{100} i^2$$

由以下给出：

```python
sum(i ** 2 for i in range(1, 101))
```

## 概率

概率是研究随机事件的学科。计算机在此特别有用，因为它们可以用来进行大量实验，以验证和/或探索理论结果。

在实践中，研究概率通常涉及测量：

-   事件发生的预期概率，以及
-   在另一事件发生的条件下，该事件发生的条件概率。

在这里，你将学习如何指示计算机对这类事件进行抽样。

> 在本章中，你将涵盖：
-   生成随机数。
-   从给定的项目集合中随机抽样。
-   编写 Python 函数以能够重复实验。

## 7.1 教程

你将使用计算机来解决以下问题，以估算预期概率：
一个实验包括从一个袋子中选取一个代币并抛掷一枚硬币。袋子中有 5 个红色代币和 7 个蓝色代币。从袋子中随机选取一个代币，记录其颜色，然后将代币放回袋子。
当选取到红色代币时，抛掷一枚有偏硬币，其正面朝上的概率为 $\frac{2}{3}$。
当选取到蓝色代币时，抛掷一枚公平硬币。

1.  选取到红色代币的概率是多少？
2.  获得正面的概率是多少？
3.  如果获得了正面，那么选取到红色代币的概率是多少？

你将使用 Python 标准库中的 `random` 库来完成此任务。首先，构建一个 Python `元组` 来表示装有代币的袋子。将其赋值给变量 `bag`：

```python
bag = (
    "Red",
    "Red",
    "Red",
    "Red",
    "Red",
    "Blue",
    "Blue",
    "Blue",
    "Blue",
    "Blue",
    "Blue",
    "Blue",
)
bag
```

```
('Red',
 'Red',
 'Red',
 'Red',
 'Red',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue')
```

> > 你使用了圆括号 () 和引号 "。这些很重要，不能省略。选择圆括号 () 而不是 {} 或 [] 很重要，因为它指示 Python 执行不同的操作。你可以互换使用 " 或 '。

与其写出每种颜色的每个副本，你可以创建一个 Python **列表**，它允许你对项目进行一些基本的代数运算：

-   创建一个包含 5 个 "Red" 的列表。
-   创建一个包含 7 个 "Blue" 的列表。
-   合并两个列表：

```python
bag = ["Red"] * 5 + ["Blue"] * 7
bag
```

```
['Red',
'Red',
'Red',
'Red',
'Red',
'Blue',
'Blue',
'Blue',
'Blue',
'Blue',
'Blue']
```

现在，使用 `random` 库中的 `choice` 命令从中抽样：

```python
import random

random.choice(bag)
```

```
'Blue'
```

如果你多次运行此代码，你不会总是得到相同的结果：

```python
random.choice(bag)
```

```
'Blue'
```

`bag` 变量保持不变：

```python
bag
```

```
['Red',
 'Red',
 'Red',
 'Red',
 'Red',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue']
```

为了回答第一个问题（选取到红色代币的概率是多少），需要重复此操作多次：通过定义一个 Python 函数（类似于数学函数）来实现，这使得重复代码成为可能：

```python
def pick_a_token(container):
    """
    一个从 `container` 中随机抽样的函数。
    """
    return random.choice(container)
```

然后你可以调用此函数，将 `bag` 作为要从中选取的 `container` 传递给它：

```python
pick_a_token(container=bag)
```

```
'Blue'
```

```python
pick_a_token(container=bag)
```

```
'Red'
```

为了测量选取到红色代币的概率，需要重复此操作不是一次或两次，而是成千上万次。你将使用一种称为“列表推导式”的东西来完成此操作，它类似于用于创建集合的常用数学符号：

$S_1 = \{f(x) \text{ for } x \text{ in } S_2\}$

```python
number_of_repetitions = 10000
samples = [pick_a_token(container=bag) for repetition in range(number_of_repetitions)]
samples
```

```
['Red',
 'Red',
 'Red',
 ...
 'Blue',
 'Blue',
 'Red',
 'Blue',
 ]
```

你可以确认你拥有正确数量的样本：

```python
len(samples)
```

```
10000
```

> `len` 是 Python 中用于获取给定 Python 可迭代对象长度的工具。

使用此方法，你现在可以使用 ==（双等号）来检查这些样本中有多少是红色的：

```python
sum(token == "Red" for token in samples) / number_of_repetitions
```

```
0.4071
```

你抽样得到的概率约为 0.41。理论值是 $\frac{5}{5+7}$：

```python
5 / (5 + 7)
```

```
0.4166666666666667
```

为了回答第二个问题（获得正面的概率是多少？）。你需要使用另一个 Python 工具：if 语句。这将让你编写一个函数，精确地执行问题中描述的操作：

-   选取一个代币；
-   设置抛掷给定硬币的概率；以及
-   选择该硬币。

> > 对于第二次随机选择（抛硬币），你不会从列表中选择，而是选择一个介于 0 和 1 之间的随机数。

```python
def sample_experiment(bag):
    """
    此函数从给定的袋子中抽取一个代币，然后
    以给定的概率选择一枚硬币。

    如果抽取的代币是红色的，那么
    选择正面的概率是 2/3，否则是 1/2。

    此函数返回所选代币
    和硬币面。
    """
    selected_token = pick_a_token(container=bag)

    if selected_token == "Red":
        probability_of_selecting_heads = 2 / 3
    else:
        probability_of_selecting_heads = 1 / 2

    if random.random() < probability_of_selecting_heads:
        coin = "Heads"
    else:
        coin = "Tails"
    return selected_token, coin
```

使用此函数，你可以根据问题描述进行抽样：

```python
sample_experiment(bag=bag)
```

```
('Red', 'Heads')
```

```python
sample_experiment(bag=bag)
```

```
('Red', 'Tails')
```

现在，你可以通过进行大量重复并检查哪些样本的硬币是正面来找出选择正面的概率：

```python
samples = [sample_experiment(bag=bag) for repetition in range(number_of_repetitions)]
sum(coin == "Heads" for token, coin in samples) / number_of_repetitions
```

```
0.576
```

你也可以从理论上计算这个概率，预期概率是：

```python
import sympy as sym

sym.S(5) / (12) * sym.S(2) / 3 + sym.S(7) / (12) * sym.S(1) / 2
```

$$\frac{41}{72}$$

```python
41 / 72
```

```
0.5694444444444444
```

你还可以使用样本来计算在硬币是正面的条件下，代币是红色的条件概率。这再次使用列表推导式符号完成，但包含一个 if 语句，该语句模拟了数学符号：

$S_3 = \{x \in S_1 \mid \text{if some property of } x \text{ holds}\}$

```python
samples_with_heads = [(token, coin) for token, coin in samples if coin == "Heads"]
sum(token == "Red" for token, coin in samples_with_heads) / len(samples_with_heads)
```

```
0.49236111111111114
```

理论值由下式给出：

$$P(\text{Red}|\text{Heads}) = \frac{P(\text{Heads}|\text{Red})P(\text{Red})}{P(\text{Heads})}$$

```python
(sym.S(2) / 3 * sym.S(5) / 12) / (sym.S(41) / 72)
```

$$\frac{20}{41}$$

```python
20 / 41
```

```
0.4878048780487805
```

在本教程中，你已经：

-   从可迭代对象中随机抽样。
-   随机抽取了一个介于 0 和 1 之间的数字。
-   编写了一个函数来表示随机实验。
-   使用列表推导式创建了一个列表。
-   统计了随机实验的结果。

## 7.2 操作指南

### 7.2.1 创建列表

要创建一个**可以**更改的有序对象集合（即列表），请使用 [] 方括号。

## 用法

```
collection = [value_1, value_2, value_3, ..., value_n]
```

例如：

```
basket = ["Bread", "Biscuits", "Coffee"]
basket
```

['Bread', 'Biscuits', 'Coffee']

你可以通过追加的方式将元素插入到列表末尾：

```
basket.append("Tea")
basket
```

['Bread', 'Biscuits', 'Coffee', 'Tea']

你也可以将列表组合在一起：

```
other_basket = ["Toothpaste"]
basket = basket + other_basket
basket
```

```
['Bread', 'Biscuits', 'Coffee', 'Tea', 'Toothpaste']
```

对于元组，你也可以使用索引来访问元素：

```
basket[3]
```

```
python
'Tea'
```

### 7.2.2 定义函数

使用 `def` 关键字（define 的缩写）来定义函数：

```
python
def name(variable1, variable2, ...):
    """
    用三引号括起来的文档字符串，用于描述函数的功能
    """
    缩进的代码块
    return output
```

例如，使用以下代码定义函数 $f : \mathbb{R} \rightarrow \mathbb{R}$，其中 $f(x) = x^3$：

```
python
def x_cubed(x):
    """
    一个返回 x ^ 3 的函数
    """
    return x ** 3
```

包含文档字符串非常重要，因为它能确保我们的代码清晰易懂。你可以使用 `help` 来查看该文档字符串：

```
python
help(x_cubed)
```

```
Help on function x_cubed in module __main__:

x_cubed(x)
    A function to return x ^ 3
```

### 7.2.3 调用函数

一旦定义了函数，就可以使用 `()` 来调用它：

## 用法

```
name(variable1, variable2, ...)
```

例如：

# Jupyter 输入

```
x_cubed(2)
```

8

# Jupyter 输入

```
x_cubed(5)
```

125

# Jupyter 输入

```
import sympy as sym

x = sym.Symbol("x")
x_cubed(x)
```

$x^3$

### 7.2.4 根据条件运行代码

要根据特定条件是否满足来运行代码，请使用 `if` 语句。

```
if condition:
    条件为真时运行的缩进代码块
else:
    条件为假时运行的其他缩进代码块
```

这些 `if` 语句与函数结合使用时最为有用。例如，你可以定义以下函数：

$f(x) = \begin{cases} x^3 & \text{if } x < 0 \\ x^2 & \text{otherwise} \end{cases}$

```
python
def f(x):
    """
    如果 x 为负数，则返回 x ^ 3 的函数。
    否则返回 x ^ 2。
    """
    if x < 0:
        return x ** 3
    return x ** 2
```

```
python
f(0)
```

0

```
python
f(-1)
```

-1

```
python
f(3)
```

9

这是另一个函数的示例，该函数返回给定商品的价格，如果函数中未指定该商品，则价格为 0：

```
python
def get_price_of_item(item):
    """
    返回商品的价格：

    - 'Bread': 2
    - 'Biscuits': 3
    - 'Coffee': 1.80
    - 'Tea': .50
    - 'Toothpaste': 3.50

    其他商品的价格为 0。
    """
    if item == "Bread":
        return 2
    if item == "Biscuits":
        return 3
    if item == "Coffee":
        return 1.80
    if item == "Tea":
        return 0.50
    if item == "Toothpaste":
        return 3.50
    return 0
```

```
Jupyter input
get_price_of_item("Toothpaste")
```

3.5

```
Jupyter input
get_price_of_item("Biscuits")
```

3

```
Jupyter input
get_price_of_item("Rollerblades")
```

0

### 7.2.5 使用列表推导式创建列表

你可以使用**列表推导式**从旧列表创建一个新列表。

```
用法
collection = [f(item) for item in iterable]
```

这对应于用通常的数学符号从一个集合构建另一个集合：

$S_2 = \{f(x) \text{ for } x \text{ in } S_1\}$

如果 $f(x) = x - 5$ 且 $S_1 = \{2, 5, 10\}$，那么你将得到：

$S_2 = \{-3, 0, 5\}$

在 Python 中，这是这样完成的：

```
new_list = [object for object in old_list]
```

```
s_1 = [2, 5, 10]
s_2 = [x - 5 for x in s_1]
s_2
```

[-3, 0, 5]

你可以将其与函数结合使用，以编写简洁高效的代码。
例如，你可以使用以下代码计算一篮商品的价格：

```
basket = ["Tea", "Tea", "Toothpaste", "Bread"]
prices = [get_price_of_item(item) for item in basket]
prices
```

[0.5, 0.5, 3.5, 2]

### 7.2.6 对列表中的项目求和

你可以使用 `sum` 工具计算列表中项目的总和：

```
sum([1, 2, 3])
```

6

你也可以直接使用 `sum` 而无需显式创建列表。这对应于以下数学符号：

并使用以下方式完成：

```
sum(f(object) for object in old_list)
```

这与以下方式给出相同的结果：

```
sum([f(object) for object in old_list])
```

但效率更高。以下是获取一篮商品总价的示例：

```
basket = ["Tea", "Tea", "Toothpaste", "Bread"]
total_price = sum(get_price_of_item(item) for item in basket)
total_price
```

6.5

### 7.2.7 从可迭代对象中抽样

要从任何项目集合中随机抽样，请使用 `random` 库和 `choice` 工具。

```
random.choice(collection)
```

```
import random

basket = ["Tea", "Tea", "Toothpaste", "Bread"]
random.choice(basket)
```

'Toothpaste'

### 7.2.8 抽取随机数

要抽取 0 到 1 之间的随机数，请使用 `random` 库和 `random` 工具。

```
random.random()
```

例如：

```
import random

random.random()
```

0.7558634290782174

### 7.2.9 重现随机事件

Python `random` 模块生成的随机数过程被称为伪随机数，这意味着可以通过为随机过程设置种子来让计算机重现它们。

```
random.seed(int)
```

```
import random

random.seed(0)
random.random()
```

0.8444218515250481

```
random.random()
```

0.7579544029403025

```
python
random.seed(0)
random.random()
```

0.8444218515250481

## 7.3 练习

1. 对于以下每种情况，编写一个函数，并反复使用它来模拟事件发生的概率，其概率如下：
    (a) $\frac{2}{7}$
    (b) $\frac{1}{10}$
    (c) $\frac{1}{100}$
    (d) 1

2. 编写一个函数，并反复使用它来模拟从以下每种配置中选中红色代币的概率：
    (a) 一个装有 4 个红色代币和 4 个绿色代币的袋子。
    (b) 一个装有 4 个红色代币、4 个绿色代币和 10 个黄色代币的袋子。
    (c) 一个装有 0 个红色代币、4 个绿色代币和 10 个黄色代币的袋子。

3. 一个实验包括从一个袋子中抽取一个代币并旋转一枚硬币。袋子包含 3 个红色代币和 4 个蓝色代币。从袋子中随机抽取一个代币，记录其颜色，然后将代币放回袋子。
    当抽到红色代币时，旋转一枚有偏硬币，其正面朝上的概率为 $\frac{4}{5}$。
    当抽到蓝色代币时，旋转一枚有偏硬币，其正面朝上的概率为 $\frac{2}{5}$。
    (a) 近似计算抽到红色代币的概率？
    (b) 近似计算得到正面的概率？
    (c) 如果得到了正面，近似计算抽到红色代币的概率。

4. 在随机选择的一天，一个人乘汽车、自行车或步行上学的概率分别为 1/2、1/6 和 1/3。使用这些出行方式迟到的概率分别为 1/5、2/5 和 1/10。
    (a) 近似计算一个人步行上学且迟到的概率。
    (b) 近似计算一个人不迟到的概率。
    (c) 已知一个人迟到了，近似计算他没有步行上学的概率。

## 7.4 补充信息

### 7.4.1 Python 列表和 Python 元组有什么区别？

Python 中最常用的两种可迭代对象是列表和元组。实际上，它们有许多相似之处，它们都是有序的对象集合，可以在列表推导式以及其他方式中使用。

- 元组是**不可变的**
- 列表是**可变的**

这意味着一旦创建，元组就不能被更改，而列表可以。
一般经验法则是：如果你不需要修改你的可迭代对象，那么使用元组，因为它们在计算上更高效。

### 7.4.2 为什么布尔值的和会计算 True 的数量？

在教程和其他地方，你创建了一个布尔值列表，然后对其求和。以下是一些步骤：

```
python
samples = ("Red", "Red", "Blue")
```

```
python
booleans = [sample == "Red" for sample in samples]
booleans
```

[True, True, False]

当你对这个列表求和时，你会得到一个数值：

```
python
sum(booleans)
```

2

这实际上是将 True 值计为 1，将 False 值计为 0。

```
python
int(True)
```

1

### 7.4.3 `print` 和 `return` 有什么区别？

在函数中，你使用 `return` 语句。这会做两件事：

1.  为函数运行赋值；
2.  结束函数。

`print` 语句**仅**显示输出。
例如，创建以下集合：

$$S = \{f(x) \text{ for } x \in \{0, \pi/4, \pi/2, 3\pi/4\}\}$$

其中 $f(x) = \cos^2(x)$。
正确的做法是：

```python
import sympy as sym

def f(x):
    """
    Return the square of the cosine of x
    """
    return sym.cos(x) ** 2

S = [f(x) for x in (0, sym.pi / 4, sym.pi / 2, 3 * sym.pi / 4)]
S
```

[1, 1/2, 0, 1/2]

如果你在函数定义中将 `return` 语句替换为 `print`，你会得到：

```python
def f(x):
    """
    Return the square of the cosine of x
    """
    print(sym.cos(x) ** 2)

S = [f(x) for x in (0, sym.pi / 4, sym.pi / 2, 3 * sym.pi / 4)]
```

1
1/2
0
1/2

函数已经运行并显示了输出。
**然而**，如果你查看 `S` 的值，你会发现函数没有返回任何东西：

```python
S
```

[None, None, None, None]

### 7.4.4 Python 如何采样随机性？

当使用 Python 的 `random` 模块时，你实际上是在生成一个伪随机过程。真正的随机性实际上并不常见。
伪随机性是数学的一个重要领域，因为能够生成不可预测数字序列的强算法对于密码学安全至关重要。
Python 中用于随机性的具体算法称为梅森旋转算法，是目前最先进的技术。

### 7.4.5 文档字符串和注释有什么区别？

在 Python 中，可以使用 `#` 符号编写被忽略的语句。这会创建所谓的“注释”。例如：

```python
# create a list to represent the tokens in a bag
bag = ["Red", "Red", "Blue"]
```

然而，文档字符串是“附加”到函数上的东西，可以被 Python 访问。如果你重写函数以采样教程中的实验，不使用文档字符串而使用注释，你会得到：

```python
def sample_experiment(bag):
    # Select a token
    selected_token = pick_a_token(container=bag)

    # If the token is red then the probability of selecting heads is 2/3
    if selected_token == "Red":
        probability_of_selecting_heads = 2 / 3
    # Otherwise it is 1 / 2
    else:
        probability_of_selecting_heads = 1 / 2

    # Select a coin according to the probability.
    if random.random() < probability_of_selecting_heads:
        coin = "Heads"
    else:
        coin = "Tails"

    # Return both the selected token and the coin.
    return selected_token, coin
```

现在，如果你尝试访问函数的帮助信息，你将无法获得：

```python
help(sample_experiment)
```

Help on function sample_experiment in module __main__:

sample_experiment(bag)

此外，如果你查看带有注释的代码，你会看到由于变量名的选择，注释实际上是多余的。
在软件工程中，普遍认为注释表明你的代码不够清晰，因此最好编写清晰的文档，通过文档字符串解释为什么要做某事。

```python
def sample_experiment(bag):
    """
    This samples a token from a given bag and then
    selects a coin with a given probability.

    If the sampled token is red then the probability
    of selecting heads is 2/3 otherwise it is 1/2.

    This function returns both the selected token
    and the coin face.
    """
    selected_token = pick_a_token(container=bag)

    if selected_token == "Red":
        probability_of_selecting_heads = 2 / 3
    else:
        probability_of_selecting_heads = 1 / 2

    if random.random() < probability_of_selecting_heads:
        coin = "Heads"
    else:
        coin = "Tails"
    return selected_token, coin
```

# 序列

序列的正式定义是有序对象的集合，可能存在重复。对这些序列的研究会得出许多有趣的结果。这里你将专注于使用递归定义来生成序列中的值。

> 在本章中，你将涵盖：
- 使用递归。

## 8.1 教程

你将使用一种称为**递归**的计算机编程技术来解决以下问题。
一个序列 $a_1, a_2, a_3, \dots$ 定义为：
$$
\begin{cases}
a_1 = k, \\
a_{n+1} = 2a_n - 7, n \ge 1,
\end{cases}
$$
其中 $k$ 是一个常数。

1.  写出 $a_2$ 关于 $k$ 的表达式。
2.  证明 $a_3 = 4k - 21$
3.  已知 $\sum_{r=1}^{4} a_r = 43$，求 $k$ 的值。

你将使用 Python 定义一个函数来重现 $a_k$ 的数学定义：

```python
def generate_a(k_value, n):
    """
    Uses recursion to return a_n for a given value of k:

    a_1 = k
    a_n = 2a_{n-1} - 7
    """
    if n == 1:
        return k_value
    return 2 * generate_a(k_value, n - 1) - 7
```

> 这类似于数学定义：Python 的函数定义引用了自身。

你可以用它来计算 $k = 4$ 时的 $a_3$：

```python
generate_a(k_value=4, n=3)
```

-5

你可以用它来计算 $k = 1$ 时的 $a_5$：

```python
generate_a(k_value=1, n=5)
```

-89

最后，也可以将符号值传递给 `k_value`。这允许你回答第一个问题：

```python
import sympy as sym

k = sym.Symbol("k")
generate_a(k_value=k, n=2)
```

$2k - 7$

同样对于 $a_3$：

```python
generate_a(k_value=k, n=3)
```

$4k - 21$

对于最后一个问题，首先计算总和：

$\sum_{r=1}^{4} a_r$

```python
sum_of_first_four_terms = sum(generate_a(k_value=k, n=r) for r in range(1, 5))
sum_of_first_four_terms
```

$15k - 77$

这允许你创建给定的方程并求解：

```python
equation = sym.Eq(sum_of_first_four_terms, 43)
sym.solveset(equation, k)
```

$\{8\}$

> 在本教程中，你已经
- 使用递归定义了一个函数。
- 使用数值和符号值调用了此函数。

## 8.2 操作指南

### 8.2.1 使用递归定义函数

可以使用 Python 中的递归函数来定义递归表达式。这需要两件事：

- 递归规则：将当前项与另一项相关联的东西；
- 基本情况：不需要递归规则即可计算的特定项。

考虑以下数学表达式：

$\begin{cases} a_1 = 1, \\ a_n = 2a_{n-1}, n > 1, \end{cases}$

- 递归规则是：$a_n = 2a_{n-1}$；
- 基本情况是：$a_1 = 1$。

在 Python 中，这可以写成：

```python
def generate_sequence(n):
    """
    Generate the sequence defined by:

    a_1 = 1
    a_n = 2 a_{n - 1}

    This is done using recursion.
    """
    if n == 1:
        return 1
    return 2 * generate_sequence(n - 1)
```

这里你可以得到前七项：

```python
values_of_sequence = [generate_sequence(n) for n in range(1, 8)]
values_of_sequence
```

[1, 2, 4, 8, 16, 32, 64]

## 8.3 练习

1.  使用递归，获取以下序列的前十项：
    (a) $\begin{cases} a_1 = 1, \\ a_n = 3a_{n-1}, n > 1 \end{cases}$
    (b) $\begin{cases} b_1 = 3, \\ b_n = 6b_{n-1}, n > 1 \end{cases}$
    (c) $\begin{cases} c_1 = 3, \\ c_n = 6c_{n-1} + 3, n > 1 \end{cases}$
    (d) $\begin{cases} d_0 = 3, \\ d_n = \sqrt{d_{n-1}} + 3, n > 0 \end{cases}$
2.  使用递归，获取序列的前五项：
    $\begin{cases} a_0 = 0, \\ a_1 = 1, \\ a_n = a_{n-1} + a_{n-2}, n \ge 2 \end{cases}$
3.  一项为期 40 年的新房建设计划于 1951 年（第 1 年）在老城镇开始，并于 1990 年（第 40 年）结束。
每年建造的房屋数量构成一个等差数列，首项为 $a$，公差为 $d$。
已知 1960 年建造了 2400 栋新房，1990 年建造了 600 栋新房，求：
    (a) $d$ 的值。
    (b) $a$ 的值。
    (c) 老城镇 40 年内建造的房屋总数。
4.  一个序列由以下公式给出：

$$\begin{cases} x_1 = 1 \\ x_{n+1} = x_n(p + x_n), n > 1 \end{cases}$$
其中 $p \neq 0$。

    (a) 求 $x_2$ 关于 $p$ 的表达式。
    (b) 证明 $x_3 = 1 + 3p + 2p^2$。
    (c) 已知 $x_3 = 1$，求 $p$ 的值。

## 8.4 补充信息

### 8.4.1 递归和迭代有什么区别？

在向计算机发出指令时，可以使用递归来直接实现常见的数学定义。例如，考虑以下序列：

$$\begin{cases} a_1 = 1 \\ a_{n+1} = 3a_n, n > 1 \end{cases}$$

你可以在 Python 中这样定义它：

```python
def generate_sequence(n):
    """
    Generate the sequence defined by:

    a_1 = 1
    a_n = 3 a_{n - 1}

    This is done using recursion.
    """
    if n == 1:
        return 1
    return 3 * generate_sequence(n - 1)
```

前六项：

### 8.4.2 什么是缓存？

递归计算效率低下的原因之一是它总是需要重新计算之前已经计算过的值。例如：

$$\begin{cases} a_1 = 1 \\ a_{n+1} = 3a_n, n > 1 \end{cases}$$

解决这个问题的一种方法是使用缓存，即函数存储计算结果，这样如果再次使用相同的输入调用它，就可以快速检索存储的值，而不是重新计算。Python 在 `functools` 库中提供了一个缓存工具：

```python
import functools

def generate_sequence(n):
    """
    Generate the sequence defined by:

    a_1 = 1
    a_n = 3 a_{n - 1}

    This is done using recursion.
    """
    if n == 1:
        return 1
    return 3 * generate_sequence(n - 1)

@functools.lru_cache()
def cached_generate_sequence(n):
    """
    Generate the sequence defined by:

    a_1 = 1
    a_n = 3 a_{n - 1}

    This is done using recursion but also includes a cache.
    """
    if n == 1:
        return 1
    return 3 * cached_generate_sequence(n - 1)
```

对这两种方法进行计时，证实了缓存版本的时间有显著增加。

```python
%timeit [generate_sequence(n) for n in range(1, 25)]
```

20.5 μs ± 381 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```python
%timeit [cached_generate_sequence(n) for n in range(1, 25)]
```

934 ns ± 38.1 ns per loop (mean ± std. dev. of 7 runs, 1,000,000 loops each)

## 统计学

统计学被描述为：

> “统计学是关于数据的收集、组织、分析、解释和呈现的学科。”

在实践中，这通常意味着对数据进行某种形式的分析。这包括诸如计算一组数值的平均值以及检查数据中是否存在特定关系等过程。

在本章中，你将学习：
- 计算集中趋势和离散程度的度量；
- 计算双变量系数；
- 拟合最佳拟合线；以及
- 使用正态分布。

## 9.1 教程

你将使用计算机来解决以下问题，以进行一些更繁琐的计算。

安娜正在研究运动与静息心率之间的关系。她随机抽取了她所在年级组的 19 个人，并记录了每个人的：
- 静息心率，$h$ 次/分钟。
- 每周锻炼的分钟数，$m$。

表 9.1 显示了数据。你可以在图 9.1 中看到散点图。

1.  对于所有收集到的 $h$ 和 $m$ 值，获取：
    - 平均值
    - 中位数
    - 四分位数
    - 标准差
    - 方差
    - 最大值
    - 最小值

2.  获取变量 $h$ 和 $m$ 的皮尔逊相关系数。

3.  获取变量 $x$ 和 $y$ 的最佳拟合线，定义如下：
    $$x = \ln(m) \quad y = \ln(h)$$

4.  使用上述结果，获取 $m$ 和 $h$ 之间形式如下的关系：
    $$h = cm^k$$

首先输入所有数据：

```python
h = (
    76.0,
    72.0,
    71.0,
    74.0,
    71.0,
    69.0,
    68.0,
    68.0,
    66.0,
    64.0,
    65.0,
    63.0,
    63.0,
    62.0,
    65.0,
    63.0,
    65.0,
    64.0,
    64.0,
)
m = (
    5,
    5,
    21,
    30,
    42,
    20,
    20,
    35,
    80,
    120,
    140,
    180,
    205,
    225,
    237,
    280,
    300,
    356,
    360,
)
```

你将要使用的主要工具是统计模块。

```python
import statistics as st
```

计算平均值：

```python
st.mean(h)
```

67.0

```python
st.mean(m)
```

140.05263157894737

计算中位数：

```python
st.median(h)
```

65.0

```python
st.median(m)
```

120

计算四分位数，使用 `statistics.quantiles` 并指定你希望将数据分为 $n = 4$ 个四分位。

```python
st.quantiles(h, n=4)
```

[64.0, 65.0, 71.0]

```python
st.quantiles(m, n=4)
```

[21.0, 120.0, 237.0]

请注意，此计算确认了中位数，它对应于 50% 四分位数。计算样本标准差：

```python
st.stdev(h)
```

4.123105625617661

```python
st.stdev(m)
```

124.46662813970593

计算样本方差：

```python
st.variance(h)
```

17.0

```python
st.variance(m)
```

15491.941520467837

计算最大值：

```python
max(h)
```

76.0

```python
max(m)
```

360

计算最小值：

```python
min(h)
```

62.0

```python
min(m)
```

5

计算皮尔逊相关系数，使用 statistics.correlation：

```python
st.correlation(h, m)
```

-0.7686142969026402

这个负值表明 $h$ 和 $m$ 之间存在负相关，意味着你锻炼得越多，你的心率可能越低。要计算转换后变量的最佳拟合线，你需要首先创建它们。你将使用列表推导式来完成此操作。由于你正在进行数值计算，你将使用 `math.log`，它默认计算自然对数。

```python
import math
x = [math.log(value) for value in m]
y = [math.log(value) for value in h]
```

现在计算最佳拟合线，使用 `statistics.linear_regression`：

```python
slope, intercept = st.linear_regression(x, y)
```

斜率是：

```python
slope
```

-0.03854770754231997

截距是：

```python
intercept
```

4.368415819445762

回顾变量的转换：
$$x = \ln(m) \quad y = \ln(h)$$
你现在有了关系式：
$$y = ax + b$$
其中 $a$ 对应于 `slope`，$b$ 对应于 `intercept`。问题要求 $m$ 和 $h$ 之间形式如下的关系：
$$h = cm^k$$
你可以使用 `sympy` 来操作表达式：

```python
import sympy as sym

h = sym.Symbol("h")
m = sym.Symbol("m")
a = sym.Symbol("a")
b = sym.Symbol("b")
x = sym.ln(m)
y = sym.ln(h)
```

$x$ 和 $y$ 的通用表达式可以用 $m$ 和 $h$ 表示：

```python
line = sym.Eq(lhs=y, rhs=a * x + b)
line
```

$\log(h) = a \log(m) + b$

对两边取指数得到所需的关系：

```python
sym.exp(line.lhs)
```

$h$

```python
sym.expand(sym.exp(line.rhs))
```

$e^b e^{a \log(m)}$

可以改写为：

$e^b m^a$

将斜率和截距的值代入这些表达式，得到所需的关系：

```python
[generate_sequence(n) for n in range(1, 7)]
```

[1, 3, 9, 27, 81, 243]

在这种情况下，这对应于 3 的幂次，实际上你可以证明：$a_n = 3^{n-1}$。这里没有给出证明，但一种方法是使用归纳法，它与递归函数密切相关。

你可以编写一个使用此公式的不同 python 函数。这称为**迭代**：

```python
def calculate_sequence(n):
    """
    Calculate the nth term of the sequence defined by:

    a_1 = 1
    a_n = 3 a_{n - 1}

    This is done using iteration using the direct formula:

    a_n = 3 ^ n
    """
    return 3 ** (n - 1)
```

```python
[calculate_sequence(n) for n in range(1, 7)]
```

[1, 3, 9, 27, 81, 243]

实际上，你可以使用 Jupyter 命令来计时命令的运行时间。很明显，递归更慢。

```python
%timeit [generate_sequence(n) for n in range(1, 25)]
```

19.2 µs ± 246 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```python
%timeit [calculate_sequence(n) for n in range(1, 25)]
```

5.63 µs ± 44.7 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

在实践中：
- 使用递归很强大，因为它可以直接实现递归定义。
- 使用迭代在计算上更高效，但并不总是能直接获得迭代公式。

表 9.1 显示收集到的心率 ($h$) 和每周锻炼分钟数 ($m$) 样本数据

| $h$ | $m$ |
|---|---|
| 76.0 | 5 |
| 72.0 | 5 |
| 71.0 | 21 |
| 74.0 | 30 |
| 71.0 | 42 |
| 69.0 | 20 |
| 68.0 | 20 |
| 68.0 | 35 |
| 66.0 | 80.0 |
| 64.0 | 120.0 |
| 65.0 | 140.0 |
| 63.0 | 180.0 |
| 63.0 | 205.0 |
| 62.0 | 225.0 |
| 65.0 | 237.0 |
| 63.0 | 280.0 |
| 65.0 | 300.0 |
| 64.0 | 356.0 |
| 64.0 | 360.0 |

图 9.1 安娜收集的数据的散点图。

python
sym.exp(line.rhs).subs({a: slope, b: intercept})

$$\frac{78.9185114479915}{m^{0.03854770754232}}$$

图 9.2 是一个展示此关系的图表。

![](img/f23ddd09adb792a043b70e73c01feaa1_134_0.png)

图 9.2 Anne 收集的数据散点图及拟合关系。

在本教程中，你已经：

- 计算了集中趋势和离散程度的值；
- 计算了一些双变量系数；
- 拟合了一条最佳拟合线。

## 9.2 操作指南

### 9.2.1 计算离散程度和集中趋势的度量

#### 9.2.1.1 计算均值

你可以使用 `statistics.mean` 来计算一组数据的均值，该函数接受一个可迭代对象。

```
用法

1 statistics.mean(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的均值：

```
Jupyter 输入

1 import statistics as st
2 
3 data = (1, 5, 10, 12, 13, 20)
4 st.mean(data)
```

10.166666666666666

#### 9.2.1.2 计算中位数

你可以使用 `statistics.median` 来计算一组数据的中位数，该函数接受一个可迭代对象。

```
用法

1 statistics.median(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的中位数：

```
Jupyter 输入

1 import statistics as st
2 
3 data = (1, 5, 10, 12, 13, 20)
4 st.median(data)
```

11.0

#### 9.2.1.3 计算总体标准差

你可以使用 `statistics.pstdev` 来计算一组数据的总体标准差，该函数接受一个可迭代对象。

```
用法

1 statistics.pstdev(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的总体标准差：

```
import statistics as st

data = (1, 5, 10, 12, 13, 20)
st.pstdev(data)
```

6.039223643997813

#### 9.2.1.4 计算样本标准差

你可以使用 `statistics.stdev` 来计算一组数据的样本标准差，该函数接受一个可迭代对象。

```
statistics.stdev(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的样本标准差：

```
import statistics as st

data = (1, 5, 10, 12, 13, 20)
st.stdev(data)
```

6.6156380392723015

#### 9.2.1.5 计算总体方差

你可以使用 `statistics.pvariance` 来计算一组数据的总体方差，该函数接受一个可迭代对象。

```
statistics.pvariance(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的总体方差：

```
python
import statistics as st

data = (1, 5, 10, 12, 13, 20)
st.pvariance(data)
```

36.47222222222222

#### 9.2.1.6 计算样本方差

你可以使用 `statistics.variance` 来计算一组数据的样本方差，该函数接受一个可迭代对象。

```
python
statistics.variance(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的样本方差：

```
python
import statistics as st

data = (1, 5, 10, 12, 13, 20)
st.variance(data)
```

43.766666666666666

#### 9.2.1.7 计算最大值

你可以使用 `max` 来计算一组数据的最大值，该函数接受一个可迭代对象：

```
python
max(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的最大值：

```
python
data = (1, 5, 10, 12, 13, 20)
max(data)
```

20

#### 9.2.1.8 计算最小值

你可以使用 `min` 来计算一组数据的最小值，该函数接受一个可迭代对象：

```
用法
1 min(data)
```

例如，计算 (1, 5, 10, 12, 13, 20) 的最小值：

```
Jupyter 输入
1 data = (1, 5, 10, 12, 13, 20)
2 min(data)
```

1

#### 9.2.1.9 计算分位数

要计算将数据划分为 $n$ 个等概率区间的切分点，你可以使用 `statistics.quantiles`，该函数接受一个可迭代对象和区间数量。

```
用法
1 statistics.quantiles(data, n)
```

例如，计算将 (1, 5, 10, 12, 13, 20) 划分为四个等概率区间的切分点（在这种情况下，分位数称为四分位数）：

```
Jupyter 输入
1 import statistics as st
2 
3 data = (1, 5, 10, 12, 13, 20)
4 st.quantiles(data, n=4)
```

[4.0, 11.0, 14.75]

### 9.2.2 计算样本协方差

要计算两个数据集的样本协方差，你可以使用 `statistics.covariance`，该函数接受两个可迭代对象。

```
用法

1 statistics.covariance(first_data_set, second_data_set)
```

例如，计算 $x = (1, 5, 10, 12, 13, 20)$ 和 $y = (3, -3, 6, -2, 1, 2)$ 的样本协方差：

```
Jupyter 输入

1 import statistics as st
2 
3 x = (1, 5, 10, 12, 13, 20)
4 y = (3, -3, 6, -2, 1, 2)
5 st.covariance(x, y)
```

1.16666666666666674

### 9.2.3 计算皮尔逊相关系数

要计算两个数据集的相关系数，你可以使用 `statistics.correlation`，该函数接受两个可迭代对象。

```
用法

1 statistics.correlation(first_data_set, second_data_set)
```

例如，计算 $x = (1, 5, 10, 12, 13, 20)$ 和 $y = (3, -3, 6, -2, 1, 2)$ 的相关系数：

```
Jupyter 输入

1 import statistics as st
2 
3 x = (1, 5, 10, 12, 13, 20)
4 y = (3, -3, 6, -2, 1, 2)
5 st.correlation(x, y)
```

0.05325222181462787

### 9.2.4 拟合最佳拟合线

要执行线性回归以拟合两个数据集之间的最佳拟合线，你可以使用 `statistics.linear_regression`，该函数接受两个可迭代对象，并返回一个包含直线斜率和截距的元组。

#### 用法

```
statistics.linear_regression(first_data_set, second_data_set)
```

例如，计算 $x = (1, 5, 10, 12, 13, 20)$ 和 $y = (-3, -14, -31, -6, -40, -70)$ 的相关系数：

#### Jupyter 输入

```
import statistics as st

x = (1, 5, 10, 12, 13, 20)
y = (-3, -14, -31, -6, -40, -70)
st.linear_regression(x, y)
```

LinearRegression(slope=-3.2338156892612333, intercept=5.543792840822537)

![](img/f23ddd09adb792a043b70e73c01feaa1_140_0.png)

图 9.3 一条最佳拟合线。

### 9.2.5 创建正态分布实例

可以使用 statistics.NormalDist 创建一个均值为 $\mu$、标准差为 $\sigma$ 的正态分布：

```
用法

1 statistics.NormalDist(mu, sigma)
```

例如，创建一个 $\mu = 3$、$\sigma = .5$ 的正态分布：

```
Jupyter 输入

1 import statistics as st
2 
3 distribution = st.NormalDist(mu=3, sigma=.5)
4 distribution
```

NormalDist(mu=3.0, sigma=0.5)

### 9.2.6 使用正态分布的累积分布函数

对于一个均值为 $\mu$、标准差为 $\sigma$ 的正态分布实例，其累积分布函数给出 $F(x) = P(X < x)$（正态分布随机变量小于 $X$ 的概率），可以通过 `statistics.NormalDist.cdf` 访问。

```
用法

1 distribution = statistics.NormalDist(mu, sigma)
2 distribution.cdf(x)
```

例如，对于一个 $\mu = 3$、$\sigma = .5$ 的正态分布随机变量，求 $X < 2$ 的概率：

```
Jupyter 输入

1 import statistics as st
2 
3 distribution = st.NormalDist(mu=3, sigma=.5)
4 distribution.cdf(2)
```

0.02275013194817921

### 9.2.7 使用正态分布的逆累积分布函数

对于一个均值为 $\mu$、标准差为 $\sigma$ 的正态分布实例，其逆累积分布函数对于给定的 $p$ 给出 $x$，使得 $p = P(X < x)$，可以通过 `statistics.NormalDist.inv_cdf` 访问。

```
用法
1 distribution = statistics.NormalDist(mu, sigma)
2 distribution.inv_cdf(p)
```

例如，对于一个 $\mu = 3$、$\sigma = .5$ 的正态分布随机变量，求其值小于某个值的概率为 $.7$ 时的 $X$ 值。

```
Jupyter 输入
1 import statistics as st
2 
3 distribution = st.NormalDist(mu=3, sigma=.5)
4 distribution.inv_cdf(.7)
```

3.2622002563540202

## 9.3 练习

1. 对于以下每组数据：
    (a) 数据集 1：

```
Jupyter 输入
1 data_set_1 = (
2     74,
3     -7,
4     58,
5     82,
6     60,
7     3,
8     49,
9     85,
10    24,
11    99,
12    73,
13    76,
14    11,
15    -4,
16    61,
17    87,
18    93,
19    13,
20    1,
21    28,
22    )
```

    (b) 数据集 2：

```
Jupyter 输入
1	data_set_2 = (
2		65,
3		59,
4		81,
5		81,
6		76,
7		93,
8		91,
9		88,
10		55,
11		97,
12		86,
13		94,
14		79,
15		54,
16		63,
17		56,
18		58,
19		77,
20		85,
21		88,
22	)
```

    (c) 数据集 3：

```
Jupyter 输入
1	data_set_3 = (
2		0.31,
3		-0.13,
4		0.19,
5		0.46,
6		-0.27,
7		-0.06,
8		0.20,
9		0.42,
10		-0.07,
11		0.11,
```

(d) 数据集 4：

```
Jupyter input
1    data_set_4 = (
2        2,
3        4,
4        2,
5        2,
6        2,
7        2,
8        3,
9        2,
10       2,
11       2,
12       4,
13       2,
14       4,
15       2,
16       2,
17       3,
18       4,
19       3,
20       4,
21     )
```

计算：

-   均值，
-   中位数，
-   最大值，
-   最小值，
-   总体标准差，
-   样本标准差，
-   总体方差，
-   样本方差，
-   四分位数（$n = 4$ 分位数集合），以及
-   十分位数（$n = 10$ 分位数集合）。

2.  计算第1题中以下数据集对的样本协方差和相关系数：

    (a) data_set_1 和 data_set_4
    (b) data_set_3 和 data_set_4
    (c) data_set_2 和 data_set_3
    (d) data_set_1 和 data_set_2

3.  对于第1题中的每个数据集，计算该数据集与其自身的协方差和相关系数。

4.  求第2题中数据集对的 $a$ 值。

5.  已知一组250人的身高服从均值为165、标准差为5的正态分布。身高在150到160之间的预期人数是多少？

6.  考虑一次班级测试，其分数服从均值为65、标准差为5的正态分布。

    (a) 未通过测试（分数低于40）的概率是多少？
    (b) 获得一等成绩（分数高于70）的学生比例是多少？
    (c) 只有10%的学生预期能超过的分数是多少？

## 9.4 补充信息

### 9.4.1 样本方差、样本标准差与总体方差、总体标准差有何区别？

对于一组给定的 $N$ 个值 $x_1, x_2, \dots, x_N$，其均值为 $\bar{x}$，样本标准差由下式给出：

$$\sigma = \sqrt{\frac{\sum_{i=1}^N (x_i - \bar{x})^2}{N - 1}}$$

样本方差由下式给出：

$$\sigma^2$$

总体标准差由下式给出：

$$\sigma = \sqrt{\frac{\sum_{i=1}^N (x_i - \bar{x})^2}{N}}$$

总体方差由下式给出：

$$\sigma^2$$

当所讨论的数据集是整个总体时，应使用总体标准差和/或方差。
当所讨论的数据集是整个总体的样本时，应使用样本标准差和/或方差。计算中的这种调整是为了抵消潜在的偏差。

### 9.4.2 如何绘制最佳拟合线？

用于绘图的主要库叫做 matplotlib。下面是一些代码，用于绘制两组数据的散点图和回归线。图9.4展示了输出结果。

![](img/f23ddd09adb792a043b70e73c01feaa1_146_0.png)

图9.4 绘制拟合线示例。

```python
import statistics as stat
import matplotlib.pyplot as plt

x = (0, 2, 2, 3, 4, 5.6)
y = (-1, -3, -4, -5, 4, -7)

slope, intercept = stat.linear_regression(x, y)

start_point, end_point = min(x), max(x)
image_start_point = slope * start_point + intercept
image_end_point = slope * end_point + intercept

plt.figure()
plt.scatter(x, y)
plt.plot((start_point, end_point), (image_start_point, image_end_point))
plt.xlabel("$x$")
plt.ylabel("$y$")
```

### 9.4.3 Python中还有哪些其他统计工具？

**statsmodels** 库允许进行更广泛的统计分析。**scikit-learn** 库可以说是Python中最流行的库之一。它严格来说是一个机器学习库，而非统计库。

### 9.4.4 机器学习与统计学有何区别？

在很多情况下，这里的区别更多是术语上的问题，而非实际的、有形的差异。

例如，**scikit-learn** 库有一个线性回归工具，**statsmodels** 和 **statistics** 库也有。

在实践中，统计学通常更具描述性，例如，使用线性回归来理解两个变量之间的关系。而机器学习则更具预测性，例如，使用线性回归从一个变量的值预测另一个变量的值。

许多现代应用数学使用诸如神经网络之类的工具，这些工具被认为来自机器学习领域。

## 第10章
微分方程

微分方程是关联一个或多个量及其导数的方程。这些方程通常可用于对现实世界系统进行建模。

在本章中，你将学习：
-   创建符号函数；
-   编写微分方程；以及
-   求解微分方程。

## 10.1 教程

你将使用计算机来解决以下问题，以完成一些更繁琐的计算。
一个容器装有体积为 $V$ 的液体，液体以与 $e^{-t}$ 成正比的速率注入（其中 $t$ 是某种时间度量）。最初容器是空的，在 $t = 3$ 个时间单位后，液体的体积为15。

1.  证明 $V(t) = \frac{15e^3}{1-e^3}(1 - e^{-t})$。
2.  求极限 $\lim_{t \to \infty} V(t)$。

你首先需要创建题目中描述的微分方程：

```python
import sympy as sym

t = sym.Symbol("t")
k = sym.Symbol("k")
V = sym.Function("V")

differential_equation = sym.Eq(lhs=sym.diff(V(t), t), rhs=k * sym.exp(-t))
differential_equation
```

$$\frac{d}{dt}V(t) = ke^{-t}$$

为了求解微分方程，编写：

```python
sym.dsolve(differential_equation, V(t))
```

$$V(t) = C_1 - ke^{-t}$$

注意题目给出了一个初始条件：“最初容器是空的”，这对应于 $V(0) = 0$。你可以将此条件传递给求解微分方程的调用：

```python
condition = {V(0): 0}
particular_solution = sym.dsolve(differential_equation, V(t), ics=condition)
sym.simplify(particular_solution)
```

$$V(t) = k - ke^{-t}$$

你还知道 $V(3) = 15$，这对应于以下方程：

```python
equation = sym.Eq(particular_solution.rhs.subs({t: 3}), 15)
equation
```

$$-\frac{k}{e^3} + k = 15$$

你可以解这个方程来找到 $k$ 的值：

```python
sym.simplify(sym.solveset(equation, k))
```

$$\left\{-\frac{15e^3}{1-e^3}\right\}$$

这就是所需的值。
你可以使用 $V(t)$ 的完整表达式来求极限：

```python
limit = sym.limit((-15 * sym.exp(3) / (1- sym.exp(3))) * (1 - sym.exp(-t)), t, sym.oo)
limit
```

$$-\frac{15e^3}{1-e^3}$$

这近似等于：

```python
float(limit)
```

15.78593544736884

在本教程中，你已经：
-   创建了一个微分方程。
-   获得了微分方程的通解。
-   获得了微分方程的特解。

## 10.2 操作指南

### 10.2.1 创建符号函数

要创建符号函数，请使用 `sympy.Function`。

```python
sympy.Function("y")
```

例如：

```python
import sympy as sym

y = sym.Function("y")
y
```

y

你可以将符号变量传递给这个符号函数：

```python
x = sym.Symbol("x")
y(x)
```

$y(x)$

现在，你可以创建符号函数的导数：

```python
sym.diff(y(x), x)
```

$\frac{d}{dx}y(x)$

### 10.2.2 创建微分方程

要创建微分方程，请使用 `sympy.Eq`。

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

equation = sym.Eq(lhs, rhs)
```

其中 `lhs` 和 `rhs` 是 $y$、$\frac{dy}{dx}$ 和 $x$ 的表达式。
例如，要创建微分方程：$\frac{dy}{dx} = \cos(x)y$，编写：

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

lhs = sym.diff(y(x), x)
rhs = sym.cos(x) * y(x)
differential_equation = sym.Eq(lhs, rhs)
differential_equation
```

$$\frac{d}{dx}y(x) = y(x)\cos(x)$$

### 10.2.3 获得微分方程的通解

要获得微分方程的通解，请使用：sympy.dsolve。

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

equation = sym.Eq(lhs, rhs)
sym.dsolve(equation, y(x))
```

例如，求解微分方程：$\frac{dy}{dx} = \cos(x)y$，编写：

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

lhs = sym.diff(y(x), x)
rhs = sym.cos(x) * y(x)
differential_equation = sym.Eq(lhs, rhs)
sym.dsolve(differential_equation, y(x))
```

$$y(x) = C_1 e^{\sin(x)}$$

### 10.2.4 获取微分方程的特解

要获取微分方程的特解，请使用：`sympy.dsolve` 并传入初始条件：`ics`。

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

equation = sym.Eq(lhs, rhs)
sym.dsolve(equation, y(x), ics={y(x_0): value})
```

例如，要解微分方程：$\frac{dy}{dx} = \cos(x)y$，并满足条件 $y(5) = \pi$，请编写：

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

lhs = sym.diff(y(x), x)
rhs = sym.cos(x) * y(x)
differential_equation = sym.Eq(lhs, rhs)

condition = {y(5): sym.pi}
sym.dsolve(differential_equation, y(x), ics=condition)
```

$y(x) = \pi e^{-\sin(5)} e^{\sin(x)}$

> 此处使用的语法类似于将值代入代数表达式（参见[第 3.3.7 节](#)）。

## 10.3 练习

1.  创建以下微分方程：
    (a) $\frac{dy}{dx} = \cos(x)$
    (b) $\frac{dy}{dx} = 1 - y$
    (c) $\frac{dy}{dx} = \frac{x - 50}{10}$
    (d) $\frac{dy}{dx} = y^2 \ln(x)$
    (e) $\frac{dy}{dx} = (1 + y)^2$

2.  求第 1 题中方程的通解。

3.  求第 1 题中方程在以下特定条件下的特解：
    (a) $y(0) = \pi$
    (b) $y(2) = 3$
    (c) $y(50) = 1$
    (d) $y(e) = 1$
    (e) $y(-1) = 3$

4.  一个种群（$p$）的增长率等于其规模的 1%。
    (a) 定义模拟此情况的微分方程。
    (b) 已知 $p(0) = 5000$，求 5 个时间单位后的种群数量。

5.  一杯热饮的温度变化率与其温度（$T$）和室温（$T_R$）之差成正比。
    (a) 定义模拟此情况的微分方程。
    (b) 求解该微分方程。
    (c) 已知 $T(0) = 100$ 且室温为 $T_R = 20$，求特解。
    (d) 利用特解，确定在已知 3 个时间单位后 $T(3) = 90$ 的情况下，饮品冷却到可饮用温度（80 度）需要多长时间。

## 10.4 补充信息

### 10.4.1 如何求解微分方程组？

给定如下微分方程组：

$$
\begin{cases}
\frac{dx}{dt} = x - y \\
\frac{dy}{dt} = x + y \\
y(0) = 250 \\
y(1) = 300
\end{cases}
$$

你可以使用 `sym.dsolve` 求解，但需要传入一个包含多个方程的可迭代对象，而不是单个微分方程：

```python
import sympy as sym

y = sym.Function("y")
x = sym.Function("x")

t = sym.Symbol("t")
alpha = sym.Symbol("alpha")
beta = sym.Symbol("beta")

system_of_equations = (
    sym.Eq(sym.diff(y(t), t), alpha * x(t)),
    sym.Eq(sym.diff(x(t), t), beta * y(t)),
)
conditions = {y(0): 250, y(1): 300}

y_solution, x_solution = sym.dsolve(system_of_equations,
    ics=conditions, set=True)
x_solution
```

$$x(t) = -\frac{50\beta\left(5e^{\sqrt{\alpha\beta}} - 6\right)e^{\sqrt{\alpha\beta}}e^{-t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left(e^{2\sqrt{\alpha\beta}} - 1\right)} + \frac{50\beta\left(6e^{\sqrt{\alpha\beta}} - 5\right)e^{t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left(e^{2\sqrt{\alpha\beta}} - 1\right)}$$

```python
y_solution
```

$$y(t) = \frac{50\cdot\left(5e^{\sqrt{\alpha\beta}} - 6\right)e^{\sqrt{\alpha\beta}}e^{-t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1} + \frac{50\cdot\left(6e^{\sqrt{\alpha\beta}} - 5\right)e^{t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1}$$

### 10.4.2 如何数值求解微分方程？

有些微分方程没有初等函数的封闭形式解。例如，艾里方程或斯托克斯方程：

$$\frac{d^2y}{dx^2} = xy$$

尝试用 Sympy 求解会得到：

```python
import sympy as sym

y = sym.Function("y")
x = sym.Symbol("x")

equation = sym.Eq(sym.diff(y(x), x, 2), x * y(x))
sym.dsolve(equation, y(x))
```

$y(x) = C_1 Ai(x) + C_2 Bi(x)$

这是 $Ai$ 和 $Bi$ 的线性组合，它们是称为第一类和第二类艾里函数的特殊函数。

使用 `scipy.integrate` 可以数值求解此微分方程。

首先，定义一个新变量 $u = \frac{dy}{dx}$，以便将二阶微分方程表示为一阶微分方程组：

$$
\begin{cases}
\frac{du}{dx} = xy \\
\frac{dy}{dx} = u
\end{cases}
$$

现在定义一个 Python 函数，返回该方程组的右侧：

```python
def diff(state, x):
    """
    Returns the value of the derivates for a given set of state values
    -> (u, y).
    """
    u, y = state
    return x * y, u
```

你可以将此函数传递给 `scipy.integrate.odeint`，这是一个执行微分方程数值积分的工具。注意，它无法处理符号变量，因此需要一个 $(u, y)$ 的初始数值。

```python
import numpy as np
import scipy.integrate

initial_state = (.1, -.5)

xs = np.linspace(0, 1, 50)
states = scipy.integrate.odeint(diff, y0=initial_state, t=xs)
```

> 这里，你利用 numpy 创建了一系列 x 值，用于进行数值积分。

这将返回一个对应于 $(u, y)$ 的 **states** 值数组。

```python
states
```

```
array([[ 0.1        , -0.5        ],
       [ 0.09989617, -0.49795991],
       [ 0.09958578, -0.49592403],
       [ 0.09907053, -0.49389658],
       ...
       [-0.09525243, -0.46835567],
       [-0.10414704, -0.47038996],
       [-0.11327831, -0.47260818],
       [-0.12265169, -0.47501521],
       [-0.13227299, -0.47761605]])
```

**图 10.1** 显示了上述结果的绘图，并与精确的预期值（使用第一类和第二类艾里函数获得）进行了比较。

![](img/f23ddd09adb792a043b70e73c01feaa1_157_0.png)

**图 10.1** 斯托克斯微分方程的数值解与精确解。

![](img/f23ddd09adb792a043b70e73c01feaa1_158_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# III
构建工具

![](img/f23ddd09adb792a043b70e73c01feaa1_160_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 11 变量、条件与循环

在前面的章节中，你已经探索了许多工具，使你能够更高效地运用数学知识。在本书的这一部分，你将开始获取构建此类工具所需的知识。

在本章中，你将学习：
- 创建变量。
- 根据给定条件运行代码。
- 只要满足给定条件就重复执行代码。
- 在给定的可迭代对象上重复执行代码。

## 11.1 教程

你将在此使用计算机获取一些证据，以帮助解决以下问题。考虑以下多项式：

$$p(n) = n^2 + n + 41$$

1.  验证对于 $n \in \mathbb{Z}$ 直到 $n = 20$，$p(n)$ 是否为质数。
2.  $p(n)$ 不再是质数的最小 $n$ 值是多少？

你将首先为 $p(n)$ 定义一个函数：

```python
def p(n):
    """
    Return the value of n ^ 2 + n + 41 for a given value of n.
    """
    return n ** 2 + n + 41
```

你将使用 sympy 来检查一个数是否为质数。

```python
import sympy as sym

sym.isprime(3)
```

True

```python
sym.isprime(4)
```

False

现在，为了回答第一个问题，你将使用列表推导式创建一个布尔变量列表，以确认 $p(n)$ 是否为质数。

> 这类似于[第 7 章](Chapter 7)中的做法。

```python
checks = [sym.isprime(p(n)) for n in range(21)]
checks
```

[True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True,
True]

你可以使用 `all` 工具检查所有布尔值是否为真：

```python
all(checks)
```

True

> 使用列表推导式是重复代码的一种数学方式，但有时使用标准的 `for` 语句以不同方式重复代码可能更有用。

在这种情况下，你可以基本上使用以下方式重复之前的练习：

```python
checks = []
for n in range(21):
    value = p(n)
    is_prime = sym.isprime(value)
    checks.append(is_prime)
all(checks)
```

True

两种方法的主要区别在于，你可以包含多行缩进代码，以便为 `range(21)` 中的每个 `n` 值重复执行。

> 当你知道需要多少次重复时，应使用 `for` 循环或列表推导式。

为了回答第二个问题，你将重复执行代码，直到 $p(n)$ 的值不再是质数。

```python
n = 0
while sym.isprime(p(n)):
    n += 1
n
```

40

> 当你不知道应该重复多少次**但**知道在什么条件下应该重复时，应使用 `while` 循环。

确实，对于 $n = 40$，你有：

## 11.2 操作指南

### 11.2.1 定义整数变量

要定义一个整数变量，请使用赋值运算符 `=`。首先创建变量名，然后是赋值运算符，最后是整数值。

```python
name_of_variable = int_value
```

例如：

```python
year = 2020
year
```

2020

> 选择变量名时需遵循一些规则：

-   不能包含空格，请使用 `_` 代替。
-   不能以数字或其他特殊字符开头。

还有一些重要的命名约定：

-   使用能清晰描述变量含义的明确名称。除非 `i`、`a` 等指代特定的数学变量，否则尽量避免使用。
-   组合单词时不要使用驼峰命名法（CamelCase），而应使用蛇形命名法（snake_case）。这遵循了名为 PEP8 的 Python 编码规范。

### 11.2.2 定义浮点数变量

要定义一个浮点数变量，请使用赋值运算符 `=`。首先创建变量名，然后是赋值运算符，最后是实数值。

```python
name_of_variable = float_value
```

例如：

```python
cms_in_an_inch = 2.54
cms_in_an_inch
```

2.54

### 11.2.3 定义字符串变量

要定义一个字符串变量，请使用赋值运算符 `=`。首先创建变量名，然后是赋值运算符，最后是字符串（即引号内的字符组合）。

```python
name_of_variable = string_value
```

例如：

```python
capital_of_dominica = "roseau"
capital_of_dominica
```

'roseau'

### 11.2.4 定义布尔变量

布尔变量只有两种可能的值：`True` 或 `False`。要定义一个布尔变量，请使用赋值运算符 `=`。首先创建变量名，然后是赋值运算符，最后是布尔值（`True` 或 `False`）。

```python
name_of_variable = boolean_value
```

例如：

```python
john_nash_has_a_nobel = True
john_nash_has_a_nobel
```

True

> 第 6.2.3 节概述了如何从其他变量创建布尔变量。

### 11.2.5 检查变量类型

你可以使用 `type` 工具来获取变量的类型。

```python
type(object)
```

其中 `object` 可以是任何变量。
例如：

```python
year = 2020
type(year)
```

int

```python
cms_in_an_inch = 2.54
type(cms_in_an_inch)
```

float

```python
capital_of_dominica = "roseau"
type(capital_of_dominica)
```

str

如果一个数值变量包含任何小数部分（包括 0），则它被视为浮点数。

### 11.2.6 操作数值变量

数值可以组合以创建新的数值变量。

1.  加法，2 + 2：`2 + 2`；
2.  减法，3 – 1：`3 - 1`；
3.  乘法，3 × 5：`3 * 5`；
4.  除法，20/5：`20 / 5`；
5.  幂运算，2⁴：`2 ** 4`；
6.  整数取余，5 mod 2：`5 % 2`；以及
7.  组合运算，(2³+1)/4：`(2 ** 3 + 1) / 4`；

例如：

```python
cms_in_an_inch = 2.54
average_male_height_in_cms = 170
average_male_height_in_inches = average_male_height_in_cms / cms_in_an_inch
average_male_height_in_inches
```

66.92913385826772

这与第 2.3.6 节所示内容类似。一些语言（包括 Python）提供了“原地”操作变量的快捷方式。以下代码将变量 `money` 替换为自身的 3 倍：

```python
money *= 3
```

这等同于：

```python
money = money * 3
```

### 11.2.7 在字符串中包含变量

可以使用**字符串格式化**在字符串中包含变量。在 Python 中有多种实现方式，但当前的最佳实践是使用 f-字符串。

```python
f"{variable}"
```

例如，以下代码创建了一个使用随机数的字符串：

```python
import random

random.seed(0)
random_number = random.random()
string = f"Here is a random number: {random_number}"
string
```

'Here is a random number: 0.8444218515250481'

### 11.2.8 组合布尔变量集合

给定一个布尔值的可迭代对象，可以使用 `any` 或 `all` 来检查其中是否有任意一个或全部为 `True`：

```python
all(iterable)
```

```python
any(iterable)
```

例如：

```python
iterable = (True, True, False, True, True)
all(iterable)
```

False

```python
any(iterable)
```

True

### 11.2.9 在条件成立时运行代码

向计算机发出指令的一个重要部分是指定何时执行不同的操作。这通过所谓的 `if` 语句来实现。`if` 之后需要一个布尔变量，如果该布尔值为 `True`，则执行其后缩进的代码。否则不执行。

```python
if boolean:
    code to run if boolean is true
else:
    code to run if boolean is false
code to run after either of two previous code blocks are run.
```

> `else` 语句并非总是必需的。特别是在与第 7 章所示的函数结合使用时，通常不需要 `else`。

例如，以下代码选择一个 0 到 100 之间的随机整数，然后根据该数字返回不同的字符串。

```python
import random

random.seed(0)
random_number = random.randint(0, 100)
is_even = random_number % 2 == 0
if is_even:
    message = f"The random number ({random_number}) is even."
else:
    message = f"The random number ({random_number}) is odd."
message
```

'The random number (49) is odd.'

### 11.2.10 为给定变量集重复代码

给定一个可迭代对象，可以为其中的每个项目重复执行某些代码。这通过所谓的 `for` 循环来实现。`for` 之后是一个占位符变量，然后是 `in` 关键字和可迭代对象。之后是将为可迭代对象的每个值重复执行的缩进代码。

```python
for placeholder_variable in iterable:
    code to repeat
```

例如，以下代码将为可迭代对象中的每个给定值打印一条消息：

```python
iterable = ("Dog", 3, 2, -1.0)
for item in iterable:
    type_of_variable = type(item)
    message = f"The variable {item} has type {type_of_variable}"
    print(message)
```

The variable Dog has type <class 'str'>
The variable 3 has type <class 'int'>
The variable 2 has type <class 'int'>
The variable -1.0 has type <class 'float'>

> `for` 循环是大多数编程语言中的常用工具。它们类似于第 7.2.5 节中看到的列表推导式。
> - 当目标是创建一个项目集合时，应专门使用列表推导式。
> - 当每次迭代要运行的代码更复杂时，应使用传统的 `for` 循环。

> `for` 循环的一个常见用例是将其与 `range` 语句结合使用，以重复执行已知次数的代码。

### 11.2.11 在给定条件成立时重复代码

要在条件成立时重复代码，应使用 `while` 循环。与 `if` 语句类似，`while` 之后需要一个布尔变量，如果该布尔值为 `True`，则执行其后缩进的代码。执行后，会再次检查布尔值。当布尔值为 `False` 时，将跳过缩进的代码。

```python
while boolean:
    code to repeat before checking boolean once more
code to run once boolean is False
```

以下是一些反复选择随机整数直到该数字为偶数的代码。

```python
import random

random.seed(4)
selected_integer = random.randint(0, 10)
number_of_selections = 1
while selected_integer % 2 == 1:
    selected_integer = random.randint(0, 10)
    number_of_selections += 1
number_of_selections
```

2

### 11.2.12 遍历两个可迭代对象的项目对

要从两个独立的可迭代对象创建一个新的项目对可迭代对象，请使用 `zip`：

```python
zip(iterable_1, iterable_2)
```

例如：

```python
basket = ("Carrots", "Potatoes", "Strawberries", "Juice", "Ice cream")
prices = (4, 2, 6, 3, 10)
pairs = [(item, price) for item, price in zip(basket, prices)]
pairs
```

```python
[('Carrots', 4),
 ('Potatoes', 2),
 ('Strawberries', 6),
 ('Juice', 3),
 ('Ice cream', 10)]
```

### 11.2.13 遍历可迭代对象的项目并获取其索引

要遍历可迭代对象的项目并跟踪其索引，请使用 `enumerate`：

```python
enumerate(iterable)
```

例如：

```
basket = ("Carrots", "Potatoes", "Strawberries", "Juice", "Ice cream")
indices_and_items = [(count, item) for count, item in
    enumerate(basket)]
indices_and_items
```

```
[(0, 'Carrots'),
(1, 'Potatoes'),
(2, 'Strawberries'),
(3, 'Juice'),
(4, 'Ice cream')]
```

## 11.3 练习

1.  使用 for 循环打印以下每个可迭代对象中变量的类型：
    (a) iterable = (1, 2, 3, 4)
    (b) iterable = (1, 2.0, 3, 4.0)
    (c) iterable = (1, "dog", 0, 3, 4.0)
2.  考虑以下多项式：
    $3n^3 - 183n^2 + 3318n - 18757$
    (a) 使用 `sympy.isprime` 函数，找出使该多项式绝对值不是质数的最小正整数 $n$ 值？
    (b) 在第一个非质数值之前，有多少个不同的质数？（提示：`set` 工具在这里可能很有用。）
3.  对于 $n \in \{0, 10, 100, 2000\}$ 中的每个值，验证以下恒等式：
    $\sum_{i=0}^{n} i = \frac{n(n+1)}{2}$
4.  对于所有小于 5000 的正整数 $n$，验证以下恒等式：
    $\sum_{i=0}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}$
5.  重复以下实验：在 0 到 10 之间随机选择一个整数，直到选中偶数，重复此过程 1000 次。选择到偶数所需的平均次数是多少？

## 11.4 补充信息

### 11.4.1 为什么不能只使用 while 循环？

for 循环允许你遍历任何对象集合。有些语言没有通用的 for 循环。在某些情况下，只能遍历一组整数（类似于 `for i in range(n)` 模式）或只能使用 while 循环。因此，你经常会看到使用 while 循环而不是 for 循环的代码。例如：

```
seasons = ("Winter", "Spring", "Summer", "Autumn")

number_of_seasons = len(seasons)
i = 0
while i < number_of_seasons:
    season = seasons[i]
    print(season)
    i += 1
```

Winter
Spring
Summer
Autumn

上述代码等同于：

```
seasons = ("Winter", "Spring", "Summer", "Autumn")
for season in seasons:
    print(season)
```

Winter
Spring
Summer
Autumn

虽然可以用 while 循环代替 for 循环，但这样做没有任何优势，实际上只有缺点：

-   使用 while 循环需要遍历可迭代对象两次：第一次是使用 `len` 计算其长度，第二次是在 while 语句本身中。
-   代码中出错的可能性更大：在布尔条件中出现“差一”错误并非不可能。
-   可读性较差。

以下是一个好的指导原则：

-   当你知道要遍历什么时，使用 for 循环。
-   当你只知道应该在特定条件下迭代时，使用 while 循环。

### 11.4.2 为什么不应该检查布尔值是否等于 True 或 False

可以通过将另一个布尔值与 True 或 False 进行比较来创建布尔值，例如：

```
boolean = False
boolean == True
```

False

因此，在使用 if 或 while 语句时，你有时可能会看到类似以下的内容：

```
import random

random.seed(4)
selected_integer = random.randint(0, 10)
number_of_selections = 1
while (selected_integer % 2 == 1) == True:
    selected_integer = random.randint(0, 10)
    number_of_selections += 1
number_of_selections
```

2

或者：

```
random.seed(4)
selected_integer = random.randint(0, 10)
number_of_selections = 1
while (selected_integer % 2 == 1):
    selected_integer = random.randint(0, 10)
    number_of_selections += 1
number_of_selections
```

2

然而，这不是最佳实践。更好的方法是使用 `is` 而不是 `==`：

```
import random

random.seed(4)
selected_integer = random.randint(0, 10)
number_of_selections = 1
while (selected_integer % 2 == 1) is True:
    selected_integer = random.randint(0, 10)
    number_of_selections += 1
number_of_selections
```

这是由于当使用 `==` 时，非布尔类型的变量会被转换为布尔值，这可能不是预期的行为。
例如：

```
number = 0
number == False
```

True

然而：

```
number is False
```

False

# 第 12 章

## 函数与数据结构

在前面的章节中，你已经探索了许多工具，这些工具使你能够更有效地运用数学知识。在本章中，你将继续获取构建这些工具所需的知识，涵盖以下主题：

在本章中，你将学习：
-   定义和使用函数。
-   定义和使用各种数据结构。

## 12.1 教程

与第 11 章类似，你将使用计算机来获得问题的数值证据。考虑以下序列：

$$\begin{cases} a_0 = 0, \ a_1 = 1, \ a_n = a_{n-1} + a_{n-2}, n \ge 2 \end{cases}$$

验证以下恒等式对于 $n \le 500$ 成立：

$$\sum_{i=0}^{n} a_i = a_{n+2} - 1$$

你将首先为 $a(n)$ 定义一个函数：

```
import functools

@functools.lru_cache()
def get_fibonacci(n):
    """
    A function to give the nth Fibonacci number using the recursive
    definition.

    Note that this also uses a cache.

    Parameters
    ----------
    n: int
        The index of the Fibonacci number

    Returns
    -------
    int
        The nth Fibonacci number
    """
    if n == 0:
        return 0
    if n == 1:
        return 1
    return get_fibonacci(n - 1) + get_fibonacci(n - 2)
```

> 这在函数定义中使用了 `lru_cache` 进行缓存。这不是必需的，但可以使代码更高效。缓存在[第 8.4.2 节](Section 8.4.2)中介绍。

你将打印前十个数字以确保一切正常：

```
for n in range(10):
    print(get_fibonacci(n))
```

0
1
1
2
3
5
8
13

现在编写一个返回布尔值的函数：如果对于给定的 $n$ 值等式成立，则返回 True，否则返回 False。

```
def check_theorem(n):
    """
    A function that generate the lhs and rhs of the
    following relationship:

    \sum_{i=0}^n a_i = a_{n + 2} - 1

    Where `a_i` is the i-th Fibonacci number.

    It checks if the relationship holds.

    Parameters
    ----------
    n: int
        The index n for which the theorem is to be verified.

    Returns
    -------
    bool
        Whether or not the theorem holds for a given n.
    """
    sum_of_fibonacci = sum(get_fibonacci(i) for i in range(n + 1))
    return sum_of_fibonacci == get_fibonacci(n + 2) - 1
```

为 $n \leq 500$ 生成检查：

```
checks = [check_theorem(n) for n in range(501)]
checks
```

```
[True,
 True,
 True,
 ...
 True,
 True,
 True]
```

确认 checks 中的所有布尔值都是 True：

```
all(checks)
```

True

## 12.2 操作指南

两种重要的数据结构已经在前面的章节中见过：

-   元组：[第 6.2.1 节](Section 6.2.1)。
-   列表：[第 7.2.1 节](Section 7.2.1)。

### 12.2.1 定义函数

参见[第 7.2.2 节](Section 7.2.2)。

### 12.2.2 编写文档字符串

文档字符串是函数的一个属性，用于描述函数是什么。它可以描述函数的功能、实现方式以及/或原因。以下是如何为一个接受变量并返回值的函数编写文档字符串。

```
def name(parameter1, parameter2, ...):
    """
    <A description of what the function is.>

    Parameters
    ----------
    parameter1 : <type of parameter1>
        <description of parameter1>
    parameter2 : <type of parameter2>
        <description of parameter2>
    ...

    Returns
    -------
    <type of what the function returns>
        <description of what the function returns>
    """
    INDENTED BLOCK OF CODE
    return output
```

例如，以下是如何编写一个函数，对于给定的 $x$ 返回 $x^3$：

```
def x_cubed(x):
    """
    Calculates and returns the cube of x. Does this by using Python
    exponentiation.

    Parameters
    ----------
    x : float
        The value of x to be raised to the power 3

    Returns
    -------
    float
        The cube.
    """
    return x ** 3
```

### 12.2.3 创建元组

参见[第 6.2.1 节](Section 6.2.1)。

### 12.2.4 创建列表

参见[第 7.2.1 节](Section 7.2.1)。

### 12.2.5 使用列表推导式创建列表

参见[第 7.2.5 节](Section 7.2.5)。

### 12.2.6 合并列表

给定两个列表，可以使用 `+` 运算符将它们组合起来创建一个新列表：

```
first_list + other_list
```

以下是如何从两个独立的列表创建一个单一列表的示例：

### 12.2.7 向列表追加元素

向列表追加元素使用 `append` 方法。

```python
a_list.append(element)
```

以下是一个向字符串列表追加新字符串的示例：

```python
names = ["Vince", "Zoe", "Julien", "Kaitlynn"]
names.append("Riggins")
names
```

['Vince', 'Zoe', 'Julien', 'Kaitlynn', 'Riggins']

> 无法对 `tuple`（元组）执行此操作，因为元组是**不可变的**。有关列表和元组区别的更多信息，请参阅[第 7.4.1 节](#section-7-4-1)。

### 12.2.8 从列表中移除元素

要从列表中移除指定元素，请使用 `remove` 方法。

```python
a_list.remove(element)
```

以下是一个从数字列表中移除数字的示例：

```python
numbers = [1, 94, 23, 202, 5]
numbers.remove(23)
numbers
```

[1, 94, 202, 5]

> 无法从元组中移除元素，因为元组是不可变的。有关列表和元组区别的更多信息，请参阅第 7.4.1 节。

### 12.2.9 对列表排序

要对列表排序，请使用 `sort` 方法。

```python
a_list.sort()
```

以下是一个示例：

```python
names = ["Vince", "Zoe", "Kaitlynn", "Julien"]
names.sort()
names
```

['Julien', 'Kaitlynn', 'Vince', 'Zoe']

要按相反顺序对列表排序，请使用带有 `reverse=True` 参数的 `sort` 方法。

```python
names.sort(reverse=True)
names
```

['Zoe', 'Vince', 'Kaitlynn', 'Julien']

> 无法对元组排序，因为元组是不可变的。有关列表和元组区别的更多信息，请参阅第 7.4.1 节。

### 12.2.10 从可迭代对象创建排序列表

要从可迭代对象创建排序列表，请使用 `sorted` 函数。

### 用法

```python
sorted(iterable)
```

以下是一个示例：

### Jupyter 输入

```python
tuple_of_numbers = (20, 50, 10, 6, 1, 50, 105)
sorted(tuple_of_numbers)
```

```
[1, 6, 10, 20, 50, 50, 105]
```

### 12.2.11 访问可迭代对象的元素

请参阅[第 6.2.2 节](Section 6.2.2)。

### 12.2.12 查找可迭代对象中元素的索引

要确定可迭代对象中元素的位置，请使用 `index` 方法。

### 用法

```python
iterable.index(element)
```

以下是一个示例：

### Jupyter 输入

```python
numbers = [1, 94, 23, 202, 5]
numbers.index(23)
```

```
2
```

> 回想一下，Python 使用从 0 开始的索引。可迭代对象中的第一个元素索引为 0。

### 12.2.13 使用负索引访问可迭代对象的元素

可以通过使用负索引从可迭代对象的末尾开始计数来访问其元素。

### 用法

```python
iterable[-index_from_end]
```

以下是一个展示如何访问元组中倒数第二个元素的示例：

### Jupyter 输入

```python
basket = ("Carrots", "Potatoes", "Strawberries", "Juice", "Ice cream")
basket[-2]
```

'Juice'

### 12.2.14 切片可迭代对象

要从可迭代对象创建新的可迭代对象，请使用 [] 并指定一个起始（包含）和结束（不包含）索引对。

### 用法

```python
iterable[include_start_index: exclusive_end_index]
```

例如：

### Jupyter 输入

```python
basket = ("Carrots", "Potatoes", "Strawberries", "Juice", "Ice cream")
basket[2: 5]
```

('Strawberries', 'Juice', 'Ice cream')

### 12.2.15 查找可迭代对象中的元素数量

要计算可迭代对象中的元素数量，请使用 len：

### 用法

```python
len(iterable)
```

例如：

```python
basket = ("Carrots", "Potatoes", "Strawberries", "Juice", "Ice cream")
len(basket)
```

5

### 12.2.16 创建集合

集合是不同对象的集合。在 Python 中，可以使用 `set` 命令对任何可迭代对象进行此操作。如果可迭代对象中有非不同的对象，那么这是一种去除重复项的有效方法。

```python
set(iterable)
```

以下是一个创建集合的示例：

```python
iterable = (1, 1, 3, 4, 4, 3, 2, 1, 10)
unique_values = set(iterable)
unique_values
```

{1, 2, 3, 4, 10}

### 12.2.17 执行集合操作

两个集合之间的集合操作可以使用 Python 完成：

- $S_1 \cup S_2$: `set_1 | set_2`
- $S_1 \cap S_2$: `set_1 & set_2`
- $S_1 \setminus S_2$: `set_1 - set_2`
- $S_1 \subseteq S_2$（检查 $S_1$ 是否是 $S_2$ 的子集）: `set_1 <= set_2`

以下是一些执行上述操作的示例：

```python
set_1 = set((1, 2, 3, 4, 5))
set_2 = set((4, 5, 6, 7, 8, 9))

set_1 | set_2
```

{1, 2, 3, 4, 5, 6, 7, 8, 9}

```python
set_1 & set_2
```

{4, 5}

```python
set_1 - set_2
```

{1, 2, 3}

```python
set_1 <= set_2
```

False

### 12.2.18 创建哈希表

列表和元组允许我们根据位置立即检索值。哈希表允许我们创建任意的键值对，这样给定任何键，你都可以立即检索到值。这在 Python 中称为字典，使用 {} 创建，它接受一组键: 值对。

```python
{key_1: value, key_2: value, ...}
```

例如，以下字典将宠物名称映射到它们的年龄：

```python
ages = {"Riggins": 4, "Chick": 7, "Duck": 7}
ages
```

{'Riggins': 4, 'Chick': 7, 'Duck': 7}

要检索值，请使用 [] 将键传递给字典。例如：

```python
ages["Riggins"]
```

4

> 如果使用 [] 检索值时使用的键不在字典中，则会引发错误。

### 12.2.19 访问哈希表中的元素

如[第 12.2.18 节](Section12.2.18)所述，要访问哈希表中键的值，请使用 []。

```python
dictionary[key]
```

也可以使用 `get` 方法。`get` 方法还可以传递一个 `default` 变量的值，当键不在哈希表中时返回该值：

```python
dictionary.get(key, default)
```

例如：

```python
ages = {"Riggins": 4, "Chick": 7, "Duck": 7}
ages.get("Vince", -1)
```

-1

### 12.2.20 遍历哈希表中的键

要遍历哈希表中的键，请使用 `keys()` 方法：

```python
dictionary.keys()
```

例如：

```python
ages = {"Riggins": 4, "Chick": 7, "Duck": 7}
ages.keys()
```

dict_keys(['Riggins', 'Chick', 'Duck'])

### 12.2.21 遍历哈希表中的值

要遍历哈希表中的值，请使用 `values()` 方法：

```python
dictionary.values()
```

例如：

```python
ages = {"Riggins": 4, "Chick": 7, "Duck": 7}
ages.values()
```

```
dict_values([4, 7, 7])
```

### 12.2.22 遍历哈希表中的键值对

要遍历哈希表中的键值对，请使用 `items()` 方法。

### 用法

```python
dictionary.items()
```

例如：

### Jupyter 输入

```python
ages = {"Riggins": 4, "Chick": 7, "Duck": 7}
ages.items()
```

```
dict_items([('Riggins', 4), ('Chick', 7), ('Duck', 7)])
```

## 12.3 练习

1. 编写一个生成 $(n!)$ 的函数。
2. 编写一个生成第 $n$ 个三角形数的函数，定义如下：
$$T_n = \frac{n(n+1)}{2}$$
3. 验证以下恒等式对于正整数 $n \le 500$ 成立：
$$\sum_{i=0}^{n} T_i = \frac{n(n+1)(n+2)}{6}$$
4. 考虑**蒙提霍尔问题** [11]：
    > “假设你参加一个游戏节目，你被给予选择三扇门的机会：一扇门后是一辆汽车；其他门后是山羊。你选择一扇门，比如 1 号门，主持人知道门后是什么，他打开了另一扇门，比如 3 号门，门后是山羊。然后他对你说：‘你想选择 2 号门吗？’
    > 改变你的选择对你有利吗？”
    (a) 编写一个函数，模拟当你“坚持”初始选择时的游戏过程。你可能会发现 `random.shuffle` 和弹出列表很有用。
    (b) 编写一个函数，模拟当你“改变”选择时的游戏过程。你可能会发现从列表中移除元素很有用。
    (c) 使用这两个函数重复游戏过程，并比较获胜的概率。

## 12.4 进一步信息

### 12.4.1 编写文档字符串可以使用哪些格式？

第 12.2.2 节描述的用于编写文档字符串的格式是 Numpy 项目指定的格式。

除此之外，你还可以看到如何指定更多功能：

- 如何指示参数是可选的。
- 如何指定函数可能引发哪些类型的错误。
- 如何指定函数何时是生成器。

还有另外 2 种常见规范：

- Google 的 Python 风格指南。
- Sphinx Python 风格指南。

### 12.4.2 有可用的工具来协助编写文档字符串吗？

darglint 库可用于检查文档字符串是否符合给定格式。

### 12.4.3 除了去除重复项和集合操作之外，使用集合还有什么优势？

集合的一个宝贵用途是高效地识别元素是否在给定的可迭代对象中：

```python
numbers = list(range(100000))
%timeit 100000 in numbers
```

474 µs ± 2.51 µs per loop (mean ± std. dev. of 7 runs, 1,000 loops each)

```python
numbers = set(range(100000))
%timeit 100000 in numbers
```

15.2 ns ± 0.121 ns per loop (mean ± std. dev. of 7 runs, 100,000,000 loops each)

## 面向对象编程

在本书的第一部分，你已经学习了许多用于执行数学技术的工具。其中一个例子是创建符号变量的 `sympy.Symbol` 对象。在本章中，你将看到如何定义类似的数学对象。

本章你将学习：
- 创建对象。
- 为对象赋予属性。
- 在对象上定义方法。
- 从其他对象继承新对象。

## 13.1 教程

你将编写一些代码来创建和操作表达式。使用 `sympy` 时这并非必需，因为所需的所有功能都已在 `sympy` 中提供；然而，这将是一个很好的练习，帮助你理解如何构建此类功能。
考虑以下二次方程：

$$f(x) = 5x^2 + 2x - 7$$
$$g(x) = -4x^2 - 3x + 12$$
$$h(x) = f(x) + g(x)$$

在不使用 `sympy` 的情况下，求出所有二次方程的根。
首先定义一个对象来表示二次方程。这被称为一个类。

```python
import math

class QuadraticExpression:
    """A class for a quadratic expression"""

    def __init__(self, a, b, c):
        self.a = a
        self.b = b
        self.c = c
        self.discriminant = self.b ** 2 - 4 * self.a * self.c

    def get_roots(self):
        """
        Return the real valued roots of the quadratic expression

        Returns
        -------
        array
            The roots of the quadratic
        """
        if self.discriminant >= 0:
            x1 = -(self.b + math.sqrt(self.discriminant)) / (2 * self.a)
            x2 = -(self.b - math.sqrt(self.discriminant)) / (2 * self.a)
            return x1, x2
        return ()

    def __add__(self, other):
        """A magic method: let's us have addition between expressions"""
        return QuadraticExpression(self.a + other.a, self.b + other.b,
                                  self.c + other.c)

    def __repr__(self):
        """A magic method: changes the default way an instance is displayed"""
        return f"Quadratic expression: {self.a} x ^ 2 + {self.b} x + {self.c}"
```

这个类创建了四个函数：

- `__init__`：由于它被 `__`（两个下划线）包围，这是一个魔法函数，在我们创建类的实例时运行。
- `get_roots`：如果判别式为正，则返回两个实数根。
- `__add__`：当使用 `+` 运算符时运行的魔法函数。
- `__repr__`：提供实例字符串表示的魔法函数。

现在使用这个类来解决指定的问题。首先创建对应于 $f$ 和 $g$ 的类的实例。这在后台使用了 `__init__` 函数。

```python
f = QuadraticExpression(a=5, b=2, c=-7)
g = QuadraticExpression(a=-4, b=-3, c=12)
```

你现在可以查看这两个实例。这在后台使用了 `__repr__` 函数：

```python
f
```

Quadratic expression: 5 x ^ 2 + 2 x + -7

```python
g
```

Quadratic expression: -4 x ^ 2 + -3 x + 12

现在你将创建 $h(x) = f(x) + g(x)$。这在后台使用了 `__add__` 函数：

```python
h = f + g
h
```

Quadratic expression: 1 x ^ 2 + -1 x + 5

你现在可以遍历这些二次方程并求出根。这在后台使用了 `get_roots` 函数：

```python
roots = [quadratic.get_roots() for quadratic in (f, g, h)]
roots
```

[(-1.4, 1.0), (1.3971808598447282, -2.1471808598447284), ()]

注意 $f$ 和 $g$ 有实数根，但 $h$ 没有。你可以检查 $h$ 的判别式的值：

```python
h.discriminant
```

-19

你将从 `QuadraticExpression` 创建一个新类，用一个能处理虚数根的新函数替换 `get_roots` 函数，并更新 `__add__` 函数以返回新类的实例。

```python
class QuadraticExpressionWithAllRoots(QuadraticExpression):
    """
    A class for a quadratic expression that can return imaginary roots

    The `get_roots` function returns two tuples of the form (re, im)
    where re is the real part and im is the imaginary part.
    """

    def get_roots(self):
        """
        Return the real valued roots of the quadratic expression

        Returns
        -------
        array
            The roots of the quadratic
        """
        if self.discriminant >= 0:
            x1 = -(self.b + math.sqrt(self.discriminant)) / (2 * self.a)
            x2 = -(self.b - math.sqrt(self.discriminant)) / (2 * self.a)
            return (x1, 0), (x2, 0)

        real_part = self.b / (2 * self.a)
        im1 = math.sqrt(-self.discriminant) / (2 * self.a)
        im2 = -math.sqrt(-self.discriminant) / (2 * self.a)
        return ((real_part, im1), (real_part, im2))

    def __add__(self, other):
        """A special method: let's us have addition between
        expressions"""
        return QuadraticExpressionWithAllRoots(
            self.a + other.a, self.b + other.b, self.c + other.c
        )
```

现在使用这个新类再次定义二次方程：

```python
f = QuadraticExpressionWithAllRoots(a=5, b=2, c=-7)
g = QuadraticExpressionWithAllRoots(a=-4, b=-3, c=12)
h = f + g
```

```python
f
```

Quadratic expression: 5 x ^ 2 + 2 x + -7

```python
g
```

Quadratic expression: -4 x ^ 2 + -3 x + 12

```python
h
```

Quadratic expression: 1 x ^ 2 + -1 x + 5

> 由于以下语句，新类从 `QuadraticExpression` 继承了 `__init__` 和 `__repr__`，因此无需重新定义它们：

```python
class QuadraticExpressionWithAllRoots(QuadraticExpression):
```

你现在可以获取所有二次方程的根：

```python
roots = [quadratic.get_roots() for quadratic in (f, g, h)]
roots
```

[((-1.4, 0), (1.0, 0)),
((1.3971808598447282, 0), (-2.1471808598447284, 0)),
((-0.5, 2.179449471770337), (-0.5, -2.179449471770337))]

## 13.2 操作指南

### 13.2.1 定义一个类

使用 `class` 关键字定义一个类：

```python
class Name:
    """
    A docstring between triple quotation to describe what the class
    represents
    """
    INDENTED BLOCKS OF CODE
```

例如，创建一个表示国家的类：

```python
class Country:
    """
    A class to represent a country
    """
```

### 13.2.2 创建类的实例

定义好类后，使用 `()` 调用它：

```python
Name()
```

例如：

```python
first_country = Country()
first_country
```

<__main__.Country at 0x7f22a8f76e00>

```python
second_country = Country()
second_country
```

<__main__.Country at 0x7f22a8f76e30>

`at <__main__.Country at 0x7f22a8f76e30>` 是指向实例在内存中位置的指针。如果你重新运行代码，该位置将会改变。

### 13.2.3 创建属性

属性是属于类实例的变量。可以使用 `.name_of_variable` 来创建和访问它们。

例如，以下代码创建了属性 `name` 和 `amount_of_magic`：

```python
first_country.name = "narnia"
first_country.amount_of_magic = 500
```

你可以访问它们：

```python
first_country.name
```

'Narnia'

```python
first_country.amount_of_magic
```

500

你可以就地操作它们：

```python
first_country.amount_of_magic += 100
first_country.amount_of_magic
```

600

### 13.2.4 创建并调用方法

方法是属于类的函数。使用 `def` 关键字（define 的缩写）定义一个函数。方法的第一个变量总是调用该方法的特定实例（它是隐式传递的）。

```python
class Name:
    """
    A docstring between triple quotation to describe what the class represents
    """
    def name(self, parameter1, parameter2, ...):
        """
        <A description of what the method is.>

        Parameters
        ----------
        parameter1 : <type of parameter1>
            <description of parameter1>
        parameter2 : <type of parameter2>
            <description of parameter2>
        ...

        Returns
        -------
        <type of what the function returns>
            <description of what the function returns>
        """
```

### 13.2.5 如何创建和调用魔法方法

某些方法可以在特定情况下被调用：

-   创建实例时。
-   想要显示实例时。

这些方法被称为“双下方法”，因为它们都位于两个下划线之间：`__`。在创建实例时被调用的方法称为`__init__`（意为初始化）。例如：

```python
class Country:
    """
    A class to represent a country
    """

    def __init__(self, name, amount_of_magic):
        self.name = name
        self.amount_of_magic = amount_of_magic
```

现在，你无需先创建实例再创建属性，而是可以通过将变量传递给类本身（类会将其传递给`__init__`方法）来同时完成这两件事：

```python
first_country = Country("Narnia", 500)
first_country.name
```

'Narnia'

```python
first_country.amount_of_magic
```

500

返回实例表示形式的方法是`__repr__`。例如：

```python
class Country:
    """
    A class to represent a country
    """

    def __init__(self, name, amount_of_magic):
        self.name = name
        self.amount_of_magic = amount_of_magic

    def __repr__(self):
        """Returns a string representation of the instance"""
        return f"{self.name} with {self.amount_of_magic} magic."
```

```python
first_country = Country("Narnia", 500)
first_country
```

Narnia **with** 500 magic.

还有许多其他魔法方法，例如本章教程中使用的`__add__`方法。

### 13.2.6 使用继承

继承是一种允许你基于一个类创建另一个类的工具。这是通过将旧类传递给新类来实现的。

```python
class New(Old)
```

例如，创建一个`MuggleCountry`类，它重写了`__init__`方法，但保留了[第13.2.5节](#section-13-2-5)中编写的`Country`类的`__repr__`方法：

```python
class MuggleCountry(Country):
    """
    A class to represent a country with no magic. It only requires the
    name on
    initialisation.
    """

    def __init__(self, name):
        self.name = name
        self.amount_of_magic = 0
```

这替换了`__init__`方法，但`__repr__`方法保持不变：

```python
other_country = MuggleCountry("Wales")
other_country
```

Wales **with** 0 magic.

## 13.3 练习

1.  使用[第13.1节](Section 13.1)中创建的类来求以下二次方程的根：
    (a) $f(x) = -4x^2 + x + 6$
    (b) $g(x) = 3x^2 - 6$
    (c) $h(x) = f(x) + g(x)$
2.  为(a)编写一个类，并用它来求以下表达式的根：
    (a) $f(x) = 2x + 6$
    (b) $g(x) = 3x - 6$
    (c) $h(x) = f(x) + g(x)$
3.  如果雨滴随机落在边长为$2r$的正方形上，雨滴落在半径为$r$的内切圆内的概率由下式给出：
    $$P = \frac{\text{圆的面积}}{\text{正方形的面积}} = \frac{\pi r^2}{4r^2} = \frac{\pi}{4}$$
    因此，如果你能近似$P$，那么你就可以用$4P$来近似$\pi$。在本题中，你将编写代码使用random库来近似$P$。
    首先创建以下类：

```python
class Drop:
    """
    A class used to represent a random rain drop falling on a square of length r.
    """

    def __init__(self, r=1):
        self.x = (0.5 - random.random()) * 2 * r
        self.y = (0.5 - random.random()) * 2 * r
        self.in_circle = (self.y) ** 2 + (self.x) ** 2 <= r ** 2
```

注意，上述代码使用了以(0,0)为中心、半径为$r$的圆的方程：
$$x^2 + y^2 \leq r^2$$

要近似$P$，请创建$N = 1000$个Drop实例，并统计其中落在圆内的数量。用此来近似$\pi$。

4.  与第3题类似，近似积分$\int_0^1 1 - x^2 \, dx$。回顾一下，积分对应于曲线下的面积。

## 13.4 补充信息

### 13.4.1 双下划线如何发音？

在`__init__`或`__repr__`等魔法方法中使用的双下划线读作“dunder”。

### 13.4.2 self变量是干什么用的？

在方法中，第一个变量用于引用给定类的实例。按照惯例，使用`self`。
例如，考虑这个类：

```python
class PetDog:
    """
    A class for a Pet.

    Has two methods:
        - `bark` which returns "Woof" as a string.
        - `give_toy` which gives a toy to the dog in question. This
          updates the `toys` attribute.
    """

    def __init__(self):
        self.toys = []

    def bark(self):
        """
        Returns the string Woof.
        """
        return "Woof"

    def give_toy(self, toy):
        """
        Updates the instances toys list.
        """
        self.toys.append(toy)
```

如果你现在创建两只狗：

```python
auraya = PetDog()
riggins = PetDog()
```

它们都没有玩具：

```python
auraya.toys
```

[]

```python
riggins.toys
```

[]

现在，当你想给`riggins`一个玩具时，你需要指定要更新这两个空列表中的哪一个：

```python
riggins.give_toy("ball")
riggins.toys
```

['ball']

然而，`auraya`仍然没有玩具：

```python
auraya.toys
```

[]

当运行`riggins.give_toy("ball")`时，内部的`give_toy`方法将`self`视为`riggins`，因此`self.toys.append(toy)`这一行实际上运行为`riggins.toys.append(toy)`。
变量名`self`是一个约定，而不是功能要求。如果你修改它（例如，通过使用[第13.2.6节](#section-13-2-6)中解释的继承）：

```python
class OtherPetDog(PetDog):
    """
    A class for a Pet.

    Has two methods:
        - `bark` which returns "Woof" as a string.
        - `give_toy` which gives a toy to the dog in question. This
          updates the `toys` attribute.
    """

    def give_toy(the_dog_in_question, toy):
        """
        Updates the instances toys list.
        """
        the_dog_in_question.toys.append(toy)
```

那么你会得到相同的结果：

```python
riggins = OtherPetDog()
riggins.toys
```

[]

```python
riggins.give_toy("ball")
riggins.toys
```

['ball']

实际上，`the_dog_in_question.toys.append(toy)`这一行运行为`riggins.toys.append(toy)`。然而，你应该使用`self`，因为这是约定，并且有助于提高代码的可读性。

### 13.4.3 为什么类使用驼峰命名法而函数使用蛇形命名法？

这是由Python的约定PEP8 [12]规定的。这些约定很重要，因为它们有助于提高代码的可读性。

### 13.4.4 方法和函数有什么区别？

方法是在类上定义的函数，并且总是接受一个参数，该参数是调用该方法的特定实例。

# 14 使用命令行和编辑器

在本书的第一部分，你使用Jupyter笔记本作为Python的接口。这有许多优点，其中最强的是能够在同一文档中包含代码和散文。从本书的这一部分开始，你将探索使用Python的另一种方法，即使用代码编辑器和命令行工具作为与操作系统直接交互的接口。

> 在本章中，你将学习：

-   使用命令行。
-   使用编辑器。

## 14.1 教程

你将在此考虑一个你在第3章中已经解决过的问题，但使用与Jupyter不同的接口来完成。代码本身将是相同的。运行方式会有所不同。

有理化$\frac{1}{\sqrt{2}+1}$的分母

打开一个命令行工具：

1.  在**Windows**上，搜索Anaconda Prompt（安装Anaconda后应该可用）。参见第2章。
2.  在**OS X**上，搜索终端。参见第2章。

无论你使用的是Windows还是MacOS操作系统，你需要输入的命令都会有所不同。首先，列出你当前所在的目录：

在Windows上：

```
Command line input
$ dir
```

在MacOS上：

## 14.2 操作指南

### 14.2.1 使用命令行导航目录

在命令行中，`cd` 命令（“change directory”的缩写）可用于进入指定目录。

**用法**

```
$ cd <directory>
```

> 目标目录必须包含在当前所在的目录中。

例如，要切换到名为 `pfm` 的目录：

**命令行输入**

```
$ cd pfm
```

要返回上一级目录，请使用 `..`：

**命令行输入**

```
$ cd ..
```

### 14.2.2 使用命令行创建新目录

在命令行中，`mkdir` 命令（“make directory”的缩写）可用于创建新目录。

**用法**

```
$ mkdir <directory>
```

例如，要创建一个名为 `scripts` 的目录：

**命令行输入**

```
$ mkdir scripts
```

### 14.2.3 在命令行中查看目录内容

在命令行中，你可以查看当前目录的内容：

- 在 Windows 上使用 `dir`
- 在 OS X 上使用 `ls`

### 14.2.4 运行文件中的 Python 代码

要在命令行中运行文件中的代码，请输入 `python`，后跟文件名。

**用法**

```
$ python <file.py>
```

例如，要运行名为 `main.py` 的文件中的代码：

**命令行输入**

```
$ python main.py
```

### 14.2.5 不使用文件或 Jupyter 运行 Python 代码

在命令行中，如果你输入 `python` 而不传递文件名，这将创建一个提示符，你可以直接在其中编写 Python 代码。

**命令行输入**

```
$ python
```

执行此操作时，你会看到一个带有 `>>>` 的提示符出现，你可以直接在其中输入 Python 代码并按回车键：

```
>>> 2 + 2
4
```

> 这个 Python 接口被称为“读取-求值-打印-循环”，通常简称为 REPL。

> 使用 `python` 是最简单的 Python REPL，还有其他的（例如 `ipython`）。

这个 Python 接口功能相当有限，应仅用于快速访问 Python 以运行简单命令。

### 14.2.6 安装 VScode 插件

VScode 是一个功能强大的编辑器，拥有众多针对不同语言和功能的插件。

要安装特定插件，请在菜单栏中点击 Code > Preferences > Extensions。

在那里，你可以搜索特定插件，并通过点击安装按钮进行安装。

## 14.3 练习

1. 使用 REPL（读取-求值-打印-循环）进行以下计算：
    - (a) 3 + 8
    - (b) 3/7
    - (c) 456/21
    - (d) $\frac{4^3+2}{2\times5} - 5^{\frac{1}{2}}$

2. 为 VScode 安装 Python 插件。

3. 使用命令行和在 VScode 中编写的 Python 脚本来解决以下问题：
    - (a) 求解以下方程：$x^2 - 3x + 2 = 1$。
    - (b) 对以下函数求导：$f(x) = \cos(x)/4$
    - (c) 求矩阵 $A = \begin{pmatrix} 1/5 & 1 \\ 1 & 1 \end{pmatrix}$ 的行列式。
    - (d) 计算从“ABCD”中选取 2 个字母（顺序无关）的方法数。
    - (e) 模拟从一个装有 3 个红色代币、5 个蓝色代币和 1 个黄色代币的袋子中取出一个红色代币的概率。
    - (f) 获取由以下递推关系定义的序列的前五项：
        $\begin{cases} a_0 = 0, \\ a_1 = 2, \\ a_n = 3a_{n-1} + a_{n-2}, n \ge 2 \end{cases}$

4. 在 VScode 中安装“Markdown all in one”插件以处理 Markdown，然后：
    - (a) 创建一个新文件 `main.md`。
    - (b) 在其中编写一些基本的 Markdown。
    - (c) 使用该插件预览渲染后的 Markdown。

## 14.4 补充信息

### 14.4.1 为什么在编辑器中需要使用 print 函数？

使用 Jupyter notebook 时，单元格的最后一行对应于该单元格的输出，并会自动显示。当通过 Python 解释器直接运行在编辑器中编写的代码时，代码没有输出的地方。因此，你需要明确告诉它显示代码，这就是 print 语句的作用。

### 14.4.2 我可以使用 Python 插件从编辑器内部运行我的代码吗？

使用 Python 插件时，会出现一些按钮，让你无需使用命令行即可运行代码。在使用这些按钮之前，最好先熟悉使用命令行工具，以充分理解底层过程。此外，有时在调试时，用户界面本身可能存在问题。

### 14.4.3 我可以在 VScode 中打开 Jupyter notebook 吗？

使用 Python 插件时，实际上可以在 VScode 内部使用 Jupyter notebook。这些 notebook 的外观可能不完全相同，但具有相同的功能，如图 14.7 所示。

### 14.4.4 集成开发环境和编辑器有什么区别？

**集成开发环境**（IDE）是另一种用于编写代码的工具。Python 的一个流行 IDE 是 PyCharm。通常，IDE 是为特定语言设计的强大工具，而编辑器则被设计为轻量级且灵活，可用于多种语言。

尝试使用 IDE 和/或编辑器，找到你偏好的工具，但本书将始终使用 VSCode。

### 14.4.5 我可以使用 \( 和 \) 代替 $ 来编写 LATEX 吗？

使用 Jupyter notebook（参见第 2.5.7 节）或 VScode 的 Markdown 预览功能时，必须使用单个 `$` 和 `$$` 作为数学公式的定界符。

## 第15章
## 模块化

这是三章中的第一章，旨在从编写能运行的代码过渡到编写软件。在本章中，你将学习如何以结构化的方式编写代码。
本章将涵盖：

- 从Python文件中导入代码。
- 将代码分解为模块化组件。

## 15.1 教程

你将在此考虑一个通用类型的具体问题。本章不会过多关注代码本身的编写，而是专注于如何将代码编写成软件，使其不仅能解决特定问题，还能用于处理同类型的其他问题。
考虑棋盘游戏“蛇与梯子”的一个链式模型：

1. 获胜所需的最少回合数是多少？
2. 平均回合数是多少？

为了解决这个问题，你将利用Python库numpy进行高效的数值计算。
你所考虑的问题实际上是概率论中一个称为“链”的数学对象的应用，此处不作详述；然而，相关概念是：在$k$回合后位于第100格的概率可以表示为：

$$(\pi P^k)_{100}$$

其中

$$\pi = \underbrace{(1, 0, \dots, 0)}_{100}$$

且 $P \in \mathbb{R}^{100 \times 100}$；$P_{ij}$ 表示在掷骰子后从第$i$格移动到第$j$格的概率。
各格之间的蛇与梯子如表15.1所示。
矩阵 $P$ 的形式如下：

### 表15.1 蛇与梯子

| 蛇或梯子 | 起点 | 终点 |
| :--- | :--- | :--- |
| 梯子 | 3 | 19 |
| 梯子 | 15 | 37 |
| 梯子 | 22 | 42 |
| 梯子 | 25 | 64 |
| 梯子 | 41 | 73 |
| 梯子 | 53 | 74 |
| 梯子 | 63 | 86 |
| 梯子 | 76 | 91 |
| 梯子 | 84 | 98 |
| 蛇 | 11 | 7 |
| 蛇 | 18 | 13 |
| 蛇 | 28 | 12 |
| 蛇 | 36 | 34 |
| 蛇 | 77 | 16 |
| 蛇 | 47 | 26 |
| 蛇 | 83 | 39 |
| 蛇 | 92 | 75 |
| 蛇 | 99 | 70 |

$$P = \begin{pmatrix} 0 & 1/6 & 1/6 & 0 & 1/6 & 1/6 & 1/6 & 0 & 0 & \dots & 0 \\ 0 & 0 & 1/6 & 0 & 1/6 & 1/6 & 1/6 & 0 & 0 & \dots & 0 \\ \vdots & 0 & 0 & 0 & \ddots & \ddots & \ddots & \ddots & \ddots & \ddots & \vdots \\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 1 \end{pmatrix}$$

注意，由于第3格有梯子：$P_{14} = 0$ 且 $P_{1,20} = 1/6$。$P$ 的第一行/列对应于不在棋盘上的状态。

包含此矩阵 $P$ 的csv文件可在 [https://zenodo.org/record/4236275](https://zenodo.org/record/4236275) 找到。

为了回答第一个问题，你将编写一个函数来计算任意 $\pi$、$k$ 和 $P$ 的 $\pi P^k$：

```python
def get_long_run_state(pi, k, P):
    """
    For a Markov chain with transition matrix P and starting state
    vector pi,
    obtain the state distribution after k steps.

    This is done by computing pi P ^ k

    Parameters
    ----------
    pi : array
        Starting state vector.
    k : int
        Number of iterations.
    P : array
        Transition matrix

    Returns
    -------
    array
        The state vector after k iterations
    """
    return pi @ np.linalg.matrix_power(P, k)
```

对于第二个问题，你将利用一个理论结果：如果 $P$ 具有以下形式：

$$P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix}$$

那么**基本矩阵**定义为：

$$N = (I - Q)^{-1}$$

吸收链的基本矩阵有多种潜在应用。其中之一是计算链被吸收的期望步数，由下式给出：

$$t = N$$

其中是全1列向量。
为了能够编码实现，你需要编写一个函数来计算 $t$，但这需要从 $P$ 中“提取” $Q$：

```python
def compute_t(P):
    """
    For an absorbing Markov chain with transition rate matrix this
    computes the
    vector t which gives the expected number of steps until absorption.

    Note that this does not assume P is in the required format.

    Parameters
    ----------
    P : array
        Transition matrix

    Returns
    -------
    array
        Number of steps until absorption
    """
    indices_without_1_in_diagonal = np.where(P.diagonal() != 1)[0]
    Q = P[indices_without_1_in_diagonal.reshape(-1, 1),
         indices_without_1_in_diagonal]
    number_of_rows, _ = Q.shape
    N = np.linalg.inv(np.eye(number_of_rows) - Q)
    return N @ np.ones(number_of_rows)
```

实际上，你将把这个函数模块化。它做了三件事：

- 从 $P$ 中提取矩阵 $Q$；
- 计算 $N$；
- 计算 $t$。

所有这些任务本身都可能有用，因此你将把这个函数拆分为三个独立的函数：

```python
def extract_Q(P):
    """
    For an absorbing Markov chain with transition rate matrix P this
        computes the
        matrix Q.

    Note that this does not assume that P is in the required format. It
        identifies the rows and columns that have a 1 in the diagonal and
        removes
        them.

    Parameters
    ----------
    P : array
        Transition matrix

    Returns
    -------
    array
        The matrix Q
    """
    indices_without_1_in_diagonal = np.where(P.diagonal() != 1)[0]
    Q = P[indices_without_1_in_diagonal.reshape(-1, 1),
        indices_without_1_in_diagonal]
    return Q

def compute_N(Q):
    """
    For an absorbing Markov chain with transition rate matrix P that
        gives
    matrix Q this computes the fundamental matrix N.

    Parameters
    ----------
    Q : array
        The matrix Q obtained from P

    Returns
    -------
    array
        The fundamental matrix N
    """
    number_of_rows, _ = Q.shape
    N = np.linalg.inv(np.eye(number_of_rows) - Q)
    return N
```

现在你可以用更简单的方式重新定义 `compute_t`：

```python
def compute_t(P):
    """
    For an absorbing Markov chain with transition rate matrix this
        computes the
    vector t which gives the expected number of steps until absorption.

    Note that this does not assume P is in the required format.
    """
    Q = extract_Q(P)
    N = compute_N(Q)
    number_of_rows, _ = Q.shape
    return N @ np.ones(number_of_rows)
```

> 你目前编写的所有代码本质上都是通用的，因此最好放在可以用于任何其他项目的地方。

你将把这三个函数（以及必要的 `import numpy as np` 语句）放入一个名为 `absorption.py` 的文件中，如图15.1所示。

206 ■ Python for Mathematics

![](img/f23ddd09adb792a043b70e73c01feaa1_222_0.png)

图15.1 三个模块化函数在一个Python文件中。

现在你将使用到目前为止完成的所有工作：

- 下载并解压 https://zenodo.org/record/4236275 上的数据。将 main.csv 文件放入 snakes_and_ladders 目录。
- 在 snakes_and_ladders 目录中打开一个Jupyter notebook，并将其命名为 main.ipynb。

目录结构应如下所示：

```
snakes and ladders/
├── absorption.py
├── main.csv
└── main.ipynb
```

现在你可以在notebook中使用所有编写的代码。首先，你可以像导入任何其他Python库一样导入 absorption.py 中的函数：

```python
import absorption
```

你还将导入numpy并用它来读取数据文件：

```python
import numpy as np

P = np.loadtxt("main.csv", delimiter=",")
```

上述命令之所以有效，是因为这3个文件都在同一个目录中。

现在计算最少回合数：

```python
k = 1
pi = np.zeros(101)
pi[0] = 1
while absorption.get_long_run_state(pi, k, P)[-1] == 0:
    k += 1
k
```

可以在六个回合内到达最后一格。
现在计算游戏的平均长度：

```python
t = absorption.compute_t(P)
t[0]
```

43.49196169497175

## 15.2 操作指南

### 15.2.1 从Python文件导入代码

给定一个目录中的 <file.py> 文件，同一目录中的任何其他Python进程都可以像导入普通库一样导入该文件。

```python
import <file>
```

此时，可以通过将 <file.py> 作为库来引用其中的任何Python对象（函数、类、变量）：

### 15.2.2 将代码分解为模块化组件

模块化代码的目标是识别出代码中可以与其他部分分离的特定组件。在实践中，这意味着编写多个函数，这些函数按顺序使用正确的输入和输出来实现一个整体目标。
通常，这使你能够编写更全面的文档字符串，解释实现过程的特定部分。例如，考虑一个在支付小费后分摊账单的问题，以下函数可以实现这一点：

```python
def add_tip_and_get_bill_share(total, tip_proportion,
    number_of_payers):
    """
    This returns the share of a bill to be paid by `number_of_payers`
    ensuring the total paid includes a tip.

    Parameters
    ----------
    total : float
       The total amount of the bill
   tip_proportion : float
       The proportion of the bill that should be added as a tip (a
       number between 0 and 1)
   number_of_payers : int
       The number of people sharing the bill

   Returns
   -------
   float
       The amount each person should contribute
   """
   tip_amount = tip_proportion * total
   total += tip_amount
   return total / number_of_payers
```

你可以验证它是否有效：

```python
add_tip_and_get_bill_share(total=100, tip_proportion=0.2,
    number_of_payers=6)
```

20.0

上述代码的一个改进版本是：

```python
def add_tip(total, tip_proportion):
    """
    This adds the given proportion to a bill total.

    Note that tip_proportion is a number between 0 and 1. A
    tip_proportion of 0 corresponds to no tip and a tip_proportion of 1 corresponds to
    paying the total twice.

    Parameters
    ----------
    total : float
        The total amount of the bill
    tip_proportion : float
        The proportion of the bill that should be added as a tip (a number
        between 0 and 1)

    Returns
    -------
    float
        The total value of the bill (including tip)
    """
    tip_amount = tip_proportion * total
    return total + tip_amount

def get_bill_share(total, number_of_payers):
    """
    This returns the share of a bill by dividing the total by the number of
    payers.

    Parameters
    ----------
    total : float
        The total amount of the bill
    number_of_payers : int
        The number of people sharing the bill

    Returns
    -------
    float
        The amount each person should contribute
    """
    return total / number_of_payers
```

然后，使用上述函数时，你可以明确地写出每个步骤，这确保了操作的清晰性：

```python
total = add_tip(total=100, tip_proportion=0.2)
get_bill_share(total=total, number_of_payers=6)
```

20.0

## 15.3 练习

1.  使用第 15.1 节编写的代码，获取以下转移矩阵的链从第一个状态到吸收状态的平均时间：

(a) $P = \begin{pmatrix} 1/2 & 1/2 \\ 0 & 1 \end{pmatrix}$

(b) $P = \begin{pmatrix} 1/2 & 1/4 & 1/4 \\ 1/3 & 1/3 & 1/3 \\ 0 & 0 & 1 \end{pmatrix}$

(c) $P = \begin{pmatrix} 1 & 0 \\ 1/2 & 1/2 \end{pmatrix}$

(d) $P = \begin{pmatrix} 1/2 & 1/4 & 1/4 \\ 1/3 & 1/3 & 1/3 \\ 1/5 & 0 & 4/5 \end{pmatrix}$

2.  通过创建一个名为 `flip_coin` 的函数来模块化以下代码，该函数接受一个 `probability_of_selecting_heads` 变量。

```python
import random

def sample_experiment(bag):
    """
    This samples a token from a given bag and then
    selects a coin with a given probability.

    If the sampled token is red then the probability
    of selecting heads is 4/5 otherwise it is 2/5.

    This function returns both the selected token
    and the coin face.
    """
    selected_token = random.choice(bag)

    if selected_token == "Red":
        probability_of_selecting_heads = 4 / 5
    else:
        probability_of_selecting_heads = 2 / 5

    if random.random() < probability_of_selecting_heads:
        coin = "Heads"
    else:
        coin = "Tails"
    return selected_token, coin
```

3.  通过编写另外两个函数来模块化以下代码：

-   `get_potential_divisors`：一个函数，用于返回给定 $N$ 的 2 到 $\sqrt{N}$ 之间的整数。
-   `is_divisor`：一个函数，用于检查给定的 $n, N$ 是否满足 $n|N$（“$n$ 整除 $N$”）。

```python
import math

def is_prime(N):
    """
    Checks if a number N is prime by checking all positive
    integers less than sqrt(N) that divide it.

    Note that if N is not a positive integer greater than 1 then it
    does not check: it returns False.
    """
    if N <= 1 or type(N) is not int:
        return False
    for potential_divisor in range(2, int(math.sqrt(N)) + 1):
        if (N % potential_divisor) == 0:
            return False
    return True
```

通过与 `sympy.isprime` 的结果进行比较来确认你的工作。

4.  编写一个 `stats.py` 文件，包含两个函数来实现均值和总体方差的计算。

注意，均值定义为：

$$\bar{x} = \frac{\sum_{i=1}^{N} x_i}{N}$$

总体方差定义为：

$$\sigma^2 = \frac{\sum_{i=1}^{N} (x_i - \bar{x})^2}{N}$$

使用你的函数计算以下数字集合的均值和总体方差：

(a) $S_1 = (1, 2, 3, 4, 4, 4, 4, 4)$
(b) $S_1 = (1)$
(c) $S_1 = (1, 1, 1, 2, 3, 4, 4, 4, 4, 4)$

将你的结果与使用 `statistics.mean` 和 `statistics.pvariance` 的结果进行比较。

## 15.4 补充信息

### 15.4.1 为什么要模块化？

编写代码的最佳实践是将代码分解为模块化部分。以下是 [3] 中描述的一个指导原则：

> “代码应该是显而易见的。当有人需要进行更改时，他们应该能够轻松找到要更改的代码，并快速进行更改，而不会引入任何错误。”

虽然这个指导原则有些模糊，并且与编写整洁代码和重构相关的所有概念都无法在本书中涵盖，但 [4] 中提到的一个具体原则是：

> “函数应该只做一件事。它应该做好这件事。它应该只做这件事。”

在一些关于代码架构的文本中，你会看到关于给定函数中应该有多少行代码的任意规则。拥有一个包含 10 行或更多行代码的函数可能表明它可以被模块化。然而，不建议严格遵守此类规则。有时它们可能增加的复杂性比它们减少的更多。让你的代码清晰，并确保你的函数只做好一件事。

### 15.4.2 为什么我会得到导入错误？

对此最可能的解释是你正在导入一个不在同一目录中的文件，或者你没有使用正确的名称导入该文件。

例如，如果你的代码在 `library` 目录中，但你的笔记本在**不同**的目录中，那么你将得到如下所示的错误：

```python
import library
```

```
ModuleNotFoundError                     Traceback (most recent call last)
Cell In[1], line 1
----> 1 import library

ModuleNotFoundError: No module named 'library'
```

同样，如果你可能错误地将 `library.py` 文件保存为拼写错误的名称，例如：`librery.py`，那么你将得到相同的错误。

### 15.4.3 如何使我的文件可以从其他目录导入？

这属于“打包”的主题范畴。本书不涵盖此内容。

# 16 文档

这是三章中的第二章，旨在从编写可工作的代码转向编写软件。在本章中，你将考虑如何为你的代码编写文档。

> 在本章中，你将涵盖：
*   使用 Diátaxis 框架进行文档编写 [9]。

## 16.1 教程

在本教程中，你将为在 [第 15.1 节](Section 15.1) 中编写的代码编写文档。你首先在 VScode 中创建一个名为 `README.md` 的新文件。

> 你将使用 markdown 编写文档。

首先写下你的库的标题和一句简短的描述。

```markdown
# Absorption

Functionality to study the absorbing Markov chains.
```

### 16.1.1 编写教程

然后你将编写你的第一部分，这是一个**教程**。

> 教程的目标是提供软件的实践介绍和演示。

## Markdown 输入

在本教程中，我们将学习如何使用 `absorption` 库来研究吸收马尔可夫链。关于吸收马尔可夫链的背景信息，我们推荐参考：<https://en.wikipedia.org/wiki/Absorbing_Markov_chain>。

给定一个由以下公式定义的转移矩阵 $P$：

$$
P = \begin{pmatrix}
1/2 & 1/4 & 1/4 \\
1/3 & 1/3 & 1/3 \\
0 & 0 & 1
\end{pmatrix}
$$

我们将首先通过初始向量 $\pi=(1,0,0)$ 来观察链随时间的演变。在下一个代码片段中，我们将导入必要的库并创建 $P$ 和 $\pi$：

```python
import numpy as np

import absorption

pi = np.array([1, 0, 0])
P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
```

现在我们观察向量 $\pi$ 随时间的变化：

```python
for k in range(10):
    print(absorption.get_long_run_state(pi, k, P))
```

输出结果如下：

```
[1. 0. 0.]
[0.5 0.25 0.25]
[0.33333333 0.20833333 0.45833333]
[0.23611111 0.15277778 0.61111111]
[0.16898148 0.1099537  0.72106481]
[0.12114198 0.0788966  0.79996142]
[0.08686986 0.05658436 0.85654578]
[0.06229638 0.04057892 0.8971247 ]
[0.0446745 0.0291004 0.9262251]
[0.03203738 0.02086876 0.94709386]
```

我们看到，正如预期的那样，随着时间的推移，处于第三个状态（即吸收状态）的概率在增加。

我们也可以使用 `absorption` 来获取从每个状态到吸收的平均步数：

```python
absorption.compute_t(P)
```

输出结果如下：

```
array([3.66666667, 3.33333333])
```

我们看到，从第一个状态出发的预期步数略多于从第二个状态出发的步数。

这个**教程**部分允许代码的新手了解其预期的使用方式。

### 16.1.2 编写操作指南

在下一节中，你将编写一系列**操作指南**，这针对的是那些可能已经完成了教程并希望直接了解如何执行特定任务的人。

在你目前所写内容的正下方写上：

## 操作指南

### 如何计算给定步数后系统的长期状态

给定一个转移矩阵 $P$ 和一个状态向量 $\pi$，系统在 $k$ 步后的状态由以下公式给出：

```python
import numpy as np

import absorption

pi = np.array([0, 1, 0])
P = np.array([[1 / 3, 1 / 3, 1 / 3], [1 / 4, 1 / 4, 1 / 2], [0, 0, 1]])
absorption.get_long_run_state(pi=pi, k=10, P=P)
```

输出结果如下：

```
array([0.0019552, 0.0019552, 0.9960896])
```

### 如何提取瞬态状态转移子矩阵 $Q$

给定一个转移矩阵 $P$，可以提取出对应于瞬态（即非吸收）状态之间转移的子矩阵 $Q$：

```python
import numpy as np

import absorption

P = np.array([[1 / 3, 1 / 3, 1 / 3], [0, 1, 0], [1 / 4, 1 / 4, 1 / 2]])
absorption.extract_Q(P=P)
```

输出结果如下：

```
array([[0.33333333, 0.33333333],
       [0.25       , 0.5        ]])
```

### 如何计算基本矩阵 $N$

给定一个转移矩阵 $P$，可以得到基本矩阵 $N$：

```python
import numpy as np

import absorption

P = np.array([[1 / 3, 1 / 3, 1 / 3], [0, 1, 0], [1 / 4, 1 / 4, 1 / 2]])
Q = absorption.extract_Q(P=P)
absorption.compute_N(Q=Q)
```

输出结果如下：

```
array([[2.        , 1.33333333],
       [1.        , 2.66666667]])
```

### 如何计算吸收前的平均步数

给定一个转移矩阵 $P$ 和一个状态向量 $\pi$，可以得到从所有状态到吸收的平均步数：

```python
import numpy as np

import absorption

P = np.array([[1 / 3, 1 / 3, 1 / 3], [0, 1, 0], [1 / 4, 1 / 4, 1 / 2]])
absorption.compute_t(P=P)
```

输出结果如下：

```
array([3.33333333, 3.66666667])
```

这个**操作指南**部分是执行由该软件实现的特定任务的高效指令集合。

### 16.1.3 编写解释部分

在下一节中，你将编写**解释**部分，旨在提供更深入的理解，不一定直接与代码相关。

## 解释

### 吸收马尔可夫链简介

具有给定转移矩阵 $P$ 的马尔可夫链是一个根据 $P$ 给出的概率随机从一个状态转移到另一个状态的系统。

例如：

$$
P = \begin{pmatrix}
1 / 3 & 1 / 3 & 1 / 3 \\
0 & 1 & 0 \\
1 / 4 & 1 / 4 & 1 / 2
\end{pmatrix}
$$

对应的马尔可夫链有 3 个状态，并且：

- $P_{11}=1/3$ 表示当处于状态 1 时，有 1/3 的概率停留在状态 1。
- $P_{23}=0$ 表示当处于状态 2 时，转移到状态 1 的概率为 0。
- $P_{22}=1$ 实际上意味着一旦我们处于状态 2，下一个状态只能是状态 2。

一般来说：

$$
P_{ij} > 0 \text{ for all } ij
$$

$$
\sum_{j=0}^{|P|} P_{ij} = 1 \text{ for all } i
$$

如果 $P_{ii}=1$，则状态 $i$ 是一个吸收状态，无法再发生进一步的变化。

在吸收马尔可夫链的情况下，可以测量许多量。

### 计算给定迭代次数后的状态

给定一个描述系统状态的向量 $\pi$ 和一个转移矩阵 $P$，系统在 $k$ 次迭代后的状态将由以下向量给出：

$$
\pi P ^ k
$$

### 转移矩阵的标准形式

当转移矩阵 $P$ 可以写成以下形式时，它就是标准形式：

$$
P =
\left(\begin{array}{c|c}
Q & R \hline
0 & I
\end{array}\right)
$$

其中 $Q$ 是非吸收状态之间转移的矩阵。

例如，$P$ 的标准形式将是：

$$
\begin{pmatrix}
1 / 3 & 1 / 3 & 1 / 3 \\
1 / 4 & 1 / 2 & 1 / 4 \\
0 & 0 & 1
\end{pmatrix}
$$

这将给出：

$$
Q = \begin{pmatrix}
1 / 3 & 1 / 3 \\
1 / 4 & 1 / 2
\end{pmatrix}
$$

### 基本矩阵

给定 $Q$，基本矩阵 $N$ 定义为：

$$N = (I - Q) ^{-1}$$

$N_{ij}$ 对应于链从状态 $i$ 开始，将处于状态 $j$ 的预期次数。

### 吸收前的预期步数

给定 $N$，吸收前的预期步数由以下向量给出：

$$
t = N \mathbb{1}
$$

其中 $\mathbb{1}$ 表示一个全为 1 的向量。

这个**解释**部分提供了关于代码如何工作的背景阅读材料。

### 16.1.4 编写参考部分

在下一节中，你将编写**参考**部分，旨在成为参考材料的简洁集合。

## 参考

### 功能列表

`absorption` 中编写了以下函数：

- `get_long_run_state`
- `extract_Q`
- `compute_N`
- `compute_t`

# 参考文献

关于吸收马尔可夫链的维基百科页面对该主题进行了很好的概述：<https://en.wikipedia.org/wiki/Absorbing_Markov_chain>

以下文本是关于马尔可夫链的推荐参考书：
> Stewart, William J. Probability, Markov chains, queues, and simulation: the mathematical basis of performance modelling. Princeton university press, 2009.

图 16.1 显示了在 VScode 中 Markdown 文件的开头及其预览。请注意，Markdown all in one 插件确保了数学公式能够渲染，有关安装插件的信息，请参见第 14.2.6 节。

![](img/f23ddd09adb792a043b70e73c01feaa1_238_0.png)

图 16.1 在 VScode 中显示渲染预览的 README.md 文件（使用 Markdown all in one 插件）。

## 16.2 操作指南

### 16.2.1 编写文档

遵循 Diátaxis 框架 [9] 来编写文档。这涉及根据读者的不同目标，将你的文档分为四个不同的部分。

- 教程：用于学习。
- 操作指南：用于实现特定目标。
- 解释：用于理解。
- 参考：用于查找信息。

#### 16.2.1.1 编写教程

教程应包括带有预期行为的分步说明。这不应侧重于任何更深层次的解释。

一个类比是教一个年幼的蹒跚学步的孩子搭建玩具火车轨道。他们不需要知道火车如何通过轨道的物理原理。他们只需要看到如何铺设轨道部件。

#### 16.2.1.2 如何编写操作指南

操作指南应提供关于如何解决特定问题的快速且切中要点的描述。

一个类比是食谱。食谱不一定解释如何切洋葱和/或为什么要切洋葱。它会告诉你如何切洋葱作为烹饪特定菜肴的一个步骤。

#### 16.2.1.3 如何编写解释部分

解释部分应提供对代码背后概念的更深入理解。

另一个与食谱相关的类比是一本关于味觉化学以及为什么切碎的洋葱能为菜肴增添特定风味的书。

#### 16.2.1.4 如何编写参考部分

参考部分应提供特定工具、命令以及背景阅读材料的概述。

### 16.2.2 编写 Markdown

#### 16.2.2.1 如何在 Markdown 中包含章节标题

要在 Markdown 中包含章节标题，请使用 #。# 的数量对应于章节标题的级别。

```
# 章节
```

例如：

```
# absorption 库

用于研究吸收马尔可夫链的功能。
```

#### 16.2.2.2 在 Markdown 中包含代码

要在 Markdown 中包含代码，请使用三个 ` 符号，后跟语言名称：

```
<language>

<code>
```

例如：

```python
import sympy as sym

x = sym.Symbol('x')
```

也可以使用缩进块在 Markdown 中包含代码：
例如：

```
Here is some code:

    import sympy as sym

    x = sym.Symbol('x')
```

> 使用缩进块不允许指定语言，并且在与其他嵌套语句组合时可能导致错误。

#### 16.2.2.3 如何在 Markdown 中包含超链接

要在 Markdown 中包含超链接，请使用 []() 语法：

```
[text](url)
```

例如：

```markdown
The [Online Encyclopedia of Integer Sequences](https://oeis.org) is a good resources for studying resources.
```

#### 16.2.2.4 如何在 Markdown 中包含图片

要在 Markdown 中包含图片，请使用 ![]()：

```markdown
![caption](path)
```

例如：

```markdown
Here is an image:

![An image](image.jpg)
```

> 如果图片文件与 Markdown 文件不在同一目录中，则文件路径必须正确。

## 16.3 练习

为在 [第 15 章](#) 练习中编写的 `statistics.py` 文件编写文档。

## 16.4 补充信息

### 16.4.1 什么是文档？

文档可以有多种不同的解释。一个很好的定义在 [5] 中给出。

> “将有价值的知识传递给现在以及未来其他人的过程。”

> 重要的是要认识到，文档的目标可能是软件作者自己在未来某个时候。

文档有两种类型：

- **内部文档**，包括文档字符串和良好的变量名选择。
- **外部文档**，包括 README.md 和其他独立文档。

对于一个软件项目要有良好的文档，它需要**同时具备**内部和外部文档。

在 [5] 中，文档有四个属性：

- 可靠：需要准确。
- 低投入：当代码库发生更改时，更新应只需最少的工作量。
- 协作：它应该是一个可以进行协作的工具。
- 深入：它应该提供信息，不仅能够使用代码，还能理解为何做出某些设计决策的具体原因。

### 16.4.2 文档中四个独立部分的目的是什么？

如 [9] 中所讨论的：

> “教程是引导读者通过一系列步骤完成某种项目的课程。它们是你的项目需要用来向初学者展示他们可以用它实现某些东西的东西。”

> “操作指南引导读者通过解决现实世界问题所需的步骤。”

> “参考指南是对机器及其操作方式的技术描述。”

> “解释或讨论澄清并阐明特定主题。它们拓宽了文档对某个主题的覆盖范围。”

在描述项目时，这四个主题之间的界限变得模糊是很自然的。因此，将它们明确分为四个独立部分可确保读者能够专门找到他们需要的内容。

### 16.4.3 在 README.md 文件中编写文档有哪些替代方案？

单个 README.md 文件是开始记录代码的好方法。然而，随着项目的增长，使用一些其他工具可能是有益的。一个这样的例子是使用 sphinx。它使用一种不同的标记语言，称为 **restructured text**，有助于构建更复杂的文档，如果需要，还可以与代码本身进行接口。例如，可以将代码文档字符串直接包含在文档中（这是添加到参考部分的好方法）。

# 第 17 章
测试

这是第三章也是最后一章，展示了如何从编写可工作的代码转向编写软件。在本章中，你将考虑如何为你的软件编写自动化测试。

> 在本章中，你将涵盖：
> * 用于测试代码的断言语句。
> * 测试文档。

## 17.1 教程

在本教程中，你将编写代码以确保你在第 15 章和第 16 章教程中编写的软件的正确性。
`absorption.py` 的软件实际上跨越两个独立的文件：

- `absorption.py`：源代码。你将使用**单元测试**来检查它。
- `README.md`：文档。你将使用**文档测试**来检查它。

### 17.1.1 为代码编写测试

回顾第 15.1 节中在 `absorption.py` 中编写的代码，有四个函数需要测试：

- `get_long_run_state`
- `extract_Q`
- `compute_N`
- `compute_t`

在包含 `absorption.py` 的目录中，创建一个名为 `test_absorption.py` 的新 Python 文件。
编写以下函数来测试 `absorption.py` 中的每个函数：

```python
import numpy as np

import absorption

def test_long_run_state_for_known_number_of_states():
    """
    This tests the `long_run_state` for a small example matrix
    """
    pi = np.array([1, 0, 0])
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
    pi_after_5_steps = absorption.get_long_run_state(pi=pi, k=5, P=P)
    assert np.array_equal(pi_after_5_steps, pi @ np.linalg.matrix_power(P, 5)), "Did not get expected result for pi after 5 steps"

def test_long_run_state_when_starting_in_absorbing_state():
    """
    This tests the `long_run_state` for a small example matrix.

    In this test we start in the absorbing state, the state vector should not
    change.
    """
    pi = np.array([0, 0, 1])
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
    pi_after_5_steps = absorption.get_long_run_state(pi=pi, k=5, P=P)
    assert np.array_equal(pi_after_5_steps, pi)

test_long_run_state_for_known_number_of_states()
test_long_run_state_when_starting_in_absorbing_state()
```

> 你编写的两个函数不包含 `return` 语句，而是包含一个 `assert` 语句。`assert` 后跟两个由逗号分隔的值：
> 1. 一个为 True 或 False 的布尔值。
> 2. 如果布尔值为 “False” 则输出的字符串。

要运行这些测试，请在命令行运行脚本：

```
Command line input
$ python test_absorption.py
```

运行测试时，如果一切正确，将没有输出：2 个函数已被调用，并且断言已**通过**。参见 [图 17.1](#figure-17-1)。

![](img/f23ddd09adb792a043b70e73c01feaa1_245_0.png)

图 17.1 运行测试没有错误。

对于 `absorption.py` 中的 4 个函数中的每一个，你现在可以添加更多测试，并确保它们也在最后被调用。完整的 `test_absorption.py` 文件应如下所示：

```python
import numpy as np

import absorption

def test_long_run_state_for_known_number_of_states():
    """
    This tests the `long_run_state` for a small example matrix
    """
    pi = np.array([1, 0, 0])
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
    pi_after_5_steps = absorption.get_long_run_state(pi=pi, k=5, P=P)
    assert np.array_equal(pi_after_5_steps, pi @ np.linalg.matrix_power(P, 5)), "Did not get expected result for pi after 5 steps"

def test_long_run_state_when_starting_in_absorbing_state():
    """
    This tests the `long_run_state` for a small example matrix.

    In this test we start in the absorbing state, the state vector
    should not
    change.
    """
    pi = np.array([0, 0, 1])
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0,
    1]])
    pi_after_5_steps = absorption.get_long_run_state(pi=pi, k=5, P=P)
    assert np.array_equal(pi_after_5_steps, pi)

def test_extract_Q():
    """
    This tests that the submatrix Q can be extracted from a given
    matrix P.
    """
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0,
    1]])
    Q = absorption.extract_Q(P)
    expected_Q = np.array([[1 / 2, 1 / 4], [1 / 3, 1 / 3]])
    assert np.array_equal(Q, expected_Q), f"The expected Q did not
    match, the code obtained {Q}"

def test_compute_N():
    """
    This tests the computation of the fundamental matrix N
    """
    P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0,
    1]])
    Q = absorption.extract_Q(P)
    N = absorption.compute_N(Q)
    expected_N = np.array([[8 / 3, 1], [4 / 3, 2]])
    assert np.allclose(N, expected_N), f"The expected N did not match,
    the code obtained {N}"

def test_compute_t():
    """
    This tests the computation of the number of steps until absorption
    t.
    """
```

### 17.1.2 测试文档

为了能够检查文档中编写的 Python 代码（参见[第 16 章](Chapter 16)）是否正确，你需要使用特定格式编写代码：

-   `>>>` 表示 Python 代码
-   `...` 表示多行 Python 代码的后续行。
-   不需要任何符号来表示预期输出。

例如，在[第 16.1 节](Section 16.1)中，你编写了：

```python
import numpy as np

import absorption

pi = np.array([1, 0, 0])
P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
```

我们现在来看向量 $\pi$ 如何随时间变化：

```python
for k in range(10):
    print(absorption.get_long_run_state(pi, k, P))
```

这将给出：

```
[1. 0. 0.]
[0.5 0.25 0.25]
[0.33333333 0.20833333 0.45833333]
[0.23611111 0.15277778 0.61111111]
[0.16898148 0.1099537 0.72106481]
[0.12114198 0.0788966 0.79996142]
[0.08686986 0.05658436 0.85654578]
[0.06229638 0.04057892 0.8971247 ]
[0.0446745 0.0291004 0.9262251]
[0.03203738 0.02086876 0.94709386]
```

你需要将上述内容修改为：

```python
>>> import numpy as np
>>> import absorption
>>> pi = np.array([1, 0, 0])
>>> P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
```

我们现在来看向量 $\pi$ 如何随时间变化：

```python
>>> for k in range(10):
...     print(absorption.get_long_run_state(pi, k, P))
[1. 0. 0.]
[0.5 0.25 0.25]
[0.33333333 0.20833333 0.45833333]
[0.23611111 0.15277778 0.61111111]
[0.16898148 0.1099537 0.72106481]
[0.12114198 0.0788966 0.79996142]
[0.08686986 0.05658436 0.85654578]
[0.06229638 0.04057892 0.8971247 ]
[0.0446745 0.0291004 0.9262251]
[0.03203738 0.02086876 0.94709386]
```

要测试文档是否给出了所写的结果，请在命令行运行以下命令：

```
命令行输入
$ python -m doctest README.md
```

测试文档时，如果没有错误，将没有输出，如图 17.3 所示。

与测试代码类似，如果文档中包含错误，运行 doctest 时将显示错误。如图 17.4 所示，其中最终输出被更改为包含错误：写入了 -1 而不是 0.94709386。

以下是文档的完整修改教程：

```markdown
# Absorption

用于研究吸收马尔可夫链的功能。

## 教程

在本教程中，我们将看到如何使用 `absorption` 来研究吸收马尔可夫链。关于吸收马尔可夫链的一些背景信息，我们建议：<https://en.wikipedia.org/wiki/Absorbing_Markov_chain>。

给定由以下定义的转移矩阵 $P$：

$$
P = \begin{pmatrix}
1/2 & 1/4 & 1/4 \\
1/3 & 1/3 & 1/3 \\
0 & 0 & 1
\end{pmatrix}
$$

我们将首先通过从初始向量 $\pi=(1,0,0)$ 开始，观察链如何随时间演变。在下一个代码片段中，我们将导入必要的库并创建 $P$ 和 $\pi$：

```python
>>> import numpy as np
>>> import absorption
>>> pi = np.array([1, 0, 0])
>>> P = np.array([[1 / 2, 1 / 4, 1 / 4], [1 / 3, 1 / 3, 1 / 3], [0, 0, 1]])
```

我们现在来看向量 $\pi$ 如何随时间变化：

```python
>>> for k in range(10):
...     print(absorption.get_long_run_state(pi, k, P))
[1. 0. 0.]
[0.5  0.25 0.25]
[0.33333333 0.20833333 0.45833333]
[0.23611111 0.15277778 0.61111111]
[0.16898148 0.1099537  0.72106481]
[0.12114198 0.0788966  0.79996142]
[0.08686986 0.05658436 0.85654578]
[0.06229638 0.04057892 0.8971247 ]
[0.0446745  0.0291004  0.9262251]
[0.03203738 0.02086876 0.94709386]
```

我们看到，正如预期的那样，随时间推移，处于第三个状态（即吸收状态）的概率增加了。

我们也可以使用 `absorption` 来获取从每个状态到吸收的平均步数：

```python
>>> absorption.compute_t(P)
array([3.66666667, 3.33333333])
```

我们看到，从第一个状态出发的预期步数略多于从第二个状态出发的。
```

### 17.1.3 记录测试

最后，记录如何运行测试非常重要。**参考**部分是放置此内容的合适位置。将以下内容添加到 README.md 文件中：

```markdown
### 测试软件

测试代码：

$ python test_absorption.py

测试文档：

$ python -m doctest README.md
```

## 17.2 操作指南

### 17.2.1 编写 assert 语句

assert 语句后面跟着 2 个值：一个布尔值和一个可选的字符串，如果布尔值为 False，则返回该字符串。

```python
assert boolean, string
```

例如，给定一个将变量加一的函数：

```python
def add_one(a):
    """
    返回 a + 1
    """
    return a + 1
```

你可以断言预期的行为：

```python
assert add_one(5) == 6, "函数给出了错误的答案。"
```

请注意，如果你更改函数以包含错误，例如，这里加 2 而不是 1，并运行相同的 assert，你也会得到一个错误以及指定的字符串。

```python
def add_one(a):
    """
    返回 a + 1
    """
    return a + 2

assert add_one(5) == 6, "函数给出了错误的答案。"
```

```
AssertionError
Cell In[3], line 8
      2 """
      3 返回 a + 1
      4 """
      5 return a + 2
----> 8 assert add_one(5) == 6, "函数给出了错误的答案。"

AssertionError: 函数给出了错误的答案。
```

### 17.2.2 为行为随机的代码编写 assert 语句

当对行为随机的代码进行断言时，请使用第 7.2.9 节中描述的种子设置。

例如：

```python
import random

def roll_a_dice():
    """
    选择一个 1 到 6（包含）之间的随机整数
    """
    return random.choice(range(1, 7))
```

要测试这一点，请包含多个种子断言：

```python
random.seed(0)
assert roll_a_dice() == 4, "种子 0 未给出预期结果"
random.seed(1)
assert roll_a_dice() == 2, "种子 1 未给出预期结果"
random.seed(2)
assert roll_a_dice() == 1, "种子 2 未给出预期结果"
random.seed(3)
assert roll_a_dice() == 2, "种子 3 未给出预期结果"
```

你也可以检查多次重复后的行为：

```python
random.seed(0)
samples = [roll_a_dice() for repetition in range(1000)]
all_values = {1, 2, 3, 4, 5, 6}
assert set(samples) == all_values, "在 1000 次重复中未获得所有值"
```

你还可以确认给定值的计数是否符合预期：

```python
assert [samples.count(k) for k in range(1, 7)] == [193, 150, 166, 170, 152, 169], "值的计数未给出预期计数"
```

> 最后一个断言使用了列表上的 count 方法，该方法计算列表中给定项目的数量。

### 17.2.3 编写测试文件

要编写测试，应将断言语句放入与代码分开的文件中，并放在函数中。

例如，如果 dice.py 文件包含：

### 17.2.4 格式化文档测试

在文档中编写代码时，如果使用特定格式编写，那么 Python 可以用来确认代码及其输出是否正确。

```
>>> <python_code>
<expected_output>
>>> <python_code_over_multiple_lines>
... <python_code_over_multiple_lines>
<expected_output>
```

- `>>>` 标记 Python 语句的开始。
- `...` 用于语句跨越多行的情况。
- 预期输出写在 Python 语句之后。

例如，如果你正在为以下写在 `dice.py` 文件中的代码编写文档：

```python
import random

def roll_a_dice():
    """
    Pick a random integer between 1 and 6 (inclusive)
    """
    return random.choice(range(1, 7))
```

你会这样写：

```
>>> import dice
>>> random.seed(0)
>>> dice.roll_a_dice()
4
```

### 17.2.5 运行文档测试

给定一个包含文档测试的文件，要运行它们，请在命令行输入以下内容：

```
$ python -m doctest <file>
```

例如：

```
$ python -m doctest README.md
```

## 17.3 练习

为第 15 章和第 16 章练习中编写的 `statistics.py` 文件编写测试。运行这些测试。

## 17.4 补充信息

### 17.4.1 为什么测试要写成函数？

在第 17.1 节中，你使用函数内的 `assert` 语句编写了所有测试。**从技术上讲**，这并非必要，因为你可以编写一个包含所有 `assert` 语句的脚本，将它们一个接一个地放置。

不推荐这样做：通过使用函数，你直接拥有一个记录测试的地方（在文档字符串中），并且测试本身被模块化了。此外，这实际上是在使用第 17.4.2 节所述的更高效的测试运行方式时编写测试的方法。

### 17.4.2 有没有更高效的运行测试的方法？

将测试编写为脚本并直接运行有一个直接的问题：一旦第一个 `assert` 语句失败，其余的语句就不会运行。

有一个名为 `pytest` [7] 的 Python 库用于运行测试。

### 17.4.3 应该测试什么？

对此的简短回答是，所有软件都应该被测试，而软件由文档和代码组成。

请注意，通常仅以一种方式测试一个函数是不够的。例如，考虑一个根据某些输入的奇偶性执行两种不同操作的函数：

```python
def feedback_on_guess(guess, chosen_number):
    """
    Returns whether or not a guess is:

    - Larger than a chosen_number
    - Smaller than a chosen_number
    - Equal to a chosen number
    """
    if guess < chosen_number:
        return "Guess is lower than chosen number"
    if guess > chosen_number:
        return "Guess is larger than chosen number"
    return "Guess is equal to chosen number"
```

在这种情况下，你需要编写至少三个测试来检查这三种行为。在实践中，可能存在一些未被测试的功能，但这应该被明确说明。应该编写解释缺乏测试的文档。

### 17.4.4 为什么需要文档测试？

文档测试的目的是确保文档中编写的代码是正确的。

重要的是不要使用文档测试来测试代码的功能：这可能会使文档不清晰。

### 17.4.5 什么是测试驱动开发？

测试驱动开发是在编写代码之前编写测试的开发过程。虽然这看起来可能违反直觉，但它实际上是编写健壮代码的一种高效方法。

在实践中，过程如下：

1.  为某个新功能编写一个测试。
2.  运行测试以确认它失败（因为功能尚未编写）。
3.  编写该功能。
4.  运行测试。
5.  修改测试和/或功能。

步骤 4 和 5 可能会重复多次。

[8] 对测试驱动开发进行了很好的概述。

### 17.4.6 模块化、文档和测试之间有什么关系？

在第 15、16 和 17 章中，讨论了三个从编写可工作的代码到编写可靠软件的概念：

-   模块化。
-   文档。
-   测试。

实际上，**所有这三个**概念都密切相关，并且是优秀软件的基础。图 17.5 展示了这一点。

![](img/f23ddd09adb792a043b70e73c01feaa1_260_0.png)

图 17.5 模块化、文档和测试之间的关系。

# IV

## 关于本书

![](img/f23ddd09adb792a043b70e73c01feaa1_262_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 第 18 章
## 本书是如何编写的

本章包含一些关于本书本身的特定信息。
本书使用 Jupyterbook [2] 编写。
源文件采用 myst 格式编写，这是一种用于 Jupyter notebooks 的纯文本格式。这确保了：

-   notebooks 能够被有效地进行版本控制。
-   代码的输出是实际的计算结果。

本书中进行的计算使用的是 Python 版本 3.10.14。
使用的库版本为：

-   jupyter 版本 1.0.0。
-   matching 版本 1.4.3。
-   matplotlib 版本 3.9.0。
-   numpy 版本 1.26.4。
-   scipy 版本 1.13.0。
-   sympy 版本 1.12。

![](img/f23ddd09adb792a043b70e73c01feaa1_264_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 参考文献

-   [1] José Carlos Bautista. *Mathematics and Python Programming*. [Lulu.com](https://www.lulu.com), 2014.
-   [2] Executable Books Community. Jupyter book, February 2021.
-   [3] Martin Fowler. *Refactoring: improving the design of existing code*. Addison-Wesley Professional, 2018.
-   [4] Robert C Martin. *Clean code: a handbook of agile software craftsmanship*. Pearson Education, 2009.
-   [5] Cyrille Martraire. *Living documentation: continuous knowledge sharing by design*. Addison-Wesley, Boston, 2019.
-   [6] Sam Morley. *Applying Math with Python: Over 70 practical recipes for solving real-world computational math problems*. Packt Publishing Ltd, 2022.
-   [7] Bruno Oliveira. *pytest Quick Start Guide: Write better Python code with simple and maintainable tests*. Packt Publishing Ltd, 2018.
-   [8] Harry Percival. *Test-driven development with Python: obey the testing goat: using Django, Selenium, and JavaScript*. "O'Reilly Media, Inc.", 2014.
-   [9] Daniele Procida. Diátaxis documentation framework.
-   [10] Amit Saha. *Doing Math with Python: Use Programming to Explore Algebra, Statistics, Calculus, and More!*. No Starch Press, 2015.
-   [11] Steve Selvin. Monty hall problem. *American Statistician*, 29(3):134–134, 1975.
-   [12] Guido van Rossum, Barry Warsaw, and Nick Coghlan. Style guide for Python code. PEP 8, 2001.

## 索引

- 艾里函数，140，141
- 贝叶斯定理，87
- 双变量，110，118
- 集中趋势，110，118
- 配方法，27，29
- 行列式，56，57，59，60，63
- Diataxis，214
- 微分，45，46，53
- 判别式，29，178
- 斐波那契，105
- 积分，45，49
- 逆，56，57，60，62，63
- 极限，45，49，52，54
- 最佳拟合线，110，117，118，129
- 线性表达式，187
- 马尔可夫，201，203，210
- 自然对数，116
- 正态分布，110
- 素数，145–147，157
- 二次，27，29，37–39，176
- 随机数，80
- 随机样本，80，110
- 递归，102
- 离散度，110，118
- 斯托克斯方程，139