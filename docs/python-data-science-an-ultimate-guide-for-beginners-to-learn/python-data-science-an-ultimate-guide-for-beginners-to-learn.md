

# PYTHON 数据科学

面向初学者的终极指南：使用 Python 学习数据科学基础

克里斯托弗·威尔金森

版权所有 © 2019 Christopher Wilkinson - 保留所有权利。

本文档旨在就所涵盖的主题和问题提供准确可靠的信息。出版物的销售基于出版商无需提供会计、官方许可或其他合格服务的理念。如果需要法律或专业建议，应咨询该领域的专业人士。

- 摘自美国律师协会委员会和出版商与协会委员会共同接受和批准的原则声明。

以电子方式或印刷格式复制、复制或传输本文档的任何部分均属非法。严禁录制本出版物，未经出版商书面许可，不得存储本文档。保留所有权利。

本文提供的信息据称真实且一致，对于因使用或滥用本文所含任何政策、流程或指示而导致的任何疏忽或其他责任，均由读者独自承担。在任何情况下，出版商均不对因本文信息直接或间接造成的任何赔偿、损害或金钱损失承担任何法律责任或指责。

相应作者拥有出版商未持有的所有版权。

本文信息仅供参考，具有普遍性。信息的呈现不附带合同或任何形式的保证。

所使用的商标未经任何同意，商标的发布未经商标所有者许可或支持。本书中的所有商标和品牌仅用于说明目的，归所有者所有，与本文档无关。

## 目录

面向初学者的终极指南：使用 Python 学习数据科学基础

- 第 1 章：Python 数据科学基础
  - 1.1 什么是数据科学？
  - 1.2 Python 及其历史
  - 1.3 独特特性与哲学
  - 1.4 Python 应用
  - 1.5 为什么选择 Python 进行数据分析
  - 1.6 Python 版本列表
  - 1.7 如何安装 Python
- 第 2 章：Python 函数与文件处理
  - 2.1 Python 中的函数
  - 2.2 Python 的文件处理
- 第 3 章：Python 变量、运算符与数据类型
  - 3.1 Python 变量
  - 3.2 Python 运算符
  - 3.3 Python 数据类型
- 第 4 章：Python 正则表达式、语句与循环
  - 4.1 Python 正则表达式
  - 4.2 Python 语句
  - 4.3 Python 循环
- 第 5 章：Python 面向对象编程概念
  - 5.1 Python 面向对象编程概念
  - 5.2 Python 类与对象
  - 5.3 Python 构造函数
  - 5.4 Python 继承
  - 5.5 Python 栈与队列
- 第 6 章：Python 模块、异常与数组
  - 6.1 Python 模块
  - 6.2 Python 中的异常
  - 6.3 Python 数组
- 第 7 章：Python 数据科学库与通用库
  - 7.1 Python 数据科学库
  - 7.2 Python 通用库
- 第 8 章：Python 解释器、编译器、IDE 与文本编辑器
- 结论

## 引言

Python 是一种著名的高级面向对象编程语言，被全球许多软件设计师和数据科学家使用。Guido van Rossum 于 1991 年构建了它，Python 软件公司进一步开发了它。尽管存在许多面向对象编程语言，但构建这种语言的主要原因是强调代码一致性以及逻辑和数值处理（例如 NumPy、SymPy、Orange）。Python 的语法简单而简洁。它是一种开源且通用的语言，支持大型标准库。

Python 是一种广泛使用的编程语言，因其在数据科学领域的应用而闻名。全球各地的组织都在使用 Python 从其数据中收集信息并获得竞争优势。与其他 Python 教程不同，这本关于 Python 的综合书籍专门针对数据科学。它包含一系列强大的方法来存储和操作数据，以及有用的数据科学工具来指导您自己的分析。

在当今世界，每家企业都专注于数据安全、管理和效用。所有知名公司都在通过复杂的 Python 算法处理数据，以存储、操作和处理数据，从而获取有用信息并将其实质性地用于造福业务。您是否想过 Facebook 像素会根据您在电子商务网站上查看的相同产品，在您的个人资料页面上重新定位您？或者 Google 基于您之前访问过的地方的推荐？如今，Android 语音识别和 Apple Siri 能够准确理解您的语音信号并做出相应回应。在所有这些高科技产品中，都有由 Python 构建的机器语言算法和复杂代码。

本书《Python 数据科学》——面向初学者的终极指南：使用 Python 学习数据科学基础，我提供了一种学习这种高级语言的非凡方法，旨在为您提供使用 Python 进行大数据管理的完整方法。随着技术的快速发展，每个组织都需要一个高效的系统来处理数据以达到预期结果。这是一本详细的书籍，全面介绍了数据科学、Python 数据结构、标准库、数据科学框架以及 Python 中的预测模型。

## 第 1 章：Python 数据科学基础

### 1.1 什么是数据科学？

数据科学是各种工具、数据接口和算法与人工智能原则（算法）的集合，旨在从原始数据中发现隐藏的模式。这些数据存储在企业数据仓库中，并以创新的方式用于创造商业价值。

数据分析师和数据科学家是不同的。分析师试图处理数据历史并解释发生了什么。而数据科学家需要不同的先进人工智能算法（机器学习算法），通过分析来预测特定事件的发生。

### 1.2 Python 及其历史

Python 是一种解释型、高级、通用的编程语言。由 Guido van Rossum 开发并于 1991 年首次发布，Python 的设计哲学强调代码清晰度，并以其对关键空白的显著使用而闻名。其语言结构和面向对象的方法旨在帮助程序员为小型和大型项目编写清晰、逻辑性强的代码。

Python 最初是在 1980 年代末作为 ABC 语言的后继者开发的。2000 年发布的 Python 2.0 引入了列表推导式和垃圾收集系统等特性，能够收集引用循环。2008 年发布的 Python 3.0 是该语言的一次重大修改，许多 Python 2 代码无法在 Python 3 上未经修改地运行。语言设计者 Guido van Rossum 在 2018 年 7 月之前一直独自负责该项目，但现在与五人指导委员会的成员共同管理。

### 1.3 独特特性与哲学

Python 是一种通用的编程语言，支持面向对象编程（OOP）和其他实用的计算机程序语言。最初它并非为数据科学而设计，但随着该领域的发展，专业人士开始将其用于数据分析，它成为了数据科学的优先选择。许多不同的标准通过扩展得到支持，包括契约式设计和逻辑编程。同样，它包括动态名称解析（后期绑定），在系统运行时绑定方法和变量名称。它具有过滤、映射和归约功能、列表推导式、字典、集合和生成器表达式。标准库有两个模块实现从Haskell和Standard ML中获得的实用工具。

与大多数实用性集中于核心不同，Python被设计为高度可扩展。这种降低的衡量标准使其成为为现有应用程序添加可编程接口的流行方法。Van Rossum对具有庞大标准库和易于扩展解释器的核心语言的愿景源于他对ABC的不满，ABC采用了相反的方法。

Python追求更简单、更不复杂的语言结构和语法，同时允许工程师在编码方式上做出选择。与Perl的“做事不止一种方法”格言相反，Python奉行“应该有一种——最好只有一种——明确的方法来做这件事”的理念。来自Python软件基金会和Python书籍作者的Alex Martelli表示，“在Python文化中，将某事描述为‘聪明’并不被视为一种赞美”。

Python的工程师试图避免过早优化，并拒绝向CPython的非核心部分提交补丁，因为这些补丁会以牺牲清晰度为代价带来微小的速度提升。当速度很重要时，Python工程师可以将时间关键的功能转移到用其他语言编写的扩展模块中。例如，C，或使用PyPy，一个即时编译器。Cython也可用，它将Python脚本翻译成C，并直接调用Python解释器的C级API。

Python的开发在很大程度上得益于Python增强提案（PEP）流程。这包括收集社区对问题的意见并记录Python的设计决策。Python编码风格在PEP 8中有所涵盖。重要的PEP由Python社区和指导委员会进行评估和评论。

语言的开发与CPython参考实现的开发相对应。邮件列表Python-dev是语言开发的主要论坛。具体问题在Python.org维护的Roundup错误跟踪器中讨论。开发最初发生在运行Mercurial的自托管源代码仓库上，直到Python在2017年1月迁移到GitHub。

CPython的公开发布有三种类型，通过版本号的哪个部分增加来区分。

**向后不兼容版本**是代码需要中断并必须手动移植的情况。版本号的第一部分增加。这些发布很少发生——例如，版本3.0在2.0发布八年后才发布。

主要或“功能”发布每年进行一次，并包含新功能。版本号的第二部分增加。每个主要版本在发布后几年内都会得到错误修复的支持。

**错误修复发布**不引入新功能，每隔一段时间进行一次，当自上次发布以来上游修复了足够多的错误时就会进行。安全漏洞也在这些发布中修复。版本号的第三部分也是最后一部分增加。

许多**alpha和beta发布**候选版本也作为预览版发布，并在最终发布前进行测试。尽管每个发布都有一个粗略的时间表，但如果代码没有准备好，它们经常会被推迟。Python的开发团队通过在开发期间运行大型单元测试套件以及使用BuildBot持续集成系统来监控代码状态。Python工程师社区还贡献了超过86,000个编程模块。真正的Python学术会议是PyCon。还有专门的Python辅导项目，例如Pyladies。

### 1.4 Python应用

Python以其通用性而闻名，使其适用于软件开发的几乎所有领域。Python可以以多种方式用于开发；以下是Python可以应用的具体应用领域。

#### Web应用

我们可以使用Python来创建Web应用程序。它提供了处理Web协议的库，例如HTML和XML、JSON、电子邮件处理、请求、beautiful soup、Feedparser等。此外，还有框架。例如，Django、Pyramid、Flask等，用于构建和开发基于Web的应用程序。一些重要的开发包括PythonWikiEngines、PythonBlogSoftware等。

#### 桌面GUI应用

Python提供Tk-GUI库，用于在基于Python的应用程序中创建用户界面。另一个有用的工具包包括wxWidgets、Kivy，并且可在多个平台上使用。Kivy以构建多点触控应用程序而闻名。

#### 软件开发

Python对软件开发过程很有用。它作为辅助语言，可用于构建控制和管理、测试等。

#### 科学和数值计算

Python在科学和数值计算中很流行且广泛使用。一些有用的库和包包括SciPy、Pandas、IPython等。SciPy是一个用于工程、科学和数学包集合的库。

#### 商业应用

Python用于构建商业应用，如ERP和电子商务系统。Tryton是一个高级应用平台。

#### 基于控制台的应用

它可用于基于控制台的应用。例如：IPython。

#### 基于音频或视频的应用

Python擅长执行各种任务，可用于创建媒体应用。一些实际应用包括TimPlayer、cplay等。

#### 3D CAD应用

要创建CAD应用，Fandango是一个提供完整CAD功能的实际应用。

#### 企业应用

Python可用于创建可在企业或组织内部使用的应用。一些近期应用包括OpenERP、Tryton、Picalo等。

#### 10) 图像应用

使用Python，可以为图像开发多个应用。各种应用包括VPython、Gogh和imgSeek。

### 1.5 为什么选择Python进行数据分析

不同的编程语言可用于数据科学（例如SQL、Java、Matlab、SAS、R等），但Python是数据研究人员在众多编程语言中最青睐的。

Python具有一些独特的功能，包括：

- Python强大且简单，因此易于学习该语言。如果你是初学者，你不必担心它的语法。它的语法类似于英语写作；这就是为什么它是一种易于使用的编程语言。
- Python支持几乎所有平台，如Windows、Mac和Linux。
- 它具有多种数据结构，可以轻松简化复杂的计算。
- Python是一种开源编程语言，使数据研究人员能够获取预定义的库和代码来执行他们的任务。
- Python可以执行数据可视化、数据调查和数据操作。
- Python为算法和逻辑计算提供了不同的强大库。使用这种语言可以有效地执行不同的复杂逻辑计算和人工智能计算，语法相对简单。

### 1.6 Python版本列表

Python编程语言不断更新，添加新组件和支持。

以下是Python版本及其发布日期的列表：

| Python版本 | 发布日期 |
|---|---|
| Python 1.0 | 1994年1月 |
| Python 1.5 | 1997年12月31日 |
| Python 1.6 | 2000年9月5日 |
| Python 2.0 | 2000年10月16日 |
| Python 2.1 | 2001年4月17日 |
| Python 2.2 | 2001年12月21日 |
| Python 2.3 | 2003年7月29日 |
| Python 2.4 | 2004年11月30日 |
| Python 2.5 | 2006年9月19日 |
| Python 2.6 | 2008年10月1日 |
| Python 2.7 | 2010年7月3日 |

| Python 3.0 | 2008年12月3日 |
| Python 3.1 | 2009年6月27日 |
| Python 3.2 | 2011年2月20日 |
| Python 3.3 | 2012年9月29日 |
| Python 3.4 | 2014年3月16日 |
| Python 3.5 | 2015年9月13日 |
| Python 3.6 | 2016年12月23日 |
| Python 3.7 | 2018年6月27日 |

### 1.7 如何安装 Python

Python 在互联网上很容易获取，可以从多个网站下载。以下是安装 Python 的几个示例：

#### 在 Windows 上安装

打开链接 https://www.Python.org/downloads/ 以下载最新版本的 Python。使用此方法时，将打开一个包含不同 Python 版本的窗口，您可以安装 Python 3.6.7。

选择后，双击下载的可执行文件。将打开一个窗口。

选择“自定义安装”并继续。

现在，一个窗口将显示所有可选功能。所有需要安装的功能默认已勾选。

单击“下一步”继续。

弹出的窗口显示高级选项。勾选所有需要的选项，然后单击“下一步”。

然后我们就可以安装 Python-3.6.7 了。

现在，让我们在命令提示符下运行 Python。输入命令 `Python`；它可能会显示错误。这是因为路径尚未设置。

![](img/009a7452ba82dd1b7b67c7b587848023_12_0.png)

为了设置 Python 的路径，右键单击“此电脑”并选择“属性” → 选择“高级” → 选择“环境变量”。

将在用户变量部分添加新的 Path

将变量名写为 `PATH`，并将路径设置为 Python 的安装目录。

设置好路径后，我们现在可以在本地系统上运行 Python。重新启动 CMD，然后再次输入 `Python`。最终，Python 解释器将打开，我们可以在其中执行 Python 语句。

在命令行中安装软件包最简单的方法是使用 `apt-get` 应用程序的安装功能。您需要输入 `apt-get install`。如果软件包存在，`apt-get` 将会找到并安装它。不幸的是，您服务器上的 `apt-get` 版本不是最新的，因此第一步，请使用此命令进行更新：

```
sudo apt-get update
```

通过此命令，您可以更新版本并运行安装过程。

## 第2章：Python 函数和文件处理

Python 函数和文件处理是 Python 在数据科学中最重要的部分。不使用这些功能，任何数据科学家都无法取得成果。它们是易于理解的代码，可以在主 Python 代码中的任何地方调用。

### 2.1 Python 中的函数

Python 函数是非常有用的小代码块，可以调用以运行特定功能。它们在程序中用于执行特殊角色。基本上，它们是包含在 {} 中的独特语句。可以根据需要多次调用它们。

#### Python 函数的优势

以下是 Python 函数的一些主要优势：

-   它们避免了代码的重复。通过一条语句，就可以调用整个函数。这节省了大量时间。
-   它们的可重用性是一个非常吸引人的特性。它可以在程序中被多次调用。
-   通过这些函数，一个大型程序可以被划分为多个函数。这增强了可用性。

#### Python 的函数

Python 编程语言中有许多函数。可以从解释器包中调用它们，以便在任何程序中使用。没有这些函数，这种语言对软件社区就没有吸引力。如今，它们在世界各地被用于执行与数据科学和其他项目相关的主要编程任务。

#### Python 中的 abs() 函数

此函数主要用于数值。当您输入任何整数时，它会返回一个绝对值。它专门用于获取单个参数的绝对值。以下是一些绝对数的例子，以理解这个概念。

### 例如

```
##### 整数
Int= -25
Print(' abs value of -25 is', abs(int)
###### 浮点数
Float= -55
Print('abs value of -55', abs(float)
```

**结果/输出：**
abs value of -25 is: 25
abs value of -55 is: 55
这些结果定义了“函数如何工作”。

#### Python 中的 bin() 函数

此函数 `bin()` 返回整数的二进制结果。二进制输出在值的开头有前缀 `0b`。

### 例如

让我们通过函数的语法说明来评估此函数。

```
c=20
d= bin(a)
print(d)
Output:
0b2020
```

#### Python 中的 bool() 函数

此函数使用真值测试方法输出布尔值。它是 Python 中一个非常重要的内置函数。如果有任何值输入，结果为真，否则它打印假。

### 例如

让我们通过函数的语法说明来评估此函数。

```
X1=[5]
Print(x1, ‘is',bool(x1)
x1= No-value
Print(x1, ‘is’,bool(x1)
```

**结果/输出：**

[5] is True
No-value is False

这些结果定义了“函数如何工作”。

#### Python 中的 bytes() 函数

`bytes()` 函数对于获取字节对象非常有用。它属于 `byte-array` 命令。大多数情况下，Python 编程专家通过此命令生成对象来获得帮助。

### 例如

让我们通过函数的语法说明来评估此函数。

```
String= "Hi Python."
Array= bytes(String, ‘utf-8’)
Print(Array)
```

**结果：**

' Hi Python.'

这些结果定义了“函数如何工作”。

#### callable() 函数

此函数调查并显示当对象似乎可调用时为“true”，否则显示 False。此函数通过单个命令通知用户对象的可用性，从而节省时间。

### 例如

让我们通过函数的语法说明来评估此函数。

```
C= 12
Print(callable(C))
```

**结果/输出：**

False

这些结果定义了“函数如何工作”。

#### Python 中的 compile() 函数

`compile()` 使用 Python 的编译器处理源代码，最终生成一个代码对象。之后，我们在同一程序中使用 `exec()` 函数执行此代码。

### 例如

让我们通过函数的语法说明来评估此函数。

```
Code_str= c=10\n d=15\n print("sum=",c+d)'
Code=compile(code_str, "sum.py",'exec')
Print(type(code))
Exec(code)
Exec(c)
```

**输出：**

sum = 25

这些结果定义了“函数如何工作”。

#### Python 中的 exec() 函数

`exec()` 函数在 Python 的内置函数中具有额外的重要性。它运行 Python 程序并产生结果。没有这个函数，Python 程序就无法执行。

### 例如

让我们通过函数的语法说明来评估此函数。

```
b = 12
exec('print(b==12)')
exec('print(b+4)')
```

**结果：**

True
16
这些结果定义了“函数如何工作”。

#### Python 中的 sum() 函数

当我们使用数值数据进行算术运算时，`Sum()` 函数变得不可或缺。我们使用此函数对列表中可用的值进行求和。

### 例如

让我们通过函数的语法说明来评估此函数。

```
x = sum([2, 5,4 ])
print(x)
x= sum([4, 2, 4], 10)
print(x)
```

**输出：**

11
20
这些结果定义了“函数如何工作”。

#### Python 中的 any() 函数

Python 的 `any()` 函数以布尔值给出结果或输出，该值可能为真或假。当列表中有任何值为“true”时，它打印 true。但如果没有任何值为 true，则返回 false。对于从事大数据项目的数据科学家来说，它也是一个非常有用的函数。

### 例如

让我们通过函数的语法说明来评估此函数。

```
5=[4, False,9]
Print(any(5))
5=[]
Print(any(5))
```

**结果：**

True
False
这些结果定义了“函数如何工作”。

#### Python 中的 ascii() 函数

`ascii()` 函数在 Python 数据科学编程中扮演着重要角色。此函数的输出值始终是“字符串”。它不打印其他 ASCII 字符。

### 例如

让我们通过函数的语法说明来评估此函数。
nT= ‘Have a good day’
print(ascii(nT))
oT= ‘Have a good day’
print(ascii(oT))
print(‘Have\xf6n a good day’)

**输出：**

