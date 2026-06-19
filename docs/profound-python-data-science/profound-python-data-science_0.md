
# Python 数据科学高级指南


## Numpy 基础

Numpy 库可用于处理数字或进行数学或统计运算。要使用该库中的函数，必须添加如下导入语句：

```python
import numpy as np
```

名称`np`是 Numpy 库的简称。虽然可以选择其他名称，但使用`np`是合适的，因为它被广泛使用且是惯例。

在以下章节中，如果 Python 主题（如数组或类型）的使用方式与 Python 中相同，则不会对其进行解释。重点将放在与 Numpy 相关的主题上。

### 数组

Numpy 库包含一个名为`ndarray`的数组类。除了正常的数组操作外，它还包含处理不同维度数组、更改维度数量或大小、支持许多实用函数等功能。这些主题将在需要时进行解释。

#### 一维数组

可以使用`array()`函数创建`ndarray`。此函数接受一个 Python 数组作为参数。如果未给出元素，则返回一个空数组，如下所示：

```python
[] )
```

如果存在值，则将参数作为数组给出，如下所示：

```python
myvector=np.array( [3,6,1,5] )
```

要打印数组的元素，可以将其传递给`print()`函数，如下所示：

```python
print("array:\n",myvector)
```

控制台输出将如下所示：

```
[3 6 1 5]
```

可以使用`for`循环打印元素，如下所示：

```python
for i in range(0,4):
    print((i+1),"Element: ",myvector[i])
```

##### 示例

创建数组的示例如下所示：

```python
import numpy as np

vector_empty=np.array([])
vector_initialized=np.array([3,6,1,5])

print("Empty Vector:\n",vector_empty)
print("Initialized Vector:\n",vector_initialized)

print("Vector Elements:")
for i in range(0,4):
    print("Element ",(i+1),":",vector_initialized[i])
```

上面声明了两个数组。第一个创建了一个空数组。第二个通过提供一个包含元素的 Python 数组进行初始化。

屏幕输出如下所示：

```
Empty Vector:[]
Initialized Vector:[3 6 1 5]
Vector Elements:
Element  1 :  3
Element  2 :  6
Element  3 :  1
Element  4 :  5
```

#### 数组元素

可以对数组进行许多操作。其中一些是插入和删除。

##### 追加

可以使用`append()`函数向数组添加元素。示例：

```python
vector=np.append( vector, 11 )
```

此调用将元素 11 添加到数组末尾。

##### 插入

可以使用`insert()`函数在任何位置放置元素，而不是添加到末尾。示例：

```python
vector=np.insert( vector, 2, 12 )
```

此调用将值 12 放入索引值为 2 的元素（即第 3 个元素）。该位置及其后的元素将依次向前移动。

##### 删除

要按索引删除元素，可以使用`delete()`函数。示例：

```python
vector=np.delete( vector, 3 )
```

此操作后，索引 3 之后的元素将向后移动。

##### 示例

下面的示例包含追加、插入和删除操作。

下面是一个包含追加、插入和删除操作的示例：

```python
import numpy as np

vector=np.array([3,6,1,5])
print("Vector Initialized:\n",vector)

vector=np.append( vector, 11 )
print("Vector Appended:\n",vector)

vector=np.insert( vector, 2, 12 )
print("Vector Inserted:\n",vector)

vector=np.delete( vector, 3 )
print("Vector Deleted:\n",vector)
```

屏幕输出如下所示：

```
Array Initialized:[3 6 1 5]
Array Initialized:[ 3  6  1  5 11]
Array Initialized:[ 3  6 12  1  5 11]
Array Initialized:[ 3  6 12  5 11]
```

#### 数组的元素类型

除非另有指定，数组中元素的类型由作为参数给出的值决定。但是，可以将其定义为特定类型。以下章节包含有关数组中元素类型的一些信息。

##### 获取元素类型

如果数组定义如下：

```python
vector=np.array( [3, 6, 1, 5] )
```

数组中元素的类型定义为`int32`。这里的数字 32 表示整数为 32 位。

要了解数组中元素的类型，可以使用数组对象中的`dtype`（数据类型）字段。例如，下面的代码

```python
print("Array Type:", vector.dtype)
```

将打印如下结果：

