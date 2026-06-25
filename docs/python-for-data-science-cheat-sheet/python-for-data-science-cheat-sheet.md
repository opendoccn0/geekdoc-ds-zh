# Python 数据科学速查表




## Python 基础

在 www.datacamp.com 上交互式学习更多 Python 数据科学知识

### 变量与数据类型

#### 变量赋值

```
>>> x=5
>>> x
5
```

#### 使用变量进行计算

| 代码 | 描述 |
|---|---|
| `>>> x+2` | 两个变量求和 |
| `>>> x-2` | 两个变量相减 |
| `>>> x*2` | 两个变量相乘 |
| `>>> x**2` | 变量的幂运算 |
| `>>> x%2` | 变量的余数 |
| `>>> x/float(2)` | 变量的除法 |

#### 类型与类型转换

| 函数 | 示例 | 描述 |
|---|---|---|
| `str()` | `'5', '3.45', 'True'` | 变量转为字符串 |
| `int()` | `5, 3, 1` | 变量转为整数 |
| `float()` | `5.0, 1.0` | 变量转为浮点数 |
| `bool()` | `True, True, True` | 变量转为布尔值 |

#### 寻求帮助

```
>>> help(str)
```

### 字符串

```
>>> my_string = 'thisStringIsAwesome'
>>> my_string
'thisStringIsAwesome'
```

#### 字符串操作

```
>>> my_string * 2
'thisStringIsAwesomethisStringIsAwesome'
>>> my_string + 'Innit'
'thisStringIsAwesomeInnit'
>>> 'm' in my_string
True
```

### 列表

```
>>> a = 'is'
>>> b = 'nice'
>>> my_list = ['my', 'list', a, b]
>>> my_list2 = [[4,5,6,7], [3,4,5,6]]
```

#### 选择列表元素

| 操作 | 代码 | 描述 |
|---|---|---|
| **子集** | `>>> my_list[1]` | 选择索引为1的项 |
| | `>>> my_list[-3]` | 选择倒数第3项 |
| **切片** | `>>> my_list[1:3]` | 选择索引为1和2的项 |
| | `>>> my_list[1:]` | 选择索引0之后的项 |
| | `>>> my_list[:3]` | 选择索引3之前的项 |
| | `>>> my_list[:]` | 复制 my_list |
| **列表的子集列表** | `>>> my_list2[1][0]` | `my_list[list][itemOfList]` |
| | `>>> my_list2[1][:2]` | |

#### 列表操作

```
>>> my_list + my_list
['my', 'list', 'is', 'nice', 'my', 'list', 'is', 'nice']
>>> my_list * 2
['my', 'list', 'is', 'nice', 'my', 'list', 'is', 'nice']
>>> my_list2 > 4
True
```

#### 列表方法

| 代码 | 描述 |
|---|---|
| `>>> my_list.index(a)` | 获取项的索引 |
| `>>> my_list.count(a)` | 计数项 |
| `>>> my_list.append('!')` | 一次追加一个项 |
| `>>> my_list.remove('!')` | 移除一个项 |
| `>>> del(my_list[0:1])` | 移除一个项 |
| `>>> my_list.reverse()` | 反转列表 |
| `>>> my_list.extend('!')` | 追加一个项 |
| `>>> my_list.pop(-1)` | 移除一个项 |
| `>>> my_list.insert(0, '!')` | 插入一个项 |
| `>>> my_list.sort()` | 对列表排序 |

#### 字符串操作

```
>>> my_string[3]
>>> my_string[4:9]
```

#### 字符串方法

| 代码 | 描述 |
|---|---|
| `>>> my_string.upper()` | 字符串转为大写 |
| `>>> my_string.lower()` | 字符串转为小写 |
| `>>> my_string.count('w')` | 计数字符串元素 |
| `>>> my_string.replace('e', 'i')` | 替换字符串元素 |
| `>>> my_string.strip()` | 去除空白字符 |

### 库

导入库

```
>>> import numpy
>>> import numpy as np
```

选择性导入

```
>>> from math import pi
```

数据分析

机器学习

科学计算

二维绘图

### 安装 Python

领先的开源数据科学平台，由 Python 驱动

Anaconda 附带的免费 IDE

创建和共享包含实时代码、可视化、文本等的文档...

### Numpy 数组

```
>>> my_list = [1, 2, 3, 4]
>>> my_array = np.array(my_list)
>>> my_2darray = np.array([[1,2,3],[4,5,6]])
```

#### 选择 Numpy 数组元素

| 操作 | 代码 | 描述 |
|---|---|---|
| **子集** | `>>> my_array[1]` | 选择索引为1的项 |
| **切片** | `>>> my_array[0:2]` | 选择索引为0和1的项 |
| **二维 Numpy 数组子集** | `>>> my_2darray[:,0]` | `my_2darray[行, 列]` |

#### Numpy 数组操作

```
>>> my_array > 3
array([False, False, False,  True], dtype=bool)
>>> my_array * 2
array([2, 4, 6, 8])
>>> my_array + np.array([5, 6, 7, 8])
array([6, 8, 10, 12])
```

#### Numpy 数组函数

| 代码 | 描述 |
|---|---|
| `>>> my_array.shape` | 获取数组的维度 |
| `>>> np.append(other_array)` | 向数组追加项 |
| `>>> np.insert(my_array, 1, 5)` | 在数组中插入项 |
| `>>> np.delete(my_array, [1])` | 删除数组中的项 |
| `>>> np.mean(my_array)` | 数组的平均值 |
| `>>> np.median(my_array)` | 数组的中位数 |
| `>>> my_array.corrcoef()` | 相关系数 |
| `>>> np.std(my_array)` | 标准差 |

DataCamp

交互式学习 Python 数据科学

### Jupyter Notebook

在 www.DataCamp.com 上交互式学习更多 Python 数据科学知识

#### 保存/加载笔记本

- 创建新笔记本
- 复制当前笔记本
- 保存当前笔记本并记录检查点
- 打印笔记本的预览
- 关闭笔记本并停止运行任何脚本
- 打开现有笔记本
- 重命名笔记本
- 将笔记本恢复到之前的检查点
- 将笔记本下载为
  - IPython notebook
  - Python
  - HTML
  - Markdown
  - reST
  - LaTeX
  - PDF

#### 编写代码和文本

代码和文本由三种基本单元格类型封装：Markdown 单元格、代码单元格和原始 NBConvert 单元格。

#### 编辑单元格

- 将当前选中的单元格剪切到剪贴板
- 将剪贴板中的单元格粘贴到当前单元格上方
- 将剪贴板中的单元格粘贴到当前单元格顶部
- 撤销“删除单元格”操作
- 将当前单元格与上方单元格合并
- 将当前单元格上移
- 调整当前笔记本的底层元数据
- 移除单元格附件
- 粘贴当前单元格的附件
- 将剪贴板中的单元格复制到当前光标位置
- 将剪贴板中的单元格粘贴到当前单元格下方
- 删除当前单元格
- 从当前光标位置拆分单元格
- 将当前单元格与下方单元格合并
- 将当前单元格下移
- 在选中的单元格中查找和替换
- 复制当前单元格的附件
- 在选中的单元格中插入图像