‘Have a good day’
'Have\xf6n a good day'
‘Have a good day’
这些结果定义了“函数如何工作”。

#### Python 中的 bytearray() 函数

`bytearray` 函数在 Python 编程中起着不可或缺的作用。要创建一个对象，此命令可以帮助用户或软件专业人员节省时间。

### 例如

让我们通过函数的语法说明来评估此函数。
String1= "Python Data Science"

### Python 中的 eval() 函数

eval() 函数在 Python 编程中具有额外的作用。此函数在运行的程序中执行自身，帮助代码管理者快速完成工作。

### 例如

让我们从函数的语法详解中评估此函数。

```python
Y = 6
print(eval('Y+1'))
```

**输出：**

```
7
```

这些结果定义了“函数如何”工作。

### Python 的 format() 函数

Python 的这个 format() 函数使每位程序员的编码工作变得更加轻松。通过对值和其他给定数据进行格式化，它节省了编码大师的时间。

### 例如

让我们从函数的语法详解中评估此函数。

```python
##### d, f 和 b 是一种类型
##### 整数
print(format(515, "d"))
##### 浮点数参数
print(format(515.7898, "f"))
##### 二进制格式
print(format(15, "b"))
```

**结果/输出：**

```
515
515.789800
1111
```

这些结果定义了“函数如何”工作。

### Python 的 frozenset() 函数

frozenset() 函数提供一个可变的冻结集合对象。这是 Python 中一个非常有用的函数。

### 例如

让我们从函数的语法详解中评估此函数。

```python
letter = ('j', 'k', 'l', 'm', 'p')
frozSet = frozenset(letter)
print('Frozen set:', frozSet)
print('set with no value:', frozenset())
```

**结果：**

```
Frozen set: frozenset({'k', 'p', 'j', 'm', 'l'})
set with no value: frozenset()
```

这些结果定义了“函数如何”工作。

### Python 的 getattr() 函数

此函数在 Python 语言中扮演着非常重要的角色。通过此命令，用户能够获取对象的属性。软件程序员使用此函数为对象分配名称。

### 例如

让我们从函数的语法详解中评估此函数。

```python
class Details:
    age = 21
    name = "john"

detail = Details()
print('age:', getattr(detail, "age"))
print('age:', detail.age)
```

**结果/输出：**

```
age: 21
age: 21
```

这些结果定义了“函数如何”工作。

### Python 的 globals() 函数

此函数使用户能够获取包含所有变量和方法信息的全局符号表（数据结构）。它是任何 Python 程序中使所有符号准备就绪的必备函数。让我们通过这个例子来理解此函数：

### 例如

让我们从函数的语法详解中评估此函数。

```python
Id = 25
globals()['Id'] = 25
print(' My id :', Id)
```

**结果：**

```
My id : 25
```

这些结果定义了“函数如何”工作。

### Python 的 hasattr() 函数

此函数基于布尔返回值：true 和 false。

### 例如

让我们从函数的语法详解中评估此函数。

```python
l = [0, False, 5]
print(any(l))
l = []
print(any(l))
```

**结果：**

```
True
False
```

这些结果定义了“函数如何”工作。

### Python 的 iter() 函数

此函数通常使用，因为它处理对象列表中的值。它逐个打印列表中的值。

### 例如

让我们从函数的语法详解中评估此函数。

```python
##### 数字列表
list = [6, 7, 8, 9]

listIter = iter(list)
##### 打印 '6'
print(next(listIter))

##### 打印 '7'
print(next(listIter))

##### 打印 '8'
print(next(listIter))
##### 打印 '9'
print(next(listIter))
```

**结果/输出：**

```
6
7
8
9
```

这些结果定义了“函数如何”工作。

### Python 的 len() 函数

这是一个简单但极其重要的 Python 编程函数。用户或程序员使用此函数来测量项目的长度。

### 例如

让我们从函数的语法详解中评估此函数。

```python
stringX = 'Data'
print(len(stringX))
```

**结果：**

```
4
```

这些结果定义了“函数如何”工作。

### Python 的 list() 函数

此函数是最常用的函数之一，它根据给定指令生成一个完整的列表。

### 例如

让我们从函数的语法详解中评估此函数。

```python
print(list())  # 用于空列表

#### 字符串
String = 'abcde'
print(list(String))

#### 元组
Tuple = (1, 2, 3, 4, 5)
print(list(Tuple))

#### 列表
List = [1, 2, 3, 4, 5]
print(list(List))
```

### Python 的 locals() 函数

它根据输入提供布尔结果（True 或 False）。它接受两个输入，并根据定义的程序返回 true 或 false。

### 例如

让我们从函数的语法详解中评估此函数。

```python
def localsJunior():
    return locals()

def localsSenior():
    Senior = True
    return locals()

print('localsNoAuthority:', localsJunior())
print('localsHighAuthority:', localsSenior())
```

**结果：**

```
localsNoAuthority: {}
localsHighAuthority: {'Senior': True}
```

这些结果定义了“函数如何”工作。

### Python 的 map() 函数

此函数非常重要，因为它提供在此函数下处理过的项目列表。

### 例如

让我们从函数的语法详解中评估此函数。

```python
def calculateAddition(n):
    return n + n

numbers = (1, 2, 3, 4)
result = map(calculateAddition, numbers)
print(result)

##### 将 map 对象转换为集合
numbersAddition = set(result)
print(numbersAddition)
```

**结果/输出：**

```
<map object at 0x7fb04a6bec18>
{2, 4, 6, 8}
```

这些结果定义了“函数如何”工作。

### Python 中的 delattr() 函数

此函数比加法函数更重要。在每一步，开发者或用户都需要从类中删除属性，并在调用相同属性时显示错误。

### 例如

让我们从函数的语法详解中评估此函数。

```python
class Employee:
    ID = 21
    Name = "John"
    Email = "john@xyz"

    def getinfo(self):
        print(self.ID, self.Name, self.Email)

e = Employee()
e.getinfo()
delattr(Employee, 'Job Description')
e.getinfo()
```

**结果/输出：**

```
21 John john@xyz
21 John john@xyz
```

这些结果定义了“函数如何”工作。

### Python 中的 divmod() 函数

此函数对给定值执行数值运算。此函数使用的参数是数值。在所有数值运算中，此函数经常使用且备受青睐。

### 例如

让我们从函数的语法详解中评估此函数。

```python
X = divmod(30, 5)
print(X)
```

**结果/输出：**

```
(6, 0)
```

这些结果定义了“函数如何”工作。

### Python 的 enumerate() 函数

此函数基于索引号序列。通过使用元素的序列和索引，它生成一个包含数值的对象。

### 例如

让我们从函数的语法详解中评估此函数。

```python
Y = enumerate([4, 5, 6])
print(Y)
print(list(Y))
```

**结果/输出：**

```
<enumerate object at 0x...>
[(0, 4), (1, 5), (2, 6)]
```

这些结果定义了“函数如何”工作。

### Python 的 dict() 函数

它返回一个字典。此函数生成三种类型的字典：
- 空字典：当没有传递参数时。
- 相同键值对字典：当给出潜在参数时。
- 关键字和值添加的字典：当存在关键字参数时。

### 例如

让我们从函数的语法详解中评估此函数。

```python
X = dict()
Y = dict(c=4, d=5)
print(X)
print(Y)
```

**结果/输出：**

```
{}  # 空字典
{'c': 4, 'd': 5}  # 带有值的字典
```

这些结果定义了“函数如何”工作。

### Python 的 filter() 函数

它用于通过提供两个参数来过滤值：函数和可迭代对象。在（无）函数的情况下，它只返回 TRUE。

### 例如

让我们从函数的语法详解中评估此函数。

```python
def filterdata(y):
    if y > 4:
        return y

Result = filter(filterdata, (1, 2, 7))
print(list(Result))
```

#### 结果/输出：

[7]
这些结果定义了“函数如何工作”。

### Python 的 hash() 函数

它通过哈希算法生成数值。这些值可以是用于比较字典键的整数。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
X = hash(35)
Y = hash(35.6)
print(X)
print(Y)
```

##### 输出：

```
35
756783388388221
```

这些结果定义了“函数如何工作”。

### Python 的 help() 函数

它调用帮助来协助对象传递的过程。通过一个额外的参数，这个函数与你共享帮助数据。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
Information = help()
print(Information)
```

##### 输出：

帮助中心！
这些结果定义了“函数如何工作”。

### Python 的 min() 函数

这个函数通过接受两个参数作为输入：元素列表和键，来帮助获取最小或基本的元素。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
X = min(2100,221,225)
Y = min(1000.25,2025.35,5625.36,10052.50)
print(X)
print(Y)
```

##### 输出：

```
221
1000.25
```

这些结果定义了“函数如何工作”。

### Python 的 set() 函数

它通过使用可迭代对象生成一个对象。Python 编程的这个函数被认为是程序的基础。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
b = set('25')
c= set('Python')
print(b)
print(c)
```

##### 输出：

```
{'2', '5'}
{'y', 'o', 't', 'h', 'p', 'n'}
```

这些结果定义了“函数如何工作”。

### Python 的 hex() 函数

它将整数参数转换为十六进制字符串值。这个函数使所有程序员、软件工程师和专业 IT 专家的转换变得容易。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
a = hex(4)
b= hex(140)
print(a)
print(b)
```

#### 结果/输出：

```
0x2
0x70
```

这些结果定义了“函数如何工作”。

### Python 的 id() 函数

这个函数通过使用一个参数生成一个标识（整数）。让我们通过一个例子来理解这个概念。

##### 示例：

让我们从函数的语法详细说明来评估这个函数。

```
X = id("Python")
Y = id(1500)
Z= id([95,236,92,3225])
print(X)
print(Y)
print(Z )
```

#### 结果/输出：

```
59696771728
66864236539
19945047867
```

这些结果定义了“函数如何工作”。

### Python 的 setattr() 函数

它有助于设置对象的属性。它接受不同的值，在应用函数后，它不返回任何内容。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
RN = 0  #RN- 学号
Name = ""
def_init_(my, RN, Name):
    my.RN = RN
    self.Name = Name
X= Student(121,"John")
print(X.RN)
print(X.Name)
#print(X.email) 产生错误
setattr(X, 'email','John@abc.com') # 添加新属性
print(X.email)
```

##### 输出：

121
John
john@abc.com

这些结果定义了“函数如何工作”。

### Python 的 slice() 函数

这个函数从一组元素中给出切片。最初它接受一个参数，但第二个函数需要三个参数才能继续。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
X = slice(7)
Y = slice(0,7,3)
print(X)
print(Y)
```

### Python 的 sorted() 函数

它用于按升序对元素进行排序。为了继续，这个函数通常使用四个值。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
X = "javapoint"
Y = sorted(X) # 对字符串排序
print(Y)
```

### Python 的 next() 函数

这个函数使你能够从给定的组中获取下一个元素。通过两个参数，这个函数产生一个元素。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
X = iter([128, 16, 42])
Y= next(X)
print(Y)
Y = next(X)
print(Y)
Y= next(X)
print(Y)
```

```
#X 是数字
#Y 是项
```

#### 结果/输出：

128
16
42

这些结果定义了“函数如何工作”。

### Python 的 input() 函数

这个函数用于从程序员、软件开发人员或用户那里获取指令。获取信息后，它将值转换为程序所需的数据格式。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
Value = input("请输入值： ")
print("你输入了：",Value)
```

#### 结果/输出：

请输入值：22
你输入了： 22

这些结果定义了“函数如何工作”。

### Python 的 int() 函数

这个函数旨在获取整数；通常用户使用它将字符串和其他数据结构转换为指定的整数值。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
a = int(15) # 整数
b = int(15.52) # 浮点数
c = int('15') # 字符串
print("整数值：",a, b, c)
```

#### 结果/输出：

整数值： 15 15 15

这些结果定义了“函数如何工作”。

### Python 的 pow() 函数

它计算数字的幂，以定义项目或程序所需的某些特定结果。它确实是执行许多代数解的重要函数。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
##### 正 a，正 b (a**b)
print(pow(2, 3))
```

```
##### 负 a，正 b
print(pow(-2, 3))
```

```
##### 正 a，负 b (x**-y)
print(pow(2, -3))
```

```
##### 负 a，负 b
print(pow(-2, -3))
```

#### 结果/输出：

8

8

这些结果定义了“函数如何工作”。

### Python 的 print() 函数

它在屏幕上打印对象。

### 例如

让我们从函数的语法详细说明来评估这个函数。

```
Print("Python 数据科学")
a = 7
print("a =", a)
b = a
print('a =', a, '= b')
```

#### 结果/输出：

```
Python 数据科学
a = 7
a = 7 = b
```

这些结果定义了“函数如何工作”。

### Python 的 range() 函数

它提供序列：通常从 0 开始，每次增加 1，并在特定数字处停止。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
print(list(range(9,12)))
range(start, stop)
```

#### 结果/输出：

```
[10,11]
```

这些结果定义了“函数如何工作”。

### Python 的 reversed() 函数

它返回给定序列的反向序列。

#### 例如：

```
String = 'Python'
print(list(reversed(String)))

Tuple = ('J', 'a', 'v', 'a')
print(list(reversed(Tuple)))

Range = range(10, 12)
print(list(reversed(Range)))

List = [1, 2, 7, 5]
print(list(reversed(List)))
```

#### 结果/输出：
['n', 'o', 'h', 't', 'y', 'P']
这些结果定义了“函数如何工作”。

### Python 的 round() 函数

当数字列表中有小数时，这个函数最常用。让我们看这个例子来理解这个函数。

#### 例如：
让我们从函数的语法详细说明来评估这个函数。

```
print(round(8))
print(round(10.4))
print(round(6.6))
```

#### 结果/输出：
8
10
7
这些结果定义了“函数如何工作”。

### Python 的 str() 函数

它将任何值转换为字符串。这个转换函数帮助用户快速完成任务。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
str('6')
```

#### 结果/输出：

```
'6'
```

这些结果定义了“函数如何工作”。

### Python 的 tuple() 函数

它通过这个函数生成一个对象。这个函数允许用户通过编写简单的语法来获取他们需要的对象。

#### 例如：

让我们从函数的语法详细说明来评估这个函数。

```
a = tuple()
print('a=', a)
b = tuple([2, 8, 10])
print('b=', b)
a = tuple('Python')
print('a=',a)
a = tuple({4: 'four', 5: 'five'})
print('a=',a)
```

#### 结果/输出：

```
a= ()
b= (2, 8, 10)
a= ('P', 'y', 't', 'h','o','n')
a= (4, 5)
```

这些结果定义了“函数如何工作”。

### Python 的 type() 函数

此函数通常用于理解类型。当有三个参数时，type 函数会返回一个对象。

#### 例如：

让我们从这个函数的语法阐述来评估这个函数。

```
X = [4, 5]  #LIST
print(type(X))
Y = {4: 'four', 5: 'five'} #Dictionary
print(type(Y))

class Python:
    a = 0

InstanceOfPython = Python()
print(type(InstanceOfPython))
```

#### 结果/输出：

```
<class 'X'>
<class 'Y'>
<class '__main__.Python'>
```

这些结果定义了“函数如何工作”。

### Python 的 vars() 函数

它返回属于字典的属性。它是 Python 的一个重要函数。

#### 例如：

让我们从这个函数的语法阐述来评估这个函数。

```
class Python:
    def _init_(my, a = 7, b = 9):
        my.a = a
        my.b = b

InstanceOfPython = Python()
print(vars(InstanceOfPython))
```

**结果/输出：**
{'b': 9, 'a': 7}
*这些结果定义了“函数如何工作”。*

### Python 的 zip() 函数

它返回一个对象，该对象具有与多个容器相同的索引。通过此函数，可以以 zip 形式产生结果。

**例如：**
*让我们从这个函数的语法阐述来评估这个函数。*

```
numericalList = [4,5, 6]
stringList = ['four', 'five', 'six']
X = zip()
XList = list(X)
print(XList)

X= zip(numberList, stringList)

XSet = set(result)
print(XSet)
```

### 2.2 Python 的文件处理

Python 也支持文件，并允许客户端处理文档的读写，以及多种处理可用文件文档的方法。文件管理的概念已经扩展到不同的语言。这种编程语言具有多种独特的特性和功能来处理文件。它基于文件管理的结构组织与其他高级编程语言区分开来。这是一个易于学习和实现的 Python 编码模块。我们应该从读写文件开始。

语法结构是：open(filename, mode)。以下是一些打开文件的命令列表。

### 使用函数 open() 打开文件

我们使用 open() 函数进行读写。如上所述，它返回一个文件格式的对象。我们使用 open() 函数，连同两个接受文件管理的参数。

#### 文件打开的语法

Object File= open(<name>, <mode>, <buffering>)

#### 关闭文件：Python 的 close() 函数

程序完成后，用户必须使用 Python 脚本：close() 来关闭文件。它保护文件免受外部威胁和功能篡改。

##### 语法：file.close()

##### 示例：

```
Fileabc=open("file.txt","r")
if fileabc:
    print("opened successfully")
    fileabc.close()
```

## 第三章：Python 的变量、运算符和数据类型

Python 中有一些非常重要的概念，被认为是这种高级编程语言的基本构建块。我们使用它们来编程我们的项目，并通过它们的功能获得所需的结果。数据类型是基本概念，没有掌握这些基本概念，就无法理解 Python 编程。我们将讨论 Python 编程语言的重要变量、运算符和数据类型。

### 3.1 Python 的变量

变量，一个名称标识符，是用来表示内存区域的术语。在 Python 中，我们不需要决定变量的类型，因为 Python 推断语言，并且足够智能以理解变量类型。

但是，我们需要一个字母或下划线。变量名使用小写字母。Mallet 和 sledge 是两个特殊的元素。

#### 标识符的命名

变量是标识符的位置。标识符用于识别程序中使用的字面量。命名标识符的标准如下。

- 变量的首字符必须是字母或下划线（_）。
- 除首字符外的所有字符可以是按小写（a-z）、大写（A-Z）、下划线或数字（0-9）排列的字母。
- 标识符名称不得包含任何空格或特殊字符（例如：! @, #, %, ^, and, *）。
- 标识符名称不得与 Python 语法中描述的任何关键字相同。
- 它们区分大小写。例如，my name 和 My name 不被视为相同。
- 有效标识符的示例：a123, _n, n_9 等。
- 无效标识符的示例：1a, n%4, n 9 等。

#### 多重赋值

Python 允许在单个语句中为多个变量赋值，这被称为多重赋值。它可以通过两种不同的方式应用：要么将单个值赋给多个变量，要么将多个值赋给多个变量。

**示例：**

```
a=b=c=60
print
print z
```

**输出：**

```
>>>
60
60
60
>>>
```

**示例：**

```
x,y,z=21,25,45
print x
print y
print z
```

**输出：**

```
>>>
21
25
45
>>>
```

### 3.2 Python 中的运算符

运算符被描述为一个函数的符号表示，该函数在两个操作数之间执行特定操作以获得特定结果。运算符被视为程序的支柱，其中逻辑在单个编程语言中构建。Python 提供的运算符种类描述如下。以下是一些用于执行特殊操作的常用运算符：

- 算术运算符
- 比较运算符
- 赋值运算符
- 逻辑运算符
- 位运算符
- 成员运算符
- 身份运算符

#### 算术运算符

这些运算符用于特定的算术运算以获得结果。取两个操作数，并通过运算符执行操作，产生一些期望的值。

以下是在 Python 中使用的一些非常重要的算术运算符。

##### 详细描述

##### 加法 +

它用于在两个操作数之间执行加法或求和函数。例如，如果 x = 25, y = 15 => x+y = 40

##### 减法 -

它从第一个操作数中减去第二个操作数。例如，如果 x = 40, y = 10 => x - y = 30

##### 除法 /

它将第一个操作数除以第二个操作数，并给出商。例如，如果 x = 20, y = 2 => x/y = 10

##### 乘法 *

它执行乘法运算。例如，如果 x = 30, y = 10 => x * y = 300

##### 取余 %

它执行除法运算并获得余数。例如，如果 x=30, y=10, x/y=0