```
Array Type: int32
```

如果数组中元素的类型存在差异，则选择最宽的类型。例如，如果数组包含整数元素且元素类型选择为`float64`。例如，下面的代码

```python
vector_mixed=np.array( [3, 6.2, 1, 5] )
```

值 6.2 是一个实数，数组的类型将为`float64`。这是一个 64 位浮点数，在某些语言中称为双精度。

##### 设置元素类型

要定义数组中元素的类型，在初始化时将`dtype`（数据类型）属性作为参数给出。例如，代码

```python
vector_long=np.array( [3, 6, 1, 5], dtype='int64' )
```

将`int64`定义为类型。这是一个 64 位整数，在某些语言中称为长整型。

##### 舍入

函数`around()`可用于移除浮点（实）数的小数部分。例如，下面的代码

```python
vector_round = np.around( vector_real )
```

将浮点数数组转换为整数值。

可以使用该函数来减少小数位数，而不是移除所有小数部分。为此，可以使用名为`decimals`的属性。例如，下面的代码

```python
vector_rounder = np.around( vector_real, 2 )
```

将值舍入到小数点后 2 位。

##### 示例

一个包含数组元素类型操作的完整示例如下所示：

```python
import numpy as np

vector=np.array([3,6,1,5])
print("Array Type:", vector.dtype)

vector_mixed=np.array([3, 6.2, 1, 5])
print("Array Type Mixed:", vector_mixed.dtype)

vector_long=np.array([3, 6, 1, 5], dtype='int64')
print("Array Type Long:", vector_long.dtype)

vector_real=np.array([3.14159, 2.71828,1.61803,2.41421])
vector_round = np.around( vector_real )
print("Round Array:")
print(vector_round)

vector_rounder = np.around( vector_real, 2 )
print("Rounder Array:")
print(vector_rounder)
```

屏幕输出：

```
Array Type: int32
Array Type Mixed: float64
Array Type Long: int64
Round Array:
[3. 3. 2. 2.]
Rounder Array:
[3.14 2.72 1.62 2.41]
```

#### 数组算术

Numpy 库包含许多关于数组的数学运算。其中包括线性代数和统计学等许多高级主题。这里解释了经常使用的那些。

##### 基本操作

有一些操作（如`multiply()`和`divide()`）可用于处理两个数组的对应元素。这些称为数组操作。例如，如果有两个数组如下：

```python
vec1=np.array([2.1,2.2,2.3])
vec2=np.array([1.1,1.2,1.3])
```

可以对它们使用一些算术操作，如下所示：

```python
vec_added = vec1 + vec2
vec_subtracted = vec1 - vec2
vec_multiplied = vec1 * vec2
vec_divided = vec1 / vec2
```

##### 数学函数

除了基本操作外，还有许多用于数组的函数。例如，`sqrt()`（平方根）函数可以如下使用：

```python
vec_rooted = np.sqrt( vec1 )
```

上面返回的结果是一个数组，其元素是作为参数给出的数组元素的平方根。

有些函数返回单个标量值，而不是返回另一个数组。例如，`sum()`函数获取数组中元素的总和。可以如下使用：

```python
vec_summed = np.sum( vec1 )
```

名为`dot()`的函数查找两个向量的点积，就像线性代数中的向量一样。

##### 裁剪

要将数组的元素保持在某个值范围内，可以使用`clip()`函数。最小值和最大值作为参数给出给此函数。例如，要使数组中的所有值都在-10 和 10 之间，可以如下调用：

```python
vec_clipped = np.clip( vec_untamed, -10, 10 )
```

在结果数组中，所有低于-10 的元素将等于-10，所有高于 10 的元素将等于 10。

如果需要，可以在一个方向上进行裁剪。例如，`minimum()`函数裁剪高于某个值的值。据此，可以确保最小值为 10，如下所示：

```python
vec_minimized = np.minimum( vec_untamed, 10 )
```

`maximum()`函数可以执行与此相反的操作。例如，为了将所有值保持在-10 以下，可以编写如下语句：

```python
vec_maximized = np.maximum( vec_untamed, -10 )
```

