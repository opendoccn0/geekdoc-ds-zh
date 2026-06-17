

# NumPy 精通 150 个 Python 实用示例：数据科学、机器学习和科学计算的 NumPy 综合指南


NumPy，全称 Numerical Python，是 Python 中用于数值计算的基础库。它提供了高效处理数组和矩阵数据的支持。通用函数，或称 ufuncs，是 NumPy 强大功能的核心，能够对数组进行逐元素操作。本文将深入探讨 ufuncs，涵盖其创建、不同类别以及具体用例。

### ufuncs 简介

Ufuncs 是 NumPy 的一个关键特性，旨在以卓越的效率对数组执行逐元素操作。其核心是，ufuncs 是一种用 C 语言实现的函数，可以对数组进行操作，并在必要时进行广播。这些函数被设计为能够无缝地与各种大小和维度的数组一起工作，使其成为数学和数值运算的通用工具。

### ufuncs 的主要优势

Ufuncs 提供了几个显著优势：

- **速度**：Ufuncs 经过高度优化，通常比使用循环的等效 Python 代码更快。C 语言实现确保了高效的计算。
- **便利性**：它们提供了一种简洁方便的方式来表达数组上的数学运算，无需显式循环。
- **广播**：Ufuncs 自动处理广播，允许对不同形状的数组进行操作，这大大简化了代码。

### 创建自定义 ufuncs

虽然 NumPy 提供了广泛的内置 ufuncs 用于常见操作，但你也可以创建自定义 ufuncs。这允许你定义自己的逐元素函数并将其高效地应用于数组。

#### 示例：创建自定义 ufunc

```python
import numpy as np

##### Define a custom Python function
def custom_function(x):
    return x ** 2 + 2 * x + 1

##### Create a ufunc from the custom function
custom_ufunc = np.frompyfunc(custom_function, 1, 1)

##### Apply the custom ufunc to an array
arr = np.array([1, 2, 3, 4])
result = custom_ufunc(arr)

print(result)  # Output: [4 9 16 25]
```

在这个例子中，我们定义了一个自定义函数 `custom_function`，并从中创建了一个 ufunc `custom_ufunc`。然后将该 ufunc 应用于一个数组，执行逐元素操作。

### 使用 ufuncs 进行简单算术运算

Ufuncs 提供了广泛的算术运算，包括加法、减法、乘法和除法等。这些操作对于数值计算至关重要，并且针对性能进行了优化。

#### 示例：使用 ufuncs 执行算术运算

```python
import numpy as np

##### Create two arrays
arr1 = np.array([1, 2, 3, 4])
arr2 = np.array([5, 6, 7, 8])

##### Perform arithmetic operations using ufuncs
addition_result = np.add(arr1, arr2)
subtraction_result = np.subtract(arr1, arr2)
multiplication_result = np.multiply(arr1, arr2)
division_result = np.divide(arr1, arr2)

print("Addition:", addition_result)
print("Subtraction:", subtraction_result)
print("Multiplication:", multiplication_result)
print("Division:", division_result)
```

在这个例子中，我们利用 `np.add()`、`np.subtract()`、`np.multiply()` 和 `np.divide()` 等 ufuncs 对两个数组执行逐元素算术运算。

### 使用 ufuncs 对小数进行四舍五入

Ufuncs 提供了对数组中的小数值进行四舍五入和截断的函数。当处理需要特定精度或格式的数据时，这至关重要。

**示例：使用 ufuncs 对小数进行四舍五入**

```python
import numpy as np

#### Create an array with decimal values
arr = np.array([1.23, 2.45, 3.67, 4.89])

#### Round elements to the nearest integer
rounded_arr = np.round(arr)

#### Round down to the nearest integer
floor_arr = np.floor(arr)

#### Round up to the nearest integer
ceil_arr = np.ceil(arr)

print("Rounded:", rounded_arr)
print("Floor:", floor_arr)
print("Ceil:", ceil_arr)
```

在这个例子中，我们使用 `np.round()`、`np.floor()` 和 `np.ceil()` 等 ufuncs 对数组中的小数值进行四舍五入和截断。

### 使用 ufuncs 进行对数运算

NumPy 的 ufuncs 包含用于自然对数（以 e 为底）和常用对数（以 10 为底）的函数。这些对于处理遵循指数模式的数据（如金融数据或科学测量数据）至关重要。

#### 示例：使用 ufuncs 进行对数运算

```python
import numpy as np

##### Create an array of positive values
arr = np.array([1, 10, 100, 1000])

##### Calculate natural logarithms (ln) of elements
ln_arr = np.log(arr)

##### Calculate base 10 logarithms of elements
log10_arr = np.log10(arr)

print("Natural Logarithm (ln):", ln_arr)
print("Base 10 Logarithm:", log10_arr)
```

在这个例子中，我们使用 `np.log()` 和 `np.log10()` 等 ufuncs 分别计算数组元素的自然对数和以 10 为底的对数。

### 使用 ufuncs 进行求和

Ufuncs 提供了高效的方法来计算数组元素的总和，包括单个求和和累积求和。这些操作对于各种应用至关重要，包括统计和数据分析。

#### 示例：使用 ufuncs 对数组元素求和

