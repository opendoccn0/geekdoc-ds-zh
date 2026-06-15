

# NumPy 编程

初学者快速入门指南

Ray Yao

# NumPy 练习

# 版权所有 © 2015 Ray Yao 团队
保留所有权利

未经作者事先书面许可，不得以任何形式或任何方式（电子、摄影或机械，包括影印、录制，或通过任何信息存储或检索系统）复制或传播本书的任何部分或全部。保留所有权利！
Ray Yao 团队

# 关于作者：Ray Yao 团队

- 美国 Zend 认证 PHP 工程师
- 美国 Sun 认证 JAVA 程序员
- 美国 Oracle 认证 SCWCD 开发者
- 美国 CompTIA 认证 A+ 专业人士
- 美国 Microsoft 认证 ASP.NET 专家
- 美国 Microsoft 认证 MCP 专业人士
- 美国 Microsoft 认证技术专家
- 美国 CompTIA 认证 NETWORK+ 专业人士

[www.amazon.com/author/ray-yao](http://www.amazon.com/author/ray-yao)

### Ray Yao 推荐书籍

- 高级 C++ 编程
- 高级 Java 编程
- Access 编程
- AngularJs 编程
- Asp.Net 编程
- BootStrap 编程
- C# 练习
- C# 编程
- C++ 练习
- C++ 编程
- Dart 编程
- Django 编程
- Erlang 编程
- Go 编程
- Html Css 练习
- Html Css 编程
- Java 练习
- Java 编程
- JavaScript 练习
- JavaScript 编程
- JQuery 练习
- JQuery 编程
- Jsp Servlets 编程
- Kotlin 编程
- Linux 命令行
- Linux 练习
- Lua 编程
- Matlab 编程
- Mongodb 编程
- MySql 编程
- Node.Js 编程
- Numpy 编程
- Perl 编程
- Php 练习
- Php MySql 编程
- PowerShell 编程
- Python 练习
- Python 编程
- R 编程
- React.Js 编程
- Ruby 编程
- Rust 编程
- Scala 编程
- Shell 脚本编程
- Swift 编程
- TypeScript 编程
- Visual Basic 练习
- Visual Basic 编程
- Vue,Js 编程
- Xml Json 编程

# 前言

“Numpy 编程与练习”涵盖了所有核心的 Numpy 知识。你可以快速轻松地学习 Numpy 的完整基础技能。本书包含许多适合初学者的实用示例，并提供了针对大学考试、工程师认证考试和求职面试考试的问题与解答。

# 学习 Numpy 的先决条件

在学习 Numpy 之前，你应该具备 Python 和数组的基础知识，因为 Numpy 是与 Python 和数组一起工作的。

# 目录

# 第 1 小时

- 什么是 NumPy？
- NumPy 有什么用？
- 安装 NumPy
- 设置 Python 编辑器
- 导入 NumPy 库
- NumPy 库的别名
- NumPy 数组
- 零维数组
- 一维数组
- 二维数组
- 三维数组

# 第 2 小时

- 高维数组
- 维度数量
- 访问数组元素
- 计算元素值
- 访问二维数组
- 最后一个索引
- NumPy 切片
- 默认切片
- 负数切片
- 二维数组切片 (1)
- 二维数组切片 (2)
- 二维数组切片 (3)

## 第 3 小时

- NumPy 数据类型
- 类型代码
- 检查数据类型
- 设置字符串数组
- 设置整数数组
- 转换整数类型
- 转换布尔类型
- 复制数组
- 数组的视图
- 检查关联性
- 数组形状 (1)
- 数组形状 (2)

# 第 4 小时

- 从一维重塑为二维
- 从二维重塑为三维
- 重塑要求
- 未知维度
- 数组展平
- 迭代一维数组
- 迭代二维数组
- 迭代三维数组
- nditer()
- 按步长迭代
- 枚举数组

# 第 5 小时

- 连接数组
- 轴，一个大问题
- 连接数组 (axis=0)
- 连接数组 (axis=1)
- 堆叠数组 (axis=0)
- 堆叠数组 (axis=1)
- 垂直连接数组
- 水平连接数组
- 将一维数组连接成三维数组
- 将二维数组连接成三维数组
- 对数字数组排序
- 对字符串数组排序

# 第 6 小时

- 分割数组
- 分割较少元素
- 访问分割后的数组
- 分割二维数组
- 垂直分割
- 水平分割
- 查找数组索引
- 偶数/奇数在哪里？
- 在某个位置搜索索引
- 搜索更多索引
- 通过布尔值过滤数组
- 通过条件过滤数组

# 第 7 小时

- NumPy ufuncs
- 检查 NumPy ufunc
- 创建我自己的 ufunc
- 算术 ufunc
- power(), mod(), remainder()
- trunc() & fix()
- around(), ceil(), floor()
- log2(), log10(), log()
- 任意底数的对数
- 数组求和
- 求和 & Axis=0
- 求和 & Axis=1

## 第 8 小时

- 累积和
- 数组差分
- 再次差分
- 数组乘积
- 数组乘积
- 乘积 & Axis=0
- 乘积 & Axis=1
- 累积乘积
- 数组商
- 最小公倍数
- 最大公约数
- 重新排列数组

# Numpy 问题与解答

- 问题
- 解答

## 推荐书籍

# 第 1 小时

## 什么是 NumPy？

NumPy（Numerical Python）是 Python 数值计算的开源扩展。此工具可用于存储和处理大型矩阵。它比 Python 自身的嵌套列表结构高效得多。它支持多维数组和矩阵运算。此外，它还提供了大量用于数组操作的数学库。NumPy 用于处理数组。

NumPy 的前身 Numeric 最初由 Jim Hugunin 和其他合作者开发。2005 年，他们通过结合另一个通用库 Numarray 的特性并添加其他扩展，成功地在 Numeric 基础上开发了 NumPy。最终，NumPy 形成了一种开源代码，并由许多合作者共同维护和开发。

Python 本身有列表和数组，但对于大数据处理，其结构存在一些缺点。Python 对多维数组和矩阵的支持不是很好，因此 NumPy 填补了这些空白，它提供了两个基本对象：Ndarray 和 Ufunc，适用于此类数据的数值计算。简而言之，NumPy 是一个 Python 库。

## NumPy 有什么用？

**NumPy 可以帮助你学习：**

1. 数据科学或机器学习
2. 线性代数积分插值、特殊函数。
3. 信号处理和图像处理。
4. 科学与工程计算
5. 常微分方程
6. 提供应用程序接口 (API)

**学习 NumPy 的先决条件**

在学习 NumPy 编程之前，你必须具备 Python 语言的知识。

### 安装 NumPy

1.  在安装 NumPy 之前，你需要在本地计算机上安装最新版本的 Python。Python 的下载链接是：
    https://www.python.org/

2.  下载 Python 安装程序后，你可以安装 Python。

    ![](img/8f1b93fb6681da3e27ed96412052e7d8_13_0.png)

3.  安装 Python 后，请重启你的计算机。
4.  测试 Python。请点击：
    Windows 系统 > 命令提示符 > 输入以下命令：
    C:\User\YourName>python

    ![](img/8f1b93fb6681da3e27ed96412052e7d8_13_1.png)

5.  如果你能看到 Python 版本，就意味着 Python 已经成功安装。

6.  安装 NumPy 的命令是：

    ```
    C:\User\YourName>pip install numpy
    ```

7.  请点击：
    Windows 系统 > 命令提示符 > 输入以下命令：
    C:\User\YourName>pip install numpy

    ![](img/8f1b93fb6681da3e27ed96412052e7d8_14_0.png)

8.  安装 NumPy 后，你可以看到：

    ![](img/8f1b93fb6681da3e27ed96412052e7d8_14_1.png)

9.  恭喜！NumPy 已成功安装！

### 设置 Python 编辑器

我们需要先设置 Python，以便它能作为 NumPy 编辑器使用。

1.  请点击：
    Python3.9 > IDLE (Python 3.9 64-bit) > 打开 Python 编辑器。

2.  请点击：
    Options > Configure IDLE > General > Open Edit Window > OK。

    ![](img/8f1b93fb6681da3e27ed96412052e7d8_15_0.png)

3.  重启 Python/NumPy 编辑器。
    恭喜！从现在起，你可以轻松地使用此编辑器来编辑你的 NumPy 程序。

### 导入 NumPy 库

在我们运行 NumPy 程序之前，我们需要导入 NumPy 库。

```
import numpy
```

#### 示例 1.1

```
import numpy
myArr = numpy.array([0, 1, 2, 3, 4, 5])
print(myArr)
```

### 输出：

[0 1 2 3 4 5]

### 解释：

“**import numpy**” 是一条 NumPy 命令，用于首先将 NumPy 库导入到当前程序中。

### NumPy 库的别名

我们通常使用 “np” 作为 NumPy 库的别名。
定义 “np” 的语法如下：

```
import numpy as np
```

#### 示例 1.2

```
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5])
print(myArr)
```

### 输出：

[0 1 2 3 4 5]

### 解释：

“import numpy as np” 将 “np” 定义为 NumPy 库的别名。

### NumPy 数组

创建 NumPy 数组的两种语法是：

| myArray = np.array([v1, v2, v3, ...]) | # 第一种语法 |
| --- | --- |
| myArray = np.arange( v1, v2 ) | # 第二种语法 |

arange(v1, v2) 返回从 v1 到 v2 -1 的数字。
例如，arange(1, 5) 返回 1, 2, 3, 4

#### 示例 1.3

```
import numpy as np
arr1 = np.array([0, 1, 2, 3, 4, 5])
print(arr1)
arr2 = np.arange( 0, 6 )    # 不包括 6
print(arr2)
```

### 输出：

[0 1 2 3 4 5]
[0 1 2 3 4 5]

### 解释：

“arr1=np.array([0, 1, 2, 3, 4, 5])” 创建一个 NumPy 数组 arr1。
“arr2 = np.arange( 0, 6 )” 创建一个 NumPy 数组 arr2。

### 零维数组

零维数组被称为标量，其元素只是一个值。
创建零维数组的语法是：

```
myArray = np.array(value)
```

#### 示例 1.4

```
import numpy as np
myArray = np.array(100)
print(myArray)
```

### 输出：

100

### 解释：

“np.array(100)” 创建一个值为 100 的零维数组。

### 一维数组

一维数组包含多个值。
创建一维数组的语法是：

```
myArray = np.array([value1, value2, value3......])
```

#### 示例 1.5

```
import numpy as np
myArray = np.array([0, 1, 2, 3, 4, 5])
print(myArray)
```

### 输出：

```
[0 1 2 3 4 5]
```

### 解释：

“np.array([0, 1, 2, 3, 4, 5])” 创建一个一维数组。

### 二维数组

二维数组包含多个一维数组。
创建二维数组的语法是：

```
myArray = np.array( [ [v1, v2, v3] , [v4, v5, v6] ] )
```

#### 示例 1.6

```
import numpy as np
myArray = np.array([[0, 1, 2], [3, 4, 5]])
print(myArray)
```

### 输出：

```
[[ 0 1 2 ]
 [ 3 4 5 ]]
```

### 解释：

“np.array([[0, 1, 2], [3, 4, 5]])” 创建一个二维数组。

### 三维数组

三维数组包含多个二维数组。
创建三维数组的语法是：

```
myArr = np.array( [[[v1, v2, v3] , [v4, v5, v6], [v7, v8, v9]]] )
```

#### 示例 1.7

```
import numpy as np
myArr = np.array([[[0,1,2], [3,4,5], [6,7,8]]])
print(myArr)
```

### 输出：

```
[[[0 1 2]
  [3 4 5]
  [6 7 8]]]
```

### 解释：

“np.array([[[0,1,2], [3,4,5], [6,7,8]]])” 创建一个三维数组。

# 第 2 小时

## 高维数组

定义更高维数组的语法是：

```
ndmin = number
```

“number” 表示数组的维度数。

### 示例 2.1

```
import numpy as np
arr3 = np.array([ 0, 1, 2, 3 ], ndmin=3)   # 定义 3d 数组
arr4 = np.array([ 0, 1, 2, 3 ], ndmin=4)   # 定义 4d 数组
arr5 = np.array([ 0, 1, 2, 3 ], ndmin=5)   # 定义 5d 数组
print(arr3)
print(arr4)
print(arr5)
```

### 输出：

```
[[[0 1 2 3]]]
[[[[0 1 2 3]]]]
[[[[[0 1 2 3]]]]]
```

### 解释：

“Ndmin = number” 可以定义更高维的数组。

## 维度数

检查数组维度数的语法是：

```
myArray.ndim
```

### 示例 2.2

```
import numpy as np
arr0 = np.array(100)    # 0d 数组
arr1 = np.array([0, 1, 2, 3, 4, 5])    # 1d 数组
arr2 = np.array([[0, 1, 2], [3, 4, 5,]])    # 2d 数组
arr3 = np.array([[[0,1,2], [3,4,5], [6,7,8]]])    # 3d 数组
print(arr0.ndim)
print(arr1.ndim)
print(arr2.ndim)
print(arr3.ndim)
```

### 输出：

0
1
2
3

### 解释：

“myArray.ndim” 可以检查数组的维度数。

## 访问数组元素

我们可以通过数组索引来访问数组元素。每个数组元素都有自己的索引。数组索引从 0 开始。
访问数组元素的语法是：

```
myArray[index]
```

### 示例 2.3

```
import numpy as np
myArray = np.array([10, 11, 12, 13, 14])
print(myArray[0])
print(myArray[3])
```

### 输出：

10
13

### 解释：

数组索引从 0 开始。
“myArray[0]” 访问第零个元素。
“myArray[3]” 访问第三个元素。

## 计算元素值

我们可以通过数组索引来计算数组元素的值。

### 示例 2.4

```
import numpy as np
myArray = np.array([10, 11, 12, 13, 14])
print(myArray[0] + myArray[3])
print(myArray[1] * myArray[2])
```

### 输出：

23
132

### 解释：

“myArray[0] + myArray[3]” 表示 “10+13”，返回 23
“myArray[1] * myArray[2]” 表示 “11*12”，返回 132
我们也可以使用减法或除法来计算元素的值。

## 访问二维数组

我们可以通过索引来访问二维数组。
二维数组包含多个行和列。
通过行和列访问二维数组的语法是：
`myArray[ row, col ]`

### 示例 2.5

```
import numpy as np
arr = np.array([[10,11,12,13,14], [15,16,17,18,19]])
print ('第 0 行第 3 列的值是: ', arr[0,3])
print ('第 1 行第 2 列的值是: ', arr[1,2])
```

### 输出：

第 0 行第 3 列的值是: 13
第 1 行第 2 列的值是: 17

### 解释：

数组索引从 0 开始。我们通过索引访问 “arr”：
“arr[0, 3]” 返回第 0 行第 3 列的值。
“arr[1, 2]” 返回第 1 行第 2 列的值。

## 最后一个索引

我们可以使用 “-1” 来表示最后一个索引。

```
myArray[-1, -1]    # 访问最后一行和最后一列
```

### 示例 2.6

```
import numpy as np
arr = np.array([[10,11,12,13,14], [15,16,17,18,19]])
print ('第 0 行最后一列的值是: ', arr[0,-1])
print ('最后一行第 2 列的值是: ', arr[-1,2])
print ('最后一行最后一列的值是: ', arr[-1,-1])
```

### 输出：

第 0 行最后一列的值是: 14
最后一行第 2 列的值是: 17
最后一行最后一列的值是: 19

### 解释：

“arr[-1,-1]” 可以访问最后一行和最后一列的元素。

## NumPy 切片

我们可以从一个索引到另一个索引获取部分元素。

```
[ start : end : step ]
```

“end”的值是索引减1。
“step”的默认值是1。

### 示例 2.7

```
import numpy as np
arr = np.array([10, 11, 12, 13, 14, 15, 16, 17, 18])
print(arr[ 2:7:2 ])
print(arr[ 2:7 ])
```

### 输出：

```
[12 14 16]
[12 13 14 15 16]
```

### 解释：

注意：“end”的值是索引减1。
“[ 2:7:2 ])”返回从索引2到索引7-1的元素，步长值为2。