#### Python 中的比较运算符

它们用于比较两个操作数，并分别返回布尔值（TRUE 或 FALSE）。

##### Python 比较运算符的描述

| 运算符 | 描述 |
| :--- | :--- |
| == | True：当值相等时 |
| != | True：当值不相等时。 |
| <= | True：当第一个操作数小于或等于第二个操作数时。 |
| >= | True：当第一个操作数大于或等于第二个操作数时。 |
| <> | True：当值不相等时。 |
| > | True：当第一个操作数大于第二个操作数时。 |
| < | True：当第一个操作数小于第二个操作数时。 |

#### Python 中的赋值运算符

在 Python 中，赋值运算符用于将右侧表达式的值赋给左侧操作数。

##### Python 赋值运算符的描述

| 运算符 | 描述 |
| :--- | :--- |
| = | 通常将右侧表达式的值赋给左侧操作数。 |
| += | 它通过右侧操作数的值增加左侧操作数的值，并将更改后的值重新赋给左侧操作数。例如，如果 a = 10, b = 20 => a+ = b 将等同于 a = a+ b，因此，a = 30。 |
| -= | 它通过右侧操作数的值减少左侧操作数的值，并将更改后的值重新赋给左侧操作数。例如，如果 a = 20, b = 10 => a-= b 将等同于 a = a-b，因此，a = 10。 |
| *= | 它通过右侧操作数的值增加左侧操作数的值，并将更改后的值重新赋给左侧操作数。例如，如果 a = 10, b = 20 => a* = b 将等同于 a = a* b，因此，a = 200。 |
| %= | 将左侧操作数的值除以右侧操作数的值，并将更新后的值赋给左侧操作数。例如，如果 a = 20, b = 10 => a % = b 将等同于 a = a % b，因此，a = 0。 |

#### Python 中的逻辑运算符

它们用于评估表达式以做出决定。它们对于以易于理解的方式编写任何逻辑非常有帮助。以下是逻辑运算符列表及其简要描述，以帮助更好地理解 Python 中的这些运算符。

| 逻辑运算符 | 描述 |
| :--- | :--- |
| and | 真条件：如果表达式 "a" 为真，并且另一个表达式 "b" 也为真，那么结果将为真。 |或

真值条件：如果表达式"a"为真，而另一个表达式"b"为假，则结果为真。

例如，a → 真，b → 假 => a or b → 真。

### 3.3 Python 数据类型

变量可以容纳各种数据类型的值。Python 是一种动态类型语言，因此在声明变量时无需指定其类型。解释器会将值与其类型绑定。

Python 允许我们检查程序中使用的变量类型。Python 提供了 `type()` 函数，该函数返回传入变量的类型。

请参考以下示例来定义不同数据类型的值并检查其类型。

示例：

```
a=15
b="Hi Python"
c = 15.5
print(type(a));
print(type(b));
print(type(c));
```

输出：

```
<type 'int'>
<type 'str'>
<type 'float'>
```

#### 标准数据类型

变量可以容纳各种类型的值。例如，一个人的姓名必须存储为字符串，而其 ID 必须存储为整数。

Python 提供了多种标准数据类型，每种类型都定义了相应的操作方法。Python 中定义的数据类型如下。

- 数字
- 字符串
- 列表
- 元组
- 字典

现在我们将通过示例来解释每种数据类型。

#### 数字

数字用于存储数值。当给变量赋值一个数字时，Python 会创建数字对象。例如：
1. a = 3 , b = 5 #a 和 b 是数字对象

Python 支持四种不同的数字数据类型。
- int（有符号整数，如 12、22、39 等）
- long（长整数，用于表示相对较大范围的值，如 908800L、-0x19292L 等）
- float（浮点数，用于存储浮点数，如 1.7、9.1902、151.2 等）
- complex（复数，如 12.14j、2.0 + 12.3j 等）

Python 允许在长整数中使用小写字母 L。但为了清晰起见，我们必须确保始终使用大写字母 L。
复数由一个有序对组成，即 a + ib，其中 a 和 b 分别表示实部和虚部。

#### 字符串

字符串可以描述为用引号括起来的字符序列。此外，可以使用单引号、双引号或三引号来定义字符串。
字符串处理是一项简单明了的任务，因为 Python 提供了许多内置函数和运算符。
对于字符串处理，运算符 `+` 用于连接两个字符串，例如操作 `"hello"+" Mr. David"` 返回 `"hello Mr. David"`。
运算符 `*` 被称为重复运算符，例如操作 `"Python" *2` 返回 `"Python Python "`。
Python 中的字符串处理在以下示例中进行了说明。

**示例：**

```
string1 = 'hello Mr. David'
string2 = ' how are you'
print (string1[0:2]) #使用切片运算符打印前两个字符
print (string1[4]) #打印字符串的第4个字符
print (string1*2) #打印字符串两次
print (string1 + string2) #打印 string1 和 string2 的连接结果
```

输出：
*he*
*o*
*hello Mr. David hello Mr. David*
*hello Mr. David how are you*

##### 字符串运算符

- **+**
“加法”运算符用于在程序中连接字符串。
- **\***
“乘法”运算符用于生成同一字符串的多个副本以执行操作。
- **[]**
切片运算符用于获取指定字符串的子字符串。
- **[:]**
此范围切片运算符用于获取字符。
- **in**
此成员运算符用于检查特定子字符串是否存在于主字符串中，并返回相应值。
- **%**
用于执行字符串格式化。

#### 列表

列表类似于 C 语言中的数组。但列表可以包含各种类型的数据。列表中存储的项目用逗号 (,) 分隔，并用方括号 [] 括起来。

可以使用切片 `[:]` 运算符访问列表。连接运算符 (`+`) 和重复运算符 (`*`) 对列表的操作方式与对字符串的操作方式类似。

**示例：**

```
l = [1.5, "Hi", "Python", 2]
print (l[3:]);
print (l[0:2]);
print (l);
print (l + l);
print (l * 3);
```

**输出：**

```
[2]
[1.5, 'Hi']
[1.5, 'Hi', 'Python', 2]
[1.5, 'Hi', 'Python', 2, 1.5, 'Hi', 'Python', 2]
[1.5, 'Hi', 'Python', 2, 1.5, 'Hi', 'Python', 2, 1.5, 'Hi', 'Python', 2]
```

##### Python 列表内置函数说明

| 内置函数 | 描述 |
| :--- | :--- |
| **len(list):** | 列表的长度。 |
| **max(list):** | 列表中的最大元素。 |
| **min(list):** | 列表中的最小元素。 |
| **cmp(list1, list2):** | 比较两个列表的元素。 |
| **list(seq):** | 将序列转换为列表。 |

#### 元组

它在很多方面与列表类似。与列表一样，元组也包含各种数据类型项目的集合。元组的项目用逗号 (,) 分隔，并用圆括号 () 括起来。
元组不能修改其项目的大小和值。

**示例：**

```
t = ("Hi", "Python world", 4)
print (t[1:]);
print (t[0:1]);
print (t);
print (t + t);
print (t * 3);
print (type(t))
t[2] = "hi";
```

**输出：**

```
('Python world', 4)
('Hi',)
('Hi', 'Python world', 4)
('Hi', 'Python world', 4, 'Hi', 'Python world', 4)
('Hi', 'Python world', 4, 'Hi', 'Python world', 4, 'Hi', 'Python world', 4)
<type 'tuple'>
Traceback (most recent call last):
  File "main.py", line 8, in <module>
    t[2] = "Hello";
TypeError: 'tuple' object does not support assignment
```

## 第四章：Python 正则表达式、语句、循环

Python 正则表达式、语句和循环构成了 Python 编程的全部。所有这些函数、方法、语句和循环在构建用于 Python 数据分析的有效程序方面都起着至关重要的作用。在 Python 库中添加这些操作运行器背后有许多原因。让我们讨论一下这些程序的重要性和功能。

### 4.1 Python 正则表达式

正则表达式（regex）用于分析字符串中的模式。有许多正则表达式功能可以导入使用。要导入这些函数，我们可以使用命令：`import re`。

**以下是正则表达式函数列表**

- **Split：** 用于分割字符串。
- **Sub：** 用于替换匹配项。
- **Match：** 评估正则表达式模式并返回 True 或 False。
- **Findall：** 用于检索字符串中的所有匹配项。
- **Search：** 用于在字符串中查找匹配项。

### 4.2 Python 语句

赋值语句是（标记 '='，等号）。这与传统的基础编程语言中的工作方式不同，这种基本机制（包括 Python 变量形式的概念）阐明了该语言的许多其他特性。因此，例如在 C 语言中，`x = 2` 表示“被赋值的变量名 x 获得数值 2 的副本”。（右侧的）值被复制到一个指定的存储区域，该区域的符号地址是（左侧的）变量名。分配给变量的内存足够大（可能很大）以容纳声明的类型。在最简单的 Python 赋值情况下，使用相同的例子，`x = 2` 表示“（通用）名称 x 获得一个对单独的、动态分配的数值（int）类型为 2 的对象的引用。”

- （if）语句，有条件地执行一段代码块，以及 else 和 elif（else-if 的缩写）。
- （for）语句遍历一个可迭代对象，将每个元素捕获到一个局部变量中，供关联的代码块使用。
- while 语句只要其条件为真，就执行一段代码块。
- try 语句允许在其关联的代码块中引发的异常被捕获并由 except 子句处理。同样，它确保 finally 代码块中的清理代码无论代码块如何退出都会运行。
- raise 语句用于引发指定的异常或重新引发异常。
- class 语句执行一段代码块，并将其局部命名空间附加到一个类中，用于面向对象编程。
- def 语句定义一个函数或方法。
- pass 语句用作空操作（NOP）。在语法上需要它来创建一个空的代码块。
- assert 语句在调试期间用于检查应适用的条件。
- yield 语句从生成器函数返回一个值。从 Python 2.5 开始，yield 也是一个运算符。此形式用于实现协程。
- import 语句用于导入模块，其函数或变量可在当前程序中使用。使用 import 有三种方式：`import <module name> [as <alias>]`。
- print 语句在 Python 中已更改为 `print()` 函数。

一些最常用语句的说明如下。

#### Python If-else 语句

决策制定是几乎所有编程语言的基本部分。顾名思义，决策制定允许为特定决策执行指定的代码块。然而，决策是在验证特定条件后做出的。条件检查是决策制定的支柱。它在 Python 中通过以下语句执行。

语句描述

#### If 语句

#### If 语句

If 语句用于测试特定条件。例如，如果此条件（代码）有效，则函数继续执行。

#### If-else 语句

if-else 语句与 if 语句相同，不同之处在于它还提供洞察并检查代码的有效性；无论其是否为假。这就是为什么如果 if 语句中给出的条件为假，则 else 语句将被执行。

#### 嵌套 if 语句

嵌套 if 语句使我们能够在外部 if 语句内部使用 if-else 语句。

#### Python 中的缩进

为了编程的简单性和实现直接性，Python 不允许使用括号来表示代码块级别。在 Python 中，缩进用于声明一个代码块。如果两个语句处于相同的缩进级别，那么它们就是同一代码块的一部分。

通常，使用四个空格来缩进语句，这是 Python 中常见的缩进度量。

缩进是 Python 语言中使用最多的部分，因为它声明了代码块。一个代码块的所有语句都应处于相同的缩进级别。我们将学习在 Python 的决策制定和其他内容中，真正的缩进是如何发生的。

#### if 语句

（if）语句用于测试特定条件，如果条件有效，则执行称为 if 块的代码。条件（if）语句可以是任何有效的逻辑表达式，该表达式可以被评估为真或假。

语法如下：

```
if expression:
    statement
```

##### 示例：

```
num = int(input("enter the number?"))
if num%2 == 0:
    print("Number is even")
```

输出：

```
enter the number?10
Number is even
```

##### 示例 2：

```
a = int(input("Enter a? "));
b = int(input("Enter b? "));
c = int(input("Enter c? "));
if a>b and a>c:
    print("a is largest");
if b>a and b>c:
    print("b is largest");
if c>a and c>b:
    print("c is largest");
```

输出：

```
Enter a? 100
Enter b? 120
Enter c? 130
c is largest
```

#### if-else 语句

if-else 语句提供了一个与 if 语句相连的 else 块，该块在条件为假的情况下执行。当条件为真时，则执行 if 块。否则，执行 else 块。

语法如下：

```
if condition:
    #block of statements
else:
    #another block of statements (else-block)
```

##### 示例：

```
age = int(input("Enter the age? "))
if age>=18:
    print("You are eligible to vote !!");
else:
    print("Sorry! you have to wait !!");
```

输出：

```
Enter your age? 90
You are eligible to vote !!
```

##### 示例 2：

```
num = int(input("enter the number?"))
if num%2 == 0:
    print("Number is even...")
else:
    print("Number is odd...")
```

输出：

```
Enter the number?10
Number is even
```

#### elif 语句

此语句有助于运行多级条件。它必须有一个 if-an-if 梯子来执行程序。它仅通过接受一系列“True”条件来工作。

语法如下：

```
if expression 1:
    # block of statements
elif expression 2:
    # block of statements
elif expression 3:
    # block of statements
else:
    # block of statements
```

#### Python break 语句

break 语句在 Python 循环编程中具有独特的重要性。它通过从先前的代码中中断循环，将执行模式转移到下一行。通过简单的语法，它将控制权返回到同一大型程序中所需的循环。

语法是 `break`。

#### Python continue 语句

此语句将程序控制带到循环的开头。它跳过其余代码，执行返回到开头。它在跳过和执行特定条件方面起着重要作用。

语法如下：

```
#loop statements
continue;
#the code to be skipped
```

##### 示例 1：

```
i = 0;
while i!=10:
    print("%d"%i);
    continue;
    i=i+1;
```

输出：

```
infinite loop
```

##### 示例 2：

```
x=1; #initializing a local variable
#starting a loop from 10 to 20
for x in range(1,10):
    if x==15:
        continue;
    print("%d"%i);
```

输出：

```
10
11
12
13
14
16
17
18
19
20
```

#### Python Pass 语句

此语句是程序的不可执行部分。它看起来是为了证明语法合理，但只提供空操作。有时当代码不是程序的一部分，而是写在程序外部的某个地方时使用。

语法如下：`pass`。

##### 示例：

```
for a in [1,2,3,4,5]:
    if a==4:
        pass
    print("pass when value is",a)
    print(a),
```

输出：

```
>>>
1 2 3 Pass when value is 4
4 5
>>>
```

#### Python 中的 import 语句

这是 Python 编程语言中最有价值的语句。它使得一个模块的功能可以被另一个模块访问成为可能。没有 import 语句，Python 无法达到应有的水平。

##### ‘import 语句’的语法

```
import module
```

##### 示例：

```
import doc;
first_name = input("input the first name?")
doc.displayMsg(first_name)
```

输出：

```
Input the first name? John
Hi John
```

### 4.3 Python 中的循环

编程就是命令和函数一次又一次地流动。大多数时候，相同的代码必须重复多次才能获得结果，这在一般编程世界中是常见的做法。为了使数据科学家和程序员更容易，有许多循环被专业人士用来节省时间并保持语法易于理解。这些循环只需一小段代码就可以多次重复所需的代码。在 Python 中，这些循环对于构建预测模型和数据分析是必要的。

#### 为什么在 Python 中使用循环？

它们对于降低代码复杂性非常有帮助。循环的语法非常易于理解，并保持程序的流程。它避免了相同代码的重复，通过简单的循环，可以轻松地多次重复相同的代码。

以下是 Python 中一些重要的循环。

- 1. for 循环
- 2. while 循环
- 3. do-while 循环
- 4. Python ‘for’ 循环

语法如下：

```
for iterating_var in sequence:
    statement(s)
```

##### 示例：

```
i=1;
num = int(input("Enter a number:"));
for i in range(1,11):
    print("%d X %d = %d"%(num,i,num*i));
```

输出：

```
Enter a number:10
10 X 1 = 10
10 X 2 = 20
10 X 3 = 30
10 X 4 = 40
10 X 5 = 50
10 X 6 = 60
10 X 7 = 70
10 X 8 = 80
10 X 9 = 90
10 X 10 = 100
```

#### Python 中的嵌套 for 循环

它涉及将一个‘for 循环’嵌套在另一个‘for 循环’内部以多次执行。

语法如下：

```
for iterating_var1 in sequence:
    for iterating_var2 in sequence:
        #block of statements
    #Other statements
```

##### 示例：

```
n = int(input("enter number of rows"))
i,j=0,0
for i in range(0,n):
    print()
    for j in range(0,i+1):
        print("*",end="")
```

输出：

```
Enter the number of rows? 6
*
**
***
****
*****
******
```

#### 在 Python 中将 else 语句与 for 循环一起使用

else 语句是许多条件语句的基本部分。它也在多种语言中用于满足条件。在 Python 中，else 语句可以在‘for 循环’内部执行。

##### 示例：

```
for i in range(0,8):
    print(i)
else:
    print("Excluding break statement therefore for loop completely exhausted.");
```

输出：

```
0
1
2
3
4
5
6
7
Since there is no break, for loop completely exhausted
```

##### 示例：

```
for i in range(0,5):
    print(i)
    break;
else:
    print("for loop is exhausted");
print("break statement is used therefore loop gets broken")
```

break 语句正在停止 else 语句的执行。

输出：

```
0
Because break statement is employed loop is broken
```

#### Python while 循环

通常，while 循环允许在给定条件为真时执行一部分代码。它通常用于迭代次数事先未知的情况。

语法如下：

```
while expression:
    statements
```

语句表达式必须是任何有效的 Python 表达式，其结果为真或假。真可以是任何非零值。

##### 示例：

```
i=1;
while i<=12:
    print(i);
    i=i+1;
```

输出：

```
1
2
3
4
5
6
7
```

##### 示例：

```
i=1
number=0
b=9
number = int(input("Enter the number?"))
while i<=10:
    print("%d X %d = %d \n"%(number,i,number*i));
    i = i+1;
```

##### 输出：

Enter the number? 20

20 X 1 = 20
20 X 2 = 40
20 X 3 = 60
20 X 4 = 80
20 X 5 = 100
20 X 6 = 120
20 X 7 = 140
20 X 8 = 160
20 X 9 = 180
20 X 10 = 200

#### Python中的无限while循环

如果while循环中提供的条件永远不会变为假，那么while循环将永远不会结束，结果将是一个无限while循环。为了得到一个真条件，我们在while循环中使用一个非零值，而用零值表示假条件。

##### 示例：

```
while (1):
    print("Hi! we are inside the infinite while loop");
```

##### 输出：

Hi! we are inside the infinite while loop (无限次)

##### 示例：

```
var = 1
while var != 2:
    i = int(input("Enter the number?"))
    print ("Entered value is %d"%(i))
```

##### 输出：

```
Enter the number? 102
Entered value is 102
Enter the number? 102
Entered value is 102
Enter the number? 103
Entered value is 103
Enter the number? 103
(无限循环)
```

#### Python while循环的else子句

Python允许客户端在while循环中使用else子句。当while语句中给出的条件变为假时，它会执行else代码块。就像for循环一样，如果while循环是使用break语句中断的，那么else代码块将不会被执行，而是会执行else代码块之后的语句。

##### 示例：

```
i=1;
while i<=4:
    print(i)
    i=i+1;
else:print("The while loop exhausted");
```

##### 输出：

```
1
2
3
4
The while loop exhausted
```

##### 示例：

```
i=1;
while i<=5:
    print(i)
    i=i+1;
    if(i==3):
        break;
else:print("The while loop exhausted");
```

**输出：**

1
2

## 第5章：Python面向对象编程概念

### 5.1 Python面向对象编程概念

Python面向对象编程概念在软件行业中扮演着至关重要的角色。它包含了面向对象编程的所有概念。虽然有许多其他同属核心编程家族的语言，但Python从一开始就基于OOP概念。在这里，软件专家可以自由地调用函数、对象和类来执行任何编程任务。这门语言被强烈推荐用于数据科学概念。

让我们讨论一下Python OOPs的一些重要部分：

