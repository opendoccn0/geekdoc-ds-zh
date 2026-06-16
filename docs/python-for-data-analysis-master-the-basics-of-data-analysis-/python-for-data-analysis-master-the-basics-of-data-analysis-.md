

# 友好的问答指南

# Python 数据分析

使用 NumPy 和 Pandas 掌握 Python 数据分析基础

逐步解答您的所有问题

![](img/8e73423c4a69093f7c295318d9b5a069_0_0.png)

RYSHITH DOYLE

# Python 数据分析：使用 Numpy 和 Pandas 掌握 Python 数据分析基础

逐步解答您的所有问题

RYSHITH DOYLE
版权所有 © 2019 Ryshith Doyle
保留所有权利。

ISBN: 9781798484395

# 本书的目标与宗旨

1.  帮助您掌握 Python 数据分析概念的基础知识
2.  帮助您掌握 Python 数据分析库
3.  使您具备使用 Numpy 库的技能
4.  使您具备使用 Panda 库的技能
5.  帮助您有效使用数据序列对象来存储和操作数据
6.  帮助您有效使用数据框对象来存储和操作数据
7.  帮助您在 Python 程序中有效处理 .csv 文件
8.  帮助使用 Pandas 将 SQL 表与 Python 程序连接起来
9.  采用问答方法以简化学习过程
10. 提供大量示例，帮助您轻松理解概念

# 第一章：Python Pandas 简介

1.  **什么是 Python Pandas？**

**答：**

a) Panda 代表：“面板数据系统”
b) Pandas 是 Python 编程语言中用于数据分析的一个包。
c) 它是一个开源软件。
d) 它提供了用于高效数据操作和分析的“数据结构”和“函数”。
e) 它由美国软件开发人员和商人 Wes McKinney 开发。

2.  **列出 Python Pandas 的主要特点**

**答：**

a) 它是一个开源软件
b) 使用 Pandas 数据结构很容易
c) 与其他数据分析工具相比，Python Pandas 提供了快速且灵活的解决方案
d) 它能够处理大数据应用
e) 它帮助我们高效地处理缺失数据
f) 它使数据分析更准确、更可靠
g) 可以轻松地从其他格式（如 .csv、SQL 表或 Excel 表）导入/导出数据。
h) 它支持布尔归约，以便在不丢失本质的情况下简化较大数据。
i) 可以无缝地进行广播操作
j) Pandas 可以集成其他模块，如 Numpy、Matplotlib，以帮助进行数据分析

3.  **如何在 Python 中使用 Pandas？**

答：为了在 Python 中使用 pandas，我们需要通过以下命令将 Pandas 库导入 python。

```
import pandas as pd
```

4.  **数据结构是什么意思？**

答：
i) 数据结构是存储数据的格式。
ii) Pandas 两种流行的数据结构是：“数据序列”和“数据框”。

注意：数据和索引被赋予单独的值列表。如果未提供索引，则默认索引从 0 开始。

5.  **用一个简单的例子解释 Python DataFrame：**

答：
i) Python DataFrame 将数据存储在二维数组（2-D 数组）中
ii) 它存储列的有序集合
iii) 它同时支持行索引和列索引
iv) 行索引称为索引，列索引称为列名。
v) 它类似于电子表格
vi) 示例：以下程序将两种不同尺寸的 3 种产品的价格存储到数据序列中，然后显示它。

```
Code:
import pandas as pd
print('-------PRICE LIST OF THREE PRODUCTS BASED OF SIZE-------')
price=pd.DataFrame(
{"Large":[75,200,55],"Medium":[50,120,30] },
index=['Ice Cream','Pizza','Coke']
print(price)
```

**输出：**

```
-------PRICE LIST OF THREE PRODUCTS BASED OF SIZE-----
--
        Large  Medium
Ice Cream    75      50
Pizza       200     120
Coke         55      30
```

**注意：** 序列和数据框将在本章后面详细介绍。在深入了解序列和数据框之前，我们将先介绍 NumPy 数组，因为序列和数据框总是以 NumPy 数组的形式返回输出。

# 第二章：使用 NumPy 模块

1.  **什么是 NumPy？**

**答：**
i) NumPy 是“数值 Python”的缩写
ii) NumPy 是一个可以集成到 Python 中的开源软件模块
iii) Python 编程语言最初并非为数值计算而设计，因此集成了 NumPy 以帮助使用数组实现高级数学函数
iv) 它支持一维数组（向量）和多维数组（矩阵）

2.  **如何在 Python 中使用 NumPy？**

答：为了在 Python 中使用 NumPy，我们需要通过以下命令将 NumPy 库导入 python。

```
import numpy as np
```

3.  **用一个简单的例子解释如何使用 Numpy 创建一维数组。**

答：以下程序创建一个一维 Numpy 数组，并存储三名员工的姓名：

```
Code:
import numpy as np
Names=['Harry','Muller','Chang']
EMP_List=np.array(Names)
print(EMP_List)
Output:
    ['Harry' 'Muller' 'Chang']
```

4.  **用一个简单的例子解释如何使用 Numpy 创建多维（2D）数组。**

答：以下程序创建多维（2D）Numpy 数组，并存储三名员工的姓名和年龄：

```
Code:
import numpy as np
Names=['Harry','Muller','Chang']
Age=[45,36,38]
EMP_List=np.array([Names,Age])
print(EMP_List)
Output:
    [['Harry' 'Muller' 'Chang']
    ['45' '36' '38']]
```

5.  **用一个简单的例子解释“空数组”。**

答：

i) 空数组意味着一个尚未填充任何值的数组
ii) Numpy 使用 empty() 来创建一个空数组
iii) 示例：以下程序创建一个空数组

```
Code:
import numpy as np
Sal=np.empty([3,3])
print(Sal)
Output:
    [[ 0.00000000e+000  6.91843266e-310  6.91842637e-310]
    [ 6.91842638e-310  6.91843265e-310  6.91843265e-310]
    [ 6.91843265e-310  6.91843265e-310  4.67417184e-310]]
```

注意：如果我们打印空数组，它将显示无意义的值。

6.  **说明 NumPy 数组和 Python 列表之间的区别：**

答：

| 序号 | Numpy 数组 | Python 列表 |
|---|---|---|
| 1 | **内存空间：** Numpy 数组占用更少的内存空间 | 与 Numpy 数组相比，Python 列表占用更多空间 |
| 2 | **调整大小：** NumPy 数组大小无法更改 | Python 列表大小无法更改 |
| 3 | **速度：** 它们比 Python 列表执行得更快 | 它们更慢 |
| 4 | **内置函数：** Numpy 数组具有更高级的内置函数，例如线性代数运算 | 与 Numpy 数组相比，Python 列表的内置函数有限 |
| 5 | **数据类型：** 所有元素必须是相同的数据类型 | Python 列表的元素可以是不同的数据类型。示例：import numpy as np Age=np.array([20,45,35]) MyList=['Cat', 2 ,'Dog'] |

7.  **用一个简单的例子解释“零数组”。**

答：

i) 零数组意味着一个所有单元格都填充了默认值 0 的数组
ii) Numpy 使用 zeros() 来创建一个零数组
iii) 示例：以下程序创建一个零数组

代码：

```
import numpy as np
Sal=np.zeros([3,3])
print(Sal)
```

输出：

