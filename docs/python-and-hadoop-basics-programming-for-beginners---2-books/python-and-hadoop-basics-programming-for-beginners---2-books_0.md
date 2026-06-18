
![](img/Image00000.jpg)

# 面向初学者的 PYTHON 与 HADOOP 基础编程

J KING

## PYTHON 简介

Python 历史与版本
第一个 Python 程序
Python 变量
Python 数据类型
Python 关键字
Python 字面量
Python 运算符
Python 注释
Python If-else 语句
Python 循环
Python for 循环
Python While 循环
Python break 语句
Python continue 语句
Python 字符串
Python 元组

## HADOOP 简介

大数据
什么是 Hadoop

## HADOOP 模块

启动 HDFS
HDFS 的特性与目标
YARN
HADOOP MapReduce
MapReduce - 数据流
MapReduce API
MapReduce - 词频统计示例
MapReduce 字符计数示例
HBase
HBase 简介
HBase 读取
HBase 写入
RDBMS 与 HBase 对比
HBase 示例
Hive 简介
Hive 架构
HIVE 数据类型
Hive - 创建数据库
Hive - 删除数据库
HiveQL - 运算符
HiveQL - 函数

# 面向初学者的 PYTHON 基础编程

J KING

## PYTHON 简介

Python 是一种通用、动态、高级的解释型编程语言。它支持面向对象的编程方法来开发应用程序。学习简单易懂，并提供了丰富的高级数据结构。

Python 也是一种功能强大且用途广泛的脚本语言，易于学习，这使其在应用开发中极具吸引力。

凭借其解释型特性，Python 的语法和动态类型使其成为脚本编写和快速应用开发的理想语言。

Python 支持多种编程风格，包括面向对象、命令式、函数式或过程式风格。

Python 并非专为特定领域（如 Web 编程）而设计。这就是为什么它被称为多用途编程语言，因为它可以用于 Web、企业应用、3D CAD 等领域。

我们无需使用数据类型来声明变量，因为它是动态类型的，所以我们可以写`a=10`来将一个整数值赋给一个整型变量。

### Python 特性

Python 使开发和调试变得快速，因为 Python 的开发过程中不包含编译步骤，编辑-测试-调试的循环非常快。

与其他编程语言相比，Python 易于学习。其语法直接，与英语非常相似。不使用分号或花括号，而是通过缩进来定义代码块。它是编程初学者的推荐语言。

使用几行代码，Python 就能执行复杂的任务。一个简单的例子，你只需输入`print("Hello World")`就能运行一个 Hello World 程序。它只需要一行代码来执行，而 Java 或 C 则需要多行。

### Python 历史与版本

荷兰 CWI 研究所的 Guido Van Rossum 于 1989 年 12 月开始实现 Python。

Guido Van Rossum 于 1991 年 2 月在 alt.sources 上发布了代码（标记为版本 0.9.0）。

Python 1.0 于 1994 年发布，新增了`lambda`、`map`、`filter`和`reduce`等功能。

Python 2.0 增加了列表推导式和垃圾回收系统等新特性。

Python 3.0（也称为"Py3 K"）于 2008 年 12 月 3 日发布。它旨在修正该语言的根本性缺陷。

#### Python 版本列表

| Python 版本 | 发布日期 |
| :--- | :--- |
| Python 1.0 | 1994 年 1 月 |
| Python 1.5 | 1997 年 12 月 31 日 |
| Python 1.6 | 2000 年 9 月 5 日 |
| Python 2.0 | 2000 年 10 月 16 日 |
| Python 2.1 | 2001 年 4 月 17 日 |
| Python 2.2 | 2001 年 12 月 21 日 |
| Python 2.3 | 2003 年 7 月 29 日 |
| Python 2.4 | 2004 年 11 月 30 日 |
| Python 2.5 | 2006 年 9 月 19 日 |
| Python 2.6 | 2008 年 10 月 1 日 |
| Python 2.7 | 2010 年 7 月 3 日 |
| Python 3.0 | 2008 年 12 月 3 日 |
| Python 3.1 | 2009 年 6 月 27 日 |
| Python 3.2 | 2011 年 2 月 20 日 |
| Python 3.3 | 2012 年 9 月 29 日 |
| Python 3.4 | 2014 年 3 月 16 日 |
| Python 3.5 | 2015 年 9 月 13 日 |
| Python 3.6 | 2016 年 12 月 23 日 |
| Python 3.7 | 2018 年 6 月 27 日 |
| Python 3.8 | 2019 年 10 月 14 日 |

要下载最新的 Python 版本，请访问链接 `https://www.python.org/downloads/`

### 第一个 Python 程序

在本节中，我们将讨论 Python 的基本语法，并运行一个简单的程序在控制台打印 Hello World。

Python 为我们提供了两种运行程序的方式：

*   使用交互式解释器提示符

*   使用脚本文件



# 交互式解释器提示符

Python 使我们能够在交互式提示符下逐条执行 Python 语句。当我们需要关注 Python 程序每一行的输出时，这非常有用。

打开终端（或命令提示符），输入 `python`（如果你的系统同时安装了 Python2 和 Python3，则输入 `python3`）。它将打开以下提示符，我们可以在其中执行 Python 语句并检查其在控制台上的影响。

![](img/Image00002.jpg)

# 使用脚本文件

解释器提示符擅长运行单个代码语句。我们不可能随时在终端上编写代码。我们的代码必须写入一个文件，以便稍后执行。为此，请打开一个记事本编辑器，创建一个名为 `first.py` 的文件（Python 使用 `.py` 扩展名），并将以下代码写入其中。

```python
print ("hello world" ); #here, we have used print() function to print the message on the console.
```

在终端上运行以下命令：

```bash
$ python3 first.py
```

![](img/Image00003.jpg)

# Python 变量

变量是用于引用内存位置的名称。也称为标识符，用于保存值。

在 Python 中，我们不需要指定变量类型，因为 Python 是一种动态类型语言，它足够智能，可以自动推断变量的类型。

变量名可以是字母和数字的组合，但必须以字母或下划线开头。建议使用小写字母作为变量名。`Rahul` 和 `rahul` 是两个不同的变量。

## 标识符命名

变量是标识符的一个例子。为了识别程序中使用的字面量，使用了标识符。标识符的命名规则如下。

- 变量必须以字母或下划线（`_`）作为第一个字符。
- 除第一个字符外，所有字符可以是小写字母（`a-z`）、大写字母（`A-Z`）、下划线或数字（`0-9`）。
- 标识符的名称不得包含任何空格或任何特殊字符（`!`、`@`、`#`、`%`、`^`、`&`、`*`）。
- 标识符的名称不得与语言中设置的任何关键字相似。
- 标识符名称区分大小写；例如，`my name` 和 `MyName` 是不同的。

## 声明变量和赋值

Python 不要求我们在应用程序中使用变量之前先声明它。它允许我们在需要时创建变量。

在 Python 中，我们不需要显式声明变量。当我们给变量赋值时，该变量会自动声明。

等号运算符（`=`）用于给变量赋值。

## 对象引用

当我们声明一个变量时，有必要了解 Python 解释器的工作原理。处理变量的过程与许多其他编程语言略有不同。

Python 是一种高度面向对象的编程语言；因此，每个数据项都属于特定的类类型。考虑下面的例子。

```python
print("John" )
```

输出

```
John
```

Python 中的对象创建一个整数并将其显示到控制台。我们在前面的 print 语句中创建了一个字符串对象。让我们使用 Python 的内置 `type()` 函数检查其类型。

```python
type("John" )
```

输出

```
<class 'str'>
```

## 对象标识

在 Python 中，每个创建的对象都有一个唯一的标识符。Python 确保没有两个对象会拥有相同的标识符。内置的 `id()` 函数用于获取对象的标识符。考虑下面的例子。

```python
a = 50
b = a
print(id(a))
print(id(b))
# Reassigned variable a
a = 500
print(id(a))
```

输出：

```
140734982691168
140734982691168
2822056960944
```

我们赋值 `b = a`，`a` 和 `b` 指向同一个对象。当我们用 `id()` 函数检查时，返回了相同的数字。我们重新赋值 `a` 为 `500`；然后引用了新的对象标识符。

## 变量名

我们已经讨论了如何声明有效的变量。变量名可以是大写、小写（`A` 到 `Z`，`a` 到 `z`）、数字（`0`-`9`）和下划线（`_`）。考虑以下有效变量名的示例。

```python
name = "Devansh"
age = 20
marks = 80.50
print(name)
print(age)
print(marks)
```

输出

```
Devansh
20
80.5
```

考虑以下示例：

```python
name = "A"
Name = "B"
naMe = "C"
NAME = "D"
n_a_m_e = "E"
_name = "F"
name_ = "G"
_name_ = "H"
na56me = "I"
print(name,Name,naMe,NAME,n_a_m_e, NAME, n_a_m_e, _name, name_,_name, na56me)
```

输出

```
A B C D E D E F G F I
```

在上面的例子中，我们声明了一些有效的变量名，如 `name`、`Name` 等。但不推荐这样做，因为当我们尝试阅读代码时可能会造成混淆。为了使代码更具可读性，变量名应该是描述性的。

## 多重赋值

在单个语句中，也称为多重赋值，Python 允许我们将一个值赋给多个变量。

多重赋值可以通过两种方式应用：将一个值赋给多个变量，或将多个值赋给多个变量。考虑下面的例子。

### 将单个值赋给多个变量

```python
x=y=z= 50
print(x)
print(y)
print(z)
```

输出

```
50
50
50
```

### 将多个值赋给多个变量

```python
a,b,c= 5 , 10 , 15
print a
print b
print c
```

输出

```
5
10
15
```

# Python 数据类型

变量可以保存值，每个值都有一个数据类型。Python 是一种动态类型语言；因此，在声明时，我们不需要定义变量的类型。解释器会隐式地将值绑定到其类型。

```python
a = 5
```

变量 `a` 保存整数值五，我们没有定义它的类型。Python 解释器会自动将变量解释为整数类型。

Python 允许我们检查程序使用的是什么类型的变量。Python 提供了 `type()` 函数，该函数返回传递变量的类型。

考虑下面的例子来定义各种数据类型的值并检查它们的类型。

```python
a=10
b= "Hi Python"
c = 10.5
print (type(a))
print (type(b))
print (type(c))
```

输出

```
<type 'int'>
<type 'str'>
<type 'float'>
```

## 标准数据类型

一个变量可以保存各种各样的值。例如，一个人的姓名必须存储为字符串，而其 ID 必须存储为整数。

Python 为每种数据类型提供了不同的标准数据类型，这些类型定义了存储方法。以下是 Python 中定义的数据类型。

1.  数字
2.  序列类型
3.  布尔值
4.  集合
5.  字典



# 数字

数字类型用于存储数值。整数、浮点数和复数都属于 Python 数字数据类型。Python 提供了`type()`函数来了解变量的数据类型。同样，函数`isinstance()`用于检查对象是否属于某个特定类。

当变量被赋予一个数值时，Python 会创建数字对象。例如：

```python
a = 5
print("The type of a", type(a))

b = 40.5
print("The type of b", type(b))

c = 1+3j
print("The type of c", type(c))

print("c is a complex number", isinstance(1+3j, complex))
```

输出

```
The type of a <class 'int'>
The type of b <class 'float'>
The type of c <class 'complex'>
c is complex number: True
```

# 序列类型

## 字符串

用引号括起来的字符序列可以定义为字符串。在 Python 中，我们可以使用单引号、双引号或三引号来定义字符串。