```python
import numpy as np

#### Create an array of numbers
arr = np.array([1, 2, 3, 4, 5])

##### Calculate the sum of all elements
total_sum = np.sum(arr)

##### Calculate the cumulative sum
cumulative_sum = np.cumsum(arr)

print("Total Sum:", total_sum)
print("Cumulative Sum:", cumulative_sum)
```

在这个例子中，我们使用 `np.sum()` ufunc 来计算数组中所有元素的总和，并使用 `np.cumsum()` ufunc 来计算累积和。

### 使用 ufuncs 进行乘积运算

Ufuncs 提供了高效的方法来计算数组元素的乘积，包括单个乘积和累积乘积。乘积运算在数学计算和统计分析中常用。

**示例：使用 ufuncs 计算乘积**

```python
import numpy as np

#### Create an array of numbers
arr = np.array([1, 2, 3, 4, 5])

#### Calculate the product of all elements
total_product = np.prod(arr)

#### Calculate the cumulative product
cumulative_product = np.cumprod(arr)

print("Total Product:", total_product)
print("Cumulative Product:", cumulative_product)
```

在这个例子中，我们使用 `np.prod()` ufunc 来计算数组中所有元素的总乘积，并使用 `np.cumprod()` ufunc 来计算累积乘积。

### 使用 ufuncs 计算差值

Ufuncs 提供了高效的方法来计算数组中元素之间的差值，包括单个差值和累积差值。这些操作在时间序列分析和信号处理等领域很有价值。

**示例：使用 ufuncs 计算差值**

```python
import numpy as np

#### Create an array of numbers
arr = np.array([1, 2, 4, 7, 11])

#### Calculate the differences between adjacent elements
differences = np.diff(arr)

print("Differences:", differences)
```

在这个例子中，我们使用 `np.diff()` ufunc 来计算数组中相邻元素之间的差值。

### 使用 ufuncs 求最小公倍数 (LCM)

NumPy 中的 ufuncs 可用于求多个整数的最小公倍数 (LCM)。LCM 是能被每个给定整数整除的最小正整数。

#### 示例：使用 ufuncs 求最小公倍数

```python
import numpy as np

##### Create an array of integers
integers = np.array([12, 18, 24])

##### Find the LCM of the integers
lcm = np.lcm.reduce(integers)

print("LCM:", lcm)
```

在这个例子中，我们使用 `np.lcm.reduce()` ufunc 来求出数组中整数的最小公倍数。

### 使用 ufuncs 求最大公约数 (GCD)

NumPy 中的 ufuncs 也可用于求多个整数的最大公约数 (GCD)。GCD 是能整除每个给定整数且没有余数的最大正整数。

#### 示例：使用 ufuncs 求最大公约数

```python
import numpy as np

##### Create an array of integers
integers = np.array([18, 24, 36])
```

##### 求整数的最大公约数

```python
gcd = np.gcd.reduce(integers)

print("GCD:", gcd)
```

在此示例中，我们使用 `np.gcd.reduce()` 通用函数来求数组中整数的最大公约数。

### 使用通用函数进行三角运算

NumPy 的通用函数包含一系列用于处理角度和三角恒等式的三角函数。这些函数在各种科学和工程应用中至关重要。

**示例：使用通用函数进行三角运算**

```python
import numpy as np

#### 创建一个以弧度为单位的角度数组
angles_radians = np.array([0, np.pi/4, np.pi/2, np.pi])

#### 计算角度的正弦、余弦和正切
sine = np.sin(angles_radians)
cosine = np.cos(angles_radians)
tangent = np.tan(angles_radians)

print("Sine:", sine)
print("Cosine:", cosine)
print("Tangent:", tangent)
```

在此示例中，我们使用 `np.sin()`、`np.cos()` 和 `np.tan()` 等通用函数来计算以弧度为单位的角度的正弦、余弦和正切值。

### 使用通用函数进行双曲运算

NumPy 中的通用函数还提供双曲三角函数，用于处理双曲恒等式。这些函数在物理学、工程学和统计学等领域至关重要。

**示例：使用通用函数进行双曲运算**

```python
import numpy as np

#### 创建一个值数组
values = np.array([0, 1, 2])

#### 计算双曲正弦和双曲余弦
sinh_values = np.sinh(values)
cosh_values = np.cosh(values)

print("Hyperbolic Sine:", sinh_values)
print("Hyperbolic Cosine:", cosh_values)
```

在此示例中，我们使用 `np.sinh()` 和 `np.cosh()` 等通用函数来计算双曲正弦和双曲余弦。

### 使用通用函数进行集合运算

NumPy 的通用函数包含用于对数组执行集合运算的函数，例如并集、交集和差集。当处理可分类或分组的数据时，这些操作至关重要。

**示例：使用通用函数进行集合运算**

```python
import numpy as np

#### 创建两个数组
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.array([3, 4, 5, 6, 7])

#### 求两个数组的并集
union = np.union1d(arr1, arr2)

#### 求两个数组的交集
intersection = np.intersect1d(arr1, arr2)

#### 求差集（在 arr1 中但不在 arr2 中的元素）
difference = np.setdiff1d(arr1, arr2)

print("Union:", union)
print("Intersection:", intersection)
print("Set Difference:", difference)
```

在此示例中，我们使用 `np.union1d()`、`np.intersect1d()` 和 `np.setdiff1d()` 等通用函数对两个数组执行集合运算。