```
[[ 0. 0. 0.]
 [ 0. 0. 0.]
 [ 0. 0. 0.]]
```

注意：类似地，可以使用 np.ones( ) 创建一个全 1 数组。

8.  **解释如何使用固定间隔填充 Numpy 数组的一系列值：**

答：

i) arange() 用于用固定间隔的一系列值填充 numpy 数组
ii) 语法：numpy.arange([start, ]stop, [step, ]dtype=None)
iii) 示例：以下程序用从 1 到 10 的学生学号填充一个 numpy 数组。

代码：

```
import numpy as np
RollNo=np.arange(1,11,1)
print(RollNo)
```

输出：

```
[ 1 2 3 4 5 6 7 8 9 10]
```

注意：停止值指定为 11，因为停止值不包含在内。

9.  **解释如何使用 linspace() 用固定间隔填充 Numpy 数组的一系列值：**

**答：**
i) linspace() 用于用固定间隔的一系列值填充 numpy 数组
ii) 与 arange 不同，在 linspace() 中我们需要指定所需的**值的数量**。
iii) 语法：numpy.linspace(start, stop, num=<值的数量>)
iv) 示例：以下程序在 1 到 10 之间放置 3 个点

```
import numpy as np
pt=np.linspace(1,10,4)
print(pt)
```

输出：
[ 1.  4.  7. 10.]

10. **解释如何显示 Numpy 数组的数据类型。**

**答：**
i) type() 函数用于显示 Numpy 数组的数据类型。
ii) 示例：

```
import numpy as np
List=[1,2,3,4]
a1=np.array(List)
print(type(a1))
```

```
import numpy as np
Nam=np.array('Paul','Luker','Stev')
Age=np.array(45,24,16)
print(type(Names))
print(type(Age))
```

输出：
<type 'numpy.ndarray'>

11. **如何显示 Numpy 数组的形状？**

**答：**

## 12. 如何显示 Numpy 数组的大小？

答：
i) Numpy 数组的 `itemsize` 属性可用于显示 Numpy 数组的大小。
ii) 示例：
代码：
```python
import numpy as np
EMP=np.array(['Steve','Joe','"Ocean"'])
print(EMP.itemsize)
```
输出：5
注意：它返回每个元素的长度（以字节为单位）。

## 13. 如何显示 Numpy 数组的数据类型？

答：
i) Numpy 数组的 `dtype` 属性可用于显示 Numpy 数组的数据类型。
ii) 示例：
代码：
```python
import numpy as np
Age=np.array([20,45,35])
print(Age.dtype)
```
输出：int64

# 第三章：Python Pandas 数据序列

### 1. 用一个简单的例子解释 Python **数据序列**：

答：
i) Python 数据序列是 Pandas 中常用的一种数据结构。
ii) Python 数据序列将数据存储在一维数组（1-D 数组）中。
iii) 数组的每个元素都与称为“索引”的数据标签相关联。
iv) 示例：以下程序将 3 个产品的价格存储到一个数据序列中，然后显示它。

```python
import pandas as pd
print('--------PRICE LIST OF THREE PRODUCTS--------')
price=pd.Series(
    data=[30,60,20],
    index=['Ice Cream','Pizza','Coke']
)
print(price)
```

输出：
```
--------PRICE LIST OF THREE PRODUCTS--------
Ice Cream    30
Pizza        60
Coke         20
```

### 2. 如何使用数字序列创建数据序列。

答：
i) 我们可以使用 `range()` 创建一个包含数字序列的数据序列。
ii) 示例：以下程序使用 `range()` 将 2 到 20 的数字序列（2 的乘法表）存储到数据序列中。

代码：
```python
import pandas as pd
Two_Tables=pd.Series(range(2,21,2))
print('---------- 2 Times Tables -------')
print(Two_Tables)
```

输出：
```
0     2
1     4
2     6
3     8
4    10
5    12
6    14
7    16
8    18
9    20
```

### 3. 如何使用 Python 字典创建数据序列？

答：
示例：以下程序显示图书编号和图书包含的页数。

代码：
```python
import pandas as pd
book=pd.Series({'B001':301,'B002':205,'B003':456})
print(book)
```

输出：
```
B001    301
B002    205
B003    456
```

### 4. 如何创建一个数据序列并在其中只存储单个值（标量）？

答：
创建序列并为所有 3 个产品存储 1 美元价格的示例：
代码：
```python
import pandas as pd
price=pd.Series(data='1$',index=['Pen','Pencil','Pins'])
print(price)
```
输出：
```
    Pen    1$
    Pencil  1$
    Pins    1$
```

### 5. 如何使用 NaN（代表非数字）创建包含缺失值的序列？

答：
示例：以下程序存储学生的年龄，其中一些信息缺失。
代码：
```python
import pandas as pd
import numpy as np
stud_age=pd.Series(data=[16,17,np.NaN,16], index=['Sam','Ron','Steve','Dan'])
print(stud_age)
```
输出：
```
    Sam     16.0
    Ron     17.0
    Steve   NaN
    Dan     16.0
```

### 6. 如何使用算术运算符创建数据序列？

答：
示例：以下程序显示 1 到 5 所有数字的平方。

代码：
```python
import pandas as pd
import numpy as np
var1=np.arange(1,6)
sqr=pd.Series(index=var1, data=var1*var1)
print(sqr)
```

输出：
```
1    1
2    4
3    9
4   16
5   25
```

### 7. 如何分别显示值和索引？

答：
i) 我们可以使用 `.values` 和 `.index` 属性来实现。
ii) 示例：

代码：
```python
import pandas as pd
book=pd.Series({'B001':301,'B002':205,'B003':456})
print('-------All the details ------')
print(book)
print('-----Only the Values-------')
print(book.values)
print('-----Only the Index-------')
print(book.index)
```

输出：
```
-------All the details ------
B001    301
B002    205
B003    456
dtype: int64
-----Only the Values-------
[301 205 456]
-----Only the Index-------
Index([u'B001', u'B002', u'B003'], dtype='object')
```

### 8. 如何显示序列的数据类型？

答：
i) 序列对象的 `.dtype` 属性用于显示数据类型。
ii) 示例：
```python
import pandas as pd
Book_Pages=pd.Series([150,420,180,117,220])
Book_Price=pd.Series([12.99,16.95,25,17.25,20.99])
print('------------Data Type of the Book_Pages Data Series----------')
print(Book_Pages.dtype)
print('------------Data Type of the Book_Price Data Series----------')
print(Book_Price.dtype)
```

输出：
```
------------Data Type of the Book_Pages Data Series----------
int64
------------Data Type of the Book_Price Data Series----------
float64
```

### 9. 如何显示序列的项目大小？

答：
i) 序列对象的 `.itemsize` 属性用于显示项目大小。
ii) 项目大小是为数据分配的大小（以字节为单位）。
iii) 示例：
```python
import pandas as pd
Product_Code=pd.Series([101,102,103])
Product_Desc=pd.Series(['Cake','Cola','Doughnut'])
print('------------Item Size of the Product_Code Data Series----------')
print(Product_Code.itemsize)
print('------------Item_Size of the Product_Desc Data Series----------')
print(Product_Desc.itemsize)
```

输出：
```
------------Item Size of the Product_Code Data Series----------
8
------------Item_Size of the Product_Desc Data Series----------
8
```

### 10. 如何显示序列的形状？