Python 的字符串处理是一项简单的任务，因为 Python 提供了内置函数和运算符来执行字符串操作。

在字符串处理中，运算符`+`用于连接两个字符串，例如`"hello" + " python"`操作返回`"hello python"`。

下面的示例说明了 Python 字符串。

## 示例 1

```python
str = "string using double quotes"
print(str)

s = '''A multiline string'''
print(s)
```

输出

```
string using double quotes
A multiline string
```

## 示例 2

```python
str1 = 'hello learnpython'  # string str1
str2 = ' how are you'  # string str2

print(str1[0:2])  # printing first two character using slice operator
print(str1[4])  # printing 4th character of the string
print(str1*2)  # printing the string twice
print(str1 + str2)  # printing the concatenation of str1 and str2
```

输出

```
he
o
hello learnpythonhello learnpython
hello learnpython how are you
```

## 列表

Python 列表类似于 C 语言的数组。但是，列表可以包含各种类型的数据。列表中的项用逗号(`,`)分隔，并放在方括号`[]`内。

要访问列表数据，我们可以使用切片`[:]`运算符。连接运算符(`+`)和重复运算符(`*`)对列表的操作方式与对字符串的操作方式相同。

## 示例

```python
list1 = [1, "hi", "Python", 2]

# Checking type of given list
print(type(list1))

# Printing the list1
print(list1)

# List slicing
print(list1[3:])

# List slicing
print(list1[0:2])

# List Concatenation using + operator
print(list1 + list1)

# List repetation using * operator
print(list1 * 3)
```

输出

```
[1, 'hi', 'Python', 2]
[2]
[1, 'hi']
[1, 'hi', 'Python', 2, 1, 'hi', 'Python', 2]
[1, 'hi', 'Python', 2, 1, 'hi', 'Python', 2, 1, 'hi', 'Python', 2]
```

## 元组

在许多方面，元组与列表相似。像列表一样，元组也包含各种数据类型的项集合。元组项用逗号(`,`)分隔，并放在圆括号`()`内。

元组是一种只读的数据结构，因为我们不能更改元组项的大小和值。

## 示例

```python
tup = ("hi", "Python", 2)

# Checking type of tup
print(type(tup))

# Printing the tuple
print(tup)

# Tuple slicing
print(tup[1:])

print(tup[0:1])

# Tuple concatenation using + operator
print(tup + tup)

# Tuple repatation using * operator
print(tup * 3)

# Adding value to tup. It will throw an error.
t[2] = "hi"
```

输出

```
<class 'tuple'>
('hi', 'Python', 2)
('Python', 2)
('hi',)
('hi', 'Python', 2, 'hi', 'Python', 2)
('hi', 'Python', 2, 'hi', 'Python', 2, 'hi', 'Python', 2)
Traceback (most recent call last):
  File "main.py", line 14, in <module>
    t[2] = "hi";
TypeError: 'tuple' object does not support item assignment
```

## 字典

字典是一个无序的键值对集合。它类似于关联数组或哈希表，其中每个键对应一个特定的值。键可以是任何原始数据类型，而值可以是任意的 Python 对象。

字典项用逗号(`,`)分隔，并包含在花括号`{}`内。

## 示例

```python
d = {1: 'Jimmy', 2: 'Alex', 3: 'john', 4: 'mike'}

# Printing dictionary
print(d)

# Accesing value using keys
print("1st name is " + d[1])
print("2nd name is " + d[4])

print(d.keys())
print(d.values())
```

输出

```
1st name is Jimmy
2nd name is mike
{1: 'Jimmy', 2: 'Alex', 3: 'john', 4: 'mike'}
dict_keys([1, 2, 3, 4])
dict_values(['Jimmy', 'Alex', 'john', 'mike'])
```

## 布尔值

布尔类型提供两个内置值：`True`和`False`。这些值用于判断给定语句的真假。`bool`类表示布尔类型。`True`可以用任何非零值或`'T'`表示，而`0`或`'F'`可以表示`False`。

## 示例

```python
# Python program to check the boolean type
print(type(True))
print(type(False))
print(false)
```

输出

```
<class 'bool'>
<class 'bool'>
NameError: name 'false' is not defined
```

## 集合

Python 集合是无序的数据类型集合。它是可迭代的、可变的（创建后可以更改），并且包含唯一的元素。在集合中，元素的顺序是未定义的；可能会返回元素顺序改变后的结果。集合可以使用内置函数`set()`创建，或者通过花括号传递元素序列并用逗号分隔来创建。它可以包含不同的值。

## 示例

```python
# Creating Empty set
set1 = set()
set2 = {'James', 2, 3, 'Python'}

# Printing Set value
print(set2)

# Adding element to the set
set2.add(10)
print(set2)

# Removing element from the set
set2.remove(2)
print(set2)
```

输出

```
{3, 'Python', 'James', 2}
{'Python', 'James', 3, 2, 10}
{'Python', 'James', 3, 10}
```

# Python 关键字

Python 关键字是特殊的、保留的单词，它们向编译器/解释器传达特殊含义。每个关键字都有特定的含义和特定的操作。你不能将这些关键字用作变量名。以下是 Python 关键字列表。

| `True` | `False` | `None` | `and` | `as` |
| --- | --- | --- | --- | --- |
| `assert` | `def` | `class` | `continue` | `break` |
| `else` | `finally` | `elif` | `del` | `except` |
| `global` | `for` | `if` | `from` | `import` |
| `raise` | `try` | `or` | `return` | `pass` |
| `nonlocal` | `in` | `not` | `is` | `lambda` |



# Python 关键字与字面量

## Assert
`assert` 关键字在 Python 中用作调试工具。代码会被检查是否正确。如果发现任何错误，它会引发 `AssertionError` 并打印错误消息。

**示例**
```python
a = 10
b = 0
print('a is dividing by Zero')
assert b != 0
print(a / b)
```

**输出**
```
a is dividing by Zero
Runtime Exception:
Traceback (most recent call last):
  File "/home/40545678b342ce3b70beb1224bed345f.py", line 4, in
    assert b != 0, "Divide by 0 error"
AssertionError: Divide by 0 error
```

## def
`def` 关键字在 Python 中用于声明函数。

```python
def my_func(a, b):
    c = a + b
    print(c)

my_func(10, 20)
```

**输出**
```
30
```

## Class
在 Python 中，`class` 用于表示类。类是对象的蓝图，是变量和方法的集合。

```python
class Myclass:
    # Variables……..
    def function_name(self):
        # statements………
        pass
```

## continue
`continue` 用于停止当前迭代的执行。

```python
a = 0
while a < 4:
    a += 1
    if a == 2:
        continue
    print(a)
```

**输出**
```
1
3
4
```

## break
`break` 用于终止循环的执行，并将控制权转移到循环的末尾。

```python
for i in range(5):
    if (i == 3):
        break
    print(i)
print("End of execution")
```

**输出**
```
0
1
2
End of execution
```

## elif
`elif` 关键字用于检查多个条件。如果前一个条件为假，则继续检查，直到找到为真的条件。

```python
marks = int(input("Enter the marks:"))
if (marks >= 90):
    print("Excellent")
elif (marks < 90 and marks >= 75):
    print("Very Good")
elif (marks < 75 and marks >= 60):
    print("Good")
else:
    print("Average")
```

## Python 字面量
Python 字面量可以定义为常量或变量中的数据。Python 支持以下字面量：

### 1. 字符串字面量
可以通过将文本括在引号中来形成字符串字面量。可以使用单引号和双引号。

**示例**
`"Aman"`, `'12345'`

**字符串类型**
Python 支持两种类型的字符串：

**a. 单行字符串**
在单行中结束的字符串称为单行字符串。

**示例**
```python
text1 = 'hello'
```

**b. 多行字符串**
在多行中编写的文本称为多行字符串。可以通过两种方式形成多行字符串：

1. 在每行末尾添加反斜杠。

**示例**
```python
text1 = 'hello\
    user'
print(text1)
```

2. 使用三引号。

**示例**
```python
str2 = '''welcome
    to
    SSSIT'''
print(str2)
```

**输出**
```
welcome
to
SSSIT
```

### 2. 数字字面量
数字字面量是不可变的。

**示例 - 数字字面量**
```python
x = 0b10100  # 二进制字面量
y = 100      # 十进制字面量
z = 0o215    # 八进制字面量
u = 0x12d    # 十六进制字面量

# 浮点字面量
float_1 = 100.5
float_2 = 1.5e2

# 复数字面量
a = 5 + 3.14j

print(x, y, z, u)
print(float_1, float_2)
print(a, a.imag, a.real)
```

**输出**
```
20 100 141 301
100.5 150.0
(5+3.14j) 3.14 5.0
```

### 3. 布尔字面量
布尔字面量可以是 `True` 或 `False`。

**示例 - 布尔字面量**
```python
x = (1 == True)
y = (2 == False)
z = (3 == True)
a = True + 10
b = False + 10

print("x is", x)
print("y is", y)
print("z is", z)
print("a:", a)
print("b:", b)
```

**输出**
```
x is True
y is False
z is False
a: 11
b: 10
```

### 4. 特殊字面量
Python 有一个特殊字面量，即 `None`。`None` 用于表示字段未在字段内生成，也用于在 Python 中结束列表。

**示例 - 特殊字面量**
```python
val1 = 10
val2 = None
print(val1)
print(val2)
```

**输出**
```
10
None
```

### 5. 字面量集合
Python 提供了四种类型的字面量集合：列表字面量、元组字面量、字典字面量和集合字面量。

**列表**
列表包含不同类型的数据项。列表也是可变的，即可修改的。

**示例 - 列表字面量**
```python
list = ['John', 678, 20.4, 'Peter']
list1 = [456, 'Andrew']
print(list)
print(list + list1)
```

**输出**
```
['John', 678, 20.4, 'Peter']
['John', 678, 20.4, 'Peter', 456, 'Andrew']
```

**字典**
Python 字典以键值对的形式存储数据。它用花括号 `{}` 括起来，逗号 `,` 分隔每一对。

**示例**
```python
dict = {'name': 'Pater', 'Age': 18, 'Roll_nu': 101}
print(dict)
```

**输出**
```
{'name': 'Pater', 'Age': 18, 'Roll_nu': 101}
```

**元组**
Python 元组是不同类型数据的集合。它是不可变的，这意味着在开发后不能更改。

**示例**
```python
tup = (10, 20, "Dev", [2, 3, 4])
print(tup)
```

**输出**
```
(10, 20, 'Dev', [2, 3, 4])
```

**集合**
Python 集合是无序数据集的集合。它用 `{}` 括起来。

**示例 - 集合字面量**
```python
set = {'apple', 'grapes', 'guava', 'papaya'}
print(set)
```

**输出**
```
{'guava', 'apple', 'papaya', 'grapes'}
```

## Python 运算符
运算符可以描述为负责两个操作数之间特定操作的符号。运算符是特定编程语言构建逻辑的系统基础。Python 提供了一系列运算符，描述如下：

*   算术运算符
*   比较运算符
*   赋值运算符
*   逻辑运算符
*   位运算符
*   成员运算符
*   身份运算符

## 算术运算符