对 NumPy 通用函数（ufuncs）的深入探讨，为在各种科学、工程和数据分析任务中利用其强大功能奠定了坚实的基础。通过理解通用函数提供的广泛操作和高效性，你可以优化你的 Python 代码，以进行复杂的数值计算和数据操作。

## 150 个如何在 Python 中使用 NumPy 执行各种任务的示例：

1.  导入 NumPy：

```python
import numpy as np
```

2.  创建一个一维 NumPy 数组：

```python
arr = np.array([1, 2, 3, 4, 5])
```

3.  创建一个二维 NumPy 数组：

```python
matrix = np.array([[1, 2, 3], [4, 5, 6]])
```

4.  获取数组的形状：

```python
shape = arr.shape
```

5.  重塑数组：

```python
reshaped_arr = arr.reshape(2, 3)
```

6.  生成一个全零数组：

```python
zeros = np.zeros((3, 3))
```

7.  生成一个全一数组：

```python
ones = np.ones((2, 2))
```

8.  生成一个单位矩阵：

```python
identity = np.eye(3)
```

9.  创建一个用特定值填充的 NumPy 数组：

```python
filled_arr = np.full((2, 2), 7)
```

10. 使用 arange 生成一个数字范围：

```python
range_arr = np.arange(0, 10, 2)
```

11. 使用 linspace 生成均匀分布的数字：

```python
linspace_arr = np.linspace(0, 1, 5)
```

12. 执行逐元素加法：

```python
sum_arr = arr + 2
```

13. 执行逐元素减法：

```python
sub_arr = arr - 2
```

14. 执行逐元素乘法：

```python
mul_arr = arr * 2
```

15. 执行逐元素除法：

```python
div_arr = arr / 2
```

16. 计算两个数组的点积：

```python
dot_product = np.dot(arr, arr)
```

17. 转置矩阵：

```python
transpose_matrix = matrix.T
```

18. 查找数组中的最大元素：

```python
max_val = arr.max()
```

19. 查找数组中的最小元素：

```python
min_val = arr.min()
```

20. 查找最大元素的索引：

```python
max_index = arr.argmax()
```

21. 查找最小元素的索引：

```python
min_index = arr.argmin()
```

22. 计算数组的平均值：

```python
mean_val = arr.mean()
```

23. 计算数组的中位数：

```python
median_val = np.median(arr)
```

24. 计算数组的标准差：

```python
std_dev = arr.std()
```

25. 执行逐元素比较：

```python
bool_arr = arr > 3
```

26. 切片并从数组中选择元素：

```python
selected_elements = arr[1:4]
```

27. 执行逐元素逻辑运算：

```python
logical_and = np.logical_and(arr > 2, arr < 5)
```

28. 查找数组中的唯一元素：

```python
unique_vals = np.unique(arr)
```

29. 水平拼接数组：

```python
hstacked = np.hstack((arr, arr))
```

30. 垂直拼接数组：

```python
vstacked = np.vstack((arr, arr))
```

31. 创建一个随机一维数组：

```python
random_arr = np.random.rand(5)
```

32. 创建一个随机二维数组：

```python
random_matrix = np.random.rand(3, 3)
```

33. 创建一个随机整数数组：

```python
random_ints = np.random.randint(1, 10, size=(3, 3))
```

34. 重塑并展平数组：

```python
flattened = random_matrix.ravel()
```

35. 沿特定轴求和元素：

```python
sum_axis_0 = np.sum(matrix, axis=0)
```

36. 查找特定元素的索引：

```python
indices = np.where(arr == 3)
```

37. 对数组排序：

```python
sorted_arr = np.sort(arr)
```

38. 反转数组：

```python
reversed_arr = np.flip(arr)
```

39. 创建一个布尔掩码：

```python
mask = arr > 2
```

40. 应用掩码过滤元素：

```python
filtered_arr = arr[mask]
```

41. 计算逐元素平方根：

```python
sqrt_arr = np.sqrt(arr)
```

42. 计算逐元素指数：

```python
exp_arr = np.exp(arr)
```

43. 计算逐元素对数：

```python
log_arr = np.log(arr)
```

44. 计算逐元素正弦：

```python
sin_arr = np.sin(arr)
```

45. 计算逐元素余弦：

```python
cos_arr = np.cos(arr)
```

46. 计算逐元素绝对值：

```python
abs_arr = np.abs(arr)
```

47. 生成一个对角矩阵：

```python
diag_matrix = np.diag([1, 2, 3])
```

48. 计算矩阵的特征值和特征向量：

```python
eigenvalues, eigenvectors = np.linalg.eig(matrix)
```

49. 计算矩阵行列式：

```python
determinant = np.linalg.det(matrix)
```

50. 计算矩阵的逆：

```python
inverse_matrix = np.linalg.inv(matrix)
```

51. 求解线性方程组：

```python
solution = np.linalg.solve(matrix, np.array([6, 15]))
```

52. 检查布尔数组中是否有任何元素为 True：

```python
any_true = np.any(arr > 3)
```

53. 检查布尔数组中是否所有元素都为 True：

```python
all_true = np.all(arr > 0)
```

54. 使用 NumPy 数组进行集合运算：

```python
set_intersection = np.intersect1d(arr1, arr2)
set_union = np.union1d(arr1, arr2)
set_difference = np.setdiff1d(arr1, arr2)
```

55. 计算逐元素绝对差：

```python
abs_diff = np.abs(arr1 - arr2)
```