答：
i) 序列对象的 `.shape` 属性用于显示形状。
ii) 示例：
```python
import pandas as pd
Product_Code=pd.Series([101,102,103])
Product_Desc=pd.Series(['Cake','Cola','doughnut'])
print('------------Shape of the Product_Code Data Series----------')
print(Product_Code.shape)
print('------------Shape of the Product_Desc Data Series----------')
print(Product_Desc.shape)
```

输出：
```
------------Shape of the Product_Code Data Series----------
(3,)
------------Shape of the Product_Desc Data Series----------
(3,)
```

### 11. 如何检查数据序列是否为空？

答：
i) 序列对象的 `.empty` 属性用于检查数据序列是否为空。
ii) 示例：
```python
import pandas as pd
Product_Code=pd.Series()
Product_Desc=pd.Series(['Cake','Cola','doughnut'])
print('------------Checking if Product_Code Data Series is Empty----------')
print(Product_Code.empty)
print('------------Checking if Product_Desc Data Series is Empty----------')
print(Product_Desc.empty)
```

输出：
```
------------Checking if Product_Code Data Series is Empty----------
True
------------Checking if Product_Desc Data Series is Empty----------
False
```

### 12. 如何检查序列中是否包含 NaN 值？

答：
i) 序列对象的 `.hasnans` 属性用于检查数据序列是否包含 NaN 值。
ii) 示例：
```python
import pandas as pd
import numpy as np
Product_Code=pd.Series([101,np.NaN,103])
Product_Desc=pd.Series(['Cake','Cola','doughnut'])
print('------------Checking if Product_Code Data Series has NaN Values----------')
print(Product_Code.hasnans)
print('------------Checking if Product_Desc Data Series has NaN Values----------')
print(Product_Desc.hasnans)
```

输出：
```
------------Checking if Product_Code Data Series has NaN Values----------
True
------------Checking if Product_Desc Data Series has NaN Values----------
False
```

### 13. 如何显示数据序列的元素？

答：
```python
import pandas as pd
Product_Desc=pd.Series(['Cake','Cola','Doughnut','Pizza'])
print('------------Displaying individual element of a Data Series----------')
print(Product_Desc[2])
print('------------Displaying Range of elements of a Data Series----------')
print(Product_Desc[1:3])
print('------------Displaying All of elements of a Data Series----------')
print(Product_Desc)
```

输出：
```
------------Displaying individual element of a Data Series----------
Doughnut
------------Displaying Range of elements of a Data Series----------
1    Cola
2  Doughnut
------------Displaying All of elements of a Data Series----------
0      Cake
1      Cola
2  Doughnut
3      Pizza
```

### 14. 如何修改数据序列的值？请举例说明。

答：
示例：
```python
import pandas as pd
Product_Desc=pd.Series(['Cake','Cola','Doughnut','Pizza'])
#------------Modifying individual element of a Data Series----------')
Product_Desc[2]='Ice Cream'
print('-----Displaying to Check if the modification has taken place ------')
print(Product_Desc)
```

输出：
```
0        Cake
1        Cola
2  Ice Cream
3        Pizza
```

## 3 披萨

15. 解释数据系列的 `head()` 方法。

答案：
i) `head(<n>)` 从数据系列中检索前 'n' 行数据。
ii) 如果未指定 `<n>`，则默认检索前 5 个值。
iii) 示例：

```python
import pandas as pd
book=pd.Series({'B001':301,'B002':205,'B003':456,'B004':400,'B005':354})
print('------默认检索前5行 ')
print(book.head())
print('------检索前3行 ')
print(book.head(3))
print('------默认检索前6行 ')
print(book.head(6))
```

输出：

```
------默认检索前5行
B001    301
B002    205
B003    456
B004    400
B005    354

------检索前3行
B001    301
B002    205
B003    456

------默认检索前6行
B001    301
B002    205
B003    456
B004    400
B005    354
B006    100
```

16. 解释数据系列的 `tail()` 方法。

答案：
i) `tail(<n>)` 从数据系列中检索最后 'n' 行数据。
ii) 如果未指定 `<n>`，则默认检索最后 5 个值。
iii) 示例：

```python
import pandas as pd
book=pd.Series({'B001':301,'B002':205,'B003':456,'B004':400,'B005':354,'B006':100})
print('------默认检索最后5行 ')
print(book.tail())
print('------检索最后3行 ')
print(book.tail(3))
print('------默认检索前6行 ')
print(book.tail(6))
```

输出：

```
------默认检索最后5行
B002  205
B003  456
B004  400
B005  354
B006  100
------检索最后3行
B004  400
B005  354
B006  100
------默认检索前6行
B001  301
B002  205
B003  456
B004  400
B005  354
B006  100
```

17. 使用示例解释数据系列上的 (+) 向量运算。

答案：
i) 向量运算是指在数据系列中逐值进行的操作。
ii) 不需要循环结构。
iii) 示例：显示每位学生增加2分后的成绩。

```python
import pandas as pd
#4名学生的成绩
MARK=pd.Series({'SAM':80,'STEVE':75,'LUKE':94,'BOB':88})
print('-----原始成绩-----')
print(MARK)
print('-----显示每位学生增加2分后的成绩-----')
print(MARK+2)
```

输出：

```
-----原始成绩-----
BOB    88
LUKE   94
SAM    80
STEVE  75
dtype: int64
-----显示每位学生增加2分后的成绩-----
BOB    90
LUKE   96
SAM    82
STEVE  77
```

## 18. 使用示例解释数据系列上的 (>) 向量运算。

答案：

示例：显示成绩是否高于85分。

```python
import pandas as pd
#4名学生的成绩
MARK=pd.Series({'SAM':80,'STEVE':75,'LUKE':94,'BOB':88})
print('-----原始成绩-----')
print(MARK)
print('-----显示成绩是否大于85-----')
print(MARK>85)
```

输出：

```
-----原始成绩-----
BOB     88
LUKE    94
SAM     80
STEVE   75
dtype: int64
------显示成绩是否大于85------
BOB     True
LUKE    True
SAM     False
STEVE   False
```

19. 解释如何对两个数据系列进行算术运算。

答案：
示例：在以下程序中，计算了两个数据系列中的总分和平均分。

```python
import pandas as pd
#4名学生的成绩
MARK_TEST1=pd.Series({'SAM':80,'STEVE':75,'LUKE':94,'BOB':88})
MARK_TEST2=pd.Series({'SAM':72,'STEVE':71,'LUKE':90,'BOB':90})
print('----- 测试1的成绩 -----')
print(MARK_TEST1)
print('----- 测试2的成绩 -----')
print(MARK_TEST2)

print('-----测试1和测试2的总分-----')
print(MARK_TEST1+MARK_TEST2)
print('-----测试1和测试2的平均分-----')
print((MARK_TEST1+MARK_TEST2)/2)
```

输出：

```
----- 测试1的成绩 -----
BOB     88
LUKE    94
SAM     80
STEVE   75
----- 测试2的成绩 -----
BOB     90
LUKE    90
SAM     72
STEVE   71
-----测试1和测试2的总分-----
BOB     178
LUKE    184
SAM     152
STEVE   146
-----测试1和测试2的平均分-----
BOB     89.0
LUKE    92.0
SAM     76.0
STEVE   73.0
```

20. 用一个简单的例子解释系列的 `drop()` 方法。

