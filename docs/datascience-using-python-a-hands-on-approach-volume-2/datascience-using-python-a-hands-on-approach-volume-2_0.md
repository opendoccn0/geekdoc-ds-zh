
![](img/cover00136.jpeg)

# 使用 Python 进行数据科学：实践方法 第二卷

### 作者：VENKATESH PAPPAKRISHNAN，博士

*SciPy、Matplotlib、Scikit-Learn、ScraPy、BeautifulSoup、Seaborn 和 Requests*

**免责声明：**

本书中提供的建议和策略可能并不适用于所有情况。本书的销售基于以下理解：作者和出版商均不对因采纳本书建议而产生的任何结果负责。对本书所介绍主题和模块的理解速度与深度，取决于读者在编程语言方面的经验以及学习投入程度，作者和出版商对此概不负责。

版权所有 © 2022 Venkatesh Pappakrishnan。保留所有权利。

*未经出版商事先书面许可，不得以任何形式或任何方式（包括影印、录制或其他电子或机械方法）复制、分发或传播本出版物的任何部分，但评论中引用的简短摘录以及版权法允许的某些其他非商业用途除外。*

ISBN-13: 978-1-959084-10-5

请通过 `pappakrishnan.venkatesh@gmail.com` 联系作者 https://medium.com/@venkatesh.pappakrishnan

https://www.linkedin.com/in/venkateshpappakrishnan/ https://twitter.com/VPappakrishnan

*献给未来的数据科学家和数据工程师*

# 目录

前言 ..........................................................................................................................................................8

致谢 ....................................................................................................................................9

作者简介.....................................................................................................................................10

引言 .............................................................................................................................................11

SciPy .............................................................................................................................................................12

## SciPy 组织结构

## 1.1 SciPy 常量

*1.1.1 SciPy 中的常量*

物理常量：

## 1.2 SciPy 优化器

*1.2.1 SciPy 中的优化器*

*1.2.2 SciPy 中的优化器*

*1.2.3 方程的根*

*1.2.4 函数最小化*

寻找最小值

## 1.3 SciPy 稀疏数据

*1.3.1 什么是稀疏数据？*

*1.3.2 处理稀疏数据*

*1.3.3 创建 CSR 矩阵*

*1.3.4 稀疏矩阵方法*

### 1.4 SciPy 图论

*1.4.1 处理图*

*1.4.2 邻接矩阵*

连通分量

Dijkstra 算法

深度优先顺序

广度优先顺序

## 1.5 SciPy 空间数据

*1.5.1 处理空间数据*

*1.5.2 三角剖分*

*1.5.3 凸包*

*1.5.4 距离矩阵*

### 1.6 SciPy MATLAB 数组

*1.6.1 处理 MATLAB 数组*

*1.6.2 以 MATLAB 格式导出数据*




### 1.6.3 从 Matlab 格式导入数据

### 1.7 SCIPY 插值

### 1.7.1 什么是插值？

#### 1.7.2 如何在 SciPy 中实现插值？

#### 1.7.2.1 一维插值

#### 1.7.2.2 样条插值

#### 1.7.2.3 使用径向基函数进行插值

### 1.7.3 SciPy 统计显著性检验

# MATPLOTLIB

### 2.1 MATPLOTLIB 的安装

### 2.2 导入 MATPLOTLIB

## 2.3 绘制图形

### 2.3.1 Pyplot

### 2.3.2 绘图

##### 2.3.2.1 带线的绘图

##### 2.3.2.2 不带线的绘图

#### 2.3.2.3 多个点

### 2.3.3 标记

##### 2.3.3.1 线型参考

#### 2.3.3.2 颜色参考

#### 2.3.3.3 标记大小

#### 2.3.3.4 标记颜色

### 2.3.4 线条

##### 2.3.4.1 简写语法

##### 2.3.4.1 线型

### 2.3.5 添加网格线

##### 2.3.5.2 设置网格的线条属性

### 2.3.6 散点图

##### 2.3.6.2 比较图形

#### 2.3.6.3 颜色映射

#### 2.3.6.4 如何使用颜色映射

#### 2.3.6.5 大小

### 2.3.7 条形图

#### 2.3.7.2 水平条形图

#### 2.3.7.3 更改颜色

### 2.3.8 直方图

#### 2.3.8.1 创建直方图

### 2.3.9 饼图

#### 2.3.9.2 标签

#### 2.3.9.3 分离





# SCIKIT LEARN

## 3.1 数据集加载

## 3.2 数据集划分

## 3.3 训练模型

## 3.4 模型持久化

## 3.5 数据预处理

### 3.5.1 二值化

### 3.5.2 去均值

### 3.5.3 缩放

### 3.6.1 L1 归一化

### 3.6.2 L2 归一化

## 3.7 数据表示

### 3.7.1 数据作为表格

## 3.8 SCIKIT-LEARN 中的监督算法

## 3.9 SCIKIT-LEARN 中的无监督算法

# SCRAPY

## 4.1 SCRAPY 的特性

## 4.2 SCRAPY 爬虫

### 4.3.1 构造选择器

### 4.3.2 使用选择器

### 4.3.3 嵌套选择器

### 4.3.4 使用正则表达式的选择器

## 4.4 SCRAPY 选择器

### 4.4.1 内置链接提取器参考

## 4.5 SCRAPY 请求与响应

向回调函数传递附加数据

# BEAUTIFUL SOUP

## 5.1 什么是网络爬虫？

## 5.2 为什么需要网络爬虫？

## 5.3 网络爬虫的挑战

## 5.4 使用 BEAUTIFULSOUP 进行爬虫

### 5.4.1 通过 ID 查找元素

### 5.4.2 通过 HTML 类名查找元素

### 5.4.3 从 HTML 元素中提取文本

### 5.4.4 通过类名和文本内容查找元素

### 5.4.5 将函数传递给 Beautiful Soup 方法

### 5.4.6 访问父元素

### 5.4.7 从 HTML 元素中提取属性

# PYTEST

## 6.1 安装 PYTEST

## 6.2 PYTEST 的特性

### 6.2.1 更少的样板代码





### 6.2.2 更优美的输出
### 6.2.3 更少的学习内容
## 6.3 测试分类
## 6.4 参数化：组合测试
## 6.5 耗时报告：对抗缓慢的测试
## 6.6 实用的 pytest 插件
### 6.6.1 `pytest-randomly`
### 6.6.2 `pytest-cov`
### 6.6.3 `pytest-django`
### 6.6.4 `pytest-bdd`
# REQUESTS
## 7.1 安装 REQUESTS
## 7.2 GET 请求
## 7.3 响应
### 7.3.1 状态码
### 7.3.2 内容
### 7.3.3 头部信息
## 7.4 查询字符串参数
## 7.5 请求头
## 7.6 其他 HTTP 方法
## 7.7 消息体
## 7.8 检查你的请求
## 7.9 认证
## 7.10 SSL 证书验证
## 7.11 性能
- 超时
- Session 对象
- 最大重试次数
# SEABORN
## 8.1 SEABORN 的特性
## 8.2 安装 SEABORN
## 8.3 导入库
## 8.4 导入数据集
### 8.4.1 将数据集导入为 Pandas DataFrame
## 8.5 图形美学
### 8.5.1 Seaborn 图形样式
### 8.5.2 移除坐标轴边框
### 8.5.3 覆盖元素
## 8.6 直方图
### 8.7.2 拟合参数分布
### 8.7.4 六边形分箱图
### 8.8 六边形分箱图





## 8.9.1 `stripplot()`
## 8.9.2 `swarmplot()`
### 8.10 统计估计
#### 8.10.1 条形图
### 8.10 点图
# 结论

# 前言

Python 是数据科学家最常用的高级编程语言之一，既用于开发概念验证，也用于部署生产系统。Python 正日益普及，并被越来越多的数据科学家所采用。

这是一本关于 Python 的两卷本著作，重点面向数据科学家，讲解数据分析与建模。第一卷最初以 *Python for Aspiring Data Scientists: A Hands-on Approach* 的系列名发布，后更名为 *Python for Data Science: A Hands-on Approach*。本书是 *Python for Data Science: A Hands-on Approach* 系列的 *第二卷*。与第一卷一样，我以易于所有读者理解的方式撰写了本书。在第二卷中，我涵盖了更多我认为重要的模块，这些也是我每天用于数据分析和机器学习建模的模块。每一章都围绕一个模块展开，并提供了大量示例或实践代码。

各章节相互独立，读者可以灵活选择任何章节进行学习和实践。书中还为每个示例提供了丰富的可视化图表。

如果您需要任何帮助，请随时与我联系。

祝好运！！

Venkatesh Pappakrishnan

请联系作者：`pappakrishnan.venkatesh@gmail.com` https://medium.com/@venkatesh.pappakrishnan

https://www.linkedin.com/in/venkateshpappakrishnan/ https://twitter.com/VPappakrishnan

# 致谢

我要感谢那些撰写了书籍、发布了网站，或在公开可用的 Python 数据科学领域做出贡献的专家们。

# 作者简介

Venkatesh Pappakrishnan 拥有物理学博士学位、应用物理学硕士学位和电气工程硕士学位。他在分析建模和数值算法方面拥有超过 14 年的经验，其中包括 8 年领导多个关键项目（涉及或节省数百万美元）的专业经验。

Venkatesh 热衷于写作和教学，尤其是面向年轻的数据科学家，他撰写了多篇高影响力的文章和书籍，包括 *Data Science Using Python: A Hands-On Approach*（原名 *Python for Aspiring Data Scientists*）、*Essential SQL Skills for Data Scientists and Data Engineers: Hands-on Approach* 和 *Crack the Interview: For Data Scientists and Machine Learning Engineers-Questions and Answers*。他的专业领域包括物理学、算法、计算机编程、电气工程、物联网和云计算安全。在算法方面，他的专长包括机器学习、数值算法、时间序列分析、异常检测和推荐系统。Venkatesh 还是数据科学和物理学同行评审期刊的活跃审稿人，并曾在会议上担任分会场主席。他多次受邀就数据科学和物理学发表演讲，并收到众多邀请，撰写数据科学和计算机编程方面的书籍及教授相关课程。

# 引言

在本系列的第一卷 *Python for Data Science: A Hands-on Approach* 中，我们详细介绍了 Python 的基础知识，包括数据结构以及用于数据科学的重要模块，如 `NumPy` 和 `Pandas`，并提供了大量示例和可视化图表。

在本系列的第二部分，即第二卷中，我们将涵盖数据科学其余的重要模块。这些是数据科学家日常工作中常用的模块。

在本书结束时，您应该能够：

1.  熟悉 `SciPy` 模块，以便为您的项目应用合适的数学函数
2.  能够轻松使用 `Matplotlib` 和 `Seaborn` 创建可视化图表
3.  理解 `Scikit-learn` 模块的范围及其如何用于构建机器学习模型
4.  熟练使用 `Scrapy` 和 `BeautifulSoup` 进行高级网络爬虫和数据抓取
5.  能够通过 `Requests` 模块发起不同类型的 API 请求。

# SCIPY

`SciPy` 代表科学 Python。它是一系列数学算法和便捷函数的集合，底层使用 `NumPy`。它通过为用户提供高级命令和类来操作和可视化数据，极大地增强了交互式 Python 会话的功能。`SciPy` 有助于开发复杂的程序和专门的应用程序。科学应用程序可以从全球开发者在软件领域的众多细分市场中开发的额外模块中受益。从并行编程到 Web 和数据库子程序和类，所有这些都已提供给程序员。所有这些功能都可在 `SciPy` 的数学库之外使用。

`NumPy` 模块提供的多维数组是 `SciPy` 使用的基本数据结构。`NumPy` 提供了一些用于线性代数、傅里叶变换和随机数生成的函数，但其通用性不如 `SciPy` 中的等效函数。

`SciPy` 被组织成覆盖不同科学计算领域的子包。我将其分为 7 个不同的子模块。

1.  `SciPy` 常量
2.  `SciPy` 优化器
3.  `SciPy` 稀疏数据
4.  `SciPy` 图
5.  `SciPy` 空间数据
6.  `SciPy` Matlab 数组
7.  `SciPy` 插值

## SciPy 组织结构

`SciPy` 被组织成覆盖不同科学计算领域的子包。总结如下：

`cluster` - 聚类算法
`constants` - 物理和数学常量
`fftpack` - 快速傅里叶变换例程
`integrate` - 积分和常微分方程求解器
`interpolate` - 插值和平滑样条
`io` - 输入和输出
`linalg` - 线性代数
`ndimage` - N 维图像处理
`odr` - 正交距离回归
`optimize` - 优化和求根例程
`signal` - 信号处理
`sparse` - 稀疏矩阵及相关例程
`spatial` - 空间数据结构和算法
`special` - 特殊函数
`stats` - 统计分布和函数

## 1.1 SciPy 常量

### 1.1.1 SciPy 中的常量

`SciPy` 常量包提供了各种常量，这些常量用于各种数学和科学函数中。在处理数据科学项目时，这些常量非常有用。在使用常量之前，我们需要导入所需的常量并根据需要使用它们。让我们看看这些常量变量是如何导入和使用的。

```python
from scipy import constants
print(constants.pi)
```

```
3.141592653589793
```

可以使用 `dir()` 函数查看常量模块下的所有单位列表。

```python
from scipy import constants
print(dir(constants))
```

```
['Avogadro', 'Boltzmann', 'Btu', 'Btu_IT',........]
```

以下是 `SciPy` 中可用的常量列表：

**数学常量：**

`pi` - 圆周率
`golden` - 黄金比例

**物理常量：**

`c` - 真空中的光速




# SciPy 常量与优化器

## 1.1 SciPy 常量

### 1.1.1 基本物理常量

`speed_of_light` - 真空中的光速
`h` - 普朗克常数
`G` - 牛顿引力常数
`e` - 基本电荷
`R` - 摩尔气体常数
`Avogadro` - 阿伏伽德罗常数
`k` - 玻尔兹曼常数
`electron_mass` 或 `m_e` - 电子质量
`proton_mass` 或 `m_p` - 质子质量
`neutron_mass` 或 `m_n` - 中子质量

### 1.1.2 常量单位

单位被分为以下几类：
公制、二进制、质量、角度、时间、长度、压力、体积、速度、温度、能量、功率和力。

以下是 SciPy 中的一些单位：

```python
from scipy import constants

constants.giga  # 1000000000.0
constants.mega  # 1000000.0
constants.kilo  # 1000.0
constants.hecto # 100.0
constants.deci  # 0.1
constants.centi # 0.01
constants.milli # 0.001
constants.micro # 1e-06
```

### 1.1.3 其他重要常量

`gram` - 0.001 kg
`atomic_mass` - 原子质量常数
`degree` - 弧度制的度
`minute` - 一分钟（秒）
`day` - 一天（秒）
`inch` - 一英寸（米）
`micron` - 一微米（米）
`light_year` - 一光年（米）
`atm` - 标准大气压（帕斯卡）
`acre` - 一英亩（平方米）
`liter` - 一升（立方米）
`gallon` - 一加仑（立方米）
`kmh` - 千米每小时（米每秒）
`degree_Fahrenheit` - 一华氏度（开尔文）

SciPy 有数十个其他常量，很难全部记住。要获取特定物理量的键，我们可以使用 `scipy.constants.find()` 方法。

示例：

```python
from scipy import constants

res = scipy.constants.physical_constants["alpha particle mass"]
print(res)
```

上述程序将生成以下输出，这是一个关键词列表：

```
[
    'alpha particle mass',
    'alpha particle mass energy equivalent',
    'alpha particle mass energy equivalent in MeV',
    'alpha particle mass in u',
    'electron to alpha particle mass ratio'
]
```

## 1.2 SciPy 优化器

### 1.2.1 SciPy 中的优化器

在 SciPy 中，优化器是一组用于寻找函数最小值或方程根的程序。`scipy.optimize` 包提供了许多常用的优化算法，例如：

- 多变量标量函数的无约束和约束最小化。
- 全局优化例程。
- 最小二乘最小化和曲线拟合算法。
- 单变量函数的最小化器和求根器。
- 使用多种算法的多变量方程组求解器。

### 1.2.2 优化器的本质

本质上，所有机器学习算法都不过是一些需要借助给定数据进行最小化的复杂方程。

### 1.2.3 方程的根

NumPy 有几个用于求根的函数，例如求多项式和线性方程的根。但它不能求非线性方程的根。让我们学习如何使用 SciPy 求根。

我们可以使用 SciPy 的 `scipy.optimize.root` 函数来求根。

示例：

```python
from scipy.optimize import root
from math import cos

def eqn(x):
    return x + cos(x)

myroot = root(eqn, 0)
print(myroot.x)
```

输出：

```
[-0.73908513]
```

### 1.2.4 最小化函数

在此上下文中，函数代表一条曲线。曲线有两个点：高点和低点。高点称为 *极大值*，低点称为 *极小值*。

整个曲线的最高点称为 *全局极大值*，而曲线的其余部分称为 *局部极大值*。

同样，整个曲线的最低点称为 *全局极小值*，曲线的其余部分称为 *局部极小值*。

**寻找极小值**

```python
from scipy.optimize import minimize

def eqn(x):
    return x**2 + x + 2

mymin = minimize(eqn, 0, method='BFGS')
print(mymin)
```

输出：

```
fun: 1.75
hess_inv: array([[ 0.50000001]])
jac: array([ 0.])
message: 'Optimization terminated successfully.'
nfev: 12
nit: 2
njev: 4
status: 0
success: True
x: array([-0.50000001])
```