56. 计算相关系数：

```python
correlation_coeff = np.corrcoef(arr1, arr2)
```

57. 使用 -1 进行自动维度计算来重塑数组：

```python
reshaped_auto = arr.reshape(-1, 5)  # 重塑为 5 列，自动计算行数。
```

58. 计算元素的累积和：

```python
cumulative_sum = np.cumsum(arr)
```

59. 计算元素的累积积：

```python
cumulative_product = np.cumprod(arr)
```

60. 查找将对数组进行排序的索引：

```python
sorted_indices = np.argsort(arr)
```

61. 查找数组中最近的值：

```python
nearest_value = arr[np.abs(arr - target).argmin()]
```

62. 为 NaN 值创建布尔掩码：

```python
nan_mask = np.isnan(arr)
```

63. 用特定值替换 NaN 值：

```python
arr[nan_mask] = replacement_value
```

64. 计算两个矩阵的二维卷积：

```python
convolved_matrix = np.convolve(matrix1, matrix2, mode='full')
```

65. 使用 `np.vectorize` 将逐元素函数应用于数组：

```python
def my_function(x):
    return x ** 2

vectorized_function = np.vectorize(my_function)
result = vectorized_function(arr)
```

66. 计算两个数组的克罗内克积：

```python
kron_product = np.kron(matrix1, matrix2)
```

67. 计算两个数组的哈达玛积：

```python
hadamard_product = np.multiply(matrix1, matrix2)
```

68. 检查两个数组是否逐元素相等：

```python
are_equal = np.array_equal(arr1, arr2)
```

69. 将数组值裁剪到指定范围内：

```python
clipped_arr = np.clip(arr, min_val, max_val)
```

70. 计算逐元素倒数：

```python
reciprocal_arr = 1 / arr
```

71. 计算逐元素向下取整除法：

```python
floor_division_arr = np.floor_divide(arr, 2)
```

72. 创建一个三维 NumPy 数组：

```python
three_dimensional = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
```

### 73. 沿特定轴计算均值：
mean_along_axis0 = np.mean(matrix, axis=0)

### 74. 沿特定轴计算中位数：
median_along_axis1 = np.median(matrix, axis=1)

### 75. 沿特定轴计算标准差：
std_dev_along_axis1 = np.std(matrix, axis=1)

### 76. 沿多个轴计算总和：
sum_along_axes = np.sum(matrix, axis=(0, 1))

### 77. 生成数组的随机排列：
```python
permuted_arr = np.random.permutation(arr)
```

### 78. 计算两个数组的叉积：
```python
cross_product = np.cross(arr1, arr2)
```

### 79. 沿轴对元素应用自定义函数：
```python
def custom_function(x):
    return x.max() - x.min()

result = np.apply_along_axis(custom_function, axis=0, arr=matrix)
```

### 80. 执行逐元素幂运算：
```python
exponentiated_arr = np.power(arr, 2)
```

### 81. 计算累积最小值和最大值：
```python
cumulative_min = np.minimum.accumulate(arr)
cumulative_max = np.maximum.accumulate(arr)
```

### 82. 执行逐元素舍入：
```python
rounded_arr = np.round(arr, decimals=2)
```

### 83. 创建掩码数组：
```python
masked_arr = np.ma.masked_where(arr < 2, arr)
```

### 84. 查找唯一值及其计数：
```python
unique_values, counts = np.unique(arr, return_counts=True)
```

### 85. 计算用于非参数方差分析的Kruskal-Wallis H检验：
```python
from scipy.stats import kruskal

h_statistic, p_value = kruskal(arr1, arr2, arr3)
```

### 86. 执行逐元素立方根运算：
```python
cube_root_arr = np.cbrt(arr)
```

### 87. 创建具有指定对角线的对角矩阵：
diagonal_matrix = np.diagflat([1, 2, 3], k=1)

### 88. 计算两个数组之间的逐元素绝对差：
absolute_diff = np.abs(arr1 - arr2)

### 89. 计算两个向量的外积：
outer_product = np.outer(vector1, vector2)

### 90. 计算数组中元素的百分位数：
percentile_90 = np.percentile(arr, 90)

### 91. 创建数组的重复模式：
repeated_pattern = np.tile(arr, 3)

### 92. 计算两个矩阵的Kronecker和：
kron_sum = np.kron(matrix1, np.ones_like(matrix2)) + np.kron(np.ones_like(matrix1), matrix2)

### 93. 沿特定轴计算累积乘积：
cumulative_product_axis0 = np.cumprod(matrix, axis=0)

### 94. 计算数组的众数：
```python
from scipy.stats import mode
mode_value = mode(arr).mode[0]
```

### 95. 计算泊松分布：
```python
from scipy.stats import poisson
poisson_arr = poisson.rvs(mu=2, size=10)
```

### 96. 计算二项分布：
```python
from scipy.stats import binom
binom_arr = binom.rvs(n=10, p=0.3, size=5)
```

### 97. 计算两个数组之间的平均绝对误差（MAE）：
```python
mae = np.mean(np.abs(predicted_values - actual_values))
```

### 98. 计算两个数组之间的均方根误差（RMSE）：
```python
rmse = np.sqrt(np.mean((predicted_values - actual_values) ** 2))
```

### 99. 执行矩阵-向量乘法：
```python
result_vector = np.matmul(matrix, vector)
```