答案：
i) `drop()` 用于返回除指定索引外的所有行。
ii) 示例：

```python
import pandas as pd
#4名学生的成绩
MARK_TEST=pd.Series({'SAM':80,'STEVE':75,'LUKE':94,'BOB':88})
print('-----MARK_TEST数据系列的所有行-----')
print(MARK_TEST)
#删除第3个元素

print('-----MARK_TEST数据系列中除LUKE外的所有行-----')
print(MARK_TEST.drop('LUKE'))
```

# 第4章：Python Pandas 数据框

1. Python中的DataFrame是什么意思？

答案：
a) 数据框用于以行和列的形式存储数据。
b) 它是二维的。行作为x轴，列作为y轴。
c) 它可以比作一个表格或电子表格。
d) 行标题称为“索引”。
e) 列标题称为“列名”。

2. 以图表形式解释DataFrame。

答案：
a) 下图显示了数据框中值的存储方式。列索引从0开始，行索引也从0开始。
b) 为了访问值，使用行和列索引作为参考：
c) `CARS[0][0]` 包含 "BMW"，`CARS[1][0]` 包含 100。

![](img/8e73423c4a69093f7c295318d9b5a069_26_0.png)

2. 我们如何创建带有列名的DataFrame？

答案：以下程序声明了一个名为 `EmpDetails` 的数据框。行索引是0、1和2，这是默认值。列名设置为 `EmpName` 和 `EmpSal`。索引和数据使用字典设置。字典的索引将充当列名，字典的内容将提供列的值。

示例：

```python
import pandas as pd
EmpDetails=pd.DataFrame(
{
'EmpName':['Sam','Aaron','Joel'] ,
'EmpSal':[1000,2000,3000]
}
)
print(EmpDetails)
```

输出：

```
  EmpName  EmpSal
0     Sam    1000
1   Aaron    2000
2    Joel    3000
```

3. 我们如何创建同时带有列名和行名（也称为索引）的DataFrame？

答案：以下程序使用字典声明了一个名为 `CarSales` 的数据框。

示例：

```python
import pandas as pd

Data1={'BMW':1000, 'Chrysler':3020, 'Toyota ':4505}
Data2={'BMW':2000, 'Chrysler':4203, 'Toyota ':3920}
Data3={'BMW':2200, 'Chrysler':3900, 'Toyota ':4620}

Sale={2016: Data1, 2017: Data2, 2018: Data3}

CarSales=pd.DataFrame(Sale)
print('----------显示一列----------\n')
print(CarSales[2016])
print('----------显示两列----------\n')
print(CarSales[[2016,2018]])
```

输出：

4) 选择一行的示例：
`print(df1.loc['Qtr1',:])`
输出：
2015 300
2016 250
2017 100
Name: Qtr1, dtype: int64

5) 选择行范围的示例：
`print(df1.loc['Qtr1':'Qtr2',:])`
输出：
2015 2016 2017
Qtr1 300 250 100
Qtr2 200 300 250

6) 使用 `loc` 选择一列的示例：

```python
print(df1.loc[:,2016])
```

输出：
Qtr1 250
Qtr2 300
Qtr3 450
Qtr4 250
Name: 2016, dtype: int64

7) 使用 `loc` 选择列范围的示例：

```python
print(df1.loc[:,2016:2017])
```

输出：
Qtr1 250
Qtr2 300
Qtr3 450
Qtr4 250
Name: 2016, dtype: int64

8) 使用 `loc` 选择行和列范围的示例：

```python
print(df1.loc['Qtr1':'Qtr2',2016:2017])
```

输出：
2016 2017
Qtr1 250 100
Qtr2 300 250

9) 使用 `iloc` 选择行和列范围的示例：

```python
print(df1.iloc[1:3,1:3])
```

输出：
2016 2017
Qtr2 300 250
Qtr3 450 350

10) 使用 `at` 选择单个值的示例：

```python
print(df1.at['Qtr2',2015])
```

输出：
200

11) 使用 `iat` 选择单个值的示例：

```python
print(df1.iat[1,2])
```

输出：
250

12) 更改整列数据的示例：
`df1[2015]=150`
输出：
整个2015列的值变为150

13) 使用 `at` 或 `loc` 更改特定行或行范围数据的示例：
`df1.at['Qtr1',2015]=500`

14) 向DataFrame添加列的示例：
`df1[2018]=[400,500,200,600]`
`print(df1)`
输出：

```
        2015 2016 2017 2018
Qtr1  300  250  100  400
Qtr2  200  300  250  500
Qtr3  400  450  350  200
Qtr4  100  250  350  600
```

15) 从DataFrame删除列的示例：
`del df1[2017]`
`print(df1)`
输出：

```
        2015 2016
Qtr1  300  250
Qtr2  200  300
Qtr3  400  450
Qtr4  100  250
```

16) 使用 `iterrow()` 遍历行的示例：

```python
import pandas as pd
import numpy as np
yr2015={'Qtr1':300, 'Qtr2':200, 'Qtr3':400, 'Qtr4':100}
yr2016={'Qtr1':250, 'Qtr2':300, 'Qtr3':450, 'Qtr4':250}
yr2017={'Qtr1':100, 'Qtr2':250, 'Qtr3':350, 'Qtr4':350}
disables={2015: yr2015, 2016: yr2016, 2017: yr2017}
```

## 17) 仅使用 iterrows() 显示所有内容的示例：

```python
import pandas as pd
import numpy as np
yr2015={'Qtr1':300, 'Qtr2':200, 'Qtr3':400, 'Qtr4':100}
yr2016={'Qtr1':250, 'Qtr2':300, 'Qtr3':450, 'Qtr4':250}
yr2017={'Qtr1':100, 'Qtr2':250, 'Qtr3':350, 'Qtr4':350}
disables={2015: yr2015, 2016: yr2016, 2017: yr2017}

df1=pd.DataFrame(disables)

for (row,rowseries) in df1.iterrows():
    print("Row",row)
    print("content")
    print(rowseries)
```

输出：

```
('Row', 'Qtr1')
content
2015    300
2016    250
2017    100
Name: Qtr1, dtype: int64
('Row', 'Qtr2')
content
2015    200
2016    300
2017    250
Name: Qtr2, dtype: int64
('Row', 'Qtr3')
content
2015    400
2016    450
2017    350
Name: Qtr3, dtype: int64
('Row', 'Qtr4')
content
2015    100
2016    250
2017    350
Name: Qtr4, dtype: int64
```

## 18) 仅使用 iteritems() 显示所有内容的示例：

```python
import pandas as pd
import numpy as np
yr2015={'Qtr1':300, 'Qtr2':200, 'Qtr3':400, 'Qtr4':100}
yr2016={'Qtr1':250, 'Qtr2':300, 'Qtr3':450, 'Qtr4':250}
yr2017={'Qtr1':100, 'Qtr2':250, 'Qtr3':350, 'Qtr4':350}
disables={2015: yr2015, 2016: yr2016, 2017: yr2017}

df1=pd.DataFrame(disables)
for (col,colseries) in df1.iteritems():
    print("col",col)
    print("content")
    print(colseries)
```

输出：

```
('col', 2015)
content
Qtr1 300
Qtr2 200
Qtr3 400
Qtr4 100
Name: 2015, dtype: int64
('col', 2016)
content
Qtr1 250
Qtr2 300
Qtr3 450
Qtr4 250
Name: 2016, dtype: int64
('col', 2017)
content
Qtr1 100
Qtr2 250
Qtr3 350
Qtr4 350
Name: 2017, dtype: int64
```