## 默认切片

在 [ start : end : step ] 中，默认值为：

> “start”的默认值是第一个索引。
“end”的默认值是最后一个索引。
“step”的默认值是1

### 示例 2.8

```
import numpy as np
arr = np.array([10, 11, 12, 13, 14, 15, 16, 17, 18])
print(arr[ :5])
print(arr[5: ])
```

### 输出：

```
[10 11 12 13 14]
[15 16 17 18]
```

### 解释：

“arr[ :5]”返回从第一个索引到索引5-1的元素。
“arr[5: ]”返回从索引5到最后一个索引的元素。

## 负数切片

负数切片意味着从末尾开始引用索引。

```
arr[ -index1: -index2 ]
```

访问从 -index1 到 -index2-1 的元素，从末尾引用索引。

### 示例 2.9

```
import numpy as np
arr = np.array([10, 11, 12, 13, 14, 15, 16, 17, 18])
print(arr[-5 : -2])
print(arr[-7 : -3])
```

### 输出：

```
[14 15 16]
[12 13 14 15]
```

### 解释：

负数切片从末尾引用索引。
“arr[-5 : -2]”返回从 -index5 到 -index2-1 的元素。
“arr[-7 : -3]”返回从 -index7 到 -index3-1 的元素。

## 二维数组切片 (1)