名称`minimum`和`maximum`可能会混淆并反向使用。单词`minimum`不包含将数组值设为最小值的含义。相反，高于参数的值将被最小化到该值。也就是说，高于参数的值将等于该值。`maximum`函数也是如此。所有低于参数的其他值将被最大化到该值。

##### 示例

一个包含各种数学运算的示例如下所示：

```python
import numpy as np

vec1=np.array([2.1,2.2,2.3])
vec2=np.array([1.1,1.2,1.3])

vec_added = vec1 + vec2
print("Added: ",vec_added)

vec_subtracted = vec1 - vec2
print("Subtracted: ",vec_subtracted)

vec_multiplied = vec1 * vec2
print("Multiplied: ",vec_multiplied)

vec_divided = vec1 / vec2
print("Divided: ",vec_divided)

vec_rooted = np.sqrt(vec1)
print("Square Rooted: ",vec_rooted)

vec_summed = np.sum(vec1)
print("Summated: ",vec_summed)

vec_dot = np.dot(vec1,vec2)
print("Dot Product: ",vec_dot)

vec_untamed=np.array([ 3, -1, 7, 5 ])

vec_clipped = np.clip( vec_untamed, -10, 10 )
print("Clipped:")
print(vec_clipped)

vec_minimized = np.minimum( vec_untamed, 10 )
print("Minimized:")
print(vec_minimized)

vec_maximized = np.maximum( vec_untamed, -10 )
print("Maximized:")
print(vec_maximized)
```

屏幕输出：

```
[3.2 3.4 3.6]
[1. 1. 1.]
[2.31 2.64 2.99]
[1.90909091 1.83333333 1.76923077]
Square Rooted: [1.44913767 1.4832397  1.51657509]
Summated: 6.6000000000000005
Dot Product: 7.940000000000001
Clipped:
[-10  3 -1 -10   7   5]
Minimized:
[ 3 -1  7  5]
Maximized:
[ 3 -1  7  5]
```

#### 数组创建

Numpy 库包含一些关于数组创建的有用函数。

##### 空数组

`empty()`函数创建一个未进行任何初始化的数组。该函数接受一个形状值，该值包含数组的大小。数组的元素未分配任何值。这些值将是内存中的任何值。

例如，下面的代码：

```python
array_empty = np.empty( 4 )
```

将创建一个包含 4 个元素的数组。如果在控制台上打印该数组，它们可能等于任何值。

##### 零数组

要创建一个元素都等于 0 的数组，可以使用`zeros()`函数。例如，如下使用

```python
array_zeros = np.zeros( 4 )
```

将创建如下数组：

```
[0. 0. 0. 0.]
```

##### 全 1 数组

如果需要数组中的所有值都为 1，可以使用`ones()`函数。示例：

```python
array_ones = np.ones( 4 )
```

结果将如下所示：

```
[1. 1. 1. 1.]
```

##### 全填充数组

要将数组的所有元素设置为 0 或 1 以外的特定值，可以使用`full()`函数。例如，下面的代码

```python
array_full = np.full( 4, 3.14 )
```

将创建一个包含 4 个相同值的元素的数组：

```
[3.14 3.14 3.14 3.14]
```

##### 类似数组

在某些情况下，必须初始化一个与另一个数组相似的数组。即使数组的值不同，它们的大小也必须相等。为此，使用以`_like`结尾的函数。例如，有一个名为`ones_like`的`ones()`版本，它创建一个与作为参数给出的数组相同大小的新数组，并且只包含值 1。

例如，让我们创建一个这样的数组：

```python
array_sample = np.array( [9.1, 9.2, 9.3, 9.4 ] )
```

可以如下获得一个相同大小的数组：

```python
array_like = np.ones_like( array_zeros )
```

```
[1. 1. 1. 1.]
```

如所见，数组的形状（大小）是相同的。

##### 示例

下面是数组创建的完整示例：

```python
import numpy as np

array_empty = np.empty( 4 )
array_zeros = np.zeros( 4 )
array_ones = np.ones( 4 )
array_full = np.full( 4, 3.14 )
array_like = np.ones_like( array_zeros )

print("Array Empty: ",array_empty)
print("Array Zeros: ",array_zeros)
print("Array Ones: ",array_ones)
print("Array Full: ",array_full)
print("Array Like: ",array_like)
```

当脚本运行时，将产生如下结果：