- 对象框架 - Python中的属性和方法
- 类 - 对象的集合
- 方法 - 对象的能力
- 继承 - 继承父对象的属性
- 多态 - 多种结构
- 数据抽象 - 程序的核心属性
- 封装 - 将代码和数据包装在一起

#### 对象框架

这个框架在编程中与现实世界有着相似的概念。任何具有某些属性的现有实体都是一个对象。在Python中，存在一种无处不在的面向对象方法，所有这些对象都具有一些特定的属性和功能。对象具有某些定义的能力，包含了所有重要的信息，这些信息被用来从中生成一个全面的、面向结果的信息。

#### 类 - 对象的集合

类是关于对象的集合。这些类具有带有特定属性的元素。就像在现实生活中一样，我们在编程世界中也定义类。例如，我们可以有一个学生类、工人类、官员类等。所有类在类内部都具有某种相似的特征。

##### 类的语法

```
class 类名:
    <语句-1>
    <语句-2>
    <语句-N>
```

#### 方法 - 对象的能力

方法是关于程序中定义的对象的能力。它基于一个对象可以拥有多少个方法。它在Python编程中经常使用。

#### 继承 - 继承父对象的属性

它是Python编程语言的一个组成部分。在OOP中，它类似于人类生物存在中的传统继承系统。年轻的对象拥有所有的特征和方法。通过这个框架，我们可以开发类来使用彼此的属性。它有助于通过为每个类使用单一代码来获取结果。它还可以节省时间并简化语法。

#### 多态 - 多种结构

这个框架是面向对象编程的一个惊人特性。它的名字有着相似的含义：多种结构。这意味着一个赋值可以通过许多不同的方法来完成。

#### 数据抽象 - 程序的核心属性

这个框架具有出色的特性，通过这些特性，它可以获取精确的信息来执行功能。无需运行整个程序即可获得结果。它获取内部命令并运行功能。我们可以用一些名称标记函数，并调用它们来获取功能。

#### 封装 - 将代码和数据包装在一起

封装的代码和数据是编程的重要组成部分。它限制了方法和代码在指定用户内的访问。这是有意为之，以便将它们组合使用并保持其安全性。

#### 面向对象与面向过程编程语言

| 面向对象 | 面向过程编程 |
| --- | --- |
| 面向对象编程是批判性思维方法，用于通过使用对象来完成计算。 | 面向过程编程使用一系列指令来逐步完成计算。 |
| 它使开发和维护变得更容易。 | 在面向过程编程中，当项目变得庞大时，维护代码并不困难。 |
| 它模拟现实世界的实体。因此，真实问题可以通过OOPs有效地解决。 | 它不模拟现实世界。它逐步工作；指令被分成称为函数的小部分。 |
| 它提供数据隐藏。因此，它比过程式语言更安全。你无法从任何地方访问私有数据。 | 过程式语言没有提供任何合法的数据绑定方法，因此安全性较低。 |
| 面向对象编程语言的例子有C++、Java、.Net、Python、C#等。 | 过程式语言的例子有：C、Fortran、Pascal、VB等。 |

### 5.2 Python类和对象

类基本上是一个假设的元素，包含多个对象。它是虚拟的，当我们参考对象及其属性来看它时，它对我们才有意义。例如，假设一栋医院大楼。它有房间、床位、医疗设备等。医院大楼是一个类，而大楼的所有部分都是它的对象。

在本教程的这一部分，我们将讨论在Python中创建类和对象。我们还将讨论如何使用类对象来访问属性。

#### 在Python中创建类

Python有一个非常简单的语法来创建类。非技术人员只需输入简单的命令就可以创建一个类。

##### 语法

```
class 类名:
    #语句套件
```

考虑以下指南来创建一个Employee类，它包含两个字段：Employee id和name。该类还包含一个函数display()，用于显示Employee的数据。

##### 示例

```
class Employee:
    id = 10;
    name = "ayush"
    def display (self):
        print(self.id,self.name)
```

在这里，self被用作一个引用变量，它指向当前的类对象。它始终是函数定义中的第一个参数。然而，在函数调用中使用self是可选的。

#### 创建类的实例

如果我们想在另一个类中使用类属性，则必须实例化该类。可以通过使用类名调用该类来实例化它。

**示例：**

```
id_number = 10;
name = "John"
print("ID number: %d \nName: %s"%(self.id,self.name))
emp = Employee()
emp.display()
```

**输出：**

```
ID number: 10
Name: John
```

### 5.3 Python构造函数

它是一种特殊类型的方法（函数），用于初始化类中指定的成员。

构造函数有两种类型：

- 带参数的构造函数
- 不带参数的构造函数

当我们创建这个类的对象时，它的定义就会被执行。构造函数验证是否有可测量的资源供对象执行启动任务。

#### 在Python中创建构造函数

在Python中，方法`__init__`生成类的构造函数。当类被实例化时使用此方法。我们可以在创建类对象时使用`__init__`定义传递多个参数。每个类都应该有一个构造函数，即使它只是默认构造函数。

**示例：**

```
class Student:
    count = 0
```

##### Python 无参构造函数示例：

```python
class Student:
    def __init__(self):
        Student.count = Student.count + 1

s1 = Student()
s2 = Student()
s3 = Student()
print("The number of students:", Student.count)
```

**输出：**
The number of students: 3

##### Python 无参构造函数示例：

```python
class Student:
    def __init__(self):
        print("It is non parametrized constructor")
    def show(self, name):
        print("Hello", name)

y = Student()
y.show("Jack")
```

**输出：**
It is non parametrized constructor
Hello Jack

##### 带参构造函数示例：

```python
class Student:
    def __init__(self, firstname):
        print("parametrized constructor")
        self.firstname = firstname
    def show(self):
        print("Hello", self.firstname)

s = Student("Jack")
s.show()
```

**输出：**
parametrized constructor
Hello Jack

#### Python 内置类函数

Python 有多个内置类函数。让我们通过一个示例来理解其功能。

##### 示例：

```python
class Workers:
    def __init__(self, name, age):
        self.name = name
        self.age = age

W = Workers("Jack", 22)
print(getattr(W, 'name'))
setattr(W, "age", 24)
print(getattr(W, 'age'))
delattr(W, 'age')
print(W.age)
```

**输出：**
Jack
24
AttributeError: 'Workers' object has no attribute 'age'

#### 内置类属性

Python 中的类也包含类属性（内置的），这些属性提供有关类的信息。
以下是内置类属性的列表：

| 属性 | 描述 |
| :--- | :--- |
| **__dict__** | 用于提供包含有关类命名空间信息的字典。 |
| **__doc__** | 用于包含类文档的字符串。 |
| **__name__** | 访问类名。 |
| **__module__** | 访问定义此类的模块。 |
| **__bases__** | 用于获取一个元组。 |

##### 示例：

```python
class Student:
    def __init__(self, name, roll_number, age):
        self.name = name
        self.roll_number = roll_number
        self.age = age
    def display_details(self):
        print("Name:%s, Roll Number:%d, age:%d" % (self.name, self.roll_number, self.age))

y = Student("Jack", 10, 17)
print(y.__doc__)
print(y.__dict__)
print(y.__module__)
```

**输出：**
None
{'name': 'Jack', 'roll_number': 10, 'age': 17}
__main__

### 5.4 Python 继承

Python 继承是该编程语言一个非常独特的特性。它提高了程序的可用性和开发效率。在这个框架中，子类可以访问父类的属性和功能。

语法：
```python
class derived-class(base class):
    <class-suite>
```

考虑以下语法。
语法：
```python
class derived-class(<base class 1>, <base class 2>, ..... <base class n>):
    <class-suite>
```

**示例：**

```python
class Animal:
    def speak(self):
        print("Animal Speaking")

###### 子类 Dog 继承了基类 Animal
class Dog(Animal):
    def bark(self):
        print("barking dog")

d = Dog()
d.bark()
d.speak()
```

**输出：**
barking dog
Animal Speaking

#### Python 多级继承

这种继承在 Python 中具有多个层次。同样，在其他编程语言中也是如此。这个面向对象的特性对于从一个类派生数据并在另一个类中使用它非常有用。

多级继承的语法：

语法：

```python
class class1:
    <class-suite>
class class2(class1):
    <class-suite>
class class3(class2):
    <class-suite>
```

##### 示例：

```python
class Animal:
    def speak(self):
        print("Speaking Animal")

###### 子类 Dog 继承了基类 Animal
class Dog(Animal):
    def bark(self):
        print("barking dog")

###### 子类 Dogchild 继承了另一个子类 Dog
class DogChild(Dog):
    def eat(self):
        print("Bread eating...")

d = DogChild()
d.bark()
d.speak()
d.eat()
```

**输出：**
barking dog
Speaking Animal
Bread eating...

#### Python 多重继承

Python 允许子类继承多个基类。

语法：

```python
class Base1:
    <class-suite>
class Base2:
    <class-suite>
class BaseN:
    <class-suite>
```

**示例：**

```python
class Calculate1:
    def Summation(self, a, b):
        return a + b

class Calculate2:
    def Multiplication(self, a, b):
        return a * b

class Derive(Calculate1, Calculate2):
    def Divide(self, a, b):
        return a / b

d = Derive()
print(isinstance(d, Derive))
```

**输出：**
True

#### 方法重写

我们可以在子类中为父类方法提供特定的实现。在子类中使用或定义父类方法称为方法重写。

**示例：**

```python
class Bank:
    def getroi(self):
        return 10

class SBI(Bank):
    def getroi(self):
        return 7

class ICICI(Bank):
    def getroi(self):
        return 8

a1 = Bank()
a2 = SBI()
a3 = ICICI()
print("Bank interest:", a1.getroi())
print("SBI interest:", a2.getroi())
print("ICICI interest:", a3.getroi())
```

**输出：**
Bank interest: 10
SBI interest: 7
ICICI interest: 8

#### Python 中的数据抽象

抽象是面向对象编程的重要组成部分。在 Python 中，我们同样可以通过在要隐藏的属性前添加双下划线（__）来执行数据隐藏。此后，该属性将无法通过对象在类外部被看到。

**示例：**

```python
class Employee:
    count = 0
    def __init__(self):
        Employee.__count = Employee.__count + 1
    def display(self):
        print("The number of employees", Employee.__count)

emp = Employee()
emp2 = Employee()
try:
    print(emp.__count)
finally:
    emp.display()
```

**输出：**
The number of employees 2
AttributeError: 'Employee' object has no attribute '__count'

#### Python 魔术方法

Python 魔术方法被定义为为类添加“魔法”的特殊方法。它以双下划线开始和结束，例如，__init__ 或 __str__。

内置类定义了许多魔术方法。可以使用 dir() 函数查看一个类继承的魔术方法数量。它有两个前缀，并且在方法名中添加下划线。

它主要用于定义预定义运算符的重载行为。

##### __init__

__init__ 方法在类创建之后被调用；但是，在返回给调用者之前。当类的实例被创建时，它会被无调用地调用，就像其他编程语言中的构造函数一样。例如，C++、Java、C#、PHP 等。这些方法也被称为初始化方法，并在 __new__ 之后被调用。这是你应该初始化实例变量的地方。

##### __str__

此函数计算对象的“非正式”或格式良好的可打印字符串表示，并应返回一个字符串对象。

##### __repr__

此函数由 repr() 内置函数调用，以计算对象的“官方”字符串表示，并返回类型的机器可读表示。__repr__ 的目标是明确无误。

##### __len__

此函数应返回对象的长度。

##### __call__

通过添加 __call__ 魔术方法，对象变得可调用，这是另一个不像 __call__ 那样经常需要的方法。

当在类中定义时，那么该类就可以被调用。但是，如果它本身是一个函数实例，而不是进行修改。

##### __del__

同样，__init__ 是一个构造函数方法，__del__ 类似于一个析构函数。如果你在 __init__ 中打开了一个文件，那么 __del__ 可以关闭它。

##### __bytes__

它提供计算对象的字节字符串表示，并应返回一个字符串对象。

##### __ge__

当使用 >= 运算符时调用此方法，并返回 True 或 False。

##### __neg__

此函数需要一元运算符。

##### __ipow__

此函数在带参数的幂运算时被调用。例如，a**=b。

##### __le__

此函数在使用 <= 运算符进行比较时被调用。

##### __nonzero__

### 5.5 Python 栈和队列

Python 栈和队列是最基本的功能。它们用于访问数据并出于某些目的修改数据。这些数据结构在计算机软件世界中很受欢迎。队列遵循 FIFO（先进先出）规则对数据进行排序，而栈遵循 LIFO（后进先出）方法。

**栈属性：**
- **push** - 将元素添加到栈顶。
- **pop** - 从栈顶移除元素。

**栈上的任务：**
- **添加** – 增加栈的大小。
- **取消** – 用于减小栈的大小。
- **遍历** - 涉及访问栈中的每个元素。

**特性：**
- 保存栈的插入顺序。
- 有助于解析活动。
- 允许重复。

**代码**
#### 演示实现的代码

##### 使用列表实现栈
y = ["Python-language", "Csharp", "Androidnew"]
y.push("Javaflash")
y.push("C++lang")
print(y)
print(y.pop())
print(y)
print(y.pop())
print(y)

**输出：**
['Python-language', 'Csharp', 'Androidnew', 'Javaflash', 'C++lang']
C++lang
['Python-language', 'Csharp', 'Androidnew', 'Javaflash']
Javaflash
['Python-language', 'Csharp', 'Androidnew']

##### 队列属性

先进先出（FIFO）原则允许队列从两端操作元素。它开放地接收和释放组件。

##### 队列的基本功能：

**enqueue** – 用于添加元素。

**dequeue** – 用于从队列中移除元素。

##### 特性

- 队列的插入操作是受保护的。
- 允许重复。
- 对于解析CPU任务活动很有价值。

##### 代码

```python
import queue
##### 创建一个名为 'L' 的队列对象
L = queue.Queue(maxsize=10)
##### 使用 put() 在 'L' 的末尾插入数据
L.put(9)
L.put(6)
L.put(7)
L.put(4)
##### get() 从队列头部取出数据
print(L.get())
print(L.get())
print(L.get())
print(L.get())
```

**输出：**
9
6
7
4

#### Python中的命令行参数

Python专注于提供命令行来传递输入参数给元素，以便执行函数。

通过使用getopt模块来执行此操作。

#### Python的getopt模块

它与其他编程语言非常相似。它用于通过命令行传递输入以从用户获取选项。它允许用户输入选项。

#### Python断言关键字

这些关键字告知程序员程序运行的实际情况。它与条件命令一起工作。当条件未满足时，它会拒绝并在屏幕上显示断言消息，例如“没有可用数据”。AssertionErrors用于正确定义程序。

##### 为什么使用断言？

它是一个高度推荐的调试工具。它让用户了解每一步的代码。如果某些代码行有错误或错误，它会用消息提醒用户。

##### 语法

assert condition, error_message(可选)

##### 示例：

```python
def avg(scores):
    assert len(scores) != 0, "列表为空。"
    return sum(scores)/len(scores)

scoresb = [67, 59, 86, 75, 92]
print("scoresb的平均值：", avg(scoresb))
scoresa = []
print("scoresa的平均值：", avg(scoresa))
```

##### 输出：

scoresb的平均值：75.8
AssertionError: 列表为空。

## 第6章：Python模块、异常和数组

Python模块、异常和数组是面向对象Python编程语言不可或缺的一部分。在数据科学中，我们不时使用它们，以便以逻辑方式更好地理解代码的使用。这些编程方法也用于其他编程语言，并且由于它们将编程的复杂性转化为简单编码的用途而成为一个流行的框架。让我们逐一讨论它们。

### 6.1 Python模块

Python模块是包含Python编程代码的程序。它们包含这种独特语言的所有变量、类和函数。它们使程序员能够以逻辑上有效的正确格式组织代码。它们可以被导入，以便在一个模块中使用另一个模块的功能。

**示例：**
现在将生成一个名为file.py的模块，其中包含一个函数func，该函数包含在控制台上打印一些消息的代码。

所以让我们生成它**file.py**。
```python
#displayMsg向名字打印一条消息。
def displayMsg(name):
    print("Hi " + name);
```

现在需要将此模块添加到主模块中，以调用名为file的模块中定义的方法displayMsg()。

#### 在我们的Python代码中加载模块

为了利用Python代码的功能，需要加载模块。Python提供两种类型的语句，定义如下。

1. import语句
2. from-import语句

#### Python标准库-内置模块

Python内置模块有无限的资源。我们将讨论一些最重要的模块。它们是：

- random
- statistics
- math
- datetime
- csv

要导入其中任何一个，请使用此语法：
`import [模块名]`
例如：`import random`

#### Python中的random模块

此模块用于生成数字。通过使用命令random()，我们可以生成浮点数。这些浮点数的范围在0.0和1.0之间。

以下是random模块中使用的一些重要随机函数：

##### 函数 random.randint()

它用于生成随机整数。

##### 函数 random.randrange()

它用于随机选择的元素。

##### 函数 random.choice()

它用于从非空序列中随机选择元素。

#### Python的statistics模块

它是Python一个非常有用的模块。它在执行统计函数后提供数值数据。
以下是此模块一些非常常用函数的列表：

##### mean()函数

它计算列表的算术平均值。

**例如：**

```python
import statistics
datalist = [5, 2, 7, 4, 2, 6, 8]
a = statistics.mean(datalist)
print("平均值将是：", a)
```

**输出：**

平均值将是：4.857142857142857

##### median()函数

它给出列表的中间值。

**示例：**

```python
import statistics
dataset = [4, -5, 6, 6, 9, 4, 5, -2]
print("数据集的中位数是：% s " % (statistics.median(dataset)))
```

**输出：**
数据集的中位数是：4.5

##### mode()函数

它提供列表中的常见数据。

**示例：**

```python
import statistics
datasets = [2, 4, 7, 7, 2, 2, 3, 6, 6, 8]
print("计算出的众数 % s" % (statistics.mode(datasets)))
```

**输出：**
计算出的众数 2

##### stdev()函数

它计算标准差。

**示例：**

```python
import statistics
sample = [7, 8, 9, 10, 11]
print("样本数据的标准差是 % s " % (statistics.stdev(sample)))
```

**输出：**
样本数据的标准差是 1.5811388300841898

##### median_low()

median_low函数用于返回数值数据列表中的低中位数。

**示例：**

```python
import statistics
###### 一组整数的简单列表
set1 = [4, 6, 2, 5, 7, 7]
###### 打印数据集的低中位数
print("数据集的低中位数是 % s " % (statistics.median_low(set1)))
```

**输出：**
数据集的低中位数是 5

##### median_high()

median_high()函数用于计算数值数据列表中的高中位数。

**示例：**

```python
import statistics
###### 整数集合的列表
dataset = [2, 1, 7, 6, 1, 9]
print("数据集的高中位数是 %s " % (statistics.median_high(dataset)))
```

**输出：**

数据集的高中位数是 6

#### Python的math模块

此模块包含执行所有数学计算的数学函数。

这里还有两个常量：

**圆周率 (π)：** 一个著名的数学常量，定义为圆的周长与直径的比值。其值为3.141592653589793。

**欧拉数 (e)：** 它是自然对数的底数，其值为2.718281828459045。

以下是一些math模块函数：

##### math.log10()函数

它计算数字的以10为底的对数。

**示例：**

```python
import math
x = 13 # x的小值
print('log10(x) 是：', math.log10(x))
```

**输出：**

log10(x) 是：1.1139433523068367

##### math.sqrt()函数

它计算数字的平方根。

**示例：**

```python
import math
x = 20
y = 14
z = 17.8995
print('20的平方根是 ', math.sqrt(x))
print('14的平方根是 ', math.sqrt(y))
print('17.8995的平方根是 ', math.sqrt(z))
```

**输出：**
20的平方根是 4.47213595499958
14的平方根是 3.7416573867739413
17.8995的平方根是 4.230780069916185

##### math.expm1()函数

此方法计算e的任意数次幂减1。e是自然对数的底数。

##### math.cos()函数