切片二维数组的第一种语法是：

```
myArray[row1: row2, col1: col2]
```

“myArray[row1: row2, col1: col2]”访问从行 row1 到 row2-1，以及从列 col1 到 col2-1 的元素。

### 示例 2.10

```
import numpy as np
arr = np.array([[10, 11, 12, 13, 14], [15,16,17,18,19]])
print(arr[0:2, 2:4])
```

### 输出：

```
[[12 13]
 [17 18]]
```

### 解释：

“arr[0:2, 2:4]”返回从行0到行2-1，以及从列2到列4-1的元素。

## 二维数组切片 (2)

切片二维数组的第二种语法是：

```
myArray[row, col1:col2]
```

“myArray[row, col1:col2] ”访问指定行中，从列 col1 到 col2-1 的元素。

### 示例 2.11

```
import numpy as np
arr = np.array([[10, 11, 12, 13, 14], [15,16,17,18,19]])
print(arr[0, 1:4])
print(arr[1, 2:4])
```

### 输出：

```
[11 12 13]
[17 18]
```

### 解释：

“arr[0, 1:4]”返回行0中，从列1到列4-1的元素。
“arr[1, 2:4]”返回行1中，从列2到列4-1的元素。

## 二维数组切片 (3)

切片二维数组的第三种语法是：

```
myArray[row1: row2, col]
```

“myArray[row1: row2, col]”访问从行 row1 到 row2-1，以及指定列 col 中的元素。

### 示例 2.12

```
import numpy as np
arr = np.array([[10, 11, 12, 13, 14], [15,16,17,18,19]])
print(arr[0:2, 2])
print(arr[0:1, 3])
```

### 输出：

```
[12 17]
[13 ]
```

### 解释：

“arr[0:2, 2]”返回从行0到行2-1，在列2中的元素。
“arr[0:1, 3]”返回从行0到行1-1，在列3中的元素。

# 第3小时

## NumPy 数据类型

NumPy 数据类型可以用一个字符来描述。

| 字符 | 数据类型 |
| :--- | :--- |
| i | 整数或 int64 |
| b | 布尔值 |
| u | 无符号整数 |
| f | 浮点数 |
| c | 复数 |
| m | 时间增量 |
| > | 大于字符（大端字节序） |
| < | 小于字符（小端字节序） |
| \| | 不适用字节序 |
| M | 日期时间 |
| O | 对象 |
| S | 字符串 |
| U | Unicode |
| V | 空类型 |

### 类型代码

每个 NumPy 数据类型都有自己的类型代码。例如：
int64 的类型代码是“i8”，字符串的类型代码是“S”或“|S”

| 类型 | 类型代码 |
|---|---|
| int8, uint8 | i1, u1 |
| int16, uint16 | i2, u2 |
| int32, uint32 | i4, u4 |
| int64, uint64 | i8, u8 |
| float16 | f2 |
| float32 | f4 或 f |
| float64 | f8 或 d |
| float128 | f16 或 g |
| complex64, complex128, complex256 | c8, c16, c32 |
| bool | ? |
| object | 0 |
| string_ | S 或 \|S |
| unicode_ | U |

### 检查数据类型

检查数组数据类型的语法是：

```
myArray.dtype
```

#### 示例 3.1

```
import numpy as np
arr1 = np.array([10, 11, 12, 13])
print(arr1.dtype)
arr2 = np.array(['Matlab','in', '8', 'Hours'])
print(arr2.dtype)
```

### 输出：

```
int64
<U6
```

### 解释：

“arr1.dtype”和“arr2.dtype”返回数组的数据类型。
“int64”表示64位整数类型。
“<U6”表示此数组中每个无符号字符串不超过六个字符（Matlab in 8 Hours）。
“<”是小端字节序的符号。

### 设置字符串数组

设置数组数据类型的语法是：

```
dtype = 'datatype'
```

#### 示例 3.2

```
import numpy as np
myArr = np.array([10, 20, 30, 40], dtype='S')
print(myArr.dtype)
```

### 输出：

```
|S2
```

### 解释：

“dtype='S'”将数组的数据类型设置为字符串。
“|”符号表示此处不适用字节序符号。
“S2”表示数组数据类型是字符串，每个元素的大小为2字节。

### 设置整数数组

设置数组数据类型的语法是：

```
dtype = 'datatype'
```

#### 示例 3.3

```
import numpy as np
myArr = np.array([10, 11, 12, 13], dtype='i2')
print(myArr.dtype)
```

**输出：**
```
int16
```

**解释：**
“dtype='i2'”将 int16 设置为数组的数据类型。
“i2”是 int16 的类型代码。

### 转换整数类型

转换数组数据类型的语法是：

```
myArr.astype('data_type')
```

#### 示例 3.4

```
import numpy as np
myArr = np.array([0.99, 1.99, 2.99, 3.99])
arr = myArr.astype('i')
print(arr)
print(arr.dtype)
```

### 输出：

```
[0 1 2 3]
int32
```

### 解释：

“astype('i')”将数组转换为整数类型。
“int32”表示数组的数据类型已转换为整数类型。

### 转换布尔类型

转换数组数据类型的语法是：

```
myArr.astype('data_type')
```

#### 示例 3.5

```
import numpy as np
myArr = np.array([0, 1, 2, 3])
arr = myArr.astype(bool)
print(arr)
print(arr.dtype)
```

### 输出：

```
[False  True  True  True]
bool
```

### 解释：

“astype(bool)”将数组转换为布尔类型。
“bool”表示数组的数据类型已转换为布尔类型。

### 复制数组

复制数组的语法是：

```
array2 = array1.copy()
```

#### 示例 3.6

```
import numpy as np
arr1 = np.array([0, 1, 2, 3, 4])    # arr1 是原始数组
arr2 = arr1.copy()    # arr2 是新数组
arr2[0] = 100
print(arr1)
print(arr2)
```

### 输出：

```
[0 1 2 3 4]
[100 1 2 3 4]
```

### 解释：

“arr2 = arr1.copy()”将 arr1 复制到 arr2。
更改 arr2 不会影响 arr1。
更改 arr1 不会影响 arr2。

### 数组视图

创建数组视图的语法是：

```
array2 = array1.view()
```

#### 示例 3.7

```
import numpy as np
arr1 = np.array([0, 1, 2, 3, 4])    # arr1 是原始数组
arr2 = arr1.view()    # arr2 是视图
arr2[0] = 100
print(arr1)
print(arr2)
```

### 输出：

```
[100  1  2  3  4]
[100  1  2  3  4]
```

### 解释：

“arr2 = arr1.view()”从 arr1 创建一个视图 arr2。
更改 arr2 会影响 arr1。
更改 arr1 会影响 arr2。

### 检查关联性

“array.base”可以检查新数组和旧数组之间的关联性。
如果 newArray 是从 oldArray 复制而来，那么“newArray.base”将返回“None”。
如果 newArray 是 oldArray 的视图，那么“newArray.base”将返回一个新数组。

#### 示例 3.8

```
import numpy as np
myArr = np.array([0, 1, 2, 3, 4])
copyArr = myArr.copy()
viewArr = myArr.view()
print(copyArr.base)
print(viewArr.base)
```

### 输出：

```
None
[0 1 2 3 4]
```

### 解释：

“array.base”可以检查 newArray 和 oldArray 的关联性。

### 数组形状 (1)

数组形状是指数组中有多少行元素和多少列元素。
获取数组形状的语法是：

```
array.shape
```

#### 示例 3.9

```
import numpy as np
myArr = np.array([[0,1,2,3],[4,5,6,7],[2,4,6,8]])
print(myArr.shape)
```

### 输出：

```
(3, 4)
```

### 解释：

“myArr.shape”返回 (3, 4)，表示“myArr”有3行元素和4列元素。

### 数组形状 (2)

让我们再学习一个例子。

**示例 3.10**

```python
import numpy as np
myArr = np.array([1, 2, 3, 4, 5], ndmin=2)
print(myArr)
print('The array shape is:', myArr.shape)
```

**输出：**

```
[[1 2 3 4 5]]
The array shape is: (1, 5)
```

**解释：**

“**ndmin=2**” 设置了一个二维数组。
“**myArr.shape**” 返回形状 (1, 5)，这意味着 myArr 包含 1 行元素和 5 列元素。

# 第 4 小时

## 从一维重塑为二维

数组重塑意味着修改数组的形状。
从一维数组重塑为二维数组的语法是：

```python
2dArray = 1dArray.reshape(rows, columns)
```