#### 插入单元格

- 在当前单元格上方添加新单元格
- 在当前单元格下方添加新单元格

#### 使用不同的编程语言

内核提供与前端界面（如笔记本）的计算和通信。主要有三种内核：
- IPython
- IRkernel
- IJulia

安装 Jupyter Notebook 将自动安装 IPython 内核。

- 重启内核
- 重启内核并运行所有单元格
- 重启内核并运行所有单元格
- 中断内核
- 中断内核并清除所有输出
- 重新连接到远程笔记本
- 运行其他已安装的内核

#### 命令模式：

#### 编辑模式：

#### 执行单元格

- 运行选中的单元格
- 运行当前单元格及其下方单元格，并在上方创建一个新单元格
- 运行当前单元格上方的所有单元格
- 更改当前单元格的单元格类型
- 切换、切换滚动并清除所有输出
- 运行当前单元格及其下方单元格，并在下方创建一个新单元格
- 运行所有单元格
- 运行当前单元格下方的所有单元格
- 切换、切换滚动并清除当前输出

#### 查看单元格

- 切换显示 Jupyter 徽标和文件名
- 切换单元格中的行号
- 切换显示工具栏
- 切换显示单元格操作图标：
  - 无
  - 编辑元数据
  - 原始单元格格式
  - 幻灯片
  - 附件
  - 标签

#### 小部件

笔记本小部件提供了可视化和控制数据变化的能力，通常表现为滑块、文本框等控件。

你可以使用它们为笔记本构建交互式 GUI，或在 Python 和 JavaScript 之间同步有状态和无状态信息。

- 下载所有使用中的小部件模型的序列化状态
- 保存带有交互式小部件的笔记本
- 嵌入当前小部件

1. 保存并检查点
2. 在下方插入单元格
3. 剪切单元格
4. 复制单元格
5. 在下方粘贴单元格
6. 将单元格上移
7. 将单元格下移
8. 运行当前单元格
9. 中断内核
10. 重启内核
11. 显示特性
12. 打开命令面板
13. 当前内核
14. 内核状态
15. 从笔记本服务器注销

#### 寻求帮助

- 浏览 UI 导览
- 编辑内置键盘快捷键
- 笔记本中可用的 Markdown 描述
- Python 帮助主题
- NumPy 帮助主题
- Matplotlib 帮助主题
- Pandas 帮助主题
- 内置键盘快捷键列表
- 笔记本帮助主题
- 关于非官方 Jupyter Notebook 扩展的信息
- IPython 帮助主题
- SciPy 帮助主题
- SymPy 帮助主题
- 关于 Jupyter Notebook

DataCamp
交互式学习 Python 数据科学

#### NumPy 基础

在 www.DataCamp.com 上交互式学习 Python 数据科学

## NumPy

NumPy 库是 Python 科学计算的核心库。它提供了一个高性能的多维数组对象，以及用于处理这些数组的工具。

使用以下导入约定：
```python
>>> import numpy as np
```

### NumPy 数组

![](img/ae2912287c8b9e6562fbc36303af9320_2_0.png)

#### 创建数组

```python
>>> a = np.array([1,2,3])
>>> b = np.array([(1.5,2,3), (4,5,6)], dtype = float)
>>> c = np.array([[(1.5,2,3), (4,5,6)], [(3,2,1), (4,5,6)]],
    dtype = float)
```

#### 初始占位符

```python
>>> np.zeros((3,4))
>>> np.ones((2,3,4),dtype=np.int16)
>>> d = np.arange(10,25,5)
>>> np.linspace(0,2,9)
>>> e = np.full((2,2),7)
>>> f = np.eye(2)
>>> np.random.random((2,2))
>>> np.empty((3,2))
```

### 输入/输出

##### 保存与加载到磁盘

```python
>>> np.save('my_array', a)
>>> np.savez('array.npz', a, b)
>>> np.load('my_array.npy')
```

##### 保存与加载文本文件

```python
>>> np.loadtxt("myfile.txt")
>>> np.genfromtxt("my_file.csv", delimiter=',')
>>> np.savetxt("myarray.txt", a, delimiter=" ")
```

#### 数据类型

```python
>>> np.int64
>>> np.float32
>>> np.complex
>>> np.bool
>>> np.object
>>> np.string_
>>> np.unicode_
```

#### 检查你的数组

```python
>>> a.shape
>>> len(a)
>>> b.ndim
>>> e.size
>>> b.dtype
>>> b.dtype.name
>>> b.astype(int)
```

#### 寻求帮助

```python
>>> np.info(np.ndarray.dtype)
```

#### 数组数学

##### 算术运算

```python
>>> g = a - b
>>> np.subtract(a,b)
>>> b + a
>>> np.add(b,a)
>>> a / b
>>> np.divide(a,b)
>>> a * b
>>> np.multiply(a,b)
>>> np.exp(b)
>>> np.sqrt(b)
>>> np.sin(a)
>>> np.cos(b)
>>> np.log(a)
>>> e.dot(f)
```

##### 比较

```python
>>> a == b
>>> a < 2
>>> np.array_equal(a, b)
```

##### 聚合函数

```python
>>> a.sum()
>>> a.min()
>>> b.max(axis=0)
>>> b.cumsum(axis=1)
>>> a.mean()
>>> b.median()
>>> a.corrcoef()
>>> np.std(b)
```

#### 复制数组

```python
>>> h = a.view()
>>> np.copy(a)
>>> h = a.copy()
```

#### 数组排序

```python
>>> a.sort()
>>> c.sort(axis=0)
```

#### 子集、切片、索引

##### 子集

```python
>>> a[2]
>>> b[1,2]
6.0
```

##### 切片

```python
>>> a[0:2]
>>> b[0:2,1]
>>> b[:1]
>>> c[1,...]
>>> a[ : :-1]
```

##### 布尔索引

```python
>>> a[a<2]
```

##### 花式索引

```python
>>> b[1, 0, 1, 0], [0, 1, 2, 0]
>>> b[1, 0, 1, 0][:, [0,1,2,0]]
```

#### 数组操作

##### 转置数组

```python
>>> i = np.transpose(b)
>>> i.T
```

##### 改变数组形状

```python
>>> b.ravel()
>>> g.reshape(3,-2)
```

##### 添加/删除元素

```python
>>> h.resize((2,6))
>>> np.append(h,g)
>>> np.insert(a, 1, 5)
>>> np.delete(a,[1])
```

##### 合并数组

```python
>>> np.concatenate((a,d),axis=0)
>>> np.vstack((a,b))
>>> np.r_[e,f]
>>> np.hstack((e,f))
>>> np.column_stack((a,d))
>>> np.c_[a,d]
```

##### 分割数组

```python
>>> np.hsplit(a,3)
>>> np.vsplit(c,2)
```