它计算任意数字的余弦值（以弧度为单位）。

**示例：**

```python
import math
angleInDegree = 60
angleInRadian = math.radians(angleInDegree)
print('给定角度：', angleInRadian)
print('cos(x) 是：', math.cos(angleInRadian))
```

**输出：**
给定角度：1.0471975511965976
cos(x) 是：0.5000000000000001

##### math.sin()函数

它计算任意数字的正弦值（以弧度为单位）。

**示例：**

```python
import math
angleInDegree = 60
angleInRadian = math.radians(angleInDegree)
print('给定角度：', angleInRadian)
print('sin(x) 是：', math.sin(angleInRadian))
```

**输出：**
给定角度：1.0471975511965976
sin(x) 是：0.8660254037844386

##### math.tan()函数

它返回任意数字的正切值（以弧度为单位）。

**示例：**

```python
import math
angleInDegree = 60
```

angleInRadian = math.radians(angleInDegree)
print('Given angle :', angleInRadian)
print('tan(x) is :', math.tan(angleInRadian))

**输出：**
Given angle : 1.0471975511965976
tan(x) is : 1.7320508075688767

#### Python 的 sys 模块

此模块提供对系统特定功能的访问。它改变了 Python 运行时环境，使用户能够获取变量和参数。

##### 需要导入 sys 函数

首先，在开始使用函数之前，需要在程序中导入 sys 模块。

##### sys.modules 的功能

这些函数在 Python 编程中对系统执行一些非常重要的任务。

- **sys.argv 的功能：** 用于参数。
- **sys.base_prefix 的功能：** 用于启动。
- **sys.byteorder 的功能：** 获取字节顺序。
- **sys.maxsize 的功能：** 获取大整数。
- **sys.path 的功能：** 设置路径。
- **sys.stdin 的功能：** 恢复文件。
- **sys.getrefcount 的功能：** 获取对象的引用计数。
- **sys.exit 的功能：** 退出 Python 命令提示符。
- **sys.executable 的功能：** 定位系统中的 Python。
- **sys.platform：** 识别平台。

#### Python 的 Collection 模块

此模块扮演着重要角色，因为它收集了主要的数据格式或数据结构，例如列表、字典、集合和元组。它提高了当前版本 Python 的功能性。它被定义为一个容器，用于保存数据集合，例如列表。

##### Collection 模块中 namedtuple() 的功能

它生成一个元组对象，而不会引起索引问题。

**示例：**
John = ('John', 25, 'Male')
**print** (John)

**输出：**
('John', 25, 'Male')

##### OrderedDict() 函数

它生成一个字典对象，其键可以覆盖内部数据。

##### 示例：

```
import collections
d1=collections.OrderedDict()
d1['A']=15
d1['C']=20
d1['B']=25
d1['D']=30
for k,v in d1.items():
    print (k,v)
```

**输出：**
A 15
C 20
B 25
D 30

##### defaultdict() 函数

它生成一个类似于字典的对象。

##### 示例：

```
from collections import defaultdict
number = defaultdict(int)
number['one'] = 1
number['two'] = 2
print(number['three'])
```

**输出：**
0

##### Counter() 函数

它在检查列表元素后计算可哈希对象。

##### 示例：

```
A = Counter()
Xlist = [1,2,3,4,5,7,8,5,9,6,10]
Counter(Xlist)
Counter({1:5,2:4})
Ylist = [1,2,4,7,5,1,6,7,6,9,1]
c = Counter(Ylist)
print(A[1])
```

**结果：**
3

##### deque() 函数

它便于从两端添加和移除元素。

**例如：**

```
from collections import deque
list = ["x", "y", "z"]
deq = deque(list)
print(deq)
```

**输出：**
deque(['x', 'y', 'z'])

#### Python OS 模块

Python OS 模块提供用于与操作系统交互的函数，并获取有关操作系统的相关数据。OS 属于 Python 的标准实用程序模块。Python OS 模块允许你处理文件、文档和目录。一些 OS 模块函数如下：

##### os.name

它提供导入的操作系统模块的名称。
它可以注册 'posix'、'nt'、'os2'、'ce'、'java' 和 'riscos'。

**示例：**

```
import os
print(os.name)
```

**输出：**
posix

##### os.getcwd()

它恢复文件的当前工作目录 (CWD)。

**示例：**

```
import os
print(os.getcwd())
```

**输出：**
C:\Users\Python\Desktop\ModuleOS

##### os.error

此模块中的函数定义了在文件名和路径无效情况下的操作系统级错误。

**示例：**
import os
filename1 = 'PythonData.txt'
f = open(filename1, 'rU')
text = f.read()
f.close()
print('Difficult read: ' + filename1)

**输出：**
Difficult read: PythonData.txt

##### os.popen()

它打开一个文件，并返回一个包含与管道连接的文件对象。

#### datetime 模块

它是一个导入模块，允许你创建日期和时间对象。它用于执行许多与日期和时间相关的功能。
让我们通过一个例子来理解它：

**示例：**
import datetime;
#返回当前的日期时间对象
print(datetime.datetime.now())

**输出：**
2018-12-18 16:16:45.462778

#### Python 读取 csv 文件

##### 逗号分隔值 (CSV) 文件

它是一种简单的文件格式，用于排列表格数据。它用于以表格形式或电子表格存储数据，以便在需要时进行交换。它是 Microsoft Excel 支持的数据形式。

##### Python 中的 CSV 模块函数

此模块有助于读取/写入 CSV 文件。它从列中获取数据并存储以供将来使用。

- **csv.field_size_limit 函数** - 最大化字段大小。
- **csv.reader 函数** – 从 csv 文件读取信息或数据。
- **csv.writer 函数** – 将信息或数据写入 csv 文件。

这些函数在 CSV 模块中起着重要作用。

### 6.2 Python 中的异常

异常实际上是中断正在运行程序的错误。它们是代码中的错误或错误。在 Python 中，这些异常的处理方式不同。

#### Python 中的常见异常

以下是在 Python 中可能发生的一些常见异常。每个 Python 程序员都非常熟悉这些错误或异常。

- **ZeroDivisionError 异常：** 当一个数被零除时。
- **NameError 异常：** 当找不到名称时。
- **IndentationError 异常：** 当缩进不正确时。
- **IOError 异常：** 当输入输出操作失败时。
- **EOFError 异常：** 当到达文件末尾，但仍在执行操作时。

#### 未处理的异常

**示例：**
x= int(input("Enter a:"))
y = int(input("Enter b:"))
z= a/b;
print("x/y = %d"%c)
print("Hello I am a teacher")

**输出：**
Enter a:10
Enter b:0
Traceback (most recent call last):
  File "exception-test.py", line 3, in <module>
    c = a/b;
ZeroDivisionError: division by zero

#### finally 块

它用于在 try 语句之前运行代码。

##### 语法

```
try:
###### 代码块
###### 这可能会抛出异常
finally:
###### 代码块
###### 这将始终被执行
```

**示例：**

```
try:
    fileptr = open("file.txt","r")
    try:
        fileptr.write("Hi I am good")
    finally:
        fileptr.close()
        print("file closed")
except:
    print("Error")
```

**输出：**

file closed
Error

#### Python 中的异常引发

Python 中的 raise 子句用于引发异常。

**语法**

Raise exception_class,<value>

#### Python 中的自定义异常

它使程序员能够生成已经随程序启动的异常。

**示例：**

```
class ErrorInCode(Exception):
    def __init__(self, data):
        self.data = data
    def __str__(self):
        return repr(self.data)
try:
    raise ErrorInCode(2000)
except ErrorInCode as ae:
    print("Received error:", ae.data)
```

**输出：**

Received error: 2000

### 6.3 Python 数组

数组是一组用于处理特定数据值的元素。它是高级编程，允许用户对数据结构进行多种功能操作。通过数组，可以简化代码，从而节省大量时间。

**数组元素** - 存储在数组中的数据元素。
**数组索引** - 元素的位置。

#### 数组表示：

数组的声明可以通过多种不同的方式完成。

- 数组索引从 0 开始。
- 可以借助其索引号定位元素。
- 数组的长度定义了元素的存储容量。

#### Python 中的数组操作：

数组中的一些基本操作如下：

- **遍历** – 逐个打印所有元素。
- **插入** – 在索引处添加元素。
- **删除** – 删除索引处的元素。
- **搜索** – 搜索元素。
- **更新** - 更新给定索引处的元素。

##### 数组生成

```
array import *
MyarrayName = array(typecode, [initializers])
```

##### 访问数组元素

可以通过使用这些元素的相应索引来确保数组元素的可访问性。

```
import array as arr
a = arr.array('i', [1, 3, 5, 87])
print("First element:", a[0])
print("Second element:", a[1])
print("Second last element:", a[-1])
```

##### 输出：

First element: 1
Second element: 3
Second last element: 8

数组是可变的，元素可以像列表一样更改。
数组的组合使过程快速并节省时间。数组可以减少代码的大小。

在Python中，可以使用 **del** 语句来执行删除操作。
数组的长度可以描述为数组中元素的数量。它返回一个整数值，该值等于该数组中存在的元素总数。

##### 语法

```
len(array_name)
```

##### 示例：

```
a=arr.array('d',[1.2 , 2.2 ,3.2,3,6,7.8])
b=arr.array('d',[4.5,8.6])
c=arr.array('d')
c=a+b
print("Array c = ",c)
```

##### 输出：

Array c= array('d', [1.2, 2.2, 3.2, 3.6, 7.8, 4.5, 8.6])

##### 示例：

```
import array as arr
x = arr.array('i', [5, 10, 15, 20])
print("First element:", x[0])
print("Second element:", x[1])
print("Second last element:", x[-1])
```

##### 输出：

First element: 5
Second element: 10
Second last element: 15

## 第7章：Python数据科学库与通用库

在前面的章节中，我们讨论了Python的重要概念，例如数据结构、内置函数、变量、异常、方法、for循环和if语句。现在，我们将学习对任何项目都很重要的Python模块和包。

Python编程与数据科学密不可分。对于数据科学以及希望进入该领域的人来说，Python是一门不可思议的语言。它支持大量的集群库和框架，为以干净高效的方式处理数据科学提供了选择。不同的框架和库具有特定的用途，应根据您的需求进行选择。

### 7.1 Python数据科学库

Python库是一组有助于完成特定任务的函数和方法。开发者使用非常先进的库来执行各种任务。起初，数据科学和Python被认为彼此不适合，而现在Python与统计学、机器学习、预测分析以及简单的数据分析任务紧密相连。由于它是一种开源语言，它正变得越来越易于使用和实用。数以百万计的数据科学家正在通过高级编码用工具丰富这门语言。现在，数据科学家正在使用非常先进的包和库来执行多项数据分析任务。

下面简要介绍一些最好的Python库。

#### Numpy

NumPy是一个非常关键的Python库，用于科学计算。它支持强大的N维数组对象和广播功能。
此外，NumPy提供傅里叶变换、随机数函数以及用于集成C/C++和Fortran代码的工具。对于从事使用Python的AI项目的全栈开发者来说，具备NumPy的工作知识是必须的。

Numpy是Python中处理数据最基础且出色的包。如果您正在着手数据分析或机器学习项目，那么对numpy有扎实的理解是必需的。
不同的数据分析包（如pandas）都基于numpy，而用于构建AI应用的scikit-learn包也是如此。

##### numpy提供什么？

在核心层面，numpy提供了出色的ndarray对象；即n维数组的简称。在'ndarray'对象（也称为'数组'）中，您可以存储多个相同数据类型的项。正是围绕数组对象的这些功能使得numpy在执行数学和数据操作时非常方便。

##### 主要特点

-   它是一个非常交互式的库，易于使用。
-   轻松解决数学问题。

#### Pandas

在Python中，我们使用二维表来分析数据，就像在SQL或Excel中一样。最初，Python没有这个功能。但这就是为什么Pandas如此著名。毫无疑问，Pandas是“Python的SQL”。简而言之，Pandas是帮助我们在Python中处理二维数据表的库。在许多方面，它类似于SQL。
Pandas库不仅是数据科学工具箱的核心部分，还被该集合中的其他库使用。

Pandas基于NumPy包，这意味着NumPy的许多结构在Pandas中被使用或复制。Pandas中的数据通常用于支持SciPy中的统计分析、Matplotlib中的绘图功能以及Scikit-learn中的机器学习算法。

Jupyter Notebooks为使用pandas进行数据分析和建模提供了良好的环境，但pandas也可以在脚本工具中使用。
Jupyter Notebooks使我们能够在特定单元格中执行代码，而不是运行整个文件。在处理大型数据集和复杂转换时，这节省了大量时间。笔记本还提供了一种简单的方法来可视化pandas的DataFrame和绘图。

Pandas以在Python中提供数据框而闻名。与其他特定语言（如R）相比，这是一个用于数据分析的绝佳库。使用Pandas，可以更轻松地处理缺失数据，支持处理从多个不同资源收集的、具有不同索引的数据，并支持自动数据排序。它还提供数据分析和数据结构的工具，例如合并、重塑或切片数据集，并且在处理与时间序列相关的数据方面也非常有效。该功能通过提供强大的工具来从Excel、平面文件、数据库和快速HDF5组加载数据来工作。

使用Pandas库使开发者更容易且直观地处理命名或关系数据。它提供了富有表现力、快速且灵活的数据结构。Pandas是使用Python进行实际数据分析的基本高级结构。

Pandas最突出和强大的功能之一是使用极少的命令解释复杂的数据操作。此外，该AI库不缺乏用于合并、分割和分组数据的内置方法。它还具有时间序列功能。

##### 主要特点：

-   可以轻松完成自定义类型的操作。
-   数据操作变得更简单、更容易。
-   与其他Python库和工具一起使用时，它能提供出色的结果。

#### Matplotlib

Matplotlib是一个二维绘图库，为Python编程语言提供了出色的可视化模块。它能够以多种打印格式和交互式跨平台环境生成高质量的图形。除了在Python shell、Python脚本和IPython shell中使用外，Matplotlib还可以在以下环境中使用：

-   Jupyter Notebook
-   Web应用服务器
-   GUI工具箱；GTK+、Tkinter、Qt和wxPython

根据Matplotlib的官方网站，该Python库致力于“让简单的事情变得简单，让困难的事情变得可能”。这个二维绘图Python库允许用更少的代码行生成条形图、误差图、直方图、绘图、散点图等。

最大的好处之一是它允许以易于理解的视觉形式直观地访问大量数据。Matplotlib包含多种绘图类型，如折线图、条形图、散点图和直方图。

Matplotlib代表了Python中的数学绘图库。它是一个主要用于数据可视化的库，包括3D绘图、直方图、图像绘图、散点图、条形图和功率谱。它包含用于缩放和在多种打印格式中搜索的彩色功能。它支持几乎所有系统，例如Windows、Mac和Linux。该库也作为NumPy库的扩展。Matplotlib有一个用于可视化的模块pyplot，经常与MATLAB进行比较。
这些库是初学者使用Python编程语言开始数据科学的最佳选择。还有许多其他Python库可用。例如，用于自然语言处理的NLTK，用于网络挖掘的Pattern，用于深度学习的Theano。用于网络抓取的IPython和Scrapy。以及Mlpy和Statsmodels；可能性是无限的。然而，对于刚开始使用Python进行数据科学的初学者来说，精通这些顶级库是必须的。

##### 主要特点

-   通过面向对象的接口，它具有便捷的属性、字体属性、线条样式等。
-   散点图的图例。
-   用于简单数据绘图的MATLAB接口。
-   它具有辅助x/y轴支持，用于表示二维。
-   它支持多种操作系统。

#### Scikit-Learn

Scikit-learn通过Python中的一致接口提供了一系列监督和无监督学习算法。它在宽松的简化BSD许可下获得许可，并在许多Linux发行版中分发，支持学术和商业使用。该库基于SciPy（科学Python），在使用scikit-learn之前必须先安装SciPy。

有几个Python库为一系列机器学习算法提供了强大的执行能力。其中最突出的是Scikit-Learn，它提供了许多基本算法的高效版本。Scikit-Learn被描述为干净、统一和简化的API，非常有用，并且有完整的在线文档。一个优点是一致性。一旦您理解了Scikit-Learn用于一个模型的基本用法和语法，切换到另一个模型或算法就非常直接。

毫无疑问，Python中最时髦的东西是机器学习和预测分析。

##### 调查研究

此外，最适合此任务的库是 Scikit-Learn，它本质上将自己定位为“Python 中的机器学习”。Scikit-Learn 包含一些技术，从根本上涵盖了你在数据职业生涯最初几年可能需要的所有内容：回归方法、分类方法、聚类、模型验证和模型选择。

这个流行的库用于数据科学中的机器学习，提供多种分类、回归和聚类算法。它支持向量机、朴素贝叶斯、梯度提升和逻辑回归。SciKit 旨在与 SciPy 和 NumPy 互操作。

##### 主要特点

- 能够从图像和文本中提取特征
- 可在多种上下文中重复使用

#### Scipy

存在 scipy 库和 scipy 堆栈。大多数库和包都是 Scipy 堆栈（用于 Python 科学计算）的一部分。其中一部分是 Scipy 库，它为数值计算（机器学习模型背后的数学部分）提供高效解决方案。这些包括积分、插值、优化等。Scipy 提供科学方法来执行 Scikit-learn 中复杂的机器学习过程。

它是一个开源库，用于计算各种模块，例如图像处理、连接、插值、特殊函数、优化、线性代数、傅里叶变换、聚类以及许多其他任务。该库与 NumPy 一起使用，以执行高效的数值计算。

##### 主要特点

- 轻松处理数学运算。
- 使用子模块提供高效且有效的数值例程，例如数值积分和优化。
- 支持信号处理。

#### TensorFlow

任何使用 Python 进行 AI 机器学习任务的人都必须了解 TensorFlow。由 Google 创建，它是一个开源的表示数学库，用于使用数据流图进行数值计算。普通 TensorFlow 数据流图中的数学操作由图节点表示。图边表示在图节点之间流动的多维数据数组，即张量。

TensorFlow 展示了灵活的架构。它允许 Python 工程师将算法部署到桌面、移动设备或服务器上的一个或多个 CPU 或 GPU，而无需修改代码。所有在 TensorFlow 中构建的库都是用 C 和 C++ 编写的。广泛使用的 Google 产品，如 Google Photos 和 Google Voice Search，都是使用 TensorFlow 构建的。该库有一个复杂的 Python 前端。Python 代码将被编译，然后在 TensorFlow 上执行。

##### 主要特点

- 允许准备多个神经网络和多个 GPU，使模型在大规模系统中非常高效。
- 在 CPU 和 GPU 上易于训练，用于分布式计算。
- 操作灵活性，这意味着 TensorFlow 提供了选择需要的部分并保留不需要的部分的选项。
- 高度的网络和开发者支持。
- 与其他数据科学 Python 库不同，TensorFlow 改进了可视化图表每个部分的过程。

#### Keras

它被公认为最酷的 AI（算法）Python 库之一。Keras 提供了更简单的工具来表达神经网络。它还具有用于构建模型、准备数据集、可视化图表等的特殊实用程序。Keras 用 Python 编写，可以在 CNTK、TensorFlow 和 Theano 上运行。这个 Python AI 库的开发主要关注于允许快速实验。所有 Keras 模型都是可移植的。

与其他 Python AI 库相比，Keras 较慢。这是因为它首先使用后端系统创建计算图，然后使用相同的图执行操作。Keras 在进行创造性研究方面非常有表现力和灵活性。

##### 主要特点

- 完全基于 Python，使其易于调试和调查。
- 本质上是模块化的。
- 神经网络模型可以组合以构建更复杂的模型。
- 在 CPU 和 GPU 上都能轻松运行。
- 支持几乎所有神经网络模型，包括卷积、嵌入、全连接、池化和循环。

#### Seaborn

本质上是一个用于 Python 的数据可视化库，Seaborn 基于 Matplotlib 库构建。此外，它与 Pandas 数据结构紧密集成。这个 Python 数据可视化库提供了高级接口来绘制吸引人的统计图表。