### 示例 4.1

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11])
newArr = myArr.reshape(3, 4)
print(newArr)
```

### 输出：

```
[[ 0  1  2  3]
 [ 4  5  6  7]
 [ 8  9 10 11]]
```

### 解释：

“myArr.reshape(3, 4)” 将一维数组重塑为二维数组，该数组包含 3 行元素和 4 列元素。

## 从二维重塑为三维

从一维数组重塑为三维数组的语法是：

```python
3dArray = 1dArray.reshape( layers, rows, columns )
```

参数 “layers” 表示三维数组将包含的数组数量。

### 示例 4.2

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11])
newArr = myArr.reshape(2, 2, 3)
print(newArr)
```

### 输出：

```
[[[ 0  1  2]
  [ 3  4  5]]
 [[ 6  7  8]
  [ 9 10 11]]]
```

### 解释：

结果是一个三维数组，它包含两个二维数组，每个二维数组有 2 行元素和 3 列元素。

## 重塑要求

数组重塑的要求是：

> 原始数组中的元素数量必须等于各维度大小的乘积。

### 示例 4.3

给定 arr([1,2,3,4,5,6,7,8,9,10,11,12]) 总共有 **12** 个元素：

当将其重塑为二维数组时：我们可以使用：

```python
arr.reshape( 2, 6 )    # 2*6=**12**
arr.reshape( 3, 4 )    # 3*4=**12**
arr.reshape( 4, 3 )    # 4*3=**12**
```

......

当将其重塑为三维数组时：我们可以使用：

```python
arr.reshape( 1, 3, 4 )    # 1*3*4=**12**
arr.reshape( 2, 3, 2 )    # 2*3*2=**12**
arr.reshape( 3, 2, 2 )    # 3*2*2=**12**
```

......

如果各维度大小的乘积不等于原始数组中的元素数量，重塑将导致错误。

## 未知维度

如果我们在重塑方法中不指定某个维度的确切数字，我们可以使用 “-1” 作为参数。NumPy 会自动计算这个数字。有三种语法：

| arr.reshape( **-1**, rows, columns ) |
| arr.reshape( layer, **-1**, columns ) |
| arr.reshape( layer, rows, **-1** ) |

### 示例 4.4

```python
import numpy as np
myArr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12])
newArr = myArr.reshape( -1, 2, 3 )
print(newArr)
```

### 输出：

```
[[[ 1 2 3]
  [ 4 5 6]]
 [[ 7 8 9]
  [10 11 12]]]
```

### 解释：

“reshape( **-1**, 2, 3 )” 设置了一个未知维度，NumPy 可以自动计算维度。

## 展平数组

展平数组意味着将多维数组重塑为一维数组。
将数组重塑为一维数组的语法是：

```python
myArr.reshape(-1)
```

### 示例 4.5

```python
import numpy as np
myArr = np.array([[1,2,3], [4,5,6], [7,8,9]])
newArr = myArr.reshape(-1)
print(newArr)
```

### 输出：

```
[1 2 3 4 5 6 7 8 9]
```

### 解释：

“myArr” 是一个二维数组。
“myArr.reshape(-1)” 使用参数 “-1” 将二维数组重塑为一维数组。

## 遍历一维数组

遍历一维数组中所有元素的语法是：

```python
for num in myArray
```

### 示例 4.6

```python
import numpy as np
myArr = np.array([10, 11, 12])
for num in myArr:
    print(num)
```

### 输出：

```
10
11
12
```

### 解释：

myArr 是一个一维数组。
“for n in myArr:” 遍历 myArr 中的每个元素，并将每个元素值存储在变量 “num” 中。

## 遍历二维数组

遍历二维数组中所有元素的语法是：

```python
for num in myArray
```

### 示例 4.7

```python
import numpy as np
myArr = np.array([[10, 11, 12], [13, 14, 15]])
for num in myArr:
    print(num)
```

### 输出：

```
[10 11 12]
[13 14 15]
```

### 解释：

myArr 是一个二维数组。
“for n in myArr:” 遍历 myArr 中的每个元素，并将每个元素值存储在变量 “num” 中。

## 遍历三维数组

遍历三维数组中所有元素的语法是：

```python
for num in myArray
```

### 示例 4.8

```python
import numpy as np
myArr=np.array([[[10,11,12],[13,14,15]],[[16,17,18],[19,20,21]]])
for num in myArr:
    print(num)
```

### 输出：

```
[[10 11 12]
[13 14 15]]
[[16 17 18]
[19 20 21]]
```

### 解释：

myArr 是一个三维数组。
**“for n in myArr:”** 遍历 myArr 中的每个元素，并将每个元素值存储在变量 “num” 中。

## nditer()

要获取每个实际元素值（标量），我们可以使用 nditer() 遍历数组中的所有元素。语法是：

```python
nditer(myArray)
```

### 示例 4.9

```python
import numpy as np
myArr = np.array([[10, 11, 12], [13, 14, 15]])
for num in np.nditer(myArr):    # myArr 是一个二维数组
    print(num)
```

### 输出：

```
10
11
12
13
14
15
```

### 解释：

“for num in np.nditer(myArr):” 遍历 myArr 中的每个元素，并返回每个元素的实际值（标量）。

### 示例 4.10

```python
import numpy as np
myArr=np.array([[[10,11,12],[13,14,15]],[[16,17,18],[19,20,21]]])
for num in np.nditer(myArr):    # myArr 是一个三维数组
    print(num)
```

### 输出：

```
10
11
12
13
14
15
16
17
18
19
20
21
```

### 解释：

“for num in np.nditer(myArr):” 遍历 myArr 中的每个元素，并返回每个元素的实际值（标量）。

## 带步长的遍历

带步长的遍历主要用于二维数组。
步长的语法是：

```python
nditer( myArr[ :,: :step ] )
```

### 示例 4.11

```python
import numpy as np
myArr = np.array([[10, 11, 12, 13], [14, 15, 16, 17]])
for num in np.nditer(myArr[:,: :2]):
    print(num)
```

### 输出：

```
10
12
14
16
```

### 解释：

“nditer(myArr[:,: :2])” 设置了一个步长，NumPy 通过它遍历数组的每个标量元素，每一步跳过 1 个元素。

## 枚举数组

我们可以为数组中的每个元素指定一个序列号。

```python
ndenumerate(myArray)
```

### 示例 4.12

```python
import numpy as np
myArr = np.array([0, 1, 2, 3])
for id, num in np.ndenumerate(myArr):
    print(id, num)
```

### 输出：

```
(0,) 0
(1,) 1
(2,) 2
(3,) 3
```

### 解释：

“ndenumerate(myArr)” 为 myArr 中的每个元素指定了序列号。

# 第 5 小时

## 连接数组

连接数组意味着将两个或多个数组的元素连接成一个单一数组。
连接数组的语法是：

```python
np.concatenate((array1, array2))
```

### 示例 5.1

```python
import numpy as np
a1 = np.array([0, 1, 2])
a2 = np.array([3, 4, 5])
myArr = np.concatenate((a1, a2))
print(myArr)
```

### 输出：

```
[0 1 2 3 4 5]
```

### 解释：

“np.concatenate((a1, a2))” 将 array1 和 array2 中的元素连接成一个单一数组。

## 轴，一个大问题

连接两个数组时，我们将使用一个参数 “axis”。

```python
axis = 0   # 垂直连接两个数组
axis = 1   # 水平连接两个数组
```

### 示例 5.2

假设有两个二维数组将被连接：

| 数组1 | 数组2 |
| :--- | :--- |
| [1, 2] | [5, 6] |
| [3, 4] | [7, 8] |

#### 当 axis = 0 时

“axis = 0” 意味着垂直连接两个数组。
第 1 项是 [1,2]，第 2 项是 [3,4]，第 3 项是 [5,6]，第 4 项是 [7,8]。结果将是：[1,2][3,4][5,6][7,8]。

#### 当 axis = 1 时

“axis = 1” 意味着水平连接两个数组。
第 1 项是 [1,2]，第 2 项是 [5,6]，第 3 项是 [3,4]，第 4 项是 [7,8]。结果将是：[1,2][5,6][3,4][7,8]。

## 连接数组 (axis=0)

连接两个数组的第一种语法是：

```python
np.concatenate((array1, array2), axis=0)
```

### 示例 5.3

```python
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.concatenate((a1, a2), axis=0)
print(myArr)
```

### 输出：

```
[[11 12 13]
 [14 15 16]
 [21 22 23]
 [24 25 26]]
```

### 解释：

“np.concatenate((a1, a2), axis=0)” **垂直**连接两个数组，因为参数 “axis = 0”。

## 沿轴连接数组 (axis=1)

连接两个数组的第二种语法是：

```
np.concatenate((array1, array2), axis=1)
```