## 19) DataFrame 中的二元运算是什么意思？

答：
a) 当需要两个值来执行任何操作时，称为二元运算。
b) 二元运算可用于在两个 DataFrame 之间执行加法、减法、乘法和除法。

## 20) 列出 Pandas 中可用的各种二元运算。

答：
a) `add()` – 加法二元运算
b) `radd()` – 反向加法二元运算
c) `sub()` – 减法二元运算
d) `rsub()` – 反向减法二元运算
e) `mul()` – 乘法二元运算
f) `div()` – 除法二元运算

## 21) 给出一个使用 `add()` 或简单的 `+` 运算符以及 `radd()` 的示例。

答：
以下示例将三名学生在会计、BST 和 ECO 两个学期中获得的分数相加，以得出两个学期的总分：

第一学期 – 满分 10 分

| | ACCOUNT | BST | ECO |
|---|---|---|---|
| 0 | 9 | 8 | 7 |
| 1 | 7 | 9 | 8 |
| 2 | 5 | 6 | 9 |

第二学期 - 满分 10 分

| | ACCOUNT | BST | ECO |
|---|---|---|---|
| 0 | 8 | 8 | 9 |
| 1 | 9 | 5 | 8 |
| 2 | 8 | 9 | 9 |

```python
Code:
import pandas as pd
import numpy as np
#Students Term 1 Test Marks out of 10
data1=pd.DataFrame({'ACCOUNTS':[9,7,5],'BST':[8,9,6],'ECO':[7,8,9]})
#Students Term 2 Test Marks out of 10
data2=pd.DataFrame({'ACCOUNTS':[8,9,8],'BST':[8,5,9],'ECO':[9,8,9]})
print("----------Students Term 1 Test Marks out of 10----------")
print(data1)
print("----------Students Term 2 Test Marks out of 10----------")
print(data2)
print("----------Students Term1 + Term 2 Test Marks out of 20----Using + ----")
print(data1+data2)
print("----------Students Term1 + Term 2 Test Marks out of 20----Using add() ---Same Result----")
print(data1.add(data2))
print("----------Students Term1 + Term 2 Test Marks out of 20----Using radd() ---Same Result in this case since no negative numbers----")
print(data1.radd(data2))
```

输出：

```
----------Students Term 1 Test Marks out of 10----------
ACCOUNTS  BST  ECO
0      9  8  7
1      7  9  8
2      5  6  9
----------Students Term 2 Test Marks out of 10----------
ACCOUNTS  BST  ECO
0      8  8  9
1      9  5  8
2      8  9  9
----------Students Term1 + Term 2 Test Marks out of 20----Using + -----
ACCOUNTS  BST  ECO
0     17 16 16
1     16 14 16
2     13 15 18
----------Students Term1 + Term 2 Test Marks out of 20----Using add() ---Same Result-----
ACCOUNTS  BST  ECO
0     17 16 16
1     16 14 16
2     13 15 18
----------Students Term1 + Term 2 Test Marks out of 20----Using radd() ---Same Result in this case since no negative numbers-----
ACCOUNTS  BST  ECO
0     17 16 16
1     16 14 16
2     13 15 18
```

## 22) 给出一个使用 `sub()` 或简单的 `-` 运算符以及 `rsub()` 的示例。

答：
以下示例从三名学生在会计、BST 和 ECO 的总分中减去他们的实践分数，以分别得出他们的理论分数：

总分（满分 100 分，包括 80 分理论 + 20 分实践）

| | ACCOUNT | BST | ECO |
|---|---|---|---|
| 0 | 90 | 80 | 70 |
| 1 | 70 | 90 | 80 |
| 2 | 50 | 60 | 90 |

实践分数（满分 20 分）

| | ACCOUNT | BST | ECO |
|---|---|---|---|
| 0 | 18 | 18 | 19 |
| 1 | 19 | 15 | 18 |
| 2 | 18 | 19 | 19 |

```python
Code:
import pandas as pd
import numpy as np
#Total Marks out of 100 (includes 80 Mark Theory + 20 Mark Practicals)
data1=pd.DataFrame({'ACCOUNTS':[90,70,50],'BST':[80,90,60],'ECO':[70,80,90]})
#Students Term 2 Test Marks out of Practical Marks out of 20
data2=pd.DataFrame({'ACCOUNTS':[18,19,18],'BST':[18,15,19],'ECO':[19,18,19]})
print("----------Total Marks out of 100 (includes 80 Mark Theory + 20 Mark Practicals)----------")
print(data1)
print("----------Practical Marks out of 20----------")
print(data2)
print("----------Theory Marks out of 80----Using '-'")
print(data1-data2)
print("----------Theory Marks out of 80----Using sub() ---Same Result----")
print(data1.sub(data2))
print("----------Theory Marks out of 80----Using rsub() -------")
#please note data2.rsub is used
print(data2.rsub(data1))
```

输出：

```
----------Total Marks out of 100 (includes 80 Mark Theory + 20 Mark Practicals)----------
ACCOUNTS  BST  ECO
0     90  80  70
1     70  90  80
2     50  60  90
----------Practical Marks out of 20----------
ACCOUNTS  BST  ECO
0     18  18  19
1     19  15  18
2     18  19  19
----------Theory Marks out of 80----Using '-'
ACCOUNTS  BST  ECO
0     72  62  51
1     51  75  62
2     32  41  71
----------Theory Marks out of 80----Using sub() ---Same Result----
ACCOUNTS  BST  ECO
0     72  62  51
1     51  75  62
2     32  41  71
----------Theory Marks out of 80----Using rsub() -------
ACCOUNTS  BST  ECO
0     72  62  51
1     51  75  62
2     32  41  71
```

## 23) 给出一个使用 `mul()` 或简单的 `*` 运算符的示例。

答：
以下示例显示从 1 到 9 的 2 倍表。
示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[2,2,2],'B':[2,2,2],'C':[2,2,2]})
data2=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print(data1)
print(data2)
print(data1*data2)
print(data1.mul(data2))
```

输出：

```
  A  B  C
0  2  2  2
1  2  2  2
2  2  2  2
  A  B  C
0  1  4  7
1  2  5  8
2  3  6  9
  A   B   C
0   2   8  14
1   4  10  16
2   6  12  18
  A   B   C
0   2   8  14
1   4  10  16
2   6  12  18
```

## 24) 给出一个使用 `div()` 或简单的 `/` 运算符的示例。

答：
以下示例使用公式计算 3 名员工的工作天数：
“员工 3 个月赚取的工资 / 给员工的日薪”

# 员工 3 个月赚取的工资

| | BOB | HARI | SAM |
|---|---|---|---|
| 0 | 43500 | 56000 | 30000 |
| 1 | 42500 | 44000 | 34800 |
| 2 | 44000 | 55000 | 30000 |

# 给员工的日薪

| | BOB | HARI | SAM |
|---|---|---|---|
| 0 | 1500 | 2000 | 1000 |
| 1 | 1700 | 2200 | 1200 |
| 2 | 2000 | 2500 | 1500 |

```python
Example:
import pandas as pd
import numpy as np
# Wages Earned by Employees in 3 months
data1=pd.DataFrame({'SAM':[30000,34800,30000],'BOB':[43500,42500,44000],'HARI':[56000,44000,55000]})
#Per-Day Wage given to Employees
data2=pd.DataFrame({'SAM':[1000,1200,1500],'BOB':[1500,1700,2000],'HARI':[2000,2200,2500]})
print("----------Wages Earned by Employees in 3 months-----------")
print(data1)
print("----------Per-Day Wage given to Employees-----------")
print(data2)
print("----------Total wages / Per day wages-----using '/'----")
print(data1/data2)
print("----------Total wages / Per day wages-----using 'div()'----")
print(data1.div(data2))
```

输出：

```
----------Wages Earned by Employees in 3 months-----------
   BOB  HARI   SAM