Seaborn 的主要目的是使可视化成为探索和理解数据的重要组成部分。其面向数据集的绘图功能适用于包含整个数据集的数组和数据框。该库非常适合检查多个变量之间的关系。Seaborn 为创建信息丰富的图表提供了所有重要的语义映射和统计集合。这个 Python 数据可视化库还提供了选择调色板的工具，帮助您在数据集中发现模式。

##### 主要特点

- 自动估计；绘制线性回归模型。
- 轻松查看复杂数据集的整体结构。
- 利用高级抽象简化构建复杂可视化，用于组织多图矩阵。
- 可视化双变量或单变量分布的选项。
- 对使用分类变量提供专门支持。

#### 自然语言工具包（NLTK）

适用于自然语言处理和模式识别任务。它可用于创建认知模型、分词、标注、推理以及其他对机器学习应用有用的任务。

##### 主要特点

- 附带语法标注器。
- 支持词汇评估。

### 7.2 Python 通用库

Python 被称为“自带电池的编程语言”。这基本上意味着它附带了许多预打包的库。然而，对于这种解释型、高级、通用编程语言，还有大量其他可用的库。

除了其他有助于 Python 流行的因素外，拥有庞大的库集合是一个重要因素。一种编程语言可用的库和包越多，它能支持的应用场景就越多样化。

#### Requests

最著名的通用 Python 库之一是 Requests，它使 HTTP 请求更简单、更人性化。Requests 在 Apache2 许可证下授权，用 Python 编写，是开发人员在 Python 中进行 HTTP 请求的事实标准。

除了使用 Requests 库向服务器发送 HTTP 请求外，它还允许在请求中添加表单数据、内容、标题、多部分文件等。有了这个库，开发人员无需手动向 URL 添加查询字符串或对 POST 数据进行表单编码。

Requests 库在简单的 API 中抽象了创建 HTTP 请求的各种复杂性，因此开发人员可以更专注于与服务交互。该库为 Python 2.7、3.4 及更高版本提供官方支持，并且在 PyPy 上也能很好地工作。

##### 主要特点

- 允许多部分文件上传和流式下载。
- 自动内容解码和自动解压缩。
- 浏览器风格的 SSL 验证。
- 功能可以根据要求进行定制和改进。
- 支持 Keep-Alive 和连接池，支持国际域名和 URL。

#### Pillow

Python Imaging Library 或 PIL 是一个免费的 Python 库，它为 Python 解释器添加了图像处理功能。简单来说，PIL 允许在 Python 中操作、打开和处理各种格式的图像文件。由 Alex Clark 和贡献者创建，Pillow 是 PIL 库的一个分支。

除了提供强大的图像处理能力外，Pillow 还提供了强大的内部表示和广泛的文件格式支持。核心 Python 库旨在提供对数据的快速访问。

##### 主要特点

- 使用 show() 方法提供有效的调试支持。
- 非常适合批处理应用程序。
- 识别并读取大量图像文件格式。
- 提供 BitmapImage、PhotoImage 和 Window DIB 接口。
- 支持可选的相对变换、颜色空间。

#### Scrapy

Scrapy 是一个免费且开源的 Python 框架，广泛用于网络爬虫以及各种其他任务，包括自动化测试和数据挖掘。最初，Scrapy 是为网络爬虫而开发的，但后来发展以满足不同的目的。该库提供了一种快速且高级的方法来爬取网站并从网页中提取结构化数据。

Scrapy 使用 Python 编写，其核心围绕着本质上是独立爬虫的“蜘蛛”（spiders）构建，这些蜘蛛被赋予大量的指令。遵循 DRY（Don't Repeat Yourself）原则，Scrapy 使得构建和扩展完整的网络爬虫项目变得更加容易。

##### 主要特点：

- 易于编写蜘蛛来爬取网站并提取数据。
- 遵循 DRY 原则。
- 提供了一个网络爬虫交互式命令行（shell），允许工程师测试网站的行为。
- 支持使用命令行导出爬取的数据。

#### Tkinter

当与 Tkinter 一起使用时，Python 提供了一种简单快捷的方式来创建 GUI 应用程序。它被认为是 Python 编程语言的标准 GUI 库。它为 Tk GUI 工具包提供了一个强大的面向对象接口。使用 Tkinter 创建 GUI 应用程序很简单。你只需遵循以下简单步骤：

- 导入 Tkinter
- 创建 GUI 应用程序的主窗口；一个进行中的工作
- 添加一个或多个 Tkinter 小部件（Widget）
- 进入主事件循环，为每个用户触发的事件执行操作。

Tkinter 是一个图形用户界面（GUI）库，拥有强大的模块来创建用户界面。

##### 主要特点：

- 附带一系列支持几何管理策略的小部件。
- 简化了 GUI 应用程序的创建。
- 支持强大的面向对象接口。

#### Six

由于它是最简单的 Python 库，Six 是一个出色的 Python 库，旨在简化不同 Python 2 和 Python 3 之间的差异。Six 用于支持可以在 Python 2 和 Python 3 上运行而无需修改的代码库。

Six 库非常易于使用，因为它以单个 Python 文件的形式提供。因此，将该库复制到一个 Python 项目中极其简单。名称 Six 反映了 (Python) 2 x (Python) 3。

##### 主要特点：

- 简单的实用函数，使 Python 代码兼容 Python 2 和 Python 3。
- 支持自 Python 2.6 以来的每个版本。
- 易于使用，因为它包含在一个单独的 Python 文件中。

#### Pygame

Pygame 是一个免费且开源的 Python 库，旨在使用 Python 实现多媒体应用程序开发，特别是二维游戏项目。因此，它被初学者和专业的 Python 游戏开发者广泛使用。Pygame 使用 SDL（Simple DirectMedia Layer）库。与 SDL 库类似，Pygame 库具有高度的可移植性，因此支持大量的平台和操作系统。

可以将使用 Pygame 开发的应用程序移植到 Android 驱动的设备以及智能手机和平板电脑上。为此，应使用 pgs4a（Pygame subset for Android）。

##### 主要特点：

- 不要求 OpenGL。
- 易于使用多核 CPU。
- 使用所有可用功能不需要 GUI。
- 支持广泛的平台和操作系统。
- 易于使用。
- 使用汇编代码和高级 C 代码来实现核心功能。

#### Bokeh

Bokeh 是 Python 编程语言的一个直观的可视化库，它允许在现代网络浏览器中以惊人且有意义的方式可视化数据。该数据可视化库有助于创建仪表板、数据应用程序和智能图表。
尽管提供了快速且美观的交互式图表开发，但 Bokeh 库通过其对流式或大型数据集的卓越洞察力扩展了其能力。

##### 主要特点：

- 可以轻松构建具有清晰标题的真实图表，无需复杂性。
- Bokeh 可视化可以有效地集成到两个最流行的 Python 框架中：Django 和 Flask。
- 能够创建令人惊叹且直观的数据可视化。支持多种语言绑定（Julia、Lua、Python 和 R）。

#### Asyncio

这个库被开发者用于使用 async/await 语法编写并发代码。在大多数情况下，asyncio 库适用于 IO 密集型和高级网络协议代码。

Asyncio 已被用于各种 Python 异步框架，这些框架提供数据库连接库、分布式任务队列、高性能网络和 Web 服务器等等。该库附带了多种高级和低级 API。

##### 主要特点：

- 通过使用传输（transport）来实现协议。
- 代码简单易懂。
- 有助于生成多个事件循环。

### 7.3 Python 数据科学框架

Python 框架为开发者提供了极大的便利，因为它们被认为是节省时间的必要工具。它们允许软件工程师通过提供现成的应用程序开发结构以及减少代码数量来更快地交付产品。

框架使开发者能够快速响应应用程序的开发。它们还允许软件工程师减少所使用的代码数量。

#### Python 框架的类型

##### 全栈框架

全栈框架为开发者提供了一站式解决方案的便利。如下所示：

- Django
- Pyramid
- Turbo gears
- Web2py
- Cubicweb
- Giotto
- Pylon

###### Django

Django 是最出色和最灵活的 Python 框架之一。这个全栈、开源的框架专注于减少 Web 应用程序的开发时间。它通过一个开源系统来实现这一点。该系统不断发布新的模块和代码来简化流程。

Django 具有多个模块，可以访问外部库的功能。它是一个非常流行的框架，因为它拥有大量的功能。程序员倾向于在他们的程序中使用这个框架，因为它确实很有帮助。他们希望在程序员专家中推广它，以改进其开源库的创新和访问。

##### 主要特点：

- 大量现成的库。
- 为 Web 服务器提供支持和帮助。
- 允许强制性的 URL 路由。

###### TurboGears

这个框架也是开源的，旨在使 Web 应用程序开发过程更加顺畅和快速。

该框架基于 Ruby on Rails，并使用模型-视图-控制器（MVC）模式构建。它使开发者能够跨平台重用业务组件并减少编写的代码量。

开发者希望在未来发布一个“微框架”版本，它将作为一个微型框架。这个精简版本将使专家能够快速构建简单的应用程序，并节省时间和金钱。

##### 主要特点：

- 函数装饰器：所有功能都已实现。
- 具有命令行。
- 与 MochiKit JavaScript 库集成。
- 支持多数据库。
- MVC 风格的架构。

###### Pyramid

Pyramid 是一个超灵活、轻量级的 Python 框架。开发者通常使用 Pyramid 来快速启动基本的 Web 应用程序。

Pyramid 的宣传意味着该框架是“从小处着手，扩展到大型，保持完整”的框架。它按照控制原则运作，这使其成为经验丰富的开发者的绝佳选择。

##### 主要特点：

- 授权方面的灵活性。
- 为函数提供装饰器。
- 内置渲染器可用。

###### CubicWeb

CubicWeb 由 Logilab 设计和生成，是一个免费使用的、语义的、开源的、基于 Python 的 Web 框架。基于数据模型，CubicWeb 需要定义相同的数据模型才能建立一个功能性的应用程序。

与其他使用独立视图和模型的流行 Python 框架不同；CubicWeb 使用“立方体”（cubes）。然后，借助数据库、Web 服务器和一些配置文件，将多个立方体组合起来创建一个应用程序。

##### 主要特点：

- 支持 OWL（Web Ontology Language）和 RDF（Resource Description Framework）。
- 组件可重用。
- 安全工作流程。
- 使用 RQL（关系查询语言）简化与数据相关的查询。
- 支持多种数据库。

##### Giotto

鉴于模型-视图-控制器设计模式，Giotto 是一个面向 Python 的应用系统。为了允许网站设计师、Web 工程师和系统管理员独立工作，Giotto 将模型、视图和控制器组件进行了分离。Giotto 包含控制器模块，使用户能够通过 Web、IRC（互联网中继聊天）和命令行创建应用程序。

##### 主要特性：

-   自动 URL 路由。
-   通过 SQLAlchemy 实现数据库稳定性。
-   代码极其简洁。
-   功能性的 CRUD 设计。
-   通用的模型和视图。
-   内置缓存，支持 Memcache 和 Redis（提供 API 以扩展对其他引擎的支持）。
-   使用 Jinja2 作为 HTML 模板引擎（提供 API 以支持其他模板引擎）。

##### Arch

Pythons Framework 是一个开源的、基于 Python 的框架，专注于应用程序的快速开发。该框架的设计融合了包括 Perl、Python 和 Ruby 在内的一些语言的最佳特性和优点。它目前仍处于支持模式。一些开发者仍然使用 Pylons 框架，因为它能够为 Web 开发提供一个非常灵活的结构。为了提高可重用性，这个全栈框架使用了 WSGI（Web 服务器网关接口）。

##### 主要特性：

-   HTML 表单验证与生成。
-   路由。
-   基于文本的模板。
-   URL 分发。
-   基于通过 WebHelpers 设置的 Routes 进行 URL 映射。

##### 微框架

微框架不提供额外的功能和特性。例如，数据库抽象层、表单验证以及特定的工具和库。使用微框架的开发者需要编写大量代码，并处理额外的需求，例如：

-   Flask
-   Bottle
-   Cherrypy
-   Dash
-   Falcon
-   Hug
-   Morepath
-   Pycnic

###### Flask

它允许开发者创建一个安全的 Web 应用程序基础，在此基础上可以使用任何所需的扩展。这个微框架与 Google App Engine 兼容。该微框架受 Sinatra Ruby 框架启发，需要 Jinja2 模板和 Werkzeug WSGI 工具包。Flask 因其轻量级和模块化结构而对用户非常灵活。

##### 主要特性：

-   内置快速调试器。
-   内置开发服务器。
-   Jinja2 模板。
-   支持连接任何 ORM。

###### Bottle

Bottle 为每个使用它的应用程序生成一个源文件。除了 Python 标准库外，Bottle 不需要创建小型 Web 应用程序所需的其他依赖。在使用 Bottle 的众多优点中，最主要的是它允许开发者接近硬件底层工作。除了构建简单的个人使用应用程序外，Bottle 非常适合学习 Web 框架的组织结构和进行原型设计。

##### 主要特性：

-   支持第三方模板引擎和 WSGI/HTTP 服务器的适配器。
-   支持多种数据库的插件。
-   提供具有 URL 参数支持的请求分发路由。

###### CherryPy

CherryPy 是一个独特的开源、面向对象的 Python 框架。任何由 CherryPy 驱动的 Web 应用程序都是一个独立的 Python 应用程序，拥有自己的嵌入式多线程 Web 服务器，并且可以在任何支持 Python 的操作系统上运行。运行使用 CherryPy 创建的应用程序不需要 Apache 服务器。这个微框架允许开发者使用任何技术进行数据处理和模板渲染。

##### 主要特性：

-   提供大量开箱即用的工具，用于认证、持久化、编码、会话、静态内容等。
-   一个灵活的内置模块系统。
-   通过内置支持进行日志记录、性能分析和测试。
-   提供同时运行多个 HTTP 服务器的简便性。
-   拥有强大的配置系统。

###### Dash

Dash 是一个基于 Python 的开源框架，用于构建基于 Web 的交互式应用程序。该框架非常适合那些不熟悉 Web 开发机制的数据分析师。

##### 主要特性：

-   无需样板代码即可启动。
-   高度可定制。
-   包含插件支持。
-   提供一个简单的界面来绑定 UI 控件，包括下拉菜单、图表和滑块。
-   URL 映射（Dash 部署服务器）。

###### Falcon

Falcon 是一个在全球范围内广泛使用的 Python 框架。它是一个微框架，为有经验的 Python 程序员提供 HTTP 和 REST 模型。根据 Sanic 进行的基准测试，Falcon 可以比所有其他微框架处理更多的请求。这个 Python 框架旨在实现 100% 的代码覆盖率。Falcon 被 LinkedIn、OpenStack 和 RackSpace 等大型公司使用。

##### 主要特性：

-   一个可扩展的、极其精简的代码库。
-   通过中间件组件和钩子实现 DRY（不要重复自己）的请求调度。
-   通过 Cython 支持获得额外的速度提升。
-   通过 WSGI 辅助工具和模拟对象进行单元测试。

###### Hug

Hug 旨在帮助 Python 开发者构建 API。这个 Python 框架通过多种方式提供不同的接口，从而简化了 API 开发。它被标记为 Python 3 最快的 Web 框架。无论你是在本地开发、通过 HTTP 开发还是使用 CLI，Hug 都能让你快速高效地完成应用程序开发。为了将性能提升到更高水平，Hug 仅在需要时消耗资源，并使用 Cython 进行编译。

###### MorePath

它被标记为“超能力 Python Web 框架”。MorePath 保证最小的配置开销。它专门设计用于处理大多数典型用例并尽快运行，包括将常见的 Python 数据结构实例化为 RESTful Web 服务。这个微框架 MorePath 是一个真正灵活的、模型驱动的 Web 框架。

##### 主要特性：

-   所有视图都是通用的。
-   附带创建 RESTful Web 服务所需的所有基本工具。
-   创建通用界面就像子类化一样简单。
-   通过一个简单、清晰且通用的扩展和覆盖机制进行扩展。
-   灵活、简单且强大的授权机制。

###### Pycnic

Pycnic 是一个面向对象的微框架，被认为是构建基于 JSON 的 API 最快的框架。这个小巧、独立且为基于 JSON 的 API 优化的系统可以在大型框架中占据一席之地。由于 Pycnic 仅创建 Web API，因此它的占用空间极小，因此速度很快。

##### 主要特性：

-   内置错误处理。
-   能够处理基于 JSON 的请求。
-   处理路由。

##### 3. 异步框架

异步框架是一种微框架，允许处理大量并发连接。通常，为 Python 创建的异步框架利用该编程语言的 asyncio 库。

-   Sanic
-   Tornado
-   Growler

###### Tornado

Tornado 是一个开源的 Python 系统和一个异步网络库。它具有多个专注于身份验证和授权过程的功能。在解决 C10k 问题（旨在处理同时 1 万个连接）时，这个独特的框架使用了非阻塞网络 I/O。这个 Python 框架最初是为一个名为 FriendFeed 的公司创建的，该公司于 2009 年被 Facebook 收购。Tornado 被认为是构建需要高性能和数千个并发用户的应用程序的理想工具。

##### 主要特性：

-   允许实施第三方身份验证和授权方案。
-   提供高质量的输出。
-   实时服务。
-   支持翻译和本地化。
-   用户身份验证支持。
-   拥有 Web 模板功能。

###### Growler

受 NodeJS 和 Express/Connect 框架的启发，Growler 是一个基于 Python asyncio 库构建的微 Web 框架。与其他常见的 Python 框架不同，Growler 中的请求不是在框架中处理的。它是 Python 框架中高效快速实现

###### 主要特性

- 易于使用，便于监控程序流程
- 支持开源包
- 代码语法简洁，因为它使用了装饰器

###### AIOHTTP

它是一个主流的Python框架，具有独特功能：异步和等待。它使用asyncio库，因此被称为异步框架。它既是服务器框架也是客户端框架。

###### 主要特性

- 允许高效构建视图
- 支持中间件
- 可插拔路由
- 最佳信号机制

## 第8章：Python解释器、编译器、集成开发环境和文本编辑器

Python解释器、编译器、集成开发环境和文本编辑器在Python编程中扮演着不可或缺的角色。它在执行主要复杂计算方面有多种应用，且方法非常简化。

### 8.1 Python解释器

在Python中，许多解释器协同工作，以对齐、操作和优化编程代码。Python以不同方式被应用和执行。Python编程借助大量解释器来完成。这种高级编程语言非常易于理解和执行。

它被描述为一个执行以代码形式编写的指令的程序。执行是直接进行的，因此可以说无需将指令放入任何编程软件中。

以下是Python编程语言中使用的最佳解释器列表：

#### 解释器 - CPython：

它支持最高到Python 3.7版本。CPython是Python语言中常见的可用解释器。它为许多软件提供了外部能力。
CPython可以被称为编译器。

它对所有平台都非常支持，并为所有用户提供流畅的体验。这个解释器因其对软件工程师、专业人士和计算机语言专家的高需求而闻名。

#### 解释器 - IronPython

IronPython是Python语言中使用最广泛的解释器之一。它由Jim Hugunin创建，并负责将其升级到2006年发布的1.0版本。1.0版本之后，它一直由Microsoft维护。IronPython具有众多功能，其中最突出的是它完全用C语言编写。大部分代码是借助用Python编写的代码生成器自动生成的。
IronPython解释器与两个库有关联：Python和.NET框架。它拥有直接将其与Visual Studio连接的工具。IronPython的这一特性非常独特，因此它深受程序开发者的青睐，因为它也提供了Visual Studio的实用性。Python的控制台也非常交互式。此外，它还允许以动态方式解释其他语言。

#### 解释器 - Jython

Jython是一个以前被称为JPython的解释器。Jython在Java平台上实现。Jython是在1990年代末开发的，旨在用Java替代C以提升性能。Jython具有出色的规格和功能。它具有动态和静态编译功能，允许软件工程师执行多项任务。Jython中的程序使用Java脚本和模块，而不是使用Python的模块。
Jython的另一个显著特点是它将Python数据库与Java虚拟机连接起来。