```
Array Empty:  [0.00000000e+000 4.24399158e-314 1.11086480e-310 3.46724292e+125]
Array Zeros: [0. 0. 0. 0.]
Array Ones: [1. 1. 1. 1.]
Array Full: [3.14 3.14 3.14 3.14]
Array Like: [1. 1. 1. 1.]
```

##### 随机数组

在某些情况下，可能需要出于测试等原因创建一个随机值数组。为此，可以给出一个区间或大小。或者，提供最小值或最大值来创建值。

###### 均匀分布

有两种随机生成值的方法。最基本的方法是在给定区间内以相等的权重创建它们。这称为均匀分布。为此，可以使用`numpy.random`包的`uniform()`函数。

例如，要生成 100 到 200 之间的随机值，可以编写如下代码：

```python
randoms_uniform = np.random.uniform(low=100, high=200, size=10)
```

###### 正态分布

在某些情况下，使用均匀分布（为每个值提供相等的概率）是不正确的。例如，如果需要生成 140 厘米到 200 厘米之间的人类身高，均匀分布将给出大约相同数量的平均身高的人与高或矮的人。实际上，大多数人都接近平均体重。

在这种情况下，需要正态分布。可以使用随机包的`normal()`函数。此函数接受一个（平均）值和一个标准差。例如，要生成 1000 个平均值为 10、标准差为 2 的数字，可以编写如下代码：

```python
randoms_normal = np.random.normal(loc=10, scale=2, size=1000 )
```

##### 形状

可以为多维值生成随机值。为此，将形状值作为大小参数给出。例如，下面的代码

```python
randoms_table = np.random.uniform(low=1, high=6, size=(10,4))
```

生成一个 10 行 4 列的表格。

###### 未缩放的均匀分布

函数`uniform()`是生成随机值的函数的缩放版本。实际上，它返回 0 到 1 之间未缩放值的缩放版本。在必要时，可以使用名为`rand()`的原始函数生成 0 到 1 之间的值。0 包含在内，1 不包含在内。

例如，下面的代码生成 10 个 0 到 1 之间的值：

```python
raw_uniform = np.random.rand(10)
```

可以使用加法和乘法来创建缩放值。例如，下面的代码生成 1 到 6 之间的值：

```python
scaled_uniform = 1 + np.random.rand(10) * 5
```

###### 未缩放的正态分布

函数`normal()`用于正态分布的缩放随机值。相反，可以使用`randn()`函数获取未缩放的值。在这种情况下，平均值为 0，标准差为 1。

例如，要生成 10 个正态分布的值，可以编写如下代码：

```python
raw_normal = np.random.randn(10)
```

要获得缩放的正态分布值，可以使用加法和乘法。例如，可以如下生成平均值为 1.65、标准差为 0.80 的值：

```python
scaled_normal = 1.65 + np.random.randn(10) * 0.80
```

##### 示例

生成均匀分布和正态分布的示例如下所示：

```python
import numpy as np

randoms_uniform = np.random.uniform(low=1, high=6, size=10)
print("Random Uniform:")
print(randoms_uniform)

randoms_normal = np.random.normal(loc=10, scale=2, size=10)
print("Random Normal:")
print(randoms_normal)

randoms_table = np.random.uniform(low=1, high=6, size=(10,4))
print("Random Shape:")
print(randoms_table)

raw_uniform = np.random.rand(10)
print("Unscaled Uniform:")
print(raw_uniform)

scaled_uniform = 1 + np.random.rand(10) * 5
print("Scaled Uniform:")
print(scaled_uniform)

raw_normal = np.random.randn(10)
print("Unscaled Normal:")
print(raw_normal)

scaled_normal = 1.65 + np.random.randn(10) * 0.80
print("Scaled Normal:")
print(scaled_normal)
```

屏幕输出如下所示：