| 运算符 | 描述 |
| :--- | :--- |
| `+` (加法) | 用于将两个操作数相加。例如，如果 `a = 20`, `b = 10` => `a + b = 30` |
| `-` (减法) | 用于从第一个操作数中减去第二个操作数。如果第一个操作数小于第二个操作数，则结果为负值。例如，如果 `a = 20`, `b = 10` => `a - b = 10` |
| `/` (除法) | 返回第一个操作数除以第二个操作数后的商。例如，如果 `a = 20`, `b = 10` => `a / b = 2.0` |
| `*` (乘法) | 用于将一个操作数与另一个操作数相乘。例如，如果 `a = 20`, `b = 10` => `a * b = 200` |
| `%` (取模) | 返回第一个操作数除以第二个操作数后的余数。例如，如果 `a = 20`, `b = 10` => `a % b = 0` |
| `**` (幂) | 这是一个幂运算符，用于计算第一个操作数的第二个操作数次幂。 |
| `//` (整除) | 返回两个操作数相除后商的整数值。 |

### 比较运算符
比较运算符用于评估两个操作数的值，并相应地返回布尔值 `True` 或 `False`。

| 运算符 | 描述 |
| :--- | :--- |
| `==` | 如果两个操作数的值相等，则条件为真。 |
| `!=` | 如果两个操作数的值不相等，则条件为真。 |
| `<=` | 如果第一个操作数小于或等于第二个操作数，则条件为真。 |
| `>=` | 如果第一个操作数大于或等于第二个操作数，则条件为真。 |
| `>` | 如果第一个操作数大于第二个操作数，则条件为真。 |
| `<` | 如果第一个操作数小于第二个操作数，则条件为真。 |

### 赋值运算符
赋值运算符用于将左操作数的值设置为右表达式的值。

| 运算符 | 描述 |
| :--- | :--- |
| `=` | 将右表达式的值赋给左操作数。 |
| `+=` | 将左操作数的值增加右操作数的值，并将修改后的值赋回左操作数。例如，如果 `a = 10`, `b = 20` => `a += b` 等同于 `a = a + b`，因此 `a = 30`。 |
| `-=` | 将左操作数的值减少右操作数的值，并将修改后的值赋回左操作数。例如，如果 `a = 20`, `b = 10` => `a -= b` 等同于 `a = a - b`，因此 `a = 10`。 |
| `*=` | 将左操作数的值乘以右操作数的值，并将修改后的值赋回左操作数。例如，如果 `a = 10`, `b = 20` => `a *= b` 等同于 `a = a * b`，因此 `a = 200`。 |
| `%=` | 将左操作数的值除以右操作数的值，并将余数赋回左操作数。例如，如果 `a = 20`, `b = 10` => `a %= b` 等同于 `a = a % b`，因此 `a = 0`。 |



# 位运算符

位运算符对两个操作数的值逐位进行操作。请看下面的示例。

如果 `a = 7`   `b = 6`     那么，二进制 (`a`) = `0111`    二进制 (`b`) = `0011`    因此，`a & b = 0011`    `a | b = 0111`    `a ^ b = 0100`    `~ a = 1000`

| 运算符 | 描述 |
| --- | --- |
| `&` (按位与) | 如果两个操作数在相同位置的位都是 1，则将 1 复制到结果中。否则，复制 0。 |
| `&#124;` (按位或) | 如果两个位都是 0，则结果位为 0；否则，结果位为 1。 |
| `^` (按位异或) | 如果两个位不同，则结果位为 1；否则，结果位为 0。 |
| `~` (取反) | 它计算操作数每一位的取反，即，如果位是 0，结果位将是 1，反之亦然。 |
| `<<` (左移) | 左操作数的值根据右操作数指定的位数向左移动。 |
| `>>` (右移) | 左操作数根据右操作数指定的位数向右移动。 |

# 逻辑运算符

逻辑运算符主要用于表达式求值时的决策。Python 支持以下逻辑运算符。

| 运算符 | 描述 |
| --- | --- |
| `and` | 如果两个表达式都为真，则条件为真。如果 `a` 和 `b` 是两个表达式，`a → true`, `b → true` => `a and b → true`。 |
| `or` | 如果其中一个表达式为真，则条件为真。如果 `a` 和 `b` 是两个表达式，`a → true`, `b → false` => `a or b → true`。 |
| `not` | 如果表达式 `a` 为真，则 `not (a)` 将为假，反之亦然。 |

# 成员运算符

在 Python 数据结构中，Python 成员运算符用于验证值的成员资格。如果数据结构中存在该值，则结果为真，否则为假。

| 运算符 | 描述 |
| --- | --- |
| `in` | 如果在第二个操作数（列表、元组或字典）中找到第一个操作数，则计算结果为真。 |
| `not in` | 如果在第二个操作数（列表、元组或字典）中未找到第一个操作数，则计算结果为真。 |

# 身份运算符

| 运算符 | 描述 |
| --- | --- |
| `is` | 如果两侧的引用指向同一个对象，则计算结果为真。 |
| `is not` | 如果两侧的引用不指向同一个对象，则计算结果为真。 |

# 运算符优先级

了解运算符的优先级很重要，因为它有助于确定哪个运算符将首先被计算。Python 中的运算符优先级表如下所示。

# Python 注释

Python 注释是程序员非常重要的工具。通常，注释用于解释代码。无论其定义是否清晰，我们都能快速理解其含义。聪明的程序员必须使用注释，如果将来有人希望更改代码或添加新模块；这样可以快速完成。

在语句或代码的开头，我们使用井号 (`#`) 在代码中添加注释。

## 示例

```
# 这是打印语句
print("Hello Python")
```

这里我们使用了井号 (`#`) 来编写关于打印语句的注释。它不会影响我们的打印语句。

## 多行 Python 注释

要应用多行 Python 注释，我们需要在每行代码的开头使用井号 (`#`)。请看下面的示例。

```
# 注释的第一行
# 注释的第二行
# 注释的第三行
```

## 示例

```
# 变量 a 保存值 5
# 变量 b 保存值 10
# 变量 c 保存 a 和 b 的和
# 打印结果
a = 5
b = 10
c = a+b
print ("The sum is:" , c)
```

### 输出

```
The sum is: 15
```

上面的代码非常清晰，即使是绝对的初学者也能看到每行代码下发生了什么。这就是它的优势。

## 文档字符串 Python 注释

文档字符串上的注释主要用于模块、函数、类或方法。在后续教程中，我们将阐明类/过程。

## 示例

```
def intro():
  """此函数打印 Hello Joseph"""
  print ( "Hi Joseph" )

intro()
```

### 输出

```
Hello Joseph
```

# Python If-else 语句

几乎所有编程语言的决策方面都是最重要的。顾名思义，决策使我们能够为给定的决策运行特定的代码块。这里对指定条件的合法性做出结论。决策的基础是条件检查。

在 Python 中，使用以下子句进行选择。

| 语句 | 描述 |
| --- | --- |
| If 语句 | If 语句用于测试特定条件。如果条件为真，将执行一个代码块（if 块）。 |
| If - else 语句 | If-else 语句与 if 语句相同，只是它还包括了条件为假时要验证的代码块。如果 if 语句中提供的条件为假，则执行另一个语句。 |
| 嵌套 if 语句 | 嵌套 if 语句使我们能够在外部 if 语句内部使用 if ? else 语句。 |



# Python 中的缩进

为了编程的便利性和实现简洁性，Python 不需要使用括号来表示块级代码。在 Python 中，他们使用缩进来声明一行。如果两个语句处于相同的缩进级别，那么它们属于同一个代码块。

通常，缩进语句使用四个空格，这是 Python 缩进的标准数量。缩进是 Python 语言中最常用的方面，因为它定义了代码块。所有属于同一块的语句都应处于相同的缩进级别。我们将看到在 Python 决策和其他操作中实际缩进是如何发生的。

## if 语句

if 语句用于测试特定条件，并在条件为真时执行一段代码块。

![](img/Image00004.jpg)

## 语法

```
if expression:
    statement
```

## 示例 1

```
num = int(input( "enter the number?" ))
if num%2 == 0:
    print ( "Number is even" )
```

### 输出

```
enter the number?
10
Number is even
```

### 示例 2：打印三个数中最大值的程序。

```
a = int(input( "Enter a? " ));
b = int(input( "Enter b? " ));
c = int(input( "Enter c? " ));
if a>b and a>c:
    print ( "a is largest" );
if b>a and b>c:
    print ( "b is largest" );
if c>a and c>b:
    print ( "c is largest" );
```

### 输出

```
Enter a? 100
Enter b? 120
Enter c? 130
c is largest
```

## if-else 语句

if-else 语句在 if 语句的基础上提供了另一个代码块，该代码块在条件为假时执行。如果条件为真，则执行 if 代码块；否则，执行 else 代码块。

![](img/Image00005.jpg)

## 语法

```
if condition:
    #block of statements
else :
    #another block of statements (else-block)
```

### 示例 1：检查一个人是否有资格投票的程序。

```
age = int (input( "Enter your age? " ))
if age>=18:
    print ( "You are eligible to vote !!" );
else :
    print ( "Sorry! you have to wait !!" );
```

### 输出

```
Enter your age? 90
You are eligible to vote !!
```

### 示例 2：检查一个数字是偶数还是奇数的程序。

```
num = int(input( "enter the number?" ))
if num%2 == 0:
    print ( "Number is even..." )
else :
    print ( "Number is odd..." )
```

### 输出

```
enter the number?
10
Number is even
```

## elif 语句

elif 语句帮助测试不同的条件，并根据其真假状态执行相应的语句集。根据我们的需求，我们可以在程序中包含任意数量的 elif 语句。elif 语句的功能类似于 C 语言中的 if-else-if 梯形语句。

elif 声明的语法如下。

```
if expression 1:
    # block of statements
elif expression 2:
    # block of statements
elif expression 3:
    # block of statements
else :
    # block of statements
```

![](img/Image00006.jpg)

## 示例

```
number = int(input( "Enter the number?" ))
if number==10:
    print ( "number is equals to 10" )
elif number==50:
    print ( "number is equal to 50" );
elif number==100:
    print ( "number is equal to 100" );
else :
    print ( "number is not equal to 10, 50 or 100" );
```

### 输出

```
Enter the number?
15
number is not equal to 10, 50 or 100
```

## 示例 2

```
marks = int(input( "Enter the marks? " ))
if marks > 85 and marks <= 100:
    print ( "Congrats ! you scored grade A ..." )
elif marks > 60 and marks <= 85:
    print ( "You scored grade B + ..." )
elif marks > 40 and marks <= 60:
    print ( "You scored grade B ..." )
elif (marks > 30 and marks <= 40):
    print ( "You scored grade C ..." )
else:
    print ( "Sorry you are fail ?" )
```

## Python 循环

例如，用每种编程语言编写的程序的流程都是顺序的。有时，我们可能需要改变程序的流程。你可能需要重复执行某段特定代码很多次。编程语言为此提供了各种类型的循环，它们能够重复执行某段特定代码若干次。请参考下图理解循环语句的工作原理。

![](img/Image00007.jpg)

### 为什么使用循环

循环将复杂的问题简化。它允许我们改变程序流程，从而可以将相同的代码重复执行有限次数，而不是一遍又一遍地编写相同的代码。例如，如果我们需要打印前 10 个自然数，我们可以在一个循环中打印，该循环运行 10 次迭代，而不是使用 print 语句打印 10 次。

### 循环的优势

1.  它提供了代码的可重用性。
2.  使用循环，我们不必一遍又一遍地编写相同的代码。
3.  我们可以使用循环遍历数据结构（数组或链表）的元素。