DataCamp
交互式学习 Python 数据科学

##### SciPy - 线性代数

在 www.datacamp.com 上交互式学习更多 Python 数据科学

## SciPy

SciPy 库是科学计算的核心包之一，它提供了基于 Python NumPy 扩展构建的数学算法和便捷函数。

### 与 NumPy 交互

```python
>>> import numpy as np
>>> a = np.array([1,2,3])
>>> b = np.array([(1+5j,2j,3j), (4j,5j,6j)])
>>> c = np.array([[(1.5,2,3), (4,5,6)], [(3,2,1), (4,5,6)]])
```

### 索引技巧

```python
>>> np.mgrid[0:5,0:5]
>>> np.ogrid[0:2,0:2]
>>> np.r_[[3,[0]*5,-1:1:10j]
>>> np.c_[b,c]
```

- 创建密集网格
- 创建开放网格
- 垂直堆叠数组（按行）
- 创建按列堆叠的数组

### 形状操作

```python
>>> np.transpose(b)
>>> b.flatten()
>>> np.hstack((b,c))
>>> np.vstack((a,b))
>>> np.hsplit(c,2)
>>> np.vsplit(d,2)
```

- 置换数组维度
- 展平数组
- 水平堆叠数组（按列）
- 垂直堆叠数组（按行）
- 在第2个索引处水平分割数组
- 在第2个索引处垂直分割数组

### 多项式

```python
>>> from numpy import poly1d
>>> p = poly1d([3,4,5])
```

- 创建多项式对象

### 向量化函数

```python
>>> def myfunc(a):
...     if a < 0:
...         return a*2
...     else:
...         return a/2
>>> np.vectorize(myfunc)
```

- 向量化函数

### 类型处理

```python
>>> np.real(c)
>>> np.imag(c)
>>> np.real_if_close(c,tol=1000)
>>> np.cast['f'](np.pi)
```

- 返回数组元素的实部
- 返回数组元素的虚部
- 如果复数部分接近0，则返回实数数组
- 将对象转换为指定数据类型

### 其他有用函数

```python
>>> np.angle(b,deg=True)
>>> g = np.linspace(0,np.pi,num=5)
>>> g [3:] += np.pi
>>> np.unwrap(g)
>>> np.logspace(0,10,3)
>>> np.select([c<4],[c*2])
>>> misc.factorial(a)
>>> misc.comb(10,3,exact=True)
>>> misc.central_diff_weights(3)
>>> misc.derivative(myfunc,1.0)
```

- 返回复数参数的角度
- 创建均匀间隔值的数组（样本数量）
- 展开角度
- 创建均匀间隔值的数组（对数尺度）
- 根据条件从数组列表中返回值
- 阶乘
- 组合 N 个元素中取 k 个
- N点中心导数的权重
- 求函数在某点的 n 阶导数

### 线性代数

你将使用 linalg 和 sparse 模块。注意 scipy.linalg 包含并扩展了 numpy.linalg。

```python
>>> from scipy import linalg, sparse
```

#### 创建矩阵

```python
>>> A = np.matrix(np.random.random((2,2)))
>>> B = np.asmatrix(b)
>>> C = np.mat(np.random.random((10,5)))
>>> D = np.mat([[3,4], [5,6]])
```

#### 基本矩阵例程

##### 逆矩阵

```python
>>> A.I
>>> linalg.inv(A)
>>> A.T
>>> A.H
>>> np.trace(A)
```

- 逆矩阵
- 逆矩阵
- 转置矩阵
- 共轭转置
- 迹

##### 范数

```python
>>> linalg.norm(A)
>>> linalg.norm(A,1)
>>> linalg.norm(A,np.inf)
```

- Frobenius 范数
- L1 范数（最大列和）
- L 无穷范数（最大行和）

##### 秩

```python
>>> np.linalg.matrix_rank(C)
```

- 矩阵秩

##### 行列式

```python
>>> linalg.det(A)
```

- 行列式

##### 求解线性问题

```python
>>> linalg.solve(A,b)
>>> E = np.mat(a).T
>>> linalg.lstsq(D,E)
```

- 密集矩阵求解器
- 密集矩阵求解器
- 线性矩阵方程的最小二乘解

##### 广义逆

```python
>>> linalg.pinv(C)
>>> linalg.pinv2(C)
```

- 计算矩阵的伪逆（最小二乘求解器）
- 计算矩阵的伪逆（SVD）

#### 创建稀疏矩阵

```python
>>> F = np.eye(3, k=1)
>>> G = np.mat(np.identity(2))
>>> C[C > 0.5] = 0
>>> H = sparse.csr_matrix(C)
>>> I = sparse.csc_matrix(D)
>>> J = sparse.dok_matrix(A)
>>> E.todense()
>>> sparse.isspmatrix_csc(A)
```

- 创建 2x2 单位矩阵
- 创建 2x2 单位矩阵
- 压缩稀疏行矩阵
- 压缩稀疏列矩阵
- 键字典矩阵
- 稀疏矩阵转为完整矩阵
- 识别稀疏矩阵

#### 稀疏矩阵例程

##### 逆矩阵

```python
>>> sparse.linalg.inv(I)
```

- 逆矩阵

##### 范数

```python
>>> sparse.linalg.norm(I)
```

- 范数

##### 求解线性问题

```python
>>> sparse.linalg.spsolve(H,I)
```

- 稀疏矩阵求解器

#### 稀疏矩阵函数

```python
>>> sparse.linalg.expm(I)
```

- 稀疏矩阵指数

#### 寻求帮助

```python
>>> help(scipy.linalg.diagsvd)
>>> np.info(np.matrix)
```

#### 矩阵函数

##### 加法

```python
>>> np.add(A,D)
```

- 加法

##### 减法

```python
>>> np.subtract(A,D)
```

- 减法

##### 除法

```python
>>> np.divide(A,D)
```

- 除法

##### 乘法

```python
>>> np.multiply(D,A)
>>> np.dot(A,D)
>>> np.vdot(A,D)
>>> np.inner(A,D)
>>> np.outer(A,D)
>>> np.tensordot(A,D)
>>> np.kron(A,D)
```

- 乘法
- 点积
- 向量点积
- 内积
- 外积
- 张量点积
- Kronecker 积

##### 指数函数

```python
>>> linalg.expm(A)
>>> linalg.expm2(A)
>>> linalg.expm3(D)
```

- 矩阵指数
- 矩阵指数（泰勒级数）
- 矩阵指数（特征值分解）

##### 对数函数

```python
>>> linalg.logm(A)
```

- 矩阵对数

##### 三角函数

```python
>>> linalg.sinm(D)
>>> linalg.cosm(D)
>>> linalg.tanm(A)
```

- 矩阵正弦
- 矩阵余弦
- 矩阵正切

##### 双曲三角函数

```python
>>> linalg.sinhm(D)
>>> linalg.coshm(D)
>>> linalg.tanhm(A)
```

- 双曲矩阵正弦
- 双曲矩阵余弦
- 双曲矩阵正切