### 示例 5.4

```
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.concatenate((a1, a2), axis=1)
print(myArr)
```

### 输出：

```
[[11 12 13 21 22 23]
 [14 15 16 24 25 26]]
```

### 解释：

“np.concatenate((a1, a2), axis=1)” **水平地**连接两个数组，这是因为参数 “axis = 1”。
注意：如果未明确指定 axis，其默认值为 0。

## 堆叠数组 (axis=0)

stack() 可以连接两个数组，但它将两个 1-d 数组连接成一个 2-d 数组，并将两个 2-d 数组连接成一个 3-d 数组。
堆叠两个数组的第一种语法是：

```
np.stack((array1, array2), axis=0)
```

### 示例 5.5

```
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.stack((a1, a2), axis=0)
print(myArr)
```

### 输出：

```
[[[11 12 13]
  [14 15 16]]
 [[21 22 23]
  [24 25 26]]]
```

### 解释：

“np.stack((a1, a2), axis=0)” **垂直地**连接两个数组，这是因为参数 “axis = 0”。

## 堆叠数组 (axis=1)

stack() 可以连接两个数组，但它将两个 1-d 数组连接成一个 2-d 数组，并将两个 2-d 数组连接成一个 3-d 数组。
堆叠两个数组的第二种语法是：

```
np.stack((array1, array2), axis=1)
```

### 示例 5.6

```
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.stack((a1, a2), axis=1)
print(myArr)
```

### 输出：

```
[[[11 12 13]
  [21 22 23]]
 [[14 15 16]
  [24 25 26]]]
```

### 解释：

“np.stack((a1, a2), axis=1)” **水平地**连接两个数组，这是因为参数 “axis = 1”。

## 垂直连接数组

vstack() 可以垂直连接两个数组。语法是：

```
np.vstack((array1, array2))
```

### 示例 5.7

```
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.vstack((a1, a2))
print(myArr)
```

### 输出：

```
[[11 12 13]
 [14 15 16]
 [21 22 23]
 [24 25 26]]
```

### 解释：

“np.vstack((a1, a2))” 垂直连接两个数组。

## 水平连接数组

hstack() 可以水平连接两个数组。语法是：

```
np.hstack((array1, array2))
```

### 示例 5.8

```
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.hstack((a1, a2))
print(myArr)
```

### 输出：

```
[[11 12 13 21 22 23]
 [14 15 16 24 25 26]]
```

### 解释：

“np.hstack((a1, a2))” 水平连接两个数组。

## 将 1d 数组连接成 3d 数组

我们可以将两个 1d 数组连接成一个 3d 数组。语法是：

```
np.dstack((array1,array2))
```

默认情况下，“dstack()” 水平连接两个数组。

### 示例 5.9

```
import numpy as np
a1 = np.array([11,12,13])    # 1d 数组
a2 = np.array([14,15,16])    # 1d 数组
myArr = np.dstack((a1,a2))
print(myArr)
```

### 输出：

```
[[[11 14]
  [12 15]
  [13 16]]]
```

### 解释：

结果 “myArr” 是一个 3d 数组。
“np.dstack((a1,a2))” 将两个 1d 数组连接成一个 3d 数组。

## 将 2d 数组连接成 3d 数组

我们可以将两个 2d 数组连接成一个 3d 数组。语法是：

```
np.dstack((array1,array2))
```

默认情况下，“dstack()” 水平连接两个数组。

### 示例 5.10

```
import numpy as np
a1 = np.array([[11],[12],[13]])    # 2d 数组
a2 = np.array([[14],[15],[16]])    # 2d 数组
myArr = np.dstack((a1,a2))
print(myArr)
```

### 输出：

```
[[[11 14]]
 [[12 15]]
 [[13 16]]]
```

### 解释：

结果 “myArr” 是一个 3d 数组。
“np.dstack((a1,a2))” 将两个 2d 数组连接成一个 3d 数组。

## 数字数组排序

sort() 可以对数组的所有元素进行排序。
对数字数组排序的语法是：

```
np.sort(array)
```

### 示例 5.11

```
import numpy as np
myArr = np.array([[ 2, 0, 3, 1 ], [ 7, 5, 6, 4 ]])
print(np.sort(myArr))
```

### 输出：

```
[[ 0 1 2 3 ]
 [ 4 5 6 7 ]]
```

### 解释：

“np.sort(myArr)” 对 myArr 中的所有数字元素进行排序。

## 字符串数组排序

sort() 可以对数组的所有元素进行排序。
对字符串数组排序的语法是：

```
np.sort(array)
```

### 示例 5.12

```
import numpy as np
myArr = np.array(['dove', 'buffalo', 'antilope','camel'])
print(np.sort(myArr))
```

### 输出：

[ 'antilope' 'buffalo' 'camel' 'dove' ]

### 解释：

“np.sort(myArr)” 对 myArr 中的所有字符串元素进行排序。

# 第 6 小时

## 拆分数组

拆分数组意味着将一个数组分解成多个数组。
拆分一个数组的语法是：

```
array_split( array, number )
```

参数 “number” 表示将拆分成多少个数组。

### 示例 6.1

```
import numpy as np
myArr = np.array([10, 20, 30, 40, 50, 60])
arr = np.array_split(myArr, 3)
print(arr)
```

### 输出：

[array([10, 20]), array([30, 40]), array([50, 60])]

### 解释：

“np.array_split(myArr, 3)” 将 myArr 拆分成三个数组。

## 拆分较少元素

如果数组元素不足以均匀拆分，NumPy 会自动调整它们。

### 示例 6.2

```
import numpy as np
myArr = np.array([10, 20, 30, 40, 50, 60])
arr = np.array_split(myArr, 4)
print(arr)
```

### 输出：

[array([10, 20]), array([30, 40]), array([50]), array([60])]

### 解释：

“np.array_split(myArr, 4)” 将 myArr 拆分成 4 个数组，但最后两个数组只有一个元素。因为 NumPy 可以自动调整它们。

## 访问拆分后的数组

我们可以访问已拆分的数组。语法是：

```
arr[index]    # arr 是一个已拆分的数组
```

### 示例 6.3

```
import numpy as np
myArr = np.array([10, 20, 30, 40, 50, 60])
arr = np.array_split(myArr, 3)
print(arr)
print(arr[0])
print(arr[1])
print(arr[2])
```

### 输出：

```
[array([10, 20]), array([30, 40]), array([50, 60])]
[10 20]
[30 40]
[50 60]
```

### 解释：

“arr[0], arr[1], arr[2]” 访问三个拆分数组的元素。

## 拆分 2-D 数组

拆分一个 2-d 数组的语法是：

```
array_split( array, number )
```

参数 “number” 表示将拆分成多少个数组。

### 示例 6.4

```
import numpy as np
myArr = np.array([[1, 2], [3, 4], [5, 6], [7, 8]])    # 2d 数组
arr = np.array_split(myArr, 2)
print(arr)
```

### 输出：

[array([[1, 2], [3, 4]]),
 array([[5, 6], [7, 8]])]

### 解释：

“np.array_split(myArr, 2)” 将 myArr 拆分成两个数组。

## 垂直拆分

我们可以垂直拆分一个数组。
垂直拆分一个数组的语法是：

```
vsplit(array, number)
```

参数 “number” 表示将拆分成多少个数组。

### 示例 6.5

```
import numpy as np
myArr = np.array([[1, 2], [3, 4], [5, 6], [7, 8]])    # 2d 数组
arr = np.vsplit(myArr, 2)
print(arr)
```

### 输出：

[ array([[1, 2], [3, 4]]), array([[5, 6], [7, 8]]) ]

### 解释：

“np.vsplit(myArr, 2)” 将 myArr 垂直拆分成 2 个数组。

## 水平拆分

我们可以水平拆分一个数组。
水平拆分一个数组的语法是：

```
hsplit(array, number)
```

参数 “number” 表示将拆分成多少个数组。

### 示例 6.6

```
import numpy as np
myArr = np.array([[1, 2], [3, 4], [5, 6], [7, 8]])    # 2d 数组
arr = np.hsplit(myArr, 2)
print(arr)
```

### 输出：

[ array([[1],[3],[5],[7]]),
  array([[2],[4],[6],[8]]) ]

### 解释：

“np.hsplit(myArr, 2)” 将 myArr 水平拆分成 2 个数组。

## 查找数组索引

我们可以通过元素值找出匹配的索引，并返回一个包含匹配索引的新数组。
找出匹配索引的语法是：

```
where(array == value)
```

### 示例 6.7

```
import numpy as np
myArr = np.array([0, 3, 2, 3, 4, 5, 3])
arr = np.where(myArr == 3)
print(arr)
```

### 输出：

(array([1, 3, 6]),)