## 1.3 SciPy 稀疏数据

### 1.3.1 什么是稀疏数据？

稀疏数据是指变量中相对较高比例的单元格不包含实际数据的变量。这些“空”或 NA 值会占用文件中的存储空间。简单来说，稀疏数据是指大部分元素未使用（不携带任何信息）的数据。

示例：

```
[1, 0, 2, 0, 0, 3, 0, 0, 0, 0, 0, 0]
```

上面的列表是一个数据集，其中大多数项的值为零。因此，它被称为稀疏数据。

### 1.3.2 处理稀疏数据

SciPy 提供了使用多种数据结构创建稀疏矩阵的工具，以及将稠密矩阵转换为稀疏矩阵的工具。它有一个模块 `scipy.sparse`，提供了处理稀疏数据的函数。

主要使用的稀疏矩阵类型有：

- `CSC` - 压缩稀疏列。用于高效的算术运算和快速的列切片。
- `CSR` - 压缩稀疏行。用于快速的行切片和更快的矩阵向量乘积。

### 1.3.3 创建 CSR 矩阵

我们可以通过将数组传递给函数 `scipy.sparse.csr_matrix()` 来创建压缩稀疏行矩阵，如下所示。

```python
import numpy as np
from scipy.sparse import csr_matrix

arr = np.array([0, 0, 0, 0, 0, 1, 1, 0, 2])
print(csr_matrix(arr))
```

输出：

```
  (0, 5)	1
  (0, 6)	1
  (0, 8)	2
```

### 1.3.4 稀疏矩阵方法

SciPy 中有几种处理稀疏数据的方法。这里提到一些：

- 使用 `data` 属性查看存储的数据（非零项）：

```python
import numpy as np
from scipy.sparse import csr_matrix

arr = np.array([[0, 0, 0], [0, 0, 1], [1, 0, 2]])
print(csr_matrix(arr))
```

输出：

```
[1 1 2]
```

- 使用 `count_nonzero()` 方法计算非零元素数量：

```python
print(csr_matrix(arr).count_nonzero())
```

输出：

```
3
```

- 使用 `eliminate_zeros()` 方法从矩阵中移除零元素：

```python
mat = csr_matrix(arr)
mat.eliminate_zeros()
print(mat)
```

输出：

```
  (1, 2)	1
  (2, 0)	1
  (2, 2)	2
```

- 使用 `sum_duplicates()` 方法消除重复条目：

```python
mat = csr_matrix(arr)
mat.sum_duplicates()
print(mat)
```

输出：

```
  (1, 2)	1
  (2, 0)	1
  (2, 2)	2
```

- 使用 `tocsc()` 方法从 CSR 转换为 CSC：

```python
newarr = csr_matrix(arr).tocsc()
print(newarr)
```

输出：

```
  (2, 0)	1
  (1, 2)	1
  (2, 2)	2
```

## 1.4 SciPy 图

### 1.4.1 处理图

图是一种由节点和边组成的非线性数据结构。节点有时也称为顶点，边是连接节点的线。图是一种基本的数据结构。SciPy 提供了一个模块 `scipy.sparse.csgraph` 用于处理图数据结构。

### 1.4.2 邻接矩阵

邻接矩阵是一个方阵，用于表示有限图。矩阵的元素表示图中顶点对是否相邻。邻接矩阵是一个 n×n 矩阵，其中 n 是图中元素的数量。值表示元素之间的连接关系。

![图 1.1 邻接矩阵](img/image00096.gif)

对于一个包含元素 A、B 和 C 的图，连接关系如下：
- *A & B* 通过权重 1 连接。
- *A & C* 通过权重 2 连接。
- *C & B* 未连接。

邻接矩阵如下所示：

```
    A   B   C
A [ 0   1   2 ]
B [ 1   0   0 ]
C [ 2   0   0 ]
```

以下是一些最常用的处理邻接矩阵的方法。首先，让我们导入一些常用模块。

```python
import numpy as np
from scipy.sparse import csr_matrix

arr = np.array([
    [0, 1, 2],
    [1, 0, 0],
    [2, 0, 0]
])
newarr = csr_matrix(arr)
```

**连通分量**

使用 `connected_components()` 方法查找所有连通分量。

```python
from scipy.sparse.csgraph import connected_components
print(connected_components(newarr))
```

输出：

```
(1, array([0, 0, 0], dtype=int32))
```

**Dijkstra 算法**

使用 `dijkstra` 方法查找图中从一个元素到另一个元素的最短路径。

```python
from scipy.sparse.csgraph import dijkstra
print(dijkstra(newarr, return_predecessors=True, indices=0))
```




输出 [353]: (array([ 0., 1., 2.]), array([-9999, 0, 0], dtype=int32))

## 深度优先遍历

`depth_first_order()` 方法从一个节点开始，返回深度优先遍历的结果。此函数接受以下参数：

● 图。

● 遍历图的起始元素。

输入 [354]: from scipy.sparse.csgraph import depth_first_order

arr = np.array([ [0, 1, 0, 1], [1, 1, 1, 1], [2, 1, 1, 0], [0, 1, 0, 1] ])

newarr = csr_matrix(arr)

print(depth_first_order(newarr, 1))

输出 [354]: (array([1, 0, 3, 2], dtype=int32), array([1, -9999, 1, 0], dtype=int32))

## 广度优先遍历

`breadth_first_order()` 方法从一个节点开始，返回广度优先遍历的结果。

此函数接受以下参数：

• 图。

• 遍历图的起始元素。

输入 [355]: from scipy.sparse.csgraph import breadth_first_order arr = np.array([

[0, 1, 0, 1],

[1, 1, 1, 1],

[2, 1, 1, 0],

[0, 1, 0, 1]

])

newarr = csr_matrix(arr)

print(breadth_first_order(newarr, 1))

输出 [355]: (array([1, 0, 2, 3], dtype=int32), array([1, -9999, 1, 1], dtype=int32))

## 1.5 SciPy 空间数据

### 1.5.1 处理空间数据

空间数据与表格数据不同，其所有观测值在空间上相互关联。它指的是在几何空间中表示的数据。例如，坐标系上的点。我们在多项任务中处理空间数据问题，例如判断一个点是否在边界内。SciPy 提供了一个模块 `scipy.spatial`，其中包含用于处理空间数据的函数。

### 1.5.2 三角剖分

多边形的三角剖分是将多边形划分为多个三角形，通过这些三角形我们可以计算多边形的面积。点的三角剖分意味着创建一个由三角形组成的曲面，使得所有给定的点都位于该曲面上至少一个三角形的顶点上。一种通过点生成这些三角剖分的方法是 `Delaunay()` 三角剖分。

根据以下点创建三角剖分：

输入 [356]: import numpy as np

from scipy.spatial import Delaunay import matplotlib.pyplot as plt

points = np.array([

[2, 4],[3, 4],[3, 0],[2, 2],[4, 1] ])

simplices = Delaunay(points).simplices

plt.triplot(points[:, 0], points[:, 1], simplices) plt.scatter(points[:, 0], points[:, 1], color='r')

plt.show()

输出 [356]:

![](img/image00097.jpeg)*图 1.2 三角剖分*

### 1.5.3 凸包

简单多边形的凸包包围了给定的多边形，并将其划分为多个区域，其中一个区域是多边形本身。其他区域由多边形的多边形链和单个凸包边围成，称为“口袋”。我们可以使用 `ConvexHull()` 方法来创建凸包。

输入 [357]: import numpy as np

from scipy.spatial import ConvexHull import matplotlib.pyplot as plt

points = np.array([ [2, 4],

[3, 4],

[3, 0],

[2, 2],

[4, 1],

[1, 2],

[5, 0],

[3, 1],

[1, 2],

[0, 2]

])

hull = ConvexHull(points) hull_points = hull.simplices

plt.scatter(points[:,0], points[:,1])

for simplex in hull_points:

plt.plot(points[simplex,0], points[simplex,1], 'k')

plt.show()

输出 [357]: ![](img/image00098.gif)*图 1.3 凸包*

### 1.5.4 距离矩阵

距离矩阵是一个方阵（二维数组），包含集合中元素两两之间的距离。在数据科学中，有许多距离度量用于计算两点之间的各种距离，例如欧几里得距离、余弦距离等。两个向量之间的距离可能不仅仅是它们之间的直线长度，也可以是它们与原点之间的角度，或者所需的单位步数等。许多机器学习算法的性能在很大程度上取决于距离度量。例如，“K 近邻”或“K 均值”等。

一些距离度量包括：

• 欧几里得距离

• 曼哈顿距离（城市街区距离）

• 余弦距离

• 汉明距离

## 1.6 SciPy Matlab 数组

### 1.6.1 处理 Matlab 数组

正如我们之前所学，NumPy 为我们提供了以 Python 可读格式持久化数据的方法。但 SciPy 还为我们提供了与 Matlab 的互操作性。它有一个模块 `scipy.io`，其中包含用于处理 Matlab 数组的函数。

### 1.6.2 以 Matlab 格式导出数据

`savemat()` 函数允许我们以 Matlab 格式导出数据。

该方法接受以下参数：

`filename` - 保存数据的文件名。

`mdict` - 包含数据的字典。

`do_compression` - 一个布尔值，指定是否压缩结果。默认值设置为 False。

输入 [358]: from scipy import io

import numpy as np

arr = np.arange(10)

io.savemat('arr.mat', {"vec": arr})

上面的示例在你的计算机上保存了一个名为 `"arr.mat"` 的文件。

### 1.6.3 从 Matlab 格式导入数据

`loadmat()` 函数允许我们从 Matlab 文件导入数据。

该函数接受一个必需参数：

`filename` - 已保存数据的文件名。

它将返回一个结构化数组，其键是变量名，对应的值是变量值。

输入 [359]: from scipy import io import numpy as np

arr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9,])

# 导出：

io.savemat('arr.mat', {"vec": arr})

# 导入：

mydata = io.loadmat('arr.mat')

print(mydata)

输出 [359]: {

'__header__': b'MATLAB 5.0 MAT-file

Platform: nt, Created on: Tue Sep 22 13:12:32 2020', '__version__': '1.0',

'__globals__': [],

'vec': array([[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]])

}

我们可以使用变量名 `"vec"` 来仅显示 matlab 数据中的数组。

输入 [360]: ...

print(mydata['vec']) 输出 [360]: [[0 1 2 3 4 5 6 7 8 9]]

## 1.7 SciPy 插值

### 1.7.1 什么是插值？

插值是一种在给定点之间生成点的方法。例如：对于点 1 和 2，我们可以通过插值找到点 1.33 和 1.66。插值有许多用途，在机器学习中，我们经常处理数据集中的缺失数据，插值常用于替代这些值。

这种填充值的方法称为插补。除了插补，插值还常用于需要平滑数据集中离散点的场景。

### 1.7.2 如何在 SciPy 中实现？

SciPy 为我们提供了一个名为 `scipy.interpolate` 的模块，其中包含许多处理插值的函数：

#### 1.7.2.1 一维插值

函数 `interp1d()` 用于对具有 1 个变量的分布进行插值。

它接受 x 和 y 点，并返回一个可调用函数，该函数可以用新的 x 调用并返回相应的 y。

对于给定的 xs 和 ys，从 2.1, 2.2... 到 2.9 进行插值：
输入 [361]: from scipy.interpolate import interp1d import numpy as np

xs = np.arange(10) ys = 2*xs + 1

interp_func = interp1d(xs, ys)

newarr = interp_func(np.arange(2.1, 3, 0.1)) print(newarr)

输出 [361]: [5.2 5.4 5.6 5.8 6\. 6.2 6.4 6.6 6.8]

#### 1.7.2.2 样条插值

在一维插值中，点被拟合到一条曲线上，而在样条插值中，点被拟合到一个由称为样条的多项式定义的分段函数上。`UnivariateSpline()` 函数接受 xs 和 ys，并生成一个可调用函数，该函数可以用新的 xs 调用。

**分段函数**：在不同范围内有不同定义的函数。为以下非线性点找到 2.1, 2.2... 2.9 的一元样条插值：

输入 [362]: from scipy.interpolate import UnivariateSpline import numpy as np

xs = np.arange(10)

ys = xs**2 + np.sin(xs) + 1

interp_func = UnivariateSpline(xs, ys) newarr = interp_func(np.arange(2.1, 3, 0.1))

print(newarr)

输出 [362]: [5.62826474 6.03987348 6.47131994 6.92265019

7.3939103 7.88514634 8.39640439 8.92773053

9.47917082]

#### 1.7.2.3 使用径向基函数进行插值




径向基函数是一种相对于固定参考点定义的函数。`Rbf()` 函数同样接受 `xs` 和 `ys` 作为参数，并生成一个可调用的函数，该函数可以使用新的 `xs` 进行调用。

使用 `rbf` 对以下 `xs` 和 `ys` 进行插值，并求出 2.1, 2.2 ... 2.9 的值：

```python
from scipy.interpolate import Rbf
import numpy as np

xs = np.arange(10)
ys = xs**2 + np.sin(xs) + 1

interp_func = Rbf(xs, ys)
newarr = interp_func(np.arange(2.1, 3, 0.1))
print(newarr)
```

```
[6.25748981 6.62190817 7.00310702 7.40121814 7.8161443 8.24773402
 8.69590519 9.16070828 9.64233874]
```

### 1.7.3 SciPy 统计显著性检验

统计显著性是指，来自测试或实验生成的数据的结果，很可能归因于某个特定原因。高度的统计显著性表明，观察到的关系不太可能是偶然的。这意味着产生的结果背后有其原因，它不是随机或偶然产生的。

SciPy 为我们提供了一个名为 `scipy.stats` 的模块，其中包含用于执行统计显著性检验的函数。

# MATPLOTLIB

Matplotlib 是一个用于在 Python 中创建静态、动画和交互式可视化的综合库。Matplotlib 是 Python 中的一个底层绘图库，用作可视化工具。

Matplotlib 是开源的，我们可以自由使用它。Matplotlib 主要用 Python 编写，少数部分用 C、Objective-C 和 JavaScript 编写，以实现平台兼容性。可视化最大的好处之一是，它允许我们以易于理解的视觉形式直观地访问大量数据。Matplotlib 包含多种图表，如折线图、条形图、散点图、直方图等。在本模块中，我们将学习 Matplotlib 的各种用法，并使用便捷的方法来可视化我们的数据。

以下是我们将在本模块中介绍的图表：

- Pyplot
- 绘图
- 标记
- 线条
- 网格
- 散点图
- 条形图
- 直方图
- 饼图

## 2.1 Matplotlib 的安装

您的系统中必须已安装 Python 和 pip 才能使用 Matplotlib。如果这些已经安装，那么安装 Matplotlib 就非常容易了。

使用此命令安装：

```
pip install matplotlib
```

您也可以使用 Anaconda、Spyder 等 Python 发行版来轻松完成工作。

## 2.2 导入 Matplotlib

安装 Matplotlib 后，通过添加导入模块语句将其导入到您的应用程序中：

```python
import matplotlib

#check the version
print(matplotlib.__version__)
```

```
2.0.0
```

## 2.3 绘制图形

现在是时候查看用于绘制图形的实用函数了。Matplotlib 有各种绘图方法。我们可以根据需要使用。它使得只需几行代码就能轻松绘制图形。

有各种各样的图表。我们可以逐一介绍。

### 2.3.1 Pyplot

Matplotlib 的大部分实用程序位于 `pyplot` 子模块下，通常以 `plt` 别名导入：

```python
import matplotlib.pyplot as plt
```

现在 Pyplot 包可以称为 `plt`。

*示例*：在图表中从位置 `(0,0)` 到位置 `(6,250)` 绘制一条线：

```python
import matplotlib.pyplot as plt
import numpy as np

xpoints = np.array([0, 6])
ypoints = np.array([0, 250])

plt.plot(xpoints, ypoints)
plt.show()
```

![](img/image00099.jpeg)
*图 2.1 Pyplot*

### 2.3.2 绘图

要在图表中绘制点或标记，我们可以使用 `plot()` 函数。默认情况下，`plot()` 函数从点到点绘制一条线。它接受用于指定图表中点的参数。

参数 1 是一个包含 x 轴上点的数组。

参数 2 是一个包含 y 轴上点的数组。

例如：如果我们需要从 (1, 3) 到 (8, 10) 绘制一条线，我们必须将两个数组 `[1, 8]` 和 `[3, 10]` 传递给 `plot` 函数。

#### 2.3.2.1 带线条的绘图

```python
import matplotlib.pyplot as plt
import numpy as np

xpoints = np.array([1, 8])
ypoints = np.array([3, 10])

plt.plot(xpoints, ypoints)
plt.show()
```

*图 2.2 带线条的绘图*

#### 2.3.2.2 不带线条的绘图

我们可以只绘制标记，也可以使用快捷字符串参数 `'o'`，它表示“圆圈”。

让我们在图表中绘制两个点，一个在位置 (1, 3)，另一个在位置 (8, 10)：

```python
import matplotlib.pyplot as plt
import numpy as np

xpoints = np.array([1, 8])
ypoints = np.array([3, 10])

plt.plot(xpoints, ypoints, 'o')
plt.show()
```

*图 2.3 不带线条的绘图*

#### 2.3.2.3 多个点

您可以绘制任意数量的点，只需确保两个轴上的点数相同即可。

让我们在图表中绘制一条线，从位置 (1, 3) 到 (2, 8)，然后到 (6, 1)，最后到位置 (8, 10)：