##### 矩阵符号函数

```python
>>> np.signm(A)
```

- 矩阵符号函数

##### 矩阵平方根

```python
>>> linalg.sqrtm(A)
```

- 矩阵平方根

##### 任意函数

```python
>>> linalg.funm(A, lambda x: x*x)
```

- 计算矩阵函数

#### 分解

##### 特征值和特征向量

```python
>>> la, v = linalg.eig(A)
>>> l1, l2 = la
>>> v[:,0]
>>> v[:,1]
>>> linalg.eigvals(A)
```

- 求解方阵的普通或广义特征值问题
- 解包特征值
- 第一个特征向量
- 第二个特征向量
- 解包特征值

##### 奇异值分解

```python
>>> U,s,Vh = linalg.svd(B)
>>> M,N = B.shape
>>> Sig = linalg.diagsvd(s,M,N)
```

- 奇异值分解 (SVD)
- 在 SVD 中构造 sigma 矩阵

##### LU 分解

```python
>>> P,L,U = linalg.lu(C)
```

- LU 分解

##### 稀疏矩阵分解

```python
>>> la, v = sparse.linalg.eigs(F,1)
>>> sparse.linalg.svds(H, 2)
```

- 特征值和特征向量
- SVD

DataCamp
交互式学习 Python 数据科学

### Pandas 基础

在 www.DataCamp.com 上交互式学习 Python 数据科学

![](img/ae2912287c8b9e6562fbc36303af9320_4_0.png)

## Pandas

Pandas 库建立在 NumPy 之上，为 Python 编程语言提供了易于使用的数据结构和数据分析工具。

使用以下导入约定：
```python
>>> import pandas as pd
```

### Pandas 数据结构

#### Series

一种能够容纳任何数据类型的一维带标签数组

![](img/ae2912287c8b9e6562fbc36303af9320_4_1.png)

```python
>>> s = pd.Series([3, -5, 7, 4], index=['a', 'b', 'c', 'd'])
```

#### DataFrame

一种二维带标签的数据结构，其列可能包含不同类型的数据

![](img/ae2912287c8b9e6562fbc36303af9320_4_2.png)

```python
>>> data = {'Country': ['Belgium', 'India', 'Brazil'],
           'Capital': ['Brussels', 'New Delhi', 'Brasilia'],
           'Population': [11190846, 1303171035, 207847528]}

>>> df = pd.DataFrame(data,
                      columns=['Country', 'Capital', 'Population'])
```

### 输入/输出

#### 读写 CSV 文件

```python
>>> pd.read_csv('file.csv', header=None, nrows=5)
>>> df.to_csv('myDataFrame.csv')
```

#### 读写 Excel 文件

```python
>>> pd.read_excel('file.xlsx')
>>> pd.to_excel('dir/myDataFrame.xlsx', sheet_name='Sheet1')

#### 从同一文件读取多个工作表
>>> xlsx = pd.ExcelFile('file.xls')
>>> df = pd.read_excel(xlsx, 'Sheet1')
```

### 获取帮助

```python
>>> help(pd.Series.loc)
```

### 选择

另请参阅 NumPy 数组

#### 获取

```python
>>> s['b']
-5

>>> df[1:]
  Country  Capital  Population
1   India  New Delhi  1303171035
2  Brazil  Brasilia  207847528
```

- 获取单个元素
- 获取 DataFrame 的子集

#### 选择、布尔索引与设置

##### 按位置

```python
>>> df.iloc[[0],[0]]
'Belgium'

>>> df.iat[[0],[0]]
'Belgium'
```

- 按行和列选择单个值

##### 按标签

```python
>>> df.loc[[0], ['Country']]
'Belgium'

>>> df.at[[0], ['Country']]
'Belgium'
```

- 按行和列标签选择单个值

##### 按标签/位置

```python
>>> df.ix[2]
Country      Brazil
Capital    Brasilia
Population  207847528

>>> df.ix[:,'Capital']
0    Brussels
1    New Delhi
2    Brasilia

>>> df.ix[1,'Capital']
'New Delhi'
```

- 选择单行或行子集
- 选择单列或列子集
- 选择行和列

##### 布尔索引

```python
>>> s[~(s > 1)]
>>> s[(s < -1) | (s > 2)]
>>> df[df['Population']>1200000000]
```

- Series s 中值不大于 1 的元素
- s 中值小于 -1 或大于 2 的元素
- 使用过滤器调整 DataFrame

##### 设置

```python
>>> s['a'] = 6
```

- 将 Series s 的索引 a 设置为 6

#### 读写 SQL 查询或数据库表

```python
>>> from sqlalchemy import create_engine
>>> engine = create_engine('sqlite:///:memory:')
>>> pd.read_sql("SELECT * FROM my_table;", engine)
>>> pd.read_sql_table('my_table', engine)
>>> pd.read_sql_query("SELECT * FROM my_table;", engine)

# read_sql() 是 read_sql_table() 和
# read_sql_query() 的便捷封装

>>> pd.to_sql('myDf', engine)
```

### 删除

```python
>>> s.drop(['a', 'c'])
>>> df.drop('Country', axis=1)
```

- 从行中删除值 (axis=0)
- 从列中删除值 (axis=1)

### 排序与排名

```python
>>> df.sort_index()
>>> df.sort_values(by='Country')
>>> df.rank()
```

- 沿轴按标签排序
- 沿轴按值排序
- 为条目分配排名

### 获取 Series/DataFrame 信息

#### 基本信息

```python
>>> df.shape
>>> df.index
>>> df.columns
>>> df.info()
>>> df.count()
```

- (行数, 列数)
- 描述索引
- 描述 DataFrame 列
- DataFrame 信息
- 非 NA 值的数量

#### 摘要

```python
>>> df.sum()
>>> df.cumsum()
>>> df.min()/df.max()
>>> df.idxmin()/df.idxmax()
>>> df.describe()
>>> df.mean()
>>> df.median()
```

- 值的总和
- 值的累积和
- 最小值/最大值
- 最小值/最大值索引值
- 摘要统计
- 值的平均值
- 值的中位数

### 应用函数

```python
>>> f = lambda x: x*2
>>> df.apply(f)
>>> df.applymap(f)
```

- 应用函数
- 逐元素应用函数

### 数据对齐

#### 内部数据对齐

在未重叠的索引中引入 NA 值：

```python
>>> s3 = pd.Series([7, -2, 3], index=['a', 'c', 'd'])
>>> s + s3
a    10.0
b     NaN
c     5.0
d     7.0
```

#### 使用填充方法进行算术运算

你也可以借助填充方法自行进行内部数据对齐：

```python
>>> s.add(s3, fill_value=0)
a    10.0
b    -5.0
c     5.0
d     7.0

>>> s.sub(s3, fill_value=2)
>>> s.div(s3, fill_value=4)
>>> s.mul(s3, fill_value=3)
```

DataCamp
在 www.DataCamp.com 上交互式学习 Python 数据科学


在 www.DataCamp.com 上交互式学习 Python 数据科学