0  43500  56000  30000
1  42500  44000  34800
2  44000  55000  30000
----------Per-Day Wage given to Employees-----------
   BOB  HARI   SAM
0  1500  2000  1000
1  1700  2200  1200
2  2000  2500  1500
----------Total wages / Per day wages-----using '/'----
   BOB  HARI   SAM
0  29.0  28.0  30.0
1  25.0  20.0  29.0
2  22.0  22.0  20.0
----------Total wages / Per day wages-----using 'div()'----
   BOB  HARI   SAM
0  29.0  28.0  30.0
1  25.0  20.0  29.0
2  22.0  22.0  20.0
```

## 员工3个月工资 / 每日工资

| | BOB | HARI | SAM |
|---|---|---|---|
| 0 | 1500 | 2000 | 1000 |
| 1 | 1700 | 2200 | 1200 |
| 2 | 2000 | 2500 | 1500 |

## 总工资 / 每日工资-----使用 '/'

| | BOB | HARI | SAM |
|---|---|---|---|
| 0 | 29.0 | 28.0 | 30.0 |
| 1 | 25.0 | 20.0 | 29.0 |
| 2 | 22.0 | 22.0 | 20.0 |

## 总工资 / 每日工资-----使用 'div()'

| | BOB | HARI | SAM |
|---|---|---|---|
| 0 | 29.0 | 28.0 | 30.0 |
| 1 | 25.0 | 20.0 | 29.0 |
| 2 | 22.0 | 22.0 | 20.0 |

25) 什么是匹配操作？

答：在对DataFrame或Series执行二元运算时，如果两个对象的形状相同，则数据会按索引进行匹配。这是执行二元运算的默认方法。

26) 请给出一个使用`mul()`进行匹配操作的例子。

答：以下示例展示了1到9的2倍乘法表。正如你在输出中看到的，第一个DataFrame的值与第二个DataFrame中相同索引的值进行匹配以产生结果。这被称为匹配。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[2,2,2],'B':[2,2,2],'C':[2,2,2]})
data2=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print(data1)
print(data2)
print(data1*data2)
print(data1.mul(data2))
```

输出：

```
   A  B  C
0  2  2  2
1  2  2  2
2  2  2  2
   A  B  C
0  1  4  7
1  2  5  8
2  3  6  9
   A  B   C
0  2  8  14
1  4 10  16
2  6 12  18
   A  B   C
0  2  8  14
1  4 10  16
2  6 12  18
```

27) 什么是广播操作？

答：广播是一种方法，其中一个值、一行或一列用于与另一个对象的所有其他行或列执行算术运算。

28) 请给出一个使用`mul()`广播一个值的例子。

答：在前面展示2倍乘法表的例子中，第一个DataFrame全部是2。这样做是为了让2与第二个DataFrame的所有值进行匹配。我们可以使用广播方法将2与给定DataFrame的所有值关联起来，如下所示：

代码：

```python
import pandas as pd
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print(data1)
print("------将2广播到DataFrame的所有值-------")
print(data1.mul(2))
```

输出：

```
  A  B  C
0  1  4  7
1  2  5  8
2  3  6  9
------将2广播到DataFrame的所有值-------
  A   B   C
0  2   8  14
1  4  10  16
2  6  12  18
```

29) 请给出一个使用`sub()`广播一行的例子。

答：在给定的示例中，第一个DataFrame包含3位顾客在3种商品上的花费。

3位顾客购买的商品

| | 冰淇淋 | 披萨 | 爆米花 |
|---|---|---|---|
| 顾客 0 | 100 | 250 | 50 |
| 顾客 1 | 200 | 300 | 100 |
| 顾客 2 | 300 | 400 | 125 |

下表显示了按阶梯提供的产品折扣。这些阶梯可用于不同的优惠活动。

每个阶梯的折扣

| | 冰淇淋 | 披萨 | 爆米花 |
|---|---|---|---|
| 阶梯 0 | 10 | 5 | 15 |
| 阶梯 1 | 15 | 10 | 20 |
| 阶梯 2 | 20 | 15 | 25 |

为了显示如果提供“阶梯1”折扣，每位顾客每件商品需要支付的价格，我们可以使用`sub()`广播一行。

示例：

```python
import pandas as pd
import numpy as np
# 3位顾客购买的商品
data1=pd.DataFrame({'ICE CREAM':[100,200,300],'PIZZA':[250,300,400],'POP CORN':[50,100,125]})
#每个阶梯的折扣百分比
data2=pd.DataFrame({'ICE CREAM':[10,15,20],'PIZZA':[5,10,15],'POP CORN':[15,20,25]})
r=data2.loc[1,:]
print("-----3位顾客购买的商品-------")
print(data1)
print("-----每个阶梯的折扣-------")
print(data2)
print("------阶梯1折扣----")
print(r)
print("--------- 如果提供阶梯1折扣-----")
print(data1.sub(r))
```

输出：

```
-----3位顾客购买的商品-------
   ICE CREAM  PIZZA  POP CORN
0        100    250         50
1        200    300        100
2        300    400        125
-----每个阶梯的折扣-------
   ICE CREAM  PIZZA  POP CORN
0         10      5         15
1         15     10         20
2         20     15         25
------阶梯1折扣----
ICE CREAM    15
PIZZA        10
POP CORN     20
Name: 1, dtype: int64
--------- 如果提供阶梯1折扣-----
   ICE CREAM  PIZZA  POP CORN
0         85    240         35
1        185    290         80
2        280    385        105
```

30) 请给出一个使用`add()`广播一列的例子。

答：在给定的示例中，第一个DataFrame包含3位顾客在3种商品上的花费。

3位顾客购买的商品

| | 冰淇淋 | 披萨 | 爆米花 |
|---|---|---|---|
| 顾客 0 | 100 | 250 | 50 |
| 顾客 1 | 200 | 300 | 100 |
| 顾客 2 | 300 | 400 | 125 |

下表显示了按阶梯提供的产品折扣。这些阶梯可用于不同的优惠活动。

每个阶梯的折扣

| | 冰淇淋 | 披萨 | 爆米花 |
|---|---|---|---|
| 阶梯 0 | 10 | 5 | 15 |
| 阶梯 1 | 15 | 10 | 20 |
| 阶梯 2 | 20 | 15 | 25 |

为了显示如果冰淇淋的折扣也适用于披萨和爆米花，每位顾客需要支付的价格，我们可以使用`sub()`广播一列。

代码：