```
Random Uniform:
[4.14924546 5.0892176  2.17826297 3.75573086 3.96998714 4.3834818
 5.39949009 4.42230065 3.71493363 5.8858942 ]
Random Normal:
[ 0.37250005  1.29308759  1.12574982  2.29519397  0.22524784  2.31460307
 -0.30476728  1.72642302  2.07966287  2.25794862]
Random Shape:
[[5.91611544 3.47040047 3.45618376 4.46078118]
 [1.80608998 1.3105563  5.90248783 2.05665497]
 [4.5810196  2.03124301 5.66961996 3.41638577]
 [3.97096261 2.44828748 2.79846319 5.98624958]
 [4.52891302 1.7663848  5.81336016 1.85905537]
 [1.2196378  4.17211376 1.4077512  2.00622493]
 [1.50316645 1.16251607 1.95916963 2.97749935]
 [4.29155709 3.57238931 5.98330712 1.01213065]
 [3.12531659 1.0949478  1.80932482 2.59581147]
 [1.03468479 1.57088569 5.48889442 2.49317075]]
Unscaled Uniform:
[6.50105226e-01 2.21312460e-01 3.60779508e-01 4.83738630e-04
 6.99551789e-02 4.93976492e-01 5.52494634e-01 6.04063606e-01
 7.11409801e-01 9.71567777e-04]
Scaled Uniform:
[4.06753834 1.77902849 4.3422241  2.19880359 4.81782299 3.47210393
 3.17924616 3.4961805  1.71877501 3.61102586]
Unscaled Normal:
[0.21734653 1.77864687 0.92659831 1.25674666 1.99716114 0.90514741
 1.0738606  1.43234289 2.05042241 1.72919017]
Scaled Normal:
[ 1.33032433 -0.35547258 -0.32053103 -0.25734489 -0.8533007   1.28150615
  0.29883528 -0.36299286 -1.98050222  0.03163988]
```

#### 二维数组

以数组为元素的数组称为二维数组。这些对应于表或矩阵等数据结构。

##### 初始化

可以通过如下初始化来定义二维数组：

```python
matrix=np.array([
    [11.0,12.0,13.0],
    [21.0,22.0,23.0],
    [31.0,32.0,33.0] ])
```

这里，方括号定义了一个数组。二维数组是数组的数组。这样的数组可以在控制台上打印如下：

```python
print("Matrix:\n",matrix);
```

控制台输出将如下所示：

```
Matrix:
[[11. 12. 13.]
 [21. 22. 23.]
 [31. 32. 33.]]
```

##### 形状

数组包含一个名为`shape`的元组字段，该字段显示数组的维度。在必要时，可以如下获取二维数组的行数和列数：

```python
row_count, column_count = matrix.shape
```

##### 嵌套 For 循环

可以使用嵌套 for 循环处理二维数组。示例：

```python
row_count, column_count = matrix.shape
print("Elements of the Matrix:")
for i in range(0,row_count):
    for j in range(0,column_count):
        print(matrix[i][j]," ",end='')
    print()
```

在上面的代码中，一个空字符串被传递给`print()`函数的`end`参数。这样同一行中的数字可以并排写入。为了将每一行写在单独的行中，进行一个空的`print()`函数调用。控制台输出将如下所示：

```
Elements of the Matrix:
11.0 12.0 13.0  
21.0 22.0 23.0  
31.0 32.0 33.0  
```

二维数组可以在 for 循环中显示。在这种情况下，获取并打印每一行。示例：

```python
print("Dizeyin Dikeçleri:")
for i in range(0,row_count):
    print(matrix[i])
```

控制台输出如下：

```
[11. 12. 13.]
[21. 22. 23.]
[31. 32. 33.]
```

由于打印的对象是数组，因此在两端打印了一对方括号。

##### 堆叠

有一种名为`stack`的方法可以合并两个多维数组。但是，有一个选项可以选择是水平还是垂直执行堆叠。如果第二个数组的行被添加到第一个数组的行中，则称为垂直堆叠。这可以通过`vstack()`（垂直堆叠）函数获得。例如，假设有两个数组如下：

```python
vertical1=np.array([
    [11.0,12.0,13.0],
    [21.0,22.0,23.0],
    [31.0,32.0,33.0] ])

vertical2=np.array([
    [41.0,42.0,43.0],
    [51.0,52.0,53.0] ])
```

可以如下进行垂直堆叠操作：

```python
vertical = np.vstack( (vertical1, vertical2) )
```

此操作后，3x3 和 2x3 的数组合并为 5x3。换句话说，2 行被添加到 3 行，变成了 5 行。操作如下

