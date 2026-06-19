
![](img/cover.jpg)

![封面：《Python for Mathematics》，Chapman & Hall/CRC Python 系列，作者 Vincent Knight，由 CRC Press 出版，Taylor and Francis Group，Boca Raton, London, New York，CRC Press 是 Taylor and Francis Group 的印记，一家 informa 企业，一本 Chapman and Hall 书籍。](img/cover.jpg)

# Chapman & Hall/CRC Python 系列

Python 已被评为最受欢迎的编程语言，并在教育和工业界得到广泛应用。本系列丛书将为学生和专业人士提供一系列关于 Python 的书籍。系列中的书目将帮助用户在入门和高级水平上学习这门语言，并探索其在数据科学、人工智能和机器学习中的众多应用。系列书目还可辅以 Jupyter 笔记本。

**Python Packages**

*Tomas Beuzen and Tiffany-Anne Timbers*

**Statistics and Data Visualisation with Python**

*Jesús Rogel-Salazar*

**Introduction to Python for Humanists**

*William J.B. Mattingly*

**Python for Scientific Computation and Artificial Intelligence**

*Stephen Lynch*

**Learning Professional Python Volume 1: The Basics**

*Usharani Bhimavarapu and Jude D. Hemanth*

**Learning Professional Python Volume 2: Advanced**

*Usharani Bhimavarapu and Jude D. Hemanth*

**Learning Advanced Python from Open Source Projects**

*Rongpeng Li*

**Foundations of Data Science with Python**

*John Mark Shea*

**Data Mining with Python: Theory, Applications, and Case Studies**

*Di Wu*

**A Simple Introduction to Python**

*Stephen Lynch*

**Introduction to Python: with Applications in Optimization, Image and Video Processing, and Machine Learning**

*David Baez-Lopez and David Alfredo Báez Villegas*

**Tidy Finance with Python**

*Christoph Frey, Christoph Scheuch, Stefan Voigt, and Patrick Weiss*

**Introduction to Quantitative Social Science with Python**

*Weiqi Zhang and Dmitry Zinoviev*

**Python Programming for Mathematics**

*Julien Guillod*

**Geocomputation with Python**

*Michael Dorman, Anita Graser, Jakub Nowosad, and Robin Lovelace*

**Python for Mathematics**

*Vincent Knight*

**BiteSize Python for Absolute Beginners: With Practice Labs, Real-World Examples, and Generative AI Assistance**

*Di Wu*

有关本系列的更多信息，请访问：[`www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH`](https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH)

封面图片：Mendin\Shutterstock

第一版出版于 2025 年

由 CRC Press 出版

2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及由 CRC Press 出版

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press 是 Taylor & Francis Group, LLC 的印记*

© 2025 Vincent Knight

我们已尽合理努力出版可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权持有者，如果未获得以这种形式出版的许可，我们向版权持有者致歉。如果任何版权材料未被确认，请写信告知我们，以便我们在任何未来的重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式通过任何电子、机械或其他方式（无论是现在已知的还是未来发明的）进行重印、复制、传输或利用，包括影印、缩微拍摄和录制，或在任何信息存储或检索系统中使用，未经出版商书面许可。