| 循环语句 | 描述 |
| --- | --- |
| for 循环 | 当我们需要执行某部分代码直到条件满足时，使用 for 循环。for 循环也称为预测试循环。如果提前指定了迭代次数，使用 for 循环会更容易。 |
| while 循环 | 当我们事先不知道迭代次数时，会使用 while 循环。在 while 循环中，代码块会一直执行，直到 while 循环中指定的条件得到满足。它也被称为预测试循环。 |
| do-while 循环 | do-while 循环会持续执行，直到给定条件满足。它也称为后测试循环。当需要至少执行一次循环时使用（主要是菜单驱动程序）。 |



# Python for 循环

在 Python 中，`for` 循环常用于迭代语句或程序的一部分。它也用于遍历数据结构，如列表、元组或字典。

Python 中 for 循环的语法如下。

```
for iterating_var in sequence:
    statement(s)
```

For 循环流程图
![](img/Image00008.jpg)

## 使用序列的 for 循环

### 示例-1：使用 for 循环迭代字符串

```python
str = "Python"
for i in str:
    print (i)
```

输出

```
P
y
t
h
o
n
```

### 示例-2：打印给定数字乘法表的程序

```python
list = [1,2,3,4,5,6,7,8,9,10]
n = 5
for i in list:
    c = n*i
    print (c)
```

输出

```
5
10
15
20
25
30
35
40
45
50
```

### 示例-4：打印给定列表总和的程序

```python
list = [10,30,23,43,65,12]
sum = 0
for i in list:
    sum = sum+i
    print ( "The sum is:" ,sum)
```

输出：

```
The sum is: 183
```

## Python 中的嵌套 for 循环

Python 允许我们在一个 `for` 循环内部嵌套任意数量的 `for` 循环。对于外层循环的每次迭代，内层循环会执行 n 次。语法如下。

```
for iterating_var1 in sequence:   #outer loop
    for iterating_var2 in sequence:   #inner loop
        #block of statements
    #Other statements
```

### 示例-1：嵌套 for 循环

```python
# User input for number of rows
rows = int(input("Enter the rows:" ))

# Outer loop will print number of rows
for i in range(0,rows+1):
    # Inner loop will print number of Astrisk
    for j in range(i):
        print ("*" ,end = '' )
    print ()
```

输出：

```
Enter the rows:5
*
**
***
****
*****
******
```

### 示例-2：数字金字塔程序

```python
rows = int(input( "Enter the rows" ))
for i in range(0,rows+1):
    for j in range(i):
        print (i,end = '' )
    print ()
```

输出：

```
1
22
333
4444
55555
```

## 在 for 循环中使用 else 语句

与 C、C++ 或 Java 等其他语言不同，Python 允许在循环中使用 else 语句，该语句仅在所有迭代完成后执行。

## 示例 1

```python
for i in range ( 0 , 5 ):
    print (i)
else :
    print ( "for loop completely exhausted, since there is no break. " )
```

输出：

```
0
1
2
3
4
for loop completely exhausted, since there is no break.
```

## 示例 2

```python
for i in range ( 0 , 5 ):
    print (i)
    break ;
else :
    print ( "for loop is exhausted " );
    print ( "The loop is broken due to break statement...came out of the loop " )
```

输出：

```
0
```

# Python While 循环

Python 的 `while` 循环允许执行代码的一部分，直到给定条件返回 false。它也被称为预测试循环。

如果我们不知道迭代次数，那么使用 `while` 循环是最有效的。

语法如下

```
while expression:
    statements
```

![](img/Image00009.jpg)

### 示例-1：使用 while 循环打印 1 到 10 的程序

```python
i= 1
#The while loop will iterate until condition becomes false .
While(i<= 10 ):
    print(i)
    i=i+ 1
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
8
9
10
```

### 示例-2：打印给定数字乘法表的程序。

```python
i= 1
number= 0
b= 9
number = int (input( "Enter the number:" ))
while i<= 10 :
    print( "%d X %d = %d \n" %(number,i,number*i))
    i = i+ 1
```

输出：

```
Enter the number:10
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

## 无限 while 循环

如果 `while` 循环中给出的条件永远不会变为 false，那么 `while` 循环将永远不会结束，并变成无限 while 循环。

`while` 循环中的任何非零值都意味着一个始终有效的状态，而 null 则意味着一个始终为 false 的状态。如果我们希望系统在循环中连续运行而不中断，这种方法很有用。

## 示例 1

```python
while ( 1 ):
    print ( "Hi! we are inside the infinite while loop " )
```

输出：

```
Hi! we are inside the infinite while loop
Hi! we are inside the infinite while loop
...
```

## 示例 2

```python
var = 1
while (var != 2 ):
    i = int (input ( "Enter the number: " ))
    print ( "Entered value is %d " %(i))
```

输出：

```
Enter the number:10
Entered value is 10
Enter the number:10
Entered value is 10
Enter the number:10
Entered value is 10
...
```

## 在 while 循环中使用 else

Python 也允许在 `while` 序列中使用 else 语句。当 `while` 声明中给出的条件为 false 时，`else` 块将被执行。与 `for` 循环一样，如果 `break` 语句中断了 `while` 循环，则 `else` 块将不会被执行，而 `else` 块之后的语句将被执行。请参见下面的场景。

## 示例 1

```python
i = 1
while (i<= 5 ):
    print(i)
    i=i + 1
else :
    print ( "The while loop exhausted " )
```

## 示例 2

```python
i = 1
while (i<= 5 ):
    print(i)
    i=i + 1
    if (i== 3 ):
        break
else :
    print ( "The while loop exhausted " )
```

当上面的代码中遇到 `break` 语句时，`while` 循环停止执行并跳过 `else` 语句。

### 示例-3 打印给定范围内斐波那契数的程序

```python
terms = int (input ( "Enter the terms " ))
# first two intial terms
a = 0
b = 1
count = 0
# check if the number of terms is Zero or negative
if (terms <= 0 ):
    print ( "Please enter a valid integer " )
elif (terms == 1 ):
    print ( "Fibonacci sequence upto " ,limit , ": " )
    print(a)
else :
    print ( "Fibonacci sequence: " )
    while (count < terms) :
        print(a, end = ' ' )
        c = a + b
        # updateing values
        a = b
        b = c
        count += 1
```

输出：

```
Enter the terms 10
Fibonacci sequence:
0 1 1 2 3 5 8 13 21 34
```

# Python break 语句

`break` 是一个 Python 关键字，用于将程序控制从循环中移出。`break` 语句会逐个中断循环，即在嵌套循环的情况下，它首先中断内层循环，然后继续到外层循环。换句话说，我们可以说 `break` 用于中止程序的当前执行，控制权将转移到下一行。

`break` 通常用于给定条件要求我们中断循环的情况。

## 语法

```
#loop statements
    break ;
```

## 示例 1

```python
list =[1,2,3,4]
count = 1;
for i in list:
    if i == 4:
        print ( "item matched" )
        count = count + 1;
        break
    print ( "found at" ,count, "location" );
```

输出：

```
item matched
found at 2 location
```

## 示例 2

```python
str = "python"
for i in str:
    if i == 'o' :
        break
    print (i);
```

输出：

```
p
y
t
h
```

### 示例 3：while 循环中的 break 语句

```python
i = 0 ;
while 1 :
    print (i , " " ,end=""),
    i=i + 1 ;
    if i == 1 0 :
        break ;
    print ( "came out of while loop " );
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
8
9
came out of while loop
```

### 示例 4

```python
n = 2
while 1 :
    i = 1 ;
    while i<= 1 0 :
        print ( "%d X %d = %d\n " %(n,i,n*i));
        i = i + 1 ;
    choice = int(input ( "Do you want to continue printing the table, press 0 for no? " ))
    if choice == 0 :
        break ;
    n=n + 1
```

输出

```
2 X 1 = 2
2 X 2 = 4
2 X 3 = 6
2 X 4 = 8
2 X 5 = 10
2 X 6 = 12
2 X 7 = 14
2 X 8 = 16
2 X 9 = 18
2 X 10 = 20
Do you want to continue printing the table, press 0 for no?
```

# Python continue 语句

Python 中的 `continue` 语句用于将程序控制带到循环的开始。`continue` 语句会跳过循环内剩余的代码行，并开始下一次迭代。它通常在循环内用于特定条件，以便我们可以为特定条件绕过任何特定代码。

## 语法

```
#loop statements
    continue
#the code to be skipped
```

## 流程图

![](img/Image00010.jpg)

## 示例 1

```python
i = 0
while (i < 1 0 ):
    i = i + 1
    if (i == 5 ):
        continue
    print (i)
```

输出：

```
1
2
3
4
6
7
8
9
10
```

## 示例

```python
str = "LearnTPython"
for i in str:
    if(i == 'T'):
        continue
    print(i)
```

输出

```
L
e
a
r
n
P
y
t
h
o
n
```

# Python 字符串

Python 字符串是单引号、双引号或三引号括起来的字符集合。计算机不理解字符；在内部，它将操作后的字符存储为 0 和 1 的组合。

每个符号都存储在符号的 ASCII 或 Unicode 中。所以我们可以说 Python 字符串也被称为 Unicode 字符。

Python 允许我们构建单引号、双引号或三引号的字符串。

语法：

```python
str = "Hi Python ! "
```

## 在 Python 中创建字符串

通过将字符括在单引号或双引号中，我们可以创建一个字符串。Python 还提供了三引号的字符串，但它通常用于多行字符串或文档字符串。

```python
#Using single quotes
str1 = 'Hello Python'
print (str1)

#Using double quotes
str2 = "Hello Python"
print (str2)

#Using triple quotes
str3 = '''Triple quotes are generally used for
represent the multiline or
docstring'''
print (str3)
```

输出：

```
Hello Python
Hello Python
Triple quotes are generally used for
represent the multiline or
docstring
```

## 字符串运算符



# Python 字符串操作符

| 运算符 | 描述 |
| :--- | :--- |
| `+` | 被称为连接运算符，用于连接运算符两侧给出的字符串。 |
| `*` | 被称为重复运算符。它连接同一字符串的多个副本。 |
| `[]` | 被称为切片运算符。用于访问特定字符串的子字符串。 |
| `[:]` | 被称为范围切片运算符。用于访问指定范围内的字符。 |
| `in` | 被称为成员运算符。它返回特定子字符串是否存在于指定字符串中。 |
| `not in` | 也是一个成员运算符，其功能与 `in` 完全相反。如果特定子字符串不存在于指定字符串中，则返回 true。 |
| `r/R` | 用于指定原始字符串。原始字符串用于需要打印转义字符实际含义的情况，例如 `"C://python"`。要将任何字符串定义为原始字符串，需在字符串前加上字符 `r` 或 `R`。 |
| `%` | 用于执行字符串格式化。它利用 C 编程中使用的格式说明符，如 `%d` 或 `%f`，将其值映射到 Python 中。我们将讨论如何在 Python 中进行格式化。 |

## 示例

请参阅以下示例，了解 Python 运算符的实际用法。

```python
str = "Hello"
str1 = " world"
print (str*3) # prints HelloHelloHello
print (str+str1) # prints Hello world
print (str[4]) # prints o
print (str[2:4]); # prints ll
print ( 'w' in str) # prints false as w is not present in str
print ( 'wo' not in str1) # prints false as wo is present in str1.
print (r 'C://python37' ) # prints C://python37 as it is written
print ( "The string str : %s" %(str)) # prints The string str : Hello
```

**输出：**
```
HelloHelloHello
Hello world
o
ll
False
False
C://python37
The string str : Hello
```

# Python 元组

Python 元组用于存储不可变的 Python 对象集。元组类似于列表，因为可以调整数组中存储的项目的值，而元组是不可变的，无法更改元组中存储的项目的值。

元组可以写成由逗号分隔的值组成的集合，并用小括号 `()` 括起来。括号是可选的，但使用它们是一个好习惯。它们可以如下描述一个元组。

```python
T1 = ( 101 , "Peter" , 22 )
T2 = ( "Apple" , "Banana" , "Orange" )
T3 = 10 , 20 , 30 , 40 , 50
print(type(T1))
print(type(T2))
print(type(T3))
```

**输出：**
```
<class 'tuple'>
<class 'tuple'>
<class 'tuple'>
```

元组的索引与列表相同。你可以使用它们的唯一索引值查看元组中的项目。

## 示例 1

```python
tuple1 = ( 1 0 , 2 0 , 3 0 , 4 0 , 5 0 , 6 0 )
print(tuple1)
count = 0
fo r i in tuple1:
    print ( "tuple1[%d] = %d " %(count, i))
    count = count + 1