### 100. 计算一维离散傅里叶变换（DFT）：
```python
dft = np.fft.fft(arr)
```

### 101. 创建一个3x3矩阵，其中包含0到9之间的随机整数：
```python
random_matrix = np.random.randint(0, 10, (3, 3))
print(random_matrix)
```

### 102. 将一维数组重塑为二维数组，并自动计算维度：
```python
arr = np.array([1, 2, 3, 4, 5, 6])
reshaped_arr = arr.reshape(-1, 2)
print(reshaped_arr)
```

### 103. 计算两个一维数组之间的互相关：
```python
from scipy.signal import correlate

arr1 = np.array([1, 2, 1, 1])
arr2 = np.array([0, 1, 0.5])
correlation = correlate(arr1, arr2, mode='valid')
print(correlation)
```

### 104. 计算二维数组沿行和列的累积和：
```python
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
cumulative_sum_rows = np.cumsum(matrix, axis=1)
cumulative_sum_columns = np.cumsum(matrix, axis=0)
print("Cumulative Sum (Rows):\n", cumulative_sum_rows)
print("Cumulative Sum (Columns):\n", cumulative_sum_columns)
```

### 105. 为满足多个条件的值创建布尔掩码：
```python
arr = np.array([1, 2, 3, 4, 5, 6])
mask = (arr > 2) & (arr < 6)
filtered_arr = arr[mask]
print(filtered_arr)
```

### 106. 使用卷积计算一维数组的移动平均：
```python
def moving_average(arr, window_size):
    kernel = np.ones(window_size) / window_size
    moving_avg = np.convolve(arr, kernel, mode='valid')
    return moving_avg

arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9])
window_size = 3
result = moving_average(arr, window_size)
print(result)
```

### 107. 计算两个二维数组的矩阵乘积：
```python
matrix1 = np.array([[1, 2], [3, 4]])
matrix2 = np.array([[5, 6], [7, 8]])
matrix_product = np.matmul(matrix1, matrix2)
print(matrix_product)
```

### 108. 计算二维数组中行之间的成对欧几里得距离：
```python
from scipy.spatial import distance

matrix = np.array([[1, 2], [3, 4], [5, 6]])
distances = distance.cdist(matrix, matrix, 'euclidean')
print(distances)
```

### 109. 使用z分数为数据集中的异常值创建掩码：
```python
def find_outliers_zscore(data, threshold=2.0):
    z_scores = (data - np.mean(data)) / np.std(data)
    mask = np.abs(z_scores) > threshold
    return mask

data = np.array([1, 2, 2, 3, 4, 5, 100])
outlier_mask = find_outliers_zscore(data)
print(outlier_mask)
```

### 110. 使用NumPy的多项式函数将多项式回归模型拟合到数据点：
```python
import matplotlib.pyplot as plt

#### 生成示例数据
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 7, 10, 15])

#### 拟合多项式回归模型
coefficients = np.polyfit(x, y, 2)  # 拟合一个二次多项式
poly = np.poly1d(coefficients)

#### 预测值
x_pred = np.linspace(0, 6, 100)
y_pred = poly(x_pred)

#### 绘制数据和拟合曲线
plt.scatter(x, y, label='Data')
plt.plot(x_pred, y_pred, label='Fitted Curve', color='red')
plt.legend()
plt.show()
```

### 111. 计算一维数组的逐元素自然对数并处理零值：
```python
def safe_log(arr):
    arr[arr == 0] = 1e-10  # 将零替换为一个小值以避免除以零
    log_arr = np.log(arr)
    return log_arr

arr = np.array([1, 2, 0, 3, 0, 4])
log_arr = safe_log(arr)
print(log_arr)
```

### 112. 使用NumPy和Matplotlib创建热图：
```python
import matplotlib.pyplot as plt

#### 创建一个随机的二维数组
data = np.random.rand(5, 5)

#### 创建热图
plt.imshow(data, cmap='viridis')
plt.colorbar()
plt.show()
```

### 113. 计算二维数组沿特定轴的均值，忽略NaN值：
```python
matrix = np.array([[1, 2, np.nan], [4, np.nan, 6], [7, 8, 9]])
mean_along_columns = np.nanmean(matrix, axis=0)
print(mean_along_columns)
```

### 114. 模拟抛硬币并使用随机抽样计算正面朝上的概率：
```python
n_flips = 1000
coin_flips = np.random.choice(['H', 'T'], size=n_flips)
n_heads = np.sum(coin_flips == 'H')
probability_heads = n_heads / n_flips
print("Probability of Heads:", probability_heads)
```

### 115. 生成二维高斯分布并创建等高线图：
```python
import matplotlib.pyplot as plt

#### 生成数据
x, y = np.meshgrid(np.linspace(-3, 3, 100), np.linspace(-3, 3, 100))
z = np.exp(-(x**2 + y**2) / 2) / (2 * np.pi)

#### 创建等高线图
plt.contourf(x, y, z, cmap='viridis')
plt.colorbar()
plt.title('2D Gaussian Distribution')
plt.show()
```

### 116. 计算两个一维数组之间的皮尔逊相关系数：
```python
from scipy.stats import pearsonr

arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.array([2, 3, 4, 5, 6])
correlation_coefficient, p_value = pearsonr(arr1, arr2)
print("Pearson Correlation Coefficient:", correlation_coefficient)
```