## Scikit-learn

Scikit-learn 是一个开源 Python 库，它使用统一的接口实现了一系列机器学习、预处理、交叉验证和可视化算法。

### 基本示例

```python
>>> from sklearn import neighbors, datasets, preprocessing
>>> from sklearn.model_selection import train_test_split
>>> from sklearn.metrics import accuracy_score
>>> iris = datasets.load_iris()
>>> X, y = iris.data[:, :2], iris.target
>>> X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=33)
>>> scaler = preprocessing.StandardScaler().fit(X_train)
>>> X_train = scaler.transform(X_train)
>>> X_test = scaler.transform(X_test)
>>> knn = neighbors.KNeighborsClassifier(n_neighbors=5)
>>> knn.fit(X_train, y_train)
>>> y_pred = knn.predict(X_test)
>>> accuracy_score(y_test, y_pred)
```

### 加载数据

你的数据需要是数值型的，并存储为 NumPy 数组或 SciPy 稀疏矩阵。其他可转换为数值数组的类型，如 Pandas DataFrame，也是可以接受的。

```python
>>> import numpy as np
>>> X = np.random.random((10,5))
>>> y = np.array(['M','M','F','F','M','F','M','M','F','F','F'])
>>> X[X < 0.7] = 0
```

### 训练集与测试集

```python
>>> from sklearn.model_selection import train_test_split
>>> X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=0)
```

### 数据预处理

#### 标准化

```python
>>> from sklearn.preprocessing import StandardScaler
>>> scaler = StandardScaler().fit(X_train)
>>> standardized_X = scaler.transform(X_train)
>>> standardized_X_test = scaler.transform(X_test)
```

#### 归一化

```python
>>> from sklearn.preprocessing import Normalizer
>>> scaler = Normalizer().fit(X_train)
>>> normalized_X = scaler.transform(X_train)
>>> normalized_X_test = scaler.transform(X_test)
```

#### 二值化

```python
>>> from sklearn.preprocessing import Binarizer
>>> binarizer = Binarizer(threshold=0.0).fit(X)
>>> binary_X = binarizer.transform(X)
```

### 创建你的模型

#### 监督学习估计器

##### 线性回归

```python
>>> from sklearn.linear_model import LinearRegression
>>> lr = LinearRegression(normalize=True)
```

##### 支持向量机 (SVM)

```python
>>> from sklearn.svm import SVC
>>> svc = SVC(kernel='linear')
```

##### 朴素贝叶斯

```python
>>> from sklearn.naive_bayes import GaussianNB
>>> gnb = GaussianNB()
```

##### KNN

```python
>>> from sklearn import neighbors
>>> knn = neighbors.KNeighborsClassifier(n_neighbors=5)
```

#### 无监督学习估计器

##### 主成分分析 (PCA)

```python
>>> from sklearn.decomposition import PCA
>>> pca = PCA(n_components=0.95)
```

##### K 均值

```python
>>> from sklearn.cluster import KMeans
>>> k_means = KMeans(n_clusters=3, random_state=0)
```

### 模型拟合

#### 监督学习

```python
>>> lr.fit(X, y)
>>> knn.fit(X_train, y_train)
>>> svc.fit(X_train, y_train)
```

#### 无监督学习

```python
>>> k_means.fit(X_train)
>>> pca_model = pca.fit_transform(X_train)
```

### 预测

#### 监督学习估计器

```python
>>> y_pred = svc.predict(np.random.random((2,5)))
>>> y_pred = lr.predict(X_test)
>>> y_pred = knn.predict_proba(X_test)
```

#### 无监督学习估计器

```python
>>> y_pred = k_means.predict(X_test)
```

### 编码分类特征

```python
>>> from sklearn.preprocessing import LabelEncoder
>>> enc = LabelEncoder()
>>> y = enc.fit_transform(y)
```

### 填充缺失值

```python
>>> from sklearn.preprocessing import Imputer
>>> imp = Imputer(missing_values=0, strategy='mean', axis=0)
>>> imp.fit_transform(X_train)
```

### 生成多项式特征

```python
>>> from sklearn.preprocessing import PolynomialFeatures
>>> poly = PolynomialFeatures(5)
>>> poly.fit_transform(X)
```

### 评估模型性能

#### 分类指标

##### 准确率分数

```python
>>> knn.score(X_test, y_test)
>>> from sklearn.metrics import accuracy_score
>>> accuracy_score(y_test, y_pred)
```

##### 分类报告

```python
>>> from sklearn.metrics import classification_report
>>> print(classification_report(y_test, y_pred))
```

##### 混淆矩阵

```python
>>> from sklearn.metrics import confusion_matrix
>>> print(confusion_matrix(y_test, y_pred))
```

#### 回归指标

##### 平均绝对误差

```python
>>> from sklearn.metrics import mean_absolute_error
>>> y_true = [3, -0.5, 2]
>>> mean_absolute_error(y_true, y_pred)
```

##### 均方误差

```python
>>> from sklearn.metrics import mean_squared_error
>>> mean_squared_error(y_test, y_pred)
```

##### R² 分数

```python
>>> from sklearn.metrics import r2_score
>>> r2_score(y_true, y_pred)
```

#### 聚类指标

##### 调整兰德指数

```python
>>> from sklearn.metrics import adjusted_rand_score
>>> adjusted_rand_score(y_true, y_pred)
```

##### 同质性

```python
>>> from sklearn.metrics import homogeneity_score
>>> homogeneity_score(y_true, y_pred)
```

##### V-measure

```python
>>> from sklearn.metrics import v_measure_score
>>> metrics.v_measure_score(y_true, y_pred)
```

### 交叉验证

```python
>>> from sklearn.cross_validation import cross_val_score
>>> print(cross_val_score(knn, X_train, y_train, cv=4))
>>> print(cross_val_score(lr, X, y, cv=2))
```

### 调优模型

#### 网格搜索

```python
>>> from sklearn.grid_search import GridSearchCV
>>> params = {"n_neighbors": np.arange(1,3),
...           "metric": ["euclidean", "cityblock"]}
>>> grid = GridSearchCV(estimator=knn,
...                     param_grid=params)
>>> grid.fit(X_train, y_train)
>>> print(grid.best_score_)
>>> print(grid.best_estimator_.n_neighbors)
```

#### 随机参数优化

```python
>>> from sklearn.grid_search import RandomizedSearchCV
>>> params = {"n_neighbors": range(1,5),
...           "weights": ["uniform", "distance"]}
>>> rsearch = RandomizedSearchCV(estimator=knn,
...                              param_distributions=params,
...                              cv=4,
...                              n_iter=8,
...                              random_state=5)
>>> rsearch.fit(X_train, y_train)
>>> print(rsearch.best_score_)
```


在 www.DataCamp.com 交互式学习 Python

### 图表结构与工作流程

#### 图表结构

#### 工作流程

![](img/ae2912287c8b9e6562fbc36303af9320_6_0.png)