```python
import matplotlib.pyplot as plt
import numpy as np

xpoints = np.array([1, 2, 6, 8])
ypoints = np.array([3, 8, 1, 10])

plt.plot(xpoints, ypoints)
plt.show()
```

*图 2.4 多个点*

### 2.3.3 标记

我们可以使用关键字参数 `marker` 来用指定的标记强调每个点：

```python
import matplotlib.pyplot as plt
import numpy as np

ypoints = np.array([3, 8, 1, 10])

plt.plot(ypoints, marker = 'o')
plt.show()
```

*图 2.5 标记*

#### 2.3.3.1 线条参考

我们可以使用各种字符来改变线条的样式。以下是参考列表。

- `'-'` 实线
- `':'` 点线
- `'--'` 虚线
- `'-.'` 点划线

#### 2.3.3.2 颜色参考

我们可以使用 `marker` 参数来改变线条的颜色。

- `'r'` 红色
- `'g'` 绿色
- `'b'` 蓝色
- `'c'` 青色
- `'m'` 品红色
- `'y'` 黄色
- `'k'` 黑色
- `'w'` 白色

#### 2.3.3.3 标记大小

您可以使用关键字参数 `markersize` 或其简写 `ms` 来设置标记的大小。

#### 2.3.3.4 标记颜色

您可以使用关键字参数 `markeredgecolor` 或其简写 `mec` 来设置标记边缘的颜色。

那么，让我们使用之前学到的属性来绘制一条线。以下代码生成一条带有蓝色圆点标记和红色边框的线。标记大小为 20。

```python
import matplotlib.pyplot as plt
import numpy as np

ypoints = np.array([3, 8, 1, 10])

plt.plot(ypoints, marker = 'o', ms = 20, mec = 'red', mfc = 'blue')
plt.show()
```

![](img/image00100.jpeg)
*图 2.6 标记颜色*

### 2.3.4 线条

我们已经修改了标记的默认样式。现在让我们处理线条。我们可以使用关键字参数 `linestyle`，或简写 `ls`，来改变绘制线条的样式。

```python
import matplotlib.pyplot as plt
import numpy as np

ypoints = np.array([3, 8, 1, 10])

plt.plot(ypoints, linestyle = 'dotted')
plt.show()
```

![](img/image00101.jpeg)
*图 2.7 线条*

#### 2.3.4.1 更简短的语法

线条样式可以用更简短的语法编写：

- `linestyle` 可以写成 `ls`
- `dotted` 可以写成 `:`
- `dashed` 可以写成 `-`

#### 2.3.4.2 线条样式

我们可以选择以下任何样式：

- 实线（默认）
- 点线 `:`
- 虚线 `'--'`
- 点划线 `'-.'`
- 无 `''` 或 `' '`

### 2.3.5 添加网格线

使用 Pyplot，您可以使用 `grid()` 函数向绘图添加网格线。

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([80, 85, 90, 95, 100, 105, 110, 115, 120, 125])
y = np.array([240, 250, 260, 270, 280, 290, 300, 310, 320, 330])

plt.title("Sports Watch Data")
plt.xlabel("Average Pulse")
plt.ylabel("Calorie Burnage")
plt.plot(x, y)
plt.grid()
plt.show()
```

![](img/image00102.jpeg)
*图 2.8 添加网格线*

#### 2.3.5.1 设置网格的线条属性

我们还可以设置网格的线条属性：

```python
grid(color = 'color', linestyle = 'linestyle', linewidth = number)
```




x = np.array([80, 85, 90, 95, 100, 105, 110, 115, 120, 125])
y = np.array([240, 250, 260, 270, 280, 290, 300, 310, 320, 330])

plt.title("运动手表数据")
plt.xlabel("平均心率")
plt.ylabel("卡路里消耗")
plt.plot(x, y)
plt.grid(color='green', linestyle='--', linewidth=0.5)

Out [372]:
plt.show()

![](img/image00103.jpeg)*图 2.9 设置网格线属性*

### 2.3.6 散点图

使用 Pyplot，你可以使用 `scatter()` 函数来绘制散点图。

`scatter()` 函数为每个观测点绘制一个点。它需要两个长度相同的数组，一个用于 x 轴的值，另一个用于 y 轴的值：

In [373]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([5, 7, 8, 7, 2, 17, 2, 9, 4, 11, 12, 9, 6])
y = np.array([99, 86, 87, 88, 111, 86, 103, 87, 94, 78, 77, 85, 86])

plt.scatter(x, y)
```

Out [373]:
plt.show()

![](img/image00104.gif)*图 2.10 散点图*

#### 2.3.6.2 比较图表

在上面的例子中，速度和年龄之间似乎存在某种关系，但如果我们同时绘制另一天的观测数据会怎样呢？散点图会告诉我们其他信息吗？

In [374]:
```python
import matplotlib.pyplot as plt
import numpy as np

# 第一天，13 辆车的年龄和速度：
x = np.array([5, 7, 8, 7, 2, 17, 2, 9, 4, 11, 12, 9, 6])
y = np.array([99, 86, 87, 88, 111, 86, 103, 87, 94, 78, 77, 85, 86])
plt.scatter(x, y)

# 第二天，15 辆车的年龄和速度：
x = np.array([2, 2, 8, 1, 15, 8, 12, 9, 7, 3, 11, 4, 7, 14, 12])
y = np.array([100, 105, 84, 105, 90, 99, 90, 95, 94, 100, 79, 112, 91, 80, 85])
plt.scatter(x, y)
plt.show()
```

Out [374]:
![](img/image00105.gif)*图 2.11 比较图表*

#### 2.3.6.3 颜色映射

Matplotlib 模块有多种可用的颜色映射。

颜色映射就像一个颜色列表，其中每种颜色都有一个从 0 到 100 的值。这是一个颜色映射的示例：

![](img/image00106.jpeg)*图 2.12 颜色映射*

这个颜色映射名为 'viridis'，如你所见，它的范围从 0（一种紫色）到 100（一种黄色）。

#### 2.3.6.4 如何使用颜色映射

我们可以通过关键字参数 `cmap` 指定颜色映射，其值为颜色映射的名称，在本例中是 'viridis'，它是 Matplotlib 内置的颜色映射之一。此外，你还需要创建一个包含值（从 0 到 100）的数组，为散点图中的每个点指定一个值：

In [375]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([5, 7, 8, 7, 2, 17, 2, 9, 4, 11, 12, 9, 6])
y = np.array([99, 86, 87, 88, 111, 86, 103, 87, 94, 78, 77, 85, 86])
colors = np.array([0, 10, 20, 30, 40, 45, 50, 55, 60, 70, 80, 90, 100])

plt.scatter(x, y, c=colors, cmap='viridis')
plt.show()
```

Out [375]:
![](img/image00107.jpeg)*图 4*

你可以通过包含 `plt.colorbar()` 语句将颜色映射包含在绘图中：

![](img/image00108.jpeg)*图 2.12 如何使用颜色映射*

#### 2.3.6.5 大小

我们可以使用 `s` 参数来改变点的大小。

就像颜色一样，请确保大小数组与 x 轴和 y 轴的数组长度相同：

In [376]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([5, 7, 8, 7, 2, 17, 2, 9, 4, 11, 12, 9, 6])
y = np.array([99, 86, 87, 88, 111, 86, 103, 87, 94, 78, 77, 85, 86])
sizes = np.array([20, 50, 100, 200, 500, 1000, 60, 90, 10, 300, 600, 800, 75])

plt.scatter(x, y, s=sizes)
plt.show()
```

Out [376]:
![](img/image00109.jpeg)*图 2.13 点的大小*

### 2.3.7 条形图

使用 Pyplot，你可以使用 `bar()` 函数来绘制条形图：

In [377]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array(["A", "B", "C", "D"])
y = np.array([3, 8, 1, 10])

plt.bar(x, y)
plt.show()
```

Out [377]:
![](img/image00110.gif)*图 2.14 条形图*

`bar()` 函数接受描述条形布局的参数。类别及其值由第一个和第二个参数作为数组表示。

```python
x = ["APPLES", "BANANAS"]
y = [400, 350]
plt.bar(x, y)
```

#### 2.3.7.2 水平条形图

我们也可以水平而不是垂直地显示条形，使用 `barh()` 函数：

In [378]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array(["A", "B", "C", "D"])
y = np.array([3, 8, 1, 10])

plt.barh(x, y)
plt.show()
```

Out [378]:
![](img/image00111.gif)*图 2.15 水平条形图*

#### 2.3.7.3 更改颜色

`bar()` 和 `barh()` 接受关键字参数 `color` 来设置条形的颜色：

In [378]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array(["A", "B", "C", "D"])
y = np.array([3, 8, 1, 10])

plt.bar(x, y, color="red")
plt.show()
```

Out [378]:
![](img/image00112.gif)*图 2.16 更改条形颜色*

### 2.3.8 直方图

直方图是一种显示频率分布和每个给定区间内观测数量的图表。

*示例*：250 个人的身高可以用这样的直方图绘制：

![](img/image00113.gif)*图 2.17 直方图*

我们可以从直方图中读出大约：

- 140 到 145 厘米之间有 2 人
- 145 到 150 厘米之间有 5 人
- 151 到 156 厘米之间有 15 人
- 157 到 162 厘米之间有 31 人
- 163 到 168 厘米之间有 46 人
- 168 到 173 厘米之间有 53 人
- 173 到 178 厘米之间有 45 人
- 179 到 184 厘米之间有 28 人
- 185 到 190 厘米之间有 21 人
- 190 到 195 厘米之间有 4 人

#### 2.3.8.1 创建直方图

在 Matplotlib 中，我们使用 `hist()` 函数来创建直方图。此函数将使用一个数字数组来创建直方图，该数组作为参数传递给函数。

In [379]:
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.random.normal(170, 10, 250)

plt.hist(x)
plt.show()
```

Out [379]:
![](img/image00113.gif)*图 2.18 创建直方图*

### 2.3.9 饼图

使用 Pyplot，你可以使用 `pie()` 函数来绘制饼图：

In [380]:
```python
import matplotlib.pyplot as plt
import numpy as np

y = np.array([35, 25, 25, 15])
plt.pie(y)
plt.show()
```

Out [380]:
![](img/image00114.jpeg)*图 2.19 饼图*

#### 2.3.9.2 标签

我们也可以使用 `label` 参数为饼图添加标签，该参数必须是一个数组，为每个扇区提供一个标签：

In [381]:
```python
# import statements
y = np.array([35, 25, 25, 15])
mylabels = ["Apples", "Bananas", "Cherries", "Dates"]
plt.pie(y, labels=mylabels)
```

Out [381]:
![](img/image00115.jpeg)*图 2.20 标签*

#### 2.3.9.3 分离

如果我们想让其中一个扇区突出显示，可以使用 `explode` 参数来实现。

`explode` 参数（如果指定且不为 None）必须是一个数组，为每个扇区提供一个值。

每个值表示每个扇区距离中心的显示距离：

In [382]:
```python
import matplotlib.pyplot as plt
import numpy as np

y = np.array([35, 25, 25, 15])
mylabels = ["Apples", "Bananas", "Cherries", "Dates"]
myexplode = [0.2, 0, 0, 0]

plt.pie(y, labels=mylabels, explode=myexplode)
plt.show()
```

Out [382]:
![](img/image00116.jpeg)*图 2.21 饼图分离*

---

# SCIKIT LEARN

Scikit-learn (`Sklearn`) 是一个强大的 Python 机器学习库。它提供了一系列高效的机器学习和统计建模工具，包括 Python 中的分类、回归、聚类和降维。这个库主要用 Python 编写，建立在 `NumPy`、`SciPy` 和 `Matplotlib` 之上。

要实现 Scikit learn，我们首先需要导入前面提到的包。我们可以像在前面的模块中一样使用 `pip` 命令进行安装。

```bash
pip install scikit-learn matplotlib scipy
```

现在我们已经安装了所有必需的包，让我们深入了解 Scikit Learn 的实现。

Scikit learn 附带了一些示例数据集，例如鸢尾花分类和数字分类。我们可以导入这些数据集并进行操作。

让我们举一个例子，我们将使用数字数据集，它将为我们对数字进行分类，例如 0 1 2 3 4 5 6 7 8 9。

In [383]:
```python
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn import svm

digits = datasets.load_digits()
print(digits.data)
```




输出 [383]: [[ 0\. 0\. 5\. ..., 0\. 0\. 0.] [ 0\. 0\. 0\. ..., 10\. 0\. 0.] [ 0\. 0\. 0\. ..., 16\. 9\. 0.] ...,

[ 0\. 0\. 1\. ..., 6\. 0\. 0.] [ 0\. 0\. 2\. ..., 12\. 0\. 0.] [ 0\. 0\. 10\. ..., 12\. 1\. 0.]]

这是一个使用 Scikit-learn 处理数据集的基础示例。我们将通过本模块探索几种算法，使用自定义数据集，并理解如何训练和测试数据。

## 3.1 数据集加载

数据的集合称为数据集。它包含两个组成部分：

• **特征：** 数据的变量被称为特征。它们也被称为预测变量、输入或属性。

• **响应：** 这是输出变量，它基本上依赖于特征变量。它们也被称为目标、标签或输出。

让我们加载一些数据集并对其执行一些操作。

示例：这里我们使用一个样本数据集来对鸢尾花的不同物种进行分类。

输入 [384]: `from sklearn.datasets import load_iris` # 加载鸢尾花数据集

`iris = load_iris()`

`X = iris.data` `y = iris.target`

`feature_names = iris.feature_names` `target_names = iris.target_names`

`print ("Feature names:", feature_names)` `print("Target names:", target_names)` `print("\nFirst 10 rows of X:\n", X[:10])`

输出 [384]: 特征名称: ['sepal length (cm)', 'sepal width(cm)', 'petal length (cm)', 'petal width (cm)']

目标名称: ['setosa' 'versicolor' 'virginica']

X 的前 10 行: [

[5.1 3.5 1.4 0.2] [4.9 3\. 1.4 0.2] [4.7 3.2 1.3 0.2] …………………

[4.4 2.9 1.4 0.2] [4.9 3.1 1.5 0.1] ]

## 3.2 划分数据集

为了检查模型的准确性，我们需要将数据集分成两部分：

• 训练集

• 测试集

使用前者来训练模型，后者来测试模型。然后，我们可以评估模型的表现如何。

以下示例将数据按 70:30 的比例划分，即 70% 的数据用作训练数据，30% 用作测试数据。数据集与上例相同，是鸢尾花数据集。

输入 [385]: #导入所需的库 # 如上加载鸢尾花数据集

`from sklearn.model_selection import train_test_split`

`X_train , X_test, y_train, y_test = train_test_split( X, y, test_size = 0.3, random_state = 1)`

`print(X_train.shape)` `print(X_test.shape)`

`print(y_train.shape)` `print(y_test.shape)`

输出 [385]: (105, 4) (45, 4) (105,) (45,)

如上例所示，它使用了 Scikit-learn 的 `train_test_split()` 函数来划分数据集。该函数有以下参数：

**X, y**：这里，`X` 是特征矩阵，`y` 是需要被划分的响应向量。

**test_size**：这表示测试数据占给定总数据的比例。如上例所示，我们为 150 行的 `X` 设置了 `test_data` = 0.3。它将产生 150*0.3 = 45 行的测试数据。

**random_size**：它用于保证划分结果始终相同。这在需要可重现结果的情况下很有用。

## 3.3 训练模型

一旦数据被划分为训练集和测试集，我们就可以使用数据集来训练一些预测模型。如前所述，scikit-learn 拥有广泛的机器学习（ML）算法，这些算法具有一致的接口，用于拟合、预测准确率、召回率等。在下面的示例中，我们将使用 KNN（K 近邻）分类器。

输入 [386]: `from sklearn.datasets import load_iris` `from sklearn.neighbors import KNeighborsClassifier` `from sklearn import metrics`

`iris = load_iris()`

`X = iris.data`

`y = iris.target`

`from sklearn.model_selection import train_test_split` `X_train, X_test, y_train, y_test = train_test_split( X, y, test_size = 0.4, random_state=1)`

`classifier_knn = KNeighborsClassifier(n_neighbors = 3)` `classifier_knn.fit(X_train, y_train)`

`y_pred = classifier_knn.predict(X_test)`

# 通过比较实际响应值(y_test)和预测响应值(y_pred)来查找准确率

`print("Accuracy:", metrics.accuracy_score(y_test, y_pred))`

# 提供样本数据，模型将基于该数据进行预测

`sample = [[5, 5, 3, 2], [2, 4, 3, 5]]`

`preds = classifier_knn.predict(sample)`

`pred_species = [iris.target_names[p] for p in preds]` `print("Predictions:", pred_species)`

输出 [386]: 准确率: 0.983333

预测结果: ['versicolor', 'virginica']

## 3.4 模型持久化

一旦我们训练好模型，最好能让模型持久化以供将来使用，这样我们就不需要重新训练它。这可以通过 `joblib` 包的 `dump` 和 `load` 功能来实现。

考虑下面的例子，我们将保存上面训练好的模型（`classifier_knn`）以供将来使用。

输入 [387]: `from sklearn.externals import joblib` `joblib.dump(classifier_knn, 'iris_classifier_knn.joblib')`

上面的代码会将模型保存到名为 `iris_classifier_knn.joblib` 的文件中。现在，可以使用以下代码从文件中重新加载该对象：