### 117. 使用np.where执行逐元素条件赋值：
```python
arr = np.array([1, 2, 3, 4, 5])
new_arr = np.where(arr > 3, 0, arr)
print(new_arr)
```

### 118. 计算实对称矩阵的特征值和特征向量：

```python
from scipy.linalg import eig

matrix = np.array([[4, -2, 2], [-2, 3, -2], [2, -2, 2]])
eigenvalues, eigenvectors = eig(matrix)
print("Eigenvalues:", eigenvalues)
print("Eigenvectors:", eigenvectors)
```

### 119. 计算二维离散傅里叶变换（DFT）并可视化幅度谱：

```python
import matplotlib.pyplot as plt

#### Create a 2D sinusoidal pattern
x, y = np.meshgrid(np.linspace(0, 1, 100), np.linspace(0, 1, 100))
frequencies = 10  # Number of cycles
z = np.sin(2 * np.pi * frequencies * (x + y))

#### Compute the 2D DFT
dft = np.fft.fft2(z)
magnitude_spectrum = np.abs(dft)

#### Visualize the magnitude spectrum
plt.imshow(np.log(1 + magnitude_spectrum), cmap='viridis')
plt.colorbar()
plt.title('Magnitude Spectrum (log-scale)')
plt.show()
```

### 120. 使用NumPy和梯度下降法为数据集拟合逻辑回归模型：

```python
#### Generate sample data
X = np.array([[1, 2], [2, 3], [3, 4], [4, 5], [5, 6]])
y = np.array([0, 0, 1, 1, 1])

#### Initialize model parameters
theta = np.zeros(X.shape[1])

#### Define sigmoid function
def sigmoid(x):
    return 1 / (1 + np.exp(-x))

#### Gradient descent
learning_rate = 0.1
num_iterations = 1000

for _ in range(num_iterations):
    predictions = sigmoid(np.dot(X, theta))
    gradient = np.dot(X.T, (predictions - y)) / len(y)
    theta -= learning_rate * gradient

print("Optimal Theta:", theta)
```

### 121. 计算两个二维数组的逐元素绝对差值并找出最大差值：

```python
arr1 = np.array([[1, 2], [3, 4]])
arr2 = np.array([[3, 1], [4, 6]])
absolute_diff = np.abs(arr1 - arr2)
max_diff = np.max(absolute_diff)
print("Absolute Differences:\n", absolute_diff)
print("Maximum Difference:", max_diff)
```

### 122. 使用NumPy从头实现一个简单的k-means聚类算法：

```python
#### Generate random data points
data = np.random.rand(100, 2)

#### Define the number of clusters
k = 3

#### Initialize cluster centroids randomly
centroids = data[np.random.choice(len(data), k, replace=False)]

#### Perform k-means clustering
num_iterations = 100
for _ in range(num_iterations):
    # Assign each point to the nearest centroid
    distances = np.linalg.norm(data[:, np.newaxis] - centroids, axis=2)
    labels = np.argmin(distances, axis=1)

    # Update centroids
    for i in range(k):
        centroids[i] = np.mean(data[labels == i], axis=0)

#### Visualize the clustered data points and centroids
plt.scatter(data[:, 0], data[:, 1], c=labels, cmap='viridis')
plt.scatter(centroids[:, 0], centroids[:, 1], c='red', marker='x', s=100)
plt.title('K-Means Clustering')
plt.show()
```

### 123. 计算两张图像的逐元素均方误差（MSE）：

```python
from scipy.ndimage import imread

#### Load two images (grayscale)
image1 = imread('image1.png', mode='L')
image2 = imread('image2.png', mode='L')

#### Calculate MSE
mse = np.mean((image1 - image2) ** 2)
print("Mean Squared Error:", mse)
```

### 124. 创建一个二维数组，其值由自定义函数逐元素应用得到：

```python
def custom_function(x, y):
    return x + y * 2

x_values = np.linspace(1, 5, 5)
y_values = np.linspace(6, 10, 5)
result = np.fromfunction(np.vectorize(custom_function), (5, 5), x=x_values,
y=y_values)
print(result)
```

### 125. 实现游程编码（RLE）算法以压缩一维二进制数组：

```python
def run_length_encode(arr):
    encoded = []
    current_run = arr[0]
    run_length = 1

    for i in range(1, len(arr)):
        if arr[i] == current_run:
            run_length += 1
        else:
            encoded.append((current_run, run_length))
            current_run = arr[i]
            run_length = 1

    encoded.append((current_run, run_length))
    return encoded

binary_array = np.array([1, 1, 0, 0, 1, 1, 1, 0, 0, 0])
encoded_result = run_length_encode(binary_array)
print(encoded_result)
```

### 126. 使用NumPy计算函数在指定范围内的积分：

```python
from scipy.integrate import quad

#### Define the function to integrate
def my_function(x):
    return x ** 2

#### Integrate the function from 0 to 1
result, _ = quad(my_function, 0, 1)
print("Integral:", result)
```

### 127. 计算两个一维数组的逐元素汉明距离：

```python
def hamming_distance(arr1, arr2):
    return np.sum(arr1 != arr2)

binary1 = np.array([0, 1, 1, 0, 1])
binary2 = np.array([1, 1, 0, 0, 1])
distance = hamming_distance(binary1, binary2)
print("Hamming Distance:", distance)
```

