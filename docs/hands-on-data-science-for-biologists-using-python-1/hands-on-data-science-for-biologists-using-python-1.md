# Python 生物学家数据科学实用指南






















## 前言

Yasha Hasija 博士

数据科学正迅速成为一门至关重要的学科，它涉及利用大数据来提取有意义的信息。随着医疗保健领域高通量技术的出现，生命科学研究人员分析产生的海量数据变得越来越迫切。计算技能很少或没有的研究人员常常发现这项任务充满挑战。为了克服这一挑战，我们精心编写了本书，使用说明性示例，作为逐步指南，帮助生命科学领域的新手轻松进入数据科学领域。我们选择 Python 作为首选编程语言，因为它易于在所有操作系统上访问、功能多样、界面易懂、易于使用、具有面向对象特性，并且应用范围广泛。

本书将作为任何对编程、数据科学和机器学习基础知识感兴趣的人的入门指南。每个主题都对概念进行了直观的解释，并辅以使用生物学示例的概念实现。本书也可以作为使用标准 Python 代码模板进行生物数据分析的手册，用于模型构建——每章都配有补充文件。文本尽可能做到交互式，并为每个部分附带 Jupyter Notebooks，以帮助读者在本地系统中练习代码。每章都特别设计了示例。

本书分为两部分。第一部分介绍基础 Python 编程和数据处理实践教程。本部分的章节详细阐述了一些基础 Python 库和包的使用。生命科学数据的重要库之一——Biopython——在本部分通过示例进行了解释，包括读写各种生物文件格式、执行成对和多序列比对、处理蛋白质和序列数据等。后续部分详细介绍了使用 NumPy 和 Pandas 进行数据处理、数据可视化技术以及对所有数据分析都很常见的降维方法，并为生物学数据提供了说明性示例。

机器学习是当今许多研究项目不可或缺的一部分，在当今时代拥有无数应用。几乎所有技术学科都已被机器学习和人工网络所改变，生命科学也不例外，机器学习的应用领域从农业到诊断、个性化医疗、药物开发到生物成像——列表还在不断增加。本书的第二部分涉及机器学习算法的 Python 实现。本部分的章节包含机器学习简介，使读者熟悉机器学习中使用的各种术语。本部分还探讨了流行的监督和无监督机器学习算法——如逻辑回归、k-近邻、决策树、随机森林、支持向量机、人工神经网络、卷积神经网络、自然语言处理和 k-均值聚类——并展示了它们在 Python 中的实现。

本书的编写考虑到了生物学家在处理海量数据、分析数据并从中得出有用见解时学习编程的需求。我希望我们的读者能从这本关于使用 Python 为生物学家进行数据科学实践的书中受益。

Yasha Hasija 博士

## 作者简介

**Yasha Hasija 博士（B.Tech, M.Tech, Ph.D.）** 是德里理工大学生物技术系副教授兼校友事务副院长。她的研究兴趣包括基因组信息学、基因组注释、微生物信息学、系统生物学的基因组规模数据整合以及个性化基因组学。她的许多作品已在国际知名期刊上发表，并作为著名书籍的作者和编辑，在生物技术和生物信息学领域做出了显著贡献。她的专业知识，通过她的书籍章节和会议论文，对其他学术研究和教学具有重要意义。她还担任众多国际期刊的编委会成员。

Hasija 博士的工作为她赢得了认可和多项著名奖项——包括 2010 年在法国蒙彼利埃举行的人类基因组会议上颁发的人类基因命名奖。她是印度政府资助的多个研究项目的项目负责人——包括 DST-SERB、CSIR-OSDD 和 DBT。随着 Hasija 博士继续进行研究，她对发现其研究成果的转化意义的热情日益增长。

**Rajkumar Chakraborty 先生（B.Tech, M.Tech）** 在印度西孟加拉邦的孟加拉工程技术学院获得生物技术学士学位，并在印度德里理工大学获得生物信息学硕士学位。他目前正在攻读生物信息学博士学位。他是 2020 年 SAMHAR-COVID19 黑客马拉松中获得“有前途的创新可实施想法奖”的 4 人团队的一员，该团队创新了一种针对 COVID-19 的药物重定位解决方案。他的研究兴趣在于应用机器学习和大数据在生物科学中的整合。

## 1 Python：简介与环境搭建

### 为何学习Python

在了解Python之前，我们应首先明白为何生命科学领域的工作者需要学习编程。我们身处信息技术时代，见证了生物数据（如序列、注释、相互作用、生物活性化合物等）的爆炸式增长。例如，本章撰写于2019年4月时，基因库（NCBI）——最大的核苷酸序列数据库之一——其存储库中已包含2.12亿条序列（https://www.ncbi.nlm.nih.gov/genbank/statistics/）。同样作为原始核苷酸序列库的EMBL，则包含22.538亿条注释序列数据，预计约19.9个月后数据量将翻倍（https://www.ebi.ac.uk/ena/about/statistics）。海量数据的产生得益于高通量技术的出现。要分析这些庞大数据，我们需要计算机的帮助。计算机由中央处理器（CPU）、主存储器和辅助存储设备组成。CPU负责对存储在主存和辅存中的数据进行操作。主存速度与CPU相当，设计上能匹配其速度，但断电后数据即丢失。辅助存储设备则能在计算机关闭后保存数据。这些构成了我们的数字助手——它在执行任务时相当快速且精准，并且不会对重复性工作感到厌倦。然而，为了将任务分配给计算机并获得预期输出，我们需要理解它们的语言，即编程语言。每项生物学研究都涉及使用不同的数据集，并有其独特的问题需要解决——从筛选、合并、子集提取、寻找列表间的共同点，到可能需要定制数据格式以保存和使用信息。编程赋予用户自由思考和实现创新算法、解决各种问题的能力。

随着时间的推移，数据科学也在生命科学领域找到了应用。数据科学有助于在海量结构化或非结构化数据中发现模式，从而为几乎所有生物学前沿领域提供有价值的见解——从发现推定的变异、预测氨基酸替换后果、快速诊断疾病、预测先导药物毒性、预测药效团、个性化或精准医疗，到蛋白质二级和三级结构预测、microRNA与其靶标的相互作用、表观遗传学等。从海量数据中生成假设的第一步是整理大型数据集。整理数据这类任务非常繁琐且耗时，涉及从特定数据库网站、文献等处反复搜索数据。这时我们的数字助手便能派上用场，将我们从这项繁琐的工作中解救出来，因为它能比人类手动思考和执行任务快得多。一个3.0吉赫兹的CPU每秒可处理30亿条指令——这便是计算能力强大的一个例证。

本书的核心主题是为生物学家提供一种实用方法，将数据科学技术应用于组学数据。数据科学通常包括数据分析、数据可视化、数据准备、机器学习等。我们将结合相关生物学问题及其解决方案，讨论每个方面——从基础Python编程开始，以便读者熟悉编程术语。

编程技能对任何生物学家来说都是一项宝贵的资产。目前已开发出多种编程语言。有些用于即时计算、网站创建和数据库生成等，而有些则是为在多种应用领域使用而开发的通用编程语言。Python就是通用编程语言的一个例子。大约30年前，Guido van Rossum在荷兰出于兴趣开发了它，并以英国著名喜剧团体“蒙提·派森的马戏团”命名。如今，Python在数据科学、Web开发、数据可视化和桌面应用等多个领域都有应用。Python是数据科学和机器学习领域最受欢迎的编程语言之一，且由社区驱动。由于其学习曲线平缓，许多专家推荐初学者将其作为第一门编程语言来学习。Python主要具有类似英语的简洁可读语法，用户易于理解。例如，如果想找出蛋白质序列中符号为“L”的亮氨酸所占比例，以下Python代码即可实现：

```python
Protein = "MKLFWLLFTIGFCWAQYSSNTQQGRTSIVHLFEWRWDIALECERY"
Leu_contain = Protein.count('L')/len(Protein)
print(Leu_contain)
```

这段代码与英语非常相似。第一行是蛋白质序列。第二行通过计算“L”在序列中出现的次数，然后除以序列总长度，来计算亮氨酸残基（用字母“L”表示）。最后打印出的值为**0.108**。

得益于Python代码的可读性，学习者可以更专注于编程概念和问题本身，而非语言语法。由于Python由社区驱动且拥有最大的社区之一，它已发展出包含多个重要库的生态系统，这些库或预装或可免费安装。这些库有助于快速高效地开发复杂应用，因为无需从头编写所有代码。

学习Python的另一个优势是，由于流行库的开发，它可用于多种目的，例如：

- Django、Flask、Pylons等框架用于创建静态和动态网站。
- Pandas、NumPy和Matplotlib等库可用于数据科学和可视化。
- Scikit-Learn和TensorFlow是用于机器学习和深度学习的高级库。
- 可以使用PyQt、Gtk和wxWidgets等包构建桌面应用。
- BeeWare或Kivy等模块在移动应用领域处于领先地位。

学习编程与学习一门新语言相同；我们必须先理解词汇和语法。然后，我们学习如何构建一些有意义但简洁的句子。使用这些句子，我们再组成段落，最后写出我们自己的故事。在本书中，我们将从Python语法和词汇开始。然后，我们将构建与生物学相关的小程序，帮助生物学家通过解决对他们重要的问题来学习编程。

### 安装Python

我们使用Python 3.7，这是当前稳定的Python版本。大多数操作系统要么默认已安装Python，要么可以从Python软件基金会网站（https://www.python.org/）免费下载。安装Python后，在Windows中打开Python Shell，或在Mac或Linux终端中输入“python3”，如下所示：

```
Python 3.7.3 (v3.7.3:ef4ec6ed12, Mar 25 2019, 22:22:05) [MSC v.1916 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
>>> 
```

指令在“>>>”后输入。让我们开始输入第一条指令并按回车键。

```python
>>> print('Welcome to Python')
Welcome to Python
```

我们的第一条指令很简单——打印“Welcome to Python”。如果运行正确，则说明Python已成功安装，我们一切就绪，可以开始了！

### 安装Anaconda发行版

如前所述，Python有各种包，可帮助我们编写更少的代码。逐个安装每个包非常耗时。此外，由于本书以数据科学应用为中心，我们将需要许多广泛使用的包及其依赖项。为了节省搭建编码环境的时间，我们将安装Anaconda发行版的Python。Anaconda发行版预装了数据科学包，在数据科学家中最受欢迎。大多数统计、数据可视化和机器学习包都内置于Anaconda发行版中。它本质上是Python，预装了一系列各种有用的工具和包。我们还将获得IPython（即交互式Python shell）和类似Jupyter Notebook的包。Jupyter Notebook将在本书中用于编写和执行代码。Jupyter Notebook是一种基于IPython发行版的交互式笔记本。作为服务器-客户端应用程序，Jupyter Notebook应用程序使我们能够通过互联网浏览器在笔记本中编写、编辑和运行代码。该应用程序甚至可以在没有互联网访问的个人计算机上执行。它附带一个集成开发环境（IDE），具有变量和包的自动填充选项。Jupyter Notebook也是共享代码的简便方式，因此本书中使用的代码可以下载并在用户的机器上执行。

有关Anaconda发行版的更多信息，可以访问其官方网站（https://www.Anaconda.com/distribution/）。要在计算机上安装Anaconda，请访问（https://www.Anaconda.com/distribution/#download-section）。选择Python 3.x版本（其中x大于或等于7），然后根据用户的操作系统（即Windows、Linux或Mac OS）下载图形安装程序。按照图形安装程序的说明操作，并保持所有默认选项勾选。

### 运行Jupyter Notebook

安装Anaconda发行版后，我们现在可以打开Jupyter Notebook，然后编写我们的第一行代码。为此，在Windows中打开Anaconda命令提示符，或在Linux或Mac OS用户中打开终端。输入“Jupyter Notebook”，应用程序应在默认互联网浏览器中打开，地址为：http://localhost:8888（当然，前提是端口8888当前未被使用）。用户也可以通过“Anaconda Navigator”打开Jupyter Notebook，在应用程序中搜索相同术语即可。请参考下面的截图（图1.1），以确认我们是否在同一页面上。

“Files”选项卡显示工作目录中可浏览的文件和文件夹列表。“Running”选项卡显示当前活动的Jupyter Notebook或终端。“Clusters”选项卡用于连接到节点的多台计算机的集合。要创建新文件、文件夹或Jupyter Notebook，请单击页面右上角的“New”按钮。单击“New”按钮后，会出现一个下拉菜单

### 程序的构建模块

在接下来的几章中，我们将进一步学习Python的词汇、语法以及问题解决方法。我们将探索Python的强大功能，并将这些能力融合起来，创建令人兴奋的程序。
构建程序有一些基本模式。这些构建模块不仅适用于Python程序，对于任何编程语言来说，它们也大同小异。下面将对此进行讨论：
**输入：** 从用户那里接收数据/信息。输入可能来自键盘输入、读取像Fasta Q或PDB这样的文件，甚至是从某种形式的传感器获取信息——例如，来自生物医学设备或颜色检测。
**输出：** 显示结果、将结果存储到文件中，或者有时向其他设备发送命令，例如在机器人技术或自动化中。
**顺序执行：** 按照脚本中描述的顺序，逐条执行语句。
**条件执行：** 检查特定条件，运行和/或跳过某些命令。
**重复执行：** 持续执行一组语句，可能略有差异。
**重用：** 编写一批指令一次，为其命名，然后在程序中需要时重用这些语句。

### Python中的错误

Python通过精确定位正在使用的语句和库来提供相当详细的错误信息。纠正或理解错误有时很麻烦，但这个过程能磨练你成为一名成功的程序员。错误有不同的类型。有些是Python可以理解的，这些可以作为警告发出提醒，但大多数时候错误并非Python原生，因此程序有时会以意外的结果执行。以下是本次讨论中的三种主要错误类型：
**语法错误：** 这些是最容易理解和纠正的错误。通常发生在用户打乱了Python的语法规则，而Python对这些混乱的语句感到困惑时。Python会告诉用户困惑的确切位置（行和词），并要求用户纠正。对于学习者来说，这是最常见的错误或错误信息。正确构建语句是正确执行的基本要求。
**逻辑错误：** 这些是Python不理解程序并以意外结果执行的错误。当用户的语句语法正确但含义并非本意时，就会发生这些错误。逻辑错误是缺陷，调试过程将在此处提供帮助。用户必须仔细检查所有步骤以找到缺陷。
**语义错误：** 当用户以正确的顺序给出语法正确的语句，但程序存在问题时，就会发生这类错误。例如，当用户尝试将一个数字与一个字符串相加或相减时。这种操作是不可能的，并会引发语义错误——指出操作或语句的问题。

读者将会遇到很多错误，纠正这些错误需要运用上述讨论的提问技巧。

有了这些先决知识和环境设置，我们现在准备好深入探索Python语言的精彩世界，并开始编写我们的程序。在本书中，代码以逐步解释的方式呈现，以便于理解并应用于解决具体问题。数据科学技术有时需要非常深入的数学和统计学理解。这些超出了本书的范围。然而，我们将在每个部分提供必要且直观的解释。我们希望这些丰富的知识能帮助读者理解并欣赏编程对生物学家的实用性、Python语言的特性、Python与数据科学在生物学中的结合，并最终发现学习这一切的有趣方式。

### 练习

```
>sp|Q9SE35|20-107

QSIADLAAANLSTEDSKSAQLISADSSDDASDSSVESVDAASDVSGSSVESVDVSGSSL
ESVDVSGSSLESVDDSSEDSEEELRIL
```

1.  为什么生物学家需要学习编程？
2.  程序员通常会遇到哪些类型的错误？
3.  评述典型计算机程序的构建模块。
4.  安装Anaconda发行版相对于原生Python有哪些优势？
5.  数据科学在生物学领域有哪些应用？
6.  写出Jupyter Notebook中菜单的功能。
7.  使用Python编程语言计算给定肽序列中的丝氨酸（S）含量。

## 2 基础Python编程

在本章中，我们将对Python编程进行基本理解和概述，这是任何形式数据分析的先决条件。变量和运算符、字符串、列表和元组、字典、条件、循环、函数和对象是本章涵盖的一些主题。
让我们从Python中用于注释语句的熟悉语法开始。如果一个语句或一行以“#”开头，那么Python将忽略它。注释有助于使任何代码自解释。我们将在需要的地方大量使用注释，以使代码对读者更易于理解。

```
代码：
#让我们打印“Hi there!”
print('Hi there!')

输出：
Hi there!
```

在Jupyter Notebook中按下“ctrl + enter”执行上述代码后，以“#”开头的第一条语句或行将被忽略，结果我们将看到“Hi there!”。因此，第一行是注释，描述了代码将打印“Hi there!”。

### 数据类型和运算符

#### 数据类型

顾名思义，数据类型是可以在Python中存储和分析的不同类型的数据，例如数字、字符和布尔值。在各种数据类型中，四种最常见的数据类型是：

-   int（整数或整数）
-   float（小数或浮点数）
-   bool（布尔值或真/假）
-   str（字符串或字符集合，如文本）

Python表示数字有两种重要方式：int和float。小数（float），例如1.0、3.14、−2.33等，可能比整数或整数（如1、3、−4、0等）占用更多空间。可以这样想：如果我们取0和1之间的整数，那么我们只会看到0和1这两个数字，但是，在小数的情况下，我们会在0.0和1.0之间得到无限多个数字。接下来，我们有布尔数据类型，即“True”或“False”，这些用于构建条件，我们很快就会学到。最后，“str”或字符串数据类型是生物学家最需要和最常遇到的数据类型——无论是DNA、RNA和/或蛋白质序列还是名称，大多数都是文本或字符串。因此，我们在本章中为字符串设置了一个单独的部分。这里必须提到的是，字符串类型的数据总是包含在引号内，即（‘<字符串数据>’）。例如，‘ATGAATGC’对Python来说将是一个字符串。

#### 运算符

在本节中，我们将讨论 Python 中的一些标准运算符。我们熟悉其中一些运算符，如“+”、“-”、“*”、“/”、“=”和“**”。

**表 2.1**
Python 中的一些常见运算符。

| 符号 | 名称 |
| :--- | :--- |
| + | 加法 |
| - | 减法 |
| * | 乘法 |
| / | 除法 |
| ** | 幂运算 |
| % | 取模 |
| = | 等于 |

整数和浮点数之间的运算总是返回浮点类型的结果，两个整数之间的运算将返回整数，但除法除外，除法仍然返回浮点类型。随后，我们可以使用整数除法运算符（即“//”）来获得整数类型的除法结果。

#### 运算顺序 – PEMDAS

对于涉及两个或多个运算符的复杂计算，运算顺序由 PEMDAS 规则决定：

1. 括号 ()
2. 幂运算 **
3. 乘法 *
4. 除法 / // %
5. 加法 +
6. 减法 –

遵循 PEMDAS 后，顺序从左到右进行。例如，尝试计算“2 + 5*4/2”。根据“PEMDAS”，首先计算“5*4”，然后计算“5*4/2”，最后计算“2 + 5*4/2 = 12”。现在，如果用户必须打破这个顺序，他们可以使用括号，就像在纸上解方程时一样。

### 变量

Python 中的变量就像数学中的代数变量。我们将变量视为一个带有名称的盒子，它可以容纳任何值或数据类型。变量还可以继承其存储值的所有属性。变量由两部分组成：名称和值。我们使用等于号“=”运算符为值分配一个名称。名称在左侧，值在右侧。

```
Code:
length_of_gene = 1300
print (length_of_gene)
```

**输出：**
1300

一旦我们分配了一个变量，我们就可以调用它们。在下面的示例中，我们可以看到变量：“length_of_gene”和“length_of_introns”被赋值，然后用于查找 mRNA 长度并将其存储在另一个名为“length_of_mRNA”的变量中。

```
length_of_gene = 1300
length_of_introns = 350
length_of_mrna = length_of_gene - length_of_introns
print(length_of_mrna)
```

**输出：**
950

从现在开始，我们将在其他程序中使用这些变量。
变量使我们的程序足够清晰易读，并且它们是可重用的。例如，如果用户必须使用长蛋白质或核苷酸序列，那么每次编写它都是不明智的。因此，我们可以将其分配给一个变量，并且每次需要时都可以重用它。变量可以分配给其他变量，随时重新分配给不同的值，也可以分配给另一个变量。让我们用代码来解释这一点：

```
some_var = 100
another_var = some_var
some_var = 300
length_of_gene, length_of_introns = 1300, 350
```

在代码中，“another_var”被分配与“some_var”相同的值，下一行“some_var”被重新分配给另一个值。当为变量分配新值时，旧值将被遗忘，因此无法检索。这种变量的重新分配也可以用不同的数据类型完成。例如，包含整数的变量可以重新分配给包含字符串的变量，反之亦然。这个特性在许多其他编程语言中并不成立。在最后一条语句中，两个变量在同一条语句中被赋值——这也是 Python 的独特之处，使其区别于任何其他编程语言。最后但同样重要的是，变量名区分大小写——例如，变量名“protein_id”不能被称为“Protein_ID”或“PROTEIN_ID”。

#### 变量命名规则

在 Python 中，可以按照一组规则为变量分配命名：

- 变量名必须以字母或下划线开头。
- 名称的其余部分应由字母、数字或下划线组成。不允许使用特殊字符，如“@”、“.”等。
- 如前所述，Python 变量区分大小写。
- 有 33 个词被禁止用作变量名，因为它们是 Python 3.7 词汇表中的词，被称为关键字。所有 Python 关键字都列在表 2.2 中。

**表 2.2**
Python 中的关键字

| | | | | |
| :--- | :--- | :--- | :--- | :--- |
| False | else | import | pass | yield |
| None | break | except | in | raise |
| True | class | finally | is | return |
| and | continue | for | lambda | try |
| as | def | from | nonlocal | while |
| assert | del | global | not | with |
| elif | if | or | | |

大多数 Python 程序员更喜欢按照以下准则命名变量：

- 大多数变量应使用“snake_case”，这意味着单词之间有下划线。
- 除常量外，大多数变量使用小写字母。
- CamelCase 用于定义类或函数。请注意，本章中我们有专门的章节介绍类和函数，所以现在只需记住这一点。

### 字符串

对于计算机程序员来说，字符串是字符的集合，或者更常见的是任何文本。在生物信息学研究中，处理字符串非常常见——例如测序文件、在序列中查找模式、从文本中挖掘数据、处理来自各种文件格式的数据等。通过将字符序列括在一对单引号、双引号、三单引号或三双引号之间，可以在 Python 中构造字符串对象。虽然括在单引号或双引号之间的字符只能是单行，但括在三单引号或三双引号之间的字符可以是多行。让我们看下面的例子：

```
#### 一对单引号内的字符串
seq_1 = 'ATGCGTCA'
print(seq_1)
print('---------')

#### 一对双引号内的字符串
seq_2 = "ATGCGTCA"
print(seq_2)
print('---------')

#### 一对三单引号内的字符串
seq_3 = '''ATGCGTCA'''
print(seq_3)
print('---------')

#### 一对三双引号内的字符串
seq_4 = """ATGCGTCA"""
print(seq_4)
print('---------')
```

```
#### 一对三单引号内的字符串，可以有多行
seq_5 = '''MALNSGPPA
IGPYYENHGY'''
print(seq_5)
print('----------')

#### 一对三双引号内的字符串，可以有多行
seq_6 = """IGPYYENHGY
IGPYYENHGY"""
print(seq_6)
```

**输出：**
ATGCGTCA
----------
ATGCGTCA
----------
ATGCGTCA
----------
ATGCGTCA
----------
IGPYYENHGY
----------
IGPYYENHGY
IGPYYENHGY

定义字符串数据类型时，字符应括在相同类型的引号内——通常是单引号或双引号。

#### 转义序列字符

假设用户必须使用双引号或单引号在不同行打印文本，因为程序员通常喜欢使用双引号或单引号来定义文本。也许，用户想在引号内使用引号或更多。在这里，我们有转义序列字符来帮助我们。这些确实不是 Python 独有的，在其他各种语言中也能找到。下面列出了转义序列及其含义：

| 转义序列 | 含义 |
| :--- | :--- |
| \newline | 忽略 |
| \\ | 反斜杠 (\) |
| \' | 单引号 (') |
| \" | 双引号 (") |
| \a | ASCII 响铃 (BEL) |
| \b | ASCII 退格 (BS) |
| \f | ASCII 换页 (FF) |
| \n | ASCII 换行 (LF) |
| \r | ASCII 回车 (CR) |
| \t | ASCII 水平制表符 (TAB) |
| \v | ASCII 垂直制表符 (VT) |
| \ooo | 八进制值为 ooo 的 ASCII 字符 |
| \xhh... | 十六进制值为 hh... 的 ASCII 字符 |

尽管其中大多数并不常用，但我们仍会尝试一些示例。

```python
##### 转义字符
print(' Hey Ashok, "How\'re you?" ') #转义单引号
print('----------')
print('First line\nSecond line') #转义换行符
print('----------')
print('\\') #转义反斜杠
```

```
Hey Ashok, "How're you?"
----------
First line
Second line
----------
\
```

在此示例中，展示了转义字符的应用。它们主要用于使用Python编写文本文件。

#### 字符串索引：

字符串是字符的集合或序列，因此在Python中，可以通过使用索引来获取单个字符或文本的一部分。要获取字符，我们需要在字符串名称后的方括号对中放置索引号。
下面是一个在DNA序列“ATGCGTCA”中使用字符串索引来打印第二个核苷酸的示例。
需要注意的是，任何字符串的索引都从0开始，从最左边的字符开始——这意味着第一个核苷酸“A”的索引是0，第二个核苷酸“T”的索引是1，依此类推。在反向索引中，索引从最右边的字符开始，以-1开始，这意味着最后一个核苷酸“A”的反向索引是-1，倒数第二个核苷酸“C”的反向索引是-2，依此类推。

```python
dna_seq = 'ATGCGTCA'
print(dna_seq[1])
```

```
T
```

在输出中我们得到了“T”，但第一个核苷酸是“A”。这是因为，与我们通常的习惯不同，Python的计数从零开始。
下图展示了Python中字符索引的另一个示例，其中第一行是序列；第二行是核苷酸的正向索引，第三行显示了反向索引（图2.1）：

| A | T | G | C | G | T | C | A |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

图2.1 Python中的字符串索引。

以下是提取字符串第一个字符的代码：

```python
##### 提取第一个核苷酸
dna_seq = 'ATGCGTCA'
print(dna_seq[0])
print('---------')

##### 获取倒数第二个核苷酸
print(dna_seq[-2])
```

输出：
A
---------
C

要获取文本或字符串的一部分，使用的注释是“string_name[start: end]”，其中“start”是起始索引，“end”是延伸到的索引，但不包括该索引处的字符。

- dna_seq[3:6] 是 “CGT” - 从索引3开始，延伸到但不包括索引6的字符
- dna_seq[3:] 是 “CGTCA” - 任一索引留空默认为字符串的起始或结束索引
- dna_seq[:] 是 “ATGCGTCA” - 两个字段都留空总是生成整个字符串的副本
- dna_seq[1:5] 是 “TGCGTCA” - 过大的索引会被截断到字符串长度
- dna_seq[:-4] 是 “ATGC” - 选择到但不包括最后四个字符
- dna_seq[-4:] 是 “GTCA” - 从右端第四个字符开始到右端

#### 字符串连接

有几种方法可以连接或拼接字符串。最简单和最常见的方法是使用加号（+）来连接字符串，或者简单地说，就是将它们相加。

```python
#字符串连接
dna_1 = 'ATGCGTCA'
dna_2 = 'ACTGCGTC'
full_dna = dna_1 + dna_2
print('The sequence of DNA is ' + full_dna)
```

输出：
The sequence of DNA is ATGCGTCAACTGCGTC.

我们可以使用“+”运算符添加任意数量的字符串。这里需要注意的一个重要事项是，在添加字符串时，所有数据类型都应该是字符串——例如，如果我们添加一个字符串和一个整数，比如“ACTGCGTC” + 4，那么将会出现错误消息，提示“str”类型和“int”类型不能相加。要添加数字，我们必须使用str(number)函数将数字转换为“str”类型。虽然我们不能将整数与字符串相加，但我们可以使用“*”运算符和“int”数据类型来多次打印相同的字符串。例如，“ACTGCGTC”*2会将字符串加倍为“ACTGCGTCACTGCGTC”。

#### 字符串中的命令

有各种命令可用于对字符串进行所需的修改或执行分析。我们将在本节中讨论一些最常见的方法。请记住，这些方法不会修改字符串本身，而是生成一个新字符串，因为字符串是一种不可变的数据类型。让我们回到Jupyter Notebook，尝试以下代码：

```python
#将字符串转换为小写字母
dna_seq = 'ATGCGTCA'
print(dna_seq.lower())
print('----------')
print(dna_seq)
```

```
atgcgtca
----------
ATGCGTCA
```

在上面的示例中，使用了lower()方法。它将字符串转换为小写字母。我们还可以观察到，在应用lower()方法后，原始变量“dna_seq”并未更改。同样，使用命令str.upper()会将字符串转换为大写字母。更多用于字符串修改的命令包括count()、find()和len()。它们的用法描述如下：

```python
dna_seq = 'ATGCGTCA'
print(dna_seq.count('A')) #str.count()计算选定字符串在父字符串中出现的所有次数。
print(dna_seq.find('GT')) #str.find()返回选定字符串在父字符串中第一次出现的索引。
print(len(dna_seq)) # len()返回字符串的长度。
```

```
2
4
8
```

在上面的示例中，“len()”是一个返回字符串长度的函数。有一个主要方法叫做str.split()，它非常频繁地用于从分隔文本文件格式（如CSV、TSV等）中提取数据。CSV代表逗号分隔值，其中每列的值由逗号分隔符分隔；TSV代表制表符分隔值，其中每列的值由制表符分隔符分隔。

```
Pregnancies,Glucose,BloodPressure,SkinThickness,Insulin,BMI,DiabetesPedigreeFunction,Age,Outcome
6,148,72,35,0,33.6,0.627,50,1
1,85,66,29,0,26.6,0.351,31,0
8,183,64,0,0,23.3,0.672,32,1
1,89,66,23,94,28.1,0.167,21,0
0,137,40,35,168,43.1,2.288,33,1
```

图2.2 CSV格式文件示例。

图2.2是一个CSV格式文件的示例，其中第一行称为标题行，包含列名，其余行是实例，每列的值由逗号分隔。如果我们使用str.split()方法将每一行视为字符串，就可以提取每一行的值：

```python
#str.split()
first_row = '6,148,72,35,0,33.6,0.627,50,1'
Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, Outcome = first_row.split(',')
print(Glucose)
print(BloodPressure)
print(Insulin)
print('---------')
print(first_row.split(','))
```

输出：
148
72
0
---------
['6', '148', '72', '35', '0', '33.6', '0.627', '50', '1']

让我们逐行研究上面的代码。我们将第一个观察值（即图2.2所示CSV文件的第二行）分配给一个名为“first_row”的变量。其次，我们使用Python的多变量赋值特性，将每一列设置为变量，并将第一个观察值分别作为它们的值。这里，split(',')方法收集一个字符串并返回一个由逗号分隔的值列表。我们可以打印以CSV文件标题中列名命名的变量。此外，输出的最后一行是分割后的值列表。列表是Python中的一种特定数据类型，我们将在下一节中讨论。我们只是浅尝辄止，应该注意的是，字符串数据类型还有其他令人兴奋的方法。读者可以随时参考Python文档来查找所有可用的字符串方法。

### 列表和元组

既然我们已经熟悉了整数、字符串和布尔值等数据类型，我们将在本节中讨论另外两种数据类型——列表和元组。
列表和元组存储或持有任何数据类型的多个值——类似于容器。它们也被称为数据结构，因为它们以特别方便的方式存储数据，以便以后可以轻松检索。

#### 列表

虽然字符串是字符的集合或序列，但列表是一系列值，更类似于其他编程语言中的数组，但相对更灵活。列表中的值称为项或元素。列表的一些基本特征是：

- 列表是有序的。列表记录插入项的顺序，并且可以稍后检索。
- 列表中的对象可以通过索引访问。
- 列表可以包含任何实体——数字、字符串、元组，甚至其他列表。
- 列表可以修改或可变。可以对列表进行更改；可以添加新项；可以删除或修改现有项。

构建新列表有多种方式。最佳方法是将元素置于方括号 `[]` 中，并用逗号分隔。

```python
##### 创建一个名为 "list" 的空列表
list = [ ]
##### 向列表中添加值
list = [ 1, 2, 3, 4, 5]
##### 打印列表
list
```

输出：
[1, 2, 3, 4, 5]

列表可以容纳任何数据类型或对象，并且可以赋值给任意变量。

```python
##### 添加值时无需考虑其数据类型：整数、字符串、浮点数。
list = [1, 2, 3, 'Metformin', 4.0, 4/2]
list
```

输出：
[1, 2, 3, 'Metformin', 4.0, 2.0]

```python
##### 创建一个名为 drug_name 的列表
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
print(drug_name)
```

输出：
['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']

#### 访问列表中的值

与字符串类似，列表项也有索引，正向索引从“0”开始，反向索引从“-1”开始（图 2.3）。

| ['Metformin' | 'Acarbose' | 'Canagliflozin' | 'Dapagliflozin'] |
| :---: | :---: | :---: | :---: |
| 0 | 1 | 2 | 3 |
| -4 | -3 | -2 | -1 |

图 2.3 Python 列表索引。

我们可以使用方括号 `[]` 和索引来访问列表中的元素。

```python
##### 访问列表中的元素
print(drug_name[0]) # Metformin
print(drug_name[-2]) # Canagliflozin
##### 计算列表的长度。
print(len(drug_name))
##### 计算列表中单个元素的长度
print(len(drug_name[0])) # "Metformin" 的长度为 9
```

**输出：**
Metformin
Canagliflozin
4
9

#### 嵌套列表

列表可以容纳任何类型的数据，列表本身也可以包含列表。一个列表包含在另一个列表中，称为嵌套列表。嵌套列表常用于存储和访问二维矩阵数据。图 2.4 展示了如何访问嵌套列表元素及其作为二维数据的表示。

![](img/4e70e3dd368f8cba26a870b933696bfa_30_0.png)

**图 2.4** a) 嵌套列表索引和 b) 嵌套列表作为二维数据的表示。

让我们深入 Python，从嵌套列表中提取一些元素。

**代码：**

```python
##### 列表中的列表形如 list = [[], [], []]
list_in_list = [['list0_0','list0_1','list0_2'],
['list1_0','list1_1','list1_2']]
##### 获取 'list1_2'
print(list_in_list[1][2])
```

**输出：**
list1_2

访问列表的子部分称为列表切片。字符串切片运算符也用于切片列表。与字符串类似，如果省略第一个索引，则切片从开头开始；列表同样适用此规则。如果省略第二个索引，则切片将进行到末尾。因此，如果两者都省略，则切片成为整个列表的副本。

**代码：**

```python
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
##### 第一个索引是包含的（在 : 之前），最后一个（在 : 之后）是不包含的。
##### 不包含索引 2
print(drug_name[0:2])
##### 直到索引 3 的所有内容
print(drug_name[:3])
##### 从索引 1 到列表末尾
print(drug_name[1:])
##### 复制整个列表
print(drug_name[:])
```

**输出：**
['Metformin', 'Acarbose']
['Metformin', 'Acarbose', 'Canagliflozin']
['Acarbose', 'Canagliflozin', 'Dapagliflozin']
['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']

我们可以使用 "+" 运算符连接两个列表，使用 "*" 运算符将列表重复指定次数。

**代码：**

```python
diabetes_drug = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
pcos_drug = ['Drospirenone', 'Metformin', 'Letrozole', 'Norgestimate']
##### 使用 '+' 运算符连接列表
all_drugs = diabetes_drug + pcos_drug
print(all_drugs)
print('---------')
##### 在列表中使用 '*' 运算符
drugs = ['Metformin']*4
print(drugs)
```

**输出：**
['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin', 'Drospirenone', 'Metformin', 'Letrozole', 'Norgestimate']
---------
['Metformin', 'Metformin', 'Metformin', 'Metformin']

#### 列表方法

Python 为列表提供了一些内置方法，例如：

- `count()` 方法将产生列表中某个项的总出现次数。
- `index()` 将提供某个项的索引。
- `append()` 在列表末尾添加一个项。
- `remove()` 将删除列表中该项的第一次出现。
- `pop()` 将删除用户提供的索引处的项。
- `min()`、`max()` 和 `sum()` 将提供由数值构成的列表的最小值、最大值和总和。
- `len()` 将提供列表中的总项数。

我们将在下面的示例中使用上一个示例中的列表 "all_drugs"：

**示例 1：**

```python
all_drugs = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin', 'Drospirenone', 'Metformin', 'Letrozole', 'Norgestimate']

print(all_drugs.count('Metformin'))
print(all_drugs.index('Canagliflozin'))
all_drugs.append('New_Drug')
print(all_drugs)
all_drugs.remove('Metformin')
print(all_drugs)
##### 删除指定索引处的项
##### 此函数还将返回你从列表中移除的项
##### 默认是最后一个索引
print(all_drugs.pop(0))
print(all_drugs)
print(all_drugs.pop(0))
print(all_drugs)
```

**输出：**
2
2
['Norgestimate', 'Metformin', 'Metformin', 'Letrozole', 'Drospirenone', 'Dapagliflozin', 'Canagliflozin', 'Acarbose', 'New_Drug']
['Norgestimate', 'Metformin', 'Letrozole', 'Drospirenone', 'Dapagliflozin', 'Canagliflozin', 'Acarbose', 'New_Drug']
Norgestimate
['Metformin', 'Letrozole', 'Drospirenone', 'Dapagliflozin', 'Canagliflozin', 'Acarbose', 'New_Drug']

**示例 2：**

```python
##### 仅包含数字的列表
number_list = [3, 7, 2, 11, 8, 10, 4]
print(min(number_list), max(number_list), len(number_list), sum(number_list))
```

**输出：**
2 11 7 45

#### 列表排序

`List.sort()` 方法可用于对数值列表进行升序或降序排序，或对字符串列表进行 A-Z 或 Z-A 字母顺序排序。

**代码：**

```python
number_list = [3, 7, 2, 11, 8, 10, 4]
##### 排序并修改原始列表
###### 升序
number_list.sort()
print(number_list)
##### 排序并修改原始列表
###### 降序
number_list.sort(reverse = True)
print(number_list)

##### 排序并修改原始列表
###### A-Z
all_drugs.sort()
print(all_drugs)

##### 排序并修改原始列表
###### Z-A
all_drugs.sort(reverse = True)
print(all_drugs)
```

**输出：**

```
[2, 3, 4, 7, 8, 10, 11] [11, 10, 8, 7, 4, 3, 2]

['Acarbose', 'Canagliflozin', 'Dapagliflozin', 'Drospirenone', 'Letrozole',
'Metformin', 'Metformin', 'Norgestimate']

['Norgestimate', 'Metformin', 'Metformin', 'Letrozole', 'Drospirenone',
'Dapagliflozin', 'Canagliflozin', 'Acarbose']
```

#### 列表与元组的区别

列表和元组都是任何类型值或对象的集合或序列，它们以特定顺序存储。在大多数情况下，列表和元组是相同的，但有一些差异；因此，在本节中，我们将通过它们与列表的区别来理解元组。

- 列表和元组有不同的语法。列表用方括号 `[]` 括起来，而元组用圆括号 `()` 括起来。

**代码：**

```python
list_of_numbers = [1,2,3,4]
tuple_of_numbers = (1,2,3,4)

print(list_of_numbers)
print(tuple_of_numbers)
print(type(list_of_numbers))
print(type(tuple_of_numbers))
```

**输出：**

```
[1, 2, 3, 4]
(1, 2, 3, 4)
<class 'list'>
<class 'tuple'>
```

- 列表是可变的，而元组是不可变的。我们可以更改或修改列表中的项，但不能更改或修改元组中存储的值。如果我们尝试修改任何元组，Python 将报告错误。

```python
list_of_numbers = [1,2,3,4]
```

```python
##### 可变列表 vs 不可变元组
list_of_numbers[2] = 5
print(list_of_numbers)

print('--------------------------------------------------')
tuple_of_numbers = (1,2,3,4)
tuple_of_numbers[2] = 5
```

```
输出：
[1, 2, 5, 4]
--------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-175-c46bde4c191e> in <module>
      3 print(list_num)
      4 
----> 5 tuple_of_numbers[2] = 5

TypeError: 'tuple' object does not support item assignment
```

在此示例中，错误清楚地解释了元组对象不能被修改。

- 元组比列表使用更少的内存。
- Python 为列表提供的内置方法比元组多。

乍一看，列表似乎总是可以替代元组。然而，元组是一种非常有用的数据结构。选择使用元组而不是列表意味着数据不应被修改。

### Python 中的字典

字典是 Python 中实现的一种数据结构，在其他编程语言中通常称为哈希表或哈希映射。字典是“键: 值”对的集合，其中单个值映射到一个键。构建字典有多种方式。最佳方法是将“键: 值”对放在花括号 `{}` 内。空字典可以仅通过这些花括号 `{}` 来声明。

```python
protein = {}
protein = {'Uniprot_ID':'P22103','Name':'Pneumadin','seq':'AGEPKLDAGV',
'seq_length': '10'}
```

print('基因表达下调')
else:
    print('基因表达上调')
```

输出：
基因表达上调

#### If、Elif 和 Else 语句

有时，我们需要检查多个条件。在这种情况下，我们使用 "elif"（else if）语句。

```
Code:
#if (condition):
##### 如果条件为真，则执行此代码块
#elif (condition):
##### 如果第一个条件为假且此条件为真，则执行此代码块
#else:
##### 如果所有条件都为假，则执行此代码块

control_expression = 2.6
treated_expression = 3.5
if control_expression > treated_expression:
    print('基因表达下调')
elif control_expression < treated_expression:
    print('基因表达上调')
else:
    print('基因表达无变化')
```

输出：
基因表达上调

#### 循环

循环用于重复执行一段代码。Python 有两种主要的循环结构："for" 循环和 "while" 循环。

#### For 循环

"for" 循环用于遍历一个序列（如列表、元组、字典、集合或字符串）或其他可迭代对象。

```
Code:
###### for 循环语法
###### for 变量 in 可迭代对象:
###### 语句

proteins = ['P22103', 'P02729', 'P68871']
for protein in proteins:
    print(protein)
```

输出：
P22103
P02729
P68871

#### While 循环

"while" 循环在给定条件为真时，会重复执行一段代码。

```
Code:
###### while 循环语法
###### while 条件:
###### 语句

count = 0
while count < 5:
    print(count)
    count = count + 1
```

输出：
0
1
2
3
4

### 函数

函数是一段有组织的、可重用的代码，用于执行单一的、相关的操作。函数为你的应用程序提供了更好的模块化和高度的代码重用性。

##### 定义和调用函数

你使用 "def" 关键字来定义一个函数，后面跟着函数名和括号。

```
Code:
###### 定义一个函数
def greet_protein(protein_name):
    print(f"你好, {protein_name}!")

###### 调用函数
greet_protein('Pneumadin')
```

输出：
你好, Pneumadin!

##### 参数和实参

参数是函数定义中括号内列出的变量。实参是在调用函数时传递给函数的值。

```
Code:
def add_sequences(seq1, seq2):
    combined = seq1 + seq2
    return combined

result = add_sequences('AGE', 'PKL')
print(result)
```

输出：
AGEPKL

##### Return 语句

"return" 语句用于退出函数并将一个值返回给调用者。

```
Code:
def calculate_length(sequence):
    length = len(sequence)
    return length

seq_length = calculate_length('AGEPKLDAGV')
print(seq_length)
```

输出：
10

### Python 中的循环

计算机常被用于自动化重复性任务。由于迭代在编程中十分常见，Python 提供了多种选项来简化这一过程。`while` 循环是 Python 中的一种迭代形式。

#### While 循环

`while` 循环的语法如图所示。
Python 中的循环包含一个语句块（回想一下 Python 语句块的定义），该语句块将被重复执行，直到满足停止条件。在 `while` 循环的语法中，我们看到一个被称为停止条件的条件。“while”循环的工作方式是，“while”语句下的语句块将被执行，直到遇到停止条件。
一个简单的“while”循环示例是打印从 0 到 5 的数字，如下所示：

```python
##### Simple while loop
a = 0
while a < 6:
    print(a)
    a = a + 1
```

**输出：**
0
1
2
3
4
5

在上面的代码片段中，我们可以观察到变量“a”被初始化为值 0。其次，我们有一个“while”语句，其停止条件是“a”小于 6。“while”语句下的语句块包含两个语句 - 一个用于打印“a”，另一个将“a”增加 1。当语句块首次执行时，打印“a”的值，并且该值从 0 增加到 1。在重新运行语句块之前，会检查 while 语句的停止条件。由于“a” = 1 仍然小于 6，语句块将继续再次运行。这种重复执行的循环称为循环执行或迭代，当“a”等于 6 时，循环停止，因此循环条件失败。如果我们没有建立停止条件，或者我们设置了一个永远不会为假的条件，那么循环就会变成一个无限循环，并将执行无数次。要停止这种情况，我们必须在 Jupyter Notebook 中重新启动 Python 内核。如果单元格左侧的星号持续很长时间，那么这可能意味着我们可能已经进入了无限循环。让我们看另一个“while”循环的例子，用于查找最长的 DNA 序列：

基础 Python 编程

31

```python
##### While loop
dna_list = ['AGGGC','ATTGGCCTT','AGGTTCC','GGCCTCA','TTTCCGGCTA','CCGCGTA']
##### initiating variable to store longest length
longest = 0
##### variable to store index of List
index=0

total_data=len(dna_list)

while (index < total_data):
    current=len(dna_list[index]) # length of current DNA

    if current > longest: # comparing the length of DNA with stored longest DNA
        longest=current # Storing the length of longest DNA
        longest_dna = dna_list[index] # Storing the longest DNA
    index=index+1

print(longest,longest_dna)
```

```
输出：
10 TTTCCGGCTA
```

在上面的例子中，注释解释了每个语句。如上所述，停止条件是列表中的最后一个索引。列表正向的最后一个索引是 5，列表的长度是 6，因为它包含该数量的元素。因此，停止条件是当最后一个索引增加 1 并等于“total_data”列表的长度时，或者当两者都等于 6 时。

#### For 循环

循环是不确定循环，因为它们运行到特定条件为假。然而，我们通常更喜欢遍历文本中的单词或列表中的项目，或者遍历字典的键和值。在这种情况下，我们需要确定循环，如“for”循环，来完成这些遍历序列数据类型的任务。“for”循环遍历一组项目中的每个项目。“for”循环的语法类似于“while”循环：有一个“for”语句和该语句下的一个代码块。

```python
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin','Dapagliflozin']
for drug in drug_name:
    print(drug)
```

```
输出：
Metformin
Acarbose
Canagliflozin
Dapagliflozin
```

“for”循环遍历列表中的每个项目，并为列表中的所有项目运行语句块。用简单的英语来说，这个 for 循环可以翻译为“为药物列表中的每种药物运行‘for’循环下的代码块”。在“for”语句中，`drug` 是随每次迭代而变化的变量。这个变量可以像其他变量一样拥有任何名称。

```python
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
for temp in drug_name:
    print(temp)
```

```
输出：
Metformin
Acarbose
Canagliflozin
Dapagliflozin
```

检查使用变量名“drug”的输出与使用变量名“temp”的输出是否相同。

#### 中断循环

为了在循环完全执行之前退出循环，使用了 Python 的“break”语句。使用“break”语句，程序立即离开循环，并执行循环块或主体之外的其余语句。

```python
##### Breaking a loop before its end
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
for temp in drug_name:
    print(temp)
    if temp == 'Canagliflozin':
        break
```

```
输出：
Metformin
Acarbose
Canagliflozin
```

当“temp”变量等于“Canagliflozin”时，“if”条件得到满足，“break”语句的执行阻止了“Dapagliflozin”的打印。

### Python 中的 Range

我们可以使用 Python 内置函数 `range()` 来执行一系列语句给定的次数。在我们详细讨论“函数”之前，让我们考虑一下 `range()` 函数在循环中的应用。“range”函数生成一个从 0 到“range”中数字之前的数字的序列。

```python
#### range function
for i in range(5):
    print(i)
```

**输出：**
0
1
2
3
4

`range()` 函数提供了一种方便的方式来重复或迭代某些任务一定次数。

```python
for i in range(3):
    print('I love biology')
```

**输出：**
I love biology
I love biology
I love biology

默认情况下，range 从 0 开始。range 函数也可以从任何数字开始，这是通过在特定数字处定义起始参数来完成的。

```python
for i in range(6,10):
    print(i)
```

**输出：**
6
7
8
9

### 函数

在编程中，执行特定工作的一系列语句可以组合成一个函数。函数很有用，因为它们在执行特定任务时不会重复相同的语句。函数是执行任务并具有名称的语句块，以便我们以后可以识别它们。函数也可以接受参数并返回一些值。让我们在下面定义一个简单的函数：

```python
def BioLove():
    print('I love Biology..!')
BioLove()
```

**输出：**
I love Biology..!

这是一个简单的函数，只是打印一些东西。“def”关键字用于告诉 Python 我们将定义一个函数。在“def”关键字之后，我们用括号为函数提供一个名称；这里给定的名称是“BioLove()”。接下来，我们输入一个冒号，现在我们知道冒号定义了什么——一个缩进语句块。每次调用该函数时，代码块都会运行。函数通过其名称调用——在本例中，就像BioLove()一样。它将运行“def”语句下的代码块。这里它只是打印“I love Biology...!”。

我们可以向函数传递值。这些值被称为函数的参数。参数在函数名的括号内定义和传递。这些参数可以在函数内部像变量一样访问。

```
Code:
#Functions with arguments
#Pass one arguments
def Drug(compound) :
    print(compound,'is a Drug')

Drug('Metformin')
```

Output:
Metformin is a Drug

在定义函数时，我们必须选择参数的名称。参数可以是任何值或任何数据类型。这里，参数“compound”与函数一起定义，该函数打印“compound is a Drug”。之后，我们可以通过任何药物名称调用此函数，它将完成打印工作。同样，函数可以接受任意数量的参数。

```
Code:
#Pass two arguments
def DrugDisease(Drug,Disease) :
    print(Drug,'is used for treatment of',Disease)

DrugDisease('Metformin','type 2 diabetes')
```

Output:
Metformin is used for the treatment of type 2 diabetes

#### 参数类型

与其他语言不同，Python以相当灵活的方式处理函数参数。在定义函数时，可以分配各种类型的参数。参数类型包括：

- **位置参数**
  位置参数是最常见的；我们也在示例中学习过。这里，在定义函数和参数时，为参数保留了位置。之后，当调用函数时，参数值应放置在各自的位置。位置参数的缺点是参数必须按照它们被描述的顺序传递。
- **关键字参数**
  为了避免位置引起的歧义，我们总是可以通过名称来确定参数。因此，在这种情况下，参数的顺序不再重要，因为参数是按名称而不是按位置匹配的。

**Code:**

```
#Keyword Arguments
def DrugDisease(Drug,Disease):
    print(Drug,'is used for treatment of',Disease)
DrugDisease(Drug = 'Metformin',Disease = 'type 2 diabetes')
DrugDisease(Disease = 'type 2 diabetes',Drug = 'Metformin')
```

**Output:**

Metformin is used for the treatment of type 2 diabetes
Metformin is used for the treatment of type 2 diabetes

- **默认参数**
  在定义函数时，我们可以为参数设置默认值。当在没有相关参数的情况下调用函数时，将使用默认值。简而言之，我们可以通过默认参数使某些参数的定义成为可选的。

**Code:**

```
def DrugDisease(Drug,Disease = 'type 2 diabetes'):
    print(Drug,'is used for treatment of',Disease)

DrugDisease('Metformin','PCOS')
DrugDisease('Metformin')
```

**Output:**

Metformin is used for the treatment of PCOS
Metformin is used for the treatment of type 2 diabetes

#### 返回值

函数可以使用“return”关键字返回值。

**Code:**

```
#Return Value

def MeanExpression(expressions):
    total = sum(expressions)
    mean = total/len(expressions)
    return mean

control = [2.6,3.0,2.5]
treated = [4.2,3.8,4.5]
control_mean = MeanExpression(control)
treated_mean = MeanExpression(treated)
if control_mean > treated_mean:
    print('Control gene in upregulated',control_mean-treated_mean)
else:
    print('Treated gene is upregulated',treated_mean-control_mean)
```

**Output:**

Treated gene is upregulated 1.4666666666666672

该函数返回一个由基因表达值（具有三次重复实验）组成的列表的平均表达量。计算了对照和处理条件的平均表达量。接下来，对它们进行比较，以查看处理后的基因是上调还是下调，并确定两者平均值的差异。
一旦执行“return”关键字，函数立即终止并返回值。Python函数也可以返回多个值。有关更多详细信息，请参阅Python文档。

### Python内置函数和模块

Python有许多内置函数。到目前为止，我们已经看到了一些——例如print()、type()、len()和min()等。

```
Code:
print(type(164)) #Returns the object type
print(max([1,2,3,4,5,6])) # Returns the max value
print(min([1,2,3,4,5,6])) # Returns the min value
print(sum([1,2,3,4,5,6])) # Returns the summation value
print(len('Data Science')) # Returns the length
print(len([1,2,3,4,5,6])) # Returns the length
```

```
Output:
<class 'int'>
6
1
21
12
6
```

#### 导入模块

Python模块是一个带.PY扩展名的脚本。Python模块非常容易创建。只需创建一个包含有效Python代码的文件，并为文件分配一个带“.py”扩展名的名称即可。Python中的模块有助于代码的模块化。在构建Python程序时，可以通过使用“import”关键字调用模块来使用它们。使用模块将使我们的程序更加稳定和高效。
Python包和库几乎可以用于任何编程任务——无论是用于Web开发、数据库创建、图像分析、数据科学、统计、机器学习等等。包是模块的集合，而库是函数的集合。Python包索引（PyPI）是一个Python包的仓库，目前PyPI中有超过227,607个包，以使开发人员的生活更轻松。我们可以使用“pip”安装程序安装PyPI中可用的任何包。在Python的Anaconda发行版中，我们可以同时使用“conda”和“pip”安装程序。要安装一个包，我们必须打开终端或命令提示符，然后输入“pip install PackageName”，或者在Anaconda发行版中输入“conda install PackageName”。Python的Anaconda发行版包含各种预装的数据科学应用包。一旦安装了包，我们就可以使用“from”和“import”关键字来使用模块。让我们使用Python内置的“random”模块生成一些随机数，如下所示：

```
Code:
import random
for i in range(10):
    x = random.random()
    print(x)
```

**Output:**
0.5634896957457116
0.9591754239667578
0.16992230877805425
0.7009904830629191
0.2580808526266217
0.8738009335474071
0.20978267149403984
0.4099941803239372
0.1990991894270332
0.43875165546687034

计算机生成的随机数称为伪随机数。伪随机数不一定是随机的，因为它们是通过数学计算创建的。然而，仅通过观察这些数字是不可能将它们区分为偶然的。Python中的random模块用于生成随机性。该模块具有random()函数，默认情况下生成一个介于0.0和1.0之间的随机数。我们可以通过在random.random()函数中传递两个数字作为参数来更改此范围。这个random模块还有各种其他函数。让我们在下面研究一些：

```
Code:
print(random.randint(10, 20))
print(random.randint(10, 20))
drug_name = ['Metformin', 'Acarbose', 'Canagliflozin', 'Dapagliflozin']
print(random.choice(drug_name))
```

**Output:**
16
18
Canagliflozin

random模块中的randint()函数在特定整数范围内生成一个随机整数。choice()函数每次执行时，都会从列表中随机选择一个项目。在本书中，我们将使用各种包，使读者的学习体验更加舒适。

### 类和对象

过程式编程确保程序被分成各种函数。数据保存在一组变量中，函数管理它们。当程序扩展时，我们最终会得到一堆函数。我们经常不得不一遍又一遍地复制和粘贴代码行。一个函数对其他函数的依赖性可能在修改核心函数时破坏我们的代码。面向对象编程也可以解决这个问题。
通过面向对象编程或OOP，一组相关的变量和函数可以组合成一个称为对象的单元。该对象由函数和变量组成。对象中存在的函数称为方法。OOP的两个关键元素是类和对象。类是创建单个对象的模板模型。例如，我们可以有一个mRNA类，因为所有mRNA都具有一些相似的属性和功能。在OOP中，任何具有单个基因和序列的单个mRNA都是mRNA类的实例或对象。在Python中，整数、字符串、列表、字典和其他所有东西都构成了“类”。这正是为什么当我们使用type()函数时，我们得到单词“class”——暗示它所属的类。类中的函数被称为方法，我们在前面的章节中已经见过各种方法。

我们首先需要使用关键字“class”来定义一个类，以便在Python中构建我们自己的自定义对象。考虑创建对象来反映mRNA的详细信息。每个对象都将是一个单独的mRNA对象。首先，我们必须创建一个类。让我们创建一个名为mRNA的类，这是一个空类，如下所示：

```
class Mrna:
    pass
```

这里，关键字“pass”用于表示该类是空的。

#### __init__() 方法

__init__() 是一个特殊的方法，用于初始化对象。每次创建类对象时，此方法都会自动执行。__init__() 方法通常用于对象生成之前所需的操作。

```
class Mrna:
    # 初始化器
    def __init__(self):
        pass
```

当在类描述中指定 __init__() 时，它应该将“self”参数作为其第一个参数或变量。“self”参数指的是对象本身。这是为了检索或设置特定实例的变量。这个变量或参数并不总是必须命名为“self”。我们可以随心所欲地命名它，但这是常见的做法。

类的两个关键元素是属性和方法。属性是对象的特征。对于mRNA，这些将是诸如登录号、序列等。这些属性在定义类时被命名为变量，每个对象都可以在变量中拥有自己的值。属性可以有两种类型：实例属性和类属性。

```
class Mrna:
    # 类属性
    contains = 'Nucleic Acid'

    # 带有实例属性的初始化器
    def __init__(self, gene_name, seq):
        self.gene_name = gene_name
        self.seq = seq
```

类属性对所有对象都是通用的，而实例属性是类的唯一对象。在下一个例子中，我们将定义一个类，然后创建一个对象：

```
##### 定义一个类
class Mrna:
    # 类属性
    contains = 'Nucleic Acid'

    # 带有实例属性的初始化器
    def __init__(self, gene_name, seq):
        self.gene_name = gene_name
        self.seq = seq

##### 创建一个对象
mRNA_1 = Mrna('IGKJ1', 'GUGGACGUUCGGCCAAGGGACCAAGGUGGAAAUCAAAC')
```

输出：
<__main__.Mrna at 0x20ba300ce80>

输出显示对象已从类中创建，并位于某个位置。

#### 实例方法

实例方法是在类内部为其对象定义的函数。这些函数可以将类的属性作为参数。这样的函数可以使用“.”点运算符作为对象的方法或函数在对象上调用。让我们回顾下一个例子：

```
代码：
class Mrna:
    # 类属性
    contains = 'Nucleic Acid'

    # 带有实例属性的初始化器
    def __init__(self, gene_name, seq):
        self.gene_name = gene_name
        self.seq = seq

    # 方法 1
    def Details(self):
        print("Gene Name is", self.gene_name, 'and sequence is', self.seq)

    # 方法 2
    def cDNA(self):
        print('Its cDNA is', self.seq.replace('U', 'T'))

mRNA_1 = Mrna('IGKJ1', 'GUGGACGUUCGGCCAAGGGACCAAGGUGGAAAUCAAAC')
mRNA_1.Details()
mRNA_1.cDNA()
```

输出：
Gene Name is IGKJ1 and sequence is GUGGACGUUCGGCCAAGGGACCAAGGUGGAAAUCAAAC
Its cDNA is GTGGACGTTCGGCCAAGGGACCAAGGTGGAAATCAAAC

这里有两个方法：“Details”，打印对象的详细信息；“cDNA”，确定mRNA序列的cDNA。
现在，我们可以将所有内置的数据类型类方法联系起来，了解它们是如何构建的，以及它们是如何工作的。

### Python中的文件处理

在编写和执行语句和程序时，我们正在利用或访问计算机的主存储器。如第一章所述，我们的计算机由主存储器和辅助存储器组成——当我们关闭系统时，主存储器会消失。辅助存储器，即硬盘驱动器，即使在系统关闭后也能存储数据。文件通常存储在硬盘驱动器上，并有特定的路径来定位它们。生物数据也以特定格式存储在文件中，如PDB、网络、序列文件等。因此，访问和操作文件对生物学家至关重要。大量数据也通过文件存储和共享，因此学习如何在Python中读取文件非常重要。

文件处理的第一步是使用Python内置的“open()”函数打开文件。通过调用open()函数，我们要求操作系统查找文件并确保其存在。

```
代码：
f = open('myfile.txt') # 如果文件在当前目录中
f = open('C:\Python33\Scripts\myfile.txt') # 使用精确路径打开文件
```

当我们只提到文件名时，假定该文件与Python在同一文件夹中。我们也可以指定文件所在的确切路径，如代码第二行所示。

| 字符 | 模式 | 描述 |
| :--- | :--- | :--- |
| 'r' | 读取（默认） | 以只读方式打开文件 |
| 'w' | 写入 | 以只写方式打开文件（覆盖） |
| 'a' | 追加 | 以只写方式打开文件（追加） |
| 'r+' | 读+写 | 以读写方式打开文件 |
| 'x' | 创建 | 创建一个新文件 |
| 't' | 文本（默认） | 从文件读取字符串和向文件写入字符串 |
| 'b' | 二进制 | 从文件读取字节对象和向文件写入字节对象。此模式用于所有不包含文本的文件（例如图像）。 |

#### 指定文件模式

文件操作有八种模式。它们如下：
以下是一些示例：

```
代码：
#以默认模式打开文件
f = open('myfile.txt')

#与以默认模式打开文件相同
f = open('myfile.txt', 'rt')

#打开文件进行读写
f = open('myfile.txt', 'r+')

#打开一个二进制文件进行读取
f = open('myfile.txt', 'rb')
```

在下面的例子中，我们将打开一个名为“myfile.txt”的文件，该文件存在于当前目录或文件夹中，并读取它。文件的内容是：

> 文件的第一行。
文件的第二行。
文件的第三行。

**代码：**

```
f = open('my_file.txt')
print(f.read())
```

**输出：**

```
First line of the file.
Second line of the file.
Third line of the file.
```

在这个例子中，“open()”是一个处理文件操作的类。“open”模式通过文件的名称或位置启动。这个类有一个名为read()的方法，它读取文件的所有内容。Open处理器有一个名为readlines()的方法，用于返回所有行的列表。

**代码：**

```
f = open('my_file.txt')
print(f.readlines())
```

**输出：**

```
['First line of the file.\n', 'Second line of the file.\n', 'Third line of the file.']
```

如输出所示，字符串列表的前两项包含一个换行序列“\n”，这是用于换行符的。我们可以使用字符串的split()方法来摆脱它。
我们可以通过以写入模式打开文件并使用处理器类open()的write()方法来写入文件。

**代码：**

```
f = open('my_new_file.txt', 'w')
f.write('My first line of the file.')

lines = ['New line 1\n', 'New line 2\n', 'New line 3']
f.writelines(lines)
```

新文件将被保存，并可以在当前文件夹或目录中找到。文件的内容将如下：

My first line of the file. New line 1
New line 2
New line 3

一旦我们打开一个文件，我们需要使用“f”对象的close()方法来关闭它。f.close()将关闭文件。

#### 处理CSV文件

CSV文件是一种使用逗号分隔值的分隔文本文件。CSV文件用于存储表格数据。Python的CSV内置库允许从CSV文件读取数据、向CSV文件写入数据以及处理数据。我们使用的CSV文件名为“diabetes.csv”，文件包含：

Pregnancies,Glucose,BloodPressure,SkinThickness,Insulin,BMI,DiabetesPedigreeFunction,
Age,Outcome

6,148,72,35,0,33.6,0.627,50,1
1,85,66,29,0,26.6,0.351,31,0
8,183,64,0,0,23.3,0.672,32,1
1,89,66,23,94,28.1,0.167,21,0
0,137,40,35,168,43.1,2.288,33,1
5,116,74,0,0,25.6,0.201,30,0
3,78,50,32,88,31,0.248,26,1
10,115,0,0,0,35.3,0.134,29,0
2,197,70,45,543,30.5,0.158,53,1
8,125,96,0,0,0,0.232,54,1

让我们使用Python的CSV库来读取CSV文件中的值。

```
import csv

with open('diabetes.csv') as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

输出：

['Pregnancies', 'Glucose', 'BloodPressure', 'SkinThickness', 'Insulin', 'BMI', 'DiabetesPedigreeFunction', 'Age', 'Outcome']
['6', '148', '72', '35', '0', '33.6', '0.627', '50', '1']
['1', '85', '66', '29', '0', '26.6', '0.351', '31', '0']
['8', '183', '64', '0', '0', '23.3', '0.672', '32', '1']
['1', '89', '66', '23', '94', '28.1', '0.167', '21', '0']
['0', '137', '40', '35', '168', '43.1', '2.288', '33', '1']
['5', '116', '74', '0', '0', '25.6', '0.201', '30', '0']
['3', '78', '50', '32', '88', '31', '0.248', '26', '1']
['10', '115', '0', '0', '0', '35.3', '0.134', '29', '0']
['2', '197', '70', '45', '543', '30.5', '0.158', '53', '1']
['8', '125', '96', '0', '0', '0', '0.232', '54', '1']

这里我们使用了"with"语句，这样就不必每次打开文件时都写`f.close()`。一旦程序退出"with"块，文件会自动关闭。这里的`csv.read()`方法返回一个嵌套列表格式的值列表，正如本章嵌套列表部分所讨论的。我们可以使用`csv.write()`方法将一系列项目写入CSV格式。

```python
Code:
with open('my_new_csvfile.csv', 'w') as f:
    writer = csv.writer(f)
    writer.writerow(['8', '183', '64', '0', '0', '23.3', '0.672', '32', '1'])
    writer.writerow(['6', '148', '72', '35', '0', '33.6', '0.627', '50', '1'])
```

当前目录下将创建一个名为"my_new_csvfile.csv"的新文件。CSV库也可用于读写制表符分隔的文件。此外，我们可以使用CSV文件的值创建一个字典。

因此，数据分析所需的Python基础知识到此结束。在下一章中，我们将深入探讨生物数据，并学习使用Biopython，这将有助于创造更有利和便捷的工作条件。

### 练习

1.  什么是布尔值，它们如何与条件语句相关联？
2.  列举一些在Python中为变量命名的最佳实践。
3.  给定一个DNA序列："TGGGACAAGGGGTCACCCGAGTGCTGTCTTCCAATCTACTT"。如果这个DNA序列被一个识别位点为"CCC"的限制性内切酶切割，请使用Python编程找出产生的片段。
4.  给定这个嵌套字典，使用索引获取所有"G2"。
    `{'nodes':['G1', 'G2', 'G3'], edges:[{'id':1, 'source': 'G1', 'end': 'G3'},{'id':2, 'source': 'G3', 'end': 'G2'}]}`
5.  Python字典中哪些数据类型不能用作键？
6.  编写一个函数，从两个列表中检索共同的项目。
7.  创建一个包含序列的DNA类，并添加一个方法来生成其互补字符串。

## 3. Biopython

### 简介

Biopython是由一个国际开发团队用Python编写的用于生物数据分析的库集合。如果不向读者介绍Biopython包，那么Python在生物科学中的应用介绍将是不完整的。Biopython项目于1999年成立，旨在合作开发开源生物信息学工具，并于2000年7月首次发布。此后，它已发展成为一系列庞大的生物信息学模块和脚本，可在biopython.org上轻松访问。Biopython的目的是通过提供生物信息学应用所需的常用模块和脚本，使Python在生物信息学中的使用尽可能简单。它提供了多种文件格式的解析器，包括FASTA、GenBank、SwissProt、PDB等。它还提供对在线资源和生物数据库的访问，并为许多标准工具（如BLAST、Clustal W比对程序、复杂的聚类方法以及其他使生物信息学任务更简单快捷的服务和工具）提供了接口。在本章中，我们将见证使用Biopython解决生物信息学问题的简便性。Biopython的官方指南可在http://biopython.org/DIST/docs/tutorial/Tutorial.pdf获取。

### 安装Biopython

安装Biopython与安装Python中的任何包相同。我们可以在Anaconda命令提示符下使用"conda"或"pip"包安装程序进行安装。一旦包安装完成，我们可以通过打开Jupyter Notebook并运行"Import Bio"来测试它，以从Biopython包导入库和方法。

```python
Code:
import Bio
print(Bio.__version__)
Output:
1.72
```

如果上述代码执行成功且没有任何错误，则表明Biopython已成功安装。`print(Bio.__version__)`语句用于检查Biopython的版本。请注意，`version`前后的`__`是两个连续的下划线`_`。

### Biopython Seq类

在上一章的类和对象部分，我们创建了一个名为"Mrna"的类，它有两个实例方法"Details"和"cDNA"——可以对我们的mRNA对象进行简单操作。同样，Biopython也有一个名为"Seq"的类，它类似于Python中的字符串，但包含对生物序列的各种其他复杂操作。让我们在下面研究几个例子：

```python
Code:
from Bio.Seq import Seq
my_seq = Seq("ATGGCCTTAAA")
print(type(my_seq))
Output:
<class 'Bio.Seq.Seq'>
```

在使用Biopython Seq类时，我们必须使用"from"和"import"关键字从Biopython包中导入该类——如上面代码示例的第一行所示。接下来，我们可以使用字符串作为参数创建一个Seq对象，如上述示例的第二条语句所示。我们可以看到我们的"Bio.Seq"对象已创建。随着Seq对象的创建，Biopython构建了各种实例方法，如下所列，这些方法可用于序列对象，如"complement"、"transcribe"、"translate"等。生物学家可以轻松识别这些术语并推断这些方法的功能。这里需要注意的一个重要事项是，我们必须告知Biopython序列的生物类型，如DNA、RNA或蛋白质。定义序列类型可以帮助Biopython确定哪些方法适用于该序列。序列类型在Biopython Seq对象中存储并称为"字母表"。例如，英语有26个字母；DNA和RNA有4个字母；而蛋白质有20个字母。

```python
Code:
from Bio.Alphabet import generic_dna, generic_protein, generic_rna
my_seq = Seq("ATGGCCTTAAA")
dna = Seq("ATGGCCTTAAA", generic_dna)
rna = Seq("ACCCGUUGU", generic_rna)
protein = Seq("AKKGGGUUULL", generic_protein)
print(my_seq.alphabet)
print(dna.alphabet)
print(rna.alphabet)
print(protein.alphabet)
Output:
Alphabet()
DNAAlphabet()
RNAAlphabet()
ProteinAlphabet()
```

字母表对象至关重要，它使Seq对象远不止是一个字符串。例如，当我们用DNA字母表定义序列ATGGCCTTAAA时，它是一个DNA序列，而不是蛋白质序列。当我们启动一个没有字母表参数的Seq对象时，它会使用一个全局字母表对象启动，这无助于Biopython了解序列的属性。始终建议使用字母表参数启动Seq对象。让我们在下面的例子中研究Seq对象的一些实例方法：

```python
Code:
#### 中心法则示例。
gene = Seq("ATGGCCTTAAAT", generic_dna)
#### 转录
transcript = gene.transcribe()
print(transcript)
print(transcript.alphabet)
#### 翻译
protein = transcript.translate()
print(protein)
print(protein.alphabet)
Output:
AUGGCCUUAAAU
RNAAlphabet()
MALN
ExtendedIUPACProtein()
```

中心法则大致包括将DNA转录为RNA，然后将RNA翻译为蛋白质的原理。一旦我们在启动DNA Seq对象时提供参数`generic_dna`，Biopython本身就可以为mRNA和蛋白质更改字母表对象。我们可以直接使用Seq对象的`.transcribe()`方法将DNA序列转录为RNA序列，并使用`.translate()`方法将RNA序列翻译为蛋白质。Seq对象中的序列或字符串是索引的，就像字符串对象一样，可以使用方括号表示法进行切片。Seq对象还支持像字符串对象一样的"+"和"*"操作。

### 解析序列文件

Bio.Seq对象用于表示生物序列。然而，我们经常需要存储一些与序列一起的信息，如ID、描述和分类学。为此，Biopython包在"Seq"类之上有一个"SeqRecord"类，它具有更复杂的功能，如存储与序列或Seq类相关的各种标识符和注释。

```python
Code:
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import generic_protein
protein_record = SeqRecord(Seq("MRAKWRKKRMRRLKRKRRKMRQRSK",
generic_protein),
id="P62945", name="RL41_HUMAN",
description="60S ribosomal protein L41")
print(protein_record)
Output:
ID: P62945
Name: RL41_HUMAN
Description: 60S ribosomal protein L41
Number of features: 0
Seq('MRAKWRKKRMRRLKRKRRKMRQRSK', ProteinAlphabet())
```

我们可以通过提供各种参数来创建一个"SeqRecord"对象，如上所示，尽管它的设计目的是从存储或获取的FASTA、Genbank、SwissProt和各种其他文件格式的文件中获取有关生物序列的所有信息。我们已经知道如何使用Python处理器读写存储在硬盘上的文件。在BioPython中，我们有一个"SeqIO"模块，可以读写各种格式的序列文件，让我们的编程体验更加顺畅。例如，FASTA格式是核酸或蛋白质序列的文本表示形式，其中第一行以“>”符号开头，后续行包含以单字母表示的核酸或氨基酸序列。每行可包含80到120个字符，但通常建议将每行字符数限制在80个以下。以下是一个FASTA格式文件的示例。

```
>sp|Q9SE35|20-107
QSIADLAANLSTEDSKSAQLISADSSDDASDSSVESVDAASSDVSGSSVESVDVSGSSL
ESVDVSGSSLESVDDSSEDEEEELRIL
```

让我们在不使用Biopython解析器的情况下，将上述蛋白质FASTA文件导入到SeqRecord对象中。

**代码：**

```
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import generic_protein
sequence = ''
with open('sample.fasta', 'r') as f:
    lines = f.readlines() # read the lines of the file
    for line in lines:
        if line.startswith('>'):
            description = line.rstrip() # to get rid of the newline character
        else:
            sequence = sequence + line.rstrip()
protein_record = SeqRecord(Seq(sequence, generic_protein),
                           id=description, name=description,
                           description=description)
print(protein_record)
```

**输出：**

```
ID: >sp|Q9SE35|20-107
Name: >sp|Q9SE35|20-107
Description: >sp|Q9SE35|20-107
Number of features: 0
Seq('QSIADLAANLSTEDSKSAQLISADSSDDASDSSVESVDAASSDVSGSSVESVD...RIL',
ProteinAlphabet())
```

我们使用Python内置的文件对象和处理器读取文件的行。接下来，我们遍历每一行，并将以“>”符号开头的行插入到description变量中。后续行则添加到一个名为sequence的空字符串变量中。“rstrip()”方法用于去除行尾通常出现的换行符“\n”。

这段代码看起来很简单，尽管我们不得不编写一些语句。一旦我们处理单个FASTA文件中的多个序列，同样的问题就会变得稍微复杂一些。当我们尝试解析GenBank格式的文件时，问题会变得更加复杂。图3.1下方展示了一个GenBank格式文件的示例：

```
LOCUS       X03109                1822 bp    DNA     linear   PRI 14-NOV-2006
DEFINITION  Chimpanzee fetal G-gamma-globin gene.
ACCESSION   X03109
VERSION     X03109.1
KEYWORDS    direct repeat; G-gamma-globin; gamma-globin; tandem repeat.
SOURCE      Pan troglodytes (chimpanzee)
  ORGANISM  Pan troglodytes
            Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi;
            Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini;
            Catarrhini; Hominidae; Pan.
REFERENCE   1  (bases 1 to 1822)
  AUTHORS   Slightom,J.L., Chang,L.Y., Koop,B.F. and Goodman,M.
  TITLE     Chimpanzee fetal G gamma and A gamma globin gene nucleotide
            sequences provide further evidence of gene conversions in hominine
            evolution
  JOURNAL   Mol. Biol. Evol. 2 (5), 370-389 (1985)
  PUBMED    3870867
REFERENCE   2  (bases 1 to 1822)
  AUTHORS   Slightom,J.L.
  TITLE     Direct Submission
  JOURNAL   Submitted (07-JUL-1986)
FEATURES             Location/Qualifiers
     source          1..1822
                     /organism="Pan troglodytes"
                     /mol_type="genomic DNA"
                     /db_xref="taxon:9598"
     regulatory      24..28
                     /regulatory_class="TATA_box"
     mRNA            join(55..199,322..544,1438..1652)
                     /product="G-gamma-globin"
ORIGIN
        1 ccggcggctg gctagggatg aagaataaaa ggaagcaccc tccagcagtt ccacacactc
       61 gcttctggaa cgtctgaggt tatcaataag ctcctagtcc agacgccatg ggtcatttca
      121 cagaggagga caaggctact atcacaagcc tgtggggcaa ggtgaatgtg gaagatgctg
      181 gaggagaaac cctgggaagg taggctctgg tgaccaggac aagggaggga aggaaggacc
      241 ctgtgcctgg caaagtccaa ggtcacttct caggatctgt ggcaccttct gactgtcaaa
      301 ctgttcttgt caatcttaca ggctcctggt tgtctaccca tggacccaga ggttctttga
      361 cagctttggc aacctgtcct ctgcctctgc catcatgggc aaccccaagg tcaaggcaca
      421 tggcaagaag gtgctgactt ccttgggaga tgccataaag cacctggatg atctcaaggg
                     /number=2
```

图3.1 GenBank格式文件示例。

我们可以看到，GenBank格式文件中包含大量的描述和特征信息。这时，Biopython就来拯救我们脱离这些复杂性了。Biopython的“SeqIO”模块在处理这些复杂文件格式方面对我们帮助很大。让我们学习如何使用“SeqIO”模块来解析我们的FASTA文件：

**代码：**

```
from Bio import SeqIO
records = SeqIO.parse("sample.fasta", "fasta")
for record in records:
    print(record)
```

**输出：**

```
ID: sp|Q9SE35|20-107
Name: sp|Q9SE35|20-107
Description: sp|Q9SE35|20-107
Number of features: 0 Seq('QSIADLAAANLSTEDSKSAQLISADSSDDASDSSVESVDAASSDV-SGSSVESVD...RIL', SingleLetterAlphabet())
```

我们可以确定输出与之前的输出相同，但语句更少。虽然从头编写程序有助于学习和理解代码与概念，但我们也可以使用包和方法使程序更稳定、更高效。Python之所以流行，主要是因为有现成的模块可用于实现各种现代技术。“SeqIO”模型中的“parse”方法接受文件名或路径以及文件格式作为参数，并返回一个SeqRecods迭代器。可以通过“for”循环访问此迭代器中的项目。在上面的例子中，我们只有一个序列，但我们可以将相同的方法用于包含多个序列的FASTA文件。下面展示了一个文件名为“multi_sequence.fasta”的此类示例。

```
>sp|Q3ZM63|ETDA_HUMAN
MDKEVPKGSPREPALNIKKSDKSFKRKPTENVLIF
LINRQLGRHRSDIDLSRWVWMLS
>sp|P53803|RPAB4_HUMAN
MDTQKD VQPPKQQPMIYICGECHTENEIKSRDPIRC
RECGYRIMYKKRTKRLVVFDA R
>sp|Q538Z0|LUZP6_HUMAN
MKSVISYALYQVQTGSLPVYSSVLTKSPLQLQTVIY
RLIVQIQHLNIPSSSSTHSSPF
>sp|Q9BZ97|TTY13_HUMAN
MKTQDDGVLLPPYDVNQLLGWDLNLSLFLGLCLMLLL
AGSCLPSPGITGLSHGSNREDR
>sp|P58511|SI11A_HUMAN Small
MNWKVLEHVPLLLYILAAKTLILCLTFAGVKMYQRK
RLEAKQQKLEAERKKQSEKKDN
```

**代码：**

```
from Bio import SeqIO
record_list = []
for record in SeqIO.parse("multi_sequence.fasta", "fasta"):
    print(record.id)
    record_list.append(record)
```

**输出：**

```
sp|Q3ZM63|ETDA_HUMAN
sp|P53803|RPAB4_HUMAN
sp|Q538Z0|LUZP6_HUMAN
sp|Q9BZ97|TTY13_HUMAN
sp|P58511|SI11A_HUMAN
```

我们可以通过将SeqIO.parse迭代器中的项目追加到一个空列表来创建SeqRecords列表。我们也可以通过将此迭代器作为参数输入到“list ()”函数中来获取SeqRecods列表。SeqIO可以处理各种生物序列文件格式，如FASTA、GenBank、EMBL和SwissProt，它还可以读取各种NGS平台（如Solexa和Illumina FASTQ文件）的输出文件。让我们读取一个包含大量描述、注释和/或特征的GenBank格式文件。下面代码中使用的GenBank文件作为本章的练习材料提供，文件名为“sequence.gb”，或者可以从NCBI下载：https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?tool=portal&save=file&log$=seqview&db=nuccore&report=gbwithparts&id=38219&withparts=on&showgi=1

**代码：**

```
from Bio import SeqIO
records = SeqIO.parse("sequence.gb", "genbank")
for record in records:
    print(record)
```

**输出：**

```
ID: X03109.1
Name: X03109
Description: Chimpanzee fetal G-gamma-globin gene
Number of features: 13
/molecule_type=DNA
/topology=linear
/data_file_division=PRI
/date=14-NOV-2006
/accessions=['X03109']
/sequence_version=1
/gi=38219
/keywords=['direct repeat', 'G-gamma-globin', 'gamma-globin', 'tandem repeat']
/source=Pan troglodytes (chimpanzee)
/organism=Pan troglodytes
/taxonomy=['Eukaryota', 'Metazoa', 'Chordata', 'Craniata', 'Vertebrata', 'Euteleostomi', 'Mammalia', 'Eutheria', 'Euarchontoglires', 'Primates', 'Haplorrhini', 'Catarrhini', 'Hominidae', 'Pan']
/references=[Reference(title='Chimpanzee fetal G gamma and A gamma globin gene nucleotide sequences provide further evidence of gene conversions in hominine evolution', ...), Reference(title='Direct Submission', ...)] Seq('CCGGCGGCTGGCTAGGGATGAAGAATAAAAGGAAGCACCC TCCAGCAGTTCCAC...AAT', IUPACAmbiguousDNA())
```

如前所述，GenBank文件格式包含大量的特征——连同ID、名称、描述和“seq”对象。“SeqIO.parse”方法接受小写的文件格式作为参数以及文件名。关于各种格式及其参数名称的详细信息可以在Biopython的文档中找到，建议读者查阅。

### 写入文件

在将SeqRecords以各种格式写入序列文件的过程中，Biopython提供了“SeqIO.write()”方法。此方法通常接受三个参数：第一个是SeqRecord或SeqRecords列表；其次是输出文件名；最后是我们为输出文件选择的格式。

#### 代码：

```python
from Bio import SeqIO
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import generic_protein
protein = SeqRecord(Seq("MRAKWRKKRMRRRLKRKRRKMRQRSK",
generic_protein),
id="P62945", name="RL41_HUMAN",
description="60S ribosomal protein L41")
SeqIO.write(protein, "example.fasta", "fasta")
with open('example.fasta') as f:
    print(f.read())
```

### 输出：

```
>P62945 60S ribosomal protein L41
MRAKWRKKRMRRRLKRKRRKMRQRSK
```

输出是一个名为“example.fasta”的FASTA文件。通过这种方式，我们可以从单个SeqRecord对象写入包含FASTA文件的单个序列。要写入包含多个序列的FASTA文件，我们需要一个SeqRecord列表。

#### 代码：

```python
from Bio import SeqIO
from Bio.Seq import Seq
from Bio.SeqRecord import SeqRecord
from Bio.Alphabet import generic_protein
record_list = []
protein_record_1 = SeqRecord(Seq("MRAKWRKKRMRRRLKRKRRKMRQRSK",
generic_protein),
id="P62945", name="RL41_HUMAN",
description="60S ribosomal protein L41")
protein_record_2 = SeqRecord(Seq("MGINTRELFLNFTIVLITVILMWLLVRSYQY",
generic_protein),
id="O00631", name="SARCO_HUMAN",
description="Sarcolipin")
record_list = [protein_record_1,protein_record_2]
SeqIO.write(record_list, "example_2.fasta", "fasta")
with open('example_2.fasta') as f:
    print(f.read())
```

### 输出：

```
>P62945 60S ribosomal protein L41
MRAKWRKKRMRRRLKRKRRKMRQRSK
>O00631 Sarcolipin
MGINTRELFLNFTIVLITVILMWLLVRSYQY
```

同样，我们可以将SeqRecords写入各种格式，这些格式可以在Biopython文档中找到。

### 双序列比对

双序列比对方法涉及比对两条DNA、RNA或蛋白质序列，以找出它们之间的相似区域。双序列比对用于识别相似的特征、结构或进化关系。在大多数情况下，研究人员比对两条蛋白质序列以确定关联性，例如同源性。有多种方法可以比对两条序列并推断其特征，例如：

- 1. 点矩阵法是一个过程，其中可以使用二维矩阵比对两条序列，并在x轴和y轴之间的相同点上绘制点。因此，我们可以可视化这些点并推断结果。由于在全基因组序列的情况下可能存在各种随机匹配，因此点矩阵比对法仅适用于高度相似且较短的序列。
- 2. 另一种双序列比对方法是动态规划方法。序列比对的动态规划方法的基础是评分方法——其中分数表示两条序列之间的相似度度量。这种比对算法生成一个数字矩阵，表示序列之间所有可能的比对。然后，该分数用作两条序列之间比较的度量。在确定分数是匹配、不匹配还是存在空位罚分时，需要考虑三个基本因素。动态规划比对方法是序列比对最准确的方法。然而，它的缺点是速度极慢，并且对于大型序列计算密集。比对有两种类型：
    - a. 全局比对方法考虑两条序列的整个长度，并尝试匹配它们以在整个序列中获得最佳比对。它通过在两条序列中插入空格或空位来获得。Needleman-Wunsch算法是使用动态规划产生全局比对的算法之一。它是动态规划在生物序列比对中的首次也是最佳应用。
    - b. 局部比对方法与全局比对相反，提供两条序列之间最相似的子序列。Smith-Waterman算法是应用动态规划的局部比对算法的一种实现。该算法与Needleman-Wunsch相似，但评分机制略有不同。

在本节中，我们将观察使用Biopython进行动态双序列比对算法的应用。

Biopython中有一个名为“Bio.Align”的内置模块用于序列比对。这个“Bio.Align”有一个“PairwiseAligner”类，用于使用动态规划执行双序列比对。让我们在Biopython中完成一个简单的核苷酸比对：

```python
from Bio import Align
aligner = Align.PairwiseAligner()
seq1 = 'TACGCCCCGC'
seq2 = 'TAGCCCATGC'
results = aligner.align(seq1, seq2)
for result in results:
    print(result)
score = aligner.score(seq1, seq2)
print(score)
```

输出：

```
TACGCCC--GC
||-||||--||
TA-GCCCATGC
8.0
```

默认情况下，PairwiseAligner执行全局比对。在上面的代码片段中，我们创建了一个“Align.PairwiseAligner()”对象作为“aligner”。该对象具有各种默认参数——如匹配、不匹配和空位罚分——我们还可以将模式从全局更改为局部比对。以下是查看该对象参数及其默认值的一种方法：

代码：

```python
from Bio import Align
aligner = Align.PairwiseAligner()
print(aligner)
print('-------------------')
print(aligner.algorithm)
```

输出：

```
Pairwise sequence aligner with parameters
match_score: 1.000000
mismatch_score: 0.000000
.
.
.
.
query_right_extend_gap_score: 0.000000
mode: global
-------------------
Needleman-Wunsch
```

我们可以自定义匹配、不匹配和各种空位罚分的分数。下面是一个示例：

代码：

```python
from Bio import Align
aligner = Align.PairwiseAligner()
seq1 = 'TACGCCCGC'
seq2 = 'TAGCCCATGC'
aligner.match_score = 1.0
aligner.mismatch_score = -2.0
aligner.gap_score = -2.5
alignments = aligner.align(seq1, seq2)
for alignment in alignments:
    print(alignment)
score = aligner.score(seq1, seq2)
print(score)
```

输出：

```
TACGCCC--GC
||-||||--||
TA-GCCCATGC
0.5
```

在上面的例子中，我们更改了匹配、不匹配和空位分数——因此，导致总分发生变化，之前是8.0。现在，它是0.5。增加“不匹配分数”和“空位分数”将使比对更加严格。进行局部比对时，我们需要将“mode”参数更改为“local”。

代码：

```python
from Bio import Align
aligner = Align.PairwiseAligner()
aligner.mode = 'local'
seq1 = 'TACGCCCGC'
seq2 = 'TAGCCCATGC'
alignments = aligner.align(seq1, seq2)
for alignment in alignments:
    print(alignment)
score = aligner.score(seq1, seq2)
print(score)
```

输出：

```
TACGCCC--GC
||-||||--||
TA-GCCCATGC
8.0
```

让我们对各种评分参数设置一些严格性，以研究比对和分数的差异。

代码：

```python
from Bio import Align
aligner = Align.PairwiseAligner()
aligner.mode = 'local'
seq1 = 'TACGCCCGC'
seq2 = 'TAGCCCATGC'
aligner.match_score = 1.0
aligner.mismatch_score = -2.0
aligner.gap_score = -2.5
alignments = aligner.align(seq1, seq2)
for alignment in alignments:
    print(alignment)
score = aligner.score(seq1, seq2)
print(score)
```

输出：

```
TACGCCCGC
|||||
TAGCCCATGC
4.0
```

在分数中设置一些严格性后，我们可以注意到子序列中的局部比对。上面给出的例子是核苷酸序列的比对。我们也将考虑蛋白质序列的比对；然而，在这样做之前，我们将讨论替换矩阵。替换矩阵是两个氨基酸或核苷酸之间相似性的矩阵。在蛋白质序列比对的情况下，如果我们在特定位置/位置发现相同的氨基酸，那么我们将直接放置相同性分数。另一方面，在不匹配的情况下，我们需要确定氨基酸的相似性，以便进行适当的生物学解释。这是因为氨基酸具有物理、化学和几何特性，不匹配可以分为“相似”和“不相似”。例如，如果一个疏水氨基酸替换另一个疏水氨基酸，那么这种变化可能是可容忍的，这种替换被称为保守替换。在其他条件下，如果疏水氨基酸被亲水氨基酸替换，并且这种变化无法维持，那么这种替换被认为是激进的。其他评分矩阵可以通过计算不同物种中同源蛋白质的氨基酸替换频率来开发。进化已被证明倾向于某些类型的氨基酸替换而非其他类型。因此，这些替换可以获得更高的分数。Biopython有大约25个替换矩阵，可以从“Bio.Align import substitution_matrices”中检索。

最常见的替换矩阵之一是“BLOSUM62”。让我们使用Biopython加载替换矩阵“BLOSUM62”（图3.2）。

代码：

```python
from Bio.Align import substitution_matrices
matrix = substitution_matrices.load("BLOSUM62")
print(matrix)
```

![BLOSUM62氨基酸替换矩阵。](img/4e70e3dd368f8cba26a870b933696bfa_68_0.png)

图3.2 BLOSUM62氨基酸替换矩阵。

一旦我们加载了矩阵，就可以将其赋值给“Align.PairwiseAligner()”对象。以下是氨基酸序列全局比对的示例：

**代码：**

```
from Bio import Align
aligner = Align.PairwiseAligner()
matrix = Align.substitution_matrices.load("BLOSUM62")
aligner.substitution_matrix = matrix
aligner.match_score = 1.0
aligner.mismatch_score = -2.0
aligner.gap_score = -2.5
protein_1 = 'MERSTQELFINFTVVLITVLLMWLLVRSYQY'
protein_2 = 'MGINTRELFLNFTIVLITVILMWLLVRSYQY'
score = aligner.score(protein_1, protein_2)
alignments = aligner.align(protein_1, protein_2)
print(score)
for alignment in alignments:
    print(alignment)
```

**输出：**

```
10.0
MERSTQELFINFTVVLITVLLMWLLVRSYQY
|...|.|.|||..||||.|||||||||||||||
MGINTRELFLNFTIVLITVILMWLLVRSYQY
```

在上面的示例中，“|”代表匹配，“.”代表相似的氨基酸。我们也可以通过调整“aligner”对象的参数来进行局部比对。通过改变参数和矩阵来确定所生成比对的生物学相关性，这是一个良好且值得推荐的练习。

### 使用 Biopython 进行 BLAST

基本局部比对搜索工具（BLAST）是生物研究领域最常用的序列分析工具之一。顾名思义，它是一种序列搜索算法，可以从大型序列数据库中定位与查询序列相似的序列。想象这样一个场景：一个新基因已被测序。仅查看序列本身对我们了解该基因帮助不大。第一步是为感兴趣的基因分配一个假定的功能。实现这一目标的一种方法是寻找与我们的基因具有较高序列相似性的基因，从而预测并推导出关于新基因的一些信息。由于动态规划在对查询序列与数据库中的每个序列进行两两序列比对时，会耗费大量时间和计算资源，因此人们提出了一些“启发式”方法。这些方法在大规模数据库搜索中尤其有用，因为其中很大一部分序列可能与查询序列只有极小的匹配度。其中最受欢迎的“启发式”方法之一是 BLAST，由 David J. Lipman 及其同事于 1990 年开发。BLAST 的算法涉及将查询序列分割成称为 k-mer 的小子序列，其中 k 代表 mer 的数量或子序列的长度，对于查询蛋白质序列，k 的值通常在 3 到 10 之间。然后将这些小的 k-mer 与数据库中的序列进行比对，并生成命中结果。这些命中结果会根据查询序列与数据库中相应序列之间的相似性，通过延长这些子序列来进一步精炼。有一些网站可以使用 BLAST 进行查询，例如 NCBI BLAST (https://blast.ncbi.nlm.nih.gov/Blast.cgi)。在这里，我们将使用 Biopython 的“Blast”模块访问 NCBI BLAST 的网页版本。BLAST 可以作为独立软件安装在我们的计算机上，并且在“Bio.Blast”包中提供了一个封装器。然而，由于 BLAST 软件包以及 NCBI 的序列数据库都需要下载并占用计算机大量空间，因此我们将使用 Biopython 的“NCBIWWW”模块通过网络访问 BLAST。让我们在下面进行练习：

**代码：**

```
from Bio.Alphabet import generic_dna
from Bio.Blast import NCBIWWW
from Bio.Seq import Seq
sequence = Seq("ATTTTCTTGCTCTTGAGCTCTGGCACTTCTCTGCTGCTGTC", generic_dna)
result_handle = NCBIWWW.qblast("blastn", "nt", sequence)
```

要应用在线版本的 BLAST，我们使用 Bio.Blast.NCBIWWW 模块中的 qblast() 函数。qblast() 接受三个必需参数：

1.  第一个参数是 blast 的类型，如下表所示：

**表 3.1**

NCBIWWW.qblast() 中可用的 BLAST 类型。

| 选项 | 查询类型 | 数据库类型 | 比较 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| blastn | 核苷酸 | 核苷酸 | 核苷酸-核苷酸 | |
| blastp | 蛋白质 | 蛋白质 | 蛋白质-蛋白质 | |
| tblastn | 蛋白质 | 核苷酸 | 蛋白质-蛋白质 | 数据库被翻译成蛋白质 |
| blastx | 核苷酸 | 蛋白质 | 蛋白质-蛋白质 | 查询序列被翻译成蛋白质 |

2.  第二个参数是我们希望搜索查询序列的数据库。在上面的代码示例中，我们使用了“nt”，这是 NCBI 的标准核苷酸数据库。其他 NCBI 序列数据库可以在补充文件中找到。

3.  第三个参数是作为“Bio.Seq”对象的序列类型。

BLAST 的典型搜索结果和比对如图 3.3 所示。

这些结果可以下载为各种格式，如上图所示。“qblast()”默认下载“XML”格式。我们可以使用可选参数来获取其他格式。“result_handle”变量是查询 BLAST 后获得的输出格式。

**代码：**

```
from Bio.Blast import NCBIXML
blast_records = NCBIXML.parse(result_handle)
for b in blast_records:
    for alignment in b.alignments[:2]:
        for hsp in alignment.hsps:
            print('*****Alignment*****')
            print('sequence:', alignment.title)
            print('length:', alignment.length)
            print('e value:', hsp.expect)
            print(hsp.query[0:75] + '...')
            print(hsp.match[0:75] + '...')
            print(hsp.sbjct[0:75] + '...')
```

![](img/4e70e3dd368f8cba26a870b933696bfa_71_0.png)

图 3.3 代码示例中给定查询序列的搜索结果。

**输出：**

```
*****Alignment*****
sequence: gi|31790676|dbj|AP002353.4| Homo sapiens genomic DNA, chromosome 11 clone:CTD-2651C21, complete sequence
length: 202607
e value: 5.15868e-11
ATTTTCTTGCTCTTGAGCTCTGGCACTTCTCTGCTGCTGTC...
|||||||||||||||||||||||||||||||||||||||||||||...
ATTTTCTTGCTCTTGAGCTCTGGCACTTCTCTGCTGCTGTC...
*****Alignment*****
sequence: gi|694946907|ref|XR_673052.1| PREDICTED: Pan troglodytes sarcolipin (SLN), transcript variant X2, misc_RNA
length: 904
e value: 2.67226e-08
CTTGCTCTTGAGCTCTGGCACTTCTCTGCTGCTGTC...
|||||||||||||||||||||||||||||||||||||||||||||...
CTTGCTCTTGAGCTCTGGCACTTCTCTGCTGCTGTC...
```

正如我们之前讨论的，“result_handle”变量将包含 BLAST 的 XML 格式结果。“Bio.Blast”有一个名为 NCBIXML 的模块，它解析 XML 格式的结果并返回显示比对的结果。

以编程方式访问 NCBI BLAST 将使我们能够使用“for”循环进行大量搜索。

### 多序列比对

多序列比对（MSA），顾名思义，涉及两个以上序列的比对。多序列比对在生物信息学序列分析中非常流行，并有许多应用。执行 MSA 的两种知名软件类型是 ClustalW 和 MUSCLE。这是两种独立的软件类型，意味着可以从各自的网站下载并安装到我们的系统中。安装这两种软件后，可以使用命令行来指导它们。命令行是 Linux 或 Mac OS 的终端，以及 Windows 操作系统的命令提示符，也被称为我们可以通过语句与软件通信的黑色窗口。Python 可以访问这些语句和命令行，使用它们的模块被称为封装器。Biopython 没有用于执行 MSA 的内置模块，但它为前面提到的软件类型 ClustalW 和 MUSCLE 提供了命令行封装器。

此外，Biopython 中有一个用于读取比对文件的模块，这些文件是上述软件类型的输出。作为说明，我们将使用 Clustal Omega (https://www.ebi.ac.uk/Tools/msa/clustalo/)，一个用于执行 MSA 的在线界面，下载结果，然后使用 Biopython 处理其输出。在我们进行 MSA 之前，我们首先需要一些序列来执行 MSA。序列如下所示，也作为补充文件保存为“multiple_alignment.fasta”（图 3.4，图 3.5）。

```
>Seq0
AACCGTCAGAAGAGAGCTTTATGCAC
>Seq1
ATCCGTCAGGATAGAGTTTTATTCTC
>Seq2
AACCGTCCGAATCGAGCATTATTCTC
>Seq3
AACCGTCCGAATAGCCCTTTATTCTC
>Seq4
ATCGGTACGAATAGAGCTTTATTCTC
>Seq5
AACCGTCGGAAAAGAGCTTTAGTCTC.
```

打开 https://www.ebi.ac.uk/Tools/msa/clustalo/。
图 3.4 是 Clustal Omega 的查询页面，我们可以在其中粘贴序列以执行 MSA。我们也可以将序列作为 FASTA 文件上传，选择序列类型和输出参数，然后点击“提交”（图 3.5）。

提交查询后，我们将获得一个结果页面，如图 3.6 所示。我们可以使用图 3.6 中突出显示的选项下载此比对文件，并将其保存为“aln_file.clustal”到 Jupyter Notebook 目录中以进行进一步分析。Biopython 有一个名为“AlignIO”的模块，可以解析下载的“.clustal”格式的比对文件。鼓励读者在任何文本编辑器中打开该文件以查看文件格式。下面进一步说明了解析比对文件的示例（图 3.7）：

**代码：**

```
#打开比对文件
from Bio import AlignIO
with open("aln_file.clustal", "r") as aln:
    #使用 AlignIO 以 'clustal' 格式读取比对文件
    alignment = AlignIO.read(aln, "clustal")
    print(alignment)
alignment
```

### Biopython

`SingleLetterAlphabet()` 对齐，包含 6 行和 26 列
ATCCGTCAGGATAGAGTTTTATTCTC Seq1
ATCGGTACGAATAGAGCTTTATTCTC Seq4
AACCGTCAGAAGAGAGCTTTATGCAC Seq0
AACCGTCCGAATAGCCCTTTATTCTC Seq3
AACCGTCCGAATCGAGCATTATTCTC Seq2
AACCGTCGGAAAAGAGCTTTAGTCTC Seq5

输出结果将序列数量描述为行数，将序列长度描述为列数。"Bio.AlignIO" 可以解析多种对齐格式；所有支持格式的列表可在 https://biopython.org/wiki/AlignIO 查看。至此，我们已能成功执行双序列比对。接下来，我们将学习多序列比对，并了解如何绘制系统发育树。

### 多序列比对

Clustal Omega 是一个新的多序列比对程序，它使用种子引导树和 HMM 轮廓-轮廓技术来生成**三个或更多序列**之间的比对。对于两个序列的比对，请改用我们的双序列比对工具。

**重要提示：** 此工具最多可比对 4000 个序列，或最大文件大小为 4 MB。

### 系统发育树的构建

系统发育树的构建是多序列比对的广泛应用之一。有多种构建系统发育树的方法。其中最受欢迎的方法之一是基于距离的方法，它依赖于被分类序列之间的“遗传距离”度量。遗传距离较小的序列更可能具有进化上的相似性，因此在系统发育树中会放置得更近。因此，首先我们需要计算比对文件中所有序列对之间的距离——从而创建一个距离矩阵。

代码：

```python
from Bio.Phylo.TreeConstruction import DistanceCalculator
#calculate the distance matrix
calculator = DistanceCalculator('identity')
#adds distance matrix to the calculator object and returns it
dm = calculator.get_distance(alignment)
print(dm)
```

输出：

```
Seq1 0
Seq4 0.192 0
Seq0 0.230 0.269 0
Seq3 0.230 0.192 0.230 0
Seq2 0.230 0.192 0.230 0.153 0
Seq5 0.230 0.230 0.192 0.192 0.192 0
Seq1 Seq4 Seq0 Seq3 Seq2 Seq5
```

在输出中，我们可以确定以矩阵形式呈现的成对距离，该距离是使用上一个解析比对文件示例中的“alignment”变量计算得出的。Biopython 有一个名为“Phylo”的模块，用于处理系统发育树的构建和绘制操作。“DistanceCalculator”对象以替换矩阵作为参数进行初始化。恒等矩阵是一个简单的矩阵，其中匹配得分为“1”，不匹配得分为“0”。工作簿中的输出与此处的输出会有轻微差异，因为我们已将距离四舍五入到三位小数以适应分配的空间。一旦我们有了距离，就可以继续构建系统发育树，如下所示：

代码：

```python
from Bio.Phylo.TreeConstruction import DistanceTreeConstructor
#initialize a DistanceTreeConstructor object based on our distance calculator object
constructor = DistanceTreeConstructor(calculator)
#build the tree
tree = constructor.build_tree(alignment)
print(tree)
```

输出：

```
Tree(rooted=False)
Clade(branch_length=0, name='Inner4')
Clade(branch_length=0.014423076923076886, name='Inner3')
Clade(branch_length=0.024038461538461536, name='Inner1')
Clade(branch_length=0.10096153846153844, name='Seq1')
Clade(branch_length=0.09134615384615385, name='Seq4')
Clade(branch_length=0.024038461538461536, name='Inner2')
Clade(branch_length=0.0801282051282051, name='Seq5')
Clade(branch_length=0.1121794871794872, name='Seq0')
Clade(branch_length=0.07692307692307694, name='Seq3')
Clade(branch_length=0.07692307692307693, name='Seq2')
```

Biopython 的“Phylo.TreeConstruction”有一个名为“DistanceTreeConstructor”的模块。它将“DistanceCalculator”对象识别为参数，该对象包含用于计算距离的替换矩阵。接下来，我们可以将比对变量传递给树构建器以构建系统发育树。输出可能需要一些努力才能理解，其中每一行代表一个节点，制表符表示分支长度。为了简化，我们也可以绘制/画出这棵树（图 3.7）：

代码：

```python
from Bio import Phylo
import pylab
#draw the tree
Phylo.draw(tree)
```

输出：

绘制系统发育树时，我们需要“pylab”模块。它默认随 Anaconda 提供，或者可以使用“pip”或“conda”安装程序安装。上述输出很容易解释共同祖先、物种分化点等。现在，根据上图，之前的示例输出也能理解了。

### 处理 PDB 文件

蛋白质数据库（PDB）是一个三维蛋白质结构的存储库。所有生物学家都知道，氨基酸链的三维折叠决定了其功能。三维结构可以通过 X 射线晶体学、核磁共振（NMR）和电子显微镜进行实验测定。其中，X 射线晶体学是使用最广泛的。它如此普遍，以至于 PDB 数据库中超过 80% 的结构都是通过 X 射线晶体学测定的。三维结构的实验鉴定本质上是推断三维空间中每个原子的坐标（即 x、y 和 z 坐标）。这些坐标以及一些注释存储在一种称为“.pdb”格式的特定文件格式中。PDB 格式的结构如下所示。每一行代表原子的坐标，分为几列：

```
HEADER OXYGEN TRANSPORT 22-MAR-79 1MBS
TITLE X-RAY CRYSTALLOGRAPHIC STUDIES OF SEAL MYOGLOBIN. THE
TITLE 2 MOLECULE AT 2.5 ANGSTROMS RESOLUTION
COMPND MOL_ID: 1;
COMPND 2 MOLECULE: MYOGLOBIN;
...
EXPDTA X-RAY DIFFRACTION
AUTHOR H.SCOULOUDI
...
REMARK 350 BIOMOLECULE: 1
REMARK 350 AUTHOR DETERMINED BIOLOGICAL UNIT: MONOMERIC
REMARK 350 APPLY THE FOLLOWING TO CHAINS: A
REMARK 350 BIOMT1 1 1.000000 0.000000 0.000000 0.00000
REMARK 350 BIOMT2 1 0.000000 1.000000 0.000000 0.00000
REMARK 350 BIOMT3 1 0.000000 0.000000 1.000000 0.00000
...
SEQRES 1 A 153 GLY LEU SER ASP GLY GLU TRP HIS LEU VAL LEU ASN VAL
SEQRES 2 A 153 TRP GLY LYS VAL GLU THR ASP LEU ALA GLY HIS GLY GLN
SEQRES 3 A 153 GLU VAL LEU ILE ARG LEU PHE LYS SER HIS PRO GLU THR
...
ATOM 1 N GLY A 1 15.740 11.178 -11.733 1.00 0.00 N
ATOM 2 CA GLY A 1 15.234 10.462 -10.556 1.00 0.00 C
ATOM 3 C GLY A 1 16.284 9.483 -9.998 1.00 0.00 C
ATOM 4 O GLY A 1 17.150 8.979 -10.709 1.00 0.00 O
ATOM 5 N LEU A 2 16.122 9.240 -8.705 1.00 0.00 N
...
HETATM 1225 CHA HEM A 154 9.596 -13.100 10.368 1.00 0.00 C
HETATM 1226 CHB HEM A 154 11.541 -10.200 7.336 1.00 0.00 C
HETATM 1227 CHC HEM A 154 9.504 -6.500 9.390 1.00 0.00 C
...
```

- 1. 第一列包含类型——例如原子或杂原子——其中原子由存在于普通蛋白质、核酸和/或杂原子中的元素组成。
- 2. 下一列是原子的序列号。
- 3. 第三列是原子本身（即 α、β、γ 等），根据其在残基中的位置。
- 4. 残基在第四列中呈现。残基所在的链及其序列号分别占据接下来的两列。
- 5. 接下来的三列是原子在 0.1 纳米尺度下的 x、y 和 z 坐标。其后两列是占有率和温度因子——它们显示了坐标的置信度。最后一列显示元素本身。

图 3.8 是上述三维文件在 RCSB PDB 网站（https://www.rcsb.org/structure/1MBS）上的三维可视化，包括配体杂原子：

各种软件如 RasMol、PyMOL、JMOL、Chimera 等用于使用 PDB 文件进行蛋白质的三维可视化。Biopython 有一个专门用于处理三维结构文件的模块，可以通过“Bio.PDB”导入。

让我们练习一下“Bio.PDB”的一些功能。首先，我们将下载一个“pdb”和“mmCif”格式的三维结构文件。

### SEAL肌红蛋白X射线晶体学研究的3D结构快照，PDB ID：1MBS

**代码：**

```python
from Bio.PDB import PDBList
pdbl = PDBList()
pdbl.retrieve_pdb_file('1mbs', pdir = '.', file_format = 'pdb')
pdbl.retrieve_pdb_file('1mbs', pdir = '.', file_format = 'mmCif')
```

执行上述命令将在目录中下载两个文件。`retrieve_pdb_file`是`PDBList`内部的一个函数，它接受三个参数：PDB ID、目录和文件格式，并将文件保存到指定目录。这里，我们将PDB ID配置为`1mbs`，目录配置为`.`（即当前目录），格式配置为`pdb`和`mmCif`。使用了PDBx或mmCIF格式，该格式使用数据字典来定义PDB条目的信息内容。这种格式具有灵活的键值对来表示结构大分子信息，并且可以容纳任意数量的原子、残基或链。`Bio.PDB`有一个名为`PDBParser`的模块，它可以读取PDB文件，并将信息片段保存为结构化格式，例如Python字典，以便于数据检索。

**代码：**

```python
from Bio.PDB.PDBParser import PDBParser
parser = PDBParser(QUIET = True)
pdb_id = "1mbs"
pdb_filename = "pdb1mbs.ent"
structure_pdb = parser.get_structure(pdb_id, pdb_filename)
print(structure_pdb.header.keys())
print('-----------------------------------')
print(structure_pdb.header["name"])
print(structure_pdb.header["release_date"])
print(structure_pdb.header["resolution"])
print(structure_pdb.header["keywords"])
```

**输出：**

```
dict_keys(['name', 'head', 'idcode', 'deposition_date',
'release_date', 'structure_method', 'resolution',
'structure_reference', 'journal_reference', 'author', 'compound',
'source', 'has_missing_residues', 'missing_residues', 'keywords',
'journal'])

-----------------------------------
x-ray crystallographic studies of seal myoglobin. the molecule at 2.5 angstroms resolution
1979-05-15
2.5
oxygen transport
```

这里，`pdb1mbs.ent`是我们在上一个示例中下载并保存在当前目录中的PDB格式结构文件。我们使用参数`QUIET == True`初始化了`PDBParser`。这将在解析PDB文件时忽略任何错误——例如缺失的残基、信息等。因此，在解析了PDB文件的信息后，我们得到了一个对象`structure_pdb`。头部信息可以通过`structure_pdb.header()`访问，其中包含Python字典格式的信息，如上例所示。数据——例如名称、发布日期和分辨率——可以通过相应的键检索。我们还可以使用`structure_pdb`对象将每个模型、链、残基和原子作为对象访问。这些对象可以按照特定的层次结构访问。最顶层是模型。一个PDB文件可能包含多个模型。

**代码：**

```python
models = list(structure_pdb.get_models())
print(models)
```

**输出：**

```
[<Model id=0>]
```

结构对象的`.get_models()`将列出所有模型。在这种情况下，我们只有一个模型。接下来，我们将查找模型中的链。

**代码：**

```python
chains = list(models[0].get_chains())
print(chains)
```

**输出：**

```
[<Chain id=A>]
```

1MBS文件只包含一条链——链`A`。将来，我们可以使用链对象的`.get_residues`函数检索该链的残基。

**代码：**

```python
residues_0 = list(chains[0].get_residues())
print(len(residues_0))
```

**输出：**

```
154
```

1MBS的链`A`包含154个残基。在下一个示例中，我们将获取第一个残基的所有原子以及第一个模型的坐标。

**代码：**

```python
print(residues_0[0])
atoms = list(residues_0[0].get_atoms())
print(atoms)
print(atoms[0].get_vector())
```

**输出：**

```
<Residue GLY het= resseq=1 icode= >
[<Atom N>, <Atom CA>, <Atom C>, <Atom O>]
<Vector 15.74, 11.18, -11.73>
```

输出显示链`A`的第一个残基是甘氨酸，它包含四个原子。第一个原子的x、y和z坐标分别为15.74、11.18和-11.73。总结一下，层次结构如下——模型、链、残基，最后是原子。让我们将所有主题结合起来，查找1MBS PDB文件中第一个残基（即甘氨酸）的所有原子的坐标。

**代码：**

```python
for model in structure_pdb.get_models():
    for chain in model.get_chains():
        for residue in chain.get_residues():
            for atom in residue.get_atoms():
                print(atom)
                print(atom.get_vector())
                break
            break
        break
```

**输出：**

```
<Atom N>
<Vector 15.74, 11.18, -11.73>
<Atom CA>
<Vector 15.23, 10.46, -10.56>
<Atom C>
<Vector 16.28, 9.48, -10.00>
<Atom O>
<Vector 17.15, 8.98, -10.71>
```

使用`break`语句将过程限制到最多一个残基。这样，我们就可以打印任何原子及其对应的坐标。

另一种3D大分子文件格式`mmCIF`相对较新，并且被所有蛋白质3D结构数据库支持。`mmCIF`格式是灵活的，因为它采用字典类型的文件结构。任何信息都可以使用新的键保存。我们有一个1MBS的`mmCIF`格式下载文件。让我们在下面从中提取信息：

```python
from Bio.PDB.MMCIF2Dict import MMCIF2Dict
mmcif_dict = MMCIF2Dict("1mbs.cif")
print(list(mmcif_dict.keys())[:10])
print(len(list(mmcif_dict.keys())))
```

```
['data_', '_entry.id', '_audit_conform.dict_name', '_audit_conform.dict_version', '_audit_conform.dict_location', '_database_2.database_id', '_database_2.database_code', '_pdbx_database_status.status_code', '_pdbx_database_status.entry_id', '_pdbx_database_status.recvd_initial_deposition_date']
528
```

`MMCIF2Dict`读取`.cif`文件并将其转换为Python字典。我们打印了十个键，发现总共有528个键。接下来，我们将探索更多键。

```python
print(mmcif_dict["_exptl_crystal.density_percent_sol"])
y_list = mmcif_dict["_atom_site.Cartn_y"]
print(len(y_list))
print(y_list[:10])
```

```
['52.12']
1266
['11.178', '10.462', '9.483', '8.979', '9.240', '8.164', '7.481', '7.424', '7.101', '7.724']
```

`_exptl_crystal.density_percent_sol`键给出了晶体的密度，`_atom_site.Cartn_y`包含了3D结构的所有y坐标。总共有1,266个y坐标，意味着1MBS结构中存在1,266个原子。

我们可以通过多种方式分析3D结构，包括：

- 1. 距离测量
- 2. 角度测量
- 3. 扭转角计算
- 4. 原子-原子相互作用确定性
- 5. 结构叠加
- 6. 两个相关结构上残基的相互映射
- 7. 二级结构的识别
- 8. 残基大小估计

我们将观察在3D空间中测量两个原子之间距离的实现。点P1(x1,y1,z1)和P2(x2,y2,z2)之间的距离可以计算为欧几里得距离。

```python
import math
coordinates_0 = atoms[0].get_vector()
coordinates_1 = atoms[-1].get_vector()
x0,y0,z0 = coordinates_0
x1,y1,z1 = coordinates_1
#Euclidean distance
distance = math.sqrt((x1 - x0)**2+(y1 - y0)**2+(z1 - z0)**2)
print(round(distance,6))
```

```
2.805758
```

我们从上一个示例中第一个残基的第一个和最后一个原子收集了数据。距离是2.8057 Å（埃）。有一种更简单的方法来查找Biopython中两个原子对象之间的距离，只需将它们相减即可。

```python
atoms = list(residues_0[0].get_atoms())
print(atoms[0]-atoms[-1]) #builtin in pdb module
```

```
2.8057582
```

此输出与先前获得的输出一致。

在本章中，我们讨论了Biopython的一些重要模块及其用法。在下一章中，我们将学习Python的Excel，以及一个高效的数据分析模块，并使用真实世界的数据进行一些分析。让我们继续这段旅程。

### 练习

- 1. 使用序列“ATCCGGAATCCG”创建一个DNA `seq`对象。
- 2. 使用上述`seq`对象，查找其反向互补序列及其翻译的蛋白质序列。
- 3. 读取补充材料中提供的FASTA文件“exercise.fasta”并打印序列。
- 4. 上述序列是某些微生物的16S mRNA。执行BLAST以鉴定物种。
- 5. 对序列应用多序列比对，并使用BioPython包构建系统发育树。

## 4 用于数据分析的Python

### 引言

在数据分析流程中，数据通常以表格形式组织——其中列代表数据的特征、属性或特性，而行则作为这些特性的实例或观测值。管理这些行和列是数据科学家必备的技能之一。这些行和列构成了一个包含数据数组的矩阵。在第2章中，我们已经学习了“嵌套列表”的概念（回顾图2.4），我们将嵌套列表定义为一个二维表格或矩阵。我们还学习并讨论了一种标准的表格格式文件“.csv”，其中数据列由逗号分隔，并且可以使用Python内置库“CSV”将数据加载为嵌套列表。

以“列表”格式加载数据总是可取的，但在数据分析中，由于多种原因，以这种格式处理数据并不总是可取的，例如：

- 1. 在列表中操作数据需要使用“for”循环，而对于大型列表来说，这被认为速度较慢。
- 2. 数据片段大多是数值形式（即数字类型），而我们知道列表被设计为可用于任何数据类型。因此，列表并未针对数字运算进行优化。
- 3. 最后，“列表”格式的内存效率不高。

为了克服Python内置数据结构中的这些缺陷，开发了一个名为“NumPy”的包，它是Numerical Python的缩写。这个库在处理数字和矩阵方面非常有效。NumPy还包含用于矩阵运算、线性代数、统计学等的多种函数。

行和列格式的数据也可以在电子表格中表示以进行分析。电子表格对于存储和组织数据或信息非常重要。它们用于初步的数据分析，例如重新排列数据、对数据应用公式或函数以及修改数据等。一些流行的电子表格软件类型包括Microsoft Office Excel、Libra Office Spreadsheets和Google Spreadsheets。Python中有一个名为“Pandas”的包，它可以像电子表格一样处理数据，并有助于初步的数据分析和数据可视化。该名称源自“面板数据”，这是一个计量经济学术语，用于多维结构化数据。电子表格对于处理任何行-列结构化数据非常有用，在商业或经济数据处理中最受欢迎。

### NumPy

#### NumPy数组与列表

我们将通过将NumPy与“列表”进行比较来介绍它，以便读者已经熟悉其应用。第一条指令是导入NumPy并创建一个数组，如下所述：

```python
Code:
import numpy as np
l = [1,2,3]
a = np.array([1,2,3])
print(l)
print(a)
Output:
[1, 2, 3]
[1 2 3]
```

在这个例子中，我们导入了NumPy包，并使用“as”关键字将其与np关联。我们可以使用“as”关键字导入包，这有助于我们在脚本中重命名包——最好是缩短包的名称，这样我们就不必反复输入全名。NumPy被缩写为np，这是将NumPy导入脚本的标准惯例。然而，并非必须将其导入为“np”。我们可以写“np”以外的任何内容，并在脚本中使用它，而不是输入“numpy”。在第二行，我们创建了一个包含数字[1, 2, 3]的列表。随后，我们使用“np.array()”函数创建了一个NumPy数组，该函数使用一个列表作为参数并返回一个NumPy数组。打印“列表”和“NumPy”数组会显示一个小差异（即“列表”项由逗号分隔，而“NumPy”数组则不是这样）。

我们可以使用“for”循环遍历“NumPy”和“列表”的项。

```python
Code:
for i in l:
    print(i)
print('----------')
for i in a:
    print(i)
Output:
1
2
3
----------
1
2
3
```

此操作对于列表和数组是相同的。接下来，我们将对NumPy数组中的值进行一些操作，例如加法和乘法，如下所示：

```python
Code:
print(l + [4])
print(a + np.array(4))
print('------')
print(2*a)
print(2*l)
Output:
[1, 2, 3, 4]
[5 6 7]
------
[2 4 6]
[1, 2, 3, 1, 2, 3]
```

在上面的代码中，我们使用前一个代码中的“l”和“a”变量分别向列表和数组添加了[4]和array(4)。在输出中，我们可以观察到列表和数组处理加法的方式有何不同。列表在先前的列表中添加了一个新项，而数组执行的是逐元素加法（即向数组的每个元素加四）。在乘法的情况下也是如此。因此，需要注意一点：Python列表和NumPy数组的数学运算不同。在下一个例子中，我们将学习如何对列表和数组的每个元素使用幂运算符：

```python
Code:
l2 = []
for e in l:
    l2.append(e**2)
print(l2)
print(a**2)
Output:
[1, 4, 9]
[1 4 9]
```

为了对列表的每个元素求平方，我们首先必须创建一个新的空列表，使用“for”循环对列表的每个元素求平方，最后将这些元素添加到新列表中。对于数组，我们可以在一行中对数组的每个元素执行“**”操作——例如，“a**2”将对数组的所有元素求平方，这比应用“for”循环更快，并且命令更少。

让我们检查一下数组的一些内置函数：

```python
Code:
print(np.sqrt(a)) # Square Root
print(np.log(a)) # Finding Log
print(np.exp(a)) # Exponent
print(np.tanh(a)) # hyperbolic tangent
Output:
[1. 1.41421356 1.73205081]
[0. 0.69314718 1.09861229]
[ 2.71828183 7.3890561 20.08553692]
[0.76159416 0.96402758 0.99505475]
```

这些是NumPy中的一些内置函数。读者可以在NumPy文档中找到许多类似的函数。NumPy执行逐元素操作，因为我们大多数时候必须对列或行执行操作。

### 二维矩阵

NumPy已被用于操作高维数据。对于列表，嵌套列表是二维数据。让我们在接下来的例子中看看NumPy数组的情况：

```python
Code:
import numpy as np
l = [[1,2,3],[4,5,6]]
print(l)
n = np.array(l)
print(n)
Output:
[[1, 2, 3], [4, 5, 6]]
[[1 2 3]
 [4 5 6]]
```

**表4.1 二维NumPy数组**

| 1 | 2 | 3 |
|---|---|---|
| 4 | 5 | 6 |

在这个例子中，“l”变量包含一个嵌套列表。当“l”作为参数传递给“np.array()”时，它被转换为一个二维矩阵。打印嵌套列表和数组向我们展示了差异。接下来，我们将在二维数组中查找元素的索引，以及如何从特定的行、列或两者中访问项（表4.1）。

```python
Code:
#Selecting the number from the first row of the second column
print(l[0][1])
print(n[0][1])
print(n[0,1])
#### Selecting first column
print(n[:,0])
#### Selecting first row
print(n[0,:])
Output:
2
2
2
[1 4]
[1 2 3]
```

从上面的例子中，我们可以使用传统的方括号表示法来访问NumPy数组内的数据，这与嵌套列表相同。对于二维矩阵，第一个括号内的索引标识行，第二个索引表示列。NumPy数组也有单方括号表示法，它接受两个由逗号分隔的索引，例如：“n[0,1])”，其中第一个元素指行号，第二个元素指列号。所有Python索引都从“0”开始而不是“1”，这对于NumPy数组也是如此。

在单括号约定内，我们还可以使用冒号来选择特定行和列索引之间的所有项，类似于列表和字符串，如上面代码块中的第四和第五条语句所示。

在上面的代码中，我们展示了如何选择第一行和第一列，用户可以将其与表4.1中给出的矩阵进行匹配。读者可以创建二维矩阵，并使用本章提供的Jupyter Notebook练习索引。我们还可以使用NumPy创建三维、四维或高达n维的矩阵，索引表示法保持不变。读者可以尝试创建一个三维矩阵。

### 矩阵运算

NumPy在矩阵运算、线性代数运算、生成数字等方面有多种应用。Python中的大多数机器学习和图像处理包都基于NumPy数组，因为它们能够清晰地处理数字和矩阵。在本节中，我们将描述NumPy内置库作为数学包的功能。

```python
Code:
n = np.array([[1,2,3],[4,5,6]])
#### transpose of a matrix
print(n.T)
print('---------')
#### natural exponential function
print(np.exp(n))
Output:
[[1 4]
 [2 5]
 [3 6]]
```

### NumPy 中的矩阵操作

对矩阵进行的一个简单操作是转置，即交换其行和列。在 NumPy 中，`.T` 可以返回一个转置后的矩阵。在应用自然指数函数时，NumPy 有一个内置的 `.exp()` 函数。该函数接受一个数组作为参数，但我们也可以传递一个列表作为其参数。NumPy 会先将其转换为数组，然后返回值，如下方代码所示：

```python
print(np.exp([[1,2,3], [4,5,6]])) #列表被视为numpy数组
```

输出：

```
[[ 2.71828183 7.3890561 20.08553692]
 [ 54.59815003 148.4131591 403.42879349]]
```

矩阵乘法或点积是矩阵运算中最常用和最基本的操作。它广泛应用于机器学习、深度学习、求解线性代数系统、种群建模和网络生物学等领域。

矩阵的维度由行数 × 列数定义。例如，在上图矩阵中，‘M’ 的维度是 3 × 2。图 4.1 展示了矩阵乘法是如何进行的。例如，矩阵 ‘M’ 的维度是 3 × 2，矩阵 ‘N’ 的维度是 2 × 1。因此，结果矩阵 ‘M × N’ 的维度将是 3 × 1。需要注意的是，对于两个矩阵的乘法，内部维度必须相等，即一个矩阵的列数应等于另一个矩阵的行数。结果矩阵的维度将等于外部维度，在本例中为 3 × 1。让我们使用下面的例子在 NumPy 中执行矩阵乘法：

```python
import numpy as np
a = np.array([[1,2,3], [4,5,6]]) #形状 (2x3)
b = np.array([[1,2], [3,4], [5,6]]) #形状 (3x2)
print(a.dot(b)) # 点积
```

输出：

```
[[22 28]
 [49 64]]
```

矩阵乘法也称为点积。在这个例子中，我们创建了两个维度分别为 2 × 3 和 3 × 2 的矩阵，并使用了 NumPy 数组的实例方法 `.dot()`，该方法接受一个数组作为参数。结果矩阵的维度为 2 × 2。如果我们尝试对两个内部维度不相同的矩阵进行乘法运算会怎样呢？需要特别指出的是，NumPy 数组上的 `*` 运算执行的是逐元素乘法，而不是点积或矩阵乘法。

代码：

![](img/4e70e3dd368f8cba26a870b933696bfa_87_0.png)

```python
import numpy as np
a = np.array([[1,2,3], [4,5,6]]) #形状 (2x3)
b = np.array([[1,2], [3,4]]) #形状 (2x2)
print(a.dot(b)) # 点积
```

输出：

```
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-35-d1b890f4fe85> in <module>
      2 a = np.array([[1,2,3], [4,5,6]]) #Shape (3x2)
      3 b = np.array([[1,2], [3,4]]) #Shape (2x2)
----> 4 print(a.dot(b)) # dot product

ValueError: shapes (2,3) and (2,2) not aligned: 3 (dim 1) != 2 (dim 0)
```

是的，我们得到了预期的结果——一个说明维度未对齐的错误。

计算行列式和确定矩阵的逆是线性代数的关键操作。NumPy 有一个名为 `linalg` 的库来处理这些线性代数操作。在 NumPy 中，我们可以使用单个命令来求得这些行列式和逆矩阵：

代码：

```python
import numpy as np
a = np.array([[5,6], [7,8]]) #形状 (2x2)
#### 矩阵行列式
print(np.linalg.det(a))
#### 矩阵逆
print(np.linalg.inv(a))
```

输出：

```
-1.9999999999999999
[[-4.  3.]
 [ 3.5 -2.5]]
```

`np.linalg` 有 `det()` 和 `inv()` 方法，它们分别接受一个矩阵并返回其行列式和逆矩阵。

我们也可以验证逆矩阵是否正确，因为一个矩阵与其逆矩阵相乘会产生一个单位矩阵——其对角线上为 1，其他位置为 0。让我们在下面将矩阵与其逆矩阵相乘：

代码：

```python
#检查逆矩阵
a = np.array([[5,6], [7,8]])
print(np.linalg.inv(a).dot(a))
```

输出：

```
[[ 1.00000000e+00  0.00000000e+00]
 [-3.55271368e-15  1.00000000e+00]]
```

我们得到了一个非常接近单位矩阵的矩阵。请注意，这不是 Python 或用户代码中的错误。对于大多数支持硬件浮点运算的编程语言来说，情况都是如此。

我们知道计算机的内存是有限的。它们只能计算有限精度的数字。-3.552e-15 表示 -3.552×10⁻¹⁵，它非常接近于零，但当然不等于零。

我们可以使用矩阵的逆来求解线性方程组。常识是：

Ax = B

x = BA⁻¹

我们可以通过将变换矩阵的逆矩阵与乘积矩阵相乘来求解线性系统中的方程。

让我们求解给定的方程组：

$$-3x - 2y + 4z = 9$$
$$3y - 2z = 5$$
$$4x - 3y + 2z = 7$$

```python
### 求解线性方程组
a = np.array([[-3,-2,4], [0,3,-2], [4,-3,2]])
b = np.array([9,5,7])
print(np.linalg.inv(a).dot(b))
```

**输出：**
```
[3. 7. 8.]
```

因此，我们得到了输出 $x = 3$, $y = 7$, 和 $z = 8$。我们可以让这个过程更高效、更直接。

`linalg` 库包含一个名为 `solve` 的方法，可用于求解线性方程组。它比我们之前使用的方法更快，是求解 NumPy 中矩阵的推荐方法。

```python
print(np.linalg.solve(a,b))
```

**输出：**
```
[3. 7. 8.]
```

### 比较矩阵

比较矩阵时，有两种类型的比较。一种是逐元素比较，另一种是完整矩阵比较。

```python
### 比较矩阵
a = np.array([[1,2], [4,6]]) #形状 (2x2)
b = np.array([[1,2], [3,4]]) #形状 (2x2)
c = np.array([[1,2], [4,6]]) #形状 (2x2)
print(a==b)
print(a==c)
print('---------------')
print(np.allclose(a,b))
print(np.allclose(a,c))
```

**输出：**
```
[[ True True]
 [False False]]
[[ True True]
 [ True True]]
---------------
False
True
```

在上面的例子中，我们创建了三个矩阵来演示 NumPy 中的矩阵比较。简单的 `==` 会进行逐元素比较，并在两个矩阵元素相等的位置显示 `True`，在不相等的位置显示 `False`。我们知道在 Python 中，True 和 False 不是字符串；它们是布尔数据类型。要一次性用单个布尔值比较所有矩阵，我们可以使用内置函数 `np.allclose()`。`np.allclose()` 不仅比较两个矩阵，还考虑了我们在单位矩阵案例中讨论过的值精度问题。直接比较会返回 `0 == -3.552e-15` 为 False，但 `allclose()` 方法会将其返回为 True。

### 使用 NumPy 生成数据

生成合成数据通常用于测试机器学习算法和其他计算机软件的鲁棒性。我们在第 2 章讨论了 Python 的内置库 `random`，它可以用来创建随机数或从列表中随机选择项目。NumPy 也可以生成高维数据。首先，我们将使用 NumPy 创建全为 1、全为 0 或任意数字的、用户自定义维度的矩阵，如下所示：

```python
代码：
print(np.zeros((2,3)))
print('------------')
print(np.ones((2,3)))
print('------------')
print(10*np.ones((2,3)))
print('------------')
print(np.eye(3))# 单位矩阵
```

```
输出：
[[0. 0. 0.]
 [0. 0. 0.]]
------------
[[1. 1. 1.]
 [1. 1. 1.]]
------------
[[10. 10. 10.]
 [10. 10. 10.]]
------------
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

像 `np.zeros()` 和 `np.ones()` 这样的方法接受一个元组作为维度参数，并生成具有用户定义维度的全 0 或全 1 矩阵。生成的全 1 数组可以乘以一个数字来生成该数字的矩阵——例如 10——如上例所示。`np.eye()` 根据维度参数生成单位矩阵。NumPy 还可以生成随机数、遵循特定概率分布的随机数或几何分布。

```python
代码：
print(np.random.random())
print('------------')
print(np.random.random((2,3)))
print('------------')
print(np.random.randn(2,3))
```

```
输出：
0.7420709390526112
------------
[[0.64231956 0.27470495 0.83306675]
 [0.62637418 0.870846 0.10071372]]
------------
```

“np.random.random()”可以生成一个随机数，也可以生成一个用户自定义维度的随机数矩阵。“np.random.randn()”生成一个由高斯分布或均匀分布的随机数构成的矩阵。

此外，NumPy中还有一些用于计算简单统计量的方法。

```python
Code:
r = np.random.randn(10000)
print(r.mean())
print(r.var())
print(r.std())
```

```
Output:
0.0019385521899210887
0.9913490868162517
0.9956651479369214
```

`.mean()`、`.var()`和`.std()`分别返回数据的均值、方差和标准差，这可以让我们对数据的分布情况有一个概念。我们可以看到，这组生成数据的均值和标准差分别接近0和1。这清楚地表明，生成的数据遵循正态分布。

### 速度测试

在本章中，我们已经强调并将继续确认，NumPy的操作比在嵌套列表中使用“for”循环要快得多。接下来，我们将对两个随机生成的长度为100的数组进行点积计算，分别使用“for”循环和NumPy的“.dot()”方法进行速度测试。然后，我们将使用两种方法各计算10万次点积，并确定时间消耗的比率。

```python
Code:
from datetime import datetime
a = np.random.rand(100)
b = np.random.rand(100)
T = 100000
def slow_dot_product(a,b):
    result = 0
    for e,f in zip(a,b):
        result += e*f
    return result
t0 = datetime.now()
for t in range(T):
    slow_dot_product(a,b)
dt1 = datetime.now() - t0
t0 = datetime.now()
for t in range(T):
    np.dot(a,b)
dt2 = datetime.now() - t0
print("d1 / dt2:",dt1.total_seconds()/
      dt2.total_seconds())
```

```
Output:
d1 / dt2: 34.875979378699014.
```

在这个代码块中，我们观察到对于上述操作，NumPy的“.dot()”方法比标准的Python循环快34.87倍。如果我们将数组的长度增加到1000并重复相同的速度测试，NumPy的“.dot()”方法会快300倍。函数“slow_dot_product”使用Python循环计算点积，而“datetime”包用于跟踪时间。现在，我们将进入本章的下一节，即关于使用Pandas进行数据处理的内容。

### “Pandas”数据框

“Pandas”库用于数据的表格化表示，我们可以进行初步的数据分析、处理等操作。“Pandas”库已经预装在Anaconda的Python发行版中。如果读者使用的是原生Python，那么可以使用“pip”包管理器安装“Pandas”库。“Pandas”可以从大多数表格数据格式（如CSV、TSV、Excel文件和SQL数据库等）加载数据。作为示例，我们将加载一个名为“Pima Indians Diabetes Database”的CSV格式数据集，该数据集我们已通过此链接“https://www.kaggle.com/uciml/pima-indians-diabetes-database”从Kaggle下载。读者可以在本章的补充文件夹中找到名为“datasets.csv”的数据集。Kaggle是一个数据科学家的开放社区，分享着各种数据集和处理流程。它也是Google LLC的子公司。Kaggle是机器学习研究人员的绝佳学习平台。“Pandas”通常被导入为“pd”，就像“NumPy”被导入为“np”一样，这是最常见的缩写。现在，让我们深入Jupyter Notebook并导入Pandas。

```python
import pandas as pd
df = pd.read_csv('datasets.csv')
print(type(df))
```

```
Output:
<class 'pandas.core.frame.DataFrame'>
```

Pandas的“.read_csv()”方法将CSV文件加载到Pandas数据框中。我们可以确认“df”变量的类型：它是一个数据框对象。我们可以使用“.head()”方法观察数据在数据框内部的结构。

```python
df.head()
```

输出：
输出是一个包含五行数据和一个顶部标题行的表格（表4.2）。“head”函数返回数据框的前五行。我们可以在“.head()”方法中传入一个整数作为参数，以查看相应数量的行。与“.head()”方法类似，数据框也有“.tail()”方法，用于显示数据框的最后五行。

**表4.2**
**df.head() 输出**

| | Pregnancies | Glucose | Blood Pressure | Skin Thickness | Insulin | BMI | Diabetes Pedigree Function | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

**表4.3**
**df.tail() 输出**

| | Pregnancies | Glucose | Blood Pressure | Skin Thickness | Insulin | BMI | Diabetes Pedigree Function | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 763 | 10 | 101 | 76 | 48 | 180 | 32.9 | 0.171 | 63 | 0 |
| 764 | 2 | 122 | 70 | 27 | 0 | 36.8 | 0.340 | 27 | 0 |
| 765 | 5 | 121 | 72 | 23 | 112 | 26.2 | 0.245 | 30 | 0 |
| 766 | 1 | 126 | 60 | 0 | 0 | 30.1 | 0.349 | 47 | 1 |
| 767 | 1 | 93 | 70 | 31 | 0 | 30.4 | 0.315 | 23 | 0 |

```python
Code:
df.tail()
```

输出（表4.3）：
第一列是数据框的行索引。

```python
Code:
df.info()
```

输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 768 entries, 0 to 767
Data columns (total 9 columns):
 #   Column                    768 non-null int64
 0   Pregnancies               768 non-null int64
 1   Glucose                   768 non-null int64
 2   BloodPressure             768 non-null int64
 3   SkinThickness             768 non-null int64
 4   Insulin                   768 non-null int64
 5   BMI                       768 non-null float64
 6   DiabetesPedigreeFunction  768 non-null float64
 7   Age                       768 non-null int64
 8   Outcome                   768 non-null int64
dtypes: float64(2), int64(7)
memory usage: 54.1 KB
```

“.info()”方法提供了数据框数据内容的总体描述。导入的数据库——皮马印第安人糖尿病数据库——包含768个条目，分为九列。这九列包括属性“Pregnancies”、“Glucose”、“BloodPressure”、“SkinThickness”、“Insulin”、“BMI”、“DiabetesPedigreeFunction”、“Age”和“Outcome”。除了“Outcome”之外的所有其他列都包含患者的读数或特征，而“Outcome”以二进制格式（即“0”表示否，“1”表示是）预测患者是否可能易患糖尿病。这些数据可用于训练机器学习算法，通过输入九个属性值来预测特定个体患糖尿病的可能性。这部分内容将在本书的第12章中介绍。现在，让我们研究“.info()”方法还能提供哪些其他信息。它展示了各列是否包含任何空值，并说明了列中值的数据类型。最后，它显示了内存使用情况或该数据框在RAM中占用的内存。

### 选择行和列

我们可以将所有列名作为一个Python列表获取。

```python
Code:
df.columns
```

输出：
```
Index(['Pregnancies', 'Glucose', 'BloodPressure', 'SkinThickness',
       'Insulin', 'BMI', 'DiabetesPedigreeFunction', 'Age', 'Outcome'],
      dtype='object')
```

数据框对象包含一个名为“columns”的列列表。我们可以通过调用数据框对象的该变量来识别该列表。我们也可以通过将该变量赋值给另一个包含新列名的列表来更改它。让我们用一些缩写替换一些列名，例如用“BP”代替“BloodPressure”，用“ST”代替“SkinThickness”，用“DPF”代替“DiabetesPedigreeFunction”。这将使我们的数据框在视觉上更优化。

```python
Code:
df.columns = ['Pregnancies', 'Glucose', 'BP', 'ST', 'Insulin',
              'BMI', 'DPF', 'Age', 'Outcome']
df.head()
```

输出（表4.4）：
在这个表格中，我们可以认为，通过将新列名列表传递给columns变量，我们已经更改了列名。接下来，我们将学习如何选择列。

```python
Code:
#选择列
print(df['Glucose'])
print(type(df['Glucose']))
```

```
Output:
0      148
1       85
2      183
3       89
4      137
      ...
763    101
764    122
765    121
766    126
767     93
Name: Glucose, Length: 768, dtype: int64
<class 'pandas.core.series.Series'>
```

我们可以使用方括号表示法选择数据框的列。我们必须在方括号中输入列名，然后该列的所有行都将被选中。这里需要注意的一个重要点是，数据框的单列是一个Series对象。让我们选择两列并查看它们的对象类型：

```python
Code:
print(df[['Glucose', 'Insulin']])
```

**表4.4**
**更改列名后 df.head() 的输出**

| | Pregnancies | Glucose | BP | ST | Insulin | BMI | DPF | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

print(type(df[['Glucose', 'Insulin']]))

**输出：**

```
     Glucose  Insulin
0        148        0
1         85        0
2        183        0
3         89       94
4        137      168
..       ...      ...
763      101      180
764      122        0
765      121      112
766      126        0
767       93        0

[768 rows x 2 columns]
<class 'pandas.core.frame.DataFrame'>
```

我们可以通过传递列名列表来选择两列或更多列。在此示例中，两列构成了一个数据框对象。因此，选择多列会产生一个包含所选列的数据框对象。对于选择行，有一个名为“.iloc[]”的方法，它接受整数，类似于列表的方括号表示法。

**代码：**

```python
#选择行
print(df.iloc[0]) #整数索引参数
print(type(df.iloc[0]))
print('\n-------\n')
print(df.iloc[0:2])#选择两行
print(type(df.iloc[0:2]))
print('\n-------\n')
print(df.iloc[0:2]['Glucose'])#选择行中的值
```

**输出：**

```
Pregnancies      6.000
Glucose        148.000
BP              72.000
ST              35.000
Insulin          0.000
BMI             33.600
DPF              0.627
Age             50.000
Outcome          1.000
Name: 0, dtype: float64
<class 'pandas.core.series.Series'>
-------
   Pregnancies  Glucose  BP  ST  Insulin   BMI   DPF  Age  Outcome
0            6      148  72  35        0  33.6  0.627   50        1
1            1       85  66  29        0  26.6  0.351   31        0
<class 'pandas.core.frame.DataFrame'>
-------
0    148
1     85
Name: Glucose, dtype: int64
```

我们在“iloc”函数中传递了行的索引号来选择它们。正如我们之前观察到的，一维数据在Pandas中是一个序列对象，而任何超过一维的数据都是一个数据框对象。可以通过在“iloc”函数中传递两个用冒号分隔的索引来选择多行。后一个索引将是排他的，因为它遵循标准的Python表示法。可以使用“iloc”后跟列名，以方括号表示法来选择特定行和列的值。这之所以有效，是因为“iloc”返回一个序列或数据框对象，而我们已经非常熟悉如何从数据框中选择一列或多列。

### 数据框中的条件过滤

假设我们需要根据某些条件过滤行——例如提取患者血压（BP）大于110的行。我们可以将这样的条件应用于数据框的一列。让我们在下面执行它：

```python
代码：
df[df['BP']>110]
输出：
在上面的代码中，我们创建了一个数据框，其中“BP”列的值大于110（表4.5）。因此，它产生了两个符合我们标准的列：
df['BP']>110' 返回一个包含满足我们条件的布尔值的Pandas序列。
```

```python
代码：
df['BP']>110
输出：
0    False
1    False
2    False
3    False
4    False
...
763    False
764    False
765    False
766    False
767    False
Name: BP, Length: 768, dtype: bool
```

上面的输出是一个符合标准的Pandas布尔序列，正如我们在NumPy数组中注意到的那样。我们也可以将数据框转换为NumPy数组。示例在下一组代码中展示。

```python
代码：
print(df.values)
print(type(df.values))
print(np.shape(df.values))
输出：
[[ 6. 148. 72... 0.627 50. 1.]]
```

#### 表 4.5

根据列的条件过滤行

| | Pregnancies | Glucose | BP | ST | Insulin | BMI | DPF | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| **106** | 1 | 96 | 122 | 0 | 0 | 22.4 | 0.207 | 27 | 0 |
| **691** | 13 | 158 | 114 | 0 | 0 | 42.3 | 0.257 | 44 | 1 |

```
[ 1. 85. 66... 0.351 31. 0.]
[ 8. 183. 64... 0.672 32. 1.]...
[ 5. 121. 72... 0.245 30. 0.]
[ 1. 126. 60... 0.349 47. 1.]
[ 1. 93. 70... 0.315 23. 0.]]
<class 'numpy.ndarray'>
(768, 9)
```

“.values”返回一个具有两个维度的NumPy数组（即大小为768*9），因为我们知道数据集有768行和九列。因此，现在我们可以对这个NumPy矩阵执行所有NumPy操作。

### 从Pandas数据框写入CSV文件

至此，我们已经看到了一些对数据框的操作。完成一些数据处理后，我们可能有兴趣保存这个数据框以备将来使用。我们可以将数据框保存为各种格式，如CSV、TSV和Excel等——这些格式与我们可以加载数据框的格式相同。在接下来的示例中，我们将学习一个将数据框写入CSV格式的例子：

```python
new_df = df[['Glucose','Insulin','BP']]
new_df.to_csv('small_dataset.csv')
with open('small_dataset.csv') as f:
    data = f.read()
print(data[:52])
print('--------------')
#### 排除索引列
new_df.to_csv('small_dataset.csv', index=False)
with open('small_dataset.csv') as f:
    data = f.read()
print(data[:54])
```

```
,Glucose,Insulin,BP
0,148,0,72
1,85,0,66
2,183,0,64
--------------
Glucose,Insulin,BP
148,0,72
85,0,66
183,0,64
89,94,66
```

在上面的代码中，我们通过从糖尿病数据集中选择几列来创建了一个数据框。我们选择了“Glucose”、“Insulin”和“BP”列，然后通过将文件名作为参数传递给“new_df”数据框，使用了“.to_csv()”实例方法。接下来，我们读取保存的文件并打印几个字符以查看文件格式。在第一部分，我们观察到标题行开头有一个额外的逗号——这是索引列的结果——而不是列名。为了摆脱这个索引列，我们可以将“index=False”作为附加参数输入到“.to_csv()”方法中。因此，在下一部分，我们可以看到索引列被省略了。

### Apply() 函数

数据框有一个名为“.apply()”的方法，它接受一个函数作为参数，并将该函数应用于数据框或序列。假设我们想对任何列执行一个操作，而该操作在Pandas库中默认不可用，那么我们为该特定操作编写一个函数，并在该选定列上使用“.apply()”方法中的该函数。在下面的示例中，我们将年龄列分类为年轻、中年和老年：

```python
代码：
def age_to_category(age):
    if age<18:
        return 'young'
    if age>=18 and age<=55:
        return 'middle-age'
    if age>55:
        return 'aged'
age = df['Age']
age.apply(age_to_category)
```

```
输出：
0    middle-age
1    middle-age
2    middle-age
3    middle-age
4    middle-age
...
763    aged
764    middle-age
765    middle-age
766    middle-age
767    middle-age
Name: Age, Length: 768, dtype: object
```

我们定义或编写了一个名为“age_to_category”的函数，它接受一个数字，在本例中是年龄，并返回满足条件的文本。读者可以在Jupyter Notebook中根据自己的需求更改标准。本书每章提供的Jupyter Notebook用于练习。一旦我们定义了函数，我们选择了“Age”列，并在下一行中，我们将自定义函数应用于该列。在输出中，我们注意到有767个值提到了年龄。现在，让我们将这些值添加到我们的主数据框中，并放入一个名为“Age_cat”的新列中。

```python
代码：
df['Age_cat']=age.apply(age_to_category)
df.head()
```

```
输出：
```

我们可以通过在方括号中传递列名来创建一个新列，类似于选择一列并为每一行赋值。在上面的示例（表4.6）中，我们正在为年龄类别和新列“Age_cat”赋值。通过利用“.head()”

#### 表 4.6

df.head() 的输出以验证 age_to_category 函数

| | Pregnancies | Glucose | BP | ST | Insulin | BMI | DPF | Age | Outcome | Age_cat |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 | Middle-age |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 | Middle-age |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 | Middle-age |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 | Middle-age |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 | Middle-age |

方法，我们可以通过输出结果进行验证。在“Outcome”列之后，会追加一个包含年龄类别值的新列。因此，`.apply()` 方法在数据框中处理数据方面具有重要作用，使 Pandas 相较于其他电子表格程序更具优势。

### 连接与合并

连接和合并表格是任何电子表格程序的基本操作之一。在本节中，我们将学习如何使用 Pandas 方法执行这些任务。以下示例展示了如何基于列连接两个数据框，或将列并排放置。

```
Code:
df1 = df[['Glucose', 'BP', 'ST']]
print(df1.head())
df2 = df[['Pregnancies', 'Insulin', 'BMI']]
print(df2.head())
concat_df=pd.concat([df1,df2],axis=1)
concat_df.head()
Output:
Glucose BP ST
0 148 72 35
1 85 66 29
2 183 64 0
3 89 66 23
4 137 40 35
Pregnancies Insulin BMI
0 6 0 33.6
1 1 0 26.6
2 8 0 23.3
3 1 94 28.1
4 0 168 43.1
```

在上面的示例中，我们首先从主糖尿病数据框中选择三组不同的列，创建了两个数据框。打印 `.head()` 方法用于检查这些数据框的结构。然后我们使用了 `pd.concat()` 方法，该方法接受一个要连接的数据框列表作为参数。此方法还考虑了诸如 `sort=False` 和 `axis=1` 之类的参数。这类参数用于根据列名按字母顺序排列列。如果我们想沿列连接，则 `axis` 参数为 1（表 4.7）。而如果我们想添加行，则可以使用 `axis=0`。这将沿行追加数据。

下一个问题很有趣。假设我们有两个不同的表格，但它们之间有一个共同的列和行——这被称为键。我们可以基于共同的列值合并这两个表格，如图 4.2 所示：

**表 4.7**
连接两个数据框

| | Glucose | BP | ST | Pregnancies | Insulin | BMI |
|---|---|---|---|---|---|---|
| 0 | 148 | 72 | 35 | 6 | 0 | 33.6 |
| 1 | 85 | 66 | 29 | 1 | 0 | 26.6 |
| 2 | 183 | 64 | 0 | 8 | 0 | 23.3 |
| 3 | 89 | 66 | 23 | 1 | 94 | 28.1 |
| 4 | 137 | 40 | 35 | 0 | 168 | 43.1 |

| Roll No. | Student Name |
|----------|--------------|
| 001      | Suresh       |
| 002      | Rohan        |
| 003      | Niraj        |
| 004      | Ravi         |

| Roll No. | Marks |
|----------|-------|
| 004      | 80    |
| 002      | 40    |
| 001      | 85    |
| 003      | 70    |

![](img/4e70e3dd368f8cba26a870b933696bfa_100_0.png)

| Roll No. | Student Name | Marks |
|----------|--------------|-------|
| 001      | Suresh       | 85    |
| 002      | Rohan        | 40    |
| 003      | Niraj        | 70    |
| 004      | Ravi         | 80    |

**图 4.2** 基于共同键值合并两个不同的表格。

![](img/4e70e3dd368f8cba26a870b933696bfa_100_1.png)

**图 4.3** 带有位置 ID 的典型微阵列。

图 4.2 包含顶部的两个表格。左边的表格包含学号和学生姓名，另一个表格则显示了学号以及这些学号对应的学生分数。因此，我们可以基于学号——即两个表格中的共同字段——来合并这些表格，随后将分数分配给相应的学生姓名。

在下面的示例中，我们将把微阵列数据与注释数据进行映射。
图 4.3 展示了一个典型的基因表达微阵列设置。每个位置都有一个对应特定基因的唯一标签。当 mRNA 与该微阵列杂交时，每个位置都会发出一个信号，表明这些 mRNA 在特定条件下的过表达或低表达。由此产生的数据经过数据处理、分析以及对照组和处理组结果比较的各个步骤，最终得到差异表达基因。我们将此文件标记为表达文件。表达文件包含三列——位置 ID、log 倍数变化值和 p 值。
我们还有一个注释文件，其中包含位置 ID、它们各自的基因符号以及标题或名称。让我们根据位置标识符将基因表达数据映射到基因符号和名称。

Code:

```
expression = pd.read_csv('expression.csv')
```

**表 4.8**
基因表达数据与基因符号和名称的合并

| ID | Gene.symbol | Gene.title | logFC | P.Value |
|---|---|---|---|---|
| 0 | ILMN_1812297 | CYP26B1 | cytochrome P450 family 26 subfamily B member 1 | 2.887204 | 0.000011 |
| 1 | ILMN_2392803 | COL11A1 | collagen type XI alpha 1 chain | 2.587258 | 0.000047 |
| 2 | ILMN_1730612 | DBNDD2 | dysbindin domain containing 2 | -1.892913 | 0.000077 |
| 3 | ILMN_1780349 | TPR | translocated promoter region, nuclear basket p... | 2.618084 | 0.000082 |
| 4 | ILMN_1677636 | COMP | cartilage oligomeric matrix protein | 2.890289 | 0.000088 |

```
print(expression.head())
annotation = pd.read_csv('annotation.csv')
print(annotation.head())
merged_table = pd.merge(annotation, expression, on = 'ID')
merged_table.head()
```

Output:

```
ID logFC P.Value
0 ILMN_1812297 2.887204 0.000011
1 ILMN_2392803 2.587258 0.000047
2 ILMN_1730612 -1.892913 0.000077
3 ILMN_1780349 2.618084 0.000082
4 ILMN_1677636 2.890289 0.000088
ID Gene.symbol Gene.title
0 ILMN_1812297 CYP26B1 cytochrome P450 family 26 subfamily B member 1
1 ILMN_2392803 COL11A1 collagen type XI alpha 1 chain
2 ILMN_1730612 DBNDD2 dysbindin domain containing 2
3 ILMN_1780349 TPR translocated promoter region, nuclear basket
4 ILMN_1677636 COMP cartilage oligomeric matrix protein
```

我们以 CSV 格式提供了两个表格文件，并将它们分别标记为 `expression.csv` 和 `annotation.csv`，即表达文件和注释文件。这些文件首先被加载为数据框，我们使用 `.head()` 方法来显示文件的结构。`pd.merge()` 将两个数据框作为参数，并接受一个 `on` 参数，该参数取两个文件中共同的列名，然后根据两个文件的键（即共同）列映射数据来合并这两个文件。最后，使用 `.head()` 方法生成结果数据框（表 4.8）。我们可以看到，ID 与基因符号、名称和表达值进行了映射。

本章的目标是讨论 NumPy 和 Pandas 的基本概念，以便读者熟悉这些术语及其应用。下一章包含许多彩色图像，因为它涉及数据可视化。

### 练习

- 1. 为什么对于多维数组，NumPy 比 Python 的嵌套列表更受青睐？
- 2. 使用 NumPy 生成两个形状分别为 (100 × 6) 和 (6 × 1) 的数组，其中的随机数从标准正态分布中采样。
- 3. 对生成的数组执行矩阵运算，如转置和乘法。
- 4. 对形状为 (100 × 6) 的数组应用简单的统计操作。
- 5. 导入 `pandas` 并打开补充文件中提供的 `heart.csv` 文件。
- 6. 检查上述数据框的头部并获取列名。
- 7. 选择列，并使用 `.mean()` 函数计算每一列的平均值。
- 8. 在数据框上使用 `iloc[]` 选择除最后一列之外的所有列。
- 9. 第二列（即名为 `sex` 的列）中，“1”表示男性，“0”表示女性。使用 apply 方法将映射更改为“1”代表“male”，“0”代表“female”。

# 5
## 用于数据可视化的 Python

### 简介

“数据科学”是当今高通量生物学时代的一个流行词。当我们谈论数据科学时，我们处理海量数据并从中获得对生物学发现的见解。到目前为止，我们已经学习了如何处理大型数据集以及如何在这些数据集上进行高效计算。数据可视化是另一种从数据中获取见解的方式，它通过使用图形（例如散点图、直方图等）、地图或图表等元素进行可视化，从而通过识别局部趋势或模式、形成聚类、定位异常值等来理解数据中的复杂性。数据可视化是加载数据后查看值分布的初步步骤。清理数据、检查数据质量、进行探索性数据分析以及呈现数据和结果是数据科学家在对数据应用任何机器学习或统计模型之前需要完成的一些必要任务。在本章中，我们将介绍 Python 的一个主要数据可视化库，称为 `Matplotlib`，并绘制一些基本图形。接下来，我们将浏览一个名为 `Seaborn` 的库，它提供了一个高级接口，用于绘制美观且信息丰富的统计图形。最后，我们将学习交互式和地理数据绘图。

### Matplotlib

Matplotlib 是 Python 社区中最流行的绘图库。它让我们能够控制图形或绘图的几乎所有方面。它的设计类似于 Matlab，后者是另一种具有自己图形绘制能力的编程语言。本节的主要目标是学习使用 Matplotlib 进行绘图的基础知识。如果我们有 Anaconda 发行版，那么我们默认已经安装了 Matplotlib，否则我们需要使用 `pip` 安装程序来安装它。Matplotlib 被导入为 `plt`，类似于 NumPy 的 `np` 和 pandas 的 `pd`。要在 Jupyter Notebook 中查看图形，我们必须在笔记本中使用 Jupyter 函数 `%matplotlib inline`。本章的笔记本可以在补充文件中找到，标记为 `Python for Data Visualization5.ipnyb`。

首先，我们需要拥有数据才能对其进行可视化。在这个例子中，我们有两个细胞系的细胞生长率数据，分别由 `bg01` 和 `wa07` 表示。数据包含在六天内观察到的细胞计数的倍数变化。这是一个数据示例，我们将把它创建为一个数字列表，如下所示：

```
Code:
bg01 = [0.00,26.70,69.89,176.14,448.30,590.91]
wa07 = [0.00,21.88,126.56,438.28,706.25,840.63]
days = [1,2,3,4,5,6]
```

创建 Matplotlib 绘图有两种方式——函数式方法和面向对象的方法。函数式方法相当直接和简单，所以我们首先学习它。

#### Matplotlib 函数式方法

代码：

```python
plt.plot(days, bg01, 'k') # 'k' 代表黑色
plt.xlabel('Days post plating')
plt.ylabel('Fold Change')
plt.title('BG01 Growth curve')
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_104_0.png)

图 5.1 简单的 Matplotlib 输出。

`plt.plot()` 函数接受多个参数，例如 "X" 和 "Y" 值，我们可以为 X 和 Y 变量提供列表以及 NumPy 数组。在这个例子中，我们在 X 轴上展示了 "days"，在 Y 轴上展示了 "bg01"。我们可以提供的另一个变量是颜色，这里我们传递了 "k"，它代表黑色（图 5.1）。我们将在本节后面详细讨论颜色、设计和样式。接下来，我们使用轴标签函数为坐标轴命名，并使用 `plt.title()` 函数为绘图添加标题。最后，`plt.show()` 将显示最终的绘图。我们观察到，可以使用 Matplotlib 的不同函数为绘图添加各种特征。最后，我们必须应用 `.show()` 函数来确定结果。这就是 Matplotlib 函数式方法的主要关键。

根据我们的需求，可以使用一个名为 `.subplot` 的函数在同一个画布上绘制两个图。

代码：

```python
##### plt.subplot(nrows, ncols, plot_number)
plt.subplot(1,2,1)
plt.plot(days, bg01, 'k--')
plt.ylabel('Fold Change')
plt.title('BG01 Growth curve') # 关于颜色和线条选项的更多信息稍后介绍
plt.subplot(1,2,2)
plt.plot(days, wa07, 'k*-')
plt.ylabel('Fold Change')
plt.title('WA07 Growth curve')
plt.tight_layout()
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_105_0.png)

`.subplot` 接受三个参数 - 行数、列数和绘图编号。我们可以将其理解为根据行数和列数来划分画布。如果我们希望将画布水平分成两部分，那么我们有一行两列（图 5.2）。因此，输入 `.subplot(1,2,1)` 指示它在具有一行两列的画布上执行操作 - 选择编号为 1 的绘图，即从左边数第一个。类似的参数 `(1,2,2)` 意味着从单行双列的画布中选择第二个绘图。选择绘图后，我们可以使用函数来绘制数据 - 例如添加标签 - 然后选择其他绘图。在上面的例子中，我们自定义了线条样式以显示差异（例如 `--` 和 `*-`）。此外，我们也可以更改颜色。

### Matplotlib 面向对象方法

我们已经学习了用于绘制图形的函数式方法。现在我们将学习面向对象方法。面向对象方法比函数式方法提供了更多的灵活性，并且效果更好。此外，它是使用 Matplotlib 最推荐和最可取的方式。

面向对象方法的思想是，首先，我们将创建一个空白的图形对象并将其命名为 "fig"，然后我们将向该图形对象添加诸如坐标轴、绘图数据、标签、标题和其他特征。

代码：

```python
#### 创建图形（空白空间）
fig = plt.figure()
#### 向图形添加一组坐标轴
axes = fig.add_axes([0.1, 0.1, 0.8, 0.8])
##### left, bottom, width, height (范围 0 到 1)
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_106_0.png)

图 5.3 使用 Matplotlib 面向对象方法创建带有坐标轴的空白图形。

第一条语句 `fig=plt.figure()` 创建了一个空白空间或一个虚拟画布 - 这是一个图形对象。在第二条语句中，`fig.add_axes()` 方法考虑了四个参数，这些参数在 0 到 1 之间，并定义了绘图所需空间的百分比/比例，或者我们想要绘制坐标轴的位置。在这个例子中（图 5.3），我们分别传递了 `[0.1, 0.1, 0.8, 0.8]` 作为 left、bottom、width 和 height。读者可以在提供的笔记本中尝试这些数字，以更清楚地了解其功能。接下来，我们将向此坐标轴对象添加属性，例如绘图、图例和绘图标题。

代码：

```python
#### 创建图形（空白空间）
fig = plt.figure()
axes = fig.add_axes([0.1, 0.1, 0.8, 0.8])
#### 向图形添加一组坐标轴
axes.plot(days, bg01, 'k')
axes.set_xlabel('Days post plating')
axes.set_ylabel('Fold Change')
axes.set_title('BG01 Growth curve')
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_107_0.png)

图 5.4 向坐标轴对象添加绘图和其他属性。

在创建带有坐标轴的空白图形之后，`.plot()` 方法将使用给定的 x 和 y 坐标列表绘制图形。标签和标题是使用 `.set_xlabel`、`.set_ylabel` 和 `set_title` 方法添加的。上面的结果（图 5.4）与图 5.1 相同，图 5.1 使用的是函数式方法。让我们学习如何在面向对象方法中使用 `.subplots()`。

代码：

```python
fig, axes = plt.subplots(nrows = 1, ncols=2)
print(axes)
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_107_1.png)

图 5.5 调用 `plt.subplots()` 将返回一个图形对象和坐标轴对象。

```
[<matplotlib.axes._subplots.AxesSubplot object at 0x000001D58ECD66A0>
<matplotlib.axes._subplots.AxesSubplot object at 0x000001D58ED30FD0>]
```

我们可以观察到 `plt.subplots()` 接受参数，用于将画布分割成指定的行数和列数（图 5.5）。它返回两个对象，其中一个是图形对象，另一个是我们创建的绘图数量。打印 `axes` 对象显示其中有两个绘图，我们可以通过索引来获取这些绘图，以便向它们添加数据和属性（图 5.6）。

代码：

```python
fig, axes = plt.subplots(nrows = 1, ncols=2)
axes[0].plot(days, bg01, 'k--')
axes[0].set_xlabel('Days')
axes[0].set_ylabel('Cell Count')
axes[0].set_title('Growth Curve of BG01')
axes[1].plot(days, wa07, 'k*-')
axes[1].set_xlabel('Days')
axes[1].set_ylabel('Cell Count')
axes[1].set_title('Growth Curve of WA07')
#### 显示图形对象
fig.tight_layout()
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_108_0.png)

图 5.6 向子图添加数据和属性。

使用索引选择绘图，并在绘图上绘制 x 和 y 值列表。同样，标签和标题也以类似的方式添加。

### 分辨率和保存图形

通过指定图形尺寸、宽高比和 DPI，Matplotlib 允许使用 `figsize` 和 `dpi` 参数更灵活地构建自定义绘图。`figsize` 是一个以英寸为单位的元组，表示图形的宽度和高度，而 dpi 是每英寸点数 - 这也是分辨率的单位。由于我们在前面的例子中没有提到 `figsize` 和 `dpi`，Matplotlib 使用了其默认值。

```python
fig = plt.figure(figsize = (2,3), dpi=100)
axes = fig.add_axes([0.1, 0.1, 0.8, 0.8])
plt.show()
fig = plt.figure(figsize = (3,2), dpi=100)
axes = fig.add_axes([0.1, 0.1, 0.8, 0.8])
plt.show()
```

![](img/4e70e3dd368f8cba26a870b933696bfa_109_0.png)

我们有两个不同尺寸的图形。在初始化子图对象时，通过传递相同的参数 - 即 `figsize` 和 `dpi` 到 `.subplots()` - 也可以完成同样的操作。因此，我们可以生成在尺寸和分辨率方面都高质量的绘图（图 5.7）。Matplotlib 具有使用 `fig.savefig()` 方法将这些绘图保存为多种格式（如 PNG、JPG、SVG、PDF 等）的功能。

```python
#### 保存图形
fig.savefig("filename.png")
fig.savefig("filename.png", dpi = 200)
```

在创建绘图后附加此方法将把图形保存为所需的格式。我们必须指定文件名以及格式，如 "filename.png"。文件将以 ".png" 格式保存在当前工作目录中。我们也可以在这里使用 `dpi` 参数（dpi = 200）来保存高分辨率图形。

### 图例

图形图例描述了图形 Y 轴中数据的详细信息。图形图例通常出现在图形一侧的方框中。当我们绘制两种或更多类型的数据以进行比较或说明不同结果时，需要图例。该方框包含每种颜色的小片段以及每种颜色含义的简要说明，以便观察者能够理解图表中颜色和形状相对于我们数据的含义。图形图例一直是任何图形报告的重要组成部分。让我们练习如何向绘图添加图例并自定义其位置（图 5.8）。

代码：

```python
fig = plt.figure()
#### 向图形添加一组坐标轴
axes = fig.add_axes([0.1, 0.1, 0.8, 0.8])
#### 在该组坐标轴上绘图
axes.plot(days, bg01, label = 'BG01')
axes.plot(days, wa07, label = 'WA07')
axes.set_xlabel('Days post plating')
axes.set_ylabel('Fold Change')
axes.set_title('Growth curve')
axes.legend(loc = 0)
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_110_0.png)

图 5.8 向图形添加图例。

要设置图例，我们需要在绘制数据或操作 `axes.plot()` 时使用 “label” 参数。标签是我们希望在图例中显示的数据描述。接下来，添加语句 `axes.legend()` 将把图例定位在图中。此方法接受一个名为 “loc” 的参数，用于控制图例在图中的位置。它也可以接受位置字符串作为参数，如表 5.1 所示。

**表 5.1**
用于 `axes.legend()` 方法 “loc” 参数的位置字符串及其对应整数

| 位置字符串 | 位置代码 |
| :--- | :--- |
| 'best' | 0 |
| 'upper right' | 1 |
| 'upper left' | 2 |
| 'lower left' | 3 |
| 'lower right' | 4 |
| 'right' | 5 |
| 'center left' | 6 |
| 'center right' | 7 |
| 'lower center' | 8 |
| 'upper center' | 9 |
| 'center' | 10 |

这些字符串具有其字面含义，除了 “best” 或代码 “0”，它帮助图例方法将图例框放置在图中的最佳位置，使其没有或只有最小的重叠。在这个例子中，我们可以注意到图形是有颜色的，这是 Matplotlib 中的默认情况，我们没有选择黑色（即 “k”）颜色。在下一节中，我们将进一步详细讨论这一点。

### 图表外观的自定义

Matplotlib 在自定义图表外观方面为我们提供了极大的灵活性。我们可以自定义线条的颜色、线型、线宽、透明度等。我们将从线条颜色开始（图 5.9）。

```python
import numpy as np
fig = plt.figure()
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_xlabel('X axis') # 注意使用 set_ 开头的方法
ax.set_ylabel('Y axis')
a = np.array([0,1,2,3,4,5,6])
ax.plot(a, a**2, color = "black")
ax.plot(a, a*2, color = "#F60707") # RGB 十六进制代码
ax.plot(a, a + 3, color = "#0723F6", alpha=0.5) # 半透明
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_112_0.png)

**图 5.9** 自定义线条颜色。

`.plot()` 方法接受一个名为 `color` 的参数。我们可以使用单个字符的字符串、颜色名称或颜色十六进制代码。我们可以使用以下字符串和字符在 Matplotlib 中定义颜色（表 5.2）。

**表 5.2** Matplotlib 中可用颜色的缩写

| 字符 | 颜色 |
|---|---|
| “b” | 蓝色 |
| “g” | 绿色 |
| “r” | 红色 |
| “c” | 青色 |
| “m” | 品红色 |
| “y” | 黄色 |
| “k” | 黑色 |
| “w” | 白色 |

我们也可以使用 RGB 十六进制代码，例如 “#F60707”，这让我们可以更灵活地选择几乎任何颜色。绘图方法接受另一个名为 “alpha” 的参数，它表示线条的透明度，可以在 0 到 1 之间，其中 0 表示 100% 透明，1 表示完全不透明。

Matplotlib 有多种线条样式选项——实线、虚线等（图 5.10）。

```python
### 线条和标记样式
x=np.array([1,2,3,4,5,6])
fig, ax = plt.subplots(figsize=(8,4))
ax.set_xlabel('X axis')
ax.set_ylabel('Y axis')
ax.plot(x, x+1, color="red", linewidth=0.25)
ax.plot(x, x+2, color="red", linewidth=2.00)
#### 可能的 linestyle 选项 '-', '--', '-.', ':', 'steps'
ax.plot(x, x+5, color="green", lw=3, linestyle='-')
ax.plot(x, x+6, color="green", lw=3, ls=':')
#### 可能的 marker 符号: marker = '+'
ax.plot(x, x+12, color="blue", lw=3, ls='-', marker='+')
#### marker 大小和颜色
ax.plot(x, x+15, color="blue", lw=1, ls='-', marker='o', markersize=8, markerfacecolor='yellow')
plt.show()
```

**输出：**

![](img/4e70e3dd368f8cba26a870b933696bfa_113_0.png)

**图 5.10** 线条和标记样式的图表自定义。

下面列出了一些 `plot()` 方法接受的用于自定义线条样式、线宽和标记样式的参数（表 5.3）。标记是给定数据的坐标——例如，图上的 x 和 y 点。上面的示例代码展示了这些参数在绘图中的使用。

**表 5.3**
线条样式参数

| 样式参数 | 输入类型 |
| :--- | :--- |
| linestyle 或 ls | {'-', '--', '-.', ':', " ", (offset, on-off-seq),...} |
| linewidth 或 lw | 浮点数 |
| Marker | 标记样式 |
| markeredgecolor 或 mec | 颜色 |
| markeredgewidth 或 mew | 浮点数 |
| markerfacecolor 或 mfc | 颜色 |
| markerfacecoloralt 或 mfccalt | 颜色 |
| markersize 或 ms | 浮点数 |

既然我们已经掌握了构建和自定义线条图的足够信息，我们现在将重点关注其他一些特殊类型的图表——例如散点图、直方图、箱线图等。这些图表类型大多在 Seaborn 可视化库中使用，这是进行统计绘图更可取的方式。

### 散点图

散点图是最简单的图表类型，其中数据点根据其垂直和水平坐标在图表中标记。`plt.scatter()` 方法生成散点图，它使用 x 和 y 变量作为参数，以及可选的标记样式（图 5.11）。

```python
plt.scatter(days,bg01)
plt.xlabel('Days')
plt.ylabel('Cell Count')
plt.title('Growth Curve of BG01')
```

![](img/4e70e3dd368f8cba26a870b933696bfa_114_0.png)

**图 5.11** 使用 Matplotlib 绘制的散点图。

### 直方图

直方图提供了特定值范围内数据点的数量，用于数值数据的视觉解释。这样的值范围被称为组或箱。特定箱的条形高度就是其大小。直方图在可视化数据的分布和信息方面具有重要的统计应用。为了可视化数据，让我们加载上一章的糖尿病数据集（表 5.4）。

```python
import pandas as pd
df = pd.read_csv('datasets.csv')
df.head()
```

**表 5.4**
糖尿病数据集

| Pregnancies | Glucose | Blood Pressure | Skin Thickness | Insulin | BMI | Diabetes Pedigree Function | Age | Outcome |
|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

现在，我们将使用 `plt.hist()` 方法可视化观察值中血糖的分布。

```python
glucose = df['Glucose']
plt.xlabel('Blood Glucose Level')
plt.ylabel('Observations')
plt.title('Distribution of Blood Glucose Level')
plt.hist(glucose)
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_115_0.png)

**图 5.12** 使用 Matplotlib 绘制的直方图。

直方图显示，根据数据，包含 100 作为血糖水平的箱是最常见的（图 5.12）。

### 箱线图

箱线图包含数据的五个关键描述——具体来说，是最低值、下四分位数、中位数、上四分位数和最高值。它们可用于发现异常观察值（如离群值），以及比较两个或多个分布。箱线图有时也称为须线图。

```python
diabetic = df[df['Outcome']==1]['Glucose']
non_diabetic = df[df['Outcome']==0]['Glucose']
plt.boxplot([diabetic,non_diabetic], labels = ['Diabetic','Non-Diabetic'])
plt.ylabel('Blood Glucose Level')
plt.show()
```

![](img/4e70e3dd368f8cba26a870b933696bfa_116_0.png)

在上面的例子中，我们使用 `plt.boxplot()` 方法比较了糖尿病与非糖尿病观察值的血糖水平分布（图 5.13）。此方法将观察值列表作为输入。我们还可以传递可选参数——例如标签列表——以及其他样式参数。从图中我们可以解释，糖尿病观察值的血糖水平高于非糖尿病观察值。通过这种方式，我们可以绘制不同条件下的分布并进行视觉比较。

最后，我们现在掌握了足够的信息来实现 Matplotlib 画廊页面中的几乎所有示例。

### Seaborn

Seaborn 是一个数据可视化包，用于创建吸引人且详细的统计图，与 Matplotlib 相比，它需要更少的代码行。Seaborn 具有漂亮的默认样式，并且设计为与 Pandas 和 NumPy 库良好协作。与 Matplotlib 类似，Seaborn 网站也托管一个画廊页面，其中可以看到各种统计图示例及其实现。在本节中，我们将介绍一些统计图和 Seaborn 的工作界面。Seaborn 可以使用“pip”或“conda”安装程序。Seaborn 以“sns”导入，并且需要使用魔术函数“%matplotlib inline”才能在 Jupyter Notebook 中查看绘图，因为该包基于 Matplotlib。

在绘图之前，我们需要加载数据。Seaborn 提供了一些示例数据集。其中，我们将使用“iris”和“penguin”数据集。“iris”数据集包含三组，每组 50 个案例，每个案例对应一种鸢尾花类型。对于每个植物观测值，提供了诸如花萼长度、花萼宽度、花瓣长度和花瓣宽度等特征。“penguin”数据集中包含了 344 只企鹅的数据。这些企鹅来自南极洲帕尔默群岛的三个不同岛屿，共有三个不同的物种。每个案例的观测值包括企鹅长度、喙深度、鳍状肢长度、体重和性别。所有数据集默认加载为 Pandas 数据框。让我们首先加载“iris”数据集。

```python
import seaborn as sns
import pandas as pd
iris = sns.load_dataset('iris')
iris.head()
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

以下是 iris 数据集的外观。

### 分布图

通常，有两种类型的图用于可视化数据分布。第一种是直方图，我们已经讨论过；第二种是核密度估计（kde）。Seaborn 包的“sns.distplot()”方法允许我们绘制这些分布图。“sns.distplot()”使用了许多参数，其中传递数据是必需的，其他重要参数包括“kde”和“hist”。它们接受布尔类型数据，用于绘制其中一种或两种图。如果我们查看“distplot()”方法的文档，可以找到自定义图形的参数。

```python
#直方图和kde
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(8,4))
axes_0 = sns.distplot(iris['sepal_length'], kde=True,
                      hist=True, color='black', bins=8, ax=axes[0])
axes_0.set_title('Sepal length distribution with 8 bins')
axes_1 = sns.distplot(iris['sepal_length'], kde=True,
                      hist=True, color='black', bins=9, ax=axes[1])
axes_1.set_title('Sepal length distribution with 9 bins')
plt.tight_layout()
plt.show()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_118_0.png)

![](img/4e70e3dd368f8cba26a870b933696bfa_118_1.png)

图 5.14 使用 Seaborn 绘制的分布图。

在上面的例子中，我们尝试可视化所有类型鸢尾花的花萼长度分布。核密度估计图显示了变量在连续区间上的分布，而直方图则说明了在称为“箱”的离散区间上的分布。因此，箱的移动会对图表产生影响，而 kde 不依赖于箱，对于数据分布保持不变——如图 5.14 所示。因此，kde 是数据分布的更好表示。密度图的峰值有助于显示分布在范围内的值。

### 联合图

散点图最适合用于可视化两个变量之间的相关性。另一方面，Seaborn 的联合图方法允许我们绘制散点图，同时在各自的轴上显示每个变量的分布（图 5.15）。

代码：

```python
sns.jointplot(x = 'petal_length', y = 'petal_width',
             data = iris, kind='scatter', color='black')
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_119_0.png)

图 5.15 散点图和轴直方图的联合图。

“jointplot()”方法在同一图形中绘制多变量和单变量图的组合，其中多变量图是散点图，单变量图是绘制在轴上的变量分布（即轴直方图）。参数“x”和“y”是变量，在本例中，它们是 iris 数据集中的列名“petal_length”和“petal_width”，因此参数“data”将相应地为“iris”。“kind”参数接受诸如“scatter”、“reg”、“resid”、“kde”和“hex”等参数，用于相应类型的图形。在上图中，我们可以观察到变量花瓣长度和花瓣宽度呈正相关。现在，我们将在“type”参数中输入“reg”，这将给我们一个回归图，类似于散点图，但 Seaborn 实际上会在此绘制一条回归线。就机器学习主题而言，我们尚未实际讨论线性回归。然而，稍后当我们接近本书机器学习部分的主题时，我们将探讨这条线实际上是如何构建的。尽管如此，本质上，这仅显示了几乎像线性匹配的散点数据，我们实际上可以看到它们的线性关系。

代码：

```python
sns.jointplot(x = 'petal_length', y = 'petal_width',
              data = iris,kind='reg',color='black')
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_120_0.png)

**图 5.16** 回归图。

在图 5.16 中，我们可以看到最能拟合数据的估计线。此外，该图还提供了变量分布的密度估计，也称为 KDE 图。回归线的斜率为正；因此，它们可以被视为正相关。

### 配对图

联合图允许我们观察两个变量之间的关系。类似于联合图，我们在 Seaborn 中有一个称为配对图的方法。配对图本质上将绘制整个数据框中数值列的成对关系。它基本上在所有数值列之间绘制联合图，这使得我们的工作比多次使用联合图方便得多。我们现在将应用本章前面讨论过的企鹅数据集。让我们加载数据集并开始编码（表 5.5）。

```python
import pandas as pd
penguins = sns.load_dataset('penguins')
penguins.head()
```

输出：

#### 表 5.5

示例数据集 – 企鹅

| Species | Island | culmen_length_mm | culmen_depth_mm | flipper_length_mm | body_mass_g | sex |
|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 18.7 | 181.0 | 3750.0 | MALE |
| 1 | Adelie | Torgersen | 39.5 | 17.4 | 186.0 | 3800.0 | FEMALE |
| 2 | Adelie | Torgersen | 40.3 | 18.0 | 195.0 | 3250.0 | FEMALE |
| 3 | Adelie | Torgersen | NaN | NaN | NaN | NaN | NaN |
| 4 | Adelie | Torgersen | 36.7 | 19.3 | 193.0 | 3450.0 | FEMALE |

如前所述，企鹅数据框包含七列，如上所示。head 数据框显示了具有“NaN”值的列，这意味着这些值不存在，因此不需要用于绘图。因此，我们将使用 Pandas 数据框的“dropna()”方法删除这些“NaN”值。这将消除具有“NaN”值的行。应用此方法后，我们的数据现在可以用于分析。

“sns.pairplot()”方法使用数据框作为必需参数。在本例中，它是企鹅。

代码：

```python
sns.pairplot(penguins)
```

输出：

仅用一行语句，我们就获得了所有数值列之间的这些相关图。绘制此图需要一些时间，具体取决于数据框中数值列的数量。在图 5.17 中，我们可以观察到几乎所有变量都显示出一些相关性。其中，“flipper length”和“body mass”似乎是最正相关的。我们可以通过分配分类变量（如“species”或“sex”）向图形添加更多信息，这可以通过使用称为“hue”的参数来实现。“Hue”将根据类别为数据点着色。让我们执行此操作。

### 条形图

条形图用于比较分类或离散变量或特征。正如我们在前一章所学，分类变量是离散值，通常具有固定数量的值，且没有内部排序。这些也被称为名义变量。在条形图中，矩形条显示了变量在其各自类别中的集中趋势，例如均值、中位数、众数等。

代码：

```
fig, axes = plt.subplots(nrows=2, ncols=1,figsize=(5,8))
sns.barplot(x='culmen_length_mm',y='sex',
           data=penguins,ax=axes[0])
import numpy as np
sns.barplot(x='culmen_length_mm',y='sex',
           data=penguins,estimator=np.std,ax=axes[1])
```

输出：

(a)

![](img/4e70e3dd368f8cba26a870b933696bfa_124_0.png)

(b)

![](img/4e70e3dd368f8cba26a870b933696bfa_124_1.png)

图 5.19 条形图示例：(a) 显示作为集中趋势的均值（默认），以及 (b) 使用标准差作为估计量。

在上面的例子中，我们通过绘制两个图表来划分画布。方法“sns.barplot()”接受 x 和 y 变量。这里的分类变量是性别，它将雄性和雌性作为其两个类别，并在 y 轴上表示。x 轴描述喙长，集中趋势或估计量（即比较的基础）是均值，这在条形图方法中是默认设置。

图 5.19a 表明，雄性喙的平均长度比雌性喙的长度要长。我们可以通过在“estimator”参数中使用函数或方法来改变估计量度量，如第二个图所示，其中 NumPy 标准差方法作为估计量传入。图 5.19b 说明雄性喙的长度比雌性喙具有更大的标准差。我们可以将物种设置为 y 轴，以查看不同物种间喙长的差异。

### 箱线图

箱线图及其用途在 Matplotlib 部分已经讨论过。在本节中，我们讨论 Seaborn 的箱线图方法。示例如下：

```
fig, axes = plt.subplots(nrows=1, ncols=2,figsize=(10,4))
sns.boxplot(x='culmen_length_mm',y='sex',
           data=penguins,ax=axes[0])
sns.boxplot(x='culmen_length_mm',y='sex',
           data=penguins, hue = 'species', palette="coolwarm",ax=axes[1])
fig.tight_layout()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_125_0.png)

图 5.20 Seaborn 箱线图方法：(a) 简单箱线图，以及 (b) 带有色调和着色的更具信息量的箱线图。

图 5.20a 显示了具有默认样式参数的箱线图。在这个例子中，x 是喙长，y 轴的类别是性别，这为我们提供了与条形图相同的见解，以及额外的信息，如分位数和变量的分布。在图 5.20b 中，我们在色调参数中指定了一个特定的物种。因此，图表显示了更多关于喙长变量相对于性别和物种的模式信息。阿德利企鹅的喙长与其他两个物种相比相对较小。我们还引入了一个名为调色板的样式参数，其中我们指定了“coolwarm”作为输入，这极大地改变了 Seaborn 的默认颜色主题。颜色是绘图时非常重要的元素，因为如果策略性地使用，它们可以揭示数据中隐藏的模式。Seaborn 有各种对比色主题，称为调色板，这样我们就不必过于关注图表的着色方面。“Coolwarm”是最常用的调色板之一。其他有趣的调色板，如“colorblind”（颜色对色盲友好）等，可以在其文档中找到。我们也可以通过使用“sns.set_palette()”方法并在绘图语句之前传递所需的调色板来设置 Seaborn 图表中的调色板。

### 小提琴图

小提琴图类似于箱线图，但它不是显示均值、中位数和分位数，而是显示核密度估计，或者具体来说，是变量在线两侧的分布，该线表示变量的范围。

```
fig, axes = plt.subplots(nrows=1, ncols=3,figsize=(12,4))
sns.violinplot(x='culmen_length_mm',y='species',
              data=penguins,ax=axes[0])
sns.violinplot(x='culmen_length_mm',y='species',
              data=penguins, hue = 'sex',ax=axes[1])
sns.violinplot(x='culmen_length_mm',y='species',
              data=penguins, hue ='sex',split=True,ax=axes[2])
fig.tight_layout()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_126_0.png)

图 5.21 展示了小提琴图的三种自定义方式。图 5.21a 显示了具有默认设置的小提琴图。在图 5.21b 中，“sex”被配置为色调参数，因此图表根据次要类别被分开。现在，物种是主要类别，性别是次要类别。结果，每个物种的小提琴图被分成六个类别并彼此相邻放置。小提琴图的一个有趣方面是它有两个半部分，显示完全相同的分布，并占据两倍的空间。因此，与其将两个小提琴图并排放置，我们可以包含一个半部分显示雄性的分布，另一个半部分显示每个物种雌性的分布。我们可以通过传递“split”等于“true”作为参数来实现这一点，然后在分割分布的过程中，我们能够产生更多信息（图 5.21c）。现在，我们可以直接比较基于两个类别的分布，以及 x 轴上各组之间的比较。

### 热力图

热力图是使用颜色强度的二维矩阵可视化图表。热力图对于二维事件大小的图形表示非常有用。它有助于在实时分析中发现趋势，并提供对现象的深入见解。热力图的两个轴都应具有数值。热力图的应用在于计算相关矩阵后，可视化各种数值变量之间的相关性。热力图也用于可视化基因表达数据（类似于微阵列或 RNA-seq 分析）中的基因表达变化。

为了构建热力图，我们将计算相关矩阵。相关矩阵是变量间相关系数的矩阵。系数可以在 -1 到 1 之间，其中 -1 表示负相关或反相关，而 1 表示正相关，0 表示变量之间没有相关性。

```
penguins.corr()
```

表 5.6
企鹅数据的相关矩阵

| | culmen_length_mm | culmen_depth_mm | flipper_length_mm | body_mass_g |
|---|---|---|---|---|
| culmen_length_mm | 1.000000 | -0.228626 | 0.653096 | 0.589451 |
| culmen_depth_mm | -0.228626 | 1.000000 | -0.577792 | -0.472016 |
| flipper_length_mm | 0.653096 | -0.577792 | 1.000000 | 0.872979 |
| body_mass_g | 0.589451 | -0.472016 | 0.872979 | 1.000000 |

对于数据框，只需一条语句即可计算相关矩阵，表 5.6 显示了变量间的相关系数矩阵。接下来，我们将绘制此相关矩阵的热力图（图 5.22）。

```
sns.heatmap(penguins.corr(), annot=True,
            cmap='coolwarm', linewidth=1, linecolor='white')
```

![](img/4e70e3dd368f8cba26a870b933696bfa_127_0.png)

图 5.22 企鹅数据集相关矩阵的热力图。

Seaborn的“heatmap()”函数接受多个参数，其中数据矩阵是必需的，其他参数则用于添加注释（即显示在单元格内的数值）。还存在一些样式参数，例如`cmap`、`linewidth`和`linecolor`等，其中“cmap”是Matplotlib的颜色主题，类似于Seaborn中的调色板。由于Seaborn基于Matplotlib，因此它支持Matplotlib的颜色主题。“linewidth”和“linecolor”用于设置单元格边框的样式。

### 聚类热力图

通常，聚类热力图是在具有相似尺度的变量上创建的。当变量具有不同的尺度时，首先需要对数据矩阵进行标准归一化以进行缩放。行的顺序是通过对行进行层次分析来确定的。相似的行倾向于在图中彼此相邻放置。列的顺序同样如此确定。

```python
sns.clustermap(penguins.corr(),annot=True,
               cmap='coolwarm',linewidth=1,linecolor='white')
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_128_0.png)

图5.23 使用Seaborn企鹅数据集相关矩阵的聚类图。

“clustermap()”方法接受与“heatmap()”方法相同的参数。输出结果不同，因为聚类图对变量进行了相似性分组，如图5.23的坐标轴所示。该图清楚地表明，体重和鳍状肢长度是最相似的，这证实了本节前面获得的结果。

### 回归图

回归图显示最拟合数据的直线，可用于观察趋势，甚至用于预测未知值。Seaborn有一个“regplot()”方法用于绘制回归图，但这里我们将使用“lmplot()”方法，它是“regplot()”和FacetGrid类的组合。FacetGrid类允许我们在多个面板中分别查看变量的分布，以及它与数据集子集中多个变量之间的关系。“lmplot()”计算量更大，旨在拟合有限数据子集上的回归模型，同时提供便捷的接口。接下来是使用“lmplot()”绘制简单回归图的示例：

```python
sns.lmplot(x='culmen_length_mm', y='body_mass_g', data=penguins)
```

![](img/4e70e3dd368f8cba26a870b933696bfa_129_0.png)

如图5.24所示，最佳拟合线或回归线是沿着一些边际绘制的，这些边际通常是使用主要数据子集绘制的非最优线。这为我们提供了可容忍的边际以及最佳拟合线。“lmplot()”也可以接受`hue`作为参数（图5.25）。

```python
sns.lmplot(x='culmen_length_mm', y='body_mass_g',
           data=penguins, hue='sex')
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_130_0.png)

图5.25 将Hue作为参数的Seaborn “lmplot()”。

添加`hue`参数会在同一图表中绘制两条回归线，分别对应雄性和雌性。该图显示两条线彼此显著分离，这让我们对不同性别之间体重与喙长的关系有了一些见解。

Seaborn在创建简单且吸引人的数据可视化方面非常有用。像`palette`或`cmap`这样的参数允许多种美丽且对比鲜明的颜色主题。此外，像`hue`这样的参数通常在图表中提供更多信息。最常用的方法是`pairplot`，它提供了数值变量的总体图像。Seaborn最棒的地方在于其方法非常通用，几乎每个项目都可以在单个方法或语句行中进行配置。

### Plotly – 交互式数据可视化

Plotly是用于创建交互式图表的库，由同名公司Plotly开发。Plotly允许在网站中创建和托管交互式可视化，它还提供免费的离线托管，我们将在本节中使用。在本节中，我们将展示Plotly在Jupyter Notebook中的用法和特性，以及Pandas内置的可视化包装器。Pandas可视化方法可用于探索性数据分析。在本节中，我们将展示一个使用Pandas绘制直方图的简单示例，然后将其转换为交互式版本。本节旨在展示Plotly与Pandas结合创建交互式图表的应用。各种Pandas可视化方法可以在Pandas的可视化文档中找到。Pandas中的一些基本方法包括用于条形图的“bar”或“barh”，用于直方图的“hist”，用于箱线图的“box”，用于密度图的“kde”或“density”，用于散点图的“scatter”，用于饼图的“pie”等。

代码：

```python
penguins['body_mass_g'].hist()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_131_0.png)

图5.26 使用Pandas可视化方法绘制直方图。

以上是企鹅数据框中体重变量或列的直方图示例（图5.26）。为了使其具有交互性，我们需要使用pip安装程序安装Plotly – “pip install plotly”。接下来，我们必须将Pandas绘图后端设置为Plotly，或者指示Pandas使用Plotly来绘制图表（图5.27）。我们可以通过在Jupyter Notebook单元格中输入“pd.options.plotting.backend = "plotly"”一次来完成此操作（回想一下“%matplotlib inline”）。现在，图表将是交互式的。让我们看一些例子。

代码：

```python
import pandas as pd
pd.options.plotting.backend = "plotly"
penguins['body_mass_g'].hist()
```

输出：

![](img/4e70e3dd368f8cba26a870b933696bfa_131_1.png)

图5.27 使用Plotly作为后端的交互式直方图。

交互式绘图具有这样的特点：我们可以将鼠标悬停在图像上以查看相应的值。此外，我们还有缩放、选择区域、直接下载或保存图像文件等选项。同样，我们可以使用任何Pandas可视化方法并使其具有交互性。

在下一节中，我们将讨论使用Plotly在世界地图上绘制地理数据。

### 地理绘图

为了绘制地理数据，我们首先需要获取分布在各个国家的数据。本章补充材料中提供了一个名为“happiness_2019.csv”的“CSV”格式数据集文件。该文件包含联合国调查的2019年各国幸福指数相关变量。让我们将文件加载到Pandas数据框中，并查看文件内容。

```python
happiness = pd.read_csv('happiness_2019.csv')
happiness.head()
```

输出：

表5.7
各国幸福指数

| 总体排名 | 国家或地区 | 得分 | 人均GDP | 社会支持 | 健康预期寿命 | 生活选择自由 | 慈善捐赠 | 腐败感知 |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 芬兰 | 7.769 | 1.340 | 1.587 | 0.986 | 0.596 | 0.153 | 0.393 |
| 1 | 2 | 丹麦 | 7.600 | 1.383 | 1.573 | 0.996 | 0.592 | 0.252 | 0.410 |
| 2 | 3 | 挪威 | 7.554 | 1.488 | 1.582 | 1.028 | 0.603 | 0.271 | 0.341 |
| 3 | 4 | 冰岛 | 7.494 | 1.380 | 1.624 | 1.026 | 0.591 | 0.354 | 0.118 |
| 4 | 5 | 荷兰 | 7.488 | 1.396 | 1.522 | 0.999 | 0.557 | 0.322 | 0.298 |

数据包含许多变量（表5.7），但我们将使用“国家或地区”和“得分”在世界地图上绘制等值区域图，以检查全球的幸福指数。由于我们将使用Plotly，这也将是交互式的。

```python
import plotly.express as px
import plotly.offline as py
#创建交互式地图
py.init_notebook_mode(connected=True)
fig = px.choropleth(happiness, locations="Country or region",
                    locationmode='country names',color="Score",
                    hover_name="Country or region",width=800,height=800,
                    title='2019年全球幸福指数')
#显示图形
py.offline.iplot(fig)
```

![](img/4e70e3dd368f8cba26a870b933696bfa_133_0.png)

图 5.28 使用 Plotly 进行交互式地理绘图。

使用 Plotly 实现这一过程非常简单。我们只需在数据框中传递想要可视化的列名，即可生成图 5.28。让我们来谈谈导入的“plotly.express”和“plotly.offline”。Plotly Express 是 Plotly 的一个封装，就像 Seaborn 封装了 Matplotlib 一样。将 Plotly 作为 Pandas 的后端使得实现更加便捷。从头开始使用 Plotly 就像使用 Matplotlib，需要编写一些额外的语句才能获得交互式图表。因此，Plotly Express 提供了许多方法，使我们的任务变得像使用单行语句一样简单，类似于 Seaborn。其中一个方法是“choropleth”，用于构建交互式等值区域图或地理绘图。我们已经讨论过 Plotly 可用于托管图表或图形。此外，它有两种模式——在线和离线——其中离线模式是免费使用的。因此，导入“plotly.offline”是为了能够离线绘图。语句“py.init_notebook_mode (connected = True)”允许 Jupyter Notebook 与 Plotly 交互平台进行本地连接，这基本上是在笔记本中插入了一些 JavaScript 库，从而获得交互式输出。“choropleth”方法接受一个数据框或字典对象，“locations”参数创建国家、州或地点的名称列表，这些名称应与“locationmode”值匹配。位置模式可以通过传递 GeoJSON 文件来自定义。GeoJSON 文件包含坐标、形状和区域名称。“color”参数根据提供的颜色强度接受变量列表，在我们的示例中，这是幸福指数表的“Score”列。“hover_name”在鼠标悬停在地图上的区域时提供信息，这是一种交互方式。

这些都是构建交互式地理图表的基本要求。

在本节中，我们学习了用于数据可视化不同的库，以及用于观察数据集中模式的图表类型。之前讨论的图表适用于任何类型的探索性数据分析。要了解更多图表类型，我们可以访问 Seaborn 或 Matplotlib 的画廊页面，并且凭借本章的信息，我们已准备好使用任何实现。我们还快速了解了通过 Jupyter Notebook 实现的交互式可视化，可以通过悬停信息、缩放等方式进行交互。

从开始到结束，优秀且信息丰富的数据可视化对于任何数据科学项目都至关重要。探索性数据可视化将为我们提供有关数据的更多信息，并可能帮助用户选择有效的特征和模型。总之，数据可视化将使我们能够轻松地传达结果，并使受众易于理解。在下一章中，我们将理解数据维度、主成分分析以及在 Python 中选择特征的概念。

### 练习

- 1. 使用“a = np.arange(0,50)”创建一个 NumPy 数组，并使用 Matplotlib 函数方法绘制“a**2”对“a”的图。
- 2. 使用面向对象方法绘制相同的数组，使用“-.”和绿色线条。
- 3. 在同一画布上创建两个子图，并在各自的子图中绘制“a**2”对“a”和“a**3”对“a”。
- 4. 以 300dpi 分辨率保存上述图形。
- 5. 使用 Pandas 数据框打开随附材料中提供的“seeds_dataset.csv”。使用 Seaborn 的“jointplot()”方法绘制“lengthOfKernel”对“widthOfKernel”。
- 6. 绘制图表以查看变量之间的相关性，同时使用“seedType”作为色调。
- 7. 使用箱线图查看“perimeter”在三个变量中的分布。
- 8. 找到数据框的相关矩阵并在其上绘制聚类图。
- 9. 在安装了 Plotly 包的情况下，使用 Pandas 内置的散点图查看“lengthOfKernel”对“widthOfKernel”。
- 10. 在地理绘图中绘制“happines_2019”数据集中的“GDP per capita”，并观察该变量是否与幸福指数有任何相关性。

### 主成分分析

### 简介

数据集中特征的数量被称为其维度；随着特征数量的增加，维度数量也随之增加。随着生物技术领域高通量技术的出现——例如微阵列、RNAseq、单细胞转录组学等——正在生成高维数据集。通常，高维数据可能带来若干挑战，例如：

- 1. **第一个挑战是计算成本的增加。** 显然，特征越多，分析所需的计算能力就越大。
- 2. **第二个挑战在于高维数据的可视化。** 我们最多可以可视化三维数据，其中二维数据最易于绘制和理解。在上一章中，我们主要看到了二维可视化（即两个变量之间的关系，有时使用色调参数表示三个变量），这些仅适用于分类值。
- 3. **最后一个挑战是数据冗余。**

由高维数据引起的问题被称为维度灾难，这是数据科学界非常常用的术语。处理这个问题有两种主要方法：

- 1. **第一种是丢弃或移除一些高度相关的特征。** 然而，决定相关性截止值以从数据集中排除特征以及由此排除导致的信息损失仍然是一个挑战。
- 2. **第二种涉及特征工程。** 这是从可用特征中派生新特征的过程。因此，如果原始数据集中有“n”个特征，那么我们将在转换后的数据集中创建“d”个特征，其中“d” ≪ “n”。

一种最广泛使用的降维技术，且不会显著丢失信息，称为主成分分析（PCA）。

### 方差即信息

在统计学中，方差是衡量数据集中某个值与平均值距离的指标。它表示特定数据集中值的分散程度。让我们通过一些例子进一步理解这一点。假设我们统计 100 个人的手的数量，任务是预测遇到的下一个人的手的数量。如果没有先天残疾，那么数据的图将是一条位于 2 的直线，没有方差（图 6.1a）。现在，让我们进行另一个任务，记录 100 天的日常平均温度，然后尝试预测第二天的温度。这种数据的一个例子如图 6.1b 所示。现在，这种数据是我们希望探索和建立模型，并计算均值、中位数、范围和其他值的，因为它具有变化。因此，在进行预测时，进行预测或建立模型背后的原则是保留方差。有了这些信息，我们离 PCA 又近了一步。

![](img/4e70e3dd368f8cba26a870b933696bfa_136_0.png)

图 6.1 (a) 100 个人手数量的观察结果，以及 (b) 100 天记录的平均温度。

PCA 是一种用于减少特征数量的技术——也称为降维——而不会显著丢失信息，或者具体来说，通过保留方差。

### 数据转换

在 PCA 中，我们从原始的“n”个特征中构建“d”个特征，使我们能够保留最大方差，其中“d” < “n”。需要注意的是，“d”和“n”是互斥的，或者更准确地说，特征“d”是新的，并且不是“n”个特征的子集。

假设我们有一个具有四个特征或维度的数据集，如下所示（表 6.1）：

转换这些特征后，数据集将减少到只有两个维度。（表 6.2）：

这两个特征是四个原始特征的线性组合，例如：

```
P1 = a1f1 + a2f2 + a3f3 + a4f4
P2 = b1f1 + b2f2 + b3f3 + b4f4
```

在这个例子中，a 和 b 是特征向量，它们构成了转换矩阵“W”——这反过来将原始特征空间转换为方差最大的新空间（表 6.3）。

用矩阵表示，可以解释为：（表 6.4），

**表 6.1 数据集的原始特征**

| f1 | f2 | f3 | f4 |
|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 |
| 4.7 | 3.2 | 1.3 | 0.2 |

**表 6.2 数据集的转换后特征**

| P1 | P2 |
|---|---|
| 2.64 | -5.20 |
| 2.45 | -4.77 |

#### 表 6.3

变换矩阵 **W** 与特征向量

| | |
|---|---|
| **a₁** | **b₁** |
| **a₂** | **b₂** |
| **a₃** | **b₃** |
| **a₄** | **b₄** |

#### 表 6.4

数据 *F* 的原始特征

| | | | |
|---|---|---|---|
| *f₁* | *f₂* | *f₃* | *f₄* |

因此，*P = W * F*，或者具体来说，新特征是特征向量与原始特征的点积。

### 案例研究

图 6.2a 展示了两个具有变化的变量之间关系的示例。由于 PCA 的目标是保留最大方差，因此我们可以计算变化的方向——如图 6.2b 所示。有向线的长度对应于变化的大小。简单来说，长箭头指向方差较大的方向，短箭头指向方差较小的方向。我们知道变化是具有信息量的，因此在这个例子中，与较短的箭头相比，长箭头是一个信息量更丰富的成分。接下来，我们将整个坐标轴变换到方差的方向，并使用新坐标轴计算新的坐标。因此，我们将生成保留了方差的新特征值。这些新坐标被称为原始坐标的变换版本，为了计算这些新坐标，我们需要一个变换矩阵，如上所示。这个变换矩阵由特征向量和特征值组成。特征向量是变化的方向（即坐标轴），特征值是变化的大小，用于绘制坐标。在图 6.2c 中，我们可以观察到数据在 *P₁* 方向上的最大分布，以及在 *P₂* 方向上的少量变化，因此这里我们可以只使用包含最大信息且由 *F₁* 和 *F₂* 组成的 *P₁* 值——从而将维度从二维降低到一维。这种降维的概念可以应用于任意维度。

现在，我们将使用 Python 及其可视化工具逐步研究 PCA。我们将使用鸢尾花数据集作为案例研究。让我们加载所需的库和鸢尾花数据集（表 6.5）。

### PCA 特征变换

![](img/4e70e3dd368f8cba26a870b933696bfa_137_0.png)

**图 6.2** PCA 特征变换：(a) 具有方差的两个特征之间的散点图，(b) 最大变化方向，以及 (c) 向最大变化方向变换的坐标轴。

```
Code:
import pandas as pd
import seaborn as sns
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
iris = sns.load_dataset("iris")
iris.head()
```

输出：
如第 5 章所述，鸢尾花数据集是一个包含三种鸢尾花物种的数据集，其特征为花萼长度、花萼宽度、花瓣长度和花瓣宽度。这里我们有四个特征，因此是四维数据。我们将对这四个特征应用 PCA，在保留最大方差的同时将维度从四维降低到二维。Pandas 有一个名为 “.describe()” 的方法，只需一条语句即可显示每个特征的初步统计信息。

```
Code:
iris.describe()
```

输出：
表 6.6 显示了鸢尾花数据集中每个特征的计数（或具体来说，实例数量）、平均值、标准差和分位数。

#### 表 6.5
鸢尾花数据集

| | sepal_length | sepal_width | petal_length | petal_width | Species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

#### 表 6.6
鸢尾花数据集原始特征描述

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| Count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| Mean | 5.843333 | 3.057333 | 3.758000 | 1.199333 |
| Std | 0.828066 | 0.435866 | 1.765298 | 0.762238 |
| Min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| Max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

### PCA：逐步解析

#### 特征标准化

在表 6.6 中，我们可以观察到所有四个特征的数据统计值差异很大——例如均值和标准差。这表明数据具有不同的尺度，特征需要被归一化或转换到相同的尺度。用于此目的的方法称为标准化——将数据转换到标准尺度。标准尺度是指每个特征的均值为零，标准差为一。这可以通过从每个特征的实例值中减去均值，然后除以标准差来实现。结果也称为 z 分数，数据被转换为正态分布。

```
X = iris.iloc[:,0:4]
Y = iris.iloc[:,4]
iris_std = (X-X.mean())/X.std()
iris_std = pd.concat([iris_std,Y],axis=1)
iris_std.head()
```

为了标准化特征，我们首先将特征 “X” 与标签 “Y” 分离。其次，我们从特征的各自实例中减去均值，然后除以标准差。最终获得的标准化值与标签连接以完成数据集。鸢尾花数据集标准化特征的描述如下所示（表 6.7）：

```
iris_std.describe()
```

为了查看均值几乎接近零，并且每个特征的标准差被设定为一（表 6.8）。
让我们通过可视化来查看标准化前后的数据分布和关系。

##### 表 6.7
标准化后的鸢尾花数据集

| | sepal_length | sepal_width | petal_length | petal_width | Species |
|---|---|---|---|---|---|
| 0 | -0.897674 | 1.015602 | -1.335752 | -1.311052 | setosa |
| 1 | -1.139200 | -0.131539 | -1.335752 | -1.311052 | setosa |
| 2 | -1.380727 | 0.327318 | -1.392399 | -1.311052 | setosa |
| 3 | -1.501490 | 0.097889 | -1.279104 | -1.311052 | setosa |
| 4 | -1.018437 | 1.245030 | -1.335752 | -1.311052 | setosa |

##### 表 6.8

鸢尾花数据集标准化特征描述

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| Count | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 |
| Mean | -1.515825e-15 | -1.823726e-15 | -1.515825e-15 | -8.526513e-16 |
| Std | 1.000000e+00 | 1.000000e+00 | 1.000000e+00 | 1.000000e+00 |
| Min | -1.863780e+00 | -2.425820e+00 | -1.562342e+00 | -1.442245e+00 |
| 25% | -8.976739e-01 | -5.903951e-01 | -1.222456e-00 | -1.179859e+00 |
| 50% | -5.233076e-02 | -1.315388e-01 | 3.353541e-01 | 1.320673e-01 |
| 75% | 6.722490e-01 | 5.567457e-01 | 7.602115e-01 | 7.880307e-01 |
| Max | 2.483699e+00 | 3.080455e+00 | 1.779869e+00 | 1.706379e+00 |

Code:

```
fig, axes = plt.subplots(nrows=2, ncols=2,figsize=(12,12))
axes_0= sns.distplot(iris['sepal_length'],kde = True,
                    hist=True,color='black',ax=axes[0,0])
axes_0.set_title('Sepal length distribution raw data')
axes_1 = sns.distplot(iris_std['sepal_length'],kde = True,
                    hist=True,color='black',ax=axes[0,1])
axes_1.set_title('Sepal length distribution standardize data')
axes_2 = sns.scatterplot(x='sepal_length',y='sepal_width',
                    data = iris,hue='species',s=60,ax=axes[1,0])
axes_2.set_title('Sepal length vs Sepal width raw data')
axes_3 = sns.scatterplot(x='sepal_length',y='sepal_width',
                    data = iris_std,s=60,hue='species',ax=axes[1,1])
axes_3.set_title('Sepal length vs Sepal width standardize data')
plt.tight_layout()
plt.show()
```

输出：

在图 6.3 中，左侧的图是原始数据，右侧的图是标准化后的数据。我们可以观察到数据已经以零为中心，但分布得以保留。对于散点图也可以看到同样的情况：数据以零为中心，但变化得以保留。因此，信息得以维持，但数据被缩放，现在我们可以进行数据操作。接下来，我们将探索最大方差的方向。

#### 获取特征向量和特征值

由于我们的目标是保留方差，因此我们将使用协方差矩阵来生成特征向量和特征值——具体来说，是方差的方向和大小。

Code:

```
x_std = iris_std.iloc[:,:4].values # features
y = iris_std.iloc[:,4].values # labels
cor_mat = np.corrcoef(x_std.T)
eig_vals, eig_vecs = np.linalg.eig(cor_mat)
print('Correlation Matrix \n{}'.format(cor_mat))
print('\nEigenvectors \n{}'.format(eig_vecs))
```

### 主成分分析

```python
print('\nEigenvalues \n{}'.format(eig_vals))
```

![](img/4e70e3dd368f8cba26a870b933696bfa_141_0.png)

![](img/4e70e3dd368f8cba26a870b933696bfa_141_1.png)

![](img/4e70e3dd368f8cba26a870b933696bfa_141_2.png)

![](img/4e70e3dd368f8cba26a870b933696bfa_141_3.png)

图 6.3 左侧图表为原始数据，右侧图表为标准化后的数据；坐标轴被加深以显示差异。

输出：

```
Correlation Matrix
[[ 1.         -0.11756978  0.87175378  0.81794113]
 [-0.11756978  1.         -0.4284401  -0.36612593]
 [ 0.87175378 -0.4284401   1.          0.96286543]
 [ 0.81794113 -0.36612593  0.96286543  1.        ]]

Eigenvectors
[[ 0.52106591 -0.37741762 -0.71956635  0.26128628]
 [-0.26934744 -0.92329566  0.24438178 -0.12350962]
 [ 0.5804131  -0.02449161  0.14212637 -0.80144925]
 [ 0.56485654 -0.06694199  0.63427274  0.52359713]]

Eigenvalues
[2.91849782 0.91403047 0.14675688 0.02071484]
```

在上面的代码中，我们首先分离了标准化后的特征和标签。NumPy 有一个方法 “.coef()” 用于计算相关系数——这本质上就是相关矩阵。接下来，我们使用 NumPy 的线性代数库计算了特征向量和特征值。NumPy 的线性代数库名为 “linalg”，它有一个方法 “eig()”，用于计算并返回两个矩阵——特征向量和特征值。因此，我们将相关矩阵传递给了方法 “np.linalg.eig()”。结果值被打印出来。

我们也可以执行奇异向量分解，这是另一种寻找协方差矩阵方向和大小的方法。NumPy 的线性代数库有一个名为 “svd()” 的方法，用于执行奇异向量分解。这是一种矩阵分解。

```python
u,s,v = np.linalg.svd(cor_mat)
print('Eigenvectors \n{}'.format(u))
print('\nEigenvalues \n{}'.format(s))
```

输出：
```
Eigenvectors
[[-0.52106591 -0.37741762  0.71956635  0.26128628]
 [ 0.26934744 -0.92329566 -0.24438178 -0.12350962]
 [-0.5804131  -0.02449161 -0.14212637 -0.80144925]
 [-0.56485654 -0.06694199 -0.63427274  0.52359713]]

Eigenvalues
[2.91849782 0.91403047 0.14675688 0.02071484]
```

正如我们观察到的，无论使用哪种方法，我们都得到了相同的值。在下一步中，我们需要从特征值中选择方差最大的轴。

### 选择方差最大的轴

```python
#### list of eigenvalue and eigenvector pairs
eig_pairs = [(np.abs(eig_vals[i]), eig_vecs[:,i]) for i in range(len(eig_vals))]

#### Sort the (eigenvalue, eigenvector) tuples from high to low
eig_pairs.sort()
eig_pairs.reverse()

#### printing the sorted list
print('\nEigenvalues and eigenvector pairs in descending order:')
for i in eig_pairs:
    print(i)
```

输出：
```
Eigenvalues and eigenvector pairs in descending order:
(2.9184978165319975, array([ 0.52106591, -0.26934744, 0.5804131, 0.56485654]))
(0.9140304714680688, array([-0.37741762, -0.92329566, -0.02449161, -0.06694199]))
(0.14675687557131487, array([-0.71956635, 0.24438178, 0.14212637, 0.63427274]))
(0.020714836428618374, array([ 0.26128628, -0.12350962, -0.80144925, 0.52359713]))
```

特征值的大小决定了该轴上的方差量。因此，对特征值进行排序将为我们提供具有最大变化的轴。上面的代码正是这样做的，并按降序打印特征值及其对应的特征向量。这样做是为了直观地确认顺序。我们也可以根据每个轴上的方差量来绘制这些值。

```python
tot = sum(eig_vals)
var_exp = [(i / tot)*100 for i in sorted(eig_vals, reverse=True)]
cum_var_exp = np.cumsum(var_exp)
fig = plt.figure()
ax = fig.add_axes([0,0,1,1])
PC = ['PC1', 'PC2', 'PC3', 'PC4']
plot = ax.bar(PC,var_exp)
ax.plot(cum_var_exp,'r*-')
def autolabel(plot):
    """Text label above each bar in *rects*, displaying its height."""
    for rect in plot:
        height = rect.get_height()
        ax.annotate('{}'.format(round(height,2)),
                    xy=(rect.get_x() + rect.get_width() / 2, height),
                    xytext=(0, 3),  # 3 points vertical offset
                    textcoords="offset points",
                    ha='center', va='bottom')
plt.ylabel('Preserved Variation')
autolabel(plot)
plt.show()
```

输出：
每个特征值及其对应的向量构成一个主成分。方差以百分比形式计算并绘制出来。在图 6.4 中，我们可以注意到前两个主成分包含了超过 95% 的数据。基于方差数据，我们可以选择这两个主成分作为轴。这将保留鸢尾花数据集四个特征中超过 95% 的方差。之后，我们将创建转换矩阵——该矩阵将把我们的实例转换到新主成分的坐标系中。

让我们看看如何使用 Python 构建转换矩阵或投影矩阵：

```python
matrix_w = np.hstack((eig_pairs[0][1].reshape(4,1),
eig_pairs[1][1].reshape(4,1)))
print('Matrix W:\n', matrix_w)
```

输出：
```
Matrix W:
[[ 0.52106591 -0.37741762]
 [-0.26934744 -0.92329566]
 [ 0.5804131  -0.02449161]
 [ 0.56485654 -0.06694199]]
```

![](img/4e70e3dd368f8cba26a870b933696bfa_144_0.png)

图 6.4 每个主成分的方差大小和累积方差图。

在上面的代码中，我们根据变化内容选择了前两个特征值的特征向量。我们获得的矩阵是相应的 W 矩阵，即表 6.3 中介绍的特征向量矩阵。该矩阵将转换特征值的坐标，或将它们投影到主成分的新坐标系中。下一个也是最后一步是将数据集中的原始特征转换为主成分。

以下是转换原始数据集或投影的方法：

**代码：**

```python
features= iris.iloc[:,0:4].values
iris_transform = features.dot(matrix_w)
iris_transform = pd.DataFrame(iris_transform,columns = ['PC1','PC2'])
iris_transform = pd.concat([iris_transform,Y],axis=1)
iris_transform.head()
```

**输出：**

| | PC1 | PC2 | Species |
|---|---|---|---|
| 0 | 2.640270 | -5.204041 | setosa |
| 1 | 2.670730 | -4.666910 | setosa |
| 2 | 2.454606 | -4.773636 | setosa |
| 3 | 2.545517 | -4.648463 | setosa |
| 4 | 2.561228 | -5.258629 | setosa |

转换特征意味着将特征与矩阵 W 进行乘法或点积运算，以获得转换矩阵或投影矩阵。在上面的代码中，第一条语句捕获了鸢尾花数据集的缩放特征。在下一条语句中，使用 NumPy 方法 “dot()” 计算点积，我们得到了结果转换矩阵。然后，该矩阵与标签连接起来，因此我们获得了鸢尾花数据集的降维特征。现在，我们可以在二维空间中可视化整个数据集。

```python
sns.set_style("whitegrid")
sns.scatterplot(x = 'PC1', y = 'PC2', data = iris_transform, hue = 'species', s = 60)
```

输出：
图 6.5 展示了一个图表，用于在保留 95.81% 方差的同时，在二维空间中可视化整个鸢尾花数据集。直观上，我们可以很容易地使用这两个主成分对这些物种进行分类。我们甚至可以仅基于第一个主成分对物种进行分类，同时保留 72.96% 的方差（参考图 6.4）。如图 6.5 所示，PC1 小于 -1 的实例是 Setosa，介于 -1 和 1 之间的大多是 Versicolor，大于 1 的大多是 Virginica。因此，最后总结一下，PCA 也被称为降维。

### 编程驱动

我们已经看到 PCA 包含许多步骤，但这些步骤对于理解重要和底层的过程是必需的。Python 有一个名为 Scikit-Learn 的库，这是最流行的机器学习库，我们将在本书的第 8 章中学习它。该库包含一个方法 “PCA”，它内部执行所有步骤，并在一两句话中为我们提供结果。该库随 Anaconda 发行版一起提供，也可以使用 “pip” 或 “conda” 安装程序进行安装。

```python
from sklearn.decomposition import PCA
sklearn_pca = PCA(n_components=2)
print(x_std.shape)
PCs = sklearn_pca.fit_transform(x_std)
print(PCs.shape)
```

输出：
```
(150, 4)
(150, 2)
```

Python 中的 Scikit-Learn 被称为 “sklearn”。Scikit-Learn 或 sklearn 的分解库包含 PCA 类。PCA 类使用 “n_components” 进行初始化，这是结果中所需的顶级主成分数。这里，我们使用 “n_components=2” 初始化它，我们需要具有最大方差的前两个主成分。这将把我们的数据集减少到该数量的工程特征。PCA 需要缩放后的数据，因此我们将传递 “x_std” 数据，该数据是标准化的，形状为 150 × 4（即 150 行和 4 列或特征）。“fit_transform()” 方法将获取缩放后的数据并将其转换为其主成分。因此，结果是一个大小为 150 × 2 的矩阵，或者具体来说，是 150 行和 2 列，具有降维后的特征或主成分。让我们在下面绘制它们：

### 6.5 使用主成分将鸢尾花数据集绘制到二维空间

![](img/4e70e3dd368f8cba26a870b933696bfa_146_0.png)

**图 6.5** 使用主成分将鸢尾花数据集绘制到二维空间，其中每个彩色点代表一个物种（蓝色为山鸢尾，橙色为变色鸢尾，绿色为维吉尼亚鸢尾）。

**代码：**

```python
iris_transform = pd.DataFrame(PCs, columns=['PC1', 'PC2'])
iris_transform = pd.concat([iris_transform, Y], axis=1)
fig, axes = plt.subplots(figsize=(10, 8))
sns.set_style("whitegrid")
sns.scatterplot(x='PC1', y='PC2', data=iris_transform, hue='species', s=60)
```

**输出：**

图 6.6 中的图与图 6.5 中的图相似，后者是通过逐步计算 PCA 得到的。因此，可以使用 sklearn 仅通过两条语句来实现 PCA。此外，我们可以使用属性 `explained_variance_ratio_` 来获取各成分中保留的方差量。

**代码：**

```python
sklearn_pca.explained_variance_ratio_
```

**输出：**

```
array([0.72962445, 0.22850762])
```

![](img/4e70e3dd368f8cba26a870b933696bfa_147_0.png)

**图 6.6** 使用 sklearn 的 PCA 类计算的主成分将鸢尾花数据集绘制到二维空间，其中每个彩色点代表一个物种——蓝色为山鸢尾，橙色为变色鸢尾，绿色为维吉尼亚鸢尾。

输出表明，前两个主成分分别包含 72.96% 和 22.85% 的方差。

PCA 是降维的重要工具，对于数据科学家来说是绝对必要的。PCA 使机器学习算法更快，因为更少的特征需要更少的计算时间。它有助于可视化我们在本章中看到的高维数据，并且我们将在后续章节中继续使用它。这有助于通过消除不必要的方差来提高机器学习模型的性能——否则这些方差也可能降低模型的效率。虽然存在并应用了 PCA 的修改版本，但 PCA 也与其他方法结合使用以获得所需的结果。

### 练习

1.  解释数据中变异的重要性。
2.  为什么在执行 PCA 之前要对数据进行归一化？
3.  PCA 与数据集的方差有何关联？
4.  特征是如何转换为主成分的？
5.  如何选择主成分来绘制数据实例的二维散点图？
6.  从补充材料中加载 “Breast_Cancer.csv” 文件，并计算前两个主成分。
7.  检查这两个主成分中保留的方差成分。
8.  使用这些主成分绘制散点图，并根据数据集中 “diagnosis” 列的标签为实例着色。
9.  陈述 PCA 的一些应用。

## 7 动手实践项目

在本章中，我们将使用到目前为止所学的知识进行一些真实世界的数据分析。第一个项目涉及使用微阵列数据进行差异基因表达分析，我们将发现上调和下调的基因，然后确定可能受这些差异表达基因影响的生物过程。第二个项目包括基因型-表型关系的分析，我们将使用 SNP 示例数据并预测药物基因组学表型。

### 差异基因表达分析

核酸链通常被认为是生命的语言。这种语言的表达设计了一个生物体。大多数情况下，遗传物质的稳定形式是 DNA，它编码并存储生物体的大部分特征，并将其代代相传。生物学的中心法则对所有生物体的存在至关重要。DNA 被翻译成 RNA，mRNA 被翻译成蛋白质——蛋白质是任何细胞的主要功能单元，它们决定了细胞的命运。各种环境因素都会对细胞产生影响。所有这些因素都可以通过比较健康细胞和受影响细胞的表达来研究——其中健康细胞称为对照细胞，受影响细胞称为处理细胞。为了测量基因表达，使用微阵列——一种用于基因表达分析的高通量技术。微阵列是基因芯片，其中短的单链寡核苷酸（其具有与基因互补的序列）锚定在显微镜载玻片上，通常称为基因芯片或 DNA 芯片。这些寡核苷酸作为探针来检测基因表达。从样本中收集 RNA，将其转化为 cDNA，用荧光染料标记，并铺在微阵列芯片上。主要思想是 cDNA 将通过形成稳定的氢键与相应的互补探针杂交，因此可以在每个点检测到荧光。荧光的强度与该点的 RNA 数量成正比，从而量化相应基因的表达（图 7.1）。

![](img/4e70e3dd368f8cba26a870b933696bfa_149_0.png)

**图 7.1** 微阵列芯片架构和产生的强度。

高分辨率相机拍摄芯片的图像，不同类型的软件用于测量各点的强度。每个芯片包含超过 30,000 个点。因此，微阵列可用于同时检测数万个基因的表达。

对于差异基因表达分析，我们至少需要两组数据——一组对照组和一组处理组。记录的强度随后经过背景噪声过滤处理，并记录以供进一步分析。有各种生物信息学资源，如基因表达综合数据库（Gene Expression Omnibus）和 ExpressArray，其中存储了来自多个实验的微阵列数据，并且是公开可用的。有多种分析微阵列数据的流程，可以根据研究目标使用任何一种。在这个例子中，我们将学习微阵列数据的基本处理和初步分析。对于这个项目，我们有一个示例数据集，包含四个对照样本和四个处理样本。

典型的微阵列数据分析包含以下步骤：

- 特征提取
- 质量控制
- 归一化
- 差异表达分析

上面讨论的过程——即将微阵列图像转换为显著强度或可量化值（这些值以二进制或文本格式保存）——称为特征提取。然后进行数据质量控制（QC）以确定数据的质量。由于荧光标签的发射强度也取决于暴露光源的强度，因此暴露光强度的变化可能会产生实验伪影。为了最小化这些伪影，每个样本中表达基因的分布被调整为相等。让我们研究一下这是如何完成的。

### 质量控制

Python 数据分析的第一步总是导入所需的库。

```python
import pandas as pd
import seaborn as sns
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt
import numpy as np
%matplotlib inline
```

使用这些库，我们将进行绘图、数据处理和 PCA。在本部分中，我们将加载两个数据集，这些数据集将与本章的 Jupyter Notebook 一起在补充文件中提供。补充文件 1 显示了各点的强度，补充文件 2 是注释文件，其中提供了与各点对应的基因信息。

```python
expression = pd.read_csv('expression_data.csv')
print('Expression File Contains')
print(expression.head())
print(expression.info())
annotation = pd.read_csv('annotation_file.csv')
print('\n\nAnnotation File Contains')
print(annotation.head())
```

**输出：**

```
Expression File Contains
   ID_REF  Control_1  Control_2  Control_3  Control_4  Treated_1
0  1007_s_at    1752.5      986.7     1398.1     1107.1     1539.2
```

### 实践项目

139

| | Control_1 | Control_2 | Control_3 | Control_4 | Treated_1 | Treated_2 | Treated_3 | Treated_4 |
|---|---|---|---|---|---|---|---|---|
| 1 121_at | 810.1 | 496.3 | 228.7 | 619.1 | 441.9 | | | |
| 2 1316_at | 958.5 | 918.9 | 531.2 | 1314.2 | 1113.7 | | | |
| 3 1552257_a_at | 517.1 | 691.2 | 375.6 | 563.8 | 216.4 | | | |
| 4 1552264_a_at | 1471.4 | 1408.7 | 1334.7 | 1923.2 | 1451.9 | | | |
| 0 | | | | | | 1605.3 | 4663.0 | 1995.4 |
| 1 | | | | | | 427.1 | 324.9 | 242.6 |
| 2 | | | | | | 769.2 | 1182.8 | 974.8 |
| 3 | | | | | | 260.1 | 446.2 | 291.4 |
| 4 | | | | | | 1866.6 | 823.1 | 1367.5 |

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 16525 entries, 0 to 16524
Data columns (total 9 columns):
 #   Column      Non-Null Count  Dtype  
---  ------      --------------  -----  
 0   ID_REF      16525 non-null  object 
 1   Control_1   16525 non-null  float64
 2   Control_2   16525 non-null  float64
 3   Control_3   16525 non-null  float64
 4   Control_4   16525 non-null  float64
 5   Treated_1   16525 non-null  float64
 6   Treated_2   16525 non-null  float64
 7   Treated_3   16525 non-null  float64
 8   Treated_4   16525 non-null  float64
dtypes: float64(8), object(1)
memory usage: 1.1+ MB
None
```

注释文件包含

```
ID_REF  GB_ACC  Gene Symbol  ENTREZ_GENE_ID
0  1007_s_at  U48705  DDR1 /// MIR4640  780 /// 100616237
1  1053_at  M87338  RFC2  5982
2  117_at  X51757  HSPA6  3310
3  121_at  X69699  PAX8  7849
4  1255_g_at  L36861  GUCA1A  2978
```

如上所述，列“ID_REF”指的是探针点ID，而表达文件中的相应列代表了特定探针点的样本强度。表达文件包含16,525个探针点或基因的表达数据。在注释文件中，也存在“ID_REF”列，即探针点ID，相应的列是对应基因的标识符。

数据的质量可以通过可视化数据分布来推断。

代码：

```
for i in expression.columns[1:]:
    sns.distplot(expression[i], hist=False, label=i, axlabel='Expression')
```

输出：

原始值的分布并未清晰地提供任何信息，因为其范围非常大，特别是从约0到800,000（图7.2）。在此范围内比较数值存在许多局限性，包括计算倾向于大数的偏差趋势。应用于微阵列数据最常见的转换方法之一是对数转换。

表7.1展示了原始值和log2转换值的示例。在此表中，我们可以看到log2转换将1-800,000的范围改变为约0-20。现在，我们将学习如何使用Python对原始强度数据进行对数转换。

![](img/4e70e3dd368f8cba26a870b933696bfa_152_0.png)

图7.2 样本强度原始值的分布。

表7.1

数字的Log2转换

| 原始值 | Log2值 |
|---|---|
| 1 | 0 |
| 10 | 3.321928 |
| 100 | 6.643856 |
| 1000 | 9.965784 |
| 10000 | 13.28771 |
| 100000 | 16.60964 |
| 800000 | 19.60964 |

```
Code:
log_expression = np.log2(expression.iloc[:,1:])
for i in log_expression.columns:
    sns.distplot(log_expression[i], hist=False, label=i,
                 axlabel='Log2 Expression')
```

输出：
图7.3展示了log2转换后数据的分布，这里我们可以清晰地查看样本的分布。分布几乎可以比较，因此数据质量令人满意。接下来，我们将观察条形图以比较样本数据的分位数。

```
Code:
fig, axes = plt.subplots(figsize=(12,8))
ax = log_expression.boxplot(color='k')
ax.set_ylabel("Log2 Expression")
```

输出：
箱线图显示了数据中某些相似的趋势，但也有一些偏差（图7.4）。我们可以观察到样本的均值不同；因此，我们必须对数据进行归一化以克服实验伪影。

![](img/4e70e3dd368f8cba26a870b933696bfa_153_0.png)

图7.3 Log2转换数据的分布。

![](img/4e70e3dd368f8cba26a870b933696bfa_153_1.png)

图7.4 Log2转换值的箱线图。

#### 归一化

为了比较数据，我们需要分布尽可能相等，同时不失去它们之间的变异。这个过程称为归一化。分位数归一化是分析微阵列数据最广泛使用的方法之一。在Python中执行分位数归一化的步骤如下：

1.  首先，我们按值对每一列进行排序，同时跟踪这些值，特别是它们来自哪些行。
2.  其次，我们存储这些值并计算每一行的平均值。
3.  第三，我们用每一行的平均值替换该行中的值。
4.  第四，也是最后一步，我们将值放回它们原始所在的行。

因此，这将新数据矩阵转换为归一化的形式，所有列的总和相同。下面，Python函数使用Pandas数据框，并可以使用上述步骤执行分位数归一化。

```
Code:
def quantileNormalize(input):
    temp = input.copy()
    #compute rank
    dic = {}
    for col in df:
        dic.update({col : sorted(temp[col])})
    sorted_df = pd.DataFrame(dic)
    rank = sorted_df.mean(axis = 1).tolist()
    #sort
    for col in temp:
        t = np.searchsorted(np.sort(temp[col]), temp[col])
        temp[col] = [rank[i] for i in t]
    return temp
Norm_samples=quantileNormalize(expression.iloc[:,1:])
Norm_samples
```

输出：
表格形式（表7.2）在理解归一化后的差异方面相当困难。可视化分布可能会提供一些见解。

```
Code:
log_norm_expression = np.log2(Norm_samples)
for i in log_norm_expression.columns:
    sns.distplot(log_norm_expression[i], hist=False,label=i,
                 axlabel = 'Log2 Normalizes Expression')
```

输出：
图7.5展示了所有分布在分位数归一化后变得相同，并且这些分布一个叠在另一个之上。可视化箱线图将展示归一化对分位数和中心趋势的影响。

```
Code:
fig, axes = plt.subplots(figsize=(12,8))
ax = log_norm_expression.boxplot(color='k')
ax.set_ylabel('Log2 Normalizes Expression')
```

输出：
图7.6中的箱线图清楚地显示所有分位数都相同。这就是为什么这种归一化技术被称为分位数归一化。
对于微阵列，每个基因的表达值称为特征，样本是其实例。通常，我们将特征作为列，实例作为行。因此，我们将交换数据框的行和列。此操作 - 称为转置 ".T" 方法 - 生成自身的转置数据框。

##### 表7.2 分位数归一化值

| | Control_1 | Control_2 | Control_3 | Control_4 | Treated_1 | Treated_2 | Treated_3 | Treated_4 |
|---|---|---|---|---|---|---|---|---|
| 0 | 1690.3250 | 957.6500 | 1399.3875 | 1148.4500 | 1567.7625 | 1657.0000 | 5001.5625 | 1915.5625 |
| 1 | 736.6500 | 492.1250 | 231.0500 | 673.5125 | 426.2500 | 459.1875 | 356.2875 | 239.6375 |
| 2 | 884.4500 | 896.8250 | 530.5125 | 1360.4500 | 1106.2500 | 814.8250 | 1246.3750 | 935.1875 |
| 3 | 435.7000 | 678.8625 | 377.1500 | 616.9625 | 210.9375 | 284.3875 | 483.1625 | 286.4875 |
| 4 | 1416.9500 | 1365.9875 | 1340.7375 | 1956.2125 | 1469.4875 | 1924.3625 | 881.1000 | 1299.6375 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 16520 | 338827.9375 | 338827.9375 | 338827.9375 | 338827.9375 | 300324.4625 | 338827.9375 | 319862.6500 | 319862.6500 |
| 16521 | 300324.4625 | 284672.4500 | 319862.6500 | 319862.6500 | 272576.7750 | 308535.5750 | 300324.4625 | 272576.7750 |
| 16522 | 573472.2375 | 573472.2375 | 573472.2375 | 573472.2375 | 573472.2375 | 573472.2375 | 573472.2375 | 573472.2375 |
| 16523 | 458600.5000 | 458600.5000 | 458600.5000 | 458600.5000 | 458600.5000 | 458600.5000 | 458600.5000 | 458600.5000 |
| 16524 | 69.5000 | 73.7750 | 15.5000 | 63.9625 | 80.4125 | 72.6500 | 105.5750 | 24.3750 |

![](img/4e70e3dd368f8cba26a870b933696bfa_156_0.png)

图7.5 分位数归一化值的分布。

![](img/4e70e3dd368f8cba26a870b933696bfa_156_1.png)

图7.6 分位数归一化值的箱线图。

代码：

```
expression_transpose = log_norm_expression.T
expression_transpose.info()
expression_transpose.head()
```

#### 表 7.3

转置后的数据框，其中行为样本，列为基因表达值

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| **Control_1** | 10.723085 | 9.524836 | 9.788637 | 8.767191 | 10.468573 | 8.263621 | 9.025659 | 9.553869 | 6.403225 |
| **Control_2** | 9.903355 | 8.942881 | 9.808683 | 9.406976 | 10.415729 | 8.187723 | 9.523390 | 8.288001 | 8.408011 |
| **Control_3** | 10.450580 | 7.852061 | 9.051243 | 8.558995 | 10.388811 | 8.257977 | 8.407162 | 8.923959 | 9.059987 |
| **Control_4** | 10.165472 | 9.395561 | 10.409868 | 9.269039 | 10.933847 | 9.161478 | 10.654714 | 8.357442 | 8.972908 |
| **Treated_1** | 10.614491 | 8.735556 | 10.111462 | 7.720672 | 10.521097 | 9.742730 | 10.074610 | 8.486081 | 8.186548 |

输出：
```
<class 'pandas.core.frame.DataFrame'>
Index: 8 entries, Control_1 to Treated_4
Columns: 16525 entries, 0 to 16524
dtypes: float64 (16525)
memory usage: 1.0+ MB
```

该数据集现在包含八行（代表样本）和 16,525 列。这是一个高维数据的例子，该数据集有 16,525 个维度。我们将使用主成分分析（PCA）将其降维，以便在二维空间中可视化数据点。正如我们所发现的，PCA 的第一步是通过从特征中减去其均值，然后除以标准差来缩放数据（表 7.3）。

```python
expression_transpose_std = (expression_transpose-expression_transpose.mean())/expression_transpose.std()
expression_transpose_std = expression_transpose_std.replace([np.inf, -np.inf], np.nan)
expression_transpose_std = expression_transpose_std.dropna(axis=1)
```

上面的代码对数值进行了缩放。有时在处理真实数据时，除以标准差可能会导致无穷值。这种情况很少见，我们可能必须从数据集中排除这些值。因此，第二和第三条语句用于将无穷值转换为“NaN”，并使用“.dropna()”方法将其删除。最后，数据集已准备好进行 PCA 实现。

```python
sklearn_pca = PCA(n_components=2)
print(expression_transpose_std.shape)
PCs = sklearn_pca.fit_transform(expression_transpose)
print(PCs.shape)
print(sklearn_pca.explained_variance_ratio_)
```

输出：
```
(8, 16523)
(8, 2)
[0.20351873 0.18757078]
```

PCA 实现后，数据集维度从 8 × 16,523（即在缩放过程中产生了无穷值的两个特征被丢弃）减少到 8 × 2，同时保留了数据集中约 39% 的变异。让我们在二维空间中绘制数据点：

```python
expression_PCs = pd.DataFrame(PCs,columns=['PC1', 'PC2'])
expression_PC1 = expression_PCs.set_index(np.array((['Control']*4)+['Treated']*4))
expression_PC2 = expression_PCs.set_index(expression_transpose.index)
fig, axes = plt.subplots(figsize=(10,8))
sns.set_style("whitegrid")
```

![](img/4e70e3dd368f8cba26a870b933696bfa_158_0.png)

图 7.7 在二维空间中绘制表达数据。

```python
sns.scatterplot(x='PC1', y='PC2', data=expression_PC2,
                hue=expression_PC1.index, s=200)
```

**输出：**
具有 39% 方差的二维图（图 7.7）显示，对照组和处理组的数据可以通过一条平行于 PC1 且穿过 PC2 原点的直线进行分离。这意味着对照组和处理组是不同的，并且该数据适合用于观察它们之间的差异以寻找差异表达基因。在许多情况下，PCA 可视化会显示对照组和处理组的值明显地彼此相邻放置，这也意味着该数据适用于进一步分析。

### 差异表达分析

为了发现差异表达基因，我们比较每个基因的对照组和处理组的平均值，以查看处理组基因相对于对照组基因是上调还是下调。为了对这种比较进行统计验证，我们使用一种称为学生 *t* 检验的假设检验。*t* 检验用于比较样本的均值。它提供一个 *p* 值，该值是当研究问题的原假设为真时，拒绝该原假设的估计概率。因此，较低的 *p* 值意味着一个基因在两个数据集中的表达存在显著差异。*p* 值小于 0.05 在统计上是显著的。它表明有强有力的证据反对原假设，因为原假设正确的概率小于 5%，结果是随机的。此外，我们拒绝原假设并接受备择假设。在确定基因表达在样本集之间存在显著差异后，我们将通过从处理组强度的 log2 转换值中减去对照组的值来计算表达变化，即 Log2 倍数变化。如果结果为正值，则该基因被称为上调。因此，如果结果为负值，则被称为下调。在执行 t 检验时，我们将使用一个名为“scipy”的 Python 库，该库广泛用于统计和科学计算。代码如下：

```python
from scipy import stats
control_mean = log_norm_expression.iloc[:,:4].mean(axis=1)
treated_mean = log_norm_expression.iloc[:,4:].mean(axis=1)
compair_means=pd.DataFrame(columns=['Control_Mean','Treated_mean'])
compair_means['Control_Mean']=control_mean
compair_means['Treated_mean']=treated_mean
compair_means['log2_fold_change'] = (compair_means['Treated_mean']-compair_means['Control_Mean'])
t_tset_values = pd.DataFrame(stats.ttest_ind(log_norm_expression.iloc[:,:4],log_norm_expression.iloc[:,4:],axis=1)).T
t_tset_values.columns = ['Stastics','Pvalue']
compair_means = pd.concat([expression.iloc[:,0],compair_means,t_tset_values],axis=1)
compair_means.head()
```

为了得到上面的表格，我们保留了探针 ID（即“ID_REF”）列，以便我们可以将这些列与注释表结合，为相应的行分配基因 ID。在下一步中，我们将根据探针 ID 将注释表与表 7.4 合并。

```python
merged_table = pd.merge(annotation,compair_means,on='ID_REF')
merged_table.head()
```

表 7.5 包含基因详情、其在对照和处理样本中的表达值、log2 倍数变化以及统计值。下一步是筛选出在对照和处理样本中显著上调或下调的基因行（p 值 ≤ 0.05）。

```python
significant_table = merged_table[merged_table['Pvalue']<=0.05]
significant_table.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 1251 entries, 23 to 16496
Data columns (total 9 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   ID_REF            1251 non-null   object 
 1   Control_Mean      1251 non-null   float64
 2   Treated_mean      1251 non-null   float64
 3   log2_fold_change  1251 non-null   float64
 4   Stastics          1251 non-null   float64
 5   Pvalue            1251 non-null   float64
 6   Gene_Symbol       1251 non-null   object 
 7   Gene_Title        1251 non-null   object 
 8   Gene_ID           1251 non-null   object 
dtypes: float64(5), object(4)
memory usage: 97.8+ KB
```

#### 表 7.4

基因表达比较表

| ID_REF | Control_Mean | Treated_mean | log2_fold_change | Statistics | p-Value |
|---|---|---|---|---|---|
| 1007_s_at | 10.310623 | 11.125141 | 0.814518 | 1.891712 | 0.107397 |
| 121_at | 8.928835 | 8.490026 | -0.438809 | -1.011076 | 0.351002 |
| 1316_at | 9.764608 | 9.983611 | 0.219003 | 0.708891 | 0.504990 |
| 1552257_a_at | 9.000550 | 8.237770 | -0.762780 | -2.384782 | 0.054412 |
| 1552264_a_at | 10.551740 | 10.389579 | -0.162161 | -0.607118 | 0.566024 |

148

生物学家的数据科学实践

#### 表 7.5

包含基因 ID 和统计值的注释表

| ID_REF | GB_ACC | Gene Symbol | ENTREZ_GENE_ID | Control_Mean | Treated_mean | log2_fold_change | Statistics | Pvalue |
|---|---|---|---|---|---|---|---|---|
| 1007_s_at | U48705 | DDR1 /// MIR4640 | 780 /// 100616237 | 10.310623 | 11.125141 | 0.814518 | 1.891712 | 0.107397 |
| 121_at | X69699 | PAX8 | 7849 | 8.928835 | 8.490026 | -0.438809 | -1.011076 | 0.351002 |
| 1316_at | X55005 | THRA | 7067 | 9.764608 | 9.983611 | 0.219003 | 0.708891 | 0.504990 |
| 1552257_a_at | NM_015140 | TTLL12 | 23170 | 9.000550 | 8.237770 | -0.762780 | -2.384782 | 0.054412 |
| 1552264_a_at | NM_138957 | MAPK1 | 5594 | 10.551740 | 10.389579 | -0.162161 | -0.607118 | 0.566024 |

0 ID_REF 1251 非空对象
1 GB_ACC 1250 非空对象
2 基因符号 1119 非空对象
3 ENTREZ_GENE_ID 1100 非空对象
4 对照组均值 1251 非空浮点数
5 处理组均值 1251 非空浮点数
6 log2倍数变化 1251 非空浮点数
7 统计量 1251 非空浮点数
8 P值 1251 非空浮点数
数据类型：浮点数(5)，对象(4)
内存使用：97.7+ KB

我们获得了1,251个显著差异表达的基因。接下来，我们对log2倍数变化值设置一个阈值，以产生更严格的筛选标准。这个阈值取决于实验和结果，可能在±1到±2之间变化。在这一步，我们采用±1.5（即大于1.5且小于-1.5）的log2倍数变化。

```python
代码：
上调基因 = 显著性表格[
    显著性表格['log2倍数变化']>1.5]
下调基因 = 显著性表格[
    显著性表格['log2倍数变化']<-1.5]
print('上调基因')
上调基因.info()
print('\n下调基因')
下调基因.info()
```

```
输出：
上调基因
<class 'pandas.core.frame.DataFrame'>
Int64Index: 69 条目，从 136 到 16178
数据列（共9列）：
 #   列名            非空计数  数据类型  
---  ------            --------------  -----  
 0   ID_REF            69 非空     对象 
 1   GB_ACC            69 非空     对象 
 2   基因符号       47 非空     对象 
 3   ENTREZ_GENE_ID    46 非空     对象 
 4   对照组均值      69 非空     浮点数
 5   处理组均值      69 非空     浮点数
 6   log2倍数变化  69 非空     浮点数
 7   统计量        69 非空     浮点数
 8   P值            69 非空     浮点数
数据类型：浮点数(5)，对象(4)
内存使用：5.4+ KB
```

```
下调基因
<class 'pandas.core.frame.DataFrame'>
Int64Index: 63 条目，从 71 到 16262
数据列（共9列）：
 #   列名            非空计数  数据类型  
---  ------            --------------  -----  
 0   ID_REF            63 非空     对象 
 1   GB_ACC            63 非空     对象 
 2   基因符号       59 非空     对象
 3   ENTREZ_GENE_ID    58 非空     对象
 4   对照组均值      63 非空     浮点数
 5   处理组均值      63 非空     浮点数
 6   log2倍数变化  63 非空     浮点数
 7   统计量        63 非空     浮点数
 8   P值            63 非空     浮点数
数据类型：浮点数(5)，对象(4)
内存使用：4.9+ KB
```

我们获得了69个上调基因和63个下调基因。现在，让我们将上调和下调基因合并到一个表格中，以获得一个整合的差异表达基因表（表7.6）。

```python
代码：
差异表达基因 = pd.concat([上调基因, 下调基因])
差异表达基因.head()
输出：
```

#### 表7.6

差异表达基因表

| ID_REF | GB_ACC | 基因符号 | ENTREZ_GENE_ID | 对照组均值 | 处理组均值 | log2倍数变化 | 统计量 | P值 |
|---|---|---|---|---|---|---|---|---|
| 155253_at | NM_080863 | ASB16 | 92591 | 7.767619 | 9.307180 | 1.539562 | -3.317525 | 0.016054 |
| 1553954_at | BU682208 | ALG14 | 199857 | 6.503933 | 8.086674 | 1.582741 | -2.476600 | 0.048026 |
| 1554043_a_at | BC012528 | NaN | NaN | 6.857222 | 8.667420 | 1.810198 | -2.667561 | 0.037147 |
| 1554772_at | BC036407 | EFCAB13 | 124989 | 8.644272 | 10.226655 | 1.582383 | -2.908322 | 0.027145 |
| 1555118_at | BC029869 | ENTPD3 | 956 | 5.923432 | 7.722591 | 1.799159 | -3.371086 | 0.015022 |

### 聚类图

聚类图用于寻找可能具有遗传或物理相互作用的共表达基因。我们将使用对数转换后的强度值和GenBank登录号（即GB_ACC列）来构建聚类图。让我们合并对数转换后的数据和GB_ACC列：

```python
代码：
对数表达量=pd.concat([表达量.iloc[:,:0],对数表达量],axis=1)
表格 = pd.merge(差异表达基因.iloc[:,:3],对数表达量,on='ID_REF')
索引 = 表格.iloc[:,1]
表格 = 表格.iloc[:,3:].set_index(索引)
表格.head()
输出：
```

聚类图使用Seaborn的".clustermap"方法构建，该方法使用一个数字矩阵来构建聚类图（表7.7）。

```python
代码：
sns.clustermap(表格, cmap='coolwarm')
输出：
```

在图7.8中，我们观察到差异表达基因的层次聚类，更具体地说，色块在水平方向上被分为两组——对照组和处理组。这也被分为上调和下调基因两个簇。橙色表示基因表达水平升高；蓝色表示水平降低。具有相似表达值的基因被放置得更近，因此可能是共表达的。

#### 表7.7

构建聚类图的数据

| GB_ACC | 对照组_1 | 对照组_2 | 对照组_3 | 对照组_4 | 处理组_1 | 处理组_2 | 处理组_3 | 处理组_4 |
|---|---|---|---|---|---|---|---|---|
| NM_080863 | 8.163398 | 7.315602 | 7.305606 | 8.657140 | 9.642052 | 8.896332 | 9.869440 | 8.719047 |
| BU682208 | 7.779391 | 7.172927 | 3.944858 | 6.507795 | 7.837943 | 8.327777 | 8.751544 | 7.235536 |
| BC012528 | 8.587215 | 7.062856 | 6.277985 | 4.336283 | 8.104861 | 8.756223 | 9.707532 | 7.955940 |
| BC036407 | 8.820179 | 9.316734 | 9.170426 | 7.210428 | 9.704077 | 10.421329 | 11.122569 | 9.643676 |
| BC029869 | 7.830990 | 4.209453 | 6.137504 | 4.078951 | 7.001127 | 7.326429 | 8.431289 | 7.835419 |

![差异表达基因的聚类图](img/4e70e3dd368f8cba26a870b933696bfa_164_0.png)

**图7.8** 差异表达基因的聚类图。

### 基因富集分析

基因富集分析（GEA）是对结果的生物学解释。我们进行GEA以解读处理样本中受影响的生物学过程和分子通路。对于GEA，我们使用超几何检验统计量（p ≤ 0.05）来过滤随机匹配。在执行GEA时，我们使用一个名为“gseapy”的Python库。

```python
代码：
import gseapy as gp
enr = gp.enrichr(gene_list=gene_list,
                  gene_sets=['GO_Biological_Process_2017b'],
                  organism='Human',
                  description='test_name',
                  outdir='test/enrichr_kegg',
                  cutoff=0.5 # 测试数据集，使用范围(0,1)内的较低值))
enr.results[['Gene_set', 'Term', 'Overlap', 'P-value', 'Genes']].head()
```

#### 表7.8

使用Gseapy进行基因富集分析的结果

| 基因集 | 术语 | 重叠 | P值 | 基因 |
|---|---|---|---|---|
| 0 GO_Biological_Process_2017b | 生物体对参与共生相互作用的其他生物体中防御相关钙离子流的调节 (GO:0052301) | 2/8 | 0.000763 | RIT2;MAPT |
| 1 GO_Biological_Process_2017b | 生物体对参与共生相互作用的其他生物体中防御相关钙依赖性蛋白激酶通路的调节 (GO:0052307) | 2/8 | 0.000763 | RIT2;MAPT |
| 2 GO_Biological_Process_2017b | 神经节苷脂生物合成过程 (GO:0001574) | 3/34 | 0.000768 | B4GALNT1; SPTSSA; ST6GALNAC5 |
| 3 GO_Biological_Process_2017b | 钙介导信号传导的调节 (GO:0050848) | 2/9 | 0.000978 | RIT2;MAPT |
| 4 GO_Biological_Process_2017b | CAMKK-AMPK信号级联的调节 (GO:1905289) | 2/9 | 0.000978 | RIT2;MAPT |

**输出：**
gseapy库有一个名为“enrichr()”的方法——它主要使用差异表达基因列表、生物体、列表数据库或我们首选的搜索库、P值阈值以及我们希望保存结果的目录。数据库列表可以在“https://amp.pharm.mssm.edu/Enrichr/#stats”上找到，或者通过应用名为“gp.get_library_name()”的方法获取。受我们差异表达基因影响的前五个生物学过程如表7.8所示：

上述过程展示了微阵列数据分析的分步指南。已经开发出更灵敏的技术，如RNAseq，其中表达量是通过片段计数进行定量推断的，这与微阵列数据中的荧光强度不同。

### SNP分析

遗传变异是进化的主要驱动力。最常见的遗传变异形式是单核苷酸多态性（SNPs）。这些SNPs也被称为生物标志物，并与各种表型相关联，包括疾病易感性、药物反应或药物基因组学。研究人员通过比较大量人群的基因组来识别SNPs及其与表型的关联。存在各种表型-基因型关联数据库，如SNPedia、ClinVar和PhenGen等。SNPedia是SNPs与各种表型关联的科学研究的精选形式。它是公开可用的，也被工业界使用。ClinVar和PhenGen由NCBI托管，其中ClinVar包含相当专业的关联数据，存储与临床意义相关的SNPs，而PhenGen则汇集了来自各种关联研究的数据。

通过将变异序列与参考基因组进行比对，可以确定变异，其中变异已被充分注释。这个过程称为变异检测，它会保存一个文件，其中确定了个体的变异及其基因型。一个个体可能有数百万个SNPs，因此，SNP数据可以安全地归类为大数据。处理如此大量的数据需要编程语言知识以进行定制研究。在下面的例子中，我们将使用一个公开可用的基因型数据形式，名为Kaggle “Zeeshan-ul-hassan Usmani, Genome Phenotype SNPS Raw Data File by 23andMe, Kaggle Dataset Repository, Jan 25, 2017”。该数据包含一个个体的SNP基因型数据。我们将此数据与来自一个名为PharmGKB (https://www.pharmgkb.org/) 的药物基因组学数据库。让我们加载基因型数据，该数据在本章的补充文件中提供，文件名为“genotype.csv”。

```
genotype = pd.read_csv('genotype.csv')
print(genotype.head())
genotype = genotype.rename(columns={"# rsid":"ID"})
print(genotype.head())
```

| # | rsid | chromosome | position | genotype |
|---|---|---|---|---|
| 0 | rs12564807 | 1 | 734462 | AA |
| 1 | rs3131972 | 1 | 752721 | AG |
| 2 | rs148828841 | 1 | 760998 | AC |
| 3 | rs12124819 | 1 | 776546 | AA |
| 4 | rs115093905 | 1 | 787173 | GG |
| 0 | rs12564807 | 1 | 734462 | AA |
| 1 | rs3131972 | 1 | 752721 | AG |
| 2 | rs148828841 | 1 | 760998 | AC |
| 3 | rs12124819 | 1 | 776546 | AA |
| 4 | rs115093905 | 1 | 787173 | GG |

此数据包含一个ID字段“# rsid”：这些是SNP的唯一标识符。接下来，我们将SNP的染色体编号和基因组位置标识为“position”列。最后，我们有SNP的基因型。我们将“# rsid”的名称更改为“ID”。

让我们研究每条染色体上存在多少个SNP。Pandas的“.value_count()”函数可以完成此操作。它应用于数据框的某一列，用于计算该列中唯一值的出现次数。

```
genotype["chromosome"].value_counts()
```

| chromosome | count |
|---|---|
| 1 | 47742 |
| 2 | 46815 |
| 6 | 40965 |
| 3 | 39186 |
| 5 | 34900 |
| 4 | 34386 |
| 7 | 33552 |
| 8 | 30651 |
| 11 | 29883 |
| 10 | 29592 |
| 12 | 29068 |
| 9 | 27010 |
| 13 | 21882 |
| 16 | 19680 |
| X | 19588 |
| 17 | 19364 |
| 14 | 19002 |
| 15 | 18660 |
| 20 | 14730 |
| 18 | 14696 |
| 19 | 13948 |
| 22 | 9307 |
| 21 | 8571 |
| MT | 3287 |
| Y | 2129 |
| 18 | 1950 |

接下来，我们将从PharmGKB (https://www.pharmgkb.org/downloads) 下载基因型-表型关联数据。此数据包含药物反应与遗传变异之间的关联。

```
phenotype = pd.read_csv('phenotype.tsv', sep='\t')
phenotype.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 4561 entries, 0 to 4560
Data columns (total 16 columns):
 #   Column                    Non-Null Count  Dtype 
---  ------                    --------------  ----- 
 0   Unnamed: 0                4561 non-null   int64 
 1   Clinical Annotation ID    4561 non-null   int64 
 2   Location                  4561 non-null   object
 3   Gene                      4334 non-null   object
 4   Level of Evidence         4561 non-null   object
 5   Clinical Annotation Types 4538 non-null   object
 6   Genotype-Phenotype IDs    4561 non-null   object
 7   Annotation Text           4561 non-null   object
 8   Variant Annotations IDs   4561 non-null   object
 9   Variant Annotations       4561 non-null   object
 10  PMIDs                     4561 non-null   object
 11  Evidence Count            4561 non-null   int64 
 12  Related Chemicals         4561 non-null   object
 13  Related Diseases          3633 non-null   object
 14  Biogeographical Groups    4553 non-null   object
 15  Chromosome                4076 non-null   object
dtypes: int64(3), object(13)
memory usage: 570.2+ KB
```

该数据包含15列，涉及注释、ID、化学物质、疾病等。在所有这些列中，我们将保留四列，即location（其中包含与基因型表合并所需的SNP rsid）、注释文本（包含药物反应信息）、相关化学物质和相关疾病，以查找相关的药物和疾病（表7.9）。

```
pd.set_option('display.max_colwidth', 200)
phenotype = phenotype.rename(columns = {"Location":"ID"})
phenotype=pd.concat([phenotype['ID'],phenotype['Annotation Text'],
                     phenotype['Related Chemicals'],
                     phenotype['Related Diseases']],
                    axis=1)
phenotype.head()
```

对于基因型表，我们也将只保留两列——即ID和基因型版本或等位基因（表7.10）。

```
genotype = pd.concat([genotype['ID'],genotype['genotype']], axis=1)
genotype.head()
```

#### 表 7.9

包含来自PharmGKB的与基因型相关的药物反应的表型表

| ID | 注释文本 | 相关化学物质 | 相关疾病 |
|---|---|---|---|
| rs75527207 | AA：具有AA基因型（CFTR G551D变异的两个拷贝）的囊性纤维化患者适用Ivacaftor。FDA批准的药物标签信息表明，Ivacaftor可用于囊性纤维化... | Ivacaftor (PA165950341) | 囊性纤维化 (PA443829) |
| rs4149056 | CC：与具有TT基因型的儿童相比，具有CC基因型和前体细胞淋巴母细胞白血病-淋巴瘤的患者可能需要减少巯嘌呤或甲氨蝶呤的剂量。其他... | 巯嘌呤 (PA450379); 甲氨蝶呤 (PA450428) | 前体细胞淋巴母细胞白血病-淋巴瘤 (PA446155) |
| rs141033578 | CC：具有CC基因型（没有CFTR S977F变异的拷贝）和囊性纤维化的患者对Ivacaftor治疗的反应未知，因为反应可能取决于其他...的存在 | Ivacaftor (PA165950341) | 囊性纤维化 (PA443829) |
| rs78769542 | AA：具有AA基因型（CFTR R1070Q变异的两个拷贝）和囊性纤维化的患者可能对Ivacaftor治疗有反应。FDA批准的药物标签信息和CPIC指南表明... | Ivacaftor (PA165950341) | 囊性纤维化 (PA443829) |
| rs1799971 | AA：与AG和GG基因型的患者相比，具有AA基因型的患者在接受尼古丁替代疗法（透皮尼古丁贴片）治疗时，戒烟的可能性可能增加... | 用于尼古丁依赖的药物 (PA164712720); 尼古丁 (PA450626) | 烟草使用障碍 (PA445876) |

现在，让我们合并基因型（表7.10）和表型（表7.9）表，并研究结果。

**代码：**

```
pheno_table = pd.merge(genotype, phenotype, on='ID')
pheno_table.info()
```

**输出：**

```
<class 'pandas.core.frame.DataFrame'>
Int64Index: 2331 entries, 0 to 2330
```

#### 表 7.10

包含基因型ID和等位基因版本的表

| ID | 基因型 |
|---|---|
| rs12564807 | AA |
| rs3131972 | AG |
| rs148828841 | AC |
| rs12124819 | AA |
| rs115093905 | GG |

#### 表 7.11

按化学物质分组的关联

| 相关化学物质 | ID | 计数 | 唯一值 | 顶部 | 频率 | 计数 | 唯一值 | 顶部 | 频率 | 计数 | 唯一值 | 顶部 | 频率 | 注释文本 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3,4-亚甲二氧基甲基苯丙胺 (PA131887008) | rs2242446 | 2 | 2 | 1 | 2 | 2 | GT | 1 | 2 | 2 | 1 | CC：具有CC基因型的个体在接触（3,4-亚甲二氧基甲基苯丙胺）MDMA时，与具有T...的患者相比，反应可能增加，特别是心率增加... | 1 |
| ABT-751 (PA166104276) | rs6755571 | 1 | 1 | 1 | 1 | 1 | CC | 1 | 1 | 1 | 1 | AA：未研究具有AA基因型的患者。然而，与具有CC基因型的患者相比，具有AC基因型和肿瘤的患者可能具有较低的血浆给药前浓度... | 1 |
| ACE抑制剂，普通型 (PA164712308) | rs495828 | 10 | 10 | 2 | 10 | 10 | CT | 2 | 10 | 10 | 1 | AA：与具有GG基因型的患者相比，接受ACE抑制剂治疗的具有AA基因型的患者咳嗽风险可能增加。其他遗传和临床因素也可能... | 1 |
| ACE抑制剂，普通型 (PA164712308);血管紧张素II拮抗剂 (PA164713772); β受体阻滞剂 (PA164712535); 地高辛 (PA49319); 利尿剂 (PA151249555); 螺内酯 (PA451483) | rs1801253 | 2 | 2 | 1 | 2 | 2 | GG | 1 | 2 | 2 | 1 | AA：与具有A...基因型的患者相比，具有AA基因型和心力衰竭的患者在接受心血管药物治疗时，急诊就诊和住院利用率可能降低... | 1 |
| 烷化剂 (PA164712331) | rs712829 | 1 | 1 | 1 | 1 | 1 | -- | 1 | 1 | 1 | 1 | GG：具有GG基因型的癌细胞可能比具有GT或TT基因型的细胞对烷化剂更敏感。其他遗传和临床因素也可能影响肿瘤对烷化剂的反应... | 1 |

#### 表 7.12

药物华法林的表型-基因型关联

| ID | 基因型 | 注释文本 | 相关化学物质 | 相关疾病 |
|---|---|---|---|---|
| 123 | rs2501873 | CT | CC：与具有TT基因型和rs3212198 T等位基因的患者相比，具有CC基因型和rs3212198任何等位基因的患者在接受华法林治疗时可能需要较低的剂量。该变异... | 华法林 (PA451906) | NaN |
| 175 | rs1877724 | CT | CC：与具有TT基因型的患者相比，具有CC基因型的患者可能需要增加华法林的剂量。其他遗传和临床因素也可能影响患者的华法林剂量... | 华法林 (PA451906) | NaN |
| 206 | rs679899 | AA | AA：与具有AG或GG基因型的患者相比，在心脏瓣膜置换术后接受华法林治疗的具有AA基因型的患者，在治疗性INR下出血风险可能降低... | 华法林 (PA451906) | 心脏瓣膜置换术 (PA166123431); 出血 (PA444417) |
| 208 | rs1367117 | GG | AA：与具有AG或GG基因型的患者相比，在心脏瓣膜置换术后接受华法林治疗的具有AA基因型的患者，在治疗性INR下出血风险可能降低... | 华法林 (PA451906) | 心脏瓣膜置换术 (PA166123431); 出血 (PA444417) |
| 223 | rs11676382 | CC | CC：与GG或CG基因型的非裔美国患者相比，具有CC基因型的患者在接受华法林治疗时，国际标准化比值变异性（INR-var）可能降低... | 华法林 (PA451906) | NaN |
| 224 | rs11676382 | CC | CC：与GG或CG基因型的非裔美国患者相比，在华法林剂量调整后，具有CC基因型的患者在接受华法林治疗时，治疗范围内时间可能增加... | 华法林 (PA451906) | NaN |
| 225 | rs11676382 | CC | CC：与CG和GG基因型的患者相比，具有CC基因型的患者可能需要增加华法林的剂量，然而，一些研究对此提出了异议。其他临床和... | 华法林 (PA451906) | NaN |
| 226 | rs2592551 | GG | AA：与具有GG基因型的患者相比，具有AA基因型和心房颤动的患者可能需要更高剂量的华法林。其他遗传和临床因素，如变异... | 华法林 (PA451906) | 心房颤动 (PA443459) |
| 227 | rs12714145 | CC | CC：与TT基因型相比，CC基因型可能与华法林剂量降低相关，尽管这在大多数研究中存在矛盾。 | 华法林 (PA451906) | NaN |

#### 表 7.12（续）

| ID | 基因型 | 注释文本 | 相关化学物质 | 相关疾病 |
|---|---|---|---|---|
| 310 | rs887829 | CT | 其他遗传和临床因素可能影响... CC：与CT和TT基因型患者相比，具有CC基因型并接受心脏瓣膜置换术的患者可能需要较低的华法林稳定剂量，尽管一项研究对此提出了异议... | 华法林 (PA451906) | 心脏瓣膜置换术 (PA166123431) |
| 860 | rs41301394 | CT | CC：与CT或TT基因型患者相比，具有CC基因型的患者可能需要减少华法林剂量。其他遗传和临床因素也可能影响华法林剂量... | 华法林 (PA451906) | NaN |
| 875 | rs1045642 | GG | AA：与AG或GG基因型患者相比，具有AA基因型的患者可能需要增加华法林剂量，尽管一项研究得出了相反的结论... | 华法林 (PA451906) | NaN |
| 1153 | rs339097 | AA | AA：与AG或GG基因型患者相比，接受华法林治疗的AA基因型患者可能需要较低的维持剂量，尽管一项研究对此提出了异议... | 华法林 (PA451906) | NaN |
| 1163 | rs2645400 | GT | GG：与TT基因型患者相比，具有GG基因型的患者可能需要减少华法林剂量。其他遗传和临床因素也可能影响华法林剂量，例如... | 华法林 (PA451906) | NaN |
| 1191 | rs4379440 | GG | GG：与TT基因型患者相比，具有GG基因型的患者在使用华法林治疗时，其治疗范围内时间（TTR）可能增加。其他遗传和临床因素可能影响... | 华法林 (PA451906) | NaN |

```
数据列（共5列）：
##### 列名              非空计数    数据类型
--- ------            --------------  -----
0   ID                2331 non-null   object
1   genotype          2331 non-null   object
2   Annotation Text   2331 non-null   object
3   Related Chemicals 2331 non-null   object
4   Related Diseases  1873 non-null   object
dtypes: object(5)
内存使用量: 109.3+ KB
```

合并两个表后，我们获得了2,331个表型、化学物质和疾病的关联。为了进一步分析，我们了解到药物由多种酶代谢，而单个酶可能对应多个SNP——这可能影响药物的代谢。因此，可以得出结论：一种药物或化学物质的代谢可能对应多个SNP关联。现在，我们根据SNP与化学物质的关联对其进行分组。为此，我们将使用Pandas的`.groupby()`函数：

```
pheno_table.groupby('Related Chemicals').describe().head()
```

第一个或计数列提供了每种药物的关联数量。接下来，我们将表7.11转换为一个字典，其中键是“Related Chemicals”，值是关联的基因型-表型关联数据框。因此，我们可以使用键（即药物）来确定所有相关结果。

```
drugs_phenotype = {k: v for k, v in pheno_table.groupby('Related Chemicals')}
drugs_phenotype['warfarin (PA451906)'][:15]
```

华法林是一种抗凝剂，用于预防患有心房颤动和人工心脏瓣膜的个体发生中风。从表7.12中，我们可以在研究基因型中的等位基因时估算华法林的剂量。同样，我们可以根据疾病对数据进行分组，并确认该疾病与基因型的关联。

### 练习

- 1. 补充文件中的“practice_expression.csv”文件包含从GEO（ID：GSE1739）检索的正常患者与SARS感染患者的mRNA表达谱，其相应注释在“practice_annotation.csv”中。确定显著上调和下调的mRNA。
- 2. 接下来，进行基因富集分析，以发现受SARS感染影响的生物过程。
- 3. 绘制聚类图以确定相关基因。
- 4. “practice_Phenotype.tsv”文件包含从PheGen1（https://www.ncbi.nlm.nih.gov/gap/phegeni）检索的与“rsid”相关的通用性状。使用本章中使用的基因型数据，将rsid与“practice_Phenotype.tsv”进行匹配。

## 8 机器学习与线性回归

### 机器学习简介及其在生物学中的应用

使机器能够从数据中形成规则和发现趋势，而无需显式编程的艺术被称为机器学习。在机器学习中，我们允许计算机从数据中获取智能，并根据其经验适应其环境。机器学习的应用非常广泛，因为机器学习有可能影响我们日常生活的每个领域。

纵观现代历史，人类一直在使用机器来减少工作中的努力并提高效率，而机器学习是这一趋势的延伸。世界各地正在进行广泛的研究，以便我们能够利用这些最新方法为未来的未知挑战做好准备。公司已经开始使用机器人和网络爬虫。他们已经开发出能够自主学习的系统。机器学习的能力是无穷无尽的，我们今天所看到的世界将永远不再相同。

需要机器学习从大型数据集中提取有意义的信息。它也可以用来减轻解决许多生物学问题的负担。今天，我们有许多应用机器学习的例子——从蛋白质结构预测、图像识别、药物分子开发、药物重定位、蛋白质-蛋白质相互作用、在基因组序列中寻找SNP、癌症检测、解决系统生物学问题、生物文本挖掘等等。在机器学习之前，蛋白质结构预测算法的准确率只有70%左右。然而，机器学习也突破了这一领域的界限，使准确率飙升至85%的更好水平。随着生物学高通量技术的进步以及出版物数量的增加，数据的增长速度比以往任何时候都快。机器学习系统现在可以利用这些数据进行文本挖掘以用于研究目的。这些系统的工作方式与人脑类似，但其计算能力远远超过我们的能力。此类系统的输出也可用于识别显微细胞图像和进行各种医学研究。

### 机器学习系统的类型

机器学习方法主要有两种类型：监督学习和无监督学习。

### 监督学习

监督学习是指我们的模型在预标记的数据集上进行训练，并开发系统来预测未见数据的结果。在监督学习中用于训练系统的数据包含输入和输出值。

这种类型的机器学习进一步分为分类和回归。在分类中，输出具有离散值。我们的系统必须将这些值正确分类到各自的组中。一个例子是将SNP分类为功能性或良性类别，或预测天气是热还是冷。在回归中，输出包含连续值，因此系统必须预测一个接近实际值的输出值。一个例子是温度、股票价格等的预测。

### 无监督学习

与监督学习不同，无监督学习用于聚类或推断数据集内的模式、趋势或关系，而无需任何关于标记数据的先验参考或知识。

无监督学习进一步分为聚类和异常检测。聚类是无监督机器学习中最流行的技术。在聚类中，模型将数据分组到具有可比参数的各种簇中。我们在构建微阵列分析项目的聚类图部分时已经学习了一个聚类的例子，其中基因和样本被分组（第7章）。另一方面，异常检测通过识别与一般趋势不同的任何事物来发挥作用。例如，如果我们不断在路上看到白色汽车，那么当一辆红色汽车出现时，它肯定会是一个值得注意的事件。这就是异常检测系统执行其功能的方式。这种方法在检测银行欺诈、数据录入中的人为错误等方面有应用。

图8.1和图8.2以图示方式描述了监督学习和无监督学习算法之间的区别：

### 其他类型的机器学习

**半监督学习：** 当我们有一个小的已知标记数据集和大量的未知数据时，使用这种方法。这些模型最初利用机会从已知标签中学习一些趋势，然后尝试从未标记数据中发现其他隐藏模式。

**强化学习：** 在这种方法中，代理使用动作与其周围环境交互以实现用户定义的目标，并使用奖励或惩罚方法进行训练。强化学习在自动驾驶汽车中有应用，其中到达终点位置是用户定义的目标，而转弯、加速和停止等驾驶技能代表动作。每个错误动作都会导致惩罚或错误，而正确的步骤则伴随着奖励。

选择哪种方法来获得最佳结果可能是一项艰巨的任务。需要考虑许多方面。不同的问题需要不同的解决方案，没有一种方法适合所有情况。我们必须详细研究手头的问题，以了解哪种方法最适合该特定应用。我们应该评估给我们的信息，定义我们的目标，审查可用的算法，并研究过去类似问题的成功案例，以便能够确定最适合所述问题的机器学习方法。

### 模型评估

评估模型性能的最佳方法是在训练时不使用所有数据。通常，我们将完整数据集分为两部分——80%的信息用于训练机器，20%的数据用于测试模型预测的准确性。训练好的模型在训练期间不得接触测试数据。这确保了在测试数据集上做出的任何预测都能反映模型在一般情况下的真实性能。这是确定我们系统效率的步骤。为了检查模型的准确性，我们在混淆矩阵（图8.3）中将预测值与实际值进行比较。

使用混淆矩阵的值，我们可以发现用于评估模型的各种数学度量，例如准确率、精确率、召回率等。

### 准确率

准确率是模型正确预测的速率，或正确预测的值的数量除以测试集中的总实例数。

```
准确率 = {TP + TN}/{TP + FP + TN + FN}
```

### 混淆矩阵

| | 实际为正例 (1) | 实际为负例 (0) |
|---|---|---|
| 预测为正例 (1) | 真正例 (TPs) | 假正例 (FPs) |
| 预测为负例 (0) | 假负例 (FNs) | 真负例 (TNs) |

图 8.3 混淆矩阵。

### 精确率

精确率是真正例与模型预测为正例的总实例数之比。

```
P = TP/(TP + FP)
```

### 召回率

召回率是真正例率，也称为模型的敏感度，或测试数据集中真正例数除以正例总数。

```
R = TP/(TP + FN)
```

### F1 分数

精确率和召回率总是被一起提及，例如在某个召回率水平下的精确率，或者用一个称为 F1 分数的单一数学值来衡量。这是精确率和召回率的调和平均值。

```
F1 Score = 2*((Precision*Recall)/(Precision + Recall))
```

### 受试者工作特征 (ROC) 曲线

受试者工作特征 (ROC) 曲线是评估分类器的另一种方法。它是真正例率 (TPR) 或敏感度与假正例率 (FPR) (1-特异度) 之间的关系图（图 8.4）。

![](img/4e70e3dd368f8cba26a870b933696bfa_177_0.png)

图 8.4 ROC 曲线。

实线曲线表示真正例率随假正例率的变化。曲线下面积越大，模型的准确度越高。

回归模型的评估指标相当复杂。回归处理的是连续数据集，这意味着需要高级指标来进行评估。回归模型评估的常用指标是方差——具体来说，是均方误差和 R 平方系数。

##### 交叉验证

在执行任何机器学习任务时，我们通常会像上面讨论的那样，将数据集随机分为两组（即训练集和测试集）。然而，这种技术有一个局限性。如果我们牺牲大约 20% 的数据来评估我们的系统，那么我们的模型可能无法针对现实世界的挑战进行充分训练。在划分数据集时，一些有价值的信息可能会丢失。在数据集较小的情况下，这个问题会更加严重。为了解决这个问题，我们使用一种称为交叉验证的技术。在这种技术中，我们将数据集划分为多个子集，然后使用这些子集的各种组合来训练和评估我们的模型（图 8.5）。这些方法包括 K 折验证和留一交叉验证 (LOOCV) 等。

### 模型优化

模型优化是提高预测结果准确性的关键步骤。机器学习模型是在复杂的数据集上训练的；因此，它们具有各种超参数，我们将在后续章节中学习。选择正确的模型和参数值是微调机器学习模型的关键发现。通常，模型会使用各种参数组合进行迭代训练和评估。通过定期改进我们的模型，并使用各种超参数组合持续测试模型的准确性，我们可以确保性能可以进一步优化。

#### 网格搜索

网格搜索是一种扫描模型所有超参数组合空间以发现最佳超参数组合的方法。根据所使用的模型类型，某些超参数是必需的。网格搜索可以应用于任何机器学习模型，以计算该系统应使用的最佳超参数。值得注意的是，网格搜索计算密集型，并且可能需要很长时间才能在模型上运行。它会遍历所有可能的超参数组合，并为每个组合存储一个模型。

### 随机搜索

James Bergstra 和 Yoshua Bengio (2012) 提出了在系统中随机搜索超参数的想法。这种搜索类型与网格方法完全不同。随机搜索不是遍历超参数空间中的每一个可能组合，而是仅从分布中选择几个样本点，并在这些点上执行计算。

### 集成方法

这是一种将各种模型组合在一起以形成显著改进版本的程序组合。这使我们能够获得比单个模型更好的结果。两种最广泛使用的集成方法是平均法和投票法。它们并不复杂，可以轻松实现以提高系统的准确性。

平均法用于处理连续数据范围，而投票法用于处理数据的离散分类。首先，使用训练数据的不同子集训练多个不同的模型。接下来，将它们的结果组合起来。因此，集成方法不是只创建一个系统然后假设它是最准确的，而是采用多个系统并对它们进行平均以产生一个最终产品。

### 机器学习项目中的挑战

机器学习使我们能够做出比传统方法更快、更明智、更数据驱动的决策。然而，与任何其他方法一样，机器学习过程也带来了其自身的一系列挑战。

### 数据方面的挑战

- a. 训练数据不足

拥有足够的训练数据对于任何机器学习项目的成功都至关重要。许多机器学习系统由于缺乏数据而惨遭失败。数据不足意味着系统无法正确理解趋势，这极大地损害了该系统的效率。这就是为什么数据收集已成为机器学习过程不可或缺的一部分。所需的数据量取决于问题的复杂性和所选算法。

- b. 训练数据不具代表性

为了使模型具有泛化能力，训练数据必须准确代表所考虑的总体，这一点至关重要。每次从总体中派生出新的子集时，该子集必须描绘出该数据集的完整图景。

如果样本太小，我们将获得采样噪声——这被归类为不具代表性的数据。另一方面，即使样本很大，如果采样方法有缺陷，也可能不具代表性。这被称为采样偏差。值得注意的是，如果我们减少采样偏差，那么方差就会增加。在这种情况下，模型无法泛化未见过的数据；而如果方差减小，偏差就会增加。这种现象也称为偏差-方差权衡，是寻找这两个参数之间正确平衡的过程。

### 数据质量

数据质量差是机器学习系统中的一个巨大挑战。这些系统需要高质量的数据，以避免在训练和测试阶段失败的情况。机器学习是一种数据密集型技术。这就是为什么在任何机器学习系统中使用的数据质量对其开发有巨大影响。因此，训练数据中的小错误可能导致系统输出中的大规模错误。日益复杂的问题不仅需要海量数据，还需要多样化的数据。它必须全面且质量良好。

### 不合适的特征

用于训练系统的特征会影响我们实现输出的效率。不相关的特征会破坏任何系统，并增加训练成本。

特征选择应该是设计机器学习项目时最基本的阶段之一。当有大量特征时，这一点变得更加重要。在开发算法时，不需要使用所有可用的特征。我们必须通过仅输入被认为最重要且独立的特定特征来优化我们的算法。有时，少即是多（即我们可以在保持方差的同时使用降维），例如在 PCA 的情况下，我们可以使用主成分作为特征。我们还可以利用各种方法和技术来选择特征空间的子集，以帮助我们的模型表现更好，因为更多的特征会带来更多的噪声。

到目前为止，我们已经讨论了由于有用数据的不可用性而导致的机器学习的挑战和局限性。随着机器学习的进步，数据已成为一种新的黄金形式。让我们看看这些模型由于超参数而存在的局限性。

### 训练数据的过拟合和欠拟合

过拟合是指系统对训练数据建模得过于好。当模型学习不必要的细节并获取训练数据中的噪声时，就会发生这种情况。这会对系统在测试数据上的性能产生负面影响。

欠拟合发生在系统无法精确捕捉特征和输出变量之间的关系时。这影响了算法解读数据潜在趋势的能力。欠拟合是一个强烈的指标，表明该算法不适合所考虑的数据集。欠拟合在训练系统可用数据有限的情况下很常见。较少的数据点导致模型训练不准确，进而在测试数据集上表现不佳。增加数据量可能是确保算法拥有足够信息以检测一般趋势和模式的一种方式。

现在，让我们继续下一节关于线性回归的内容，以研究机器学习的潜力。以下是 Scikit-Learn 的介绍：

在我们进入不同的机器学习算法并在 Python 中获得实践经验之前，我们将学习一个名为 Scikit-Learn 的库。Scikit-Learn 或 sklearn 是 Python 的核心机器学习包之一。它包含了执行基本机器学习任务。该工具包中的所有处理和估计器模块都为用户提供了统一的流程，在执行机器学习算法（例如仅需几行代码即可完成分类或预测）方面非常用户友好。这些模型依赖于 Pandas、NumPy 和 SciPy 包来管理多种多样的数据类型。该包文档齐全，包含面向初学者的参考文献和教程。

如前所述，sklearn 为估计器模型提供了统一的工作流程。估计器可以是数据处理管道的形式，例如数据缩放和缺失数据填充等，用于转换数据；也可以是机器学习算法执行的形式。图 8.6 展示了 sklearn 模块流程的概览。

sklearn 模块最常见的流程如下：

1.  第一步是使用默认或自定义参数初始化一个估计器类。
2.  接下来，使用 `fit` 方法将数据传递给估计器实例。数据可以是 Pandas dataframe、NumPy 的 ndarray、Python 嵌套列表等。如果估计器是机器学习算法，那么 `fit` 方法会在给定数据上训练模型。
3.  如果估计器是数据处理模块，则使用 `transform` 方法来处理数据。我们还有一个 `fit_transform` 方法，用于同时执行拟合和转换，从而结合了步骤 2 和 3。
4.  对于机器学习算法，估计器具有 `predict` 方法来评估测试数据或预测任何新实例。

Scikit-Learn 主要用于实现除人工神经网络和深度学习之外的所有通用机器学习算法。对于深度学习，Python 有 TensorFlow、PyTorch 和 Theano 等包。在本书中，我们将学习用于人工神经网络的 TensorFlow，并在第 14 章进行讨论。我们将利用 sklearn 进行线性回归、逻辑回归、k-近邻、决策树和随机森林、支持向量机以及 k-均值聚类。在本章中，我们将学习如何使用 sklearn 进行线性回归。

### 线性回归

线性回归是一种监督学习算法，用于预测连续变量——例如销售额、年龄、产品价格、工资和天气预测等。线性回归由一个线性方程表示，其中一个变量是自变量 (x)，另一个是因变量或输出 (y)（Smith 等人，1988）。

如果输入和输出值是线性相关的，那么可以用一条直线拟合数据点，如图 8.7 所示。这将描述变量之间的关系。在一个具有单个 x 和单个 y 的简单线性回归模型中，方程如下：

$$y = mx + b$$

这说明了直线的方程——其中 "x" 是自变量；"y" 是因变量；"m" 是斜率；"b" 是 y 轴截距。线性回归的任务是根据 "x" 和 "y" 数据点找到 "m" 和 "b" 的最优值，使得数据点与直线之间的平均距离最小。对于一条直线，数据点与直线之间的距离称为误差，每个点都有自己的误差。当这些误差被平方并求和时，得到的值称为误差平方和，而这个和的平均值称为均方误差。这个均方误差是所有数据点与直线之间的累积误差。

正如我们在图 8.8a 中所观察到的，"m" 和 "b" 可以有许多值，回归通过拟合多条直线然后选择具有最小均方误差的那条线来迭代地找到最优线（图 8.8b）。对于具有两个以上变量的问题，遵循相同的程序；在这种情况下，该问题被称为多元线性回归。

### Scikit-Learn 包的通用流程

![](img/4e70e3dd368f8cba26a870b933696bfa_182_0.png)

图 8.6 Scikit-Learn 包的通用流程。

![](img/4e70e3dd368f8cba26a870b933696bfa_183_0.png)

图 8.7 线性回归：数据点与最佳拟合线。

![](img/4e70e3dd368f8cba26a870b933696bfa_183_1.png)

图 8.8 (a) 各种非最优线中的最佳拟合线，以及 (b) 数据点与直线之间的误差。

当输入具有两个以上的变量或具有更高维度时，回归线在三维空间中是一个平面，在超过三维的空间中是一个超平面，其方程为：

$y = m_1x_1 + m_2x_2 + m_3x_3 + m_4x_4 + \cdots \cdots \cdot + m_nx_n + b$

在这个方程中，y 是因变量，$x_1, x_2, x_3, x_4, \dots, x_n$ 是自变量或特征。$m_1, m_2, m_3, m_4, \dots, m_n$ 是各特征的相应系数，它们表示每个特征在计算 "y" 时所占的比例。最后，"b" 是一个偏置项。

### 机器学习项目的通用工作流程

典型的机器学习项目需要遵循以下步骤：

1.  数据的整理和读取通常在 Pandas dataframe 中完成。
2.  在数据预处理中，如果需要，我们会执行某些可视化探索性数据分析和数据预处理，如缩放、标准化、特征工程等。
3.  分配自变量和因变量——其中自变量是特征，因变量在监督学习情况下是标签。
4.  将数据拆分为训练集和测试集——拆分比例通常在 0.2 到 0.3 之间——取决于用户标准和数据可用性。
5.  使用训练数据训练模型。
6.  最后，最终步骤是使用训练好的模型预测测试数据，并根据测试数据的原始结果和预测数据评估模型。

既然我们已经了解了任何机器学习项目的基本流程，让我们来训练我们的第一个机器学习算法——线性回归。

### 使用 Scikit-Learn 实现线性回归

在本节中，我们将使用一个包含十个自变量的数据集，例如年龄、性别、BMI、血压和六项血清测量值（即 T 细胞）、低密度脂蛋白、高密度脂蛋白、甲状腺刺激激素、拉莫三嗪处方和 442 名患者的血糖（Efron 等人，2004）。因变量是基线后一年疾病进展的定量测量。数据公开可在 https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html 获取，也作为本章补充材料以 "tsv" 文本格式提供，名为 "diabetes.tsv"。

##### 加载数据集

让我们在 Pandas 中加载数据集。

```python
dataset = pd.read_csv('diabetes.txt',delimiter='\t')
dataset.head()
```

输出：

表 8.1
使用糖尿病测量数据的疾病预后

| | Age | Sex | BMI | BP | S1 | S2 | S3 | S4 | S5 | S6 | Y |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 59 | 2 | 32.1 | 101.0 | 157 | 93.2 | 38.0 | 4.0 | 4.8598 | 87 | 151 |
| 1 | 48 | 1 | 21.6 | 87.0 | 183 | 103.2 | 70.0 | 3.0 | 3.8918 | 69 | 75 |
| 2 | 72 | 2 | 30.5 | 93.0 | 156 | 93.6 | 41.0 | 4.0 | 4.6728 | 85 | 141 |
| 3 | 24 | 1 | 25.3 | 84.0 | 198 | 131.4 | 40.0 | 5.0 | 4.8903 | 89 | 206 |
| 4 | 50 | 1 | 23.0 | 101.0 | 192 | 125.4 | 52.0 | 4.0 | 4.2905 | 80 | 135 |

在这个例子中，我们有 11 列，特征已在表 8.1 中讨论过。我们将使用 Pandas 的 `.describe()` 方法来查看关于此数据的一些简单统计信息。

```python
dataset.describe().T
```

| | Count | Mean | Std | Min | 25% | 50% | 75% | Max |
|---|---|---|---|---|---|---|---|---|
| **AGE** | 442.0 | 48.518100 | 13.109028 | 19.0000 | 38.2500 | 50.00000 | 59.0000 | 79.000 |
| **SEX** | 442.0 | 1.468326 | 0.499561 | 1.0000 | 1.0000 | 1.00000 | 2.0000 | 2.000 |
| **BMI** | 442.0 | 26.375792 | 4.418122 | 18.0000 | 23.2000 | 25.70000 | 29.2750 | 42.200 |
| **BP** | 442.0 | 94.647014 | 13.831283 | 62.0000 | 84.0000 | 93.00000 | 105.0000 | 133.000 |
| **S1** | 442.0 | 189.140271 | 34.608052 | 97.0000 | 164.2500 | 186.00000 | 209.7500 | 301.000 |
| **S2** | 442.0 | 115.439140 | 30.413081 | 41.6000 | 96.0500 | 113.00000 | 134.5000 | 242.400 |
| **S3** | 442.0 | 49.788462 | 12.934202 | 22.0000 | 40.2500 | 48.00000 | 57.7500 | 99.000 |
| **S4** | 442.0 | 4.070249 | 1.290450 | 2.0000 | 3.0000 | 4.00000 | 5.0000 | 9.090 |
| **S5** | 442.0 | 4.641411 | 0.522391 | 3.2581 | 4.2767 | 4.62005 | 4.9972 | 6.107 |
| **S6** | 442.0 | 91.260181 | 11.496335 | 58.0000 | 83.2500 | 91.00000 | 98.0000 | 124.000 |
| **Y** | 442.0 | 152.133484 | 77.093005 | 25.0000 | 87.0000 | 140.50000 | 211.5000 | 346.000 |

**输出：**
此时，因变量的均值为 152.13，标准差为 77.09。因此，一个均方根误差小于 77.09 的训练模型将优于基线。接下来，我们将分离特征和标签。这里，标签是连续值，因为这是一个回归问题：

**代码：**
```python
X=dataset.iloc[:,:-1]
y = dataset.iloc[:,-1]
```

变量 "X" 包含除最后一列之外的所有列，最后一列被分离并存储在变量 "y" 中。

#### 训练-测试拆分

**代码：**
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2,
                                                    random_state=110)
```

在上面的代码中，我们使用了 sklearn 的 model_selection 库中一个名为 `train_test_split()` 的模块。`train_test_split()` 模块接受特征、标签和拆分比例，我们分别传入了 X、y 和 0.2。我们还使用了一个名为 `random_state` 的变量。这是因为 `train_test_split` 模块会随机地将数据点分配给训练集和测试集。传递 `random_state` 参数将保持随机性恒定，这样每次使用相同的随机状态值，我们都会获得相同的拆分。该模块将产生四个变量（即 `X_train`），其中包含一组用于与 `y_train` 一起训练模型的特征。`y_train` 又包含它们各自的标签，而 `X_test` 和 `y_test` 是测试数据的一部分。模型将使用这些数据进行评估。

### 训练模型

我们之前已经讨论了使用 Scikit-Learn 训练模型的基本流程。以下是步骤的执行：

from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)

我们首先从sklearn的linear_model库中导入“LinearRegression”类，并在第二行将其实例化为“regressor”。然后，我们将训练特征和相应的标签传递给该类的“.fit()”方法。“fit()”方法将使用提供的数据训练模型。sklearn包非常用户友好，仅用三行代码，我们就成功训练了模型。训练模型之后，下一步是使用测试数据来评估模型。

### 模型评估

sklearn的模型类有一个“.predict()”方法，它根据提供的特征预测值。我们将利用此方法基于“X_test”数据预测值，并将其与“y_test”标签进行比较。

```
predictions=regressor.predict(X_test)
plt.scatter(y_test, predictions,color='k')
plt.xlabel('Test Data')
plt.ylabel('Predicted Data')
plt.title('Test Data Vs. Predicted Data')
plt.show()
```

![](img/4e70e3dd368f8cba26a870b933696bfa_186_0.png)

图 8.9 预测值与原始值的比较。

在上面的代码中，我们使用Matplotlib的scatter方法绘制了预测值和原始值。对于一个零误差的模型，我们将得到一条对角线，而在图8.9生成的图中，值分布在对角线周围，但呈现出向对角线集中的趋势。对该模型的视觉评估并不能提供关于模型误差的精确洞察。在这种情况下，我们使用定量度量。从定量角度看，误差是预测值与原始值之间的差异。误差的一个标准度量是所有这些差异的均值或平均值。在评估预测连续值的模型时，使用三种类型的定量值：平均绝对误差或平均和误差、均方误差和均方根误差。这些误差可以使用sklearn的metrics库中的方法计算。

```
Code:
from sklearn import metrics
print('Mean Absolute Error:',
      metrics.mean_absolute_error(y_test,predictions))
print('Mean Squared Error:',
      metrics.mean_squared_error(y_test, predictions))
print('Root Mean Squared Error:',
      np.sqrt(metrics.mean_squared_error(y_test, predictions)))
```

```
Output:
Mean Absolute Error: 39.22466065716574
Mean Squared Error: 2228.0908310594655
Root Mean Squared Error: 47.202657033894454
```

在讨论多元线性回归时，我们在介绍部分学习了可以预测“y”值的超平面方程。这些方程包含截距和每个特征的系数。这些系数可以让我们了解各个特征的重要性。我们可以使用模型对象的“.intercept_”和“.coef_”来获取截距和系数。

```
Code:
#To retrieve the intercept:
print(regressor.intercept_)
#For retrieving the slope:
print(regressor.coef_)
```

```
Output:
-307.57104546505445
[1.40608997e-01 -2.56128390e+01 5.08771783e+00 1.19293496e+00
-1.08819176e+00 8.03227722e-01 4.24108443e-02 4.53744471e+00
6.51304992e+01 3.71060693e-01]
```

上面的代码打印了训练后模型的截距和系数。让我们将这些与特征对应起来。

```
Code:
coeff_df = pd.DataFrame(regressor.coef_.T, X.columns, columns=['Coefficient'])
coeff_df
```

#### 表 8.2

特征及其系数

| 特征 | 系数 |
|---|---|
| 年龄 | 0.140609 |
| 性别 | -25.612839 |
| BMI | 5.087718 |
| 血压 | 1.192935 |
| S1 | -1.088192 |
| S2 | 0.803228 |
| S3 | 0.042411 |
| S4 | 4.537445 |
| S5 | 65.130499 |
| S6 | 0.371061 |

**输出：**
特征S5具有最高的系数（即65.13）。这可以解释为，如果其他特征为单位值，处方药物拉莫三嗪会使疾病进展的风险增加约65倍（表8.2）。

#### 表 8.3

高尔顿身高数据

| 家庭 | 父亲 | 母亲 | 性别 | 身高 | 子女数 |
|---|---|---|---|---|---|
| 0 | 1 | 78.5 | 67.0 | M | 73.2 | 4 |
| 1 | 1 | 78.5 | 67.0 | F | 69.2 | 4 |
| 2 | 1 | 78.5 | 67.0 | F | 69.0 | 4 |
| 3 | 1 | 78.5 | 67.0 | F | 69.0 | 4 |
| 4 | 2 | 75.5 | 66.5 | M | 73.5 | 4 |

### 基于父母身高预测子女身高

在这个项目中，我们将使用著名的高尔顿身高数据（Galton, 2017, 1886），其中弗朗西斯·高尔顿记录了父母及其子女的身高，并引入了回归的概念。数据随本章的Jupyter Notebook一起在补充文件中提供。让我们在下面读取数据集：

```
dataset = pd.read_csv('Galton.txt', delimiter='\t')
dataset.head()
```

**输出：**
该数据集包含五列。第一列包含家庭ID；第二列和第三列分别是父亲和母亲的身高；接下来的两列是性别和孩子的身高；最后一列是兄弟姐妹的数量（表8.3）。

```
dataset.describe().T
```

**输出：**
该数据集有898个观测值。接下来，我们将使用Seaborn的pairplot方法对数据进行一定的可视化检查（表8.4）。

#### 表 8.4

高尔顿身高数据集简要描述

| | 计数 | 均值 | 标准差 | 最小值 | 25% | 50% | 75% | 最大值 |
|---|---|---|---|---|---|---|---|---|
| 父亲 | 898.0 | 69.232851 | 2.470256 | 62.0 | 68.0 | 69.0 | 71.0 | 78.5 |
| 母亲 | 898.0 | 64.084410 | 2.307025 | 58.0 | 63.0 | 64.0 | 65.5 | 70.5 |
| 身高 | 898.0 | 66.760690 | 3.582918 | 56.0 | 64.0 | 66.5 | 69.7 | 79.0 |
| 子女数 | 898.0 | 6.135857 | 2.685156 | 1.0 | 4.0 | 6.0 | 8.0 | 15.0 |

```
Code:
sns.pairplot(dataset,hue='Gender')
```

输出：
图8.10说明，根据性别划分的特征分布存在显著差异。因此，我们将构建两个模型——一个用于预测男孩身高，另一个用于预测女孩身高。为此，我们将根据性别拆分数据集。

![](img/4e70e3dd368f8cba26a870b933696bfa_189_0.png)

图 8.10 高尔顿身高数据集的配对图，用于可视化各特征之间的关系。

```
Code:
boys = dataset[dataset['Gender']=='M']
boys.info()
```

```
Output:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 465 entries, 0 to 894
Data columns (total 6 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Family        465 non-null    object 
 1   Father        465 non-null    float64
 2   Mother        465 non-null    float64
 3   Gender        465 non-null    object 
 4   Height        465 non-null    float64
 5   Kids          465 non-null    int64  
dtypes: float64(3), int64(1), object(2)
memory usage: 25.4+ KB
```

```
Code:
girls = dataset[dataset['Gender']=='F']
girls.info()
```

```
Output:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 433 entries, 1 to 897
Data columns (total 6 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Family        433 non-null    object 
 1   Father        433 non-null    float64
 2   Mother        433 non-null    float64
 3   Gender        433 non-null    object 
 4   Height        433 non-null    float64
 5   Kids          433 non-null    int64  
dtypes: float64(3), int64(1), object(2)
memory usage: 23.7+ KB
```

我们可以观察到，“boys”数据集包含465个观测值，“girls”数据集包含433个观测值。我们将首先开始构建男孩的模型：

### 预测儿子的身高

```
Code:
X = boys[['Father','Mother']]
y = boys[['Height']]
```

我们将“X”指定为自变量，“y”指定为因变量或标签。下一步是将数据集拆分为测试集和训练集。

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=110)
```

接下来，我们导入LinearRegression模块并训练模型。

```
from sklearn.linear_model import LinearRegression
regressor = LinearRegression()
regressor.fit(X_train, y_train)
```

模型训练完成后，让我们获取模型的截距和系数。

```
print(regressor.intercept_)
coeff_df = pd.DataFrame(regressor.coef_.T, X.columns, columns=['Coefficient'])
coeff_df
```

输出：
[19.69844015]

#### 表 8.5
男孩身高预测模型的系数

| | 系数 |
|---|---|
| 父亲 | 0.421263 |
| 母亲 | 0.317899 |

因此，根据截距和系数，我们现在可以计算出一个基于父母身高估算男孩身高的方程（表8.5）：

男孩身高 = 19.69 + (0.42 * 父亲身高) + (0.31 * 母亲身高)

我们根据上述方程预测了男孩的身高。
接下来，让我们使用三种定量指标来评估模型：

```
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, predictions))
print('Mean Squared Error:', metrics.mean_squared_error(y_test, predictions))
print('Root Mean Squared Error:', np.sqrt(metrics.mean_squared_error(y_test, predictions)))
```

输出：
Mean Absolute Error: 1.7284131207951459
Mean Squared Error: 4.724556054413049
Root Mean Squared Error: 2.1736043923430612

我们可以观察到均方根误差为2.17；因此，我们的模型存在± 2.17英寸的误差。接下来，我们将研究如何对新数据进行预测。假设我们已知父亲和母亲的身高值，我们的目标是预测他们儿子的身高。

```
Code:
father_height=70
mother_height=65
son_height=regressor.predict(np.array([[father_height,mother_height]]))
print(son_height)
```

```
Output:
[[69.85026337]]
```

我们必须在模型类的`.predict()`方法中使用父亲和母亲的身高。需要注意的是，我们传递的值是嵌套数组，这是因为`predict`方法接受一个行或观测值的数组或列表来预测结果。

### 预测女儿的身高

在本节中，我们将构建预测女孩身高的模型。流程与之前类似。首先，我们将分配因变量和自变量的值。其次，我们将数据集拆分为测试数据和训练数据，然后使用`fit()`方法和训练数据训练模型。最后，我们将使用测试集的独立特征来预测值。

```
Code:
X = girls[['Father', 'Mother']]
y = girls[['Height']]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=110)
regressor = LinearRegression()
regressor.fit(X_train, y_train)
predictions=regressor.predict(X_test)
```

正如我们在儿子身高预测案例中所完成的那样，我们也将尝试基于截距和系数来计算一个方程，用于计算女儿的身高。

```
Code:
#To retrieve the intercept:
print(regressor.intercept_)
coeff_df = pd.DataFrame(regressor.coef_.T, X.columns, columns=['Coefficient'])
coeff_df
```

```
Output:
[17.53100477]
```

**表 8.6**
女儿身高预测模型的截距和特征系数

| | 系数 |
|---|---|
| 父亲 | 0.407072 |
| 母亲 | 0.287763 |

因此，女儿身高的估计方程将是（表 8.6）：

女儿身高 = 17.53 + (0.40 * 父亲身高) + (0.28 * 母亲身高)

让我们使用三个指标来评估这个模型：

```
Code:
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, predictions))
print('Mean Squared Error:', metrics.mean_squared_error(y_test, predictions))
print('Root Mean Squared Error:', np.sqrt(metrics.mean_squared_error(y_test, predictions)))
```

```
Output:
Mean Absolute Error: 1.5923427908120276
Mean Squared Error: 4.102869748180959
Root Mean Squared Error: 2.0255541829783175
```

我们可以识别出均方根误差为2.02；因此，我们的模型在预测女儿身高时存在± 2.02英寸的误差。

我们已经研究过，线性回归不仅可以用于预测连续变量，其系数还可以提供关于每个特征在计算输出值中的重要性或作用的有用信息。我们还可以为问题推导出估计的线性方程，从而对问题获得清晰的见解。在接下来的四章中，我们将学习用于监督分类的机器学习算法。机器学习项目的工作流程和sklearn方法的流程将几乎保持类似。

### 练习

- 1. 机器学习的定义是什么？
- 2. 如何使用测试集评估基于分类的模型？
- 3. 模型的参数优化是提高模型性能的最重要因素之一。如何优化参数？
- 4. 哪种类型的数据不适合机器学习任务？
- 5. 解释典型机器学习实施的一般步骤。
- 6. sklearn中用于处理器和估计器的"fit"函数有什么区别？
- 7. 使用线性回归模型，使用"diabetes.txt"数据集预测"BP"。
- 8. 找出对预测"BP"贡献最大的特征。

### 参考文献

Bergstra, J. & Bengio, Y. (2012). Random search for hyper-parameter optimization. *The Journal of Machine Learning Research*, 13(1), 281–305.
Efron, B., Hastie, T., Johnstone, I., & Tibshirani, R (2004). Least angle regression *Annals of Statistics*, 32(2), 407–449. doi:10.1214/009053604000000067. Retrieved from https://projecteuclid.org/euclid.aos/1083178935.
Galton, F. (1886). Regression towards mediocrity in hereditary stature. *The Journal of the Anthropological Institute of Great Britain and Ireland*. https://doi.org/10.2307/2841583.
Galton, F. (2017). *Galton height data*. Harvard Dataverse. https://doi.org/10.7910/DVN/T0HSJ1.
Smith, J. W., Everhart, J. E., Dickson, W. C., Knowler, W. C., & Johannes, R. S. (1988). Using the ADAP learning algorithm to forecast the onset of diabetes mellitus. In *Proceedings of the Annual Symposium on Computer Applications in Medical Care*, pp. 261–265.

![](img/4e70e3dd368f8cba26a870b933696bfa_194_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 9 逻辑回归

### 引言

在上一章中，我们学习了线性回归，我们预测连续变量，正如我们基于父母身高预测疾病进展以及儿子和女儿的身高时所做的那样。在本章中，我们将看到分类问题或预测分类值的问题。在分类中，我们根据观测值的特征来预测新观测值所属的类别。

对垃圾邮件或正常邮件进行分类、预测肿瘤是良性还是恶性、以及预测一个人是否患有疾病，这些都是分类问题的一些例子。这些通常被称为二元分类——其中我们有两个类别。通常，我们将两个类别表示为“0”和“1”。例如，如果肿瘤是良性的，则将其分配给类别“0”，如果是恶性的，则分配给类别“1”。因此，模型必须预测输出值“0”或“1”。线性回归方程的输出范围可以从负无穷到正无穷，因此我们不能使用该函数。因此，对于分类，我们使用称为sigmoid函数的逻辑函数。它具有如图9.1所示的S形曲线。

如图9.1所示，对于任何x值，输出将始终在“0”和“1”之间。假设我们想预测肿瘤是良性（即“0”）还是恶性（即“1”），那么sigmoid函数将给出0到1之间的值。因此，我们必须设置一个阈值来仅获取0和1的值。最常见的阈值是0.5，如果值<0.5，则将其分配给0类，如果值大于或等于0.5，则将其分类为1类。sigmoid函数的输出值也被视为属于特定类别的概率。

![](img/4e70e3dd368f8cba26a870b933696bfa_195_0.png)

**图 9.1** 逻辑函数或Sigmoid函数。

![](img/4e70e3dd368f8cba26a870b933696bfa_196_0.png)

**图 9.2** 线性回归函数和逻辑回归函数。

普通的线性回归模型无法准确执行此分类任务，但可以将其放入sigmoid函数中以实现所需目标。让我们通过一个例子进一步理解这一点：
假设我们有一个关于肿瘤恶性程度与肿瘤扩散的虚拟数据集。肿瘤扩散是一个自变量，我们的函数基于此预测肿瘤是否为恶性。恶性肿瘤分配值“1”，良性肿瘤表示为“0”。图9.2中的两个图都说明了两个变量之间的关系。图9.2a显示了线性回归函数的拟合，正如我们之前讨论的，这是一个糟糕的拟合。相反，我们可以将线性回归转换为逻辑回归曲线。在图9.2b中，我们可以注意到，我们使用逻辑函数转换后的线性回归函数提供了0到1之间的值。除了系数，逻辑回归还提供了一个概率值，该值显示了模型对其预测的置信度。接下来，我们将使用sklearn库实现逻辑回归。

### 使用Sklearn实现逻辑回归

我们将在本部分使用的数据集包含13个独立特征，用于预测心脏病（Detrano et al., 1989）。该数据集可以在UCI机器学习库（Dua and Graff, 2017）中找到，这是一个寻找用于机器学习任务的真实世界数据集的热门场所。该数据集也作为本章的补充文件提供。我们将使用此数据集作为练习数据集，以检查其他分类算法以及其他真实世界数据的示例。让我们将此数据集加载到数据框中。

```
dataset = pd.read_csv('heart.csv')
dataset.head()
```

**表 9.1**
心脏病数据集

| | 年龄 | 性别 | cp | trestbps | chol | fbs | restecg | thalach | exang | oldpeak | slope | ca | thal | 目标 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 63 | 1 | 3 | 145 | 233 | 1 | 0 | 150 | 0 | 2.3 | 0 | 0 | 1 | 1 |
| 1 | 37 | 1 | 2 | 130 | 250 | 0 | 1 | 187 | 0 | 3.5 | 0 | 0 | 2 | 1 |
| 2 | 41 | 0 | 1 | 130 | 204 | 0 | 0 | 172 | 0 | 1.4 | 2 | 0 | 2 | 1 |
| 3 | 56 | 1 | 1 | 120 | 236 | 0 | 1 | 178 | 0 | 0.8 | 2 | 0 | 2 | 1 |
| 4 | 57 | 0 | 0 | 120 | 354 | 0 | 1 | 163 | 1 | 0.6 | 2 | 0 | 2 | 1 |

### 输出：

我们可以观察到，该数据集包含诸如年龄、性别、胸痛（cp）、静息血压（trestbps）、血清胆固醇（chol）、空腹血糖（fbs）、静息心电图结果（restecg）、达到的最大心率（thalach）、运动诱发的心绞痛（exang）、运动相对于静息引起的ST段压低（oldpeak）、运动高峰ST段的斜率（slope）、通过透视法显影的主要血管数量（0-3）（ca），以及最后的目标变量——其中“0”代表正常个体，“1”代表患有心脏病（表9.1）。

```
Code:
dataset['target'].value_counts()
```

```
Output:
1    165
0    138
Name: target, dtype: int64
```

数据框的`.value_counts()`方法提供了序列中唯一值的频率。如上所示，我们有165个正实例和138个负实例。在训练分类器之前，我们需要设定一个基线准确率。当模型准确率低于基线时，该模型是不可接受的。基线准确率通常是数据集中多数类的百分比。在这个例子中，基线准确率将是165/303，即54%。

对连续变量及其与其他变量和类别关系的可视化，为我们提供了数据集的概览。我们可以使用Seaborn的`pairplot`来实现这一目标。

```
Code:
sns.pairplot(dataset[['age','trestbps','chol','thalach','oldpeak','target']],
hue = 'target')
```

```
Output:
```

图9.3显示目标类别之间存在重叠。因变量之间几乎没有相关性。然而，类别之间的差异是可区分的，这是一个优势。

下一步是将数据划分为自变量和因变量。除最后一列外的所有列都是自变量和特征，而最后一列或目标列是标签。

```
Code:
X = dataset.iloc[:,:-1]
print(X.info())
y = dataset.iloc[:,-1]
```

```
Output:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 303 entries, 0 to 302
Data columns (total 13 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   age               303 non-null    int64
 1   sex               303 non-null    int64
 2   cp                303 non-null    int64
 3   trestbps          303 non-null    int64
 4   chol              303 non-null    int64
 5   fbs               303 non-null    int64
 6   restecg           303 non-null    int64
 7   thalach           303 non-null    int64
 8   exang             303 non-null    int64
 9   oldpeak           303 non-null    float64
 10  slope             303 non-null    int64
 11  ca                303 non-null    int64
 12  thal              303 non-null    int64
dtypes: float64(1), int64(12)
memory usage: 30.9 KB
None
```

因此，我们有13个特征和303个观测值，可能没有空值，因为“非空计数”列对所有特征的计数都相等。

### 训练集-测试集划分

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)
```

### 训练逻辑回归模型

“LogisticRegression”类存在于sklearn包的“linear_model”库中。

```
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
classifier.fit(X_train, y_train)
```

在这个例子中，我们构建了分类器对象，并使用“logistic_regression”类的“fit()”方法在训练集上对其进行了训练。

### 模型评估

为了评估模型，我们将新生成的值与原始值进行比较。在分类任务的情况下，这些值在混淆矩阵中相互比较。回顾第8章，混淆矩阵由真阳性、真阴性、假阳性和假阴性的值构成（图8.3，表9.2）。

```
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, accuracy_score
cm = confusion_matrix(y_test, y_pred)
print(cm)
accuracy_score(y_test, y_pred)
```

#### 表9.2

混淆矩阵

| | 实际阳性 (1) | 实际阴性 (0) |
|---|---|---|
| **预测阳性 (1)** | 真阳性 (TP) | 假阳性 (FP) |
| **预测阴性 (0)** | 假阴性 (FN) | 真阴性 (TN) |

输出：
[[24  9]
 [ 3 40]]
0.8421052631578947

在上面的代码中，我们首先使用测试集预测结果。sklearn包提供了多种评估模型的方法。正如我们在前一章所学，metrics库包含了所有这些方法。这些方法使用预测值和原始值，然后返回评估结果。“confusion_matrix”和“accuracy_score”就是其中的两个方法。这里，我们模型的准确率是0.84或84%。在第8章中，我们还讨论了用于评估模型的各种数学模型，如精确率、召回率、F1分数等。

metrics库有一个“classification_report”方法，它计算上述所有值，并以方便、可呈现的方式提供。

```
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

输出：
              precision    recall  f1-score   support

           0       0.89      0.73      0.80        33
           1       0.82      0.93      0.87        43

    accuracy                           0.84        76
   macro avg       0.85      0.83      0.83        76
weighted avg       0.85      0.84      0.84        76

此方法也使用预测值和原始值来生成报告。该报告包含每个类别的相应值，以及加权平均值或整个模型的值。

### 获取截距和系数

与线性回归类似，逻辑回归也提供截距和系数。

```
#获取截距：
print(classifier.intercept_)
#获取斜率：
print(classifier.coef_)
```

输出：
[0.01939654]
[[ 0.0122945 -1.54987762  0.81951552 -0.00694753 -0.00419397 -0.39621953
  0.27023142  0.02894972 -0.78611352 -0.56529797  0.25414543 -0.7385799
 -0.7680082 ]]

```
coeff_df = pd.DataFrame(classifier.coef_.T, X.columns,
                        columns=['Coefficient'])
coeff_df = coeff_df.sort_values(by = ['Coefficient'], ascending=False)
coeff_df
```

输出：
在这一部分，我们根据系数对特征进行了排序，看起来胸痛是心脏病的主要症状之一，其次是静息心电图结果（表9.3）。让我们可视化这些特征在两个类别中的分布。

```
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(10,4))
```

#### 表9.3

从逻辑回归中获取的特征系数

| 特征 | 系数 |
|---|---|
| cp | 0.819516 |
| restecg | 0.270231 |
| slope | 0.254145 |
| thalach | 0.028950 |
| age | 0.012294 |
| chol | -0.004194 |
| trestbps | -0.006948 |
| fbs | -0.396220 |
| oldpeak | -0.565298 |
| ca | -0.738580 |
| thal | -0.768008 |
| exang | -0.786114 |
| sex | -1.549878 |

```
sns.countplot(x="cp", hue="target", data=dataset, ax=axes[0])
sns.boxplot(y='thalach', x='target',
            data=dataset, palette="coolwarm", ax=axes[1])
fig.tight_layout()
```

**输出：**
由于胸痛是一个分类特征，我们需要绘制一个计数图，并显示胸痛绘制的类别中每个类别的计数。从图9.4a的计数图中，我们可以观察到，对于“0”类胸痛，心脏病的计数较少。随着胸痛类别变为“1”，心脏病的计数也增加。在图9.4b中，我们看到了静息心电图结果相对于目标的箱线图。分布的差异是可见的。静息心电图测量值较低表明心脏病的概率较低，反之亦然。

### 数据缩放

数据缩放使变量的范围变得均匀。在这个例子中，我们有12个特征。让我们使用Pandas的`.describe()`函数来研究它们的分布。

#### 表 9.4

心脏病数据集的标准统计量

| | 计数 | 均值 | 标准差 | 最小值 | 25% | 50% | 75% | 最大值 |
|---|---|---|---|---|---|---|---|---|
| age | 303.0 | 54.366337 | 9.082101 | 29.0 | 47.5 | 55.0 | 61.0 | 77.0 |
| sex | 303.0 | 0.683168 | 0.466011 | 0.0 | 0.0 | 1.0 | 1.0 | 1.0 |
| cp | 303.0 | 0.966997 | 1.032052 | 0.0 | 0.0 | 1.0 | 2.0 | 3.0 |
| trestbps | 303.0 | 131.623762 | 17.538143 | 94.0 | 120.0 | 130.0 | 140.0 | 200.0 |
| chol | 303.0 | 246.264026 | 51.830751 | 126.0 | 211.0 | 240.0 | 274.5 | 564.0 |
| fbs | 303.0 | 0.148515 | 0.356198 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 |
| restecg | 303.0 | 0.528053 | 0.525860 | 0.0 | 0.0 | 1.0 | 1.0 | 2.0 |
| thalach | 303.0 | 149.646865 | 22.905161 | 71.0 | 133.5 | 153.0 | 166.0 | 202.0 |
| exang | 303.0 | 0.326733 | 0.469794 | 0.0 | 0.0 | 0.0 | 1.0 | 1.0 |
| oldpeak | 303.0 | 1.039604 | 1.161075 | 0.0 | 0.0 | 0.8 | 1.6 | 6.2 |
| slope | 303.0 | 1.399340 | 0.616226 | 0.0 | 1.0 | 1.0 | 2.0 | 2.0 |
| ca | 303.0 | 0.729373 | 1.022606 | 0.0 | 0.0 | 0.0 | 1.0 | 4.0 |
| thal | 303.0 | 2.313531 | 0.612277 | 0.0 | 2.0 | 2.0 | 3.0 | 3.0 |
| target | 303.0 | 0.544554 | 0.498835 | 0.0 | 0.0 | 1.0 | 1.0 | 1.0 |

```python
dataset.describe().T
```

检查连续特征（如 age、trestbps、chol、thalach 和 oldpeak）的均值、标准差、最小值和最大值列（表 9.4）。所有这些值的范围差异很大，这会影响模型的训练。为了将数据转换到相似的范围，我们执行缩放。Sklearn 的“preprocessing”库中有各种这样的类。请回顾第 8 章中 sklearn 包的预处理类流程。首先，我们将观察“StandardScaler”类，它将所有观测值减去其均值，然后除以标准差，正如我们在第 6 章应用 PCA 之前所学的那样。

```python
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
X_scaled = pd.DataFrame(X_norm, columns=dataset.iloc[:, 0:-1].columns)
X_scaled.describe().T
```

比较表 9.4 和表 9.5，我们可以看到连续值的均值、标准差、最小值和最大值已经改变。现在，观测值被缩放并转换为均匀分布，这是大多数机器学习算法所偏好的。我们可以使用“MinMaxScaler”类将每个特征的数据转换到相同的范围（即 0 到 1 之间）。

```python
from sklearn.preprocessing import MinMaxScaler
sc = MinMaxScaler()
X_minmax = sc.fit_transform(X)
X_minmax = pd.DataFrame(X_minmax, columns=dataset.iloc[:, 0:-1].columns)
X_minmax.describe().T
```

在表 9.6 中，我们可以观察到，如果参考 min 和 max 列，值都在相同的范围内。所有特征的最小值为“0”，最大值为“1”。我们将继续使用标准缩放器的输出，并在缩放后的数据上训练逻辑回归模型。

#### 表 9.5

心脏病数据集标准缩放值的统计量

| | 计数 | 均值 | 标准差 | 最小值 | 25% | 50% | 75% | 最大值 |
|---|---|---|---|---|---|---|---|---|
| age | 303.0 | 4.690051e-17 | 1.001654 | -2.797624 | -0.757280 | 0.069886 | 0.731619 | 2.496240 |
| sex | 303.0 | -1.407015e-16 | 1.001654 | -1.468418 | -1.468418 | 0.681005 | 0.681005 | 0.681005 |
| cp | 303.0 | 2.345026e-17 | 1.001654 | -0.938515 | -0.938515 | 0.032031 | 1.002577 | 1.973123 |
| trestbps | 303.0 | -7.035077e-16 | 1.001654 | -2.148802 | -0.663867 | -0.092738 | 0.478391 | 3.905165 |
| chol | 303.0 | -1.113887e-16 | 1.001654 | -2.324160 | -0.681494 | -0.121055 | 0.545674 | 6.140401 |
| fbs | 303.0 | -2.345026e-17 | 1.001654 | -0.417635 | -0.417635 | -0.417635 | -0.417635 | 2.394438 |
| restecg | 303.0 | 1.465641e-16 | 1.001654 | -1.005832 | -1.005832 | 0.898962 | 0.898962 | 2.803756 |
| thalach | 303.0 | -6.800574e-16 | 1.001654 | -3.439267 | -0.706111 | 0.146634 | 0.715131 | 2.289429 |
| exang | 303.0 | -4.690051e-17 | 1.001654 | -0.696631 | -0.696631 | -0.696631 | 1.435481 | 1.435481 |
| oldpeak | 303.0 | 2.345026e-17 | 1.001654 | -0.896862 | -0.896862 | -0.206705 | 0.483451 | 4.451851 |
| slope | 303.0 | -1.407015e-16 | 1.001654 | -2.274579 | -0.649113 | -0.649113 | 0.976352 | 0.976352 |
| ca | 303.0 | -2.345026e-17 | 1.001654 | -0.714429 | -0.714429 | -0.714429 | 0.265082 | 3.203615 |
| thal | 303.0 | -1.641518e-16 | 1.001654 | -3.784824 | -0.512922 | -0.512922 | 1.123029 | 1.123029 |

#### 表 9.6

心脏病数据集 MinMaxScaler 值的统计量

| | 计数 | 均值 | 标准差 | 最小值 | 25% | 50% | 75% | 最大值 |
|---|---|---|---|---|---|---|---|---|
| age | 303.0 | 0.528465 | 0.189210 | 0.0 | 0.385417 | 0.541667 | 0.666667 | 1.0 |
| sex | 303.0 | 0.683168 | 0.466011 | 0.0 | 0.000000 | 1.000000 | 1.000000 | 1.0 |
| cp | 303.0 | 0.322332 | 0.344017 | 0.0 | 0.000000 | 0.333333 | 0.666667 | 1.0 |
| trestbps | 303.0 | 0.354941 | 0.165454 | 0.0 | 0.245283 | 0.339623 | 0.433962 | 1.0 |
| chol | 303.0 | 0.274575 | 0.118335 | 0.0 | 0.194064 | 0.260274 | 0.339041 | 1.0 |
| fbs | 303.0 | 0.148515 | 0.356198 | 0.0 | 0.000000 | 0.000000 | 0.000000 | 1.0 |
| restecg | 303.0 | 0.264026 | 0.262930 | 0.0 | 0.000000 | 0.500000 | 0.500000 | 1.0 |
| thalach | 303.0 | 0.600358 | 0.174849 | 0.0 | 0.477099 | 0.625954 | 0.725191 | 1.0 |
| exang | 303.0 | 0.326733 | 0.469794 | 0.0 | 0.000000 | 0.000000 | 1.000000 | 1.0 |
| oldpeak | 303.0 | 0.167678 | 0.187270 | 0.0 | 0.000000 | 0.129032 | 0.258065 | 1.0 |
| slope | 303.0 | 0.699670 | 0.308113 | 0.0 | 0.500000 | 0.500000 | 1.000000 | 1.0 |
| ca | 303.0 | 0.182343 | 0.255652 | 0.0 | 0.000000 | 0.000000 | 0.250000 | 1.0 |
| thal | 303.0 | 0.771177 | 0.204092 | 0.0 | 0.666667 | 0.666667 | 1.000000 | 1.0 |

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X_norm, y, test_size = 0.2, random_state = 0)
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
classifier.fit(X_train, y_train)
y_pred = classifier.predict(X_test)
```

一旦模型在缩放后的数据上训练完成，我们可以再次评估它，以确认我们是否改进了模型：

```python
from sklearn.metrics import confusion_matrix, classification_report
cm = confusion_matrix(y_test, y_pred)
print(cm)
print(classification_report(y_test, y_pred))
```

输出：
[[21  6]
 [ 3 31]]

| | 精确率 | 召回率 | F1分数 | 支持数 |
|---|---|---|---|---|
| 0 | 0.88 | 0.78 | 0.82 | 27 |
| 1 | 0.84 | 0.91 | 0.87 | 34 |
| 准确率 | | | 0.85 | 61 |
| 宏平均 | 0.86 | 0.84 | 0.85 | 61 |
| 加权平均 | 0.85 | 0.85 | 0.85 | 61 |

通过缩放数据，我们获得了相对于未缩放数据 1% 的改进。这表明逻辑回归对数据缩放不太敏感，不像某些算法（如人工神经网络）那样对数据缩放高度敏感。我们将在第 14 章中进一步讨论这些内容。

### 预测新结果

我们可以使用算法类的“predict”方法来预测结果。为了展示预测示例，我们将研究数据集中的一个观测值。

```python
dataset.iloc[1,:]
```

输出：
age          37.0
sex           1.0
cp            2.0
trestbps    130.0
chol        250.0
fbs           0.0
restecg       1.0
thalach     187.0
exang         0.0
oldpeak       3.5
slope         0.0
ca            0.0
thal          2.0
target        1.0
Name: 1, dtype: float64

我们认识到数据应该以嵌套数组的形式提供，因为“predict”方法需要一个实例数组作为输入。

```python
new_data=dataset.iloc[1,:-1].values
classifier.predict(sc.transform([new_data]))
```

输出：
array([1], dtype=int64)

模型预测该观测值属于类别“1”（即患有心脏病）。逻辑回归还可以提供观测值属于预测类别的概率。这可以使用“predict_proba()”方法获取。

```python
classifier.predict_proba(sc.transform([new_data]))
```

输出：
array([[0.27675793, 0.72324207]])

输出结果表明，该观测值有27%的概率属于类别“0”，73%的概率属于类别“1”。由于属于类别1的概率高于50%，因此该观测值被分配到类别“1”。

### 使用逻辑回归进行乳腺癌预测

在本项目中，我们将使用威斯康星乳腺癌（诊断）数据集（Dua and Graff, 2017; Mangasarian et al., 1995），该数据集可在UCI机器学习库中公开获取。该数据集包含从乳腺良性与恶性肿瘤细胞图像中提取的30个衍生特征。共有569个观测值，我们将应用逻辑回归将这些观测值分类为良性肿瘤或恶性肿瘤。

```python
Code:
dataset = pd.read_csv('Breast_Cancer.csv')
dataset.head().T
Output:
```

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| **id** | 842302 | 842517 | 84300903 | 84348301 | 84358402 |
| **diagnosis** | M | M | M | M | M |
| **radius_mean** | 17.99 | 20.57 | 19.69 | 11.42 | 20.29 |
| **texture_mean** | 10.38 | 17.77 | 21.25 | 20.38 | 14.34 |
| **perimeter_mean** | 122.8 | 132.9 | 130 | 77.58 | 135.1 |
| **area_mean** | 1001 | 1326 | 1203 | 386.1 | 1297 |
| **smoothness_mean** | 0.1184 | 0.08474 | 0.1096 | 0.1425 | 0.1003 |
| **compactness_mean** | 0.2776 | 0.07864 | 0.1599 | 0.2839 | 0.1328 |
| **concavity_mean** | 0.3001 | 0.0869 | 0.1974 | 0.2414 | 0.198 |
| **concave points_mean** | 0.1471 | 0.07017 | 0.1279 | 0.1052 | 0.1043 |
| **symmetry_mean** | 0.2419 | 0.1812 | 0.2069 | 0.2597 | 0.1809 |
| **fractal_dimension_mean** | 0.07871 | 0.05667 | 0.05999 | 0.09744 | 0.05883 |
| **radius_se** | 1.095 | 0.5435 | 0.7456 | 0.4956 | 0.7572 |
| **texture_se** | 0.9053 | 0.7339 | 0.7869 | 1.156 | 0.7813 |
| **perimeter_se** | 8.589 | 3.398 | 4.585 | 3.445 | 5.438 |
| **area_se** | 153.4 | 74.08 | 94.03 | 27.23 | 94.44 |
| **smoothness_se** | 0.006399 | 0.005225 | 0.00615 | 0.00911 | 0.01149 |
| **compactness_se** | 0.04904 | 0.01308 | 0.04006 | 0.07458 | 0.02461 |
| **concavity_se** | 0.05373 | 0.0186 | 0.03832 | 0.05661 | 0.05688 |
| **concave points_se** | 0.01587 | 0.0134 | 0.02058 | 0.01867 | 0.01885 |
| **symmetry_se** | 0.03003 | 0.01389 | 0.0225 | 0.05963 | 0.01756 |
| **fractal_dimension_se** | 0.006193 | 0.003532 | 0.004571 | 0.009208 | 0.005115 |
| **radius_worst** | 25.38 | 24.99 | 23.57 | 14.91 | 22.54 |
| **texture_worst** | 17.33 | 23.41 | 25.53 | 26.5 | 16.67 |
| **perimeter_worst** | 184.6 | 158.8 | 152.5 | 98.87 | 152.2 |
| **area_worst** | 2019 | 1956 | 1709 | 567.7 | 1575 |
| **smoothness_worst** | 0.1622 | 0.1238 | 0.1444 | 0.2098 | 0.1374 |
| **compactness_worst** | 0.6656 | 0.1866 | 0.4245 | 0.8663 | 0.205 |
| **concavity_worst** | 0.7119 | 0.2416 | 0.4504 | 0.6869 | 0.4 |
| **concave points_worst** | 0.2654 | 0.186 | 0.243 | 0.2575 | 0.1625 |
| **symmetry_worst** | 0.4601 | 0.275 | 0.3613 | 0.6638 | 0.2364 |
| **fractal_dimension_worst** | 0.1189 | 0.08902 | 0.08758 | 0.173 | 0.07678 |
| **Unnamed: 32** | NaN | NaN | NaN | NaN | NaN |

该数据集包含33个特征。我们可以观察到名为“id”和“Unnamed:32”的特征是不需要的。让我们将它们移除。

```python
dataset = dataset.drop(['id','Unnamed: 32'],axis=1)
dataset['diagnosis'].value_counts()
```

```
B    357
M    212
Name: diagnosis, dtype: int64
```

我们获得了357个标记为“B”的良性实例和212个标记为“M”的恶性实例。因此，模型的基准准确率为62.7%。为了提高模型的准确性，我们将遵循机器学习项目的一般工作流程。

```python
X = dataset.iloc[:,1:]
y = dataset.iloc[:,0]
```

我们将数据分离为自变量和因变量。

```python
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
```

接下来，我们对特征应用了StandardScaler。此外，数据将被分为训练集和测试集，然后使用训练集训练模型。

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X_norm, y, test_size = 0.2, random_state = 0)
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression(random_state = 0)
classifier.fit(X_train, y_train)
```

### 模型评估

```python
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
cm = confusion_matrix(y_test, y_pred)
print(cm)
print(classification_report(y_test, y_pred))
```

```
[[65  2]
 [ 2 45]]
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| B | 0.97 | 0.97 | 0.97 | 67 |
| M | 0.96 | 0.96 | 0.96 | 47 |
| accuracy | | | 0.96 | 114 |
| macro avg | 0.96 | 0.96 | 0.96 | 114 |
| weighted avg | 0.96 | 0.96 | 0.96 | 114 |

在这个分类任务中，我们达到了96%的准确率，这比之前62.7%的基准准确率要好得多。现在，我们将通过检索系数来识别对肿瘤类别预测影响更大的信息性特征。

```python
Code:
coeff_df = pd.DataFrame(classifier.coef_.T, X.columns,
columns=['Coefficient'])
coeff_df =coeff_df.sort_values(by=['Coefficient'],ascending=False)
coeff_df
```

Output:
从系数表中可以检测到，特征“radius_se”和“texture_worst”对确定乳腺肿瘤的恶性程度有主要贡献（表9.7）。半径决定了细胞的大小，而纹理是细胞图像的对比度。有关特征的更多信息，读者可以参考 https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)。

```python
Code:
fig, axes = plt.subplots(nrows=1, ncols=2,figsize=(10,4))
sns.boxplot(x="radius_se", y="diagnosis", data=dataset,ax=axes[0])
sns.boxplot(x='texture_worst',y='diagnosis',
           data=dataset,ax=axes[1])
fig.tight_layout()
```

#### 表 9.7
乳腺癌预测的特征系数

| 特征 | 系数 |
|---|---|
| radius_se | 1.376258 |
| texture_worst | 1.058625 |
| area_se | 0.994695 |
| concave points_worst | 0.987129 |
| radius_worst | 0.922528 |
| area_worst | 0.909691 |
| concavity_worst | 0.870952 |
| concave points_mean | 0.843549 |
| perimeter_se | 0.812926 |
| perimeter_worst | 0.758439 |
| concavity_mean | 0.676390 |
| fractal_dimension_worst | 0.597940 |
| smoothness_worst | 0.536471 |
| symmetry_worst | 0.522836 |
| texture_mean | 0.494943 |
| area_mean | 0.395679 |
| symmetry_mean | 0.334403 |
| radius_mean | 0.325119 |
| perimeter_mean | 0.317433 |
| concave points_se | 0.225080 |
| smoothness_mean | 0.188723 |
| compactness_worst | 0.028397 |
| texture_se | -0.045093 |
| concavity_se | -0.102279 |
| symmetry_se | -0.141223 |
| fractal_dimension_mean | -0.209551 |
| smoothness_se | -0.257041 |
| compactness_mean | -0.436253 |
| compactness_se | -0.671800 |
| fractal_dimension_se | -0.872027 |

![](img/4e70e3dd368f8cba26a870b933696bfa_208_0.png)

图 9.5 特征“radius_se”和“texture_worst”相对于目标类别的数据分布。

**输出：**
在图9.5中，我们可以可视化特征“radius_se”和“texture_worst”在恶性和良性类别中的分布情况。平均而言，恶性细胞比良性细胞更大。
在本章中，我们讨论了逻辑回归及其使用sklearn的实现。我们使用了各种数学模型来评估分类模型。逻辑回归广泛用于确定研究中重要的自变量。逻辑回归属于线性函数分类器的范畴，在类别线性不可分的数据上训练较为困难。这是逻辑回归的局限性之一。在下一章中，我们将讨论最简单的分类算法之一——k近邻算法。

### 练习

- 1. 为什么线性回归不能用于分类任务？
- 2. Sigmoid函数如何对标签进行分类？
- 3. 为什么数据缩放在机器学习中很重要？
- 4. 使用各种图表对乳腺癌数据集进行探索性数据分析。
- 5. 从Seaborn预装数据集中加载企鹅数据集，并使用逻辑回归将企鹅分类到其物种。
- 6. 确定在企鹅分类中贡献最大的特征。

### 参考文献

Detrano, R., Janosi, A., Steinbrunn, W., Pfisterer, M., Jakob Schmid, J., Sandhu, S., Guppy, K. H., Lee, S., & Froelicher, V. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. *The American Journal of Cardiology*. https://doi.org/10.1016/0002-9149(89)90524-9
Dua, D., & Graff, C. (2017). *{UCI} Machine learning repository*. http://archive.ics.uci.edu/ml
Mangasarian, O. L., Street, W. N., & Wolberg W. H. (1995). Breast cancer diagnosis and prognosis via linear programming. *Operations Research*. https://doi.org/10.1287/opre.43.4.570

## 10
### K-近邻算法（K-NN）

### 简介

K-近邻，或称K-NN，是一种简单的监督学习算法。对于一个新的实例，K-NN会从模型训练所用的数据集中找到最近的数据点，即“最近邻”。对于K-NN，算法会考虑新条目“k”个最近的邻居。“K”通常由用户定义。对新数据点的预测就是其“k”个最近数据点所属的类别。

> “观其友，知其人”——这句谚语是对K-NN算法最简单的类比。举例来说，医生在诊断一个新病例时，会试图从过去的病例中找到具有相似症状的案例。因此，症状可以被视为特征，而标签则是该问题的诊断或治疗方案。在K-NN中，模型表示就是排序后的训练数据集，不需要特殊的学习过程。如图10.1所示，我们有两组数据点，分别用蓝色和黄色表示。如果我们选择K=3并创建一个新实例进行预测，那么模型将检查三个最近的数据点，并将新数据点分配给最近邻中的多数类别。从图中我们可以看出，选择k值是决定模型行为的一个重要因素。较低的K值可能会损害模型的准确性，因为噪声可能对模型产生更显著的影响，而较大的k值则会导致K-NN算法计算量过大。因此，我们选择一个能产生较高准确率的较低k值。选择一个最优的k值至关重要，我们将在项目部分更详细地讨论这一点。

使用不同类型的度量距离来寻找最近邻。最常见的距离度量是欧几里得距离。图10.2展示了欧几里得距离的计算方法，并且可以推广到更高维度。

汉明距离是单位向量之间绝对差值的总和。

在K-NN中，当特征总数增加时，会出现维度灾难问题。高维空间的问题在于所有点彼此之间以及与它们的邻居之间都会相距很远。

![图10.1 K-近邻算法。](img/4e70e3dd368f8cba26a870b933696bfa_209_0.png)

### 欧几里得距离

$d_{ij} = \sqrt{(X_j - X_i)^2 + (Y_j - Y_i)^2}$

![图10.2 欧几里得距离的计算。](img/4e70e3dd368f8cba26a870b933696bfa_210_0.png)

$K$-NN的一些优点包括：

- 1. 算法简单，易于实现。
- 2. 无需构建模型。
- 3. $K$-NN很灵活，既可用于分类，也可用于回归。在回归中，它返回$k$个最近数据点的平均值。
- 4. $K$-NN对于大型训练数据更有效。

K-NN的一些局限性如下：

- 1. 当$k$的数量增加时，算法需要显著更高的计算资源。
- 2. $K$-NN在预测新数据时计算成本很高。
- 3. $K$-NN在处理类别特征方面表现很差。

### 使用Sklearn实现$K$-NN

首先，我们将把$K$-NN应用于我们的虚拟数据集——心脏病数据。这将很容易使用补充文件中提供的Jupyter Notebook文件，因为大多数机器学习项目都遵循相同的工作流程。

##### 加载数据集

代码：

```
dataset = pd.read_csv('heart.csv')
dataset.head()
X = dataset.iloc[:, :-1]
y = dataset.iloc[:, -1]
```

### 将数据集划分为训练集和测试集

代码：

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25,
random_state = 0)
```

#### 在训练集上训练K-NN模型

Sklearn的“neighbors”库包含“KNeighborsClassifier”类。初始化时使用“n_neighbors”参数。这个参数就是k值。我们也可以传递距离度量，但这里我们将使用默认的欧几里得距离。在第一阶段，我们将使用k值“1”并确定模型的准确性，然后我们将研究如何预测最优的k值。

```
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 1)
classifier.fit(X_train, y_train)
```

#### 使用K=1进行评估

```
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print('\n')
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

输出：
[[12 21]
 [15 28]]

              precision    recall  f1-score   support

           0       0.44      0.36      0.40        33
           1       0.57      0.65      0.61        43

    accuracy                           0.53        76
   macro avg       0.51      0.51      0.50        76
weighted avg       0.52      0.53      0.52        76

当k等于“1”时，我们获得了53%的准确率，这低于我们的基线准确率。

### 选择K值

在选择最优k值时，我们将用不同的k值初始化模型并跟踪误差。在这种情况下，误差的定义是测试数据中预测错误或错误预测的标签数量。接下来，我们将绘制误差数据与k值的关系图，并选择误差最小的k值。

```
errors = []
for i in range(1,30):
    knn = KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,y_train)
    pred_i = knn.predict(X_test)
    errors.append(np.mean(pred_i != y_test))
plt.figure(figsize=(10,6))
plt.plot(range(1,30),error_rate,color='black')
plt.title('Error Rate vs. K Value')
plt.xlabel('K Value')
plt.ylabel('Error Rate')
```

![图10.3 误差率与K值关系图。](img/4e70e3dd368f8cba26a870b933696bfa_212_0.png)

**输出：**
误差率与k值的关系图通常被称为肘部图，因为最初较小的k值通常具有较高的误差率。随着k值的增加，误差率逐渐降低，最终曲线趋于平缓，形似手肘。图10.3显示在某些k值处误差较低。我们将从产生低误差的k值中选择最小的k值。因此，从图中我们选择k值为“11”。让我们使用k值“11”来评估模型。

**代码：**

```
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 11)
classifier.fit(X_train, y_train)
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

**输出：**

```
[[20 13]
 [ 9 34]]
              precision    recall  f1-score   support

           0       0.69      0.61      0.65        33
           1       0.72      0.79      0.76        43

    accuracy                           0.71        76
   macro avg       0.71      0.70      0.70        76
weighted avg       0.71      0.71      0.71        76
```

当k值设为11时，我们获得了71%的准确率。现在，我们将尝试使用缩放后的数据点执行上述步骤，看看准确率是否有所提高。

### 数据缩放

这里，使用StandardScaler对数据进行缩放。

```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X_norm, y, test_size = 0.25, random_state = 0)
```

```
errors = []
for i in range(1,15):
    knn = KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,y_train)
    pred_i = knn.predict(X_test)
    errors.append(np.mean(pred_i != y_test))
plt.figure(figsize=(10,6))
plt.plot(range(1,15),error_rate,color='black')
plt.title('Error Rate vs. K Value')
plt.xlabel('K value')
plt.ylabel('Error Rate')
```

在图10.4中，我们可以观察到归一化显著改变了肘部图。从这个图中，我们将使用“8”作为k值，并评估模型以确认准确性。

![图10.4 使用归一化数据集的肘部图。](img/4e70e3dd368f8cba26a870b933696bfa_213_0.png)

from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 8)
classifier.fit(X_train, y_train)
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))

[[27  6]
 [ 4 39]]

              precision    recall  f1-score   support

           0       0.87      0.82      0.84        33
           1       0.87      0.91      0.89        43

    accuracy                           0.87        76
   macro avg       0.87      0.86      0.87        76
weighted avg       0.87      0.87      0.87        76

总结一下，我们通过在缩放后的数据集上训练*K*-NN，获得了87%的准确率。

#### 预测新值

为了预测一个新实例，我们将使用数据集中的一个数据点，并将其传递给“classifier.predict()”方法。

```
dataset.iloc[2,:]
```

```
age          41.0
sex           0.0
cp            1.0
trestbps    130.0
chol        204.0
fbs           0.0
restecg       0.0
thalach     172.0
exang         0.0
oldpeak       1.4
slope         2.0
cs            0.0
thal          2.0
target        1.0
Name: 2, dtype: float64
```

```
new_data=dataset.iloc[2,:-1].values
classifier.predict(sc.transform([new_data]))
```

```
array([1], dtype=int64)
```

#### 表 10.1

印度肝病患者数据集

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 年龄 | 65 | 62 | 62 | 58 | 72 |
| 性别 | 女性 | 男性 | 男性 | 男性 | 男性 |
| 总胆红素 | 0.7 | 10.9 | 7.3 | 1 | 3.9 |
| 直接胆红素 | 0.1 | 5.5 | 4.1 | 0.4 | 2 |
| 碱性磷酸酶 | 187 | 699 | 490 | 182 | 195 |
| 丙氨酸氨基转移酶 | 16 | 64 | 60 | 14 | 27 |
| 天冬氨酸氨基转移酶 | 18 | 100 | 68 | 20 | 59 |
| 总蛋白 | 6.8 | 7.5 | 7 | 6.8 | 7.3 |
| 白蛋白 | 3.3 | 3.2 | 3.3 | 3.4 | 2.4 |
| 白蛋白与球蛋白比率 | 0.9 | 0.74 | 0.89 | 1 | 0.4 |
| 数据集 | 1 | 1 | 1 | 1 | 1 |

### 使用K-NN诊断肝病

在本研究中，我们将使用印度肝病数据集（Venkata Ramana等人，2011年），该数据集在UCI机器学习库（Dua & Graff，2017年）中公开提供。该数据集包含十个独立特征，共有583个观测值。

代码：

```
dataset = pd.read_csv('indian_liver_patient.csv')
dataset.head().T
```

输出：

因变量（即标签）的列名目前标记为“Dataset”。为了避免任何混淆，我们将其重命名为“Target”。“Gender”行包含字符串数据类型的性别，由于算法只能处理数值，因此我们将其转换为分类值——将“Female”标注为“0”，将“Male”标注为“1”。接下来，我们将检查观测值中是否存在任何缺失值（表10.1）。

代码：

```
dataset = dataset.rename({'Dataset':'Target'},axis=1)
dataset['Gender'] = dataset['Gender'].map({'Female':0,'Male':1})
dataset.isnull().sum() ## 查找缺失值
```

输出：

```
Age                                0
Gender                             0
Total_Bilirubin                    0
Direct_Bilirubin                   0
Alkaline_Phosphotase               0
Alamine_Aminotransferase           0
Aspartate_Aminotransferase         0
Total_Protiens                     0
Albumin                            0
Albumin_and_Globulin_Ratio         4
Target                             0
dtype: int64
```

在分析缺失值时，我们在“Albumin_and_Globulin_Ratio”特征中发现了四个“null”值。

### 缺失值填充

在机器学习项目中，观测值中特征出现缺失值是非常常见的。有一些有用的技术可用于处理缺失值；其中一些是：

- 1. 处理空值的一个简单技术是直接丢弃它们或从数据集中移除它们。然而，在数据集较小的情况下，这可能导致信息丢失。
- 2. 另一种技术是用这些特征中最常见的观测值（如均值、中位数或众数）来替换空值。这种方法称为缺失值填充。这种方法可以避免信息丢失，但数值会变得过于通用。为了解决这个问题，我们可以根据最近的数据点填充空值，或者基于其他独立特征预测这些值。虽然任何机器学习算法都可以用于此任务，但K-NN通常比其他算法更受青睐，这个过程被称为最近邻填充。

在接下来的两个代码块中，我们将讨论两种填充方法。第一种是简单填充，其中特征的均值将替换缺失值。

```
from sklearn.impute import SimpleImputer
imputer = SimpleImputer(strategy = 'mean')
non_nan_data = imputer.fit_transform(dataset)
dataset = pd.DataFrame(non_nan_data,columns = dataset.columns)
dataset.isnull().sum()
```

```
Age 0
Gender 0
Total_Bilirubin 0
Direct_Bilirubin 0
Alkaline_Phosphotase 0
Alamine_Aminotransferase 0
Aspartate_Aminotransferase 0
Total_Protiens 0
Albumin 0
Albumin_and_Globulin_Ratio 0
Target 0
dtype: int64
```

所有的填充方法都存在于sklearn包的“impute”库中。“SimpleImputer”类被初始化为“imputer”。“Albumin_and_Globulin_Ratio”中的缺失值用该列的均值填充。在下一个代码块中，我们将使用最近邻填充。

```
from sklearn.impute import KNNImputer
imputer = KNNImputer(n_neighbors=5)
non_nan_data = imputer.fit_transform(dataset)
dataset = pd.DataFrame(non_nan_data,columns = dataset.columns)
dataset.isnull().sum()
```

输出：
Age 0
Gender 0
Total_Bilirubin 0
Direct_Bilirubin 0
Alkaline_Phosphotase 0
Alamine_Aminotransferase 0
Aspartate_Aminotransferase 0
Total_Protiens 0
Albumin 0
Albumin_and_Globulin_Ratio 0
Target 0
dtype: int64

impute库使用“KNNImputer”来执行最近邻填充。如这里所观察到的，空值将被其五个最近邻的均值替换。K-NN在填充缺失数据方面有着公认的应用。

代码：
```
dataset['Target'].value_counts()
```

输出：
1 416
2 167
Name: Target, dtype: int64

该数据集包含416个肝病患者的观测值和167个非肝病患者的观测值。该数据集高度不平衡，基线准确率为71%。现在让我们研究K-NN算法在此数据集上的表现。

代码：
```
X = dataset.iloc[:,:-1]
y = dataset.iloc[:,-1]
```

### 数据缩放

代码：
```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
```

### 将数据集划分为训练集和测试集

代码：
```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25)
```

### 选择K值

代码：
```
errors = []
for i in range(1,100):
    knn = KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train, y_train)
    pred_i = knn.predict(X_test)
```

![](img/4e70e3dd368f8cba26a870b933696bfa_218_0.png)

图 10.5 错误率与*K*值关系图。

```
errors.append(np.mean(pred_i != y_test))
plt.figure(figsize = (10,6))
plt.plot(range(1,100),error_rate,color = 'blue', linestyle = 'dashed',
         marker = 'o', markerfacecolor = 'red', markersize=10)
plt.title('Error Rate vs. K Value')
plt.xlabel('K Value')
plt.ylabel('Error Rate')
```

**输出：**
根据图10.5，可以推断出可以选择“9”或“10”作为*k*值，因为它们导致的错误最少。在本例中，我们将选择“9”，因为奇数在投票选择类别时不会出现平局。

### 模型评估

**代码：**

```
from sklearn.neighbors import KNeighborsClassifier
classifier = KNeighborsClassifier(n_neighbors = 9)
classifier.fit(X_train, y_train)
y_pred = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

**输出：**
[[93 11]
 [26 16]]

## 11 决策树与随机森林

### 引言

决策树和随机森林是用于分类和回归问题的监督学习算法。顾名思义，随机“森林”算法本质上是决策“树”的集合。决策树基于整个数据集，而随机森林则随机选择观测值和特征来创建多棵决策树，然后对结果取平均。在本章中，我们将详细讨论这两种算法及其在Python中的实现。

决策树通过使用树状的分层决策模型来学习简单的决策规则，从而预测目标变量的值。虽然这是一种流行的方法，在多种现实场景中（如城市规划、法律和商业）有着相关应用，但它在机器学习中也被广泛使用（图11.1）。

决策树的工作原理类似于流程图或为实现特定目标而进行的决策链，图示展示了决策树的典型结构及其术语。每个节点是一个测试或条件，分支代表其结果。

-   **根节点**：它代表整个总体或样本，被分割成两个或更多不同的组。
-   **决策节点**：当一个子节点进一步划分为更多子节点时，该节点被称为决策节点。
-   **叶节点**：叶节点是所有相应链式决策的最终结果，通常被称为终端节点。

将一个节点进一步划分为子节点的过程基于一个称为“分裂”的测试。

决策树如何训练？决策树根据信息增益或数据集中的不纯度来设置测试条件。在图11.2中，我们有两组（蓝色和黄色）的某些数据点，并带有描述这些数据点的两个特征$X_1$和$X_2$。第一步是找到根节点的条件。对于根节点，我们需要构建一个条件或测试，通过它我们可以将组中最大数量的数据点分离开来。

因此，在第一步中，我们选择了条件“$X_2 > 20$”。我们可以观察到，$X_2$特征值“20”上下的数据点以最小的不纯度（或者具体来说，相似组与不相似组的比例很高）将整个总体分离开来（图11.3）。根节点（RN）有两个分支——左分支表示“真”条件，右分支表示“假”条件（即分别基于根节点条件的“是”和“否”）。在第二步中，我们对子总体重复相同的过程。我们可以注意到，数据点可以根据特征$X_1$进行细分以对相似数据点进行分组。对于一个数据点，如果根节点（RN）的条件为假或$X_2$特征<20，那么我们可以查看$X_1$特征。$X_1$特征在值“15”处有一个明显的分割点，可以将两组分开。因此，在根节点（RN）的右侧分支，我们可以放置一个决策节点（DN-1），其条件为$X_1 > 15$。现在，如果一个数据点满足此条件，则它属于黄色组；如果不满足，则属于蓝色组。因此，这些是表示结果的叶节点。

现在，让我们研究根节点（RN）的左分支，其中数据点满足根节点的条件。在这一部分，我们也可以根据$X_1$特征细分数据点，遵循的原则是使分割后的总体具有最小的不纯度。我们可以在X₁ = 25处建立一个决策边界，在那里我们可以在X₁ < 25时获得一个纯净的类别，因此这是一个叶节点。因此，我们将此决策节点（DN-2）的条件设置为“X₁ > 25”。如果条件不满足，则我们得到一个叶节点；否则，我们需要执行另一次细分，如步骤三所示（图11.4）。

DN-2的左分支需要另一个决策边界来纯化数据点。决策将基于特征X₂，我们可以在X₂ = 30处获得一个决策边界。因此，在“DN-3”之后，我们成功构建了一棵决策树来对蓝色和黄色类别进行分类。构建过多的决策节点会增加决策树的深度，从而导致模型过拟合。因此，对于现实世界的数据，我们必须限制决策节点或边界的创建，同时容忍叶节点中少量的不纯度。这个过程称为剪枝。

决策树相对于其他形式的监督学习算法的一些主要优势包括但不限于：

1.  决策树易于理解且具有直观的描述性。
2.  几乎不需要数据预处理。
3.  可以应用于数值型和分类型数据。

然而，像任何其他机器学习算法一样，决策树也有其自身的缺点，包括：

1.  决策树容易过拟合。使用剪枝或指定最小样本数等方法来克服过拟合问题。
2.  由于大多数决策是在单个节点上做出的，因此生成的树可能不是全局最优的决策树。因此，在拟合决策树之前，数据集需要进行平衡处理。
3.  单棵树有时不足以取得成功的结果。利用多棵决策树的力量来克服决策树的这一缺点，其中决策树中的每个节点都处理特征的一个随机子集来计算输出。这个算法——也称为随机森林算法——然后结合各个决策树的输出来产生最终结果。

#### 随机森林

顾名思义，随机森林是决策树的集合。随机森林分类器在训练数据集的小样本上训练多棵决策树。这些小样本是随机有放回地选择的，从而构建了许多决策树。这种选择小样本的技术称为自助采样法。随机森林模型也被称为集成模型。

---

准确率为75%，虽然这高于基准准确率，但模型的表现并不显著。这些因素类似于高假阴性率。类别2的低精确率、召回率和F1分数表明模型偏向于“1.0”或预测为肝病患者。虽然类别不平衡是主要原因，但也可能存在其他原因，例如特征与因变量的相关性较低。这可以通过绘制该数据框的相关矩阵热力图来验证。

**代码：**

```python
sns.heatmap(dataset.corr())
```

**输出：**

“Target”列的强度显示它与所有其他变量的相关性非常低，可能介于0.2和−0.2之间（图10.6）。因此，数据集不平衡且因变量的相关性低——这是在该数据集上实施机器学习模型的两个主要缺点。

在学习了*K*-NN在Python中的实现之后，我们将在下一章介绍另外两种监督学习算法——决策树和随机森林。

### 练习

1.  $k$-近邻方法背后的算法是什么？
2.  “$k$”的值如何影响该算法的性能？
3.  如何优化“$k$”的值？
4.  处理数据集中缺失属性的方法有哪些？
5.  将$K$-NN算法应用于上一章使用的乳腺癌数据集。

### 参考文献

Dua, D., & Graff, C. (2017). *UCI Machine Learning Repository*. http://archive.ics.uci.edu/ml.
Venkata Ramana, B., Babu, M. S. P., & Venkateswarlu, N. (2011). A Critical Study of Selected Classification Algorithms for Liver Disease Diagnosis. *International Journal of Database Management Systems*. https://doi.org/10.5121/ijdms.2011.3207.

### 使用 Sklearn 实现决策树与随机森林

我们将首先尝试在心脏病虚拟数据集上应用决策树和随机森林。从前面的章节中，我们已经了解到该数据集的基准准确率为 54%。让我们看看这两个模型的表现如何。

随机森林是一种集成学习方法，因为它由多个决策树组成。预测结果基于所有树的累积结果，更具体地说，是多数决策的结果。通常，随机森林比单个决策树更准确、更稳定。随机森林相对于决策树具有更高准确性的主要原因有两个：

-   1. 与决策树不同，随机森林不进行剪枝，因此特征空间被划分为更多更精细的区域。
-   2. 每棵随机森林树从随机样本中学习，并且每个节点使用随机特征集进行分裂——这在树之间创造了多样性。

##### 训练测试拆分

代码：

```
X = dataset.iloc[:, :-1]
y = dataset.iloc[:, -1]
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.30)
```

#### 决策树

类 `DecisionTreeClassifier` 存在于 sklearn 包的 `tree` 模型库中。我们已经学习了如何使用其 `fit()` 函数来训练模型。

```
from sklearn.tree import DecisionTreeClassifier
classifier = DecisionTreeClassifier()
classifier.fit(X_train, y_train)
```

#### 预测与评估

```
preds = classifier.predict(X_test)
from sklearn.metrics import classification_report, confusion_matrix
print(classification_report(y_test, preds))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.82 | 0.82 | 0.82 | 44 |
| 1 | 0.83 | 0.83 | 0.83 | 47 |
| accuracy | | | 0.82 | 91 |
| macro avg | 0.82 | 0.82 | 0.82 | 91 |
| weighted avg | 0.82 | 0.82 | 0.82 | 91 |

决策树达到了 82% 的准确率，远高于基准准确率。

#### 预测新值

```
dataset.iloc[2,:]
```

```
age          41.0
sex           0.0
cp            1.0
trestbps    130.0
chol        204.0
fbs           0.0
restecg       0.0
thalach     172.0
exang         0.0
oldpeak       1.4
slope         2.0
cs            0.0
thal          2.0
target        1.0
Name: 2, dtype: float64
```

```
new_data = dataset.iloc[2,:-1].values
classifier.predict([new_data])
```

```
array([1], dtype=int64)
```

总之，树模型已正确预测了数据集中的该实例。

#### 随机森林

正如我们所讨论的，随机森林分类器是一种集成方法；因此，`RandomForestClassifier` 类位于 sklearn 包的 `ensemble` 库中。

```
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=200)
classifier.fit(X_train, y_train)
```

`RandomForestClassifier` 使用一个名为 `n_estimators` 的参数。在初始化时，`n_estimators` 是为训练数据集生成的树的数量。在这里，我们输入 200，意味着我们的目标是创建一个包含 200 棵决策树的集成。

#### 随机森林模型的预测与评估

```
rfc_pred = classifier.predict(X_test)
print(confusion_matrix(y_test,rfc_pred))
print(classification_report(y_test,rfc_pred))
```

```
[[39  5]
 [ 8 39]]
              precision    recall  f1-score   support

           0       0.83      0.89      0.86        44
           1       0.89      0.83      0.86        47

    accuracy                           0.86        91
   macro avg       0.86      0.86      0.86        91
weighted avg       0.86      0.86      0.86        91
```

随机森林模型达到了 86% 的准确率，高于单个决策树达到的 82% 的准确率，从而证实了随机森林通常比单个决策树是更好的估计器。

#### 使用随机森林预测糖尿病预后

在本研究中，我们将使用 Pima 印第安人高危人群糖尿病数据集的扩展副本（Smith 等人，1988 年）。该数据在公共领域可用，也随附在补充文件中。一如既往，机器学习项目的第一步是加载数据集。

##### 加载数据集

```
dataset = pd.read_csv('diabetes.csv')
dataset.head()
```

该数据集有九个特征描述观察值，最后一列标记为“Diabetic”，表示记录一个人是否患有糖尿病，其中“0”指非糖尿病患者，“1”指糖尿病患者（表 11.1）。

```
dataset['Diabetic'].value_counts()
```

**输出：**
0    10000
1     5000
Name: Diabetic, dtype: int64

该数据集有 10,000 个非糖尿病患者的观察值和 5,000 个糖尿病患者的观察值。因此，基准准确率估计为 66.67%。

```
dataset.isnull().sum()
```

**输出：**
PatientID                  0
Pregnancies                0
PlasmaGlucose              0
DiastolicBloodPressure     0
TricepsThickness           0
SerumInsulin               0
BMI                        0
DiabetesPedigree           0
Age                        0
Diabetic                   0
dtype: int64

需要注意的是，此数据集中没有缺失值。

##### 训练测试拆分

```
X = dataset.iloc[:,1:-1]
y = dataset.iloc[:,-1]
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)
```

##### 训练分类器

```
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=10)
classifier.fit(X_train, y_train)
```

在这一部分，我们使用十棵决策树的集成初始化了这个分类器。

```
rfc_pred = classifier.predict(X_test)
print(classification_report(y_test, rfc_pred))
```

```
              precision    recall  f1-score   support

           0       0.93      0.96      0.94      2500
           1       0.91      0.85      0.88      1250

    accuracy                           0.92      3750
   macro avg       0.92      0.90      0.91      3750
weighted avg       0.92      0.92      0.92      3750
```

随机森林分类器在此数据集上表现非常出色，达到了 92% 的准确率。此外，所有获得的平均精确度、召回率和 F1 分数值均高于 0.90。

##### 交叉验证

在进行机器学习项目时，我们将数据集随机分为两组——训练集和测试集。然而，这种技术存在局限性。如果我们牺牲大约 20-25% 的数据来评估我们的系统，那么我们的模型可能无法针对现实世界的挑战进行充分训练。在拆分数据集时，某些有价值的信息可能会丢失。这将导致我们的系统产生更高的偏差。当我们处理小数据集时，这个问题会加剧。为了克服这个障碍，我们使用一种称为交叉验证的技术，如第 8 章所述。为此，我们将数据集拆分为多个子集，然后使用这些子集的各种组合来训练和评估我们的模型。Sklearn 的 `model_selection` 库有一个 `cross_validate` 类来实现交叉验证。

```
from sklearn.model_selection import cross_validate
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=10)
cross_validator = cross_validate(classifier, X, y, cv=5,
                                scoring = 'accuracy',
                                return_estimator = 'true')
print(cross_validator['test_score'])
```

```
[0.92633333  0.93533333  0.92733333  0.927  0.93633333]
```

`cross_validate` 类需要 `classifier`、`features`、`labels` 和 `cv`，更准确地说，是 k 折数。如果我们的目标是检索最佳估计器，我们可以将 `return_estimator` 参数设置为 true。我们可以从输出中观察到，已经使用测试和训练数据的组合训练了五个模型。最后一个模型具有最大的 `test_score`。我们可以使用 `best_model = cross_validator[‘estimator’][-1]` 语句选择该模型。`best_model` 是一个随机森林分类器对象，可用于未来的预测。

在 Python 中可视化决策树需要额外安装某些包。相应的决策树可视化实现示例已在本章随附的 Jupyter Notebook 中展示。

##### 表 11.1

Pima 印第安人糖尿病数据集

| PatientID | Pregnancies | Plasma Glucose | Diastolic Blood Pressure | Triceps Thickness | Serum Insulin | BMI | Diabetes Pedigree | Age | Diabetic |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 1354778 | 0 | 171 | 80 | 34 | 23 | 43.509726 | 1.213191 | 21 | 0 |
| 1 | 1147438 | 8 | 92 | 93 | 47 | 36 | 21.240576 | 0.158365 | 23 | 0 |
| 2 | 1640031 | 7 | 115 | 47 | 52 | 35 | 41.511523 | 0.079019 | 23 | 0 |
| 3 | 1883350 | 9 | 103 | 78 | 25 | 304 | 29.582192 | 1.282870 | 43 | 1 |
| 4 | 1424119 | 1 | 85 | 59 | 27 | 35 | 42.604536 | 0.549542 | 22 | 0 |

### 练习

1.  决策树算法如何决定节点的分裂条件？
2.  为什么随机森林模型是比简单决策树更好的估计器？
3.  使用数据可视化技术来理解糖尿病数据集中变量之间的相关性。
4.  使用一个简单的决策树对糖尿病数据集进行分类，并将其性能与随机森林模型进行比较。
5.  什么是交叉验证？它与用于模型训练和评估的标准训练-测试划分方法有何不同？

### 参考文献

Smith, J. W., Everhart, J. E., Dickson, W. C., Knowler, W. C., & Johannes, R. S. (1988). Using the ADAP learning algorithm to forecast the onset of diabetes mellitus. Proceedings – Annual Symposium on Computer Applications in Medical Care, 261–265.

# 12
## 支持向量机

### 简介

支持向量机，或称SVM，是一类监督机器学习算法，尽管也可用于回归（Wang & Lin, 2014），但它们是分类任务中最受青睐的算法之一。在本章中，我们将讨论SVM在分类任务中的应用。

支持向量机是线性分类器，因为它们产生线性决策边界。支持向量机的目标是找到一个最佳拟合的超平面或决策边界，将 *n* 维空间分隔成不同的类别或组。当我们把一个新的实例放入训练好的SVM时，它会将新数据点分类到其中一个类别中。最优的决策边界被称为超平面。对于一个 *N* 维数据集，超平面是一个维度为 *N* – 1 的平坦决策边界。对于二维数据，从视觉上看，它是一条线；对于三维数据，它则表现为一个分隔两个组的平面。要应用支持向量机，数据应该是线性可分的，这意味着应该存在一条线或一个平面，可以将各个组或类别分开。SVM的目标就是找到超平面的那条特定的线。

在图12.1a中，我们可以观察到数据集是线性可分的；然而，可能存在多条线可以将数据分成不同的类别。支持向量机会选择有助于创建超平面的最优点。这些最优点是那些非常相似但被分到不同类别的数据点。SVM在空间中定位这些点，并试图容纳一条与这些数据点距离最大的线或平面。这些点被称为支持向量，因为它们有助于找到决策边界，而该算法也因此得名支持向量机。

SVM通过使用这些支持向量来优化分类器的间隔，这些支持向量的任何变化都会改变超平面的位置。一个示例数据集如图12.1所示。在该图中，间隔将点清晰地分开，这种间隔称为硬间隔。对于现实世界的数据，我们使用软间隔，它允许SVM在最大化间隔和最小化总体误差的同时，对少数点进行误分类。用户可以决定间隔的容忍度或“软度”。在sklearn的支持向量机类中，这是通过一个标记为“C”的参数来控制的。对于较低的“C”值，模型对误分类的容忍度较低；相应地，对于较高的“C”值，它对误分类的容忍度会更高。

### 核技巧

我们已经讨论过SVM只能对线性可分的数据进行分类，但现实世界中的数据集可能并非总是线性可分的。在一定程度上，使用软间隔可以帮助线性地分类数据，但即便如此，数据本身也必须已经具备线性判别边界。对于没有任何单一线性边界的数据集，则应用核技巧。其目的是将低维数据映射到更高维度，在那里数据是线性可分的。让我们通过一个非线性可分的一维数据来理解这个概念。

图12.2a是一个一维数据集，包含两个类别——黄色和蓝色。没有任何一个点可以区分这两个类别。一维数据集只是一条线，在这种情况下，超平面将是一个点，因为点具有零维。因此，目标是为数据添加一个额外的特征，这样我们就可以在二维空间中使用一条线来区分这两个类别。这样，新特征就是数据点的平方。因此，在图12.2b中，我们可以确定引入这个新特征使得数据点线性可分到两个不同的类别中。因此，这里的假设是，如果 $N$ 维数据不是线性可分的，那么存在一个大于 $N$ 的维度，使得数据点在该维度上是线性可分的。核函数是生成新特征以将这些数据点映射到更高维度的通用函数。

径向基函数（RBF）是用于执行核技巧的常用核函数之一。“RBF”通过计算所有其他数据点到某个点的距离来创建新的高维特征。径向基函数的数学表示如下：

$k(x_i, x_j) = exp(-\gamma||x_i - x_j||^2)$

其中 $x_i$ 和 $x_j$ 是两个实例，$\gamma$（gamma）控制新特征对决策边界的影响。正如“C”是正则化参数一样，gamma也需要进行调整以获得SVM的最佳性能。

### 使用Sklearn实现支持向量机

让我们尝试应用支持向量机对心脏病数据集进行分类。

```python
dataset = pd.read_csv('heart.csv')
```

#### 训练测试划分

```python
X = dataset.iloc[:,:-1]
y = dataset.iloc[:,-1]
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.30)
```

#### 训练支持向量分类器

支持向量分类器或“SVC”类可以在sklearn包的“svm”库中找到。虽然SVC类使用本章前面描述的各种参数，如“C”和“gamma”，但我们将首先使用默认值初始化SVC类，了解其工作原理。接下来，我们将进行参数调优。

```python
from sklearn.svm import SVC
model = SVC()
model.fit(X_train,y_train)
```

#### 预测与评估

现在，让我们使用训练好的模型来预测测试集。

```python
preds = model.predict(X_test)
from sklearn.metrics import classification_report,confusion_matrix
print(confusion_matrix(y_test,preds))
print('\n')
print(classification_report(y_test,preds))
```

```
[[20 24]
 [ 6 41]]
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.77 | 0.45 | 0.57 | 44 |
| 1 | 0.63 | 0.87 | 0.73 | 47 |
| accuracy | | | 0.67 | 91 |
| macro avg | 0.70 | 0.66 | 0.65 | 91 |
| weighted avg | 0.70 | 0.67 | 0.65 | 91 |

使用默认设置，支持向量分类器达到了67%的准确率，这优于我们虚拟数据集（具体来说是心脏病数据集）的基线准确率。然而，这可以通过调整“C”和“gamma”的值来改进。

#### 网格搜索

我们已经讨论过，“C”值为SVM的间隔提供了灵活性，并使其对某些误差具有容忍度。然而，关于我们支持向量类可以承受多少容忍度以提供令人满意的准确率，这个问题没有直接的答案。同样，选择“gamma”的值（该值定义了使用径向基函数增加维度时新特征的影响）也取决于具体情况。虽然径向基函数是最常用的核函数，但也有其他函数——例如多项式和S形函数。因此，选择正确的核函数也是一项具有挑战性的任务。所有这些障碍的解决方案被称为超参数调优，如第8章所述。在这个过程中，“C”、“gamma”和核函数是参数。我们需要确定所有这些参数的最佳组合。从各种参数组合中选择最佳参数对的过程称为网格搜索。在网格搜索中，我们检查所有参数组合并选择表现最佳的组合。如果我们有很多参数及其值，网格搜索是一个非常耗时的过程。然而，它是寻找理想参数的一种流行方式。数据科学家们普遍知道，sklearn在其模型选择库中有一个名为“GridSearchCV”的估计器类。“GridSearchCV”的行为类似于任何机器学习估计器，不同之处在于它使用一个参数空间字典，我们可以在其中为分类器类运行网格搜索。

```python
from sklearn.model_selection import GridSearchCV
param_grid = {'C': [0.1,1, 10, 100, 1000], 'gamma': [1,0.1,0.01,0.001,0.0001],
              'kernel': ['rbf']}
grid = GridSearchCV(SVC(),param_grid,verbose=3)
grid.fit(X_train,y_train)
```

在上面的代码块中，我们创建了一个名为“param_grid”的参数字典，其中提供了“C”和“gamma”的各种值。网格搜索需要大量时间，因为它会用所有参数组合训练许多模型。此时，我们选择“RBF”作为唯一的核函数以节省时间。接下来，我们将训练集拟合到“grid”对象，因为它表现得像一个机器学习估计器。

```python
grid.best_params_
```

```
{'C': 100, 'gamma': 0.0001, 'kernel': 'rbf'}
```

网格搜索完成后，我们可以使用GridSearchCV对象的“best_params_”属性检索最佳参数。这里我们得到“C” = 100 和 “gamma” = 0.0001 作为与“RBF”核函数的最佳组合。GridSearchCV对象可用于预测，因为它将具有具有最佳参数的分类器的所有属性。现在，让我们使用测试集来评估这个经过超参数调优的分类器。

```python
grid_predictions = grid.predict(X_test)
print(confusion_matrix(y_test,grid_predictions))
print('\n')
print(classification_report(y_test,grid_predictions))
```

[[32 12]
 [ 4 43]]

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.89 | 0.73 | 0.80 | 44 |
| 1 | 0.78 | 0.91 | 0.84 | 47 |
| 准确率 | | | 0.82 | 91 |
| 宏平均 | 0.84 | 0.82 | 0.82 | 91 |
| 加权平均 | 0.83 | 0.82 | 0.82 | 91 |

正如预期，调优后的模型准确率显著提升。支持向量机对其参数相当敏感，因此为每个SVM项目找到最优参数至关重要。

### 基于小麦种子数据的小麦品种预测

在本项目中，我们将利用小麦种子的属性来预测其品种。该数据最初用于(Charytanowicz等人，2010)的一项研究，数据公开于UCI机器学习库(Dua & Graff, 2017)。该数据集包含七个独立特征和210个观测值。

```python
dataset = pd.read_csv('seeds_dataset.csv')
dataset.head()
```

输出：
在此示例中，最后一列包含种子的品种标签。在创建独立特征时，我们将省略第一列或“ID”列（表12.1）。

```python
dataset['seedType'].value_counts()
```

输出：
3    70
2    70
1    70
Name: seedType, dtype: int64

输出显示我们有三个类别，且每个类别的实例分布均匀，具体为每组70个。此处，基线准确率为33%。

#### 表12.1
小麦种子数据集的属性

| ID | 面积 | 周长 | 紧凑度 | 籽粒长度 | 籽粒宽度 | 不对称系数 | 籽粒沟长度 | 种子类型 |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 15.26 | 14.84 | 0.8710 | 5.763 | 3.312 | 2.221 | 5.220 | 1 |
| 1 | 2 | 14.88 | 14.57 | 0.8811 | 5.554 | 3.333 | 1.018 | 4.956 | 1 |
| 2 | 3 | 14.29 | 14.09 | 0.9050 | 5.291 | 3.337 | 2.699 | 4.825 | 1 |
| 3 | 4 | 13.84 | 13.94 | 0.8955 | 5.324 | 3.379 | 2.259 | 4.805 | 1 |
| 4 | 5 | 16.14 | 14.99 | 0.9034 | 5.658 | 3.562 | 1.355 | 5.175 | 1 |

代码：
```python
dataset.isnull().sum()
```

输出：
ID 0
area 0
perimeter 0
compactness 0
lengthOfKernel 0
widthOfKernel 0
asymmetryCoefficient 0
lengthOfKernelGroove 0
seedType 0
dtype: int64

需要注意的是，该数据集不包含空值。

### 训练集与测试集划分

代码：
```python
X = dataset.iloc[:,:-1]
y = dataset.iloc[:,-1]
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25,
random_state = 0)
```

### 训练支持向量分类器并使用网格搜索调整其参数

在本部分中，搜索参数在“param_grid”字典中定义，并使用训练集拟合“GridSearchCV”对象。

代码：
```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC
param_grid = {'C': [0.1,1, 10, 100, 1000], 'gamma':
[1,0.1,0.01,0.001,0.0001], 'kernel': ['rbf']}
grid = GridSearchCV(SVC(),param_grid,refit=True,verbose=3)
grid.fit(X_train,y_train)
```

代码：
```python
grid.best_params_
```

输出：
{'C': 1000, 'gamma': 0.1, 'kernel': 'rbf'}

输出展示了该数据集支持向量分类器的最佳参数。

代码：
```python
grid_predictions = grid.predict(X_test)
print(classification_report(y_test,grid_predictions))
```

输出：

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 1 | 0.89 | 1.00 | 0.94 | 17 |
| 2 | 1.00 | 0.90 | 0.95 | 21 |
| 3 | 1.00 | 1.00 | 1.00 | 15 |
| 准确率 | | | 0.96 | 53 |
| 宏平均 | 0.96 | 0.97 | 0.96 | 53 |
| 加权平均 | 0.97 | 0.96 | 0.96 | 53 |

我们达到了96%的准确率，从而证明支持向量机是优秀的分类器，因为它们在不同类别之间找到一个最优超平面，使得数据点彼此显著相似（即支持向量）。相比之下，大多数其他分类算法基于在类别内部寻找相似性的原理。SVM的这一特性使其对异常值不那么敏感，并且只考虑支持向量。SVM的局限性在于它们是线性模型，并且在处理非线性可分数据集时需要高计算能力，因为必须将数据映射到更高维度。在下一章中，我们将讨论人工神经网络。

### 练习

- 1. 支持向量机如何对线性可分数据进行分类？
- 2. 参数“gamma”在径向基函数中的作用是什么？
- 3. 网格搜索如何优化机器学习模型的参数？
- 4. 在乳腺癌和糖尿病数据集上应用SVM，并与其他分类算法的性能进行比较。

### 参考文献

Charytanowicz, M., Niewczas, J., Kulczycki, P., Kowalski, P. A., Łukasik, S., & Zak, S. (2010). Complete gradient clustering algorithm for features analysis of X-ray images. *Advances in Intelligent and Soft Computing*. https://doi.org/10.1007/978-3-642-13105-9_2.
Dua, D., & Graff, C. (2017). *[UCI] Machine Learning Repository*. http://archive.ics.uci.edu/ml.
Wang, P. W., & Lin, C. J. (2014). Support vector machines. In *Data Classification: Algorithms and Applications*. https://doi.org/10.1201/b17320.

![](img/4e70e3dd368f8cba26a870b933696bfa_238_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 13 神经网络与深度学习

### 引言

在学习了不同类型的机器学习算法及其应用之后，本章我们将研究另一种广泛使用的监督学习算法——人工神经网络（ANNs）或神经网络。顾名思义，ANNs的开发是为了模拟构成人脑的神经网络或神经元。它们主要用于对收集的数据进行统计研究和建模。其作用被视为标准非线性回归分析模型的替代品。它们通常用于解决可以用预测或分类来表达的问题。经过大约六十年的研究，神经网络在各个领域都有应用——从语音和图像识别与分类、文本识别、医学诊断到欺诈检测等。

### 神经网络架构

图13.1展示了神经网络的一般架构。它由三个不同的层组成：输入层、隐藏层和输出层。最前面的层是输入层，包含输入特征或输入神经元。中间层是隐藏层；“隐藏”一词意味着不易看到的数学计算过程，有时也被称为黑箱。不同的网络根据应用具有不同数量的隐藏层。一个

![](img/4e70e3dd368f8cba26a870b933696bfa_239_0.png)

图13.1 人工神经网络的简单架构。

![](img/4e70e3dd368f8cba26a870b933696bfa_240_0.png)

Z = (W₁X₁ + W₂X₂ + b₁)
输出 = sigmoid(Z)

图13.2 前向传播，计算输出。

包含多个隐藏层的ANN被称为深度神经网络。最后一层是输出层，包含网络的输出。

### 神经网络的工作原理

我们将首先以一个简单的神经元为例，研究它如何计算或预测输出。
神经元主要由输入、特征、权重、偏置和激活函数组成。权重定义了特征的重要性，正如我们在线性回归模型中观察到的那样。加权特征的总和被传递给一个激活函数，并使用以下公式计算：

Z = W₁X₁ + W₂X₂ + b

其中“Ws”是特征的权重，“Xs”是输入特征，“b”是偏置。偏置是一个小的随机数，用于确保对于任何Ws和Xs的值，“Z”不会等于零（图13.2）。

### 激活函数

神经网络中的激活函数根据加权和“Z”决定给定的神经元是否应该被“激活”或“不激活”。因此，最简单的激活函数是：如果“z”大于零或为正，则f(z) = 1；如果“z”为负，则f(z) = 0。这个函数被称为阶跃函数，因为它提供的输出要么是“0”，要么是“1”。我们可以生成其他类型的激活函数，这些函数可以根据“Z”将某些值传递到其他层，而不仅仅是“1”或“0”。
图13.3展示了三种激活函数：

![](img/4e70e3dd368f8cba26a870b933696bfa_240_1.png)

图13.3 激活函数。

### 激活函数

1.  “sigmoid”函数对任意“z”值返回介于“0”和“1”之间的值。sigmoid函数通常用于深度神经网络的输出层。
2.  “Tanh”函数在“z”值通过它时，会产生介于“–1”到“1”之间的输出。
3.  “ReLU”函数，也称为修正线性单元，是最常用的激活函数。它对“z”的负值返回“0”，如果“z”是正值则返回“z”本身。

### 前向传播的步骤

让我们重新审视图13.2，并注意基于输入特征计算输出的步骤：

1.  为输入特征分配权重。
2.  计算所有输入特征的加权和并加上偏置（即“Z”）。
3.  将Z的值通过激活函数并返回输出。

神经网络的主要目标是为输入特征计算合适的权重以获得输出。将输出与原始值进行比较，并计算误差或损失。接下来，将此损失反向传播以优化权重。这种计算输出、比较损失和更新权重的过程会迭代进行，直到我们获得最小损失。这种最小化误差的过程称为梯度下降。

### 梯度下降

梯度下降算法决定了权重如何更新。假设我们有一个通过前向传播方法计算出的输出“ŷ”，而实际值是“y”。此时，我们将使用一个函数来计算误差，这个函数称为损失函数或代价函数。均方误差，即我们第8章讨论过的所有平方误差的总和，也是一种损失或代价函数。单个输出值将按如下方式计算：

损失 = 1/2*(y – ŷ)^2

如果使用不同的随机权重，通过前向传播步骤计算输出“n”次，同时最小化误差，那么在绘制损失与权重的关系图时，我们将得到如图14.4所示的图形。接下来，我们可以选择误差最小的权重。对于一个或两个特征、两个权重和一个神经元，这些步骤是可行的。然而，对于许多特征、权重和神经元，遵循上述过程找到最佳权重组合将需要不确定的时间。因此，梯度下降算法作为一种替代方法应运而生——其中权重以每次最小化损失的方式进行更新，从而获得的模型将获得最小误差（图13.4）。

梯度下降算法背后的基本思想是，对函数求导会得到其导数——即函数的斜率，更具体地称为梯度。一旦我们获得了梯度，我们就可以继续寻找函数的最小值。著名的山顶例子可以进一步帮助理解这一点。假设我们位于山顶某处，想要蒙着眼睛下山。虽然我们看不到山底，但我们可以用脚感受坡度，并能够朝着山底迈步。因此，我们可以通过对损失函数关于权重求导来定位最小误差的方向，并反向传播此信息以更新权重（图13.5）。应更新的权重量取决于损失函数的导数或梯度以及学习率（$\alpha$）。

用户定义学习率，它是算法为达到最小损失值所采取的步长。如果步长太长，可能会错过最小值。相应地，如果步长太短，则需要更多时间才能到达底部。梯度下降算法有许多变体——例如RMSprop、adam等——它们被称为优化器，因为它们能增强权重，从而改进预测。

### 反向传播

通过前向传播过程，我们理解激活“A”的输出是“Z”的函数；“Z”是权重“W”和偏置“b”的函数。为了计算损失关于权重的导数，我们使用每个函数的偏导数。首先，我们计算损失函数关于激活函数的导数。其次，我们使用此值找到激活函数关于“Z”的导数。最后，我们确定“Z”关于“W”的导数。这种将损失反向传播以更新权重的过程称为反向传播。

在深度神经网络中，当我们迭代地遵循这些前向传播和反向传播过程来更新每个权重时，这会变得复杂。此外，当层数超过一层时，导数链会变长（图13.6），但思想保持不变。

拥有多个权重和激活函数使神经网络能够处理线性和非线性数据集。神经网络的这些特性也使其容易过拟合训练数据。因此，它们需要大量的参数调整才能获得最佳结果。

### 使用TensorFlow实现神经网络

正如我们迄今为止所研究的，神经网络的训练包含许多函数和数学；然而，Python包提供了非常直接的实现。Python中有各种包可用于执行神经网络。这些包括TensorFlow、Pytorch和Theano等。我们将使用TensorFlow，这是一个由Google开发的开源深度学习库。TensorFlow有两种类型的包。第一种是普通TensorFlow，使用CPU进行计算，另一种是GPU版本。由于神经网络涉及大量同时进行的计算，GPU版本将计算转移到显卡以实现更快的处理。对于本书中的项目，可以使用任何版本，因为我们将处理小型数据集，但在处理大型数据集时强烈推荐使用GPU版本。首先，我们将使用心脏病数据集进行分类（表13.1）。

**代码：**

```
dataset = pd.read_csv('heart.csv')
dataset.head()
```

**输出：**
然后我们分离因变量和自变量。

**代码：**

```
X = dataset.iloc[:,:-1]
y = dataset.iloc[:,-1]
```

**表13.1**
心脏病数据集

| 年龄 | 性别 | cp | trestbps | chol | fbs | restecg | thalach | exang | Oldpeak | Slope | ca | thal | 目标 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 63 | 1 | 3 | 145 | 233 | 1 | 0 | 150 | 0 | 2.3 | 0 | 0 | 1 | 1 |
| 1 | 37 | 1 | 2 | 130 | 250 | 0 | 1 | 187 | 0 | 3.5 | 0 | 0 | 2 | 1 |
| 2 | 41 | 0 | 1 | 130 | 204 | 0 | 0 | 172 | 0 | 1.4 | 2 | 0 | 2 | 1 |
| 3 | 56 | 1 | 1 | 120 | 236 | 0 | 1 | 178 | 0 | 0.8 | 2 | 0 | 2 | 1 |
| 4 | 57 | 0 | 0 | 120 | 354 | 0 | 1 | 163 | 1 | 0.6 | 2 | 0 | 2 | 1 |

### 数据缩放

数据缩放是训练神经网络之前设置的一个重要预处理阶段，因为参数分布的大幅变化会影响激活函数。

```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X_norm, y, test_size = 0.25, random_state = 0)
```

### TensorFlow 2.0

在此示例中，使用TensorFlow 2.0版本——这是当前的稳定版本。可以使用以下代码获取此版本的TensorFlow：

```
import tensorflow as tf
tf.__version__
```

输出
'2.0.0'

TensorFlow有一个名为Keras的库，它为构建神经网络提供了简单直观的API。它有一个名为“Sequential”的类，可用于创建神经元层。我们可以在Jupyter Notebook中使用“help(<类名>)”来查找任何类的详细信息。现在，让我们导入这个类并构建一些模型。

```
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
```

Dense类用于构建全连接神经网络，其中每个神经元都与其他每个神经元相连。

### 创建模型

使用顺序类创建多层神经网络有两种方法。第一种是一次性传递一个层列表，第二种是逐个添加层。

### 模型 – 作为层列表

```
model = Sequential([
    Dense(units=2),
    Dense(units=2),
    Dense(units=1)
])
```

在本节中，我们初始化了“Sequential”类，并传入一个“Dense”对象的列表。“Dense”使用了多种参数，例如“units”，它表示相应层所需的神经元数量。我们将在本项目中遇到其他参数时再进行讨论。现在，我们创建了神经网络的三层，并将其作为对象保存在“model”变量中。

### 模型 – 逐层添加

此外，我们也可以使用“.add()”方法将全连接层逐个添加到模型对象中。模型在上面的代码块中定义，下面的代码块与之类似。

```python
model = Sequential()

model.add(Dense(2))
model.add(Dense(2))
model.add(Dense(1))
```

### 构建模型

在本节中，我们将构建一个模型来对心脏病数据集进行分类。

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
model = Sequential()

model.add(Dense(units=13,activation='relu',input_shape=(13,)))
model.add(Dense(units=7,activation='relu'))

model.add(Dense(units=1,activation='sigmoid'))

#### For a binary classification problem
model.compile(loss='binary_crossentropy',optimizer='adam',
              metrics=["accuracy"])
model.summary()
```

输出：
Model: "sequential"

| Layer (type) | Output Shape | Param # |
| :--- | :--- | :--- |
| dense (Dense) | (None, 13) | 182 |
| dense_1 (Dense) | (None, 7) | 98 |
| dense_2 (Dense) | (None, 1) | 8 |
| Total params: 288 | | |
| Trainable params: 288 | | |
| Non-trainable params: 0 | | |

Dense对象使用了相应层的单元数和激活函数。在本例中，我们选择了“relu”或修正线性单元激活函数。需要注意的是，对于第一层，有一个可选参数名为“input_shape”：它采用输入特征的维度作为输入，这里我们有“13”个特征。对于最后一层，我们选择了“sigmoid”激活函数，因为所考虑的问题是一个二分类问题，我们只有两个类别。在确定层数和每层神经元数量时，没有明确的经验法则可循。然而，计算神经元数量的最佳实践是将特征数量的一半加上输出神经元数量后四舍五入，因为神经元数量不能是分数。在这个例子中，特征是“13”，输出有“1”个神经元。因此，我们为隐藏层选择了“7”个神经元。添加层之后，我们编译了模型。在编译模型时，我们声明了在训练模型时要显示的参数——例如损失函数、优化器和评估指标。不同的任务使用不同的损失函数，这也取决于最后一层的神经元数量。表13.2展示了一些在不同机器学习任务中令人满意的参数组合。

由于本任务是一个二分类问题，我们将使用“binary_crossentropy”作为损失函数；优化器的作用是最小化这个损失。“model.summary()”在输出中展示了模型的架构。

### 训练模型

```python
model.fit(x=X_train,
          y=y_train,
          epochs=400,
          validation_data=(X_test, y_test), verbose=1
          )
```

```
Train on 227 samples, validate on 76 samples
Epoch 1/400
227/227 [==============================] - 4s 17ms/sample - loss: 0.8407 - accuracy: 0.4405 - val_loss: 0.9136 - val_accuracy: 0.3289
.
.
.
Epoch 400/400
227/227 [==============================] - 0s 547us/sample - loss: 0.0994 - accuracy: 0.9692 - val_loss: 0.4028 - val_accuracy: 0.8816
```

**表 13.2**
各种机器学习任务的损失函数

| 机器学习任务 | 损失函数 | 优化器 |
| :--- | :--- | :--- |
| 多分类问题 | 'categorical_crossentropy' | 'rmsprop', 'adam' |
| 二分类问题 | 'binary_crossentropy' | 'rmsprop', 'adam' |
| 回归问题 | 'mse' | 'rmsprop', 'adam' |

![](img/4e70e3dd368f8cba26a870b933696bfa_247_0.png)

**图 13.7** 模型的训练与验证性能。

正如在sklearn对象中显而易见的，Keras的Sequential对象也有用于训练模型的“fit”方法。“fit”方法接受训练变量、测试变量和轮次（epochs）。轮次是我们希望在整个训练数据上进行前向和反向传播迭代的次数。我们已经了解到，每次迭代都会最小化损失。然而，过多的迭代会导致训练数据过拟合。为了克服这个问题，我们将首先使用该方法进行试验，以检查模型是否过拟合。接下来，我们将学习如何防止过拟合。“fit”方法还使用“verbose”参数，以便在训练模型时，每个轮次完成后获得视觉上吸引人的输出。

### 过拟合

训练模型的性能参数可以在Sequential对象的“history.history”属性中找到。它包含损失和准确率，因为我们传入了“accuracy”作为指标。

```python
model_performance = pd.DataFrame(model.history.history)
ax = model_performance.plot()
ax.set_xlabel('Epoch')
```

输出：
图13.7显示，对于初始轮次，训练和验证准确率几乎相等。再经过几个轮次后，“val_accuracy”变得低于训练准确率。这是训练数据过拟合的迹象。对于损失也可以观察到相同的趋势，因为val_loss在某些轮次后开始增加。经过400个轮次后，我们的模型已经过拟合了。

### Dropout 和 早停法

用于减少过拟合的两种常用方法是：

1.  向模型中添加Dropout层，或者当全连接层优化每个神经元的所有权重时，神经元之间会建立相互依赖关系。这降低了每个神经元的实际能力，从而导致训练数据过拟合。这可以通过在训练过程中“静默”一些神经元来解决。在每个轮次随机选择神经元并忽略或丢弃它们。这样，每个神经元变得更加独立。用户可以指定每个轮次要丢弃的神经元数量。

2.  早停法，或者用户可以通过跟踪验证损失的增加，在模型逐渐过拟合时停止训练过程。在下一个代码块中，我们将研究它们的实现。

**代码：**

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Activation, Dropout
model = Sequential()

model.add(Dense(units=13,activation='relu',input_shape=(13,)))
model.add(Dropout(0.5))
model.add(Dense(units=7,activation='relu'))

model.add(Dropout(0.5))
model.add(Dense(units=1,activation='sigmoid'))

#### For a binary classification problem
model.compile(loss='binary_crossentropy',
              optimizer='adam',metrics=["accuracy"])
model.summary()
```

**输出：**

Model: "sequential_1"

| Layer (type) | Output Shape | Param # |
| :--- | :--- | :--- |
| dense_3 (Dense) | (None, 13) | 182 |
| dropout (Dropout) | (None, 13) | 0 |
| dense_4 (Dense) | (None, 7) | 98 |
| dropout_1 (Dropout) | (None, 7) | 0 |
| dense_5 (Dense) | (None, 1) | 8 |

Total params: 288
Trainable params: 288
Non-trainable params: 0

Dropout层被引入在密集连接的神经元层之间。Dropout层接受一个介于“0”和“1”之间的值，表示用户选择在每个轮次丢弃的神经元比例。

**代码：**

```python
from tensorflow.keras.callbacks import EarlyStopping
early_stop = EarlyStopping(monitor='val_loss', mode='min', verbose=1, patience=5)
model.fit(x=X_train,
          y=y_train,
          epochs=400,
          validation_data=(X_test, y_test), verbose=1,
          callbacks=[early_stop]
          )
```

**输出：**

```
Train on 227 samples, validate on 76 samples
Epoch 1/400
227/227 [==============================] - 2s 9ms/sample - loss: 0.6937 - accuracy: 0.5991 - val_loss: 0.7043 - val_accuracy: 0.5263
.
.
.
.
Epoch 152/400
227/227 [==============================] - 0s 655us/sample - loss: 0.4853 - accuracy: 0.7665 - val_loss: 0.4106 - val_accuracy: 0.8026
Epoch 00152: early stopping
```

一个早停对象作为回调对象传递给fit方法。回调对象可以在模型训练期间执行任务，例如在“EarlyStopping”回调的情况下，在跟踪验证的同时阻止模型。“EarlyStopping”类使用一个参数来监控；“mode”参数指示跟踪的类型，例如，如果我们想跟踪验证损失，那么我们的目标是让它最小。如果我们想跟踪验证准确率，我们将保留为“max”。“patience”参数用于在条件满足后等待一些轮次，因为损失或准确率的曲线可能存在尖峰。因此，可能会有某些增益或损失，我们更希望我们的早停对象忽略这些间歇性的尖峰。在输出中，我们可以观察到模型在152个轮次后停止了。通过早停法，我们可以设置大量的轮次，因为模型会在开始过拟合的那一刻自动停止训练。

**代码：**

```python
model_performance = pd.DataFrame(model.history.history)
ax = model_performance.plot()
ax.set_xlabel('Epoch')
```

### 模型评估

模型对象有一个名为“predict_classes”的方法，我们可以将测试集传递给它进行预测。我们将使用sklearn的classification_report和confusion_matrix来评估模型。

```
predictions = model.predict_classes(X_test)

from sklearn.metrics import classification_report,confusion_matrix

print(confusion_matrix(y_test,predictions))
print(classification_report(y_test,predictions))
```

**输出：**
[[20 13]
 [ 2 41]]

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.91 | 0.61 | 0.73 | 33 |
| 1 | 0.76 | 0.95 | 0.85 | 43 |
| accuracy | | | 0.80 | 76 |
| macro avg | 0.83 | 0.78 | 0.79 | 76 |
| weighted avg | 0.82 | 0.80 | 0.79 | 76 |

该模型的准确率为80%，远高于该模型的基础准确率——即56%。

### 预测新实例

该模型的“predict”方法产生分类概率。在预测之前，新数据必须通过“sc”对象进行归一化，该对象用于转换独立特征。

```
Code:
new_data=dataset.iloc[2,:-1].values
model.predict(sc.transform([new_data]))
```

```
Output:
array([[0.9287414]], dtype=float32)
```

在这种情况下，我们得到属于类别“1”的概率为0.93。我们可以使用“predict_classes”方法来生成类别。

### 使用神经网络预测乳腺癌

在本项目中，我们将使用威斯康星乳腺癌（诊断）数据集，该数据集在第9章关于逻辑回归的内容中使用过。该数据集包含30个特征，这些特征源自良性与恶性乳腺肿瘤的细胞图像。共有569个观测值——其中357个实例为良性，212个实例为恶性肿瘤。因此，模型的基线准确率为62.7%。数据集中没有“空值”，但包含两个不需要的列（即“id”和“Unnamed:32”），我们将移除它们。类别为字符串数据类型，因此我们将通过将“B”标记为“0”，将“M”标记为“1”来将其转换为数值类型。

```
Code:
dataset = pd.read_csv('Breast_Cancer.csv')

dataset.drop(['id','Unnamed: 32'],axis=1,inplace=True)
dataset['diagnosis'] = dataset['diagnosis'].map({'B':0,'M':1})
```

### 分离因变量和自变量数据集

```
Code:
X = dataset.iloc[:,1:].values
y =dataset.iloc[:,0].values
```

### 数据缩放

```
Code:
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
```

### 将数据集划分为训练集和测试集

```
Code:
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.20,
random_state = 101)
```

### 创建模型

此时，我们将构建三层网络。第一层有“30”个神经元；第二层有“15”个神经元；最后一层有一个神经元，使用sigmoid激活函数，因为这是一个二分类问题。在中间，我们添加了dropout层，其神经元丢弃概率表示为“0.5”。在编译模型时，我们使用“binary_crossentropy”作为损失函数，“rmsprop”作为优化器。最后，我们使用了带有早停回调对象的模型拟合，这将防止模型过拟合。

```
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Activation, Dropout
model = Sequential()

#
model = Sequential()
model.add(Dense(units=30,activation='relu'))
model.add(Dropout(0.5))

model.add(Dense(units=15,activation='relu'))
model.add(Dropout(0.5))

model.add(Dense(units=1,activation='sigmoid'))
model.compile(loss='binary_crossentropy',optimizer='rmsprop',
              metrics=['accuracy'])

from tensorflow.keras.callbacks import EarlyStopping
early_stop = EarlyStopping(monitor='val_loss', mode='min', verbose=1,
patience=25)
model.fit(x=X_train,
          y=y_train,
          epochs=400,
          batch_size= 64,
          validation_data=(X_test, y_test), verbose=1,
          callbacks=[early_stop]
)
```

接下来，我们将绘制验证损失和训练损失数据，以确认模型是否过拟合。

```
model_loss = pd.DataFrame(model.history.history)
ax = model_loss[['loss','val_loss']].plot()
ax.set_xlabel('Epoch')
```

图13.9中的图表显示，训练损失和验证损失几乎相似，这意味着模型没有过拟合。

### 模型评估

```
Code:
predictions = model.predict_classes(X_test)
from sklearn.metrics import classification_report,confusion_matrix

print(confusion_matrix(y_test,predictions))
print(classification_report(y_test,predictions))
```

```
Output:
[[72  0]
 [ 9 33]]
              precision    recall  f1-score   support

           0       0.89      1.00      0.94        72
           1       1.00      0.79      0.88        42

    accuracy                           0.92       114
   macro avg       0.94      0.89      0.91       114
weighted avg       0.93      0.92      0.92       114
```

该模型达到了92%的准确率，良性类别的召回率为“1”，或者更准确地说，对良性类别没有错误预测。
在下一节中，我们将研究一种特殊类型的神经网络，它主要用于图像数据。

### 卷积神经网络

对于计算机而言，图像是以特定顺序存储的像素强度集合。对我们来说，图像是颜色的集合。我们见过图像拼图，图像被切成小的子部分，然后后续任务是将这些小部分重新组合成完整的图像。单独的子部分没有任何意义。简单神经网络也是如此。

如果我们想在图像数据上训练人工神经网络，我们必须从图像中提取所有像素，并将每个像素作为特征输入神经网络。虽然单个特征包含图像信息，但当局部像素组合在一起时，图像更容易理解。在图13.10中，我们可以看到当图像被输入神经网络时是如何失真的。

卷积神经网络（CNN）是用于图像数据或空间数据的著名深度学习模型。CNN可以学习局部空间特征，而ANN可以单独学习特征。CNN使用一个小窗口或滤波器进行学习。图像被分成小的子部分，并使用多个滤波器来研究不同的局部特征，如边缘和纹理。通过这种方式，这些基本特征被组合起来创建更高阶的特征——例如眼睛和手等。

这些滤波器是数字矩阵，可以被训练或更新。CNN使用正确的训练滤波器从图像数据中检测必要的特征，并提取相关的预测特征（图13.11）。滤波器通过使用上述反向传播方法在每次迭代中进行优化。从设计上讲，卷积是两个对象上的数学函数，其结果是一个对象在与另一个对象操作时如何变化。这个过程也称为特征映射。

此外，除了卷积层之外，还有其他层；这些是池化层和展平层。池化方法也在图像像素上滑动一个窗口，并将局部特征融合成一个特征。池化层可以有多种类型：

### 使用TensorFlow实现CNN

在本项目中，我们将使用CNN对疟疾寄生虫感染细胞和正常未感染细胞的光学显微镜图像进行分类。该数据集由美国国家医学图书馆（NLM）存档（IRB#12972），并曾用于Rajaraman等人（2018）的研究。数据集包含27,558张细胞图像，其中寄生虫感染细胞和未感染细胞的实例数量相等。然而，为了降低本项目的计算强度，我们为每个类别选择了1,000张图像，这些图像已作为本章的补充文件提供。

### 导入库

为了加载图像数据，我们需要一些额外的库，因为图像数据通常由单个图像文件组成，必须逐一加载。每个类别的图像分别保存在不同的文件夹中，我们需要访问并读取每个文件。因此，我们需要一个名为“os”的内置Python库，它有助于处理文件和目录。此外，我们还需要一个处理图像文件的库，“Image”包将满足这一需求。

```
Code:
#Import some necessary Modules
import os
import numpy as np
from PIL import Image
import matplotlib.pyplot as plt
```

### 导入数据集

我们将两个不同类别的图像保存在不同的文件夹中。文件夹“Parasitized_1000”包含1,000张感染细胞的图像，文件夹“Uninfected_1000”包含1,000张正常细胞的图像。

```
print(os.listdir("./"))
```

```
['.ipynb_checkpoints', 'Parasitized_1000', 'Uninfected_1000']
```

可以使用OS模块的“listdir()”方法列出目录中的文件夹和文件。它以目录路径作为输入参数。要查看当前目录的内容，我们可以将字符串“./”传递给“listdir”方法。

```
def image_loader(dr):
    IMG_list = []
    read = lambda im: np.asarray(Image.open(im).
                                convert("RGB").resize((64, 64)))
    for image_file in os.listdir(dr):
        Path = os.path.join(dr, image_file)
        _, ftype = os.path.splitext(Path)
        if ftype == ".png":
            img = read(Path)
            IMG_list.append(np.array(img)/255.)
    return IMG_list
Parasitized = np.array(image_loader('./Parasitized_1000'))
Uninfected = np.array(image_loader('./Uninfected_1000'))
Parasitized.shape
```

```
(1000, 64, 64, 3)
```

在上面的代码块中，我们提到了一个名为“Dataset_loader()”的函数。它使用保存图像的目录路径，读取每张图像，将其调整为64 × 64像素，进行转换，并将其附加到NumPy数组中。最后，它返回附加了所有图像的数组。在输出中，我们可以观察到“Parasitized”变量的形状，其中1,000张64 × 64像素、具有三个颜色通道（即“RGB”）的图像被堆叠在一起。我们调整了图像大小以减少内存占用，以便该示例可以在任何计算机上执行，否则存储图像数据将成为一项相当艰巨且耗费内存的任务。

```
Uninfected_label = np.zeros(len(Uninfected))
Parasitized_label = np.ones(len(Parasitized))
```

在这里，我们生成了1,000个零和1,000个一来标记数据集，其中未感染细胞将被标记为“0”，感染或寄生虫感染细胞将被标记为“1”。

### 将数据集划分为训练集和测试集

```
#### Merge data
X = np.concatenate((Uninfected, Parasitized), axis = 0)
y = np.concatenate((Uninfected_label, Parasitized_label), axis = 0)

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.3)
```

图像被分配给自变量（即“X”），标签存储在变量“y”中。接下来，数据集被随机划分为训练集和测试集，特征和标签分别对应。让我们看看训练集中的图像。在下面的代码块中，我们创建一个15 × 15英寸的画布，从训练集中提取12张图像及其标签，并将它们绘制在画布上（图13.13）。

```
fig=plt.figure(figsize=(10,10))

for i in range(1, 13):
    ax = fig.add_subplot(3, 4, i)
    if y_train[i] == 0:
        ax.title.set_text('Uninfected')
    else:
        ax.title.set_text('Parasitized')
    plt.imshow(X_train[i], interpolation='nearest')
plt.show()
```

**输出：**

### 构建模型

**代码：**

```
from tensorflow.python.keras.models import Sequential
from tensorflow.python.keras.layers import Dense, Flatten, Conv2D, MaxPool2D, Dropout

model = Sequential()
model.add(Conv2D(16, (3,3), activation='relu', input_shape=(64,64,3)))
model.add(MaxPool2D(2,2))
model.add(Dropout(0.2))

model.add(Conv2D(64, (3,3), activation='relu'))
model.add(MaxPool2D(2,2))
model.add(Dropout(0.5))

model.add(Flatten())
model.add(Dense(64, activation='relu'))
model.add(Dropout(0.5))

model.add(Dense(1, activation='sigmoid'))
model.compile(loss='binary_crossentropy',
              optimizer='rmsprop', metrics=['accuracy'])
model.summary()
```

**输出：**
Model: "sequential_5"

| 层 (类型) | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| conv2d_10 (Conv2D) | (None, 62, 62, 16) | 448 |
| max_pooling2d_10 (MaxPooling2D) | (None, 31, 31, 16) | 0 |
| dropout_15 (Dropout) | (None, 31, 31, 16) | 0 |
| conv2d_11 (Conv2D) | (None, 29, 29, 64) | 9280 |
| max_pooling2d_11 (MaxPooling2D) | (None, 14, 14, 64) | 0 |
| dropout_16 (Dropout) | (None, 14, 14, 64) | 0 |
| flatten_5 (Flatten) | (None, 12544) | 0 |
| dense_10 (Dense) | (None, 64) | 802880 |
| dropout_17 (Dropout) | (None, 64) | 0 |
| dense_11 (Dense) | (None, 1) | 65 |
| ================================================================= | | |
| 总参数: 812,673 | | |
| 可训练参数: 812,673 | | |
| 不可训练参数: 0 | | |

该模型包含除dropout层之外的七个层，它们分别是：

- 维度为3 × 3、具有16个滤波器和ReLU激活函数的卷积层，
- 大小为2 × 2的最大池化层，
- 具有64个3 × 3维度滤波器和ReLU激活函数的第二个卷积层，
- 大小为2 × 2的第二个最大池化层，
- 展平层，
- 具有64个神经元和ReLU激活函数的全连接密集层，以及
- 一个用于二元分类的、具有sigmoid函数的单个神经元。

该模型使用“binary_crossentropy”损失函数和“rmsprop”优化器进行编译。

### 训练模型

在这种情况下，由于完整的epoch太大，由于内存限制，一次训练所有epoch将很困难。因此，我们将epoch划分为批次，然后一次训练一个批次。这里，我们选择每个批次8张图像。对于其余部分，我们添加了早停回调（图13.14）。

```
Code:
from tensorflow.keras.callbacks import EarlyStopping
early_stop = EarlyStopping(monitor='val_loss', mode='min', verbose=1, patience=5)
model.fit(x=X_train,
          y=y_train,
          epochs=400,
          batch_size= 8,
          validation_data=(X_test, y_test), verbose=1,
          callbacks=[early_stop]
          )
```

```
Output:
Train on 1400 samples, validate on 600 samples
Epoch 1/400
1400/1400 [==============================] - 6s 4ms/sample - loss: 0.7617 - accuracy: 0.5771 - val_loss: 0.6414 - val_accuracy: 0.7083
.
.
.
```

## 14 机器学习项目

### 引言

至此，我们已经学习了五种用于分类的监督学习算法——具体来说，是逻辑回归、k-近邻、随机森林、支持向量机和人工神经网络。在本章中，我们将从头到尾处理一个实际问题——从数据检索到根据模型在数据集上的性能选择模型。我们已经了解到，各种分类算法各有优缺点——例如，逻辑回归和支持向量机在线性可分数据上表现良好，而K-近邻、决策树和人工神经网络则可以处理非线性分类边界。

机器学习项目的第一步是数据检索和选择合适的特征。在这个例子中，我们将使用基因编码的蛋白质序列来训练模型，以发现它们与年龄相关疾病之间的关联。

老年时期的生活质量通常远低于青年时期，因为老年人经常遭受多种与年龄相关的疾病（ARDs）——例如痴呆症、动脉硬化、骨质疏松症、糖尿病、骨关节炎或癌症。死亡原因也可能与组织逐渐萎缩、神经病变或微血管渗漏有关。疾病基因的预测通常是一个分类问题，其中与疾病相关的基因与良性基因被区分开来。机器学习技术可用于根据特征对一组类似的基因进行分类。在这个例子中，我们将尝试训练能够识别与年龄相关疾病相关的基因的模型。这里使用的数据集和特征是（Srivastava等人，2016年）所用数据集的一个子集。特征子集包括基因编码蛋白质的序列相关属性——例如疏水性、极性、极化率、二级结构、范德华体积、电荷、溶剂可及性等。这些特征可以使用PROFEAT（https://www.hsls.pitt.edu/obrc/index.php?page=URL1153154153）等工具从蛋白质序列中检索。虽然还有许多其他特征，如网络相互作用特征和细胞位置特征，但我们将仅使用基于序列的特征，以使数据集足够小，可以在任何本地机器上进行训练。本章的目标是测试我们从第9-13章学到的监督算法，以评估它们在单个数据集上的性能。此外，本章补充文件中提供的Jupyter Notebook可以用作模板，一次性实现多种算法。

### 导入库

我们将从导入所需的库开始。

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
```

### 导入数据集

数据集以Excel格式保存，名为“genes_data.xlsx”。可以在本章的补充文件中找到。

```python
dataset = pd.read_excel('protein_dataset.xlsx')
dataset.shape
```

输出：
```
(658, 75)
```

数据集有659个实例和75个特征。所有这些都可以通过蛋白质序列计算得出。其中一些重要特征是：

- 1. 疏水性
- 2. 归一化范德华
- 3. 极性
- 4. 极化率
- 5. 电荷
- 6. 溶剂可及性
- 7. 二级结构
- 8. 表面张力
- 9. 蛋白质-蛋白质界面热点倾向
- 10. 蛋白质-DNA界面倾向
- 11. 蛋白质-RNA界面倾向
- 12. 分子量
- 13. 水中溶解度
- 14. 氨基酸柔性指数

大多数特征内部都有子组，使得总特征数达到74个，最后一列是标签，其中与年龄相关的基因标记为“1”，良性基因标记为“0”。

```python
dataset['Target'].value_counts()
```

输出：
```
1    329
0    329
Name: Target, dtype: int64
```

数据集具有相等的正负集实例，因此基础准确率为50%。接下来，我们分别分离因变量和自变量（即“y”和“x”）。

```python
X = dataset.iloc[:,2:-1].values
y = dataset.iloc[:,-1].values
```

特征使用sklearn的“StandardScaler”预处理类进行缩放。

```python
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_norm = sc.fit_transform(X)
```

### PCA

让我们尝试使用PCA在二维空间中可视化实例的分布。

```python
from sklearn.decomposition import PCA
sklearn_pca = PCA(n_components=2)
PCs = sklearn_pca.fit_transform(X_norm)
data_transform = pd.DataFrame(PCs,columns=['PC1', 'PC2'])
data_transform = pd.concat([data_transform,dataset.iloc[:,-1]],axis=1)
```

![](img/4e70e3dd368f8cba26a870b933696bfa_265_0.png)

图 14.1 数据集的PCA图。

```python
fig, axes = plt.subplots(figsize=(10,8))
sns.set_style("whitegrid")
sns.scatterplot(x='PC1',y='PC2',data = data_transform,hue='Target',s=60,
cmap='grey')
```

**输出：**
从图14.1中，重要的是要注意，实例在二维空间中基于序列特征混合得很好。

### 将数据集划分为训练集和测试集

如我们在前面章节中所讨论的，划分数据集对于评估测试集中的模型非常重要。在这种情况下，将使用sklearn的“train_test_split”处理器来实现这一目的。

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X_norm, y, test_size = 0.20, random_state = 101)
```

现在，我们将把训练集应用于我们迄今为止学到的所有五种分类算法，并使用测试集评估每一种算法。我们将从逻辑回归开始。

Epoch 34/400
1400/1400 [==============================] - 3s 2ms/sample - loss: 0.4088 - accuracy: 0.8700 - val_loss: 0.4210 - val_accuracy: 0.8217
Epoch 00034: early stopping

<tensorflow.python.keras.callbacks.History at 0x180cf150048>

```python
import pandas as pd
model_loss = pd.DataFrame(model.history.history)
ax = model_loss[['loss','val_loss']].plot()
ax.set_xlabel('Epoch')
```

输出：
图13.14中的图表表明模型没有过拟合。

### 模型评估

```python
predictions = model.predict_classes(X_test)
from sklearn.metrics import classification_report,confusion_matrix
print(confusion_matrix(y_test,predictions))
print(classification_report(y_test,predictions))
```

输出：
```
[[226  76]
 [ 31 267]]
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0.0 | 0.88 | 0.75 | 0.81 | 302 |
| 1.0 | 0.78 | 0.90 | 0.83 | 298 |
| accuracy | | | 0.82 | 600 |
| macro avg | 0.83 | 0.82 | 0.82 | 600 |
| weighted avg | 0.83 | 0.82 | 0.82 | 600 |

![](img/4e70e3dd368f8cba26a870b933696bfa_260_0.png)

图 13.14 每个Epoch的训练损失和验证损失图。

该模型在测试集上达到了82%的良好准确率。可以通过增加早停对象的耐心值来进一步改进模型，因为我们了解到模型在训练过程中可能会出现不确定的峰值。

### 练习

- 1. 神经网络中使用前向传播如何计算输出？
- 2. 梯度下降如何帮助更新神经网络中的权重？
- 3. 解释人工神经网络训练过程中反向传播的步骤。
- 4. 为什么神经网络容易过拟合，我们如何评估人工神经网络是否过拟合？
- 5. 用于克服神经网络中过拟合问题的技术有哪些？
- 6. 将人工神经网络应用于第11章的糖尿病数据集。

### 参考文献

Rajaraman, S., Antani, S. K., Poostchi, M., Silamut, K., Hossain, M. A., Maude, R. J., Jaeger, S., & Thoma, G. R. (2018). Pre-trained convolutional neural networks as feature extractors toward improved malaria parasite detection in thin blood smear images. *PeerJ*. https://doi.org/10.7717/peerj.4568.

![](img/4e70e3dd368f8cba26a870b933696bfa_262_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

### 逻辑回归模型的训练与评估

逻辑回归是一种监督分类器，是用于对二元分类中的因变量建模的最常用机器学习算法。逻辑回归使用sigmoid函数将线性回归模型转换为分类器。因此，它在线性可分数据上表现良好。

```python
from sklearn.linear_model import LogisticRegression
Logit_classifier = LogisticRegression(random_state = 0)
Logit_classifier.fit(X_train, y_train)
y_pred = Logit_classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

```
[[14 29]
 [24 53]]

              precision    recall  f1-score   support

           0       0.37      0.33      0.35        43
           1       0.65      0.69      0.67        77

    accuracy                           0.56       120
   macro avg       0.51      0.51      0.51       120
weighted avg       0.55      0.56      0.55       120
```

在数据集上训练逻辑回归模型时，我们获得了56%的准确率，高于基线准确率。对于分类“1”类（即与年龄相关的基因），该算法的召回率为0.69，F1分数为0.6。

### K-近邻模型的训练与评估

K近邻算法是最简单的监督机器学习模型之一，其预测基于实例最近的数据点，因此可用于分类线性不可分的数据集。选择“k”值对该算法的性能至关重要。因此，我们将使用不同的“K”值训练算法，然后确定误差最小的k值。

### 选择K值

```python
from sklearn.neighbors import KNeighborsClassifier
errors = []
for i in range(1,100):
    knn = KNeighborsClassifier(n_neighbors=i)
    knn.fit(X_train,y_train)
    pred_i = knn.predict(X_test)
    errors.append(np.mean(pred_i != y_test))
plt.figure(figsize=(10,6))
plt.plot(range(1,100),errors,color='black', linestyle='dashed',
         marker='o',
         markerfacecolor='black', markersize=10)
plt.title('Error Rate vs. K Value')
plt.xlabel('K Value')
plt.ylabel('Error Rate')
```

根据图14.2，我们可以观察到在“k = 7”时误差最低，因此让我们基于七个最近邻来评估模型。

```python
from sklearn.neighbors import KNeighborsClassifier
KNN_classifier = KNeighborsClassifier(n_neighbors = 7)
KNN_classifier.fit(X_train, y_train)
y_pred = KNN_classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

输出：
[[23 20]
 [24 53]]

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.49 | 0.53 | 0.51 | 43 |
| 1 | 0.73 | 0.69 | 0.71 | 77 |
| accuracy | | | 0.63 | 120 |
| macro avg | 0.61 | 0.61 | 0.61 | 120 |
| weighted avg | 0.64 | 0.63 | 0.64 | 120 |

K-近邻模型达到了63%的准确率，高于逻辑回归模型。此外，识别与年龄相关基因的精确度为0.73，F1分数为0.71。

### 随机森林模型的训练与评估

随机森林模型由多个在随机选择的数据样本上训练的决策树组合而成。随机森林模型也被称为集成方法。模型的性能取决于在数据随机子集上生成的决策树数量。因此，我们将使用网格搜索技术，配合“n_estimator”值列表，来优化随机森林模型中的树的数量。

```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestClassifier
param_grid = {'n_estimators': [10, 100,150,200,250,300,350,400]}
RF_classifier = GridSearchCV(RandomForestClassifier(),param_grid,refit=True,verbose=0)
RF_classifier.fit(X_train,y_train)
y_pred = RF_classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

```
输出：
[[21 22]
 [23 54]]
              precision    recall  f1-score   support

           0       0.48      0.49      0.48        43
           1       0.71      0.70      0.71        77

    accuracy                           0.62       120
   macro avg       0.59      0.59      0.59       120
weighted avg       0.63      0.62      0.63       120
```

随机森林模型达到了62%的准确率，略低于K-近邻模型，而数据集的基线准确率为50%。该模型在识别“1”类或与年龄相关基因方面的精确度和F1分数均为0.71。

### SVM模型的训练与评估

支持向量机是分类任务中最常见的算法之一。借助支持向量，这些算法试图在属于不同组的数据点之间找到一个超平面。如果数据集不能线性分类，则使用核技巧将特征分类到更高维度。正如我们在前面章节中讨论的，SVM对其参数（如“c”（软间隔）、“gamma”以及生成特征对模型的影响）非常敏感。因此，这里很明显，我们将使用网格搜索技术来优化SVM分类器。

```python
from sklearn.svm import SVC
from sklearn.model_selection import GridSearchCV
param_grid = {'C': [0.1,1, 10, 100, 1000], 'gamma': [1,0.1,0.01,0.001, 0.0001], 'kernel': ['rbf']}
SVM_classifier = GridSearchCV(SVC(),param_grid,refit=True,verbose=0)
SVM_classifier.fit(X_train,y_train)
y_pred = SVM_classifier.predict(X_test)
from sklearn.metrics import confusion_matrix, classification_report
print(confusion_matrix(y_test,y_pred))
print('\n')
print(classification_report(y_test,y_pred))
```

输出：
[[10 33]
 [20 57]]

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.33 | 0.23 | 0.27 | 43 |
| 1 | 0.63 | 0.74 | 0.68 | 77 |
| accuracy | | | 0.56 | 120 |
| macro avg | 0.48 | 0.49 | 0.48 | 120 |
| weighted avg | 0.53 | 0.56 | 0.54 | 120 |

SVM的准确率低于*K*-近邻和随机森林模型，为56%。而在预测正类时，其召回率为0.74。

### ANN模型的训练与评估

人工神经网络（ANNs）是另一种常用的监督学习算法，其基于生物神经元的功能。神经元通过计算输入特征的加权和来产生输出，然后通过一个激活函数。神经元通过更新其权重来学习。权重通过一种称为梯度下降的算法进行修改。梯度下降算法利用导数来反向传播误差，并以增强网络效率的方式更新权重。

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Activation, Dropout
from tensorflow.keras.callbacks import EarlyStopping
model = Sequential()
#
model = Sequential()
model.add(Dense(units=60,activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(units=15,activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(units=1,activation='sigmoid'))
model.compile(loss='binary_crossentropy', optimizer='rmsprop',metrics=['accuracy'])
early_stop = EarlyStopping(monitor='val_loss', mode='min', verbose=1, patience=5)
model.fit(x=X_train,
y=y_train,
epochs=400,
batch_size= 64,
validation_data=(X_test, y_test), verbose=1,
callbacks=[early_stop])
```

输出：
在478个样本上训练，在120个样本上验证
Epoch 1/400
478/478 [==============================] - 2s 5ms/sample - loss: 0.8473 - accuracy: 0.5335 - val_loss: 0.6755 - val_accuracy: 0.6250
Epoch 2/400
478/478 [==============================] - 0s 278us/sample - loss: 0.8412 - accuracy: 0.5167 - val_loss: 0.6789 - val_accuracy: 0.5750

### 练习

- 1. 将前几章补充文件中提供的所有数据集应用于本章的模板，以训练各种算法，并对模型进行相互比较。
- 2. 什么是正无标签学习？
- 3. 为什么与疾病相关的基因分类大多属于PU学习范畴？请讨论。

### 参考文献

Srivastava, I., Gahlot, L. K., Khurana, P., & Hasija, Y. (2016). DbAARD & AGP: A computational pipeline for the prediction of genes associated with age related disorders. *Journal of Biomedical Informatics*. https://doi.org/10.1016/j.jbi.2016.01.004

# 15

## 自然语言处理

### 引言

到目前为止，我们已经看到数值和图像等数据作为机器学习算法的输入。在本章中，我们将使用文本数据作为机器学习的输入。自然语言处理，或称NLP，是机器学习的一个子领域，我们在此处理文本数据并使用机器学习算法来执行各种任务，如分类、生成新文本、识别关联词、文章自动摘要、语言翻译等。NLP的应用无处不在——从社交媒体平台、搜索引擎、聊天机器人、翻译器等等。在生物学领域，海量信息以研究文章的形式被埋藏。在执行数据整理、寻找实体关联（如药物-蛋白质相互作用、蛋白质-蛋白质相互作用、基因-疾病关联、基因型-表型关联等）等任务时，整理者必须查阅所有文本文献以创建数据库。如今，这些整理者在第一步使用NLP技术对文本进行分类以减少文章数量，然后使用其他复杂的NLP算法来寻找上述关联。NLP也用于在保留重要句子的同时总结长篇文章。NLP另一个有前景的应用是处理基因组或蛋白质序列，因为它们也是文本格式。NLP可以对序列进行分类或聚类，从原始序列预测新实例，并且还有许多其他有用的应用。

文本数据是非结构化数据——其词汇量非常大。不同的词可能有相同的含义，甚至相同的词也可能有不同的定义，这与Python等结构良好的编程语言不同。我们在前一章中已经了解到，图像必须根据像素强度转换为数组才能用于机器学习算法。同样，要将文本数据输入机器学习算法，文本也需要向量化，更具体地说，需要转换为具有特征的数值表示，然后才能应用于任何机器学习算法。

通常，任何NLP任务都有三个步骤：

- 1. 数据聚合，即我们收集或编译与任务目标相关的文本数据（即文章、摘要、基因序列或蛋白质序列等）。
- 2. 文本数据必须以向量格式表示。
- 3. 使用机器学习算法对其进行分析。

重申一下，数据收集是任何机器学习任务的第一步。在编译数据时，应保持数据质量。更多信息，请参阅第8章——“数据挑战”小节。收集到的文本数据称为文本语料库。

### 文本向量化

#### 词袋模型

假设我们的文本语料库中有两个句子：

- 1. "Metformin is used for treating diabetes."
- 2. "Amlodipine is used for treating hypertension."

表15.1是这两个句子的向量表示。列代表语料库的词汇表，行作为句子。句子将根据词汇表中单词的存在与否进行编码。在表15.1中，第一行是第一个句子的编码版本。我们可以观察到，在第一个陈述中，“Amlodipine”和“hypertension”列的值为“0”，因为两者在陈述中均未出现，其余列的值为“1”，这是这些词在句子中出现的次数。同样，给出了第二个句子的向量化表示。如果某个词在文本中重复两次，那么它的向量表示将是“2”。这种文本表示类型被称为“独热编码”或“词袋模型”。这些特征通常具有高维度，因为词汇量可能超过数千，并且大部分填充为零，称为稀疏矩阵。由于文本被转换为特征，我们可以将机器学习算法应用于这些特征。我们甚至可以执行简单的数学运算，例如使用欧几里得距离计算它们在空间中的距离。

**表15.1**
**文本的向量表示**

| “Metformin” | “Amlodipine” | “is” | “used” | “for” | “treating” | “diabetes” | “hypertension” |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 |

虽然“词袋模型”可以将文本转换为向量，但它将所有词一视同仁；特别是，它没有根据词本身的重要性（例如，词在句子中的重要性或词在语料库中的独特性）赋予任何权重。

#### TF-IDF

我们可以根据词在语料库中的频率来分配词的重要性及其独特性。因此，我们计算“词频-逆文档频率”，即TF-IDF。在这个术语中，TF定义为词在文本实例中的重要性。文本实例可以是一个句子、一个段落或一篇文章。词频通过计算词在文本实例中出现的次数来计算。IDF或逆文档频率是词在整个语料库中的重要性。IDF使用以下公式计算：

IDF<sub>(word)</sub> = log(D/I<sub>(word)</sub>)

其中IDF<sub>(word)</sub>是词在文档中的重要性；D是语料库中的实例总数；I<sub>(word)</sub>是该特定词的文本实例数量。

简而言之，IDF是词在语料库中出现次数的倒数。我们计算倒数是因为我们的目标是赋予独特词更多的重要性，因为某些词，如助动词（即“be”、“do”和“have”）和冠词（即“a”、“an”和“the”）经常出现但不增加重要信息。另一方面，像药物、蛋白质或疾病名称这样的词出现较少，但信息量更大。因此，我们对词的频率取倒数。

文本实例中某个词的值是TF和IDF的乘积。此外，词的重要性和独特性将得以保留。

### 使用自然语言处理将摘要分类到不同类别

在本节中，我们将使用来自 (Hersh et al., 1994) 的样本数据。该数据集是标题和摘要的集合，被分为19个疾病类别。我们从中选择了四组——具体来说，是“细菌感染与真菌病”、“皮肤与结缔组织疾病”、“病毒性疾病”和“眼部疾病”。此任务的目标是构建一个分类器，能够将任何新的给定摘要归类到这四个类别中。该数据集以 Microsoft Excel 文件的形式提供，在本章的补充文件中命名为“NLP_data”。我们将使用词袋模型和 TF-IDF 对文本数据进行向量化，并使用逻辑回归构建分类器。最后，我们将展示相同数据的深度学习实现。

### 导入数据集

Pandas 库有一个名为“read_excel”的方法，用于读取 .xlsx 文件（表 15.2）。

**表 15.2**
文本数据示例

| | 摘要 | 标签 |
|---|---|---|
| 0 | 替马沙星对呼吸道病原体的活性... | 细菌感染与真菌病 |
| 1 | 假单胞菌引起的角膜溃疡... | 细菌感染与真菌病 |
| 2 | 抑制性T细胞的诱导和抑制... | 皮肤与结缔组织疾病 |
| 3 | 梅克尔腔黄瘤。病例报告。... | 皮肤与结缔组织疾病 |
| 4 | IL-1和TNF-α基因表达分析... | 皮肤与结缔组织疾病 |

```python
dataset = pd.read_excel('NLP_data.xlsx')
dataset.head()
```

输出：
在此示例中，我们有两列。第一列包含摘要，第二列包含标签。在这种情况下，标签是因变量。

```python
dataset['Label'].value_counts()
```

```
Bacterial_Infections_and_Mycoses    2198
Skin_and_Connective_Tissue_Diseases 1457
Virus_Diseases                       925
Eye_Diseases                         842
Name: Label, dtype: int64
```

对“Label”列使用“value counts”方法会生成每个类别的实例数量。

### 文本处理

对于文本处理，我们需要一个名为“nltk”或自然语言工具包的额外库。该库包含处理文本数据的各种方法。在本部分中，我们利用“nltk”库来移除停用词，如“the”、“I”、“we”等，这些词被视为噪声，因为它们在任何文本数据中出现频率很高，但对文本信息的贡献最小。“nltk”库可以使用“pip”或“conda”安装程序进行安装。

```python
import nltk
nltk.download('stopwords')
```

库安装完成后，我们将使用下载方法下载停用词列表。“nltk”还包含各种语料库作为示例数据集，用于练习自然语言处理任务。让我们查看“stopwords”的内容。

```python
from nltk.corpus import stopwords
stopwords.words('english')[0:15]
```

```
['i',
'me',
'my',
'myself',
'we',
'our',
'ours',
'ourselves',
'you',
"you're",
"you've",
"you'll",
"you'd",
'your',
'yours']
```

在输出中，我们看到了列表中的前15个停用词。接下来，我们将编写一个函数来从摘要文本中移除这些停用词。

```python
def text_processing(text):
    word_list = text.lower().split(" ")
    processed_words = []
    for word in word_list:
        if word not in stopwords.words('english'):
            processed_words.append(word)
    return " ".join(processed_words)
```

这是一个简单的函数，我们以文本作为输入，然后将文本分割成单词列表。这些单词会被检查是否存在于“stopword”语料库中。不在语料库中的单词会被保留并连接成文本。

```python
text = 'Hi we are discussing NLP in this chapter'
text_processing(text)
```

```
'hi discussing nlp chapter'
```

在输出中，我们可以观察到函数从原始文本中移除了“we”、“are”、“in”和“this”，现在要解析的新文本包含了更多有信息量的关键词。在下一步中，我们将把这个函数应用到数据集的“Abstract”列。

```python
X = dataset['Abstract'].apply(text_processing)
dataset['Abstract'] = X
```

由于摘要文本现在不包含停用词，我们将分离因变量和自变量。

```python
X = dataset['Abstract']
y = dataset['Label']
```

### 标签编码

```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
y = le.fit_transform(y)
y[:5]
```

```
array([0, 0, 2, 2, 2])
```

为了将我们的标签转换为每个类别的数值表示，我们使用了 sklearn 的“LabelEncoder”类。正如我们所看到的，输出中的前“五”个项目是类别的整数表示。

### 文本分词与词袋模型

在本节中，我们将实现文本向量化。我们将把句子转换为词袋模型。Sklearn 有一些用于文本数据的重要特征提取库。“CountVectorizer”类会将摘要转换为词袋模型，其中每一列代表一个单词，列条目代表这些单词在摘要中的出现次数。

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer()
X = cv.fit_transform(X).toarray()
X.shape
```

输出：
(5422, 25953)

转换“X”后，我们可以观察到数据矩阵的大小为 5,422 × 25,953，这意味着语料库的词汇表中有 25,953 个单词，我们有 5,422 个实例或文本。“25,953”是一个非常大的维度。让我们对其应用 PCA，将维度降低到“2”，并在二维空间中可视化文本实例。

```python
from sklearn.decomposition import PCA
sklearn_pca = PCA(n_components=2)
PCs = sklearn_pca.fit_transform(X)
PCA_x = pd.DataFrame(PCs, columns=['PC1', 'PC2'])
PCA_x = pd.concat([PCA_x, dataset['Label']], axis=1)
fig, axes = plt.subplots(figsize=(10, 8))
sns.set_style("whitegrid")
sns.scatterplot(x='PC1', y='PC2', data=PCA_x, hue='Label')
```

输出：
我们可以观察到病毒性疾病类别的摘要更加分散，并且从这个 PCA 图中无法获取足够的信息（图 15.1）。让我们将向量化后的数据输入逻辑回归算法，研究它在此数据上的表现。

![图 15.1 文本分词后的 PCA 图。](img/4e70e3dd368f8cba26a870b933696bfa_278_0.png)

**图 15.1** 文本分词后的 PCA 图。

### 将数据集划分为训练集和测试集

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X,
y,test_size=0.3,random_state=101)
```

### 构建模型

```python
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression(random_state = 0)
classifier.fit(X_train, y_train)
```

### 模型评估

```python
predictions = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix,classification_report
print(confusion_matrix(y_test,predictions))
print('\n')
print(classification_report(y_test,predictions))
```

```
[[597   7  25  14]
 [ 15 203  24   8]
 [ 26   2 406  10]
 [ 45   2  11 232]]
            precision    recall  f1-score   support

           0       0.87      0.93      0.90       643
           1       0.95      0.81      0.88       250
           2       0.87      0.91      0.89       444
           3       0.88      0.80      0.84       290

    accuracy                           0.88      1627
   macro avg       0.89      0.86      0.88      1627
weighted avg       0.89      0.88      0.88      1627
```

逻辑回归能够为各个类别优先处理特征，并获得了88%的准确率。

### TF-IDF 实现

在本节中，我们将使用 sklearn 的“TfidfTransformer”类实现 TF-IDF。它收集词频数据（即使用“CountVectorizer”对象转换后的数据），并对每个文本实例应用 TF-IDF。

```python
from sklearn.feature_extraction.text import TfidfTransformer
tfidf_transformer = TfidfTransformer()
X = tfidf_transformer.fit_transform(X)
print(X.shape)
X = X.toarray()
```

(5422, 25953)

我们可以从“cv.vocabulary_”字典中检索单词的IDF（即逆文档频率）。在这个字典中，单词是键，值代表IDF分数。

代码：
print(tfidf_transformer.idf_[cv.vocabulary_[‘lungs’]])

输出：
5.934842800711414

输出显示了单词“lungs”的IDF分数。同样，我们通过将TF-IDF特征转换为两个维度来绘制PCA图。

```
代码：
from sklearn.decomposition import PCA
sklearn_pca = PCA(n_components=2)
PCs = sklearn_pca.fit_transform(X)
PCA_x = pd.DataFrame(PCs,columns=[‘PC1’, ‘PC2’])
PCA_x = pd.concat([PCA_x,dataset[‘Label’]],axis=1)
fig, axes = plt.subplots(figsize=(10,8))
sns.set_style(“whitegrid”)
sns.scatterplot(x=‘PC1’,y=‘PC2’,data = PCA_x,hue=‘Label’)
```

图15.2展示了TF-IDF转换后的数据降维到两个维度后的PCA图。在这个图中，我们可以看到类内实例的相似性，以及类间的差异。接下来，我们将再次应用TF-IDF转换后的数据来训练逻辑回归。

### 将数据集划分为训练集和测试集

```
代码：
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y,test_size=0.2)
```

### 构建模型

```
代码：
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression(random_state = 0)
classifier.fit(X_train, y_train)
```

### 模型评估

```
代码：
predictions = classifier.predict(X_test)
from sklearn.metrics import confusion_matrix,classification_report
print(confusion_matrix(y_test,predictions))
print(‘\n’)
print(classification_report(y_test,predictions))
```

![](img/4e70e3dd368f8cba26a870b933696bfa_281_0.png)

图15.2 TF-IDF转换后的PCA图。

```
输出：
[[440   0   9   9]
 [ 20 115  19   1]
 [ 37   0 248   2]
 [ 46   0   8 131]]
           precision    recall  f1-score   support

           0       0.81      0.96      0.88       458
           1       1.00      0.74      0.85       155
           2       0.87      0.86      0.87       287
           3       0.92      0.71      0.80       185

    accuracy                           0.86      1085
   macro avg       0.90      0.82      0.85      1085
weighted avg       0.87      0.86      0.86      1085
```

这次，我们获得的准确率比前一个问题低了2%。这可能是因为我们在计算TF-IDF分数时，考虑了5,422个文本实例——这远少于特征或词汇表的数量（25,953）。随着语料库的增加，TF-IDF模型的性能将优于CountVectorizer转换。

### 自然语言处理中的人工神经网络

在本节中，我们将实现神经网络来解决分类问题。神经网络在自然语言处理中的应用也被称为深度自然语言处理。由于向量化文本具有大量特征，神经网络比其他算法更受青睐。

### 标签二值化

为了将人工神经网络的概念应用于自然语言处理，我们将标签转换为一对多格式。到目前为止，我们一直在处理人工神经网络中的二元分类，其中只有两个类别。在这个问题中，我们有四个类别，因此我们必须将标签转换为多类别分类情况（表15.3）。在一对多方法中，数据集中的类别标签数量必须与最后一层中的神经元数量相等。每个神经元的任务将被分配为仅预测一个类别。简单来说，对于每个神经元，只有其被分配的类别为正，其余类别均为“0”。因此，每个神经元执行二元分类，但组合起来，它们将共同预测不同的类别（表15.3）。

表15.3
标签二值化

| 标签 | 标签二值化 | | | |
| :--- | :---: | :---: | :---: | :---: |
| "Bacterial_Infections_and_Mycoses" | 1 | 0 | 0 | 0 |
| "Eye_Diseases" | 0 | 1 | 0 | 0 |
| "Skin_and_Connective_Tissue_Diseases" | 0 | 0 | 1 | 0 |
| "Virus_Diseases" | 0 | 0 | 0 | 1 |

```
代码：
Scikit-learn的“LabelBinarizer”将标签转换为二元类别。
y = dataset[‘Label’]
from sklearn.preprocessing import LabelBinarizer
lb = LabelBinarizer()
y = lb.fit_transform(y)
y.shape
```

输出：
(5422, 4)

“LabelBinarizer”对象的class_属性存储了所有原始类别的数组，以便我们将来在预测时可以检索它。

```
代码：
lb.classes_
```

输出：
array([‘Bacterial_Infections_and_Mycoses’, ‘Eye_Diseases’,
       ‘Skin_and_Connective_Tissue_Diseases’, ‘Virus_Diseases’],
      dtype=‘<U35’)

### 将数据集划分为训练集和测试集

让我们将TF-IDF转换后的特征和二值化标签划分为训练集和测试集。

```
代码：
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y,test_size=0.2,
random_state=101)
```

### 构建模型

我们将使用TensorFlow的Keras库构建人工神经网络模型，如前一章所述。

```
代码：
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Activation, Dropout
model = Sequential()
#
model.add(Dense(units=32,activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(units=16,activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(units=4, activation='softmax'))
#### 对于二元分类问题
model.compile(loss='categorical_crossentropy', optimizer='adam',metrics=["accuracy"])
```

该模型有三个层。第一层包含32个神经元，它们与第二层的16个神经元密集连接，最后一层有四个神经元，因为我们的任务是预测四个类别。最后一层的激活函数是“softmax”，我们应用了“adam”优化器。层与层之间存在0.5的Dropout。模型将使用EarlyStopping回调对象进行训练。

### 训练模型

```
代码：
from tensorflow.keras.callbacks import EarlyStopping
early_stop = EarlyStopping(monitor='val_loss', mode='min', verbose=1,
patience=1)
model.fit(x=X_train,
y=y_train,
epochs=400,
batch_size=128,
validation_data=(X_test, y_test), verbose=1,
callbacks=[early_stop]
)
```

输出：
Train on 4337 samples, validate on 1085 samples
Epoch 1/400
4337/4337 [==============================] - 7s 2ms/sample - loss: 1.0625 - accuracy: 0.5635 - val_loss: 0.5607 - val_accuracy: 0.8682
Epoch 2/400
4337/4337 [==============================] - 4s 962us/sample - loss: 0.4298 - accuracy: 0.8697 - val_loss: 0.3167 - val_accuracy: 0.8977
Epoch 3/400
4337/4337 [==============================] - 4s 968us/sample - loss: 0.1935 - accuracy: 0.9477 - val_loss: 0.3038 - val_accuracy: 0.9041
Epoch 4/400
4337/4337 [==============================] - 4s 932us/sample - loss: 0.1084 - accuracy: 0.9737 - val_loss: 0.3096 - val_accuracy: 0.9097
Epoch 00004: early stopping
<tensorflow.python.keras.callbacks.History at 0x244967948d0>

### 模型评估

这次，我们将在测试数据上评估模型。

```
代码：
predictions = model.predict(X_test)
predictions = lb.inverse_transform(predictions)
y_test = lb.inverse_transform(y_test)
from sklearn.metrics import confusion_matrix,classification_report
print(confusion_matrix(y_test,predictions))
print('\n')
print(classification_report(y_test,predictions))
```

```
输出：
[[415   4  11  11]
 [ 13 141  11   2]
 [ 14   2 263   4]
 [ 20   1   5 168]]
                  precision    recall  f1-score   support

Bacterial_Infections_and_Mycoses       0.90      0.94      0.92       441
              Eye_Diseases       0.95      0.84      0.90       167
Skin_and_Connective_Tissue_Diseases       0.91      0.93      0.92       283
              Virus_Diseases       0.91      0.87      0.89       194

            accuracy                           0.91      1085
           macro avg       0.92      0.90      0.90      1085
        weighted avg       0.91      0.91      0.91      1085
```

该模型在测试集上达到了91%的准确率，比上面两个模型中最好的一个高出35%。

### 新预测

为了进行预测，我们将使用一篇最近于2020年7月发表的摘要，该摘要描述了冠状病毒疾病的影响。(Bert et al., 2020)

```
代码：
text = 'Memory T cells induced by previous pathogens can shape susceptibility to, and the clinical severity of, subsequent infections. Little is known about the presence in humans of pre-existing memory T cells that have the potential
```

识别严重急性呼吸综合征2（SARS-CoV-2）。在此，我们研究了针对SARS-CoV-2结构区（核衣壳（N）蛋白）和非结构区（ORF1的NSP7和NSP13）的T细胞反应。

```python
text = text_processing(text)
text = tfidf_transformer.transform(cv.transform([text]))
text.toarray()
text.shape
```

**输出：**
(1, 25953)

首先，我们将使用TF-IDF转换器和CountVectorizer（之前已用于拟合和转换我们的数据集）来转换这段文本。其次，该数组将被传递给模型的“predict”方法。第三，可以使用“inverse_transform”方法从标签二值化对象中检索标签。

**代码：**

```python
text = text.toarray()
prediction = model.predict(text)
prediction = lb.inverse_transform(prediction)
print(prediction)
```

**输出：**
['Virus_Diseases']

我们可以观察到，即使模型是在1994年的语料库上训练的，它也正确预测了摘要的类别。我们还可以确定该摘要甚至不包含“病毒”这一术语。这展示了自然语言处理的应用以及深度学习的力量。

### 练习

- 1. 自然语言处理的应用是什么？
- 2. 什么是词袋文本向量化方法？
- 3. TF-IDF如何找到一个词在文本和语料库中的重要性？
- 4. 标签编码和标签二值化有什么区别？

### 参考文献

Bert, N. L., Tan, A. T., Kunasegaran, K., Tham, C. Y. L., Hafezi, M., Chia, A., Chng, M. H. Y., Tan, N., Linster, M., Chia, W. N., Chen, M. I.-C., Wang, L.-F., Ooi, E. E., Kalimuddin, S., Tambyah, P. A., Low, J. G.-H., & Tan, Y.-J. (2020). SARS-CoV-2-specific T-cell immunity in cases of COVID-19 and SARS, and uninfected controls. *Nature*, 584, 457–462. https://doi.org/10.1038/s41586-020-2550-z.

Hersh, W., Buckley, C., Leone, T. J., & Hickam, D. (1994). OHSUMED: An interactive retrieval evaluation and new large test collection for research. *Proceedings of the 17th Annual International ACM SIGIR Conference on Research and Development in Information Retrieval, SIGIR 1994*. https://doi.org/10.1007/978-1-4471-2099-5_20.

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 16
## K-均值聚类

### 引言

在机器学习部分直到本章，我们讨论了监督学习——其中实例的标签是已知的，我们的任务是使用特征和标签构建分类器。另一方面，在无监督学习中，算法没有被提供标签。它们通过确定数据集内的相似性，并将彼此更相似的对象放置在同一组（称为簇）中，来发现数据集内部的隐藏模式并形成簇。在本章中，我们将讨论一种流行的无监督学习算法——K-均值聚类。K-均值聚类遵循一个简单的迭代规则来对未标记的数据集进行分类，或者更具体地说，是形成簇。聚类在生物学中有广泛的应用，例如研究表达数据、药物重定位以及对生物体或蛋白质进行分类。

在K-均值聚类中，第一步是定义k的值，因为算法会将数据聚类到那么多类别中。选择k的值需要领域知识，尽管也有确定k值的方法，如第10章所讨论的。我们将研究这些用于聚类——或无监督学习——的方法，我们也会在算法的实现部分进行讨论。

在确定了k的值之后，这些值被随机放置在数据集空间内，称为质心。更靠近这些随机放置的质心的数据点被分配到一个簇中，使得数据点与簇的质心（即属于该簇的所有数据点的算术平均值）之间的平方距离之和最小。

在将点分配到k个簇之后，第三步是将质心向簇的中心移动，如图16.1所示。簇的中心是属于该簇的每个数据点的平均值。在将质心移动到簇的平均值之后，然后将更近的数据点分配到k个簇中，并且上述步骤继续重复，直到质心停止移动或移动变得微不足道。

总之，我们获得了定义良好的k个簇，并观察到相似的数据点被分配到簇中，以发现隐藏结构并从数据集中得出有意义的见解。

簇的中心是通过计算数据点的坐标或特征的平均值来找到的。例如在图16.2中所示。

### 使用Sklearn实现K-均值聚类

K-均值是一种无监督算法，因此提供给K-均值的数据集将没有标签。在第一次分析中，我们将生成一个具有两个特征和五个类别的虚拟数据集。接下来，我们将在没有类别信息的情况下将数据传递给K-均值算法，然后我们将生成的簇与虚拟数据集的原始簇进行比较。

为了生成聚类数据，sklearn有一个名为“datasets”的库。这个库有一个名为“make_blobs”的方法。它可以创建具有用户定义的特征数和簇数的随机数据集。

```python
from sklearn.datasets import make_blobs
#### 创建数据
```

图16.1 K-均值聚类的步骤。

| 质心 | 最近的数据点 | 新质心 |
| :--- | :--- | :--- |
| (3,4) | (2,3) (4,3) | ((2+4+3+1)/4, (3+3+2+4)/4) |
| | (3,2) (1,4) | (2.5,3) |

图16.2 计算簇的中心。

```python
data = make_blobs(n_samples=200, n_features=2,
                  centers=5, cluster_std=1, random_state=150)
plt.scatter(data[0][:, 0], data[0][:, 1], c=data[1], cmap='rainbow')
plt.xlabel('X1')
plt.ylabel('X2')
```

**输出：**
“make_blobs”函数接收诸如n_samples、n_features、centers和cluster_std等参数——其中“n_samples”是实例的数量；“n_features”是特征的数量；“centers”是簇的数量；“cluster_std”用于确定簇内的标准差。在示例中，我们选择了两个特征，以便我们可以可视化簇。在图16.3中，我们注意到五个簇被涂上了不同的颜色。

图16.3 随机生成的簇。

### 选择簇的数量

在选择最佳的$k$值时，我们将使用不同的$k$值训练$k$-均值聚类算法，同时观察簇内平方和（WCSS）。计算点到其质心的距离并平方。接下来，将所有平方距离求和以计算误差。

随着$K$值的增加，误差减小。从WCSS与$k$值的图中，我们可以找到最佳的$k$值。

```python
from sklearn.cluster import KMeans
wcss = []
for i in range(1, 11):
    kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 150)
    kmeans.fit(data[0])
    wcss.append(kmeans.inertia_)
plt.plot(range(1, 11), wcss,color='k')
plt.title('The Elbow Method')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()
```

输出：
从下面的肘部图（图16.4）可以看出，在达到五个簇之后，误差的斜率几乎保持不变。因此，我们将使用$k$值为五来训练模型，并相应地分析结果。

```python
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=5,init = 'k-means++')
kmeans.fit(data[0])
```

```python
f, (ax1, ax2) = plt.subplots(1, 2, sharey=True,figsize=(10,6))
ax1.set_title('K Means')
ax1.scatter(data[0][:,0],data[0][:,1],c=kmeans.labels_,cmap='rainbow')
```

### 基于共表达的基因K-Means聚类

无监督聚类在基因表达分析中有多种应用。在特定条件下共表达的基因被认为存在某种关联。在此，我们将使用在第7章分析微阵列数据时确定的差异表达基因。

```python
dataset = pd.read_csv('DEGs.csv')
dataset.head()
```

该差异表达基因数据集包含一列GenBank登录号，其余八列分别表示四个对照样本和四个处理样本的表达值（表16.1）。

```python
dataset.describe()
```

共有132个基因，将根据其在特定条件（即对照-处理）下的表达情况进行聚类（表16.2）。

```python
dataset.isna().sum()
```

```
GB_ACC        0
Control_1     0
Control_2     0
Control_3     0
Control_4     0
Treated_1     0
Treated_2     0
Treated_3     0
Treated_4     0
dtype: int64
```

数据集不包含空值。接下来，我们将分离处理样本的表达值。每个基因在处理条件下有四个表达值，因此每个基因有四个特征（表16.3）。

**代码：**
```python
new_data=dataset.iloc[:,5:]
new_data.head()
```

**输出：**
使用肘部法则，我们将确定$k$的最佳值。

```python
from sklearn.cluster import KMeans
wcss = []
for i in range(1, 20):
    kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 150)
    kmeans.fit(new_data)
    wcss.append(kmeans.inertia_)
plt.plot(range(1, 20), wcss,color='k')
plt.title('The Elbow Method')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS')
plt.show()
```

根据肘部法则，最佳聚类数可能为8（图16.6）。

**代码：**
```python
kmeans.labels_
```

**输出：**
```
array([7, 7, 7, 1, 2, 1, 5, 1, 5, 2, 0, 7, 7, 1, 1, 7, 1, 1, 1, 7, 1, 0,
       7, 5, 5, 1, 1, 7, 7, 1, 1, 4, 1, 7, 2, 2, 7, 7, 7, 5, 1, 5, 2, 2,
       2, 1, 1, 2, 7, 5, 2, 7, 1, 1, 1, 1, 7, 2, 1, 7, 7, 1, 5, 1, 7, 2,
       2, 4, 5, 6, 1, 4, 4, 0, 0, 6, 6, 4, 3, 7, 3, 4, 0, 1, 2, 0, 3, 7,
       2, 2, 3, 0, 1, 2, 6, 6, 3, 7, 0, 2, 1, 2, 1, 3, 7, 7, 0, 4, 1, 4,
       7, 0, 2, 6, 3, 7, 7, 2, 2, 0, 0, 0, 1, 4, 0, 2, 4, 6, 4, 6, 6, 6])
```

下一步，我们将上一步得到的聚类编号分配给GenBank登录号。

**代码：**
```python
cluster_genes =
pd.concat([dataset.iloc[:,0],pd.DataFrame(kmeans.labels_)],axis=1)
cluster_genes.columns= ['GB_ACC', 'Groups']
cluster_genes.head()
```

**输出：**
之后，使用Pandas数据框的“groupby函数”将基因分组到各自的聚类中，该函数根据用户希望聚类数据的列名进行操作（表16.4）。

**代码：**
```python
cluster = cluster_genes.groupby('Groups')
cluster.describe()
```

在表16.5中，我们可以观察到聚类1包含的基因数量最多（即31个）。下面的代码可用于检索特定组中的基因。例如，我们检索聚类3的所有基因：

**代码：**
```python
cluster = {k: v for k, v in cluster_genes.groupby('Groups')}
cluster[3]
```

**输出：**

结合文献、这些基因的通路分析以及基因富集分析，有助于发现这些基因的实际关联并得出有意义的生物学见解（表16.6）。

#### 表16.1

差异表达基因数据的数据框头部

| GB_ACC | Control_1 | Control_2 | Control_3 | Control_4 | Treated_1 | Treated_2 | Treated_3 | Treated_4 |
|---|---|---|---|---|---|---|---|---|
| NM_080863 | 8.163398 | 7.315602 | 7.305606 | 8.657140 | 9.642052 | 8.896332 | 9.869440 | 8.719047 |
| BU682208 | 7.779391 | 7.172927 | 3.944858 | 6.507795 | 7.837943 | 8.327777 | 8.751544 | 7.235536 |
| BC012528 | 8.587215 | 7.062856 | 6.277985 | 4.336283 | 8.104861 | 8.756223 | 9.707532 | 7.955940 |
| BC036407 | 8.820179 | 9.316734 | 9.170426 | 7.210428 | 9.704077 | 10.421329 | 11.122569 | 9.643676 |
| BC029869 | 7.830990 | 4.209453 | 6.137504 | 4.078951 | 7.001127 | 7.326429 | 8.431289 | 7.835419 |

我们可以使用“KMeans”对象的“cluster_centers_”属性来检索聚类中心。

```python
kmeans.cluster_centers_
```

```
array([[ 3.89242402, 0.72606842 ],
       [-8.53502186, 5.98022091 ],
       [ 7.51724497, 4.61232782 ],
       [ 8.1037214, -5.1507853 ],
       [ 9.01735573, 8.23432609]])
```

#### 表16.2

应用于差异表达基因数据的描述性统计方法输出

| | Count | Mean | Std | Min | 25% | 50% | 75% | Max |
|---|---|---|---|---|---|---|---|---|
| **Control_1** | 132.0 | 9.070583 | 1.278072 | 6.685099 | 8.120952 | 8.827167 | 9.985888 | 12.353533 |
| **Control_2** | 132.0 | 8.508938 | 1.767599 | 3.277985 | 7.395747 | 8.312169 | 9.699045 | 12.883617 |
| **Control_3** | 132.0 | 8.248652 | 2.001190 | 1.722466 | 7.269044 | 8.144647 | 9.618288 | 12.502359 |
| **Control_4** | 132.0 | 8.055377 | 2.197749 | 2.485427 | 6.651550 | 8.276980 | 9.548193 | 12.716798 |
| **Treated_1** | 132.0 | 8.402029 | 2.200985 | 1.887525 | 7.097323 | 8.735816 | 9.843254 | 12.905443 |
| **Treated_2** | 132.0 | 8.117435 | 2.345779 | 2.201634 | 6.638132 | 8.513519 | 9.802632 | 13.301425 |
| **Treated_3** | 132.0 | 8.295692 | 2.321438 | 2.201634 | 6.978917 | 8.680008 | 9.870595 | 13.024049 |
| **Treated_4** | 132.0 | 8.542134 | 2.100473 | 2.104337 | 7.448343 | 8.907190 | 9.726872 | 12.892391 |

#### 表16.3

四个处理样本的表达值

| | Treated_1 | Treated_2 | Treated_3 | Treated_4 |
|---|---|---|---|---|
| **0** | 9.642052 | 8.896332 | 9.869440 | 8.719047 |
| **1** | 7.837943 | 8.327777 | 8.751544 | 7.235536 |
| **2** | 8.104861 | 8.756223 | 9.707532 | 7.955940 |
| **3** | 9.704077 | 10.421329 | 11.122569 | 9.643676 |
| **4** | 7.001127 | 7.326429 | 8.431289 | 7.835419 |

#### 表16.4

带有聚类编号的GenBank登录号

| | GB_ACC | Groups |
|---|---|---|
| 0 | NM_080863 | 7 |
| 2 | BC012528 | 7 |
| 4 | BC029869 | 2 |

#### 表16.5

每个聚类或组中的基因计数

| Groups | GB_ACC Count | Unique | Top | Freq. |
|---|---|---|---|---|
| 0 | 14 | 14 | AI192838 | 1 |
| 1 | 31 | 31 | T16257 | 1 |
| 2 | 22 | 22 | NM_016831 | 1 |
| 3 | 7 | 7 | BF732767 | 1 |
| 4 | 11 | 11 | AF397394 | 1 |
| 5 | 9 | 9 | AI580142 | 1 |
| 6 | 10 | 10 | H79994 | 1 |
| 7 | 28 | 28 | W03928 | 1 |

#### 表16.6

分配给聚类3的基因

| | GB_ACC | Groups |
|---|---|---|
| 78 | BC028378 | 3 |
| 80 | BC035640 | 3 |
| 86 | NM_006486 | 3 |
| 90 | BC005248 | 3 |
| 96 | NM_002301 | 3 |
| 103 | NM_016619 | 3 |
| 114 | BF732767 | 3 |

### 练习

1. 解释$k$-means聚类背后的算法。
2. 如何为无标签数据的$k$-means聚类选择聚类数？
3. 生成八个聚类的虚拟数据，并对其应用$k$-means聚类。接下来，将原始聚类与$k$-means预测的聚类进行比较。
4. 使用第7章的实践基因表达数据，尝试均值聚类以找到SARS感染的共表达基因。
5. 对各个聚类进行基因富集分析，以发现它们之间的生物学关联。

## 索引

与年龄相关的疾病 251
人工神经网络 227
平均池化 243

反向传播：神经网络 230
词袋模型 261
基线准确率 185
二元交叉熵 234
生物标志物 153
Biopython 45
Biopython Seq 类：Bio.Seq 46；转录() 47；转录DNA 47
Biopython Seq 类 45；字母表 46；翻译 46
使用Biopython进行BLAST 57；BLAST 57；NCBIWWW 58；qblast() 58
乳腺癌预测 193
程序的基本构建模块：条件执行 5；输入 5；输出 5；重复执行 5；重用 5；串行执行 5

分类变量 112
集中趋势 111
数据挑战 167；训练数据不足 167；特征不当 168；训练数据不具代表性 168；训练数据过拟合与欠拟合 168；数据质量 168
类与对象 37；实例方法 39；“self”参数 38
classification_report 188
ClinVar 153
相关系数 115
条件语句 26；布尔值 26；If和Else语句 27；逻辑运算符 27
系统发育树的构建 62；DistanceCalculator 63；Phylo 63；Phylo.TreeConstruction 64
卷积 242
卷积神经网络 241
语料库 265
CountVectorizer 265
协方差矩阵 128
交叉验证 216
CSV库：csv.write() 43
维度灾难 123

数据缩放 189, 201
数据转换 124
数据可视化 91
DataFrame 80

数据类型 7；布尔型 7；浮点型 7；整型 7；字符串型 7
决策树 209；决策节点 209；叶节点 209；根节点 209；树剪枝 210
密集层 233
肝脏疾病诊断 203
Python中的字典 22
离散值 111
丢弃层 235

早停法 235
集成方法 167
训练轮次 236
Python中的错误：逻辑错误 5；语义错误 6；语法错误 5
估计器模块 169
欧几里得距离 197
模型评估 162；准确率 162；混淆矩阵 162；交叉验证 165；F1分数 164；精确率 164；召回率 164；ROC曲线 165

Python中的文件处理 40；指定文件模式 40
函数 33；参数 34；“def”关键字 33；返回值 35；参数类型 34

基因富集分析 152；enrichr 153；gseapy 152
基因表达分析 137；聚类热图 151；DNA芯片 137；特征提取 138；对数转换 139；Log2倍数变化 147；微阵列 137；标准化 141；p值 146；质量控制 138；分位数标准化 142；t检验 146
基因表达微阵列 88
使用NumPy生成数据 78
遗传变异 153
网格搜索 222
GridSearchCV 222

处理CSV文件 42；CSV库 42
处理PDB文件 64；Bio.PDB 65；mmCif2格式 69；“.pdb”格式 64；蛋白质数据库 64；retrive_pdb_file 66
心脏病虚拟数据集 212
高维数据 123

If和Else语句：嵌套if 29
导入模块 36；随机数 36
安装Anaconda发行版：Anaconda发行版 3；IDE 3；IPython 3；Jupyter Notebook 3
安装Biopython 45
安装Python：Python Shell 2

Kaggle 153
Keras 232
关键字参数：默认参数 35
Python中的关键字 11
k-means聚类 275；k个簇 275；簇内平方和 277
k近邻 197；k值 197
标签二值化 270
线性回归 169
列表 16；访问列表中的值 17；列表与元组的区别 21；列表方法 19；嵌套列表 18；列表排序 20
逻辑回归 184
Python中的循环 29；中断循环 32；For循环 31；Python中的range 32；While循环 30
损失函数 234
机器学习 161
matplotlib 91；axes.legend() 99；箱线图 104；fig对象 93；fig.add_axes() 94；函数式方法 92；直方图 102；图例 98；线条样式参数 101；"%matplotlib inline 91；面向对象方法 93；绘图外观 99；plot() 95；plt.figure() 94；plt.show() 92；分辨率 97；保存图形 97；散点图 102；subplot() 93
矩阵运算 74；矩阵比较 77；点积 75；单位矩阵 76；矩阵的逆 76；np.linalg 76
最大池化 243
平均绝对误差 175
列表方法：append() 19；count() 19；index() 19；len() 19；pop() 19；remove() 19
缺失值填充 204
多序列比对 59；Clustal Omega 60
多元线性回归 169
自然语言处理 261
神经网络：激活函数 228；代价函数 229；前向传播 229；梯度下降 229；损失函数 229；权重 229
神经网络架构 227
NumPy：np.array() 72
NumPy数组与列表 71
独热编码 262
运算符 9
模型优化 165；网格搜索 167；随机搜索 167
运算顺序 9
过拟合 235
成对序列比对 53；Align.PairwiseAligner() 54；Bio.Align 53；点阵图 53；动态规划 53；全局比对 53；局部比对 53；替换矩阵 56
Pandas 80；连接与合并表格 87；DataFrame中的条件筛选 84；df.apply() 85；df.head() 80；df.info() 81；df.tail() 80；pd.concat() 87；选择行与列 81；写入CSV文件 85

解析序列文件 47；FASTA格式文件 48；SeqIO 47；SeqRecord 47
PCA：降维 124；特征向量与特征值 128；投影矩阵 133；特征标准化 127；变换矩阵 125
PhenGen 153
Plotly 118；地理绘图 120；直方图 119
预测 192
心脏病预测 184
主成分分析 123
Python内置函数与模块 36
随机森林 211
强化学习 162
变量命名规则 10
Scikit-Learn 168
Seaborn 104；条形图 111；箱线图 113；聚类热图 116；分布图 105；热力图 114；联合图 106；核密度估计图 106；配对图 108；回归线 107；回归图 117；sns.distplot() 105；小提琴图 114
半监督学习 162
Sigmoid函数 183
SNP分析：PharmGKB 154；# rsid 154
指定文件模式：打开处理器 41
电子表格 71
StandardScaler 201
停用词 264
字符串 11；字符串中的命令 15；转义序列字符 12；字符串连接 14；字符串索引 13
监督学习 161；分类 161；回归 161
支持向量机 219；支持向量 219；超平面 219；核函数 220；核技巧 219；径向基函数 220；软间隔 219
TensorFlow 231
文本处理 264
文本分词 265
TF-IDF 262
TfidfTransformer 267
二维矩阵 73
参数类型：关键字参数 34；位置参数 34
无监督学习 162；异常检测 162；聚类 162
变量 9
方差即信息 123
变异检测 153
文本向量化 261
为何学习Python：CPU 1；Python 2
机器学习工作流程 171
写入文件 51；SeqIO.write() 51