### 解释：

“np.where(myArr == 3)” 找出所有值为 3 的索引，并返回一个元素为匹配索引的新数组，这也意味着值 3 出现在索引 1、3 和 6 处。

## 偶数/奇数位于何处？

我们可以找出偶数或奇数所在的索引位置。

**示例 6.8**

```python
import numpy as np
myArr = np.array([10, 55, 21, 62, 29, 75, 36, 98])
even = np.where(myArr%2==0)
print(even)
odd = np.where(myArr%2==1)
print(odd)
```

**输出：**

(array([0, 3, 6, 7]),)
(array([1, 2, 4, 5]),)

**解释：**

“**where(myArr%2==0)**” 找出偶数所在的索引位置。
“**where(myArr%2==1)**” 找出奇数所在的索引位置。

## 在指定位置搜索索引

在一个已排序的数组中，我们可以使用一个不在当前数组中的值来搜索索引。语法如下：

```
searchsorted( array, value )
```

### 示例 6.9

```python
import numpy as np
myArr = np.array([24, 35, 46, 57, 68])
arr1 = np.searchsorted(myArr, 45)
arr2 = np.searchsorted(myArr, 47)
print(arr1)
print(arr2)
```

### 输出：

2

3

### 解释：

“searchsorted(myArr, 45)” 找出值为 45 的索引。虽然原始数组中没有 45，但其索引应为 2。

“searchsorted(myArr, 47)” 找出值为 47 的索引。虽然原始数组中没有 47，但其索引应为 3。

## 搜索多个索引

我们可以同时搜索多个索引。
搜索多个索引的语法如下：

```
searchsorted( array, [v1, v2, v3,...] )
```

### 示例 6.10

```python
import numpy as np
myArr = np.array([13, 24, 35, 46, 57, 68, 79])
arr = np.searchsorted(myArr, [15, 45, 65])
print(arr)
```

### 输出：

[ 1 3 5 ]

### 解释：

“searchsorted(myArr, [15, 45, 65])” 根据三个指定的值同时搜索三个索引。

## 通过布尔值筛选数组

我们可以使用布尔值来筛选数组的元素。
如果值为真，则显示该元素。
如果值为假，则不显示该元素。

### 示例 6.11

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5])
arr = myArr[[True, False, True, False, False, True]]
print(arr)
```

### 输出：

[ 0 2 5 ]

### 解释：

“myArr[[True, False, True, False, False, True]]” 是一个筛选器，它是一个与数组索引对应的布尔列表。只有对应真值的元素才能被显示。

## 通过条件筛选数组

我们可以使用条件来筛选数组的元素。
如果值满足条件，则显示该元素。
如果值不满足条件，则不显示该元素。

### 示例 6.12

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5])
filter = myArr >= 3    # 如果满足条件则返回真
arr = myArr[filter]
print(filter)
print(arr)
```

### 输出：

[False False False  True  True  True]
[ 3 4 5 ]

### 解释：

“myArr >= 3” 设定了一个条件，只有满足此条件的元素才能被显示。

# 第 7 小时

## NumPy ufuncs

“ufuncs” 意为“通用函数”，实际上是 NumPy 函数。“ufuncs” 用于实现向量化，以快速运行 NumPy 程序。我们可以将“ufunc”视为 NumPy 的内置函数。

### 示例 7.1

```python
import numpy as np
list1 = [10, 20, 30, 40]
list2 = [80, 70, 60, 50]
list3 = np.add(list1, list2)
print(list3)
```

### 输出：

[90 90 90 90]

### 解释：

“add()” 是一个 NumPy ufunc。
“np.add(list1, list2)” 表示 list1 加上 list2。

## 检查 NumPy ufunc

我们可以检查一个函数是否是 NumPy ufunc。

```
type(np.function_name)
```

如果 type() 返回 <class 'numpy.ufunc'>，则证明该函数是一个 ufunc。

### 示例 7.2

```python
import numpy as np
print(type(np.add))
print(type(np.subtract))
print(type(np.multiply))
print(type(np.divide))
```

### 输出：

<class 'numpy.ufunc'>
<class 'numpy.ufunc'>
<class 'numpy.ufunc'>
<class 'numpy.ufunc'>

### 解释：

结果为 <class 'numpy.ufunc'>，这证明了 add()、subtract()、multiply() 和 divide() 都是 NumPy ufuncs。

## 创建自定义 ufunc

创建自定义 ufunc 的步骤如下：

1.  定义一个普通的、自定义的 Python 函数。
2.  将此函数添加到 NumPy ufunc 库中。语法如下：

```
frompyfunc(myFunction, number1, number2)
```

“number1” 表示输入数组的数量。
“number2” 表示输出数组的数量。

### 示例 7.3

```python
import numpy as np
def myMultiply(a, b):    # 定义自定义函数
    return a*b
myMultiply = np.frompyfunc(myMultiply, 2, 1)
print(myMultiply([0, 1, 2, 3, 4 ], [5, 6, 7, 8, 9]))
```

### 输出：

[ 0 6 14 24 36 ]

### 解释：

“np.frompyfunc(myMultiply, 2, 1)” 将 myMultiply() 添加到 NumPy ufunc 库中。两个输入数组，一个输出数组。

## 算术 ufunc

“算术 ufunc” 指的是 add()、subtract()、multiply()、divide()。

### 示例 7.4

```python
import numpy as np
arr1 = np.array([10,20,30])
arr2 = np.array([1, 2, 3])
a = np.add(arr1, arr2)
s = np.subtract(arr1, arr2)
m = np.multiply(arr1, arr2)
d = np.divide(arr1, arr2)
print(a)
print(s)
print(m)
print(d)
```

### 输出：

[11 22 33]
[ 9 18 27]
[10 40 90]
[10. 10. 10.]

### 解释：

以上示例是简单的算术计算。

## power()、mod()、remainder()

power() 函数将 array1 的值提升到 array2 的值的幂次。
mod() 和 remainder() 获取 array1 的值除以 array2 的值后的余数。

### 示例 7.5

```python
import numpy as np
arr1 = np.array([10,10,10])
arr2 = np.array([2, 3, 4])
p = np.power(arr1, arr2)
m = np.mod(arr1, arr2)
r = np.remainder(arr1, arr2)
print(p)
print(m)
print(r)
```

### 输出：

[100 1000 10000 ]
[ 0 1 2 ]
[ 0 1 2 ]

### 解释：

以上示例是简单的算术计算。

## trunc() 和 fix()

“trunc() 和 fix()” 移除小数部分并返回最接近零的数字。语法如下：

```
trunc([ floating_numbers ])
fix([ floating_numbers ])
```

### 示例 7.6

```python
import numpy as np
t = np.trunc([-2.71828, 2.71828])
f = np.fix([-2.71828, 2.71828])
print(t)
print(f)
```

### 输出：

[-2. 2.]
[-2. 2.]

### 解释：

“trunc([-2.71828, 2.71828])” 和 “fix([-2.71828, 2.71828])” 移除小数部分并返回一个新的、最接近零的浮点数。

## around()、ceil()、floor()

关于 NumPy 算术函数 around()、ceil() 和 floor()：

> around() 返回四舍五入后的值。
ceil() 返回大于自身的最小整数。
floor() 返回小于自身的最大整数。

### 示例 7.7

```python
import numpy as np
a = np.around(7.555, 2)   # “2” 表示保留两位小数
c = np.ceil(7.555)
f = np.floor(7.555)
print(a)
print(c)
print(f)
```

### 输出：

7.56
8.0
7.0

### 解释：

Python 中有类似的函数。

## log2()、log10()、log()

关于 NumPy 算术函数 log2()、log10() 和 log()：

```
log2(array)    # 执行以 2 为底的对数
log10(array)   # 执行以 10 为底的对数
log(array)     # 执行以 e 为底的对数
```

### 示例 7.8

```python
import numpy as np
arr = np.arange(1,4)    # 范围是从 1 到 3
print(np.log2(arr))
print(np.log10(arr))
print(np.log(arr))
```

### 输出：

```
[0.         1.         1.5849625]
[0.         0.30103    0.47712125]
[0.         0.69314718 1.09861229]
```

### 解释：

log2()、log10() 和 log() 分别执行以 2 为底、以 10 为底和以 e 为底的对数运算。

## 任意底数的对数

如果对数的底数是任意值，我们需要在代码开头使用“from math import log”。语法如下：

```
from math import log
......
math.log(number, base)
```

### 示例 7.9

```python
from math import log
import numpy as np
print( log(16, 4) )    # 底数为 4
```

### 输出：

2.0

### 解释：

“from math import log” 有助于计算任意底数的对数。
“log(16, 4)” 是一个以 4 为底的对数。

## 数组求和