Jython允许用户导入任何Java类，就像Python模块一样。开发者可以先用Java编写代码，然后将其转换为Python。由于这种能力，它被认为是全球开发者的首选之一。

#### 解释器 - PyPy

PyPy速度非常快，被用作Python语言的替代品。它创建于2002年。其主要特点是它在执行和显示方面与CPython密切相关。Python的最新版本比CPython更快。一个主要原因是CPython仅充当解释器，而PyPy也可以用作编译器。它比CPython更灵活、更多样化、更高效，并且支持Python语言以及其他语言的许多代码。PyPy还支持动态语言。因此，它是所有程序员的最爱。

#### 解释器 - Stackless Python

Stackless Python是另一种高效的解释器类型。它于1998年发布。它支持最高到Python 3.7版本。它避免使用C堆栈。Stackless Python有一个主要特性是微线程。该特性允许避免与标准操作系统线程相关的开销负担。Stackless Python协助通信通道和例行任务调度。Stackless Python用于游戏编程。各种Python库也使用它。大多数Stackless Python的功能也与PyPy相似。

### 8.2 Python中的编译器

编译器是一种代码翻译软件，它将代码从一种编程语言转换为另一种。Python中有许多编译器具有特定的语言转换系统。它们用于通过格式化、对齐和代码纠正使程序可执行。

CPython编译器是最好的编译器之一，得到了程序员和IT行业官员的认可。

#### 一些其他优秀的Python编译器

##### Brython编译器

Python有多种代码编译器，但Brython是最好的编译器之一，它将用Python编写的代码转换为JavaScript语言。这个非凡的编译器具有独特的能力，可以转换代码并充当编辑器以快速实现结果。

此外，它还为属于CPython的几个模块提供支持。它对许多其他语言及其新版本也非常支持。

它用于客户端Web编程。Brython是Browser Python的缩写。它展示了广泛的功能，从创建简单的文档元素到进行3D导航。Python编译器更倾向于在Firefox而不是Google Chrome中运行。Brython为所有现代浏览器提供支持，并且适用于所有网络浏览器。

根据Brython的创建者和首席开发者Pierre Quentel的官方博客，Brython比Pypy.js和Skulpt快得多。在某些情况下，Python编译器甚至比Python参考实现（例如CPython）还要快得多。

Brython支持Python 3的大部分语法，例如注解、生成器和导入。此外，它还为属于CPython发行版的几个模块提供支持，并附带与DOM元素和事件交互的库。

##### Nuitka编译器

Nuitka是另一个Python编译器，它接受用Python语言编写的代码作为输入，并将其转换为C语言来执行。Nuitka编译器可用于许多操作系统和平台。它是一个更新的编译器，对Windows、Mac和其他操作系统非常友好。

即使你的机器上没有运行Python，也可以使用Nuitka来创建独立项目。

Nuitka完全用Python编写，允许使用不同的Python库和扩展模块。Nuitka也可与Anaconda一起使用，适合那些倾向于使用它来创建涉及数据科学和人工智能项目的人。

##### PyJS编译器

PyJS编译器是一种不同类型的Python编译器。编程领域的专业人士主要使用它。它将用Python编写的代码转换为javascript。它特别用于在网络浏览器中运行代码。

PyJS提供运行时支持，因此推荐用于基于Web的程序。对于那些希望编写Python代码并在网络浏览器中执行的人来说，PyJS是首选之一。PyJS编译器将Python代码解释为等效的JavaScript代码，以便它可以在网络浏览器内执行。

PyJS的一个重要部分是它附带一个AJAX框架，该框架填补了不同网络浏览器中JS和DOM支持之间的空白。

可以使用PyJS Desktop模块将Python Web应用程序源代码作为独立桌面应用程序（在Python下运行）运行。有趣的是，一些Unix系统预装了PyJS和PyJS Desktop版本。

尽管Python和JavaScript之间存在差异，但大多数数据类型在这两种流行的编程语言中是相同的。使用PyJS时，部分Python数据类型会转换为自定义对象，例如列表。

PyJS是一个轻量级应用程序。此外，它可以直接从网络浏览器使用，并允许从网络浏览器执行程序。PyJS编译器为运行时错误提供运行时支持。因为可以将Python代码嵌入到JS代码中。JS工程师可以使用PyJS在纯粹的面向对象范式中设计和创建应用程序。

##### Shed Skin编译器

它将静态生成的Python代码转换为等效的、纯粹的C++程序。Shed Skin不支持一些常见功能，例如使用嵌套函数和定义接受可变参数的函数。很少有库与此编译器一起使用。

Shed Skin用于将Python中静态编写的代码简化为C/C++语言的修改代码，但有一些限制。使用Shed Skin是有益的，因为它关乎基本的显示支持。这主要是因为Python编译器重新实现了内置数据。

#### Skulpt 编译器

Skulpt 支持在程序中使用 Python 及其模块。该编译器直接在网页浏览器中运行编写的代码，使代码在运行时更具可执行性。Skulpt 编译器也可集成到现有的博客或网站页面中。SKULPT 代码同样可用于 HTML 中。Skulpt 以 JavaScript 编写，并在 MIT 许可证下提供，它提供了一个真实的场景，其中收集的代码在 JS 架构中执行。

由于 Skulpt 是 Python 的程序内使用，因此在网页浏览器中运行 Python 不需要额外的准备、模块或服务器端支持。任何在 Skulpt 中编写的 Python 代码都直接在网页浏览器中执行。

对于希望创建 Web 应用程序的工程师来说，Skulpt 是一个不错的选择，它允许用户在网页浏览器内运行 Python 程序，同时保持后端服务器的安全。这个流行的 Python 编译器也可以轻松嵌入到现有的博客或网站页面中。

对于自定义集成，可以将 Skulpt 代码添加到 HTML 中。你也可以指示 Skulpt 如何导入你独特的自定义模块，以获得更多的控制权。尽管 Skulpt 将 Python 代码转换为 JS 代码，但它并不促进运行此代码。

#### WinPython 编译器

WinPython 是为 Windows 操作系统制作的。其早期版本存在许多错误，并且它们不是为 Windows 操作系统精心设计的编译器。WinPython 作为对该问题的回应而诞生。尽管当前版本的 CPython 在 Windows 操作系统上表现得相当稳定，但它具有一些独特的特性。它是 Python 的免费发行版；你需要下载并解压它即可开始使用。它预先打包了可能最流行的机器学习和数据科学 Python 库。

### 8.3 Python IDE

IDE（集成开发环境）用于软件开发，并包含一些专门为软件开发设计的工具。这些工具通常包括：

- 一个旨在处理代码的编辑器（例如，具有语法高亮和自动完成功能）
- 构建、执行和调试工具
- 一些源代码控制

大多数 IDE 支持多种编程语言，并包含更多功能。因此，它们可能体积庞大，需要一些时间来下载和安装。你可能还需要高级知识才能正确使用它们。

相反，一个专用的代码编辑器可以像文本编辑器一样简单，具有语法高亮和代码格式化功能。大多数优秀的代码编辑器都可以执行代码和控制调试器。最好的一些还能与源代码控制系统协作。与 IDE 相比，一个好的专用代码编辑器通常更小、更快。

集成开发环境（简称 IDE）被定义为一种编码工具，有助于在软件开发生命周期（SDLC）中自动化编辑、构建、测试等过程，它为开发人员运行、编写和调试代码提供了便利。

一些 Python IDE 包括：

- PyCharm
- Spyder
- PyDev
- Atom
- Wing
- Jupyter Notebook
- Thonny
- Microsoft Visual Studio
- Eric Python

#### PyCharm IDE

一个跨平台的 PyCharm IDE——集成开发环境，专门为 Python 设计。它在全球范围内使用，提供付费版本和免费开源版本。PyCharm 是一个功能齐全的 IDE，具有独特的功能，如自动代码补全、快速项目导航、快速错误检查和修复、远程开发支持和数据库连接。

##### 主要特性：

- 提供高效的代码导航
- 突出显示错误
- 有效的调试。

#### Spyder IDE

它最适合数据科学家，因为它是一个开源 IDE。Spyder 的全称是科学 Python 开发环境。它支持 Linux、Windows 和 macOS X。Spyder 随 Anaconda 包管理器发行版一起提供，因此根据你的设置，你的机器上可能已经有了它。

Spyder 的有趣之处在于其目标受众是使用 Python 的数据科学家。例如，Spyder 与标准的 Python 数据科学库（如 SciPy、NumPy 和 Matplotlib）集成良好。

Spyder 包含了你可能期望的大多数“基本 IDE 功能”。例如，一个具有强大语法高亮、Python 代码补全功能的代码编辑器，甚至还有一个集成的文档程序。

我在其他 Python 编辑环境中没有看到的一个独特功能是 Spyder 的“变量浏览器”，它允许你使用基于表格的格式直接在 IDE 中显示数据。就个人而言，我通常不需要这个；但它看起来很棒。如果你经常使用 Python 进行数据科学工作，你可能会爱上这个独特的功能。IPython/Jupyter 集成也很不错。

总的来说，我认为 Spyder 比其他 IDE 更基础。我更愿意将其视为一个特定用途的工具，而不是我每天使用的主要编辑环境。这个 Python IDE 的优点在于它可在 Windows、macOS 和 Linux 上使用，并且是一个完全开源的程序。

##### 主要特性：

- 合适的语法质量
- 集成了 IPython

#### PyDev IDE

它是需求量最大的 Python IDE。对于 Python 开发者来说，它是一个功能齐全的 IDE。Pydev 具有集成了 Django、自动代码补全、智能缩进和块缩进的功能。

Eclipse 可用于 Linux、Windows 和 OS X，是 Java 开发的公认开源 IDE。它拥有一个充满活力的扩展和附加组件市场，这使得 Eclipse 对广泛的开发活动非常有用。

其中一个扩展是 PyDev，它支持 Python 调试、代码补全和交互式 Python 支持。将 PyDev 安装到 Eclipse 中很简单：从 Eclipse 中，选择 Help，Eclipse Marketplace，然后搜索 PyDev。点击 Install 并重启 Eclipse。

缺点：如果你刚开始使用 Python，或者刚开始进行软件开发，Eclipse 可能会显得有些复杂。

##### 主要特性：

- 代码检查和验证。
- 包含 PyLint 集成、远程调试器、单元测试集成。

#### Atom IDE

它是 GitHub 制作的最受欢迎的 IDE。它是开源且跨平台的。首先，下载 IDE 的软件包。当你在机器上配置好软件后，就可以开始编码以启动项目。教程会逐步向你介绍所有功能。集成开发环境允许你在软件之间开始高度集成的工作。教程还会向你介绍 Python 的主机软件。然而，Jupyter Notebook 并不是实际项目的最佳选择。你应该使用一个代码编辑器。

Atom 被强烈推荐用于多平台代码管理以及在实时程序中有效编辑代码。

其设计者认为它是一个安全性较低的工具。Atom 允许用户安装第三方包和主题来自定义功能。然而，Atom 对于数据科学非常有用，允许你使用高级编程语言进行工作。

##### 主要特性：

- 它在运行时窗口中显示结果。
- 它有一个模块“Markdown Preview Plus”。

#### Wing IDE

此版本是免费的。专业版附带 30 天的开发者试用期。它具有多个功能，包括自动补全、语法高亮、缩进等。

它通过加载的软件数据系统评估数据，或通过在编辑器中悬停在图标上来评估数据。它彻底检查文件，生成结果。

##### 限制性断点

限制性断点和忽略包含的断点在程序中被使用，并且经常在同一程序中重复使用，以限制和解决影响特定软件的错误。当出现某些不确定情况时，它也会自动停止。此外，它是一个运行快速的重要调试器。就当前的调试堆栈框架而言，它具有多用途模块。

##### 主要特点：

- 可定制，并且可以拥有扩展功能。
- 它支持远程开发、测试驱动开发以及单元测试。

#### Jupyter Notebook IDE

Jupyter 是基于服务器-客户端架构创建的，允许你创建和控制笔记本文件。Jupyter Notebook 于 2014 年从 IPython 衍生而来。它是一个基于服务器-客户端架构的 Web 应用程序，允许你创建和控制笔记本文档——或者简称为“草稿本”。

你应该试一试，因为 Jupyter Notebook 为你提供了一个易于使用、交互式的数据科学环境，它跨越多种编程语言，不仅仅是一个 IDE。它非常适合那些刚刚开始接触数据科学的人！

**主要特点** Jupyter Notebook 允许你添加从图片到视频的 HTML 部分。借助 Jupyter，你可以轻松查看和编辑你的代码，以制作引人入胜的演示文稿。例如，你可以使用数据可视化库，如 Matplotlib 和 Seaborn，并在与代码相同的文档中展示你的图表。此外，你可以将你的最终作品导出为 PDF 和 HTML 文件，或者将其导出为 .py 文件。同样，你也可以从你的草稿本创建博客和演示文稿。

Jupyter Notebook 应该是任何 Python 数据科学家工具箱中的基本组成部分。它非常适合原型设计和共享带有可视化的笔记本。

##### 主要特点：

- Jupyter notebooks 具有支持 markdown 的功能。
- 代码可以轻松生成和更改。
- 非常适合数据科学领域的初学者。

#### Thonny IDE

如果你想学习和教授编程语言，那么这个 IDE 是另一种方式。Thonny 主要被初学者使用，并且被认为是易于理解的 IDE。它是 Python 数据科学社区中流行的开发环境。

##### 主要特点：

- 调试简单直接。
- 它包含自动代码完成功能以及错误高亮显示功能。

#### Microsoft Visual Studio IDE

它最适合改进和调试 Web 活动。它是一个开源代码生成器，可供全球所有程序员使用。

##### 主要特点：

- 它允许在 Visual Studio 中进行 Python 编码，这是该 IDE 的一个独特功能。
- 它提供付费版本和免费版本。

#### 为什么需要 IDE 和代码编辑器？

为什么你需要 IDE 或代码编辑器？你总是可以在命令行终端上输入命令并执行你的程序，无论是 R 还是 Python。然而，对于大型软件项目来说，这样做可能会相当令人沮丧——特别是如果你不习惯命令行解释器应用程序。使用 IDE 或一个好的代码编辑器可以使编码更简单、更有趣。它们是允许你编写、测试和调试代码的编码工具。IDE 和代码编辑器是快速工作的最佳选择。它们可以宽容地处理代码，并包含代码自动完成、语法高亮和调试工具。

### 8.4 Python 文本编辑器

#### Sublime Text

Sublime 文本编辑器功能齐全。它是一个用 C++ 语言编写的编辑程序软件，也用于 Python。它的更新版本支持多种语言。Jon Skinner 创建了它，并于 2007 年将其推向市场。为了制作这个产品，他遵循了三个原则：

- 简洁、远程界面：我们应该能够优先考虑内容并避免使用多个工具。
- 内容不会被窗口遮挡。
- 使用所有可用的合理空间：通过全屏使用，它使得编辑变得容易。

这个文本编辑器作为 Python IDE 的一部分，具有任何通用编辑器软件的所有基本功能。它提供对格式化工具的轻松访问，并自动尝试重构文本以允许流程顺利完成。

##### 主要特点：

- 快速且错误少。
- 可以打开巨大的文件。
- 支持多种编程语言。

#### Vim 文本编辑器

Vim 文本编辑器是 Python 的流行编辑工具。它由 Bram Moolenaar 于 1991 年开发。此编辑器用于重构和重新设计文本文件。Vim 与其他文本编辑器的不同之处在于其模块化的操作策略。它具有多种模式来操作文本。它是一个免费、高需求的编程软件，并且可以通过添加扩展或更改其配置文件来进行定制。换句话说，这意味着你可以无需太多修改即可使用它。Vim 有三种主要模式：插入模式、普通或命令模式以及命令行模式。

##### 主要特点：

- 软件功能丰富，并在网络连接方面提供出色的用户体验。
- 可以通过 Vim 文本编辑器快速完成操作系统中文件位置的转换。

#### GNU/Emacs 文本编辑器

这是一个高度推荐的 GNU/Emacs 文本编辑器，由 Richard Stallman 开发。它在编程专业人士中流行了近 20 年。该程序的所有者使其对所有用户免费。编辑宏 - Emacs 是文本编辑器家族中的独特成员。此软件有助于 Python 编程获得高科技功能。GNU Emacs 使用独特的自定义内容来推进多种编程语言。

此编辑器的 Elpy 扩展具有许多吸引人的功能，包括用于分隔文件部分的语法，以及文本之间的空格以在文档中实现强大的格式化。

##### 主要特点：

- 免费且可移植的编程。
- 自动扩展文件结构所需的部分。
- 支持 24 位颜色的多操作系统。

## 第 9 章：Python 与其他语言的比较

Python 可以与其他高级编程语言进行比较。与其他语言相比，Python 在功能、方法、库和用户友好性方面更胜一筹。这种语言拥有专业的模块、框架和解释器，这使其在软件行业和 IT 专业人士中越来越受欢迎。这些比较侧重于编程代码的可信度和其他重要因素。让我们详细讨论 Python 与其他编程语言的比较。

### 9.1 Python 与 Java 的比较

Java 程序比 Python 程序更快。Python 作为一种“高级”语言得到了极大的改进，而 Java 更适合被描述为低级执行语言。事实上，两者结合在一起是一个绝佳的组合。可以在 Java 中生成不同的模块并连接起来形成 Python 中的实现。Python 可以用于建模部分，直到它们的结构可以在 Java 实现中“固化”。用 Java 编写的 Python 程序被认为是半开发的，这允许从 Java 调用 Python 代码，反之亦然。在这种实现中，Python 源代码被转换为 Java 字节码（借助运行时库来支持 Python 的动态语义）。

Java 是一种严格类型的语言，这意味着变量名必须明确声明。相比之下，我们有一个更动态类型的 Python，不需要声明。关于编程语言中的动态和类型生成存在许多问题。然而，有一点应该注意：Python 是一种灵活的语言，具有简单的语法，这使其成为编写脚本和快速开发不同领域应用程序的绝佳选择。

Java 允许你创建跨平台应用程序，而 Python 与几乎所有现代操作系统兼容。在入门方面，与 Python 相比，Java 对初学者来说过于复杂。此外，Python 的代码可读性更好。当你需要你的代码可以在任何地方执行时，那么选择 Java。Java 的另一个优点是它允许你创建基于结构的应用程序，而 Python 不能。

Java 比 Python 复杂得多。当你没有任何技术背景知识时，Java 不会很容易。另一方面，Java 是

### 9.2 Python 与 C# 的比较

就易用性而言，Python 最初被设计成类似英语的表述。其大量的表达方式并不难阅读，尤其是当你使用恰当的变量名时。此外，由于语法简单，不存在复杂的结构，例如语法分节、大量的修饰符、各种类 C 结构以及多种变量声明方式。所有这些都使得用 Python 编写的代码易于理解和学习。

与此同时，C# 由于语言继承的关系，包含了大量来自 C++ 和 Java 的特性，这些特性最初是以类 C 语法表达的。此外，C# 的语法结构要求在编写方法或继承类时必须遵循特定的规范，这又伴随着另一波修饰符的使用。同样不应忽视的是代码块，它们需要用花括号“包围”起来。Python 没有这些；它使用缩进，这也使得代码看起来整洁。

关于代码编程编写，可能值得提及的是，Python 所调用的程序是代码，它们只是可以被解释器有效执行的代码记录。你可以在任何编辑器中打开它们，进行操作，然后立即再次运行。此外，使用 Python 编写跨平台脚本要简单得多，这些脚本无需重新编译。

在 Python 编程语言中，我们可以设计所需的函数来让机器翻译代码，并且可以将此代码转移到其他平台或系统上执行。这种编程语言的跨平台特性是独一无二的。因此，它会将内容的大小从几 KB 增加到十几 MB。对于一次性使用来说并不方便。