```

**输出：**
```
(10, 20, 30, 40, 50, 60)
tuple1[0] = 10
tuple1[1] = 20
tuple1[2] = 30
tuple1[3] = 40
tuple1[4] = 50
tuple1[5] = 60
```

## 示例 2

```python
tuple1 = tuple(input( "Enter the tuple elements ... " ))
print(tuple1)
count = 0
fo r i in tuple1:
    print( "tuple1[%d] = %s " %(count, i))
    count = count+ 1
```

**输出：**
```
Enter the tuple elements ...
123456
('1', '2', '3', '4', '5', '6')
tuple1[0] = 1
tuple1[1] = 2
tuple1[2] = 3
tuple1[3] = 4
tuple1[4] = 5
tuple1[5] = 6
```

## 基本元组操作

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| 重复 | 重复运算符使元组元素可以重复多次。 | `T1*2 = (1, 2, 3, 4, 5, 1, 2, 3, 4, 5)` |
| 连接 | 它连接运算符两侧提到的元组。 | `T1+T2 = (1, 2, 3, 4, 5, 6, 7, 8, 9)` |
| 成员 | 如果特定项目存在于元组中，则返回 true，否则返回 false | `print (2 in T1)` 输出 `True`。 |
| 迭代 | `for` 循环用于遍历元组元素。 | `for i in T1:print(i)` 输出：`12345` |

## Python 元组内置函数

| 序号 | 函数 | 描述 |
| :--- | :--- | :--- |
| 1 | `cmp(tuple1, tuple2)` | 比较两个元组，如果 `tuple1` 大于 `tuple2` 则返回 true，否则返回 false。 |
| 2 | `len(tuple)` | 计算元组的长度。 |
| 3 | `max(tuple)` | 返回元组中的最大元素。 |
| 4 | `min(tuple)` | 返回元组中的最小元素。 |
| 5 | `tuple(seq)` | 将指定的序列转换为元组。 |

# HADOOP 基础编程入门

## HADOOP 简介

本书包括大数据 Hadoop 的基础知识，涵盖 HDFS、MapReduce、Yarn、Hive、HBase、Pig、Sqoop 等。

Hadoop 是一个开源框架。Apache 提供了对海量数据的处理和分析。它用 Java 编写，被 Google、Facebook、LinkedIn、Yahoo、Twitter 等公司使用。

## 大数据

大数据是指规模非常大的数据。我们通常处理 MB 大小的数据（Word 文档、Excel），或者最大 GB（电影、代码），但 PB 级别的数据被称为大数据，即 10¹⁵ 字节大小。

据称，在过去 3 年中，当今近 90% 的数据已经产生。

## 大数据的用途

这些数据来自许多来源：

*   **社交网站**：Facebook、Google、LinkedIn。所有这些网站每天都会产生海量数据，因为它们在全球拥有数十亿用户。
*   **气象站**：所有气象站和卫星提供海量数据，这些数据被存储和处理用于天气预报。
*   **电子商务网站**：Amazon、Flipkart、Alibaba 等网站正在生成大量日志，用户可以从中追踪趋势。
*   **股票市场**：全球范围内，证券交易所通过日常交易产生海量数据。
*   **电信公司**：Airtel、Vodafone 等电信巨头正在研究用户趋势并相应地发布计划，并为此存储其百万用户数据。

## 3V 特征

1.  **多样性**：数据现在不再以行和列的形式存储。数据既有结构化的，也有非结构化的。CCTV 录像、日志文件是非结构化数据。可以保存在表中的数据是结构化数据，例如银行的交易数据。
2.  **速度**：数据以非常快的速度增长。数据量估计每 2 年翻一番。
3.  **体量**：我们处理的数据量非常大，以 PB 为单位。

## 用例

一个拥有 1 亿用户的电子商务网站 XYZ 想要向其去年消费最多的前 10 名客户提供礼品券。此外，他们希望找到这些客户的购买趋势，以便公司可以向他们推荐更多相关商品。

## 大数据面临的问题

必须存储、处理和分析海量的非结构化数据。

## 解决方案

*   **处理**：MapReduce 范式应用于分布式网络上的数据以找到所需的输出。
*   **存储**：Hadoop 使用 HDFS（Hadoop 分布式文件系统）来存储这些海量数据，它使用商用硬件形成集群并以分布式方式存储数据。它遵循一次写入、多次读取的原则。
*   **成本**：Hadoop 是开源的，所以成本不再是问题。
*   **分析**：可以使用 Pig、Hive 分析数据。

## 什么是 Hadoop

Hadoop 是 Apache 的开源框架，用于存储、处理和分析海量数据。它被 Facebook、Yahoo、Google、Twitter、LinkedIn 等许多公司用于批处理/离线处理。Hadoop 用 Java 编写，不是 OLAP（在线分析处理）。它也可以通过向集群添加节点来轻松扩展。

## 模块

*   **Yarn**：Another Resource Negotiator 用于作业调度和集群管理。
*   **HDFS**：Google 发表了其 GFS 论文，HDFS 就是基于该论文开发的。它指出，在分布式架构上，文件被分解成块并存储在节点中。HDFS 在 Hadoop 中意味着分布式文件系统。



# Hadoop Common

这些 Java 库用于启动 Hadoop，其他 Hadoop 模块也依赖于此。

# Map Reduce

这是一个框架，帮助 Java 程序使用键值对进行并行数据计算。Map 任务从输入获取数据，并将其转换为一组可通过键值对计算的数据。Map 任务的输出由 Reduce 任务消费，然后 Reducer 的输出给出所需结果。

# Architecture

Hadoop 架构包含一个文件系统包、MapReduce 引擎和 HDFS（Hadoop 分布式文件系统）包。

MapReduce 引擎可以是 MapReduce / MR1 或 YARN / MR2。

Hadoop 集群由一个主节点和多个从节点组成。

主节点包括 Job Tracker、Task Tracker、NameNode 和 DataNode，而从节点则包括 DataNode 和 TaskTracker。

# HDFS

它包含一个主/从架构。

该架构由一个执行主节点角色的 NameNode 和多个执行从节点角色的 DataNode 组成。

NameNode 和 DataNode 都可以在商用机器上运行。HDFS 是使用 Java 语言开发的。

因此，任何支持 Java 语言的机器都可以轻松运行 NameNode 和 DataNode 软件。

## DataNode

HDFS 集群中有多个 DataNode。

每个 DataNode 由多个数据块组成。

这些数据块用于存储数据。

根据 NameNode 的指令，它执行块的创建、删除和复制。

DataNode 负责处理文件系统中客户端的读写请求。

## NameNode

HDFS 集群中有一个主服务器。

由于它是单节点，它可能成为单点故障的原因。

它简化了系统的架构。

它通过执行打开、重命名和关闭文件等操作来管理文件系统的命名空间。

## Task Tracker

对于 Job Tracker，它就像一个从节点。

它接收 Job Tracker 的任务和代码，并将该代码应用于文件。这个过程也可以称为 Mapper。

## Job Tracker

Job Tracker 的角色是接受客户端的 MapReduce 作业，并使用 NameNode 处理数据。

作为响应，NameNode 会向 Job Tracker 提供元数据。

# MapReduce Layer

当 Job Tracker 将 MapReduce 作业提交给客户端应用程序时，MapReduce 就产生了。Job Tracker 随后向相应的 Task Tracker 发送请求。TaskTracker 有时会失败或超时。在这种情况下，该部分作业会被重新调度。

# Advantages

**成本效益高：** Hadoop 是开源的，并使用商用硬件存储数据，因此与传统的关系数据库管理系统相比，它确实非常经济高效。

**速度快：** 在 HDFS 中，数据被分布和映射到整个集群中，这有助于更快地检索。甚至数据处理工具通常也在同一服务器上，这减少了处理时间。它可以在几分钟内处理 TB 级的数据，在几小时内处理 PB 级的数据。

**可扩展：** 你只需在集群中添加节点即可扩展 Hadoop 集群。

# History of Hadoop

让我们通过以下步骤来关注 Hadoop 的历史：

-   2002 年，Doug Cutting 和 Mike Cafarella 开始从事一个名为 Apache Nutch 的项目。这是一个开源的网络爬虫软件项目。
-   他们在开发 Apache Nutch 时一直在处理大数据。
-   他们不得不花费大量成本来存储这些数据，这成为了该项目的结果。这个问题成为 Hadoop 出现的重要原因之一。
-   2003 年，Google 开发了 GFS（Google 文件系统）。这是一个专有的分布式文件系统，旨在实现高效的数据访问。
-   2004 年，Google 发布了关于 MapReduce 的白皮书。这项技术简化了在大型集群上的数据处理。
-   2005 年，Doug Cutting 和 Mike Cafarella 推出了一个名为 NDFS（Nutch 分布式文件系统）的新文件系统。该文件系统也包含了 MapReduce。
-   2006 年，Doug Cutting 离开 Google 加入了 Yahoo。Doug Cutting 基于 Nutch 项目推出了一个新的 Hadoop 项目，其文件系统被称为 HDFS（Hadoop 分布式文件系统）。Hadoop 的第一个版本 0.1.0 于当年发布。
-   Doug Cutting 以他儿子的玩具大象的名字将他的项目命名为 Hadoop。
-   2007 年，Yahoo 运营了两个包含 1000 台机器的集群。
-   2008 年，Hadoop 成为最快的系统，在一个包含 900 个节点的集群上，仅用 209 秒就完成了 1 TB 数据的排序。
-   Hadoop 2.2 于 2013 年发布。
-   Hadoop 3.0 于 2017 年发布。

# HADOOP MODULES

Hadoop 附带一个名为 HDFS 的分布式文件系统。

在 HDFS 中，数据被分布到多台机器上并进行复制，以确保其对故障的持久性和对并行使用的高可用性。

它包括块、数据节点和节点名称的概念。

## Not to use HDFS

-   **低延迟数据访问：** 需要极短时间访问第一条数据的应用程序不应使用 HDFS，因为它更重视整个数据集而非获取第一条数据的时间。
-   **大量小文件：** NameNode 包含文件的内存元数据，如果文件很小，它会占用 NameNode 内存的大量空间，这是不可行的。
-   **多次写入：** 当我们需要多次写入时，不应使用它。

## To use HDFS

-   **非常大的文件：** 文件应由数百兆字节或更大的数据组成。
-   **流式数据访问：** 当读取第一组数据时，读取整个数据集的时间比延迟更重要。
-   HDFS 是基于一次写入、多次读取的模式构建的。
-   **商用硬件：** 在低成本硬件上运行。

## HDFS Concepts

### Blocks

块是它可以读取或写入的最小数据量。

HDFS 块默认大小为 128 MB，这是可配置的。HDFS 中的文件被分解成块大小的块，并作为独立单元存储。

与文件系统不同，如果 HDFS 中的文件小于块大小，它不会占用整个块大小，即一个 128 MB 块大小的 HDFS 文件中的 5 MB 文件只占用 5 MB 的空间。

HDFS 块大小较大只是为了最小化搜索成本。

### Data Node

当被客户端或 NameNode 告知时，它们存储和检索块。

作为商用硬件，DataNode 还执行 NameNode 所述的块创建、删除和复制工作。

它们会定期向 NameNode 报告，列出它们存储的块。

### Name Node

NameNode 是 HDFS 的控制器和管理器，因为它知道所有 HDFS 文件的状态和元数据；元数据信息包括文件权限、名称和每个块的位置。

元数据很小，因此它存储在 NameNode 内存中，允许更快的数据访问。

此外，多个客户端同时访问 HDFS 集群，因此所有这些信息都由一台机器处理。

它执行文件系统操作，如打开、关闭、重命名等。

它非常重要，因为所有元数据都存储在 NameNode 中。

如果它发生故障，文件系统将无法使用，因为没有办法知道如何从 DataNode 中存在的块重建文件。

为了克服这个问题，Secondary NameNode 的概念应运而生。

### Secondary Name Node

这是一个独立的物理机器，充当 NameNode 的助手。

它执行定期检查点。

它与 NameNode 通信并获取元数据快照，这有助于最小化停机时间和数据损失。

# Starting HDFS

HDFS 最初应进行格式化，然后以分布式模式启动。命令如下。

## To Format

```
$ hadoop namenode -format
```

## To Start

```
$ start-dfs.sh
```

# Basic File Operations- HDFS

## 1. 将数据从本地文件系统放入 HDFS

首先创建一个 HDFS 文件夹，数据可以以本地文件系统的格式放置其中。

```
$ hadoop fs -mkdir /user/test
```

将文件 "data.txt" 从本地文件夹 `/usr/home/Desktop` 复制到 HDFS 文件夹 `/user/test`

```
$ hadoop fs -copyFromLocal /usr/home/Desktop/data.txt /user/test
```

显示 HDFS 文件夹的内容

```
$ Hadoop fs -ls /user/test
```

## 2. 将数据从 HDFS 复制到本地文件系统




## HDFS 命令示例

*   `$ hadoop fs -copyToLocal /user/test/data.txt /usr/bin/data_copy.txt`

3.  比较文件并确认两者相同

    *   `$ md5 /usr/bin/data_copy.txt /usr/home/Desktop/data.txt`

### 递归删除

*   `hadoop fs -rmr <arg>`

示例：

*   `hadoop fs -rmr /user/sonoo/`

### HDFS 其他命令

以下用于命令中：
`<path>` 表示任何文件或目录名。
`<path>...` 表示一个或多个文件或目录名。
`<file>` 表示任何文件名。
`<src>` 和 `<dest>` 是定向操作中的路径名。
`<localSrc>` 和 `<localDest>` 是如上所述的路径，但在本地文件系统上。

*   `put <localSrc><dest>`

将本地文件系统中由 `localSrc` 标识的文件或目录复制到 DFS 中的 `dest`。

*   `copyFromLocal <localSrc><dest>`

与 `-put` 相同。

*   `copyFromLocal <localSrc><dest>`

与 `-put` 相同。

*   `moveFromLocal <localSrc><dest>`

将本地文件系统中由 `localSrc` 标识的文件或目录复制到 HDFS 中的 `dest`，成功后删除本地副本。

*   `get [-crc] <src><localDest>`

将 HDFS 中由 `src` 标识的文件或目录复制到本地文件系统中由 `localDest` 标识的路径。

*   `cat <filen-ame>`

在标准输出上显示 `filename` 的内容。

*   `moveToLocal <src><localDest>`

工作方式类似 `-get`，但成功后删除 HDFS 副本。

*   `setrep [-R] [-w] rep <path>`

将由 `path` 标识的文件的目标复制因子设置为 `rep`。（实际复制因子将随时间推移向目标值移动）

*   `touchz <path>`

在 `path` 处创建一个包含当前时间戳的文件。如果 `path` 处已存在文件，则操作失败，除非该文件大小已为 0。

*   `test -[ezd] <path>`

如果 `path` 存在；长度为零；或是目录，则返回 1；否则返回 0。

*   `stat [format] <path>`





# 打印路径信息

格式是一个字符串，可接受以块为单位的文件大小（`%b`）、文件名（`%n`）、块大小（`%o`）、副本数（`%r`）以及修改日期（`%y`、`%Y`）。

## HDFS 的特性与目标

它能够轻松处理包含大型数据集的应用程序。与其他分布式文件系统不同，HDFS 可以部署在低成本硬件上，并且具有高度的容错性。让我们来看看 HDFS 的一些重要特性和目标。

### HDFS 特性

- **副本机制** - 包含数据的节点可能因某些不利条件而丢失。因此，HDFS 始终在不同的机器上维护数据副本，以克服此类问题。
- **高度可扩展** - HDFS 具有高度可扩展性，因为它可以在单个集群中扩展数百个节点。
- **分布式数据存储** - 这是 HDFS 最重要的特性之一，使 Hadoop 非常强大。在这里，数据被分解成多个块并进行存储。
- **容错性** - 在 HDFS 中，容错性意味着系统在发生故障时的稳健性。HDFS 具有高度的容错性，如果任何机器发生故障，包含该数据副本的另一台机器将自动接管工作。

### HDFS 目标

- **硬件故障处理** - HDFS 包含多台服务器机器。无论如何，如果任何机器发生故障，HDFS 的目标是快速恢复它。
- **一致性模型** - 在 HDFS 上运行的应用程序需要遵循一次写入、多次读取的原则。因此，你不需要更改已创建的文件。不过，文件可以被追加和截断。
- **流式数据访问** - 通常，HDFS 应用程序在通用文件系统上运行。这类应用程序要求对其数据集进行流式访问。

## YARN

YARN（另一种资源协调器）将编程提升到新的层次，使其具有交互性，从而允许其他应用程序（如 HBase、Spark 等）在其上运行。不同的 YARN 应用程序可以共存于同一个集群中，因此 MapReduce、HBase、Spark 都可以同时运行，为可管理性和集群利用率带来巨大优势。

### YARN 的组件

- **客户端**：向 MapReduce 提交作业。
- **资源管理器**：管理整个集群的资源利用。
- **MapReduce 主应用程序**：检查运行 MapReduce 作业的任务。应用程序主控程序和 MapReduce 任务在资源管理器规划、节点管理器管理的容器中运行。
- **节点管理器**：负责集群上计算机容器的启动和监控。
- **作业跟踪器与任务跟踪器**：在 Hadoop 的早期版本中使用，负责资源处理和进度管理检查。然而，Hadoop 2.0 引入了资源管理器和节点管理器，以克服作业跟踪器与任务跟踪器的不足。

### 优势

- **多租户**：不同版本的 MapReduce 可以在 YARN 上运行，使 MapReduce 的升级过程更易于管理。
- **可扩展性**：MapReduce 1 在 4000 个节点和 40000 个任务时达到可扩展性瓶颈，而 YARN 设计支持 10,000 个节点和 10 万个任务。
- **利用率**：节点管理器管理的是资源池，而不是固定数量的指定槽位，从而提高了资源利用率。

## HADOOP MapReduce

MapReduce 是一种数据处理工具，以分布式形式并行处理数据。它基于谷歌于 2004 年发表的题为《MapReduce：大型集群上的简化数据处理》的论文开发。MapReduce 是一个两阶段范式：映射阶段和归约阶段。输入以键值对的形式提供给映射器。映射器的输出作为输入传递给归约器。归约器仅在映射器结束后运行。归约器也以键值格式接收输入，归约器的输出即为最终结果。

### MapReduce 步骤

Hadoop 架构使用 Map 的输出来应用排序和混洗。此排序和混洗作用于这对 `< key, value >` 列表，并发出唯一的键以及与该唯一键关联的值列表 `< key, list(values) >`。排序和混洗的输出被发送到归约阶段。归约器对唯一键值列表执行预定义的函数，最终输出 `< key, value >` 被存储/显示。Map 以成对的形式接收数据，并返回一个包含 `< key, value >` 的对列表。在这种情况下，键不是唯一的。

### 排序与混洗

当映射器任务完成后，结果将按键排序，如果存在多个归约器则进行分区，然后写入磁盘。我们通过使用每个映射器的输入 `< k2,v2 >` 来收集每个唯一键 `k2` 的所有值。此混洗阶段的输出以 `< k2, list(v2) >` 的形式作为输入发送到归约阶段。排序和混洗发生在映射器输出之后、归约器之前。

### MapReduce 用途

- 它可用于不同的应用，如文档聚类、分布式排序和网页链接图的反转。
- 它可用于多种计算环境，如多集群、多核和移动环境。
- 谷歌曾用它来重新生成其万维网索引。
- 它可用于搜索分布式模式。
- 在机器学习中，我们也可以使用 MapReduce。

### MapReduce - 数据流

MapReduce 计算海量数据。数据必须从不同的阶段流动，以并行和分布式的形式处理即将到来的数据。

#### MapReduce 数据流阶段

1. **输入读取器**：输入读取器读取传入的数据，并将其分割成相关大小（64 MB 到 128 MB）的数据块。每个数据块都有一个关联的 Map 函数。一旦数据被读入，相应的键值对就会生成。输入文件采用 HDFS 格式。
2. **Map 函数**：Map 函数处理下一个键值对，并生成相应的输出键值对。Map 的输入和输出类型可能彼此不同。
3. **分区函数**：分区函数为每个 Map 函数的输出分配一个相应的归约器。该函数由可用的键和值提供。它返回归约器索引。
4. **混洗与排序**：数据在节点之间/内部进行混洗，使其从 Map 中移出并准备好进行归约函数处理。数据混洗有时会消耗大量计算时间。对于 Reduce 函数，会对输入数据执行排序操作。在这里，数据使用比较函数进行比较并排列成有序形式。
5. **Reduce 函数**：每个唯一键都被分配一个 Reduce 函数。这些键已经是排序好的。关联的键值可以迭代 Reduce 并生成相应的输出。
6. **输出写入器**：输出写入器的作用是将 Reduce 的输出写入稳定存储。一旦数据流经上述所有阶段，输出写入器就会执行。

## MapReduce API

在这里，我们学习用于编程 MapReduce 的类和方法。本节我们将重点介绍 MapReduce API。

### MapReduce Mapper 类

在 MapReduce 中，Mapper 类的作用是将输入的键值对映射到一组中间键值对。它将输入记录转换为中间记录。这些中间记录与给定的输出键相关联，并传递给 Reducer 以进行最终输出。

#### Mapper 类方法

- `void cleanup(context)` - 此方法仅在任务结束时调用一次。
- `Void map(KEYIN key, VALUEIN value, context)` - 此方法仅对分割输入中的每个键值对调用一次。
- `Void run(Context context)` - 可以通过此方法覆盖 Mapper 执行的控制。
- `Void setup(Context context)` - 此方法仅在任务开始时调用一次。

### MapReduce Reducer 类

Reducer 类在 MapReduce 中的作用是减少中间值的集合。其实现可以使用 `JobContext.getConfiguration()` 方法来访问配置。

#### Reducer 类方法

- `Void cleanup(context)` - 此方法仅在任务结束时调用一次。
- `Void map(KEYIN key, Iterable < VALUEIN > values, context)` - 此方法对每个键调用一次。
- `Void run(Context context)` - 此方法可用于控制 Reducer 任务。
- `Void setup(Context context)` - 此方法仅在任务开始时调用一次。

### MapReduce Job 类

Job 类用于提交和配置作业。它还控制执行并查询状态。一旦作业被提交，向 set 方法设置值时会抛出 `IllegalStateException`。

#### Job 类方法

| 方法 | 描述 |
| :--- | :--- |
| `Counters getCounters()` | 此方法用于获取作业的计数器。 |
| `Long getFinishTime()` | 此方法用于获取作业完成所需的时间。 |
| `Job getInstance()` | 此方法用于在没有集群的情况下生成一个新的 Job。 |
| `Job getInstance(Configuration conf)` | 此方法用于在没有集群的情况下创建一个新的 Job，并提供配置。 |
| `Job getInstance(Configuration conf, String jobName)` | 此方法用于在没有集群的情况下生成一个新的 Job，并提供配置和作业名称。 |
| `String getJobFile()` | 此方法用于获取已提交作业的配置路径。 |
| `String getJobName()` | 此方法用于获取用户指定的作业名称。 |
| `JobPriority getPriority()` | 此方法用于获取作业的调度优先级。 |
| `void setJarByClass(Class<?>c)` | 此方法通过提供类名的 .class 扩展来设置 jar。 |
| `void setJobName(String name)` | 使用此方法设置用户指定的作业名称。 |
| `Void setMapOutputKeyClass(Class<?>Class)` | 此方法用于设置 Map 输出的键类。 |
| `Void setMapOutputValueClass(Class<?>class)` | 此方法用于设置数据的 Map 输出值类。 |
| `Void setMapperClass(Class <? extends Mapper > class)` | 这是用于为作业设置 Mapper 的方法。 |
| `Void setNumReduceTasks(int tasks)` | 此方法用于设置作业要执行的归约任务数量。 |
| `Void setReducerClass(Class <? extends Reducer > class)` | 此方法用于设置作业的 Reducer。 |

## MapReduce - 词频统计示例

在 MapReduce 词频统计示例中，我们找出每个单词的出现频率。在这里，Mapper 的作用是将键映射到现有的值，而 Reducer 的作用是将键聚合到共同的值。因此，一切都以键值对的形式表示。要执行 MapReduce 词频统计示例




## MapReduce 字符计数示例

在字符计数 MapReduce 示例中，我们计算文本文件中每个字符出现的频率。

## 步骤

1.  在本地机器上创建一个文本文件并写入一些文本。

    ```
    $ nano data.txt
    ```

    ![Image 1.jpg](img/Image00011.jpg)检查 `data.txt` 文件中写入的文本。

    ```
    $ cat data.txt
    ```
    ![Image 2.jpg](img/Image00012.jpg)在此示例中，我们计算该文本文件中每个单词的频率。

2.  在 HDFS 中创建一个目录，用于存放文本文件。

    ```
    $ hdfs dfs -mkdir /test
    ```

3.  将 `data.txt` 文件上传到 HDFS 的特定目录。

    ```
    $ hdfs dfs -put /home/codegyani/data.txt /test
    ```
    ![Image 4.jpg](img/Image00013.jpg)

4.  使用 Eclipse 编写 MapReduce 程序。

    ![Image 6.jpg](img/Image00014.jpg)
    ![Image 7.jpg](img/Image00015.jpg)

## MapReduce 字符计数示例

在字符计数 MapReduce 示例中，我们计算每个字符的频率。

在此，`Mapper` 的角色是将键映射到现有值，`Reducer` 的角色是将键聚合到公共值。

因此，所有内容都以键值对形式表示。

要执行 MapReduce 字符计数示例：

1.  在本地机器上创建一个文本文件并写入一些文本。

    ```
    $ nano info.txt
    ```

2.  检查文件 `info.txt` 中写入的文本。

    ```
    $ cat info.txt
    ```

    在此示例中，您将找出该文本文件中存在的每个字符值的频率。

3.  在 HDFS 中创建一个目录，用于存放文本文件。

    ```
    $ hdfs dfs -mkdir /count
    ```

4.  将 `info.txt` 文件上传到 HDFS 的特定目录。

    ```
    $ hdfs dfs -put /home/codegyani/info.txt /count
    ```

5.  使用 Eclipse 编写 MapReduce 程序。

    ![Image 7a.jpg](img/Image00016.jpg)
    ![Image 4.jpg](img/Image00017.jpg)
    ![Image 5.jpg](img/Image00018.jpg)

# HBase

HBase 章节提供了基础和高级的 HBase 概念。我们的 HBase 书籍面向初学者。

HBase 是一个 Apache 提供的开源框架。

它是一个构建在 Hadoop 之上的有序映射数据。

它面向列，并且可水平扩展。

我们的 HBase 章节涵盖了所有 Apache HBase 主题，包括 HBase 数据模型、HBase 读取、HBase 写入、HBase MemStore、HBase 安装、RDBMS 与 HBase 对比、HBase 命令、HBase 示例等。

在学习 HBase 之前，您必须具备 Hadoop 和 Java 的知识。

我们关于 HBase 的章节旨在帮助初学者。

我们保证您在本 HBase 教程中不会遇到任何问题。

## HBase 简介

HBase 构建在 Hadoop 之上，是一个开源的有序映射数据。它面向列，并且可水平扩展。

HBase 提供 API，允许使用几乎任何编程语言进行开发。

它基于 Google 的 BigTable。它有一组以键值格式存储数据的表。

它是 Hadoop 生态系统的一部分，提供对 Hadoop 文件系统中数据的实时随机读/写访问。

HBase 适用于稀疏数据集，这在大数据用例中非常常见。

## HBase 用途

-   RDBMS 随着数据变大而呈指数级减慢。
-   期望高度结构化的数据，即能够适应明确定义的模式。
-   任何模式更改都可能需要停机。
-   对于稀疏数据集，保持 NULL 值的开销太大。

## HBase 特性

-   **自动故障转移**：自动故障转移是一种资源，允许系统管理员在系统受损时自动将数据处理切换到备用系统。
-   **可水平扩展**：可以随时添加列。
-   通常被称为具有键值存储或列的面向族的数据库，或存储版本化映射。
-   稀疏、分布式、持久化和多维有序映射，由行键、列键和时间戳索引。
-   **Map/Reduce 框架集成**：Map/Reduce 在命令和 Java 代码内部实现以执行任务，并构建在 Hadoop 分布式文件系统之上。
-   它不强制执行信息内部的关系。
-   基本上，它是一个随机访问数据存储和检索平台。
-   它不关心数据类型（在同一列的一行中存储整数，在另一行中存储字符串）。
-   它设计为在计算机集群上运行，使用商用硬件构建。

## HBase 读取

HBase 读取必须在 HFiles、MemStore 和 BLOCKCACHE 之间进行协调。BlockCache 旨在将 HFiles 中频繁访问的数据保留在内存中，以避免磁盘读取。每个列族都有自己的 BlockCache。BlockCache 以“块”形式包含数据，作为 HBase 从磁盘单次读取的数据单元。这意味着从 HBase 读取一个块只需要在索引中查找该块的位置并从磁盘检索它。

-   **块**：它是最小的索引数据单元，也是可从磁盘读取的最小数据单元。默认大小为 64 KB。
-   **场景，如果您更喜欢较小的块大小**：执行随机搜索。较小的块将创建更大的索引，从而消耗更多内存。
-   **首选较大的块大小，场景**：频繁执行顺序扫描。这使您可以节省内存，因为较大的块意味着更少的索引条目，因此索引更小。

读取 HBase 行需要首先检查 MemStore，然后是 BlockCache，最后访问磁盘上的 HFiles。

## HBase 写入

默认情况下，当进行写入时，它会进入两个地方：

*   预写日志（WAL），`HLog`，以及
*   内存写缓冲区，`MemStore`。

## HBase MemStore

在写入期间，客户端不直接与底层 HFiles 交互，而是写入并行进入 WAL 和 MemStore。对 HBase 的任何写入都需要 WAL 和 MemStore 的确认。

*   `MemStore` 是一个写缓冲区，HBase 在永久写入之前在此收集数据。
*   当 `MemStore` 填满时，其内容被刷新以形成 HFile 磁盘。
*   它不写入现有的 HFile，而是在每次刷新时形成一个新文件。
*   `HFile` 是底层的 HBase 存储格式。
*   HFiles 属于列族（每个列族一个 MemStore）。一个列族可以有多个 HFiles，但反之则不成立。

`MemStore` 大小在 `hbase-site.xml` 中设置，称为 `hbase.hregion.memstore.flush.size`。

每个 HBase 集群服务器都保留一个 WAL，以在发生时记录更改。WAL 是底层文件系统上的一个文件。在新的 WAL 条目成功写入之前，写入不被视为成功，这确保了持久性。

如果 HBase 崩溃，尚未从 MemStore 刷新到 HFile 的数据可以通过重放 WAL 来恢复，HBase 框架会处理这一点。

## RDBMS 与 HBase

以下是 RDBMS 和 HBase 之间的区别。

-   RDBMS 模式/数据库可以与 HBase 命名空间进行比较。
-   您可以将 RDBMS 中的表与 HBase 中的列族进行比较。
-   您可以将 RDBMS 中的记录（表连接后）与 HBase 中的记录进行比较。
-   RDBMS 表的集合可以与 HBase 表进行比较。

![Image 9.jpg](img/Image00019.jpg)

## HBase 示例

通过 Java API 创建它，我们需要将文件中存在的数据导入到 HBase 表中。

`Data_file.txt` 包含以下数据：

![Image 10.jpg](img/Image00020.jpg)

Java 代码如下所示：

这些数据必须输入到一个通过 JAVA API 创建的新 HBase 表中。

`"sample,region,time.product,sale,profit"`。

列族 `Time` 有两个列限定符：`year`、`month`。

列族 `region` 有三个列限定符：`country`、`state`、`city`。

## Jar 文件

编写代码时，请确保以下 jar 文件存在，因为它们是 HBase 所需的。

1.  `commons-loging-1.0.4`
2.  `commons-loging-api-1.0.4`
3.  `hadoop-core-0.20.2-cdh3u2`
4.  `hbase-0.90.4-cdh3u2`
5.  `log4j-1.2.15`
6.  `zookeper-3.3.3-cdh3u0`



# Hive 简介

Apache Hive 是一个 Hadoop 数据仓库系统，它运行类似 SQL 的查询，称为 HQL（Hive 查询语言），这些查询在内部被转换为 MapReduce 作业。Hive 是由 Facebook 开发的。

Hive 是一个使用结构化数据进行分析的数据仓库系统。它是由 Facebook 创建的。

Hive 提供了对驻留在分布式存储中的海量数据集的读取、写入和处理功能。它运行类似 SQL 的 HQL（Hive 查询语言）查询，这些查询在内部被转换为 MapReduce 作业。

使用 Hive，我们可以跳过编写复杂 MapReduce 程序的传统方法要求。Hive 支持数据定义语言（DDL）、用户定义函数（UDF）、数据操作语言（DML）。

## 特性

- Hive 速度快且可扩展。
- 它提供类似 SQL 的查询（即 HQL），这些查询被隐式转换为 MapReduce 或 Spark 作业。
- 它可以分析存储在 HDFS 中的大型数据集。
- 它允许各种类型的数据，包括纯文本、RCFile 和 HBase。
- 使用索引来加速查询。
- 它可以操作存储在 Hadoop 生态系统中的压缩数据。
- 它支持用户定义函数（UDF），用户可以提供自己的功能。

## 局限性

- Hive 无法实时处理数据。
- 它不适用于在线事务处理。
- Hive 查询延迟较高。

## Hive 与 Pig 的对比

- 数据分析师通常使用 Hive。程序员通常使用 Pig。
- Hive 遵循类似 SQL 的查询。Pig 遵循数据流语言。
- Hive 能够管理结构化数据。Pig 可以处理半结构化数据。
- Hive 在 HDFS 集群的服务器端工作。Pig 在 HDFS 集群的客户端工作。
- Hive 比 Pig 更轻量级。相比之下，Pig 比 Hive 更快。

# Hive 架构

## Hive 客户端

Hive 允许你用不同的语言编写应用程序，包括 Java、Python 和 C++。它支持：

- **Thrift 服务器** - 这是一个跨语言服务提供者门户，它为所有代表应用程序的编程语言提供 Thrift 服务。
- **JDBC 驱动程序** - 用于连接 Hive 和 Java 应用程序。JDBC 驱动程序位于 `org.apache.hadoop.hive.jdbc.HiveDriver`。
- **ODBC 驱动程序** - 允许支持 ODBC 协议的应用程序连接到 Hive。

## Hive 服务

- **Hive CLI** - Hive CLI（命令行界面）是一个执行 Hive 查询和命令的 shell。
- **Hive Web 用户界面** — Hive Web UI 是 Hive CLI 的替代方案。它提供了一个基于 Web 的图形用户界面，用于执行 Hive 查询和命令。
- **Hive MetaStore** - 它是一个中央存储库，存储有关仓库中不同表和分区结构的所有信息。它还包括列元数据及其类型信息、用于读写数据的序列化器和反序列化器，以及存储数据的相应 HDFS 文件。
- **Hive Server** - 也称为 Apache Thrift 服务器。它接受来自各种客户端的请求并将其传递给 Hive 驱动程序。
- **Hive 驱动程序** - 接收来自不同来源的请求，例如 Web UI、CLI、Thrift 和 JDBC/ODBC 驱动程序。查询被传递给编译器。
- **Hive 编译器** - 编译器的目的是解析查询并对各个查询块和表达式执行语义分析。它将 HiveQL 语句转换为 MapReduce 作业。
- **Hive 执行引擎** - 优化器以 DAG 的形式生成 MapReduce 任务和 HDFS 任务的逻辑计划。基本上，执行引擎按照任务的依赖顺序处理传入的任务。

# HIVE 数据类型

Hive 的数据类型分为数值类型、字符串类型、杂项类型和复杂类型。以下是 Hive 数据类型的列表。

## 日期/时间类型

### TIMESTAMP

它支持传统的 UNIX 时间戳，可选纳秒精度。

- 作为数字整数类型，它被解释为以秒为单位的 UNIX 时间戳。
- 作为浮点数字类型，它被解释为具有小数精度的以秒为单位的 UNIX 时间戳。
- 作为字符串，遵循格式 `java.sql.Timestamp` "YYYY-MM-DD HH:MM:SS.ffffffff"（精度为 9 位小数）

### DATEST

日期值以 YYYY-MM-DD 的形式用于指定给定的年、月和日。但它不提供一天中的时间。日期类型的范围从 0000-01-01 到 9999-12-31。

## 字符串类型

### STRING

字符串是字符序列。它可以包含单引号（'）或双引号（"）内的值。

### VARCHAR

varchar 是一种可变长度类型，其范围在 1 到 65535 之间，指定字符串中允许的最大字符数。

### CHAR

char 是一种固定长度类型，其最大长度设置为 255。

## 复杂类型

| 类型 | 大小 | 范围 |
| --- | --- | --- |
| Struct | 它类似于 C 结构体或对象，使用“点”表示法访问字段。 | `struct('James','Roy')` |
| Map | 它包含键值对，使用数组表示法访问字段。 | `map('first','James','last','Roy')` |
| Array | 它是相同类型值的集合，可以使用从零开始的整数进行索引。 | `array('James','Roy')` |

# Hive - 创建数据库

在 Hive 中，数据库被视为表的目录或命名空间。因此，我们可以在一个数据库中保存多个表，每个表都有一个唯一的名称。此外，Hive 提供了一个具有默认名称的默认数据库。

首先，我们将检查 Hive 的默认数据库。因此，请按照以下命令检查现有数据库的列表：

```sql
hive > show databases;
```

在这里，我们可以看到 Hive 提供的默认数据库的存在。

让我们使用以下命令创建一个新数据库：

```sql
hive > create database demo;
```

这样，它就创建了一个新数据库。

让我们检查一下新创建的数据库：

```sql
hive > show databases;
```

如果需要抑制 Hive 关于创建同名数据库时生成的警告，请按照以下命令操作：

```sql
hive > create database if not exists demo;
```

Hive 还允许为数据库分配键值对属性。

```sql
hive > create database demo
> WITH DBPROPERTIES ('creator' = 'Gaurav Chawla', 'date' = '2019-06-03');
```

让我们获取与数据库相关的数据。

```sql
hive > describe database extended demo;
```

# Hive - 删除数据库

让我们使用以下命令检查现有数据库的列表：

```sql
hive > show databases;
```

现在，使用以下命令删除数据库。

```sql
hive > drop database demo;
```

让我们检查一下它是否删除了数据库。

```sql
hive > show databases;
```

在 Hive 中，包含表的数据库不允许直接删除。在这种情况下，要么先删除表，要么在命令中使用 Cascade 关键字。

让我们看看用于删除数据库的 Cascade 命令：

```sql
hive > drop database if exists demo cascade;
```

首先，此命令会自动删除数据库中存在的表。

# HiveQL - 运算符

HiveQL 的运算符便于执行各种算术和关系操作。下面，我们将对下表中的记录执行此类操作：

## 运算符示例

让我们创建一个表并按照以下步骤加载数据：

1. 选择我们希望在其中创建表的数据库。

```sql
hive > use hql;
```

2. 使用以下命令创建一个 Hive 表；

```sql
hive > create table employee (Id int, Name string, Salary float)
row format delimited
fields terminated by ',';
```

3. 将数据加载到表中。

```sql
hive > load data local inpath '/home/codegyani/hive/emp_data' into table employee;
```

4. 使用以下命令获取加载的数据：

```sql
hive > select * from employee;
```

## 算术运算符

算术运算符接受 Hive 中的任何数字类型。常用的算术运算符有：

| 运算符 | 描述 |
| --- | --- |
| `A + B` | 用于将 A 和 B 相加。 |




# HiveQL 运算符与函数

## 算术运算符

| 运算符 | 描述 |
| :--- | :--- |
| `A - B` | 用于从 `A` 中减去 `B`。 |
| `A * B` | 用于将 `A` 和 `B` 相乘。 |
| `A / B` | 用于将 `A` 除以 `B`，并返回操作数的商。 |
| `A % B` | 返回 `A / B` 的余数。 |
| `A &#124; B` | 用于确定 `A` 和 `B` 的按位或。 |
| `A & B` | 用于确定 `A` 和 `B` 的按位与。 |
| `A ^ B` | 用于确定 `A` 和 `B` 的按位异或。 |
| `~A` | 用于确定 `A` 的按位非。 |