我们可以获取多个数组中所有元素值的总和。

```
sum( [array1, array2, array3] )
```

### 示例 7.10

```python
import numpy as np
a1 = np.array([10, 20, 30])
a2 = np.array([10, 20, 30])
a3 = np.array([10, 20, 30])
myArr = np.sum([a1, a2, a3])
print(myArr)
```

### 输出：

180

### 解释：

三个数组中所有元素值的总和来自 3*(10+20+30)。

## 求和与轴=0

参数“axis=0”可以使NumPy**垂直**地对多个数组中的元素值进行求和。

### 示例 7.11

```python
import numpy as np
a1 = np.array([1, 2, 3])
a2 = np.array([4, 5, 6])
myArr = np.sum([a1, a2], axis=0)
print(myArr)
```

### 输出：

[ 5 7 9 ]

### 解释：

由于“axis=0”，“**np.sum([a1, a2], axis=0)**”垂直地对两个数组中的元素值进行求和。

## 求和与轴=1

参数“axis=1”可以使NumPy**水平**地对多个数组中的元素值进行求和。

### 示例 7.12

```python
import numpy as np
a1 = np.array([1, 2, 3])
a2 = np.array([4, 5, 6])
myArr = np.sum([a1, a2], axis=1)
print(myArr)
```

### 输出：

[ 6 15 ]

### 解释：

由于“axis=1”，“**np.sum([a1, a2], axis=1)**”水平地对两个数组中的元素值进行求和。

# 第8小时

## 累积求和

“累积求和”是一种特殊的加法，其运算方式如下：
(1) (1+2) (1+2+3) (1+2+3+4) (1+2+3+4+5)……
累积求和的语法是：

```python
cumsum(array)
```

### 示例 8.1

```python
import numpy as np
myArr = np.array([10, 20, 30, 40])
arr = np.cumsum(myArr)
print(arr)
```

### 输出：

[ 10 30 60 100 ]

### 解释：

“np.cumsum(myArr)”对每个元素进行累积求和。
计算过程如下：
[ (10) (10+20) (10+20+30) (10+20+30+40) ]

## 数组差值

获取数组差值的语法是：

```python
diff(myArr)
```

计算规则是：“下一个元素 - 上一个元素”
例如，给定一个数组 [1, 3, 8]，我们可以这样得到差值：
3-1=2, 8-3=5，最终结果是 [ 2 5 ]。

### 示例 8.2

```python
import numpy as np

myArr = np.array([2, 5, 6, 8])

arr = np.diff(myArr)

print(arr)
```

### 输出：

[ 3 1 2 ]

### 解释：

“np.diff(myArr)”返回myArr的差值。
计算过程是：5-2=3, 6-5=1, 8-6=2。
结果是 [ 3 1 2 ]。

## 重复差值

重复获取差值的语法是：

```python
diff(myArr, n = number)
```

参数“number”是重复的次数。
例如，给定一个数组 [1, 3, 8]，**n=2**。我们这样获取差值：
3-1=2, 8-3=5，返回 [2 5]。然后，5-2=3，最终结果是 [ 3 ]

### 示例 8.3

```python
import numpy as np
myArr = np.array([2, 5, 6, 8])
arr = np.diff(myArr, n=2)
print(arr)
```

### 输出：

[ -2 1]

### 解释：

**“diff(myArr, n=2)”** 对myArr的差值进行两次计算。
计算过程是：5-2=3, 6-5=1, 8-6=2，返回 [3 1 2]。
然后，1-3=-2, 2-1=1。结果是 [ -2 1]。

## 数组乘积

获取数组中所有元素值乘积的语法是：

```python
prod(array)
```

### 示例 8.4

```python
import numpy as np
myArr = np.array([10, 20, 30, 40])
num = np.prod(myArr)    # 10*20*30*40
print(num)
```

### 输出：

240000

### 解释：

“np.prod(myArr)”返回myArr中所有元素值的乘积。
计算过程如下：
240000 = 10x20x30x40

## 多个数组的乘积

我们可以获取多个数组中所有元素值的乘积。语法是：

```python
product = product1 * product2 * product3......
```

### 示例 8.5

```python
import numpy as np
a1 = np.array([1, 2, 3])
a2 = np.array([4, 5, 6])
num = np.prod([a1, a2])    # 1*2*3*4*5*6
print(num)
```

### 输出：

720

### 解释：

“np.prod([a1, a2])”返回a1和a2中所有元素值的乘积。计算过程如下：
720 = 1*2*3*4*5*6

## 乘积与轴=0

参数“axis=0”可以使NumPy**垂直**地对多个数组中的元素值进行乘积运算。

### 示例 8.6

```python
import numpy as np
a1 = np.array([1, 2, 3])
a2 = np.array([4, 5, 6])
myArr = np.prod([a1, a2], axis=0)
print(myArr)
```

### 输出：

[ 4 10 18 ]

### 解释：

由于“axis=0”，“np.prod([a1, a2], axis=0)”垂直地对两个数组中的元素值进行乘积运算。

## 乘积与轴=1

参数“axis=1”可以使NumPy**水平**地对多个数组中的元素值进行乘积运算。

### 示例 8.7

```python
import numpy as np
a1 = np.array([1, 2, 3])
a2 = np.array([4, 5, 6])
myArr = np.prod([a1, a2], axis=1)
print(myArr)
```

### 输出：

[ 6 120 ]

### 解释：

由于“axis=1”，“np.prod([a1, a2], axis=1)”水平地对两个数组中的元素值进行乘积运算。

## 累积乘积

“累积乘积”是一种特殊的乘法，其运算方式如下：(1) (1x2) (1x2x3) (1x2x3x4) (1x2x3x4x5)......
累积乘积的语法是：

```python
cumprod(array)
```

### 示例 8.8

```python
import numpy as np
myArr = np.array([1, 2, 3, 4])
arr = np.cumprod(myArr)
print(arr)
```

### 输出：

[ 1 2 6 24 ]

### 解释：

“np.cumprod(myArr)”对每个元素进行累积乘积。
计算过程如下：
[ (1) (1X2) (1X2X3) (1X2X3X4) ]

## 数组的商

获取数组的商和余数的语法是：

```python
divmod( array, divisor)
```

### 示例 8.9

```python
import numpy as np
arr = np.arange(2,7)    # 创建一个数组 arr[ 2,3,4,5,6 ]
print(divmod(arr, 2))
```

### 输出：

(array([1, 1, 2, 2, 3]), array([0, 1, 0, 1, 0]))

### 解释：

“divmod(arr, 2)”返回一个数组的商和余数。
“np.arange(2,7)”创建一个数组 arr[2,3,4,5,6]
计算过程如下：
[2,3,4,5,6] / 2 返回：
商是 [1, 1, 2, 2, 3]
余数是 [0, 1, 0, 1, 0]

## 最小公倍数

最小公倍数（LCM）是数组中所有元素的最小公倍数。
获取最小公倍数的语法是：

```python
lcm.reduce(array)
```

### 示例 8.10

```python
import numpy as np
myArr = np.array([2, 5, 8])
num = np.lcm.reduce(myArr)
print(num)
```

### 输出：

40

### 解释：

“lcm.reduce(myArr)”返回最小公倍数 40。
计算过程如下：
2x20=40, 5x8=40, 8x6=40。

## 最大公约数

最大公约数（GCD）是数组中所有元素的最大公约数。
获取最大公约数的语法是：

```python
gcd.reduce(array)
```

### 示例 8.11

```python
import numpy as np
myArr = np.array([12, 6, 21, 9, 24])
num = np.gcd.reduce(myArr)
print(num)
```

### 输出：

3

### 解释：

“gcd.reduce(myArr)”返回最大公约数 3。
计算过程如下：
12/3=4, 6/3=2, 21/3=7, 9/3=3, 24/3=8。

## 重排数组

有两种方法可以随机重排数组的元素顺序：

```python
random.permutation(array)
random.shuffle(array)
```

两个函数的区别是：“permutation()”只改变数组的副本。“shuffle()”改变原始数组。

### 示例 8.12

```python
from numpy import random
import numpy as np

myArr = np.array([1, 2, 3, 4, 5])
arr = random.permutation(myArr)
print(arr)

random.shuffle(myArr)
print(myArr)
```

### 输出：

```
[ 2 5 3 1 4 ]
[ 3 1 4 5 2 ]
```

**解释：** permutation() 和 shuffle() 可以随机重排数组的元素顺序。

# Numpy 问题与解答

## 问题

请填写正确答案：

```
01.
import numpy as np
arr1 = np.array([0, 1, 2, 3, 4, 5])
print(arr1)
arr2 = np.fill-in( 0, 6 )    # 创建一个数组。
print(arr2)
```