### 128. 计算两个向量的外积并将其可视化为矩阵：

```python
vector1 = np.array([1, 2, 3])
vector2 = np.array([4, 5, 6])
outer_product = np.outer(vector1, vector2)
print("Outer Product:\n", outer_product)
```

### 129. 使用Fisher-Yates洗牌算法生成数组的随机排列：

```python
def fisher_yates_shuffle(arr):
    n = len(arr)
    for i in range(n - 1, 0, -1):
        j = np.random.randint(0, i + 1)
        arr[i], arr[j] = arr[j], arr[i]

original_arr = np.array([1, 2, 3, 4, 5])
shuffled_arr = original_arr.copy()
fisher_yates_shuffle(shuffled_arr)
print("Original Array:", original_arr)
print("Shuffled Array:", shuffled_arr)
```

### 130. 使用NumPy计算图像和卷积核的二维卷积：

```python
from scipy.signal import convolve2d
import matplotlib.pyplot as plt

#### Create a simple image
image = np.array([[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]])

#### Create a kernel
kernel = np.array([[0, 1, 0],
                   [1, -4, 1],
                   [0, 1, 0]])

#### Perform convolution
result = convolve2d(image, kernel, mode='same')

#### Visualize the original image and the result
plt.subplot(121)
plt.imshow(image, cmap='gray')
plt.title('Original Image')

plt.subplot(122)
plt.imshow(result, cmap='gray')
plt.title('Convolved Image')
plt.show()
```

### 131. 创建一个随机对称正定矩阵并执行Cholesky分解：

```python
#### Generate a random symmetric matrix
A = np.random.rand(3, 3)
symmetric_matrix = A @ A.T

#### Perform Cholesky decomposition
L = np.linalg.cholesky(symmetric_matrix)

#### Verify that L is lower triangular and LL^T equals the original matrix
print("Cholesky Decomposition (L):\n", L)
print("Reconstructed Matrix (LL^T):\n", L @ L.T)
```

### 132. 创建一个具有随机权重的简单前馈神经网络并执行前向传播：

```python
#### Define the input data
input_data = np.array([0.5, 0.2, 0.7])

#### Define the network architecture (weights and biases)
input_size = 3
hidden_size = 4
output_size = 2

weights_input_hidden = np.random.rand(input_size, hidden_size)
biases_hidden = np.random.rand(hidden_size)

weights_hidden_output = np.random.rand(hidden_size, output_size)
biases_output = np.random.rand(output_size)

#### Perform forward pass
hidden_layer_input = np.dot(input_data, weights_input_hidden) + biases_hidden
hidden_layer_output = 1 / (1 + np.exp(-hidden_layer_input))

output_layer_input = np.dot(hidden_layer_output, weights_hidden_output) + biases_output
output_layer_output = 1 / (1 + np.exp(-output_layer_input))

print("Output Layer Output:", output_layer_output)
```

### 133. 计算一维数组与其自身的逐元素外积：

```python
arr = np.array([1, 2, 3, 4])
outer_product = np.outer(arr, arr)
print("Outer Product:\n", outer_product)
```

### 134. 使用NumPy求解具有多个变量的线性方程组：

```python
#### Define the coefficient matrix (A) and the right-hand side (b)
A = np.array([[2, 1, -1],
            [1, 3, 2],
            [1, 0, 3]])
b = np.array([8, 13, 6])

#### Solve for the unknowns (x)
x = np.linalg.solve(A, b)
print("Solution (x):", x)
```

### 135. 生成一个随机对称矩阵并求其特征值和特征向量：

```python
#### Generate a random symmetric matrix
symmetric_matrix = np.random.rand(4, 4)
symmetric_matrix = (symmetric_matrix + symmetric_matrix.T) / 2  # Ensure symmetry

#### Calculate eigenvalues and eigenvectors
eigenvalues, eigenvectors = np.linalg.eig(symmetric_matrix)
print("Eigenvalues:", eigenvalues)
print("Eigenvectors:\n", eigenvectors)
```

### 136. 计算一维数组的逐元素倒数，并处理零值：

```python
def reciprocal_with_zero_handling(arr):
    reciprocal_arr = np.where(arr != 0, 1 / arr, np.inf)
    return reciprocal_arr

arr = np.array([1, 2, 0, 3, 0, 4])
reciprocal_arr = reciprocal_with_zero_handling(arr)
print(reciprocal_arr)
```

### 137. 创建一个简单的三维数组并沿指定轴计算均值：

```python
three_dimensional = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
mean_along_axis0 = np.mean(three_dimensional, axis=0)
mean_along_axis1 = np.mean(three_dimensional, axis=1)
mean_along_axis2 = np.mean(three_dimensional, axis=2)
print("Mean along Axis 0:\n", mean_along_axis0)
print("Mean along Axis 1:\n", mean_along_axis1)
print("Mean along Axis 2:\n", mean_along_axis2)
```

### 138. 为一维数组中指定范围内的值创建布尔掩码：

```python
arr = np.array([1, 2, 3, 4, 5, 6])
lower_bound = 2
upper_bound = 5
mask = (arr >= lower_bound) & (arr <= upper_bound)
filtered_arr = arr[mask]
print(filtered_arr)
```

### 139. 计算二维数组的逐元素平方根并处理负值：