使用 matplotlib 创建图表的基本步骤是：
1. 准备数据
2. 创建图表
3. 绘制图表
4. 自定义图表
5. 保存图表
6. 显示图表

```python
>>> import matplotlib.pyplot as plt
>>> x = [1,2,3,4]
>>> y = [10,20,25,30]
>>> fig = plt.figure()
>>> ax = fig.add_subplot(111)
>>> ax.plot(x, y, color='lightblue', linewidth=3)
>>> ax.scatter([2,4,6],
               [5,15,25],
               color='darkgreen',
               marker='^')
>>> ax.set_xlim(1, 6.5)
>>> plt.savefig('foo.png')
>>> plt.show()
```

## Matplotlib

Matplotlib 是一个 Python 2D 绘图库，它可以在各种硬拷贝格式和跨平台的交互环境中生成出版物质量的图表。

### 1 准备数据

#### 一维数据

```python
>>> import numpy as np
>>> x = np.linspace(0, 10, 100)
>>> y = np.cos(x)
>>> z = np.sin(x)
```

#### 二维数据或图像

```python
>>> data = 2 * np.random.random((10, 10))
>>> data2 = 3 * np.random.random((10, 10))
>>> Y, X = np.meshgrid([-3:3:100j], [-3:3:100j])
>>> U = (1 - X**2) - Y
>>> V = X + 1 - Y**2
>>> from matplotlib.cbook import get_sample_data
>>> img = np.load(get_sample_data('axes_grid/bivariate_normal.npy'))
```

### 4 自定义图表

#### 颜色、色条和颜色映射

```python
>>> plt.plot(x, x, x, x**2, x, x**3)
>>> ax.plot(x, y, alpha = 0.4)
>>> ax.plot(x, y, c='k')
>>> fig.colorbar(im, orientation='horizontal')
>>> im = ax.imshow(img, cmap='seismic')
```

#### 数学文本

```python
>>> plt.title(r'$\sigma_i=15$', fontsize=20)
```

#### 坐标轴范围、图例和布局

##### 坐标轴范围与自动缩放

```python
>>> ax.margins(x=0.0,y=0.1)
>>> ax.axis('equal')
>>> ax.set(xlim=[0,10.5],ylim=[-1.5,1.5])
>>> ax.set_xlim(0, 10.5)
```

- 为图表添加内边距
- 将图表的纵横比设置为 1
- 设置 x 轴和 y 轴的范围
- 设置 x 轴的范围

#### 标记点

```python
>>> fig, ax = plt.subplots()
>>> ax.scatter(x,y,marker='.')
>>> ax.plot(x,y,marker='o')
```

#### 图例

```python
>>> ax.set(title='An Example Axes',
          ylabel='Y-Axis',
          xlabel='X-Axis')
>>> ax.legend(loc='best')
```

- 设置标题以及 x 轴和 y 轴标签
- 图表元素不重叠

#### 线型

```python
>>> plt.plot(x,y,linewidth=4.0)
>>> plt.plot(x,y,ls='solid')
>>> plt.plot(x,y,ls='--')
>>> plt.plot(x,y,'--',x**2,y**2,'-.')
>>> plt.setp(lines,color='r',linewidth=4.0)
```

#### 刻度

```python
>>> ax.xaxis.set(ticks=range(1,5),
               ticklabels=[3,100,-12,"foo"])
>>> ax.tick_params(axis='y',
                  direction='inout',
                  length=10)
```

- 手动设置 x 轴刻度
- 使 y 轴刻度更长并向内外延伸

#### 文本与注释

```python
>>> ax.text(1,
          -2.1,
          'Example Graph',
          style='italic')
>>> ax.annotate('Sine',
               xy=(8, 0),
               xcoords='data',
               xytext=(10.5, 0),
               textcoords='data',
               arrowprops=dict(arrowstyle="->",
                               connectionstyle="arc3"),)
```

#### 子图间距

```python
>>> fig3.subplots_adjust(wspace=0.5,
                        hspace=0.3,
                        left=0.125,
                        right=0.9,
                        top=0.9,
                        bottom=0.1)
```

- 调整子图之间的间距

### 2 创建图表

```python
>>> import matplotlib.pyplot as plt
```

#### 图形

```python
>>> fig = plt.figure()
>>> fig2 = plt.figure(figsize=plt.figaspect(2.0))
```

#### 坐标轴

所有绘图都是相对于坐标轴进行的。在大多数情况下，子图将满足你的需求。子图是网格系统上的一个坐标轴。

```python
>>> fig.add_axes()
>>> ax1 = fig.add_subplot(221) # 行-列-编号
>>> ax3 = fig.add_subplot(212)
>>> fig3, axes = plt.subplots(nrows=2,ncols=2)
>>> fig4, axes2 = plt.subplots(ncols=3)
```

### 3 绘图例程

#### 一维数据

```python
>>> fig, ax = plt.subplots()
>>> lines = ax.plot(x,y)
>>> ax.scatter(x,y)
>>> axes[0,0].bar([1,2,3],[3,4,5])
>>> axes[1,0].barh([0.5,1,2.5],[0,1,2])
>>> axes[1,1].axhline(0.45)
>>> axes[0,1].axvline(0.65)
>>> ax.fill(x,y,color='blue')
>>> ax.fill_between(x,y,color='yellow')
```

- 绘制由线或标记点连接的点
- 绘制未连接的点，可缩放或着色
- 绘制垂直矩形（恒定宽度）
- 绘制水平矩形（恒定高度）
- 绘制横跨坐标轴的水平线
- 绘制横跨坐标轴的垂直线
- 绘制填充多边形
- 填充 y 值与 0 之间的区域

#### 向量场

```python
>>> axes[0,1].arrow(0,0,0.5,0.5)
>>> axes[1,1].quiver(y,z)
>>> axes[0,1].streamplot(X,Y,U,V)
```

- 向坐标轴添加箭头
- 绘制二维箭头场
- 绘制二维箭头场

### 5 保存图表

#### 保存图形

```python
>>> plt.savefig('foo.png')
```

#### 保存透明图形

```python
>>> plt.savefig('foo.png', transparent=True)
```

#### 数据分布

```python
>>> ax1.hist(y)
>>> ax3.boxplot(y)
>>> ax3.violinplot(z)
```

- 绘制直方图
- 绘制箱线图
- 绘制小提琴图

#### 二维数据或图像

```python
>>> fig, ax = plt.subplots()
>>> im = ax.imshow(img,
                  cmap='gist_earth',
                  interpolation='nearest',
                  vmin=-2,
                  vmax=2)
```

- 颜色映射或 RGB 数组

```python
>>> axes2[0].pcolor(data2)
>>> axes2[0].pcolormesh(data)
>>> CS = plt.contour(Y,X,U)
>>> axes2[2].contourf(data1)
>>> axes2[2]= ax.clabel(CS)
```

- 二维数组的伪彩色图
- 二维数组的伪彩色图
- 绘制等高线
- 绘制填充等高线
- 为等高线图添加标签

### 6 显示图表

```python
>>> plt.show()
```