输入 [388]: `joblib.load('iris_classifier_knn.joblib')`

## 3.5 数据预处理

通常，数据集在输入机器学习算法之前是其原始形式，我们需要将其转换为有意义的数据。这个过程称为**数据预处理**。Scikit-learn 为此目的内置了一个名为 `preprocessing` 的模块。

### 3.5.1 二值化

这种预处理技术用于需要将数值转换为布尔值的情况。

输入 [389]: `import numpy as np`

`from sklearn import preprocessing`

`input_data = np.array( [2.1, 1.9, 5.5], [1.5, 2.4, 3.5], [0.5, 7.9, 5.6], [5.9, 2.3, 5.8]] )`

`data_binarized = preprocessing.Binarizer(threshold=0.5).transform(input_data)`

`print("\nBinarized data:\n", data_binarized)`

在上面的例子中，我们使用了阈值 = 0.5，因此所有大于 0.5 的值将被转换为 1，所有小于 0.5 的值将被转换为 0。

输出 [389]: 二值化数据:[

[ 1\. 0\. 1.] [ 0\. 1\. 1.] [ 0\. 0\. 1.] [ 1\. 1\. 0.]]

### 3.5.2 均值移除

此技术用于从特征向量中消除均值，使每个特征以零为中心。

输入 [390]: `import numpy as np`

`from sklearn import preprocessing` `Input_data = np.array( [ 2.1, 1.9, 5.5], [1.5, 2.4, 3.5], [0.5, 7.9, 5.6], [5.9, 2.3, 5.8]] )`

#显示输入数据的均值和标准差

`print("Mean =", input_data.mean(axis=0))`

`print("Stddeviation = ", input_data.std(axis=0))`

#移除输入数据的均值和标准差

`data_scaled = preprocessing.scale(input_data)` `print("Mean_removed =", data_scaled.mean(axis=0))` `print("Stddeviation_removed =", data_scaled.std(axis=0))`

输出 [390]: 均值 = [ 1.75 -1.275 2.2 ]

标准差 = [ 2.71431391 4.20022321 4.69414529] 均值移除后 = [ 1.11022302e-16 0.00000000e+00 0.00000000e+00]

标准差移除后 = [ 1\. 1\. 1.]

### 3.5.3 缩放

这种预处理技术用于缩放特征向量。特征向量的缩放很重要，因为特征不应人为地过大或过小。

输入 [391]: `import numpy as np`

`from sklearn import preprocessing` `Input_data = np.array( [ [2.1, 1.9, 5.5], [1.5, 2.4, 3.5], [0.5, 7.9, 5.6], [5.9, 2.3, 5.8] ] )`

`data_scaler_minmax = preprocessing.MinMaxScaler(feature_range=(0,1))` `data_scaled_minmax = data_scaler_minmax.fit_transform(input_data)` `print ("\nMin max scaled data:\n", data_scaled_minmax)`

输出 [391]: 最小最大缩放数据:

[[ 0.48648649 0.58252427 0.99122807] [ 0\. 1\. 0.81578947]

[ 0.27027027 0\. 1.]

[ 1\. 0.99029126 0.]]

## 3.6 归一化

归一化用于修改特征向量。特征向量的归一化是必要的，以便特征向量可以在一个共同的尺度上进行度量。归一化有两种类型，如下所示：

### 3.6.1 L1 归一化



它也被称为`最小绝对偏差`。它通过修改数值，使得每行绝对值的总和始终不超过 1。以下示例展示了在输入数据上实现 L1 归一化。

```python
import numpy as np
from sklearn import preprocessing

input_data = np.array([
    [2.1, 1.9, 5.5],
    [1.5, 2.4, 3.5],
    [0.5, 7.9, 5.6],
    [5.9, 2.3, 5.8]
])

data_normalized_l1 = preprocessing.normalize(input_data, norm='l1')
print("\nL1 normalized data:\n", data_normalized_l1)
```

```
L1 normalized data:
[[ 0.22105263 -0.2        0.57894737]
 [-0.2027027   0.32432432  0.47297297]
 [ 0.03571429 -0.56428571  0.4       ]
 [ 0.42142857  0.16428571 -0.41428571]]
```

### 3.6.2 L2 归一化

它也被称为`最小二乘法`。它通过修改数值，使得每行平方和的总和始终不超过 1。以下示例展示了在输入数据上实现 L2 归一化：

```python
import numpy as np
from sklearn import preprocessing

input_data = np.array([
    [2.1, 1.9, 5.5],
    [1.5, 2.4, 3.5],
    [0.5, 7.9, 5.6],
    [5.9, 2.3, 5.8]
])

data_normalized_l2 = preprocessing.normalize(input_data, norm='l2')
print("\nL2 normalized data:\n", data_normalized_l2)
```

```
L2 normalized data:
[[ 0.33946114 -0.30713151  0.88906489]
 [-0.33325106  0.53320169  0.7775858 ]
 [ 0.05156558 -0.81473612  0.57753446]
 [ 0.68706914  0.26784051 -0.6754239 ]]
```

## 3.7 数据表示

正如我们所学，机器学习是关于从数据中创建模型并预测新值。为此，计算机必须首先理解数据。接下来，我们将讨论表示数据的各种方式。

### 3.7.1 数据作为表格

在 Scikit-learn 中，表示数据的最佳方式是`表格`形式。表格表示一个二维数据网格，其中行代表数据集的单个元素，列代表与这些单个元素相关的量。

例如：通过下面的例子，我们可以借助 python seaborn 库以 Pandas DataFrame 的形式下载鸢尾花数据集。

```python
import seaborn as sns

iris = sns.load_dataset('iris')
iris.head()
```

```
   sepal_length  sepal_width  petal_length  petal_width    species
0           5.1          3.5           1.4          0.2     setosa
1           4.9          3.0           1.4          0.2     setosa
2           4.7          3.2           1.3          0.2     setosa
3           4.6          3.1           1.5          0.2     setosa
4           5.0          3.6           1.4          0.2     setosa
```

查看上述输出，我们可以看到数据的每一行代表一个观察到的花朵，行数代表数据集中花朵的总数。通常，我们将矩阵的行称为样本。另一方面，数据的每一列代表描述每个样本的定量信息。通常，我们将矩阵的列称为特征。

### 3.7.2 数据作为特征矩阵

特征矩阵是一个形状为`[n_samples, n_features]`的矩阵`X`。它存储在名为`X`的变量中，并假定为二维。大多数情况下，它包含在 NumPy 数组或 Pandas DataFrame 中。如前所述，样本始终代表数据集描述的单个对象，而特征代表以定量方式描述每个样本的不同观测值。

### 3.7.3 数据作为目标数组

除了由`X`表示的特征矩阵外，我们还有一个目标数组。它也被称为标签。它由`y`表示。标签或目标数组通常是一维的，长度为`n_samples`。它通常包含在 NumPy `array`或 Pandas Series 中。目标数组可以同时包含连续数值和离散值。

我们可以通过一点来区分两者：目标数组通常是我们想要从数据中预测的量，即在统计术语中，它是因变量。

```python
import seaborn as sns

iris = sns.load_dataset('iris')
%matplotlib inline
import seaborn as sns;
sns.set()
sns.pairplot(iris, hue='species', height=3);
```

![图 3.1 Seaborn 数据作为目标数组](img/image00117.jpeg)

```python
X_iris = iris.drop('species', axis=1)
X_iris.shape

y_iris = iris['species']
y_iris.shape
```

## 3.8 Scikit-Learn 中的监督算法

正如我们之前讨论的，机器学习算法分为监督和无监督两类。让我们看看 Scikit learn 库中一些最受欢迎的监督算法：

- 支持向量机
- 最近邻
- 广义线性模型
- 朴素贝叶斯
- 决策树
- 随机梯度下降
- 神经网络模型（监督）
- 多类和多标签算法

## 3.9 Scikit-Learn 中的无监督算法

Scikit-learn 还提供了许多有用的无监督算法。其中一些是：

- 聚类
- 流形学习
- 高斯混合模型
- 新颖性和异常值检测
- 神经网络模型（无监督）。

# SCRAPY

Scrapy 是一个用 Python 编写的免费开源网络爬虫框架。最初是为网络抓取而设计的，它也可以用于通过 API 提取数据或作为通用网络爬虫。它主要用于借助基于 XPath 的选择器从网页中提取数据。

## 4.1 Scrapy 的特性

- Scrapy 是一个开源且免费使用的网络爬虫框架。
- Scrapy 可以生成 JSON、CSV 和 XML 等格式的 feed 导出。
- Scrapy 内置支持通过 XPath 或 CSS 表达式从源中选择和提取数据。
- 基于爬虫的 Scrapy 允许自动从网页中提取数据。

Scrapy 可以通过使用`pip`来安装。要安装，请运行以下命令：

```bash
pip install Scrapy
```

现在我们已经安装了 Scrapy，是时候探索这个神奇库的功能了。

## 4.2 Scrapy Spider

Spider 是一个类，负责定义如何跟踪网站链接并从页面中提取信息。

```python
import scrapy

class FirstSpider(scrapy.Spider):
    name = "first"

    def __init__(self, group = None, *args, **kwargs):
        super(FirstSpider, self).__init__(*args, **kwargs)
        self.start_urls = ["http://www.example.com/group/%s" % group]
```

## 4.3 Scrapy 选择器

当您抓取网页时，您需要使用称为`选择器`的机制来提取 HTML 源代码的特定部分，这可以通过使用 XPath 或 CSS 表达式来实现。选择器建立在`lxml`库之上，该库在 Python 语言中处理 XML 和 HTML。

让我们通过一个简单的例子来学习。使用以下代码片段定义选择器的不同概念：

```html
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <span>Hello world!!!</span>
    <div class = 'links'>
        <a href = 'one.html'>Link 1<img src = 'image1.jpg'/></a>
        <a href = 'two.html'>Link 2<img src = 'image2.jpg'/></a>
        <a href = 'three.html'>Link 3<img src = 'image3.jpg'/></a>
    </div>
</body>
</html>
```

### 4.3.1 构造选择器

我们可以通过传递`text`或`TextResponse`对象来构造选择器类实例。根据提供的输入类型，选择器选择以下规则：

```python
from scrapy.selector import Selector
from scrapy.http import HtmlResponse

Selector(text = body).xpath('//span/text()').extract()
```

```
[u'Hello world!!!']
```

您可以从响应中构造，如下所示：

```python
response = HtmlResponse(url = 'http://mysite.com', body = body)
Selector(response = response).xpath('//span/text()').extract()
```

```
[u'Hello world!!!']
```

### 4.3.2 使用选择器

使用上面的简单代码片段，您可以构造 XPath 来选择在 title 标签中定义的文本，如下所示：

```python
response.selector.xpath('//title/text()')
```

现在，我们可以使用`.extract()`方法提取文本数据，如下所示：

```python
response.xpath('//title/text()').extract()
```

### 4.3.3 嵌套选择器



使用上述代码，你可以通过`.xpath()`方法嵌套选择器来显示页面链接和图片源，如下所示：

```python
In [399]: links = response.xpath('//a[contains(@href, "image")]')

for index, link in enumerate(links):
    args = (index, link.xpath('@href').extract(), link.xpath('img/@src').extract())
    print 'The link %d to url %s and image %s' % args

Out [399]:
Link 1 to url [u'one.html'] and image [u'image1.jpg']
Link 2 to url [u'two.html'] and image [u'image2.jpg']
Link 3 to url [u'three.html'] and image [u'image3.jpg']
```

### 4.3.4 使用正则表达式的选择器

Scrapy 允许使用正则表达式提取数据，这使用`.re()`方法。从上面的 HTML 代码中，我们将提取图片名称，如下所示：

```python
In [400]: response.xpath('//a[contains(@href, "image")]/text()').re(r'Name:\s*(.*)')

Out [400]: [u'Link 1', u'Link 2', u'Link 3']
```

## 4.4 Scrapy 选择器

顾名思义，链接提取器是用于从使用`scrapy.http.Response`对象的网页中提取链接的对象。在 Scrapy 中，有内置的提取器，例如`scrapy.linkextractors import LinkExtractor`。通过实现一个简单的接口，你可以根据需要自定义自己的链接提取器。

每个链接提取器都有一个名为`extract_links`的公共方法，该方法包含一个`Response`对象并返回一个`scrapy.link.Link`对象列表。你可以只实例化链接提取器一次，并多次调用`extract_links`方法来从不同的响应中提取链接。`CrawlSpider`类使用链接提取器和一组规则，其主要目的是提取链接。

### 4.4.1 内置链接提取器参考

通常，链接提取器与 Scrapy 一起分组，并在`scrapy.linkextractors`模块中提供。默认情况下，链接提取器是`LinkExtractor`，其功能与`LxmlLinkExtractor`相同。

```python
In [401]: from scrapy.linkextractors import LinkExtractor

class scrapy.linkextractors.lxmlhtml.LxmlLinkExtractor(
    allow=(),
    deny=(),
    allow_domains=(),
    deny_domains=(),
    deny_extensions=None,
    restrict_xpaths=(),
    restrict_css=(),
    tags=('a', 'area'),
    attrs=('href',),
    canonicalize=True,
    unique=True,
    process_value=None
)
```

以下代码用于提取链接：

```html
<a href="javascript:goToPage('../other/page.html'); return false">Link text</a>
```

以下代码函数可用于`process_value`：

```python
In [402]: def process_value(val):
    m = re.search("javascript:goToPage\('(.*?)'", val)
    if m:
        return m.group(1)
```

## 4.5 Scrapy 请求与响应

Scrapy 可以使用`Request`和`Response`对象来爬取网站。请求对象在系统中传递，使用爬虫执行请求，并在返回响应对象时返回到请求。

请求对象是一个生成响应的`HTTP`请求。它具有以下类：

```python
In [403]: class scrapy.http.Request(
    url[, callback, method='GET', headers, body, cookies, meta,
    encoding='utf-8', priority=0, dont_filter=False, errback]
)
```

### 向回调函数传递额外数据

当响应下载完成时，请求的回调函数将被调用，其第一个参数是响应。

```python
In [404]: def parse_page1(self, response):
    return scrapy.Request("http://www.something.com/some_page.html",
                          callback=self.parse_page2)

def parse_page2(self, response):
    self.logger.info("%s page visited", response.url)
```

# BEAUTIFUL SOUP

互联网上海量的数据是任何研究领域或个人兴趣的丰富资源。要有效地收集这些数据，你需要熟练掌握网络爬虫技术。Python 库`requests`和`Beautiful Soup`是完成这项工作的强大工具。如果你喜欢通过实践示例学习，并且对 Python 和 HTML 有基本了解，那么本教程适合你。

在本教程中，我们将学习如何：

- 使用浏览器的开发者工具检查目标网站的 HTML 结构
- 解码 URL 中编码的数据
- 使用`requests`和`Beautiful Soup`从网络上抓取和解析数据
- 从头到尾完成一个网络爬虫流程
- 构建一个脚本，从网上获取招聘信息并在控制台显示相关信息

通过这个项目，你将获得在万维网上爬取任何静态网站所需的过程和工具知识。你可以通过点击下面的链接下载项目源代码：

## 5.1 什么是网络爬虫？

网络爬虫是从互联网上收集信息的过程。即使是复制和粘贴你最喜欢的歌曲歌词也是一种网络爬虫形式！然而，“网络爬虫”一词通常指涉及自动化的过程。有些网站不喜欢自动爬虫收集它们的数据，而另一些则不介意。

如果你是出于教育目的而尊重地爬取一个页面，那么你不太可能遇到任何问题。不过，在开始大规模项目之前，自己做一些研究并确保你没有违反任何服务条款仍然是个好主意。

## 5.2 为什么需要网络爬虫？

假设你正在找工作。然而，你找的不是任何工作。带着冲浪者的心态，你在等待完美的机会降临！有一个招聘网站恰好提供你想要的那种工作。不幸的是，新职位只是偶尔出现，而且该网站不提供电子邮件通知服务。你考虑每天查看一下，但这听起来并不是度过时间最有趣和最有效的方式。

谢天谢地，世界提供了其他方式来应用这种冲浪者的心态！你可以使用 Python 来帮助自动化求职中重复的部分，而不是每天查看招聘网站。自动化的网络爬虫可以成为加速数据收集过程的解决方案。你只需编写一次代码，它就会多次从多个页面获取你想要的信息。相比之下，当你试图手动获取你想要的信息时，你可能会花费大量时间点击、滚动和搜索，特别是如果你需要从定期更新新内容的网站获取大量数据时。手动网络爬虫可能需要大量的时间和重复操作。

网络上有如此多的信息，而且新的信息不断添加。你可能会对其中至少一些数据感兴趣，而且很多数据就在那里唾手可得。无论你是在实际找工作，还是想下载你最喜欢的艺术家的所有歌词，自动化的网络爬虫都可以帮助你实现目标。

## 5.3 网络爬虫的挑战

网络是有机地从许多来源发展起来的。它结合了许多不同的技术、风格和个性，并且至今仍在不断发展。换句话说，网络是一团糟！因此，在爬取网络时你会遇到一些挑战：

**多样性**：每个网站都是不同的。虽然你会遇到重复出现的通用结构，但每个网站都是独特的，如果你想提取相关信息，就需要单独处理。

**持久性**：网站不断变化。假设你构建了一个全新的网络爬虫，可以自动从你感兴趣的资源中挑选你想要的内容。第一次运行你的脚本时，它运行得完美无缺。但当你在很短的时间后再次运行相同的脚本时，你会遇到一长串令人沮丧的回溯错误！