```python
def safe_sqrt(arr):
    arr[arr < 0] = 0  # 将负值替换为0
    sqrt_arr = np.sqrt(arr)
    return sqrt_arr

matrix = np.array([[1, 4], [-1, 9]])
sqrt_matrix = safe_sqrt(matrix)
print(sqrt_matrix)
```

### 140. 使用NumPy的meshgrid创建具有特定模式的二维数组：

```python
x = np.linspace(-1, 1, 5)
y = np.linspace(-1, 1, 5)
x_grid, y_grid = np.meshgrid(x, y)
result = x_grid ** 2 + y_grid ** 2
print(result)
```

### 141. 计算二维矩阵的行列式并检查其是否可逆：

```python
matrix = np.array([[2, 1], [1, 3]])
determinant = np.linalg.det(matrix)
is_invertible = determinant != 0
print("Determinant:", determinant)
print("Is Invertible:", is_invertible)
```

### 142. 使用自定义核实现简单的二维卷积操作：

```python
def custom_convolution(image, kernel):
    output = np.zeros_like(image)
    k_height, k_width = kernel.shape
    i_height, i_width = image.shape

    for i in range(i_height - k_height + 1):
        for j in range(i_width - k_width + 1):
            output[i, j] = np.sum(image[i:i + k_height, j:j + k_width] * kernel)

    return output

#### 创建一个简单的图像和核
image = np.array([[1, 2, 1], [0, 0, 0], [-1, -2, -1]])
kernel = np.array([[1, 0, -1], [2, 0, -2], [1, 0, -1]])

#### 执行卷积
convolved_image = custom_convolution(image, kernel)
print("Convolved Image:\n", convolved_image)
```

### 143. 计算二维数组的逐元素倒数并处理零值：

```python
def reciprocal_with_zero_handling(arr):
    reciprocal_arr = np.where(arr != 0, 1 / arr, np.inf)
    return reciprocal_arr

matrix = np.array([[1, 2], [0, 3], [0, 0]])
reciprocal_matrix = reciprocal_with_zero_handling(matrix)
print(reciprocal_matrix)
```

### 144. 创建掩码数组以处理一维数组中的无效值：

```python
arr = np.array([1, 2, -999, 4, -999, 6])
mask = arr == -999
masked_arr = np.ma.masked_where(mask, arr)
print(masked_arr)
```

### 145. 查找二维数组中每列的唯一值并计算其出现次数：

```python
matrix = np.array([[1, 2, 3], [2, 3, 4], [3, 4, 5], [2, 3, 4]])
unique_values = [np.unique(matrix[:, i]) for i in range(matrix.shape[1])]
value_counts = [np.bincount(matrix[:, i]) for i in range(matrix.shape[1])]
print("Unique Values for Each Column:", unique_values)
print("Value Counts for Each Column:", value_counts)
```

### 146. 实现带零填充的二维卷积操作：

```python
def convolution_with_padding(image, kernel):
    k_height, k_width = kernel.shape
    i_height, i_width = image.shape
    padding_height = k_height // 2
    padding_width = k_width // 2

    padded_image = np.pad(image, ((padding_height, padding_height),
                                  (padding_width, padding_width)), mode='constant')
    output = np.zeros_like(image)

    for i in range(i_height):
        for j in range(i_width):
            output[i, j] = np.sum(padded_image[i:i + k_height, j:j + k_width] * kernel)

    return output

#### 创建一个简单的图像和核
image = np.array([[1, 2, 1], [0, 0, 0], [-1, -2, -1]])
kernel = np.array([[1, 0, -1], [2, 0, -2], [1, 0, -1]])

#### 执行带填充的卷积
convolved_image = convolution_with_padding(image, kernel)
print("Convoluted Image with Padding:\n", convolved_image)
```

### 147. 计算二维数组中各行之间的逐元素余弦相似度：

```python
from scipy.spatial.distance import cosine

matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
cosine_similarity = np.zeros((matrix.shape[0], matrix.shape[0]))

for i in range(matrix.shape[0]):
    for j in range(i, matrix.shape[0]):
        similarity = 1 - cosine(matrix[i], matrix[j])
        cosine_similarity[i, j] = similarity
        cosine_similarity[j, i] = similarity

print("Cosine Similarity Matrix:\n", cosine_similarity)
```

### 148. 生成指定范围内整数的随机排列：

```python
n = 10
permutation = np.random.permutation(np.arange(1, n + 1))
print("Random Permutation:", permutation)
```

### 149. 计算三维数组的逐元素倒数并处理零值：

```python
def reciprocal_with_zero_handling(arr):
    arr[arr == 0] = 1e-10  # 将零替换为一个很小的值以避免除以零
    reciprocal_arr = 1 / arr
    return reciprocal_arr

tensor = np.array([[[1, 2], [3, 0]], [[0, 5], [6, 7]]])
reciprocal_tensor = reciprocal_with_zero_handling(tensor)
print(reciprocal_tensor)
```

### 150. 为二维数组中指定范围内的值创建掩码并计算其总和：

```python
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
min_val = 3
max_val = 7
mask = (matrix >= min_val) & (matrix <= max_val)
sum_of_masked_values = np.sum(matrix[mask])
print("Sum of Masked Values:", sum_of_masked_values)
```

这些示例展示了NumPy在Python中的广泛功能和应用，包括矩阵运算、图像处理、统计分析等。NumPy是一个功能强大的库，对于科学计算和数据处理至关重要。