#### 关闭与清除

```python
>>> plt.cla()
>>> plt.clf()
>>> plt.close()
```

- 清除坐标轴
- 清除整个图形
- 关闭窗口


在 www.DataCamp.com 交互式学习数据科学

## 使用 Seaborn 进行统计数据可视化

Python 可视化库 Seaborn 基于 matplotlib，并提供了一个高级接口来绘制吸引人的统计图形。

使用以下别名导入库：

```python
>>> import matplotlib.pyplot as plt
>>> import seaborn as sns
```

使用 Seaborn 创建图表的基本步骤是：
1. 准备一些数据
2. 控制图形美观性
3. 使用 Seaborn 绘图
4. 进一步自定义你的图表

```python
>>> import matplotlib.pyplot as plt
>>> import seaborn as sns
>>> tips = sns.load_dataset("tips")
>>> sns.set_style("whitegrid")
>>> g = sns.lmplot(x="tip",
...                y="total_bill",
...                data=tips,
...                aspect=2)
>>> g = (g.set_axis_labels("Tip","Total bill(USD)")
...      .set(xlim=(0,10),ylim=(0,100)))
>>> plt.title("title")
>>> plt.show(g)
```

### 1 数据

另请参阅列表、NumPy 和 Pandas

```python
>>> import pandas as pd
>>> import numpy as np
>>> uniform_data = np.random.rand(10, 12)
>>> data = pd.DataFrame({'x':np.arange(1,101),
...                      'y':np.random.normal(0,4,100)})
```

Seaborn 还提供内置数据集：

```python
>>> titanic = sns.load_dataset("titanic")
>>> iris = sns.load_dataset("iris")
```

### 2 图形美观性

另请参阅 Matplotlib

```python
>>> f, ax = plt.subplots(figsize=(5,6))
```

- 创建一个图形和一个子图

#### Seaborn 样式

```python
>>> sns.set()
>>> sns.set_style("whitegrid")
>>> sns.set_style("ticks",
...              {"xtick.major.size":8,
...               "ytick.major.size":8})
>>> sns.axes_style("whitegrid")
```

- （重）设置 seaborn 默认值
- 设置 matplotlib 参数
- 设置 matplotlib 参数
- 返回参数字典或与 with 一起使用以临时设置样式

#### 上下文函数

```python
>>> sns.set_context("talk")
>>> sns.set_context("notebook",
...                font_scale=1.5,
...                rc={"lines.linewidth":2.5})
```

- 将上下文设置为 "talk"
- 将上下文设置为 "notebook"，缩放字体元素并覆盖参数映射

#### 调色板

```python
>>> sns.set_palette("husl",3)
>>> sns.color_palette("husl")
>>> flatui = ["#9b59b6", "#3498db", "#95a5a6", "#e74c3c", "#34495e", "#2ecc71"]
>>> sns.set_palette(flatui)
```

- 定义调色板
- 与 with 一起使用以临时设置调色板
- 设置你自己的调色板

### 3 使用 Seaborn 绘图

#### 坐标轴网格

```python
>>> g = sns.FacetGrid(titanic,
...                   col="survived",
...                   row="sex")
>>> g = g.map(plt.hist, "age")
>>> sns.factorplot(x="pclass",
...                y="survived",
...                hue="sex",
...                data=titanic)
>>> sns.lmplot(x="sepal_width",
...            y="sepal_length",
...            hue="species",
...            data=iris)
```

- 用于绘制条件关系的子图网格
- 将分类图绘制到 Facetgrid 上
- 跨 FacetGrid 绘制数据和回归模型拟合

```python
>>> h = sns.PairGrid(iris)
>>> h = h.map(plt.scatter)
>>> sns.pairplot(iris)
>>> i = sns.JointGrid(x="x",
...                   y="y",
...                   data=data)
>>> i = i.plot(sns.regplot,
...            sns.distplot)
>>> sns.jointplot("sepal_length",
...              "sepal_width",
...              data=iris,
...              kind="kde")
```

- 用于绘制成对关系的子图网格
- 绘制成对双变量分布
- 用于双变量图并带有边际单变量图的网格
- 绘制双变量分布

#### 分类图

##### 散点图

```python
>>> sns.stripplot(x="species",
...               y="petal_length",
...               data=iris)
>>> sns.swarmplot(x="species",
...               y="petal_length",
...               data=iris)
```

- 带有一个分类变量的散点图
- 点不重叠的分类散点图

##### 条形图

```python
>>> sns.barplot(x="sex",
...             y="survived",
...             hue="class",
...             data=titanic)
```

- 使用散点图符号显示点估计和置信区间

##### 计数图

```python
>>> sns.countplot(x="deck",
...               data=titanic,
...               palette="Greens_d")
```

- 显示观测值的计数

##### 点图

```python
>>> sns.pointplot(x="class",
...               y="survived",
...               hue="sex",
...               data=titanic,
...               palette={"male":"g",
...                        "female":"m"},
...               markers=["^","o"],
...               linestyles=["-","--"])
```

- 以矩形条形式显示点估计和置信区间

##### 箱线图

```python
>>> sns.boxplot(x="alive",
...             y="age",
...             hue="adult_male",
...             data=titanic)
>>> sns.boxplot(data=iris,orient="h")
```

- 箱线图
- 使用宽格式数据的箱线图

##### 小提琴图

```python
>>> sns.violinplot(x="age",
...               y="sex",
...               hue="survived",
...               data=titanic)
```

- 小提琴图

#### 回归图

```python
>>> sns.regplot(x="sepal_width",
...             y="sepal_length",
...             data=iris,
...             ax=ax)
```

- 绘制数据和线性回归模型拟合

#### 分布图

```python
>>> plot = sns.distplot(data.y,
...                    kde=False,
...                    color="b")
```

- 绘制单变量分布

#### 矩阵图

```python
>>> sns.heatmap(uniform_data,vmin=0,vmax=1)
```

- 热力图

### 4 进一步自定义

另请参阅 Matplotlib

#### Axisgrid 对象

```python
>>> g.despine(left=True)
>>> g.set_ylabels("Survived")
>>> g.set_xticklabels(rotation=45)
>>> g.set_axis_labels("Survived", "Sex")
>>> h.set(xlim=(0,5),
...       ylim=(0,5),
...       xticks=[0,2.5,5],
...       yticks=[0,2.5,5])
```

- 移除左侧轴脊
- 设置 y 轴的标签
- 设置 x 轴的刻度标签
- 设置坐标轴标签
- 设置 x 轴和 y 轴的范围和刻度

#### 图表

```python
>>> plt.title("A Title")
>>> plt.ylabel("Survived")
>>> plt.xlabel("Sex")
>>> plt.ylim(0,100)
>>> plt.xlim(0,10)
>>> plt.setp(ax,yticks=[0,5])
>>> plt.tight_layout()
```

- 添加图表标题
- 调整 y 轴的标签
- 调整 x 轴的标签
- 调整 y 轴的范围
- 调整 x 轴的范围
- 调整图表属性
- 调整子图参数