## 关系运算符

在 Hive 中，关系运算符通常用于与 `Join` 和 `Having` 等子句比较现有记录。常用的关系运算符如下：

| 运算符 | 描述 |
| :--- | :--- |
| `A=B` | 如果 `A` 等于 `B`，则返回 `true`，否则返回 `false`。 |
| `A <> B`, `A !=B` | 如果 `A` 或 `B` 为 `null`，则返回 `null`；如果 `A` 不等于 `B`，则返回 `true`，否则返回 `false`。 |
| `A<B` | 如果 `A` 或 `B` 为 `null`，则返回 `null`；如果 `A` 小于 `B`，则返回 `true`，否则返回 `false`。 |
| `A>B` | 如果 `A` 或 `B` 为 `null`，则返回 `null`；如果 `A` 大于 `B`，则返回 `true`，否则返回 `false`。 |
| `A<=B` | 如果 `A` 或 `B` 为 `null`，则返回 `null`；如果 `A` 小于或等于 `B`，则返回 `true`，否则返回 `false`。 |
| `A>=B` | 如果 `A` 或 `B` 为 `null`，则返回 `null`；如果 `A` 大于或等于 `B`，则返回 `true`，否则返回 `false`。 |
| `A IS NULL` | 如果 `A` 的计算结果为 `null`，则返回 `true`，否则返回 `false`。 |
| `A IS NOT NULL` | 如果 `A` 的计算结果为 `null`，则返回 `false`，否则返回 `true`。 |

