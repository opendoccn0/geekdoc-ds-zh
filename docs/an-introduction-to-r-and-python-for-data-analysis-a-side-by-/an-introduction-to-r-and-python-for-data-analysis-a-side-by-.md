

# R与Python数据分析入门

并行学习法

泰勒·R·布朗

*《R与Python数据分析入门》*旨在帮助学生同时学习R和Python编程。由于R和Python的使用方式相似，同时学习两者既实用又高效，有助于师生在节省时间的同时，巩固两种系统的共同概念与差异。这种并行学习对学生极为有益，能帮助他们掌握两种语言，并在学业结束后发展实用技能。本书假定读者没有计算机经验，适用于不同背景的学生。本书的并行排版有助于研究生新生快速掌握R和Python的基础知识，练习部分则帮助他们自学课程结束时所需的技能——因为如今雇主要求求职者同时具备R和Python的能力。教师和讲师也会发现本书在教学中很有用，它提供了一本独特的著作，确保学生在两种计算机语言方面都得到良好训练。所有练习数据可在此处找到：[https://github.com/tbrown122387/r_and_python_book/tree/master/data](https://github.com/tbrown122387/r_and_python_book/tree/master/data)。

主要特点：
- 以“并行”方式教授R和Python
- 示例专为有志于数据科学和统计学的学生量身定制，而非软件工程师
- 面向研究生新生设计
- 不假定任何数学基础

泰勒-弗朗西斯出版社
泰勒-弗朗西斯集团
http://taylorandfrancis.com

# R与Python数据分析入门

并行学习法

泰勒·R·布朗

CRC出版社
泰勒-弗朗西斯集团
博卡拉顿 伦敦 纽约

CRC出版社是
泰勒-弗朗西斯集团旗下品牌，一家Informa公司
查普曼与霍尔图书

封面设计图片：© 泰勒·R·布朗

MATLAB®是The MathWorks, Inc.的商标，经许可使用。The MathWorks不保证本书文本或练习的准确性。本书对MATLAB®软件或相关产品的使用或讨论不构成The MathWorks对特定教学方法或MATLAB®软件特定使用的认可或赞助。

第一版于2023年出版
由CRC出版社
地址：6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

以及CRC出版社
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC出版社是Taylor & Francis Group, LLC旗下品牌*

© 2023 泰勒·R·布朗

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尽力追溯本出版物中所有复制材料的版权持有者，如果未获得以本形式出版的许可，特此向版权持有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在任何未来版本中更正。

除美国版权法允许的情况外，本书任何部分不得以任何形式（包括影印、缩微拍摄和录音）或任何电子、机械或其他方式（无论是目前已知的还是未来发明的）进行转载、复制、传播或利用，也不得用于任何信息存储或检索系统，除非获得出版商的书面许可。

如需获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于CCC未提供的作品，请联系[mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*商标声明：*产品或公司名称可能是商标或注册商标，仅用于识别和说明，无意侵权。

ISBN: 978-1-032-20325-6 (精装)
ISBN: 978-1-032-20338-6 (平装)
ISBN: 978-1-003-26324-1 (电子书)

DOI: [10.1201/9781003263241](https://doi.org/10.1201/9781003263241)

由KnowledgeWorks Global Ltd.使用Latin Modern字体排版

*出版商注：*本书由作者提供的可直接印刷副本编制而成。

访问配套网站：[https://github.com/tbrown122387/r_and_python_book/tree/master/data](https://github.com/tbrown122387/r_and_python_book/tree/master/data)

献给克莱尔

# 泰勒-弗朗西斯

泰勒-弗朗西斯集团

http://taylorandfrancis.com

# 目录

图表列表

### 3.8.1 浅拷贝与深拷贝

浅拷贝与深拷贝

## 7 分类数据

## 7.1 R中的因子

### 11.3.1 R 问题

R 问题

目录

xi

## 14.3.1 Python 问题

# 泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

## 图表列表

- 1.1 RStudio.

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 欢迎

# 使用本教材进行课程教学

您会注意到，一些练习题异常具体。例如，它们会要求学生以特定形式将答案赋值给一个名称非常具体的变量。这是因为它们在编写时就考虑到了自动评分。

本教材中的所有练习都经过了弗吉尼亚大学2021年秋季STAT 5430班级的慷慨“实战检验”。

# 许可证

本教材采用知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议授权。用于生成文本的代码采用知识共享零 1.0 通用许可协议授权。

# 前言

# 关于本书

本书旨在用于向统计学或数据科学系的研究生同时教授R和Python的计算课程。本书面向的学生不一定具备任何先前的编程经验。

- 如果您使用R和Python进行数据分析，它们在很多方面以非常相似的方式完成许多相同的事情，因此，无论是a.) 先教一种语言再教另一种，还是b.) 选择其中一种而放弃另一种，都不总是合理的。并列教学的方法有助于教授/学习更多内容、节省时间，并强化共同概念和关键区别。
- 本教材并未详细描述统计建模技术，但许多练习会要求学生实现它们。这些练习不会假设学生具备数学知识。目标是测试编程能力，而一个额外的好处是，这些工作可能在他们未来的职业生涯中派上用场。
- 本书是为有志于成为数据科学家的人编写的，而不一定是有志于成为软件开发人员的人。为什么我要做出这种区分？例如，在讨论不同类型时，我不会深入探讨数据结构。相反，我讨论的是不同类型在哪些应用示例中最为有用。
- 一般来说，章节应按顺序阅读，但偶尔跳过一些内容可能会有益。后面的章节可能会假设您对前面的章节有一定了解。此外，在一章的各节中，有时关于某个主题（例如Python）的讨论可能会紧随关于同一主题（R）的讨论之后。在这种情况下，后面的章节通常会假设您已经先阅读了前面的章节。

# 约定

有时R和Python代码看起来非常相似，甚至完全相同。这就是为什么我通常将R和Python代码分成不同的部分。然而，有时我并不这样做，因此，每当需要防止混淆时，我会在注释中提醒您正在使用哪种语言（关于注释的更多信息见1.2节）。

```
# in python
print('hello world')
## hello world
```

```
# in R
print('hello world')
## [1] "hello world"
```

# 安装所需软件

首先，您必须同时安装R和Python。安装过程取决于您使用的机器类型（例如，您的机器运行的操作系统类型、处理器是32位还是64位等）。

下面，我建议使用RStudio运行R，使用Anaconda运行Python，并提供了一些有用的链接。我建议分别下载这两个软件包；但是，我应该指出，下面的建议并非唯一的安装方法。例如：
- 可以在不下载RStudio或Anaconda的情况下运行R和Python，
- 可以将RStudio与Anaconda一起安装，
- 可以在RStudio中运行Python，
- 可以在由Anaconda管理的RStudio中运行Python，等等，
- 选项和流程很可能随时间而改变。

如果愿意，讲师可以选择替代策略。如果他们这样做，应验证Python版本是否>=3.6，R版本是否>=4.0.0。如果是这样，本书中的所有代码都应该能运行。

# 安装R（和RStudio）

建议您安装R和*RStudio Desktop*。*RStudio Desktop*是一个图形用户界面，包含许多使编写R代码更轻松、更有趣的工具。

从综合R存档网络（CRAN）安装R。您可以点击此处¹获取适用于您特定机器的说明。

您可以直接从公司网站²获取RStudio Desktop。

# 通过安装Anaconda来安装Python

建议您安装*Anaconda*，它是一个包管理器、环境管理器和Python发行版，包含许多第三方开源包。它也像RStudio一样，为我们提供了图形用户界面。您可以点击此处³获取适用于您特定机器和操作系统的说明。

¹https://cran.r-project.org/
²https://www.rstudio.com/products/rstudio/download/#download
³https://docs.anaconda.com/anaconda/install/#

# 第一部分

# 基础介绍

# # 1
## 引言

既然您已经安装了R和Python，我们可以通过参观我们两个不同的**集成开发环境**（IDE）——RStudio和Spyder来开始学习。

此外，我还将浅显地讨论几个主题，以便我们能够入门：

- 打印，
- 创建变量，以及
- 调用函数。

### 1.1 R中的Hello World

请打开RStudio。它看起来应该像这样：

我将我的“编辑器主题”从默认的改为了“Cobalt”，因为它对我的眼睛更友好。如果您是第一次打开RStudio，您可能会看到更多的白色。如果您愿意，可以在进入 `Tools -> Global Options -> Appearance` 后尝试不同的主题。

**控制台**默认位于左下角面板，是所有代码运行的地方。对于简短的单行代码，您可以直接将代码输入控制台。尝试在那里输入以下代码。这里我们使用了 `print()` 函数。

图 1.1：RStudio。

> 在R中，函数是“一等对象”，这意味着您可以引用函数的名称而不必要求它执行任何操作。但是，当我们*确实*想使用它时，我们在名称后加上括号。这称为**调用**函数或**调用**函数。如果函数调用需要任何**参数**（也称为输入），则程序员在两个括号之间提供它们。函数可以**返回**值以供后续使用，或者它可能只是产生一个“副作用”，例如打印一些文本、显示图表或读取/写入外部数据源的信息。

```r
print('hello R world')
## [1] "hello R world"
```

在本学期，我们将编写更复杂的代码。复杂的代码通常是增量编写的，并存储在称为**脚本**的文本文件中。单击 File -> New File -> R Script 创建一个新脚本。它应该出现在RStudio窗口的左上角（参见[图 1.1](#fig:rstudio)）。之后，将以下代码复制并粘贴到您的脚本窗口中：

```r
print('hello world')
print("this program")
print('is not incredibly interesting')
print('but it would be a pain')
print('to type it all directly into the console')
myName <- "Taylor"
print(myName)
```

此脚本将运行五个打印语句，然后创建一个名为myName的变量。打印语句对计算机没有用处，不会影响程序的运行方式。它们只是向运行代码的人显示消息。

最后一行创建的变量更重要，因为它被计算机使用，因此会影响程序的运行方式。运算符 <- 是**赋值运算符**<sup>1</sup>。它将右侧的字符常量 "Taylor" 存储在名称 `myName` 下。如果我们向此程序添加更多行，我们可以在后续计算中引用变量 `myName`。

将此文件保存在硬盘驱动器上的任意位置。将其命名为 `awesomeScript.R`。就我个人而言，我将其保存在桌面上。

保存脚本后，我们可以通过将所有代码行发送到控制台来运行它。一种方法是单击脚本窗口右上角的 Source 按钮（参见图 1.1）。另一种方法是使用R的 `source()` 函数<sup>2</sup>。我们可以在控制台中运行以下代码：

```r
# Anything coming after the pound/hash-tag symbol
# is a comment to the human programmer.
# These lines are ignored by R
setwd("/home/taylor/Desktop/")
source("awesomeScript.R")
```

第一行将工作目录<sup>3</sup>更改为 `Desktop/`。**工作目录**是程序查找文件的第一个位置。亲爱的读者，您应该更改此行，将 `Desktop/` 替换为您选择保存 `awesomeScript.R` 的文件夹。如果您想了解当前工作目录设置为什么，可以使用 `getwd()`。

<sup>1</sup>https://stat.ethz.ch/R-manual/R-devel/library/base/html/assignOps.html
<sup>2</sup>第三种方法是告诉R从命令行运行 `awesomeScript.R`，但不幸的是，本教材不会讨论这一点。
<sup>3</sup>https://stat.ethz.ch/R-manual/R-devel/library/base/html/getwd.html

每台计算机的文件夹或目录结构都不同——这就是为什么强烈建议你在脚本中尽可能少地引用文件位置。这会使你的代码更具*可移植性*。当你将文件发送给其他人（例如你的导师或老板）时，她将不得不删除或更改所有对目录的引用。这是因为这些目录（很可能）在她的机器上不存在。

第二行调用了`source()`。这个函数会查找脚本文件并按顺序执行其中的所有命令。

> 删除所有已保存的变量，然后`source()`你的脚本，这可以是一个非常好的调试策略。你可以通过运行`rm(list=ls())`来删除所有已保存的变量。别担心——一旦你再次`source()`整个脚本，这些变量就会回来！

## 1.2 Python 中的 Hello World

首先，打开*Anaconda Navigator*（参见图 1.2）。它看起来应该像这样：

![](img/6db624ecbd33b1323c5d072d778e8ff8_26_0.png)

**图 1.2：** Anaconda Navigator。

请记住，本教材将专门假设使用*Spyder*（参见图 1.3）。现在打开它。它看起来应该像这样：

![](img/6db624ecbd33b1323c5d072d778e8ff8_27_0.png)

**图 1.3：** Spyder。

它看起来很像 RStudio，对吧？脚本窗口仍然在左侧，但这次它占据了整个窗口的高度。不过，你会注意到控制台窗口的位置变了。它现在位于右下角。

同样，你第一次打开时可能会注意到更多的白色区域。就像上次一样，我更改了我的配色方案。你可以通过转到“工具” -> “首选项”，然后在“外观”选项卡下探索可用选项来更改你的配色方案。

尝试在控制台中输入以下代码行：

```
# this looks like R code but it's Python code!
print("hello Python world")
## hello Python world
```

我们已经看到两种语言之间有许多相似之处。R 和 Python 都有`print()`函数，并且它们都使用相同的符号来开始注释：`#`。最后，它们都使用引号来定义字符/字符串常量。在这两种语言中，你都可以使用单引号或双引号。

我们下面还将展示两种语言共享相同的三种运行脚本的方式。很好！

让我们尝试编写我们的第一个 Python 脚本。R 脚本以`.r`或`.R`结尾，而 Python 脚本以`.py`结尾。将此文件命名为`awesomeScript.py`。

```
# save this as awesomeScript.py
print('hello world')
print("this program")
print('is pretty similar to the last program')
print('it is not incredibly interesting, either')
my_name = "Taylor"
print(my_name)
```

注意 Python 中的赋值运算符不同。它是一个`=`[^4]。

就像 RStudio 一样，Spyder 有一个按钮可以从头到尾运行整个脚本。它是绿色的三角形按钮（参见图 1.3）。

你也可以编写代码来运行`awesomeScript.py`。有几种方法可以做到这一点，但这是最简单的一种。

```
import os
os.chdir('/home/taylor/Desktop')
runfile("awesomeScript.py")
```

这也与之前的 R 代码非常相似。`os.chdir()`将我们的工作目录设置为桌面。然后`runfile()`按顺序从头到尾运行我们程序中的所有行[^5]。

不过，第一行是新的。我们之前在 R 中没有提到过类似的东西。我们将在第 10.4 节中更多地讨论导入模块。简单地说，我们导入了`os`模块，以便使`chdir()`函数可用。

[^4]: 你也可以在 R 中使用这个符号，但它不太常见。
[^5]: Python 和 R 一样，允许你从命令行运行脚本，但这不会在本文中讨论。

## 1.3 获取帮助

### 1.3.1 阅读文档

编程不是关于记忆。没有人能记住，例如，每个函数及其所有参数。那么程序员遇到困难时该怎么办呢？主要方法是查找并阅读文档。

在 R 中获取帮助很容易。如果你想了解更多关于某个函数的信息，在控制台中输入函数名，并在前面加上问号。例如，`?print`或`?setwd`。你也可以使用`help()`和`help.search()`来查找更多关于函数的信息（例如`help(print)`）。有时你需要在函数名周围加上引号（例如`?":"`）。

这不会打开一个单独的网页浏览器窗口，这非常方便。如果你使用 RStudio，你会有一些额外的好处。一切看起来都会非常漂亮，你可以通过在“帮助”窗口的搜索栏中输入短语来搜索文本。

在 Python 中，问号出现在函数名*之后*<sup>6</sup>（例如`print?`），并且你可以像在 R 中一样使用`help(print)`。

在 Spyder 中，如果你希望文档出现在帮助窗口中（它看起来更漂亮），那么你可以输入函数名，然后按`Ctrl-i`（在 Mac 键盘上是`Cmd-i`）。

### 1.3.2 理解文件路径

文件路径在不同的操作系统上看起来不同。Mac 和 Linux 机器倾向于使用正斜杠（即`/`），而 Windows 机器倾向于使用反斜杠（即`\`）。

根据运行你代码的操作系统类型，你需要更改文件路径。对于编写 R 和 Python 代码的每个人来说，理解两种机器上的工作方式都很重要——仅仅因为你在 Windows 机器上编写代码，并不意味着它不会在 Mac 上运行，反之亦然。

上面代码中反复提到的目录是`/home/taylor/Desktop`。这是我机器上的一个目录，运行的是 Ubuntu Linux。开头的正斜杠是*根目录*。里面是`home/`目录，再里面是`taylor/`，再里面是`Desktop/`。如果你运行的是 MacOS，这些文件路径看起来会非常相似。`home/`文件夹很可能会被替换为`Users/`。

在 Windows 上，情况有点不同。首先，完整路径以驱动器开头（例如`C:`）。其次，使用反斜杠（而不是正斜杠）来分隔目录名（例如`C:\Users\taylor\Desktop`）。

不幸的是，反斜杠在 R 和 Python 中都是一个特殊字符（阅读[第 3.9 节](#section-3.9)以了解更多关于此的信息）。每当你输入一个`\`，它都会改变其后内容的含义。换句话说，`\`被称为**转义字符**。

> 在 R 和 Python 中，反斜杠字符用于开始一个“转义”序列。你可以通过点击此处<sup>a</sup>查看 R 中的一些示例，通过点击此处<sup>b</sup>查看 Python 中的一些示例。在 Python 中，它也可以用于允许长代码行在文本文件中占据多行。<sup>c</sup>

<sup>a</sup>https://stat.ethz.ch/R-manual/R-devel/library/base/html/Quotes.html
<sup>b</sup>https://docs.python.org/3/reference/lexical_analysis.html
<sup>c</sup>https://docs.python.org/3/reference/lexical_analysis.html#explicit-line-joining

推荐的处理方法是直接使用正斜杠。例如，如果你运行的是 Windows，`C:/Users/taylor/Desktop/myScript.R` 在 R 中可以工作，`C:/Users/taylor/Desktop/myScript.py` 在 Python 中也可以工作。

你也可以使用“原始字符串常量”（例如`r'C:\Users\taylor\my_file.txt'`）。“原始”意味着`\`将被视为字面字符，而不是转义字符。或者，你可以通过将每个单反斜杠替换为双反斜杠来“转义”反斜杠。请阅读[第 3.9 节](#section-3.9)以获取有关这些选择的更多详细信息。

# 2 基本类型

在每种编程语言中，数据都以不同的方式存储。编写操作数据的程序需要理解所有这些选择。这就是为什么我们必须关注 R 和 Python 程序中不同的数据**类型**。不同的类型适用于不同的目的。

Python 和 R 的类型系统之间有相似之处。然而，也有很多差异。请为这些差异做好准备。本章中的差异比前一章多得多！

如果你不确定变量的类型，请使用`type()`（在 Python 中）或`typeof()`（在 R 中）来查询它。

在两种语言中存储单个信息都很简单。然而，虽然 Python 有标量类型，但 R 在标量和复合类型之间的区分不那么强烈。

## 2.1 Python 中的基本类型

在 Python 中，我们经常使用的最简单类型是`str`（字符串的缩写）、`int`（整数的缩写）、`float`（浮点数的缩写）和`bool`（布尔值的缩写）。这个列表并不详尽，但这是一个很好的起点。要获取 Python 内置类型的完整列表，请点击此处[^1]。

```
print(type('a'), type(1), type(1.3))
## <class 'str'> <class 'int'> <class 'float'>
```

字符串对于处理文本数据很有用，例如人/地/物的名称以及消息，如短信、推文和电子邮件（Beazley 和 Jones，2014）。如果你处理的是数字，如果你有一个可能在小数点后有小数部分的数字，你需要浮点数；否则，你需要整数。布尔值对于需要记录某事是否

[^1]: https://docs.python.org/3/library/stdtypes.html

## 2.1.1 Python中的类型转换

在Python程序中，我们经常需要在不同类型之间进行转换。这被称为**类型转换**，它可以是隐式的，也可以是显式的。

例如，考虑两种存储单个数字的类型：整数（int）与浮点数（float）。浮点数和整数分别非常适合存储带小数部分和不带小数部分的数字。整数通常会被隐式转换为浮点数，以便算术运算能够进行。

```
my_int = 1
my_float = 3.2
my_sum = my_int + my_float
print("my_int's type", type(my_int))
## my_int's type <class 'int'>
print("my_float's type", type(my_float))
## my_float's type <class 'float'>
print(my_sum)
## 4.2
print("my_sum's type", type(my_sum))
## my_sum's type <class 'float'>
```

然而，如果你总是依赖这种行为，可能会感到失望。例如，在你的机器上尝试以下代码片段。你将收到以下错误：TypeError: unsupported operand type(s) for +: 'float' and 'str'。

```
3.2 + "3.2"
```

显式转换发生在我们作为程序员明确要求Python执行转换时。我们将使用诸如 `int()`、`str()`、`float()` 和 `bool()` 之类的函数来实现这一点。

```
my_date = "5/2/2021"
month_day_year = my_date.split('/')
my_year = int(month_day_year[-1])
print('my_year is', my_year, 'and its type is', type(my_year))
## my_year is 2021 and its type is <class 'int'>
```

## 2.2 R中的基本类型

在R中，基本类型的名称略有不同。它们是 logical（而不是 bool）、integer（而不是 int）、double 或 numeric（而不是 float）³、character（而不是 str）、complex（用于涉及虚数的计算）和 raw（用于处理字节）。

```
# cat() 有点像 print()
cat(typeof('a'), typeof(1), typeof(1.3))
## character double double
```

在这种情况下，R自动将1升级为double。如果你想强制它为整数，可以在数字末尾添加一个大写的“L”。

```
# cat() 有点像 print()
cat(typeof('a'), typeof(1L), typeof(1.3))
## character integer double
```

## 2.2.1 R中的类型转换

你可以在R中显式和隐式地转换类型，就像在Python中一样。隐式转换如下所示。

```
myInt = 1
myDouble = 3.2
mySum = myInt + myDouble
print(paste0("my_int's type is ", typeof(myInt)))
## [1] "my_int's type is double"
print(paste0("my_float's type is ", typeof(myDouble)))
## [1] "my_float's type is double"
print(mySum)
## [1] 4.2
print(paste0("my_sum's type is ", typeof(mySum)))
## [1] "my_sum's type is double"
```

显式转换可以通过 `as.integer`、`as.logical`、`as.double` 等函数实现。

```
print(typeof(1))
## [1] "double"
print(typeof(as.logical(1)))
## [1] "logical"
```

## 2.2.2 R的简化

R的基本类型与Python的基本类型略有不同。一方面，Python有用于单个元素的基本类型，并使用单独的类型作为存储多个元素的容器。另一方面，R使用相同的类型来存储单个元素和多个元素。严格来说，R没有标量类型。

从技术上讲，我们刚刚在R中做的所有示例都使用了长度为1的**向量**——logical、integer、double、character、complex和raw是向量可能的**模式**。向量将在第3节进一步讨论。

思考一下你更喜欢哪种选项。为标量和集合使用单独的类型有什么好处？使用相同的类型有什么好处？

## 2.3 练习

### 2.3.1 R问题

1. 哪种R基本类型最适合每种数据？将你的答案分配给一个名为questionOne的长度为4的字符向量。
    a) 个人的IP地址
    b) 个人是否参加了一项研究
    c) 在一株植物中发现的种子数量
    d) 一辆汽车绕赛道行驶所需的时间

2. 浮点数很奇怪。打印出来的东西和存储的东西不一样！在R中，你可以使用 `options` 函数来控制打印多少位数字。
    a) 将a赋值为2/3
    b) 打印a，并将你看到的内容复制/粘贴到变量 `aPrint` 中。确保它是字符。
    c) 查看 `options` 的文档。将 `options()$digits` 的值赋给 `numDigitsStart`
    d) 将数字位数更改为22
    e) 再次打印a，并将你看到的内容复制/粘贴到变量 `aPrintv2` 中。确保它是字符。
    f) 将 `options()$digits` 的输出赋给 `numDigitsEnd`

3. 浮点数很奇怪。存储的东西可能不是你想要的。“在R的数值类型中，唯一能精确表示的数字是整数和分母为2的幂的分数。”<sup>4</sup> 因此，你永远不应该测试两个浮点数之间的严格相等性（即使用 ==）。
    a) 将2的平方根赋给 `mysqrt`
    b) 打印这个变量的平方
    c) 测试（使用 ==）这个变量是否等于2。将此测试的结果赋给 `isTwoRecoverable`
    d) 测试近似相等性（使用 `all.equal`）这个变量是否“等于”2。将此测试的结果赋给 `closeEnough`。确保阅读此函数的文档，因为返回类型可能很棘手！

### 2.3.2 Python问题

1. 哪种Python类型最适合每种数据？将你的答案分配给一个名为 `question_one` 的字符串列表。
    a) 个人的IP地址
    b) 个人是否参加了一项研究
    c) 在一株植物中发现的种子数量
    d) 一辆汽车绕赛道行驶所需的时间

2. 浮点数很奇怪。打印出来的东西和存储的东西不一样！在Python中，如果你想控制用户定义类型/类打印多少位数字，你需要编辑类的 `__str__` 方法，但我们不会这样做。相反，我们将使用 `str.format()`[^5] 直接返回一个字符串（而不是复制/粘贴它）。
    a) 将 `a` 赋值为 `2/3`
    b) `print a`，并将你看到的内容复制/粘贴到变量 `a_print` 中
    c) 创建一个显示 `2/3` 的22位数字的 `str`。将其命名为 `a_printv2`
    d) `print` 上述字符串

3. 浮点数很奇怪。存储的东西可能不是你想要的。Python文档对存储行为如何令人惊讶进行了精彩的讨论。点击这里[^6]阅读。

    a) 将2的平方根赋给 `my_sqrt`
    b) `print` 这个变量的平方
    c) 测试（使用 `==`）这个变量是否等于2。将此测试的结果赋给 `is_two_recoverable`
    d) 测试近似相等性（使用 `np.isclose`）这个变量是否“等于”2。将此测试的结果赋给 `close_enough`。

## 3 R向量与Numpy数组和Pandas的Series

本节用于描述允许我们存储**共享相同类型**的元素集合的数据类型。数据通常以这种方式存储，因此本节非常重要。一旦我们在程序中拥有这些集合对象之一，我们将有兴趣学习如何提取和修改集合中的不同元素，以及如何在高效计算中使用整个集合。

## 3.1 R概述

在上一节中，我提到R没有标量类型——它只有**向量**<sup>1</sup>。因此，无论你想存储一个数字（或逻辑值，或字符，或...），还是多个数字，你都需要一个向量。

> 对许多人来说，“向量”这个词会让人联想到这些对象是为执行矩阵算术（例如内积、转置等）而设计的印象。你可以在向量上执行这些操作，但在我看来，这种先入为主的观念可能会产生误导，我建议避免它。在R中，你可以用向量做的大多数事情与线性代数关系不大！

我们如何创建一个这样的对象？有很多方法。一种常见的方法是从外部数据集中读取元素。另一种方法是从代码生成向量。

```
1:10            # 连续整数
## [1]  1  2  3  4  5  6  7  8  9 10
seq(1,10,2)     # 任意序列
## [1] 1 3 5 7 9
rep(2,5)        # 重复数字
```

---
²https://numpy.org/doc/stable/user/basics.types.html
³“double”是“双精度浮点数”的缩写。在其他编程语言中，程序员可能可以选择他或她想要多少位小数精度。
<sup>4</sup>https://cran.r-project.org/doc/FAQ/R-FAQ.html#Why-doesn_0027t-R-think-these-numbers-are-equal_003f
<sup>1</sup>https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Vector-objects
[^5] https://docs.python.org/3/library/stdtypes.html#str.format
[^6] https://docs.python.org/3/tutorial/floatingpoint.html

## [1] 2 2 2 2 2
# 组合元素而不依赖模式
c("5/2/2021", "5/3/2021", "5/4/2021")
## [1] "5/2/2021" "5/3/2021" "5/4/2021"
# 生成高斯随机变量
rnorm(5)
## [1]  0.6403955  0.2524081  1.3740108  2.2544786 -1.2988103

`c()` 是 “combine”（组合）的缩写。`seq()` 和 `rep()` 分别是 “sequence”（序列）和 “replicate”（重复）的缩写。`rnorm()` 用于抽样正态（或高斯）随机变量。关于这些函数还有很多需要学习的内容，因此我建议你查阅它们的文档。

> 我需要说明，像 `rnorm()` 这样的函数并不生成真正的随机数，而只是伪随机数。伪随机数与真正的随机数几乎无法区分，但计算机生成它们的方式实际上是确定性的。
> 首先，选择一个种子，或起始数字。然后，伪随机数生成器（PRNG）将该数字映射到另一个数字。所有数字的序列看起来是随机的，但实际上是确定性的。
> 有时你会有兴趣自己设置种子，因为这是一种与他人共享和交流数据的廉价方式。如果两个人使用相同的起始种子和相同的 PRNG，那么他们应该模拟出相同的数据。如果你想帮助其他人重现你分享的代码生成的结果，这可能很重要。不过，大多数时候，我不会设置种子，也不去考虑随机数和伪随机数之间的区别。

# 3.2 Python 概述

如果你想在 Python 中存储许多相同类型（和大小）的元素，你可能需要一个 Numpy 数组。Numpy 是一个备受推崇的 Python 第三方库（Harris 等人，2020）。它的数组对象存储相同类型的元素，就像 R 的向量一样。

创建 numpy 数组有五种方法（来源²）。以下是一些补充上述示例的例子。

```python
import numpy as np
np.array([1,2,3])
## array([1, 2, 3])
np.arange(1,12,2)
## array([ 1,  3,  5,  7,  9, 11])
np.random.normal(size=3)
## array([0.64255822, 0.01151642, 0.32897288])
```

在 Python 中存储同质元素集合的另一个选择是 Pandas 库的 Series 对象³。这样做的好处是它们能与 Pandas 的数据框很好地配合（关于 Pandas 数据框的更多信息可以在第 8.2 节找到），并且它们在按名称访问元素方面具有更大的灵活性（更多信息请参见此处⁴）。

```python
import pandas as pd
first = pd.Series([2, 4, 6])
second = pd.Series([2, 4, 6], index = ['a','b','c'])
print(first[0])
## 2
print(second['c'])
## 6
```

# 3.3 R 中的向量化

如果 R 中的一个操作**一次性应用于向量的所有元素**，则该操作是**向量化**的。非向量化运算符只能应用于单个元素。在这种情况下，程序员需要编写更多代码来指示函数应用于向量的所有元素。你应该优先编写向量化代码，因为它通常更易于阅读。此外，许多这些向量化函数是用编译代码编写的，因此它们通常可以快得多。

²https://numpy.org/doc/stable/user/basics.creation.html
³https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html#pandas-series
⁴https://jakevdp.github.io/PythonDataScienceHandbook/03.01-introducing-pandas-objects.html#Series-as-generalized-NumPy-array

算术（例如 +, -, *, /, ^, %%, %/% 等）和逻辑（例如 !, |, &, >, >=, <, <=, == 等）运算符通常应用于一个或两个向量。算术运算通常是*逐元素*执行的。如果需要，数值向量会被转换为逻辑向量。如果你想尽量减少括号的使用，请注意运算符优先级。

请注意，有大量命名函数（例如 `sum()`、`length()`、`cumsum()` 等）也对整个向量进行操作。以下是一些示例：

```r
(1:3) * (1:3)
## [1] 1 4 9
(1:3) == rev(1:3)
## [1] FALSE TRUE FALSE
sin( (2*pi/3)*(1:4))
## [1] 8.660254e-01 -8.660254e-01 -2.449294e-16 8.660254e-01
```

在最后一个示例中，发生了**回收**。`(2*pi/3)` 取三个长度为一的向量并生成另一个长度为一的向量。生成的长度为一的向量乘以一个长度为四的向量 `1:4`。长度为一的向量中的单个元素被*回收*，使其值乘以 `1:4` 的每个元素。这在大多数情况下是有意义的，但有时回收可能会很棘手。请注意，以下代码不会产生错误——只是一个警告：`longer object length is not a multiple of shorter object length`。尝试在你的机器上运行它以确认这一点。

```r
(1:3) * (1:4)
```

# 3.4 Python 中的向量化

Python 的 Numpy 库也广泛使用向量化。Numpy 中的向量化是通过**通用函数**<sup>5</sup>（或简称 “ufuncs”）实现的。一些 ufuncs 可以使用与 R 相同的语法调用（例如 `+`）。你也可以通过函数名引用函数（例如 `np.sum()` 而不是 `+`）。也允许混合和匹配。

<sup>5</sup>https://numpy.org/doc/stable/reference/ufuncs.html

如果 ufuncs 接收一个数组，则称为*一元*函数；如果接收两个，则称为*二元*函数。目前，可用的 ufuncs 不到 100 个⁶，全部执行数学运算、布尔比较或位操作。要获取 Numpy 通用函数的完整列表，请点击此处。⁷ 以下是一些代码示例：

```python
np.arange(1,4)*np.arange(1,4)
## array([1, 4, 9])
np.zeros(5) > np.arange(-3,2)
## array([ True,  True,  True, False, False])
np.exp( -.5 * np.linspace(-3, 3, 10)**2) / np.sqrt( 2 * np.pi)
## array([0.00443185, 0.02622189, 0.09947714, 0.24197072, 0.37738323,
## 0.37738323, 0.24197072, 0.09947714, 0.02622189, 0.00443185])
```

Numpy 不称其为“回收”，而是将在二元操作中重用较短数组的元素称为**广播**⁸。这与 R 中的概念相同，但通常 Python 更严格，不允许更多场景。例如，尝试在你的机器上运行以下代码。你应该会收到一个错误：`ValueError: operands could not be broadcast together with shapes (2,) (3,)`。

```python
np.arange(1,3)*np.arange(1,4)
```

如果你处理的是字符串数组，Numpy 有一个 `np.char` 模块，其中包含许多有用的函数⁹。

```python
a = np.array(['a','b','c'])
np.char.upper(a)
## array(['A', 'B', 'C'], dtype='<U1')
```

然后是 Pandas 的 `Series` 对象。Ufuncs 在 `Series` 对象上继续以相同的方式工作，并且它们尊重共同的索引值¹⁰。

```python
s1 = pd.Series(np.repeat(100,3))
s2 = pd.Series(np.repeat(10,3))
s1 + s2
## 0    110
## 1    110
## 2    110
## dtype: int64
```

如果你感觉更舒服，并且想在处理之前将这些 Series 对象强制转换为 Numpy 数组，你可以这样做。例如，以下代码有效。

```python
s = pd.Series(np.linspace(-1,1,5))
np.exp(s.to_numpy())
## array([0.36787944, 0.60653066, 1.        , 1.64872127, 2.71828183])
```

此外，Series 对象拥有许多额外的属性和方法<sup>11</sup>。

```python
ints = pd.Series(np.arange(10))
ints.abs()
## 0    0
## 1    1
## 2    2
## 3    3
## 4    4
## 5    5
## 6    6
## 7    7
## 8    8
## 9    9
## dtype: int64
ints.mean()
## 4.5
ints.floordiv(2)
## 0    0
## 1    0
## 2    1
## 3    1
## 4    2
## 5    2
## 6    3
## 7    3
## 8    4
## 9    4
## dtype: int64
```

包含文本数据的 Series 对象<sup>12</sup>有点不同。首先，你必须在调用任何向量化方法<sup>13</sup>之前访问 Series 的 .str 属性。以下是一些示例。

```python
s = pd.Series(['a','b','c','33'])
s.dtype
## dtype('O')
s.str.isdigit()
## 0    False
## 1    False
## 2    False
## 3     True
## dtype: bool
s.str.replace('a', 'z')
## 0     z
## 1     b
## 2     c
## 3    33
## dtype: object
```

字符串操作可能是一个巨大的游戏规则改变者，我们将在[第 3.9 节](https://example.com)更详细地讨论文本处理策略。

<sup>12</sup>https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html#working-with-text-data
<sup>13</sup>https://jakevdp.github.io/PythonDataScienceHandbook/03.10-working-with-strings.html

## 3.5 R中的向量索引

提取或修改向量中的元素子集是非常常见的需求。有几种方法可以实现这一点。我讨论的所有方法都将涉及方括号运算符（即[]）。你可以通过输入`?'['`来获取相关文档。

```r
allElements <- 1:6
allElements[seq(2,6,2)] # 提取偶数
## [1] 2 4 6
allElements[-seq(2,6,2)] <- 99 # 将所有奇数替换为99
allElements[allElements > 2] # 获取大于2的数字
## [1] 99 99 4 99 6
```

要访问第一个元素，我们使用索引1。访问第二个元素，使用2，以此类推。此外，负号`-`告诉R要移除元素。这两种功能与Python中的*非常不同*，我们稍后会看到。
我们也可以使用名称来访问元素，但前提是元素必须有名称。

```r
sillyVec <- c("favorite"=1, "least favorite" = 2)
sillyVec['favorite']
## favorite
## 1
```

## 3.6 Numpy数组的索引

Numpy数组<sup>14</sup>的索引与R中的向量索引非常相似。你使用方括号，并且可以使用逻辑数组或索引数组来操作。不过，存在一些重要的差异。
首先，Python中的索引是从0开始的。第0个元素是数组的第一个元素。另一个关键区别是，`-`不像在R中那样用于移除元素，而是用于反向计数。第三，在Python中，在方括号内使用一个或两个`:`更加灵活。这是使用`slice()`函数的语法糖，类似于R的`seq()`函数。

<sup>14</sup> https://numpy.org/doc/stable/user/basics.indexing.html

```python
one_through_ten = np.arange(1, 11)
one_through_ten[np.array([2,3])]
## array([3, 4])
one_through_ten[1:10:2] # 偶数
## array([ 2,  4,  6,  8, 10])
one_through_ten[::-1] # 反转
## array([10,  9,  8,  7,  6,  5,  4,  3,  2,  1])
one_through_ten[-2] = 99 # 倒数第二个
one_through_ten
## array([ 1,  2,  3,  4,  5,  6,  7,  8, 99, 10])
one_through_ten[one_through_ten > 3] # 大于三
## array([ 4,  5,  6,  7,  8, 99, 10])
```

## 3.7 Pandas Series的索引

至少，从Numpy数组过渡到Pandas的Series对象，你*需要*学习的新东西很少。它们仍然有`[ ]`运算符，并且许多方法在这两种类型之间是共享的<sup>15</sup>。以下代码几乎等同于上面的代码，唯一明显的区别是结果的打印方式略有不同。

```python
import pandas as pd
one_through_ten = pd.Series(np.arange(1, 11))
one_through_ten[np.array([2,3])]
## 2    3
## 3    4
## dtype: int64
one_through_ten[1:10:2] # 偶数
## 1    2
## 3    4
## 5    6
## 7    8
## 9   10
## dtype: int64
one_through_ten[::-1] # 反转
## 9   10
## 8      9
## 7      8
## 6      7
## 5      6
## 4      5
## 3      4
## 2      3
## 1      2
## 0      1
## dtype: int64
```

<sup>15</sup> https://pandas.pydata.org/docs/reference/api/pandas.Series.html

```python
one_through_ten[-2] = 99 # 倒数第二个
one_through_ten
## 0      1
## 1      2
## 2      3
## 3      4
## 4      5
## 5      6
## 6      7
## 7      8
## 8      9
## 9     10
## -2     99
## dtype: int64
```

```python
one_through_ten[one_through_ten > 3] # 大于三
## 3      4
## 4      5
## 5      6
## 6      7
## 7      8
## 8      9
## 9     10
## -2     99
## dtype: int64
```

```python
one_through_ten.sum()
## 154
```

然而，Pandas的Series有`.loc`和`.iloc`方法<sup>16</sup>。我们现在不会过多讨论这两个方法，但当我们开始在[第8.2节](#section-8.2)讨论Pasdas的数据框时，它们将变得非常重要。

```python
one_through_ten.iloc[2]
## 3
one_through_ten.loc[2]
## 3
```

## 3.8 一些注意事项

### 3.8.1 浅拷贝与深拷贝

在R中，赋值通常会产生一个**深拷贝**。在下面的代码中，我们从`a`创建了`b`。如果我们修改`b`，这些更改不会影响`a`。这会占用更多内存，但我们的程序更容易跟踪，因为我们不必跟踪对象之间的连接。

```r
# 在R中
a <- c(1,2,3)
b <- a
b[1] <- 999
a # 仍然相同！
## [1] 1 2 3
```

对于Python中的Numpy数组，可以通过简单赋值或显式构造一个**视图**<sup>17</sup>来创建“浅拷贝”。在下面的代码中，`a`、`b`、`c`和`d`都共享相同的数据。如果你修改其中一个，就会改变所有其他变量。这可能会使程序更令人困惑，但另一方面，它也可以提高计算效率。

```python
# 在Python中
a = np.array([1,2,3])
b = a # b是别名
c = a.view() # c是视图
d = a[:]
b[0] = 999
a # 内存中同一对象的两个名称
## array([999,  2,  3])
b
## array([999,  2,  3])
c
## array([999,  2,  3])
d
## array([999,  2,  3])
```

<sup>16</sup> https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#different-choices-for-indexing
<sup>17</sup> https://numpy.org/devdocs/user/quickstart.html#copies-and-views

Pandas的Series对象也是如此。你通常是在创建一个“浅”拷贝。

```python
# 在Python中
import pandas as pd
s1 = pd.Series(np.array([100.0,200.0,300.0]))
s2 = s1
s3 = s1.view()
s4 = s1[:]
s1[0] = 999
s1
## 0    999.0
## 1    200.0
## 2    300.0
## dtype: float64
s2
## 0    999.0
## 1    200.0
## 2    300.0
## dtype: float64
s3
## 0    999.0
## 1    200.0
## 2    300.0
## dtype: float64
s4
## 0    999.0
## 1    200.0
## 2    300.0
## dtype: float64
```

如果你想在Python中进行“深拷贝”，通常需要一个名为`copy()`的函数或方法。当你有一个Numpy数组时，使用`np.copy`或`np.ndarray.copy`<sup>18</sup>。

```python
# 在Python中
a = np.array([1,2,3])
b = np.copy(a)
c = a.copy()
b[0] = 999
a
## array([1, 2, 3])
b
## array([999, 2, 3])
c
## array([1, 2, 3])
```

对于Pandas的Series对象，使用`pandas.Series.copy`<sup>19</sup>。确保不要将`deep`参数设置为`False`。否则你会得到一个浅拷贝。

```python
# 在Python中
s1 = pd.Series(np.array([1,2,3]))
s2 = s1.copy()
s3 = s1.copy(deep=False)
s1[0] = 999
s1
## 0 999
## 1 2
## 2 3
## dtype: int64
s2
## 0 1
## 1 2
## 2 3
## dtype: int64
s3
## 0 999
## 1 2
## 2       3
## dtype: int64
```

<sup>18</sup> https://numpy.org/doc/stable/reference/generated/numpy.ndarray.copy.html#numpy-ndarray-copy
<sup>19</sup> https://pandas.pydata.org/docs/reference/api/pandas.Series.copy.html#pandas-series-copy

### 3.8.2 R和Python如何处理缺失值

R有`NULL`、`NaN`和`NA`。Python有`None`和`np.nan`。如果你的眼睛已经看花了，觉得“它们看起来都一样”——它们其实不一样。

R的`NULL`和Python的`None`是相似的。两者都代表“无”。这*不同于*0、空字符串或`FALSE`/`False`。这通常用于检测用户是否未能向函数传递参数，或者函数是否未能“返回”（更多关于函数的信息可以在第6节找到）任何有意义的内容。

例如，在R中，如果一个函数没有返回任何东西，那么它实际上返回一个`NULL`。`NULL`对象有其自己的类型。²⁰

```r
NULL == FALSE
## logical(0)
NULL == NULL
## logical(0)
# 创建一个不返回任何东西的函数
# 稍后会介绍更多
doNothingFunc <- function(a){}
thing <- doNothingFunc() # 调用我们的新函数
is.null(thing)
## [1] TRUE
typeof(NULL)
## [1] "NULL"
```

²⁰ https://cran.r-project.org/doc/manuals/r-release/R-lang.html#NULL-object

在Python中，我们有以下情况。

```python
None == False
## False
None == None
## True
# 创建一个不返回任何东西的函数
# 稍后会介绍更多
def do_nothing_func():
    pass
thing = do_nothing_func()
if thing is None:
    print("thing is None!")
## thing is None!
type(None)
## <class 'NoneType'>
```

“NaN”代表“非数字”。在R中，`NaN`是`double`类型的对象，在Python中，`np.nan`是`float`类型。当你（有意或无意地）执行未定义的计算，如`0/0`或`∞/−∞`时，它会派上用场。

```r
# 在R中
0/0
## [1] NaN
Inf/Inf
## [1] NaN
is.na(0/0)
## [1] TRUE
```

```python
# 在Python中
# 0/0
# 上面会产生ZeroDivisionError
import numpy as np
np.inf/np.inf
## nan
np.isnan(np.nan)
## True
```

“NA”是“不可用”的缩写。缺失数据是数据科学中的常态。数据集中的观测值经常缺失，这可能是在连接/合并数据集之后引入的（更多关于此的内容在第12.3节），或者是由涉及下溢和溢出的计算产生的。有许多技术旨在在存在缺失数据的情况下估计数量。当你编写代码时，你需要确保正确处理`NA`。

```r
# 在R中
babyData <- c(0,-1,9,NA,21)
NA == TRUE
```

## [1] NA
is.na(babyData)
## [1] FALSE FALSE FALSE  TRUE FALSE
typeof(NA)
## [1] "logical"

不幸的是，Python 对类似 NA 对象的支持更为有限。基础 Python 中没有 NA 对象。而且，NA 的位置常常会出现 NaN。不过，也有一些有用的工具。例如，Numpy 库提供了“掩码数组”<sup>21</sup>。

此外，自 1.0.0 版本起，pandas 库<sup>22</sup> 有一个实验性的 `pd.NA` 对象。然而，他们警告说<sup>23</sup>，“`pd.NA` 的行为仍可能在没有警告的情况下发生变化。”

```python
import numpy as np
import numpy.ma as ma
baby_data = ma.array([0,-1,9,-9999, 21]) # -9999 "代表" 缺失值
baby_data[3] = ma.masked
np.average(baby_data)
## 7.25
```

> 小心使用极端值来代替本应是 NA 的值。请注意，一些数据提供商会采用这种策略。我建议你自己避免这样做。未能正确表示缺失值会导致极其错误的计算结果！

## 3.9 正则表达式简介

我们已经在本书中简要讨论了如何处理文本数据。关于 Python，[第 3.4 节](https://pandas.pydata.org/pandas-docs/version/1.3/user_guide/text.html#string-methods) 提到 Pandas Series 对象有一个 `.str` 访问器属性<sup>24</sup>，其中包含许多可用于字符串数据的特殊方法。无论这些 `Series` 对象是否包含在 Pandas `DataFrame` 中，都可以使用相同的工具。

关于 R，`character` 向量在[第 3.1 节](#section-3.1)中首次被提及。也有很多函数可以操作这些向量，无论它们是否存储在 `data.frame` 中。这些函数可能更难找到，因为它们不是方法，所以按 `<Tab>` 键并使用图形用户界面的自动完成功能并不能轻松地揭示它们。

假设你有兴趣将小写字母替换为大写字母、从文本中删除某些字符，或者计算某个表达式出现的次数。到目前为止，只要你能找到执行该任务的函数或方法，你就做得很好。如果你需要对文本数据进行操作，很可能有一个函数可以完成。

注意所有这些任务的共同点——它们都需要查找模式的能力。当你的模式很容易描述时（例如，找到所有小写的“a”），一切都没问题。然而，当模式更难描述时（例如，找到所有有效的电子邮件地址），事情可能会变得更复杂。这就是为什么本节主要讨论**正则表达式**，这是一种帮助你描述文本中模式的工具（Wickham and Grolemund, 2017）（López, 2014）。

### 3.9.1 字面字符与元字符

正则表达式中的每个字符都以两种方式之一进行解释。它要么被解释为

1. 字面字符，要么被解释为
2. 元字符。

如果是字面字符，那么该字符就是*字面*模式。例如，在正则表达式“e”中，字符“e”具有字面解释。如果你想将以下短语中所有出现的“e”大写化，你可以很容易地做到。只要你知道哪个函数执行查找和替换，你就可以了。指定模式是微不足道的。

另一方面，如果我要求你从价格或薪资数据中删除 $ 符号，你可能会遇到更多困难。这是因为 $ 在正则表达式中是一个*元字符*，因此具有特殊含义。<sup>25</sup> 在下面的示例中，

> <sup>25</sup> 如果你只想找到某些以行结尾的模式，美元符号很有用。它取其前面的字符，并表示，只有当该模式出现在字符串末尾时才查找。

如果 $ 被解释为正则表达式，那么该模式根本不会被找到，尽管*字面*美元符号很普遍。

R 中有几个函数可以执行查找和替换，但在这种情况下，我使用 `gsub()`。在 Pandas 中，我可以使用 `.str.replace()`<sup>26</sup> 来完成此操作。以下是查找由字面字符描述的模式的示例。

```r
# in R
gsub(pattern = "e", replacement = "E",
      x = "I don't need a regex for this!")
## [1] "I don't nEEd a rEgEx for this!"
```

```python
# in Python
import pandas as pd
s = pd.Series(["I don't need a regex for this!"])
s.str.replace(pat="e",repl="E")
## 0    I don't nEEd a rEgEx for this!
## dtype: object
```

另一方面，以下是删除美元符号的几个示例。我们通常有两种选择来识别恰好是元字符的符号。

1. 我们可以*转义*美元符号。这意味着你需要在美元符号前加上一个反斜杠（即 \）。反斜杠是一个元字符，它查看其后面的字符，并从元字符中移除特殊含义，或者为字面字符添加特殊含义。
2. 或者，我们可以告诉函数忽略正则表达式。`gsub()` 可以接受 `fixed=TRUE`，而 `.str.replace()` 可以接受 `regex=False`。

```python
# in Python
pd.Series(["$100, $200"]).str.replace(pat="$",repl="",regex=False)
## 0    100, 200
## dtype: object
pd.Series(["$100, $200"]).str.replace(pat="\$",repl="")
## 0    100, 200
## dtype: object
```

<sup>26</sup> https://pandas.pydata.org/docs/reference/api/pandas.Series.str.replace.html

```r
# in R
gsub(pattern = "$", replacement = "", x = c("$100, $200"), fixed=TRUE)
## [1] "100, 200"
stringr::str_remove_all(c("$100, $200"), pattern = "\$")
## [1] "100, 200"
```

### 3.9.2 反斜杠的麻烦：转义序列

你可能在上面注意到了并感到困惑——有时在 Python 和 R 中，我们需要*两个*反斜杠而不是*一个*。这是因为反斜杠还有另一个目的，这可能会使我们使用它们来转义元字符变得复杂。它们还帮助我们编写无法键入的字符，也称为**转义序列**。即使我们不使用正则表达式，我们也需要能够做到这一点。

例如，考虑我们输入“换行”字符的方式。尽管计算机将其理解为一个字符，但我们用键盘输入它需要两次按键。\ 是一个字符，n 是另一个字符，但它们合在一起就是一个字符！

```r
nchar('\n') #in R
## [1] 1
```

```python
len('\n') #in Python
## 1
```

Python 中的字符串和 R 中的字符向量默认会查找这些组合。当我们用字符串指定正则表达式时，反斜杠将首先用于此目的。它们的正则表达式目的是次要的。

我们在上面示例中使用 \$ 的原因是转义第二个反斜杠。\$ 不是一个特殊字符，但 Python 和 R 会以不同的方式处理它。Python 不会识别它，也不会抱怨它没有识别。另一方面，R 会抛出一个错误，表示无法识别它。

```python
len('\$') # in Python, not special
## 2
```

```r
nchar('\$') # R gets confused
## Error: '\$' is an unrecognized escape in character string starting "'\$"
```

还有另一种方法可以处理这个问题——**原始字符串**！原始字符串使生活更轻松，因为它们不将反斜杠解释为转义序列的开始。你可以在 R 和 Python 中通过在引号前放置一个“r”来创建它们。然而，在 R 中稍微复杂一些，因为你需要在引号内使用一对分隔符——更多信息请在 R 控制台中输入 ?Quotes。

```python
len(r'\n') # in Python
## 2
```

```r
nchar(r'{\$}') # in R
## [1] 2
```

### 3.9.3 使用正则表达式的更多示例

匹配多种不同类型字符的正则表达式通常非常有用——这些被称为**字符类**。例如，. 代表除换行符之外的任何字符，\d 代表任何数字，\s 代表任何空白字符。有时你可以将正则表达式中的字母大写化以获得相反的模式。

```r
# anonymize phone numbers in R
gsub(pattern = r"{\d}", replacement = "X", x = "(202)555-0191")
## [1] "(XXX)XXX-XXXX"
```

```python
# remove everything that isn't a number in Python
pd.Series(["$100"]).str.replace(pat="\D",repl="")
## 0    100
## dtype: object
```

许多字符类具有开方括号和闭方括号。例如，[1-5] 匹配 1 到 5（含）之间的任何数字，[aeiouy] 匹配任何小写元音，[\^\-] 匹配 ^ 或 -（我们不得不转义这两个元字符，因为我们只对字面模式感兴趣）。

<sup>21</sup> https://numpy.org/devdocs/reference/maskedarray.html
<sup>22</sup> https://pandas.pydata.org/docs/user_guide/index.html#user-guide
<sup>23</sup> https://pandas.pydata.org/pandas-docs/dev/user_guide/missing_data.html#missing-data-na
<sup>24</sup> https://pandas.pydata.org/pandas-docs/version/1.3/user_guide/text.html#string-methods

## 3.10 练习

### 3.10.1 R 问题

1. 让我们来抛硬币吧！生成一千次公平硬币的抛掷结果。使用 `rbinom`，并将正面编码为 1，反面编码为 0。

    - a) 将这一千次原始抛掷结果赋值给变量 `flips`。确保元素是整数，并且确保你抛掷的是一枚“公平”的硬币（$p = .5$）。
    - b) 创建一个名为 `isHeads` 的长度为 1000 的逻辑向量。每当结果为正面时，确保对应的元素为 `TRUE`，否则为 `FALSE`。
    - c) 通过统计正面次数创建一个名为 `numHeads` 的变量。
    - d) 计算 `flips` 中数字发生变化的百分比。将你的数字赋值给 `acceptanceRate`。尝试只用一行代码来完成此操作。

2. 计算 exp(3) 的十阶泰勒近似的各项元素，并将它们存储在 `taylorElems` 中。不要将它们求和。只使用一个表达式，并且不要使用任何循环。该近似式为：

    $1 + 3 + 3^2/2! + 3^3/3! + \cdots 3^{10}/10!$

    你需要将这十一个数字分别存储在一个数值向量中。

3. 完成以下操作。

    - a) 创建一个名为 `nums` 的向量，包含从 -100 到 100 的所有连续整数。
    - b) 创建一个与上述向量长度相同的逻辑向量，当上述向量的元素为偶数时包含 `TRUE`，否则为 `FALSE`。将其命名为 `myLogicals`。
    - c) 将 `TRUE` 的总数赋值给 `totalEven`。
    - d) 创建一个名为 `evens` 的向量，包含上述向量中的所有偶数。
    - e) 创建一个名为 `reverse` 的向量，其中包含 `nums` 的反转元素。

4. 假设我们想计算以下求和 $\sum_{i=1}^N x_i$。如果 $N$ 很大，或者大多数 $x_i$ 很大，那么我们可能会遇到允许的最大数值限制。这就是溢出问题。最大的整数和最大的浮点数可以通过分别输入 `.Machine$integer.max` 和 `.Machine$double.xmax` 来获取。

    - a) 将 `sumThese` 赋值为 `exp(rep(1000,10))`。它们是有限的吗？你能对它们求和吗？如果一切正常，将 `TRUE` 赋值给 `allGood`。
    - b) 从理论上讲，该和的对数是否小于 `.Machine$double.xmax`？将 `TRUE` 或 `FALSE` 赋值给 `noOverflowIssue`。
    - c) 将这些数的朴素对数和赋值给 `naiveLogSum`。这个朴素对数和是有限的吗？
    - d) 使用对数求和指数技巧计算 `betterSum`，使其不会溢出：
        $$\log \left( \sum_{i=1}^{10} x_i \right) = \log \left( \sum_{i=1}^{10} \exp[\log(x_i) - m] \right) + m$$
        $m$ 通常选择为 $\max_i \log x_i$。这与上面的公式相同，这很好。你可以使用相同的代码来对抗溢出和下溢。
    - e) 如果你正在编写代码，并且有一堆非常大的数字，是存储这些数字更好，还是存储这些数字的对数更好？将你的答案赋值给 `whichBetter`。使用短语 "logs" 或 "nologs"。

5. 假设你有一个金融资产价格的**向量**：

    ```r
    prices <- c(100.10, 95.98, 100.01, 99.87)
    ```

    - a) 使用自然对数将此向量转换为*对数收益率*向量。将变量命名为 `logReturns`。如果 $p_t$ 是时间 $t$ 的价格，则在时间 $t$ 结束的对数收益率为
        $$r_t = \log \left( \frac{p_t}{p_{t-1}} \right) = \log p_t - \log p_{t-1} \quad (3.1)$$
    - b) 对*算术收益率*进行同样的操作。如果你按 100 缩放，这些就是常规的百分比变化。将变量命名为 `arithReturns`。你需要的数学公式是
        $$a_t = \left( \frac{p_t - p_{t-1}}{p_{t-1}} \right) \times 100 \quad (3.2)$$

6. 考虑**混合密度** $f(y) = \int f(y \mid x) f(x) dx$，其中
    $$Y \mid X = x \sim \text{Normal}(0, x^2) \quad (3.3)$$
    且
    $$X \sim \text{half-Cauchy}(0, 1). \quad (3.4)$$
    该分布是贝叶斯统计中使用的先验分布的一个特例（Carvalho 等人，2009）。注意正态分布的第二个参数是其方差，而不是其标准差。

    进一步假设你有兴趣计算这些随机变量之一最终离中位数太远的概率：
    $$\mathbb{P}[|Y| > 1] = \int_{y:|y|>1} f(y)dy = \int_{y:|y|>1} \int_{-\infty}^{\infty} f(y \mid x) f(x) dxdy. \quad (3.5)$$
    以下步骤将演示如何使用**蒙特卡洛**（Robert 和 Casella，2005）方法来近似此概率。

    - a) 从 half-Cauchy(0, 1) 中模拟 $X_1, \dots, X_{5000}$，并将这些样本称为 `xSamps`。提示：你可以从自由度为 1 的 $t$ 分布中模拟以从柯西分布中采样。一旦你有了常规的柯西样本，取每个样本的绝对值。
    - b) 模拟 $Y_1 \mid X_1, \dots, Y_{5000} \mid X_{5000}$，并将样本称为 `ySamps`。
    - c) 使用 `ySamps` 计算近似概率，并将其称为 `approxProbDev1`。
    - d) 为什么简单地“忽略” `xSamps`（即在计算的平均部分中不使用它），即你所条件的样本，等同于“对 $x$ 积分”？将字符串响应存储为长度为 1 的字符向量，名为 `integratingOutResp`。
    - e) 从 `xSamps` 计算 $\mathbb{P}[|Y| > 1]$ 的另一个**Rao-Blackwellized** 蒙特卡洛估计。将其称为 `approxProbDev2`。提示：$\mathbb{P}[|Y| > 1] = \mathbb{E}[\mathbb{P}(|Y| > 1 \mid X)]$。用纸笔计算 $\mathbb{P}(|Y| > 1 \mid X = x)$，注意它是 $x$ 的函数，将该函数应用于 `xSamps` 中的每个元素，然后将所有结果求平均。
    - f) 你能否计算出 $\mathbb{P}[|Y| > 1]$ 的精确解？

7. 将字母表中有序的大写字母存储在一个长度为 26 的字符向量 `myUpcaseLetters` 中。不要硬编码。使用一个函数以及变量 `letters`。

    - a) 创建一个名为 `withReplacements` 的新向量，它与前一个向量相同，但将所有元音替换为“---”。同样，不要硬编码。找到一个搜索模式并在找到该模式时执行替换的函数。
    - b) 创建一个长度为 26 的逻辑向量，当 `letters` 的元素是辅音时为 `TRUE`，其他位置为 `FALSE`。将其命名为 `consonant`。

### 3.10.2 Python 问题

1. 让我们再次抛硬币！生成一千次公平硬币的抛掷结果。使用 `np.random.binomial`，并将正面编码为 1，反面编码为 0。

    - a) 将这一千次原始抛掷结果赋值给变量 `flips`。确保元素是整数，并且确保你抛掷的是一枚“公平”的硬币（$p = .5$）。

b) 创建一个长度为1000的布尔列表，命名为`is_heads`。每当出现正面时，确保对应元素为`True`，否则为`False`。

c) 通过统计正面次数创建一个名为`num_heads`的变量。

d) 计算`flips`中数字变化的百分比。将你的数字赋值给`acceptance_rate`。尝试只用一行代码完成此操作。

2. 创建一个包含数字1/2、1/4、1/8、...、1/1024的Numpy数组。确保将其命名为`my_array`。

3. 执行以下操作：

    a) 创建一个名为`nums`的`np.array`，包含从-100到100（包含）的一百个等间距数字。

    b) 创建一个与上述长度相同的布尔`np.array`，当上述数组的元素距离0小于10个单位时包含`TRUE`，否则包含`FALSE`。将其命名为`my_logicals`。

    c) 将`True`的总数赋值给`total_close`。

    d) 创建一个名为`evens`的`np.array`，包含上述`np.array`中的所有偶数（偶数必然是整数）。

    e) 创建一个名为`reverse`的`np.array`，包含`nums`的反转元素。

4. 假设我们想计算以下求和 $\sum_{i=1}^N x_i$。当这个求和接近0时，我们也会遇到问题。这就是*下溢*问题。最小的正浮点数可以通过输入`np.nextafter(np.float64(0),np.float64(1))`来获得。

    a) 将`sum_these`赋值为长度为10的数组 $(e^{-1000}, ..., e^{-1000})$。使用`np.exp(np.repeat(-1000,10))`。元素是否非零？你能对它们求和吗？求和是否正确？如果一切正常，将`True`赋值给`all_good`。

    b) 理论上，对于哪些正数范围，其对数比数字本身离0更远？将下界赋值给`lower_bound`，上界赋值给`upper_bound`。提示：lower_bound是0，因为我们只考虑正数，并且因为对数是 $-\infty$。

    c) 将sum_these的朴素对数求和赋值给naive_log_sum。朴素对数求和在你的计算机上是有限的吗？它应该是有限的吗？

    d) 使用log-sum-exp技巧计算better_sum，一个不会下溢的求和。这个求和应该远离 $-\infty$。

    $$\log \left(\sum_{i=1}^{10} x_i\right) = \log \left(\sum_{i=1}^{10} \exp[\log(x_i) - m]\right) + m =$$

    $m$ 通常选择为 $\max_i \log x_i$。

    e) 如果你正在编写代码，并且你有一堆非常小的正数（例如概率、密度等），是存储这些小数更好，还是存储这些数的对数更好？将你的答案赋值给which_better。使用短语"logs"或"nologs"。

5. 使用pd.read_csv将"2013-10_Citi_Bike_trip_data_20K.csv"正确读取为名为my_df的数据框。确保阅读autograding_tips.html。

    a) 将"starttime"列提取到一个名为s_times的单独Series中。

    b) 将这些元素的日期字符串提取到一个名为date_strings的Series中。

    c) 将这些元素的时间字符串提取到一个名为time_strings的Series中。

6. 我们将在下面使用**蒙特卡洛**方法。这是一种近似期望和概率的技术。如果 $n$ 是一个很大的数字，并且 $X_1, \dots, X_n$ 是从感兴趣分布中抽取的随机样本，那么

    $$\mathbb{P}(X > 6) \approx \frac{1}{n} \sum_{i=1}^{n} \mathbf{1}(X_i > 6). \tag{3.6}$$

    如果你以前没有见过**指示函数**（见图3.1），它的定义是

    $$\mathbf{1}(X_i > 6) = \begin{cases} 1 & X_i > 6 \\ 0 & X_i \le 6 \end{cases}. \tag{3.7}$$

    如果你想可视化它，$\mathbf{1}(x > 6)$ 看起来像这样。

    ![](img/6db624ecbd33b1323c5d072d778e8ff8_65_0.png)

    **图 3.1：** 一个指示函数。

    因此，这个表达式中的求和只是大于6的元素数量的计数。

    a) 精确计算一个均值为5、标准差为6的正态随机变量大于6的概率。在Python中将其赋值给变量`exact_exceedance_prob`。

    b) 从标准正态分布（均值为0，方差为1）模拟1e3次。将样本称为`stand_norm_samps`。

    c) 从这些样本计算 $\mathbb{P}(X > 6)$ 的蒙特卡洛估计。将其称为`approx_exceedance_prob1`。

    d) 从均值为5、标准差为6的正态分布模拟1e3次。将样本称为`norm_samps`。不要以任何方式使用旧样本。

    e) 从这些新的`norm_samps`计算 $\mathbb{P}(X > 6)$ 的蒙特卡洛估计。将其称为`approx_exceedance_prob2`。

7. 或者，我们可以使用与上述相同的技术来近似期望。如果 $\mathbb{E}[g(X)]$ 存在，$n$ 是一个很大的数字，并且 $W_1, \dots, W_n$ 是从感兴趣分布中抽取的随机样本，那么

    $$\mathbb{E}[g(W)] \approx \frac{1}{n} \sum_{i=1}^{n} g(W_i). \quad (3.8)$$

    这是一个新的分布。它是一个**混合分布**，具体来说是一个**有限正态分布混合**。其边缘密度绘制在**图3.2**中。$f(y) = f(y \mid X = 1)P(X = 1) + f(y \mid X = 0)P(X = 0)$，其中

    $Y \mid X = 0 \sim \text{Normal}(0, 2)$
    $Y \mid X = 1 \sim \text{Normal}(10, 2)$

    并且

    $X \sim \text{Bernoulli}(.5)$。

    $f(y \mid X = 0)$ 和 $f(y \mid X = 1)$ 都是钟形曲线，$f(y)$ 看起来像这样

    ![](img/6db624ecbd33b1323c5d072d778e8ff8_66_0.png)

    **图 3.2：** Y的边缘密度。

    a) 精确计算 $\mathbb{E}[Y] = \mathbb{E}[\mathbb{E}(Y \mid X)]$。在Python中将其赋值给变量`exact_mean`。

    b) 从伯努利分布模拟1e3次。将样本称为`bernoulli_flips`。

    c) 模拟 $Y_1 \mid X_1, ..., Y_{1000} \mid X_{1000}$ 并将样本称为`cond_norm_samps`。

    d) 从`cond_norm_samps`计算 $\mathbb{E}[Y]$ 的蒙特卡洛估计。将其称为`approx_ave_1`。为什么简单地“忽略”`bernoulli_flips`（你条件依赖的样本）“等同于”“将它们积分掉”？

    e) 从`bernoulli_flips`计算 $\mathbb{E}[Y]$ 的**Rao-Blackwellized**蒙特卡洛估计。将其称为`approx_ave_2`。提示：$\mathbb{E}[Y] = \mathbb{E}[\mathbb{E}(Y \mid X)]$。精确计算 $\mathbb{E}(Y \mid X_i)$，并在每个 $X_i$ 样本上评估该函数，然后将它们平均。Rao-Blackwellization是一种方差缩减技术，它允许你在固定计算预算下得出方差更低的估计。

## 4 Numpy ndarrays 与 R 的 Matrix 和 Array 类型

有时你想要一个*所有元素类型相同*的集合，但你想将它们存储在二维或三维结构中。例如，假设你需要为正在编写的某个线性回归软件使用矩阵乘法，或者你需要为正在从事的计算机视觉项目使用张量。

### 4.1 Python 中的 Numpy ndarrays

在Python中，你仍然可以使用数组来完成这类任务。你会高兴地了解到，我们之前讨论的Numpy数组是Numpy N维数组[^1]的一个特例。每个数组都会附带大量的方法[^2]和属性[^3]（关于面向对象编程的更多信息见[第14章](https://example.com)）。下面演示了几个。

```
import numpy as np
a = np.array([[1,2],[3,4]], np.float)
a
## array([[1., 2.],
## [3., 4.]])
a.shape
## (2, 2)
a.ndim
## 2
a.dtype
## dtype('float64')
a.max()
## 4.0
a.resize((1,4)) # 修改是**原地**进行的
```

[^1]: https://numpy.org/doc/stable/reference/arrays.ndarray.html
[^2]: https://numpy.org/doc/stable/reference/arrays.ndarray.html#array-methods
[^3]: https://numpy.org/doc/stable/reference/arrays.ndarray.html#array-attributes

```
a
## array([[1., 2., 3., 4.]])
```

矩阵乘法和逐元素乘法通常也很有用。

```
b = np.ones(4).reshape((4,1))
np.dot(b,a) # 矩阵乘法
## array([[1., 2., 3., 4.],
## [1., 2., 3., 4.],
## [1., 2., 3., 4.],
## [1., 2., 3., 4.]])
b @ a # 来自PEP 465的中缀矩阵乘法
## array([[1., 2., 3., 4.],
## [1., 2., 3., 4.],
## [1., 2., 3., 4.],
## [1., 2., 3., 4.]])
a * np.arange(4) # 逐元素乘法
## array([[ 0.,  2.,  6., 12.]])
```

我应该提到，Numpy中也有一个`matrix`类型；然而，本文不描述它，因为更推荐使用Numpy `arrays`（Albon, 2018）。

> 在R和Python中，都有`matrix`类型和`array`类型。在R中，使用`matrixs`比`arrays`更常见，而在Python中则相反！

### 4.2 R 中的 Matrix 和 Array 类

在Python中，为你的“容器”添加一个维度很简单。你继续使用Numpy数组，只需更改`.shape`属性（可能调用`.reshape()`或类似方法）。在R中，一维、二维和三维容器之间有更强的区分。每个都有自己的类。存储相同类型对象的二维容器属于`matrix`类。具有三个或更多维度的容器属于`array`类⁴。在本节中，我将提供

⁴从技术上讲，所有这些容器之间的区别更为微妙。R中的`array`可以有一个、两个或更多维度，它只是一个存储了额外维度属性的向量。此外，二维数组与`matrix`相同。

关于如何使用这两个类的简要介绍。更多信息，请参阅 (Matloff, 2011) 的第 3 章。

> 就像向量一样，矩阵对象不一定必须用于执行矩阵运算。是的，它们要求所有元素都是相同类型，但对存储字符的矩阵对象进行“乘法”运算确实没有意义。

我通常使用 `matrix()` 函数或 `as.matrix()` 函数来创建矩阵对象。在我看来，`matrix()` 是首选。第一个参数明确是一个向量，包含你想要放入矩阵中的所有扁平化数据。另一方面，`as.matrix()` 更灵活；它接受各种 R 对象（例如 data.frames），并尝试根据具体情况决定如何处理它们。换句话说，`as.matrix()` 是一个泛型函数。关于泛型函数的更多信息，请参阅第 14.2.2 节。

关于 `matrix()` 还有其他一些需要记住的事项：`byrow=` 默认为 `FALSE`，并且如果你想要任何不是单列矩阵的东西，你还需要指定 `ncol=` 和/或 `nrow=`。

```r
A <- matrix(1:4)
A
## [,1]
## [1,]    1
## [2,]    2
## [3,]    3
## [4,]    4
matrix(1:4, ncol = 2)
## [,1] [,2]
## [1,]    1    3
## [2,]    2    4
matrix(1:4, ncol = 2, byrow = T)
## [,1] [,2]
## [1,]    1    2
## [2,]    3    4
as.matrix(
  data.frame(
    firstCol = c(1,2,3),
    secondCol = c("a","b","c"))) # 将数字强制转换为字符！
## firstCol secondCol
## [1,] "1"      "a"       
## [2,] "2"      "b"
## [3,] "3"      "c"
dim(A)
## [1] 4 1
nrow(A)
## [1] 4
ncol(A)
## [1] 1
```

`array()` 用于创建数组对象。这种类型比矩阵类型使用得少，但这并不意味着你应该避免学习它。这主要反映了人们喜欢处理什么样的数据集，以及矩阵代数通常比张量代数更容易理解的事实。然而，你无法永远避免处理三维数据集（三维，而不是三列矩阵），特别是如果你在神经影像学或计算机视觉等领域工作。

```r
myArray <- array(rep(1:3, each = 4), dim = c(2,2,3))
myArray
## , , 1
##
## [,1] [,2]
## [1,]    1    1
## [2,]    1    1
##
## , , 2
##
## [,1] [,2]
## [1,]    2    2
## [2,]    2    2
##
## , , 3
##
## [,1] [,2]
## [1,]    3    3
## [2,]    3    3
```

你可以使用 `%*%` 运算符将矩阵对象进行矩阵乘法。如果你在进行这项操作，那么转置运算符（即 `t()`）也会派上用场。你仍然可以使用逐元素（Hadamard）乘法。这是用更熟悉的乘法运算符 `*` 定义的。

```r
# 计算二次型 y'Qy
y <- matrix(c(1,2,3))
Q <- diag(1, 3) # diag() 获取和设置对角矩阵
t(y) %*% Q %*% y
## [,1]
## [1,]   14
```

有时你需要访问或修改 `matrix` 对象的单个元素。你可以使用熟悉的 `[` 和 `[<-` 运算符来完成此操作。这里是一个设置示例。你不需要担心这里会强制转换为不同的类型。

```r
Qcopy <- Q
Qcopy[1,1] <- 3
Qcopy[2,2] <- 4
Qcopy
## [,1] [,2] [,3]
## [1,]    3    0    0
## [2,]    0    4    0
## [3,]    0    0    1
```

以下是一些提取示例。请注意，如果可能，`[` 会将 `matrix` 强制转换为向量。如果你希望避免这种情况，可以指定 `drop=FALSE`。

```r
Q
## [,1] [,2] [,3]
## [1,]    1    0    0
## [2,]    0    1    0
## [3,]    0    0    1
Q[1,1]
## [1] 1
Q[2,]
## [1] 0 1 0
Q[2,,drop=FALSE]
## [,1] [,2] [,3]
## [1,]    0    1    0
class(Q)
## [1] "matrix" "array"
class(Q[2,])
## [1] "numeric"
class(Q[2,,drop=FALSE])
## [1] "matrix" "array"
row(Q) > 1
## [,1]  [,2]  [,3]
## [1,] FALSE FALSE FALSE
## [2,]  TRUE  TRUE  TRUE
## [3,]  TRUE  TRUE  TRUE
Q[row(Q) > 1] # 按列顺序
## [1] 0 0 1 0 0 1
```

还有其他函数可以以更有趣的方式操作一个或多个矩阵对象，但其中大部分将在未来的章节中介绍。例如，我们将在第 15 节描述 `apply()` 如何与矩阵一起工作，并在第 12 节讨论以不同方式组合矩阵对象。

## 4.3 练习

### 4.3.1 R 问题

1. 考虑以下数据集。设 $N = 20$ 为行数。对于 $i = 1, \dots, N$，定义 $\mathbf{x}_i \in \mathbb{R}^4$ 为第 $i$ 行的数据。

```r
d <- matrix(c(
  -1.1585476,  0.06059602, -1.854421163,  1.62855626,
   0.5619835,  0.74857327, -0.830973409,  0.38432716,
  -1.6949202,  1.24726626,  0.068601035, -0.32505127,
   2.8260260, -0.68567999, -0.109012111, -0.59738648,
  -0.3128249, -0.21192009, -0.317923437, -1.60813901,
   0.3830597,  0.68000706,  0.787044622,  0.13872087,
  -0.2381630,  1.02531172, -0.606091651,  1.80442260,
   1.5429671, -0.05174198, -1.950780046, -0.87716787,
  -0.5927925, -0.40566883, -0.309193162,  1.25575250,
  -0.8970403, -0.10111751,  1.555160257, -0.54434356,
   2.4060504, -0.08199934, -0.472715155,  0.25254794,
  -1.0145770, -0.83132666, -0.009597552, -1.71378699,
  -0.3590219,  0.84127504,  0.062052945, -1.00587841,
  -0.1335952, -0.02769315, -0.102229046, -1.08526057,
   0.1641571, -0.08308289, -0.711009361,  0.06809487,
   2.2450975,  0.32619749,  1.280665384,  1.75090469,
   1.2147885,  0.10720830, -2.018215962,  0.34602861,
   0.7309219, -0.60083707, -1.007344145, -1.77345958,
   0.1791807, -0.49500051,  0.402840566,  0.60532646,
   1.0454594,  1.09878293,  2.784986486, -0.22579848), ncol = 4)
```

对于以下问题，请确保仅使用转置函数 `t()`、矩阵乘法（即 `%*%`）和标量乘法/除法。你可以在交互模式下使用其他函数来检查你的工作，但请不要在提交的代码中使用它们。

a) 计算样本均值 $\bar{\mathbf{x}} = \frac{1}{N} \sum_{i=1}^N \mathbf{x}_i$。使用 `colMeans()` 检查你的工作，**但不要在提交的代码中使用该函数**。将其赋值给变量 `xbar`。确保它是一个 $4 \times 1$ 的矩阵对象。

b) 计算以下数据的 $4 \times 4$ 样本协方差。将变量命名为 `mySampCov`，并确保它也是一个矩阵对象。**你可以使用 `cov()` 来检查你的工作，但不要在提交的代码中使用它。** 样本协方差的公式为

$$\frac{1}{N-1} \sum_{i=1}^N (\mathbf{x}_i - \bar{\mathbf{x}})(\mathbf{x}_i - \bar{\mathbf{x}})^\top \qquad (4.1)$$

2. 创建一个名为 `P` 的矩阵，它有 100 行、100 列，所有元素非负，每个对角线元素为 1/10，并且所有行的和为 1。这个矩阵被称为**随机矩阵**，它描述了马尔可夫链如何随时间随机移动。

3. 创建一个名为 `X` 的矩阵，它有一千行、四列，每个元素设置为 0 或 1，第一列全部设置为 1，第二列在第二个 250 个元素中设置为 1，其他位置为 0，第三列在第三个 250 个位置设置为 1，其他位置为 0，第四列在最后 250 个位置设置为 1，其他位置为 0。换句话说，它看起来像这样

$$\begin{bmatrix} \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{1}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} & \mathbf{1}_{250} \end{bmatrix} \quad (4.2)$$

其中 $\mathbf{1}_{250}$ 和 $\mathbf{0}_{250}$ 是长度为 250 的列向量，其所有元素分别设置为 1 或 0。

a) 计算**投影（或帽子）矩阵** $\mathbf{H} := \mathbf{X}(\mathbf{X}^\top \mathbf{X})^{-1} \mathbf{X}^\top$。将其设为矩阵并命名为 $\mathbf{H}$。

b) 随机向量的**可交换**协方差矩阵是一个具有所有相同方差和所有相同协方差的协方差矩阵。换句话说，它有两个唯一的元素：对角线元素应该相同，非对角线元素也应该相同。在 R 中，生成十个 $100 \times 100$ 的**可交换**协方差矩阵，每个矩阵的方差为 2，可能的协方差取值为集合 0, .01, .02, ..., .09 中的值。将这十个协方差矩阵存储在一个三维数组中。第一个索引应该是每个矩阵的行索引，第二个索引应该是每个矩阵的列索引，第三个索引应该是“层”或“切片”，表示你是 10 个矩阵中的哪一个。将此数组命名为 `myCovMats`。

c) 在 R 中，生成一百个 $10 \times 10$ 的**可交换**协方差矩阵，每个矩阵的方差为 2，可能的协方差取值为集合 0, 0.0009090909, ..., 0.0890909091, .09 中的值。将这 100 个协方差矩阵存储在一个三维数组中。第一个索引应该是每个矩阵的行索引，第二个索引应该是每个矩阵的列索引，第三个索引应该是“层”或“切片”，表示你是 100 个矩阵中的哪一个。将此数组命名为 `myCovMats2`。

### 4.3.2 Python 问题

1. 设 $\mathbf{X}$ 是一个 $n \times 1$ 的随机向量。如果其概率密度函数可以写成

$$f(\mathbf{x}; \mathbf{m}, \mathbf{C}) = (2\pi)^{-n/2} \det(\mathbf{C})^{-1/2} \exp\left[-\frac{1}{2}(\mathbf{x} - \mathbf{m})^\top \mathbf{C}^{-1} (\mathbf{x} - \mathbf{m})\right] \quad (4.3)$$

则它具有均值向量为 $\mathbf{m}$、协方差矩阵为正定矩阵 $\mathbf{C}$ 的多元正态分布。

## 4.3 练习

评估此密度时应谨慎进行。没有一种函数在所有情况下都是最优的。以下是一些需要快速考虑的事项。

-   使用 `np.linalg.solve` 或 `np.linalg.inv` 对非常大的矩阵求逆，如果协方差矩阵是高维的，会变得非常慢。如果你对协方差矩阵的结构有特殊假设，请利用它！同时，了解尝试对不可逆矩阵求逆时会发生什么也是个好主意。例如，你能依赖抛出错误吗，还是会返回一个错误的答案？
-   回顾上一个实验，对接近 $-\infty$ 的数字进行指数运算存在数值下溢的风险。最好优先评估对数密度（以 $e$ 为底，即自然对数）。还有一些特殊函数可以评估对数行列式，它们也不太可能发生下溢/溢出！

完成以下问题。**在你的提交中不要使用预制函数，如 `scipy.stats.norm` 和 `scipy.stats.multivariate_normal`**，但你可以用它们来检查你的工作。只使用“标准”函数和 Numpy n 维数组。使用以下 **x** 和 **m** 的定义：

```
import numpy as np
x = np.array([1.1, .9, 1.0]).reshape((3,1))
m = np.ones(3).reshape((3,1))
```

a) 设 $\mathbf{C} = \begin{bmatrix} 10 & 0 & 0 \\ 0 & 10 & 0 \\ 0 & 0 & 10 \end{bmatrix}$。评估并将对数密度赋值给一个名为 `log_dens1` 的浮点数。你能不为 $\mathbf{C}$ 定义一个 numpy 数组就完成这个吗？

b) 设 $\mathbf{C} = \begin{bmatrix} 10 & 0 & 0 \\ 0 & 11 & 0 \\ 0 & 0 & 12 \end{bmatrix}$。评估并将对数密度赋值给一个名为 `log_dens2` 的浮点数。你能不为 $\mathbf{C}$ 定义一个 numpy 数组就完成这个吗？

c) 设 $\mathbf{C} = \begin{bmatrix} 10 & -.9 & -.9 \\ -.9 & 11 & -.9 \\ -.9 & -.9 & 12 \end{bmatrix}$。评估并将对数密度赋值给一个名为 `log_dens3` 的浮点数。你能不为 $\mathbf{C}$ 定义一个 numpy 数组就完成这个吗？

2. 考虑这个来自 (Cortez et al., 2009) 并由 (Dua and Graff, 2017) 托管的葡萄酒数据集$^{10}$。使用以下代码读取它。注意你可能需要先使用 `os.chdir()`。

```
import pandas as pd
d = pd.read_csv("winequality-red.csv", sep = ";")
d.head()
```

a) 通过移除“quality”列，并从每个元素中减去列均值来创建**设计矩阵**（数学上记为 $\mathbf{X}$）。将变量命名为 `x`，并确保它是一个 Numpy ndarray，而不是 Pandas DataFrame。

b) 计算 $\mathbf{X}^\top \mathbf{X}$ 的**谱分解**。换句话说，找到“特殊”$^{11}$ 矩阵 $\mathbf{V}$ 和 $\Lambda$，使得 $\mathbf{X}^\top \mathbf{X} = \mathbf{V} \Lambda \mathbf{V}^\top$。注意，*特征向量*存储在矩阵 $\mathbf{V} := [\mathbf{V}_1 \cdots \mathbf{V}_{11}]$ 的列中，标量*特征值*存储为对角元素 $\Lambda = \text{diag}(\lambda_1, \dots, \lambda_{11})$。将特征向量存储在名为 `eig_vecs` 的 ndarray 中，将特征值存储在名为 `eig_vals` 的 Numpy 数组中。提示：使用 `np.linalg.eig()`$^{12}$。另外，如果你的线性代数知识有些生疏，不必太担心回忆特征向量和特征值是什么。

c) 计算 $\mathbf{X}$ 的**奇异值分解**。换句话说，找到“特殊”$^{13}$ 矩阵 $\mathbf{U}$、$\Sigma$ 和 $\mathbf{V}$，使得 $\mathbf{X} = \mathbf{U} \Sigma \mathbf{V}^\top$。使用 `np.linalg.svd()`$^{14}$，不必太担心数学细节。这两种分解是相关的。如果你做得正确，两个 $\mathbf{V}$ 矩阵应该是相同的，$\Sigma$ 的元素应该是 $\Lambda$ 元素的平方根。将特征向量作为列存储在名为 `eig_vecs_v2` 的 ndarray 中，将奇异值（$\Sigma$ 的对角元素）存储在名为 `sing_vals` 的 Numpy 数组中。

d) 计算**第一主成分**向量，并将其命名为 `first_pc_v1`。数学公式是 $\mathbf{XU}_1$，其中 $\mathbf{U}_1$ 是与最大特征值 $\lambda_1$ 相关的特征向量。这可以被认为是，从某种意义上说，通过平均所有其他预测变量可以创建的最具信息量的预测变量。

# 5 R 的列表与 Python 的列表和字典

当你需要将元素存储在容器中，但无法保证这些元素都具有相同的类型，或者无法保证它们都具有相同的大小时，那么你需要 R 中的 `list`。在 Python 中，你可能需要 `list` 或 `dict`（字典的缩写）(Lutz, 2013)。

## 5.1 R 中的列表

列表是 R 中最灵活的数据类型之一。你可以通过多种不同的方式访问单个元素，每个元素可以具有不同的大小，并且每个元素可以是不同的类型。

```
myList <- list(c(1,2,3), "May 5th, 2021", c(TRUE, TRUE, FALSE))
myList[1] # 长度为1的列表；第一个元素是长度为3的向量
## [[1]]
## [1] 1 2 3
myList[[1]] # 长度为3的向量
## [1] 1 2 3
```

如果你想提取一个元素，你需要决定是使用单方括号还是双方括号。前者返回一个 `list`，而后者返回单个元素的类型。

你还可以为列表的元素命名。这可以使代码更具可读性。要了解原因，请查看下面使用一些汽车数据 (sas, 2021) 的示例。`lm()` 函数估计一个线性回归模型。它返回一个包含许多组件的 `list`。

```
dataSet <- read.csv("data/cars.csv")
results <- lm(log(Horsepower) ~ Type, data = dataSet)
length(results)
## [1] 13
```

```
# names(results) # 尝试这个 <-
results$contrasts
## $Type
## [1] "contr.treatment"
results['rank']
## $rank
## [1] 6
```

> results 是一个列表（因为 is.list(results) 返回 TRUE），但更具体地说，它是一个类为 lm 的 S3 对象。如果你不知道这是什么意思，不用担心！S3 类将在后面的章节中更详细地讨论。为什么这很重要？首先，我提到它是为了让你在输入 class(results) 并看到 lm 而不是 list 时不会感到困惑。其次，lm() 的作者编写了将结果作为“花式列表”返回的代码，这一事实表明他们鼓励另一种访问结果元素的方式：使用专门的函数！例如，你可以使用 residuals(results)、coefficients(results) 和 fitted.values(results)。这些函数并非适用于 R 中的所有列表，但当它们适用时（仅适用于 lm 和 glm 对象），你可以确信你正在编写 lm() 作者所鼓励的那种代码。

## 5.2 Python 中的列表

Python 列表¹ 也非常灵活。在 Python 中访问和修改列表元素的选择较少——你最终很可能会使用方括号运算符。元素可以具有不同的大小和类型，就像 R 的列表一样。

然而，与 R 不同的是，你不能为列表的元素命名。如果你想要一个允许你按名称访问元素的容器，请查看 Python 字典²（参见第 5.3 节）或 Pandas 的 Series 对象（参见第 3.2 节）。

从下面的例子中，你可以看到我们已经接触过列表了。我们一直在用它们来构建 Numpy 数组。

```
import numpy as np
another_list = [np.array([1,2,3]), "May 5th, 2021", True, [42,42]]
another_list[2]
## True
another_list[2] = 100
another_list
## [array([1, 2, 3]), 'May 5th, 2021', 100, [42, 42]]
```

Python 列表附带了方法³，这可能会派上用场。

```
another_list
## [array([1, 2, 3]), 'May 5th, 2021', 100, [42, 42]]
another_list.append('new element')
another_list
## [array([1, 2, 3]), 'May 5th, 2021', 100, [42, 42], 'new element']
```

创建列表可以像上面那样使用方括号运算符完成。它们也可以使用 `list()` 函数创建，以及通过创建*列表推导式*来创建。列表推导式在 [第 11.2 节](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists) 中有更详细的讨论。

```
my_list = list(('a','b','c')) # 将元组转换为列表
your_list = [i**2 for i in range(3)] # 列表推导式
my_list
## ['a', 'b', 'c']
your_list
## [0, 1, 4]
```

上面的代码引用了一种在本文中没有广泛讨论的类型：元组⁴。

## 5.3 Python 中的字典

Python 中的**字典**⁵ 提供了一个键值对的容器。键是*唯一的*，并且必须是*不可变的*。字符串是最常见的键类型，但也可以使用整数。

---
¹ https://docs.python.org/3/library/stdtypes.html#lists
² https://docs.python.org/3/library/stdtypes.html#mapping-types-dict
³ https://docs.python.org/3/tutorial/datastructures.html#more-on-lists
⁴ https://docs.python.org/3.3/library/stdtypes.html?highlight=tuple#tuple
⁵ https://docs.python.org/3/tutorial/datastructures.html#dictionaries
¹⁰ https://archive.ics.uci.edu/ml/datasets/Wine+Quality
¹¹ https://en.wikipedia.org/wiki/Eigendecomposition_of_a_matrix
¹² https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html
¹³ https://en.wikipedia.org/wiki/Singular_value_decomposition
¹⁴ https://numpy.org/doc/stable/reference/generated/numpy.linalg.svd.html

这是一个使用花括号（即 `{}`）创建字典的示例。该字典存储了几种流行加密货币的当前价格。使用方括号运算符（即 `[]`）可以通过键访问单个元素的值，而使用 `del` 关键字可以删除元素。

```python
crypto_prices = {'BTC': 38657.14, 'ETH': 2386.54, 'DOGE': .308122}
crypto_prices['DOGE'] # 获取狗狗币的当前价格
## 0.308122
del crypto_prices['BTC'] # 移除比特币的当前价格
crypto_prices.keys()
## dict_keys(['ETH', 'DOGE'])
crypto_prices.values()
## dict_values([2386.54, 0.308122])
```

你也可以使用**字典推导式**来创建字典。就像列表推导式一样，这些内容将在[第 11.2 节](Section 11.2)中更详细地讨论。

```python
incr_cryptos = {key:val*1.1 for (key,val) in crypto_prices.items()}
incr_cryptos
## {'ETH': 2625.194, 'DOGE': 0.3389342}
```

就个人而言，我使用字典不如列表频繁。如果我有一个字典，我通常会将其转换为 Pandas 数据框（关于数据框的更多信息，请参见[第 8.2 节](Section 8.2)）。

```python
import pandas as pd
a_dict = { 'col1': [1,2,3], 'col2' : ['a','b','c']}
df_from_dict = pd.DataFrame(a_dict)
df_from_dict
## col1 col2
## 0     1    a
## 1     2    b
## 2     3    c
```

## 5.4 练习

### 5.4.1 R 问题

1.  考虑由 (Dua and Graff, 2017) 托管的数据集 "adult.data"、"car.data"、"hungarian.data"、"iris.data"、"long-beach-va.data" 和 "switzerland.data" (Janosi et al., 1988), (Fisher, 1988), (mis, 1996) and (mis, 1997)。读取所有这些数据并将它们全部存储为一个 data.frame 列表。将该列表命名为 listDfs。

2.  以下是 R 中的两个列表：

```r
l1 <- list(first="a", second=1)
l2 <- list(first=c(1,2,3), second = "statistics")
```

- a) 创建一个新列表，将上述两个列表“合并在一起”。它必须长度为 4，每个元素是 `l1` 和 `l2` 中的一个元素。将此列表命名为 `l3`。确保删除这四个元素的所有“标签”或“名称”。
- b) 将 `l3` 的第三个元素提取为一个长度为 1 的列表，并将其赋值给名称 `l4`。
- c) 将 `l3` 的第三个元素提取为一个向量，并将其赋值给名称 `v1`。

### 5.4.2 Python 问题

1.  使用 `pd.read_csv()` 读取 `car.data`，并使用 DataFrame 方法将其转换为字典。将你的答案存储为 `car_dict`。

2.  以下是 Python 中的两个字典：

```python
d1 = { "first" : "a", "second" : 1}
d2 = { "first" : [1,2,3], "second" : "statistics"}
```

- a) 创建一个新的 `list`，将上述两个 `dict` “合并在一起”（为什么不能是另一个 `dict`？）。它必须长度为 4，每个值是 `d1` 和 `d2` 中的一个值。将此列表命名为 `my_list`。
- b) 使用列表推导式创建一个名为 `special_list` 的列表，包含从零开始，到（包括）一百万的所有数字，但不包括能被任何小于七的质数整除的数字。
- c) 将上述列表中所有元素的平均值赋值给变量 `special_ave`。

## 6 函数

本文已经涵盖了如何*使用*预制的函数。至少我们已经讨论了如何以一次性的方式使用它们——只需写出函数的名称，在该名称后写一些括号，然后在两个括号之间以逗号分隔的方式插入任何必要的参数。这在 R 和 Python 中都是这样工作的。

在本节中，我们将看看如何*定义*我们自己的函数。这不仅将帮助我们理解预制函数，而且如果我们需要一些尚未提供的额外功能，它也将非常有用。

编写我们自己的函数对于“打包”计算也很有用。其效用很快就会显现出来。考虑估计回归模型的任务。如果你有一个函数执行所有必要的计算，那么

- 你可以在不必考虑底层细节或自己编写任何代码的情况下估计模型，并且
- 你可以在任何项目中对任何数据集拟合任何模型时重复使用此函数。

### 6.1 定义 R 函数

要在 R 中创建一个函数，我们需要另一个名为 `function()` 的函数。我们以与在 R 中为任何其他变量命名相同的方式，使用赋值运算符 `<-` 为 `function()` 的输出命名。这是一个名为 `addOne()` 的示例函数。这里 `myInput` 是一个占位符，指的是函数用户最终插入的任何内容。

```r
addOne <- function(myInput){  # 定义函数
  myOutput <- myInput + 1
  return(myOutput)
}
addOne(41) # 调用/使用函数
## [1] 42
```

在定义下方，使用输入 41 调用该函数。当发生这种情况时，会发生以下事件序列：

- 值 41 被赋值给 `myInput`
- `myOutput` 被赋予值 42
- `myOutput`（即 42）从函数返回
- 临时变量 `myInput` 和 `myOutput` 被销毁。

我们得到了想要的答案，并且所有不必要的中间变量在不再需要后都被清理并丢弃。

> 如果你有兴趣编写一个函数，我建议你首先在函数外部编写逻辑。这个初始代码将更容易调试，因为你的临时变量在获得最终结果后不会被销毁。一旦你对工作代码感到满意，你可以将逻辑复制并粘贴到函数定义中，并将永久变量替换为函数输入，如上面的 `myInput`。

### 6.2 定义 Python 函数

要在 Python 中创建一个函数，我们使用 `def` 语句（而不是 R 中的 `function()` 函数）。接下来是函数的期望名称。之后是形式参数，以逗号分隔在括号内，就像在 R 中一样。

在 Python 中定义函数稍微简洁一些。没有像 R 中那样的赋值运算符，没有花括号，并且 `return` 不像在 R 中那样是一个函数，所以不需要在它后面使用括号。不过，有一个语法上的增加——我们需要在定义的第一行末尾加上一个冒号（`:`）。

这是一个名为 `add_one()` 的示例函数。

```python
def add_one(my_input):  # 定义函数
    my_output = my_input + 1
    return my_output
add_one(41) # 调用/使用函数
## 42
```

在定义下方，使用输入 41 调用该函数。当发生这种情况时，会发生以下事件序列：

- 值 41 被赋值给 `my_input`
- `my_output` 被赋予值 42
- `my_output`（即 42）从函数返回
- 临时变量 `my_input` 和 `my_output` 被销毁。

我们得到了想要的答案，并且所有不必要的中间变量在不再需要后都被清理并丢弃。

### 6.3 关于 R 用户定义函数的更多细节

从技术上讲，在 R 中，函数被定义为捆绑在一起的三样东西¹：

1.  一个**形式参数列表**（也称为 *formals*），
2.  一个**函数体**，以及
3.  一个**父环境**。

*形式参数列表*正如其名。它是函数接受的参数列表。你可以使用 `formals()` 函数访问函数的形式参数列表。请注意，它不是用户将要插入的*实际*参数——这在函数创建时是不可知的。

这是另一个函数，它接受一个名为 `whichNumber` 的参数，该参数有一个**默认参数**值 1。如果函数的调用者没有指定她想向 `myInput` 添加什么，`addNumber()` 将使用 1 作为默认值。这个默认值出现在 `formals(addNumber)` 的输出中。

```r
addNumber <- function(myInput, whichNumber = 1){
  myOutput <- myInput + whichNumber
  return(myOutput)
}
addNumber(3) # 这里用户没有提供第二个参数
## [1] 4
formals(addNumber)
## $myInput
##
##
## $whichNumber
## [1] 1
```

函数的*函数体*也正如其名。它是函数执行的工作。你可以使用 `body()` 函数访问函数的函数体。

```r
addNumber <- function(myInput, whichNumber = 1){
  myOutput <- myInput + whichNumber
  return(myOutput)
}
body(addNumber)
## {
## myOutput <- myInput + whichNumber
## return(myOutput)
## }
```

你创建的每个函数也有一个*父环境*<sup>2</sup>。你可以使用 `environment()` 函数获取/设置它。环境帮助函数知道它被允许使用哪些变量以及如何使用它们。函数的父环境是函数被*创建*的地方，它包含函数体之外函数也可以使用的变量。函数可以使用哪些变量的规则称为*作用域*。当你在 R 中创建函数时，你主要使用**词法作用域**。这将在[第 6.5 节](#section-6.5)中更详细地讨论。

> 关于环境，本文没有提供更多信息。例如，用户定义的函数还与绑定、执行和调用环境相关联<sup>a</sup>，并且环境用于创建包命名空间，当两个包各自有一个同名函数时，这很重要。

<sup>a</sup>http://adv-r.had.co.nz/Environments.html#function-envs

<sup>2</sup>原始函数是不包含 R 代码并在 C 中内部实现的函数。这些是 R 中唯一没有父环境的函数类型。

## 6.4 关于 Python 用户自定义函数的更多细节

大致上，Python 函数与 R 函数拥有相同的部分。它们有一个**形式参数列表**、一个函数体，并且会创建一些命名空间³，这些命名空间有助于组织函数可以访问哪些变量，以及哪些代码片段可以调用这个新函数。命名空间仅仅是一个“从名称到对象的映射”。

这三个概念与 R 中的概念类似。只是名称有时略有不同，组织方式也不完全相同。要访问这些信息，你需要访问函数的*特殊属性*。Python 中的用户自定义函数附带了很多信息。如果你想查看所有信息，可以访问这个文档页面⁴。

例如，让我们尝试找出下面用户自定义函数的*形式参数列表*。这再次说明，它是函数所接受的输入的集合。就像在 R 中一样，这不是用户将要填入的*实际*参数——在函数创建时这是不可知的。⁵ 这里我们有另一个名为 `add_number()` 的函数，它接受一个参数 `which_number`，并带有一个默认参数值 1。

```python
def add_number(my_input, which_number = 1): # define a function
    my_output = my_input + which_number
    return my_output
add_number(3) # no second argument being provided by the user here
## 4
add_number.__code__.co_varnames # note this also contains *my_output*
## ('my_input', 'which_number', 'my_output')
add_number.__defaults__
## (1,)
```

`__code__` 属性提供了更多信息。要查看其所有内容的名称列表，你可以使用 `dir(add_number.__code__)`。

> ³https://docs.python.org/3/tutorial/classes.html#python-scopes-and-namespaces
> ⁴https://docs.python.org/3/reference/datamodel.html#objects-values-and-types
> ⁵你可能已经注意到 Python 使用了两个不同的词来避免混淆。与 R 不同，Python 使用“parameter”（而不是“argument”）来指代函数接受的输入，而用“arguments”来指代用户填入的具体值。

> 如果 `add_number.__code__` 这个表示法看起来很奇怪，请不要担心。点（.）运算符将在未来关于*面向对象编程*的章节中变得更加清晰。目前，只需将 `__code__` 视为一个*属于* `add_number` 的对象。属于其他对象的对象在 Python 中被称为**属性**。点运算符帮助我们访问其他对象*内部*的属性。它也帮助我们访问那些我们 `import` 到脚本中的模块所拥有的对象。

## 6.5 R 中的函数作用域

R 使用**词法作用域**。这意味着，在 R 中，

1.  函数可以使用在自身内部定义的*局部*变量，
2.  函数可以使用在函数*定义*所在的环境中定义的*全局*变量，
3.  函数*不一定*能使用在函数*调用*所在的环境中定义的*全局*变量，以及
4.  如果存在名称冲突，函数会优先使用*局部*变量而非*全局*变量。

第一个特性是显而易见的。第二和第三个特性需要区分。考虑下面的代码。`sillyFunction()` 可以访问 `a`，因为 `sillyFunction()` 和 `a` 是在同一个地方定义的。

```r
a <- 3
sillyFunction <- function(){
  return(a + 20)
}
environment(sillyFunction) # the env. it was defined in contains a
## <environment: R_GlobalEnv>
sillyFunction()
## [1] 23
```

另一方面，下面的例子将无法工作，因为 `a` 和 `anotherSillyFunc()` 不是在同一个地方定义的。调用函数与定义函数是不同的。

```r
anotherSillyFunc <- function(){
  return(a + 20)
}
highLevelFunc <- function(){
  a <- 99
  # this isn't the global environment anotherSillyFunc() was defined in
  cat("environment inside highLevelFunc(): ", environment())
  anotherSillyFunc()
}
```

最后，这里演示了一个函数优先选择一个 `a` 而非另一个的例子。当 `sillyFunction()` 尝试访问 `a` 时，它首先在自己的函数体内查找，因此使用了最内层的那个。另一方面，`print(a)` 显示 3，即全局变量。

```r
a <- 3
sillyFunction <- function(){
  a <- 20
  return(a + 20)
}
sillyFunction()
## [1] 40
print(a)
## [1] 3
```

如果你在函数内部创建函数，同样的概念也适用。内部函数 `innerFunc()` 会“由内向外”查找变量，但仅限于它被定义的位置。

下面我们调用 `outerFunc()`，它接着调用 `innerFunc()`。`innerFunc()` 可以引用变量 `b`，因为它位于 `innerFunc()` 被创建的同一环境中。有趣的是，`innerFunc()` 也可以引用变量 `a`，因为该变量被 `outerFunc()` 捕获，而 `outerFunc()` 提供了对 `innerFunc()` 的访问。

```r
a <- "outside both"
outerFunc <- function(){
  b <- "inside one"
  innerFunc <- function(){
    print(a)
    print(b)
    }
    return(innerFunc())
}
outerFunc()
## [1] "outside both"
## [1] "inside one"
```

这是另一个有趣的例子。如果我们要求 `outerFunc()` 返回函数 `innerFunc()`（而不是 `innerFunc()` 的返回对象……函数也是对象！），那么我们可能会惊讶地发现 `innerFunc()` 仍然可以成功引用 `b`，即使它在*调用环境*中不存在。但不要惊讶！重要的是函数*创建*时可用的内容。

```r
outerFuncV2 <- function(){
    b <- "inside one"
    innerFunc <- function(){
        print(b)
    }
    return(innerFunc) # note the missing inner parentheses!
}
myFunc <- outerFuncV2() # get a new function
ls(environment(myFunc)) # list all data attached to this function
## [1] "b"          "innerFunc"
myFunc()
## [1] "inside one"
```

当我们创建返回其他函数的函数时，我们一直在使用这个特性。这在[第 15 章](#chapter-15)中有更详细的讨论。在上面的例子中，`outerFuncV2()`，这个返回另一个函数的函数，被称为*函数工厂*。

> 有时人们会将 R 的函数称为**闭包**，以强调它们从创建它们的父环境中捕获变量，强调它们与之捆绑的数据。

## 6.6 Python 中的函数作用域

Python 与 R 一样使用**词法作用域**。这意味着，在 Python 中，

1.  函数可以使用在自身内部定义的*局部*变量，
2.  函数在存在名称冲突时，对使用哪个变量有一个优先顺序，以及
3.  函数有时可以使用在其外部定义的变量，但这种能力取决于函数和变量*定义*的位置，而不是函数*调用*的位置。

关于特性（2）和（3），有一个著名的首字母缩写词描述了 Python 在查找和选择变量时遵循的规则：**LEGB**。

-   L：局部（Local），
-   E：嵌套（Enclosing），
-   G：全局（Global），以及
-   B：内置（Built-in）。

Python 函数将按照这个顺序在这些命名空间中搜索变量。⁶

“局部”指的是在函数块内部定义的变量。下面的函数使用了局部的 `a` 而非全局的。

```python
a = 3
def silly_function():
    a = 22 # local a
    print("local variables are ", locals())
    return a + 20
silly_function()
## local variables are  {'a': 22}
## 42
silly_function.__code__.co_nlocals # number of local variables
## 1
silly_function.__code__.co_varnames # names of local variables
## ('a',)
```

> ⁶函数并不是唯一拥有自己命名空间的东西。类也有。⁷ 关于类的更多信息在[第 14 章](https://docs.python.org/3/tutorial/classes.html#a-first-look-at-classes)中提供。

“嵌套”指的是在嵌套命名空间中定义的变量，但不是全局命名空间。这些变量有时被称为**自由变量**。在下面的例子中，`inner_func()` 没有局部的 `a` 变量，但有一个全局的，以及一个在嵌套命名空间中的。`inner_func()` 选择了嵌套命名空间中的那个。此外，`inner_func()` 有自己的 `a` 副本可以使用，即使在调用 `outer_func()` 完成后 `a` 最初被销毁了。

```python
a = "outside both"
def outer_func():
    a = "inside one"
    def inner_func():
        print(a)
    return inner_func
my_new_func = outer_func()
my_new_func()
## inside one
my_new_func.__code__.co_freevars
## ('a',)
```

“全局”作用域包含在模块级命名空间中定义的变量。如果下面示例中的代码是你的整个脚本，那么 `a` 将是一个全局变量。

```python
a = "outside both"
def outer_func():
    b = "inside one"
    def inner_func():
        print(a)
    inner_func()
outer_func()
## outside both
```

就像在 R 中一样，Python 函数**不一定**能在函数*调用*的位置找到变量。例如，这里有一些模仿上面 R 示例的代码。`a` 和 `b` 都可以从 `inner_func()` 内部访问。这是由于 LEGB 规则。

然而，如果我们开始在另一个函数内部使用 `outer_func()`，即在另一个函数中*调用*它，而它是在其他地方*定义*的，那么它就无法访问调用点的变量。你可能会惊讶于以下代码的功能。它会打印出正确的字符串："this is the a I want to use now!" 吗？不会！

```
a = "outside both"
def outer_func():
    b = "inside one"
    def inner_func():
        print(a)
        print(b)
    return inner_func()
def third_func():
    a = "this is the a I want to use now!"
    outer_func()
third_func()
```

```
## outside both
## inside one
```

如果你觉得你理解了词法作用域，很好！那么你应该准备好迎接[第15章](Chapter 15)了。如果没有，那就继续用例子练习吧。如果不理解R和Python共享的作用域规则，编写自己的函数会持续地感觉比实际更困难。

## 6.7 修改函数的参数

我们能否/是否应该修改函数的参数？拥有这种灵活性听起来很有力量；然而，不建议这样做，因为它使程序更容易理解。

### 6.7.1 R中的按值传递

在R中，函数*很难*修改其参数之一。<sup>8</sup> 考虑以下代码。

```
a <- 1
f <- function(arg){
  arg <- 2 # 修改的是一个临时变量，而不是a
  return(arg)
}
print(f(a))
## [1] 2
print(a)
## [1] 1
```

<sup>8</sup>存在一些例外情况，但通常如此。

函数`f`有一个名为`arg`的参数。当执行`f(a)`时，修改的是`a`的一个*副本*。当一个函数在其主体内部构建所有输入变量的副本时，这被称为**按值传递**语义。这个副本是一个临时的中间值，仅作为函数产生返回值2的起点。

`arg`本可以被命名为`a`，行为将是相同的。然而，给这两个事物不同的名称有助于提醒你和其他人，R会复制其参数。

仍然可以修改`a`，但我不建议这样做。我将在[6.7小节](#subsection-6.7)中进一步讨论这一点。

### 6.7.2 Python中的按赋值传递

在Python中，情况更为复杂。Python函数具有**按赋值传递**语义。这是Python非常独特的一点。这意味着你修改函数参数的能力取决于

- 参数的类型是什么，以及
- 你试图对它做什么。

我们将先看一些例子，然后解释为什么它会这样工作。这是一些与上面例子类似的代码。

```
a = 1
def f(arg):
    arg = 2
    return arg
print(f(a))
## 2
print(a)
## 1
```

在这种情况下，a没有被修改。那是因为a是一个int。在Python中，int是**不可变的**，这意味着它们的值<sup>9</sup>在创建后无法更改，无论是在函数作用域内还是外部。然而，考虑当a是一个列表的情况，列表是一个**可变**类型。可变类型是指其值在创建后可以更改的类型。

```
a = [999]
def f(arg):
    arg[0] = 2
    return arg

print(f(a))
## [2]
print(a) # 不再是 [999] 了！
## [2]
```

在这种情况下，a*确实*被修改了。在函数*内部*修改参数的值会影响函数外部该变量的更改。

准备好感到困惑了吗？这是一个棘手的第三个例子。如果我们接收一个列表，但试图用它做其他事情，会发生什么？

```
a = [999]
def f(arg):
    arg = [2]
    return arg

print(f(a))
## [2]
print(a) # 这次没有改变 :(
## [999]
```

这次a在全局作用域中没有永久改变。为什么会这样？我以为列表是可变的！

这一切背后的原因甚至与函数本身无关。相反，它与Python如何管理对象、值和类型<sup>10</sup>有关。它也与赋值期间发生的事情<sup>11</sup>有关。

<sup>9</sup> https://docs.python.org/3/reference/datamodel.html#objects-values-and-types
<sup>10</sup> https://docs.python.org/3/reference/datamodel.html#objects-values-and-types
<sup>11</sup> https://docs.python.org/3/reference/executionmodel.html#naming-and-binding

让我们重新审视上面的代码，但将所有内容都放在函数外部。Python是按赋值传递的，所以我们需要做的就是理解赋值是如何工作的。从不可变的`int`例子开始，我们有以下内容。

```
# 旧代码：
# a = 1
# def f(arg):
# arg = 2
# return arg
a = 1    # 仍然在全局作用域中完成
arg = a  # arg 是一个绑定到对象 a 所引用的对象的名称
arg = 2  # arg 是一个绑定到对象 2 的名称
print(arg is a)
## False
print(id(a), id(arg)) # 不同！
## 139835665388896 139835665388928
print(a)
## 1
```

> `id()`<sup>a</sup> 函数返回对象的**标识**，这有点像它的内存地址。对象的标识是唯一且恒定的。如果两个变量，比如`a`和`b`，具有相同的标识，`a is b`的求值结果将是`True`。否则，它将求值为`False`。

<sup>a</sup>https://docs.python.org/3/library/functions.html#id

在第一行，*名称*`a`被绑定到*对象*`1`。在第二行，名称`arg`被绑定到*名称*`a`所引用的*对象*。第二行完成后，`arg`和`a`是同一对象的两个名称（你可以通过在这一行之后立即插入`arg is a`来确认这个事实）。

在第三行，`arg`被绑定到`2`。变量`arg`可以被更改，但只能通过将其重新绑定到一个单独的对象来实现。重新绑定`arg`不会改变`a`所引用的值，因为`a`仍然引用`1`，这是一个与`2`分开的对象。没有理由重新绑定`a`，因为第三行根本没有提到它。

如果我们回到第一个函数例子，它基本上是同样的想法。然而，唯一的区别是`arg`在它自己的作用域中。让我们看看使用可变列表的第二个代码块的简化版本。

```
a = [999]
# 旧代码：
# def f(arg):
# arg[0] = 2
# return arg
arg = a
arg[0] = 2
print(arg)
## [2]
print(a)
## [2]
print(arg is a)
## True
```

在这个例子中，当我们运行`arg = a`时，名称`arg`被绑定到与`a`绑定的同一对象。这一点是相同的。然而，这里的唯一区别是，因为列表是可变的，更改`arg`的第一个元素是“就地”完成的，所有变量都可以访问这个被修改的对象。

为什么第三个例子产生了意外的结果？区别在于`arg = [2]`这一行。这将名称`arg`重新绑定到一个不同的变量。列表仍然是可变的，但这与重新绑定无关——重新绑定名称无论你将其绑定到什么类型的对象都有效。在这种情况下，我们将`arg`重新绑定到一个完全不同的列表。

## 6.8 访问和修改捕获的变量

在上一节中，我们讨论了作为函数参数传入的变量。这里我们讨论的是**捕获**的变量。它们不是作为变量传入的，但仍在函数内部使用。一般来说，尽管在两种语言中都可以访问和修改非局部捕获的变量，但这并不是一个好主意。

### 6.8.1 在R中访问捕获的变量

正如Hadley Wickham在他的书<sup>12</sup>中所写，“[词法]作用域决定了*在哪里*查找值，而不是*何时*查找。”R具有**动态查找**，这意味着函数内部的代码

<sup>12</sup>https://adv-r.hadley.nz/functions.html#dynamic-lookup

只有在函数*运行*时才会尝试访问引用的变量，而不是在定义时。

考虑下面的R代码。`dataReadyForModeling()`函数在全局环境中创建，全局环境包含一个名为`dataAreClean`的布尔变量。

```
# R
dataAreClean <- TRUE
dataReadyForModeling <- function(){
  return(dataAreClean)
}
dataAreClean <- FALSE
# readyToDoSecondPart() # 如果我们现在调用它会发生什么？
```

现在想象与协作者分享一些代码。进一步想象，你的协作者是领域专家，对R编程知之甚少。假设他在完成后更改了脚本中的全局变量`dataAreClean`。这难道不应该对整个程序产生相对微小的变化吗？

让我们进一步探讨这个假设。考虑如果以下任何（非常典型的）条件为真，可能会发生什么：

- 你或你的协作者不确定`dataReadyForModeling()`会返回什么，因为你不理解动态查找，或者
- 很难直观地跟踪所有对`dataAreClean`的赋值（例如，你的脚本很长或经常更改），或者
- 你没有按顺序运行代码（例如，你反复测试代码块，而不是清空内存并从头开始`source()`，一遍又一遍）。

在每种情况下，对程序的理解都会受到影响。然而，如果你遵循上述原则，即永远不要在函数代码中引用非局部变量，小组的所有成员都可以独立工作，最大限度地减少彼此之间的依赖。

违反这一点可能带来麻烦的另一个原因是，如果你定义了一个引用不存在变量的函数。*定义*函数永远不会抛出错误，因为R会假设该变量在全局环境中定义。*调用*函数可能会抛出错误，除非你意外地定义了该变量，或者你忘记删除一个你不再想使用的变量名。使用以下代码定义`myFunc()`不会抛出错误，即使你认为它应该抛出！

## 6.8.2 在Python中访问捕获的变量

在Python中情况完全相同。考虑`everything_is_safe()`函数，它类似于`dataReadyForModeling()`。

```python
missile_launch_codes_set = True
def everything_is_safe():
    return not missile_launch_codes_set

missile_launch_codes_set = False
everything_is_safe()
## True
```

我们也可以定义`my_func()`，它类似于`myFunc()`。定义这个函数同样不会抛出错误。

```python
def my_func():
    return varigble_name_with_typo
```

因此，要避免引用函数体外部的变量！

## 6.8.3 在R中修改捕获的变量

现在，如果我们想更糟糕一些，除了*访问*全局变量外，还要*修改*它们呢？

```r
a <- 1
makeATwo <- function(arg){
    arg <- 2
    a <<- arg
}
print(makeATwo(a))
## [1] 2
print(a)
## [1] 2
```

在上面的程序中，`makeATwo()`将`a`复制到`arg`中。然后它将2赋值给该副本。**接着，它将这个2写入父环境中的全局变量`a`。** 它通过R的超级赋值运算符`<<-`来实现这一点。无论传入此函数的输入是什么，它总是会将2赋值给`a`，无论什么情况。

这会带来问题，因为你的注意力会集中在单个函数`makeATwo()`上。每当你编写依赖于`a`（或依赖于`a`的事物，或依赖于依赖于`a`的事物，或……）的代码时，你都必须反复打断你的思路，去*尝试*记住你正在做的事情对于当前和未来的`makeATwo()`调用点是否合适。

## 6.8.4 在Python中修改捕获的变量

Python中有一个类似于R的超级赋值运算符（`<<-`）的东西。那就是`global`关键字。这个关键字允许你从函数内部修改全局变量。

> `global`关键字的优点在于，它使得查找**副作用**相对容易（函数的副作用是它对非局部变量所做的更改）。是的，这个关键字应该谨慎使用，甚至比仅仅引用全局变量还要谨慎，但如果你在调试时想要找出变量被意外更改的地方，你可以按`Ctrl-F`并搜索"global"这个短语。

```python
a = 1
def increment_a():
    global a
    a += 1
[increment_a() for _ in range(10)]
## [None, None, None, None, None, None, None, None, None, None]
print(a)
## 11
```

## 6.9 练习

### 6.9.1 R问题

1. 假设你有一个矩阵 $\mathbf{X} \in \mathbb{R}^{n \times p}$ 和一个列向量 $\mathbf{y} \in \mathbb{R}^n$。为了估计线性回归模型

$$\mathbf{y} = \mathbf{X}\beta + \epsilon, \tag{6.1}$$

其中 $\beta \in \mathbb{R}^p$ 是一个误差列向量，你可以使用微积分而不是数值优化。$\beta$ 的最小二乘估计公式为

$$\hat{\beta} = (\mathbf{X}^\top \mathbf{X})^{-1} \mathbf{X}^\top \mathbf{y}. \tag{6.2}$$

一旦找到这个 $p$ 维向量，你还可以获得*预测（或拟合）值*

$$\hat{\mathbf{y}} := \mathbf{X}\hat{\beta}, \tag{6.3}$$

以及*残差（或误差）*

$$\mathbf{y} - \hat{\mathbf{y}} \tag{6.4}$$

编写一个名为`getLinModEstimates()`的函数，它按以下顺序接受两个参数：

- 响应数据 $\mathbf{y}$ 的`vector`
- 预测变量 $\mathbf{X}$ 的`matrix`

让它返回一个命名的`list`，其中包含三个输出：

- 系数估计值，作为`vector`
- 拟合值的`vector`
- 残差的`vector`

返回列表的三个元素应分别命名为`coefficients`、`fitVals`和`residuals`。

2. 编写一个名为`monteCarlo`的函数，该函数

- 接受一个函数`sim(n)`作为输入，该函数模拟 $n$ 个标量变量，
- 接受一个函数作为输入，该函数对每个随机变量样本计算 $f(x)$，并且理想情况下将所有随机变量作为一个`vector`输入，
- 返回一个函数，该函数接受一个整数参数（`num_sims`）并输出一个长度为1的向量。

假设`sim(n)`只有一个参数：`n`，即所需的模拟次数。`sim(n)`的输出应该是一个长度为`n`的向量。

这个返回函数的输出应该是期望值的蒙特卡洛估计：$\mathbb{E}[f(X)] \approx \frac{1}{n} \sum_{i=1}^n f(X^i)$。

3. 编写一个名为`myDFT()`的函数，该函数计算向量的**离散傅里叶变换**并返回另一个向量。你可以随意对照`spec.pgram()`、`fft()`或`astsa::mvspec()`来检查你的工作，但不要在你的提交中包含对这些函数的调用。此外，你应该意识到不同的函数对答案的变换和缩放方式不同，因此务必阅读你用来测试的任何函数的文档。

给定数据 $x_1, x_2, \dots, x_n$，$i = \sqrt{-1}$，以及**傅里叶/基频** $\omega_j = j/n$（$j = 0, 1, \dots, n-1$），我们将离散傅里叶变换（DFT）定义为：

$$d(\omega_j) = n^{-1/2} \sum_{t=1}^n x_t e^{-2\pi i \omega_j t}$$

### 6.9.2 Python问题

1. 估计统计模型通常涉及某种形式的优化，而优化通常是通过数值方法进行的。最著名的优化算法之一是**牛顿法**。

假设你有一个函数 $f(x)$，它接受一个标量输入并返回一个标量。同时，假设你有该函数的导数 $f'(x)$、二阶导数 $f''(x)$，以及一个关于 $f(x)$ 最小化输入的起始点猜测：$x_0$。

该算法重复应用以下递归：

$$x_{n+1} = x_n - \frac{f'(x_n)}{f''(x_n)}.$$

在 $f$ 满足适当正则性条件的情况下，经过上述递归的多次迭代，当 $\tilde{n}$ 非常大时，$x_{\tilde{n}}$ 将几乎与 $x_{\tilde{n}-1}$ 相同，并且 $x_{\tilde{n}}$ 非常接近 $\arg\min_x f(x)$。换句话说，$x_{\tilde{n}}$ 是 $f$ 的最小值点，也是 $f'$ 的根。

- a) 编写一个名为`f`的函数，它接受一个`float x`并返回 $(x-42)^2 - 33$。
- b) 编写一个名为`f_prime`的函数，它接受一个`float`并返回上述函数的导数。
- c) 编写一个名为`f_dub_prime`的函数，它接受一个`float`并返回 $f$ 的二阶导数的求值结果。
- d) 理论上，$f$ 的最小值点是什么？将你的答案赋值给变量`best_x`。
- e) 编写一个名为`minimize()`的函数，它接受三个参数，并执行**十次迭代**的牛顿算法，之后返回 $x_{10}$。不要害怕复制粘贴大约十行代码。我们还没有学习循环，所以这样没问题。有序参数是：
    - 计算你感兴趣的函数导数的函数，
    - 计算你目标函数二阶导数的函数，
    - 最小值点的初始猜测。
- f) 通过插入上述函数并使用起始点10来测试你的函数。将输出赋值给变量`x_ten`。

2. 编写一个名为`smw_inverse(A,U,C,V)`的函数，该函数使用**Sherman-Morrison-Woodbury公式**（Guttman, 1946）返回矩阵的逆。让它按顺序接受参数 $A$、$U$、$C$ 和 $V$，并作为Numpy ndarrays。假设 $A$ 是一个对角矩阵。

> $(A + UCV)^{-1} = A^{-1} - A^{-1}U(C^{-1} + VA^{-1}U)^{-1}VA^{-1}$

尽管难以记忆，但当 $A$ 和 $C$ 更容易求逆时（例如，如果 $A$ 是对角矩阵且 $C$ 是标量），这个公式对于加速矩阵求逆非常方便。该公式经常出现在你将矩阵相乘的应用中（有很多这样的例子）。

为了检查你的工作，选择特定的输入，并确保你的公式与朴素的左侧方法相对应。

![image](img/6db624ecbd33b1323c5d072d778e8ff8_106_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 7 分类数据

虽然统计学家可能将数据描述为分类数据或数值数据，但这种分类方式与程序中按数据*类型*进行分类的方式不同。因此，严格来说，如果你有分类数据，并不一定要在脚本中使用任何特定类型来表示它。

然而，确实存在专门为处理分类数据而设计的类型，因此如果有机会使用，它们会特别有优势。我们将在本章中介绍其中几种。

### 7.1 R 中的因子

R 中的分类数据通常存储在 `factor` 变量中。`因子`比整数向量更特殊，因为

- 它们有一个 `levels` 属性，该属性由每个响应可能的所有可能值组成；
- 它们可能是*有序*的，也可能不是，这也将控制它们在数学函数中的使用方式；
- 它们可能有一个 `contrasts` 属性，这将控制它们在统计建模函数中的使用方式。

这里有一个第一个例子。假设我们询问三个人他们最喜欢的季节是什么。数据可能看起来像这样。

```r
allSeasons <- c("spring", "summer", "autumn", "winter")
responses <- factor(c("autumn", "summer", "summer"),
                   levels = allSeasons)
levels(responses)
## [1] "spring" "summer" "autumn" "winter"
is.factor(responses)
## [1] TRUE
is.ordered(responses)
## [1] FALSE
#contrasts(responses)
# ^ 控制因子在不同函数中的使用方式
```

因子总是有水平，这是每个观测值可能取的所有唯一值的集合。

> 如果你没有直接指定它们，你应该小心。当你使用默认选项并将上面代码中的第二个赋值替换为 `responses <- factor(c("autumn", "summer", "summer"))` 时会发生什么？`factor()` 的文档会告诉你，默认情况下，`factor()` 只会取数据中找到的唯一值。在这种情况下，没有人喜欢冬天或春天，因此它们都不会出现在 `levels(responses)` 中。这可能符合也可能不符合你的需求。

因子可以是有序的，也可以是无序的。有序因子用于*有序*数据。有序数据是一种特定类型的分类数据，它承认类别具有自然顺序（例如 低/中/高，而不是 红/绿/蓝）。

再举一个例子，假设我们询问十个人他们有多喜欢统计计算，他们只能回答“喜欢”、“一般”或“讨厌”。数据可能看起来像这样。

```r
ordFeelOptions <- c("hate it", "it's okay", "love it")
responses <- factor(c("love it", "it's okay", "love it",
                     "love it", "it's okay", "love it",
                     "love it", "love it", "it's okay",
                     "it's okay"),
                   levels = ordFeelOptions,
                   ordered = TRUE)
levels(responses)
## [1] "hate it"   "it's okay" "love it"
is.factor(responses)
## [1] TRUE
is.ordered(responses)
## [1] TRUE
# contrasts(responses)
```

> 使用 `factor()` 创建有序因子时，请注意，当你将其插入 `factor()` 时，`levels=` 参数被假定为有序的。在上面的例子中，如果你指定 `levels = c("love it", "it's okay", "hate it")`，那么因子将假定 `love it < it's okay < hate it`，这可能符合也可能不符合你的需求。

最后，`因子`可能有也可能没有 `contrast` 属性。你可以使用 `contrasts()` 函数来获取或设置它。这将影响你用于估计统计模型的一些函数。

我不会在本文中讨论对比的具体细节，但总体动机很重要。简而言之，使用 `因子` 的主要原因是它们旨在允许控制你*如何*对分类数据建模。更具体地说，更改 `因子` 的属性可以控制你正在估计的模型的参数化。如果你使用特定的函数对分类数据建模，你需要知道它如何处理因子。另一方面，如果你正在编写一个执行分类数据建模的函数，你应该知道如何处理因子。

以下是你在学习中可能遇到的两个例子。

1. 考虑将 `因子` 作为执行线性回归的函数的输入。对于线性回归模型，如果你有分类输入，如何写出模型有很多选择。在每个模型中，参数集合将意味着不同的东西。在 R 中，你可以通过以特定方式创建 `因子` 来选择模型。
2. 假设你有兴趣估计一个分类模型。在这种情况下，*因*变量是分类的，而不是自变量。对于这些类型的模型，选择你的 `因子` 是否有序至关重要。这些选项将估计完全不同的模型，因此请明智选择！

这些例子的数学细节超出了本文的范围。如果你在回归课程中没有学习过虚拟变量，或者如果你没有考虑过多分类逻辑回归和有序逻辑回归之间的区别，或者如果你学过但只是有点生疏，这完全没问题。我提到这些只是作为 `因子` 类型如何触发特殊行为的例子。

除了使用 `factor()` 创建之外，还有另外两种常见的方法可以得到 `因子`：

1. 从数值数据创建因子，以及
2. 读取外部数据文件时，某一列被强制转换为 `因子`。

以下是 (1) 的一个例子。我们可以获取非分类数据，并使用 `cut()` 将其转换为分类数据。

```r
stockReturns <- rnorm(6) # 这里不是分类数据
typeOfDay <- cut(stockReturns, breaks = c(-Inf, 0, Inf))
typeOfDay
## [1] (0, Inf] (0, Inf] (-Inf,0] (-Inf,0] (-Inf,0] (0, Inf]
## Levels: (-Inf,0] (0, Inf]
levels(typeOfDay)
## [1] "(-Inf,0]" "(0, Inf]"
is.factor(typeOfDay)
## [1] TRUE
is.ordered(typeOfDay)
## [1] FALSE
```

最后，请注意不同函数读取外部数据集的方式。读取外部文件时，如果某个特定函数遇到包含字符的列，它需要决定是将该列存储为字符向量还是 `因子`。例如，`read.csv()` 和 `read.table()` 有一个 `stringsAsFactors=` 参数，你应该注意。

### 7.2 Pandas 中分类数据的两种选项

Pandas 提供了两种存储分类数据的选项。它们都与 R 的 `因子` 非常相似。你可以使用

1. 具有特殊 `dtype` 的 Pandas `Series`，或
2. Pandas `Categorical` 容器。

Pandas 的 `Series` 在第 3.2 节和第 3.4 节中已经讨论过。这些是强制每个元素共享相同 `dtype` 的容器。这里，我们在 `pd.Series()` 中指定 `dtype="category"`。

```python
import pandas as pd
szn_s = pd.Series(["autumn", "summer", "summer"], dtype = "category")
szn_s.cat.categories
## Index(['autumn', 'summer'], dtype='object')
szn_s.cat.ordered
## False
szn_s.dtype
## CategoricalDtype(categories=['autumn', 'summer'], ordered=False)
type(szn_s)
## <class 'pandas.core.series.Series'>
```

第二个选项是使用 Pandas 的 Categorical 容器。它们非常相似，所以选择很微妙。像 Series 容器一样，它们也强制所有元素共享相同的共享 dtype。

```python
szn_c = pd.Categorical(["autumn", "summer", "summer"])
szn_c.categories
## Index(['autumn', 'summer'], dtype='object')
szn_c.ordered
## False
szn_c.dtype
## CategoricalDtype(categories=['autumn', 'summer'], ordered=False)
type(szn_c)
## <class 'pandas.core.arrays.categorical.Categorical'>
```

你可能已经注意到，对于 Categorical 容器，方法和数据成员不是通过 .cat 访问器访问的。它也更类似于 R 的因子，因为你可以在构造函数中指定更多参数。

```python
all_szns = ["spring","summer", "autumn", "winter"]
szn_c2 = pd.Categorical(["autumn", "summer", "summer"],
                        categories = all_szns,
                        ordered = False)
```

> 在 Pandas 中，就像在 R 中一样，你需要非常小心类别（参见水平）是什么。如果你使用的是有序数据，它们需要按正确的顺序指定。如果你使用的是小数据集，请注意是否所有类别都出现在数据中——否则它们将不会被正确推断。

对于 Pandas 的 Series，指定非默认数据类型更为困难。一种选择是在对象创建后进行更改。

```python
szn_s = szn_s.cat.set_categories(
    ["autumn", "summer", "spring", "winter"])
szn_s.cat.categories
## Index(['autumn', 'summer', 'spring', 'winter'], dtype='object')
szn_s = szn_s.cat.remove_categories(['spring', 'winter'])
szn_s.cat.categories
## Index(['autumn', 'summer'], dtype='object')
szn_s = szn_s.cat.add_categories(["fall", "winter"])
szn_s.cat.categories
## Index(['autumn', 'summer', 'fall', 'winter'], dtype='object')
```

另一种选择是在创建 Series 之前创建数据类型，并将其传递给 `pd.Series()`。

```python
cat_type = pd.CategoricalDtype(
    categories=["autumn", "summer", "spring", "winter"],
    ordered=True)
responses = pd.Series(
    ["autumn", "summer", "summer"],
    dtype=cat_type)
responses
## 0    autumn
## 1    summer
## 2    summer
## dtype: category
## Categories (4, object): ['autumn' < 'summer' < 'spring' < 'winter']
```

就像在 R 中一样，你可以将数值数据转换为分类数据。该函数甚至与 R 中的同名：`pd.cut()`²。根据输入的类型，它将返回一个 Series 或一个 Categorical³。

```python
import numpy as np
stock_returns = np.random.normal(size=10)  # not categorical
# array input means Categorical output
type_of_day = pd.cut(stock_returns,
                    bins=[-np.inf, 0, np.inf],
                    labels=['bad day', 'good day'])
type(type_of_day)
# Series in means Series out
## <class 'pandas.core.arrays.categorical.Categorical'>
type_of_day2 = pd.cut(pd.Series(stock_returns),
                    bins=[-np.inf, 0, np.inf],
                    labels=['bad day', 'good day'])
type(type_of_day2)
## <class 'pandas.core.series.Series'>
```

最后，当从外部源读取数据时，请仔细考虑是希望将字符数据存储为字符串类型还是分类类型。这里我们使用 `pd.read_csv()`⁴ 读取由 (Dua and Graff, 2017) 托管的 Fisher 鸢尾花数据集 (Fisher, 1988)。更多关于 Pandas DataFrame 的信息可以在下一章中找到。

```python
import numpy as np
# make 5th col categorical
my_data = pd.read_csv("data/iris.csv", header=None,
                    dtype={4: "category"})
my_data.head(1)
## 0    1    2    3          4
## 0  5.1  3.5  1.4  0.2  Iris-setosa
my_data.dtypes
## 0     float64
## 1     float64
## 2     float64
## 3     float64
## 4     category
## dtype: object
np.unique(my_data[4]).tolist()
## ['Iris-setosa', 'Iris-versicolor', 'Iris-virginica']
```

² https://pandas.pydata.org/pandas-docs/stable/user_guide/categorical.html#series-creation
³ https://pandas.pydata.org/docs/reference/api/pandas.cut.html
⁴ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html

## 7.3 练习

### 7.3.1 R 问题

1. 使用以下代码读取这个国际象棋数据集 (mis, 1989)，该数据集由 (Dua and Graff, 2017) 托管。你可能需要更改工作目录，但如果这样做，请确保在将脚本提交给我之前注释掉该代码。

```r
d <- read.csv("kr-vs-kp.data", header=FALSE, stringsAsFactors = TRUE)
head(d)
```

- a) 所有列都是因子吗？将 TRUE 或 FALSE 赋值给 `allFactors`。
- b) 这些因子中是否有任何应该是有序的？将 TRUE 或 FALSE 赋值给 `ideallyOrdered`。提示：阅读来自 https://archive.ics.uci.edu/ml/datasets/Chess+%28King-Rook+vs.+King-Pawn%29 的数据集描述。
- c) 这些因子中是否有任何当前是有序的？将 TRUE 或 FALSE 赋值给 `currentlyOrdered`。
- d) 第一列等于 'f' 的时间百分比（介于 0 和 100 之间）是多少？将你的答案赋值给 `percentF`。

2. 假设你有以下向量。请确保将此代码包含在你的脚本中。

```r
normSamps <- rnorm(100)
```

- a) 从 `normSamps` 创建一个因子。根据每个元素是否在 0 的 1 个理论标准差内，将其映射到 "within 1 sd" 或 "outside 1 sd"。将该因子命名为 `withinOrNot`。

### 7.3.2 Python 问题

1. 考虑以下为两名学生模拟的字母等级数据：

```python
import pandas as pd
import numpy as np
poss_grades = ['A+', 'A', 'A-', 'B+', 'B', 'B-',
               'C+', 'C', 'C-', 'D+', 'D', 'D-',
               'F']
grade_values = {'A+': 4.0, 'A': 4.0, 'A-': 3.7, 'B+': 3.3, 'B': 3.0, 'B-': 2.7,
                'C+': 2.3, 'C': 2.0, 'C-': 1.7, 'D+': 1.3, 'D': 1.0, 'D-': .67,
                'F': 0.0}
student1 = np.random.choice(poss_grades, size=10, replace=True)
student2 = np.random.choice(poss_grades, size=12, replace=True)
```

- a) 将这两个 Numpy 数组转换为教科书讨论的 Pandas 分类数据类型之一。将这两个变量命名为 `s1` 和 `s2`。
- b) 这些数据是分类数据。它们是有序的吗？确保相应地调整 `s1` 和 `s2`。
- c) 计算两名学生的 GPA。将浮点数赋值给名为 `s1_gpa` 和 `s2_gpa` 的变量。使用 `grade_values` 将每个字母等级转换为数字，然后使用相等的权重对每个学生的所有数字求平均值。
- d) 每个类别是否等间距？如果是，则这些被称为区间数据。你对这个问题的回答是否会影响对任何有序数据进行平均的合理性？将字符串响应赋值给变量 `ave_ord_data_response`。提示：考虑（任何）两个碰巧产生相同 GPA 的不同数据集。这两个 GPA 的相等是否具有误导性？
- e) 计算每个学生的众数等级。将你的答案作为字符串赋值给变量 `s1_mode` 和 `s2_mode`。如果有多个众数，则赋值按字母顺序排列的第一个。

2. 假设你正在创建一个分类器，其任务是预测标签。考虑以下预测标签与其相应实际标签的 DataFrame。请确保将此代码包含在你的脚本中。

```python
import pandas as pd
import numpy as np
d = pd.DataFrame({'predicted label': [1, 2, 2, 1, 2, 2, 1, 2, 3, 2, 2, 3],
                  'actual label': [1, 2, 3, 1, 2, 3, 1, 2, 3, 1, 2, 3]},
                 dtype='category')
d.dtypes[0]
## CategoricalDtype(categories=[1, 2, 3], ordered=False)
d.dtypes[1]
## CategoricalDtype(categories=[1, 2, 3], ordered=False)
```

- a) 将预测准确率（以百分比表示，介于 0 和 100 之间）赋值给变量 `perc_acc`。
- b) 创建一个*混淆矩阵*，以更好地评估你的分类器在*哪些*标签上存在困难。这应该是一个 $3 \times 3$ 的 Numpy `ndarray`，包含百分比。行对应于预测标签，列对应于实际标签，位置 (0, 2) 的数字将是模型预测标签为 1 而实际标签为 3 的观测值百分比。将该变量命名为 `confusion`。

## 8 数据框

矩形信息数组（例如 Excel 电子表格）是许多人听到“数据”一词时想到的。每列包含共享数据类型的元素，这些数据类型可以因列而异。在 R 和 Python 中有一种类型用于此：数据框。它甚至可能是 R 和 Python 程序中最常见的数据存储方式，因为许多从外部源读取数据的函数返回此类型的对象（例如 R 中的 `read.csv()` 和 Python 中的 `pd.read_csv()`）。R 和 Python 的数据框有许多共同点：

1. 每列必须与所有其他列长度相同，
2. 每列的元素都将具有相同的类型，
3. 任何行中的元素可以具有不同的类型，
4. 列和行可以以不同的方式命名，
5. 有许多方法可以获取和设置不同的数据子集，以及
6. 在读取数据时，两种语言都会出现相同类型的困难。

## 8.1 R 中的数据框

让我们以 Fisher 的“鸢尾花”数据集 (Fisher, 1988) 为例，该数据集由 (Dua and Graff, 2017) 托管。我们将从逗号分隔文件中读取此数据集（有关输入/输出的更多信息可以在[第 9 章](https://example.com)中找到）。此文件可从此链接下载：[https://archive.ics.uci.edu/ml/datasets/iris](https://archive.ics.uci.edu/ml/datasets/iris)。

```r
irisData <- read.csv("data/iris.csv", header = F)
head(irisData, 3)
## V1 V2 V3 V4         V5
## 1 5.1 3.5 1.4 0.2 Iris-setosa
## 2 4.9 3.0 1.4 0.2 Iris-setosa
## 3 4.7 3.2 1.3 0.2 Iris-setosa
```

## 8.1 R 中的数据框

```r
typeof(irisData)
## [1] "list"
class(irisData) # 我们稍后会更详细地讨论类
## [1] "data.frame"
dim(irisData)
## [1] 150   5
nrow(irisData)
## [1] 150
ncol(irisData)
## [1] 5
```

虽然存在一些例外，但大多数数据集都可以存储为 `data.frame`。这类二维数据集非常常见。任何特定的行通常代表对一个实验单元（例如，人、地点或事物）的一次观测。查看特定的列则可以获取为所有观测存储的某一种测量值。

> 不要依赖 `read.csv()` 或 `read.table()` 的默认参数！
> 读入数据框后，请务必检查以确保：
> 1.  列数正确，因为使用了正确的列*分隔符*（参见 `sep=`），
> 2.  如果原始文本文件中有列名，则列名被正确解析，
> 3.  如果文本文件中没有列名，则第一行数据没有被用作列名序列，
> 4.  最后几行没有读入空格，
> 5.  字符列被正确读入（参见 `stringsAsFactors=`），以及
> 6.  表示缺失数据的特殊字符被正确识别（参见 `na.strings=`）。

`data.frame` 是 `list`[^1] 的一种特殊情况。列表的每个元素都是一个列。列可以是 `vector` 或 `factor`，并且它们可以都是不同的类型。这是数据框与 `matrix` 之间最大的区别之一。它们都是二维的，但 `matrix` 要求所有元素类型相同。与一般的 `list` 不同，`data.frame` 要求其所有列具有相同数量的元素。换句话说，`data.frame` 不是一个“参差不齐”的列表。

[^1]: https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Data-frame-objects

通常，你需要从 data.frame 中提取信息片段。这可以通过多种方式完成。如果列有名称，你可以使用 `$` 运算符访问单个列。访问单个列之后，可能会接着创建一个新的向量。你也可以使用 `[` 运算符按名称访问多个列。

```r
colnames(irisData) <- c("sepal.length", "sepal.width",
                      "petal.length","petal.width",
                      "species")
firstCol <- irisData$sepal.length
head(firstCol)
## [1] 5.1 4.9 4.7 4.6 5.0 5.4
firstTwoCols <- irisData[c("sepal.length", "sepal.width")]
head(firstTwoCols, 3)
## sepal.length sepal.width
## 1          5.1         3.5
## 2          4.9         3.0
## 3          4.7         3.2
```

`[` 运算符对于按索引号或某些逻辑条件选择行和列也很有用。

```r
topLeft <- irisData[1,1] # 第一行，第一列
topLeft
## [1] 5.1
firstThreeRows <- irisData[1:3,] # 第1-3行，所有列
firstThreeRows
## sepal.length sepal.width petal.length petal.width    species
## 1          5.1         3.5          1.4         0.2 Iris-setosa
## 2          4.9         3.0          1.4         0.2 Iris-setosa
## 3          4.7         3.2          1.3         0.2 Iris-setosa
# species 列为 setosa 的行
setosaOnly <- irisData[irisData$species == "Iris-setosa",]
setosaOnly[1:3,-1]
## sepal.width petal.length petal.width    species
## 1         3.5          1.4         0.2 Iris-setosa
## 2         3.0          1.4         0.2 Iris-setosa
## 3         3.2          1.3         0.2 Iris-setosa
```

在上面的代码中，`irisData$species == "Iris-setosa"` 使用向量化的 `==` 运算符创建了一个逻辑向量（试试看！）。`[` 运算符选择该逻辑向量对应元素为 TRUE 的行。

> 注意：根据你使用方括号的方式，你可能会得到一个 data.frame 或一个向量。例如，尝试 `class(irisData[,1])` 和 `class(irisData[,c(1,2)])`。

在 R 中，data.frames 可能有行名。你可以使用 `rownames()` 函数获取和设置这个字符向量。你可以使用方括号运算符按名称访问行。

```r
head(rownames(irisData))
## [1] "1" "2" "3" "4" "5" "6"
rownames(irisData) <- as.numeric(rownames(irisData)) + 1000
head(rownames(irisData))
## [1] "1001" "1002" "1003" "1004" "1005" "1006"
irisData["1002",]
## sepal.length sepal.width petal.length petal.width    species
## 1002          4.9           3          1.4         0.2 Iris-setosa
```

修改数据的代码通常看起来与提取数据的代码非常相似。你会注意到很多相同的符号（例如 `$`、`[` 等），但 `(<-)` 会指向相反的方向。

```r
irisData$columnOfOnes <- rep(1, nrow(irisData))
irisData[,1] <- NULL #删除第一列
irisData[1:2,1] <- rnorm(n = 2, mean = 999)
irisData[,'sepal.width'] <- rnorm(n = nrow(irisData), mean = -999)
irisData[irisData$species == "Iris-setosa", 'species'] <- "SETOSA!"
head(irisData, 3)
## sepal.width petal.length petal.width species columnOfOnes
## 1001   -998.2750          1.4         0.2 SETOSA!            1
## 1002   -999.1644          1.4         0.2 SETOSA!            1
## 1003   -998.5575          1.3         0.2 SETOSA!            1
```

## 8.2 Python 中的数据框

Python 中的 Pandas 库拥有模仿 R 数据框的数据框（McKinney, 2017）。

```python
import pandas as pd
iris_data = pd.read_csv("data/iris.csv", header = None)
iris_data.head(3)
## 0    1    2    3           4
## 0  5.1  3.5  1.4  0.2  Iris-setosa
## 1  4.9  3.0  1.4  0.2  Iris-setosa
## 2  4.7  3.2  1.3  0.2  Iris-setosa
iris_data.shape
## (150, 5)
len(iris_data) # 行数
## 150
len(iris_data.columns) # 列数
## 5
list(iris_data.dtypes)[:3]
## [dtype('float64'), dtype('float64'), dtype('float64')]
list(iris_data.dtypes)[3:]
## [dtype('float64'), dtype('O')]
```

其结构与 R 的数据框非常相似。它是二维的，你可以按名称或数字访问列和行。² 每一列都是一个 Series 对象，并且每一列可以有不同的 dtype，这与 R 的情况类似。同样，因为元素只需要在列内类型相同，这是二维 Numpy ndarrays 和 DataFrames 之间的一个主要区别（参见 R 的 matrix 与 R 的 data.frame）。

> 同样，不要依赖 `pd.read_csv()` 的默认参数！读入数据集后，请务必检查：
> 1.  列数正确，因为使用了正确的列分隔符（参见 `sep=`），
> 2.  如果原始文本文件中有列名，则列名被正确解析，
> 3.  如果文本文件中没有列名，则第一行数据没有被用作列名序列（参见 `header=`），以及
> 4.  最后几行没有读入空格，
> 5.  字符列被正确读入（参见 `dtype=`），以及
> 6.  表示缺失数据的特殊字符被正确识别（参见 `na.values=`）。

² https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html

Python 中的方括号与 R 中的略有不同。就像在 R 中一样，你可以使用方括号按名称访问列，也可以访问行。然而，与 R 不同的是，你不必每次使用方括号时都指定行和列。

```python
iris_data.columns = ["sepal.length", "sepal.width", "petal.length",
                     "petal.width", "species"]
first_col = iris_data['sepal.length']
first_col.head()
## 0    5.1
## 1    4.9
## 2    4.7
## 3    4.6
## 4    5.0
## Name: sepal.length, dtype: float64
first_two_cols = iris_data[["sepal.length", "sepal.width"]]
first_two_cols.head(3)
## sepal.length  sepal.width
## 0           5.1          3.5
## 1           4.9          3.0
## 2           4.7          3.2
```

> 注意 `iris_data['sepal.length']` 返回一个 Series，而 `iris_data[["sepal.length", "sepal.width"]]` 返回一个 Pandas DataFrame。这种行为与 R 中发生的情况类似。更多详情，请点击此处<sup>a</sup>。

<sup>a</sup> https://pandas.pydata.org/pandas-docs/stable/user_guide/dsintro.html#indexing-selection

你可以使用 `.iloc` 方法<sup>3</sup>按数字选择列和行。iloc 可能是“integer location”（整数位置）的缩写。

```python
# 按数字指定行/列
top_left = iris_data.iloc[0,0]
top_left
## 5.1
first_three_rows_without_last_col = iris_data.iloc[:3,:-1]
first_three_rows_without_last_col
```

<sup>3</sup> https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.iloc.html

## 8.2 Python 中的数据框

```
## sepal.length  sepal.width  petal.length  petal.width
## 0           5.1          3.5           1.4          0.2
## 1           4.9          3.0           1.4          0.2
## 2           4.7          3.2           1.3          0.2
```

除了整数之外，使用其他方式选择列可以通过 `.loc()` 方法⁴完成。通常，你应该优先使用此方法来访问列，因为通过*名称*而不是*数字*来访问内容更具可读性。以下是一些示例。

```
sepal_w_to_petal_w = iris_data.loc[:,'sepal.width':'petal.width']
sepal_w_to_petal_w.head()
## sepal.width  petal.length  petal.width
## 0           3.5           1.4          0.2
## 1           3.0           1.4          0.2
## 2           3.2           1.3          0.2
## 3           3.1           1.5          0.2
## 4           3.6           1.4          0.2

setosa_only = iris_data.loc[iris_data['species'] == "Iris-setosa",]
# 不再需要冗余的列
del setosa_only['species']
setosa_only.head(3)
## sepal.length  sepal.width  petal.length  petal.width
## 0           5.1          3.5           1.4          0.2
## 1           4.9          3.0           1.4          0.2
## 2           4.7          3.2           1.3          0.2
```

请注意，我们使用了切片（即 `'sepal.width':'petal.width'`）来访问多个列，只需引用最左边和最右边的列名。与使用数字进行切片不同，右端点是包含在内的⁵。另外请注意，这不适用于常规的方括号运算符（即 `iris_data['sepal.width':'petal.width']`）。第二个示例筛选出“species”列元素等于“Iris-setosa”的行。

Pandas 中的每个数据框都带有一个 `.index` 属性。这类似于 R 中的行名，但它灵活得多，因为索引可以采用多种类型。这可以帮助我们区分 `.loc` 和 `.iloc`。回想一下，`.loc` 是*基于标签的选择*。标签不一定是字符串。考虑以下示例。

```
iris_data.index
# 反转索引
## RangeIndex(start=0, stop=150, step=1)
iris_data = iris_data.set_index(iris_data.index[::-1])
iris_data.iloc[-2:,:3] # 顶部现在变成了底部
## sepal.length  sepal.width  petal.length
## 1           6.2          3.4           5.4
## 0           5.9          3.0           5.1
iris_data.loc[0] # 最后一行的索引为 0
## sepal.length                   5.9
## sepal.width                    3
## petal.length                   5.1
## petal.width                    1.8
## species              Iris-virginica
## Name: 0, dtype: object
iris_data.iloc[0] # 索引值很大的第一行
## sepal.length                   5.1
## sepal.width                    3.5
## petal.length                   1.4
## petal.width                    0.2
## species               Iris-setosa
## Name: 149, dtype: object
```

`iris_data.loc[0]` 选择索引为 0 的行。第二行反转了索引，所以这实际上是最后一行。如果你想获取第一行，请使用 `iris_data.iloc[0]`。

修改数据框中的数据看起来与提取数据非常相似。你会认出前面提到的许多方法。

```
import numpy as np
n_rows = iris_data.shape[0]
iris_data['col_ones'] = np.repeat(1.0, n_rows)
iris_data.iloc[:2,0] =  np.random.normal(loc=999, size=2)
rand_nums = np.random.normal(loc=-999, size=n_rows)
iris_data.loc[:,'sepal.width'] = rand_nums
setosa_rows = iris_data['species'] == "Iris-setosa"
iris_data.loc[setosa_rows, 'species'] = "SETOSA!"
del iris_data['petal.length']
```

```
iris_data.head(3)
## sepal.length  sepal.width  petal.width  species  col_ones
## 149    998.388556  -1000.146000          0.2  SETOSA!        1.0
## 148    997.790911   -998.745409          0.2  SETOSA!        1.0
## 147      4.700000   -996.467804          0.2  SETOSA!        1.0
```

你也可以使用 `.assign()` 方法⁶来创建一个新列。此方法不会就地修改数据框。它返回一个带有附加列的新数据框。

```
iris_data = iris_data.assign(new_col_name = np.arange(n_rows))
del iris_data['sepal.length']
iris_data.head(3)
## sepal.width  petal.width  species  col_ones  new_col_name
## 149  -1000.146000          0.2  SETOSA!        1.0            0
## 148   -998.745409          0.2  SETOSA!        1.0            1
## 147   -996.467804          0.2  SETOSA!        1.0            2
```

> 上面我们将 Numpy 数组赋值给了数据框的列。在赋值 Series 对象时要小心。你会在文档中看到，“Pandas 在使用 .loc 和 .iloc 设置 Series 和 DataFrame 时会对齐所有轴”ᵃ。

## 8.3 练习

### 8.3.1 R 问题

1. 考虑数据集 "original_rt_snippets.txt" (Socher et al., 2013)，该数据集由 (Dua and Graff, 2017) 托管。我们将在此数据集上计算词频-逆文档频率统计量 (Jones, 1972)，这是文本挖掘和自然语言处理中常用的数据转换技术。如果你愿意，可以使用 stringr 库来解决此问题。

    a) 将此数据集读入为一个向量，并将其命名为 `corpus`。

    b) 创建一个名为 `dictionary` 的向量，其中包含以下短语：“charming”、“fantasy”、“hate”和“boring”。

    c) 构建一个名为 `bagOfWords` 的数据框，包含四列，其中包含字典中每个单词的出现次数。匹配精确的短语。为简单起见，不要担心字母大小写或使用正则表达式（参见第 3.9 节）。用你正在搜索的短语标记此数据框的列。尝试编写易于修改的代码，以防你决定更改字典中的短语集。

    d) 创建一个名为 `termFrequency` 的数据框，包含四列。每个元素应对应于前一个数据框中的计数。每个元素应为 `log(1 + count)`，而不是计数。

    e) 创建一个长度为四的向量，名为 `invDocFrequency`。任何术语 t 的逆文档频率公式为 `log([语料库中的文档数量])` 减去 `log([包含术语 t 的文档数量])`。确保此向量的名称与字典中的单词相同。

    f) 创建一个名为 `tfidf`（“term frequency-inverse document frequency”的缩写）的数据框。对于行/文档 d 和列/术语 t，公式是乘积：`[术语 t 和文档 d 的词频] × [术语 t 的逆文档频率]`。

    g) 提取 `corpus` 中在 `tfidf` 对应行中至少有一个非零元素的元素。将该向量命名为 `informativeDocuments`。

    h) 你是否看到任何被标记为 informative 的文档，实际上并不包含你搜索的单词？

2. `mtcars` 是 R 内置的数据集，因此你不需要读取它。你可以通过输入 `?datasets::mtcars` 来了解更多关于它的信息。

    a) 创建一个名为 `withoutDisp` 的新数据框，它与 `mtcars` 相同，但删除了其 `disp` 列。

    b) 为 `withoutDisp` 创建一个名为 `coolnessScore` 的新列。公式为 $\frac{1}{\text{mpg}} + \text{quarter mile time}$。

    c) 创建一个名为 `sortedWD` 的新数据框，它等于 `withoutDisp`，但按 coolness score 降序排序。

    d) 从 `sortedWD` 创建一个名为 `specialRows` 的新数据框，仅保留 weight (1000lbs) + rear axle ratio < 7 的行。

    e) 计算从 `sortedWD` 到 `specialRows` 行数减少的百分比。将其命名为 `percReduction`。确保它在 0 到 100 之间。

3. 此问题研究单户住宅的 *Zillow 房屋价值指数 (ZHVI)*⁷。

    a) 读入 "Zip_zhvi_uc_sfr_tier_0.33_0.67_sm_sa_month.csv"。将数据框命名为 `homeData`。注意文件路径。另外，当使用文本编辑器查看数据集时，请确保未开启“自动换行”。

    b) 提取 `homeData` 中对应于弗吉尼亚州夏洛茨维尔的行，并将它们作为数据框赋值给变量 `cvilleData`。

    c) 将所有唯一的邮政编码赋值给一个名为 `cvilleZips` 的字符向量。

    d) 提取 `cvilleData` 中对应于房屋价格的列，并转置它们，使结果的每一行对应于不同的月份。将此新数据框命名为 `timeSeriesData`。另外，确保此新数据框的列名设置为相应的邮政编码。

    e) 编写一个名为 `getAveMonthlyChange` 的函数，该函数接受一个数值向量并返回平均变化。你的函数不应返回 NA，因此请确保适当处理 NA。

    f) 计算每个邮政编码的平均每月价格变化。将结果存储在一个名为 `aveMonthlyChanges` 的向量中。确保此向量具有命名元素，以便可以通过邮政编码提取元素。

### 8.3.2 Python 问题

1. 此问题涉及查看标普 500 指数的历史价格。此数据从 https://finance.yahoo.com (gsp, 2021) 下载。它包含从“2007-01-03”到“2021-10-01”的价格。

    a) 将数据文件 "gspc.csv" 读入为数据框，并将变量命名为 `gspc`。

    b) 使用 `.set_index()`⁸ 将 `gspc` 的索引更改为其“Index”列。将新数据框存储为 `gspc_good_idx`。

---
⁴ https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html
⁵ https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#slicing-ranges
⁶ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.assign.html
ᵃ https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#basics
⁷ https://www.zillow.com/research/data/
⁸ https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html

c) 回顾[第3章](https://example.com)练习中提供的*对数收益率*公式。在`gspc_good_idx`中添加一个名为`log_returns`的列。从`GSPC.Adjusted`列计算这些值。确保将其缩放100倍，并在第一个没有收益率的元素中放入`np.nan`。

d) 提取2021年所有可用的收益率，并将其存储为名为`this_year_returns`的`Series`。

e) 在`gspc_good_idx`中添加一个包含*回撤*时间序列的列。将此列命名为`drawdown`。要计算给定日期的回撤，请从该日期的当前运行最高价中减去该日期的价格。此计算仅使用调整后的收盘价。

f) 在`gspc_good_idx`中添加一个包含百分比回撤时间序列的列。将此列命名为`perc_drawdown`。使用前一列，但将此数字设为相应运行最高价的百分比。

g) 该时间序列的最大回撤是多少？将其以百分比形式存储在值`mdd`中。

2.

在本题中，我们将查看一些氡测量数据⁹（Gelman and Hill, 2007）。我们不会读取文本文件，而是使用`tensorflow_datasets`模块¹⁰（TFD, 2021）将数据加载到Python中。

请在你的提交中包含以下代码。

```
import tensorflow_datasets as tfds
import pandas as pd
import numpy as np
d = tfds.load("radon")
d = pd.DataFrame(tfds.as_dataframe(d['train']))
```

你们中的许多人需要在能够`import`之前安装`tensorflow`和`tensorflow_datasets`。如果是这样，请阅读[第10.2节](https://example.com)以获取有关如何安装包的更多信息。

a) 将`d`中与记录到的最高氡水平相关联的行赋值给`worst_row`。确保它是一个`DataFrame`。

b) 将`d`的行数和列数分别赋值给`nrows`和`ncols`。

⁹ https://www.tensorflow.org/datasets/catalog/radon
¹⁰ https://www.tensorflow.org/datasets

c) 将最常见的列数据类型赋值给`most_common_dtype`。确保变量类型为`numpy.dtype`。

d) 此数据集中是否有来自弗吉尼亚州的观测值？如果有，将`True`赋值给`any_va`。否则赋值`False`。

e) 在`d`中创建一个名为`dist_from_cville`的新列。使用**Haversine公式**计算每一行与弗吉尼亚大学之间的距离（以公里为单位）。

- 假设弗吉尼亚大学位于北纬38.0336°，西经78.5080°
- 假设地球半径$r = 6378.137$公里。
- $(\lambda_1, \phi_1)$（以弧度为单位的经度，以弧度为单位的纬度）和$(\lambda_2, \phi_2)$之间的距离公式为

$$2 r \arcsin \left( \sqrt{\sin^2 \left( \frac{\phi_2 - \phi_1}{2} \right) + \cos(\phi_1) \cos(\phi_2) \sin^2 \left( \frac{\lambda_2 - \lambda_1}{2} \right)} \right)$$

f) 在所有测量地点中，距离我们当前位置最近的地点的所有氡测量值的平均值是多少？将你的答案作为`float`赋值给`close_ave`。

# 第二部分

# 常见任务与模式

# # 9
## 输入与输出

### 9.1 通用输入注意事项

到目前为止，本文一直倾向于在*脚本内部*创建小块数据。避免从外部文件读取数据主要是出于教学目的。一般来说，可能有

- 从纯文本文件读取的数据（例如 "my_data.csv" 或 "log_file.txt"），
- 从数据库读取的数据（例如 MySQL、PostgreSQL 等），或
- 在脚本中创建的数据（确定性地或随机地）。

在讨论读取数据时，本文主要关注第一类。以下是这样做的原因：

1. 文本文件比数据库更容易让学生获得，
2. 教授第二类需要教授 SQL，这会引入概念重叠，以及
3. 第三类在程序上是不言自明的。

第三个原因并不意味着由代码创建的数据不重要。例如，这是创建**模拟研究**中使用的数据的最常见方法。撰写统计论文的作者需要证明他们的技术在“良好”数据上有效：从*已知*数据生成过程模拟的数据。在模拟研究中，与“现实世界”不同，你可以访问生成数据的参数，并且可以检查可能未被观察到或隐藏的数据。此外，对于现实世界的数据，无法保证你的模型正确匹配真实模型。你的代码/技术/算法，至少，能否获得与你的代码用于模拟数据的参数“一致”的参数估计？你的方法获得的预测或预报是否准确？这类问题通常只能通过模拟虚假数据来回答。在程序上，模拟此类数据主要涉及调用我们之前见过的函数（例如 R 中的 `rnorm()` 或 Python 中的 `np.random.choice()`）。这可能涉及也可能不涉及首先设置伪随机数种子以实现可重复性。
此外，*基准数据集*通常可以通过专门的函数调用轻松获得。

尽管本章旨在教你如何将文件读入 R 和 Python，但你不应该期望在阅读本节后就能知道如何读入*所有*数据集。对于 R 和 Python，都有大量的函数，不同的函数有不同的返回类型，不同的函数适用于不同的文件类型，许多函数分布在大量的第三方库中，而且这些函数中的许多都有大量的参数。你可能无法记住所有内容。以我非常谦卑的观点，我怀疑你是否应该想记住。

相反，**专注于培养你识别和诊断数据输入问题的能力**。正确读入数据集通常是一个试错的过程。在尝试读入数据集后，始终检查以下项目。其中许多要点之前在第 @(data-frames-in-r) 节中提到过。有些更适用于读取文本数据而非从数据库读取结构化数据，反之亦然。

1. 检查是否使用了**正确的列*分隔符*，或者是否期望正确的“固定宽度格式”**。如果出错，数据框列将以奇怪的方式合并或拆分，并且通常数据片段将使用错误的类型（例如 "2,3" 而不是 2 和 3）。还要注意分隔符出现在数据元素或列名内部的情况。例如，有时不清楚以“姓，名”格式存储的人名是否可以存储在一列或两列中。此外，文本数据可能会因意外的空格或其他空白字符而让你感到惊讶，这些是常见的分隔符。

2. 检查**列名是否被正确解析和存储**。列名不应作为数据存储在 R/Python 中。读取数据的函数不应期望在实际文件中不存在列名时存在列名。

3. 检查**空格和元数据是否被正确忽略**。数据描述有时与数据本身存储在同一文件中，在读取时应跳过这些内容。列名和数据之间的空格不应被存储。这可能发生在文件的开头，甚至文件的末尾。

4. **检查类型选择和特殊字符的识别是否正确执行**。字母是存储为字符串还是其他内容，例如 R `factor`？日期和时间是存储为特殊的日期/时间类型还是字符串？缺失数据是否被正确识别？有时数据提供者使用像 −9999 这样的离谱数字来表示缺失数据——不要将其存储为浮点数或整数！

5. **如果你正在读取用另一种语言编写的文本数据，请准备好提示 R 或 Python 识别特定的字符编码**。所有文本数据都有字符编码，这是数字到字符的映射。任何特定的编码都将决定程序中可识别的字符。如果你尝试读取用另一种语言编写的数据，你使用的函数可能会抱怨无法识别的字符。幸运的是，这些错误和警告可以通过指定非默认参数（如 `encoding=` 或 `fileEncoding=`）轻松修复。

这绝非易事。更糟糕的是：

- 你不能（或不应该）编辑原始数据以满足你的需求，使其更易于读取。你必须使用你得到的数据。如果你被允许编辑，比如说，你下载到自己机器上的文本文件，你不应该这样做——这将导致代码在其他地方无法运行。此外，如果你滥用公司数据库的写入权限，例如——这也可能非常危险。

- 数据集通常相当大，因此手动检查每个元素通常是不可能的。在这种情况下，你将不得不满足于检查数据集的顶部和底部，或者可能预测问题可能出现的特定位置。

## 9.2 使用 R 读取文本文件

你之前已经见过 `read.csv()` 的使用示例，所以这应该是 R 中读取数据最常见的方法之一，这并不令人意外。另一个重要的函数是 `read.table()`。

如果你查看 `read.csv()` 的源代码（在控制台中输入函数名（不带括号）并按 <Enter> 键），你会看到它调用了 `read.table()`。这些函数之间的主要区别在于默认参数。**注意默认参数。** 不要完全排斥编写一长串代码来正确读取数据集。或者，你可以选择具有最佳默认参数的函数。

考虑来自 (Dua and Graff, 2017) 的“美国挑战者号航天飞机 O 型环数据集”<sup>1</sup>。原始文本文件<sup>2</sup>的前几行如下所示。

```
6 0 66 50 1
6 1 70 50 2
6 0 69 50 3
```

它不使用逗号作为分隔符，也没有标题信息，因此使用默认参数的 `read.csv()` 将产生不正确的结果。它会将第一行误认为列名而漏掉，并将所有内容存储在单个列中，且类型错误。

```
d <- read.csv("data/o-ring-erosion-only.data")
dim(d) # 少了一行，只有 1 列
## [1] 22  1
typeof(d[,1])
## [1] "character"
```

指定 `header=FALSE` 可以解决列名问题，但 `sep = " "` 无法解决分隔符问题。

```
d <- read.csv("data/o-ring-erosion-only.data",
              header=FALSE, sep = " ")
```

> <sup>1</sup>https://archive.ics.uci.edu/ml/datasets/Challenger+USA+Space+Shuttle+O-Ring
<sup>2</sup>使用文本编辑器程序打开原始文本文件，而不是使用执行任何类型处理的程序。例如，如果你用 Microsoft Excel 打开它，数据的外观会发生变化，并且帮助你将数据读入 R 或 Python 的重要信息将无法获取。

```
str(d)
## 'data.frame':	23 obs. of  7 variables:
## $ V1: int  6 6 6 6 6 6 6 6 6 6 ...
## $ V2: int  0 1 0 0 0 0 0 0 1 1 ...
## $ V3: int  66 70 69 68 67 72 73 70 57 63 ...
## $ V4: int  NA NA NA NA NA NA 100 100 200 200 ...
## $ V5: int  50 50 50 50 50 50 NA NA NA 10 ...
## $ V6: int  NA NA NA NA NA NA 7 8 9 NA ...
## $ V7: int  1 2 3 4 5 6 NA NA NA NA ...
```

一个空格严格对应一个空格。然而，有些行有两个空格。这导致多出了两列填充了 NA。

深入研究文档后，你会注意到 `""` 适用于“一个或多个空格、制表符、换行符或回车符”。这就是为什么使用默认参数的 `read.table()` 效果很好。

```
d <- read.table("data/o-ring-erosion-only.data")
str(d)
## 'data.frame':	23 obs. of  5 variables:
## $ V1: int  6 6 6 6 6 6 6 6 6 6 ...
## $ V2: int  0 1 0 0 0 0 0 0 1 1 ...
## $ V3: int  66 70 69 68 67 72 73 70 57 63 ...
## $ V4: int  50 50 50 50 50 50 100 100 200 200 ...
## $ V5: int  1 2 3 4 5 6 7 8 9 10 ...
```

这个数据集的列宽也是“固定的”。它属于“固定宽度格式”，因为任何给定列的所有元素都占用相同数量的字符。第三列的整数有两位或三位数字，但无论如何，每一行的字符数都是相同的。

你可以选择利用这一点，使用专门读取固定宽度格式数据的函数（例如 `read.fwf()`）。然而，这种方法令人沮丧的地方在于，你必须指定这些宽度是多少。这可能相当繁琐，特别是当你的数据集有很多列和/或很多行时。不过，好处是文件可以稍微小一些，因为数据提供者不必浪费字符在分隔符上。

在下面的示例中，我们指定的宽度包括了数字左侧的空白。另一方面，如果我们指定 `widths=c(2,2,4,4,1)`，它包括了数字*右侧*的空格，那么列将被识别为字符。

```
d <- read.fwf("data/o-ring-erosion-only.data",
             widths = c(1,2,3,4,3)) # 或者尝试 c(2,2,4,4,1)
str(d)
## 'data.frame':	23 obs. of  5 variables:
## $ V1: int  6 6 6 6 6 6 6 6 6 6 ...
## $ V2: int  0 1 0 0 0 0 0 0 1 1 ...
## $ V3: int  66 70 69 68 67 72 73 70 57 63 ...
## $ V4: int  50 50 50 50 50 50 100 100 200 200 ...
## $ V5: int  1 2 3 4 5 6 7 8 9 10 ...
```

如果你需要读取一些不具备表格结构的文本数据，那么你可能需要 `readLines()`。此函数将读取所有文本，将每一行分隔为 `character` 向量的一个元素，并且不会尝试将行解析为列。可以使用[第 3.9 节](#section-3.9)中的技术进行进一步处理。

```
html_data <- readLines("data/Google.html", warn = FALSE)
head(html_data, 1)
## [1] "<!DOCTYPE html>"
```

你们中的一些人可能在读取上述数据时遇到了困难。如果你的机器的默认字符编码与我的不同，就会发生这种情况。例如，如果你的字符编码是“GBK”[^3]，那么你可能会收到类似“在输入连接上发现无效输入”的警告消息。此消息意味着你的机器无法识别数据集中的某些字符。

不过，这些错误很容易修复，所以不用担心。只需在读取数据的函数中指定一个编码参数即可。

```
tmp <- read.table("data/Google.html", sep = "~",
                  fileEncoding = "UTF-8") # 使错误消失
```

## 9.3 使用 Pandas 读取文本文件

Pandas 可以读取多种不同的文件格式。[^4] 我在这里只提及几个函数。

[^3]: https://en.wikipedia.org/wiki/GBK_(character_encoding)
[^4]: https://pandas.pydata.org/pandas-docs/stable/reference/io.html

回想一下 R 有 `read.table()` 和 `read.csv()`，它们非常相似。在 Pandas 中，`pd.read_csv()`[^5] 和 `pd.read_table()`[^6] 也有很多共同点。它们的主要区别也在于默认的列分隔符。

回想一下上面的 O 型环数据。列*不是*用逗号分隔的，所以如果我们将其视为逗号分隔文件，生成的 Pandas `DataFrame` 将缺少除一列之外的所有列。

```
import pandas as pd
d = pd.read_csv("data/o-ring-erosion-only.data")
d.shape # 只有一列，并且少了一行
## (22, 1)
d.columns # 列标签是数据
## Index(['6 0 66 50 1'], dtype='object')
```

默认情况下，`pd.read_csv()` 期望有列标签，这也是一个问题。然而，与 R 不同，`header=` 参数不期望是布尔值。你需要提供一个 `None`。分隔符也需要恰到好处。

```
pd.read_csv("data/o-ring-erosion-only.data",
            header=None, sep = " ").head(2) # 1 个空格：不行
## 0  1  2  3     4    5    6
## 0  6  0  66 NaN 50.0  NaN  1.0
## 1  6  1  70 NaN 50.0  NaN  2.0
pd.read_csv("data/o-ring-erosion-only.data",
            header=None, sep = "\t").head(2) # 制表符：不行
## 0
## 0  6 0 66 50 1
## 1  6 1 70 50 2
pd.read_table("data/o-ring-erosion-only.data",
              header=None).head(2) # 默认分隔符是制表符，所以不行
## 0
## 0  6 0 66 50 1
## 1  6 1 70 50 2
pd.read_csv("data/o-ring-erosion-only.data",
            header=None, sep = "\s+").head(2) # 1 个或多个空格：可以
## 0  1  2  3  4
## 0  6  0  66 50  1
## 1  6  1  70 50  2
```

[^5]: https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html
[^6]: https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_table.html

读取固定宽度文件的方式与我们在 R 中所做的几乎相同。下面是一个示例。

```
d = pd.read_fwf("data/o-ring-erosion-only.data",
                widths = [1,2,3,4,3], header=None) # 尝试 [2,2,4,4,1]
d.info()
## <class 'pandas.core.frame.DataFrame'>
## RangeIndex: 23 entries, 0 to 22
## Data columns (total 5 columns):
## #   Column  Non-Null Count  Dtype
## ---  ------  --------------  -----
## 0   0       23 non-null     int64
## 1   1       23 non-null     int64
## 2   2       23 non-null     int64
## 3   3       23 non-null     int64
## 4   4       23 non-null     int64
## dtypes: int64(5)
## memory usage: 1.0 KB
```

如果你选择了 widths=[2,2,4,4,1]，那么尾随的空白将导致 Pandas 将数据类型识别为 object。它没有被识别为字符串的原因是字符串可以有不同的长度，并且所有字符串类型都指定了最大长度。如果你想强制指定最大长度，可能会有一些速度优势。在下面的示例中，我们使用 d.astype()<sup>7</sup> 将两列的类型转换为 pd.StringDtype<sup>8</sup>。

```
d = pd.read_fwf("data/o-ring-erosion-only.data",
                widths = [2,2,4,4,1], header=None)
list(d.dtypes)[:4]
## [dtype('int64'), dtype('int64'), dtype('O'), dtype('O')]
d = d.astype({2:'string', 3:'string'})
list(d.dtypes)[:4]
## [dtype('int64'), dtype('int64'), StringDtype, StringDtype]
```

就像在 R 中一样，你可能会遇到文件的编码问题。例如，以下操作将无法进行，因为文件包含中文字符。如果你

> <sup>7</sup>https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.astype.html
<sup>8</sup>https://pandas.pydata.org/docs/reference/api/pandas.StringDtype.html#pandas.StringDtype

通常处理的是 UTF-8 编码的文件，如果尝试运行以下代码，你会收到 `UnicodeDecodeError` 错误。

```python
pd.read_csv("data/message.txt")
```

然而，当你指定 `encoding="gbk"` 时，错误信息就消失了。

```python
pd.read_csv("data/message.txt", encoding="gbk")
## Empty DataFrame
## Columns: [□□□□]
## Index: []
```

你也可以用 Python 读取非结构化、非表格数据。使用内置的 `open()` 函数以读取模式打开文件，然后使用 `f.readlines()` 返回一个字符串列表。

```python
f = open("data/Google.html", "r")
d = f.readlines()
d[:1]
## ['<!DOCTYPE html>
']
print(type(d), type(d[0]))
## <class 'list'> <class 'str'>
```

## 9.4 在 R 中保存数据

保存数据对于保存你的进度很重要。例如，有时运行一个执行数据清理的脚本可能需要很长时间。保存进度可以让你免于多次运行该脚本的责任。

在 R 中，存储数据有很多选择。我将提到两种：将数据写入纯文本文件，以及保存序列化对象。

Python 内置的更多编码选项列表可在此处查看。
https://docs.python.org/3/library/codecs.html#standard-encodings
https://docs.python.org/3/library/functions.html#open

### 9.4.1 在 R 中写出表格化纯文本数据

如果你想将表格数据写入文本文件，请使用 `write.table()` 或 `write.csv()`。你必须至少指定两个参数：第一个参数是你的 R 对象（通常是 `matrix` 或 `data.frame`），第二个参数是你硬盘上的文件路径。

这是一个将 `d` 写入名为 "oring_out.csv" 文件的示例。我选择包含列名，但不包含行名。我还使用逗号来分隔列。

```r
write.table(d, file = "data/oring_out.csv",
            col.names = TRUE, row.names = FALSE, sep = ";")
```

上述操作不会在 R 控制台打印任何内容，但我们可以使用文本编辑器查看硬盘上的原始文本文件。以下是前三行。

```
"V1";"V2";"V3";"V4";"V5"
6;0;66;50;1
6;1;70;50;2
```

### 9.4.2 R 中的序列化

或者，你也可以选择以**序列化**形式存储数据。使用这种方法，你仍然是将数据以更持久的方式保存到硬盘上，但存储格式通常更节省内存。

> 回想一下，写出数据的一个常见原因是保存你的进度。当你想保存进度时，问自己一个问题很重要：“将我的进度保存为序列化对象更好，还是保存为原始文本文件更好？”
> 在做这个决定时，请考虑*通用性*。一方面，原始文本文件更通用，可以在更多地方使用。另一方面，通用性往往容易出错。
> 例如，假设你想保存一个清理过的 `data.frame`。你确定你会记得将那一列字符串存储为 `character` 而不是 `factor` 吗？使用这个 `data.frame` 的任何代码是否要求这一列必须是这种格式？

例如，让我们将对象 `d` 保存到名为 `oring.rds` 的文件中。

```r
saveRDS(d, file = "data/oring.rds")
rm(d)
exists("d")
## [1] FALSE
```

使用 `saveRDS()` 保存后，我们可以自由地使用 `rm()` 删除变量，因为它可以在以后读回。为此，请调用 `readRDS()`。这个文件具有 R 识别的特殊格式，因此你无需担心从纯文本文件读取数据时通常会遇到的任何困难。此外，`.rds` 文件通常更小——`oring.rds` 只有 248 字节，而 "oring_out.csv" 是 332 字节。

```r
d2 <- readRDS(file = "data/oring.rds")
head(d2, 3)
## V1 V2 V3 V4 V5
## 1  6  0 66 50  1
## 2  6  1 70 50  2
## 3  6  0 69 50  3
```

你也可以一次序列化多个对象！惯例是这些文件以 `.RData` 后缀结尾。使用 `save()` 或 `save.image()` 保存整个全局环境，并使用 `load()` 或 `attach()` 恢复它。

```r
rm(list=ls()) # remove everything
a <- 1
b <- 2
save.image(file = "data/my-current-workspace.RData")
rm(list=ls())
load("data/my-current-workspace.RData")
ls() # print all objects in your workspace
## [1] "a" "b"
```

## 9.5 在 Python 中保存数据

### 9.5.1 在 Python 中写出表格化纯文本数据

你可以使用多种名为 `to_*()` 的 DataFrame 方法写出表格数据。`pd.DataFrame.to_csv()` 与 R 中的 `write.csv()` 有很多共同之处。下面我们把 `d` 写入名为 `oring_out2.csv` 的文件。

```python
import pandas as pd
d = pd.read_csv("data/o-ring-erosion-only.data",
                header=None, sep="\s+")
d.to_csv("data/oring_out2.csv",
         header=True, index=False, sep=",")
```

以下是该文件在文本编辑器中前几行的样子。

```
0,1,2,3,4
6,0,66,50,1
6,1,70,50,2
```

### 9.5.2 Python 中的序列化

序列化功能在 Python 中很容易获得，就像在 R 中一样。在 Python 中，`pickle` 和 `cPickle` 库可能是最常用的。使用这些库序列化对象被称为对对象进行 *pickling*。

Pandas 在每个 DataFrame 上都有一个 `.to_pickle()` 包装方法。一旦 pickled 对象被保存，就可以使用 `pd.read_pickle()` 将文件读回 Python。这些函数非常方便，因为它们调用了所有必需的 pickle 代码并隐藏了相当多的复杂性。

这是一个写出 `d` 然后读回 pickled 对象的示例。在 Python 3 中，pickled 对象的文件后缀通常是 `.pickle`，但也有许多其他选择。

```python
d.to_pickle("data/oring.pickle")
del d
d_is_back = pd.read_pickle("data/oring.pickle")
d_is_back.head(2)
## 0  1   2   3  4
## 0  6  0  66  50  1
## 1  6  1  70  50  2
```

> 不幸的是，"oring.pickle"（1,676 字节）比原始文本文件 "o-ring-erosion-only.data"（322 字节）大得多。这有两个原因。首先，原始数据集很小，因此 pickling 这个对象的开销相对明显；其次，我们没有利用任何压缩。如果你使用类似 `d_is_back.to_pickle("data/oring.zip")` 的方法，它会变得更小。

在 Python 中，与 R 不同，序列化当前内存中的所有对象更加困难。这是可能的，但可能需要使用第三方库。

说到第三方代码，有许多库在 R 和 Python 中都提供了替代的序列化解决方案。本文不讨论任何这些库。但是，我将提到其中一些可能提供以下组合：提高读写速度、减少所需内存、提高安全性、提高人类可读性以及多种编程语言之间的互操作性。如果其中任何一项听起来可能有益，我鼓励你进行进一步研究。

## 9.6 练习

### 9.6.1 R 问题

1. 再次考虑名为 "gspc.csv" 的数据集，其中包含标普 500 指数的每日开盘价、最高价、最低价和收盘价。

    a) 将此数据集读取为 `data.frame`，并将其命名为 `myData`。不要在作业提交中包含实现此操作的代码。
    b) 将此对象写出为 `myData.rds`。完成后，从内存中删除 `myData`。不要在作业提交中包含实现此操作的代码。
    c) 读取 `myData.rds`，并将变量存储为 `financialData`。*请*在项目提交中包含实现此操作的代码。确保此代码假设 `myData.rds` 与代码文件 `io_lab.R` 在同一文件夹中。

### 9.6.2 Python 问题

1. 我们将使用本章中提到的 "Google.html" 数据集。

    a) 使用 `open()` 打开 "Google.html" 文件。将函数的输出存储为 `my_file`。
    b) 使用文件的 `.readlines()` 方法将文件内容写入名为 `html_data` 的 `list`。
    c) 将 `list` 强制转换为包含一列名为 `html` 的 `DataFrame`。
    d) 创建一个名为 `nchars_ineach` 的 `Series`，存储每行文本的字符数。提示：`Series.str` 属性有许多有用的方法。
    e) 创建一个名为 `num_div_tags` 的 `int` 类型变量，保存短语 "<div>" 在文件中出现的总次数。

2. 考虑名为 "gspc.csv" 的数据集，其中包含标普 500 指数的每日开盘价、最高价、最低价和收盘价。

    a) 将此数据集读取为 `DataFrame`，并将其命名为 `my_data`。不要在作业提交中包含实现此操作的代码。
    b) 将此对象写出为 "my_data.pickle"。完成后，从内存中删除 `my_data`。不要在作业提交中包含实现此操作的代码。
    c) 读取 "my_data.pickle"，并将变量存储为 `financial_data`。*请*在项目提交中包含实现此操作的代码。确保此代码假设 "my_data.pickle" 与代码文件 `io_lab.py` 在同一文件夹中。

## 10 使用第三方代码

在使用第三方代码之前，必须先安装它。安装之后，还需要将其“加载”到你的会话中。我将在 R 和 Python 中分别描述这两个步骤。

### 10.1 在 R 中安装包

在 R 中，有成千上万个免费的、用户创建的**包**（Lander, 2017）。你可以从*综合 R 档案网络*<sup>1</sup>下载其中的大部分。你也可以从其他发布平台下载包，例如 Bioconductor<sup>2</sup> 或 Github<sup>3</sup>。从 CRAN 安装更为常见，而且极其简单。只需使用 `install.packages()` 函数即可。这可以在你的 R 控制台中运行，因此无需在命令行中输入。

```
install.packages("thePackage")
```

### 10.2 在 Python 中安装包

在 Python 中，安装包更为复杂。命令必须在命令行中编写，并且存在多个包管理器。这并不奇怪，因为 Python 在数据科学以外的领域应用比 R 更为广泛。

如果你遵循了本文前面的建议，那么你已经安装了 Anaconda。这意味着你通常会使用 `conda` 命令<sup>4</sup>。也提供了图形用户界面。

```
conda install the_package
```

有些包无法使用此方法安装。有关这种情况的更多信息，请参见此处。<sup>5</sup>

### 10.3 在 R 中加载包

在你的机器上安装后，第三方代码需要被“加载”到你的 R 或 Python 会话中。

在 R 中加载一个包相对简单，但当不同的变量共享相同的名称时，可能会出现复杂情况。这种情况相对常见，因为

- 很容易在全局环境中创建一个与你不知道的另一个对象同名的变量，而且
- 你加载的不同包有时会意外地共享名称。

从基础开始，以下是加载第三方代码包的方法。只需在你的 R 控制台中输入以下内容。

```
library(thePackage)
```

你也可以使用 `require()` 函数，当请求的包未找到时，其行为略有不同。

为了更深入地理解这一点，我们需要再次讨论**环境**。我们之前在 6.3 中讨论过这些，但仅限于用户定义函数的上下文。当我们使用 `library()` 加载一个包时，我们通过将其所有内容放入该包的环境中来使其可用。

一个环境<sup>6</sup>保存对象的名称。通常有多个环境，每个环境保存不同的函数和变量集。你定义的所有变量都在一个环境中，你加载的每个包都有自己的环境，所有 R 预加载的函数也有自己的环境。

> 形式上，每个环境是两样东西的配对：一个**框架**和一个**闭包**。框架是符号-值对的集合，闭包是指向父环境的指针。如果你在计算机科学课上听说过*链表*，这是一回事。

此外，所有这些环境都以链式结构连接。要查看你的机器上加载了哪些环境以及它们的加载顺序，请使用 `search()` 函数。这会显示**搜索路径**<sup>7</sup>，即你所有环境的有序序列。

或者，如果你使用的是 RStudio，搜索路径及其每个环境的内容会显示在“环境”窗口中（参见[图 10.1](#figure-10-1)）。你可以通过从下拉菜单中选择来查看你想要查看的环境。这允许你查看该特定环境中的所有变量。**全局环境**（即“.GlobalEnv”）默认显示，因为那是你存储在控制台中创建的所有对象的地方。

![](img/6db624ecbd33b1323c5d072d778e8ff8_149_0.png)

**图 10.1：** RStudio 中的环境窗口。

当你调用 `library(thePackage)` 时，该包会为其创建一个环境，并且它被*插入到全局环境和最近加载的包之间*。当你想通过名称访问一个对象时，R 会首先搜索全局环境，然后按顺序遍历搜索路径中的环境。这有几个重要的含义。

- 首先，**不要在全局环境中定义已经在另一个环境中命名的变量**。基础包中预加载了许多变量（要查看它们，请输入 `ls("package:base")`），如果你喜欢使用很多包，你就是在增加你应该避免使用的名称数量。
- 其次，**除非需要，否则不要 `library()` 加载一个包，如果加载了，请注意它会遮蔽之前加载的包中的所有名称**。好消息是，library 通常会打印警告，让你知道哪些名称被遮蔽了。坏消息是，这在某种程度上不受你控制——如果你需要两个包，那么它们可能有一个共享名称，你唯一能做的就是注意你加载它们的顺序。
- 第三，不要在通过 `source()` 加载到其他文件中的代码内使用 `library()`。例如，如果你在定义的函数内将一个包附加到搜索路径，任何使用你的函数的人都会失去对附加包顺序的控制。

如果存在名称冲突，并非一切都丢失了。变量并没有消失。只是引用它们稍微困难一些。例如，如果我加载 Hmisc（Harrell Jr et al., 2021），我会收到警告，提示 `format.pval` 和 `units` 现在被遮蔽了，因为它们是“package:base”中的名称。我仍然可以使用双冒号运算符（`::`）引用这些被遮蔽的变量。

```
r
library(Hmisc)
# 这现在指的是 Hmisc 的 format.pval
# 因为它最近被加载
format.pval
Hmisc::format.pval # 在这种情况下与上面相同
# 下面的代码是现在获取 base 的 format.pval 的唯一方法
base::format.pval
```

### 10.4 在 Python 中加载包

在 Python 中，你使用 `import` 语句来访问在另一个文件中定义的对象。它比 R 的 `library()` 函数稍微复杂一些，但也更灵活。要使名为 **the_package** 的包的内容可用，请在 Python 会话中输入*以下之一*。

```
import the_package
import the_package as tp
from the_package import *
```

为了描述这三种方法之间的差异，并强调重要的要点，并将其与上一节中的重要要点进行比较，我们需要讨论什么是 Python 模块、什么是包以及什么是 Python 命名空间。<sup>8</sup>

- Python **模块**<sup>9</sup>是一个 `.py` 文件，与你当前正在编辑的文件分开，其中包含函数和/或对象定义。<sup>10</sup>
- **包**<sup>11</sup>是一组模块。<sup>12</sup>
- **命名空间**<sup>13</sup>是“从名称到对象的映射”。

有了这些定义，我们可以定义 `importing`。根据 Python 文档<sup>14</sup>，“`[t]he import 语句结合了两个操作；它搜索命名的模块，然后将该搜索的结果绑定到本地作用域中的一个名称。`”

Python 查找模块的顺序称为搜索路径。但这与 R 的搜索路径不同。在 Python 中，搜索路径是查找*模块*的位置列表，而不是查找变量的位置列表。要查看它，请 `import sys`，然后输入 `sys.path`。

找到模块后，其内部的变量名对导入模块可用。这些变量在全局作用域中可用，但你用来访问它们的名称将取决于你使用的 `import` 语句类型。从那里，你使用的是我们在 6.6 中描述的相同作用域规则，这意味着 LEGB 缩写仍然适用。

<sup>1</sup> https://cran.r-project.org/
<sup>2</sup> https://www.bioconductor.org/
<sup>3</sup> https://github.com/
<sup>4</sup> https://docs.anaconda.com/anaconda/user-guide/tasks/install-packages/
<sup>5</sup> https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-pkgs.html#install-non-conda-packages
<sup>6</sup> https://cran.r-project.org/doc/manuals/R-lang.html#Environment-objects
<sup>7</sup> https://cran.r-project.org/doc/manuals/R-lang.html#Search-path
<sup>8</sup> 我避免提及 *R* 的命名空间和模块。这些是存在的东西，但它们与 Python 的命名空间和模块不同，并且不在本文的讨论范围内。
<sup>9</sup> https://docs.python.org/3/tutorial/modules.html
<sup>10</sup> 你编写的脚本就是模块。它们通常旨在从头到尾运行。其他非脚本模块只是一堆定义，供其他地方使用。
<sup>11</sup> https://docs.python.org/3/tutorial/modules.html#packages
<sup>12</sup> 有时包被称为*库*，但我会避免使用这个术语。
<sup>13</sup> https://docs.python.org/3/tutorial/classes.html#python-scopes-and-namespaces
<sup>14</sup> https://docs.python.org/3/reference/import.html#the-import-system

在两种语言中，一个（未限定的）变量名在任何时刻只能引用一个对象。这不一定与使用第三方代码有关——你可以重新定义对象，但不要指望在重新定义后还能访问旧对象。使用第三方代码时也可能发生同样的情况。

- 在 R 中，你必须注意 `library()` 和 `require()` 调用的顺序，因为存在潜在的*遮蔽*问题。
- 如果你不想担心遮蔽问题，就不要使用 `library()` 或 `require()`，而是使用 `::` 操作符来引用变量（例如 `coolPackage::specialFunc()`）。
- 在 Python 中，使用 `import package` 格式或 `import package as p` 格式加载包意味着你不需要担心导入的顺序，因为你将被强制限定变量名（例如 `package.func()` 或 `p.func()`）。
- 在 Python 中，如果你使用 `from package import foo` 或 `from package import *` 加载第三方代码，你就不需要限定变量名，但导入的对象会覆盖任何恰好与你导入内容同名的变量。

变量名的存储方式在 R 和 Python 之间只有细微差别。

- Python 命名空间类似于 R 环境，因为它们都保存名称-值对；然而
- Python 命名空间不同于 R 环境，因为它们没有被排列成排序列表。
- 此外，Python 模块可以组织成嵌套或树状结构，而 R 包总是具有扁平结构。

## 10.4.1 导入示例

在下面的示例中，我们以一种可以将其引用为 `np` 的方式导入整个 `numpy` 包。这减少了我们所需的输入量，但也防止了变量名冲突。然后我们使用 `normal()` 函数来模拟正态随机变量。此函数位于 `random` 子模块<sup>15</sup>中，该子模块是 `numpy` 中收集所有伪随机数生成功能的子模块。

<sup>15</sup>https://numpy.org/doc/stable/reference/random/index.html?highlight=random#module-numpy.random

```python
import numpy as np # import all of numpy
np.random.normal(size=4)
## array([ 0.38420175,  1.11162875,  0.04221629, -0.02261209])
```

这是点操作符（.）的一种用法。它也用于访问对象的属性和方法（更多相关信息将在第 14 章中介绍）。normal 位于 random 内部，而 random 本身又位于 np 内部。

作为第二个示例，假设我们对 scipy 包中的 stats 子模块<sup>16</sup>感兴趣。我们可以导入整个 scipy，但就像上面的示例一样，这意味着我们需要始终引用变量的模块、子模块和变量名。对于长程序，如果我们必须反复输入 scipy.stats.norm，这可能会变得繁琐。相反，让我们导入子模块（或子包）并忽略 scipy 的其余部分。

```python
from scipy import stats
stats.norm().rvs(size=4)
## array([-1.06461554,  1.18604057, -0.16099583,  1.50089071])
```

这样我们就不必每次使用 scipy.stats 中的内容时都输入 scipy。

最后，我们可以直接导入函数，并仅用一个字母来引用它。不过，这是非常不鼓励的。我们更有可能意外地重复使用名称 n。此外，n 不是一个非常具有描述性的名称，这意味着以后可能很难理解你的程序在做什么。

```python
from numpy.random import normal as n
n(size=4)
## array([ 1.01757426,  0.88102327, -0.65346708, -0.683219  ])
```

请记住，即使你没有导入任何内容，你也始终有意外重用名称的风险。例如，考虑以下代码。

```python
n = 3 # now you can't use n as a function
n()
```

这非常糟糕，因为现在你无法使用之前从 numpy.random 子模块导入的 n() 函数。换句话说，它不再是*可调用的*。上述代码的错误消息将类似于 TypeError: 'int' object is not callable。

<sup>16</sup>https://docs.scipy.org/doc/scipy/reference/tutorial/stats.html

使用 `dir()` 函数查看模块内部有哪些可用内容。这里有几个示例。将它们输入到你自己的机器中查看输出。

```python
python
dir(np) # numpy stuff
dir(__builtins__) #built-in stuff
```

## 10.5 练习

1. R 和 Python 的包安装过程有哪些重要区别？选择所有适用项。

    - a) 安装 R 包可以从 R 内部完成，而安装 Python 包可以在命令行中完成。
    - b) 安装 R 包通常可以使用相同的函数 `install.packages()`，而安装 Python 包可以使用各种包安装程序，如 `pip install` 和 `conda install`。
    - c) R 只有一个包仓库，而 Python 有多个。
    - d) Python 只有一个包仓库，而 R 有多个。

2. R 和 Python 的包加载过程有哪些重要的相似之处和不同之处？选择所有适用项。

    - a) R 和 Python 都有搜索路径。
    - b) R 的 `::` 操作符与 Python 的 `.` 操作符非常相似，因为它们都可以帮助访问包内的变量名。
    - c) Python 命名空间不同于 R 环境，因为它们没有被排列成排序列表。
    - d) R 中的 `library(package)` 类似于 Python 中的 `from package import *`，因为它允许你无需限定即可引用 `package` 中的所有变量。
    - e) Python 包可能有 `sub-modules`，而 R 的包没有。

3. 在 Python 中，一般来说，哪种导入方式是最好的？

    - import the_package
    - from the_package import *
    - import the_package as tp

4. 在 Python 中，一般来说，哪种导入方式是最差的？

    - import the_package
    - from the_package import *
    - import the_package as tp

5. 在 R 中，如果你想使用包中的函数 `func()`，是否总是必须先使用 `library(package)` 或 `require(package)`？

    - 是的，否则 `func()` 将不可用。
    - 不，你可以直接使用 `package::func()`，而无需调用任何执行预加载的函数。

![](img/6db624ecbd33b1323c5d072d778e8ff8_156_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 11 控制流

## 11.1 条件逻辑

我们在第 2 章讨论了布尔/逻辑对象。我们使用它们来

- 计算条件出现的次数，以及
- 对向量和数据框进行子集化。

另一种使用方法是条件执行代码。你可以根据布尔/逻辑值是否为真来选择执行代码。

这是 R<sup>1</sup> 中 if 语句的样子：

```r
myName <- "Taylor"
if(myName != "Clare"){
  print("you are not Clare")
}
## [1] "you are not Clare"
```

在 Python<sup>2</sup> 中，你不需要花括号，但缩进需要恰到好处，并且你需要一个冒号（Lutz, 2013）。

```python
my_name = "Taylor"
if my_name == "Taylor":
    print("hi Taylor")
## hi Taylor
```

可以有多个真值测试。要测试替代条件，你可以添加一个或多个 `else if`（在 R 中）或 `elif`（在 Python 中）块。第一个被发现为真的布尔块将执行，并且不会检查后续条件。

<sup>1</sup>https://cran.r-project.org/doc/manuals/r-release/R-lang.html#if
<sup>2</sup>https://docs.python.org/3/tutorial/controlflow.html#if-statements

如果没有 if 块或 else if/elif 块执行，else 块将始终执行。这就是为什么 else 块不需要查看布尔值。它们是否执行仅取决于前面块中的布尔值。如果没有 else 块，并且前面的条件都不为真，则不会执行任何操作。

```r
# in R
food <- "muffin"
if(food == "apple"){
    print("an apple a day keeps the doctor away")
}else if(food == "muffin"){
    print("muffins have a lot of sugar in them")
}else{
    print("neither an apple nor a muffin")
}
## [1] "muffins have a lot of sugar in them"
```

```python
# in Python
my_num = 42.999
if my_num % 2 == 0:
    print("my_num is even")
elif my_num % 2 == 1:
    my_num += 1
    print("my_num was made even")
else:
    print("you're cheating by not using integers!")
## you're cheating by not using integers!
```

## 11.2 循环

除非你使用循环，否则一行代码通常只做一件“事情”。写在循环内的代码将执行多次。
对我们来说最常见的循环是 for 循环。R<sup>3</sup> 中一个简单的 for 循环可能看起来像这样

<sup>3</sup>https://cran.r-project.org/doc/manuals/r-release/R-lang.html#for

## 11.3 练习

### 11.3.1 R 问题

1.  假设你有一个数值数据向量：$x_1, ..., x_n$。编写一个名为 `cappedMoveAve(dataVector)` 的函数，该函数接收一个向量并返回一个3期“封顶”移动平均值。请确保使用 `for` 循环。你应该使用的公式是

    $$y_t = \min\left(10, \frac{1}{3}\sum_{i=0}^{2} x_{t-i}\right).$$

    该函数应返回 $y_1, ..., y_n$ 作为一个向量。令 $y_1 = y_2 = 0$。

2.  假设我们有一个想要从中抽样的目标<sup>12</sup>分布：

    $$p(x) = \begin{cases} \frac{x^2(1-x)}{\int_0^1 y^2(1-y)dy} & 0 < x < 1 \\ 0 & \text{otherwise} \end{cases}$$

    分母 $\int_0^1 y^2(1-y)dy$ 是目标分布的归一化常数。你可能知道如何求解这个积分（它等于 1/12），但为了我们的示例，我们假设它对我们来说太难了。我们希望从 $p(x)$ 中抽样，但只能评估（而非抽样）其未归一化的版本 $f(x) := x^2(1-x)$。这种情况经常出现——想要从某个复杂的分布中抽样，而你只能评估其密度函数到一个比例常数。

    接下来，让我们为*提议分布*选择一个均匀分布：$q(x) = 1$，当 $0 < x < 1$。这意味着我们将从这个分布中抽样，因为它更容易。我们只需要以某种方式“调整”我们的样本，因为它与我们的目标分布不同。

    我们可以绘制所有三个函数（见图 11.1）。$p(x)$ 和 $q(x)$ 曲线下的面积是 1，因为它们是真正的概率密度函数。然而，$f(x)$ 不是。

    ![](img/6db624ecbd33b1323c5d072d778e8ff8_163_0.png)

    **图 11.1：** 可视化我们的三个函数。

    请注意，此算法允许使用其他提议分布。提议分布的唯一要求是其可能值的范围必须包含目标分布可能值的范围。

    a) 编写一个名为 `arSamp(n)` 的函数，使用接受-拒绝抽样从 $p(x)$ 中抽样。它应接受一个参数，该参数等于所需的样本数量。下面是接受-拒绝算法的一步。你需要进行多次迭代。迭代次数将是随机的，因为其中一些提议将不会被接受。

    # 算法 1：接受-拒绝抽样（一步）

    -   i. 找到 $M$，使得对于所有可能的 $x$，$M > \frac{f(x)}{q(x)}$（越小越好）。
    -   ii. 从 $q(x)$ 中抽样 $X$。
    -   iii. 从伯努利分布 $\left(\frac{f(X)}{q(X)M}\right)$ 中抽样 $Y \mid X$。
    -   iv. 如果 $Y = 1$，则返回 $X$。
    -   v. 否则，不返回任何内容。

3.  编写一个名为 `multiplyTwoMats(A,B)` 的函数，执行矩阵乘法。它应接受两个 `matrix` 参数：A 和 B。然后它应返回矩阵乘积 AB。使用两个嵌套的 `for` 循环来编写此函数。确保使用你通常用于矩阵乘法的工具 `%*%` 来测试此函数。

4.  假设你试图根据对应自变量 $x$ 的某些信息来预测 $Y$ 的值。进一步假设你有一个历史观测数据集 $(x_1, y_1), \dots, (x_n, y_n)$。提出预测的一种方法是使用 **Nadaraya—Watson 核回归** (Nadaraya, 1964) (Watson, 1964)。这种方法提供的预测只是所有历史观测数据点 $y_1, \dots, y_n$ 的加权平均值。对于给定的 $y_i$，如果 $x_i$ 与你正在获取预测的值 $x$ “接近”，则其权重会更大。另一方面，如果 $x_j$ 远离 $x$，则 $y_j$ 的权重会相对较小，因此该数据点不会对预测产生太大影响。

    编写一个名为 `kernReg(xPred,xData,yData,kernFunc)` 的函数，计算给定 $X = x$ 时 $Y$ 的 Nadaraya—Watson 预测估计值。不要在你的函数定义中使用 `for` 循环。公式是

循环用于重复执行代码。当你提前知道所需的迭代次数时，`for` 循环非常有用。如果迭代次数未知，那么你需要一个 `while` 循环。`while` 循环只有在条件被发现为真时才会终止。以下是在 R<sup>7</sup> 和 Python<sup>8</sup> 中的一些示例。

```r
# in R
keepGoing <- TRUE
while(keepGoing){
  oneOrZero <- rbinom(1, 1, .5)
  print(paste("oneOrZero:", oneOrZero))
  if(oneOrZero == 1)
    keepGoing <- FALSE
}
## [1] "oneOrZero: 0"
## [1] "oneOrZero: 0"
## [1] "oneOrZero: 1"
```

```python
# in Python
keep_going = True
while keep_going:
    one_or_zero = np.random.binomial(1, .5)
    print("one_or_zero: ", one_or_zero)
    if one_or_zero == 1:
        keep_going = False
## one_or_zero: 0
## one_or_zero: 1
```

<sup>7</sup>https://cran.r-project.org/doc/manuals/r-release/R-lang.html#while
<sup>8</sup>https://docs.python.org/3/reference/compound_stmts.html#while

以下是一些编写循环的技巧：

-   1. 如果你发现自己正在复制和粘贴代码，只是在每行代码中更改一小部分文本，你应该考虑使用循环。
-   2. 如果 `for` 循环适用于你试图做的事情，首先尝试找到一个能完成你想要的功能的替代函数。上面的例子只是创建了一个连续整数的 `vector/list`。有许多内置函数可以完成这个任务。在这种情况下避免使用循环将使你的程序更短、更易读，并且（可能）快得多。
-   3. 在循环和内置函数之间的第三种选择是尝试函数式方法。这将在最后一章中更详细地解释。
-   4. 注意 **差一** 错误<sup>a</sup>。迭代错误的序列是一个常见的错误，考虑到
    -   Python 从 0 开始计数，而 R 从 1 开始计数
    -   有时迭代 `i` 引用容器的第 `i-1` 个元素
    -   如果循环使用 `break`<sup>b</sup> 或 `continue/next` 语句<sup>c</sup>，其行为有时更难理解。
-   5. *不要硬编码变量*。换句话说，不要编写特定于你脚本当前草稿细节的代码。编写即使你的程序被输入不同数据，或者你需要计算其他密切相关的内容（例如，在不同数据集上运行相同的计算，或改变模拟次数，或在类似情况下多次绘制相同的图等）也能运行的代码。我可以保证，你编写的大多数代码都需要在许多不同的情况下运行。如果每次你决定做出更改时，你都需要在多个地方进行多次更改，那么你很有可能会错过至少一个。结果，你将在程序中引入一个错误，并浪费（有时是大量的）时间试图找到它。
-   6. 注意无限 `while` 循环。确保你的停止条件保证最终会变为真。

<sup>a</sup> https://en.wikipedia.org/wiki/Off-by-one_error
<sup>b</sup> https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Looping
<sup>c</sup> https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops

Python 还提供了一种替代方法来构建类似于我们在上面示例中构建的列表。它们被称为**列表推导式**<sup>9</sup>。这些很方便，因为你可以在一行代码中结合迭代和条件逻辑。

```python
[3*i for i in range(10) if i%2 == 0]
## [0, 6, 12, 18, 24]
```

你可能还想看看*生成器表达式*<sup>10</sup>和*字典推导式*<sup>11</sup>。

R 可以通过向量化接近复制上述行为，但条件部分在没有子集化的情况下很难实现。

```r
3*seq(0,9)[seq(0,9)%%2 == 0]
## [1]  0  6 12 18 24
```

```r
#in R
myLength <- 9
r <- vector(mode = "numeric", length = myLength)
for(i in seq_len(myLength)){
  r[i] <- i
}
r
## [1] 1 2 3 4 5 6 7 8 9
```

-   1. `seq_len(myLength)` 给我们一个向量。
-   2. `i` 是一个变量，它取 `seq_len(myLength)` 中找到的值。
-   3. 循环内部的代码（在花括号内）被重复执行，它可能引用也可能不引用动态变量 `i`。

以下是 Python<sup>4</sup> (Lutz, 2013) 中 `for` 循环的一个示例：

```python
#in Python
my_length = 9
r = []
for i in range(my_length):
  r.append(i)
r
## [0, 1, 2, 3, 4, 5, 6, 7, 8]
```

-   1. 毫不奇怪，Python 的语法选择使用缩进和冒号，而不是花括号和圆括号。
-   2. 循环内部的代码（在 `for` 行下面缩进）被重复执行，它可能引用也可能不引用动态变量 `i`。
-   3. Python 中的 `for` 循环更灵活，因为它们可以迭代许多不同类型的数据结构——在这个例子中，`range()` 返回一个 `range` 类型的对象<sup>5</sup>。
-   4. `range`<sup>6</sup> 不会一次生成序列中的所有数字，因此可以节省内存。如果你正在循环一个大型集合，并且不需要一次存储所有内容，这可能非常有用。然而，在这个例子中，`r` 是一个确实存储所有连续整数的列表。

<sup>4</sup>https://docs.python.org/3/tutorial/controlflow.html#for-statements
<sup>5</sup>https://docs.python.org/3/library/stdtypes.html#range
<sup>6</sup>https://docs.python.org/3/tutorial/controlflow.html#the-range-function

<sup>9</sup>https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions
<sup>10</sup>https://www.python.org/dev/peps/pep-0289/
<sup>11</sup>https://www.python.org/dev/peps/pep-0274/
<sup>12</sup>如果你好奇的话，这是 Beta(3, 2) 随机变量的密度。

## 11.3.2 Python 问题

1.

假设你带着10美元去赌场。你决定自己的策略是：玩到输光为止，或者玩到资金翻三倍为止。你玩的唯一游戏每次需要花费1美元。如果你输了，就损失那一美元。如果你赢了，除了拿回本金外，还能额外获得1美元。

a) 编写一个名为 `sim_night(p)` 的函数，模拟你一晚上的赌博过程。让它返回一个 Pandas Series，包含你一晚上资金的动态余额。例如，如果你连续输掉10局并提前回家，返回的 Series 包含 9,...,1,0。此函数只接受一个输入参数 p，即你玩的每一局游戏的获胜概率。

b) 使用 `for` 循环，以概率 `p=.5` 调用你的函数5000次。每次记录下玩的局数。将它们全部存储在一个名为 `simulated_durations` 的 Numpy 数组或 Pandas Series 中。

c) 计算 `simulated_durations` 的平均值。这是你对预期持续时间的蒙特卡洛估计。它与你理论上认为的值相比如何？

d) 执行相同的分析，以估计当 `p = .7` 时的预期持续时间。将你的答案存储为一个名为 `expec_duration` 的 `float` 类型变量。

2.

假设你有以下数据集。请在你的提交中包含以下代码片段。

```python
import numpy as np
import pandas as pd
my_data = pd.read_csv("sim_data.csv", header=None).values.flatten()
```

这个问题将演示如何实现 **自助法**（The Bootstrap，Efron, 1979），这是一种流行的非参数方法，用于理解感兴趣统计量的分布。主要思想是在*自助*数据集上反复计算你的统计量，这些数据集是从你的原始数据集 `my_data` 中随机有放回地抽取的。每个自助数据集的大小与原始数据集相同，每个自助数据集将产生一个统计量。收集所有这些随机统计量，它就是该统计量理论分布的一个良好近似。

a) 计算此数据集的均值，并将其存储为一个名为 `sample_mean` 的浮点数。

b) 计算5,000个自助样本均值。将它们存储在一个名为 `bootstrapped_means` 的 Numpy 数组中。使用 `for` 循环，并在循环内部，从长度为1000的数据集中有放回地抽样1000次。你可以使用函数 `np.random.choice()` 来完成此操作。

c) 计算这些自助均值的样本均值。这是样本均值*理论*均值/期望的一个良好估计。将其称为 `mean_of_means`。

d) 计算这些自助均值的样本方差。这是样本均值*理论*方差的一个良好估计。将其称为 `var_of_means`。

3.

编写一个名为 `ar_samp(n)` 的函数，使用接受-拒绝采样从 $p(x)$ 中采样。使用任何你喜欢的提议分布。它应该接受一个参数，该参数等于所需的样本数量。从以下目标分布中采样：

$$p(x) \propto f(x) := \exp[\cos(2\pi x)]x^2(1-x), \quad 0 < x < 1. \tag{11.4}$$

# 12

## 重塑与合并数据集

### 12.1 数据排序与排序

对数据集进行排序，例如升序排列，是一项常见任务。你可能需要这样做，因为

1.  排序和排名在*非参数统计*中很常见，
2.  你想检查数据集中最“极端”的观测值，
3.  这是生成可视化之前的预处理步骤。

在 R 中，一切都始于向量。你应该知道两个常用函数：`sort()` 和 `order()`。`sort()` 返回排序后的*数据*，而 `order()` 返回*顺序索引*。

```r
sillyData <- rnorm(5)
print(sillyData)
## [1] 0.3903776 0.5796584 1.4929115 0.3704896 -1.3450719
sort(sillyData)
## [1] -1.3450719 0.3704896 0.3903776 0.5796584 1.4929115
order(sillyData)
## [1] 5 4 1 2 3
```

`order()` 在你按特定列对数据框进行排序时很有用。下面，我们检查一个示例数据集（sas, 2021）中最贵的5款汽车。注意，我们需要先稍微清理一下 MSRP（一个字符向量）。我们使用函数 `gsub()` 在文本中查找模式，并用空字符串替换它们。

```r
carData <- read.csv("data/cars.csv")
noDollarSignMSRP <- gsub("$", "", carData$MSRP, fixed = TRUE)
carData$cleanMSRP <- as.numeric(gsub(",", "", noDollarSignMSRP,
                                        fixed = TRUE))
rowIndices <- order(carData$cleanMSRP, decreasing = TRUE)[1:5]
carData[rowIndices,c("Make", "Model", "MSRP", "cleanMSRP")]
```

```
## Make                Model    MSRP cleanMSRP
## 335     Porsche       911 GT2 2dr $192,465    192465
## 263 Mercedes-Benz         CL600 2dr $128,420    128420
## 272 Mercedes-Benz SL600 convertible 2dr $126,670    126670
## 271 Mercedes-Benz       SL55 AMG 2dr $121,770    121770
## 262 Mercedes-Benz         CL500 2dr  $94,820     94820
```

在 Python 中，Numpy 有 `np.argsort()`¹ 和 `np.sort()`²。

```python
import numpy as np
silly_data = np.random.normal(size=5)
print(silly_data)
## [-0.52817175 -1.07296862  0.86540763 -2.3015387   1.74481176]
print( np.sort(silly_data) )
## [-2.3015387  -1.07296862 -0.52817175  0.86540763  1.74481176]
np.argsort(silly_data)
## array([3, 1, 0, 2, 4]))
```

对于 Pandas 的 DataFrame，我发现大多数有用的函数都是附加在 DataFrame 类上的方法。这意味着，只要某物在 DataFrame 内部，你就可以使用点表示法。

```python
import pandas as pd
car_data = pd.read_csv("data/cars.csv")
car_data['no_dlr_msrp'] = car_data['MSRP'].str.replace("$", "",
                                                    regex = False)
no_commas = car_data['no_dlr_msrp'].str.replace(",","")
car_data['clean_MSRP'] = no_commas.astype(float)
car_data = car_data.sort_values(by='clean_MSRP', ascending = False)
car_data[["Make", "Model", "MSRP", "clean_MSRP"]].head(5)
```

```
## Make                Model    MSRP  clean_MSRP
## 334     Porsche       911 GT2 2dr $192,465    192465.0
## 262 Mercedes-Benz         CL600 2dr $128,420    128420.0
## 271 Mercedes-Benz SL600 convertible 2dr $126,670    126670.0
## 270 Mercedes-Benz SL55 AMG 2dr $121,770 121770.0
## 261 Mercedes-Benz CL500 2dr $94,820 94820.0
```

Pandas 的 DataFrame 和 Series 有一个 `.replace()`³ 方法。我们用它来移除 MSRP 列中的美元符号和逗号。注意，在使用之前，我们必须先访问 Series 列的 `.str` 属性。字符串处理完成后，我们使用 `astype()` 方法将其转换为浮点数 Series。

最后，对整个数据框进行排序本可以使用与我们在 R 中使用的代码相同的方法（即通过行索引进行原始子集化），但有一个名为 `sort_values()`⁴ 的内置方法可以为我们完成此操作。

### 12.2 堆叠数据集与并排放置

将数据集上下堆叠是一项常见任务。你可能需要这样做，如果

1.  你需要向数据框添加新行（或多行），
2.  你需要重新组合数据集（例如，重新组合训练/测试集），或者
3.  你正在逐步创建一个矩阵。

在 R 中，这可以使用 `rbind()`（“行绑定”的缩写）来完成。考虑以下示例，它使用了从（Albemarle County Geographic Data Services Office, 2021）查询的 GIS 数据，并使用（Ford, 2016）的代码进行了清理。

```r
realEstate <- read.csv("data/albemarle_real_estate.csv")
train <- realEstate[-1,]
test <- realEstate[1,]
str(rbind(test, train), strict.width = "cut")
## 'data.frame': 30381 obs. of 12 variables:
## $ YearBuilt : int 1769 1818 2004 2006 2004 1995 1900 1960 ..
## $ YearRemodeled: int 1988 1991 NA NA NA NA NA NA NA NA ...
## $ Condition : chr "Average" "Average" "Average" "Average" ..
```

## $ NumStories : num 1.7 2 1 1 1.5 2.3 2 1 1 1 ...
## $ FinSqFt : int 5216 5160 1512 2019 1950 2579 1530 800 9..
## $ Bedroom : int 4 6 3 3 3 3 4 2 2 2 ...
## $ FullBath : int 3 4 2 3 3 2 1 1 1 1 ...
## $ HalfBath : int 0 1 1 0 0 1 0 0 0 0 ...
## $ TotalRooms : int 8 11 9 10 8 8 6 4 4 4 ...
## $ LotSize : num 5.1 453.9 42.6 5 5.5 ...
## $ TotalValue : num 1096600 2978600 677800 453200 389200 ...
## $ City : chr "CROZET" "CROZET" "CROZET" "CROZET" ...
sum(rbind(test, train) != realEstate)
## [1] NA

上面的例子使用的是 `data.frames`。这个 `rbind()` 的例子使用的是矩阵对象。

```
rbind(matrix(1,nrow = 2, ncol = 3),
      matrix(2,nrow = 2, ncol = 3))
## [,1] [,2] [,3]
## [1,]    1    1    1
## [2,]    1    1    1
## [3,]    2    2    2
## [4,]    2    2    2
```

在 Python 中，你可以使用 `pd.concat()`[^5] 来堆叠数据框。它有很多选项，所以你可以随意查阅。你也可以用 `test.append(train)`[^6] 来替代下面的 `pd.concat()` 调用。请看下面使用阿尔伯马尔县房地产数据（Albemarle County Geographic Data Services Office, 2021）（Ford, 2016）的例子。

```
import pandas as pd
real_estate = pd.read_csv("data/albemarle_real_estate.csv")
train = real_estate.iloc[1:,]
test = real_estate.iloc[[0],] # 需要额外的方括号！
stacked = pd.concat([test,train], axis=0)
stacked.iloc[:3,:3]
## YearBuilt YearRemodeled Condition
## 0        1769        1988.0    Average
## 1        1818        1991.0    Average
## 2        2004          NaN    Average
(stacked != real_estate).sum().sum()
## 28251
```

请注意我们创建 `test` 时额外的方括号。如果你使用 `real_estate.iloc[0,]`，它会返回一个 `Series`，其中所有元素都被强制转换为相同的类型，这将无法与其余数据正确地进行 `pd.concat()`！

[^5]: https://www.google.com/search?client=safari&rls=en&q=pandas+concat&ie=UTF-8&oe=UTF-8
[^6]: https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.append.html

## 12.3 合并或连接数据集

如果你有两个不同的数据集，它们提供了关于相同实验单元的信息，你可以使用 **合并**（也称为 **连接**）操作将这两个数据集放在一起。在 R 中，你可以使用 `merge()` 函数<sup>7</sup>。在 Python 中，你可以使用 `.merge()` 方法<sup>8</sup>。

合并（或连接）数据集与将它们并排放置不同。将数据集并排放置不会重新排列数据的行，并且该操作要求两个输入数据集最初具有相同数量的行。另一方面，合并数据会以智能的方式将行匹配在一起，并且可以处理缺失或重复匹配的情况。在这两种情况下，结果数据集都会变宽，但在合并的情况下，输出可能最终包含更多或更少的行。

这里有一个说明性的例子。假设你有两组关于某个在线平台上个人账户的假定匿名数据。

```
# in R
baby1 <- read.csv("data/baby1.csv", stringsAsFactors = FALSE)
baby2 <- read.csv("data/baby2.csv", stringsAsFactors = FALSE)
head(baby1)
## idnum height.inches.          email_address
## 1     1             74 fakeemail123@gmail.com
## 2     3             66 anotherfake@gmail.com
## 3     4          62     notreal@gmail.com
## 4    23          62     notreal@gmail.com
head(baby2)
## idnum      phone                         email
## 1 3901283 5051234567             notreal@gmail.com
## 2  41823 5051234568      notrealeither@gmail.com
## 3 7198273 5051234568     anotherfake@gmail.com
```

<sup>7</sup> https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/merge
<sup>8</sup> https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.merge.html#pandas-dataframe-merge

你需要问自己的第一个问题是“*哪一列是这两个数据集之间共享的唯一标识符？*”在我们的例子中，它们都有一个“identification number”列。然而，这两个数据集来自不同的在线平台，这两个地方使用不同的方案来为用户编号。

在这种情况下，最好根据电子邮件地址进行合并。用户可能在这两个平台上使用不同的电子邮件地址，但有一个更强的保证，即匹配的电子邮件地址意味着你正在匹配正确的账户。列在每个数据集中命名不同，因此我们必须按名称指定它们。

```
# in R
merge(baby1, baby2, by.x = "email_address", by.y = "email")
## email_address idnum.x height.inches. idnum.y     phone
## 1 anotherfake@gmail.com       3             66 7198273 5051234568
## 2     notreal@gmail.com       4             62 3901283 5051234567
## 3     notreal@gmail.com      23             62 3901283 5051234567
```

在 Python 中，`merge()` 是附加到每个 `DataFrame` 实例的方法。

```
# in Python
baby1.merge(baby2, left_on = "email_address", right_on = "email")
## idnum_x height(inches)         email_address idnum_y     phone                         email
## 0       3             66 anotherfake@gmail.com 7198273 5051234568     anotherfake@gmail.com
## 1       4             62     notreal@gmail.com 3901283 5051234567         notreal@gmail.com
## 2      23             62     notreal@gmail.com 3901283 5051234567         notreal@gmail.com
```

电子邮件地址 `anotherfake@gmail.com` 和 `notreal@gmail.com` 存在于两个数据集中，因此每个电子邮件地址最终都会出现在结果数据框中。结果数据集中的行更宽，并且每个个体拥有更多的属性。

也要注意重复的电子邮件地址。在这种情况下，要么是用户使用相同的电子邮件注册了两个账户，要么是一个人使用另一个人的电子邮件地址注册了账户。在重复的情况下，两行都将与另一个数据框中的相同行匹配。

此外，在这种情况下，所有在两个数据集中都未找到的电子邮件地址都被丢弃了。这不一定是预期的行为。例如，如果我们想确保没有行被丢弃，那是可能的。然而，在这种情况下，对于在两个数据集中都未找到的电子邮件地址，一些信息将会缺失。回想一下，Python 和 R 处理缺失数据的方式不同（[第 3.8.2 节](https://example.com)）。

```
# in R
merge(baby1, baby2,
      by.x = "email_address", by.y = "email",
      all.x = TRUE, all.y = TRUE)
## email_address idnum.x height.inches. idnum.y      phone
## 1 anotherfake@gmail.com       3              66 7198273 5051234568
## 2  fakeemail123@gmail.com       1              74      NA         NA
## 3      notreal@gmail.com       4              62 3901283 5051234567
## 4      notreal@gmail.com      23              62 3901283 5051234567
## 5 notrealeither@gmail.com      NA              NA   41823 5051234568
```

```
# in Python
le_merge = baby1.merge(baby2,
                      left_on = "email_address", right_on = "email",
                      how = "outer")
le_merge.iloc[:5,3:]
## idnum_y        phone                     email
## 0      NaN          NaN                       NaN
## 1  7198273  5.051235e+09  anotherfake@gmail.com
## 2  3901283  5.051235e+09      notreal@gmail.com
## 3  3901283  5.051235e+09      notreal@gmail.com
## 4    41823  5.051235e+09 notrealeither@gmail.com
```

你可以看到在 Python 中它稍微更简洁一些。如果你熟悉 SQL，你可能听说过内连接和外连接。这就是 Pandas 从其参数名称中借鉴的一些地方[^9]。

[^9]: https://pandas.pydata.org/pandas-docs/version/0.15/merging.html#database-style-dataframe-joining-merging

最后，如果两个数据集在你要连接的列中都有多个值，结果可能比任一表都有更多的行。这是因为 *每一个可能的匹配* 都会出现。

```
# in R
first <- data.frame(category = c('a','a'), measurement = c(1,2))
merge(first, first, by.x = "category", by.y = "category")
## category measurement.x measurement.y
## 1        a             1             1
## 2        a             1             2
## 3        a             2             1
## 4        a             2             2
```

```
# in Python
first = pd.DataFrame({'category' : ['a','a'], 'measurement' : [1,2]})
first.merge(first, left_on = "category", right_on = "category")
## category  measurement_x  measurement_y
## 0        a              1              1
## 1        a              1              2
## 2        a              2              1
## 3        a              2              2
```

## 12.4 长格式与宽格式数据

## 12.4.1 R 中的长格式与宽格式

许多类型的数据可以存储在 **宽** 格式或 **长** 格式中。
经典的例子是来自 *纵向研究* 的数据。如果一个实验单元（在下面的例子中是一个人）随时间被反复测量，那么在长格式的数据集中，每一行将对应一个实验单元 *和* 一个观测时间。

```
peopleNames <- c("Taylor","Taylor","Charlie","Charlie")
fakeLongData1 <- data.frame(person = peopleNames,
                           timeObserved = c(1, 2, 1, 2),
                           nums = c(100,101,300,301))

fakeLongData1
## person timeObserved nums
```

## 12.4.1 R 中的长格式与宽格式

如果你对一个实验单元有多个观测值（在单个时间点），也可以使用长格式。这里是另一个例子。

```r
myAttrs <- c("attrA","attrB","attrA","attrB")
fakeLongData2 <- data.frame(person = peopleNames,
                           attributeName = myAttrs,
                           nums = c(100,101,300,301))

fakeLongData2
## person attributeName nums
## 1 Taylor        attrA  100
## 2 Taylor        attrB  101
## 3 Charlie       attrA  300
## 4 Charlie       attrB  301
```

如果你想将长格式数据集重塑为宽格式，可以使用 `reshape()` 函数。你需要指定哪些列对应实验单元，以及哪一列是“因子”变量。

```r
fakeWideData1 <- reshape(fakeLongData1,
                        direction = "wide",
                        timevar = "timeObserved",
                        idvar = "person",
                        varying = c("before","after"))
# ^ varying= 参数在新数据集中成为列名
fakeLongData1
## person timeObserved nums
## 1 Taylor            1  100
## 2 Taylor            2  101
## 3 Charlie           1  300
## 4 Charlie           2  301
fakeWideData1
## person before after
## 1 Taylor    100    101
## 3 Charlie   300    301
```

```r
# timevar= 在这里是一个误称
fakeWideData2 <- reshape(fakeLongData2,
                        direction = "wide",
                        timevar = "attributeName",
                        idvar = "person",
                        varying = c("attribute A","attribute B"))

fakeLongData2
## person attributeName nums
## 1 Taylor          attrA  100
## 2 Taylor          attrB  101
## 3 Charlie         attrA  300
## 4 Charlie         attrB  301

fakeWideData2
## person attribute A attribute B
## 1 Taylor         100         101
## 3 Charlie        300         301
```

`reshape()` 也可以反向操作：它可以将宽格式数据转换为长格式数据。

```r
reshape(fakeWideData1,
        direction = "long",
        idvar = "person",
        varying = list(c("before","after")),
        v.names = "nums")
## person time nums
## Taylor.1 Taylor    1  100
## Charlie.1 Charlie   1  300
## Taylor.2 Taylor    2  101
## Charlie.2 Charlie   2  301

fakeLongData1
## person timeObserved nums
## 1 Taylor            1  100
## 2 Taylor            2  101
## 3 Charlie           1  300
## 4 Charlie           2  301

reshape(fakeWideData2,
        direction = "long",
        idvar = "person",
        varying = list(c("attribute A","attribute B")),
        v.names = "nums")
## person time nums
## Taylor.1 Taylor    1  100
## Charlie.1 Charlie   1  300
## Taylor.2 Taylor    2  101
## Charlie.2 Charlie   2  301
fakeLongData2
## person attributeName nums
## 1 Taylor        attrA  100
## 2 Taylor        attrB  101
## 3 Charlie       attrA  300
## 4 Charlie       attrB  301
```

## 12.4.2 Python 中的长格式与宽格式

使用 Pandas，我们可以通过 `pd.DataFrame.pivot()`$^{10}$ 将长格式数据变宽，并通过 `pd.DataFrame.melt()`$^{11}$ 进行反向操作。

从长格式转为宽格式时，确保之后使用 `pd.DataFrame.reset_index()`$^{12}$ 方法来重塑数据并移除索引。这里有一个与上面类似的例子。

```python
import pandas as pd
fake_long_data1 = pd.DataFrame(
    {'person' : ["Taylor","Taylor","Charlie","Charlie"],
     'time_observed' : [1, 2, 1, 2],
     'nums' : [100,101,300,301]})
fake_long_data1
## person time_observed nums
## 0 Taylor             1  100
## 1 Taylor             2  101
## 2 Charlie            1  300
## 3 Charlie            2  301
pivot_data1 = fake_long_data1.pivot(index='person',
                                    columns='time_observed',
                                    values='nums')
fake_wide_data1 = pivot_data1.reset_index()
fake_wide_data1
## time_observed person    1    2
## 0       Charlie   300  301
## 1        Taylor   100  101
```

这里还有一个例子，展示了相同的功能——从长格式转为宽格式。

```python
people_names = ["Taylor","Taylor","Charlie","Charlie"]
attribute_list = ['attrA', 'attrB', 'attrA', 'attrB']
fake_long_data2 = pd.DataFrame({'person' : people_names,
                                'attribute_name' : attribute_list,
                                'nums' : [100,101,300,301]})

fake_wide_data2 = fake_long_data2.pivot(index='person',
                                        columns='attribute_name',
                                        values='nums').reset_index()

fake_wide_data2
## attribute_name person  attrA  attrB
## 0       Charlie    300    301
## 1        Taylor    100    101
```

以下是一些反向操作的例子：使用 `pd.DataFrame.melt()`$^{13}$ 从宽格式转为长格式。第一个例子通过整数指定值列。

```python
fake_wide_data1
## time_observed person    1    2
## 0       Charlie   300  301
## 1        Taylor   100  101
fake_wide_data1.melt(id_vars = "person", value_vars = [1,2])
## person time_observed  value
## 0 Charlie             1    300
## 1  Taylor             1    100
## 2 Charlie             2    301
## 3  Taylor             2    101
```

第二个例子使用字符串指定值列。

```python
fake_wide_data2
## attribute_name person  attrA  attrB
## 0       Charlie    300    301
## 1        Taylor    100    101
fake_wide_data2.melt(id_vars = "person",
                     value_vars = ['attrA','attrB'])
## person attribute_name  value
## 0 Charlie          attrA    300
## 1  Taylor          attrA    100
## 2 Charlie          attrB    301
## 3  Taylor          attrB    101
```

## 12.5 练习

### 12.5.1 R 问题

1. 回顾 car.data 数据集 (mis, 1997)，该数据集由 (Dua and Graff, 2017) 托管。
    a) 将数据集读入为 carData。
    b) 将第三列和第四列转换为有序因子。
    c) 按第三列然后第四列（同时）对数据排序。不要就地更改数据。而是将其存储为 ordCarData1。
    d) 按第四列然后第三列（同时）对数据排序。不要就地更改数据。而是将其存储为 ordCarData2。

2.

```r
day1Data <- data.frame(idNum = 1:10,
                       measure = rnorm(10))
day2Data <- data.frame(idNum = 11:20,
                       measure = rnorm(10))
```

    a) 假设 day1Data 和 day2Data 是两个独立的数据集，它们具有相同类型的测量值，但针对不同的实验单元。将 day1Data 堆叠在 day2Data 之上，并将结果称为 stackedData。
    b) 假设 day1Data 和 day2Data 是对相同实验单元的不同测量。将它们并排放置，并将结果称为 sideBySide。将 day1Data 放在前面，day2Data 放在后面。

3. 如果你处理随机矩阵，你可能需要**向量化**一个矩阵对象。这与编程中的“向量化”不同。相反，它的意思是通过将列堆叠在一起，将矩阵写成一个大的列向量。具体来说，如果你有一个 $n \times p$ 的实值矩阵 $\mathbf{X}$，那么

$$\text{vec}(\mathbf{X}) = \begin{bmatrix} \mathbf{X}_1 \\ \vdots \\ \mathbf{X}_p \end{bmatrix} \qquad (12.1)$$

其中 $\mathbf{X}_i$ 是第 $i$ 列，作为一个 $n \times 1$ 的列向量。我们将使用另一个运算符，**克罗内克积**：

$$\mathbf{A} \otimes \mathbf{B} = \begin{bmatrix} a_{11}\mathbf{B} & \cdots & a_{1n}\mathbf{B} \\ \vdots & \ddots & \vdots \\ a_{m1}\mathbf{B} & \cdots & a_{mn}\mathbf{B} \end{bmatrix}. \qquad (12.2)$$

如果 $\mathbf{A}$ 是 $m \times n$，$\mathbf{B}$ 是 $p \times q$，那么 $\mathbf{A} \otimes \mathbf{B}$ 是 $pm \times qn$。

    a) 编写一个名为 vec(myMatrix) 的函数。它的输入应该是一个矩阵对象。它的输出应该是一个向量。提示：矩阵对象以列优先顺序存储。
    b) 编写一个名为 unVec(myVector, nRows) 的函数，它接受向量化后的矩阵作为向量，将其分割成具有 nRows 个元素的元素，然后将它们并排放置成一个矩阵。
    c) 编写一个名为 stackUp(m, BMat) 的函数，返回 $\mathbf{1}_m \otimes \mathbf{B}$，其中 $\mathbf{1}_m$ 是一个长度为 $m$ 的全1列向量。你可以用 %x% 检查你的工作，但不要在函数中使用它。
    d) 编写一个名为 shoulderToShoulder(n, BMat) 的函数，返回 $\mathbf{1}_n^\top \otimes \mathbf{B}$，其中 $\mathbf{1}_n^\top$ 是一个长度为 $n$ 的全1行向量。你可以用 %x% 检查你的工作，但不要在函数中使用它。

$^{10}$ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.pivot.html#
$^{11}$ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.melt.html?highlight=melt
$^{12}$ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.reset_index.html#
$^{13}$ https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.melt.html?highlight=melt

## 12.5 练习

4.

本题使用战争关联项目<sup>14</sup>中的“武装州际争端（v5.0）”（Palmer 等人，0）数据集。本题涉及四个 .csv 文件。MIDA 5.0.csv 包含了从 1816 年 1 月 1 日至 2014 年 12 月 31 日期间每次武装州际争端的基本属性。MIDB 5.0.csv 描述了每次争端的参与者。MIDI 5.0.csv 包含了每次武装州际事件的基本要素，而 MIDIP 5.0.csv 描述了每次事件的参与者。

- a) 读取这四个数据集，并分别命名为 mida、midb、midi 和 midp。注意将所有 -9 的实例转换为 NA。
- b) 检查 midb 中所有 dispnum 列等于 2 的行。不要永久修改 midb。这两行是否对应同一场冲突？如果是，将 sameConflict 赋值为 TRUE。否则，赋值为 FALSE。
- c) 根据争端编号列（dispnum）将前两个数据集连接起来。将结果数据框命名为 join1。无需处理任何重复列的问题。
- d) 在上一题中，执行内连接和外连接是否存在差异？如果存在差异，将 theyAreNotTheSame 赋值为 TRUE。否则，赋值为 FALSE。
- e) 根据 incidnum 将最后两个数据集连接起来，并将结果命名为 join2。对于本题，内连接和外连接是否存在差异？为什么？无需处理任何重复列的问题。
- f) 代码手册提到最后两个数据集的时间范围不如前两个久远。假设我们只关心 join2 中的事件。以一种方式合并 join2 和 join1，使得来自 join1 的所有不需要的行被丢弃，而来自 join2 的所有行都被保留。将结果数据框命名为 midData。无需处理任何重复列的问题。
- g) 使用散点图展示最大持续时间与结束年份之间的关系。将每个国家绘制为不同的颜色。
- h) 创建一个名为 longData 的数据框，它包含来自 midp 的以下三列：incidnum（事件识别编号）、stabb（参与者国家缩写）和 fatalpre（精确死亡人数）。将其转换为“宽”格式。将新表格命名为 wideData。使用事件编号行作为唯一的行标识变量。

14 https://correlatesofwar.org/

- i) 附加题：识别 midData 中包含重复信息的所有列对，删除除一列外的所有列，并将列名改回其原始名称。

## 12.5.2 Python 问题

1.

再次回顾“car.data”数据集（mis, 1997）。

- a) 将数据集读取为 car_data。
- b) 按第三列然后第四列对数据进行排序。不要就地修改数据。而是将其存储在名称 ord_car_data1 下。
- c) 按第四列然后第三列对数据进行排序。不要就地修改数据。而是将其存储在名称 ord_car_data2 下。

2.

考虑以下随机数据集。

```
indexes = np.random.choice(np.arange(20),size=20,replace=False)
d1 = pd.DataFrame({'a' : indexes,
                   'b' : np.random.normal(size=20)})
d2 = pd.DataFrame({'a' : indexes + 20,
                   'b' : np.random.normal(size=20)})
```

- a) 假设 d1 和 d2 是两个独立的数据集，它们具有相同类型的测量值，但针对不同的实验单元。将 d1 堆叠在 d2 之上，并将结果命名为 stacked_data_sets。确保结果的索引是数字 0 到 39。
- b) 假设 d1 和 d2 是对相同实验单元的不同测量。将它们并排放置，并将结果命名为 side_by_side_data_sets。将 d1 放在前面，d2 放在后面。

3.

考虑以下两个数据集：

```
import numpy as np
import pandas as pd
dog_names1 = ['Charlie','Gus', 'Stubby', 'Toni','Pearl']
dog_names2 = ['Charlie','Gus', 'Toni','Arya','Shelby']
nicknames = ['Charles','Gus The Bus',np.nan,'Toni Bologna','Porl']
breed_names = ['Black Lab','Beagle','Golden Retriever','Husky',np.nan]
dataset1 = pd.DataFrame({'dog': dog_names1,
                        'nickname': nicknames})
dataset2 = pd.DataFrame({'dog':dog_names2,
                        'breed':breed_names})
```

- a) 以一种方式连接/合并两个数据集，使得每只狗都有一行，无论两个表是否都有该狗的信息。将结果命名为 `merged1`。
- b) 以一种方式连接/合并两个数据集，使得只有 `dataset1` 中的每只狗都有一行，无论是否有这些狗的品种信息。将结果命名为 `merged2`。
- c) 以一种方式连接/合并两个数据集，使得只有 `dataset2` 中的每只狗都有一行，无论是否有这些狗的昵称信息。将结果命名为 `merged3`。
- d) 以一种方式连接/合并两个数据集，使得所有行都具有完整信息。将结果命名为 `merged4`。

4.

让我们再次考虑 Fisher 的“鸢尾花”数据集（Fisher, 1988）。

- a) 读取 `iris.csv` 并将 DataFrame 存储为 `iris`。让它具有列名 'a'、'b'、'c'、'd' 和 'e'。
- b) 创建一个名为 `name_key` 的 DataFrame，用于存储长名称和短名称之间的对应关系。它应该有三行两列。长名称是 `iris` 第五列的唯一值。短名称是 's'、'vers' 或 'virg'。使用列名 'long name' 和 'short name'。
- c) 连接/合并两个数据集，为 `iris` 添加一个包含短名称信息的新列。不要覆盖 `iris`。而是给 DataFrame 一个新名称：`iris_with_short_names`。删除任何包含重复信息的列。
- d) 将 `iris_with_short_names` 的前四列列名更改为 `s_len`、`s_wid`、`p_len` 和 `p_wid`。使用 Matplotlib 创建一个包含 4 个子图的图形，排列成 2 × 2 的网格。在每个子图上，绘制这四列的直方图。确保使用 x 轴标签，以便查看者可以分辨每个子图中绘制的是哪一列。
- e) 让我们回到 `iris`。将其更改为长格式。将其存储为名为 `long_iris` 的 `DataFrame`。将列名按顺序设为 `row`、`variable` 和 `value`。最后，确保它按 `row` 然后 `variable` 同时/一次排序。

## 13 可视化

我在下面描述了 R 和 Python 中的一些绘图范式。请注意，这些描述很简短。更多细节可以轻松地将这些小节中的任何一个扩展成一整本教科书。

### 13.1 基础 R 绘图

R 自带一些内置绘图函数，如 `plot()`、`hist()` 和 `boxplot()`。其中许多函数位于 `package:graphics` 中，该包预加载到搜索路径中。另一方面，`plot()` 位于搜索路径中更高的 `package:base` 中——它是一个泛型方法，其方法可以存在于许多地方（例如在 `package:graphics` 或其他地方）。

基础绘图通常能满足你的大部分需求，因此我们将大部分时间用于学习它。然而，有大量第三方绘图库，如果你想使用某种特定的美学效果，或者想要针对特定情况（例如地理空间图）的专业绘图功能，可以考虑研究一下。

回顾我们的 Albemarle 房地产数据集（Albemarle County Geographic Data Services Office, 2021）（Ford, 2016）。

```r
df <- read.csv("data/albemarle_real_estate.csv")
str(df, strict.width = "cut")
## 'data.frame':	30381 obs. of  12 variables:
## $ YearBuilt     : int  1769 1818 2004 2006 2004 1995 1900 1960 ..
## $ YearRemodeled: int  1988 1991 NA NA NA NA NA NA NA NA ...
## $ Condition     : chr  "Average" "Average" "Average" "Average" ..
## $ NumStories    : num  1.7 2 1 1 1.5 2.3 2 1 1 1 ...
## $ FinSqFt       : int  5216 5160 1512 2019 1950 2579 1530 800 9..
## $ Bedroom       : int  4 6 3 3 3 3 4 2 2 2 ...
## $ FullBath      : int  3 4 2 3 3 2 1 1 1 1 ...
## $ HalfBath      : int  0 1 1 0 0 1 0 0 0 0 ...
```

## $ TotalRooms : int 8 11 9 10 8 8 6 4 4 4 ...
## $ LotSize : num 5.1 453.9 42.6 5 5.5 ...
## $ TotalValue : num 1096600 2978600 677800 453200 389200 ...
## $ City : chr "CROZET" "CROZET" "CROZET" "CROZET" ...

如果我们想大致了解阿尔伯马尔县的房价有多贵，可以使用直方图。这有助于我们可视化单变量数值变量/列。房价的（自然）对数以直方图形式绘制在[图 13.1](#fig:histogram)中。

```r
hist(log(df$TotalValue),
     xlab = "natural logarithm of home price",
     main = "Super-Duper Plot!")
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_188_0.png)

**图 13.1：** 一个简单的直方图。

我指定了 `xlab=` 和 `main=` 参数，但还有更多参数可以调整。请务必浏览文档中的选项（`?hist`）。

`plot()` 对于绘制*两个*单变量数值变量非常有用。这可以用于时间序列图（变量对时间）和散点图（一个变量对另一个变量）。有关两个散点图的示例，请参见[图 13.2](#fig:scatter)。

```r
par(mfrow=c(1,2))
plot(df$TotalValue, df$LotSize,
     xlab = "total value ($)", ylab = "lot size (sq. ft.)",
     pch = 3, col = "red", type = "b")
plot(log(df$TotalValue), log(df$LotSize),
     xlab = "log. total value", ylab = "log. lot size",
     pch = 2, col = "blue", type = "p")
abline(h = log(mean(df$LotSize)), col = "green")
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_189_0.png)

**图 13.2：** 一些散点图。

```r
par(mfrow=c(1,1))
```

我使用了许多可用参数中的一部分（输入 `?plot`）。`xlab=` 和 `ylab=` 分别指定 x 轴和 y 轴的标签。`col=` 是“color”（颜色）的缩写。`pch=` 是“point character”（点字符）的缩写。更改此参数会改变每个点使用的符号形状。`type=` 更通用一些，但与之相关。我通常用它来指定是否要用线连接这些点。

我在上面的代码中使用了其他几个函数。`abline()` 用于在图的顶部叠加线条。这些线条可以是水平的、垂直的，或者你可以用斜截式指定它们，或者通过提供一个线性模型对象。我还使用了 `par()` 来设置一个图形参数。图形参数 `par()$mfrow` 设置了多图可视化的布局。之后我将其设置回标准的 1 × 1 布局。

## 13.2 使用 ggplot2 绘图

ggplot2¹ 是一个流行的 R 语言第三方可视化包。Python 中也有具有类似外观和感觉的库（例如 plotnine²）。本小节提供了一个关于如何在 R 中使用 ggplot2 的简短教程，主要基于 (Wickham, 2016) 中提供的材料。其他关于 ggplot2 的优秀描述有 (Kabacoff, 2015) 和 (Chang, 2013)。

ggplot2 代码看起来与上一节³中的代码大不相同。在那里，我们会编写一系列函数调用，每个调用都会改变当前图形中的某些状态。在这里，我们调用不同的 ggplot2 函数，这些函数创建具有特殊行为的 S3 对象（关于 S3 对象的更多信息在 14.2.2 小节），然后我们将它们“相加”（即使用 + 运算符）。

这种新设计并不是为了鼓励你思考 S3 面向对象系统。相反，它是为了让你思考使用“图形语法”（Wilkinson, 2005）来制作可视化。ggplot2 使用了它自己的专业词汇，这些词汇取自这本书。在开始时，我将尝试慢慢介绍其中的一些词汇。

这个库的核心函数是 `ggplot()` 函数⁴。这个函数初始化图形；它是接收关于*哪个*数据集你想绘制以及*如何*绘制它的信息的函数。原始数据在第一个参数中提供。第二个参数 `mapping=` 更令人困惑。该参数应该用 `aes()` 函数构建。在 ggplot2 的术语中，`aes()` 构建一个**美学映射**。将“美学映射”视为可以稍后使用的存储信息——它将数据“映射”到图形的视觉属性。

考虑这个第一个示例，在你自己的控制台中输入以下内容。

```r
library(ggplot2)
ggplot(mpg, aes(x = displ, y = hwy))
```

¹https://ggplot2.tidyverse.org/index.html
²https://plotnine.readthedocs.io/en/stable/#
³就个人而言，我觉得它的语法更令人困惑，所以我倾向于更喜欢基础图形。然而，它非常流行，所以我确实认为在这里提到它很重要。
⁴https://www.rdocumentation.org/packages/ggplot2/versions/3.3.5/topics/ggplot

你会注意到关于代码和产生结果的几点：

1. 没有显示任何几何形状！
2. 显示了一个笛卡尔坐标系，x 轴和 y 轴是根据提供的美学映射创建的（通过输入 `summary(mpg$displ)` 和 `summary(mpg$hwy)` 来确认这一点）。
3. 轴标签取自提供给 `aes()` 的列名。

要显示几何形状（在 ggplot2 术语中称为 *geoms*），我们需要向图形添加**图层**[^5]。“图层”是一个相当宽泛的术语——它不仅适用于几何对象。事实上，在 ggplot2 中，图层几乎可以是任何东西：原始数据、汇总数据、转换后的数据、注释等。然而，添加几何对象图层的函数通常以 `geom_` 为前缀。在 RStudio 中，加载 ggplot2 后，输入 `geom_`，然后按 <Tab>（自动补全）查看一些选项。

考虑函数 `geom_point()`[^6]。它也返回一个具有特殊行为的 S3 实例。在 ggplot2 的术语中，它向图形添加一个散点图[^7]层。以下代码的结果显示在图 13.3 中。

```r
library(ggplot2)
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point()
```

注意，我们不需要向 `geom_point()` 提供任何参数——美学映射被新图层使用了。

你可以添加*许多*种类型的图层，并且在给定的图中不受任何数量的限制。例如，如果我们想添加一个标题，我们可以使用 `ggtitle()` 函数来添加一个标题层。与 `geom_point()` 不同，这个函数需要一个参数，因为所需的标题没有存储为美学映射。尝试在你自己的机器上运行以下代码。

```r
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point() +
  ggtitle("my favorite scatterplot")
```

[^5]: https://ggplot2-book.org/toolbox.html#toolbox
[^6]: https://www.rdocumentation.org/packages/ggplot2/versions/3.3.5/topics/geom_point
[^7]: https://ggplot2-book.org/getting-started.html#basic-use

![](img/6db624ecbd33b1323c5d072d778e8ff8_192_0.png)

**图 13.3：** 第二个散点图。

此外，请注意，如果我们更改美学映射，相同的图层将表现得非常不同。添加 `color=` 美学后的结果显示在图 13.4 中。

```r
ggplot(mpg, aes(x = displ, y = hwy, color = manufacturer)) +
  geom_point() +
  ggtitle("my favorite scatterplot")
```

如果我们想更精确地控制美学映射，可以使用**标度**<sup>8</sup>。在语法上，这些是我们“添加”（+）到图形中的东西，就像图层一样。然而，这些标度是用另一组函数构建的，其中许多以 `scale_` 为前缀。我们可以像这样更改轴的属性（见图 13.5）。

```r
base_plot <- ggplot(mpg,
                    aes(x = displ, y = hwy, color = manufacturer)) +
  geom_point() +
  ggtitle("my favorite scatterplot")
base_plot + scale_x_log10() + scale_y_reverse()
```

<sup>8</sup>https://ggplot2-book.org/scales.html#scales

![](img/6db624ecbd33b1323c5d072d778e8ff8_193_0.png)

**图 13.4：** 添加一些颜色。

![](img/6db624ecbd33b1323c5d072d778e8ff8_193_1.png)

**图 13.5：** 更改标度。

我们也可以用标度层更改绘图颜色。让我们添加一个名为 `fill=` 的美学，这样我们就可以用颜色来表示数值（非分类）列的值。这个数据集没有更多未使用的数值列，所以我们创建一个名为 `score` 的新列。我们还使用了一个名为 `geom_tile()` 的函数创建的新几何层（见图 13.6）。

```r
mpg$score <- 1/(mpg$displ^2 + mpg$hwy^2)
ggplot(mpg, aes(x = displ, y = hwy, fill = score )) +
  geom_tile()
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_194_0.png)

**图 13.6：** 更改填充。

如果我们不喜欢这些颜色，可以用标度层更改它们。就个人而言，我喜欢这个（见图 13.7）。

```r
mpg$score <- 1/(mpg$displ^2 + mpg$hwy^2)
ggplot(mpg, aes(x = displ, y = hwy, fill = score )) +
  geom_tile() +
  scale_fill_viridis_b()
```

不过，有很多选择。尝试自己运行以下代码，看看它会产生什么。

## 13.3 使用 Matplotlib 绘图

Matplotlib (Hunter, 2007) 是 Python 中的一个第三方可视化库。它是最古老且使用最广泛的库，因此，在我看来，它是开始在 Python 中制作图形的最佳方式。它也随 Anaconda 一起安装。

本简短介绍大量借鉴了 Matplotlib 网站上的众多教程<sup>9</sup>。我将从制作一个简单的图表开始，并对每一行代码进行注释。如果你有兴趣了解更多，(VanderPlas, 2016) 和 (McKinney, 2017) 也是非常好的资源。

<sup>9</sup>https://matplotlib.org/stable/tutorials/index.html

> 你可以使用“pyplot 风格”（例如 `plt.plot()`）或“面向对象风格”在 Matplotlib 中创建图形。尽管使用第一种方式制作简单图表更快，但我将只描述第二种。这是推荐的方法，因为它更具可扩展性。然而，第一种方式类似于 MATLAB 的语法。如果你熟悉 MATLAB，你可能也会考虑学习一点第一种风格。

```
import matplotlib.pyplot as plt    # 1
import numpy as np                 # 2
fig, ax = plt.subplots()           # 3
_ = ax.hist(np.random.normal(size=1000))  # 4
plt.show()                         # 5
```

**图 13.8：** 另一个简单的直方图。

图 13.8 展示了由上述代码生成的直方图。在第一行，我们导入了 `matplotlib` 的 `pyplot` 子模块。我们将其重命名为 `plt`，这个名字很短，可以节省一些输入。将其命名为 `plt` 遵循了最流行的命名约定。

其次，我们以一贯的方式导入 Numpy。Matplotlib 的编写是为了与 Numpy 数组配合工作。如果你想绘制一些数据，而它不在 Numpy 数组中，你应该先将其转换。

第三，我们调用 `subplots()` 函数，并使用*序列解包*将返回的容器解包为单独的对象，而不存储整个容器。“子图”听起来像是会在一个图形上制作许多不同的图表，但如果你查看文档<sup>10</sup>，行数和列数默认分别为一和一。

`plt.subplots()` 返回一个包含两个元素的元组<sup>11</sup><sup>12</sup>：一个 `Figure` 对象和一个或多个 `Axes` 对象。这两个类需要一些解释。

1.  `Figure` 对象<sup>13</sup>是你正在创建的整体可视化对象。它包含所有的绘图元素。如果你想保存所有的进度（例如使用 `fig.savefig('my_picture.png')`），你保存的是整个 `Figure` 对象。
2.  一个或多个 `Axes` 对象<sup>14</sup>包含在一个 `Figure` 对象中。每个都是“你认为的‘一个图表’<sup>15</sup>”。它们包含两个 `Axis` 对象（在二维绘图的情况下）或三个（在三维参数的情况下）。我们通常调用这些对象的方法来对图表进行更改。

在第四行，我们调用名为 `ax` 的 `Axes` 对象的 `hist()` 方法<sup>16</sup>。我们将 `.hist()` 的输出赋值给变量 `_`。这样做是为了抑制方法输出的打印，并且因为这个变量名是一个 Python 约定，表示该对象是临时的，不会在程序的后续部分使用。可用的图表类型远不止简单的直方图。每种类型都有自己的方法，你可以在文档<sup>17</sup>中浏览选项。

如果你想制作更复杂的图形，只需继续调用 `ax` 的不同方法。如果你想在同一图形中放置更多子图，请添加更多 `Axes` 对象。这里有一个使用官方 Matplotlib 教程<sup>18</sup>中一些代码的示例。由该代码生成的图表显示在[图 13.9](#figure-13-9)中。

<sup>10</sup>https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html#matplotlib-pyplot-subplots
<sup>11</sup>https://docs.python.org/3.3/library/stdtypes.html?highlight=tuple#tuple
<sup>12</sup>我们在第 2 章没有讨论元组，但你可以将它们视为类似于列表。它们是可以容纳不同类型元素的容器。不过，有几个关键区别：它们是用圆括号（例如 `('a')`）而不是方括号创建的，并且它们是不可变的而不是可变的。
<sup>13</sup>https://matplotlib.org/stable/api/figure_api.html#matplotlib.figure.Figure
<sup>14</sup>https://matplotlib.org/stable/api/axes_api.html#the-axes-class
<sup>15</sup>https://matplotlib.org/stable/tutorials/introductory/usage.html#axes
<sup>16</sup>https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.hist.html#matplotlib.axes.Axes.hist
<sup>17</sup>https://matplotlib.org/stable/api/axes_api.html#plotting

**图 13.9：** matplotlib 中的并排折线图。

```
# x values grid shared by both subplots
x = np.linspace(0, 2*np.pi, 100)

# create two subplots...one row two columns
fig, myAxes = plt.subplots(1, 2) # kind of like par(mfrow=c(1,2)) in R

# first subplot
myAxes[0].plot(x, x, label='linear')  # Plot some data on the axes.
## [<matplotlib.lines.Line2D object at 0x7f2e0412bef0>]
myAxes[0].plot(x, x**2, label='quadratic')  # Plot more data
## [<matplotlib.lines.Line2D object at 0x7f2e0413a048>]
myAxes[0].plot(x, x**3, label='cubic')  # ... and some more.
## [<matplotlib.lines.Line2D object at 0x7f2e0413a390>]
myAxes[0].set_xlabel('x label')  # Add an x-label to the axes.
## Text(0.5, 0, 'x label')
myAxes[0].set_ylabel('y label')  # Add a y-label to the axes.
## Text(0, 0.5, 'y label')
myAxes[0].set_title("Simple Plot")  # Add a title to the axes.
## Text(0.5, 1.0, 'Simple Plot')
myAxes[0].legend()  # Add a legend.

# second subplot
## <matplotlib.legend.Legend object at 0x7f2e042a4ac8>
myAxes[1].plot(x,np.sin(x), label='sine wave')
## [<matplotlib.lines.Line2D object at 0x7f2e0413aba8>]
myAxes[1].legend()
## <matplotlib.legend.Legend object at 0x7f2e0415df28>
plt.show()
```

<sup>18</sup>https://matplotlib.org/stable/tutorials/introductory/usage.html#the-object-oriented-interface-and-the-pyplot-interface

## 13.4 使用 Pandas 绘图

Pandas 提供了几个执行绘图的 `DataFrame` 和 `Series` 方法。这些方法大多只是 Matplotlib 代码的包装函数。它们是为了方便而编写的，因此，一般来说，使用 Pandas 绘图比使用 Matplotlib 更快。这里我描述了一些可用的选项，文档<sup>19</sup>为好奇的读者提供了更多细节。

`.plot()`<sup>20</sup> 方法非常全面，因为它允许你在许多不同的图表类型之间进行选择：折线图、水平和垂直条形图、直方图、箱线图、密度图、面积图、饼图、散点图和六边形图。如果你只想记住 Pandas 中绘图的一个函数名，那就是它。

如果你已经导入了 Pandas，你只需一行代码就可以制作出漂亮的图表。`.plot()` 的默认图表类型是折线图，因此如果你处理的是时间序列数据，通常需要输入的代码更少。

```
import pandas as pd
df = pd.read_csv("data/gspc.csv")
df.head()
## Index  GSPC.Open  GSPC.High  GSPC.Low  GSPC.Close  GSPC.Volume  GSPC.Adjusted
## 0  2007-01-03  1418.030029  1429.420044  1407.859985  1416.599976  3.429160e+09  1416.599976
## 1  2007-01-04  1416.599976  1421.839966  1408.430054  1418.339966  3.004460e+09  1418.339966
## 2  2007-01-05  1418.339966  1418.339966  1405.750000  1409.709961  2.919400e+09  1409.709961
```

<sup>19</sup> https://pandas.pydata.org/docs/user_guide/visualization.html#chart-visualization
<sup>20</sup> https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.plot.html

## 3  2007-01-08  1409.260010  1414.979980  1403.969971  1412.839966  2.763340e+09  1412.839966
## 4  2007-01-09  1412.839966  1415.609985  1405.420044  1412.109985  3.038380e+09  1412.109985
df['GSPC.Adjusted'].plot()
## <matplotlib.axes._subplots.AxesSubplot object at 0x7f2e04117da0>

选择非默认的绘图类型可以通过多种方式完成。你可以使用 `DataFrame` 的 `.plot` 访问器数据成员，也可以向 `.plot()` 的 `kind=` 参数传递不同的字符串。第三，某些绘图类型（例如箱线图和直方图）有其专用的方法。

```
df['returns'] = df['GSPC.Adjusted'].pct_change()
df['returns'].plot(kind='hist')
# same as df['returns'].plot.hist()
# same as df['returns'].hist()
## <matplotlib.axes._subplots.AxesSubplot object at 0x7f2e04117da0>
```

还有几个独立的绘图函数<sup>21</sup>（不是方法），它们接受 `DataFrames` 和 `Series` 对象。这些函数通常从 `pandas.plotting` 子模块中单独导入。
以下代码是创建“滞后图”的示例，它本质上是时间序列滞后值与非滞后值之间的散点图。与 `.plot()` 相比，此函数的主要优点在于，它不需要你构建额外的滞后值列，并且能提供良好的默认轴标签。

```
from pandas.plotting import lag_plot
lag_plot(df['returns'])
## <matplotlib.axes._subplots.AxesSubplot object at 0x7f2e04117da0>
```

# 13.5 练习

## 13.5.1 R 问题

1.  一个特定的二元高斯分布的密度函数为

$$f(x, y) = \frac{1}{2\pi} \exp \left[ -\frac{x^2 + y^2}{2} \right].$$

<sup>21</sup>https://pandas.pydata.org/docs/user_guide/visualization.html#visualization-tools

在此特定情况下，随机变量 $X$ 和 $Y$ 是独立的，每个都具有单位方差和零均值。在这种情况下，$X$ 的边缘分布是一个均值为 0、单位方差的正态分布：

$$g(x) = \frac{1}{\sqrt{2\pi}} \exp \left[ -\frac{x^2}{2} \right]. \tag{2}$$

a) 生成该二元密度的两个图。一个使用 `persp()`，另一个使用 `contour()`。
b) 生成该一元密度的第三个图。

2.  再次考虑来自战争关联项目$^{22}$的军事化国家间争端（v5.0）（Palmer 等人，0）数据集。该数据的描述已在上一章给出。请随意重用你在相关练习中使用的代码。

a) 使用散点图显示最大持续时间与结束年份之间的关系。将每个国家绘制为不同的颜色。

## 13.5.2 Python 问题

1.  重现第 15.2.1.1 节中的图 15.1，该图显示了简单的“样条”函数。请随意使用文本中任何可见的代码。

2.  钻石的“4C”——或解释钻石价格的四个最重要因素——是切工、颜色、净度和克拉。当这三个因素变化时，钻石的价格如何变化？

- 考虑来自 (Wickham, 2016) 的数据集 `diamonds.csv`，并绘制价格与克拉的关系图。
- 同时可视化其他分类因素。确定同时可视化所有四个因素的最优雅方式，并创建一个这样的图。确定同时可视化所有因素的最差方式，并也创建那样的图。

![](img/6db624ecbd33b1323c5d072d778e8ff8_202_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 第三部分

# 编程风格

![](img/6db624ecbd33b1323c5d072d778e8ff8_204_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 14
面向对象编程简介

**面向对象编程（OOP）** 是一种思考如何组织程序的方式。这种思维方式专注于对象。在下一章中，我们将专注于通过函数来组织程序，但现在我们坚持使用对象。我们已经从上一章了解了对象，那么这里有什么新内容呢？

区别在于我们现在正在创建自己的*类型*。在上一章中，我们学习了内置类型：浮点数、列表、数组、函数等。现在我们将广泛讨论如何在 R 和 Python 中创建自己的类型。这些用户定义的类型可以用作饼干模具。一旦我们有了饼干模具，我们就可以制作任意多的饼干！

我们不会深入探讨这一点，但了解代码的工作原理非常重要，这样我们才能更有效地使用它。例如，在 Python 中，我们经常编写像 `my_data_frame.doSomething()` 这样的代码。本章的内容将极大地描述我们如何创建具有自定义行为的自己的类型。

以下是一些有助于思考 OOP 的抽象概念。它们并非相互排斥，也不是 OOP 独有的，但理解这些术语将帮助你理解 OOP 的目的。稍后，当我们开始查看代码示例时，我会提醒你这些概念何时发挥作用。

- **组合** 指的是一种类型的对象*包含*另一种类型的对象的概念。例如，一个线性模型对象可以保存估计的回归系数、残差等。
- **继承** 发生在一个对象可以被视为另一种（或多种）类型时。例如，方差分析线性回归模型可能是广义线性模型的一个特例。
- **多态性** 是指程序员可以对不同类型的对象使用相同代码的概念。例如，R 和 Python 中的内置函数都可以处理各种不同类型的参数。
- **封装** 是隐藏复杂性的另一个说法。你是否必须理解你正在使用的包中的每一行代码？不需要，因为许多细节被有意地隐藏了。
- **模块化** 是一个与封装相关的概念——它意味着将某物分割成独立的部分。你如何将代码分割成不同的文件、不同的函数、不同的类——所有这些都与模块化有关。它促进了封装，并允许你一次只考虑几行代码。
- **接口**，位于你和你正在使用的代码之间，描述了*可以*发生什么，但没有描述*如何*发生。换句话说，它描述了一些功能，以便你可以决定是否要使用它，但没有足够的细节让你自己使其工作。例如，要能够估计一个复杂的统计模型，你所要做的就是查阅一些文档。¹ 换句话说，你只需要熟悉接口，而不是实现。
- 你正在使用的某些代码的 **实现** 详细描述了它*如何*工作。如果你是包作者，你可以“在幕后”更改代码的实现，理想情况下，你的最终用户永远不会注意到。

## 14.1 Python 中的 OOP

### 14.1.1 概述

在 Python 中，类²是用户定义的类型。当你定义自己的类时，你描述了它保存什么样的信息以及它的行为方式。

要定义自己的类型，请使用 `class` 关键字³。使用用户定义的类创建的对象有时称为 **实例**。它们根据类定义中编写的规则进行行为——它们总是以相同的方式将数据和/或函数捆绑在一起，但这些实例并不都具有相同的数据。

更清楚地说，类在其定义中可能包含以下两样东西。

- **属性（又称数据成员）** 是由类创建的实例“拥有”的数据片段。
- （实例）**方法** 是由类创建的实例“拥有”的函数。它们可以使用和/或修改属于类的数据。

¹ 尽管你可以这样做，但这并不意味着你*应该*这样做！
² https://docs.python.org/3/tutorial/classes.html
³ https://docs.python.org/3/tutorial/classes.html#class-definition-syntax

### 14.1.2 第一个例子

这是一个简单的例子。假设我们感兴趣的是根据数值数据 $x_1, ..., x_n$ 计算样本均值：
$$\bar{x}_n = \frac{\sum_{i=1}^n x_i}{n}. \tag{14.1}$$

在 Python 中，我们通常可以使用 `np.average` 非常容易地计算出这个数字。但是，此函数要求我们一次性传入所有数据。如果我们没有在任何给定时间拥有所有数据怎么办？换句话说，假设数据是间歇性到达的。我们可能会考虑利用样本均值的递归公式。
$$\bar{x}_n = \frac{(n-1)\bar{x}_{n-1} + x_n}{n} \tag{14.2}$$

我们如何在 Python 中编程实现这一点？第一个选项：我们可以创建一个变量 `my_running_ave`，在每个数据点到达后，我们可以

```
my_running_ave = 1.0
my_running_ave
## 1.0
my_running_ave = ((2-1)*my_running_ave + 3.0)/2
my_running_ave
## 2.0
my_running_ave = ((3-1)*my_running_ave + 2.0)/3
my_running_ave
## 2.0
```

这样做有几个问题。每次我们添加一个数据点，公式就会略有变化。每次我们更新平均值时，都必须编写不同的代码行。这增加了出现更多错误的可能性，使你的代码不太可能被其他人使用，也更难理解。而且，如果我们试图编码比运行平均值更复杂的东西呢？那将使情况变得更糟。
第二个选项：编写一个类来保存运行平均值，并且具有

1.  一个 `update` 方法，该方法在每次接收到新数据点时更新运行平均值，以及

## 14.1.3 添加继承

我们如何在统计编程中使用继承？继承的一个主要好处是代码重用，因此继承的一个例子是将通用算法编写为基类，将特定算法编写为继承自基类的类。例如，我们可以在各种其他类中重用 `RunningMean` 类中的代码。

让我们对生成数据的*参数模型*做一些假设。假设我假设数据点 $x_1, ..., x_n$ 是来自均值为 $\mu$、方差为 $\sigma^2 = 1$ 的正态分布的“随机样本”$^4$。为简单起见，假设 $\mu$ 未知（毕竟，这是一个关于 $\mu$ 的区间），而 $\sigma^2$ 已知。

真实未知总体均值 $\mu$ 的 95% 置信区间为

$$\left(\bar{x} - 1.96\sqrt{\frac{\sigma^2}{n}}, \bar{x} + 1.96\sqrt{\frac{\sigma^2}{n}}\right).$$

随着我们获得更多数据（当 $n \to \infty$ 时），区间的宽度会缩小。我们可以编写另一个类，该类不仅计算该区间的中心 $\bar{x}$，还返回区间端点。

$^4$也称为独立同分布样本

如果我们从头开始编写另一个类，那么我们需要重写 `RunningMean` 定义中已有的大量代码。相反，我们将使用*继承*<sup>5</sup>的思想。

```python
import numpy as np

class RunningCI(RunningMean):# <-notice what's inside the parentheses
    """Updates a running average and
    gives you a known-variance confidence interval"""

    def __init__(self, known_var):
        super().__init__()
        self.known_var = known_var

    def get_current_interval(self):
        if self.n == 0:
            return None
        else:
            half_width = 1.96 * np.sqrt(self.known_var / self.n)
            left_num = self.current_xbar - half_width
            right_num = self.current_xbar + half_width
            return np.array([left_num, right_num])
```

类定义第一行中的括号表明这个新类定义继承自 `RunningMean`。在这个新类的定义内部，当我引用 `self.current_xbar` 时，Python 知道我指的是什么，因为它是在基类中定义的。最后，我使用 `super()` 来访问基类的方法，例如 `__init__`。

```python
my_ci = RunningCI(1) # create running average object
my_ci.get_current_xbar() # no data yet!
my_ci.update(1.)
my_ci.get_current_interval()
## array([-0.96,  2.96])
my_ci.update(3.)
my_ci.get_current_interval()
## array([0.61407071, 3.38592929])
```

这个例子也展示了**多态性**。多态性源自希腊语，意为“多种形式”。在这里，“形式”指的是“类型”或“类”。如果相同的代码（通常是函数或方法）适用于不同类型的对象，那就是多态的。在这里，`update` 方法既适用于 `RunningCI` 类的对象，也适用于 `RunningMean` 类的对象。

为什么这很有用？考虑这个例子。

```python
for datum in time_series:
    for thing in obj_list:
        thing.update(xt)
```

在内部 for 循环中，无需包含测试每个 `thing` 是什么类型的条件逻辑。我们可以更简洁地遍历时间。

```python
for datum in time_series:
    for thing in obj_list:
        if isinstance(thing, class1):
            thing.updatec1(xt)
        if isinstance(thing, class2):
            thing.updatec2(xt)
        if isinstance(thing, class3):
            thing.updatec3(xt)
        if isinstance(thing, class4):
            thing.updatec4(xt)
        if isinstance(thing, class5):
            thing.updatec5(xt)
        if isinstance(thing, class6):
            thing.updatec6(xt)
```

如果将来你添加一个名为 `class7` 的新类，那么你需要更改这个内部 for 循环，并为该类提供新代码。

<sup>5</sup>https://docs.python.org/3/tutorial/classes.html#inheritance

## 14.1.4 添加组合

组合也支持代码重用。继承确保了基类和派生类之间的“是一个”关系，而组合则促进了“有一个”关系。有时决定使用哪种技术可能很棘手，尤其是在统计编程方面。

关于上面的例子，你可能会认为置信区间不是样本均值的特定类型。相反，它只是拥有一个样本均值。如果你相信这一点，那么你可能会选择基于组合的模型。使用组合，派生类（置信区间类）将被解耦从基类（样本均值类）中解耦出来。这种解耦会带来一些影响。一般来说，组合比继承更灵活，但可能导致代码更长、更冗长。

1.  你将失去多态性。
2.  你的代码可能变得不那么可重用。
    -   你必须编写任何你想要的派生类方法，因为你没有从基类继承任何方法。例如，你不会自动免费获得 `.update()` 或 `.get_current_xbar()` 方法。如果有很多方法你希望两个类都拥有，并且这些方法在两个类中的工作方式完全相同，这可能会很繁琐。如果有这种情况，你将不得不重新编写一堆方法定义。
    -   另一方面，如果你的方法行为完全不同，这可能是件好事。你编写的每个方法在派生类中都可以有完全不同的行为，即使两个类中的方法名相同。例如，`.update()` 在这两个类中可能意味着完全不同的事情。此外，在派生类中，你仍然可以调用基类的 `.update()` 方法。
3.  多对一关系更容易处理。通常，“拥有”多个基类实例比同时从多个基类继承更容易。如果你计划阅读的唯一一本编程书就是这本，这一点尤其正确——我完全避开了多重继承这个话题！

> 有时在选择使用组合还是继承时非常困难。然而，这个选择应该非常谨慎地做出。如果你选错了，并且意识到得太晚，*重构*你的代码可能会非常耗时！

下面是一个使用组合实现置信区间的示例。注意这个类“拥有”一个名为 `self.mean` 的 `RunningMean` 实例。这与从 `RunningMean` 类*继承*形成对比。

```python
class RunningCI2:
    """Updates a running average and
    gives you a known-variance confidence interval"""

    def __init__(self, known_var):
        self.mean = RunningMean()
        self.known_var = known_var

    def update(self, new_x):
        self.mean.update(new_x)

    def get_current_interval(self):
        if self.n == 0:
            return None
        else:
            half_width = 1.96 * np.sqrt(self.known_var / self.n)
            left = self.mean.get_current_xbar() - half_width
            right = self.mean.get_current_xbar() + half_width
            return np.array([left, right])
```

## 14.2 R 中的面向对象编程

与 Python 不同，R 有多种不同类型的类。在 R 中，创建类的方法不止一种。有很多种！我将讨论

-   S3 类，
-   S4 类，
-   引用类，以及
-   R6 类。

如果你喜欢 Python 的面向对象编程方式，你会喜欢引用类和 R6 类，而 S3 和 S4 类对你来说会感觉很奇怪。

在我看来，最好按时间顺序学习它们。S3 类最先出现，S4 类旨在改进它们。引用类依赖于 S4 类，而 R6 类是引用类的改进版本（Wickham, 2014）。

### 14.2.1 S3 对象：全貌

对于 S3（和 S4）对象，调用方法 `print()` 不会像这样：

```r
my_obj.print()
```

相反，它会像这样：

```r
print(my_obj)
```

S3 的主要目标是*多态性*（Grolemund, 2014）。我们希望像 `print()`、`summary()` 和 `plot()` 这样的函数在传入不同类型的对象时表现不同。打印线性模型应该与打印数据框看起来大不相同，对吧？所以我们可以编写如下代码，作为最终用户，我们只需要记住更少的函数，并且“正确”的事情总会发生。如果你正在编写一个包，让你的用户能够使用他们熟悉的常规函数也是很好的。例如，我允许我的包 `cPseudoMaRg`⁶ (Brown, 2021) 的用户对 `cpmResults` 类型的对象调用 `print()`。在[第 13.2 节](https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Method-dispatching)中，ggplot2 实例（比普通数值向量复杂得多）通过 `+` 连接在一起。

```r
# print 几乎适用于所有对象
print(myObj)
print(myObjOfADifferentClass)
print(aThirdClassObject)
```

这之所以有效，是因为这些“高级”函数（如 `print()`）会查看其输入，并根据输入的类型选择最合适的函数来调用。`print()` 是高级函数。当你运行上面的一些代码时，可能并不明显 `print()` 为每个输入选择了哪个特定函数。你暂时还看不到这一点。

最后，回顾一下，这个讨论只适用于 S3 对象。并非所有对象都是 S3 对象。要确定对象 `x` 是否是 S3 对象，请使用 `is.object(x)`。

### 14.2.2 使用 S3 对象

使用 S3 对象非常简单，你可能甚至不知道你实际上正在使用它们。你可以直接尝试在对象上调用函数，查看输出，如果你满意，那就没问题了。然而，如果你曾经问过自己：“为什么 `print()`（或其他函数）总是做不同的事情？”那么这一节将对你有用。

`print()` 是一个**泛型函数**⁷，它是一个查看其第一个参数的类型，然后根据该参数的类型调用另一个更专门的函数的函数。并非 R 中的所有函数都是泛型函数，但有些是。除了 `print()`，`summary()` 和 `plot()` 是最常见的泛型函数。泛型函数是一个*接口*，因为用户不需要关心幕后发生的细节。

⁶ https://cran.r-project.org/web/packages/cPseudoMaRg/index.html
⁷ https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Method-dispatching

在 R 中，**方法**是由泛型函数为特定类型的输入选择的专门函数。方法是*实现*。当泛型函数选择一个特定的方法时，这被称为**方法分派**。

如果你查看泛型函数的定义，以 `plot()` 为例，它有一行调用 `UseMethod()`。

```r
plot

## function (x, y, ...)
## UseMethod("plot")
## <bytecode: 0x563847001820>
## <environment: namespace:base>
```

`UseMethod()` 执行方法分派。哪些方法可以被分派？要查看这一点，请使用 `methods()` 函数。

```r
length(methods(plot))

## [1] 39
```

所有这些 S3 类方法都遵循相同的命名约定。它们的名称以泛型函数的名称为前缀，然后是一个点（.），然后是它们专门为其编写的类的名称。

> R 的点表示法与 Python 的点表示法完全不同！在 R 中，函数不像在 Python 中那样*属于*类型/类！此外，在 R 中，点是任何变量名的有效组成部分。

方法分派通过查看 S3 对象参数的 `class` 属性来工作。R 中的对象可能有一组**属性**<sup>8</sup>，也可能没有，这些属性是名称/值对的集合，为特定对象提供额外的功能。R 中的常规向量没有属性（例如，尝试运行 `attributes(1:3)`），但“修饰”过的 `vector` 版本的对象可能有（例如，运行 `attributes(factor(1:3))`）。R 中的属性类似于 Python 中的属性，但它们通常仅用作“标签”，以便在对象传入函数时引发某种行为。

<sup>8</sup>https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Attributes

> ! 如果在非 S3 对象上调用 `class()`，它将返回误导性结果。请务必先用 `is.object()` 检查。

此外，这些方法也不像在 Python 中那样*封装*在类定义内部。它们看起来就像松散的函数——特定类的方法定义不是在类内部定义的。这些类方法可以像普通函数一样定义，在你认为适合定义函数的任何文件中独立存在。

举个例子，让我们尝试 `plot()` 一些特定的对象。

```r
aDF <- data.frame(matrix(rnorm(100), nrow = 10))
is.object(aDF) # 这是 s3 吗？
## [1] TRUE
class(aDF)
## [1] "data.frame"
plot(aDF)
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_217_0.png)

**图 14.1：** 散点图矩阵。

因为 `aDF` 的 `class` 被设置为 `data.frame`，这导致 `plot()` 尝试查找 `plot.data.frame()` 方法。如果找不到此方法，R 将尝试查找/使用 `plot.default()` 方法。如果不存在默认方法，将抛出错误。在这种情况下，`plot()` 生成一个散点图矩阵（见图 14.1）。

作为另一个例子，我们可以尝试使用`ecdf()`函数创建的对象。该函数计算*经验累积分布函数*，它以一个实数作为输入，并输出小于或等于该输入值的观测值的比例⁹（见图14.2）。

```r
myECDF <- ecdf(rnorm(100))
is.object(myECDF)
## [1] TRUE
class(myECDF)
## [1] "ecdf"     "stepfun"  "function"
plot(myECDF)
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_218_0.png)

**图14.2：** 绘制经验累积分布函数。

这就是S3中*继承*的工作方式。`ecdf`类继承自`stepfun`类，而`stepfun`类又继承自`function`类。当你调用`plot(myECDF)`时，最终会使用`plot.ecdf()`来处理这个对象。然而，如果`plot.ecdf()`不存在，则会尝试使用`plot.stepfun()`。R中的S3继承比Python的继承简单得多！

> ⁹其定义为 $\hat{F}(x) = \frac{1}{n} \sum_{i=1}^{n} \mathbf{1}(X_i \leq x)$。

## 14.2.3 创建S3对象

创建S3对象非常简单，这是美化你从函数返回的打包对象的好方法。你所要做的就是通过更改对象的`class`属性来为其打上标签。只需为其分配一个字符向量即可！

这是一个创建`CoolClass`对象的例子。

```r
myThing <- 1:3
attributes(myThing)
## NULL
class(myThing) <- "CoolClass"
attributes(myThing) # 也可以尝试 class(myThing)
## $class
## [1] "CoolClass"
```

`myThing`现在是`CoolClass`的一个实例，即使我事先从未定义过什么是`CoolClass`！如果你习惯使用Python，这应该会显得非常奇怪。与Python相比，这种方法非常灵活，但也有点危险，因为你可以更改现有对象的类。你不应该这样做，但如果你想的话，你可以这样做。

在开始创建自己的S3对象后，你可以为这些对象编写自己的关联方法。这样，当你的代码用户在你的S3对象上使用典型的泛型函数（如`summary()`）时，你可以控制你的包用户会发生什么有趣的事情。这里有一个例子。

```r
summary(myThing)
## [1] "No summary available!"
## [1] "Cool Classes are too cool for summaries!"
## [1] ":)"
```

我为这个类编写的`summary()`方法如下。

```r
summary.CoolClass <- function(object,...){
  print("No summary available!")
  print("Cool Classes are too cool for summaries!")
  print(":)")
}
```

在编写时，我保持了与`summary()`相同的函数签名。

## 14.2.4 S4对象：全貌

S4是在S3之后开发的。如果你查看你的搜索路径（输入`search()`），你会看到`package:methods`。那里包含了你进行S4编程所需的所有代码。以下是S3和S4之间的异同点。

- 它们都使用泛型函数，方法的工作方式相同。
- 与S3不同，S4类允许多重分派，这意味着泛型函数可以根据多个参数进行分派，而不仅仅是第一个参数。
- S4类定义是严格的——它们不像S3那样只是名称标签。
- S4的继承感觉更像Python的。你可以认为一个基类对象存在于子类对象内部。
- S4类可以通过`prototypes`拥有默认的数据成员。

关于S4类的更多信息，可以通过阅读Hadley Wickham书中的[第15章](https://adv-r.hadley.nz/s4.html)获得。¹⁰

## 14.2.5 使用S4对象

一个使用S4的CRAN包是Matrix包。¹¹ 这是一个简短而简单的代码示例。

> S4对象在Bioconductorᵃ托管的包中也非常流行。Bioconductor类似于CRAN，但其软件更专注于生物信息学。要从Bioconductor下载包，你可以查看此处提供的安装说明ᵇ。

ᵃ https://www.bioconductor.org/
ᵇ https://bioconductor.org/help/course-materials/2017/Zurich/S4-classes-and-methods.html

```r
library(Matrix)
M <- Matrix(10 + 1:28, 4, 7)
isS4(M)
## [1] TRUE
M
## 4 x 7 Matrix of class "dgeMatrix"
## [,1] [,2] [,3] [,4] [,5] [,6] [,7]
## [1,]   11   15   19   23   27   31   35
## [2,]   12   16   20   24   28   32   36
## [3,]   13   17   21   25   29   33   37
## [4,]   14   18   22   26   30   34   38
M@Dim
## [1] 4 7
```

在S4对象内部，数据成员被称为**槽（slots）**，它们通过@运算符（而不是$运算符）访问。可以使用`isS4()`函数测试对象是否为S4对象。否则，它们看起来和感觉起来就像S3对象。

## 14.2.6 创建S4对象

以下是关键要点：

- 使用`setClass()`创建新的S4类，
- 使用`new()`创建新的S4对象，
- S4类具有固定数量的槽、一个名称和固定的继承结构。

让我们做一个类似于我们在Python中做的例子，其中我们定义了一个`RunningMean`类和一个`RunningCI`类。

```r
setClass("RunningMean",
         slots = list(n = "integer",
                      currentXbar = "numeric"))
setClass("RunningCI",
         slots = list(knownVar = "numeric"),
         contains = "RunningMean")
```

这里，与S3类不同，我们实际上必须使用`setClass()`来定义一个类。在S4的术语中，`slots=`是类的数据成员，而`contains=`表示一个类继承自另一个类（尽管“contains”听起来有点像是在暗示*组合*）。

完成此操作后，可以使用`new()`函数创建新对象。

```r
new("RunningMean", n = 0L, currentXbar = 0)
new("RunningCI", n = 0L, currentXbar = 0, knownVar = 1.0)
```

接下来，我们想定义一个`update()`泛型函数，它将适用于两种类型的对象。这就是赋予我们*多态性*的东西。泛型`update()`将为`RunningMean`和`RunningCI`类的对象调用专门的方法。

回想一下在Python的例子中，每个类都有自己的update方法。这里，我们仍然为每个类有一个专门的方法，但S4方法不必在类定义内部定义，如下所示。

```r
## 在全局环境中为'update'创建一个新的泛型函数
## [1] "update"
```

```r
setGeneric("update", function(oldMean, newNum) {
  standardGeneric("update")
})
setMethod("update",
          c(oldMean = "RunningMean", newNum = "numeric"),
          function(oldMean, newNum) {
            oldN <- oldMean@n
            oldAve <- oldMean@currentXbar
            newAve <- (oldAve*oldN + newNum)/(oldN + 1)
            newN <- oldN + 1L
            return(new("RunningMean", n = newN, currentXbar = newAve))
          }
)
setMethod("update",
          c(oldMean = "RunningCI", newNum = "numeric"),
          function(oldMean, newNum) {
            oldN <- oldMean@n
            oldAve <- oldMean@currentXbar
            newAve <- (oldAve*oldN + newNum)/(oldN + 1)
            newN <- oldN + 1L
            return(new("RunningCI", n = newN, currentXbar = newAve,
                      knownVar = oldMean@knownVar))
          }
)
```

这是使用这两个类的演示，与[小节14.1.3](subsection 14.1.3)中的例子相对应。

```r
myAve <- new("RunningMean", n = 0L, currentXbar = 0)
myAve <- update(myAve, 3)
myAve
## 一个 "RunningMean" 类的对象
## 槽 "n":
## [1] 1
##
## 槽 "currentXbar":
## [1] 3
```

```r
myAve <- update(myAve, 1)
myAve
## 一个 "RunningMean" 类的对象
## 槽 "n":
## [1] 2
##
## 槽 "currentXbar":
## [1] 2
```

```r
myCI <- new("RunningCI", n = 0L, currentXbar = 0, knownVar = 1.0)
myCI <- update(myCI, 3)
myCI
## 一个 "RunningCI" 类的对象
## 槽 "knownVar":
## [1] 1
##
## 槽 "n":
## [1] 1
##
## 槽 "currentXbar":
## [1] 3
```

```r
myCI <- update(myCI, 1)
myCI
## 一个 "RunningCI" 类的对象
## 槽 "knownVar":
## [1] 1
##
## 槽 "n":
## [1] 2
##
## 槽 "currentXbar":
## [1] 2
```

这看起来比Python的例子更*函数式*（关于函数式编程的更多信息可在[第15章](https://example.com)中找到），因为update()函数不会通过副作用来改变对象。相反，它接受旧对象，修改它，返回新对象，并使用赋值来覆盖对象。这种方法的好处是赋值运算符（<-）向我们发出信号，表明某些东西正在改变。然而，这涉及更多的数据复制，因此程序可能比必要的要慢。

这里的主要收获是，S3和S4感觉不像Python的封装OOP。如果我们想编写有状态的程序，我们可能会考虑使用引用类（Reference Classes）或R6类。

## 14.2.7 引用类：全局概览

引用类<sup>12</sup>建立在S4类之上，于2010年底发布。它们与S3和S4类感觉非常不同，更接近Python类，因为：

1.  其方法定义像Python一样*封装*在类定义内部，且
2.  它们构建的对象是*可变的*。

因此，它会感觉更像Python的类系统。有些人可能会说使用引用类会导致代码不太“R风格”，但对于某些类型的程序（例如长时间运行的代码、执行许多/高维/复杂模拟的代码，或避免将大型数据集一次性存储在计算机内存中的代码）它可能很有用。

## 14.2.8 创建引用类

创建引用类通过函数`setRefClass`完成。我创建一个名为`RunningMean`的类，其行为与前面示例中的相同。

```
RunningMeanRC <- setRefClass("RunningMeanRC",
                        fields = list(current_xbar = "numeric",
                                       n = "integer"),
                        methods = list(
                          update = function(new_x){
                            n <<- n + 1L
                            new_sum <- current_xbar*(n-1) + new_x
                            current_xbar <<- new_sum/n
                          }))
```

这告诉我们几件事。首先，数据成员现在称为*字段*。其次，更改类变量使用`<<-`完成。我们可以像以前一样使用它。

```
my_ave <- RunningMeanRC$new(current_xbar=0, n=0L)
my_ave
## Reference class object of class "RunningMeanRC"
## Field "current_xbar":
## [1] 0
## Field "n":
## [1] 0
my_ave$update(1.)
my_ave$current_xbar
## [1] 1
my_ave$n
## [1] 1
my_ave$update(3.)
my_ave$current_xbar
## [1] 2
my_ave$n
## [1] 2
```

比较这段代码与14.1.2中的代码有多相似！注意赋值运算符的稀少，以及大量的副作用。

## 14.2.9 创建R6类

我快速将上述示例实现为一个R6类。关于R6类的更详细介绍了包作者提供的小册子。¹³

你会注意到`self`关键字的再次出现。R6类有一个`self`关键字，就像Python中一样。它们类似于引用类，但有一些区别：

1.  它们比引用类性能更好¹⁴，且
2.  它们不使用`<<-`运算符。

```
library(R6)

RunningMeanR6 <- R6Class("RunningMeanR6",
  public = list(
    current_xbar = NULL,
    n = NULL,
    initialize = function(current_xbar = NA, n = NA) {
      self$current_xbar <- current_xbar
      self$n <- n
    },
    update = function(new_x) {
      newSum <- self$current_xbar*self$n + new_x
      self$n <- self$n + 1L
      self$current_xbar <- newSum / self$n
    }
  )
)
```

```
my_r6_ave <- RunningMeanR6$new(current_xbar=0, n=0L)
my_r6_ave
## <RunningMeanR6>
## Public:
## clone: function (deep = FALSE)
## current_xbar: 0
## initialize: function (current_xbar = NA, n = NA)
## n: 0
## update: function (new_x)
my_r6_ave$update(1.)
my_r6_ave$current_xbar
## [1] 1
my_r6_ave$n
## [1] 1
my_r6_ave$update(3.)
my_r6_ave$current_xbar
## [1] 2
my_r6_ave$n
## [1] 2
```

## 14.3 练习

### 14.3.1 Python问题

1.

如果你对估计线性回归模型感兴趣，`sklearn.linear_model`子模块中有一个`LinearRegression`类<sup>15</sup>你可能会考虑使用。在本实验中，我们将创建类似的东西，但稍微简化一些。

一个简单的线性回归模型将接收$n$个自变量$x_1, \dots, x_n$和$n$个因变量$y_1, \dots, y_n$，并尝试用一个函数描述它们的关系：

$$y_i = \beta_0 + \beta_1 x_i + \epsilon_i. \tag{14.4}$$

系数$\beta_0$和$\beta_1$是未知的，因此必须用数据进行估计。估计噪声项$\epsilon_i$的方差也可能很有趣，但我们在此不关注这一点。

<sup>15</sup>https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html

估计斜率（即$\hat{\beta}_1$）和估计截距（即$\hat{\beta}_0$）的公式如下：

$$\hat{\beta}_1 = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sum_{j=1}^n (x_j - \bar{x})^2} \quad (14.5)$$

$$\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}. \quad (14.6)$$

创建一个执行简单线性回归的类。

-   将其命名为`SimpleLinReg`。
-   其`__init__()`方法不应接受任何额外参数。它应将两个数据属性/成员`est_intercept`和`est_slope`设置为`np.nan`。
-   给它一个`.fit()`方法，该方法接受两个一维Numpy数组。第一个应该是自变量值的数组，第二个应该是因变量值的集合。
-   `.fit(x,y)`不应返回任何内容，但它应存储两个数据属性/成员：`est_intercept`和`est_slope`。每次调用`.fit()`时，它将重新计算系数/参数估计值。
-   给它一个`.get_coeffs()`方法。它不应更改类的任何数据属性/成员。它应简单地返回一个包含参数估计值的Numpy数组。将第一个元素设为估计截距，第二个元素设为估计斜率。如果在调用时尚未估计此类系数，它应返回相同大小的数组，但包含初始的`np.nans`。

完成第一个类的编写后，你可以沉浸在荣耀中并运行以下测试代码：

```
mod = SimpleLinReg()
mod.get_coeffs()
x = np.arange(10)
y = 1 + .2 * x + np.random.normal(size=10)
mod.fit(x,y)
mod.get_coeffs()
```

2.

重新考虑上面要求你编写名为`SimpleLinReg`类的问题。

-   编写一个名为`LinearRegression2`的新类，保留`SimpleLinReg`的所有现有功能。以一种不过度复制粘贴`SimpleLinReg`代码的方式完成此操作。
-   给你的新类一个名为`.visualize()`的方法，该方法不接受任何参数，并绘制最近的数据（最近提供给`.fit()`的数据）的散点图，并叠加估计的回归线。
-   不幸的是，`SimpleLinReg().fit(x,y).get_coeffs()`不会返回估计的回归系数。给你的新类这个功能。换句话说，让`LinearRegression2().fit(x,y).get_coeffs()`输出回归系数。提示：解决方案应该只需要一行额外的代码，并且应该涉及`self`关键字。

3.

考虑以下时间序列模型（West and Harrison, 1989）

$$y_t = \beta_t + \epsilon_t$$
$$\beta_t = \beta_{t-1} + w_t$$
$$\beta_1 = w_1$$

这里$y_t$是观测到的时间序列数据，每个$\epsilon_t$是方差为$V$的测量噪声，每个$w_t$也是噪声，但方差为$W$。将$\beta_t$视为时变回归系数。

想象我们的数据是顺序到达的。**卡尔曼滤波器**（Kalman, 1960）cite提供了在给定我们直到时间$t$的所有信息的情况下，每个$\beta_t$的“最优”估计。更好的是该算法是递归的。给定我们对$\beta_{t-1}$的估计，未来对$\beta_t$的估计将很容易计算。

让我们将$\beta_{t-1}$（给定直到时间$t-1$的所有信息）的均值称为$m_{t-1}$，将$\beta_{t-1}$（给定直到时间$t-1$的所有信息）的方差称为$P_{t-1}$。那么这个特定模型的卡尔曼递归是

$$M_t = M_{t-1} + \left( \frac{P_{t-1} + W}{P_{t-1} + W + V} \right) (y_t - M_{t-1})$$

$$P_t = \left( 1 - \frac{P_{t-1} + W}{P_{t-1} + W + V} \right) (P_{t-1} + W)$$

对于$t \ge 1$。

-   编写一个名为`TVIKalman`的类（TVI代表时变截距）。
-   让`TVIKalman`在其`__init__()`方法中按此顺序接受两个浮点数：`v`和`w`。这两个数字是正数，是模型的方差参数。存储这两个数字。同时，将0和$W + V$存储为名为`filter_mean`和`filter_variance`的成员/属性。
-   给`TVIKalman`另一个方法：`.update(yt)`。此函数不应返回任何内容，但它应根据新数据点更新滤波分布的均值和方差数字`filter_mean`和`filter_variance`。
-   给`TVIKalman`另一个方法：`.get_confidence_interval()`。它不应接受任何参数，并且应返回一个长度为2的Numpy数组。有序元素该数组的每个元素应为 $M_t$ 加减两个标准差——时间 $t$ 的标准差为 $\sqrt{P_t}$。

- 创建一个名为 `results` 的 DataFrame，包含三列：`yt`、`lower` 和 `upper`。后两列应是由你编写的函数生成的置信区间序列。第一列应包含以下数据：[-1.7037539, -0.5966818, -0.7061919, -0.1226606, -0.5431923]。将所有三列绘制在单个折线图中。将你的卡尔曼滤波器对象初始化，其中 `v` 和 `w` 均设为 0.5。

## 14.3.2 R 问题

1.  R 中的以下哪些类会产生可变对象？请选择所有适用项：S3、S4、引用类和 R6。
2.  R 中的以下哪些类会产生可以拥有方法的对象？请选择所有适用项：S3、S4、引用类和 R6。
3.  R 中的以下哪些类会产生可以存储数据的对象？请选择所有适用项：S3、S4、引用类和 R6。
4.  R 中的以下哪些类具有封装定义？请选择所有适用项：S3、S4、引用类和 R6。
5.  R 中的以下哪些类具有“槽”？请选择所有适用项：S3、S4、引用类和 R6。
6.  R 中的以下哪个类系统是最新的？S3、S4、引用类还是 R6？
7.  R 中的以下哪个类系统是最古老的？S3、S4、引用类还是 R6？
8.  R 中的以下哪些类需要你 `library()` 某个包？请选择所有适用项：S3、S4、引用类和 R6。
9.  假设你有以下数据集：$X_1, \dots, X_n$。你假设它来自一个均值和方差参数未知的正态分布的随机样本，分别记为 $\mu$ 和 $\sigma^2$。考虑在显著性水平 $\alpha$ 下检验原假设 $\mu = 0$。为了进行此检验，你计算

$$t = \frac{\bar{X}}{S/\sqrt{n}} \quad (14.10)$$

并且如果 $|t| > t_{n-1, \alpha/2}$，则拒绝原假设。这就是 **Student's T-Test** (Student, 1908)。这里 $S^2 = \sum_i (X_i - \bar{X})^2 / (n-1)$ 是样本方差，$t_{n-1, \alpha/2}$ 是自由度为 $n-1$ 的 t 分布的 $1 - \alpha/2$ 分位数。

- 编写一个名为 `doTTest()` 的函数来执行上述假设检验。它应接受两个参数：`dataVec`（一个数据向量）和 `significanceLevel`（即 $\alpha$）。让第二个参数默认为 0.05。
- 让它返回一个由 `list` 创建的 S3 对象。这个 `list` 的类应为 "TwoSidedTTest"。`list` 中的元素应命名为 `decision` 和 `testStat`。`decision` 对象应为 "reject" 或 "fail to reject"。检验统计量应等于你上面计算的 $t$ 值。
- 为你创建的新类 `TwoSidedTTest` 创建一个 `summary` 方法。
10. 假设你有一个目标密度 $p(x)$，你只能计算到一个归一化常数。换句话说，假设对于某个 $c > 0$，$p(x) = f(x)/c$，而你只能计算 $f(\cdot)$。你的目标是希望使用某个提议分布 $q(x)$ 来近似 $p(x)$ 的期望值（即 $\int x p(x) dx$）。$q(x)$ 是灵活的，你可以从中抽样，也可以计算它。我们将使用 **重要性采样** (Kahn, 1950a) (Kahn, 1950b) 来实现这一点。$^{16}$

**算法 1：** 重要性采样 i) 从 $q(x)$ 中抽取样本 $X^1, \dots, X^n$，ii. 对于每个样本 $x^i$，计算一个未归一化的权重 $\tilde{w}^i := \frac{f(x^i)}{q(x^i)}$，iii. 计算归一化权重 $w^i = \tilde{w}^i \Big/ \sum_j \tilde{w}^j$。iv. 计算加权平均值 $\sum_{i=1}^n w^i x^i$。

在实践中，使用对数密度是有益的，因为它可以避免下溢问题。

$^{16}$注意，这与我们之前遇到的接受-拒绝抽样问题设置相似，并且该算法与我们在第3章练习中使用的蒙特卡洛算法密切相关。

在你计算每个对数 $\tilde{w}^i$ 之后，在对它们进行指数运算之前，从所有值中减去一个数 $m$。$m$ 的一个好选择是 $\max_i(\log \tilde{w}^i)$。这些新值将产生相同的归一化权重，因为

$$w^i = \exp[\log \tilde{w}^i - m] \Bigg/ \sum_j \exp[\log \tilde{w}^j - m]. \qquad (14.11)$$

- 创建一个名为 `ImpSamp` 的 R6 类来执行重要性采样。
- 它应存储函数数据值 `qSamp`、`logQEval` 和 `logFEval`。
- 给它一个 `initialize()` 方法，该方法接受三个参数：`logFEvalFunc`、`qSampFunc` 和 `logQEvalFunc`。
- `initialize()` 将设置存储的函数值等于传入的函数对象。
- 执行随机抽样的函数应只接受一个参数，表示所需的样本数量。
- 计算函数应接受一个 `vector` 作为输入，并返回一个 `vector` 作为输出。
- 编写一个名为 `computeApproxExpec` 的方法，该方法计算并返回 $\int xp(x)dx$ 的重要性采样估计值。让此方法接受一个整数参数，表示计算所需的样本数量。
- 将此代码设为面向对象更好，还是你更喜欢一个直接输出答案的简单函数？为什么？

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 15
## 函数式编程简介

**函数式编程 (FP)** 是思考如何组织程序的另一种方式。我们在上一章（[第14章](Chapter 14)）讨论了面向对象编程（OOP）——另一种组织程序的方式。那么 OOP 和 FP 有何不同？简单来说，FP 关注的是函数而不是对象。因为我们在本章中会大量讨论函数，所以我们假设你已经阅读并理解了第6节。

R 和 Python 都不是纯粹的函数式语言。对我们来说，FP 是一种我们可以选择遵循或忽略的风格。你可以选择采用更函数式的风格，或者选择使用更面向对象的风格，或者两者都不用。有些人倾向于偏爱一种风格，而另一些人则倾向于根据手头的任务来决定使用哪种风格。

更具体地说，函数式编程风格利用了 **一等函数**，并推崇 **纯** 函数。

1.  **一等函数** 是 (Abelson and Sussman, 1996) 这样的函数：
    *   可以作为参数传递给其他函数，
    *   可以从其他函数返回，并且
    *   可以赋值给变量或存储在数据结构中。
2.  **纯函数**
    *   如果给定相同的输入，则返回相同的输出，并且
    *   不产生 **副作用**。

副作用是对非临时变量、对程序“状态”所做的更改。

我们在 [第6章](Chapter 6) 开头讨论了 (1)。如果你以前没有使用过任何其他编程语言，你甚至可能认为 (1) 是理所当然的。然而，在本文未提及的其他语言中使用一等函数可能很困难。

关于定义 (2) 还有更多要说的。这意味着你应该让你的函数尽可能 *模块化*，除非你想让你的整个程序更难理解。FP 规定

*   理想情况下，函数不应引用非局部变量；
*   理想情况下，函数不应（引用并）修改非局部变量；并且
*   理想情况下，函数不应修改其参数。

不幸的是，在我们的两种语言中，违反这三个标准中的第一个非常容易。回想一下我们在 [6.8 小节](#) 中关于 *动态查找* 的讨论。R 和 Python 都使用动态查找，这意味着你无法可靠地控制函数 *何时* 查找变量。变量名中的拼写错误很容易未被发现，而修改后的全局变量可能会对你的整个程序造成严重破坏。

幸运的是，在 R 和 Python 中，在函数内部修改全局变量是困难的。这也在 [6.8 小节](#) 中讨论过。在 Python 中，你需要使用 `global` 关键字（在 [6.7.2 节](#) 中提到），而在 R 中，你需要使用罕见的超级赋值运算符（它看起来像 `<<-`，在 [6.7.1 节](#) 中提到）。因为这两个符号非常罕见，它们可以作为信号，向代码的查看者表明全局变量在何时何地（在哪个函数中）被修改。

最后，在 Python 中违反第三个标准很容易，而在 R 中则很难。这在前面的 [6.7 节](#) 中讨论过。Python 可以修改具有可变类型的参数，因为它具有 *按赋值传递* 语义（在 [6.7.2 节](#) 中提到），而 R 通常根本不能修改其参数，因为它具有 *按值传递* 语义 [6.7.1 节](#)。

本章避免了关于 FP 的哲学讨论。相反，它采用应用方法，提供如何在你自己的程序中使用 FP 的指导。我试图给出 *如何* 使用 FP 以及 *何时* 这些工具特别适用的例子。

你应该使用函数式编程的最大迹象之一是，如果你需要多次或以多种不同方式评估单个函数。这在统计计算中经常发生。与其复制/粘贴看起来相似的代码行，不如考虑 *高阶* 函数，这些函数将你的函数作为输入，并以你想要的所有多种方式智能地调用它。你可能考虑的第三个选择是使用循环（参见 11.2）。然而，这种方法不是非常函数式的，因此本节不会深入讨论。

另一个你需要 FP 的迹象是，如果你需要许多彼此“相关”的不同函数。你是应该使用过多的复制/粘贴来分别定义每个函数吗？还是应该编写一个可以优雅地生成你需要的任何函数的函数？

不重复自己和重用代码是主要动机，但不是唯一的动机。**函数式编程** 的另一个动机在 Advanced R[^1] 中有清晰的解释：

[^1]: https://adv-r.hadley.nz/fp.html
[^2]: 尽管这本书只讨论了我们感兴趣的语言之一，但这段引文适用于这两种语言。

函数式风格倾向于创建易于独立分析（即仅使用局部信息）的函数，因此通常更容易进行自动优化或并行化。

所有这些听起来都是我们代码中值得拥有的特性，那么让我们通过一些示例开始学习吧！

## 15.1 R 中作为函数输入的函数

R 中许多最常用的泛函函数名称以“apply”结尾。我将讨论的是 `sapply()`、`vapply()`、`lapply()`、`apply()`、`tapply()` 和 `mapply()`。这些函数都将一个函数作为其参数之一。请记住，这之所以成为可能，是因为 R 拥有**一等函数**。

### 15.1.1 `sapply()` 和 `vapply()`

假设我们有一个包含 10 行和 100 列的 `data.frame`。如果我们想计算每列的平均值怎么办？

一种业余的做法可能如下所示。

```
myFirstMean <- mean(myDF[,1])
mySecondMean <- mean(myDF[,2])
# ... 以此类推 ..
myHundredthMean <- mean(myDF[,100])
```

你需要为数据框中的每一列编写一行代码！对于列数很多的数据框，这会变得相当繁琐。你还应该问问自己，当数据框发生哪怕轻微变化，或者你想对其列应用不同的函数时，你和你的协作者会面临什么情况。第三，结果没有存储在一个单一的容器中。如果你想在后续代码中使用这些变量，这会给自己制造困难。

> “不要重复自己”（DRY）是一个存在已久且被广泛接受的理念（Hunt and Thomas, 2000）。DRY 是 WET<sup>a</sup> 的反面。

<sup>a</sup>https://en.wikipedia.org/wiki/Don%27t_repeat_yourself#WET

相反，在这种情况下，建议使用 `sapply()`。`sapply()` 中的“s”代表“简化”。在这段代码中，`mean()` 被应用于数据框的每一列。`sapply()` 将函数应用于列而非行，因为数据框在内部是列的 `list`。

```
myMeans <- sapply(myDF, mean)
myMeans[1:5]
## X1        X2        X3        X4        X5
## 0.18577292  0.58759539 -0.05194271 -0.07027537 -0.35365358
```

每次调用 `mean()` 都会返回一个长度为 1 的 `double` `vector`。如果你想将所有结果收集到一个 `vector` 中，这是必要的——记住，`vector` 的所有元素必须具有相同的类型。为了获得相同的行为，你也可以考虑使用 `vapply(myDF, mean, numeric(1))`。

在上面的例子中，“简化”指的是将一百个长度为 1 的向量简化为一个长度为 100 的 `vector`。然而，“简化”并不一定意味着所有元素都将存储在一个 `vector` 中。考虑 `summary` 函数，它返回一个长度为 6 的 `double` `vector`。在这种情况下，一百个长度为 6 的向量被简化为一个 6 × 100 的矩阵。

```
mySummaries <- sapply(myDF, summary)
is.matrix(mySummaries)
## [1] TRUE
dim(mySummaries)
## [1]   6 100
```

> 另一个值得一提的函数是 `replicate()`——它是 `sapply()` 的一个包装器。考虑这样一种情况：你想用相同的输入多次调用一个函数。你可能会尝试类似 `sapply(1:100, function(elem) { return(myFunc(someInput)) } )` 的写法。另一种更易读的方式是 `replicate(100, myFunc(someInput))`。

### 15.1.2 lapply()

对于那些返回类型不适合放入 `vector`、`matrix` 或 `array` 的函数，它们可能需要存储在 `list` 中。在这种情况下，你需要 `lapply()`。`lapply()` 中的“l”代表“list”。`lapply()` 总是返回一个与 `input` 长度相同的 `list`。

```
regress <- function(y){ lm(y ~ 1) }
myRegs <- lapply(myDF, regress)
length(myRegs)
## [1] 100
class(myRegs[[1]])
## [1] "lm"
summary(myRegs[[12]])
##
## Call:
## lm(formula = y ~ 1)
##
## Residuals:
## Min      1Q  Median      3Q     Max 
## -1.6149 -0.8692 -0.2541  0.7596  2.5718 
##
## Coefficients:
## Estimate Std. Error t value Pr(>|t|)
## (Intercept)   0.2104     0.4139   0.508    0.623
##
## Residual standard error: 1.309 on 9 degrees of freedom
```

### 15.1.3 apply()

就个人而言，我最常使用 sapply() 和 lapply()。接下来最常用的函数是 apply()。你可以用它将函数应用于矩形数组的行，而不是列。然而，它也可以应用于列，就像我们讨论的其他函数一样。³

```
dim(myDF)
## [1]  10 100
results <- apply(myDF, 1, mean)
results[1:4]
## [1]  0.18971263 -0.07595286  0.18400138  0.08895979
```

另一个将函数应用于行很有用的例子是谓词函数。谓词函数只是返回布尔值的函数的花哨名称。我用它们来过滤 data.frame 的行。如果没有谓词函数，在我们的房地产数据（Albemarle County Geographic Data Services Office, 2021）（Ford, 2016）上过滤行可能看起来像这样。

> ³在比较 apply() 与其他 *apply() 函数时，apply() 是每个人最爱的“出气筒”。这是因为它通常稍慢一些——它是用 R 编写的，没有调用编译好的 C 代码。然而，依我之见，这并不那么重要，因为节省的几分之一秒在实践中并不总是能累积起来。

```
albRealEstate <- read.csv("data/albemarle_real_estate.csv")
firstB <- albRealEstate$YearBuilt == 2006
secondB <- albRealEstate$Condition == "Average"
thirdB <- albRealEstate$City == "CROZET"
subDF <- albRealEstate[(firstB & secondB) | thirdB,]
str(subDF, strict.width = "cut")
## 'data.frame':	3865 obs. of  12 variables:
## $ YearBuilt    : int  1769 1818 2004 2006 2004 1995 1900 1960 ..
## $ YearRemodeled: int  1988 1991 NA NA NA NA NA NA NA NA ...
## $ Condition    : chr  "Average" "Average" "Average" "Average" ..
## $ NumStories   : num  1.7 2 1 1 1.5 2.3 2 1 1 1 ...
## $ FinSqFt      : int  5216 5160 1512 2019 1950 2579 1530 800 9..
## $ Bedroom      : int  4 6 3 3 3 3 4 2 2 2 ...
## $ FullBath     : int  3 4 2 3 3 2 1 1 1 1 ...
## $ HalfBath     : int  0 1 1 0 0 1 0 0 0 0 ...
## $ TotalRooms   : int  8 11 9 10 8 8 6 4 4 4 ...
## $ LotSize      : num  5.1 453.9 42.6 5 5.5 ...
## $ TotalValue   : num  1096600 2978600 677800 453200 389200 ...
## $ City         : chr  "CROZET" "CROZET" "CROZET" "CROZET" ...
```

复杂的过滤条件可能会变得相当宽，所以我更喜欢将上述代码分解为三个步骤。

- 步骤 1：编写一个返回 TRUE 或 FALSE 的谓词函数；
- 步骤 2：通过对行应用谓词来构造一个逻辑向量；
- 步骤 3：将逻辑向量插入 `[` 运算符以删除行。

```
pred <- function(row){
  yrBuiltCorrect <- row['YearBuilt'] == 2006
  aveCond <- row['Condition'] == "Average"
  inCrozet <- row['City'] == "CROZET"
  ( yrBuiltCorrect && aveCond) || inCrozet
}
whichRows <- apply(albRealEstate, 1, pred)
subDF <- albRealEstate[whichRows,]
str(subDF, strict.width = "cut")
## 'data.frame':	3865 obs. of  12 variables:
## $ YearBuilt    : int  1769 1818 2004 2006 2004 1995 1900 1960 ..
## $ YearRemodeled: int  1988 1991 NA NA NA NA NA NA NA NA ...
## $ Condition    : chr  "Average" "Average" "Average" "Average" ..
## $ NumStories   : num  1.7 2 1 1 1.5 2.3 2 1 1 1 ...
## $ FinSqFt      : int  5216 5160 1512 2019 1950 2579 1530 800 9..
## $ Bedroom      : int  4 6 3 3 3 3 4 2 2 2 ...
## $ FullBath     : int  3 4 2 3 3 2 1 1 1 1 ...
## $ HalfBath     : int  0 1 1 0 0 1 0 0 0 0 ...
## $ TotalRooms   : int  8 11 9 10 8 8 6 4 4 4 ...
## $ LotSize      : num  5.1 453.9 42.6 5 5.5 ...
## $ TotalValue   : num  1096600 2978600 677800 453200 389200 ...
## $ City         : chr  "CROZET" "CROZET" "CROZET" "CROZET" ...
```

### 15.1.4 tapply()

当你需要时，tapply() 会非常方便。首先，我们之前在 8.1 小节中提到过定义，但**参差数组**（ragged array）是一组可能具有不同长度的数组的集合。我通常不会构造这样的对象然后传递给 tapply()。相反，我让 tapply() 为我构造参差数组。它期望的第一个参数，引用文档的话，“通常是类似向量的”，而第二个参数告诉我们如何将该向量分成块。第三个参数是一个应用于每个向量块的函数。

如果我想计算每个城市的平均房价，我可以使用类似这样的代码。

```
str(albRealEstate, strict.width = "cut")
## 'data.frame': 30381 obs. of 12 variables:
## $ YearBuilt : int 1769 1818 2004 2006 2004 1995 1900 1960 ..
## $ YearRemodeled: int 1988 1991 NA NA NA NA NA NA NA NA ...
## $ Condition : chr "Average" "Average" "Average" "Average" ..
## $ NumStories : num 1.7 2 1 1 1.5 2.3 2 1 1 1 ...
## $ FinSqFt : int 5216 5160 1512 2019 1950 2579 1530 800 9..
## $ Bedroom : int 4 6 3 3 3 3 4 2 2 2 ...
## $ FullBath : int 3 4 2 3 3 2 1 1 1 1 ...
## $ HalfBath : int 0 1 1 0 0 1 0 0 0 0 ...
## $ TotalRooms : int 8 11 9 10 8 8 6 4 4 4 ...
## $ LotSize : num 5.1 453.9 42.6 5 5.5 ...
## $ TotalValue : num 1096600 2978600 677800 453200 389200 ...
## $ City : chr "CROZET" "CROZET" "CROZET" "CROZET" ...
length(unique(albRealEstate$City))
## [1] 6
tapply(albRealEstate$TotalValue, list(albRealEstate$City), mean)[1:4]
## CHARLOTTESVILLE CROZET EARLYSVILLE KESWICK
## 429926.5 436090.5 482711.4 565985.1
```

你可能想知道为什么我们将 albRealEstate$City 放在一个 list 中。这似乎有点不必要。这是因为 tapply() 可以与多个因子一起使用——这会将向量输入分解为更细的分区。第二个参数必须

## 15.1.5 mapply()

`mapply()`⁴ 的文档说明，`mapply()` 是 `sapply()` 的多变量版本。`sapply()` 用于单变量函数；该函数被多次调用，但每次只传入一个参数。如果你有一个接受多个参数的函数，并且希望这些参数在每次函数调用时都发生变化，那么你或许可以使用 `mapply()`。

这里有一个简短的例子。关于 `rnorm()` 的 `n=` 参数，文档解释道：“如果 `length(n) > 1`，则长度被视为所需样本数。” 如果我们想先从均值为 0 的正态分布中抽样三次，然后从均值为 100 的正态分布中抽样两次，最后从均值为 42 的正态分布中抽样一次，这就会成为一个问题。我们想要六个样本，却只得到了三个！

```
rnorm(n = c(3,2,1), mean = c(0,100,42), sd = c(.01, .01, .01))

## [1]  0.01435773 99.99238144 42.01743548
```

```
mapply(rnorm, n = c(3,2,1), mean = c(0,100,42), sd = c(.01, .01, .01))

## [[1]]
## [1] -0.0122999207 -0.0064744814 -0.0002297629
##
## [[2]]
## [1] 100.02077  99.99853
##
## [[3]]
## [1] 41.99704
```

⁴https://stat.ethz.ch/R-manual/R-devel/library/base/html/mapply.html

## 15.1.6 Reduce() 和 do.call()

与其他接受函数作为输入的函数示例不同，`Reduce()` 和 `do.call()` 并没有很多输出。它们不是将许多输出收集到一个容器中，而是只输出一个结果。

让我们从一个例子开始：“合并”数据集。在第 12 节中，我们讨论了几种不同的合并数据集的方法。我们讨论了使用 `rbind()`（参见 12.2 小节）将数据集上下堆叠，使用 `cbind()`（同样在 12.2 小节）将它们并排堆叠，以及使用 `merge()`（参见 12.3 小节）智能地将它们连接在一起。

现在考虑合并*多个*数据集的任务。我们如何将三个或更多数据集合并成一个？此外，我们如何编写 DRY 代码并遵守 DRY 原则？正如该小节的名称所示，我们可以使用 `Reduce()` 或 `do.call()` 作为高阶函数。就像前面提到的 `*apply()` 函数一样，它们接受 `cbind()`、`rbind()` 或 `merge()` 作为函数输入。但是，我们应该选择哪一个呢？这个问题的答案取决于*我们的低阶函数接受多少个参数*。

查看 `rbind()` 的文档。它的第一个参数是 `...`，即点点点符号。这意味着 `rbind()` 可以接受数量可变的 `data.frames` 进行堆叠。换句话说，`rbind()` 是**可变参数的**。

另一方面，查看 `merge()` 的文档。它一次只接受两个 `data.frames`。如果我们想合并多个数据集，`merge()` 需要一个辅助函数。

这就是 `Reduce()` 和 `do.call()` 之间的区别。`do.call()` 对多个参数调用一次函数，因此其函数必须能够处理多个参数。另一方面，`Reduce()` 对参数对多次调用一个二元函数。`Reduce()` 的函数参数首先在前两个元素上调用，然后在第一个输出和第三个元素上调用，接着在第二个输出和第四个元素上调用，依此类推。

这是一个使用四个数据集 `d1.csv`、`d2.csv`、`d3.csv` 和 `d4.csv` 的初始示例。首先，问问自己我们会如何读取所有这些数据。有一种复制粘贴 `read.csv` 调用的诱惑，但这会违反 DRY 原则。相反，

> ⁵https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Dot_002ddot_002ddot
> ⁶尽管，它仍然是可变参数的。区别在于点点点符号并不指代数量可变的 data.frames，只是指代本例中我们不关心的其他数量可变的东西。

让我们使用 `lapply()` 和一个匿名函数，该函数构造一个文件路径字符串，然后使用它来读取字符串所引用的数据集。

```
numDataSets <- 4
dataSets <- paste0("d",1:numDataSets)
dfs <- lapply(dataSets,
             function(name) read.csv(paste0("data/", name, ".csv")))
head(dfs[[3]])
## id obs3
## 1  a    7
## 2  b    8
## 3  c    9
```

注意，如果我们想增加读取的数据集数量，上述代码只需要更改一个字符！⁷

接下来，可以如下将它们全部 `cbind()` 在一起。`do.call()` 将只调用函数一次。`cbind()` 一次接受多个参数，因此这行得通。这段代码甚至比上面的代码更好，因为如果 `dfs` 变长或发生任何变化，*什么*都不需要更改。

```
do.call(cbind, dfs) # DRY! :)
## id obs1 id obs2 id obs3 id obs4
## 1  a    1  b    5  a    7  a   10
## 2  b    2  a    4  b    8  b   11
## 3  c    3  c    6  c    9  c   12
# cbind(df1,df2,df3,df4) # WET! :(
```

如果我们想将所有这些数据集 `merge()` 在一起呢？毕竟，`id` 列似乎在重复，而且来自 `d2` 的一些数据没有对齐。

```
Reduce(merge, dfs)
## id obs1 obs2 obs3 obs4
## 1  a    1    4    7   10
## 2  b    2    5    8   11
## 3  c    3    6    9   12
```

同样，这是非常 DRY 的代码。如果 `dfs` 增长，什么都不需要更改。此外，尝试对 `merge()` 函数使用 `do.call()` 是行不通的，因为它一次只能接受两个数据集。

> ⁷为了使其更加灵活，我们可以编写不假设所有函数都以相同方式命名或位于同一目录中的代码。

## 15.2 Python 中的函数作为函数输入

### 15.2.1 基础 Python 中的函数作为函数输入

我讨论了基础 Python 中两个接受函数作为输入的函数。它们都不返回 `list` 或 `np.array`，但它们确实返回不同类型的**可迭代对象**，根据 Python 文档⁸，这些是“能够一次返回其成员的对象”。`map()` 函数将返回 `map` 类型的对象。`filter()` 函数将返回 `filter` 类型的对象。通常，我们只是将这些转换为我们更熟悉的容器。

#### 15.2.1.1 `map()`

`map()`⁹ 可以使用容器的元素作为输入来重复调用一个函数。这是一个计算*样条*函数输出的例子，该函数可用于在回归模型中生成预测变量。这个特定的样条函数是 $f(x) = (x - k)\mathbb{1}(x \geq k)$，其中 $k$ 是某个选定的“节点（knot）点（见图 15.1）”。

```
import numpy as np
my_inputs = np.linspace(start = 0, stop = 2*np.pi)
def spline(x):
    knot = 3.0
    if x >= knot:
        return x-knot
    else:
        return 0.0
output = list(map(spline, my_inputs))
```

我们可以通过绘制其输出与输入的关系图来可视化该数学函数。有关可视化的更多信息在第 13 小节中给出。

`map()` 也可以像 `mapply()` 一样使用。换句话说，你可以将其应用于两个容器，

```
import numpy as np
x = np.linspace(start = -1., stop = 1.0)
y = np.linspace(start = -1., stop = 1.0)
def f(x,y):
    return np.log(x**2 + y**2)
list(map(f, x, y))[:3]
## [0.6931471805599453, 0.6098017877588092, 0.5228315638793316]
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_244_0.png)

**图 15.1：** 我们的样条函数。

#### 15.2.1.2 filter()

`filter()`¹⁰ 有助于从容器中移除不需要的元素。它返回一个 `filter` 类型的可迭代对象，我们可以对其进行迭代或转换为更熟悉的容器类型。在这个例子中，我没有转换它，而是直接对其进行迭代。

这段代码还提供了我们第一个**lambda 函数**¹¹（Lutz, 2013）的例子。Lambda 函数只是定义函数的另一种方式。注意在这个例子中，我们不必为函数命名。换句话说，它是**匿名的**。我们还可以节省几行代码。

```
python
raw_data = np.arange(0,1.45,.01)
for elem in filter(lambda x : x**2 > 2, raw_data):
    print(elem)
## 1.42
## 1.43
## 1.44
```

### 15.2.2 Numpy 中的函数作为函数输入

Numpy 提供了许多函数¹²，便于以函数式风格处理 `np.ndarrays`。例如，`np.apply_along_axis()`¹³ 类似于 R 的 `apply()`。

¹⁰ https://docs.python.org/3/library/functions.html#filter
¹¹ https://docs.python.org/3/tutorial/controlflow.html#lambda-expressions
¹² https://numpy.org/doc/stable/reference/routines.functional.html
¹³ https://numpy.org/doc/stable/reference/generated/numpy.apply_along_axis.html

`apply()` 函数有一个 `MARGIN=` 输入参数（1 表示对行求和，2 表示对列求和），而此函数则有一个 `axis=` 输入参数（0 表示对列求和，1 表示对行求和）。

```python
import numpy as np
my_array = np.arange(6).reshape((2,3))
my_array
## array([[0, 1, 2],
## [3, 4, 5]])
np.apply_along_axis(sum, 0, my_array) # 对列求和
## array([3, 5, 7])
np.apply_along_axis(sum, 1, my_array) # 对行求和
## array([ 3, 12])
```

## 15.2.3 Pandas 中的函数式方法

Pandas 的 DataFrame 有一个 `.apply()` 方法<sup>14</sup>，它与 R 中的 `apply()` 非常相似，<sup>15</sup> 但同样，就像上面的函数一样，你需要考虑 `axis=` 参数，而不是 `MARGIN=` 参数。

```python
import pandas as pd
alb_real_est = pd.read_csv("data/albemarle_real_estate.csv")
alb_real_est.shape
## (30381, 12)
alb_real_est.apply(len, axis=0) # 列的长度
## YearBuilt        30381
## YearRemodeled    30381
## Condition        30381
## NumStories       30381
## FinSqFt          30381
## Bedroom          30381
## FullBath         30381
## HalfBath         30381
## TotalRooms       30381
## LotSize          30381
## TotalValue       30381
## City             30381
## dtype: int64
```

<sup>14</sup> https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.apply.html
<sup>15</sup> 你应该知道，许多通常应用于行或列的特殊函数都已作为 DataFrame 方法内置。例如，`.mean()` 允许你执行类似 `my_df.mean()` 的操作。

```python
type(alb_real_est.apply(len, axis=1)) # 行的长度
## <class 'pandas.core.series.Series'>
```

另一件需要记住的事情是，DataFrame 与 ndarray 不同，其所有元素不必具有相同的类型。如果你有混合的列类型，那么对行求和可能就没有意义。这只需要在对行应用函数之前先选择列。以下是计算每个房产“得分”的示例。

```python
import pandas as pd
# alb_real_est.apply(sum, axis=1) # 不能将字母与数字相加！
def get_prop_score(row):
    return 2*row[0] + 3*row[1]
two_col_df = alb_real_est[['FinSqFt','LotSize']]
alb_real_est['Score'] = two_col_df.apply(get_prop_score, 1)
alb_real_est[['FinSqFt','LotSize','Score']].head(2)
## FinSqFt  LotSize      Score
## 0     5216    5.102  10447.306
## 1     5160  453.893  11681.679
```

`.apply()` 也可以一次使用多个函数。

```python
alb_real_est[['FinSqFt','LotSize']].apply([sum, len])
## FinSqFt      LotSize
## sum  61730306  105063.1892
## len      30381  30381.0000
```

如果你不想浪费两行代码用 `def` 定义一个函数，可以使用匿名 lambda 函数。不过要小心——如果你的函数足够复杂，那么你的代码行会变得相当宽。例如，这个例子就有点勉强了。

```python
two_col_df.apply(lambda row : sum(row*[2,3]), 1)[:3]
## 0    10447.306
## 1    11681.679
## 2     3151.770
## dtype: float64
```

前面的例子对每一行应用了一个二元函数。该函数是二元的，因为它一次接受两个元素。如果你想对每一行应用一个一元函数（即一次接受一个参数），并且对每一列都这样做，那么你可以使用 `.applymap()`<sup>16</sup>。

```python
alb_real_est[['FinSqFt','LotSize']].applymap(lambda e : e + 1).head(3)
## FinSqFt  LotSize
## 0     5217    6.102
## 1     5161  454.893
## 2     1513   43.590
```

最后，我们有一个 `.groupby()`<sup>17</sup> 方法，它可以用来模拟 R 的 `tapply()`、`aggregate()` 或 `by()` 的行为。它可以接受它所属的 DataFrame，并将其行分组为多个子 DataFrame。子 DataFrame 的集合拥有许多与单个 DataFrame 相同的方法（例如子集操作符和 `.apply()` 方法），这些都可以在第二步中用于在每个子 DataFrame 上计算内容。

```python
type(alb_real_est.groupby(['City']))
## pandas.core.groupby.generic.DataFrameGroupBy
type(alb_real_est.groupby(['City'])['TotalValue'])
## pandas.core.groupby.generic.SeriesGroupBy
```

这是一个展示一些非常典型功能的示例。它展示了两种获取按城市划分的平均房价的方法。第一行按城市对行进行分组，提取每个子 DataFrame 中的 `TotalValue` 列，然后对每个子 DataFrame 中找到的唯一列应用 `np.average()` 函数。第二行直接对每个子 DataFrame 应用一个 lambda 函数。关于这种“拆分-应用-合并”策略的更多细节可以在 Pandas 文档中找到。<sup>18</sup>

```python
grouped = alb_real_est.groupby(['City'])
grouped['TotalValue'].apply(np.average)
## City
## CHARLOTTESVILLE    429926.502708
## CROZET             436090.502541
## EARLYSVILLE        482711.437566
## KESWICK            565985.092025
## NORTH GARDEN       399430.221519
## SCOTTSVILLE        293666.758242
## Name: TotalValue, dtype: float64
```

<sup>16</sup> https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.applymap.html#pandas.DataFrame.applymap
<sup>17</sup> https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html
<sup>18</sup> https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html

```python
grouped.apply(lambda df : np.average(df['TotalValue']))
## City
## CHARLOTTESVILLE    429926.502708
## CROZET             436090.502541
## EARLYSVILLE        482711.437566
## KESWICK            565985.092025
## NORTH GARDEN       399430.221519
## SCOTTSVILLE        293666.758242
## dtype: float64
```

## 15.3 R 中作为函数输出的函数

创建并返回其他函数的函数有时被称为**函数工厂**。函数在 R 中是一等对象，因此很容易返回它们。更有趣的是，外部函数中所谓的临时对象在内部函数返回后，仍然可以在调用内部函数时被访问。

这里有一个快速的初步示例。

```r
funcFactory <- function(greetingMessage){
  function(name){
    paste(greetingMessage, name)
  }
}
greetWithHello <- funcFactory("Hello")
greetWithHello("Taylor")
## [1] "Hello Taylor"
greetWithHello("Charlie")
## [1] "Hello Charlie"
```

请注意，**传入的 `greetingMessage=` 参数 "Hello" 不再是临时的了**。它会一直存在，以便所有由 `funcFactory()` 创建的函数都可以使用它。这是编写函数工厂最令人惊讶的地方。

现在让我们考虑一个更复杂、更现实的例子。让我们实现一种称为**公共随机数**的方差缩减技术。

假设 $X \sim \text{Normal}(\mu, \sigma^2)$，我们想要近似这个随机变量函数的期望值。假设我们不知道对于任何特定的 $\mu$ 和 $\sigma^2$ 选择，都有

$$\mathbb{E}[\sin(X)] = \sin(\mu) \exp\left(-\frac{\sigma^2}{2}\right)$$

相反，我们选择使用蒙特卡洛方法：

$$\hat{\mathbb{E}}[\sin(X)] = \frac{1}{n} \sum_{i=1}^n \sin(X^i) \quad (15.2)$$

其中 $X^1, \dots, X^n \overset{\text{iid}}{\sim} \text{Normal}(\mu, \sigma^2)$ 是从相应正态分布中抽取的大量样本，可能来自对 `rnorm()` 的调用。在更现实的情况下，理论期望可能难以处理，要么是因为随机变量具有复杂的分布，要么是因为泛函非常复杂。在这些情况下，像蒙特卡洛这样的工具可能是唯一可用的方法。

以下是两个计算 $n = 1000$ 时上述量的函数。`actualExpectSin()` 是一个计算任何特定参数对的理论期望的函数。`monteCarloSin()` 是一个实现蒙特卡洛近似期望的函数。

```r
n <- 1000 # 不要硬编码未作为参数传递的变量！
actualExpectSin <- function(params){
  stopifnot(params[2] > 0) # 第二个参数是 sigma
  sin(params[1])*exp(-.5*(params[2]^2))
}
monteCarloSin <- function(params){
  stopifnot(params[2] > 0)
  mean(sin(rnorm(n = n, mean = params[1], sd = params[2])))
}
# monteCarloSin(c(10,1))
```

一次性的近似不如可视化许多参数输入的许多期望值有趣。下面我们绘制许多不同参数向量/配置/设置的期望值（见图 15.2）。

```r
muGrid <- seq(-10,10, length.out = 100)
sigmaGrid <- seq(.001, 5, length.out = 100)
muSigmaGrid <- expand.grid(muGrid, sigmaGrid)
actuals <- matrix(apply(muSigmaGrid, 1, actualExpectSin),
                  ncol = length(muGrid))
mcApprox <- matrix(apply(muSigmaGrid, 1, monteCarloSin),
                   ncol = length(muGrid))

par(mfrow=c(1,2))
contour(muGrid, sigmaGrid, actuals,
        xlab = "mu", ylab = "sigma", main = "actual expects")
contour(muGrid, sigmaGrid, mcApprox,
        xlab = "mu", ylab = "sigma", main = "mc without crn")
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_250_0.png)

**图 15.2：** 蒙特卡洛近似与精确计算的对比。

这种实现方式存在三个问题：

- `monteCarloSin()` 不是纯函数，因为它捕获了 `n` 变量，
- 提高右图精度的唯一方法是增加 `n`，并且
- 每次重新运行此代码时，右侧的图看起来都不同。

如果我们想使用公共随机数，可以生成 $Z^1, ..., Z^n \overset{iid}{\sim} \text{Normal}(0, 1)$，并利用以下事实：

$$X^i = \mu + \sigma Z^i \quad (15.3)$$

这导出了蒙特卡洛估计量：

$$\tilde{\mathbb{E}}[\sin(X)] = \frac{1}{n} \sum_{i=1}^n \sin(\mu + \sigma Z^i) \quad (15.4)$$

这是一个朴素地使用公共随机数实现蒙特卡洛的函数。我们全局性地生成一次标准正态随机变量集合。每次调用 `monteCarloSinCRNv1(c(10,1))` 时，都会得到相同的结果。

```r
commonZs <- rnorm(n=n)
monteCarloSinCRNv1 <- function(params){
  stopifnot(params[2] > 0)
  mean(sin(params[1] + params[2]*commonZs))
}
# monteCarloSinCRNv1(c(10,1))
```

让我们比较使用公共随机数与不使用的情况。如图 15.3 所示，公共随机数使图看起来更“平滑”。换句话说，我们在不增加计算时间的情况下提高了采样精度。

```r
mcApproxCRNv1 <- matrix(apply(muSigmaGrid, 1, monteCarloSinCRNv1),
                       ncol = length(muGrid))
par(mfrow=c(1,2))
contour(muGrid, sigmaGrid, mcApprox,
        xlab = "mu", ylab = "sigma", main = "mc without crn")
contour(muGrid, sigmaGrid, mcApproxCRNv1,
        xlab = "mu", ylab = "sigma", main = "mc with crn")
```

![](img/6db624ecbd33b1323c5d072d778e8ff8_251_0.png)

**图 15.3：** 蒙特卡洛：使用与不使用公共随机数的对比。

```r
par(mfrow=c(1,1))
```

这种实现方式有一些新的缺点需要考虑：

- 我们引入了另一个全局变量——一堆名为 `commonZs` 的样本在全局环境中漂浮，并且
- 对全局变量的样本量依赖变得更加模糊。

我们可以使用函数工厂很好地解决这两个问题。

```r
makeMCFunc <- function(n = 1000){
  commonZs <- rnorm(n)
  function(params){
    stopifnot(params[2] > 0)
    mean(sin(params[1] + params[2]*commonZs))
  }
}
monteCarloSinCRNv2 <- makeMCFunc()
# 现在调用 monteCarloSinCRNv2 来近似期望值
# 例如 monteCarloSinCRNv2(c(10,1))
```

这好得多，因为：

- 期望的样本量必须作为函数参数传入，而不是被捕获，
- 重用的标准正态变量不再位于全局环境中，并且
- 在程序员忘记指定样本量的情况下，提供了一个合理的默认样本数。

内部函数确实捕获了 `commonZs`，但它捕获自封闭作用域，而不是全局作用域。捕获并不总是一个糟糕的想法。修改这些变量会很困难，所以我们不需要担心函数行为以不可预测的方式改变。实际上，捕获变量而不是传递它是一个明智的设计选择——现在，由这个工厂创建的函数的最终用户不需要担心插入额外的参数。

让我们再次使用 1000 个样本，并通过将其输出与已知的真实函数进行比较来确保此函数正常工作。在你自己的机器上运行以下代码。注意坐标轴标签中的新希腊字母。

```r
mcApproxCRNv2 <- matrix(apply(muSigmaGrid, 1, monteCarloSinCRNv2),
                     ncol = length(muGrid))
par(mfrow=c(1,2))
contour(muGrid, sigmaGrid, mcApprox,
        xlab = expression(mu), ylab = expression(sigma))
contour(muGrid, sigmaGrid, mcApproxCRNv2,
        xlab = expression(mu), ylab = expression(sigma))
par(mfrow=c(1,1))
```

## 15.4 Python 中的函数作为函数输出

我们也可以在 Python 中编写函数工厂。这是上一节第一个示例的另一种实现。同样，就像在 R 中一样，作为 `greeting_message` 传入的 `str` 在 `func_factory()` 完成工作后仍然存在。

```python
def func_factory(greeting_message):
    def func(name):
        print(greeting_message + ' ' + name)
    return func
greet_with_hello = func_factory("Hello")
greet_with_hello("Taylor")
## Hello Taylor
greet_with_hello("Charlie")
## Hello Charlie
```

让我们考虑另一个不那么平凡的例子。回忆一下本章前面的样条函数：

```python
import numpy as np
def spline(x):
    knot = 3.0
    if x >= knot:
        return x-knot
    else:
        return 0.0
```

这个函数的局限性在于它一次只接受一个元素。不幸的是，我们无法提供一个完整的 Numpy 数组作为参数（例如 `spline(np.arange(3))`）。许多函数确实具有这种行为，利用这一点通常是有利的。如果你还记得我们在 3.4 节关于通用函数的讨论，你可能已经习惯了利用编写向量化代码的优势。

幸运的是，有一种方法可以自动向量化像上面这样的函数：`np.vectorize()`<sup>19</sup>。`np.vectorize()` 接受一个一元函数，并输出它的向量化版本，该版本能够接受整个数组作为输入。这是一个例子。与我们之前使用 `map()` 进行比较。

```python
my_inputs = np.linspace(start = 0, stop = 2*np.pi)
# 创建一个向量化函数
vec_spline = np.vectorize(spline)
vec_spline(my_inputs)[:4]
# 或者 output = list(map(spline, my_inputs)) 来自上次
## array([0., 0., 0., 0.])
```

上面的代码不仅演示了如何从函数返回函数。它也是使用函数作为函数输入的一个例子。当一个函数接受并输出函数时，有一种替代的使用方式，这是 Python 独有的。你可以使用**函数装饰器**<sup>20</sup>。你可以使用 `@` 运算符来*装饰*一个函数 (Lutz, 2013)。

如果你装饰一个函数，这等同于将该函数传递给一个函数工厂（即外部函数）。该函数将接受你定义的函数，修改它，然后以你最初选择的相同名称将其返回给你。

```python
# 而不是 spline = np.vectorize(spline)
@np.vectorize
def spline(x):
    knot = 3.0
    if x >= knot:
        return x-knot
    else:
        return 0.0
spline(my_inputs)[:4]
## array([0., 0., 0., 0.])
```

### 15.4.1 编写我们自己的装饰器

我们可以编写自己的函数工厂，可以用作装饰。主要的限制是这个函数工厂也必须接受一个函数作为参数。这有时可能是限制性的。你可能已经注意到，本节前面的 `func_factory()` 定义并没有这样做。如果你不相信我，作为一个练习，在你阅读完本节后，你可以考虑尝试重写第 15.3 节中使用公共随机数实现蒙特卡洛采样的示例。

在我们过于深入之前，让我们描述一下基础知识。这是我们的第一个装饰器函数 `add_greeting()`。

```python
def add_greeting(func):
    def wrapper(name):
        print('Salutations, ')
        func(name)
    return wrapper
```

装饰器 `add_greeting()` 返回一个函数，该函数是它所给函数的修饰版本。当我们用它装饰一个函数时，它看起来像这样。

```python
@add_greeting
def print_name(first_name):
    print(first_name)
```

你可以通过输入以下内容获得相同的行为。它们是等价的！

```python
def print_name(first_name):
    print(first_name)
print_name = add_greeting(print_name)
```

当你的装饰器接受额外的参数时，事情会变得有点复杂。

```python
@add_greeting("How you doin'")
def print_name(first_name):
    print(first_name)
print_name('Taylor')
## How you doin'
## Taylor
```

那么我们如何编写实现这一点的装饰器呢？要记住的重要一点是，上一个代码块中的 `@add_greeting("How you doin'")` 等同于在函数定义之后编写：`print_name = add_greeting("How you doin'")(print_name)`。这是一个函数返回一个函数再返回一个函数！`add_greeting()` 的定义可能看起来像这样。

```python
def add_greeting(greet):
    def decorator(func):
```

def wrapper(name):
    print(greet)
    func(name)
    return wrapper
return decorator

既然你已经了解了装饰器的工作原理，你就可以放心地使用第三方装饰器了。例如，你可能会遇到 Numba<sup>21</sup> 的 `@jit` 装饰器，它会将你的 Python 函数转换为更快的机器码；`functools` 模块<sup>22</sup> 的 `@lru_cache` 装饰器——它可以通过保存部分输出来加快代码运行速度；或者像 Tensorflow 的 `@tf.function`<sup>23</sup> 这样执行特定应用任务的装饰器。

## 15.5 练习

### 15.5.1 Python 问题

1.  编写一个名为 `@log_dens_eval(left_bound, right_bound)` 的函数装饰器。当它装饰一个函数（例如 `func(x)`）时，不会改变该函数的输入或输出，但会验证函数的输入（此处为 `x`）是否在 `left_bound` 和 `right_bound` 之间。如果不在，则返回负无穷。

2.  分割-应用-合并策略在编写基于树的模型（Breiman 等人，1984）代码时可能很有用。我们不会讨论这些模型如何估计，但我们将编写一个函数，该函数生成另一个函数，能够通过分层输入/预测器/特征空间来生成预测。

    a) 导入数据 "winequality-red.csv"，将其命名为 `wine`，并移除除 `fixed acidity`、`volatile acidity` 和 `quality` 之外的所有列。
    b) 编写一个名为 `generate_pred_func(fixed_cutoff, vol_cutoff, dataset)` 的函数。
        * `dataset` 参数应是一个包含三列（名为 `fixed acidity`、`volatile acidity` 和 `quality`）的 Pandas `DataFrame`。
        * `fixed_cutoff` 参数应是一个浮点数，用于将 `fixed acidity` 分为两个区域。
        * `vol_cutoff` 参数应是一个浮点数，用于将 `volatile acidity` 分为两个区域。
        * 该函数应返回一个函数，例如 `func(fixed_acidity, volatile_acidity)`。这两个参数是浮点数。此函数应返回所有输入位于特征空间相应区域的点中，出现频率最高的质量观测值。

完成此问题后，你应该得到一个 `generate_pred_func()` 的定义，可以如下使用：

```
predict = generate_pred_func(fixed_cutoff=8, vol_cutoff=.5, dataset=wine)
predict(10,10)
```

3.  让我们根据从某人手机上获取的测量数据来预测其正在进行的活动类型。我们将开始实现一个 **K-近邻（KNN）分类器**（Fix 和 Hodges，1989）（Cover 和 Hart，1967）。

考虑来自（Anguita 等人，2013）的数据文件 "X_train.txt" 和 "y_train.txt"，该数据集可从 UCI 机器学习库（Dua 和 Graff，2017）获取。第一个数据集包含手机记录的运动数据，第二个数据集包含人员的活动标签。标签 1 到 6 分别对应行走、上楼、下楼、坐着、站着和躺着。

    a) 将 "x_train.txt" 读入名为 `x_train` 的 DataFrame。
    b) 将 "y_train.txt" 读入名为 `y_train` 的 DataFrame。
    c) 定义一个名为 `standardize(arr)` 的函数，该函数接受一个类数组对象并返回其标准化版本。方法是从每个元素中减去总体均值，然后除以标准差（使用长度作为分母，而不是长度减一）。
    d) 对每一列应用 `standardize()`，并通过用其标准化版本替换所有列来转换 `x_train`。确保覆盖 `x_train`。用一行代码完成此操作。
    e) 编写一个名为 `euclid_dist(arr1, arr2)` 的函数，用于计算两个点/类数组对象之间的欧几里得距离。
    f) 在最接近第一行的 5 行中，最常见的标签是什么？将你的答案赋值给 `my_predict`。假设你导入的两个数据集具有相同的顺序。不要将第一行包含在这 5 个最近邻中。注意不要修改 `x_train` 或 `y_train`。

### 15.5.2 R 问题

1.  一个特定的二元高斯分布的密度函数为

$$f(x, y) = \frac{1}{2\pi} \exp\left[-\frac{x^2 + y^2}{2}\right].$$

在这种特定情况下，随机元素 $X$ 和 $Y$ 是独立的，每个都具有单位方差和零均值。在这种情况下，$X$ 的边缘分布是一个均值为 0、单位方差的正态分布：

$$g(x) = \frac{1}{\sqrt{2\pi}} \exp\left[-\frac{x^2}{2}\right].$$

    a) 编写一个名为 `fTwoArgs(x,y)` 的函数，它接受两个参数，并返回上述密度函数（公式 (1)）在这两个点处的值。
    b) 编写一个名为 `fOneArg(vec)` 的函数，它接受一个参数：一个长度为二的向量。它应返回在该点处评估的公式 (1) 的密度值。
    c) 编写一个名为 `gOneArg(x)` 的函数，用于评估公式 (2) 中的密度。
    d) 生成两个序列，分别命名为 `xPoints` 和 `yPoints`。让它们包含从 $-3$ 到 $3$（包含两端）的二十个等间距数字。
    e) 使用 `expand.grid()` 创建一个名为 `myGrid` 的 `data.frame`。它应有两列，并在其行中包含上述序列中所有可能的点对。"x" 坐标应在第一列。
    f) 使用 `mapply()` 在每个网格点上评估二元密度。将结果存储在向量 `mEvals` 中。
    g) 使用 `apply()` 在每个网格点上评估二元密度。将结果存储在向量 `aEvals` 中。
    h) 使用 `sapply()` 在 `xPoints` 的每个元素上评估一元密度。将结果存储在向量 `sEvals` 中。
    i) 使用 `vapply` 在 `xPoints` 的每个元素上评估一元密度。将结果存储在向量 `vEvals` 中。
    j) 使用 `lapply` 在 `xPoints` 的每个元素上评估一元密度。将结果存储在列表 `lEvals` 中。
    k) 生成二元密度的两个图。一个使用 `persp()`。另一个使用 `contour()`。可以随意使用你在第 13 章练习 1 中用过的代码。
    l) 生成一元密度的第三个图。可以随意使用你在第 13 章练习中用过的代码。

2.  编写一个函数，用于读取给定文件夹中包含的所有数据集。

    - 该函数应命名为 `readAllData(path, extensions)`。
    - 第一个参数 `path` 应是一个字符串，表示你想要搜索文件的文件夹。
    - 第二个参数 `extensions` 应是一个字符向量，包含你感兴趣读取的所有文件扩展名（例如 `c('.txt','.csv')`）。注意使用正则表达式！
    - 该函数应返回一个 `data.frames` 列表。

3.  再次考虑军事化州际争端（v5.0）（Palmer 等人，0）数据集："MIDA 5.0.csv"、"MIDB 5.0.csv"、"MIDI 5.0.csv" 和 "MIDIP 5.0.csv"。

    a) 将这些数据集读入一个 `data.frames` 列表。将其命名为 `dfList`。
    b) 使用 `lapply()` 和 `do.call()` 计算所有这些数据集的最大列平均值。将此平均值存储为 `biggestAve`。将具有此最大平均值的列名存储为 `whichBiggestAve`。无需担心存储此列均值来自哪个数据集。
    c) 使用 `Reduce()` 和 `lapply()` 再次计算最大列平均值。将此数字存储为 `biggestAve2`。

## 参考文献

(1989). Chess (King-Rook vs. King-Pawn). UCI Machine Learning Repository.

(1996). Adult. UCI Machine Learning Repository.

(1997). Car Evaluation. UCI Machine Learning Repository.

(2021). Gspc data. https://finance.yahoo.com/quote/%5EGSPC/history?p=%5EGSPC. Accessed: 2021-10-03.

(2021). Sas® viya® example data sets. https://support.sas.com/documentation/onlinedoc/viya/examples.htm. Accessed: 2021-12-12.

(2021). TensorFlow Datasets, a collection of ready-to-use datasets. https://www.tensorflow.org/datasets.

Abelson, H. and Sussman, G. J. (1996). *Structure and Interpretation of Computer Programs*. MIT Press, Cambridge, MA, USA, 2nd edition.

Albemarle County Geographic Data Services Office (2021). Albemarle County GIS Web. Accessed on 12.07.2021.

Albon, C. (2018). *Machine Learning with Python Cookbook: Practical Solutions from Preprocessing to Deep Learning*. O'Reilly Media, Inc., 1st edition.

Anguita, D., Ghio, A., Oneto, L., Parra, X., and Reyes-Ortiz, J. L. (2013). A public domain dataset for human activity recognition using smartphones. In *ESANN*.

Beazley, D. M. and Jones, B. K. B. K. (2014). *Python Cookbook: Recipes for Mastering Python 3*. Third edition.

Breiman, L., Friedman, J. H., Olshen, R. A., and Stone, C. J. (1984). *Classification and Regression Trees*. Wadsworth and Brooks, Monterey, CA.

Brown, T. (2021). *cPseudoMaRg: Constructs a Correlated Pseudo-Marginal Sampler*. R package version 1.0.0.

Carvalho, C. M., Polson, N. G., and Scott, J. G. (2009). Handling sparsity via the horseshoe. In van Dyk, D. and Welling, M., editors, *Proceedings of the Twelfth International Conference on Artificial Intelligence and Statistics*, volume 5 of *Proceedings of Machine Learning Research*, pages 73-80, Hilton Clearwater Beach Resort, Clearwater Beach, Florida USA. PMLR.

Chang, W. (2013). *R Graphics Cookbook*. O'Reilly Media, Inc.

## 参考文献

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., and Reis, J. (2009). 通过数据挖掘理化性质建模葡萄酒偏好。*决策支持系统*, 47(4):547–553.

Cover, T. and Hart, P. (1967). 最近邻模式分类。*IEEE信息论汇刊*, 13(1):21–27.

Dua, D. and Graff, C. (2017). UCI机器学习数据库。

Efron, B. (1979). Bootstrap方法：对Jackknife的再审视。*统计年鉴*, 7(1):1–26.

Fisher, R.A. & Creator, T. (1988). 鸢尾花数据集。UCI机器学习数据库。

Fix, E. and Hodges, J. L. (1989). 判别分析。非参数判别：一致性性质。*国际统计评论 / Revue Internationale de Statistique*, 57(3):238–247.

Ford, C. (2016). ggplot：弗吉尼亚大学统计实验室研讨会文件，2016年秋季。https://github.com/clayford/ggplot2.

Gelman, A. and Hill, J. (2007). *使用回归和多层/层次模型进行数据分析*. 社会研究分析方法. 剑桥大学出版社.

Grolemund, G. (2014). *R语言实战编程：编写你自己的函数和模拟*. O'Reilly Media.

Guttman, L. (1946). 计算逆矩阵的扩大方法。*数理统计年鉴*, 17(3):336–343.

Harrell Jr, F. E., 与Charles Dupont及众多其他贡献者合作. (2021). *Hmisc: Harrell杂项*. R软件包版本 4.5-0.

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., Gérard-Marchant, P., Sheppard, K., Reddy, T., Weckesser, W., Abbasi, H., Gohlke, C., and Oliphant, T. E. (2020). 使用NumPy进行数组编程。*自然*, 585(7825):357–362.

Hunt, A. and Thomas, D. (2000). *程序员修炼之道：从小工到专家*. Addison-Wesley, Boston [等].

Hunter, J. D. (2007). Matplotlib：一个二维图形环境。*科学与工程计算*, 9(3):90–95.

Janosi, A., Steinbrunn, W., Pfisterer, M., and Detrano, R. (1988). 心脏病数据集。UCI机器学习数据库。

Jones, K. S. (1972). 术语特异性的统计解释及其在检索中的应用。*文献学杂志*, 28:11–21.

Kabacoff, R. I. (2015). *R语言实战*. Manning, 第2版.

Kahn, H. (1950a). 随机抽样（蒙特卡洛）技术在中子衰减问题中的应用-i。*核子学*, 6 5.

Kahn, H. (1950b). 随机抽样（蒙特卡洛）技术在中子衰减问题中的应用。ii。*核子学（美国）已停刊*, 卷: 6, 期: 6.

Kalman, R. E. (1960). 线性滤波与预测问题的新方法。*基础工程杂志*, 82(1):35-45.

Lander, J. P. (2017). *R语言全员指南：高级分析与图形（第2版）*. Addison-Wesley Professional, 第2版.

López, F. (2014). *精通Python正则表达式：即使在最复杂的特性中也能利用Python正则表达式*. Packt Pub, Birmingham, UK.

Lutz, M. (2013). *学习Python*. O'Reilly, Beijing, 第5版.

Matloff, N. (2011). *R语言编程艺术：统计软件设计之旅*. No Starch Press, USA, 第1版.

McKinney, W. (2017). *利用Python进行数据分析：使用Pandas、NumPy和IPython进行数据整理*. O'Reilly Media, Inc., 第2版.

Nadaraya, E. A. (1964). 关于回归估计。*概率理论及其应用*, 9(1):141-142.

Palmer, G., McManus, R. W., D'Orazio, V., Kenwick, M. R., Karstens, M., Bloch, C., Dietrich, N., Kahn, K., Ritter, K., and Soules, M. J. (0). mid5数据集，2011-2014：程序、编码规则和描述。*冲突管理与和平科学*, 0(0):0738894221995743.

Robert, C. P. and Casella, G. (2005). *蒙特卡洛统计方法（Springer统计学丛书）*. Springer-Verlag, Berlin, Heidelberg.

Socher, R., Perelygin, A., Wu, J., Chuang, J., Manning, C., Ng, A., and Potts, C. (2013). 使用组合向量文法进行解析。见于*EMNLP*.

Student (1908). 均值的可能误差。*生物计量学*, 页码 1-25.

VanderPlas, J. (2016). *Python数据科学手册：处理数据的基本工具*. O'Reilly Media, Inc., 第1版.

Watson, G. S. (1964). 平滑回归分析。*Sankhyā：印度统计杂志，A辑（1961-2002）*, 26(4):359-372.

West, M. A. and Harrison, J. (1989). 贝叶斯预测与动态模型.

Wickham, H. (2014). *高级R语言*. Chapman & Hall/CRC The R Series. Taylor & Francis.

Wickham, H. (2016). *ggplot2：数据分析的优雅图形*. Springer-Verlag New York.

Wickham, H. and Grolemund, G. (2017). *R语言数据科学：导入、整理、转换、可视化和建模数据*. O'Reilly Media, Inc., 第1版.

Wilkinson, L. (2005). *图形语法（统计与计算）*. Springer-Verlag, Berlin, Heidelberg.

## 索引

- R中的数组, 48
- 赋值运算符
    - Python中的赋值运算符, 8
    - R中的赋值运算符, 5, 65, 203
    - R中的超级赋值运算符, 82
- 广播, *参见* 循环利用
- 捕获组, 39
- 捕获变量, 79
- R中的闭包, 72
- 控制台
    - RStudio中的控制台, 3
    - Spyder中的控制台, 7
- 复制
    - 深拷贝, 29
    - 浅拷贝, 28
    - Python中的视图, 27
- 数据框, 97
    - Python中的数据框, 100
    - R中的数据框, 98
- 字典, 59
- DRY代码, *参见* WET代码
- 动态查找, 79, 214
- R中的环境, 68, 128
- 转义字符, 10, 34, 35
- 转义序列, 35
- R中的因子, 87
- for循环, 138
- 函数, 65
    - 在Python中创建函数, 66
    - 在R中创建函数, 65
    - 一等函数, 213
    - 函数装饰器, 234
    - 函数工厂, 72
- 函数式编程, 213
    - 纯函数, 213
- ggplot2, 170
- if语句
    - Python中的if语句, 137
    - R中的if语句, 137
- 索引
    - 索引Numpy数组, 24
    - 索引Pandas数据框, 101
    - 索引Pandas序列, 25
    - 索引R中的向量, 24
- 集成开发（IDE）
    - RStudio, 3
- 集成开发环境（IDE）, 3
    - Spyder, 3
- 连接, *参见* 合并
- 列表
    - Python中的列表, 60
    - R中的列表, 59
- Matplotlib, 175
- R中的矩阵, 48
- 合并
    - Python中的合并, 155
    - R中的合并, 153
- 缺失数据, 30
- Python中的模块, 131
- Python中的可变性, 77, 214
- Python中的命名空间, 131, 132
- Python中的Numpy数组, 18, 47
- 面向对象编程, 185
    - Python中的属性, *参见* 数据成员
    - R中的属性, 196
    - Python中的class关键字, 186
    - Python中的类, 186
    - 组合, 185
    - 封装, 186
    - R中的泛型函数, 195
    - 实现, 186
    - 继承, 185
    - 实例, 186
    - 接口, 186
    - R中的方法分派, 196
    - Python中的方法, 187
    - R中的方法, 194, 196
    - 模块化, 186
    - 多态性, 185
    - R中的R6类, 205
    - R中的引用类, 204
    - R中的S3类, 194
    - R中的S4类, 200
- 包
    - Python中的包, 127, 131
    - R中的包, 127
- Pandas, 19, 60, 62, 90, 100, 119, 150, 179, 225
- Pandas序列, 19
- 按赋值传递, 76, 214
- 按值传递, 76, 214
- Python中的序列化, 124
- 循环利用, *参见* 广播
- 正则表达式, 33
- 作用域
    - Python中的函数作用域, 73
    - R中的函数作用域, 70
    - Python中的LEGB, 73
- 脚本, 4
    - Python中的脚本, 7
    - R中的脚本, 4
- 搜索路径
    - Python中的搜索路径, 131
    - R中的搜索路径, 129
- 副作用, 82
- 切片, 103
- Python中的元组, 61, 177
- 向量化, 19
    - 通用函数, 20
- R中的向量, 14, 17
- WET代码, *参见* DRY代码
- 工作目录, 5
    - Python中的工作目录, 8
    - R中的工作目录, 5