## 5.4 使用 BeautifulSoup 进行爬虫

`Beautiful Soup`是一个用于解析结构化数据的 Python 库。它允许你以类似于使用开发者工具与网页交互的方式与 HTML 交互。该库提供了一些直观的函数，你可以使用它们来探索你收到的 HTML。要开始使用，请使用终端安装 Beautiful Soup：




Beautiful Soup 可以通过 `pip` 进行安装。要安装，请运行以下命令：
```
pip install beautifulsoup4
```

然后，在你的 Python 脚本中导入该库并创建一个 Beautiful Soup 对象：

```python
import requests
from bs4 import BeautifulSoup

URL = "https://realpython.github.io/fake-jobs/"
page = requests.get(URL)

soup = BeautifulSoup(page.content, "html.parser")
```

当你添加这两行高亮显示的代码时，你创建了一个 Beautiful Soup 对象，它以 `page.content`（即你之前抓取的 HTML 内容）作为输入。

### 5.4.1 通过 ID 查找元素

在 HTML 网页中，每个元素都可以被分配一个 `id` 属性。顾名思义，这个 `id` 属性使得该元素在页面上具有唯一标识。你可以通过选择特定元素的 ID 来开始解析你的页面。

切换回开发者工具，找到包含所有职位列表的 HTML 对象。通过将鼠标悬停在页面各部分并右键单击“检查”来进行探索。

定期切换回浏览器并使用开发者工具交互式地探索页面会很有帮助。这有助于你学习如何找到你正在寻找的精确元素。你要找的是一个带有 `id` 属性且值为 "ResultsContainer" 的 `<div>` 元素。它还有一些其他属性，但以下是你所寻找内容的要点：

```html
<div id="ResultsContainer">
  <!-- 所有职位列表 -->
</div>
```

Beautiful Soup 允许你通过 ID 查找该特定 HTML 元素：

```python
results = soup.find(id="ResultsContainer")
```

为了便于查看，你可以在打印任何 Beautiful Soup 对象时对其进行美化输出。如果你对上面刚赋值的 `results` 变量调用 `prettify()`，那么你将看到 `<div>` 中包含的所有 HTML：

当你使用元素的 ID 时，你可以从其余 HTML 中挑选出一个元素。现在你可以只处理页面 HTML 的这个特定部分。看起来这碗汤（soup）变得稍微稀薄了一些！然而，它仍然相当浓稠。

### 5.4.2 通过 HTML 类名查找元素

你已经看到每个职位列表都包裹在一个类为 `card-content` 的 `<div>` 元素中。现在你可以使用你的新对象 `results` 并仅选择其中的职位列表。毕竟，这些才是你感兴趣的 HTML 部分！你可以用一行代码完成此操作：

```python
job_elements = results.find_all("div", class_="card-content")
```

这里，你对一个 Beautiful Soup 对象调用 `.find_all()`，它返回一个可迭代对象，其中包含该页面上显示的所有职位列表的全部 HTML。

查看所有这些：

```python
for job_element in job_elements:
    print(job_element, end="\n"*2)
```

这已经相当整洁了，但仍然有很多 HTML！你之前看到你的页面在某些元素上使用了描述性的类名。你可以使用 `find()` 从每个职位列表中挑选出这些子元素：

```python
for job_element in job_elements:
    title_element = job_element.find("h2", class_="title")
    company_element = job_element.find("h3", class_="company")
    location_element = job_element.find("p", class_="location")
    print(title_element)
    print(company_element)
    print(location_element)
    print()
```

每个 `job_element` 都是另一个 `BeautifulSoup()` 对象。因此，你可以对它使用与对其父元素 `results` 相同的方法。

通过这段代码片段，你正越来越接近你实际感兴趣的数据。尽管如此，所有这些 HTML 标签和属性仍然显得有些杂乱：

```html
<h2 class="title is-5">Senior Python Developer</h2>
<h3 class="subtitle is-6 company">Payne, Roberts and Davis</h3>
<p class="location">Stewartbury, AA</p>
```

接下来，你将学习如何缩小输出范围，仅访问你感兴趣的文本内容。

### 5.4.3 从 HTML 元素中提取文本

你只想看到每个职位列表的标题、公司和地点。看！Beautiful Soup 已经为你准备好了。你可以在 Beautiful Soup 对象后添加 `.text`，以仅返回该对象包含的 HTML 元素的文本内容：

```python
for job_element in job_elements:
    title_element = job_element.find("h2", class_="title")
    company_element = job_element.find("h3", class_="company")
    location_element = job_element.find("p", class_="location")
    print(title_element.text)
    print(company_element.text)
    print(location_element.text)
    print()
```

运行上面的代码片段，你将看到每个元素的文本被显示出来。然而，你也可能会得到一些额外的空白。由于你现在处理的是 Python 字符串，你可以使用 `strip()` 去除多余的空白。你还可以应用任何其他熟悉的 Python 字符串方法来进一步清理你的文本：

```python
for job_element in job_elements:
    title_element = job_element.find("h2", class_="title")
    company_element = job_element.find("h3", class_="company")
    location_element = job_element.find("p", class_="location")
    print(title_element.text.strip())
    print(company_element.text.strip())
    print(location_element.text.strip())
    print()
```

结果最终看起来好多了：
```
Senior Python Developer
Payne, Roberts and Davis
Stewartbury, AA

Energy engineer
Vasquez-Davidson
Christopherville, AA

Legal executive
Jackson, Chambers and Levy
Port Ericaburgh, AA
```

这是一个可读的职位列表，还包括了公司名称和每个职位的地点。然而，你正在寻找软件开发人员的职位，而这些结果也包含了其他许多领域的职位列表。

### 5.4.4 通过类名和文本内容查找元素

你只想看到每个职位列表的标题、公司和地点。看！Beautiful Soup 已经为你准备好了。

并非所有的职位列表都是开发人员职位。你不会打印出网站上列出的所有职位，而是首先使用关键词进行过滤。

你知道页面中的职位标题包含在 `<h2>` 元素中。要仅筛选特定职位，你可以使用 `string` 参数：

```python
python_jobs = results.find_all("h2", string="Python")
```

此代码查找所有包含的字符串与 "Python" 完全匹配的 `<h2>` 元素。注意，你是在你的第一个 `results` 变量上直接调用该方法。如果你继续将上面代码片段的输出 `print()` 到控制台，你可能会感到失望，因为结果将是空的：

```
>>> print(python_jobs)
[]
```

搜索结果中确实有一个 Python 职位，为什么它没有显示出来？

当你像上面那样使用 `string=` 时，你的程序会精确查找该字符串。任何拼写、大小写或空格的差异都会阻止元素匹配。在下一节中，你将找到一种使搜索字符串更通用的方法。

### 5.4.5 将函数传递给 Beautiful Soup 方法

除了字符串，你有时还可以将函数作为参数传递给 Beautiful Soup 方法。你可以将前一行代码更改为使用函数：

```python
python_jobs = results.find_all(
    "h2", string=lambda text: "python" in text.lower()
)
```

现在你正在将一个匿名函数传递给 `string=` 参数。这个 lambda 函数查看每个 `<h2>` 元素的文本，将其转换为小写，并检查子字符串 "python" 是否出现在任何位置。你可以检查是否通过这种方法成功识别了所有 Python 职位：

```
>>> print(len(python_jobs))
10
```

你的程序找到了 10 个匹配的职位，其职位标题中包含 "python" 这个词！根据文本内容查找元素是过滤 HTML 响应以获取特定信息的强大方法。Beautiful Soup 允许你使用精确字符串或函数作为参数来过滤 Beautiful Soup 对象中的文本。

然而，当你尝试运行你的爬虫来打印筛选后的 Python 职位信息时，你会遇到一个错误：

```
AttributeError: 'NoneType' object has no attribute 'text'
```




这条消息是你在从互联网抓取信息时经常会遇到的常见错误。检查一下你的`python_jobs`列表中某个元素的 HTML。它看起来是什么样的？你认为错误可能来自哪里？

### 5.4.6 访问父元素

获取所需所有信息的一种方法是，从你已识别的`<h2>`元素开始，沿着 DOM 的层级结构向上查找。再次查看单个职位发布的 HTML。找到包含职位标题的`<h2>`元素，以及包含你感兴趣的所有信息的、与其最近的父元素：

```html
<div class="card">
  <div class="card-content">
    <div class="media">
      <div class="media-left">
        <figure class="image is-48x48">
          <img
            src="https://files.realpython.com/media/realpython-logo-thumbnail.7f0db70c2ed2.jpg"
            alt="Real Python Logo"
          />
        </figure>
      </div>
      <div class="media-content">
        <h2 class="title is-5">Senior Python Developer</h2>
        <h3 class="subtitle is-6 company">Payne, Roberts and Davis</h3>
      </div>
    </div>
    <div class="content">
      <p class="location">Stewartbury, AA</p>
      <p class="is-small has-text-grey">
        <time datetime="2021-04-08">2021-04-08</time>
      </p>
    </div>
    <footer class="card-footer">
      <a
        href="https://www.realpython.com"
        target="_blank"
        class="card-footer-item"
      >Learn</a>
      <a
        href="https://realpython.github.io/fake-jobs/jobs/senior-python-developer-0.html"
        target="_blank"
        class="card-footer-item"
      >Apply</a>
    </footer>
  </div>
</div>
```

带有`card-content`类的`<div>`元素包含了你想要的所有信息。它是你通过过滤器找到的`<h2>`标题元素的第三级父元素。

考虑到这一点，你现在可以使用`python_jobs`中的元素，并获取它们的曾祖父元素，从而访问你想要的所有信息：

```python
python_jobs = results.find_all(
    "h2", string=lambda text: "python" in text.lower()
)

python_job_elements = [
    h2_element.parent.parent.parent for h2_element in python_jobs
]
```

你添加了一个列表推导式，它对通过 lambda 表达式过滤得到的`python_jobs`中的每个`<h2>`标题元素进行操作。你正在选择每个`<h2>`标题元素的父元素的父元素的父元素。那是向上三代！当你查看单个职位发布的 HTML 时，你确定了这个特定的、类名为`card-content`的父元素包含了你需要的所有信息。现在你可以调整`for`循环中的代码，改为遍历这些父元素：

```python
for job_element in python_job_elements:
    # -- snip -
```

当你再次运行脚本时，你会看到你的代码再次能够访问所有相关信息。这是因为你现在遍历的是`<div class="card-content">`元素，而不仅仅是`<h2>`标题元素。

使用每个 Beautiful Soup 对象都自带的`.parent`属性，为你提供了一种直观的方式来遍历 DOM 结构并定位你需要的元素。你也可以用类似的方式访问子元素和兄弟元素。阅读关于遍历树的内容以获取更多信息。

### 5.4.7 从 HTML 元素中提取属性

获取所需所有信息的一种方法是，从你已识别的`<h2>`元素开始，沿着 DOM 的层级结构向上查找。

此时，你的 Python 脚本已经可以抓取网站并过滤其 HTML 以获取相关的职位信息。干得不错！然而，仍然缺少的是申请职位的链接。当你检查页面时，你在每个卡片的底部发现了两个链接。如果你以处理其他元素相同的方式处理链接元素，你将无法获得你感兴趣的 URL：

```python
for job_element in python_job_elements:
    # -- snip -
    links = job_element.find_all("a")
    for link in links:
        print(link.text.strip())
```

如果你运行这段代码片段，你将得到链接文本`Learn`和`Apply`，而不是相关的 URL。

这是因为`.text`属性只保留 HTML 元素的可见内容。它会剥离所有 HTML 标签，包括包含 URL 的 HTML 属性，只留下链接文本。要获取 URL，你需要提取 HTML 属性的值，而不是丢弃它。

链接元素的 URL 与`href`属性相关联。你正在寻找的特定 URL 是单个职位发布 HTML 底部第二个`<a>`标签的`href`属性的值：

```html
<!-- snip -->
<footer class="card-footer">
  <a href="https://www.realpython.com" target="_blank" class="card-footer-item">Learn</a>
  <a href="https://realpython.github.io/fake-jobs/jobs/senior-python-developer-0.html"
     target="_blank"
     class="card-footer-item">Apply</a>
</footer>
```

首先获取职位卡片中的所有`<a>`元素。然后，使用方括号表示法提取它们的`href`属性值：

```python
for job_element in python_job_elements:
    # -- snip -
    links = job_element.find_all("a")
    for link in links:
        link_url = link["href"]
        print(f"Apply here: {link_url}\n")
```

在这段代码片段中，你首先从每个过滤后的职位中获取了所有链接。然后，你使用`["href"]`提取了包含 URL 的`href`属性，并将其打印到控制台。

# PYTEST

测试你的代码能带来多种好处。它能增强你对代码按预期运行的信心，并确保对代码的更改不会导致回归问题。编写和维护测试是艰苦的工作，因此你应该利用所有可用的工具，使其尽可能轻松。`pytest`是你用来提高测试生产力的最佳工具之一。

在本模块中，我们将学习：

- `pytest`提供了哪些好处
- 如何确保你的测试是无状态的
- 如何使重复的测试更易于理解
- 如何按名称或自定义组运行测试子集
- 如何创建和维护可重用的测试工具

## 6.1 安装 pytest

要跟随本模块中的一些示例，你需要安装`pytest`。与大多数 Python 包一样，`pytest`可在 PyPI 上获取。你可以使用`pip`在虚拟环境中安装它：

可以通过使用`pip`来安装 Beautiful Soup。要安装，请运行以下命令：
```bash
pip install pytest
```

`pytest`命令现在将在你的安装环境中可用。

## 6.2 pytest 的特性

如果你以前为你的 Python 代码编写过单元测试，那么你可能使用过 Python 内置的`unittest`模块。`unittest`为构建你的测试套件提供了坚实的基础，但它有一些缺点。

许多第三方测试框架试图解决`unittest`的一些问题，而`pytest`已被证明是最受欢迎的框架之一。`pytest`是一个功能丰富、基于插件的生态系统，用于测试你的 Python 代码。

如果你还没有使用过`pytest`，那么你将会有一次愉快的体验！它的理念和特性将使你的测试体验更高效、更愉快。使用`pytest`，常见任务需要更少的代码，高级任务可以通过各种节省时间的命令和插件来实现。它甚至可以直接运行你现有的测试，包括那些用`unittest`编写的测试。

与大多数框架一样，一些在你刚开始使用`pytest`时有意义的开发模式，随着测试套件的增长可能会开始带来问题。本教程将帮助你理解`pytest`提供的一些工具，以保持你的测试即使在规模扩大时也能保持高效和有效。

### 6.2.1 更少的样板代码

大多数功能测试遵循“准备-执行-断言”模型：

1. **准备**，或设置测试的条件
2. **执行**，调用某个函数或方法
3. **断言**某个最终条件为真



测试框架通常会钩入测试的断言机制，以便在断言失败时提供相关信息。例如，`unittest` 开箱即提供了一系列实用的断言工具。然而，即使是一小部分测试也需要相当多的样板代码。

假设你想编写一个测试套件，只是为了确保 `unittest` 在你的项目中正常工作。你可能想编写一个总是通过的测试和一个总是失败的测试：

```python
# test_with_unittest.py
from unittest import TestCase

class TryTesting(TestCase):
    def test_always_passes(self):
        self.assertTrue(True)

    def test_always_fails(self):
        self.assertTrue(False)
```

然后你可以使用 `unittest` 的 `discover` 选项从命令行运行这些测试：

```
(venv) $ python -m unittest discover
F.
==============================================================
FAIL: test_always_fails (test_with_unittest.TryTesting)
--------------------------------------------------------------
Traceback (most recent call last):
  File "...\effective-python-testing-withpytest\test_with_unittest.py", line 10, in test_always_fails
    self.assertTrue(False)
AssertionError: False is not true
--------------------------------------------------------------
Ran 2 tests in 0.006s
FAILED (failures=1)
```

正如预期，一个测试通过了，一个失败了。你已经证明了 `unittest` 正在工作，但看看你不得不做的事情：

1.  从 `unittest` 导入 `TestCase` 类。
2.  创建 `TryTesting`，一个 `TestCase` 的子类。
3.  在 `TryTesting` 中为每个测试编写一个方法。
4.  使用 `unittest.TestCase` 中的某个 `self.assert*` 方法进行断言。

这需要编写大量的代码，而且因为这是任何测试所需的最低要求，你最终会一遍又一遍地编写相同的代码。`pytest` 通过允许你直接使用普通函数和 Python 的 `assert` 关键字简化了这个工作流程：

```python
# test_with_pytest.py
def test_always_passes():
    assert True

def test_always_fails():
    assert False
```

就是这样。你不必处理任何导入或类。你只需要包含一个以 `test_` 为前缀的函数。因为你可以使用 `assert` 关键字，所以你也不需要学习或记住 `unittest` 中所有不同的 `self.assert*` 方法。只要你能编写一个期望求值为 `True` 的表达式，`pytest` 就会为你测试它。

`pytest` 不仅消除了大量的样板代码，还为你提供了更详细、更易于阅读的输出。

### 6.2.2 更好的输出

你可以从项目的顶层文件夹使用 `pytest` 命令运行你的测试套件：