## HiveQL 函数

Hive 提供了多种内置函数来执行数学和聚合类型的操作。

### 数学函数

| 返回类型 | 函数 | 描述 |
| :--- | :--- | :--- |
| `BIGINT` | `round(num)` | 返回 `DOUBLE` 类型 `num` 四舍五入后的 `BIGINT` 值。 |
| `BIGINT` | `floor(num)` | 返回小于或等于 `num` 的最大 `BIGINT`。 |
| `BIGINT` | `ceil(num)`, `ceiling(DOUBLE num)` | 返回大于或等于 `num` 的最小 `BIGINT`。 |
| `DOUBLE` | `exp(num)` | 返回 `num` 的指数值。 |
| `DOUBLE` | `ln(num)` | 返回 `num` 的自然对数。 |
| `DOUBLE` | `log10(num)` | 返回 `num` 的以 10 为底的对数。 |
| `DOUBLE` | `sqrt(num)` | 返回 `num` 的平方根。 |
| `DOUBLE` | `abs(num)` | 返回 `num` 的绝对值。 |
| `DOUBLE` | `sin(d)` | 返回 `num` 的正弦值（以弧度为单位）。 |
| `DOUBLE` | `asin(d)` | 返回 `num` 的反正弦值（以弧度为单位）。 |
| `DOUBLE` | `cos(d)` | 返回 `num` 的余弦值（以弧度为单位）。 |
| `DOUBLE` | `acos(d)` | 返回 `num` 的反余弦值（以弧度为单位）。 |
| `DOUBLE` | `tan(d)` | 返回 `num` 的正切值（以弧度为单位）。 |
| `DOUBLE` | `atan(d)` | 返回 `num` 的反正切值（以弧度为单位）。 |

### 聚合函数

在 Hive 中，聚合函数对多行进行计算并返回单个值。以下是一些常用的聚合函数：

| 返回类型 | 运算符 | 描述 |
| :--- | :--- | :--- |
| `BIGINT` | `count(*)` | 返回文件中存在的行数。 |
| `DOUBLE` | `sum(col)` | 返回值的总和。 |
| `DOUBLE` | `sum(DISTINCT col)` | 返回不同值的总和。 |
| `DOUBLE` | `avg(col)` | 返回值的平均值。 |
| `DOUBLE` | `avg(DISTINCT col)` | 返回不同值的平均值。 |
| `DOUBLE` | `min(col)` | 比较值并返回其中的最小值。 |
| `DOUBLE` | `max(col)` | 比较值并返回其中的最大值。 |

### 其他内置函数

