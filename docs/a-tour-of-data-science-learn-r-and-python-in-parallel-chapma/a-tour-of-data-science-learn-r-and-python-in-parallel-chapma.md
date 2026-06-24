

数据科学系列

## 数据科学之旅

并行学习 R 与 Python

![](img/ac70bdd6844b373e8a31c6faa680d5fc_0_0.png)

张乃龙

CRC 出版社
泰勒-弗朗西斯集团
查普曼与霍尔图书

## 数据科学之旅

## 查普曼与霍尔/CRC 大数据系列

**系列编辑：** Sanjay Ranka

**数据科学之旅**
并行学习 R 与 Python
*张乃龙*

**大数据计算**
商业与技术管理者指南
*Vivek Kale*

**大数据管理与处理**
*Kuan-Ching Li, Hai Jiang, Albert Y. Zomaya*

**数据科学前沿**
*Matthias Dehmer, Frank Emmert-Streib*

**大数据高性能计算**
方法与应用
*Chao Wang*

**大数据分析**
有效规划的工具与技术
*Arun K. Somani, Ganesh Chandra Deka*

**智能数据**
计算与应用的前沿视角
*Kuan-Ching Li, Qingchen Zhang, Laurence T. Yang, Beniamino Di Martino*

**物联网与安全智能环境**
成功与陷阱
*Uttam Ghosh, Danda B. Rawat, Raja Datta, Al-Sakib Khan Pathan*

欲了解本系列更多信息，请访问：https://www.crcpress.com/Chapman--HallCRC-Big-Data-Series/book-series/CRCBIGDATSER

## 数据科学之旅

并行学习 R 与 Python

张乃龙

![](img/ac70bdd6844b373e8a31c6faa680d5fc_3_0.png)

CRC 出版社
泰勒-弗朗西斯集团
博卡拉顿 伦敦 纽约

CRC 出版社是
泰勒-弗朗西斯集团旗下品牌，一家 Informa 企业
查普曼与霍尔图书

第一版于 2021 年由 CRC 出版社出版
地址：6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

以及 CRC 出版社
地址：2 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

© 2021 Taylor & Francis Group, LLC

CRC 出版社是 Taylor & Francis Group, LLC 旗下品牌

我们已尽合理努力确保所发布数据和信息的可靠性，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尽力追溯本出版物中所有复制材料的版权持有者，若未获得以本形式出版的许可，特此向版权持有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在任何未来的重印中予以更正。

除美国版权法允许的情况外，未经出版商书面许可，不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或未来发明的，包括影印、缩微拍摄和录音）或任何信息存储或检索系统，对本书的任何部分进行重印、复制、传播或利用。

如需获得影印或以电子方式使用本作品材料的许可，请访问 www.copyright.com 或联系版权结算中心 (CCC)，地址：222 Rosewood Drive, Danvers, MA 01923, 978-750-8400。对于在 CCC 上不可用的作品，请联系 mpkbookspermissions@tandf.co.uk

*商标声明：* 产品或公司名称可能是商标或注册商标，仅用于识别和说明，无意侵权。

美国国会图书馆编目出版数据

名称：张乃龙，作者。
题名：数据科学之旅：并行学习 R 与 Python / 张乃龙。
描述：第一版。| Abingdon, Oxon ; Boca Raton, FL : CRC Press, 2021。| 系列：查普曼与霍尔/CRC 数据科学系列 | 包含参考文献和索引。
标识符：LCCN 2020025166 | ISBN 9780367895860 (平装) | ISBN 9780367897062 (精装) | ISBN 9781003020646 (电子书)
主题：LCSH: 数据挖掘。| R (计算机程序语言) | Python (计算机程序语言)
分类：LCC QA76.9.D343 Z458 2021 | DDC 006.3/12--dc23
LC 记录可在 https://lccn.loc.gov/2020025166 获取

ISBN: 9780367895860 (精装)

使用 Computer Modern 字体排版
由 Cenveo Publisher Services 制作

献给我的父母

![](img/ac70bdd6844b373e8a31c6faa680d5fc_6_0.png)

泰勒-弗朗西斯

泰勒-弗朗西斯集团

http://taylorandfrancis.com

## 目录

前言

- 0.1 关于读者背景的假设
- 0.2 本书概览

第 1 章 ■ R/Python 编程入门

- 1.1 计算器
- 1.2 变量与类型
- 1.3 函数
- 1.4 控制流
- 1.5 一些内置数据结构
- 1.6 变量再探
- 1.7 R/Python 中的面向对象编程 (OOP)
- 1.8 杂项

第 2 章 ■ R/Python 编程进阶

- 2.1 使用 R/Python 脚本
- 2.2 R/Python 中的调试
- 2.3 基准测试
- 2.4 向量化
- 2.5 R/Python 中的易并行性
- 2.6 求值策略
- 2.7 使用 C/C++ 加速 R/Python
- 2.8 函数式编程初印象
- 2.9 杂项

第 3 章 ■ data.table 与 pandas

- 3.1 SQL
- 3.2 data.table 与 pandas 入门
- 3.3 索引与数据选择 76
- 3.4 添加/删除/更新 86
- 3.5 分组聚合 91
- 3.6 连接 93

第 4 章 ■ 随机变量、分布与线性回归 99

- 4.1 分布回顾 99
- 4.2 逆变换采样与拒绝采样 102
- 4.3 联合分布与 Copula 106
- 4.4 拟合分布 110
- 4.5 置信区间 111
- 4.6 假设检验 114
- 4.7 线性回归基础 122
- 4.8 岭回归 127

第 5 章 ■ 实践中的优化 133

- 5.1 凸性 133
- 5.2 梯度下降 134
- 5.3 求根 141
- 5.4 R/Python 中的通用最小化工具 143
- 5.5 线性规划 149
- 5.6 杂项 153

第 6 章 ■ 机器学习 - 温和入门 161

- 6.1 监督学习 161
- 6.2 梯度提升机 169
- 6.3 无监督学习 188
- 6.4 强化学习 195
- 6.5 深度 Q 网络 197
- 6.6 计算微分 200
- 6.7 杂项 202

参考文献 203

索引 205

## 前言

### 0.1 关于读者背景的假设

很难给数据科学一个明确的定义，因为其边界并不清晰。实际上，许多数据科学家在不同行业工作，拥有不同的技能组合。一般来说，数据科学需要统计学、机器学习、优化和编程方面的广泛知识。在一本简短的书中深入涵盖这四个领域中的任何一个都是不可能的，这也超出了本书的范围。然而，我认为拥有一本涵盖广泛主题并提供适度技术细节的数据科学书籍可能会很有用。这也是我撰写本书的动机之一。我选择将书写得简短，引入最少的数学理论，并希望通读本书能帮助读者了解数据科学是什么。

我假设读者具备统计学、线性代数和微积分的基础知识，例如正态分布、样本量、梯度、矩阵求逆等。不需要先前的编程知识。然而，正如本书标题所示，我们将并行学习 R 和 Python，如果你已经熟悉其中一种语言，通过并行比较学习另一种语言会有所帮助。

除了比较这两种在数据科学中广泛使用的流行语言外，本书还侧重于从数学模型到代码的转换。在本书中，读者可以找到一些重要算法从零开始的应用/实现，例如最大似然估计、逆变换采样、Copula 模拟、模拟退火、自助法、线性回归（Lasso/岭回归）、逻辑回归、梯度提升树等。

### 0.2 本书概览

本书包含六章，旨在介绍数据科学的核心思想。

**第 1 章：R/Python 编程入门** - R 和 Python 是数据科学中使用的两种最流行的编程语言。在本章中，我们通过示例并行介绍 R 和 Python 编程的基础知识。具体来说，本章的主题包括变量、类型、函数、控制流、数据结构和面向对象编程。本章专为初学者和中级读者设计。

**第 2 章：R/Python 编程进阶** - 紧接第一章，本章的主题包括调试、向量化、并行性、在 R/Python 中使用 C++ 以及函数式编程。选择这些主题是为了帮助读者熟悉 R/Python 中的一些中级/高级主题。

## 第一章
R/Python编程入门

本章将以并行的方式，对R和Python编程进行一般性介绍。

### 1.1 计算器

R和Python是通用编程语言，可用于编写各种领域的软件。但现在，让我们先从将它们用作基本计算器开始。首先需要安装它们。R¹和Python²可以从它们的官方网站下载。在本书中，我将使用R 3.5和Python 3.7。

要将R/Python用作基本计算器，让我们先熟悉交互模式。安装完成后，我们可以输入R或Python（不区分大小写，因此也可以输入r/python）来调用交互模式。由于许多机器默认安装了Python 2，为了避免调用Python 2，我们改为输入python3.7。

```
R
1
2 ~ $R
3
4 R version 3.5.1 (2018-07-02) — "Feather Sp\footnoteray"
5 Copyright (C) 2018 The R Foundation for Statistical Computing
6 Platform: x86_64-apple-darwin15.6.0 (64-bit)
7
8 R is free software and comes with ABSOLUTELY NO WARRANTY.
9 You are welcome to redistribute it under certain conditions.
10 Type 'license()' or 'licence()' for distribution details.
```

¹https://www.r-project.org
²https://www.python.org

```
12   Natural language support but running in an English locale
13
14 R is a collaborative project with many contributors.
15 Type 'contributors()' for more information and
16 'citation()' on how to cite R or R packages in publications.
17
18 Type 'demo()' for some demos, 'help()' for on-line help, or
19 'help.start()' for an HTML browser interface to help.
20 Type 'q()' to quit R.
21
22 >
```

```
Python
1 ~ $python3.7
2 Python 3.7.1 (default, Nov  6 2018, 18:45:35)
3 [Clang 10.0.0 (clang-1000.11.45.5)] on darwin
4 Type "help", "copyright", "credits" or "license" for more
   information.
5 >>>
```

调用交互模式时显示的消息取决于安装的R/Python版本以及机器。因此，您在本地机器上可能会看到不同的消息。正如消息所说，要退出R，我们可以输入q()。系统会提示3个选项，询问用户是否保存工作区。由于我们只想将R用作基本计算器，我们选择不保存工作区直接退出。要退出Python，我们只需输入exit()。

```
R
1 > q()
2 Save workspace image? [y/n/c]: n
3 ~ $
```

一旦进入交互模式，我们就可以将R/Python用作计算器。

```
R
1 > 1+1
2 [1] 2
3 > 2*3+5
4 [1] 11
5 > log(2)
6 [1] 0.6931472
7 > exp(0)
8 [1] 1
```

```
1 >>> 1+1
2 2
3 >>> 2*3+5
4 11
5 >>> log(2)
6 Traceback (most recent call last):
7   File "<stdin>", line 1, in <module>
8 NameError: name 'log' is not defined
9 >>> exp(0)
10 Traceback (most recent call last):
11   File "<stdin>", line 1, in <module>
12 NameError: name 'exp' is not defined
```

从上面的代码片段来看，R作为计算器工作得非常完美。然而，当我们在Python中调用log(2)和exp(2)时，出现了错误。错误消息不言自明——log函数和exp函数在当前Python环境中不存在。实际上，log函数和exp函数定义在Python的math模块中。模块³是由Python代码组成的文件。当我们调用Python的交互模式时，默认会加载一些内置模块到当前环境中。但math模块并不包含在这些内置模块中。这就解释了为什么当我们尝试使用math模块中定义的函数时会得到NameError。为了解决这个问题，我们应该首先使用import语句加载要使用的函数，如下所示。

```
1 >>> from math import log, exp
2 >>> log(2)
3 0.6931471805599453
4 >>> exp(0)
5 1.0
```

### 1.2 变量与类型

在上一节中，我们已经了解了如何将R/Python用作计算器。现在，让我们看看如何编写真正的程序。首先，让我们定义一些变量。

³https://docs.python.org/3/tutorial/modules.html

```
R
1 > a=2
2 > b=5.0
3 > x='hello world'
4 > a
5 [1] 2
6 > b
7 [1] 5
8 > x
9 [1] "hello world"
10 > e=a*2+b
11 > e
12 [1] 9
```

```
1 >>> a=2
2 >>> b=5.0
3 >>> x='hello world'
4 >>> a
5 2
6 >>> b
7 5.0
8 >>> x
9 'hello world'
10 >>> e=a*2+b
11 >>> e
12 9.0
```

这里，我们定义了4个不同的变量a, b, x, e。要获取每个变量的类型，我们可以分别使用R中的typeof()函数和Python中的type()函数。

```
1 > typeof(x)
2 [1] "character"
3 > typeof(e)
4 [1] "double"
```

```
1 >>> type(x)
2 <class 'str'>
3 >>> type(e)
4 <class 'float'>
```

x在R中的类型称为character，在Python中称为str。

### 1.3 函数

在将R/Python用作计算器时，我们已经见过log和exp两个函数。函数是一段执行特定任务的代码块。将一段代码封装成函数的主要目的是为了重用代码。在R/Python中定义函数很简单。

```
1 > fun1=function(x){return(x *x)}
2 > fun1
function(x){return(x*x)}
3 > fun1(2)
4 [1] 4
```

```
1 >>> def fun1(x):
2 ...     return x*x # 注意缩进
3 ...
4 >>> fun1(2)
5 4
```

这里，我们在R/Python中定义了一个函数fun1。该函数接受x作为输入，并返回x的平方。当我们调用一个函数时，只需输入函数名后跟括号内的输入参数。值得注意的是，定义函数时输入或输出并非必需。例如，我们可以定义一个函数 `fun2` 来打印 `Hello World!`，无需输入和输出。

R 代码与 Python 代码的一个主要区别在于 Python 代码通过缩进来组织结构。R/Python 代码的每一行逻辑行都属于某个分组。在 R 中，我们使用 `{}` 来确定语句的分组。然而，在 Python 中，我们使用逻辑行开头的前导空格（空格和制表符）来计算该行的缩进级别，以此确定语句的分组。让我们看看如果移除上面 Python 函数中的前导空格会发生什么。

```python
>>> def fun1(x):
...     return x*x  # 注意缩进
File "<stdin>", line 2
    return x*x  # note the indentation
    ^
IndentationError: expected an indented block
```

我们得到了一个 `IndentationError`，因为缺少缩进。

```r
> fun2=function(){print('Hello World!')}
> fun2()
[1] "Hello World!"
```

```python
>>> def fun2(): print('Hello World!')
...
>>> fun2()
Hello World!
```

让我们回到 `fun1`，仔细看看 `return`。在 Python 中，如果我们想返回某个值，必须显式使用关键字 `return`。`return` 在 R 中是一个函数，但在 Python 中不是，这就是为什么 Python 中 `return` 后面没有括号。在 R 中，即使需要从函数返回某个值，也不需要使用 `return`。相反，我们可以将要返回的变量放在 R 中定义的函数的最后一行。也就是说，我们可以如下定义 `fun1`。

```r
> fun1=function(x){x*x}
```

有时我们想为函数的参数提供一个默认值，R 和 Python 都允许函数有默认值。

## 6 数据科学之旅：并行学习 R 和 Python

```r
> log_fun =
    function(x, base=2){
+ return(log(x, base))
+ }
> log_fun(5, base=2)
[1] 2.321928
> log_fun(5, 2)
[1] 2.321928
> log_fun(base=2, 5)
[1] 2.321928
>
```

```python
>>> def log_fun(x, base=2):
...     return math.log(x, base)
...
>>> log_fun(5,2)
2.321928094887362
>>> log_fun(5, base=2)
2.321928094887362
>>> log_fun(base=2, 5)
  File "<stdin>", line 1
SyntaxError: positional
    argument follows keyword
    argument
```

在 Python 中，我们必须将带有默认值的参数放在末尾，这在 R 中不是必需的。然而，从可读性的角度来看，将它们放在末尾总是更好的。你可能已经注意到上面关于位置参数的错误信息。在 Python 中，有两种类型的参数，即位置参数和关键字参数。简单来说，关键字参数前面必须有一个标识符，例如上面示例中的 base。而位置参数指的是非关键字参数。

## 1.4 控制流

要在 R/Python 中实现复杂的逻辑，我们可能需要控制流。

### 1.4.1 If/else

让我们定义一个函数来返回输入的绝对值。

```r
> fun3=function(x){
+   if (x>=0){
+     return(x)}
+   else{
+     return(-x)}
+ }
> fun3(2.5)
[1] 2.5
> fun3(-2.5)
[1] 2.5
```

```python
>>> def fun3(x):
...   if x>=0:
...     return x
...   else:
...     return -x
...
>>> fun3(2.5)
2.5
>>> fun3(-2.5)
2.5
```

上面的代码片段展示了如何在 R/Python 中使用 if/else。R 和 Python 之间的一个细微区别是，R 中 if 后面的条件必须用括号括起来，而在 Python 中这是可选的。
我们也可以将 if 放在 else 之后。但在 Python 中，我们使用 elif 作为快捷方式。

```r
> fun4=function(x){
+   if (x==0){
+     print('zero')}
+   else if (x>0){
+     print('positive')}
+   else{
+     print('negative')}
+ }
> fun4(0)
[1] "zero"
> fun4(1)
[1] "positive"
> fun4(-1)
[1] "negative"
```

```python
>>> def fun4(x):
...   if x==0:
...     print('zero')
...   elif x>0:
...     print('positive')
...   else:
...     print('negative')
...
>>> fun4(0)
zero
>>> fun4(1)
positive
>>> fun4(-1)
negative
```

### 1.4.2 For 循环

与 R 中 if 的用法类似，在 R 中关键字 for 后面也必须使用括号。但在 Python 中，for 后面不应该有括号。

```r
> for (i in 1:3){print(i)}
[1] 1
[1] 2
[1] 3
```

```python
>>> for i in range(1,4):print(i)
...
1
2
3
```

上面的代码片段中，有一些比 for 循环本身更有趣的东西。在 R 代码中，表达式 1:3 创建了一个包含元素 1、2 和 3 的向量。在 Python 代码中，我们第一次使用了 range() 函数。让我们来看看它们。

```r
> typeof(1:3)
[1] "integer"
```

```python
>>> type(range(1,4))
<class 'range'>
```

range() 函数返回一个 range 类型对象，它表示一个不可变的数字序列。**range()** 函数可以接受三个参数，即 **range(start, stop, step)**。然而，**start** 和 **step** 都是可选的。关键是要记住，定义序列上限的 **stop** 参数是不包含在内的。这就是为什么为了遍历 1 到 3，我们必须将 4 作为 **stop** 参数传递给 **range()** 函数。**step** 参数指定从一个数字到下一个数字的增量。**start** 和 **step** 的默认值分别为 0 和 1。

### 1.4.3 While 循环

```r
> i=1
> while (i<=3){
+   print(i)
+   i=i+1
+ }
[1] 1
[1] 2
[1] 3
```

```python
>>> i=1
>>> while i<=3:
...   print(i)
...   i+=1
...
1
2
3
```

你可能已经注意到，在 Python 中我们可以使用 **i+=1** 来给 **i** 加 1，这在 R 中默认是不可行的。for 循环和 while 循环都可以嵌套。

### 1.4.4 Break/continue

如果我们想提前退出 for/while 循环，或者跳过特定的迭代，Break/continue 会很有帮助。在 R 中，continue 的关键字是 **next**，而在 Python 中是 **continue**。**break** 和 **continue** 的区别在于，调用 **break** 会退出最内层的循环（当存在嵌套循环时，只有最内层的循环受到影响）；而调用 **continue** 只会跳过当前迭代，如果循环未完成则继续执行。

```r
> for (i in 1:3){
+   print(i)
+   if (i==1) break
+ }
[1] 1
> for (i in 1:3){
+   if (i==2){next}
+   print(i)
+ }
[1] 1
[1] 3
```

```python
>>> for i in range(1,4):
...   print(i)
...   if i==1: break
...
1
>>> for i in range(1,4):
...   if i==2: continue
...   print(i)
...
1
3
```

## 1.5 一些内置数据结构

在前面的章节中，我们没有看到 R 和 Python 之间有太大的差异。然而，关于内置数据结构，我们在本节中将看到一些显著的差异。

### 1.5.1 R 中的向量和 Python 中的列表

在 R 中，我们可以使用函数 c() 来创建一个向量；向量是具有相同类型的一系列元素。在 Python 中，我们可以使用 [] 来创建一个列表，它也是一系列元素。但列表中的元素不需要具有相同的类型。要获取 R 中向量的元素数量，我们使用函数 length()；要获取 Python 中列表的元素数量，我们使用函数 len()。

```r
> x=c(1,2,5,6)
> y=c('hello','world','!')
> x
[1] 1 2 5 6
> y
[1] "hello" "world" "!"
> length(x)
[1] 4
> z=c(1,'hello')
> z
[1] "1" "hello"
```

```python
>>> x=[1,2,5,6]
>>> y=['hello','world','!']
>>> x
[1, 2, 5, 6]
>>> y
['hello', 'world', '!']
>>> len(x)
4
>>> z=[1,'hello']
>>> z
[1, 'hello']
```

在上面的代码片段中，R 中变量 z 的第一个元素从 1（数值型）被强制转换为 "1"（字符型），因为元素必须具有相同的类型。

要从向量或列表中访问特定元素，我们可以使用 []。在 R 中，序列类型的索引从 1 开始。相比之下，Python 中的序列类型索引从 0 开始。

```r
> x=c(1,2,5,6)
> x[1]
[1] 1
```

```python
>>> x=[1,2,5,6]
>>> x[1]
2
>>> x[0]
1
```

如果访问的索引超出边界会怎样？

## 10 ■ 数据科学之旅：并行学习 R 与 Python

```
R
1 > x=c(1,2,5,6)
2 > x[-1]
3 [1] 2 5 6
4 > x[0]
5 numeric(0)
6 > x[length(x)+1]
7 [1] NA
8 > length(numeric(0))
9 [1] 0
10 > length(NA)
11 [1] 1
```

```
Python
1 >>> x=[1,2,5,6]
2 >>> x[-1]
3 6
4 >>> x[len(x)+1]
5 Traceback (most recent call last):
6   File "<stdin>", line 1, in <module>
7 IndexError: list index out of range
```

在 Python 中，负索引号表示从列表末尾开始索引。因此，**x[-1]** 指向最后一个元素，**x[-2]** 指向列表的倒数第二个元素。但 R 并不像 Python 那样支持使用负数进行索引。具体来说，在 R 中，**x[-index]** 会返回一个排除了 **x[index]** 的新向量。

当我们尝试访问越界索引时，Python 会抛出一个 **IndexError**。R 在索引越界时的行为则更有趣。首先，当我们尝试访问 R 中的 **x[0]** 时，会得到一个长度也为 0 的 **numeric(0)**。由于其长度为 0，**numeric(0)** 可以被解释为一个空的数值向量。当我们尝试访问 **x[length(x)+1]** 时，会得到一个 **NA**。在 R 中，还有 **NaN** 和 **NULL**。

**NaN** 表示“非数字”，可以通过检查其类型——“double”来验证。在 R 中，0/0 会产生一个 **NaN**。R 中的 **NA** 通常表示缺失值。而 **NULL** 表示一个 NULL（空）对象。要检查一个值是 **NA**、**NaN** 还是 **NULL**，我们可以分别使用 **is.na()**、**is.nan()** 或 **is.null()**。

```
R
1 > typeof(NA)
2 [1] "logical"
3 > typeof(NaN)
4 [1] "double"
5 > typeof(NULL)
6 [1] "NULL"
7 > is.na(NA)
8 [1] TRUE
9 > is.null(NULL)
10 [1] TRUE
11 > is.nan(NaN)
```

```
Python
1 >>> type(None)
2 <class 'NoneType'>
3 >>> None is None
4 True
5 >>> 1 == None
6 False
```

在 Python 中，没有内置的 **NA** 或 **NaN**。Python 中 **NULL** 的对应物是 None。在 Python 中，我们可以使用 `is` 关键字或 `==` 来检查一个值是否等于 None。

从上面的代码片段中，我们还注意到在 R 中布尔类型值写作 "TRUE/FALSE"，而在 Python 中是 "True/False"。虽然在 R 中 "TRUE/FALSE" 也可以缩写为 "T/F"，但我不建议使用这种缩写。

一个有趣的事实是，在 R 中我们不能将 NULL 添加到向量中，但在 Python 中将 None 添加到列表中是可行的。

```
R
> x=c(1,NA,NaN,NULL)
> x
[1]  1  NA NaN
> length(x)
[1] 3
```

```
Python
>>> x=[1,None]
>>> x
[1, None]
>>> len(x)
2
```

有时我们想创建一个包含重复元素的向量/列表，例如，一个所有元素都等于 0 的向量/列表。

```
R
> x=rep(0, 10)
> x
 [1] 0 0 0 0 0 0 0 0 0 0
> y=rep(c(0,1), 5)
> y
 [1] 0 1 0 1 0 1 0 1 0 1
```

```
Python
>>> x=[0]*10
>>> x
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
>>> y=[0, 1]*5
>>> y
[0, 1, 0, 1, 0, 1, 0, 1, 0, 1]
```

当我们使用 `*` 运算符来复制列表时，有一个注意事项——如果列表中的元素是可变的，那么复制的元素将指向相同的内存地址。因此，如果一个元素被修改，其他元素也会受到影响。

```
Python
>>> x=[0] # x 是一个可变列表
>>> y=[x]*5 # y 中的每个元素都指向 x
>>> y
[[0], [0], [0], [0], [0]]
>>> y[2]=2 # 我们将 y[2] 指向 2，但 x 没有被修改
>>> y
[[0], [0], 2, [0], [0]]
>>> y[1][0]=-1 # 我们通过将 y[1][0] 从 0 改为 -1 来修改 x
>>> y
[[-1], [-1], 2, [-1], [-1]]
>>> x
[-1]
```

如何获得一个包含重复元素但指向不同内存地址的列表？

```
>>> x=[0]
>>> y=[x[:] for _ in range(5)] # [:] 创建列表 x 的一个副本；
    另一种解决方案是 [list(x) for _ in range(5)]
>>> y
[[0], [0], [0], [0], [0]]
>>> y[0][0]=2
>>> y
[[2], [0], [0], [0], [0]]
```

除了从向量/列表中访问特定元素外，我们可能还需要进行切片，即选择向量/列表的一个子集。切片有两种基本方法：

-   基于整数

```
R
> x=c(1,2,3,4,5,6)
> x[2:4]
[1] 2 3 4
> x[c(1,2,5)] # 一个索引向量
[1] 1 2 5
> x[seq(1,5,2)] # seq 创建一个用作索引的向量
[1] 1 3 5
```

```
Python
>>> x=[1,2,3,4,5,6]
>>> x[1:4] # x[start:end] start 包含在内，但 end 不包含
[2, 3, 4]
>>> x[0:5:2] # x[start:end:step]
[1, 3, 5]
```

上面的代码片段在 R 和 Python 中都使用了井号 # 进行注释。同一行 # 之后的所有内容都将被视为注释（不可执行）。在 R 代码中，我们还使用了函数 seq() 来创建一个向量。当我看到一个以前没见过的函数时，我可能会去谷歌搜索它，或者使用内置的帮助机制。具体来说，在 R 中使用 ?，在 Python 中使用 help()。

```
R
1 > ?seq
```

```
Python
1 >>> help(print)
```

-   基于条件

基于条件的切片意味着选择满足特定条件的元素子集。在 R 中，这非常直接，只需使用一个长度与待切片向量相同的布尔向量即可。

```
R
1 > x=c(1,2,5,5,6,6)
2 > x[x %% 2==1] # %% 是 R 中的取模运算符；我们选择奇数元素
3 [1] 1 5 5
4 > x %% 2==1 # 结果是一个与 x 长度相同的布尔向量
5 [1] TRUE FALSE TRUE TRUE FALSE FALSE
```

Python 中基于条件的切片与 R 中有很大不同。其前提是列表推导式，它提供了一种在 Python 中创建新列表的简洁方式。例如，让我们创建一个列表，其中包含另一个列表元素的平方。

```
Python
1 >>> x=[1,2,5,5,6,6]
2 >>> [e**2 for e in x] # ** 是指数运算符，即 x**y 表示 x 的 y 次方
3 [1, 4, 25, 25, 36, 36]
```

我们还可以在列表推导式中使用 if 语句来过滤列表，以实现列表切片。

```
Python
1 >>> x=[1,2,5,5,6,6]
2 >>> [e for e in x if e%2==1] # % 是 Python 中的取模运算符
3 [1, 5, 5]
```

在列表推导式中使用 if/else 来实现更复杂的操作也很常见。例如，给定一个列表 x，让我们创建一个新列表 y，使得 x 中的非负元素被平方，负元素被替换为 0。

```
Python
1 >>> x=[1,-1,0,2,5,-3]
2 >>> [e**2 if e>=0 else 0 for e in x]
3 [1, 0, 0, 4, 25, 0]
```

上面的例子展示了列表推导式的强大功能。要在列表推导式中使用 if，if 语句应放在 for 循环语句之后；但要在列表推导式中使用 if/else，if/else 语句应放在 for 循环语句之前。

我们还可以修改向量/列表变量中元素的值。

```
R
1 > x=c(1,2,3)
2 > x[1]=-1
3 > x
4 [1] -1 2 3
```

```
Python
1 >>> x=[1,2,3]
2 >>> x[0]=-1
3 >>> x
4 [-1, 2, 3]
```

两个或多个向量/列表可以轻松地连接起来。

```
R
1 > x=c(1,2)
2 > y=c(3,4)
3 > z=c(5,6,7,8)
4 > c(x,y,z)
5 [1] 1 2 3 4 5 6 7 8
```

```
Python
1 >>> x=[1,2]
2 >>> y=[3,4]
3 >>> z=[5,6,7,8]
4 >>> x+y+z
5 [1, 2, 3, 4, 5, 6, 7, 8]
```

由于 Python 中的列表结构是可变的，我们可以对列表做很多事情。

```
Python
>>> x=[1,2,3]
>>> x.append(4) # 将单个值追加到列表 x
>>> x
[1, 2, 3, 4]
>>> y=[5,6]
>>> x.extend(y) # 将列表 y 扩展到 x
>>> x
[1, 2, 3, 4, 5, 6]
>>> last=x.pop() # 从 x 中弹出最后一个元素
>>> last
6
>>> x
[1, 2, 3, 4, 5]
```

我比 R 中的向量结构更喜欢 Python 中的列表结构。Python 中的列表具有更多有用的功能，可以从 Python 官方文档<sup>4</sup>中找到。

### 1.5.2 数组

数组是科学编程中最重要的数据结构之一。在 R 中，也有一个对象类型“matrix”，但根据我自己的经验，我们几乎可以忽略它的存在，而使用数组。我们当然可以在 Python 中使用列表作为数组，但许多线性代数操作不支持列表类型。幸运的是，有一个现成的 Python 包 **numpy**。

```
R
> x=1:12
> array1=array(x, c(4,3)) # 将向量 x 转换为 4 行 * 3 列的数组
> array1
     [,1] [,2] [,3]
[1,]    1    5    9
[2,]    2    6   10
[3,]    3    7   11
[4,]    4    8   12
> y=1:6
> array2=array(y, c(3,2)) # 将向量 y 转换为 3 行 * 2 列的数组
> array2
     [,1] [,2]
```

<sup>4</sup>https://docs.python.org/3/tutorial/datastructures.html

## 16 ■ 数据科学之旅：并行学习 R 与 Python

```
13 [1,]    1    4
14 [2,]    2    5
15 [3,]    3    6
16 > array3 = array1 %*% array2 # %*% 是矩阵乘法运算符
17 > array3
18     [,1] [,2]
19 [1,]   38   83
20 [2,]   44   98
21 [3,]   50  113
22 [4,]   56  128
23 > dim(array3) # 获取 array3 的维度
24 [1] 4 2
```

```
Python
1 >>> import numpy as np # 我们导入 numpy 模块并将其别名为 np
2 >>> array1=np.reshape(list(range(1,13)),(4,3)) # 将列表转换为二维 np.array
3 >>> array1
4 array([[ 1,  2,  3],
5        [ 4,  5,  6],
6        [ 7,  8,  9],
7        [10, 11, 12]])
8 >>> type(array1)
9 <class 'numpy.ndarray'>
10 >>> array2=np.reshape(list(range(1,7)),(3,2))
11 >>> array2
12 array([[1, 2],
13        [3, 4],
14        [5, 6]])
15 >>> array3=np.dot(array1, array2) # 使用 np.dot() 进行矩阵乘法
16 >>> array3
17 array([[ 22,  28],
18        [ 49,  64],
19        [ 76, 100],
20        [103, 136]])
21 >>> array3.shape # 获取 array3 的形状（维度）
22 (4, 2)
```

你可能已经注意到，R 代码片段和 Python 代码片段的结果不同。原因在于，在 R 中，从向量到数组的转换是按列进行的；而在 **numpy** 中，从列表到二维 **numpy.array** 的重塑是按行进行的。有两种方法可以按列将列表重塑为二维 **numpy.array**。

```
python
>>> array1=np.reshape(list(range(1,13)),(4,3),order='F') # 使用 order='F'
>>> array1
array([[ 1,  5,  9],
       [ 2,  6, 10],
       [ 3,  7, 11],
       [ 4,  8, 12]])
>>> array2=np.reshape(list(range(1,7)),(2,3)).T # 使用 .T 转置数组
>>> array2
array([[1, 4],
       [2, 5],
       [3, 6]])
>>> np.dot(array1, array2) # 现在我们得到了与使用 R 相同的结果
array([[ 38,  83],
       [ 44,  98],
       [ 50, 113],
       [ 56, 128]])
```

要了解更多关于 **numpy** 的信息，官方网站<sup>5</sup>提供了优秀的文档/教程。

术语“广播”描述了在算术运算中如何处理不同形状的数组。下面给出了一个简单的广播示例。

```
r
> x = c(1, 2, 3)
> x+1
[1] 2 3 4
```

```
python
>>> import numpy as np
>>> x = np.array([1, 2, 3])
>>> x + 1
array([2, 3, 4])
```

然而，R 和 Python 中的广播规则并不完全相同。

```
r
> x = array(c(1:6), c(3,2))
> y = c(1, 2, 3)
> z = c(1, 2)
```

```
python
>>> import numpy as np
>>> x = np.array([[1, 2],
                  [3, 4], [5, 6]])
```

<sup>5</sup>http://www.numpy.org

```
4 # 逐元素乘法
5 > x * y
6     [,1] [,2]
7 [1,]    1    4
8 [2,]    4   10
9 [3,]    9   18
10 > x*z
11     [,1] [,2]
12 [1,]    1    8
13 [2,]    4    5
14 [3,]    3   12
```

```
3 >>> y = np.array([1, 2, 3])
4 >>> z = np.array([1, 2])
5 >>> # 逐元素乘法
6 >>> x * y
7 Traceback (most recent call last):
8   File "<stdin>", line 1, in <module>
9 ValueError: operands could not be broadcast together with shapes (3,2) (3,)
10 >>> x * z
11 array([[ 1,  4],
12        [ 3,  8],
13        [ 5, 12]])
```

从 R 代码中，我们看到 R 中的广播类似于沿列进行回收。在 Python 中，当两个数组具有不同的维度时，维度较少的数组会在其前导侧用 1 填充。根据这个规则，当我们执行 $x * y$ 时，$x$ 的维度是 (3,2)，但 $y$ 的维度是 3。因此，$y$ 的维度被填充为 (1,3)，这解释了 $x * y$ 时发生的情况。

### 1.5.3 R 中的列表和 Python 中的字典

是的，在 R 中也有一个称为列表的对象类型。R 中向量和列表的主要区别在于，列表可以包含不同类型的元素。R 中的列表支持使用 [[]] 进行基于整数的访问（与向量使用 [] 相比）。

```
R
1 > x=list(1,'hello world!')
2 > x
3 [[1]]
4 [1] 1
5
6 [[2]]
7 [1] "hello world!"
8
9 > x[[1]]
10 [1] 1
11 > x[[2]]
12 [1] "hello world!"
13 > length(x)
14 [1] 2
```

R 中的列表可以命名，并支持通过 [[]] 或 $ 运算符按名称访问。但 R 中的向量也可以命名并支持按名称访问。

```
R
1 > x=c('a'=1,'b'=2)
2 > names(x)
3 [1] "a" "b"
4 > x['b']
5 b
6 2
7 > l=list('a'=1,'b'=2)
8 > l[['b']]
9 [1] 2
10 > l$b
11 [1] 2
12 > names(l)
13 [1] "a" "b"
```

然而，Python 中列表的元素不能像 R 那样命名。如果我们需要在 Python 中按名称访问的特性，可以使用字典结构。如果你以前使用过 Java，你可以将 Python 中的字典视为 Java 中 HashMap 的对应物。本质上，Python 中的字典是键值对的集合。

```
Python
1 >>> x={'a':1,'b':2} # {键:值} 对
2 >>> x
3 {'a': 1, 'b': 2}
4 >>> x['a']
5 1
6 >>> x['b']
7 2
8 >>> len(x) # 键值对的数量
9 2
10 >>> x.pop('a') # 移除键 'a' 并得到其值 1
11 1
12 >>> x
13 {'b': 2}
```

与 Python 中的字典不同，R 中的列表不支持 pop() 操作。因此，为了修改 R 中的列表，必须显式或隐式地创建一个新的列表。

### 1.5.4 data.frame、data.table 和 pandas

data.frame 是 R 中用于数据操作的内置类型。在 Python 中，没有这样的内置数据结构，因为 Python 是一种更通用的编程语言。Python 中 data.frame 的解决方案是 **pandas** 模块。

在我们深入了解 data.frame 之前，你可能好奇为什么我们需要它。换句话说，为什么我们不能只使用向量、列表、数组/矩阵和字典来完成所有数据操作任务？我会说是的——对于大多数 ETL（提取、转换和加载）操作来说，data.frame 并不是必须的功能。但 data.frame 为我们提供了一种非常直观的方式来理解结构化数据集。data.frame 通常是扁平的，具有二维，即行和列。行维度跨越多个观测值，列维度跨越多个属性/特征。如果你熟悉关系数据库，data.frame 可以被视为一个表。

让我们看一个使用 data.frame 表示公司员工信息的例子。

```
R
> employee_df = data.frame(name=c("A", "B", "C"),department=c("Engineering","Operations","Sales"))
> employee_df
  name department
1    A Engineering
2    B  Operations
3    C       Sales
```

```
Python
>>> import pandas as pd
>>> employee_df=pd.DataFrame({'name':['A','B','C'],'department':["Engineering","Operations","Sales"]})
>>> employee_df
  name department
0    A Engineering
1    B  Operations
2    C       Sales
```

创建 data.frame 有多种方式。最常用的是从数组/矩阵创建 data.frame 对象。我们可能还需要将数值型 data.frame 转换为数组/矩阵。

```
R
> x=array(rnorm(12), c(3,4))
> x
          [,1]       [,2]       [,3]       [,4]
[1,] -0.8101246 -0.8594136 -2.260810  0.5727590
[2,] -0.9175476  0.1345982  1.067628 -0.7643533
[3,]  0.7865971 -1.9046711 -0.154928 -0.6807527
> random_df=as.data.frame(x)
> random_df
          V1         V2        V3        V4
1 -0.8101246 -0.8594136 -2.260810 0.5727590
2 -0.9175476  0.1345982  1.067628 -0.7643533
3  0.7865971 -1.9046711 -0.154928 -0.6807527
> data.matrix(random_df)
          V1         V2         V3         V4
[1,] -0.8101246 -0.8594136 -2.260810  0.5727590
[2,] -0.9175476  0.1345982  1.067628 -0.7643533
[3,]  0.7865971 -1.9046711 -0.154928 -0.6807527
```

```
Python
1 >>> import numpy as np
2 >>> import pandas as pd
3 >>> x=np.random.normal(size=(3,4))
4 >>> x
5 array([[-0.54164878, -0.14285267, -0.39835535, -0.81522719],
6        [ 0.01540508,  0.63556266,  0.16800583,  0.17594448],
7        [-1.21598262,  0.52860817, -0.61757696,  0.18445057]])
8 >>> random_df = pd.DataFrame(x)
9 >>> random_df
10           0         1         2         3
11 0 -0.541649 -0.142853 -0.398355 -0.815227
12 1  0.015405  0.635563  0.168006  0.175944
13 2 -1.215983  0.528608 -0.617577  0.184451
14 >>> np.asarray(random_df)
15 array([[-0.54164878, -0.14285267, -0.39835535, -0.81522719],
16        [ 0.01540508,  0.63556266,  0.16800583,  0.17594448],
17        [-1.21598262,  0.52860817, -0.61757696,  0.18445057]])
```

通常，对数组/矩阵的操作比对数据框的操作快得多。在 R 中，我们可以使用内置函数 `data.matrix` 将 data.frame 转换为数组/矩阵。在 Python 中，我们可以使用 `numpy` 模块中的 `asarray` 函数。尽管 data.frame 是一种内置类型，但对于许多操作来说效率并不高。我建议尽可能使用 `data.table`<sup>7</sup>。`dplyr`<sup>8</sup> 也是 R 中一个非常流行的数据操作包。网上有很多优秀的资源可以学习 data.table 和 pandas。

## 1.6 变量回顾

到目前为止，我们已经讨论了变量和函数。当一个函数有名称时，它的名称也是一个有效的变量。毕竟，变量是什么？在数学中，变量是代表一个元素的符号，我们进行

<sup>7</sup>https://cran.r-project.org/web/packages/data.table/index.html
<sup>8</sup>https://dplyr.tidyverse.org/

### 1.6.1 可变性

R 或 Python 中的几乎所有东西都是对象，包括我们在前面章节介绍的这些数据结构。可变性是对象的属性，而不是变量的属性，因为变量只是一个名称。
Python 中的列表是可变的，这意味着我们可以更改存储在列表对象中的元素，而无需将列表对象从一个内存位置复制到另一个内存位置。我们可以使用 Python 中的 `id` 函数来检查变量的内存位置。在下面的代码中，我们修改了名为 `x` 的列表对象的第一个元素。由于 Python 列表是可变的，列表的内存地址不会改变。

```python
>>> x=list(range(1,1001)) # list() 将 range 对象转换为列表
>>> hex(id(x)) # 打印 x 的内存地址
'0x10592d908'
>>> x[0]=1.0 # 从整数变为浮点数
>>> hex(id(x))
'0x10592d908'
```

Python 中有不可变的数据结构吗？有的，例如元组就是不可变的，它包含一系列元素。元组的元素访问和子集切片遵循与 Python 列表相同的规则。

```python
>>> x=(1,2,3,) # 在 Python 中使用 () 创建元组，最好在末尾总是加一个逗号
>>> type(x)
<class 'tuple'>
>>> len(x)
3
>>> x[0]
1
>>> x[0]=-1
```

```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

如果我们有两个 Python 变量指向同一个内存，当我们通过一个变量修改内存时，另一个变量也会受到影响，正如我们所预期的那样（见下面的例子）。

```python
>>> x=[1,2,3]
>>> id(x)
4535423616
>>> x[0]=0
>>> x=[1,2,3]
>>> y=x
>>> id(x)
4535459104
>>> id(y)
4535459104
>>> x[0]=0
>>> id(x)
4535459104
>>> id(y)
4535459104
>>> x
[0, 2, 3]
>>> y
[0, 2, 3]
```

相比之下，R 中向量的可变性更为复杂，有时令人困惑。首先，让我们看看当内存中存储的向量对象只有一个名称时的行为。

```r
> a=c(1,2,3)
> .Internal(inspect(a))
@7fe94408f3c8 14 REALSXP g0c3 [NAM(1)] (len=3, tl=0) 1,2,3
> a[1]=0
> .Internal(inspect(a))
@7fe94408f3c8 14 REALSXP g0c3 [NAM(1)] (len=3, tl=0) 0,2,3
```

在这种情况下，很明显向量对象是可变的，因为修改后内存地址没有改变。如果内存有额外的名称呢？

```r
> a=c(1,2,3)
> b=a
> .Internal(inspect(a))
@7fe94408f238 14 REALSXP g0c3 [NAM(2)] (len=3, tl=0) 1,2,3
> .Internal(inspect(b))
@7fe94408f238 14 REALSXP g0c3 [NAM(2)] (len=3, tl=0) 1,2,3
> a[1]=0
> .Internal(inspect(a))
@7fe94408f0a8 14 REALSXP g0c3 [NAM(1)] (len=3, tl=0) 0,2,3
> .Internal(inspect(b))
@7fe94408f238 14 REALSXP g0c3 [NAM(2)] (len=3, tl=0) 1,2,3
> a
[1] 0 2 3
> b
[1] 1 2 3
```

在修改之前，变量 `a` 和 `b` 都指向内存中的同一个向量对象。但令人惊讶的是，修改后变量 `a` 的内存地址也改变了，这在 R 中被称为“修改时复制”。由于这种独特的行为，对 `a` 的修改不会影响存储在旧内存中的对象，因此在这种情况下向量对象是不可变的。R 列表的可变性与 R 向量的可变性类似。

### 1.6.2 变量作为函数参数

R 和 Python 中的大多数函数/方法都接受一些变量作为参数。当我们把变量传递给函数时会发生什么？
在 Python 中，变量（即对象的名称）被传递给函数。如果变量指向一个不可变对象，对变量（即名称）的任何修改都不会持久化。然而，当变量指向一个可变对象时，对存储在内存中的对象的修改会持久化。让我们看看下面的例子。

```python
>>> def g(x):
...     print(id(x))
...     x-=1
...     print(id(x))
...     print(x)
>>> a=1
>>> id(a)
4531658512
>>> g(a)
4531658512
4531658480
0
>>> a
1
```

```python
>>> def f(x):
...     id(x)
...     x[0]-=1
...     id(x)
>>> a=[1,2,3]
>>> id(a)
4535423616
>>> f(a)
4535423616
4535423616
>>> a
[0, 2, 3]
```

我们看到对象是通过其名称传递给函数的。如果对象是不可变的，当对原始对象进行任何修改时，会在内存中创建一个新的副本。当对象是可变的时，不会创建新的副本，因此更改会在函数外部持续存在。
在 R 中，传递的对象在函数内部修改时总是被复制，因此无法修改内存中的原始对象。

```r
> f=function(x){
+   print(.Internal(inspect(x)))
+   x[1]=x[1]-1
+   print(.Internal(inspect(x)))
+   print(x)
+ }
>
> a=c(1,2,3)
> .Internal(inspect(a))
@7fe945538688 14 REALSXP g0c3 [NAM(1)] (len=3, tl=0) 1,2,3
> f(a)
@7fe945538688 14 REALSXP g0c3 [NAM(3)] (len=3, tl=0) 1,2,3
[1] 1 2 3
@7fe945538598 14 REALSXP g0c3 [NAM(1)] (len=3, tl=0) 0,2,3
[1] 0 2 3
[1] 0 2 3
> a
[1] 1 2 3
```

有人可能会认为 R 函数不如 Python 函数灵活。然而，在 R 中进行函数式编程更有意义，因为我们通常无法修改传递给函数的对象。

### 1.6.3 变量的作用域

变量的作用域是什么，为什么它很重要？让我们先看看下面的代码片段。

```r
> x=1
> var_func_1 = function(){print(x)}
> var_func_1()
[1] 1
> var_func_2 = function(){x=x+1; print(x)}
> var_func_2()
[1] 2
> x
[1] 1
```

```python
>>> x=1
>>> def var_func_1():print(x)
>>> var_func_1()
1
>>> def var_func_2():x+=1
...
>>> var_func_2()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 1, in var_func_2
UnboundLocalError: local variable 'x' referenced before assignment
```

在了解变量作用域的概念之前，上面代码的结果似乎很奇怪。在函数内部，变量可能引用函数参数/形参，也可能在函数内部正式声明，称为局部变量。但在上面的代码中，`x` 既不是函数参数也不是局部变量。`print()` 函数如何知道标识符 `x` 指向什么？

变量的作用域决定了变量在哪里可用/可访问（可以被引用）。R 和 Python 都对变量应用词法/静态作用域，根据程序的结构设置变量的作用域。在静态作用域中，当引用一个“未知”变量时，函数将尝试从最近的封闭块中查找它。这解释了 `print()` 函数如何找到变量 `x`。

在上面的 R 代码中，`x=x+1` 中的第一个 `x` 是由 `=` 运算符创建的局部变量；第二个 `x` 在函数内部被引用，因此适用静态作用域规则。结果，创建了一个等于 2 的局部变量 `x`，它独立于函数 `var_func_2()` 外部的 `x`。然而，在 Python 中，当一个变量在语句中被赋值时，该变量将被视为局部变量，这就解释了 `UnboundLocalError`。

是否可以在不将其作为参数传递的情况下，在函数内部更改在函数外部声明的变量？仅基于静态作用域规则，这是不可能的。但在 R/Python 中都有解决方法。在 R 中，我们需要环境的帮助；在 Python 中，我们可以使用关键字 `global`。

那么 R 中的环境是什么？环境是存储对象的地方。当我们启动交互式 R 会话时，会自动创建一个名为 `.GlobalEnv` 的环境。我们也可以使用函数 `environment()` 来获取当前环境。`ls()` 函数可以接受一个环境作为参数，列出该环境中的所有对象。

```r
> typeof(.GlobalEnv)
[1] "environment"
> environment()
<environment: R_GlobalEnv>
> x=1
> ls(environment())
[1] "x"
> env_func_1=function(x){
+   y=x+1
+   print(environment())
+   ls(environment())
+ }
> env_func_1(2)
<environment: 0x7fc59d165a20>
[1] "x" "y"
> env_func_2=function(){print(environment())}
> env_func_2()
<environment: 0x7fc59d16f520>
```

上述代码表明，每个函数都有自己的环境，其中包含所有函数参数和在函数内部声明的局部变量。为了更改在函数外部声明的变量，我们需要访问包含该变量的环境才能进行更改。R 中有一个函数 **parent.env(e)**，它返回给定环境 `e` 的父环境。使用这个函数，我们能够在声明于 **.GlobalEnv** 的函数内部，更改同样在 **.GlobalEnv** 中声明的 **x** 的值。Python 中的 **global** 关键字工作方式完全不同，它简单但灵活性较差。

```r
> x=1
> env_func_3=function(){
+   cur_env=environment()
+   par_env=
+     parent.env(cur_env)
+   par_env$x=2
+ }
> env_func_3()
> x
[1] 2
```

```python
>>> def env_func_3():
...     global x
...     x = 2
...
>>> x=1
>>> env_func_3()
>>> x
2
```

我很少使用 Python 中的 `global` 关键字，如果有的话。但 R 中的环境在某些场合可能非常方便。在 R 中，环境可以用作 `list` 数据结构的纯可变版本。让我们使用 R 函数 `tracemem` 来跟踪对象的复制。值得注意的是，`tracemem` 无法跟踪 R 函数。

```r
# list is not purely mutable
> x=list(1)
> tracemem(x)
[1] "<0x7f829183f6f8>"
> x$a=2
> tracemem(x)
[1] "<0x7f828f4d05c8>"
```

```r
# environment is purely mutable
> x=new.env()
> x
<environment: 0x7f8290aee7e8>
> x$a=2
> x
<environment: 0x7f8290aee7e8>
```

实际上，R6 类类型的对象也是一个环境。

```r
> # load the Complex class that we defined in chapter 1
> x = Complex$new(1,2)
> typeof(x)
[1] "environment"
```

在 Python 中，我们可以在一行中为多个变量赋值。

```python
>>> x,y = 1,2
>>> x
1
>>> y
2
```

```python
>>> x,y=(1,2)
>>> print(x,y)
1 2
>>> (x,y)=(1,2)
>>> print(x,y)
1 2
>>> [x,y]=(1,2)
>>> print(x,y)
1 2
```

即使在上面的代码片段中，`=` 运算符后面没有括号包裹 1 和 2，也会先创建一个元组，然后将该元组解包并赋值给 `x` 和 `y`。R 中不存在这种机制，但我们可以借助环境定义自己的多重赋值运算符。

```r
`%=%` = function(left, right) {
  # we require the RHS to be a list strictly
  stopifnot(is.list(right))
  # dest_env is the desitination environment enclosing the
  # variables on LHS
  dest_env = parent.env(environment())
  left = substitute(left)

  recursive_assign = function(left, right, dest_env) {
    if (length(left) == 1) {
      assign(x = deparse(left),
             value = right,
             envir = dest_env)
      return()
    }
    if (length(left) != length(right) + 1) {
      stop("LHS and RHS must have the same shapes")
    }

    for (i in 2:length(left)) {
      recursive_assign(left[[i]], right[[i - 1]],  dest_env)
    }
  }

  recursive_assign(left, right, dest_env)
}
```

在深入研究脚本之前，让我们先看看我们定义的多重赋值运算符的用法。

```r
> source('multi_assignment.R')
> c(x,y,z) %=% list(1,"Hello World!",c(2,3))
> x
[1] 1
> y
[1] "Hello World!"
> z
[1] 2 3
> list(a,b) %=% list(1,as.Date('2019-01-01'))
> a
[1] 1
> b
[1] "2019-01-01"
```

在上面定义的 `%=%` 运算符中，我们使用了两个函数 **substitute** 和 **deparse**，它们功能强大但 R 新手可能不太熟悉。为了更好地理解这些函数以及其他一些不太为人所知的 R 函数，Rchaeology<sup>9</sup> 教程值得一读。

有趣的是，我们还在 `%=%` 函数内部定义了函数 **recursive_assign**。R 和 Python 都支持一等函数的概念。更具体地说，R/Python 中的函数是一个对象，它可以：

- 1. 存储为变量；
- 2. 作为函数参数传递；
- 3. 从函数中返回。

**recursive_assign** 函数背后的核心思想是深度优先搜索（DFS），这是一种基本的图遍历算法<sup>10</sup>。在 **recursive_assign** 函数的上下文中，我们使用 DFS 来遍历通过调用 **substitute(left)** 创建的 **left** 参数的解析树。

## 1.7 R/PYTHON 中的面向对象编程（OOP）

我们上面编写的所有代码都遵循过程式编程范式<sup>11</sup>。我们也可以在 R/Python 中进行函数式编程（FP）和面向对象编程（OOP）。在本节中，让我们专注于 R/Python 中的 OOP。

类是 OOP 中的关键概念。在 R 中，有两个常用的内置系统来定义类，即 S3 和 S4。此外，还有一个外部包 R6<sup>12</sup>，它定义了 R6 类。S3 是一个轻量级系统，但其风格与许多其他编程语言中的 OOP 相当不同。S4 系统比 S3 更好地遵循了现代面向对象编程的原则。然而，S4 类的使用相当繁琐。我将忽略 S3/S4，介绍更接近 Python 中类的 R6。

让我们在 R/Python 中构建一个类来表示复数。

```r
> library(R6) # load the R6 package
> 
> Complex = R6Class("Complex",
+   public = list( # only elements declared in this list are
+     accessible by the object of this class
+     real = NULL,
+     imag = NULL,
+     # the initialize function would be called automatically when
+     initialize = function(real, imag){
+         # call functions to change real and imag values
+         self$set_real(real)
+         self$set_imag(imag)
+     },
+     # define a function to change the real value
+     set_real = function(real){
+         self$real=real
+     },
+     # define a function to change the imag value
+     set_imag = function(imag){
+         self$imag = imag
+     },
+     # override print function
+     print = function(){
+         cat(paste0(as.character(self$real),'+',as.character(self$imag),'j'),'\n')
+     }
+   )
+ )
> # let's create a complex number object based on the Complex
> x = Complex$new(1,2)
> x
1+2j
> x$real # the public attributes of x could be accessed by $
[1] 1
```

```python
>>> class Complex:
...     # the __init__ function would be called automatically when
...     def __init__(self, real, imag):
...         self.real = real
...         self.imag = imag
...
...     def __repr__(self):
...         return "{0}+{1}j".format(self.real, self.imag)
...
>>> x = Complex(1,2)
>>> x
1+2j
>>> x.real # different from the $ operator in R, here we use .
    to access the attribute of an object
1
```

通过重写 R6 类中的 print 函数，我们可以让对象以 **real+imag j** 的格式打印。为了在 Python 中实现相同的效果，我们重写了 `__repr__` 方法。在 Python 中，我们将类中定义的函数称为方法。重写方法意味着更改其某个祖先提供的方法的实现。要理解 OOP 中的祖先概念，需要理解继承<sup>13</sup>的概念。

你可能对方法周围的双下划线感到好奇，例如 `__init__` 和 `__repr__`。这些方法被称为特殊方法<sup>14</sup>。在 Python 代码中特殊方法 `__repr__` 的定义中，使用了 `str` 对象<sup>15</sup>的 `format` 方法。

如果我们在合适的场景中使用特殊方法，它们会非常方便。例如，我们可以使用特殊方法 `__add__` 为上面定义的 **Complex** 类实现 `+` 运算符。

```python
>>> class Complex:
...     def __init__(self, real, imag):
...         self.real = real
...         self.imag = imag
...     def __repr__(self):
...         return "{0}+{1}j".format(self.real, self.imag)
...     def __add__(self, another):
...         return Complex(self.real + another.real, self.imag + another.imag)
...
>>> x = Complex(1,2)
>>> y = Complex(2,4)
>>> x+y # + operator works now
3+6j
```

我们也可以像在 Python 中那样，为 R 中的 **Complex** 类实现 `+` 运算符。

<sup>9</sup>https://cran.r-project.org/web/packages/rockchalk/vignettes/Rchaeology.pdf
<sup>10</sup>https://en.wikipedia.org/wiki/Depth-first_search
<sup>11</sup>https://en.wikipedia.org/wiki/Comparison_of_programming_paradigms
<sup>12</sup>https://cran.r-project.org/web/packages/R6/index.html
<sup>13</sup>https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)
<sup>14</sup>https://docs.python.org/3/reference/datamodel.html#specialnames
<sup>15</sup>https://docs.python.org/3.7/library/string.html

### 1.7.1 Python中的成员可访问性

在一些编程语言中，类的成员（变量或方法）可以使用访问修饰符进行声明，这些修饰符指定了成员的可访问性或作用域。在Python中，类成员没有显式的访问修饰符，但仍然可以指定其可访问性。默认情况下，类成员可以在类定义内部或外部被访问。如果成员的名称以单个下划线开头，按照约定，该成员不应在类定义外部被访问，但这并非强制执行。如果成员的名称以双下划线开头，成员名称会被修饰（name mangling），因此无法在类定义外部通过其原始名称访问该成员。但在类定义内部，这些变量始终可以被访问。让我们看下面的例子。

```python
>>> class ProtectedMemberClass:
    """
    _x and _func1 are protected and are recommended not to
    be accessed out of the class definition, but not enforced.
    __y and __func2 are private and the names would be
    mangled
    """
    def __init__(self, val1, val2):
        self._x = val1
        self.__y = val2
    def _func1(self):
        print("protected _func1 called")
    def __func2(self):
        print("private __func2 called")
    def func3(self):
        # inside the class definition, we can access all
        # these members
        print("self._x is {0} and self.__y is{1}".format(
            self._x, self.__y))
        self._func1()
        self.__func2()

>>> p = ProtectedMemberClass(0, 1)
>>> p._x
0
>>> p.__y
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'ProtectedMemberClass' object has no attribute '__y'
>>> p._func1()
protected _func1 called
>>> p.__func2()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'ProtectedMemberClass' object has no attribute '__func2'
>>> p.func3()
self._x is 0 and self.__y is1
protected _func1 called
private __func2 called
```

在这个例子中，当我们尝试在类定义外部访问`__y`或`__func2`时，会抛出一个错误。但它们在类定义内部是可访问的，这些字段通常被称为私有字段。

## 1.8 其他事项

还有一些我到目前为止没有讨论的项目，它们对于掌握R/Python也很重要。

### 1.8.1 包/模块安装

- 在R中使用`install.packages()`函数
- 使用R IDE安装包
- 在Python中使用`pip`安装模块

### 1.8.2 虚拟环境

虚拟环境是管理Python依赖项的工具。在Python中有多种创建虚拟环境的方法。我建议使用Python 3自带的`venv`模块。不幸的是，据我所知，R中没有类似真正的虚拟环境的东西，尽管有不少管理工具/包。

### 1.8.3 <- 与 =

如果你之前了解过R，你可能听说过使用`<-`而不是`=`进行赋值的建议。让我们看一个例子，看看在赋值时`<-`何时会产生影响。

```r
> x=1
> a=list(x <- 2)
> a
[[1]]
[1] 2
> x
[1] 2
```

```r
> x=1
> a=list(x = 2)
> a
$x
[1] 2
> x
[1] 1
```

18 https://packaging.python.org/tutorials/installing-packages/
19 https://google.github.io/styleguide/Rguide.xml

# 36 ■ 数据科学之旅：并行学习R和Python

# 第2章

## R/Python编程进阶

我们在上一章学习了R/Python编程的许多基础知识。我希望本章可以作为中级R/Python编程教程。有几个主题需要涵盖，包括调试、向量化以及R/Python的一些其他有用特性。

## 2.1 使用R/Python脚本

在第1章中，我们在R/Python的交互模式下编写代码。当我们处理实际项目时，使用集成开发环境（IDE）是更务实的选择。R IDE的选择不多，其中RStudio¹是我目前使用过的最好的。至于Python，我推荐Visual Studio Code²或PyCharm³。当然，你也可以使用任何文本编辑器来编写R/Python脚本。

让我们编写一个简单的脚本，在R/Python中打印**Hello World!**。我在磁盘上创建了一个目录**chapter2**，R脚本是用文本编辑器创建的，然后保存为**hello_world.R**，Python脚本创建并保存为**hello_world.py**，都在该目录内。

```
chapter2/hello_world.R
1 print("Hello World!")
```

```
chapter2/hello_world.py
1 print("Hello World!")
```

运行R脚本有几种方法。例如，我们可以使用`r -f filename`命令从控制台运行脚本。我们也可以从控制台使用`Rscript filename`命令。如果我们使用`r -f filename`运行脚本，脚本的内容也会被打印出来。使用`Rscript filename`时，脚本内容不会被打印。此外，我们可以打开R交互会话并使用`source()`函数。至于Python脚本，我们可以从控制台运行它。

```
chapter2 $ls
hello_world.R hello_world.py
chapter2 $r -f hello_world.R
> print("Hello World!")
[1] "Hello World!"

chapter2 $r
> source('hello_world.R')
[1] "Hello World!"
```

```
chapter2 $ls
hello_world.R hello_world.py

chapter2 $python3.7 hello_world.py
Hello World!
```

下面是另一个脚本示例，我们首先创建一个函数来打印三角形，然后调用该函数进行打印。

```r
# define a function to print triangle
print_triangle = function(n){
  for (i in 1:n){
    print(strrep("*",i))
  }
}
# call the function for printing
print_triangle(5)
```

```python
# define a function to print triangle
def print_triangle(n):
  for i in range(n+1):
    print("*"*i)
# now we call the function
print_triangle(5)
```

让我们运行这两个脚本看看结果。

```
chapter2 $Rscript print_triangle.R
[1] "*"
[1] "**"
[1] "***"
[1] "****"
[1] "*****"
```

```
chapter2 $python print_triangle.py

*
**
***
****
*****
```

使用脚本的主要原因是我们不想将自己局限于将R/Python用作基本计算器。在脚本中，我们可以放入任意多行的R/Python代码。在Python中，脚本也被称为模块。通常可以看到一个项目由多个脚本组成，以更好地组织代码结构。例如，在一个数据科学项目中，数据加载/清理函数可以组织在一个脚本中，模型构建函数可以组织在另一个脚本中。模型测试/验证也可以有自己的脚本。将不同的脚本放入目录也是有效的。例如，下面是一个小型项目的目录结构。

```
toy_project/
|-- src
|   |-- data_processing
|   |   |-- data_clean.R
|   |   |-- data_clean.py
|   |-- model_building
|   |   |-- linear_model.R
|   |   |-- linear_model.py
|   |   |-- tree_model.R
|   |   |-- tree_model.py
|   |-- model_validation
|-- test
```

我们可以将脚本相应地放入这些目录中。请注意，这个小型项目仅用于说明，你的项目不需要遵循这个小型项目的结构。

将函数放入不同脚本的一个直接问题是找出R/Python如何找到/使用在另一个脚本中定义的函数。例如，在**linear_model.R**脚本中，我们需要调用在**data_clean.R**中定义的函数**impute**。解决方案是R中的**source**函数和Python中的**import**语句。在R中，使用文件路径进行sourcing很简单。然而，在Python中使用**source**有一些注意事项，这超出了本书的范围。

当我们使用IDE（RStudio或Visual Studio Code）时，我们不仅可以处理脚本，还可以处理项目。但项目与编程语言本身无关。项目是特定于IDE的。例如，使用RStudio我们可以创建一个RStudio项目来组织脚本以及一些配置⁴。要处理特定于IDE的项目，应该安装该IDE。但运行脚本不需要任何IDE，因为我们甚至可以通过命令行界面运行脚本。

⁴ https://support.rstudio.com/hc/en-us/articles/200526207-Using-Projects

## 2.2 在 R/Python 中调试

调试是编程中最重要的环节之一。编程中的调试是什么？我们编写的程序可能包含错误/缺陷，而调试是一个逐步查找并移除这些错误/缺陷以获得预期结果的过程。

如果你足够聪明，或者错误/缺陷足够明显，那么你完全可以在脑海中调试程序，而无需使用计算机。但通常情况下，我们需要一些工具/技术来辅助调试。

### 2.2.1 打印

大多数编程语言都提供了打印功能，这是一种自然的调试方式。通过尝试在不同位置放置 **print** 语句，我们最终可能捕获到错误/缺陷。当我使用 **print** 进行调试时，感觉就像在玩扫雷游戏。在 Python 中，有一个名为 **logging**<sup>5</sup> 的模块，可以像 **print** 函数一样用于调试，但方式更为优雅。

### 2.2.2 R 中的浏览器和 Python 中的 pdb

在 R 中，有一个函数 **browser()**，它可以中断执行并允许检查当前环境。类似地，Python 中有一个模块 **pdb**，它提供了更多的调试功能。我们将只关注 **browser()** 和 **pdb** 模块中 **set_trace()** 函数的基本用法。使用 **print()** 与使用 **browser()** 和 **set_trace()** 进行调试的根本区别在于，后者允许我们以交互模式进行调试。

让我们编写一个函数，它接受一个已排序的向量/列表 **v** 和一个目标值 **x** 作为输入，并返回该向量/列表中最左侧的索引 **pos**，使得 **v[pos]>=x**。由于 **v** 已经排序，我们可以简单地从左到右遍历它来找到 **pos**。

```
chapter2/find_pos.R
1 find_pos=function(v,x){
2   for (i in 1:length(v)){
3     if (v[i]>=x){
4       return(i)
5     }
6   }
7 }
8 
9 v=c(1,2,5,10)
10 print(find_pos(v,-1))
11 print(find_pos(v,4))
12 print(find_pos(v,11))
```

```
chapter2/find_pos.py
1 def find_pos(v,x):
2   for i in range(len(v)):
3     if v[i]>=x:
4       return i
5 
6 v=[1,2,5,10]
7 print(find_pos(v,-1))
8 print(find_pos(v,4))
9 print(find_pos(v,11))
```

> 5https://docs.python.org/3/library/logging.html

现在让我们运行这两个脚本。

```
chapter2 $r
> source('find_pos.R')
[1] 1
[1] 3
NULL
```

```
chapter2 $python3.7 find_pos.py
0
2
None
```

当 x=11 时，函数在 R 中返回 NULL，在 Python 中返回 None，因为 v 中没有大于 x 的元素。上述实现很简单，但效率不高。如果你有一些数据结构和算法的背景知识，你可能知道这个问题可以通过二分查找来解决。二分查找的核心思想源于分治法⁶的概念。由于 v 已经排序，我们可以通过从中间切割将其分成两个分区，从而得到左分区和右分区。v 已排序意味着左分区和右分区也都是已排序的。如果目标值 x 大于左分区最右侧的元素，我们可以直接丢弃左分区，并在右分区中搜索 x。否则，我们可以丢弃右分区，并在左分区中搜索 x。一旦确定了要搜索哪个分区，我们就可以递归地应用这个想法，这样在每一步中都将 v 的大小减半。如果 v 的长度记为 n，用大 O 表示法⁷来说，二分查找的运行时间复杂度是 O(log n)，而 for 循环实现的复杂度是 O(n)。

下面的代码实现了我们问题的二分查找解决方案。（用递归实现更直观，但这里我用迭代方式编写，因为 R/Python 不支持尾递归优化⁸。）

```
chapter2/find_binary_search_buggy.R
binary_search_buggy=function(v, x){
  start = 1
  end = length(v)
  while (start<end){
    mid = (start+end) %/% 2 # %/% 是整除运算符
    if (v[mid]>=x){
      end = mid
    }else{
      start = mid+1
    }
  }
  return(start)
}
v=c(1,2,5,10)
print(binary_search_buggy(v,-1))
print(binary_search_buggy(v,5))
print(binary_search_buggy(v,11))
```

```
Python chapter2/find_binary_search_buggy.py
1  def binary_search_buggy(v, x):
2    start, end = 0, len(v)-1
3    while start<end:
4      mid = (start+end)//2  # // 是整除运算符
5      if v[mid]>=x:
6        end = mid
7      else:
8        start = mid+1
9    return start
10
11  v=[1,2,5,10]
12  print(binary_search_buggy(v,-1))
13  print(binary_search_buggy(v,5))
14  print(binary_search_buggy(v,11))
```

现在让我们运行这两个二分查找脚本。

```
chapter2 $r
> source('binary_search_buggy.R')
[1] 1
[1] 3
[1] 4
```

```
chapter2 $python3.7 binary_search_buggy.py
0
2
3
```

当 x=11 时，二分查找解决方案没有按预期工作。我们编写两个新脚本。

```
R chapter2/find_binary_search_buggy_debug.R
1  binary_search_buggy=function(v, x){
2    browser()
3    start = 1
4    end = length(v)
5    while (start<end){
6      mid = (start+end)
7      if (v[mid]>=x){
8        end = mid
9      }else{
10        start = mid+1
11      }
12    }
13    return(start)
14  }
15  v=c(1,2,5,10)
16  print(binary_search_buggy(v, 11))
```

```
Python chapter2/find_binary_search_buggy_debug.py
1  from pdb import set_trace
2  def binary_search_buggy(v, x):
3    set_trace()
4    start, end = 0, len(v)-1
5    while start<end:
6      mid = (start+end)//2
7      if v[mid]>=x:
8        end = mid
9      else:
10        start = mid+1
11    return start
12
13  v=[1,2,5,10]
14  print(binary_search_buggy(v,11))
```

让我们尝试借助 browser() 和 set_trace() 来调试程序。

```
R
> source('binary_search_buggy_debug.R')
Called from: binary_search_buggy(v, 11)
Browse[1]> ls()
[1] "v" "x"
Browse[1]> n
debug at binary_search_buggy_debug.R#3: start = 1
Browse[2]> n
debug at binary_search_buggy_debug.R#4: end = length(v)
Browse[2]> n
debug at binary_search_buggy_debug.R#5: while (start < end) {
    mid = (start + end)%/%2
    if (v[mid] >= x) {
        end = mid
    }
    else {
        start = mid + 1
    }
}
Browse[2]> n
debug at binary_search_buggy_debug.R#6: mid = (start + end)%/%2
Browse[2]> n
debug at binary_search_buggy_debug.R#7: if (v[mid] >= x) {
    end = mid
} else {
    start = mid + 1
}
Browse[2]> n
debug at binary_search_buggy_debug.R#10: start = mid + 1
Browse[2]> n
debug at binary_search_buggy_debug.R#5: (while) start < end
Browse[2]> n
debug at binary_search_buggy_debug.R#6: mid = (start + end)%/%2
Browse[2]> n
debug at binary_search_buggy_debug.R#7: if (v[mid] >= x) {
    end = mid
} else {
    start = mid + 1
}
Browse[2]> n
debug at binary_search_buggy_debug.R#10: start = mid + 1
Browse[2]> n
debug at binary_search_buggy_debug.R#5: (while) start < end
Browse[2]> start
[1] 4
Browse[2]> n
debug at binary_search_buggy_debug.R#13: return(start)
Browse[2]> n
[1] 4
```

在上面的 R 代码片段中，我们将 `browser()` 函数放在了函数 `binary_search_buggy` 的顶部。然后当我们调用该函数时，就进入了调试环境。通过调用 `ls()`，我们看到了当前调试作用域中的所有变量，即 `v` 和 `x`。输入 `n` 将执行下一条语句。输入几次 `n` 后，我们最终退出了 while 循环，因为 `start = 4`，使得 `start < end` 为假。结果，函数只返回了 start 的值，即 4。要退出调试环境，我们可以输入 Q；要继续执行，我们可以输入 c。

根本原因是我们没有正确处理目标值 x 大于 v 中最后一个/最大元素的边界情况。

让我们使用 pdb 模块调试 Python 函数。

```
python
chapter2 $python3.7 binary_search_buggy_debug.py
> chapter2/binary_search_buggy_debug.py(4)binary_search_buggy()
-> start,end = 0,len(v)-1
(Pdb) n
> chapter2/binary_search_buggy_debug.py(5)binary_search_buggy()
-> while start<end:
(Pdb) l
  1    from pdb import set_trace
  2    def binary_search_buggy(v,x):
  3        set_trace()
  4        start,end = 0,len(v)-1
  5  ->    while start<end:
  6            mid = (start+end)//2
  7            if v[mid]>=x:
  8                end = mid
  9            else:
 10                start = mid+1
 11        return start
(Pdb) b 7
Breakpoint 1 at chapter2/binary_search_buggy_debug.py:7
(Pdb) c
> chapter2/binary_search_buggy_debug.py(7)binary_search_buggy()
-> if v[mid]>=x:
(Pdb) c
> chapter2/binary_search_buggy_debug.py(7)binary_search_buggy()
-> if v[mid]>=x:
(Pdb) mid
2
(Pdb) n
> chapter2/binary_search_buggy_debug.py(10)binary_search_buggy()
-> start = mid+1
(Pdb) n
> chapter2/binary_search_buggy_debug.py(5)binary_search_buggy()
-> while start<end:
(Pdb) start
3
(Pdb) n
```

⁶https://en.wikipedia.org/wiki/Divide-and-conquer_algorithm
⁷https://en.wikipedia.org/wiki/Big_O_notation
⁸https://en.wikipedia.org/wiki/Tail_call

## 2.3 基准测试

基准测试，指的是测量一段程序的整体运行时间。还有一个与基准测试相关的术语叫做性能分析。但性能分析更为复杂，因为它通常旨在理解程序的行为，并根据操作耗时对程序进行优化。

在 R 中，我喜欢使用 **microbenchmark** 包。而在 Python 中，当我们想要对一小段 Python 代码进行基准测试时，**timeit** 模块是一个很好的工具。

如前所述，二分查找的运行时间复杂度优于 for 循环查找。我们可以通过基准测试来比较这两种算法。

```R
# chapter2/benchmark.R
library(microbenchmark)
source('binary_search.R')
source('find_pos.R')

v=1:10000

# call each function 1000 times;
# each time we randomly select an integer as the target value

# for-loop solution
set.seed(2019)
print(microbenchmark(find_pos(v, sample(10000,1)),times=1000))
# binary-search solution
set.seed(2019)
print(microbenchmark(binary_search(v, sample(10000,1)),times=1000))
```

在上面的 R 代码中，**times=1000** 表示我们希望在基准测试过程中调用该函数 **1000** 次。`sample()` 函数用于从一组元素中抽取样本。具体来说，我们向 `sample()` 传递参数 **1** 以抽取单个元素。这是本书中第一次使用 `set.seed()` 函数。在 R/Python 中，我们基于伪随机数生成器（PRNG）算法⁹来生成随机数。PRNG 生成的数字序列完全由一个初始值（即种子）决定。每当程序涉及使用 PRNG 时，最好设置种子以获得可复现的结果（参见下面的示例）。

```R
> set.seed(2019)
> rnorm(1)
[1] 0.7385227
> set.seed(2019)
> rnorm(1)
[1] 0.7385227
```

```R
> set.seed(2019)
> rnorm(1)
[1] 0.7385227
> rnorm(1)
[1] -0.5147605
```

现在让我们运行 R 脚本来查看基准测试结果。

```R
> source('benchmark.R')
Unit: microseconds
                     expr      min       lq     mean   median       uq      max
find_pos(v, sample(10000, 1)) 3.96 109.5385 207.6627 207.5565 307.8875 536.171
neval
1000
Unit: microseconds
                     expr      min       lq     mean   median       uq      max
binary_search(v, sample(10000, 1)) 5.898 6.3325 14.2159 6.6115 7.3635 6435.57
neval
1000
```

⁹https://en.wikipedia.org/wiki/Pseudorandom_number_generator

根据基准测试结果，binary_search 解决方案效率高得多。在 Python 中进行相同的基准测试有点复杂。

```python
# chapter2/benchmark.py
from binary_search import binary_search
from find_pos import find_pos
import timeit
import random

v=list(range(1,10001))

def test_for_loop(n):
    random.seed(2019)
    for _ in range(n):
        find_pos(v, random.randint(1,10000))

def test_bs(n):
    random.seed(2019)
    for _ in range(n):
        binary_search(v, random.randint(1,10000))

# for-loop solution
print(timeit.timeit('test_for_loop(1000)',setup='from __main__ import test_for_loop',number=1))
# binary_search solution
print(timeit.timeit('test_bs(1000)',setup='from __main__ import test_bs',number=1))
```

上面 Python 代码中最有趣的部分是 `from __main__ import`。我们暂时忽略它；稍后会重新讨论。

以下是 Python 中的基准测试结果（单位为秒）。

```bash
# chapter2 $python3 benchmark.py
0.284618441
0.003966589000000002
```

## 2.4 向量化

在并行计算中，自动向量化[^10] 指的是将标量实现的程序转换为向量实现，后者通过具有自动向量化功能的编译器同时处理多对操作数。例如，让我们在 C 语言中计算两个相同长度的数组 **x** 和 **y** 的逐元素和。

[^10]: https://en.wikipedia.org/wiki/Automatic_vectorization

```c
int x[4] = {1,2,3,4};
int y[4] = {0,1,2,3};
int z[4];
for (int i=0;i<4;i++){
    z[i]=x[i]+y[i];
}
```

上面的 C 代码可能会被编译器向量化，使得实际执行的迭代次数可能少于 4 次。如果一次处理 4 对操作数，则只会进行 1 次迭代。在 C 等一些语言中，自动向量化可能会使程序运行得更快。然而，当我们谈论 R/Python 中的向量化时，它与自动向量化不同。R/Python 中的向量化通常指的是为避免 for 循环而付出的人力。首先，让我们看一些关于 for 循环如何可能拖慢 R/Python 程序的例子。

```R
# chapter2/vectorization_1.R
library(microbenchmark)

# generate n standard normal r.v
rnorm_loop = function(n){
x=rep(0,n)
for (i in 1:n) {x[i]=rnorm(1)}
}

rnorm_vec = function(n){
x=rnorm(n)
}

n=100
# for loop
print(microbenchmark(rnorm_loop(n),times=1000))
# vectorize
print(microbenchmark(rnorm_vec(n),times=1000))
```

在我的本地机器上运行 R 代码会产生以下结果。

```R
> source('vectorization_1.R')
Unit: microseconds
expr min lq mean median uq max neval
rnorm_loop(n) 131.622 142.699 248.7603 145.3995 270.212 16355.6 1000
Unit: microseconds
expr min lq mean median uq max neval
rnorm_vec(n) 6.696 7.128 10.87463 7.515 8.291 2422.338 1000
```

```python
import timeit
import numpy as np

def rnorm_for_loop(n):
    x=[0]*n # create a list with n 0s
    np.random.seed(2019)
    for _ in range(n):
        np.random.normal(0,1,1)

def rnorm_vec(n):
    np.random.seed(2019)
    x = np.random.normal(0,1,n)

print("for loop")
print(f'{timeit.timeit("rnorm_for_loop(100)",setup="from __main__ import rnorm_for_loop",number=1000):.6f} seconds')
print("vectorized")
print(f'{timeit.timeit("rnorm_vec(100)",setup="from __main__ import rnorm_vec",number=1000):.6f} seconds')
```

请注意，在这个 Python 示例中，我们使用的是 numpy 模块的 random 子模块，而不是内置的 random 模块，因为 random 模块没有提供向量化的随机数生成函数。在我的本地机器上运行 Python 代码得到以下结果。

```bash
chapter2 $python3.7 vectorization_1.py
for loop
0.258466 seconds
vectorized
0.008213 seconds
```

此外，`timeit.timeit` 测量的是运行主语句 `number` 次的总时间，而不是每次运行的平均时间。

无论是在 R 还是 Python 中，随机正态随机变量（r.v.）的向量化版本都比标量版本快得多。值得注意的是 Python 代码中 `print(f'')` 语句的用法，这与我们在第 1 章中打印 `Complex` 类对象的方式不同。在上面的代码中，我们使用了 `f-string`<sup>11</sup>，这是一种以 'f' 为前缀的字面字符串，其中包含在 {} 内的表达式，这些表达式将被替换为它们的值。`f-string` 是自 Python 3.6 引入的一项特性。

同样值得注意的是，R 中许多内置函数已经是向量化的，例如基本算术运算符、比较运算符、`ifelse()`、逐元素逻辑运算符 `&`、`|`。但逻辑运算符 `&&`、`||` 并非向量化。

除了向量化之外，还有一些内置函数可能有助于避免使用 for 循环。例如，在 R 中我们可能可以使用 `apply` 系列函数来替代 for 循环；而在 Python 中 `map()` 函数也可能很有用。在 Python 的 `pandas` 模块中，也大量使用了 `map/apply` 方法。但总的来说，使用 `apply/map` 函数与性能提升关系不大或毫无关系。然而，适当使用此类函数可能有助于提高程序的可读性。与 R 中的 `apply` 系列函数相比，我认为 `do.call()` 函数在实践中更为实用。我们稍后会花一些时间讨论 `do.call()`。

## 应用 - Biham-Middleton-Levine (BML) 交通模型

考虑到向量化在科学编程中的重要性，让我们通过 Biham-Middleton-Levine (BML) 交通模型<sup>12</sup> 来进一步熟悉向量化。BML 模型在现代交通流研究中非常重要，因为它展示了从自由流动状态到完全拥堵状态的急剧相变。一个简化的 BML 模型可以描述如下：

- 初始化在一个二维网格上，每个网格点要么是空的，要么被一个彩色粒子（蓝色或红色）占据；
- 粒子在初始化时根据均匀分布随机分布；两种颜色的粒子均匀分布。
- 在偶数时间步，所有蓝色粒子尝试向上移动一个网格点，如果要占据的网格点不为空，则尝试失败；
- 在奇数时间步，所有红色粒子尝试向右移动一个网格点，如果要占据的网格点不为空，则尝试失败；
- 假设网格是周期性的，这意味着当一个粒子移出网格时，它将从相反的一侧进入网格。

<sup>11</sup>https://www.python.org/dev/peps/pep-0498/
<sup>12</sup>https://en.wikipedia.org/wiki/Biham-Middleton-Levine_traffic_model

上述指定的 BML 模型在 R/Python 中实现如下，以说明向量化的用法。

```
chapter2/BML.R
1 library(R6)
2 BML = R6Class(
3   "BML",
4   public = list(
5     # alpha is the parameter of the uniform distribution to
6     # control particle distribution's density
7     # m*n is the dimension of the lattice
8     alpha = NULL,
9     m = NULL,
10    n = NULL,
11    lattice = NULL,
12    initialize = function(alpha, m, n) {
13      self$alpha = alpha
14      self$m = m
15      self$n = n
16      self$initialize_lattice()
17    },
18    initialize_lattice = function() {
19      # 0 -> empty site
20      # 1 -> blue particle
21      # 2 -> red particle
22      u = runif(self$m * self$n)
23      # the usage of L is to make sure the elements in particles
24      # are of type integer;
25      # otherwise they would be created as double
26      particles = rep(0L, self$m * self$n)
27      # doing inverse transform sampling
28      particles[(u > self$alpha) &
29                (u <= (self$alpha + 1.0) / 2)] = 1L
30      particles[u > (self$alpha + 1.0) / 2] = 2L
31      self$lattice = array(particles, c(self$m, self$n))
32    },
33    odd_step = function() {
34      blue.index = which(self$lattice == 1L, arr.ind = TRUE)
35      # make a copy of the index
36      blue.up.index = blue.index
37      # blue particles move 1 site up
38      blue.up.index[, 1] = blue.index[, 1] - 1L
39      # periodic boundary condition
40      blue.up.index[blue.up.index[, 1] == 0L, 1] = self$m
41      # find which moves are feasible
42      blue.movable = self$lattice[blue.up.index] == 0L
43      # move blue particles one site up
44      # drop=FALSE prevents the 2D array degenerates to 1D array
45      self$lattice[blue.up.index[blue.movable, , drop = FALSE]]
46          = 1L
47      self$lattice[blue.index[blue.movable, , drop = FALSE]] = 0L
48    },
49    even_step = function() {
50      red.index = which(self$lattice == 2L, arr.ind = TRUE)
51      # make a copy of the index
52      red.right.index = red.index
53      # red particles move 1 site right
54      red.right.index[, 2] = red.index[, 2] + 1L
55      # periodic boundary condition
56      red.right.index[red.right.index[, 2] == (self$n + 1L), 2]
57          = 1L
58      # find which moves are feasible
59      red.movable = self$lattice[red.right.index] == 0L
60      # move red particles one site right
61      self$lattice[red.right.index[red.movable, , drop = FALSE]]
62          = 2L
63      self$lattice[red.index[red.movable, , drop = FALSE]] = 0L
64    }
65  )
66 )
```

现在我们可以使用上面的 R 代码在一个 5 × 5 的网格上创建一个简单的 BML 系统。

```
R
1 > source('BML.R')
2 > set.seed(2019)
3 > bml=BML$new(0.4,5,5)
4 > bml$lattice
5      [,1] [,2] [,3] [,4] [,5]
6 [1,]    2    0    2    1    1
7 [2,]    2    2    1    0    1
8 [3,]    0    0    0    2    2
9 [4,]    1    0    0    0    0
10 [5,]    0    1    1    1    0
11 > bml$odd_step()
12 > bml$lattice
     [,1] [,2] [,3] [,4] [,5]
[1,]    2    0    2    1    0
[2,]    2    2    1    0    1
[3,]    1    0    0    2    2
[4,]    0    1    1    1    0
[5,]    0    0    0    0    1
> bml$even_step()
> bml$lattice
     [,1] [,2] [,3] [,4] [,5]
[1,]    0    2    2    1    0
[2,]    2    2    1    0    1
[3,]    1    0    0    2    2
[4,]    0    1    1    1    0
[5,]    0    0    0    0    1
```

在初始化步骤中，我们使用了逆变换采样方法<sup>13</sup> 来生成每个网格点的状态。逆变换采样方法是一种基本但强大的方法，用于从给定其累积分布函数（CDF）的任何概率分布生成随机变量。我们将在第 4 章中进一步讨论采样技术。

```
python
import numpy as np

class BML:
    def __init__(self, alpha, m, n):
        self.alpha = alpha
        self.shape = (m, n)
        self.initialize_lattice()

    def initialize_lattice(self):
        u = np.random.uniform(0.0, 1.0, self.shape)
        # instead of using default list, we use np.array to
        # create the lattice
        self.lattice = np.zeros_like(u, dtype=int)
        # the parentheses below can't be ignored
        self.lattice[(u > self.alpha) & (u <= (1.0+self.alpha)
            /2.0)] = 1
        self.lattice[u > (self.alpha+1.0)/2.0] = 2

    def odd_step(self):
        # please note that np.where returns a tuple which is
        # immutable
        blue_index = np.where(self.lattice == 1)
        blue_index_i = blue_index[0] - 1
        blue_index_i[blue_index_i < 0] = self.shape[0]-1
        blue_movable = self.lattice[(blue_index_i, blue_index
            [1])] == 0
        self.lattice[(blue_index_i[blue_movable],
                     blue_index[1][blue_movable])] = 1
        self.lattice[(blue_index[0][blue_movable],
                     blue_index[1][blue_movable])] = 0

    def even_step(self):
        red_index = np.where(self.lattice == 2)
        red_index_j = red_index[1] + 1
        red_index_j[red_index_j == self.shape[1]] = 0
        red_movable = self.lattice[(red_index[0], red_index_j)]
            == 0
        self.lattice[(red_index[0][red_movable],
                     red_index_j[red_movable])] = 2
        self.lattice[(red_index[0][red_movable],
                     red_index[1][red_movable])] = 0
```

Python 实现也已给出。

```
R
1  >>> import numpy as np
2  >>> np.random.seed(2019)
3  >>> from BML import BML
4  >>> bml=BML(0.4,5,5)
5  >>> bml.lattice
6  array([[2, 0, 1, 1, 2],
7         [0, 2, 2, 2, 1],
8         [1, 0, 0, 2, 0],
9         [2, 0, 1, 0, 2],
10        [1, 1, 0, 2, 1]])
11 >>> bml.odd_step()
12 >>> bml.lattice
13 array([[2, 0, 0, 1, 2],
14        [1, 2, 2, 2, 1],
15        [0, 0, 1, 2, 0],
16        [2, 1, 0, 0, 2],
17        [1, 0, 1, 2, 1]])
18 >>> bml.even_step()
19 >>> bml.lattice
20 array([[0, 2, 0, 1, 2],
```

<sup>13</sup>https://en.wikipedia.org/wiki/Inverse_transform_sampling

## 2.5 R/Python中的尴尬并行性

根据维基百科<sup>14</sup>的解释，单线程是指一次处理一个命令，其对立面是多线程。进程是由一个或多个线程执行的计算机程序实例<sup>15</sup>。多线程与并行不同。在单处理器环境中，处理器可以在不同线程之间切换执行，从而导致并发执行。然而，一个多线程进程也可能在多处理器环境中运行，每个线程在单独的处理器上执行，从而导致并行执行。

R和Python都是单线程的。在Python中，有一个**threading**包<sup>16</sup>，它支持在单核上进行多线程处理。这可能适用于某些特定任务。例如，在网络爬虫中，如果下载时间超过了CPU处理时间，单核上的多线程可能能够加速程序。

现在我们来谈谈通过多进程实现的尴尬并行性。尴尬并行问题是指几乎不需要或完全不需要努力就能将问题分解为多个并行任务的问题<sup>17</sup>。在R中，有各种支持在多个CPU核心上进行多进程的包，例如**parallel**包，这是我最喜欢的包。在Python中，也有一些可用的模块，如**multiprocessing**、**joblib**和**concurrent.futures**。

让我们看看一个将尴尬并行性应用于使用蒙特卡洛模拟<sup>18</sup>计算π的应用。

## 应用 - 通过并行化使用蒙特卡洛模拟估计π

蒙特卡洛模拟提供了一种简单直接的方法来估计π。我们知道半径为1的圆的面积就是π。因此，我们可以将原始的π计算问题转化为一个新问题，即如何计算半径为1的圆的面积。我们也知道边长为2的正方形的面积等于4。因此，π可以计算为4r<sub>c/s</sub>，其中r<sub>c/s</sub>表示半径为1的圆与边长为2的正方形的面积之比。现在的问题是如何计算比率r<sub>c/s</sub>？当我们随机向正方形内投掷n个点，其中m个点落在内切圆内（见图2.1），那么我们可以将比率估计为m/n。因此，π的一个自然估计值是4m/n。这个问题本质上是一个尴尬并行问题。让我们看看如何在R/Python中实现这个想法。

```
R
library(parallel)
count_inside_point = function(n){
  m = 0
  for (i in 1:n){
    p_x = runif(1, -1, 1)
    p_y = runif(1, -1, 1)
    if (p_x^2 + p_y^2 <=1){
      m = m+1
    }
  }
  m
}

# 现在让我们使用mcapply进行并行化
generate_points_parallel = function(n){
  # detectCores()返回可用的核心数
  # 我们将任务分配给每个核心
  unlist(mclapply(X = rep(n %/% detectCores(), detectCores()),
                  FUN=count_inside_point))
}

# 现在让我们使用向量化
generate_points_vectorized = function(n){
  p = array(runif(n*2,-1,1), c(n,2))
  sum((p[,1]^2+p[,2]^2)<=1)
}

pi_naive = function(n) cat('naive: pi -', 4*count_inside_point(n)/n, '\n')

pi_parallel = function(n) cat('parallel: pi -', 4*sum(generate_points_parallel(n))/n, '\n')

pi_vectorized = function(n) cat('vectorized: pi -', 4*sum(generate_points_vectorized(n))/n, '\n')
```

在上面的R代码片段中，我们使用了函数**mclapply**，该函数目前在某些操作系统上不可用<sup>19</sup>。当它不可用时，我们可以考虑使用**parLapply**代替。

```
Python chapter2/pi.py
# 现在让我们尝试并行方法
# 每个进程使用相同的种子，这不是我们想要的
def generate_points_parallel(n):
    pool = mp.Pool()
    # 我们要求每个进程生成n//mp.cpu_count()个点
    return pool.map(count_inside_point, [n//mp.cpu_count()]*mp.cpu_count())

# 为每个进程设置种子
# 首先，让我们定义一个辅助函数
def helper(args):
    n, s = args
    seed(s)
    return count_inside_point(n)

def generate_points_parallel_set_seed(n):
    pool = mp.Pool() # 我们也可以通过Pool(number)指定进程数
    # 我们要求每个进程生成n//mp.cpu_count()个点
    return pool.map(helper, list(zip([n//mp.cpu_count()]*mp.cpu_count(),range(mp.cpu_count()))))

# 通过向量化进行的另一种优化
def generate_points_vectorized(n):
    p = uniform(-1, 1, size=(n,2))
    return np.sum(np.linalg.norm(p, axis=1) <= 1)

def pi_naive(n):
    print(f'pi: {count_inside_point(n)/n*4:.6f}')

def pi_parallel(n):
    print(f'pi: {sum(generate_points_parallel_set_seed(n))/n*4:.6f}')

def pi_vectorized(n):
    print(f'pi: {generate_points_vectorized(n)/n*4:.6f}')
```

在上面的Python代码片段中，我们定义了一个函数`generate_points_parallel`，它返回一个包含内部点数量的列表。但这个函数的问题在于池中的每个进程共享相同的随机状态。因此，调用此函数将获得一个重复数字的列表。为了克服这个问题，我们定义了另一个函数`generate_points_parallel_set_seed`。让我们看看在笔记本电脑上运行π估计的结果。

```
R
> source('pi.R')
> system.time(pi_naive(1e6))
naive: pi - 3.144592
   user  system elapsed
   8.073   1.180   9.333
> system.time(pi_parallel(1e6))
parallel: pi - 3.1415
   user  system elapsed
   4.107   0.560   4.833
> system.time(pi_vectorized(1e6))
vectorized: pi - 3.141224
   user  system elapsed
   0.180   0.031   0.214
```

```
Python
>>> import timeit
>>> from pi import pi_naive, pi_parallel, pi_vectorized
>>> print(f'naive - {timeit.timeit("pi_naive(1000000)",setup="from __main__ import pi_naive",number=1):.6f} seconds')
pi: 3.141056
naive - 4.363822 seconds
>>> print(f'parallel - {timeit.timeit("pi_parallel(1000000)",setup="from __main__ import pi_parallel",number=1):.6f} seconds')
pi: 3.141032
parallel - 2.204697 seconds
>>> print(f'vectorized - {timeit.timeit("pi_vectorized(1000000)",setup="from __main__ import pi_vectorized",number=1):.6f} seconds')
pi: 3.139936
vectorized - 0.148950 seconds
```

我们看到这个例子中的赢家是向量化，而并行解决方案优于朴素解决方案。然而，当问题无法向量化时，我们可以使用并行化来获得更好的性能。

## 2.6 求值策略

R是一种惰性编程语言，因为它默认使用惰性求值[13]。惰性求值策略会延迟表达式的求值，直到需要其值时才进行。当R中的表达式被求值时，它通常遵循最外层归约顺序。但Python不是一种惰性编程语言，Python中的表达式遵循最内层归约顺序。下面的代码片段说明了最内层归约与最外层归约的区别。

```
R
> divide = function(x, y){
    stopifnot(y!=0);return(x/y)}
> power = function(x, p){
    if (p==0) 1 else x^p}
> power(divide(1,0),2)
Error in divide(1, 0) : y != 0 is not TRUE
> power(divide(1,0),0)
[1] 1
```

```
Python
>>> def divide(x, y):
    return x/y
>>> def power(x, p):
    return 1 if p==0 else x**p
>>> power(divide(1,0),0)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 1, in divide
ZeroDivisionError: division by zero
```

由于最外层归约顺序，R代码片段首先对函数power进行求值，并且如果第二个参数为0，则不需要求值第一个参数。因此，函数调用返回1。但Python代码片段首先对函数divide进行求值，并由于除以零而引发异常。

尽管Python是一种急切语言，但可以模拟惰性求值。

<sup>14</sup>https://en.wikipedia.org/wiki/Thread_(computing)
<sup>15</sup>https://en.wikipedia.org/wiki/Process_(computing)
<sup>16</sup>https://docs.python.org/3.7/library/threading.html
<sup>17</sup>https://en.wikipedia.org/wiki/Embarrassingly_parallel
<sup>18</sup>https://en.wikipedia.org/wiki/Monte_Carlo_method

## 2.7 使用 C/C++ 加速 R/Python

本节的目的不是教授 C/C++。如果你懂得如何编写 C/C++，那么它可能有助于提升 R/Python 程序的性能。
建议尽可能使用向量化技术来加速你的程序。但如果算法无法向量化怎么办？一个潜在的选项是在 R/Python 代码中使用 C/C++。根据我有限的经验，在 R 中借助 Rcpp 包使用 C/C++ 比在 Python 中容易得多。在 Python 中，虽然有更多选择，但不如 Rcpp 的解决方案那样直接。在本节中，我们将使用 Cython$^{21}$。
实际上，Cython 本身是一种用 Python 和 C 编写的编程语言。在 Rcpp 中，我们可以直接编写 C++ 代码并在原生 R 代码中使用。借助 Cython，我们可以编写类似 Python 的代码，这些代码能够被编译成 C 或 C++，并自动封装成可导入 Python 的模块。Cython 也可以将独立的 C 或 C++ 代码封装成可导入 Python 的模块。
让我们看看如何使用这些工具计算斐波那契数。第一步是在 R 中安装 Rcpp 包，在 Python 中安装 Cython 模块（使用 pip）。安装完成后，我们可以直接为 R 编写 C++ 代码。至于 Cython，我们编写类似 Python 的代码，这些代码稍后将被编译成 C/C++。

```
chapter2/Fibonacci.cpp
1 #include <Rcpp.h>
2 using namespace Rcpp;
3
4 // [[Rcpp::export]]
5 int Fibonacci(int n) {
6   if (n==1 or n==2){
7     return 1;
8   }
9   return Fibonacci(n-1)+
         Fibonacci(n-2);
10 }
```

```
chapter2/Fibonacci.pyx
1 #!python
2 #cython: language_level=3
3
4 cdef int Fibonacci_c(int n):
5     if n==1 or n==2:
6         return 1
7     return Fibonacci_c(n-1)
8             + Fibonacci_c(n-2)
9
10 def Fibonacci_static(n):
11    return Fibonacci_c(n)
12
13 def Fibonacci(n):
14    if n==1 or n==2:
15        return 1
```

$^{21}$https://en.wikipedia.org/wiki/Cython

值得注意的是，上面的 **Cython** 文件扩展名是 **pyx**，而不是 py。在 **Fibonacci.pyx** 中，我们定义的函数遵循原生 Python 语法。但在 **Cython** 中，我们可以添加静态类型声明，这通常有助于提高性能，尽管这不是强制性的。关键字 **cdef** 使得函数 **Fibonacci_c** 对 Python 不可见，因此我们必须定义一个包装函数 **Fibonacci_static**，以便将其导入 Python。函数 **Fibonacci** 没有静态类型，用于基准测试。

我们也在原生 R/Python 中实现相同的函数，用于基准测试目的。

```
chapter2/Fibonacci.R

1 Fibonacci_native =
2   function(n){
3     if (n==1 || n==2){
4       1
5     }else {
6       Fibonacci_native(n-1) +
7           Fibonacci_native(n-2)
8     }
9 }
```

```
chapter2/Fibonacci.py

1 def Fibonacci_native(n):
2     if n==1 or n==2:
3         return 1
3     return Fibonacci_native(
4         n-1) +
5         Fibonacci_native(n-2)
```

现在让我们比较不同实现的性能。

```
R

1 > library(microbenchmark)
2 > library(Rcpp)
3 > source('Fibonacci_native.R')
4 > sourceCpp('Fibonacci.cpp')
5 > # R 中的原生实现
6 > microbenchmark(Fibonacci_native(20), times=1000)
7 Unit: milliseconds
8     expr      min       lq     mean   median       uq      max
9 Fibonacci_native(20) 3.917138 4.056468 4.456824 4.190078 4.462815 26.30846
10 neval
11 1000
12 > C++ 实现
13 > microbenchmark(Fibonacci(20), times=1000)
14 Unit: microseconds
```

| expr | min | lq | mean | median | uq | max |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| neval | | | | | | |
| Fibonacci(20) | 14.251 | 14.482 | 15.81708 | 14.582 | 14.731 | 775.095 |
| 1000 | | | | | | |

R 中的原生实现比 C++ 实现慢得多（注意单位的差异）。

```
>>> import pyximport
>>> pyximport.install()
(None, <pyximport.pyximport.PyxImporter object at 0x1056f9f98>)
>>> from Fibonacci import Fibonacci_static, Fibonacci
>>> from Fibonacci_native import Fibonacci_native
>>> import timeit
>>> print(f'{timeit.timeit("Fibonacci_native(20)",setup="from __main__ import Fibonacci_native",number=1000):.6f} seconds')
1.927359 seconds
>>> print(f'{timeit.timeit("Fibonacci(20)",setup="from __main__ import Fibonacci",number=1000):.6f} seconds')
0.316726 seconds
>>> print(f'{timeit.timeit("Fibonacci_static(20)",setup="from __main__ import Fibonacci_static",number=1000):.6f} seconds')
0.012741 seconds
```

结果显示，静态类型实现最快，而纯 Python 的原生实现最慢。同样，时间由 `timeit` 测量。`timeit` 是运行主语句 1000 次的总时间。`Fibonacci_static` 函数的平均运行时间接近 R 中 `Fibonacci` 的平均运行时间。

## 2.8 函数式编程初印象

函数式（编程）语言将程序定义为数学函数，并将其视为一等公民<sup>22</sup>。在纯函数式编程中，一个函数接收输入并返回输出，不产生任何副作用。副作用意味着函数外部的状态变量被修改。例如，在函数内部打印变量的值就是一种副作用。

R 和 Python 本身都不是纯粹的函数式语言，尽管 R 比 Python 更具函数式特性 [5]。如果你想知道为什么在 R 函数中可以忽略 `return` 函数来返回值，现在你得到了解释——从函数式编程的角度来看，函数应该自动返回输出。

我认为争论我们是否应该使用 R/Python 选择面向对象编程（OOP）还是函数式编程（FP）没有任何意义。而且这两种语言都支持多种编程范式（FP、OOP 等）。如果你想做纯粹的函数式编程，R 和 Python 都不是最佳选择。例如，纯粹的函数式编程应该避免使用循环，因为循环总是涉及一个迭代计数器，其值在迭代过程中变化，这显然是一种副作用。因此，递归在函数式编程中非常重要。但 R 和 Python 不支持尾递归优化，尽管可以通过蹦床<sup>23</sup>实现。

让我们介绍一些工具，帮助你在 R 和 Python 中获得函数式编程的初步印象。

### 2.8.1 匿名函数

我们之前已经见过匿名函数。匿名函数没有给定的名称。它们在函数式编程中常用。回顾一下，让我们看看如何定义一个无用的匿名函数。

```
1 > function(x) x*x
2 function(x) x*x
```

```
1 >>> lambda x: x**2
2 <function <lambda> at 0x1033d5510>
```

通常，我们定义匿名函数是因为想将它们传递给其他函数。因此，上面定义的函数是无用的，因为它们没有被传递给任何其他函数，并且在定义后会自动从内存中删除。

当然，我们可以给匿名函数命名——但给匿名函数命名有什么意义呢？

```
1 > f1 = function(x) x*x
2 > f1
3 function(x) x*x
```

```
1 >>> f1 = lambda x: x**2
2 >>> f1(2)
3 4
```

### 2.8.2 Map

Map 可以用来避免循环。map 的第一个参数是一个函数。

在 R 中，我们使用 `Map`，它随 base R 一起提供；在 Python 中，我们使用 `map`，它也是一个内置函数。

> <sup>23</sup>https://en.wikipedia.org/wiki/Tail_call#Through_trampolining

## 关于 R/Python 编程的更多内容

```r
> Map(function(x) x*x,
    c(1:3))
[[1]]
[1] 1

[[2]]
[1] 4

[[3]]
[1] 9
> Map(function(x, y) x*y,
    c(1:3), c(4:6))
[[1]]
[1] 4

[[2]]
[1] 10

[[3]]
[1] 18
```

```python
>>> map(
    lambda e: e**2, [1,2,3]))
<map object at 0x1033e3160>
>>> list(map(
    lambda x: x**2, [1,2,3]))
[1, 4, 9]
>>> list(map(lambda x, y: x*
    y, [1,2,3], [4,5,6]))
[4, 10, 18]
```

从上面的代码片段中，有几点需要注意。首先，R 中 `Map` 函数返回的值是一个列表（list），而不是向量（vector）。这是因为 `Map` 只是 R 中 `mapply` 函数的一个包装器，并且 `SIMPLIFY` 参数被设置为 `FALSE`。如果我们想得到一个向量返回值，只需改用 `mapply` 即可。

```r
> mapply(function(x, y) x*y, c(1:3), c(4:6), SIMPLIFY=TRUE)
[1]  4 10 18
```

Python 中 `map` 函数返回的值是一个 map 对象，它是一个迭代器（iterator）。我们之前见过的生成器（generator）函数也是一个迭代器。要使用迭代器，我们可以将其转换为列表，或者使用 `next` 函数获取下一个值，或者直接使用 `for` 循环。

```python
>>> # 在迭代器上使用 next
>>> o=map(lambda x, y: x*y, [1,2,3], [4,5,6])
>>> next(o)
4
>>> next(o)
10
```

```python
>>> o=map(lambda x, y: x*y, [1,2,3], [4,5,6])
>>> # 在迭代器上使用 for 循环
>>> for e in o:print(e)
...
4
10
18
>>> # 将迭代器转换为列表
>>> o=map(lambda x, y: x*y, [1,2,3], [4,5,6])
>>> list(o)
[4, 10, 18]
```

### 2.8.3 Filter

与 `map` 类似，R 中的 **Filter** 和 Python 中的 **filter** 的第一个参数也是一个函数。这个函数用于获取满足第一个参数中指定条件的元素。例如，我们可以用它来获取偶数。

```r
> Filter(function(x) x %%2==0, c(0:10))
[1]  0  2  4  6  8 10
```

```python
>>> list(filter(
    lambda e: e%2==0,
    range(11)))
[0, 2, 4, 6, 8, 10]
```

### 2.8.4 Reduce

**Reduce** 的行为与 **Map** 和 **Filter** 略有不同。第一个参数是一个恰好有两个参数的函数。第二个参数是一个序列，第一个函数参数将从左到右应用于该序列的每个元素。还有一个可选参数叫做 `initializer`。当提供了 `initializer` 时，它将被用作 **Reduce** 的函数参数的第一个参数。下面的例子说明了它的工作原理。

```r
> Reduce(function(x, y) x+2 *y, c(1,2,3))
[1] 11
> Reduce(function(x, y) x+2 *y, c(1,2,3), 1)
[1] 13
```

```python
>>> from functools import reduce
>>> reduce(lambda x, y:x+2*y , [1,2,3])
11
>>> reduce(
    lambda x, y:x+2*y,
    range(1,4), 1)
13
```

请注意，为了在 Python 中使用 **reduce**，我们必须从 **functools** 模块导入它。

灵活运用这些函数可能有助于使代码更简洁，但代价是可读性。

## 2.9 杂项

到目前为止，我们已经介绍了 R/Python 编程的基础知识。要成为 R/Python 的高级用户，还有很多东西需要学习。例如，**迭代器**、**生成器**、**装饰器** 的适当使用可以同时提高 Python 代码的简洁性和可读性。**生成器**<sup>24</sup> 在机器学习程序中常见，用于准备训练/测试样本。**装饰器** 是一种语法糖，允许以简单的方式修改函数的行为。在 R 中没有内置的 **迭代器**、**生成器**、**装饰器**，但你可以找到一些第三方库来模拟这些功能；或者你可以尝试自己实现。

Python 相对于 R 的一个优势是，它有一些内置模块，包含高效实现的高性能数据结构或常用算法。例如，我喜欢使用 Python **collections** 模块<sup>25</sup> 中的 **deque** 结构，但 R 中没有内置的对应物。我们在本章前面编写了自己的二分查找算法，它也可以被 Python 内置模块 **bisect**<sup>26</sup> 中的函数所取代。

编程的另一个重要方面是测试。单元测试是一种典型的软件测试方法，在实践中被广泛采用。在 R 中，有两个第三方包 **testthat** 和 **RUnit**。在 Python 中，内置的 **unittest** 功能相当强大。此外，第三方模块 **pytest**<sup>27</sup> 也非常流行。

<sup>24</sup>https://docs.python.org/3/howto/functional.html
<sup>25</sup>https://docs.python.org/3/library/collections.html
<sup>26</sup>https://docs.python.org/3.7/library/bisect.html
<sup>27</sup>https://docs.pytest.org/en/latest/

## 第三章

## data.table 和 pandas

在收到读者对前几章的反馈和请求后，我决定用一整章来介绍 **data.table** 和 **pandas**。当然，在 R 和 Python 中还有许多其他优秀的数据分析工具。例如，许多 R 用户喜欢使用 **dplyr** 来构建数据分析管道。**data.table** 的性能优越，这是我觉得在 R 中没有必要为相同任务使用其他工具的主要原因。但如果你是管道操作符 `%>%` 的忠实粉丝，你可能会同时使用 **data.table** 和 **dplyr**。关于大数据生态系统，Apache Spark 在 R 和 Python 中都有 API。最近，也有一些新兴项目旨在提高可用性和性能，例如 **Apache Arrow**<sup>1</sup>、**Modin**<sup>2</sup>。

### 3.1 SQL

与前面的章节类似，我将并排介绍这些工具。然而，我觉得在深入 **data.table** 和 **pandas** 的世界之前，最好先谈谈 **SQL**<sup>3</sup>。**SQL** 是一种为在关系数据库管理系统（RDBMS）中管理数据而设计的查询语言。一些最流行的 RDBMS 包括 **MS SQL Server**、**MySQL**、**PostgreSQL** 等。不同的 RDBMS 可能使用存在主要或细微差异的 SQL 语言。

如果你从未使用过 RDBMS，你可能会想知道为什么我们需要它。

-   首先，我们需要一个系统来存储数据；
-   其次，我们还需要一个系统，让我们能够轻松地访问、管理和更新数据。

在本章中，我们将使用公开的 **mtcars** 数据集作为示例。这个数据集在 R<sup>4</sup> 中可用，最初在 [11] 中报告。

让我们假设数据库中有一个 **mtcars** 表（我在本书中使用 sqlite3），看看我们可以用 **SQL** 查询完成的一些简单任务。

<sup>1</sup>https://arrow.apache.org
<sup>2</sup>https://github.com/modin-project/modin
<sup>3</sup>https://en.wikipedia.org/wiki/SQL
<sup>4</sup>https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/mtcars.html

表 3.1：从 R 3.5.1 加载的部分 mtcars 数据

| name | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.00 | 6.00 | 160.00 | 110.00 | 3.90 | 2.62 | 16.46 | 0.00 | 1.00 | 4.00 | 4.00 |
| Datsun 710 | 22.80 | 4.00 | 108.00 | 93.00 | 3.85 | 2.32 | 18.61 | 1.00 | 1.00 | 4.00 | 1.00 |
| Valiant | 18.10 | 6.00 | 225.00 | 105.00 | 2.76 | 3.46 | 20.22 | 1.00 | 0.00 | 3.00 | 1.00 |
| Duster 360 | 14.30 | 8.00 | 360.00 | 245.00 | 3.21 | 3.57 | 15.84 | 0.00 | 0.00 | 3.00 | 4.00 |
| Merc 240D | 24.40 | 4.00 | 146.70 | 62.00 | 3.69 | 3.19 | 20.00 | 1.00 | 0.00 | 4.00 | 2.00 |
| Merc 230 | 22.80 | 4.00 | 140.80 | 95.00 | 3.92 | 3.15 | 22.90 | 1.00 | 0.00 | 4.00 | 2.00 |
| Merc 280 | 19.20 | 6.00 | 167.60 | 123.00 | 3.92 | 3.44 | 18.30 | 1.00 | 0.00 | 4.00 | 4.00 |
| Merc 280C | 17.80 | 6.00 | 167.60 | 123.00 | 3.92 | 3.44 | 18.90 | 1.00 | 0.00 | 4.00 | 4.00 |
| Merc 450SE | 16.40 | 8.00 | 275.80 | 180.00 | 3.07 | 4.07 | 17.40 | 0.00 | 0.00 | 3.00 | 3.00 |

```sql
sqlite> select * from mtcars limit 2;
name,mpg,cyl,disp,hp,drat,wt,qsec,vs,am,gear,carb
"Mazda RX4",21,6,160,110,3.9,2.62,16.46,0,1,4,4
"Mazda RX4 Wag",21,6,160,110,3.9,2.875,17.02,0,1,4,4
```

在上面的例子中，我使用 `select from` 语法从表中选择了两行。sqlite 中的关键字 `limit` 指定了要返回的行数。在其他 RDBMS 中，我们可能需要使用 `top`。使用 `where` 关键字进行条件选择非常直接。

```sql
sqlite> select mpg,cyl from mtcars where name = 'Mazda RX4 Wag';
mpg,cyl
21,6
```

我们当然可以在 `where` 子句中使用更多条件。

```sql
sqlite> .mode column — 使输出对齐；是的，在许多 SQL 语言中我们使用 '--' 来开始注释
sqlite> select name, mpg, cyl,vs,am from mtcars where vs=1 and am=1;
name          mpg         cyl         vs          am
------------------------------------------------------
Datsun 710    22.8        4           1           1
Fiat 128      32.4        4           1           1
Honda Civi    30.4        4           1           1
Toyota Cor    33.9        4           1           1
Fiat X1-9     27.3        4           1           1
```

我们只是通过 `select from where` 从数据库表中访问特定的行和列。我们也可以做一些更花哨的操作，例如，按气缸数分组，获取所有车辆 `mpg` 的最大值、最小值和平均值。

```sql
sqlite> select cyl, max(mpg) as max, min(mpg) as min, avg(mpg)
        as avg from mtcars group by cyl order by cyl;
cyl         max         min         avg
---         ---         ---         ---
4           33.9        21.4        26.6636363636364
6           21.4        17.8        19.7428571428571
8           19.2        10.4        15.1
```

在上面的例子中，有几点值得注意。我们使用 `as` 为变量创建别名；我们使用关键字 `group by` 按气缸数对原始行进行分组；我们使用关键字 `order by` 对输出行进行排序。`max`、`min` 和 `avg` 都是内置函数，我们可以直接使用。

SQL 中也可以有用户自定义函数，就像我们在其他编程语言中通常做的那样。

SQL 查询可能非常复杂且冗长。通常，一个长查询可能包含子查询或公用表表达式（CTE）。首先，让我们看一个子查询的例子，如下所示，用于获取 6 缸汽车的平均 mpg。

```sql
sqlite> select am, avg(mpg) avg_mpg from (select * from mtcars
        where cyl==6) group by am;
am         avg_mpg
--         -------
0           19.125
1           20.5666666
```

括号中的子查询指定了我们只对 `cyl==6` 的行感兴趣。通过 CTE 也可以获得相同的结果，如下所示。

```sql
sqlite> with temp_table as (select * from mtcars where cyl==6)
        select am, avg(mpg) avg_mpg from temp_table group by am;
am         avg_mpg
```

基本上，CTE 可以被视为一个临时结果集，可以在一个查询中被多次引用。同一个查询中可以使用多个 CTE。使用 CTE 可以提高查询的可读性，在复杂查询中性能与子查询相似。在某些情况下，CTE 可能会成为性能瓶颈，你可以考虑使用临时表，但这将在本章中不作讨论。

## 3.2 开始使用 data.table 和 pandas

SQL 是一个非常强大的数据分析工具，但它作用于关系型数据库管理系统（RDBMS），通常我们不能直接将 R 或 Python 函数应用于数据库表。许多数据科学从业者有时需要与数据库打交道，但更多时候他们需要使用 R 或 Python 等编程语言工作。我们在前面的章节中已经介绍了 R 和 Python 中的 data.frame。data.frame 就像一个数据库表，你可以在相应的语言中对其进行操作。通常 data.frame 存储在内存中，但当然也可以反序列化存储在硬盘上。

有了类似 data.frame 的对象，我们可以通过只从数据库读取原始数据，并在必要时将最终输出存储到数据库，来构建更好的数据处理流程。我们使用类似 data.frame 的对象可以完成的大部分工作，也可以在 RDBMS 中用 SQL 完成。但它们可能需要与数据库进行密集交互，如果可以避免，这是不希望的。

现在，让我们开始使用 data.table 和 pandas。在本书中，我将使用 data.table 1.12.0 和 pandas 0.24.0。

```R
> library(data.table)
data.table 1.12.0  Latest
    news: r-datatable.com
}
```

```Python
>>> import pandas as pd
>>> pd.__version__
'0.24.2'
```

我已经将 mtcars 数据保存到一个 csv⁵ 文件（code/chapter3/mtcars.csv），该文件从 R 3.5.1 加载。虽然 mtcars 数据默认加载到 R 环境中，但为了学习目的，让我们通过读取原始 csv 文件来加载数据。

```R
> mtcars_dt=fread('mtcars.csv')
> head(mtcars_dt)
```

⁵https://en.wikipedia.org/wiki/Comma-separated_values

| name | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 | 4 |
| Datsun 710 | 22.8 | 4 | 108 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 | 1 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 | 3.08 | 3.215 | 19.44 | 1 | 0 | 3 | 1 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 3 | 2 |
| Valiant | 18.1 | 6 | 225 | 105 | 2.76 | 3.460 | 20.22 | 1 | 0 | 3 | 1 |

```Python
>>> import pandas as pd
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> mtcars_df.head(5)
   name  mpg  cyl  disp  hp  ...  qsec  vs  am  gear  carb
0  Mazda RX4  21.0  6  160.0  110  ...  16.46  0  1  4  4
1  Mazda RX4 Wag  21.0  6  160.0  110  ...  17.02  0  1  4  4
2  Datsun 710  22.8  4  108.0  93  ...  18.61  1  1  4  1
3  Hornet 4 Drive  21.4  6  258.0  110  ...  19.44  1  0  3  1
4  Hornet Sportabout  18.7  8  360.0  175  ...  17.02  0  0  3  2

[5 rows x 12 columns]
```

mtcars_dt 的类型是 data.table，而不是 data.frame。这里我们使用 data.table 中的 fread 函数读取文件，输出类型直接是 data.table。关于在 R 中读取 csv，对于非常大的文件，一个非常好的包是 readr，但其输出是 data.frame 类型。在实践中，使用 as.data.table 函数将 data.frame 转换为 data.table 是非常常见的。

## 3.3 索引与数据选择

在介绍 data.table 和 pandas 中的索引规则之前，最好先理解 data.table 中的键（key）和 pandas 中的索引（index）。

data.table 中的键是什么？我们在上一节中讨论了 RDBMS 和 SQL。通过 `select from where`，我们可以轻松访问满足特定条件的特定行。当数据库表太大时，会使用数据库索引来提高数据检索操作的性能。本质上，数据库索引是一种数据结构，为了维护该数据结构，可能需要额外的成本（例如空间）。在 data.table 中使用键和在 pandas 中使用索引的原因非常相似。现在让我们看看如何设置键和索引。

```R
> setkey(mtcars_dt,name)
> key(mtcars_dt)
[1] "name"
> head(mtcars_dt,5)
                  name  mpg cyl disp  hp drat     wt  qsec vs am
1:       AMC Javelin 15.2   8  304 150 3.15 3.435 17.30  0  0
2: Cadillac Fleetwood 10.4   8  472 205 2.93 5.250 17.98  0  0
3:         Camaro Z28 13.3   8  350 245 3.73 3.840 15.41  0  0
4:   Chrysler Imperial 14.7   8  440 230 3.23 5.345 17.42  0  0
5:        Datsun 710 22.8   4  108  93 3.85 2.320 18.61  1  1
```

```Python
>>> mtcars_df.set_index('name',inplace=True)
>>> mtcars_df.index.name
'name'
>>> mtcars_df.head(5)
                   mpg  cyl   disp    hp  drat  ...  qsec  vs
name
Mazda RX4        21.0    6  160.0   110  3.90  ...  16.46   0
Mazda RX4 Wag    21.0    6  160.0   110  3.90  ...  17.02   0
Datsun 710       22.8    4  108.0    93  3.85  ...  18.61   1
```

从上面的代码片段中，有几点值得注意。当我们使用 **setkey** 函数时，列名的引号是可选的。所以 **setkey(mtcars_dt, name)** 等同于 **setkey(mtcars_dt, 'name')**。但在 pandas 中，引号是必需的。**setkey** 的效果是就地（in place）的，这意味着根本不会创建数据的副本。但在 **pandas** 中，默认情况下 **set_index** 在数据的副本上设置索引，并返回修改后的副本。因此，为了使其效果就地生效，我们显式设置了参数 **inplace=True**。另一个区别是 **setkey** 会自动就地对原始数据进行排序，而 **set_index** 不会。同样值得注意的是，每个 **pandas** data.frame 都有一个索引；默认情况下它是 **numpy.arange(n)**，其中 **n** 是行数。但 **data.table** 中没有默认的键。

在上面的例子中，我们只使用单个列作为键/索引。也可以使用多个列。

```R
> setkeyv(mtcars_dt,c('cyl', 'gear'))
> key(mtcars_dt)
[1] "cyl"  "gear"
```

```Python
>>> mtcars_df.set_index(['cyl','gear'],inplace=True)
>>> mtcars_df.index.names
FrozenList(['cyl', 'gear'])
```

要在 data.table 中使用多个列作为键，我们使用函数 **setkeyv**。同样有趣的是，在 **pandas** 中，我们必须使用 **index.names** 而不是 **index.name** 来获取索引（称为 MultiIndex）的多个列名。数据中存在重复的 (cyl, gear) 组合，这意味着键或索引可能是重复的。

一旦设置了键/索引，我们就可以快速访问具有给定索引的行。

```R
> mtcars_dt['Merc 230']
    name  mpg cyl  disp hp drat    wt qsec vs am gear carb
1: Merc 230 22.8   4 140.8 95 3.92 3.15 22.9  1  0   4    2
> mtcars_dt[c('Merc 230','Camaro Z28')] # 单个索引的多个值
    name  mpg cyl  disp  hp drat    wt qsec vs am gear carb
1: Merc 230 22.8   4 140.8  95 3.92 3.15 22.9  1  0   4    2
2: Camaro Z28 13.3   8 350.0 245 3.73 3.84 15.41  0  0   3    4
> setkeyv(mtcars_dt,c('cyl','gear'))
> mtcars_dt[.(6,4)] # 使用 .() 处理键向量
```

## 数据科学之旅：并行学习 R 与 Python

```
name mpg cyl disp hp drat wt qsec vs am gear carb
1: Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
2: Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
3: Merc 280 19.2 6 167.6 123 3.92 3.440 18.30 1 0 4 4
4: Merc 280C 17.8 6 167.6 123 3.92 3.440 18.90 1 0 4 4
```

```
> mtcars_dt[.(c(6,8),c(4,3))] # 包含多个值的键向量
name mpg cyl disp hp drat wt qsec vs am gear carb
1: Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
2: Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
3: Merc 280 19.2 6 167.6 123 3.92 3.440 18.30 1 0 4 4
4: Merc 280C 17.8 6 167.6 123 3.92 3.440 18.90 1 0 4 4
5: AMC Javelin 15.2 8 304.0 150 3.15 3.435 17.30 0 0 3 2
6: Cadillac Fleetwood 10.4 8 472.0 205 2.93 5.250 17.98 0 0 3 4
7: Camaro Z28 13.3 8 350.0 245 3.73 3.840 15.41 0 0 3 4
8: Chrysler Imperial 14.7 8 440.0 230 3.23 5.345 17.42 0 0 3 4
9: Dodge Challenger 15.5 8 318.0 150 2.76 3.520 16.87 0 0 3 2
10: Duster 360 14.3 8 360.0 245 3.21 3.570 15.84 0 0 3 4
11: Hornet Sportabout 18.7 8 360.0 175 3.15 3.440 17.02 0 0 3 2
12: Lincoln Continental 10.4 8 460.0 215 3.00 5.424 17.82 0 0 3 4
13: Merc 450SE 16.4 8 275.8 180 3.07 4.070 17.40 0 0 3 3
14: Merc 450SL 17.3 8 275.8 180 3.07 3.730 17.60 0 0 3 3
15: Merc 450SLC 15.2 8 275.8 180 3.07 3.780 18.00 0 0 3 3
16: Pontiac Firebird 19.2 8 400.0 175 3.08 3.845 17.05 0 0 3 2
```

以上代码稍作解释。如果键是字符类型，我们可以简单地使用 `[]` 来访问具有指定键值的行。但如果键是数字类型，则需要使用 `list()` 来包含键值。在 data.table 中，`.()` 只是 `list()` 的别名，这意味着使用 `mtcars_dt[list(6,4)]` 会得到相同的结果。当然，我们也可以使用 `mtcars_dt[.('Merc 230')]`，这等同于 `mtcars_dt[.('Merc 230')]`。

```
>>> mtcars_df.loc['Merc 230']
mpg         22.80
cyl          4.00
disp       140.80
hp          95.00
drat         3.92
wt           3.15
qsec        22.90
vs           1.00
am           0.00
gear         4.00
carb         2.00
Name: Merc 230, dtype: float64
>>> mtcars_df.loc[['Merc 230','Camaro Z28']] # 单个索引的多个值
            mpg  cyl    disp   hp  drat    wt   qsec  vs  am  gear  carb
name
Merc 230   22.8    4  140.8   95  3.92  3.15  22.90   1   0     4     2
Camaro Z28 13.3    8  350.0  245  3.73  3.84  15.41   0   0     3     4
mtcars_df.set_index(['cyl','gear'],inplace=True)
>>> mtcars_df.loc[(6,4)] # 使用 () 处理多级索引
            mpg    disp   hp  drat     wt   qsec  vs  am  carb
cyl gear
6   4      21.0  160.0  110  3.90  2.620  16.46   0   1     4
    4      21.0  160.0  110  3.90  2.875  17.02   0   1     4
4   4      19.2  167.6  123  3.92  3.440  18.30   1   0     4
    4      17.8  167.6  123  3.92  3.440  18.90   1   0     4
>>> # 你可能注意到 name 列消失了；这将在后面解释
```

```
>>> mtcars_df.loc[[(6,4),(8,3)]] # 包含多个值的多级索引
```

| cyl | gear | mpg | disp | hp | drat | wt | qsec | vs | am | carb |
|---|---|---|---|---|---|---|---|---|---|---|
| 6 | 4 | 21.0 | 160.0 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 |
| | 4 | 21.0 | 160.0 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 |
| | 4 | 19.2 | 167.6 | 123 | 3.92 | 3.440 | 18.30 | 1 | 0 | 4 |
| | 4 | 17.8 | 167.6 | 123 | 3.92 | 3.440 | 18.90 | 1 | 0 | 4 |
| 8 | 3 | 18.7 | 360.0 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 2 |
| | 3 | 14.3 | 360.0 | 245 | 3.21 | 3.570 | 15.84 | 0 | 0 | 4 |
| | 3 | 16.4 | 275.8 | 180 | 3.07 | 4.070 | 17.40 | 0 | 0 | 3 |
| | 3 | 17.3 | 275.8 | 180 | 3.07 | 3.730 | 17.60 | 0 | 0 | 3 |
| | 3 | 15.2 | 275.8 | 180 | 3.07 | 3.780 | 18.00 | 0 | 0 | 3 |
| | 3 | 10.4 | 472.0 | 205 | 2.93 | 5.250 | 17.98 | 0 | 0 | 4 |
| | 3 | 10.4 | 460.0 | 215 | 3.00 | 5.424 | 17.82 | 0 | 0 | 4 |
| | 3 | 14.7 | 440.0 | 230 | 3.23 | 5.345 | 17.42 | 0 | 0 | 4 |
| | 3 | 15.5 | 318.0 | 150 | 2.76 | 3.520 | 16.87 | 0 | 0 | 2 |
| | 3 | 15.2 | 304.0 | 150 | 3.15 | 3.435 | 17.30 | 0 | 0 | 2 |
| | 3 | 13.3 | 350.0 | 245 | 3.73 | 3.840 | 15.41 | 0 | 0 | 4 |
| | 3 | 19.2 | 400.0 | 175 | 3.08 | 3.845 | 17.05 | 0 | 0 | 2 |

与 data.table 相比，基于索引访问行时，我们需要使用 `loc` 方法。`loc` 方法也接受布尔条件。

```
>>> mtcars_df.loc[mtcars_df.mpg>30] # 选择 mpg>30 的车辆
```

| cyl | gear | mpg | disp | hp | drat | wt | qsec | vs | am | carb |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 | 4 | 32.4 | 78.7 | 66 | 4.08 | 2.200 | 19.47 | 1 | 1 | 1 |
| | 4 | 30.4 | 75.7 | 52 | 4.93 | 1.615 | 18.52 | 1 | 1 | 2 |
| | 4 | 33.9 | 71.1 | 65 | 4.22 | 1.835 | 19.90 | 1 | 1 | 1 |
| | 5 | 30.4 | 95.1 | 113 | 3.77 | 1.513 | 16.90 | 1 | 1 | 2 |

使用布尔条件时，为方便起见可以省略 `loc`。

```
>>> mtcars_df[mtcars_df.mpg>30] # 使用布尔条件时省略 loc
```

| cyl | gear | mpg | disp | hp | drat | wt | qsec | vs | am | carb |
|---|---|---|---|---|---|---|---|---|---|---|
| 4 | 4 | 32.4 | 78.7 | 66 | 4.08 | 2.200 | 19.47 | 1 | 1 | 1 |
| | 4 | 30.4 | 75.7 | 52 | 4.93 | 1.615 | 18.52 | 1 | 1 | 2 |

如果不需要键/索引，我们可以移除键或重置索引。对于 **data.table**，我们可以设置一个新键来覆盖现有键，现有键随后会变成一个列。但在 **pandas** 中，**set_index** 方法会移除现有索引，该索引也会从数据框中消失。

```
R
> key(mtcars_dt)
[1] "cyl"  "gear"
> setkey(mtcars_dt, NULL) # 移除现有键
> key(mtcars_dt)
NULL
> setkey(mtcars_dt, 'gear')
> key(mtcars_dt)
[1] "gear"
> setkey(mtcars_dt, 'name') # 覆盖现有键
> key(mtcars_dt)
[1] "name"
```

```
Python
>>> mtcars_df.index.names
FrozenList(['cyl', 'gear'])
>>> mtcars_df.reset_index(inplace=True) # 移除现有索引
>>> mtcars_df.index.names
FrozenList([None])
>>> mtcars_df.set_index(['gear'], inplace=True)
>>> mtcars_df.index.name
'gear'
>>> mtcars_df.columns # 列出所有列
Index(['cyl', 'name', 'mpg', 'disp', 'hp', 'drat', 'wt', 'qsec', 'vs', 'am',
       'carb'],
      dtype='object')
>>> mtcars_df.set_index('name', inplace=True)
>>> mtcars_df.columns # name 列消失了
Index(['cyl', 'mpg', 'disp', 'hp', 'drat', 'wt', 'qsec', 'vs', 'am', 'carb'], dtype='object')
>>>
```

在第一章中，我们介绍了基于整数的列表/向量索引。它也适用于数据框和 data.table。

```
R
> mtcars_dt=fread('mtcars.csv')
> mtcars_dt[c(1,2,6),]
            name mpg cyl disp  hp drat    wt  qsec vs am gear carb
1:    Mazda RX4 21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
2: Mazda RX4 Wag 21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
3:      Valiant 18.1   6  225 105 2.76 3.460 20.22  1  0    3    1
```

```
Python
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> mtcars_df.iloc[[0,1,5]] # 再次提醒，Python 中的索引从零开始。
            name   mpg  cyl   disp   hp  ...   qsec  vs  am  gear  carb
0    Mazda RX4  21.0    6  160.0  110  ...  16.46   0   1     4     4
1 Mazda RX4 Wag  21.0    6  160.0  110  ...  17.02   0   1     4     4
5      Valiant  18.1    6  225.0  105  ...  20.22   1   0     3     1
```

到目前为止，我们已经了解了如何访问特定的行。那么列呢？在 data.table 和 pandas 中访问列非常直接。对于 data.table，我们可以使用 `$` 符号访问单列，或在 `[]` 内使用向量指定多列。对于 pandas 中的 data.frame，我们可以使用 `.` 访问单列，或在 `[]` 内使用列表指定多列。

```
R
> head(mtcars_dt$mpg,5) # 访问单列
[1] 21.0 21.0 22.8 21.4 18.7
> mtcars_dt[1:5,c('mpg','gear')]
   mpg gear
1: 21.0    4
2: 21.0    4
3: 22.8    4
4: 21.4    4
5: 18.7    4
```

```
Python
>>> mtcars_df.iloc[0:5].mpg.values
array([21. , 21. , 22.8, 21.4, 18.7])
Name: mpg, dtype: float64
>>> mtcars_df[['mpg','gear']].head(5)
    mpg  gear
0  21.0     4
1  21.0     4
2  22.8     4
3  21.4     4
4  18.7     4
```

除了通过传递向量来访问 data.table 中的多个列，我们也可以使用 `.(variable_1,variable_2,...)` 的方式。

```R
> mtcars_dt[1:5,.(mpg,cyl,hp)] # 变量无需加引号
   mpg cyl hp
1: 21.5   4 97
2: 22.8   4 93
3: 24.4   4 62
4: 22.8   4 95
5: 32.4   4 66
```

同样，也可以基于整数索引来选择列。

```R
> mtcars_dt[1:5,c(2,5,6)] # 第2、第5和第6列
   mpg  hp drat
1: 21.0 110 3.90
2: 21.0 110 3.90
3: 22.8  93 3.85
4: 21.4 110 3.08
5: 18.7 175 3.15
```

```Python
>>> mtcars_df.iloc[0:5,[1,4,5]] # 第2、第5和第6列
   mpg  hp drat
0 21.0 110 3.90
1 21.0 110 3.90
2 22.8  93 3.85
3 21.4 110 3.08
4 18.7 175 3.15
```

要访问特定的行和列，有两种策略：

1.  先选择行，然后在链式操作中选择列；
2.  同时选择行和列。

让我们看一些例子。

```R
> mtcars_dt=fread('mtcars.csv')
> setkey(mtcars_dt,'gear')
> mtcars_dt[.(6),c('mpg','cyl','hp')] # 使用策略2；
   mpg cyl  hp
1: 21.4   6 110
2: 18.1   6 105
3: 21.0   6 110
4: 21.0   6 110
5: 19.2   6 123
6: 17.8   6 123
7: 19.7   6 175
> mtcars_dt[.(6)][,c('mpg','cyl','hp')] # 使用策略1；
   mpg cyl  hp
1: 21.4   6 110
2: 18.1   6 105
3: 21.0   6 110
4: 21.0   6 110
5: 19.2   6 123
6: 17.8   6 123
7: 19.7   6 175
```

```Python
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> mtcars_df.set_index('cyl', inplace=True)
>>> mtcars_df.loc[6,['mpg','hp']] # 使用策略2；我们无法
    将索引像普通列一样列出；而在 data.table 中，
    键仍然是一个普通列
    mpg  hp
cyl
6   21.0  110
6   21.0  110
6   21.4  110
6   18.1  105
6   19.2  123
6   17.8  123
6   19.7  175
>>> mtcars_df.loc[6][['mpg','hp']] # 使用策略1
    mpg  hp
cyl
6   21.0  110
6   21.0  110
6   21.4  110
6   18.1  105
6   19.2  123
6   17.8  123
```

如我们所见，使用 data.table 的 **setkey** 函数会自动对数据进行排序。然而，排序并非总是我们想要的。在 data.table 中，还有另一个函数 **setindex/setindexv**，其效果与 **setkey/setkeyv** 类似，但不会对数据进行排序。此外，一个 data.table 可以有多个索引，但不能有多个键。

```R
> setindex(mtcars_dt, 'cyl')
> head(mtcars_dt, 5) # 未按索引排序
             name mpg cyl disp hp drat    wt qsec vs am gear carb
1:      Mazda RX4 21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
2:  Mazda RX4 Wag 21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
3:     Datsun 710 22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
4:  Hornet 4 Drive 21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
5: Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
> mtcars_dt[.(6), on='cyl'] # 我们使用 on 来指定索引
             name mpg cyl disp hp drat    wt qsec vs am gear carb
1:      Mazda RX4 21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
2:  Mazda RX4 Wag 21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
3:  Hornet 4 Drive 21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
4:         Valiant 18.1   6  225 105 2.76 3.460 20.22  1  0    3    1
5:       Merc 280 19.2   6  167.6 123 3.92 3.440 18.30  1  0    4    4
6:      Merc 280C 17.8   6  167.6 123 3.92 3.440 18.90  1  0    4    4
7:    Ferrari Dino 19.7   6  145.0 175 3.62 2.770 15.50  0  1    5    6
> setindexv(mtcars_dt, c('cyl', 'gear'))
> mtcars_dt[.(6, 3), on=c('cyl', 'gear')]
             name mpg cyl disp hp drat    wt qsec vs am gear carb
1:  Hornet 4 Drive 21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
2:         Valiant 18.1   6  225 105 2.76 3.460 20.22  1  0    3    1
> mtcars_dt[.(4),on='cyl'] # 在设置 c('cyl','gear') 为索引后，
索引 'cyl' 仍然有效
             name mpg cyl disp hp drat    wt qsec vs am gear carb
 1:     Datsun 710 22.8   4  108.0  93 3.85 2.320 18.61  1  1    4    1
 2:     Merc 240D 24.4   4  146.7  62 3.69 3.190 20.00  1  0    4    2
 3:      Merc 230 22.8   4  140.8  95 3.92 3.150 22.90  1  0    4    2
 4:      Fiat 128 32.4   4   78.7  66 4.08 2.200 19.47  1  1    4    1
 5:   Honda Civic 30.4   4   75.7  52 4.93 1.615 18.52  1  1    4    2
 6: Toyota Corolla 33.9   4   71.1  65 4.22 1.835 19.90  1  1    4    1
 7:  Toyota Corona 21.5   4  120.1  97 3.70 2.465 20.01  1  0    3    1
 8:      Fiat X1-9 27.3   4   79.0  66 4.08 1.935 18.90  1  1    4    1
 9: Porsche 914-2 26.0   4  120.3  91 4.43 2.140 16.70  0  1    5    2
10:   Lotus Europa 30.4   4   95.1 113 3.77 1.513 16.90  1  1    5    2
11:     Volvo 142E 21.4   4  121.0 109 4.11 2.780 18.60  1  1    4    2
```

## 3.4 添加/删除/更新

首先，让我们看看如何删除单列。

```R
> mtcars_dt=fread('mtcars.csv')
> 'cyl' %in% colnames(mtcars_dt)
[1] TRUE
> mtcars_dt$cyl=NULL # 方法1
> 'cyl' %in% colnames(mtcars_dt)
[1] FALSE
> mtcars_dt=fread('mtcars.csv')
> mtcars_dt[,cyl:=NULL] # 方法2
> 'cyl' %in% colnames(mtcars_dt)
[1] FALSE
```

```Python
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> 'cyl' in mtcars_df.columns
True
>>> mtcars_df.drop(columns=['cyl'],inplace=True)
>>> 'cyl' in mtcars_df.columns
False
```

data.table 中的 `:=` 操作符可用于通过引用来添加/删除/更新列。因此，当我们使用 `:=` 时，不会创建数据的副本。熟悉这个操作符对于掌握 data.table 至关重要。接下来，让我们看看如何同时删除多列。

```R
> mtcars_dt=fread('mtcars.csv')
> mtcars_dt[,c('cyl','hp'):=NULL]
> c('cyl','hp') %in% colnames(mtcars_dt)
[1] FALSE FALSE
```

```Python
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> mtcars_df.drop(columns=['cyl','hp'],inplace=True)
>>> [e in mtcars_df.columns for e in ['cyl','hp']]
[False, False]
```

上面代码的一个有趣之处在于，在 R 中 `%in%` 函数是向量化的，而 Python 中的 `in` 函数则不是。
向现有的 data.table 或 DataFrame 添加单列与删除一样直接。

```R
> mtcars_dt$new_col=1 # 方法1
> head(mtcars_dt, 2)
             name mpg disp drat    wt qsec vs am gear carb new_col
1:      Mazda RX4 21.0  160 3.90 2.620 16.46  0  1    4    4       1
2:  Mazda RX4 Wag 21.0  160 3.90 2.875 17.02  0  1    4    4       1
> mtcars_dt$new_col=NULL
> mtcars_dt[, new_col:=1] # 方法2
> head(mtcars_dt, 2)
             name mpg disp drat    wt qsec vs am gear carb new_col
1:      Mazda RX4 21  160 3.9 2.620 16.46  0  1    4    4       1
2:  Mazda RX4 Wag 21  160 3.9 2.875 17.02  0  1    4    4       1
```

```Python
>>> mtcars_df['new_col']=1
>>> mtcars_df.head(2)
           name   mpg  disp  drat     wt   qsec  vs  am  gear  carb  new_col
0    Mazda RX4  21.0  160.0   3.9  2.620  16.46   0   1     4     4        1
1  Mazda RX4 Wag  21.0  160.0   3.9  2.875  17.02   0   1     4     4        1
```

添加多列比添加单列稍微复杂一些。

```R
> mtcars_dt=fread('mtcars.csv')
> mtcars_dt[, ':='(nc1=1,nc2=2)]
> head(mtcars_dt, 2)
           name mpg cyl disp  hp drat     wt   qsec vs am gear carb nc1 nc2
1:    Mazda RX4  21   6  160 110  3.9 2.620 16.46  0  1   4    4   1   2
2: Mazda RX4 Wag  21   6  160 110  3.9 2.875 17.02  0  1   4    4   1   2
```

```Python
>>> mtcars_df=mtcars_df.assign(**{'nc1':1, 'nc2':2})
>>> mtcars_df.head(2)
           name   mpg  cyl   disp   hp  ...  am  gear  carb  nc1  nc2
0    Mazda RX4  21.0    6  160.0  110  ...   1     4     4    1    2
1  Mazda RX4 Wag  21.0    6  160.0  110  ...   1     4     4    1    2

[2 rows x 14 columns]
```

在 R 代码中，我们使用 `:=` 来创建多列。在 Python 代码中，我们将新列放入一个字典，并使用 `assign` 函数配合字典解包操作符 `**`。要了解字典解包操作符，请参考官方文档⁶。`DataFrame` 的 `assign` 方法没有 `inplace` 参数，因此我们需要显式地将修改后的 `DataFrame` 赋值给原始变量。

现在让我们看看如何更新值。我们可以更新整列，或者只更新特定行的列。

```R
> mtcars_dt=fread('mtcars.csv')
> mtcars_dt[, ':='(nc1=1, nc2=2)]
> mtcars_dt[, nc1:=10] # 更新整个 c1 列
> head(mtcars_dt,2)
           name mpg cyl disp  hp drat    wt  qsec vs am gear
1:    Mazda RX4  21   6  160 110 3.9 2.620 16.46  0  1    4
2: Mazda RX4 Wag 21   6  160 110 3.9 2.875 17.02  0  1    4
> mtcars_dt[cyl==6, nc1:=3] # 更新 cyl=6 的行的 nc1
> head(mtcars_dt,2)
           name mpg cyl disp  hp drat    wt  qsec vs am gear
1:    Mazda RX4  21   6  160 110 3.9 2.620 16.46  0  1    4
2: Mazda RX4 Wag 21   6  160 110 3.9 2.875 17.02  0  1    4
```

```Python
>>> mtcars_df=pd.read_csv('mtcars.csv')
>>> mtcars_df=mtcars_df.assign(**{'nc1':1,'nc2':2})
>>> mtcars_df['nc1']=10
>>> mtcars_df.head(2)
           name  mpg  cyl   disp   hp  ...  am  gear  carb
0    Mazda RX4  21.0    6  160.0  110  ...   1     4     4
1  Mazda RX4 Wag 21.0    6  160.0  110  ...   1     4     4

[2 rows x 14 columns]
>>> mtcars_df.loc[mtcars_df.cyl==6,'nc1']=3
>>> mtcars_df.head(2)
```

⁶https://www.python.org/dev/peps/pep-0448

## 3.5 分组（GROUP BY）

在本章开头，我们看到了一个在SQL查询中使用`group by`的例子。`group by`是一个非常强大的操作，在`data.table`和`pandas`中同样可用。让我们尝试按`cyl`（气缸数）分组计算平均`mpg`（每加仑英里数）。

```
R
> mtcars_dt[, mean(mpg), by=cyl]
   cyl      V1
1:   6 19.74286
2:   4 26.66364
3:   8 15.10000
> # 它运行得很好，但最好给它一个名字
> mtcars_dt[, .(mean_mpg=mean(mpg)), by=cyl] # 使用 .() 或 list()
   cyl mean_mpg
1:   6 19.74286
2:   4 26.66364
3:   8 15.10000
```

```
Python
>>> mtcars_df.groupby('cyl').mpg.mean()
cyl
4    26.663636
6    19.742857
8    15.100000
Name: mpg, dtype: float64
>>> mtcars_df.groupby('cyl').mpg.mean().reset_index().rename(columns={'mpg': 'mean_mpg'})
   cyl  mean_mpg
0    4  26.663636
1    6  19.742857
2    8  15.100000
```

分组操作也适用于多列。

```
R
> mtcars_dt[,.(mean_mpg=mean(mpg)),
   by=.(cyl, gear)] # by=c('cyl', 'gear') 同样有效
   cyl gear mean_mpg
1:   6    4 19.750
2:   4    4 26.925
3:   6    3 19.750
4:   8    3 15.050
5:   4    3 21.500
6:   4    5 28.200
7:   8    5 15.400
8:   6    5 19.700
```

```
Python
>>> mtcars_df.groupby(['cyl', 'gear']).mpg.mean().reset_index().rename(columns={'mpg':'mean_mpg'})
   cyl  gear  mean_mpg
0    4     3  21.500
1    4     4  26.925
2    4     5  28.200
3    6     3  19.750
4    6     4  19.750
5    6     5  19.700
6    8     3  15.050
7    8     5  15.400
```

我们还可以使用分组创建多个新列。我个人感觉`data.table`的表达力更强。

```
R
> mtcars_dt[,.(mean_mpg=mean(mpg), max_hp=max(hp)), by=.(cyl, gear)]
   cyl gear mean_mpg max_hp
1:   6    4 19.750    123
2:   4    4 26.925    109
3:   6    3 19.750    110
4:   8    3 15.050    245
5:   4    3 21.500     97
6:   4    5 28.200    113
7:   8    5 15.400    335
8:   6    5 19.700    175
```

```
Python
>>> mtcars_df.groupby(['cyl','gear']).apply(lambda e:pd.Series({'mean_mpg':e.mpg.mean(), 'max_hp':e.hp.max()}))
          mean_mpg  max_hp
cyl gear
4   3       21.500    97.0
    4       26.925   109.0
    5       28.200   113.0
6   3       19.750   110.0
    4       19.750   123.0
    5       19.700   175.0
8   3       15.050   245.0
    5       15.400   335.0
```

在`data.table`中，还有一个关键字叫做**keyby**，它可以在**分组**的同时进行排序操作。

```
R
> mtcars_dt[,.(mean_mpg=mean(mpg),max_hp=max(hp)), keyby=.(cyl, gear)]
   cyl gear mean_mpg max_hp
1:   4    3 21.50000     97
2:   4    4 26.92500    109
3:   4    5 28.20000    113
4:   6    3 19.75000    110
5:   6    4 19.75000    123
6:   6    5 19.70000    175
7:   8    3 15.05000    245
8:   8    5 15.40000    335
```

甚至可以在**by**关键字后面添加表达式。

```
R
> mtcars_dt[,.(mean_mpg=mean(mpg),max_hp=max(hp)), by=.(cyl==8, gear==4)]
   cyl gear mean_mpg max_hp
1: FALSE  TRUE 24.53333    123
2: FALSE FALSE 22.85000    175
3:  TRUE FALSE 15.10000    335
```

## 3.6 连接（JOIN）

连接（Join）$^7$在关系型数据库管理系统（RDBMS）中用于合并来自一个或多个表的列。在`data.table`和`pandas`中同样有连接操作。这里我们只讨论三种不同类型的连接：内连接（inner join）、左连接（left join）和右连接（right join）。左连接和右连接也被称为外连接（outer join）。

让我们创建两个要连接的表。

```
R
> department_dt=data.table(department_id=c(1, 2, 3),
    department_name=c("Engineering","Operations","Sales"))
> department_dt
   department_id department_name
1:            1     Engineering
2:            2      Operations
3:            3           Sales
> employee_dt=data.table(employee_id=c(1,2,3,4,5,6),
    department_id=c(1,2,2,3,1,4))
> employee_dt
   employee_id department_id
1:          1             1
2:          2             2
3:          3             2
4:          4             3
5:          5             1
6:          6             4
```

```
Python
>>> department_df=pd.DataFrame({'department_id':[1,2,3],
    'department_name':["Engineering","Operations","Sales"]})
>>> department_df
   department_id department_name
0             1     Engineering
1             2      Operations
2             3           Sales
>>> employee_df=pd.DataFrame({'employee_id':[1,2,3,4,5,6],
    'department_id':[1,2,2,3,1,4]})
>>> employee_df
   employee_id department_id
0            1             1
1            2             2
2            3             2
3            4             3
4            5             1
5            6             4
```

我们可以在有或没有索引/键（index/key）帮助的情况下连接表。通常，基于索引/键的连接速度更快。因此，我建议始终为连接操作设置键/索引。

```
R
> setkey(employee_dt, 'department_id')
> setkey(department_dt, 'department_id')
> department_dt[employee_dt] # employee_dt 左连接 department_dt
   department_id department_name employee_id
1:             1     Engineering           1
2:             1     Engineering           5
3:             2      Operations           2
4:             2      Operations           3
5:             3           Sales           4
6:             4           <NA>           6
> department_dt[employee_dt, nomatch=0] # employee_dt 左连接 department_dt
   department_id department_name employee_id
1:             1     Engineering           1
2:             1     Engineering           5
3:             2      Operations           2
4:             2      Operations           3
5:             3           Sales           4
> employee_dt[department_dt] # employee_dt 右连接 department_dt
   employee_id department_id department_name
1:           1             1     Engineering
2:           5             1     Engineering
3:           2             2      Operations
4:           3             2      Operations
5:           4             3           Sales
```

要连接`data.table` A和B，语法`A[B]`和`B[A]`仅在A和B的键已设置时有效。来自`data.table`包的`merge`函数无论是否有键都可以工作。

```
R
> # merge函数在有键时有效
```

$^7$ https://en.wikipedia.org/wiki/Join_(SQL)

## 96 ■ 数据科学之旅：并行学习 R 与 Python

```
> merge(employee_dt, department_dt, all.x=FALSE, all.y=FALSE) # 内连接
   department_id employee_id department_name
1:             1           1     Engineering
2:             1           5     Engineering
3:             2           2     Operations
4:             2           3     Operations
5:             3           4     Sales
```

```
> merge(employee_dt, department_dt, all.x=TRUE, all.y=FALSE) # employee_dt 左连接 department_dt
   department_id employee_id department_name
1:             1           1     Engineering
2:             1           5     Engineering
3:             2           2     Operations
4:             2           3     Operations
5:             3           4     Sales
6:             4           6          <NA>
```

```
> merge(employee_dt, department_dt, all.x=FALSE, all.y=TRUE) # employee_dt 右连接 department_dt
   department_id employee_id department_name
1:             1           1     Engineering
2:             1           5     Engineering
3:             2           2     Operations
4:             2           3     Operations
5:             3           4     Sales
```

```
> # merge 函数在没有键的情况下也能工作
> setkey(employee_dt, NULL)
> setkey(department_dt, NULL)
> department_dt[employee_dt]
Error in `[.data.table`(department_dt, employee_dt) :
  When i is a data.table (or character vector), the columns to join by must be specified either using 'on=' argument (see ?data.table) or by keying x (i.e. sorted, and, marked as sorted, see ?setkey). Keyed joins might have further speed benefits on very large data due to x being sorted in RAM.
```

```
> merge(employee_dt, department_dt, all.x=FALSE, all.y=FALSE, by.x='department_id', by.y='department_id')
   department_id employee_id department_name
1:             1           1     Engineering
2:             1           5     Engineering
3:             2           2     Operations
4:             2           3     Operations
5:             3           4     Sales
>
```

## 表 3.2：data.table 中连接的语法

| 类型 | 语法 1 | 语法 2 |
| :--- | :--- | :--- |
| A 内连接 B | A[B, nomatch=0] 或 B[A, nomatch=0] | merge(A, B, all.x=FALSE, all.y=FALSE) |
| A 左连接 B | B[A] | merge(A, B, all.x=TRUE, all.y=FALSE) |
| B 右连接 A | A[B] | merge(A, B, all.x=FALSE, all.y=TRUE) |

data.table 的连接操作总结在表 3.2 中。
在 pandas 中，也有不同的方式来连接 DataFrame。我们只关注使用 merge 函数的基本方法（其他方法也可能基于此函数）。

```
>>> department_df.set_index('department_id', inplace=True)
>>> employee_df.set_index('department_id', inplace=True)
>>> pd.merge(employee_df, department_df, how='inner', left_index=True, right_index=True) # 基于索引的内连接
   employee_id department_name
department_id
1             1     Engineering
1             5     Engineering
2             2     Operations
2             3     Operations
3             4     Sales
>>> pd.merge(employee_df, department_df, how='left', left_index=True, right_index=True) # 基于索引的左连接
   employee_id department_name
department_id
1             1     Engineering
1             5     Engineering
2             2     Operations
2             3     Operations
3             4     Sales
4             6     NaN
>>> pd.merge(employee_df, department_df, how='right', left_index=True, right_index=True) # 基于索引的右连接
   employee_id department_name
department_id
1             1     Engineering
1             5     Engineering
2             2     Operations
2             3     Operations
3             4     Sales
```

```
>>> employee_df.reset_index()
>>> department_df.reset_index()
>>> pd.merge(employee_df, department_df, how='inner', left_on='department_id', right_on='department_id') # 直接使用列进行连接（而非基于索引）
   employee_id department_name
department_id
1             1     Engineering
1             5     Engineering
2             2     Operations
2             3     Operations
3             4     Sales
```

我们已经学习了 data.table 和 pandas 的基础知识。事实上，这两个工具中还有许多其他有用的功能未在本章中涵盖。例如，data.table 中的 `.I`/`.N` 符号，以及 pandas 中的 `stack`/`unstack` 方法。

## 第 4 章
随机变量、分布与线性回归

本章我们将探讨一些与随机变量（r.v.）和分布相关的主题。基于随机变量的概念，我们将进一步介绍线性回归模型。

### 4.1 分布回顾

分布从概率的角度描述随机现象。分布与随机变量相关联。一个随机变量由其分布来指定。我们知道随机变量可以是离散的，也可以是连续的。呼叫中心接到的呼叫次数是离散随机变量的一个例子，而阅读本书所花费的时间则是一个连续随机变量。

分布有无数种。许多重要的分布属于某些分布族（即具有特定形式的参数化概率分布集合）。例如，多元正态分布属于指数分布族[^1]。

累积分布函数（CDF）指定了一个实值随机变量 $X$ 的分布情况，即

$F_X(x) = P(X \leq x).$

值得注意的是，CDF 总是单调的。

当 CDF 的导数存在时，我们称 $F$ 的导数为概率密度函数（PDF），用小写 $f_X$ 表示。PDF 与连续随机变量相关。对于离散随机变量，PDF 的对应物称为概率质量函数（PMF）。PMF 给出随机变量等于某个值的概率，但 PDF 并不直接表示概率。

分位数函数是 CDF 的反函数，即

$$Q_X(p) = \inf\{x \in \mathbb{R} : p \leq F_X(x)\}.$$

PDF、CDF 和分位数函数在定量分析中都被广泛使用。在 R 和 Python 中，我们可以找到许多函数来计算这些函数。最著名的分布应该是单变量正态/高斯分布。让我们以高斯随机变量为例进行说明。

```r
# 为了可重复性
set.seed(42)
# 抽取样本
x = rnorm(10, mean=0, sd=2)
print(x)
[1]  2.7419169 -1.1293963  0.7262568  1.2657252  0.8085366
[6] -0.2122490  3.0230440 -0.1893181  4.0368474 -0.1254282
print(mean(x))
[1] 1.094594
print(sd(x))
[1] 1.670898
# 计算 PDF
d = dnorm(x, mean=0, sd=2)
print(d)
[1] 0.07793741 0.17007297 0.18674395 0.16327110 0.18381928
[6] 0.19835103 0.06364496 0.19857948 0.02601446 0.19907926
# 计算 CDF
p = pnorm(x, mean=0, sd=2)
print(p)
[1] 0.9148060 0.2861395 0.6417455 0.7365883 0.6569923 0.4577418
[7] 0.9346722 0.4622928 0.9782264 0.4749971
# 计算分位数
q = qnorm(p, mean=0, sd=2)
print(q)
[1]  2.7419169 -1.1293963  0.7262568  1.2657252  0.8085366
[6] -0.2122490  3.0230440 -0.1893181  4.0368474 -0.1254282
```

我们看到 $qnorm(pnorm(x)) = x$。在 Python 中，我们使用 **numpy** 和 **scipy.stats** 中的函数来实现相同的目的。

```python
>>> import scipy.stats
>>> import numpy as np
>>> np.random.seed(42)
>>> x = np.random.normal(loc=0.0, scale=2.0, size=10)
>>> print(x)
[ 0.99342831 -0.2765286  1.29537708  3.04605971 -0.46830675
 -0.46827391
  3.15842563  1.53486946 -0.93894877  1.08512009]
>>> norm = scipy.stats.norm(loc=0.0, scale=2.0)
>>> d = norm.pdf(x)
>>> print(d)
[0.17632116 0.19757358 0.16172856 0.06254333 0.19407713
 0.19407788
 0.05732363 0.1485901  0.17865677 0.17217026]
>>> p = norm.cdf(x)
>>> print(p)
[0.69030468 0.44501577 0.74140679 0.93612438 0.40743296
 0.40743933
 0.94285637 0.77858846 0.31936529 0.70628362]
>>> q = norm.ppf(p) # ppf 是分位数函数
>>> print(q)
[ 0.99342831 -0.2765286  1.29537708  3.04605971 -0.46830675
 -0.46827391
  3.15842563  1.53486946 -0.93894877  1.08512009]
```

随机变量也可以是多元的。事实上，单变量正态分布是多元正态分布的一个特例，其 PDF 由下式给出

> $$p(\boldsymbol{x}; \boldsymbol{\mu}, \boldsymbol{\Sigma}) = \frac{1}{(2\pi)^{m/2}|\boldsymbol{\Sigma}|^{1/2}} \exp\left(-\frac{1}{2}(\boldsymbol{x} - \boldsymbol{\mu})^T \boldsymbol{\Sigma}^{-1} (\boldsymbol{x} - \boldsymbol{\mu})\right), \quad (4.3)$$

其中 $\boldsymbol{\mu}$ 是随机变量 $\boldsymbol{x}$ 的均值，$\boldsymbol{\Sigma}$ 是其协方差矩阵。

从分布中抽样涉及许多算法，例如蒙特卡洛模拟。首先，让我们看一个简单的例子，我们从一个三维正态分布中抽取样本。

```r
# R
> library(mvtnorm)
> mu = c(1, 2)
> cov = array(
    c(1.0, 0.5, 0.5, 2.0),
    c(2, 2))
```

```python
# Python
>>> from scipy.stats import multivariate_normal as mvn
>>> mu = np.array([1,2])
```

[^1]: https://en.wikipedia.org/wiki/Exponential_family

## 4.2 逆采样与拒绝采样

### 4.2.1 逆采样

从高斯分布或其他著名分布中采样可能就像调用一个函数那样简单。如果我们想从任意分布（已知其累积分布函数）中抽取样本呢？逆采样提供了一种通用解决方案。逆采样的核心思想是，$F_X(x)$ 总是服从 0 到 1 之间的均匀分布。使用逆采样方法抽取样本包含两个步骤：

1.  抽取独立同分布（i.i.d.）的随机变量 $u_1, ..., u_n$，它们服从 0 到 1 之间的均匀分布；
2.  基于累积分布函数计算 $u_1, ..., u_n$ 的分位数 $q_1, ..., q_n$，并将 $q_1, ..., q_n$ 作为所需样本返回。

让我们看看如何使用逆采样技术从累积分布函数为 $f_X(x; \lambda) = 1 - e^{-\lambda x}$ 的指数分布中采样。

**R**
```r
> n=1000
> set.seed(42)
> # 步骤 1，从均匀分布中抽取
> u = runif(n=n, min=0, max=1)
> # 步骤 2，计算分位数
> lambda = 2.0
> x = qexp(u, rate = lambda)
> # 均值接近 1/lambda
> mean(x)
[1] 0.4818323
```

**Python**
```python
>>> import numpy as np
>>> np.random.seed(42)
>>> n=1000
>>> # 步骤 1，从均匀分布(0,1)生成
... u = np.random.uniform(low=0, high=1, size=n)
>>> # 步骤 2，计算分位数
... lamb = 2.0
>>> q = -np.log(1-u)/lamb
>>> np.mean(q)
0.4862529739826122
```

在上面的 R 实现中，我们在步骤 2 使用了内置的分位数函数；然而，对于许多分布，并没有可用的内置分位数函数，因此我们需要自己指定分位数函数（如 Python 实现所示）。

### 4.2.2 拒绝采样

拒绝采样也是一种基本算法，用于在给定概率密度函数 $f_X$ 的情况下为随机变量 $X$ 抽取样本。拒绝采样的基本思想是，从一个概率密度函数为 $f_Y$ 的随机变量 $Y$ 中抽取样本，并以概率 $f_X(x)/(M f_Y(x))$ 接受该样本。$M$ 的选择需满足 $f_X(x)/(M f_Y(x)) \leq 1$。如果生成的样本被拒绝，则重复采样过程，直到被接受。关于拒绝采样的更多理论细节可以在维基百科$^2$中找到。分布 $f_Y$ 被称为提议分布。

让我们尝试从一个在 0 和 $b$ 之间截断的指数分布中抽取样本。该随机变量的概率密度函数由 $f_X(x; \lambda, b) = \lambda e^{-\lambda x} / (1 - e^{-\lambda b})$ 指定。

一种朴素的方法是从未截断的指数分布中采样，并仅接受小于 $b$ 的样本，其实现如下。

**R**
```r
n=1000
set.seed(42)
lambda = 1.0
b = 2.0
x = rep(0, n)
i = 0
while (i<n){
  y = rexp(n = 1, rate = lambda)
  if (y<=b) {
    i=i+1
    x[i] = y
  }
}
```

**Python**
```python
import numpy as np
np.random.seed(42)
lamb, b = 1.0, 2.0
n=1000
x = []
i = 0
while i<n:
  y = np.random.exponential(scale = lamb, size = 1)
  if y<=b:
    x.append(y[0])
    i+=1
```

> $^2$https://en.wikipedia.org/wiki/Rejection_sampling

运行上述代码片段后，我们将从截断指数分布中得到的样本存储在 $x$ 中。

现在让我们使用拒绝采样技术来完成这个任务。由于我们想要采样 0 和 $b$ 之间的随机变量，一个自然的提议分布 $f_Y$ 的选择是 0 和 $b$ 之间的均匀分布，我们选择 $M = b\lambda/(1 - e^{-\lambda b})$。因此，接受概率 $f_X(x)/(M f_Y(x))$ 变为 $e^{-\lambda x}$。

**R**
```r
n=1000
set.seed(42)
lambda = 1.0
b = 2.0
x = rep(0, n)
i = 0
while (i<n){
  # 从提议分布中采样
  y = runif(1, min = 0, max = b)
  # 计算接受概率
  p = exp(-lambda*y)
  if (runif(1)<=p) {
    i=i+1
    x[i] = y
  }
}
```

**Python**
```python
import numpy as np
np.random.seed(42)
lamb, b = 1.0, 2.0
n = 1000
x = []
i = 0
while i < n:
    # 从提议分布中采样
    y = np.random.uniform(low=0, high=b)
    # 计算接受概率
    p = np.exp(-lamb*y)
    if p >= np.random.uniform():
        x.append(y)
        i += 1
```

我们已经看到了如何使用逆采样和拒绝采样抽取样本的基本示例。现在让我们来处理一个更具挑战性的问题。

## 应用 - 从球体中抽取样本

不失一般性，让我们考虑一个单位球体，即半径 $r = 1$。我们想从单位球体中抽取独立同分布的点。

![](img/ac70bdd6844b373e8a31c6faa680d5fc_115_0.png)

这个问题乍一看似乎很简单——我们可以利用球坐标系，并为 $\phi$ 和 $\theta$ 抽取样本。现在的问题是如何为 $\phi$ 和 $\theta$ 采样。一个直接的想法是分别从 0 到 $2\pi$ 和 0 到 $\pi$ 抽取独立的均匀样本 $\phi$ 和 $\theta$。然而，这个想法是不正确的，下面将进行分析。让我们用 $f_P(\phi, \theta)$ 表示 $(\phi, \theta)$ 联合分布的概率密度函数。我们对该概率密度函数进行积分，得到：

$$1 = \int_0^{2\pi} \int_0^{\pi} f_P(\phi, \theta) d\phi d\theta = \int_0^{2\pi} \int_0^{\pi} f_{\Phi}(\phi) f_{\Theta|\Phi}(\theta|\phi) d\phi d\theta. \quad (4.4)$$

如果我们强制 $\Phi$ 在 0 和 $2\pi$ 之间服从均匀分布，那么 $f_{\Phi}(\phi) = 1/2\pi$，并且

$$1 = \int_0^{\pi} f_{\Theta|\Phi}(\theta|\phi) d\theta. \quad (4.5)$$

(4.5) 的一个解是 $f_{\Theta|\Phi}(\theta|\phi) = \sin(\theta)/2$。
因此，我们可以从均匀分布中生成 $\Phi$ 的样本，并从概率密度函数为 $\sin(\phi)/2$ 的分布中生成 $\Theta$ 的样本。为 $\Phi$ 采样很简单，但 $\Theta$ 呢？
我们可以使用逆采样技术。$\Theta$ 的累积分布函数是 $(1-\cos(\theta))/2; 0 \le \theta \le \pi$，分位数函数是 $Q_{\Theta}(p) = \arccos(1-2p)$。
从单位球体采样的实现如下。

**R**
```r
n=2000
set.seed(42)
# 采样 phi
phi = runif(n, min = 0, max = 2*pi)
# 通过逆累积分布函数采样 theta
u = runif(n, min = 0, max = 1)
theta = acos(1-2*u)
# 现在我们计算笛卡尔坐标
x = sin(theta)*cos(phi)
y = sin(theta)*sin(phi)
z = cos(theta)
```

**Python**
```python
import numpy as np
np.random.seed(42)
n = 2000
# 采样 phi
phi = np.random.uniform(low=0, high=2*np.pi, size=n)
# 通过逆累积分布函数采样 theta
u = np.random.uniform(low=0, high=1, size=n)
theta = np.arccos(1-2*u)
# 我们计算笛卡尔坐标
x = np.sin(theta)*np.cos(phi)
y = np.sin(theta)*np.sin(phi)
z = np.cos(theta)
```

![](img/ac70bdd6844b373e8a31c6faa680d5fc_116_0.png)

图 4.1：来自单位球体的均匀样本

这个问题还有其他解决方案，本书不予讨论。一个相关的问题是从球体内部抽取样本。我们可以用类似的方法解决球体内部采样问题，或者使用拒绝采样方法，即从一个立方体中采样，接受比率为 π/6。

## 4.3 联合分布与 Copula

我们并非试图从头介绍这些概念。本节更像是一个回顾。

在上一节中，我们看到了多元正态分布的概率密度函数

## 4.3 多元分布

多元分布也称为联合分布，因为多元随机变量可以被视为多个一元随机变量的联合。联合概率密度函数（PDF）给出了一组随机变量的概率密度。有时我们可能只对一组随机变量中单个随机变量的概率分布感兴趣，这种分布称为边缘分布。边缘分布的PDF可以通过对联合PDF在所有其他随机变量上积分得到。例如，对（4.3）进行积分可以得到一元正态分布的PDF。

联合分布是关于整个总体的分布。在二元高斯随机变量 $(X_1, X_2)$ 的背景下，联合PDF $f_{X_1, X_2}(x_1, x_2)$ 指定了二维平面上所有 $(X_1, X_2)$ 对的概率密度。$X_1$ 的边缘分布仍然是关于整个总体的，因为我们没有从分布函数的支撑集中排除任何点。有时我们只对子总体感兴趣，例如，$(X_1, X_2)$ 中 $X_2 = 2$ 或 $X_2 > 5$ 的子集。我们可以使用条件分布来描述子总体的概率分布。为了表示条件分布，符号 $|$ 经常被使用。我们用 $f_{X_1|X_2=0}(x_1|x_2)$ 表示在 $X_2 = 0$ 条件下 $X_1$ 的分布。根据条件概率规则 $P(A|B) = P(A, B)/P(B)$，计算 $f_{X_1|X_2}(x_1|x_2)$ 是直接的，即 $f_{X_1|X_2}(x_1|x_2) = f_{X_1, X_2}(x_1, x_2)/f_{X_2}(x_2)$。

最著名的联合分布是多元高斯分布。多元高斯分布有许多重要且有用的性质。例如，给定从 $(X_1, ..., X_m)$ 中观测到的 $(X_1, ..., X_k)$，$(X_k + 1, ..., X_m)$ 仍然服从多元高斯分布，这对于高斯过程回归至关重要$^3$。

我们已经看到了从一元高斯分布到多元高斯分布的扩展，那么其他分布呢？例如，两个一元指数分布的联合分布是什么？我们可以使用copula$^4$来达到这个目的。对于随机变量 $(X_1, ..., X_m)$，令 $(U_1, ..., U_m) = (F_{X_1}(X_1), ..., F_{X_m}(X_m))$，其中 $F_{X_k}$ 是 $X_k$ 的累积分布函数（CDF）。我们知道 $U_k$ 服从均匀分布。令 $C(U_1, ..., U_m)$ 表示 $(U_1, ..., U_m)$ 的联合CDF，该CDF称为copula。

有不同的copula函数，其中一种常用的是高斯copula。标准高斯copula定义如下：

$$C_{\Sigma}^{Gauss}(u_1, ..., u_m) = \Phi_{\Sigma}(\Phi^{-1}(u_1), ..., \Phi^{-1}(u_m)),$$

其中 $\Phi$ 表示标准高斯分布的CDF，$\Phi_{\Sigma}$ 表示均值为 $\mathbf{0}$、相关矩阵为 $\Sigma$ 的多元高斯分布的CDF。

让我们看一个通过高斯copula构建的二元指数分布中抽取样本的例子。通过copula抽取多元随机变量的基本思想是先抽取 $U_1, ..., U_m$，然后将其转换为所需的随机变量。

$^3$ http://www.gaussianprocess.org/gpml/chapters/RW2.pdf
$^4$ https://en.wikipedia.org/wiki/Copula_(probability_theory)

108 ■ 数据科学之旅：并行学习R与Python

```R
> library(mvtnorm)
> n = 10000
> set.seed(42)
> rates = c(1.0, 2.0)
> mu = c(0, 0)
> rho = 0.6
> correlation = array(c(1, rho, rho, 1), c(2, 2))
> # 从多元高斯分布中抽样R
> r = rmvnorm(n = n, mean = mu, sigma = correlation)
> # 生成U
> u = pnorm(r)
> # 计算X的分位数
> x1 = qexp(u[, 1], rate = rates[1])
> x2 = qexp(u[, 2], rate = rates[2])
> x = cbind(x1, x2)
> cor(x)
          x1        x2
x1 1.0000000 0.5476137
x2 0.5476137 1.0000000
> apply(x, mean, MARGIN = 2)
          x1        x2
0.9934398 0.4990758
```

```Python
>>> import numpy as np
>>> from scipy.stats import multivariate_normal as mvn
>>> from scipy.stats import norm
>>> mu = np.array([0, 0])
>>> rho = 0.6
>>> cov = np.array([[1, rho],[rho, 1]])
>>> mvn.random_state.seed(42)
>>> n = 10000
>>> uvn = norm(loc=0.0, scale=1.0)
>>> dist = mvn(mean = mu, cov = cov)
>>> rates = [1.0, 2.0]
>>> # 从多元高斯分布中抽样R
... r = dist.rvs(size=n)
>>> # 生成U
... u = uvn.cdf(r)
>>> # 计算X的分位数
... def qexp(u, rate): return -np.log(1-u)/rate
...
```

![](img/ac70bdd6844b373e8a31c6faa680d5fc_119_0.png)

图4.2：通过高斯copula构建的二元指数分布的样本

```Python
>>> x1 = qexp(u[:, 0], rate = rates[0])
>>> x2 = qexp(u[:, 1], rate = rates[1])
>>> x = np.column_stack((x1, x2))
>>> np.corrcoef(x.T)
array([[1.        , 0.57359023],
       [0.57359023, 1.        ]])
>>> np.mean(x, axis=0)
array([0.99768825, 0.50319692])
```

我们绘制了通过copula构建的二元指数分布生成的2000个样本，如图4.2所示。

借助copula，我们甚至可以构建具有不同分布边缘的联合分布。例如，让我们构建一个均匀分布随机变量和一个指数分布随机变量的联合分布。

```R
library(mvtnorm)
n = 10000
set.seed(42)
mu = c(0, 0)
rho = 0.6
correlation = array(c(1, rho, rho, 1), c(2, 2))
# 从多元高斯分布中抽样R
r = rmvnorm(n = n, mean = mu, sigma = correlation)
# 生成U
u = pnorm(r)
```

![](img/ac70bdd6844b373e8a31c6faa680d5fc_120_0.png)

图4.3：来自均匀边缘和指数边缘的联合分布的样本

```R
> # 计算X的分位数
> # X1 ~ exp(1.0); X2 ~ unif(0, 2)
> x1 = qexp(u[, 1], rate = 1.0)
> x2 = qunif(u[, 2], min = 0, max = 2)
> cor(x1, x2)
[1] 0.5220363
```

## 4.4 拟合分布

统计学用于通过数据解决现实世界的问题。在许多情况下，我们可能有一组随机变量的观测值，并想知道这些观测值服从的分布。事实上，在拟合分布的过程中涉及两个问题。首先，拟合哪种分布？其次，给定分布后，如何估计参数。这两个问题本质上与我们在监督学习中必须回答的问题相同。在监督学习中，我们需要选择一个模型并估计参数（如果模型有参数）。我们也可以将这两个问题称为模型选择和模型拟合。通常，模型选择是基于模型拟合来完成的。

分布拟合中两种广泛使用的方法是矩估计法和最大似然法。本节我们将介绍矩估计法。最大似然法将在第6章中介绍。随机变量的第 $k$ 阶矩定义为 $\mu_k = E(x^k)$。如果有 $m$ 个参数，通常我们根据参数推导出前 $m$ 个理论矩，并通过将这些理论矩与样本矩 $\hat{\mu}_k = 1/n \sum_1^n x_i^k$ 相等来得到估计值。

让我们以一元高斯分布为例。我们想要估计均值 $\mu$ 和方差 $\sigma^2$。第一和第二理论矩分别是 $\mu$ 和 $\mu^2 + \sigma^2$。因此，估计值 $\hat{\mu}$ 和 $\hat{\sigma}^2$ 分别是 $1/n \sum_{i=1}^n x_i$ 和 $1/n \sum_{i=1}^n x_i^2 - (1/n \sum_{i=1}^n x_i)^2 = 1/n \sum_{i=1}^n (x_i - \hat{\mu})^2$。下面的代码片段展示了实现。

```R
> set.seed(42)
> n = 1000
> mu = 2.5
> var = 1.6
> x = rnorm(n, mu, sqrt(var))
> mu_est = mean(x)
> var_est = mean((x-mu_est)^2)
> print(mu_est)
[1] 2.467334
> print(var_est)
[1] 1.60647
```

```Python
>>> import numpy as np
>>> np.random.seed(42)
>>> n = 1000
>>> mu, var = 2.5, 1.6
>>> x = np.random.normal(2.5, 1.6**0.5, size=n)
>>> mu_est = np.mean(x)
>>> var_est = np.mean((x-mu_est)**2)
>>> print(mu_est)
2.524453331300827
>>> print(var_est)
1.5326479835704276
```

我们也可以将另一个分布拟合到从正态分布生成的数据上。但哪一个更好？一个答案是比较在拟合参数处计算的似然函数，并选择给出较大似然值的那个。

请注意，拟合分布的不同方法可能导致不同的参数估计。例如，使用最大似然法估计的总体方差与使用矩估计法得到的不同。实际上，使用矩估计法得到的总体均值估计量是有偏的，而使用最大似然法得到的估计量是无偏的。

## 4.5 置信区间

在上一节中，我们已经看到了分布的参数估计。然而，无论是矩估计法还是最大似然估计得到的参数估计值，都不是未知参数的精确值。分布拟合存在不确定性，因为用于拟合分布的数据通常只是一个随机样本，而不是总体。假设我们可以重复分布拟合过程 $m$ 次，每次收集一个大小为 $n$ 的随机样本（即，对感兴趣的随机变量收集 $n$ 个观测值），那么我们将得到 $n$ 个分布参数的估计值。哪个估计值最好使用？事实上，所有这 $n$ 个估计值都是估计量随机变量的观测值。估计量是随机样本的函数，其本身也是一个随机变量。例如，eq1 是高斯分布中 $\mu$ 参数的一个估计量。

### 4.5.1 中心极限定理

现在我们知道，当我们拟合一个分布时，参数估计值并非未知参数的真实值。问题在于如何量化这种不确定性？要回答这个问题，我们最好了解估计量的分布。以高斯分布为例，估计量 $\hat{\mu}$ 服从什么分布？显而易见，由于每个 $X_i$ 都服从高斯分布（独立高斯随机变量之和仍服从高斯分布），该估计量也服从高斯分布。但如果 $X_i$ 来自任意分布呢？我们或许仍能推导出样本均值 $\hat{\mu}$ 在任意分布下的精确分布，但有时推导过程可能并不简单。一个简单的思路是使用中心极限定理（CLT），该定理指出：当样本量足够大时，来自具有有限方差总体的随机样本均值的分布近似服从正态分布。更具体地说，$\sqrt{n}(\bar{X} - \mu)/\sigma \xrightarrow{d} N(0, 1)$，其中 $\mu$ 和 $\sigma$ 分别是总体均值和标准差。有时我们不知道总体标准差的真实值，此时可以用样本标准差 $S$ 代替，因此有 $\sqrt{n}(\bar{X} - \mu)/S \xrightarrow{d} N(0, 1)$。

我们知道，如果 $Z$ 是一个高斯随机变量，则 $P(-Z_{(1+\alpha)/2} < Z \le Z_{(1+\alpha)/2}) = \alpha$，其中 $Z_u$ 表示 $u$ 分位数。根据中心极限定理，$P(-Z_{(1+\alpha)/2} \le \sqrt{n}(\bar{X} - \mu)/S \le Z_{(1+\alpha)/2}) = \alpha$，这进一步推导出 $P(\bar{X} - Z_{(1+\alpha)/2}S/\sqrt{n} \le \mu \le \bar{X} + Z_{(1+\alpha)/2}S/\sqrt{n}) = \alpha$。区间 $\bar{X} \pm Z_{(1+\alpha)/2}S/\sqrt{n}$ 被称为总体均值 $\mu$ 的 $\alpha$ 置信区间（CI）。例如，由于 $Z_{(1+0.95)/2} = 1.96$，95% 置信区间构建为 $\bar{X} \pm 1.96S/\sqrt{n}$。当然，如果我们知道 $\sigma$ 的确切值，也可以使用 $\bar{X} \pm 1.96\sigma/\sqrt{n}$。

我们展示一个正态分布总体均值置信区间计算的例子。

```r
> set.seed(42)
> n = 1000
> mu = 2.5
> var = 1.6
> x = rnorm(n, mu, sqrt(var))
> mu_est = mean(x)
> # we can also calculate S with sd(x) in R
> S = sqrt(sum((x - mu_est) ^ 2) / (n - 1))
> alpha = 0.95
> Z_alpha = qnorm((1 + alpha) / 2)
> CI = c(mu_est - Z_alpha * S / sqrt(n), mu_est + Z_alpha * S / sqrt(n))
> print(CI)
[1] 2.388738 2.545931
```

```python
>>> import numpy as np
>>> import scipy
>>> np.random.seed(42)
>>> n = 1000
>>> mu, var = 2.5, 1.6
>>> norm = scipy.stats.norm(loc=0, scale=1)
>>> x = np.random.normal(mu, var**0.5, size=n)
>>> mu_est = np.mean(x)
>>> S = np.sqrt(np.sum((x-mu_est)**2)/(n-1))
>>> alpha = 0.95
>>> Z_alpha = norm.ppf((1+alpha)/2)
>>> CI = [mu_est - Z_alpha*S/np.sqrt(n), mu_est + Z_alpha*S/np.sqrt(n)]
>>> print(CI)
[2.4476842124240363, 2.6012224501776178]
```

置信区间的解释比较微妙。95% 置信区间并不意味着构建的区间包含真实总体均值的概率是 0.95。实际上，构建的置信区间本身也是一个随机变量，因为它是基于每次收集的随机样本创建的。按照教科书的经典解释，当我们重复多次创建置信区间的步骤时，真实参数落入该区间的概率等于 α。让我们通过一个例子来理解这一点。

```r
> set.seed(42)
> B = 1000
> n = 1000
> mu = 2.5
> var = 1.6
> alpha = 0.95
> Z_alpha = qnorm((1 + alpha) / 2)
> coverage = rep(0, B)
> for (i in 1:B) {
+   x = rnorm(n, mu, sqrt(var))
+   mu_est = mean(x)
+   S = sqrt(sum((x - mu_est) ^ 2) / (n - 1))
+   CI = c(mu_est - Z_alpha * S / sqrt(n), mu_est + Z_alpha * S / sqrt(n))
+   coverage[i] = (mu >= CI[1]) && (mu <= CI[2])
+ }
> # the coverage probability should be close to alpha
> print(mean(coverage))
[1] 0.941
```

### 4.5.2 Bootstrap

到目前为止，我们已经了解了如何为样本均值创建置信区间。如果我们感兴趣的是量化其他参数的不确定性，例如随机变量的方差，该怎么办？如果我们使用最大似然法估计这些参数，仍然可以使用大样本理论以类似的方式构建置信区间。然而，本书不会讨论这种方法。或者，我们可以使用 Bootstrap 技术。

Bootstrap 简单而强大。它是一种基于模拟的技术。如果我们想估计一个量 $\theta$，首先将 $\theta$ 的估计量写成随机样本的函数，即 $\hat{\theta} = g(X_1, ..., X_n)$。接下来，我们只需抽取一个随机样本并计算 $\hat{\theta}$，然后重复此过程 $B$ 次，得到一组 $\hat{\theta}$，记为 $\hat{\theta}^{(1)}, ..., \hat{\theta}^{(B)}$。从这些模拟的 $\hat{\theta}$ 中，我们可以简单地使用分位数 $\hat{\theta}_{(1-\alpha)/2}$ 和 $\hat{\theta}_{(1+\alpha)/2}$ 来构建 $\alpha$ 置信区间。Bootstrap 方法还有其他变体，思路类似。

让我们尝试使用 Bootstrap 为高斯分布随机变量的总体方差构建一个 95% 置信区间。

```r
> set.seed(42)
> B = 1000
> n = 1000
> mu = 2.5
> var = 1.6
> alpha = 0.95
> Z_alpha = qnorm((1 + alpha) / 2)
> var_sample = rep(0, B)
> for (i in 1:B) {
+   x = rnorm(n, mu, sqrt(var))
+   var_sample[i] = sum((x-mean(x))^2)/(n-1)
+ }
> quantile(var_sample, c((1-alpha)/2, (1+alpha)/2))
   2.5%    97.5%
1.466778 1.738675
```

## 4.6 假设检验

我们已经讨论了置信区间，它用于量化参数估计中的不确定性。参数估计不确定性的根本原因在于我们基于随机样本进行推断。假设检验是另一种与置信区间计算相关的技术。

假设检验是基于随机样本对总体做出的断言。该断言可以针对单个总体或多个总体。当我们收集一个随机样本时，我们可能会尝试使用该随机样本来判断假设。通常，假设检验包含两个假设。

- $H_0$：原假设；
- $H_1$：备择假设。

当我们进行假设检验时，有两种可能的结果：a) 如果证据很可能支持备择假设，则拒绝 $H_0$；b) 由于证据不足，不拒绝 $H_0$。

理解假设检验的关键点是显著性水平，通常记为 $\alpha$。当原假设为真时，拒绝原假设被称为第一类错误。显著性水平就是犯第一类错误的概率。当备择假设为真时，接受原假设被称为第二类错误。犯第二类错误的概率记为 $\beta$。$1 - \beta$ 被称为检验的功效。

进行假设检验需要遵循几个步骤。首先，我们必须指定原假设和备择假设，以及显著性水平。接下来，我们根据收集的数据计算检验统计量。最后，我们计算 $p$ 值。如果 $p$ 值小于显著性水平，我们拒绝原假设；否则我们接受它。有些书可能会描述一个将检验统计量与临界区域进行比较的过程，这本质上与 $p$ 值方法相同。进行假设检验的真正挑战在于计算 $p$ 值，其计算取决于使用哪种假设检验。请注意，$p$ 值本身是一个随机变量，因为它是从随机样本计算得出的。当原假设为真时，$p$ 值的分布是从 0 到 1 的均匀分布。

$p$ 值也是一个条件概率。关于 $p$ 值的一个主要误解是，它是在给定观测数据的情况下原假设为真的条件概率。实际上，$p$ 值是在原假设为真的条件下观测到该数据的概率。

由于多种原因，本书不会深入探讨 $p$ 值的计算。但基本思路是找出检验统计量的统计分布。让我们跳过所有背后的理论，直接介绍 R/Python 中的工具。

### 4.6.1 单样本 $t$ 检验

单样本 $t$ 检验可能是最基本且最有用的假设检验之一。它可以确定对于连续随机变量，样本均值是否与假设的总体均值存在统计学上的差异。使用单样本 $t$ 检验通常需要一些假设。例如，观测值应该是独立的。另一个假设是正态性，即总体应服从正态分布或近似正态分布。正态性假设存在争议，但这超出了本书的范围。

在单样本 $t$ 检验中，备择假设可以是双侧的，也可以是单侧的。

### 4.6.2 双样本 t 检验

双侧 $H_1$ 并未指明总体均值是大于还是小于假设的总体均值。相反，单侧 $H_1$ 则指明了方向。现在让我们看看如何在 R/Python 中进行单样本 $t$ 检验。

```r
> set.seed(42)
> n = 50
> mu = 2.5
> sigma = 1.0
> # set the significance level
> alpha = 0.05
> # sample 50 independent observations from a normal distribution
> x = rnorm(n, mu, sigma)
> mu_test = 2.5
>
> # first, let's do two-sided t test
> # H0: the population mean is equal to mu_test
> # H1: the population mean is not equal to mu_test
> t1 = t.test(x, alternative = "two.sided", mu = mu_test)
> print(t1)

	One Sample t-test

data:  x
t = -0.21906, df = 49, p-value = 0.8275
alternative hypothesis: true mean is not equal to 2.5
95 percent confidence interval:
 2.137082 2.791574
sample estimates:
mean of x
 2.464328

> # based on the p-value (> alpha), we accept the null hypothesis stated above
> t1$value
NULL
>
> # next, let's do a one-sided t test
> # H0: the population mean is equal to mu_test
> # H1: the population mean is greater than mu_test
> t2 = t.test(x, alternative = "greater", mu = mu_test)
> print(t2)

	One Sample t-test

data:  x
t = -0.21906, df = 49, p-value = 0.5862
alternative hypothesis: true mean is greater than 2.5
95 percent confidence interval:
 2.191313      Inf
sample estimates:
mean of x
 2.464328

> # based on the p-value (> alpha), we accept the null hypothesis stated above
> t2$p.value
[1] 0.5862418
>
> # let's change mu_test and perform a one-sided test again
> mu_tes_new = 2.0
> t3 = t.test(x, alternative = "greater", mu = mu_tes_new)
> print(t3)

	One Sample t-test

data:  x
t = 2.8514, df = 49, p-value = 0.003177
alternative hypothesis: true mean is greater than 2
95 percent confidence interval:
 2.191313      Inf
sample estimates:
mean of x
 2.464328

> # based on the p-value (< alpha), we reject the null hypothesis stated above, i.e., we conclude the population mean is greater than 2.
> t3$p.value
[1] 0.003177329
```

```python
>>> import numpy as np
>>> from scipy.stats import ttest_1samp
>>> np.random.seed(42)
>>> n = 50
>>> mu, sigma = 2.5, 1.0
>>> # generate 50 independent samples from a normal distribution
... x = np.random.normal(mu, sigma, size=n)
>>> alpha = 0.05
>>> mu_test = 2.5
>>> # H0: population mean equals mu_test
... # H1: population mean does not equal to mu_test
... # perform a two-sided t test
... t1 = ttest_1samp(x, mu_test)
>>> # based on the p-value (> alpha), we accept the null hypothesis stated above
... print(t1.pvalue)
0.09403837414922567
```

在 R 代码片段中，我们展示了单样本 t 检验的单侧和双侧检验。然而，在 Python 程序中，我们只展示了双侧检验。使用相同的函数以间接方式进行单侧检验是可行的，但我认为这里不值得讨论。对于假设检验，R 似乎比 Python 是更好的选择。

双样本 t 检验比单样本 t 检验稍微复杂一些。实践中常用两种类型的 t 检验，即配对 t 检验和非配对 t 检验。在配对 t 检验中，样本是成对的。例如，我们可能想知道人类早晨和晚上的血压是否存在显著差异。假设检验可能有所帮助。为此，我们可以进行一项实验，分别从多名参与者那里收集早晨和晚上的血压数据。令 $X_i$ 表示参与者 $i$ 的早晨血压，$Y_i$ 表示其晚上血压。由于这对数据来自同一个人，我们应该将 $X_i$ 和 $Y_i$ 配对。然后可以使用配对 t 检验来比较总体均值。零假设通常声明两个总体均值的差值等于一个假设值。就像单样本 t 检验一样，我们可以进行单侧或双侧配对 t 检验。

现在让我们看看如何在 R/Python 中进行配对 t 检验。

```r
> library(mvtnorm)
> set.seed(42)
> n = 50
> # we sample from a bivariate normal distribution
> mu = c(2.0, 1.0)
> sigma = diag(c(1.0, 1.5))
> # significance level
> alpha = 0.95
> # sample 50 independent observations from the normal distribution
> mu_diff = 1.2
> x = rmvnorm(n, mu, sigma)
>
> # first, let's do a two-sided t test
> # H0: the population means' difference is equal to mu_diff
> # H1: the population means' difference is not equal to mu_diff
> t.test(x=x[,1], y=x[,2], mu=mu_diff, paired = TRUE,
+        alternative = "two.sided")

	Paired t-test

data:  x[, 1] and x[, 2]
t = -0.86424, df = 49, p-value = 0.3917
alternative hypothesis: true difference in means is not equal to 1.2
95 percent confidence interval:
 0.5417625 1.4623353
sample estimates:
mean of the differences
          1.002049

> # we can't reject H0 based on the fact p-value>alpha
>
> # next, let's do an one-sided t test
> # H0: the population means' difference is equal to mu_diff
> # H1: the population means' difference is less than mu_diff
> t.test(x=x[,1], y=x[,2], mu=mu_diff, paired = TRUE,
+        alternative = "less")

	Paired t-test

data:  x[, 1] and x[, 2]
t = -0.86424, df = 49, p-value = 0.1958
alternative hypothesis: true difference in means is less than 1.2
95 percent confidence interval:
     -Inf 1.386057
sample estimates:
mean of the differences
          1.002049

> # we can't reject H0 based on the fact p-value>alpha
```

配对 $t$ 检验也可以在 Python 中完成，但我们不会展示示例。非配对 $t$ 检验也是关于两个总体均值的差异，但样本不是配对的。例如，我们可能想研究男性的平均血压是否高于女性。在非配对 $t$ 检验中，我们还必须指定是否假设两个总体具有相等的方差。

```r
> set.seed(42)
> n = 50
> alpha = 0.05
> mu1 = 2.0
> mu2 = 1.0
> sigma1 = 1.0
> sigma2 = 1.5
> # generate two samples independently
> x1 = rnorm(n, mu1, sigma1)
> x2 = rnorm(n, mu2, sigma2)
> # first, let's do a two-sided t test
> # assume equal variance for the two populations
> mu_diff = 0.5
> # H0: the population means' difference is equal to mu_diff
> # H1: the population means' difference is not equal to mu_diff
> t.test(x1, x2, alternative = "two.sided", mu = mu_diff, paired = FALSE, var.equal = TRUE)

	Two Sample t-test

data:  x1 and x2
t = 1.2286, df = 98, p-value = 0.2222
alternative hypothesis: true difference in means is not equal to 0.5
95 percent confidence interval:
 0.3072577 1.3192945
sample estimates:
mean of x mean of y
 1.964328  1.151052

> # we accept the null hypothesis since p-value>alpha
>
> # now, we don't assume the equal variance
> t.test(x1, x2, alternative = "two.sided", mu = mu_diff, paired = FALSE, var.equal = FALSE)

	Welch Two Sample t-test

data:  x1 and x2
t = 1.2286, df = 94.78, p-value = 0.2223
alternative hypothesis: true difference in means is not equal to 0.5
95 percent confidence interval:
 0.3070428 1.3195094
sample estimates:
mean of x mean of y
 1.964328  1.151052

> # there is no big change for p-value, we also accept the null hypothesis since p-value>alpha
>
> # let's try a one sided test without equal variance
> # H0: the population means' difference is equal to mu_diff
> # H1: the population means' difference larger than mu_diff
> t.test(x1, x2, alternative = "less", mu = mu_diff, paired = FALSE, var.equal = FALSE)

	Welch Two Sample t-test

data:  x1 and x2
t = 1.2286, df = 94.78, p-value = 0.8889
alternative hypothesis: true difference in means is less than 0.5
95 percent confidence interval:
     -Inf 1.236837
sample estimates:
mean of x mean of y
 1.964328  1.151052

> # we accept the null hypothesis since p-value>alpha
```

还有许多其他重要的假设检验，例如卡方检验<sup>5</sup>、似然比检验<sup>6</sup>。

<sup>5</sup>https://en.wikipedia.org/wiki/Chi-squared_test
<sup>6</sup>https://en.wikipedia.org/wiki/Likelihood-ratio_test

## 4.7 线性回归基础

关于线性回归理论的书籍有很多，例如 [9] 和 [10]。那么，在另一本关于数据科学的书中再写几节关于这些模型的内容，目的是什么呢？许多读者可能更感兴趣的是如何实现自己的回归模型，而不是使用现成的软件包。在本章结束时，我们将在 R/Python 中构建自己的线性回归模型。我们还将看到如何在不同的回归（如线性回归和带有 L2 惩罚项的回归）中重用一些函数。

我们从线性回归的矩阵形式开始。

$$y = X\beta + \epsilon, \quad (4.7)$$

其中，列向量 $y$ 包含 $n$ 个因变量的观测值，$X$ 是一个 $n \times (p+1)$ 的矩阵（$n > p$），其第一列是常数向量 $\mathbf{1}$，$\beta$ 是需要根据数据估计的未知总体参数的列向量，$\epsilon$ 是误差项（或噪声）。为了说明，(4.7) 可以扩展为

$$\begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix} = \begin{bmatrix} 1 & X_{11} & X_{21} & \cdots & X_{p1} \\ 1 & X_{12} & X_{22} & \cdots & X_{p2} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & X_{1n} & X_{2n} & \cdots & X_{pn} \end{bmatrix} \begin{bmatrix} \beta_0 \\ \beta_1 \\ \vdots \\ \beta_p \end{bmatrix} + \begin{bmatrix} \epsilon_1 \\ \epsilon_2 \\ \vdots \\ \epsilon_n \end{bmatrix} \quad (4.8)$$

我们采用普通最小二乘法（OLS）$^7$ 来估计模型参数 $\beta$，因为它比其他估计方法（如最大似然估计$^8$）需要更少的假设。假设估计的模型参数表示为 $\hat{\beta}$；我们定义系统的残差向量为 $e = y - X\hat{\beta}$。OLS 的思想是找到能使残差平方和（SSR）最小化的 $\hat{\beta}$，即

$$\min_{\hat{\beta}} \quad e'e \quad (4.9)$$

现在的问题是如何求解优化问题 (4.9)。首先，让我们展开 SSR。

$$\begin{aligned} e'e &= (y - X\hat{\beta})'(y - X\hat{\beta}) \\ &= y'y - 2\hat{\beta}'X'y + \hat{\beta}'X'X\hat{\beta} \end{aligned} \quad (4.10)$$

一阶和二阶导数计算如下

$$\begin{cases} \frac{\partial e'e}{\partial \hat{\beta}} = -2X'y + 2X'X\hat{\beta} \\ \frac{\partial^2 e'e}{\partial \hat{\beta}\partial \hat{\beta}'} = 2X'X. \end{cases} \quad (4.11)$$

我们看到二阶导数是半正定的，这意味着 OLS 中的 SSR 是一个凸函数（参见 [3] 中的第 3.1.4 节），对于无约束凸优化问题，最优性的必要且充分条件是一阶导数等于 0（参见 [3] 中的第 4.2.3 节）。凸函数的优化在机器学习中非常重要。实际上，许多机器学习模型的参数估计都是凸优化问题。

基于上述分析，(4.9) 的解由 (4.12) 给出。

$$\hat{\beta} = (X'X)^{-1}X'y$$

现在看来我们已经准备好在 R/Python 中编写自己的线性回归模型了。(4.12) 中的解涉及矩阵转置、乘法和求逆，这些在 R 和 Python 中都得到支持。在 Python 中，我们可以使用 **numpy** 模块进行矩阵运算。

然而，在实践中，我们并不直接使用 (4.12) 来求解线性回归。为什么？让我们看一个例子，其中

$$x = \begin{bmatrix} 1e+6 & -1 \\ -1 & 1e-6 \end{bmatrix}.$$

```
R:
> x=array(
    c(10^6,-1,-1,10^-6),
    c(2, 2))
> # solve() 会返回逆矩阵
> solve(t(x) %*% x)
Error in solve.default(
    t(x) %*% x) :
  system is computationally
singular: reciprocal
condition number =
2.22044e-28

Python:
>>> import numpy as np
>>> x=np.array([[1e6
    ,-1],[-1,1e-6]])
>>> np.linalg.inv(np.dot(x.
    transpose(),x))
array([[4.50359963e+03,
    4.50359963e+09],
       [4.50359963e+09,
    4.50359963e+15]])
```

上面的 R 代码由于 $X'X$ 的奇异性而抛出错误。有趣的是，相应的 Python 代码行为与 R 不同，这已被报告为 github$^9$ 上的一个问题。

当矩阵 $X'X$ 是奇异的时，如何求解 OLS 问题？在本书中，我们将重点介绍基于 QR 分解的解法。奇异值分解（SVD）也可用于求解 OLS，但这不在本书的讨论范围内。

在线性代数中，矩阵 $X$ 的 QR 分解$^{10}$ 会将 $X$ 分解为一个乘积，即 $X = QR$，其中 $Q$ 是正交矩阵，$R$ 是上三角矩阵。由于矩阵 $Q$ 是正交的（$Q' = Q^{-1}$），我们有

$^9$ https://github.com/numpy/numpy/issues/10471
$^{10}$ https://en.wikipedia.org/wiki/QR_decomposition

$$\begin{aligned} \hat{\beta} &= (X'X)^{-1}X'y \\ &= (R'Q'QR)^{-1}R'Q'y \\ &= (R'R)^{-1}R'Q'y \\ &= R^{-1}Q'y \end{aligned} \quad (4.13)$$

现在，根据 (4.13)，我们可以借助 QR 分解来编写简单的 R/Python 线性回归函数。

```r
# chapter4/qr_solver.R
qr_solver=function(x,y){
  qr.coef(qr(x),y)
}
```

```python
# chapter4/qr_solver.py
import numpy as np

def qr_solver(x,y):
    q,r=np.linalg.qr(x)
    p = np.dot(q.T,y)
    return np.dot(np.linalg.inv(r),p)
```

当然，在生产环境中我们不需要实现自己的 OLS 求解器；但如果你确实需要，仍然可以找到一些编写良好且经过充分测试的函数，如 `np.linalg.lstsq`，以节省从头开始编写的时间和精力。

好了，现在我们已经完成了 R 和 Python 中线性回归模型的训练部分。训练模型后，我们希望使用它，即基于模型进行预测。对于大多数机器学习模型，训练比预测复杂得多（例外包括像 KNN 这样的懒惰学习模型）。让我们继续开发我们自己的线性回归模型，加入预测函数，并将所有内容封装在一个对象中。

```r
# chapter4/linear_regression.R
library(R6)
LR = R6Class(
  "LR",
  public = list(
    coef = NULL,
    initialize = function() {

    },
    fit = function(x, y) {
      self$qr_solver(cbind(1, x), y)
    },
    qr_solver = function(x, y) {
      self$coef = qr.coef(qr(x), y)
    },
    predict = function(new_x) {
      cbind(1, new_x) %*% self$coef
    }
  )
)
```

```python
import numpy as np

class LR:
    def __init__(self):
        self.coef = None

    def qr_solver(self, x, y):
        q, r = np.linalg.qr(x)
        p = np.dot(q.T, y)
        return np.dot(np.linalg.inv(r), p)

    def fit(self, x, y):
        self.coef = self.qr_solver(np.hstack((np.ones((x.shape[0], 1)), x)), y)

    def predict(self, x):
        return np.dot(np.hstack((np.ones((x.shape[0], 1)), x)), self.coef)
```

现在，让我们尝试使用我们的线性回归模型来解决一个真实的回归问题，使用波士顿数据集<sup>11</sup>，并检查结果。

```r
> source('linear_regression.R')
>
> library(MASS) # 从该包加载波士顿数据
>
> lr = LR$new()
> # -i 表示从数据框中排除第 i 列
> lr$fit(data.matrix(Boston[,-ncol(Boston)]),Boston$medv)
> print(lr$coef)
```

<sup>11</sup>https://www.cs.toronto.edu/ delve/data/boston/bostonDetail.html

```
                   crim              zn            indus
                  chas
3.645949e+01 -1.080114e-01  4.642046e-02  2.055863e-02
   2.686734e+00
           nox              rm              age              dis
                  rad
-1.776661e+01  3.809865e+00  6.922246e-04 -1.475567e+00
   3.060495e-01
           tax        ptratio            black            lstat
-1.233459e-02 -9.527472e-01  9.311683e-03 -5.247584e-01
> # 让我们在相同的数据上进行预测
> pred=lr$predict(data.matrix(Boston[,-ncol(Boston)]))
> print(pred[1:5])
[1] 30.00384 25.02556 30.56760 28.60704 27.94352
>
> # 与 R 内置的线性回归模型进行比较
> rlm = lm(medv ~ ., data=Boston)
> print(rlm$coef)
  (Intercept)              crim              zn            indus
                  chas
3.645949e+01 -1.080114e-01  4.642046e-02  2.055863e-02
   2.686734e+00
           nox              rm              age              dis
                  rad
-1.776661e+01  3.809865e+00  6.922246e-04 -1.475567e+00
   3.060495e-01
           tax        ptratio            black            lstat
-1.233459e-02 -9.527472e-01  9.311683e-03 -5.247584e-01
> print(rlm$fitted[1:5])
          1              2              3              4              5
30.00384 25.02556 30.56760 28.60704 27.94352
```

```python
>>> from sklearn.datasets import load_boston
>>> from linear_regression import LR
>>> boston = load_boston()
>>> X, y = boston.data, boston.target
>>> # 首先，让我们运行我们自己的线性回归
... lr = LR()
>>> lr.fit(X, y)
>>> print(lr.coef)
[ 3.64594884e+01 -1.08011358e-01  4.64204584e-02  2.05586264e-02
  2.68673382e+00 -1.77666112e+01  3.80986521e+00  6.92224640e-04
```

## 4.8 岭回归

求解由 (4.9) 指定的线性回归模型有什么问题？这种方法本身完全没有问题。但我想引用我最喜欢的一句话——“本质上，所有模型都是错误的，但有些是有用的”¹²。(4.9) 为模型 (4.7) 提供了一种解决方案。还有一些替代方案，例如 Lasso 回归和岭回归。在本节中，让我们重点关注岭回归。

什么是岭回归？岭回归并不改变模型本身，而是改变了估计模型参数的方式。通过朴素的 OLS，我们直接最小化 SSR。在岭回归中，我们通过添加一个额外的惩罚项来改变目标函数（在机器学习模型中通常称为损失函数）

$$\min_{\beta} \quad e'e + \lambda \beta'\beta. \tag{4.14}$$

优化问题 (4.14) 仍然是一个无约束优化问题，并且是凸的。它也可以表述为一个约束凸优化问题，如下所示：

$$\min_{\beta} \quad e'e \tag{4.15}$$
$$\text{subject to} \quad \beta'\beta \le t.$$

¹² https://en.wikipedia.org/wiki/All_models_are_wrong

岭回归背后的理论可以在《统计学习基础》[9] 中找到。现在让我们将注意力转向岭回归的实现。(4.15) 的解可以通过与 (4.9) 相同的方式获得，即：

$$\hat{\beta} = (X'X + \lambda I)^{-1} X'y.$$

同样，在实践中，我们不使用 (4.16) 来实现岭回归，原因与我们不使用 (4.12) 来求解无惩罚线性回归相同。

实际上，我们不需要新的技术来求解 (4.14)。让我们对 (4.14) 中的目标函数进行一些变换：

$$e'e + \lambda \beta'\beta = \sum_{i=1}^n (y_i - x_i'\beta)^2 + \sum_{i=1}^p (0 - \sqrt{\lambda}\beta_i)^2$$

，其中 $x_i = [1, X_{1i}, X_{2i}, ..., X_{pi}]'$。

让我们定义一个增广数据集：

$$X_\lambda = \begin{bmatrix} 1 & X_{11} & X_{21} & \cdots & X_{p1} \\ 1 & X_{12} & X_{22} & \cdots & X_{p2} \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ 1 & X_{1n} & X_{2n} & \cdots & X_{pn} \\ \sqrt{\lambda} & 0 & 0 & \cdots & 0 \\ 0 & \sqrt{\lambda} & 0 & \cdots & 0 \\ 0 & 0 & \sqrt{\lambda} & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & 0 & \sqrt{\lambda} \end{bmatrix}, \quad y_\lambda = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \\ 0 \\ 0 \\ 0 \\ \vdots \\ 0 \end{bmatrix}.$$

如果我们对 $X_\lambda$ 回归 $y_\lambda$，那么 OLS 解就是我们想要的。然而，通常惩罚项不会应用于截距项。因此，我们修改 $y_\lambda$ 和 $X_\lambda$ 为：

$$X_\lambda = \begin{bmatrix} 1 & X_{11} & X_{21} & \cdots & X_{p1} \\ 1 & X_{12} & X_{22} & \cdots & X_{p2} \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ 1 & X_{1n} & X_{2n} & \cdots & X_{pn} \\ 0 & \sqrt{\lambda} & 0 & \cdots & 0 \\ 0 & 0 & \sqrt{\lambda} & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & 0 & \sqrt{\lambda} \end{bmatrix}, \quad y_\lambda = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \\ 0 \\ 0 \\ \vdots \\ 0 \end{bmatrix}.$$

现在我们准备好根据上述描述来实现我们自己的岭回归模型。在应用岭回归之前，通常会对自变量进行标准化¹³，以使不同变量处于相同的数量级。

```
chapter4/linear_regression_ridge.R
```

```r
library(R6)
LR_Ridge = R6Class(
  "LR_Ridge",
  public = list(
    coef = NULL,
    mu = NULL,
    sd = NULL,
    lambda = NULL,
    initialize = function(lambda) {
      self$lambda = lambda
    },
    scale = function(x) {
      self$mu = apply(x, 2, mean)
      self$sd = apply(x, 2, function(e) {
        sqrt((length(e) - 1) / length(e)) * sd(e)
      })
    },
    transform = function(x) {
      return(t((t(x) - self$mu) / self$sd))
    },
    fit = function(x, y) {
      self$scale(x)
      x_transformed = self$transform(x)
      x_lambda = rbind(x_transformed, diag(rep(sqrt(self$lambda),
        ncol(x))))
      y_lambda = c(y, rep(0, ncol(x)))
      self$qr_solver(cbind(c(rep(1, nrow(
        x
      )), rep(0, ncol(
        x
      ))), x_lambda), y_lambda)
    },
    qr_solver = function(x, y) {
      self$coef = qr.coef(qr(x), y)
    },
    predict = function(new_x) {
      new_x_transformed = self$transform(new_x)
      cbind(rep(1, nrow(new_x)), new_x_transformed) %*% self$
        coef
    }
  )
)
```

130 ■ 数据科学之旅：并行学习 R 和 Python

```
Python chapter4/linear_regression_ridge.py

import numpy as np
from sklearn.preprocessing import StandardScaler

class LR_Ridge:
    def __init__(self, l):
        self.l = l
        self.coef = None
        self.scaler = StandardScaler()

    def qr_solver(self, x, y):
        q, r = np.linalg.qr(x)
        p = np.dot(q.T, y)
        return np.dot(np.linalg.inv(r), p)

    def fit(self, x, y):
        x_transformed = self.scaler.fit_transform(x)
        x_lambda = np.vstack(
            (x_transformed, np.diag([self.l**0.5]*x.shape[1])))
        x_lambda = np.hstack(
            (np.vstack((np.ones((x.shape[0], 1)), np.zeros((x.
                shape[1], 1)))), x_lambda))
        y_lambda = np.hstack((y, np.zeros((x.shape[1],))))
        self.coef = self.qr_solver(x_lambda, y_lambda)

    def predict(self, x):
        new_x_transformed = self.scaler.transform(x)
        new_x_transformed = np.hstack(
            (np.ones((x.shape[0],1)), new_x_transformed)
        )
        return np.dot(new_x_transformed, self.coef)
```

在 R 中，我们实现了自己的缩放器；但在 Python 实现中，我们使用了 **sklearn.preprocessing** 模块中的 **StandardScaler**，它非常方便。请注意我们在 R 中如何计算标准差¹⁴——我们使用的是总体标准差公式，而不是样本标准差公式。实际上，使用哪个公式来计算标准差并不重要。我选择使用总体标准差公式是为了生成与 **StandardScaler** 一致的结果，因为 **StandardScaler** 使用的是总体标准差公式。

选择最佳 λ 需要使用不同的 λ 值反复求解 OLS 问题，这意味着 QR 分解过程将被多次调用。在选择最佳 λ 方面，使用 SVD 分解可能更高效。但这不会在本书的当前版本中涵盖。

我们准备好在波士顿数据集上运行我们自己的岭回归了。

```
R
1 > source('linear_regression_ridge.R')
2 >
3 > library(MASS) # load Boston data from this package
4 >
5 > # let's try lambda = 0.5
6 > ridge = LR_Ridge$new(0.5)
7 > ridge$fit(data.matrix(Boston[,-ncol(Boston)]),Boston$medv)
8 > print(ridge$coef)
9                  crim          zn       indus         chas
10 22.53280632 -0.92396151  1.07393055  0.12895159  0.68346136
11                    nox
12 -2.04275750
13                     rm          age         dis         rad          tax
14  2.67854971  0.01627328 -3.09063352  2.62636926 -2.04312573
15                  ptratio
16 -2.05646414
17        black        lstat
18  0.84905910 -3.73711409
19 > # let's make prediction on the same data
20 > pred=ridge$predict(data.matrix(Boston[,-ncol(Boston)]))
21 > print(pred[1:5])
22 [1] 30.01652 25.02429 30.56839 28.61521 27.95385
```

```
Python
1 >>> from sklearn.datasets import load_boston
2 >>> from linear_regression_ridge import LR_Ridge
3 >>>
4 >>> boston = load_boston()
5 >>> X, y = boston.data, boston.target
6 >>> # first, let's run our own linear regression
7 ...
8 >>> ridge = LR_Ridge(0.5)
9 >>> ridge.fit(X, y)
10 >>> print(ridge.coef)
11 [ 2.25328063e+01 -9.23961511e-01  1.07393055e+00  1.28951591e-01
12   6.83461360e-01 -2.04275750e+00  2.67854971e+00  1.62732755e-02
13  -3.09063352e+00  2.62636926e+00 -2.04312573e+00 -2.05646414e+00
```

## 第五章
实践中的优化

本章我们讨论数学优化。数学优化是从一组可用的备选方案中选择最佳元素。为什么我们要在这本关于数据科学的书中讨论优化？数据科学用于帮助做出更好的决策，优化也是如此。运筹学以优化为核心，是一门研究如何应用高级分析方法来做出更好决策的学科¹。我总觉得数据科学和运筹学紧密交织。各种（监督）机器学习模型的训练旨在最小化损失函数，这本质上是一个优化问题。在优化中，损失函数通常被称为目标函数。

数学优化是一个非常广泛的领域，我们在本书中忽略其理论，只涉及一些最简单的应用。实际上，在第四章中我们已经看到了它在线性回归中的一个重要应用。

### 5.1 凸性

凸性的重要性怎么强调都不为过。一个凸优化问题[3]具有以下形式

$$\max_{\boldsymbol{x}} f_0(\boldsymbol{x})$$
$$\text{subject to} \quad f_i(\boldsymbol{x}) \leq \boldsymbol{b}_i; i = 1, \dots, m,$$

其中向量 $\boldsymbol{x} \in \mathbf{R}^n$ 代表决策变量；$f_i; i = 1, \dots, m$ 是凸函数（$\mathbf{R}^n \rightarrow \mathbf{R}$）。一个函数 $f_i$ 是凸的，如果对于所有 $\boldsymbol{x}, \boldsymbol{y} \in \mathbf{R}^n$ 和所有满足 $0 \leq \alpha \leq 1$ 的 $\alpha \in \mathbf{R}$，都有

$$f_i(\alpha \boldsymbol{x} + (1 - \alpha)\boldsymbol{y}) \leq \alpha f_i(\boldsymbol{x}) + (1 - \alpha)f_i(\boldsymbol{y}),$$

成立。(5.1) 式意味着凸优化问题要求目标函数和可行解集都是凸的。我们为什么关心凸性？因为凸优化问题有一个非常好的性质——一个局部最小值（在邻近候选解集中最小）同时也是全局最小值（在所有可行解中最小）。因此，如果我们能找到一个局部最小值，对于凸优化问题我们就得到了全局最小值。

我们将在后续章节介绍的许多方法/工具，即使你给它们输入非凸的目标函数也不会报错；但这些数值优化方法返回的解不一定是全局最优解。例如，算法可能会陷入局部最优。

### 5.2 梯度下降

机器学习中最常用的优化算法是什么？答案很可能是梯度下降（及其变体）。梯度下降也是一种迭代方法，在第 $i$ 步中，$\boldsymbol{x}$ 的更新遵循

$$\boldsymbol{x}^{(k+1)} = \boldsymbol{x}^{(k)} - \gamma \nabla f(\boldsymbol{x}^{(k)}), \quad (5.3)$$

其中 $f$ 是目标函数，$\gamma$ 被称为步长或学习率。从一个初始值 $\boldsymbol{x}_0$ 开始，并遵循 (5.3) 式；我们将得到一个单调序列 $f(\boldsymbol{x}^{(0)})$, $f(\boldsymbol{x}^{(1)})$, ..., $f(\boldsymbol{x}^{(n)})$，其意义在于 $f(\boldsymbol{x}^{(k)}) >= f(\boldsymbol{x}^{(k+1)})$。当问题是凸的时，$f(\boldsymbol{x}^{(i)})$ 会收敛到全局最小值（见图 5.2）。

许多机器学习模型可以通过梯度下降算法求解，例如第四章介绍的线性回归（带或不带惩罚项）。让我们看看如何在第四章介绍的线性回归中使用原始（标准）梯度下降方法。

根据 (4.11) 式推导出的梯度，参数的更新变为：

$\hat{\beta}^{(k+1)} = \hat{\beta}^{(k)} + 2\gamma X'(y - X\hat{\beta}^{(k)})$。 (5.4)

```R
chapter5/linear_regression_gradient_descent.R
1 library(R6)
2 LR_GD = R6Class(
3   "LR_GD",
4   public = list(
5     coef = NULL,
6     learning_rate = NULL,
7     x = NULL,
8     y = NULL,
9     seed = NULL,
10    initialize = function(x, y, learning_rate = 0.001, seed = 42) {
11      # we add 1s to x
12      self$x = cbind(1, x)
13      self$y = y
14      self$seed = seed
15      set.seed(self$seed)
16      # we use a fixed learning rate here, but it can also be adaptive
17      self$learning_rate = learning_rate
18      # let's initialize the coef
19      self$coef = runif(ncol(self$x))
20    },
21    fit = function(max_iteration = 1000) {
22      for (i in 1:max_iteration) {
23        self$update()
24      }
25    },
26    gradient = function() {
27      y_hat = self$predict(self$x)
28      # we normalize the gradient by the sample size
29      - 2 * (t(self$x) %*% (self$y - y_hat)) / nrow(self$x)
30    },
31    update = function() {
32      self$coef = self$coef - self$learning_rate * self$gradient()
33    },
34    predict = function(new_x) {
35        new_x %*% self$coef
36    }
37  )
38)
```

相应地，我们有如下的 Python 实现。

```Python
chapter5/linear_regression_gradient_descent.py
1 class LR_GD:
2     """
3     linear regression with vanilla gradient descent
4     """
5
6     def __init__(self, x, y, learning_rate=0.005, seed=42):
7         # we put 1s in the first column of x
8         self.x = np.hstack((np.ones((x.shape[0], 1)), x))
9         self.y = y[:, None]
10        self.seed = seed
11        np.random.seed(self.seed)
12        self.coef = np.random.uniform(size=(self.x.shape[1], 1))
13        self.learning_rate = learning_rate
14
15    def predict(self, new_x):
16        # let's use @ for matrix multiplication
17        return new_x @ self.coef
18
19    def gradient(self):
20        y_hat = self.predict(self.x)
21        return -2.0*self.x.T @ (self.y-y_hat)/self.x.shape[0]
22
23    def update(self):
24        self.coef -= self.learning_rate*self.gradient()
25
26    def fit(self, max_iteration=1000):
27        for _ in range(max_iteration):
28            self.update()
```

让我们使用模拟数据集来测试我们的算法。

```R
R
1 > source('gradient_descent.R')
```

```Python
Python
1 >>> from gradient_descent import LR_GD
```

```R
2 > n = 1000
3 > set.seed(42)
4 > x = cbind(rnorm(n),
    runif(n))
5 > b = 6 # intercept
6 > coef = c(2, 3)
7 > err = runif(n, 0, 0.2)
8 > y = x %*% coef + b + err
9 > lr_gd = LR_GD
    $new(x = x, y = y,
    learning_rate = 0.05)
10 > lr_gd$fit(1000)
11 > lr_gd$coef
12         [,1]
13 [1,] 6.106233
14 [2,] 2.001042
15 [3,] 2.992593
```

```Python
2 >>> import numpy as np
3 >>> n = 1000
4 >>> np.random.seed(42)
5 >>> x = np.column_stack((np.
    random.normal(size=n), np
    .random.uniform(size=n)))
6 >>> b = 6 # intercept
7 >>> coef = np.array([2, 3])
8 >>> err = np.random.uniform(
    size=n, low=0, high=0.2)
9 >>> y = x @ coef + b + err
10 >>> lr_gd = LR_GD(x=x, y=y,
    learning_rate=0.05)
11 >>> lr_gd.fit(1000)
12 >>> print(lr_gd.coef)
13 [[6.09887817]
14  [2.00028507]
15  [2.99996673]]
```

结果表明，我们实现的梯度下降更新在用于线性回归的模拟数据集上效果良好。

然而，当损失函数不可微时，原始的梯度下降算法 (4.11) 就不能使用了。在第五章中，我们将 $\beta$ 的 $L^2$ 范数（也称为欧几里得范数$^2$）添加到损失函数中，得到了岭回归。如果在 (4.14) 式中将 $L^2$ 范数改为 $L^1$ 范数会怎样？

$$\min_{\hat{\beta}} \quad e'e + \lambda \sum_{i=1}^{p} |\beta_i|, \qquad (5.5)$$

其中 $\lambda > 0$。

求解 (5.5) 式指定的优化问题，我们将得到线性回归的 Lasso 解。Lasso 不是一种特定类型的机器学习模型。实际上，Lasso 是指最小绝对收缩和选择算子。它是一种同时执行变量选择和正则化的方法。变量选择是什么意思？当我们构建一个机器学习模型时，我们可能会收集尽可能多的数据点（也称为特征或自变量）。然而，如果只有这些数据点的一个子集与任务相关，我们可能需要出于某些原因明确选择这个子集。首先，这可能降低收集/处理这些无关变量的成本（时间或金钱）。其次，将无关变量添加到某些机器学习模型中可能会影响模型性能。但为什么呢？让我们以线性回归为例。在线性回归模型中包含一个无关变量通常被称为模型误设。（当然，遗漏一个相关变量也会导致模型误设。）理论上，估计量

$^2$https://en.wikipedia.org/wiki/Norm_(mathematics)

当包含一个无关变量时，系数仍然是无偏的（如果 $E(\hat{\theta}) = \theta$，则 $\hat{\theta}$ 是 $\theta$ 的无偏估计量）。但在实践中，当无关变量与这些相关变量或响应变量 $\boldsymbol{y}$ 存在非零样本相关系数时，系数的估计值可能会发生变化。此外，系数的估计量是低效的$^3$。因此，最好为线性回归选择相关变量。

Lasso 解在机器学习中非常重要，因为它具有稀疏性，从而实现了自动变量选择。至于 Lasso 解为何是稀疏的，可以从文献 [9] 中找到理论解释。让我们专注于如何求解它。显然，梯度下降算法不能直接用于求解 (5.5)，尽管它仍然是一个凸优化问题，因为正则化损失函数由于 $||$ 的存在而不可微。

近端梯度法是可用于求解 (5.5) 的算法之一，称为近端梯度下降 [14]。让我们跳过近端方法的理论和繁琐的线性代数，直接进入解法。通过近端梯度下降，每次迭代的更新如下所示

$$\begin{aligned} \boldsymbol{\beta}^{(k+1)} &= S_{\lambda \gamma}(\boldsymbol{\beta}^{(i)} - 2\gamma \nabla(e'e)) \\ &= S_{\lambda \gamma}(\boldsymbol{\beta}^{(i)} + 2\gamma \boldsymbol{X}'(\boldsymbol{y} - \boldsymbol{X}\boldsymbol{\beta}^{(i)})), \end{aligned}$$ (5.6)

其中 $S_{\theta}(\cdot)$ 称为软阈值算子，定义为

$$[S_{\theta}(z)]_i = \begin{cases} z_i - \theta & z_i > \theta; \\ 0 & |z_i| \le \theta; \\ z_i + \theta & z_i < -\theta. \end{cases}$$ (5.7)

现在我们可以通过 (5.7) 来实现线性回归的 Lasso 解。与岭回归类似，我们不想对截距施加惩罚，截距的一个自然估计是响应变量的均值，即 $\bar{y}$。每次更新中的学习率 $\gamma$ 可以是固定的或自适应的（随迭代次数变化）。在下面的实现中，我们使用 $\boldsymbol{X}'\boldsymbol{X}$ 的最大特征值作为固定的学习率。

```R
library(R6)

# soft-thresholding operator
sto = function(z, theta){
  sign(z)*pmax(abs(z)-rep(theta,length(z)), 0.0)
}

Lasso = R6Class(
  "LassoLinearRegression",
  public = list(
    intercept = 0,
    beta = NULL,
    lambda = NULL,
    mu = NULL,
    sd = NULL,
    initialize = function(lambda) {
      self$lambda = lambda
    },
    scale = function(x) {
      self$mu = apply(x, 2, mean)
      self$sd = apply(x, 2, function(e) {
        sqrt((length(e)-1) / length(e))*sd(e)
      })
    },
    transform = function(x) t((t(x) - self$mu) / self$sd),
    fit = function(x, y, max_iter=100) {
      if (!is.matrix(x)) x = data.matrix(x)
      self$scale(x)
      x_transformed = self$transform(x)
      self$intercept = mean(y)
      y_centered = y - self$intercept
      gamma = 1/(eigen(t(x_transformed) %*% x_transformed, only.
        values=TRUE)$values[1])
      beta = rep(0, ncol(x))
      for (i in 1:max_iter){
        nabla = - t(x_transformed) %*% (y_centered -
          x_transformed %*% beta)
        z = beta - 2*gamma*nabla
        print(z)
        beta = sto(z, self$lambda*gamma)
      }
      self$beta = beta
    },
    predict = function(new_x) {
      if (!is.matrix(new_x)) new_x = data.matrix(new_x)
      self$transform(new_x) %*% self$beta + self$intercept
    }
  )
)
```

$^3$https://en.wikipedia.org/wiki/Efficient_estimator

```Python
# chapter5/lasso.py
import numpy as np
from sklearn.preprocessing import StandardScaler

def sto(z, theta):
    return np.sign(z)*np.maximum(np.abs(z)-np.full(len(z),theta)
        , 0.0)

class Lasso:
    def __init__(self, l):
        self.l = l # l is lambda
        self.intercept = 0.0
        self.beta = None
        self.scaler = StandardScaler()

    def fit(self, x, y, max_iter=100):
        self.intercept = np.mean(y)
        y_centered = y-self.intercept
        x_transformed = self.scaler.fit_transform(x)
        gamma = 1.0/np.linalg.eig(x_transformed.T.dot(
            x_transformed))[0].max()
        beta = np.zeros(x_transformed.shape[1])
        for _ in range(max_iter):
            nabla = - np.dot(x_transformed.T, y_centered-np.dot(
                x_transformed, beta))
            z = beta - 2*gamma*nabla
            beta = sto(z, self.l*gamma)
            print(z)
        self.beta = beta

    def predict(self, new_x):
        new_x_transformed = self.scaler.transform(new_x)
        return np.dot(new_x_transformed, self.beta) + self.
            intercept
```

现在，让我们看看我们自己的线性回归 Lasso 解在波士顿房价数据集上的应用。

```R
> source('lasso.R')
> library(MASS)
> lr = Lasso$new(200)
> lr$fit(data.matrix(Boston[,-ncol(Boston)]), Boston$medv, 100)
> print(lr$beta)
      [,1]
crim -0.34604592
zn 0.38537301
indus -0.03155016
chas 0.61871441
nox -1.08927715
rm 2.96073304
age 0.00000000
dis -1.74602943
rad 0.02111245
tax 0.00000000
ptratio -1.77697602
black 0.67323937
lstat -3.71677103
```

```Python
>>> from lasso import Lasso
>>> from sklearn.datasets import load_boston
>>> boston = load_boston()
>>> X, y = boston.data, boston.target
>>> lr = Lasso(200.0)
>>> lr.fit(X, y, max_iter=100)
>>> lr.beta
array([-0.34604592, 0.38537301, -0.03155016, 0.61871441,
-1.08927715,
2.96073304, -0., -1.74602943, 0.02111245, -0.,
-1.77697602, 0.67323937, -3.71677103])
```

在上面的例子中，我们任意设置了 λ = 200.0。结果显示 age 和 tax 的系数为零。在实践中，λ 的选择通常通过交叉验证来完成，本书后面会介绍。如果你使用过 R/Python 中现成的 Lasso 求解器，你可能会想知道为什么这个例子中使用的 λ 如此之大。一个主要原因是，在我们的实现中，损失函数的第一项，即 e'e 没有除以观测数量进行缩放。
在实践中，应用 Lasso 回归的一个挑战是参数 λ 的选择。我们将在第 6 章更详细地讨论这个问题。基本思想是选择最佳的 λ，以最小化在未见数据上的预测误差。

### 5.3 求根

优化与求根之间存在密切关系。为了找到 f(x) = 0 的根，我们可以尝试最小化 f²(x)。在特定条件下，为了最小化 f(x)，我们可以尝试求解 f'(x) = 0 的求根问题（例如，参见第 5 章的线性回归）。R 和 Python 中都有各种可用的求根方法。
让我们看看求根在金融中的一个应用。

#### 应用 - 内部收益率

内部收益率（IRR）是衡量投资潜在盈利能力的指标。实际上，它是一个折现率，使得所有未来现金流（流入为正，流出为负）的净现值（NPV）等于零。给定折现率 $r$，NPV 计算如下

$$\sum_{t=0}^{T} C_t / (1+r)^t, \quad (5.8)$$

其中 $C_t$ 表示现金流，$t$ 表示从时间 0 开始的持续时间。因此，我们可以通过找到 NPV 的根来求解 IRR。

让我们尝试在 R/Python 中求解 IRR。

```R
# chapter5/xirr.R
NPV = function(cashflow_dates, cashflow_amounts, discount_rate){
  stopifnot(length(cashflow_dates)==length(cashflow_amounts))
  days_in_year = 365 # we assume there are 365 days in each year
  times= as.numeric(difftime(cashflow_dates, cashflow_dates[1],
      units="days"))/days_in_year
  sum(cashflow_amounts/(1.0+discount_rate)^times)
}
# we name this function as 'xirr' to follow the convention of MS Excel
xirr = function(cashflow_dates, cashflow_amounts){
  # we use uniroot function in R for root-finding
  uniroot(f=function(x) NPV(cashflow_dates,cashflow_amounts,x),
      interval= c(-1,100))$root
}
```

```Python
# chapter5/xirr.py
from datetime import datetime
from scipy.optimize import root
def NPV(cashflow_dates, cashflow_amounts, discount_rate):
  assert len(cashflow_dates)==len(cashflow_amounts), "
      inconsistent lengths of cashflows dates and amounts"
  days_in_year=365.0
```

## 5.4 R/PYTHON 中的通用最小化工具

从头开始实现我们自己的算法可能很有趣，并且可能帮助我们更好地理解算法的工作原理，但它们可能并不总是高效和稳定的。对于许多算法，已有现成的软件包可供使用。对于通用最小化问题，我们可以将 R 中的 `optim` 函数和 Python 中的 `scipy.optimize.minimize` 函数作为黑盒使用。各种优化算法已被实现为这两个函数的核心。其中一些优化算法（例如，拟牛顿法⁴）需要梯度，而另一些则无需导数（例如，Nelder-Mead 法⁵）。首先，让我们看一个简单的例子。

⁴ https://en.wikipedia.org/wiki/Quasi-Newton_method
⁵ https://en.wikipedia.org/wiki/Nelder-Mead_method

请注意，R 函数 `uniroot` 仅适用于一维函数，而 `scipy.optimize.root` 函数也适用于多维函数。**scipy.optimize.root** 需要解的初始猜测值，但 **uniroot** 不需要。要在 R 中找到多维函数的根，也可以使用下一节介绍的 `optim` 函数。此外，**rootSolve** 软件包可能也很有用。这两个函数还有其他有用的功能；例如，我们可以控制终止的容差。

```python
def npv(cashflow_dates, cashflow_amounts, discount_rate):
    times = [(e - cashflow_dates[0]).days / days_in_year for e in cashflow_dates]
    return sum(cashflow_amounts[i] / (1.0 + discount_rate)**e for i, e in enumerate(times))

def xirr(cashflow_dates, cashflow_amounts):
    # we use the scipy.optimize.root function to find the root
    return root(fun=lambda x: npv(cashflow_dates, cashflow_amounts, x), x0=[0.0]).x
```

```r
R
> source('xirr.R')
> cashflow_dates = c(
    as.Date('2010-01-01'),
    as.Date('2010-06-01'),
    as.Date('2012-01-01'))
> cashflow_amounts =
    c(-1000, 200, 1000)
> xirr(cashflow_dates,
    cashflow_amounts)
[1] 0.1120706
```

```python
Python
>>> from xirr import xirr
>>> from datetime import datetime
>>> cashflow_dates=[datetime(2010,1,1), datetime(2010,6,1), datetime(2012,1,1)]
>>> cashflow_amounts=[-1000, 200, 1000]
>>> xirr(cashflow_dates, cashflow_amounts)
array([0.1120734])
```

## 应用 - 正态分布的最大似然估计

最大似然估计（MLE）⁶ 是统计学中一个非常重要的主题。我将简要介绍什么是 MLE。要理解 MLE，首先我们需要理解似然函数。简单来说，似然函数 $L(\theta|x)$ 是关于未知参数 $\theta$ 的函数，用于描述获得观测数据 $x$（$x$ 是随机变量 $X$ 的一个实现）的概率或可能性。例如，当随机变量 $X$ 服从概率密度函数（pdf）为 $f_\theta$ 的连续概率分布时，$L(\theta|x) = f_\theta(x)$。通常我们观察到的是由多个独立观测组成的随机样本，而不是单个观测。在这种情况下，似然函数为

$$L(\theta|x) = \prod_{i=1}^{n} f_\theta(x_i). \tag{5.9}$$

给定观测数据和数据生成所基于的模型，我们可以通过最小化相应的似然函数来估计模型参数。MLE 有一些很好的性质，例如其一致性和有效性。为了更好地理解 MLE 及其性质，我推荐阅读 [4]。

在实践中，通常最小化似然函数的对数，即对数似然函数。当 $X \sim \mathcal{N}(\mu, \sigma^2)$ 时，$X$ 的概率密度函数如下所示

$$f(x|(\mu, \sigma^2)) = \frac{1}{\sigma\sqrt{2\pi}} e^{-(x-\mu)^2/2\sigma^2}. \tag{5.10}$$

取对数后，对数似然函数等于

$$\mathcal{L}(\theta|x) = -\frac{n}{2}\log(2\pi) - n\log\sigma - \frac{1}{2\sigma^2}\sum_{i=1}^{n}(x_i - \mu)^2. \tag{5.11}$$

由于 (5.11) 中的第一项是常数，我们可以简单地将对数似然函数设为

$$\mathcal{L}(\theta|x) = -n\log\sigma - \frac{1}{2\sigma^2}\sum_{i=1}^{n}(x_i - \mu)^2. \tag{5.12}$$

值得注意的是 (5.12) 是凸函数。让我们在 R/Python 中实现正态分布的 MLE。

```r
# chapter5/normal_mle.R
log_lik = function(theta, x){
  mu = theta[1]
  sigma = theta[2]
  # we return the negative log-likelihood since optim is for minimization
  -(-length(x)*log(sigma) - 0.5/sigma^2*sum((x-mu)^2))
}

normal_mle = function(x){
  # par=c(0,1) as the initial values
  # lower=c(-Inf, 1e-6) for the lower bounds
  optim(par=c(0, 1), fn=log_lik, x=x, lower=c(-Inf, 1e-6),
        method="L-BFGS-B")$par
}
```

```python
# chapter5/normal_mle.py
from scipy.optimize import minimize
from numpy.random import normal
from math import log

def log_lik(theta, x):
    mu = theta[0]
    sigma = theta[1]
    # return the negative log-likelihood for minimization
    return -(-len(x)*log(sigma) - 0.5/sigma**2*sum((e-mu)**2 for e in x))

def normal_mle(x):
    return minimize(fun=lambda e:log_lik(e,x),x0=[0,1],method='L-BFGS-B',bounds=((None,None),(1e-6,None))).x
```

对于均值参数 $\mu$ 没有设置边界，而我们需要为标准差 $\sigma$ 设置下界。在这个例子中，我们选择了 'L-BFGS-B' 作为优化算法，它需要目标函数的梯度。当未提供梯度函数时，梯度会通过数值方法进行估计。通常，提供梯度函数可能会加快工作速度。'L-BFGS-B' 是一种拟牛顿法。牛顿法需要 Hessian 矩阵进行优化，但 Hessian 矩阵的计算可能代价高昂，甚至在某些情况下不可用。拟牛顿法通过近似目标函数的 Hessian 矩阵来代替计算。现在让我们使用这些函数来估计正态分布的参数。

```r
> source('normal_mle.R')
```

```python
>>> from normal_mle import normal_mle
>>> from numpy.random import seed, normal
>>> seed(42)
>>> n=100
>>> x=normal(1.5, 0.8, n)
>>> normal_mle(x)
array([1.41692178, 0.72289325])
```

```r
> n=100 # generate a random sample with size = 100
> set.seed(42)
> x=rnorm(n, mean=1.5, sd=0.8)
> normal_mle(x)
[1] 1.5260111 0.8289101
```

让我们看看通用最小化的另一个应用——逻辑回归。

## 应用 - 逻辑回归

我们在第 4 章已经了解了线性回归的工作原理。逻辑回归的工作方式与线性回归类似。主要区别在于逻辑回归用于分类问题。分类是指确定一个新观测属于一组类别中的哪一个。在分类问题中，如果每个观测属于两个互斥类别中的一个，则这是一个二元分类问题。二元分类有许多现实世界的应用，例如垃圾邮件过滤、贷款违约预测和情感分析。

在逻辑回归中，一个观测的预测输出是该观测属于特定类别的概率。令 $X$ 表示一个 $n \times (p + 1)$ 矩阵（$n > p$），其中包含自变量（预测变量），第一列为常数向量 1，$y$ 表示响应变量（目标）的列向量。请注意 $y$ 是一个二元向量，即 $y_i \in \{0, 1\}$。形式上，逻辑回归指定为

$$Pr(y_i = 1|x_i, \beta) = \frac{1}{1 + e^{-x_i'\beta}}, \quad (5.13)$$

其中 $x_i = [1, X_{1i}, X_{2i}, ..., X_{pi}]$，$\beta$ 表示逻辑模型的参数。(5.13) 是什么意思？它意味着给定 $x_i$ 和 $\beta$ 的响应变量 $y_i$ 服从伯努利分布。更具体地说，$y_i \sim Bern(1/(1 + \exp(-x_i\beta)))$。基于观测相互独立的假设，对数似然函数为

$$\mathcal{L}(\beta|\mathbf{X}, \mathbf{y}) = \log \prod_{i=1}^n \left( Pr(y_i = 1|x_i, \beta)^{y_i} Pr(y_i = 0|x_i, \beta)^{1-y_i} \right)$$
$$= \sum_{i=1}^n \left( y_i \log Pr(y_i = 1|x_i, \beta) + (1 - y_i) \log Pr(y_i = 0|x_i, \beta) \right) \quad (5.14)$$
$$= \sum_{i=1}^n \left( y_i x_i' \beta - \log(1 + e^{x_i'\beta}) \right).$$

给定对数似然函数，我们可以通过最小化 (5.14)（它也是凸函数）来获得逻辑回归的最大似然估计。最小化可以通过类似于线性回归的迭代加权最小二乘法（IRLS）[9] 来完成。然而，在本节中，我们将不使用 IRLS 方法，相反，让我们分别在R和Python中使用`optim`函数和`scipy.optimize.minimize`函数。

```r
chapter5/logistic_regression.R

library(R6)

LogisticRegression = R6Class(
  "LogisticRegression",
  public = list(
    coef = NULL,
    initialize = function() {
    },
    sigmoid = function(x) {
      1.0/(1.0 + exp(-x))
    },
    log_lik = function(beta, x, y) {
      linear = x %*% beta
      ll = sum(linear * y) - sum(log(1 + exp(linear)))
      return(-ll) # 返回负对数似然
    },
    fit = function(x, y) {
      if (!is.matrix(x)) x = data.matrix(x)
      self$coef = optim(par=rep(0, 1+ncol(x)), fn=self$log_lik,
        x=cbind(1, x), y=y, method="L-BFGS-B")$par
    },
    predict = function(new_x) {
      if (!is.matrix(new_x)) new_x = data.matrix(new_x)
      linear = cbind(1, new_x) %*% self$coef
      self$sigmoid(linear)
    }
  )
)
```

```python
chapter5/logistic_regression.py

import numpy as np
from scipy.optimize import minimize

class LogisticRegression:
    def __init__(self):
        self.coef = None

    # 我们使用'_'作为方法名的前缀来表示
    # 该方法是私有的
    def _sigmoid(self, x):
        return 1.0/(1 + np.exp(-x))

    def _log_lik(self, beta, x, y):
        linear = np.dot(x, beta)
        ll = np.sum(linear.dot(y)) - np.sum(np.log(1.0+np.exp(
            linear)))
        return -ll

    def fit(self, x, y):
        self.coef = minimize(fun=self._log_lik, args=(np.insert(
            x, 0, 1.0, axis=1),y), method='L-BFGS-B', x0=np.
            zeros(1+x.shape[1])).x

    def predict(self, new_x):
        linear = np.insert(new_x, 0, 1.0, axis=1) # 在new_x中添加1
        return self._sigmoid(linear)
```

现在让我们看看如何使用我们自己的逻辑回归。在这个例子中，我们使用纸币数据集⁷。在纸币数据集中，有四个不同的预测变量是从纸币图像中提取的，用于预测纸币是真币还是伪币。

```r
R
> library(Metrics)
> banknote_data = read.csv('data_banknote_authentication.txt',
    header = FALSE)
> colnames(banknote_data) = c('variance', 'skewness', 'curtosis'
    , 'entropy', 'class')
>
> lr=LogisticRegression$new()
> lr$fit(banknote_data[,1:4], banknote_data$class)
> print(lr$coef)
[1]  7.3216635 -7.8590497 -4.1907866 -5.2872185 -0.6052346
> print(lr$predict(banknote_data[,1:4])[1:5]) # 查看前5个预测结果
[1] 4.071505e-19 6.741755e-22 2.187781e-10 1.604733e-16
[5] 4.579230e-01
```

```python
Python
>>> from sklearn.metrics import log_loss
>>> from logistic_regression import LogisticRegression
>>> banknote_data=pd.read_csv('data_banknote_authentication.txt',header=None)
>>> from logistic_regression import LogisticRegression
>>> lr=LogisticRegression()
>>> lr.fit(banknote_data.iloc[:,0:4].values,banknote_data.iloc[:,4])
>>> print(lr.coef)
[ 7.32157876 -7.8591774 -4.19090781 -5.28734934 -0.60536929]
>>> lr.predict(banknote_data.iloc[:,0:4].values)[:5] # 预测y=1的概率
array([4.06674238e-19, 6.73409431e-22, 2.18663270e-10,
       1.60365564e-16,
       4.57910123e-01])
```

上述逻辑回归的实现效果良好。但它只是一个教学用的玩具，用于说明什么是逻辑回归以及如何用通用优化工具来求解。在实践中，有快速且稳定的现成软件工具可供选择。同样值得注意的是，大多数迭代优化算法允许指定最大迭代次数和容差。有时调整这些参数会很有帮助。

在实践中，惩罚（$L^1, L^2$）版本的逻辑回归比我们上面介绍的普通逻辑回归更常用。

## 5.5 线性规划

在线性规划（LP）$^8$中，目标函数和约束条件都是线性的。LP可以表示如下，

$$\max_{x} c'x$$
$$\text{subject to } Ax \leq b,$$

其中向量$x$代表决策变量；$A$是一个矩阵，$b$和$c$是向量。在实践中，我们可以做最小化而不是最大化。同样，LP问题中存在等式约束也是完全有效的。所有LP问题都可以转换为(5.15)的形式。例如，等式约束$Cx = d$可以转换为不等式约束$Cx \leq d$和$-Cx \leq -d$。

每个LP问题都属于以下三类之一：

1.  不可行 - 不存在满足所有约束的解；
2.  无界 - 对于每一个可行解，都存在另一个可行解可以改进目标函数；
3.  有最优解 - 目标函数存在唯一的最大值（或最小值）。

当LP问题有最优解时，可能存在不同的决策变量集合导致相同的目标函数最优值。LP问题也是凸问题[3]。求解LP问题的算法已经得到了充分研究。基本且流行的算法是Dantzig的单纯形法，它发明于1947年[7]。更近期的内点法在最坏情况复杂度上优于单纯形法。在R/Python中，我们可以找到实现了这两种算法的包。

LP已广泛应用于商业、经济和一些工程问题。首先，让我们看看LP在回归分析中的一个简单应用。

### 应用 - 投资组合构建

假设表5.1中列出了四种不同的投资机会A、B、C和D。在到期年份和到期日之间没有中间支付。到期时收到的款项可以再投资。我们还假设无风险利率为0。目标是使用这些投资机会，用第1年的$10,000构建一个投资组合，使得第5年的净资产价值最大化。

设$x_1$、$x_2$、$x_3$和$x_4$表示投资于每种投资机会的金额；设$x_0$表示第1年未投资的现金。该问题可以表述为

$$\max_{x} \quad x_0 + x_1(1 + 0.08) - x_2 - x_3 + x_2(1 + 0.12)^3 + x_3(1 + 0.16)^2 + x_4(1 + 0.14)^3$$
$$\text{subject to} \quad x_0 + x_1 + x_4 = 10000;$$
$$\quad x_0 + x_1(1 + 0.08) \geq x_2 + x_3;$$
$$\quad x_i \geq 0; i = 0, ..., 4.$$

在Python中，有不少工具可以用来求解LP，例如ortools<sup>9</sup>、scipy.optimize.linprog<sup>10</sup>和CVXPY<sup>11</sup>。我们将展示在Python中使用ortools和在R中使用lpSolve<sup>12</sup>的解决方案。

```r
R chapter5/portfolio_construction.R

library(lpSolve)

total = 10000.0
rate_of_return = c(0, 0.08, 0.12, 0.16, 0.14)
# 定义目标函数
f.obj = c(1, 1+rate_of_return[2], -1+(1+rate_of_return[3])^3,
    -1+(1+rate_of_return[4])^2, (1+rate_of_return[5])^3)
# 定义约束条件
f.con = t(array(c(1, 1, 0, 0, 1, 1, 1+rate_of_return[2], -1, -1,
    0), c(5, 2)))
# 定义约束条件中的方向
f.dir = c("=", ">=")
# 定义约束条件的右端项
f.rhs = c(total, 0)

solution = lp("max", f.obj, f.con, f.dir, f.rhs)
cat('x:', solution$solution, '\n')
cat('obj:', solution$objval, '\n')
```

```python
Python chapter5/portfolio_construction.py

from ortools.linear_solver import pywraplp

total = 10000.0
rate_of_return = [0.0, 0.08, 0.12, 0.16, 0.14]
solver=pywraplp.Solver('PortfolioConstruction',pywraplp.Solver.
    GLOP_LINEAR_PROGRAMMING)

# 创建变量
x=[None]*5
for i in range(5):
    x[i]=solver.NumVar(0.0, solver.infinity(), 'x'+str(i))

# 创建约束条件
constraints = [None]*2
# 设置等式约束
```

<sup>9</sup>https://developers.google.com/optimization/
<sup>10</sup>https://scipy.org/
<sup>11</sup>https://www.cvxpy.org/
<sup>12</sup>https://cran.r-project.org/web/packages/lpSolve/lpSolve.pdf

**表5.1：可用的投资机会**

| 投资 | 起始年份 | 到期年份 | 回报率（年化） |
| :--- | :--- | :--- | :--- |
| A | 第1年 | 第2年 | 0.08 |
| B | 第2年 | 第5年 | 0.12 |
| C | 第3年 | 第5年 | 0.16 |
| D | 第1年 | 第4年 | 0.14 |

## 5.6 其他方法

### 5.6.1 随机性

梯度下降的更新流程很直接。但如果数据集太大，无法全部装入内存该怎么办？这是一个很实际的问题，尤其是在大数据时代。有一个既简单又巧妙的解决方案——我们可以从所有观测值中随机抽取一个样本，并且在每次迭代中只在这个随机样本上评估损失函数。实际上，这种梯度下降算法的变体被称为随机梯度下降。

### 5.6.2 坐标下降

你可能会想，既然我们可以从所有观测值中随机抽取一个子集，那我们是否也可以只选取变量 $\boldsymbol{x}$ 的一个子集呢？答案是肯定的，而且有时这非常有用。例如，在坐标下降法中，每次迭代我们只更新一个坐标 $\boldsymbol{x}^j$，而不是整个 $\boldsymbol{x}$。坐标下降法已被广泛应用于广义线性模型的 Lasso 求解 [8]。

### 5.6.3 牛顿法

牛顿法看起来与梯度下降相似，但它需要目标函数的海森矩阵（见 (5.17)）。理论上，牛顿法的收敛速度比梯度下降算法更快。但并非所有可微的目标函数都存在二阶导数；而且计算海森矩阵也可能非常耗时。

$$\boldsymbol{x}^{(k+1)} = \boldsymbol{x}^{(k)} - \gamma H(\boldsymbol{x}^{(k)})^{-1} \nabla f(\boldsymbol{x}^{(k)})$$

我们已经了解了用于 Lasso 的近端梯度下降法。实际上，二阶导数也可以被整合到近端梯度下降法中，从而形成近端牛顿法。

### 5.6.4 约束优化

一般来说，约束优化问题具有以下形式。

$$\begin{aligned} \max_{\boldsymbol{x}} \quad & f(\boldsymbol{x}) \\ \text{subject to} \quad & g_i(\boldsymbol{x}) \leq \boldsymbol{b}_i; i = 1, ..., m, \\ & h_i(\boldsymbol{x}) = \boldsymbol{c}_j; j = 1, ..., k, \end{aligned}$$

其中 $g_i$ 是不等式约束，$h_i$ 是等式约束，两者都可以是线性或非线性的。一个约束优化问题可能是凸的，也可能不是。尽管 R/Python 中存在一些用于约束优化的工具，但如果你只是简单地将问题丢给这些工具，它们可能会失败。最好还是理解约束优化问题的基本理论，例如拉格朗日乘子法和 Karush-Kuhn-Tucker (KKT) 条件 [3]。

### 5.6.5 二次规划

二次规划 (QP)$^{14}$ 在机器学习中也很常见。例如，普通线性回归、岭线性回归以及线性回归的 Lasso 求解中的优化问题都属于 QP 范畴。为了理解为什么线性回归的 Lasso 求解也是 QP，让我们将优化问题从无约束形式 (5.5) 转换为类似于岭回归的约束形式 (5.19)。

$$\min_{\beta} \quad e'e$$
$$\text{subject to} \quad \sum_{i=1}^{p} \lambda |\beta_i| \leq t. \tag{5.19}$$

(5.19) 中约束条件的 $\| \|$ 算子可以通过将约束扩展为 $2^p$ 个线性约束来消除。

$$\min_{\beta} \quad e'e$$
$$\text{subject to}$$
$$\lambda\beta_1 + \lambda\beta_2 + ... + \lambda\beta_n \leq t$$
$$-\lambda\beta_1 + \lambda\beta_2 + ... + \lambda\beta_n \leq t$$
$$...$$
$$-\lambda\beta_1 - \lambda\beta_2 - ... - \lambda\beta_n \leq t. \tag{5.20}$$

很明显，(5.20) 中指定的问题是一个 QP 问题。支持向量机 (SVM) 的优化也可以被表述为一个 QP 问题。
在 R 和 Python 中，有专门针对 QP 问题设计的求解器$^{15}$，可以像黑箱一样使用。

### 5.6.6 元启发式优化

有些优化算法是针对特定问题的。例如，单纯形法主要用于线性规划问题。相比之下，元启发式优化算法则不针对特定问题。实际上，元启发式算法是指导解搜索过程的策略。文献中有各种各样的元启发式算法，我最喜欢的一种是模拟退火 (SA) [16]。SA 算法既可用于连续优化问题，也可用于离散优化问题（或混合问题，如混合整数规划<sup>16</sup>）。R 中的 `optim` 函数实现了 SA 算法（设置 `method = 'SANN'`），用于连续变量的通用最小化问题。对于离散优化问题，通常需要定制实现。SA 的伪代码如下。

- 定义冷却进度表 $T_k$、能量函数 $E$ 和初始解 $s_0$
- 对于 $k = 1, ..., m$
    - 基于 $s_{k-1}$ 随机选择一个邻域解 $s_k$
    - 计算能量变化 $\delta = E(s_k) - E(s_{k-1})$
    - 计算接受概率 $P = e^{-\delta/T_k}$
    - 如果 $P < random(0, 1)$，则 $s_k = s_{k-1}$
- 返回 $s_m$。

让我们看看如何将 SA 应用于著名的旅行商问题。

## 应用 - 旅行商问题

给定一个城市列表，访问每个城市一次并返回起点的最短路线是什么？这个组合优化问题就是旅行商问题 (TSP)。当有 $K$ 个城市时，可行解的数量等于 $(K - 1)!/2$。对于大量的城市，枚举并评估所有解是非常困难的。SA 算法非常适合这个问题。

让我们考虑一个只有 10 个城市的问题。要应用 SA 算法，我们需要确定一个冷却进度表。为简单起见，我们选择 $T_k = T_0 \alpha^k$。至于能量函数，路线的长度是一个自然的选择。对于许多问题，应用 SA 的挑战在于如何从当前解生成新解。大多数时候有多种方法可以做到这一点，但有些方法可能效率不高。在这个 TSP 问题中，我们采用一个简单的策略，即从当前路线中随机选择两个不同的城市并交换它们。如果交换导致路线变短，我们就接受这次交换；如果新路线变长，我们仍然可以以一定的接受概率接受这次交换。

使用这种简单策略的 SA 实现在 R/Python 中如下所示。

```
R
library(R6)

TSP = R6Class(
```

<sup>16</sup>https://en.wikipedia.org/wiki/Integer_programming

![](img/ac70bdd6844b373e8a31c6faa680d5fc_166_0.png)

图 5.3：由蓝色点表示的10个城市的TSP问题

```r
4   "TSP",
5   public = list(
6     cities = NULL,
7     distance = NULL,
8     initialize = function(cities, seed = 42) {
9       set.seed(seed)
10      self$cities = cities
11      self$distance = as.matrix(dist(cities))
12    },
13    calculate_length = function(path) {
14      l = 0.0
15      for (i in 2:length(path)) l = l+self$distance[path[i-1],
16          path[i]]
17      l + self$distance[path[1],path[length(path)]]
18    },
19    accept = function(T_k, energy_old, energy_new) {
20      delta = energy_new - energy_old
21      p = exp(-delta/T_k)
22      p>=runif(1)
23    },
24    solve = function(T_0, alpha, max_iter) {
25      T_k = T_0
26      # create the initial solution s0
27      s = sample(nrow(self$distance), nrow(self$distance),
28          replace=FALSE)
29      length_old = self$calculate_length(s)
30      for (i in 1:max_iter){
31          T_k = T_k*alpha
32          # we randomly exchange 2 cities in the route
33          candidates = sample(nrow(self$distance), 2, replace=
34              FALSE)
35          temp = s[candidates[1]]
36          s[candidates[1]] = s[candidates[2]]
37          s[candidates[2]] = temp
38          length_new = self$calculate_length(s)
39          # check if we accept or reject the exchange
40          if (self$accept(T_k, length_old, length_new)){
41              # accept
42              length_old = length_new
43          }else{
44              # reject
45              s[candidates[2]] = s[candidates[1]]
46              s[candidates[1]] = temp
47          }
48          if (s[1]==1) return(list('s'=s,'length'=length_old))
49          start = which(s==1)
50          s_reordered = c(s[start:length(s)], s[1:start-1])
51          list('s'=s_reordered,'length'=length_old)
52      }
53  )
54  )
```

```python
# Python chapter5/TSP.py
1  import numpy as np
2  from scipy.spatial.distance import cdist
3  
4  class TSP:
5      def __init__(self, cities, seed=42):
6          np.random.seed(seed)
7          self.cities = cities
8          # let's calculate the pairwise distance
9          self.distance = cdist(cities, cities)
10 
11     def calculate_length(self, path):
12         l = 0.0
13         for i in range(1, len(path)):
14             l += self.distance[path[i-1], path[i]]
15         return l + self.distance[path[-1], path[0]]
16 
17     def accept(self, T_k, energy_old, energy_new):
18         delta = energy_new - energy_old
19         p = np.exp(-delta/T_k)
20         return p >= np.random.uniform(low=0.0, high=1.0, size=1)[0]
21 
22     def solve(self, T_0, alpha, max_iter):
23         T_k = T_0
24         # let's create an initial solution s0
25         s = np.random.permutation(len(self.cities))
26         length_old = self.calculate_length(s)
27         for i in range(max_iter):
28             T_k *= alpha
29             # we randomly choose 2 cities and exchange their
30             # positions in the route
31             pos_1, pos_2 = np.random.choice(len(s), 2, replace=False)
32             s[pos_1], s[pos_2] = s[pos_2], s[pos_1]
33             length_new = self.calculate_length(s)
34             # check if we want to accept the new solution or not
35             if self.accept(T_k, length_old, length_new):
36                 # we accept the solution and update the old
37                 # energy
38                 length_old = length_new
39             else:
40                 # we reject the solution and reverse the switch
41                 s[pos_1], s[pos_2] = s[pos_2], s[pos_1]
42         # let's reorder the result
43         if s[0] == 0:
44             return s, length_old
45         start = np.argwhere(s == 0)[0, 0]
46         return np.hstack((s[start:], s[:start])), length_old
```

让我们运行我们的TSP求解器来看看结果。

```r
R
1 > cities = read.csv('chapter5/cities.csv')
2 > cities = cities[,c('x','y')]
3 > tsp = TSP$new(cities)
4 > tsp$solve(2000,0.99,2000)
5 $s
6  [1]  1  3  2 10  5  6  9  4  7  8
7 $length
8 [1] 47.37255
```

```python
Python
1 >>> from TSP import TSP
2 >>> cities = pd.read_csv('chapter5/cities.csv')
3 >>> cities = list(zip(cities.x, cities.y))
4 >>> tsp = TSP(cities)
5 >>> tsp.solve(2000, 0.99, 2000)
6 (array([1, 2, 0, 7, 6, 3, 8, 5, 4, 9]),
7  47.372551972154646)
```

![](img/ac70bdd6844b373e8a31c6faa680d5fc_169_0.png)

图 5.4：我们的TSP求解器找到的路线

在上面的实现中，我们将初始温度设置为2000，冷却率α设置为0.99。经过2000次迭代后，我们从两种实现中得到了相同的路线。在实践中，元启发式算法陷入局部最优解是很常见的。

![](img/ac70bdd684b373e8a31c6faa680d5fc_170_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 机器学习 - 简明导论

机器学习是一个如此庞大的主题，我们在这本书中只会稍作介绍。存在不同的学习范式。基本上，监督学习指的是我们有输入数据和输出数据的学习任务，其目的是学习从输入数据到输出数据的函数映射。与监督学习相对的是无监督学习，其中只有输入数据可用。除了监督/无监督学习之外，还有其他学习范式，例如强化学习¹和迁移学习²。不同的学习范式之间没有严格的区分。例如，半监督学习³介于监督学习和无监督学习之间，而监督学习范式也可以在一些现代强化学习算法中找到。

### 6.1 监督学习

在本书中，我们已经讨论了不少监督学习模型，例如线性回归及其变体、逻辑回归。我们还将在本章中花一些精力介绍基于树的模型。还有许多其他有趣的监督学习模型我们没有在本书中涵盖，例如支持向量机⁴、线性判别分析⁵。几乎所有著名的监督学习模型的实现都可以在网上找到，我建议通过阅读源代码来学习。至于使用，R和Python中都有大量的现成选择。在算法方面，我最喜欢的监督学习模型包括线性模型、梯度提升树和（深度）神经网络模型。线性模型简单且具有很好的可解释性；而对于特定问题，梯度提升树模型或深度神经网络模型无法匹配其他模型的预测精度的情况是罕见的。

¹ https://en.wikipedia.org/wiki/Reinforcement_learning
² https://en.wikipedia.org/wiki/Transfer_learning
³ https://en.wikipedia.org/wiki/Semi-supervised_learning
⁴ https://en.wikipedia.org/wiki/Support-vector_machine
⁵ https://en.wikipedia.org/wiki/Linear_discriminant_analysis

#### 6.1.1 总体与随机样本

总体是特定问题中感兴趣的所有元素的完整集合。它通常由问题的研究者定义。总体可以是有限的，也可以是无限的。例如，如果我们定义实数集为我们的总体，那么它是无限的。但如果我们只对1到100之间的整数感兴趣，那么我们得到的是一个有限的总体。

随机样本是从总体中选出的一组元素。随机样本的大小可以大于总体，因为一个元素可以被多次选取。我们为什么关心随机样本？因为我们对随机样本所来自的总体感兴趣，而随机样本可以帮助对总体进行推断。

在监督学习中，总体中的每个元素都有一组属性，通常称为特征或协变量，以及一个标签。例如，银行可能会使用抵押贷款申请人的个人信息（FICO评分、就业年限、债务收入比等）作为协变量，以及抵押贷款的状态（违约或已还清）作为标签。一个模型可以用来预测新申请人的抵押贷款最终状态，这类模型是分类模型。当抵押贷款处于违约状态时，申请人可能已经部分还款。因此，一个预测银行损失金额的模型也是有用的，这类模型是回归模型。

但为什么我们需要监督学习？如果我们知道整个总体的标签，就不需要学习了。我们所需要的只是一个数据库表或一个字典（HashMap）来查找。问题在于，现实世界中的许多问题不允许我们拥有整个总体的标签。因此，我们需要基于从未知总体中收集的随机样本来学习或推断。

#### 6.1.2 万能逼近

万能逼近定理指出，在对激活函数（例如，sigmoid激活函数）的温和假设下，一个具有足够数量神经元的单隐藏层神经网络可以逼近任何连续函数（$\mathbf{R}^n \rightarrow \mathbf{R}$）[1]。还有其他万能逼近器，例如决策树。

并非所有的机器学习模型都能进行万能逼近，例如，没有多项式项的线性回归。如果我们有整个总体的数据，我们可能会用一个万能逼近器来拟合总体。但正如我们之前讨论的，当整个总体可用时，就没有必要拟合一个机器学习模型来进行预测。但如果只有随机样本可用，万能逼近器仍然是最佳选择吗？这取决于具体情况。

#### 6.1.3 过拟合与交叉验证

使用预测模型拟合随机样本的风险之一是过拟合（见图6.1）。使用通用近似器作为预测模型甚至可能放大这种风险。

为了缓解过拟合的风险，我们通常使用交叉验证来评估预测模型对未见数据的预测准确性。以下步骤说明了如何执行交叉验证。

-   将训练数据随机划分为 $k$ 个分区
-   对于 $i = 1, ..., k$
    -   使用除分区 $i$ 以外的所有分区训练模型
    -   记录训练好的模型在分区 $i$ 上的预测准确率
-   计算平均预测准确率。

交叉验证也可以被视为一种元启发式算法，因为它不针对特定问题，无论我们使用何种类型的预测模型都无关紧要。R 和 Python 模块中有一些现成的工具可用于交叉验证。

但出于教学目的，让我们一步一步来操作。我们使用之前章节中在波士顿数据集上构建的 Lasso 回归进行交叉验证。

```R
source('../chapter5/lasso.R')

library(caret)
library(MASS)
library(Metrics) # we use the rmse function from this package
k = 5

set.seed(42)
# if we set returnTrain = TRUE, we get the indices for train partition
test_indices = createFolds(Boston$medv, k = k, list = TRUE, returnTrain = FALSE)
scores = rep(NA, k)

for (i in 1:k){
  lr = Lasso$new(200)
  # we exclude the indices for test partition and train the model
  lr$fit(data.matrix(Boston[-test_indices[[i]], -ncol(Boston)]), Boston$medv[-test_indices[[i]]], 100)
  y_hat = lr$predict(data.matrix(Boston[test_indices[[i]], -ncol(Boston)]))
  scores[i] = rmse(Boston$medv[test_indices[[i]]], y_hat)
}
print(mean(scores))
```

```Python
import sys
sys.path.append("..")

from sklearn.metrics import mean_squared_error
from sklearn.datasets import load_boston
from sklearn.model_selection import KFold
from chapter5.lasso import Lasso


boston = load_boston()
X, y = boston.data, boston.target

# create the partitions with k=5
k = 5
kf = KFold(n_splits=k)
# create a placeholder for the rmse on each test partition
scores = []

for train_index, test_index in kf.split(X):
    X_train, X_test = X[train_index], X[test_index]
    y_train, y_test = y[train_index], y[test_index]
    # let's train the model on the train partitions
    lr = Lasso(200.0)
    lr.fit(X_train, y_train, max_iter=100)
    # now test on the test partition
    y_hat = lr.predict(X_test)
    # we calculate the root of mean squared error (rmse)
    rmse = mean_squared_error(y_test, y_hat) ** 0.5
    scores.append(rmse)

# average rmse from 5-fold cross-validation
print(sum(scores)/k)
```

运行代码片段；我们得到的5折交叉验证准确率如下。

| R | Python |
| :--- | :--- |
| chapter6 $r -f cv.R | chapter6 $python3.7 cv.py |
| [1] 4.978324 | 5.702339699398128 |

我们在 Python 代码中添加了 `sys.path.append("..")` 这一行，否则由于 `import` 机制[^6]，它会抛出错误。

#### 6.1.4 评估指标

在上面的例子中，我们使用均方根误差（RMSE）来衡量线性回归模型的准确性。评估预测模型准确性的指标有多种。

-   回归指标
    对于回归模型，RMSE、平均绝对误差（MAE）[^7]和平均绝对百分比误差（MAPE）[^8]是一些常用的评估指标。你可能在统计学中听说过决定系数（$R^2$ 或调整后的 $R^2$）。但从预测建模的角度来看，$R^2$ 并不是一个评估模型预测能力的指标，因为它的计算基于训练数据。而我们真正感兴趣的是模型在未见数据上的表现。在统计学中，拟合优度是一个描述模型与观测值拟合程度的术语，$R^2$ 是衡量拟合优度的指标之一。在预测建模中，我们更关心模型在未见数据上的误差，这被称为泛化误差。当然，也可以在测试数据上计算 $R^2$ 的对应值。

表 6.1：一些回归模型的指标

| 指标 | 公式 |
| :--- | :--- |
| RMSE | $\sqrt{\frac{\sum_{i=1}^{n} (\hat{y}_i - y_i)^2}{n}}$ |
| MAE | $\frac{\sum_{i=1}^{n} |\hat{y}_i - y_i|}{n}$ |
| MAPE | $\frac{1}{n} \sum_{i=1}^{n} \left| \frac{\hat{y}_i - y_i}{y_i} \right|$ |

-   分类指标

分类模型最直观的指标是准确率，即正确分类实例的百分比。为了计算准确率，我们需要为每个待分类实例打上标签。回顾我们在第5章介绍的逻辑回归，逻辑回归的直接输出是概率而非标签。在这种情况下，我们需要将概率输出转换为标签以计算准确率。例如，考虑一个分类问题，每个实例的可能标签是0、1、2和3。如果每个标签的预测概率分别为0.2、0.25、0.5、0.05，那么预测标签是2，因为其对应的概率最大。

但实际上，我们并不总是关心实例的标签。例如，银行构建的抵押贷款违约分类模型可能仅用于计算预期货币损失。另一个例子是推荐系统，它预测的概率用于对物品进行排序。在这种情况下，模型性能可以通过直接使用输出概率来评估，例如 **logloss**、**AUC** 等。我们在第5章已经看到，逻辑回归的损失函数是对数似然函数。

实际上，**logloss** 只是在测试数据上评估的平均对数似然，因此它也可以用于具有2个以上类别（标签）的分类模型，因为似然函数不限于伯努利分布（扩展的伯努利分布称为分类分布[^9]）。**logloss** 的另一个名称是 **交叉熵损失**。

在实践中，**AUC**（ROC曲线下面积）是二元分类问题中非常流行的评估指标。AUC的取值范围在0到1之间。一个完美的模型会导致AUC等于1。如果一个模型的预测100%错误，那么得到的AUC等于0。但如果我们知道一个二元分类模型总是导致100%错误的预测，我们可以改用 $1 - \hat{y}$ 作为修正后的预测，结果我们将得到一个完美的模型，并且基于修正后预测的AUC变为1。实际上，一个使用完全随机猜测作为预测的模型会导致AUC等于0.5。因此，在实践中，评估的AUC通常在0.5到1之间。

还有许多其他指标，例如召回率、精确率和F1分数[^10]。

在预测建模中选择评估指标很重要，但也具有主观性。有时我们可能还需要定义自定义的评估指标。

许多评估指标可以在R包 **Metrics** 和Python模块 **sklearn.metrics** 中找到。

```R
> set.seed(42)
> # regression metrics
> y = rnorm(n = 10, mean = 10, sd = 2)
> y
 [1] 12.741917  8.870604 10.726257 11.265725 10.808537  9.787751 13.023044  9.810682 14.036847  9.874572
> # we use random numbers as the predictions
> y_hat = rnorm(n = 10, mean = 10.5, sd = 2.2)
> y_hat
 [1] 13.370713 15.530620  7.444506  9.886665 10.206693 11.899091  9.874644  4.655798  5.130973 13.404249
>
> rmse(actual = y, predicted = y_hat)
[1] 4.364646
> mae(actual = y, predicted = y_hat)
[1] 3.540164
> mape(actual = y, predicted = y_hat)
[1] 0.3259014
```

```Python
>>> import numpy as np
>>> from sklearn.metrics import mean_squared_error, mean_absolute_error, log_loss, roc_auc_score
>>> np.random.seed(42)
>>> # regression metrics
...
>>> y = np.random.normal(10, 2, 10)
>>> y_hat = np.random.normal(10.5, 2.2, 10)
>>> mean_squared_error(y, y_hat) ** 0.5 # rmse
3.0668667318485165
>>> mean_absolute_error(y, y_hat) # mae
2.1355703394788237
>>> # let's define mape since it's not available
...
>>> def mape(y, y_hat):
...     return np.mean(np.abs(y-y_hat)/y_hat)
...
>>> mape(y, y_hat)
0.292059554974094
>>> # classification metrics
>>> y = np.random.binomial(1, 0.25, 10)
```

[^6]: https://docs.python.org/3/reference/import.html
[^7]: https://en.wikipedia.org/wiki/Mean_absolute_error
[^8]: https://en.wikipedia.org/wiki/Mean_absolute_percentage_error
[^9]: https://en.wikipedia.org/wiki/Categorical_distribution
[^10]: https://en.wikipedia.org/wiki/Precision_and_recall

#### 6.1.5 特征工程与嵌入

根据维基百科对特征工程<sup>11</sup>的解释，特征工程是利用领域知识，基于现有特征创建新特征的过程。实际上，特征工程带来更好的预测准确率的情况并不少见。有时我也会使用特征工程。但我认为，随着机器学习算法变得越来越智能，特征工程在未来会变得越来越不那么有用。

让我们考虑三个特征 $x_1, x_2$ 和 $x_3$，并假设实际模型被指定为 $y = f(x_1, g(x_2, x_3))$。毕竟，$y$ 仍然是 $x_1, x_2$ 和 $x_3$ 的函数，我们可以将其写为 $y = h(x_1, x_2, x_3)$。因此，即使没有显式地创建新特征 $x_4 = g(x_2, x_3)$，一个通用近似器理想情况下也应该能够从数据中学习（即近似）函数 $h$。这一观点也得到了柯尔莫哥洛夫-阿诺德表示定理<sup>12</sup>的支持，该定理指出任何连续的多元实值函数都可以写成单变量连续函数的有限复合。

$$f(x_1, ..., x_m) = \sum_{q=0}^{2m} \Phi_q \left( \sum_{p=1}^{m} \phi_{q,p}(x_p) \right). \quad (6.1)$$

就目前而言，由于机器学习算法还没有那么智能，尝试特征工程是值得的，尤其是在有领域知识可用的情况下。

如果你熟悉降维，嵌入可以被视为类似的东西。降维旨在降低 $\mathbf{X}$ 的维度。如果我们能将高维数据集转换为低维数据集，并将低维空间中的数据集输入机器学习模型，这听起来很有趣且有前景。然而，这通常可能不是一个好主意。例如，在监督学习中，不能保证低维预测变量会保留与响应变量相关的所有信息。实际上，许多机器学习模型能够直接处理高维预测变量。

嵌入将特征转换到一个新空间，该空间通常具有更低的维度。但通常嵌入不是通过传统的降维技术（例如，主成分分析）完成的。在自然语言处理中，一个词可以通过 word2vec [12]（或其他技术）嵌入到向量空间中。当一个实例与图像相关联时，我们可以考虑使用基于（深度）神经网络的图像分类模型的倒数第二层输出来将图像编码/嵌入到一个维度更低的空间中。使用嵌入层进行嵌入也很流行。

<sup>11</sup>https://en.wikipedia.org/wiki/Feature_engineering
<sup>12</sup>https://en.wikipedia.org/wiki/Kolmogorov-Arnold_representation_theorem

#### 6.1.6 多重共线性

多重共线性是机器学习中的老生常谈之一。对于非线性模型，多重共线性通常不是问题。对于线性模型，我建议阅读这个讨论<sup>13</sup>，看看在什么情况下它不是问题。

#### 6.1.7 特征选择与参数调优

我们在第6章已经看到线性模型的 Lasso 解如何用于特征选择。那么非线性模型呢？有一些特定于模型的特征选择技术。此外，还有一种元启发式方法来选择特征——交叉验证。具体来说，我们可以尝试特征的不同组合，并使用交叉验证来选择产生最佳交叉验证评估指标的特征集。然而，这种方法的主要问题是其效率。当特征数量太大时，在有限的计算资源下不可能尝试所有不同的组合。因此，在实践中最好使用特定于模型的特征选择技术。

为了调整模型参数，例如 Lasso 中的 λ，我们也可以使用交叉验证。但同样，效率是我们主要关心的问题。

我们能否自动完成特征选择和参数调优？实际上，自动化机器学习<sup>14</sup>一直是学术界和工业界的研究热点。随着机器学习理论的进步，将会有更智能的算法可用，这些算法需要越来越少的特征工程和参数调优（或神经网络架构搜索）工作。

<sup>13</sup>https://statisticalhorizons.com/multicollinearity
<sup>14</sup>https://en.wikipedia.org/wiki/Automated_machine_learning

### 6.2 梯度提升机

在本节中，我们将讨论最伟大的监督学习模型之一——梯度提升机。

#### 6.2.1 决策树

决策树由一堆节点组成。在决策树中，有一个没有父节点的节点，称为根节点。没有任何子节点的节点称为叶节点。

从根节点到叶节点的最长路径的长度（节点数）称为树的深度。例如，上面树的深度是4。每个叶节点都有一个标签。在回归任务中，标签是一个实数；在分类任务中，标签可以是一个实数，用于间接获取类别（例如，输入 sigmoid 函数以获得概率），或者是一个直接表示预测类别的整数。

决策树中除叶节点外的每个节点都与一个分裂规则相关联。这些分裂规则决定了一个实例属于哪个叶节点。规则只是一个以特征为输入并返回真或假作为输出的函数。例如，根节点上的一个规则可能是 $x_1 < 0$，如果为真，我们走向左节点；否则我们走向右节点。一旦我们到达一个叶节点，我们就可以根据叶节点的标签获得预测值。

为了更仔细地观察，让我们尝试在 R/Python 中从头开始实现一个用于回归任务的二叉树结构。

让我们将二叉树实现为一个递归数据结构，它部分由相同数据结构的相似实例组成。更具体地说，二叉树可以分解为三个组成部分，即它的根节点、根节点下的左子树和根节点的右子树。要定义一个二叉（决策）树，我们只需要定义这三个组成部分。而要定义左子树和右子树，这种分解是递归应用的，直到叶节点。

现在我们对如何定义二叉树有了一个大致的了解。然而，要使二叉树成为决策树，我们还需要定义分裂规则。为简单起见，我们假设数据中没有缺失值，并且所有变量都是数值型的。那么一个节点的分裂规则由两个组成部分构成，即用于分裂的变量和相应的分裂断点。

在决策树中，我们还需要定义另一个组成部分；那就是预测方法，它以一个实例作为输入并返回预测值。

现在我们准备好定义我们的二叉决策树了。

```r
library(R6)
Tree = R6Class(
  "Tree",
  public = list(
    left = NULL,
    right = NULL,
    variable_id = NULL,
    break_point = NULL,
    val = NULL,
    initialize = function(left, right, variable_id, break_point,
                          val) {
      self$left = left
      self$right = right
      self$variable_id = variable_id
      self$break_point = break_point
      self$val = val
    },
    is_leaf = function() {
      is.null(self$left) && is.null(self$right)
    },
    depth = function() {
      if (self$is_leaf()) {
        1
      } else if (is.null(self$left)) {
        1 + self$right$depth()
      } else if (is.null(self$right)) {
        1 + self$left$depth()
      } else{
        1 + max(self$left$depth(), self$right$depth())
      }
    },
    predict_single = function(x) {
      # if x is a vector
      if (self$is_leaf()) {
        self$val
      } else{
        if (x[self$variable_id] < self$break_point) {
          self$left$predict_single(x)
        } else{
          self$right$predict_single(x)
        }
      }
    },
    predict = function(x) {
      # if x is an array
      preds = rep(0.0, nrow(x))
      for (i in 1:nrow(x)) {
```

#### 6.2.2 梯度提升机中的树生长

什么是梯度提升机（GBM）（或梯度提升回归）？本质上，GBM 就是一个决策树森林。如果你听说过随机森林（RF），你可能知道随机森林也是一堆树。GBM 和 RF 之间有什么区别？

观察 RF 和 GBM 拟合出的树，无法分辨这些树是由 RF 还是 GBM 拟合的。主要区别在于这些树的训练方式，而不是树本身。一个次要区别是这些树如何用于预测。在许多 RF 实现中，对一个实例的预测是森林中每棵树预测的平均值。如果是分类任务，有两种方法得到最终预测——（a）直接通过多数投票预测类别，即预测类别是所有树预测类别中出现频率最高的那个；（b）基于频率预测概率，例如，如果五棵树中有三棵树输出类别 1，那么类别 1 的预测概率等于 3/5。在许多 GBM 实现中，（对于回归任务）预测是各个树预测的总和。

GBM 顺序地拟合树，而 RF 独立地拟合树。独立拟合树的明显优势是可以并行进行。但根据我有限的经验，在准确性方面，GBM 通常表现更好。

我们已经看到了 GBM 中单个决策树的结构。现在是时候看看如何在 GBM 中拟合这些树了。让我们从第一棵树开始。

要生长一棵树，我们从它的根节点开始。在 GBM 拟合中，通常我们预先确定每棵树生长的最大深度 $d$。最终树的深度可能等于或小于最大深度 $d$。从高层次看，树是以递归方式生长的。具体来说，首先我们尝试分割当前节点，如果分割能提高性能，我们就在根节点下生长左子树和右子树。当我们生长左子树时，其最大深度为 $d - 1$，右子树同理。我们可以为此定义一个树生长函数，该函数以根节点 $Node_{root}$（它也是一个叶节点）作为输入。树生长函数的伪代码如下所示。

- 如果 $d > 1$：
    - 对 $Node_{root}$ 调用分割函数
    - 如果返回 true：
        - 对空的 $Node_{left}$ 调用生长函数，最大深度为 $d - 1$
        - 对空的 $Node_{right}$ 调用生长函数，最大深度为 $d - 1$
- 返回

事实上，树生长的算法就是一个 DFS 算法。

为了完成上述伪算法，我们需要一个分割函数，该函数以叶节点作为输入，并返回一个布尔值作为输出。如果返回 true，我们将进行分割，即生长左/右子树。所以现在的挑战是如何定义分割函数，这需要理解 GBM 背后的理论。

#### 6.2.3 GBM 的优化

与我们目前见过的其他回归模型类似，具有 $K$ 棵树的 GBM 有一个损失函数，定义如下。

$$\mathcal{L} = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2, \quad (6.2)$$

其中

$$\hat{y}_i = \sum_{t=1}^{K} f_t(\mathbf{x}_i). \quad (6.3)$$

$f_t$ 表示森林中第 $t^{th}$ 棵树的预测。正如我们之前提到的，拟合是顺序进行的。当我们拟合第 $t^{th}$ 棵树时，所有之前的 $t - 1$ 棵树都是固定的。拟合第 $t^{th}$ 棵树的损失函数如下所示。

$$\mathcal{L}^{(t)} = \sum_{i=1}^{n} \left(y_i - \sum_{l=1}^{t-1} f_l(\mathbf{x}_i) - f_t(\mathbf{x}_i)\right)^2 \quad (6.4)$$

在实践中，使用正则化损失函数 (6.5) 而不是 (6.3) 来减少过拟合。

$$\mathcal{L}^{(t)} = \sum_{i=1}^{n} \left(y_i - \sum_{l=1}^{t-1} f_l(\mathbf{x}_i) - f_t(\mathbf{x}_i)\right)^2 + \Phi(f_t). \quad (6.5)$$

让我们参考论文 [6]，使用叶节点数量以及叶节点值（也称为权重）的 L2 惩罚项进行正则化。损失函数变为

$$\mathcal{L}^{(t)} = \sum_{i=1}^{n} \left(y_i - \sum_{l=1}^{t-1} f_l(\mathbf{x}_i) - f_t(\mathbf{x}_i)\right)^2 + \gamma T + \frac{1}{2} \lambda \sum_{j=1}^{T} \omega_j^2, \quad (6.6)$$

其中 $\omega_j$ 是与当前树的第 $j_{th}$ 个叶节点相关联的值。

再次，我们得到一个优化问题，即最小化损失函数 (6.6)。最小化问题也可以看作是一个二次规划问题。然而，它似乎与我们之前见过的其他优化问题不同，因为决策树 $f_t$ 是一个非参数模型。如果模型结构是从数据中学习而不是预先确定的，那么该模型就是非参数的。

GBM 中常用的一种方法是二阶近似。通过二阶近似，损失函数变为

$$\mathcal{L}^{(t)} \approx \sum_{i=1}^{n} \left(y_i - \sum_{l=1}^{t-1} f_l(\mathbf{x}_i)\right)^2 + \sum_{i=1}^{n} \left(g_i f_t(\mathbf{x}_i) + \frac{1}{2} h_i f_t(\mathbf{x}_i)^2\right) + \gamma T + \frac{1}{2} \lambda \sum_{j=1}^{T} \omega_j^2, \quad (6.7)$$

其中 $g_i = 2\left(f_t(\mathbf{x}_i) + \sum_{l=1}^{t-1} f_l(\mathbf{x}_i) - y_i\right)$ 和 $h_i = 2$ 是函数 $\left(y_i - \sum_{l=1}^{t-1} f_l(\mathbf{x}_i) - f_t(\mathbf{x}_i)\right)^2$ 关于函数 $f_t(\mathbf{x}_i)$ 的一阶和二阶导数。

让我们实现计算 $g$ 和 $h$ 的函数，并将它们放入 `util.py`。

```python
# chapter6/util.py
import numpy as np

def gh_lm(actual, pred):
    """
    gradient and hessian for linear regression loss
    """
    return 2*(pred-actual), 2.0
```

由于第一项是常数，让我们忽略它。

#### 6.8 损失函数与树结构

$$\mathcal{L}^{(t)} \approx \sum_{i=1}^{n} (g_i f_t(\mathbf{x}_i) + \frac{1}{2} h_i f_t(\mathbf{x}_i)^2) + \gamma T + \frac{1}{2} \lambda \sum_{j=1}^{T} \omega_j^2. \quad (6.8)$$

让我们思考当前树中一个实例的预测。训练数据，即实例，落在树的叶子节点下。因此，一个实例的预测值就是其所属叶子节点对应的值 $\omega$。基于这一事实，损失函数可以进一步重写如下。

$$\mathcal{L}^{(t)} \approx \sum_{j=1}^{T} (\omega_j \sum_{i \in I_j} g_i + \frac{1}{2} \omega_j^2 (\sum_{i \in I_j} h_i + \lambda)) + \gamma T. \quad (6.9)$$

当树的结构固定时，损失函数 (6.9) 是关于 $\omega_j$ 的二次凸函数，通过令导数为零可以得到最优解。

$$\omega_j = -\frac{\sum_{i \in I_j} g_i}{\sum_{i \in I_j} h_i + \lambda} \quad (6.10)$$

将 (6.10) 代入损失函数，得到当前树结构的最小损失

$$-\frac{1}{2} \sum_{j=1}^{T} \frac{(\sum_{i \in I_j} g_i)^2}{\sum_{i \in I_j} h_i + \lambda} + \gamma T. \quad (6.11)$$

现在让我们回到之前讨论的树生长函数中所需的分裂函数。如何确定是否需要对叶子节点进行分裂？(6.11) 给出了解决方案——我们可以计算分裂带来的损失减少量，如下所示

$$\frac{1}{2} \left( \frac{(\sum_{i \in I_{left}} g_i)^2}{\sum_{i \in I_{left}} h_i + \lambda} + \frac{(\sum_{i \in I_{right}} g_i)^2}{\sum_{i \in I_{right}} h_i + \lambda} - \frac{(\sum_{i \in I} g_i)^2}{\sum_{i \in I} h_i + \lambda} \right) - \gamma. \quad (6.12)$$

如果损失减少量为正，则分裂函数返回 true；否则返回 false。

到目前为止，我们已经准备好了一些实现我们自己的 GBM 的要素，如下所列：

- 森林中单个决策树的结构，即已定义的 Tree 类；
- 节点分裂机制，即 (6.12)；
- 树生长机制，即包含叶子节点值计算 (6.10) 的伪算法。

然而，在实现之前，我们还需要了解一些额外的项目。

在第 6 章中，我们已经看到了随机性在迭代优化算法中的工作原理。随机性技术在 GBM 的优化中非常重要。

更具体地说，我们在实例层面和特征层面都应用了随机性。在实例层面，当我们拟合一棵新树时，我们从训练样本中随机获取一个子样本。在特征层面，当我们拟合一棵新树时，我们随机选择一些特征/变量。随机性技术有助于减少过拟合。随机性的程度可以通过参数来控制。

与梯度下降算法类似，在 GBM 中也有一个学习率参数，它在树拟合后缩放叶子节点的值。

在实践中，我们可能也不希望叶子节点下的实例太少，以减少潜在的过拟合。当叶子节点下的实例太少时，我们可能直接停止分裂过程。

现在我们几乎拥有了制作一个可工作的 GBM 的所有要素。让我们在下面的代码片段中定义 **split_node** 函数。

```python
# chapter6/grow.py
from tree import Tree
import numpy as np
import pdb

def split_node(f_in_tree, x_in_node, x_val_sorted,
               x_index_sorted, g_tilde, h_tilde, lam, gamma, min_instances):
    """
    f_in_tree: a list of booleans indicating which variable/
               feature is selected in the tree
    x_in_node: a list of booleans indicating which instance is
               used in the tree
    x_val_sorted: a nested list, x_val_sorted[feature index] is
                  a list of instance values
    x_index_sorted: a nested list, x_index_sorted[feature index]
                    is a list of instance indexes
    g_tilde: first order derivative
    h_tilde: second order derivative
    lam: lambda for regularization
    gamma: gamma for regularization
    min_instances: the minimal number of instances under a leaf
    at the beginning we assume all instances are on the right
    """
    if sum(x_in_node) < min_instances:
        return False, None, None, None, None, None, None
    best_break = 0.0
    best_feature, best_location = 0, 0
    ncol, nrow = len(f_in_tree), len(x_in_node)
    g, h = 0.0, 0.0
    for i, e in enumerate(x_in_node):
        if e:
            g += g_tilde[i]
            h += h_tilde[i]
    base_score = g*g/(h+lam)
    score_reduction = -np.inf
    best_w_left, best_w_right = None, None
    for k in range(ncol):
        if f_in_tree[k]:
            # if the feature is selected for this tree
            best_n_left_k = 0
            n_left_k = 0
            # feature is in the current tree
            g_left, h_left = 0.0, 0.0
            g_right, h_right = g-g_left, h-h_left
            # score reduction for current feature k
            score_reduction_k = -np.inf
            for i in range(nrow):
                # for each in sample, we try to split on it
                index = x_index_sorted[k][i]
                if x_in_node[index]:
                    n_left_k += 1
                    best_n_left_k += 1
                    g_left += g_tilde[index]
                    g_right = g-g_left
                    h_left += h_tilde[index]
                    h_right = h-h_left
                    # new score reduction
                    score_reduction_k_i = g_left*g_left/(h_left+lam) + \
                        (g_right*g_right)/(h_right+lam) - base_score
                    if score_reduction_k <= score_reduction_k_i:
                        best_n_left_k = n_left_k
                        best_break_k = x_val_sorted[k][i]
                        best_location_k = i
                        score_reduction_k = score_reduction_k_i
                        w_left_k = -g_left/(h_left+lam)
                        w_right_k = -g_right/(h_right+lam)

            # if the score reduction on feature k is a better candidate
            if score_reduction_k >= score_reduction:
                score_reduction = score_reduction_k
                best_feature = k
                best_break = best_break_k
                best_location = best_location_k
                best_w_left = w_left_k
                best_w_right = w_right_k
    return 0.5*score_reduction >= gamma, best_feature, \
        best_break, best_location, best_w_left, best_w_right, \
        score_reduction

def grow_tree(current_tree, f_in_tree, x_in_node, max_depth,
    x_val_sorted, x_index_sorted, y, g_tilde, h_tilde, eta, lam,
    gamma, min_instances):
    '''
    current_tree: the current tree to grow, i.e., a node
    f_in_tree, x_in_node, x_val_sorted, x_index_sorted: see
        split_node function
    max_depth: maximum depth to grow
    eta: learning rate
    y: the response variable
    '''
    nrow = len(y)
    if max_depth == 0:
        return
    # check if we need a split
    do_split, best_feature, best_break, best_location, w_left, \
        w_right, _ = split_node(
            f_in_tree, x_in_node, x_val_sorted, x_index_sorted,
            g_tilde, h_tilde, lam, gamma, min_instances)

    if do_split:
        # update the value/weight with the learning rate eta
        w_left_scaled = w_left*eta
        w_right_scaled = w_right*eta
        current_tree.variable_id = best_feature
        current_tree.break_point = best_break
        current_tree.val = None

        # initialize the left subtree
        current_tree.left = Tree(None, None, None, None,
            w_left_scaled)
        # initialize the right subtree
        current_tree.right = Tree(None, None, None, None,
            w_right_scaled)
        # update if an instance is in left or right
        x_in_left_node = [False]*len(x_in_node)
```

以下是**GBM**类的实现代码。

```python
# Python chapter6/gbm.py
from tree import Tree
from grow import grow_tree, split_node
from utils import gh_lm, rmse
import numpy as np

class GBM:
    def __init__(self, x_train, y_train, depth, eta, lam, gamma,
                 sub_sample, sub_feature, min_instances=2):
        '''
        x_train, y_train: training data
        depth: maximum depth of each tree
        eta: learning rate
        lam and gamma: regularization parameters
        sub_sample: control the instance-wise stochasticity
        sub_feature: control the feature-wise stochasticity
        min_instances: control the minimum number of instances under a leaf
        '''
        self.n = len(x_train)
        self.m = len(x_train[0])
        self.x_train = x_train
        self.y_train = y_train
        self.x_test, self.y_test = None, None
        self.depth = depth
        self.eta = eta
        self.lam = lam
        self.gamma = gamma
        self.sub_sample = sub_sample
        self.sub_feature = sub_feature
        self.min_instances = min_instances

        self.y_tilde = [0]*len(y_train)
        self.g_tilde, self.h_tilde = [0] * len(self.y_tilde), [0]*len(self.y_tilde)
        for i in range(len(self.y_tilde)):
            self.g_tilde[i], self.h_tilde[i] = gh_lm(
                y_train[i], self.y_tilde[i])
        x_columns = x_train.transpose()
        self.nf = min(self.m, max(1, int(sub_feature*self.m)))
        self.x_val_sorted = np.sort(x_columns)
        self.x_index_sorted = np.argsort(x_columns)
        self.forest = []

    def set_test_data(self, x_test, y_test):
        self.x_test = x_test
        self.y_test = y_test

    def predict(self, x_new):
        y_hat = np.array([0.0]*len(x_new))
        for tree in self.forest:
            y_hat += np.array(tree.predict(x_new))
        return y_hat

    def fit(self, max_tree, seed=42):
        np.random.seed(seed)
        self.forest = []
        i = 0
        while i < max_tree:
            # let's fit tree i
            # instance-wise stochasticity
            x_in_node = np.random.choice([True, False], self.n,
                p=[self.sub_sample, 1-self.sub_sample])
            # feature-wise stochasticity
            f_in_tree_ = np.random.choice(
                range(self.m), self.nf, replace=False)
            f_in_tree = np.array([False]*self.m)
            for e in f_in_tree_:
                f_in_tree[e] = True
            del f_in_tree_
            # initialize the root of this tree
            root = Tree(None, None, None, None, None)
            # grow the tree from root
            grow_tree(root, f_in_tree, x_in_node, self.depth-1,
                self.x_val_sorted,
                self.x_index_sorted, self.y_train, self.
                g_tilde, self.h_tilde, self.eta, self.
                lam, self.gamma, self.min_instances)
            if root is not None:
                i += 1
                self.forest.append(root)
            else:
                next
            for j in range(self.n):
                self.y_tilde[j] += self.forest[-1].
                    _predict_single(
                    self.x_train[j])
                self.g_tilde[j], self.h_tilde[j] = gh_lm(
                    self.y_train[j], self.y_tilde[j])
            if self.x_test is not None:
                # test on the testing instances
                y_hat = self.predict(self.x_test)
                print("iter: {0:>4}   rmse: {1:1.6f}".format(
                    i, rmse(self.y_test, y_hat)))
```

现在，让我们看看我们从头实现的GBM的性能表现。

```python
# Python chapter6/test_gbm.py
from gbm import GBM
import numpy as np
from sklearn import datasets
from sklearn.utils import shuffle

def get_boston_data(seed=42):
    boston = datasets.load_boston()
    X, y = shuffle(boston.data, boston.target, random_state=seed)
    X = X.astype(np.float32)
    offset = int(X.shape[0] * 0.8)
    X_train, y_train = X[:offset], y[:offset]
    X_test, y_test = X[offset:], y[offset:]
    return X_train, y_train, X_test, y_test

if __name__ == "__main__":
    X_train, y_train, X_test, y_test = get_boston_data(42)
    gbm = GBM(X_train, y_train, depth=6, eta=0.05, lam=1.0,
              gamma=1, sub_sample=0.5, sub_feature=0.7)
    gbm.set_test_data(X_test, y_test)
    gbm.fit(max_tree=200)
```

运行上述代码，我们得到如下输出。

```
chapter6 $python3.7 test_gbm.py
iter:     1    rmse: 23.063019
iter:     2    rmse: 21.997972
iter:     3    rmse: 21.026602
iter:     4    rmse: 20.043397
iter:     5    rmse: 19.210746
...
iter:   196    rmse: 2.560747
iter:   197    rmse: 2.544847
iter:   198    rmse: 2.541102
iter:   199    rmse: 2.537366
iter:   200    rmse: 2.535143
```

我们没有用R语言实现该模型，但基于上述Python实现，这并不困难。
GBM可以与各种损失函数一起使用，主要区别在于一阶/二阶导数的实现，即$g$和$h$。
抛开性能不谈，我们的实现中有两个主要缺失的功能：a) 交叉验证和 b) 早停法。我们已经讨论过交叉验证，但什么是早停法？它是GBM中一项非常有用的技术。通常，在开始阶段，当我们添加新的树时，交叉验证损失会下降，而在某个点之后，由于过拟合，拟合更多的树可能会导致损失增加。因此，我们可以根据交叉验证损失来选择最佳的树的数量。具体来说，当交叉验证损失不再下降时，就停止拟合过程。在实践中，我们并不希望在交叉验证损失开始增加时立即停止拟合。相反，我们会指定一个树的数量，例如50，作为一个缓冲期，如果在此之后交叉验证损失仍未下降，则停止拟合过程。

早停法也用于其他机器学习模型，例如神经网络。理想情况下，我们希望基于交叉验证损失进行早停。但当训练过程耗时较长时，使用测试数据集上的损失也是可以的<sup>16</sup>。

常用的GBM包包括**XGBoost**<sup>17</sup>、**LightGBM**<sup>18</sup>和**CatBoost**<sup>19</sup>。让我们看看如何使用**XGBoost**在波士顿数据集上完成相同的回归任务。

```r
library(xgboost)
library(MASS)
library(Metrics)
set.seed(42)
train_index = sample(nrow(Boston), floor(0.8 * nrow(Boston)),
    replace = FALSE)
Boston = data.matrix(Boston)
target_col = which(colnames(Boston) == 'medv')
X_train = Boston[train_index, -target_col]
y_train = Boston[train_index, target_col]
X_test = Boston[-train_index, -target_col]
y_test = Boston[-train_index, target_col]
# prepare the data for training and testing
dTrain = xgb.DMatrix(X_train, label = y_train)
dTest = xgb.DMatrix(X_test)
params = list(
    "booster" = "gbtree",
    "objective" = "reg:linear",
    "eta" = 0.1,
    "max_depth" = 5,
    "subsample" = 0.6,
    "colsample_bytree" = 0.8,
    "min_child_weight" = 2
)
```

<sup>16</sup>https://en.wikipedia.org/wiki/Early_stopping
<sup>17</sup>https://github.com/dmlc/xgboost
<sup>18</sup>https://github.com/microsoft/LightGBM
<sup>19</sup>https://github.com/catboost/catboost

### 6.2 XGBoost

#### 6.2.1 R 和 Python 中的 XGBoost

```r
# 运行交叉验证
hist = xgb.cv(
  params = params,
  data = dTrain,
  nrounds = 500,
  early_stopping_rounds = 50,
  metrics = 'rmse',
  nfold = 5,
  verbose = FALSE
)
# 既然我们从交叉验证中得到了最佳树数量，就用这个数量来训练模型
model = xgb.train(params, nrounds = hist$best_iteration, data =
  dTrain)
pred = predict(model, dTest)

cat(
  "测试集上的 rmse 为",
  rmse(y_test, pred),
  "，使用了",
  hist$best_iteration,
  "棵树"
)
```

Python chapter6/xgb.py

```python
import xgboost as xgb
from sklearn import datasets
from sklearn.utils import shuffle
from sklearn.metrics import mean_squared_error
import numpy as np

seed = 42
boston = datasets.load_boston()
X, y = shuffle(boston.data, boston.target, random_state=seed)
X = X.astype(np.float32)
offset = int(X.shape[0] * 0.8)
X_train, y_train = X[:offset], y[:offset]
X_test, y_test = X[offset:], y[offset:]

params = {'booster': 'gbtree', 'objective': 'reg:linear', 'learning_rate': 0.1,
          'max_depth': 5, 'subsample': 0.6, 'colsample_bytree': 0.8, 'min_child_weight': 2}

# 准备训练和测试数据
dtrain = xgb.DMatrix(data=X_train, label=y_train, missing=None)
dtest = xgb.DMatrix(X_test)

# 运行5折交叉验证，最多1000棵树，并尝试最小化指标 rmse
# 提前停止 50 棵树
hist = xgb.cv(params, dtrain=dtrain, nfold=5,
              metrics=['rmse'], num_boost_round=1000, maximize=
              False, early_stopping_rounds=50)

# 从交叉验证历史中找到最佳树数量
best_number_trees = hist['test-rmse-mean'].idxmin()

# 既然我们从交叉验证中得到了最佳树数量，就用这个数量来训练模型
model = xgb.train(params, dtrain, num_boost_round=
                  best_number_trees)
pred = model.predict(dtest)
print(
    f"测试集上的 rmse 为 {mean_squared_error(pred,
        y_test)**0.5:.6f}，使用了 {best_number_trees} 棵树")
```

参数 **subsample** 和 **colsample_bytree** 控制随机性，取值范围在 [0, 1] 之间。如果我们将这两个参数设置为 1，那么在拟合每棵树时，所有实例和所有特征都会被选中。

这两个代码片段展示了拟合一个 GBM 模型的最小工作流程。首先，我们使用交叉验证进行（超）参数调优（例如学习率、树的数量、正则化参数、随机性参数），然后使用调优后的参数训练模型。

运行代码片段，我们得到以下结果。

| R | Python |
| :--- | :--- |
| 1 > source('xgb.R') | 1 chapter6 $python3.7 xgb.py |
| 2 测试集上的 rmse 为 | 2 测试集上的 rmse 为 |
| 2.632298，使用了 83 棵树 | 2.736038，使用了 179 棵树 |

在 XGBoost 中，我们也可以使用线性回归模型作为提升器（或基学习器），而不是决策树。然而，当使用 'booster':'gblinear' 时，模型中所有提升器的预测总和等价于单个（组合）线性模型的预测。从这个意义上说，我们得到的只是线性回归模型的 Lasso 解。

GBM 可用于不同的任务，例如分类、排序、生存分析等。当我们使用 GBM 进行预测建模时，不需要缺失值插补，这是相对于线性模型的一大优势。但为了简单起见，在我们自己的实现中不考虑缺失值。在 GBM 中，如果一个特征是分类特征，我们可以进行标签编码$^{20}$，即将特征直接映射为整数，而不创建虚拟变量（例如独热编码）。当然，也可以使用独热编码$^{21}$。但是，当独热编码创建了太多新列时，原始分类特征被选中的概率高于这些数值变量。换句话说，我们在特征层面的随机性方面为分类特征分配了先验权重。

对于相当多的实际预测问题，单调约束是期望的。单调约束可以是递增的或递减的。特征 $x_k$ 的递增约束指的是，如果 $x_k \leq x'_k$，则 $f(x_1, ..., x_k, ..., x_m) \leq f(x_1, ..., x'_k, ..., x_m)$。例如，在房价预测模型中，对卧室数量施加递增约束非常有意义。使用梯度提升树回归模型，我们可以直接强制执行这种单调约束。简单来说，在我们为当前节点找到最佳分割后，我们可以检查该分割是否违反了单调约束。如果违反了约束，则不会采用该分割。

### 6.3 无监督学习

对于许多监督学习任务，我们可以通过将损失函数写成训练输入和输出的函数，将问题表述为一个优化问题。在无监督学习问题中，没有标签/输出。用统一的方法来表述无监督学习问题更为困难。尽管如此，一些无监督学习问题仍然可以表述为一个优化问题。让我们简要地看几个例子。

#### 6.3.1 主成分分析（PCA）

PCA 是许多工程学科中非常流行的技术。如你所知，PCA 是一种降维技术。更具体地说，令 $\boldsymbol{x}$ 表示一个 $n * m$ 矩阵，$\boldsymbol{x}$ 的每一行 $\boldsymbol{x}'_i$ 代表 $\mathbb{R}^m$ 中的一个点。有时维度 $m$ 可能相对较大，我们不希望这样。为了以更紧凑的方式表示数据，我们希望将原始数据点变换到 $\mathbb{R}^p$ 中的一个新坐标系，其中 $p < m$。$\boldsymbol{x}_i$ 在新坐标系中的第 $k^{th}; k = 1, ..., p$ 个坐标可以写成 $\boldsymbol{w}'_k \boldsymbol{x}_i$。然而，对于这种变换，存在无限多个 $\boldsymbol{w}_k$，我们必须为此类变换提供指导。我们指导的关键是使投影到第一个变换坐标上的数据点具有最大的方差，$w_1'x_i$ 被称为第一主成分。我们可以迭代地找到剩余的变换和主成分。

所以现在我们看到 PCA 是如何被表述为一个优化问题的。然而，在上述设定下，$w_k$ 有无限多个解。我们通常在 PCA 中对 $w_k$ 添加一个约束，即 $|w_k| = 1$。这个优化问题的解出奇地优雅——最优的 $w_k$ 是 $x$ 的协方差矩阵的特征向量。现在让我们尝试用特征分解来执行 PCA（也可以用其他分解方法完成）。

```r
> set.seed(42)
> n = 1000
> # 我们在二维平面上模拟一些数据点
> x1 = rexp(n)
> x2 = x1*3 + rnorm(n, 12, 2)
> x = cbind(x1, x2)
> # 总边际方差
> sum(diag(cov(x)))
[1] 15.54203
> pca_vectors = eigen(cov(x))$vectors
> # 找到在新坐标系上的投影
> z = x %*% pca_vectors
> # 变换后的总边际方差
> sum(diag(cov(z)))
[1] 15.54203
```

事实上，如果特征分解是在协方差矩阵上进行的，原始数据点是否中心化并不重要。如果你更喜欢直接分解 $x'x$，那么中心化是一个必要的步骤。很多时候，我们不想以这种方式执行 PCA，因为在 R 和 Python 中都有很多可用的函数/包。

#### 6.3.2 混合模型

在前面的章节中，我们已经看到了如何将分布拟合到数据。如果数据点实际上来自多个分布，例如两个高斯分布的混合，该怎么办？如果我们知道每个观测数据点来自哪个分布，那么估计参数并不困难。但在某些情况下，不可能确定一个点是从哪个实际分布中采样的。通常，多个分布的混合可以通过最大似然法来估计。我们可以推导出观测数据点的似然函数，然后就得到了一个优化问题。

假设我们有一个随机样本，样本量为 $n$，每个样本 $x_i; i = 1, ..., n$ 来自 $K$ 个多元高斯分布中的一个。第 $k^{th}$ 个分布表示为 $\mathcal{N}_k(\mu_k, \Sigma_k)$。我们想要估计这些高斯分布中的参数。

正如我们在第 4 章中讨论的，分布拟合有两种常用方法，即矩法和最大似然估计。在这种情况下，我们使用最大似然估计，因为似然函数可以很容易地推导如下。

$$\mathcal{P} = \prod_{i=1}^{n} \sum_{k=1}^{K} \pi_k f(x_i | \mu_k, \Sigma_k), \quad (6.13)$$

其中 $\pi_k$ 表示随机选择的数据点属于分布 $k$ 的概率。因此，对数似然函数变为：

$$\mathcal{L} = \sum_{i=1}^{n} \log(\sum_{k=1}^{K} \pi_k f(x_i | \mu_k, \Sigma_k)). \quad (6.14)$$

让我们尝试在 R 中用 `optim` 函数实现上述想法。

```r
> library(mvtnorm)
> set.seed(42)
> n = 1000
> # 60% 的样本来自分布 1，其余来自分布 2
> p = 0.6
> n1 = n * p
> n2 = n - n1
> mu1 = c(-1, -1)
> mu2 = c(1, 1)
> sigma1 = array(c(1, 0.5, 0.5, 1), c(2, 2))
> sigma2 = array(c(1, -0.2, -0.2, 1), c(2, 2))
```

$^{20}$https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html
$^{21}$https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html

#### 6.3.2 高斯混合模型（续）

```r
12 > x1 = rmvnorm(n = n1, mean = mu1, sigma = sigma1)
13 > x2 = rmvnorm(n = n2, mean = mu2, sigma = sigma2)
14 > x = rbind(x1, x2)
15 > # 让我们对 x 进行置换
16 > x_permuted = x[sample(n), ]
17 >
18 >
19 > log_lik = function(theta, x) {
20 +   # theta 是一个长度为 9 的向量
21 +   # 首先，让我们重新参数化这些参数
22 +   mu1 = theta[1:2]
23 +   mu2 = theta[3:4]
24 +   sigma1 = array(c(theta[5], theta[6], theta[6], theta[5]), c(2, 2))
25 +   sigma2 = array(c(theta[7], theta[8], theta[8], theta[7]), c(2, 2))
26 +   pi_1 = theta[9]
27 +   pi_2 = 1 - pi_1
28 +   # 我们返回负对数似然
29 +   - sum(log(pi_1 * dmvnorm(x, mu1, sigma1) + pi_2 * dmvnorm(x, mu2, sigma2)))
30 + }
31 >
32 > gaussian_mixture_mle = function(x) {
33 +   # par 作为初始值
34 +   optim(
35 +     par = c(0, 0, 0, 0, 1, 0, 1, 0, 0.5),
36 +     fn = log_lik,
37 +     x = x,
38 +     method = "L-BFGS-B",
39 +     control = list(trace = 1, maxit = 1000)
40 +   )$par
41 + }
42 > res = gaussian_mixture_mle(x_permuted)
43 iter   10 value 3299.463920
44 final  value 3299.463917
45 converged
46 > mu1_hat = res[1:2]
47 > mu2_hat = res[3:4]
48 > sigma1_hat = array(c(res[5], res[6], res[6], res[5]), c(2, 2))
49 > sigma2_hat = array(c(res[7], res[8], res[8], res[7]), c(2, 2))
50 > pi = res[9]
51 > print(mu1_hat)
52 [1] -0.2221727 -0.2171368
53 > print(mu2_hat)
54 [1] -0.2221727 -0.2171368
55 > print(sigma1_hat)
56           [,1]     [,2]
57 [1,] 1.986965 1.196158
58 [2,] 1.196158 1.986965
59 > print(sigma2_hat)
60           [,1]     [,2]
61 [1,] 1.986965 1.196158
62 [2,] 1.196158 1.986965
63 > print(pi)
64 [1] 0.5
```

参数的估计结果并不令人满意，为什么？请记住，我们在第 6 章强调了凸性的重要性。实际上，公式 (6.14) 给出的对数似然函数并非凸函数。对于非凸问题，`optim` 函数可能无法收敛。在实践中，EM 算法²² 常被用于混合模型。

EM 算法的理论超出了本书的范围。让我们看看针对这个具体问题的实现。基本上，它包含两个步骤，即 E 步和 M 步，它们以迭代的方式运行。在第 $t$ 次 E 步中，我们根据当前的参数估计，更新成员概率 $w_{i,k}$，它表示 $x_i$ 属于分布 $k$ 的概率，更新方式如下。

$$w_{i,k}^{(t)} = \frac{\alpha_k^{(t)} f(x_i | \mu_k^{(t)}, \Sigma_k^{(t)})}{\sum_{k=1}^K \alpha_k^{(t)} f(x_i | \mu_k^{(t)}, \Sigma_k^{(t)})}.$$ (6.15)

在第 $t$ 次 M 步中，对于每个 $k$，我们按如下方式更新参数。

$$\alpha_k^{(t+1)} = \frac{\sum_{i=1}^n w_{i,k}^{(t)}}{n}$$
$$\mu_k^{(t+1)} = \frac{\sum_{i=1}^n w_{i,k}^{(t)} x_i}{\sum_{i=1}^n w_{i,k}^{(t)}}$$ (6.16)
$$\Sigma_k^{(t+1)} = \frac{\sum_{i=1}^n w_{i,k}^{(t)} (x_i - \mu_k^{(t)})(x_i - \mu_k^{(t)})'}{\sum_{i=1}^n w_{i,k}^{(t)}}$$

下面的 Python 代码实现了上述针对高斯混合模型的 EM 更新流程。

```python
# Python chapter6/gmm.py
import numpy as np

class GaussianMixture:
    """
    X - n*m 数组
    K - 分布/簇的数量
    seed - 用于可重复性的随机种子
    """

    def __init__(self, X, K):
        self.X = X
        self.K = K
        self.n, self.p = X.shape
        self.mu_list = [np.random.uniform(-1, 1, self.p)
                       for _ in range(self.K)]
        self.sigma_list = [np.diag([1.0]*self.p) for _ in range(
            self.K)]
        self.alphas = np.ones(self.K)/self.K

    def E_step(self):
        # 首先，我们更新每个数据点的成员权重，
        # 即 x_i 属于哪个分布
        # 我们计算每个数据点和每个分布的概率密度函数，
        # 存储在 w(i,j) 中
        pdf_list = np.zeros((self.n, self.K))
        c = (2*np.pi)**(self.p/2)
        for i in range(self.K):
            x_centered = self.X - self.mu_list[i]
            sigma_inversed = np.linalg.inv(self.sigma_list[i])
            sigma_det = np.sqrt(np.linalg.det(self.sigma_list[i]))
            for j in range(self.n):
                pdf_list[j, i] = 1.0/(c*sigma_det)*
                    np.exp(-0.5 * x_centered[j, :][None, :] @
                        sigma_inversed @ x_centered[j, :][:,
                        None])
        # 我们计算后验概率
        posterior_prob = pdf_list*self.alphas
        # 现在让我们更新成员概率
        w = posterior_prob/np.sum(posterior_prob, axis=1)[:,
            None]
        return w

    def M_step(self, w):
        # 我们根据 E 步更新的权重来更新 mu 和 sigma
        for i in range(self.K):
            self.alphas[i] = np.mean(w[:, i])
            self.mu_list[i] = np.sum(
                self.X*w[:, i][:, None], axis=0)/np.sum(w[:, i])
            x_centered = self.X - self.mu_list[i]
            self.sigma_list[i] = x_centered.transpose() @ (
                x_centered*w[:, i][:, None])/np.sum(w[:, i])

    def fit(self, maxit=100, verbose=False):
        for _ in range(maxit):
            w = self.E_step()
            self.M_step(w)
            if verbose:
                print("mu: {}".format(self.mu_list))
                print("sigma: {}".format(self.sigma_list))

    def __repr__(self):
        return "mu: {}\n, sigma: {}\n, alpha: {}\n".format(self.mu_list, self.sigma_list, self.alphas)
```

为了节省篇幅，我们在 R 中使用第三方包，而不是从头实现。

```r
> library(mixtools)
> fit = mvnormalmixEM(x_permuted, maxit = 1000, k = 2)
number of iterations= 278
> summary(fit)
summary of mvnormalmixEM object:
         comp 1    comp 2
lambda  0.669674  0.330326
mu1    -0.893166 -0.859121
mu2     1.137988  1.084453
loglik at estimate:  -3211.291
> print(fit$sigma)
[[1]]
          [,1]      [,2]
[1,] 1.1086853 0.6670415
[2,] 0.6670415 1.2275707

[[2]]
          [,1]      [,2]
[1,] 0.9821523 -0.3748227
[2,] -0.3748227  1.0194300

# 让我们也推断每个数据点的分布
```

![](img/ac70bdd6844b373e8a31c6faa680d5fc_205_0.png)

图 6.5：由高斯混合模型聚类的数据点

```r
23 z = as.integer(
24   fit$lambda[1] * dmvnorm(x_permuted, fit$mu[[1]], fit$sigma
25     [[1]]) > fit$lambda[2] *
26     dmvnorm(x_permuted, fit$mu[[2]], fit$sigma[[2]])
27 ) + 1
```

在上面的代码中，$z_i$ 代表成员概率。我们在图 6.5 中绘制了带有其簇的数据点。

#### 6.3.3 聚类

聚类是将相似对象分组在一起的任务。实际上，在上面的例子中，我们已经使用了高斯混合模型进行聚类。有许多聚类算法，其中最著名的聚类算法之一可能是 $K$-均值$^{23}$。

### 6.4 强化学习

与监督/无监督学习不同，强化学习（RL）试图学习一种用于决策的策略。AlphaGo$^{24}$ 和 OpenAI Five$^{25}$ 是现实世界中最著名的两个应用案例。有许多学习 RL 的优秀资源（例如，参见 [15]），在这个简短的章节中不可能对 RL 进行深入介绍。但我们可以通过一个具体的例子来获得初步印象。

#### 应用 - 一个简单的游戏

让我们玩一个假设的游戏，玩家需要做出一系列决策。每次决策是从 1 和 2 中选择一个数字。如果选择数字 1，下一次决策时间将在 1 个时间单位后；如果选择数字 2，下一次决策时间将在 2 个时间单位后。无论选择哪个数字，玩家都会立即获得 $1 的奖励。游戏将在 100 个时间单位后结束，目标是收集尽可能多的奖励。

这个游戏看起来非常简单，最佳策略是在每一步都选择数字 1。这个问题无法用监督或无监督学习技术来解决。这个问题的一个明显区别在于，我们没有任何训练数据可以学习。这个问题属于智能体-环境交互范式。

![](img/ac70bdd6844b373e8a31c6faa680d5fc_206_0.png)

在步骤 $t$，智能体采取一个行动，而行动 $a^{(t)}$ 反过来会对环境产生影响。因此，环境的状态从 $s^{(t)}$ 转移到 $s^{(t+1)}$，并向智能体返回一个奖励 $r^{(t+1)}$。通常，RL 的目标是选择行动，使得累积奖励 $\sum_{t=0}^{m} r^{(t+1)}$ 最大化。当 $m \to \infty$ 时，累积奖励可能无界。在这种情况下，未来的奖励可以通过 $\lambda \in [0, 1]$ 进行折扣，我们希望最大化 $\sum_{t=0}^{\infty} \lambda^t r^{(t+1)}$。在接下来的步骤中，智能体将根据收集到的信息选择下一个行动 $a^{(t+1)}$。通常，步骤 $t$ 的环境状态和奖励是随机变量。如果下一个状态和奖励的概率分布仅取决于当前的环境状态和所选择的行动，则满足马尔可夫性质，从而形成马尔可夫决策过程（MDP）。大多数 RL 研究都集中在马尔可夫决策过程（MDP）上。

随着深度学习的发展，基于深度学习的 RL 近年来取得了显著进展。已经开发了许多 DRL 算法，例如深度 Q 网络（DQN）算法，我们将在下一节中更详细地讨论。

正如我们提到的，通常 RL 中没有数据可供学习。监督学习和无监督学习都需要数据来对某些目标函数进行优化。RL 也是如此，只是方法不同。RL 也可以被视为一种基于仿真的优化方法，因为 RL 为智能体-环境交互运行仿真。

---
²² https://en.wikipedia.org/wiki/Expectation-maximization_algorithm
²³ https://en.wikipedia.org/wiki/K-means_clustering
²⁴ https://deepmind.com/research/case-studies/alphago-the-story-so-far
²⁵ https://openai.com/projects/five

网上有许多强化学习算法。在下一节中，我们将探讨DQN算法。

### 6.5 深度Q网络

为了介绍DQN，我们首先定义一个动作-价值函数 $Q_{\pi}(s, a)$ 和最优动作-价值函数 $Q_{\pi}^{*}(s, a)$。动作-价值函数定义为

$$Q_{\pi}(s, a) = E[R|s, a, \pi], \quad (6.17)$$

其中 $R$ 表示智能体从状态 $s$ 出发，采取动作 $a$，并始终遵循策略（策略）$\pi$ 所能获得的随机累积（折扣）奖励。

基于动作-价值函数的定义，最优动作-价值函数定义为

$$Q_{\pi}^{*}(s, a) = Q_{\pi}(s, a). \quad (6.18)$$

最优动作-价值函数代表了智能体从状态 $s$ 出发，采取动作 $a$ 所能获得的最优期望累积（折扣）奖励。如果我们知道精确的最优动作-价值函数，就很容易推导出最优策略 $\pi$——我们只需选择使 $Q_{\pi}^{*}(s, a)$ 最大化的动作即可。但如何获得最优动作-价值函数是关键问题。而DQN旨在通过（深度）神经网络来近似最优动作-价值函数。令 $Q(s, a; \theta)$ 表示由参数 $\theta$ 参数化的神经网络。

与原始DQN相比，双重DQN因其优势而更常用。这些神经网络的训练仍然以监督方式进行，即指定一个损失函数，并基于梯度方法更新参数。一个提高DQN性能的重要思想是经验回放，这是一个值得学习的绝妙想法，但我们在此不作介绍。

让我们看看如何在实践中进行强化学习。虽然R中有一些强化学习工具，但我推荐使用Python，因为深度学习生态系统中有许多成熟的工具。为了找到我们在上一节讨论的游戏的最优策略，我们将使用两个包，即 `gym`$^{26}$ 和 `stable_baselines`$^{27}$。`gym` 包帮助我们定义环境，而 `stable_baselines` 包包含构建DQN智能体的功能。

在 `gym` 中有一个 `Env` 类，基于它可以定义我们自己的环境类。更具体地说，我们的环境类必须有三个针对问题定制的方法，即 `__init__` 方法、`reset` 方法和 `step` 方法。`reset` 方法指定了在我们开始学习之前如何重置环境。`step` 方法指定了环境如何对动作做出反应，它应该返回下一个状态和奖励。此外，`step` 方法还应返回当前游戏是否结束。关于我们的游戏，智能体在每一步观察到的状态可以是游戏中的当前时间，奖励始终为1。如果当前环境时间大于时间范围，游戏就结束了。我们可以在以下代码片段中定义环境类。

```python
# chapter6/game_env.py
import numpy as np
from gym import Env, spaces

class GameEnv(Env):
    """
    H: the finite horizon of the game to specify
    """
    def __init__(self, H):
        self.H = H
        # there are two actions available - 0 and 1, thus we use
        # a discrete(2) space
        self.action_space = spaces.Discrete(2)
        # the observation/state has a single dimension to
        # reflect the current environment time
        self.observation_space = spaces.Box(low=np.array([0]),
                                            high=np.array([self.H]))
        self.current_time = 0.0

    def reset(self):
        self.current_time = 0.0
        return np.array([self.current_time])

    def step(self, action):
        if action == 0:
            self.current_time += 1.0
        elif action == 1:
            self.current_time += 2.0
        done = self.current_time >= self.H
        reward = 1
        info = {}
        return np.array([self.current_time]), reward, done, info
```

下面的代码展示了如何借助 **stable_baselines** 包使用DQN智能体来玩游戏。

```python
# chapter6/game_env_run.py
import numpy as np
from game_env_run import GameEnv
from stable_baselines import DQN
from stable_baselines.common.vec_env import DummyVecEnv
from stable_baselines.deepq.policies import MlpPolicy

if __name__ == "__main__":
    # the horizon of the game is 100 time units
    H = 100
    # create the instance of our game environment
    env = GameEnv(H)
    env.reset()
    # create the DQN agent with MlpPolicy which is a predefined
    # neural network and our env instance
    model = DQN(MlpPolicy, env, gamma=1.0, verbose=0)
    # let's train the model with 20000 timesteps
    model.learn(total_timesteps=20000)

    # now let's test our agent with 1000 games
    n = 1000
    env.reset()
    r, a = [], []
    for _ in range(n):
        current_r = 0.0
        obs = env.reset()
        done = False
        while not done:
            action, _ = model.predict(obs)
            obs, rewards, done, _ = env.step(action)
            current_r += rewards
            a.append(action)
        r.append(current_r)
    print("the average cumulative rewards from {0} games is {1}"
          .format(
              n, np.mean(r)))
```

运行上述代码后，我们得到以下输出。

```bash
chapter6 $python3.7 game_env_run.py
the average cumulative rewards from 1000 games is 100.0
```

在我们上面讨论的游戏中，环境没有随机性，最优策略完全不依赖于环境状态，因为它是一个用于说明工具用法的简化示例。现实世界的问题通常比这个例子复杂得多，但我们可以遵循相同的流程，即为问题定义环境，然后构建用于学习的智能体。

## 6.6 计算微分

在第6章中，我们讨论了基于梯度的优化算法，例如原始梯度下降法。我们实现了用于线性回归的梯度下降法。如果你使用过现代机器学习框架，如TensorFlow$^{28}$和PyTorch$^{29}$，你可能记得在TensorFlow中无需手动定义梯度更新步骤，框架会神奇地处理更新。这是因为这些框架实现了自动微分。

值得区分数值微分、符号微分和自动微分。符号微分$^{30}$旨在找到给定公式关于指定变量的导数。它以符号公式作为输入，也返回符号公式。例如，通过使用符号微分，我们可以将 $\partial(x^2 + y^2)/\partial x$ 简化为 $2x$。当函数的表达式/公式未知（或处于黑箱中，例如计算机程序）时，通常使用数值微分。与符号微分相比，数值微分和自动微分试图在固定点评估函数的导数。例如，我们可能想知道当 $x = x_0; y = y_0$ 时 $\partial f(x, y)/\partial x$ 的值。数值微分最基本的公式是 $\lim_{h \to 0} (f(x + h) - f(x))/h$。在实现中，这个极限可以通过将 $h$ 设置为一个非常小的值（例如 $1e-6$）来近似。自动微分也旨在找到导数的数值，但采用基于链式法则的更高效方法。然而，与数值微分不同，自动微分需要精确的函数公式/结构。此外，自动微分不需要像数值微分那样进行极限近似。在最底层，它基于符号规则评估导数。因此，自动微分部分是符号的，部分是数值的[2]。

让我们看一个如何在R和Python中进行符号微分的例子。

```R
> D(expression(x^2 + y^2), "x")
2 * x
```

```python
>>> import sympy
>>> x = sym.Symbol('x')
>>> y = sym.Symbol('y')
>>> f = x**2 + y**2
>>> sym.diff(f, x)
2*x
```

值得注意的是，在R/Python中我们还可以进行许多其他符号操作，例如符号积分。

自动微分在现代机器学习中极其重要。许多深度学习模型可以看作是函数的组合。以下面所示的双隐藏层神经网络为例。令 $x$ 表示

$^{26}$https://gym.openai.com
$^{27}$https://stable-baselines.readthedocs.io/en/master
$^{28}$https://www.tensorflow.org
$^{29}$https://pytorch.org
$^{30}$https://en.wikipedia.org/wiki/Symbolic_differentiation

## 6.7 杂项

在本章中，我们以一种较为浅显的方式探讨了机器学习。贯穿本书，我们看到了一些从零开始实现机器学习算法的例子，这主要是出于教学和演示的目的。在实际的数据科学项目中，除非需要定制现有模型甚至发明新模型，我们通常倾向于使用成熟、现成的机器学习库。在R和Python中，都有许多这样的工具可供使用。特别是，CRAN任务视图<sup>32</sup>提供了对R语言中机器学习工具的最新综述。

许多流行的机器学习工具都提供了两种语言的API。也存在一些用于Python和R互操作的工具。这些工具允许我们在Python中使用R，反之亦然，例如R中的**reticulate**<sup>33</sup>库。

值得注意的是，机器学习不仅仅关乎学习理论。它确实也是一个工程问题。

# 参考文献

- [1] Andrew R Barron. 用于S型函数叠加的通用逼近界。*IEEE信息论汇刊*，39(3):930–945，1993年。
- [2] Atılım Güneş Baydin, Barak A Pearlmutter, Alexey Andreyevich Radul, 和 Jeffrey Mark Siskind. 机器学习中的自动微分：综述。*机器学习研究杂志*，18(1):5595–5637，2017年。
- [3] Stephen Boyd 和 Lieven Vandenberghe. *凸优化*。剑桥大学出版社，2004年。
- [4] George Casella 和 Roger L Berger. *统计推断*，第2卷。Duxbury Pacific Grove, CA，2002年。
- [5] John M Chambers 等. 面向对象编程、函数式编程与R。*统计科学*，29(2):167–180，2014年。
- [6] Tianqi Chen 和 Carlos Guestrin. Xgboost：一个可扩展的树提升系统。收录于*第22届ACM SIGKDD国际知识发现与数据挖掘会议论文集*，第785–794页。ACM，2016年。
- [7] George Dantzig. *线性规划及其扩展*。普林斯顿大学出版社，2016年。
- [8] Jerome Friedman, Trevor Hastie, 和 Rob Tibshirani. glmnet：Lasso和弹性网正则化广义线性模型。*R软件包版本*，1(4)，2009年。
- [9] Jerome Friedman, Trevor Hastie, 和 Robert Tibshirani. *统计学习基础*。Springer统计学丛书，纽约，美国：第二版，2009年。
- [10] William H Greene. *计量经济学分析*。Pearson Education India，2003年。
- [11] Harold V Henderson 和 Paul F Velleman. 交互式构建多元回归模型。*生物统计学*，第391–411页，1981年。
- [12] Tomas Mikolov, Kai Chen, Greg Corrado, 和 Jeffrey Dean. 向量空间中词表示的高效估计。*arXiv预印本 arXiv:1301.3781*，2013年。
- [13] Floréal Morandat, Brandon Hill, Leo Osvald, 和 Jan Vitek. 评估R语言的设计。收录于*欧洲面向对象编程会议*，第104–131页。Springer，2012年。
- [14] Neal Parikh, Stephen Boyd, 等. 近端算法。*优化基础与趋势*，1(3):127–239，2014年。
- [15] Richard S Sutton 和 Andrew G Barto. *强化学习：导论*。MIT出版社，2018年。
- [16] Peter JM Van Laarhoven 和 Emile HL Aarts. 模拟退火。收录于*模拟退火：理论与应用*，第7–15页。Springer，1987年。

# 索引

- t检验，118
- 匿名函数，66
- 数组，15
- AUC，166
- 自动微分，200
- 基准测试，47
- 二分查找，41
- BML交通模型，52
- 自助法，114
- 广播，17
- browser()，40
- CDF，99
- 中心极限定理，112
- 闭包，202
- 聚类，195
- 多重共线性，169
- 置信区间，111
- 控制流，6
- 凸性，133
- 坐标下降，153
- Copula函数，106
- 交叉验证，163
- Cython，64
- data.frame，20
- data.table，74
- 调试，40
- 决策树，169
- 深度Q网络，197
- 分布拟合，110
- EM算法，192
- 评估策略，61
- 特征工程，169
- 特征选择，169
- 函数式编程，65
- 函数，4
- 高斯混合模型，190
- 梯度提升机，169
- 梯度下降，134
- 分组聚合，91
- 假设检验，114
- 索引，76
- 内部收益率，142
- 逆采样，102
- 连接，93
- Lasso回归，137
- 线性规划，149
- 列表，18
- 逻辑回归，146
- 对数损失，166
- MAE，165
- 映射，66
- MAPE，165
- 最大似然估计，144
- 成员可访问性，34
- 矩估计法，110
- 蒙特卡洛模拟，57
- 对象可变性，22
- NA，10
- NaN，10
- 牛顿法，153
- None，11
- NULL，10
- 数值微分，200
- numpy，15
- 面向对象编程，30
- 过拟合，163
- pandas，74
- 并行计算，57
- 参数调优，169
- PCA，188
- pdb，40
- PDF，99
- 投资组合构建，150
- QR分解，123
- 分位数，100
- 随机样本，162
- Rcpp，63
- 归约，68
- 强化学习，195
- 拒绝采样，103
- 岭回归，127
- RMSE，165
- 求根，141
- 球面采样，104
- 变量作用域，25
- 脚本，37
- 模拟退火，155
- 切片，12
- 软阈值算子，138
- SQL，71
- 随机性，153
- 监督学习，161
- 符号微分，200
- timeit，49
- 旅行商问题，155
- 类型，3
- 通用逼近，162
- 变量，3，21
- 向量，9
- 向量化，49
- XGBoost，185