```
(venv) $ pytest
rootdir: ...\effective-python-testing-with-pytest
collected 4 items

test_with_pytest.py .F                                                     [ 50%]
test_with_unittest.py F.                                                   [100%]

=================================== FAILURES ====================================
______________________ test_always_fails ________________________
def test_always_fails():
>       assert False
E       assert False

test_with_pytest.py:7: AssertionError
____________________ TryTesting.test_always_fails ________________
self = <test_with_unittest.TryTesting testMethod=test_always_fails>
def test_always_fails(self):
>       self.assertTrue(False)
E       AssertionError: False is not true

test_with_unittest.py:10: AssertionError
===================== short test summary info =====================
FAILED test_with_pytest.py::test_always_fails - assert False
FAILED test_with_unittest.py::TryTesting::test_always_fails - AssertionError:...
===================== 2 failed, 2 passed in 0.20s ======================
```

`pytest` 以不同于 `unittest` 的方式呈现测试结果，并且 `test_with_unittest.py` 文件也被自动包含在内。报告显示：

1.  系统状态，包括 Python、`pytest` 以及你安装的任何插件的版本。
2.  `rootdir`，即搜索配置和测试的目录。
3.  测试运行器发现的测试数量。

这些项目显示在输出的第一部分：

```
===================== test session starts =======================
platform win32 -- Python 3.10.5, pytest-7.1.2, pluggy-1.0.0
rootdir: ...\effective-python-testing-with-pytest
collected 4 items
```

然后输出使用类似于 `unittest` 的语法指示每个测试的状态：

*   **一个点 (`.`)** 表示测试通过。
*   **一个 `F`** 表示测试失败。
*   **一个 `E`** 表示测试引发了意外异常。

特殊字符显示在名称旁边，测试套件的整体进度显示在右侧：

```
test_with_pytest.py .F                                                     [ 50%]
test_with_unittest.py F.                                                   [ 50%]
```

对于失败的测试，报告会给出详细的失败分解。在示例中，测试失败是因为 `assert False` 总是失败：

```
=================================== FAILURES ====================================
______________________ test_always_fails ________________________
def test_always_fails():
>       assert False
E       assert False

test_with_pytest.py:7: AssertionError
____________________ TryTesting.test_always_fails ________________
self = <test_with_unittest.TryTesting testMethod=test_always_fails>
def test_always_fails(self):
>       self.assertTrue(False)
E       AssertionError: False is not true

test_with_unittest.py:10: AssertionError
```

这种额外的输出在调试时会非常有用。最后，报告给出了测试套件的整体状态报告：

```
================== short test summary info =======================
FAILED test_with_pytest.py::test_always_fails - assert False
FAILED test_with_unittest.py::TryTesting::test_always_fails - AssertionError:...
================== 2 failed, 2 passed in 0.20s ======================
```

与 `unittest` 相比，`pytest` 的输出信息更丰富，可读性更强。在下一节中，你将更仔细地了解 `pytest` 如何利用现有的 `assert` 关键字。

### 6.2.3 更少的学习内容

能够使用 `assert` 关键字也很强大。如果你以前用过它，那么就没有什么新东西需要学习了。这里有一些断言示例，以便你了解可以进行的测试类型：

```python
# test_assert_examples.py
def test_uppercase():
    assert "loud noises".upper() == "LOUD NOISES"

def test_reversed():
    assert list(reversed([1, 2, 3, 4])) == [4, 3, 2, 1]

def test_some_primes():
    assert 37 in {
        num
        for num in range(2, 50)
        if not any(num % div == 0 for div in range(2, num))
    }
```

它们看起来非常像普通的 Python 函数。所有这些都使得 `pytest` 的学习曲线比 `unittest` 更平缓，因为你不需要学习新的构造就能开始。

请注意，每个测试都非常小且自包含。这是常见的——你会看到很长的函数名，而函数内部并没有太多内容。这主要是为了让你的测试彼此隔离，这样如果出了问题，你就能确切地知道问题所在。一个很好的副作用是输出中的标签要好得多。

要查看一个在创建主项目的同时创建测试套件的项目示例，请查看《使用 TDD 在 Python 中构建哈希表》教程。此外，你可以在准备下一次面试或解析 CSV 文件时，通过解决 Python 练习题来尝试测试驱动开发。

在下一节中，你将研究 fixtures，这是 `pytest` 的一个很棒的功能，可以帮助你管理测试输入值。

### 更易于管理状态和依赖项

你的测试通常会依赖于数据类型或测试替身，这些替身模拟了你的代码可能遇到的对象，例如字典或 JSON 文件。

使用 `unittest`，你可能会将这些依赖项提取到 `.setUp()` 和 `.tearDown()` 方法中，以便类中的每个测试都可以使用它们。使用这些特殊方法是可以的，但随着你的测试类变大，你可能会无意中使测试的依赖完全隐式化。换句话说，通过单独查看众多测试中的一个，你可能无法立即看到它依赖于其他东西。



随着时间的推移，隐式依赖可能导致代码变得错综复杂，你不得不费力梳理才能理解你的测试。测试本应帮助你更好地理解代码。如果测试本身都难以理解，那你可能就有麻烦了！pytest 采取了不同的方法。它引导你使用显式依赖声明，同时借助 fixture 的可用性，这些声明仍然可以复用。pytest fixture 是能够为测试套件创建数据、测试替身或初始化系统状态的函数。任何想要使用 fixture 的测试都必须显式地将此 fixture 函数作为参数传递给测试函数，因此依赖关系总是预先声明的：

# fixture_demo.py

```python
import pytest

@pytest.fixture
def example_fixture(): return 1

def test_with_fixture(example_fixture): assert example_fixture == 1
```

查看测试函数，你可以立即看出它依赖于一个 fixture，而无需检查整个文件来查找 fixture 定义。

你通常希望将测试放入项目根目录下名为 `tests` 的独立文件夹中。

有关构建 Python 应用程序结构的更多信息，请查看关于该主题的视频课程。

Fixture 也可以使用其他 fixture，同样是通过显式声明它们作为依赖项。这意味着，随着时间的推移，你的 fixture 可能会变得庞大且模块化。虽然将 fixture 插入其他 fixture 的能力提供了巨大的灵活性，但随着测试套件的增长，它也可能使依赖关系管理更具挑战性。在本教程的后面部分，你将了解更多关于 fixture 的知识，并尝试一些处理这些挑战的技巧。

### 6.2.4 易于过滤测试

随着测试套件的增长，你可能会发现你只想运行某个功能的几个测试，而将完整的套件留到以后运行。pytest 提供了几种实现方式：

• **基于名称的过滤：** 你可以将 pytest 限制为仅运行那些完全限定名与特定表达式匹配的测试。你可以使用 `-k` 参数来实现这一点。

• **目录作用域：** 默认情况下，pytest 将仅运行当前目录及其子目录中的测试。

• **测试分类：** pytest 可以包含或排除你定义的特定类别中的测试。你可以使用 `-m` 参数来实现这一点。

测试分类尤其是一个微妙而强大的工具。pytest 允许你为你喜欢的任何测试创建标记（marks）或自定义标签。一个测试可以有多个标签，你可以使用它们来精细控制运行哪些测试。在本教程的后面部分，你将看到一个关于 pytest 标记如何工作的示例，并学习如何在大型测试套件中利用它们。

### 6.2.5 允许测试参数化

当你测试处理数据或执行通用转换的函数时，你会发现自己编写了许多类似的测试。它们可能仅在被测代码的输入或输出上有所不同。这需要复制测试代码，而这样做有时会模糊你试图测试的行为。

unittest 提供了一种将多个测试收集到一个测试中的方法，但它们在结果报告中不会显示为单独的测试。如果一个测试失败而其他测试通过，那么整个组仍然会返回一个失败的结果。pytest 提供了自己的解决方案，其中每个测试都可以独立通过或失败。你将在本教程的后面部分了解如何使用 pytest 对测试进行参数化。

### 6.2.6 具有基于插件的架构

pytest 最美妙的特性之一是它对定制和新功能的开放性。程序的几乎每个部分都可以被拆开并修改。因此，pytest 用户开发了一个丰富的、有用的插件生态系统。

尽管一些 pytest 插件专注于特定的框架（如 Django），但其他插件适用于大多数测试套件。你将在本教程的后面部分看到一些特定插件的详细信息。

## 6.3 测试分类

在任何大型测试套件中，当你试图快速迭代一个新功能时，最好避免运行所有测试。除了 pytest 默认运行当前工作目录中所有测试的行为，或者过滤功能之外，你还可以利用标记（markers）。pytest 使你能够为测试定义类别，并在运行套件时提供包含或排除类别的选项。你可以用任意数量的类别来标记一个测试。

标记测试对于按子系统或依赖关系对测试进行分类非常有用。例如，如果你的某些测试需要访问数据库，那么你可以为它们创建一个 `@pytest.mark.database_access` 标记。

当需要运行测试时，你仍然可以使用 `pytest` 命令默认运行所有测试。如果你只想运行那些需要数据库访问的测试，那么你可以使用 `pytest -m database_access`。要运行除需要数据库访问之外的所有测试，你可以使用 `pytest -m "not database_access"`。你甚至可以使用 `autouse` fixture 将数据库访问限制在那些标记为 `database_access` 的测试。

一些插件通过添加自己的守卫来扩展标记的功能。例如，`pytest-django` 插件提供了一个 `django_db` 标记。任何没有此标记但尝试访问数据库的测试都会失败。第一个尝试访问数据库的测试将触发 Django 测试数据库的创建。

要求你添加 `django_db` 标记促使你显式地声明依赖关系。毕竟，这就是 pytest 的哲学！这也意味着你可以更快地运行不依赖数据库的测试，因为 `pytest -m "not django_db"` 将阻止测试触发数据库创建。节省的时间确实会累积起来，特别是如果你勤于频繁运行测试的话。

pytest 开箱即提供了一些标记：

• `skip` 无条件跳过一个测试。

• `skipif` 如果传递给它的表达式求值为 `True`，则跳过一个测试。

• `xfail` 表示一个测试预期会失败，因此如果测试确实失败，整个套件仍然可以处于通过状态。

• `parametrize` 使用不同的值作为参数创建测试的多个变体。你很快就会了解更多关于这个标记的信息。

你可以通过运行 `pytest --markers` 查看 pytest 知道的所有标记列表。关于参数化的话题，接下来就会讲到。

## 6.4 参数化：组合测试

你在本教程前面部分看到了 pytest fixture 如何通过提取公共依赖来减少代码重复。当你有几个输入和预期输出略有不同的测试时，fixture 就不那么有用了。在这些情况下，你可以对单个测试定义进行参数化，pytest 将使用你指定的参数为你创建测试的变体。假设你编写了一个函数来判断一个字符串是否是回文。一组初始测试可能如下所示：

```python
def test_is_palindrome_empty_string(): assert is_palindrome("")

def test_is_palindrome_single_character(): assert is_palindrome("a")

def test_is_palindrome_mixed_casing(): assert is_palindrome("Bob")

def test_is_palindrome_with_spaces(): assert is_palindrome("Never odd or even")

def test_is_palindrome_with_punctuation(): assert is_palindrome("Do geese see God?")

def test_is_palindrome_not_palindrome(): assert not is_palindrome("abc")

def test_is_palindrome_not_quite(): assert not is_palindrome("abab")
```

除了最后两个，所有这些测试都具有相同的结构：

```python
def test_is_palindrome_<in some situation>(): assert is_palindrome("<some string>")
```

这开始闻起来很像样板代码。pytest 到目前为止已经帮助你摆脱了样板代码，它现在也不会让你失望。你可以使用 `@pytest.mark.parametrize()` 用不同的值填充这个结构，从而显著减少你的测试代码：

```python
@pytest.mark.parametrize("palindrome", [
    "",
    "a",
    "Bob",
    "Never odd or even",
    "Do geese see God?",
])
def test_is_palindrome(palindrome): assert is_palindrome(palindrome)
```




@pytest.mark.parametrize("non_palindrome", ["abc", "abab"])
def test_is_palindrome_not_palindrome(non_palindrome):
    assert not is_palindrome(non_palindrome)

`parametrize()` 的第一个参数是一个以逗号分隔的参数名字符串。正如本例所示，你不必提供多个名称。第二个参数是一个元组或单个值的列表，代表参数值。你可以更进一步地进行参数化，将所有测试合并为一个：

```python
@pytest.mark.parametrize("maybe_palindrome, expected_result", [
    ("", True),
    ("a", True),
    ("Bob", True),
    ("Never odd or even", True),
    ("Do geese see God?", True),
    ("abc", False),
    ("abab", False),
])
def test_is_palindrome(maybe_palindrome, expected_result):
    assert is_palindrome(maybe_palindrome) == expected_result
```

尽管这缩短了你的代码，但需要注意的是，在这种情况下，你实际上失去了原始函数的一些描述性。确保不要将你的测试套件参数化到难以理解的程度。你可以使用参数化将测试数据与测试行为分离，以便清楚测试正在测试什么，同时使不同的测试用例更易于阅读和维护。

## 6.5 持续时间报告：对抗缓慢的测试

每次你从实现代码切换到测试代码时，都会产生一些开销。如果你的测试一开始就很慢，那么开销可能会导致摩擦和挫败感。

你之前已经了解了如何在运行测试套件时使用标记来过滤掉慢速测试，但在某些时候你还是需要运行它们。如果你想提高测试速度，那么了解哪些测试可能带来最大的改进是有用的。`pytest` 可以自动为你记录测试持续时间并报告最慢的测试。

使用 `pytest` 命令的 `--durations` 选项可以在测试结果中包含持续时间报告。`--durations` 期望一个整数值 `n`，并将报告最慢的 `n` 个测试。测试报告中将包含一个新的部分：

```
(venv) $ pytest --durations=5
...
======================= slowest 5 durations =======================
3.03s call test_code.py::test_request_read_timeout
1.07s call test_code.py::test_request_connection_timeout
0.57s call test_code.py::test_database_read
(2 durations < 0.005s hidden. Use -vv to show these durations.)
=================== short test summary info ====================
```

出现在持续时间报告中的每个测试都是加速的好候选者，因为它占用了超过平均的总测试时间。请注意，默认情况下会隐藏短持续时间。如报告所述，你可以通过传递 `-vv` 和 `--durations` 来增加报告的详细程度并显示这些内容。

请注意，某些测试可能具有不可见的设置开销。你之前已经了解了第一个标记为 `django_db` 的测试将如何触发 Django 测试数据库的创建。持续时间报告反映了触发数据库创建的测试中设置数据库所需的时间，这可能会产生误导。

你正在顺利实现完全的测试覆盖率。接下来，你将了解一些属于丰富的 `pytest` 插件生态系统一部分的插件。

## 6.6 有用的 `pytest` 插件

你在本教程前面已经了解了一些有价值的 `pytest` 插件。在本节中，你将更深入地探索这些插件以及其他一些插件——从像 `pytest-randomly` 这样的实用插件到特定于库的插件，比如 Django 的插件。

### 6.6.1 `pytest-randomly`

通常测试的顺序并不重要，但随着代码库的增长，你可能会无意中引入一些副作用，如果测试顺序不对，可能会导致某些测试失败。`pytest-randomly` 强制你的测试以随机顺序运行。`pytest` 总是在运行之前收集所有能找到的测试。`pytest-randomly` 只是在执行前打乱测试列表。这是发现依赖于特定顺序运行的测试的好方法，这意味着它们对其他测试有状态依赖。如果你是从头开始在 `pytest` 中构建测试套件，那么这种情况不太可能发生。在迁移到 `pytest` 的测试套件中更可能发生。

该插件将在配置描述中打印一个种子值。你可以使用该值以相同的顺序运行测试，以便在尝试修复问题时重现。

### 6.6.2 `pytest-cov`

如果你想衡量测试对实现代码的覆盖程度，可以使用 `coverage` 包。`pytest-cov` 集成了 `coverage`，因此你可以运行 `pytest --cov` 来查看测试覆盖率报告，并在项目主页上炫耀它。

### 6.6.3 `pytest-django`

`pytest-django` 提供了一些有用的 fixtures 和标记来处理 Django 测试。你在本教程前面已经看到了 `django_db` 标记。`rf` fixture 提供了对 Django 的 `RequestFactory` 实例的直接访问。`settings` fixture 提供了一种快速设置或覆盖 Django 设置的方法。这些插件极大地提升了你的 Django 测试效率！如果你有兴趣了解更多关于在 Django 中使用 `pytest` 的信息，请查看 *How to Provide Test Fixtures for Django Models in Pytest*。

### 6.6.4 `pytest-bdd`

`pytest` 可用于运行超出传统单元测试范围的测试。行为驱动开发（BDD）鼓励用自然语言描述可能的用户操作和期望，然后你可以用这些描述来确定是否实现某个功能。`pytest-bdd` 帮助你使用 Gherkin 为你的代码编写功能测试。

---

# REQUESTS

`requests` 库是 Python 中进行 HTTP 请求的事实标准。它将请求的复杂性抽象在一个美丽、简单的 API 之后，使你可以专注于与服务交互和在应用程序中消费数据。

在本文中，你将看到 `requests` 提供的一些最有用的功能，以及如何针对你可能遇到的不同情况自定义和优化这些功能。你还将学习如何高效地使用 `requests`，以及如何防止对外部服务的请求拖慢你的应用程序。

**在本模块中，你将学习如何：**

- 使用最常见的 HTTP 方法发出请求
- 使用查询字符串和消息体自定义请求的标头和数据
- 检查来自请求和响应的数据
- 进行身份验证请求
- 配置你的请求以帮助防止你的应用程序积压或变慢

