# Python 符号数学

## 前言

本书的目标是提供一种使用Python基本命令进行计算机符号计算的实践方法。本书处理涉及有理函数、逻辑陈述和线性方程组精确分数解的表达式的符号操作。本书还包含各种应用，包括符号微分和积分。GitHub上提供了每章的可立即运行代码模块，允许读者实验、修改或基于这些程序进行构建。

计算机数值计算中使用的数字通常是浮点数或整数，由于计算机无法精确表示某些数字，两者在大小上都受到限制。这会导致舍入误差，这些误差可能在运行时累积，在科学计算的某些领域（可能需要精确答案）是一个严重缺陷。符号计算提供精确结果，数字以精确分数书写，变量以符号方式处理。当然，分数最终可能需要近似为十进制值，但将这种转换延迟到结束可以避免误差累积，从而得到更好的近似值。

符号计算领域可能相当抽象，深入研究操作数学表达式的算法。有一些复杂的软件产品，例如Mathematica和Maple，基于这些算法执行复杂的符号计算。这些商业产品还具有广泛的图形功能。此外，还有一些计算机语言，包括Python，具有执行某些符号计算的包。

那么，本书如何融入符号计算领域？首先，说明它不是什么：它不是一本关于抽象符号计算算法的书。也不是一本关于如何使用实现这些算法的商业产品或计算机语言包的书。事实上，有优秀的书籍和手册可以实现这些功能。相反，本书的目标是提供一种使用Python基本命令进行符号计算的编码方法。考虑到商业包的可用性，读者可能会合理地问：“为什么要费这个劲？”。这是一个好问题，特别是对于那些兴趣在于应用最终结果的人。但对于那些对如何实现其中一些结果感兴趣的人来说，这本书可能有一些相关性。作者很快指出，他对商业产品的专有代码没有任何见解。然而，符号计算的许多方面可以被分析，然后以自然和直接的方式实现为Python程序。我们已在本书中尝试这样做。当然，这里开发的程序并不试图与专业软件包竞争，这些软件包通常是数学家和程序员团队的努力成果，需要相当长的时间来开发。尽管如此，希望本书中的方法能让读者在初级层面上对具体的符号计算机数学有所了解。

本书的组织结构如下。第1章提供了开发本书模块所需的Python基本概念。本章绝非百科全书式的。有优秀的手册详细讨论了Python的众多功能。本章旨在让读者以尽可能少的编码修饰开始并运行。与本章相关的模块是Essentials.py。

第2章汇集了本书程序所需的许多常用工具。这些主要涉及扫描数学表达式、检索各种符号以及将这些符号插入这些表达式。与本章相关的模块是Tools.py。

第3章开发了从涉及逻辑运算符的表达式生成真值表的程序，反之，也开发了从真值表生成此类表达式的程序。与本章相关的模块是Logic.py。

第4章开发了一些初等数论，包括除法算法、最大公约数、素数、同余和模运算。这里的主要功能之一是将正整数展开为素数的乘积，为算术基本定理提供具体说明。与本章相关的模块是Number.py。

第5章构建了一个简化涉及整数和复分数的算术表达式的模块，提供精确结果。主要功能是后续符号代数和微积分程序的基础。作为应用，给出了一个基于该程序的新密码。与本章相关的模块是Arithmetic.py。

第6章开发了一个进行一元符号多项式代数的模块。应用于多项式微积分和插值。与本章相关的模块是PolyAlg.py。

第7章延续了前一章的主题，开发了从多项式中提取有理根和因式的程序。与本章相关的模块是PolyDiv.py。

第8章将第6章的模块推广到多变量有理表达式。应用于多变量微积分，包括一个符号计算多元有理函数的偏导数，以及生成二元泰勒多项式的程序。本章对应的模块是 `MultiAlg.py`。

第9章是符号线性代数系列章节的开篇。本章前半部分开发了一个程序，用于生成具有有理复数项的矩阵的行最简阶梯形。后半部分利用阶梯形来构造线性方程组的精确符号解。本章对应的模块是 `LinSolve.py`。

第10章开发了代数操作矩阵的程序，包括一个能产生符号结果的矩阵计算器。文中给出了一个曲线拟合的应用。本章对应的模块是 `MatAlg.py`。

第11章开发了围绕向量线性无关性展开的程序。主要结果涉及矩阵的值域和核。本章对应的模块是 `Vectors.py`。

第12章构建了符号计算行列式的程序。应用包括克拉默法则的符号版本以及一些几何应用。最后一个应用生成了具有有理函数项的矩阵的逆矩阵。本章对应的模块是 `Determinants.py`。

第13章推广了第8章的主程序，允许表达式不仅包含变量，还包含参数。主函数用于构建一个输出有理函数部分分式分解的程序。本章对应的模块是 `MultiAlgParams.py`。

本书中的大部分数学内容是自包含的，尽管细节常被省略，重点在于编码。对于具备基础微积分和线性代数背景的读者来说，这些材料易于理解。

如前所述，所有代码均可在 GitHub 上获取：https://github.com/hjunghenn/Python_Code_for_Computer_Symbolic_Mathematics。

我们应当说明，这里的代码不一定是最简洁或最高效的。优先考虑的是可读性，这常常需要引入额外的变量、语句或函数。读者在编写代码时可以记住这一点。没有什么比编写出两周后自己都看不懂的代码更令人沮丧的了。（作者承认自己不止一次这样做过。）

编码愉快！

美国弗吉尼亚州维也纳

Hugo D. Junghenn


## Python 基础

Python 是一种功能强大的高级计算机语言，具有众多特性。本章我们将讨论实现本书数学目标所需的语言通用方面。更专业的特性将在后续章节中出现。虽然不是必需的，但感兴趣的读者可能希望参考众多优秀的 Python 教材来补充本章内容。

### 1.1 入门

使用 Python 主要有两种方式。第一种是将语句输入 Python 解释器并按回车键；结果会立即显示。这对于快速学习工具或测试长程序的部分代码很有用。第二种方式是使用文本编辑器结合 Python 解释器创建一个文本文件（称为*脚本*），然后通过运行按钮执行该文件。文件可以保存为带 .py 扩展名的名称。IDLE 是 Python 默认附带的集成编辑器。它包含一些使编程更简单的功能，例如自动缩进和颜色编码。我们将在全书中使用脚本方法。

### 1.2 函数与方法

Python 中的*函数*是一个命名的语句集合，作为一个单元一起执行以完成特定任务。函数可以传递数据（称为*参数*），也可以返回值，但两者都不是必需的。函数只有在程序中被*调用*（即通过其名称激活）时才会运行。函数是可重用的，因此可以简化代码。此外，将程序拆分为一系列函数可以使整体逻辑更清晰，调试更容易。此处使用的*函数*一词不应与数学中的用法混淆，尽管有相似之处：数学函数是接受输入并产生唯一输出的规则，而 Python 函数只是执行任务的命名语句序列。它不一定需要输入或输出值。

Python 中主要有两种类型的函数：内置库函数和用户定义函数。前者的例子是下一节介绍的 `print` 函数。Python 中的用户定义函数使用关键字 `def` 创建，后跟函数名和可执行语句。通用格式如下：

```
def function_name(arguments):    # 参数是可选的
    statements
    return value                # return 语句是可选的
```

注意冒号和缩进。Python 依赖前者来预示即将到来的语句组，依赖后者来表示分组。井号 `#` 后面的文本旨在帮助解释代码；Python 解释器会跳过这部分。大量使用注释可以大大提高清晰度，并有助于减少逻辑错误的可能性。

Python 中的*方法*类似于函数，因为它被调用来执行特定任务。一些方法可以传递参数并返回值。方法通过在方法所属的对象和方法名之间放置一个句点来调用。我们稍后会看到方法的例子。用户定义的方法是可能的，但我们不需要这个特性。

### 1.3 值与变量

Python 中的*值*是数据对象，如整数、小数或文本。值由其*类型*表征。例如，数字 5、0 和 -2 属于 `int`（整数）类型。带小数点的数字属于 `float`（浮点数）类型。用引号（双引号或单引号）括起来的字符序列，如 "I am a string" 或 '3.14159'，属于 `str`（字符串）类型。为真或假的语句具有 `bool`（布尔）类型。我们将在接下来的几节中更详细地讨论所有这些类型。`complex` 类型指的是复数，即形如 $a + bj$ 的表达式，其中 $a$ 和 $b$ 是实数，且 $j^2 = -1$。Python 使用字母 $j$ 而不是标准的数学符号 $i$，以避免在电气工程领域（其中 $i$ 表示电流）产生冲突。我们不需要在计算中使用这种数据类型，因为我们只在字符串中考虑复数，这使我们可以使用标准字母 $i$ 表示 $\sqrt{-1}$。

*变量*是引用计算机内存中包含的值的名称。Python 不要求显式声明变量；它在赋值的瞬间被创建并确定其类型。例如，当执行代码 `var = 2.3` 时，值 2.3 被存储在计算机内存中并继承了 float 类型。然后可以在代码中使用该变量，而不会破坏它引用的数据。变量名必须遵守某些规则。名称只能包含字母 A–Z、a–z、数字 0–9 或下划线，且不能以数字开头。此外，名称区分大小写；例如，*V* 和 *v* 表示不同的变量。最后，名称不能是 Python *关键字*。这些是 Python 用于内置函数和变量，以及实现某些任务（如分支或循环）的保留字。代码 `help(''keywords'')` 会显示 Python 的关键字。

值或变量的数据类型可以通过内置 Python 函数 `type` 显示。以下是使用前面提到的 print 函数的一些示例。我们还采用了 Python 的惯例，即用分号分隔语句。这是一种方便的节省空间的方法，但如果影响清晰度则不应使用。

```
输入：
# 为变量赋值：
v1 = 37; v2 = 3.7; v3 = 'thirtyseven'; v4 = 3 < 7

# 打印数据类型：
print(type(37), type(3.7), type('thirtyseven'), type(3 < 7))

# 打印变量类型：
print(type(v1), type(v2), type(v3), type(v4))
输出：
# 值的数据类型：
<class 'int'> <class 'float'> <class 'str'> <class 'bool'>

# 变量的数据类型：
<class 'int'> <class 'float'> <class 'str'> <class 'bool'>
```

Python 函数 `int()`、`float()` 和 `str()` 可用于将值从一种类型转换为另一种类型。例如，

```
输入：
print(int(-3.7), float(37), float(3.7e-4), float(3.7e4), str(3.70))
输出：
-3 37.0 0.00037 37000.0 3.7
```

一些观察：函数 `int` 作用于浮点数时会截断其小数部分。例如，语句 `print(int(3.9999),int(-3.9999))` 会打印出 3,-3 这对数。记法 `3.7e-4` 是数字 $3.7 \times 10^{-4}$ 的简写，表示将小数点向左移动四位。类似地，`3.7e4` 表示数字 $3.7 \times 10^{4}$，并将小数点向右移动四位。

## 1.4 数值运算

Python 有多种运算用于计算算术表达式。其中最常见的是

- + 加法
- - 减法
- * 乘法
- / 除法
- ** 幂运算

这些运算遵循通常的算术优先级规则：幂运算优先，然后是乘法和除法（两者之间没有优先级顺序），最后是加法和减法（两者之间没有优先级顺序）。括号内的表达式按遇到的顺序计算。以下是一些示例：

```
Input:
print(5-6*3/2, 5-6/3*2, 5-6/2**3, 5-6**2/3, 6+7/8-(6+7)/8)

Output:
-4.0 1.0 4.25 -7.0 5.25
```

Python 可以处理涉及值和变量的运算：

```
Input:
v1 = 2.3; v2 = 3.2          # 将值赋给变量 v1 和 v2
v = v1*v2 + v1/v2 - v1**v2   # 将表达式赋值给 v
print(v)

Output:
-6.293642707920499
```

还有三个重要的额外算术运算：

- abs() 绝对值函数
- // 整除运算符
- % 取模运算符

第一个运算符返回一个数的绝对值。例如，abs(-2) = 2。整除运算符将一个实数除以另一个实数，然后向下取整到下一个最小的整数值。例如，

```
Input:
print(9//2, -9//2, 9//-2, -(9//2))

Output:
4 -5 -5 -4
```

取模运算符返回一个正整数 *a* 除以一个正整数 *b* 时的余数 *r*，即所谓的*带余除法*：

a = q * b + r, 0 ≤ r < b, r = a % b, q = a // b

这里，*a* 称为*被除数*，*b* 称为*除数*，*q* 称为*商*。例如，

9 = (9 // 4) * 4 + 9 % 4 = 2 * 4 + 1.

注意，余数 1 可以表示为 4 * (9/4 - 9//4) = 4 * (2.25 - 2)。通常对于正整数 *a*, *b*，有

a % b = b * (a/b - a//b) (1.1)

Python 将此作为对*所有*整数 *a*, *b*（*b* ≠ 0）的取模运算符的定义。可以使用以下函数进行验证：

```
def modulo_test(a,b): # 输入整数 a, b
    return a % b, b*(a/b - a//b) # 返回一对相等的数
```

## 1.5 布尔运算

布尔数据类型 `bool` 指的是*条件*语句，即非真即假的语句。Python 为这些语句赋予关键字值 `True` 或 `False`。Python 的*比较运算符*在此上下文中经常使用：

- == 等于
- != 不等于
- < 小于
- <= 小于或等于
- > 大于
- >= 大于或等于

可以在条件语句中使用变量和运算：

```
Input:
v1 = (4 == 2*2)          # 括号可选但能增加清晰度
v2 = 6 > 3*2             # 此处省略了可选的括号
v3 = 6 != 3*2            # 此处也是
print(v1,v2,v3)
Output:
True False False
```

由于比较运算符的优先级高于赋值运算符，输入代码第一条语句中的括号并非必需。然而，为了增加清晰度，建议在此类上下文中使用它们。

条件语句可以使用*逻辑运算符* `and`、`or`、`not` 进行组合。这些运算符由以下规则定义，其中 A 和 B 是条件语句：

- A and B 当且仅当 A 和 B 都为真时为真
- A or B 当且仅当 A 或 B 为真时为真
- not A 当且仅当 A 为假时为真。

上述运算可扩展到两个以上的语句，并遵循标准的优先级规则：`not` 优先，然后是 `and`，最后是 `or`。比较运算符在逻辑运算符之前计算。例如，

```
Input:
print(1 < 2 and not 3 < 4 or 5 < 6)
print(1 < 2 and not (3 < 4 or 5 < 6))
Output:
True
False
```

第一条语句的计算过程为

```
(True and not True) or True = (True and False) or True
= False or True
= True
```

第二条语句的计算过程为

```
True and not(True or True) = True and False
= False
```

虽然上述输入代码中的第一条语句是合法的，但为了清晰起见，最好将其写为 (1 < 2 and not 3 < 4) or 5 < 6。

## 1.6 字符串运算

本节我们描述 Python 中更常见的字符串函数。其他函数将在后续应用中出现。

字符串使用*连接运算符* + 连接在一起（不要与加法运算符混淆）。

```
Input:
print('fiddle' + 'faddle')
print('bibbity ' + 'bobbity ' + 'boo')          # 添加了空格
Output:
fiddlefaddle                                      # 无空格
bibbity bobbity boo  # bibbity 和 bobbity 后有空格，但 boo 后没有
```

示例表明，除非明确指示，否则 Python 不会在字符串中添加空格。它打印字符串时也不带引号。

*成员运算符* in 在指定子字符串包含在给定字符串中时返回 True，否则返回 False。

```
Input:
print('faddle' in 'fiddlefaddle', 'fuddle' in 'fiddlefaddle')
Output:
True False
```

字符串被视为字符序列，因此可以通过其位置或*索引*来引用。按照惯例，字符串的第一个字符位于索引 0，第二个位于索引 1，依此类推。我们也说索引*指向一个字符*。例如，索引 3 指向字符串 'abcde' 中的字符 'd'。索引可以是负数，允许从右侧引用字符。例如，字符串中从右数第三个字符的索引为 -3。

```
Input:
v = 'framosham'
print('framosham'[0],'framosham'[-3], v[2])

Output:
f h a
```

字符串的*切片*或*子字符串*可以使用冒号运算符以 [m:n] 的形式访问：

```
Input:
print('framosham'[3:8],'framosham'[5:9],'framosham'[5:])

Output:
mosha sham sham
```

注意，在记法 [3:8] 中，索引 3 处的字母被包含，但索引 8 处的字母不被包含。如果要获取包含字符串最后一个字符的切片，可以使用一个“虚拟”索引，该索引比最后一个字符的索引大 1，或者可以使用冒号记法如 [j:]。例如，'drizzle'[2:7]='drizzle'[2:]='izzle'。你也可以使用 [:j] 作为 [0:j] 的替代。这些都返回从字符串开头到第 *j* 个字符（不包括第 *j* 个字符）的 *j* 个字符。例如，'drizzle'[0:5]='drizzle'[:5]='drizz'。

这是一个定义函数的脚本，该函数使用切片方法交换给定字符串的首尾字母。第一条语句使用了长度函数 len，它返回字符串的长度。

```
def switch_first_and_last(string):
    L = len(string)                    # 字符串长度
    first = string[0]                   # 字符串中的第一个字符
    last  = string[L-1]                 # 字符串中的最后一个字符
    middle = string[1:L-1]    # 位置 1,2,... L-2 处的字符
    return last + middle + first        # 交换首尾
```

```
Input:
print(switch_first_and_last('read'))
----------------------------------------
Output:
dear
----------------------------------------
```

Python 的 replace 方法将给定字符串中出现的每个子字符串替换为另一个字符串。在下面的示例中，每个出现的子字符串 'doo' 都被替换为字符串 'noo'。

```
----------------------------------------
Input:
farmsound = "cockadoodledoo"              # 给定字符串
newfarmsound = farmsound.replace("doo","noo")  # 新字符串
print(farmsound + ', ', newfarmsound)      # 逗号分隔
----------------------------------------
Output:
cockadoodledoo, cockanoodlenoo
----------------------------------------
```

注意，原始字符串 'cockadoodledoo' 未被更改。所有字符串方法都是如此：它们只返回新值。另请注意，我们在 print 函数中将逗号连接到字符串变量 farmsound 以表示项目的分隔。

Python 的 lower 方法将字符串的所有字母转换为小写。其类似方法 upper 执行相反操作。这些方法不会更改非字母字符。

```
----------------------------------------
Input:
print('frazzle'.upper())                  # 调用 upper 方法
print('2BEES OR NOT 2BEES'.lower())       # 调用 lower 方法
----------------------------------------
Output:
FRAZZLE
2bees or not 2bees
----------------------------------------
```

count 方法返回一个字符串在另一个字符串中出现的次数，可以带或不带索引约束：

```
----------------------------------------
Input:
st = "framosham"
n1 = st.count("am")                       # str 中 am 的总数
n2 = st.count("am",7)                     # 从索引 7 开始的 am 数量
n3 = st.count("am",2,4)                   # 从 2 到 3（含）的 am 数量
n4 = st.count("am",8)                     # 从索引 8 开始的 am 数量
print(n1, n2, n3, n4)
```

## 1.7 ASCII 函数

`find` 方法返回给定子字符串在字符串中首次出现的索引，如果未找到则返回 -1。可以像 `count` 方法一样施加索引约束，并遵循相同的规则。

```
s = 'framosham'
s1 = s.find('am')                # str 中第一个 'am' 的索引
s2 = s.find('am',7)              # 从索引 7 开始第一个 'am' 的索引
s3 = s.find('am',2,4)            # 在索引 2 到 4（含）之间第一个 'am' 的索引
s4 = s.find('am',8)              # 从索引 8 开始第一个 'am' 的索引
print(s1, s2, s3, s4)
Output:
2 7 2 -1
```

字符串是*不可变的*，即其字符无法更改。例如，以下代码不会产生期望的字符串 'faddle'，而是会抛出错误。我们将在第 1.8 节展示如何规避此特性。

```
Input:
'fiddle[1]' = 'a'
Output:
TypeError: 'str' object does not support item assignment
```

ASCII 是“美国信息交换标准代码”的缩写。该代码用各种符号表示英文字母和其他字符。我们只需要大写字母、小写字母和数字的整数代码：

- A - Z：65 - 90
- a - z：97 - 122
- 0 - 9：48 - 57。

Python 函数 `ord` 返回给定字符的 ASCII 码。Python 函数 `chr` 执行相反操作：它接受一个 ASCII 码数字并返回相应的字符。

```
Input:
print(ord("a"), ord("e"), ord("i"), ord("o"), ord("u"))
print(chr(97), chr(101), chr(105), chr(111), chr(117))
Output:
97 101 105 111 117
a e i o u
```

## 1.8 列表

Python 中的列表是由逗号分隔并用方括号括起来的索引项序列。它是 Python 中最常用的数据结构之一，我们将在许多场合使用它。其部分用途源于其极大的灵活性，包括项可以是不同类型这一特性。例如，以下代码定义了一个列表变量 `A`，其中包含一个字符串、一个浮点数、一个整数、一个布尔表达式和一个类型命令。

```
Input:
A = ['frobish', -4.2, 11, 4 == 5, type(3+2j)]
print(A)
Output:
['frobish', -4.2, 11, False, <class 'complex'>]
```

列表可以包含其他列表：

```
Input:
B = [A, 'I am not a list']
print(B)
Output:
[['frobish',-4.2,11,False,<class 'complex'>],'I am not a list']
```

与字符串类似，列表可以使用加号进行连接：

```
Input:
print(["alpha","beta"] +  [1,2,3])

Output:
['alpha', 'beta',1, 2, 3]
```

与字符串一样，列表的成员可以使用从 0 开始的索引来引用。例如，

```
Input:
C = [['a','b','c'], 3,2,1]
print(C[0], C[1], C[0][2])

Output:
['a', 'b', 'c'] 3 c
```

`index` 方法返回列表中某项首次出现的索引：

```
Input:
print(['a','b','c','d'].index('c'))

Output:
2
```

列表的切片函数与字符串的工作方式相同，遵循相同的规则。

```
Input:
A = ['frobish', -4.2, 11, 4 == 5, type(3+2j)]
print(A[1:3])                # 打印索引为 1 和 2 的项
print(A[2:])                 # 打印从索引 2 开始的项
print(A[:3])                 # 打印索引为 0,1 和 2 的项

Output:
[-4.2, 11]
[11, False, <class 'complex'>]
['frobish', -4.2, 11]
```

`join` 方法将列表的成员合并成一个字符串，可以带分隔符，也可以不带。

```
Input:
string = ['aaa', 'bbb', 'ccc']
list1 = ''.join(string)          # 不带分隔符连接列表中的项
list2 = ','.join(string)         # 用逗号分隔符连接项
print(list1,' ',list2)           # 为清晰起见插入一个空格
Output:
aaabbbccc  aaa,bbb,ccc
```

`split` 方法接受一个字符串，并返回一个列表，其中的成员是在给定字符串字符的每次出现处分割的。分隔符在分割过程中被消除。

```
Input:
river = 'Mississippi'
print(river.split('i'))          # 在 i 处分割
print(river.split('s'))          # 在 s 处分割
Output:
['M', 'ss', 'ss', 'pp', '']     # 没有 i
['Mi', '', 'i', '', 'ippi']      # 没有 s
```

`list` 函数将字符串转换为列表：

```
Input:
river = 'Mississippi'
river_list = list('Mississippi')
print(river_list)
Output:
['M','i','s','s','i','s','s','i','p','p','i']
```

与字符串一样，`in` 运算符在给定项包含在列表中时返回 `True`：

```
Input:
A = ['frobish', -4.2, 11, 4 == 5, type(3+2j)]
print('frobish' in A, 'frubish' in A)
Output:
True False
```

`append` 方法向列表添加另一项。`insert` 方法将新项放置在指定索引处。

```
Input:
E = []                                    # 从一个空列表开始
E.append('Afghanistan')                   # 第一个成员
print(E)
E.append('Stand')                         # 第二个成员
print(E)
E.insert(1,'Banana')                      # 在 'Afghanistan' 之后插入 'Banana'
print(E)
Output:
['Afghanistan']
['Afghanistan', 'Stand']
['Afghanistan', 'Banana', 'Stand']
```

列表中的项可以通过简单地覆盖来更改。因此，与字符串不同，列表是可变的。

```
Input:
E = ['Afghanistan', 'Banana', 'Stand']
E[1]= 'Bandana'                          # 覆盖 'Banana'
print(E)
Output:
['Afghanistan', 'Bandana', 'Stand']
```

项通过 `remove` 方法删除。`clear` 方法删除所有项。

```
Input:
E = ['Afghanistan', 'Banana', 'Stand']
E.remove('Afghanistan')
print(E)
E.clear()                                 # 删除所有内容
print(E)
Output:
['Banana', 'Stand']
[]                                       # 空列表
```

## 1.9 元组

元组是由逗号分隔并用圆括号括起来的有序项集合。它的初始化方式与列表相同，元组的成员可以使用方括号索引方法访问，与列表完全一样。然而，与列表不同，元组是不可变的，即不能修改。为了规避这一点，可以将元组转换为列表，更改列表，然后将结果列表转换回元组：

```
Input:
t = (1,2,3,4,5)          # 创建一个元组变量
print(t)
s = list(t)              # 将其转换为列表
s[3] = 7                 # 将 4 改为 7
t = tuple(s)             # 将列表转换为元组
print(t)
Output:
(1, 2, 3, 4, 5)
(1, 2, 3, 7, 5)
```

元组的使用频率远低于列表。它们在必须保留特定项序列的情况下很有用。我们几乎不会用到它们。

## 1.10 集合

Python 中集合的概念与其在数学中的定义密切相关：由逗号分隔并用花括号括起来的项的集合。然而，与列表和元组不同，集合没有索引，没有重复成员，并且是无序的。但可以确定成员资格，并直接添加或删除集合的成员，而无需使用索引。

```
Input:
s = {1, 2, 3, 'x', 'y'}  # 初始化集合 s
print(2 in s)            # 检查成员资格
print(5 in s)
s.add('b')               # 添加另一个成员
print(s)
s.remove('y')            # 摆脱 'y'
print(s)
Output:
True
False
{1, 2, 3, 'b', 'x', 'y'}
{1, 2, 3, 'b', 'x'}
```

Python 函数 `set` 可用于将列表和字符串转换为集合。它也可以与 `list` 函数结合使用，以从列表中删除重复项。

```
Input:
print(list(set('Mississippi')))
Output:
['p', 'M', 's', 'i']
```

## 1.11 字典

字典类似于列表，主要区别在于项以 `key:value` 的形式添加，其中键用于查找值，就像在列表中一样（切片不可用）。可以使用 `del` 语句删除条目，并使用赋值运算符修改或添加项。这里有一个给出几个学生考试成绩的例子。

```
Input:
sample_dictionary = {'Betty':82,'Ralph':67,'Aaron':85,'Sally':91}
print(sample_dictionary['Sally'])          # 显示 Sally 的成绩
del sample_dictionary['Ralph']             # Ralph 退课了
sample_dictionary['Betty'] = 84            # 给 Betty 加 2 分
sample_dictionary['Bruce'] = 72            # 添加 Bruce 迟交的考试成绩
print(sample_dictionary)
Output:
91                                         # Sally 的成绩
{'Betty': 84, 'Aaron': 85, 'Sally': 91, 'Bruce': 72}
```

## 1.12 If Elif Else 语句

`if elif else` 语句是*条件语句*的一个例子。此类语句使程序的路径能够根据运行时发生的条件分支到其他语句。这些条件通常采用布尔表达式的形式，并且

## 1.13 While 循环

程序中的循环会使一系列指令重复执行，直到给定条件发生变化，此时循环退出。这类语句通常与比较运算符和逻辑运算符配合使用。在需要进行大量重复计算的场景中，循环是不可或缺的。Python 中主要有两种循环：while 循环和 for 循环。本节讨论前者，下一节讨论后者。

while 循环会持续执行，直到条件变为 False。以下是我们将需要的形式。

```
while condition:           # 当条件为真时继续执行
    statements            # 语句需要缩进
```

以下示例接收一个字符串，并反转字符串中相邻的字符对，如果字符总数为奇数，则最后一个字符保持不变。

```
def reversepairs(str):                    # 输入一个字符串 str
    L = len(str)
    idx = 0                                # 字符串索引
    revpairs = ''                          # 创建一个空字符串
    while idx <= L-2:
        revpairs = revpairs + str[idx+1]   # 反转字符
        revpairs = revpairs + str[idx]
        idx = idx+2                        # 索引增加 2
    if L%2 != 0:                           # 如果 L 不是偶数
        revpairs = revpairs + str[L-1]     # 奇数个字母
    return revpairs
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(reversepairs('123456'))  # 最后一次迭代在 idx = 4，数字 = 5
print(reversepairs('1234567'))# 最后一次迭代在 idx = 5，数字 = 6
-----------------------------------------------------------------------
输出：
214365 2143657
-----------------------------------------------------------------------
```

这是一个计算最小整数 n 的函数示例，使得以下形式的和

$$1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}$$

超过给定数字 U（上界）。这些和会越来越大，但增长非常缓慢。例如，运行该函数会发现，需要 100,210,581 项才能使和超过 19，而要超过 20 则需要额外的 172,190,019 项。

```
def num_reciprocals(U):
    s = 0; n = 0                    # 初始化和与计数器
    while s <= U:                   # 当和 > U 时停止循环
        n = n + 1                   # 增加 n
        s = s + 1/n                 # 用新项更新和
    return n
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(num_reciprocals(10))
-----------------------------------------------------------------------
输出：
12367
-----------------------------------------------------------------------
```

你可以使用 `continue` 语句跳过 while 循环中的某些迭代。例如：

```
def num_odd_reciprocals(U):
    s = 0; n = 0                    # 初始化和与计数器
    while s <= U:                   # 当和 > U 时停止循环
        n = n + 1                   # 增加 n
        if n%2 == 0: continue       # 跳过偶数
        s = s + 1/n                 # 用新项更新和
    return n
```

```
----------------------------- 示例运行 -----------------------------
输入：
print('n = ', num_odd_reciprocals(10))
-----------------------------------------------------------------------
输出：
n =  136200301
-----------------------------------------------------------------------
```

你可以使用 `break` 语句退出 while 循环。以下示例接收一个数字列表，并返回其倒数的乘积。如果遇到零，循环会中断，此时函数返回 None。

```
def invert_and_multiply(numberstring):
    numberlist = numberstring.split(',')  # 从字符串创建列表
    L = len(numberlist)
    prod = 1; i = 0                # 初始化乘积和索引

    while i < L:
        if numberlist[i] == '0':
            break
        reciprocal = 1/float(numberlist[i])
        prod = prod*reciprocal
        i += 1                    # i = i+1 的简化写法
    if i == L:                # 顺利完成了吗？
        return prod           # 是的
```

```
----------------------------- 示例运行 -----------------------------
输入：
numberstring = '2,-1,3.3,4.7,5.2,.00003'
print(invert_and_multiply(numberstring))
-----------------------------------------------------------------------
输出：
-206.64914281935557
-----------------------------------------------------------------------
```

也可以用 `return` 语句替代 `break`，从而省略最后两行代码。

## 1.14 For 循环

for 循环遍历一个对象集合。同样，需要缩进。

```
for item in collection:          # 一个列表或字符串
    statements  # 执行直到集合中没有更多项目
```

以下示例接收一个字符串，并返回其元音字母字符串和辅音字母字符串。注意该函数同时返回两个字符串，这是我们在全文中都会利用的一个特性。

```
def separate_vowels_consonants(instring):
    vowels = ''                 # 用空字符串初始化
    consonants = ''
    for ch in instring:
        if ch in 'aeiou':
            vowels = vowels + ch  # 连接到元音字符串
        if ord(ch) in range(97,123) and ch not in 'aeiou':
            consonants = consonants + ch  # 辅音同理
    return vowels, consonants    # 以一对的形式返回两个字符串
```

```
----------------------------- 示例运行 -----------------------------
输入：
instring = 'honorificabilitudinatatibus'
print(separate_vowels_consonants(instring))
-----------------------------------------------------------------------
输出：
('ooiaiuiuaaiu', 'hnrfcbltdnttbs')  # 字符串以一对的形式返回
-----------------------------------------------------------------------
```

也可以使用 `range` 语句代替集合，并指定起始和结束约束：

```
输入：
for k in range(2,5):
    print(k, end=' ')

输出：
2 3 4
```

注意在 `range` 语句中，下界数字包含在内，但上界数字不包含。还要注意 `print` 函数中 `end` 特性的使用，它允许在单行中打印，并用指定符号（此处为空格）分隔。

可以省略迭代，使用一个跳过值来替代默认的跳过值 1。以下示例打印 k 的每个第三个值，从 k = 2 开始，到 k = 11 结束。跳过值是 `range` 语句中的最后一个数字，此处为 3。

```
输入：
for k in range(2,12,3):
    print(k, end=" ")

输出：
2 5 8 11
```

跳过值可以是负数，导致迭代反向进行。

```
输入：
# 从末尾 12 开始，打印每个第三个 k。在 2 之前停止
for k in range(12,2,-3):
    print(k, end=" ")

输出：
12 9 6 3
```

`continue` 和 `break` 语句可用，其用法与在 while 循环中完全相同：

```
输入：
for k in "Mississippi":
    if k == "s" or k == "M": continue
    if k == "p": break
    print(k,end=" ")
```

你也可以遍历一个字典：

```
Input:
gradebook = {"Betty": 82, "Ralph": 67, "Aaron": 85, "Sally": 91}
for student in gradebook:
    print(student, end=" ")           # print names on a single line
print('\n')                           # skip a line
for grade in gradebook:
    print(gradebook[grade],end=" ") # print grades on a single line
Output:
Betty Ralph Aaron Sally
82 67 85 91
```

这里我们使用了*换行符 '\n'* 来跳过一行。

## 1.15 递归

编程中的“递归”一词指的是一个过程调用自身。它与循环类似，因为语句会被重复执行。循环中的迭代在满足某个条件时停止；递归则在遇到*基本情况*或*终止条件*时结束。

阶乘函数提供了一个简单的递归示例。图 1.1 中的图表展示了该过程经历的不同递归层级。请注意，乘法操作被延迟（在“梯子”下降过程中不执行操作），直到达到基本情况 $n = 1$，然后开始上升，在上升的每个“梯级”上执行延迟的乘法。

```
def factorial(n):
    f = 1                          # value for n = 1
    if n > 1:
        f = n * factorial(n - 1)   # do the recursion
    return f
```

```
---------------------------------- Sample Run ----------------------------------
Input:
print(factorial(50))
----------------------------------
Output:
30414093201713378043612608166064768844377641568960512000000000000
----------------------------------
```

这是另一个递归函数。它接受一个起始值 $a_1 = 1$ 和一个正数 $r$，并使用公式生成一个序列 $\{a_n\}$：

$$a_n = \frac{1}{2} \left( a_{n-1} + \frac{r}{a_{n-1}} \right)$$

该序列会越来越接近 $\sqrt{r}$。

```
def square_root(r,n):
    a = 1                          # return 1 if n = 1
    if n > 1:                      # continue calling function until n = 1
        a = square_root(r,n-1)      # do the recursion
        a = (a + r/a)/2
    return a
```

```
---------------------------------- Sample Run ----------------------------------
Input:
r = 2                              # generate square root of 2
n = 100  # no. of iterations        (more gives a better approximation)
s = square_root(r,n)                # nth approximation to square root
print(s-2**(1/2))                   # check against Python's square root
----------------------------------
Output:
-2.220446049250313e-16              # very small difference
----------------------------------
```

读者会发现，在这些示例中，使用循环可以更简单地实现相同的输出。然而，正如本书中的示例所展示的，递归可能是解决迭代任务的唯一实用方法。

## 1.16 模块

Python 模块是一个包含函数、变量、可运行代码和其他项目的文本文件。一个很好的例子是 `math` 模块，它包含三角函数、幂函数、对数函数以及数学常数，如 $\pi$ 和欧拉常数 $e$。我们将偶尔使用这个模块。模块也可以被创建。事实上，本章的代码已被组装到 `Essentials.py` 模块中。我们将在全书中创建更多模块。

# 通用工具

在本章中，我们开发了将在全书各种上下文中使用的函数。它们主要处理算术、代数和逻辑表达式。读者可能希望先浏览本章，然后根据需要回到特定部分。本章的函数构成了 `Tools.py` 模块。该模块以以下语句开头。

```
------------------------- Tools.py -------------------------
global upper, lower, letters, numeric
upper = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
lower = 'abcdefghijklmnopqrstuvwxyz'    # note the missing 'i'
letters = upper+lower
numeric = '.0123456789i'
------------------------------------------------------------
```

术语 global 指的是模块中所有函数都可用的变量。

## 2.1 数学表达式

本章中的许多函数处理数学表达式。这些表达式主要分为三类：*算术表达式*、*代数表达式*和*逻辑表达式*。算术表达式是*数值*（整数、小数、分数和虚数 $i = \sqrt{-1}$）的和、差、积、商和幂的组合。我们称之为$^1$。以下是一个算术表达式的例子：

```
1.2*4.3 + 2.1*(3.1/4.2 - 5.3i)^11/(6.4i + (7+i)^20)^(-3).
```

请注意，该表达式是使用标准打字机数学符号书写的。特别是，星号表示乘法，插入符号表示幂运算。为了紧凑、更好的可读性以及遵循数学惯例，我们使用插入符号而不是 Python 的双星号。如果不会引起歧义，可以省略项之间的单星号。例如，上述表达式中的第二个星号可以移除，但第一个不能，尽管也可以将该项写为 (1.2)(4.3)。指数中的括号，无论是负数还是正数，都是可选的，除非存在歧义。如有疑问，应使用括号。

代数表达式类似于算术表达式，但它可能包含表示变量或参数的字母，如：

```
(3x^2 + 7.1A + 5i)/(2y + 1)^123 - 2.3z.
```

适用于算术表达式的规则也适用于此。变量可以有下标，如 x22。对下标的唯一要求是，像 x 及其带下标的对应项 x22 这样的配对不能出现在同一个表达式中。字母 $i$ 被视为数值，因此既不是变量也不是参数。

逻辑表达式包含字母和运算：

```
p+q, pq = p*q, p+q, p->q, p<->q, p'
```

这些将在第 3 章中详细解释。此类表达式的一个例子是 (q + r')<->(rs -> t)。

本书中的所有数学表达式都作为字符串输入并进行符号操作。

## 2.2 类别函数

以下函数确定一个字符是否属于特定类型，如上述模块标题所述。第一个函数在表达式中找到字母时返回 False。

$^1$ 回想一下，我们使用标准数学符号 $i$ 而不是 Python 的符号 $j$。

```
def isarithmetic(expr):
    for ch in expr:
        if ch in letters:
            return False
    return True

def isnumeric(ch):
    return ch in numeric

def isletter(ch):
    return ch in letters

def isupper(ch):
    return ch in upper

def islower(ch):
    return ch in lower
```

## 2.3 索引函数

函数 `move_past(expr,start,string)` 接受一个表达式、一个起始索引和一个字符字符串，并将索引从左到右在表达式中移动，直到它不再指向字符串中的成员。然后返回该索引。例如，如果 `expr = 'abc1984xyz'`，`start = 4`（指向数字 9），并且 `'string = 1234567890'`，则函数返回 7，即字符 'x' 的索引。

```
def movepast(expr,start,string):
    idx = start                    # index of character in expr
    while idx < len(expr):
        if expr[idx] not in string:
            break
        idx+=1
    return idx  # idx now points to the right of last string symbol
```

函数 `move2rparen(expr,start)` 接受一个表达式和一个指向表达式中左括号的索引，并通过计算两者的实例数来返回匹配的右括号的索引。例如，如果 `expr = '(1+(2+(3+4)))'` 且 `start = 3`（第二个左括号），则函数返回 11（第二个右括号）。在此索引处，左括号和右括号的数量相等。

def move2rparen(expr,start):
    # 返回匹配的右括号索引；start 位于 '('
    numleft = 0; numright = 0
    idx = start
    while idx < len(expr):
        ch = expr[idx]
        if ch == '(':
            numleft += 1    # numleft = numleft + 1 的简写
        if ch == ')':
            numright += 1
        if numleft == numright:
            break
        idx += 1
    return idx                # idx 现在位于匹配的 ')' 处

## 2.4 提取符号

本节中的函数返回表达式中的各种类型的符号。第一个函数仅考虑不等于 *i* 的小写字母，这些字母通常用于表示表达式中的变量。第二个函数考虑小写*和*大写字母，后者通常用于表示参数。它使用 Python 函数 `sorted`，该函数按字母顺序对变量进行排序，便于参考。

```
def get_var(expr):          # 返回第一个不等于 i 的小写字母
    for ch in expr:
        if ch in lower: return ch
    return ''                # 未找到小写字母；返回空字符串

def get_vars(expr):
    varlist = []
    j=0
    while j < len(expr):
        if expr[j] in letters:
            start = j
            end = movepast(expr,start+1,'1234567890') # 下标？
            var = expr[start:end]                     # 变量
            varlist = varlist + [var]                 # 附加到列表
            j = end
        else:
            j += 1
    varlist = sorted(list(set(varlist))) # 去除重复项并排序
    varstring = ''.join(varlist)         # 字符串形式
    return varlist,varstring             # 返回列表和字符串
```

```
def get_lower(expr):
    # 获取所有小写字母（除 i 外）
    variables = []
    for ch in expr:
        if ch in lower:
            variables = variables + [ch]
    if variables == []:
        return ''
    return ''.join(sorted(list(set(variables))))    # 返回字符串

def get_upper(expr):
    # 获取所有大写字母
    variables = []
    for ch in expr:
        if ch in upper:
            variables = variables + [ch]
    if variables == []:
        return ''
    return ''.join(sorted(list(set(variables))))
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
expr = '7x11 +8x12+ 9x13+10x14+11ABcd'
print(get_vars(expr)[0])
print(get_lower(expr))
print(get_upper(expr))
---------------------------------- 输出 ----------------------------------
['A', 'B', 'c', 'd', 'x11']
cdx
AB
----------------------------------
```

## 2.5 准备表达式

需要几个函数将给定的表达式转换为适合计算的形式。第一个这样的函数 `insert_asterisks` 接收一个数学表达式，并在各种符号之间放置星号，以便程序可以更简单地处理乘法运算。这些符号包括数字、大写字母和小写字母（带或不带下标）。

```
def insert_asterisks(expr,varbs):    # varbs = 允许的变量
    expr = expr.replace(' ','')       # 移除空白字符
    expr = expr.replace(')(','*(')    # 在括号之间插入
    for v in varbs:                   # 在括号和变量之间插入
        expr = expr.replace(')'+v,')*'+v)
        expr = expr.replace(v+'(',v+'*(')
    for n in numeric:          # 在括号和数字之间插入
        expr = expr.replace(')'+n,')*'+n)
        expr = expr.replace(n+'(',n+'*(')
    for m in varsbs:          # 在变量之间插入
        for n in varsbs:
            expr = expr.replace(m+n,m+'*'+n)
    for v in varsbs:          # 在变量和常数之间插入
        for n in numeric:
            expr = expr.replace(n+v,n+'*'+v)
    for v in varsbs: # 在重音符号和变量之间插入（用于逻辑）
        expr = expr.replace("'"+v,"'*"+v)
    expr = expr.replace("'","*'")          # 用于逻辑
    return expr
```

```
----------------------------- 示例运行 -----------------------------
输入：
expr = 'Ayz34v+uB(3.7i+x2F11G_12)^w5'
varbs = get_vars(expr)[0]
print(varbs)
print(insert_asterisks(expr,varbs))

expr = "(p->r'q)(q->(r+p'))"
varbs = get_vars(expr)[0]
print(varbs)
print(insert_asterisks(expr))
-----------------------------------------------------------------------
输出：
['A', 'B', 'F11', 'G12', 'u', 'v', 'w5', 'x2', 'y', 'z34']
A*y*z34*v+u*B*(3.7i+x2*F11*G12)^w5

['p', 'q', 'r']
(p->r'*q)*(q->(r+p'))
-----------------------------------------------------------------------
```

函数 `fix_operands` 确保加号和减号有两个操作数。具体来说，它接收一个带有孤立加号或减号的数字，并在符号前加上一个零，以便在计算中所有运算都是二元的。例如，`(-5-7)` 被转换为 `(0-5-7)`。

```
def fix_operands(expr):
    if expr[0] == '-':          # 如果 '-' 在开头，则
        expr = '0-' + expr[1:]          # 插入 '0'
    if expr[0] == '+':          # 对于 '+' 同理
        expr = '0+' + expr[1:]
    expr = expr.replace('(-', '(0-')
    expr = expr.replace('(+', '(0+')
    return expr
```

某些函数在运行时可能会产生不需要的双符号。函数 `fix_signs(expr)` 修复此问题以及相关问题。

```
def fix_signs(expr):
    if expr == '' or expr == '0': return expr
    expr = expr.replace('(-)', '-')
    expr = expr.replace('(+)', '+')
    expr = expr.replace('++','+')
    expr = expr.replace('-+','-')
    expr = expr.replace('+-','-')
    expr = expr.replace('--','+')
    expr = expr.replace('+=','=')
    expr = expr.replace('-=','=')
    expr = expr.replace('=+','=')
    expr = expr.replace('=0-','=')
    expr = expr.replace('=0+','=')
    # 移除开头和结尾的符号：
    if expr[0] == '+': expr = expr[1:]
    if L>1 and expr[L-1] in '+-': expr = expr[:L-2]
    return expr
```

以下函数为 `expr` 中缺少指数的变量附加 `'^1'`。这使得提取指数的任务变得统一。该函数忽略 `var_list` 中未指定的变量。一个字母及其下标版本不能同时出现在 `var_list` 中。

```
def attach_missing_exp(expr,var_list):
    expr = expr.replace(' ','')
    for v in var_list:
        expr = expr.replace(v,v + '^1')
    return  expr.replace('^1^','^')
```

```
----------------------------- 示例运行 -----------------------------
输入：
expr = 'x123+y^456z789'
var_list = ['x123','y','z789']
print(attach_missing_exp(expr,var_list))
-----------------------------------------------------------------------
输出：
x123^1+y^456z789^1
-----------------------------------------------------------------------
```

## 2.6 提取字符组

以下函数从表达式中提取各种字符序列。第一个函数接收一个表达式 `expr`、一个指向表达式中所需序列开头的索引 `start`，以及序列中允许的字符，并返回该序列和指向序列之后一个位置的索引。其余函数是第一个函数的特例。

```
def extract_sequence(expr,start,characters):
    end = movepast(expr,start,characters)
    return expr[start:end], end          # end 是序列之后的一个位置

def extract_numeric(expr,start):
    return extract_sequence(expr,start,'.0123456789i')

def extract_integer(expr,start):
    return extract_sequence(expr,start,'0123456789')
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
expr = '3-4+.5432ia5+6'

start = 4                                    # 小数点的索引
print(extract_numeric(expr, start))

start = 10                                   # 'a' 的索引
print(extract_var(expr, start))
---------------------------------- 输出： ----------------------------------
('.5432i', 10)
('a5', 12)
--------------------------------------------------------------------------------
```

接下来的函数在精神上是相似的。函数 `extract_paren` 使用 `move2rparen` 来提取括号表达式。函数 `extract_exp` 接收一个表达式和一个指向表达式中符号 `'^'` 的索引，并返回其后的指数以及指数之后紧接的索引。允许的字符包括开头的减号、数字 0-9 以及字母 `t`，`t` 代表将在后面章节讨论的转置。指数周围的括号是可选的，但如果缺少括号会导致歧义，则应使用括号。

```
def extract_paren(expr,start):              # 索引 start 位于 '('
    end = move2rparen(expr,start)           # end 位于 ')'
    end += 1                                # ')' 之后的一个位置
    return expr[start:end], end             # 返回 '(...)', 索引
```

def extract_exp(expr,start):
    start += 1
    k = start
    if expr[k] == '(':
        return extract_paren(expr,start)
    if expr[k] == '-':
        k+=1
    string = '1234567890t'
    end = movepast(expr,k,string)
    return expr[start:end], end

```
------------------------- 示例运行 -------------------------
输入：
expr = '3+(7-i+x)^(-54t)+11'
start = 9
print(extract_exp(expr,start))

expr = '3+(7-i+x)^-54t+11'
start = 9
print(extract_exp(expr,start))

expr = '(1+(2+((3+4)+5))+6)'
start = 7
print(extract_paren(expr,start))
---------------------------------------------------------------
输出：
('-54t', 16)
('-54t', 14)
('(3+4)', 12)
---------------------------------------------------------------
```

## 2.7 插入和替换字符

本节中的函数用于将一个字符串插入另一个字符串，或用另一个字符串替换原字符串的一部分。第一个此类函数用于在以负号开头或包含分数符号'/'的表达式两侧添加括号。例如，`add_parens('-3')` 返回 `'(-3)'`，`add_parens('1/2')` 返回 `'(1/2)'`。

```
def add_parens(expr):
    if expr == '' or expr == '-' :
        return expr
    if expr[0] == '(':
        return expr
    if '/' in expr or '+' in expr[1:] or '-' in expr[1:]:
        return '(' + expr + ')'
    return expr
```

函数 `replace_string(string,replacement,idx)` 会移除从索引 `idx` 开始、长度为 `len(replacement)` 的字符串部分，并用字符串 `replacement` 替换它。它返回新字符串和指向替换部分之后位置的索引。

```
def replace_string(string,replacement,idx):
    L = len(replacement)
    left = string[:idx]          # 索引 idx 之前的字符串部分
    right = string[idx+L:]       # 索引 idx+L-1 之后的字符串部分
    return left + replacement + right, idx + L

----------------------------- 示例运行 -----------------------------
输入：
print(replace_string('abcdefg','xy',0))    # 用 xy 替换 ab
print(replace_string('abcdefg','xy',3))    # 用 xy 替换 de
-----------------------------------------------------------------------
输出：
('xycdefg', 2)                              # 索引指向 c
('abcxyfg', 5)                              # 索引指向 f
-----------------------------------------------------------------------
```

以下函数在表达式的指定索引处插入一个字符串，而不移除原字符串的任何部分。它还返回指向插入部分之后字符的索引。

```
def insert_string(expr,insertion,idx):
    outstring = expr[:idx] + insertion + expr[idx:]
    return outstring, idx + len(insertion)

----------------------------- 示例运行 -----------------------------
输入：
print(insert_string('abcd','xy',0))    # 在 'abcd' 前插入 'xy'
print(insert_string('abcd','xy',2))    # 在 'b' 后插入 'xy'
-----------------------------------------------------------------------
输出：
('xyabcd', 2)
('abxycd', 4)
-----------------------------------------------------------------------
```

## 2.8 列表函数

函数 `string2table` 接受一个带有特定分隔符的字符串，并返回一个列表（我们称之为表）。字符串中由逗号分隔的部分形成子列表（我们称之为行）。行的长度由分号分隔符决定。该函数为将表格（特别是矩阵）输入到需要此类列表的函数中提供了一种便捷方式。

```
def string2table(s):
    s = s.replace(' ','')          # 移除多余空格
    if ';' not in s:
        row = s.split(',')         # 没有分号
        table = [row]
        return table               # 列表中的单行
    rows = s.split(';')            # 在分号处分割成列表
    table = []
    for row in rows:               # 在逗号处分割行条目
        rowlist = row.split(',')
        table.append(rowlist)
    return table
```

```
----------------------------- 示例运行 -----------------------------
输入：
s = '1,2;3;4,5,6'                # 3 行
print(string2table(s))
s = '1;2;3;4;5;6'                # 6 行
print(string2table(s))
s = '1,2,3,4,5,6'                # 1 行
print(string2table(s))
-----------------------------------------------------------------------
输出：
[['1', '2'], ['3'], ['4', '5', '6']]
[['1'], ['2'], ['3'], ['4'], ['5'], ['6']]
[['1', '2', '3', '4', '5', '6']]
-----------------------------------------------------------------------
```

以下函数执行与 `string2table` 相反的操作，将表转换为字符串。

```
def table2string(T):
    # 接受一个表并打印一个逗号/分号分隔的字符串
    if isinstance(T[0],str):       # 单个字符串
        return ','.join(T)
    s = ''
    for row in T:
        rowstr = ','.join(row)
        s = s + ';' + rowstr
    return s[1:]
```

```
----------------------------- 示例运行 -----------------------------
输入：
T = [['1','2','3'],['4','5']]
print(table2string(T))
T = ['1','2','3','4','5','6']
print(table2string(T))
------------------------------------------------------------
输出：
1,2,3;4,5
1,2,3,4,5,6
------------------------------------------------------------
```

函数 `flatten_double_list(dlist)` 接受一个双重列表（列表的列表）并返回一个单一列表。

```
def flatten_double_list(dlist):
    slist = []
    for d in dlist:
        for s in d:
            slist.append(s)
    return slist
------------------------------------------------------------ 示例运行 ------------------------------------------------------------
输入：
dlist = [['1','2','3'],['4','5','6'],['7','8'],['9']]  # 双重列表
print(flatten_double_list(dlist))
------------------------------------------------------------
输出：
['1', '2', '3', '4', '5', '6', '7', '8', '9']
------------------------------------------------------------
```

函数 `zero_list(n)` 返回一个包含 *n* 个字符串形式零的列表。

```
def zero_list(n):
    return ['0' for k in range(n)]
------------------------------------------------------------
```

函数 `copy_list(L)` 接受一个任意复杂度的列表 `L` 并返回该列表的独立副本。这意味着对副本所做的任何更改都不会影响原始列表 `L`。这与将变量 `K` 设置为 `L` 时发生的情况相反：对后者所做的更改也会应用于前者。

```
def copylist(L):
    import copy
    return copy.deepcopy(L)
------------------------------------------------------------
```

## 2.9 打印函数

函数 `print_list(A,direction)` 根据参数 `direction` 的值（取值为 `horizontal` 或 `vertical`）水平或垂直打印列表的内容。

```
def print_list(A,direction):    # direction 水平或垂直
    for item in A:
        if direction == 'horizontal':
            print(item,end = ' ')            # 水平打印
        if direction == 'vertical':
            print(item)                      # 垂直打印
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = ['1', '2', '3']
print(A,'\n')
print_list(A,'horizontal'); print('\n')
print_list(A,'vertical')
-----------------------------------------------------------------------
输出：
['1', '2', '3']

1 2 3

1
2
3
-----------------------------------------------------------------------
```

函数 `format_print(A,nspaces,flush)` 接受一个双重列表，并根据字符串参数 `flush`（='left', 'center', 'right'）的值，打印一个列左对齐或右对齐的格式化表格版本。参数 `nspaces` 为列添加空格。相邻列之间的空格根据条目的宽度而变化。

```
def format_print(A, nspaces, flush):
    if len(A) == 0: return
    if isinstance(A,str):
        print(A); return                    # 如果是字符串，
    if isinstance(A,list):                  # 直接返回
        if not isinstance(A[0],list):       # 但不是双重列表，
            print_list(A,'horizontal')       # 水平打印
            return
    nrows, ncols = len(A), len(A[0])        # A 的维度
    col_width = [0 for j in range(len(A[0]))]
    B = copylist(A)                         # 不要破坏 A
```

## 2.9 打印函数

函数 `print_fraction(prepend,num,den,append)` 使用前面的函数以大格式打印分数 `num/den`。参数 `prepend` 和 `append` 是可选的字符串。

```python
def print_fraction(prepend,num,den,append):
    maxlen = max(len(num),len(den))
    leftspace = ' '*len(prepend)
    dash = '-'*maxlen
    A = [[leftspace+num],[prepend+ dash + append],[leftspace+den]]
    format_print(A, 1, 'center')
```

```
----------------------------- 示例运行 -----------------------------
输入：
print_fraction('  ','2468 ','abcdefg','=')
print('\n')
print_fraction('2*','1234 ','abcdefg','')
-----------------------------------------------------------------------
输出：

  2468
------- =
abcdefg

  1234
2*-------
  abcdefg
-----------------------------------------------------------------------
```

## 符号逻辑

我们已经通过 Python 运算符 `and`、`or`、`not` 对逻辑有了一些非正式的接触。在本节中，我们将形式化这些运算符背后的概念，并在 Python 中实现一个命题（布尔）代数，它在许多方面与普通代数相似。本章中的函数构成了 `Logic.py` 模块。以下是该模块的头部。

```
----------------------------- Logic.py -----------------------------
import Tools as tl
---------------------------------------------------------------------
```

### 3.1 复合语句

语句或命题是一个陈述句，它要么为真，要么为假，但不能同时为真和为假。我们将使用字母 `p`、`q`、`r`、... 来表示所谓的简单语句。这些语句被赋予真值 1 表示真，0 表示假，因此可以被视为变量。

复合语句由简单语句 `p`、`q` 使用以下逻辑运算构造：

- (a) 合取 `pq`（`p and q`）。
- (b) 析取 `p + q`（`p or q`）。
- (c) 否定 `p'`（`not p`）。
- (d) 条件 `p → q`（`p implies q`，如果 `p` 则 `q`）。
- (e) 双条件 `p ↔ q`（`p` 当且仅当 `q`）。

图 3.1 基本逻辑运算的真值表

| p | q | pq | p + q | p' | p → q | p ↔ q |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 | 1 |

这些运算的符号选择是为了便于输入复合语句。这些语句的真值由图 3.1 中的*真值表*显示。前两列以传统格式列出了简单语句对 *p, q* 的所有可能真值 0,1。其余列给出了上述复合语句的相应真值。

请注意，条件 *p → q* 即使在 *p* 为假时也为真。这被称为*爆炸原理*（“从假命题可以推出任何命题”）。还要注意，双条件 *p ↔ q* 仅在 *p* 和 *q* 具有相同真值时才为真。

与普通代数一样，命题代数具有运算的*层次*或*优先级*。例如，语句 *pq' + p'r* 中的否定首先被求值，然后是合取，最后是析取。在语句 *pq' → p'r* 中观察到类似的层次结构，条件最后被求值。对于更复杂的语句，需要括号。例如，在语句 *(p + p'r) ↔ (pq' → r)* 中，括号强制双条件最后被求值；移除括号将导致不同的语句。本章开发的模块遵循这些优先级规则。

### 3.2 生成真值表

模块的主要函数 `statement2truthtable(stmt)` 接受一个复合语句并以列表形式返回其真值表。它还返回另外两个表，一个仅包含语句为真的行，另一个仅包含语句为假的行。一个配套函数 `print_truth_table(table)` 打印这些表。以下是示例运行：

```
输入：
stmt = "((p+q+r)->qr')<->(pq)"          # 输入语句
tableA,tableT,tableF = statement2truthtable(stmt)
print_truth_table(tableA); print('\n')   # 完整表
print_truth_table(tableT); print('\n')   # 仅真值行
print_truth_table(tableF)                # 仅假值行

输出：
pqr ((p+q+r)->qr')<->(pq)       # 语句是表的一部分
111    0
110    1
101    1
100    1
011    1
010    0
001    1
000    0

pqr ((p+q+r)->qr')<->(pq)
110    1
101    1
100    1
011    1
001    1

pqr ((p+q+r)->qr')<->(pq)
111    0
010    0
000    0
------------------------------------------------------------
```

该函数的代码包含三个打印语句，允许用户跟踪程序的进展。这些可以被注释掉。

```python
def statement2truthtable(stmt):
    global idx
    stmt = stmt.replace(" ","")              # 移除空白
    var_list, varstring = tl.get_vars(stmt)  # 语句中的变量
    itab = initial_table(len(varstring))     # 变量真值
    tableT = []                              # 仅附加真值的表
    tableT.append(varstring + ' ' + stmt)    # 附加语句
    tableF = []                              # 仅附加假值的表
    tableF.append(varstring + ' ' + stmt)
    tableA = []                              # 附加所有值的表
    tableA.append(varstring + ' ' + stmt)
    stmt = tl.insert_asterisks(stmt,var_list)
    for i in range(len(itab)):               # 生成真值
        row = itab[i]
        ps = stmt                            # 用于填充 0"s, 1"s
        print("i:",i,',',end = " ")          # 用于观察
        for j in range(len(row)):            # 将 1"s, 0"s 插入 ps
            ps = ps.replace(varstring[j],row[j])
            print(ps,end = " ")              # 用于观察
        idx = 0                              # 指向字符串 ps 中的位置
        value = eval_stmt(ps,0)              # 填充后语句的真值
        #print(value,"\n")                   # 用于观察
        row = row  + value                   # 附加语句的真值
        tableA.append(row)                   # 所有行
        if value == '1': tableT.append(row)  # 仅真值行
        if value == '0': tableF.append(row)  # 仅假值行
```

上述代码中的函数 `insert_asterisks` 用于方便处理合取运算。例如，将该函数应用于 `'(p->r'q)(q->(r+p'))'` 会得到 `'(p->r'*q)*(q->(r+p'))'`。这里需要使用双引号，以便 Python 能按预期处理单引号，即作为否定符号而非字符串引号。函数 `print_truth_table` 会移除表格中的引号以保持清晰。函数 `get_vars` 用于检索语句中的变量名。函数 `initial_table` 为变量创建由 1 和 0 组成的列。函数 `eval_stmt` 接收一个填充了 1 和 0 的语句，并返回其真值，该真值随后附加到表格当前行的末尾。以下是打印函数的代码：

```python
def print_truth_table(table):
    print(table[0].replace('"',''))    # 移除双引号 "
    s = len(table[1])*' '              # 用于分隔语句和真值的空格
    p = len(table[1])-1                # 从这里开始插入空格
    for i in range(1,len(table)):
        row = tl.insert_string(table[i],s,p)    # 插入空格
        print(row.replace("'",""))              # 移除单引号
```

函数 `initial_table(numvars)` 以语句中的变量数作为输入，并生成真表的初始列。这些列由标准格式下零和一的所有可能组合构成。

```python
def initial_table(numvars):
    # 生成标准格式的 1"s,0"s 表格
    table = []
    ncols = numvars
    nrows = 2**numvars          # 零和一的行数
    for i in range(1,nrows+1):  # 生成行
        row = ''
        for j in range(1,ncols+1):
            tval = zero_one(i,j,ncols)  # (i,j) 处的真值
            row = row + str(tval)       # 追加到行
        table.append(row)
    return table
```

```
----------------------------- 示例运行 -----------------------------
输入：
tl.print_list(initial_table(4),'h')          # 水平打印
-----------------------------------------------------------------------
输出：
1111 1110 1101 1100 1011 1010 1001 1000 0111 0110 0101 0100 0011 \n0010 0001 0000
-----------------------------------------------------------------------
```

函数 `zero_one(i,j,n)` 创建 n 个变量 p,q,... 的所有可能的零一值。它基于公式

$(i-1)/2^{n-j}, \quad 1 \le i \le 2^n, \quad 1 \le j \le n,$

其中 $i$ 是行号，$j$ 是列号。对于三个变量的情况，该公式在行 $i = 1, 2, \ldots, 8$ 和列 $j = 1, 2, 3$ 的表格形式中生成以下分数。

$$\begin{bmatrix} 0/4 & 0/2 & 0/1 \\ 1/4 & 1/2 & 1/1 \\ 2/4 & 2/2 & 2/1 \\ 3/4 & 3/2 & 3/1 \\ 4/4 & 4/2 & 4/1 \\ 5/4 & 5/2 & 5/1 \\ 6/4 & 6/2 & 6/1 \\ 7/4 & 7/2 & 7/1 \end{bmatrix}$$

取这些分数的整数部分得到 $x$ 值表

$$\begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 1 & 3 \\ 1 & 2 & 4 \\ 1 & 2 & 5 \\ 1 & 3 & 6 \\ 1 & 3 & 7 \end{bmatrix}$$

对这些值应用变换 $y = \text{int}(1 + (-1)^x)/2$ 即可得到所需的真值表

$$\begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$$

以下是生成上述表格条目的代码。

```python
def zero_one(i,j,ncols): # 返回行 i 和列 j 处的真值
    x = int((i-1)/2**(ncols-j))  # 1 <= i <= nrows, 1 <= j <= ncols
    y = int((1 + (-1)**x) / 2)
    return y
```

### 3.3 计算引擎

模块中的计算由函数 `eval_stmt(ps,mode)` 执行，该函数接收一个填充了 0 和 1 的语句 `ps` 并返回其真值。变量 `mode` 决定计算执行的顺序。全局变量 `idx` 指向 `ps` 中的字符；对于每个填充的语句，它被设置为 0，即 `ps` 第一个字符的索引。以下是代码：

```python
def eval_stmt(ps,mode):
    ps = ps.replace("1'","0")          # 首先处理否定
    ps = ps.replace("0'","1")
    global idx
    while idx < len(ps):
        c = ps[idx]                    # 索引 idx 处的字符
        if c in "01":
            p = c                      # c 是一个真值
            idx += 1
        elif c == "+":
            if mode > 0: break         # 等待更高模式完成
            idx += 1                    # 进入最低模式...
            q = eval_stmt(ps,0)         # 所有其他计算首先进行
            p = disjunction(p,q)        # 计算 p+q
        elif c == "*":
            idx += 1
            q = eval_stmt(ps,2)         # 最高模式：合取优先
            p = conjunction(p,q)        # 计算 p*q
        elif c == "-":                 # 条件
            if mode > 1: break          # 等待合取计算
            idx += 2                    # 跳过 "->"
            q = eval_stmt(ps,1)
            p = conditional(p,q)        # 计算 p->q
        elif c == "<":                 # 双条件
            if mode > 1: break
            idx += 3                    # 跳过 "<->"
            q = eval_stmt(ps,1)
            p = biconditional(p,q)
        elif c == "(":
            idx += 1                    # 跳过 "("
            p = eval_stmt(ps,0)         # 计算 () 内的内容
            idx = idx + 1               # 跳过 ")"
            if idx < len(ps) and ps[idx] == "!":
                p = negation(p)          # 否定括号表达式
                idx += 1
        elif c == ")":
            break
    return p
```

为了理解该函数的工作原理，考虑填充后的语句 `ps=1*0->1`。在 while 循环的初始迭代中（`idx = 0`），函数读取语句中的第一个 `1`，将变量 `p` 设置为 `1`，递增索引，并执行下一次迭代。此时 `ps[idx] = '*'`，因此激活了 `c = '*'` 的情况。然后函数递增 `idx` 并调用自身以提取 `ps` 的下一个值 `0`。在调用的函数版本中，仍然执行下一次迭代。此时 `ps[idx] = '-'`（条件符号 `->` 的第一部分），因此激活了 `c = '-'` 的情况。然而，由于当前模式大于 1，while 循环中断，调用的函数版本返回值 `0`，合取运算在原始函数版本中执行。此版本中的模式值为 0，因此，由于我们仍有 `ps[idx] = '-'`，条件运算最终得以执行。通过这种方式，我们确保了合取运算在条件运算之前执行，从而实现了所需的顺序 `(1*0)->1`，而不是顺序 `1*(0->1)`。对填充后的语句 `1*0 + 1` 可以进行类似的分析，该语句被函数解释为 `(1*0)+1`。这里，合取首先通过递归计算，析取最后计算。

以下是逻辑运算的代码。读者可以通过代入值 0,1 来验证这些函数。

```python
def disjunction(p, q):
    return str(min(int(p) + int(q), 1))

def conjunction(p, q):
    return str(int(p)*int(q))

def negation(p):
    return str(1-int(p))

def conditional(p,q):
    return disjunction(negation(p), q)

def biconditional(p,q):
    return conjunction(conditional(p,q), conditional(q,p))
```

以下方案展示了在 `statement2truthtable(stmt)` 的 (i, j) for 循环中对语句 `'(p+q)->pqr'` 的求值过程。

| | j = 0 | j = 1 | j = 2 | 值 |
|---|---|---|---|---|
| i = 1: | (1+q)->1qr' | (1+1)->11r' | (1+1)->111' | 0 |
| i = 2: | (1+q)->1qr' | (1+1)->11r' | (1+1)->110' | 1 |
| i = 3: | (1+q)->1qr' | (1+0)->10r' | (1+0)->101' | 0 |
| i = 4: | (1+q)->1qr' | (1+0)->10r' | (1+0)->100' | 0 |
| i = 5: | (0+q)->0qr' | (0+1)->01r' | (0+1)->011' | 0 |
| i = 6: | (0+q)->0qr' | (0+1)->01r' | (0+1)->010' | 0 |
| i = 7: | (0+q)->0qr' | (0+0)->00r' | (0+0)->001' | 1 |
| i = 8: | (0+q)->0qr' | (0+0)->00r' | (0+0)->000' | 1 |

### 3.4 等价语句

一个对其所有变量值都为真的复合语句称为*重言式*。例如，语句 `p+p'` 是一个重言式；其值始终为 1。一个对其所有变量值都为假的复合语句称为*矛盾式*。一个例子是 `pp'`；其值始终为 0。重言式的否定是矛盾式，反之亦然。以下函数用于检查重言式和矛盾式。它使用函数 `statement2truthtable` 的输出，即 `Atable`、`Ttable` 和 `Ftable`（分别给出所有真值、仅真值和仅假值），并比较表格的长度。例如，如果 `len(Ttable)=len(Atable)`，则该语句是重言式。

```python
def is_tautology(stmt):
    # 如果 Atable 和 Ttable 大小相同则返回 True。
    Atable,Ttable,Ftable = statement2truthtable(stmt)
    return len(Ttable) == len(Atable)          # 如果是重言式则为 True

def is_contradiction(stmt):
    # 如果 Atable 和 Ftable 大小相同则返回 True。
    Atable,Ttable,Ftable = statement2truthtable(stmt)
    return len(Ftable) == len(Atable)          # 如果是矛盾式则为 True
```

```
----------------------- 示例运行 -----------------------
输入：
stmt = '(p->q)(q->r)->(p->r)'
print(is_tautology(stmt,varstring))
----------------------------------------------------------
输出：
True
----------------------------------------------------------
```

### 3.5 有效论证

两个复合命题 $a$ 和 $b$ 被称为*等价*的，记作 $a \equiv b$，如果其中一个命题为真时另一个也为真，也就是说，这两个命题具有完全相同的真值表。例如，命题 $p' + q$ 和 $p \rightarrow q$ 具有相同的真值表，因此是等价的。

判断命题 $a$ 和 $b$ 等价性的另一种方法是检查双条件命题 $a \leftrightarrow b$ 是否恒为真，即它是否是一个重言式。以下函数利用这一思想来测试等价性。它接受一对命题 $a, b$，并对命题 $a \leftrightarrow b$ 应用函数 `is_tautology(stmt)`。

```python
def are_equivalent(a,b):
    stmt = "(" + a + ")<->(" + b + ")"            # 构造双条件命题
    return is_tautology(stmt)
```

```
----------------------------------- 示例运行 -----------------------------------
输入：
print(are_equivalent("(p + q)'", "p'q'"))
print(are_equivalent("(pq)'", "p' + q'"))
print(are_equivalent("p -> q", "q' -> p'"))
print(are_equivalent("p(q + r)", "pq + pr"))
print(are_equivalent("p + qr", "(p + q)(p + r)"))
print(are_equivalent("(p+q)+r", "p+(q+r)"))
print(are_equivalent("(pq)r", "p(qr)"))
-----------------------------------
输出：
True            # 德摩根定律
True            # 德摩根定律
True            # 逆否命题
True            # 分配律
True            # 分配律
True            # 结合律
True            # 结合律
-----------------------------------
```

逻辑中的*论证*是一系列命题 $a_1, a_2, \dots, a_n$（称为*前提*）以及一个命题 $b$（称为*结论*）。如果当所有命题 $a_1, a_2, \dots, a_n$ 为真时 $b$ 也为真，即当合取式 $a_1 a_2 \cdots a_n$ 为真时，该论证被称为*有效的*。图 3.2 以标准形式展示了一些著名的有效论证：前提置于一条线上方，结论置于下方。

| 假言三段论 | 选言三段论 | 肯定前件式 | 否定后件式 |
| :--- | :--- | :--- | :--- |
| $p \rightarrow q$ | $p + q$ | $p \rightarrow q$ | $p \rightarrow q$ |
| $q \rightarrow r$ | $p'$ | $p$ | $q'$ |
| $p \rightarrow r$ | $q$ | $q$ | $p'$ |

图 3.2 有效论证

以下程序接受一个由前提列表和结论（最后一个元素）组成的论证，如果论证有效则返回 True，否则返回 False。

```python
def isvalid(argument):
    argument = argument.replace(" ","")
    premises, conclusion = argument.split(";")
    premises = premises.split(",")
    for i in range(len(premises)):
        premises[i] = "(" + premises[i] + ")"
    premise = "".join(premises)
    stmt = premise + "->(" + conclusion + ")"
    if is_tautology(stmt): return "valid"
    return "not valid"
```

示例运行

```
输入：
arg1 = ["p->q","q->r","p->r"]
arg2 = ["p+q","p'","q"]
arg3 = ["p->q","p","q"]
arg4 = ["p->q","q'","p'"]
arg5 = ["p->q","q","p"]
arg6 = ["p+q","q","p"]
arg7 = ["p->q","p'","q"]
arg8 = ["p'->q","pq","q'"]
args = [arg1,arg2,arg3,arg4,arg5,arg6,arg7,arg8]

for i in range(len(args)):
    print('arg',i+1,isvalid(args[i]))
```

```
输出：
arg 1 valid       # 假言三段论
arg 2 valid       # 选言三段论
arg 3 valid       # 肯定前件式
arg 4 valid       # 否定后件式（逆否命题）
arg 5 not valid
arg 6 not valid
arg 7 not valid
arg 8 not valid
```

### 3.6 析取范式

在本节和下一节中，我们将构建与函数 `statement2truthtable(stmt)` 功能相反的函数，因为它们接受一组真值作为输入，并输出具有这些真值的命题。这在计算机科学的逻辑电路设计中很有用，逻辑电路是具有输入和输出值为 1（高电压）和 0（无电压）的晶体管电路。

第一个这样的函数 `tvals2conj` 接受一个值字符串 `valcombo` 和一个变量字符串 `varstring`，并生成一个恰好对这些值为真的合取式。例如，如果 `varstring = ''pqr''` 且 `valcombo = ''101''`，则函数返回 `varstring = ''pq'r''`。

```python
def tvals2conj(varstring,valcombo):
    # 恰好对 valcombo 中的值组合为真
    conj = ''
    for i in range(len(varstring)):
        conj = conj + varstring[i]          # 附加变量
        if valcombo[i] == '0':              # 假值？
            conj = conj + "'"               # 额外附加一个否定
    return conj
```

```
----------------------------- 示例运行 -----------------------------
输入：
varstring = "pqrstuvwxy"
valcombo = "1010101010"
print(tvals2conj(varstring,valcombo))
-----------------------------------------------------------------------
输出：
pq'rs'tu'vw'xy'   # 恰好对 valcombo "1010101010" 中的值为真
-----------------------------------------------------------------------
```

函数 `disj_of_conj` 接受一个变量字符串和一个由逗号分隔的零一组合字符串，并返回一个对每个这些序列都为真的命题。它通过构造对每个零一组合为真的合取式的析取来实现这一点。

```python
def disj_of_conj(varstring,valcombos):
    disj = ''
    valcombos = valcombos.split(',')
    for combo in valcombos:                 # 遍历所需的组合
        conj = tvals2conj(varstring,combo)
        disj = disj + ' + ' + conj # 构造析取式；填充 + 号
    return disj[3:]                         # 移除第一个填充的 +
```

```
----------------------------- 示例运行 -----------------------------
输入：
varstring = "pqr"
valcombos = "100,111,101"
print(disj_of_conj(varstring,valcombos))
-----------------------------------------------------------------------
输出：
pq'r' + pqr + pq'r    # 对每个 valcombo 为真；对其他所有组合为假
-----------------------------------------------------------------------
```

在示例运行中，命题 ''pq'r'' 恰好对组合 ''100'' 为真，''pqr'' 恰好对组合 ''111'' 为真，而 ''pq'r'' 恰好对组合 ''101'' 为真。因此，析取式 ''pq'r'+pqr+pq'r'' 对这些组合中的每一个都为真，而对其他组合为假。这种形式的命题称为*基本合取式的析取*。

以下函数接受任何命题，并返回一个等价的命题，该命题是基本合取式的析取，称为该命题的*析取范式*。它接受真值表 `Ttable` 的行（不包括表头），将它们连接成一个由逗号分隔的值组合字符串，并将该字符串传递给 `disj_of_conj`。包含打印语句以说明程序的进展。

```python
def disjunctive_form(stmt):
    stmt = stmt.replace(" ","")                    # 移除空白
    varstring = tl.get_vars(stmt)[1]                # 字符串形式
    Ttable = statement2truthtable(stmt)[1][1:]      # 仅真值行
    print('Ttable',Ttable)
    truecombos = ','.join(Ttable)                   # 将表转换为字符串
    print('truecombos',truecombos)                   # 用于观察
    return disj_of_conj(varstring,truecombos)
```

```
----------------------------- 示例运行 -------------------------------
输入：
stmt = "((p+q+r)->qr')<->(pq)"
disj = disjunctive_form(stmt)
print('disunctive form:',disj)
-----------------------------------------------------------------------
输出：
Ttable:     ['1101', '1011', '1001', '0111', '0011']
truecombos: 1101,1011,1001,0111,0011
disunctive form: pqr' + pq'r + pq'r' + p'qr + p'q'r
-----------------------------------------------------------------------
```

### 3.7 合取范式

函数 `tvals2disj(varstring,valcombo)` 是函数 `tvals2conj(varstring,valcombo)` 的类似物。它接受一个变量字符串 `varstring` 和一个由 1 和 0 组成的字符串 `valcombo`，并生成一个对这些 `valcombo` 恰好为假的析取式。

## 整数的性质

本章我们将探讨整数的性质，特别关注素数。本章中的函数构成了 `Logic.py` 模块。该模块以如下代码开头：

```
----------------------------- Number.py -----------------------------
import math as ma                          # Python package
import Tools as tl
-----------------------------------------------------------------------
```

### 4.1 数制

回顾一下，十进制整数由一系列表示数字的数码表示，每个数码乘以10的相应幂次。例如，

$1234567 = \underline{1} \cdot 10^6 + \underline{2} \cdot 10^5 + \underline{3} \cdot 10^4 + \underline{4} \cdot 10^3 + \underline{5} \cdot 10^2 + \underline{6} \cdot 10^1 + \underline{7} \cdot 10^0$。

我们给数码加了下划线以突出它们在展开式中的作用。数码的位置决定了10的幂次。然而，数字10本身并没有什么特别之处。实际上，任何大于1的整数都可以作为基数。例如，在5进制中，同一个数可以表示为

$304001232_5 = \underline{3} \cdot 5^8 + \underline{2} \cdot 5^6 + \underline{1} \cdot 5^3 + \underline{2} \cdot 5^2 + \underline{3} \cdot 5^1 + \underline{2} \cdot 5^0$。

这里我们使用下标来表示基数，对于十进制则省略。对于5进制，可用的数码是0–4。对于2进制，即所谓的“二进制系统”，只允许使用数码0和1。

这使得二进制数非常适合计算机计算，因为标准计算机使用双态技术。数字1234567的二进制表示是100101101011010000111。

要将一个数 $n$ 从十进制转换为 $b$ 进制，需要反复除以 $b$；余数就是所需的 $b$ 进制数码。为了说明，考虑7进制展开式

$n = d_4 \cdot 7^4 + d_3 \cdot 7^3 + d_2 \cdot 7^2 + d_1 \cdot 7^1 + d_0 \cdot 7^0$。

将 $n$ 除以7得到

$n = q_0 \cdot 7 + d_0$，其中 $q_0 = d_4 \cdot 7^3 + d_3 \cdot 7^2 + d_2 \cdot 7^1 + d_1$。

除法中的数 $q_0$ 是商，数码 $d_0$ 是余数，是一个介于0和 $b - 1$ 之间的数（包含0和 $b - 1$）。将 $q_0$ 除以7得到下一个数码 $d_1$：

$q_0 = q_1 \cdot 7 + d_1$，其中 $q_1 = d_4 \cdot 7^2 + d_3 \cdot 7^1 + d_2$。

这个过程持续进行，直到所有数码都被生成。

通常使用大写字母表示10–36进制。在计算机科学中特别重要的是16进制或十六进制系统，它使用数码0–9和字母A–F。这里A代表数字10，B代表数字11，依此类推。数字1234567的十六进制表示是

$12D687_{16} = 1 \cdot 16^5 + 2 \cdot 16^4 + 13 \cdot 16^3 + 6 \cdot 16^2 + 8 \cdot 16^1 + 7 \cdot 16^0$。

对于大于36的基数，也可以使用小写字母，但这同样有限制。或者，可以使用列表来表示数码。例如，十进制数1234567在99进制下的展开式为

$\underline{1} \cdot 99^3 + \underline{26} \cdot 99^2 + \underline{95} \cdot 99^1 + \underline{37} \cdot 99^0$。

可以用数码列表 $[1, 26, 95, 37]$ 来表示，其中需要在某处注明基数是99，例如将其附加在列表的开头。

本节中的函数结合了这两种思想。第一个函数 `value_to_digits(n,b)` 接受一个正整数 $n$（我们将在本节中始终称其为*值*）和一个基数 $b$，并返回数码列表，其中基数作为列表的第一个成员。该函数使用了第1章讨论的地板除法运算符 `%` 和取模运算符 `//`。

```
def value_to_digits(n, b):
    # returns the base b digit list of the value n
    if n == 0:
        return [0]
    base_digit_list = []
    while n > 0:
        digit = n % b                  # digit is remainder
        base_digit_list = [digit] + base_digit_list  # attach digit
        n = n // b
    base_digit_list = [b] + base_digit_list
    return base_digit_list
```

```
----------------------------- Sample Run -----------------------------
n = 12345678901234567890
b = 2025
print(value_to_digits(n,b))
-----------------------------------------------------------------------
Output:
[2025, 362, 1150, 1666, 1308, 268, 1440]    # b the first entry
-----------------------------------------------------------------------
```

要获得以基数幂次形式表示的显式展开式，可以使用以下函数：

```
def digits_to_expansion(base_digit_list):
    # converts a base b digit list to a base b expansion
    expansion = ''
    b = base_digit_list[0]
    digits = base_digit_list[1:]    # extract base
    L = len(digits)
    for i in range(L):
        exp = str(L-i-1)
        digit = digits[i]            # get a digit from list
        if digit == 0: continue
        # attach current digit*b^power to expansion:
        if exp == '0':
            expansion = expansion+ ' ' +str(digit)
        elif exp == '1':
            expansion = expansion+ ' ' +str(digit)+ '*' +str(b)
        else:
            expansion = expansion+ ' ' +str(digit)+ '*' + \
                str(b) + '^' + exp
    return expansion[3:]             # remove last padded '+'
```

```
----------------------------- Sample Run -----------------------------
Input:
[2025, 362, 1150, 1666, 1308, 268, 1440]    # base = 2025
-----------------------------------------------------------------------
Output:
362*2025^5 + 1150*2025^4 + 1666*2025^3 + 1308*2025^2 + 268*2025^1
+ 1440*2025^0
-----------------------------------------------------------------------
```

函数 `digits_to_value` 是函数 `value_to_digits` 的逆操作。它接受一个数码列表和一个基数，并返回一个值。请注意，数码值必须小于基数，因为前者是除以后者的余数。该函数使用Python函数 `eval()` 来获取值。

---

例如，如果 `varstring = ''pqr''` 且 `valcombo = ''110''`，则函数返回 `''p'+q'+r'`

```
def tvals2disj(varstring,valcombo):
    #false precisely for valcombo
    var_list = list(varstring)
    valcombo = list(valcombo)
    for i in range(len(var_list)):
        if valcombo[i] == '1':
            var_list[i] = var_list[i] + "'" + " "           # negate
        else:
            var_list[i] = var_list[i] + " " + " "
    disj = '+'.join(var_list)
    return disj[:len(disj)-3]           # remove last padded plus sign
```

```
----------------------------- Sample Run -----------------------------
Input:
varstring = "pqrstuvwxy"
valcombo = "1010101010"
print(tvals2disj(varstring,valcombo))
-----------------------------------------------------------------------
Output:
p'+q+r'+s+t'+u+v'+w+x'+y     # false exactly for combo "1010101010"
-----------------------------------------------------------------------
```

函数 `conj_of_disj(varstring,valcombos)` 接受一个变量字符串和一个值组合字符串，并返回一个语句，该语句对于这些组合中的每一个都为假，且仅对这些组合为假。它通过构造对于这些值组合为假的析取式的合取来实现这一点。

```
def conj_of_disj(varstring,valcombos):
    conj = ''
    valcombos = valcombos.split(',')
    for combo in valcombos:              # run through desired combos
        disj = tvals2disj(varstring,combo) #
        conj = conj + '(' + disj + ')'    # form the disjunction
    return conj
```

```
----------------------------- Sample Run -----------------------------
Input:
varstring = "pqr"
valcombos = "100,111,101"
print(conj_of_disj(varstring,valcombos))
-----------------------------------------------------------------------
Output:
(p' + q + r)(p' + q' + r')(p' + q + r')
-----------------------------------------------------------------------
```

在示例运行中，语句 `''(p'+q+r)''` 恰好对于组合 `''100''` 为假，`''(p'+q'+r')''` 恰好对于组合 `''111''` 为假，而 `''(p'+q+r')''` 恰好对于组合 `''101''` 为假。因此，合取式 `''(p'+q+r)(p'+q'+r')(p'+q+r')''` 对于这些组合中的每一个都为假，且仅对这些组合为假。形如 `''(p'+q+r)(p'+q'+r')(p'+q+r')''` 的语句被称为*基本析取式的合取*。

以下函数接受一个语句，并返回一个等价的语句，该语句是基本析取式的合取，称为该语句的*合取范式*。

```
def conjunctive_form(stmt):
    stmt = stmt.replace(" ","")           # remove white space
    varstring = tl.get_vars(stmt)[1]       # string form
    Ftable = statement2truthtable(stmt)[2][1:]  # false rows only
    false_combos = ','.join(Ftable)
    return conj_of_disj(varstring,false_combos)
```

示例运行

```
Input:
stmt = "((p+q+r)->qr')<->(pq)"
print(conjunctive_form(stmt))
```

```
Output:
(p' + q' + r')(p + q' + r)(p + q + r)
```

def digits_to_value(base_digit_list):
    ex = digits_to_expansion(base_digit_list)
    ex = ex.replace('^','**')    # eval 使用 ** 进行幂运算
    return eval(expansion)

---------------------------------- 示例运行 ----------------------------------
输入：
b = 2025
base_digit_list = [2025,362, 1150, 1666, 1308, 268, 1440]
value = digits_to_value(base_digit_list)
print(value)
--------------------------------------------------------------------------------
输出：
12345678901234567890
--------------------------------------------------------------------------------

下面的函数 `value_to_symbols(n,b)` 是函数 `value_to_digits` 的字符串版本。它将一个正整数（值）`n` 转换为一个数字符号字符串。这仅适用于 `b ≤ 62`，即可用符号的数量。

def value_to_symbols(n,b): # 将值 n 转换为符号字符串
    if b > 62: return              # 没有足够的可用数字符号
    digits = value_to_digits(n,b)          # 获取数字列表
    digit_symbols = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ' \
                   + 'abcdefghijklmnopqrstuvwxyz'
    symbolstring = ''
    for digit in digits:        # 用其符号替换每个数字
        symbolstring = symbolstring + digit_symbols[digit]
    return symbolstring

---------------------------------- 示例运行 ----------------------------------
输入：
n = 12345678901234567890
print(value_to_symbols(n,2))
print(value_to_symbols(n,8))
print(value_to_symbols(n,16))
print(value_to_symbols(n,62))
--------------------------------------------------------------------------------
输出：
1010101101010100101010011000110011101011000111110000101011010010
1255245230635307605322
AB54A98CEB1F0AD2
EhzL6HwZ5ow
--------------------------------------------------------------------------------

函数 `symbols_to_value` 是 `value_to_symbols(n,b)` 的逆操作。它将一个基数 `b ≤ 62` 的符号字符串转换为一个正整数（值）。该函数使用 `index` 方法在 `digit_symbols` 列表中查找符号的位置，该位置即为该数字的数值。

def symbols_to_value(symbolstring,b):
    # 将基数为 b 的符号字符串转换为其数值
    digit_symbols = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ' \
                    + 'abcdefghijklmnopqrstuvwxyz'
    digit_list = []
    for symbol in symbolstring:
        index = digit_symbols.index(symbol)    # 符号的位置
        digit_list.append(index)
    return digits_to_value([b]+digit_list)    # 将基数附加到列表

----------------------------- 示例运行 -----------------------------
输入：
print(symbols_to_value('AB54A98CEB1F0AD2',16))
-----------------------------------------------------------------------
输出：
12345678901234567890
-----------------------------------------------------------------------

本节的最后一个函数是前两个函数的组合。它将一个基数为 *a* 的数字字符串转换为一个基数为 *b* 的数字字符串。该示例表明其可能用于传输安全消息。在此场景中，发送方和接收方都持有密钥（*a*, *b*），这是一对用于“锁定”和“解锁”消息的数字。通常，消息以数字和大写字母书写，其值 ≤36。然后选择基数 *a* 和 *b* 大于 36。示例运行符合这些限制。

def base2base(symbolstring,a,b):
    n = symbols_to_value(symbolstring,a)
    return value_to_symbols(n,b)

----------------------------- 示例运行 -----------------------------
输入：
a = 52; b = 62
message = 'THEFILESMUSTBEDELETED'
print(message)
coded_message = base2base(message,a,b)
print(coded_message)
decoded_message = base2base(coded_message,b,a)
print(decoded_message)
-----------------------------------------------------------------------
输出：
THEFILESMUSTBEDELETED                          # 原始消息
rwjLPPTCo27P9yZD4Zhx                           # 编码后的消息
THEFILESMUSTBEDELETED                           # 接收方解码后的消息
-----------------------------------------------------------------------

### 4.2 整除性

如果存在一个整数 $q$ 使得 $a = qb$，则称整数 $b$ *整除* 整数 $a$。整数 $b$ 和 $q$ 被称为 $a$ 的*除数*或*因子*。例如，$\pm a$ 和 $\pm 1$ 总是 $a$ 的除数。$a > 0$ 的除 $a$ 和 $1$ 以外的正除数被称为*真除数*。注意，$a = qb$ 的真除数 $b$ 必须满足不等式 $b \le a/2$。事实上，如果反向不等式成立，我们将有 $a < 2b \le qb = a$。如果 $b$ 整除 $a$，我们写作 $b \mid a$；否则写作 $b \nmid a$。因此 $3 \mid 15$ 但 $4 \nmid 15$。

没有真除数的正整数被称为*素数*；否则，被称为*合数*。素数在纯数学中占有重要地位，并在密码学中有重要应用。

这是一个简单的程序，通过检查所有 $b \le a/2$ 是否满足 $a \% b = 0$ 来计算一个数 $a > 0$ 的所有真除数。当然，这对于在慢速计算机上处理大数来说效率很低。

def generate_divisors(a):
    divisors = []
    for b in range(2,int(a/2)+1):
        if a%b == 0:                    # b | a ?
            divisors.append(b)          # 是，添加除数
    divisors = list(set(divisors))      # 消除重复项
    return sorted(divisors)             # 排序以便清晰

--------------------- 示例运行 ---------------------
输入：
print(generate_divisors(2**5*3**6))
------------------------------------------------------
输出：
[2, 3, 4, 6, 8, 9, 12, 16, 18, 24, 27, 32, 36, 48, 54, 72, 81, 96,
108, 144, 162, 216, 243, 288, 324, 432, 486, 648, 729, 864, 972,
1296, 1458, 1944, 2592, 2916, 3888, 5832, 7776, 11664]
------------------------------------------------------

### 4.3 扩展欧几里得算法

一对整数 $a, b$ 的*最大公约数*或 *gcd* 是一个正整数 $g$，具有以下性质：

- $g$ 整除 $a$ 和 $b$，
- 如果 $d$ 整除 $a$ 和 $b$，那么 $d$ 整除 $g$。

$a$ 和 $b$ 的 gcd 记作 $\gcd(a, b)$。我们还定义 $\gcd(-a, b) = \gcd(a, -b) = \gcd(-a, -b) = \gcd(a, b)$。

*标准欧几里得算法*是计算 gcd 的一种方法。该算法接受一对正整数 $a > b$，并计算一系列商 $q_1, q_2, \dots, q_n$ 和一系列余数 $r_0, r_1, \dots, r_{n+1}$，满足以下等式：

$$\begin{aligned} r_0 &= a \quad r_1 = b \\ r_2 &= r_0 - q_1 r_1, \quad 0 < r_2 < r_1 \\ &\vdots \\ r_{k+1} &= r_{k-1} - q_k r_k, \quad 0 < r_{k+1} < r_k \tag{4.1} \\ &\vdots \\ r_{n-2} &= r_n - q_{n-1} r_{n-1}, \quad 0 < r_n < r_{n-1} \\ r_{n-1} &= r_{n+1} - q_n r_n, \quad 0 = r_{n+1} < r_n. \end{aligned}$$

方程 $r_{k+1} = r_{k-1} - q_k r_k$ 可以改写为 $r_{k-1} = q_k r_k + r_{k+1}$，这是对数对 $(r_{k-1}, r_k)$ 应用除法算法，从而生成新的数对 $(q_k, r_{k+1})$。由于整数 $r_k$ 是非负且严格递减的，不等式 $0 \le r_{k+1} < r_k$ 必然最终终止于余数为 0。如果我们令 $n$ 是使得 $r_{n+1} = 0$ 的最小整数，那么

$$\begin{aligned} r_{n-1} &= q_n r_n, \\ r_{n-2} &= r_n - q_{n-1} q_n r_n = (1 - q_{n-1} q_n) r_n \\ &\vdots \end{aligned}$$

通过这些计算可以证明，$r_n$ 整除所有之前的 $r_k$，特别是整除 $a$ 和 $b$。此外，如果 $d$ 整除 $a$ 和 $b$，那么计算 (4.1) 表明 $d$ 整除所有后续的 $r_k$，特别是整除 $r_n$。因此 $r_n$ 是 $a$ 和 $b$ 的 gcd。

Python 模块 `math` 有一个函数 `gcd`，用于计算一对整数的 gcd。以下示例展示了其工作方式。

输入：
import math
g1 = math.gcd(63,27)
g2 = math.gcd(-63,27)
g3 = math.gcd(63,-27)
g4 = math.gcd(-63,-27)
print(g1,g2,g3,g4)
输出：
9 9 9 9

我们将不使用此函数，而是从头开始开发欧几里得算法的一个扩展。

*扩展欧几里得算法*的工作方式类似于欧几里得算法，但增加了两个额外的序列 $s_0, s_1, \dots$ 和 $t_0, t_1, \dots$。它们与商和余数序列的交互如下，我们假设 $a, b > 0$：

$$\begin{aligned} r_0 &= a & r_1 &= b \\ s_0 &= 1 & s_1 &= 0 \\ t_0 &= 0 & t_1 &= 1 \\ &\vdots & & \end{aligned}$$
$$\begin{aligned} r_{k+1} &= r_{k-1} - q_k r_k, & 0 < r_{k+1} < r_k \\ s_{k+1} &= s_{k-1} - q_k s_k, & & \\ t_{k+1} &= t_{k-1} - q_k t_k. & & \end{aligned}$$

注意，初始时
$$r_0 = s_0 a + t_0 b \text{ 且 } r_1 = s_1 a + t_1 b.$$

此外，在任何阶段，如果
$$r_{k-1} = s_{k-1} a + t_{k-1} b \text{ 且 } r_k = s_k a + t_k b,$$
那么
$$r_{k+1} = s_{k+1} a + t_{k+1} b.$$
事实上，根据 (4.2)
$$r_{k+1} = r_{k-1} - q_k r_k,$$
并且
$$\begin{aligned} s_{k+1} a + t_{k+1} b &= (s_{k-1} - q_k s_k) a + (t_{k-1} - q_k t_k) b \\ &= s_{k-1} a + t_{k-1} b - q_k (s_k a + t_k b) \\ &= r_{k-1} - q_k r_k \\ &= r_{k+1}. \end{aligned}$$

通过数学归纳法可知，方程 $r_k = s_k a + t_k b$ 对所有 $k$ 成立。特别地，由于 $a$ 和 $b$ 的 gcd 是 $r_n$，我们看到 gcd 可以表示为 $s_n a + t_n b$。整数 $s_n$ 和 $t_n$ 被称为 $a$ 和 $b$ 的 *Bézout 系数*。

以下是计算序列 $r_n, s_n, t_n$ 的代码。它实现了 (4.2) 中的方程。

### 4.3 扩展欧几里得算法

```python
def div_alg(a,b):
    return a // b, a%b

def extended_gcd_pos(a,b):          # assumes a,b > 0
    r0 = a; r1 = b
    s0 = 1; t0 = 0
    s1 = 0; t1 = 1
    q = ' '; display = []           # initialize
    while True:
        if r1 == 0:
            return [r0, s0, t0]     # gcd and Bezout coefficients
        q,r2 = div_alg(r0,r1)       # r0 = q*r1 + r2
        s2 = s0 - q*s1
        t2 = t0 - q*t1
        r0 = r1; r1 = r2            # shift
        s0 = s1; s1 = s2            # shift
        t0 = t1; t1 = t2
```

```
----------------------------- 示例运行 -----------------------------
输入：
a = 12356; b = 68
g,s,t = extended_gcd(a,b)
print(g,s,t)
-----------------------------------------------------------------------
输出：
4, -7, 1272
-----------------------------------------------------------------------
```

函数 `print_Bezout` 用于打印贝祖等式。

```python
def print_Bezout(inputlist,g,coefflist):
    Bezout = ''
    for i in range(len(inputlist)):
        coeff = tl.add_parens(str(coefflist[i]))
        integer = tl.add_parens(str(inputlist[i]))
        Bezout = Bezout + '('+ coeff +')*('+ integer +')+'
    Bezout = Bezout[0:len(Bezout)-1]   # remove last '+'
    print(str(g) + ' = ' + Bezout)
```

```
----------------------------- 示例运行 -----------------------------
输入：
a = 12356
b = 68
g,s,t = extended_gcd(a,b)
inputlist = [a,b]
coefflist = [s,t]
print_Bezout(inputlist,g,coefflist)
-----------------------------------------------------------------------
输出：
4 = (-7)*(12356)+(1272)*(68)
-----------------------------------------------------------------------
```

我们可以通过将函数 `extended_gcd_pos` 应用于 $a$ 和 $b$ 的绝对值来移除 $a$ 和 $b$ 必须为正数的限制，从而得到 $g = s|a| + t|b|$，然后分情况讨论。例如，若 $a < 0$ 且 $b > 0$，则该等式变为 $g = (-s)a + tb$，从而得到此情况下的贝祖表示。以下是代码：

```python
def extended_gcd(a,b):          # general integers a, b; returns g,s,t
    if a == 0 and b == 0:
        return [0,0,0]           # 0 = 0*0 + 0*0
    if a == 0 and b >= 0:
        return [b,0,1]           # b = 0*0 + 1*b
    if a >= 0 and b == 0:
        return [a,1,0]           # a = 1*a + 0*b
    if a < 0 and b < 0:
        g,s,t = extended_gcd_pos(-a,-b)  # g = s(-a) + t(-b)
        return [g, -s, -t]       # g = (-s)a + (-t)b
    if a < 0 and b >= 0:
        g,s,t = extended_gcd_pos(-a,b)   # g = s(-a) + tb
        return [g, -s, t]        # g = (-s)a + tb
    if a >= 0 and b < 0:
        g,s,t = extended_gcd_pos(a,-b)   # g = sa + t(-b)
        return [g, s, -t]        # g = sa + (-t)b
    if a >= 0 and b >= 0:
        g,s,t = extended_gcd_pos(a,b)    # g = sa + tb
    return [g, s, t]
```

```
----------------------------- 示例运行 -----------------------------
输入：
a = 12356; b = -68
g,s,t = extended_gcd(a,b)
inputlist = [a,b]
coefflist = [s,t]
print_Bezout(inputlist,g,coefflist)
-----------------------------------------------------------------------
输出：
4 = (-7)*(12356) + (-1272)*(-68)
-----------------------------------------------------------------------
```

### 4.4 多重扩展欧几里得算法

最大公约数的概念可以扩展到两个以上的数。例如，$\gcd(a, b, c)$ 被定义为三个数 $a$、$b$ 和 $c$ 的最大公约数。由此可得

$$\gcd(a, b, c) = \gcd(\gcd(a, b), c)$$

读者可以轻松验证这一点。此外，存在整数 $u, v, x, y$ 使得

$\gcd(\gcd(a, b), c) = \gcd(a, b)u + cv, \quad \gcd(a, b) = ax + by,$

由此我们得到三个整数的贝祖等式：

$\gcd(a, b, c) = (ax + by)u + cv = axu + byu + cv.$

更一般地，有公式

$\gcd(a_1, a_2, \ldots, a_n) = \gcd(\gcd(a_1, a_2), a_3 \ldots, a_n). \qquad (4.5)$

这可以通过数学归纳法验证。

上述公式暗示了以下算法：首先计算 $\gcd(a_1, a_2)$ 及其贝祖系数，然后计算 $\gcd(\gcd(a_1, a_2), a_3)$ 及其系数，依此类推。每个阶段的系数都根据前一阶段的系数计算，如上例所示。最终，会得到最大公约数和系数列表 $[s_1, s_2, \ldots]$，它们满足以下等式

$\gcd(a_1, a_2, \ldots, a_n) = a_1s_1 + a_2s_2 + \cdots + a_ns_n. \qquad (4.6)$

函数 `multi_extended_gcd(ilist)` 递归地实现了该算法。用户以整数列表 $a_1, a_2, \ldots, a_n$ 的形式输入变量。系数和连续的最大公约数由递归函数 `get_coeffs` 生成。

```python
def multi_extended_gcd(inputlist):
    global coefflist
    n = len(inputlist)
    coefflist = ['' for x in range(n)]    # make empty list
    coefflist[0] = 1                       # initialize active part of list
    get_coeffs(inputlist)                  # implement the recursion
    g = 0
    for i in range(len(inputlist)):        # get gcd from coefficients
        g = g + coefflist[i]*inputlist[i]
    return g,coefflist

def get_coeffs(inputlist):
    global coefflist
    n = len(inputlist)
    a = inputlist[0]                       # first 2 entries of current list
    b = inputlist[1]
    G = extended_gcd(a,b)                  # latest gcd with coefficients
    x = G[1]; y = G[2]                     # coefficients of a, b
    i = 0
    while coefflist[i] != '':              # update coefficients
        coefflist[i] = x*coefflist[i]
        i = i+1
    coefflist[i] = y                       # attach new coeff at end
    if n == 2: return coefflist            # finished
    inputlist = inputlist[1:]          # otherwise replace 1st entry
    inputlist[0] = G[0]                # with latest gcd
    get_coeffs(inputlist)              # and do the process again
```

```
----------------------------------- 示例运行 -----------------------------------
输入：
inputlist =  [24,-16,20,14,-21]    # find gcd of these
g,coefflist = multi_extended_gcd(inputlist)
print_Bezout(inputlist,g,coefflist)
---------------------------------------------------------------------------------
输出：
1 = (-60)*(24)+(-60)*(-16)+(30)*(20)+(-10)*(14)+(-1)*(-21)
---------------------------------------------------------------------------------
```

以下是 $n = 4$ 时该方案的执行过程：

```
---------------------------------------------------------------------------------
# 原始输入列表                      # 初始系数列表
[a1,a2,a3,a4]                      [1,0,'','']

# 下一个列表                        # 下一个系数列表
[a12,a3,a4]                        [x1,y1,'','']
(a12 = a1*x1+a2*y1)

[a123,a4]                          [x1*x2,y1*x2,y2,'']
(a123 = a12*x2+a3*y2= a1*x1*x2+a2*y1*x2+a3*y2)

# 最终列表                          # 最终列表
[a1234]                            [x1*x2*x3,y1*x2*x3,y2*x3,y3]
(a1234 = a123*x3+a4*y3 = a1*x1*x2*x3+a2*y1*x2*x3+a3*y2*x3+ a4*y3)
---------------------------------------------------------------------------------
```

### 4.5 最小公倍数

一对正整数 $m, n$ 的*最小公倍数*（lcm）是能被 $m$ 和 $n$ 同时整除的最小正整数 $k$。我们稍后将证明

$$\text{lcm}(m, n) \cdot \text{gcd}(m, n) = mn. \tag{4.7}$$

例如，

$$\text{lcm}(4, 6) \cdot \text{gcd}(4, 6) = 12 \cdot 2 = 4 \cdot 6.$$

以下函数返回最小公倍数。它使用了公式 (4.7) 和函数 `math.gcd`。

```python
def lcm(m,n):
    g = ma.gcd(m,n)
    return m*n//g
```

正整数序列 $a_1, a_2, \dots, a_n$ 的*最小公倍数*，记为 $\text{lcm}(a_1, a_2, \dots, a_n)$，是能被每个 $a_k$ 整除的最小正整数。以下函数接受一个整数列表并返回其最小公倍数。

```python
def listlcm(inputlist):
    m = inputlist[0]                # initialize
    for k in range(1,len(inputlist)):
        m = lcm(m,inputlist[k])
    return m

# 示例运行
输入：
print(listlcm([2,3,6,9]))

输出：
18
```

我们将在第 4.7 节讨论的素数分解定理的背景下重新审视这些概念。

### 4.6 埃拉托斯特尼筛法

埃拉托斯特尼筛法是一种生成所有不超过某个指定整数 $N$ 的素数的算法。涉及的步骤如下：首先，列出从 2 到 $N$ 的所有整数。接下来，删除所有大于 2 的 2 的倍数。这剩下

2, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29, 31, 33, 35, 37, 39, 41, 43, 45, ...

接下来删除所有大于 3 的 3 的倍数，得到

2, 3, 5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35, 37, 41, 43, 47, 49, ...

由于 4 的倍数已被删除，下一步是删除除 5 本身以外的所有 5 的倍数，得到

2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 49, ...

这个过程持续进行，直到只剩下素数。请注意，在删除素数 $p$ 的所有倍数 $mp$ 时，无需考虑 $m < p$ 的值，因为所有这些倍数要么是素数（因此可以忽略），要么包含一个更小的素因子 $q < p$，而这种情况已经处理过了。例如，要删除 7 的所有倍数 $2 * 7$, $3 * 7$, $4 * 7$, $5 * 7$, $6 * 7$, ...，可以从 $7 * 7$ 开始。该方法以古希腊数学家埃拉托斯特尼的名字命名，他生活在公元前三世纪。

函数 `sieve(N)` 实现了该算法。它首先创建一个由 1 和 0 组成的列表 `marks`，其性质是 `marks(k)=1` 当且仅当 $k$ 是素数。

```python
def sieve(N):                                    # returns all primes <= N
    marks = [1 for i in range(N+1)]
    k = 2
    while (k*k <= N):
        if marks[k] == 1:                         # if k is prime
            for i in range(k*k,N+1,k): # mark by 0 all the multiples
                marks[i] = 0                      # k*k, (k+1)*k,...
        k += 1
    primes = []
    for k in range(2,len(marks)):
        if marks[k] == 1:
            primes.append(k)                      # attach prime
    return primes
```

---------------------------------- 示例运行 ----------------------------------
输入：
print(sieve(500))
----------------------------------
输出：
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61,
67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137,
139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199,
211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, 277,
281, 283, 293, 307, 311, 313, 317, 331, 337, 347, 349, 353, 359,
367, 373, 379, 383, 389, 397, 401, 409, 419, 421, 431, 433, 439,
443, 449, 457, 461, 463, 467, 479, 487, 491, 499]
----------------------------------

### 4.7 算术基本定理

标题中的定理，也称为*唯一素因子分解定理*，断言每个整数 $N \ge 2$ 都可以唯一地写成如下形式的乘积

$N = p_1^{e_1} p_2^{e_2} \cdots p_m^{e_m}$，

其中 $p_j$ 是素数，$p_1 < p_2 \dots < p_m$，且 $e_j$ 是正整数。该定理可以通过数学归纳法来证明。以下函数返回 $N$ 的素因子分解。

```python
def prime_factorization(N):
    prime_list = sieve(N//2+1)    # get primes less than N/2 + 1
    exponents = []
    primes = []
    for i in range(len(prime_list)):    # run through the primes
        p = prime_list[i]
        e = 0                            # initialize exponent for this prime
        while N % p == 0:                # if prime p divides N,
            N = N/p                      # keep dividing it out,
            e = e+1                      # and update the exponent.
        if e != 0:                       # if p divided N,
            primes.append(p)             # include it,
            exponents.append(e)          # and its exponent.
    return primes, exponents

def print_factorization(primes,exponents):
    P = ''                              # string for prime factorization
    for i in range(len(primes)):
        p = primes[i]
        e = exponents[i]
        if e > 1:
            P = P + '('+ str(p) +'^'+ str(e) +')*'
        else:
            P = P + str(p) + '*'
    print(P[:len(P)-1])
```

```
----------------------------- 示例运行 -----------------------------
输入：
N = 300042
primes,exponents = prime_factorization(N)
print(primes,exponents)
print_factorization(primes,exponents)
-----------------------------------------------------------------------
输出：
[2, 3, 79, 211] [1, 2, 1, 1]
2 * 3^2 * 79 * 211
-----------------------------------------------------------------------
```

算术基本定理与正整数 $a, b$ 的最大公约数和最小公倍数的概念有着有趣的联系。为了说明这一点，将它们的素因子分解写为

$a = q_1^{d_1} q_2^{d_2} \cdots q_n^{d_n}$ 和 $b = q_1^{e_1} q_2^{e_2} \cdots q_n^{e_n}$，

其中 $q$ 是 $a$ 和 $b$ 中所有的素数，但现在其中一些指数可能为零。不难验证

$$\gcd(a, b) = q_1^{x_1} q_2^{x_2} \cdots q_n^{x_n} \quad \text{且} \quad \operatorname{lcm}(a, b) = q_1^{y_1} q_2^{y_2} \cdots q_n^{y_n}$$

其中 $x_j = \min(d_j, e_j)$ 且 $y_j = \max(d_j, e_j)$。由于 $x_j + y_j = d_j + e_j$（可通过分情况讨论证明），因此可得 $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = ab$，如前所述。

### 4.8 模算术

设 $m$, $a$, 和 $b$ 是整数，且 $m \ge 2$。如果 $m$ 整除 $a - b$，则称 $a$ *模 $m$ 同余于 $b$*，记作

$$a \equiv b \pmod{m} \quad \text{或} \quad a \equiv_m b$$

例如，

$$17 \equiv 3 \pmod{7}, \quad -17 \equiv 1 \pmod{6}, \quad \text{且} \quad -17 \equiv -2 \pmod{5}.$$

请注意，如果 $r$ 是 $a$ 除以 $m$ 的余数，即

$$a = qm + r, \quad 0 \le r < m,$$

那么 $a - r = qm$。因此，每个整数 $a$ 模 $m$ 同余于 $0, 1, \ldots, m - 1$ 中的一个数。

在本节的剩余部分，我们固定 $m \ge 2$，并用 $R(a)$ 表示 $a$ 除以 $m$ 的余数。函数 $R$ 具有以下性质：

- (a) $R(R(a)) = R(a)$。
- (b) $R(ms) = 0$。
- (c) $R(a + ms) = R(a)$。
- (d) $R(a + b) = R(R(a) + R(b))$。
- (e) $R(ab) = R(R(a)R(b))$。

性质 (a) 简单地断言对于任何满足 $0 \le r < m$ 的 $r$，有 $R(r) = r$，而 (b) 表示 $m$ 的倍数余数为零。对于其余性质，设

$$a = pm + R(a), \quad (0 \le R(a) < m) \quad \text{且} \quad b = qm + R(b), \quad (0 \le R(b) < m).$$

那么性质 (c) 可由 $a + ms = (p + s)m + R(a)$ 得出，这表明 $a - R(a)$ 是 $m$ 的倍数。

对于性质 (d)，我们有

$$a + b = (p + q)m + R(a) + R(b).$$

但同时，
$$a + b = sm + R(a + b)$$
因此右边相等：
$$(p + q)m + R(a) + R(b) = sm + R(a + b)$$
因此，
$$R((p + q)m + R(a) + R(b)) = R(sm + R(a + b)).$$
根据性质 (c)，此等式可简化为 (d)。

最后对于性质 (e)，我们有
$$ab = pqm^2 + R(a)qm + R(b)pm + R(a)R(b) = tm + R(ab),$$
由此可得 $R(a)R(b) = R(ab) + um$，其中 $u$ 是某个整数。对两边取 $R$ 并利用性质 (c) 即可完成证明。

余数集合 $0, 1, \dots, m - 1$ 记作 $\mathbb{Z}_m$。我们在 $\mathbb{Z}_m$ 上定义加法 $+_m$ 和乘法 $*_m$ 如下：
$$a +_m b = R(a + b), \quad a *_m b = R(ab).$$
这些运算具有以下性质：

- 结合律：
  $$(a +_m b) +_m c = a +_m (b +_m c), \text{ 且 } (a *_m b) *_m c = a *_m (b *_m c).$$
- 交换律：
  $$a +_m b = b +_m a, \text{ 且 } a *_m b = b *_m a.$$
- 单位元的存在性：
  $$a +_m 0 = a, \quad a *_m 1 = a.$$
- 分配律：
  $$(a +_m b) *_m c = (a *_m c) +_m (b *_m c).$$
- 加法逆元：
  对于每个 $a \in \mathbb{Z}_m$，存在唯一的 $b \in \mathbb{Z}_m$ 使得 $a +_m b = 0$。
- 乘法逆元：
  如果 $m$ 和 $a \in \mathbb{Z}_m$ 互质，则存在唯一的 $b \neq 0 \in \mathbb{Z}_m$ 使得 $a *_m b = 1$。
  特别地，如果 $m$ 是素数，那么对于每个 $a \neq 0 \in \mathbb{Z}_m$，存在唯一的 $b \neq 0 \in \mathbb{Z}_m$ 使得 $a *_m b = 1$。

例如，对于分配律，我们有

$(a +_m b) *_m c = R((a +_m b)c)$ ($*_m$ 的定义)
$= R(R(a + b)c)$ ($+_m$ 的定义)
$= R(R(a + b)R(c))$ ($R$ 的性质 (a))
$= R((a + b)c)$ ($R$ 的性质 (e))
$= R(ac + bc)$ (整数分配律)
$= R(R(ac) + R(bc))$ ($R$ 的性质 (d))
$= R((a *_m c) + (b *_m c))$ ($*_m$ 的定义)
$= (a *_m c) +_m (b *_m c)$ ($+_m$ 的定义)

对于乘法逆元性质，请注意，如果 $m$ 和 $a \in \mathbb{Z}_m$ 互质，那么 $\gcd(a, m) = 1 = xa + ym$，其中 $x, y$ 是 $a$ 和 $m$ 的贝祖系数。因此

$1 = R(1) = R(xa + ym) = R(xa) = R(R(x)R(a))$。

令 $b = R(x)$ 并注意到 $R(a) = a$，我们有

$1 = R(ba) = R(ab) = a *_m b$。

以下是为用户输入的模数生成加法表和乘法表的函数。

```python
def addition_modtable(m):
    table = []
    header = []
    for k in range(m):
        header = header+[str(k)]
    header = ['+'] + header          # top labels
    table = [header]
    for i in range(m):               # body of table
        row = []
        for j in range(m):
            row = row + [str((i+j)%m)]
        row = [str(i)] + row         # left labels
        table = table + [row]
    return table

def multiplication_modtable(m):
    table = []
    header = []
    for k in range(m):
        header = header+[str(k)]
    header = ['*'] + header
    table = [header]
    for i in range(m):
        row = []
```

for j in range(m):
    row = row + [str((i*j)%m)]
row = [str(i)] + row
table = table + [row]
return table

----------------------------------- 示例运行 -----------------------------------

```
输入：
table = addition_modtable(5)            # 模5加法表
print('模 5')
tl.format_print(table, 3, 'left')
print('\n')
table = multiplication_modtable(5)       # 模5乘法表
tl.format_print(table, 3, 'left')
print('\n')
table = addition_modtable(4)             # 模4加法表
print('模 4')
tl.format_print(table, 3, 'left')
print('\n')
table = multiplication_modtable(4)       # 模4乘法表
tl.format_print(table, 3, 'left')
```

----------------------------------- 输出 -----------------------------------

```
模 5
+   0   1   2   3   4
0   0   1   2   3   4
1   1   2   3   4   0
2   2   3   4   0   1
3   3   4   0   1   2
4   4   0   1   2   3

*   0   1   2   3   4
0   0   0   0   0   0
1   0   1   2   3   4
2   0   2   4   1   3
3   0   3   1   4   2
4   0   4   3   2   1

模 4
+   0   1   2   3
0   0   1   2   3
1   1   2   3   0
2   2   3   0   1
3   3   0   1   2

*   0   1   2   3
0   0   0   0   0
1   0   1   2   3
2   0   2   0   2
3   0   3   2   1
```

-----------------------------------

以下是返回整数 $a$ 的加法逆元和乘法逆元的函数。

```
def mod_add_inv(a,m):
    a = a%m
    for b in range(0,m):
        if (a+b)%m == 0:
            break
    return b

def mod_mult_inv(a,m):
    for b in range(1,m):
        x = a*b
        if (x%m) == 1:
            return b
    return -1    # 无逆元
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(mod_add_inv(40,7))
print(mod_mult_inv(678,7))
print(mod_mult_inv(678,6))
-----------------------------------------------------------------------
输出：
2
6
无逆元
-----------------------------------------------------------------------
```

## 算术

在本章中，我们构建了 `Arithmetic.py` 模块，用于计算包含*高斯有理数*的算术表达式，即复数 $z = a + bi$，其中 $a$ 和 $b$ 是有理数，分别称为 $z$ 的*实部*和*虚部*。（算术表达式在第2章中定义。）复数在模块中以列表形式存储。例如，复数 $2/3 + (4/5)i$ 存储为 `[2/3, 4/5]`。所有量均以字符串形式表示。模块以以下导入语句开头：

```
----------------------------- Arithmetic.py -----------------------------
import Tools as tl
import math as ma
-------------------------------------------------------------------------
```

### 5.1 主函数

函数 `main` 接受一个算术表达式并返回格式化的复数。以下是示例运行：

```
-------------------------------------------------------------------------
输入：
expr = '(3.2/5i) + 4(7.1i + 2.5/3)^3 - 1.7'
print(main(expr)[0])
-------------------------------------------------------------------------
输出：
-135941/270-(514919/375)i
-------------------------------------------------------------------------
```

配套函数 `decimal_approx(fraction,p)` 返回分数的小数近似值，精确到小数点后 p 位。近似值的小数位数可以非常大。例如，将 `main` 应用于表达式 (2/7)^10*(1/5^8) 得到分数 1024/110341894140625。将 `decimal_approx` 应用于该分数，取 p = 40，得到小数近似值

.000000000092802467093320448759034459688
= 9.2802467093320448759034459688 * 10^(-12)

第二种形式是所谓的科学计数法。相比之下，将 Python 函数 `eval` 应用于上述表达式（将插入符号 ^ 替换为双星号 **）仅返回一个小数，在本例中为 9.280246709332041e-12，其精度要低得多。
以下是 `main` 的代码。支持函数将在后续章节中开发。

```
def main(expr):
    # 输入：复数算术表达式
    # 输出：格式化的复数 z=a+bi 和列表 c=[实部,虚部]
    global idx          # 指向字符串 expr 中的字符
    expr = expr.replace(' ','')    # 移除多余空格
    expr = tl.fix_signs(expr)
    expr = tl.fix_operands(expr)
    expr = tl.insert_asterisks(expr,'')    # 无变量
    idx = 0                         # 起始位置
    c = allocate_ops(expr,0)  # 执行计算，返回列表
    z = pair2complex(c)  # 将列表 c 转换为格式化的复数
    return z,c
```

### 5.2 转换函数

以下函数接受一个小数（由符号 .0123456789 组成的字符串）并将其转换为分数。

```
def decimal2frac(numeric):
    if '.' not in numeric: return numeric    # 非小数
    whole, decimal = numeric.split('.')       # 例如 12.34 --> 12,34
    zeros = '0'*(int(len(decimal)))           # '00'
    denominator = '1' + zeros                # 100
    numerator = whole + decimal               # '1234'
    return numerator + '/' + denominator     # 1234/100
```

函数 `frac2intpair(r)` 接受一个字符串分数 r 并返回分子和分母的整数形式。

```
def frac2intpair(r):                     # r = 'm/n'
    if '/' not in r: r = r + '/1' # 为统一性，将 r 转换为分数
    m,n  = r.split('/')
    return int(m),int(n)           # 整数分子和分母
```

函数 `pair2frac(num,den)` 执行与 `frac2intpair(r)` 相反的操作。它接受一对整数 num, den 并返回分数 'num/den'，经过适当格式化并约简为最简形式。

```
def pair2frac(num,den):
    # 返回约简后的分数 num/den
    if  num == 0: return '0'
    if den < 0: num = -num; den = -den     # 将负号置于分子
    if  num == den: return '1'
    if  num == -den: return '-1'
    if  den == 1: return str(num)          # 无需分母
    num,den = reduce_int_pair(num,den)     # 约去公因子
    return str(num) + '/' + str(den)       # 组合各部分

def reduce_int_pair(a,b):
    c =  ma.gcd(a,b)                       # a 和 b 的最大公因子
    return a//c, b//c                       # 整数除法
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(pair2frac(40,-555))
-----------------------------------------------------------------------
输出：
-8/111
-----------------------------------------------------------------------
```

函数 `numeric2list(r)` 接受一个纯实数或纯虚数的数值 r 并返回表示它的双层列表。

```
def numeric2list(r):
    if r == 'i': return ['0','1']
    if r == '-i': return ['0','-1']
    if 'i' not in r:
        return [decimal2frac(r),'0']        # 纯实数
    r = r.replace('i','')
    return ['0', decimal2frac(r)]          # 纯虚数
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(numeric2list('2.3'))
print(numeric2list('.56i'))
----------------------------------------
输出：
['23/10', '0']
['0', '56/100']
----------------------------------------
```

函数 `pair2complex(c)` 接受一对表示复数的分数 c = [a,b] 并返回格式化的复数 a+bi。

```
def pair2complex(c):          # c = [a, b], a, b 为字符串分数
    real = c[0]; imag = c[1]
    if '/' in real:
        num,den = real.split('/')
        real = pair2frac(int(num),int(den))    # 格式化实部
    if '/' in imag:
        num,den = imag.split('/')
        imag = pair2frac(int(num),int(den))  # 格式化虚部
        imag = '(' + imag + ')'
    if real != '0':
        imag = imag.replace('(-','-( ')     # 将 '-' 移出括号

    #### 特殊情况：
    if real == '0' and imag == '0': return '0'
    if real == '0' and imag == '1': return 'i'
    if real == '0' and imag == '-1': return '-i'
    if imag == '0': return real
    if real == '0': return imag  + 'i'
    if imag == '1':  imag = ''           # 系数 1 无需显示
    if imag == '-1': imag = '-'

    #### 一般情况：
    c  = real + '+' + imag + 'i'
    c = tl.fix_signs(c)
    return c
```

```
---------------------------------------- 示例运行 ----------------------------------------
输入：
c = ['12/34', '-1/5']
print(formatcomplex(c))
----------------------------------------
输出：
6/17-(1/5)i
----------------------------------------

### 5.3 分数的算术运算

本节中的函数对以字符串形式 `r='m/n'`、`s='p/q'` 表示的分数进行算术计算，其中 `m`、`n`、`p`、`q` 均为整数。

```python
def frac_sum(r,s):          # r + s = m/n + p/q = (mq+np)/nq
    m,n = frac2intpair(r)    # convert fraction to integer pair
    p,q = frac2intpair(s)
    return pair2frac(m*q + n*p, n*q)  # return reduced fraction

def frac_diff(r,s):
    t = '-'+s                # make s negative
    t = tl.fix_signs(t)      # remove extraneous '+', '-'
    return frac_sum(r,t)

def frac_prod(r,s):          # r*s = m/n * p/q = m*p/n*q
    m,n = frac2intpair(r)
    p,q = frac2intpair(s)
    return pair2frac(m*p,n*q)

def frac_recip(s):
    p,q = frac2intpair(s)
    return pair2frac(q,p)    # q/p

def frac_quo(r,s):           # t = q/p
    t = frac_recip(s)
    return frac_prod(r,t)    # (m/n)*(q/p)

def frac_power(s,exp):       # (p/q)^exp
    if exp == 0: return '1'
    t = s;                    # default
    if exp < 0:
        exp = -exp            # make exponent positive
        t = frac_recip(t)     # invert t
    num,den = frac2intpair(t)
    num,den = num**exp, den**exp  # raise both to positive power
    return pair2frac(num,den)      # reduced m/n
```

```
-------------------------------- 示例运行 --------------------------------
输入:
r = '2/3'; s = '-5/7'; exp = -4
print('r+s   = ', frac_sum(r,s))
print('r-s   = ', frac_diff(r,s))
print('r*s   = ', frac_prod(r,s))
print('r/s   = ', frac_quo(r,s))
print('r^exp = ', frac_power(r,exp))
--------------------------------------------------------------------------------
```

输出:
r+s = -1/21
r-s = 29/21
r*s = -10/21
r/s = -14/15
r^exp = 81/16

### 5.4 复数运算

复数的算术运算定义如下：

$(a + bi) \pm (c + di) = (a + c) \pm (b + d)i,$
$(a + bi)(c + di) = (ac - bd) + (bc + ad)i,$
$\frac{a + bi}{c + di} = \frac{(a + bi)(c - di)}{c^2 + d^2} = \frac{ac + bd}{c^2 + d^2} + \frac{bc - ad}{c^2 + d^2} i$

以下函数实现了这些运算。它们操作表示复数 $a + bi$ 和 $c + di$ 的数对 `u = [a,b]` 和 `v = [c,d]`，其中 $a, b, c, d$ 是分数，并返回一个包含计算结果实部和虚部的列表 `[real, imag]`。

```python
def complex_sum(u,v):    # u = [a,b], v = [c,d], a,b,c,d fractions
    a,b = u[0],u[1]      # a = m/n, b = p/q, m,n,p,q integers
    c,d = v[0],v[1]
    real = frac_sum(a,c)  # add real parts: a+c
    imag = frac_sum(b,d)  # add imag parts: b+d
    return [real,imag]    # return string list

def complex_diff(u,v):
    a,b = u[0],u[1]
    c,d = v[0],v[1]
    real = frac_diff(a,c)
    imag = frac_diff(b,d)
    return [real,imag]

def complex_prod(u,v):
    a,b = u[0],u[1]
    c,d = v[0],v[1]
    ac = frac_prod(a,c)
    bd = frac_prod(b,d)
    ad = frac_prod(a,d)
    bc = frac_prod(b,c)
    real = frac_diff(ac,bd)                    # ac - bd, ad + bc
    imag = frac_sum(ad,bc)
    return [real,imag]

def complex_recip(u):
    a,b = u[0],u[1]
    if a == 0: return ['0','-'+frac_recip(b)]        # ['0',-1/b]
    if b == 0: return [frac_recip(a),'0']            # [1/a,'0']
    a2 = frac_power(a,2)
    b2 = frac_power(b,2)
    a2_plus_b2 = frac_sum(a2,b2)
    real = frac_quo(a,a2_plus_b2)                    # a/(a^2 + b^2)
    imag = frac_quo(b,a2_plus_b2)
    imag = frac_diff('0',imag)                       # -b/(a^2 + b^2)
    return [real,imag]                               # a/(a^2 + b^2) - i a/(a^2 + b^2)

def complex_quo(u,v):
    w = complex_recip(v)
    return complex_prod(u,w)

def complex_power(u,exp):                          # u^exp
    if exp == 0: return ['1','0']
    if exp < 0:
        exp = -exp
        u = complex_recip(u)
    v = u
    for k in range(exp-1):     # multiply u times itself exp-1 times
        v = complex_prod(u,v)
    return v
```

```
----------------------------- 示例运行 -----------------------------
输入:
u = ['2/3','4/5']
v = ['2','-7']
print('sum   = ',complex_sum(u,v))
print('diff  = ',complex_diff(u,v))
print('prod  = ',complex_prod(u,v))
print('recip = ',complex_recip(v))
print('quo   = ',complex_quo(u,v))
print('power = ',complex_power(u,3))
print('power = ',complex_power(u,-3))
-----------------------------------------------------------------------
输出:
sum   =  ['8/3', '-31/5']
diff  =  ['-4/3', '39/5']
prod  =  ['104/15', '-46/15']
recip =  ['2/53', '7/53']
quo   =  ['-64/795', '94/795']
power =  ['-664/675', '208/375']
power =  ['-1400625/1815848', '-394875/907924']
-----------------------------------------------------------------------
```

### 5.5 分配器

函数 `allocate_ops(expr,mode)` 调用前述函数来执行计算任务。它接受一个算术表达式 `expr`，并返回一个以简单分数对形式表示的复数。该函数递归运行，通过调用自身来执行运算。参数 `mode` 用于强制执行运算的层次结构：加法和减法最后执行。以下示例说明了这种层次结构。

3/4*2 = 3/8, 3*4/2 = 6, 2/3^4 = 2/81,
2^3/4 = 2, 2*3-4 = 2, 2-3*4 = -10

```python
def allocate_ops(expr,mode):          # returns a pair of fractions
    global idx
    while idx < len(expr):
        ch = expr[idx]                 # character at index idx
        if ch in '.0123456789i':       # beginning of a numeric
            start = idx
            r,idx = tl.extract_numeric(expr, start)
            r = numeric2list(r)
        elif ch == '+':
            if mode > 0: break         # wait for higher mode
            idx += 1
            s = allocate_ops(expr,0)
            r = complex_sum(r,s)
        elif ch == '-':
            if mode > 0: break         # wait for higher mode
            idx += 1
            s = allocate_ops(expr,1)
            r = complex_diff(r,s)
        elif ch == '*':
            if mode > 1: break
            idx += 1
            s = allocate_ops(expr,1)
            r = complex_prod(r,s)
        elif ch == '^':
            idx += 1
            exp = allocate_ops(expr,2)[0]   # get exponent
            r = complex_power(r, int(exp))
        elif ch == '/':
            if mode > 1: break
            idx += 1
            s = allocate_ops(expr,1)         # get denominator
            r = complex_quo(r,s)
        elif ch == '(':
            idx = idx + 1                    # skip '('
            r = allocate_ops(expr,0)        # calculate stuff inside ()
            idx = idx + 1                    # skip ')'
        elif ch == ')': break
    return r
```

图 5.1 $a + b * c^d$ 的递归示意图

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_94_0.png)

要理解分配器的工作原理，请考虑表达式 `'a+b*c+d^e'`。该函数最初处于模式 0，读取 `a`，然后遇到 `'+'` 并调用自身以获取 `b`，接着遇到 `'*'` 并调用自身以获取 `c`，再遇到 `'^'` 并调用自身以获取 `d`，然后返回计算 `c^d`，依此类推。上图追踪了这一过程（图 5.1）。

### 5.6 将分数渲染为小数

下面的函数 `frac_decimal_approx(fraction, p)` 接受一个分数和一个正整数 $p$，并计算该分数精确到 $p$ 位的小数近似值。要理解该函数的工作原理，假设我们希望将分数 45/67 近似为精确到 $p = 4$ 位的小数。为此，我们首先将分子乘以 $10^4$，然后对 450000/67 应用除法算法，得到

$450000 = 6716 * 67 + 43$。

将等式两边除以 10000*67，得到

$\frac{45}{67} = 0.6716 + \frac{43}{67 * 10000} = 0.6716 + \frac{43}{67} * 10^{-4}$。

最右边的数字小于 $10^{-4} = 0.0001$，因此 .6716 与 45/67 在 4 位小数上一致，是所需的近似值。

通常，要将整数分数 $a/b$ 近似到 $p$ 位小数，请按如下方式应用除法算法：

$a * 10^p = q * b + r, \quad 0 \le r < b$。

### 5.7 转换为科学计数法

以下函数接收一个十进制数，并将其转换为科学计数法表示：即一个由一位整数部分、小数部分以及适当的10的幂次（用于补偿小数点移动）组成的十进制数。示例运行展示了这一过程。

```python
def scientific_notation(decimal):
    if '.' not in decimal:
        D = len(decimal)
        if D == 1:                          # 3 --> 3
            return decimal
        if D == 2:                          # 33 --> 3.3 * 10
            return tl.insert_string(decimal,'.',1)[0] + '*' + '10'
        if D > 2:                           # 333 --> 3.33 * 10^2
            return tl.insert_string(decimal,'.',1)[0] \
                   + '*' + '10^' + str(D - 1)
    left,right = decimal.split('.')
    if left != '' and main(left)[0] == '0':
        left = ''
    if left == '':
        R = len(right)
        right = right.replace('.','')
        if R == 1:
            return right + ' *10^(-1)'
        if R > 1:
            return tl.insert_string(right,'.',1)[0] \
                   + '*' + '10^(-1)'
    L = len(left)
    if L == 1:
        return decimal
    decimal = decimal.replace('.','')
    if L == 2:
        return tl.insert_string(decimal,'.',1)[0] + '*' + '10'
    exp = str(L-1)
    return tl.insert_string(decimal,'.',1)[0] +'*'+'10^'+ str(exp)
```

```
----------------------------- 示例运行 -----------------------------
输入：
dlist = ['1','12','123','.1','.12','.123','1.2', '12.3','123.4']
ddlist = []
for d in dlist:    # 创建一个[d, sci]对的列表，用于格式化打印
    sci = scientific_notation(d)
    ddlist.append([d,'=',sci])
tl.format_print(ddlist, 2, 'left')
-----------------------------------------------------------------------
输出：
12      = 1.2*10
123     = 1.23*10^2
.1      = 1 *10^(-1)
.12     = 1.2*10^(-1)
.123    = 1.23*10^(-1)
1.2     = 1.2
12.3    = 1.23*10
123.4   = 1.234*10^2
-----------------------------------------------------------------------
```

### 5.8 计算表达式

以下函数接收一个数值和一个包含变量的代数表达式，并在该数值处计算表达式的值，返回一个高斯有理数和一个近似值。

```python
def evaluate(expr,varval,p):
    var = tl.get_var(expr)
    if var == '':
        return main(expr)[0],''
    e = expr.replace(var,'(' + varval + ')')
    e = tl.fix_signs(e)
    e = main(e)[0]
    if p == '': return e, ''
    return e, decimal_approx(e,p)[0]
```

```
----------------------------------- 示例运行 -----------------------------------
输入：
expr = '(2x^2 + x + 4)^2/(1+(1/2i)x^2 - (7/3)x - 11/8)/(x^2+1)'
var_val = '1.1'
p = 9
expr_val, dec_approx = evaluate(expr,var_val,p)
print('expression value: ', expr_val)
print('decimal approx: ', dec_approx)
-----------------------------------
输出：
expression value: -8271874416/202937125+(8506205136/1014685625)i
decimal approx.: -40.76077463+8.383094158i
-----------------------------------
```

以下是针对模正整数 $m$ 的整数表达式的类似函数。

```python
def mod_evaluate(expr,varval,m):
    var = tl.get_var(expr)
    exprval = expr.replace(var,'(' + varval + ')')
    exprval = tl.fix_signs(exprval)
    return int(main(exprval)[0])%m
```

```
输入：
expr = '(3x-57)^177'
var_val = '2'
for m in range(2,14):
    expr_val = mod_evaluate(expr,varval,m)
    print('mod',m,' ',expr_val)
```

```
----------------------------------- 示例运行 -----------------------------------
输出：
mod 2  1
mod 3  0
mod 4  1
mod 5  4
mod 6  3
mod 7  6
mod 8  5
mod 9  0
mod 10  9
mod 11  5
mod 12  9
mod 13  1
-----------------------------------
```

### 5.9 分数排序

由于分数以字符串形式书写，需要一个特殊函数来比较它们。因为 `main` 函数返回的负分数将负号附加在分子上（例如 -2/3），所以分数的分母总是正数。因此，对于 `main` 返回的任何一对分数 $a_1/b_1$ 和 $a_2/b_2$，

$\frac{a_1}{b_1} < \frac{a_2}{b_2}$ 当且仅当 $a_1b_2 < a_2b_1$。

函数 `min_max_frac` 利用这一事实来确定两个分数中哪个更大，并按大小顺序返回它们，较小的在前。

```python
def min_max_frac(frac1,frac2):
    fr1 = frac1; fr2 = frac2
    if '/' not in fr1:
        fr1 = fr1 + '/1'                    # 为了统一格式
    if '/' not in fr2:
        fr2 = fr2 + '/1'
    a1,b1 = fr1.split('/')                  # a1/b1, b1>0
    a2,b2 = fr2.split('/')                  # a2/b2, b2>0
    a1 = int(a1); b1 = int(b1)              # 将字符串转换为整数
    a2 = int(a2); b2 = int(b2)
    if a1*b2 < a2*b1:
        return frac1,frac2
    return frac2,frac1
```

函数 `is_less(frac1,frac2)` 在 `frac1<=frac2` 时返回 `True`，否则返回 `False`。它将在下面用于对分数列表进行排序。函数 `absval` 返回一个数值的绝对值。

```python
def is_less(frac1,frac2):
    minfrac,maxfrac = min_max_frac(frac1,frac2)
    return minfrac == frac1

def absval(a):
    b = main(a)[0]                          # 将可能的十进制数转换为分数
    if is_less(b,'0'):
        return tl.fix_signs('-' + a)
    else:
        return a
```

### 5.10 应用：二分法求根

函数 `frac_sort(frac_list)` 接收一个分数列表，并返回从小到大排序后的列表。它使用所谓的*冒泡排序*算法，其中“较轻”的值会“浮”到顶部。其余函数使用 `frac_sort` 来查找列表中最小值和最大值的索引。

```python
def frac_sort(frac_list): # min to max
    L = len(frac_list)
    for i in range(L):
        for j in range(i+1,L):
            if is_less(frac_list[j],frac_list[i]):
                swap = frac_list[i] # put f(i) before f(j)
                frac_list[i] = frac_list[j]
                frac_list[j] = swap
    return frac_list

def index_of_min(frac_list):
    sorted_list = frac_sort(frac_list) # small to large
    return frac_list.index(sorted_list[0]) # index of smallest no.

def index_of_max(frac_list):
    L = len(frac_list)
    sorted_list = frac_sort(frac_list)
    return frac_list.index(sorted_list[L-1]) # index of largest no.
```

```
----------------------------- 示例运行 -----------------------------
输入：
frac_string = '43/46,-81/83,-64/67,-33/34,671/678,52/55,111/123,7/77'
frac_list = frac_string.split(',')
print(frac_sort(frac_list))
idx_min = index_of_min(frac_list)
idx_max = index_of_max(frac_list)
print(frac_list[idx_min], frac_list[idx_max])
-----------------------------------------------------------------------
输出：
['-81/83','-33/34','-64/67','7/77','11/12','43/46', '52/55','671/678']
-81/83 671/678
-----------------------------------------------------------------------
```

函数 $f$ 的*零点*或*根*是一个值 $z$，使得 $f(z) = 0$。用于寻找近似根的*二分法*适用于连续函数 $f$，即其图像没有间断或跳跃的函数。该方法寻找位于给定区间 $[a, b]$ 内的 $f$ 的零点的近似值。算法首先确定乘积 $f(a)f(b)$ 的符号。如果符号为负，则 $f$ 的图像在 $a$ 和 $b$ 之间的某处穿过 $x$ 轴，表明该区间包含 $f$ 的一个零点。将区间分成两部分

#### 图 5.2 二分法

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_101_0.png)

$[a, c]$ 和 $[c, b]$，并检查 $f(a)f(c)$ 和 $f(c)f(b)$ 的符号，可以指示哪个区间包含零点。该过程持续进行，直到达到所需的任何精度，精度由平分区间的长度来衡量。如果区间长度小于预定值，则可以用该区间内的任何成员来近似所需的零点。图 5.2 说明了这一思想。二分法可能会错过一些零点。要近似这些零点，可能需要调整初始区间 $[a, b]$。

函数 `interval_halving(f,a,b,accuracy)` 为代数表达式 `f(x)` 实现了该过程。

```python
def interval_halving(f, a, b, accuracy):    # f,a,b as strings
    accuracy = main(accuracy)[0]    # convert to fraction form
    while True:
        # midpoint of current interval:
        c = main('('+ a + '+' + b + ')/2')[0]
        cval = evaluate(f,c,'')    # expression values
        aval = evaluate(f,a,'')
        bval = evaluate(f,b,'')
        prod = main('('+ aval +')('+ bval + ')')[0]
        if is_less('0',prod): return 'none'    # no zero in [a,b]
        if aval == '0': return a    # special cases
        if bval == '0': return b
        if cval == '0': return c
        prod = main('('+ aval +')('+ cval + ')')[0]
        if is_less(prod,'0'):    # a zero between a and c
            b = c    # new interval is left half
        prod = main('('+ cval +')('+ bval + ')')[0]
        if is_less(prod,'0'):    # a zero between c and b
            a = c    # new interval is right half
        z = c    # approximate zero
        interval_length = main(b + '-('+ a +')')[0]
        if is_less(interval_length,accuracy):
            break
    return z
```

输入：
```python
f = '(2.4-x^2)(x^2+x+1)^2'; a = '.5'; b = '2'; p = 50
for i in range(10):
    zeros = '0'*i
    accuracy = '.' + zeros + '1'
    p = 50
    approx_root = interval_halving(f, a, b, accuracy)
    if approx_root == 'none':
        print('no root')
        break
    dec_approx = frac_approx(approx_root,p)
    print('accuracy:          ', accuracy)
    print('approximate root:   ', approx_root)
    print('decimal approximation:', dec_approx,'\n')
```

输出：
```
accuracy:          .1
approximate root:   49/32
decimal approximation: 1.53125

accuracy:          .01
approximate root:   793/512
decimal approximation: 1.548828125

accuracy:          .001
approximate root:   6347/4096
decimal approximation: 1.549560546875

accuracy:          .0001
approximate root:   50761/32768
decimal approximation: 1.549102783203125

accuracy:          .00001
approximate root:   812221/524288
decimal approximation: 1.5491886138916015625

accuracy:          .000001
approximate root:   6497789/4194304
decimal approximation: 1.5491936206817626953125

accuracy:          .0000001
approximate root:   51982303/33554432
decimal approximation: 1.5491933524608612060546875

accuracy:          .00000001
approximate root:   831716839/536870912
decimal approximation: 1.54919333569705486297607421875

accuracy:          .000000001
approximate root:   6653734721/4294967296
decimal approximation: 1.5491933379253065586090087890625

accuracy:          .0000000001
approximate root:   53229877789/34359738368
decimal approximation: 1.54919333840371109545230865478515625
```

### 5.11 线性分式密码

密码由两种算法组成：一种用于编码消息，另一种用于解码消息。在本节中，我们使用 `main` 的分数运算能力来开发一种新的密码。我们的密码基于线性分式变换的概念。这些是形如

$$y = \frac{ax + b}{cx + d}, \quad x \neq -d/c, \qquad (5.1)$$

的函数，其中 $a, b, c, d$ 是固定的实常数，$x$ 是实变量。

编码算法如下：消息由大写字母 A-Z 组成，每个字母都有一个由公式 `str(ord(letter)-65))` 给出的字母值。例如，A 的字母值为 0，B 的字母值为 1。将字母的字母值 $x$ 代入 (5.1) 以获得一个数 $y$。随后将其转换为整数分数 $u/v$。消息是整数块 $u$ 和 $v$ 的聚合。程序中的所有量都是字符串形式。以下是该算法的代码。

```python
def encryption(message,a,b,c,d):
    coded_message = ''
    for i in range(len(message)):
        x = str(ord(message[i]) - 65)
        y = '(' + a + '*' + x + '+' + b +')/' \
            '(' + c + '*' + x + '+' + d + ')'
        y = main(y)[0]
        u,v = y.split('/')
        if v == '': v = '1'
        coded_message = coded_message + u + ' ' + v + ' '
    L = len(coded_message)-1
    return coded_message[:L]
```

```
------------------------- 示例运行 -------------------------
输入：
a = '15.23'; b = '42.72'; c = '63.91'; d = '27.45'
message = 'RUNFORYOURLIVES'
coded_message = encryption(message,a,b,c,d)
print(coded_message)
--------------------------------------------------------------
输出：
30163 111392 34732 130565 24071 85828 11887 34700 25594 92219
30163 111392 13608 52043 25594 92219 34732 130565 30163 111392
21025 73046 968 3169 12085 45652 10364 28309 10562 39261
--------------------------------------------------------------
```

解释一下，第一对数字 30163 111392 是 `main((17a+b)/(17c+d))` 输出的分子和分母，其中 17 是消息首字母 R 的字母值。

解密算法是逆过程：它接收编码的消息（由加密生成的块），并将其转换回原始消息。这是可能的，因为线性分式变换具有逆变换，通过求解 (5.1) 中的 $x$ 得到：

$$x = \frac{b - dy}{cy - a} \qquad (5.2)$$

编码消息中的连续数对构成分数 $y$，将其代入 (5.2) 以获得字母值 $x$。对应的字符通过计算 `chr(int(x)) + 65` 获得。例如，要解码编码消息的第一对数字 30163 111392，形成商 $y = 30163/111392$ 并将其代入 (5.2) 得到

$$\frac{b - d(30163/111392)}{c(30163/111392) - a} = 17,$$

并使用 `chr(int(17)+65)` 得回字母 R。

```python
def decryption(coded_message,a,b,c,d):
    coded_message = coded_message.split(' ')    # split into blocks
    i = 0
    message = ''                                # initialize
    while i < len(coded_message)-1:
        u = coded_message[i]                    # first member of pair
        v = coded_message[i+1]                  # second member of pair
        y = '(' + '('+ u + ')/(' + v + ')' + ')'    # form fraction
        x = '(' + b + '-' + d + '*' + y + ')/' \
            '(' + c + '*' + y + '-' + a + ')'        # formula for x
        x = ar.main(x)                          # value of x (alpha number)
        letter = chr(int(x) + 65)               # convert to its letter
        message = message + letter              # attach to message
        i += 2                                  # next pair
    return message
```

示例运行

```
输入：
a = '15.23'; b = '42.72'; c = '63.91'; d = '27.45'    # 与上面相同
coded_message = \
30163 111392 34732 130565 24071 85828 11887 34700 25594 92219 \
30163 111392 13608 52043 25594 92219 34732 130565 30163 111392 \
21025 73046 968 3169 12085 45652 10364 28309 10562 39261
message = decryption(coded_message,a,b,c,d)
print(message)
```

输出：
```
RUNFORYOURLIVES
```

## 多项式代数

在本章中，我们构建一个名为 PolyAlg.py 的模块，用于对多项式进行符号代数运算。该模块的最终目标是将多项式的代数组合转换为一个标准形式的多项式。模块以以下导入语句开头。

```python
------------------------- PolyAlg.py -------------------------
import Number as nm
import Arithmetic as ar
import Tools as tl
import math as ma
---------------------------------------------------------------
```

### 6.1 多项式运算

关于 x 的多项式是形如以下形式的数学表达式
$$a_m x^m + a_{m-1} x^{m-1} + \cdots + a_1 x + a_0, \quad (6.1)$$
其中 $a_k$ 是复数，$a_m \neq 0$，且 $x$ 是一个变量。整数 $m$ 称为多项式的次数。表达式 $a_k x^k$ 称为多项式的一项，$a_k$ 称为该项的系数。数 $a_0$ 称为常数项，$a_m$ 称为首项系数。如果首项系数为一，则称该多项式为首一多项式。多项式的一项也称为*单项式*。我们允许常数 $a_0$ 也归入此类，将其解释为 $a_0x^0$。因此，常数项（如果存在）也可以被视为一个系数。

多项式的加法或减法通过合并同类项来完成。对于乘法，必须先展开。以下是这些运算的一些简单示例。

$(5x^2 + 6x + 7) + (3x + 1) = 5x^2 + 9x + 8$
$(5x^2 + 6x + 7) - (3x + 1) = 5x^2 + 3x + 6$
$(5x^2 + 6x + 7)(3x + 1) = 15x^3 + 23x^2 + 21x + 7$

乘法的一般公式为

$(a_mx^m + a_{m-1}x^{m-1} + \cdots + a_1x + a_0)(b_nx^n + b_{n-1}x^{n-1} + \cdots + b_1x + b_0)$
$= c_px^p + c_{p-1}x^{p-1} + \cdots + c_1x + c_0$

其中 $p = m + n$，且 $c_k$ 是所有满足 $0 \le i \le m$，$0 \le j \le n$ 且 $i + j = k$ 的乘积 $a_ib_j$ 之和。特殊情况 $m = 0$ 只是将第二个多项式的每一项乘以 $a_0$，这个过程称为*标量乘法*。

出于编程目的，多项式 (6.1) 被存储为其系数列表 $P$：$[a_m, a_{m-1}, \dots, a_1, a_0]$，使得 $P[k] = a_{m-k}$。列表中的项是以字符串形式表示的高斯有理数，以便通过模块 `Arithmetic.py` 进行精确计算。多项式的代数运算在列表上进行。

### 6.2 主函数

函数 `main(expr)` 接受一个表达式作为输入，并返回简化后的多项式及其列表。对于输出，可以选择一般分数形式、首一形式或高斯整数系数形式。后两种形式通常有一个补偿常数因子，我们称之为*乘数*。在程序中，六种输出标记如下：`fpol`、`flist`、`mpol`、`mlist`、`ipol` 和 `ilist`。乘数作为列表 `mlist` 和 `ilist` 的第一个成员包含在内。

```python
def main(expr):
    global var
    var = tl.get_var(expr)
    flist = expr2flist(expr)
    fpol = flist2pol(flist)          # general fractional form
    mlist = flist2mlist(flist)
    mpol = mlist2pol(mlist)          # monic form
    ilist = flist2ilist(flist)
    ipol = ilist2pol(ilist)            # integer coefficient form
    return fpol,flist,mpol,mlist,ipol,ilist
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
expr = '(3.1x +1-2.4i)^2 - 7x + 5/8i'
print('fpol: ',fpol)
print('flist:',flist)
print('mpol: ',mpol)
print('ipol: ',ipol)
print('ilist',ilist)
print('\n')
print('fpol: ',ar.evaluate(fpol,varval,4)[0])
print('mpol: ',ar.evaluate(mpol,varval,4)[0])
print('ipol: ',ar.evaluate(ipol,varval,4)[0])
---------------------------------- 输出： ----------------------------------
fpol:  (961/100)x^2+(-4/5-(372/25)i)x-119/25-(217/40)i
flist: ['961/100', '-4/5-(372/25)i', '-119/25-(217/40)i']
mpol:  (961/100)(x^2+(-80/961-(48/31)i)x-476/961-(35/62)i)
ipol:  (1/200)(1922x^2+(-160-2976i)x-952-1085i)
ilist: ['1/200', '1922', '-160-2976i', '-952-1085i']

fpol:  ('179964661/1210000-(964769/11000)i', '148.7311-87.7063i')
mpol:  ('179964661/1210000-(964769/11000)i', '148.7311-87.7063i')
ipol:  ('179964661/1210000-(964769/11000)i', '148.7311-87.7063i')
---------------------------------- ----------------------------------
```

### 6.3 Python 中的多项式运算

对于多项式加法，有一个函数可以向列表前补零以使它们长度相同，这很方便。例如，多项式

$P(x) = 3x^2 + (2 + 3i)x + 1$ 和 $Q(x) = 5x^3 + 7x$，

分别由列表

$P = ['3', '(2+3i)', '1']$, $Q = ['5', '0', '7', '0']$ 表示。

为了在不改变多项式的情况下使这些列表长度相等，我们在 $P$ 前补一个零，得到

$['0', '3', '(2+3i)', '1']$

这表示多项式 $P(x) = 0x^3 + 3x^2 + (2 + 3i)x + 1$。然后逐项对列表进行加法：

$['0', '3', '(2+3i)', '1'] + ['5', '0', '7', '0'] = ['5', '3', '(9+3i)', '1']$，

这表示多项式 $P(x) + Q(x) = 5x^3 + 3x^2 + (9 + 3i)x + 1$。当然，前补零违反了首项系数非零的约定，但在此上下文中这无关紧要。以下是添加零的函数：

```python
def prependzeros(P,Q):
    numzeros = abs(len(P)-len(Q))
    Z = tl.zero_list(numzeros)
    if len(P) > len(Q): Q = Z+Q        # prepend zero list to Q
    if len(Q) > len(P): P = Z+P        # prepend zero list to P
    return P,Q
```

由于算术运算可能在多项式列表中引入前导零，我们需要一个函数来移除它们：

```python
def remove_leading_zeros(P):
    if len(P) == 1:
        return P
    while len(P) > 1 and P[0] == '0':
        P = P[1:]
    return P
```

```
----------------------------- 示例运行 -----------------------------
输入：
print(remove_leading_zeros(['1','2','3'] ))
print(remove_leading_zeros(['0','0','1']))
print(remove_leading_zeros(['0','0']))
print(remove_leading_zeros(['0']))
-----------------------------------------------------------------------
输出：
['1', '2', '3']
['1']
['0']
['0']
-----------------------------------------------------------------------
```

以下函数用于多项式的加法、减法和乘法。输入是如前所述的列表形式的多项式 P 和 Q。

```python
def pol_sum(P,Q):
    P,Q = prependzeros(P,Q)
    S = []
    for i in range(len(P)):              # add termwise
        s = ar.main('('+ P[i] +')+('+ Q[i] + ')')[0]
        S.append(s)
    S = remove_leading_zeros(S)
    return S

def pol_scalar_prod(scalar,P): # returns scalar*P
    Q = []
    if isinstance(P,str): P = [P]
    for entry in P: # multiply each item in P by scalar
        s = ar.main('('+ scalar +')*('+ entry +')')[0]
        Q.append(s)
    return Q

def pol_diff(P, Q): # returns P-Q
    R = scalar_prod('-1',Q)
    return pol_sum(P,R)

def pol_prod(P, Q):
    M = []
    L = len(P)+len(Q)-1
    for k in range(L): # for each k calculate c_k
        ck = '0' # reset
        for i in range(len(P)):
            for j in range(len(Q)):
                if i+j == k:
                    ck = ar.main(ck + '+('+ P[i] +')('+ Q[j] +')')[0]
        M.append(ck)
    return M

def pol_power(P,n):
    Q = P
    if n > 1:
        for i in range(n-1): # multiply P by itself n-1 times
            Q = pol_prod(P, Q)
    return Q

def pol_quotient(P,q): # q a scalar
    z = ar.main('1/('+q+')')[0]
    return scalar_prod(z,P)
```

### 6.4 分配器

以下函数扫描表达式，将计算任务分配给上一节中的函数。标量和变量被转换为它们的多项式列表。该函数在逻辑结构上类似于 Arithmetic.py 中的同名函数。

```python
def allocate_ops(expr,mode):
    global idx
    P = []
    while idx < len(expr):
        ch = expr[idx]
        if ch in '.0123456789i':
            start = idx
            r,idx = tl.extract_numeric(expr, start)
            P = [r]                          # list for numeric
        elif ch == var:                      # e.g. the 'x' in 'x^3'
            idx +=1                          # move from var to '^'
            exp,idx = tl.extract_exp(expr,idx)
            n = int(exp)
            P = ['1'] + tl.zero_list(n)      # list for x^n
        elif ch == '+':
            if mode > 0: break               # wait for higher mode
            idx += 1
            Q = allocate_ops(expr,0)
            P = pol_sum(P,Q)
        elif ch == '-':
            if mode > 0: break               # wait for higher mode
            idx += 1
            Q = allocate_ops(expr,1)
            P = pol_diff(P,Q)
        elif ch == '*':
            if mode > 1: break
            idx += 1
            Q = allocate_ops(expr,1)
            P = pol_prod(P,Q)
        elif ch == '^':
            idx += 1
            exp = allocate_ops(expr,2)[0]    # inside the list [exp]
            P = pol_power(P, int(exp))
        elif ch == '/':
            if mode > 1: break
            idx += 1
            Q = allocate_ops(expr,1)         # denominator, a scalar
            q = Q[0]
            P = pol_quotient(P,q)            # divide by scalar
        elif ch == '(':
            start = idx
            paren_expr,end = tl.extract_paren(expr,start)
            if not var in paren_expr:
                r = ar.complex_calc(paren_expr)[0]
                P = [r]
                idx=end
            else:
                idx+=1
                P = allocate_ops(expr,0)
                idx+=1
        elif ch == ')': break
    return P
```

### 6.5 生成多项式列表

函数 `expr2flist(expr)` 用于处理表达式 `expr`，使其适合被 `allocate_ops` 函数处理，然后应用后者来获取通用的分数系数列表 `flist`。

```python
def expr2flist(expr):
    global idx, var
    expr = tl.attach_missing_exp(expr,var)
    expr = tl.insert_asterisks(expr,var)
    idx = 0                          # start of expression
    flist = allocate_ops(expr,0)      # fractional coefficients
    return flist
```

函数 `flist2mlist(flist)` 接收由 `expr2flist` 生成的列表，并返回相应的首一形式 `mlist`。它计算列表中首项系数的倒数。`flist` 中除第一个元素外的每个成员都乘以该倒数。

```python
def flist2mlist(flist):
    if len(flist) <= 1:
        return flist                  # trivial list
    mlist = []
    multiplier = flist[0]             # leading coefficient of flist
    # invert leading coefficient
    reciprocal = ar.main( '1/('+ multiplier + ')')[0]
    # multiply each coefficient except the first by reciprocal:
    for c in flist[1:]:
        z = ar.main('('+ reciprocal + ')('+ c +')')[0]
        mlist.append(z)
    mlist = ['1'] + mlist             # make monic
    mlist = [multiplier] + mlist      # prepend compensating factor
    return mlist
```

函数 `flist2ilist(flist)` 接收由 `expr2flist` 生成的列表，并返回相应的整数系数形式 `ilist`。为此，它将 `flist` 的成员乘以它们分母的最小公倍数。然后，将补偿乘数（即最小公倍数的倒数）附加到结果前面，从而生成 `ilist`。函数 `get_denoms(flist)` 遍历 `flist` 以收集分母。

```python
def flist2ilist(flist):
    ilist = []
    denoms = get_denoms(flist)
    lcm = nm.listlcm(denoms)         # get lcm of denoms
    for item in flist:           # multiply each item by the lcm
        prod = ar.main(str(lcm) + '*(' + item + ')')[0]
        ilist.append(prod)
    multiplier = '1/'+ str(lcm)  # compensatory factor
    multiplier = ar.main(multiplier)[0]  # reduce it
    ilist = [multiplier] + ilist  # prepend multiplier to ilist
    return ilist
```

```python
def get_denoms(flist):
    denoms = [1]             # default
    for i in range(len(flist)):
        coeff = flist[i]
        re = ar.real(coeff)
        im = ar.imag(coeff)
        if '/' in re:        # get denominator of real part
            den = int(re.split('/')[1])
            denoms.append(den)
        if '/' in im:        # get denominator of imag part
            den = int(im.split('/')[1])
            denoms.append(den)
    return list(set(denoms)) # remove duplicates
```

```
----------------------------- 示例运行 -----------------------------
输入：
flist = ['1/12','1/5','1/4','1/3']
print(get_denoms(flist))
-----------------------------------------------------------------------
输出：
[1, 3, 4, 5, 12]
-----------------------------------------------------------------------
```

### 6.6 将列表转换为多项式

本节中的函数将上一节函数生成的列表转换为格式化的多项式。第一个函数 `flist2pol(flist,var)` 将系数附加到变量的幂次上（在注释中用通用字母 'x' 表示）。

```python
def flist2pol(flist):
    P = attach_parens(flist) # enclose fractions and complex no.s
    pol = ''                 # for polynomial string
    L = len(P)
    # attach coeffs to var
    for exp in range(L):     # exponent of term
        v = var
        if exp == 0: v = ''  # omit x^0
        coeff = P[L-exp-1]  # coefficient of x^exp
        if coeff == '0':
            continue                    # skip zero coeff
        if coeff == '1' and exp != 0:
            coeff = ''                  # 1 superfluous
        if coeff == '-1' and exp != 0:
            coeff = '-'
        term = coeff + v
        if exp > 1:                     # omit power x^exp for exp = 1
            term = term + '^' + str(exp)
        pol = term + '+' + pol
    if pol == '': return '0'
    pol = pol[:len(pol) - 1]        # remove extra '+'
    pol = pol.replace('( - ', '(-') # make pretty
    pol = tl.fix_signs(pol)
    return pol
```

```python
def attach_parens(pol_list):
    L = len(pol_list)
    if L <= 1: return pol_list
    P = []
    for k in range(L-1):       # attach parens to all but constant term
        coeff = pol_list[k]
        #if '/' in coeff or '+' in coeff or '-' in coeff:
        coeff = tl.add_parens(coeff)
        coeff = tl.fix_signs(coeff)
        P.append(coeff)
    P.append(pol_list[L-1])    # pick up constant term
    return P
```

```
------------------------- 示例运行 -------------------------
输入：
flist = ['-1/2','3', '2i', '5-7i', '2-4i']
print(flist2pol(flist,'x'))
--------------------------------------------------------------
输出：
(-1/2)x^4+3x^3+2ix^2+(5-7i)x+2-4i
--------------------------------------------------------------
```

对于多项式的首一形式和整数形式，我们需要附加乘数，这可能需要在乘数和/或多项式周围加上括号。只有一项的多项式不需要括号。以下函数检测这种情况。它接收一个系数列表，如果列表只有一个元素或只有一个非零成员，则返回 True。

```python
def is_single_term(pol_list):
    L = len(pol_list)
    if L == 1:
        return True             # polynomial has only one term
    numzeros = 0
    for item in pol_list:       # calculates number n of zeros in list
        if item == '0':
            numzeros +=1
    return numzeros == L-1
```

函数 `attach_multiplier(pol_list,pol,factor)` 返回附加了乘数并带有合适括号的首一或整数系数多项式。

```python
def attach_multiplier(pol_list,pol,multiplier):
    if multiplier == '1': return pol
    if ar.is_complex(multiplier) or ar.is_frac(multiplier):
        multiplier = '(' + multiplier + ')'
    if not is_single_term(pol_list):
        pol = '(' + pol + ')'
    return multiplier+pol
```

接下来的两个函数分别返回首一和整数系数多项式。

```python
def mlist2pol(mlist):
    if len(mlist) == 1:
        return mlist[0]
    multiplier = mlist[0]
    P = mlist[1:]  # list without multiplier
    pol = flist2pol(P)
    return attach_multiplier(P,pol,multiplier)

def ilist2pol(ilist):
    multiplier = ilist[0]
    P = ilist[1:]
    pol = flist2pol(P)
    return attach_multiplier(P,pol,multiplier)
```

### 6.7 模运算情况

在本节中，我们考虑多项式具有整数系数且对某个整数 m > 1 取模的情况。由于不涉及除法，相同的计算函数也适用于这种情况。唯一的区别是最终多项式的系数需要替换为它们对 m 取模的余数。函数 `poly_mod(expr,v,m)` 接收一个变量为 var 且具有整数系数的表达式，并返回系数对 m 取模的约化多项式。

```python
def strmod(a,m):                     # string 'a'
    int_a = int(a)
    b = (int_a) % m
    return str(b)                     # modulus in string form

def integerlist2modlist(L,m):
    # converts each int in list to mod m number
    modlist = []
    for k in range(len(L)):
        modm = strmod(L[k],m)
        modlist = modlist + [modm]
    return remove_leading_zeros(modlist)

def poly_mod(expr,m):
    fpol,flist = main(expr)[0:2]       # integer coeff's
    modlist = integerlist2modlist(flist,m)
    modpol = flist2pol(modlist)
    return modpol, modlist
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
expr = '(3x-57)^12'
for m in range(2,14):
    print('mod',m,' ', poly_mod(expr,'x',m)[0])
---------------------------------- 输出： ----------------------------------
mod 2  x^12+x^8+x^4+1
mod 3  0
mod 4  x^12+2x^10+3x^8+3x^4+2x^2+1
mod 5  x^12+2x^11+x^10+2x^7+4x^6+2x^5+x^2+2x+1
mod 6  3x^12+3x^8+3x^4+3
mod 7  x^12+3x^11+5x^10+3x^9+3x^8+4x^7+2x^5+6x^4+3x^3+6x^2+6x+1
mod 8  x^12+4x^11+2x^10+4x^9+7x^8+4x^6+7x^4+4x^3+2x^2+4x+1
mod 9  0
mod 10 x^12+2x^11+6x^10+5x^8+2x^7+4x^6+2x^5+5x^4+6x^2+2x+1
mod 11 9x^12+5x^11+5x+4
mod 12 9x^12+6x^10+3x^8+3x^4+6x^2+9
mod 13 x^12+6x^11+10x^10+8x^9+9x^8+2x^7+12x^6+7x^5+3x^4+5x^3+4x^2+11x+1
----------------------------------
```

### 6.8 应用：配方法

函数 `complete_square(quad)` 接收一个二次多项式 $ax^2 + bx + c$，并返回其配方法形式 $a(x + (1/2)(b/a))^2 + c - a((1/2)(b/a))^2$。

def complete_square(quad):
    # a = quad[0], b = quad[1], c = quad[2]
    coeffs = main(quad)[1]          # flist
    a = coeffs[0]
    b = coeffs[1]
    c = coeffs[2]
    d = ar.main('(1/2)('+ b +'/'+ a + ')')[0]    # (1/2) (b/a)
    e = ar.main(a+'('+ d + ')^2')[0]             # a((1/2)(b/a))^2
    f = ar.main(c+ '-' + e)[0]                   # c - a((1/2)(b/a))^2
    g = main('(x' + '+' + d + ')')[0]            # x + (1/2)(b/a)
    s = tl.fix_signs(a + '('+ g +')^2' + '+' + f)
    return s

# 示例运行
输入:
q = '3x^2 - 8x + 5'
print(complete_square(q))

输出:
3(x-4/3)^2-1/3

### 6.9 应用：拉格朗日插值

对于一组数据点

$$(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n), \quad x_j \neq x_k \text{ for } j \neq k, \tag{6.2}$$

的*插值函数*是一个关于连续变量 $x$ 的函数 $f(x)$，使得对所有 $k$ 都有 $f(x_k) = y_k$。这里的基本假设是，$f$ 为 $x$ 的值（不一定是观测值）生成假设的数据值 $(x, y = f(x))$。这样的函数通常具有相对简单的形式，以便*插值*得到的 $y$ 值易于计算。通常，这些值只是对由底层过程生成的实际数据的近似，但可能足够精确以供使用。在本节中，我们考虑一种最简单且最常见的插值形式，并在 Python 中实现该公式。

数据点 (6.2) 的*拉格朗日插值多项式*是 $n$ 次多项式

$$P(x) = \sum_{j=1}^n P_j(x),$$

其中

$$P_j(x) = y_j L_j(x) \quad \text{and} \quad L_j(x) = \prod_{\substack{k=1 \\ k \neq j}}^n \frac{x - x_k}{x_j - x_k}$$

大写 Pi 符号表示乘积，其用法类似于求和中的大写 Sigma。由于

$L_j(x_j) = 1$ 且对于 $i \neq j$ 有 $L_j(x_i) = 0$，

$P(x)$ 具有所需的插值性质：对所有 $k$ 都有 $P(x_k) = y_k$。

函数 `lagrange_interp(data)` 接收数据并返回插值函数的展开形式。为方便起见，我们使用函数 `data2lists(data)` 将输入的数据 (6.2) 转换为表格。

```
def data2lists(data):
    # 例如 data = '(1.7,3.2),(2.2,5.4),(-2.98,.76)'
    data = data.replace(' ','')
    data = data.replace('),',';')    # (1.7,3.2; 2.2,5.4; -2.98,.76)
    data = data.replace(')','')      # (1.7,3.2; 2.2,5.4; -2.98,.76
    data = data.replace('(','')      # 1.7,3.2; 2.2,5.4; -2.98,.76'
    tab = tl.string2table(data)      # 将数据转换为表格形式
    return tab    # [['1.7','3.2'], ['2.2','5.4'], ['-2.98','.76']]

def lagrange_interp(data):
    sum = '0'
    data = data2lists(data)
    for j in range(len(data)):
        denprod = '1'
        numprod = '1'
        # 获取公式中分子和分母的乘积：
        for k in range(len(data)):
            if k != j:
                num  = '(x' '-(' + data[k][0] + '))'
                numprod = num + '('+ numprod + ')'
                numprod = main(numprod)[0]
                den = '('+ data[j][0] +'-('+ data[k][0] +'))'+')'
                denprod = ar.main(den +'('+ denprod +')')[0]
        Lj = '(' + numprod + ')/(' + denprod + ')'
        Pj = main('('+ data[j][1] +')('+ Lj +')')[0]
        sum = main(sum +'+'+ Pj)[0]
    return main(sum)[0]
```

输入:
data = '(1.7,3.2),(2.2,5.4),(-2.98,.76)'
pol = lagrange_interp(data)
print('拉格朗日多项式:\n', pol)

输出:
拉格朗日多项式:
(22690/30303)x^2 + (5749/3885)x - 1120906/757575

### 6.10 应用：多项式微积分

在本节中，我们使用迄今为止开发的一些主要函数来构造对多项式进行微分和积分的函数。我们首先处理微分。

#### 多项式的一阶导数

函数 `deriv(P)` 返回多项式的一阶导数。它通过将多项式 P 的系数列表中的各项乘以其索引（即指数，从右边开始计数）来实现。例如，多项式

$P(x) = 5x^3 + 7x^2 + 9x + 11$

其系数列表 PL=[5, 7, 9, 11] 的导数为

$Q(x) = 15x^2 + 14x + 9$

其系数列表 QL=[15, 14, 9]。如果 L 表示 PL 的长度，那么 QL 可以看作是列表

$[5*(L-1), 7*(L-2), 9*(L-3), 11*(L-4)]$。

以下是代码：

```
def deriv(P):
    flist = main(P)[1]
    L = len(flist)
    dflist = []                # 用于存储导数的系数列表
    for k in range(L-1):
        exp = str(L-1-k)
        coeff = flist[k]
        dcoeff = ar.main( exp + '(' + coeff + ')')[0]
        dflist = dflist + [dcoeff]
    return flist2pol(dflist)
```

示例运行

输入:
P = '(3/2)x^12 + 2.004 x^10 - 5ix^8 + 6x^4 + 7x^2 + (11-5i)x + 7.2'
print(deriv(P))

输出:
18x^11+(501/25)x^9-40ix^7+24x^3+14x+11-5i

#### 切线

我们可以使用 `deriv` 来找到多项式 $P$ 在点 $(a, P(a))$ 处的切线方程，即 $y = P(a) + P'(a)(x - a)$。

```
def tangent_line(P,a):
    Q = deriv(P)
    b = ar.evaluate(P,a,'')[0]  # = P(a)
    m = ar.evaluate(Q,a,'')[0]  # P'(a) = 斜率
    tan_eqn = b + ' +('+ m +')(' + 'x' + '-' + a +')'
    tan_eqn = tl.fix_signs(tan_eqn)
    return 'y = ' + tan_eqn
```

```
----------------------------- 示例运行 -----------------------------
输入:
P = 'x^4 + 5x^3 - 3x^2 + 7x - 9'
a = '-3/4'
print(tangent_line(P,a))
-----------------------------------------------------------------------
输出:
y = -4539/256+(73/4)(x+3/4)
-----------------------------------------------------------------------
```

#### 高阶导数

函数 `dderv(P,n)` 求多项式 $P$ 的 $n$ 阶导数。

```
def dderiv(P,n):
    d = P
    for k in range(n):
        d = deriv(d)          # 前一个导数的导数
    return d
```

```
----------------------------- 示例运行 -----------------------------
输入:
P = '(2.4+3.1i)x^10 - 5ix^8 + 6x^4 + 7x^2 + 11'
for n in range(12):
    print(n,' ', dderiv(P,n))
-----------------------------------------------------------------------
输出:
0    (2.4+3.1i)x^10 - 5ix^8 + 6x^4 + 7x^2 + 11
1    (24+31i)x^9+(-40i)x^7+24x^3+14x
2    (216+279i)x^8+(-280i)x^6+72x^2+14
3    (1728+2232i)x^7+(-1680i)x^5+144x
4    (12096+15624i)x^6+(-8400i)x^4+144
5    (72576+93744i)x^5+(-33600i)x^3
6    (362880+468720i)x^4+(-100800i)x^2
7    (1451520+1874880i)x^3+(-201600i)x
8    (4354560+5624640i)x^2-201600i
9    (8709120+11249280i)x
10   8709120+11249280i
11   0
```

#### 泰勒级数

一个无穷次可微函数 $f(x)$ 关于点 $a$ 的*泰勒级数展开*是一个关于 $x$ 的无穷级数，在适当条件下收敛于 $f(x)$：

$$f(x) = \sum_{k=0}^{\infty} \frac{f^{(k)}(a)}{k!}(x-a)^k.$$

这里 $f^{(k)}$ 表示 $f$ 的 $k$ 阶导数，按照惯例，$f^{(0)} = f$。部分和

$$T_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x-a)^k$$

被称为*泰勒多项式*，对于近似 $f$ 及其积分很有用。

对于多项式 $f$，该级数是有限的，因为当 $k$ 大于 $f$ 的次数 $d$ 时，$f^{(k)} = 0$。因此，当 $n > d$ 时，泰勒级数与 $T_n$ 重合。以下函数返回多项式在 $n = \text{f 的次数}$ 情况下的泰勒级数。运行中包含一个检查。

```
def taylor_series(P,a):
    var = tl.get_var(P)
    PL = main(P)[1]                    # P 的系数列表
    t = ''                              # 初始化级数
    # 计算直到 P 的次数 len(PL)-1 的导数：
    for n in range(len(PL)):            # 生成泰勒级数项
        DP = dderiv(P,n)
        c = '('+ ar.evaluate(DP,a,'')[0]+')/('+str(ma.factorial(n))+')'
        c = ar.main(c)[0]              # 项的系数
        if c == '1':  c = ''            # 移除多余的 '1'
        if c == '-1': c = '-'
        c = tl.add_parens(c)
        if n == 1:
            t = c + '(' + var + '-' + a + ')' + '+' + t
        elif n == 0:
            t = c + t
        else:
            t = c + '(' + var + '-' + a + ')^' + str(n) + '+' + t
    t = t[:len(t)]
    return tl.fix_signs(t)
```

示例运行

输入:
P = 'x^4 - x^3 + x^2 + x + 1'; a = '1.1'
T = taylor_series(P,a)

#### 多项式的单次积分

回顾一下，一个函数的不定积分（原函数）仅由一个常数 $c$（即所谓的积分常数）确定。下面的函数 `indef_integral(P)` 返回多项式 $P$ 在 $c = 0$ 情况下的不定积分。与导数类似，该函数作用于表示 $P$ 的列表。具体来说，它将列表中的成员除以其从右数起的索引加一。例如，多项式

$$P(x) = 5x^3 + 7x^2 + 11$$

对应的列表 PL=[5,7,0,11]，其积分为

$$Q(x) = (5/4)x^4 + (7/3)x^3 + 11x + 0$$

对应的列表 QL=[5/4,7/3,0,11,0]。如果 L 表示 PL 的长度，那么 QL 可以看作

$$[5/L, 7/(L-1), 0/(L-2), 11/L-3, 0].$$

以下代码实现了这个过程。示例运行说明了一个熟悉的事实：不定积分和微分运算在相差一个常数的意义下是互逆的。

```
def indef_int(P):
    flist = main(P)[1]          # polynomial list
    L = len(flist)
    int_flist = []
    for k in range(0,L):
        exp = str(L-k)
        coeff = flist[k]
        int_coeff = ar.main('('+ coeff +')/('+ exp +')')[0]
        int_flist = int_flist + [int_coeff]
    int_flist = int_flist + ['0']
    return flist2pol(int_flist)
```

```
----------------------------- 示例运行 -----------------------------
输入：
P = '(2.4+3.1i)x^10 - 5ix^8 + 6x^4 + 7x^2 + 13'
I = indef_int(P)
print('P的不定积分：')
print(I,'\n')

D = deriv(I)
print('P的不定积分的导数：','\n')
print(D,'\n')

D = deriv(P)
I = indef_int(D)
print('P的导数的不定积分：')
print(I)
----------------------------- 输出 -----------------------------
P的不定积分：
(12/55+(31/110)i)x^11+(-5/9)ix^9+(6/5)x^5+(7/3)x^3+13x

P的不定积分的导数：
(12/5+(31/10)i)x^10-5ix^8+6x^4+7x^2+13

P的导数的不定积分：
(12/5+(31/10)i)x^10-5ix^8+6x^4+7x^2
----------------------------- -----------------------------
```

要找到 $P$ 的定积分，我们首先得到一个不定积分 $Q$，然后应用微积分基本定理，

$$\int_a^b P(x) dx = Q(b) - Q(a).$$

```
def_integral(P,a,b):
    var = tl.get_var(P)
    I = indef_integral(P)
    A = ar.evaluate(I,a,'')[0];
    B = ar.evaluate(I,b,'')[0]
    return ar.main(B+'-('+A+')')[0]  # 微积分基本定理
```

```
----------------------------- 示例运行 -----------------------------
输入：
P = '(3/2)x^12 + 2.4 x^10 - 5ix^8 + 6x^4 + 7x^2 + 11'
a = '1'; b = '3'
print(def_integral(P,a,b))
----------------------------- 输出 -----------------------------
478299251/2145-(98410/9)i
```

函数 `indef_integral_with_condition` 在满足 $I(s) = t$ 形式条件的情况下，找到多项式 $P$ 的不定积分 $I$。这使得确定积分常数成为可能。例如，多项式 $P(x) = x^2 + 3x + 5$ 的一般不定积分是
$$I(x) = (1/3)x^3 + (3/2)x^2 + 5x + c.$$
如果我们要求 $I(1) = 7$，我们得到方程 $7 = 1/3 + 3/2 + 5 + c$。因此 $c = 2 - 1/3 - 3/2 = 1/6$，所以
$$I(x) = (1/3)x^3 + (3/2)x^2 + 5x + 1/6.$$

```
def indef_integral_with_condition(P,s,t):    # I(s) = t
    I = indef_int(P)
    B = ar.evaluate(I,s,'')[0]
    c = t +  '-('+ B +')'  # 求解 c
    return main(I + '+' + c)[0]
```

```
----------------------------- 示例运行 -----------------------------
输入：
P = 'x^3 - 7x^2 + 9'
s = '1.1'; t = '2.7'
I = indef_integral_with_condition(P,s,t)
print('I = ',I)
print(t,ar.evaluate(I,s,'')[0])                    # 检查是否相等
-----------------------------------------------------------------------
输出：
I = (1/4)x^4+(-7/3)x^3+9x-535243/120000
2.7 27/10                                          # I(1.1) = 2.7
-----------------------------------------------------------------------
```

#### 多项式的迭代积分

函数 `indef_integral_with_conditions` 接受一个多项式 $P$ 和一个包含 $n$ 个条件的列表，并应用函数 `indef_integral_with_condition` $n$ 次。例如，假设我们希望对 $P(x)$ 进行两次积分，使得第一次积分 $I_1(x)$ 满足条件 $I_1(s_1) = t_1$，第二次积分满足 $I_2(s_2) = t_2$。函数 `indef_integral_with_condition` 使我们能够找到积分常数，从而完全确定 $I_1$。对后者进行积分，我们得到 $I_2(x)$。再次使用上述函数，我们可以找到积分常数，从而完全确定 $I_2$。举一个具体的例子，令 $A(t)$ 表示粒子在时间 $t$ 的加速度。如果粒子的初始速度 $V(0)$ 和初始位置 $S(0)$ 已知，那么粒子在所有时间 $t$ 的位置 $S(t)$ 可以通过两次积分来确定：一次对 $A(t)$ 积分以找到 $V(t)$，使用 $V$ 的初始条件来评估积分常数；另一次对 $V(t)$ 积分以找到 $S(t)$，使用 $S$ 的初始条件。

```
def indef_integral_with_conditions(P,C)
    C = tl.string2table(C)  # 例如 's1,t1;s2,t2'-->[[s1,t1],[s2,t2]]
    I = P
    for item in C:
        s = item[0]; t = item[1]
        I = indef_integral_with_condition(I,s,t)
        print('I = ',I)                    # 检查进度
    return main(I,'f')[0]                  # 格式化 I

----------------------------- 示例运行 -----------------------------
输入：
C = '1,2; 3,7; 5,9'                     # 三次积分
P = 'x^2-3x+ 7'
I = indef_integral_with_conditions(P,C)
-----------------------------------------------------------------------
输出：
I =  (1/3)x^3+(-3/2)x^2+7x-23/6        # I(1) = 2
I =  (1/12)x^4+(-1/2)x^3+(7/2)x^2+(-23/6)x-25/4  # I(3) = 7
I =  (1/60)x^5+(-1/8)x^4+(7/6)x^3+(-23/12)x^2 \n     +(-25/4)x-253/8                    # I(5) = 9
-----------------------------------------------------------------------
```

### 6.11 应用：特殊多项式

本节描述的多项式在纯数学和应用数学中都有广泛的应用。这些应用超出了本文的范围。我们这里的目标仅仅是开发生成这些多项式的 Python 函数。虽然有很多方法可以做到这一点，但最适合本书精神的方法是简单的递归。我们将始终使用这种方法。每个函数接受一个正整数 $n$，并返回一个变量为 $x$ 且次数为 $n$ 的多项式。这些函数由递归关系定义，这些关系定义了函数的递归方面。具体来说，这些关系将一个 $n$ 次多项式表示为次数较低的类似多项式的函数。

#### 切比雪夫多项式

这些多项式的递归关系是

$P_0 = 1, \quad P_1 = x,$

$P_n = 2xP(n-1) - P(n-2), \quad n > 2.$

函数 ChebyshevPol(n) 实现了这个递归关系。

```
def ChebyshevPol(n):
    if n == 0: return '1'
    if n == 1: return 'x'
    A = ChebyshevPol(n-1)
    B = ChebyshevPol(n-2)
    pol = '(2x)('+ A +')-('+ B +')'
    return main(pol)[4]
```

```
----------------------------- 示例运行 -----------------------------
输入：
for n in range(11): print(ChebyshevPol(n))
-----------------------------------------------------------------------
输出：
1
x
2x^2 - 1
4x^3 - 3x
8x^4 - 8x^2 + 1
16x^5 - 20x^3 + 5x
32x^6 - 48x^4 + 18x^2 - 1
64x^7 - 112x^5 + 56x^3 - 7x
128x^8 - 256x^6 + 160x^4 - 32x^2 + 1
256x^9 - 576x^7 + 432x^5 - 120x^3 + 9x
512x^10 - 1280x^8 + 1120x^6 - 400x^4 + 50x^2 - 1
-----------------------------------------------------------------------
```

#### 勒让德多项式

这些多项式的递归关系是

$P_0 = 1, \quad P_1 = x,$

$P_n = (2 - 1/n)xP(n - 1) + (1/n - 1)P(n - 2), \quad n > 2.$

函数 LegendrePol(n) 实现了这个关系。

```
def LegendrePol(n):
    if n == 0: return '1'
    if n == 1: return 'x'
    A = LegendrePol(n-1)          # 获取前两个多项式
    B = LegendrePol(n-2)
    pol = '(2-1/'+ str(n) +')x('+ A +')+(1/'+str(n)+'-1)('+ B +')'
    return main(pol)[4]
```

```
----------------------------- 示例运行 -----------------------------
输入：
for n in range(11): print(LegendrePol(n))
```

#### 拉盖尔多项式

这些多项式的递推关系为

$P_0 = 1, \quad P_1 = 1 - x,$

$P_n = (2 - 1/n - x/n)P(n - 1) + (1/n - 1)P(n - 2), \quad n > 2.$

```python
def LagurrePol(n):
    if n == 0: return '1'
    if n == 1: return '1-x'
    A = LagurrePol(n-1)
    B = LagurrePol(n-2)
    pol = '(2-1/'+str(n)+'-x/'+ str(n) +')('+ A +')'+ \
          '(1/'+str(n)+'-1)('+ B +')'
    return  main(pol)[4]
```

```
----------------------------- 示例运行 -----------------------------
输入：
for n in range(11): print(LagurrePol(n))
-----------------------------------------------------------------------
输出：
1
1-x
(1/2)(x^2 - 4x + 2)
(1/6)(- x^3 + 9x^2 - 18x + 6)
(1/24)(x^4 - 16x^3 + 72x^2 - 96x + 24)
(1/120)(- x^5 + 25x^4 - 200x^3 + 600x^2 - 600x + 120)
(1/720)(x^6 - 36x^5 + 450x^4 - 2400x^3 + 5400x^2 - 4320x + 720)
(1/5040)(- x^7 + 49x^6 - 882x^5 + 7350x^4 - 29400x^3 + 52920x^2
          - 35280x + 5040)
(1/40320)(x^8 - 64x^7 + 1568x^6 - 18816x^5 + 117600x^4
          - 376320x^3 + 564480x^2 - 322560x + 40320)
(1/362880)(- x^9 + 81x^8 - 2592x^7 + 42336x^6 - 381024x^5
+ 1905120x^4 - 5080320x^3 + 6531840x^2 - 3265920x
+ 362880)
(1/3628800)(x^10 - 100x^9 + 4050x^8 - 86400x^7 + 1058400x^6
- 7620480x^5 + 31752000x^4 - 72576000x^3 + 81648000x^2
- 36288000x + 3628800)
```

#### 埃尔米特多项式

这些多项式的递推关系为

$P_0 = 1, \quad P_1 = 1 - x,$
$P_{n+1} = xP_n - P_n'$

```python
def HermitePol(n):
    if n == 0: return '1'
    A = HermitePol(n-1)
    B = deriv(A)
    pol = 'x('+ A + ')-('+ B + ')'
    return main(pol,'i')[0]
```

```
----------------------------- 示例运行 -----------------------------
输入：
for n in range(11): print(HermitePol(n))
-----------------------------------------------------------------------
输出：
1
x
x^2-1
x^3+(-3)x
x^4+(-6)x^2+3
x^5+(-10)x^3+15x
x^6+(-15)x^4+45x^2-15
x^7+(-21)x^5+105x^3+(-105)x
x^8+(-28)x^6+210x^4+(-420)x^2+105
x^9+(-36)x^7+378x^5+(-1260)x^3+945x
x^10+(-45)x^8+630x^6+(-3150)x^4+4725x^2-945
-----------------------------------------------------------------------
```

## 多项式的整除性与根

一个非常数多项式 $B$ 被称为*整除*多项式 $A$，如果存在一个非常数多项式 $Q$ 使得 $A(x) = B(x)Q(x)$。此时多项式 $B$ 和 $Q$ 被称为 $A$ 的*除数*或*因子*。例如，$3x + 2$ 和 $(4x - 1)$ 整除 $12x^2 + 5x - 2$，因为 $12x^2 + 5x - 2 = (3x + 2)(4x - 1)$。我们排除常数多项式以避免平凡情况。在本章中，我们构建一个围绕这些概念的模块。具体来说，我们构建了第4章讨论过的除法算法和扩展最大公约数的多项式版本。所有多项式的系数都是高斯有理数或模正整数的整数。该模块以导入语句开头

```python
------------------------- PolyDiv.py -------------------------
import PolyAlg as pl
import Arithmetic as ar
import Tools as tl
import Number as nm
import math as ma
---------------------------------------------------------------
```

### 7.1 多项式除法算法

读者会记得，整数 $a$ 和 $b$ 的除法算法断言存在唯一的整数 $q$ 和 $r$ 使得

$$a = qb + r, \quad 0 \le r < |b|.$$

对于多项式有一个类似的定理。它断言对于给定的多项式 $A$ 和 $B$，存在多项式 $Q$ 和 $R$（在常数倍意义下唯一）使得

$$A = Q B + R, \quad \deg(R) < \deg(B).$$

与整数情况类似，$A$ 被称为*被除数*，$B$ 被称为*除数*，$Q$ 被称为*商*，$R$ 被称为*余数*。例如，对于 $A = x^5 - 2x^3 + 7x^2 - 5x + 11$ 和 $B = 2x^2 + 1$，有

$$Q(x) = (1/2)x^2 - (5/4)x + 7/2 \quad \text{且} \quad R(x) = -(15/4)x + 15/2,$$

读者可以验证。

多项式 $Q$ 和 $R$ 可以通过 $A$ 除以 $B$ 的长除法获得。以下是一个长除法算法的示例，其组织方式遵循下面的编码实现。我们包含了所有系数（包括零），因为它们在代码中构成了列表 AL、BL 和 CL。

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_129_0.png)

函数 `div_alg(A,B)` 实现了该算法。它接受多项式 $A, B$ 并返回商 $Q$ 和余数 $R$。

```python
def div_alg(A,B):                                    # polynomial strings
    var =  tl.get_var(A)
    pl.var = var                                     # global for PolyAlg
    AL = pl.main(A)[1]                               # polynomial list for A
    BL = pl.main(B)[1]                               # polynomial list for B
    degree_A = len(AL) - 1
    degree_B = len(BL) - 1
    if degree_A < degree_B:                          # trivial case
        Q = '0';
        R = A;
        return Q, R
    if degree_B == 0 and B != '0':
        Q = pl.main('('+A+')/('+B+')')[0]            # divide by constant B
        R = '0'
        return Q, R
    Q = ''                                           # initialize quotient string
    while True:
        degree = len(AL) - len(BL)
        q = '('+ AL[0] +')/('+ BL[0] +')'    # q = AL[0]/BL[0]
        q = ar.main(q)[0]
        # attach power to q:
        Q = Q + '('+ '('+ q +')' + var + '^' + str(degree) +')'
        Q,QL = pl.main(Q)[0:2]
        CL = pl.scalar_prod(q,BL)
        # attach 0's to DL to match degree of AL
        CL = CL + tl.zero_list(len(AL) - len(BL))
        AL = pl.pol_diff(AL,CL)
        if len(AL)< len(BL):
            break                    # done
    RL = AL
    R = pl.flist2pol(RL)            # convert to polynomial
    return Q, R
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
A =  6x^7 + (2/5+3i)x^3 + (5.3/2)x^2 - 3.4x + 2
B =  2x^2+x+4/i
Q, R = div_alg(A,B)
print('Q =',Q)
print('R =',R)
----------------------------------
输出：
Q = 3x^5+(-3/2)x^4+(3/4+6i)x^3+(-3/8-6i)x^2+(-929/80+6i)x
    +3061/160-(15/4)i
R = (-1489/32-(427/10)i)x+17+(3061/40)i
----------------------------------
```

### 7.2 多项式的扩展最大公约数

多项式 $A(x)$ 和 $B(x)$ 的扩展最大公约数算法断言存在唯一的多项式 $G(x)$、$S(x)$ 和 $T(x)$，其中 $G$ 是首一的，使得

- $G(x)$ 整除 $A(x)$ 和 $B(x)$。
- 如果 $D(x)$ 整除 $A(x)$ 和 $B(x)$，那么 $D(x)$ 整除 $G(x)$。
- $G(x) = S(x)A(x) + T(x)B(x)$。

$G(x)$ 被称为 $A(x)$ 和 $B(x)$ 的*最大公约数*（gcd）。注意，$G(x)$ 的任何标量倍数在适当调整 $S$ 和 $T$ 后也具有这些性质。要求 $G$ 是首一的使得 $G$、$S$、$T$ 唯一。

以下函数接受一对具有高斯有理系数的多项式 $A(x)$ 和 $B(x)$，并找到多项式 $G(x)$、$S(x)$ 和 $T(x)$。代码与整数版本完全类似。区别在于使用了多项式版本的除法算法。

```python
def poly_gcd(A,B,var): # assumes degree A > degree B
    R0 = A; R1 = B
    S0 = '1'; T0 = '0' # initial values
    i = 0
    while True:
        if i == 0: Q = ''
        G = R0; S = S0; T = T0 # save these: to be returned
        if R1 == '0': break
        Q,R2 = div_alg(R0,R1) # R0 = Q*R1 + R2
        S2 = S0 + '-('+ Q +')('+ S1 +')' # S2 = S0 - Q*S1
        T2 = T0 + '-('+ Q +')('+ T1 +')' # T2 = T0 - Q*T1
        S2 = pl.main(S2)[0]
        T2 = pl.main(T2)[0]

        R0 = R1; R1 = R2 # shift
        S0 = S1; S1 = S2 # shift
        T0 = T1; T1 = T2 # shift
        i += 1
    Gmonic,Gmoniclist = pl.main(G)[2:4] # monic version of G
    Gmultiplier = Gmoniclist[0]
    # divide by Gmultiplier
    S = pl.main('(1/('+ Gmultiplier + '))' + '(' + S + ')')[0]
    T = pl.main('(1/('+ Gmultiplier + '))' + '(' + T + ')')[0]
    if tl.isarithmetic(G): # G a constant
        G = '1'
    else:
        G = pl.main('(1/('+ Gmultiplier + '))' + '(' + G + ')')[0]
    return G,S,T
```

```
输入：
A = '18x^3 -42x^2 + 30x -6'
B = '-12x^2 + 10x - 2'
G,S,T = poly_gcd(A,B,'x')
print('G = ',G)
print('S = ',S)
print('T = ',T)
```

```
输出：
G = x-1/3
S = 2/9
T = (1/3)x-1/2
```

### 7.3 有理根与线性因子

多项式 $P(x)$ 的一个*根*或*零点*是指使得 $P(a) = 0$ 的 $x$ 值 $a$。零点 $a$ 会产生多项式的一个线性因子 $x - a$。事实上，根据除法算法，存在多项式 $Q(x)$ 和 $R(x)$ 使得

$P(x) = Q(x)(x - a) + R(x)$，其中 $\deg(R(x)) < \deg(x - a) = 1$。

如果 $P(a) = 0$，那么常数 $R$ 必须为零，因此 $P(x) = Q(x)(x - a)$。

如果 $P(x)$ 具有有理系数，我们可以使用所谓的**有理根定理**来找到 $P$ 的有理零点（如果有的话）。该定理适用于具有整数系数的多项式，但由于任何具有有理系数的多项式都是一个常数乘以一个具有整数系数的多项式，因此这里没有一般性的损失。该定理断言，如果一个具有整数系数的多项式

$P(x) = a_k x^k + a_{k-1} x^{k-1} + \cdots + a_1 x + a_0$

有一个有理根 $r$，那么 $r$ 必须是 $m/n$ 的形式，其中 $m$ 是 $a_0$ 的因子，$n$ 是 $a_k$ 的因子。该定理对非有理根没有任何说明。例如，虽然该定理能检测到多项式 $(x - 1)(x^2 - 2)(x^2 + 1)$ 的根 $x = 1$，但它无法检测到根 $\pm \sqrt{2}, \pm i$。由于没有通用方法来找到多项式的所有精确根，我们仅限于寻找有理根。

第一步是找到比值 $m/n$。以下函数实现了这一点。

```
def form_ratios(N,D):
    # input: positive numerator N, denominator D
    # output: reduced ratios divN/divD as strings
    R = []                                    # list for ratios
    divN = nm.generate_divisors(N)            # list of divisors of N
    divD = nm.generate_divisors(D)            # list of divisors of D
    for i in range(len(divN)):
        for j in range(len(divD)):
            g = ma.gcd(divN[i], divD[j])
            rnum = divN[i]/g                  # reduces ratio divN[i]/divD[j]
            rden = divD[j]/g
            r = ar.main(str(rnum) +'/'+ str(rden))[0]
            R.append(r)                       # append reduced fraction r
            if r != '0':
                r = tl.fix_signs('-' + r)
                R.append(r)                   # append negative of r as well
    R = list(set(R))                          # remove duplicates
    return R
```

函数 `get_roots_and_factors(P)` 接受一个多项式 $P(x)$ 并返回其（有理）线性因子、它们的重数（即线性因子出现的幂次）、没有有理根的剩余因子以及根本身。

```
def get_roots_and_factors(pol):
    # output:lists of roots, multiplicity, factors
    var = tl.get_var(pol)
    ipol,ilist = pl.main(pol)[4:6]        # integer coefficients
    L = len(ilist)                        # = degree_pol + 1
    N = ilist[L-1]                        # constant term
    M = ilist[0]                          # multiplier
    D = ilist[1]                          # leading coefficient
    pol = pl.flist2pol(ilist[1:])
    ratios = form_ratios(abs(int(N)),abs(int(D)))   # possible roots
    roots = []
    factors = []
    multiplicity = []
    A = pol                               # dividend for division algorithm
    for r in ratios:
        if A == '0': break
        if ar.evaluate(A,r,'')[0] != '0':        # check if r a root
            continue                       # r not a root; skip iteration
        roots.append(r)                    # got a root
        if r == '0':                       # get factor (var-0)
            B = var
        else:
            B = tl.fix_signs(var + '-'+ str(r)) # get factor (var-r)
        m = 0                              # initialize multiplicity
        while True:                        # keep dividing out factor
            Q, R = div_alg(A,B)
            if R == '0':                   # if B is a factor,
                m += 1                     # then update multiplicity
                A = Q                      # old A with factor B divided out
            else:
                break
        factors.append(B)                  # linear factor B
        multiplicity.append(m)             # its multiplicity
        # A now has all linear factor divided out
    A = pl.main( '('+ M +')(' + A +')')[2] # absorb M into A
    factors = [A] + factors
    multiplicity = [1] + multiplicity  # trivial multiplicity for  A
    return roots, multiplicity, factors
```

```
---------------------------------- 示例运行 ----------------------------------
输入:
pol = '60x^8-104x^7+7x^6+85x^5-185x^4+227x^3-136x^2+38x-4'
roots, multiplicity, factors = get_roots_and_factors(pol)
print('roots:        ', roots)
print('multiplicity: ', multiplicity)
print('factors:      ',factors)
---------------------------------- 输出 ----------------------------------
roots:        ['1/2', '2/5', '1/3']
multiplicity: [1, 1, 1, 2]           # multiplicity of A included
factors:      ['60(x^4-x^2-2)', 'x-1/2', 'x-2/5', 'x-1/3']
```

函数 `factor_polynomial(P)` 接受一个多项式 P 并连接由 `get_roots_and_factors(P)` 提供的因子。

```
def factor_polynomial(pol):
    roots, multiplicity, factors = get_roots_and_factors(pol)
    if len(factors) == 1: return pol
    factorization = ''
    for k in range(len(factors)): # run through factors
        f = factors[k]
        if f == '1':                    # trivial factor
            continue
        if '+' in f or '-' in f:
            f = '(' + f + ')'
        m = multiplicity[k]
        if m == '':
            continue
        if m != 1:
            factorization += f + '^' + str(m)
        else:
            factorization += f
    return factorization
```

```
----------------------------- 示例运行 -----------------------------
输入:
pol = '60x^8+(-104)x^7+7x^6+85x^5+(-185)x^4+227x^3+(-136)x^2+38x-4'
factorization = factor_polynomial(pol)
#check:
pl.main(factorization)[0]
-----------------------------------------------------------------------
输出:
60(x^4-x^2-2)(x-2/5)(x-1/2)^2(x-1/3)
60x^8-104x^7+7x^6+85x^5-185x^4+227x^3-136x^2+38x-4
-----------------------------------------------------------------------
```

### 7.4 模除法算法

具有整数系数的多项式模 *p* 的除法算法与具有有理系数的多项式类似。区别在于需要除以系数的运算。这反映在代码中计算*倒数*量的过程中。该计算使用了第4章中的模乘逆元函数 `mod_mult_inv`，如果逆元不存在则返回 -1。

126

7 多项式可除性与根

```
def div_alg_mod(A,B,p): # A,B polynomial strings, p positive integer
    #returns quotient and remainder
    var =  tl.get_var(A)
    AL = pl.main_mod(A,p)[1]        # reduced polynomial list of A
    BL = pl.main_mod(B,p)[1]        # reduced polynomial list of B
    if BL[0] == '0': return
    degree_A = len(AL) - 1
    degree_B = len(BL) - 1
    if degree_A < degree_B:          # trivial case
        Q = '0';
        R = A;
        return Q, R
    if degree_B == 0:
        reciprocal =  str(nm.mod_mult_inv(int(BL[0]),p))
        if reciprocal == '-1':
            return 'none','none'     # division not possible
        Q = pl.poly_mod('('+ A +')('+ reciprocal +')',p)[0]
        R = '0'
        return Q, R
    Q = ''   # initialize quotient string
    while True:
        degree = len(AL) - len(BL)
        reciprocal = str(nm.mod_mult_inv(int(BL[0]),p))
        if reciprocal == '-1':
            return 'none','none'     # division not possible
        q = '('+ AL[0] +')('+ reciprocal +')'
        q = pl.strmod(ar.main(q)[0],p)   # q = AL[0]/BL[0]
        # attach power to q:
        Q = Q + '+'( '('+q+')' + var + '^' + str(degree) + ')'
        Q,QL = pl.poly_mod(Q,p)[0:2]
        CL = pl.pol_sclar_prod(q,BL)      # C = q*B
        # attach 0's to DL to match degree of AL
        CL = CL + ['0' for k in range(len(AL) - len(BL))]
        AL = pl.pol_diff(AL,CL)
        AL = pl.integerlist2modlist(AL,p) # reduce
        if len(AL)< len(BL): break        # done
    RL = AL
    R = pl.flist2pol(RL)                 # convert list to polynomial
    return Q, R
```

```
----------------------------- 示例运行 -----------------------------
输入:
A = 'x^5-2x^3+7x^2-4x+11'
B = '4x^2+3x+4'
output_list = []
for p in range(2,12):       # calculate mod p Q,R for p = 2 to 11
    Q,R = div_alg_mod(A,B,p)
    row = ['mod',str(p),'  Q =',Q,'  R =',R]
    output_list.append(row)
tl.format_print(output_list, 3, 'left')
```

输出：
mod  2    Q =  x^4+x              R =  1
mod  3    Q =  x^3+1              R =  2x+1
mod  4    Q =  3x^4+2x^2+x        R =  3
mod  5    Q =  4x^3+2x^2+4x+3     R =  x+4
mod  6    Q =  none                R =  none
mod  7    Q =  2x^3+2x^2+3x+1     R =  2x
mod  8    Q =  none                R =  none
mod  9    Q =  7x^3+6x^2+6x+7     R =  5x+1
mod 10    Q =  none                R =  none
mod 11    Q =  3x^3+6x^2+3x+10    R =  9x+4

### 7.5 模扩展最大公因数

函数 `poly_gcd_mod(A,B,p)` 是 `poly_gcd` 的模类比。它接受具有整数系数的多项式 A 和 B，并返回 A(x) 和 B(x) 的最大公因数 G(x)，以及多项式 S(x) 和 T(x)，所有系数均在模 p 下，使得 G(x) = S(x)A(x) + T(x)B(x)。

```
def poly_gcd_mod(A,B,p):          # assumes degree A > degree B
    R0 = A; R1 = B
    S0 = '1'; T0 = '0' # initial values
    S1 = '0'; T1 = '1'
    i = 0
    while True:
        G = R0; S = S0; T = T0      # save: returned by function
        if R1 == '0': break
        Q,R2 = div_alg_mod(R0,R1,p) # R0 = Q*R1 + R2
        if Q == 'none' or R2 == 'none':
            return 'none','none','none'
        S2  = S0 + '-('+ Q +')('+ S1 +')' # S2 = S0 - Q*S1
        T2  = T0 + '-('+ Q +')('+ T1 +')' # T2 = T0 - Q*T1
        S2 =pl.poly_mod(S2,p)[0]
        T2 =pl.poly_mod(T2,p)[0]
        R0 = R1; R1 = R2            # shift
        S0 = S1; S1 = S2            # shift
        T0 = T1; T1 = T2            # shift
        i += 1
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = '8x^6+14x^5+12x^4+61x^3+70x^2+60x+105'
B = '10x^5+18x^4+35x^3+63x^2+30x+54'
output_list = []
for p in range(2,12):
    G,S,T = poly_gcd_mod(A,B,p)
    row = ['mod',str(p),'G =',G,'S =',S,'T =',T]
    output_list.append(row)
tl.format_print(output_list, 2, 'left')
```

输出：

```
mod  2  G =  x+1              S =  x+1              T =  x
mod  3  G =  2x^4+x^2         S =  1                T =  x+1
mod  4  G =  none             S =  none             T =  none
mod  5  G =  4x^2+1           S =  x+4              T =  4x^3+3x^2+4
mod  6  G =  none             S =  none             T =  none
mod  7  G =  2x^2+3           S =  5x^2+6x+1        T =  3x^3+x^2+4x+2
mod  8  G =  none             S =  none             T =  none
mod  9  G =  none             S =  none             T =  none
mod 10  G =  none             S =  none             T =  none
mod 11  G =  6x^3+7x^2+9x+5  S =  x+3              T =  8x^2+6x+2
```

### 7.6 模根与模因式分解

要找到具有整数系数的多项式 $P(x)$ 在模 $p$ 下的根，只需遍历余数 $r = 0, 1, 2, \dots p - 1$，检查 $P(r) = 0$ 是否成立。

```
def get_mod_roots(pol,var,p):
    roots = []
    for r in range(1,p):
        if pl.pol_mod_eval(pol,str(r),p) == 0:
            roots.append(r)                    # got a root
    return roots
```

函数 `get_mod_factors(P,p)` 是 `get_factors(P)` 的类比。

```
def get_mod_factors(P,p):
# output: roots, multiplicity, factors lists
    var = tl.get_var(P)
    lin_factors = []
    multiplicity = []
    A = pl.poly_mod(P,var,p)[0]
    roots = get_mod_roots(A,var,p)            # get all roots first
    if roots == []: return P
    for r in roots:
        if r == 0:
            B = var
        else:
            B = tl.fix_signs(var + '-'+ str(r))
        m = 0                                     # initialize multiplicity
        while True:
            Q, R = div_alg_mod(A,B,p)
            if R == '0':
                m += 1
                A = Q
            else: break
        # A now has all linear factors divided out
        lin_factors.append(B)
        multiplicity.append(m)
    leftover_factor = A
    return lin_factors, multiplicity, leftover_factor
```

函数 `factor_pol_mod(P,p)` 是函数 `factor_pol(P)` 的类比。它接受一个多项式 P 和一个整数 p > 1，并返回其在模 p 下的因式分解。

```
def factor_pol_mod(P,p):
    lin_factors, multiplicity, leftover = get_mod_factors(P,p)
    factorization = ''
    for k in range(len(lin_factors)):
        lf = lin_factors[k]
        if '+' in lf or '-' in lf:
            lf = '(' + lf + ')'
        m = multiplicity[k]
        if m == 0:
            continue
        if m != 1:
            factorization += lf + '^' + str(m)
        else:
            factorization += lf
    if not tl.isarithmetic(leftover):
        leftover = '(' + leftover + ')'
    if leftover == '1':
        leftover = ''
    return leftover + factorization
```

示例运行

```
输入：
P = '48x^6+(-356)x^5+984x^4+(-1361)x^3+1286x^2+(-1005)x+350'
for p in range(2,13):
    factorization = factor_pol_mod(P,p)
    print('mod',p,': ',factorization)
```

输出：
mod 2:  x(x-1)^2
mod 3:  (x^2+1)(x-1)^3
mod 4:  (3x^2+3)(x-2)
mod 5: 3x^2(x-2)(x-3)^2(x-4)
mod 6: (4x^2+1)(x-1)^2(x-4)
mod 7: (6x^2+6)x(x-3)(x-6)^2
mod 8: (4x^4+7x^2+3)(x-6)
mod 9: (3x^3+4x^2+3x+4)(x-1)^2(x-7)
mod 10: (8x^3+2x^2+4x+5)x(x-3)^2
mod 11: (4x^2+4)(x-8)^3(x-10)
mod 12: (4x^4+4x^3+11x^2+4x+7)(x-10)

## 多元代数

在本章中，我们构建模块 `MultiAlg.py`，该模块接受一个涉及具有高斯有理系数（也称为标量）的多个变量的单项式的表达式，并将其转换为单个有理函数。该模块以导入语句开头

```
------------------------- MultiAlg.py -------------------------
import Arithmetic as ar
import Tools as tl
import Number as nm
from operator import itemgetter
-----------------------------------------------------------------
```

### 8.1 有理函数及其表示

*多元单项式*，或简称*单项式*，是由字母（变量）的正整数次幂和一个称为*系数*的复数组成的表达式。通常省略等于 1 的幂和系数。单项式的*次数*是其指数之和。例如，$2y^3x^2z$ 是一个变量 $x$、$y$、$z$ 的单项式，系数为 2，次数为 6。单项式相乘时，系数相乘，相同变量的指数相加。例如，

$$(3x^3y^2z)(2.1ixyz) = 6.2ix^4y^3z^2.$$

我们将常数 $c$ 视为单项式，如 $c = cx^0y^0z^0$。

*多元多项式*或*多变量多项式*是多个变量的单项式的和，称为多项式的*项*。多项式的*次数*是其项的最大次数。多元多项式，与单变量多项式一样，通过通常的代数技术进行加、减、乘和幂运算：单项式相乘并合并同类项，例如，

$$3x^2(zy + xy) + 5yx^3 = 3x^2yz + 8x^3y.$$

我们按单项式的次数对多项式的项进行排序，从最高次开始。为了可读性，单项式内的变量按字母顺序排列。上例中的右侧遵循了这些约定。

多元*有理函数*是多元多项式的比。有理函数可以像普通分数一样进行加、减、乘或除。例如，如果 $P$、$Q$、$R$、$S$ 是多项式，那么

$$\frac{P}{Q} \frac{R}{S} = \frac{P R}{Q S}$$

以及

$$\frac{P}{Q} + \frac{R}{S} = \frac{P S + R Q}{Q S}.$$

注意，多项式 $P$ 可以视为有理函数 $P/1$。这在计算中很有用，因为它允许多项式和有理函数在同等基础上处理。

在模块中，单项式由一个包含系数和变量指数的列表表示，该列表在运行时获得。例如，如果变量列表是 $['x', 'y', 'z']$，那么单项式 $(3.1 + 2.5i)z^6x$ 由列表 $['3.1+2.5i', 1, 0, 6]$ 表示。多项式表示为单项式列表的列表。例如，对于上述变量列表，单项式 $2z^3xy^2 + 3y$ 由双层列表表示

$[['2', 1, 2, 3], ['3', 0, 1, 0]]$。

有理函数由两个双层列表表示，第一个是分子列表，第二个是分母列表。例如，对于上述变量列表，表达式 $(2z^3xy^2 + 3y)/(7z^6x^4 - 13)$ 由列表表示

$[[['2', 1, 2, 3], ['3', 0, 1, 0]], [['7', 4, 0, 6], ['-13', 0, 0]]]$。

虽然这种嵌套列表可能看起来过于复杂，但事实证明它们非常适合执行涉及有理函数的复杂代数运算，因为这些运算本身就是多层次的。

### 8.2 概述

以下是该模块主函数的代码。输出是一个具有高斯有理系数的有理表达式，以及一个具有高斯整数系数和补偿乘数的有理表达式。同时返回这些表达式的列表。

```python
def main(expr):
    global idx                    # points to current character in expr
    global varlist                # list of variable names in expr
    varlist = tl.get_vars(expr)[0]        # extract variable list
    if varlist == []:                       # no varlist?
        z,c = ar.main(expr)                # then use arithmetic
        return z,c,'',''
    expr = tl.attach_missing_exp(expr,varlist)
    expr = tl.fix_signs(expr)
    expr = tl.fix_operands(expr)
    expr = tl.insert_asterisks(expr,varlist)
    idx = 0                                # point to beginning of expr
    R = allocate_ops(expr,0)               # do the calculations
    num = R[0]; den = R[1]
    num = combine_monos(num)               # simplify polynomial
    den = combine_monos(den)
    num = sort_list(num)
    den = sort_list(den)
    ratlist = [num,den]
    rat = list2rational(ratlist)
    irat, iratlist = list2int_rational(ratlist)
    return rat,ratlist,irat,iratlist
```

```
----------------------------- 示例运行 -----------------------------
输入：
expr = 'z_2/(x-1.1) + 3x/(y1-3.2i)'
rat,rat_list, irat, irat_list = main(expr)
print(rat)
print(irat)
-----------------------------------------------------------------------
输出：
(3x^2+y1z_2+(-33/10)x+(-16/5)iz_2)/(xy1+(-11/10)y1+(-16/5)ix+(88/25)i)
5(30x^2+10y1z_2-33x-32iz_2)/(50xy1-55y1-160ix+176i)
-----------------------------------------------------------------------
```

请注意，该函数允许带下标的变量，在此例中为 y1。唯一的条件是，不能同时存在带下标和不带下标的同字母变量。例如，变量 x 和 x1 不能出现在同一个表达式中，因为这会使 `get_vars` 函数混淆。

### 8.3 合并单项式

计算是在前面描述的多重列表上进行的。以下函数是这些计算的核心。它将具有相同幂次的单项式合并成一个多项式列表。

```python
def combine_monos(P):
    # eg. [['2',3,4],['5',3,4],['-3',8,9]]-->[['7',3,4],['-3',8,9]]
    Q = []                          # for reduced polynomial
    if len(P) == 1:
        return P
    for i in range(len(P)-1):
        if P[i] == '': continue     # already added
        M = P[i]                    # ith monomial: [coeff,powers]
        # add succeeding like monomials to M:
        for j in range(i+1,len(P)):
            if P[j] == '':
                continue
            N = P[j]
            if M[1:] == N[1:]:      # if powers same, add coefficients
                coeffsum = ar.main(M[0] + '+(' + N[0] +')')[0]
                M[0] = coeffsum     # update M's coefficient
                P[j] = ''           # mark as already added
        Q.append(M)                 # append nonzero monomial in P[i]
    leftover_mono = P[len(P)-1]
    if leftover_mono != '' and leftover_mono[0] != '0':
        Q.append(leftover_mono)     # pick up leftover monomial at end
    return Q
```

为了理解该函数的工作原理，考虑列表

P = [['2',3,4], ['4',8,9], ['5',3,4],['-3',8,9], ['11',3,4]]，

对于变量列表 ['x', 'y']，它表示多项式

$2x^3y^4 + 4x^8y^9 + 5x^3y^4 - 3x^8y^9 + 11x^3y^4$。

该函数获取第一个单项式的列表 ['2',3,4]，将所有具有相同指数的单项式列表添加到其中，然后将后者标记为空字符串以表示它已被添加。此过程产生新列表

P = [['18',3,4], ['4',8,9], '', ['-3',8,9], '']。

然后，后者列表经历相同的过程，产生最终列表

P = [['18',3,4], ['1',8,9],'', '', '']。

函数返回 [['18',3,4], ['1',8,9]]。

### 8.4 标量和变量转换函数

以下函数用于将标量转换为有理多重列表。

```python
def scalar2mono(s):                    # attach scalar to zero list
    return [s] + [0 for k in range(len(varlist))]

def scalar2rat(s):
    return [[scalar2mono(s)], [scalar2mono('1')]]
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
varlist = list('xyz')
print(scalar2mono('2.3/i'))
----------------------------------
输出：
[[['2.3/i', 0, 0, 0]], [['1', 0, 0, 0]]]
----------------------------------
```

接下来的函数用于将变量转换为有理多重列表。它们与上述标量转换函数类似。

```python
def var2mono(var,exp):                  # variable and its exponent
    # e.g. 'x^2' -> ['1',2,0,...]
    M  = scalar2mono('1',len(varlist))
    position = varlist.find(var)
    M[position+1] = exp                 # put exponent in correct position
    return M

def var2rat(var,exp):
    num = var2mono(ch,exp)
    den = scalar2mono('1',len(varlist))
    R = [[num], [den]]
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
varlist = list('xyz')
print(var2rat('y',7))
----------------------------------
输出：
[[['1', 0, 7, 0]], [['1', 0, 0, 0]]]                    # = y^7
----------------------------------
```

### 8.5 计算

本节中的函数执行实际的计算，遵循有理函数中运算的自然层次结构。第一个函数接受两个单项式列表，将它们的系数相乘，并将指数相加。

```python
def multiply_monos(M,N):          # returns product of monomials M,N
    K = []                          # output list
    # multiply coefficients M[0], N[0]:
    coeff_prod  = ar.main('('+ M[0] +')'+'('+ N[0] +')')[0]
    K.append(coeff_prod)
    for i in range(1,len(N)):       # add integer exponents of like vars
        K.append(M[i] + N[i])
    return K
```

```
----------------------------- 示例运行 -----------------------------
输入：
M = ['2',3,4,5]                    # 2x^3y^4z^5
N = ['-3',6,7,8]                   # -3x^6y^7z^8
print(multiply_monos(M,N))
-----------------------------------------------------------------------
输出：
['-6', 9, 11, 13]                  # -6x^9y^11z^13
-----------------------------------------------------------------------
```

函数 `multiply_pols(P,Q)` 接受两个多项式多重列表 P 和 Q，将 P 中的单项式子列表 M 与 Q 中的单项式子列表 N 的所有可能对相乘，然后通过合并单项式来简化结果。

```python
def multiply_pols(P,Q):            # multiplies 2 lists of monomials
    R = []                          # list for product polynomial
    for M in P:                     # get all possible products M*N
        for N in Q:
            K = multiply_monos(M,N)
            R.append(K)             # append product to pol list R
    R = combine_monos(R)            # collect terms
    return R
```

```
----------------------------- 示例运行 -----------------------------
输入：
P = [['2',3,4,5], ['-1',6,7,8]]
Q = [['5',9,10,11], ['7',12,14,16]]
print(multiply_pols(P,Q))
-----------------------------------------------------------------------
输出：
[['10', 12, 14, 16], ['14', 15, 18, 21], ['-5', 15, 17, 19], ['-7', 18, 21, 24]]
-----------------------------------------------------------------------
```

函数 `multiply_rationals(R,S)` 将有理列表 R 和 S 的分子 R[0]、S[0] 与分母 R[1]、S[1] 分别相乘，从而形成乘积的分子和分母。函数 `divide_rationals(R,S)` 将 S 取倒数，然后将结果与 R 相乘。

```python
def multiply_rationals(R, S):    # R = [R[0],R[1]] S = [S[0],S[1]]
    num = multiply_pols(R[0], S[0])    # multiply numerators
    den = multiply_pols(R[1], S[1])    # multiply denominators
    return [num,den]

def divide_rationals(R,S):
    T = [S[1],S[0]]                    # invert S
    return multiply_rationals(R,T)
```

函数 `rational_power(R,n)` 接受一个有理列表 R 和一个整数 n，并返回幂 R^n。

```python
def rational_power(R,n):
    need_to_invert = False
    if n == 1: return R                # no exponentiation
    if n == 0:
        num = ['1'] + [0 for k in range(len(R[0][0])-1)]
        den = num
        return [num,den]    # returns rational list representing '1'
    if n < 0:
        n = -n
        need_to_invert = True
    S = R
    for i in range(n-1):        # multiply R times itself n-1 times
        S = multiply_rationals(S, R)
    num = S[0]; den = S[1]
    if need_to_invert:
        return [den,num]
    return [num,den]
```

以下函数组最终汇聚到一个将有理列表乘以标量的函数。例如，如果 s ='1/2' 且

R = [[['2',3,4,5], ['-1',6,7,8]], [['5',9,10,11], ['7',12,13,14]]]，

### 8.6 分配器

函数 `allocate_ops(expr,mode)` 将计算任务分配给上一节的相应函数。它与第6章中的同名函数类似。

```python
def allocate_ops(expr,mode):
    global idx, varlist
    R = []
    while idx < len(expr):
        ch = expr[idx]
        if tl.isnumeric(ch):
            start = idx
            s,idx = tl.extract_numeric(expr, start)
            R =  scalar2rat(s)
        elif tl.isletter(ch):
            var,idx = tl.extract_var(expr,idx)
            R = var2rat(var,1)
        elif ch == '+':
            if mode > 0: break            # wait for higher mode
            idx += 1
            S = allocate_ops(expr,0)
            R = add_rationals(R,S)
        elif ch == '-':
            if mode > 0: break            # wait for higher mode
            idx += 1
            S = allocate_ops(expr,1)
            R = subtract_rationals(R,S)
        elif ch == '*':
            if mode > 1: break
            idx += 1
            S = allocate_ops(expr,1)
            R = multiply_rationals(R,S)
        elif ch == '/':
            if mode > 1: break
            idx += 1
            S = allocate_ops(expr,1)
            R = divide_rationals(R,S)
        elif ch == '^':
            exp,idx = tl.extract_exp(expr,idx)
            exp = ar.main(exp)[0]
            R = rational_power(R, int(exp))
        elif ch == '(':
            start = idx
            paren_expr,end = tl.extract_paren(expr,start)
            if  tl.isarithmetic(paren_expr):
                r = ar.main(paren_expr)[0]
                num = scalar2mono(r)
                den = scalar2mono('1')
                R = [[num],[den]]
                idx=end
            else:
                idx+=1
                R = allocate_ops(expr,0)
                idx+=1
        elif ch == ')': break
    return R
```

### 8.7 排序

函数 `sort_list(P)` 按次数对多项式列表 `P` 的项进行排序，回想一下，次数是其单项式的最大次数。对于每个单项式列表，该函数将指数相加，然后将总和附加到列表的开头。然后，多项式列表根据此字段进行排序。例如，如果多项式列表是

```
[['2', 1, 0 ,3], ['5', 3, 1, 6],  ['7', 0, 3, 2]],
```

那么该函数首先生成列表

```
[[4,'2', 1 ,0 ,3], [10,'5', 3, 1, 6],  [5,'7', 0, 3, 2]].
```

每个子列表的第一项是指数的总和。接下来，函数根据这些总和进行排序，产生

```
[[10,'5', 3 ,1, 6], [5,'7', 0, 3, 2], [4,'2', 1 ,0 ,3]].
```

最后，函数移除第一个条目中的总和：

```
[['5', 3 ,1, 6], ['7', 0, 3, 2], ['2', 1 ,0 ,3]].
```

排序由 Python 包 `operator` 中的函数 `itemgetter` 完成，它允许按任何字段排序，在我们的例子中是第一个字段。

```python
def sort_list(P):                    # polynomial list
    l = len(P)                    # number of mono lists in pol
    m = len(P[0])                 # length of a mono list
    if l == 1:
        return P
    Q = tl.copylist(P)                    # don't change P
    for i in range(l):                     # sum the powers of each mono list
        sum = 0
        for j in range(1,m):               # sum the powers of ith mono
            sum = sum + Q[i][j]
        Q[i] = [sum] + Q[i]                # attach sum to start of ith mono
    # sort pol_list on the first field (sum of powers):
    sorted_list = sorted(Q, key=itemgetter(0), reverse = True)
    for i in range(l):                     # remove sum of powers from each mono
        # extract 1st part of the mono sorted_list[i]:
        sorted_list[i] = sorted_list[i][1:]
    return sorted_list
```

### 8.8 系数约简

函数 `reduce_coeffs(R)` 接受一个具有整数系数的有理列表 `R`，并约去分子和分母系数中的公因子。

```python
def reduce_coeffs(R):
    num = R[0]; den = R[1]
    numden = num + den                  # combine lists
    coeffs = []
    for i in range(len(numden)):
        n = numden[i][0]                # get the coefficient in ith list
        re = int(ar.real(n))
        im = int(ar.imag(n))
        coeffs.append(re)               # append real and imaginary parts
        coeffs.append(im)               # to coeff_list
    gcd = nm.multi_extended_gcd(coeffs)[0]   # largest common factor
    for i in range(len(num)):           # divide numerator coeffs by gcd
        n = num[i][0]
        num[i][0] = ar.main('('+ n +')/('+ str(gcd) +')')[0]
    for i in range(len(den)):           # divide denominator coeffs by gcd
        n = den[i][0]
        den[i][0] = ar.main('('+ n +')/('+ str(gcd) +')')[0]
    return [num,den]
```

----------------------------- 示例运行 -----------------------------

输入：
`R = [ [['2+10i',3,4,5],['4',3,7,8]], [['6',3,4,9],['8',3,8,11]] ]`
`print(R)`

输出：
`[ [['1+5i',3,4,5], ['2',3,7,8]], [['3',3,4,9], ['4',3,8,11]] ]`

在示例运行中，对于 `varlist = ['x', 'y', 'z']`，有理函数

$$\frac{(2 + 10i)x^3y^4z^5 + 4x^3y^7z^8}{6x^3y^4z^9 + 8x^3y^8z^{11}}$$

被约简为

$$\frac{(1 + 5i)x^3y^4z^5 + 2x^3y^7z^8}{3x^3y^4z^9 + 4x^3y^8z^{11}}$$

### 8.9 变量约简

函数 `reduce_vars(R)` 接受一个有理列表，并约去分子和分母列表中的公共变量。它为每个 `k` 调用函数 `get_smallest_exp(R,k)`，该函数返回列表 `R` 中所有单项式在位置 `k` 的最小指数，然后从位置 `k` 的单项式指数中减去该指数。以下是代码：

```python
def get_smallest_exp(R,k):
    # returns minimum of all exponents in R in kth monomial position
    num = R[0]; den = R[1]
    min_exp = 100000                # arbitrary but start high
    for M in num:
        if min_exp > M[k]: min_exp = M[k]
    for M in den:
        if min_exp > M[k]: min_exp = M[k]
    return min_exp

def reduce_vars(R):
    num = R[0]; den = R[1]
    L = len(num[0])                 # monomial length
    for k in range(1,L):    # k = position of kth variable's exponent
        min_exp = get_smallest_exp(R,k)
        for M in num:               # run through monomials in numerator
            M[k] = M[k] - min_exp   # reduce kth exponent in num
        for N in den:               # run through monomials in denominator
            N[k] = N[k] - min_exp   # reduce kth exponent in den
    return [num,den]
```

----------------------------- 示例运行 -----------------------------
输入：
`R = [ [['2',2,5],['5',7,8]], [['7',3,4],['9',2,11]] ]`
`print(reduce_vars(R))`
输出：
`[ [['2', 0, 1], ['5', 5, 4]], [['7', 1, 0], ['9', 0, 7]] ]`

在示例运行中，对于 varlist = ['x', 'y']，有理函数

$$\frac{2x^2y^5 + 5x^7y^8}{7x^3y^4 + 9x^2y^{11}}$$

被化简为

$$\frac{2y + 5x^5y^4}{7x + 9y^7}$$

### 8.10 清除分数

函数 `get_pol_lcm(P)` 返回多项式 `P` 中所有系数分母的最小公倍数。为此，它使用 `mono_denoms(M)` 来获取 `M[0]` 的实部和虚部的分母。

```
def get_pol_lcm(P):  # get lcm of all denominators of monomials in P
    pol_denoms = []
    for M in P:
        mono_denoms = get_mono_denoms(M)    # denominators M's coeff
        pol_denoms = pol_denoms + mono_denoms
    return nm.listlcm(pol_denoms)

def get_mono_denoms(M):
    mono_denoms = [1]                       # default: ensures nonempty list
    coeff = M[0]
    re = ar.real(coeff)                     # get real and imaginary parts of coeff
    im = ar.imag(coeff)
    if '/' in re:                           # get real part denominator
        mono_denoms += [int(re.split('/')[1])]
    if '/' in im:                           # imaginary part denominator
        mono_denoms += [int(im.split('/')[1])]
    return mono_denoms
```

函数 `clear_pol(P)` 接收一个多项式列表，并将系数乘以它们分母的最小公倍数。

```
def clear_pol(P):
    Q = []
    lcm = str(get_pol_lcm(P))  # lcm of all coeff denominators in P
    for M in P:                # multiply each coefficient M[0] by lcm
        prod = ar.main( lcm +'('+ M[0] +')' )[0]
        N = [prod] + M[1:]     # concatenate product and exponents of M
        Q.append(N)
    return lcm, Q
```

示例运行

```
Input:
P = [['3/2',3,4,5], ['5/12i',3,7,8], ['7/3+(5/6)i',3,4,9]]
lcm, Q = clear_pol(P)
print(lcm)
print(Q)
------------------------------------------------------------------------
Output:
12
[['18', 3, 4, 5], ['-5i', 3, 7, 8], ['28+10i', 3, 4, 9]]
------------------------------------------------------------------------
```

在示例运行中，分母 2, 12, 3, 6 的最小公倍数是 12。输出列表是 `M` 的列表，但 `M` 的系数乘以了最小公倍数。这清除了分数，但当然也改变了 `M`。返回最小公倍数是为了记录此操作，以便能够恢复 `M`。

### 8.11 将列表转换为有理函数

本模块的最终任务是将 `allocate_ops` 返回的有理列表转换为格式化的有理函数。这需要几个步骤。第一步由函数 `list2monomial(M)` 执行，它将单项式列表 `M` 转换为它所表示的单项式。例如，如果变量列表是 ['x','y','z']，那么 ['2i',3,4,5] 会被转换为单项式 '2ix^3y^4z^5'。

```
def list2monomial(Mlist):
    # takes monomial list Mlist and returns the monomial
    coeff = Mlist[0]
    if coeff == '0' or coeff == '-0':
        return '0'
    mono = ''                          # initialize mono string
    for k in range(1,len(Mlist)):
        var = varlist[k-1]             # run through the variables
        exp = Mlist[k]                 # exponent of variable
        if exp == 0: continue          # omit variable with zero exponent
        mono = mono + var              # attach variable
        if exp != 1:                   # and exponent if != 1
            mono = mono + '^' + str(exp)
    if coeff == '1' and mono != '':
        coeff = ''                     # coeff '1' superfluous for nontrivial mono
    if coeff == '-1' and mono != '':
        coeff = '-'
    if coeff != '' or exp != 0:        # if monomial is not a constant
        coeff = tl.add_parens(coeff)   # add suitable parens
    return tl.fix_signs(coeff + mono)  # attach coeff to mono
```

函数 `list2polynomial(P)` 将多项式列表 `P`（即单项式列表的列表）转换为所需的多项式。例如，如果变量列表是 ['x', 'y']，那么多项式列表 `P = [[-2',3,4],['5',6,7]]` 会被转换为多项式 '5x^6y^7-2x^3y^4'。

```
def list2polynomial(P):
    Q = sort_list(P)
    pol = ''
    for M in Q:
        mono = list2monomial(M)          # get the monomial
        if mono == '0': continue         # skip any zero coeff
        pol = pol + '+' + mono           # concatenate to pol
    if pol == '': pol= '0'
    pol = tl.fix_signs(pol)
    return pol
```

函数 `list2rational(R)` 将有理列表 `R` 的分子和分母转换为格式化的多项式，然后返回它们的比值。

```
def list2rational(R):
    R = reduce_vars(R)                  # simplify
    num = list2polynomial(R[0])          # convert numerator list to pol
    den = list2polynomial(R[1])          # convert denominator list to pol
    if num == '0': return '0'
    if den == '1' or den == '': return num
    if den == '-1':
        num = tl.add_parens(num)
        return '-' + num
    num = tl.add_parens(num)
    den = tl.add_parens(den)
    return num + '/' + den               # return ratio of pols
```

```
----------------------------- 示例运行 -----------------------------
Input:
R = [[['2',3,4,5],['-1',6,7,8]], [['5+i',9,10,11],['7',12,14,16]]]
varlist = 'xyz'
print(list2rational(R))
-----------------------------------------------------------------------
Output:
(-x^3y^3z^3+2)/(7x^9y^10z^11+(5+i)x^6y^6z^6)
-----------------------------------------------------------------------
```

### 8.12 具有整数系数的有理函数

函数 `list2int_rat(R)` 接收一个有理列表 `R`，并返回一个具有整数系数的等价有理函数。它通过将分子 `R[0]` 中单项式的系数乘以系数分母的最小公倍数，对分母 `R[1]` 执行相同操作，然后附加补偿乘数来实现这一点。

```
def list2int_rational(R):
    # converts rational list into integer rational function
    numR = R[0];  denR = R[1]
    if numR == denR: return '1',''
    lcmP,P = clear_pol(numR)
    lcmQ,Q = clear_pol(denR)
    factor = ar.main(lcmQ +'/'+ lcmP) [0]
    irat_list = [P,Q]
    irat_list = reduce_coeffs(irat_list)
    irat = list2rational(irat_list)
    if factor == '1': factor = ''
    factor = tl.add_parens(factor)
    irat = tl.add_parens(irat)
    return factor + irat,irat_list
```

```
----------------------------- 示例运行 -----------------------------
Input:
R = [ [['1/2',2,3], ['1/3',4,5]], [['1/4+i/5',6,7], ['1/6',8,9]] ]
varlist = ['x', 'y']
print(list2int_rational(R)[0])
-----------------------------------------------------------------------
Output:
10(3+2x^2y^2)/((15+12i)x^4y^4+10x^6y^6)
-----------------------------------------------------------------------
```

### 8.13 计算表达式

函数 `evaluate(expr,substitutions,p)` 接收一个有理表达式、一个用于部分或全部变量的替换字符串以及一个小数位数 `p`，并返回表达式对应的十进制值。

```
def evaluate(expr,substitutions,p):
    if substitutions == '':
        return expr
    substitutions = substitutions.split(',')
    for i in range(len(substitutions)):
        substitutions[i] = substitutions[i].replace(' ','')
        var,val = substitutions[i].split('=')
        if var == '' or var not in expr: continue
        expr = expr.replace(var,'(' + val + ')')
        expr = tl.fix_signs(expr)

    # decimal approximation if expr is an arithmetic expression:
    if tl.isarithmetic(expr) and p != '':
        return ar.decimal_approx(expr,p)[0]
    return main(expr)[0]
```

```
----------------------------- 示例运行 -----------------------------
Input:
e = '2 + xy^3 + yz + 3z^2 + x/(2z+y)'
print(evaluate(e,'x=3,y=4,z=5',5))                    # decimal value
print(evaluate(e,'x=3,y=4=z=5',''))                    # fractional value
print(evaluate(e,'x=3,y=4',''))                        # polynomial in z
print(evaluate(e,'x=3',''))                            # polynomial in y,z
-----------------------------------------------------------------------
Output:
289.21428
4049/14
(6z^3+20z^2+404z+779)/(2z+4)
(3y^4+6y^3z+5yz^2+6z^3+y^2z+2y+4z+3)/(y+2z)
-----------------------------------------------------------------------
```

### 8.14 应用：有理函数的偏微分

本节中的主要函数用于求解多变量有理函数的任意阶偏导数。它通过找到构成函数的单项式的导数，然后根据有理函数的微分规则将这些导数组装起来来实现这一点。

#### 单项式微分

以下函数求解一个单项式关于指定变量的导数。该函数接收表示单项式的列表和变量指数在列表中的位置，将常数项乘以列表中的指数，并将该指数减一。例如，如果单项式列表是 ['1.2',3,4,5]（对于变量列表 ['x', 'y', 'z'] 表示单项式 1.2 x^3 y^4 z^5），且列表中的位置是 2（指数 = 4），则函数返回单项式列表 ['4.8',3,3,5]，其中系数 1.2 乘以了指数 4，指数减为 3。

def der_mono(Mlist,var_position):
    L = len(Mlist)
    # 如果变量缺失或单项式为常数，则返回零
    if Mlist[var_position] == 0 or is_constant(Mlist):
        return ['0'] + [0 for i in range(L-1)]
    coeff = Mlist[0]                      # 单项式的系数
    exp = Mlist[var_position]             # 变量的指数
    DMlist = tl.copylist(Mlist)           # 用于导数的列表
    der_coeff = str(exp) + '('+ coeff +')'   # 导数的系数
    DMlist[0] = ar.main(der_coeff)[0]
    DMlist[var_position] -= 1             # 指数减1
    return DMlist

def is_constant(Mlist):   # 如果 M = [c,0,0,...] 则返回 True
    if Mlist[0] == '0':
        return True
    for i in range(1,len(Mlist)):
        if Mlist[i] != '0':
            return False
    return True

```
----------------------------- 示例运行 -----------------------------
输入:
Mlist = ['7.5i',3,2,1]                    # 7.5ix^3y^2z
var_position = 1                          # x 在 Mlist 中的位置
print(der_mono(Mlist,var_position))
var_position = 3                          # z 在列表中的位置
print(der_mono(Mlist,var_position))
-----------------------------------------------------------------------
输出:
['(45/2)i', 2, 2, 1]                     # (45/2)ix^2y^2z
['(15/2)i', 3, 2, 0]                     # (15/2)ix^3y^2
-----------------------------------------------------------------------
```

#### 多项式的微分

函数 der_pol 接受一个多项式和一个变量，并返回该多项式关于该变量的导数。它通过将 der_mono 应用于构成该多项式的每个单项式列表，然后将这些单项式列表组装成一个多项式列表来实现。该函数随后调用 list2polynomial 来构造多项式。

```
def der_pol(P,var):
    varlist = tl.get_vars(P)[0]           # P 中的变量
    if var not in P: return '0'
    var_position = varlist.index(var) + 1
    Plist = main(P)[1][0]                 # P 的列表；丢弃分母 1
    DPlist = []                           # 导数的列表
    for Mlist in Plist:                   # 遍历多项式的单项式
        DMlist = der_mono(Mlist,var_position) # 单项式导数列表
        DPlist = [DMlist] + DPlist            # 附加单项式列表
    derivative = list2polynomial(DPlist)
    return derivative
```

```
----------------------------- 示例运行 -----------------------------
输入:
P = 2x^3y^4z^5 + 3x^6y^7z^8
print(der_pol(P, 'y'))            # 对 y 求导
-----------------------------------------------------------------------
输出:
8x^3y^3z^5+21x^6y^6z^8
-----------------------------------------------------------------------
```

#### 有理函数的导数

函数 der_quotient(num,den,var) 接受一个以分子和分母形式输入的有理表达式和一个变量，并使用上一节中的函数以及商法则来计算关于变量 var 的导数。以下是使用函数 tl.print_fraction 表示的法则：

```
-----------------------------------------------------------------------
输入:
tl.print_fraction('den * der_num - num * der_den', 'den^2','')
-----------------------------------------------------------------------
输出:
        den * der_num - num * der_den
        -----------------------------
                  den^2
-----------------------------------------------------------------------
```

```
def der_quotient(R,var):
    if var not in R:
        return '0'
    if '/' not in R:
        return der_pol(R,var)        # 无分母
    num,den = R.split('/')
    der_num = der_pol(num,var)
    der_den = der_pol(den,var)
    der_quo_num = '('+ den +')('+ der_num +')-' + \
                  '('+ num +')('+ der_den +')'
    der_quo_num = main(der_quo_num)[0]    # 整理
    der_quo_den = '(' + den + ')^2'
    der_quo_den = main(der_quo_den)[0]
    der_quo = '(' + der_quo_num + ')/(' + der_quo_den + ')'
    der_quo = main(der_quo)[0]            # 整理
    return der_quo
```

```
----------------------------- 示例运行 -----------------------------
输入:
R = '(7xy+3)/(5xy + 11z)'
print('对 x 的偏导数',der_quotient(R,'x'))
print('对 y 的偏导数',der_quotient(R,'y'))
print('对 z 的偏导数',der_quotient(R,'z'))
-----------------------------------------------------------------------
输出:
对 x 的偏导数: (77yz-15y)/(25x^2y^2+110xyz+121z^2)
对 y 的偏导数: (77xz-15x)/(25x^2y^2+110xyz+121z^2)
对 z 的偏导数: (-77xy-33)/(25x^2y^2+110xyz+121z^2)
-----------------------------------------------------------------------
```

#### 高阶导数

函数 partial_deriv(num,den,wrt,substitutions) 求多变量有理函数的任意阶偏导数。它接受一个分子和分母、一个表示要求导的变量的字符串 wrt，以及一个可选的变量数值替换列表，并返回符号形式的高阶导数以及由替换得到的导数值。

```
def partial_derivative(R, wrt, substitutions):
    wrt = list(wrt)
    D = R
    for var in wrt:                # 获取连续导数
        D = der_quotient(D,var)
    value = ''
    if substitutions != '':
        value = evaluate(D,substitutions,'')
    return D, value
```

```
示例运行
输入:
R = '(2xy+3z)/(xy-1)'
wrt = 'yx'
subs = 'x = 1,y = 2'
D,val = partial_derivative(R, wrt, subs)
print('关于 '+ wrt +' 的导数:\n', D)
print('在 '+ subs +' 处的值:', val)
-----------------------------------------------------------------------
输出:
关于 yx 的导数:
(3x^2y^2z+2x^2y^2-3z-2)/(x^4y^4-4x^3y^3+6x^2y^2-4xy+1)
在 x = 1,y = 2 处的值: 9z+6
-----------------------------------------------------------------------
```

#### 切平面

函数 partial_derivative 可用于求曲面 $z = f(x, y)$ 在点 $(a, b, f(a, b))$ 处的切平面方程

$$z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b)$$

函数 tangent_plane(num,den,a,b) 返回有理函数 num/den 的此方程。

```
def tangent_plane(R,a,b):
    a = str(a); b = str(b)
    subs = 'x =' + str(a) + ',y =' + str(b)
    c = evaluate(R,subs,'')
    pdx = partial_derivative(R, 'x',subs)[1]    # 在 (a,b) 处的值
    pdy = partial_derivative(R, 'y',subs)[1]
    pdx = tl.add_parens(pdx)
    pdy = tl.add_parens(pdy)
    plane = c + '+' + pdx + '(x-' + a + ')+' + pdy + '(y-' + b + ')'
    plane = tl.fix_signs(plane)
    return 'z = ' + plane
```

示例运行

输入:
R = '(2x^2y+3)/(3xy^3-1)'
print(tangent_plane(R,1,2))

输出:
z = 7/23+(16/529)(x-1)+(-206/529)(y-2)

#### 二元泰勒级数

函数 $f(x, y)$ 关于点 $(a, b)$ 的泰勒级数 $T(x, y)$ 定义为

$$T(x, y) = \sum_{j,k} \frac{1}{j!k!} \frac{\partial^{j+k}f}{\partial x^j \partial y^k}(a, b)(x - a)^j(y - b)^k.$$

其中求和遍历所有非负整数对 $j, k$。它是第 6.10 节中推导的一维泰勒级数的类比。为简化符号，设

$$c_{j,k} = \frac{\partial^{j+k}f}{\partial x^j \partial y^k}(a, b), \quad s = (x - a), \quad \text{且} \quad t = (y - b),$$

其中，按惯例，$c_{0,0} = f(a, b)$。泰勒级数的前几项可写为

$c_{0,0} +$
$c_{1,0}s + c_{0,1}t +$
$\frac{1}{2!}(c_{2,0}s^2 + 2c_{1,1}st + c_{0,2}t^2) +$
$\frac{1}{3!}(c_{3,0}s^3 + 3c_{2,1}s^2t + 3c_{1,2}st^2 + c_{0,3}t^3) +$
$\frac{1}{4!}(c_{4,0}s^4 + 4c_{3,1}s^3t + 6c_{2,2}s^2t^2 + 4c_{1,3}st^3 + c_{0,4}t^4)$

这里我们分离出了零阶项、一阶项、二阶项、三阶项和四阶项。我们分别用 $S_0$、$S_1$、$S_2$、$S_3$ 和 $S_4$ 表示它们。一般的 $n$ 阶项可写为

$S_n = \frac{1}{n!} \left[ \binom{n}{0} c_{n,0} s^n + \binom{n}{1} c_{n,1} s^{n-1}t + \binom{n}{2} c_{n,2} s^{n-2}t^2 + \cdots + \binom{n}{n-1} c_{1,n-1} st^{n-1} + \binom{n}{n} c_{0,n} t^n \right]$
$= \sum_{k=0}^{n} \frac{1}{(n-k)!k!} c_{n-k,k} s^{n-k}t^k$

第一种形式显示了展开式与二项式定理的相似性。第二种形式将 $1/n!$ 吸收到各项中，这也是我们在下面 Python 实现中使用的版本。我们将 $S_n$ 称为固定阶项。我们定义 $n$ 阶泰勒多项式为

$T_n = S_0 + S_1 + \cdots + S_n$。

注意 $T_n$ 的次数不超过 $n$。
上述分析表明，泰勒级数 $T$ 是泰勒多项式序列 $\{T_n\}$ 的极限。这里的关键点是，对于合适的 $f$（包括有理函数），$f = T$。因此，$T_n$ 可用作 $f$ 及其积分的近似，尽管细节并非平凡。这里我们仅构造一个函数来计算有理函数的 $n$ 阶泰勒多项式。以下函数计算任意 $n$ 的和 $S_n$。

```
def fixed_order_term(R,a,b,n):
    S = ''                          # 初始化固定阶项
    for k in range(n+1):            # 0 <= k <= n
        j = n-k
        coeff = term_coeff(R,a,b,j,k)   # 计算 (1/j!k!)c_j,k
        if coeff == '0' or coeff == '':
            continue
        if coeff == '1' and  n != 0:
            coeff = ''              # 不附加平凡系数
        if coeff == '-1':
            coeff = '-'             # 同上
        exp_s = str(j)
        exp_t = str(k)
```

coeff = tl.add_parens(coeff)
term  = coeff + 's^'+ exp_s + 't^'+ exp_t
S = S + ' ' + term # 附加项
if S == '': # 当偏导数为零时发生（可能对于较大的 n）
    return ''
# 格式化 S
S = S.replace('s^0','')
S = S.replace('t^0','')
if exp_s == '1': S = S.replace('s^1','s') # 跳过 s^10 等情况
if exp_t == '1': S = S.replace('t^1','t')
S = S.replace('s','(' + main('x-('+ a +')')[0] + ')')
S = S.replace('t','(' + main('y-('+ b +')')[0] + ')')
S = S.replace('(x-0)','x')
S = S.replace('(y-0)','y')
S= tl.fix_signs(S)
return S

def term_coeff(R,a,b,j,k):
    wrt = j*'x'+ k*'y'
    pval = partial_derivative(R,wrt,'x ='+ a + ',y = '+ b)[1]
    f = str(ma.factorial(j)*ma.factorial(k))
    coeff = ar.main('(1/('+ f +'))*(' + pval + ')')[0]
    return coeff

以下是将所有部分整合在一起的函数。示例运行展示了在点 (.5,.3) 处展开一个 10 次单项式。我们取 $N = 10$ 以获得完整的（有限）泰勒级数。任何 $N > 10$ 都会得到相同的结果。该函数还通过 `main` 函数运行来检查级数。

def taylor_series(P,a,b,N):
    TS = '' # 固定阶数项的列表
    TS = fixed_order_term(R,a,b,0)
    for n in range(1,N+1):
        fot = fixed_order_term(R,a,b,n)
        if fot == '': continue
        TS = TS + '+' + fot
    TS = tl.fix_signs(TS)
    return TS

----------------------------- 示例运行 -----------------------------
输入：
TS = taylor_series('x^4y^6',.5,.3,10)
print(TS,'\n')
# 检查：
print(main(TS)[0])
-----------------------------------------------------------------------
输出：
(729/16000000)+(729/2000000)(x+(-1/2))+(729/800000)(y+(-3/10))
+(2187/2000000) (x+(-1/2)) ^2+(729/100000) (x+(-1/2)) (y+(-3/10))
+(243/32000) (y+(-3/10)) ^2
+(729/500000) (x+(-1/2)) ^3+(2187/100000) (x+(-1/2)) ^2(y+(-3/10))
+(243/4000) (x+(-1/2)) (y+(-3/10)) ^2
+(27/800) (y+(-3/10)) ^3+(729/1000000) (x+(-1/2)) ^4
+(729/25000) (x+(-1/2)) ^3(y+(-3/10))
+(729/4000) (x+(-1/2)) ^2(y+(-3/10)) ^2+(27/100) (x+(-1/2)) (y+(-3/10)) ^3
+(27/320) (y+(-3/10)) ^4+(729/50000) (x+(-1/2)) ^4(y+(-3/10))
+(243/1000) (x+(-1/2)) ^3(y+(-3/10)) ^2+(81/100) (x+(-1/2)) ^2(y+(-3/10)) ^3
+(27/40) (x+(-1/2)) (y+(-3/10)) ^4+(9/80) (y+(-3/10)) ^5
+(243/2000) (x+(-1/2)) ^4(y+(-3/10)) ^2+(27/25) (x+(-1/2)) ^3(y+(-3/10)) ^3
+(81/40) (x+(-1/2)) ^2(y+(-3/10)) ^4+(9/10) (x+(-1/2)) (y+(-3/10)) ^5
+(1/16) (y+(-3/10)) ^6+(27/50) (x+(-1/2)) ^4(y+(-3/10)) ^3
+(27/10) (x+(-1/2)) ^3(y+(-3/10)) ^4+(27/10) (x+(-1/2)) ^2(y+(-3/10)) ^5
+(1/2) (x+(-1/2)) (y+(-3/10)) ^6+(27/20) (x+(-1/2)) ^4(y+(-3/10)) ^4
+(18/5) (x+(-1/2)) ^3(y+(-3/10)) ^5+(3/2) (x+(-1/2)) ^2(y+(-3/10)) ^6
+(9/5) (x+(-1/2)) ^4(y+(-3/10)) ^5+2(x+(-1/2)) ^3(y+(-3/10)) ^6
+(x+(-1/2)) ^4(y+(-3/10)) ^6

x^4y^6
# 检查通过
------------------------------------------------------------------------------------------------------------------

## 线性方程组

在本章中，我们构建了 `LinSolve.py` 模块，该模块提供了具有高斯有理系数的线性方程组的完整解。该模块将输入为逗号分隔字符串的方程组转换为增广矩阵，将其传递给一个寻找系数矩阵行阶梯形的函数，然后将简化行阶梯形转换为方程组的解。方程组的变量可以是带或不带下标的字母。按照惯例，字母 `i` 保留给复数，不允许用作变量名。方程中的项可以以任何顺序出现；它们在增广矩阵和最终解中的顺序由列表 `variables` 中的顺序决定。所有矩阵的条目都是高斯有理数。该模块的头部如下：

----------------------------- LinSolve.py -----------------------------
import Arithmetic as ar
import Tools as tl
import MultiAlg as mu
global prod                    # 供将来使用
global switches                # 供将来使用
global ops
global display
-------------------------------------------------------------------------

### 9.1 矩阵

一个 $m \times n$ 维（复）矩阵是一个由 $mn$ 个复数构成的矩形阵列，记作

$$A = [a_{ij}]_{m \times n} = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1j} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2j} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots & \ddots & \vdots \\ a_{i1} & a_{i2} & \cdots & a_{ij} & \cdots & a_{in} \\ \vdots & \vdots & \ddots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mj} & \cdots & a_{mn} \end{bmatrix} \tag{9.1}$$

位于第 $i$ 行第 $j$ 列的数 $a_{ij}$ 称为 $A$ 的 $(i, j)$ *元*。例如，$2 \times 4$ 矩阵 $\begin{bmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \end{bmatrix}$ 的 $(2, 3)$ 元是数 7。一个 $n \times n$ 矩阵被称为具有*大小* $n$。如果两个矩阵 $A$ 和 $B$ 具有相同的维度且对应元素相等：对所有索引 $i$ 和 $j$ 有 $a_{ij} = b_{ij}$，则称它们*相等*。

(9.1) 中的符号是标准的：索引从 1 开始。然而，在后续的程序中，矩阵存储为双层列表，因此索引从零开始。因此，在编写涉及矩阵的程序时必须小心，记住这种双重表示法。例如，对于 $m = 3$ 和 $n = 2$ 的情况，上述矩阵存储为一个列表，其条目为

A = [ [A[0][0], A[0][1]], [A[1][0], A[1][1]], [A[2][0], A[2][1]] ].

这里，列表 [A[0][0], A[0][1]] 是第一行，[A[1][0], A[1][1]] 是第二行，[A[2][0], A[2][1]] 是第三行。与 (9.1) 的关系由转换公式给出，

$$a_{ij} = A[i - 1][j - 1], \quad \text{其中 } i, j \ge 1.$$

本书中所有矩阵的条目都是高斯有理数或这些数的算术表达式，均以字符串形式书写。`Arithmetic` 模块可以轻松处理这些，产生精确的分数值。可以使用 `ar.decimal_approx` 产生任意所需精度的十进制近似值。

### 9.2 线性方程组

一个 $m \times n$ 线性方程组是 $m$ 个包含 $n$ 个未知数的方程的集合，形式如下

$$\begin{aligned} a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n &= b_1 \\ a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n &= b_2 \\ &\vdots \\ a_{m1}x_1 + a_{m2}x_2 + \cdots + a_{mn}x_n &= b_m. \end{aligned}$$

符号 $x_j$ 是变量，符号 $a_{ij}$、$b_i$ 代表常数。通常这些是复数，但为了我们的目的，它们被限制为高斯有理数。方程组 (9.2) 的一个*解*是满足方程的变量 $x_1, x_2, \ldots, x_n$ 的一组值。正如我们将看到的，一个方程组可能没有解、有唯一解或有无穷多个解。

上述方程组中的所有基本信息都可以由其*增广矩阵*<sup>1</sup> 表示：

$$\left[\begin{array}{cccc|c} a_{11} & a_{12} & \cdots & a_{1n} & b_1 \\ a_{21} & a_{22} & \cdots & a_{2n} & b_2 \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} & b_n \end{array}\right]$$

因此，要操作方程组的方程，可以使用增广矩阵并操作其行。

### 9.3 高斯-若尔当消元法

高斯-若尔当算法提供了一种求解线性方程组的方法，或者确定该方程组无解。其思想是将方程组变换为一个与原方程组具有完全相同解但易于求解的方程组。向更简单方程组的变换是通过一系列以下形式的*方程操作*完成的：

- (1) 交换两个方程。
- (2) 将一个方程乘以一个非零数。
- (3) 将一个方程的倍数加到另一个方程上。

<sup>1</sup> 矩阵中竖线的唯一目的是强调该矩阵源自一个方程组。如果不会引起混淆，通常会省略该竖线。

这里重要的是，这些操作不会改变解：原方程组的任何解也是执行这些操作后得到的方程组的解，反之亦然。

方程操作可以表示为对增广矩阵的*行操作*。上述操作则采取以下形式：

- (1) 交换两行。
- (2) 将一行乘以一个非零数。
- (3) 将一行的倍数加到另一行。

在示例中，将使用以下简写符号来表示这些操作：

类型 1  ra <-> rb  交换行 *a* 和 *b*。
类型 2  (t)ra  将行 *a* 乘以非零数 *t*。
类型 3  (t)ra+rb  将行 *a* 的 *t* 倍加到另一行 *b*。

在最后一个操作中，被修改的是行 *b*；行 *a* 保持不变。
以下是一个示例，展示了如何使用这些操作来获得方程组的解：

#### 示例 9.1

$$\begin{aligned} 4x_1 + 5x_2 + 6x_3 &= 12, \\ x_1 + 2x_2 + 3x_3 &= 9, \\ 7x_1 + 8x_2 + 9x_3 &= 15 \end{aligned}$$ (9.3)

我们对方程组的增广矩阵应用以下操作：

$$\begin{bmatrix} 4 & 5 & 6 & 12 \\ 1 & 2 & 3 & 9 \\ 7 & 8 & 9 & 15 \end{bmatrix} \xrightarrow{\text{r1} \leftrightarrow \text{r2}} \begin{bmatrix} 1 & 2 & 3 & 9 \\ 4 & 5 & 6 & 12 \\ 7 & 8 & 9 & 15 \end{bmatrix}$$

$$\xrightarrow{\substack{(-4)\text{r1}+\text{r2} \\ (-7)\text{r1}+\text{r3}}} \begin{bmatrix} 1 & 2 & 3 & 9 \\ 0 & -3 & -6 & -24 \\ 0 & -6 & -12 & -48 \end{bmatrix} \xrightarrow{(-1/3)\text{r2}}$$

$$\begin{bmatrix} 1 & 2 & 3 & 9 \\ 0 & 1 & 2 & 8 \\ 0 & -6 & -12 & -48 \end{bmatrix} \xrightarrow{\substack{(-2)\text{r2}+\text{r1} \\ (6)\text{r2}+\text{r3}}} \begin{bmatrix} 1 & 0 & -1 & -7 \\ 0 & 1 & 2 & 8 \\ 0 & 0 & 0 & 0 \end{bmatrix}.$$

最后一个矩阵是方程组

$$\begin{aligned} x_1 \quad \quad - x_3 &= -7, \\ x_2 + 2x_3 &= 8 \end{aligned}$$ (9.4)

的增广矩阵，其解为

$$x_1 = -7 + x_3, \quad x_2 = 8 - 2x_3, \quad x_3 \text{ 任意}.$$ (9.5)

因此，系统 (9.4) 有无穷多个解，每个参数 $x_3$ 的值对应一个解。此外，如前所述，行变换不会改变解，因此原系统的每个解都具有 (9.5) 的形式。反之，这种形式的每个解都是原系统的解。这是因为我们可以逆转导致 (9.4) 的操作：

$$\begin{bmatrix} 1 & 0 & -1 & -7 \\ 0 & 1 & 2 & 8 \\ 0 & 0 & 0 & 0 \end{bmatrix} \xrightarrow{\substack{(2)r_2+r_1 \\ (-6)r_2+r_3}} \begin{bmatrix} 1 & 2 & 3 & 9 \\ 0 & 1 & 2 & 8 \\ 0 & -6 & -12 & -48 \end{bmatrix}$$

$$\xrightarrow{(-3)r_2} \begin{bmatrix} 1 & 2 & 3 & 9 \\ 0 & -3 & -6 & -24 \\ 0 & -6 & -12 & -48 \end{bmatrix} \xrightarrow{\substack{(4)r_1+r_2 \\ (7)r_1+r_3}}$$

$$\begin{bmatrix} 1 & 2 & 3 & 9 \\ 4 & 5 & 6 & 12 \\ 7 & 8 & 9 & 15 \end{bmatrix} \xrightarrow{r_1 \leftrightarrow r_2} \begin{bmatrix} 4 & 5 & 6 & 12 \\ 1 & 2 & 3 & 9 \\ 7 & 8 & 9 & 15 \end{bmatrix}$$

由此可知，原线性系统恰好具有 (9.5) 中给出的解。$\diamond$

上述示例说明了 *高斯-约当消元法*：一系列行变换将矩阵转换为具有以下性质的矩阵：

-   所有零行（仅包含零的行）位于所有非零行（至少包含一个非零元素的行）之下。
-   非零行中的第一个非零元素（称为 *主元*）为 1。
-   一行中的主元位于其下方所有主元的左侧。
-   主元上方和下方的所有元素均为零。

具有上述性质的矩阵称为处于 *行简化阶梯形*。例如，下面第一个矩阵处于行简化阶梯形，第二个则不是。为强调起见，我们将第一个矩阵中的主元用矩形框标出。

$$\begin{bmatrix} \boxed{1} & 3 & 0 & 0 & 0 \\ 0 & 0 & \boxed{1} & 0 & 0 \\ 0 & 0 & 0 & \boxed{1} & 2 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix} \quad \begin{bmatrix} 1 & 3 & 5 & 1 \\ 0 & 0 & 7 & 2 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 3 \end{bmatrix}$$

任何矩阵都可以通过一系列行变换转换为行简化阶梯形。特别地，对于线性方程组的增广矩阵也可以这样做。由于对应于行简化阶梯形矩阵的线性方程组本质上是平凡的，我们现在有了一种方法来求解任何方程组（或确定方程组无解）。

将矩阵 $A$ 转换为行简化阶梯形的过程在以下步骤中描述。（我们假设 $A$ 的元素不全为零。）

(a) 找到至少包含一个非零元素的最左侧列。这称为 *主元列*。*主元位置* 位于该列顶部，称为 *主元行*。
(b) 在主元列中选择一个非零元素。
(c) 使用类型 1 行变换将该元素移动到主元位置。
(d) 使用类型 2 行变换在主元位置放置一个 1。
(e) 使用类型 3 行变换在主元列中除主元位置外的所有位置放置零。
(f) 在由最后一个主元行下方的行组成的矩阵中找到最左侧的非零列，并应用步骤 (b)–(e)。继续此过程，直到没有更多行需要修改。

我们将把在列的主元位置放置一个 1 并在其他位置放置零的过程称为 *清除该列*。
以下是使用高斯-约当消元法求解线性方程组的更多示例。

**示例 9.2** 考虑以下由示例 9.1 通过将第二个方程中 $x_1$ 的系数从 1 改为 2 得到的系统：
$$4x_1 + 5x_2 + 6x_3 = 12,$$
$$2x_1 + 2x_2 + 3x_3 = 9,$$
$$7x_1 + 8x_2 + 9x_3 = 15$$

以下是将增广矩阵化简为行阶梯形的行变换。同样，为强调起见，我们将用于清除列的元素用矩形框标出。

$$\begin{bmatrix} 4 & 5 & 6 & 12 \\ 2 & 2 & 3 & 9 \\ 7 & 8 & 9 & 15 \end{bmatrix} \xrightarrow{\text{r1} \leftrightarrow \text{r2}} \begin{bmatrix} 2 & 2 & 3 & 9 \\ 4 & 5 & 6 & 12 \\ 7 & 8 & 9 & 15 \end{bmatrix} \xrightarrow{(1/2)\text{r1}} \begin{bmatrix} \boxed{1} & 1 & \frac{3}{2} & \frac{9}{2} \\ 4 & 5 & 6 & 12 \\ 7 & 8 & 9 & 15 \end{bmatrix}$$
$$\xrightarrow[(-7)\text{r1}+\text{r3}]{(-4)\text{r1}+\text{r2}} \begin{bmatrix} 1 & 1 & \frac{3}{2} & \frac{9}{2} \\ 0 & \boxed{1} & 0 & -6 \\ 0 & 1 & -\frac{3}{2} & -\frac{33}{2} \end{bmatrix} \xrightarrow[(-1)\text{r2}+\text{r3}]{(-1)\text{r2}+\text{r1}} \begin{bmatrix} 1 & 0 & \frac{3}{2} & \frac{21}{2} \\ 0 & 1 & 0 & -6 \\ 0 & 0 & -\frac{3}{2} & -\frac{21}{2} \end{bmatrix}$$
$$\xrightarrow{(-2/3)\text{r3}} \begin{bmatrix} 1 & 0 & \frac{3}{2} & \frac{21}{2} \\ 0 & 1 & 0 & -6 \\ 0 & 0 & \boxed{1} & 7 \end{bmatrix} \xrightarrow{(-3/2)\text{r3}+\text{r1}} \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & -6 \\ 0 & 0 & 1 & 7 \end{bmatrix}$$

最后一个矩阵是以下系统的增广矩阵
$$x_1 \quad\quad\quad = 0,$$
$$\quad x_2 \quad\quad = -6,$$
$$\quad\quad x_3 = 7$$
因此，这就是原系统的解。$\diamond$

#### 示例 9.3 考虑系统

$$x_1 + 2x_2 + 3x_3 + 4x_4 = 5,$$
$$6x_1 + 7x_2 + 8x_3 + 9x_4 = 10,$$
$$11x_1 + 12x_2 + 13x_3 + 14x_4 = 15,$$
$$16x_1 + 17x_2 + 18x_3 + 19x_4 = 20$$

在增广矩阵中清除第 1 列，然后清除第 2 列，我们得到

$$\left[\begin{array}{rrrr|r} 1 & 2 & 3 & 4 & 5 \\ 6 & 7 & 8 & 9 & 10 \\ 11 & 12 & 13 & 14 & 15 \\ 16 & 17 & 18 & 19 & 20 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 2 & 3 & 4 & 5 \\ 0 & -5 & -10 & -15 & -20 \\ 0 & -10 & -20 & -30 & -40 \\ 0 & -15 & -30 & -45 & -60 \end{array}\right]$$
$$\longrightarrow \left[\begin{array}{rrrr|r} 1 & 0 & -1 & -2 & -3 \\ 0 & 1 & 2 & 3 & 4 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right].$$

最后一个矩阵对应于等价系统

$$x_1 \qquad - x_3 - 2x_4 = -3,$$
$$\qquad x_2 + 2x_3 + 3x_4 = 4$$

其解为

$$x_1 = x_3 + 2x_4 - 3, \quad x_2 = -2x_3 - 3x_4 + 4, \quad x_3, x_4 \text{ 任意}.$$

因此，解集由两个参数 $x_3$ 和 $x_4$ 描述。

很容易构造无解的系统，例如，

$$x_1 + x_2 = 1,$$
$$x_1 + x_2 = 2$$

这样的系统被称为 *不相容*。注意，该系统的简化增广矩阵的最后一行是 $[0, 0, 1]$，这是不相容系统的特征。

### 9.4 行变换的列表形式

上述示例中用于表示行变换的符号字符串在模块中用于简洁、清晰的显示。对于内部使用，以列表形式描述行变换更为方便。这样的列表包含以下条目：第一个是操作类型编号；其余条目以行和标量的形式给出具体信息。以下示例说明了这一思想。

(1) [1,'', 3, 4]
类型 1 操作，交换矩阵的第 3 行和第 4 行。符号版本为 'r3<-> r4'。

(2) [2,(1.2 + 3.4i),5,'']
类型 2 操作，将第 5 行乘以标量 (1.2 + 3.4i)。符号版本为 '(1.2 + 3.4i)r5'。

(3) [3,(12.3/45.6),1,3]
类型 3 操作，将第 1 行乘以 (12.3/45.6) 的结果加到第 3 行。符号版本为 '(12.3/45.6)r1+r3'。

在 (1) 中没有使用标量，因此在该位置放置一个空字符串。类似地，在 (2) 中只需要一行，因此在最后一个位置放置一个空字符串。
对于即将使用的函数，我们将操作的列表版本简称为 op。为了区分引用操作的两种方式，我们将字符串版本称为 opsymbol。
以下函数将行变换从一种表示形式转换为另一种形式，即从 opsymbol 转换为 op，反之亦然。

```python
def sym2op(opsym):          # expand string opsym into list op
    opsym = opsym.replace(' ','')
    if '<' in opsym:                          # a<->b
        a,b = opsym.split('<->')              # no scalar
        a = a.replace('r','')                  # remove the 'r' prefix
        b = b.replace('r','')
        op = [1,'',int(a),int(b)]             # type 1: switch the rows
        return op
    # extract scalar t from (t)a or (t)a+b:
    right_most_paren = opsym.rfind(')')       # index of ')'
    s = opsym[:right_most_paren+1]            # extract scalar and parens
    the_rest = opsym[right_most_paren+1:]     # stuff after right paren
    the_rest = the_rest.replace('r','')        # remove the 'r' prefix
    s =  '(' + ar.main(s)[0] + ')'            # simplify
    if '+' in the_rest:                        # '(scalar)a+b'
        a, b = the_rest.split('+')            # extract the rows
        op = [3,s,int(a),int(b)]              # type 3
    else:                                     # remaining case '(scalar)a'
        op = [2,s,int(the_rest), '']          # type 2
    return op
```

```
----------------------------- 示例运行 -----------------------------
输入：
print('符号形式:       ','列表形式:')
print('r2<->r3              ',sym2op('r2<->r3'))
print('(4.2-7/2i + 3.2i)r5 ',sym2op('(4.2-7/2i + 3.2i)r5'))
print('(4.6/5.78)r7 + r11  ',sym2op('(4.6/5.78)r7 + r11'),'
')
-----------------------------------------------------------------------
输出：
```

### 9.5 实现行操作

函数 `row_op_calc(op, A)` 接收一个矩阵 `A` 和一个操作 `op`，并将该操作应用于矩阵。

```python
def op2sym(op):
    if op[0] == 1:                          # [1,'',a,b]
        a = op[2]; b = op[3]                # adjust row numbers
        op = 'r' + str(a) + '<->' + 'r' + str(b)    # ra<->rb
    elif op[0] == 2:                         # [2,t,a,'']
        scalar = op[1]; a = op[2]
        op = scalar + 'r' + str(a)           # (t)ra
    else:                                    # [3,t,a,b]
        scalar = op[1]
        a = op[2]
        b = op[3]
        op = scalar + 'r' + str(a) + '+' + 'r' + str(b)    # (t)ra + rb
    return op
```

```python
def row_op_calc(op, A):
    nrows, ncols = len(A), len(A[0])
    optype = op[0]; scalar = op[1]
    B = tl.copylist(A)
    if optype == 1:                          # switch rowa and rowb
        for j in range(ncols):
            rowa = op[2]-1; rowb = op[3]-1   # list index convention
            temp = B[rowa][j]                # store rowa entry
            B[rowa][j] = B[rowb][j]          # copy rowb entry into rowa
            B[rowb][j] = temp                # copy old rowa entry into rowb

    elif optype == 2:                        # scalar mult
        rowa = op[2]-1
        for j in range(ncols):               # scalar times row
            a = '(' + scalar + ')(' + B[rowa][j] + ')'
            B[rowa][j] = ar.main(a)[0]

    elif optype == 3:                        # add scalar*rowa to rowb
        rowa = op[2]-1; rowb = op[3]-1
        for j in range(ncols):
            a = '(' + scalar + ')(' + B[rowa][j] + ')+' + B[rowb][j]
            a = tl.fix_signs(a)
            B[rowb][j] = ar.main(a)[0]
    return B
```

以下函数的唯一目的是演示矩阵化简为行最简形的过程。示例运行对应于示例 9.2。（为节省空间，输出以水平方式书写。）

```python
def run_ops(opsyms, A):                    # apply a list of opsyms to A
    print('        A')                     # label
    tl.format_print(A, 2, 'right'); print('\n')
    B = tl.copylist(A)
    for opsym in opsyms:
        op = sym2op(opsym)                 # convert operation to list form
        B = row_op_calc(op, B)
        print('  ', opsym)                  # label
        tl.format_print(B, 2, 'right')       # check progress
        print('\n')
    return B
```

----------------------------- 示例运行 -----------------------------

```
Input:
opsyms = 'r1<->r2,(1/2)r1,(-7)r1+r3,(-4)r1+r2,\n          (-1)r2+r3,(-1)r2+r1,(-2/3)r3,(-3/2)r3+r1'
opsyms_list = opsyms.split(',')
A = '4,5,6,12; 2,2,3,9; 7,8,9,15'
A = tl.string2table(A)
print(run_ops(opsyms_list, A))
```

----------------------------- 输出 -----------------------------

```
        A        r1<->r2        (1/2)r1        (-7)r1+r3
4  5  6  12    2  2  3   9    1  1  3/2  9/2    1  1   3/2   9/2
2  2  3   9    4  5  6  12    4  5    6   12    4  5     6    12
7  8  9  15    7  8  9  15    7  8    9   15    0  1  -3/2  -33/2

(-4)r1+r2        (-1)r2+r3        (-1)r2+r1
1  1   3/2   9/2    1  1   3/2   9/2    1  0   3/2  21/2
0  1     0    -6    0  1     0    -6    0  1     0    -6
0  1  -3/2  -33/2   0  0  -3/2  -21/2   0  0  -3/2  -21/2

(-2/3)r3        (-3/2)r3+r1
1  0   3/2  21/2    1  0  0  0
0  1     0    -6    0  1  0 -6
0  0     1      7    0  0  1  7
```

### 9.6 Python 中的行阶梯形

下面的函数 `row_echelon(A)` 遵循行阶梯形算法：在每一步中，找到一个主元列和该列中的一个非零项（主元项），将包含此项的行上移成为主行，然后使用主元项清空主元列。主要工作由函数 `row_op_calc` 完成。`row_echelon` 的任务是分配适当的行操作。

函数 `row_echelon` 还通过变量 `switches` 跟踪行交换的次数，并计算在主元化过程中，类型 2 操作中作为标量乘数的倒数的矩阵项的乘积 `prod`。这些变量将在第 12 章关于行列式的部分中使用，目前可以忽略。

```python
def row_echelon(A):
    global prod, switches
    global ops
    prod = '1'; switches = 0
    ops = []
    nrows, ncols = len(A), len(A[0])
    toprow = 0; row = 0; col = 0
    B = tl.copylist(A)
    while toprow < nrows and col < ncols:
        row = toprow
        # search in col and below toprow for row with entry != 0:
        while row < nrows and B[row][col] == '0':
            row += 1
        if row < nrows:
            if B[row][col] != '0':
                # update prod and move row to first
                prod = '(' + prod + ')(' + B[row][col] + ')'
                prod = ar.main(prod)[0]
                if row != toprow:
                    switches += 1
                    # switch row and toprow
                    op = [1, '', row+1, toprow+1]
                    ops.append(op)
                    B = row_op_calc(op, B)
            B = clear_col(B, toprow, col)
            toprow = toprow + 1
        col = col + 1
    return B, ops
```

```
Input:
A = tl.string2table('1/3,-11,7-4i,-10;-i,-2,7.8+3.8i,-15;1,i,1,-20')
print('A')
tl.format_print(A, 2, 'right'); print('')
B, ops = row_echelon(A)
print('reduced')
tl.format_print(B, 2, 'right')
```

输出：

```
A

1/3  -11      7-4i  -10
 -i   -2  7.8+3.8i  -15
  1    i          1  -20

reduced

1  0  0  -354753/21661+(45496/21661)i
0  1  0  -103133/64983+(16747/21661)i
0  0  1  -61720/21661-(33355/64983)i
```

函数 `clear_col` 使用主元项 `B[toprow][col]` 来清空该列。

```python
def clear_col(B, toprow, col):
    global ops
    nrows, ncols = len(B), len(B[0])
    pivot_entry = B[toprow][col]           # use entry to clear col
    scalar = '1/(' + pivot_entry + ')'
    op = [2, scalar, toprow+1, '']    # divide toprow by pivot_entry
    ops.append(op)                          # save for op record
    B = row_op_calc(op, B)                  # make the division
    # replace each row by 'row - B[row, col]*toprow':
    for row in range(nrows):
        if row == toprow or B[row][col] == '0':
            continue                    # skip toprow and zero entry multiplier
        simplify = ar.main('-' + '(' + B[row][col] + ')')[0]
        op = [3, '(' + simplify + ')', toprow+1, row+1]
        B = row_op_calc(op, B)             # do the operation on B
        ops.append(op)                      # save for op record
    return B
```

### 9.7 列最简形

用于行化简矩阵 `A` 的算法可以自然地修改以产生类似的列化简形。这相当于对矩阵 `B` 应用 `row_echelon`，其中 `B` 是通过将 `A` 的列转换为行得到的，然后将行阶梯形的列转换为行。矩阵 `B` 称为 `A` 的转置，并在第 10 章关于矩阵代数的部分进一步讨论。

以下是产生转置的函数。（示例运行中的输出以水平方式放置以节省空间。）

```python
def transpose(A):
    nrows, ncols = len(A), len(A[0])
    T = [['' for j in range(nrows)] for i in range(ncols)]
    for j in range(nrows):
        for i in range(ncols):  # make jth col of T the jth row of A
            T[i][j] = A[j][i]
    return T
```

```
---------------------------------- 示例运行 ----------------------------------
Input:
A = tl.string2table('1,2,3,4;5,6,7,8;9,10,11,12')
T = transpose(A)
print('          A ')
tl.format_print(A, 2, 'right')
print('\n')
print(' A transpose ')
tl.format_print(T, 2, 'right')
---------------------------------- 输出: ----------------------------------
          A                    A transpose
  1  2  3  4                    1  5  9
  5  6  7  8                    2  6  10
  9 10 11 12                    3  7  11
                                4  8  12
--------------------------------------------------------------------------------
```

函数 `col_echelon(A)` 返回列最简阶梯形。示例运行包含一个有趣的测试。可以证明最后两个矩阵的特殊形式及其相等性通常成立。

```python
def col_echelon(A):
    T = transpose(A)           # rows to columns and columns to rows
    return transpose(row_echelon(T)[0])
```

```
---------------------------------- 示例运行 ----------------------------------
Input:
A = tl.string2mat('1,-2,3,-4,5;-6,7,-8,9,-10;11,-12,13,-14,15')
print('A:')
tl.format_print(A, 2, 'right'); print('\n')

RA = row_echelon(A)[0]
print('row echelon of A:')
tl.format_print(RA, 2, 'right'); print('\n')

CA = col_echelon(A)
print('col echelon of A:')
tl.format_print(CA, 2, 'right'); print('\n')

CRA = col_echelon(RA)
print('col echelon of row echelon A:')
```

### 9.8 Linsolve

函数 `linsolve` 用于启动求解线性方程组的过程。该函数接受一个方程字符串或一个增广矩阵作为输入，并以列表形式返回方程组的相应解。打印语句会显示中间步骤。这些步骤通过将全局变量 `display` 设置为 `True` 来激活。将该变量设置为 `False` 则可停用它们。

```python
def linsolve(equations, augmat, letter, display):
    global varlist
    if equations != []:       # if string of equations were entered
        eqnlist = equations.split(',')     # convert them to lists
        varlist = get_system_variables(eqnlist)
        augmat = get_augmat(eqnlist, varlist) # make augmented matrix
    else:                     # augment matrix was entered
        varlist = make_variables(len(augmat[0])-1, letter)

    if display:
        print('augmat:')
        tl.format_print(augmat, 4, 'right')
        print('\n')

    reduced = row_echelon(augmat)[0]    # get row reduced form

    if display:
        print('reduced augmat:')
        tl.format_print(reduced, 4, 'right')
        print('\n')
    sol_list = get_solution_list(reduced, varlist)
    return sol_list
```

以下是四个将 `display` 设置为 `True` 的示例运行。在前三个运行中，矩阵变量 `augmat` 被设置为空列表 `[]`，因为提供了方程列表。在最后一个示例中，`equations` 变量被设置为空字符串，因为提供了增广矩阵。第一个示例有唯一解。

```
Input:
equations = '(1+i)x2 + (2+i)x3 + x4 + x5 = 1/2, \n x1 + x3 + x4 + x5 = 2/3, \n x1 + x2 + x4 + x5 = 3/4, \n x1 + x2 + x3 + x5 = 4/5, \n x1 + x2 + x3 + x4 = 5/6'
print(linsolve(equations, [], '', True))
```

```
Output:
augmat:
  0    (1+i)    (2+i)    1    1    1/2
  1       0        1    1    1    2/3
  1       1        0    1    1    3/4
  1       1        1    0    1    4/5
  1       1        1    1    0    5/6

reduced:
  1    0    0    0    0    309/580+(91/580)i
  0    1    0    0    0    5/29-(91/1740)i
  0    0    1    0    0    31/348-(91/1740)i
  0    0    0    1    0    17/435-(91/1740)i
  0    0    0    0    1    1/174-(91/1740)i
```

```
['x1 = 309/580+(91/580)i', 'x2 = 5/29-(91/1740)i', 'x3 = 31/348-(91/1740)i', 'x4 = 17/435-(91/1740)i', 'x5 = 1/174-(91/1740)i']
```

第二个示例有无穷多解，每个参数 `x3`、`x4`、`x5` 的值集合对应一个解。

```
Input:
equations = 'x1 + 2x2 + 3x3 + 4x4 + 5x5 = 6, 7x1 + 8x2 + 9x3 + 10x4 + 11x5 = 12, 13x1 + 14x2 + 15x3 + 16x4 + 17x5 = 18'
print(linsolve(equations, [], '', True))
```

```
Output:
augmat:
  1   2   3   4   5   6
  7   8   9  10  11  12
 13  14  15  16  17  18

reduced:
  1   0  -1  -2  -3  -4
  0   1   2   3   4   5
  0   0   0   0   0   0
```

```
['x1=3x5+2x4+x3-4', 'x2=-4x5-3x4-2x3+5', 'x3', 'x4', 'x5']
```

第三个示例无解，这从简化矩阵的第三行可以看出。

```
Input:
equations = 'x1 + 2x2 + 3x3 + 4x4 + 5x5 = 6, 7x1 + 8x2 + 9x3 + 10x4 + 11x5 = 12, 13x1 + 14x2 + 15x3 + 16x4 + 17x5 = 18, 19x1 + 20x2 + 21x3 + 22x4 + 23x5 = 23'
print(linsolve(equations, [], '', True))
```

```
Output:
augmat:
  1   2   3   4   5   6
  7   8   9  10  11  12
 13  14  15  16  17  18
 19  20  21  22  23  23

reduced:
  1   0  -1  -2  -3   0
  0   1   2   3   4   0
  0   0   0   0   0   1   # system inconsistent
  0   0   0   0   0   0
```

```
[' ']   # no solution
```

在最后一个示例中，输入了一个增广矩阵和字母 'x'。程序返回一个唯一解。

```
----------------------------------- Sample Run -----------------------------------
Input:
a = '11,16,6;12,17,7;13,18,8;14,19,9;15,20,10'
print(linsolve([], tl.string2table(a), 'x'))
---------------------------------------------------------------------------------
Output:
augmat:
11    16    6
12    17    7
13    18    8
14    19    9
15    20    10

reduced:
1    0    2
0    1    -1
0    0    0
0    0    0
0    0    0
```

```
['x1=2', 'x2=-1']
```

### 9.9 设置变量

如前所述，函数 `linsolve` 接受一个方程字符串或一个增广矩阵。如果是前者，程序会调用 `get_system_variables`，该函数会扫描方程以获取变量名。如果是后者，程序会调用 `make_variables`，该函数会生成一组标准的带下标的变量，其基础字母由用户选择。以下是代码。

```python
def get_system_variables(equations):    # scan eqns for variables
    variables = []
    for eqn in equations:
        eqn = eqn.replace(' ', '')
        variables += tl.get_vars(eqn)[0]
    return sorted(list(set(variables)))    # remove duplicates, sort

def make_variables(dim, letter):    # letter for subscripted variables
    varlist = []
    for n in range(1, dim+1):            # print a label for letter
        varlist.append(letter + str(n))
    return varlist
```

### 9.10 创建增广矩阵

函数 `get_augmat` 在输入为方程时，为方程组创建增广矩阵。它逐行进行，对系统中的每个方程调用 `eqn2row(eqn)`。

```python
def get_augmat(eqnlist, varlist):
    augmat = []
    for eqn in eqnlist:
        row = eqn2row(eqn, varlist)
        augmat.append(row)
    return augmat
```

函数 `eqn2row(eqn)` 接受一个方程并生成其在增广矩阵中的行。行条目的顺序由 `varlist` 中变量的顺序决定，而不一定是它们在方程中的顺序。行的顺序与方程的顺序相同。预备步骤 `insert_delimiters(eqn)` 通过用逗号括起变量来分隔各项，从而便于从表达式中提取变量。打印语句会显示进度。如果需要，可以注释掉这些语句。为了增加灵活性，我们允许在输入方程的左侧有一个常数，例如 $x + 2y + 3z + 4 = 5$。唯一的限制是常数必须是左侧的最后一项。

```python
def insert_delimiters(eqn):          # place commas around variables
    letters = tl.letters
    eqn = tl.attach_missing_coeff(eqn, tl.letters)  # for missing '1'
    for letter in letters:            # place comma before letter
        eqn = eqn.replace(letter, ',' + letter)
    i = 0
    while i < len(eqn):
        if eqn[i] not in letters:     # skip non letters
            i += 1; continue
        start = i + 1
        end = tl.movepast(eqn, start, '1234567890')  # past subscript
        eqn = tl.insert_string(eqn, ',', end)       # at position end
        i = end
    return eqn
```

```python
def eqn2row(eqn, varlist):             # convert equation to augmat row
    eqn = insert_delimiters(eqn)      # enclose variables with commas
    print('delimiters  ', eqn, '\n')     # for observation
    components = eqn.split(',')        # split off vars and coeffs
    print('components: ', components)   # for observation
    C = len(components)
    last = components[C-1]
    if last[0] != '=':                 # place constant if any on right
        last = last.split('=')
        new_right_side = last[1] + '-(' + last[0] + ')'
```

### 9.11 生成解

函数 `get_solution_list` 接收增广矩阵的行最简形和变量列表，并输出解。该函数通过求解主元变量，将行最简形矩阵的一行转化为一个方程。例如，行 `['0','1','2','3','4']` 被转化为 `'x2=4-2x3-3x4'`。

```python
def get_solution_list(reduced,varlist):
    if has_zeros_one_row(reduced):
        return []                     # no solution
    sol_list = tl.copylist(varlist)   # initialize
    L = len(reduced)                  # number of rows
    M = len(reduced[0])               # number of columns
    for k in range(L):                # run through rows
        if is_zero_row(reduced[k]): break
        right_side = reduced[k][M-1]  # last entry in row
        idx = reduced[k].index('1')    # column of leading entry '1'
        v = varlist[idx]                # corresponding variable
        # subtract other variables from right side:
        for j in range(idx+1,M-1):
            right_side = right_side + \
                '-('+reduced[k][j]+')' + varlist[j]
            right_side = tl.fix_signs(right_side)
        right_side = mu.main(right_side)[0]
        sol_list[idx] = v + '='   + right_side
    return sol_list
```

```python
def is_zero_row(row):
    L = len(row)
    for entry in row:            # zero row if L is reduced to 0
        if entry == '0': L -= 1
    return L == 0
```

函数 `has_zeros_one_row(R)` 检查行最简形矩阵 `R` 是否包含形如 `['0', '0', ..., '0', '1']` 的行，这表示方程组不一致。

```python
def has_zeros_one_row(R):
    for row in R:
        if row[len(row)-1] == '0':
            return False
        num_zeros = 0
        for j in range(len(row)-1):
            if row[j] == '0': num_zeros += 1
        if num_zeros == len(row)-1:    # '0,0,...,0,1'
            return True
    return False
```

### 9.12 验证解

函数 `check_solution(equations, solutions)` 接收原始方程组、`linsolve` 生成的解，并检查这些解是否满足方程。它仅适用于唯一解的情况。

```python
def check_solution(equations,solutions):
    eqnlist = equations.split(',')
    if solutions == []:
        print('no solution')
        return
    for eqn in eqnlist:           # run through given equations
        for sol in solutions:     # run through generated solutions
            var,val = sol.split('=')           # separate
            var = var.replace(' ','')
            val = val.replace(' ','')
            eqn = eqn.replace(var,'('+ val +')')     # insert value
        left_side,right_side = eqn.split('=')
        difference = left_side + '-('+ right_side +')'
        if mu.multicalc(difference)[0] != '0':
            print('solution false')      # left_side != right_side
            return
    print('solution correct')
```

## 矩阵代数

在适当的条件下，矩阵可以进行加、减、乘、除运算，从而形成一个与普通代数性质相似的代数系统。在本章中，我们将开发一个名为 `MatAlg.py` 的模块来执行这些及其他运算。本章最终将实现一个矩阵计算器。所有矩阵的元素均为高斯有理数。该模块以导入语句开头：

```python
----------------------------- MatAlg.py -----------------------------
import LinSolve as ls
import PolyAlg as pa
import Number as nm
import Arithmetic as ar
import Tools as tl
import math as ma
-----------------------------------------------------------------------
```

### 10.1 基本矩阵运算

在本节中，我们将定义并实现基本的矩阵运算。我们从最简单的开始：标量乘法。

#### 矩阵标量倍数

矩阵 $A$ 乘以数 $z$ 的标量倍数 $zA$，是通过将 $A$ 的每个元素乘以 $z$ 得到的矩阵：

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix} \quad zA = \begin{bmatrix} za_{11} & za_{12} & \cdots & za_{1n} \\ za_{21} & za_{22} & \cdots & za_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ za_{m1} & za_{m2} & \cdots & za_{mn} \end{bmatrix}$$

以下函数实现了该运算。它接收一个标量 $z$ 和一个标准双层列表形式的矩阵 $A$，并返回标量倍数 $zA$。（示例运行中的输出为节省空间而水平放置。）

```python
def scalar_mult(z,A):
    B = []
    for row in A:
        Brow = []                # list for row scalar multiple
        for entry in row:        # multiply each entry in row by z
            product = ar.main('('+z+')('+entry+')')[0]
            Brow.append(product)
        B.append(Brow)
    return B
```

```
----------------------------- Sample Run -----------------------------
Input:
z = '2/5'
A = '1,i,-3+7i; 22,-5+i,6+(2/3)i; -7+2i,8,1/3.7'
Atab = tl.string2table(A)
print('              A ')
tl.format_print(Atab, 2, 'right')
print('\n')
print('              zA')
tl.format_print(scalar_mult(z,A), 2, 'right')
-----------------------------------------------------------------------
Output:
              A                              zA
    1       i      -3+7i              2/5      (2/5)i    -6/5+(14/5)i
   22    -5+i   6+(2/3)i             44/5   -2+(2/5)i   12/5+(4/15)i
 -7+2i       8      1/3.7          -14/5+(4/5)i       16/5         4/37
-----------------------------------------------------------------------
```

#### 矩阵分解

标量乘法的逆运算称为*矩阵分解*。例如，从第一个矩阵的每个元素中提取出数字2，得到第二个矩阵的两倍。

$$\begin{bmatrix} 2 & 4 & 6 \\ 8 & 10 & 12 \\ 14 & 16 & 18 \end{bmatrix} = 2 \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$$

以下函数接收一个元素为高斯有理数的矩阵 $A$，并返回一个元素为约化整数的矩阵以及一个因子。它首先通过将 $A$ 的元素乘以元素分母的最小公倍数来消除分数。然后 $f_1 = 1/\text{lcm}$ 是其中一个因子。接着，函数将所得元素除以它们的最大公约数，从而得到第二个因子 $f_2 = \text{gcd}$。乘积 $f_1 f_2$ 即为所求的因子。在示例运行中，我们包含了一个检查。

```python
def factor_matrix(A):
    B = tl.copylist(A)
    Bflat = tl.flatten_double_list(B)
    denoms = pa.get_denoms(Bflat)
    lcm = nm.listlcm(denoms)          # get lcm of denoms
    lcm = str(lcm)
    C = scalar_mult(lcm,B)            # clear denominators
    g = int(C[0][0])
    for row in C:
        for entry in row:              # get gcd of entries
            g = ma.gcd(g,int(entry))
    r = '1/' + str(g)
    D = scalar_mult(r,C)              # divide by gcd
    factor = ar.main(str(g) + '/' + lcm)[0]
    factor = tl.add_parens(factor)
    return factor,D
```

```
----------------------------- Sample Run -----------------------------
Input:
A = [['6/7', '30/11', '12/5'], ['24/13', '30/17', '18'],
     ['32/9', '132/7', '24/7']]
print('A')
tl.format_print(A,3, 'right'); print('\n')
factor, B = factor_matrix(A)
print('factorization')
print(factor, 'times')
tl.format_print(B,3,'right'); print('\n')
print('check')
tl.format_print(scalar_mult(factor,B),3, 'right')
-----------------------------------------------------------------------
```

```
Output:
A:
    6/7    30/11    12/5
  24/13    30/17      18
   32/9    132/7    24/7

factorization:
(2/765765) times
  328185  1044225   918918
  706860   675675  6891885
 1361360  7220070  1312740
```

检查：
6/7 30/11 12/5
24/13 30/17 18
32/9 132/7 24/7

#### 矩阵的和与差

两个 *m* × *n* 矩阵的*和*

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}, \quad B = \begin{bmatrix} b_{11} & b_{12} & \cdots & b_{1n} \\ b_{21} & b_{22} & \cdots & b_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ b_{m1} & b_{m2} & \cdots & b_{mn} \end{bmatrix}$$

定义为

$$A + B = \begin{bmatrix} a_{11} + b_{11} & a_{12} + b_{12} & \cdots & a_{1n} + b_{1n} \\ a_{21} + b_{21} & a_{22} + b_{22} & \cdots & a_{2n} + b_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} + b_{m1} & a_{m2} + b_{m2} & \cdots & a_{mn} + b_{mn} \end{bmatrix}.$$

因此，求和只需将对应元素相加。$A$ 和 $B$ 的*差* $A - B$ 的定义类似，只是将对应元素相减而非相加。请注意，只有当 $A$ 和 $B$ 具有相同维度时，才能进行这些运算。

以下是实现代码。（示例运行的输出水平排列以节省空间。）

```python
def add_mat(A,B):
    C = []
    for i in range(len(A)):
        Crow = []
        for j in range(len(A[0])):
            sum = ar.main(A[i][j]+'+'+B[i][j]+')')[0]
            Crow.append(sum)
        C.append(Crow)
    return C

def subt_mat(A,B):
    C = scalar_mult('-1',B)
    if A == '0':
        return C
    return add_mat(A,C)
```

示例运行
输入：
A = tl.string2table('1,2,3;4,5,6')
B = tl.string2table('6,5,4;3,2,1')

```python
C = add_mat(A,B)
D = subt_mat(A,B)
print('      A')
tl.format_print(A,2,'right')
print('\n')
print('      B')
tl.format_print(B,2,'right')
print('\n')
print('      A + B')
tl.format_print(C,2,'right')
print('\n')
print('      A - B')
tl.format_print(D,2,'right')
```

输出：

| A | B | A + B | A - B |
|---|---|---|---|
| 1 2 3 | 6 5 4 | 7 7 7 | -5 -3 -1 |
| 4 5 6 | 3 2 1 | 7 7 7 | 1 3 5 |

#### 矩阵乘积

设 $A$ 是一个 $m \times p$ 矩阵，$B$ 是一个 $p \times n$ 矩阵：

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_189_0.png)

$A$ 和 $B$ 的*乘积* $AB$ 是一个 $m \times n$ 矩阵，其 $(i, j)$ 元素 $C$ 是通过取 $A$ 的第 $i$ 行和 $B$ 的第 $j$ 列，并将对应元素相乘得到的：

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_189_1.png)

我们附加了矩阵维度以突出它们的关系。

以下是矩阵乘法的代码及示例运行（示例运行的输出并排显示）。为了更大的灵活性，该函数也允许矩阵标量乘法。

```python
def mult_mat(A,B):
    if isinstance(A,str):
        return scalar_mult(A,B)
    if isinstance(B,str):
        return scalar_mult(B,A)
    C = []
    for i in range(len(A)):           # run through rows of A
        Crow = []
        for j in range(len(B[0])):     # run through columns of B
            s = '0'
            for k in range(len(A[0])):
                s = s + '+'+A[i][k]+')('+B[k][j]+')'
                s = ar.main(s)[0]
            Crow.append(s)
        C.append(Crow)
    return C
```

---------------------------------- 示例运行 ----------------------------------

```python
输入：
A = tl.string2table('1,2,3,4;5,6,7,8;9,10,11,12')
I = tl.string2table('1,0,0,0;0,1,0,0;0,0,1,0;0,0,0,1')
AI = mult_mat(A,I)
print('          A')
tl.format_print(A,2,'right');print('\n')
print('          I')
tl.format_print(I,2,'right');print('\n')
print('          AI')
tl.format_print(AI,2,'right'); print('\n')
I = tl.string2table('1,0,0;0,1,0;0,0,1')
IA = mult_mat(I,A)
tl.format_print(I,2,'right');print('\n')
print('          IA')
tl.format_print(IA,2,'right');print('\n')
```

---------------------------------- 输出 ----------------------------------

```
          A          I          AI
 1  2  3  4    1  0  0  0    1  2  3  4
 5  6  7  8    0  1  0  0    5  6  7  8
 9 10 11 12    0  0  1  0    9 10 11 12
               0  0  0  1

          I          IA
 1  0  0    1  2  3  4
 0  1  0    5  6  7  8
 0  0  1    9 10 11 12
```

----------------------------------

示例运行中的矩阵 $I$ 分别称为*4阶和3阶单位矩阵*。一般来说，$n \times n$ *单位矩阵* $I$ 的主对角线上是1，其他位置是0。它也记作 $I_n$，下标表示其阶数。如示例所示，对于任何 $m \times n$ 矩阵 $A$，有 $AI_n = I_m A = A$。单位矩阵是普通代数中数字1的类比。

### 10.2 矩阵的逆

一个 $n \times n$ 矩阵 $A$ 的*逆*是一个 $n \times n$ 矩阵 $X$，满足 $AX = I$，其中 $I$ 是 $n \times n$ 单位矩阵。逆是普通代数中非零数倒数的类比。如果逆存在，则它是唯一的，并且方程 $XA = I$ 也成立。

为了找到构造 $X$ 的算法，我们首先考虑一个 $2 \times 2$ 矩阵 $A$，并将方程 $AX = I$ 明确写为

$$\begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} x_1 & x_2 \\ x_3 & x_4 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}.$$

元素 $x_i$ 是逆 $X$ 的未知元素。相乘并令元素相等，得到关于变量 $x_1$ 和 $x_3$ 的一个方程组，以及关于 $x_2$ 和 $x_4$ 的另一个方程组：

$$\begin{aligned} ax_1 + bx_3 &= 1 \\ cx_1 + dx_3 &= 0 \end{aligned} \quad \text{和} \quad \begin{aligned} ax_2 + bx_4 &= 0 \\ cx_2 + dx_4 &= 1 \end{aligned}$$

可以通过为每个方程组构造增广矩阵来求解，

$$\begin{bmatrix} a & b & 1 \\ c & d & 0 \end{bmatrix} \quad \text{和} \quad \begin{bmatrix} a & b & 0 \\ c & d & 1 \end{bmatrix},$$

然后两次应用行阶梯形算法，得到

$$\begin{bmatrix} 1 & 0 & x_1 \\ 0 & 1 & x_3 \end{bmatrix} \quad \text{和} \quad \begin{bmatrix} 1 & 0 & x_2 \\ 0 & 1 & x_4 \end{bmatrix},$$

解出现在最后一列。这等价于对组合矩阵应用行阶梯形算法

$$[A \mid I] = \begin{bmatrix} a & b & 1 & 0 \\ c & d & 0 & 1 \end{bmatrix}.$$

如果 $A$ 有逆，那么该算法给出两个方程组的解：

$$\begin{bmatrix} 1 & 0 & x_1 & x_2 \\ 0 & 1 & x_3 & x_4 \end{bmatrix}.$$

逆矩阵 $X$ 出现在右侧，单位矩阵出现在左侧。该过程适用于任意 $n \times n$ 矩阵 $A$：将组合增广矩阵 $[A \mid I]$ 化为阶梯形，得到矩阵 $[B \mid X]$。如果 $B$ 是单位矩阵，那么 $X$ 是 $A$ 的逆；否则，$A$ 没有逆。$A$ 的逆的标准记法是 $A^{-1}$。

函数 `invert_mat` 实现了该算法。它接受一个方阵 A，在右侧附加单位矩阵，然后调用 `row_echelon`。如果左半部分是单位矩阵，那么右半部分就是逆。

```python
def invert_mat(A):
    nrows = len(A)
    B = attach_id(A)          # attach identity I to the right of A
    C = ls.row_echelon(B)[0]  # row reduce
    left,right = split_mat(C) # extract left and right parts
    I = makeid(nrows)
    if left == I:             # compare left part with I
        return right          # inverse exists
    else: return []           # inverse fails to exist
```

----------------------------- 示例运行 -----------------------------
```python
输入：
A = '1+2i,2,3;4,5+3i,6;7,8,9'
print('A')
A = tl.string2table(A)
tl.format_print(A,4,'left')
print('\n')
X = invert_mat(A)
print('A^(-1)')
tl.format_print(X,4,'left')
print('\n')
print('check AA^(-1):')
tl.format_print(mult_mat(A,X),4,'left')
-----------------------------------------------------------------------
```

```
输出：
A
1+2i    2       3
4       5+3i    6
7       8       9+4i

A^(-1)
-519/4330-(769/2165)i    -3/4330+(329/4330)i      51/866+(18/433)i
153/4330+(541/4330)i     101/4330-(973/4330)i     15/866+(87/866)i
489/4330+(249/2165)i     153/4330+(541/4330)i     -3/866-(52/433)i

check AA^(-1):
1       0       0
0       1       0
0       0       1
-----------------------------------------------------------------------
```

以下函数返回任意指定维度 $n$ 的单位矩阵。

```python
def makeid(n):
    global I
    I = [['0' for j in range(n)] for i in range(n)]    # 零矩阵
    for i in range(n):
        for j in range(n):
            if i == j: I[i][j] = '1' # 对角线上的1
    return I
```

函数 `attach_id(A)` 将单位矩阵附加到矩阵 A 的右侧。该过程通过将单位矩阵附加到 A 的转置矩阵底部，然后对结果进行转置来简化。

```python
def attach_id(A):
    nrows = len(A)
    I = makeid(nrows)
    B = ls.transpose(A)
    C = []
    for i in range(nrows):                # 将 B 的行放入 C
        C.append(B[i])
    for row in I:                         # 将 I 放在 B 下方
        C.append(row)
    return ls.transpose(C)
```

函数 `split_mat(A,col)` 返回矩阵 A 在列 col 处分离的左右两部分，该列包含在左侧部分中。（示例运行中的输出为节省空间而水平放置。）

```python
def split_mat(A):                    # 分割为左右两部分
    B = transpose(A)
    nrows = len(A)
    top = []; bottom = []
    for i in range(nrows):
        top.append(B[i])
    for i in range(nrows, 2*nrows):
        bottom.append(B[i])
    return ls.transpose(top), ls.transpose(bottom)
```

示例运行

```
输入:
A = tl.string2table('a,b,c,d,e,f; g,h,i,j,k,l;m,n,o,p,q,r')
left_part, right_part = split_mat(A)
tl.format_print(A, 1, 'left'); print('\n')
tl.format_print(left_part, 1, 'left'); print('\n')
tl.format_print(right_part, 1, 'left')
------------------------------------------------------------
输出:
a b c d e f      a b c d e f
g h i j k l      g h i j k l
m n o p q r      m n o p q r
------------------------------------------------------------
```

### 10.3 矩阵幂运算

以下函数返回方阵 $A$ 的正或负幂 $p$。它通过使用易于建立的事实 $A^p = (A^{-1})^q$（其中 $q = -p > 0$）来处理 $p < 0$ 的情况。示例运行通过 $A^7 A^{-3} = A^4$ 的例子说明了通用规则 $A^p A^q = A^{p+q}$。

```python
def power_mat(A, p):
    if p == 0:
        return makeid(len(A))
    if p == 1:
        return A
    B = tl.copylist(A)                    # 不要修改 A
    if p < 0:
        B = invert_mat(A);
        p = -p
    if B == []: return []
    prod = B
    for i in range(p-1):          # 将 B 自乘 p-1 次
        prod = mult_mat(prod, B)
    return prod
```

```
----------------------------- 示例运行 -----------------------------
输入:
A = tl.string2table('3,1,2;5,4,7;-1,8,3')
B = power_mat(A, 7)
C = power_mat(A, -3)
D = mult_mat(B, C)
E = power_mat(A, 4)
print('A')
tl.format_print(A, 2, 'right'); print('\n')
print('A^7')
tl.format_print(B, 2, 'right'); print('\n')
print('A^(-3)')
tl.format_print(C, 2, 'right'); print('\n')
print('A^7*A^(-3)')
tl.format_print(D, 2, 'right'); print('\n')
print('A^4')
tl.format_print(E, 2, 'right')
------------------------------------------------------------
输出:
3 1 2
5 4 7
-1 8 3

A^7
2330556 4974196 4520096
7379804 15748768 14312476
6485540 13858376 12584004

A^(-3)
755/3267 -4771/71874 -262/35937
43/594 -199/6534 61/6534
-1297/6534 2459/35937 -212/35937

A^7*A^(-3)
1434 3092 2782
4498 9818 8792
4090 8482 7860

A^4
1434 3092 2782
4498 9818 8792
4090 8482 7860
------------------------------------------------------------
```

### 10.4 使用矩阵求逆求解方程组

矩阵求逆运算可用于求解未知数个数与方程个数相同的线性方程组。首先将方程组 (9.2) 写成矩阵方程 $AX = B$，其中

$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}$, $X = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix}$, 且 $B = \begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{bmatrix}$。

矩阵 $A$ 称为该方程组的*系数矩阵*。如果 $m = n$ 且 $A^{-1}$ 存在，那么，就像在普通代数中一样，可以在方程 $AX = B$ 左边乘以 $A^{-1}$，得到 $A^{-1}AX = A^{-1}B$。由于 $A^{-1}AX = IX = X$，方程组的解由矩阵方程 $X = A^{-1}B$ 给出。这个想法在矩阵计算中有时很有用。

### 10.5 矩阵计算器

本节中的函数计算涉及矩阵的代数表达式。在示例中

(3+1.2i)^(-3)(A^2C - 2D3E^(-5))F + (1-i)A^0,

大写字母是用户输入的矩阵符号。符号 A^0（对于方阵 A）表示维度与 A 相同的单位矩阵。矩阵的维度可以相当大，仅受计算机内存和速度的限制。用户以列表形式输入矩阵，如示例运行所示。该列表通过函数 load_dict 转换为字典。函数 print_mat_dict() 包含在内以作说明。（输出矩阵并排显示以节省空间。）

```python
def load_dict(matrices):
    global mat_dict
    mat_dict = {}
    for mat in matrices:           # 遍历矩阵集合
        mat = mat.replace(' ', '')  # 移除空白
        label, entries = mat.split('=')  # 分离矩阵和标签
        mat_dict[label] = tl.string2table(entries)  # 输入到字典中。

def print_mat_dict():             # 遍历字典，打印项目
    global mat_dict
    for item in mat_dict:
        print(' ', item)            # 打印字母，然后是矩阵
        tl.format_print(mat_dict[item], 2, 'right')
        print('\n')
```

```
----------------------------- 示例运行 -----------------------------
输入:
matrices = ['A = 1,0,3;0,5,6;7,8,0',\n            'B = 0,2,3;4,6,0;7,0,9', \n            'C = -5,0,7;8,-1,0;4,3,0']
load_dict(matrices)
print_mat_dict()
-----------------------------------------------------------------------
输出:
  A           B           C
  1  0  3     0  2  3    -5  0  7
  0  5  6     4  6  0     8 -1  0
  7  8  0     7  0  9     4  3  0
-----------------------------------------------------------------------
```

以下是计算器的主函数。示例运行说明了矩阵代数的各种通用法则。例如，法则 $(A + B)^t = A^t + B^t$ 在示例运行中通过显示 $(A + B)^t - A^t - B^t$ 是零矩阵来说明。

```python
def calculator(expression, matrices):
    global expr, idx, mat_dict
    load_dict(matrices)
    expr = expression
    expr = expr.replace(' ', '')
    expr = tl.attach_missing_exp(expr, tl.upper)
    expr = tl.fix_signs(expr)
    expr = tl.fix_operands(expr)
    expr = tl.insert_asterisks(expr, tl.upper)
    idx = 0
    r = allocate_ops(0)
    return r
```

```
----------------------------- 示例运行 -----------------------------
输入:
d1 = '(A+B)^t- A^t - B^t'           # (A+B)^t = A^t+B^t
d2 = '(AB)^t- (B^t)A^t'             # (AB)^t = (B^t)(A^t)
d3 = '(AB)^(-1)-B^(-1)A^(-1)'       # (AB)^(-1)= B^(-1)A^(-1)
d4 = '(A^t)^(-1) - (A^(-1))^t'      # (A^t)^(-1)=(A^(-1))^t
d5 = '(A+B)C - AC-BC'               # (A+B)C=AC+BC
d6 = '(A^t)^(-1) - (A^(-1))^t'      # (A^t)^(-1)=(A^(-1))^t
D = [d1, d2, d3, d4, d5, d6]
matrices = ['A = 3,0,1  ;7,6,0  ;0,8,9',\n            'B = 0,2,3  ;4,0,6  ;7,8,0',\n            'C = 2,0,-3 ;0,6,-2 ;-7,4,0']
for d in D:
    tl.format_print(calculator(d, matrices), 2, 'right')
    print('\n')
-----------------------------------------------------------------------
输出:                                          # 每个 d 的结果相同
0  0  0
0  0  0
0  0  0
-----------------------------------------------------------------------
```

以下是分配计算的函数。它在概念上类似于 Arithmetic.py、PolyAlg.py 和 MultiAlg.py 中的相应函数。

```python
def allocate_ops(mode):
    global expr, idx, mat_dict
    r = []
    while idx < len(expr):
        ch = expr[idx]
        if tl.isnumeric(ch):
            z, idx = tl.extract_numeric(expr, idx)
            r = ar.maincalc(z)[0]
        elif tl.isupper(ch):
            r = mat_dict[ch]
            idx += 1
        elif ch == '+':
            if mode > 0: break          # 等待更高模式
            idx += 1
            s = allocate_ops(0)
            r = add_mat(r, s)
        elif ch == '-':
            if mode > 0: break          # 等待更高模式
            idx += 1
            s = allocate_ops(1)
            r = subt_mat(r, s)
        elif ch == '*':
            idx += 1
            s = allocate_ops(1)
            r = mult_mat(r, s)
        elif ch == '^':                  # 最高模式
            if expr[idx+1] == 't':
                r = ls.transpose(r)
                idx += 2                  # 跳过 '^t' 并继续
                continue
            exp, idx = tl.extract_exp(expr, idx)
            exp = ar.main(exp)[0]      # 修正 exp = 0-1
            if isinstance(r, str):
                r = ar.main('(' + r + ')^(' + exp + ')')[0]
            else:
                r = power_mat(r, int(exp))
                if r == []: return r    # 逆可能不存在
        elif ch == '(':
            start = idx
            paren_expr, end = tl.extract_paren(expr, start)
            if tl.isarithmetic(paren_expr):
                r = ar.main(paren_expr)[0]
                idx = end
            else:
                idx += 1
                r = allocate_ops(0)
                idx += 1
        elif ch == ')': break
    return r
```

### 10.6 应用：Moore-Penrose 逆

一个 $m \times n$ 的方程组 $AX = B$ 可能没有解，但可以找到一个矩阵 $X$，使得常见的误差度量 $\|AX - B\|$ 尽可能小。这样的矩阵 $X$ 被称为该方程的*最小二乘解*。量 $\|AX - B\|$ 是$AX - B$ 各项平方和的平方根，称为 $AX$ 到 $B$ 的*欧几里得距离*。可以证明，最小二乘解由乘积 $X = A^+B$ 给出，其中

$$A^+ = D^t(DD^t)^{-1}(C^tC)^{-1}C^t,$$

其中 $C$ 和 $D$ 如下所述。此外，对于此解，$\|X\|$ 尽可能小，从而给出 $AX = B$ 的唯一*最小二乘解*。矩阵 $A^+$ 称为 $A$ 的*Moore-Penrose 逆*。

为了描述 $C$ 和 $D$，令 $R$ 为 $A$ 的简化行阶梯形，并令 $j_1 < j_2 < \dots < j_r$ 表示主元所在的列。可以证明 $A = CD$，其中 $C$ 是通过从 $A$ 中删除除 $j_1, j_2, \dots, j_r$ 列之外的所有列而得到的 $m \times r$ 矩阵，$D$ 是通过从 $R$ 中删除最后 $m - r$ 行（零行）而得到的 $r \times n$ 矩阵。例如，对于矩阵

$$A = \begin{bmatrix} 1 & 2 & 3 & 12 \\ 4 & 5 & 6 & 15 \\ 7 & 8 & 9 & 18 \end{bmatrix}$$

我们有

$$R = \begin{bmatrix} 1 & 0 & -1 & -10 \\ 0 & 1 & 2 & 11 \\ 0 & 0 & 0 & 0 \end{bmatrix},$$

因此 $r = 2$，$j_1 = 1$，$j_2 = 2$，矩阵 $C$ 和 $D$ 为

$$C = \begin{bmatrix} 1 & 2 \\ 4 & 5 \\ 7 & 8 \end{bmatrix} \quad \text{and} \quad D = \begin{bmatrix} 1 & 0 & -1 & -10 \\ 0 & 1 & 2 & 11 \end{bmatrix}.$$

读者可以验证 $A = CD$。

函数 `decompose(A)` 打印出任意矩阵 $A$ 的 $C$ 和 $D$。

```
def decompose(A):
    R = ls.row_echelon(A)[0]
    lead_cols = leading_entry_cols(R)    # leading entry col numbers
    r = len(lead_cols);  m = len(A)
    C = delete_cols(A, lead_cols)        # delete all but these cols of A
    D = delete_last_rows(R,m-r)          # delete rows r+1,...,m
    return C,D,R

def delete_cols(A,col_list):
    ncols = len(A[0])
    At = transpose(A)
    B = []
    for j in range(ncols):
        if j in col_list:
            B.append(At[j])
    C = transpose(B)
    return C

def delete_last_rows(R,k):
    D = []
    for i in range(k+1):
        D.append(R[i])
    return D

def leading_entry_cols(R):
    lead_cols = []
    for i in range(len(R)):
        for j in range(len(R)):
            if R[i][j] != '0':
                lead_cols.append(j)
                break
    return lead_cols
```

函数 `moore_penrose(A)` 返回 $A^+$。

```
def moore_penrose(A):
    C,D,R = decompose(A)
    C = tl.table2string(C)
    D = tl.table2string(D)
    Aplus = 'D^t(DD^t)^(-1)(C^tC)^(-1)C^t'
    matrices = ['C='+C,'D='+D]
    return calculator(Aplus, matrices)
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = tl.string2table('4,5,6;1,2,3;7,8,9')
B = tl.string2table('12,9,14')
print('A')
tl.format_print(A,3, 'right'); print('\n')
print('B^t')
tl.format_print(transpose(B),3, 'right'); print('\n')
Aplus = moore_penrose(A)
print('          Aplus')
tl.format_print(Aplus,3,'right'); print('\n')
LS = mult_mat(Aplus,transpose(B))
print('   minimal least squares solution')
tl.format_print(LS,3,'right')
-----------------------------------------------------------------------
输出：
A              B^t           Aplus
4  5  6        12            -1/6   -23/36   11/36
1  2  3         9             0     -1/18    1/18
7  8  9        14             1/6    19/36   -7/36
minimal least squares solution:
-125/36
 5/18
145/36
-----------------------------------------------------------------------
```

### 10.7 应用：曲线拟合

与插值概念（参见第 6.9 节）密切相关的问题是，从一个指定的类（通常是多项式）中找到一个函数 $f$，使其与给定的数据对 $(x_k, y_k)$ 的偏差尽可能小。这里，与插值函数的情况相反，可能并非对所有 $k$ 都有 $f(x_k) = y_k$。相反，$f$ 最小化某个误差度量。这种度量最常见的选择，也是易于进行数学分析的选择，是上一节引入的欧几里得距离的平方：

$$\sum_{k=1}^{n} |f(x_k) - y_k|^2, \quad n = \text{数据点}(x_k, y_k) \text{的数量}。 \tag{10.1}$$

使用此度量导致了*最小二乘曲线拟合法*。在本节中，我们考虑将数据拟合到多项式的问题，并构建一个函数 `poly_fit(data,m)`，该函数为每个 $m < n$ 生成在最小二乘意义下最能拟合数据的 $m$ 次多项式。

首先考虑寻找一个三次多项式$^1$

$$P(x) = c_0 + c_1x + c_2x^2 + c_3x^3$$

以最好地拟合数据

$$(x_1, y_1), (x_2, y_2), \ldots, (x_n, y_n), \quad \text{其中 } x_j \neq x_k \text{ 对于 } j \neq k。$$

我们寻求系数 $c_0, c_1, c_2, c_3$ 以最小化

$$\sum_{i=1}^{n} [P(x_i) - y_i]^2 = \sum_{i=1}^{n} [c_0 + c_1x_i + c_2x_i^2 + c_3x_i^3 - y_i]^2。 \tag{10.2}$$

使用微积分可以证明系数 $c_i$ 是以下线性方程组的解

$^1$ 我们将 $P(x)$ 的首项写在最后，以简化后续表达式中的符号。

$$\sum_{i=1}^{n} [c_0 + c_1 x_i + c_2 x_i^2 + c_3 x_i^3 - y_i] = 0$$
$$\sum_{i=1}^{n} x_i [c_0 + c_1 x_i + c_2 x_i^2 + c_3 x_i^3 - y_i] = 0$$
$$\sum_{i=1}^{n} x_i^2 [c_0 + c_1 x_i + c_2 x_i^2 + c_3 x_i^3 - y_i] = 0$$
$$\sum_{i=1}^{n} x_i^3 [c_0 + c_1 x_i + c_2 x_i^2 + c_3 x_i^3 - y_i] = 0。$$

令

$$S_k = \sum_{i=1}^{n} x_i^k \quad \text{和} \quad T_k = \sum_{i=1}^{n} x_i^k y_i。 \tag{10.3}$$

我们可以将方程组写为

$$c_0 S_0 + c_1 S_1 + c_2 S_2 + c_3 S_3 = T_0$$
$$c_0 S_1 + c_1 S_2 + c_2 S_3 + c_3 S_4 = T_1$$
$$c_0 S_2 + c_1 S_3 + c_2 S_4 + c_3 S_5 = T_2$$
$$c_0 S_3 + c_1 S_4 + c_2 S_5 + c_3 S_6 = T_3$$

相同的分析适用于 $m$ 次多项式，得到方程组

$$c_0 S_0 + c_1 S_1 + \cdots + c_m S_m = T_0$$
$$c_0 S_1 + c_1 S_2 + \cdots + c_m S_{m+1} = T_1$$
$$\vdots$$
$$c_0 S_m + c_1 S_{m+1} + \cdots + c_m S_{2m} = T_m \tag{10.4}$$

这可以写成矩阵方程 $SC = T$，其中

$$S = \begin{bmatrix} S_0 & S_1 & \cdots & S_m \\ S_1 & S_2 & \cdots & S_{m+1} \\ \vdots & \vdots & \ddots & \vdots \\ S_m & S_{m+1} & \cdots & S_{2m} \end{bmatrix}, \quad C = \begin{bmatrix} c_0 \\ c_1 \\ \vdots \\ c_m \end{bmatrix} \quad \text{和} \quad T = \begin{bmatrix} T_0 \\ T_1 \\ \vdots \\ T_m \end{bmatrix}$$

最佳拟合多项式的系数由矩阵 $C = S^{-1}T$ 给出。
为了使矩阵 $S$ 可逆，所需多项式的次数 $m$ 必须小于数据点的数量 $n$。如果 $m = n - 1$，则可以选择系数以获得*精确*拟合：对每个 $i$ 有 $P(x_k) = y_k$。在这种情况下，误差项

$$\sum_{i=1}^{n} [P(x_i) - y_i]^2 = \sum_{i=1}^{n} [c_0 + c_1 x_i + c_2 x_i^2 \cdots + c_{n-1} x_i^{n-1} - y_i]^2$$

为零，这意味着和中的每一项都为零。此条件导出方程组

$$\begin{bmatrix} 1 & x_1 & x_1^2 & \cdots & x_1^{n-1} \\ 1 & x_2 & x_2^2 & \cdots & x_2^{n-1} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & x_n^2 & \cdots & x_n^{n-1} \end{bmatrix} \begin{bmatrix} c_0 \\ c_1 \\ \vdots \\ c_{n-1} \end{bmatrix} = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{bmatrix} \quad (10.5)$$

因此 $C = V^{-1}Y$，其中 $V$ 是 (10.5) 中左侧的 $n \times n$ 矩阵，称为 *Vandermonde 矩阵*。由于 $x_i$ 互不相同，逆矩阵存在。事实上，使用行列式的行性质（将在下一章中介绍），可以很容易地证明 $V$ 的行列式，即所谓的 *Vandermonde 行列式*，为

$$\prod_{1 \le i < j \le n} (x_j - x_i),$$

由于 $x_j - x_i$ 对于 $i \ne j$ 不为零，因此该行列式不为零。

函数 `poly_fit(data,m)` 接受有序对字符串形式的数据，并返回 $m$ 次最佳拟合多项式。该函数的示例运行为固定的数据点集生成了不同次数的最佳拟合多项式。如前所述，如果 $m = n - 1$，则会得到一个给出精确拟合的多项式。事实上，在这种情况下，会得到 Lagrange 插值多项式，如示例运行所示。

```
def poly_fit(data,m):
    # requires m < len(data)
    # get exact fit when m = len(data)-1
    data = data2list(data)
    if len(data) <= m:
        return
    s_mat = S_mat(m,data)
    t_mat = T_mat(m,data)
    s_mat_inv = invert_mat(s_mat)
    C = mult_mat(s_mat_inv,t_mat)    # C = s_mat^(-1)*t_mat
    flist = tl.flatten_double_list(C)
    flist = flist[::-1]               # reverse flist
    pa.var = 'x'
    return pa.flist2pol(flist)         # convert list to pol
```

```
----------------------------- 示例运行 -----------------------------

输入：
data = '(1,3),(2,1.1),(3,5),(4,4.2),(5,9),(6,8.1)'
print('degree 1 ',poly_fit(data,1),'\n')
print('degree 2 ',poly_fit(data,2),'\n')
print('degree 3 ',poly_fit(data,3),'\n')
```

print('degree 4 ',poly_fit(data,4),'\n')
print('degree 5 ',poly_fit(data,5),'\n')
print('lagrange ',pa.lagrange_interp(data),'\n')
print('degree 6 ',poly_fit(data,6))

输出：
degree 1    (242/175)x+17/75

degree 2    (43/280)x^2+(431/1400)x+83/50

degree 3    (-133/540)x^3+(863/315)x^2+(-28349/3780)x+118/15

degree 4    (-1/60)x^4+(-7/540)x^3+(293/180)x^2+(-20537/3780)x+20/3

degree 5    (-53/150)x^5+(37/6)x^4+(-809/20)x^3+(3697/30)x^2+ (-50999/300)x+422/5

lagrange    (-53/150)x^5+(37/6)x^4+(-809/20)x^3+(3697/30)x^2+ (-50999/300)x+422/5

函数 `comparisons(pols,data,p)` 接收一个由 `poly_fit(data,m)` 生成的多项式列表 `pols`，并为每个 $m < n$ 的值打印一个表格，显示数据值 $(x_k, y_k)$ 和多项式值

$z_k = P(x_k), \quad k = 1, 2, \ldots, n, \quad P \text{ 在 pols 中。}$

它还计算使用 $z_k$ 近似 $x_k$ 时的最小二乘误差。为便于比较，使用 $p$ 位小数而非分数。示例运行使用了前一个示例运行中的多项式和数据。

```python
def comparisons(pols,data,p):
    data = pa.data2lists(data)
    for m in range(1,len(pols)):    # 遍历 pols 列表
        table = []
        pol = pols[m]
        error = '0'                  # 初始化
        for k in range(len(data)):   # 遍历数据点
            xk = data[k][0]; yk = data[k][1]
            xk = ar.main(xk)[0]      # 将 x,y 数据转换为分数
            yk = ar.main(yk)[0]
            zk = ar.evaluate(pol,xk,p)[0]  # pol 在 x 数据处的值
            diff_squared = '((' + zk + ')-(' + yk + '))^2'
            error = ar.main(error + '+' + diff_squared)[0]
            yk = ar.decimal_approx(yk,p)[0]  # y 数据的近似值
            zk = ar.decimal_approx(zk,p)[0]
            table.append([' ',xk,yk,zk, ' '])
        error = ar.decimal_approx(error,p)[0]
        header = ['m = '+str(m), 'xk','yk','zk','error = '+ error]
        table = [header] + table
        tl.format_print(table, 4, 'right'); print('\n')
```

----------------------------- 示例运行 -----------------------------

输入：
```python
pols = [pol1,pol2,pol3,pol4,pol5]       # 在前一次运行中生成
comparisons(pols,data,4)                  # 四位小数
```

-----------------------------------------------------------------------

输出：

m = 1  xk  yk      zk      error = 11.9681
1      3   1.6095
2      1.1 2.9923
3      5   4.3752
4      4.2 5.758
5      9   7.1409
6      8.1 8.5238

m = 2  xk  yk      zk      error = 11.0877
1      3   2.1214
2      1.1 2.89
3      5   3.9657
4      4.2 5.3485
5      9   7.0385
6      8.1 9.0357

m = 3  xk  yk      zk      error = 7.1568
1      3   2.8603
2      1.1 1.8555
3      5   3.3746
4      4.2 5.9396
5      9   8.073
6      8.1 8.2968

m = 4  xk  yk      zk      error = 7.1339
1      3   2.8317
2      1.1 1.9412
3      5   3.3174
4      4.2 5.8825
5      9   8.1587
6      8.1 8.2682

m = 5  xk  yk      zk      error = 0
1      3   3
2      1.1 1.1
3      5   5
4      4.2 4.2
5      9   9
6      8.1 8.1

在本节的剩余部分，我们将构建 `poly_fit` 所需的支持函数。函数 `S` 和 `T` 计算和 $S_k$ 和 $T_k$。数据输入方式与模块 `lagrange_interp.py` 中相同，并通过 `data2lists` 转换。

```python
def S(k,data):                    # 返回 S_k
    s_sum = '0'
    for j in range(len(data)):
        x = data[j][0]
        power = x + '^' + str(k)
        s_sum = ar.main(s_sum + '+' + power)[0]
    return s_sum

def T(k,data):                    # 返回 T_k
    t_sum = '0'
    for j in range(len(data)):
        x = data[j][0]; y = data[j][1]
        power_prod = '('+ x + '^'+ str(k)+ ')*('+ y + ')'
        t_sum = ar.main(t_sum + '+' + power_prod)[0]
    return t_sum
```

以下函数分别返回矩阵 $S$ 和 $T$。

```python
def S_mat(m,data):                # 返回 S_k 条目的矩阵
    s_mat = []
    for i in range(m+1):
        row = []
        for j in range(m+1):
            row.append(S(i+j,data))
        s_mat.append(row)
    return s_mat

def T_mat(m,data):                # 返回 T_k 条目的列矩阵
    t_mat = []
    for k in range(m+1):
        t_mat.append([T(k,data)])
    return t_mat
```

### 10.8 初等矩阵

一个*初等矩阵*是可以通过对单位矩阵进行一次行变换得到的矩阵。它们的重要性在于，对矩阵 $A$ 进行行变换可以通过左乘一个由对单位矩阵执行该操作所产生的初等矩阵来实现。

以下示例说明了这一点。前三个矩阵是对单位矩阵 $I$ 应用行变换的结果：

$I_{r1 \leftrightarrow r3} = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 0 \end{bmatrix}, I_{(5)r2} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 1 \end{bmatrix}, I_{(7)r1+r2} = \begin{bmatrix} 1 & 0 & 0 \\ 7 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}.$

如果我们令

$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}$

那么我们可以通过左乘上述初等矩阵来对 $A$ 进行相同的行变换：

$I_{r1 \leftrightarrow r3} A = \begin{bmatrix} 5 & 6 \\ 1 & 2 \\ 3 & 4 \end{bmatrix} = A_{r1 \leftrightarrow r3}, \quad I_{(5)r2} A = \begin{bmatrix} 1 & 2 \\ 15 & 20 \\ 5 & 6 \end{bmatrix} = A_{(5)r2},$

$I_{(7)r1+r2} A = \begin{bmatrix} 1 & 2 \\ 10 & 18 \\ 5 & 6 \end{bmatrix} = A_{(7)r1+r2}.$

一般来说，对于任何矩阵 $A$，都存在一个初等矩阵序列 $E_1, E_2, \ldots, E_n$，使得乘积 $E_1 E_2 \cdots E_n A$ 是 $A$ 的简化行阶梯形。

以下函数使用 `row_echelon(A)` 的 `ops` 输出来生成初等矩阵。示例运行说明了上述性质。

```python
def elementary_matrices(A):
    # 返回初等矩阵列表及其乘积
    nrows = len(A)
    I = makeid(nrows)          # ops 应用于单位矩阵
    B, ops = ls.row_echelon(A) # 阶梯形矩阵和操作
    E = []                     # 初等矩阵列表
    Eprod = I                  # 初始化
    n = 1                      # 标签编号
    for op in ops:
        C = ls.row_op_calc(op,I) # 在 I 上执行 op
        print('      E'+ str(n)); n+=1 # 标签
        tl.format_print(C,2,'right') # 打印初等矩阵 C
        print('\n')
        E.append(C)             # 保存 C
        Eprod = mult_mat(C,Eprod) # 更新乘积
    return E, Eprod             # 初等矩阵及其乘积
```

---------------------------------------- 示例运行 ----------------------------------------

输入：

```python
A = tl.string2table('-2,0,3;0,5,6;7,8,0')
E,Eprod = elementary_matrices(A)          # 运行程序
print('        Eprod')
tl.format_print(Eprod,2,'right')
print('\n')
print('  Eprod*A')                    # Eprod*A 是阶梯形 I
tl.format_print(mult_mat(Eprod,A),2,'right')
```

----------------------------------------

输出：

| | E1 | E2 | E3 | E4 | E5 |
|---|---|---|---|---|---|
| -1/2 0 0 | 1 0 0 | 1 0 0 | 1 0 0 | 1 0 0 | 1 0 0 |
| 0 1 0 | 0 1 0 | 0 1/5 0 | 0 1 0 | 0 1 0 | 0 1 0 |
| 0 0 1 | -7 0 1 | 0 0 1 | 0 -8 1 | 0 0 10/9 | |
| | | | | | |
| | E6 | E7 | Eprod | Eprod*A | |
| 1 0 3/2 | 1 0 0 | 16/3 -8/3 5/3 | 1 0 0 | |
| 0 1 0 | 0 1 -6/5 | -14/3 7/3 -4/3 | 0 1 0 | |
| 0 0 1 | 0 0 1 | 35/9 -16/9 10/9 | 0 0 1 | |

----------------------------------------

## 向量

一个有序的数列表 $v = [a_1, a_2, \dots, a_n]$（在当前上下文中也称为*标量*）被称为一个*$n$ 维向量*。数 $a_k$ 被称为向量的*分量*。我们将这个数学列表与相应的 Python 列表等同起来。特别地，我们可以将 $v$ 的分量写为 `v[0]`, `v[1]`, ..., `v[n]`。如果对于所有 $k$ 都有 `u[k] = v[k]`，则称两个 $n$ 维向量 $u, v$ 是*相等*的。分量全为零的向量称为*零向量*。为了编码方便，向量的分量被视为高斯有理数。

在本章中，我们描述向量的一些基本性质，并开发实现相关计算过程的函数。本章重点讨论矩阵行的线性无关性概念，以及矩阵的值域和核。本章的函数构成了模块 `Vectors.py`，其头部如下：

```python
------------------------- Vectors.py -------------------------
import LinSolve as ls
import Arithmetic as ar
import MultiAlg as mu
import MatAlg as mat
import Tools as tl
---------------------------------------------------------------
```

### 11.1 线性组合

向量可以像矩阵一样进行加法、减法和标量乘法，即逐元素进行：

$$z[a_1, a_2, \dots, a_n] = [za_1, za_2, \dots, za_n]$$
$$[a_1, a_2, \dots, a_n] \pm [b_1, b_2, \dots, b_n] = [a_1 \pm b_1, a_2 \pm b_2, \dots, a_n \pm b_n].$$

两个以上向量的和可以类似地定义。以下是实现这些运算的函数。

```python
def scalar_mult_vec(z,v):
    u = []
    for i in range(len(v)):
        prod = '(' + z + ')(' + v[i] + ')'
        u.append(ar.main(prod)[0])
    return u

def add_vec(u,v):
    vecsum = []
    for i in range(len(u)):
        s = u[i] + '+' + '(' + v[i] + ')'
        vecsum.append(ar.main(s)[0])
    return vecsum

def add_vecs(vecs):          # add a list vecs of vectors
    vecsum = vecs[0]
    for i in range(1,len(vecs)):
        vecsum = add_vec(vecsum,vecs[i])
    return vecsum

def subt_vec(u,v):
    w = scalar_mult_vec('(-1)',v)
    return add_vec(u,w)
```

向量的*线性组合*是向量的*标量倍数*之和。例如，向量

$$(5.7)[1, 2, 3] - [4, 5, 6] + (3/2 + i)[7, 8, 9]$$

是 $[1, 2, 3]$、$[4, 5, 6]$、$[7, 8, 9]$ 的线性组合。标量 $5.7$、$-1$（隐含）和 $3/2 + i$ 被称为该线性组合的*系数*。通过应用向量运算，可以将该线性组合化简为单个向量

$$[87/10 + 7i, 72/5 + 8i, 201/10 + 9i].$$

函数 `reduce_lincomb` 执行此操作。它接受一个系数列表和一个向量列表，并返回化简后的线性组合。

```python
def reduce_lincomb(coeffs,vectors):
    lincomb = []
    for i in range(len(coeffs)):        # multiply coeff by vector
        c = coeffs[i]; v = vectors[i]
        lincomb.append(scalar_mult_vec(c,v))
    return add_vecs(lincomb)
```

```
----------------------------- 示例运行 -----------------------------
输入：
coeffs = '5.7, -1 ,3/3+i'.split(',')
vectors = tl.string2table('1,2,3; 4,5,6; 7,8,9')
print(reduce_lincomb(coeffs,vectors))
-----------------------------------------------------------------------
输出：
['87/10+7i', '72/5+8i', '201/10+9i']
-----------------------------------------------------------------------
```

### 11.2 线性无关

一组 n 维向量被称为*线性相关*，如果其中至少一个向量可以表示为其他向量的线性组合；否则，这些向量被称为*线性无关*。例如，向量

[1, 2, 3], [4, 5, 6], [7, 8, 9] (11.1)

是线性相关的，因为

[7, 8, 9] = 2[4, 5, 6] - [1, 2, 3].

注意，可以将此方程写为

x₁[1, 2, 3] + x₂[4, 5, 6] + x₃[7, 8, 9] = [0, 0, 0],

其中 x₁ = x₃ = 1 且 x₂ = -2。我们将这种形式的方程称为向量之间的*依赖关系*。如果应用向量运算，我们可以进一步将其写为

[x₁ + 4x₂ + 7x₃, 2x₁ + 5x₂ + 8x₃, 3x₁ + 6x₂ + 9x₃] = [0, 0, 0]

令这些向量的分量相等，我们得到方程组

$$x_1 + 4x_2 + 7x_3 = 0$$
$$2x_1 + 5x_2 + 8x_3 = 0$$
$$3x_1 + 6x_2 + 9x_3 = 0$$
(11.2)

因此，(11.1) 中向量的线性相关性等价于方程组 (11.2) 存在非平凡解（即不全为零的解）。

同样的分析通常适用：$m$ 个向量

$[a_{11}, a_{12}, \dots, a_{1n}], [a_{21}, a_{22}, \dots, a_{2n}], \dots, [a_{m1}, a_{m2}, \dots, a_{mn}]$
(11.3)

是线性相关的，如果 $m$ 乘 $n$ 的方程组

$$a_{11}x_1 + a_{21}x_2 + \dots + a_{m1}x_m = 0$$
$$a_{12}x_1 + a_{22}x_2 + \dots + a_{m2}x_m = 0$$
$$\vdots$$
$$a_{1n}x_1 + a_{2n}x_2 + \dots + a_{mn}x_m = 0$$
(11.4)

有非平凡解。注意，系数矩阵的列就是原始向量。该方程组的增广矩阵 $B$ 可以通过以下方式获得：用 (11.3) 中的向量作为行构成矩阵 $A$，附加一行零，然后取结果的转置：

$$B = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \\ 0 & 0 & \cdots & 0 \end{bmatrix}^t = \begin{bmatrix} a_{11} & a_{21} & \cdots & a_{m1} & 0 \\ a_{12} & a_{22} & \cdots & a_{m2} & 0 \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ a_{1n} & a_{2n} & \cdots & a_{mn} & 0 \end{bmatrix}$$

矩阵的*行秩*是线性无关行（视为向量）的最大数量。下面的函数 `get_lin_ind_rows` 返回矩阵的一个最大线性无关行集，从而确定其行秩。为了理解该函数的工作原理，考虑矩阵

$$A = \begin{bmatrix} 1 & 2 & 3 & 4 & 5 \\ 6 & 7 & 8 & 9 & 10 \\ 11 & 12 & 13 & 14 & 15 \\ 16 & 17 & 18 & 19 & 20 \end{bmatrix}.$$
(11.5)

第一步是确定矩阵的第一行是否依赖于其余行。因此，我们尝试求解由方程描述的方程组

$[1, 2, 3, 4, 5] = x_1[6, 7, 8, 9, 10] + x_2[11, 12, 13, 14, 15] + x_3[16, 17, 18, 19, 20]$

即，

$$6x_1 + 11x_2 + 16x_3 = 1$$
$$7x_1 + 12x_2 + 17x_3 = 2$$
$$8x_1 + 13x_2 + 18x_3 = 3$$
$$9x_1 + 14x_2 + 19x_3 = 4$$
$$10x_1 + 15x_2 + 20x_3 = 5$$

该方程组的增广矩阵是

$$\text{augmat} = \begin{bmatrix} 6 & 7 & 8 & 9 & 10 \\ 11 & 12 & 13 & 14 & 15 \\ 16 & 17 & 18 & 19 & 20 \\ 1 & 2 & 3 & 4 & 5 \end{bmatrix}^t = \begin{bmatrix} 6 & 11 & 16 & 1 \\ 7 & 12 & 17 & 2 \\ 8 & 13 & 18 & 3 \\ 9 & 14 & 19 & 4 \\ 10 & 15 & 20 & 5 \end{bmatrix}.$$

使用 `linsolve` 可以确定存在解 $x_1, x_2, x_3$，这表明 $[1, 2, 3, 4, 5]$ 依赖于其余行。下一步是确定 $A$ 的第二行 $[6, 7, 8, 9, 10]$ 是否依赖于 $[11, 12, 13, 14, 15]$ 和 $[16, 17, 18, 19, 20]$。因此，我们需要对以下方程执行相同的过程

$$[6, 7, 8, 9, 10] = x_1[11, 12, 13, 14, 15] + x_2[16, 17, 18, 19, 20].$$

程序确定存在解 $x_1, x_2$，这表明 $[6, 7, 8, 9, 10]$ 依赖于行 $[11, 12, 13, 14, 15]$ 和 $[16, 17, 18, 19, 20]$。最后一步是对以下方程执行该过程

$$[11, 12, 13, 14, 15] = x_1[16, 17, 18, 19, 20].$$

这次程序确定不存在解。（也可以直接看出这一点。）我们得出结论，向量 $[11, 12, 13, 14, 15]$ 和 $[16, 17, 18, 19, 20]$ 是线性无关的，而向量 $[1, 2, 3, 4, 5]$ 和 $[6, 7, 8, 9, 10]$ 是它们的线性组合。然后函数返回前一对向量。以下是代码：

```python
def get_lin_ind_rows(A):
    B = tl.copylist(A)                    # don't change matrix A
    while True:
        C = B[1:]+ [B[0]]                  # put first row on bottom
        augmat = ls.transpose(C)
        solution_list = ls.linsolve([],augmat,'c',False)
        if solution_list == []:            # no solution
            return B # return linearly independent vectors as matrix
        B = B[1:]      # otherwise remove top row and proceed again
```

应该提到的是，矩阵的线性无关行集不是唯一的。例如，可以从最后一行开始向上执行上述过程。

下面的函数 `print_dependency_relation(A,LI)` 接受一个以矩阵 A 形式表示的行列表和一个线性无关行子列表 LI，并返回 A 中每个不在 LI 中的行的依赖关系。对于我们的示例，函数求解由以下方程导出的每个方程组以求得 $x_1$ 和 $x_2$

$[1, 2, 3, 4, 5] = x_1[11, 12, 13, 14, 15] + x_2[16, 17, 18, 19, 20]$
$[6, 7, 8, 9, 10] = x_1[11, 12, 13, 14, 15] + x_2[16, 17, 18, 19, 20]$

并返回这些依赖关系，从而将左侧的向量用右侧的线性无关向量表示。

```python
def print_dependency_relation(A,LI):
    for row in A:    # run through the rows of A that are not in LI
        if row in LI: continue
        B = LI+[row]            # put row at bottom of LI
        augmat = ls.transpose(B)
        sol = ls.linsolve([],augmat,'x',False)
        print(row,'=')
        for i in range(len(sol)):
            coeff = sol[i].split('=')[1]
            if i < len(sol)-1:
                print('    ('+ coeff +')', LI[i],'+')
            else:
                print('    ('+ coeff +')', LI[i])
        print('\n')
```

```
---------------------------------- 示例运行 ----------------------------------
输入：
A = '1,2,3,4,5; 6,7,8,9,10; 11,12,13,14,15; 16,17,18,19,20'
A = tl.string2table(A)
LI = get_lin_ind_rows(A)
print(LI,'\n')
print_dependency_relation(A,LI)
---------------------------------- 输出： ----------------------------------
['1', '2', '3', '4', '5'] = (3) ['11', '12', '13', '14', '15'] +
                            (-2) ['16', '17', '18', '19', '20']
['6', '7', '8', '9', '10'] = (2) ['11', '12', '13', '14', '15'] +
                            (-1) ['16', '17', '18', '19', '20']
--------------------------------------------------------------------------------
```

### 11.3 矩阵的值域

令 $V_n$ 表示所有分量为高斯有理数的 $n$ 维向量的集合。$V_n$ 的一个非空子集 $V$ 被称为一个*向量空间*，如果 $V$ 中成员的和与标量倍仍然是 $V$ 的成员，即 $V$ 对线性组合的形成是封闭的。显然，$V_n$ 本身就是一个向量空间。一个向量空间 $V$ 被称为由向量 $v_1, v_2, \ldots, v_p$ *张成*，如果它由这些向量的所有线性组合构成。在这种情况下，我们称 $V$ 是 $v_1, v_2, \ldots, v_p$ 的*张成空间*，并写作 $V = \text{vspan}\{v_1, v_2, \ldots, v_p\}$。例如，$[1, 2, 3], [4, 5, 6], [7, 8, 6]$ 的张成空间由线性组合

$x_1[1, 2, 3] + x_2[4, 5, 6] + x_3[7, 8, 6]$

构成。

一个张成 $V$ 的线性无关向量组被称为 $V$ 的一个*基*。可以证明，每个向量空间都有一个基，并且任意两个基具有相同数量的向量。这个数量被称为向量空间的*维数*。

与一个 $m \times n$ 矩阵 $A$ 相关联的有两个特殊的向量空间：值域和核。我们在本节讨论前者，在下一节讨论后者。为了描述它们，我们使用符号 $Ax$，其中 $x = [x_1, x_2, \ldots, x_n]$，表示将 $A$ 乘以 $x$ 的转置所得到的列向量的转置。因此，如果

$A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$ 且 $x = [x_1, x_2, x_3]$，

那么 $Ax$ 是

$\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} x_1 + 2x_2 + 3x_3 \\ 4x_1 + 5x_2 + 6x_3 \\ 7x_1 + 8x_2 + 9x_3 \end{bmatrix}$

的转置，即，

$Ax = [x_1 + 2x_2 + 3x_3, 4x_1 + 5x_2 + 6x_3, 7x_1 + 8x_2 + 9x_3]$。(11.6)

一个 $m \times n$ 矩阵 $A$ 的*值域 $R$* 由所有形如 $Ax$ 的 $m$ 维向量构成，其中 $x$ 是任意 $n$ 维向量。根据矩阵乘法、向量加法和标量乘法的性质，$R$ 是一个向量空间。此外，由于每个向量 $x$ 都是 $n$ 维向量 $[1, 0, 0, \ldots, 0], [0, 1, 0, \ldots, 0], \ldots, [0, 0, \ldots, 1]$ 的线性组合，因此每个向量 $Ax$ 都是向量

$A[1, 0, 0, \ldots, 0], A[0, 1, 0, \ldots, 0], \ldots, A[0, 0, \ldots, 1]$

的线性组合。这些向量就是 $A$ 的列。因此，我们可以通过将上一节的函数 `get_lin_ind_rows` 应用于 $A$ 的转置来找到值域 $R$ 的一个基：

```python
def range_basis(A):
    At = ls.transpose(A)
    return get_lin_ind_rows(At)
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = '1,2,3,4,5; 6,7,8,9,10; 11,12,13,14,15; 16,17,18,19,20'
A = tl.string2table(A)
print(range_basis(A))
print(LI)
------------------------------------------------------------------------
输出：
[['4', '9', '14', '19'], ['5', '10', '15', '20']]
------------------------------------------------------------------------
```

### 11.4 矩阵的核

矩阵 $A$ 的*核*是所有满足 $Ax$ 为零向量的 $n$ 维向量 $x$ 的集合 $K$。矩阵乘法、向量加法和标量乘法的性质表明 $K$ 是一个向量空间。为 $K$ 找到一个基意味着从方程 $Ax = 0$ 的解 $x$ 中提取一个最大的线性无关组。我们用矩阵

$$A = \begin{bmatrix} 1 & 2 & 3 & 4 & 5 \\ 6 & 7 & 8 & 9 & 10 \\ 11 & 12 & 13 & 14 & 15 \end{bmatrix},$$

来说明这个方法，其中 $K$ 是以下方程组所有解的集合

$$\begin{bmatrix} 1 & 2 & 3 & 4 & 5 \\ 6 & 7 & 8 & 9 & 10 \\ 11 & 12 & 13 & 14 & 15 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}.$$

该方程组的增广矩阵为

$$\begin{bmatrix} 1 & 2 & 3 & 4 & 5 & 0 \\ 6 & 7 & 8 & 9 & 10 & 0 \\ 11 & 12 & 13 & 14 & 15 & 0 \end{bmatrix}$$

由 `linsolve` 给出的方程组的解是

```
['x1=3x5+2x4+x3', 'x2=-4x5-3x4-2x3', 'x3', 'x4', 'x5']
```

这里，x1, x2 是因变量，x3, x4, x5 是自由变量。因此 K 由所有形如以下形式的向量构成

['x3+2x4+3x5', '-2x3-3x4-4x5', 'x3', 'x4', 'x5'].

我们可以通过首先设置 x3=1, x4=0, x5=0，然后设置 x3=0, x4=1, x5=0，最后设置 x3=0, x4=0, x5=1 来得到 K 的一个基。这会产生向量

[1, -2, 1, 0, 0], [2, -3, 0, 1, 0], [3, -4, 0, 0, 1]，

它们构成一个基。这是因为“部分”向量 [1, 0, 0], [0, 1, 0], [0, 0, 1] 的线性无关性赋予了完整向量线性无关性。

以下代码实现了这个过程。它接受 `linsolve` 给出的解，检测第一个自由变量的位置，移除因变量及其等号，并按照上述描述将自变量替换为 1 和 0。

```python
def kernel_basis(A):
    zero_row = tl.zero_list(len(A[0]))
    At = ls.transpose(A)
    augmat = ls.transpose(At + [zero_row])
    sol_vec = ls.linsolve([],augmat,'x',False)
    free_vars = []
    for v in sol_vec:                    # 获取自由变量
        for j in range(1,len(sol_vec)+1):
            var = 'x'+ str(j)
            if v == var:
                free_vars = free_vars + [v]
    basis = []
    sol_string  = ','.join(sol_vec)  # 压缩为字符串以便处理
    for v in free_vars:              # 遍历自由变量
        s = sol_string
        s = s.replace(v,'(1)')            # 替换为 1
        for w in free_vars:      # 将其他自由变量替换为 0
            if w != v:
                s = s.replace(w,'(0)')
        s = s.split(',')            # 转换为向量
        basis = basis+[s]
    for k in range(len(basis)):      # 简化基的成员
        for j in range(len(basis[k])):
            if '=' in basis[k][j]:
                right_side = basis[k][j].split('=')[1]
                basis[k][j] = ar.main(right_side)[0]
            else:
                basis[k][j] = ar.main(basis[k][j])[0]
    return basis
```

```
----------------------------------- 示例运行 -----------------------------------

输入：
A = '1,2,3,4,5,6,7; 8,9,10,11,12,13,14; 15,16,17,18,19,20,21;\n    22,23,24,25,26,27,28'
A = tl.string2table(A3)
KB = kernel_basis(A)
tl.format_print(KB,2,'right')          # 打印基向量
print('\n')

# 检查对于 KB 中的所有 u，Au 是否为零列表
for u in KB:
    print(mult_mat_vec(A,u))

-----------------------------------

输出：
1  -2   1   0   0   0   0          # 基向量
2  -3   0   1   0   0   0
3  -4   0   0   1   0   0
4  -5   0   0   0   1   0
5  -6   0   0   0   0   1

['0', '0', '0', '0']              # Au = 零列表
['0', '0', '0', '0']
['0', '0', '0', '0']
['0', '0', '0', '0']
['0', '0', '0', '0']

-----------------------------------
```

## 12 行列式

一个方阵 $A$ 的行列式是从 $A$ 的元素计算出的一个特定数值。在本章中，我们描述并用 Python 实现了几种求该数值的方法，并给出了一些性质和应用。该模块以导入语句开头

```python
-----------------------------Determinants.py -----------------------------
import Tools as tl
import Arithmetic as ar
import LinSolve as ls
import MatAlg as mat
import Vectors as vec
import PolyAlg as pa
import MultiAlg as mu
---------------------------------------------------------------------------
```

### 12.1 置换

行列式的标准定义需要置换和奇偶性的概念。一个符号集合的*置换*是这些符号的一种排列。为简单起见，我们将始终取符号为某个整数 $1, 2, \dots, n$，称为置换的*长度*。我们用一个列表表示一个置换，用这些列表的列表表示置换的集合。例如，长度为三的置换列表是

```
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

$n$ 个符号的排列数为 $n!$，因为选择排列的第一个符号有 $n$ 种方式，对于每一种方式，选择第二个符号有 $n - 1$ 种方式，因此选择前两个符号共有 $n(n - 1)$ 种方式，依此类推。

函数 `permutations(n)` 返回长度为 $n$ 的排列列表。它首先创建一个由单个数字列表组成的列表，然后将一个不同的第二个数字附加到每个单数字列表中，形成一个由双数字列表组成的列表，依此类推。这个过程持续进行，直到获得所需的排列列表。在代码中，我们包含了打印语句来阐明这个过程。

```python
def permutations(n):                     # generates length n perms
    perms = [[k] for k in range(1,n+1)]  # first list (singles)
    perm_lists = [perms]                 # put in list of perms
    print(perms)                         # first step
    for i in range(1,n):                 # generate higher order lists
        previous_perms = perm_lists[i-1]
        new_perms = []
        for j in range(1,n+1):           # attach symbols to previous perms
            for k in range(len(previous_perms)):
                if j not in previous_perms[k]:
                    new_perms.append([j]+previous_perms[k])
        perm_lists.append(new_perms)     # next higher length perm
        print(new_perms)                 # print newest perm list
    return perm_lists[len(perm_lists)-1] # last: the desired list
```

```
----------------------------- 示例运行 -----------------------------
输入：
permutations(3)
-----------------------------------------------------------------------
输出：
[[1], [2], [3]]
[[1, 2], [1, 3], [2, 1], [2, 3], [3, 1], [3, 2]]
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
-----------------------------------------------------------------------
```

如果一个排列 $p$ 中满足 $i < j$ 且 $p[i] > p[j]$ 的数对 $i, j$ 的数量为奇数，则称该排列为*奇排列*；若为偶数，则称为*偶排列*。排列的*符号*在排列为奇排列时为 $-1$，在排列为偶排列时为 $+1$。以下函数通过计算“乱序”对的数量来返回排列的符号。

```python
def permutation_sign(p):
    L = len(p)
    parity = 0
    for i in range(L):
        for j in range(i+1,L):
            if p[j]  < p[i]:
                parity += 1              # i < j, p[j] < p[i]
    return (-1)**parity
```

```
----------------------------- 示例运行 -----------------------------
输入：
p = [3,0,2,4,1]
q = [3,0,2,1,4]
print(permutation_sign(p),',', permutation_sign(q))
-----------------------------------------------------------------------
输出：
-1,1
-----------------------------------------------------------------------
```

### 12.2 行列式的莱布尼茨公式

设 $A$ 是一个 $n$ 阶矩阵，例如

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{bmatrix}.$$

$A$ 的*行列式*，记作 $|A|$ 或 $\det(A)$，定义为所有形如 $s(p)a_{1p[1]}a_{2p[2]}\dots, a_{np[n]}$ 的项之和，其中 $p$ 取遍下标 $1, 2, \dots, n$ 的所有排列，$s(p)$ 是 $p$ 的符号。我们将其明确写为

$$\begin{vmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \cdots & a_{nn} \end{vmatrix} = \sum_{p \in P} s(p)a_{1p[1]}a_{1p[2]}\dots, a_{np[n]},$$

其中 $P$ 表示 $1, 2, \dots, n$ 的所有排列的集合。这是一个使用莱布尼茨公式计算方阵 $A$ 行列式的函数。通常，我们假设矩阵元素为高斯有理数。

```python
def det_leibnitz(A):
    n = len(A[0])    # determinant size
    perms = permutations(n)
    d = '0'
    for p in perms:
        d = ar.main(d + '+(' + perm_term(A,p) + ')')[0]
    return d
```

### 12.3 行列式的拉普拉斯展开

拉普拉斯计算行列式的方法是递归的，因为它依赖于更小尺寸矩阵的行列式，最终归结到 $n = 2$ 的情况：

$$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc. \tag{12.1}$$

对于 $n > 2$，可以通过沿任意行或列展开来求值。我们以 $n = 3$ 时沿第一行展开为例进行说明：

$$\begin{vmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{vmatrix} = a_{11} \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} - a_{12} \begin{vmatrix} a_{21} & a_{23} \\ a_{31} & a_{33} \end{vmatrix} + a_{13} \begin{vmatrix} a_{21} & a_{22} \\ a_{31} & a_{32} \end{vmatrix}.$$

展开式中的项是第一行的元素，符号交替，乘以二阶行列式。这些二阶行列式是通过从原矩阵中删除第一行，然后依次删除第一行元素所在的列得到的。以下是一个例子：

$$\begin{vmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{vmatrix} = 1 \cdot \begin{vmatrix} 5 & 6 \\ 8 & 9 \end{vmatrix} - 2 \cdot \begin{vmatrix} 4 & 6 \\ 7 & 9 \end{vmatrix} + 3 \cdot \begin{vmatrix} 4 & 5 \\ 7 & 8 \end{vmatrix} = -3 - 2(-6) + 3(-3) = 0.$$

任何行都可以用于展开。列展开也可以使用。一般规则是将元素 $a_{ij}$ 乘以 $(-1)^{i+j}$ 再乘以删除第 $i$ 行和第 $j$ 列后得到的行列式。在计算行列式时，通常选择零最多的行或列，以最小化乘法次数。我们用以下例子进行说明，沿第一列计算。

$$\begin{vmatrix} 1 & 2 & 3 & 4 \\ 0 & 5 & 6 & 7 \\ 0 & 0 & 8 & 9 \\ 0 & 0 & 0 & 10 \end{vmatrix} = 1 \cdot \begin{vmatrix} 5 & 6 & 7 \\ 0 & 8 & 9 \\ 0 & 0 & 10 \end{vmatrix} = 1 \cdot 5 \cdot \begin{vmatrix} 8 & 9 \\ 0 & 10 \end{vmatrix} = 1 \cdot 5 \cdot 8 \cdot 10 = 400.$$

计算中涉及的矩阵被称为*上三角矩阵*，其主对角线下方元素为零。上述计算表明，此类矩阵的行列式就是主对角线上元素的乘积。

这是一个使用矩阵第一行来计算行列式的递归函数。

```python
def det_laplace(A):
    n = len(A)
    if n == 2:  # base case
        return ar.main( '('+ A[0][0] + ')(' + A[1][1] +')- \n                       ('+ A[1][0] + ')(' + A[0][1] +')')[0]
    d = '0'
    for k in range(n):
        B = remove_row_col(A,0,k)
        sign = str((-1)**k)
        d = ar.main(d + '+(' + sign + ')(' + A[0][k] + ') \n                (' + det_laplace(B) + ')')[0]
    return d
```

```python
def remove_row_col(A,r,c):
    # returns A with row r and column c deleted
    n = len(A) # size of determinant
    B = []; C = []; D = []
    for k in range(n):           # append all rows except r
        if k != r:
            B.append(A[k])
    C = ls.transpose(B)
    for k in range(n):           # append all rows except c
        if k != c:
            D.append(C[k])
    return ls.transpose(D)
```

以下版本的 det_laplace 允许字母作为行列式元素。这些字母可以在应用中作为参数或变量。这是通过将上述代码中的 ar.main 替换为 mu.main 得到的。该函数在后续计算矩阵的特征多项式时将很有用。

```python
def det_params(A):
    n = len(A)
    if n == 2:
        return mu.main( '(' + A[0][0] + ')(' + A[1][1] + ')- \n                        ((' + A[1][0] + ')(' + A[0][1] + ')')[0]
    d = '0'
    for k in range(n):
        B = remove_row_col(A,0,k)
        sign = str((-1)**k)
        d = mu.main(d + '+(' + sign + ')(' + A[0][k] + ') \n                    (' + det_params(B) + ')')[0]
    return d
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = tl.string2table('1-x,1,2y;3,2-ax,-1;-1,2,3-xz')
print(det_params(A))
-----------------------------------------------------------------------
输出：
-ax^3z+ax^2z-2axy+2x^2z+3ax^2-3ax+xz+16y-8x
-----------------------------------------------------------------------
```

### 12.4 行列式的性质

以下性质在多种情境下都很有用，包括计算行列式。读者会注意到前三个性质与矩阵的行操作之间的联系。我们将在下一节中利用这种联系。

-   交换一对行（或列）会改变行列式的符号。
-   将一行或一列乘以标量 $k$，行列式也乘以 $k$。因此，行或列可以提取公因子。
-   将一行的倍数加到另一行上，行列式的值不变。
-   矩阵的行列式与其转置矩阵的行列式相同。
-   矩阵乘积的行列式等于各矩阵行列式的乘积。
-   矩阵逆的行列式等于该矩阵行列式的倒数。

下面是一个使用前三个性质计算行列式的例子。该方法类似于行阶梯形算法。

$$
\begin{vmatrix} 2 & 9 & 3 \\ 2 & 6 & 0 \\ 3 & 14 & -5 \end{vmatrix} \xrightarrow{\text{r1}<->\text{r2}} (-1) \begin{vmatrix} 2 & 6 & 0 \\ 2 & 9 & 3 \\ 3 & 14 & -5 \end{vmatrix} = (-2) \begin{vmatrix} 1 & 3 & 0 \\ 2 & 9 & 3 \\ 3 & 14 & -5 \end{vmatrix}
$$

$$
\xrightarrow{\substack{-2\text{r1}+\text{r2} \\ -3\text{r1}+\text{r3}}} (-2) \begin{vmatrix} 1 & 3 & 0 \\ 0 & 3 & 3 \\ 0 & 5 & -5 \end{vmatrix} = (-2) \cdot 3 \cdot 5 \begin{vmatrix} 1 & 3 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & -1 \end{vmatrix}
$$

$$
\xrightarrow{-1\text{r2}+\text{r3}} (-30) \begin{vmatrix} 1 & 3 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & -2 \end{vmatrix} = 60
$$

最后一步计算利用了前面提到的事实：上三角矩阵的行列式等于其主对角线上元素的乘积。

### 12.5 使用行阶梯形计算行列式

函数 `det_echelon(A)` 使用上一节的性质来计算 $A$ 的行列式。它通过运行 `ls.row_echelon(A)` 来实现，回顾一下，该函数不仅产生 $A$ 的行最简形 $R$，还产生行交换的次数 `switches`，以及在主元过程中，其倒数为类型2操作中标量乘数的矩阵元素的乘积 `prod`。由于 $R$ 是上三角矩阵，`det(R)` 是其对角元素的乘积。将 `det(R)` 乘以 `prod` 再乘以 $(-1)^{\text{switches}}$，就抵消了行操作对 $A$ 的影响，从而得到 `det(A)`。

```python
def det_echelon(A):
    n = len(A[0])          #size of determinant
    R = ls.row_echelon(A)[0]
    d = R[0][0]            # first diagonal entry
    for k in range(1,n):   # get product of diagonal entries
        d =  ar.main( '('+ d +')('+ R[k][k] +')')[0]
    s = str((-1)**ls.switches)
    p = ls.prod
    return ar.main('('+ d +')('+ s +')('+ p +')')[0]
```

使用阶梯形方法计算行列式远优于之前考虑的其他方法。例如，对矩阵

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_225_0.png)

使用 `det_echelon(A)` 几乎瞬间就能得到值 $-39916800$，而其他方法基本上会放弃（至少在作者的机器上是这样）。

### 12.6 克拉默法则

行列式提供了求解 $n \times n$ 线性方程组的另一种方法

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_225_1.png)

为了描述该方法，将方程组写成矩阵形式 $AX = B$，并令 $A_k$ 为将第 $k$ 列替换为列 $B$ 后得到的矩阵：

$$
A_k = \begin{bmatrix} a_{11} \cdots a_{1,k-1} & b_1 & a_{1,k+1} \cdots a_{1n} \\ a_{21} \cdots a_{2,k-1} & b_2 & a_{2,k+1} \cdots a_{2n} \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ a_{n1} \cdots a_{n,k-1} & b_n & a_{n,k+1} \cdots a_{nn} \end{bmatrix}.
$$

克拉默法则断言，如果 $\det(A) \neq 0$，则方程组 (12.2) 有唯一解 $(x_1, \ldots, x_n)$，其中 $x_k = |A_k|/|A|$。该方法很容易在 Python 中实现：

```python
def cramer_rule(A,B):
    S = []                                    # for solution list
    d = det_echelon(A)
    if d == '0': return []
    for k in range(len(A[0])):
        C = replace_col(A,B,k)        # replace column k of A with B
        c = det_echelon(C)
        ratio = ar.main('('+c+')'+'/'+'('+d+')')[0]        #  c/d
        print('x'+str(k+1)+'=',ratio)        # print equations
        S.append(ratio)
    return S

def replace_col(A,B,col):
    n = len(A) # size of determinant
    C = []
    At = ls.transpose(A)
    for k in range(n):
        if k < col:                    # keep column k of A
            C.append(At[k])
        if k == col:                    # replace column col with B
            C.append(B)
        if k > col and k < n:        # keep column k of A
            C.append(At[k])
    return ls.transpose(C)
```

----------------------------- 示例运行 -----------------------------

输入：
A = '1,2,3;5,-3.1-i,1;-1,5,6+2i'; B = '4,7,8'
A = tl.string2table(A)
B = tl.string2list(B)
print('\n',cramer_rule(A,B))

----------------------------- ----------------------------- -----------------------------

输出：
x1= 141106/155945+(182512/155945)i
x2= 46/31189+(45212/31189)i
x3= 160738/155945-(211544/155945)i

['141106/155945+(182512/155945)i', '46/31189+(45212/31189)i', '160738/155945-(211544/155945)i']

----------------------------- ----------------------------- -----------------------------

函数 `cramer_rule_params(A,B)` 是 `cramer_rule(A,B)` 的一个版本，允许矩阵 A 或 B 中包含参数或变量。主要区别在于它使用 `det_params` 而不是 `det_echelon` 来计算行列式。带参数的方程在物理和经济学等领域的建模情境中特别有用，在这些领域中，人们可能需要观察改变模型的一些具体细节（由参数表示）如何影响解。单参数情况的示例运行展示了参数如何出现在解中，以及参数的微小变化如何影响解的值。

```python
def cramer_rule_params(A,B):
    S = []                          # for solution
    d = det_params(A)
    if d == '0': return []
    for k in range(len(A[0])):
        C = replace_col(A,B,k)
        c = det_params(C)
        ratio = '('+ c +')'+'/'+'('+ d +')'
        print('x'+str(k+1)+'=',ratio)
        S.append(ratio)
    return S                        # solution list

def evaluate_cramer(S,substitutions,p):    # p = decimal places
    for k in range(len(S)):
        e = mu.evaluate(S[k],substitutions,p)
        print('x'+str(k+1)+' =',e)
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = '-3,2a,-5;-1,0,-2;3.09876,-4,1'
B = '1,2,3+a'
A = tl.string2table(A)
B = tl.string2list(B)
S = cramer_rule_parameter(A,B)
print('\n')
print('a = 1')
evaluate_cramer(S,'1',5)
print('\n')
print('a = 1.0001:')
evaluate_cramer(S,'1.0001',5)
-----------------------------------------------------------------------
输出：
x1= (-4a^2-16a+32)/((-64969/6250)a+4)
x2= (-a+52469/3125)/((-64969/6250)a+4)
x3= (2a^2+(114969/6250)a-20)/((-64969/6250)a+4)

a = 1:
x1 = -1.87646
x2 = -2.46912
x3 = -.6178
```

```
a = 1.0001:
x1 = -1.87578
x2 = -2.4687
x3 = .-6212
```

### 12.7 应用：多项式的公根

行列式可用于判断两个多项式

$$
a_m x^m + a_{m-1} x^{m-1} + \cdots + a_1 x + a_0, \quad b_n x^n + b_{n-1} x^{n-1} + \cdots + b_1 x + b_0, \qquad (12.3)
$$

是否有公根。考虑特殊情况 $m = n = 2$。第一步，我们观察到，如果每个方程都有一个根 $r$，那么通过多项式长除法，我们得到

$$
a_2 x^2 + a_1 x + a_0 = (x - r)(c_1 x + c_0) \quad \text{and} \quad b_2 x^2 + b_1 x + b_0 = (x - r)(d_1 x + d_0)
$$

其中 $c_i$ 和 $d_i$ 是某些常数。解出每个方程中的 $x - r$ 并令结果相等，我们有

$$
\frac{a_2 x^2 + a_1 x + a_0}{c_1 x + c_0} = x - r = \frac{b_2 x^2 + b_1 x + b_0}{d_1 x + d_0}
$$

因此

$$
(a_2 x^2 + a_1 x + a_0)(d_1 x + d_0) = (b_2 x^2 + b_1 x + b_0)(c_1 x + c_0).
$$

将上式两边相乘并合并同类项，得到

$$
a_2 d_1 x^3 + (a_1 d_1 + a_2 d_0) x^2 + (a_0 d_1 + a_1 d_0) x + a_0 d_0
$$
$$
= b_2 c_1 x^3 + (b_1 c_1 + b_2 c_0) x^2 + (b_0 c_1 + b_1 c_0) x + b_0 c_0.
$$

由于这对所有 $x$ 都成立，所以 $x$ 的同次幂系数必须相等：

$$
a_2 d_1 = b_2 c_1, \quad a_1 d_1 + a_2 d_0 = b_1 c_1 + b_2 c_0, \quad a_0 d_1 + a_1 d_0 = b_0 c_1 + b_1 c_0, \quad a_0 d_0 = b_0 c_0.
$$

我们将此视为关于四个未知数 $d_1$, $d_0$, $-c_1$ 和 $-c_0$ 的四个线性方程组：

$$
a_2 d_1 + \qquad \qquad b_2(-c_1) \qquad \qquad = 0
$$
$$
a_1 d_1 + a_2 d_0 + b_1(-c_1) + b_2(-c_0) = 0
$$
$$
a_0 d_1 + a_1 d_0 + b_0(-c_1) + b_1(-c_0) = 0
$$
$$
a_0 d_0 \qquad \qquad + b_0(-c_0) = 0
$$

### 12.8 应用：过三点的平面

在三维 $xyz$ 坐标系中，一个平面的方程形式为 $ax + by + cz + d = 0$，其中常数 $a$、$b$ 和 $c$ 不全为零。空间中的四个点 $(x, y, z)$、$(x_1, y_1, z_1)$、$(x_2, y_2, z_2)$、$(x_3, y_3, z_3)$ 被称为*共面*，如果它们位于同一平面上，即如果存在 $a$、$b$、$c$、$d$，其中 $a$、$b$ 和 $c$ 不全为零，使得

$$ax + by + cz + d = 0$$
$$ax_1 + by_1 + cz_1 + d = 0$$
$$ax_2 + by_2 + cz_2 + d = 0$$
$$ax_3 + by_3 + cz_3 + d = 0$$

这可以看作是关于变量 $a, b, c, d$ 的线性方程组。它有非平凡解当且仅当

$$\begin{vmatrix} x & y & z & 1 \\ x_1 & y_1 & z_1 & 1 \\ x_2 & y_2 & z_2 & 1 \\ x_3 & y_3 & z_3 & 1 \end{vmatrix} = 0.$$

因此，如果三个给定点 $(x_1, y_1, z_1)$、$(x_2, y_2, z_2)$ 和 $(x_3, y_3, z_3)$ 不共线，那么一个动点 $(x, y, z)$ 位于该平面上当且仅当上述行列式等式成立。沿第一行展开行列式可得另一种形式 $Ax - By + Cz = D$，其中

$$A = \begin{vmatrix} y_1 & z_1 & 1 \\ y_2 & z_2 & 1 \\ y_3 & z_3 & 1 \end{vmatrix}, \quad B = \begin{vmatrix} x_1 & z_1 & 1 \\ x_2 & z_2 & 1 \\ x_3 & z_3 & 1 \end{vmatrix}, \quad C = \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}, \quad D = \begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}.$$

以下是一个函数，它接受三个以 Python 列表形式给出的点 P1 = [x1,y1,z1]、P2 = [x2,y2,z2] 和 P3 = [x3,y3,z3]，并返回通过这些点的平面方程。

```python
def plane(P1,P2,P3):
    A = [[P1[1],P1[2],'1'],  [P2[1],P2[2],'1'],  [P3[1],P3[2],'1'] ]
    B = [[P1[0],P1[2],'1'],  [P2[0],P2[2],'1'],  [P3[0],P3[2],'1'] ]
    C = [[P1[0],P1[1],'1'],  [P2[0],P2[1],'1'],  [P3[0],P3[1],'1'] ]
    D = [[P1[0],P1[1],P1[2]],[P2[0],P2[1],P2[2]],[P3[0],P3[1],P3[2]]]
    A = det_echelon(A)
    B = det_echelon(B)
    C = det_echelon(C)
    D = det_echelon(D)
    A = tl.add_parens(A)
    B = tl.add_parens(B)
    C = tl.add_parens(C)
    D = tl.add_parens(D)
    eqn = A + 'x' + ' - ' + B + 'y' + ' + ' + C + 'z' + ' = ' + D
    return tl.fix_signs(eqn)
```

示例运行

```
输入:
P1 ='1,0,-3'.split(',')
P2 ='0,-2,3'.split(',')
P3 ='1,-4,0'.split(',')
print(plane(P1,P2,P3))

输出:
18x+3y+4z=6
```

### 12.9 应用：过四点的球面

一个中心为 $(a, b, c)$、半径为 $r$ 的球面由方程给出

$(x - a)^2 + (y - b)^2 + (z - c)^2 = r^2, \quad (12.4)$

其中 $(x, y, z)$ 是空间中一个一般点的坐标。给定四个不共面的点 $(x_1, y_1, z_1)$、$(x_2, y_2, z_2)$、$(x_3, y_3, z_3)$ 和 $(x_4, y_4, z_4)$，存在一个唯一的球面包含这些点。这可以通过求解以下关于 $a, b, c$ 和 $r$ 的方程组来证明：

$(x_1 - a)^2 + (y_1 - b)^2 + (z_1 - c)^2 = r^2$
$(x_2 - a)^2 + (y_2 - b)^2 + (z_2 - c)^2 = r^2$
$(x_3 - a)^2 + (y_3 - b)^2 + (z_3 - c)^2 = r^2$
$(x_4 - a)^2 + (y_4 - b)^2 + (z_4 - c)^2 = r^2$

这些是*非线性*方程，但可以通过展开方程并重写方程组来线性化。例如，展开第一个方程得到

$x_1^2 - 2x_1a + a^2 + y_1^2 - 2y_1b + b^2 + z_1^2 - 2z_1c + c^2 = r^2,$

可以写成

$2x_1a + 2y_1b + 2z_1c + r^2 - a^2 - b^2 - c^2 = x_1^2 + y_1^2 + z_1^2.$

因此，令 $k = r^2 - a^2 - b^2 - c^2$，我们可以将上述方程组写为

$2x_1a + 2y_1b + 2z_1c + k = x_1^2 + y_1^2 + z_1^2$
$2x_2a + 2y_2b + 2z_2c + k = x_2^2 + y_2^2 + z_2^2$
$2x_3a + 2y_3b + 2z_3c + k = x_3^2 + y_3^2 + z_3^2$

这是一个线性方程组，可以通过对矩阵使用克莱姆法则来求解未知数 $a, b, c, k$，进而求得 $r$：

$A = \begin{bmatrix} 2x_1 & 2y_1 & 2z_1 & 1 \\ 2x_2 & 2y_2 & 2z_2 & 1 \\ 2x_3 & 2y_3 & 2z_3 & 1 \end{bmatrix}$ 和 $B = \begin{bmatrix} x_1^2 + y_1^2 + z_1^2 \\ x_2^2 + y_2^2 + z_2^2 \\ x_3^2 + y_3^2 + z_3^2 \end{bmatrix}$。

函数 `sphere(P1, P2, P3, P4)` 实现了这个过程。它接受四个点作为输入，这些点以坐标列表 $x_i, y_i, z_i$ 的形式给出，并输出通过这些点的唯一球面的中心和半径。

```python
def sphere(P1,P2,P3,P4):
    A = []; B = []
    x1 = P1[0]; y1 = P1[1]; z1 = P1[2]
    x2 = P2[0]; y2 = P2[1]; z2 = P2[2]
    x3 = P3[0]; y3 = P3[1]; z3 = P3[2]
    x4 = P4[0]; y4 = P4[1]; z4 = P4[2]

    a11 = ar.main('2('+ x1 +')')[0]
    a12 = ar.main('2('+ y1 +')')[0]
    a13 = ar.main('2('+ z1 +')')[0]
    A.append([a11,a12,a13,'1'])

    a21 = ar.main('2('+ x2 +')')[0]
    a22 = ar.main('2('+ y2 +')')[0]
    a23 = ar.main('2('+ z2 +')')[0]
    A.append([a21,a22,a23,'1'])

    a31 = ar.main('2('+ x3 +')')[0]
    a32 = ar.main('2('+ y3 +')')[0]
    a33 = ar.main('2('+ z3 +')')[0]
    A.append([a31,a32,a33,'1'])

    a41 = ar.main('2('+ x4 +')')[0]
    a42 = ar.main('2('+ y4 +')')[0]
    a43 = ar.main('2('+ z4 +')')[0]
    A.append([a41,a42,a43,'1'])

    b1 = ar.main(x1+'^2+' + y1 +'^2+' + z1 +'^2')[0]
    b2 = ar.main(x2+'^2+' + y2 +'^2+' + z2 +'^2')[0]
    b3 = ar.main(x3+'^2+' + y3 +'^2+' + z3 +'^2')[0]
    b4 = ar.main(x4+'^2+' + y4 +'^2+' + z4 +'^2')[0]

    B = [b1,b2,b3,b4]
    C = cramer_rule(A,B)
    if C == []:
        print('no sphere')
        return '',''

    a,b,c,k = C[0], C[1], C[2], C[4]
    d = '('+ a +')^2+' + '('+ b +')^2+' + '('+ c +')^2'
    rsquared = ar.main(k + '+' + d)[0]
    radius = '('+ rsquared + ')^(1/2)'
    center = [a,b,c]
    return center,radius
```

```
----------------------------- 示例运行 -----------------------------
输入:
P1 ='1,0,3'.split(',')
P2 ='0,2,3'.split(',')
P3 ='1,4,0'.split(',')
P4 ='1,2,5'.split(',')
```

$$\begin{vmatrix} a_2 & 0 & b_2 & 0 \\ a_1 & a_2 & b_1 & b_2 \\ a_0 & a_1 & b_0 & b_1 \\ 0 & a_0 & 0 & b_0 \end{vmatrix} = 0$$

取转置，我们得到等价条件

$$\begin{vmatrix} a_2 & a_1 & a_0 & 0 \\ 0 & a_2 & a_1 & a_0 \\ b_2 & b_1 & b_0 & 0 \\ 0 & b_2 & b_1 & b_0 \end{vmatrix} = 0,$$

其行与多项式的标准表示法非常吻合。

类似地可以证明，对于 $m = n$ 的情况，多项式 (12.3) 有公共根当且仅当

$$\begin{vmatrix} a_m & a_{m-1} & \cdots & a_1 & a_0 & 0 & \cdots & 0 \\ 0 & a_m & a_{m-1} & \cdots & a_1 & a_0 & \cdots & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \cdots & 0 \\ 0 & \cdots & 0 & a_m & a_{m-1} & \cdots & a_1 & a_0 \\ b_m & b_{m-1} & \cdots & b_1 & b_0 & 0 & \cdots & 0 \\ 0 & b_m & b_{m-1} & \cdots & b_1 & b_0 & \cdots & 0 \\ \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \cdots & 0 \\ 0 & \cdots & 0 & b_m & b_{m-1} & \cdots & b_1 & b_0 \end{vmatrix} = 0.$$

对于 $m \neq n$ 的情况，我们可以在次数较低的多项式前添加零项。例如，对于 $m = 2$ 和 $n = 3$，我们可以将二次多项式（与惯例相反）写为 $0x^3 + a_2x^2 + a_1x + a_0 = 0$。得到的行列式为

$$\begin{vmatrix} 0 & a_2 & a_1 & a_0 & 0 \\ 0 & 0 & a_2 & a_1 & a_0 \\ b_3 & b_2 & b_1 & b_0 & 0 \\ 0 & b_3 & b_2 & b_1 & b_0 \end{vmatrix} = 0,$$

以下程序接受两个多项式 $P$、$Q$ 作为输入，如果它们有公共零点则返回 True，否则返回 False。

```python
def has_common_root(P,Q):
    listP = pa.main(P)[1]       # 获取多项式的 flists
    listQ = pa.main(Q)[1]
    M = make_mat(listP,listQ)   # 构造矩阵
    tl.format_print(M, 2, 'right') # 显示矩阵
    return det_echelon(M) == '0'

def make_mat(listP,listQ):
    M = []
    LP = len(listP); LQ = len(listQ)
    if LP < LQ:                    # 在 listP 前添加零
        listP = tl.zero_list(LQ - LP) + listP
    if LQ < LP:                    # 在 listQ 前添加零
        listQ = tl.zero_list(LP - LQ) + listQ
    LP = len(listP); LQ = len(listQ)    # 调整值
    for j in range(LP):            # 构造矩阵上半部分
        row = tl.zero_list(j) + listP + tl.zero_list(LQ-1-j)
        M.append(row)
    for j in range(LQ):            # 构造矩阵下半部分
        row = tl.zero_list(j) + listQ + tl.zero_list(LP-1-j)
        M.append(row)
    return M
```

```
----------------------------- 示例运行 -----------------------------
P = 'x^2 + 2x + 3';   Q = '4x^3 + 5x^2 + 6x + 7'
print(has_common_root(P,Q), '\n')
P = 'x^2-2x+1';   Q = 'x^3-3x^2+3x-1'
print(has_common_root(P,Q))
-----------------------------------------------------------------------
```

```
输出:
0  1  2  3  0  0  0          0  1  -2  1  0  0  0
0  0  1  2  3  0  0          0  0  1  -2  1  0  0
0  0  0  1  2  3  0          0  0  0  1  -2  1  0
0  0  0  0  1  2  3          0  0  0  0  1  -2  1
4  5  6  7  0  0  0          1  -3  3  -1  0  0  0
0  4  5  6  7  0  0          0  1  -3  3  -1  0  0
0  0  4  5  6  7  0          0  0  1  -3  3  -1  0
0  0  0  4  5  6  7          0  0  0  1  -3  3  -1
False                        True
-----------------------------------------------------------------------
```

center, radius = sphere(P1,P2,P3,P4)
print('center   = ',center)
print('radius   = ',radius)
------------------------------------------------------------------------
输出：
center   =  ['53/14', '37/14', '33/14']
radius   =  (2971/196)^(1/2)
------------------------------------------------------------------------

### 12.10 特征值与特征向量

一个 $n \times n$ 矩阵 $A$ 的*特征值*是一个数 $x$，使得 $AX = xX$，或者等价地，$(A - xI)X = 0$，其中 $X$ 是某个非零向量。向量 $X$ 被称为 $A$ 对应于特征值 $x$ 的*特征向量*。$A$ 对应于特征值 $x$ 的*特征空间*是零向量与所有特征向量的集合。因此，特征空间是矩阵 $(A - xI)$ 的核。

根据克拉默法则，方程 $(A - xI)X = 0$ 有非平凡解 $X$ 当且仅当 $\det(A - xI) = 0$。后一个方程被称为 $A$ 的*特征方程*，其行列式被称为 $A$ 的*特征多项式*。特征值在多个学科中有重要应用，特别是在物理学和工程学中。

以下程序返回 $A$ 的特征多项式。它使用了第 [12.3](#12.3) 节的函数 `det_params`。

```
def char_pol(A):
    B = tl.string2table(A)
    for i in range(len(B)):
        B[i][i] =  '(' + B[i][i] + '-x)'  # subtract x from diagonal
    return det_params(B)

----------------------------- 示例运行 -----------------------------
输入：
A = '1+i,2-3i,3;4,5,6;7,8-5i,9'
print(char_pol(A))
------------------------------------------------------------------------
输出：
-x^3+(15+i)x^2+(18-56i)x+(-30-51i)
------------------------------------------------------------------------
```

*凯莱-哈密顿定理*断言，将 $A$ 代入其特征多项式会得到零矩阵。例如，$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ 的特征多项式是

$$\begin{vmatrix} 1-x & 2 \\ 3 & 4-x \end{vmatrix} = x^2 - 5x - 2$$

将 $A$ 代入此式（将 2 替换为 $2I$）得到

$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}^2 - 5\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} - 2\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$$

下面是一个简单的程序，它为任何 $n \times n$ 矩阵演示了凯莱-哈密顿定理。

```
def caley_hamilton(A):
    c = char_eqn(A)
    c = c.split('=')[0]                    # left side of equation
    constant_term = ar.evaluate(c,'0','')[0]
        # subtract constant term:
    c = pa.main(c + '-(' + constant_term + ')')[0]
    c = c.replace('x','A')                  # expression in A
        # add back constant term times I
    c = c + '+(' + constant_term + ')A^0'
    matrix_list = ['A='+A]      # ls.calculator requires this format
    return ls.calculator(c,matrix_list)
```

---------------------------------- 示例运行 ----------------------------------

输入：
A = '1+3i,(2-7i)^3,3/7.12i; 4.8,5.9,6 -.8i;7/11,8.4,(9-.0987i)^2'
tl.format_print(caley_hamilton(A),2,'right')

---------------------------------- 输出 ----------------------------------
0 0 0
0 0 0
0 0 0

### 12.11 伴随矩阵

一个方阵 $A$ 的*伴随矩阵*，记作 $\text{adj}(A)$，构造如下：首先，对于每个 $i, j$，计算从 $A$ 中移除第 $i$ 行和第 $j$ 列后得到的矩阵的行列式 $M_{ij}$。然后将 $M_{ij}$（即 $A$ 的所谓 $ij$ *子式*）乘以 $(-1)^{i+j}$ 以得到 $i, j$ *代数余子式* $C_{ij}$。以 $C_{ij}$ 为 $ij$ 元素的矩阵称为 $A$ 的*余子式矩阵* $C$。例如，

$A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \quad C = \begin{bmatrix} +\begin{vmatrix} 5 & 6 \\ 8 & 9 \end{vmatrix}, & -\begin{vmatrix} 4 & 6 \\ 7 & 9 \end{vmatrix}, & +\begin{vmatrix} 4 & 5 \\ 7 & 8 \end{vmatrix} \\ -\begin{vmatrix} 2 & 3 \\ 8 & 9 \end{vmatrix}, & +\begin{vmatrix} 1 & 3 \\ 7 & 9 \end{vmatrix}, & -\begin{vmatrix} 1 & 2 \\ 7 & 8 \end{vmatrix} \\ +\begin{vmatrix} 2 & 3 \\ 5 & 6 \end{vmatrix}, & -\begin{vmatrix} 1 & 3 \\ 4 & 6 \end{vmatrix}, & +\begin{vmatrix} 1 & 2 \\ 4 & 5 \end{vmatrix} \end{bmatrix}.$

（我们在元素之间插入了逗号，以便在不引起混淆的情况下说明符号模式。）$A$ 的*伴随矩阵*定义为 $A$ 的余子式矩阵的转置。

函数 `adjugate(A)` 返回矩阵的伴随矩阵。示例运行说明了伴随矩阵的一般性质：$A$ 的伴随矩阵除以 $A$ 的行列式 $d$ 等于 $A$ 的逆矩阵（前提是 $d \neq 0$）。

```
def adjugate(A):
    n = len(A)
    B = []
    for j in range(n):
        row = []
        for k in range(n):
            C = remove_row_col(A,j,k)
            d = det_echelon(C)
            sign = str((-1)**(j+k))
            d = ar.main('(' + sign + ')(' + d + ')')[0]
            row = row + [d]
        B.append(row)
    return ls.transpose(B)
```

```
----------------------------- 示例运行 -----------------------------
输入：
A = '2,2,3; \n    4,5,6; \n    7,8,9'
A = tl.string2table('2,2,3;4,5,6;7,8,9')
Adj = adjugate(A)
print('A 的伴随矩阵')
tl.format_print(Adj,2,'right'); print('\n')
B = ls.mult_mat(Adj,A)
print('A 乘以 A 的伴随矩阵')
tl.format_print(B,2,'right'); print('\n')
print('A 的行列式')
print(det_echelon(A))
-----------------------------------------------------------------------
输出：
A 的伴随矩阵
-3   6  -3
 6  -3   0
-3  -2   2

A 乘以 A 的伴随矩阵
-3  0  0
 0 -3  0
 0  0 -3

A 的行列式
-3
----------------------------------------
```

函数 `adjugate_params` 是 `adjugate` 的一个版本，允许元素为变量。它是通过将前一个函数中的 `ar.main` 替换为 `mu.main` 得到的，并具有相同的定义性质，如使用修改版的 `mult_mat` 的示例运行所示。

```
def adjugate_params(A):
    n = len(A)
    B = []
    for j in range(n):
        row = []
        for k in range(n):
            C = remove_row_col(A,j,k)
            d = det_params(C)
            sign = str((-1)**(j+k))
            d = mu.main('(' + sign + ')(' + d + ')')[0]
            row = row + [d]
        B.append(row)
    return ls.transpose(B)

def mult_mat_params(A,B):
    C = []
    for i in range(len(A)):          # run through rows of A
        Crow = []
        for j in range(len(B[0])):    # run through cols of B
            s = '0'
            for k in range(len(A[0])):
                s = s + '+('+A[i][k]+')('+B[k][j]+')'
                s = mu.main(s)[0]
            Crow.append(s)
        C.append(Crow)
    return C
```

```
---------------------------------------- 示例运行 ----------------------------------------
输入：
A = '2,2x^2,3; \n    4x+y,5,6; \n    7,8,-3ax'
A = tl.string2table(A)
print('A:')
tl.format_print(A,2,'right'); print('\n')

Adj = adjugate_params(A)
print('A 的伴随矩阵:')
tl.format_print(Adj,2,'right'); print('\n')

B = mult_mat_params(Adj,A)
print('A 乘以 A 的伴随矩阵:')
print(B); print('\n')
print('A 的行列式:')
print(det_params(A))
```

输出：
A:
    2  2x^2    3
4x+y    5    6
    7    8  -3ax

A 的伴随矩阵:
    -15ax-48  6ax^3+24      12x^2-15
12ax^2+3axy+42  -6ax-21    12x+3y-12
    32x+8y-35  14x^2-16  -8x^3-2x^2y+10

A 乘以 A 的伴随矩阵:
[['24ax^4+6ax^3y+84x^2-30ax+96x+24y-201', '0', '0'], \n ['0', '6ax^3y+24ax^4+84x^2-30ax+24y+96x-201', '0'], \n ['0', '0', '6ax^3y+24ax^4-30ax+84x^2+24y+96x-201']]

A 的行列式:
6ax^3y+24ax^4-30ax+84x^2+96x+24y-201

示例运行表明

![](img/e32c80c7caa2f97ec7a26e9f40372d8a_238_0.png)

## 13 带参数的多元代数

在本章中，我们构建模块 `MultiAlgParams.py`，它通过允许单项式系数包含参数来推广模块 `MultiAlg.py`。参数与标量一样，被模块视为常数，并放置在单项式列表的第一个位置。但与标量不同，它们在特定程序运行期间没有给定的值。它们在多个方面很有用。首先，它们允许用户测试函数的变体，以阐明特定过程或模型的性质。其次，它们在需要待定系数的情况下很方便，例如将有理函数展开为部分分式之和或生成整数求和公式。最后两个概念将在本章末尾的章节中探讨。

为避免混淆，变量要求使用小写字母，参数使用大写字母。例如

$$\frac{Ay}{xz-1} + \frac{Bx}{yz-2} + \frac{Cz}{xy-3}$$

是所需类型的表达式，其中 $A$、$B$、$C$ 是参数，$x$、$y$、$z$ 是变量。

模块 `MultiAlgParams.py` 与 `MultiAlg.py` 几乎相同，但由于单项式列表的系数条目中出现了字母（参数），存在明显的差异。在接下来的章节中，我们将展示如何修改 `MultiAlg.py` 中的相关函数。为方便起见并避免可能的冲突，我们已在模块 `MultiAlgParams.py` 中包含了 `MultiAlg.py` 中不需要更改的函数。

### 13.1 模块

该模块以导入语句开头

```python
# ------------------------- MultiAlgParams.py -------------------------
import Number as nm
import Arithmetic as ar
import Tools as tl
import MultiAlg as mu
import LinSolve as ls
import PolyAlg as pa
import PolyDiv as pd
from operator import itemgetter
# -----------------------------------------------------------------------
```

以下小节描述了为包含参数所需的具体修改。

#### 主函数

函数 `main(expr)` 取代了 `MultiAlg` 中的同名函数。

```python
def main(expr):
    global idx
    global varbs, varbs_list          # variable letters in expr
    global pars, pars_list              # parameter letters in expr
    varbs = tl.get_lower(expr)
    pars = tl.get_upper(expr)
    if varbs == '' or pars == '':
        return mu.main(expr)
    varbs_list = list(varbs)
    pars_list = list(pars)
    expr = tl.attach_missing_exp(expr, varbs + pars)
    expr = tl.fix_signs(expr)
    expr = tl.fix_operands(expr)
    expr = tl.insert_asterisks(expr, varbs + pars)
    idx = 0                            # beginning of expr
    R = allocate_ops(expr, 0)           # make the calculations
    num = R[0]
    den = R[1]
    num = combine_monos(num)
    den = combine_monos(den)
    num = sort_list(num)
    den = sort_list(den)
    ratlist = [num, den]
    rat = list2rational(ratlist)
    irat, iratlist = list2int_rational(ratlist)
    return rat, ratlist, irat, iratlist
```

**示例运行**

输入：
```python
expr = 'Ay/(Bx-1.1) + Cx/(Dz-2.2)'
rat, ratlist, irat, iratlist = main(expr)
print(rat, '\n')
print(irat)                                    # integer coefficients
```

输出：
```
(BCx^2+ADyz+(-11/10)Cx+(-11/5)Ay)/(BDxz+(-11/10)Dz+(-11/5)Bx+(121/50))
5(10BCx^2+10ADyz-11Cx-22Ay)/(50BDxz-55Dz-110Bx+121)
```

#### 计算

与之前一样，计算在多重列表上执行。以下是修改后的计算函数，通过将 `mu.main` 替换为 `ar.main` 来处理涉及参数的计算。

```python
def combine_monos(P):
    Q = []
    for i in range(len(P) - 1):
        if P[i] == '': continue                    # already added
        M = P[i]                                   # ith monomial: [coeff, powers]
        if M == [] or M[0] == '0':
            continue
        for j in range(i + 1, len(P)): # add succeeding like monos to M
            if P[j] == '': continue
            N = P[j]
            if M[1:] == N[1:]:  # if powers the same, add the coeffs
                coeffsum = mu.main(M[0] + '+(' + N[0] + ')')[0]
                M[0] = coeffsum                    # update M's coefficient
                P[j] = ''                          # mark as already added
        Q.append(M)  # append nonzero monomial in P[i]
    leftover_mono = P[len(P) - 1]
    if leftover_mono != '' and leftover_mono[0] != '0':
        Q.append(leftover_mono)  # pick up leftover monomial at end
    return Q
```

分配器函数的变化是包含了以下 `elif` 语句，该语句将参数转换为有理列表。

```python
elif ch in pars:
    idx += 1
    exp, idx = tl.extract_exp(expr, idx)
    exp = ar.main(exp)[0]
    ch = ch + '^' + exp
    R = scalar2rat(ch, len(varbs))
```

#### 列表到单项式

这里的区别在于使用了 `mu.main`：

```python
def list2monomial(Mlist):
    # takes monomial list and returns monomial
    expr = ''
    coeff = Mlist[0]
    coeff = mu.main(coeff)[0]
    if coeff == '0' or coeff == '-0':
        return '0'
    if len(Mlist) == 1:
        return coeff
    mono = ''
    for i in range(1, len(Mlist)):
        var = varbs_list[i - 1]
        exp = Mlist[i]                    # exponent of variable
        #print(2224, i, var, exp)
        if exp > 1:
            mono = mono + var + '^' + str(exp)    # attach exp != 1
        elif exp == 1:
            mono = mono + var
    if coeff == '1':
        coeff = ''                        # coeff '1' not needed
    if coeff == '-1':
        coeff = '-'
    if coeff != '' or exp != 0:
        coeff = tl.add_parens(coeff)
    expr = coeff + mono
    expr = tl.fix_signs(expr)
    return expr
```

#### 整数系数

这是转换为整数系数的函数的替代版本。

```python
def list2int_rational(R):
    numR = R[0]; denR = R[1]
    if numR == denR:
        return '1', ''
    lcmP, P = clear_pol(numR)
    lcmQ, Q = clear_pol(denR)
    factor = mu.main(lcmQ + '/' + lcmP)[0]
    irat_list = [P, Q]
    irat = list2rational(irat_list)
    if factor == '1': factor = ''
    factor = tl.add_parens(factor)
    irat = tl.add_parens(irat)
    return factor + irat, irat_list
```

#### 表达式求值

在参数设置下，求值函数采用以下形式。

```python
def evaluate(expr, substitutions):
    substitutions = substitutions.split(',')
    for i in range(len(substitutions)):
        substitutions[i] = substitutions[i].replace(' ', '')
        var, val = substitutions[i].split('=')
        if var == '' or var not in expr: continue
        expr = expr.replace(var, '(' + val + ')')
    expr = tl.fix_signs(expr)
    if tl.has_no_letters(expr):
        return ar.main(expr)[0], '', '', ''
    return mu.main(expr)
```

### 13.2 应用：整数幂和

在本节中，我们构建一个程序，用于找到以下形式和的封闭表达式

$S(n, p) = 1^p + 2^p + \cdots + n^p$

其中 $n$ 和 $p$ 是正整数。为了理解其工作原理，考虑 $p = 2$ 的情况。我们假设 $S(n, 2)$ 是 $n$ 的一个三次多项式，且没有常数项（一个大胆的假设）：

$S(n, 2) = An^3 + Bn^2 + Cn$

那么我们有

$S(n+1, 2) = A(n+1)^3 + B(n+1)^2 + C(n+1)$。

另一方面，

$S(n+1, 2) = S(n, 2) + (n+1)^2 = (An^3 + Bn^2 + Cn) + (n+1)^2$。

将 $S(n, 2)$ 的两个版本相减并合并同类项得到

$0 = A((n+1)^3 - n^3) + B((n+1)^2 - n^2) + C((n+1) - n) - (n+1)^2$
$= A(3n^2 + 3n + 1) + B(2n + 1) + C - (n^2 + 2n + 1)$
$= (3A - 1)n^2 + (3A + 2B - 2)n + (A + B + C - 1)$。
(13.1)

将系数等于零，我们得到方程组

$3A = 1$
$3A + 2B = 2$
$A + B + C = 1$
(13.2)

很容易看出解为 $A = 1/3$, $B = 1/2$, 和 $C = 1/6$，从而得到封闭公式

$S(n, 2) = n^3/3 + n^2/3 + n/6 = n(n+1)(2n+1)/6$。

实现该算法需要几个函数。第一个函数形成差值，如 (13.1) 所示，但以列表形式。

```python
def pol_diff(p):
    term = ''
    for k in range(p + 1):
        letter = tl.upper[k]
        power = p - k + 1
        term = term + '+' + letter + '((n+1)^' + str(power) + '-n^' + str(power) + ')'
    term = term + '- (n+1)^' + str(p)
    return main(term)[1][0]  # no denominator
```

**示例运行**

输入：
```python
print(pol_diff(2))
```

输出：
```
[['3A-1', 2], ['3A+2B-2', 1], ['A+B+C-1', 0]]
```

下一个函数将 `pol_diff(p)` 输出中的系数表达式设为零，然后使用 `linsolve` 来求解系数。

```python
def get_coefficients(p):
    eqns = ''
    pol_diff_list = pol_diff(p)
    for k in range(p + 1):
        eqns += pol_diff_list[k][0] + '= 0,'
    coeffs = ls.linsolve(eqns[:len(eqns) - 1], '', False)
    return coeffs
```

**示例运行**

输入：
```python
print(get_coefficients(2))
```

输出：
```
['A=1/3', 'B=1/2', 'C=1/6']
```

最后一个函数根据系数创建公式。打印语句记录了公式的演变过程。

```python
def make_formula(p):
    coeffs = get_coefficients(p)    # e.g. ['A=1/3', 'B=1/2', 'C=1/6']
    formula = ''
    L = len(coeffs)
    for k in range(L):
        if coeffs[k] == '0': continue
        coeffs[k] = coeffs[k].split('=')[1]    # e.g. 1/3, 1/2, 1/6
        coeffs[k] = tl.add_parens(coeffs[k])
        formula = formula + '+' + coeffs[k] + 'n^' + str(L - k)
    formula = formula.replace('^1', '')
    formula = tl.fix_signs(formula)
    formula = pa.main(formula)[4]    # integer coefficient pol
    formula = pd.factor_polynomial(formula)
    return formula
```

**示例运行**

输入：
```python
print(make_formula(11))
```

输出：
```
((1/12)(n^8+4n^7+2n^6-8n^5+(-5/2)n^4+13n^3+(-3/2)n^2-10n+5))(n+1)^2n^2
```

### 13.3 应用：部分分式

有理函数 $R(x) = P(x)/Q(x)$ 的部分分式展开，是多项式 $P_0(x)$ 与若干项 $R_k(x)$ 的和，其中 $R_k(x)$ 是分母次数至多为2、分子次数至多为1的有理函数：

$R(x) = P_0(x) + R_1(x) + R_2(x) + \cdots + R_m(x)$。

这种展开最重要的用途在于求有理函数的积分。如果 $\deg P \ge \deg Q$，则 $P_0(x)$ 可通过除法算法求得。因此，我们只考虑 $\deg P < \deg Q$ 的情况。

要使该方法有效，必须将 $Q(x)$ 分解为线性因子 $ax + b$ 和不可约二次因子 $ax^2 + bx + c$ 的乘积。术语“不可约”意味着方程 $ax^2 + bx + c = 0$ 没有实数解，即 $b^2 - 4ac < 0$。在接下来的讨论中，我们只考虑 $a = 1$ 的情况，因为这可以通过提取 $Q$ 中的 $a$ 并相应调整 $P(x)/Q(x)$ 来实现，例如，

$\frac{P(x)}{(3x + 2)(5x^2 + 3x + 1)} = \frac{1}{15} \frac{P(x)}{(x + 2/3)(x^2 + 3/5x + 1/5)}$。

以下示例展示了部分分式展开中出现的各种情况。在每种情况下，都存在唯一的常数 $A, B, \dots$ 使得等式成立。

情况 1：$Q$ 是不同线性因子的乘积：

$\frac{2x + 5}{(x - 1)(x + 2)} = \frac{A}{x - 1} + \frac{B}{x + 2}$。

情况 2：$Q$ 是线性因子的乘积，其中一些重复：

$\frac{2x + 5}{(x - 1)^2(x + 2)} = \frac{A}{x - 1} + \frac{B}{(x - 1)^2} + \frac{C}{x + 2}$。

情况 3：$Q$ 是不同不可约二次因子的乘积：

$\frac{x^3 + 2}{(x^2 + x + 1)(x^2 + 1)} = \frac{Ax + B}{x^2 + x + 1} + \frac{Cx + D}{x^2 + 1}$。

情况 4：$Q$ 是二次因子的乘积，其中一些重复：

$\frac{x^3 + 5}{(x^2 + x + 1)(x^2 + 1)^2} = \frac{Ax + B}{x^2 + x + 1} + \frac{Cx + D}{x^2 + 1} + \frac{Ex + F}{(x^2 + 1)^2}$。

情况 5：$Q$ 是线性因子和不可约二次因子的混合：

$\frac{7x^2 + 3}{(x + 1)^2(x^2 + 2x + 5)} = \frac{A}{(x + 1)} + \frac{B}{(x + 1)^2} + \frac{Cx + D}{x^2 + 2x + 5}$。

为了求出常数 $A, B, \dots$ 的值，需要消去分母，将左边减去右边，合并同类项的系数，将每个合并后的系数表达式设为零，并求解所得的线性方程组。

我们以情况5为例进行说明。将方程两边乘以左边的分母得到

$$7x^2 + 3 = A(x + 1)(x^2 + 2x + 5) + B(x^2 + 2x + 5) + (Cx + D)(x + 1)^2,$$

我们将其写为

$$A(x + 1)(x^2 + 2x + 5) + B(x^2 + 2x + 5) + (Cx + D)(x + 1)^2 - (7x^2 + 3) = 0.$$

展开左边并合并同类项的系数，我们得到

$$(A + C)x^3 + (3A + B + 2C + D - 7)x^2 + (7A + 2B + C)x + (5A + 5B + 2D - 3) = 0.$$

将系数设为零，我们得到方程组

$$\begin{aligned} A + C &= 0 \\ 3A + B + 2C + D - 7 &= 0 \\ 7A + 2B + C &= 0 \\ 5A + 5B + 2D - 3 &= 0 \end{aligned}$$

然后将解代入情况5的方程中。

要在Python中实现该过程，有理函数的系数需要是高斯有理数。用户输入有理函数 $R = P/Q$，其中 $Q$ 按上述方式分解；程序返回其部分分式展开。主函数 `partial_fractions` 执行上述示例中指示的一般技术。为清晰起见，代码包含打印语句以说明步骤。

```python
def partial_fractions():
    global equations, partials_cleared

    print('Step 1: get numerator and denominator of rational:')
    get_numerator_denominator()
    print(numerator, ',', denominator, '\n')

    print('Step 2: get denominator factors:')
    get_denominator_factors()
    print(denominator_factors, '\n')

    print('Step 3: make template:')
    make_template()
    print(template, '\n')

    print('Step 4: clear partial fractions:')
    clear_partial_fractions()
    tl.print_list(partials_cleared,'v')
    print('\n')

    print('Step 5: make expression from cleared partial fractions:')
    make_expression()
    print(expr,'\n')

    print('Step 6: make equations:')
    make_equations()
    tl.print_list(equations,'v')
    print('\n')

    print('Step 7: get letter values:')
    get_letter_values()
    print(letter_values,'\n')

    print('Step 8: print the expansion:\n')
    print_expansion()
```

这是一个示例运行。

```
-----------------------------------------------------------------------
Input:
rational = '(7x^2+3)/(x+1)(x+2)(x^2+2x+5)^3'
partial_fractions()
-----------------------------------------------------------------------
Output:
Step 1: get numerator and denominator of rational:
(7x^2+3), (x+1)(x+2)(x^2+2x+5)^3

Step 2: get denominator factors:
['(x+1)', '(x+2)', '(x^2+2x+5)^3']

Step 3: make template:
[['A', '(x+1)'], ['B', '(x+2)'], ['(Cx+D)', '(x^2+2x+5)^1'],
['(Ex+F)', '(x^2+2x+5)^2'], ['(Gx+H)', '(x^2+2x+5)^3']]

Step 4: clear partial fractions:
x^7+8x^6+39x^5+122x^4+271x^3+420x^2+425x+250
x^7+7x^6+33x^5+95x^4+203x^3+285x^2+275x+125
x^6+7x^5+28x^4+70x^3+113x^2+115x+50
x^4+5x^3+13x^2+19x+10
x^2+3x+2

Step 5: make expression from cleared partial fractions:
A(x^7+8x^6+39x^5+122x^4+271x^3+420x^2+425x+250)+
B(x^7+7x^6+33x^5+95x^4+203x^3+285x^2+275x+125)+
(Cx+D)(x^6+7x^5+28x^4+70x^3+113x^2+115x+50)+
(Ex+F)(x^4+5x^3+13x^2+19x+10)+(Gx+H)(x^2+3x+2)

Step 6: make equations:
A+B+C= 0
8A+7B+D+7C= 0
39A+33B+28C+7D+E= 0
122A+95B+70C+28D+F+5E= 0
271A+203B+113C+70D+13E+5F+G= 0
420A+285B+115C+113D+19E+13F+3G+H-7= 0
425A+275B+50C+115D+10E+19F+3H+2G= 0
250A+125B+50D+10F+2H-3= 0

Step 7: get letter values:
[['A', '5/32'], ['B', '-31/125'], ['C', '367/4000'],
['D', '-5/32'], ['E', '123/200'], ['F', '-5/8'],
['G', '37/10'], ['H', '9/2']]

Step 8: print the expansion:
(7x^2+3)
------------------------
(x+1)(x+2)(x^2+2x+5)^3

5/32
= -----
(x+1)

-31/125
+ -------
(x+2)

(367/4000)x-5/32
+ -----------------
(x^2+2x+5)

(123/200)x-5/8
+ -----------------
(x^2+2x+5)^2

(37/10)x+9/2
+ -----------------
(x^2+2x+5)^3
```

在本节的剩余部分，我们将描述步骤1-8中使用的函数。第一个函数 `get_numerator_denominator` 接收原始有理表达式并将其拆分为分子和分母。

```python
def get_numerator_denominator():
    global numerator, denominator, rational
    rational = rational.replace(' ','')
    numerator, denominator = rational.split('/')
```

函数 `get_denominator_factors` 将有理函数的分母因子拆分为一个列表。它通过在每个左括号前插入一个逗号，然后在新安装的逗号处分割分母来实现。

```python
def get_denominator_factors():
    global denominator, denominator_factors
    denominator_factors = denominator.replace('(',',')
    denominator_factors = denominator_factors.split(',')
    denominator_factors = denominator_factors[1:] #avoid 1st comma
```

函数 `make_template` 创建一个列表，该列表稍后用于形成部分分式展开。例如，该函数接收因子 (x^2+x+1) 并生成列表 ['Ax+B','(x^2+x+1)']

```python
def make_template():
    global template, var
    template= []
    var = tl.get_var(rational)
    k = 65                                    # ASCII code for 'A'
    for den in denominator_factors:
        if ')^' not in den:                   # for uniformity
            den = den+'^1'                    # e.g. (x^2+x+1) --> (x^2+x+1)^1
        factor,exp = den.split('^')           # (x^2+x+1)^2 --> (x^2+x+1, 2
        factor = factor + ')'                 # --> (x^2+x+1)
        if '^2' not in factor:                # linear factor
            for i in range(1, int(exp)+1):
                if i == 1:                    # (x+1) -->A(x+1)
                    template.append([chr(k), factor])
                else:                         # (x+1) -->A(x+1)^i
                    template.append([chr(k), factor +'^'+ str(i)])
                k += 1
        else:                                 # quadratic factor
            for i in range(1, int(exp)+1):
                if i == 1: # (x^2 + x + 1) --> Ax+B, (x^2 + x + 1)
                    template.append(['('+ chr(k) + var +'+'+ chr(k+1) +')',factor])
                else:     # (x^2 + x + 1) --> Ax+B, (x^2 + x + 1)^i
```

## 索引

A
绝对值，5
参数，1，49
ASCII，10

B
基本情况，22
基，207
贝祖系数，62
布尔类型，2

C
凯莱-哈密顿定理，226
特征方程，226
特征多项式，226
Chr函数，11
密码，92
消元列，160
系数，95
系数矩阵，187
比较运算符，6
复数类型，2
向量的分量，201
合数，60
复合语句，41
连接运算符，7
结论，49
条件语句，6
同余，70
常数项，95
矛盾，48
共面，222
计数方法，9

D
次数，95，132
依赖关系，203
维数，207
被除数，5，120
除法算法，5
除数，5，119，120

E
特征空间，226
特征值，226
方程运算，157
等价语句，49
埃拉托斯特尼，68
欧几里得距离，191

F
因子，119
查找方法，10
浮点函数，3
浮点类型，2
整除，5
函数，1

G
高斯有理数，75
最大公约数，60

H
层次结构，42

I
单位矩阵，182
不可变，10
索引，8
索引方法，12
插值函数，106
整数函数，3
整数类型，2
不可约，238

J
连接方法，13

K
关键字，3

L
首项系数，95
最小二乘法，193
最小二乘解，190
长度函数，8
线性组合，202
线性相关，203
线性无关，203
列表函数，13，16
逻辑运算符，6
小写方法，9

M
矩阵，156
矩阵维度，156
成员运算符，7
方法，2
取模运算符，5
首一多项式，95
单项式，95，131
多元多项式，132

N
n维向量，201

O
Ord函数，11

P
参数，1
主元列，160
主元位置，160
主元行，160
m次多项式，95
优先级，42
优先级规则，4
前提，49
素数，60
打印函数，2
命题，41

Q
商，5，120

R
范围语句，21
行最简阶梯形，159
余数，5，120
替换方法，9
根，123
行运算，158

S
科学计数法，76
脚本，1
集合函数，16
置换的符号，212
切片函数，8，12
张成，207
分割方法，13
语句，41
字符串函数，3
字符串类型，2
子串，8

T
表格，34
重言式，48
泰勒级数展开，110
项，95
终止条件，22
转置，166
真值表，42
类型，2
类型函数，3

U
唯一素因子分解定理，68
大写方法，9
上三角矩阵，214

V
有效论证，49
范德蒙德行列式，195
范德蒙德方程，195
范德蒙德矩阵，195
变量，3
向量空间，207

Z
零，123
零向量，201