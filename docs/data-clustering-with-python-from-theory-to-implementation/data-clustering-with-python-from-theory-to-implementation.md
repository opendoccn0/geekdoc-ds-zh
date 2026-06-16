

# PYTHON 系列

# 使用 Python 进行数据聚类

从理论到实现

![](img/ab21f79495ffaae41f225e932548e301_0_0.png)

甘国军

Chapman & Hall 图书

CRC Press Taylor & Francis Group

# 使用 Python 进行数据聚类

数据聚类是一个具有广泛应用的多学科领域，自20世纪50年代诞生以来，其受欢迎程度与日俱增。在过去的六十年里，来自不同领域的研究人员提出了众多聚类算法。2011年，我撰写了一本关于使用面向对象编程在C++中实现聚类算法的书。虽然C++效率很高，但其陡峭的学习曲线使其不太适合快速原型开发。自那时起，Python的受欢迎程度激增，自2022年以来已成为使用最广泛的编程语言。其简洁性和丰富的科学库使其成为实现聚类算法的绝佳选择。

特点：

-   Python编程基础介绍
-   数据聚类关键概念概述
-   使用Python实现流行的聚类算法
-   将聚类算法应用于数据集的实用示例
-   可在GitHub上获取相关Python代码

本书通过使用Python实现聚类算法，扩展了我之前的工作。与C++中的面向对象方法不同，本书采用过程式编程风格，因为Python允许简洁地实现许多聚类算法。本书分为两部分：第一部分介绍Python以及NumPy、Pandas和Matplotlib等关键库；第二部分涵盖聚类算法，包括层次方法和划分方法。每章都包含理论解释、Python实现和实用示例，并在适用时与scikit-learn进行比较。

本书适合任何对聚类算法感兴趣的人，无需Python经验。完整源代码可在以下地址获取：[https://github.com/ganml/dcpython](https://github.com/ganml/dcpython)。

**甘国军**是康涅狄格大学数学系的副教授，自2014年8月起在此任职。此前，他在加拿大多伦多的一家大型人寿保险公司工作了六年，在加拿大奥克维尔的一家对冲基金工作了一年。他于2001年在中国长春的吉林大学获得学士学位，并于2003年和2007年分别在加拿大多伦多的约克大学获得硕士和博士学位。

# Chapman & Hall/CRC
Python 系列

## 关于本系列

Python已被评为最受欢迎的编程语言，并在教育和工业界得到广泛应用。本系列丛书将为学生和专业人士提供广泛的Python书籍。系列中的书籍将帮助用户在入门和高级水平上学习该语言，并探索其在数据科学、人工智能和机器学习中的众多应用。系列书籍还可以用Jupyter笔记本进行补充。

**Python在科学计算与人工智能中的应用**
*Stephen Lynch*

**学习专业Python 第一卷：基础**
*Usharani Bhimavarapu and Jude D. Hemanth*

**学习专业Python 第二卷：高级**
*Usharani Bhimavarapu and Jude D. Hemanth*

**从开源项目中学习高级Python**
*Rongpeng Li*

**Python数据科学基础**
*John Mark Shea*

**Python数据挖掘：理论、应用与案例研究**
*Di Wu*

**Python简明入门**
*Stephen Lynch*

**Python入门：在优化、图像与视频处理及机器学习中的应用**
*David Baez-Lopez and David Alfredo Báez Villegas*

**使用Python进行整洁金融**
*Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss*

**Python定量社会科学入门**
*Weiqi Zhang and Dmitry Zinoviev*

**Python数学编程**
*Julien Guillod*

**使用Python进行地理计算**
*Michael Dorman, Anita Graser, Jakub Nowosad and Robin Lovelace*

**面向绝对初学者的Python速成：包含实践实验室、真实案例和生成式AI辅助**
*Di Wu*

**使用Python进行数据聚类：从理论到实现**
*Guojun Gan*

有关本系列的更多信息，请访问：[https://www.routledge.com/Chapman-HallCRC-The-Python-Series/book-series/PYTH](https://www.routledge.com/Chapman-HallCRC-The-Python-Series/book-series/PYTH)

# 使用 Python 进行数据聚类

从理论到实现

甘国军

![](img/ab21f79495ffaae41f225e932548e301_3_0.png)

CRC Press
Taylor & Francis Group
Boca Raton London New York

CRC Press是
Taylor & Francis Group的印记，一家informa企业
CHAPMAN & HALL 图书

第一版于2026年由CRC Press出版
地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及CRC Press
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press是Taylor & Francis Group, LLC的印记*

© 2026 甘国军

我们已尽合理努力出版可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以这种形式出版的许可，我们向版权所有者致歉。如果任何版权材料未被确认，请写信告知我们，以便我们在未来的任何重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式通过任何电子、机械或其他方式（无论是现在已知的或今后发明的，包括影印、缩微胶片和录音）进行重印、复制、传播或利用，也不得用于任何信息存储或检索系统，除非获得出版商的书面许可。

要获得影印或以电子方式使用本作品材料的许可，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923, 978-750-8400。对于CCC上不可用的作品，请联系[mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)。

*商标声明：* 产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-97156-8 (精装)
ISBN: 978-1-032-97187-2 (平装)
ISBN: 978-1-003-59264-8 (电子书)

DOI: [10.1201/9781003592648](https://doi.org/10.1201/9781003592648)

使用CMR10字体排版
由KnowledgeWorks Global Ltd.制作。

*出版商注：* 本书由作者提供的照排稿整理而成。

谨以此书献给吴建宏博士，感谢您的指导和支持。

![](img/ab21f79495ffaae41f225e932548e301_6_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 目录

前言

# I Python 编程预备知识

# 1 Python 编程入门

- 1.1 安装
- 1.2 变量和数据类型
- 1.3 数据结构
- 1.4 运算符
- 1.5 控制语句和循环
- 1.6 函数
- 1.7 文件 IO
- 1.8 错误处理
- 1.9 面向对象编程
- 1.10 代码优化
- 1.11 总结

## 2 NumPy 库

- 2.1 数组
- 2.2 数组索引和切片
- 2.3 视图和副本
- 2.4 数组操作
- 2.5 函数
- 2.6 矩阵
- 2.7 文件 IO
- 2.8 代码优化
- 2.9 总结

# 3 Pandas 库

- 3.1 Pandas 序列
- 3.2 Pandas 数据框
- 3.3 视图和副本
- 3.4 数据操作
- 3.5 文件 IO
- 3.6 总结

## 4 Matplotlib 库

- 4.1 概述
- 4.2 基本绘图
- 4.3 子图
- 4.4 高级功能
- 4.5 总结

# 目录

6.2.4 加权组平均算法

# 目录

- 13.3 示例

# 前言

数据聚类作为一个具有广泛应用的多学科领域，自20世纪50年代诞生以来日益普及。在过去的六十年里，来自不同领域的研究人员提出了众多聚类算法。2011年，我撰写了一本关于使用面向对象设计和编程技术在C++中实现聚类算法的著作[94]。虽然C++提供了高效性和速度，但其学习曲线陡峭，使其不太适合用于聚类算法的原型设计。

自该书出版以来，十四年过去了，机器学习和数据挖掘领域发生了许多变化。值得注意的是，Python的受欢迎程度激增。根据TIOBE指数1，自2022年以来，Python一直是使用最广泛的编程语言。其清晰的语法和丰富的库生态系统使得高效实现聚类算法比以往任何时候都更加容易。

本书通过使用Python实现聚类算法，扩展了我C++著作中的概念。虽然有些章节内容重叠，但实现方式有显著不同。C++著作采用了面向对象框架以最大化代码重用。相比之下，本书采用了过程式编程方法，因为许多聚类算法在Python中只需几行代码即可实现。

本书分为两部分。第一部分介绍了Python以及科学计算和数据科学中常用的关键库，包括NumPy、Pandas和Matplotlib。第二部分重点介绍流行聚类算法的实现，涵盖了层次方法和划分方法。

关于聚类算法的每一章都遵循结构化的格式。我首先进行理论概述，然后是Python实现，最后使用合成数据和真实数据进行演示。对于某些算法，我还将我们的实现与scikit-learn包中的实现进行了比较。

本书适合任何有兴趣学习数据聚类并在Python中实现聚类算法的人。不需要Python的先验知识。已经熟悉Python的读者可以跳过第一部分，直接进入第二部分。大部分Python代码都包含在本书中，完整的源文件集可在以下地址获取：

https://github.com/ganml/dcpython

1https://www.tiobe.com/tiobe-index/。访问于2025年2月1日。

实践是学习的最佳方式之一。我鼓励读者尝试代码和示例，修改实现，并探索新的聚类算法。与scikit-learn等知名Python库中的实现不同，本书中的代码旨在清晰和简单，假设用户将提供有效的输入，而无需进行大量的错误处理。

最后，我要感谢康涅狄格大学数学系Makuch教职员工基金提供的支持。

康涅狄格州斯托尔斯
甘国军

# 第一部分

# Python编程基础

![](img/ab21f79495ffaae41f225e932548e301_14_0.png)

# Taylor & Francis

Taylor & Francis集团

http://taylorandfrancis.com

# Python编程入门

Python是当今使用最广泛的编程语言之一。在本章中，我们将对Python编程语言进行简明介绍，涵盖初学者必备的主题。具体来说，我们将讨论如何设置Python环境，探索Python编程的基础知识，并介绍一些数据科学中常用的一些常见包。

## 1.1 安装

在计算机上安装Python的一种直接方法是使用Anaconda发行版的个人版，可从[https://www.anaconda.com](https://www.anaconda.com)获取。此版本是开源的，兼容Windows、macOS和Linux。Anaconda提供两个版本：完整的Anaconda发行版和Miniconda。完整发行版包含超过300个预装的数据科学和机器学习包，但需要更多的磁盘空间。相比之下，Miniconda是一个轻量级安装程序，仅包含conda、Python和一些基本包。

在本书中，我们将使用Miniconda发行版，因为我们不需要完整Anaconda发行版中包含的所有包。最新的Miniconda安装程序可以从[https://docs.anaconda.com/miniconda/](https://docs.anaconda.com/miniconda/)下载。在撰写本书时，Miniconda的最新版本是Conda 24.7.1，于2024年8月22日发布，适用于Python 3.12.4。

安装Miniconda后，我们可以打开Anaconda Prompt。例如，在Windows计算机上，在Anaconda Prompt中输入`dir`会得到以下输出：

```
1 (base) C:\Users\gjgan>dir
2 Directory of C:\Users\gjgan
3 
4 09/08/2024  10:14 AM    <DIR>          .
5 07/10/2024  02:43 PM    <DIR>          ..
6 07/17/2024  09:53 PM    <DIR>          .cache
7 09/08/2024  10:14 AM    <DIR>          .conda
8 07/10/2024  08:09 PM    <DIR>          .eclipse
9 07/18/2024  08:53 AM                54 .gitconfig
10 07/10/2024  03:02 PM    <DIR>          .m2
11 07/10/2024  06:36 PM    <DIR>          .ms-ad
12 07/11/2024  02:21 PM    <DIR>          .openjfx
13 09/06/2024  07:32 AM    <DIR>          .p2
14 07/10/2024  02:42 PM    <DIR>          .ssh
15 07/14/2024  04:04 PM    <DIR>          Canon
16 07/10/2024  02:15 PM    <DIR>          Contacts
17 07/10/2024  04:14 PM    <DIR>          Documents
18 09/08/2024  12:52 PM    <DIR>          Downloads
19 07/10/2024  02:44 PM    <DIR>          eclipse
20 07/10/2024  02:15 PM    <DIR>          Favorites
21 07/10/2024  02:15 PM    <DIR>          Links
22 09/08/2024  10:14 AM    <DIR>          miniconda3
23 07/10/2024  02:15 PM    <DIR>          Music
24 09/05/2024  11:25 PM    <DIR>          OneDrive
25 07/10/2024  02:15 PM    <DIR>          Saved Games
26 07/10/2024  03:21 PM    <DIR>          Searches
27 07/11/2024  10:09 PM    <DIR>          Videos
28 1 File(s)             54 bytes
29 23 Dir(s)  922,031,411,200 bytes free
30
31 (base) C:\Users\gjgan>
```

从上述输出中，我们看到了miniconda3目录，这是Miniconda的安装位置。

安装Miniconda后，我们可以创建一个conda环境，这是一个自包含的、隔离的空间，可以在其中安装特定版本的Python包。使用conda环境非常有益，因为它有助于避免Python包之间的冲突。要创建conda环境，我们可以在YAML（另一种标记语言）文件中定义所需的Python包，然后使用Conda Prompt来构建环境。

```
1 name: dc
2 channels:
3   - conda-forge
4   - pytorch
5 dependencies:
6   - cython
7   - python
8   - pytorch
9   - numpy
10   - pandas
11   - matplotlib
12   - scikit-learn
13   - ucimlrepo
14   - spyder
```

清单1.1：用于创建conda环境的YAML文件dc.yml的内容。

安装

5

清单1.1展示了一个可用于创建conda环境的YAML文件的内容。假设YAML文件已保存到documents目录。要创建conda环境，我们在Conda Prompt中执行以下命令：

```
conda env create -f documents\dc.yml
```

该命令可能需要几分钟才能完成。一旦命令执行完毕，Conda Prompt中将出现以下输出：

```
Channels:
 - conda-forge
 - pytorch
 - defaults
Platform: win-64
Collecting package metadata (repodata.json): done
Solving environment: done

Downloading and Extracting Packages:

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate dc
#
# To deactivate an active environment, use
#
#     $ conda deactivate
```

使用YAML文件创建的conda环境包含几个常见的Python包：NumPy、Pandas、Matplotlib、scikit-learn和ucimlrepo。此外，该环境还附带了Spyder，一个Python代码编辑器。Spyder是一个用于Python的开源集成开发环境（IDE），支持高级编辑、交互式测试和调试。图1.1显示了程序启动时Spyder界面的截图。要检查已安装包的版本，请在Conda Prompt中执行以下命令：

```
conda list -c "^(numpy|pandas|matplotlib|scikit|ucimlrepo|spyder)"
```

在Conda Prompt中执行该命令后，显示了以下信息：

```
conda-forge/win-64::matplotlib-3.10.0-py312h2e8e312_0
conda-forge/win-64::matplotlib-base-3.10.0-py312h90004f6_0
conda-forge/noarch::matplotlib-inline-0.1.7-pyhd8ed1ab_1
conda-forge/win-64::numpy-2.2.1-py312hf10105a_0
```

## 1.2 变量与数据类型

在编程中，变量是一个命名的存储位置，用于保存一个值或数据。变量使我们能够引用和操作存储的值或数据。与 Java 或 C++ 等语言不同，Python 不需要显式声明变量。相反，只需为变量赋值即可创建它：

```python
pi = 3.1415926
print(pi)
```

在上面的代码中，我们创建了一个名为 `pi` 的变量，并为其赋值 3.1415926。然后，我们使用 Python 的 `print` 函数来显示存储在变量 `pi` 中的值。当代码执行时，将显示输出 3.1415926。

Python 支持在一行中进行多重赋值。例如，我们可以同时为两个变量赋值，如下所示：

```python
x, y = 1, 2
```

上面的代码行将值 1 赋给变量 `x`，将值 2 赋给变量 `y`。多重赋值也可用于交换变量的值。例如，在下面的代码中，我们首先为三个变量 `x`、`y` 和 `z` 赋值，然后交换它们的值：

```python
x, y, z = 1, 2, 3
print(x)
print(y)
print(z)
x, y, z = y, z, x
print(x)
print(y)
print(z)
```

当在 Spyder 中执行上述代码块时，将显示以下输出：

```
1
2
3
2
3
1
```

在 Python 中，变量名必须遵守以下规则：

- 有效字符包括小写字母、大写字母、数字和下划线 (_)。
- 变量名必须以字母或下划线开头，不能以数字开头。
- 变量名不能是 Python 关键字（保留字）。

要查看 Python 关键字列表，我们可以运行以下代码：

```python
import keyword
print(keyword.kwlist)
```

运行上述代码后，将显示以下输出：

```
['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

当前版本的 Python 包含 35 个关键字，这些关键字不能用作变量名。此外，Python 中的变量名区分大小写。例如，`pi` 和 `Pi` 被视为不同的变量名。

Python 有四种基本数据类型：整数、浮点数、布尔值和字符串。整数表示没有小数点的整数，而浮点数表示具有小数精度的实数。布尔值是一种二进制类型，只能取值 True 或 False。字符串是用单引号或双引号括起来的字符序列。

在下面的代码中，我们创建四个变量，每个变量被赋予不同数据类型的值。然后，我们使用 Python 的 `type` 函数来确定每个变量的数据类型。

```python
bA = True
iB = 2024
fC = 3.14
sD = 'data'
type(bA)
type(iB)
type(fC)
type(sD)
```

如果我们在 Spyder 中逐行运行代码，将显示以下输出：

```
bA = True

iB = 2024

fC = 3.14

sD = 'data'
```

```
type(bA)
Out[1148]: bool

type(iB)
Out[1149]: int

type(fC)
Out[1150]: float

type(sD)
Out[1151]: str
```

字符串是一种特殊的数据类型。字符串本质上是一个字符序列，其中每个字符都有一个特定的位置，称为其索引。当从左到右索引时，字符的索引从 0 开始，直到 $n - 1$，其中 $n$ 是字符串的长度。当从右到左索引时，字符的索引从 $-1$ 开始，直到 $-n$。在下面的代码中，我们定义一个字符串，确定其长度，并使用索引提取子字符串：

```python
s1 = "a string"
len(s1)
s1[0:2]
s1[-1]
s1[-3:-1]
s1[-3:]
```

当在 Spyder 中逐行执行上述代码时，将显示以下输出：

```
s1 = "a string"

len(s1)
Out[34]: 8

s1[0:2]
Out[35]: 'a '

s1[-1]
Out[36]: 'g'

s1[-3:-1]
Out[37]: 'in'

s1[-3:]
Out[38]: 'ing'
```

表 1.1：用于操作字符串的运算符和函数列表

| 函数 | 描述 |
| :--- | :--- |
| + | 连接两个字符串。 |
| * | 将字符串重复指定次数。 |
| [:] | 根据字符位置切片字符串。 |
| in | 检查一个字符串是否是另一个字符串的子字符串。 |
| replace | 将字符串中的子字符串替换为另一个子字符串。 |
| split | 使用指定的分隔符将字符串分割成子字符串列表。 |
| format | 通过用指定值替换占位符 ({}) 来格式化字符串。 |
| join | 使用指定的分隔符将字符串列表连接成一个字符串。 |

表 1.1 列出了一些常用的字符串操作运算符和函数。以下代码块演示了如何使用这些运算符和函数：

```python
print("a " + "string")
print("a" * 5)
print("string"[0:3])
print("str" in "string")
print("string".replace("s", "S"))
print("1,2,3".split(","))
print("{} and {} are the results".format(1, 2))
print(",".join(["1", "2", "3"]))
```

当在 Spyder 中执行上述代码块时，将显示以下输出：

```
a string
aaaaa
str
True
String
['1', '2', '3']
1 and 2 are the results
1,2,3
```

## 1.3 数据结构

Python 有四种基本数据结构：列表、元组、字典和集合。列表是元素的有序集合，元素可以是任何数据类型。列表使用方括号 [] 定义，元素之间用逗号分隔。以下代码演示了一个包含三个项目的列表：

```python
lst1 = ["a", 1, True]
print(lst1)
print(lst1[0])
```

这三个元素具有不同的数据类型。当在 Spyder 中执行上述代码块时，将显示以下输出：

```
['a', 1, True]
a
```

列表是可变的。例如，我们可以使用 `append` 函数向列表末尾添加一个元素：

```python
lst1.append(3.14)
print(lst1)
```

在上面的代码中，我们将数字 3.14 添加到列表 `lst1` 的末尾。执行上述代码块，我们得到以下输出：

```
['a', 1, True, 3.14]
```

我们还可以将元素插入到列表的指定位置。在下面的代码中，我们在位置 0 之前插入数字 3.14：

```python
lst1.insert(0, 3.14)
print(lst1)
```

上述代码的输出为

```
[3.14, 'a', 1, True, 3.14]
```

列表的元素可以通过索引和切片来访问。表 1.2 显示了访问列表元素的不同方法。列表元素的索引有两种形式。对于一个有 $n$ 个元素的列表，元素的索引是 $0, 1, \ldots, n-1$ 或 $-n, -(n-1), \ldots, -1$。
以下代码给出了一些访问 `lst1` 元素的示例：

```python
print(lst1[0]) # 获取第一个元素
print(lst1[-1]) # 获取最后一个元素
print(lst1[1:3]) # 获取第二个和第三个元素
print(lst1[-3:]) # 获取最后三个元素
print(lst1[1:]) # 获取除第一个元素外的所有元素
print(lst1[:3]) # 获取前三个元素
print(lst1[::-1]) # 获取索引为 -1, -2, ... 的元素
print(lst1[0:3:2]) # 获取索引为 0, 2 的元素
print(lst1[-2:-4:-2]) # 获取索引为 -2 的元素
```

表 1.2：访问列表中元素的方法。

| 方法 | 描述 |
| :--- | :--- |
| [pos] | 获取索引为 pos 的元素 |
| [start:stop] | 获取索引从 start（包含）到 stop（不包含）的元素 |
| [start:stop:stride] | 获取索引从 start（包含）到 stop（不包含），步长为 stride 的元素 |

上面代码中的井号 # 是 Python 中的注释符号。井号之后出现的代码不会被执行。执行上述代码得到以下输出：

```
3.14
3.14
['a', 1]
[1, True, 3.14]
['a', 1, True, 3.14]
[3.14, 'a', 1]
[3.14, True, 1, 'a', 3.14]
[3.14, 1]
[True]
```

从输出中，我们看到 [::-1] 方法本质上是反转列表。
我们可以通过为列表中的单个元素赋新值来更改它们。要更改前两个元素，我们可以这样做：

```python
lst1[0:2] = [-1, -2]
print(lst1)
```

在上面的代码中，我们将前两个元素分别更改为 −1 和 −2。上述代码的输出为

```
[-1, -2, 1, True, 3.14]
```

表 1.3 列出了一些常用的列表函数。
元组是一种类似于列表的数据结构。然而，元组是不可变的。一旦创建了元组，就无法修改它。元组用括号定义，元组的元素用逗号分隔。以下代码创建了两个不同大小的元组：

## 表 1.3：Python 列表函数。

| 函数 | 描述 |
| --- | --- |
| append | 在列表末尾添加一个元素 |
| clear | 移除列表中的所有元素 |
| copy | 创建列表的副本 |
| count | 统计具有指定值的元素数量 |
| extend | 将一个集合的所有元素添加到列表末尾 |
| index | 获取第一个具有指定值的元素的索引 |
| insert | 在指定位置插入一个元素 |
| len | 统计列表中的元素数量 |
| pop | 移除指定位置的元素 |
| remove | 移除第一个具有指定值的元素 |
| reverse | 反转列表中元素的顺序 |
| sort | 对列表的元素进行排序 |

```python
t1 = (1, 3)
t2 = ("a", True, 1)
print(t1)
print(t2)
```

执行上述代码会创建两个元组，并产生以下输出：

```
(1, 3)
('a', True, 1)
```

可以通过带索引的方括号访问元组的元素。以下代码展示了如何获取元组的元素：

```python
print(t1[1])
print(t2[1:3])
```

执行上述代码会产生以下输出：

```
3
(True, 1)
```

与列表和元组不同，字典是一种用于存储键值对的数据结构。字典使用花括号创建。键值对之间用逗号分隔。一对中的键和值用冒号分隔。以下代码创建了一个包含两个元素的字典：

```python
m1 = {"a" : 1, "b" : 2}
print(m1)
```

执行上述代码会产生以下输出：

```
{'a': 1, 'b': 2}
```

字典中的值可以通过其键来访问。例如，以下代码展示了如何访问存储在 `m1` 中的值：

```python
print(m1["a"])
print(m1["b"])
```

上述代码的输出是

```
1
2
```

## 表 1.4：字典函数列表。

| 函数 | 描述 |
| :--- | :--- |
| clear | 移除字典中的所有元素 |
| copy | 创建字典的副本 |
| fromkeys | 返回一个具有指定键和指定值的字典 |
| get | 返回指定键的值 |
| items | 返回字典所有键值对的视图对象 |
| keys | 返回字典所有键的视图对象 |
| pop | 移除指定的键并返回相应的值 |
| setdefault | 如果键不存在，则插入一个具有指定值的键；否则，返回该键的值 |
| update | 使用指定的键值对更新字典 |
| values | 返回字典所有值的视图对象 |

表 1.4 提供了用于操作字典的函数列表。例如，要检索之前创建的字典 `m1` 的键和值，我们可以使用以下代码：

```python
print(m1.keys())
print(m1.values())
print(m1.items())
```

执行上述代码会产生以下输出：

```
dict_keys(['a', 'b'])
dict_values([1, 2])
dict_items([('a', 1), ('b', 2)])
```

上面给出的输出是视图对象，它们动态地反映对相应字典所做的任何更改。这些视图对象可以使用 `list` 函数转换为列表。例如，视图对象可以按如下方式转换为列表：

```python
print(list(m1.keys()))
print(list(m1.values()))
print(list(m1.items()))
```

上述代码的输出是

```
['a', 'b']
[1, 2]
[('a', 1), ('b', 2)]
```

集合是无序且唯一元素的集合。在 Python 中，可以使用花括号 `{}` 或 `set` 函数创建集合。例如，以下代码演示了如何创建两个集合：

```python
s1 = set()
s1.add(1)
s1.add("a")
s2 = {1, "a", "b", True, False}
print(s1)
print(s2)
```

在这个例子中，`s1` 和 `s2` 是包含唯一元素的集合。集合会自动消除重复值，确保每个项目只出现一次。此外，集合是无序的，这意味着元素不是以任何特定顺序存储的。执行上述代码块会产生以下输出：

```
{1, 'a'}
{False, 1, 'a', 'b'}
```

当我们创建集合 `s2` 时，布尔值 `True` 被包含在花括号中。然而，布尔值 `True` 并未出现在输出中。原因是 Python 中的非零值被视为真。

表 1.5 提供了用于处理集合的常用函数列表。其中，有两个函数对于从集合中移除元素特别有用：`discard` 和 `remove`。它们之间的关键区别在于，如果集合不包含指定元素，`discard` 不会引发错误，而 `remove` 在这种情况下会引发错误。这种区别使得 `discard` 在元素是否存在不确定时成为更安全的选择。

## 1.4 运算符

运算符是用于对变量和值执行操作的特殊符号。根据其功能，它们可以分为几种类型：算术运算符、赋值运算符、比较运算符、逻辑运算符、身份运算符、成员运算符和位运算符。

## 表 1.5：用于操作集合的函数列表。

| 函数 | 描述 |
| :--- | :--- |
| add | 向集合中添加一个元素 |
| clear | 移除集合中的所有元素 |
| copy | 创建集合的副本 |
| difference | 返回一个包含两个或多个集合差集的集合 |
| discard | 从集合中移除一个元素 |
| intersection | 返回一个包含此集合与另一个集合共同元素的集合 |
| isdisjoint | 返回此集合是否与另一个集合不相交 |
| issubset | 返回此集合是否是另一个集合的子集 |
| issuperset | 返回另一个集合是否是此集合的子集 |
| pop | 从集合中移除一个元素 |
| remove | 从集合中移除指定的元素 |
| symmetric_difference | 返回一个包含此集合与另一个集合对称差集的集合 |
| union | 返回一个包含此集合与另一个集合并集的集合 |
| update | 使用此集合与其他集合的并集来更新此集合 |

算术运算符用于执行基本的数学运算，包括加法、减法、乘法和除法。表 1.6 提供了 Python 支持的算术运算符列表。表 1.6 中的前五个运算符简单直观。取模运算符和整除运算符密切相关。取模运算符返回第一个操作数除以第二个操作数的余数，而整除运算符返回小于或等于除法商的最大整数。设 $x$ 和 $y$ ($y \neq 0$) 是两个实数。那么我们有

> $x = y * (x//y) + (x\%y)$。

以下代码块演示了算术运算符的用法：

```python
print("2 + 3 =", 2 + 3)
print("2 - 3 =", 2 - 3)
print("2 * 3 =", 2 * 3)
print("2 / 3 =", 2 / 3)
print("2 ** 3 =", 2 ** 3)
print("3.5 % 0.6 =", 3.5 % 0.6)
print("3.5 // 0.6 =", 3.5 // 0.6)
```

## 表 1.6：Python 中的算术运算符。

| 运算符 | 描述 |
| --- | --- |
| + | 加法 |
| - | 减法 |
| * | 乘法 |
| / | 除法 |
| ** | 幂运算 |
| % | 取模 |
| // | 整除 |

此代码说明了每个算术运算符在 Python 中的工作方式，包括加法、减法、乘法、除法、整除、取模和幂运算。在 Spyder 中执行上述代码块会产生以下输出：

```
2 + 3 = 5
2 - 3 = -1
2 * 3 = 6
2 / 3 = 0.6666666666666666
2 ** 3 = 8
3.5 % 0.6 = 0.5000000000000001
3.5 // 0.6 = 5.0
```

赋值运算符用于为变量赋值。表 1.7 列出了 Python 支持的赋值运算符。最基本的赋值运算符是 `=`，它将一个值赋给一个变量。其他赋值运算符是复合赋值运算符，它们将一个算术运算符与赋值运算符结合在一起。这些运算符对两个操作数执行算术运算，然后将结果赋给左操作数。例如，表达式 `x += 2` 是 `x = x + 2` 的简写，其中 `x` 的值增加 2，结果存回 `x`。

## 表 1.7：Python 中的赋值运算符。

| 运算符 | 描述 |
| --- | --- |
| = | 赋值 |
| += | 加法赋值 |
| -= | 减法赋值 |
| *= | 乘法赋值 |
| /= | 除法赋值 |
| **= | 幂运算赋值 |
| %= | 取模赋值 |
| //= | 整除赋值 |

以下代码块演示了赋值运算符的用法：

```
x = 3.5
print("x =", x)
x += 0.6
print("x += 0.6:", x)
x -= 0.6
print("x -= 0.6:", x)
x *= 0.6
print("x *= 0.6:", x)
x /= 0.6
print("x /= 0.6:", x)
x %= 0.6
print("x %= 0.6:", x)
x //= 0.6
print("x //= 0.6:", x)
```

在 Spyder 中执行上述代码块，将得到以下输出：

```
x = 3.5
x += 0.6: 4.1
x -= 0.6: 3.4999999999999996
x *= 0.6: 2.0999999999999996
x /= 0.6: 3.4999999999999996
x %= 0.6: 0.49999999999999967
x //= 0.6: 0.0
```

比较运算符用于比较两个值。表 1.8 列出了 Python 支持的比较运算符。以下代码块演示了这些比较运算符：

```
print("1 == 2:", 1 == 2)
print("1 != 2:", 1 != 2)
print("1 < 2:", 1 < 2)
print("1 > 2:", 1 > 2)
print("1 <= 2:", 1 <= 2)
print("1 >= 2:", 1 >= 2)
```

上述代码块的输出为：

```
1 == 2: False
1 != 2: True
1 < 2: True
1 > 2: False
1 <= 2: True
1 >= 2: False
```

在许多编程语言（包括 Python）中，使用比较运算符时需要谨慎，因为可能存在数值精度误差。例如，表达式 `3.5%0.6` 的结果是 `0.5`。因此，比较 `3.5%0.6 > 0.5` 的结果应为 `False`，因为取模运算的结果并不大于 `0.5`。请看以下代码：

```
print("3.5 % 0.6 > 0.5:", 3.5 % 0.6 > 0.5)
```

执行上述代码，得到以下输出：

```
3.5 % 0.6 > 0.5: True
```

这是由数值精度误差引起的。为了解决这个问题，我们需要在比较中加入一个很小的数。例如，我们可以这样修正上述问题：

```
print("3.5 % 0.6 > 0.5:", 3.5 % 0.6 > 0.5 + 1e-10)
```

上述代码将产生正确的答案：

```
3.5 % 0.6 > 0.5: False
```

逻辑运算符用于组合或求值条件语句。表 1.9 列出了 Python 支持的主要逻辑运算符。这些运算符允许你通过连接多个表达式来创建更复杂的条件，从而能够基于真值或假值的组合做出决策。以下代码演示了逻辑运算符的用法：

```
print("1 < 2 and 1 > 2: ", 1 < 2 and 1 > 2)
print("1 < 2 or 1 > 2: ", 1 < 2 or 1 > 2)
print("not 1 < 2:", not 1 < 2)
```

在 Spyder 中执行上述代码块，将得到以下输出：

```
1 < 2 and 1 > 2: False
1 < 2 or 1 > 2: True
not 1 < 2: False
```

### 表 1.8：Python 中的比较运算符。

| 运算符 | 描述 |
| --- | --- |
| == | 等于 |
| != | 不等于 |
| < | 小于 |
| > | 大于 |
| <= | 小于或等于 |
| >= | 大于或等于 |

### 表 1.9：Python 中的逻辑运算符。

| 运算符 | 描述 |
| --- | --- |
| and | 如果两个操作数都为真，则返回真 |
| or | 如果至少一个操作数为真，则返回真 |
| not | 反转操作数的含义 |

除了前面提到的运算符，Python 还支持其他类型的运算符，例如身份运算符和成员运算符，它们分别用于检查对象身份或是否在序列中。表 1.10 提供了这些运算符的列表。以下代码演示了这些运算符的用法：

```
x = 1
y = [1, 2, 3]
z = [1, 2, 3]
print("x is y:", x is y)
print("x is not y:", x is not y)
print("y is z:", y is z)
print("x in y:", x in y)
print("x not in y:", x not in y)
print("y in z", y in z)
```

上述代码的输出为：

```
x is y: False
x is not y: True
y is z: False
x in y: True
x not in y: False
y in z False
```

身份运算符 `is` 和 `is not` 比较两个对象的内存位置。在上面的例子中，我们观察到尽管 `y` 和 `z` 的内容相同，但它们不是同一个对象，因为它们位于不同的内存位置。

### 表 1.10：Python 中的身份和成员运算符。

| 运算符 | 描述 |
| --- | --- |
| is | 如果操作数相同，则返回真 |
| is not | 如果操作数不同，则返回真 |
| in | 如果第二个操作数包含第一个操作数，则返回真 |
| not in | 如果第二个操作数不包含第一个操作数，则返回真 |

![](img/ab21f79495ffaae41f225e932548e301_33_0.png)

前面讨论的 Python 运算符遵循特定的优先级，这决定了表达式中操作的求值顺序。图 1.2 说明了这些运算符的优先级级别。括号具有最高的优先级，可用于显式地对表达式进行分组，以确保清晰和正确。如果你不确定运算符的优先级，使用括号是控制求值顺序的可靠方法。

## 1.5 控制语句和循环

在计算机编程中，控制语句用于管理程序中的执行流程，而循环用于重复执行一段语句。在 Python 中，控制语句包括 `if`、`if-else` 和 `if-elif-else`，它们允许基于特定条件进行条件执行。Python 中的循环包括 `for` 循环（用于遍历序列）和 `while` 循环（只要给定条件为真就重复执行）。这些结构共同实现了灵活高效的程序逻辑。

以下代码演示了控制语句的用法：

```python
x = 1
if x > 0:
    print("x is positive")

y = 2
if x > y:
    print("x is greater than y")
else:
    print("x is not greater than y")

if y > 2:
    print("y is greater than 2")
elif y == 2:
    print("y is equal to 2")
else:
    print("y is less than 2")
```

在 Spyder 中执行上述代码块，将得到以下输出：

```
x is positive
x is not greater than y
y is equal to 2
```

在上面的代码中，`if` 块内的语句是缩进的。Python 的一个关键特性是使用缩进来构建和组织代码。在上面的例子中，我们使用了 4 个空格进行缩进，这是最常见且广泛推荐的做法。但是，你可以选择使用不同数量的空格进行缩进，只要在整个代码中保持一致即可。一致的缩进对于确保 Python 代码的可读性和避免语法错误至关重要。

在下面的代码中，我们使用 `for` 循环计算 1 到 10 的整数和：

```
dSum = 0
for i in range(1, 11):
    dSum += i
print(dSum)
```

当你在 Spyder 中执行上述代码块时，显示的结果将是 55。在这段代码中，我们使用了内置函数 `range`，它生成一个从指定的起始数字（包含）到结束数字（不包含）的整数序列。此函数通常用于控制循环中的迭代。

我们也可以使用 `while` 循环来计算 1 到 10 的整数和，如下所示：

```
dSum = 0
i = 0
while i < 10:
    i += 1
    dSum += i
print(dSum)
```

上述代码的输出也是 55。

## 控制语句和循环

所有的控制语句和循环都可以嵌套。例如，我们在下面的代码中，在 `for` 循环内部使用了一个 `if` 语句：

```
dSum = 0
for i in range(1, 1001):
    dSum += i
    if i % 100 == 0:
        print("Iteration {}: {}".format(i, dSum))
```

在上面的代码中，我们使用 `for` 循环计算从 1 到 1000 的和，并每 100 步显示一次结果。执行上述代码，得到以下输出：

```
Iteration 100: 5050
Iteration 200: 20100
Iteration 300: 45150
Iteration 400: 80200
Iteration 500: 125250
Iteration 600: 180300
Iteration 700: 245350
Iteration 800: 320400
Iteration 900: 405450
Iteration 1000: 500500
```

Python 包含两个用于控制循环的关键语句：`break` 和 `continue`。`break` 语句使循环提前退出，完全停止进一步的迭代。另一方面，`continue` 语句跳过当前迭代中剩余的代码，直接进入循环的下一次迭代。这些语句为管理循环行为和流程提供了更大的灵活性。以下代码演示了 `break` 语句的用法：

```
dSum = 0
i = 0
while True:
    i += 1
    dSum += i
    if i >= 10:
        break
print(dSum)
```

在上面的代码中，我们实现了一个无限循环，它会持续执行直到满足条件 `i >= 10`，此时循环终止。这段代码的输出是 55。这个例子展示了如何使用条件语句来控制无限循环，以确保它在适当的时候退出。

以下代码展示了如何使用 `continue` 语句跳过循环中的一些语句：

## 1.6 函数

在 Python 中，可以定义函数来封装可重用的代码块。通过使用函数，我们可以减少代码重复，提高可读性，并增强程序的可维护性。函数允许我们将代码组织成模块化的组件，使其更易于调试、测试和重用。

以下代码块展示了在 Python 中定义函数的语法：

```python
def sqrt(x):
    if x < 0:
        return("{} is negative".format(x))
    else:
        return(math.sqrt(x))

print(sqrt(-1))
print(sqrt(2))
```

第一行中，`def` 是用于定义函数的关键字，`sqrt` 是函数的名称，括号内的 `x` 表示传递给函数的参数。这种结构使函数能够接受输入并基于该输入执行操作。在 Spyder 中执行上述代码块，将得到以下输出：

```
-1 is negative
1.4142135623730951
```

在上面的代码中，我们使用了 Python 包 `math`。为确保代码正常工作，我们必须首先通过运行以下代码行来导入该包：

```python
import math
```

此语句使 `math` 包提供的函数和常量可在我们的程序中使用。

Python 支持一种特殊类型的函数，称为 lambda 函数，也称为匿名函数。Lambda 函数是一种简洁、无名的函数，通常用于简短、简单的操作，无需完整的函数定义。Lambda 函数对于快速、内联的功能特别有用。以下代码展示了 lambda 函数的定义和使用：

```python
add = lambda x, y: x+y
print(add(1,2))
```

在上面代码的第一行中，`lambda` 是用于定义匿名函数的关键字，表达式 `x, y` 表示以逗号分隔的参数，表达式 `x + y` 表示函数执行的操作。执行此代码块时，结果为 3。Lambda 函数提供了一种紧凑的方式来内联定义简单函数。

以下代码块展示了如何使用 lambda 函数创建一个列表：

```python
x = [(lambda x: math.sqrt(x))(i) for i in range(1,11)]
print(x)
```

上述代码创建了一个列表 $[\sqrt{1}, \sqrt{2}, \dots, \sqrt{10}]$。执行上述代码块，将得到以下输出：

```
[1.0, 1.4142135623730951, 1.7320508075688772, 2.0,
 2.23606797749979, 2.449489742783178,
 2.6457513110645907, 2.8284271247461903, 3.0,
 3.1622776601683795]
```

## 1.7 文件 IO

读写文件是任何编程语言中的基本任务。表 1.11 列出了 Python 中用于文件处理的常用函数。打开文件时，确保 Python 能够定位到该文件非常重要。这可以通过将文件放在工作目录中，或者在 `open` 函数中指定文件的完整路径作为参数来实现。

### 表 1.11：一些用于处理文件的函数。

| 函数 | 描述 |
| :--- | :--- |
| open | 打开一个文件用于读取或写入 |
| close | 关闭一个已打开的文件 |
| read | 读取已打开文件的内容 |
| readline | 从已打开的文件中读取单行 |
| readlines | 从已打开的文件中读取所有行 |
| write | 将字符串写入已打开的文件 |
| writelines | 将字符串列表写入已打开的文件 |

假设我们在目录 `C:\Users\gjgan\Documents\ResearchU\book\dcpython\code` 中有一个名为 `file.txt` 的文件。该文件的内容是

```
Python is
a general purpose
programming language.
```

要在 Python 中读取此文件，我们可以按如下步骤操作：

```python
import os
fi = open(os.path.join(r"c:\users\gjgan\documents\researchu\book\dcpython\code", "file.txt"), "r")
content = fi.read()
fi.close()
print(content)
```

在上面的代码中，我们使用了 `os` 包来组合文件路径和文件名。路径前的符号 `r` 指示 Python 将该字符串解释为原始字符串。在原始字符串中，反斜杠 (`\`) 不被视为转义序列，而是作为字面字符处理。此外，参数 `"r"` 指定文件以读取模式打开，允许程序访问文件内容进行读取。执行上述代码块，将得到以下输出：

```
Python is
a general purpose
programming language.
```

当完成从文件读取或写入文件后，确保通过调用 `close` 函数正确关闭文件非常重要。然而，为避免手动关闭文件，我们可以使用 `with` 语句。这种方法在 `with` 语句内的代码块执行完毕后会自动关闭文件，确保正确的文件处理并降低资源泄漏的风险。以下代码块展示了 `with` 语句的使用：

```python
with open(os.path.join(r"c:\users\gjgan\documents\researchu\book\dcpython\code", "file.txt"), "r") as fi:
    content = fi.read()
print(content)
```

## 1.8 错误处理

Python 提供了一种处理程序执行过程中可能出现的错误或异常的机制。这通过 `try-except` 语句来实现。`try` 代码块包含可能引发异常的代码，而 `except` 代码块则定义了异常发生时的处理方式。这种方法确保程序能够优雅地处理意外问题，而不会崩溃。

以下代码块展示了 `try-except` 语句的使用：

```python
x = -2
try:
    print(math.sqrt(x))
except ValueError as e:
    print(str(e))
```

在上面的代码中，`ValueError` 是 Python 的一个内置异常。在 Spyder 中执行上述代码块会得到以下输出：

```
math domain error
```

Python 提供了许多内置异常，例如 `ValueError`、`TypeError`、`RuntimeError`、`ZeroDivisionError`、`IndexError` 等。要手动引发错误，我们可以使用关键字 `raise`。以下代码块展示了如何手动引发错误：

```python
def sqrt2(x):
    if not isinstance(x, (int, float)):
        raise ValueError("{} is not numeric".format(x))
    elif x < 0:
        raise ValueError("{} is negative".format(x))
    else:
        return(math.sqrt(x))

for x in [-2, 2, "a"]:
    try:
        print(sqrt2(x))
    except ValueError as e:
        print(str(e))
```

在上面的代码中，我们定义了一个名为 `sqrt2` 的函数。该函数首先验证输入是否为数字，然后检查其是否为负数。如果输入满足这两个条件，函数将计算并返回输入的平方根。执行上述代码块会得到以下输出：

```
-2 is negative
1.4142135623730951
a is not numeric
```

处理异常确保了 `for` 循环能够完成所有迭代。如果没有异常处理，当错误发生时，循环可能会提前终止。

## 1.9 面向对象编程

Python 支持面向对象编程（OOP），这是一种使用对象来构建程序的编程范式。对象对现实世界的实体进行建模，可以包含数据和方法。面向对象的程序比非面向对象的程序更具可维护性和可扩展性。

在 OOP 中，对象是从类实例化而来的，类作为模板定义了该类型对象共享的属性和行为。OOP 建立在三个核心原则之上：封装、继承和多态。封装将数据和方法集成到一个单一的单元（即类）中，限制对某些细节的直接访问。继承允许一个新类从现有类派生，继承其数据和方法。多态使得单一接口能够表示不同的底层实现，从而实现灵活和动态的行为。

以下代码片段展示了如何在 Python 中定义类：

```python
from abc import abstractmethod
class Algorithm:
    def __init__(self, name):
        self.name = name
    @abstractmethod
    def fit(self):
        pass

class Kmean(Algorithm):
    def fit(self):
        return("Clustering by kmeans")

class Kmode(Algorithm):
    def fit(self):
        return("Clustering by kmodes")

alg1 = Kmean("algorithm 1")
alg2 = Kmode("algorithm 2")

print(alg1.fit())
print(alg2.fit())
print(alg1.name)
print(alg2.name)
```

在上面代码的第一行，我们从 `abc` 包中导入了装饰器 `@abstractmethod`，该包在 Python 中定义了抽象基类。此装饰器用于指示一个方法是抽象方法。

在第 2-7 行，我们定义了一个包含一个属性和一个抽象方法的类。在第 9-15 行，我们定义了 `Algorithm` 类的两个子类。父类中的抽象方法在子类中被实现。在第 17-18 行，我们创建了这两个类的对象。在第 20-23 行，调用了方法并显示了属性。执行上述代码块会得到以下输出：

```
Clustering by kmeans
Clustering by kmodes
algorithm 1
algorithm 2
```

在 Python 中，`__init__` 方法是一个特殊方法，用作类的构造函数。它用于初始化类的对象。此方法在对象创建后立即被调用。

## 1.10 代码优化

与 C、C++ 和 Java 等编译型语言不同，Python 是一种脚本语言。因此，在某些计算任务上，其性能可能比编译型语言慢。提高 Python 性能的一种方法是使用 Cython，它允许将 Python 代码转换为带有 C 数据类型的编译后的 C 代码。

为了说明如何使用 Cython 将 Python 代码编译为二进制代码，让我们考虑计算斐波那契数列的第 $n$ 项。斐波那契数列 $\{x_n\}_{n\geq 1}$ 的递归定义如下：

$x_1 = x_2 = 1, \quad x_n = x_{n-1} + x_{n-2}, \quad n \geq 3. \qquad (1.1)$

在 Python 中，我们可以定义一个嵌套函数来计算斐波那契数列的第 $n$ 项：

```python
def fibo(n):
    if n == 1 or n == 2:
        return(1)
    else:
        return(fibo(n-1) + fibo(n-2))

import time
beg = time.time()
print(fibo(40))
end = time.time()
print("Execution time: {:.4f} seconds".format(end - beg))
```

嵌套函数定义在上述代码块的第 1-5 行。函数 `fibo` 通过使用公式 (1.1) 中给出的定义反复调用自身来计算第 $n$ 项。第 7-11 行的代码用于测试嵌套函数的性能。在笔记本电脑上执行上述代码产生了以下输出：

```
102334155
Execution time: 73.5849 seconds
```

从输出中，我们看到嵌套函数计算第 40 项大约花费了 73.5849 秒。
为了提高性能，我们可以将 Python 中的嵌套函数转换为二进制代码。为此，我们需要创建两个 Python 文件。第一个文件名为 `fibonacci.py`，包含嵌套函数：

```python
def fibo(n):
    if n == 1 or n == 2:
        return(1)
    else:
        return(fibo(n-1) + fibo(n-2))
```

第二个文件名为 `setup.py`，包含以下代码：

```python
from setuptools import setup
from Cython.Build import cythonize

setup(
    ext_modules=cythonize("fibonacci.py"),
)
```

假设这两个文件已保存到工作目录。然后我们打开 Anaconda Prompt 并将目录更改为工作目录。要编译 Python 代码，我们在 Anaconda Prompt 中执行以下命令：

```
conda activate dc
python setup.py build_ext --inplace
```

第一个命令用于激活包含 Cython 包的 Python 环境 `dc`（参见第 1.1 节）。第二个命令执行编译。在 Windows 上，生成的编译文件是 `.pyd` 文件。在 Linux 上，生成的编译文件是 `.so` 文件。

一旦创建了编译文件，我们就可以在 Python 中使用嵌套函数，如下所示：

```python
import fibonacci
beg = time.time()
print(fibonacci.fibo(40))
end = time.time()
print("Execution time: {:.4f} seconds".format(end - beg))
```

在同一台笔记本电脑上执行上述代码产生了以下输出：

```
102334155
Execution time: 22.9853 seconds
```

从输出中，我们看到编译后的函数比纯 Python 函数快了三倍多。

## 1.11 总结

在本章中，我们介绍了 Python 编程的基础知识。特别是，我们介绍了数据结构、运算符、流程控制语句、用户定义函数、异常处理和面向对象编程。有关进一步阅读，读者可以参考 [12] 和 [172]，它们涵盖了 Python 编程及其在机器学习中的应用介绍。有关面向对象编程的更多信息，读者可以参考 [235]。

## 2 NumPy 库

NumPy 是 Numerical Python 的缩写，是 Python 进行科学计算的基础库。它在机器学习和数据科学等领域被广泛使用。本章将对 NumPy 进行介绍。

### 2.1 数组

数组是一种旨在存储相同数据类型元素集合的数据结构。数组中的元素可以通过其索引进行高效访问和修改。NumPy 提供了大量用于创建和操作多维数组的函数，使其成为科学计算的强大工具。

要使用 NumPy，我们首先需要安装它。这可以在创建 Python 环境时同时完成（参见第 1.1 节）。安装完成后，我们可以通过执行以下代码来导入它：

```python
import numpy as np
```

在上面的代码中，`as` 关键字用于给 `numpy` 起一个不同的名字 `np`。这个简称使代码更具可读性和简洁性。

在 NumPy 中，可以使用 `array` 函数来创建数组。例如，以下代码创建了三个向量：

```python
v1 = np.array([1, 2, 3])
v2 = np.array([[1, 2, 3]])
v3 = np.array([[1], [2], [3]])

print(v1.shape)
print(v2.shape)
print(v3.shape)
```

在上面的代码中，`v1` 是一个一维数组，`v2` 是一个行向量，`v3` 是一个列向量。`shape` 属性表示数组的维度。在 Spyder 中执行上述代码块，得到以下输出：

```
(3,)
(1, 3)
(3, 1)
```

行向量和列向量是特殊的矩阵。以下代码块展示了如何创建二维数组：

```python
m1 = np.array([[1, 2], [3, 4]])
m2 = np.array(range(1, 5)).reshape((2,2))

print(m1)
print(m2)
```

第一个二维数组是通过在列表中指定所有行来创建的。第二个二维数组是通过对列表应用 **reshape** 函数来创建的。在 Spyder 中执行上述代码块，得到以下输出：

```
[[1 2]
 [3 4]]
[[1 2]
 [3 4]]
```

从输出中，我们看到 **reshape** 函数将数字列表划分为行。创建高维数组是类似的，如下代码块所示：

```python
t1 = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
t2 = np.array(range(1, 9)).reshape((2, 2, 2))

print(t1)
print(t1.shape)
print(t2)
print(t2.shape)
```

上述代码块的输出是

```
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
(2, 2, 2)
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
(2, 2, 2)
```

上面创建的两个数组是三维数组。这些高维数组被称为张量。

多维数组可以使用 `flatten` 函数转换为一维数组。例如，张量 `t1` 可以按如下方式转换为一维数组：

```python
print(t1.flatten())
```

输出是

```
[1 2 3 4 5 6 7 8]
```

NumPy 还提供了创建特殊数组的函数，例如具有常量值的数组。以下代码块展示了此类函数的使用：

```python
s1 = np.zeros((2, 2))
s2 = np.ones((2, 2))
s3 = np.full((2, 2), 3)

print(s1)
print(s2)
print(s3)
```

上述代码块的输出是

```
[[0. 0.]
 [0. 0.]]
[[1. 1.]
 [1. 1.]]
[[3 3]
 [3 3]]
```

`linspace` 函数可用于创建等差数列。以下代码块展示了该函数的用法：

```python
s4 = np.linspace(0, 1, 10)
s5 = np.linspace(1, 10, 10)
print(s4)
print(s5)
```

上述代码块的输出是

```
[0.         0.11111111 0.22222222 0.33333333 0.44444444
 0.55555556 0.66666667 0.77777778 0.88888889 1.        ]
[ 1.  2.  3.  4.  5.  6.  7.  8.  9. 10.]
```

### 2.2 数组索引和切片

选择数组元素可以通过索引和切片来完成，其方式与列表相同。表 1.2 中给出的方法可用于访问数组中的元素。

以下代码块展示了从一维数组中选择元素的各种方法：

```python
v1 = np.array(range(1, 9))
print(v1)
print(v1[:]) # 选择所有元素
print(v1[:3]) # 选择索引 < 3 的元素
print(v1[3:]) # 选择索引 >= 3 的元素
print(v1[3]) # 选择索引为 3 的元素
print(v1[[0,2,4]]) # 选择索引在 [0,2,4] 中的元素
print(v1[-1]) # 选择最后一个元素
print(v1[-3:-1]) # 选择索引为 -3, -2 的元素
print(v1[-3:]) # 选择最后三个元素
```

在上面的代码中，每行的含义在注释中进行了解释。执行上述代码块得到以下输出：

```
[1 2 3 4 5 6 7 8]
[1 2 3 4 5 6 7 8]
[1 2 3]
[4 5 6 7 8]
4
[1 3 5]
8
[6 7]
[6 7 8]
```

一维数组的索引类似于列表的索引。设 $v$ 是一个包含 $n$ 个元素的一维数组。那么元素的索引可以是 $0, 1, \dots, n-1$ 或 $-n, -(n-1), \dots, -1$。因此，可以通过 [start:stop:stride] 方法（参见表 1.2）访问数组中的元素。如果 **stride** 为正，则从左到右选择元素。如果 **stride** 为负，则从右到左选择元素。**stride** 的值不能为零。以下代码块展示了使用此方法选择元素：

```python
print(v1[::1]) # 选择索引为 0,1,2,... 的元素
print(v1[::2]) # 选择索引为 0, 2, 4, ... 的元素
print(v1[::-1]) # 选择索引为 -1, -2, ... 的元素
print(v1[0::-1]) # 选择索引为 0 的元素
print(v1[5::-1]) # 选择索引为 5,4,...,0 的元素
print(v1[-3::-1]) # 选择索引为 -3,-4,... 的元素
```

上述代码块的输出是

```
[1 2 3 4 5 6 7 8]
[1 3 5 7]
[8 7 6 5 4 3 2 1]
[1]
[6 5 4 3 2 1]
[6 5 4 3 2 1]
```

从二维数组中选择元素需要两个坐标。以下代码块展示了如何从二维数组中选择元素：

```python
m1 = np.array(range(1,9)).reshape((2,4))

print(m1)
print(m1[:,1]) # 选择第二列
print(m1[0,:]) # 选择第一行
print(m1[1,::-1]) # 选择第二行并反转
print(m1[0,[1,3]]) # 选择第一行和第二、第四列
```

上述代码块的输出是

```
[[1 2 3 4]
 [5 6 7 8]]
[2 6]
[1 2 3 4]
[8 7 6 5]
[2 4]
```

### 2.3 视图和副本

在 NumPy 中，数组数据结构由两部分组成：存储实际数据元素的连续数据缓冲区，以及包含有关数据缓冲区信息（例如数据类型、形状）的元数据。为了提高性能，NumPy 在操作数组时通常使用视图而不是副本。数组的视图是一种通过更改数组的某些元数据而不更改实际数据缓冲区来查看数据的方式。数组的副本是数据缓冲区和元数据的复制。对数组视图所做的更改将反映在原始数组中。但是，对数组副本所做的更改不会影响原始数组。

NumPy 对于是创建视图还是副本有某些规则。当数组选择中的元素可以通过原始数组中的偏移量和步长来寻址时，将创建视图。以下代码块展示了视图的创建：

```python
m = np.array(range(1,7)).reshape((3,2))

print(m)
v1 = m[0:2,] # 这是一个视图
v1[0, 1] = -1
print(np.may_share_memory(v1, m))
print(m)

v2 = m[0:3:2,] # 这是一个视图
v2[0, 1] = -2
print(np.may_share_memory(v2, m))
print(m)
```

在上面的代码中，我们从数组中选择子集并对子集进行更改。我们使用 NumPy 函数 `may_share_memory` 来检查子集是否与原始数组共享内存。在 Spyder 中执行上述代码块，得到以下输出：

```
[[1 2]
 [3 4]
 [5 6]]
True
[[ 1 -1]
 [ 3  4]
 [ 5  6]]
True
[[ 1 -2]
 [ 3  4]
 [ 5  6]]
```

从输出中，我们看到创建了视图，并且对视图所做的更改反映在了原始数组中。在 NumPy 中，高级索引总是创建副本。以下代码块说明了这一点：

```python
m = np.array(range(1,7)).reshape((3,2))

print(m)
c1 = m[[0,2],:] # 这是一个副本
c1[0, 1] = -1
print(np.may_share_memory(v1, m))
print(m)
```

执行上述代码块会得到以下输出：

```
[[1 2]
 [3 4]
 [5 6]]
False
[[1 2]
 [3 4]
 [5 6]]
```

从输出中，我们看到对副本所做的更改并未改变原始数组。
此外，我们可以使用 **base** 属性来检查一个数组是另一个数组的视图还是副本。以下代码块说明了这一点：

```
m = np.array(range(1,7)).reshape((3,2))
v1 = m[0:2,]
c1 = m[[0,1],]
print(v1.base)
print(c1.base)
```

上述代码块的输出是

```
[1 2 3 4 5 6]
None
```

如果 **base** 属性为 None，则它是一个副本。

## 2.4 数组运算

我们可以对 NumPy 数组执行数值运算。例如，我们可以将第 1.4 节中描述的算术运算符应用于 NumPy 数组。所有运算都是逐元素进行的。以下代码块说明了这些运算在 NumPy 数组上的应用：

```
m1 = np.array(range(1,5)).reshape((2,2))
m2 = np.array(range(5,9)).reshape((2,2))

print(m1 + m2)
print(m1 - m2)
print(m1 * m2)
print(m1 / m2)
print(m1 ** m2)
print(m1 + 2)
print(m1 ** 2)
```

在 Spyder 中执行上述代码块会得到以下输出：

```
[[ 6  8]
 [10 12]]
[[-4 -4]
 [-4 -4]]
[[ 5 12]
 [21 32]]
[[0.2          0.33333333]
 [0.42857143 0.5        ]]
[[      1      64]
 [   2187  65536]]
[[3 4]
 [5 6]]
[[ 1  4]
 [ 9 16]]
```

如果两个数组具有相同的形状，那么对它们执行算术运算就很简单。如果两个数组具有不同的形状，只要大数组是小数组的倍数，仍然可以对它们应用运算。这就是 NumPy 的广播特性。以下代码块说明了这一特性：

```
m1 = np.array(range(1, 9)).reshape((2,4))
v1 = np.array(range(1, 5))

print(m1)
print(v1)
print(m1 + v1)
```

数组 v1 和数组 m1 具有不同的形状。然而，小数组会被重复以匹配大数组。上述代码块的输出是

```
[[1 2 3 4]
 [5 6 7 8]]
[1 2 3 4]
[[ 2  4  6  8]
 [ 6  8 10 12]]
```

## 2.5 函数

NumPy 提供了丰富的函数，可用于数组。这些函数包括数学函数、统计函数以及用于排序、搜索和计数的函数。在本节中，我们介绍 NumPy 提供的一些函数。有关 NumPy 提供的完整函数列表，请读者参考 NumPy API 参考文档 [https://numpy.org/](https://numpy.org/)。

NumPy 提供了生成随机数的函数，这对于统计建模和模拟非常重要。以下代码块展示了如何从不同的分布生成随机数：

```
rng = np.random.default_rng()

v1 = rng.random(10) # 从 [0,1) 上的均匀分布生成 10 个随机数
v2 = rng.standard_normal(10) # 从标准正态分布生成 10 个随机数
v3 = rng.integers(0, 100, 10) # 从 {0,1,...,99} 生成 10 个随机整数

print(v1)
print(v2)
print(v3)
```

这三个随机数生成函数在实践中很常用。第一个函数 `random` 生成均匀分布的随机数。第二个函数 `standard_normal` 从标准正态分布生成随机数，该分布的均值为零，标准差为一。第三个函数从区间 $[L, H)$ 生成随机整数。区间的下限是包含的，上限是不包含的。执行上述代码块的输出如下所示：

```
[0.90658443 0.99689331 0.22248615 0.06889595 0.09038821
 0.99628482]
[ 0.66239361  0.87383429  0.83905642  0.14733118]
[-0.7599299  -1.09448303  1.36601884 -1.98679173
 -0.19144456 -0.56262858
 -0.64179878 -0.88431171  0.24020192 -1.29943219]
[88 67 55 81 36 98 29 85 97 82]
```

请注意，当你再次运行上述代码块时，会看到不同的输出。为了重复随机数，我们需要为随机数生成器固定一个种子。

要为默认随机数生成器固定种子，我们可以如下调用函数：

```
rng = np.random.default_rng(seed=2024)
print(rng.random(5))
rng = np.random.default_rng(seed=2024)
print(rng.random(5))
```

在上面的代码中，我们在两次调用中设置了相同的随机数生成器种子。如果我们在 Spyder 中执行上述代码块，会看到以下输出：

```
[0.67583134 0.2143232  0.30945203 0.7994661  0.9958021 ]
[0.67583134 0.2143232  0.30945203 0.7994661  0.9958021 ]
```

从输出中，我们看到两次调用的输出是相同的。你应该能够通过执行上面给出的相同代码块来重复上述输出。

NumPy 提供了一些常用的统计函数。以下代码块说明了这些统计函数的使用：

```
rng = np.random.default_rng(seed=1)
y = rng.standard_normal(1000)
print("97.5% percentile:", np.percentile(y, 97.5))
print("0.975 quantile:", np.quantile(y, 0.975))
print("min:", np.min(y))
print("median:", np.median(y))
print("max:", np.max(y))
print("mean:", np.mean(y))
print("std:", np.std(y))
```

在上面的代码块中，我们生成了一个包含 1000 个来自标准正态分布的随机数的数组，并计算了汇总统计量。代码的输出如下：

```
97.5% percentile: 1.8609122904322217
0.975 quantile: 1.8609122904322217
min: -3.5488049709979372
median: -0.032839126821055185
max: 3.7516349672663583
mean: -0.05425322276336561
std: 0.9862611378496257
```

从输出中，我们看到如果提供正确的参数值，函数 `percentile` 和 `quantile` 会产生相同的结果。

NumPy 还提供了用于排序、搜索和计数的函数。例如，以下代码块展示了如何对数组元素进行排序和搜索：

```
rng = np.random.default_rng(seed=1)
y = rng.standard_normal(5)

print(y)
print(np.sort(y))
print(np.argsort(y))
```

**sort** 函数按升序对数组进行排序并返回排序后的数组。**argsort** 函数返回一个索引数组而不是值。上述代码块的输出是

```
[ 0.34558419  0.82161814  0.33043708 -1.30315723  0.90535587]
[-1.30315723  0.33043708  0.34558419  0.82161814  0.90535587]
[3 2 0 1 4]
```

如果我们只需要知道最大值、最小值及其索引，可以使用函数 `max`、`min`、`argmax` 和 `argmin`，如下所示：

```
rng = np.random.default_rng(seed=2)
y = rng.standard_normal(5)

print(y)
print(np.max(y))
print(np.argmax(y))
print(np.min(y))
print(np.argmin(y))
```

代码的输出是

```
[ 0.18905338 -0.52274844 -0.41306354 -2.44146738  1.79970738]
1.799707382720902
4
-2.4414673826398556
3
```

## 2.6 矩阵

矩阵是特殊的二维数组。NumPy 提供了许多用于矩阵计算的函数。可以通过对二维数组使用 `matrix` 函数来创建矩阵。以下代码块说明了 NumPy 数组和矩阵的区别：

```
m1 = np.array([1, 0.1, 0.1, 1]).reshape((2,2))
m2 = np.matrix(m1)

print(type(m1))
print(type(m2))
print(m1 * m1) # 逐元素乘法
print(m2 * m2) # 矩阵乘法
print(m1 @ m1) # 矩阵乘法
print(m2 @ m2) # 矩阵乘法
```

在 Spyder 中执行上述代码块会得到以下输出：

```
<class 'numpy.ndarray'>
<class 'numpy.matrix'>
[[1.  0.01]
 [0.01 1.  ]]
[[1.01 0.2 ]
 [0.2  1.01]]
[[1.01 0.2 ]
 [0.2  1.01]]
[[1.01 0.2 ]
 [0.2  1.01]]
```

从输出中，我们看到乘法运算符 * 对数组和矩阵的解释不同。然而，运算符 @ 对数组和矩阵都被解释为矩阵乘法。
以下代码块展示了一些矩阵函数的示例：

```
v = np.array(range(1,5))
m = v.reshape((2,2))

print("diag:", np.diag(m))
print("lower triangle:\n", np.tril(m))
print("upper triangle:\n", np.triu(m))
print("transpose:\n", np.transpose(m))
print("rank:", np.linalg.matrix_rank(m))
print("norm of v:", np.linalg.norm(v))
print("norm of m:", np.linalg.norm(m))
print("trace:", np.linalg.trace(m))
```

执行代码块会得到以下输出：

```
diag: [1 4]
lower triangle:
[[1 0]
 [3 4]]
upper triangle:
[[1 2]
 [0 4]]
transpose:
[[1 3]
 [2 4]]
rank: 2
norm of v: 5.477225575051661
norm of m: 1.4142135623730951
trace: 2
```

## 2.7 文件输入/输出

NumPy 提供了许多用于将数组保存到文件以及从文件加载数组的函数。特别是，这些文件可以是文本文件、二进制文件或压缩文件。

以下代码块展示了如何将数组保存到文本文件并从文本文件加载数组：

```python
rng = np.random.default_rng(seed=1)
dat = np.array(rng.standard_normal(10000)).reshape((1000,10))

np.savetxt("dat.csv", dat, fmt="%.8f", delimiter=",")
dat2 = np.loadtxt("dat.csv", dtype=float, delimiter=",")
print(np.linalg.norm(dat2-dat))
```

在上面的代码中，我们创建了一个随机的二维数组，它包含 1000 行和 10 列。调用 `savetxt` 函数将数组保存到文本文件。所有数字都四舍五入到八位小数。然后调用 `loadtxt` 函数从文件加载数组。在最后一行，计算原始数组与从文件加载的数组之间差值的范数。执行该代码块会得到以下输出：

```
2.863391613525999e-07
```

结果表明，从文件恢复的数组与原始数组几乎相同。

将大数组保存到文本文件可能并不理想，因为文件可能会很大。NumPy 提供了将数组保存到二进制文件的函数。以下代码块展示了如何将上述数组保存到二进制文件并从文件加载数组：

```python
np.save("dat.npy", dat)
dat3 = np.load("dat.npy")
print(np.linalg.norm(dat3-dat))
```

二进制文件具有 `.npy` 扩展名。执行上述代码块会得到以下输出：

```
0.0
```

结果表明，恢复的数组与原始数组完全相同。此外，二进制文件的大小小于文本文件。

## 2.8 代码优化

NumPy 数组比 Python 列表更快，原因如下。首先，NumPy 数组是同构数据结构。NumPy 数组包含相同数据类型的数据。其次，NumPy 数组中包含的数据存储在连续的内存块中。第三，大多数 NumPy 操作是用 C 语言编写并编译的。由于 Python 是一种脚本语言，仍然有策略可以提高 NumPy 代码的性能。

第一个策略是使用向量化代替循环。为了说明这一点，让我们考虑计算以下求和：

$$\sum_{i=1}^{1000000} \frac{1}{\sqrt{i}}$$

我们可以使用循环或 NumPy 提供的 `sum` 函数来计算求和。以下代码块展示了两种方法的性能：

```python
import timeit

mysetup = "from math import sqrt"
mycode = '''
dSum = 0
for i in range(1,1000001):
    dSum += 1/sqrt(i)
'''
print(timeit.timeit(setup=mysetup, stmt=mycode, number=100))

mysetup2 = "import numpy as np"
mycode2 = '''
dSum = np.sum(np.reciprocal(np.sqrt(np.r_[1:1000001])))
'''
print(timeit.timeit(setup=mysetup2, stmt=mycode2, number=100))
```

在上面的代码中，我们使用 Python 包 `timeit` 来测量两种方法的执行时间。在 Spyder 中执行上述代码块，我们看到以下输出：

```
29.838358900044113
2.259695300133899
```

从结果中，我们看到循环计算 100 次求和大约需要 29.84 秒。对于使用向量化的第二种方法，计算 100 次求和仅需约 2.26 秒。向量化方法比循环快得多。

第二个策略是使用 NumPy 的广播特性。广播特性允许对不同形状的数组执行数值运算。NumPy 的广播规则基于比较两个数组的形状。设 $(a_1, a_2, \dots, a_m)$ 和 $(b_1, b_2, \dots, b_n)$ 是两个数组的形状。当两个数组具有相同的维度数（即 $n = m$）时，如果对于所有 $j = 1, 2, \dots, n$，$b_j = a_j$ 或 $\min\{a_j, b_j\} = 1$，则两个数组是可广播的。换句话说，如果两个维度相等或其中一个为 1，则它们是兼容的。当两个数组具有不同的维度数（即 $n \neq m$）时，较小数组的缺失维度将按以下方式假定为 1。假设 $m < n$。那么形状 $(a_1, a_2, \dots, a_m)$ 将被扩展为

$$\underbrace{(1, \dots, 1}_{n-m}, a_1, a_2, \dots, a_m),$$

其大小为 $n$。然后将应用上述规则。也就是说，如果对于所有 $j = n, n-1, \dots, n-m+1$，$b_j = a_{j-n+m}$ 或 $\min\{b_j, a_{j-n+m}\} = 1$，则两个数组是可广播的。

NumPy 的广播规则与 R 的不同。例如，在 NumPy 中，我们不能将数组 $[1, 2, 3, 4]$ 和 $[1, 2]$ 相加。然而，在 R 中我们可以将它们相加。

以下代码块说明了 NumPy 的广播特性：

```python
a1 = np.array(range(1,9)).reshape((2,2,2))
a2 = np.array(range(1,5)).reshape((2,2))

print(a1)
print(a2)
print(a1+a2)
```

上述代码的输出是

```
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
[[1 2]
 [3 4]]
[[[ 2  4]
  [ 6  8]]

 [[ 6  8]
  [10 12]]]
```

## 2.9 总结

NumPy 是 Python 进行科学计算的基础包，广泛应用于机器学习和数据科学领域。在本章中，我们介绍了 NumPy 包，包括数组创建、数组索引和切片以及数组操作。有关 NumPy 的更多信息，请读者参阅 NumPy 的 API 参考和 [172]。

# 3 Pandas 库

Pandas 库是一个流行的 Python 库，建立在 NumPy 之上，旨在处理表格数据。在本章中，我们介绍 Pandas 的数据结构和一些用于操作数据的函数。

## 3.1 Pandas Series

Pandas 提供了两种基本数据结构：Series 和 DataFrame。Series 是一个一维带标签的数组，可以保存任何类型的数据。DataFrame 是一个二维数组，看起来像一个带有行和列的表格。在本节中，我们介绍第一种数据结构。

要创建 Series，我们使用 Pandas 中提供的 `Series` 函数。以下代码展示了如何创建 Series：

```python
import pandas as pd
import numpy as np

s1 = pd.Series([3.14, "str", True, np.array([1,2]), np.nan])
print(s1)
```

上面代码中创建的 Series 包含五个具有不同数据类型的元素。在 Spyder 中执行上述代码会得到以下输出：

```
0        3.14
1         str
2        True
3    [1, 2]
4         NaN
dtype: object
```

Series 中元素的默认索引从 0 开始。

我们可以在创建 Series 时提供索引。例如，我们可以如下为 Series 提供索引：

```python
s2 = pd.Series([3.14, "str", True, np.array([1,2]), np.nan], index=["a", "b", "c", "d", "e"])
print(s2)
```

执行上述代码会得到以下输出：

```
a          3.14
b           str
c          True
d    [1, 2]
e           NaN
dtype: object
```

Series 可以从字典创建。以下代码展示了这种方法：

```python
s3 = pd.Series({0: 3.14, 1: "str", 2: True, 3: np.array([1,2]), 4: np.nan})
print(s3)
```

上述代码的输出是

```
0          3.14
1           str
2          True
3    [1, 2]
4           NaN
dtype: object
```

Series 的值和索引可以通过属性 `values` 和 `index` 分别访问。以下代码展示了这两个属性的用法：

```python
s1.values
s1.index
```

在 Spyder 中逐行执行上述代码会得到以下输出：

```
In [665]: s1.values
Out[665]: array([3.14, 'str', True, array([1, 2]), nan],
         dtype=object)
In [666]: s1.index
Out[666]: RangeIndex(start=0, stop=5, step=1)
```

选择 Series 的元素可以通过使用索引和用于列表的切片方法（参见表 1.2）来完成。如果 Series 的索引是从 0 开始的连续整数，那么我们可以使用 Series 的切片方法

## 3.2 Pandas 数据框

在 Pandas 中，数据框是一种二维数据结构，其行和列都具有索引和标签。Pandas 数据框比 R 语言中的数据框更为通用。在 R 中，数据框的一列包含相同类型的数据。而在 Pandas 中，数据框的一列可以包含不同类型的数据。

数据框可以通过多种方式创建。它可以由集合字典（例如，Series、NumPy 一维数组、列表）和 NumPy 二维数组创建。以下代码展示了如何从 Series 字典创建数据框：

```python
dic = {
    "V1": pd.Series([1, 2, 3], index=["r1", "r2", "r3"]),
    "V2": pd.Series(["str", [0, 1], np.nan], index=["r1", "r2", "r3"])
}
df = pd.DataFrame(dic)
print(df)
```

执行上述代码块将得到以下输出：

| | V1 | V2 |
|---|---|---|
| r1 | 1 | str |
| r2 | 2 | [0, 1] |
| r3 | 3 | NaN |

生成的数据框的行索引是输入字典中各 Series 索引的并集。在上面的例子中，字典中的 Series 具有相同的索引。以下代码展示了当 Series 具有不同索引时的情况：

```python
dic2 = {
    "V1": pd.Series([1, 2, 3], index=["r1", "r2", "r3"]),
    "V2": pd.Series(["str", [0, 1], np.nan], index=["r4", "r5", "r6"])
}
df2 = pd.DataFrame(dic2)
print(df2)
```

执行上述代码块将得到以下输出：

| | V1 | V2 |
|---|---|---|
| r1 | 1.0 | NaN |
| r2 | 2.0 | NaN |
| r3 | 3.0 | NaN |
| r4 | NaN | str |
| r5 | NaN | [0, 1] |
| r6 | NaN | NaN |

从输出中我们可以看到，当 Series 不具有某些索引时，数据框会使用缺失值进行填充。

以下代码块展示了如何从 NumPy 二维数组创建数据框：

```python
dat = np.array(range(1,9)).reshape((4,2))
rownames = ["r1", "r2", "r3", "r4"]
colnames = ["V1", "V2"]
df3 = pd.DataFrame(dat, index=rownames, columns=colnames)
print(df3)
```

上述代码块的输出为：

```
    V1  V2
r1   1   2
r2   3   4
r3   5   6
r4   7   8
```

在上面的例子中，行标签通过 `index` 参数设置，列标签通过 `columns` 参数设置。列标签和行标签可以通过 `columns` 和 `index` 属性分别访问。以下代码展示了如何获取 `df3` 的这些标签：

```python
print(df3.columns)
print(df3.index)
```

执行上述代码将得到以下输出：

```
Index(['V1', 'V2'], dtype='object')
Index(['r1', 'r2', 'r3', 'r4'], dtype='object')
```

访问数据框的元素可以通过显式索引或隐式索引来完成。以下代码块说明了如何从数据框中选择元素：

```python
print(df3["V1"]) # 获取 V1 列
print(df3[["V1", "V1"]]) # 获取两次 V1 列
print(df3.loc[["r1", "r3"], "V2"]) # 通过显式索引获取指定的行和列
print(df3.iloc[[0,2], 1]) # 通过隐式索引获取指定的行和列
```

在 Spyder 中执行上述代码块将得到以下输出：

```
r1    1
r2    3
r3    5
r4    7
Name: V1, dtype: int64
```

```
    V1  V1
r1   1   1
r2   3   3
r3   5   5
r4   7   7
```

```
r1    2
r3    6
Name: V2, dtype: int64
```

```
r1    2
r3    6
Name: V2, dtype: int64
```

元素也可以根据某些条件进行选择。例如，以下代码展示了如何按条件选择元素：

```python
print(df3[df3["V1"] > 3])
print(df3[df3.V1 > 3])
```

执行上述代码的输出为：

```
    V1  V2
r3   5   6
r4   7   8
```

```
    V1  V2
r3   5   6
r4   7   8
```

## 3.3 视图与副本

由于 Pandas 数据结构依赖于 NumPy 数组，对 Pandas Series 和数据框的操作可能返回原始数据的视图而非副本（参见第 2.3 节）。然而，在创建视图方面，NumPy 比 Pandas 更具一致性和可预测性。在 NumPy 中，对视图的更改会反映在原始数组中。而在 Pandas 中，对视图的更改可能并不总是反映在原始数据中。

为了解决创建视图时的不可预测行为，Pandas 自 1.5 版本起提供了写时复制机制。以下代码块说明了当此功能关闭时的情况：

```python
pd.set_option("mode.copy_on_write", False)

m = pd.DataFrame({"a": range(1, 4), "b": range(4, 7)})

print(m)
v1 = m.iloc[0:2, ]
print(v1._is_view)
print(v1._is_copy)
v1.iloc[0,1] = -1
print(m)
```

执行上述代码块将得到以下输出：

```
   a  b
0  1  4
1  2  5
2  3  6
```

```
True
<weakref at 0x000002936B843C40; to 'DataFrame' at 0x00000293687D44D0>
```

```
   a  b
0  1 -1
1  2  5
2  3  6
```

```
C:\Users\gjgan\AppData\Local\Temp\ipykernel_21832\3244611799.py:9: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  v1.iloc[0,1] = -1
```

从输出中我们可以看到，`v1` 是一个视图。更改视图也更改了原始数据 `m`。然而，Pandas 抛出了警告 `SettingWithCopyWarning`。为了修复这个警告，我们可以将写时复制功能设置为开启。以下代码块说明了这种情况：

```python
pd.set_option("mode.copy_on_write", True)

m = pd.DataFrame({"a": range(1, 4), "b": range(4, 7)})

print(m)
v1 = m.iloc[0:2, ]
print(v1._is_view)
print(v1._is_copy)
v1.iloc[0,1] = -1
print(v1._is_view)
print(v1._is_copy)
print(m)
```

执行上述代码块会得到以下输出：

```
       a  b
0   1  4
1   2  5
2   3  6
True
<weakref at 0x000002936B843290; to 'DataFrame' at 0x00000293687D6150>
False
<weakref at 0x000002936B843290; to 'DataFrame' at 0x00000293687D6150>
       a  b
0   1  4
1   2  5
2   3  6
```

从输出中，我们看到 `v1` 是原始数据的一个视图。在对 `v1` 进行修改后，`v1` 被转换成了一个副本。原始数据未受影响。当写时复制特性被设置为 `true` 时，警告 `SettingWithCopyWarning` 未被触发。

## 3.4 数据操作

Pandas 提供了许多用于操作数据框的函数。在本节中，我们介绍一些常用的数据操作函数。

在介绍数据操作函数之前，让我们先使用 Python 包 `ucimlrepo` 从 UCI 机器学习库加载一个数据集。该包在第 1.1 节的 conda 环境中已安装。以下代码用于加载 auto MPG 数据集 [211]：

```python
from ucimlrepo import fetch_ucirepo

auto_mpg = fetch_ucirepo(id=9)

X = auto_mpg.data.features
y = auto_mpg.data.targets

print(type(X))
print(X.columns)
print(X.iloc[:,0:4])
print(y)
```

执行上述代码块会加载 auto MPG 数据集并给出以下输出：

```
<class 'pandas.core.frame.DataFrame'>
Index(['displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration', 'model_year', 'origin'], dtype='object')
  displacement  cylinders  horsepower  weight
0         307.0          8       130.0    3504
1         350.0          8       165.0    3693
2         318.0          8       150.0    3436
3         304.0          8       150.0    3433
4         302.0          8       140.0    3449
..          ...        ...         ...     ...
393       140.0          4        86.0    2790
394        97.0          4        52.0    2130
395       135.0          4        84.0    2295
396       120.0          4        79.0    2625
397       119.0          4        82.0    2720

[398 rows x 4 columns]
        mpg
0      18.0
1      15.0
2      18.0
3      16.0
4      17.0
..      ...
393    27.0
394    44.0
395    32.0
396    28.0
397    31.0

[398 rows x 1 columns]
```

auto MPG 数据集有七个特征，包含 398 条记录。特征保存在 Pandas 数据框 `X` 中，目标保存在 Pandas 数据框 `y` 中。

要显示该数据集的一些摘要统计信息并检查其是否包含缺失值，我们可以使用以下代码：

```python
print(X.describe())
print(X.isna().sum())
```

执行上述代码会得到以下输出：

```
  displacement  cylinders  ...  model_year
count   398.000000  398.000000  ...  398.000000
mean    193.425879    5.454774  ...   76.010050
std      104.269838  1.701004  ...  3.697627
min       68.000000  3.000000  ...  70.000000
25%      104.250000  4.000000  ...  73.000000
50%      148.500000  4.000000  ...  76.000000
75%      262.000000  8.000000  ...  79.000000
max      455.000000  8.000000  ...  82.000000

[8 rows x 7 columns]
displacement    0
cylinders       0
horsepower      6
weight          0
acceleration    0
model_year      0
origin          0
dtype: int64
```

从输出中，我们看到特征 `horsepower` 包含 6 个缺失值。

Pandas 提供了多种向数据框添加或删除列的方法。以下代码块展示了添加或删除列的不同方式：

```python
X1 = X.copy()
print(X1.columns)
X1["mpg"] = y # 在末尾添加一列
print(X1.columns)
X1.pop("mpg") # 删除一列
print(X1.columns)
X1.insert(0, "mpg", y) # 在第一列之前插入一列
print(X1.columns)
del X1["mpg"] # 删除一列
print(X1.columns)
```

在上面的代码中，我们在执行各种操作之前先复制了数据框。执行上述代码块会得到以下输出：

```
Index(['displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration',
       'model_year', 'origin'],
      dtype='object')
Index(['displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration',
       'model_year', 'origin', 'mpg'],
      dtype='object')
Index(['displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration',
       'model_year', 'origin'],
      dtype='object')
Index(['mpg', 'displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration', 'model_year', 'origin'],
      dtype='object')
Index(['displacement', 'cylinders', 'horsepower', 'weight',
       'acceleration',
       'model_year', 'origin'],
      dtype='object')
```

上述输出显示了添加或删除列后列的变化。
要从现有列创建新列，我们可以使用 `assign` 函数，以下代码进行了说明：

```python
X1 = X.assign(displacement2=np.sqrt(X1["displacement"]))
print(X1.head())
```

`assign` 函数总是返回数据的副本。执行上述代码块会得到以下输出：

| | displacement | cylinders | horsepower | ... | model_year | origin | displacement2 |
|---|---|---|---|---|---|---|---|
| 0 | 307.0 | 8 | 130.0 | ... | 70 | 1 | 17.521415 |
| 1 | 350.0 | 8 | 165.0 | ... | 70 | 1 | 18.708287 |
| 2 | 318.0 | 8 | 150.0 | ... | 70 | 1 | 17.832555 |
| 3 | 304.0 | 8 | 150.0 | ... | 70 | 1 | 17.435596 |
| 4 | 302.0 | 8 | 140.0 | ... | 70 | 1 | 17.378147 |

[5 rows x 8 columns]

我们也可以向数据框添加行和删除行。以下代码块说明了如何添加和删除行：

```python
n, d = X.shape
r = pd.DataFrame(np.array([X.iloc[np.random.randint(0, n), j] for j in range(d)]).reshape((1,d)), columns=X.columns)
X1 = X._append(r) # 添加一行
X1.loc[len(X1)] = r.values[0] # 添加一行
X1 = pd.concat([X1, r]) # 添加一行
print(X1.index)
X2 = X1.reset_index()
print(X2.index)

X3 = X2.drop([398, 399, 400]) # 删除行
print(X3.tail())
```

在上面的代码中，我们通过随机选择列的值来创建一行。使用了三种不同的方法向数据框添加一行。一旦向数据框添加了行，我们通常需要重置索引，以使索引唯一。执行上述代码块会得到以下输出：

```
Index([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,
       ...
     391, 392, 393, 394, 395, 396, 397,   0, 399,   0],
     dtype='int64', length=401)
RangeIndex(start=0, stop=401, step=1)
     index  displacement  cylinders  ...  acceleration  model_year  origin
393    393         140.0        4.0  ...          15.6        82.0     1.0
394    394          97.0        4.0  ...          24.6        82.0     2.0
395    395         135.0        4.0  ...          11.6        82.0     1.0
396    396         120.0        4.0  ...          18.6        82.0     1.0
397    397         119.0        4.0  ...          19.4        82.0     1.0

[5 rows x 8 columns]
```

`reset_index` 函数不会修改原始数据。相反，它返回数据的副本，并将旧索引作为一列。

真实数据通常包含缺失值。以下代码块展示了如何从数据框中获取包含缺失值的行：

```python
X4 = X[X.isnull().any(axis=1)]
print(X4)
```

执行上述代码的输出是

```
    displacement  cylinders  horsepower  ...  acceleration
32          98.0          4         NaN  ...          19.0
126        200.0          6         NaN  ...          17.0
330         85.0          4         NaN  ...          17.3
336        140.0          4         NaN  ...          14.3
354        100.0          4         NaN  ...          15.8
374        151.0          4         NaN  ...          20.5

[6 rows x 7 columns]
```

要填充缺失值，我们可以使用 `fillna` 函数。例如，我们可以使用以下代码将缺失值填充为零：

```python
X5 = X.fillna(0)
print(X5.isna().sum())
```

执行上述代码会得到以下输出：

```
displacement    0
cylinders       0
horsepower      0
weight          0
acceleration    0
model_year      0
origin          0
dtype: int64
```

## 3.5 文件 IO

Pandas 提供了许多用于将数据写入各种来源（如文本文件、二进制文件和数据库）以及从这些来源读取数据的函数。在本节中，我们仅说明如何将数据框写入文本文件以及从文本文件读取数据。

设 `X` 和 `y` 为上一节中 auto MPG 数据集数据框的特征和目标。要将特征和目标一起写入 CSV 文件，我们可以按如下方式进行：

## 3.6 总结

Pandas 是一个用于处理表格数据的重要 Python 包。在本章中，我们简要介绍了 Pandas 包。特别是，我们介绍了 Pandas 的数据结构以及如何操作这些数据结构。有关 Pandas 提供的函数的完整参考，请读者参阅该包的网站 https://pandas.pydata.org。

## 4 Matplotlib 库

Matplotlib 库是一个用于创建可视化的综合性 Python 库。它建立在 NumPy 之上，可用于创建静态、动画和交互式可视化。在本章中，我们将简要介绍 Matplotlib 库。

### 4.1 概述

在 Matplotlib 中，创建一个图形涉及操作以下对象：一个 `Figure` 对象、`Axes` 对象、`Axis` 对象和 `Artist` 对象。图 4.1 展示了 Matplotlib 部分类的层次结构图。`Figure` 对象是其他对象的顶层容器。然而，`Figure` 对象本身也是一个 `Artist` 对象。事实上，Matplotlib 中几乎所有的对象都是 `Artist` 对象。

![](img/ab21f79495ffaae41f225e932548e301_78_0.png)

图 4.1：Matplotlib 部分类的层次结构图。

`Axes` 对象用于配置绘图区域，并包含两个或三个 `Axis` 对象。`Axis` 对象用于指定 `Axes` 对象中数据的刻度、刻度标签和比例尺。图形的大部分配置都是通过使用 `Axes` 类的方法来完成的。

Matplotlib 绘图函数的输入是 NumPy 数组或可以通过 NumPy 函数 `asarray` 转换为 NumPy 数组的对象。

Pandas 数据对象和 NumPy 矩阵可能不适用于 Matplotlib。这些数据对象在绘图前需要转换为 NumPy 数组。

Matplotlib 支持以下两种主要的编码风格：

**面向对象风格** 这种编码风格显式地创建 **Figure** 对象和 **Axes** 对象，并通过使用定义在它们上的方法来控制它们。

**Matlab 风格** 这种编码风格类似于在 Matlab 中绘制图形，Matlab 是一款专有的科学计算软件。这种风格依赖于 **pyplot** 模块中的函数来自动创建和管理图形。

以下代码块说明了这两种编码风格：

```python
import numpy as np
import matplotlib.pyplot as plt

t = np.arange(1, 101)
y = np.cumsum(np.random.standard_normal(100))

# OO style
fig, ax = plt.subplots(figsize=(5, 3))
ax.plot(t, y, color="black")
ax.set_xlabel('t')
ax.set_ylabel('y')
ax.set_title("Random walk")

# Matlab style
plt.figure(figsize=(5, 3))
plt.plot(t, y, color="black")
plt.xlabel('t')
plt.ylabel('y')
plt.title("Random walk")
```

在上面的代码中，我们首先导入 NumPy 包和 Matplotlib 包。然后我们使用 NumPy 函数生成一个时间步长序列和一个随机游走。在面向对象风格中，**subplots** 函数用于创建一个 **Figure** 对象和一个 **Axes** 对象。然后操作 **Axes** 对象来显示数据。在 Matlab 风格中，使用 **pyplot** 模块中的函数来创建绘图。这两种风格将创建完全相同的图形，如 **图 4.2** 所示。

这两种编码风格的差异已在 Matplotlib 的文档中记录，该文档可在 https://matplotlib.org/ 获取。对于创建简单的图形，两种编码风格都可以使用。对于涉及许多对象的复杂图形，面向对象风格优于 Matlab 风格，因为前者允许轻松引用绘图对象。在本书中，我们将使用面向对象风格来绘制图形。

![](img/ab21f79495ffaae41f225e932548e301_80_0.png)

图 4.2：由 Matplotlib 创建的一个简单随机游走。

### 4.2 基本绘图

在本节中，我们将说明如何使用 Matplotlib 创建基本图形，如散点图、箱线图和直方图。

散点图用于绘制一对两个变量。它用于检查两个变量之间的关系。在 Matplotlib 中，我们可以使用 scatter 函数来创建散点图。以下代码块说明了如何在 Matplotlib 中创建散点图：

```python
from ucimlrepo import fetch_ucirepo

auto_mpg = fetch_ucirepo(id=9)

X = auto_mpg.data.features
y = auto_mpg.data.targets

fig1, ax1 = plt.subplots(figsize=(4, 3))
ax1.scatter(X["cylinders"], y, color="black", s=8)
ax1.set_xlabel('Cylinders')
ax1.set_ylabel('mpg')

fig2, ax2 = plt.subplots(figsize=(4, 3))
ax2.scatter(X["horsepower"], y, color="black", s=8)
ax2.set_xlabel('Horse power')
ax2.set_ylabel('mpg')
```

在上面的代码中，我们首先从 UCI 机器学习库获取汽车 MPG 数据集。然后我们创建变量 **cylinders** 和 **mpg** 之间的散点图。之后，我们创建变量 **horsepower** 和 **mpg** 之间的散点图。scatter 函数中使用的参数 s=8 指定了点的大小。结果散点图如图 4.3 所示。

![](img/ab21f79495ffaae41f225e932548e301_81_0.png)

直方图用于显示数值变量的分布。它通过将数据分成指定数量的箱，并显示落入每个箱中的数据的频率（以计数或百分比形式）来创建。以下代码块说明了如何在 Matplotlib 中创建直方图：

```python
from matplotlib.ticker import PercentFormatter

fig3, ax3 = plt.subplots(figsize=(4, 3))
ax3.hist(X["displacement"], bins=50, color="black")

fig4, ax4 = plt.subplots(figsize=(4, 3))
ax4.hist(y, bins=50, color="black", density=True)
ax4.yaxis.set_major_formatter(PercentFormatter(xmax=1))
```

上面的代码创建了两个直方图。在第一个直方图中，垂直轴显示计数。在第二个直方图中，垂直轴显示百分比。第二个直方图垂直轴的刻度标签由 ticker 模块中的 PercentFormatter 函数格式化。生成的直方图如图 4.4 所示。

与直方图类似，箱线图也用于显示定量变量的分布。箱线图显示数据的四分位距，并显示最小值和最大值。在 Matplotlib 中，boxplot 函数用于创建箱线图。以下代码块创建了两个箱线图：

![](img/ab21f79495ffaae41f225e932548e301_82_0.png)

图 4.4：两个直方图。

```python
fig5, ax5 = plt.subplots(figsize=(4, 3))
ax5.boxplot(X["displacement"], patch_artist=True,
            boxprops=dict(color='black', facecolor='white'),
            whiskerprops=dict(color='black'),
            capprops=dict(color='black'),
            medianprops=dict(color='black'),
            flierprops=dict(marker='o', color='black', markersize=5))
ax5.set_title("Displacement")

fig6, ax6 = plt.subplots(figsize=(4, 3))
ax6.boxplot(y, patch_artist=True,
            boxprops=dict(color='black', facecolor='white'),
            whiskerprops=dict(color='black'),
            capprops=dict(color='black'),
            medianprops=dict(color='black'),
            flierprops=dict(marker='o', color='black', markersize=5))
ax6.set_title("mpg")
```

在上面的代码中，我们为汽车 MPG 数据集的两个变量创建了箱线图。箱线图的所有组件都可以自定义。生成的箱线图如图 4.5 所示。

## 4.3 子图

子图是指在同一图形中显示的多个图表。在 Matplotlib 中创建子图非常简单。以下代码块展示了如何在 Matplotlib 中创建子图：

```python
iris = fetch_ucirepo(id=53)

X = iris.data.features
y = iris.data.targets

varnames = list(X.columns)
fig7, ax7 = plt.subplots(3,2, figsize=(6,9))
fig7.tight_layout()
nCount = 0;
for i in range(3):
    for j in range(i+1, 4):
        rowInd = nCount // 2
        colInd = nCount - 2*rowInd
        nCount += 1
        ax7[rowInd][colInd].scatter(X[varnames[i]], X[varnames[j]], color='black', s=5)
        ax7[rowInd][colInd].set_xlabel(varnames[i])
        ax7[rowInd][colInd].set_ylabel(varnames[j])
```

在上述代码中，我们首先加载了在 UCI 机器学习仓库中 ID 为 53 的鸢尾花数据集。然后我们创建了一个包含 3 个子图的图形。接着，我们使用嵌套的 for 循环为这些子图添加散点图。`tight_layout` 函数用于自动调整子图之间的间距，以防止重叠。生成的图形如图 4.6 所示。

![](img/ab21f79495ffaae41f225e932548e301_84_0.png)

图 4.6：鸢尾花数据集的散点图。

## 4.4 文件输入/输出

Matplotlib 提供了将图表保存到文件的功能。当在服务器上执行 Python 代码时，此功能非常有用。以下代码展示了如何将图形保存为 PDF 文件：

```
fig7.savefig("iris.pdf", bbox_inches='tight')
```

在上述代码中，对象 `fig7` 是在上一节中创建的图形对象。执行上述代码行将在工作目录中生成一个 PDF 文件。除了 PDF 文件，Matplotlib 还可以将图形保存为其他文件格式。

## 4.5 总结

在本章中，我们简要介绍了 Matplotlib 包，这是一个用于数据可视化的重要 Python 包。我们介绍了一些用于创建基本图表和子图的函数。Matplotlib 支持许多其他类型的图表。有关完整指南，请读者参阅该包的文档：[https://matplotlib.org/](https://matplotlib.org/)。

# 第二部分

# Python 中的数据聚类

# 5 数据聚类简介

数据聚类是一种基本的数据挖掘技术，它将相似的数据点分组在一起，从而能够发现模式、识别趋势并促进数据驱动的决策。在本章中，我们简要介绍数据聚类的关键概念和方法。

## 5.1 聚类的历史

数据聚类，或称聚类分析，是指将一组对象划分为若干簇的过程，这些簇是同质的组，组间隔离而组内紧密。数据聚类在 20 世纪 60 年代成为一个主要的研究课题，平方和准则被用于开发聚类算法。$k$-均值算法是一种基于平方和准则的聚类算法，已由多位研究人员以不同形式和不同假设提出。

平方和准则有两个版本 [28, 29]：离散版本和连续版本。令 $X = \{\mathbf{x}_1, \mathbf{x}_2, \ldots, \mathbf{x}_n\}$ 表示 $d$ 维空间中的 $n$ 个数据点。令 $k$ 表示期望的簇数。平方和准则的离散版本表述如下：

$$L(Z) = \sum_{l=1}^{k} \sum_{\mathbf{x} \in C_l} \|\mathbf{x} - \mathbf{z}_l\|^2, \quad (5.1)$$

其中 $\mathcal{C} = \{C_1, C_2, \ldots, C_k\}$ 是簇的集合，$Z = \{\mathbf{z}_1, \mathbf{z}_2, \ldots, \mathbf{z}_k\}$ 是簇中心的集合，$\mathbf{z}_l$ 是第 $l$ 个簇的中心（也称为质心或原型）。这里 $\|\cdot\|$ 表示 $L^2$ 范数或欧几里得距离，定义为：

$$\|\mathbf{x} - \mathbf{y}\| = \sqrt{\sum_{j=1}^{d} (x_j - y_j)^2}, \quad (5.2)$$

其中 **x** 和 **y** 代表两个数据点。

平方和准则的连续版本表述如下 [29]：

$$L(\mathcal{C}) = \sum_{l=1}^{k} \int_{C_l} \|\mathbf{x} - E[\mathbf{X}|\mathbf{X} \in C_l]\|^2 \mathrm{d} P(\mathbf{x}), \quad (5.3)$$

其中 $\mathbf{X}$ 是在 $\mathbb{R}^d$ 中具有分布 $P$ 的随机向量，$\mathcal{C} = \{C_1, C_2, \ldots, C_k\}$ 是 $\mathbb{R}^d$ 的一个划分。然而，在连续平方和准则下计算簇中心可能在计算上具有挑战性。

已经提出了许多方法来最小化离散准则。这些方法可分为两类：精确最小化和近似最小化。精确最小化的方法包括整数规划 [212, 245]、动态规划 [19, 150]、分支定界法 [188] 和割平面法 [114]。精确最小化方法对于大规模聚类问题不切实际。近似最小化方法已被开发出来以处理大规模聚类问题。近似方法包括传统启发式算法（例如 $k$-均值）和元启发式算法（例如模拟退火、禁忌搜索、遗传算法）。

在 20 世纪 50 年代，几位研究人员研究了使用平方和准则进行聚类 [47, 50, 51, 80, 236]。Dalenius 和 Gurney [51, 50] 是最早在连续平方和准则下表述聚类问题的人之一，尽管他们没有使用 $k$-均值算法来进行最小化。Cox [47] 将分组的平均损失定义如下：

$$L = \frac{E\left[(Y - E[Y])^2\right]}{\sigma^2} = \frac{1}{\sigma^2} \sum_{l=1}^{k} p_l E\left[(Y - \xi_l)^2 | Y \in C_l\right]$$
$$= 1 - \frac{1}{\sigma^2} \sum_{l=1}^{k} p_l (\xi_l - E[Y])^2, \quad (5.4)$$

其中 $Y$ 是标准差为 $\sigma$ 的随机变量，$k$ 表示组数，$C_l$ 是第 $l$ 组，$\xi_l$ 是 $C_l$ 中所有观测值的均值，$p_l$ 是观测值落入 $C_l$ 的概率。Cox [47] 还考虑了 $X$ 服从正态分布的特殊情况。对于 $k = 3$，三组分别为 $(-\infty, -y)$、$(-y, y)$ 和 $(y, \infty)$，其中 $y$ 的选择使得平均损失最小化。在这种情况下，平均损失为

$$L = 1 - \frac{2\varphi(y)^2}{\Phi(-y)},$$

其中 $\varphi(\cdot)$ 和 $\Phi(\cdot)$ 分别是标准正态分布的概率密度函数和累积分布函数。当 $y = 0.612$ 时，平均损失达到最小值。

Fisher [80] 研究了离散平方和准则下的聚类问题。特别是，Fisher [80] 提出了一个实用的程序来对一组任意数字进行分组，使得组内方差最小化。给定 $n$ 个数字 $x_1, x_2, \ldots, x_n$。对于 $i = 1, 2, \ldots, n$，第 $i$ 个数字与一个权重 $w_i$ 相关联。将这 $n$ 个数字划分为 $k$ 组的组内方差定义为

$$D = \sum_{i=1}^{n} w_i(x_i - z_{\gamma(i)})^2, \tag{5.5}$$

其中 $z_l$ 表示第 $l$ 组中数字的加权算术平均值，$\gamma(i)$ 表示 $x_i$ 被分配到的组的索引。Fisher [80] 表明，在所有可能的划分中，只需要考虑连续划分。连续划分是指对于任何满足 $x_i < x_j < x_s$ 的数字 $x_i, x_j$ 和 $x_s$，如果 $x_i$ 和 $x_s$ 属于同一组，那么 $x_j$ 也必须属于该组。

关于 $k$-均值算法的起源，Steinley [237] 指出 Sebestyen [228] 和 MacQueen [174] 独立地将其开发为最小化平方和准则的策略。Bock [29] 指出，Steinhaus [236] 最早在多维情况下明确提出了连续 $k$-均值算法，Forgy [83] 最早提出了离散 $k$-均值算法，而 MacQueen [174] 最早使用了“$k$-均值算法”这个名称。除了提出连续版本的 $k$-均值算法外，Steinhaus [236] 还讨论了解的存在性和唯一性。Forgy [83] 发表了他于 1965 年 4 月 29 日至 5 月 1 日在佛罗里达州立大学举行的 ENAR（北美东部地区）春季会议上演讲的摘要。摘要中未包含 $k$-均值算法。然而，Anderberg [10, p161] 和 MacQueen [174, p294] 描述了 Forgy 演讲的细节。此外，Lloyd 在 1957 年研究了 $\mathbb{R}^1$ 中的连续平方和准则，并提出了一维版本的 $k$-均值算法。该算法直到 1982 年才在期刊上发表（见 [170]）。

自 20 世纪 60 年代提出 $k$-均值算法以来，数据聚类已成为一个日益流行的研究课题。图 5.1 显示了 1976 年至 2024 年间与数据聚类相关的出版物数量。这些出版物的标题或摘要中包含关键词“数据聚类”。实际上，出版物数量应远多于图中所示，因为只统计了数字化的出版物。从图中我们可以看到，在过去 50 年中，与数据聚类相关的出版物呈现出指数增长的趋势。

## 5.2 数据聚类过程

典型的聚类过程包括以下五个步骤 [144]：

- (a) 模式表示；
- (b) 相异性度量定义；

## 5.2 聚类过程

聚类过程通常包括以下步骤：
- (a) 模式表示；
- (b) 模式表示；
- (c) 聚类；
- (d) 数据抽象；
- (e) 输出评估。

在模式表示步骤中，需要确定属性的数量和类型。如果需要，还会在此步骤中进行特征选择（识别原始属性中最有效的子集用于聚类的过程）和特征提取（将原始属性转换为新属性的过程）。

在相异度度量定义步骤中，需要定义适合数据域的距离度量。数据聚类中已经开发并使用了多种距离度量[90]。其中最常见的，例如，是欧几里得距离。

在聚类步骤中，使用聚类算法将一组记录分组为若干有意义的簇。聚类可以是硬聚类，其中每条记录属于且仅属于一个簇；也可以是模糊聚类，其中一条记录可以以概率属于两个或多个簇。聚类算法可以是层次式的，产生一系列嵌套的划分；也可以是划分式的，识别出单个划分。

在数据抽象步骤中，提取一个或多个簇的原型（即代表性记录），以便聚类结果易于理解。例如，一个簇可以用一个质心来表示。

在最后一步中，评估聚类算法的输出。评估有三种类型：外部、内部和相对[146]。在外部评估中，将数据恢复的结构与先验结构进行比较。在内部评估中，尝试确定该结构是否本质上适合数据。在相对评估中，执行测试以比较两个结构并衡量它们的相对优劣。

## 5.3 簇

在过去的50年里，已经开发了数千种聚类算法[145]。然而，对于“簇”这个术语，仍然没有正式统一的定义。事实上，正式定义簇是困难的，也可能是不恰当的[72]。

尽管没有簇的正式定义，但存在几种操作性的簇定义。例如，Bock[26]提出，簇是一组满足各种合理标准的数据点，例如：
- (a) 共享相同或密切相关的属性；
- (b) 显示较小的相互距离；
- (c) 与组中至少一个其他数据点有“接触”或“关系”；
- (d) 可以与数据集中的其余数据点清晰地区分开来。

Carmichael[37]提出，如果一组数据点的分布满足以下条件，则该组数据点形成一个簇：
- (a) 数据空间中存在连续且相对密集的区域；并且
- (b) 数据空间中存在连续且相对稀疏的区域。

Lorr[171]提出，数值数据有两种簇：紧凑簇和链状簇。紧凑簇由一组具有高相互相似性的数据点形成。例如，图5.2显示了一个具有三个紧凑簇的二维数据集。通常，这样的紧凑簇有一个中心[181]。

链状簇由一组数据点形成，其中簇中的任何两个数据点都可以通过一条路径到达。例如，图5.3显示了一个具有三个链状簇的数据集。与可以用单个中心表示的紧凑簇不同，链状簇通常由多个中心表示。

Everitt[73]也总结了几种簇的操作性定义。例如，簇的一个定义是：簇是一组相似的数据点，而来自不同簇的数据点不相似。簇的另一个定义是：簇是一组数据点，使得簇中任意两点之间的距离小于簇中任意一点与簇外任意一点之间的距离。

## 5.4 数据类型

大多数聚类算法都与数据类型相关。为了进行聚类分析，理解不同类型的数据很重要。此处我们所说的数据类型是指单个属性的类型。

根据值的获取方式，属性可以分为离散型和连续型。离散属性的值通常通过某种计数获得；而连续属性的值通过某种测量获得。例如，汽车数量是离散的，而人的体重是连续的。两个不同的离散值之间存在间隔，而两个不同的连续值之间总存在一个值。

根据测量尺度，属性可以分为比率型、区间型、有序型或名义型。名义数据是没有自然顺序的离散数据。例如，人的姓名是名义数据。有序数据是具有自然顺序的离散数据。例如，排队中人的顺序是有序数据。区间数据是具有特定顺序和相等区间的连续数据。例如，温度是区间数据。比率数据是具有自然零点的区间数据。例如，一个人的年薪是比率数据。比率型和区间型是连续类型；而有序型和名义型是离散类型（见表5.1）。

**表5.1：属性类型。**

| 连续型 | 离散型 |
| :--- | :--- |
| 比率型 | 有序型 |
| 区间型 | 名义型 |

## 5.5 相异度与相似度度量

相异度或距离是聚类的重要组成部分，因为几乎所有的聚类算法都依赖于某种距离度量来定义聚类标准。由于记录可能具有不同类型的属性，因此合适的距离度量也不同。例如，最流行的欧几里得距离用于测量连续记录之间的相异度，即由连续属性组成的记录。

数据集 $X$ 上的距离函数 $D$ 是一个二元函数，满足以下条件[10, 260]：
- (a) $D(\mathbf{x}, \mathbf{y}) \geq 0$（非负性）；
- (b) $D(\mathbf{x}, \mathbf{y}) = D(\mathbf{y}, \mathbf{x})$（对称性或交换性）；
- (c) $D(\mathbf{x}, \mathbf{y}) = 0$ 当且仅当 $\mathbf{x} = \mathbf{y}$（自反性）；
- (d) $D(\mathbf{x}, \mathbf{y}) \leq D(\mathbf{x}, \mathbf{z}) + D(\mathbf{z}, \mathbf{y})$（三角不等式），

其中 $\mathbf{x}$、$\mathbf{y}$ 和 $\mathbf{z}$ 是 $X$ 中的任意数据点。距离函数也称为度量，它满足上述四个条件。

如果一个函数满足前三个条件但不满足三角不等式，则该函数称为半度量。此外，如果度量 $D$ 满足以下条件

$D(\mathbf{x}, \mathbf{y}) \leq \max\{D(\mathbf{x}, \mathbf{z}), D(\mathbf{z}, \mathbf{y})\}$，

则该度量称为超度量[153]。

与距离度量不同，相似度度量的定义方式相反。两个数据点越相似，相似度越大，距离越小。

### 5.5.1 连续数据的度量

连续数据最常见的距离度量是欧几里得距离。给定 $d$ 维空间中的两个数据点 $\mathbf{x}$ 和 $\mathbf{y}$，这两个数据点之间的欧几里得距离定义为

$D_{\text{euc}}(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{j=1}^{d} (x_j - y_j)^2}$，(5.6)

其中 $x_j$ 和 $y_j$ 分别是 $\mathbf{x}$ 和 $\mathbf{y}$ 的第 $j$ 个分量。

欧几里得距离度量是一种度量[260]。使用欧几里得距离的聚类算法倾向于产生超球面簇。使用欧几里得距离的聚类算法产生的簇是在数据空间中对平移和旋转具有不变性[65]。欧氏距离的一个缺点是，具有较大值和方差的属性会主导具有较小值和方差的其他属性。然而，通过对数据进行归一化，使每个属性对距离的贡献相等，可以缓解这个问题。

两个数据点之间的欧氏距离平方定义为

$$D_{squ}(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^{d} (x_j - y_j)^2. \tag{5.7}$$

两个数据点之间的曼哈顿距离或城市街区距离定义为

$$D_{man}(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^{d} |x_j - y_j|. \tag{5.8}$$

两个数据点之间的最大距离定义为

$$D_{max}(\mathbf{x}, \mathbf{y}) = \max_{1 \leq j \leq d} |x_j - y_j|. \tag{5.9}$$

欧氏距离和曼哈顿距离是闵可夫斯基距离的特例，闵可夫斯基距离定义为

$$D_{min}(\mathbf{x}, \mathbf{y}) = \left( \sum_{j=1}^{d} |x_j - y_j|^p \right)^{\frac{1}{p}}, \tag{5.10}$$

其中 $p \geq 1$。事实上，当令 $p \to \infty$ 时，最大距离也是闵可夫斯基距离的一个特例。

马氏距离定义为

$$D_{mah}(\mathbf{x}, \mathbf{y}) = \sqrt{(\mathbf{x} - \mathbf{y})^T \Sigma^{-1} (\mathbf{x} - \mathbf{y})}, \tag{5.11}$$

其中 $\Sigma^{-1}$ 是协方差矩阵 $\Sigma$ 的逆矩阵，$\mathbf{x}$ 和 $\mathbf{y}$ 是列向量，$(\mathbf{x} - \mathbf{y})^T$ 表示 $(\mathbf{x} - \mathbf{y})$ 的转置。马氏距离可用于缓解由属性线性组合引起的距离失真[146, 176]。

人们还提出了一些其他用于连续数据的距离度量。例如，平均距离[163]、广义马氏距离[186]、加权曼哈顿距离[255]、弦距离[200]和皮尔逊相关系数[69]，仅举几例。更多关于数值数据的距离度量可以在[90]中找到。

### 5.5.2 离散数据的度量

离散数据最常见的距离度量是简单匹配距离。两个分类数据点 $\mathbf{x}$ 和 $\mathbf{y}$ 之间的简单匹配距离定义为[134, 135, 136, 156]：

$$D_{sim}(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^{d} \delta(x_j, y_j), \quad (5.12)$$

其中 $d$ 是数据点的维度，$\delta(\cdot, \cdot)$ 定义为

$$\delta(x_j, y_j) = \begin{cases} 0 & \text{如果 } x_j = y_j, \\ 1 & \text{如果 } x_j \neq y_j. \end{cases}$$

人们还提出了一些其他用于分类数据的匹配系数。关于匹配系数的完整列表，读者可以参考[90, 第6章]。关于二元数据（分类数据的一个特例）的相似性度量的完整列表也可以在[90]中找到。

### 5.5.3 混合类型数据的度量

一个数据集可能同时包含连续数据和离散数据。在这种情况下，我们需要使用混合类型数据的度量。Gower [109] 提出了一种用于混合类型数据的通用相似性系数，定义为

$$S_{gow}(\mathbf{x}, \mathbf{y}) = \frac{1}{\sum_{j=1}^{d} w(x_j, y_j)} \sum_{j=1}^{d} w(x_j, y_j) s(x_j, y_j), \quad (5.13)$$

其中 $s(x_j, y_j)$ 是 $\mathbf{x}$ 和 $\mathbf{y}$ 的第 $j$ 个分量的相似性分量，$w(x_j, y_j)$ 为 1 或 0，取决于对两个数据点的第 $j$ 个分量的比较是否有效。

对于不同类型的属性，$s(x_j, y_j)$ 和 $w(x_j, y_j)$ 的定义不同。如果第 $j$ 个属性是连续的，则

$$s(x_j, y_j) = 1 - \frac{|x_j - y_j|}{R_j},$$

$$w(x_j, y_j) = \begin{cases} 0 & \text{如果 } x_j \text{ 或 } y_j \text{ 缺失}, \\ 1 & \text{否则}, \end{cases}$$

其中 $R_j$ 是第 $j$ 个属性的范围。

如果第 $j$ 个属性是二元的，则

$$s(x_j, y_j) = \begin{cases} 1 & \text{如果 } x_j \text{ 和 } y_j \text{ 均为 ``存在''}, \\ 0 & \text{否则}, \end{cases}$$

$$w(x_j, y_j) = \begin{cases} 0 & \text{如果 } x_j \text{ 和 } y_j \text{ 均为 ``不存在''}, \\ 1 & \text{否则}. \end{cases}$$

如果第 $j$ 个属性是名义的或分类的，则

$$s(x_j, y_j) = \begin{cases} 1 & \text{如果 } x_j = y_j, \\ 0 & \text{否则}, \end{cases}$$
$$w(x_j, y_j) = \begin{cases} 0 & \text{如果 } x_j \text{ 或 } y_j \text{ 缺失}, \\ 1 & \text{否则}. \end{cases}$$

[109] 中类似地定义了一种通用距离度量。Ichino 和 Yaguchi [138, 139] 提出了一种广义闵可夫斯基距离，该距离也在[90]中呈现。

## 5.6 层次聚类算法

层次聚类算法是一种将数据集划分为一系列嵌套分区的聚类算法。层次聚类算法可以进一步分为两类：凝聚层次聚类算法和分裂层次聚类算法。

凝聚层次算法从每个单独的记录作为一个簇开始，然后根据某种相似性准则重复合并最接近的簇对，直到只剩下一个簇。例如，图 5.4 显示了对一个包含 5 个记录的数据集进行凝聚聚类的过程。

与凝聚聚类算法相反，分裂聚类算法从所有记录在一个簇中开始，然后重复将大簇分裂成更小的簇，直到每个簇只包含一个记录。图 5.5 显示了对一个包含 5 个记录的数据集进行分裂聚类的示例。

### 5.6.1 凝聚层次算法

根据计算两个簇之间距离的不同方式，凝聚层次聚类算法可以分为以下几类[189]：

- (a) 单链接算法；
- (b) 全链接算法；
- (c) 组平均算法；
- (d) 加权组平均算法；
- (e) Ward 算法；
- (f) 质心算法；
- (g) 中位数算法；
- (h) 不属于上述类别的其他凝聚算法。

对于前七类算法，我们可以使用 Lance-Williams 递推公式[161, 162]来计算一个现有簇与由合并两个现有簇形成的簇之间的距离。Lance-Williams 公式定义为

$$D(C_k, C_i \cup C_j) = \alpha_i D(C_k, C_i) + \alpha_j D(C_k, C_j) + \beta D(C_i, C_j) + \gamma |D(C_k, C_i) - D(C_k, C_j)|,$$

其中 $C_k$、$C_i$ 和 $C_j$ 是三个簇，$C_i \cup C_j$ 表示由合并簇 $C_i$ 和 $C_j$ 形成的簇，$D(\cdot, \cdot)$ 是簇之间的距离，$\alpha_i$、$\alpha_j$、$\beta$ 和 $\gamma$ 是可调参数。第 6.1 节介绍了这些参数的各种取值。

当使用 Lance-Williams 公式计算距离时，单链接和全链接算法在数据集上诱导出一个称为超度量[153]的度量。然而，其他使用 Lance-Williams 公式的凝聚算法可能不会产生超度量[182]。

[148] 中提出了一种更通用的递推公式，并在[107]和[90]中进行了讨论。通用递推公式定义为

$$D(C_k, C_i \cup C_j) = \alpha_i D(C_k, C_i) + \alpha_j D(C_k, C_j) + \beta D(C_i, C_j) + \gamma |D(C_k, C_i) - D(C_k, C_j)| + \delta_i h(C_i) + \delta_j h(C_j) + \epsilon h(C_k),$$

其中 $h(C)$ 表示簇 $C$ 在树状图中的高度，$\delta_i$、$\delta_j$ 和 $\epsilon$ 是可调参数。其他符号与 Lance-Williams 公式中的相同。如果我们令三个参数 $\delta_i$、$\delta_j$ 和 $\epsilon$ 为零，则通用公式变为 Lance-Williams 公式。

一些其他凝聚层次聚类算法基于通用递推公式。例如，灵活算法[161]，平方和算法 [148] 与平均相异度算法 [107, 129] 就是这类凝聚层次聚类算法。

### 5.6.2 分裂层次算法

分裂层次算法可分为两类：单因素法和多因素法 [73, 254]。单因素算法基于单个指定属性划分数据集。多因素算法则基于所有属性的值来划分数据集。

给定一个包含 $n$ 条记录的数据集，将其划分为两部分有 $2^n - 1$ 种非平凡的不同方式 [68]。因此，枚举所有可能的划分方式对于大型数据集是不可行的。分裂层次聚类的另一个难点在于选择哪个簇进行分裂以确保单调性。

确实存在不考虑所有可能划分且具有单调性的分裂层次算法。例如，DIANA（分裂分析）算法就是这样一种分裂层次聚类算法 [156]。

### 5.6.3 其他层次算法

在前两个小节中，我们介绍了几种经典的层次聚类算法。这些经典层次聚类算法存在缺点。其中一个缺点是对噪声和异常值敏感。另一个缺点是它们无法处理大型数据集，因为其计算复杂度至少为 $O(n^2)$ [260]，其中 $n$ 是数据集的大小。已经开发了几种层次聚类算法来试图改进这些缺点。例如，BIRCH [273]、CURE [117]、ROCK [115] 和 Chameleon [155] 就是这类层次聚类算法。

也开发了其他层次聚类算法。例如，[164] 提出了一种基于人类视觉系统研究中尺度空间理论的凝聚层次聚类算法。[166] 提出了一种基于相似性的凝聚聚类（SBAC）来聚类混合类型数据。[17] 提出了一种基于无监督决策树的分裂层次聚类算法。

### 5.6.4 树状图

层次聚类算法的结果通常通过树状图进行可视化。树状图是一种树结构，其中每个内部节点都关联一个高度。树状图中的高度满足以下超度量条件 [153]：

$$h_{ij} \leq \max\{h_{ik}, h_{jk}\} \quad \forall i, j, k \in \{1, 2, \cdots, n\},$$

其中 $n$ 是数据集中的记录数，$h_{ij}$ 是记录 $i$ 和记录 $j$ 所属的最小簇对应的内部节点的高度。

图 5.6 展示了著名的鸢尾花数据集 [79] 的树状图。该树状图由单链接算法使用欧几里得距离生成。从树状图中我们可以看到，单链接算法为鸢尾花数据集产生了两个自然簇。

关于树状图的更多信息可以在 [107]、[106]、[231]、[149]、[13]、[244]、[216] 和 [110] 中找到。Gordon [106] 讨论了树状图的超度量条件。Sibson [231] 提出了树状图的数学表示。绘制树状图的算法在 [216] 和 [110] 中进行了讨论。

## 5.7 划分聚类算法

划分聚类算法是一种将数据集划分为单一分区的聚类算法。划分聚类算法可进一步分为两类：硬聚类算法和模糊聚类算法。在硬聚类中，每条记录属于且仅属于一个簇。在模糊聚类中，一条记录可以以概率属于两个或多个簇。

假设一个包含 $n$ 条记录的数据集被某个划分聚类算法聚类为 $k$ 个簇。该划分聚类算法的聚类结果可以用一个 $k \times n$ 矩阵 $U$ 表示，定义为

$$U = \begin{pmatrix} u_{11} & u_{12} & \cdots & u_{1n} \\ u_{21} & u_{22} & \cdots & u_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ u_{k1} & u_{k2} & \cdots & u_{kn} \end{pmatrix}.$$

硬聚类算法产生的矩阵 $U$ 具有以下性质：

$$u_{ji} = 0 \text{ 或 } 1, \quad 1 \le j \le k, 1 \le i \le n,$$

$$\sum_{j=1}^{k} u_{ji} = 1, \quad 1 \le i \le n,$$

$$\sum_{i=1}^{n} u_{ji} > 0, \quad 1 \le j \le k.$$

模糊聚类算法产生的矩阵 $U$ 具有以下性质：

$$0 \le u_{ji} \le 1, \quad 1 \le j \le k, 1 \le i \le n,$$

$$\sum_{j=1}^{k} u_{ji} = 1, \quad 1 \le i \le n, \tag{5.16b}$$
$$\sum_{i=1}^{n} u_{ji} > 0, \quad 1 \le j \le k. \tag{5.16c}$$

在本节中，我们概述了几种划分聚类算法。关于更全面的划分聚类算法列表，读者可参考 [90] 和 [260]。

### 5.7.1 基于中心的聚类算法

基于中心的聚类算法 [240, 272] 是使用中心来表示簇的聚类算法。基于中心的聚类算法有两个重要性质 [272]：

- (a) 它们有明确定义的目标函数；
- (b) 它们的运行时成本较低。

标准 $k$-均值算法是一种基于中心的聚类算法，也是最流行和最简单的聚类算法之一。尽管 $k$-均值算法最早发表于 1955 年 [145]，距今约 50 年，但它至今仍被广泛使用。

给定一个包含 $n$ 条记录的数据集 $X = \{\mathbf{x}_1, \mathbf{x}_2, \cdots, \mathbf{x}_n\}$。$k$-均值算法试图通过最小化以下目标函数将数据集划分为 $k$ 个不相交的簇 $C_1, C_2, \cdots, C_k$：

$$E = \sum_{i=1}^{k} \sum_{\mathbf{x} \in C_i} D(\mathbf{x}, \mu(C_i)),$$

其中 $D(\cdot, \cdot)$ 是距离函数，$\mu(C_i)$ 是簇 $C_i$ 的中心，通常定义为

$$\mu(C_i) = \frac{1}{|C_i|} \sum_{\mathbf{x} \in C_i} \mathbf{x}.$$

标准 $k$-均值算法使用迭代过程来最小化目标函数 [25, 207, 229]。

标准 $k$-均值算法有几种变体 [90]。例如，连续 $k$-均值算法 [76]、比较均值算法 [207]、排序均值算法 [207]、基于 $kd$-树的 $k$-均值算法 [206] 和修剪 $k$-均值算法 [48] 都是标准 $k$-均值算法的变体。

其他基于中心的聚类算法包括 $k$-众数算法 [135, 41]、$k$-概率算法 [255]、$k$-原型算法 [136]、$x$-均值算法 [206]、$k$-调和均值算法 [271]、均值漂移算法 [43, 44, 45, 85] 和最大熵聚类（MEC）算法 [218]。

### 5.7.2 基于搜索的聚类算法

许多数据聚类算法被表述为某些优化问题 [66, 197]，这些问题很复杂且有许多局部最优解。大多数聚类算法在找到数据集的局部最优划分时就会停止。也就是说，大多数聚类算法可能无法找到数据集的全局最优划分。例如，模糊 $k$-均值算法 [229] 是收敛的，但可能停止在优化问题的局部最小值处。

基于搜索的聚类算法是为了解决上述问题而开发的。基于搜索的聚类算法旨在通过探索底层优化问题的解空间来找到数据集的全局最优划分。例如，基于遗传算法 [128] 和禁忌搜索 [103] 的聚类算法就是基于搜索的聚类算法。

Al-Sultan 和 Fedjki [9] 提出了一种基于禁忌搜索技术的聚类算法。Ng 和 Wong [197] 使用禁忌搜索算法改进了模糊 $k$-均值算法。其他基于搜索的聚类算法包括 $J$-均值算法 [185]、遗传 $k$-均值算法 [159]、全局 $k$-均值算法 [167]、遗传 $k$-众数算法 [93] 和 SARS 算法 [132]。

### 5.7.3 基于图的聚类算法

也提出了基于图的聚类算法。图是顶点和边的集合。在基于图的聚类中，顶点代表数据点或记录，一对顶点之间的边代表这对顶点所代表的两条记录之间的相似性 [260]。一个簇通常对应一个高度连通的子图 [123]。

已经提出并开发了几种基于图的聚类算法。Chameleon [155] 算法是一种基于图的聚类算法，它使用稀疏图来表示数据集。CACTUS 算法 [99] 是另一种基于图的聚类算法，它使用一种称为相似性图的图来表示属性间和属性内的摘要。ROCK 算法 [116] 是一种凝聚层次聚类算法，它使用图连通性来计算数据点之间的相似性。

Gibson 及其合作者 [102] 提出了一种基于超图和动力系统的聚类算法。Foggia 及其合作者 [81] 提出了一种基于图的聚类算法，该算法能够发现任意大小和形状的簇，并且不需要指定簇的数量。Foggia 及其合作者 [82] 还比较了几种基于图的聚类算法的性能。

上述大多数基于图的聚类算法使用图作为数据结构，而不使用图分析。谱聚类算法，即基于图的聚类算法，首先构建一个相似度图，然后利用图拉普拉斯矩阵和标准线性代数方法将数据集划分为若干个簇。von Luxburg [246] 提供了一篇关于谱聚类的教程。Filipone 及其合作者 [78] 也对谱聚类进行了综述。感兴趣的读者可以参考这两篇论文以及 Ding 和 Zha [61] 的著作。

### 5.7.4 基于网格的聚类算法

基于网格的聚类算法对于聚类非常大的数据集非常高效，因为这些算法是在网格单元上执行聚类，而不是在单个数据点上。一个典型的基于网格的聚类算法包含以下基本步骤 [111]：

- (a) 通过将数据空间划分为有限数量的单元来构建网格结构；
- (b) 计算每个单元的密度；
- (c) 根据单元的密度对其进行排序；
- (d) 识别聚类中心；
- (e) 遍历相邻单元。

STING（基于统计信息网格）算法 [250] 是一种为聚类空间数据集而提出的基于网格的聚类算法。STING 旨在聚类低维数据，无法扩展到聚类高维数据。Keim 和 Hinneburg [157] 提出了一种用于聚类高维数据的基于网格的聚类算法 OptiGrid。Schikuta 和 Erhart [225] 提出了一种 BANG-聚类算法，这也是一种基于网格的聚类算法。Nagesh 及其合作者 [192] 提出了一种基于自适应网格的聚类算法。其他基于网格的聚类算法包括 GRIDCLUS [224]、GDILC [275] 和 WaveCluster [230]。

最近，Qiu 及其合作者 [209] 也提出了一种能够处理高维数据集的基于网格的聚类算法。Park 和 Lee [203] 提出了一种基于网格的子空间聚类算法来聚类数据流。Lin 及其合作者 [168] 提出了一种受网格单元大小影响比许多其他基于网格的聚类算法更小的基于网格的聚类算法。

### 5.7.5 基于密度的聚类算法

基于密度的聚类算法是一种能够发现任意形状簇的聚类算法。在基于密度的聚类中，簇被定义为被低密度区域包围的密集区域。通常，基于密度的聚类算法不需要指定簇的数量，因为这些算法可以自动检测簇和簇的数量 [70]。大多数基于密度的聚类算法的一个缺点是难以确定某些参数，例如密度阈值。

流行的基于密度的聚类算法包括 DBSCAN [71] 及其变体和扩展，如 GDBSCAN [222]、PDBSCAN [263]、DBCluC [270]。BRIDGE [54] 是一种基于 k-means 算法和 DBSCAN 的混合聚类算法。其他基于密度的算法包括 DENCLUE [157] 和 CUBN [248]。

### 5.7.6 基于模型的聚类算法

基于模型的聚类算法是基于概率模型开发的聚类算法。术语“模型”通常指协方差矩阵的约束类型和几何特性 [177]。在基于模型的聚类中，数据被视为来自概率分布混合的样本，每个分布代表一个簇。

在基于模型的聚类中，有两种方法来为簇的组合建立模型：分类似然方法和混合似然方法 [38, 84]。在分类似然方法中，最大化以下目标函数

$$\mathcal{L}_{C}(\Theta_1, \Theta_2, \cdots, \Theta_k; \gamma_1, \gamma_2, \cdots, \gamma_n | X) = \prod_{i=1}^{n} f_{\gamma_i}(\mathbf{x}_i | \Theta_{\gamma_i})$$

其中，如果记录 $\mathbf{x}_i$ 属于第 $j$ 个分量或簇，则 $\gamma_i = j$，$\Theta_j$ ($j = 1, 2, \cdots, k$) 是参数，$X = \{\mathbf{x}_1, \mathbf{x}_2, \cdots, \mathbf{x}_n\}$ 是一个数据集。

在混合似然方法中，最大化以下目标函数

$$\mathcal{L}_{M}(\Theta_1, \Theta_2, \cdots, \Theta_k; \tau_1, \tau_2, \cdots, \tau_k | X) = \prod_{i=1}^{n} \sum_{j=1}^{k} \tau_j f_j(\mathbf{x}_i | \Theta_j)$$

其中，$\tau_j \geq 0$ 是记录属于第 $j$ 个分量的概率，且

$$\sum_{j=1}^{k} \tau_j = 1.$$

一些经典且强大的基于模型的聚类算法基于高斯混合模型 [14]。Celeux 和 Govaert [38] 提出了十六种基于高斯混合模型不同约束的基于模型的聚类算法。这些算法使用 EM 算法 [57, 180] 来估计参数。

关于基于概率和推断框架的数据聚类综述可以在 [27] 中找到。一些关于基于模型的聚类的早期工作可以在 [24]、[55]、[68]、[227] 和 [256] 中找到。其他基于模型的聚类算法在 [90, 第14章] 中讨论。

### 5.7.7 子空间聚类算法

几乎所有传统的聚类算法在高维数据集上效果都不好，原因在于与高维数据相关的以下两个问题。首先，高维空间中任意两个数据点之间的距离变得几乎相同 [20]。其次，高维数据的簇嵌入在数据空间的子空间中，并且不同的簇可能存在于不同的子空间中 [7]。子空间聚类算法是能够发现嵌入在原始数据空间子空间中的簇的聚类算法。

大多数子空间聚类算法可以分为两大类 [204]：自顶向下算法和自底向上算法。在自顶向下子空间聚类中，执行传统的聚类，然后评估每个簇的子空间。在自底向上子空间聚类中，识别低维空间中的密集区域，然后将这些密集区域组合形成簇。

自顶向下子空间聚类算法的例子包括 PART [35]、PROCLUS [4]、ORCLUS [5]、FINDIT [257] 和 δ-cluster [264]。自底向上子空间聚类算法的例子包括 CLIQUE [7]、ENCLUS [42]、MAFIA [104]、CLTree [169]、DOC [208] 和 CBF [39]。

还有一些子空间聚类算法不符合上述类别。例如，FSC（模糊子空间聚类）算法 [92, 91] 是一种子空间聚类，与 k-means 算法非常相似。FSC 算法使用权重来表示维度或属性对簇的重要性，并将权重纳入优化问题中。

其他子空间聚类算法包括 SUBCAD [96]、MSSC（子空间聚类的均值漂移）算法 [89, 90] 和基于网格的子空间聚类算法 [203]。关于子空间聚类的近期工作可以在 [58]、[95]、[152]、[158]、[191] 和 [205] 中找到。

### 5.7.8 基于神经网络的聚类算法

基于神经网络的聚类算法与竞争学习的概念相关 [86, 112, 113, 220]。有两种类型的竞争学习范式：硬竞争学习和软竞争学习。硬竞争学习也称为赢者通吃或清晰竞争学习 [15, 16]。在硬竞争学习中，只允许与给定输入模式最匹配的特定获胜神经元进行学习。在软竞争学习中，所有神经元都有机会根据输入模式进行学习。因此，软竞争学习也称为赢者通吃大部分竞争学习 [15, 16]。

基于神经网络的聚类算法的例子包括 PART [34, 35]，它也是一种子空间聚类算法。PARTCAT 算法 [97] 基于 PART，但为聚类分类数据而开发。其他几种基于神经网络的聚类算法在 [260] 中介绍和讨论。

### 5.7.9 模糊聚类算法

前几个小节中介绍的大多数聚类算法都是硬聚类算法，它们要求每条记录属于且仅属于一个簇。自从 [269] 引入模糊集的概念以来，模糊集理论已被应用于数据聚类领域 [18, 221]。在模糊聚类中，允许一条记录以一定的概率属于两个或多个簇。

模糊聚类算法的例子包括模糊 k-means 算法 [21, 22]、模糊 k-modes 算法 [137] 和 c-means 算法 [66, 67, 87, 124, 125, 142]。有关模糊聚类的更多信息，读者可以参考 Höppner 及其合作者的著作 [130] 以及综述论文 [33] 和 [63]。

## 5.8 聚类有效性

聚类有效性是用于评估和评价聚类算法结果的一组定量和定性度量 [145, 146]。聚类有效性指标可以基于三个基本标准定义：内部标准、相对标准和外部标准 [118, 119, 146, 241]。内部和外部标准都与统计检验相关。

在外部标准方法中，聚类算法的结果是基于施加在底层数据集上的预定义结构进行评估的。通常，外部标准需要使用蒙特卡洛模拟进行评估 [119]。因此，基于外部标准的聚类有效性计算成本很高。

在内部标准方法中，聚类算法的结果仅基于从底层数据集继承的数量和特征进行评估。基于内部标准的聚类有效性可用于评估层次聚类算法以及划分聚类算法的结果。

在相对标准方法中，聚类算法的结果是与其他聚类结果进行比较评估的，这些结果由不同的聚类算法或相同但参数不同的算法产生。例如，一个相对标准用于比较由

## 5.9 聚类应用

数据聚类已被应用于许多领域。根据文献[226]，数据聚类已被应用于以下五大类领域：

- (a) **生物学与动物学**。聚类算法已被用于对动植物进行分组并建立分类体系。事实上，数据聚类算法最早就是在该领域发展起来的，其中聚类被称为分类学分析。
- (b) **医学与精神病学**。聚类算法已被用于对疾病进行分组，包括精神疾病和身体疾病。
- (c) **社会学、犯罪学、人类学和考古学**。在该组领域中，数据聚类算法已被用于对组织、罪犯、犯罪行为和文化进行分组。
- (d) **地质学、地理学和遥感**。在该组领域中，聚类算法已被用于对岩石样本、沉积物、城市和土地利用模式进行分组。
- (e) **信息检索、模式识别、市场研究和经济学**。聚类算法已被用于分析图像、文档、行业、消费者、产品和市场。

以上列表展示了大约30年前数据聚类的应用情况。如今，数据聚类的应用非常广泛。例如，数据聚类已被应用于计算智能、机器学习、电气工程、遗传学和保险等领域[72, 260]。

## 5.10 数据聚类文献

自大约50年前k-means算法首次发表[145]以来，已发表了数千篇关于数据聚类的研究论文和大量书籍。在本节中，我们重点介绍一些与数据聚类相关的综述论文。关于包含数据聚类研究的书籍、期刊和会议论文集的完整列表，读者可参阅文献[90]和[94]。此外，许多聚类算法在《聚类分析手册》[126]中有广泛讨论。

以下是自1971年以来与数据聚类相关的综述论文列表：

- 1971 分类综述 [46]
- 1982 聚类分析文献综述 [226]
- 1983 层次聚类算法最新进展综述 [189]
- 1984 树状图计数：综述 [190]
- 1987 层次分类综述 [106]
- 1988 层次文档聚类的最新趋势：批判性综述 [254]
- 1993 模糊聚类综述 [265]
- 1999 数据聚类：综述 [144]
- 1999 用于模式识别的模糊聚类算法综述。I [15]
- 1999 用于模式识别的模糊聚类算法综述。II [16]
- 2000 统计模式识别：综述 [147]
- 2004 基因表达数据的聚类分析：综述 [151]
- 2004 高维数据的子空间聚类：综述 [204]
- 2005 数据流挖掘：综述 [88]
- 2005 聚类算法综述 [261]
- 2008 核方法与谱方法聚类综述 [78]
- 2009 高维数据聚类：子空间聚类、基于模式的聚类和相关性聚类综述 [158]
- 2009 聚类算法综述 [217]
- 2010 生物医学研究中的聚类算法：综述 [262]
- 2010 图数据聚类算法综述 [3]
- 2011 图聚类的谱方法——综述 [195]
- 2012 增强子空间聚类综述 [233]
- 2013 数据流聚类：综述 [232]
- 2013 函数数据聚类：综述 [143]
- 2014 大数据聚类算法综述：分类与实证分析 [77]
- 2014 数据流聚类与分类综述 [198]
- 2014 高维数据的基于模型的聚类：综述 [31]
- 2014 基于自然启发元启发式算法的划分聚类综述 [193]
- 2015 聚类算法综合综述 [259]
- 2015 多目标进化聚类综述 [187]
- 2015 时间序列聚类——十年回顾 [6]
- 2015 组合聚类：文献综述、方法、示例 [165]
- 2016 基于特征加权的K-Means算法综述 [56]
- 2016 软子空间聚类综述 [59]
- 2016 使用自然启发元启发式算法的自动聚类：综述 [154]
- 2016 各种模糊聚类算法性能分析：综述 [108]
- 2016 基于模型的聚类 [179]
- 2017 主导集聚类：综述 [219]
- 2017 聚类技术与发展综述 [223]
- 2017 子空间多聚类：综述 [131]
- 2017 用于确定聚类数的传统、合并-分裂和进化方法综合综述 [120]
- 2018 基于稀疏性的聚类方法综述 [199]
- 2018 多视图聚类：综述 [266]
- 2018 高维和大型数据集聚类的系统性综述 [202]
- 2018 深度学习聚类综述：从网络架构视角 [183]
- 2018 用于三维数据分析的三聚类算法：综合综述 [127]
- 2018 聚类集成：方法综述及最新扩展与应用 [30]
- 2019 聚类，还是不聚类：聚类能力方法分析 [1]
- 2019 最新混合数据聚类算法综述 [8]
- 2020 自动聚类算法：相关文献的系统性综述与文献计量分析 [75]
- 2020 基于密度的聚类算法综述 [23]
- 2020 聚类特征选择方法综述 [121]
- 2020 大数据并行聚类算法综述 [49]
- 2020 分类型数据聚类：综述 [194]
- 2021 多视图聚类综述 [40]
- 2021 大数据可扩展聚类算法：综述 [175]
- 2022 聚类算法综合综述：最先进的机器学习应用、分类、挑战与未来研究前景 [74]
- 2022 数据聚类：应用与趋势 [201]
- 2022 模糊聚类有效性评估方法综述 [247]
- 2022 天文学中的层次聚类 [268]
- 2023 K-means聚类算法：综合综述、变体分析及大数据时代的进展 [140]
- 2023 半监督与无监督聚类：综述与实验评估 [239]
- 2023 高维数据流中的子空间聚类：系统性文献综述 [160]
- 2023 半监督聚类综述 [32]
- 2024 用于聚类的遗传算法综述：分类与实证分析 [215]
- 2024 使用深度学习的多模态数据聚类：系统性综述 [213]
- 2024 深度聚类：综合综述 [214]
- 2024 深度图像聚类：综述 [133]
- 2024 半监督图聚类综述 [52]
- 2024 人工智能中用于知识发现的聚类技术综合综述：分类、挑战、应用与未来前景 [234]
- 2024 三支聚类：基础、综述与挑战 [249]
- 2024 基于图论的谱聚类综述 [62]
- 2024 密度峰值聚类算法：2014–2023十年回顾 [251]
- 2024 68种聚类有效性指标的扩展多变量比较。综述 [242]
- 2024 约束聚类的声明式方法综述 [53]
- 2024 多重聚类：最新进展与展望 [267]
- 2024 解构多视图聚类：复杂数据结构多视图方法的综合综述 [122]
- 2025 证据聚类综述：定义、方法与应用 [274]
- 2025 用于自动聚类的聚类有效性指标：综合综述 [141]
- 2025 特征加权模糊聚类方法：实验性综述 [105]

## 5.11 总结

在本章中，我们介绍了数据聚类的一些基本概念，讨论了各种相似性与相异性度量，并概述了几种聚类算法。虽然我们没有深入探讨大多数主题，但我们为寻求更详细信息的读者提供了参考文献。值得注意的是，我们汇编了一份与数据聚类相关的综述论文列表，这些论文是进一步探索和理解该领域的宝贵资源。

## 6 凝聚层次算法

层次聚类算法是一种将数据集划分为一系列嵌套分区的聚类算法。层次聚类算法可分为两类：凝聚层次算法和分裂层次算法 [90]。

凝聚层次算法从每个单独记录构成一个簇开始，并根据某种相似性或相异性度量，重复合并距离最近的两个簇，直到所有记录都归入一个簇。与凝聚层次算法相反，分裂层次算法从所有记录都在一个簇开始，重复将一个簇分裂成两个更小的簇，直到每个簇只包含一个记录。

本章，我们将介绍几种凝聚层次算法的实现。特别地，我们重点关注使用 Lance-Williams 递推公式 [161, 162] 的凝聚层次算法。

### 6.1 算法描述

设 $\{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$ 是一个包含 $n$ 条记录的数据集。凝聚层次算法从每条记录作为一个簇开始。设 $C_i = \{\mathbf{x}_i\}, i = 0, 2, \cdots, n - 1$ 为初始的 $n$ 个簇。簇 $C_i (0 \le i \le n - 1)$ 包含记录 $\mathbf{x}_i$。在每一步，距离最小的两个簇被合并形成一个新簇。凝聚层次算法持续合并簇，直到只剩下一个簇。

为方便起见，我们假设在第 1 步，通过合并初始簇集 $\mathcal{F}_0 = \{C_0, C_1, \cdots, C_{n-1}\}$ 中的两个簇形成一个新簇 $C_n$。那么在第 1 步之后、第 2 步之前，我们得到一个簇集 $\mathcal{F}_1 = \mathcal{F}_0 \cup \{C_n\}$，其中 $\tilde{\mathcal{F}}_0$ 是 $\mathcal{F}_0$ 中未合并的簇的集合。例如，如果 $C_0$ 和 $C_1$ 在所有簇对中距离最小，那么 $C_n = C_0 \cup C_1$ 且 $\tilde{\mathcal{F}}_0 = \{C_2, C_3, \cdots, C_{n-1}\} = \mathcal{F}_0 \setminus \{C_0, C_1\}$。

在第 2 步，通过合并簇集 $\mathcal{F}_1$ 中的两个簇形成一个新簇 $C_{n+1}$。类似地，我们令 $\tilde{\mathcal{F}}_1$ 为 $\mathcal{F}_1$ 中未合并的簇的集合。那么在第 2 步之后、第 3 步之前，我们得到一个簇集 $\mathcal{F}_2 = \tilde{\mathcal{F}}_1 \cup \{C_{n+1}\}$。算法持续此过程，直到第 $n-1$ 步，最后两个簇被合并形成簇 $C_{2n-2}$。在第 $n-1$ 步之后，我们有 $\mathcal{F}_{n-1} = \{C_{2n-2}\}$，其中只包含一个簇。算法在第 $n-1$ 步后停止。

在上述过程中，我们有 $|\mathcal{F}_0| = n$, $|\mathcal{F}_1| = n-1$, $\cdots$, 以及 $|\mathcal{F}_{n-1}| = 1$，其中 $|\cdot|$ 表示集合中的元素数量。在每一步，算法合并两个簇。为了决定合并哪两个簇，我们需要计算簇之间的距离。Lance 和 Williams [161] 提出了一个递推公式，用于计算一个旧簇与由两个旧簇形成的新簇之间的距离。

Lance-Williams 公式定义如下。在第 $i$ 步（$1 \le i < n-1$）之前，我们有一个簇集 $\mathcal{F}_{i-1}$，其中包含 $n-i+1$ 个簇。假设簇 $C_{i_1}$ 和 $C_{i_2}$ 在 $\mathcal{F}_{i-1}$ 中所有簇对中距离最小。那么 $C_{i_1}$ 和 $C_{i_2}$ 将被合并形成簇 $C_{n+i-1}$。Lance-Williams 公式计算一个旧簇 $C \in \mathcal{F}_{i-1} = \mathcal{F}_{i-1} \setminus \{C_{i_1}, C_{i_2}\}$ 与新簇 $C_{n+i-1}$ 之间的距离为

$$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \alpha_{i_1} D(C, C_{i_1}) + \alpha_{i_2} D(C, C_{i_2}) + \beta D(C_{i_1}, C_{i_2}) + \gamma |D(C, C_{i_1}) - D(C, C_{i_2})|, \quad (6.1)$$

其中 $\alpha_{i_1}$, $\alpha_{i_2}$, $\beta$, 和 $\gamma$ 是参数。DuBien 和 Warde [64] 研究了 Lance-Williams 公式的一些性质。

表 6.1：Lance-Williams 公式的参数，其中 $\Sigma = |C| + |C_{i_1}| + |C_{i_2}|$。

| 算法 | $\alpha_{i_1}$ | $\alpha_{i_2}$ | $\beta$ | $\gamma$ |
| :--- | :---: | :---: | :---: | :---: |
| 单连接 | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $-\frac{1}{2}$ |
| 全连接 | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $\frac{1}{2}$ |
| 组平均 | $\frac{|C_{i_1}|}{|C_{i_1}|+|C_{i_2}|}$ | $\frac{|C_{i_2}|}{|C_{i_1}|+|C_{i_2}|}$ | $0$ | $0$ |
| 加权组平均 | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $0$ |
| 质心 | $\frac{|C_{i_1}|}{|C_{i_1}|+|C_{i_2}|}$ | $\frac{|C_{i_2}|}{|C_{i_1}|+|C_{i_2}|}$ | $-\frac{|C_{i_1}| \cdot |C_{i_2}|}{(|C_{i_1}|+|C_{i_2}|)^2}$ | $0$ |
| 中位数 | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $-\frac{1}{4}$ |
| Ward 方法 | $\frac{|C|+|C_{i_1}|}{\Sigma}$ | $\frac{|C|+|C_{i_2}|}{\Sigma}$ | $-\frac{|C|}{\Sigma}$ | $0$ |

表 6.1 给出了公式 (6.1) 定义的 Lance-Williams 公式的七组参数。每组参数对应一种凝聚层次聚类算法。[148] 提出了一个更通用的递推公式，并在 [90] 和 [107] 中进行了讨论。

前四种算法（即单连接、全连接、组平均和加权组平均）被称为图层次方法 [189]。后三种算法（即质心、中位数和 Ward 方法）被称为几何层次方法。后三种算法在 Lance-Williams 公式中需要使用欧几里得距离的平方。对于几何层次算法，合并两个簇形成的簇的中心可以从两个被合并簇的中心计算得出。此外，两个簇之间的距离可以从两个簇中心之间的距离计算得出。表 6.2 显示了几何层次算法的簇中心和距离的计算方法。

表 6.2：几何层次算法的合并簇中心和簇间距离，其中 $\mu(\cdot)$ 表示簇的中心，$D_{euc}(\cdot, \cdot)$ 是欧几里得距离。

| 算法 | $\mu(C_1 \cup C_2)$ | $D(C_1, C_2)$ |
| :--- | :--- | :--- |
| 质心 | $\frac{|C_1|\mu(C_1)+|C_2|\mu(C_2)}{|C_1|+|C_2|}$ | $D_{euc}(\mu(C_1), \mu(C_2))^2$ |
| 中位数 | $\frac{\mu(C_1)+\mu(C_2)}{2}$ | $D_{euc}(\mu(C_1), \mu(C_2))^2$ |
| Ward | $\frac{|C_1|\mu(C_1)+|C_2|\mu(C_2)}{|C_1|+|C_2|}$ | $\frac{|C_1|\cdot|C_2|}{|C_1|+|C_2|}D_{euc}(\mu(C_1), \mu(C_2))^2$ |

如果一个层次聚类算法在每一步都满足

$D(C, C_1 \cup C_2) \geq D(C_1, C_2)$, (6.2)

则称该算法是单调的，其中 $C_1$ 和 $C_2$ 是要合并的两个簇，$C$ 是一个未合并的簇。单连接算法和全连接算法是单调的 [153]。然而，其他凝聚层次算法可能违反单调不等式 [182]。

### 6.2 实现

凝聚聚类算法已在 Python 包 `scikit-learn` 和 `SciPy` 中实现。为了说明目的，我们在本节实现一些凝聚算法。

凝聚聚类算法的输入是一个压缩距离矩阵，可以通过调用 SciPy 库中的 `pdist` 函数获得。`pdist` 函数计算的压缩距离矩阵是一个一维数组，它通过组合距离矩阵上三角的所有行得到。要将一维数组转换为方阵形式的距离矩阵，我们可以使用 `squareform` 函数。

方阵形式距离矩阵的索引及其对应的一维数组的索引计算如下。设 $M$ 为方阵形式的距离矩阵，$V$ 为存储 $M$ 上三角的一维数组。设 $m$ 为 $M$ 的行数。那么 $V$ 的长度为 $\frac{n(n-1)}{2}$。对于 $0 \le i < j < m$，$M$ 的第 $(i,j)$ 个元素被保存到 $V$ 的以下索引位置：

$$mi - \frac{(i+1)(i+2)}{2} + j. \tag{6.3}$$

$V$ 的第 $h$ 个元素对应于 $M$ 的第 $(i_h, j_h)$ 个元素，其中 $i_h$ 和 $j_h$ 由以下公式确定：

$$i_h = \left\lfloor \frac{2m - 1 - \sqrt{(2m-1)^2 - 8h}}{2} \right\rfloor, \tag{6.4a}$$

$$j_h = \frac{(i+1)(i+2)}{2} - mi_h + h. \tag{6.4b}$$

公式 (6.4) 中给出的索引是通过令

$$h = mi - \frac{(i+1)(i+2)}{2} + j$$

并求解以下不等式得到的：

$$i + 1 \le \frac{(i+1)(i+2)}{2} - mi + h = j \le m - 1.$$

以下 Python 函数实现了 $M$ 和 $V$ 之间索引的转换：

```python
def getInd(ind, m):
    ind = np.ascontiguousarray(ind)
    if len(ind) == 2: # convert (i,j) -> h
        return int(m*ind[0] + ind[1] - (ind[0]+1)*(ind[0]+2)/2)
    else: # convert h -> (i, j)
        i = int(np.floor((2*m-1-np.sqrt((2*m-1)**2 - 8*ind[0]))/2))
        j = int((i+1)*(i+2)/2 - m*i+ind[0])
        return (i, j)
```

如果上述函数的输入是 $M$ 的坐标元组（或列表），则输出是 $V$ 的索引。如果输入是 $V$ 的索引，则输出是 $M$ 的坐标元组。

#### 6.2.1 单连接算法

根据 Lance-Williams 递推公式，单连接算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

$$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{1}{2}D(C, C_{i_1}) + \frac{1}{2}D(C, C_{i_2}) - \frac{1}{2}|D(C, C_{i_1}) - D(C, C_{i_2})| = \min\{D(C, C_{i_1}), D(C, C_{i_2})\}, \quad (6.5)$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇。

参考文献 [94] 中的 C++ 代码，我们可以在 Python 中实现单连接算法如下：

```python
def single(dm):
    dm2 = squareform(dm)
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = dist[indMin]
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        tmp[0:(m-1), m-1] = np.minimum(dm2[ind, ij[0]], dm2[ind, ij[1]])
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

上述代码的逻辑与文献 [94] 中给出的类似。由于 Python 是一种脚本语言，我们在上述实现中尽量避免使用循环。相反，我们利用 NumPy 的向量化特性来加速计算。这种方法的一个缺点是会占用更多内存。

#### 6.2.2 完全连接算法

完全连接算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

$$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{1}{2}D(C, C_{i_1}) + \frac{1}{2}D(C, C_{i_2}) + \frac{1}{2}|D(C, C_{i_1}) - D(C, C_{i_2})| = \max\{D(C, C_{i_1}), D(C, C_{i_2})\},$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇。

完全连接算法的实现如下：

```python
def complete(dm):
    dm2 = squareform(dm)
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = dist[indMin]
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        tmp[0:(m-1), m-1] = np.maximum(dm2[ind, ij[0]], dm2[ind, ij[1]])
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

完全连接算法的实现与单连接算法完全相同，只是我们使用 `maximum` 函数来更新距离矩阵。

#### 6.2.3 组平均算法

组平均算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

$$
\begin{aligned}
D(C, C_{n+i-1}) &= D(C, C_{i_1} \cup C_{i_2}) \\
&= \frac{|C_{i_1}|}{|C_{i_1}| + |C_{i_2}|} D(C, C_{i_1}) + \frac{|C_{i_2}|}{|C_{i_1}| + |C_{i_2}|} D(C, C_{i_2}) \\
&= \frac{|C_{i_1}| \cdot D(C, C_{i_1}) + |C_{i_2}| \cdot D(C, C_{i_2})}{|C_{i_1}| + |C_{i_2}|},
\end{aligned}
\tag{6.7}
$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇，$|\cdot|$ 表示底层集合中的元素数量。

组平均算法的实现如下：

```python
def average(dm):
    dm2 = squareform(dm)
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = dist[indMin]
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        tmp[0:(m-1), m-1] = (clusterSize[s1]*dm2[ind, ij[0]] + clusterSize[s2]*dm2[ind, ij[1]])/size
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

#### 6.2.4 加权组平均算法

加权组平均算法也称为使用算术平均的加权对组方法 [146]。根据 Lance-Williams 递推公式，加权组平均算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

$$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{1}{2}D(C, C_{i_1}) + \frac{1}{2}D(C, C_{i_2}), \quad (6.8)$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇。

加权组平均算法的实现如下：

```python
def weighted(dm):
    dm2 = squareform(dm)
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = dist[indMin]
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        tmp[0:(m-1), m-1] = (dm2[ind, ij[0]] + dm2[ind, ij[1]])/2
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

#### 6.2.5 质心算法

质心算法也称为使用质心的非加权对组方法 [146]。根据 Lance-Williams 递推公式，质心算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

$$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{|C_{i_1}|}{|C_{i_1}| + |C_{i_2}|} D(C, C_{i_1}) + \frac{|C_{i_2}|}{|C_{i_1}| + |C_{i_2}|} D(C, C_{i_2}) - \frac{|C_{i_1}| \cdot |C_{i_2}|}{(|C_{i_1}| + |C_{i_2}|)^2} D(C_{i_1}, C_{i_2}), \quad (6.9)$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇，$D(\cdot, \cdot)$ 是公式 (5.7) 中定义的平方欧氏距离。

质心算法的实现如下：

```python
def centroid(dm):
    dm2 = squareform(np.square(dm))
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = np.sqrt(dist[indMin])
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
```

#### 6.2.6 中位数算法

中位数算法还有另一个名称，称为使用质心的加权对组法 [146]。根据 Lance-Williams 递推公式，中位数算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

> $$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{1}{2}D(C, C_{i_1}) + \frac{1}{2}D(C, C_{i_2}) - \frac{1}{4}D(C_{i_1}, C_{i_2}), \quad (6.10)$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇，$D(\cdot, \cdot)$ 是公式 (5.7) 中定义的平方欧氏距离。

与质心算法类似，中位数算法的实现如下：

```python
def median(dm):
    dm2 = squareform(np.square(dm))
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = np.sqrt(dist[indMin])
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        tmp[0:(m-1), m-1] = dm2[ind, ij[0]]/2 + dm2[ind, ij[1]]/2 - dm2[ij[0], ij[1]]/4
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

#### 6.2.7 Ward 算法

Ward 算法由 [252] 和 [253] 提出。该算法旨在最小化与每次合并相关的信息损失。因此，Ward 算法也被称为“最小方差”法。

根据 Lance-Williams 递推公式，Ward 算法计算在第 $i$ 步形成的新簇 $C_{n+i-1}$ 与旧簇 $C$ 之间的距离为

> $$D(C, C_{n+i-1}) = D(C, C_{i_1} \cup C_{i_2}) = \frac{|C| + |C_{i_1}|}{|C| + |C_{i_1}| + |C_{i_2}|} D(C, C_{i_1}) + \frac{|C| + |C_{i_2}|}{|C| + |C_{i_1}| + |C_{i_2}|} D(C, C_{i_2}) - \frac{|C|}{|C| + |C_{i_1}| + |C_{i_2}|} D(C_{i_1}, C_{i_2}), \quad (6.11)$$

其中 $C_{i_1}$ 和 $C_{i_2}$ 是在第 $i$ 步合并的两个簇，$D(\cdot, \cdot)$ 是公式 (5.7) 中定义的平方欧氏距离。

Ward 算法的实现如下：

```python
def ward(dm):
    dm2 = squareform(np.square(dm))
    n = dm2.shape[0]
    unmergedClusters = list(range(0,n))
    clusterSize = [1] * n
    res = np.zeros((n-1, 4))
    for s in range(n-1):
        m = len(unmergedClusters)
        R, C = np.triu_indices(m, k=1)
        dist = dm2[R, C]
        indMin = np.argmin(dist)
        dMin = np.sqrt(dist[indMin])
        ij = getInd(indMin, m)
        s1 = unmergedClusters[ij[0]]
        s2 = unmergedClusters[ij[1]]
        size = clusterSize[s1] + clusterSize[s2]
        res[s,:] = [s1, s2, dMin, size]
        unmergedClusters.remove(s1)
        unmergedClusters.remove(s2)
        unmergedClusters.append(n+s)
        clusterSize.append(size)
        # update distance matrix
        m -= 1
        tmp = np.zeros((m, m))
        ind = list(range(m+1))
        ind.remove(ij[0])
        ind.remove(ij[1])
        ind2 = unmergedClusters[0:-1]
        tmp[0:(m-1), 0:(m-1)] = dm2[np.ix_(ind, ind)]
        size2 = np.array([clusterSize[i] for i in ind2])
        tmp[0:(m-1), m-1] = np.divide( np.multiply(size2+clusterSize[s1], dm2[ind, ij[0]]) + np.multiply(size2+clusterSize[s2], dm2[ind, ij[1]]) - size2 * dm2[ij[0], ij[1]], size2+clusterSize[s1]+clusterSize[s2])
        tmp[m-1, 0:(m-1)] = tmp[0:(m-1), m-1]
        dm2 = tmp
    return res
```

在上述实现中，我们使用了 NumPy 的 divide 和 multiply 函数来对数组执行逐元素操作。

## 6.3 示例

在本节中，我们将展示一些应用上一节实现的凝聚层次聚类算法的示例。特别是，我们将比较我们的代码产生的结果与 SciPy 库提供的凝聚算法产生的结果。

为了测试我们的实现并进行比较，我们使用来自 UCI 机器学习库的鸢尾花数据集。首先，让我们通过执行以下代码来加载必要的库：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.cluster.hierarchy as hierarchy
from scipy.spatial.distance import pdist, squareform
from ucimlrepo import fetch_ucirepo
```

然后我们加载鸢尾花数据集并计算距离矩阵，如下所示：

```python
iris = fetch_ucirepo(id=53)
X = iris.data.features
dm = pdist(X)
```

距离矩阵 dm 是一个压缩距离矩阵。

在执行上一节给出的所有代码后，我们将得到 Python 函数 single、complete、group、weighted、centroid、median 和 ward。这些函数对应于不同的凝聚聚类算法。

现在我们可以使用鸢尾花数据集来测试单连接聚类算法，如下所示：

```python
Z1 = single(dm)
Z1b = hierarchy.linkage(dm, 'single')

fig, axes = plt.subplots(2, 1, figsize=(8, 8))
dn1 = hierarchy.dendrogram(Z1, ax=axes[0], no_labels=True, color_threshold=0, above_threshold_color="black")
dn1b = hierarchy.dendrogram(Z1b, ax=axes[1], no_labels=True, color_threshold=0, above_threshold_color="black")
fig.savefig("single.pdf", bbox_inches='tight')
```

第一个树状图 Z1 由我们的代码生成。第二个树状图 Z1b 由 SciPy 库生成。图 6.1 显示了这两个树状图。从图中我们可以看到，这两个树状图几乎相同。然而，它们有一些细微的差异，这是由具有相同距离到其他簇的簇合并引起的。

![](img/ab21f79495ffaae41f225e932548e301_129_0.png)

![](img/ab21f79495ffaae41f225e932548e301_129_1.png)

图 6.1：由单连接聚类算法生成的树状图。上方的树状图由本书中的代码生成。下方的树状图由 SciPy 库生成。

为了测试完全连接算法，我们使用以下代码：

```python
Z1 = complete(dm)
Z1b = hierarchy.linkage(dm, 'complete')

fig, axes = plt.subplots(2, 1, figsize=(8, 8))
dn1 = hierarchy.dendrogram(Z1, ax=axes[0], no_labels=True, color_threshold=0, above_threshold_color="black")
dn1b = hierarchy.dendrogram(Z1b, ax=axes[1], no_labels=True, color_threshold=0, above_threshold_color="black")
fig.savefig("complete.pdf", bbox_inches='tight')
```

完全连接算法生成的树状图如图 6.2 所示。从图中我们可以看到，我们的代码生成的树状图与 SciPy 库生成的树状图相匹配。很难注意到差异。

![](img/ab21f79495ffaae41f225e932548e301_130_0.png)

![](img/ab21f79495ffaae41f225e932548e301_130_1.png)

图 6.2：由完全链接聚类算法生成的树状图。上方的树状图由本书代码生成，下方的由 SciPy 库生成。

要使用组平均算法对鸢尾花数据集进行聚类，我们可以使用以下代码：

```python
Z1 = average(dm)
Z1b = hierarchy.linkage(dm, 'average')

fig, axes = plt.subplots(2, 1, figsize=(8, 8))
dn1 = hierarchy.dendrogram(Z1, ax=axes[0], no_labels=True, color_threshold=0, above_threshold_color="black")
dn1b = hierarchy.dendrogram(Z1b, ax=axes[1], no_labels=True, color_threshold=0, above_threshold_color="black")
fig.savefig("average.pdf", bbox_inches='tight')
```

由组平均聚类算法得到的树状图如图 6.3 所示。

![](img/ab21f79495ffaae41f225e932548e301_131_0.png)

![](img/ab21f79495ffaae41f225e932548e301_131_1.png)

图 6.3：由组平均聚类算法生成的树状图。上方的树状图由本书代码生成，下方的由 SciPy 库生成。

要使用加权组平均算法对鸢尾花数据集进行聚类，我们可以使用以下代码：

```python
Z1 = weighted(dm)
Z1b = hierarchy.linkage(dm, 'weighted')

fig, axes = plt.subplots(2, 1, figsize=(8, 8))
dn1 = hierarchy.dendrogram(Z1, ax=axes[0], no_labels=True, color_threshold=0, above_threshold_color="black")
dn1b = hierarchy.dendrogram(Z1b, ax=axes[1], no_labels=True, color_threshold=0, above_threshold_color="black")
fig.savefig("weighted.pdf", bbox_inches='tight')
```

图 6.4 展示了由加权组平均算法生成的树状图。

![](img/ab21f79495ffaae41f225e932548e301_132_0.png)

![](img/ab21f79495ffaae41f225e932548e301_132_1.png)

图 6.4：由加权组平均聚类算法生成的树状图。上方的树状图由本书代码生成，下方的由 SciPy 库生成。

质心算法、中位数算法和 Ward 算法使用欧几里得距离的平方来计算合并簇与其他簇之间的距离。我们只测试其中一种算法，让读者自行测试其他算法。让我们按如下方式测试 Ward 算法：

```python
Z1 = ward(dm)
Z1b = hierarchy.linkage(dm, 'ward')

fig, axes = plt.subplots(2, 1, figsize=(8, 8))
dn1 = hierarchy.dendrogram(Z1, ax=axes[0], no_labels=True,
color_threshold=0, above_threshold_color="black")
dn1b = hierarchy.dendrogram(Z1b, ax=axes[1], no_labels=True,
color_threshold=0, above_threshold_color="black")
fig.savefig("ward.pdf", bbox_inches='tight')
```

由 Ward 算法生成的树状图如图 6.5 所示。同样，我们代码生成的树状图与 SciPy 库生成的相匹配。

![](img/ab21f79495ffaae41f225e932548e301_133_0.png)

![](img/ab21f79495ffaae41f225e932548e301_133_1.png)

图 6.5：由 Ward 聚类算法生成的树状图。上方的树状图由本书代码生成，下方的由 SciPy 库生成。

层次聚类可以通过切割树状图转换为扁平聚类。例如，可以使用 SciPy 库中的 `fcluster` 函数从树状图形成扁平聚类。以下 Python 代码演示了如何从树状图创建扁平聚类：

```python
y = iris.data.targets
ms1 = hierarchy.fcluster(Z1, t=6.5, criterion='distance')
cm1 = createCM(y, ms1)
print(cm1)
```

函数 `createCM` 用于根据观测标签和预测标签创建混淆矩阵。该函数的代码见 [清单 6.1](#listing-6-1)。对于 Ward 算法，上述代码得到的混淆矩阵如下：

| | 1 | 2 | 3 |
|---|---|---|---|
| Iris-setosa | 50 | 0 | 0 |
| Iris-versicolor | 0 | 1 | 49 |
| Iris-virginica | 0 | 35 | 15 |

混淆矩阵以 Pandas 数据框的形式实现。混淆矩阵显示，Ward 算法错误分类了鸢尾花数据集中的 16 条记录。

```python
def createCM(y, yhat):
    y = np.ascontiguousarray(y)
    yhat = np.ascontiguousarray(yhat)
    labelr = np.unique(y)
    labelc = np.unique(yhat)
    nrow = len(labelr)
    ncol = len(labelc)
    cm = pd.DataFrame(np.zeros((nrow, ncol), dtype=np.int32), index=labelr, columns=labelc)
    for i in range(len(y)):
        cm.loc[y[i], yhat[i]] += 1
    return cm
```

清单 6.1：用于根据观测标签和预测标签创建混淆矩阵的 Python 代码。

## 6.4 总结

在本章中，我们介绍了基于 Lance-Williams 框架的几种凝聚层次聚类算法的实现。我们还展示了将这些凝聚层次算法应用于合成数据集和鸢尾花数据集的示例。在我们的示例中，我们只尝试了欧几里得距离来计算记录之间的成对距离，并尝试从层次聚类树中获得最多三个簇的划分。我们鼓励用户尝试其他距离，并将这些算法应用于聚类其他数据集。

# 7 分裂层次聚类算法

层次聚类算法可以是凝聚的或分裂的。在上一章中，我们实现了几种凝聚层次聚类算法。在本章中，我们实现一种分裂层次聚类算法，DIANA（DIvisive ANAlysis），该算法在 [156, 第 6 章] 中有描述。

## 7.1 算法描述

DIANA（DIvisive ANAlysis）是一种基于 [173] 思想的分裂层次聚类算法。给定一个包含 $n$ 条记录的数据集，将数据集划分为两个非空组的方式有 $2^{n-1} - 1$ 种。DIANA 算法并不考虑所有这些划分。

具体来说，令 $X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$ 为一个包含 $n$ 条记录的数据集。开始时，所有 $n$ 条记录都在一个簇中。第一步，算法使用某种迭代过程将数据集划分为两个组。为此，算法首先找到与其余记录平均距离最大的记录。记录 $\mathbf{x}_i$ 与其余记录的平均距离计算如下：

$$D_i = \frac{1}{n-1} \sum_{j=0, j \neq i}^{n-1} D(\mathbf{x}_i, \mathbf{x}_j),$$

其中 $D(\cdot, \cdot)$ 是某种距离度量。

假设 $D_1 = \max_{0 \leq i \leq n-1} D_i$，即 $\mathbf{x}_0$ 与数据集中其余记录的平均距离最大。那么首先将 $\mathbf{x}_0$ 从数据集中分离出来。现在我们有两个组：$G_1 = \{\mathbf{x}_0\}$ 和 $G_2 = X \setminus G_1 = \{\mathbf{x}_1, \mathbf{x}_2, \cdots, \mathbf{x}_{n-1}\}$。然后算法检查 $G_2$ 中的每条记录，看是否应将其移动到 $G_1$。为此，算法计算所有 $\mathbf{x} \in G_2$ 的 $\mathbf{x}$ 与 $G_1$ 之间的距离以及 $\mathbf{x}$ 与 $G_2 \setminus \{\mathbf{x}\}$ 之间的距离。$\mathbf{x}$ 与 $G_1$ 之间的距离计算如下：

$$D_{G_1}(\mathbf{x}) = \frac{1}{|G_1|} \sum_{\mathbf{y} \in G_1} D(\mathbf{x}, \mathbf{y}), \quad \mathbf{x} \in G_2 \qquad (7.1)$$

其中 $|G_1|$ 表示 $G_1$ 中的记录数。$\mathbf{x}$ 与 $G_2 \setminus \{\mathbf{x}\}$ 之间的距离计算如下：

$$D_{G_2}(\mathbf{x}) = \frac{1}{|G_2| - 1} \sum_{\mathbf{y} \in G_2} D(\mathbf{x}, \mathbf{y}). \quad \mathbf{x} \in G_2 \qquad (7.2)$$

如果 $D_{G_1}(\mathbf{x}) < D_{G_2}(\mathbf{x})$，则将 $\mathbf{x}$ 从 $G_2$ 移动到 $G_1$。算法继续检查 $G_2$ 中的所有其他记录，直到没有记录需要移动。此时，数据集被划分为两个簇：$G_1$ 和 $G_2$。

在第二步中，算法首先找到直径最大的簇。簇的直径定义为簇中任意两条记录之间的最大距离。即，

$$Diam(G) = \max_{\mathbf{x}, \mathbf{y} \in G} D(\mathbf{x}, \mathbf{y}). \qquad (7.3)$$

如果 $Diam(G_1) > Diam(G_2)$，则算法将第一步中描述的过程应用于将簇 $G_1$ 划分为两个簇：$G_3$ 和 $G_4$。

算法重复上述过程，直到每个簇只包含一条记录。算法可以在 $n - 1$ 步内完成该过程。

## 7.2 实现

要实现分裂层次聚类算法，我们需要为层次聚类树中的每个簇分配一个唯一标识符，并为这些簇分配一个层级。为此，我们遵循与实现凝聚层次聚类算法相同的方法。即，给定一个数据集 $X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$，包含所有记录的初始簇的标识符为 $2n - 2$。我们将第一个簇记为 $X_{2n-2}$。

在第一步中，$X_{2n-2}$ 被划分为两个簇。如果两个簇都包含多条记录，则将这两个簇记为 $X_{2n-3}$ 和 $X_{2n-4}$。如果其中一个簇只包含一条记录，则将该单记录簇记为 $X_i$（如果该簇包含 $\mathbf{x}_i$）。如果另一个簇包含多条记录，则将另一个簇记为 $X_{2n-3}$。最终，聚类树包括簇 $X_{2n-2}, X_{2n-3}, \cdots, X_{n-1}, \cdots$, 和 $X_0$。簇 $X_0, X_1, \cdots, X_{n-1}$ 是单记录簇。所有其他簇都包含多条记录。

在Python中，我们按如下方式实现DIANA算法：

```python
def diana(dm):
    dm2 = squareform(dm)
    n = dm2.shape[0]
    clusterDiameter = [0] * (2*n-1)
    clusterMember = [[]] * (2*n-1)
    clusterDiameter[2*n-2] = np.max(dm)
    clusterMember[2*n-2] = [i for i in range(n)]
    unsplitClusters = [2*n-2]
    res = np.zeros((n-1, 4))
    res[n-2, 2:4] = [clusterDiameter[2*n-2], n]
    for s in range(n-2,-1,-1):
        diam =[clusterDiameter[i] for i in unsplitClusters]
        indMax = np.argmax(diam)
        s0 = unsplitClusters[indMax]
        ms0 = clusterMember[s0]
        ms1, ms2 = split(dm2, ms0)
        if len(ms1) > 1:
            s1 = 2*n - 2 - clusterMember[::-1].index([])
            clusterMember[s1] = ms1
            clusterDiameter[s1] = np.max(dm2[np.ix_(ms1, ms1)])
            res[s1-n, 2:4] = [clusterDiameter[s1], len(ms1)]
            unsplitClusters.append(s1)
        else:
            s1 = ms1[0]
        if len(ms2) > 1:
            s2 = 2*n - 2 - clusterMember[::-1].index([])
            clusterMember[s2] = ms2
            clusterDiameter[s2] = np.max(dm2[np.ix_(ms2, ms2)])
            res[s2-n, 2:4] = [clusterDiameter[s2], len(ms2)]
            unsplitClusters.append(s2)
        else:
            s2 = ms2[0]
        res[s0-n, 0:2] = [s1, s2]
        unsplitClusters.remove(s0)
    return res
```

在上述代码中，我们使用列表`clusterDiameter`来存储所有簇的直径。我们使用一个列表的列表来存储簇成员。对于一个包含$n$条记录的数据集，将会有$2n - 1$个簇，其索引从0到$2n - 2$。索引从0到$n - 1$的簇是单元素簇。用于分裂簇的函数定义在[清单 7.1](Listing 7.1)中。

```python
def split(dm, ms):
    dm2 = dm[np.ix_(ms, ms)]
    dist = np.sum(dm2, axis=0)
    indMax = np.argmax(dist)
    ms1 = [ms[indMax]]
    ms2 = ms.copy()
    ms2.remove(ms[indMax])
    bChanged = True
    while bChanged:
        bChanged = False
        if len(ms2) == 1:
            break
        for s in ms2:
            dist1 = np.sum(dm[s, ms1])/len(ms1)
            dist2 = np.sum(dm[s, ms2])/(len(ms2)-1)
            if dist1 < dist2:
                bChanged = True
                ms1.append(s)
                ms2.remove(s)
                break
    return ms1, ms2
```

清单 7.1：用于将一个簇分裂为两个的函数。

上述Python代码的逻辑与[94]中给出的C++代码类似。

## 7.3 示例

在本节中，我们将上一节实现的DIANA算法应用于鸢尾花数据集。

首先，通过运行以下代码加载必要的Python库：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.cluster.hierarchy as hierarchy
from scipy.spatial.distance import pdist, squareform
from ucimlrepo import fetch_ucirepo
```

然后，我们运行上一节给出的所有代码以及以下代码，将DIANA算法应用于鸢尾花数据集：

```python
iris = fetch_ucirepo(id=53)
X = iris.data.features
dm = pdist(X)

Z = diana(dm)
```

```python
fig, axes = plt.subplots(1, 1, figsize=(8, 4))
dn1 = hierarchy.dendrogram(Z, ax=axes, no_labels=True,
    color_threshold=0, above_threshold_color="black")
fig.savefig("diana.pdf", bbox_inches='tight')
```

![](img/ab21f79495ffaae41f225e932548e301_140_0.png)

图 7.1：在Python中对鸢尾花数据集应用DIANA算法生成的树状图。

生成的树状图如图7.1所示。[94]中给出的C++代码生成的树状图如图7.2所示。除了方向和垂直刻度外，这两个树状图是相同的。

我们可以将层次聚类转换为平面聚类，然后按如下方式获得混淆矩阵：

```python
y = iris.data.targets
ms1 = hierarchy.fcluster(Z, t=3.5, criterion='distance')
cm1 = createCM(y, ms1)
print(cm1)
```

函数createCM定义在清单6.1中。执行上述代码块会得到以下输出：

```
          1    2    3
Iris-setosa      0    0   50
Iris-versicolor  5   45    0
Iris-virginica  36   14    0
```

混淆矩阵显示，DIANA算法错误分类了19条记录。

![](img/ab21f79495ffaae41f225e932548e301_141_0.png)

图 7.2：在C++中对鸢尾花数据集应用DIANA算法生成的树状图。

## 7.4 总结

在本章中，我们在Python中实现了一个分裂层次聚类算法。同时，也给出了说明DIANA算法的示例。DIANA算法基于[173]中提出的思想。然而，原始思想是分裂所有可用的簇。Kaufman和Rousseeuw [156]通过定义簇的直径并首先分裂直径最大的簇，对这一原始方法进行了修改。修改后的方法产生单调的层次聚类。这种修改方法的一个缺点是它对异常值敏感。

# 8 $k$-均值算法

$k$-均值算法是最流行也是最简单的划分聚类算法[145]。$k$-均值算法有许多变体（参见第5.7节）。在本章中，我们实现标准的$k$-均值算法。

## 8.1 算法描述

设$X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$是一个包含$n$条记录的数值型数据集，$k$是$\{1, 2, \cdots n\}$中的一个整数。$k$-均值算法试图通过最小化以下目标函数将数据集划分为$k$个簇$C_0, C_1, \cdots$, 和$C_{k-1}$

$$E = \sum_{i=1}^{k-1} \sum_{\mathbf{x} \in C_i} D(\mathbf{x}, \boldsymbol{\mu}_i), \quad (8.1)$$

其中$D(\cdot, \cdot)$是距离度量，$\mu(C_i)$是簇$C_i$的均值，即

$$\boldsymbol{\mu}_i = \frac{1}{|C_i|} \sum_{\mathbf{x} \in C_i} \mathbf{x}.$$

设$\gamma_i$为记录$\mathbf{x}_i$的簇成员关系，其中$i = 0, 1, \cdots, n-1$。也就是说，如果$\mathbf{x}_i$属于簇$C_j$，则$\gamma_i = j$。那么公式(8.1)可以重写为

$$E = \sum_{i=0}^{n-1} D(\mathbf{x}_i, \boldsymbol{\mu}_{\gamma_i}). \quad (8.2)$$

为了最小化目标函数，$k$-均值算法采用迭代过程。开始时，$k$-均值算法从数据集$X$中随机选择$k$条记录作为初始簇中心。

假设$\boldsymbol{\mu}_0^{(0)}, \boldsymbol{\mu}_1^{(0)}, \cdots$, 和$\boldsymbol{\mu}_{k-1}^{(0)}$是初始簇中心。基于这些簇中心，$k$-均值算法按如下方式更新簇成员关系$\gamma_0^{(0)}, \gamma_1^{(0)}, \cdots, \gamma_{n-1}^{(0)}$：

$$\gamma_i^{(0)} = \underset{0 \le j \le k-1}{\text{argmin}} D(\mathbf{x}_i, \boldsymbol{\mu}_j^{(0)}), \quad (8.3)$$

其中argmin是使距离最小化的参数。也就是说，$\gamma_i^{(0)}$被设置为$\mathbf{x}_i$距离最小的簇的索引。

基于簇成员关系$\gamma_0^{(0)}, \gamma_1^{(0)}, \cdots, \gamma_{n-1}^{(0)}$，$k$-均值算法按如下方式更新簇中心：

$$\mu_j^{(1)} = \frac{1}{|\{i : \gamma_i^{(0)} = j\}|} \sum_{i=0, \gamma_i^{(0)}=j}^{n-1} \mathbf{x}_i, \quad j = 0, 1, \cdots, k-1. \qquad (8.4)$$

然后，$k$-均值算法重复基于公式(8.3)更新簇成员关系和基于公式(8.4)更新簇中心，直到满足某个条件。例如，当簇成员关系不再变化时，$k$-均值算法停止。

## 8.2 实现

为了实现上一节描述的标准$k$-均值算法，我们遵循[94]中给出的C++代码的逻辑。

在Python中，我们按如下方式实现$k$-均值算法：

```python
def kmeans(X, k=3, maxit=100):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    ind = np.random.choice(n, k, replace=False)
    clusterCenters = X[ind,:]
    dm = np.zeros((n,k))
    for i in range(k):
        dm[:,i] = np.sum(np.square(X-clusterCenters[i,:]), axis=1)
    clusterMembership = np.argmin(dm, axis=1)
    numIter = 1
    while numIter < maxit:
        # update cluster centers
        for i in range(k):
            bInd = clusterMembership==i
            if np.any(bInd):
                clusterCenters[i,:] = np.mean(X[bInd], axis=0)
            else:
                clusterCenters[i,:] = X[np.random.randint(0, n),:]
        # update cluster membership
        clusterMembership_ = clusterMembership.copy()
        for i in range(k):
            dm[:,i] = np.sum(np.square(X-clusterCenters[i,:]), axis=1)
```

## 8.3 示例

在本节中，我们将展示如何使用上一节实现的 $k$-means 算法。在运行上一节给出的代码之前，我们通过执行以下代码来加载必要的库：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.datasets import make_blobs
from ucimlrepo import fetch_ucirepo
```

首先，我们将 $k$-means 算法应用于一个合成数据集。以下代码片段展示了如何生成一个合成数据集并将 $k$-means 算法应用于该数据集：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

yhat, cc, ov, iters = kmeans(X, 3)
cm1 = createCM(y, yhat)
print([ov, iters])
print(cm1)

bcm, bcc, bov, biters = kmeans2(X)
cm2 = createCM(y, bcm)
print([bov, biters])
print(cm2)
```

执行上述代码块后，得到以下输出：

```
[580.3494342617068, 10]
    0     1     2
0   0   100     0
1  99     0     1
2   0     1    99
[580.3494342617068, 2]
[580.3494342617068, 4]
[580.3494342617068, 4]
[580.3494342617068, 4]
[580.3494342617068, 9]
[580.3494342617068, 9]
[580.3494342617068, 5]
[580.3494342617068, 5]
[580.3494342617068, 4]
[580.3494342617068, 7]
[580.3494342617068, 2]
```

从输出中，我们看到 $k$-means 算法在合成数据集上产生了非常好的结果。只有两条记录被 $k$-means 算法错误分类。在所有运行中，$k$-means 算法产生了相同的目标函数值。然而，不同运行的迭代次数是不同的。

由于合成数据集是一个二维数据集，我们可以通过使用不同的标记绘制数据点来可视化聚类结果。我们可以如下生成这样的图：

```python
fig, ax = plt.subplots(1, 1, figsize=(6, 6))
markers = ["x", "o", "+"]
for i in range(3):
    members = bcm == i
    center = bcc[i,:]
    ax.plot(X[members, 0], X[members, 1], markers[i], color="black")
    ax.plot(center[0], center[1], "^", markerfacecolor="white",
            markeredgecolor="black", markersize=15)
fig.savefig("kmeans1.pdf", bbox_inches='tight')
```

执行上述代码块后，我们看到如图 8.1 所示的图。聚类中心用三角形表示。聚类成员关系由不同的标记指示。

在本节的其余部分，我们将 $k$-means 算法应用于鸢尾花数据集。让我们将 $k$-means 算法应用于鸢尾花数据集 20 次：

```python
iris = fetch_ucirepo(id=53)
X = iris.data.features
y = iris.data.targets

bcm, bcc, bov, biters = kmeans2(X, numrun=20)
cm1 = createCM(y, bcm)
print(cm1)
print([bov, biters])
```

执行上述代码块后，产生以下输出：

```
[78.94084142614602, 4]
[78.94084142614602, 3]
[78.94506582597731, 9]
[78.94084142614602, 6]
[78.94506582597731, 5]
[78.94506582597731, 10]
[78.94506582597731, 10]
[78.94506582597731, 12]
[78.94084142614602, 4]
[78.94084142614602, 7]
[78.94084142614602, 6]
[143.45373548406212, 6]
[142.85929166666665, 4]
[78.94084142614602, 7]
[78.94084142614602, 5]
[78.94506582597731, 6]
[78.94506582597731, 16]
[78.94084142614602, 3]
[78.94506582597731, 5]
[78.94084142614602, 7]
          0     1     2
Iris-setosa      0    50     0
Iris-versicolor  48     0     2
Iris-virginica   14     0    36
[78.94084142614602, 4]
```

从输出中，我们看到大多数运行产生了相对较小的目标函数值。两次运行产生了相对较大的目标函数值。对于最佳运行，有 16 条记录被错误分类。目标为 Iris-setosa 的记录被 k-means 算法 100% 正确分组。

要将鸢尾花数据集划分为六个聚类，我们可以运行以下代码：

```python
bcm, bcc, bov, biters = kmeans2(X, k=6, numrun=20)
cm1 = createCM(y, bcm)
print(cm1)
print([bov, biters])
```

执行上述代码后，我们看到以下输出：

```
[68.65823307743929, 15]
[42.312521556681986, 8]
[39.251830892636775, 7]
[68.245945237742, 11]
[47.62757749753634, 11]
[48.43080641716744, 8]
[39.185257692307694, 7]
[45.42942304384424, 8]
[48.091082025432456, 12]
[47.75236080174198, 5]
[47.66450931571816, 11]
[47.75415897978063, 16]
[45.47813516505636, 6]
[39.251830892636775, 6]
[42.312521556681986, 8]
[68.44723527042174, 11]
[38.957011157119865, 7]
[45.45010085470085, 8]
[42.36690446650125, 7]
[41.801410101010106, 6]
          0    1    2    3    4    5
Iris-setosa      0    0   27   23    0    0
Iris-versicolor  0   27    0    0    0   23
Iris-virginica  12    1    0    0   24   13
[38.957011157119865, 7]
```

在 k-means 算法的 20 次运行中，最佳运行产生了 38.957 的目标函数值。目标为 Iris-setosa 的记录被划分为两个聚类。目标为 Iris-versicolor 的记录也被划分为两个聚类。目标为 Iris-virginica 的记录被划分为三个主要聚类。

$k$-means 算法在 scikit-learn 库中实现。要将该库中的 $k$-means 算法应用于鸢尾花数据集，我们可以运行以下代码：

```python
from sklearn.cluster import KMeans
res = KMeans(n_clusters=6, random_state=0, n_init="auto").fit(X)
cm2 = createCM(y, res.labels_)
print(cm2)
print([res.inertia_, res.n_iter_])
```

执行上述代码块后，我们看到以下输出：

```
          0    1    2    3    4    5
Iris-setosa          0   27    0    0    0   23
Iris-versicolor     27    0    0    2   21    0
Iris-virginica       1    0   22   27    0    0
[42.31252155668197, 7]
```

结果与本章实现的 $k$-means 算法产生的结果略有不同。为了查看差异，我们可以计算两个版本的 $k$-means 产生的结果之间的混淆矩阵：

```python
print(createCM(bcm, res.labels_))
```

得到的混淆矩阵是

```
      0    1    2    3    4    5
0     0    0   12    0    0    0
1    28    0    0    0    0    0
2     0   27    0    0    0    0
3     0    0    0    0    0   23
4     0    0   10   14    0    0
5     0    0    0   15   21    0
```

从混淆矩阵中，我们看到四个聚类是相同的。两个聚类是不同的。

## 8.4 总结

在本章中，我们介绍了标准的 $k$-means 算法及其实现。我们还将 $k$-means 算法应用于合成数据集和鸢尾花数据集，并使用了不同的参数。我们的实验表明，$k$-means 算法对初始聚类中心敏感，并且可能终止于局部最优解。

作为最流行且最简单的划分聚类算法，$k$-means算法有着悠久的历史。事实上，该算法曾被来自不同科学领域的多位研究者独立发现[145]。此后，人们提出了许多$k$-means算法的变体。关于$k$-means算法及其变体的更多信息，读者可参阅[90]及其参考文献。

## 9 c-means算法

c-means算法也被称为模糊c-means（FCM）算法，由[67]提出并由[22]改进。由于c-means算法是一种模糊聚类算法，它允许一条记录以一定的权重属于两个或多个簇。在其他方面，c-means算法与k-means算法非常相似。在本章中，我们将实现c-means算法并通过一些示例进行说明。

### 9.1 算法描述

设$X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$为一个包含$n$条记录的数据集，每条记录由$d$个数值属性描述。设$U$为一个$n \times k$的模糊划分矩阵，满足以下条件：

$$0 \le u_{ij} \le 1, \quad 0 \le j \le k-1, 1 \le i \le n-1, \tag{9.1a}$$
$$\sum_{j=1}^{k} u_{ij} = 1, \quad 0 \le i \le n-1, \tag{9.1b}$$
$$\sum_{i=1}^{n} u_{ij} > 0, \quad 0 \le j \le k-1, \tag{9.1c}$$

其中$u_{ij}$是矩阵$U$的$(i, j)$元素。
给定数据集$X$，c-means算法通过最小化以下目标函数来寻找$X$的一个模糊划分：

$$J_{\alpha} = \sum_{j=0}^{k-1} \sum_{i=0}^{n-1} u_{ij}^{\alpha} D_{euc}(\mathbf{x}_i, \boldsymbol{\mu}_j)^2, \tag{9.2}$$

其中$\alpha \in (1, \infty)$是一个加权指数，$\boldsymbol{\mu}_j$是簇$j$的中心，$D_{euc}(\cdot, \cdot)$是欧几里得距离。
为了最小化目标函数，c-means算法采用迭代过程。也就是说，c-means算法在给定簇中心的情况下重复更新模糊簇隶属度，并在给定模糊簇隶属度的情况下更新簇中心，直到满足某个停止条件。开始时，c-means算法从数据集中选择$k$条不同的记录作为初始簇中心。假设$\boldsymbol{\mu}_0^{(0)}, \boldsymbol{\mu}_1^{(0)}, \cdots, \boldsymbol{\mu}_{k-1}^{(0)}$是$k$个初始簇中心。然后c-means算法根据以下公式更新模糊簇隶属度：

$$u_{ij}^{(0)} = \left[ \sum_{l=0}^{k-1} \left( \frac{D_{\text{euc}}(\mathbf{x}_i, \boldsymbol{\mu}_j^{(0)})}{D_{\text{euc}}(\mathbf{x}_i, \boldsymbol{\mu}_l^{(0)})} \right)^{\frac{2}{\alpha-1}} \right]^{-1} = \frac{D_{\text{euc}}(\mathbf{x}_i, \boldsymbol{\mu}_j^{(0)})^{\frac{-2}{\alpha-1}}}{\sum_{l=0}^{k-1} D_{\text{euc}}(\mathbf{x}_i, \boldsymbol{\mu}_l^{(0)})^{\frac{-2}{\alpha-1}}} \quad (9.3)$$

其中$j = 0, 1, \cdots, k-1$且$i = 0, 1, \cdots, n-1$。

一旦模糊簇隶属度更新完毕，c-means算法继续根据以下公式更新簇中心：

$$\boldsymbol{\mu}_j^{(1)} = \frac{\sum_{i=0}^{n-1} \left( u_{ij}^{(0)} \right)^{\alpha} \mathbf{x}_i}{\sum_{i=0}^{n-1} \left( u_{ij}^{(0)} \right)^{\alpha}} \quad (9.4)$$

其中$j = 0, 1, \cdots, k-1$。

c-means算法重复上述步骤，直到两次迭代之间目标函数值的变化在容差范围内或达到最大迭代次数。

一旦获得模糊划分$U$，c-means算法会基于该模糊划分产生一个硬划分。具体来说，设$\gamma_0, \gamma_1, \cdots, \gamma_{n-1}$为硬划分。即$\gamma_i$是记录$\mathbf{x}_i$所属簇的索引。那么硬划分可以如下确定：

$$\gamma_i = \underset{0 \le j \le k-1}{\text{argmax}} u_{ij}, \quad i = 0, 1, \cdots, n-1. \quad (9.5)$$

### 9.2 实现

实现c-means算法是直接了当的。在Python中，我们可以如下实现c-means算法：

```python
def cmeans(X, k=3, alpha=2, tol=1e-6, maxit=100):
    if alpha <= 1:
        raise ValueError("Invalid alpha")
    X = np.ascontiguousarray(X)
    n, d = X.shape
    epsilon = 1e-8
    ind = np.random.choice(n, k, replace=False)
    clusterCenters = X[ind,:]
    dm = np.zeros((n,k))
    for i in range(k):
        dm[:,i] = np.sum(np.square(X-clusterCenters[i,:]), axis=1)
    dma = np.pow(dm + epsilon, -1/(alpha-1))
    clusterMembership = dma / np.sum(dma, axis=1, keepdims=True)
    objectiveValue = np.sum(np.multiply(np.pow(clusterMembership, alpha), dm))
    numIter = 1
    while numIter < maxit:
        # update cluster centers
        ua = np.pow(clusterMembership, alpha)
        for i in range(k):
            clusterCenters[i,:] = np.sum(X*ua[:,i].reshape((n,1)), axis=0)/np.sum(ua[:,i])
        # update cluster membership
        objectiveValue_ = objectiveValue
        for i in range(k):
            dm[:,i] = np.sum(np.square(X-clusterCenters[i,:]), axis=1)
        dma = np.pow(dm + epsilon, -1/(alpha-1))
        clusterMembership = dma / np.sum(dma, axis=1, keepdims=True)
        objectiveValue = np.sum(np.multiply(np.pow(clusterMembership, alpha), dm))
        numIter += 1
        if np.abs(objectiveValue - objectiveValue_) < tol:
            break;
    return clusterMembership, clusterCenters, objectiveValue.item(), numIter
```

在上面的代码中，我们尝试尽可能使用向量化操作。簇中心的初始化与$k$-means算法相同。我们选择$k$条不同的记录作为初始簇中心。簇隶属度根据公式(9.3)计算。

在迭代过程中，我们交替更新簇中心和簇隶属度。为了防止除以零的错误，我们在更新簇隶属度时向距离添加一个小的正数。

在我们的实现中，距离矩阵`dm`存储所有记录与所有簇中心之间的平方欧几里得距离。在更新簇隶属度时，我们使用$\frac{-1}{\alpha - 1}$次幂而不是$\frac{-2}{\alpha - 1}$次幂。这种处理可以节省一些数值运算。

由于c-means算法也使用随机初始簇中心，我们可以多次运行c-means算法以获得最佳运行结果。我们可以如下实现多次运行：

```python
def cmeans2(X, k=3, alpha=2, numrun=10, maxit=100):
    bestFM, bestCC, bestOV, bestIters = cmeans(X, k=k,
        alpha=alpha, maxit=maxit)
    print([bestOV, bestIters])
    for i in range(numrun-1):
        fm, cc, ov, iters = cmeans(X, k=k, alpha=alpha,
            maxit=maxit)
        print([ov, iters])
        if ov < bestOV:
            bestFM, bestCC, bestOV, bestIters = fm, cc, ov,
                iters
    return bestFM, bestCC, bestOV, bestIters
```

给定相同的参数，我们选择目标函数值最低的运行作为最佳运行。

### 9.3 示例

在本节中，我们将上一节实现的c-means算法应用于聚类一个合成数据集和Iris数据集。
以下代码片段展示了如何多次将c-means算法应用于一个合成数据集：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

fm, cc, ov, iters = cmeans2(X, k=3)
yhat = np.argmax(fm, axis=1)
cm1 = createCM(y, yhat)
print([ov, iters])
print(cm1)
print(np.array_str(fm[:15,:], precision=4, suppress_small=
    True))
```

执行上述代码块后，我们看到以下输出：

```
[490.91547109802275, 12]
[490.9154711285173, 11]
[490.91547108445354, 12]
[490.915471116234, 8]
[490.91547109508303, 8]
[490.91547108554346, 11]
[490.9154710835343, 9]
[490.9154710813908, 13]
[490.9154711012434, 8]
[490.915471083445, 9]
[490.9154710813908, 13]
0 1 2
0 100 0 0
1 0 1 99
2 1 99 0
[[0.0041 0.0072 0.9886]
 [0.735  0.211  0.054 ]
 [0.0155 0.0395 0.945 ]
 [0.0059 0.9885 0.0056]
 [0.0222 0.0418 0.936 ]
 [0.0513 0.9016 0.0471]
 [0.955  0.0301 0.015 ]
 [0.9003 0.0746 0.025 ]
 [0.0197 0.96   0.0203]
 [0.0333 0.916  0.0507]]
```

从输出的第一部分，我们看到c-means算法在所有十次运行中实现了几乎相同的目标函数值。这表明c-means算法对初始簇中心的敏感性低于k-means算法。从混淆矩阵中，我们看到只有两条记录被错误分类。输出的最后一部分显示了所选记录的模糊隶属度。

在上面的示例中，我们在算法中使用了α = 2。为了观察α的影响，让我们通过执行以下代码块以α = 8运行算法：

```python
fm, cc, ov, iters = cmeans2(X, k=3, alpha=8)
yhat = np.argmax(fm, axis=1)
cm1 = createCM(y, yhat)
print([ov, iters])
print(cm1)
print(np.array_str(fm[::30,:], precision=4, suppress_small=True))
```

输出为

```
[1.609246300468918, 15]
[1.6092461622020275, 18]
[1.6092461891446623, 21]
[1.6092462157840335, 15]
[1.6092463440433091, 17]
[1.6092464432186513, 19]
[1.6092462255305717, 14]
```

## 9.4 总结

本章我们实现了$c$-均值算法，并通过几个示例对该算法进行了说明。本章实现的$c$-均值算法与模糊$k$-均值算法[21, 100]非常相似。$c$-均值算法是众多模糊聚类算法之一。关于模糊聚类的更多信息，读者可参考文献[130]、[184]和[243]。

## 10 $k$-原型算法

$k$-原型算法[136]是一种旨在聚类混合型数据集的聚类算法。该算法是基于$k$-均值算法和$k$-众数算法[41, 136]的思想发展而来的。本章我们将实现$k$-原型算法。

### 10.1 算法描述

设$X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$是一个包含$n$条记录的混合型数据集，每条记录由$d$个属性描述。假设其中$p$个属性是数值型的，其余$d-p$个属性是分类型的。不失一般性，我们假设前$p$个属性是数值型的，后$d-p$个属性是分类型的。那么，$X$中两条记录$\mathbf{x}$和$\mathbf{y}$之间的距离可以定义为

$$D_{mix}(\mathbf{x}, \mathbf{y}, \beta) = \sum_{h=0}^{p-1} (x_h - y_h)^2 + \beta \sum_{h=p}^{d-1} \delta(x_h, y_h), \quad (10.1)$$

其中$x_h$和$y_h$分别是$\mathbf{x}$和$\mathbf{y}$的第$h$个分量，$\beta$是一个平衡权重，用于避免偏向任何一种类型的属性，$\delta(\cdot, \cdot)$是简单匹配距离，定义为

$$\delta(x_h, y_h) = \begin{cases} 0, & \text{如果 } x_h = y_h, \\ 1, & \text{如果 } x_h \neq y_h. \end{cases}$$

$k$-原型算法试图最小化的目标函数定义为

$$P_{\beta} = \sum_{j=0}^{k-1} \sum_{\mathbf{x} \in C_j} D_{mix}(\mathbf{x}, \boldsymbol{\mu}_j, \beta), \quad (10.2)$$

其中$D_{mix}(\cdot, \cdot, \beta)$在公式(10.1)中定义，$k$是聚类数目，$C_j$是第$j$个聚类，$\boldsymbol{\mu}_j$是聚类$C_j$的中心或原型。

为了最小化公式(10.2)中定义的目标函数，算法迭代进行。也就是说，$k$-原型算法在给定聚类中心时更新聚类成员关系，在给定聚类成员关系时更新聚类中心，如此重复，直到满足某个停止条件。

开始时，$k$-原型算法通过从数据集中随机选择$k$条不同的记录来初始化$k$个聚类中心。假设$\mu_0^{(0)}, \mu_1^{(0)}, \cdots, \mu_{k-1}^{(0)}$是$k$个初始聚类中心。$k$-原型算法根据以下公式更新聚类成员关系$\gamma_0, \gamma_1, \cdots, \gamma_{n-1}$：

$$\gamma_i^{(0)} = \underset{0 \leq j \leq k-1}{\text{argmin}} D_{mix}(\mathbf{x}_i, \mu_j^{(0)}, \beta), \quad (10.3)$$

其中$D_{mix}(\cdot, \cdot, \beta)$在公式(10.1)中定义。

一旦聚类成员关系更新完毕，算法继续根据以下公式更新聚类中心：

$$\mu_{jh}^{(1)} = \frac{1}{|C_j|} \sum_{\mathbf{x} \in C_j} x_h, \quad h = 0, 1, \cdots, p-1, \quad (10.4a)$$

$$\mu_{jh}^{(1)} = \text{mode}_h(C_j), \quad h = p, p+1, \cdots, d-1, \quad (10.4b)$$

其中对于$j = 0, 1, \cdots, k-1$，$C_j = \{\mathbf{x}_i \in X : \gamma_i^{(0)} = j\}$，$\text{mode}_h(C_j)$是聚类$C_j$中第$h$个属性出现最频繁的分类值。设$A_{h0}, A_{h1}, \cdots, A_{h,m_h-1}$是第$h$个属性可以取的不同值，其中$m_h$是第$h$个属性可以取的不同值的数量。设$f_{ht}(C_j)$是聚类$C_j$中第$h$个属性取值为$A_{ht}$的记录数，其中$t = 0, 1, \cdots, m_h-1$。即，

$$f_{ht}(C_j) = |\{\mathbf{x} \in C_j : x_h = A_{ht}\}|, \quad t = 0, 1, \cdots, m_h-1.$$

那么

$$\text{mode}_h(C_j) = \underset{0 \leq t \leq m_h-1}{\text{max}} f_{ht}(C_j), \quad h = p, p+1, \cdots, d-1.$$

$k$-原型算法重复上述步骤，直到聚类成员关系不再变化或达到最大迭代次数。

### 10.2 实现

在本节中，我们将实现上一节描述的$k$-原型算法。由于$k$-原型算法旨在聚类混合型数据，我们需要考虑一种将混合型数据输入算法的方法。在文献[94]中，单个数据集被输入到C++算法中，并使用一个模式来指定哪些列是数值型的，哪些列是分类型的。由于Python是一种脚本语言，遵循C++的方法可能会影响性能。在Python程序中，我们将输入混合型数据集的数值部分和类别部分分别输入算法。

在Python中，我们实现$k$-原型算法如下：

```python
def kproto(Xn, Xc, k=3, beta=None, tol=1e-8, maxit=100):
    Xn = np.ascontiguousarray(Xn)
    Xc = np.ascontiguousarray(Xc)
    n, d1 = Xn.shape
    nc, d2 = Xc.shape
    if n != nc:
        raise ValueError("dimension mismatch")
    if beta is None:
        beta = estBeta(Xn, Xc)
    ind = np.random.choice(n, k, replace=False)
    clusterCentersn = Xn[ind,:]
    clusterCentersc = Xc[ind,:]
    dm = np.zeros((n,k))
    for i in range(k):
        dm[:,i] = np.sum(np.square(Xn-clusterCentersn[i,:]), axis=1) + beta * np.count_nonzero(Xc-clusterCentersc[i,:], axis=1)
    clusterMembership = np.argmin(dm, axis=1)
    objectiveValue = np.sum(dm[list(range(n)), clusterMembership]).item()
    numIter = 1
    while numIter < maxit:
        # update cluster centers
        for i in range(k):
            bInd = clusterMembership==i
            if np.any(bInd):
                clusterCentersn[i,:] = np.mean(Xn[bInd], axis=0)
                clusterCentersc[i,:] = stats.mode(Xc[bInd])[0]
            else:
                clusterCentersn[i,:] = Xn[np.random.randint(0, n),:]
                clusterCentersc[i,:] = Xc[np.random.randint(0, n),:]
        # update cluster membership
        for i in range(k):
            dm[:,i] = np.sum(np.square(Xn-clusterCentersn[i,:]), axis=1) + beta * np.count_nonzero(Xc-clusterCentersc[i,:], axis=1)
        clusterMembership = np.argmin(dm, axis=1)
        objectiveValue_ = objectiveValue
        objectiveValue = np.sum(dm[list(range(n)), clusterMembership]).item()
        numIter += 1
        if np.abs(objectiveValue - objectiveValue_) < tol:
            break
    return clusterMembership, clusterCentersn, clusterCentersc, objectiveValue, numIter
```

在上述代码中，参数`Xn`和`Xc`分别对应混合型数据集的数值部分和类别部分。在第6-7行，我们检查`Xn`和`Xc`的行数，以确保它们具有相同数量的记录。

在第10-12行，我们通过从输入数据中随机选择k条不同的记录来初始化聚类中心。在第13-15行，我们计算所有记录与所有聚类中心之间的距离。这里使用了向量化操作来加速计算。

在迭代过程中，我们交替更新聚类中心和聚类成员关系。当出现空聚类时，聚类中心被更新为随机选择的记录。当聚类非空时，其中心根据上一节给出的公式进行更新。也就是说，中心的数值部分通过聚类中所有记录的均值更新，类别部分通过聚类中所有记录的众数更新。使用SciPy库中的众数函数来获取众数。

当输入中未指定参数β时，会调用`estBeta`函数来估计该参数。`estBeta`函数如下所示：

```python
def estBeta(Xn, Xc):
    numVar = np.mean(np.var(Xn, axis=0))
    vv = np.zeros(Xc.shape[1])
    for j in range(Xc.shape[1]):
        nv, nc = np.unique(Xc[:,j], return_counts=True)
        vp = nc/np.sum(nc)
        vv[j] = 1 - np.sum(np.square(vp))
    return numVar / np.mean(vv)
```

用于估计参数β的方法是R包`clustMixType` [238] 中使用的一种方法。在该方法中，参数β被估计为平均数值方差与平均类别方差的比率。

由于$k$-原型算法使用了随机初始聚类中心，我们还需要多次运行该算法以最小化初始聚类中心的影响。以下函数实现了算法的多次运行：

```python
def kproto2(Xn, Xc, k=3, beta=None, numrun=10, maxit=100):
    bestCM, bestCCn, bestCCc, bestOV, bestIters = kproto(Xn,
        Xc, k=k, beta=beta, maxit=maxit)
    vOV = np.zeros(numrun)
    vOV[0] = bestOV
    for i in range(numrun-1):
        cp, ccn, ccc, ov, iters = kproto(Xn, Xc, k=k, beta=
            beta, maxit=maxit)
        vOV[i+1] = ov
        if ov < bestOV:
            bestCM, bestCCn, bestCCc, bestOV, bestIters = \
                cp, ccn, ccc, ov, iters
    return bestCM, bestCCn, bestCCc, bestOV, bestIters, vOV
```

最佳运行被确定为具有最小目标函数值的运行。

## 10.3 示例

在本节中，我们将$k$-原型算法应用于对来自UCI机器学习库的混合型数据集进行聚类。我们选择的混合型数据集是心脏病数据集[11]。该数据集也在[94]中用于说明$k$-原型算法。

首先，让我们通过运行以下代码加载必要的Python库：

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.impute import SimpleImputer
from scipy import stats
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
```

要加载心脏病数据，我们运行以下代码块：

```python
heart_disease = fetch_ucirepo(id=45)

X = heart_disease.data.features
y = heart_disease.data.targets.copy()
y[y>0] = 1
```

心脏病数据集在UCI机器学习库中的ID为45。该数据集的目标变量范围从0到4，其中0表示不存在心脏病。在我们的实验中，我们将目标变量为正的记录视为一个聚类。

在将$k$-原型算法应用于心脏病数据集之前，我们需要对数据进行预处理，因为心脏病数据集包含缺失值，且其数值变量的范围差异很大。

为了展示数据集包含缺失值，我们运行以下代码：

```python
print(X.isnull().sum())
```

运行上述代码的输出为：

```
age            0
sex            0
cp             0
trestbps       0
chol           0
fbs            0
restecg        0
thalach        0
exang          0
oldpeak        0
slope          0
ca             4
thal           2
dtype: int64
```

从输出中，我们看到变量`ca`包含四个缺失值，变量`thal`包含两个缺失值。

由于缺失值很少，我们可以对缺失值进行插补。由于这两个变量都取整数值，我们使用变量的最频繁值来替换缺失值。为此，我们可以使用scikit-learn库中的`SimpleImputer`。以下代码块展示了如何操作：

```python
imp = SimpleImputer(missing_values=np.nan, strategy='most_frequent')
imp.fit(X)
Xi = imp.transform(X)
```

现在我们需要将心脏病数据集分成两部分：数值部分和类别部分。关于哪些变量是数值型、哪些是类别型的信息可以从UCI机器学习库获取。以下代码展示了如何分割数据集：

```python
varNames = list(X.columns)
numNames = ['age', 'trestbps', 'chol', 'thalach', 'oldpeak', 'ca']
numInd = [varNames.index(s) for s in numNames]
catInd = [varNames.index(s) for s in set(varNames).difference(numNames)]
catInd.sort()

Xn = Xi[:, numInd]
Xc = Xi[:, catInd].astype(int)
```

在上述代码中，我们首先获取数值变量和类别变量的列索引。然后，我们通过相应的索引选择数值部分和类别部分。

为了防止某个数值变量主导距离计算，我们通过最小-最大归一化方法对所有数值变量进行归一化。以下代码展示了如何对数值数据进行归一化：

```python
vMin = np.min(Xn, axis=0)
vMax = np.max(Xn, axis=0)
Xn = (Xn-vMin)/(vMax-vMin)
```

要获取预处理后数据的范围和参数$\beta$的估计值，我们可以运行以下代码：

```python
print(np.min(Xn, axis=0))
print(np.max(Xn, axis=0))
print(np.min(Xc, axis=0))
print(np.max(Xc, axis=0))
print(estBeta(Xn, Xc))
```

在Spyder中执行上述代码块，得到以下输出：

```
[0. 0. 0. 0. 0. 0.]
[1. 1. 1. 1. 1. 1.]
[0 1 0 0 0 1 3]
[1 4 1 2 1 3 7]
0.05851507919628685
```

从输出中，我们看到数值变量被缩放到区间[0, 1]。类别变量被编码为整数。参数$\beta$被估计为0.0585，这可以作为该参数的一个良好初始值。

现在我们准备将$k$-原型算法应用于心脏病数据集。为此，我们运行以下代码：

```python
bcm, bccn, bccc, bov, biters, vOV = kproto2(Xn, Xc, k=2,
    numrun=100)
cm1 = createCM(y, bcm)
print(cm1)
print([bov, biters])
```

我们在心脏病数据集上运行$k$-原型算法100次。执行上述代码块后，我们看到以下输出：

```
      0     1
0    14   150
1    96    43
[91.12791972438707, 8]
```

![](img/ab21f79495ffaae41f225e932548e301_167_0.png)

图 10.1：在心脏病数据集上运行100次 $k$-原型算法的目标函数值。

从输出结果中，我们看到在最佳运行中，有57条记录被错误分类。最佳运行产生的目标函数值为91.13。图10.1展示了所有100次运行的目标函数值。由于在目标函数中使用了不匹配距离，这100次运行的目标函数值形成了明显的组别。

为了在目标函数中赋予分类变量更大的权重，我们可以将参数 $\beta$ 设置为1，这大约是估计值的20倍。要以 $\beta = 1$ 运行 $k$-原型算法，我们使用以下代码：

```r
bcm, bccn, bccc, bov, biters, vOV = kproto2(Xn, Xc, k=2,
    beta=1, numrun=100)
cm1 = createCM(y, bcm)
print(cm1)
print([bov, biters])
```

执行上述代码块后，我们看到以下输出：

```
0    27    137
1   107     32
[651.6327692076546, 6]
```

聚类结果的准确度与使用 $\beta$ 估计值时的情况大致相同。

如果我们想在目标函数中忽略分类变量，可以将参数 $\beta$ 设置为零。为了测试这一点，我们运行以下代码块：

```r
bcm, bccn, bccc, bov, biters, v0V = kproto2(Xn, Xc, k=2,
    beta=0, numrun=100)
cm1 = createCM(y, bcm)
print(cm1)
print([bov, biters])
```

执行上述代码块后，我们看到以下输出：

```
0   145   19
1    61   78
[46.80906544956523, 7]
```

从输出结果中，我们看到随着更多记录被错误分类，聚类结果的准确度下降了。

## 10.4 总结

在本章中，我们实现了 $k$-原型算法，并用一个真实数据集进行了演示。$k$-原型算法整合了 $k$-均值算法和 $k$-众数算法。$k$-原型算法的距离度量包含两个部分：数值属性的距离和分类属性的距离。这两个部分通过一个权重进行平衡。在我们的实现中，我们对数值属性使用了平方欧氏距离，对分类属性使用了简单匹配距离。实际上，$k$-原型算法可以使用其他混合类型距离度量。例如，广义闵可夫斯基距离 [138, 139]。

# 11 遗传 $k$-众数算法

$k$-众数算法是一种基于中心的聚类算法，旨在聚类分类数据集 [136, 41]。在 $k$-众数算法中，簇的中心被称为众数。$k$-众数算法的一个缺点是它只能保证局部最优解。遗传 $k$-众数算法[93]的开发是为了通过将 $k$-众数算法与遗传算法[128]相结合来改进 $k$-众数算法。尽管遗传 $k$-众数算法不能保证全局最优解，但它比 $k$-众数算法有更大的机会找到全局最优解。在本章中，我们将实现遗传 $k$-众数算法，并用示例来演示该算法。

## 11.1 算法描述

在我们介绍遗传 $k$-众数算法之前，让我们先简要介绍一下遗传算法，该算法最初由[128]提出。在遗传算法中，问题的解（即参数）被编码在染色体中，一个种群由许多解组成。每个解都与一个适应度值相关联。

遗传算法在世代中演化。在每一代中，三个遗传算子——自然选择、交叉和变异——被应用于当前种群以产生新的种群。自然选择算子根据适者生存的原则从当前种群中选择一些染色体。然后，被选中的染色体在放入新种群之前，会经过交叉算子和变异算子的修改。

遗传 $k$-众数算法是基于遗传 $k$-均值算法[159]开发的。遗传 $k$-众数算法有五个要素：编码、初始化、选择、变异和 $k$-众数算子。在遗传 $k$-众数算法中，交叉算子被 $k$-众数算子所取代。

在 $k$-众数算法中，一个解（即一个划分）被编码为一个簇隶属向量。设 $X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$ 是一个包含 $n$ 条记录的数据集，$C_0, C_1, \cdots, C_{k-1}$ 是 $X$ 的一个划分。那么，与该划分对应的簇隶属向量定义为

$\gamma_i = j \quad \text{如果} \quad \mathbf{x}_i \in C_j$

其中 $i = 0, 1, \cdots, n-1$ 且 $j = 0, 1, \cdots, k-1$。如果一个染色体对应的 $k$ 个簇中每一个都是非空的，则称该染色体是合法的。

由 $\Gamma = (\gamma_0, \gamma_1, \cdots, \gamma_{n-1})$ 表示的解的损失函数定义为

$L(\Gamma) = \sum_{i=0}^{n-1} D_{sim}(\mathbf{x}_i, \boldsymbol{\mu}_{\gamma_i}), \qquad (11.1)$

其中 $\boldsymbol{\mu}_j (0 \le j \le k-1)$ 是簇 $C_j$ 的中心，$D_{sim}(\cdot, \cdot)$ 是简单匹配距离（见第5.5.2节）。该解的适应度值定义为

$F(\Gamma) = \begin{cases} cL_{max} - L(\Gamma) & \text{如果 } \Gamma \text{ 是合法的}, \\ e(\Gamma)F_{min} & \text{否则}, \end{cases} \qquad (11.2)$

其中 $L(\Gamma)$ 在公式 (11.1) 中定义，$c \in (0, 3)$ 是一个常数，$L_{max}$ 是当前种群中染色体的最大损失，$F_{min}$ 是当前种群中合法染色体的最小适应度值（如果存在合法染色体），否则为1，$e(\Gamma)$ 是合法性比率，定义为非空簇的数量与 $k$ 的比值。

选择算子根据以下分布从当前种群中随机选择一个染色体：

$P(\Gamma_i) = \frac{F(\Gamma_i)}{\sum_{r=0}^{N-1} F(\Gamma_i)},$

其中 $N$ 是当前种群中的染色体数量，$F(\cdot)$ 在公式 (11.2) 中定义。因此，适应度值更高的染色体更有可能被选中。选择算子被应用 $N$ 次，以便为新种群选择 $N$ 个染色体。

变异算子将染色体 $\Gamma = (\gamma_0, \gamma_1, \cdots, \gamma_{n-1})$ 的第 $i$ 个分量 $\gamma_i$ 替换为从 $\{0, 1, \cdots, k-1\}$ 中随机选择的一个簇索引，选择依据以下分布：

$P(j) = \frac{c_m d_{max}(\mathbf{x}_i) - D_{sim}(\mathbf{x}_i, \boldsymbol{\mu}_j)}{\sum_{l=0}^{k-1} [c_m d_{max}(\mathbf{x}_i) - D_{sim}(\mathbf{x}_i, \boldsymbol{\mu}_l)]}, \qquad (11.3)$

其中 $c_m > 1$ 是一个常数，且

$d_{max}(\mathbf{x}_i) = \max_{0 \le l \le k-1} D_{sim}(\mathbf{x}_i, \boldsymbol{\mu}_l), \quad i = 0, 1, \cdots, n-1.$

在遗传算法中，变异以某个变异概率 $P_m$ 发生。也就是说，对于每个被选中染色体的每个分量，如果生成的随机标准均匀数小于 $P_m$，则应用变异算子。

一旦一个被选中的染色体发生变异，就会对其应用 $k$-众数算子。设 $\Gamma$ 是一个染色体。$k$-众数算子基于以下两个步骤将 $\Gamma$ 变为另一个染色体 $\hat{\Gamma}$：

**更新簇中心** 给定簇隶属关系 $\Gamma$，簇 $C_j$ 的簇中心 $\mu_j$ 被更新为该簇的众数（见第10.1节）。设 $\hat{\mu}_j$ ($j = 0, 1, \cdots, k - 1$) 为更新后的簇中心。

**更新簇隶属关系** 给定簇中心 $\hat{\mu}_j$，簇隶属关系更新如下。$\Gamma$ 的第 $i$ 个分量 $\gamma_i$ 更新为

$$\hat{\gamma}_i = \underset{0 \le j \le k-1}{\text{argmin}} D_{sim}(\mathbf{x}_i, \hat{\mu}_j), \quad i = 0, 1, \cdots, n - 1.$$

如果一个簇是空的，则一条记录到该簇的距离被定义为 $\infty$。因此，非法染色体在应用 $k$-众数算子后仍然是非法的。

## 11.2 实现

在本节中，我们在Python中实现遗传 $k$-众数算法。与 $k$-均值和 $k$-原型算法不同，遗传 $k$-众数算法涉及无法向量化的操作。遗传 $k$-众数算法的Python代码可能非常慢。

遗传 $k$-众数算法的主函数实现如下：

```python
def gkmodes(X, k=3, pop=50, maxgen=100, c=1.5, cm=1.5, mprob=0.2):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    population = np.random.choice(k, pop*n).reshape(pop, n)
    vLoss = np.zeros((pop, 2))
    vFit = np.zeros(pop)
    for g in range(maxgen):
        # 计算损失、合法性比率
        for i in range(pop):
            vLoss[i,:] = loss(X, population[i,:], k)
        # 计算适应度
```

## 11.3 示例

在本节中，我们将遗传 $k$-modes 算法应用于一个真实数据集。由于该算法是为分类数据开发的，我们使用来自 UCI 机器学习仓库的小型大豆数据集 [210]。

在运行上一节给出的代码之前，我们需要通过运行以下代码来加载必要的库：

```python
import time
import numpy as np
from scipy import stats
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
```

要加载小型大豆数据集，我们运行以下代码：

```python
soybean_small = fetch_ucirepo(id=91)

X = soybean_small.data.features
y = soybean_small.data.targets
```

要将遗传 $k$-modes 算法应用于具有四个簇的大豆数据集，我们使用以下代码：

```python
begt = time.time()
cms, losses = gkmodes(X, k=4)
endt = time.time()
print(endt-begt)

bestInd = np.argmin(losses[:,0])
print(bestInd)
yhat = cms[bestInd,:]
cm1 = createCM(y, yhat)
print(cm1)
```

使用了其他参数的默认值。我们还测量了函数的运行时间。执行上述代码块后，我们看到以下输出：

```
332.85249972343445
1
      0   1   2   3
D1    0   0  10   0
D2    0   0   0  10
D3   10   0   0   0
D4    1  16   0   0
```

从输出中，我们看到 Python 程序大约花费了 332.85 秒来完成该算法。而 C++ 程序 [94] 完成相同的计算仅需约 10 秒。我们可以看到，Python 在处理循环时可能非常慢。从混淆矩阵中，我们看到遗传 $k$-modes 算法仅错误分类了一条记录。

要应用具有三个簇的算法，我们使用以下代码：

```python
begt = time.time()
cms2, losses2 = gkmodes(X, k=3)
endt = time.time()
print(endt-begt)

bestInd2 = np.argmin(losses2[:,0])
print(bestInd2)
yhat2 = cms2[bestInd2,:]
cm1 = createCM(y, yhat2)
print(cm1)
```

执行上述代码块后，我们看到以下输出：

```
304.3224980831146
0
    0  1  2
D1  0 10  0
D2  0  0 10
D3 10  0  0
D4 17  0  0
```

从输出中，我们看到 Python 程序大约花费了 304.32 秒来完成计算。

## 11.4 总结

在本章中，我们实现了遗传 $k$-modes 算法。我们还通过示例说明了该算法，并测试了变异概率的敏感性。遗传 $k$-modes 算法提高了 $k$-modes 算法的聚类准确性。然而，遗传 $k$-modes 算法的运行时间明显长于 $k$-modes 算法。Python 实现比 [94] 中给出的 C++ 实现慢约 30 倍。

本章实现的遗传 $k$-modes 算法是基于搜索的聚类算法之一。其他基于搜索的聚类算法包括遗传 $k$-means 算法 (GKA) [159] 和基于禁忌搜索方法的聚类算法 [90]。

# 12
## FSC 算法

在模糊聚类算法（如 $c$-means 算法）中，每条记录与每个簇都有一个模糊隶属度，表示该记录与簇的关联程度。在模糊子空间聚类 (FSC) 算法中，每个属性与每个簇都有一个模糊隶属度，表示该属性对簇的重要性程度。在本章中，我们将实现 FSC 算法 [89, 90]。

## 12.1 算法描述

FSC 算法是 $k$-means 算法在子空间聚类上的扩展。FSC 算法在 $k$-means 算法的距离度量上施加了权重。给定一个由 $n$ 条记录组成的数据集 $X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$，每条记录由 $d$ 个数值属性描述。回顾 $k$-means 算法的目标函数为

$$E = \sum_{j=0}^{k-1} \sum_{\mathbf{x} \in C_j} D_{euc}(\mathbf{x}, \boldsymbol{\mu}_j)^2 = \sum_{j=0}^{k-1} \sum_{\mathbf{x} \in C_j} \sum_{r=0}^{d-1} (x_r - \mu_{jr})^2,$$

其中 $C_0, C_1, \cdots, C_{k-1}$ 是 $k$ 个簇，$\boldsymbol{\mu}_j$ ($0 \le j \le k-1$) 是簇 $C_j$ 的中心，$D_{euc}(\cdot, \cdot)$ 是欧几里得距离，$x_r$ 和 $\mu_{jr}$ 分别是 $\mathbf{x}$ 和 $\boldsymbol{\mu}_j$ 的第 $r$ 个分量。

FSC 算法的目标函数定义为

$$E_{\alpha, \epsilon} = \sum_{j=0}^{k-1} \sum_{\mathbf{x} \in C_j} \sum_{r=0}^{d-1} w_{jr}^\alpha (x_r - \mu_{jr})^2 + \epsilon \sum_{j=0}^{k-1} \sum_{r=0}^{d-1} w_{jr}^\alpha, \quad (12.1)$$

其中 $\alpha \in (1, \infty)$ 是权重分量或模糊化因子，$\epsilon$ 是一个非常小的正实数，用于防止除零错误，$w_{jr}$ ($0 \le j \le k-1$, $0 \le r \le d-1$) 是所谓的模糊维度权重矩阵 $W$ 的 $(j, r)$ 项。一个 $k \times d$ 的权重矩阵 $W$ 满足以下条件：

$$w_{jr} \in [0, 1], \quad 0 \le j \le k-1, 0 \le r \le d-1, \quad (12.2a)$$

## 算法描述

FSC算法试图通过迭代过程最小化公式(12.1)中定义的目标函数。该迭代过程与$k$-均值算法非常相似。也就是说，FSC算法在给定模糊维度权重矩阵的情况下重复更新聚类中心，并在给定聚类中心的情况下重复更新模糊维度权重矩阵。

在开始时，FSC算法通过随机选择$k$个不同的记录来初始化聚类中心，并将模糊维度权重矩阵初始化为相等值，即对于$j = 0, 1, \cdots, k-1$，$r = 0, 1, \cdots, d-1$，$w_{jr}^{(0)} = \frac{1}{d}$。假设$\boldsymbol{\mu}_j^{(0)} (j = 0, 1, \cdots, k-1)$是初始聚类中心。然后，FSC算法根据初始聚类中心和初始模糊维度权重矩阵，按如下方式更新聚类$C_0, C_1, \cdots, C_{k-1}$：

$$C_j^{(0)} = \left\{ \mathbf{x} \in X : D_{\text{euc}} \left( \mathbf{x}, \boldsymbol{\mu}_j^{(0)}, W^{(0)} \right) = \min_{0 \leq l \leq k-1} D_{\text{euc}} \left( \mathbf{x}, \boldsymbol{\mu}_l^{(0)}, W^{(0)} \right) \right\}, \tag{12.3}$$

对于$j = 0, 1, \cdots, k-1$，其中

$$D_{\text{euc}} \left( \mathbf{x}, \boldsymbol{\mu}_l^{(0)}, W^{(0)} \right) = \sum_{r=0}^{d-1} \left( w_{lr}^{(0)} \right)^{\alpha} \left( x_r - \mu_{lr}^{(0)} \right)^2, \quad 0 \leq l \leq k-1. \tag{12.4}$$

然后，FSC算法根据聚类中心和聚类，按照以下公式更新模糊维度权重矩阵：

$$w_{jr}^{(1)} = \left[ \sum_{l=0}^{d-1} \left( \frac{\sum_{\mathbf{x} \in C_j^{(0)}} \left( x_r - \mu_{jr}^{(0)} \right)^2 + \epsilon}{\sum_{\mathbf{x} \in C_j^{(0)}} \left( x_l - \mu_{jl}^{(0)} \right)^2 + \epsilon} \right)^{\frac{1}{\alpha-1}} \right]^{-1} = \frac{\left( \sum_{\mathbf{x} \in C_j^{(0)}} \left( x_r - \mu_{jr}^{(0)} \right)^2 + \epsilon \right)^{-\frac{1}{\alpha-1}}}{\sum_{l=0}^{d-1} \left( \sum_{\mathbf{x} \in C_j^{(0)}} \left( x_l - \mu_{jl}^{(0)} \right)^2 + \epsilon \right)^{-\frac{1}{\alpha-1}}} \tag{12.5}$$

对于$j = 0, 1, \cdots, k-1$和$r = 0, 1, \cdots, d-1$。

一旦模糊维度权重矩阵更新完毕，FSC算法将根据模糊维度权重矩阵和聚类，按照以下公式更新聚类中心：

$$\mu_{jr}^{(1)} = \frac{\sum_{\mathbf{x} \in C_j^{(0)}} x_r}{\left| C_j^{(0)} \right|} \tag{12.6}$$

对于$j = 0, 1, \cdots, k-1$和$r = 0, 1, \cdots, d-1$。

FSC算法重复上述三个步骤，直到两次迭代之间目标函数的变化很小或达到最大迭代次数。

## 12.2 实现

FSC算法的实现与$k$-均值算法和$c$-均值算法的实现类似。以下代码实现了FSC算法：

```python
def fsc(X, k=3, alpha=2, tol=1e-6, maxit=100):
    if alpha <= 1:
        raise ValueError("Invalid alpha")
    X = np.ascontiguousarray(X)
    n, d = X.shape
    epsilon = 1e-8
    ind = np.random.choice(n, k, replace=False)
    clusterCenters = X[ind,:]
    featureWeight = np.ones((k, d)) / d
    dm = np.zeros((n, k))
    for i in range(k):
        dm[:,i] = np.sum(np.multiply(np.square(X-clusterCenters[i,:]), d**(-alpha)), axis=1)
    clusterMembership = np.argmin(dm, axis=1)
    objectiveValue = np.sum(dm[list(range(n)), clusterMembership]).item()
    numIter = 1
    while numIter < maxit:
        # update feature weight
        for i in range(k):
            bInd = clusterMembership==i
            if np.any(bInd):
                dv = np.pow(np.sum(np.square(X[bInd,:]-clusterCenters[i,:])+epsilon, axis=0), -1/(alpha-1))
                featureWeight[i,:] = dv / np.sum(dv)
            else:
                featureWeight[i,:] = 1/d
        # update cluster centers
        for i in range(k):
            bInd = clusterMembership==i
            if np.any(bInd):
                clusterCenters[i,:] = np.mean(X[bInd], axis=0)
            else:
                clusterCenters[i,:] = X[np.random.randint(0, n),:]
        # update cluster membership
        for i in range(k):
            dm[:,i] = np.sum(np.multiply(np.square(X-clusterCenters[i,:]), featureWeight[clusterMembership,:]**alpha), axis=1)
        clusterMembership = np.argmin(dm, axis=1)
        objectiveValue_ = objectiveValue
        objectiveValue = np.sum(dm[list(range(n)), clusterMembership]).item()
        numIter += 1
        if np.abs(objectiveValue-objectiveValue_) < tol:
            break;
    return clusterMembership, clusterCenters, featureWeight, objectiveValue, numIter
```

聚类中心的初始化方式与$k$-均值算法和$c$-均值算法类似。特征权重初始化为$1/d$，其中$d$是特征的数量。

在每次迭代过程中，我们更新特征权重、聚类中心和聚类成员关系。我们计算目标函数值并与前一个值进行比较。如果两个连续值之间的绝对差小于容差，我们就终止迭代过程。使用向量化操作来提高性能。

由于FSC算法也使用随机初始聚类中心，我们可以多次运行该算法以获得最佳运行结果。以下代码实现了该算法的多次运行：

```python
def fsc2(X, k=3, alpha=2, numrun=10, maxit=100):
    bestCM, bestCC, bestFW, bestOV, bestIters = fsc(X, k=k, alpha=alpha, maxit=maxit)
    print([bestOV, bestIters])
    for i in range(numrun-1):
        cm, cc, fw, ov, iters = fsc(X, k=k, alpha=alpha, maxit=maxit)
        print([ov, iters])
        if ov < bestOV:
            bestCM, bestCC, bestFW, bestOV, bestIters = cm, cc, fw, ov, iters
    return bestCM, bestCC, bestFW, bestOV, bestIters
```

## 12.3 示例

在本节中，我们将上一节实现的FSC算法应用于一个合成数据集和Iris数据集。

在继续应用FSC算法之前，我们首先通过执行以下代码块来加载必要的库：

```python
import numpy as np
import matplotlib.pyplot as plt
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
from kmeans import kmeans2
```

Python模块dcutil包含在清单6.1中定义的函数createCM。我们可以直接从模块导入该函数，而无需复制函数代码。我们还从模块kmeans导入函数kmeans2。

为了说明FSC算法的性能，我们创建了一个在子空间中嵌入聚类的合成数据集。我们可以按照以下方式创建这样的数据集：

```python
np.random.seed(1)
X = np.zeros((300, 3))
y = np.zeros(300, dtype=int)
for i in range(3):
    ind = [100*i+j for j in range(100)]
    X[ind,:] = np.random.rand(100,3)*2 + 4*i
    X[ind,i] = np.random.rand(100)*12
    y[ind] = i
ind = np.random.permutation(list(range(300)))
X = X[ind,:]
y = y[ind]
```

执行上述代码块将创建一个包含三个子空间聚类的数据集。我们可以按照以下方式绘制数据集：

```python
fig = plt.figure(figsize=(5, 5))
ax = fig.add_subplot(projection='3d')
ax.scatter(X[:,0], X[:,1],X[:,2], color="k", s=12)
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('z')
plt.savefig("3d.pdf", bbox_inches='tight')
```

图12.1显示了生成的数据集。

为了将FSC算法应用于合成数据集，我们运行以下代码块：

![](img/ab21f79495ffaae41f225e932548e301_181_0.png)

图12.1：一个包含三个子空间聚类的合成数据集。

```python
yhat, cc, fw, ov, iters = fsc2(X, k=3, alpha=2)
cm1 = createCM(y, yhat)
print([ov, iters])
print(cm1)
print(np.array_str(fw, precision=4, suppress_small=True))
```

执行上述代码后，我们看到以下输出：

```
[144.9954802577933, 6]
[134.7169446057925, 17]
[227.57681283348646, 6]
[109.39339832420217, 9]
[200.07942734318306, 11]
[229.05591137401333, 100]
[136.70664242925852, 9]
[243.740544549417, 7]
[126.38228696270194, 10]
[109.39339832420217, 8]
```

从输出结果中，我们看到两个子空间聚类被正确识别。有一个子空间聚类未被完全恢复。聚类的子空间维度通过特征权重被正确识别。图12.2展示了FSC算法获得的聚类结果。

![](img/ab21f79495ffaae41f225e932548e301_182_0.png)

我们可以对合成数据集多次应用$k$-均值算法，如下所示：

```
1 yhat, bcc, bov, biters = kmeans2(X)
2 cm2 = createCM(y, yhat)
3 print([bov, biters])
4 print(cm2)
```

![](img/ab21f79495ffaae41f225e932548e301_183_0.png)

图12.3：由$k$-均值算法获得的聚类。

我们看到以下输出：

```
1  [3272.75753139638, 6]
2  [3307.157048793695, 11]
3  [3093.6628681540224, 5]
4  [3045.743807105996, 5]
5  [3362.2320027642445, 5]
6  [3093.6628681540224, 6]
7  [3093.6628681540224, 8]
8  [3392.207762740887, 9]
9  [3045.743807105996, 5]
10 [3045.743807105996, 5]
11 [3045.743807105996, 5]
12      0  1  2
13 0    0  0  100
14 1    0  69  31
15 2   53  47   0
```

得到的混淆矩阵显示，有两个子空间聚类未被完全恢复。图12.3展示了由$k$-均值算法获得的聚类结果。

以下代码展示了如何将FSC算法应用于鸢尾花数据集：

```
1 iris = fetch_uci_repo(id=53)
2 X = iris.data.features
3 y = iris.data.targets
4 
5 yhat, cc, fw, ov, iters = fsc2(X, k=3, alpha=3)
6 cm1 = createCM(y, yhat)
7 print([ov, iters])
8 print(cm1)
9 print(np.array_str(fw, precision=4, suppress_small=True))
```

执行上述代码块得到以下输出：

```
1  [0.8286676232227034, 10]
2  [0.888924195786221, 8]
3  [0.8286676232227034, 16]
4  [0.8286676232227034, 10]
5  [0.888924195786221, 8]
6  [0.888924195786221, 9]
7  [1.5975066713188142, 5]
8  [0.8286676232227034, 7]
9  [0.8286676232227034, 14]
10 [0.8286676232227034, 14]
11 [0.8286676232227034, 10]
12           0    1    2
13 Iris-setosa      0   50    0
14 Iris-versicolor  48    0    2
15 Iris-virginica    4    0   46
16 [[0.1544 0.2564 0.1583 0.4309]
17  [0.138  0.1277 0.2804 0.4538]
18  [0.1523 0.3082 0.1652 0.3743]]
```

得到的混淆矩阵显示，FSC算法仅错误分类了六条记录。

## 12.4 总结

在本章中，我们实现了FSC算法，并通过几个示例对该算法进行了说明。FSC算法是$k$-均值算法在子空间聚类方面的扩展。FSC算法还将模糊集的思想应用于属性选择。FSC算法不是简单地判断一个属性是否与某个聚类相关，而是为该属性分配一个权重，以表示该属性的重要性。关于FSC算法和其他相关算法（例如，用于子空间聚类的均值漂移算法）的更多信息，可以在[89]和[90]中找到。

# 13 高斯混合算法

基于高斯混合模型的聚类是一种经典且强大的方法。[38]总结了十六种高斯混合模型，从而产生了十六种聚类算法。这十六种高斯混合模型基于对分量方差矩阵的不同假设。四种常用的高斯混合模型是[38]：

- (a) 对分量方差矩阵$\Sigma_0, \Sigma_1, \cdots$, 和$\Sigma_{k-1}$不施加任何限制；
- (b) $\Sigma_0 = \Sigma_1 = \cdots = \Sigma_{k-1} = \Sigma$；
- (c) $\Sigma_0 = \Sigma_1 = \cdots = \Sigma_{k-1} = \text{Diag}(\sigma_0^2, \sigma_1^2, \cdots, \sigma_{d-1}^2)$，其中$\sigma_0, \sigma_1, \cdots, \sigma_{d-1}$未知；
- (d) $\Sigma_0 = \Sigma_1 = \cdots = \Sigma_{k-1} = \text{Diag}(\sigma^2, \sigma^2, \cdots, \sigma^2)$，其中$\sigma$未知。

在本章中，我们基于第一种高斯混合模型（即最通用的一种）实现聚类算法。

## 13.1 算法描述

设$X = \{\mathbf{x}_0, \mathbf{x}_1, \cdots, \mathbf{x}_{n-1}\}$是一个包含$n$条记录的数值型数据集，每条记录由$d$个数值属性描述。在高斯混合模型中，数据集$X$中的每条记录被假定为从一个由以下概率密度函数表征的分布中抽取的样本[38]：

$$f(\mathbf{x}) = \sum_{j=0}^{k-1} p_j \Phi(\mathbf{x} | \boldsymbol{\mu}_j, \Sigma_j), \quad (13.1)$$

其中$\boldsymbol{\mu}_j$是第$j$个分量的均值，$\Sigma_j$是第$j$个分量的方差，$p_j$是第$j$个分量的混合比例，$\Phi$是多元高斯分布的概率密度函数。

公式(13.1)中的混合比例$p_0, p_1, \cdots, p_{k-1}$满足以下条件：

- (a) 对于$j = 0, 1, \cdots, k-1$，$p_j \in (0, 1)$；
- (b) 混合比例之和等于1，即
$$\sum_{j=0}^{k-1} p_j = 1.$$

多元高斯分布的概率密度函数定义为

$$\Phi(\mathbf{x}|\boldsymbol{\mu}, \Sigma) = \frac{1}{\sqrt{(2\pi)^d |\Sigma|}} \exp \left( -\frac{1}{2} (\mathbf{x} - \boldsymbol{\mu})^T \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu}) \right), \quad (13.2)$$

其中$\boldsymbol{\mu}$是均值，$\Sigma$是方差矩阵，$|\Sigma|$是$\Sigma$的行列式。这里我们假设$\mathbf{x}$和$\boldsymbol{\mu}$是列向量。

基于高斯混合模型对数据集聚类有两种方法[38]：混合方法和分类方法。在混合方法中，似然函数在混合参数（即$\boldsymbol{\mu}_j$和$\Sigma_j$）上最大化。在分类方法中，似然函数不仅在混合参数上最大化，还在每条记录的混合分量来源的识别标签上最大化。

在本章中，我们基于第一种方法（即混合方法）实现基于高斯混合模型的聚类算法。在这种方法中，需要估计的参数是

$$\Theta = (p_0, p_1, \cdots, p_{k-1}, \boldsymbol{\mu}_0, \boldsymbol{\mu}_1, \cdots, \boldsymbol{\mu}_{k-1}, \Sigma_0, \Sigma_1, \cdots, \Sigma_{k-1}).$$

我们使用EM算法[178]通过最大化对数似然来估计这些参数。给定数据集$X$，对数似然定义为

$$\mathcal{L}(\Theta; X) = \sum_{i=0}^{n-1} \ln \left( \sum_{j=0}^{k-1} p_j \Phi(\mathbf{x}_i | \boldsymbol{\mu}_j, \Sigma_j) \right). \quad (13.3)$$

为了估计参数$\Theta$，EM算法从一个初始参数$\Theta^{(0)}$开始，并重复执行E步和M步，直到收敛或达到最大迭代次数。在E步中，根据以下公式计算$\mathbf{x}_i$来自第$j$个分量的条件概率$t_j(\mathbf{x}_i)$（$0 \le j \le k-1$，$0 \le i \le n-1$）[38]：

$$t_j(\mathbf{x}_i) = \frac{p_j \Phi(\mathbf{x}_i | \boldsymbol{\mu}_j, \Sigma_j)}{\sum_{s=0}^{k-1} p_s \Phi(\mathbf{x}_i | \boldsymbol{\mu}_s, \Sigma_s)}, \quad (13.4)$$

其中$p_j, \boldsymbol{\mu}_j, \Sigma_j$（$0 \le j \le k-1$）是$\Theta$的当前估计值。

在M步中，根据以下公式，基于条件概率$t_j(\mathbf{x}_i)$（$0 \le j \le k-1$，$0 \le i \le n-1$）估计参数$\Theta$[38]：

$$p_j = \frac{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)}{\sum_{s=0}^{k-1} \sum_{i=0}^{n-1} t_s(\mathbf{x}_i)}, \quad (13.5a)$$

$$\boldsymbol{\mu}_j = \frac{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)\mathbf{x}_i}{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)}, \quad (13.5b)$$

$$\Sigma_j = \frac{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)(\mathbf{x}_i - \boldsymbol{\mu}_j) \cdot (\mathbf{x}_i - \boldsymbol{\mu}_j)^T}{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)} = \frac{1}{\sum_{i=0}^{n-1} t_j(\mathbf{x}_i)} \begin{pmatrix} t_j(\mathbf{x}_1)(\mathbf{x}_1 - \boldsymbol{\mu}_j)^T \\ t_j(\mathbf{x}_2)(\mathbf{x}_2 - \boldsymbol{\mu}_j)^T \\ \vdots \\ t_j(\mathbf{x}_n)(\mathbf{x}_n - \boldsymbol{\mu}_j)^T \end{pmatrix}^T \begin{pmatrix} (\mathbf{x}_1 - \boldsymbol{\mu}_j)^T \\ (\mathbf{x}_2 - \boldsymbol{\mu}_j)^T \\ \vdots \\ (\mathbf{x}_n - \boldsymbol{\mu}_j)^T \end{pmatrix}, \quad (13.5c)$$

其中$j = 0, 1, \cdots, k-1$。

在我们的实现中，初始参数$\Theta^{(0)}$选择如下：

$$p_j = \frac{1}{k}, \quad (13.6a)$$

$$\boldsymbol{\mu}_j = \mathbf{x}_{i_j}, \quad (13.6b)$$

$$\Sigma_j = \text{Diag}(\sigma_0^2, \sigma_1^2, \cdots, \sigma_{d-1}^2), \quad (13.6c)$$

其中$j = 0, 1, \cdots, k-1$，$i_j$（$0 \le j \le k-1$）是从$\{0, 1, \cdots, n-1\}$中随机选择的整数，并且

$$\sigma_s^2 = \frac{1}{n-1} \sum_{i=0}^{n-1} x_{is}^2 - \frac{1}{n(n-1)} \left( \sum_{i=0}^{n-1} x_{is} \right)^2, \quad s = 0, 1, \cdots, d-1.$$

这里$x_{is}$是$\mathbf{x}_i$的第$s$个分量，$\sigma_s^2$是第$s$个属性的样本方差。

一旦参数$\Theta$由EM算法确定，聚类成员关系$\gamma_0, \gamma_1, \cdots, \gamma_{n-1}$可以从公式(13.4)推导如下：

$$\gamma_i = \underset{0 \le j \le k-1}{\text{argmax}} \ t_j(\mathbf{x}_i), \quad i = 0, 1, \cdots, n-1. \quad (13.7)$$

## 13.2 实现

在本节中，我们将借助 NumPy 和 SciPy 库，在 Python 中实现高斯混合聚类算法。与 $k$-均值算法类似，高斯混合聚类算法可以按如下方式实现：

```python
def gmc(X, k=3, tol=1e-8, maxit=100):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    mixingProp = np.ones(k) / k
    ind = np.random.choice(n, k, replace=False)
    clusterCenters = X[ind,:]
    varianceMatrices = [np.diag(np.var(X, axis=0))] * k
    density = np.zeros((n, k))
    for i in range(k):
        density[:,i] = mixingProp[i]*multivariate_normal(
            mean=clusterCenters[i,:], cov=varianceMatrices[
            i]).pdf(X)
    conditionalProb = density / np.sum(density, axis=1,
        keepdims=True)
    logLikelihood = np.sum(np.log(np.sum(density, axis=1))).item()
    numIter = 1
    while numIter < maxit:
        # M-step
        dv = np.sum(conditionalProb, axis=0)
        mixingProp = dv / np.sum(dv)
        for i in range(k):
            clusterCenters[i,:] = np.sum(X*conditionalProb
                [:,i].reshape((n,1)), axis=0)/np.sum(
                conditionalProb[:,i])
            Xc = X - clusterCenters[i,:]
            varianceMatrices[i] = np.matmul(np.transpose(Xc)
                , Xc * conditionalProb[:,i].reshape((n,1))
                )/np.sum(conditionalProb[:,i])
        # E-step
        density = np.zeros((n, k))
        for i in range(k):
            density[:,i] = mixingProp[i]*
                multivariate_normal(mean=clusterCenters[i
                ,:], cov=varianceMatrices[i]).pdf(X)
        conditionalProb = density / np.sum(density, axis=1,
            keepdims=True)
        logLikelihood_ = logLikelihood
        logLikelihood = np.sum(np.log(np.sum(density, axis
            =1))).item()
        numIter += 1
        if np.abs(logLikelihood - logLikelihood_) < tol:
            break;
    return conditionalProb, clusterCenters, mixingProp,
        logLikelihood, numIter
```

在第 4-7 行，我们初始化参数，包括混合比例、聚类中心和协方差矩阵。在第 8-12 行，我们根据参数的初始值计算条件概率和对数似然函数值。

在迭代过程中，我们交替重复 M 步和 E 步来更新参数。当两次连续迭代的对数似然函数值的绝对差小于容差时，迭代过程终止。

在我们的实现中，我们使用 SciPy 库中的 `multivariate_normal` 来计算多元正态分布的概率密度函数。我们尽量避免使用循环，以提高程序的速度。

以下 Python 函数实现了高斯混合聚类算法的多次运行：

```python
def gmc2(X, k=3, numrun=10, maxit=100):
    bestCP, bestCC, bestMP, bestLL, bestIters = gmc(X, k,
        maxit)
    vLL = np.zeros(numrun)
    vLL[0] = bestLL
    for i in range(numrun-1):
        cp, cc, mp, ll, iters = gmc(X, k, maxit)
        vLL[i+1] = ll
        if ll > bestLL:
            bestCP, bestCC, bestMP, bestLL, bestIters = cp,
                cc, mp, ll, iters
    return bestCP, bestCC, bestMP, bestLL, bestIters, vLL
```

与 $k$-均值算法不同，高斯混合聚类算法试图最大化对数似然函数，该函数作为目标函数。因此，最佳运行被确定为具有最大对数似然函数值的运行。

## 13.3 示例

在本节中，我们将上一节实现的高斯混合聚类算法应用于一个合成数据集和鸢尾花数据集。在展示示例之前，我们需要通过运行以下代码来加载必要的库：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import multivariate_normal
from sklearn.datasets import make_blobs
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
```

![img](img/ab21f79495ffaae41f225e932548e301_191_0.png)

图 13.1：高斯混合聚类算法在合成数据集上产生的聚类。聚类中心由三角形表示。

首先，让我们用一个合成数据集来演示高斯混合聚类算法。为此，我们使用以下代码：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

bcp, bcc, bmp, bll, biters, vLL = gmc2(X, k=3, numrun=100)
yhat = np.argmax(bcp, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
print([bll, biters])
```

在上面的代码中，我们运行高斯混合聚类算法 100 次。执行上述代码，我们看到以下输出：

```
      0     1     2
0     0   100     0
1     0     0   100
2    99     1     0
[-1210.3400278163012, 3]
```

从生成的混淆矩阵中，我们看到只有一条记录被错误分类。最佳对数似然函数值约为 −1210.34，最佳运行在三次迭代后终止。图 13.1 显示了高斯混合聚类算法在合成数据集上最佳运行获得的三个聚类。

![img](img/ab21f79495ffaae41f225e932548e301_192_0.png)

图 13.2：高斯混合聚类算法在合成数据集上 100 次运行的对数似然函数值。

我们可以绘制 100 次运行的对数似然函数值，如下所示：

```python
fig, ax = plt.subplots(1, 1, figsize=(6, 4))
ax.scatter(range(len(vLL)), vLL, color="black")
ax.set_xlabel("Run number")
ax.set_ylabel("log-likelihood")
fig.savefig("300ll.pdf", bbox_inches='tight')
```

图 13.2 显示了生成的图表。从图中，我们看到 100 次运行的对数似然函数值变化很大。这表明高斯混合聚类算法对初始聚类中心敏感。

为了将高斯混合聚类算法应用于鸢尾花数据集 100 次，我们使用以下代码：

```python
iris = fetch_ucirepo(id=53)
X = iris.data.features
y = iris.data.targets

bcp, bcc, bmp, bll, biters, vLL = gmc2(X, k=3, numrun=100)
yhat = np.argmax(bcp, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
print([bll, biters])
```

执行上述代码块得到以下输出：

```
                  0    1    2
Iris-setosa       50    0    0
Iris-versicolor    0    3   47
Iris-virginica     0   44    6
[-204.81921785043306, 3]
```

从输出中，我们看到在最佳运行中有 9 条记录被错误分类，该运行经过三次迭代后终止。

图 13.3 显示了高斯混合聚类算法在鸢尾花数据集上 100 次运行的对数似然函数值。对数似然函数值的范围很大，表明高斯混合聚类算法对初始聚类中心敏感。

![img](img/ab21f79495ffaae41f225e932548e301_193_0.png)

图 13.3：高斯混合聚类算法在鸢尾花数据集上 100 次运行的对数似然函数值。

## 13.4 总结

在本章中，我们实现了 [38] 中总结的高斯混合聚类算法之一。高斯混合聚类算法是基于模型的聚类算法。基于模型的聚类是聚类分析的一种主要方法，有着悠久的历史。[27] 综述了基于概率模型的聚类分析。关于基于模型聚类的最新工作可以在 [276] 中找到。

## 14 KMTD 算法

KMTD（基于 $t$-分布的 $k$-均值型聚类）算法 [258] 是一种为聚类噪声数据而开发的基于模型的聚类算法。在本章中，我们将介绍 KMTD 算法及其实现。

### 14.1 算法描述

KMTD 算法的动机源于 $k$-均值算法如何从高斯混合模型推导而来 [258]。在 KMTD 算法中，假设数据点是从一个特殊的多元 $t$-混合模型中抽取的。由于 $t$-分布比高斯分布具有更重的尾部，因此预计 KMTD 算法在处理噪声数据时比高斯混合聚类更稳健。

为了描述 $t$-混合模型（TMM），我们令 $f(\mathbf{x}; \nu, \boldsymbol{\mu}, \boldsymbol{\Sigma})$ 为参数为 $\nu$、$\boldsymbol{\mu}$、$\boldsymbol{\Sigma}$ 的多元 $t$-分布的概率密度函数。该概率密度函数定义为 [101]：

$$f(\mathbf{x}; \nu, \boldsymbol{\mu}, \boldsymbol{\Sigma}) = \frac{\Gamma\left(\frac{\nu+d}{2}\right)\left[1+\frac{1}{\nu}(\mathbf{x}-\boldsymbol{\mu})^T \boldsymbol{\Sigma}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right]^{-\frac{\nu+d}{2}}}{\Gamma\left(\frac{\nu}{2}\right) \nu^{\frac{d}{2}} \pi^{\frac{d}{2}}|\boldsymbol{\Sigma}|^{\frac{1}{2}}}, \quad (14.1)$$

其中 $\Gamma(\cdot)$ 是伽马函数，$d$ 表示数据的维度。值得指出的是，$t$-分布的协方差矩阵不是 $\boldsymbol{\Sigma}$，而是 $\frac{\nu}{\nu-2} \boldsymbol{\Sigma}$，仅当 $\nu > 2$ 时存在。

多元 $t$-分布混合的概率密度函数可以表示为：

$$f(\mathbf{x}) = \sum_{l=0}^{k-1} p_l f(\mathbf{x}; \nu_l, \boldsymbol{\mu}_l, \boldsymbol{\Sigma}_l), \quad (14.2)$$

其中 $k$ 是分量数，$p_l$ 是满足以下条件的正系数

$$\sum_{l=0}^{k-1} p_l = 1. \quad (14.3)$$

KMTD算法是通过假设TMM（t-混合模型）的一个特例推导出来的，该特例中混合分量是球形的且共享相同的参数$\Sigma$，即$\Sigma_l = \sigma^2 \mathbf{I}$且$\nu_l = \nu$，其中$l = 0, 1, \dots, k-1$，$\mathbf{I}$是$d \times d$单位矩阵，$\sigma > 0$，$\nu > 0$。特殊t-分布的概率密度函数为

$$f(\mathbf{x}; \nu, \boldsymbol{\mu}, \sigma) = \frac{\Gamma\left(\frac{\nu+d}{2}\right) \left[1 + \frac{1}{\nu\sigma^2} \|\mathbf{x} - \boldsymbol{\mu}\|^2\right]^{-\frac{\nu+d}{2}}}{\Gamma\left(\frac{\nu}{2}\right) \nu^{\frac{d}{2}} \pi^{\frac{d}{2}} \sigma^d}, \quad (14.4)$$

其中$\|\cdot\|$表示$L_2$范数。

该特殊TMM具有以下参数：

$$\Theta = (p_0, p_1, \dots, p_{k-1}, \boldsymbol{\mu}_0, \boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_{k-1}).$$

t-分布的参数$\nu$和$\sigma$由用户指定。与高斯混合聚类算法类似，我们使用EM算法进行参数估计。

设$X$为表示数据的随机变量，$Z$为表示$X$聚类隶属关系的潜变量。即，如果$X$由第$j$个分量生成，则$Z = j$，其中$0 \le j \le k-1$。设$D = \{\mathbf{x}_0, \mathbf{x}_1, \dots, \mathbf{x}_{n-1}\}$为包含$n$个观测值的集合。

在E步中，我们计算$\Theta$的对数似然函数关于给定数据$D$和当前参数估计$\Theta'$的$Z$的条件分布的期望值。具体计算如下：

$$\begin{aligned} \mathcal{L}(\Theta|D, \Theta') &= E\left[\ln \prod_{i=0}^{n-1} f(\mathbf{x}_i; \nu, \boldsymbol{\mu}, \sigma^2 \mathbf{I}) \middle| \Theta'\right] \\ &= E\left[\sum_{i=0}^{n-1} \ln f(\mathbf{x}_i; \nu, \boldsymbol{\mu}, \sigma^2 \mathbf{I}) \middle| \Theta'\right] \\ &= E\left[\sum_{i=0}^{n-1} \ln \left(\sum_{j=0}^{k-1} P(Z=j) f(\mathbf{x}_i; \nu_j, \boldsymbol{\mu}_j, \sigma^2 \mathbf{I})\right) \middle| \Theta'\right] \\ &= \sum_{i=0}^{n-1} \ln \left(\sum_{j=0}^{k-1} p_j f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_j, \sigma)\right), \quad (14.5) \end{aligned}$$

这正是对数似然。这里$p_j = P(Z = j)$，其中$j = 0, 1, \dots, k-1$。

给定当前参数估计的分配条件概率计算如下。利用贝叶斯法则，我们可以计算$Z_i$的条件概率：

$$P(Z_i = l|X_i = \mathbf{x}_i, \Theta) = \frac{P(Z_i = l, X_i = \mathbf{x}_i|\Theta)}{P(X_i = \mathbf{x}_i|\Theta)} = \frac{P(X_i = \mathbf{x}_i|Z_i = l, \Theta)P(Z_i = l)}{P(X_i = \mathbf{x}_i|\Theta)} = \frac{f(\mathbf{x}_i; \nu_l, \boldsymbol{\mu}_l, \boldsymbol{\Sigma}_l)p_l}{\sum_{h=1}^k p_h f(\mathbf{x}_i; \nu_h, \boldsymbol{\mu}_h, \boldsymbol{\Sigma}_h)}. \quad (14.6)$$

结合公式(14.6)和公式(14.4)，我们可以计算条件概率如下：

$$\gamma_{i,l} = P(Z_i = l|X_i = \mathbf{x}_i) = \frac{p_l \left[1 + \frac{1}{\nu \sigma^2} \|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2\right]^{-\frac{\nu+d}{2}}}{\sum_{h=0}^{k-1} p_h \left[1 + \frac{1}{\nu \sigma^2} \|\mathbf{x}_i - \boldsymbol{\mu}_h\|^2\right]^{-\frac{\nu+d}{2}}} = \frac{p_l \left[\nu \sigma^2 + \|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2\right]^{-\frac{\nu+d}{2}}}{\sum_{h=0}^{k-1} p_h \left[\nu \sigma^2 + \|\mathbf{x}_i - \boldsymbol{\mu}_h\|^2\right]^{-\frac{\nu+d}{2}}}. \quad (14.7)$$

在M步中，我们通过固定$\gamma_{i,l}$来最大化对数似然函数以估计参数。注意，权重系数受公式(14.3)给出的条件约束。使用拉格朗日乘数法，我们最大化以下目标函数：

$$L_2(\boldsymbol{\mu}_0, \dots, \boldsymbol{\mu}_{k-1}, p_0, \dots, p_{k-1}, \lambda) = \sum_{i=0}^{n-1} \ln \left(\sum_{j=0}^{k-1} p_j f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_j, \sigma)\right) - \lambda \left(\sum_{l=0}^{k-1} p_l - 1\right). \quad (14.8)$$

将$L_2$关于$p_l$和$\lambda$的偏导数设为零，我们得到：

$$\frac{\partial L_2}{\partial p_l} = \sum_{i=0}^{n-1} \frac{f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_l, \sigma)}{\sum_{h=1}^k p_h f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_h, \sigma)} - \lambda = 0.$$

将公式(14.7)代入上式，得到：

$$\sum_{i=0}^{n-1} \frac{\gamma_{i,l}}{p_l} - \lambda = 0. \quad (14.9)$$

结合公式(14.9)和公式(14.3)，我们得到：

$$p_l = \frac{1}{n} \sum_{i=0}^{n-1} \gamma_{i,l}, \quad l = 0, 1, 2, \dots, k-1. \quad (14.10)$$

类似地，将$L_2$关于$\boldsymbol{\mu}_l$的偏导数设为零，我们得到：

$$\frac{\partial L_2}{\partial \boldsymbol{\mu}_l} = \sum_{i=0}^{n-1} \frac{p_l f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_l, \sigma) \frac{-\frac{2}{\nu\sigma^2}(\mathbf{x}_i - \boldsymbol{\mu}_l)^T}{1 + \frac{1}{\nu\sigma^2}\|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2}}{\sum_{h=0}^{k-1} p_h f(\mathbf{x}_i; \nu, \boldsymbol{\mu}_l, \sigma)} = 0.$$

结合公式(14.9)和上式，得到：

$$\sum_{i=0}^{n-1} \gamma_{i,l} \frac{-\frac{2}{\nu\sigma^2}(\mathbf{x}_i - \boldsymbol{\mu}_l)^T}{1 + \frac{1}{\nu\sigma^2}\|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2} = 0$$

或

$$\boldsymbol{\mu}_l = \frac{\sum_{i=0}^{n-1} \frac{\gamma_{i,l} \mathbf{x}_i}{\nu\sigma^2 + \|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2}}{\sum_{i=0}^{n-1} \frac{\gamma_{i,l}}{\nu\sigma^2 + \|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2}}. \tag{14.11}$$

尽管公式(14.11)没有给出$\boldsymbol{\mu}_l$的显式解，但它提供了一个求解$\boldsymbol{\mu}_l$的递归公式。

在KMTD算法中，参数$\nu$和$\sigma$由用户指定。这两个参数在聚类过程中不从数据中估计。

## 14.2 实现

KMTD算法的实现与高斯混合聚类算法（参见第13.2节）类似。以下函数实现了KMTD算法：

```python
def kmtd(X, k=3, nu=3, sigma=None, tol=1e-8, maxit=100):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    mixingProp = np.ones(k) / k
    ind = np.random.choice(n, k, replace=False)
    clusterCenters = X[ind,:]
    if sigma is None:
        sigma = np.sqrt(np.mean(np.var(X, axis=0))*(nu-2)/nu)
    density = np.zeros((n, k))
    for i in range(k):
        density[:,i] = mixingProp[i]*multivariate_t(loc=clusterCenters[i,:], shape=sigma**2*np.eye(d), df=nu).pdf(X)
    conditionalProb = density / np.sum(density, axis=1, keepdims=True)
    logLikelihood = np.sum(np.log(np.sum(density, axis=1)))
    dm = np.zeros((n,k))
    numIter = 1
    while numIter < maxit:
        # M-step
        dv = np.sum(conditionalProb, axis=0)
        mixingProp = dv / np.sum(dv)
        for i in range(k):
            dm[:,i] = np.sum(np.square(X-clusterCenters[i,:]), axis=1)
        for i in range(k):
            vw = conditionalProb[:,i]/(nu*sigma**2 + dm[:,i])
            clusterCenters[i,:] = np.sum(X*vw.reshape((n,1)), axis=0)/np.sum(vw)
        # E-step
        density = np.zeros((n, k))
        for i in range(k):
            density[:,i] = mixingProp[i]*multivariate_t(loc=clusterCenters[i,:], shape=sigma**2*np.eye(d), df=nu).pdf(X)
        conditionalProb = density / np.sum(density, axis=1, keepdims=True)
        logLikelihood_ = logLikelihood
        logLikelihood = np.sum(np.log(np.sum(density, axis=1))).item()
        numIter += 1
        if np.abs(logLikelihood - logLikelihood_) < tol:
            break;
    return conditionalProb, clusterCenters, mixingProp, logLikelihood, numIter
```

在上述函数中，参数$\nu$的默认值为3。如果用户未提供参数$\sigma$，则将从数据中估计。

以下函数实现了KMTD算法的多次运行：

```python
def kmtd2(X, k=3, nu=3, sigma=None, numrun=10, maxit=100):
    bestCP, bestCC, bestMP, bestLL, bestIters = kmtd(X, k=k, nu=nu, sigma=sigma, maxit=maxit)
    vLL = np.zeros(numrun)
    vLL[0] = bestLL
    for i in range(numrun-1):
        cp, cc, mp, ll, iters = kmtd(X, k=k, nu=nu, sigma=sigma, maxit=maxit)
        vLL[i+1] = ll
```

if ll > bestLL:
    bestCP, bestCC, bestMP, bestLL, bestIters = cp, cc, mp, ll, iters
return bestCP, bestCC, bestMP, bestLL, bestIters, vLL
```

由于我们希望最大化对数似然函数，因此最佳运行被确定为具有最大对数似然函数值的那次运行。

## 14.3 示例

在本节中，我们将上一节实现的KMTD算法应用于一个合成数据集和Iris数据集。在运行算法之前，我们需要通过运行以下代码来加载必要的库：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import multivariate_t
from sklearn.datasets import make_blobs
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
```

首先，让我们用一个合成数据集来演示KMTD算法。为此，我们使用以下代码：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

bcp, bcc, bmp, bll, biters, vLL = kmtd2(X, k=3, nu=3,
    numrun=100)
yhat = np.argmax(bcp, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
print([bll, biters])
```

在上面的代码中，我们运行了KMTD算法100次。执行上述代码会产生以下输出：

```
0   1   2
0   0   0  100
1   1  99   0
2  99   0   1
[-1330.0969096201227, 15]
```

![img/ab21f79495ffaae41f225e932548e301_201_0.png](img/ab21f79495ffaae41f225e932548e301_201_0.png)

**图 14.1：** KMTD算法在合成数据集上产生的聚类。聚类中心由三角形表示。

从得到的混淆矩阵中，我们看到有两条记录被错误分类。最佳对数似然函数值约为−1330.1，最佳运行在15次迭代后终止。图14.1显示了KMTD算法在合成数据集上最佳运行所获得的三个聚类。

我们可以如下绘制100次运行的对数似然函数值：

```python
fig, ax = plt.subplots(1, 1, figsize=(6, 4))
ax.scatter(range(len(vLL)), vLL, color="black")
ax.set_xlabel("Run number")
ax.set_ylabel("log-likelihood")
fig.savefig("300llkmtd.pdf", bbox_inches='tight')
```

图14.2显示了生成的图。从图中，我们看到100次运行的对数似然函数值形成了两个清晰的组。这表明KMTD算法对初始聚类中心不敏感。

要将KMTD算法应用于Iris数据集100次，我们使用以下代码：

![img/ab21f79495ffaae41f225e932548e301_202_0.png](img/ab21f79495ffaae41f225e932548e301_202_0.png)

**图 14.2：** KMTD算法在合成数据集上100次运行的对数似然函数值。

```python
iris = fetch_ucirepo(id=53)
X = iris.data.features
y = iris.data.targets

bcp, bcc, bmp, bll, biters, vLL = kmtd2(X, k=3, nu=3, numrun=100)
yhat = np.argmax(bcp, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
print([bll, biters])
```

执行上述代码块会得到以下输出：

```
1           0    1    2
2 Iris-setosa       50    0    0
3 Iris-versicolor    0   48    2
4 Iris-virginica     0   14   36
5 [-512.6709994811413, 69]
```

从输出中，我们看到在最佳运行中有16条记录被错误分类，该运行在69次迭代后终止。

图14.3显示了KMTD算法在Iris数据集上100次运行的对数似然函数值。对数似然函数值也形成了两个清晰的组，表明KMTD算法对初始聚类中心不敏感。

![img/ab21f79495ffaae41f225e932548e301_203_0.png](img/ab21f79495ffaae41f225e932548e301_203_0.png)

**图 14.3：** KMTD算法在Iris数据集上100次运行的对数似然函数值。

## 14.4 总结

在本章中，我们实现了KMTD（基于$t$分布的$k$均值型聚类）算法[258]。KMTD算法是一种基于模型的聚类算法，旨在聚类噪声数据。它是在$t$混合模型的一个特例假设下推导出来的，其中混合分量是球形的并共享相同的参数。实验结果表明，与高斯混合模型相比，KMTD算法对初始聚类中心的敏感性较低。

# 15 概率传播算法

概率传播算法[98]是一种基于图的聚类算法，可以识别任意形状的聚类。在本章中，我们将介绍该算法及其实现。

## 15.1 算法描述

概率传播（PP）算法包含两个步骤[98]：首先，基于带宽参数创建一个随机矩阵；其次，通过对随机矩阵进行幂运算来传播概率。

为了描述PP算法，我们令$D = \{\mathbf{x}_0, \mathbf{x}_1, \dots, \mathbf{x}_{n-1}\}$表示一个包含$n$条记录的数据集。令$W$表示随机矩阵，它是一个$n \times n$矩阵。$W$的$(i, j)$项表示$\mathbf{x}_i$选择$\mathbf{x}_j$作为其吸引子的概率。这里，吸引子可以被视为聚类中心。随机矩阵$W$具有以下性质：

$$\sum_{j=0}^{n-1} w_{ij} = 1, \quad i = 0, 1, \dots, n-1, \qquad (15.1)$$

其中$w_{ij}$表示$W$的$(i, j)$项。上述等式成立是因为每条记录都可以选择自身作为其吸引子。

随机矩阵的初始化方式是，记录选择邻居作为其吸引子的概率与该邻居的局部密度成正比。数学上，随机矩阵初始化如下。记录$\mathbf{y}$的局部密度定义为

$$V(\mathbf{y}) = \sum_{\mathbf{x} \in N(\mathbf{y})} K\left(\frac{d(\mathbf{x}, \mathbf{y})}{\delta}\right), \qquad (15.2)$$

其中$\delta$是带宽参数，$d(\cdot, \cdot)$是距离函数，$K(\cdot)$是核函数，$N(\mathbf{y})$表示$\mathbf{y}$的邻居集合。邻居集合定义如下：

$$N(\mathbf{y}) = \{\mathbf{x} \in D : d(\mathbf{x}, \mathbf{y}) < \delta\}.$$

一旦我们确定了所有记录的邻居集合。我们定义以下矩阵$W'$：

$$w'_{ij} = \begin{cases} V(\mathbf{x}_j), & \text{if } \mathbf{x}_j \in N(\mathbf{x}_i), \\ 0, & \text{if } \mathbf{x}_j \notin N(\mathbf{x}_i). \end{cases}$$

然后对于每个$i = 0, 1, \ldots, n - 1$，我们找到$(0, 1, \ldots, n - 1)$的一个排列$(i_0, i_1, \ldots, i_{n-1})$，使得

$$w'_{i, i_0} \ge w'_{i, i_1} \ge \cdots \ge w'_{i, i_{n-1}}.$$

然后初始随机矩阵表述如下：

$$w_{ij} = \begin{cases} \frac{w'_{ij}}{\sum_{r \in \{i_0, i_1, \ldots, i_s\}} w'_{ir}}, & \text{if } j \in \{i_0, i_1, \ldots, i_s\}, \\ 0, & \text{if } j \notin \{i_0, i_1, \ldots, i_s\}, \end{cases} \qquad (15.3)$$

其中$s$是一个用于控制聚类形状的参数。

一旦随机矩阵初始化完成，概率传播如下：

$$w_{ij} \leftarrow \sum_{l=0}^{n-1} w_{il} w_{lj}, \quad i, j = 0, 1, \ldots, n - 1,$$

或以矩阵形式表示

$$W \leftarrow W^2. \qquad (15.4)$$

上述概率传播操作重复进行，直到吸引子集合不再变化。对于$i = 0, 1, \ldots, n - 1$，令$\mathbf{x}_{i^*}$为$\mathbf{x}_i$的吸引子。吸引子的索引可以如下识别：

$$i^* = \arg \max_{0 \le j \le n-1} w^*_{ij},$$

其中$W^*$是收敛后的随机矩阵。

核函数和距离函数有多种选择。例如，核函数可以是高斯核，其定义为

$$K(u) = \frac{1}{\sqrt{2\pi}} \exp \left( -\frac{u^2}{2} \right).$$

距离函数可以是欧几里得距离函数。带宽参数影响邻域结构，因为它根据所选的距离函数确定哪些点被视为邻居。

## 15.2 实现

在Python中实现PP算法很简单。为了优化性能，该实现利用了向量化操作。这可以通过使用NumPy库提供的函数来完成。

以下函数实现了PP算法：

```python
def pp(X, delta=None, s=5, maxit=100):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    W = np.zeros((n,n))
    dm = squareform(pdist(X))
    if delta is None:
        delta = np.percentile(np.mean(dm, axis=0), 10)
    V = np.exp(-np.square(dm/delta)/2)
    ind = np.argsort(V)[:, -1:-s-1:-1]
    val = np.take_along_axis(V, ind, axis=-1)
    np.put_along_axis(W, ind, val, axis=-1)
    W = W / np.sum(W, axis=1, keepdims=True)
    numIter = 1
    attractors = set(np.argmax(W, axis=1))
    while numIter < maxit:
        W = np.linalg.matrix_power(W, 2)
        attractors_ = attractors.copy()
        attractors = set(np.argmax(W, axis=1))
        if attractors == attractors_:
            break
    return list(attractors), W
```

pp函数有四个参数，包括数据集、带宽、顶部值的数量和最大迭代次数。默认情况下，带宽是从距离矩阵估计的。它被估计为所有列平均距离的第10个百分位数。

在上面的代码中，我们使用SciPy库中的pdist函数来计算距离矩阵。我们使用NumPy库中的argsort函数来获取包含局部密度的矩阵每行中前s个值的索引。相应的值通过使用NumPy库中的take_along_axis函数提取。然后，这些值通过使用put_along_axis函数分配给随机矩阵。

迭代过程也很简单。matrix_power函数用于将随机矩阵提升到2次幂。一旦连续两次迭代的吸引子集合保持不变，迭代过程即终止。

由于随机矩阵包含大量零，我们可以使用稀疏矩阵来表示随机矩阵。以下函数通过使用稀疏随机矩阵实现了PP算法：

def pps(X, delta=None, s=5, maxit=100):
    X = np.ascontiguousarray(X)
    n, d = X.shape
    W = lil_array((n,n))
    dm = squareform(pdist(X))
    if delta is None:
        delta = np.percentile(np.mean(dm, axis=0), 10)
    V = np.exp(-np.square(dm/delta)/2)
    ind = np.argsort(V)[:, -1:-s-1:-1]
    val = np.take_along_axis(V, ind, axis=-1)
    np.put_along_axis(W, ind, val, axis=-1)
    W = W / np.sum(W, axis=1).reshape((n,1))
    numIter = 1
    attractors = set(np.argmax(W, axis=1))
    while numIter < maxit:
        W = matrix_power(W, 2)
        attractors_ = attractors.copy()
        attractors = set(np.argmax(W, axis=1))
        if attractors == attractors_:
            break
    return list(attractors), W

`pps`函数与`pp`函数仅有几行代码不同。许多NumPy函数同样适用于稀疏矩阵。我们无需修改代码。我们将NumPy库中的`matrix.power`函数替换为SciPy库中的对应函数。`pp`函数和`pps`函数所需的必要库将在下一节中给出。

## 15.3 示例

在本节中，我们将通过两个合成数据集和Iris数据集来演示PP算法。第一个合成数据集包含球形簇。第二个合成数据集包含链状簇。以下代码展示了PP算法在第一个合成数据集上的应用：

```
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

ci, W = pp(X)
yhat = np.argmax(W, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
```

在上面的代码中，我们使用了参数的默认值。执行上述代码块将得到以下输出：

```
      20    54    90
0     0   100     0
1    99     0     1
2     0     1    99
```

上面显示的混淆矩阵表明只有两条记录被错误分类。吸引子是索引为20、54和90的记录。

图15.1展示了将PP算法应用于第一个合成数据集后得到的簇。从图中可以看出，吸引子并未精确地位于簇的中心。

![](img/ab21f79495ffaae41f225e932548e301_208_0.png)

图15.1：PP算法产生的簇。吸引子由三角形表示。

以下代码展示了PP算法在第二个合成数据集上的应用：

```
X, y = make_circles(n_samples=300, noise=0.05, factor=0.4,
                    random_state=0)
ci, W = pp(X, s=10)
yhat = np.argmax(W, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
```

第二个合成数据集包含两个圆。由于圆内的点是相连的，每个圆被视为一个簇。

执行上述代码块将得到以下输出：

```
      38    68
0     0    150
1   150      0
```

从输出中可以看出，所有记录都被正确地聚类了。

![](img/ab21f79495ffaae41f225e932548e301_209_0.png)

图15.2：PP算法产生的簇。吸引子由三角形表示。

图15.2展示了将PP算法应用于第二个合成数据集后得到的簇。从图中可以看出，吸引子并未位于簇的中心。

现在，让我们使用参数的默认值将PP算法应用于Iris数据集：

```
iris = fetch_ucirepo(id=53)
X = iris.data.features
y = iris.data.targets

ci, W = pp(X)
yhat = np.argmax(W, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
```

执行上述代码块将得到以下输出：

| | 0 | 37 | 86 | 94 | 120 | 149 |
|---|---|---|---|---|---|---|
| Iris-setosa | 29 | 21 | 0 | 0 | 0 | 0 |
| Iris-versicolor | 0 | 0 | 11 | 34 | 1 | 4 |
| Iris-virginica | 0 | 0 | 0 | 1 | 35 | 14 |

从混淆矩阵中可以看出，当使用参数的默认值时，得到了六个簇。
为了减少簇的数量，我们可以增加参数`s`的值。为此，我们可以使用以下代码：

```
ci, W = pp(X, s=10)
yhat = np.argmax(W, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
```

在上面的代码中，我们将参数`s`设置为10。执行上述代码块将得到以下输出：

| | 17 | 99 |
|---|---|---|
| Iris-setosa | 50 | 0 |
| Iris-versicolor | 0 | 50 |
| Iris-virginica | 0 | 50 |

输出显示得到了两个簇。
为了测试PP算法的稀疏实现，我们使用以下代码：

```
ci, W = pps(X)
yhat = np.argmax(W, axis=1)
cm1 = createCM(y, yhat)
print(cm1)
W
```

在Spyder中执行上述代码块将得到以下输出：

```
          0    37    86    94   120   149
Iris-setosa       29    21     0     0     0     0
Iris-versicolor    0     0    11    34     1     4
Iris-virginica     0     0     0     1    35    14
(150, 150)
Out[253]:
<Compressed Sparse Row sparse array of dtype 'float64'
  with 9751 stored elements and shape (150, 150)>
```

稀疏实现产生了与完整实现相同的混淆矩阵。稀疏随机矩阵仅保存了9751个元素。完整的随机矩阵包含150 × 150 = 22500个元素。稀疏实现节省了大量的内存空间。

## 15.4 总结

在本章中，我们介绍并实现了概率传播（PP）算法[98]，这是一种基于图的聚类方法，能够识别任意形状的簇。我们提供了两种实现方式：一种使用完整的随机矩阵，另一种使用稀疏随机矩阵。稀疏实现对于高效处理大型数据集特别有用。

# 16 一种谱聚类算法

谱聚类算法是基于图的聚类算法，能够识别任意形状的簇。在本章中，我们将介绍并实现一种谱聚类算法。

## 16.1 算法描述

谱聚类是指利用数据集相似性矩阵的特征值（即谱）来对数据进行分组的技术。一个典型的谱聚类算法包含三个步骤[2, 第8章]：首先，构建数据集的相似性矩阵；其次，利用特征值将数据映射到一个特征空间，在该空间中簇的结构更加明显；第三，应用经典的聚类算法（例如$k$-均值）对变换后的数据进行聚类。

有多种方法可以从数据集构建相似性矩阵。这里我们介绍两种方法：$\epsilon$-邻域法和高斯法。设$D = \{\mathbf{x}_0, \mathbf{x}_1, \dots, \mathbf{x}_{n-1}\}$是一个包含$n$条记录的数据集。在$\epsilon$-邻域法下，相似性矩阵$S$的构建如下：

$$s_{ij} = \begin{cases} 1, & \text{如果 } d(\mathbf{x}_i, \mathbf{x}_j) < \epsilon, \\ 0, & \text{如果 } d(\mathbf{x}_i, \mathbf{x}_j) \ge \epsilon, \end{cases} \quad (16.1)$$

其中$\epsilon > 0$是一个参数，$d(\cdot, \cdot)$是一个距离函数，$s_{ij}$是$S$的第$(i, j)$个元素。在高斯法下，相似性矩阵$S$的构建如下：

$$s_{ij} = \exp \left( -\frac{d(\mathbf{x}_i, \mathbf{x}_j)^2}{2\delta^2} \right), \quad (16.2)$$

其中$\delta$是一个带宽参数。

构建相似性矩阵$S$后，我们定义以下对角矩阵$E$：

$$e_{ij} = \begin{cases} \sum_{j=0}^{n-1} s_{ij}, & \text{如果 } i == j, \\ 0, & \text{如果 } i \neq j. \end{cases}$$

对角矩阵$E$称为度矩阵。然后我们构建对称归一化的图拉普拉斯矩阵：

$$L = E^{-1/2}(E - S)E^{-1/2} = I - E^{-1/2}SE^{-1/2}. \quad (16.3)$$

构建图拉普拉斯矩阵$L$后，我们获取$L$的$h$个最小特征值对应的特征向量，其中$h$是一个参数。设$U$是由这$h$个特征向量构成的矩阵。每个特征向量是$U$的一列。接下来，我们对$U$的行应用$k$-均值算法来识别簇。

## 16.2 实现

上一节描述的谱聚类算法可以用几行Python代码实现。由于谱聚类算法包含三个主要步骤，我们将每一步实现为一个函数。我们只需要实现前两步，因为第三步涉及应用现有的聚类算法，如$k$-均值。

构建相似性矩阵可以通过多种方式完成。以下函数实现了$\epsilon$-邻域法：

```python
def epsilonneighbor(dm, epsilon=None):
    n = dm.shape[0]
    if epsilon is None:
        epsilon = np.mean(dm)/5
    S = np.zeros((n,n))
    S[dm < epsilon] = 1
    return S
```

上述函数的输入是一个距离矩阵和一个参数，即$\epsilon$。如果未提供该参数，它将被估计为平均距离的五分之一。

以下函数实现了高斯法：

```python
def gaussian(dm, delta=None):
    if delta is None:
        delta = np.mean(dm)/5
    S = np.exp(-np.square(dm/delta)/2)
    return S
```

高斯法构建一个全连接的相似性矩阵。该函数也有两个输入：一个距离矩阵和一个带宽参数。如果未提供带宽参数，它将被估计为平均距离的五分之一。

以下函数实现了第二步：

```python
def spectral(S, h=3):
    L = laplacian(S, normed=True)
    ev = np.linalg.eigh(L)
    ind = np.argsort(ev[0])
    U = np.asanyarray(ev[1][:,ind[0:h]], float)
    U = U/np.sqrt(1e-8+np.sum(np.square(U), axis=1,
        keepdims=True))
    return U
```

该函数以相似度矩阵作为输入，并返回一个选定的特征向量矩阵。该函数还有一个参数，用于指定将使用多少个特征向量。这些特征向量对应于最小的特征值。SciPy库中的`laplacian`函数用于创建拉普拉斯矩阵。NumPy库中的`eigh`函数用于计算特征值和特征向量。结果矩阵$U$的每一行都经过了归一化处理。为防止除以零，我们在归一化操作中加入了一个小常数。

## 16.3 示例

在本节中，我们通过两个合成数据集和Iris数据集来演示谱聚类算法。第一个合成数据集包含球形簇。第二个合成数据集包含链状簇。

本节中的示例需要以下库和函数：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial.distance import pdist, squareform
from scipy.sparse.csgraph import laplacian
from sklearn.datasets import make_blobs, make_circles
from sklearn.cluster import SpectralClustering
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
from kmeans import kmeans2
```

在运行本节中展示的所有其他代码之前，我们首先运行上述代码块。

以下代码块展示了如何将谱聚类算法应用于第一个合成数据集：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

dm = squareform(pdist(X))

S = epsilonneighbor(dm)
U = spectral(S, h=4)
bcm, bcc, bov, biters = kmeans2(U, k=3)
cm2 = createCM(y, bcm)
print([bov, biters])
print(cm2)
```

在上面的代码中，我们使用$\epsilon$-邻域法来构建相似度矩阵。我们使用4个特征向量来创建新数据集。执行上述代码块后，得到以下输出：

```
[52.43913620381592, 5]
[51.989854771578365, 3]
[2.8784567908596466, 2]
[52.43913620381592, 5]
[2.8784567908596466, 3]
[2.8784567908596466, 3]
[2.8784567908596466, 3]
[52.43913620381592, 4]
[2.8784567908596466, 2]
[52.43913620381592, 4]
[2.8784567908596466, 2]
     0     1     2
0  100     0     0
1    0     0   100
2    0   100     0
```

输出结果证实所有簇都被正确识别了。
为了可视化数据集、相似度矩阵、变换后的数据以及聚类结果，我们执行以下代码：

```python
fig, ax = plt.subplots(2, 2, figsize=(8, 8))
ax[0,0].scatter(X[:,0], X[:,1], color="black")
ax[0,1].scatter(X[:,0], X[:,1], color="black")
ind = np.where(S > 0)
for i in range(ind[0].shape[0]):
    ij = [ind[0][i], ind[1][i]]
    ax[0,1].plot(X[ij,0], X[ij,1], '-', color="grey")
ax[1,0].scatter(U[:,0], U[:,1], color="black")
for i in range(3):
    center = bcc[i,:]
    ax[1,0].plot(center[0], center[1], "^", markerfacecolor="white",
                 markeredgecolor="black", markersize=15)
markers = ["x", "o", "+"]
for i in range(3):
    members = bcm == i
    ax[1,1].plot(X[members, 0], X[members, 1], markers[i],
                 color="black")
ax[0,0].set_title("D")
ax[0,1].set_title("S")
ax[1,0].set_title("U")
ax[1,1].set_title("CM")
```

图16.1展示了生成的图表。在右上角的子图中，我们看到了彼此相对接近的点之间的连接。左下角的子图显示了前两个特征向量，因为我们无法可视化$k$-均值算法所使用的全部四个特征向量。

![](img/ab21f79495ffaae41f225e932548e301_216_0.png)

图16.1：第一个合成数据集及谱聚类算法获得的结果。标题为D、S、U和CM的子图分别对应于原始数据、相似度矩阵、$U$的前两列以及聚类结果。

为了查看由高斯方法构建的相似度矩阵的结果，我们运行以下代码块：

```python
S = gaussian(dm)
U = spectral(S, h=4)
bcm, bcc, bov, biters = kmeans2(U, k=3)
cm2 = createCM(y, bcm)
print([bov, biters])
print(cm2)
```

执行上述代码块后，产生以下输出：

```
[46.503105388712655, 2]
[46.503105388712655, 6]
[46.503105388712655, 4]
[46.503105388712655, 8]
[46.503105388712655, 8]
[46.503105388712655, 4]
[46.503105388712655, 8]
[46.503105388712655, 8]
[46.503105388712655, 8]
[46.503105388712655, 7]
[46.503105388712655, 2]
0 1 2
0 100 0 0
1 0 1 99
2 1 99 0
```

从输出中，我们看到有两条记录被错误分类了。
谱聚类算法也在scikit-learn库中实现。为了查看将scikit-learn算法应用于第一个合成数据集的结果，我们运行以下代码：

```python
clustering = SpectralClustering(n_clusters=3,
    assign_labels='discretize',
    random_state=0).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

执行上述代码块后，我们看到以下输出：

```
0 1 2
0 100 0 0
1 0 0 100
2 1 99 0
```

输出显示只有一条记录被错误分类了。
现在我们在第二个合成数据集（包含两个圆环）上测试谱聚类算法。为此，我们使用以下代码：

```python
X, y = make_circles(n_samples=300, noise=0.05, factor=0.4,
    random_state=0)

dm = squareform(pdist(X))

S = epsilonneighbor(dm)
U = spectral(S, h=4)
bcm, bcc, bov, biters = kmeans2(U, k=2)
cm2 = createCM(y, bcm)
print([bov, biters])
print(cm2)
```

执行上述代码块后，产生以下输出：

```
[99.62947526074446, 4]
[99.62947526074446, 6]
[99.62947526074446, 7]
[99.62947526074446, 4]
[99.62947526074446, 4]
[99.62947526074446, 3]
[99.62947526074446, 5]
[99.62947526074446, 4]
[99.62947526074446, 4]
[99.62947526074446, 6]
[99.62947526074446, 4]
     0     1
0  150     0
1    0   150
```

输出显示所有记录都被正确分类了。
为了可视化结果，我们运行以下代码块：

```python
fig, ax = plt.subplots(2, 2, figsize=(8, 8))
ax[0,0].scatter(X[:,0], X[:,1], color="black")
ax[0,1].scatter(X[:,0], X[:,1], color="black")
ind = np.where(S > 0)
for i in range(ind[0].shape[0]):
    ij = [ind[0][i], ind[1][i]]
    ax[0,1].plot(X[ij,0], X[ij,1], '-', color="grey")
ax[1,0].scatter(U[:,0], U[:,1], color="black")
for i in range(2):
    center = bcc[i,:]
    ax[1,0].plot(center[0], center[1], "^", markerfacecolor="white",
                 markeredgecolor="black", markersize=15)
markers = ["x", "o", "+"]
for i in range(2):
    members = bcm == i
    ax[1,1].plot(X[members, 0], X[members, 1], markers[i],
                 color="black")
ax[0,0].set_title("D")
ax[0,1].set_title("S")
ax[1,0].set_title("U")
ax[1,1].set_title("CM")
```

上述代码生成的图表如图16.2所示。子图分别显示了原始数据、相似度矩阵中的连接、前两个特征向量以及聚类结果。结果表明，谱聚类算法能够发现链状形状的簇。

![](img/ab21f79495ffaae41f225e932548e301_219_0.png)

图16.2：第二个合成数据集及谱聚类算法获得的结果。标题为D、S、U和CM的子图分别对应于原始数据、相似度矩阵、$U$的前两列以及聚类结果。

我们也可以应用 scikit-learn 函数对第二个合成数据执行谱聚类。为此，我们运行以下代码：

```
clustering = SpectralClustering(n_clusters=2,
    assign_labels='discretize',
    random_state=0).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

同样，我们对该函数的许多其他参数使用默认值。执行上述代码块后，我们看到以下输出：

```
    0   1
0  74  76
1  70  80
```

输出表明，在默认参数下，该函数未能正确分离两个簇。为了改进结果，我们可以增加函数用于计算相似度矩阵的参数 gamma。如果我们运行以下代码块：

```
clustering = SpectralClustering(n_clusters=2,
    assign_labels='discretize',
    gamma = 20,
    random_state=0).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

我们将得到以下输出：

```
    0   1
0 150   0
1   0 150
```

在本节的剩余部分，我们将使用鸢尾花数据集来演示谱聚类算法。为了将谱聚类算法应用于鸢尾花数据集，我们使用以下代码：

```
X = iris.data.features
y = iris.data.targets

dm = squareform(pdist(X))

S = gaussian(dm)
U = spectral(S, h=3)
bcm, bcc, bov, biters = kmeans2(U, k=3, numrun=100)
cm2 = createCM(y, bcm)
print([bov, biters])
print(cm2)
```

在上面的代码中，我们使用高斯方法创建相似度矩阵。执行上述代码块得到以下输出：

```
1 [46.67530552378307, 6]
2 [12.181825121513388, 8]
3 [12.181825121513388, 4]
4 [12.19559744813257, 5]
5 [12.181825121513388, 8]
6 [12.19559744813257, 4]
7 [12.181825121513388, 5]
8 [12.181825121513388, 8]
9 [12.181825121513388, 10]
10 [12.181825121513388, 11]
11 [12.181825121513388, 8]
12           0    1    2
13 Iris-setosa       0   50    0
14 Iris-versicolor  48    0    2
15 Iris-virginica   12    0   38
```

从输出中，我们看到有 14 条记录被错误分类。为了查看将 scikit-learn 算法应用于鸢尾花数据的结果，我们使用以下代码：

```
clustering = SpectralClustering(n_clusters=3,
        assign_labels='discretize',
        random_state=0).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

我们对其他参数使用默认值。执行上述代码块得到以下输出：

```
          0    1    2
Iris-setosa       0   50    0
Iris-versicolor   2    0   48
Iris-virginica   37    0   13
```

输出显示有 15 条记录被错误分类。

## 16.4 总结

在本章中，我们实现了一个谱聚类算法，并使用两个合成数据集和鸢尾花数据集展示了其有效性。谱聚类与基于核的聚类密切相关。值得注意的是，核 $k$-均值算法在数学上等价于谱聚类 [60]。关于谱聚类的更多信息可以在 [196]、[246] 和 [2, 第 8 章] 中找到。

# 17 均值漂移算法

均值漂移算法是用于识别高数据密度区域的聚类方法。均值漂移算法存在多种变体。在本章中，我们介绍一种简单的均值漂移算法及其实现。

### 17.1 算法描述

均值漂移算法有着悠久的历史。根据 [126, 第 18 章]，均值漂移算法和“均值漂移”一词可能最早由 Fukunaga 和 Hostetler [85] 于 1975 年提出。

均值漂移聚类算法可以从核密度估计推导而来。设 $D = \{\mathbf{x}_0, \mathbf{x}_1, \dots, \mathbf{x}_{n-1}\}$ 是一组 $n$ 个多变量数据点。那么核密度估计可以定义为

$$p(\mathbf{x}) = \frac{1}{n} \sum_{i=0}^{n-1} K\left(\frac{\|\mathbf{x} - \mathbf{x}_i\|}{\sigma}\right), \quad (17.1)$$

其中 $K(\cdot)$ 是核函数，$\sigma > 0$ 是带宽参数，$\|\cdot\|$ 是 $L^2$ 范数或欧几里得距离。

为了识别核密度估计中的一个众数，我们可以对 $p(\mathbf{x})$ 关于 $\mathbf{x}$ 求导并令其为零。这样做，我们得到以下方程：

$$p'(\mathbf{x}) = \frac{1}{n} \sum_{i=0}^{n-1} K'\left(\frac{\|\mathbf{x} - \mathbf{x}_i\|}{\sigma}\right) \frac{(\mathbf{x} - \mathbf{x}_i)}{2\sigma\|\mathbf{x} - \mathbf{x}_i\|} = 0, \quad (17.2)$$

解此方程得到

$$\mathbf{x} = \sum_{i=0}^{n-1} \frac{K'\left(\frac{\|\mathbf{x} - \mathbf{x}_i\|}{\sigma}\right) \frac{1}{\|\mathbf{x} - \mathbf{x}_i\|}}{\sum_{j=0}^{n-1} K'\left(\frac{\|\mathbf{x} - \mathbf{x}_j\|}{\sigma}\right) \frac{1}{\|\mathbf{x} - \mathbf{x}_j\|}} \mathbf{x}_i. \quad (17.3)$$

方程 (17.3) 可用于制定以下众数估计的迭代更新：

$$\mathbf{x}^{(t+1)} = \sum_{i=0}^{n-1} \frac{K'\left(\frac{\|\mathbf{x}^{(t)} - \mathbf{x}_i\|}{\sigma}\right) \frac{1}{\|\mathbf{x}^{(t)} - \mathbf{x}_i\|}}{\sum_{j=0}^{n-1} K'\left(\frac{\|\mathbf{x}^{(t)} - \mathbf{x}_j\|}{\sigma}\right) \frac{1}{\|\mathbf{x}^{(t)} - \mathbf{x}_j\|}} \mathbf{x}_i, \quad t = 0, 1, \ldots, \quad (17.4)$$

其中 $\mathbf{x}^{(0)}$ 是众数的某个初始猜测。

不同的核函数导致不同的均值漂移算法。常见的核函数包括高斯核函数和 Epanechnikov 核函数。高斯核函数定义为

$$K(u) = \frac{1}{\sqrt{2\pi}} \exp\left(-\frac{u^2}{2}\right).$$

高斯核函数的导数为

$$K'(u) = -\frac{1}{\sqrt{2\pi}} \exp\left(-\frac{u^2}{2}\right) u$$

Epanechnikov 核函数定义为

$$K(u) = \begin{cases} \frac{3}{4}(1 - u^2), & \text{if } |u| \leq 1, \\ 0, & \text{if } |u| > 1. \end{cases}$$

Epanechnikov 核也称为抛物线核。Epanechnikov 核函数的导数为

$$K'(u) = \begin{cases} -\frac{3}{2}u, & \text{if } |u| < 1 \\ 0, & \text{if otherwise}. \end{cases}$$

当使用高斯核时，均值漂移迭代表示为

$$\mathbf{x}^{(t+1)} = \sum_{i=0}^{n-1} \frac{\exp\left(-\frac{\|\mathbf{x}^{(t)} - \mathbf{x}_i\|^2}{2\sigma^2}\right)}{\sum_{j=0}^{n-1} \exp\left(-\frac{\|\mathbf{x}^{(t)} - \mathbf{x}_j\|^2}{2\sigma^2}\right)} \mathbf{x}_i, \quad t = 0, 1, \ldots, \quad (17.5)$$

当使用抛物线核时，均值漂移迭代变为

$$\mathbf{x}^{(t+1)} = \sum_{i=0}^{n-1} \frac{I_{\{\|\mathbf{x}^{(t)} - \mathbf{x}_i\| < \sigma\}}}{\sum_{j=0}^{n-1} I_{\{\|\mathbf{x}^{(t)} - \mathbf{x}_j\| < \sigma\}}} \mathbf{x}_i, \quad t = 0, 1, \ldots, \quad (17.6)$$

其中 $I$ 是指示函数。上述迭代可以表示为

$$\mathbf{x}^{(t+1)} = \frac{1}{|N(\mathbf{x}^{(t)})|} \sum_{\mathbf{y} \in N(\mathbf{x}^{(t)})} \mathbf{y},$$

其中 $N(\mathbf{x}^{(t)})$ 是与 $\mathbf{x}^{(t)}$ 距离小于 $\delta$ 的数据点集合，即

$$N(\mathbf{x}^{(t)}) = \{\mathbf{y} \in D : \|\mathbf{y} - \mathbf{x}^{(t)}\| < \delta\}.$$

均值漂移迭代可以用矩阵形式表示。假设 $\mathbf{x}_i$ 是列向量。令

$$X = \begin{pmatrix} \mathbf{x}_0^T \\ \mathbf{x}_1^T \\ \vdots \\ \mathbf{x}_{n-1}^T \end{pmatrix}$$

为 $n \times d$ 数据矩阵，其中 $d$ 是数据的维度。令 $Z = X$ 为包含众数初始猜测的矩阵。对于高斯核，我们令 $W$ 为由下式定义的矩阵

$$w_{ij} = \exp\left(-\frac{\|\mathbf{z}_i - \mathbf{x}_j\|^2}{2\sigma^2}\right), \quad i, j = 0, 1, \ldots, n-1.$$

令 $E$ 为由下式定义的对角矩阵

$$e_{ij} = \begin{cases} \sum_{j=0}^{n-1} w_{ij}, & \text{if } i = j \\ 0, & \text{if } i \neq j, \end{cases} \quad i, j = 0, 1, \ldots, n-1.$$

那么众数矩阵 $Z$ 可以按如下方式更新：

$$Z \leftarrow W E^{-1} X. \tag{17.7}$$

方程 (17.7) 也可用于抛物线核。当使用抛物线核时，权重矩阵 $W$ 计算为

$$w_{ij} = \begin{cases} 1, & \text{if } \|\mathbf{z}_i - \mathbf{x}_j\| < \sigma, \\ 0, & \text{if } \|\mathbf{z}_i - \mathbf{x}_j\| \geq \sigma, \end{cases} \quad i, j = 0, 1, \ldots, n-1.$$

均值漂移算法需要一个参数：带宽。不需要簇的数量。带宽决定了算法将产生多少个簇。较大的带宽会导致较少的簇。

均值漂移算法的迭代过程在达到最大迭代次数或众数变化在指定容差范围内时终止。均值漂移算法找到的一些众数可能彼此接近。因此，需要对众数进行后处理以合并彼此接近的众数。在确定最终的众数集后，数据点被分配到其最近的众数。

### 17.2 实现

在本节中，我们实现两个均值漂移算法。第一个使用抛物线核函数，第二个使用高斯核函数。

第一个均值漂移算法实现如下：

```python
def msparabolic(X, sigma=1, tol=1e-8, maxit=300):
    X = np.ascontiguousarray(X)
    Z = X.copy()
    iters = 1
    while iters < maxit:
        W = (pairwise_distances(Z, X) < sigma).astype(float)
        E = np.sum(W, axis=1, keepdims=True)
        Z_ = Z
        Z = (W/E) @ X
        iters += 1
        if np.max(np.abs(Z-Z_)) < tol:
            break
    n, d = X.shape
    clusterCenter = np.zeros((0,d))
    sind = np.argsort(E[:,0])[::-1]
    unassigned = [index.item() for index in sind if index > 0]
    while len(unassigned) > 0:
        i = unassigned[0]
        dist = pairwise_distances(Z[i,:].reshape(1, -1), Z[unassigned,:])
        ind = np.where(dist[0,:] < sigma)[0]
        clusterCenter = np.append(clusterCenter, Z[i,:].reshape(1,-1), axis=0)
        for j in ind:
            sind[sind==unassigned[j]] = -1
        unassigned = [index.item() for index in sind if index > 0]
    dist = pairwise_distances(X, clusterCenter)
    clusterMembership = np.argmin(dist, axis=1)
    return clusterMembership, clusterCenter, Z, iters
```

在上述代码中，我们使用矩阵形式来加速计算。第5-12行实现了公式(17.7)中给出的均值漂移迭代。第13-26行是后处理步骤。我们按密度对模式进行排序。一个模式的密度被定义为该模式附近的数据点数量。带宽内的模式被分组在一起。使用scikit-learn库中的`pairwise_distances`函数来计算两个数据集之间的成对距离。

使用高斯核的均值漂移算法实现类似，如下所示：

```python
def msgaussian(X, sigma=1, tol=1e-8, maxit=300):
    X = np.ascontiguousarray(X)
    Z = X.copy()
    iters = 1
    while iters < maxit:
        W = np.exp(-0.5*np.square(pairwise_distances(Z, X)/
            sigma))
        E = np.sum(W, axis=1, keepdims=True)
        Z_ = Z
        Z = (W/E) @ X
        iters += 1
        if np.max(np.abs(Z-Z_)) < tol:
            break
    n, d = X.shape
    clusterCenter = np.zeros((0,d))
    sind = np.argsort(E[:,0])[::-1]
    unassigned = [index.item() for index in sind if index >
        0]
    while len(unassigned) > 0:
        i = unassigned[0]
        dist = pairwise_distances(Z[i,:].reshape(1, -1), Z[
            unassigned,:])
        ind = np.where(dist[0,:] < sigma)[0]
        clusterCenter = np.append(clusterCenter, Z[i,:].
            reshape(1,-1), axis=0)
        for j in ind:
            sind[sind==unassigned[j]] = -1
        unassigned = [index.item() for index in sind if
            index > 0]
    dist = pairwise_distances(X, clusterCenter)
    clusterMembership = np.argmin(dist, axis=1)
    return clusterMembership, clusterCenter, Z, iters
```

该代码与使用抛物线核的均值漂移算法几乎相同。唯一的区别在于矩阵W的计算。

## 17.3 示例

在本节中，我们使用两个合成数据集和Iris数据集来演示均值漂移算法。本节中的示例需要以下Python库和函数：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial.distance import pdist
from sklearn.datasets import make_blobs, make_circles
from sklearn.metrics import pairwise_distances
from sklearn.cluster import MeanShift
from ucimlrepo import fetch_ucirepo
from dcutil import createCM
```

以下代码展示了将使用抛物线核的均值漂移算法应用于第一个合成数据集：

```python
centers = [[3, 3], [-3, -3], [3, -3]]
X, y = make_blobs(n_samples=300, centers=centers,
    cluster_std=1, random_state=1)

dm = pdist(X)
sigma = np.percentile(dm, 25)

yhat, cc, Z, iters = msparabolic(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
```

上面使用的带宽参数是不同数据点之间距离的第25百分位数。执行上述代码块得到以下输出：

```
      0    1    2
0  100    0    0
1    0    1   99
2    1   99    0
```

从混淆矩阵中，我们看到有两个数据点被错误分类。我们可以使用以下代码绘制聚类结果：

```python
fig, ax = plt.subplots(1, 1, figsize=(6, 6))
ax.scatter(X[:,0], X[:,1], color="white")
for i in range(cc.shape[0]):
    ax.plot(cc[i,0], cc[i,1], "^", markerfacecolor="white",
            markeredgecolor="black", markersize=20,
            markeredgewidth=2)
for i in range(X.shape[0]):
    ax.text(X[i,0], X[i, 1], str(yhat[i]), fontsize=12)
```

上述代码用三角形绘制聚类中心（即模式），并用数据点的聚类索引标记数据点。图17.1显示了由上述代码绘制的聚类结果。

scikit-learn库也提供了使用抛物线核的均值漂移算法。要将此算法应用于第一个合成数据集，我们使用以下代码：

```python
clustering = MeanShift(bandwidth=sigma).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

![](img/ab21f79495ffaae41f225e932548e301_228_0.png)

图17.1：由使用抛物线核的均值漂移算法产生的聚类。模式由三角形表示。

带宽参数设置为与之前相同的值。执行上述代码块得到以下输出：

```
      0   1   2
0   100   0   0
1     0   1  99
2     1  99   0
```

scikit-learn算法和我们的实现产生了相同的结果。要在第一个合成数据上测试使用高斯核的均值漂移算法，我们使用以下代码：

```python
yhat, cc, Z, iters = msgaussian(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
```

执行上述代码块得到以下输出：

```
      0     1     2
0     0   100     0
1     1     0    99
2    99     1     0
```

从输出中，我们看到使用高斯核的均值漂移算法产生了与使用抛物线核相同的结果。

第二个合成数据集包含两个圆形聚类。以下代码展示了将使用抛物线核的均值漂移算法应用于第二个合成数据集：

```python
X, y = make_circles(n_samples=300, noise=0.05, factor=0.4,
                    random_state=0)
X = np.round(X, decimals=4)

dm = pdist(X)
sigma = np.percentile(dm, 15)

yhat, cc, Z, iters = msparabolic(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
```

这次我们使用距离的第15百分位数作为带宽。如果我们使用距离的第50百分位数作为带宽，我们将只得到一个聚类。为了产生更多的聚类，我们需要减小带宽参数。执行上述代码块得到以下输出：

```
      0     1     2     3
0    38    33    47    32
1   149     0     0     1
```

得到的混淆矩阵显示产生了四个聚类。聚类结果也显示在图17.2中。从图中，我们看到内圆和外圆的一部分形成了一个聚类。外圆的另一部分被分成了三个聚类。

要将scikit-learn均值漂移算法应用于第二个合成数据集，我们使用以下代码：

```python
clustering = MeanShift(bandwidth=sigma).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

执行上述代码块得到以下输出：

```
      0     1     2     3
0    38    33    47    32
1   149     0     0     1
```

![](img/ab21f79495ffaae41f225e932548e301_230_0.png)

图17.2：由使用抛物线核的均值漂移算法产生的聚类。模式由三角形表示。

我们看到我们的实现和scikit-learn实现产生了相同的结果。

要将使用高斯核的均值漂移算法应用于第二个合成数据集，我们使用以下代码：

```python
yhat, cc, Z, iters = msgaussian(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
yhat, cc, Z, iters = msgaussian(X, sigma=sigma/2)
cm1 = createCM(y, yhat)
print(cm1)
```

我们使用不同的带宽参数值运行均值漂移算法。执行上述代码块得到以下输出：

```
          0
0  150
1  150
```

当带宽设置为距离的第15百分位数时，产生了一个聚类。当带宽参数减小到距离第15百分位数的一半时，产生了两个聚类。这两个聚类如图17.3所示。从图中我们可以看到，两个圆被分成了两个聚类。

![](img/ab21f79495ffaae41f225e932548e301_231_0.png)

图17.3：由使用高斯核的均值漂移算法产生的聚类。模式由三角形表示。

现在让我们将均值漂移算法应用于鸢尾花数据集。为了将使用抛物线核的均值漂移算法应用于鸢尾花数据集，我们使用以下代码：

```python
iris = fetch_uci_repo(id=53)
X = iris.data.features
y = iris.data.targets
dist = pdist(X)
sigma = np.percentile(dist, 15)
yhat, cc, Z, iters = msparabolic(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
```

在上面的代码中，我们首先从UCI机器学习库加载鸢尾花数据。然后我们将带宽参数设置为距离的第15百分位数。执行上述代码块得到以下输出：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Iris-setosa | 50 | 0 | 0 | 0 | 0 |
| Iris-versicolor | 0 | 47 | 3 | 0 | 0 |
| Iris-virginica | 0 | 5 | 31 | 12 | 2 |

输出显示产生了五个聚类。

以下代码展示了将scikit-learn的均值漂移算法应用于鸢尾花数据集：

```python
clustering = MeanShift(bandwidth=sigma).fit(X)
cm = createCM(y, clustering.labels_)
print(cm)
```

执行上述代码块产生以下输出：

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Iris-setosa | 50 | 0 | 0 | 0 | 0 |
| Iris-versicolor | 0 | 47 | 3 | 0 | 0 |
| Iris-virginica | 0 | 5 | 31 | 12 | 2 |

从输出中，我们看到我们的实现与scikit-learn算法产生了相同的输出。

为了在鸢尾花数据上测试使用高斯核的均值漂移算法，我们运行以下代码：

```python
yhat, cc, Z, iters = msgaussian(X, sigma=sigma)
cm1 = createCM(y, yhat)
print(cm1)
yhat, cc, Z, iters = msgaussian(X, sigma=sigma/3)
cm1 = createCM(y, yhat)
print(cm1)
```

执行上述代码块得到以下输出：

| | 0 | 1 |
|---|---|---|
| Iris-setosa | 0 | 50 |
| Iris-versicolor | 49 | 1 |
| Iris-virginica | 50 | 0 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Iris-setosa | 50 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Iris-versicolor | 0 | 22 | 19 | 4 | 0 | 0 | 5 | 0 | 0 | 0 |
| Iris-virginica | 0 | 0 | 0 | 14 | 23 | 6 | 0 | 4 | 2 | 1 |

当带宽设置为距离的第15百分位数时，产生了两个聚类。当带宽减小到先前值的三分之一时，产生了十个聚类。几个聚类只包含少量数据点。

我们的实验表明，均值漂移算法在具有球形聚类的数据集上表现良好。对于具有链状结构的数据集，均值漂移算法可能会将这些聚类分割成多个较小的组。我们的结果进一步强调，均值漂移算法——特别是那些使用高斯核的算法——对带宽参数高度敏感。

## 17.4 总结

在本章中，我们介绍并实现了均值漂移算法。使用抛物线核的均值漂移算法也在scikit-learn库中实现。我们的实现基于scikit-learn库的实现。然而，scikit-learn版本比本章介绍的版本要复杂得多。关于均值漂移算法的更多信息，读者可以参考[36]、[45]和[126, 第18章]。

![](img/ab21f79495ffaae41f225e932548e301_234_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 参考文献

[1] Andreas Adolfsson, Margareta Ackerman, and Naomi C. Brownstein. To cluster, or not to cluster: An analysis of clusterability methods. *Pattern Recognition*, 88:13–26, April 2019.

[2] Charu C. Aggarwal and Chandan K. Reddy, editors. *Data Clustering: Algorithms and Applications*. Chapman and Hall/CRC, Boca Raton, FL, September 2014.

[3] Charu C. Aggarwal and Haixun Wang. A survey of clustering algorithms for graph data. In *Managing and Mining Graph Data*, pages 275–301. Springer US, 2010.

[4] Charu C. Aggarwal, Joel L. Wolf, Philip S. Yu, Cecilia Procopiuc, and Jong Soo Park. Fast algorithms for projected clustering. *ACM SIGMOD Record*, 28(2):61–72, June 1999.

[5] Charu C. Aggarwal and Philip S. Yu. Finding generalized projected clusters in high dimensional spaces. *ACM SIGMOD Record*, 29(2):70–81, May 2000.

[6] Saeed Aghabozorgi, Ali Seyed Shirkhorshidi, and Teh Ying Wah. Time-series clustering – a decade review. *Information Systems*, 53:16–38, October 2015.

[7] R. Agrawal, J. Gehrke, D. Gunopulos, and P. Raghavan. Automatic subspace clustering of high dimensional data for data mining applications. In *SIGMOD Record ACM Special Interest Group on Management of Data*, pages 94–105, New York, NY, USA, 1998. ACM Press.

[8] Amir Ahmad and Shehroz S. Khan. Survey of state-of-the-art mixed data clustering algorithms. *IEEE Access*, 7:31883-31902, 2019.

[9] Khaled S. Al-Sultan and Chawki A. Fedjki. A tabu search-based algorithm for the fuzzy clustering problem. *Pattern Recognition*, 30(12):2023–2030, December 1997.

[10] M.R. Anderberg. *Cluster Analysis for Applications*. Academic Press, New York, NY, 1973.

[11] William Steinbrunn Andras Janosi. Heart disease, 1989.

[12] David Báez-López and David Alfredo Báez Villegas. *Introduction to Python With Applications in Optimization, Image and Video Processing, and Machine Learning*. CRC Press, Boca Raton, FL, 2024.

[13] C.F. Banfield. Algorithm AS 102: Ultrametric distances for a single linkage dendrogram. *Applied Statistics*, 25(3):313, 1976.

[14] Jeffrey D. Banfield and Adrian E. Raftery. Model-based gaussian and non-gaussian clustering. *Biometrics*, 49(3):803, September 1993.

[15] A. Baraldi and P. Blonda. A survey of fuzzy clustering algorithms for pattern recognition. i. *IEEE Transactions on Systems, Man and Cybernetics, Part B (Cybernetics)*, 29(6):778–785, 1999.

[16] A. Baraldi and P. Blonda. A survey of fuzzy clustering algorithms for pattern recognition. ii. *IEEE Transactions on Systems, Man and Cybernetics, Part B (Cybernetics)*, 29(6):786–801, 1999.

[17] J. Basak and R. Krishnapuram. Interpretable hierarchical clustering by constructing an unsupervised decision tree. *IEEE Transactions on Knowledge and Data Engineering*, 17(1):121–132, January 2005.

[18] R. Bellman, R. Kalaba, and L.A. Zadeh. Abstraction and pattern classification. *Journal of Mathematical Analysis and Applications*, 2:581–586, 1966.

[19] Richard Bellman. A note on cluster analysis and dynamic programming. *Mathematical Biosciences*, 18(3-4):311–312, dec 1973.

[20] K.S. Beyer, J. Goldstein, R. Ramakrishnan, and U. Shaft. When is “nearest neighbor” meaningful? In C. Beeri and P. Buneman, editors, *Proceedings of 7th International Conference on Database Theory*, volume 1540 of *Lecture Notes in Computer Science*, pages 217–235. Springer, 1999.

[21] J.C. Bezdek. *Fuzzy mathematics in pattern classification*. PhD thesis, Cornell University, Ithaca, NY, April 1974.

[22] J.C. Bezdek. *Pattern Recognition with Fuzzy Objective Function Algorithms*. Plenum, New York, 1981.

[23] Panthadeep Bhattacharjee and Pinaki Mitra. A survey of density based clustering algorithms. *Frontiers of Computer Science*, 15(1), 2020.

[24] D.A. Binder. Bayesian cluster analysis. *Biometrika*, 65(1):31–38, April 1978.

[25] L. Bobrowski and J.C. Bezdek. c-means clustering with the $l_1$ and $l_\infty$ norms. *IEEE Transactions on Systems, Man, and Cybernetics*, 21(3):545–554, 1991.

## 参考文献

[26] H.H. Bock. *Probabilistic Aspects in Cluster Analysis*, pages 12–44. Springer Berlin Heidelberg, 1989.

[27] Hans H. Bock. Probabilistic models in cluster analysis. *Computational Statistics & Data Analysis*, 23(1):5–28, November 1996.

[28] Hans-Hermann Bock. Clustering methods: A history of k-means algorithms. In *Selected Contributions in Data Analysis and Classification*, pages 161–172. Springer Berlin Heidelberg, 2007.

[29] Hans-Hermann Bock. Origins and extensions of the *k*-means algorithm in cluster analysis. *Electronic Journal for History of Probability and Statistics*, 4(2):1–18, 2008.

[30] Tossapon Boongoen and Natthakan Iam-On. Cluster ensembles: A survey of approaches with recent extensions and applications. *Computer Science Review*, 28:1–25, May 2018.

[31] Charles Bouveyron and Camille Brunet-Saumard. Model-based clustering of high-dimensional data: A review. *Computational Statistics and Data Analysis*, 71:52–78, 2014.

[32] Jianghui Cai, Jing Hao, Haifeng Yang, Xujun Zhao, and Yuqing Yang. A review on semi-supervised clustering. *Information Sciences*, 632:164–200, June 2023.

[33] R.J. Campello, E.R. Hruschka, and V.S. Alves. On the efficiency of evolutionary fuzzy clustering. *Journal of Heuristics*, 15(1):43–75, 2009.

[34] Y. Cao and J. Wu. Dynamics of projective adaptive resonance theory model: The foundation of part algorithm. *IEEE Transactions on Neural Networks*, 15(2):245–260, March 2004.

[35] Yongqiang Cao and Jianhong Wu. Projective ART for clustering data sets in high dimensional spaces. *Neural Networks*, 15(1):105–120, January 2002.

[36] Claude Cariou, Steven Le Moan, and Kacem Chehdi. A novel mean-shift algorithm for data clustering. *IEEE Access*, 10:14575–14585, 2022.

[37] J.W. Carmichael and R.S. Julius. Finding natural clusters. *Systematic Biology*, 17(2):144–150, June 1968.

[38] Gilles Celeux and Gérard Govaert. Gaussian parsimonious clustering models. *Pattern Recognition*, 28(5):781–793, May 1995.

[39] Jae-Woo Chang and Du-Seok Jin. A new cell-based clustering method for large, high-dimensional data in data mining applications. In *Proceedings of the 2002 ACM symposium on Applied computing*, SAC02, pages 503–507. ACM, March 2002.

## 参考文献

[40] 郭庆、孙世良、毕金波。多视图聚类综述。*IEEE Transactions on Artificial Intelligence*，2(2):146–168，2021年。

[41] 阿尼尔·查图维迪、保罗·E·格林、J·道格拉斯·卡罗尔。K-众数聚类。*Journal of Classification*，18(1):35–55，2001年1月。

[42] 程春宏、傅慧诗、张毅。基于熵的子空间聚类用于挖掘数值数据。载于*第五届ACM SIGKDD国际知识发现与数据挖掘会议论文集*，KDD99。ACM，1999年8月。

[43] 程义宗。均值漂移、众数寻找与聚类。*IEEE Transactions on Pattern Analysis and Machine Intelligence*，17(8):790–799，1995年。

[44] D·科马尼丘、P·米尔。均值漂移分析与应用。载于*第七届IEEE国际计算机视觉会议论文集*，第2卷，第1197–1203页。IEEE，1999年9月。

[45] D·科马尼丘、P·米尔。均值漂移：一种面向特征空间分析的鲁棒方法。*IEEE Transactions on Pattern Analysis and Machine Intelligence*，24(5):603–619，2002年5月。

[46] R.M. 科马克。分类综述。*Journal of the Royal Statistical Society. Series A (General)*，134(3):321，1971年。

[47] D.R. 考克斯。关于分组的注记。*Journal of the American Statistical Association*，52(280):543–547，1957年。

[48] J.A. 库埃斯塔-阿尔贝托斯、A·戈尔达利萨、C·马特兰。修剪K-均值：一种尝试使量化器鲁棒化的方法。*The Annals of Statistics*，25(2)，1997年4月。

[49] 齐内布·达菲尔、雅斯明·拉马里、赛义德·查赫·斯劳伊。大数据并行聚类算法综述。*Artificial Intelligence Review*，54(4):2411–2443，2020年。

[50] T·达莱尼乌斯、M·格尼。最优分层问题。二。*Scandinavian Actuarial Journal*，1951(1–2):133–148，1951年1月。

[51] 托雷·达莱尼乌斯。最优分层问题。*Scandinavian Actuarial Journal*，1950(3–4):203–213，1950年1月。

[52] 法蒂梅赫·丹什法尔、赛万·索莱曼巴伊吉、佩德拉姆·亚米尼、穆罕默德·萨德拉·阿米尼。半监督图聚类综述。*Engineering Applications of Artificial Intelligence*，133:108215，2024年7月。

[53] 蒂-碧-汉·道、克里斯特尔·弗兰。约束聚类的声明式方法综述。*International Journal of Approximate Reasoning*，171:109135，2024年8月。

[54] M·达什、H·刘、X·徐。'1+1>2'：合并基于距离和密度的聚类。载于*第七届高级应用数据库系统国际会议论文集*，2001年，第32–39页，中国香港，2001年4月。

[55] N.E. 戴。估计混合正态分布的分量。*Biometrika*，56(3):463–474，1969年12月。

[56] 雷纳托·科尔德罗·德·阿莫林。基于特征加权的K-均值算法综述。*Journal of Classification*，33(2):210–242，2016年7月。

[57] A.P. 登普斯特、N.M. 莱尔德、D.B. 鲁宾。通过EM算法从不完全数据中获得最大似然。*Journal of the Royal Statistical Society. Series B (Methodological)*，39(1):1–38，1977年。

[58] 邓朝红、蔡国士、钟富来、王石东。集成类内和类间信息的增强软子空间聚类。*Pattern Recognition*，43(3):767–781，2010年3月。

[59] 邓朝红、蔡国士、蒋义章、王军、王石东。软子空间聚类综述。*Information Sciences*，348:84–106，2016年6月。

[60] 因德吉特·S·迪隆、余强、布莱恩·库利斯。核K-均值：谱聚类与归一化割。载于*第十届ACM SIGKDD国际知识发现与数据挖掘会议论文集*，KDD04。ACM，2004年8月。

[61] C·丁、H·扎。*谱聚类、排序与排名*。Springer-Verlag，美国纽约，2010年。

[62] 丁玲、李超、金迪、丁世飞。基于图论的谱聚类综述。*Pattern Recognition*，151:110366，2024年7月。

[63] C·多林、M.-J·莱索、R·克鲁泽。使用模糊聚类方法进行数据分析。*Computational Statistics and Data Analysis*，51(1):192–214，2006年。

[64] J.L. 迪比恩、W.D. 沃德。无限族凝聚聚类算法成员的数学比较。*The Canadian Journal of Statistics*，7:29–38，1979年。

[65] R·杜达、P·哈特、D·斯托克。*模式分类*。John Wiley & Sons，美国纽约州纽约市，第二版，2001年。

[66] J.C. 邓恩。ISODATA过程的模糊近亲及其在检测紧凑、良好分离簇中的应用。*Journal of Cybernetics*，3(3):32–57，1973年1月。

[67] J.C. 邓恩。良好分离的簇与最优模糊划分。*Journal of Cybernetics*，4(1):95–104，1974年1月。

[68] A.W.F. 爱德华兹、L.L. 卡瓦利-斯福尔扎。一种聚类分析方法。*Biometrics*，21(2):362–375，1965年6月。

[69] 迈克尔·B·艾森、保罗·T·斯佩尔曼、帕特里克·O·布朗、大卫·博茨坦。全基因组表达模式的聚类分析与展示。*Proceedings of the National Academy of Sciences*，95(25):14863–14868，1998年12月。

[70] Y·埃尔-松巴蒂、M.A. 伊斯梅尔、M·法鲁克。一种针对大型数据库的高效基于密度的聚类算法。载于*第16届IEEE人工智能工具国际会议，2004年。ICTAI 2004*，第673–677页，2004年11月。

[71] M·埃斯特、H·克里格尔、J·桑德、X·徐。一种在大型空间数据库中发现噪声簇的基于密度的算法。载于E·西穆迪斯、J·韩、U·法亚德编，《*第二届知识发现与数据挖掘国际会议*》，第226–231页，俄勒冈州波特兰，1996年。AAAI出版社。

[72] B·埃弗里特、S·兰道、M·利斯。*聚类分析*。牛津大学出版社，美国纽约，第四版，2001年。

[73] B.S. 埃弗里特。*聚类分析*。Halsted出版社，美国纽约、加拿大多伦多，第三版，1993年。

[74] 阿布萨洛姆·E·埃祖格武、阿比奥敦·M·伊昆、奥拉伊德·O·奥耶拉德、莱斯·阿布阿里加、杰弗里·O·阿古沙卡、克里斯托弗·I·埃克、安德罗尼库斯·A·阿金耶卢。聚类算法综合综述：最先进的机器学习应用、分类、挑战与未来研究前景。*Engineering Applications of Artificial Intelligence*，110:104743，2022年。

[75] 阿布萨洛姆·E·埃祖格武、阿米特·K·舒克拉、莫伊诺卢瓦·B·阿格贝杰、奥拉伊德·N·奥耶拉德、阿丹·何塞-加西亚、杰弗里·O·阿古沙卡。自动聚类算法：相关文献的系统综述与文献计量分析。*Neural Computing and Applications*，33(11):6247–6306，2020年。

[76] V·法伯。聚类与连续K-均值算法。*Los Alamos Science*，22:138–144，1994年。

[77] 阿迪勒·法哈德、纳吉拉·阿尔沙特里、扎希尔·塔里、阿卜杜拉·阿拉姆里、易卜拉欣·哈利勒、阿尔伯特·Y·佐马亚、塞布蒂·福福、阿卜杜勒阿齐兹·布拉斯。大数据聚类算法综述：分类与实证分析。*IEEE Transactions on Emerging Topics in Computing*，2(3):267–279，2014年。

[78] 毛里齐奥·菲利波内、弗朗切斯科·卡马斯特拉、弗朗切斯科·马苏利、斯特凡诺·罗韦塔。核与谱聚类方法综述。*Pattern Recognition*，41(1):176–190，2008年1月。

[79] R. A. 费舍尔。分类学问题中多重测量的使用。*Annals of Eugenics*，7(2):179–188，1936年9月。

[80] 沃尔特·D·费舍尔。关于最大同质性的分组。*Journal of the American Statistical Association*，53(284):789–798，1958年。

[81] P·福贾、G·佩尔坎内拉、C·桑索内、M·文托。一种基于图的聚类方法及其应用。载于*第二届脑、视觉与人工智能进展国际会议论文集*，第277–287页，德国柏林、海德堡，2007年。Springer-Verlag。

[82] P·福贾、G·佩尔坎内拉、C·桑索内、M·文托。基于图的聚类算法基准测试。*Image and Vision Computing*，27(7):979–988，2009年6月。

[83] 爱德华·福吉。多变量数据的聚类分析：效率与分类的可解释性。*Biometrics*，21(3):768–769，1965年。

[84] C·弗雷利。多少个簇？哪种聚类方法？通过基于模型的聚类分析回答。*The Computer Journal*，41(8):578–588，1998年8月。

[85] K·福永、L·霍斯特特勒。密度函数梯度的估计及其在模式识别中的应用。*IEEE Transactions on Information Theory*，21(1):32–40，1975年1月。

[86] 福岛邦彦。认知机：一种自组织多层神经网络。*Biological Cybernetics*，20(3–4):121–136，1975年。

[87] Y·福山、M·菅野。为模糊C-均值方法选择簇数的新方法。载于*第五届模糊系统研讨会论文集*，第247–250页，1989年。

[88] 穆罕默德·梅哈特·加贝尔、阿尔卡季·扎斯拉夫斯基、肖纳利·克里希纳斯瓦米。数据流挖掘：综述。*ACM SIGMOD Record*，34(2):18–26，2005年6月。

[89] G·甘。*基于模糊模型和均值漂移的子空间聚类*。博士论文，数学与统计系，约克大学，加拿大多伦多，安大略省，2007年3月。

## 参考文献

[90] G. Gan, C. Ma, and J. Wu. *Data Clustering: Theory, Algorithms, and Applications*, volume 20 of *ASA-SIAM Series on Statistics and Applied Probability*. SIAM Press, SIAM, Philadelphia, ASA, Alexandria, VA, USA, 2007.

[91] G. Gan and J. Wu. A convergence theorem for the fuzzy subspace clustering (fsc) algorithm. *Pattern Recognition*, 41(6):1939–1947, June 2008.

[92] G. Gan, J. Wu, and Z. Yang. A fuzzy subspace algorithm for clustering high dimensional data. In X. Li, O.R. Zaiane, and Z. Li, editors, *Lecture Notes in Artificial Intelligence*, volume 4093, pages 271–278. Springer, August 2006.

[93] G. Gan, Z. Yang, and J. Wu. A genetic *k*-modes algorithm for clustering categorical data. In X. Li, S. Wang, and Z.Y. Dong, editors, *Proceedings on Advanced Data Mining and Applications: First International Conference, ADMA 2005, Wuhan, China*, volume 3584 of *Lecture Notes in Artificial Intelligence*, pages 195–202. Springer-Verlag GmbH, July 2005.

[94] Guojun Gan. *Data Clustering in C++: An Object-Oriented Approach*. Chapman & Hall/CRC Press, Boca Raton, FL, 2011.

[95] Guojun Gan and Michael Kwok-Po Ng. Subspace clustering using affinity propagation. *Pattern Recognition*, 48(4):1455–1464, April 2015.

[96] Guojun Gan and Jianhong Wu. Subspace clustering for high dimensional categorical data. *ACM SIGKDD Explorations Newsletter*, 6(2):87–94, December 2004.

[97] Guojun Gan, Jianhong Wu, and Zijiang Yang. Partcat: A subspace clustering algorithm for high dimensional categorical data. In *The 2006 IEEE International Joint Conference on Neural Network Proceedings*, pages 4406–4412. IEEE, 2006.

[98] Guojun Gan, Yuping Zhang, and Dipak K. Dey. Clustering by propagating probabilities between data points. *Applied Soft Computing*, 41:390–399, April 2016.

[99] V. Ganti, J. Gehrke, and R. Ramakrishnan. CACTUS: Clustering categorical data using summaries. In S. Chaudhuri and D. Madigan, editors, *Proceedings of the Fifth ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, pages 73–83, N.Y., August 1999. ACM Press.

[100] I. Gath and A.B. Geva. Unsupervised optimal fuzzy clustering. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 11(7):773–780, July 1989.

[101] Alan Genz and Frank Bretz. *Computation of Multivariate Normal and t Probabilities*. Springer, New York, NY, 2009.

[102] David Gibson, Jon Kleinberg, and Prabhakar Raghavan. Clustering categorical data: an approach based on dynamical systems. *The VLDB Journal The International Journal on Very Large Data Bases*, 8(3–4):222–236, February 2000.

[103] Fred Glover, Eric Taillard, and Eric Taillard. A user’s guide to tabu search. *Annals of Operations Research*, 41(1):1–28, March 1993.

[104] S. Goil, H.S. Nagesh, and A. Choudhary. MAFIA: Efficient and scalable subspace clustering for very large datasets. Technical Report CPDC-TR-9906-010, Northwestern University, June 1999.

[105] Amin Golzari Oskouei, Negin Samadi, Shirin Khezri, Arezou Najafi Moghaddam, Hamidreza Babaei, Kiavash Hamini, Saghar Fath Najavan, Asgarali Bouyer, and Bahman Arasteh. Feature-weighted fuzzy clustering methods: An experimental review. *Neurocomputing*, 619:129176, February 2025.

[106] A.D. Gordon. A review of hierarchical classification. *Journal of the Royal Statistical Society. Series A (General)*, 150(2):119, 1987.

[107] A.D. Gordon. Hierarchical classification. In P. Arabie, L.J. Hubert, and G.De Soete, editors, *Clustering and Classification*, pages 65–121, River Edge, NJ, USA, 1996. World Scientific.

[108] Anjana Gosain and Sonika Dahiya. Performance analysis of various fuzzy clustering algorithms: A review. *Procedia Computer Science*, 79:100–111, 2016.

[109] J.C. Gower. A general coefficient of similarity and some of its properties. *Biometrics*, 27(4):857, December 1971.

[110] J.C. Gower and G.J.S. Ross. Minimum spanning trees and single linkage cluster analysis. *Applied Statistics*, 18(1):54, 1969.

[111] P. Grabusts and A. Borisov. Using grid-clustering methods in data classification. In *Proceedings. International Conference on Parallel Computing in Electrical Engineering*, PCEE-02, pages 425–426. IEEE Comput. Soc, 2022.

[112] S. Grossberg. Adaptive pattern classification and universal recoding: I. parallel development and coding of neural feature detectors. *Biological Cybernetics*, 23(3):121–134, 1976.

[113] Stephen Grossberg. Adaptive pattern classification and universal recoding: Ii. feedback, expectation, olfaction, illusions. *Biological Cybernetics*, 23(4):187–202, December 1976.

[114] M. Grötschel and Y. Wakabayashi. A cutting plane algorithm for a clustering problem. *Mathematical Programming*, 45(1-3):59–96, aug 1989.

[115] S. Guha, A. Meyerson, N. Mishra, R. Motwani, and L. O'Callaghan. Clustering data streams: theory and practice. *IEEE Transactions on Knowledge and Data Engineering*, 15(3):515–528, May 2003.

[116] S. Guha, R. Rastogi, and K. Shim. ROCK: a robust clustering algorithm for categorical attributes. In *Proceedings 15th International Conference on Data Engineering (Cat. No.99CB36337)*. IEEE, 1999.

[117] Sudipto Guha, Rajeev Rastogi, and Kyuseok Shim. CURE: an efficient clustering algorithm for large databases. In *Proceedings of the 1998 ACM SIGMOD international conference on Management of data, SIGMOD/PODS98*. ACM, June 1998.

[118] M. Halkidi, Y. Batistakis, and M. Vazirgiannis. Cluster validity methods: part I. *ACM SIGMOD Record*, 31(2), 2002.

[119] M. Halkidi, Y. Batistakis, and M. Vazirgiannis. Clustering validity checking methods: part II. *ACM SIGMOD Record*, 31(3), 2002.

[120] Emrah Hancer and Dervis Karaboga. A comprehensive survey of traditional, merge-split and evolutionary approaches proposed for determination of cluster number. *Swarm and Evolutionary Computation*, 32:49–67, February 2017.

[121] Emrah Hancer, Bing Xue, and Mengjie Zhang. A survey on feature selection approaches for clustering. *Artificial Intelligence Review*, 53(6):4519–4545, 2020.

[122] Muhammad Haris, Yusliza Yusoff, Azlan Mohd Zain, Abid Saeed Khat- tak, and Syed Fawad Hussain. Breaking down multi-view clustering: A comprehensive review of multi-view approaches for complex data struc- tures. *Engineering Applications of Artificial Intelligence*, 132:107857, June 2024.

[123] Erez Hartuv and Ron Shamir. A clustering algorithm based on graph connectivity. *Information Processing Letters*, 76(4–6):175–181, Decem- ber 2000.

[124] R. Hathaway, J.C. Bezdek, and W. Tucker. An improved convergence theorem for the fuzzy c-means clustering algorithms. In J.C. Bezdek, editor, *Analysis of Fuzzy Information*, volume III, pages 123–131. CRC Press, Inc., 1987.

[125] Richard J. Hathaway and James C. Bezdek. Local convergence of the fuzzy c-means algorithms. *Pattern Recognition*, 19(6):477–480, January 1986.

[126] Christian Hennig, Marina Meila, Fionn Murtagh, and Roberto Rocci, editors. *Handbook of cluster analysis*. Chapman & Hall/CRC Handbooks of modern statistical methods. CRC Press, Taylor & Francis Group, Boca Raton, FL, 2016.

[127] Rui Henriques and Sara C. Madeira. Triclustering algorithms for three-dimensional data analysis: A comprehensive survey. *ACM Computing Surveys*, 51(5):1–43, September 2018.

[128] J.H. Holland. *Adaptation in Natural and Artificial Systems*. University of Michigan Press, Ann Arbor, MI, 1975.

[129] Eric W. Holman. Statistical properties of large published classifications. *Journal of Classification*, 9(2):187–210, December 1992.

[130] F. Höppner, F. Klawonn, R. Kruse, and T. Runkler. *Fuzzy Cluster Analysis: Methods for Classification, Data Analysis and Image Recognition*. Wiley, 1999.

[131] Juhua Hu and Jian Pei. Subspace multi-clustering: a review. *Knowledge and Information Systems*, 56(2):257–284, October 2017.

[132] K.A. Hua, S.D. Lang, and W.K. Lee. A decomposition-based simulated annealing technique for data clustering. In ACM, editor, *Proceedings of the Thirteenth ACM SIGACT-SIGMOD-SIGART Symposium on Principles of Database Systems*, May 24–26, 1994, Minneapolis, MN, volume 13, pages 117–128, New York, NY 10036, USA, 1994. ACM Press.

[133] Huajuan Huang, Chen Wang, Xiuxi Wei, and Yongquan Zhou. Deep image clustering: A survey. *Neurocomputing*, 599:128101, September 2024.

[134] Z. Huang. Clustering large data sets with mixed numeric and categorical values. In *Knowledge discovery and data mining: techniques and applications*. World Scientific, 1997.

[135] Z. Huang. A fast clustering algorithm to cluster very large categorical data sets in data mining. In *SIGMOD Workshop on Research Issues on Data Mining and Knowledge Discovery*, Tucson, Arizona, May 1997.

[136] Zhexue Huang. Extensions to the k-means algorithm for clustering large data sets with categorical values. *Data Mining and Knowledge Discovery*, 2(3):283–304, 1998.

[137] Zhexue Huang and M.K. Ng. A fuzzy k-modes algorithm for clustering categorical data. *IEEE Transactions on Fuzzy Systems*, 7(4):446–452, 1999.

## 参考文献

[138] M. Ichino. 混合特征的通用度量：模式识别的笛卡尔空间理论。载于*1988年IEEE系统、人与控制论国际会议论文集*，第1卷，第494–497页。IEEE，1988年。

[139] M. Ichino 和 H. Yaguchi. 用于混合特征类型数据分析的广义闵可夫斯基度量。*IEEE系统、人与控制论汇刊*，24(4):698–708，1994年4月。

[140] Abiodun M. Ikotun, Absalom E. Ezugwu, Laith Abualigah, Belal Abuhaija, 和 Jia Heming. K-means聚类算法：综述、变体分析及大数据时代的进展。*信息科学*，622:178–210，2023年。

[141] Abiodun M. Ikotun, Faustin Habyarimana, 和 Absalom E. Ezugwu. 自动聚类的聚类有效性指标：综述。*Heliyon*，11(2):e41953，2025年1月。

[142] M.A. Ismail 和 Shokri Z. Selim. 模糊c-均值：解的最优性与算法的有效终止。*模式识别*，19(6):481–485，1986年1月。

[143] Julien Jacques 和 Cristian Preda. 函数数据聚类：综述。*数据分析与分类进展*，8(3):231–255，2013年11月。

[144] A.K. Jain, M.N. Murty, 和 P.J. Flynn. 数据聚类：综述。*ACM计算综述*，31(3):264–323，1999年9月。

[145] A.K. Jain. 数据聚类：超越k-means的50年。*模式识别快报*，31(8):651–666，2010年。

[146] A.K. Jain 和 R.C. Dubes. *聚类数据算法*。Prentice Hall，Englewood Cliffs，新泽西州，1988年。

[147] A.K. Jain, P.W. Duin, 和 Jianchang Mao. 统计模式识别：综述。*IEEE模式分析与机器智能汇刊*，22(1):4–37，2000年。

[148] M. Jambu. *数据分析的自动分类*。Dunod，巴黎，1978年。

[149] C.J. Jardine, N. Jardine, 和 R. Sibson. 分类层次结构的结构与构建。*数学生物科学*，1(2):173–179，1967年1月。

[150] Robert E. Jensen. 用于聚类分析的动态规划算法。*运筹学*，17(6):1034–1057，1969年12月。

[151] Daxin Jiang, Chun Tang, 和 Aidong Zhang. 基因表达数据的聚类分析：综述。*IEEE知识与数据工程汇刊*，16(11):1370–1386，2004年11月。

[152] Liping Jing, Michael K. Ng, 和 Joshua Zhexue Huang. 一种用于高维稀疏数据子空间聚类的熵加权k-means算法。*IEEE知识与数据工程汇刊*，19(8):1026–1041，2007年8月。

[153] Stephen C. Johnson. 层次聚类方案。*心理测量学*，32(3):241–254，1967年9月。

[154] Adán José-García 和 Wilfrido Gómez-Flores. 使用自然启发元启发式方法的自动聚类：综述。*应用软计算*，41:192–213，2016年4月。

[155] G. Karypis, Eui-Hong Han, 和 V. Kumar. Chameleon：使用动态建模的层次聚类。*计算机*，32(8):68–75，1999年。

[156] L. Kaufman 和 P.J. Rousseeuw. *在数据中发现群体——聚类分析导论*。Wiley概率与数学统计丛书。John Wiley & Sons, Inc.，纽约，1990年。

[157] D. Keim 和 A. Hinneburg. 最优网格聚类：突破高维聚类中的维度灾难。载于*第25届超大型数据库国际会议论文集（VLDB '99）*，第506–517页，旧金山，1999年9月。Morgan Kaufmann。

[158] Hans-Peter Kriegel, Peer Kröger, 和 Arthur Zimek. 高维数据聚类：子空间聚类、基于模式的聚类和相关聚类综述。*ACM知识发现数据汇刊*，3(1):1–58，2009年3月。

[159] K. Krishna 和 M. Narasimha Murty. 遗传k-means算法。*IEEE系统、人与控制论汇刊，B部分（控制论）*，29(3):433–439，1999年6月。

[160] Nur Laila Ab Ghani, Izzatdin Abdul Aziz, 和 Said Jadid AbdulKadir. 高维数据流中的子空间聚类：系统文献综述。*计算机、材料与连续体*，75(2):4649–4668，2023年。

[161] G.N. Lance 和 W.T. Williams. 分类排序策略的一般理论：1. 层次系统。*计算机杂志*，9(4):373–380，1967年2月。

[162] G.N. Lance 和 W.T. Williams. 分类排序策略的一般理论：2. 聚类系统。*计算机杂志*，10(3):271–277，1967年3月。

[163] L. Legendre 和 P. Legendre. *数值生态学*。Elsevier Scientific，纽约，1983年。

[164] Yee Leung, Jiang-She Zhang, 和 Zong-Ben Xu. 通过尺度空间滤波进行聚类。*IEEE模式分析与机器智能汇刊*，22(12):1396–1410，2000年。

[165] M. Sh. Levin. 组合聚类：文献综述、方法、示例。*通信技术与电子学杂志*，60(12):1403–1428，2015年12月。

[166] C. Li 和 G. Biswas. 使用混合数值和名义数据的无监督学习。*IEEE知识与数据工程汇刊*，14(4):673–690，2002年7月。

[167] Aristidis Likas, Nikos Vlassis, 和 Jakob J. Verbeek. 全局k-means聚类算法。*模式识别*，36(2):451–461，2003年2月。

[168] N.P. Lin, C. Chang, H.-E. Chueh, H.-J. Chen, 和 W.-H. Hao. 一种用于聚类分析的偏转网格算法。*WSEAS计算机汇刊*，7(4):125–132，2008年。

[169] Bing Liu, Yiyuan Xia, 和 Philip S. Yu. 通过决策树构建进行聚类。载于*第九届信息与知识管理国际会议论文集*，CIKM00，第20–29页。ACM，2000年11月。

[170] S.P. Lloyd. PCM中的最小二乘量化。*IEEE信息论汇刊*，28(2):129–137，1982年。

[171] M. Lorr. *社会科学家的聚类分析*。Jossey-Bass社会科学与行为科学丛书。Jossey-Bass，旧金山，华盛顿，伦敦，1983年。

[172] Stephen Lynch. *Python简单入门*。CRC Press，佛罗里达州博卡拉顿，2024年。

[173] P. Macnaughton-Smith, W.T. Williams, M.B. Dale, 和 L.G. Mockett. 相异性分析：一种新的层次细分技术。*自然*，202(4936):1034–1035，1964年6月。

[174] J.B. MacQueen. 多变量观测的分类与分析方法。载于L.M. LeCam 和 J. Neyman 编辑的*第五届伯克利数学统计与概率研讨会论文集*，第1卷，第281–297页，加利福尼亚州伯克利，1967年。加州大学出版社。

[175] Mahmoud A. Mahdi, Khalid M. Hosny, 和 Ibrahim Elhenawy. 大数据可扩展聚类算法：综述。*IEEE Access*，9:80015–80027，2021年。

[176] Jianchang Mao 和 A.K. Jain. 用于超椭球聚类（HEC）的自组织网络。*IEEE神经网络汇刊*，7(1):16–29，1996年1月。

[177] W.L. Martinez 和 A.R. Martinez. *使用MATLAB进行探索性数据分析*。计算机科学与数据分析。Chapman & Hall/CRC，佛罗里达州博卡拉顿，美国，2005年。

[178] G.J. McLachlan 和 T. Krishnan. *EM算法及其扩展*。Wiley，纽约州，美国，1997年。

[179] Paul D. McNicholas. 基于模型的聚类。*分类学杂志*，33(3):331–373，2016年10月。

[180] X. Meng 和 D. van Dyk. EM算法——一首以快速新曲调演唱的古老民谣。*皇家统计学会杂志。B辑（方法论）*，59(3):511–567，1997年。

[181] Pierre Michaud. 聚类技术。*未来一代计算机系统*，13(2–3):135–147，1997年11月。

[182] Glenn W. Milligan. 超度量层次聚类算法。*心理测量学*，44(3):343–346，1979年9月。

[183] Erxue Min, Xifeng Guo, Qiang Liu, Gen Zhang, Jianjing Cui, 和 Jun Long. 深度学习聚类综述：从网络架构的视角。*IEEE Access*，6:39501–39514，2018年。

[184] S. Miyamoto, H. Ichihashi, 和 K. Honda. *模糊聚类算法：c-Means聚类方法及应用*。Springer-Verlag，柏林，海德堡，2008年。

[185] N. Mladenović 和 P. Hansen. 变邻域搜索。*计算机与运筹学*，24(11):1097–1100，1997年11月。

[186] Donald G. Morrison. 聚类分析中的测量问题。*管理科学*，13(12):B–775–B–780，1967年8月。

[187] Anirban Mukhopadhyay, Ujjwal Maulik, 和 Sanghamitra Bandyopadhyay. 多目标进化聚类综述。*ACM计算综述*，47(4):1–46，2015年5月。

[188] John M. Mulvey 和 Harlan P. Crowder. 聚类分析：拉格朗日松弛的一个应用。*管理科学*，25(4):329–340，1979年4月。

## 参考文献

[189] F. Murtagh. 近期层次聚类算法进展综述。*The Computer Journal*, 26(4):354–359, 1983年11月。

[190] Fionn Murtagh. 树状图计数：一项综述。*Discrete Applied Mathematics*, 7(2):191–199, 1984年2月。

[191] Emmanuel Müller, Stephan Günnemann, Ira Assent, and Thomas Seidl. 评估高维数据子空间投影中的聚类。*Proceedings of the VLDB Endowment*, 2(1):1270–1281, 2009年8月。

[192] H. Nagesh, S. Goil, and A. Choudhary. 用于聚类海量数据集的自适应网格。发表于*First SIAM international conference on Data Mining*，美国伊利诺伊州芝加哥，2001年4月5-7日。

[193] Satyasai Jagannath Nanda and Ganapati Panda. 受自然启发的元启发式算法在划分聚类中的综述。*Swarm and Evolutionary Computation*, 16:1–18, 2014年6月。

[194] Sami Naouali, Semeh Ben Salem, and Zied Chtourou. 分类数据聚类：一项综述。*International Journal of Information Technology & Decision Making*, 19(01):49–96, 2020年1月。

[195] Mariá C.V. Nascimento and André C.P.L.F. de Carvalho. 图聚类的谱方法——一项综述。*European Journal of Operational Research*, 211(2):221–231, 2011年6月。

[196] Andrew Y. Ng, Michael I. Jordan, and Yair Weiss. 关于谱聚类：分析与算法。发表于*Proceedings of the 15th International Conference on Neural Information Processing Systems: Natural and Synthetic*, NIPS’01, 第849–856页，美国马萨诸塞州剑桥市，2001年。MIT Press。

[197] Michael K. Ng and Joyce C. Wong. 使用禁忌搜索技术聚类分类数据集。*Pattern Recognition*, 35(12):2783–2790, 2002年12月。

[198] Hai-Long Nguyen, Yew-Kwong Woon, and Wee-Keong Ng. 数据流聚类与分类综述。*Knowledge and Information Systems*, 45(3):535–569, 2014年。

[199] Yigit Oktar and Mehmet Turkan. 基于稀疏性的聚类方法综述。*Signal Processing*, 148:20–30, 2018年7月。

[200] L. Orloci. 一种用于植物群落分类的凝聚方法。*The Journal of Ecology*, 55(1):193, 1967年3月。

[201] Gbeminiyi John Oyewole and George Alex Thopil. 数据聚类：应用与趋势。*Artificial Intelligence Review*, 56(7):6439–6475, 2022年。

[202] Divya Pandove, Shivan Goel, and Rinkl Rani. 高维和大规模数据集聚类的系统性综述。*ACM Transactions on Knowledge Discovery from Data*, 12(2):1–68, 2018年。

[203] N.H. Park and W.S. Lee. 数据流上的基于网格的子空间聚类。发表于*Proceedings of the sixteenth ACM conference on Conference on information and knowledge management*, 第801–810页，美国纽约州纽约市，2007年。ACM。

[204] Lance Parsons, Ehtesham Haque, and Huan Liu. 高维数据的子空间聚类：一项综述。*ACM SIGKDD Explorations Newsletter*, 6(1):90–105, 2004年6月。

[205] A. Patrikainen and M. Meila. 比较子空间聚类。*IEEE Transactions on Knowledge and Data Engineering*, 18(7):902–916, 2006年7月。

[206] D. Pelleg and A. Moore. 使用几何推理加速精确*k*-均值算法。发表于*Proceedings of the fifth ACM SIGKDD international conference on Knowledge discovery and data mining*, 第277–281页，美国加利福尼亚州圣迭戈市，1999年。ACM Press。

[207] S.J. Phillips. *k*-均值及相关聚类算法的加速。发表于D. Mount and C. Stein编辑的*ALENEX: International Workshop on Algorithm Engineering and Experimentation, LNCS*, 第2409卷, 第166–177页，美国加利福尼亚州旧金山市，2002年。Springer-Verlag Heidelberg。

[208] Cecilia M. Procopiuc, Michael Jones, Pankaj K. Agarwal, and T.M. Murali. 一种用于快速投影聚类的蒙特卡洛算法。发表于*Proceedings of the 2002 ACM SIGMOD international conference on Management of data, SIGMOD/PODS02*, 第418–427页。ACM, 2002年6月。

[209] B.-Z. Qiu, X.-L. Li, and J.-Y. Shen. 基于相交划分和密度估计的网格聚类算法。发表于*Proceedings of the 2007 international conference on Emerging technologies in knowledge discovery and data mining*, 第368–377页，德国柏林，海德堡，2007年。Springer-Verlag。

[210] R. Michalski. 大豆（小型），1980年。

[211] R. Quinlan. 汽车MPG，1993年。

[212] M.R. Rao. 聚类分析与数学规划。*Journal of the American Statistical Association*, 66(335):622–626, 1971年9月。

[213] Sura Raya, Mariam Orabi, Imad Afyouni, and Zaher Al Aghbari. 使用深度学习进行多模态数据聚类：一项系统性综述。*Neurocomputing*, 607:128348, 2024年11月。

[214] Yazhou Ren, Jingyu Pu, Zhimeng Yang, Jie Xu, Guofeng Li, Xiaorong Pu, Philip S. Yu, and Lifang He. 深度聚类：一项全面综述。*IEEE Transactions on Neural Networks and Learning Systems*, 第1–21页, 2024年。

[215] Hermes Robles-Berumen, Amelia Zafra, and Sebastián Ventura. 遗传算法在聚类中的综述：分类与实证分析。*Swarm and Evolutionary Computation*, 91:101720, 2024年12月。

[216] F.J. Rohlf. 算法81：树状图绘制。*The Computer Journal*, 17(1):89–91, 1974年2月。

[217] Lior Rokach. 聚类算法综述。发表于*Data Mining and Knowledge Discovery Handbook*, 第269–298页。Springer US, 2009年。

[218] Kenneth Rose, Eitan Gurewitz, and Geoffrey C. Fox. 聚类中的统计力学与相变。*Physical Review Letters*, 65(8):945–948, 1990年8月。

[219] Samuel Rota Bulò and Marcello Pelillo. 优势集聚类：一项综述。*European Journal of Operational Research*, 262(1):1–13, 2017年10月。

[220] D.E. Rumelhart and D. Zipser. 通过竞争学习发现特征。发表于*Parallel distributed processing: explorations in the microstructure of cognition, vol. 1: foundations*, 第151–193页，美国马萨诸塞州剑桥市，1986年。MIT Press。

[221] E.H. Ruspini. 一种新的聚类方法。*Information and Control*, 15:22–32, 1969年。

[222] Jörg Sander, Martin Ester, Hans-Peter Kriegel, and Xiaowei Xu. 空间数据库中基于密度的聚类：算法GDBSCAN及其应用。*Data Mining and Knowledge Discovery*, 2(2):169–194, 1998年。

[223] Amit Saxena, Mukesh Prasad, Akshansh Gupta, Neha Bharill, Om Prakash Patel, Aruna Tiwari, Meng Joo Er, Weiping Ding, and Chin-Teng Lin. 聚类技术与发展综述。*Neurocomputing*, 267:664–681, 2017年12月。

[224] E. Schikuta. 网格聚类：一种针对超大数据集的高效层次聚类方法。发表于*Proceedings of 13th International Conference on Pattern Recognition*。IEEE, 1996年。

[225] E. Schikuta and M. Erhart. BANG聚类系统：基于网格的数据分析。发表于X. Liu, P. Cohen, and M. Berthold编辑的*Lecture Notes in Computer Science*, 第1280卷, 第513–524页，德国柏林海德堡，1997年。Springer-Verlag。

[226] J. Scoltock. 聚类分析文献综述。*The Computer Journal*, 25(1):130–134, 1982年2月。

[227] A.J. Scott and M.J. Symons. 基于似然比准则的聚类方法。*Biometrics*, 27(2):387–397, 1971年6月。

[228] George S Sebestyen. *模式识别中的决策过程*。Macmillan, 纽约州纽约市, 1962年。

[229] Shokri Z. Selim and M.A. Ismail. K-均值类型算法：一个广义收敛定理和局部最优性表征。*IEEE Transactions on Pattern Analysis and Machine Intelligence*, PAMI-6(1):81–87, 1984年1月。

[230] Gholamhosein Sheikholeslami, Surojit Chatterjee, and Aidong Zhang. Wavecluster：一种用于超大型数据库中空间数据的基于小波的聚类方法。*The VLDB Journal The International Journal on Very Large Data Bases*, 8(3–4):289–304, 2000年2月。

[231] R. Sibson. SLINK：单链接聚类方法的最优高效算法。*The Computer Journal*, 16(1):30–34, 1973年1月。

[232] Jonathan A. Silva, Elaine R. Faria, Rodrigo C. Barros, Eduardo R. Hruschka, André C.P.L.F. de Carvalho, and João Gama. 数据流聚类：一项综述。*ACM Computing Surveys*, 46(1):1–31, 2013年7月。

[233] Kelvin Sim, Vivekanand Gopalkrishnan, Arthur Zimek, and Gao Cong. 增强子空间聚类综述。*Data Mining and Knowledge Discovery*, 26(2):332–397, 2012年2月。

[234] Jaswinder Singh and Damanpreet Singh. 人工智能中用于知识发现的聚类技术全面综述：分类、挑战、应用与未来前景。*Advanced Engineering Informatics*, 62:102799, 2024年10月。

[235] Tony Sintes. Sams 21天自学面向对象编程，2002年。包含索引。

[236] Hugo Steinhaus. 论物质体的划分。*Bulletin of the Polish Academy of Sciences*, Cl. III — Vol. IV(12):801–804, 1956年。法语。

[237] Douglas Steinley. k-均值聚类：半个世纪的综合。*British Journal of Mathematical and Statistical Psychology*, 59:1–34, 2006年。

[238] Gero Szepannek. clustMixType：R中用户友好的混合类型数据聚类。*The R Journal*, 10(2):200, 2019年。

[239] Kamal Taha. 半监督与无监督聚类：综述与实验评估。*Information Systems*, 114:102178, 2023年3月。

## 参考文献

[240] M. Teboulle. 一种基于中心的聚类方法的统一连续优化框架。*机器学习研究杂志*，8:65–102，2007年。

[241] S. Theodoridis 和 K. Koutroubas。*模式识别*。学术出版社，伦敦，1999年。

[242] Roberto Todeschini, Davide Ballabio, Veronica Termopoli, 和 Viviana Consonni. 68种聚类有效性指标的扩展多元比较：综述。*化学计量学与智能实验室系统*，251:105117，2024年8月。

[243] J. Valente de Oliveira 和 W. Pedrycz。*模糊聚类及其应用进展*。John Wiley & Sons, Inc.，纽约州纽约市，美国，2007年。

[244] C.J. van Rijsbergen. 算法47：一种聚类算法。*计算机杂志*，13(1):113–115，1970年2月。

[245] Hrishikesh D. Vinod. 整数规划与分组理论。*美国统计协会杂志*，64(326):506–519，1969年6月。

[246] Ulrike von Luxburg. 谱聚类教程。*统计与计算*，17(4):395–416，2007年8月。

[247] Hong-Yu Wang, Jie-Sheng Wang, 和 Guan Wang. 模糊聚类有效性评估方法综述。*信息科学*，618:270–297，2022年12月。

[248] L. Wang 和 Z. Wang. CUBN：一种基于密度和距离的聚类算法。收录于*2003年国际机器学习与控制论会议*，第108–112页，2003年11月。

[249] Pingxin Wang, Xibei Yang, Weiping Ding, Jianming Zhan, 和 Yiyu Yao. 三支聚类：基础、综述与挑战。*应用软计算*，151:111131，2024年1月。

[250] W. Wang, J. Yang, 和 R.R. Muntz. STING：一种用于空间数据挖掘的统计信息网格方法。收录于 M. Jarke, M.J. Carey, K.R. Dittrich, F.H. Lochovsky, 和 P. Loucopoulos 以及 M.A. Jeusfeld 编辑的*第二十三届超大型数据库国际会议*，第186–195页，希腊雅典，1997年8月。Morgan Kaufmann。

[251] Yizhang Wang, Jiaxin Qian, Muhammad Hassan, Xinyu Zhang, Tao Zhang, Chao Yang, Xingxing Zhou, 和 Fengjin Jia. 密度峰值聚类算法：2014–2023十年综述。*专家系统应用*，238:121860，2024年3月。

[252] Joe H. Ward. 用于优化目标函数的层次分组。*美国统计协会杂志*，58(301):236–244，1963年3月。

[253] Joe H. Ward 和 Marion E. Hook. 层次分组程序在分组剖面问题中的应用。*教育与心理测量*，23(1):69–81，1963年4月。

[254] Peter Willett. 层次文档聚类的最新趋势：批判性综述。*信息处理与管理*，24(5):577–597，1988年1月。

[255] D. Wishart. 具有异常值检测、混合变量和缺失值的k-means聚类。收录于*实证研究中的探索性数据分析*，第216–226页。Springer Berlin Heidelberg，2003年。

[256] J.H. Wolfe. 通过多元混合分析进行模式聚类。*多元行为研究*，5:329–350，1970年。

[257] Kyoung-Gu Woo, Jeong-Hoon Lee, Myoung-Ho Kim, 和 Yoon-Joon Lee. FINDIT：一种使用维度投票的快速智能子空间聚类算法。*信息与软件技术*，46(4):255–271，2004年3月。

[258] Xi Xiao, Hailong Ma, Guojun Gan, Qing Li, Bin Zhang, 和 Shutao Xia. 针对噪声数据的鲁棒*k*-均值型聚类。*IEEE神经网络与学习系统汇刊*，第1–15页，2024年。

[259] Dongkuan Xu 和 Yingjie Tian. 聚类算法综合综述。*数据科学年鉴*，2(2):165–193，2015年。

[260] R. Xu 和 D.C. Wunsch, II. *聚类*。Wiley-IEEE Press，新泽西州霍博肯，2009年。

[261] R. Xu 和 D. Wunsch II. 聚类算法综述。*IEEE神经网络汇刊*，16(3):645–678，2005年5月。

[262] Rui Xu 和 Donald C. Wunsch. 生物医学研究中的聚类算法：综述。*IEEE生物医学工程评论*，3:120–154，2010年。

[263] Xiaowei Xu, Jochen Jäger, 和 Hans-Peter Kriegel. 一种用于大型空间数据库的快速并行聚类算法。*数据挖掘与知识发现*，3(3):263–290，1999年。

[264] Jiong Yang, Wei Wang, Haixun Wang, 和 P. Yu. δ-聚类：在大型数据集中捕获子空间相关性。收录于*第18届国际数据工程会议论文集*，ICDE-02，第517–528页。IEEE Comput. Soc，2002年。

[265] M.-S. Yang. 模糊聚类综述。*数学与计算机建模*，18(11):1–16，1993年12月。

[266] Yan Yang 和 Hao Wang. 多视图聚类：综述。*大数据挖掘与分析*，1(2):83–107，2018年6月。

[267] Guoxian Yu, Liangrui Ren, Jun Wang, Carlotta Domeniconi, 和 Xiangliang Zhang. 多重聚类：最新进展与展望。*计算机科学评论*，52:100621，2024年5月。

[268] Heng Yu 和 Xiaolan Hou. 天文学中的层次聚类。*天文学与计算*，41:100662，2022年10月。

[269] L.A. Zadeh. 模糊集。*信息与控制*，8:338–353，1965年。

[270] O.R. Zaiane 和 C. Lee. 在存在障碍物的情况下对空间数据进行聚类：一种基于密度的方法。收录于*国际数据库工程与应用研讨会论文集，2002年*，第214–223页，2002年7月。

[271] B. Zhang, M. Hsu, 和 U. Dayal. k-调和均值 - 一种具有提升功能的空间聚类算法。收录于*第一届时间、空间和时空数据挖掘国际研讨会论文集-修订版*，*计算机科学讲义*第2007卷，第31–45页，英国伦敦，2001年。Springer-Verlag。

[272] Bin Zhang. *基于中心的聚类算法性能比较*，第63–74页。Springer Berlin Heidelberg，2003年。

[273] Tian Zhang, Raghu Ramakrishnan, 和 Miron Livny. BIRCH：一种用于超大型数据库的高效数据聚类方法。*ACM SIGMOD记录*，25(2):103–114，1996年6月。

[274] Zuowei Zhang, Yiru Zhang, Hongpeng Tian, Arnaud Martin, Zhunga Liu, 和 Weiping Ding. 证据聚类综述：定义、方法与应用。*信息融合*，115:102736，2025年3月。

[275] Y. Zhao 和 J. Song. GDILC：一种基于网格的密度等值线聚类算法。收录于*信息技术与信息网络国际会议，2001年。论文集。ICII 2001*，第3卷，第140–145页，中国北京，2001年11月。IEEE。

[276] S. Zhong 和 J. Ghosh. 一种基于模型的聚类统一框架。*机器学习研究杂志*，4:1001–1037，2003年。

## 索引

- 凝聚层次聚类，104
- 算术运算符，16
- 数组，33
- 赋值运算符，17
- 吸引子，192
- 带宽参数，192
- BIRCH，90
- 布尔型，8
- 箱线图，69
- 广播，40, 48
- 中心，77
- 质心，77, 87
- 质心算法，112
- 链式簇，81
- Chameleon，90
- 弦距离，85
- 曼哈顿距离，85
- 分类方法，175
- 簇，81
- 聚类分析，77
- 聚类有效性，98
- c-均值，139
- 紧凑簇，81
- 比较运算符，18
- 竞争学习，97
- 完全链接，87, 109
- conda环境，4
- 凝缩距离矩阵，106
- 连续分区，79
- 连续型，82
- 控制语句，21
- 写时复制，56
- CURE，90
- 数据聚类，77
- 数据框，50, 53
- 数据类型，8
- DBSCAN，96
- 装饰器，30
- 度矩阵，201
- 树状图，90
- 直径，125
- DIANA，90, 124
- 字典，13
- 离散型，82
- 相异性，84
- 距离函数，84
- 分裂层次聚类，104
- EM算法，175
- 封装，29
- Epanechnikov核，211
- ε-邻域方法，201
- E步，175
- 欧几里得距离，77
- 欧几里得距离，84
- FCM，139
- 特征提取，80
- 特征选择，80
- 整除运算符，16
- Frobenius范数，45
- FSC，164
- 模糊聚类，91
- 模糊聚类，80
- 模糊划分矩阵，139
- 模糊子空间聚类，164
- 模糊c-均值，139
- 高斯核，211
- 高斯混合模型，174
- GDBSCAN，96
- GDILC，95
- 遗传算法，157
- 遗传k-众数，157
- 几何层次，106
- 图，94
- 图层次，106
- GRIDCLUS，95
- 组平均，87, 110
- 硬聚类，80, 91
- 层次，80
- 层次聚类，104
- 层次聚类，87
- 直方图，69
- 恒等运算符，20
- 无限循环，23
- 继承，29
- 区间尺度，83
- 核密度估计，210
- 核函数，192
- k-均值，93, 130
- KMTD算法，183
- k-原型，148
- L^2范数，77
- lambda函数，25
- Lance-Williams公式，104, 105
- 拉普拉斯矩阵，202
- 列表，11
- 局部密度，192
- 对数似然，175, 184
- 逻辑运算符，19
- 马氏距离，85
- 曼哈顿距离，85
- 最大距离，85
- 中位数，87
- 中位数算法，113
- 成员运算符，20
- 度量，84
- 最小-最大归一化，154
- 闵可夫斯基距离，85
- 混合方法，175
- 众数，157
- 取模运算符，16
- 单型，90
- M步，176
- 多重赋值，7
- 多元t分布，183
- 嵌套函数，30
- 名义型，83
- 归一化图拉普拉斯，201
- NumPy，33
- 面向对象编程，29
- 运算符，15
- OptiGrid，95
- 有序尺度，83
- 抛物线核，211
- 划分型，80
- 划分聚类，91
- PDBSCAN，96
- 多态，29
- 多型，90
- PP算法，192
- 概率传播，192
- 原型，77
- 比率尺度，83
- 原始字符串，26
- ROCK，90
- 散点图，68
- 半度量，84
- 序列，50
- 集合，15
- 简单匹配距离，85
- 单链接，87, 108
- 谱聚类，95, 200
- 谱，200
- 平方欧几里得距离，85
- 堆叠条形图，145
- STING，95
- 随机矩阵，192
- 字符串，8
- 平方和准则，77
- 张量，35

## 索引

- t-混合模型, 183
- TMM, 183
- 元组, 12
- 超度量, 84
- 变量, 7
- 视图, 37, 56
- 视图对象, 14
- Ward, 87
- Ward算法, 114
- WaveCluster, 95
- 加权组平均, 87, 111