让我们深入探讨如何在你的应用程序中使用 `requests`！

## 7.1 安装 `requests`

要跟随本模块中的一些示例，你需要安装 `requests`。与大多数 Python 包一样，`requests` 可在 PyPI 上找到。你可以使用 `pip` 在虚拟环境中安装它：

`requests` 可以通过使用 `pip` 来安装。要安装，请运行以下命令：

```
pip install requests
```

如果你更喜欢使用 `Pipenv` 来管理 Python 包，可以运行以下命令：

```
pipenv install requests
```

一旦安装了 `requests` 模块，你就可以在应用程序中使用它了。导入 `requests` 看起来像这样：

```python
import requests
```

现在我们已经准备好了，是时候开始你的 `requests` 之旅了。我们的第一个目标是学习如何发出 **GET** 请求。

## 7.2 GET 请求

HTTP 方法（如 `GET` 和 `POST`）决定了你在发出 HTTP 请求时要执行的操作。除了 `GET` 和 `POST`，还有其他几种常见方法，你将在本教程后面使用。

最常见的 HTTP 方法之一是 `GET`。`GET` 方法表示你试图从指定资源获取或检索数据。要发出 `GET` 请求，请调用 `requests.get()`。

要测试这一点，你可以通过使用以下 URL 调用 `get()` 来向 GitHub 的根 REST API 发出 `GET` 请求：





>>> requests.get('https://api.github.com') <Response [200]>

恭喜！你已经完成了第一个请求。让我们更深入地了解一下该请求的响应。

## 7.3 响应

`Response` 是一个功能强大的对象，用于检查请求的结果。让我们再次发起相同的请求，但这次将返回值存储在一个变量中，以便更仔细地查看其属性和行为：

```python
>>> response = requests.get('https://api.github.com')
```

在这个例子中，你捕获了 `get()` 的返回值，它是一个 `Response` 实例，并将其存储在一个名为 `response` 的变量中。现在，你可以使用 `response` 来查看关于你的 GET 请求结果的大量信息。

### 7.3.1 状态码

你可以从 `Response` 中获取的第一条信息是状态码。状态码告知你请求的状态。

例如，`200 OK` 状态表示你的请求成功，而 `404 NOT FOUND` 状态表示你寻找的资源未找到。还有许多其他可能的状态码，可以让你具体了解请求发生了什么。

通过访问 `.status_code`，你可以看到服务器返回的状态码：

```python
>>> response.status_code
200
```

`.status_code` 返回了 `200`，这意味着你的请求成功，服务器用你请求的数据进行了响应。

有时，你可能希望使用此信息在代码中做出决策：

```python
if response.status_code == 200:
    print('Success!')
elif response.status_code == 404:
    print('Not Found.')
```

根据这个逻辑，如果服务器返回 `200` 状态码，你的程序将打印 `Success!`。如果结果是 `404`，你的程序将打印 `Not Found`。

`requests` 在简化此过程方面更进一步。如果你在条件表达式中使用 `Response` 实例，当状态码在 `200` 到 `400` 之间时，它将被评估为 `True`，否则为 `False`。

因此，你可以通过重写 `if` 语句来简化上一个例子：

```python
if response:
    print('Success!')
else:
    print('An error has occurred.')
```

请记住，此方法并不验证状态码是否等于 `200`。原因在于 `200` 到 `400` 范围内的其他状态码，例如 `204 NO CONTENT` 和 `304 NOT MODIFIED`，在提供某种可用响应的意义上也被视为成功。

例如，`204` 告诉你响应成功，但消息体中没有内容可返回。

所以，请确保仅当你想知道请求是否大致成功时才使用这种便捷的简写方式，然后，如有必要，根据状态码适当地处理响应。

假设你不想在 `if` 语句中检查响应的状态码。相反，如果请求不成功，你想引发一个异常。你可以使用 `.raise_for_status()` 来做到这一点：

```python
import requests
from requests.exceptions import HTTPError

for url in ['https://api.github.com', 'https://api.github.com/invalid']:
    try:
        response = requests.get(url)
        # If the response is successful, no Exception will be raised
        response.raise_for_status()
    except HTTPError as http_err:
        print(f'HTTP error occurred: {http_err}')
    except Exception as err:
        print(f'Other error occurred: {err}')
    else:
        print('Success!')
```

如果你调用 `.raise_for_status()`，对于某些状态码会引发 `HTTPError`。如果状态码表示请求成功，程序将继续执行而不会引发该异常。现在，你已经了解了很多关于如何处理从服务器返回的响应状态码的知识。然而，当你发出 `GET` 请求时，你很少只关心响应的状态码。通常，你想看到更多内容。接下来，你将了解如何查看服务器在响应正文中发送的实际数据。

### 7.3.2 内容

`GET` 请求的响应通常在消息体中包含一些有价值的信息，称为有效负载。使用 `Response` 的属性和方法，你可以以多种不同的格式查看有效负载。

要查看响应内容的字节形式，你可以使用 `.content`：

```python
>>> response = requests.get('https://api.github.com')
>>> response.content
b'{"current_user_url":"https://api.github.com/user",
 "current_user_authorizations_html_url":"https://git …………
…………
```

虽然 `.content` 让你访问响应有效负载的原始字节，但你通常希望使用像 UTF-8 这样的字符编码将其转换为字符串。当你访问 `.text` 时，`response` 会为你完成此操作：

```python
>>> response.text
'{"current_user_url":"https://api.github.com/user","c ………………………………
…………………………………
```

因为将字节解码为 `str` 需要编码方案，如果你没有指定编码，`requests` 将尝试根据响应头来猜测编码。你可以在访问 `.text` 之前设置 `.encoding` 来提供显式编码：

```python
>>> response.encoding = 'utf-8'  # Optional: requests infers this internally
>>> response.text
'{"current_user_url":"https://api.github.com/user","current_u ………………………………
…………………………………
```

如果你查看响应，你会看到它实际上是序列化的 JSON 内容。要获取字典，你可以获取从 `.text` 检索到的 `str`，并使用 `json.loads()` 对其进行反序列化。然而，完成此任务的一种更简单的方法是使用 `.json()`：

```python
>>> response.json()
{'current_user_url': 'https://api.github.com/user', 'current_user_authorizations_html_url':
…………………………………
```

`.json()` 的返回值类型是字典，因此你可以通过键访问对象中的值。

你可以对状态码和消息体做很多事情。但是，如果你需要更多信息，比如关于响应本身的元数据，你需要查看响应头。

### 7.3.3 头部

响应头可以为你提供有用的信息，例如响应有效负载的内容类型以及缓存响应的时间限制。要查看这些头部，请访问 `.headers`：

```python
>>> response.headers
{'Server': 'GitHub.com',
 'Date': 'Mon, 10 Dec 2018 17:49:54 GMT',
 'Content-Type': 'application/json; charset=utf-8',
 'Transfer-Encoding': 'chunked',
 'Status': '200 OK',
 'X-RateLimit-Limit': '60',
 'X-RateLimit-Remaining': '59',
 'X-RateLimit-Reset': '1544467794',
 'Cache-Control': 'public, max-age=60, smaxage=60',
 …………………………
 …………………………
 …………………………
}
```

## 7.4 查询字符串参数

自定义 GET 请求的一种常见方式是通过 URL 中的查询字符串参数传递值。要使用 `get()` 执行此操作，你需要将数据传递给 `params`。例如，你可以使用 GitHub 的 Search API 来查找 `requests` 库：

```python
import requests

response = requests.get(
    'https://api.github.com/search/repositories',
    params={'q': 'requests+language:python'},
)

# Inspect some attributes of the `requests` repository
json_response = response.json()
repository = json_response['items'][0]
print(f'Repository name: {repository["name"]}')
print(f'Repository description: {repository["description"]}')
```

通过将字典 `{'q': 'requests+language:python'}` 传递给 `.get()` 的 `params` 参数，你能够修改从 Search API 返回的结果。

你可以以字典形式（如你刚才所做的）或元组列表形式将 `params` 传递给 `get()`。

## 7.5 请求头

要自定义头部，你需要使用 `headers` 参数将一个 HTTP 头部字典传递给 `get()`。例如，你可以通过在 `Accept` 头部中指定 `text-match` 媒体类型，来更改你之前的搜索请求，以便在结果中突出显示匹配的搜索词：

```python
import requests

response = requests.get(
    'https://api.github.com/search/repositories',
    params={'q': 'requests+language:python'},
    headers={'Accept': 'application/vnd.github.v3.textmatch+json'},
)

# View the new `text-matches` array which provides information
# about your search term within the results
```




```markdown
json_response = response.json()

repository = json_response['items'][0]

print(f'Text matches: {repository["text_matches"]}')

`Accept` 请求头告知服务器你的应用程序能够处理哪些内容类型。在本例中，由于你期望匹配的搜索词被高亮显示，因此使用了请求头值 `application/vnd.github.v3.text-match+json`，这是一个专有的 GitHub `Accept` 请求头，其内容是一种特殊的 JSON 格式。

在你学习更多自定义请求的方法之前，让我们通过探索其他 HTTP 方法来拓宽视野。

## 7.6 其他 HTTP 方法

除了 `GET`，其他流行的 HTTP 方法包括 `POST`、`PUT`、`DELETE`、`HEAD`、`PATCH` 和 `OPTIONS`。`requests` 库为每种 HTTP 方法都提供了一个方法，其签名与 `get()` 类似：

```python
>>> requests.post('https://httpbin.org/post', data={'key':'value'})

>>> requests.put('https://httpbin.org/put', data={'key':'value'})

>>> requests.delete('https://httpbin.org/delete')
>>> requests.head('https://httpbin.org/get')
>>> requests.patch('https://httpbin.org/patch', data={'key':'value'})

>>> requests.options('https://httpbin.org/get')
```

每个函数调用都会使用相应的 HTTP 方法向 `httpbin` 服务发送请求。对于每种方法，你可以像之前一样检查它们的响应：

```python
>>> response = requests.head('https://httpbin.org/get')
>>> response.headers['Content-Type']

'application/json'

>>> response = requests.delete('https://httpbin.org/delete')
>>> json_response = response.json()

>>> json_response['args']

{}
```

对于每种方法，`Response` 对象中都包含了请求头、响应体、状态码等信息。接下来，我们将更仔细地研究 `POST`、`PUT` 和 `PATCH` 方法，并了解它们与其他请求类型有何不同。

## 7.7 消息体

根据 `HTTP` 规范，`POST`、`PUT` 以及较少使用的 `PATCH` 请求通过消息体传递数据，而不是通过查询字符串中的参数。使用 `requests` 时，你将有效负载传递给相应函数的 `data` 参数。`data` 参数接受一个字典、一个元组列表、字节数据或一个类文件对象。你需要根据你正在交互的服务的具体需求来调整请求体中发送的数据。例如，如果你的请求内容类型是 `application/x-www-form-urlencoded`，你可以将表单数据作为字典发送：

```python
>>> requests.post('https://httpbin.org/post', data={'key':'value'})

<Response [200]>
```

你也可以将相同的数据作为元组列表发送：

```python
>>> requests.post('https://httpbin.org/post', data=[('key', 'value')])

<Response [200]>
```

然而，如果你需要发送 JSON 数据，可以使用 `json` 参数。当你通过 `json` 传递 JSON 数据时，`requests` 会为你序列化数据并添加正确的 `Content-Type` 请求头。`httpbin.org` 是由 `requests` 的作者 Kenneth Reitz 创建的一个优秀资源。它是一个接受测试请求并返回关于请求数据的服务。例如，你可以用它来检查一个基本的 `POST` 请求：

```python
>>> response = requests.post('https://httpbin.org/post', json={'key':'value'})

>>> json_response = response.json()

>>> json_response['data']

'{"key": "value"}'

>>> json_response['headers']['Content-Type']
'application/json'
```

从响应中你可以看到，服务器接收到了你发送的请求数据和请求头。`requests` 也以 `PreparedRequest` 的形式向你提供了这些信息。

## 7.8 检查你的请求

当你发起一个请求时，`requests` 库会在实际发送到目标服务器之前准备该请求。请求准备包括验证请求头和序列化 JSON 内容等事项。

你可以通过访问 `.request` 来查看 `PreparedRequest`：

```python
>>> response = requests.post('https://httpbin.org/post', json={'key':'value'})

>>> response.request.headers['Content-Type']

'application/json'

>>> response.request.url

'https://httpbin.org/post'

>>> response.request.body

b'{"key": "value"}'
```

检查 `PreparedRequest` 可以让你访问关于所发出请求的各种信息，例如有效负载、URL、请求头、身份验证等。

到目前为止，你已经发出了许多不同类型的请求，但它们都有一个共同点：它们都是对公共 API 的未认证请求。你可能遇到的许多服务会要求你以某种方式进行身份验证。

## 7.9 身份验证

身份验证帮助服务了解你是谁。通常，你通过 `Authorization` 请求头或服务定义的自定义请求头传递凭据来向服务器提供你的身份信息。到目前为止你看到的所有请求函数都提供了一个名为 `auth` 的参数，允许你传递凭据。

一个需要身份验证的 API 示例是 GitHub 的已认证用户 API。此端点提供有关已认证用户配置文件的信息。要向已认证用户 API 发出请求，你可以将你的 GitHub 用户名和密码作为元组传递给 `get()`：

```python
>>> from getpass import getpass

>>> requests.get('https://api.github.com/user', auth=('username', getpass()))

<Response [200]>
```

如果你传递给 `auth` 的元组中的凭据有效，则请求成功。如果你尝试在没有凭据的情况下发出此请求，你会看到状态码是 `401 Unauthorized`：

```python
>>> requests.get('https://api.github.com/user')
<Response [401]>
```

当你将用户名和密码作为元组传递给 `auth` 参数时，`requests` 在底层使用 HTTP 的基本访问认证方案来应用凭据。因此，你也可以通过使用 `HTTPBasicAuth` 显式传递基本认证凭据来发出相同的请求：

```python
>>> from requests.auth import HTTPBasicAuth
>>> from getpass import getpass

>>> requests.get(
...     'https://api.github.com/user',
...     auth=HTTPBasicAuth('username', getpass())
... )

<Response [200]>
```

虽然对于基本认证你不需要显式指定，但你可能希望使用另一种方法进行身份验证。`requests` 开箱即提供了其他身份验证方法，例如 `HTTPDigestAuth` 和 `HTTPProxyAuth`。

你甚至可以提供自己的身份验证机制。为此，你必须首先创建一个 `AuthBase` 的子类。然后，实现 `__call__()` 方法：

```python
import requests
from requests.auth import AuthBase

class TokenAuth(AuthBase):
    """Implements a custom authentication scheme."""

    def __init__(self, token):
        self.token = token

    def __call__(self, r):
        """Attach an API token to a custom auth header."""
        r.headers['X-TokenAuth'] = f'{self.token}'  # Python 3.6+
        return r

requests.get('https://httpbin.org/get', auth=TokenAuth('12345abcde-token'))
```

在这里，你的自定义 `TokenAuth` 机制接收一个令牌，然后将该令牌包含在请求的 `X-TokenAuth` 请求头中。

糟糕的身份验证机制可能导致安全漏洞，因此，除非服务因某种原因需要自定义身份验证机制，否则你总是希望使用经过验证的认证方案，如基本认证或 OAuth。

在你思考安全性的同时，让我们考虑使用 `requests` 处理 SSL 证书。

## 7.10 SSL 证书验证

任何时候，当你尝试发送或接收敏感数据时，安全性都很重要。你通过 HTTP 与安全站点通信的方式是使用 SSL 建立加密连接，这意味着验证目标服务器的 SSL 证书至关重要。好消息是 `requests` 默认会为你执行此操作。然而，在某些情况下，你可能希望更改此行为。

如果你想禁用 SSL 证书验证，你可以将 `False` 传递给请求函数的 `verify` 参数：

```python
>>> requests.get('https://api.github.com', verify=False)
InsecureRequestWarning: Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.io/en/latest/advanced-usage.html#ssl-warnings
```
```




`InsecureRequestWarning)`

`<Response [200]>`

`requests` 会在你发起不安全请求时发出警告，以帮助你保护数据安全！

## 7.11 性能

在使用 `requests` 时，尤其是在生产应用环境中，考虑性能影响非常重要。超时控制、会话和重试限制等功能可以帮助你的应用程序平稳运行。

### 超时

当你向外部服务发起内联请求时，你的系统需要等待响应才能继续。如果你的应用程序等待响应的时间过长，对你服务的请求可能会积压，用户体验可能会受损，或者后台任务可能会挂起。

默认情况下，`requests` 会无限期地等待响应，因此你几乎总是应该指定超时时间以防止这些情况发生。要设置请求的超时时间，请使用 `timeout` 参数。`timeout` 可以是一个整数或浮点数，表示在超时前等待响应的秒数：

```python
>>> requests.get('https://api.github.com', timeout=1)
<Response [200]>

>>> requests.get('https://api.github.com', timeout=3.05)
<Response [200]>
```

在第一个请求中，请求将在 1 秒后超时。在第二个请求中，请求将在 3.05 秒后超时。

你也可以向 `timeout` 传递一个元组，第一个元素是连接超时（允许客户端与服务器建立连接的时间），第二个是读取超时（客户端建立连接后等待响应的时间）：

```python
>>> requests.get('https://api.github.com', timeout=(2, 5))
<Response [200]>
```

如果请求在 2 秒内建立连接，并在连接建立后的 5 秒内接收到数据，那么响应将像之前一样返回。如果请求超时，那么函数将引发 `Timeout` 异常：