因此，C# 需要 IDE 进行常规编程。作为 C# 的一个优点，当你在为 Windows 编写内容时，它对 Windows 系统的各个部分有可靠的支持。例如，有内置的工具用于处理库、WMI、网络等。此外，C# 允许你使用 WinForms，如果突然需要图形界面，这使得创建它变得极其简单。

关于 Python 或 C# 哪种语言更好，没有绝对正确的答案。Python 更容易学习；与 C# 相比，它有更多开源库可供学习。然而，C# 的标准库优于 Python，C# 功能更多，性能更高，并且发展非常迅速。

### 9.3 Python 与 Javascript 的比较

Python 的“基于对象”的子集通常与 JavaScript 相对应。像 JavaScript（而不像 Java）一样，Python 支持一种编程风格，即使用基本功能和变量而不参与类定义。然而，对于 JavaScript，总是需要类参与。另一方面，Python 支持通过真正的面向对象编程风格进行更高层次的抽象和更好的代码重用，其中类和继承扮演着关键角色。

### 9.4 Python 与 Perl 的比较

Python 和 Perl 起源于相似的基础（Unix 脚本，两者都早已超越了这一点），并且具有许多相同的功能，但它们有不同的视角。Perl 强调对常见应用任务的支持，例如通过内置的正则表达式、文件处理和报告生成功能。Python 强调对基本编程方法的支持，例如数据结构设计和面向对象编程，并通过提供丰富但不过于晦涩的文档来鼓励程序员编写可读（因此可维护）的代码。因此，Python 在其独特的应用领域中接近 Perl，有时甚至超越它；然而，Python 的真正本质远超 Perl 所声称的专长。

### 9.5 Python 与 Tcl 的比较

Tcl 与 Python 类似，既用作应用程序开发语言，也用作独立的编程语言。然而，Tcl 主要将所有数据存储为字符串，在数据结构方面较弱，并且执行常规代码的速度比 Python 慢得多。Tcl 还缺乏创建大型项目所需的特性，例如分层命名空间。因此，虽然一个使用 Tcl 的“典型”大型应用程序通常包含用 C 或 C++ 编写的、特定于该应用程序的 Tcl 扩展，但一个相关的 Python 应用程序通常可以用“完整的 Python 代码”编写。Tcl 的一个可取之处是 Tk 工具包，而 Python 已经将 Tk 的接口作为其标准 GUI 部件库。

### 9.6 Python 与 Smalltalk 的比较

Python 和 Smalltalk 之间最大的区别可能是 Python 更“标准”的语法结构，这使得软件专家更容易上手。像 Smalltalk 一样，Python 具有动态类型，这增加了这种编程语言的使用和功能。然而，Python 区分内置对象类型数据和用户定义的类。而 Smalltalk 的标准库数据类型则更加精炼。

Python 的库有更多处理互联网和 WWW 内容的功能，例如电子邮件、HTML 和 FTP。

Python 可以将标准模块和用户模块存储在单独的文件中，这些文件可以被优化或分发到系统之外。将图形用户界面（GUI）附加到 Python 程序有多种选择，而 Smalltalk 缺乏这一特性。

### 9.7 Python 与 C++ 的比较

Python 和 C++ 是用于开发高级项目的编程语言。Python 和 C++ 语言在许多方面彼此不同。C++ 起源于 C 语言，具有多种范式，并提供了多种内置组件用于创建程序，而 Python 类似于英语，语法极其简单。

Python 是一种通用的高级编程语言。在 Python 中编写代码时，变量可以直接使用而无需声明。在 C++ 中，需要在每个要执行代码的操作系统上分别编译程序，而 Python 具有允许用户以小段运行程序的框架。

Python 提供了“在任何平台上编写和运行”的能力，使其能够在所有操作系统上运行。C++ 容易发生内存泄漏，因为它不提供单独的执行选项，并且大量使用指针。

Python 具有内置的垃圾回收和动态内存分配过程，能够高效地使用内存。

C++ 如今通常用于硬件设计。它首先在 C++ 中描述，然后进行分析、结构约束，并旨在构建一个寄存器传输级硬件描述语言。

Python 用作脚本语言，现在也用于非脚本目的。同样，借助一些内置函数，Python 可以创建独立的可执行应用程序。

### 9.8 Python 与 Common Lisp 和 Scheme 的比较

Common Lisp 和 Scheme 在动态语义上与 Python 接近。Python 具有类似 Lisp 的逻辑能力。它们的程序可以具有无限的逻辑条件来执行特定的长时间任务。Common Lisp 和 Scheme 在其编码方案中有一些复杂的变体，只有程序员才能理解。相比之下，Python 具有简单、易于理解和直接的编码方式来处理每一行代码。

### 9.9 Python 与 Golang 的比较

Golang 是一种非常灵活的语言，就像 Python 一样。这两种语言都不需要过多的教程，并且易于理解和执行。Golang 也被称为 Go 语言，由 Google 于 2009 年开发。

Python 支持多种编程范式，并拥有庞大的标准库；范式包括面向对象、基本、函数式和过程式。

Go 支持多范式，如过程式、函数式和并发。其语法通常源自 C；但它具有流畅的语法结构，需要更少的努力。

据观察，Python 和 'Go' 有很多不同之处。例如，Golang 不使用 `try-except` 特性，而是允许函数同时返回问题和结果。因此，在使用函数之前，需要检查它是否不会返回错误。Python 主要用于 Web 应用程序，而 Golang 的主要焦点是成为系统语言。然而，Go 也用于一些 Web 应用程序。Python 没有内存管理，但 Golang 提供了高效的内存管理。Python 没有并发机制，而 Golang 则具有内置的并发机制。

在安全性方面，Python 是一种强类型语言，经过编译，因此增加了一层额外的安全性，而 Go 也不差，因为每个变量都必须有一个与之关联的类型。这意味着设计者不能忽略细节，否则会导致错误。

Python 比 Golang 拥有更多的库。Python 比 Golang 更简洁。Python 是基本编程的最佳选择，因为用它编写复杂函数会变得困难。然而，在复杂编程方面，Golang 比 Python 好得多。

不仅如此，还存在一个显著的差异。Python是一种动态类型语言，而Go则不是。

这一事实背后的主要原因是，Python开发者可以轻松地理解Golang，不会遇到任何问题。

1. Python注重简洁明了的语法，而Go纯净的语法也恰当地导向了高度的清晰性。
2. Go的静态组合符合Python中“表达优于理解”的原则。

因此可以说，Python是全球软件工程师和开发者的最佳选择。但由于Python是动态类型语言，其性能因静态类型的独特性而低于Golang。因此，最好同时使用这两种语言。编码时优先使用Golang，其他情况则使用Python。

### Python 与 Node.js

必须记住，Node.js并非像Python那样的编程语言，而是一个JavaScript运行时环境。
因此，在Node.js中编写代码意味着你在前端和后端使用相同的语言。

#### Python 相对于 Node.js 的优势

在更高级的层面上，对于Node.js经验较少的开发者来说，JavaScript可能难以理解。他们可能会犯一些非常基础的错误，从而阻碍开发进程。
Python则不存在这种情况，因为它对经验较少的开发者来说更易于使用。他们所犯的错误对开发的负面影响也较小。

##### 较低的入门门槛

诸如Django之类的框架非常实用，能提升代码质量并加速编写过程。

##### 更广泛的应用

Node.js主要用于Web领域，而Python的应用范围则要广泛得多。
Python的通用性和灵活性是其成为数据科学等热门技术理想选择的主要原因之一。

##### 更好的使用体验

JavaScript运行时环境和框架对语言的实现方式各不相同；Node.js也不例外。坦率地说，JavaScript的生态系统有点混乱——不过，远没有过去那么糟糕。
Python没有这个问题，这就是为什么它更直接、更易于使用。它也使得编写代码更快，尽管Node.js本身并不慢。

如果你想使用Node.js，了解JavaScript至关重要，因为你在前端和后端处理的是同一种语言。

##### 更少固执的生态系统

Node.js具有独特的特性，当开发者使用这种编程语言时，它会通过指示器引导他们“需要使用什么以及何时使用”。
它包含许多开发者需要理解的内置包。因此，随着编程库的发展，开发者必须将他们的技能提升到相应的水平。

##### 用JavaScript编写一切

借助Node.js，JavaScript可用于前端和后端编程，以获得最佳效果。它节省了大量时间，使用户的工作变得轻松。如今，IT专家尽可能多地使用这种语言来执行基于Web的编程任务。

##### 快速开发和庞大的社区

自2012年以来，Python因其出色的社区和支持而备受赞誉——这是理所当然的。凭借其大量的库和框架，通过调用所需的库或函数，它能实现快速的开发流程。
如今，JavaScript同样得到了良好的支持。它持续发展，没有任何停滞的迹象，并且始终位居行业中增长最快的语言前列。

#### Python 和 JavaScript 的发展历程

JavaScript经历了许多成长的阵痛。其代码在创建时曾多次被否定，其旧版本至今仍在造成类似的问题。
总的来说，Python在这方面占据优势。Python的文档和包容性都优于Node.js。在可靠性方面，Python一直领先于JavaScript。

##### 热门技术

JavaScript混乱的生态系统也使得Node.js对于依赖热门技术来说过于不稳定和不可预测。
由于JavaScript模式的关键问题，JavaScript技术过时得更快。这就是为什么Node.js对于新兴技术趋势来说是一个冒险的选择。
Python不存在这种风险，因为它逐步引入重大变更。凭借其一流的专家和库支持，该语言非常适合机器学习或数据科学等热门技术。

##### 执行和速度

Node.js可能难以同时执行大量任务。如果代码编写不佳，你的程序将表现不佳且运行缓慢。
Python也可能出现这种情况，但Django等Python框架能提供即时支持，帮助你的程序平稳运行。
这是Python让开发者生活更轻松的又一个例证。

你的程序质量至关重要——这是在为最终产品形态选择编程语言时需要考虑的主要因素。
Python在某些任务上表现更好，而Node.js在其他任务上表现更好。你的选择应完全取决于你的团队中是否有优秀的Python或JavaScript开发者。
如果你恰好拥有同时精通这两种编程语言的全栈开发者，那么这个论点就无效了；然而，这样的人才很难找到，所以你需要在开始之前确定你的编程策略。

### 9.10 Python 与 PHP

从开发角度来看，PHP是一种面向Web的语言。一个PHP应用程序更像是一堆专有内容，可能带有一个单独的语义部分。
Python是一种灵活的语言，也可应用于Web开发。基于Python的Web应用程序是一个完整的应用程序，加载到内存中，其内部状态从查询到请求都被保存。在Web应用程序中选择Python还是PHP，主要关注以下特性：

#### Python 与 PHP 在Web开发方面的比较

编程语言的模式和流行度在当今至关重要。一些用户和程序所有者希望在其项目中使用最流行和最受推崇的技术。由于PHP在Web应用程序编程中占据主导地位，并且在开发者社区中广泛使用，它被认为是实现高速应用程序的最佳选择。而Python也适用于Web应用程序，但这种编程语言的主要议程是数据科学。

##### 框架

Python拥有许多在全球范围内著名的实用库，例如Pandas、Numpy等。同样，也有高效的开源代码机制。PHP在代码质量和这种编程源中的创新添加系统方面有不同的方法。
Python有流行的框架，但最有用的是Django和Flask。在全球范围内，开发者正在使用这些框架来提高他们的工作效率。PHP语言不使用框架。相反，它专注于调用其他PHP社区构建的库。
一个既定的事实是，由于Python社区的发展，Python的框架很快就会发生变化。

## 第10章：Python的未来

### 10.1 Python日益增长的流行度

Python正在统治现代技术世界，由于其独特性，它已将C++、Java等其他语言远远甩在身后。Python凭借其巨大的实用性，拥有光明而充满希望的未来。Python经历了25年的持续修订，推出了改进和更新更好的版本，使其能够作为最快、最可靠的编程语言。Python提供了最佳质量，这就是为什么它吸引了每位开发者的目光。超过126,000个网站已经使用了Python。大量的预测分析决策系统已经使用Python开发了应用程序。它是当今和未来的语言。

#### Python开发者的概况

Python开发者与其语言和应用一样多样化。Python用户的年龄分布广泛，但大多数用户在20多岁，四分之一在30多岁。值得注意的是，近五分之一的Python用户年龄在20岁以下。这可以解释为，许多学生在学校和大学里使用Python，而且它是许多计算机程序员常见的第一门语言。
根据最近的调查，几乎65%的软件工程师正在转向Python语言作为职业。由于Python是一门简单易学的语言，许多新手正在采用这种高级语言，从数据科学这个新领域中谋生。这在当今是一种普遍做法，每位软件工程师都希望学习Python的库、方法和用法，以成为一名数据科学家。拥有不到两年专业经验的工程师中，有30%已经开始将Python作为他们的主要编程语言。

#### Python的普遍使用情况

大约五分之四的Python设计师表示这是他们的主要语言。其他研究也显示了将Python作为主要语言的Python工程师数量。在Stack Overflow的调查中，Python的受欢迎程度从2017年中的32%增长到该年底的38.8%。

#### Python与其他语言的结合使用

现在，所有开发者都在使用Python，而他们过去只专注于其他语言。

#### 使用Python进行数据科学的一些重要公司：

**谷歌**
谷歌被认为是最大的IT巨头，并从一开始就支持Python。谷歌在其网络爬虫中使用Python。

**脸书**
脸书热衷于在其生产工程部门使用Python。

**Instagram**
Instagram的工程团队在2016年透露，他们驱动的全球最大的Django Web框架部署完全使用Python编写。

**Netflix**
Netflix使用Python的方式与Spotify非常相似，依赖该语言在服务器端进行数据分析。

**Dropbox**
这个基于云的存储系统在其桌面客户端中使用Python。

### 10.2 Python在现代世界增长背后的因素

Python的增长正变得日益显著，并且每天都在改善。软件工程师和开发者因其多功能性和易用性而偏爱这种语言。其增长背后的其他各种因素如下：

**1. 良好的支持和社区**
编程语言经常面临支持问题。它们缺乏完整的文档来帮助程序员解决问题。Python没有这样的问题，并且得到了良好的支持。大量的教程和文档可用，以尽可能好的方式协助程序员。它拥有一个良好且活跃的社区，其功能是支持开发者。经验丰富的程序员帮助初学者，并营造了一种支持性的氛围。

**2. 易于编码和编写**
如果我们将Python与其他编程语言如Java、C或C++进行比较，Python拥有可读且直接的代码。编码以相对简单的方式表达，使初学者能够快速理解。

要学习高级Python编程，需要大量的时间和精力，但对于初学者来说，这是一项容易的任务。用户即使只是快速浏览，也能迅速识别代码的目的。

**3. Python是教育语言**
Python是一种易于使用的语言。它拥有函数、表达式、变量以及学生可以轻松理解和实践的所有其他元素。它是Raspberry Pi（一种PC结构化培训）的标准编程语言。大学在计算机科学以及数学专业中教授Python。此外，Matplotlib（一个著名的Python库）被用于各个级别的科目中，以表达复杂数据。Python也是Codecademy上发展最快的语言之一，因此在线学习并不困难。

**4. 易于编码和编写**
Python具有基本的编码和语法结构。与其他高级编程语言如Java、C或C++相比，Python拥有直接且可识别的代码。代码以简单的方式表达，即使新手软件工程师也能大部分理解。

**5. Python非常适合构建原型。**
Python不仅允许用户编写更少的代码，还提供了快速构建原型和想法的实用工具。头脑风暴或构思是Web开发的一个重要方面，但经常被忽视。能够思考可以更快运行的原型变得至关重要。

**6. 集成和执行速度快**
Python被认为是高级语言。在执行和集成方面，它是最快的语言，为程序员节省了大量时间。通过PyPy和Numba等项目，速度甚至进一步提高，使其成为日益发展的最快语言。

**7. Python拥有标准库**
Python包含库，消除了程序员编写代码的负担。这些库拥有大量内置函数和现成的代码。因此，可以轻松生成代码，而无需从头创建。

**8. 跨平台语言**
Python编程语言最突出的特点之一是它支持跨平台。它支持高效的操作系统，如Linux、Windows、Ubuntu等。

因此，人们可以毫无疑问地运行软件，而无需担心框架支持。它可以通过一个方便的组件轻松转换为该语言，使其易于使用。简而言之——在Mac上编写代码，然后在Windows上顺利运行。

**9. 提供大量工具**
它包含一个庞大的标准库集合，减少了编写代码或函数的工作量。Python中的库总是包含预先编写的代码。

一些工具如下：Tkinter（GUI开发）、文件格式、内置函数、自定义Python解释器、互联网协议和支持、模块等。这个广泛的集合增加了Python作为数据科学编程工具的实用性。

**10. Python是免费的**
Python是一种开源语言，可以免费使用。Guido van Rossum自创建以来一直管理Python。它是开源的，并且符合GPL标准。这种语言的创造者有一个愿景，即让全世界所有程序员都能免费使用它。然而，开源编程已经正式改变了世界。Python没有隐藏成本或可销售的模块，这使其成为所有人使用的理想工具。

### 10.3 与Python相关的职业机会

在这个一切都快速变化的强大现代世界中，Python的普及似乎从未停止。如今，Python认证非常受欢迎。它拥有许多库，有助于数据分析、处理和可视化。因此，它已成为最受青睐的语言，并被视为专业人士的“下一个大事件”和“必备技能”。

在众多编程语言中，Python已经超越了其他语言。随着其受欢迎程度的增加，与Python相关的职业机会也显著增长。许多IT公司正在寻找具有Python编程语言经验和技能的更多候选人。Python已被证明是软件工程师的最佳职业选择，现在正是时候——宜早不宜迟。

## 结论

Python是一种流行的面向对象语言，与数据科学高度兼容。在当今世界，许多公司正在通过使用Python编程语言来增强其数据管理系统，使其能够预测未来结果。Python包含最佳功能，包括广泛的功能集、库、表达式、数组模块、语句等。Python的使用不限于特定领域，如Web编程。因此，它被称为*多用途*编程语言。数百名数据科学家、顶级公司、软件工程师和会计公司都优先选择Python而非所有其他编程语言。这种高级编程语言正被用于各种应用程序，包括Web应用程序和游戏应用程序。数据管理领域正在快速发展，使得为大型企业设计预测模型成为可能。理解Python是数据科学职业所需的重要技能之一。这种高级编程语言已经发展成为一种数据分析工具。以下是简要历史：

- 2016年，它在Kaggle（数据科学竞赛的主要平台）上超越了R。
- 2017年，它在KDNuggets关于数据科学家最常用工具的年度调查中超越了R。
- 2018年，66%的数据科学家报告每天使用Python，使其成为数据科学家的核心工具。

专家预测，到2021年，对数据科学家的需求将增长35%。现在正是时候培养你在这门数据科学高度需求的编程语言上的技能，因为它将把你的职业生涯提升到一个新的水平。每个企业都需要高效的数据分析系统来获取数据、整理数据并将其转化为有用的信息。能够使用Python编程建立专业预测系统的数据科学家可以在每个企业中产生影响。在这个大数据时代，数据专业人士将成为全球所有企业最重要的人物。

## 参考文献

-   《Python数据科学基础》，2019年，“编程语言的用途”，检索自 https://www.javatpoint.com/
-   《编程与数据分析最佳实践》，2017年，“Python作为数据分析工具”，检索自 https://hackr.io/blog
-   《编程的语法与作用》，2018年，“易于学习的编程”，检索自 https://hackernoon.com/
-   《机器学习的重要性》，2019年，“数据科学的未来”，检索自 https://www.newgenapps.com/#1
-   《Python库与方法》，2018年，“Python命令下的数据机制”，检索自 https://www.probytes.net/blog/Python-future/
-   《如何编写Python函数》，2019年，“Python函数及其用途”，检索自 https://www.datacamp.com/
-   《精通Python主要数据库》，2019年，“Pandas作为主要库”，检索自 https://towardsdatascience.com/
-   《Python与其他高级语言的比较》，2018年，“Python作为高级数据科学语言”，检索自 https://worthwhile.com/insights/2016/07/19/django-Python-advantages/