```python
import pandas as pd
import numpy as np
# 3位顾客购买的商品
data1=pd.DataFrame({'ICE CREAM':[100,200,300],'PIZZA':[250,300,400],'POP CORN':[50,100,125]})
#每个阶梯的折扣
data2=pd.DataFrame({'ICE CREAM':[10,15,20],'PIZZA':[5,10,15],'POP CORN':[15,20,25]})
#提取冰淇淋的折扣
c=data2.loc[:,'ICE CREAM']

print("-----3位顾客购买的商品--------")
print(data1)
print("-----每个阶梯的折扣--------")
print(data2)
print("-------冰淇淋的折扣----")
print(c)
print("--------- 如果冰淇淋的折扣适用于所有商品-----")

print(data1.sub(c,axis='rows'))
```

输出：

```
-----3位顾客购买的商品--------
  ICE CREAM  PIZZA  POP CORN
0        100    250        50
1        200    300       100
2        300    400       125
-----每个阶梯的折扣--------
  ICE CREAM  PIZZA  POP CORN
0         10      5        15
1         15     10        20
2         20     15        25
-------冰淇淋的折扣----
0    10
1    15
2    20
Name: ICE CREAM, dtype: int64
--------- 如果冰淇淋的折扣适用于所有商品-----
  ICE CREAM  PIZZA  POP CORN
0         90    240        40
1        185    285        85
2        280    380       105
```

注意：默认匹配是按列进行的，为了按行匹配，我们需要在`sub()`中使用`axis='rows'`。

31) 什么是缺失数据？

答：
a) 缺失数据是指对计算没有意义的值。
b) 缺失数据，顾名思义，就是没有值（空白）或无意义的数据（如NaN、NULL或None），因此它无法帮助数据分析过程。

32) 什么是处理缺失数据？

答：
a) 由于缺失数据会对数据分析过程产生不利影响，我们必须处理缺失数据。
b) 可以采取以下步骤来处理缺失数据：
- i) 使用`isnull()`识别缺失数据
- ii) 删除：使用`dropna()`移除缺失数据
- iii) 填充：使用`fillna()`用相关数据填充缺失数据

33) 解释如何使用`isnull()`识别缺失数据。

答：通过使用`isnull()`，我们可以识别空值。空值将显示为‘True’，所有其他值将显示为‘False’。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'ITEM':['Pen','Pencil','Ruler'],'PRICE': [7,np.nan,6],'QTY':[90,np.nan,80]})
print(data1)

print('----识别空值----\n')
print(data1.isnull())

print('所有空值都显示为True')
```

输出：

```
     ITEM  PRICE   QTY
0     Pen    7.0  90.0
1  Pencil    NaN   NaN
2   Ruler    6.0  80.0
----识别空值----

    ITEM  PRICE    QTY
0  False  False  False
1  False   True   True
2  False  False  False
所有空值都显示为True
```

34) 解释如何使用`dropna()`删除缺失数据。

答：通过使用`dropna()`，我们可以删除所有包含空值的行。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'ITEM':['Pen','Pencil','Ruler'],'PRICE':
[7,np.nan,6],'QTY':[90,np.nan,80]})
print(data1)

print('----识别空值----\n')
print(data1.dropna())

print('所有空值都显示为True')
```

输出：

```
     ITEM  PRICE   QTY
0     Pen    7.0  90.0
1  Pencil    NaN   NaN
2   Ruler    6.0  80.0
----识别空值----

    ITEM  PRICE   QTY
0     Pen    7.0  90.0
2   Ruler    6.0  80.0
所有空值都显示为True
```

注意：即使只有一个值是 NaN，整行也会被删除，而不需要整行都是 NaN。

35) 解释如何使用 `fillna()` 用相关数据填充缺失数据。

答：
通过 `fillna()`，所有空值都可以用相关数据填充。

示例 1：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'ITEM':['Pen','Pencil','Ruler'],'PRICE':
[7,np.nan,6],'QTY':[90,np.nan,80]})
print(data1)

print('----identify null values----\n')
print(data1.fillna({'ITEM':'-','PRICE':'x','QTY':'*'}))
```

输出：

```
      ITEM  PRICE   QTY
0      Pen    7.0  90.0
1   Pencil    NaN    NaN
2    Ruler    6.0  80.0
----identify null values----

      ITEM PRICE QTY
0      Pen     7  90
1   Pencil     x   *
2    Ruler     6  80
```

示例 2：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'EMP':[1,np.nan,3],'EMP_NAME':
[4,np.nan,6],'SAL':[7,np.nan,9]})
print(data1)
da1=data1.fillna({'EMP':'0','EMP_NAME':'xxx','SAL':'000'})
print(da1)
```

输出：

```
  EMP EMP_NAME  SAL
0  1.0      4.0  7.0
1  NaN      NaN  NaN
2  3.0      6.0  9.0
  EMP EMP_NAME  SAL
0    1      4    7
1    0    xxx  000
2    3      6    9
```

36) 举例说明 Pandas 的 `equals()` 函数。

答：
a) `equals()` 函数用于比较 Pandas 中的两个对象（DataFrame 或 Series）。
b) 因为当存在 NaN 值时，`==` 比较运算符不起作用。
c) 示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame([])
data2=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
data1.equals(data2)
```

输出：
True

37) 解释布尔归约（Boolean Reductions）的含义。

答：
a) 布尔归约是将一个二维布尔值数组（True/False）归约为一个一维布尔值数组的过程。
b) 示例 1：未使用布尔归约的结果：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
data1>5
```

输出：

```
       A      B      C
0  False  False   True
1  False  False   True
2  False   True   True
```

c) 示例 2：使用 `all()` 进行布尔归约的结果：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print(data1)
print((data1>5).all())
```

输出：

```
   A  B  C
0  1  4  7
1  2  5  8
2  3  6  9

A    False
B    False
C     True
```

38. 列出布尔归约函数。

答：
i) `any()`
ii) `all()`
iii) `sum()`

39. 给出 `any()` 函数的示例。

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print((data1>5).any())
```

输出：

```
   A  B  C
0  1  4  7
1  2  5  8
2  3  6  9

A    False
B     True
C     True
```

40. 解释 `sum()` 并给出示例。

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print((data1>5).sum())
```

输出：

```
   A  B  C
0  1  4  7
1  2  5  8
2  3  6  9

A    0
B    1
C    3
```

41. 解释合并数据框（Combining Dataframes）的含义。

答：合并数据框是使用两个具有相似值的数据框来克服缺失值问题的过程。

42. 列出可用于合并数据框的函数：

答：
1) `combine_first()`
2) `concat()`
3) `merge()`

43. 举例说明 `combine_first()` 的用法：

答：`combine_first()` 用于两个具有相似值的数据框。如果一个数据框中缺少某些值，而另一个数据框中存在这些值，则会选取该值来填充缺失数据。这个过程也称为修补（Patching）。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'EMP':[101,np.nan,103,104],'EMP_NAME':
['SAM','JOHN','MARK','LUKE'],'SAL':[7000,np.nan,9000,8000]})
data2=pd.DataFrame({'EMP':[101,102,103],'EMP_NAME':
['SAM',np.nan,'MARK'],'SAL':[7000,8000,9000]})
print(data1)
print(data2)
print(data1.combine_first(data2))
```

输出：