要获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](https://www.copyright.com)或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于 CCC 上不可用的作品，请联系 mpkbookspermissions@tandf.co.uk

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-58817-9 (精装)

ISBN: 978-1-032-58218-4 (平装)

ISBN: 978-1-003-45186-0 (电子书)

DOI: [10.1201/9781003451860](https://doi.org/10.1201/9781003451860)

由 KnowledgeWorks Global Ltd.使用 Latin Modern 字体排版

出版者注：本书由作者提供的付印稿编制而成。

*献给 Daniele，愿阅读本书的人能学到我从你那里学到的一小部分。我感激我们的友谊。*

# 前言

欢迎阅读本书。

这不是一本教你如何通过编程来做数学的书。有很多优秀的书籍做到了这一点 [1, 6, 10]。本书是为那些希望学习如何使用编程工具来辅助数学学习的人而写的。

数学通常被认为是解决问题。在中学，这可能是需要求解的一组二次方程，或者需要计算特定一手牌的概率。

随着数学学习的深入，这门学科就不再仅仅是通过机械计算来解决问题，而是更多地运用我们的数学知识和洞察力来选择**要解决哪些问题**。

这正是本书试图解决的问题。它旨在成为一本用户指南，介绍如何使用 Python 编程语言来减少机械计算，从而为真正的数学思考留出更多空间。

虽然任何书籍都不应试图阻止数学家拿起笔和纸思考问题，但本书确实旨在展示现代数学家如何用公开可用的 Python 工具来替代他们部分笔头工作。例如，第 3 章涵盖了如何通过基本上只是写下等式来求解方程。第 7 章则模拟了特定事件的概率。

在本书的第二部分，采用了更传统的 Python 编程方法来展示如何构建工具。这不仅涵盖了通常教授的编程技术，还深入探讨了工业界使用的软件开发原则。例如，第 16 章涵盖了为软件编写文档的现代方法，第 17 章涵盖了如何编写测试软件的代码。

无论你是经验丰富的专业数学家，想了解使用 Python 的一些最佳实践，或者更典型地，如果你是一名对本书涵盖的数学主题有理解的大一学生，本书都适合你。希望你喜欢它。

# I 概述

# 第 1 章 引言

DOI: [10.1201/9781003451860-1](https://doi.org/10.1201/9781003451860-1)

## 1.1 本书适合谁？

本书旨在向读者介绍**用于**数学的编程。

假设读者习惯于解决以下形式的中学数学问题：

给定函数 *f* : ℝ → ℝ，定义为 *f*(*x*) = *x*² − 3*x* + 1，求该函数的全局最小值。

要解决这个问题，你需要运用**数学知识**：

1.  对 *f*(*x*) 求导得到 $\frac{df}{dx}$；

2.  令 $\frac{df}{dx} = 0$；

3.  对前一个方程的解使用二阶导数检验。

对于这三个步骤中的每一步，你通常会运用我们的**数学技巧**：

1.  对 *f*(*x*) 求导：

    $$\begin{array}{l} \begin{array}{l} {\frac{df}{dx} = 2x - 3} \end{array} \end{array}$$

2.  令 $\frac{df}{dx} = 0$：

    $$\begin{array}{l} \begin{array}{l} {2x - 3 = 0\Rightarrow x = 3/2} \end{array} \end{array}$$

3.  对解使用二阶导数检验：




$$\begin{array}{l} \begin{array}{l} {\frac{d^{2}f}{dx^{2}} = 2 > 0\text{~对于所有~}x\text{~值}} \end{array} \end{array}$$

因此，*x* = 3/2 是该函数的全局最小值点。

随着你作为数学家的成长，**数学知识**比**数学技巧**更为重要：通常，知道该做什么才是真正的难题，而不是拥有执行它的技术能力。

这正是本书将涵盖的内容：**编程**使你能够指示计算机执行数学技巧。

例如，你将学习如何通过指示计算机执行特定的**数学技巧**来解决上述问题。

**本书涵盖如何向计算机发出正确的指令。**

以下是一个示例；目前不必过于担心所使用的具体代码：

**对 *f*(*x*) 求导得到 $\frac{df}{dx}$**

$$\begin{array}{l} {2x - 3} \end{array}$$

**令** $\frac{df}{dx} = 0$

$$\begin{array}{l} \left\{ \frac{3}{2} \right\} \end{array}$$

**对解使用二阶导数检验**

$$\begin{array}{l} 2 \end{array}$$

图 1.1 展示了一个总结。

![一个流程图，展示了一个常见的数学问题，引出解决它所需的数学知识，然后是所使用的数学技巧。](img/fig1_1.jpg)

图 1.1 本书中的知识与技巧。

### 1.1.1 本书与同类书籍有何不同？

本书的传统结构可能会将章节重新排序如下：

1.  第 2 章

2.  关于变量的章节（见第 11 章）

3.  关于条件语句的章节（见第 11 章）

4.  关于循环的章节（见第 11 章）

5.  关于函数的章节（见第 12 章）

6.  关于数据结构的章节（见第 12 章）

7.  第 13 章

8.  关于 Sympy 的章节（概述第 3–5 章和第 10 章的主题）

9.  第 6 章

10.  第 7 章

11.  第 8 章

12.  第 9 章

13.  第 14 章

14.  第 15 章

15.  第 16 章

16.  第 17 章

选择*颠倒*这种结构，从实际用例（而非代码片段）开始，是经过深思熟虑的。第 3–10 章涵盖的工具可以在几乎没有编程知识的情况下使用，只需要理解数学。在此之后，第 11–13 章涵盖的主题让读者扩展知识并学习编程基础。第 14–17 章涵盖的主题和技术展示了现代研究软件是如何设计的。

## 1.2 本书包含什么？

大多数编程书籍向读者介绍编程的基本构件，并逐步构建到使用更复杂的工具来完成特定目的。

这类似于教某人如何锻造金属以制造钉子，然后慢慢过渡到使用更复杂的工具（如电动工具）来建造房屋。

本书将采取不同的方式：你将从使用和理解对数学家有帮助的工具开始。在本书的后半部分，你将学习基本构件，并能够构建自己的复杂工具。

### 1.2.1 本书是如何组织的？

本书分为两部分：

1.  数学工具，以及

2.  构建工具。

本书的第一部分不会使用任何新颖的数学知识。相反，你将考虑一些中学阶段通常涵盖的数学主题。

*   代数运算

*   微积分（微分和积分）

*   组合数学（排列和组合）

*   概率论

*   线性代数

*   数列

*   统计学

*   微分方程

你将处理的问题在呈现和描述上力求熟悉。**不同之处**在于，不会进行任何**手工**计算。你将使用编程语言来执行所有计算。

在本书的第二部分，你将被鼓励构建自己的工具来解决你选择的问题。

每章将包含四个部分：

*   教程：你将被引导解决一个问题。你将被明确告知该做什么以及预期什么。

*   操作指南部分：这将是一个更简短、更简洁的部分，详细说明如何执行特定操作。

*   补充信息部分：这部分将包含进一步资源的参考文献，以及本章中特定内容的背景信息和常见问题的答案。

*   练习部分：这将是一系列你可以练习的习题。

本书涵盖了许多不同的 Python 库、编程技术和框架：

*   Diátaxis（第 16 章）

*   递归（第 8 章）；

*   itertools（第 6 章）

*   random（第 7 章）

*   statistics（第 9 章）

*   sympy（第 3–5 章，第 10 章）；

### 1.2.2 如何使用本书？

欢迎读者以任何他们认为有用的方式使用本书；然而，本书的设计考虑了以下建议：

*   首先跟随教程进行。执行步骤并观察结果。不期望读者在完成教程时对给定主题有深入的理解。这里的目标是达到一定程度的熟悉。

*   完成教程后，学习操作指南部分。通过这一部分，通过与教程中采取的步骤建立联系来获得更深入的理解。**在完成操作指南部分后，希望读者能够理解教程中采取的所有步骤**。

*   练习部分是读者练习操作指南部分主题的机会。

*   完成这三个部分后，一些读者可能会有进一步的问题，或者想找到关于给定主题的更多信息。这在补充信息部分中有所涵盖。

### 1.2.3 本书中的代码是如何显示的？

在本书中，你将看到代码以多种不同格式显示。最常见的是以下格式：

```
 4
```

这显示为编程工具 "Jupyter" 的输入，该工具在第 2 章中有详细描述。除了输入，它还会显示输出（如上所示）。

你将看到特定代码命令的典型使用说明：

你将看到如何编写一种称为 "markdown" 的特定语言（在第 2 和 16 章中涵盖）：

在第 14–17 章中，你还将看到保存到 Python 文件中的 Python 代码：

你还将看到为命令行工具编写的命令。这是你在第 2 章中启动 "Jupyter" 的方式，但将在第 14 章中更正式地介绍。

请注意，当某些代码行很长时，它们可能包含回车符（↪）：

回车符应被忽略，因为它仅因页面宽度的物理限制而出现在书中。代码仍应写为单行。

## 1.3 本书**不**是什么？

感谢出版商的开明理解，本书有一个在线版本。因此，有两件特定的事情不在本书中，但可在在线版本中找到：

1.  练习题的解答；





2.  一系列补充信息章节；这涵盖了特定工具，如用于数值数学的`numpy`，以及关于使用 Jupyter 内核的更详细描述。

除了这两项内容，编写修正、更多练习和新的补充信息章节将继续添加到在线版本中。

# II 数学工具

# 第 2 章 使用笔记本

DOI: [10.1201/9781003451860-2](https://doi.org/10.1201/9781003451860-2)

## 2.1 引言

在微积分诞生之际，有两位数学家因其形式化/发明而受到赞誉：

*   艾萨克·牛顿

*   戈特弗里德·莱布尼茨

牛顿和莱布尼茨所采用方法的一个区别在于他们的符号。牛顿将函数`f`的导数表示为：

$$\begin{array}{l} {Df} \end{array}$$

莱布尼茨则使用现在更常用的符号表示导数：

$$\begin{array}{l} \frac{df}{dx} \end{array}$$

数学本身并未改变：改变的是用于交流它的语言/符号。同样，当通过代码向计算机发出指令时，也有许多符号，更常被称为语言可供选择。本书将使用一种名为`Python`的语言。`Python`最初是作为一种教学语言设计的，但现在在学术界和工业界都很流行。

## 2.2 教程

本教程将引导读者了解使用 Jupyter 笔记本的示例。Jupyter 是本书第一部分使用的 Python 编程语言的接口。

### 2.2.1 安装

1.  导航至 [`www.anaconda.com/products/individual`](https://www.anaconda.com/products/individual)。

2.  识别并下载适用于您操作系统（Windows、MacOS、Linux）的 Python 3 版本。

3.  运行安装程序。我建议在安装过程中使用默认选项。

### 2.2.2 启动 Jupyter 笔记本服务器

打开命令行工具：

1.  在**MacOS**上搜索终端。参见图 2.1。

2.  在**Windows**上搜索 Anaconda Prompt（安装 Anaconda 后应该可用）。参见图 2.2。

![显示 Mac OS 上终端应用程序的截图。](img/fig2_1.jpg)

图 2.1 在 MacOS 上启动笔记本服务器。

![显示 Windows 上 Anaconda Prompt 应用程序的截图。](img/fig2_2.jpg)

图 2.2 在 Windows 上启动笔记本服务器。

在命令行工具中输入（不带$）：

按键盘上的 Enter 键。

这将在您的浏览器中打开一个新页面。顶部的 URL 栏应显示类似以下内容：[`localhost:8888/tree`](http://localhost:8888/tree)。这是 Jupyter 服务器的通用界面。它显示了您计算机上的通用文件结构，如图 2.3 所示。

![显示 jupyter 笔记本界面的截图，其中包含一组文件和“New”按钮](img/fig2_3.jpg)

图 2.3 Jupyter 笔记本界面。

### 2.2.3 创建新笔记本

在右上角，单击 New 按钮（图 2.4）并单击 Notebook。随后会出现一个提示，要求选择要使用的编程语言，这被称为内核：选择 Python 3。通过单击“Untitled”并更改名称来更改笔记本的名称。您将其命名为“introduction”，如图 2.5 所示。

![显示 Jupyter 笔记本界面的截图。“New”按钮已被点击，显示了选项列表，其中包括“Notebook/Python 3”。](img/fig2_4.jpg)

图 2.4 创建新笔记本。

![显示“Rename Notebook”界面的截图。“Untitled”一词被高亮显示。](img/fig2_5.jpg)

图 2.5 更改笔记本名称。

### 2.2.4 组织您的文件

打开您的文件浏览器：

1.  **Windows**上的文件资源管理器（参见图 2.7）

2.  **MacOS**上的 Finder（参见图 2.6）

    ![此截图显示了带有文件结构的 Finder 窗口。](img/fig2_6.jpg)

    图 2.6 在 MacOS 上创建新目录。

    ![此截图显示了带有文件结构的文件资源管理器。](img/fig2_7.jpg)

    图 2.7 在 Windows 上创建新目录。

导航到您的笔记本所在位置（这可能不会立即显现）：您应该会看到一个`introduction.ipynb`文件。使用您的文件浏览器，在计算机上找到一个您希望保存本书文件的位置：

1.  创建一个名为`pfm`的新目录（“Python for Mathematics”的缩写）；

2.  在该目录内创建一个名为`nbs`的新目录（“Notebooks”的缩写）；

3.  将`introduction.ipynb`文件移动到此`nbs`目录中。

### 2.2.5 编写一些基本的 Python 代码

返回 Jupyter 笔记本服务器（在您的浏览器中）。使用界面导航到`pfm`目录，然后进入其中的`nbs`目录，并打开`introduction.ipynb`笔记本。

![显示 Jupyter 笔记本界面的截图。一个目录树被蓝色框出，显示：“Desktop/cfm/nbs”，其中还包含一个“introduction.ipynb”文件。](img/fig2_8.jpg)

图 2.8 打开笔记本。

在第一个可用的“单元格”中编写以下计算：

完成后，单击图 2.9 中所示的 Run 按钮。您也可以使用`Shift + Enter`作为键盘快捷键。

$$\begin{array}{l} 2 \end{array}$$

![显示 Jupyter 笔记本界面的截图。“Run”按钮被蓝色圈出。](img/fig2_9.jpg)

图 2.9 运行代码。

图 2.9 显示了两个不同的内容：

1.  输入：这是指示 Python 使用加法数学技术来计算`2 + 2`。

2.  输出：显示 Python 根据指令返回的结果。

### 2.2.6 编写 Markdown

使用 Jupyter 笔记本的原因之一是它允许用户使用一种称为 markdown 的东西同时包含代码和交流。创建一个新单元格，并将单元格类型更改为 Markdown。现在在其中编写以下内容：

运行后，它应该看起来像图 2.10。

![Jupyter 界面的截图。这显示了描述一些数学内容的已渲染 markdown。它包括渲染的数学公式。](img/fig2_10.jpg)

图 2.10 渲染 markdown。

### 2.2.7 将笔记本保存为其他格式

单击 File 和 Download As，这将显示 Jupyter 笔记本可以导出的多种格式。其中一些可能需要您计算机上安装其他工具，但一个便携的选择是 HTML。单击 HTML (.html)。现在使用您的文件浏览器打开下载的文件。这将在您的浏览器中打开您正在处理的文件的静态版本。这是一种与可能没有 Jupyter（甚至没有 Python）的人分享您工作成果的有用方式。

## 2.3 操作指南

### 2.3.1 安装 Anaconda

1.  导航至 [`www.anaconda.com/download/success`](https://www.anaconda.com/download/success)

2.  下载适用于您操作系统的 anaconda 发行版

3.  运行安装程序

### 2.3.2 启动 Jupyter 笔记本服务器

1.  在 Windows 上打开命令行工具（Anaconda prompt），在 OS X 上打开终端；

2.  输入`jupyter notebook`并按 Enter 键

### 2.3.3 创建新笔记本

1.  使用 Jupyter 界面导航到您想要的位置；

2.  单击右上角的新建按钮；

3.  重命名笔记本（将左上角的 Untitled 更改为您的选择）。

### 2.3.4 查找/打开笔记本

使用文件浏览器，您可以浏览计算机上的目录和文件。Jupyter 笔记本显示为带有`.ipynb`扩展名的通用文件。




你无法通过双击来打开这些文件，需要通过 Jupyter 界面进行导航。

### 2.3.5 运行 Python 代码

在 Jupyter notebook 的单元格中编写指令，例如：

然后点击运行按钮或使用 `Shift + Enter` 作为键盘快捷键。

### 2.3.6 执行基本算术运算

以下算术运算的 Python 代码为：

1.  加法，2 + 2：`2 + 2`；

2.  减法，3 − 1：`3 - 1`；

3.  乘法，3 × 5：`3 * 5`；

4.  除法，20/5：`20 / 5`；

5.  求幂，2⁴：`2 ** 4`；

6.  整数余数，5 *mod* 2：`5 % 2`；

7.  组合运算，$\frac{2^{3} + 1}{4}$：`(2 ** 3 + 1) / 4`；

**请注意**，给计算机的指令（通过你编写的代码）必须是明确的。例如，Python 中的 ∧ 符号并不表示求幂。如果你输入 `2 ∧ 4`，将会得到一个错误。在后面的章节中，你将看到执行更复杂运算的具体指令是什么。

### 2.3.7 编写 Markdown

要编写 Markdown，请点击一个单元格并将其类型更改为 Markdown。你可以通过点击 Cell，Cell Type 或使用菜单栏中的滚轮来完成此操作。Markdown 是一种轻量级标记语言，允许你编写并包含各种类型的格式，包括：

1.  标题；

2.  粗体和斜体；

3.  有序和无序列表；

4.  代码（仅显示但不运行）；

5.  超链接

关于编写 Markdown 的更详细指南，请参见 第 16.2.2 节。

### 2.3.8 编写基本 LaTeX

Jupyter notebook 允许 Markdown 单元格不仅包含 Markdown，还可以使用另一种称为 LaTeX 的标记语言包含数学公式。以下是算术运算语法的简要概述：

*   `$a+b$` 显示为：*a* + *b*：

*   `$a-b$` 显示为：*a* − *b*

*   `$-a$` 显示为：−*a*

*   `$ab$` 显示为 *ab*

*   `$a\cdot b$` 显示为 *a* ⋅ *b*

*   `$a\times b$` 显示为 *a* × *b*

*   `$a/b$` 显示为 *a*/*b*

*   `$\frac{a}{b}$` 显示为 $\frac{a}{b}$

*   `$a ∧ b$` 显示为 *a^b*

`$<expression>$` 分隔符创建所谓的“内联”数学环境。你可以将其更改为 `$$ <expression> $$` 以显示“显示数学”。

你可以编写矩阵：

```
 \begin{pmatrix}
  a&b\\
  c&d\\
  e&f\\
\end{pmatrix}
```

显示为：

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} a & b \\ c & d \\ e & f \end{pmatrix} \end{array} \end{array}$$

你可以编写积分：

```
 $$
     \int_{0}ˆ{\infty}x dx
$$
```

显示为：

$$\begin{array}{l} \begin{array}{l} {\int_{0}^{\infty}xdx} \end{array} \end{array}$$

你可以编写求和：

```
 $$
     \sum_{0}ˆ{n}i
$$
```

显示为：

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{0}^{n}i} \end{array} \end{array}$$

### 2.3.9 将输出保存为其他格式

点击 File，然后选择 Download as，并选择你想要使用的格式。HTML 是一种可移植的选项，可以在大多数设备上查看，但请注意，你无法运行单元格：你下载的是笔记本的静态版本。

## 2.4 练习

1.  创建一个新的 notebook 并将其重命名为“exercises”。使用文件浏览器导航到它，确保你能找到它。

2.  编写并运行一些 Python 代码来执行以下计算。

    1.  `3 + 8`

    2.  `3/7`

    3.  `456/21`

    4.  `$\frac{4^{3} + 2}{2 \times 5} - 5^{\frac{1}{2}}$`

3.  编写一个包含以下内容的 Markdown 单元格，并查看渲染后的版本：

    ```
     # Euler's equation

    $$
    e ˆ {i\pi} = -1
    $$
    ```

4.  通过编写 Markdown 来渲染以下表达式。

    1.  `$\frac{4^{3} + 2}{2 \times 5}$`

    2.  `$- 5^{\frac{1}{2}}$`

    3.  `$\frac{df}{dx}$`

    4.  `∫[5]¹²*x*²*d**x*`

    5.  `$\begin{pmatrix} 4 & 12 & 3 \\ 2 & x & i \end{pmatrix}$`

5.  将你的 notebook 保存为 HTML 并打开查看。

6.  下载位于 `10.5281/zenodo.7118738` 的 notebook，并检查你是否能够打开它。

## 2.5 补充信息

### 2.5.1 为什么使用 Anaconda？

Python 是一款免费且开源的软件。它受欢迎的主要原因之一是存在许多能与之良好协作的独立工具，这些工具被称为库。有时安装这些库可能需要了解一些潜在的陷阱。在科学界，Anaconda 发行版被开发出来，旨在提供一个单一的下载包，其中不仅包含 Python，还包含许多常用的库。

### 2.5.2 为什么使用 Jupyter？

编写和运行 Python 有多种方式：

1.  使用像 Jupyter 这样的交互式笔记本环境；

2.  使用集成开发环境和/或编辑器。

本书的第二部分将使用编辑器。Jupyter 的一个优势在于它允许你在代码中包含交流（通过 Markdown 编写）。这使你能够使用代码并描述你使用它的目的。另一个优点是它允许你立即将输出与输入并列显示。Jupyter 作为编辑器存在一些局限性，这就是为什么你将在课程的第二部分探索使用一个强大的编辑器。总的来说：

1.  Jupyter 是交互式使用和交流代码的绝佳方式；

2.  集成开发环境和/或编辑器是编写软件的正确工具。

在本书中，你将学习如何根据不同的任务以适当的方式使用这两种方法。对于第一部分，代码将以交互方式使用，因此你将使用 Jupyter notebook。

### 2.5.3 为什么我不能双击 Jupyter notebook 文件？

当你双击一个文件时，你的计算机会在应用程序中打开它，因为为特定的文件扩展名设置了默认值。例如，双击 `main.docx` 将自动使用文字处理器（如 Microsoft Word）打开文档。这是因为文件具有扩展名 `.docx`，并且你的操作系统已设置任何具有该扩展名的文件都将在该特定应用程序中打开。你也可以打开应用程序，导航到文件并直接打开它。

对于 Jupyter notebook，操作系统没有设置默认值，因为打开它的应用程序实际上是你浏览器中的本地 Web 服务器。因此，你没有选择，需要在 Jupyter 界面中打开它。

### 2.5.4 在哪里可以找到使用 Jupyter 的键盘快捷键？

在 notebook 中，如果你转到菜单栏并点击 Help，然后点击 Keyboard Shortcuts，你会发现许多有用的键盘快捷键。

例如，在单元格上按 `Esc` 然后按 `m` 将把单元格转换为 Markdown 单元格。

### 2.5.5 什么是 Markdown？

如 [`www.markdownguide.org/getting-started/`](https://www.markdownguide.org/getting-started/) 所述：

> “Markdown 是一种轻量级标记语言，你可以用它向纯文本文档添加格式元素。由 John Gruber 于 2004 年创建，Markdown 现在是世界上最流行的标记语言之一。”

### 2.5.6 什么是 LaTeX？

如 [`www.latex-project.org/about/`](https://www.latex-project.org/about/) 所述：

> “LaTeX（发音为‘Lah-tech’或‘Lay-tech’，与‘blech’或‘Bertolt Brecht’押韵）是一个用于高质量排版的文档准备系统。它最常用于中大型技术或科学文档，但几乎可以用于任何形式的出版。”

> 

> “LaTeX 不是文字处理器！相反，LaTeX 鼓励作者不要过多担心文档的外观，而要专注于获取正确的内容。”

### 2.5.7 我可以使用 \( 和 \) 代替 $ 来编写 LaTeX 吗？

你会在某些地方看到，当在 Jupyter notebook 之外使用时，`\(`、`\)` 或 `\[`、`\]` 可以用作 LaTeX 的分隔符。事实上，出于多种原因，这是推荐的做法，其中一个原因在 [`vknight.org/tex/`](https://vknight.org/tex/) 中给出：

> “请注意，使用 `\(` 和 `\)` 优于 $。原因之一是它更容易让人（和机器）找到数学表达式的开始和结束。”



### 2.5.8 什么是标记语言？

LaTeX 和 markdown 都是所谓的**标记语言**的例子。标记语言的另一个常见例子是 `html`（网页的编写方式）。标记语言是一种允许我们在编写内容的同时添加注释，以指定内容应如何显示的系统。来自 [`www.markdownguide.org/getting-started/`](https://www.markdownguide.org/getting-started/) 的这段关于 markdown 的描述适用于任何标记语言：

> “使用 Markdown 与使用所见即所得编辑器不同。在像 Microsoft Word 这样的应用程序中，你点击按钮来格式化单词和短语，更改会立即可见。Markdown 不是这样。当你创建一个 Markdown 格式的文件时，你在文本中添加 Markdown 语法来指示哪些单词和短语应该看起来不同。”

总的来说，虽然学习标记语言的所有复杂之处可能需要一点时间，但它提供了更好的可移植性和精确性。标记语言在复杂性上有所不同：

*   LaTeX 极其复杂，功能范围巨大。

*   Markdown 设计得比较基础，只有少数特定的注释需要记住。

# 第 3 章 代数

DOI: [10.1201/9781003451860-3](https://doi.org/10.1201/9781003451860-3)

## 3.1 简介

典型的中学课程包括代数，A-level 教学大纲将其描述为：

> “代数：这是一个支持和表达数学推理，并提供跨多种情境进行概括化的基本工具。”

实际上，这通常意味着：

*   操作数值表达式；

*   操作符号表达式；

*   解方程。

你可以使用计算机来执行其中一些技巧。

## 3.2 教程

为了演示计算机如何辅助代数，在本教程中，你将解决以下两个问题：

1.  将 $\frac{1}{\sqrt{2} + 1}$ 的分母有理化。

2.  考虑函数：*f*(*x*) = 2*x*² + *x* + 1：

    1.  计算方程 2*x*² + *x* + 1 = 0 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 *f*(*x*) 图像的什么信息？

    2.  通过配方法，证明 *f*(*x*) 的最小值点是 $\left( - \frac{1}{4},\frac{7}{8} \right)$。

为此，将使用 Python 中特定的工具集合。通常，特定的工具集被分离到称为**库**的东西中。首先告诉 Python 你想使用**符号数学**的特定库：

这将使你能够解决问题的第一部分。创建一个变量表达式并**赋值**为 $\frac{1}{\sqrt{2} + 1}$。

$$\begin{array}{l} \frac{1}{1 + \sqrt{2}} \end{array}$$

$$\begin{array}{l} 0.41421356237309503 \end{array}$$

`sympy` 库提供了多种工具，其中之一是算法化地尝试简化表达式。以下是操作方法：

$$\begin{array}{l} {- 1 + \sqrt{2}} \end{array}$$

这意味着：

$$\begin{array}{l} \begin{array}{l} {\frac{1}{\sqrt{2} + 1} = - 1 + \sqrt{2}} \end{array} \end{array}$$

两边同时乘以 $\sqrt{2} + 1$ 得到：

$$\begin{array}{l} {1 = \frac{1}{\sqrt{2} + 1} \times \left( \sqrt{2} + 1 \right) = \left( - 1 + \sqrt{2} \right) \times \left( \sqrt{2} + 1 \right)} \end{array}$$

`sympy.simplify` 命令没有提供太多关于发生了什么的见解，但你可以通过展开 $\left( - 1 + \sqrt{2} \right) \times \left( \sqrt{2} + 1 \right)$ 来确认上述操作。以下是操作方法：

$$\begin{array}{l} 1 \end{array}$$

`sympy` 库允许你执行基本的表达式操作。现在考虑问题的第二部分：

1.  考虑函数：*f*(*x*) = 2*x*² + *x* + 1：

2.  计算方程 2*x*² + *x* + 1 = 0 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 *f*(*x*) 图像的什么信息？

3.  通过配方法，证明 *f*(*x*) 的最小值点是 $\left( - \frac{1}{4},\frac{7}{8} \right)$。

首先，将变量表达式的值重新赋值为表达式：2*x*² + *x* + 1。

$$\begin{array}{l} {2x^{2} + x + 1} \end{array}$$

第一行向代码传达了 `x` 将是一个符号变量。

你可以立即使用它来计算判别式：

$$\begin{array}{l} {- 7} \end{array}$$

现在，用数学知识来补充这一点：如果一个二次方程的判别式为负，那么它没有任何实数根，并且所有值都与 *x*² 的系数同号。在这种情况下，系数是 2 > 0。通过直接创建方程来确认这一点。通过创建一个变量方程并将其赋值为具有 `lhs`（左边）和 `rhs`（右边）的方程来实现：

$$\begin{array}{l} {2x^{2} + x + 1 = 0} \end{array}$$

现在让 `sympy` 来解它：

$$\begin{array}{l} \left\{ - \frac{1}{4} - \frac{\sqrt{7}i}{4}, - \frac{1}{4} + \frac{\sqrt{7}i}{4} \right\} \end{array}$$

确实，唯一的解是虚数：这证实了 *f*(*x*) 的图像是一个位于 *y* = 0 线之上的凸抛物线。现在进行配方，以便你可以写成：

$$\begin{array}{l} \begin{array}{l} {f(x) = a(x - b)^{2} + c} \end{array} \end{array}$$

其中 *a,b,c* 是某些值。创建以这 3 个常数为值的变量，同时创建一个变量 `completed_square` 并将其赋值为一般表达式：

$$\begin{array}{l} {a( - b + x)^{2} + c} \end{array}$$

展开它：

$$\begin{array}{l} {ab^{2} - 2abx + ax^{2} + c} \end{array}$$

使用 `sympy` 来解通过比较以下各项系数得出的各种方程：

$$\begin{array}{l} \begin{array}{l} {f(x) = 2x^{2} + x + 1} \end{array} \end{array}$$

与配方法得到的结果。首先，你看到 *x*² 的系数给出了一个方程：

$$\begin{array}{l} \begin{array}{l} {a = 2} \end{array} \end{array}$$

为完整起见，写出解这个简单方程的代码：

$$\begin{array}{l} \begin{array}{l} \left\{ 2 \right\} \end{array} \end{array}$$

现在将这个 *a* 的值代入配方后的表达式，并用新值更新变量：

$$\begin{array}{l} \begin{array}{l} {c + 2( - b + x)^{2}} \end{array} \end{array}$$

现在查看包含两个剩余常数的表达式：

$$\begin{array}{l} \begin{array}{l} {2b^{2} - 4bx + c + 2x^{2}} \end{array} \end{array}$$

比较 *x* 的系数得到：

$$\begin{array}{l} \begin{array}{l} {- 4b = 1} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{1}{4} \right\} \end{array} \end{array}$$

将这个 *b* 的值代回我们的表达式。注意要告诉 `sympy` 将 1/4 视为符号，而不是计算其数值：

$$\begin{array}{l} \begin{array}{l} {c + 2\left( x + \frac{1}{4} \right)^{2}} \end{array} \end{array}$$

展开它，查看包含最后一个常数的表达式：

$$\begin{array}{l} \begin{array}{l} {c + 2x^{2} + x + \frac{1}{8}} \end{array} \end{array}$$

这给出了常数项的最终方程：

$$\begin{array}{l} \begin{array}{l} {c + 1/8 = 1} \end{array} \end{array}$$

现在使用 `sympy` 来找到 *c* 的值：

$$\begin{array}{l} \begin{array}{l} \left\{ \frac{7}{8} \right\} \end{array} \end{array}$$

像之前一样代入并更新 `completed_square` 的值：

$$\begin{array}{l} \begin{array}{l} {2\left( x + \frac{1}{4} \right)^{2} + \frac{7}{8}} \end{array} \end{array}$$

使用这个表达式表明，确实没有任何 *x* 值能使 *f*(*x*) 为负值，因为 *f*(*x*) 是一个平方项加上一个常数。最小值出现在 *x* = −1/4 时，此时：*f*(−1/4) = 7/8：

$$\begin{array}{l} \begin{array}{l} \frac{7}{8} \end{array} \end{array}$$

## 3.3 操作指南

### 3.3.1 创建符号数值

要创建符号数值，请使用 `sympy.S`。

例如：

$$\begin{array}{l} \begin{array}{l} 3 \end{array} \end{array}$$



如果你将一个符号值与一个非符号值结合，它将自动产生一个符号值：

$$\begin{array}{l} \begin{array}{l} \frac{1}{3} \end{array} \end{array}$$

### 3.3.2 获取符号表达式的数值

你可以使用 `float` 或 `int` 来获取符号值的数值：

*   `float` 将给出 {*R*} 中的数值近似值

*   `int` 将给出整数值

例如，要创建一个值为 *f**r**a**c*15 的符号数值变量：

$$\begin{array}{l} \begin{array}{l} \frac{1}{5} \end{array} \end{array}$$

获取数值：

```
0.2
```

获取整数部分：

```
0
```

### 3.3.3 因式分解表达式

使用 `sympy.factor` 工具对表达式进行因式分解。

例如：

$$\begin{array}{l} \begin{array}{l} {(x - 3)(x + 3)} \end{array} \end{array}$$

### 3.3.4 展开表达式

使用 `sympy.expand` 工具展开表达式。

例如：

$$\begin{array}{l} \begin{array}{l} {x^{2} - 9} \end{array} \end{array}$$

### 3.3.5 简化表达式

使用 `sympy.simplify` 工具简化表达式。

例如：

$$\begin{array}{l} \begin{array}{l} {x^{2} - 9} \end{array} \end{array}$$

### 3.3.6 求解方程

使用 `sympy.solveset` 工具求解方程。它接受两个值作为输入。第一个是：

*   要求根的表达式

*   一个方程

第二个是你想要求解的变量。

以下是如何使用 sympy 来获得一般二次方程的根：

$$\begin{array}{l} \begin{array}{l} {ax^{2} + bx + c} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{b}{2a} - \frac{\sqrt{- 4ac + b^{2}}}{2a}, - \frac{b}{2a} + \frac{\sqrt{- 4ac + b^{2}}}{2a} \right\} \end{array} \end{array}$$

以下是求解同一个方程，但不是对 *x* 求解，而是对 *b* 求解：

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{ax^{2} + c}{x} \right\} \end{array} \end{array}$$

然而，更清晰的做法是明确写出要解的方程：

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{b}{2a} - \frac{\sqrt{- 4ac + b^{2}}}{2a}, - \frac{b}{2a} + \frac{\sqrt{- 4ac + b^{2}}}{2a} \right\} \end{array} \end{array}$$

### 3.3.7 将值代入表达式

给定一个 sympy 表达式，可以使用 `.subs()` 工具将值代入其中。

可以一次传递多个变量。例如，将 *a,b,c* 的值代入：

$$\begin{array}{l} \begin{array}{l} {x^{2} + \frac{7x}{8}} \end{array} \end{array}$$

## 3.4 练习

**如果你不确定如何操作，请查看“操作方法”部分**。

1.  简化以下表达式。

    1.  $\frac{3}{\sqrt{3}}$

    2.  $\frac{2^{78}}{2^{12}2^{- 32}}$

    3.  8⁰

    4.  *a*⁴*b*^(−2) + *a*³*b*² + *a*⁴*b*⁰

2.  求解以下方程。

    1.  *x* + 3 = −1

    2.  3*x*² − 2*x* = 5

    3.  *x*(*x* − 1)(*x* + 3) = 0

    4.  4*x*³ + 7*x* − 24 = 1

3.  考虑方程：$x^{2} + 4 - y = \frac{1}{y}$。

    1.  求此方程关于 *x* 的解。

    2.  当 *y* = 5 时，求得具体解。用两种方法完成：将值代入你的方程，以及将值代入你的解。

4.  考虑：*f*(*x*) = 4*x*² + 16*x* + 25

    1.  计算方程 4*x*² + 16*x* + 25 = 0 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 *f*(*x*) 图像的什么信息？

    2.  通过配方法，证明 *f*(*x*) 的最小点是 (−2, 9)。

5.  考虑：*f*(*x*) = −3*x*² + 24*x* − 97

    1.  计算方程 −3*x*² + 24*x* − 97 = 0 的判别式。这告诉你关于方程解的什么信息？这告诉你关于 *f*(*x*) 图像的什么信息？

    2.  通过配方法，证明 *f*(*x*) 的最大点是 (4, −49)。

6.  考虑函数 *f*(*x*) = *x*² + *a**x* + *b*。

    1.  已知 *f*(0) = 0 且 *f*(3) = 0，求出 *a* 和 *b* 的值。

    2.  通过配方法，确认 *f*(*x*) 的图像在 $x = \frac{3}{2}$ 处有一条对称轴。

## 3.5 补充信息

### 3.5.1 为什么有些代码在单独的库中？

当你运行 `import sympy` 命令时，你是在告诉 Python 你想要使用一组特定的工具。你将在本书中看到更多这样的例子。将代码放在库中的一个优点是，Python 只使用所需的部分会更高效。Python 库有两种类型：

*   那些是所谓“标准库”一部分的：这些是 Python 本身的一部分。

*   那些完全独立的：sympy 就是这样一个例子。

这种分离使得工具的开发可以相互独立。sympy 的开发者不需要与 Python 的开发者协调来发布软件的新版本。

### 3.5.2 为什么我需要使用 sympy？

sympy 是用于符号数学的库。还有其他 Python 库可以在 Python 中执行数学运算。例如，计算以下表达式的值：

$$\begin{array}{l} \begin{array}{l} {(\sqrt{2} + 2)^{2} - 2} \end{array} \end{array}$$

你可以使用 `math` 库（用于平方根工具）来计算：

$$\begin{array}{l} 9.65685424949238 \end{array}$$

你也可以利用你根本不需要平方根工具这一事实：

$$\begin{array}{l} \begin{array}{l} {(\sqrt{2} + 2)^{2} - 2 = (2^{1/2} + 2)^{2} - 2} \end{array} \end{array}$$

$$\begin{array}{l} 9.65685424949238 \end{array}$$

你会看到，在这两种情况下，你得到的表达式数值似乎精确到小数点后 14 位。

然而，这**不是**该表达式的精确值。表达式的精确值需要通过符号计算得出：

$$\begin{array}{l} \begin{array}{l} {4 + 4\sqrt{2}} \end{array} \end{array}$$

这是 sympy 为何是数学家有效工具的一个例子。本章中看到的另一个例子是能够计算完全没有数值的表达式：

$$\begin{array}{l} \begin{array}{l} {(a - b)(a + b)} \end{array} \end{array}$$

### 3.5.3 为什么我有时会看到 `from sympy import *`？

有许多资源可供你学习使用 sympy。在某些情况下，你不会看到 `import sympy`，而是会看到 `from sympy import *`。

**这不是一个好的做法。**

这样做会将 sympy 内部的所有工具与你可用的所有其他工具放在同一层级。这样做的问题是它不再使你的代码清晰。一个例子是三角函数。这些函数存在于多个库中：

$$\begin{array}{l} \begin{array}{l} 1 \end{array} \end{array}$$

```
1.0
```

其中一个工具允许你执行精确计算：

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

```
0.7071067811865476
```

如果你选择使用 `from sympy import *` 导入所有功能，那么你无法立即分辨出你正在使用哪个函数（除非从其输出判断）：

```
0.7071067811865476
```

在这种情况下，第二个导入覆盖了第一个。

### 3.5.4 如何从 `sympy.solveset` 的输出中提取解？

在某些情况下，你可能希望直接访问解集中的项目。例如，考虑方程 (*x* − 1)(*x* − 2)。

$$\begin{array}{l} \begin{array}{l} \left\{ 1,2 \right\} \end{array} \end{array}$$

`set_of_solutions` 的值是方程解的**集合**。如果你想直接访问它们，可以使用以下方法：

$$\begin{array}{l} {(1,2)} \end{array}$$

这创建了一个解的**有限**有序元组。你可以使用第 6 章中涵盖的概念并直接访问它们。因为有两个根，你可以使用以下方法创建两个新变量：

将这些值直接代入表达式：




$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

请注意，并非总能得到解的有限有序元组。例如，有些方程的解集是无限集：

$$\begin{array}{l} \begin{array}{l} {\left\{ 10n\pi + \frac{5\pi}{2}\;{} \middle| {}\; n \in \mathbb{Z} \right\} \cup \left\{ 10n\pi + \frac{15\pi}{2}\;{} \middle| {}\; n \in \mathbb{Z} \right\}} \end{array} \end{array}$$

### 3.5.5 为什么有时看到 `import sympy as sym`？

在一些资料中，你会看到人们使用 `import sympy as sym` 而不是 `import sympy`。这被称为**别名**。这很常见，并利用了 Python 可以在导入库的同时为其指定别名/昵称的特性：

因此，对于 `sympy`，你可以使用：

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

没有任何限制你使用任何你想要的别名：

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

# 第 4 章 微积分

DOI: [10.1201/9781003451860-4](https://doi.org/10.1201/9781003451860-4)

A-level 教学大纲将微积分描述为：

> “微积分：这是描述动态变化的基本要素，并强调了函数与图形之间的联系。”

实际上，这通常意味着：

*   函数的求导；

*   函数的积分；

*   函数的极限。

在这里，你将看到如何指示计算机执行这些技术。

## 4.1 教程

你将使用计算机辅助解决以下技术问题：

考虑函数 $f(x) = \frac{24x(a - 4x) + 2(a - 8x)(b - 4x)}{(b - 4x)^{4}}$

1.  已知 $\frac{df}{dx}|_{x = 0} = 0$，$\frac{d^{2}f}{dx^{2}}|_{x = 0} = - 1$ 且 *b* > 0，求 *a* 和 *b* 的值。

2.  对于特定的 *a* 和 *b* 值，求：

    1.  $\lim\limits_{x \rightarrow 0}f(x)$；

    2.  $\lim\limits_{x \rightarrow \infty}f(x)$；

    3.  ∫*f*(*x*)*d**x*；

    4.  ∫[5]²⁰*f*(*x*)*d**x*。

你将再次使用 `sympy` 库来完成此任务。你将首先创建一个变量表达式，其值为 *f*(*x*) 的表达式：

$$\begin{array}{l} \begin{array}{l} \frac{24x(a - 4x) + (2a - 16x)(b - 4x)}{(b - 4x)^{4}} \end{array} \end{array}$$

你将使用 `sympy.diff` 来计算导数。该工具接受两个输入：

*   第一个是你要求导的表达式。本质上，这是 $\frac{df}{dx}$ 的分子。

*   第二个是你对其求导的变量。这是 $\frac{df}{dx}$ 的分母。

你已经导入了 `import sympy as sym`，所以你将编写 `sym.diff`：

$$\begin{array}{l} \begin{array}{l} {\frac{16a - 16b - 64x}{(b - 4x)^{4}} + \frac{16 \cdot \left( 24x(a - 4x) + (2a - 16x)(b - 4x) \right)}{(b - 4x)^{5}}} \end{array} \end{array}$$

对其进行因式分解以使其更清晰：

$$\begin{array}{l} \begin{array}{l} \frac{16\left( - 3ab - 12ax + b^{2} + 16bx + 16x^{2} \right)}{( - b + 4x)^{5}} \end{array} \end{array}$$

现在你将创建第一个方程，该方程是通过将 *x* = 0 代入导数值并令其等于 0 得到的：

$$\begin{array}{l} \begin{array}{l} {\frac{32a}{b^{4}} + \frac{16a - 16b}{b^{4}} = 0} \end{array} \end{array}$$

分解该方程：

$$\begin{array}{l} \begin{array}{l} {\frac{16 \cdot (3a - b)}{b^{4}} = 0} \end{array} \end{array}$$

现在你将创建第二个方程，将 *x* = 0 代入二阶导数值。通过向 `sym.diff` 传递第三个（可选）输入来计算二阶导数：

$$\begin{array}{l} \begin{array}{l} \frac{64\left( - 1 - \frac{8( - a + b + 4x)}{b - 4x} + \frac{10 \cdot \left( 12x(a - 4x) + (a - 8x)(b - 4x) \right)}{(b - 4x)^{2}} \right)}{(b - 4x)^{4}} \end{array} \end{array}$$

将此表达式等于 −1：

$$\begin{array}{l} \begin{array}{l} {\frac{64 \cdot \left( \frac{10a}{b} - 1 - \frac{8( - a + b)}{b} \right)}{b^{4}} = - 1} \end{array} \end{array}$$

现在解第一个方程以获得 *a* 的值：

$$\begin{array}{l} \begin{array}{l} \left\{ \frac{b}{3} \right\} \end{array} \end{array}$$

现在将 *a* 的值代入并解第二个方程求 *b*：

$$\begin{array}{l} \begin{array}{l} {- \frac{192}{b^{4}} = - 1} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - 2\sqrt{2} \cdot \sqrt[4]{3},2\sqrt{2} \cdot \sqrt[4]{3}, - 2\sqrt{2} \cdot \sqrt[4]{3}i,2\sqrt{2} \cdot \sqrt[4]{3}i \right\} \end{array} \end{array}$$

回顾问题，你知道 *b* > 0，因此 $b = 2\sqrt{2}\sqrt[4]{3}$ 且 $a = \frac{2\sqrt{2}\sqrt[4]{3}}{3}$。你将把这些值代回并完成问题：

$$\begin{array}{l} \begin{array}{l} \frac{24x\left( - 4x + \frac{2\sqrt{2} \cdot \sqrt[4]{3}}{3} \right) + \left( - 16x + \frac{4\sqrt{2} \cdot \sqrt[4]{3}}{3} \right)\left( - 4x + 2\sqrt{2} \cdot \sqrt[4]{3} \right)}{\left( - 4x + 2\sqrt{2} \cdot \sqrt[4]{3} \right)^{4}} \end{array} \end{array}$$

你正在使用 `sym.root` 命令来计算通用的 *n* 次方根。你可以确认这一点：

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {- 1} \end{array} \end{array}$$

现在你将使用 `sym.limit` 计算极限，它接受三个输入：

*   你要求极限的表达式。

*   正在变化的变量。

*   变量趋近的值。

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{3}}{36} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

现在你将使用 `sympy.integrate` 计算**不定**积分。该工具接受两个输入：

*   第一个是你要求积分的表达式。这是 ∫[*a*]^(*b*)*f**d**x* 中的 *f*。

*   第二个是计算积分所需的剩余信息：*x*。

$$\begin{array}{l} \begin{array}{l} \frac{x\left( 6x - \sqrt{2} \cdot \sqrt[4]{3} \right)}{12 \cdot \left( 4x^{3} - 6\sqrt{2} \cdot \sqrt[4]{3}x^{2} + 6\sqrt{3}x - \sqrt{2} \cdot 3^{\frac{3}{4}} \right)} \end{array} \end{array}$$

如果你想计算**定**积分，那么你不是传递单个变量，而是传递一个包含变量作为积分上下限的元组：

$$\begin{array}{l} \begin{array}{l} {- \frac{5\left( - 5000\sqrt{2} \cdot \sqrt[4]{3} - 1200\sqrt{3} + 75\sqrt{2} \cdot 3^{\frac{3}{4}} + 119997 \right)}{2\left( - 32000 - 120\sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 2400\sqrt{2} \cdot \sqrt[4]{3} \right)\left( - 500 - 30\sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 150\sqrt{2} \cdot \sqrt[4]{3} \right)}} \end{array} \end{array}$$

## 4.2 操作指南

### 4.2.1 计算表达式的导数。

你可以使用 `sympy.diff` 计算表达式的导数，它接受一个表达式、一个变量和一个阶数。

阶数的默认值为 1。例如，计算 $\frac{d(4x^{3} + 2x + 1}{dx}$：

$$\begin{array}{l} \begin{array}{l} {12x^{2} + 2} \end{array} \end{array}$$

计算二阶导数：$\frac{d^{2}(4x^{3} + 2x + 1)}{dx^{2}}$

$$\begin{array}{l} \begin{array}{l} {24x} \end{array} \end{array}$$

### 4.2.2 计算表达式的不定积分。

你可以使用 `sympy.integrate` 计算表达式的不定积分，它接受一个表达式和一个变量。

例如，计算 ∫4*x*³ + 2*x* + 1*d**x*：

$$\begin{array}{l} \begin{array}{l} {x^{4} + x^{2} + x} \end{array} \end{array}$$

### 4.2.3 计算表达式的定积分。

你可以使用 `sympy.integrate` 计算表达式的定积分。第一个参数是一个表达式，但第二个参数不是传递一个变量，而是传递一个包含变量以及积分上下限的元组。

例如，计算 ∫[0]⁴4*x*³ + 2*x* + 1*d**x*：

$$\begin{array}{l} \begin{array}{l} 276 \end{array} \end{array}$$




### 4.2.4 使用 ∞

在 `sympy` 中，你可以通过 `sym.oo` 来访问 ∞：

例如：

$$\begin{array}{l} \begin{array}{l} \infty \end{array} \end{array}$$

### 4.2.5 计算表达式的极限

你可以使用 `sympy.limit` 来计算极限。第一个参数是表达式，然后是变量，最后是变量趋近的表达式。

例如，计算 $\lim\limits_{h \rightarrow 0}\frac{4x^{3} + 2x + 1 - 4(x - h)^{3} - 2(x - h) - 1}{h}$：

$$\begin{array}{l} \begin{array}{l} {12x^{2} + 2} \end{array} \end{array}$$

## 4.3 练习

1.  对于以下每个函数，计算 $\frac{df}{dx}$、$\frac{d^{2}f}{dx^{2}}$ 和 ∫*f*(*x*)*d**x*。

    1.  *f*(*x*) = *x*

    2.  $f(x) = x^{\frac{1}{3}}$

    3.  *f*(*x*) = 2*x*(*x* − 3)(sin (*x*) − 5)

    4.  $f(x) = 3x^{3} + 6\sqrt{x} + 3$

2.  考虑函数 *f*(*x*) = 2*x* + 1。通过**从第一性原理**求导，证明 *f*^′(*x*) = 2。

3.  考虑某个三次函数 *f*(*x*) 的二阶导数 *f*^(′′)(*x*) = 6*x* + 4。

    1.  求 *f*^′(*x*)

    2.  已知 *f*(0) = 10 且 *f*(1) = 13，求 *f*(*x*)。

    3.  求 *f*(*x*) 的所有驻点并判断其性质。

4.  考虑函数 $f(x) = \frac{2}{3}x^{3} + bx^{2} + 2x + 3$，其中 *b* 是某个待定系数。

    1.  求 *f*^′(*x*) 和 *f*^(′′)(*x*)。

    2.  已知 *f*(*x*) 在 *x* = 2 处有一个驻点。利用此信息求 *b*。

    3.  求另一个驻点的坐标。

    4.  判断所有驻点的性质。

5.  考虑函数 *f*(*x*) = −*x*² + 4*x* + 4 和 *g*(*x*) = 3*x*² − 2*x* − 2。

    1.  创建一个变量 `turning_points`，其值为 *f*(*x*) 的拐点。

    2.  创建一个变量 `intersection_points`，其值为 *f*(*x*) 和 *g*(*x*) 的交点。

    3.  利用你在 b 部分的答案，计算 *f* 和 *g* 之间区域的面积。将此值赋给变量 `area_betyouen`。

## 4.4 更多信息

### 4.4.1 如何绘制函数图像

可以使用 `sympy` 的 `sympy.plot` 函数来绘制函数图像：

例如，以下是 *f*(*x*) = *x*² + 3*x* + 1 的图像：

![一个三次函数的图像，x 轴范围从−10 到 10。](img/ufig4_1.jpg)

可以指定 *x* 的范围并将其与其他图像结合：

![一个三次函数的图像，x 轴范围从−5 到 5。](img/ufig4_2.jpg)

**如果你想快速查看一个函数，这种绘图方案是不错的，但并不推荐。** 主要的 Python 绘图库叫做 `matplotlib`，本书的在线版本中有专门章节介绍。

# 第 5 章 矩阵

DOI: [10.1201/9781003451860-5](https://doi.org/10.1201/9781003451860-5)

矩阵是被称为线性代数的数学领域的基石。字典对矩阵的定义是：

> “一组数字或其他符号排列成矩形，可以作为一个整体来解决特定的数学问题。”

所指的特定数学问题通常对应于求解大型线性方程组。然而，它们本身已成为一个研究领域，操作矩阵通常对应于：

*   计算矩阵的行列式

*   计算矩阵的逆

这里你将看到如何指示计算机执行这些技术。在本章中，你将涵盖：

*   创建矩阵。

*   操作矩阵。

*   使用矩阵求解线性方程组。

## 5.1 教程

你将使用计算机辅助处理技术细节来解决以下问题：

矩阵 *A* 由 $A = \begin{pmatrix} a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & 2 \end{pmatrix}$ 给出。

1.  求 *A* 的行列式

2.  由此求出使 *A* 为奇异矩阵的 *a* 值。

3.  对于以下 *a* 值，在可能的情况下求出 *A*^(−1) 并通过计算 *A**A*^(−1) 来验证结果：

    1.  *a* = 0;

    2.  *a* = 1;

    3.  *a* = 2;

    4.  *a* = 3.

你将再次使用 `sympy` 库来完成此任务。你将从定义矩阵 *A* 开始：

现在你可以创建一个变量并将其赋值为 *A* 的行列式：

$$\begin{array}{l} \begin{array}{l} {2a^{2} - 2a} \end{array} \end{array}$$

如果一个矩阵的行列式为 0，则它是奇异的。你可以找到发生这种情况的 *a* 值：

$$\begin{array}{l} \begin{array}{l} \left\{ 0,1 \right\} \end{array} \end{array}$$

因此，对于 *a* ∈ {0, 1}，无法找到 *A* 的逆。然而对于 *a* = 2：

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{3}{4} & {- \frac{1}{4}} & {- \frac{1}{4}} \\ {- \frac{1}{4}} & \frac{3}{4} & {- \frac{1}{4}} \\ {- \frac{1}{4}} & {- \frac{1}{4}} & \frac{3}{4} \end{bmatrix} \end{array} \end{array}$$

要执行矩阵乘法，你使用 `@` 符号：

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \end{array} \end{array}$$

对于 *a* = 3：

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{5}{12} & {- \frac{1}{12}} & {- \frac{1}{6}} \\ {- \frac{1}{12}} & \frac{5}{12} & {- \frac{1}{6}} \\ {- \frac{1}{6}} & {- \frac{1}{6}} & \frac{2}{3} \end{bmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \end{array} \end{array}$$

## 5.2 操作指南

### 5.2.1 创建矩阵

你使用 `sympy.Matrix` 工具来创建矩阵。将其与嵌套的方括号 `[]` 结合使用，使每一行也位于方括号内。

例如，以下代码创建矩阵：

$$\begin{array}{l} \begin{array}{l} {B = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{bmatrix} \end{array} \end{array}$$

### 5.2.2 计算矩阵的行列式

要计算矩阵的行列式，请使用 `.det` 工具。

例如，以下矩阵的行列式：

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} 1 & 5 \\ 5 & 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {- 24} \end{array} \end{array}$$

### 5.2.3 计算矩阵的逆

要计算矩阵的逆，请使用 `.inv` 工具。

例如，计算以下矩阵的逆：

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} {1/2} & 1 \\ 5 & 0 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 0 & \frac{1}{5} \\ 1 & {- \frac{1}{10}} \end{bmatrix} \end{array} \end{array}$$

### 5.2.4 矩阵的标量乘法

要将矩阵乘以标量，请使用 `*` 运算符。例如，将以下矩阵乘以 6：

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{6}{5} & 6 \\ 6 & 6 \end{bmatrix} \end{array} \end{array}$$

### 5.2.5 矩阵加法

要将矩阵相加，请使用 `+` 运算符。例如，计算：

$$\begin{array}{l} \begin{array}{l} {\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} + \begin{pmatrix} {4/5} & 0 \\ 0 & 0 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \end{array} \end{array}$$

### 5.2.6 矩阵乘法

要将矩阵相乘，请使用 `@` 运算符。例如，计算：

$$\begin{array}{l} \begin{array}{l} {\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} {4/5} & 0 \\ 0 & 0 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix} \end{array} \end{array}$$



### 5.2.7 创建向量

向量本质上是一个只有一行或一列的矩阵。例如，要创建向量：

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} 3 \\ 2 \\ 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 3 \\ 2 \\ 1 \end{bmatrix} \end{array} \end{array}$$

### 5.2.8 求解线性方程组

要求解一个可以用矩阵形式表示的给定线性方程组，需要创建对应的矩阵和向量。例如，求解以下方程组：

$$\begin{array}{l} \begin{array}{l} \begin{array}{l} {x + 2y = 3} \\ {3x + y + 2z = 4} \\ {- y + z = 1} \end{array} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} {- \frac{5}{3}} \\ \frac{7}{3} \\ \frac{10}{3} \end{bmatrix} \end{array} \end{array}$$

## 5.3 练习

1.  求以下矩阵的行列式和逆矩阵：

    1.  $A = \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$

    2.  $B = \begin{pmatrix} {1/5} & 1 & 5 \\ 3 & 1 & 6 \\ 1 & 2 & 1 \end{pmatrix}$

    3.  $C = \begin{pmatrix} {1/5} & 5 & 5 \\ 3 & 1 & 7 \\ a & b & c \end{pmatrix}$

2.  计算以下表达式：

    1.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$

    2.  $\pi\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

    3.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} + \pi\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

    4.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

3.  矩阵 $A$ 由 $A = \begin{pmatrix} a & 4 & 2 \\ 1 & a & 0 \\ 1 & 2 & 1 \end{pmatrix}$ 给出。

    1.  求 $A$ 的行列式。

    2.  进而求出使 $A$ 为奇异矩阵的 $a$ 的值。

    3.  说明以下联立方程组在以下情况下是否有解，并简要说明理由：

        $$\begin{array}{l} \begin{array}{l} \begin{array}{l} {ax + 4y + 2z = 3a} \\ {x + ay = 1} \\ {x + 2y + z = 3} \end{array} \end{array} \end{array}$$

        1.  i. $a = 3$

        2.  ii. $a = 2$

4.  矩阵 $D$ 由 $D = \begin{pmatrix} a & 2 & 0 \\ 3 & 1 & 2 \\ 0 & {- 1} & 1 \end{pmatrix}$ 给出，其中 $a \neq 2$。

    1.  求 $D^{-1}$。

    2.  进而或用其他方法求解以下方程组：

        $$\begin{array}{l} \begin{array}{l} \begin{array}{l} {ax + 2y = 3} \\ {3x + y + 2z = 4} \\ {- y + z = 1} \end{array} \end{array} \end{array}$$

## 5.4 补充信息

### 5.4.1 为什么本书不讨论代码注释？

在 Python 中，可以使用 `#` 符号编写被忽略的语句，这会创建所谓的“注释”。例如：

```python
# 这是一个注释
```

这样的注释通常不会增加代码的可读性。事实上，它们可能会降低代码的可读性，甚至造成混淆 [4]。

在本书的这一部分，实际上不需要这样的注释，因为你主要使用的是文档完善的工具。此外，使用 Jupyter notebooks 时，通过在代码旁边添加散文而不是使用简短的内联注释，可以大大提高代码的可读性。

这并不意味着代码的可读性不重要。

在 第 12 章 中，你将开始编写函数，那里将强调可读性和记录（而不是注释）编写的代码。将专门讨论使用名为 `docstring` 的工具而不是注释。

在 第 15 章 和 第 17 章 中，有关于如何确保代码可读和可理解的更多信息。

### 5.4.2 为什么用 `@` 进行矩阵乘法而不是 `*`？

使用 `sympy` 时，实际上可以使用 `*` 运算符进行矩阵乘法：

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix} \end{array} \end{array}$$

然而，还有其他可用于线性代数的库，在这些库中 `*` 不执行矩阵乘法，而是执行逐元素乘法。因此，为了清晰起见，最好在整个过程中使用 `@`。

### 5.4.3 Numpy 是一个可用于线性代数的库吗？

`numpy` 是 Python 生态系统中最流行和最重要的库之一。事实上，它是进行线性代数的最佳库，因为它计算效率高，**然而**，它不能处理符号变量，这就是为什么你在这里学习如何使用 `Sympy`。`numpy` 的介绍在本书在线版本的一个章节中。

# 第 6 章 组合数学

DOI: [10.1201/9781003451860-6](https://doi.org/10.1201/9781003451860-6)

组合数学是研究特定有限集合的数学领域。在很多情况下，这归结为计数问题，数学家通常通过组合和排列首次接触到它。计算机在执行此操作时很有用，因为它们可用于生成所考虑的有限集合。你本质上可以“手动”（使用计算机）计数以确认理论结果。

## 6.1 教程

你将使用计算机解决以下问题，以说明如何使用计算机解决组合问题：

数字 1、2、3、4 和 5 以随机顺序排列，形成一个五位数。

1.  可以形成多少个不同的五位数？

2.  有多少个不同的五位数是：

    1.  奇数

    2.  小于 23000

首先，你将获取这 5 个数字。Python 有一个名为 `range` 的工具，可以直接给出从一个给定界限到另一个界限的整数：

```python
range(1, 6)
```

目前，这只是生成从 1 到 5 的整数的指令（6 是一个严格的上限）。你可以使用 `tuple` 工具将其转换为元组：

```python
(1, 2, 3, 4, 5)
```

问题要求的是该集合的所有大小为 5 的排列。主要工具是一个专门设计用于以不同方式迭代对象的库：`itertools`。

```python
itertools.permutations
```

这又只是一组指令，要查看实际的排列，你需要将其转换为元组。你将覆盖 `permutations` 的值，使其不是指令而是所有排列的实际元组：

```python
((1,   2,   3,   4,   5),
 (1,   2,   3,   5,   4),
 (1,   2,   4,   3,   5),
 (1,   2,   4,   5,   3),
 ...
 (5,   4, 2, 3, 1),
 (5,   4, 3, 1, 2),
 (5,   4, 3, 2, 1))
```

现在要回答问题，你需要找出该元组中有多少个元组。你使用 Python 的 `len` 工具来完成此操作，它返回某物的长度：

```python
120
```

你可以确认这是正确的，因为你知道有 5! 种方式来排列这些数字。`math` 库有一个 `factorial` 工具：

```python
120
```

为了找出有多少个 5 位数是奇数，你将计算以下求和：

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{\pi \in \Pi}\pi_{5}\quad{mod}\,\, 2} \end{array} \end{array}$$

其中 $\Pi$ 是排列的集合，$\pi[5]$ 表示排列的第 5 个（也是最后一个）元素。例如，如果 $\Pi$ 的第一个元素是 (1, 2, 3, 4, 5)，那么 $\pi[5] = 5$ 且 $5 \mod 2 = 1$。为此，你使用 Python 中的 `sum` 工具，并结合 `for` 和 `in` 表达式。你还使用 `[4]` 访问给定排列的第 5 个元素（第一个元素的索引为 0，所以第 5 个的索引为 4）：

```python
72
```

你也可以从理论上检查这一点，对于给定的元组，最后一位数字为奇数有三种有效选择：1、3 和 5。对于每种选择，剩下的数字有四种选择：

```python
72
```

为了计算小于或等于 23000 的数字数量，你计算一个类似的求和，只是你使用 `<=` 运算符，并将数字元组转换为十进制数：



# 第 6 章

## 6.2 如何操作

### 6.2.1 创建元组

要创建一个元组（即一个不可更改的有序对象集合），请使用 `()` 括号。

例如：

```
('Bread', 'Biscuits', 'Coffee')
```

### 6.2.2 如何访问元组中的特定元素

如果需要，你可以使用 `[]` 括号来访问集合中的元素。第一个元素的索引为 0：

例如：

```
'Biscuits'
```

### 6.2.3 创建布尔变量

布尔变量有两个可能的值：`True` 或 `False`。

要创建布尔变量，你可以使用以下一些操作：

*   相等：`value == other_value`
*   不等：`value != other_value`
*   严格小于：`value < other_value`
*   小于或等于：`value <= other_value`
*   包含：`value in iterable`

这只是可用运算符的一个子集。例如：

```
False
```

```
True
```

```
True
```

```
False
```

```
True
```

```
False
```

也可以组合布尔值来创建新的布尔值：

*   与：`first_boolean and second_boolean`
*   或：`first_boolean or second_boolean`
*   非：`not boolean`

```
True
```

```
False
```

```
True
```

```
False
```

```
False
```

```
True
```

### 6.2.4 创建具有给定数量元素的可迭代对象

`range` 工具可以生成给定数量的整数。

例如：

```
(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
```

`range(N)` 生成从 0 到 *N* − 1（包含）的整数。

也可以传递两个值作为输入，从而拥有不同的下界：

```
(4, 5, 6, 7, 8, 9)
```

还可以传递第三个值作为步长：

```
(4, 7)
```

### 6.2.5 创建给定元素集合的排列

Python 的 `itertools` 库有一个 `permutations` 工具，它将生成给定集合的所有排列。

```
(('Bread', 'Biscuits', 'Coffee'),
 ('Bread', 'Coffee', 'Biscuits'),
 ('Biscuits', 'Bread', 'Coffee'),
 ('Biscuits', 'Coffee', 'Bread'),
 ('Coffee', 'Bread', 'Biscuits'),
 ('Coffee', 'Biscuits', 'Bread'))
```

可以将大小限制为仅生成大小为 `r` 的排列：

```
(('Bread', 'Biscuits'),
 ('Bread', 'Coffee'),
 ('Biscuits', 'Bread'),
 ('Biscuits', 'Coffee'),
 ('Coffee', 'Bread'),
 ('Coffee', 'Biscuits'))
```

### 6.2.6 创建给定元素集合的组合

Python 的 `itertools` 库有一个 `combinations` 工具，它将生成给定集合中所有大小为 `r` 的组合：

例如：

```
(('Bread', 'Biscuits'), ('Bread', 'Coffee'), ('Biscuits', 'Coffee'))
```

组合不关心顺序，因此默认生成的组合是排序的。

### 6.2.7 对可迭代对象中的项目求和

你可以使用 `sum` 工具计算可迭代对象中项目的总和：

```
6
```

你也可以直接使用求和，而无需专门创建可迭代对象。这对应于以下数学符号：

$$\sum_{s \in S}f(s)$$

并使用以下方式完成：

以下是计算以下总和的示例：

$$\sum_{n = 0}^{10}n^{2}$$

```
385
```

你可以通过仅对满足给定条件的元素求和来计算条件总和，使用以下方式：

以下是计算以下总和的示例：

$$\sum_{\substack{n = 0 \\ \text{if }n\text{ odd}}}^{10}n^{2}$$

```
165
```

### 6.2.8 直接计算 *n*!

`math` 库有一个 `factorial` 工具。

```
120
```

### 6.2.9 直接计算 $\left( \frac{n}{i} \right)$

`scipy.special` 库有一个 `comb` 工具。

例如：

```
3.0
```

### 6.2.10 直接计算 ^(*n*)*P*[*i*]

`scipy.special` 库有一个 `perm` 工具。

例如：

```
6.0
```

## 6.3 练习

1.  使用 `range` 命令获取以下元组：

    1.  `(0, 1, 2, 3, 4, 5)`
    2.  `(2, 3, 4, 5)`
    3.  `(2, 4, 6, 8)`
    4.  `-1, 2, 5, 8`

2.  通过**同时**生成和直接计算，获取以下内容的**数量**：

    1.  `(0, 1, 2, 3, 4, 5)` 的所有排列。
    2.  `(A, B, C)` 的所有排列。
    3.  `(0, 1, 2, 3, 4, 5)` 中大小为 3 的排列。
    4.  `(0, 1, 2, 3, 4, 5, 6)` 中大小为 2 的排列。
    5.  `(0, 1, 2, 3, 4, 5)` 中大小为 3 的组合。
    6.  `(0, 1, 2, 3, 4, 5)` 中大小为 2 的组合。
    7.  `(0, 1, 2, 3, 4, 5)` 中大小为 5 的组合。

3.  一个班级由 3 名来自 Ashville 的学生和 4 名来自 Bewton 的学生组成。从该班级中随机选出一个由 5 名学生组成的委员会。

    1.  求选出包含 2 名来自 Ashville 的学生和 3 名来自 Bewton 的学生的委员会的数量。
    2.  事实上，选出了 2 名来自 Ashville 的学生和 3 名来自 Bewton 的学生。为了观看视频，所有 5 名委员会成员坐成一排。如果没有 2 名来自 Bewton 的学生相邻而坐，他们有多少种不同的就坐顺序？

4.  从单词 COMPUTER 的 8 个字母中随机选出 3 个字母，不考虑顺序。

    1.  求 3 个字母的可能选择数量。
    2.  求包含字母 P 的 3 个字母的选择数量。
    3.  求 3 个字母组成单词 TOP 的选择数量。

## 6.4 补充信息

### 6.4.1 还有其他方法可以访问元组中的元素吗？

你在本章中已经了解了如何访问元组中的单个元素。索引元组有多种方式：

1.  索引（见 第 6.2.2 节）。
2.  负索引（见 第 12.2.13 节）
3.  切片（见 第 12.2.14 节）

### 6.4.2 为什么 range、itertools.permutations 和 itertools.combinations 不直接给出元素？

当你运行 `range`、`itertools.permutations` 或 `itertools.combinations` 这三个工具中的任何一个时，这是创建一个**生成器**的例子。这允许创建构建某物的指令，而无需实际构建它。

在实践中，这意味着你可以创建大型集合，而无需在需要之前生成它们。

### 6.4.3 求和符号 ∑ 如何对应代码？

`sum` 命令对应于数学中的 ∑ 符号。以下是几个示例，展示了 `sum` 命令、∑ 符号以及描述性文字：

*   **从 1 到 100（包含）的整数平方和**：

    $$\sum_{i = 1}^{100}i^{2}$$

    由以下代码给出：

    ```
    338350
    ```

*   **从 1 到 100（包含）的质数整数平方和**：

    $$\sum_{\substack{i = 1 \\ \text{if }i\text{ is prime}}}^{100}i^{2}$$

    由以下代码给出：

    ```
    65796
    ```

*   **集合 *S* 中质数元素的平方和**：

    $$\sum_{\substack{i \in S \\ \text{if }i\text{ is prime}}}i^{2}$$

    由以下代码给出：

    ```
    42
    ```

# 第 7 章 概率

DOI: [10.1201/9781003451860-7](https://doi.org/10.1201/9781003451860-7)



概率是研究随机事件的学科。计算机在此特别有用，因为它们可以用来进行大量实验，以验证和/或探索理论结果。

在实践中，研究概率通常涉及测量：

*   事件发生的预期概率，以及
*   在另一事件发生的条件下，该事件发生的条件概率。

在这里，你将看到如何指示计算机对这类事件进行抽样。

## 7.1 教程

你将使用计算机来估算预期概率，以解决以下问题：

一个实验包括从一个袋子中抽取一个代币并抛掷一枚硬币。袋子里有 5 个红色代币和 7 个蓝色代币。从袋中随机抽取一个代币，记录其颜色，然后将代币放回袋中。

当抽到红色代币时，抛掷一枚有偏硬币，其正面朝上的概率为 $\frac{2}{3}$。

当抽到蓝色代币时，抛掷一枚公平硬币。

1.  抽到红色代币的概率是多少？
2.  得到正面的概率是多少？
3.  如果得到正面，那么抽到红色代币的概率是多少？

你将使用 Python 标准库中的 `random` 库来完成此任务。首先，构建一个 Python `tuple` 来表示装有代币的袋子。将其赋值给变量 `bag`：

```python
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

不必写出每种颜色的每个副本，你可以创建一个 Python `list`，它允许你对元素进行一些基本的代数运算：

*   创建一个包含 5 个“Red”的列表。
*   创建一个包含 7 个“Blue”的列表。
*   合并两个列表：

```python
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

现在，使用 `random` 库中的 `choice` 命令从该列表中抽样：

```python
'Blue'
```

如果你多次运行此命令，你不会总是得到相同的结果：

`bag` 变量保持不变：

为了回答第一个问题（抽到红色代币的概率是多少），需要重复此过程多次：通过定义一个 Python 函数（类似于数学函数）来实现代码的重复执行：

然后你可以调用此函数，将 `bag` 作为抽取的容器传递给它：

```python
'Blue'
```

```python
'Red'
```

为了测量抽到红色代币的概率，需要重复此过程不是一次或两次，而是数万次。你将使用一种称为“列表推导式”的方法来完成此操作，它类似于用于创建集合的常用数学符号：

$$\begin{array}{l} \begin{array}{l} {S_{1} = \{ f(x)\text{~for~}x\text{~in~}S_{2}\}} \end{array} \end{array}$$

你可以确认你得到了正确数量的样本：

```python
10000
```

使用此方法，你现在可以使用 `==`（双等号）来检查这些样本中有多少是 `Red`：

```python
0.4071
```

你抽样得到的概率约为 0.41。理论值是 $\frac{5}{5 + 7}$：

```python
0.4166666666666667
```

为了回答第二个问题（得到正面的概率是多少？），你需要使用另一个 Python 工具：`if` 语句。这将让你编写一个函数，精确地执行问题中描述的操作：

*   选择一个代币；
*   设置抛掷给定硬币的概率；以及
*   选择那枚硬币。

使用此方法，你可以根据问题描述进行抽样：

```python
('Red', 'Heads')
```

```python
('Red', 'Tails')
```

现在，你可以通过进行大量重复并检查哪些样本的硬币是正面，来找出得到正面的概率：

```python
0.576
```

你也可以从理论上计算这个概率，预期概率是：

$$\begin{array}{l} \begin{array}{l} \frac{41}{72} \end{array} \end{array}$$

```python
0.5694444444444444
```

你还可以使用样本来计算条件概率：如果硬币是正面，那么代币是红色的概率。这再次使用列表推导式符号完成，但包含一个 `if` 语句，该语句模拟了数学符号：

$$\begin{array}{l} \begin{array}{l} {S_{3} = \{ x \in S_{1}|{\text{~if some property of~}x\text{~holds}}\}} \end{array} \end{array}$$

```python
0.49236111111111114
```

理论值由以下公式给出：

$$\begin{array}{l} \begin{array}{l} {P(\text{Red}|\text{Heads}) = \frac{P(\text{Heads}|\text{Red})P(\text{Red})}{P(\text{Heads})}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \frac{20}{41} \end{array} \end{array}$$

```python
0.4878048780487805
```

## 7.2 操作指南

### 7.2.1 创建列表

要创建一个列表（一个`可以`被修改的有序对象集合），请使用 `[]` 方括号。

例如：

```python
['Bread', 'Biscuits', 'Coffee']
```

你可以通过追加的方式将元素插入到列表末尾：

```python
['Bread', 'Biscuits', 'Coffee', 'Tea']
```

你也可以将列表组合在一起：

与元组一样，你也可以使用索引来访问元素：

### 7.2.2 定义函数

使用 `def` 关键字（define 的缩写）定义函数：

例如，使用以下方式定义函数 *f* : ℝ → ℝ，其中 *f*(*x*) = *x*³：

包含文档字符串很重要，因为它可以确保我们的代码清晰。你可以使用 `help` 访问该文档字符串：

```python
Help on function x_cubed in module __main__:
x_cubed(x)
    A function to return x ˆ 3
```

### 7.2.3 调用函数

一旦定义了函数，使用 `()` 调用它：

例如：

```python
8
```

```python
125
```

$$\begin{array}{l} \begin{array}{l} x^{3} \end{array} \end{array}$$

### 7.2.4 基于条件运行代码

要根据特定条件是否满足来运行代码，请使用 `if` 语句。

```python
if condition:
    INDENTED BLOCK OF CODE TO RUN IF CONDITION IS TRUE
else:
    OTHER INDENTED BLOCK OF CODE TO RUN IF CONDITION IS NOT TRUE
```

这些 `if` 语句与函数结合使用时最为有用。例如，你可以定义以下函数：

$$\begin{array}{l} \begin{array}{l} {f(x) = \left\{ \begin{matrix} x^{3} & {\text{~if~}x < 0} \\ x^{2} & \text{~otherwise} \end{matrix} \right.} \end{array} \end{array}$$

```python
0
```

```python
-1
```

```python
9
```

这是另一个函数的示例，该函数返回给定商品的价格，如果函数中未指定该商品，则价格为 0：

```python
3.5
```

```python
3
```

```python
0
```

### 7.2.5 使用列表推导式创建列表

你可以使用 `列表推导式` 从旧列表创建一个新列表。

这对应于使用通常的数学符号从另一个集合构建集合：

$$\begin{array}{l} \begin{array}{l} {S_{2} = \{ f(x)\text{~for x in~}S_{1}\}} \end{array} \end{array}$$

如果 *f*(*x*) = *x* − 5 且 *S*[1] = {2, 5, 10}，那么你将得到：

$$\begin{array}{l} \begin{array}{l} {S_{2} = \{ - 3,0,5\}} \end{array} \end{array}$$

在 Python 中，这可以按如下方式完成：

```python
[-3, 0, 5]
```

你可以将其与函数结合使用，以编写简洁高效的代码。

例如，你可以使用以下方式计算一篮商品的价格：

```python
[0.5, 0.5, 3.5, 2]
```

### 7.2.6 对列表中的项目求和

你可以使用 `sum` 工具计算列表中项目的总和：

```python
6
```

你也可以直接使用 `sum`，而无需专门创建列表。这对应于以下数学符号：

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{s \in S}f(s)} \end{array} \end{array}$$

并使用以下方式完成：

这与以下方式得到相同的结果：

但它更高效。以下是获取一篮商品总价的示例：

```python
6.5
```

### 7.2.7 从可迭代对象中抽样

要从任何项目集合中随机抽样，请使用 `random` 库和 `choice` 工具。

```python
'Toothpaste'
```

### 7.2.8 抽取随机数

要抽取 0 到 1 之间的随机数，请使用 `random` 库和 `random` 工具。

例如：

```python
0.7558634290782174
```

### 7.2.9 重现随机事件



Python `random` 模块生成的随机数过程被称为伪随机数，这意味着可以通过**播种**随机过程来让计算机重现这些数字。

```
0.8444218515250481
```

```
0.7579544029403025
```

```
0.8444218515250481
```

## 7.3 练习

1.  对于以下每种情况，编写一个函数，并反复使用它来模拟事件以给定概率发生的概率：

    1.  $\frac{2}{7}$

    2.  $\frac{1}{10}$

    3.  $\frac{1}{100}$

    4.  1

2.  编写一个函数，并反复使用它来模拟从以下每种配置中选出红色代币的概率：

    1.  一个装有 4 个红色代币和 4 个绿色代币的袋子。

    2.  一个装有 4 个红色代币、4 个绿色代币和 10 个黄色代币的袋子。

    3.  一个装有 0 个红色代币、4 个绿色代币和 10 个黄色代币的袋子。

3.  一个实验包括从一个袋子里取出一个代币并抛掷一枚硬币。袋子里有 3 个红色代币和 4 个蓝色代币。从袋中随机取出一个代币，记下其颜色，然后将代币放回袋中。

    当取出红色代币时，抛掷一枚正面朝上概率为 $\frac{4}{5}$ 的有偏硬币。

    当取出蓝色代币时，抛掷一枚正面朝上概率为 $\frac{2}{5}$ 的有偏硬币。

    1.  近似计算取出红色代币的概率？

    2.  近似计算得到正面的概率？

    3.  如果得到了正面，近似计算已取出红色代币的概率。

4.  在随机选择的一天，一个人乘汽车、自行车或步行上学的概率分别为 1/2、1/6 和 1/3。使用这些出行方式迟到的概率分别为 1/5、2/5 和 1/10。

    1.  近似计算一个人步行上学且迟到的概率。

    2.  近似计算一个人不迟到的概率。

    3.  已知一个人迟到了，近似计算他们没有步行上学的概率。

## 7.4 补充信息

### 7.4.1 Python 列表和 Python 元组有什么区别？

Python 中最常用的两种可迭代对象是列表和元组。实际上它们有许多相似之处，它们都是有序的对象集合，可以在列表推导式以及其他方式中使用。

*   元组是**不可变的**

*   列表是**可变的**

这意味着一旦创建，元组就不能被更改，而列表可以。

一般经验法则是：如果你不需要修改你的可迭代对象，那么使用元组，因为它们在计算上更高效。

### 7.4.2 为什么布尔值的求和会计算 True 的数量？

在教程和其他地方，你创建了一个布尔值列表，然后对其求和。以下是一些步骤：

```
[True, True, False]
```

当你对这个列表求和时，你会得到一个数值：

```
2
```

这实际上是将 `True` 值计为 1，将 `False` 值计为 0。

```
1
```

```
0
```

### 7.4.3 `print` 和 `return` 有什么区别？

在函数中，你使用 `return` 语句。这做了两件事：

1.  为函数运行赋值；

2.  结束函数。

`print` 语句**仅**显示输出。

例如，创建以下集合：

$$\begin{array}{l} \begin{array}{l} {S = \{ f(x)\text{~for~}x \in \{ 0,\pi/4,\pi/2,3\pi/4\}\}} \end{array} \end{array}$$

其中 *f*(*x*) = cos²(*x*)。

正确的方法是：

```
[1, 1/2, 0, 1/2]
```

如果你将函数定义中的 `return` 语句替换为 `print`，你会得到：

```
1
1/2
0
1/2
```

函数已经运行并显示了输出。

**然而**，如果你查看 `S` 是什么，你会发现函数没有返回任何内容：

```
[None, None, None, None]
```

### 7.4.4 Python 如何采样随机性？

当使用 Python `random` 模块时，你实际上是在生成一个伪随机过程。真正的随机性实际上并不常见。

伪随机性是数学的一个重要领域，因为创建不可预测的数字序列的强大算法对于密码学安全至关重要。

Python 中用于随机性的特定算法称为梅森旋转算法，这是最先进的。

### 7.4.5 文档字符串和注释有什么区别？

在 Python 中，可以使用 `#` 符号编写被忽略的语句。这创建了所谓的“注释”。例如：

然而，文档字符串是“附加”到函数上的东西，可以被 Python 访问。如果你重写函数以采样教程中的实验，不使用文档字符串而使用注释，你会有：

现在，如果你尝试访问函数的帮助信息，你将无法获得：

```
Help on function sample_experiment in module __main__:
sample_experiment(bag)
```

此外，如果你查看带有注释的代码，你会看到由于变量名的选择，注释实际上是多余的。

在软件工程中，普遍认为注释表明你的代码不够清晰，因此最好编写清晰的文档，通过文档字符串解释为什么要做某事。

# 第 8 章 序列

DOI: [10.1201/9781003451860-8](https://doi.org/10.1201/9781003451860-8)

序列的正式定义是具有潜在重复的有序对象的集合。对这些序列的研究会得出许多有趣的结果。在这里，你将专注于使用递归定义来生成序列中的值。

## 8.1 教程

你将使用一种称为**递归**的计算机编程技术来解决以下问题。

一个序列 *a*[1], *a*[2], *a*[3], … 定义为：

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = k,} \\ {a_{n + 1} = 2a_{n}7,n \geq 1,} \end{array} \right. \end{array} \end{array}$$

其中 *k* 是一个常数。

1.  写出用 *k* 表示的 *a*[2] 的表达式。

2.  证明 *a*[3] = 4*k* − 21

3.  已知 $\sum\limits_{r = 1}^{4}a_{r} = 43$，求 *k* 的值。

你将使用 Python 定义一个函数来重现 *a[k]* 的数学定义：

你可以用它来计算 *k* = 4 时的 *a*[3]：

```
-5
```

你可以用它来计算 *k* = 1 时的 *a*[5]：

```
-89
```

最后，也可以将符号值传递给 `k_value`。这允许你回答第一个问题：

$$\begin{array}{l} \begin{array}{l} {2k - 7} \end{array} \end{array}$$

同样对于 *a*[3]：

$$\begin{array}{l} \begin{array}{l} {4k - 21} \end{array} \end{array}$$

对于最后一个问题，首先计算总和：

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{r = 1}^{4}a_{r}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {15k - 77} \end{array} \end{array}$$

这允许你创建给定的方程并求解：

$$\begin{array}{l} \begin{array}{l} \left\{ 8 \right\} \end{array} \end{array}$$

## 8.2 操作指南

### 8.2.1 使用递归定义函数

可以使用 Python 中的递归函数来定义递归表达式。这需要两件事：

*   递归规则：将当前项与另一项相关联的东西；

*   基本情况：不需要递归规则即可计算的特定项。

考虑以下数学表达式：

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = 1,} \\ {a_{n} = 2a_{n - 1},n > 1,} \end{array} \right. \end{array} \end{array}$$

*   递归规则是：*a*[*n*] = 2*a*[*n* − 1]；

*   基本情况是：*a*[1] = 1。

在 Python 中可以写成：

这里你可以得到前七项：

```
[1, 2, 4, 8, 16, 32, 64]
```

## 8.3 练习

1.  使用递归，获取以下序列的前 10 项：

    1.  $\left\{ \begin{array}{l} {a_{1} = 1,} \\ {a_{n} = 3a_{n - 1},n > 1} \end{array} \right.$

    2.  $\left\{ \begin{array}{l} {b_{1} = 3,} \\ {b_{n} = 6b_{n - 1},n > 1} \end{array} \right.$




3.  $\left\{ \begin{array}{The request was rejected because it was considered high risk



$$\begin{array}{l} \begin{array}{l} h \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {e^{b}e^{a\log{(m)}}} \end{array} \end{array}$$

可以改写为：

$$\begin{array}{l} \begin{array}{l} {e^{b}m^{a}} \end{array} \end{array}$$

将斜率和截距的值代入这些表达式，即可得到所需的关系式：

$$\begin{array}{l} \begin{array}{l} \frac{78.9185114479915}{m^{0.03854770754232}} \end{array} \end{array}$$

图 9.2 是一个展示此关系的图表。

![这显示了心率与运动分钟数的散点图，以及一条随运动分钟数增加而下降的拟合曲线。](img/fig9_2.jpg)

图 9.2 Anne 收集的数据散点图及拟合关系。

## 9.2 如何

### 9.2.1 计算离散度和集中趋势的度量

#### 9.2.1.1 计算均值

你可以使用 `statistics.mean` 来计算一组数据的均值，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的均值：

```
 10.166666666666666
```

#### 9.2.1.2 计算中位数

你可以使用 `statistics.median` 来计算一组数据的中位数，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的中位数：

```
 11.0
```

#### 9.2.1.3 计算总体标准差

你可以使用 `statistics.pstdev` 来计算一组数据的总体标准差，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的总体标准差：

```
 6.039223643997813
```

#### 9.2.1.4 计算样本标准差

你可以使用 `statistics.stdev` 来计算一组数据的样本标准差，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的样本标准差：

```
 6.6156380392723015
```

#### 9.2.1.5 计算总体方差

你可以使用 `statistics.pvariance` 来计算一组数据的总体方差，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的总体方差：

```
 36.47222222222222
```

#### 9.2.1.6 计算样本方差

你可以使用 `statistics.variance` 来计算一组数据的样本方差，它接受一个可迭代对象。

例如，计算 (1, 5, 10, 12, 13, 20) 的样本方差：

```
 43.766666666666666
```

#### 9.2.1.7 计算最大值

你可以使用 `max` 来计算一组数据的最大值，它接受一个可迭代对象：

例如，计算 (1, 5, 10, 12, 13, 20) 的最大值：

```
 20
```

#### 9.2.1.8 计算最小值

你可以使用 `min` 来计算一组数据的最小值，它接受一个可迭代对象：

例如，计算 (1, 5, 10, 12, 13, 20) 的最小值：

```
 1
```

#### 9.2.1.9 计算分位数

要计算将数据划分为 *n* 个等概率区间的切分点，你可以使用 `statistics.quantiles`，它接受一个可迭代对象和区间数量。

例如，计算将 (1, 5, 10, 12, 13, 20) 划分为四个等概率区间的切分点（在这种情况下，分位数称为四分位数）：

```
 [4.0, 11.0, 14.75]
```

### 9.2.2 计算样本协方差

要计算两个数据集的样本协方差，你可以使用 `statistics.covariance`，它接受两个可迭代对象。

例如，计算 *x* = (1, 5, 10, 12, 13, 20) 和 *y* = (3, −3, 6, −2, 1, 2) 的样本协方差：

```
 1.1666666666666674
```

### 9.2.3 计算皮尔逊相关系数

要计算两个数据集的相关系数，你可以使用 `statistics.correlation`，它接受两个可迭代对象。

例如，计算 *x* = (1, 5, 10, 12, 13, 20) 和 *y* = (3, −3, 6, −2, 1, 2) 的相关系数：

```
 0.05325222181462787
```

### 9.2.4 拟合最佳拟合线

要执行线性回归以在两个数据集之间拟合一条最佳拟合线，你可以使用 `statistics.linear_regression`，它接受两个可迭代对象并返回一个包含直线斜率和截距的元组。

例如，计算 *x* = (1, 5, 10, 12, 13, 20) 和 *y* = (−3, −14, −31, −6, −40, −70) 的相关系数：

```
 LinearRegression(slope=-3.2338156892612333, intercept=5.543792840822537)
```

![这显示了一条拟合到一组点的曲线。](img/fig9_3.jpg)

图 9.3 一条最佳拟合线。

### 9.2.5 创建正态分布实例

可以使用 `statistics.NormalDist` 创建一个均值为 *μ*、标准差为 *σ* 的正态分布：

例如，创建 *μ* = 3 和 *σ* = .5 的正态分布：

```
 NormalDist(mu=3.0, sigma=0.5)
```

### 9.2.6 使用正态分布的累积分布函数

对于一个均值为 *μ*、标准差为 *σ* 的正态分布实例，累积分布函数给出 *F*(*x*) = *P*(*X* < *x*)（正态分布随机变量小于 *X* 的概率），可以通过 `statistics.NormaDist.cdf` 访问。

例如，对于一个 *μ* = 3 和 *σ* = .5 的正态分布随机变量，求 *X* < 2 的概率：

```
 0.02275013194817921
```

### 9.2.7 使用正态分布的逆累积分布函数

对于一个均值为 *μ*、标准差为 *σ* 的正态分布实例，逆累积分布函数对于给定的 *p* 给出 *x*，使得 *p* = *P*(*X* < *x*)，可以通过 `statistics.NormaDist.inv_cdf` 访问。

例如，对于一个 *μ* = 3 和 *σ* = .5 的正态分布随机变量，求其值小于某个值的概率为 0.7 时的 *X* 值：

```
 3.2622002563540202
```

## 9.3 练习

1.  对于以下每组数据：

    1.  数据集 1：

    2.  数据集 2：

    3.  数据集 3：

    4.  数据集 4：

        计算：

        *   均值，

        *   中位数，

        *   最大值，

        *   最小值，

        *   总体标准差，

        *   样本标准差，

        *   总体方差，

        *   样本方差，

        *   四分位数（*n* = 4 的分位数集合），以及

        *   十分位数（*n* = 10 的分位数集合）。

2.  计算以下来自问题 1 的数据对的样本协方差和相关系数：

    1.  `data_set_1` 和 `data_set_4`

    2.  `data_set_3` 和 `data_set_4`

    3.  `data_set_2` 和 `data_set_3`

    4.  `data_set_1` 和 `data_set_2`

3.  对于问题 1 中的每个数据集，获取该数据集与其自身的协方差和相关系数。

4.  获取问题 2 中数据对的 a 值。

5.  给定一个由 250 个个体组成的集合，其身高服从均值为 165、标准差为 5 的正态分布。身高在 150 到 160 之间的预期个体数量是多少？

6.  考虑一个班级测试，其分数服从均值为 65、标准差为 5 的正态分布。

    1.  未通过班级测试（分数低于 40）的概率是多少？

    2.  班级中有多大比例的学生获得一等成绩（分数高于 70）？

    3.  只有 10% 的学生预期会超过的分数是多少？

## 9.4 更多信息

### 9.4.1 样本方差、总体方差以及标准差之间有什么区别？

对于一组给定的 *N* 个值 *x*[1], *x*[2], …, *x*[*N*]，其均值为 $\overline{x}$，样本标准差由下式给出：

$$\begin{array}{l} \begin{array}{l} {\sigma = \sqrt{\frac{\sum\limits_{i = 1}^{N}{(x_{i} - \overline{x})^{2}}}{N - 1}}} \end{array} \end{array}$$

样本方差由下式给出：

$$\begin{array}{l} \begin{array}{l} \sigma^{2} \end{array} \end{array}$$

总体标准差由下式给出：

$$\begin{array}{l} \begin{array}{l} {\sigma = \sqrt{\frac{\sum\limits_{i = 1}^{N}{(x_{i} - \overline{x})^{2}}}{N}}} \end{array} \end{array}$$

总体方差由下式给出：



$$\begin{array}{l} \begin{array}{l} \sigma^{2} \end{array} \end{array}$$

当所讨论的数据集是整个总体时，应使用总体标准差和/或方差。

当所讨论的数据集是整个总体的样本时，应使用样本标准差和/或方差。计算中的修正旨在抵消潜在的偏差。

### 9.4.2 如何绘制最佳拟合线？

用于绘图的主要库是 `matplotlib`。以下是一些代码，用于绘制两组数据的数据点和回归线。图 9.4 展示了输出结果。

![这显示了一个散点图和一条拟合线。](img/fig9_4.jpg)

图 9.4 绘制拟合线的示例。

### 9.4.3 Python 中还有哪些其他统计工具？

`statsmodels` 库允许进行更广泛的统计分析。`scikit-learn` 库可以说是 Python 最流行的库之一。从技术上讲，它是一个机器学习库，而非统计库。

### 9.4.4 机器学习和统计学有什么区别？

在很多情况下，这里的区别更多是术语上的问题，而非实际的有形差异。

例如，`scikit-learn` 库有一个线性回归工具，`statsmodels` 和 `statistics` 库也有。

在实践中，统计学通常更具描述性，例如，使用线性回归来理解两个变量之间的关系。而机器学习则更具预测性，例如，使用线性回归从一个变量的值预测另一个变量的值。

许多现代应用数学使用神经网络等工具，这些工具被认为来自机器学习领域。

# 第 10 章 微分方程

DOI: [10.1201/9781003451860-10](https://doi.org/10.1201/9781003451860-10)

微分方程是关联一个或多个量及其导数的方程。这些方程通常可用于对现实世界系统进行建模。

## 10.1 教程

你将使用计算机来解决以下问题，以完成一些更繁琐的计算。

一个容器中有体积为 *V* 的液体，液体以与 *e*^(−*t*) 成正比的速率注入（其中 *t* 是某种时间度量）。最初容器是空的，在 *t* = 3 个时间单位后，液体的体积为 15。

1.  证明 $V(t) = \frac{- 15e^{3}}{1 - e^{3}}(1 - e^{- t})$。

2.  求极限 $\lim\limits_{t \rightarrow \infty}V(t)$。

你首先需要创建问题中描述的微分方程：

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dt}V(t) = ke^{- t}} \end{array} \end{array}$$

为了求解微分方程，写为：

$$\begin{array}{l} \begin{array}{l} {V(t) = C_{1} - ke^{- t}} \end{array} \end{array}$$

注意问题给出了一个初始条件：“最初容器是空的”，这对应于 *V*(0) = 0。你可以将此条件传递给求解微分方程的调用：

$$\begin{array}{l} \begin{array}{l} {V(t) = k - ke^{- t}} \end{array} \end{array}$$

你还知道 *V*(3) = 15，这对应于以下方程：

$$\begin{array}{l} \begin{array}{l} {- \frac{k}{e^{3}} + k = 15} \end{array} \end{array}$$

你可以解这个方程来找到 *k* 的值：

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{15e^{3}}{1 - e^{3}} \right\} \end{array} \end{array}$$

这就是所需的值。

你可以使用 *V*(*t*) 的完整表达式来求极限：

$$\begin{array}{l} \begin{array}{l} {- \frac{15e^{3}}{1 - e^{3}}} \end{array} \end{array}$$

这大约等于：

```
 15.78593544736884
```

## 10.2 操作指南

### 10.2.1 创建符号函数

要创建符号函数，请使用 `sympy.Function`。

例如：

```
 y
```

你可以将符号变量传递给这个符号函数：

$$\begin{array}{l} \begin{array}{l} {y(x)} \end{array} \end{array}$$

现在，你可以创建符号函数的导数：

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dx}y(x)} \end{array} \end{array}$$

### 10.2.2 创建微分方程

要创建微分方程，请使用 `sympy.Eq`。

其中 `lhs` 和 `rhs` 是 *y*、$\frac{dy}{dx}$ 和 *x* 的表达式。

例如，要创建微分方程：$\frac{dy}{dx} = \cos(x)y$，写为：

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dx}y(x) = y(x)\cos(x)} \end{array} \end{array}$$

### 10.2.3 获取微分方程的通解

要获取微分方程的通解，请使用：`sympy.dsolve`。

例如，要解微分方程：$\frac{dy}{dx} = \cos(x)y$，写为：

$$\begin{array}{l} \begin{array}{l} {y(x) = C_{1}e^{\sin{(x)}}} \end{array} \end{array}$$

### 10.2.4 获取微分方程的特解

要获取微分方程的特解，请使用：`sympy.dsolve` 并传递初始条件：`ics`。

例如，要解微分方程：$\frac{dy}{dx} = \cos(x)y$，条件为 *y*(5) = *π*，写为：

$$\begin{array}{l} \begin{array}{l} {y(x) = \pi e^{- \sin{(5)}}e^{\sin{(x)}}} \end{array} \end{array}$$

## 10.3 练习

1.  创建以下微分方程：

    1.  $\frac{dy}{dx} = \cos(x)$

    2.  $\frac{dy}{dx} = 1 - y$

    3.  $\frac{dy}{dx} = \frac{x\, - \, 50}{10}$

    4.  $\frac{dy}{dx} = y^{2}\ln(x)$

    5.  $\frac{dy}{dx} = (1 + y)^{2}$

2.  求问题 1 中方程的通解。

3.  求问题 1 中方程在以下特定条件下的特解：

    1.  *y*(0) = *π*

    2.  *y*(2) = 3

    3.  *y*(50) = 1

    4.  *y*(*e*) = 1

    5.  *y*(−1) = 3

4.  一个种群（*p*）的增长率等于其规模的 1%。

    1.  定义模拟这种情况的微分方程。

    2.  已知 *p*(0) = 5000，求 5 个时间单位后的种群数量。

5.  一杯热饮的温度变化率与其温度（*T*）和室温（*T[R]*）之差成正比。

    1.  定义模拟这种情况的微分方程。

    2.  求解该微分方程。

    3.  已知 *T*(0) = 100 且室温为 $*T*[*R*] = 20 $，求特解。

    4.  使用特解来确定，如果 3 个时间单位后 *T*(3) = 90，那么饮料需要多长时间才能达到可饮用的温度（80 度）。

## 10.4 更多信息

### 10.4.1 如何求解微分方程组？

给定如下微分方程组：

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{matrix} {\frac{dx}{dt} =} & {x - y} \\ {\frac{dy}{dt} =} & {x + y} \\ {y(0) =} & 250 \\ {y(1) =} & 300 \end{matrix} \right. \end{array} \end{array}$$

你可以使用 `sym.dsolve` 来求解，但不是传递单个微分方程，而是传递一个包含多个方程的可迭代对象：

$$\begin{array}{l} \begin{array}{l} {x(t) = - \frac{50\beta\left( 5e^{\sqrt{\alpha\beta}} - 6 \right)e^{\sqrt{\alpha\beta}}e^{- t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left( e^{2\sqrt{\alpha\beta}} - 1 \right)} + \frac{50\beta\left( 6e^{\sqrt{\alpha\beta}} - 5 \right)e^{t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left( e^{2\sqrt{\alpha\beta}} - 1 \right)}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {y(t) = \frac{50 \cdot \left( 5e^{\sqrt{\alpha\beta}} - 6 \right)e^{\sqrt{\alpha\beta}}e^{- t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1} + \frac{50 \cdot \left( 6e^{\sqrt{\alpha\beta}} - 5 \right)e^{t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1}} \end{array} \end{array}$$

### 10.4.2 如何数值求解微分方程？

有些微分方程没有用初等函数表示的封闭形式解。例如，Airy 或 Stocks 方程：

$$\begin{array}{l} \begin{array}{l} {\frac{d^{2}y}{dx^{2}} = xy} \end{array} \end{array}$$




尝试使用 Sympy 求解此方程，得到：

$$\begin{array}{l} \begin{array}{l} {y(x) = C_{1}Ai(x) + C_{2}Bi(x)} \end{array} \end{array}$$

这是 `A[i]` 和 `B[i]` 的线性组合，它们是被称为第一类和第二类艾里函数的特殊函数。

使用 `scipy.integrate` 可以数值求解这个微分方程。

首先，定义一个新变量 $u = \frac{dy}{dx}$，这样二阶微分方程就可以表示为一阶微分方程组：

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{matrix} {\frac{du}{dx} =} & {xy} \\ {\frac{dy}{dx} =} & u \end{matrix} \right. \end{array} \end{array}$$

现在定义一个 Python 函数，返回该方程组的右侧：

你可以将此函数传递给 `scipy.integrate.odeint`，这是一个执行微分方程数值积分的工具。注意，它无法处理符号变量，因此需要 (`u`, `y`) 的初始数值。

这将返回一个对应于 (`u`, `y`) 状态的值数组。

```
 array([[ 0.1       ,   -0.5       ],
       [ 0.09989617,   -0.49795991],
       [ 0.09958578,   -0.49592403],
       [ 0.09907053,   -0.49389658],
       ...
       [-0.09525243,   -0.46835567],
       [-0.10414704,   -0.47038996],
       [-0.11327831,   -0.47260818],
       [-0.12265169,   -0.47501521],
       [-0.13227299,   -0.47761605]])
```

图 10.1 展示了上述结果的绘图，并与精确的预期值（使用第一类和第二类艾里函数获得）进行了比较。

![一张图展示了数值近似与斯托克斯微分方程解的封闭形式表达式之间的良好匹配](img/fig10_1.jpg)

图 10.1 斯托克斯微分方程的数值解与精确解。

# III 构建工具

# 第 11 章 变量、条件与循环

DOI: [10.1201/9781003451860-11](https://doi.org/10.1201/9781003451860-11)

在前面的章节中，你已经探索了许多工具，使你能够更有效地运用数学知识。在本书的这一部分，你将开始获得构建此类工具所需的知识。

## 11.1 教程

你将在此使用计算机获取一些证据，以帮助解决以下问题。

考虑以下多项式：

$$\begin{array}{l} \begin{array}{l} {p(n) = n^{2} + n + 41} \end{array} \end{array}$$

1.  验证对于 `n` ∈ ℤ 直到 `n` = 20，`p(n)` 是否为素数。

2.  `p(n)` 不再是素数的最小 `n` 值是多少？

你将首先为 `p(n)` 定义一个函数：

你将使用 `sympy` 来检查一个数是否为素数。

```
 True
```

```
 False
```

现在，为了回答第一个问题，你将使用列表推导式创建一个布尔变量列表，以确认 `p(n)` 是否为素数。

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
```

你可以使用 `all` 工具来检查所有布尔值是否为真：

```
 True
```

在这种情况下，你可以基本上使用以下方式重复之前的练习：

```
 True
```

两种方法的主要区别在于，你可以包含多行缩进代码，以便为 `range(21)` 中的每个 `n` 值重复执行。

为了回答第二个问题，你将重复代码，直到 `p(n)` 的值不再是素数。

```
 40
```

确实，对于 `n` = 40，你有：

```
 1681
```

并且

```
 False
```

`sympy` 也可以对数字进行因式分解：

```
 {41: 2}
```

确实：

```
 1681
```

## 11.2 操作指南

### 11.2.1 定义整数变量

要定义整数变量，请使用 `=` 运算符，即赋值运算符。创建变量名，然后是赋值运算符，后跟整数值。

例如：

```
 2020
```

### 11.2.2 定义浮点数变量

要定义浮点数变量，请使用 `=` 运算符，即赋值运算符。创建变量名，然后是赋值运算符，后跟实数值。

例如：

```
 2.54
```

### 11.2.3 定义字符串变量

要定义字符串变量，请使用 `=` 运算符，即赋值运算符。创建变量名，然后是赋值运算符，后跟字符串，字符串是引号之间的字符组合。

例如：

```
 'roseau'
```

### 11.2.4 定义布尔变量

布尔变量是两种值之一：`True` 或 `False`。要定义布尔变量，请使用 `=` 赋值运算符。创建变量名，然后是赋值运算符，后跟布尔变量（`True` 或 `False`）。

例如：

### 11.2.5 检查变量的类型

你可以使用 `type` 工具获取变量的类型。

其中 `object` 是任何变量。

例如：

```
 int
```

```
 float
```

```
 str
```

如果一个数值变量带有任何小数部分（包括 0），则它被视为浮点数。

### 11.2.6 操作数值变量

数值可以组合以创建新的数值变量。

1.  加法，2 + 2：`2 + 2`；

2.  减法，3 − 1：`3 - 1`；

3.  乘法，3 × 5：`3 * 5`；

4.  除法，20/5：`20 / 5`；

5.  求幂，2⁴：`2 ** 4`；

6.  整数取余，5 *mod* 2：`5 % 2`；以及

7.  组合运算，$\frac{2^{3} + 1}{4}$：`(2 ** 3 + 1) / 4`；

例如：

```
 66.92913385826772
```

这类似于 第 2.3.6 节 中所示的内容。

一些语言，包括 Python，提供了一种“原地”操作变量的快捷方式。以下代码将变量 `money` 替换为 `money` 的 3 倍：

这等同于：

### 11.2.7 在字符串中包含变量

可以使用**字符串格式化**在字符串中使用变量。在 Python 中有多种方法可以实现这一点，但当前的最佳实践是使用 f-strings。

例如，以下代码创建一个使用随机数的字符串：

```
 'Here is a random number: 0.8444218515250481'
```

### 11.2.8 组合布尔变量集合

给定一个布尔值的可迭代对象，可以使用 `any` 或 `all` 来检查其中是否有任何或全部为 `True`：

例如：

```
 False
```

```
 True
```

### 11.2.9 **如果**条件成立则运行代码

向计算机发出指令的一个重要部分是指定何时执行不同的操作。这通过所谓的 `if` 语句来完成。在 `if` 之后，期望一个布尔变量，如果该布尔值为 `True`，则运行其后的缩进代码。否则不运行。

例如，以下代码选择一个 0 到 100 之间的随机整数，然后根据数字的不同返回不同的字符串。

```
 'The random number (49) is odd.'
```

### 11.2.10 **对于**给定的变量集重复代码

给定一个可迭代对象，可以为其中的每个项目重复执行一些代码。这通过所谓的 `for` 循环来完成。在 `for` 之后给出一个占位符变量，然后是 `in` 关键字和可迭代对象。之后是将为可迭代对象的每个值重复执行的缩进代码。

例如，以下代码将为可迭代对象中的每个给定值打印一条消息：

```
 The  variable  Dog has type <class 'str'>
The  variable  3 has type <class 'int'>
The  variable  2 has type <class 'int'>
The  variable  -1.0 has type <class 'float'>
```

### 11.2.11 **当**给定条件成立时重复代码

要当条件成立时重复代码，应使用 `while` 循环。与 `if` 语句类似，在 `while` 之后期望一个布尔变量，如果该布尔值为 `True`，则重复其后的缩进代码。运行一次后，再次检查布尔值。当布尔值为 `False` 时，跳过缩进代码。

以下是一些代码，它重复选择一个随机整数，直到该数字为偶数。

```
 2
```

### 11.2.12 遍历两个可迭代对象的项目对




要创建一个由两个独立可迭代对象中的元素配对组成的新可迭代对象，请使用 `zip`：

例如：

```
[('Carrots', 4),
 ('Potatoes', 2),
 ('Strawberries', 6),
 ('Juice', 3),
 ('Ice cream', 10)]
```

### 11.2.13 遍历可迭代对象中的元素并获取其索引

要遍历可迭代对象中的元素并跟踪其索引，请使用 `enumerate`：

例如：

```
[(0,   'Carrots'),
 (1,   'Potatoes'),
 (2,   'Strawberries'),
 (3,   'Juice'),
 (4,   'Ice cream')]
```

## 11.3 练习

1.  使用 `for` 循环打印以下每个可迭代对象中变量的类型：

    1.  `iterable = (1, 2, 3, 4)`

    2.  `iterable = (1, 2.0, 3, 4.0)`

    3.  `iterable = (1, “dog”, 0, 3, 4.0)`

2.  考虑以下多项式：

    $$\begin{array}{l} \begin{array}{l} {3n^{3} - 183n^{2} + 3318n - 18757} \end{array} \end{array}$$

    1.  使用 `sympy.isprime` 函数，找出使该多项式绝对值不是质数的最小正整数 `n` 值？

    2.  在第一个非质数值之前，有多少个不同的质数？（提示：`set` 工具在这里可能很有用。）

3.  对于 `n` ∈ {0, 10, 100, 2000} 中的每个值，验证以下恒等式：

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}i = \frac{n(n + 1)}{2}} \end{array} \end{array}$$

4.  对于所有小于 5000 的正整数 `n`，验证以下恒等式：

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}i^{2} = \frac{n(n + 1)(2n + 1)}{6}} \end{array} \end{array}$$

5.  重复以下实验：在 0 到 10 之间随机选择一个整数，直到选到偶数，重复 1000 次。选择到偶数的平均次数是多少？

## 11.4 更多信息

### 11.4.1 为什么我不能只使用 `while` 循环？

`for` 循环允许你遍历任何对象集合。有些语言没有通用的 `for` 循环。在某些情况下，只能遍历一组整数（类似于 `for i in range(n)` 模式）或只能使用 `while` 循环。

因此，你经常会看到使用 `while` 循环而不是 `for` 循环的代码。例如：

```
Winter
Spring
Summer
Autumn
```

上述代码等同于：

```
Winter
Spring
Summer
Autumn
```

虽然可以使用 `while` 循环代替 `for` 循环，但这样做没有任何优势，实际上只有缺点：

*   使用 `while` 循环需要遍历可迭代对象两次：第一次使用 `len` 计算其长度，第二次在 `while` 语句本身中。

*   代码中出错的可能性更大：在布尔条件中出现“差一”错误并非不可能。

*   可读性较差。

以下是一个好的指导原则：

*   当你知道要遍历什么时，使用 `for` 循环。

*   当你只知道应该在特定条件下迭代时，使用 `while` 循环。

### 11.4.2 为什么我不应该检查布尔值是否等于 `True` 或 `False`

可以通过将另一个布尔值与 `True` 或 `False` 进行比较来创建布尔值，例如：

```
False
```

因此，在使用 `if` 或 `while` 语句时，你有时可能会看到类似以下内容：

```
2
```

或：

```
2
```

然而，这不是最佳实践。更好的方法是使用 `is` 而不是 `==`：

```
2
```

这是由于使用 `==` 时，非布尔值的变量将被转换为布尔值，这可能不是预期的行为。

例如：

```
True
```

然而：

```
False
```

# 第 12 章 函数与数据结构

DOI: [10.1201/9781003451860-12](https://doi.org/10.1201/9781003451860-12)

在前面的章节中，你已经探索了许多工具，这些工具使你能够更有效地运用数学知识。在本章中，你将继续获取构建这些工具所需的知识，涵盖以下主题：

## 12.1 教程

与第 11 章类似，你将使用计算机来获取问题的数值证据。

考虑以下序列：

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{0} = 0,} \\ {a_{1} = 1,} \\ {a_{n} = a_{n - 1} + a_{n - 2},n \geq 2} \end{array} \right. \end{array} \end{array}$$

验证对于 `n` ≤ 500，以下恒等式成立：

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}a_{i} = a_{n + 2} - 1} \end{array} \end{array}$$

你将首先定义一个 `a(n)` 函数：

你将打印前十个数字以确保一切正常：

```
0
1
1
2
3
5
8
13
21
34
```

现在编写一个返回布尔值的函数：如果对于给定的 `n` 值方程成立，则返回 `True`，否则返回 `False`。

为 `n` ≤ 500 生成检查：

```
[True,
 True,
 True,
 ...
 True,
 True,
 True]
```

确认 `checks` 中的所有布尔值都是 `True`：

```
True
```

## 12.2 操作指南

前面的章节中已经介绍了两个重要的数据结构：

*   元组：第 6.2.1 节。

*   列表：第 7.2.1 节。

### 12.2.1 定义函数

参见第 7.2.2 节。

### 12.2.2 编写文档字符串

文档字符串是函数的一个属性，用于描述函数的功能。它可以描述函数做什么、如何做以及/或为什么这样做。以下是如何为一个接受变量并返回值的函数编写文档字符串。

例如，以下是如何编写一个函数，对于给定的 `x` 返回 `x³`：

### 12.2.3 创建元组

参见第 6.2.1 节。

### 12.2.4 创建列表

参见第 7.2.1 节。

### 12.2.5 使用列表推导式创建列表

参见第 7.2.5 节。

### 12.2.6 合并列表

给定两个列表，可以使用 `+` 运算符将它们合并以创建一个新列表：

以下是如何从两个独立列表创建单个列表的示例：

```
[1, 2, 3, 5, 6, 100]
```

### 12.2.7 向列表追加元素

使用 `append` 方法向列表追加元素。

以下是一个向字符串列表追加新字符串的示例：

```
['Vince', 'Zoe', 'Julien', 'Kaitlynn', 'Riggins']
```

### 12.2.8 从列表中移除元素

要从列表中移除给定元素，请使用 `remove` 方法。

以下是一个从数字列表中移除数字的示例：

```
[1, 94, 202, 5]
```

### 12.2.9 对列表排序

要对列表排序，请使用 `sort` 方法。

以下是一个示例：

```
['Julien', 'Kaitlynn', 'Vince', 'Zoe']
```

要按相反顺序对列表排序，请使用带有 `reverse=True` 参数的 `sort` 方法。

```
['Zoe', 'Vince', 'Kaitlynn', 'Julien']
```

### 12.2.10 从可迭代对象创建已排序的列表

要从可迭代对象创建已排序的列表，请使用 `sorted` 函数。

以下是一个示例：

```
[1, 6, 10, 20, 50, 50, 105]
```

### 12.2.11 访问可迭代对象中的元素

参见第 6.2.2 节。

### 12.2.12 查找可迭代对象中元素的索引

要确定可迭代对象中元素的位置，请使用 `index` 方法。

以下是一个示例：

```
2
```

### 12.2.13 使用负索引访问可迭代对象中的元素

可以使用负索引从可迭代对象的末尾开始计数来访问其元素。

以下是一个展示如何访问元组中倒数第二个元素的示例：

```
'Juice'
```

### 12.2.14 切片可迭代对象

要从可迭代对象创建一个新的可迭代对象，请使用 `[]` 并指定一个起始（包含）和结束（不包含）索引对。

例如：

```
('Strawberries', 'Juice', 'Ice cream')
```

### 12.2.15 查找可迭代对象中的元素数量

要计算可迭代对象中的元素数量，请使用 `len`：

例如：

```
5
```

### 12.2.16 创建集合

集合是不同对象的集合。在 Python 中，可以使用 `set` 命令对任何可迭代对象创建集合。如果可迭代对象中有非不同的对象，那么这是一种去除重复项的有效方法。

以下是一个创建集合的示例：

```
{1, 2, 3, 4, 10}
```



### 12.2.17 执行集合操作

两个集合之间的操作可以使用 Python 完成：

*   `S[1] ∪ S[2]`：`set_1 | set_2`

*   `S[1] ∩ S[2]`：`set_1 & set_2`

*   `S[1] ∖ S[2]`：`set_1 - set_2`

*   `S[1] ⊆ S[2]`（检查`S[1]`是否是`S[2]`的子集）：`set_1 <= set_2`

以下是一些执行上述操作的示例：

```
{1, 2, 3, 4, 5, 6, 7, 8, 9}
```

```
{4, 5}
```

```
{1, 2, 3}
```

```
False
```

### 12.2.18 创建哈希表

列表和元组允许我们根据位置立即检索值。哈希表允许我们创建任意的键值对，这样给定任何键，你都可以立即检索到对应的值。这在 Python 中称为字典，使用`{}`创建，它接受一组`键: 值`对。

例如，以下字典将宠物名称映射到它们的年龄：

```
{'Riggins': 4, 'Chick': 7, 'Duck': 7}
```

要检索一个值，使用`[]`将键传递给字典。

例如：

```
4
```

### 12.2.19 访问哈希表中的元素

如第 12.2.18 节所述，要访问哈希表中键的值，请使用`[]`。

也可以使用`get`方法。`get`方法还可以传递一个默认变量的值，当键不在哈希表中时返回该值：

例如：

```
-1
```

### 12.2.20 遍历哈希表中的键

要遍历哈希表中的键，请使用`keys()`方法：

例如：

```
dict_keys(['Riggins', 'Chick', 'Duck'])
```

### 12.2.21 遍历哈希表中的值

要遍历哈希表中的值，请使用`values()`方法：

例如：

### 12.2.22 遍历哈希表中的键值对

要遍历哈希表中的键值对，请使用`items()`方法：

例如：

```
dict_items([('Riggins', 4), ('Chick', 7), ('Duck', 7)])
```

## 12.3 练习

1.  编写一个生成`n!`的函数。

2.  编写一个生成第`n`个三角形数的函数，定义如下：

    $$\begin{array}{l} \begin{array}{l} {T_{n} = \frac{n(n + 1)}{2}} \end{array} \end{array}$$

3.  验证以下恒等式对于正整数`n ≤ 500`成立：

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}T_{i} = \frac{n(n + 1)(n + 2)}{6}} \end{array} \end{array}$$

4.  考虑**蒙提霍尔问题** [11]：

    > “假设你正在参加一个游戏节目，你被给予选择三扇门的机会：一扇门后面是一辆汽车；其他门后面是山羊。你选择了一扇门，比如 1 号门，主持人知道门后面是什么，他打开了另一扇门，比如 3 号门，那后面有一只山羊。然后他对你说：‘你想选择 2 号门吗？’

    > 

    > 换门对你有利吗？”

    1.  编写一个函数，模拟当你“坚持”初始选择时的游戏过程。你可能会发现`random.shuffle`和从列表中`pop`元素很有帮助。

    2.  编写一个函数，模拟当你“改变”选择时的游戏过程。你可能会发现从列表中移除元素很有帮助。

    3.  使用这两个函数重复游戏过程，并比较获胜的概率。

## 12.4 更多信息

### 12.4.1 编写文档字符串可以使用哪些格式？

第 12.2.2 节中描述的编写文档字符串所使用的格式是 Numpy 项目指定的格式。

除此之外，你还可以看到如何指定更多功能：

*   如何指示参数是可选的。

*   如何指定函数可能引发哪些类型的错误。

*   如何指定函数何时是生成器。

还有另外两种常见的规范：

*   Google 的 Python 风格指南。

*   Sphinx Python 风格指南。

### 12.4.2 是否有工具可以帮助编写文档字符串？

`darglint`库可用于检查文档字符串是否符合给定格式。

### 12.4.3 除了去重和集合操作，使用集合还有什么优势？

集合的一个宝贵用途是高效地识别一个元素是否在给定的可迭代对象中：

```
474 μs ± 2.51 s per loop (mean ± std. dev. of 7 runs, 1,000 loops each)
```

```
15.2 ns ± 0.121 ns per loop (mean ± std. dev. of 7 runs, 100,000,000 loops each)
```

# 第 13 章 面向对象编程

DOI: [10.1201/9781003451860-13](https://doi.org/10.1201/9781003451860-13)

在本书的第一部分，你学习了许多可以用来执行数学技术的工具。其中一个例子是`sympy.Symbol`对象，它创建一个符号变量。在本章中，你将看到如何定义类似的数学对象。

## 13.1 教程

你将编写一些代码来创建和操作表达式。使用`sympy`时这并非必要，因为所有需要的功能都在`sympy`中可用；然而，这将是一个很好的练习，有助于理解如何构建此类功能。

考虑以下二次方程：

$$\begin{array}{l} \begin{array}{l} {f(x) = 5x^{2} + 2x - 7} \\ {g(x) = - 4x^{2} - 3x + 12} \\ {h(x) = f(x) + g(x)} \end{array} \end{array}$$

不使用`sympy`，求出所有二次方程的根。

首先定义一个表示二次方程的对象。这称为一个类。

现在使用这个类来解决指定的问题。首先创建对应于`f`和`g`的类的实例。这在后台使用了`__init__`函数。

你现在可以查看这两个实例。这在后台使用了`__repr__`函数：

```
Quadratic expression: 5 x ˆ 2 + 2 x + -7
```

```
Quadratic expression: -4 x ˆ 2 + -3 x + 12
```

现在你将创建`h(x) = f(x) + g(x)`。这在后台使用了`__add__`函数：

```
Quadratic expression: 1 x ˆ 2 + -1 x + 5
```

你现在可以遍历这些二次方程并找到根。这在后台使用了`get_roots`函数：

```
[(-1.4, 1.0), (1.3971808598447282, -2.1471808598447284), ()]
```

注意`f`和`g`有实数根，但`h`没有。你可以检查`h`的判别式的值：

```
-19
```

你将从`QuadraticExpression`创建一个新的类，用一个可以处理虚数根的新函数替换`get_roots`函数，并更新`__add__`函数以返回新类的实例。

现在使用这个新类再次定义二次方程：

```
Quadratic expression: 5 x ˆ 2 + 2 x + -7
```

```
Quadratic expression: -4 x ˆ 2 + -3 x + 12
```

你现在可以得到所有二次方程的根：

```
[((-1.4, 0), (1.0, 0)),
 ((1.3971808598447282, 0), (-2.1471808598447284, 0)),
 ((-0.5, 2.179449471770337), (-0.5, -2.179449471770337))]
```

## 13.2 操作指南

### 13.2.1 定义一个类

使用`class`关键字定义一个类：

例如，创建一个表示国家的类：

### 13.2.2 创建类的实例

一旦定义了一个类，使用`()`调用它：

例如：

```
<__main__.Country at 0x7f22a8f76e00>
```

```
<__main__.Country at 0x7f22a8f76e30>
```

`<__main__.Country at 0x7f22a8f76e30>`是指向实例在内存中位置的指针。如果你重新运行代码，该位置将会改变。

### 13.2.3 创建属性

属性是属于类实例的变量。可以使用`.变量名`来创建和访问它们。

例如，以下代码创建了属性`name`和`amount_of_magic`：

你可以访问它们：

```
'Narnia'
```

```
500
```

你可以就地操作它们：

```
600
```

### 13.2.4 创建并调用方法

方法是属于类的函数。使用`def`关键字（define 的缩写）定义一个函数。方法的第一个变量总是调用该方法的特定实例（它是隐式传递的）。

例如，让我们创建一个具有“消耗”魔法能力的国家类：

现在使用它：

```
400
```

### 13.2.5 如何创建和调用魔术方法

某些方法可以在特定情况下被调用：




### 13.2.5 魔法方法

魔法方法是 Python 在特定情况下自动调用的特殊方法。例如：

*   创建实例时。
*   想要显示实例时。

这些方法被称为 dunder 方法，因为它们都位于两个下划线之间：`__`。

在创建实例时调用的方法称为 `__init__`（表示初始化）。

例如：

现在，无需先创建实例再创建属性，你可以通过将变量传递给类本身（类再将其传递给 `__init__` 方法）来同时完成这两件事：

```
'Narnia'
```

```
500
```

返回实例表示形式的方法是 `__repr__`。例如：

```
Narnia with 500 magic.
```

还有许多其他魔法方法，例如本章教程中使用的 `__add__` 方法。

### 13.2.6 使用继承

继承是一种允许你基于一个类创建另一个类的工具。这是通过将旧类传递给新类来实现的。

例如，创建一个 `MuggleCountry` 类，它重写了 `__init__` 方法，但保留了 第 13.2.5 节 中编写的 `Country` 类的 `__repr__` 方法：

这替换了 `__init__` 方法，但 `__repr__` 方法保持不变：

```
Wales with 0 magic.
```

## 13.3 练习

1.  使用 第 13.1 节 中创建的类来求以下二次方程的根：

    1.  *f*(*x*) = −4*x*² + *x* + 6

    2.  *g*(*x*) = 3*x*² − 6

    3.  *h*(*x*) = *f*(*x*) + *g*(*x*)

2.  为 a 编写一个类，并用它来求以下表达式的根：

    1.  *f*(*x*) = 2*x* + 6

    2.  *g*(*x*) = 3*x* − 6

    3.  *h*(*x*) = *f*(*x*) + *g*(*x*)

3.  如果雨滴随机落在边长为 2*r* 的正方形上，雨滴落在半径为 *r* 的内切圆内的概率由下式给出：

    $$\begin{array}{l} \begin{array}{l} {P = \frac{\text{Area of circle}}{\text{Area of square~}} = \frac{\pi r^{2}}{4r^{2}} = \frac{\pi}{4}} \end{array} \end{array}$$

    因此，如果你能近似 *P*，那么你就可以用 4*P* 来近似 *π*。在本题中，你将编写代码使用 random 库来近似 *P*。

    首先创建以下类：

    注意，上述代码使用了以下以 (0, 0) 为中心、半径为 *r* 的圆的方程：

    $$\begin{array}{l} \begin{array}{l} {x^{2} + y^{2} \leq r^{2}} \end{array} \end{array}$$

    要近似 *P*，请创建 *N* = 1000 个 `Drops` 实例，并计算其中在圆内的数量。用此来近似 *π*。

4.  与第 3 题类似，近似积分 ∫[0]¹1 − *x*² *d**x*。回想一下，积分对应于曲线下的面积。

## 13.4 更多信息

### 13.4.1 双下划线如何发音？

在 `__init__` 或 `__repr__` 等魔法方法中使用的双下划线发音为 “dunder”。

### 13.4.2 self 变量是做什么的？

在方法中，第一个变量用于引用给定类的实例。按照惯例，使用 `self`。

例如，考虑这个类：

如果你现在创建两只狗：

两只狗都没有玩具：

```
[]
```

```
[]
```

现在，当你想给 `riggins` 一个玩具时，你需要指定要更新这两个空列表中的哪一个：

```
['ball']
```

然而，`auraya` 仍然没有玩具：

```
[]
```

当运行 `riggins.give_toy("ball")` 时，内部的 `give_toy` 方法将 `self` 视为 `riggins`，因此 `self.toys.append(toy)` 这一行实际上运行为 `riggins.toys.append(toy)`。

变量名 `self` 是一个约定，而不是功能要求。如果你修改它（例如，使用 第 13.2.6 节 中解释的继承）：

那么你会得到相同的结果：

```
[]
```

```
['ball']
```

实际上，`the_dog_in_question.toys.append(toy)` 这一行运行为 `riggins.toys.append(toy)`。

然而，你应该使用 `self`，因为这是惯例，并且有助于提高代码的可读性。

### 13.4.3 为什么类使用 CamelCase 而函数使用 snake_case？

这是由 Python 约定指定的，该约定称为 PEP8 [12]。

这些约定很重要，因为它们有助于提高代码的可读性。

### 13.4.4 方法和函数有什么区别？

方法是在类上定义的函数，并且总是接受一个参数，该参数是从中调用方法的特定实例。

# 第 14 章 使用命令行和编辑器

DOI: [10.1201/9781003451860-14](https://doi.org/10.1201/9781003451860-14)

在本书的第一部分，你使用了 Jupyter notebooks 作为 Python 的接口。这有许多优点，其中最强的是能够在同一文档中包含代码和文本。从本书的这一部分开始，你将探索使用 Python 的另一种方法，即使用代码编辑器和命令行工具作为与操作系统直接交互的接口。

## 14.1 教程

你将在此考虑一个你在 第 3 章 中已经解决过的问题，但使用与 Jupyter 不同的接口来完成。代码本身将是相同的。运行方式会有所不同。

将 $\frac{1}{\sqrt{2} + 1}$ 的分母有理化。

打开一个命令行工具：

1.  在 **Windows** 上，搜索 Anaconda Prompt（安装 Anaconda 后应该可用）。参见 第 2 章。

2.  在 **OS X** 上，搜索终端。参见 第 2 章。

无论你使用的是 Windows 还是 MacOS 操作系统，你需要输入的命令都会有所不同。首先，列出你当前所在的目录：

在 Windows 上：

在 MacOS 上：

这类似于使用文件资源管理器查看给定目录中的内容。类似于你在文件资源管理器中双击目录的方式，你可以在命令行中导航到一个目录。

为此，你在两个操作系统上使用相同的命令 `cd`。

你将使用它来导航到你的 `pfm` 目录。例如，如果像 第 3 章 中那样，`pfm` 目录放在桌面目录上，你将运行以下命令：

你现在将创建一个新目录：

在此目录内，你将运行与之前相同的命令来查看内容：

在 Windows 上：

在 MacOS 上：

如果你遵循了 第 2 章 中描述的步骤，你将看到类似于 图 14.1 或 图 14.2 的内容。

![一张显示 Anaconda Prompt 的截图，其中包含使用 mkdir 命令创建目录后 dir 命令的输出。](img/fig14_1.jpg)

图 14.1 Windows 上 `dir` 的输出。

![一张显示终端的截图，其中包含使用 mkdir 命令创建目录后 ls 命令的输出。](img/fig14_2.jpg)

图 14.2 MacOS 上 `ls` 的输出。

在继续使用此目录之前，你将安装一个强大的代码编辑器。

1.  导航到 [`code.visualstudio.com`](https://code.visualstudio.com)。

2.  下载安装程序，确保它是适合你操作系统（Windows、MacOS 或 Linux）的正确版本。

3.  运行安装程序。

这个代码编辑器将为你提供一种编写 Python 代码的不同方式。

打开 VS code 并创建一个新文件。

在其中编写以下内容（对应于我们问题的解决方案）：

这在 图 14.3 中显示。

![一张显示 VS code 编辑器的截图，其中包含一个基本的 python 脚本。](img/fig14_3.jpg)

图 14.3 VS code 中的代码。

现在将其保存为 `algebra.py`，放在之前创建的 `scripts` 目录中，如 图 14.4 所示。

![一张显示计算机上文件树的截图，其中包含在 VS code 中保存当前文件的提示。](img/fig14_4.jpg)

图 14.4 在 VScode 中保存文件。




VScode 现在能够识别 Python 语言并添加语法高亮。它还会建议一个专门用于 Python 语言的插件，如 图 14.5 所示。关于插件的更多信息，请参阅 第 14.2.6 节。

![一张截图，显示了 VS code 中的 algebra.py 文件，代码带有语法高亮。屏幕右下角还显示了一个针对 python 文件的 VS code 插件建议。](img/fig14_5.jpg)

图 14.5 语法高亮和插件建议。

到目前为止，你所做的只是编写代码。现在你需要告诉 Python 运行它。为此，你将使用命令行，并在两种操作系统上运行相同的命令：

现在确认 `algebra.py` 文件在该目录中：

在 Windows 上：

在 MacOS 上：

现在运行该脚本中的 Python 代码：

其输出如 图 14.6 所示。

![一张 MacOS 中终端窗口的截图。显示了运行命令 `python algebra.py` 及其脚本输出。](img/fig14_6.jpg)

图 14.6 运行脚本的输出。

## 14.2 操作指南

### 14.2.1 使用命令行导航目录

在命令行中，`cd` 命令（“change directory”的缩写）可用于进入指定目录。

例如，要切换到名为 `pfm` 的目录：

要返回上一级目录，请使用 `..`：

### 14.2.2 使用命令行创建新目录

在命令行中，`mkdir` 命令（“make directory”的缩写）可用于创建新目录。

例如，要创建一个名为 `scripts` 的目录：

### 14.2.3 在命令行中查看目录内容

在命令行中，你可以查看当前目录的内容：

*   在 Windows 上使用 `dir`

*   在 OS X 上使用 `ls`

### 14.2.4 运行文件中的 Python 代码

要在命令行中运行文件中的代码，请输入 `python` 后跟文件名。

例如，要运行名为 `main.py` 的文件中的代码：

### 14.2.5 不使用文件或 Jupyter 运行 Python 代码

在命令行中，如果输入 `python` 而不传递文件名，这将创建一个提示符，你可以在其中直接编写 Python 代码。

执行此操作时，你会看到一个带有 `>>>` 的提示符出现，你可以直接在其中输入 python 代码并按回车键：

```
>>> 2 + 2
4
```

这个 Python 接口功能相当有限，应仅用于快速访问 Python 以运行简单命令。

### 14.2.6 安装 VScode 插件

VScode 是一个强大的编辑器，拥有许多针对不同语言和功能的插件。

要安装特定插件，请在菜单栏中点击 `Code > Preferences > Extensions`。

从那里你可以搜索特定插件，并通过点击安装按钮进行安装。

## 14.3 练习

1.  使用 REPL（读取-求值-打印-循环）进行以下计算：

    1.  3 + 8

    2.  3/7

    3.  456/21

    4.  $\frac{4^{3} + 2}{2 \times 5} - 5^{\frac{1}{2}}$

2.  为 VScode 安装 Python 插件。

3.  使用命令行和在 VScode 中编写的 python 脚本来解决以下问题：

    1.  求以下方程的解：*x*² − 3*x* + 2 = 1。

    2.  对以下函数求导：*f*(*x*) = cos (*x*)/4

    3.  求矩阵 $A = \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$ 的行列式。

    4.  计算从“ABCD”中选取 2 个字母（顺序无关）的方法数。

    5.  模拟从一个装有 3 个红色筹码、5 个蓝色筹码和 1 个黄色筹码的袋子中取出一个红色筹码的概率。

    6.  获取由以下递推关系定义的序列的前五项：

        $$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{0} = 0,} \\ {a_{1} = 2,} \\ {a_{n} = 3a_{n - 1} + a_{n - 2},n \geq 2} \end{array} \right. \end{array} \end{array}$$

4.  在 VScode 中安装 Markdown all in one 插件，然后：

    1.  创建一个新文件 `main.md`。

    2.  在其中编写一些基本的 markdown。

    3.  使用该插件预览渲染后的 markdown。

## 14.4 更多信息

### 14.4.1 为什么在编辑器中需要使用 print 函数？

使用 Jupyter notebook 时，单元格的最后一行对应于该单元格的输出并会自动显示。当通过 Python 解释器直接运行在编辑器中编写的代码时，代码没有输出的地方。因此，你需要明确告诉它显示代码，这就是 `print` 语句的作用。

### 14.4.2 我可以使用 Python 插件从编辑器内部运行我的代码吗？

使用 Python 插件时，会出现一些按钮，让你无需使用命令行即可运行代码。在使用这些按钮之前，最好先熟悉使用命令行工具，以充分理解底层过程。此外，在调试时，有时用户界面可能会出错。

### 14.4.3 我可以在 VScode 中打开 Jupyter notebook 吗？

使用 Python 插件时，实际上可以在 VScode 内部使用 Jupyter notebook。这些 notebook 看起来不会完全一样，但具有相同的功能，如 图 14.7 所示。

![一张在 VS Code 编辑器中打开的 jupyter notebook 的截图。](img/fig14_7.jpg)

图 14.7 VScode 中的 notebook。

### 14.4.4 集成开发环境和编辑器有什么区别？

**I**ntegrated **D**evelopment **E**nvironment（集成开发环境）或 IDE 是另一种用于编写代码的工具。Python 的一个流行 IDE 是 PyCharm。通常，IDE 是为特定语言设计的强大工具，而编辑器则应该是轻量级的，并设计为可灵活用于多种语言。

尝试使用 IDE 和/或编辑器，找到你偏好的工具，但在本书中我们将使用 VSCode。

### 14.4.5 我可以使用 \( 和 \) 代替 $ 作为 LaTeX 的分隔符吗？

使用 Jupyter notebook（参见 第 2.5.7 节）或 VScode 的 markdown 预览功能时，必须使用单个 `$` 和 `$$` 作为数学公式的分隔符。

# 第 15 章 模块化

DOI: [10.1201/9781003451860-15](https://doi.org/10.1201/9781003451860-15)

这是三章中的第一章，旨在从编写能工作的代码转向编写软件。在本章中，你将考虑如何以结构化的方式编写代码。

在本章中，你将涵盖：

*   从 python 文件导入代码。

*   将代码分解为模块化组件。

## 15.1 教程

你将在此考虑一个特定类型的一般性问题。你不会过多关注代码本身的编写。相反，本章将重点放在如何将代码编写成软件，使其不仅能解决特定问题，还能用于解决同类型的其他问题。

考虑棋盘游戏“蛇梯棋”的一个链模型：

1.  获胜所需的最少回合数是多少？

2.  平均回合数是多少？

为了解决这个问题，你将利用 Python 库 `numpy` 进行高效的数值计算。

你所考虑的问题实际上是概率论中一个称为“链”的数学对象的应用，此处不作详述；然而，相关的概念是，在 *k* 个回合后位于第 100 格的概率可以写成：

$$(\pi P^{k})_{100}$$

其中

$$\pi = (\underset{100}{\underbrace{1,0,\ldots,0}})$$

且 *P* ∈ ℝ^(100 × 100)；*P*[*i**j*] 表示在第 *i* 格并掷骰子后到达第 *j* 格的概率。

各格之间存在蛇和梯子，如 表 15.1 所示。

表 15.1 蛇与梯子



| 蛇或梯子 | 起点 | 终点 |
| --- | --- | --- |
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

矩阵`P`将如下所示：

$$\begin{array}{l} {P = \begin{pmatrix} 0 & {1/6} & {1/6} & 0 & {1/6} & {1/6} & {1/6} & 0 & 0 & \ldots & 0 \\ 0 & 0 & {1/6} & 0 & {1/6} & {1/6} & {1/6} & {1/6} & 0 & \ldots & 0 \\ \vdots & 0 & 0 & 0 & \ddots & \ddots & \ddots & \ddots & \ddots & \ddots & \vdots \\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 \end{pmatrix}} \end{array}$$

注意，由于第 3 格的梯子：`P[14] = 0` 且 `P[1, 20] = 1/6`。`P`的第一行/列对应于不在棋盘上的状态。

包含此矩阵`P`的 CSV 文件可以在 [`zenodo.org/record/4236275`](https://zenodo.org/record/4236275) 找到。

为了能够回答第一个问题，你将编写一个函数来计算任意`π`、`k`和`P`的`πP^(k)`：

对于第二个问题，你将利用一个理论结果，即如果`P`具有以下形式：

$$\begin{array}{l} \begin{array}{l} {P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix}} \end{array} \end{array}$$

在这种情况下，**基本矩阵**定义为：

$$\begin{array}{l} \begin{array}{l} {N = (I - Q)^{- 1}} \end{array} \end{array}$$

吸收链的基本矩阵有许多潜在应用。其中之一是计算链被吸收的预期步数，由下式给出：

$$\begin{array}{l} \begin{array}{l} {t = N1} \end{array} \end{array}$$

其中`1`是全 1 列向量。

为了能够编写代码，你将编写一个函数来计算`t`，但这需要从`P`中“提取”`Q`：

你实际上将模块化这个函数。它做三件事：

*   从`P`中提取矩阵`Q`；

*   计算`N`；

*   计算`t`。

所有这些任务本身都可能有用，因此你将把该函数分解为三个独立的函数：

这现在允许你以更简单的方式重新定义`compute_t`：

你将把这三个函数（以及必要的`import numpy as np`语句）放入一个`absorption.py`文件中，如 图 15.1 所示。

![显示 VSCode 中 absorption.py 文件的截图。](img/fig15_1.jpg)

图 15.1 Python 文件中的三个模块化函数。

你现在将使用到目前为止所做的一切：

*   下载并解压 [`zenodo.org/record/4236275`](https://zenodo.org/record/4236275) 提供的数据。将`main.csv`文件放入`snakes_and_ladders`目录。

*   在`snakes_and_ladders`目录中打开一个 Jupyter notebook，并将其命名为`main.ipynb`。

这应该看起来像以下内容：

```
 snakes_and_ladders/
|__ absorption.py
|__ main.csv
|__ main.ipynb
```

你现在可以在 notebook 中使用所有编写的代码，首先你可以像导入任何其他 Python 库一样导入`absorption.py`中的函数：

你还将导入`numpy`并使用它来读取数据文件：

现在计算最短回合数：

有可能在六回合内到达最后一格。

现在计算游戏的平均长度：

```
 43.49196169497175
```

## 15.2 如何

### 15.2.1 从 Python 文件导入代码

给定目录中的`<file.py>`文件，同一目录中的任何其他 Python 进程都可以像导入普通库一样导入该文件。

此时，可以通过将`<file.py>`作为库来引用，使用任何 Python 对象（函数、类、变量）：

### 15.2.2 将代码分解为模块化组件

模块化代码的目标是识别可以与代码其余部分分离的特定组件。在实践中，这意味着编写多个函数，这些函数按顺序使用正确的输入和输出来实现整体目标。

通常，这允许你编写更全面的文档字符串来解释实现过程的特定部分。例如，考虑在应用小费后支付共享账单的问题，以下函数将执行此操作：

你可以检查这是否有效：

```
 20.0
```

上述内容的一个改进是：

然后使用上述内容，你将能够明确写出每个步骤，这确保了正在做的事情清晰明了：

```
 20.0
```

## 15.3 练习

1.  使用 第 15.1 节 中编写的代码，从链的第一个状态获得以下转移矩阵的平均吸收时间：

    1.  $P = \begin{pmatrix} {1/2} & {1/2} \\ 0 & 1 \end{pmatrix}$

    2.  $P = \begin{pmatrix} {1/2} & {1/4} & {1/4} \\ {1/3} & {1/3} & {1/3} \\ 0 & 0 & 1 \end{pmatrix}$

    3.  $P = \begin{pmatrix} 1 & 0 \\ {1/2} & {1/2} \end{pmatrix}$

    4.  $P = \begin{pmatrix} {1/2} & {1/4} & {1/4} \\ {1/3} & {1/3} & {1/3} \\ {1/5} & 0 & {4/5} \end{pmatrix}$

2.  通过创建一个`flip_coin`函数来模块化以下代码，该函数接受一个`probability_of_selecting_heads`变量。

3.  通过编写两个进一步的函数来模块化以下代码：

    *   `get_potential_divisors`：一个函数，用于返回给定`N`的 2 到$\sqrt{N}$之间的整数。

    *   `is_divisor`：一个函数，用于检查`n`是否整除`N`（“`n`整除`N`”），给定`n, N`。

    通过与使用`sympy.isprime`的结果进行比较来确认你的工作。

4.  编写一个`stats.py`文件，其中包含两个函数来实现均值和总体方差的计算。

    注意，均值定义为：

    $$\begin{array}{l} \begin{array}{l} {\overline{x}\frac{\sum\limits_{i = 1}^{N}x_{i}}{N}} \end{array} \end{array}$$

    总体方差定义为：

    $$\begin{array}{l} \begin{array}{l} {\sigma^{2} = \frac{\sum\limits_{i = 1}^{N}(x_{i} - \overline{x})^{2}}{N}} \end{array} \end{array}$$

    使用你的函数计算以下数字集合的均值和总体方差：

    1.  `S[1] = (1, 2, 3, 4, 4, 4, 4, 4)`

    2.  `S[1] = (1)`

    3.  `S[1] = (1, 1, 1, 2, 3, 4, 4, 4, 4, 4)`

    将你的结果与使用`statistics.mean`和`statistics.pvariance`的结果进行比较。

## 15.4 更多信息

### 15.4.1 为什么要模块化？

编写代码的最佳实践是将代码分解为模块化部分。以下是 [3] 中描述的一个指导原则：

> “代码应该是显而易见的。当有人需要进行更改时，他们应该能够轻松找到要更改的代码，并快速进行更改，而不会引入任何错误。”

虽然这个指导原则是模糊的，并且与编写干净代码和重构相关的所有概念都无法在本书中涵盖，但一个具体的原则是 [4] 中提到的：

> “函数应该只做一件事。它们应该做好它。它们应该只做这件事。”

在一些关于代码架构的文本中，你会看到关于给定函数中应该有多少行代码的任意规则。拥有 10 行或更多行代码的函数可能表明它可以被模块化。**然而**，不建议严格遵循此类规则。有时它们可能增加的复杂性比它们移除的更多。让你的代码清晰，并确保你的函数只做一件事，并且做好它。

### 15.4.2 为什么会出现导入错误？

最可能的解释是你正在导入的文件不在同一目录中，或者你没有使用正确的名称导入该文件。

例如，如果你的代码在`library`目录中，但你的 notebook 在**不同**的目录中，那么你将得到如下所示的错误：



```
# 第 16 章 文档

DOI: [10.1201/9781003451860-16](https://doi.org/10.1201/9781003451860-16)

这是三章中的第二章，旨在从编写能运行的代码过渡到编写软件。在本章中，你将学习如何为你的代码编写文档。

## 16.1 教程

在本教程中，你将为在第 15.1 节中编写的代码编写文档。

首先，在 VScode 中创建一个名为`README.md`的新文件。

从写下你的库的标题和一句简短的描述开始。

### 16.1.1 编写教程

然后你将编写你的第一个部分，即一个**教程**。

这个**教程**部分允许代码的新手了解其预期的使用方式。

### 16.1.2 编写操作指南

在下一节中，你将编写一系列**操作**指南，这针对的是那些可能已经完成了教程并想直接了解如何执行特定任务的人。

在你目前写的内容正下方写上：

这个**操作**部分是一组高效的指令集合，用于执行软件支持的特定任务。

### 16.1.3 编写解释部分

在下一节中，你将编写**解释**部分，旨在提供更深入的理解，不一定直接与代码相关。

这个**解释**部分提供了关于代码如何工作的背景阅读材料。

### 16.1.4 编写参考部分

在下一节中，你将编写**参考**部分，旨在成为参考材料的简洁集合。

图 16.1 展示了 VScode 中 Markdown 文件的开头及其预览。请注意，Markdown all in one 插件确保了数学公式能够渲染，有关安装插件的信息，请参阅第 14.2.6 节。

![一张截图，展示了 VS code 中 absorption 库的文档文件。](img/fig16_1.jpg)

图 16.1 VScode 中的`README.md`文件及其渲染预览（使用 Markdown all in one 插件）。

## 16.2 操作指南

### 16.2.1 编写文档

遵循 Diátaxis 框架[9]编写文档。

这涉及根据读者的不同目标，将你的文档分为四个不同的部分。

*   教程：用于学习。

*   操作指南：用于实现特定目标。

*   解释：用于理解。

*   参考：用于查找信息。

#### 16.2.1.1 编写教程

教程应包含带有预期行为的分步说明。这不应侧重于任何更深层次的解释。

一个类比是教一个年幼的蹒跚学步的孩子搭建玩具火车轨道。他们不需要知道火车如何通过轨道的物理原理。他们只需要看到如何铺设轨道部件。

#### 16.2.1.2 如何编写操作指南

操作指南应提供关于如何解决特定问题的快速且切中要点的描述。

一个类比是食谱。食谱不一定解释如何切洋葱和/或为什么你要切洋葱。它会告诉你如何切洋葱作为烹饪特定餐点的一个步骤。

#### 16.2.1.3 如何编写解释部分

解释部分应提供对代码背后概念的更深入理解。

另一个与食谱相关的类比是一本关于味觉化学以及为什么切碎的洋葱能为餐点增添特定风味的书。

#### 16.2.1.4 如何编写参考部分

参考部分应提供特定工具、命令以及背景阅读材料的概述。

### 16.2.2 编写 Markdown

#### 16.2.2.1 如何在 Markdown 中包含章节标题

要在 Markdown 中包含章节标题，请使用`#`。`#`的数量对应于章节标题的级别。

例如：

#### 16.2.2.2 在 Markdown 中包含代码

要在 Markdown 中包含代码，请使用三个反引号，后跟语言名称：

例如：

也可以使用缩进块在 Markdown 中包含代码：

例如：

#### 16.2.2.3 如何在 Markdown 中包含超链接

要在 Markdown 中包含超链接，请使用`[]()`语法：

例如：

#### 16.2.2.4 如何在 Markdown 中包含图片

要在 Markdown 中包含图片，请使用`![]()`：

例如：

## 16.3 练习

为在第 15 章练习中编写的`statistics.py`文件编写文档。

## 16.4 补充信息

### 16.4.1 什么是文档？

文档可以有许多不同的解释。[5]中给出了一个很好的定义。

> “将有价值的知识传递给现在以及未来其他人的过程。”

文档有两种类型：

*   **内部文档**，包括文档字符串和良好的变量名选择等。

*   **外部文档**，包括`README.md`和其他独立文档等。

一个软件项目要有良好的文档，它**同时**需要内部和外部文档。

在[5]中，文档有四个属性：

*   可靠：需要准确。

*   低投入：当代码库发生更改时，更新它应只需最少的工作量。

*   协作性：它应该是一个可以促进协作的工具。

*   洞察力：它应提供信息，不仅能使用代码，还能理解为何做出某些设计决策的具体原因。

### 16.4.2 文档中四个独立部分的目的是什么？

正如[9]中所讨论的：

> “教程是手把手带领读者通过一系列步骤完成某种项目的课程。它们是你的项目向初学者展示他们可以用它实现某些目标所必需的。”

> “操作指南带领读者通过解决现实世界问题所需的步骤。”

> “参考指南是对机器及其操作方式的技术描述。”

> “解释或讨论，阐明和说明一个特定主题。它们拓宽了文档对某个主题的覆盖范围。”

在描述一个项目时，这四个主题之间的界限变得模糊是很自然的。因此，将它们明确地分为四个独立的部分，确保读者能够具体地找到他们需要的内容。

### 16.4.3 除了在 README.md 文件中编写文档，还有哪些替代方案？

单个`README.md`文件是开始记录代码的好方法。然而，随着项目的增长，使用一些其他工具可能会有益。一个这样的例子是使用`sphinx`。它使用一种不同的标记语言，称为**restructured text**，有助于构建更复杂的文档，如果需要，还可以与代码本身进行接口。例如，可以将代码文档字符串直接包含在文档中（这是添加到参考部分的好方法）。

# 第 17 章 测试

DOI: [10.1201/9781003451860-17](https://doi.org/10.1201/9781003451860-17)

这是三章中的最后一章，展示了如何从编写能运行的代码过渡到编写软件。在本章中，你将学习如何为你的软件编写自动化测试。
```



## 17.1 教程

在本教程中，你将编写代码来确保你在第 15 章和第 16 章教程中编写的软件的正确性。

`absorption.py`的软件实际上分布在两个独立的文件中：

*   `absorption.py`：源代码。你将使用**单元测试**来检查它。

*   `README.md`：文档。你将使用**文档测试**来检查它。

### 17.1.1 为代码编写测试

回顾在第 15.1 节中编写的`absorption.py`代码，有四个函数需要测试：

*   `get_long_run_state`

*   `extract_Q`

*   `compute_N`

*   `compute_t`

在包含`absorption.py`的目录中，创建一个名为`test_absorption.py`的新 Python 文件。

编写以下函数来测试`absorption.py`中的每个函数：

要运行这些测试，请在命令行运行脚本：

运行测试时，如果一切正确，将没有输出：2 个函数已被调用，断言已**通过**。参见图 17.1。

![Mac OS 终端窗口的截图。显示了运行命令`python test_absorption.py`且没有输出。](img/fig17_1.jpg)

图 17.1 运行测试没有错误。

现在，你可以为`absorption.py`中的 4 个函数中的每一个添加更多测试，并确保它们在最后也被调用。完整的`test_absorption.py`文件应如下所示：

**你可以通过更改部分代码或测试来尝试，并观察测试失败的方式。** 参见图 17.2，其中在`absorption.py`中引入了以下特定错误：`P.diagonal() == 1`是不正确的，应该是`P.diagonal() != 1`。

![Mac OS 终端窗口的截图。显示了运行命令`python test_absorption.py`并报告了 SyntaxError。](img/fig17_2.jpg)

图 17.2 运行测试时源代码中存在错误。

当你向`absorption.py`添加更多功能时，你也会添加测试。

软件由代码和文档组成。到目前为止，你已经测试了代码，现在你将测试文档。

### 17.1.2 测试文档

为了能够检查文档中编写的 Python 代码（参见第 16 章）是否正确，你需要使用特定格式编写代码：

*   `>>>` 表示 Python 代码

*   `...` 表示多行 Python 代码的后续行。

*   不需要任何内容来表示预期输出。

例如，在第 16.1 节中，你已经编写了：

你将修改上述内容为：

要测试文档是否给出了所写的结果，请在命令行运行以下命令：

测试文档时，如果没有错误，将没有输出，如图 17.3 所示。

![Mac OS 终端窗口的截图。显示了运行命令‘python -m doctest https://linkprotect.cudasvc.com/url?a=https%3a%2f%2freadme.md&c=E,1,sG8RDqe2CimtkAjN3p8I4w2nHuvklXvZO13wCCPF8Ct_TiAbaRqQEIoGKwKZVYzEIoEfwupnB4gGLmUlh-8sSc4lU_TueklgDPiOoaTznH_mqRQPaUXk&typo=1’且没有输出。](img/fig17_3.jpg)

图 17.3 运行文档测试没有错误。

与测试代码类似，如果文档中包含错误，运行文档测试时将显示错误。如图 17.4 所示，其中最终输出被更改为包含错误：写的是`-1`而不是`0.94709386`。

![Mac OS 终端窗口的截图。显示了运行命令`python -m doctest README.md`并报告了测试失败。](img/fig17_4.jpg)

图 17.4 运行文档测试时存在错误。

以下是文档的完整修改后的教程：

### 17.1.3 记录测试

最后，记录如何运行测试很重要。**参考**部分是放置此内容的合适位置。将以下内容添加到`README.md`文件中：

## 17.2 如何

### 17.2.1 编写断言语句

断言语句后跟 2 个值：一个布尔值和一个可选的字符串，如果布尔值为`False`，则返回该字符串。

例如，给定一个将变量加一的函数：

你可以断言预期的行为：

请注意，如果你更改函数以包含错误，例如，这里加 2 而不是 1，并运行相同的断言，你会得到一个错误以及指定的字符串。

```
 ---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
Cell In[3], line 8
      2     """
      3     Returns a + 1
      4     """
      5     return a + 2
----> 8 assert add_one(5) == 6, "The function gave the wrong answer."
AssertionError: The function gave the wrong answer.
```

### 17.2.2 为行为随机的代码编写断言语句

当对行为随机的代码进行断言时，请使用第 7.2.9 节中描述的种子。

例如：

要测试这一点，请包含多个带种子的断言：

你还可以检查多次重复后的行为：

你还可以确认给定值的计数是否符合预期：

### 17.2.3 编写测试文件

要编写测试，断言语句应放在与代码分开的函数文件中。

例如，如果`dice.py`文件包含：

那么将编写一个单独的`test_dice.py`文件，内容如下：

要运行测试，然后在命令行输入以下内容：

### 17.2.4 格式化文档测试

在文档中编写代码时，如果使用特定格式编写，那么 Python 可以用来确认代码及其输出是否正确。

*   `>>>` 标记 Python 语句的开始。

*   `...` 用于语句是多行的情况。

*   预期输出写在 Python 语句之后。

例如，如果你要记录在`dice.py`文件中编写的以下代码：

你会写：

### 17.2.5 运行文档测试

给定一个包含文档测试的文件，要运行它们，请在命令行输入以下内容：

例如：

## 17.3 练习

为在第 15 章和第 16 章练习中编写的`statistics.py`文件编写测试。

运行测试。

## 17.4 补充信息

### 17.4.1 为什么测试要写成函数？

在第 17.1 节中，你使用函数内的断言语句编写了所有测试。**从技术上讲**，这不是必需的，因为你可以编写一个脚本，将所有断言语句一个接一个地放在一起。

不建议这样做：通过使用函数，你直接有一个地方来记录测试（在文档字符串中），并且测试本身是模块化的。此外，这实际上是在使用更高效的运行测试方法时编写测试的方式，如第 17.4.2 节所述。

### 17.4.2 是否有更有效的方法来运行测试？

将测试编写为脚本并直接运行有一个直接的问题：一旦第一个断言语句失败，其余的就不会运行。

有一个名为`pytest`的 Python 库用于运行测试[7]。

### 17.4.3 应该测试什么？

对此的简短回答是，所有软件都应该测试，软件由文档和代码组成。

请注意，通常仅以一种方式测试一个函数是不够的。例如，考虑一个根据某些输入的奇偶性执行两个不同操作的函数：

在这种情况下，你需要编写至少三个测试来检查这三种行为。在实践中，可能有一些功能没有被测试，但这应该被清楚和明确地说明。应该编写解释缺乏测试的文档。

### 17.4.4 为什么需要文档测试？



文档测试的目的是确保文档中编写的代码是正确的。

重要的是不要使用文档测试来测试代码的功能：这可能会使文档变得不清晰。

### 17.4.5 什么是测试驱动开发？

测试驱动开发是在编写代码之前先编写测试的开发过程。虽然这看起来有违直觉，但它实际上是编写健壮代码的一种高效方法。

在实践中，该过程如下：

1.  为某个新功能编写测试。

2.  运行测试以确认其失败（因为功能尚未编写）。

3.  编写该功能。

4.  运行测试。

5.  修改测试和/或功能。

步骤 4 和 5 可能会重复多次。

关于测试驱动开发的一个很好的概述见[8]。

### 17.4.6 模块化、文档和测试之间有何关联？

在第 15 章、第 16 章和第 17 章中，讨论了三个从编写可工作的代码到编写可靠软件的概念：

*   模块化。

*   文档。

*   测试。

实际上，**这三者**密切相关，并且是优秀软件的基础。图 17.5 展示了这一点。

![一张展示模块化、文档和测试之间关系的图表。模块化提高了文档的准确性，并使测试成为可能且更有意义。文档有助于识别模块化的组成部分，阐明目的，并指明测试的预期结果。测试确认文档，并检查模块的整体和单独情况。](img/fig17_5.jpg)

图 17.5 模块化、文档和测试之间的关系。

# IV 关于本书

# 第 18 章 本书的编写方式

DOI: [10.1201/9781003451860-18](https://doi.org/10.1201/9781003451860-18)

本章包含一些关于本书本身的具体信息。

本书使用 Jupyterbook [2]编写。

源文件以 mys 格式编写，这是一种用于 Jupyter 笔记本的纯文本格式。

这确保了：

*   笔记本可以有效地进行版本控制。

*   代码的输出是实际的计算结果。

本书中进行的计算使用的是 Python 3.10.14 版本。

使用的库版本为：

*   jupyter 版本 1.0.0。

*   matching 版本 1.4.3。

*   matplotlib 版本 3.9.0。

*   numpy 版本 1.26.4。

*   scipy 版本 1.13.0。

*   sympy 版本 1.12。

# 参考文献

1.  [[1]](#preface1.xhtml_brefbib1) José Carlos Bautista. Mathematics and Python Programming. [Lulu.com](http://Lulu.com), 2014.

2.  [[2]](#chapter18.xhtml_b18refbib2) Executable Books Community. Jupyter book, February 2021.

3.  [[3]](#chapter15.xhtml_b15refbib3) Martin Fowler. Refactoring: improving the design of existing code. Addison-Wesley Professional, 2018.

4.  [[4]](#chapter5.xhtml_b5refbib4) Robert C Martin. Clean code: a handbook of agile software craftsmanship. Pearson Education, 2009.

5.  [[5]](#chapter16.xhtml_b16refbib5) Cyrille Martraire. Living documentation: continuous knowledge sharing by design. Addison-Wesley, Boston, 2019.

6.  [[6]](#preface1.xhtml_brefbib6) Sam Morley. Applying Math with Python: Over 70 practical recipes for solving real-world computational math problems. Packt Publishing Ltd, 2022.

7.  [[7]](#chapter17.xhtml_b17refbib7) Bruno Oliveira. pytest Quick Start Guide: Write better Python code with simple and maintainable tests. Packt Publishing Ltd, 2018.

8.  [[8]](#chapter17.xhtml_b17refbib8) Harry Percival. Test-driven development with Python: obey the testing goat: using Django, Selenium, and JavaScript. "O‘Reilly Media, Inc.", 2014.

9.  [[9]](#chapter16.xhtml_b16refbib9) Daniele Procida. Diátaxis documentation framework.

10.  [[10]](#preface1.xhtml_brefbib10) Amit Saha. Doing Math with Python: Use Programming to Explore Algebra, Statistics, Calculus, and More! No Starch Press, 2015.

11.  [[11]](#chapter12.xhtml_b12refbib11) Steve Selvin. Monty hall problem. American Statistician, 29(3):134–134, 1975.

12.  [[12]](#chapter13.xhtml_b13refbib12) Guido van Rossum, Barry Warsaw, and Nick Coghlan. Style guide for Python code. PEP 8, 2001.

# 索引

*   Airy 函数, 140, 141

*   贝叶斯定理, 87

*   双变量, 110, 118

*   集中趋势, 110, 118

*   配方法, 27, 29

*   行列式, 56, 57, 59, 60, 63

*   Diataxis, 214

*   微分, 45, 46, 53

*   判别式, 29, 178

*   斐波那契, 105

*   积分, 45, 49

*   逆矩阵, 56, 57, 60, 62, 63

*   极限, 45, 49, 52, 54

*   最佳拟合线, 110, 117, 118, 129

*   线性表达式, 187

*   马尔可夫, 201, 203, 210

*   自然对数, 116

*   正态分布, 110

*   素数, 145–147, 157

*   二次方程, 27, 29, 37–39, 176

*   随机数, 80

*   随机样本, 80, 110

*   递归, 102

*   离散度, 110, 118

*   斯托克斯方程, 139