- A. rearrange
- B. arrange
- C. range
- D. arange

```
02.
import numpy as np
arr3 = np.array([ 0, 1, 2, 3 ], fill in=3)    # 定义3维数组
print(arr3)
```

- A. array
- B. ndmin
- C. npmin
- D. admin

```
03.
import numpy as np
arr = np.array([10, 11, 12, 13])
print(arr.**fill in**)   # 检查数组的数据类型
```

- A. datatype
- B. checktype
- C. dtype
- D. type

### 04.

```
import numpy as np
myArr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12])
newArr = myArr.reshape( **fill in**, 2, 3 )
# 设置未知维度
print(newArr)
```

- A. -1
- B. 0
- C. 1
- D. 2

### 05.

```
import numpy as np
a1 = np.array([0, 1, 2])
a2 = np.array([3, 4, 5])
myArr = np.**fill in**((a1, a2))   # 连接两个数组
print(myArr)
```

- A. join
- B. connect
- C. concat
- D. concatenate

### 06.

```
import numpy as np
myArr = np.array([10, 20, 30, 40, 50, 60])
arr = np.**fill in**(myArr, 3)   # 分割一个数组
```

## 07.

```python
import numpy as np
def myMultiply(a, b):    # define my own function
    return a*b
myMultiply = np.frompyfunc(myMultiply, 2, 1)
print(myMultiply([0, 1, 2, 3, 4 ], [5, 6, 7, 8, 9]))
```

- A. frompyfunc
- B. ufunc
- C. formpyfunc
- D. ufuncs

## 08.

```python
import numpy as np
myArr = np.array([10, 20, 30, 40])
arr = np.cumsum(myArr)    # get the cumulative sum
print(arr)
```

- A. cumulativesum
- B. cumulatisum
- C. cumulsum
- D. cumsum

## 09.

根据以下代码，输出是什么？

```python
import numpy as np
arr = np.array([[10,11,12,13,14], [15,16,17,18,19]])
print (arr[-1,2])
```

A. 16      B. 17      C. 18      D. 19

## 10.

根据以下代码，输出是什么？

```python
import numpy as np
myArr = np.array([10, 11, 12, 13], dtype='i2')
print(myArr.dtype)
```

A. int2
B. int8
C. int16
D. int32

## 11.

根据以下代码，将返回多少维的数组？

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11])
newArr = myArr.reshape(2, 2, 3)
print(newArr)
```

A. 1d array
B. 2d array
C. 3d array
D. 4d array

## 12.

```python
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.stack((a1, a2), axis=0)    # stack vertically
print(myArr)
```

- A. axis = 0
- B. axis = 1
- C. axis = v
- D. axis = h

## 13.

根据以下代码，输出是什么？

```python
import numpy as np
myArr = np.array([10, 20, 30, 40, 50, 60])
arr = np.array_split(myArr, 3)
print(arr[1])
```

- A. [ 0 10]
- B. [10 20]
- C. [30 40]
- D. [50 60]

## 14.

```python
import numpy as np
t = np.trunc([-2.71828, 2.71828])    # remove the decimal
print(t)
```

- A. trim
- B. around
- C. round
- D. trunc

## 15.

```python
import numpy as np
myArr = np.array([2, 5, 6, 8])
arr = np.diff(myArr)
print(arr)
```

- A. difference
- B. diff
- C. subtract
- D. sub

## 16.

根据以下代码，输出是什么？

```python
import numpy as np
arr = np.array([10, 11, 12, 13, 14, 15, 16, 17, 18])
print(arr[ 2:7:2 ])
```

- A. [12 14 16]
- B. [11 13 15]
- C. [13 15 17]
- D. [12 13 14 15 16]

## 17.

```python
import numpy as np
myArr = np.array([0, 1, 2, 3])
arr = myArr.astype(bool)   # convert to bool type
print(arr)
print(arr.dtype)
```

- A. convert
- B. boolean
- C. astype
- D. type

## 18.

```python
import numpy as np
myArr = np.array([[1,2,3], [4,5,6], [7,8,9]])
newArr = myArr.reshape(-1)
# flatten 2d array to 1d array
print(newArr)
```

- A. -1
- B. 0
- C. 1
- D. 2

## 19.

```python
import numpy as np
a1 = np.array([[11,12,13], [14,15,16]])
a2 = np.array([[21,22,23], [24,25,26]])
myArr = np.hstack((a1, a2))  # stack two arrays horizontally
print(myArr)
```

- A. stackhorizon
- B. shorizon
- C. horizonstack
- D. hstack

## 20.

```python
import numpy as np
myArr = np.array([0, 3, 2, 3, 4, 5, 3])
arr = np.where(myArr == 3)  # finds array index
print(arr)
```

- A. find
- B. search
- C. where
- D. seek

## 21.

根据以下代码，输出是什么？

```python
import numpy as np
a1 = np.array([10, 20, 30])
a2 = np.array([10, 20, 30])
a3 = np.array([10, 20, 30])
myArr = np.sum([a1, a2, a3])
print(myArr)
```

- A. [ 30  60  90]
- B. [ 60,  60,  60]
- C. [10, 20, 30] [10, 20, 30] [10, 20, 30]
- D. 180

## 22.

根据以下代码，输出是什么？

```python
import numpy as np
myArr = np.array([2, 5, 6, 8])
arr = np.diff(myArr, n=2)
print(arr)
```

- A. [ -1  2]
- B. [ -2  1]
- C. [ -3  0]
- D. [ -1  3]

## 23.

```python
import numpy as np
myArr = np.array([0, 1, 2, 3, 4])
copyArr = myArr.copy()
print(copyArr.base)    # check correlation
```

- A. correlation
- B. relation
- C. base
- D. association

## 24.

```python
import numpy as np
myArr = np.array([[10, 11, 12], [13, 14, 15]])
for num in np.nditer(myArr):    # iterate through the array
    print(num)
```

- A. iterate
- B. while
- C. foreach
- D. nditer

## 答案

| 01. D | 09. B | 17. C |
| 02. B | 10. C | 18. A |
| 03. C | 11. C | 19. D |
| 04. A | 12. A | 20. C |
| 05. D | 13. C | 21. D |
| 06. C | 14. D | 22. B |
| 07. A | 15. B | 23. C |
| 08. D | 16. A | 24. D |

## 推荐书籍

### Ray Yao 推荐书籍

- [Advanced C++ Programming](Advanced C++ Programming)
- [Advanced Java Programming](Advanced Java Programming)
- [Access Programming](Access Programming)
- [AngularJs Programming](AngularJs Programming)
- [Asp . Net Programming](Asp . Net Programming)
- [BootStrap Programming](BootStrap Programming)
- [C# Exercises](C# Exercises)
- [C# Programming](C# Programming)
- [C++ Exercises](C++ Exercises)
- [C++ Programming](C++ Programming)
- [Dart Programming](Dart Programming)
- [Django Programming](Django Programming)
- [Erlang Programming](Erlang Programming)
- [Go Programming](Go Programming)
- [Html Css Exercises](Html Css Exercises)
- [Html Css Programming](Html Css Programming)
- [Java Exercises](Java Exercises)
- [Java Programming](Java Programming)
- [JavaScript Exercises](JavaScript Exercises)
- [JavaScript Programming](JavaScript Programming)
- [JQuery Exercises](JQuery Exercises)
- [JQuery Programming](JQuery Programming)
- [Jsp Servlets Programming](Jsp Servlets Programming)
- [Kotlin Programming](Kotlin Programming)
- [Linux Command Line](Linux Command Line)
- [Linux Exercises](Linux Exercises)
- [Lua Programming](Lua Programming)
- [Matlab Programming](Matlab Programming)
- [Mongodb Programming](Mongodb Programming)
- [MySql Programming](MySql Programming)
- [Node . Js Programming](Node . Js Programming)
- [Numpy Programming](Numpy Programming)
- [Perl Programming](Perl Programming)
- [Php Exercises](Php Exercises)
- [Php MySql Programming](Php MySql Programming)
- [PowerShell Programming](PowerShell Programming)
- [Python Exercises](Python Exercises)
- [Python Programming](Python Programming)
- [R Programming](R Programming)
- [React . Js Programming](React . Js Programming)
- [Ruby Programming](Ruby Programming)
- [Rust Programming](Rust Programming)
- [Scala Programming](Scala Programming)
- [Shell Scripting Programming](Shell Scripting Programming)
- [Swift Programming](Swift Programming)
- [TypeScript Programming](TypeScript Programming)
- [Visual Basic Exercises](Visual Basic Exercises)
- [Visual Basic Programming](Visual Basic Programming)
- [Vue . Js Programming](Vue . Js Programming)
- [Xml Json Programming](Xml Json Programming)