```python
import requests
from requests.exceptions import Timeout

try:
    response = requests.get('https://api.github.com', timeout=1)
except Timeout:
    print('The request timed out')
else:
    print('The request did not time out')
```

你的程序可以捕获 `Timeout` 异常并做出相应处理。

### 会话对象

到目前为止，你一直在使用高级的 `requests` API，如 `get()` 和 `post()`。这些函数是你发起请求时所发生事情的抽象。它们隐藏了实现细节，例如连接是如何管理的，这样你就不必担心它们。

在这些抽象之下是一个名为 `Session` 的类。如果你需要微调对请求发起方式的控制或提高请求性能，你可能需要直接使用 `Session` 实例。

会话用于在请求之间持久化参数。例如，如果你想在多个请求中使用相同的身份验证，你可以使用会话：

```python
import requests
from getpass import getpass

# 通过使用上下文管理器，你可以确保会话使用的资源在使用后被释放
with requests.Session() as session:
    session.auth = ('username', getpass())
    # 你将使用 session.get() 而不是 requests.get()
    response = session.get('https://api.github.com/user')
    # 你可以像之前一样检查响应
    print(response.headers)
    print(response.json())
```

每次你使用 `session` 发起请求时，一旦它用身份验证凭据初始化，凭据就会被持久化。

会话的主要性能优化体现在持久连接方面。当你的应用使用 `Session` 连接到服务器时，它会将该连接保留在连接池中。当你的应用想再次连接到同一服务器时，它会从池中重用一个连接，而不是建立一个新连接。

### 最大重试次数

当请求失败时，你可能希望你的应用程序重试相同的请求。但是，`requests` 默认不会为你执行此操作。要应用此功能，你需要实现一个自定义的传输适配器。

传输适配器允许你为与之交互的每个服务定义一组配置。例如，假设你希望所有对 `https://api.github.com` 的请求在最终引发 `ConnectionError` 之前重试三次。

你将构建一个传输适配器，设置其 `max_retries` 参数，并将其挂载到现有的 `Session` 上：

```python
import requests
from requests.adapters import HTTPAdapter
from requests.exceptions import ConnectionError

github_adapter = HTTPAdapter(max_retries=3)
session = requests.Session()
# 对所有以该 URL 开头的端点的请求使用 `github_adapter`
session.mount('https://api.github.com', github_adapter)

try:
    session.get('https://api.github.com')
except ConnectionError as ce:
    print(ce)
```

当你将 `HTTPAdapter`（即 `github_adapter`）挂载到 `session` 时，`session` 将在每次对 `https://api.github.com` 的请求中遵循其配置。

超时、传输适配器和会话用于保持代码高效和应用程序弹性。

你现在能够：

• 使用多种不同的 HTTP 方法（如 `GET`、`POST` 和 `PUT`）发起请求
• 通过修改标头、身份验证、查询字符串和消息体来自定义你的请求
• 检查你发送到服务器的数据以及服务器发回给你的数据
• 处理 SSL 证书验证
• 有效地使用 `requests`，包括 `max_retries`、`timeout`、`Sessions` 和传输适配器

****************

# SEABORN

Seaborn 是一个底层使用 Matplotlib 来绘制图形的库。它将用于可视化随机分布。在分析领域，获得洞察的最佳方式是通过可视化数据。数据可以通过表示为易于理解、探索和掌握的图表来可视化。此类数据有助于吸引关键元素的注意力。

要使用 Python 分析一组数据，我们使用 Matplotlib，一个广泛实现的 2D 绘图库。同样，Seaborn 是 Python 中的一个可视化库。它构建在 Matplotlib 之上。

## 8.1 Seaborn 的特性

Seaborn 构建在 Python 的核心可视化库 Matplotlib 之上。它旨在作为补充，而非替代。然而，Seaborn 带有一些非常重要的特性。让我们在这里看几个。这些特性有助于：

• 用于设置 Matplotlib 图形样式的内置主题
• 可视化单变量和双变量数据
• 拟合和可视化线性回归模型
• 绘制统计时间序列数据
• Seaborn 与 NumPy 和 Pandas 数据结构配合良好
• 它带有用于设置 Matplotlib 图形样式的内置主题

## 8.2 安装 Seaborn

要跟随本模块中的一些示例，你需要安装 `Seaborn`。与大多数 Python 包一样，`Seaborn` 可在 PyPI 上获取。你可以使用 `pip` 在虚拟环境中安装它：

可以使用 `pip` 安装 Seaborn。要安装，请运行以下命令：

```bash
>> pip install seaborn
```

## 8.3 导入库

让我们从导入 Pandas 开始，这是一个管理关系型（表格格式）数据集的优秀库。Seaborn 在处理 DataFrame 时非常方便，这是数据分析中最广泛使用的数据结构。以下命令将帮助你导入 Pandas

```python
>> import pandas as pd
```

现在，让我们导入 Matplotlib 库，它帮助我们自定义绘图。

```python
>> from matplotlib import pyplot as plt
```

我们将使用以下命令导入 Seaborn 库：

```python
>> import seaborn as sb
```

## 8.4 导入数据集

我们已经导入了所需的库。在本节中，我们将了解如何导入所需的数据集。Seaborn 库中附带了一些重要的数据集。安装 Seaborn 时，数据集会自动下载。你可以使用这些数据集中的任何一个进行学习。借助以下函数，你可以加载所需的数据集





`load_dataset()`

### 8.4.1 将数据集导入为 Pandas DataFrame

现在，让我们导入一个数据集。该数据集默认以 Pandas DataFrame 的形式加载。如果 Pandas DataFrame 中有任何函数，它都可以在此 DataFrame 上工作。以下代码行将帮助你导入数据集：

```python
import seaborn as sb

df = sb.load_dataset('tips')
print df.head()
```

Out [406]:

```
total_bill tip sex smoker day time size
0 16.99 1.01 Female No Sun Dinner 2
1 10.34 1.66 Male No Sun Dinner 3
2 21.01 3.50 Male No Sun Dinner 3
3 23.68 3.31 Male No Sun Dinner 2
4 24.59 3.61 Female No Sun Dinner 4
```

要查看 Seaborn 库中所有可用的数据集，你可以使用以下命令和 `get_dataset_names()` 函数，如下所示：

```python
import seaborn as sb

print sb.get_dataset_names()
```

Out [407]:

```
[u'anscombe', u'attention', u'brain_networks', u'car_crashes', u'dots', u'exercise', u'flights', u'fmri', u'gammas', u'iris', u'planets', u'tips', u'titanic']
```

DataFrame 以矩形网格的形式存储数据，通过它可以轻松地概览数据。矩形网格的每一行包含一个实例的值，而网格的每一列是一个向量，保存特定变量的数据。这意味着 DataFrame 的行不需要包含相同数据类型的数据，它们可以是数值型、字符型、逻辑型等。Python 的 DataFrame 来自 Pandas 库，它们被定义为具有可能不同类型列的二维标记数据结构。

## 8.5 图形美学

可视化数据是一步，而让可视化数据更赏心悦目则是另一步。可视化在向受众传达定量见解以吸引其注意力方面起着至关重要的作用。美学是指一套关注自然和美的欣赏的原则，尤其是在艺术方面。可视化是以有效且尽可能简单的方式呈现数据的艺术。

Matplotlib 库高度支持自定义，但要了解调整哪些设置才能获得有吸引力且符合预期的图表，这是使用它时应该意识到的。与 Matplotlib 不同，Seaborn 内置了自定义主题和一个用于自定义和控制 Matplotlib 图形外观的高级接口。

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip = 1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

sinplot()
```

Out [408]:

![](img/image00118.jpeg)*图 8.1 Seaborn 图形美学*

要将相同的图表更改为 Seaborn 默认设置，请使用 `set()` 函数：

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip = 1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set()
sinplot()
plt.show()
```

Out [409]:

![](img/image00119.jpeg)*图 8.2 图形美学*

上面的两幅图显示了默认 Matplotlib 和 Seaborn 图表之间的差异。数据的表示方式相同，但表示风格在两者之间有所不同。基本上，Seaborn 将 Matplotlib 参数分为两组：

• 图表样式

• 图表比例

### 8.5.1 Seaborn 图形样式

用于操作样式的接口是 `set_style()`。使用此函数，你可以设置图表的主题。根据最新更新版本，以下是可用的五种主题。

• Darkgrid

• Whitegrid

• Dark

• White

• Ticks

让我们尝试应用上述列表中的一个主题。图表的默认主题将是我们在前面示例中看到的深色网格。

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip=1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set_style("whitegrid")
sinplot()
```

![](img/image00120.jpeg)*图 8.3 Seaborn 图形样式*

### 8.5.2 移除坐标轴脊线

在 white 和 ticks 主题中，我们可以使用 `despine()` 函数移除顶部和右侧的坐标轴脊线。

让我们尝试应用上述列表中的一个主题。图表的默认主题将是我们在前面示例中看到的深色网格。

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip=1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set_style("white")
sinplot()
sb.despine()
```

![](img/image00121.jpeg)*图 8.4 移除坐标轴脊线*

在常规图表中，我们只使用左侧和底部坐标轴。使用 `despine()` 函数，我们可以避免不必要的右侧和顶部坐标轴脊线，这些在 Matplotlib 中是不支持的。

### 8.5.3 覆盖元素

如果你想自定义 Seaborn 样式，可以将参数字典传递给 `set_style()` 函数。可用的参数可以通过 `axes_style()` 函数查看。

```python
import seaborn as sb
print sb.axes_style
```

Out [412]:

```
{'axes.axisbelow' : False,
'axes.edgecolor' : 'white',
'axes.facecolor' : '#EAEAF2',
'axes.grid' : True,
'axes.labelcolor' : '.15',
'axes.linewidth' : 0.0,
'figure.facecolor' : 'white',
'font.family' : [u'sans-serif'],
'font.sans-serif' : [u'Arial', u'Liberation Sans', u'Bitstream Vera Sans', u'sans-serif'],
'grid.color' : 'white',
'grid.linestyle' : u'-',
'image.cmap' : u'Greys',
'legend.frameon' : False,
'legend.numpoints' : 1,
'legend.scatterpoints': 1,
'lines.solid_capstyle': u'round',
'text.color' : '.15',
'xtick.color' : '.15',
'xtick.direction' : u'out',
'xtick.major.size' : 0.0,
'xtick.minor.size' : 0.0,
'ytick.color' : '.15',
'ytick.direction' : u'out',
'ytick.major.size' : 0.0,
'ytick.minor.size' : 0.0}
```

更改任何参数的值都会改变图表样式。

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip=1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set_style("darkgrid", {'axes.axisbelow': False})
sinplot()
sb.despine()
plt.show()
```

Out [413]:

![](img/image00122.jpeg)*图 8.5 覆盖元素*

### 8.5.4 缩放图表元素

我们还可以控制图表元素，并使用 `set_context()` 函数控制图表的比例。我们有四个基于相对大小的预设上下文模板，上下文命名如下：

• Paper

• Notebook

• Talk

• Poster

默认情况下，上下文设置为 notebook；并在上面的图表中使用。

```python
import numpy as np
from matplotlib import pyplot as plt

def sinplot(flip = 1):
    x = np.linspace(0, 14, 100)
    for i in range(1, 5):
        plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set_style("darkgrid", {'axes.axisbelow': False})
sinplot()
sb.despine()
plt.show()
```

Out [414]:

![](img/image00123.jpeg)*图 8.6 缩放图表元素*

与上面的图表相比，实际图表的输出尺寸更大。

## 8.6 直方图

直方图通过沿数据范围形成分箱，然后绘制条形图来显示落入每个分箱的观测数量，从而表示数据分布。

Seaborn 自带一些数据集，我们在前面的章节中已经使用过一些数据集。我们已经学习了如何加载数据集以及如何查找可用数据集的列表。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.distplot(df['petal_length'], kde = False)
plt.show()
```

Out [415]:

![](img/image00124.jpeg)*图 8.7 直方图*

## 8.7 核密度估计




核密度估计（KDE）是一种估计连续随机变量概率密度函数的方法。它用于非参数分析。

在`distplot`中将`hist`标志设置为`False`将生成核密度估计图。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.distplot(df['petal_length'], hist=False)
plt.show()
```

![](img/image00125.jpeg)*图 8.8 核密度估计*

`distplot()`用于可视化数据集的参数分布。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.distplot(df['petal_length'])
plt.show()
```

![](img/image00126.jpeg)*图 5*

二元分布用于确定两个变量之间的关系。这主要涉及两个变量之间的关系以及一个变量相对于另一个变量的行为方式。

在 seaborn 中分析二元分布的最佳方式是使用`jointplot()`函数。`jointplot`创建一个多面板图形，该图形投影两个变量之间的二元关系，并在单独的坐标轴上显示每个变量的单变量分布。

### 8.7.3 散点图

散点图是可视化分布最便捷的方式，其中每个观测值通过`x`和`y`轴在二维图中表示。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.jointplot(x='petal_length', y='petal_width', data=df)
plt.show()
```

![](img/image00127.jpeg)*图 8.9 拟合参数分布*

上图显示了鸢尾花数据中`petal_length`和`petal_width`之间的关系。图中的趋势表明，所研究的变量之间存在正相关关系。

### 8.7.4 六边形分箱图

六边形分箱用于二元数据分析，当数据密度稀疏时，即当数据非常分散且难以通过散点图分析时。一个名为`kind`的附加参数和值`'hex'`绘制`hexbin plot`。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.jointplot(x='petal_length', y='petal_width', data=df, kind='hex')
plt.show()
```

![](img/image00128.jpeg)

### 8.8 六边形分箱图

核密度估计是一种估计变量分布的非参数方法。在 seaborn 中，我们可以使用`jointplot()`绘制 kde 图。

将值`'kde'`传递给参数`kind`以绘制核密度图。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.jointplot(x='petal_length', y='petal_width', data=df, kind='hex')
plt.show()
```

![](img/image00129.jpeg)

### 8.9 绘制分类图

在上一节中，我们学习了散点图、六边形分箱图和 kde 图，这些图用于分析所研究的连续变量。当所研究的变量是分类变量时，这些图不适用。

当所研究的一个或两个变量是分类变量时，我们使用`striplot()`、`swarmplot()`等图。Seaborn 提供了相应的接口。

#### 8.9.1 stripplot()

在本节中，我们将学习分类散点图。

当所研究的变量之一是分类变量时，使用`stripplot()`。它沿任一轴按排序顺序表示数据。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.stripplot(x="species", y="petal_length", data=df)
plt.show()
```

![](img/image00130.jpeg)*图 8.12 stripplot*

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.stripplot(x="species", y="petal_length", data=df, jitter=True)
plt.show()
```

![](img/image00131.jpeg)*图 8.13 stripplot*

现在，可以轻松看到点的分布。

#### 8.9.2 swarmplot()

另一个可以作为`'Jitter'`替代选项的函数是`swarmplot()`。此函数将散点图的每个点定位在分类轴上，从而避免点重叠。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('iris')
sb.swarmplot(x="species", y="petal_length", data=df)
plt.show()
```

![](img/image00132.jpeg)*图 8.14 swarmplot*

### 8.10 统计估计

通常，我们处理的是整个数据分布的估计。但当涉及到中心趋势估计时，我们需要一种特定的方法来总结分布。均值和中位数是估计分布中心趋势非常常用的技术。在我们之前章节学习的所有图中，我们对整个分布进行了可视化。现在，让我们讨论一下可以用来估计分布中心趋势的图。

#### 8.10.1 条形图

`barplot()`显示分类变量和连续变量之间的关系。数据以矩形条表示，其中条的长度代表该类别中数据的比例。

条形图表示中心趋势的估计。让我们使用`'titanic'`数据集来学习条形图。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('titanic')
sb.barplot(x="sex", y="survived", hue="class", data=df)
plt.show()
```

![](img/image00133.jpeg)*图 8.15 条形图*

在上面的例子中，我们可以看到每个类别中男性和女性的平均幸存人数。从图中我们可以理解，幸存的女性人数多于男性。在男性和女性中，幸存人数更多的是来自一等舱。`barplot`的一个特殊情况是显示每个类别中的观测数量，而不是计算第二个变量的统计量。为此，我们使用`countplot()`。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('titanic')
sb.countplot(x="class", data=df, palette="Blues")
plt.show()
```

![](img/image00134.jpeg)*图 8.16 条形图 2*

图显示，三等舱的乘客数量高于一等舱和二等舱。

### 8.10 点图

点图的作用与条形图相同，但风格不同。估计值不是由完整的条表示，而是由另一轴上特定高度的点表示。

```python
import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb.load_dataset('titanic')
sb.pointplot(x="sex", y="survived", hue="class", data=df)
plt.show()
```

![](img/image00135.jpeg)*图 8.17 点图*

---

# 结论

我们已经涵盖了一些数据科学家角色所需的重要模块。希望您喜欢阅读并实践了本书中介绍的示例。

到现在，您应该能够：

1. 熟练使用`SciPy`模块为您的项目应用合适的数学函数
2. 能够轻松使用`Matplotlib`和`Seaborn`创建可视化
3. 理解`Scikit-learn`模块的范围以及如何使用它来构建机器学习模型
4. 熟悉使用`Scrapy`和`BeautifulSoup`进行高级网络爬虫和数据抓取技术
5. 能够通过`Requests`模块发出不同类型的 API 请求。