### 5 显示或保存图表

另请参阅 Matplotlib

```python
>>> plt.show()
>>> plt.savefig("foo.png")
>>> plt.savefig("foo.png",
...            transparent=True)
```

- 显示图表
- 将图表保存为图形
- 保存透明图形

#### 关闭与清除

另请参阅 Matplotlib

```python
>>> plt.cla()
>>> plt.clf()
>>> plt.close()
```

- 清除坐标轴
- 清除整个图形
- 关闭窗口

DataCamp
在 www.DataCamp.com 交互式学习 Python 数据科学


## Bokeh

在 www.DataCamp.com 上通过交互式学习 Bokeh，由核心贡献者 Bryan Van de Ven 授课

### 使用 Bokeh 进行绘图

Python 交互式可视化库 Bokeh 能够在现代网页浏览器中高性能地呈现大型数据集。

Bokeh 的中层通用 `bokeh.plotting` 接口围绕两个主要组件构建：数据和图形标记。

![](img/ae2912287c8b9e6562fbc36303af9320_8_0.png)

使用 `bokeh.plotting` 接口创建图表的基本步骤如下：

1.  准备一些数据：Python 列表、NumPy 数组、Pandas DataFrame 及其他值序列
2.  创建一个新的图表
3.  为数据添加渲染器，并进行视觉自定义
4.  指定输出生成的位置
5.  显示或保存结果

```python
>>> from bokeh.plotting import figure
>>> from bokeh.io import output_file, show
>>> x = [1, 2, 3, 4, 5]
>>> y = [6, 7, 2, 4, 5]
>>> p = figure(title="simple line example",
             x_axis_label='x',
             y_axis_label='y')
>>> p.line(x, y, legend="Temp.", line_width=2)
>>> output_file("lines.html")
>>> show(p)
```

### 1 数据

在底层，你的数据会被转换为列数据源。你也可以手动执行此操作：

```python
>>> import numpy as np
>>> import pandas as pd
>>> df = pd.DataFrame(np.array([[33.9,4,65, 'US'],
                               [32.4,4,66, 'Asia'],
                               [21.4,4,109, 'Europe']]),
                     columns=['mpg','cyl', 'hp', 'origin'],
                     index=['Toyota', 'Fiat', 'Volvo'])
>>> from bokeh.models import ColumnDataSource
>>> cds_df = ColumnDataSource(df)
```

### 2 绘图

```python
>>> from bokeh.plotting import figure
>>> p1 = figure(plot_width=300, tools='pan,box_zoom')
>>> p2 = figure(plot_width=300, plot_height=300,
               x_range=(0, 8), y_range=(0, 8))
>>> p3 = figure()
```

### 3 渲染器与视觉自定义

#### 图形标记

```python
>>> p1.circle(np.array([1,2,3]), np.array([3,2,1]),
            fill_color='white')
>>> p2.square(np.array([1.5,3.5,5.5]), [1, 4, 3],
            color='blue', size=1)
>>> p1.line([1,2,3,4], [3,4,5,6], line_width=2)
>>> p2.multi_line(pd.DataFrame([[1,2,3],[5,6,7]]),
                  pd.DataFrame([[3,4,5],[3,2,1]]),
                  color="blue")
```

#### 自定义图形标记

##### 选中与未选中的图形标记

```python
>>> p = figure(tools='box_select')
>>> p.circle('mpg', 'cyl', source=cds_df,
            selection_color='red',
            nonselection_alpha=0.1)
```

##### 悬停图形标记

```python
>>> from bokeh.models import HoverTool
>>> hover = HoverTool(tooltips=None, mode='vline')
>>> p3.add_tools(hover)
```

##### 颜色映射

```python
>>> from bokeh.models import CategoricalColorMapper
>>> color_mapper = CategoricalColorMapper(
        factors=['US', 'Asia', 'Europe'],
        palette=['blue', 'red', 'green'])
>>> p3.circle('mpg', 'cyl', source=cds_df,
            color=dict(field='origin',
                       transform=color_mapper),
            legend='Origin')
```

#### 图例位置

##### 图表区域内

```python
>>> p.legend.location = 'bottom_left'
```

##### 图表区域外

```python
>>> from bokeh.models import Legend
>>> r1 = p2.asterisk(np.array([1,2,3]), np.array([3,2,1]))
>>> r2 = p2.line([1,2,3,4], [3,4,5,6])
>>> legend = Legend(items=[("One" , [p1, r1]), ("Two",[r2])],
                   location=(0, -30))
>>> p.add_layout(legend, 'right')
```

##### 图例方向

```python
>>> p.legend.orientation = "horizontal"
>>> p.legend.orientation = "vertical"
```

##### 图例背景与边框

```python
>>> p.legend.border_line_color = "navy"
>>> p.legend.background_fill_color = "white"
```

#### 行与列布局

```python
>>> from bokeh.layouts import row
>>> layout = row(p1,p2,p3)
>>> from bokeh.layouts import columns
>>> layout = column(p1,p2,p3)
>>> layout = row(column(p1,p2), p3)
```

#### 网格布局

```python
>>> from bokeh.layouts import gridplot
>>> row1 = [p1,p2]
>>> row2 = [p3]
>>> layout = gridplot([[p1,p2],[p3]])
```

#### 标签页布局

```python
>>> from bokeh.models.widgets import Panel, Tabs
>>> tab1 = Panel(child=t1, title="tab1")
>>> tab2 = Panel(child=p2, title="tab2")
>>> layout = Tabs(tabs=[tab1, tab2])
```

#### 关联图表

##### 关联坐标轴

```python
>>> p2.x_range = p1.x_range
>>> p2.y_range = p1.y_range
```

##### 关联刷选

```python
>>> p4 = figure(plot_width = 100,
              tools='box_select,lasso_select')
>>> p4.circle('mpg', 'cyl', source=cds_df)
>>> p5 = figure(plot_width = 200,
              tools='box_select,lasso_select')
>>> p5.circle('mpg', 'hp', source=cds_df)
>>> layout = row(p4,p5)
```

### 4 输出与导出

#### Notebook

```python
>>> from bokeh.io import output_notebook, show
>>> output_notebook()
```

#### HTML

##### 独立 HTML

```python
>>> from bokeh.embed import file_html
>>> from bokeh.resources import CDN
>>> html = file_html(p, CDN, "my_plot")
```

```python
>>> from bokeh.io import output_file, show
>>> output_file('my_bar_chart.html', mode='cdn')
```

#### 组件

```python
>>> from bokeh.embed import components
>>> script, div = components(p)
```

#### PNG

```python
>>> from bokeh.io import export_png
>>> export_png(p, filename="plot.png")
```

#### SVG

```python
>>> from bokeh.io import export_svgs
>>> p.output_backend = "svg"
>>> export_svgs(p, filename="plot.svg")
```

### 5 显示或保存你的图表

```python
>>> show(p1)          >>> show(layout)
>>> save(p1)          >>> save(layout)
```