```
    EMP EMP_NAME     SAL
0  101.0      SAM  7000.0
1    NaN     JOHN     NaN
2  103.0     MARK  9000.0
3  104.0     LUKE  8000.0

  EMP EMP_NAME   SAL
0  101      SAM  7000
1  102      NaN  8000
2  103     MARK  9000

    EMP EMP_NAME     SAL
0  101.0      SAM  7000.0
1  102.0     JOHN  8000.0
2  103.0     MARK  9000.0
3  104.0     LUKE  8000.0
```

44. 举例说明 `concat()` 的用法：

答：`concat()` 用于两个具有相似结构的数据框。它将一个数据框的值附加到另一个数据框。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'EMP':[101,102,103],'EMP_NAME':
['SAM','JOHN','MARK'],'SAL':[7000,np.nan,9000]})
data2=pd.DataFrame({'EMP':[101,102,103],'EMP_NAME':
['SAM',np.nan,'MARK'],'SAL':[7000,8000,9000]})
print(data1)
print(data2)
print(pd.concat([data1,data2]))
```

输出：

```
   EMP EMP_NAME     SAL
0  101      SAM  7000.0
1  102     JOHN     NaN
2  103     MARK  9000.0

   EMP EMP_NAME   SAL
0  101      SAM  7000
1  102      NaN  8000
2  103     MARK  9000

   EMP EMP_NAME     SAL
0  101      SAM  7000.0
1  102     JOHN     NaN
2  103     MARK  9000.0
0  101      SAM  7000.0
1  102      NaN  8000.0
2  103     MARK  9000.0
```

45. 举例说明 `merge()` 的用法：

答：`merge()` 用于合并两个至少有一个共同列名的数据框。它使用共同列作为参考来合并两个数据框中所有可用的值。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'EMP':[101,102,103],'EMP_NAME':
['SAM','JOHN','MARK']})
data2=pd.DataFrame({'EMP':[101,102,103],'SAL':[7000,8000,9000]})
print(data1)
print(data2)
print(pd.merge(data1,data2))
```

输出：

```
   EMP EMP_NAME
0  101      SAM
1  102     JOHN
2  103     MARK
```

```
   EMP   SAL
0  101  7000
1  102  8000
2  103  9000
```

```
   EMP EMP_NAME   SAL
0  101      SAM  7000
1  102     JOHN  8000
2  103     MARK  9000
```

# 第五章：Python Pandas 与 .csv 和 sql 表

1. 举例说明如何将数据框保存为 .csv 文件？

答：以下示例展示了如何将名为 data1 的数据框保存到本地驱动器的 mydata.csv 文件中。

示例：

```python
import pandas as pd
import numpy as np
data1=pd.DataFrame({'A':[1,2,3],'B':[4,5,6],'C':[7,8,9]})
print(data1)
data1.to_csv("d:\mydata.csv")
```

输出：

mydata.csv 将包含数据框的数据。

2. 举例说明如何将 .csv 文件保存为数据框？

答：以下示例展示了如何从本地磁盘读取 mydata.csv 文件的数据到 data1 数据框：

代码：

```python
import pandas as pd
import numpy as np
data1= pd.read_csv("d:\mydata.csv")
```

3. 如何将 .csv 文件读入数据框并显示？

答：
i) 使用 `.read_csv()`
ii) 示例：以下示例从 "d:\Library.csv" 读取内容，并将其存储在数据框中。

"d:\Library.csv"

| B_No | Title | Pages |
|---|---|---|
| 101 | The Duck Catcher | 105 |
| 102 | Noah's Law | 200 |
| 103 | Ghost Club series | 250 |

代码：

```python
import pandas as pd
book=pd.read_csv("D:\Library.csv")
print(book)
book.to_csv("D:\Library1.csv")
```

输出：

```
   B_No              Title  Pages
0   101  The Duck Catcher    105
1   102        Noah's Law    200
2   103  Ghost Club series    250
```

注意：可以通过在 MS Excel 中输入数据并将其保存为 .csv 格式来创建 .csv 文件。同时注意路径中使用了 `\` 而不是 `/`。

4. 如何将数据框的内容写入 .csv 文件？

答：
i) 使用 `.to_csv()`
ii) 示例：以下示例将数据框的内容写入 .csv 文件 "d:\Library1.csv"

代码：

```python
import pandas as pd
Stud_details=pd.Series({'SAM':80,'STEVE':75,'LUKE':94,'BOB':88})
print(Stud_details)
Stud_details.to_csv("D:\Library1.csv")
```

输出：

```
SAM      80
STEVE    75
LUKE     94
BOB      88
```

注意：数据保存在 D:\Library1.csv 中。

| SAM | 80 |
|---|---|
| STEVE | 75 |
| LUKE | 94 |
| BOB | 88 |

5. 如何将 SQL 表读入 Python 数据框？

答：
i) 使用数据框对象的 `read_sql()` 函数来读取 SQL 表。
ii) 示例：以下程序读取一个名为 shipping 的表，该表位于名为 Blue_Dart 的数据库中，位置为 "E:\ SQL Lite \ Blue_Dart"。读取的数据被输入到数据框中，然后显示在屏幕上。

代码：

```python
import pandas as pd
import sqlite3 as sq  # sqlite3 用于操作 SQL 数据库

## 建立连接
con=sq.connect('E:\SQL Lite\ Blue_Dart')

## 从表中获取数据
ship=pd.read_sql("select * from shipping;",con)

## 在屏幕上打印数据框
print(ship)
```

输出：

| index | Order ID | Ship Date | City | Postal Code | Category | Tariff |
|---|---|---|---|---|---|---|
| 0 | C101 | 11/11/2016 | Los Angeles | 90032 | Bookcases | 21.91 |
| 1 | C102 | 11/11/2016 | Henderson | 42420 | Chairs | 102.58 |
| 2 | C103 | 6/16/2016 | Los Angeles | 90031 | Labels | 4.87 |

| 4.87 | 3 | 3 | C104 | 10/18/2015 | 劳德代尔堡 | 33311 | 表格 |
| 150.03 | 4 | 4 | C105 | 10/18/2015 | 洛杉矶 | 90036 | 存储 |
| 140.52 | | | | | | | |

6.  如何将数据框的内容写入 SQL 表？
答：
i) 使用数据框对象的 **to_sql()** 函数来读取 SQL 表。
ii) 示例：以下程序将一个名为 empdata 的数据框写入名为 emp 的数据库中一个名为 'emptable' 的 SQL 表。

**代码：**

```
import pandas as pd
import sqlite3 as sq
#creating a data from called empdata
empdata=pd.Series({'eno':104,'ename':'John','age':36,'sal':5000})
#printing the empdata data frame
print(empdata)
#creating a connection
con=sq.connect('E:\SQL Lite\emp')
#storing the data frame into a table called emptable
empdata.to_sql("emptable",con)
```

**输出：**

```
eno      104
ename    John
age       36
sal     5000
```

使用数据框提供的数据，在 sqlite 中创建了 emptable 表：

数据库

结构

数据

约束

按名称筛选

网格视图

表单视图

+   - emp (SQLite 3)
  - 表 (1)
    - emptable
  - 视图

| 索引 | 0 |
|---|---|
| 1 eno | 104 |
| 2 ename | John |
| 3 age | 36 |
| 4 sal | 5000 |

# **感谢您阅读本书**

如果您喜欢这本书或觉得它有用，我将非常感激您能在亚马逊上发布一篇简短的评论。您的支持确实起到了作用，我会亲自阅读所有评论，以便获取您的反馈，让这本书变得更好。

再次感谢您的支持！