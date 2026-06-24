

# Python

数据可视化与操作

100道练习题

## 目录

第1章 引言
1. 目的
2. 关于源代码的执行环境

第2章 初学者篇
1. 从随机数据生成直方图
2. 身高与体重散点图
3. 使用Matplotlib绘制正弦波
4. 创建考试成绩箱线图
5. 相关性矩阵热力图
6. 简单时间序列数据绘图
7. 季度销售额堆叠条形图
8. 使用Python可视化多个函数
9. 人口与GDP气泡图
10. 创建鸢尾花数据集配对图
11. 客户数据3D散点图
12. 创建年龄分布小提琴图
13. 随机数据密度图
14. 创建预算分配环形图
15. 创建用于天气分析的三角函数极坐标图
16. 使用层次数据创建旭日图
17. 财务数据分析瀑布图
18. 销售转化漏斗图
19. 股票价格K线图
20. 创建产品类别树状图
21. 网络流量数据流图
22. 使用弦图可视化网络连接
23. 创建能量流桑基图

第3章 进阶篇
1. 销售数据气泡地图
2. 层次聚类树状图
3. 客户数据分析平行坐标图
4. 从文本数据生成词云
5. 社交网络图可视化
6. 使用Voronoi图可视化空间数据
7. 创建调查结果棒棒糖图
8. 分类数据点图
9. 创建比较数据分析哑铃图
10. 生成分布数据山脊图
11. 混淆矩阵矩阵图
12. 绘制风玫瑰图
13. 绩效目标子弹图
14. 使用时间序列数据创建地平线图
15. 交通数据可视化网络流图
16. 缺失数据可视化热力图
17. 销售趋势分析连接散点图
18. 人口统计数据嵌套饼图
19. 创建销售比较哑铃点图
20. 创建层次数据圆形包装图
21. 生成分布数据蜂群图
22. 分布数据Joy图
23. 相关性矩阵热力图
24. 生成客户满意度分析配对网格图
25. 分类数据分面网格图
26. 绘制线性回归图
27. 创建回归分析残差图
28. 调查数据分类图
29. 创建分类数据条带图
30. 分布数据蜂群图
31. 分类数据因子图
32. 比较点图生成
33. 使用分类数据创建条形图
34. 分类数据计数图
35. 分布数据KDE图
36. 使用Seaborn创建小提琴图
37. 分布数据箱线图可视化
38. 双变量数据联合图
39. Lmplot回归分析
40. 创建客户数据分析配对图
41. 相关性矩阵热力图
42. 多变量数据散点矩阵图
43. 创建平行坐标图
44. 多变量数据分析安德鲁斯曲线图
45. 多变量数据可视化RadViz图
46. 创建时间序列分析滞后图
47. 时间序列数据自相关图
48. 统计数据Bootstrap图
49. 使用Pandas创建六边形分箱图
50. 创建客户数据分析散点矩阵图
51. 使用Pandas生成箱线图
52. 销售数据分析小提琴图
53. 使用Pandas绘制KDE图
54. 使用Pandas创建密度图
55. 使用Pandas进行条形图可视化
56. 使用Pandas创建面积图
57. 使用Pandas创建散点图
58. 使用Plotly进行箱线图可视化
59. 使用Plotly创建小提琴图
60. 使用Plotly创建交互式折线图
61. 使用Plotly进行条形图可视化
62. 使用Plotly创建饼图
63. 使用Plotly创建树状图
64. 使用Plotly绘制漏斗图
65. 使用Plotly创建财务分析瀑布图
66. 使用Plotly生成K线图
67. 使用Plotly创建热力图
68. 使用Plotly绘制等高线图
69. 使用Plotly创建3D散点图
70. 使用Plotly进行客户满意度分析3D曲面图
71. 使用Plotly创建3D折线图
72. 3D网格图可视化
73. 使用Plotly创建3D体积图进行数据可视化
74. 使用Plotly创建销售数据可视化3D锥形图
75. 使用Plotly创建3D流线图
76. 使用Plotly创建3D箱线图
77. 使用Plotly创建3D小提琴图
78. 3D平行坐标图
79. 使用Plotly绘制3D安德鲁斯曲线图

第4章 请求评审评估

附录：执行环境

## 第1章 引言

### 1. 目的

本电子书专为已具备编程基础知识，并希望深入学习使用Python进行数据操作和可视化的读者而设计。
通过100道精心设计的练习题，读者将探索有效数据处理和可视化所需的各种技术和工具。
每道练习都附有源代码和输出结果的详细解释，使学习过程变得简单直观。
本书让读者能够在通勤或短暂休息时轻松扩展知识，运行提供的代码更能加深理解。
无论您是希望提升数据分析技能，还是仅仅寻求实用的编程练习，本书都为您提供了掌握Python数据操作与可视化的全面指南。

### 2. 关于源代码的执行环境

有关本书中源代码所使用的执行环境信息，请参阅书末的附录。

## 第2章 初学者篇

### 1. 从随机数据生成直方图

重要性 ★★★★☆
难度 ★★☆☆☆

你是一名在营销公司工作的数据分析师。公司希望了解其数据库中客户年龄的分布情况。你的任务是创建一个直方图，使用随机生成的年龄数据来可视化这种分布。生成一个包含1000个客户年龄的数据集，假设年龄范围在18到80岁之间。然后，创建一个直方图来可视化这些年龄的分布。确保为直方图添加适当的标签和标题。直方图应有10个分箱。使用matplotlib进行可视化。在代码中生成样本数据。

【数据生成代码示例】

```python
import numpy as np
# 生成随机年龄数据
ages = np.random.randint(18, 81, 1000)
```

【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_8_0.png)

【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
# 生成随机年龄数据
ages = np.random.randint(18, 81, 1000)
# 创建直方图
plt.figure(figsize=(10, 6))
plt.hist(ages, bins=10, edgecolor='black')
# 添加标签和标题
plt.xlabel('年龄')
plt.ylabel('频率')
plt.title('客户年龄分布')
# 显示图表
plt.show()
```

这段代码演示了如何在Python中使用随机生成的数据创建直方图。

让我们逐步分解这个过程：

导入必要的库：
我们导入numpy（作为np）用于生成随机数据。
我们导入matplotlib.pyplot（作为plt）用于创建可视化。

生成随机数据：
我们使用numpy的random.randint()函数生成1000个介于18到80（包含）之间的随机整数。
这模拟了一个客户年龄的数据集。

创建直方图：
我们使用plt.figure(figsize=(10, 6))来设置图表的大小。

plt.hist()是创建直方图的主要函数：
第一个参数是我们的数据（ages）。
bins=10指定我们希望直方图有10个分箱。
edgecolor='black'为每个条形添加黑色轮廓以提高可见性。

添加标签和标题：
plt.xlabel('年龄')为x轴添加标签。
plt.ylabel('频率')为y轴添加标签。
plt.title('客户年龄分布')为图表添加标题。

显示图表：
调用plt.show()来显示最终的直方图。
这段代码有效地可视化了随机生成数据集中年龄的分布。

直方图使我们能够快速查看客户中哪些年龄段最为常见。这种可视化类型在数据分析中至关重要，因为它提供了对数据分布的即时理解，从而可以为营销策略或其他商业决策提供信息。

## 【小知识】

- 直方图是可视化连续数据分布的优秀工具。
- 直方图中的分箱数量会显著影响其解读。分箱太少可能会掩盖重要细节，而分箱太多则可能使整体模式难以辨识。
- Matplotlib 只是 Python 中众多可视化库之一。其他库包括建立在 Matplotlib 之上并提供更高级接口的 Seaborn，以及非常适合交互式可视化的 Plotly。
- 处理真实世界的数据时，通常需要在可视化之前对数据进行清洗和预处理。这可能涉及处理缺失值、移除异常值或转换数据。
- 除了直方图，其他类型的图表如箱线图、小提琴图或核密度估计图也有助于理解数据分布。
- numpy 中的随机种子可以设置，以确保随机数生成的可重复性，这在科学计算和数据分析中至关重要。
- 处理大型数据集时，考虑在可视化之前使用 pandas 等库进行数据操作。
- 在专业环境中，通常的做法是将可视化保存为图像文件（例如 PNG 或 PDF），以便包含在报告或演示文稿中。

### 2. 身高与体重散点图

重要性 ★★★★☆
难度 ★★☆☆☆

一家健身中心希望分析其客户身高与体重之间的关系，以提供更好的个性化训练计划。你的任务是创建一个散点图来可视化这种关系。生成一个包含 100 名客户的样本数据集，每位客户都有随机的身高（单位：厘米）和体重（单位：千克）。使用 Python 创建这个散点图。

### 【数据生成代码示例】

```python
import random
import pandas as pd
import numpy as np
np.random.seed(42)
height = [random.uniform(150, 200) for _ in range(100)]
weight = [random.uniform(50, 100) for _ in range(100)]
data = pd.DataFrame({'Height': height, 'Weight': weight})
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_12_0.png)

### 【代码答案】

```python
import matplotlib.pyplot as plt
import pandas as pd
import random
import numpy as np
np.random.seed(42)
height = [random.uniform(150, 200) for _ in range(100)]
weight = [random.uniform(50, 100) for _ in range(100)]
data = pd.DataFrame({'Height': height, 'Weight': weight})
plt.scatter(data['Height'], data['Weight'], alpha=0.6)
plt.title('Scatter Plot of Height vs Weight')
plt.xlabel('Height (cm)')
plt.ylabel('Weight (kg)')
plt.grid(True)
plt.show()
```

该代码首先导入必要的库，包括用于绘图的 matplotlib.pyplot、用于数据操作的 pandas，以及用于生成随机数据的 random 和 numpy。为确保可重复性，使用了 `np.random.seed(42)`。身高和体重列表是通过列表推导式生成的，为 100 位客户中的每一位生成指定范围内的随机值。然后，使用这些数据创建一个 pandas DataFrame。散点图使用 `plt.scatter()` 创建，该函数接受身高和体重数据作为输入。点的透明度通过 `alpha` 参数设置。随后，通过添加标题、x 轴标签、y 轴标签和网格线来定制图表，以提高可读性。最后，`plt.show()` 显示图表。

### 【小知识】

- 散点图广泛用于可视化两个定量变量之间的关系。
- 它们可以帮助识别数据中的模式、趋势和可能的相关性。
- 在本例中，检查散点图可以揭示身高和体重之间是否存在任何相关性，这可以为制定个性化健身计划提供决策依据。

### 3. 使用 Matplotlib 绘制正弦波

重要性 ★★★★☆
难度 ★★☆☆☆

一个当地气象站希望可视化一天中的温度波动。他们要求你创建一个正弦波图，代表典型的每日温度模式。你的任务是使用 numpy 生成一个正弦波，然后使用 matplotlib 绘制它。x 轴应代表一天中的 24 小时，y 轴应代表摄氏温度。正弦波的振幅应为 5°C，并以 20°C 为中心。请在代码中创建输入数据，并生成一个清晰、标注完整的图表。确保包含适当的标题和轴标签。

### 【数据生成代码示例】

```python
import numpy as np
x = np.linspace(0, 24, 100)
y = 5 * np.sin(2 * np.pi * x / 24) + 20
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_15_0.png)

### 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(0, 24, 100)
y = 5 * np.sin(2 * np.pi * x / 24) + 20
plt.figure(figsize=(10, 6))
plt.plot(x, y)
plt.title('Daily Temperature Fluctuation')
plt.xlabel('Time (hours)')
plt.ylabel('Temperature (°C)')
plt.grid(True)
plt.xticks(np.arange(0, 25, 4))
plt.ylim(10, 30)
plt.show()
```

此代码演示了如何在 Python 中使用 numpy 和 matplotlib 创建正弦波图。

让我们分解代码并详细解释每个部分：

导入必要的库：
- numpy (as np)：用于数值运算和创建数组。
- matplotlib.pyplot (as plt)：用于创建图表和可视化。

创建输入数据：
- `np.linspace(0, 24, 100)`：此函数在 0 到 24 之间生成 100 个均匀分布的点，代表一天中的小时。
- 正弦波方程：`5 * np.sin(2 * np.pi * x / 24) + 20`
  - `5`：正弦波的振幅（温度变化）
  - `np.sin()`：numpy 中的正弦函数
  - `2 * np.pi * x / 24`：调整正弦波，使其在 24 小时内完成一个周期
  - `20`：将正弦波垂直平移，使其以 20°C 为中心

创建图表：
- `plt.figure(figsize=(10, 6))`：设置图表大小
- `plt.plot(x, y)`：绘制数据点
- `plt.title()`：为图表添加标题
- `plt.xlabel()` 和 `plt.ylabel()`：为 x 轴和 y 轴添加标签
- `plt.grid(True)`：为图表添加网格以提高可读性
- `plt.xticks(np.arange(0, 25, 4))`：将 x 轴刻度设置为每 4 小时间隔
- `plt.ylim(10, 30)`：将 y 轴范围设置为 10°C 到 30°C
- `plt.show()`：显示图表

此代码有效地使用正弦波可视化了每日温度波动。生成的图表显示了温度在 24 小时内的变化情况，峰值出现在中点（12 小时），谷值出现在一天的开始/结束。这种表示是每日温度变化的简化模型，对于理解天气数据的一般模式很有用。

### 【小知识】

- 正弦波是许多自然现象的基础，包括声波、光波和交流电。
- 在气象学中，虽然每日温度模式通常可以用正弦波近似，但由于云量、降水和风等因素，实际的温度波动通常更为复杂。
- Matplotlib 是 Python 中最受欢迎的绘图库之一，提供类似 MATLAB 的接口，用于创建各种静态、动画和交互式可视化。
- 本例中使用 numpy 展示了其在处理数学运算方面的强大能力，尤其是在处理大型数据数组时。
- 在更高级的天气建模中，傅里叶分析（涉及将信号分解为正弦和余弦分量）通常用于分析和预测较长时间内的温度模式。

### 4. 创建考试成绩箱线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名在学区工作的数据分析师。校长要求你分析不同班级学生的考试成绩，以比较他们的表现。你的任务是创建一个箱线图，可视化每个班级考试成绩的分布。数据包括三个班级的考试成绩：A 班、B 班和 C 班。每个班有 30 名学生。成绩范围为 0 到 100 分。你的目标是：
- 为三个班级生成样本数据。
- 使用 matplotlib 创建一个箱线图，比较三个班级的考试成绩。
- 正确地将 x 轴标签设置为班级名称，y 轴标签设置为“考试成绩”。
- 为图表添加标题：“各班级考试成绩比较”。
- 显示图表。

编写一个 Python 脚本来完成这些任务。确保使用适当的数据结构和 matplotlib 函数来创建一个信息丰富且视觉吸引力强的箱线图。

### 【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
class_a = np.random.normal(75, 10, 30).clip(0, 100)
class_b = np.random.normal(70, 15, 30).clip(0, 100)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_20_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(42)
# Generate sample data for three classes
class_a = np.random.normal(75, 10, 30).clip(0, 100)
class_b = np.random.normal(70, 15, 30).clip(0, 100)
class_c = np.random.normal(80, 8, 30).clip(0, 100)
# Combine data into a list
data = [class_a, class_b, class_c]
# Create the box plot
fig, ax = plt.subplots(figsize=(10, 6))
box_plot = ax.boxplot(data, labels=['Class A', 'Class B', 'Class C'], patch_artist=True)
# Customize the box plot colors
colors = ['lightblue', 'lightgreen', 'lightpink']
[box_plot['boxes'][i].set_facecolor(colors[i]) for i in range(len(colors))]
# Set labels and title
ax.set_xlabel('Classes')
ax.set_ylabel('Exam Scores')
ax.set_title('Comparison of Exam Scores Across Classes')
# Add grid lines for better readability
ax.yaxis.grid(True, linestyle='--', alpha=0.7)
# Display the plot
plt.tight_layout()
plt.show()
```

这个Python脚本创建了一个箱线图，用于比较三个不同班级的考试成绩。

让我们分解代码并解释数据处理和可视化的步骤：

**数据生成：**
我们使用NumPy的随机数生成功能为三个班级创建合成的考试分数。
`np.random.normal()`函数生成正态分布的随机数。
对于每个班级，我们指定了平均分、标准差和学生人数（30人）。
`.clip(0, 100)`方法确保所有分数都在0到100之间。

**数据结构：**
每个班级的考试分数存储在单独的NumPy数组中。
然后将这些数组合并到一个名为`data`的列表中，以便于绘图。

**创建图表：**
我们使用matplotlib创建箱线图。
`fig, ax = plt.subplots(figsize=(10, 6))`创建一个指定大小的新图形和坐标轴。
`ax.boxplot()`用于创建箱线图，并传入我们的数据列表。

**自定义图表：**
我们使用`boxplot()`中的`labels`参数为每个箱子设置标签。
`patch_artist=True`参数允许我们为箱子着色。
我们定义一个颜色列表，并使用列表推导式设置每个箱子的填充颜色。

**添加标签和标题：**
`ax.set_xlabel()`和`ax.set_ylabel()`用于标记x轴和y轴。
`ax.set_title()`为图表添加标题。

**增强可读性：**
我们使用`ax.yaxis.grid()`添加水平网格线，以便更容易读取分数值。

**显示图表：**
`plt.tight_layout()`调整图表布局以防止重叠。
`plt.show()`显示最终的图表。

这个箱线图提供了三个班级考试分数分布的视觉比较。
每个箱子代表一个班级，显示了中位数、四分位数和潜在的异常值。
不同的颜色使得一眼就能轻松区分各个班级。

## 【冷知识】

- 箱线图，也称为箱须图，由John Tukey在1970年作为探索性数据分析的一部分引入。
- 在箱线图中，箱子代表四分位距（IQR），包含中间50%的数据。
- 箱子内部的线代表中位数，而须通常延伸到1.5倍的IQR。
- 超出须的点通常被视为异常值，并单独绘制。
- 箱线图对于比较组间分布和识别数据偏度特别有用。
- 虽然这里使用了matplotlib，但其他Python库如Seaborn可以用更少的代码创建箱线图。
- 在教育数据分析中，箱线图经常用于比较不同组（如班级、学校或人口统计类别）的测试分数。
- `np.random.seed()`函数用于确保随机数生成的可重复性，这对于科学和教育演示至关重要。

### 5. 相关性矩阵热力图

重要性：★★★★☆
难度：★★★☆☆

你是一家零售公司的数据分析师，你获得了一个包含各种销售指标的数据集。你的任务是创建一个相关性矩阵的热力图，以识别不同指标之间的关系。这将帮助公司理解哪些指标密切相关并可能相互影响。
生成一个包含至少五个不同销售指标的样本数据集，并使用Python创建相关性矩阵的热力图。热力图应清晰地显示指标之间的相关性值。
使用以下代码生成样本数据集：

```python
# 【数据生成代码示例】
import pandas as pd
import numpy as np
np.random.seed(0)
data = pd.DataFrame({
    'Sales': np.random.rand(100) * 1000,
    'Profit': np.random.rand(100) * 500,
    'Discount': np.random.rand(100) * 50,
    'Customer_Age': np.random.randint(18, 70, size=100),
    'Customer_Satisfaction': np.random.randint(1, 10, size=100)
})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_25_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(0)
data = pd.DataFrame({
    'Sales': np.random.rand(100) * 1000,
    'Profit': np.random.rand(100) * 500,
    'Discount': np.random.rand(100) * 50,
    'Customer_Age': np.random.randint(18, 70, size=100),
    'Customer_Satisfaction': np.random.randint(1, 10, size=100)
})
correlation_matrix = data.corr()
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm')
plt.title('Heatmap of Correlation Matrix')
plt.show()
```

要创建相关性矩阵的热力图，请按照以下步骤操作：
导入必要的库：你需要pandas进行数据操作，numpy进行数值运算，seaborn创建热力图，以及matplotlib显示图表。
生成样本数据集：该数据集包含五个指标：'Sales'、'Profit'、'Discount'、'Customer_Age'和'Customer_Satisfaction'。使用numpy为每个指标生成随机值。
计算相关性矩阵：使用pandas的`corr()`方法计算数据集的相关性矩阵。该矩阵显示了每对指标之间的相关系数。
创建热力图：使用seaborn的`heatmap()`函数创建热力图。`annot=True`参数将相关性值添加到热力图单元格中，`cmap='coolwarm'`设置颜色方案。
显示热力图：使用matplotlib的`show()`函数显示热力图。标题使用`plt.title()`设置。
这个过程有助于可视化不同指标之间的关系，更容易识别哪些指标呈正相关或负相关。

## 【冷知识】

- 相关系数：相关系数的范围是-1到1。接近1的值表示强正相关，而接近-1的值表示强负相关。接近0的值表示没有相关性。
- 热力图颜色方案：热力图中使用的颜色方案会显著影响其可读性。常见的方案包括'coolwarm'、'viridis'和'plasma'。根据数据分布和受众偏好，每种方案都有其优势。
- Seaborn库：Seaborn建立在Matplotlib之上，提供了一个高级接口来绘制美观且信息丰富的统计图形。它对于可视化复杂数据集特别有用。

### 6. 简单时间序列数据绘图

重要性：★★★★☆
难度：★★☆☆☆

你是一家零售公司的数据分析师。你的经理要求你分析过去12个月的销售数据，并将其可视化以识别任何趋势或模式。使用Python创建一个时间序列图来显示销售数据。
在代码中生成销售数据。
x轴应代表月份，y轴应代表销售额。
确保图表清晰且标签完整。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
months = pd.date_range(start='2023-01-01', periods=12, freq='M')
sales = np.random.randint(1000, 5000, size=12)
data = pd.DataFrame({'Month': months, 'Sales': sales})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_29_0.png)

## 【代码答案】

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

months = pd.date_range(start='2023-01-01', periods=12, freq='M')
sales = np.random.randint(1000, 5000, size=12)
data = pd.DataFrame({'Month': months, 'Sales': sales})

plt.figure(figsize=(10, 5))
plt.plot(data['Month'], data['Sales'], marker='o', linestyle='-', color='b')
plt.title('Monthly Sales Data')
plt.xlabel('Month')
plt.ylabel('Sales')
plt.grid(True)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

要在Python中创建时间序列图，我们使用matplotlib库，这是一个强大的数据可视化工具。首先，我们导入必要的库：用于绘图的matplotlib.pyplot，用于处理数据的pandas，以及用于生成随机销售数据的numpy。我们使用`pd.date_range`生成代表过去12个月的日期范围，并使用`np.random.randint`创建随机销售数字。这些数据被组合成一个DataFrame以便于操作。在绘图部分，我们使用`plt.plot`创建折线图，指定x轴和y轴的数据。我们添加了标题、坐标轴标签和网格线以提高可读性。`plt.xticks(rotation=45)`命令旋转x轴标签以防止重叠。最后，`plt.tight_layout()`确保图表元素适合图形区域，`plt.show()`显示图表。

## 【小知识】

- 时间序列分析在金融、经济和零售等多个领域至关重要，用于理解趋势和进行预测。
- matplotlib库具有高度可定制性，允许进行详细和复杂的可视化。
- pandas经常与matplotlib结合使用，因为它简化了数据操作和绘图准备工作。
- 使用numpy生成随机数据是创建用于测试和演示目的的样本数据集的常见做法。

### 7. 季度销售堆叠条形图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你创建一个堆叠条形图，以可视化2023年三种不同产品（产品A、产品B和产品C）的季度销售情况。数据应在代码中生成。你的任务是编写一个Python脚本来生成这些数据，然后创建一个堆叠条形图来展示它。

图表应包含：

- x轴代表季度（Q1、Q2、Q3、Q4）。
- y轴代表销售额。
- 每种产品使用不同的颜色。
- 一个图例来区分不同的产品。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np

quarters = ['Q1', 'Q2', 'Q3', 'Q4']
products = ['Product A', 'Product B', 'Product C']
data = {product: np.random.randint(1000, 5000, size=4) for product in products}
data['Quarter'] = quarters
df = pd.DataFrame(data)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_32_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

quarters = ['Q1', 'Q2', 'Q3', 'Q4']
products = ['Product A', 'Product B', 'Product C']
data = {product: np.random.randint(1000, 5000, size=4) for product in products}
data['Quarter'] = quarters
df = pd.DataFrame(data)

fig, ax = plt.subplots()
ax.bar(df['Quarter'], df['Product A'], label='Product A')
ax.bar(df['Quarter'], df['Product B'], bottom=df['Product A'], label='Product B')
ax.bar(df['Quarter'], df['Product C'], bottom=df['Product A']+df['Product B'], label='Product C')
ax.set_xlabel('Quarters')
ax.set_ylabel('Sales Amount')
ax.set_title('Quarterly Sales of Products in 2023')
ax.legend()
plt.show()
```

要创建季度销售的堆叠条形图，我们首先生成数据。我们使用numpy库为三个产品在四个季度内创建随机销售数据。数据存储在一个字典中，然后转换为pandas DataFrame以便于操作。接下来，我们使用matplotlib库创建堆叠条形图。我们使用`plt.subplots()`初始化一个图形和坐标轴。然后，我们使用`ax.bar()`函数绘制每个产品的销售数据。`bottom`参数用于将条形图堆叠在一起。例如，产品B的销售额堆叠在产品A之上，产品C则堆叠在两者之上。我们为x轴和y轴设置标签，并为图表添加标题。最后，我们添加一个图例来区分不同的产品，并使用`plt.show()`显示图表。

### 【小知识】

- 堆叠条形图对于比较类别的总值以及每个类别对总量的个体贡献非常有用。
- pandas库广泛用于Python中的数据操作和分析，使其成为准备可视化数据的强大工具。
- matplotlib是Python中最流行的绘图库之一，以其灵活性和广泛的自定义选项而闻名。

### 8. 使用Python可视化多个函数

重要性 ★★★★☆
难度 ★★★☆☆

你是一家可再生能源公司的数据分析师。公司希望比较不同类型太阳能电池板在24小时内的发电量。你获得了三种类型太阳能电池板的数据：单晶硅、多晶硅和薄膜。你的任务是创建一个多线图，可视化这三种类型太阳能电池板从0到24小时的发电量。

数据应在你的代码中使用以下准则生成：

- 时间范围：0到24小时（x轴）
- 发电量范围：0到100瓦（y轴）
- 单晶硅电池板：效率最高，在中午左右达到峰值。
- 多晶硅电池板：效率略低于单晶硅。
- 薄膜电池板：效率较低，但全天更稳定。

创建一个Python脚本来生成这些数据，并绘制一个满足以下要求的多线图：

- 使用适当的数据操作和可视化库。
- 生成从0到24小时每小时的数据点。
- 在图表上创建三条线，每种太阳能电池板一条。
- 包含一个图例来标识每条线。
- 将x轴标记为“时间（小时）”，y轴标记为“发电量（瓦）”。
- 为图表提供一个合适的标题。
- 使用不同的颜色和/或线型来区分三种类型的电池板。
- 你的代码应高效、注释良好，并遵循Python最佳实践。

### 【数据生成代码示例】

```python
import numpy as np

hours = np.arange(25)
monocrystalline = 100 * np.sin(np.pi * hours / 24) ** 2
polycrystalline = 90 * np.sin(np.pi * hours / 24) ** 2
thin_film = 70 + 20 * np.sin(np.pi * hours / 24) ** 2
data = np.column_stack((hours, monocrystalline, polycrystalline, thin_film))
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_37_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt

# 生成时间数据
hours = np.arange(25)

# 为每种电池板类型生成发电量数据
monocrystalline = 100 * np.sin(np.pi * hours / 24) ** 2
polycrystalline = 90 * np.sin(np.pi * hours / 24) ** 2
thin_film = 70 + 20 * np.sin(np.pi * hours / 24) ** 2

# 创建图表
plt.figure(figsize=(12, 6))
plt.plot(hours, monocrystalline, 'r-', label='Monocrystalline')
plt.plot(hours, polycrystalline, 'b--', label='Polycrystalline')
plt.plot(hours, thin_film, 'g-.', label='Thin-film')

# 自定义图表
plt.title('Solar Panel Power Output Over 24 Hours')
plt.xlabel('Time (hours)')
plt.ylabel('Power Output (watts)')
plt.legend()
plt.grid(True)

# 显示图表
plt.show()
```

这个Python脚本创建了一个多线图，用于可视化三种不同类型太阳能电池板在24小时内的发电量。

让我们分解代码并详细解释每个部分：

**导入必要的库：**

- numpy (as np)：用于高效的数值运算和数组操作。
- matplotlib.pyplot (as plt)：用于创建图表并自定义其外观。

**数据生成：**

我们使用numpy的`arange`函数创建一个从0到24（包含）的小时数组。

对于每种类型的太阳能电池板，我们使用numpy的`sin`函数和逐元素运算生成发电量数据：

- 单晶硅：效率最高，建模为完美的正弦波平方，在峰值时达到100瓦。
- 多晶硅：效率略低，建模类似但峰值为90瓦。
- 薄膜：输出更稳定，建模为以70瓦为基础并增加20瓦峰值的正弦波平方。

**创建图表：**

`plt.figure(figsize=(12, 6))`：创建一个宽度为12英寸、高度为6英寸的新图形。
`plt.plot()`：此函数被调用了三次，每种太阳能电池板类型调用一次。它将小时数绘制在x轴上，将对应的功率输出绘制在y轴上。
第一个参数是x轴数据（小时）。
第二个参数是y轴数据（每种电池板类型的功率输出）。
第三个参数是一个字符串，用于指定颜色和线型：
`'r-'`：红色实线，代表单晶硅电池板
`'b--'`：蓝色虚线，代表多晶硅电池板
`'g-.'`：绿色点划线，代表薄膜电池板
`label`参数为每条线分配一个名称，用于图例。

自定义绘图：
`plt.title()`：设置图表标题。
`plt.xlabel()` 和 `plt.ylabel()`：分别为x轴和y轴添加标签。
`plt.legend()`：为绘图添加图例，使用在`plt.plot()`调用中指定的标签。
`plt.grid(True)`：为绘图添加网格线，以便于读取数值。

显示绘图：
`plt.show()`：此函数显示绘图。

这段代码演示了Python数据可视化的几个关键概念：
- 使用numpy进行高效的数据生成和操作
- 使用matplotlib创建多线图
- 自定义绘图外观（颜色、线型、标签、标题、图例、网格）
- 使用数学函数对现实世界现象（太阳能电池板效率）进行建模

生成的图表有效地比较了三种类型太阳能电池板的功率输出，便于直观分析它们全天的性能表现。

## 【趣味知识】

- 太阳能电池板的效率通常以转换为电能的太阳能量百分比来衡量。单晶硅电池板通常效率最高，某些型号的效率可超过22%。
- 太阳能电池板的功率输出受多种因素影响，包括温度、遮挡和阳光角度。这就是为什么我们图表中的曲线不是完美的半圆形。
- 薄膜太阳能电池板虽然效率较低，但在弱光条件和高温环境下，其性能可能优于晶体硅电池板。
- 太阳能发电的峰值时间通常在太阳正午前后，这就是为什么我们的模拟数据在12小时处达到峰值。
- 本例中使用的Python matplotlib库基于MATLAB的绘图接口。它最初是为了一群神经影像学研究人员，作为使Python更像MATLAB的补丁而开发的。
- 用于生成我们数据的正弦函数是一个基本的三角函数，每2π弧度重复一次。通过操作这个函数（对其平方并调整其振幅和偏移量），我们可以模拟各种自然现象，包括太阳能发电的每日周期。
- 在实际应用中，会使用更复杂的模型来预测太阳能电池板的输出，同时考虑天气状况、电池板朝向和地理位置等因素。

### 9. 人口与GDP气泡图

重要性 ★★★★☆
难度 ★★★☆☆

一家跨国公司正在评估潜在的扩张市场。他们根据各国的人口和GDP进行考量。
你的任务是生成一个气泡图，以可视化不同国家人口与GDP之间的关系。
气泡的大小应代表人口规模。
使用以下数据集：
国家：['Country A', 'Country B', 'Country C', 'Country D', 'Country E']
人口（百万）：[50, 80, 120, 60, 90]
GDP（十亿美元）：[500, 700, 1500, 800, 1000]

### 【数据生成代码示例】

```python
## 创建气泡图数据
import pandas as pd
countries=['Country A', 'Country B', 'Country C', 'Country D', 'Country E']
population=[50, 80, 120, 60, 90]
gdp=[500, 700, 1500, 800, 1000]
data=pd.DataFrame({'Country': countries, 'Population': population, 'GDP': gdp})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_42_0.png)

## 【代码答案】

```python
## 导入所需库
import pandas as pd
import matplotlib.pyplot as plt
## 创建气泡图数据
countries=['Country A','Country B','Country C','Country D','Country E']
population=[50,80,120,60,90]
gdp=[500,700,1500,800,1000]
data=pd.DataFrame({'Country': countries, 'Population': population, 'GDP': gdp})
## 创建气泡图
plt.scatter(data['GDP'],data['Population'],s=[pop*10 for pop in data['Population']],alpha=0.5)
for i in range(len(data)):
    plt.text(data['GDP'][i],data['Population'][i],data['Country'][i],fontsize=9)
plt.title('Population vs GDP Bubble Chart')
plt.xlabel('GDP (in billion USD)')
plt.ylabel('Population (in millions)')
plt.grid(True)
plt.show()
```

本练习涉及创建一个气泡图，以可视化不同国家人口与GDP之间的关系。
首先，我们导入必要的库：pandas用于数据操作，matplotlib用于绘图。
我们使用pandas创建一个DataFrame，包含提供的数据，列出国家、其人口和GDP。人口数据将用于确定气泡的大小。
使用matplotlib的scatter函数创建气泡图。x轴代表GDP，y轴代表人口。气泡的大小（s参数）设置为与人口成比例，alpha值使气泡半透明。
一个循环为每个气泡添加文本标签，在对应的（GDP，人口）坐标处显示国家名称。
为图表添加标题和标签以提高可读性，并启用网格线以便于解读。最后，`plt.show()`显示图表。
此问题帮助用户练习数据可视化，特别是创建和自定义气泡图，这对于同时比较多个变量非常有用。

## 【趣味知识】

气泡图是散点图的一种变体，其中数据的第三个维度通过标记的大小来显示。它们在需要展示三个不同度量之间关系的情况下特别有用。例如，在商业中，它们可用于绘制财务数据，如收入、利润和市场份额，提供绩效的多维视图。此外，气泡图有助于识别复杂数据集中的模式、趋势和异常值，使其成为数据分析和演示中的宝贵工具。

### 10. 创建鸢尾花数据集配对图

重要性 ★★★★☆
难度 ★★★☆☆

你正在一家植物研究组织担任数据分析师。
你的任务是分析著名的鸢尾花数据集，以理解不同特征之间的关系。
具体来说，你需要创建一个配对图来可视化这些关系。
使用鸢尾花数据集，生成一个配对图，以显示花萼长度、花萼宽度、花瓣长度和花瓣宽度之间的关系。
确保为数据集中的不同物种使用不同的颜色编码。

### 【数据生成代码示例】

```python
import pandas as pd
from seaborn import load_dataset
df = load_dataset('iris')
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_46_0.png)

## 【代码答案】

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
df = sns.load_dataset('iris')
sns.pairplot(df, hue='species')
plt.show()
```

首先，导入必要的库：pandas用于数据操作，seaborn用于创建配对图，matplotlib用于显示绘图。
使用seaborn的`load_dataset`函数直接加载鸢尾花数据集，这简化了流程。
使用seaborn的`pairplot`函数创建配对图，将`'hue'`参数设置为`'species'`，以便为不同物种使用不同的颜色编码。
最后，调用`plt.show()`来显示绘图。此函数在某些环境中是渲染绘图所必需的。
配对图提供了一个散点图矩阵，显示数据集中每对特征之间的关系。
矩阵的对角线显示每个特征的分布。按物种进行颜色编码有助于识别物种之间的模式和差异。

### 【趣味知识】

鸢尾花数据集由英国生物学家和统计学家罗纳德·费舍尔在其1936年的论文《分类学问题中多重测量的使用》中引入。它包含150个鸢尾花观测值，具有四个特征：花萼长度、花萼宽度、花瓣长度和花瓣宽度，涵盖三个物种：山鸢尾、变色鸢尾和维吉尼亚鸢尾。
由于其简单性和明确的类别，该数据集被广泛用作机器学习和数据可视化练习的入门数据集。

### 11. 客户数据的三维散点图

重要性 ★★★★☆
难度 ★★★☆☆

一家零售公司希望将其客户数据可视化在三维空间中，以更好地理解客户年龄、年消费额和忠诚度积分之间的关系。
你的任务是使用Python创建一个三维散点图来表示这些数据。
公司向你提供了以下要求：
生成100名客户的随机数据，包含以下属性：
年龄：18至80岁之间
年消费额：100至10,000美元之间
忠诚度积分：0至1000分之间
创建一个三维散点图，其中：
X轴代表年龄
Y轴代表年消费额
Z轴代表忠诚度积分
每个点应代表一名客户。
根据年龄组使用不同的颜色表示点：
18-30岁：红色
31-50岁：绿色
51-80岁：蓝色
为图表添加适当的标签、标题和图例。
确保图表视觉上吸引人且易于解读。
你的代码应包含数据生成和可视化，并在单个脚本中完成。
重点关注Python中高效的数据处理和可视化技术。

【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
age = np.random.randint(18, 81, 100)
spending = np.random.uniform(100, 10001, 100)
loyalty = np.random.randint(0, 1001, 100)
```

# 【图表答案】

随机点的三维散点图

![](img/80effc19d3cefe34248d5c16bd393fc1_50_0.png)

# 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
np.random.seed(42)
age = np.random.randint(18, 81, 100)
spending = np.random.uniform(100, 10001, 100)
loyalty = np.random.randint(0, 1001, 100)
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')
# 根据年龄组定义颜色
colors = ['red' if a <= 30 else 'green' if a <= 50 else 'blue' for a in age]
scatter = ax.scatter(age, spending, loyalty, c=colors, s=50, alpha=0.6)
ax.set_xlabel('Age')
ax.set_ylabel('Annual Spending ($)')
ax.set_zlabel('Loyalty Points')
ax.set_title('3D Scatter Plot of Customer Data')
# 创建图例
legend_elements = [plt.Line2D(, , marker='o', color='w', label='18-30', markerfacecolor='r', markersize=10),
plt.Line2D(, , marker='o', color='w', label='31-50', markerfacecolor='g', markersize=10),
plt.Line2D(, , marker='o', color='w', label='51-80', markerfacecolor='b', markersize=10)]
ax.legend(handles=legend_elements, title='Age Groups')
plt.tight_layout()
plt.show()
```

这段代码创建了一个三维散点图，用于可视化基于年龄、年消费额和忠诚度积分的客户数据。

让我们分解代码并解释关键概念：

数据生成：
我们使用NumPy的随机函数为100名客户生成数据。
`np.random.randint()` 用于年龄和忠诚度积分（整数值）。
`np.random.uniform()` 用于年消费额（浮点值）。
`np.random.seed(42)` 确保随机数据的可复现性。

导入库：
NumPy (`np`) 用于数值运算和数据生成。
Matplotlib (`plt`) 用于创建图表。
`mpl_toolkits.mplot3d` 中的 `Axes3D` 用于三维绘图功能。

创建三维图表：
`fig = plt.figure(figsize=(10, 8))` 创建一个指定大小的新图形。
`ax = fig.add_subplot(111, projection='3d')` 向图形添加一个三维子图。

颜色分配：
我们使用列表推导式根据年龄组分配颜色。
这为每个客户创建了一个颜色字符串列表（'red'、'green' 或 'blue'）。

绘制数据：
`ax.scatter()` 用于创建三维散点图。
它接受 x、y 和 z 坐标（年龄、消费额、忠诚度）以及颜色列表。
`s=50` 设置标记的大小，`alpha=0.6` 使其略微透明。

设置标签和标题：
`ax.set_xlabel()`、`ax.set_ylabel()` 和 `ax.set_zlabel()` 设置轴标签。
`ax.set_title()` 设置图表标题。

创建图例：
我们使用 `plt.Line2D()` 创建自定义图例元素。
每个元素代表一个年龄组及其对应的颜色。
`ax.legend()` 将带有标题的图例添加到图表中。

最终化并显示图表：
`plt.tight_layout()` 调整图表布局以防止重叠。
`plt.show()` 显示最终图表。

这段代码演示了Python数据可视化中的几个重要概念：
使用Matplotlib进行三维绘图
使用NumPy生成随机数据
根据条件对数据点进行颜色编码
创建自定义图例
正确标注轴和设置图表标题
最终的可视化结果可以轻松解读客户年龄、消费额和忠诚度积分之间的关系，颜色编码提供了额外的信息维度。

【冷知识】

- 三维散点图对于可视化三个变量之间的关系很有用，但当数据集很大时可能会变得杂乱。
- Matplotlib的三维绘图功能是在2010年发布的1.0.0版本中引入的。
- `mpl_toolkits.mplot3d` 模块作为Matplotlib二维绘图功能的扩展，提供了三维绘图工具。
- 使用三维图表时，考虑视角很重要，因为根据视角的不同，某些数据点可能会被遮挡。
- 散点图中的 `alpha` 参数控制点的透明度，这有助于可视化重叠的数据点。
- 列表推导式（如此示例中用于颜色分配）是Python中创建列表的一种强大而简洁的方式，通常比传统的for循环更高效。
- `numpy.random.seed()` 函数对于科学计算和数据科学中的可复现性至关重要，确保随机数生成可以在不同运行或不同用户之间复制。
- 虽然三维图表在视觉上可能很吸引人，但它们并不总是传达信息的最有效方式。有时，根据数据和你想传达的信息，多个二维图表或其他可视化技术可能更合适。

### 12. 创建年龄分布的提琴图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名数据分析师，为一家希望可视化其客户年龄分布的公司工作。目标是创建一个提琴图以更好地理解分布情况。使用以下步骤生成一个合成年龄数据集，然后创建提琴图。
确保年龄范围在18到70岁之间，并且有200个数据点。
编写必要的代码来生成数据并创建图表。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
# 创建一个年龄范围在18到70岁之间，包含200个数据点的合成数据集
ages = np.random.randint(18, 71, 200)
# 转换为DataFrame以便于操作
data = pd.DataFrame({'Age': ages})
data.head()
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_56_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 创建一个年龄范围在18到70岁之间，包含200个数据点的合成数据集
ages = np.random.randint(18, 71, 200)

# 转换为DataFrame以便于操作
data = pd.DataFrame({'Age': ages})

# 绘制提琴图
plt.figure(figsize=(10, 6))
sns.violinplot(x=data['Age'])
plt.title('Age Distribution of Customers')
plt.xlabel('Age')
plt.show()
```

本练习旨在教读者如何使用Python创建提琴图。
首先，使用NumPy的randint函数生成代表18至70岁客户年龄的合成数据。
然后将这些数据转换为pandas DataFrame，以便于操作。
为了可视化，使用了Seaborn库，因为它简单且具有强大的绘图功能。
提琴图是箱线图和核密度图的组合，显示了数据的分布形状。
`plt.figure` 函数用于设置图表的大小。
`sns.violinplot` 函数创建提琴图，`plt.title` 和 `plt.xlabel` 分别用于设置图表标题和x轴标签。
最后，`plt.show` 显示图表。

【冷知识】

- 提琴图对于比较多个类别或分布特别有用。
- 它们不仅像箱线图一样显示汇总统计信息，还显示数据在不同值处的密度。
- Seaborn的 `violinplot` 函数自动结合了箱线图和核密度估计，提供了数据的全面视图。

### 13. 随机数据的密度图

重要性 ★★★★☆
难度 ★★☆☆☆

你是一家营销公司的数据分析师。你的经理希望可视化最近一次调查中客户年龄的分布，以便更好地了解年龄人口结构。
为了练习，请生成一个随机的客户年龄数据集，并创建一个密度图来可视化其分布。年龄应呈正态分布，均值为35，标准差为10。
请提供生成随机数据和密度图的代码。

【数据生成代码示例】

```
import numpy as np
np.random.seed(0)
ages = np.random.normal(35, 10, 1000)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_59_0.png)

# 【代码答案】

```
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(0)
ages = np.random.normal(35, 10, 1000)
plt.figure(figsize=(10, 6))
sns.kdeplot(ages, shade=True)
plt.title('Density Plot of Customer Ages')
plt.xlabel('Age')
plt.ylabel('Density')
plt.grid(True)
plt.show()
```

首先，我们导入必要的库：numpy用于数据生成，matplotlib和seaborn用于绘图。
我们使用`np.random.seed(0)`设置随机种子，以确保随机数据的可复现性。
接下来，我们使用`np.random.normal(35, 10, 1000)`生成1000个遵循均值为35、标准差为10的正态分布的随机年龄。
我们使用seaborn的`kdeplot`函数创建密度图，并将`shade`参数设置为`True`以填充曲线下方的区域。
然后，我们分别使用`plt.title`、`plt.xlabel`和`plt.ylabel`设置图表的标题、x轴标签和y轴标签。
最后，我们使用`plt.grid(True)`启用网格以提高可读性，并使用`plt.show()`显示图表。

# 【小知识】

- 密度图对于可视化数据分布和识别模式或异常非常有用。
- 它们提供了直方图的平滑版本，有助于理解底层分布，而没有直方图的分箱效应。
- Seaborn建立在matplotlib之上，提供了一个高级接口来绘制吸引人的统计图形。

### 14. 创建用于预算分配的环形图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家小型初创公司的数据分析师。首席执行官要求你创建一个公司下一财年预算分配的可视化表示。
预算分为五个主要类别：市场营销、研发、运营、人力资源和IT基础设施。
你的任务是使用Python创建一个环形图，清晰地显示每个类别的百分比分配。
首席执行官希望能够快速了解预算在这些关键领域的分配情况。
请编写一个Python脚本，要求：
- 为预算分配创建示例数据
- 使用matplotlib生成环形图
- 在图表内显示每个类别的百分比
- 使用易于区分的配色方案
- 包含图例以便于参考
确保你的代码高效且注释良好。
图表应具有视觉吸引力，并且一目了然易于理解。

【数据生成代码示例】

```
import numpy as np
# Generate sample data for budget allocation
categories = ['Marketing', 'R&D', 'Operations', 'HR', 'IT']
budget_allocation = np.random.randint(1000, 10000, size=5)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_63_0.png)

# 【代码答案】

```
import matplotlib.pyplot as plt
import numpy as np
# Generate sample data for budget allocation
categories = ['Marketing', 'R&D', 'Operations', 'HR', 'IT']
budget_allocation = np.random.randint(1000, 10000, size=5)
# Calculate percentages
total_budget = np.sum(budget_allocation)
percentages = [round((x/total_budget)*100, 1) for x in budget_allocation]
# Set up the plot
plt.figure(figsize=(10, 8))
# Create color palette
colors = plt.cm.Set3(np.linspace(0, 1, len(categories)))
# Create donut chart
center_circle = plt.Circle((0,0), 0.70, fc='white')
plt.pie(budget_allocation, labels=categories, colors=colors, autopct=lambda pct: f'{pct:.1f}%', startangle=90, pctdistance=0.85)
plt.gca().add_artist(center_circle)
# Add title and legend
plt.title('Budget Allocation', fontsize=16)
plt.legend(categories, title='Categories', loc='center left', bbox_to_anchor=(1, 0, 0.5, 1))
# Display the chart
plt.axis('equal')
plt.tight_layout()
plt.show()
```

这个Python脚本创建了一个环形图来可视化不同类别的预算分配。

让我们分解代码并详细解释每个部分：

导入必要的库：
导入`matplotlib.pyplot`作为`plt`用于创建图表
导入`numpy`作为`np`用于数值运算

数据生成：
我们创建一个预算分配的类别列表
我们使用`np.random.randint()`为每个类别生成1000到10000之间的随机整数，模拟预算金额

数据处理：
我们通过求和所有分配来计算总预算
然后我们使用列表推导式计算每个类别的百分比
百分比被四舍五入到一位小数以保持清晰

设置绘图：
`plt.figure(figsize=(10, 8))`创建一个具有指定尺寸的新图形

调色板：
我们使用`plt.cm.Set3`颜色映射来生成调色板
`np.linspace(0, 1, len(categories))`在0和1之间创建均匀间隔的值

创建环形图：
使用`plt.pie()`函数创建基本的饼图
我们传入我们的`budget_allocation`数据、标签（类别）和颜色
`autopct`参数设置为一个lambda函数，用于格式化百分比显示
`startangle=90`旋转图表，使第一个切片从顶部开始
`pctdistance=0.85`定位百分比标签

添加中心圆：
我们使用`plt.Circle()`创建一个白色圆圈并将其添加到饼图的中心
这将饼图转换为环形图

添加标题和图例：
`plt.title()`为图表添加标题
`plt.legend()`创建一个图例，为了清晰起见，将其定位在图表外部

最终化和显示：
`plt.axis('equal')`确保图表是圆形的
`plt.tight_layout()`调整布局以防止重叠
`plt.show()`显示最终图表

这个脚本展示了使用Python进行数据可视化的几个关键方面：
- 数据生成和处理
- 使用matplotlib创建图表
- 自定义图表元素（颜色、标签、图例等）
- 将饼图转换为环形图
- 可视化的正确格式化和布局

# 【小知识】

- 环形图通常比饼图更受欢迎，因为它们能够利用中心空间来提供额外信息，或者简单地减少图表的墨水与数据比率。
- 使用`np.random.randint()`生成数据是数据分析中的常见做法，用于创建示例数据集或测试可视化技术。
- 本示例中使用的颜色映射（Set3）是matplotlib定性颜色映射的一部分，旨在易于区分，并且非常适合分类数据。
- `plt.pie()`的`autopct`参数中使用的lambda函数是自定义图表中数据显示的强大方式。它允许对显示的值进行即时格式化。
- `plt.legend()`中的`bbox_to_anchor`参数是定位图例的多功能工具。当处理绘图区域内空间有限的图表时，它特别有用。
- 虽然环形图在视觉上很吸引人，但在准确比较数值方面，它们可能不如条形图有效。
- 当目标是显示组成且类别数量相对较少（通常最多5-7个）时，它们是最佳选择。

### 15. 创建用于天气分析的三角函数极坐标图

重要性 ★★★★☆
难度 ★★★☆☆

一家气象研究公司想要分析一个沿海地区的风向模式。
他们收集了一年的风向和风速数据。
你的任务是创建一个极坐标图，使用三角函数来可视化这些数据。
公司向你提供了以下要求：
- 生成360个数据点的风向（以度为单位）和风速（以公里/小时为单位）的示例数据，代表一整年的每日测量值。
- 将风向从度转换为弧度以便绘图。
- 创建一个极坐标图，其中：
  - 角度代表风向
  - 半径代表风速
- 绘制三个不同的三角函数来表示风数据的不同方面：
  - 使用正弦函数创建一个强调东西向风的模式
  - 使用余弦函数创建一个强调南北向风的模式
  - 使用正切函数创建一个强调对角线风的模式
- 为图表添加适当的标签、标题和图例。
- 确保图表具有视觉吸引力且易于解释。
你的代码应该生成示例数据并创建所需的极坐标图。

目标是练习Python数据处理和可视化技术，重点在于使用三角函数和创建极坐标图。

## 【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
wind_direction = np.random.uniform(0, 360, 360)
wind_speed = np.random.uniform(0, 50, 360)
# Convert wind direction to radians
wind_direction_rad = np.radians(wind_direction)
```

## 【图表答案】

### 三角函数的极坐标图

![](img/80effc19d3cefe34248d5c16bd393fc1_70_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(42)
wind_direction = np.random.uniform(0, 360, 360)
wind_speed = np.random.uniform(0, 50, 360)
# Convert wind direction to radians
wind_direction_rad = np.radians(wind_direction)
# Create the polar plot
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
# Plot sine function (east-west emphasis)
ax.plot(wind_direction_rad, wind_speed *
np.abs(np.sin(wind_direction_rad)), label='East-West Winds')
# Plot cosine function (north-south emphasis)
ax.plot(wind_direction_rad, wind_speed *
np.abs(np.cos(wind_direction_rad)), label='North-South Winds')
# Plot tangent function (diagonal emphasis)
ax.plot(wind_direction_rad, wind_speed *
np.abs(np.tan(wind_direction_rad)), label='Diagonal Winds')
# Set plot properties
ax.set_theta_zero_location('N')
ax.set_theta_direction(-1)
ax.set_thetagrids(np.arange(0, 360, 45), ['N', 'NE', 'E', 'SE',
'S', 'SW', 'W', 'NW'])
ax.set_title('Wind Patterns Analysis')
ax.legend(loc='lower right', bbox_to_anchor=(1.2, 0.1))
plt.tight_layout()
plt.show()
```
这段代码创建了一个三角函数的极坐标图，用于可视化风向模式。

以下是所用Python数据处理和可视化技术的详细解释：

数据生成：
我们使用NumPy的随机模块生成风向和风速的样本数据。
`np.random.uniform()`用于创建360个介于0到360之间的随机值作为风向，以及介于0到50之间的随机值作为风速。
`np.random.seed(42)`确保了随机数据的可重复性。

数据转换：
使用`np.radians()`将风向从度数转换为弧度。
这种转换是必要的，因为NumPy中的三角函数使用弧度制。

创建极坐标图：
我们使用Matplotlib创建图表，特别是使用带有极坐标投影的`plt.subplots()`。
`subplot_kw={'projection': 'polar'}`参数为极坐标图设置了坐标轴。

绘制三角函数：
我们使用坐标轴对象的`plot()`方法绘制三个不同的函数：
a. 正弦函数：`wind_speed * np.abs(np.sin(wind_direction_rad))`
b. 余弦函数：`wind_speed * np.abs(np.cos(wind_direction_rad))`
c. 正切函数：`wind_speed * np.abs(np.tan(wind_direction_rad))`
使用绝对值（`np.abs()`）是为了确保所有值都为正，以便绘图。
每个函数强调不同的风向：正弦强调东西风，余弦强调南北风，正切强调对角线风。

自定义图表：
`set_theta_zero_location('N')`将0度位置设置为北方。
`set_theta_direction(-1)`使图表顺时针读取。
`set_thetagrids()`为角度网格设置自定义标签。
`set_title()`为图表添加标题。
`legend()`添加图例以标识每条线。

显示图表：
`plt.tight_layout()`调整图表布局以防止重叠。
`plt.show()`显示最终图表。

这段代码展示了Python数据可视化的关键概念，包括：
- 使用NumPy进行数据处理和数学运算
- 使用Matplotlib创建复杂、自定义的图表
- 将三角函数应用于现实世界的数据
- 自定义图表美学以更好地解释数据

生成的极坐标图提供了风向模式的可视化表示，便于轻松比较一年中不同的风向和风速。

## 【趣味知识】

- 极坐标图在气象学中特别有用，可用于可视化风向数据，因为它们自然地表示方向信息。
- 在此上下文中使用三角函数有助于强调风向数据的不同方面：
  - 正弦强调东西风，因为它在90°和270°达到峰值。
  - 余弦强调南北风，因为它在0°和180°达到峰值。
  - 正切强调对角线风，因为它在45°、135°、225°和315°达到峰值。
- 在实际应用中，风向玫瑰图是气象学中常用的一种极坐标图。它们显示了特定地点的风速和风向分布。
- 在此类图表中选择颜色会极大地影响解释。使用代表风速的色标可以为可视化增加另一个维度。
- 处理真实风向数据时，通常将数据分组到离散的方向区间（例如，16或32个罗盘方向）以创建更概括的视图。
- 极坐标图可用于气象学以外的许多其他领域，例如在物理学中表示天线辐射方向图，在生物学中显示动物运动的分布，或在统计数据中可视化数据的周期性模式。

### 16. 使用分层数据创建旭日图

重要性 ★★★☆☆
难度 ★★★☆☆

一家零售公司希望以清晰、交互的方式可视化其产品销售层级，以更好地了解其产品类别。
他们有三个层级：类别、子类别和产品。
你的任务是创建一个旭日图来显示这些分层数据。
在代码中创建样本数据，然后从中生成旭日图。
样本数据应包含以下结构：
- 类别：电子产品、家具
- 电子产品下的子类别：电脑、手机
  - 电脑下的产品：笔记本电脑、台式机
  - 手机下的产品：智能手机、固定电话
- 家具下的子类别：椅子、桌子
  - 椅子下的产品：办公椅、餐椅
  - 桌子下的产品：咖啡桌、餐桌

每个产品都应有一个与之关联的随机销售值。
编写代码以生成此数据并在旭日图中进行可视化。

## 【数据生成代码示例】

```python
import random
import pandas as pd
random.seed(0)
data = {
    'Category': ['Electronics']*4 + ['Furniture']*4,
    'Subcategory': ['Computers']*2 + ['Phones']*2 + ['Chairs']*2 + ['Tables']*2,
    'Product': ['Laptop', 'Desktop', 'Smartphone', 'Landline', 'Office Chair', 'Dining Chair', 'Coffee Table', 'Dining Table'],
    'Sales': [random.randint(1000, 5000) for _ in range(8)]
}
df = pd.DataFrame(data)
print(df)
```

## 【图表答案】

### 产品销售层级

![](img/80effc19d3cefe34248d5c16bd393fc1_77_0.png)

## 【代码答案】

```python
import pandas as pd
import plotly.express as px
df = pd.DataFrame({
    'Category': ['Electronics']*4 + ['Furniture']*4,
    'Subcategory': ['Computers']*2 + ['Phones']*2 + ['Chairs']*2 + ['Tables']*2,
    'Product': ['Laptop', 'Desktop', 'Smartphone', 'Landline', 'Office Chair', 'Dining Chair', 'Coffee Table', 'Dining Table'],
    'Sales': [2740, 3985, 2167, 4954, 1164, 4890, 1230, 4742]
})
fig = px.sunburst(df, path=['Category', 'Subcategory', 'Product'], values='Sales', title='Product Sales Hierarchy')
fig.show()
```
首先，导入必要的库。
我们使用pandas进行数据处理，使用plotly.express创建旭日图。
数据在代码中按指定方式创建，使用包含类别、子类别和产品的分层结构。
每个产品都有一个关联的销售值，该值在样本数据创建代码中随机生成。
在可视化代码中，创建了一个具有指定结构的DataFrame。
使用`plotly.express.sunburst`函数创建旭日图。
`path`参数定义了层级结构，`values`参数指定了要可视化的指标，在本例中是销售额。
使用`fig.show()`显示图表。

## 【趣味知识】

- 旭日图是一种用于显示分层数据的可视化图表。
- 它提供了一种直观的方式来探索不同详细级别的数据。
- Plotly是Python中用于交互式可视化的流行库，提供各种图表类型和自定义选项。
- 使用旭日图，可以轻松识别哪些类别或子类别对总销售额或任何其他指标贡献最大。

### 17. 用于财务数据分析的瀑布图

重要性 ★★★★☆
难度 ★★★☆☆

你的客户是一位财务分析师，需要可视化其公司在一个财年内的利润变化。他们提供了初始利润、一系列盈亏数据以及最终利润，并希望你绘制一个瀑布图来展示这些数据。请创建一个Python脚本，生成必要的数据，处理数据，并生成一个瀑布图来展示财务数据。编写一个Python脚本以实现以下目标：生成初始利润、每月盈亏和最终利润的输入数据。处理这些数据以计算每次盈亏后的累计利润。使用Matplotlib绘制瀑布图，展示每次盈亏对总利润的贡献。你可以假设初始利润为100,000美元，每月变化（盈亏）如下（单位：美元）：10,000, -5,000, 15,000, -10,000, 5,000, -3,000, 20,000, -7,000, 8,000, -4,000, 12,000, -6,000。最终利润应与这些变化的累计结果相符。x轴应代表月份，y轴应代表以美元计的利润。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd

# Initial data
initial_profit = 100000
monthly_changes = [10000, -5000, 15000, -10000, 5000, -3000, 20000, -7000, 8000, -4000, 12000, -6000]
# Create DataFrame
months = [f'Month {i+1}' for i in range(len(monthly_changes))]
data = {'Month': months, 'Change': monthly_changes}
df = pd.DataFrame(data)
# Calculate cumulative profit
df['Cumulative'] = df['Change'].cumsum() + initial_profit
df
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_81_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Initial data
initial_profit = 100000
monthly_changes = [10000, -5000, 15000, -10000, 5000, -3000, 20000, -7000, 8000, -4000, 12000, -6000]
# Create DataFrame
months = [f'Month {i+1}' for i in range(len(monthly_changes))]
data = {'Month': months, 'Change': monthly_changes}
df = pd.DataFrame(data)
# Calculate cumulative profit
df['Cumulative'] = df['Change'].cumsum() + initial_profit
# Plot waterfall chart
fig, ax = plt.subplots()
bar_colors = ['green' if x > 0 else 'red' for x in df['Change']]
ax.bar(df['Month'], df['Change'], color=bar_colors)
ax.plot(df['Month'], df['Cumulative'], marker='o', color='blue')
ax.axhline(y=initial_profit, color='black', linestyle='--')
ax.set_ylabel('Profit in Dollars')
ax.set_title('Monthly Profit Changes - Waterfall Chart')
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

首先，我们导入必要的库：numpy、pandas和matplotlib。
接下来，我们将初始利润定义为100,000美元，并定义一个包含每月变化（盈亏）的列表。
然后，我们创建一个DataFrame来保存月份名称和相应的变化。
使用`cumsum`方法，我们计算每次月度变化后的累计利润，并将其存储在一个名为`'Cumulative'`的新列中。
为了绘制瀑布图，我们使用Matplotlib创建一个图形和坐标轴。
我们根据变化是正数（绿色）还是负数（红色）来设置条形图的颜色。
然后，我们绘制每个月变化的条形图，并叠加一个折线图来显示累计利润趋势。
添加一条代表初始利润的水平虚线作为参考。
最后，我们设置y轴标签、图表标题，旋转x轴标签以提高可读性，并使用`tight_layout`确保绘图元素在图形中布局得当。
运行脚本时，它将显示一个瀑布图，说明利润在各个月份的变化。

# 【小知识】

- 瀑布图也被称为级联图或桥梁图。
- 它通常用于财务分析中，以可视化方式分解一系列正负值的累积效应。
- Matplotlib没有内置的瀑布图函数，因此通常使用条形图和折线图的组合来创建。
- 瀑布图对于识别对总变化贡献最大的正负因素特别有用。

### 18. 销售转化漏斗图

重要性 ★★★★☆
难度 ★★★☆☆

你的任务是为一家公司可视化销售转化过程。
销售漏斗由五个阶段组成：潜在客户开发、初步接触、资格审查、方案提交和成交。
每个阶段的潜在客户数量分别为：1000、800、600、300和150。
你的目标是创建一个漏斗图来说明这个销售转化过程。
编写一个Python脚本，使用给定的数据生成漏斗图。

【数据生成代码示例】

```python
import matplotlib.pyplot as plt

# Data preparation for the sales funnel
data = {'Stage': ['Prospecting', 'Initial Contact',
'Qualification', 'Proposal', 'Closure'],
'Leads': [1000, 800, 600, 300, 150]}
# Visualization of the funnel chart using Matplotlib
plt.figure(figsize=(10, 6))
plt.plot(data['Stage'], data['Leads'], marker='o', linestyle='-', color='blue')
plt.title('Sales Conversion Funnel')
plt.xlabel('Stage')
plt.ylabel('Number of Leads')
plt.gca().invert_yaxis()
plt.fill_between(data['Stage'], data['Leads'], color='skyblue', alpha=0.4)
plt.show()
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_86_0.png)

# 【代码答案】

```python
import matplotlib.pyplot as plt

data = {'Stage': ['Prospecting', 'Initial Contact',
'Qualification', 'Proposal', 'Closure'],
'Leads': [1000, 800, 600, 300, 150]}
plt.figure(figsize=(10, 6))
plt.plot(data['Stage'], data['Leads'], marker='o', linestyle='-', color='blue')
plt.title('Sales Conversion Funnel')
plt.xlabel('Stage')
plt.ylabel('Number of Leads')
plt.gca().invert_yaxis()
plt.fill_between(data['Stage'], data['Leads'], color='skyblue', alpha=0.4)
plt.show()
```

为了可视化销售转化过程，你需要创建一个漏斗图，它显示了潜在客户在不同销售阶段的进展。
首先，准备数据，列出漏斗的各个阶段和每个阶段的潜在客户数量。

使用Matplotlib生成图表：
`plt.figure(figsize=(10, 6))`：设置图形大小以获得更好的可见性。
`plt.plot(data['Stage'], data['Leads'], marker='o', linestyle='-', color='blue')`：在x轴上绘制阶段，在y轴上绘制潜在客户数量，并用标记和线条连接各点。
`plt.title('Sales Conversion Funnel')`：为图表添加标题。
`plt.xlabel('Stage')` 和 `plt.ylabel('Number of Leads')`：为x轴和y轴添加标签。
`plt.gca().invert_yaxis()`：反转y轴以正确表示漏斗形状。
`plt.fill_between(data['Stage'], data['Leads'], color='skyblue', alpha=0.4)`：填充曲线下方的区域，以增强漏斗的视觉表现。
`plt.show()`：显示图表。

漏斗图清晰地显示了潜在客户在销售流程每个阶段中的数量减少。这种可视化有助于理解大多数潜在客户在何处流失，以及可能需要改进的地方。

> 【小知识】
漏斗图是销售和市场营销中流行的工具，用于可视化流程中不同阶段之间的转化率。
它有助于识别瓶颈和需要改进的领域，以提高整体效率和效果。
该概念也可应用于其他领域，例如用户旅程分析、招聘流程以及任何跟踪转化率有益的多步骤流程。

### 19. 股票价格的K线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家金融公司的数据分析师。你的经理要求你创建一个K线图，以可视化一家公司在一段时间内的股票价格。
为此，你需要生成一个包含日期、开盘价、最高价、最低价和收盘价的股票价格数据集。
使用Python处理这些数据并创建K线图。
确保图表标签正确且易于理解。
使用以下代码生成此任务的示例数据。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
import datetime

# Generate a date range
dates = pd.date_range(start='2023-01-01', end='2023-01-10')
# Generate random stock prices
np.random.seed(0)
data = {'Date': dates,
'Open': np.random.randint(100, 200, size=len(dates)),
'High': np.random.randint(200, 300, size=len(dates)),
'Low': np.random.randint(50, 100, size=len(dates)),
'Close': np.random.randint(100, 200, size=len(dates))}
# Create a DataFrame
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_91_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import datetime
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
from mplfinance.original_flavor import candlestick_ohlc
# 生成日期范围
dates = pd.date_range(start='2023-01-01', end='2023-01-10')
# 生成随机股票价格
np.random.seed(0)
data = {'Date': dates,
'Open': np.random.randint(100, 200, size=len(dates)),
'High': np.random.randint(200, 300, size=len(dates)),
'Low': np.random.randint(50, 100, size=len(dates)),
'Close': np.random.randint(100, 200, size=len(dates))}
# 创建DataFrame
df = pd.DataFrame(data)
# 确保'Date'列为datetime类型
df['Date'] = pd.to_datetime(df['Date'])
# 将日期转换为matplotlib格式
df['Date'] = [mdates.date2num(date) for date in df['Date']]
# 准备K线图数据
ohlc = df[['Date', 'Open', 'High', 'Low', 'Close']].values
# 创建图形和坐标轴
fig, ax = plt.subplots()
# 绘制K线图
candlestick_ohlc(ax, ohlc, width=0.6, colorup='g', colordown='r')
# 设置标签和标题
ax.set_xlabel('Date')
ax.set_ylabel('Price')
ax.set_title('Candlestick Chart of Stock Prices')
# 格式化x轴以显示日期
ax.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
plt.xticks(rotation=45)
# 显示图表
plt.show()
```

要创建股票价格的K线图，我们首先需要生成一个包含日期、开盘价、最高价、最低价和收盘价的数据集。
这通过使用pandas库创建日期范围和使用numpy生成随机股票价格来完成。
然后我们创建一个DataFrame来保存这些数据，并确保'Date'列为datetime类型。
生成数据后，我们将日期转换为适合用matplotlib绘图的格式。
使用mplfinance库中的candlestick_ohlc函数来绘制K线图。
我们设置图形和坐标轴，然后使用candlestick_ohlc函数绘制数据。
为了清晰起见，添加了标签和标题，并格式化x轴以正确显示日期。
最后，使用plt.show()显示图表。

【小知识】
K线图最早由18世纪的日本米商使用。
它们提供了在指定时间段内价格变动的可视化表示，并被广泛用于金融市场进行技术分析。
每个K线代表一个时间段（例如一天），并显示该时间段的开盘价、最高价、最低价和收盘价。

### 20. 创建产品类别的树状图

重要性★★★★☆
难度★★★☆☆

你是一家电子商务公司的数据分析师。
营销团队希望可视化其库存中产品类别的分布，以更好地了解哪些领域可能需要更多关注或推广。
他们要求你创建一个树状图，展示不同产品类别的层次结构和相对大小。
你的任务是：
创建一个包含产品类别及其数量的示例数据集。
使用Python处理这些数据并创建树状图可视化。
确保树状图清晰地显示主类别和子类别的层次结构。
使用颜色编码来区分不同的主类别。
为每个类别和子类别添加标签及其各自的数量。
请编写一个Python脚本，生成所需的数据集并创建树状图可视化。
确保你的代码高效且注释良好，以便将来参考。

【数据生成代码示例】

```python
import pandas as pd
data = {
'Category': ['Electronics', 'Electronics', 'Electronics',
'Clothing', 'Clothing', 'Clothing', 'Home', 'Home', 'Home'],
'Subcategory': ['Smartphones', 'Laptops', 'Accessories',
'Men', 'Women', 'Kids', 'Furniture', 'Decor', 'Kitchenware'],
'Quantity': [500, 300, 1000, 800, 1200, 600, 400, 700, 500]
}
df = pd.DataFrame(data)
```

## 【图表答案】

产品类别树状图

![](img/80effc19d3cefe34248d5c16bd393fc1_96_0.png)

## 【代码答案】

```python
import pandas as pd
import plotly.express as px
# 创建示例数据集
data = {
'Category': ['Electronics', 'Electronics', 'Electronics',
'Clothing', 'Clothing', 'Clothing', 'Home', 'Home', 'Home'],
'Subcategory': ['Smartphones', 'Laptops', 'Accessories',
'Men', 'Women', 'Kids', 'Furniture', 'Decor', 'Kitchenware'],
'Quantity': [500, 300, 1000, 800, 1200, 600, 400, 700, 500]
}
df = pd.DataFrame(data)
# 创建树状图
fig = px.treemap(
df,
path=['Category', 'Subcategory'],
values='Quantity',
color='Category',
color_discrete_sequence=px.colors.qualitative.Set3,
title='Product Categories Treemap',
hover_data=['Quantity']
)
# 更新布局并显示图表
fig.update_traces(textinfo='label+value')
fig.update_layout(margin=dict(t=50, l=25, r=25, b=25))
fig.show()
```

这段代码使用Python和Plotly库创建了产品类别的树状图可视化。

让我们逐步分解这个过程：

数据准备：
我们首先导入必要的库：用于数据操作的pandas和用于创建可视化的plotly.express。
我们使用一个包含三列（'Category'、'Subcategory'和'Quantity'）的字典创建了一个示例数据集。
然后将这些数据转换为pandas DataFrame，以便于操作。

创建树状图：
我们使用Plotly Express中的px.treemap()函数来创建树状图可视化。
'path'参数定义了树状图的层次结构。
在这个例子中，我们使用['Category', 'Subcategory']来创建两个层级。
'values'参数设置为'Quantity'，它决定了树状图中每个框的大小。
'color'设置为'Category'，这意味着每个主类别将具有不同的颜色。
我们使用预定义的颜色序列（Set3）来获得视觉上吸引人的配色方案。
为图表添加了标题以增加清晰度。
'hover_data'设置为在悬停于每个框上时显示数量。

自定义树状图：
我们使用update_traces()来自定义每个框上显示的文本信息。'label+value'同时显示类别名称及其数量。
update_layout()用于调整图表的边距，以获得更好的展示效果。

显示图表：
最后，我们调用fig.show()来显示交互式树状图。
此可视化使我们能够快速掌握产品在不同类别和子类别中的分布情况。
每个框的大小代表产品数量，而颜色则区分不同的主类别。
这使得我们能够轻松识别哪些类别或子类别可能需要更多关注，或者拥有最大的库存。

## 【小知识】

- 树状图由Ben Shneiderman在1990年代发明，作为一种可视化层次数据结构的方法。
- 树状图特别适用于在有限空间内显示大型层次数据集。
- 本例中使用的Plotly库不仅限于树状图；它是Python中创建各种交互式可视化的强大工具。
- 数据可视化中的颜色选择至关重要。这里使用的Set3调色板旨在对色盲友好。
- 虽然树状图非常适合显示层次数据，但如果层级或项目过多，可能会变得难以阅读。
- 在电子商务中，树状图不仅可用于库存可视化，还可用于分析销售数据、客户细分等。
- 这里使用的pandas库以“面板数据”命名，这是一个计量经济学术语，指多维结构化数据集。
- 高效的数据可视化可以通过使复杂数据易于理解，从而显著加快企业的决策过程。

### 21. 网络流量数据的流图

重要性★★★★☆
难度★★★☆☆

你是一家监控其网站不同部分网络流量的公司的数据分析师。你的任务是创建一个流图，可视化网站不同部分随时间变化的网络流量数据。
数据包括12个月内每个部分（主页、关于、产品、联系）的访问次数。
在代码内生成输入数据，并使用Python创建流图。
确保图表清晰且标签良好。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
months = pd.date_range(start='2023-01-01', periods=12, freq='M')
sections = ['Home', 'About', 'Products', 'Contact']
data = {section: np.random.randint(1000, 5000, size=12) for section in sections}
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_101_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
from matplotlib.streamplot import streamplot
np.random.seed(0)
months = pd.date_range(start='2023-01-01', periods=12, freq='M')
sections = ['Home', 'About', 'Products', 'Contact']
data = {section: np.random.randint(1000, 5000, size=12) for section in sections}
df = pd.DataFrame(data, index=months)
fig, ax = plt.subplots(figsize=(10, 6))
ax.stackplot(df.index, df.T, labels=sections)
ax.set_title('Web Traffic Streamgraph')
ax.set_xlabel('Month')
ax.set_ylabel('Number of Visits')
ax.legend(loc='upper left')
ax.xaxis.set_major_locator(mdates.MonthLocator())
ax.xaxis.set_major_formatter(mdates.DateFormatter('%b %Y'))
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

要创建一个网络流量数据的流图，我们首先导入必要的库：用于数据处理的pandas，用于生成随机数据的numpy，以及用于绘图的matplotlib。
我们设置一个随机种子以确保结果可复现，并生成一个代表12个月的日期范围。我们定义网站的各个部分，并为每个部分在12个月内创建一个包含随机访问量的字典。
我们将这个字典转换为一个pandas DataFrame，以月份作为索引。这种DataFrame结构使我们能够轻松地操作和可视化数据。
接下来，我们设置matplotlib的图形和坐标轴。我们使用`stackplot`函数来创建流图，传入DataFrame的索引（月份）和转置后的DataFrame值（每个部分的访问量）。该函数将数据堆叠起来，以显示随时间累积的访问量。
我们为图表添加标题和标签以使其清晰。x轴被格式化为显示月份名称和年份，标签被旋转以提高可读性。最后，我们使用`plt.tight_layout()`确保布局得到适当调整，并使用`plt.show()`显示图表。

## 【小知识】

- 流图是一种堆叠面积图，用于显示数据随时间的变化。它们特别适用于展示数据在不同类别间的流动和分布。
- matplotlib中的`stackplot`函数是创建流图的一个简单而强大的工具。它自动处理数据的堆叠，并可通过各种参数进行自定义。
- 在数据可视化练习中，使用numpy生成随机数据是一种常见做法，用于模拟真实场景而无需实际数据。

### 22. 使用弦图可视化网络连接

重要性 ★★★★☆
难度 ★★★☆☆

你是一家跨国科技公司的数据分析师。
公司希望可视化其全球各数据中心之间的数据传输情况，以优化网络流量并提高效率。
你的任务是创建一个弦图，以表示不同数据中心之间的数据传输量。
该图表应清晰地展示每对数据中心之间的关系和传输量。
使用Python为5个数据中心生成样本数据，并创建一个弦图来可视化它们的互联关系。
确保为每个数据中心添加标签，并使用颜色编码来表示不同的传输量。
最终的可视化应清晰且信息丰富，使利益相关者能够快速理解公司全球网络中的数据传输模式。

### 【数据生成代码示例】

```python
import numpy as np
# Generate random data for 5 data centers
np.random.seed(42)
data_centers = ['DC_A', 'DC_B', 'DC_C', 'DC_D', 'DC_E']
matrix = np.random.randint(100, 1000, size=(5, 5))
np.fill_diagonal(matrix, 0)  # Set diagonal to 0 as data centers don't transfer to themselves
```

## 【图表答案】

网络连接弦图

![](img/80effc19d3cefe34248d5c16bd393fc1_105_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.path import Path
import matplotlib.patches as patches
# Generate random data for 5 data centers
np.random.seed(42)
data_centers = ['DC_A', 'DC_B', 'DC_C', 'DC_D', 'DC_E']
matrix = np.random.randint(100, 1000, size=(5, 5))
np.fill_diagonal(matrix, 0)  # Set diagonal to 0 as data centers don't transfer to themselves
# Set up the plot
fig, ax = plt.subplots(figsize=(10, 10))
ax.set_xlim(-1.1, 1.1)
ax.set_ylim(-1.1, 1.1)
# Calculate angles for each data center
angles = np.linspace(0, 2*np.pi, len(data_centers), endpoint=False)
# Draw the outer circle
circle = plt.Circle((0, 0), 1, fill=False)
ax.add_artist(circle)
# Add labels for data centers
for angle, label in zip(angles, data_centers):
    x = np.cos(angle)
    y = np.sin(angle)
    ax.text(1.1*x, 1.1*y, label, ha='center', va='center')
# Create bezier curves for connections
for i in range(len(data_centers)):
    start_angle = angles[i]
    for j in range(i+1, len(data_centers)):
        end_angle = angles[j]
        # Calculate control points
        radius = 1
        x1 = radius * np.cos(start_angle)
        y1 = radius * np.sin(start_angle)
        x = radius * np.cos(end_angle)
        y = radius * np.sin(end_angle)
        # Calculate the midpoint
        xm = (x1 + x) / 2
        ym = (y1 + y) / 2
        # Calculate the distance of control point from midpoint
        distance = np.sqrt((x-x1)**2 + (y-y1)**2) * 0.4
        # Calculate control point coordinates
        x_ctrl = xm + distance * (y-y1) / np.sqrt((x-x1)**2 + (y-y1)**2)
        y_ctrl = ym - distance * (x-x1) / np.sqrt((x-x1)**2 + (y-y1)**2)
        # Create the bezier curve
        verts = [(x1, y1), (x_ctrl, y_ctrl), (x, y)]
        codes = [Path.MOVETO, Path.CURVE3, Path.CURVE3]
        path = Path(verts, codes)
        # Set color based on transfer volume
        color = plt.cm.viridis(matrix[i, j] / matrix.max())
        # Add the path to the plot
        patch = patches.PathPatch(path, facecolor='none', edgecolor=color, lw=2, alpha=0.7)
        ax.add_patch(patch)
plt.title("Data Transfer Between Global Data Centers")
plt.axis('off')
plt.tight_layout()
plt.show()
```

此代码创建了一个弦图，用于可视化数据中心之间的网络连接。

以下是所使用的Python数据处理和可视化技术的详细说明：

**数据生成：**
我们使用NumPy生成代表5个数据中心之间数据传输量的随机数据。
`np.random.randint()`函数创建一个5x5的矩阵，其中包含100到999之间的随机整数。
我们将对角线设置为0，因为数据中心不会向自身传输数据。

**设置绘图：**
我们使用`plt.subplots()`创建一个新的图形和坐标轴。
将x轴和y轴的绘图限制都设置为[-1.1, 1.1]，以适应圆形布局。

**计算角度：**
我们使用`np.linspace()`为每个数据中心计算围绕圆的等间距角度。

**绘制外圆：**
使用`plt.Circle()`绘制一个圆，代表弦图的边界。

**添加标签：**
我们使用循环为每个数据中心在圆周围添加标签。
`ax.text()`函数用于将标签放置在圆外稍远的位置。

**创建贝塞尔曲线：**
我们使用嵌套循环在每对数据中心之间创建连接。
使用贝塞尔曲线在数据中心之间创建平滑的弧线。
曲线使用`matplotlib.path.Path`和`matplotlib.patches.PathPatch`创建。

**计算控制点：**
我们计算贝塞尔曲线的控制点，以确保弧线平滑。
控制点被放置在两个数据中心中点的垂直方向上。

**颜色编码：**
我们使用颜色映射（`plt.cm.viridis`）根据传输量分配颜色。
颜色强度根据矩阵中的最大传输量进行归一化。

**将曲线添加到绘图：**
每条曲线都作为`PathPatch`添加到绘图中，使用计算出的颜色和一定的透明度。

**完成绘图：**
我们使用`plt.title()`为绘图添加标题。
使用`plt.axis('off')`关闭坐标轴，以获得更简洁的外观。
`plt.tight_layout()`用于优化绘图布局。
最后，`plt.show()`显示完成的弦图。
这种可视化技术有效地展示了数据中心之间的关系和传输量，可以快速识别高容量连接和潜在的网络优化机会。

## 【小知识】

- 弦图由Martin Krzywinski于2009年首次引入，用于可视化基因组数据。
- 这些图表特别适用于展示网络或系统中实体之间的关系。
- 虽然常用于生物信息学，但弦图已在包括社交网络分析、迁移模式和贸易关系在内的各个领域得到应用。
- “弦图”这个名字来源于连接弧线与音乐和弦的相似性。
- 在网络分析中，弦的粗细通常代表连接的强度或容量。

-   弦图的交互版本可以在鼠标悬停或点击事件时提供更详细的信息。
-   当实体过多时，弦图可能变得难以阅读，通常超过20-30个节点后效果会下降。
-   弦图中的颜色编码可以表示不同类型的关系，或者如本例所示，表示连接的强度。
-   弦图的圆形布局使其在显示复杂关系数据时非常节省空间。
-   弦图的高级版本可以包含节点的层次分组，以实现更复杂的关系可视化。

### 23. 创建能源流动桑基图

重要性 ★★★★☆
难度 ★★★☆☆

你正在为一家能源公司工作，该公司希望可视化从不同来源到各个部门的能源流动。
你的任务是创建一个桑基图，展示从煤炭、天然气和太阳能等来源到住宅、商业和工业等部门的能源流动。
数据应在代码中生成。
此练习的目的是练习Python数据操作和可视化。
请使用Python编写代码来生成桑基图。

```
【数据生成代码示例】
import pandas as pd
import plotly.graph_objects as go
data = {
    'source': ['Coal', 'Coal', 'Natural Gas', 'Natural Gas', 'Solar'],
    'target': ['Residential', 'Commercial', 'Residential', 'Industrial', 'Commercial'],
    'value': [100, 200, 150, 250, 300]
}
df = pd.DataFrame(data)
```

## 【图表答案】

能源流动桑基图

![](img/80effc19d3cefe34248d5c16bd393fc1_112_0.png)

## 【代码答案】

```
import pandas as pd
import plotly.graph_objects as go
data = {
    'source': ['Coal', 'Coal', 'Natural Gas', 'Natural Gas', 'Solar'],
    'target': ['Residential', 'Commercial', 'Residential',
               'Industrial', 'Commercial'],
    'value': [100, 200, 150, 250, 300]
}
df = pd.DataFrame(data)
labels = list(set(df['source']).union(set(df['target'])))
label_to_index = lambda x: labels.index(x)
source_indices = [label_to_index(x) for x in df['source']]
target_indices = [label_to_index(x) for x in df['target']]
fig = go.Figure(data=[go.Sankey(
    node=dict(
        pad=15,
        thickness=20,
        line=dict(color="black", width=0.5),
        label=labels
    ),
    link=dict(
        source=source_indices,
        target=target_indices,
        value=df['value']
    )
)])
fig.update_layout(title_text="Energy Flow Sankey Diagram",
                  font_size=10)
fig.show()
```

在此练习中，你将学习如何使用Python创建桑基图，这是一个强大的工具，用于可视化从不同来源到各个部门的能源流动。
首先，我们导入必要的库：用于数据操作的pandas和用于创建桑基图的plotly.graph_objects。
然后，我们创建一个包含来源、目标和值数据的字典，这些数据代表能源流动。
这些数据被转换为pandas DataFrame以便于操作。
接下来，我们从来源和目标列生成一个唯一标签列表，并创建一个映射函数将这些标签转换为索引。
然后，我们使用列表推导式创建来源和目标索引列表。
最后，我们使用plotly.graph_objects库创建桑基图。
我们定义节点和链接，指定它们的属性，如填充、厚度和标签。
然后使用fig.show()方法显示图表。

【冷知识】

-   桑基图以马修·亨利·菲尼亚斯·里亚尔·桑基船长的名字命名，他在1898年使用这种图表来展示蒸汽机的能源效率。
-   Plotly是一个交互式、开源的绘图库，支持超过40种独特的图表类型，包括桑基图。
-   桑基图特别适用于可视化能源、材料和成本流动，使其在能源、制造和金融等各个行业中成为有价值的工具。

## 第三章 进阶

### 1. 销售数据气泡地图

重要性 ★★★★☆
难度 ★★★☆☆

你的任务是可视化一家零售公司在美国不同城市的销售数据。该公司希望看到一个气泡地图，其中每个气泡代表一个城市的总销售额，气泡的大小对应于销售额。使用给定的销售数据生成气泡地图，以帮助公司了解其销售的地理分布。数据包括城市名称、相应的经纬度以及总销售额。在代码中创建必要的数据，然后绘制气泡地图。

【数据生成代码示例】

```
import pandas as pd
import numpy as np
np.random.seed(0)
cities = ['New York', 'Los Angeles', 'Chicago', 'Houston', 'Phoenix']
latitudes = [40.7128, 34.0522, 41.8781, 29.7604, 33.4484]
longitudes = [-74.0060, -118.2437, -87.6298, -95.3698, -112.0740]
sales = np.random.randint(100, 1000, size=len(cities))
data = pd.DataFrame({'City': cities, 'Latitude': latitudes, 'Longitude': longitudes, 'Sales': sales})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_116_0.png)

## 【代码答案】

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
cities = ['New York', 'Los Angeles', 'Chicago', 'Houston', 'Phoenix']
latitudes = [40.7128, 34.0522, 41.8781, 29.7604, 33.4484]
longitudes = [-74.0060, -118.2437, -87.6298, -95.3698, -112.0740]
sales = np.random.randint(100, 1000, size=len(cities))
data = pd.DataFrame({'City': cities, 'Latitude': latitudes, 'Longitude': longitudes, 'Sales': sales})
plt.figure(figsize=(10, 6))
plt.scatter(data['Longitude'], data['Latitude'],
            s=data['Sales'], alpha=0.5)
for i in range(len(data)):
    plt.text(data['Longitude'][i], data['Latitude'][i], data['City'][i], fontsize=12)
plt.xlabel('Longitude')
plt.ylabel('Latitude')
plt.title('Sales Distribution Across Cities')
plt.show()
```

提供的代码生成了一个气泡地图，用于可视化美国各城市的销售数据。
首先，它导入必要的库：用于数据操作的pandas、用于随机数生成的numpy和用于绘图的matplotlib。
然后，它为五个城市创建示例数据，包括它们的名称、经纬度和销售额，并将这些数据存储在pandas DataFrame中。
气泡地图使用matplotlib的scatter函数创建，其中s参数根据销售额确定气泡的大小。
每个城市名称使用循环和text函数添加到其对应的气泡旁边。
最后，显示带有标签轴和标题的地图。
此练习演示了数据可视化的关键概念，如创建散点图、根据数据值调整气泡大小以及在图上标注点。

## 【冷知识】

-   气泡地图是一种将地理地图与气泡图相结合的可视化类型，提供了对不同位置数据分布的洞察。
-   创建可视化时，确保气泡的大小准确反映数据非常重要，以避免误导性解释。
-   scatter函数中的alpha参数调整气泡的透明度，这对于可视化重叠的数据点很有用。

### 2. 层次聚类树状图

重要性 ★★★★☆
难度 ★★★☆☆

一家营销公司希望根据各种特征了解不同产品类别之间的相似性。
他们有一个包含10种不同产品特征的数据集。
你的任务是对该数据集执行层次聚类，并绘制树状图以可视化聚类结果。
生成一个包含10个产品、每个产品4个特征的随机数据集，并使用层次聚类创建树状图。

【数据生成代码示例】

```
import numpy as np
np.random.seed(42)
data = np.random.rand(10, 4)
labels = [f'Product {i}' for i in range(1, 11)]
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_120_0.png)

## 【代码答案】

```
import numpy as np
import matplotlib.pyplot as plt
import scipy.cluster.hierarchy as sch
np.random.seed(42)
data = np.random.rand(10, 4)
labels = [f'Product {i}' for i in range(1, 11)]
plt.figure(figsize=(10, 7))
dendrogram = sch.dendrogram(sch.linkage(data,
                                        method='ward'), labels=labels)
plt.title('Hierarchical Clustering Dendrogram')
```

plt.xlabel('产品')
plt.ylabel('欧氏距离')
plt.show()

层次聚类是一种聚类分析方法，旨在构建一个聚类的层次结构。
它对于理解数据集的结构以及可视化不同数据点之间的关系特别有用。
在本练习中，我们首先使用NumPy生成一个包含10个产品、每个产品有4个特征的随机数据集。
然后，我们使用SciPy库中的`linkage`函数执行层次聚类。
`linkage`函数创建一个以链接矩阵形式编码的层次聚类。
我们使用'ward'方法，该方法最小化被合并聚类的方差。
最后，我们使用SciPy中的`dendrogram`函数绘制树状图，将层次聚类可视化为一棵树。
树状图的x轴代表产品，y轴代表聚类之间的欧氏距离。
这种可视化有助于理解哪些产品彼此更为相似。

### 冷知识

- 层次聚类可分为两种主要类型：凝聚型和分裂型。
- 本练习中使用的凝聚型聚类，从每个数据点作为一个单独的聚类开始，然后逐步合并最接近的聚类对。
- 另一方面，分裂型聚类从整个数据集作为一个单独的聚类开始，然后将其分裂成更小的聚类。
- 距离度量和链接方法（例如，单链接、全链接、平均链接、ward）的选择会显著影响最终的树状图和聚类结果。

### 3. 用于客户数据分析的平行坐标图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析客户数据以识别模式和趋势。你需要创建一个平行坐标图来可视化不同客户属性（如年龄、年收入和消费评分）之间的关系。生成一个包含以下列的样本数据集：'Age'、'Annual Income (k$)'和'Spending Score (1-100)'。每列应包含100行随机生成的数据。
使用Python创建该数据的平行坐标图。确保图表清晰且标签完整。
编写生成样本数据的代码和创建图表的代码。

### 数据生成代码示例

```python
import pandas as pd
import numpy as np
data = pd.DataFrame({
    'Age': np.random.randint(18, 70, 100),
    'Annual Income (k$)': np.random.randint(15, 137, 100),
    'Spending Score (1-100)': np.random.randint(1, 101, 100)
})
```

### 图表答案

![](img/80effc19d3cefe34248d5c16bd393fc1_124_0.png)

### 代码答案

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from pandas.plotting import parallel_coordinates
data = pd.DataFrame({
    'Age': np.random.randint(18, 70, 100),
    'Annual Income (k$)': np.random.randint(15, 137, 100),
    'Spending Score (1-100)': np.random.randint(1, 101, 100)
})
plt.figure(figsize=(10, 6))
parallel_coordinates(data.assign(Group=data.index % 5),
                     'Group', color=plt.cm.tab10.colors)
plt.title('客户数据的平行坐标图')
plt.xlabel('属性')
plt.ylabel('值')
plt.legend([])
plt.show()
```

平行坐标图是可视化高维数据的一种常用方法。
在本练习中，我们首先生成一个包含三列的样本数据集：'Age'、'Annual Income (k$)'和'Spending Score (1-100)'。每列包含100行随机生成的数据。
我们使用pandas库创建DataFrame，并使用numpy生成随机整数。
为了创建平行坐标图，我们使用了pandas.plotting中的`parallel_coordinates`函数。
我们分配了一个'Group'列来为线条着色，该列源自DataFrame的索引。
`plt.figure`函数设置图表大小，`plt.title`、`plt.xlabel`和`plt.ylabel`函数用于为图表添加标签。
最后，`plt.legend([])`用于隐藏图例，`plt.show()`显示图表。
此图表有助于可视化客户不同属性之间的关系，从而更容易识别模式和趋势。

### 冷知识

- 平行坐标图最早由阿尔弗雷德·因塞尔伯格在20世纪50年代提出。
- 这种图表在多元数据分析中特别有用，传统的二维图表在此类分析中往往力不从心。
- 在机器学习中，平行坐标图常用于可视化高维数据集中的特征重要性和关系。

### 4. 从文本数据生成词云

重要性 ★★★★☆
难度 ★★★☆☆

你是一家营销公司的数据分析师，你的经理要求你生成客户反馈中最常见词语的可视化表示。你的任务是从给定的文本数据集中创建一个词云。这将帮助营销团队快速掌握客户反馈的要点。编写一个Python代码来处理文本数据、生成词云并显示它。文本数据应在代码中创建。

### 数据生成代码示例

```python
text_data = 'customer feedback is very important important feedback helps us improve improve our services services are very very important customer satisfaction is key key to success'
```

### 图表答案

![](img/80effc19d3cefe34248d5c16bd393fc1_127_0.png)

### 代码答案

```python
import matplotlib.pyplot as plt
from wordcloud import WordCloud
text_data = 'customer feedback is very important important feedback helps us improve improve our services services are very very important customer satisfaction is key key to success'
wordcloud = WordCloud(width=800, height=400, background_color='white').generate(text_data)
plt.figure(figsize=(10, 5))
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis('off')
plt.show()
```

要从文本数据创建词云，如果尚未安装wordcloud库，首先需要安装它。
首先导入必要的库：用于显示词云的matplotlib.pyplot和用于生成词云的wordcloud库中的WordCloud。
接下来，创建一个名为text_data的字符串变量，其中包含客户反馈。此文本数据将用于生成词云。
创建一个WordCloud对象，指定宽度、高度和背景颜色等参数。使用WordCloud对象的`generate`方法从text_data生成词云。
然后，使用matplotlib.pyplot创建一个绘图。`imshow`函数用于显示词云图像，`interpolation='bilinear'`使词云看起来更平滑。使用`axis('off')`隐藏坐标轴，使词云外观更简洁。最后，使用`plt.show()`显示词云。
此代码片段处理文本数据，生成词云，并将其作为最常见词语的可视化表示进行显示。

### 冷知识

- 词云是可视化文本数据集中词语频率的一种流行方式。它们提供了一种快速直观的方式来理解文本中表达的主要主题或情感。
- 词云中每个单词的大小表示其在文本数据中的频率或重要性。较大的单词比较小的单词出现得更频繁或更重要。
- 词云通常用于营销、数据分析和社交媒体监控等多个领域，以识别趋势、关键词和关键短语。

### 5. 社交网络图可视化

重要性 ★★★★☆
难度 ★★★☆☆

你是一家社交媒体公司的数据分析师。你的任务是创建一个小型社区内社交连接的可视化。这将帮助公司理解网络结构并识别关键影响者。
创建一个Python脚本，根据以下数据生成网络图：
用户：[Alice, Bob, Charlie, David, Eve]
连接：[("Alice", "Bob"), ("Alice", "Charlie"), ("Bob", "David"), ("Charlie", "David"), ("David", "Eve")]
该图应显示每个用户的节点和代表他们连接的边。使用适当的标签和颜色来增强可视化效果。
编写生成和可视化此网络图的代码。

### 数据生成代码示例

```python
import networkx as nx
import matplotlib.pyplot as plt
users = ["Alice", "Bob", "Charlie", "David", "Eve"]
connections = [("Alice", "Bob"), ("Alice", "Charlie"), ("Bob", "David"), ("Charlie", "David"), ("David", "Eve")]
G = nx.Graph()
G.add_nodes_from(users)
G.add_edges_from(connections)
nx.draw(G, with_labels=True, node_color='lightblue', edge_color='gray', node_size=2000, font_size=15)
plt.show()
```

## 【图表答案】

社交网络图

![](img/80effc19d3cefe34248d5c16bd393fc1_130_0.png)

## 【代码答案】

```python
import networkx as nx
import matplotlib.pyplot as plt

users = ["Alice", "Bob", "Charlie", "David", "Eve"]
connections = [("Alice", "Bob"), ("Alice", "Charlie"), ("Bob", "David"), ("Charlie", "David"), ("David", "Eve")]

G = nx.Graph()
G.add_nodes_from(users)
G.add_edges_from(connections)

pos = nx.spring_layout(G)  # 使用Fruchterman-Reingold力导向算法定位节点
nx.draw(G, pos, with_labels=True, node_color='lightblue',
        edge_color='gray', node_size=2000, font_size=15)
plt.title("Social Network Graph")
plt.show()
```

要在Python中创建和可视化网络图，我们使用NetworkX库，它提供了创建、操作和研究复杂网络结构、动态和功能的工具。我们还使用Matplotlib进行可视化。

首先，我们导入必要的库：NetworkX和Matplotlib。然后，我们将用户及其连接关系定义为列表。`users`列表包含个人的姓名，`connections`列表包含表示他们之间关系的元组。

我们使用`nx.Graph()`创建一个空的图对象G。我们使用`G.add_nodes_from(users)`向图中添加节点（用户），使用`G.add_edges_from(connections)`添加边（连接）。

为了以视觉上吸引人的方式定位节点，我们使用`nx.spring_layout(G)`函数，该函数应用Fruchterman-Reingold力导向算法。该算法定位节点，使得所有边的长度大致相等，且节点分布均匀。

然后，我们使用`nx.draw()`绘制图形，指定节点的位置、标签、节点颜色、边颜色、节点大小和字体大小。最后，我们使用`plt.show()`显示图形。这创建了社交网络的可视化表示，使得识别关键连接和影响力人物变得更加容易。

## 【趣味知识】

网络图是社交网络分析（SNA）中的一个强大工具。它们有助于可视化网络中的关系和交互，使得识别模式和关键影响力人物变得更容易。用于节点定位的Fruchterman-Reingold算法是最流行的力导向算法之一，它平衡节点之间的排斥力和吸引力，以创建美观的布局。

### 6. 使用泰森多边形图可视化空间数据

重要性 ★★★★☆
难度 ★★★☆☆

一家房地产公司想要分析其房产在城市中的分布，并确定每处房产的影响范围。他们要求你创建一个泰森多边形图来可视化这些信息。

你的任务是：
- 在一个100x100的网格内，生成一个包含20处房产随机位置（x和y坐标）的数据集。
- 使用这些房产位置创建一个泰森多边形图。
- 绘制泰森多边形图，将房产位置显示为点，泰森多边形区域用不同颜色表示。
- 为图表添加标题和图例。
- 使用Python完成此任务，重点关注数据处理和可视化技术。
- 确保在代码中生成输入数据。

### 【数据生成代码示例】

```python
import numpy as np

np.random.seed(42)
properties = np.random.rand(20, 2) * 100
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_134_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import Voronoi

np.random.seed(42)
properties = np.random.rand(20, 2) * 100

vor = Voronoi(properties)

fig, ax = plt.subplots(figsize=(10, 10))

# 绘制泰森多边形图
regions = [r for r in vor.regions if -1 not in r and r]
for region in regions:
    polygon = [vor.vertices[i] for i in region]
    plt.fill(*zip(*polygon), alpha=0.4)

# 绘制房产位置
plt.plot(properties[:, 0], properties[:, 1], 'ko', markersize=8)

plt.title('Property Distribution and Areas of Influence')
plt.xlabel('X Coordinate')
plt.ylabel('Y Coordinate')
plt.xlim(0, 100)
plt.ylim(0, 100)

# 添加图例
plt.plot([], [], 'ko', label='Properties')
plt.plot([], [], color='C0', alpha=0.4, linewidth=10, label='Areas of Influence')
plt.legend()
plt.show()
```

这段代码演示了如何使用Python创建泰森多边形图来可视化空间数据。

让我们逐步分解这个过程：

**数据生成：**
我们使用NumPy生成代表房产位置的随机数据点。`np.random.rand(20, 2) * 100`创建了20对介于0到100之间的随机坐标。我们设置随机种子以确保可重复性。

**导入库：**
我们导入NumPy用于数据处理，Matplotlib用于绘图，以及SciPy的Voronoi函数用于创建泰森多边形图。

**创建泰森多边形图：**
我们使用`Voronoi(properties)`根据我们的房产位置计算泰森多边形图。

**设置绘图：**
我们使用`plt.subplots()`创建一个新的图形和坐标轴，并指定图形大小。

**绘制泰森多边形区域：**
我们遍历泰森多边形区域，排除任何包含-1（代表无穷大）的区域。对于每个区域，我们使用顶点坐标创建一个多边形，并用半透明颜色填充。

**绘制房产位置：**
我们使用`plt.plot()`添加代表房产位置的黑点（'ko'）。

**添加标签和标题：**
我们设置标题、x标签和y标签，为可视化提供上下文。

**设置绘图范围：**
我们使用`plt.xlim()`和`plt.ylim()`将绘图边界设置为与我们的数据范围（0到100）匹配。

**添加图例：**
我们使用`plt.plot([], [])`创建虚拟绘图，为房产和影响区域添加图例条目。

**显示绘图：**
最后，我们调用`plt.show()`来显示完成的泰森多边形图。

这段代码展示了Python数据可视化的几个关键方面：
- 使用NumPy进行随机数据生成
- 使用SciPy的Voronoi函数进行空间数据分析
- 使用Matplotlib进行高级绘图技术，包括自定义多边形和图例创建
- 在单个绘图中组合多种数据表示（点和多边形）

生成的泰森多边形图有效地可视化了房产的分布及其影响区域，为空间数据提供了清晰直观的表示。

## 【趣味知识】

- 泰森多边形图以乌克兰数学家格奥尔基·沃罗诺伊的名字命名，他在1908年定义并研究了这些结构。
- 泰森多边形图在房地产之外有广泛的应用，包括：
  - 在生态学中，用于研究动物领地和植物竞争
  - 在计算机图形学中，用于程序化纹理生成和网格生成
  - 在城市规划中，用于确定公共服务的最佳位置
- 泰森多边形图的对偶图称为德劳内三角剖分，它在计算几何中有其自身的一系列重要应用。
- 泰森多边形图可以扩展到三维或更多维度，尽管可视化变得更具挑战性。
- 在计算几何中，使用Fortune算法构建二维空间中n个点的泰森多边形图的时间复杂度为O(n log n)。
- 泰森多边形图的概念出现在自然界中，例如长颈鹿斑点的图案或蜂巢的结构。
- 在机器学习中，泰森多边形图与k近邻算法相关，可用于空间分类问题。

### 7. 创建用于调查结果的棒棒糖图

重要性 ★★★★☆
难度 ★★★☆☆

你正在为一家公司工作，该公司最近进行了一项调查，以衡量客户对各种服务的满意度。你的任务是使用棒棒糖图可视化调查结果，以清晰地展示满意度水平。

根据以下调查结果创建一个棒棒糖图：
- "服务A" - 85
- "服务B" - 90
- "服务C" - 75
- "服务D" - 80
- "服务E" - 95

请使用Python进行数据处理和可视化。你的解决方案应包括生成样本数据和创建棒棒糖图。

### 【数据生成代码示例】

```python
import pandas as pd

services = ['Service A', 'Service B', 'Service C', 'Service D', 'Service E']
scores = [85, 90, 75, 80, 95]
survey_data = pd.DataFrame({'Service': services, 'Score': scores})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_139_0.png)

## 【代码答案】

```python
import matplotlib.pyplot as plt
import pandas as pd

services = ['Service A', 'Service B', 'Service C', 'Service D', 'Service E']
scores = [85, 90, 75, 80, 95]
survey_data = pd.DataFrame({'Service': services, 'Score': scores})

fig, ax = plt.subplots()
ax.stem(survey_data['Service'], survey_data['Score'], use_line_collection=True)
ax.set_xlabel('Service')
ax.set_ylabel('Satisfaction Score')
ax.set_title('Customer Satisfaction Survey Results')
plt.show()
```

第一步是导入必要的库：用于数据处理的pandas和用于绘图的matplotlib。
我们定义了两个列表：`services`包含服务名称，`scores`包含对应的满意度分数。
然后将这些列表转换为pandas DataFrame，以便于数据处理。
接下来，我们使用matplotlib的`stem`函数创建一个棒棒糖图，这种图表非常适合此类可视化，因为它会从基线绘制垂直线到数据点。
我们通过设置x轴和y轴的标签以及为图表添加标题来自定义图表。
最后，使用`plt.show()`显示图表。

【小知识】
棒棒糖图是条形图的一种替代方案，常用于突出显示单个数据点。
当数据点有限且希望清晰地强调数值时，它们尤其有用。
matplotlib中的`stem`函数专门用于创建棒棒糖图，并且可以进行广泛的自定义。

### 8. 分类数据的点图

重要性 ★★★☆☆
难度 ★★☆☆☆

你是一名在零售公司工作的数据分析师。你的经理要求你可视化最近一次产品发布的客户满意度评分分布。评分是分类的，范围从“非常不满意”到“非常满意”。创建一个点图来显示每个评分类别的频率。使用Python进行数据处理和可视化。在代码中生成输入数据。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np

np.random.seed(0)
ratings = np.random.choice(['Very Unsatisfied', 'Unsatisfied',
'Neutral', 'Satisfied', 'Very Satisfied'], size=100, p=[0.1, 0.1,
0.2, 0.3, 0.3])
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_142_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
ratings = np.random.choice(['Very Unsatisfied', 'Unsatisfied',
'Neutral', 'Satisfied', 'Very Satisfied'], size=100, p=[0.1, 0.1,
0.2, 0.3, 0.3])
ratings_df = pd.DataFrame(ratings, columns=['Rating'])
rating_counts = ratings_df['Rating'].value_counts().sort_index()

plt.figure(figsize=(10, 6))
plt.plot(rating_counts.index, rating_counts.values, 'bo')
plt.title('Customer Satisfaction Ratings')
plt.xlabel('Rating')
plt.ylabel('Frequency')
plt.grid(True)
plt.show()
```

首先，我们导入必要的库：用于数据处理的pandas，用于生成随机数据的numpy，以及用于绘图的matplotlib。
我们设置一个随机种子以确保可重复性。
我们使用numpy的`random.choice`函数生成100个随机的客户满意度评分。
评分从五个类别中选择：“非常不满意”、“不满意”、“中立”、“满意”和“非常满意”，并为每个类别指定了概率。
接下来，我们从生成的评分创建一个pandas DataFrame。
然后，我们使用`value_counts`方法统计每个评分类别的出现次数，并对索引进行排序以确保类别按顺序排列。
我们使用matplotlib创建一个点图，将评分类别绘制在x轴上，频率绘制在y轴上。
我们添加了标题、x轴和y轴的标签，并启用了网格以提高可读性。
最后，使用`plt.show()`显示图表。

## 【小知识】

- 点图对于可视化分类数据的分布很有用，并且对于小型数据集来说，可能比条形图更容易解释。
- pandas中的`value_counts`方法是统计Series中唯一值的快速方法。
- 使用`np.random.seed(0)`设置随机种子可确保每次运行代码时生成的随机数据相同，这对于可重复性很有用。
- matplotlib的`plot`函数用途广泛，可以通过调整标记和线条样式用于各种类型的图表，包括点图。

### 9. 创建用于比较数据分析的哑铃图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名在多个城市运营的零售公司工作的数据分析师。
公司希望比较其前5大城市在两年（2022年和2023年）之间的每客户平均销售额。
他们相信这种可视化将帮助他们了解哪些城市的每客户平均销售额有所改善或下降。
你的任务是使用Python创建一个哑铃图来可视化这种比较。
该图表应清晰地显示每个城市在两年的每客户平均销售额，并用一条线连接以表示变化。

要求：
为5个城市创建样本数据，包含它们在2022年和2023年的每客户平均销售额。
使用matplotlib创建哑铃图。
对数据进行排序，使城市按2023年平均销售额从高到低排列。
为2022年和2023年的数据点使用不同的颜色，并为连接线使用第三种颜色。
为图表添加适当的标签、标题和图例。
确保y轴从0开始，以提供准确的视觉表示。
你的代码应在一个可执行的脚本中生成样本数据并创建哑铃图。

【数据生成代码示例】

```python
import numpy as np

np.random.seed(42)
cities = ['New York', 'Los Angeles', 'Chicago', 'Houston',
          'Phoenix']
sales_2022 = np.random.randint(500, 1000, 5)
sales_2023 = np.random.randint(600, 1100, 5)
data = list(zip(cities, sales_2022, sales_2023))
data.sort(key=lambda x: x[2], reverse=True)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_147_0.png)

## 【代码答案】

```python
import matplotlib.pyplot as plt
import numpy as np

# 生成样本数据
np.random.seed(42)
cities = ['New York', 'Los Angeles', 'Chicago', 'Houston', 'Phoenix']
sales_2022 = np.random.randint(500, 1000, 5)
sales_2023 = np.random.randint(600, 1100, 5)
data = list(zip(cities, sales_2022, sales_2023))
data.sort(key=lambda x: x[2], reverse=True)

# 准备绘图数据
cities, sales_2022, sales_2023 = zip(*data)
y_positions = range(len(cities))

# 创建图表
fig, ax = plt.subplots(figsize=(10, 6))

# 绘制连接线
ax.hlines(y=y_positions, xmin=sales_2022,
          xmax=sales_2023, color='gray', alpha=0.5)

# 绘制数据点
ax.scatter(sales_2022, y_positions, color='blue', s=50,
           label='2022')
ax.scatter(sales_2023, y_positions, color='red', s=50,
           label='2023')

# 自定义图表
ax.set_yticks(y_positions)
ax.set_yticklabels(cities)
ax.set_xlabel('每客户平均销售额 ($)')
ax.set_title('每客户平均销售额比较：2022年 vs 2023年')
ax.legend()

# 确保y轴从0开始
ax.set_xlim(0, max(max(sales_2022), max(sales_2023)) * 1.1)

# 显示图表
plt.tight_layout()
plt.show()
```

这段代码创建了一个哑铃图，用于比较五个城市在2022年和2023年之间的每客户平均销售额。

让我们分解代码并解释其关键组成部分：

数据生成：
我们使用NumPy生成用于分析的随机样本数据。
`np.random.seed(42)`确保随机数据的可重复性。
我们为城市及其对应的2022年和2023年销售数据创建列表。
然后根据2023年的销售额对数据进行降序排序。

数据准备：
我们将排序后的数据解压为城市和销售额的单独列表。
创建`y_positions`以确定每个城市在图表上的垂直位置。

图表创建：
我们使用`plt.subplots()`创建一个图形和坐标轴对象。
图形大小设置为10x6英寸，以提高可见性。

绘制数据：
为每个城市在2022年和2023年销售额之间绘制水平线（`hlines`）。
使用散点图创建2022年（蓝色）和2023年（红色）销售数据的点。

图表自定义：
我们将y轴刻度设置为与城市数量匹配，并用城市名称标记它们。
x轴标签为“每客户平均销售额 ($)”。
为图表添加标题以提高清晰度。
包含图例以区分2022年和2023年的数据点。

坐标轴调整：
我们将x轴设置为从0开始，并略微超过最大销售额值。
这确保了数据的准确视觉表示。

显示：
`plt.tight_layout()` 用于调整绘图布局以使其更合适。
最后，`plt.show()` 显示绘图。
这个哑铃图有效地可视化了每个城市在2022年至2023年间每位顾客平均销售额的变化。
水平线连接了每个城市的数据点，使得很容易看出哪些城市在平均销售额方面有所改善（线条向右上方倾斜）或下降（线条向右下方倾斜）。
根据2023年销售额对城市进行排序有助于快速识别表现最佳的城市。

## 【冷知识】

-   哑铃图，也称为DNA图或杠铃图，非常适合比较多个类别的两个数据点。
-   它们被称为“哑铃图”，是因为两个数据点和连接线形成的形状类似于力量训练中使用的哑铃。
-   哑铃图在前后对比中特别有用，例如比较两个不同时间段或条件下的数据。
-   虽然本例中使用了matplotlib，但其他Python库如Seaborn也提供了用更少代码创建哑铃图的函数。
-   数据可视化中的颜色选择至关重要。在此图中，使用对比色（蓝色和红色）有助于轻松区分两年。
-   在类似条形图的图表（包括哑铃图）中，将Y轴从零开始是数据可视化的一个最佳实践，因为它可以防止对差异大小的错误呈现。
-   对数据进行排序（本例中按2023年销售额）可以揭示在未排序数据中可能不明显的模式，例如整体趋势或异常值。

### 10. 生成分布数据的山脊图

重要性 ★★★★☆
难度 ★★★☆☆

你的任务是分析一家每月进行调查的公司的客户满意度分数分布情况。
该公司希望可视化这些分数在过去12个月中的变化情况。
你的任务是创建一个山脊图，显示每个月客户满意度分数的分布。
为过去12个月生成合成数据，并使用山脊图进行可视化。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd
# 为12个月的客户满意度分数生成合成数据
months = pd.date_range('2023-07-01', periods=12, freq='M').strftime('%Y-%m').tolist()
data = [np.random.normal(loc=75, scale=10, size=200) for _ in months]
# 创建DataFrame
df = pd.DataFrame({month: scores for month, scores in zip(months, data)})
df = df.melt(var_name='Month', value_name='Satisfaction')
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_152_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
# 为12个月的客户满意度分数生成合成数据
months = pd.date_range('2023-07-01', periods=12, freq='M').strftime('%Y-%m').tolist()
data = [np.random.normal(loc=75, scale=10, size=200) for _ in months]
# 创建DataFrame
df = pd.DataFrame({month: scores for month, scores in zip(months, data)})
df = df.melt(var_name='Month', value_name='Satisfaction')
# 绘制山脊图
plt.figure(figsize=(10, 8))
sns.violinplot(x='Satisfaction', y='Month', data=df, scale='width', inner=None)
plt.title('过去12个月客户满意度分数的山脊图')
plt.xlabel('满意度分数')
plt.ylabel('月份')
plt.show()
```

首先，我们导入必要的库：numpy、pandas、matplotlib.pyplot和seaborn。
Numpy和pandas对于数据操作至关重要，而matplotlib和seaborn用于数据可视化。
首先，我们为过去12个月的客户满意度分数生成合成数据。
我们使用`pd.date_range`创建一个月份列表，并将其格式化为字符串。
然后，对于每个月，我们使用`np.random.normal`生成200个随机满意度分数，这些分数遵循均值为75、标准差为10的正态分布。
接下来，我们从生成的数据创建一个pandas DataFrame。
DataFrame中的每一列代表一个月，每一行代表一个满意度分数。
然后，我们使用`melt`函数将DataFrame转换为适合绘图的长格式。
`melt`函数创建两列：'Month'和'Satisfaction'，这是seaborn绘图函数所必需的。
最后，我们使用seaborn的`violinplot`函数创建山脊图。
我们将x轴设置为'Satisfaction'，y轴设置为'Month'。
`scale='width'`参数确保小提琴的宽度具有可比性。
我们使用`inner=None`移除小提琴的内部部分，使图表看起来更清晰。
设置图表的标题和轴标签后，我们使用`plt.show()`显示图表。

## 【冷知识】

山脊图对于可视化变量在多个类别或时间段上的分布非常有用。
它们在显示分布随时间演变方面特别有帮助。
Seaborn的`violinplot`通常用于创建山脊图，因为它提供了数据密度的清晰表示。
调整`violinplot`函数中的`scale`参数有助于有效比较不同的分布。

### 11. 混淆矩阵的矩阵图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的任务是评估一个分类模型的性能，该模型根据客户的浏览历史预测他们是否会进行购买。
为此，你需要创建一个混淆矩阵并使用矩阵图进行可视化。
生成一个包含实际值和预测值的样本数据集，然后创建混淆矩阵的矩阵图。
确保你的代码正确输出图表。

### 【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
actual = np.random.choice([0, 1], size=100)
predicted = np.random.choice([0, 1], size=100)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_156_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.metrics import confusion_matrix
np.random.seed(42)
actual = np.random.choice([0, 1], size=100)
predicted = np.random.choice([0, 1], size=100)
cm = confusion_matrix(actual, predicted)
plt.figure(figsize=(8, 6))
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
            xticklabels=['预测为否', '预测为是'], yticklabels=['实际为否', '实际为是'])
plt.xlabel('预测值')
plt.ylabel('实际值')
plt.title('混淆矩阵')
plt.show()
```

要解决这个问题，你首先需要生成一个包含实际值和预测值的样本数据集。
这可以使用NumPy的`random.choice`函数来创建二进制值（0和1）的数组来完成。
一旦你有了数据，你就可以使用`sklearn.metrics`模块中的`confusion_matrix`函数来计算混淆矩阵。
混淆矩阵是一个表格，通常用于描述分类模型的性能。
它显示了真正例、真负例、假正例和假负例预测的计数。
接下来，为了可视化混淆矩阵，你可以使用seaborn库，它提供了一个用于绘制吸引人的统计图形的高级接口。
seaborn的`heatmap`函数可用于创建混淆矩阵的矩阵图。
在图中，你可以使用`annot`参数在每个单元格中显示计数，并使用`cmap`参数选择颜色映射。
x轴和y轴的标签可以使用`xticklabels`和`yticklabels`参数设置。
最后，你可以使用`plt.xlabel`、`plt.ylabel`和`plt.title`分别为图表添加标签和标题。
`plt.show`函数用于显示图表。

## 【冷知识】

-   混淆矩阵是评估分类模型性能的关键工具，尤其是在数据集不平衡的情况下。
-   真正例（TP）和真负例（TN）是模型正确预测正类和负类的情况。
-   假正例（FP）和假负例（FN）是模型错误预测正类和负类的情况。
-   混淆矩阵可用于计算其他重要指标，如准确率、精确率、召回率和F1分数。
-   Seaborn的`heatmap`函数提供了一种简单而强大的方式来可视化混淆矩阵，使结果更易于解释。

### 12. 绘制风向玫瑰图

重要性 ★★★★☆
难度 ★★★☆☆

你所在城市的一个地方气象站收集了过去一个月的风速和风向数据。他们需要一种可视化表示来分析风况模式。你的任务是使用Python创建一个风向玫瑰图，以帮助他们理解风速和风向的分布情况。请在代码中使用提供的示例数据来生成此图表。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
np.random.seed(0)
directions = np.random.choice(['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'], 100)
speeds = np.random.uniform(0, 20, 100)
data = pd.DataFrame({'direction': directions, 'speed': speeds})
```

【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_160_0.png)

【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.projections.polar import PolarAxes
np.random.seed(0)
directions = np.random.choice(['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'], 100)
speeds = np.random.uniform(0, 20, 100)
data = pd.DataFrame({'direction': directions, 'speed': speeds})

def wind_rose(data):
    direction_map = {'N': 0, 'NE': 45, 'E': 90, 'SE': 135, 'S': 180, 'SW': 225, 'W': 270, 'NW': 315}
    data['angle'] = data['direction'].map(direction_map)
    fig = plt.figure(figsize=(10, 8))
    ax = fig.add_subplot(111, projection='polar')
    bins = np.linspace(0, 20, 5)
    for i in range(len(bins)-1):
        subset = data[(data['speed'] >= bins[i]) & (data['speed'] < bins[i+1])]
        hist, bin_edges = np.histogram(subset['angle'], bins=np.arange(0, 361, 45))
        angles = np.deg2rad(np.arange(0, 360, 45))
        widths = np.deg2rad(45)
        ax.bar(angles, hist, width=widths, bottom=i, label=f'{bins[i]:.1f}-{bins[i+1]:.1f} m/s')
    ax.set_theta_zero_location('N')
    ax.set_theta_direction(-1)
    ax.set_xticks(angles)
    ax.set_xticklabels(['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'])
    ax.set_yticks(range(len(bins)))
    ax.set_yticklabels([f'{bins[i]:.1f}-{bins[i+1]:.1f}' for i in range(len(bins)-1)])
    plt.legend(loc='upper right', bbox_to_anchor=(1.1, 1.1))
    plt.title('Wind Rose Diagram')
    plt.show()
    wind_rose(data)
```

要创建风向玫瑰图，我们首先需要导入必要的库，如numpy、pandas和matplotlib。我们使用numpy的随机函数生成风向和风速的样本数据。数据存储在pandas DataFrame中。然后，我们使用字典将风向映射到相应的角度。`wind_rose`函数将风向转换为角度，并在极坐标图上绘制数据。我们将风速划分为多个区间，并将每个区间作为极坐标图中的一个条形图绘制出来，角度代表风向。条形的高度代表每个区间内风速的出现频率。我们将极坐标图配置为北在顶部，角度顺时针增加。最后，我们为图表添加标签和图例以使其清晰，并使用`plt.show()`显示图表。

【冷知识】

- 风向玫瑰图在气象学中常用于可视化特定时间段内的风况模式。
- 它们有助于理解盛行风向和风速，这对于航空、海上导航和城市规划等各种应用至关重要。
- 风向玫瑰的概念可以追溯到古代，当时水手们用它来导航。

### 13. 用于绩效目标的子弹图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你创建一个子弹图来可视化不同部门的绩效目标。该图表应显示实际绩效、目标以及范围（差、满意和好）。数据应在代码中生成。
创建一个Python脚本，生成必要的数据并使用子弹图进行可视化。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
# 生成样本数据
data = pd.DataFrame({
    'Department': ['Sales', 'Marketing', 'HR', 'IT', 'Finance'],
    'Actual': np.random.randint(50, 100, size=5),
    'Target': np.random.randint(70, 90, size=5),
    'Poor': [60] * 5,
    'Satisfactory': [80] * 5,
    'Good': [100] * 5
})
data
```

【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_164_0.png)

【代码答案】

```python
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np
# 生成样本数据
data = pd.DataFrame({
    'Department': ['Sales', 'Marketing', 'HR', 'IT', 'Finance'],
    'Actual': np.random.randint(50, 100, size=5),
    'Target': np.random.randint(70, 90, size=5),
    'Poor': [60] * 5,
    'Satisfactory': [80] * 5,
    'Good': [100] * 5
})
# 创建子弹图
fig, ax = plt.subplots(figsize=(10, 6))
for idx, row in data.iterrows():
    ax.broken_barh([(0, row['Poor'])], (idx - 0.4, 0.8), facecolors='red')
    ax.broken_barh([(row['Poor'], row['Satisfactory'] - row['Poor'])], (idx - 0.4, 0.8), facecolors='yellow')
    ax.broken_barh([(row['Satisfactory'], row['Good'] - row['Satisfactory'])], (idx - 0.4, 0.8), facecolors='green')
    ax.broken_barh([(0, row['Actual'])], (idx - 0.2, 0.4), facecolors='blue')
    ax.plot(row['Target'], idx, 'o', color='black')
ax.set_yticks(range(len(data)))
ax.set_yticklabels(data['Department'])
ax.set_xlabel('Performance')
ax.set_title('Department Performance Targets')
plt.show()
```

要在Python中创建子弹图，我们首先使用pandas和numpy生成样本数据。数据包括部门名称、实际绩效、目标绩效以及差、满意和好绩效的范围。
然后，我们使用matplotlib创建子弹图。`broken_barh`函数用于为不同的绩效范围创建水平条。`facecolors`参数用于设置不同范围的颜色：红色代表差，黄色代表满意，绿色代表好。
对于实际绩效，我们使用一个较窄的蓝色条形，以将其与绩效范围区分开来。
目标绩效使用`plot`函数用一个黑点标记。
y轴用部门名称标记，x轴代表绩效。图表标题设置为“Department Performance Targets”。
这种可视化有助于快速比较每个部门的实际绩效与其目标和预定义的绩效范围。

【冷知识】

- 子弹图由Stephen Few引入，旨在取代仪表盘中的仪表和计量器。它们更节省空间，并提供更清晰的绩效数据视图。子弹图在商业仪表盘中特别有用，用于可视化关键绩效指标（KPI）。

### 14. 使用时间序列数据创建地平线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家监控网站流量随时间变化的公司的数据分析师。你需要使用地平线图来可视化这些数据，以便轻松识别趋势和模式。数据包括过去一年每天的网站访问量。创建此时间序列数据的地平线图。为此练习生成合成数据。确保代码能高效地处理和可视化数据。

要求：
- 生成过去一年的每日网站流量数据。
- 处理数据以准备可视化。
- 创建地平线图以可视化数据中的趋势和模式。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
# 生成样本数据
np.random.seed(42)
dates = pd.date_range(start="2023-01-01", end="2023-12-31")
traffic = np.random.poisson(lam=200, size=len(dates))
# 创建DataFrame
data = pd.DataFrame({"Date": dates, "Traffic": traffic})
# 处理数据以用于地平线图
# 计算移动平均以平滑数据
data["Traffic_MA"] = data["Traffic"].rolling(window=7).mean().fillna(method='bfill')
# 显示数据
data.head()
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_169_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

## 生成示例数据
np.random.seed(42)
dates = pd.date_range(start="2023-01-01", end="2023-12-31")
traffic = np.random.poisson(lam=200, size=len(dates))

## 创建 DataFrame
data = pd.DataFrame({"Date": dates, "Traffic": traffic})

## 处理地平线图数据
data["Traffic_MA"] = data["Traffic"].rolling(window=7).mean().fillna(method='bfill')

## 为地平线图归一化数据
data["Traffic_MA_Norm"] = (data["Traffic_MA"] -
data["Traffic_MA"].mean()) / data["Traffic_MA"].std()

## 创建地平线图
fig, ax = plt.subplots(figsize=(14, 7))

## 绘制地平线图的不同层
colors = ["#1f77b4", "#ff7f0e", "#2ca02c", "#d62728",
          "#9467bd", "#8c564b", "#e377c2", "#7f7f7f", "#bcbd22",
          "#17becf"]
for i, color in enumerate(colors):
    layer = np.maximum(0, data["Traffic_MA_Norm"] - i) - \
            np.maximum(0, data["Traffic_MA_Norm"] - (i + 1))
    ax.fill_between(data["Date"], layer, color=color,
                    alpha=0.7)

## 设置标签和标题
ax.set_title("每日网站流量的地平线图")
ax.set_xlabel("日期")
ax.set_ylabel("归一化流量（移动平均）")
plt.show()
```

地平线图是一种有效的时间序列数据可视化方法，它通过将数据的不同波段层层叠加来展示。这种技术即使在大型数据集中也能帮助识别趋势和模式。要创建地平线图，请遵循以下步骤：

生成数据：使用泊松分布生成一个模拟一年内每日网站流量的随机数据集。这样做是为了简化问题并模拟真实网站流量数据的波动。日期使用 `pd.date_range` 创建，流量值使用 `np.random.poisson` 生成。

创建 DataFrame：使用 `pd.DataFrame` 将生成的日期和流量数据组合成一个 DataFrame。

处理数据：使用 `.rolling(window=7).mean()` 方法计算移动平均值，以平滑流量数据。这有助于减少噪声，使趋势更加明显。

归一化数据：通过减去均值并除以标准差来对移动平均数据进行归一化。归一化有助于标准化数据范围，使其适合用于地平线图。

创建地平线图：通过绘制归一化数据的不同层来创建地平线图。每一层代表一个值域，使用不同的颜色来区分这些波段。`fill_between` 函数用于用颜色填充层与层之间的区域，提供清晰的视觉区分。为图表添加标签和标题以增加清晰度。

通过遵循这些步骤，地平线图能够有效地可视化网站流量数据中的趋势和模式，使其更易于分析和解读。

【小知识】
地平线图对于大型数据集特别有用，因为传统的折线图或柱状图在这些情况下会变得杂乱且难以解读。它们由软件公司 Panopticon Software（现为 Altair 的一部分）推广，并常用于金融数据分析、气候数据可视化以及任何需要清晰表示时间序列数据的领域。将数据波段以不同颜色分层的概念，提供了一种紧凑且视觉上吸引人的表示方式，使得一眼就能发现异常和趋势。

### 15. 用于交通数据可视化的网络流图

重要性 ★★★★☆
难度 ★★★☆☆

你正在为一个城市交通部门工作，该部门希望可视化城市各个交叉路口之间的交通流量。
使用 Python 生成一个网络流图，以显示这些交叉路口之间的交通数据。
创建一个代表不同交叉路口之间交通流量的随机数据集，包含以下列：'Source'、'Target' 和 'Weight'。
'Source' 和 'Target' 列应包含交叉路口名称，'Weight' 列应代表交通流量强度。
使用合适的 Python 库可视化此网络。

【数据生成代码示例】

```python
import random
import pandas as pd

sources = ['A', 'B', 'C', 'D', 'E']
targets = ['F', 'G', 'H', 'I', 'J']

random.seed(0)
data = {'Source': [random.choice(sources) for _ in range(15)],
        'Target': [random.choice(targets) for _ in range(15)],
        'Weight': [random.randint(1, 100) for _ in range(15)]}
df = pd.DataFrame(data)
df.head()
```

# 【图表答案】

交叉路口间的交通流量

![](img/80effc19d3cefe34248d5c16bd393fc1_173_0.png)

# 【代码答案】

```python
import pandas as pd
import random
import matplotlib.pyplot as plt
import networkx as nx

sources = ['A', 'B', 'C', 'D', 'E']
targets = ['F', 'G', 'H', 'I', 'J']

random.seed(0)
data = {'Source': [random.choice(sources) for _ in range(15)],
        'Target': [random.choice(targets) for _ in range(15)],
        'Weight': [random.randint(1, 100) for _ in range(15)]}
df = pd.DataFrame(data)

G = nx.from_pandas_edgelist(df, 'Source', 'Target', True)
pos = nx.spring_layout(G)

plt.figure(figsize=(10, 7))
nx.draw(G, pos, with_labels=True, node_size=5000,
        node_color='skyblue', font_size=15, font_weight='bold')
edge_labels = nx.get_edge_attributes(G, 'Weight')
nx.draw_networkx_edge_labels(G, pos,
                             edge_labels=edge_labels, font_color='red')
plt.title('交叉路口间的交通流量')
plt.show()
```

要生成用于交通数据可视化的网络流图，我们首先导入必要的库：用于数据操作的 pandas、用于生成随机数据的 random、用于绘图的 matplotlib 以及用于创建网络图的 networkx。
我们定义源交叉路口和目标交叉路口，并使用随机种子以确保结果可复现。
然后，我们创建一个包含 'Source'、'Target' 和 'Weight' 列的数据集，以表示交叉路口之间的交通流量。
该数据集被转换为 pandas DataFrame。
接下来，我们使用 networkx 从 DataFrame 创建一个图，其中 'Source' 和 'Target' 作为节点，'Weight' 作为边属性。
我们使用弹簧布局算法定义节点的位置，并使用 matplotlib 绘制该图。
节点带有标签绘制，边则标注了相应的权重以显示交通流量强度。
最后，我们设置绘图标题并显示该图。

# 【小知识】

- 网络流图广泛应用于交通、电信和物流等多个领域，用于可视化和优化货物、信息和交通的流动。
- NetworkX 是一个强大的 Python 库，专门用于创建、操作和研究复杂网络及其动态。
- 交通数据的可视化有助于城市规划者和工程师识别拥堵点，并优化交通信号灯时序，以提高整体交通流效率。

### 16. 缺失数据热力图可视化

重要性 ★★★★★
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的任务是分析一个包含客户交易信息的数据集。
该数据集包含缺失值，你的经理希望可视化这些缺失值以了解数据质量。
创建一个热力图来可视化数据集中的缺失数据。
为模拟此场景，生成一个带有缺失值的示例数据集，然后绘制缺失数据的热力图。
使用 Python 进行数据操作和可视化。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np

np.random.seed(0)
data = pd.DataFrame({
    'CustomerID': np.arange(1, 101),
    'TransactionAmount': np.random.choice([np.nan, 50, 100, 150, 200], 100, p=[0.1, 0.3, 0.3, 0.2, 0.1]),
    'ProductID': np.random.choice([np.nan, 'P1', 'P2', 'P3', 'P4'], 100, p=[0.2, 0.3, 0.2, 0.2, 0.1]),
    'PurchaseDate': pd.date_range(start='2023-01-01', periods=100, freq='D')
})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_178_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

np.random.seed(0)
data = pd.DataFrame({
    'CustomerID': np.arange(1, 101),
    'TransactionAmount': np.random.choice([np.nan, 50, 100, 150, 200], 100, p=[0.1, 0.3, 0.3, 0.2, 0.1]),
    'ProductID': np.random.choice([np.nan, 'P1', 'P2', 'P3', 'P4'], 100, p=[0.2, 0.3, 0.2, 0.2, 0.1]),
    'PurchaseDate': pd.date_range(start='2023-01-01', periods=100, freq='D')
})
missing_data = data.isnull()
plt.figure(figsize=(10, 6))
sns.heatmap(missing_data, cbar=False, cmap='viridis')
plt.title('Heatmap of Missing Data')
plt.xlabel('Columns')
plt.ylabel('Rows')
plt.show()
```

首先，使用 Pandas 和 NumPy 创建一个示例数据集。该数据集包含 100 条记录，有四列：'CustomerID'、'TransactionAmount'、'ProductID' 和 'PurchaseDate'。使用 `np.random.choice` 方法在 'TransactionAmount' 和 'ProductID' 列中引入缺失值。然后，使用 DataFrame 的 `isnull` 方法创建一个布尔型 DataFrame，用于指示缺失值的存在。这个布尔型 DataFrame 使用 Seaborn 的 `heatmap` 函数进行可视化，其中缺失值以独特的颜色表示。使用 Matplotlib 为热力图添加标题和轴标签，以确保清晰度。

### 【小知识】

- 热力图是可视化缺失数据的强大工具，因为它能清晰、直观地展示数据集中缺失值的集中位置。
- Seaborn 的 `heatmap` 函数高度可定制，允许你更改颜色、添加注释以及修改其他美学方面以满足你的需求。
- 处理和可视化缺失数据是数据预处理的关键步骤，因为它有助于决定处理这些空缺的最佳方法，例如插补或删除缺失值。

### 17. 用于销售趋势分析的连接散点图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。
营销团队希望可视化其最畅销产品在过去 12 个月的销售趋势。
他们特别要求使用连接散点图来展示时间与销售量之间的关系。
你的任务是使用 Python 创建一个连接散点图，展示：
- 每月销售数据点
- 按时间顺序连接这些点的线
- 每个月份的清晰标签
- 适当的轴标签和标题

使用提供的代码生成 12 个月的销售示例数据。
然后，使用 matplotlib 创建连接散点图。
确保你的代码高效，并遵循 Python 数据可视化的最佳实践。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np

np.random.seed(42)
dates = pd.date_range(start='2023-01-01', end='2023-12-31', freq='M')
sales = np.random.randint(1000, 5000, size=12)
df = pd.DataFrame({'Date': dates, 'Sales': sales})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_182_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)
dates = pd.date_range(start='2023-01-01', end='2023-12-31', freq='M')
sales = np.random.randint(1000, 5000, size=12)
df = pd.DataFrame({'Date': dates, 'Sales': sales})

# 设置绘图
plt.figure(figsize=(12, 6))
plt.scatter(df['Date'], df['Sales'], s=50, color='blue', zorder=2)
plt.plot(df['Date'], df['Sales'], color='red', zorder=1)

# 自定义绘图
plt.title('Monthly Sales Trend (2023)', fontsize=16)
plt.xlabel('Month', fontsize=12)
plt.ylabel('Sales Volume', fontsize=12)
plt.grid(True, linestyle='--', alpha=0.7)

# 格式化 x 轴以显示月份名称
plt.gca().xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%b'))
plt.xticks(rotation=45)

# 为每个点添加标签
[plt.annotate(f'{sale}', (date, sale), textcoords="offset points", xytext=(0,10), ha='center') for date, sale in zip(df['Date'], df['Sales'])]

plt.tight_layout()
plt.show()
```

此代码创建了一个连接散点图来可视化每月销售数据。

以下是所使用的 Python 数据处理和可视化技术的详细说明：

**数据生成：**
我们使用 pandas 和 numpy 创建示例数据。
`pd.date_range()` 生成 2023 年按月间隔的一系列日期。
`np.random.randint()` 创建 1000 到 5000 之间的随机销售数字。
数据存储在 pandas DataFrame 中以便于操作。

**设置绘图：**
`plt.figure(figsize=(12, 6))` 创建一个具有指定尺寸的新图形。
`plt.scatter()` 绘制单个数据点（散点图）。
`plt.plot()` 用一条线连接这些点。
`zorder` 参数确保散点显示在线的上方。

**自定义绘图：**
`plt.title()`、`plt.xlabel()` 和 `plt.ylabel()` 设置标题和轴标签。
`plt.grid()` 为绘图添加网格以提高可读性。

**格式化 X 轴：**
`plt.gca().xaxis.set_major_formatter()` 格式化 x 轴以显示月份缩写。
`plt.xticks(rotation=45)` 旋转 x 轴标签以提高可见性。

**添加数据标签：**
使用 `plt.annotate()` 的列表推导式为每个数据点添加标签。
`'textcoords'` 和 `'xytext'` 参数将标签定位在每个点的上方。

**最终化和显示：**
`plt.tight_layout()` 调整绘图以适应图形区域。
`plt.show()` 显示最终绘图。

此代码演示了 Python 数据可视化中的关键概念：
- 使用 pandas 进行数据操作
- 使用 matplotlib 创建和自定义绘图
- 组合不同的绘图类型（散点图和折线图）
- 格式化轴标签和添加注释
- 使用列表推导式进行高效的数据标记

### 【小知识】

- 连接散点图对于展示两个变量之间的关系如何随时间演变特别有用。
- 这种类型的图表由《纽约时报》在其数据新闻报道中推广开来。
- 虽然这里使用了 matplotlib，但其他 Python 库如 Seaborn 或 Plotly 也可以使用不同的语法创建类似的可视化。
- matplotlib 中的 `zorder` 参数决定了绘图元素的绘制顺序，这对于确保所有组件的可见性至关重要。
- 列表推导式，如用于添加标签，是 Python 的一个强大功能，可以显著降低代码复杂性并提高可读性。
- matplotlib.dates 中的 DateFormatter 类是自定义绘图轴上日期表示的强大工具。
- 随机种子设置（`np.random.seed()`）确保随机数据生成的可重复性，这对于数据分析和可视化中获得一致的结果至关重要。

### 18. 人口统计数据的嵌套饼图

重要性 ★★★☆☆
难度 ★★★☆☆

你是一名市政府的数据分析师。你的任务是使用嵌套饼图可视化该市人口按年龄组和性别的分布情况。该市人口分为三个主要年龄组：儿童（0-14岁）、成人（15-64岁）和老年人（65岁以上）。每个年龄组进一步按性别（男性、女性）划分。
创建一个嵌套饼图来表示这些数据。数据如下：

- 儿童：男性（3000），女性（2800）
- 成人：男性（15000），女性（16000）
- 老年人：男性（4000），女性（4500）

### 【数据生成代码示例】

```python
import pandas as pd

data = {'Age Group': ['Children', 'Children', 'Adults', 'Adults', 'Seniors', 'Seniors'],
        'Gender': ['Male', 'Female', 'Male', 'Female', 'Male', 'Female'],
        'Population': [3000, 2800, 15000, 16000, 4000, 4500]}
df = pd.DataFrame(data)
```

## 【图表答案】

城市人口统计数据

![](img/80effc19d3cefe34248d5c16bd393fc1_187_0.png)

## 【代码答案】

```python
import pandas as pd
import matplotlib.pyplot as plt

data = {'Age Group': ['Children', 'Children', 'Adults', 'Adults', 'Seniors', 'Seniors'],
        'Gender': ['Male', 'Female', 'Male', 'Female', 'Male', 'Female'],
        'Population': [3000, 2800, 15000, 16000, 4000, 4500]}
df = pd.DataFrame(data)

groups = df.groupby('Age Group').sum().reset_index()
size1 = groups['Population'].values
size2 = df['Population'].values
labels1 = groups['Age Group'].values
labels2 = df.apply(lambda x: f"{x['Age Group']}-{x['Gender']}", axis=1).values

plt.figure(figsize=(8, 8))
ax = plt.gca()
ax.pie(size1, labels=labels1, radius=1, wedgeprops=dict(width=0.3, edgecolor='w'))
ax.pie(size2, labels=labels2, radius=0.7, wedgeprops=dict(width=0.3, edgecolor='w'))
plt.title('City Population Demographics')
plt.show()
```

要解决这个问题，首先导入必要的库：用于数据操作的 pandas 和用于绘图的 matplotlib。
首先，创建一个包含给定人口统计数据的字典，并使用 pandas 将其转换为 DataFrame。DataFrame 应包含年龄组、性别和人口数量列。
接下来，按 'Age Group' 列对数据进行分组，并对人口数量求和，以获得每个年龄组的总人口。重置分组数据的索引，以确保其正确对齐以便绘图。

提取饼图外环和内环的人口规模与标签。外环代表年龄组，内环代表每个年龄组内的性别分布。
使用 matplotlib 的 pie 函数创建嵌套饼图。外层饼图使用每个年龄组的总人口规模，内层饼图使用每个年龄组内各性别的人口规模。设置扇形的半径和宽度以创建嵌套效果。确保边缘颜色为白色，以实现更好的视觉分隔。
最后，设置图表标题并使用 `plt.show()` 显示图表。

【小知识】
嵌套饼图，也称为旭日图或多级饼图，是一种通过同心圆展示层次数据的可视化类型。外环代表层次结构的顶层，内环代表较低层级。这种图表特别适用于展示人口按子类别的细分，例如人口统计数据、按类别的销售额或组织结构。

### 19. 创建用于销售比较的哑铃点图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师，需要比较两个季度之间的销售业绩。公司为你提供了第一季度和第二季度各类产品的销售数据。你的任务是创建一个哑铃点图，以直观地展示每个类别在这两个季度之间的销售变化。该图表应清晰地显示两个季度的销售值及其差异。使用 Python 生成样本数据、处理数据并创建哑铃点图。确保包含适当的标签和格式，使图表易于解读。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(42)
categories = ['Electronics', 'Clothing', 'Home', 'Books', 'Sports', 'Food']
q1_sales = np.random.randint(100, 1000, len(categories))
q2_sales = q1_sales + np.random.randint(-200, 400, len(categories))
data = pd.DataFrame({'Category': categories, 'Q1_Sales': q1_sales, 'Q2_Sales': q2_sales})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_191_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(42)
categories = ['Electronics', 'Clothing', 'Home', 'Books', 'Sports', 'Food']
q1_sales = np.random.randint(100, 1000, len(categories))
q2_sales = q1_sales + np.random.randint(-200, 400, len(categories))
data = pd.DataFrame({'Category': categories, 'Q1_Sales': q1_sales, 'Q2_Sales': q2_sales})
fig, ax = plt.subplots(figsize=(10, 6))
y_positions = range(len(categories))
# 绘制连接 Q1 和 Q2 销售额的线条
[plt.plot([row.Q1_Sales, row.Q2_Sales], [i, i], 'o-',
color='gray', linewidth=1) for i, row in data.iterrows()]
# 绘制 Q1 销售额（蓝色点）
ax.scatter(data['Q1_Sales'], y_positions, color='blue', s=50,
label='Q1 Sales')
# 绘制 Q2 销售额（红色点）
ax.scatter(data['Q2_Sales'], y_positions, color='red', s=50,
label='Q2 Sales')
# 设置 y 轴标签和刻度
ax.set_yticks(y_positions)
ax.set_yticklabels(categories)
# 设置标签和标题
ax.set_xlabel('Sales ($)')
ax.set_title('Sales Comparison: Q1 vs Q2')
ax.legend()
# 添加网格线
ax.grid(True, axis='x', linestyle='--', alpha=0.7)
# 调整布局并显示图表
plt.tight_layout()
plt.show()
```

此代码创建了一个哑铃点图，用于比较不同产品类别在两个季度之间的销售数据。

让我们分解数据处理和可视化过程中的关键步骤：

数据生成：
我们使用 NumPy 为第一季度和第二季度生成随机销售数据。
`np.random.seed(42)` 确保了随机数据的可复现性。
我们创建一个 pandas DataFrame 来存储类别名称和销售数据。

**图表设置：**
我们使用 matplotlib 创建图表，将图形尺寸设置为 10x6 英寸。
创建 `y_positions` 变量以确定每个类别的垂直位置。

**绘制哑铃线：**
我们使用列表推导式和 `plt.plot()` 为每个类别绘制连接第一季度和第二季度销售额的线条。
这些线条为灰色，并在每端带有圆形标记。

**绘制销售点：**
我们使用 `ax.scatter()` 将第一季度销售额绘制为蓝色点，第二季度销售额绘制为红色点。
`s=50` 参数设置了点的大小。

**Y 轴格式化：**
我们将 y 轴刻度设置为与 `y_positions` 匹配，并用类别名称进行标记。

**标签和标题：**
我们为 x 轴添加了 "Sales ($)" 标签，并为图表设置了标题。
添加了图例以区分第一季度和第二季度的销售额。

**网格线：**
我们添加了垂直网格线，以便更容易读取销售值。

**最终调整：**
`plt.tight_layout()` 用于自动调整图表布局。
最后，`plt.show()` 显示图表。

这种可视化技术有效地展示了每个产品类别在第一季度和第二季度之间的销售变化。哑铃设计便于轻松比较两个数值，线条的长度表示变化的幅度。颜色编码（蓝色代表第一季度，红色代表第二季度）进一步增强了图表的可读性。

# 【小知识】

- ▸ 哑铃图，也称为 DNA 图或杠铃图，非常适合比较多个类别中的两个相关值。
- ▸ 这种图表因其类似于哑铃重量而得名，两个数据点由一条线连接。
- ▸ 哑铃图在商业环境中特别适用于前后对比，例如不同时间段的销售业绩。
- ▸ 使用 `np.random.seed()` 的技术在数据科学中对于可复现性至关重要，允许其他人生成相同的“随机”数据。
- ▸ 用于绘图的 Matplotlib 库具有高度可定制性，可以创建除哑铃图之外的多种统计图形。
- ▸ 在数据可视化中，“小多图”（为不同类别重复相同的图表类型）的原则在哑铃图中得到了有效应用。
- ▸ 本示例中 pandas DataFrame 的使用展示了其在处理结构化数据以进行分析和可视化任务方面的多功能性。

### 20. 创建层次数据的圆形填充图

重要性 ★★★★☆
难度 ★★★★☆

一位电子商务领域的客户希望使用圆形填充图来可视化其产品类别层次结构。他们提供了代表主类别、子类别以及每个子类别中产品数量的层次数据。你的任务是生成一个圆形填充图，以帮助他们更好地理解产品类别的分布和关系。

你需要为此练习创建样本数据。数据应具有以下结构：
类别 A
子类别 A1：150 个产品
子类别 A2：100 个产品
类别 B
子类别 B1：200 个产品
子类别 B2：50 个产品
子类别 B3：75 个产品
类别 C
子类别 C1：300 个产品

使用 Python 生成此数据并创建圆形填充图。

【数据生成代码示例】

```python
import pandas as pd
# 为圆形填充图创建层次数据
data = {
    'Category': ['A', 'A', 'B', 'B', 'B', 'C'],
    'Subcategory': ['A1', 'A2', 'B1', 'B2', 'B3', 'C1'],
    'Products': [150, 100, 200, 50, 75, 300]
}
# 转换为 DataFrame
df = pd.DataFrame(data)
df
```

# 【图表答案】

产品类别的圆形填充图

![](img/80effc19d3cefe34248d5c16bd393fc1_196_0.png)

# 【代码答案】

```python
import pandas as pd
import matplotlib.pyplot as plt
import squarify
# 为圆形填充图创建层次数据
data = {
    'Category': ['A', 'A', 'B', 'B', 'B', 'C'],
    'Subcategory': ['A1', 'A2', 'B1', 'B2', 'B3', 'C1'],
    'Products': [150, 100, 200, 50, 75, 300]
}
# 转换为 DataFrame
df = pd.DataFrame(data)
# 聚合数据以用于圆形填充图
agg_data = df.groupby(['Category',
'Subcategory']).sum().reset_index()
# 创建图表的尺寸和标签
sizes = agg_data['Products']
labels = agg_data['Subcategory'] + ' (' +
agg_data['Products'].astype(str) + ')'
# 创建圆形填充图
fig, ax = plt.subplots(figsize=(10, 8))
squarify.plot(sizes=sizes, label=labels, alpha=0.7, ax=ax)
ax.axis('off')
plt.title('Circular Packing Plot of Product Categories')
plt.show()
```

在此练习中，你需要使用客户提供的层次数据创建一个圆形填充图。
首先，你需要生成样本数据。我们创建一个包含主类别、子类别以及每个子类别中产品数量的字典。
然后，将此数据转换为 pandas DataFrame 以便于操作。
接下来，我们聚合数据以准备绘图。
我们按 'Category' 和 'Subcategory' 列对数据进行分组，对 'Products' 求和，以获得每个子类别的产品总数。
对于圆形填充图，我们使用 squarify 库，该库通常用于树状图可视化，但也适用于此类图表。

我们为图表准备尺寸和标签，这些数据来源于聚合后的数据。
`sizes`变量保存了每个子类别中的产品数量，而`labels`变量则是子类别名称及其各自产品数量的组合。
然后，我们使用`squarify.plot`创建图表，传入`sizes`和`labels`。我们将`alpha`参数设置为0.7以实现透明效果，并移除坐标轴以获得更好的可视化效果。
最后，我们设置标题并使用`plt.show()`显示图表。
这个过程有助于可视化产品类别内的分布和关系，使客户更容易理解他们的数据。

【小知识】
圆形填充图是树状图的一种变体，它以圆形布局显示层次数据。它们对于以更美观和节省空间的方式可视化类别内的比例非常有用。
虽然`squarify`通常用于树状图，但通过一些自定义，它也可以用于圆形填充图，这展示了Python可视化工具的灵活性。

### 21. 生成分布数据的蜂群图

重要性 ★★★★☆
难度 ★★★☆☆

你正在为一家市场研究公司工作。
你的任务是可视化不同产品类别的客户满意度分数的分布情况。
满意度分数范围从1到10，你拥有三个类别的数据：电子产品、服装和杂货。
生成一个蜂群图来显示这些类别的满意度分数分布。
使用提供的代码创建输入数据，然后编写代码生成图表。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd

np.random.seed(42) # 为了可重复性
categories = ['Electronics', 'Clothing', 'Groceries']
data = pd.DataFrame({
    'Category': np.random.choice(categories, 300),
    'Score': np.random.randint(1, 11, 300)
})
print(data.head())
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_200_0.png)

# 【代码答案】

```python
import numpy as np # 导入numpy进行数值运算
import pandas as pd # 导入pandas进行数据操作
import matplotlib.pyplot as plt # 导入matplotlib进行绘图
import seaborn as sns # 导入seaborn进行高级绘图

np.random.seed(42) # 为了可重复性
categories = ['Electronics', 'Clothing', 'Groceries'] # 定义产品类别
data = pd.DataFrame({ # 创建一个包含随机类别和分数的DataFrame
    'Category': np.random.choice(categories, 300),
    'Score': np.random.randint(1, 11, 300)
})
plt.figure(figsize=(10, 6)) # 设置图表尺寸
sns.swarmplot(x='Category', y='Score', data=data) # 创建蜂群图
plt.title('Distribution of Customer Satisfaction Scores') # 设置标题
plt.xlabel('Product Category') # 设置x轴标签
plt.ylabel('Satisfaction Score') # 设置y轴标签
plt.show() # 显示图表
```

要在Python中创建蜂群图，你需要使用seaborn库，它构建在matplotlib之上。
首先，导入必要的库：numpy用于数值运算，pandas用于数据操作，matplotlib用于绘图，seaborn用于高级绘图功能。
使用`np.random.seed(42)`设置随机种子，以确保生成的随机数是可重复的。
将产品类别定义为一个列表：`categories = ['Electronics', 'Clothing', 'Groceries']`。
接下来，使用`np.random.choice`生成类别，使用`np.random.randint`生成分数，创建一个包含随机类别和满意度分数的DataFrame `data`。
要生成图表，使用`plt.figure(figsize=(10, 6))`设置图表尺寸。
使用`sns.swarmplot`函数创建蜂群图，指定x轴为DataFrame的'Category'列，y轴为'Score'列。
使用`plt.title`、`plt.xlabel`和`plt.ylabel`添加标题和轴标签，使图表更具信息性。
最后，使用`plt.show()`显示图表。
这个过程演示了如何使用Python操作数据和可视化分布，帮助你理解如何创建信息丰富且视觉吸引力强的图表。

【小知识】
- 蜂群图对于显示所有数据点以展示分布和密度特别有用，且不会重叠，这与箱线图或直方图不同。
- 建立在matplotlib之上的seaborn库简化了复杂的可视化，并提供了美观的默认样式。
- numpy中的随机种子确保随机数生成是可重复的，这对于一致的数据分析结果至关重要。

### 22. 分布数据的Joy图

重要性 ★★★☆☆
难度 ★★★☆☆

你正在一家零售公司担任数据分析师。你的任务是可视化不同地区月度销售数据的分布，以识别模式和趋势。你决定使用Joy图（也称为山脊图）来显示每个地区的销售数据分布。生成五个地区12个月的样本销售数据，并创建一个Joy图来可视化这些分布。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd

regions = ['North', 'South', 'East', 'West', 'Central']
# 创建一个字典来存储销售数据
data = {'Month': np.tile(np.arange(1, 13), len(regions)),
        'Region': np.repeat(regions, 12),
        'Sales': np.random.randint(1000, 5000, 12 * len(regions))}
# 将字典转换为DataFrame
df = pd.DataFrame(data)
df
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_204_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 创建样本数据
regions = ['North', 'South', 'East', 'West', 'Central']
data = {'Month': np.tile(np.arange(1, 13), len(regions)),
        'Region': np.repeat(regions, 12),
        'Sales': np.random.randint(1000, 5000, 12 * len(regions))}
df = pd.DataFrame(data)

# 设置绘图
sns.set(style='whitegrid')
g = sns.FacetGrid(df, row='Region', hue='Region',
                  aspect=4, height=1.5, palette='muted')

# 绘制每个分布
g.map(sns.kdeplot, 'Sales', fill=True)
g.map(plt.axhline, y=0, lw=2, clip_on=False)
g.fig.subplots_adjust(hspace=-0.3)

# 移除与重叠效果不佳的坐标轴细节
g.set_titles("")
g.set(yticks=[])
g.despine(bottom=True, left=True)

# 显示图表
plt.show()
```

第一步涉及导入必要的库：numpy、pandas、matplotlib和seaborn。
这些库对于数据操作和可视化至关重要。
接下来，使用numpy生成样本销售数据，为不同地区创建月份和随机销售值的数组。
数据被组织成一个字典，然后转换为pandas DataFrame。
这个DataFrame将用于绘图。
可视化使用seaborn设置，seaborn是一个用于绘制吸引人的统计图形的高级接口。
使用`FacetGrid`函数创建一个网格，用于按地区绘制销售数据的分布。
使用seaborn的`kdeplot`函数绘制每个地区的核密度估计图，`fill=True`参数用于填充曲线下方的区域。
对图表进行了一些美学调整：隐藏轴标题、移除y轴刻度，以及使用`despine`移除顶部和右侧的脊线，以获得更简洁的外观。
使用`subplots_adjust`方法调整图表之间的间距，以实现Joy图特有的重叠效果。
最后，调用`plt.show()`显示图表。这一步渲染Joy图，显示每个地区在不同月份的销售数据分布。

【小知识】
Joy图得名于Joy Division乐队标志性专辑《Unknown Pleasures》的封面，该封面以一系列堆叠的线图为特色。
这些图表对于可视化跨多个类别或时间段的数据分布特别有用。

### 23. 相关性矩阵热力图

重要性 ★★★☆☆
难度 ★★☆☆☆

你是一家零售公司的分析师。你的任务是理解不同销售指标之间的关系。为以下销售数据创建相关性矩阵的热力图：总销售额、在线销售额、店内销售额和折扣金额。目标是可视化相关性，以帮助团队理解这些指标之间的关系。编写Python代码生成此热力图。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# 创建一个包含销售数据的DataFrame
data = {
    'total_sales': np.random.randint(1000, 5000, 100),
    'online_sales': np.random.randint(200, 3000, 100),
    'in_store_sales': np.random.randint(500, 4000, 100),
    'discount_amount': np.random.uniform(5, 50, 100)
}
df = pd.DataFrame(data)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_208_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# 创建一个包含销售数据的DataFrame
df = pd.DataFrame({
    'total_sales': np.random.randint(1000, 5000, 100),
    'online_sales': np.random.randint(200, 3000, 100),
    'in_store_sales': np.random.randint(500, 4000, 100),
    'discount_amount': np.random.uniform(5, 50, 100)
})

# 计算相关性矩阵
corr_matrix = df.corr()

# 创建热力图
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm')
plt.title('相关性矩阵热力图')
plt.show()
```

代码首先导入必要的库：pandas用于数据操作，numpy用于数值计算，seaborn用于数据可视化，matplotlib用于绘图。创建了一个包含四列的DataFrame `df`，分别代表不同的销售指标：总销售额、线上销售额、店内销售额和折扣金额。为每列生成随机值以模拟销售数据。
使用`.corr()`方法计算DataFrame的相关性矩阵。该矩阵显示了各列之间的成对相关系数，表明它们之间的关联强度。
使用seaborn的`heatmap`函数创建相关性矩阵的热力图。`annot=True`参数将相关值添加到热力图单元格中，`cmap='coolwarm'`指定了配色方案。使用`plt.title()`为图表设置标题“相关性矩阵热力图”，并使用`plt.show()`显示热力图。

### 【小知识】

相关性矩阵是一个显示变量之间相关系数的表格。表格中的每个单元格显示两个变量之间的相关性。其值范围在-1到1之间。值越接近1表示强正相关，而值越接近-1表示强负相关。值在0附近表示无相关性。热力图对于可视化大型数据集中相关性的强度和方向非常有用。

### 24. 生成用于客户满意度分析的配对网格图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。公司已收集了其新产品线在多个维度上的客户满意度数据。你的任务是创建一个配对网格图，以可视化不同满意度指标之间的关系。数据集包含以下变量：
- 总体满意度（1-10分制）
- 产品质量（1-10分制）
- 客户服务（1-10分制）
- 价格满意度（1-10分制）
- 推荐可能性（1-10分制）

使用seaborn创建一个配对网格图，以可视化这些变量之间的关系。该图应包括每对变量的散点图和每个单独变量的直方图。使用不同的颜色来增强可读性。你的代码应在脚本内生成样本数据，并生成配对网格图，无需任何外部数据文件。

### 【数据生成代码示例】

```python
import numpy as np

np.random.seed(42)
n_samples = 200
overall_satisfaction = np.random.randint(1, 11, n_samples)
product_quality = np.random.randint(1, 11, n_samples)
customer_service = np.random.randint(1, 11, n_samples)
price_satisfaction = np.random.randint(1, 11, n_samples)
likelihood_to_recommend = np.random.randint(1, 11, n_samples)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_213_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

np.random.seed(42)
n_samples = 200
data = pd.DataFrame({
    'Overall Satisfaction': np.random.randint(1, 11, n_samples),
    'Product Quality': np.random.randint(1, 11, n_samples),
    'Customer Service': np.random.randint(1, 11, n_samples),
    'Price Satisfaction': np.random.randint(1, 11, n_samples),
    'Likelihood to Recommend': np.random.randint(1, 11, n_samples)
})

sns.set(style="ticks", color_codes=True)
g = sns.PairGrid(data)
g.map_diag(plt.hist)
g.map_offdiag(plt.scatter)
g.add_legend()
plt.tight_layout()
plt.show()
```

此代码生成一个配对网格图，以可视化不同客户满意度指标之间的关系。
让我们分解代码并解释其关键组成部分：

**数据生成：**
我们使用NumPy为满意度指标生成随机数据。
我们创建一个包含200个样本和5个变量的pandas DataFrame。
每个变量都是随机生成的，值在1到10之间。

**数据可视化：**
我们使用seaborn，一个建立在matplotlib之上的统计数据可视化库。
`sns.PairGrid(data)`函数创建一个坐标轴网格，用于绘制数据集中变量间的成对关系。

**绘图：**
`g.map_diag(plt.hist)`在对角线坐标轴上绘制直方图，显示每个变量的分布。
`g.map_offdiag(plt.scatter)`在非对角线坐标轴上为每对变量创建散点图。
这使我们能够同时看到单个变量的分布和变量对之间的关系。

**自定义：**
`sns.set(style="ticks", color_codes=True)`设置图表的视觉风格。
`g.add_legend()`为图表添加图例，以便更好地解读。
`plt.tight_layout()`调整图表布局以防止重叠。

**显示：**
`plt.show()`显示最终的图表。

这个配对网格图对于探索多变量数据特别有用。
它使我们能够快速识别多个变量之间的模式、相关性和分布。
例如，我们可以轻松发现总体满意度和推荐可能性之间是否存在强相关性，或者产品质量是均匀分布还是偏态分布。
使用散点图进行成对比较有助于识别变量之间的线性或非线性关系，而对角线上的直方图则提供了每个单独指标的分布情况。
这种可视化技术在客户满意度分析中极具价值，因为它全面概述了客户体验的不同方面如何相互关联，帮助企业识别改进领域并理解哪些因素最强烈地影响整体客户满意度。

### 【小知识】

- 配对网格图，也称为散点图矩阵或SPLOM，由John W. Tukey和Paul A. Tukey于1981年提出。
- 用于创建此图的库seaborn，其名称来源于C.S. Lewis的小说《黎明踏浪号》中的一个角色。
- 使用散点图矩阵来可视化多变量数据关系的概念可以追溯到1920年代，但随着1970年代和1980年代计算机图形学的出现而变得更加流行。
- 配对网格图在探索性数据分析（EDA）中特别有用，这一概念由John Tukey在其1977年的著作《探索性数据分析》中推广。
- 配对网格图中的对角线元素可以自定义显示各种类型的单变量图，而不仅仅是直方图。常见的替代方案包括核密度估计或箱线图。
- 在具有许多变量的大型数据集中，配对网格图可能会变得杂乱。可以使用高级技术（如层次聚类）来对变量进行排序，从而更有效地揭示模式。
- 本示例中使用的seaborn库建立在matplotlib之上，而matplotlib又受到MATLAB绘图功能的启发。
- 配对网格图不仅限于连续变量。它们也可以用于分类数据，其中非对角线图可能显示箱线图或小提琴图，而不是散点图。

### 25. 分类数据的分面网格图

重要性 ★★★★☆
难度 ★★★☆☆

一家零售公司希望分析不同地区和产品类别的销售业绩。他们拥有销售额、地区和产品类别的数据。你的任务是创建一个分面网格图，以可视化销售额在这些类别和地区之间的分布。使用提供的样本数据生成图表。确保图表清晰且信息丰富。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np

# 生成样本数据
np.random.seed(42)
regions = ['North', 'South', 'East', 'West']
categories = ['Electronics', 'Clothing', 'Groceries']
data = {
    'Region': [regions[np.random.randint(0, 4)] for _ in range(100)],
    'Category': [categories[np.random.randint(0, 3)] for _ in range(100)],
    'Sales': np.random.randint(100, 1000, 100)
}
df = pd.DataFrame(data)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_218_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# Generate sample data
np.random.seed(42)
regions = ['North', 'South', 'East', 'West']
categories = ['Electronics', 'Clothing', 'Groceries']
data = {
    'Region': [regions[np.random.randint(0, 4)] for _ in range(100)],
    'Category': [categories[np.random.randint(0, 3)] for _ in range(100)],
    'Sales': np.random.randint(100, 1000, 100)
}
df = pd.DataFrame(data)

# Create the FacetGrid plot
g = sns.FacetGrid(df, col="Region", row="Category",
                  margin_titles=True)
g.map(sns.histplot, "Sales")
plt.show()
```

要创建分类数据的分面网格图，您首先需要生成一个样本数据集。在本例中，该数据集包含按地区和产品类别分类的销售数据。数据使用NumPy的随机函数生成，以确保数值的多样性和随机分布。pandas库用于从生成的数据创建DataFrame。可视化过程的核心是使用Seaborn的FacetGrid类。FacetGrid允许您根据分类变量的值创建一个绘图网格。在本例中，网格由数据集中的“Region”和“Category”列定义。网格中的每个单元格代表一个地区和一个类别的组合，销售数据在每个单元格内进行可视化。map方法用于将特定的绘图函数（本例中为`sns.histplot`）应用于网格中的每个单元格。最后，调用`plt.show()`来显示图表。这种方法提供了一种清晰且有组织的方式来可视化销售金额在不同地区和产品类别中的分布情况，从而更容易识别数据中的模式和趋势。

### 【小知识】

- Seaborn的FacetGrid对于可视化多维分类数据中的复杂关系特别有用。
- FacetGrid可以进行广泛的自定义，包括调整网格大小、添加标题以及修改绘图的外观。
- 直方图、散点图和其他类型的绘图都可以在FacetGrid中使用，以各种方式表示数据。
- FacetGrid中的`margin_titles`参数有助于在边距上显示行和列的标题，使网格更易于阅读。

### 26. 绘制线性回归图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名零售公司的数据分析师。公司希望了解广告支出与销售额之间的关系。你的任务是为给定的数据创建一个散点图，并拟合一条线性回归线来可视化这种关系。在代码中生成数据，创建图表并显示它。使用Python的数据处理和可视化库来实现这一点。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd

# Generate sample data
np.random.seed(0)
advertising_spend = np.random.uniform(1000, 5000, 100)
sales = 5 * advertising_spend + np.random.normal(0, 1000, 100)

# Create DataFrame
data = pd.DataFrame({'Advertising Spend': advertising_spend, 'Sales': sales})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_222_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression

# Generate sample data
np.random.seed(0)
advertising_spend = np.random.uniform(1000, 5000, 100)
sales = 5 * advertising_spend + np.random.normal(0, 1000, 100)

# Create DataFrame
data = pd.DataFrame({'Advertising Spend': advertising_spend, 'Sales': sales})

# Fit linear regression model
model = LinearRegression()
model.fit(data[['Advertising Spend']], data['Sales'])
sales_pred = model.predict(data[['Advertising Spend']])

# Plot data and regression line
plt.figure(figsize=(10, 6))
sns.scatterplot(x='Advertising Spend', y='Sales', data=data)
plt.plot(data['Advertising Spend'], sales_pred, color='red', label='Linear Regression Line')
plt.xlabel('Advertising Spend')
plt.ylabel('Sales')
plt.title('Linear Relationship between Advertising Spend and Sales')
plt.legend()
plt.show()
```

首先，我们导入必要的库：numpy、pandas、matplotlib、seaborn和sklearn。numpy用于数值运算，pandas用于数据操作，matplotlib和seaborn用于绘图，sklearn用于线性回归模型。我们使用numpy的uniform函数生成广告支出的随机数据，该函数创建100个介于1000到5000之间的数据点。为了模拟销售数据，我们假设存在线性关系，即销售额是广告支出的五倍加上一些随机噪声。这种噪声使用numpy的normal函数添加，以使数据更真实。我们将生成的数据存储在pandas DataFrame中，以便于操作和绘图。接下来，我们使用sklearn的LinearRegression类拟合线性回归模型。我们使用广告支出作为预测变量，销售额作为目标变量来训练模型。拟合模型后，我们使用它根据广告支出来预测销售额。在可视化方面，我们使用seaborn的scatterplot函数创建广告支出与销售额的散点图。我们还使用matplotlib的plot函数绘制回归线，将x值设置为广告支出，y值设置为预测的销售额。为了清晰起见，添加了标签和标题，并使用图例来区分数据点和回归线。最后，我们使用`plt.show()`显示图表。

### 【小知识】

线性回归是最简单、最常用的机器学习算法之一。它假设输入变量（自变量）和单个输出变量（因变量）之间存在线性关系。目标是找到最能拟合数据的直线，使观测值与预测值之间的平方差之和最小化。这种方法具有高度的可解释性，使其在经济学、生物学和社会科学等各个领域理解变量之间的关系时非常有价值。

### 27. 为回归分析创建残差图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名房地产公司的数据分析师。公司希望了解房屋价格与其平方英尺数之间的关系。他们收集了近期房屋销售的数据，包括每套房屋的价格和平方英尺数。你的任务是创建一个线性回归模型，根据平方英尺数预测房屋价格，然后创建一个残差图来评估模型的性能。具体来说，你需要：
- 生成房屋价格和平方英尺数的样本数据。
- 执行线性回归分析。
- 创建一个残差图，以可视化实际价格与预测价格之间的差异。
- 为图表添加适当的标签和标题。
- 编写一个Python脚本，使用NumPy、Pandas、Matplotlib和Scikit-learn等库来完成这些任务。
- 确保在代码中创建样本数据。

### 【数据生成代码示例】

```python
import numpy as np

np.random.seed(42)
square_footage = np.random.uniform(1000, 5000, 100)
price = 100000 + 200 * square_footage + np.random.normal(0, 50000, 100)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_226_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

np.random.seed(42)
square_footage = np.random.uniform(1000, 5000, 100)
price = 100000 + 200 * square_footage + np.random.normal(0, 50000, 100)

df = pd.DataFrame({'Square Footage': square_footage, 'Price': price})
X = df[['Square Footage']]
y = df['Price']

model = LinearRegression()
model.fit(X, y)
predictions = model.predict(X)
residuals = y - predictions

plt.figure(figsize=(10, 6))
plt.scatter(predictions, residuals, color='blue', alpha=0.6)
plt.axhline(y=0, color='red', linestyle='--')
plt.xlabel('Predicted House Prices')
plt.ylabel('Residuals')
plt.title('Residual Plot for House Price Prediction')
plt.show()
```

这段代码演示了如何使用Python为回归分析创建残差图。让我们逐步分解这个过程：

**数据生成：**
我们首先为分析生成样本数据。我们创建两个数组：`square_footage`和`price`。`square_footage`数组包含介于1000到5000之间的随机值，代表房屋的平方英尺数。`price`数组是根据与平方英尺数的线性关系计算得出的，再加上一些随机噪声以模拟现实世界的变异性。

**数据准备：**
我们从生成的数据创建一个pandas DataFrame。此步骤将我们的数据组织成结构化格式，使其更易于处理。

**线性回归：**
我们使用scikit-learn的LinearRegression类来创建和拟合我们的模型。

我们将数据分为特征（X）和目标（y）。
在这种情况下，'Square Footage'（平方英尺）是我们的特征，而'Price'（价格）是我们的目标。
'fit'方法在我们的数据上训练模型。

## 进行预测：

我们使用训练好的模型对输入数据进行预测。
这些预测代表了基于平方英尺估算的房屋价格。

## 计算残差：

残差是实际值（y）与预测值之间的差异。
我们通过从实际价格中减去预测值来计算这些残差。

## 创建残差图：

我们使用matplotlib来创建残差图。

以下是绘图代码各部分的作用：
plt.figure(figsize=(10, 6))：设置绘图的大小。
plt.scatter(predictions, residuals, color='blue', alpha=0.6)：
创建预测价格与残差的散点图。
alpha参数设置点的透明度。
plt.axhline(y=0, color='red', linestyle='--')：在y=0处添加一条水平线，以帮助可视化残差在零线上下分布的情况。
plt.xlabel()和plt.ylabel()：为x轴和y轴添加标签。
plt.title()：为绘图添加标题。
plt.show()：显示绘图。

生成的残差图使我们能够直观地评估回归模型的性能。
在理想情况下，残差应随机分布在y=0的水平线周围。
残差图中的任何模式都可能表明模型存在问题，例如非线性或异方差性。

本练习展示了Python数据操作和可视化中的关键技能，包括使用NumPy进行数值运算、Pandas进行数据结构化、scikit-learn进行机器学习任务，以及matplotlib创建信息丰富的可视化图表。

## 【小知识】

- 残差图是回归分析中用于检查线性回归假设的关键工具。
- 一个完美的残差图应显示点的随机散布，没有可辨别的模式。
- 残差图中的模式可能表明存在问题，如非线性、异方差性，或需要添加额外的预测变量。
- 本例中使用的scikit-learn库是Python中最流行的机器学习库之一。
- 在房地产分析中，通常会包含平方英尺以外的因素（如位置、房屋年龄等），以获得更准确的价格预测。
- numpy.random.seed()函数用于确保随机数生成的可重复性，这对于数据科学项目中获得一致的结果非常重要。
- plt.scatter()中的alpha参数控制点的可视化透明度，这对于可视化重叠的数据点很有用。

### 28. 调查数据的分类图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家公司的数据分析师，该公司最近进行了一项调查，以了解客户对不同产品类别的偏好。调查结果包括100位客户的回复，每位客户对三个产品类别进行了偏好评分：'Electronics'（电子产品）、'Clothing'（服装）和'Groceries'（食品杂货）。你的任务是生成一个分类图来可视化调查数据。在代码中创建输入数据，并确保显示绘图。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
data = pd.DataFrame({
    'CustomerID': range(1, 101),
    'Electronics': np.random.randint(1, 6, 100),
    'Clothing': np.random.randint(1, 6, 100),
    'Groceries': np.random.randint(1, 6, 100)
})
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_231_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(0)
data = pd.DataFrame({
    'CustomerID': range(1, 101),
    'Electronics': np.random.randint(1, 6, 100),
    'Clothing': np.random.randint(1, 6, 100),
    'Groceries': np.random.randint(1, 6, 100)
})
data_melted = pd.melt(data, id_vars=['CustomerID'],
                      value_vars=['Electronics', 'Clothing', 'Groceries'],
                      var_name='Category', value_name='Rating')
sns.catplot(data=data_melted, kind='box', x='Category',
            y='Rating')
plt.title('Customer Preferences for Product Categories')
plt.show()
```

首先，我们导入必要的库：pandas用于数据操作，numpy用于生成随机数据，seaborn用于绘图，matplotlib用于显示绘图。
我们使用np.random.seed(0)设置随机种子，以确保随机数据的可重复性。
接下来，我们创建一个名为data的DataFrame，包含100行，每行代表一位客户。
该DataFrame包含'CustomerID'、'Electronics'、'Clothing'和'Groceries'列，其中的随机整数值（1到5之间）代表客户评分。
然后，我们使用pd.melt函数将DataFrame从宽格式转换为长格式。
该函数接受原始DataFrame并创建一个新的DataFrame，其中每一行代表特定类别的单个评分。
id_vars参数指定要保留为标识符的列，value_vars参数指定要转换的列。
生成的DataFrame有三列：'CustomerID'、'Category'和'Rating'。
接下来，我们使用seaborn的catplot函数创建分类图。
我们将数据源指定为data_melted，绘图类型指定为'box'，x轴和y轴分别指定为'Category'和'Rating'。
最后，我们使用plt.title设置绘图标题，并使用plt.show显示绘图。

### 【小知识】

- Seaborn建立在matplotlib之上，提供了一个高级接口，用于绘制美观且信息丰富的统计图形。
- pd.melt函数对于将数据转换为适合绘图和分析的格式特别有用。
- 箱线图对于可视化数据分布和识别异常值很有用。它们显示数据的中位数、四分位数和潜在的异常值。
- 设置随机种子确保生成的随机数是可重复的，这对于调试和共享结果至关重要。

### 29. 创建分类数据的条形图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你可视化不同产品类别的销售额分布，以识别任何模式或异常。创建一个条形图来显示此信息。生成一个具有以下结构的示例数据集：
类别：'Electronics'（电子产品）、'Clothing'（服装）、'Home & Kitchen'（家居与厨房）
销售额：10到500之间的随机值
使用Python创建此可视化。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
categories = ['Electronics', 'Clothing', 'Home & Kitchen']
data = pd.DataFrame({
    'Category': [categories[i % 3] for i in range(300)],
    'Sales Amount': np.random.randint(10, 501, 300)
})
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_235_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
categories = ['Electronics', 'Clothing', 'Home & Kitchen']
data = pd.DataFrame({
    'Category': [categories[i % 3] for i in range(300)],
    'Sales Amount': np.random.randint(10, 501, 300)
})
sns.stripplot(x='Category', y='Sales Amount', data=data)
plt.title('Sales Amount Distribution by Category')
plt.xlabel('Category')
plt.ylabel('Sales Amount')
plt.show()
```

要创建分类数据的条形图，我们首先需要生成一个示例数据集。
我们使用pandas库创建DataFrame，使用numpy生成随机销售额。
'Category'列包含重复的'Electronics'、'Clothing'和'Home & Kitchen'值。
'Sales Amount'列包含10到500之间的随机整数。
接下来，我们使用seaborn库创建条形图。
sns.stripplot函数接受x和y参数，分别定义分类数据和数值数据。
我们将DataFrame传递给data参数。
最后，我们使用matplotlib的plt函数为绘图添加标题和标签，并使用plt.show()显示它。

### 【小知识】

- 条形图对于可视化不同类别的数据点分布很有用，尤其是在处理小型数据集时。
- Seaborn的stripplot函数可以通过各种参数进行自定义，例如jitter，以提高重叠点的可读性。
- 将条形图与箱线图等其他图表结合使用，可以提供对数据分布的更多见解。

### 30. 分布数据的群集图

重要性 ★★★☆☆
难度 ★★☆☆☆

你是一名数据分析师，为一家希望可视化特定数据集分布的公司工作。
你的任务是创建一个群集图来展示该数据的分布情况。
首先，你需要生成一个遵循正态分布的样本数据集。
然后，使用该数据集创建一个群集图。
该图应有助于理解数据点的分布情况。

【数据生成代码示例】

```
import numpy as np
import pandas as pd
data = pd.DataFrame({ 'value': np.random.normal(0, 1, 100) })
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_238_0.png)

## 【代码答案】

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
data = pd.DataFrame({ 'value': np.random.normal(0, 1, 100) })
plt.figure(figsize=(10, 6))
sns.swarmplot(x=data['value'])
plt.title('Swarm Plot of Distribution Data')
plt.xlabel('Value')
plt.show()
```

要创建群集图，我们首先生成数据。
这里，我们使用 numpy 库创建一个包含 100 个数据点的正态分布，其均值为 0，标准差为 1。
这些数据存储在一个 pandas DataFrame 中。
接下来，我们导入绘图所需的库：matplotlib.pyplot 和 seaborn。
Matplotlib 是 Python 中用于创建静态、动画和交互式可视化的基础库。
Seaborn 建立在 matplotlib 之上，提供了一个高级接口，用于绘制美观且信息丰富的统计图形。
然后，我们使用 seaborn 的 swarmplot 函数来创建群集图。
`x` 参数设置为 DataFrame 的 `value` 列。
此函数将每个数据点单独定位在 x 轴上，确保它们不重叠，从而清晰地显示数值的分布。
最后，我们为图表添加标题和 x 轴标签，以便更好地理解图表，并使用 `plt.show()` 来显示图表。

## 【小知识】

- 当你需要可视化所有单个观测值及其分布时，Seaborn 的群集图特别有用。
- 与条带图不同，群集图会调整数据点的位置以避免重叠，从而提供更好的数据密度视图。
- Seaborn 还提供其他类似的图表，如箱线图和小提琴图，可用于显示带有附加统计数据的数据分布。
- 将群集图与其他图表类型结合使用，可以全面了解数据分布和异常值。

### 31. 分类数据的因子图

重要性 ★★★★☆
难度 ★★★☆☆

一家零售公司希望分析不同门店位置的客户满意度。
该公司进行了一项调查，收集了来自三家不同门店（A店、B店、C店）客户的满意度评分（1到5分）。
你的任务是创建一个因子图，以可视化这些门店客户满意度评分的分布情况。
这将帮助公司了解不同门店之间的客户满意度是否存在显著差异。
在代码中生成输入数据。

【数据生成代码示例】

```
import pandas as pd
import numpy as np
np.random.seed(0)
data = {
'Store': ['Store A']*100 + ['Store B']*100 + ['Store C']*100,
'Satisfaction': np.random.choice([1, 2, 3, 4, 5], 300, p=[0.1, 0.2, 0.4, 0.2, 0.1])
}
df = pd.DataFrame(data)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_241_0.png)

## 【代码答案】

```
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(0)
data = {
'Store': ['Store A']*100 + ['Store B']*100 + ['Store C']*100,
'Satisfaction': np.random.choice([1, 2, 3, 4, 5], 300, p=[0.1, 0.2, 0.4, 0.2, 0.1])
}
df = pd.DataFrame(data)
sns.catplot(x='Store', y='Satisfaction', kind='box', data=df)
plt.title('Customer Satisfaction Ratings by Store')
plt.xlabel('Store')
plt.ylabel('Satisfaction Rating')
plt.show()
```

要解决这个问题，我们首先需要生成输入数据。
我们使用 NumPy 和 pandas 创建一个 DataFrame，模拟三家门店客户满意度评分的调查结果。
我们设置随机数生成器的种子以确保可重复性。
满意度评分是根据指定的概率随机生成的。
pandas DataFrame 将这些数据存储在两列中：`Store` 和 `Satisfaction`。
接下来，我们使用 seaborn 库创建一个因子图。
Seaborn 是一个建立在 matplotlib 之上的强大可视化库，为统计图提供了高级函数。
这里，我们使用 `sns.catplot()` 并设置 `kind='box'` 来创建一个箱线图，它可视化了每个门店满意度评分的分布。
箱线图显示了中位数、四分位数和潜在的异常值，清晰地总结了数据分布。
我们为图表设置了标题以及 x 轴和 y 轴的标签，使其信息丰富。
最后，调用 `plt.show()` 来显示图表。
此可视化有助于比较各门店的客户满意度，揭示任何显著差异。

## 【小知识】

- 箱线图对于检测异常值和理解数据分布很有用。
- Seaborn 提供了许多其他分类图，如条形图、计数图和小提琴图，每种图都适用于不同类型的数据分析。
- 在随机数生成器中使用种子可确保结果可重复，这对于数据分析中的调试和比较结果至关重要。

### 32. 比较点图生成

重要性 ★★★★☆
难度 ★★★☆☆

一家跨国公司的营销经理希望比较三个产品线在不同地区的销售业绩。
他们收集了每个产品线在各个国家的销售数据。
你的任务是创建一个点图，以可视化方式呈现这些比较数据。
经理希望看到：

- 每个产品线的销售数字
- 不同国家的数据点
- 产品线之间的清晰区分

创建一个 Python 脚本，生成样本数据并使用 seaborn 生成点图。
该图应清晰地显示每个产品线在不同国家的销售业绩，以便于比较。
确保在可视化中包含适当的标签、标题和图例。
你的代码应该：

- 为三个产品线和多个国家生成样本数据
- 使用 seaborn 创建点图
- 自定义图表以提高清晰度和可读性
- 显示最终的可视化结果

【数据生成代码示例】

```
import pandas as pd
import numpy as np
np.random.seed(42)
countries = ['USA', 'Canada', 'UK', 'Germany', 'France', 'Japan', 'Australia']
product_lines = ['Electronics', 'Clothing', 'Home Goods']
data = [{'Country': country, 'Product Line': product, 'Sales': np.random.randint(100, 1000)} for country in countries for product in product_lines]
df = pd.DataFrame(data)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_246_0.png)

## 【代码答案】

```
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
countries = ['USA', 'Canada', 'UK', 'Germany', 'France', 'Japan', 'Australia']
product_lines = ['Electronics', 'Clothing', 'Home Goods']
data = [{'Country': country, 'Product Line': product, 'Sales': np.random.randint(100, 1000)} for country in countries for product in product_lines]
df = pd.DataFrame(data)
plt.figure(figsize=(12, 6))
sns.pointplot(x='Country', y='Sales', hue='Product Line', data=df, palette='deep')
plt.title('Sales Performance by Product Line Across Countries', fontsize=16)
plt.xlabel('Country', fontsize=12)
plt.ylabel('Sales', fontsize=12)
plt.xticks(rotation=45)
plt.legend(title='Product Line', title_fontsize='12', fontsize='10')
plt.tight_layout()
plt.show()
```

此代码创建了一个点图，用于比较不同产品线和国家的销售业绩。

让我们分解数据处理和可视化的关键组成部分：

**数据生成：**
我们使用 NumPy 的随机数生成器创建样本销售数据。
数据结构为一个字典列表，每个字典包含国家、产品线和销售数字的信息。
然后将此列表转换为 pandas DataFrame 以便于操作。

**数据可视化：**

**设置图表：**
我们使用 matplotlib.pyplot 创建一个指定大小（12x6 英寸）的图形。

**创建点图：**
使用 seaborn.pointplot 函数创建可视化。

它接受以下主要参数：x='Country'：国家绘制在x轴上
y='Sales'：销售额绘制在y轴上
hue='Product Line'：通过颜色区分产品线
data=df：包含我们数据的DataFrame
palette='deep'：用于区分产品线的调色板

自定义绘图：
我们使用plt.title()为图表设置标题
使用plt.xlabel()和plt.ylabel()添加X轴和Y轴标签
使用plt.xticks(rotation=45)将X轴标签（国家名称）旋转45度以提高可读性
使用plt.legend()添加并自定义图例

最终确定与显示：
使用plt.tight_layout()自动调整图表布局
plt.show()显示最终的可视化结果

这段代码展示了Python数据可视化的几个重要方面：
使用pandas进行数据操作
利用seaborn进行统计数据可视化
使用matplotlib自定义图表以提高清晰度和美观度

生成的点图有效地展示了：
每个产品线在不同国家的销售表现
每个产品线在各国之间的销售差异
哪些产品线在特定国家表现更好或更差
这种可视化方式特别适用于比较多个类别和子组的分类数据，因此非常适合此场景中营销经理的需求。

## 【冷知识】

- Seaborn建立在matplotlib之上，提供了一个高级接口来绘制吸引人的统计图形。
- 点图非常适合展示数值变量在不同分类变量水平上的集中趋势（如均值或中位数）。
- 在点图中，点代表每个x类别中y变量的均值，而误差条通常代表95%置信区间。
- Seaborn中的'deep'调色板设计为色盲友好型，使您的可视化更具可访问性。
- 旋转x轴标签是处理长类别名称或多个类别时防止重叠的常用技巧。
- matplotlib中的tight_layout()函数会自动调整子图参数以提供指定的填充。当您有标题、标签或其他可能重叠的元素时，这特别有用。
- Seaborn与pandas数据结构紧密集成，使得直接从DataFrame绘制数据变得容易。
- 处理真实世界数据时，在创建可视化之前通常需要处理缺失值或异常值。Pandas提供了多种方法，例如使用dropna()删除包含缺失数据的行，或使用fillna()填充缺失值。

### 33. 使用分类数据创建条形图

重要性 ★★★★☆
难度 ★★☆☆☆

一家零售店希望可视化不同产品类别的销售分布，以识别最受欢迎的类别。
您的任务是创建一个条形图，显示每个产品类别的总销售额。
使用提供的样本数据生成此图表。
数据包含两列："Category"和"Sales"。
"Category"列包含产品类别，"Sales"列包含每笔交易的销售额。
生成必要的样本数据并创建条形图。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np

# 生成样本数据
categories = ['Electronics',
              'Clothing', 'Groceries', 'Home & Garden', 'Sports', 'Toys']
np.random.seed(0)  # 确保可重复性
data = pd.DataFrame({
    'Category': np.random.choice(categories, 100),
    'Sales': np.random.randint(10, 1000, 100)
})
data.head()
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_251_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# 生成样本数据
categories = ['Electronics',
              'Clothing', 'Groceries', 'Home & Garden', 'Sports', 'Toys']
np.random.seed(0)  # 确保可重复性
data = pd.DataFrame({
    'Category': np.random.choice(categories, 100),
    'Sales': np.random.randint(10, 1000, 100)
})

# 按类别聚合销售数据
sales_by_category = data.groupby('Category').sum().reset_index()

# 创建条形图
plt.figure(figsize=(10, 6))
sns.barplot(x='Category', y='Sales',
            data=sales_by_category)
plt.title('Total Sales by Category')
plt.xlabel('Category')
plt.ylabel('Total Sales')
plt.show()
```

首先，我们使用numpy和pandas生成样本数据。
我们创建一个包含两列的DataFrame："Category"和"Sales"。"Category"列从预定义的产品类别列表中随机选择填充，"Sales"列包含代表销售额的随机整数。
通过使用np.random.seed(0)，我们确保随机数据是可重复的。
生成样本数据后，我们使用pandas中的groupby方法按类别聚合销售额。
这会将数据按"Category"列分组，并计算每个类别的"Sales"值总和。
结果是一个新的DataFrame，其中每一行代表一个产品类别及其对应的总销售额。
然后我们创建一个条形图来可视化每个产品类别的总销售额。
我们使用seaborn的barplot函数，指定x轴为"Category"，y轴为"Sales"。
我们还通过设置图表大小、添加标题和标注坐标轴来自定义图表。
执行代码时，它会显示一个条形图，展示每个产品类别的总销售额，使零售店能够识别哪些类别最受欢迎。

### 【冷知识】
Seaborn建立在matplotlib之上，提供了一个高级接口来绘制吸引人的统计图形。它简化了创建复杂可视化的过程，只需更少的代码行数。
此外，seaborn与pandas DataFrames集成良好，使得直接从DataFrame对象可视化数据变得容易。

### 34. 分类数据的计数图

重要性 ★★★★☆
难度 ★★★☆☆

一家零售公司希望分析其产品类别的分布，以更好地了解其库存。他们为您提供了一个包含产品类别和每个类别产品数量的样本数据集。您的任务是创建一个计数图来可视化每个产品类别的频率。编写一个Python代码，使用提供的样本数据生成产品类别的计数图。使用以下数据进行分析：
类别A：30个产品
类别B：45个产品
类别C：15个产品
类别D：25个产品
类别E：10个产品

### 【数据生成代码示例】

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {'Category': ['A', 'B', 'C', 'D', 'E'], 'Count': [30, 45, 15, 25, 10]}
df = pd.DataFrame(data)
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_255_0.png)

### 【代码答案】

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {'Category': ['A', 'B', 'C', 'D', 'E'], 'Count': [30, 45, 15, 25, 10]}
df = pd.DataFrame(data)

sns.countplot(data=df, x='Category', y='Count')
plt.xlabel('Product Category')
plt.ylabel('Number of Products')
plt.title('Count of Products by Category')
plt.show()
```

为了解决这个问题，我们首先需要创建一个包含产品类别及其各自数量的数据集。
这是通过使用一个字典来完成的，其中键是'Category'和'Count'，值是类别标签列表和相应的产品数量。
然后我们将这个字典转换为pandas DataFrame，以便于操作和绘图。
为了可视化，我们使用seaborn库，它提供了一个高级接口来绘制吸引人且信息丰富的统计图形。
使用sns.countplot函数来创建计数图。
在这种情况下，我们将data参数设置为我们的DataFrame df，x设置为'Category'，y设置为'Count'，以指定图表的分类数据和数值数据。
指定图表数据后，我们使用plt.xlabel、plt.ylabel和plt.title分别设置x轴、y轴的标签和图表的标题。
最后，我们调用plt.show()来显示图表。
这段代码将生成一个计数图，显示每个类别的产品数量，帮助零售公司了解其库存分布。

### 【冷知识】
计数图对于可视化分类数据的分布特别有用。
它们通常用于探索性数据分析，以了解数据集中不同类别的频率。
Seaborn的countplot函数是一个强大的工具，因为它可以轻松处理pandas DataFrames，从而实现快速有效的数据可视化。

使用计数图可以帮助企业识别趋势，为库存管理做出明智决策，并发现可能需要关注的类别。

### 35. 分布数据的核密度估计图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家公司的数据分析师，该公司希望使用核密度估计图来可视化其销售数据的分布情况。
你的任务是基于样本销售数据创建一个核密度估计图。
这将帮助公司了解特定时期内销售的分布和密度。
在代码中生成样本销售数据并生成核密度估计图。
使用合适的库来完成此任务。

【数据生成代码示例】

```
import numpy as np
np.random.seed(42)
sales_data = np.random.normal(loc=100, scale=20, size=1000)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_259_0.png)

# 【代码答案】

```
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(42)
sales_data = np.random.normal(loc=100, scale=20,
size=1000)
plt.figure(figsize=(10,6))
sns.kdeplot(sales_data, shade=True, color="blue")
plt.title("KDE Plot of Sales Data Distribution")
plt.xlabel("Sales")
plt.ylabel("Density")
plt.grid(True)
plt.show()
```

要创建核密度估计图，我们首先需要生成样本数据。
我们使用NumPy创建具有正态分布的随机销售数据，并设置一个种子以确保可重复性。
核密度估计图将使用Seaborn和Matplotlib库创建。
我们首先导入必要的库：用于数据生成的NumPy，用于绘图的Matplotlib，以及用于核密度估计图的Seaborn。
我们为NumPy的随机数生成器设置种子，以确保结果可重复。
然后，我们使用均值（loc）为100、标准差（scale）为20的正态分布生成样本销售数据，创建1000个数据点。
接下来，我们初始化一个图形，并使用Seaborn的kdeplot函数创建销售数据的核密度估计图。
shade参数在曲线下添加阴影，color指定绘图的颜色。
然后，我们使用Matplotlib的title、xlabel和ylabel函数为图表添加标题以及x轴和y轴的标签。
最后，我们使用plt.show()显示图表。grid函数用于为图表添加网格，以提高可读性。

# 【小知识】

- 核密度估计是一种非参数方法，用于估计随机变量的概率密度函数。
- 核密度估计图在可视化数据分布时特别有用，无需假设底层分布模型。
- 核密度估计中的带宽参数控制估计密度曲线的平滑度：较小的带宽会导致曲线更曲折，而较大的带宽会导致曲线更平滑。

### 36. 使用Seaborn创建小提琴图

重要性 ★★★★☆
难度 ★★★☆☆

一家公司希望分析不同地区客户年龄的分布，以调整其营销策略。他们收集了来自三个不同地区（北部、南部和西部）的年龄数据。利用这些数据，他们希望创建一个小提琴图来可视化每个地区的年龄分布。
你需要编写一个Python脚本，执行以下任务：为三个地区生成随机年龄数据。创建一个小提琴图来可视化这些地区的年龄分布。确保生成的数据具有以下属性：年龄范围在18到70岁之间。每个地区应有100个数据点。
编写代码以生成数据并使用Seaborn创建小提琴图。

【数据生成代码示例】

```
import numpy as np
import pandas as pd
np.random.seed(42)
regions = ['North', 'South', 'West']
ages = [np.random.randint(18, 71, 100) for _ in regions]
data = pd.DataFrame({'Region': np.repeat(regions, 100),
'Age': np.concatenate(ages)})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_263_0.png)

# 【代码答案】

```
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
regions = ['North', 'South', 'West']
ages = [np.random.randint(18, 71, 100) for _ in regions]
data = pd.DataFrame({'Region': np.repeat(regions, 100),
                     'Age': np.concatenate(ages)})
sns.violinplot(x='Region', y='Age', data=data)
plt.title('Age Distribution by Region')
plt.xlabel('Region')
plt.ylabel('Age')
plt.show()
```

代码首先导入必要的库：numpy、pandas、seaborn和matplotlib。
使用np.random.seed(42)设置随机种子，以确保随机数的可重复性。
在一个列表中定义了三个地区：北部、南部和西部。
对于每个地区，使用np.random.randint(18, 71, 100)生成100个代表18到70岁之间的随机整数年龄。然后，将所有地区的数据合并到一个pandas DataFrame中，包含“Region”和“Age”两列。“Region”列将每个地区名称重复100次，“Age”列包含合并后的年龄数据。
使用sns.violinplot()创建小提琴图，其中“Region”作为x轴，“Age”作为y轴。Seaborn的小提琴图函数提供了一种可视化数据分布的方法，包括其密度。图表标题为“按地区划分的年龄分布”，坐标轴也相应地标记。最后，plt.show()显示图表。
小提琴图对于理解数据的分布和密度非常有用。它们结合了箱线图和核密度图的特点，提供了数据分布的全面视图。在这个例子中，小提琴图有助于可视化不同地区的年龄分布，为制定有针对性的营销策略提供决策支持。

【小知识】
小提琴图由美国数学家和统计学家John W. Tukey引入，他以发展探索性数据分析技术而闻名。小提琴图在比较多个类别或组时特别有用，因为它们提供了对数据分布的详细见解，包括是否存在多个众数。

### 37. 分布数据的箱形图可视化

重要性 ★★★★☆
难度 ★★★☆☆

一家公司希望分析其过去一年的销售数据分布。
你的任务是创建一个可视化图表，以帮助理解数据的分布范围和异常值。
具体来说，你需要为销售数据创建一个箱形图，以提供分布的详细视图。
生成一个包含500条随机销售记录的数据集，记录金额在100美元到10000美元之间。
使用Python创建一个箱形图来可视化这些数据。

【数据生成代码示例】

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(42) # For reproducibility
# Generate random sales data
sales_data = np.random.uniform(100, 10000, 500)
# Convert to DataFrame
sales_df = pd.DataFrame(sales_data, columns=['Sales'])
# Display first few rows
sales_df.head()
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_267_0.png)

# 【代码答案】

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(42) # For reproducibility
# Generate random sales data
sales_data = np.random.uniform(100, 10000, 500)
# Convert to DataFrame
sales_df = pd.DataFrame(sales_data, columns=['Sales'])
# Create boxen plot
sns.set(style="whitegrid")
plt.figure(figsize=(10, 6))
sns.boxenplot(x=sales_df['Sales'])
plt.title('Boxen Plot of Sales Data')
plt.xlabel('Sales Amount ($)')
plt.show()
```

箱形图是箱线图的一种变体，它提供了关于分布的更详细信息，尤其是在尾部。
这种图表在处理大型数据集或需要更全面地理解分布范围和异常值时特别有用。
在本练习中，我们首先使用np.random.uniform生成一个代表销售记录的合成数据集，该函数创建了500个在100美元到10000美元之间均匀分布的随机值。
然后，我们将这些数据转换为pandas DataFrame以便于处理。
接下来，我们使用seaborn库，它建立在matplotlib之上，并提供了绘制吸引人统计图形的高级接口。
通过调用sns.boxenplot并传入我们的销售数据，我们创建了箱形图。
plt.title和plt.xlabel函数分别用于添加标题和x轴标签。
最后，调用plt.show()来显示图表。此函数确保图表在图形窗口中渲染。

# 【小知识】

- 箱形图在seaborn 0.9.0版本中引入，专门设计用于提供比传统箱线图更深入的分布尾部见解。
- “箱形图”一词来源于“箱线图”和“小提琴图”的结合，反映了其混合特性。
- 虽然传统的箱线图仅限于显示中位数、四分位数和潜在异常值，但箱形图使用一系列嵌套的方框来显示额外的分位数，从而提供更详细的数据分布视图。

### 38. 双变量数据的联合图

重要性 ★★★★☆
难度 ★★★☆☆

一家营销公司希望了解在线广告展示次数与产品销售数量之间的关系。
创建一个联合图来可视化这两个变量之间的相关性。
数据包括广告展示次数（范围从1到100）和产品销售数量（带有一些随机变化）。
在代码中生成样本数据。

【数据生成代码示例】

```python
import numpy as np
np.random.seed(0)
ads_shown = np.random.randint(1, 101, 100)
products_sold = ads_shown * 1.5 + np.random.normal(0, 10, 100)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_271_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(0)
ads_shown = np.random.randint(1, 101, 100)
products_sold = ads_shown * 1.5 + np.random.normal(0, 10, 100)
data = pd.DataFrame({'Ads_Shown': ads_shown, 'Products_Sold': products_sold})
sns.jointplot(x='Ads_Shown', y='Products_Sold', data=data, kind='reg')
plt.show()
```

本练习重点在于创建联合图，以可视化两个变量之间的关系，本例中是广告展示次数与产品销售数量。联合图通过结合散点图和直方图，对于检查两个变量如何相关非常有用。首先，导入必要的库：numpy用于生成随机数据，pandas用于数据操作，matplotlib用于绘图，seaborn用于创建联合图。设置numpy随机种子以确保结果可复现。接下来，使用numpy生成样本数据。广告展示次数生成为1到100之间的随机整数。产品销售数量基于广告展示次数计算，并添加了一些随机变化以模拟现实世界的数据。然后，将数据存储在pandas DataFrame中，这使得数据易于处理并传递给绘图函数。使用seaborn的jointplot函数创建图表，指定x和y变量以及图表类型（'reg'表示回归）。最后，使用plt.show()显示图表。本练习演示了如何使用Python的数据操作和可视化库来可视化两个变量之间的相关性。它还强调了数据准备以及集成不同库以实现所需分析的重要性。

# 【冷知识】

- 联合图是Seaborn库的一部分，该库建立在Matplotlib之上，提供了用于绘制美观统计图形的高级接口。
- `sns.jointplot`函数中的`'kind'`参数可以接受多种值，如`'scatter'`、`'reg'`、`'resid'`、`'kde'`或`'hex'`，每种值提供不同类型的联合图。
- 在散点图中添加回归线有助于理解变量之间关系的趋势和强度。

### 39. Lmplot回归分析

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的任务是可视化不同产品的广告支出与销售额之间的关系。
使用seaborn的lmplot创建一个回归图来展示这种关系。
使用以下样本数据：
advertising_spend：广告费用列表，单位为千美元。
sales：对应的销售额列表，单位为千件。
在代码中创建数据，然后生成显示这种关系的回归图。
确保图表包含回归线和数据点的散点图。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
data = {
"advertising_spend": np.random.randint(50, 150, 100),
"sales": np.random.randint(200, 1000, 100)
}
df = pd.DataFrame(data)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_275_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
data = {
"advertising_spend": np.random.randint(50, 150, 100),
"sales": np.random.randint(200, 1000, 100)
}
df = pd.DataFrame(data)
sns.lmplot(x="advertising_spend", y="sales", data=df)
plt.title("Regression Analysis of Advertising Spend vs Sales")
plt.xlabel("Advertising Spend (Thousands of $)")
plt.ylabel("Sales (Thousands of Units)")
plt.show()
```

要创建回归分析图，首先导入必要的库：pandas用于数据操作，numpy用于生成随机数据，seaborn用于可视化，matplotlib用于绘图。
然后使用numpy的随机整数生成功能生成包含广告支出和销售额的样本数据。这些数据存储在一个字典中，然后使用pandas转换为DataFrame。
任务的核心是可视化部分，我们使用seaborn的lmplot创建带有回归线的散点图。lmplot以DataFrame和x、y轴的列名作为参数。
最后，我们使用matplotlib的plt函数为图表添加标题和标签，使图表信息丰富且清晰。plt.show()函数显示图表。

# 【冷知识】

- seaborn中的lmplot函数结合了散点图和回归线，使其成为快速可视化线性关系的强大工具。
- Seaborn建立在matplotlib之上，提供了用于绘制美观且信息丰富的统计图形的高级接口。
- 回归分析是预测分析中使用的基本统计方法，对于理解变量之间的关系和进行预测至关重要。

### 40. 为客户数据分析创建配对图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家电子商务公司的数据分析师。营销团队希望了解不同客户属性与其消费行为之间的关系。
他们为你提供了一个数据集，包含客户的年龄、收入、在网站上花费的时间以及总消费金额等信息。
你的任务是使用Seaborn创建一个配对图，以可视化这些变量之间的关系。
配对图应包括所有变量对的散点图，以及对角线上每个变量的直方图。
此外，使用不同的颜色代表客户类别（例如，'Regular'、'Premium'、'VIP'）。
在代码中生成样本数据来表示此场景。
确保你的可视化清晰且信息丰富，以便营销团队从中获取洞察。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
n_samples = 200
age = np.random.randint(18, 70, n_samples)
income = np.random.normal(50000, 15000, n_samples)
time_spent = np.random.exponential(60, n_samples)
amount_spent = np.random.normal(500, 200, n_samples) + income * 0.01
categories = np.random.choice(['Regular', 'Premium', 'VIP'], n_samples, p=[0.6, 0.3, 0.1])
data = pd.DataFrame({'Age': age,
'Income': income,
'Time_Spent': time_spent,
'Amount_Spent': amount_spent,
'Category': categories})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_279_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
n_samples = 200
age = np.random.randint(18, 70, n_samples)
income = np.random.normal(50000, 15000, n_samples)
time_spent = np.random.exponential(60, n_samples)
amount_spent = np.random.normal(500, 200, n_samples) + income * 0.01
categories = np.random.choice(['Regular', 'Premium', 'VIP'], n_samples, p=[0.6, 0.3, 0.1])
data = pd.DataFrame({'Age': age,
'Income': income,
'Time_Spent': time_spent,
'Amount_Spent': amount_spent,
'Category': categories})
# Set the style for the plot
sns.set(style="ticks", color_codes=True)
# Create the pair plot
g = sns.pairplot(data, hue="Category", vars=["Age", "Income", "Time_Spent", "Amount_Spent"],
diag_kind="hist", plot_kws={"alpha": 0.6}, height=2.5)
# Customize the plot
g.fig.suptitle("Customer Attributes and Spending Behavior", y=1.02)
# Adjust the layout and display the plot
plt.tight_layout()
plt.show()
```

此代码创建了一个配对图，以可视化客户属性与消费行为之间的关系。

让我们分解关键组件并解释数据可视化过程：

**数据生成：**
我们使用NumPy为200名客户生成随机数据。
数据包括年龄（18-70岁）、收入（正态分布）、
在网站上花费的时间（指数分布）以及
消费金额（与收入相关）。
我们还以不同的概率分配了客户类别（普通、高级、VIP）。

**数据准备：**
生成的数据被组织成一个pandas DataFrame，
这是一个二维带标签的数据结构。
每一列代表一个不同的属性：年龄、收入、
花费时间、消费金额和类别。

**Seaborn配对图：**
我们使用seaborn的pairplot函数创建可视化。
pairplot创建一个坐标轴网格，为每对变量绘制散点图，
并在对角线上绘制直方图。
'hue'参数设置为"Category"，这会根据客户类别为
数据点着色。
我们使用'vars'参数指定要包含在图中的变量。
'diag_kind="hist"'将对角线图设置为直方图。
'plot_kws={"alpha": 0.6}'设置散点图点的透明度。
'height=2.5'设置每个子图的大小。

**自定义：**
我们使用g.fig.suptitle()为整个图形设置标题。
plt.tight_layout()调整子图之间的间距，使外观更整洁。

**显示：**
最后，plt.show()显示图表。

这个配对图使营销团队能够快速可视化：

- 每个变量的分布（在对角线上）
- 变量对之间的关系（散点图）
- 这些关系在不同客户类别中可能如何不同（颜色编码）

生成的可视化提供了客户数据的全面概览，使营销团队能够根据客户属性和消费行为识别模式、相关性和潜在的细分策略。

## 【冷知识】

- Seaborn建立在Matplotlib之上，提供了一个高级接口来绘制吸引人的统计图形。
- 配对图对于同时探索多个变量之间的相关性特别有用。
- 用于'花费时间'的指数分布通常适用于建模事件之间的时间，例如客户访问网站的时间。
- np.random.seed(42)中的种子确保了随机数据生成的可重复性。数字42是对道格拉斯·亚当斯的《银河系漫游指南》的引用。
- 在数据可视化中，考虑色盲很重要。Seaborn的默认调色板通常是可访问的，但你可以使用sns.color_palette()创建自定义的、色盲友好的调色板。
- Seaborn中的pairplot函数自动处理连续变量和分类变量，并相应地调整绘图类型。
- 当变量数量很多时，配对图可能变得计算密集且视觉上杂乱。通常建议将它们限制在5-6个关键变量。

### 41. 相关矩阵热力图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家金融公司的数据分析师。你的任务是分析给定数据集中不同金融指标之间的相关性。你需要创建一个热力图来可视化这些相关性。使用提供的代码生成样本数据，然后编写必要的Python代码来创建并显示相关矩阵的热力图。这将帮助公司理解不同金融指标之间的关系。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(42)
data = pd.DataFrame(np.random.randn(100, 5), columns=['Metric_A', 'Metric_B', 'Metric_C', 'Metric_D', 'Metric_E'])
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_284_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
data = pd.DataFrame(np.random.randn(100, 5), columns=['Metric_A', 'Metric_B', 'Metric_C', 'Metric_D', 'Metric_E'])
corr = data.corr()
plt.figure(figsize=(10, 8))
sns.heatmap(corr, annot=True, cmap='coolwarm', vmin=-1, vmax=1)
plt.title('Heatmap of Correlation Matrix')
plt.show()
```

要解决这个问题，首先导入必要的库：pandas用于数据操作，numpy用于数值运算，seaborn用于高级可视化，matplotlib.pyplot用于基本绘图函数。
我们首先使用np.random.seed(42)设置一个随机种子，以确保可重复性。
接下来，生成一个包含100行和5列随机数的DataFrame data，代表不同的金融指标：'Metric_A'、'Metric_B'、'Metric_C'、'Metric_D'和'Metric_E'。这是通过pd.DataFrame(np.random.randn(100, 5), columns=['Metric_A', 'Metric_B', 'Metric_C', 'Metric_D', 'Metric_E'])实现的。
使用data.corr()计算DataFrame的相关矩阵，该函数计算列之间的成对相关性，排除NA/空值。
为了可视化相关矩阵，使用seaborn库中的sns.heatmap()。使用plt.figure(figsize=(10, 8))创建一个具有特定尺寸的图形。然后，通过将相关矩阵corr传递给sns.heatmap()并附加参数（如annot=True在热力图上显示相关值，cmap='coolwarm'用于颜色映射，vmin=-1, vmax=1设置颜色刻度范围）来生成热力图。
最后，使用plt.title('Heatmap of Correlation Matrix')设置热力图的标题，并使用plt.show()显示图表。

### 【冷知识】

- 相关矩阵是一个显示许多变量之间相关系数的表格。表格中的每个单元格显示两个变量之间的相关性。值在-1和1之间。
- 热力图是可视化数据集中变量之间相关性强弱的好方法。高正相关或负相关很容易通过对比色发现。
- Seaborn的heatmap()函数提供了多种选项来增强可视化，例如用相关值注释单元格和使用不同的颜色映射来有效表示数据。

### 42. 多变量数据的散点矩阵图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的团队收集了各种产品属性和销售表现的数据。目标是识别不同属性之间的关系，以优化产品供应。使用提供的数据，创建一个散点矩阵图来可视化以下属性之间的关系：'价格'、'销量'、'折扣'和'广告'。为这些属性生成一个合成数据集，并使用Python创建散点矩阵图。确保你的可视化清晰地显示所有属性对之间的关系。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd
# 为属性生成随机数据
data = pd.DataFrame({
    'Price': np.random.uniform(5, 100, 100),
    'Sales': np.random.uniform(50, 5000, 100),
    'Discount': np.random.uniform(0, 50, 100),
    'Advertising': np.random.uniform(200, 2000, 100)
})
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_288_0.png)

### 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
# 为属性生成随机数据
data = pd.DataFrame({
    'Price': np.random.uniform(5, 100, 100),
    'Sales': np.random.uniform(50, 5000, 100),
    'Discount': np.random.uniform(0, 50, 100),
    'Advertising': np.random.uniform(200, 2000, 100)
})
# 创建散点矩阵图
sns.pairplot(data)
plt.show()
```

为了可视化多个变量之间的关系，散点矩阵图（也称为配对图）是一个强大的工具。
该图显示了每对变量的散点图，以及每个变量在对角线上的分布。
首先，我们导入必要的库：NumPy用于生成随机数据，Pandas用于在DataFrame中处理数据，Matplotlib用于绘图，Seaborn用于创建配对图。
然后，我们为四个属性生成合成数据：'Price'、'Sales'、'Discount'和'Advertising'。每个属性包含在指定范围内的100个随机值。
我们使用Pandas创建DataFrame。DataFrame结构使得操作和可视化数据变得容易。
接下来，我们使用Seaborn中的sns.pairplot()函数创建散点矩阵图。该函数以DataFrame作为输入并生成配对图，显示每对变量的散点图和单个变量的直方图。

最后，`plt.show()` 会显示图表。这种可视化有助于理解不同属性之间的关系和相关性。

**【小知识】**
散点矩阵图在探索性数据分析（EDA）中特别有用，可用于识别变量之间潜在的相关性和交互作用。
Seaborn 的 `pairplot()` 函数简化了这些图表的创建，提供了一种直观的方式来可视化复杂的多元数据。
此类可视化通常用于机器学习中，以便在构建预测模型之前更好地理解数据。它们有助于检测数据中的模式、聚类和异常值。

### 43. 平行坐标图的创建

重要性 ★★★☆☆
难度 ★★★☆☆

一家市场研究公司希望分析跨多个产品类别的客户满意度数据，以识别模式和相关性。
他们收集了四种产品的客户评分数据：产品A、产品B、产品C和产品D。
每个评分范围从1到5。
创建一个平行坐标图来可视化评分中的关系和模式。
为此分析生成合成数据，并确保你的代码生成清晰且信息丰富的图表。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
data = {f'Product {chr(65+i)}': np.random.randint(1, 6, 100) for i in range(4)}
df = pd.DataFrame(data)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_292_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from pandas.plotting import parallel_coordinates
np.random.seed(0)
data = {f'Product {chr(65+i)}': np.random.randint(1, 6, 100) for i in range(4)}
df = pd.DataFrame(data)
plt.figure(figsize=(10, 6))
parallel_coordinates(df.assign(Group=1), class_column='Group', colormap='viridis')
plt.title('Customer Satisfaction Across Products')
plt.xlabel('Product')
plt.ylabel('Rating')
plt.show()
```
平行坐标图是可视化多元数据的常用方法。
在本练习中，我们为四种产品生成了合成的客户满意度评分，范围从1到5。
使用 NumPy，我们创建随机整数来模拟评分，并通过随机种子确保可重复性。
然后将这些数据存储在 pandas DataFrame 中。
使用 pandas 的 `parallel_coordinates` 函数来创建图表。
该函数需要一个 DataFrame 和一个列名来区分不同的类别。
由于我们的数据没有类别，我们创建了一个包含单个值的虚拟类别列。
`colormap` 参数允许我们为图表中的线条指定颜色映射。
然后我们使用 Matplotlib 设置图形和坐标轴，为图表添加标题，并为坐标轴添加标签以使其清晰。
最后一步是使用 `plt.show()` 显示图表。
本练习帮助你理解如何预处理数据以及使用平行坐标图可视化复杂关系。

# 【小知识】

- 平行坐标图由 Alfred Inselberg 在 1980 年代首次提出。
- 它们对于检测多元数据中的聚类和异常值特别有用。
- 在平行坐标图中，每个轴代表一个变量，每条线代表一个观测值。
- 对于大型数据集，这些图表可能会变得杂乱，因此有时会使用刷选和链接等技术来增强可读性。

### 44. 用于多元数据分析的安德鲁斯曲线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析不同产品的销售数据，以识别模式和趋势。你获得了一个包含多个地区各种产品销售数据的数据集。你的任务是创建一个安德鲁斯曲线图来可视化多元数据，并帮助识别销售数据中的任何模式或聚类。在代码中生成样本数据，然后创建安德鲁斯曲线图。数据应包括至少四种产品在三个地区的销售数据。使用以下列作为数据集：'Region'、'Product_A'、'Product_B'、'Product_C'、'Product_D'。'Region' 列应包含表示不同地区的分类数据（例如，'North'、'South'、'East'、'West'）。销售数据应为 50 到 200 之间的随机整数。编写 Python 代码来生成样本数据并创建安德鲁斯曲线图。图表应清晰标注，并有助于可视化多元数据。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
regions = ['North', 'South', 'East', 'West']
data = pd.DataFrame({
'Region': [regions[i % 4] for i in range(20)],
'Product_A': np.random.randint(50, 200, 20),
'Product_B': np.random.randint(50, 200, 20),
'Product_C': np.random.randint(50, 200, 20),
'Product_D': np.random.randint(50, 200, 20)
})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_297_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from pandas.plotting import andrews_curves
regions = ['North', 'South', 'East', 'West']
data = pd.DataFrame({
'Region': [regions[i % 4] for i in range(20)],
'Product_A': np.random.randint(50, 200, 20),
'Product_B': np.random.randint(50, 200, 20),
'Product_C': np.random.randint(50, 200, 20),
'Product_D': np.random.randint(50, 200, 20)
})
plt.figure()
andrews_curves(data, 'Region')
plt.title('Andrews Curves of Sales Data')
plt.show()
```
安德鲁斯曲线是一种通过将每个观测值转换为连续函数来可视化多元数据的方法。这允许在二维图中可视化高维数据。
在本练习中，你首先生成一个包含四种产品在四个地区销售数据的样本数据集。
销售数据是 50 到 200 之间的随机整数。
该数据集使用 pandas 创建，pandas 是 Python 中一个强大的数据操作库。
接下来，你使用 `pandas.plotting` 模块中的 `andrews_curves` 函数来创建安德鲁斯曲线图。
该函数需要数据集和表示分类变量的列名（在本例中为 'Region'）。
然后使用 `matplotlib.pyplot` 显示图表。
图表的标题设置为 'Andrews Curves of Sales Data' 以提供上下文。
本练习有助于理解如何使用 pandas 操作数据以及使用安德鲁斯曲线进行可视化。
它对于识别多元数据中的模式和聚类特别有用。

【小知识】

- 安德鲁斯曲线以 David F. Andrews 的名字命名，他在 1972 年引入了该方法。
- 它们对于检测高维数据中的异常值和聚类特别有用。
- 安德鲁斯曲线中使用的变换基于傅里叶级数，这是一种将函数表示为正弦和余弦项之和的方法。
- 虽然安德鲁斯曲线可能很有洞察力，但由于潜在的过度绘制问题，它们可能并不总是非常大数据集的最佳选择。

### 45. 用于多元数据可视化的 RadViz 图

重要性 ★★★★☆
难度 ★★★☆☆

一家数据分析公司的客户希望使用 RadViz 图来可视化其产品不同特征之间的关系。他们向你提供了一个包含多个特征的数据集。你的任务是创建一个 RadViz 图，以帮助他们理解这些特征的相关性和分布。生成一个用于演示的样本数据集，并使用 RadViz 图进行绘制。

【数据生成代码示例】

```python
import pandas as pd
## Generate sample data
data = pd.DataFrame({
'Feature1': [0.1, 0.3, 0.5, 0.2, 0.4],
'Feature2': [0.6, 0.7, 0.1, 0.8, 0.5],
'Feature3': [0.9, 0.3, 0.2, 0.4, 0.6],
'Feature4': [0.5, 0.6, 0.7, 0.8, 0.9],
'Category': ['A', 'B', 'A', 'B', 'A']
})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_301_0.png)

# 【代码答案】

```python
import pandas as pd
import matplotlib.pyplot as plt
from pandas.plotting import radviz
## Generate sample data
data = pd.DataFrame({
'Feature1': [0.1, 0.3, 0.5, 0.2, 0.4],
'Feature2': [0.6, 0.7, 0.1, 0.8, 0.5],
'Feature3': [0.9, 0.3, 0.2, 0.4, 0.6],
'Feature4': [0.5, 0.6, 0.7, 0.8, 0.9],
'Category': ['A', 'B', 'A', 'B', 'A']
})
plt.figure()
radviz(data, 'Category')
plt.title('RadViz Plot of Product Features')
plt.show()
```

## 创建 RadViz 图
plt.figure(figsize=(8, 6))
radviz(data, 'Category')
plt.title('多变量数据的 RadViz 图')
plt.show()

要创建 RadViz 图，我们首先导入必要的库，包括用于数据操作的 pandas、用于绘图的 matplotlib，以及来自 pandas.plotting 的 radviz 函数。
接下来，我们使用 pandas 的 DataFrame 生成一个示例数据集。该数据集包含四个特征（Feature1, Feature2, Feature3, Feature4）和一个分类列（'Category'），用于指示每个数据点的类别。
然后，我们使用 pandas.plotting 中的 radviz 函数来创建 RadViz 图。该函数接受两个参数：数据集和包含分类数据的列名。radviz 函数会自动将数据点以圆形布局绘制出来，其中每个特征都位于圆周上的一个点。
最后，我们使用 matplotlib 的 plt.show() 函数来显示图表。plt.title() 函数用于为图表添加标题，以便更好地理解。
RadViz 图通过以圆形布局显示不同特征之间的关系和分布，有助于可视化多变量数据。这种图表对于识别数据集中特征之间的模式和相关性特别有用。

【小知识】
RadViz，即径向可视化，是一种将多维数据投影到二维平面上的方法。该技术将每个特征放置在圆周上等距的点上。每个数据点根据特征的加权和绘制在圆内。这种可视化方法在识别多变量数据集中的聚类和模式方面特别有效。RadViz 常用于数据挖掘、生物信息学和金融等领域进行探索性数据分析。

### 46. 创建用于时间序列分析的滞后图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名在电子商务公司工作的数据分析师。公司希望了解每日销售额随时间变化的关系。他们要求你创建一个滞后图，以可视化连续几天销售额之间的相关性。你的任务是：
生成过去 100 天的每日销售额示例数据集。
使用这些数据创建一个滞后为 1 天的滞后图。
为图表添加适当的标签和标题。
确保图表视觉上吸引人且易于解释。
使用以下代码生成示例数据，然后编写一个 Python 脚本来创建所需的滞后图。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
np.random.seed(42)
date_range = pd.date_range(end=pd.Timestamp.now().floor('D'), periods=100)
sales = np.random.randint(100, 1000, size=100) + np.sin(np.arange(100) * 0.3) * 50
df = pd.DataFrame({'Date': date_range, 'Sales': sales.astype(int)})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_305_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from pandas.plotting import lag_plot
np.random.seed(42)
date_range = pd.date_range(end=pd.Timestamp.now().floor('D'), periods=100)
sales = np.random.randint(100, 1000, size=100) + np.sin(np.arange(100) * 0.3) * 50
df = pd.DataFrame({'Date': date_range, 'Sales': sales.astype(int)})
plt.figure(figsize=(10, 8))
lag_plot(df['Sales'], lag=1)
plt.title('每日销售额滞后图 (滞后 = 1)', fontsize=16)
plt.xlabel('销售额 (t)', fontsize=12)
plt.ylabel('销售额 (t+1)', fontsize=12)
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()
```

这段代码为每日销售额数据的时间序列分析创建了一个滞后图。

让我们分解解决方案并详细解释每个部分：

数据生成：
我们使用 NumPy 和 Pandas 创建一个示例数据集。
np.random.seed(42) 确保随机数据的可重复性。
我们使用 pd.date_range() 生成过去 100 天的日期。
销售额数据使用随机整数和正弦函数创建，以添加一些周期性模式。
数据存储在包含 'Date' 和 'Sales' 列的 Pandas DataFrame 中。

导入所需库：
我们导入用于数值操作的 NumPy、用于数据操作的 Pandas、用于绘图的 Matplotlib，以及来自 Pandas 绘图模块的 lag_plot 函数。

创建滞后图：
plt.figure(figsize=(10, 8)) 设置一个具有指定尺寸的新图形。
lag_plot(df['Sales'], lag=1) 使用 DataFrame 中的 'Sales' 列创建滞后图。
lag=1 参数意味着我们将每天的销售额与前一天的销售额进行比较。

自定义图表：
plt.title() 为图表添加标题。
plt.xlabel() 和 plt.ylabel() 为 x 轴和 y 轴添加标签。
plt.grid(True, alpha=0.3) 为图表添加一个浅色网格，以提高可读性。
plt.tight_layout() 调整图表布局以防止元素重叠。

显示图表：
plt.show() 显示最终图表。
生成的滞后图有助于可视化连续几天销售额之间的相关性。
图表上的每个点代表连续的两天，x 坐标是一天的销售额，y 坐标是第二天的销售额。

解释滞后图：
如果点沿着从左下到右上的对角线聚集，表明连续几天的销售额之间存在正相关。
随机散布表明几乎没有相关性。
任何可见的模式（如聚类或曲线）都可能表明数据中存在更复杂的关系或季节性。
这种可视化对于理解时间序列模式非常有价值，可以帮助根据过去的业绩预测未来的销售额。

【小知识】

- 滞后图是时间序列分析中的强大工具，有助于识别数据中的自相关性。
- 时间序列中的“滞后”概念指的是观测值之间的时间差。滞后为 1 意味着将每个观测值与紧邻的前一个观测值进行比较。
- 滞后图可以揭示各种模式：
  - 对角线表示强自相关性
  - 圆形模式可能暗示周期性趋势
  - 随机散布意味着没有显著的自相关性
- 在金融和经济学中，滞后图常用于分析股票价格、经济指标和其他时间相关变量。
- pandas.plotting.lag_plot() 函数是在 Python 中创建滞后图的便捷方式，但你也可以使用散点图手动创建它们。
- 滞后图与自相关图（ACF 图）密切相关，后者是时间序列分析中的另一个重要工具。
- 处理真实世界数据时，创建具有不同滞后值的多个滞后图通常很有用，以了解短期和长期模式。
- 滞后图有助于识别时间序列数据中的异常值或异常点，因为这些点会出现在远离主要聚类的位置。
- 通过将滞后图与其他时间序列技术（如分解或谱分析）相结合，可以增强对滞后图的解释。
- 在机器学习中，从滞后分析中得出的特征可以作为时间序列预测模型的有价值输入。

### 47. 时间序列数据的自相关图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析销售数据以识别任何模式或趋势。具体来说，他们希望你生成一个自相关图，以了解销售额在不同时间滞后下如何与自身相关。
为了帮助你开始，你需要创建一个代表一年每日销售的合成时间序列数据集。然后，使用 Python 生成一个自相关图来可视化数据。
编写代码来创建数据集并生成自相关图。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from statsmodels.graphics.tsaplots import plot_acf
np.random.seed(0)
days = 365
sales = np.cumsum(np.random.randn(days) * 10 + 100)
data = pd.Series(sales)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_310_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from statsmodels.graphics.tsaplots import plot_acf

np.random.seed(0)
days = 365
sales = np.cumsum(np.random.randn(days) * 10 + 100)
data = pd.Series(sales)
plt.figure(figsize=(10, 6))
plot_acf(data, lags=40)
plt.title('Autocorrelation of Daily Sales')
plt.xlabel('Lag')
plt.ylabel('Autocorrelation')
plt.show()
```

要生成时间序列数据的自相关图，我们首先需要创建一个合成数据集。
我们使用 numpy 库生成 365 天的随机销售数据。`np.cumsum` 函数用于创建正态分布随机数的累积和，模拟具有潜在趋势的每日销售数据。然后，使用 pandas 库将此数组转换为 Series 对象，以便于操作。
接下来，我们使用 statsmodels 库中的 `plot_acf` 函数生成自相关图。该函数计算时间序列数据在不同滞后阶数下的自相关性，并绘制结果。
matplotlib 库用于自定义图表，设置图表大小并添加标题和标签，使图表更具信息性。调用 `plt.show()` 函数来显示图表。
自相关图通过显示数据在不同时间滞后下与自身的相关性，有助于识别时间序列数据中的模式，例如季节性或趋势。

### 【小知识】
- 自相关，也称为序列相关，是信号与其延迟副本之间的相关性，是延迟的函数。
- 在时间序列分析中，自相关可以帮助识别重复模式，例如季节性效应，并且对于预测中的模型选择至关重要。
- Python 中的 statsmodels 库提供了各种时间序列分析工具，包括自相关、偏自相关以及更高级的时间序列模型（如 ARIMA）的函数。

### 48. 统计数据的自助法图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析销售数据，以了解销售分布情况，并创建一个自助法图来可视化这种分布。
生成过去一年（365天）每日销售数据的样本数据集。
使用此数据创建一个自助法图，显示销售数据的分布。
确保图表清晰且信息丰富。

### 【数据生成代码示例】

```python
import numpy as np
np.random.seed(0)
daily_sales = np.random.normal(loc=200, scale=50, size=365)
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_314_0.png)

## 【代码答案】

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

np.random.seed(0)
daily_sales = np.random.normal(loc=200, scale=50, size=365)
bootstrap_samples = [np.random.choice(daily_sales, size=365, replace=True).mean() for _ in range(1000)]
plt.figure(figsize=(10, 6))
sns.histplot(bootstrap_samples, kde=True)
plt.title('Bootstrap Distribution of Daily Sales')
plt.xlabel('Mean Sales')
plt.ylabel('Frequency')
plt.show()
```

首先，我们导入必要的库：numpy、matplotlib.pyplot 和 seaborn。
我们使用 numpy 生成过去一年每日销售数据的样本数据集。
销售数据使用正态分布生成，均值（`loc`）为 200，标准差（`scale`）为 50。
我们设置随机种子以确保可重复性。
接下来，我们从每日销售数据中创建自助法样本。
自助法抽样涉及有放回地随机选择数据点以创建新样本。
我们生成 1000 个自助法样本，每个样本的大小为 365（与原始数据集相同），并计算每个样本的均值。
然后，我们使用 seaborn 的 `histplot` 函数创建自助法样本均值的直方图。
`kde=True` 参数添加了核密度估计（KDE）图，它提供了一条平滑的曲线来表示分布。
我们设置图表大小以使图表更易读，并为图表添加标题和标签以使其清晰。
最后，我们使用 `plt.show()` 显示图表。

### 【小知识】
- 自助法抽样是一种强大的统计技术，用于通过从原始数据中有放回地重新抽样来估计统计量（例如均值、中位数）的分布。
- 当样本量较小或底层分布未知时，它特别有用。
- “自助法”一词来自“pulling oneself up by one's bootstraps”（靠自己的努力获得成功）这一短语，反映了该方法能够从数据本身生成估计值，而无需依赖外部假设的能力。
- Seaborn 是一个基于 matplotlib 的 Python 可视化库，它提供了一个高级接口来绘制吸引人的统计图形。

### 49. 使用 Pandas 创建六边形分箱图

重要性 ★★★☆☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的任务是分析客户消费金额与购买商品数量之间的关系。你决定使用六边形分箱图来可视化大多数客户消费和购买行为聚集的点的密度。
创建一个包含两列的样本数据集：'AmountSpent'（客户消费金额）和 'ItemsPurchased'（客户购买的商品数量）。
使用此数据生成一个六边形分箱图，以帮助你的团队了解客户的消费模式和购买行为。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np

# 创建样本数据
np.random.seed(0)
amount_spent = np.random.normal(100, 20, 1000)
items_purchased = np.random.normal(10, 3, 1000)

# 创建 DataFrame
df = pd.DataFrame({'AmountSpent': amount_spent, 'ItemsPurchased': items_purchased})
df.head()
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_318_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
amount_spent = np.random.normal(100, 20, 1000)
items_purchased = np.random.normal(10, 3, 1000)
df = pd.DataFrame({'AmountSpent': amount_spent,
                   'ItemsPurchased': items_purchased})
plt.figure(figsize=(10, 6))
plt.hexbin(df['AmountSpent'], df['ItemsPurchased'],
           gridsize=30, cmap='Blues')
plt.colorbar(label='Counts')
plt.xlabel('Amount Spent')
plt.ylabel('Items Purchased')
plt.title('Hexbin Plot of Amount Spent vs. Items Purchased')
plt.show()
```

六边形分箱图是一种二维直方图，当数据点数量庞大时，它对于可视化两个变量之间的关系非常有用。它不是绘制每个单独的数据点（这可能导致过度绘制），而是将点分组到六边形分箱中，并根据每个分箱中的点数进行着色。这使您能够更清晰地看到数据的密度和分布。
首先，我们导入必要的库：用于数据操作的 pandas、用于生成随机数据的 numpy 和用于绘图的 matplotlib。
然后，我们设置随机种子以确保可重复性，并使用正态分布为 'AmountSpent' 和 'ItemsPurchased' 列生成随机数据。'AmountSpent' 的生成均值为 100，标准差为 20，而 'ItemsPurchased' 的生成均值为 10，标准差为 3。
我们用这些数据创建一个 DataFrame，然后使用 matplotlib 创建六边形分箱图。我们指定 x 和 y 变量，设置六边形的网格大小，并选择颜色映射（'Blues'）。添加颜色条以指示每个分箱中的计数，并为坐标轴和图表添加标签以使其清晰。最后，我们显示图表。这个六边形分箱图有助于可视化客户消费和购买行为的密度，突出显示大多数客户行为聚集的区域。

### 【小知识】

六边形分箱图在散点图因过度绘制而无法提供清晰见解的情况下特别有用，这种情况发生在太多点重叠，导致难以辨别模式时。六边形分箱技术在20世纪80年代由统计软件包Hexbin推广，提供了一种以视觉可解释的方式管理大型数据集的方法。六边形分箱图在天文学等领域尤其有用，因为观测数据通常涉及具有重叠点的大型数据集。

### 50. 为客户数据分析创建散点图矩阵

重要性 ★★★★☆
难度 ★★★☆☆

你是一家电子商务公司的数据分析师。营销团队希望了解各种客户属性与其消费行为之间的关系。他们为你提供了一个包含客户年龄、成为客户的年数、年收入和总消费信息的数据集。你的任务是使用pandas创建一个散点图矩阵，以可视化这些变量之间的关系。具体来说，你需要：
- 创建一个包含以下列的pandas DataFrame：'Age'、'Years_as_Customer'、'Annual_Income'和'Total_Spending'。
- 为100位客户生成样本数据。
- 使用pandas和seaborn创建散点图矩阵。
- 确保对角线图显示每个变量的直方图。
- 为图表添加适当的标签和标题。
- 编写一个Python脚本来完成这些任务并显示散点图矩阵。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(42)
data = pd.DataFrame({
    'Age': np.random.randint(18, 70, 100),
    'Years_as_Customer': np.random.randint(1, 20, 100),
    'Annual_Income': np.random.randint(20000, 200000, 100),
    'Total_Spending': np.random.randint(1000, 50000, 100)
})
```

# 【图表答案】

客户数据散点图矩阵

![](img/80effc19d3cefe34248d5c16bd393fc1_323_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(42)
data = pd.DataFrame({
    'Age': np.random.randint(18, 70, 100),
    'Years_as_Customer': np.random.randint(1, 20, 100),
    'Annual_Income': np.random.randint(20000, 200000, 100),
    'Total_Spending': np.random.randint(1000, 50000, 100)
})
# 设置图表样式和大小
sns.set(style="ticks", color_codes=True)
plt.figure(figsize=(12, 10))
# 创建散点图矩阵
scatter_matrix = sns.pairplot(data, diag_kind="hist",
                             plot_kws={"alpha": 0.6})
# 设置标题
scatter_matrix.fig.suptitle("Customer Data Scatter Plot Matrix", y=1.02)
# 调整布局并显示图表
plt.tight_layout()
plt.show()
```

此代码创建了一个散点图矩阵，以可视化客户属性之间的关系。

让我们分解关键组件，并解释所使用的数据处理和可视化技术：

数据生成：
我们使用numpy的随机函数为100位客户生成样本数据。数据包括年龄（18-70）、成为客户的年数（1-20）、年收入（20,000-200,000）和总消费（1,000-50,000）。这些模拟数据存储在pandas DataFrame中，这是一个二维带标签的数据结构。

数据可视化设置：
我们导入seaborn (sns) 和 matplotlib.pyplot (plt) 用于高级数据可视化。seaborn建立在matplotlib之上，提供了一个用于绘制吸引人的统计图形的高级接口。

绘图：
我们使用seaborn的pairplot函数创建散点图矩阵。pairplot创建一个轴网格，其中数据集中的每个变量在单行中共享y轴，在单列中共享x轴。对角线图被设置为显示直方图（diag_kind="hist"）而不是散点图，提供每个变量的分布视图。

自定义：
我们将样式设置为"ticks"并启用颜色代码以获得更好的视觉吸引力。图形大小设置为12x10英寸以提高可读性。我们使用fig.suptitle()为整个图表添加标题。plot_kws中的alpha参数设置点的透明度，有助于可视化重叠的数据点。

显示：
plt.tight_layout()调整图表以确保所有标签都可见。plt.show()显示最终图表。此散点图矩阵允许对所有变量对之间的关系进行快速视觉分析。每个单元格显示两个变量之间的关系，变量名位于对角线上。这对于识别数据中的相关性、聚类或异常值特别有用。

# 【冷知识】

- 散点图矩阵，也称为SPLOM（散点图矩阵），由John W. Tukey和Paul A. Tukey于1981年引入。
- 散点图矩阵中的对角线元素通常显示单个变量的分布。直方图很常见，但也可以使用核密度估计或箱线图。
- Seaborn的pairplot函数是PairGrid的包装器，它为自定义图表提供了更大的灵活性。
- 处理大型数据集时，考虑使用六边形分箱图或二维核密度估计代替散点图，以避免过度绘制。
- 根据分类变量对点进行颜色编码可以为散点图矩阵增加一个额外的维度，揭示特定组的模式。
- 对于具有许多变量的数据集，在创建散点图矩阵之前，考虑使用主成分分析等降维技术，以专注于最重要的关系。

### 51. 使用Pandas生成箱线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析不同产品类别的销售数据，以了解其分布情况。生成一个箱线图来可视化每个产品类别的销售分布。
- 创建一个包含以下列的样本数据集：'Category'（值为'Electronics'、'Clothing'、'Groceries'）和'Sales'（100到1000之间的随机整数）。
- 使用此数据集创建箱线图。
- 确保箱线图有适当的标题和轴标签。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
categories = ['Electronics', 'Clothing', 'Groceries']
data = {'Category': [categories[i % 3] for i in range(300)],
        'Sales': np.random.randint(100, 1000, 300)}
df = pd.DataFrame(data)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_328_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(0)
categories = ['Electronics', 'Clothing', 'Groceries']
data = {'Category': [categories[i % 3] for i in range(300)],
        'Sales': np.random.randint(100, 1000, 300)}
df = pd.DataFrame(data)
plt.figure(figsize=(10, 6))
df.boxplot(column='Sales', by='Category')
plt.title('Sales Distribution by Category')
plt.suptitle('')
plt.xlabel('Category')
plt.ylabel('Sales')
plt.show()
```

要使用Pandas生成箱线图，首先需要创建一个包含必要数据的DataFrame。在本例中，DataFrame包含两列：'Category'和'Sales'。'Category'列包含三个不同的产品类别：'Electronics'、'Clothing'和'Groceries'。'Sales'列包含100到1000之间的随机整数，以模拟销售数据。箱线图使用DataFrame的boxplot方法创建，指定'Sales'作为要绘制的列，'Category'作为分组变量。plt.figure函数用于设置图表的大小，并调用plt.show来显示图表。图表标有标题，x轴和y轴也标有适当的标签，使图表信息丰富。

# 【冷知识】

- 箱线图也称为须线图。
- 它们提供了数据的图形摘要，显示中位数、四分位数和潜在的异常值。
- 美国数学家John Tukey于1977年引入了箱线图。
- 箱线图对于比较多个组或类别的分布特别有用。

### 52. 用于销售数据分析的小提琴图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师。你的经理要求你分析过去一个月内两个不同产品类别的每日销售分布。你需要使用小提琴图来可视化这些数据，以理解分布情况并比较两个类别之间的销售情况。使用给定的样本数据创建一个小提琴图，以显示“类别A”和“类别B”的每日销售分布。生成样本数据，然后绘制小提琴图。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
data = pd.DataFrame({
    'Category': ['Category A']*30 + ['Category B']*30,
    'Sales': np.concatenate([np.random.normal(200, 30, 30),
                             np.random.normal(150, 20, 30)])
})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_331_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
np.random.seed(0)
data = pd.DataFrame({
    'Category': ['Category A']*30 + ['Category B']*30,
    'Sales': np.concatenate([np.random.normal(200, 30, 30),
                             np.random.normal(150, 20, 30)])
})
sns.violinplot(x='Category', y='Sales', data=data)
plt.title('Violin Plot of Daily Sales Distribution')
plt.show()
```

为了生成样本数据，我们使用NumPy创建两组随机数，分别代表“类别A”和“类别B”的销售数字。每个类别有30个每日销售数据点。“类别A”的销售数据服从均值为200、标准差为30的正态分布，而“类别B”的销售数据均值为150，标准差为20。这些数据被合并到一个包含“Category”和“Sales”列的DataFrame中。为了创建小提琴图，我们使用Seaborn库，它提供了一个高级接口来绘制吸引人的统计图形。我们调用`sns.violinplot`函数，指定DataFrame以及用于x轴（Category）和y轴（Sales）的列。最后，我们设置图表的标题，并使用`plt.show()`显示图表。小提琴图提供了两个类别销售分布的可视化比较。它结合了箱线图和核密度图的特点，展示了分布的形状、中心趋势和变异性。

【小知识】
小提琴图对于比较多个类别的数据特别有用，因为它们展示了整个分布。它们比单独的箱线图信息更丰富，因为它们显示了数据在不同值处的密度，这可以揭示多峰分布（具有多个峰值的分布）。Seaborn的小提琴图函数还允许额外的自定义，例如拆分每个类别的小提琴以并排比较两个分布。

### 53. 使用Pandas绘制KDE图

重要性 ★★★☆☆
难度 ★★★☆☆

你正在一家零售公司担任数据分析师。你的经理要求你分析客户总购买金额的分布。为了更好地理解分布，你需要创建一个核密度估计图。使用Python和pandas，生成一个客户购买金额的样本数据集，并创建一个KDE图来可视化分布。该数据集应包含一个名为“PurchaseAmount”的列，其中包含1000个随机生成的购买金额，这些金额服从均值为50、标准差为15的正态分布。编写代码来创建此数据集并绘制KDE。确保你的图表清晰且标签正确。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
data = pd.DataFrame({'PurchaseAmount':
np.random.normal(50, 15, 1000)})
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_335_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
np.random.seed(0)
data = pd.DataFrame({'PurchaseAmount':
np.random.normal(50, 15, 1000)})
sns.kdeplot(data['PurchaseAmount'], shade=True)
plt.title('KDE of Purchase Amounts')
plt.xlabel('Purchase Amount')
plt.ylabel('Density')
plt.show()
```

核密度估计是一种非参数方法，用于估计随机变量的概率密度函数。在这个任务中，我们使用KDE来可视化零售数据集中购买金额的分布。首先，我们导入必要的库：pandas用于数据操作，numpy用于生成随机数据，matplotlib用于绘图，seaborn用于创建KDE图。我们设置随机种子以确保结果的可重复性。接下来，我们创建一个包含一列“PurchaseAmount”的DataFrame，其中包含1000个从均值为50、标准差为15的正态分布中随机生成的值。为了绘制KDE，我们使用seaborn的`kdeplot`函数，传入我们的“PurchaseAmount”数据。`shade`参数设置为True以填充KDE曲线下方的区域。然后，我们设置标题和x、y轴的标签，使图表信息丰富。最后，我们使用`plt.show()`显示图表。

【小知识】
- KDE图对于可视化数据分布非常有用，无需对底层分布形状做出假设，而直方图可能对分箱大小和位置敏感。
- Seaborn建立在matplotlib之上，提供了一个高级接口来绘制吸引人且信息丰富的统计图形。
- 除了KDE图，seaborn还支持其他类型的图表，如条形图、箱线图和配对图，使其成为数据可视化的多功能工具。
- 当处理小数据集时，KDE可能特别有用，因为它可以提供比直方图更平滑的分布估计。

### 54. 使用Pandas创建密度图

重要性 ★★★★☆
难度 ★★★☆☆

你正在一家零售公司担任数据分析师。公司希望分析客户年龄的分布，以更好地了解其目标人群。你的任务是使用客户年龄的样本数据集创建一个密度图。首先，生成一个包含1000个客户年龄的样本数据集，年龄范围从18岁到70岁。然后，使用此数据集创建一个密度图来可视化年龄分布。提供生成数据集和密度图的Python代码。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
ages = pd.Series(np.random.randint(18, 71, size=1000))
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_339_0.png)

## 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
ages = pd.Series(np.random.randint(18, 71, size=1000))
plt.figure(figsize=(10, 6))
ages.plot(kind='density')
plt.title('Density Plot of Customer Ages')
plt.xlabel('Age')
plt.ylabel('Density')
plt.grid(True)
plt.show()
```

要使用Pandas创建密度图，请遵循以下步骤：首先，你需要生成一个样本数据集。这可以使用numpy创建一个表示年龄的随机整数序列来完成。在示例代码中，`numpy.random.randint`生成1000个介于18和70之间的随机整数，然后将它们转换为Pandas Series。数据准备好后，你可以使用`plot`方法并设置`kind='density'`来创建密度图。此方法计算并绘制核密度估计，这是数据分布的平滑近似。为了使图表信息更丰富，使用`plt.figure`设置图形大小，并使用`plt.title`、`plt.xlabel`和`plt.ylabel`为坐标轴添加标题和标签。使用`plt.grid(True)`添加网格可以提高可读性。最后，`plt.show()`显示图表。此过程对于可视化数据点的分布并识别模式或异常值非常有用。密度图在比较不同数据集的分布时尤其有帮助。

【小知识】
- 核密度估计是一种非参数方法，用于估计随机变量的概率密度函数。它用于平滑数据点的分布。
- 密度图类似于直方图，但它们提供了分布的连续估计，使其更适合识别数据的底层模式。
- 在数据分析中，理解数据的分布对于做出明智的决策至关重要，因为它能揭示洞察。

### 55. 使用 Pandas 进行条形图可视化

重要性 ★★★★☆
难度 ★★☆☆☆

你是一家零售公司的数据分析师。公司希望可视化上半年的月度销售数据，以识别趋势并比较销售业绩。你的任务是使用 Pandas 创建一个条形图，展示一月到六月的销售数据。

生成以下销售数据：
一月：$10,000
二月：$12,000
三月：$9,000
四月：$15,000
五月：$8,000
六月：$14,000

创建一个条形图来可视化这些数据。

【数据生成代码示例】

```python
import pandas as pd
data = {'Month': ['January', 'February', 'March', 'April', 'May', 'June'], 'Sales': [10000, 12000, 9000, 15000, 8000, 14000]}
df = pd.DataFrame(data)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_343_0.png)

# 【代码答案】

```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.DataFrame({'Month': ['January', 'February', 'March', 'April', 'May', 'June'], 'Sales': [10000, 12000, 9000, 15000, 8000, 14000]})
df.plot(kind='bar', x='Month', y='Sales', legend=False)
plt.title('Monthly Sales Data')
plt.xlabel('Month')
plt.ylabel('Sales ($)')
plt.show()
```

首先，我们使用给定的销售数据创建一个 Pandas DataFrame。数据包含两列：'Month' 和 'Sales'。'Month' 列包含从一月到六月的月份名称，'Sales' 列包含相应的美元销售额。为了可视化数据，我们使用 DataFrame 的 plot 方法，设置 `kind='bar'`，指定 'Month' 列作为 x 轴，'Sales' 列作为 y 轴。`legend=False` 参数用于隐藏图例。然后，我们使用 Matplotlib 的 title、xlabel 和 ylabel 函数自定义图表，添加标题并为坐标轴添加标签。最后，我们使用 `plt.show()` 显示图表。这个练习有助于理解如何使用 Pandas 和 Matplotlib 创建条形图，这是 Python 数据可视化的一项基本技能。

# 【小知识】

- Pandas 中的 plot 方法是 Matplotlib 绘图函数的封装，使得从 DataFrame 数据创建基本图表更加容易。
- 条形图对于比较分类数据特别有用，例如不同月份或地区的销售额。
- 使用 Matplotlib 时，`plt.show()` 函数对于渲染图表至关重要，因为它会触发当前图形的显示。

### 56. 使用 Pandas 创建面积图

重要性 ★★★★☆
难度 ★★★☆☆

你正在一家零售公司担任数据分析师，需要可视化三个不同产品类别（电子产品、家具和服装）在一年中的月度销售数据。你的目标是创建一个面积图来展示这些类别的销售趋势。使用 Python 和 Pandas 生成所需数据并绘制面积图。确保图表清晰地显示每个产品类别的销售趋势。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
months = pd.date_range('2023-01-01', periods=12, freq='M')
electronics_sales = np.random.randint(200, 500, size=12)
furniture_sales = np.random.randint(150, 400, size=12)
clothing_sales = np.random.randint(100, 350, size=12)
sales_data = pd.DataFrame({
    'Month': months,
    'Electronics': electronics_sales,
    'Furniture': furniture_sales,
    'Clothing': clothing_sales
})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_347_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(0)
months = pd.date_range('2023-01-01', periods=12, freq='M')
electronics_sales = np.random.randint(200, 500, size=12)
furniture_sales = np.random.randint(150, 400, size=12)
clothing_sales = np.random.randint(100, 350, size=12)
sales_data = pd.DataFrame({
    'Month': months,
    'Electronics': electronics_sales,
    'Furniture': furniture_sales,
    'Clothing': clothing_sales
})
sales_data.set_index('Month').plot(kind='area', stacked=True, alpha=0.5)
plt.title('Monthly Sales Data')
plt.xlabel('Month')
plt.ylabel('Sales')
plt.legend(loc='upper left')
plt.show()
```

这个练习要求你使用面积图创建三个产品类别的月度销售数据可视化。首先，你需要导入必要的库：pandas 用于数据操作，numpy 用于生成随机销售数据，matplotlib 用于绘图。代码设置了一个随机种子以确保可重复性，并生成了2023年各月份的日期范围。使用 numpy 的 randint 函数为电子产品、家具和服装创建了随机销售数据。然后，这些数据被组合成一个 pandas DataFrame，以月份为索引。为了创建面积图，DataFrame 以 'Month' 为索引，并使用 plot 函数，设置 `kind='area'`。`stacked` 参数确保图表是堆叠的，`alpha` 设置透明度。最后，添加了标题和标签以提高清晰度，并使用 `plt.show()` 显示图表。

【小知识】

- 面积图对于可视化随时间累积的数据很有用，可以显示不同组成部分对总量的贡献。
- 绘图中的透明度（alpha）有助于更清楚地看到重叠区域，这在堆叠面积图中特别有用。
- 确保图例标签清晰且位置合适，有助于使图表更具可读性和信息量。
- numpy 中的随机种子确保随机生成的数字可以重现，这对于调试和数据分析的一致性很重要。

### 57. 使用 Pandas 创建散点图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师，需要可视化广告预算与销售收入之间的关系。使用 Pandas 创建一个散点图来展示这种关系。数据集包含两列：'AdvertisingBudget' 和 'SalesRevenue'。为这个练习生成随机值数据。确保散点图清晰且标签完整。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(0)
data = pd.DataFrame({
    'AdvertisingBudget': np.random.rand(50) * 1000,
    'SalesRevenue': np.random.rand(50) * 5000
})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_351_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(0)
data = pd.DataFrame({
    'AdvertisingBudget': np.random.rand(50) * 1000,
    'SalesRevenue': np.random.rand(50) * 5000
})
plt.scatter(data['AdvertisingBudget'], data['SalesRevenue'])
plt.title('Advertising Budget vs Sales Revenue')
plt.xlabel('Advertising Budget ($)')
plt.ylabel('Sales Revenue ($)')
plt.grid(True)
plt.show()
```

首先，我们导入必要的库：pandas、numpy 和 matplotlib.pyplot。Pandas 用于数据操作，numpy 用于生成随机数据，matplotlib 用于绘图。我们设置随机种子以确保生成的数据可重现。然后，我们创建一个包含两列的 DataFrame：'AdvertisingBudget' 和 'SalesRevenue'。每列填充了50个随机值，并进行了适当的缩放（AdvertisingBudget 在0到1000美元之间，SalesRevenue 在0到5000美元之间）。为了创建散点图，我们使用 `plt.scatter()`，将 'AdvertisingBudget' 作为 x 轴，'SalesRevenue' 作为 y 轴。我们添加了标题和两个坐标轴的标签，以确保图表易于理解。最后，我们启用网格以提高可读性，并使用 `plt.show()` 显示图表。

# 【小知识】

- 散点图对于识别两个变量之间的潜在相关性很有用。
- 在散点图中，每个点代表数据集中的一个观测值，提供了数据分布的可视化表示。
- 在散点图中添加回归线有助于可视化变量之间关系的趋势和强度。

### 58. 使用 Plotly 进行箱线图可视化

重要性 ★★★★☆
难度 ★★★☆☆

你是一家零售公司的数据分析师，需要可视化销售数据的分布，以识别潜在的异常值并理解不同产品类别的销售分布情况。
使用提供的数据集，创建一个箱线图来可视化每个产品类别的销售数据。
确保图表清晰地显示中位数、四分位数和任何异常值。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
np.random.seed(42)
categories = ['Electronics', 'Clothing', 'Home & Garden', 'Books', 'Toys']
data = {'Category': np.random.choice(categories, 100),
        'Sales': np.random.lognormal(mean=3, sigma=1, size=100)}
df = pd.DataFrame(data)
```

# 【图表答案】

按类别划分的销售分布

![](img/80effc19d3cefe34248d5c16bd393fc1_355_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import plotly.express as px
np.random.seed(42)
categories = ['Electronics', 'Clothing', 'Home & Garden', 'Books', 'Toys']
data = {'Category': np.random.choice(categories, 100),
        'Sales': np.random.lognormal(mean=3, sigma=1, size=100)}
df = pd.DataFrame(data)
fig = px.box(df, x='Category', y='Sales', title='Sales Distribution by Category',
             labels={'Category': 'Product Category', 'Sales': 'Sales Amount'})
fig.show()
```

箱线图用于基于五数概括（最小值、第一四分位数、中位数、第三四分位数和最大值）来显示数据集的分布。
在本练习中，数据使用对数正态分布生成，以模拟不同产品类别的销售数据。
代码首先导入必要的库：用于数据操作的 pandas，用于随机数据生成的 numpy，以及用于可视化的 plotly。
使用 numpy 的 random.choice 和 random.lognormal 函数创建一个包含随机类别和销售值的数据集。
使用 pandas 从该数据创建一个 DataFrame。
使用 plotly 的 express 模块 (px) 生成箱线图。
调用 px.box 函数，传入 DataFrame，指定 x 轴为 'Category'，y 轴为 'Sales'。
使用 title 和 labels 参数来自定义图表。
最后，fig.show() 显示箱线图。

# 【冷知识】

- 箱线图由 John Tukey 于 1970 年引入，作为一种可视化总结数据的方法。
- 箱线图中的“箱体”显示四分位距 (IQR)，即第一四分位数和第三四分位数之间的范围。
- “须线”从箱体延伸到距离四分位数 1.5 倍 IQR 范围内的最小值和最大值。
- 异常值被绘制为须线之外的单个点。
- Plotly 是一个强大的图形库，支持交互式图表，使其在数据可视化探索中非常有用。

### 59. 使用 Plotly 创建小提琴图

重要性 ★★★★☆
难度 ★★★☆☆

一位客户希望可视化两个不同数据集的分布，以比较它们的变异性和集中趋势。他们提供了两组数据：一组代表男性身高，另一组代表女性身高。你的任务是使用 Plotly 创建一个小提琴图来可视化这些分布。此可视化将帮助客户理解两个数据集之间的差异和相似之处。请使用以下代码生成样本数据，然后创建小提琴图。

【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
heights_male = np.random.normal(175, 10, 200)
heights_female = np.random.normal(165, 10, 200)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_358_0.png)

# 【代码答案】

```python
import plotly.graph_objects as go
import numpy as np
np.random.seed(42)
heights_male = np.random.normal(175, 10, 200)
heights_female = np.random.normal(165, 10, 200)
fig = go.Figure()
fig.add_trace(go.Violin(y=heights_male, name='Male',
                        box_visible=True, meanline_visible=True))
fig.add_trace(go.Violin(y=heights_female, name='Female',
                        box_visible=True, meanline_visible=True))
fig.update_layout(title='Height Distribution by Gender',
                  yaxis_title='Height (cm)')
fig.show()
```

要使用 Plotly 创建小提琴图，首先需要导入必要的库。在本例中，使用 plotly.graph_objects 来创建和显示图表。
样本数据使用 NumPy 的 random.normal 函数生成，该函数创建正态分布的数据数组。np.random.seed(42) 确保数据可重现。生成了两个数据集：一个用于男性，平均身高 175 厘米，标准差 10 厘米；另一个用于女性，平均身高 165 厘米，标准差 10 厘米。每个数据集包含 200 个数据点。
接下来，使用 go.Figure() 创建一个 Figure 对象。向此图形添加两个小提琴图轨迹，使用 fig.add_trace(go.Violin())。每个轨迹代表一个数据集（男性和女性身高）。参数 box_visible=True 和 meanline_visible=True 确保箱线图和平均线在小提琴图内可见。
最后，使用 fig.update_layout() 更新图表的布局，添加标题和 y 轴标签，并使用 fig.show() 显示图表。

小提琴图对于可视化不同类别的数据分布非常有用。它们结合了箱线图和密度图的方面，显示数据在不同值处的概率密度，以及中位数和四分位距等汇总统计信息。这使得它们成为比较分布的强大工具。

# 【冷知识】

- 小提琴图在比较多个分布时特别有用，因为它们可以显示分布形状、集中趋势和变异性方面的差异。
- 小提琴图中箱线图和密度图特性的结合，比单独使用任一方法提供了对数据更全面的理解。
- Plotly 是一个多功能的库，用于创建交互式图表，使得通过缩放和悬停等交互功能更轻松地进行数据可视化探索并获得洞察。

### 60. 使用 Plotly 创建交互式折线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家健身追踪公司的数据分析师。
公司收集了 100 名用户在 30 天内的每日步数数据。
你的任务是使用 Plotly 创建一个交互式折线图，以可视化所有用户的平均每日步数。
该图表应显示随时间变化的平均步数趋势，并能够将鼠标悬停在数据点上以获取更多信息。
你的目标是：
为 100 名用户在 30 天内生成样本数据。
计算所有用户的平均每日步数。
使用 Plotly 创建交互式折线图。
包含适当的标签、标题和悬停信息。
请编写一个 Python 脚本来完成这些任务。
确保在脚本中包含数据生成的代码。

【数据生成代码示例】

```python
import numpy as np
import pandas as pd
np.random.seed(42)
date_range = pd.date_range(start='2024-01-01', periods=30)
users = range(1, 101)
data = np.random.randint(1000, 15000, size=(len(users), len(date_range)))
df = pd.DataFrame(data, columns=date_range, index=users)
df_melted = df.reset_index().melt(id_vars='index',
var_name='Date', value_name='Steps')
df_melted = df_melted.rename(columns={'index': 'User'})
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_363_0.png)

# 【代码答案】

```python
import numpy as np
import pandas as pd
import plotly.graph_objects as go

## 生成样本数据
np.random.seed(42)
date_range = pd.date_range(start='2024-01-01', periods=30)
users = range(1, 101)
data = np.random.randint(1000, 15000, size=(len(users), len(date_range)))
df = pd.DataFrame(data, columns=date_range, index=users)

## 计算平均每日步数
avg_steps = df.mean()

## 创建交互式折线图
```

python
fig = go.Figure()
fig.add_trace(go.Scatter(x=avg_steps.index,
                         y=avg_steps.values,
                         mode='lines+markers',
                         name='平均步数',
                         hovertemplate='日期: %{x}平均步数: %{y:.0f}<extra></extra>'))
## 自定义布局
fig.update_layout(
    title='30天内每日平均步数',
    xaxis_title='日期',
    yaxis_title='平均步数',
    hovermode='x unified',
    template='plotly_white'
)
## 显示图表
fig.show()

这个Python脚本使用Plotly创建了一个交互式折线图，用于可视化100名用户在30天内的每日平均步数。

让我们分解代码并详细解释每个部分：

数据生成：
我们使用NumPy和Pandas生成示例数据。
设置了随机种子以确保结果可复现。
我们创建了一个从2024年1月1日开始的30天日期范围。
我们为100名用户在30天内生成了1000到15000之间的随机步数。
数据存储在Pandas DataFrame中。

# 数据处理：

我们使用mean()函数计算所有用户的每日平均步数。
这为我们提供了每天的平均步数序列。

# 创建交互式折线图：

我们导入Plotly的graph_objects模块来创建图表。
我们使用go.Figure()初始化一个Figure对象。
我们使用fig.add_trace()向图表添加一个轨迹。
该轨迹是一个散点图，模式设置为'lines+markers'，这会在每个数据点创建一条带有标记的线。
我们将x轴设置为日期，y轴设置为平均步数。
悬停模板被自定义为在鼠标悬停于某个点时显示日期和平均步数。

# 自定义布局：

我们使用fig.update_layout()来自定义图表的外观。
我们为图表设置了标题、x轴和y轴的标签，并选择了白色模板以获得简洁的外观。
悬停模式设置为'x unified'，这会在相同的x坐标处显示所有轨迹的悬停信息。

# 显示图表：

最后，我们调用fig.show()来显示交互式图表。

这个脚本展示了使用Python进行数据可视化的几个关键概念：
使用NumPy和Pandas进行数据生成和操作
计算汇总统计量（平均步数）
使用Plotly创建交互式图表
自定义图表外观和悬停信息
生成的图表允许用户与数据交互，查看平均步数随时间变化的趋势，并通过悬停在数据点上获取具体数值。

这种类型的可视化对于分析时间序列数据中的趋势和模式特别有用。

# 【冷知识】

- Plotly是一个开源的绘图库，允许你在Python中创建交互式的、出版物质量的图表。
- 本示例中使用的'plotly_white'模板是Plotly内置的几个主题之一。其他选项包括'plotly'、'plotly_dark'、'ggplot2'、'seaborn'等。
- 成年人平均每天走4,000到18,000步。我们生成的数据范围（1,000到15,000）反映了现实世界步数的变异性。
- 交互式图表对于数据探索特别有用，因为它们允许用户缩放、平移，并将鼠标悬停在数据点上以获取更多信息。
- 使用随机种子（np.random.seed(42)）确保每次运行脚本时生成相同的“随机”数据，这对于数据科学和科学计算中的可复现性至关重要。
- Plotly可以用来创建远不止折线图的各种图表类型，包括条形图、散点图、热图、3D图等。
- Plotly中的悬停模板使用一种特殊语法，其中%{x}和%{y}分别指代数据点的x值和y值。这允许动态更新悬停信息。
- 虽然Matplotlib通常被认为是Python中的标准绘图库，但Plotly因其交互功能和创建网络就绪可视化的能力而日益流行。

### 61. 使用Plotly创建条形图

重要性★★★★☆
难度★★★☆☆

一位客户希望可视化其不同产品类别在几个月内的销售数据，以识别趋势和模式。
你需要使用Plotly创建一个条形图来展示这些信息。
生成一个包含三个产品类别（“电子产品”、“服装”、“杂货”）在六个月内的随机销售数字的数据集。
数据集应包含以下列：“月份”、“类别”和“销售额”。
编写Python代码来生成此数据集并使用Plotly创建条形图。
确保图表具有适当的标签和标题。

【数据生成代码示例】

```python
import pandas as pd
import numpy as np
months = ["January", "February", "March", "April", "May", "June"]
categories = ["Electronics", "Clothing", "Groceries"]
data = {"Month": [month for month in months for _ in categories],
"Category": [category for _ in months for category in categories],
"Sales": np.random.randint(100, 1000, size=len(months) * len(categories))}
df = pd.DataFrame(data)
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_368_0.png)

# 【代码答案】

```python
import pandas as pd
import numpy as np
import plotly.express as px
months = ["January", "February", "March", "April", "May", "June"]
categories = ["Electronics", "Clothing", "Groceries"]
data = {"Month": [month for month in months for _ in categories],
"Category": [category for _ in months for category in categories],
"Sales": np.random.randint(100, 1000, size=len(months) * len(categories))}
df = pd.DataFrame(data)
fig = px.bar(df, x="Month", y="Sales", color="Category", barmode="group", title="Monthly Sales by Category")
fig.show()
```

代码首先导入必要的库：pandas用于数据操作，numpy用于生成随机数，plotly.express用于创建图表。
创建了一个月份和类别的列表来表示销售数据。
构建了一个名为'data'的字典，其中"Month"键包含为每个类别重复的月份列表，"Category"键包含为每个月份重复的类别，"Sales"键包含使用numpy的randint函数生成的随机销售数字。
这个字典被转换成一个名为'df'的pandas DataFrame。
使用plotly.express的bar函数（px.bar）创建条形图。
x轴设置为"Month"，y轴设置为"Sales"，不同的颜色用于不同的"Category"。
barmode设置为"group"，将不同类别的条形并排放置，并为图表添加了标题。
最后，fig.show()显示图表。

【冷知识】
Plotly是一个多功能库，允许在Python中进行交互式绘图。
它可以用来创建各种图表，包括折线图、散点图和条形图。
Plotly的express模块是一个高级接口，使得只需几行代码就能轻松快速地创建图表。
Plotly生成的交互式图表可以轻松嵌入Web应用程序并进行共享。

### 62. 使用Plotly创建饼图

重要性★★★★☆
难度★★★☆☆

一家零售公司希望可视化不同产品类别的销售分布，以更好地了解其市场。
他们需要一个饼图来显示每个类别的销售百分比。
数据包括类别'电子产品'、'家具'、'服装'和'书籍'，对应的销售额分别为15000、8000、6000和3000。
创建一个Python脚本，使用Plotly生成这个饼图。

【数据生成代码示例】

```python
sales_data=dict()
sales_data['Categories']=
['Electronics','Furniture','Clothing','Books']
sales_data['Sales']=[15000,8000,6000,3000]
```

# 【图表答案】

按购买行为进行的客户细分

![](img/80effc19d3cefe34248d5c16bd393fc1_371_0.png)

# 【代码答案】

```python
import plotly.express as px
sales_data=dict()
sales_data['Categories']=
['Electronics','Furniture','Clothing','Books']
sales_data['Sales']=[15000,8000,6000,3000]
fig=px.pie(values=sales_data['Sales'],names=sales_data['Categories'],title='Sales Distribution by Category')
fig.show()
```

要使用Plotly创建饼图，首先需要导入Plotly Express模块。
然后，你在一个字典中定义销售数据，键为'Categories'和'Sales'。
'Categories'键包含一个产品类别列表，'Sales'键包含对应的销售额。
使用Plotly Express的px.pie函数来创建饼图。

你将销售数据传递给 `values` 参数，将类别传递给 `names` 参数。
此外，你可以使用 `title` 参数设置饼图的标题。
最后，在 `figure` 对象上调用 `show` 方法来显示图表。

【小知识】
饼图适用于展示数据集中不同类别的相对比例。
然而，如果类别过多或它们之间的差异非常小，饼图可能会变得难以解读。
在这种情况下，其他类型的可视化图表，如条形图或堆叠条形图，可能更为有效。
Plotly 是一个强大的图形库，它使得创建和自定义交互式图表变得轻松，这对于数据展示和仪表板尤其有用。

### 63. 使用 Plotly 创建树状图

重要性★★★☆☆
难度★★☆☆☆

一家公司希望可视化其销售数据，以了解不同产品类别和地区之间的分布情况。
你的任务是使用 Plotly 创建一个树状图来展示这些信息。
数据应包含以下字段：'Region'、'Category' 和 'Sales'。
使用生成的数据创建一个树状图，其中每个矩形的大小代表销售量。

【数据生成代码示例】

```
import pandas as pd
import numpy as np
np.random.seed(0)
regions = ['North', 'South', 'East', 'West']
categories = ['Electronics', 'Clothing', 'Furniture']
data = pd.DataFrame({
'Region': np.random.choice(regions, 100),
'Category': np.random.choice(categories, 100),
'Sales': np.random.randint(1000, 10000, 100)
})
```

# 【图表答案】

按地区和类别划分的销售分布

![](img/80effc19d3cefe34248d5c16bd393fc1_374_0.png)

# 【代码答案】

```
import pandas as pd
import numpy as np
import plotly.express as px
np.random.seed(0)
regions = ['North', 'South', 'East', 'West']
categories = ['Electronics', 'Clothing', 'Furniture']
data = pd.DataFrame({
'Region': np.random.choice(regions, 100),
'Category': np.random.choice(categories, 100),
'Sales': np.random.randint(1000, 10000, 100)
})
fig = px.treemap(data, path=['Region', 'Category'],
values='Sales', title='Sales Distribution by Region and Category')
fig.show()
```

首先，导入必要的库，包括用于数据处理的 pandas、用于随机数据生成的 numpy，以及用于创建树状图的 plotly.express。
设置随机种子以确保结果可复现。
定义地区和类别的数组，并创建一个包含 100 个随机地区和类别条目以及 1000 到 10000 之间随机销售值的 DataFrame。
使用 plotly.express 的 `treemap` 函数可视化数据，其中 'Region' 和 'Category' 定义了层级结构，'Sales' 决定了每个矩形的大小。
生成的图表清晰地展示了不同地区和产品类别的销售分布情况。

【小知识】
- 树状图对于可视化层级数据特别有用，其中每个矩形的大小反映了一个定量维度。
- Plotly 是一个强大的交互式数据可视化库，使得探索复杂数据集变得更加容易。
- 使用随机数据有助于在无需实际数据的情况下学习流程，所学技能可以直接应用于真实数据场景。

### 64. 使用 Plotly 绘制漏斗图

重要性★★★☆☆
难度★★★☆☆

一家数字营销机构希望可视化其销售漏斗的转化率。
他们有以下阶段：'Website Visits'、'Sign-Ups'、'Free Trials' 和 'Purchases'。
每个阶段的用户数量分别为：5000、1500、800 和 200。
创建一个漏斗图，以帮助该机构了解每个阶段的转化率。
使用 Python 和 Plotly 生成漏斗图。
以下是创建此可视化所需数据的代码。
请补全代码以生成漏斗图。

```
【数据生成代码示例】

import pandas as pd
import plotly.express as px
data = {
'Stage': ['Website Visits', 'Sign-Ups', 'Free Trials',
'Purchases'],
'Users': [5000, 1500, 800, 200]
}
df = pd.DataFrame(data)
请补全代码以使用 Plotly 绘制漏斗图
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_377_0.png)

# 【代码答案】

```
import pandas as pd
import plotly.express as px
data = {
'Stage': ['Website Visits', 'Sign-Ups', 'Free Trials',
'Purchases'],
'Users': [5000, 1500, 800, 200]
}
df = pd.DataFrame(data)
fig = px.funnel(df, x='Users', y='Stage', title='Sales Funnel')
fig.show()
```

要使用 Plotly 创建漏斗图，我们首先导入必要的库：pandas 和 plotly.express。Pandas 用于以结构化格式处理数据，而 Plotly Express 是 Plotly 的高级接口，可以轻松创建各种类型的图表。

然后，我们定义一个字典来存储销售漏斗的阶段和每个阶段的用户数量。
这个字典被转换为 pandas DataFrame，以便于操作和绘图。
代码的核心部分涉及使用 Plotly Express 的 `px.funnel` 函数。
该函数需要 DataFrame、x 轴值（用户数量）和 y 轴值（漏斗阶段）。
我们还使用 `title` 参数为图表添加了标题。
最后，`fig.show()` 命令显示了漏斗图。
这个练习演示了使用 pandas 进行基本数据处理和使用 Plotly 进行可视化，重点是创建漏斗图来表示销售流程中不同阶段的转化率。

# 【小知识】

- 漏斗图通常用于销售和市场营销，以可视化流程的各个阶段，并识别可能发生用户流失的潜在环节。
- Plotly 是一个强大的图形库，支持交互式和动态可视化，使其成为数据分析和展示的理想选择。
- 除了漏斗图，Plotly Express 还可以创建多种图表，包括散点图、折线图、条形图等。

### 65. 使用 Plotly 创建瀑布图进行财务分析

重要性★★★★☆
难度★★★☆☆

你是一家快速发展的电子商务公司的数据分析师。首席执行官要求你创建一个瀑布图，以可视化公司过去一年的财务表现。
该图表应显示各种收入和支出类别对公司整体财务状况变化的贡献。
你的任务是：
创建代表不同财务类别及其相应值的示例数据。
使用 Plotly 创建一个瀑布图，清晰地展示每个类别如何影响公司的利润。
确保图表在视觉上吸引人且易于理解，带有适当的标签和颜色。
为图表添加标题和轴标签。
瀑布图应包含以下类别：
期初余额
收入
销售成本
运营费用
税款
投资
期末余额
你的代码应生成示例数据并在一个可执行脚本中创建瀑布图。

【数据生成代码示例】

```
import pandas as pd
data = pd.DataFrame([
("Starting Balance", 1000000),
("Revenue", 500000),
("Cost of Goods Sold", -300000),
("Operating Expenses", -100000),
("Taxes", -50000),
("Investments", -200000),
("Final Balance", 850000)
], columns=["Category", "Amount"])
data["Type"] = ["total", "relative", "relative", "relative",
"relative", "relative", "total"]
```

# 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_381_0.png)

# 【代码答案】

```
import pandas as pd
import plotly.graph_objects as go
data = pd.DataFrame([
("Starting Balance", 1000000),
("Revenue", 500000),
("Cost of Goods Sold", -300000),
("Operating Expenses", -100000),
("Taxes", -50000),
("Investments", -200000),
("Final Balance", 850000)
], columns=["Category", "Amount"])
data["Type"] = ["total", "relative", "relative", "relative",
"relative", "relative", "total"]
fig = go.Figure(go.Waterfall(
name = "Financial Performance",
```

### 66. 使用 Plotly 生成蜡烛图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名在金融公司工作的数据分析师。你的任务是生成一个蜡烛图，以可视化一段时间内的股票价格走势。该图表应包含每日的开盘价、最高价、最低价和收盘价。使用 Python 中的 Plotly 库来创建此可视化图表。
在代码中创建一个示例数据集，包含以下列：'Date'、'Open'、'High'、'Low'、'Close'。数据集应覆盖 10 天的时间段。确保日期是连续的，价格是现实的。
编写 Python 代码，使用 Plotly 生成并显示蜡烛图。

【数据生成代码示例】

```
import pandas as pd
import numpy as np
dates = pd.date_range(start='2024-07-01', periods=10)
open_prices = np.random.uniform(low=100, high=200, size=10)
high_prices = open_prices + np.random.uniform(low=1, high=10, size=10)
low_prices = open_prices - np.random.uniform(low=1, high=10, size=10)
close_prices = open_prices + np.random.uniform(low=-5, high=5, size=10)
data = pd.DataFrame({'Date': dates, 'Open': open_prices, 'High': high_prices, 'Low': low_prices, 'Close': close_prices})
```

# 【图表答案】

股票价格走势

![](img/80effc19d3cefe34248d5c16bd393fc1_387_0.png)

# 【代码答案】

```
import pandas as pd
import numpy as np
import plotly.graph_objects as go
dates = pd.date_range(start='2024-07-01', periods=10)
open_prices = np.random.uniform(low=100, high=200, size=10)
high_prices = open_prices + np.random.uniform(low=1, high=10, size=10)
low_prices = open_prices - np.random.uniform(low=1, high=10, size=10)
close_prices = open_prices + np.random.uniform(low=-5, high=5, size=10)
data = pd.DataFrame({'Date': dates, 'Open': open_prices, 'High': high_prices, 'Low': low_prices, 'Close': close_prices})
```

```
fig = go.Figure(data=[go.Candlestick(x=data['Date'],
    open=data['Open'], high=data['High'], low=data['Low'],
    close=data['Close'])])
fig.update_layout(title='Stock Price Movements',
    xaxis_title='Date', yaxis_title='Price')
fig.show()
```

要使用 Plotly 生成蜡烛图，你首先需要创建一个包含必要列的数据集：'Date'、'Open'、'High'、'Low' 和 'Close'。在此示例中，数据集覆盖了 10 天的时间段。日期使用 `pd.date_range` 生成，价格使用 `np.random.uniform` 生成，以确保其现实性。
数据集创建完成后，你可以使用 Plotly 的 `go.Figure` 和 `go.Candlestick` 来创建蜡烛图。`go.Candlestick` 函数接受 'Date'、'Open'、'High'、'Low' 和 'Close' 列作为输入。`fig.update_layout` 方法用于为图表和坐标轴添加标题。最后，`fig.show()` 方法显示图表。
此练习帮助你练习使用 Python 进行数据操作和可视化，重点关注金融数据。它演示了如何生成样本数据并使用 Plotly 有效地将其可视化。

# 【冷知识】

- 蜡烛图起源于日本，18 世纪的米商使用它来追踪市场价格和每日动量。
- Plotly 是一个开源图形库，用于在线创建交互式、出版物质量的图表。它对于创建像蜡烛图这样的复杂可视化特别有用。
- 'Open'、'High'、'Low' 和 'Close' 价格是金融数据分析的基本组成部分，提供了对市场趋势和价格走势的洞察。

### 67. 使用 Plotly 创建热力图

重要性 ★★★★☆
难度 ★★★☆☆

你正在一家零售公司担任数据分析师。你的经理要求你分析销售数据，并创建一个热力图来可视化不同商店和产品类别的销售表现。该热力图应有助于识别销售数据中的模式和趋势。使用 Plotly 创建热力图。创建一个热力图，可视化不同产品在各个商店的销售表现。数据应包括商店名称、产品类别和销售数字。使用以下示例数据：

- 商店：['Store A', 'Store B', 'Store C', 'Store D']
- 产品类别：['Electronics', 'Clothing', 'Groceries', 'Furniture']
- 销售数字：1000 到 5000 之间的随机整数

【数据生成代码示例】

```
import pandas as pd
import numpy as np
## 示例数据创建
stores = ['Store A', 'Store B', 'Store C', 'Store D']
categories = ['Electronics', 'Clothing', 'Groceries', 'Furniture']
sales_data = np.random.randint(1000, 5000, size=(len(stores), len(categories)))
## 创建 DataFrame
df = pd.DataFrame(sales_data, index=stores, columns=categories)
```

df

# 【图表答案】

销售表现热力图

![](img/80effc19d3cefe34248d5c16bd393fc1_392_0.png)

# 【代码答案】

```
import pandas as pd
import numpy as np
import plotly.express as px
## 示例数据创建
stores = ['Store A', 'Store B', 'Store C', 'Store D']
categories = ['Electronics', 'Clothing', 'Groceries', 'Furniture']
sales_data = np.random.randint(1000, 5000, size=(len(stores), len(categories)))
## 创建 DataFrame
df = pd.DataFrame(sales_data, index=stores, columns=categories)
## 使用 Plotly 创建热力图
fig = px.imshow(df, labels=dict(x="Product Categories", y="Stores", color="Sales Figures"), x=categories, y=stores)
fig.show()
```

要创建热力图，我们首先导入必要的库：pandas、numpy 和 plotly.express。
我们定义示例数据，包括商店名称、产品类别和随机销售数字。
然后使用 pandas 将这些数据构建成一个 DataFrame。
使用 Plotly 的 `px.imshow` 函数来生成热力图。
我们传入 DataFrame，并适当地标注坐标轴和颜色刻度。
使用 `fig.show()` 显示热力图，使我们能够直观地分析各商店和产品类别的销售表现。
这个练习展示了基本的数据处理和可视化技能，重点在于创建一个清晰且信息丰富的热力图。
热力图提供了一种直观的方式来识别销售数据中的模式和趋势，从而促进更好的决策。

【小知识】
热力图是可视化矩阵格式中复杂数据关系的强大工具。
它们广泛应用于各个领域，包括生物学（例如基因表达数据）、金融（例如相关性矩阵）和市场营销（例如销售表现）。
Plotly 是一个功能多样的可视化库，提供交互式热力图，增强了数据探索和展示能力。

### 68. 使用 Plotly 绘制等高线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家地质调查公司的数据分析师。
你的任务是使用等高线图可视化一个区域的地形。
你获得了代表地理区域的 X 和 Y 坐标，以及一个生成海拔数据（Z 值）的函数。
使用 Plotly 创建一个等高线图，以帮助你的团队理解该区域的地形变化。

【数据生成代码示例】

```python
import numpy as np
# 创建数据
X = np.linspace(-5, 5, 100)
Y = np.linspace(-5, 5, 100)
X, Y = np.meshgrid(X, Y)
Z = np.sin(np.sqrt(X**2 + Y**2))
# Z 值代表海拔数据
X = X.flatten()
Y = Y.flatten()
Z = Z.flatten()
```

# 【图表答案】

城市温度分布

![](img/80effc19d3cefe34248d5c16bd393fc1_395_0.png)

# 【代码答案】

```python
import numpy as np
import plotly.graph_objects as go
# 创建数据
X = np.linspace(-5, 5, 100)
Y = np.linspace(-5, 5, 100)
X, Y = np.meshgrid(X, Y)
Z = np.sin(np.sqrt(X**2 + Y**2))
# 创建等高线图
fig = go.Figure(data=go.Contour(
    x=X[0],  # 不需要展平
    y=Y[:,0],  # 不需要展平
    z=Z
))
# 显示图表
fig.show()
```

要使用 Plotly 创建等高线图，你首先需要准备数据。
`numpy.linspace` 函数生成线性间隔的值，用于创建代表区域 X 和 Y 坐标的网格。
使用 `numpy.meshgrid`，这些坐标被组合形成一个网格。
Z 值代表海拔数据，使用一个数学函数生成，该函数计算网格中每个点的海拔。
在这个例子中，函数 `np.sin(np.sqrt(X**2 + Y**2))` 被用来创建一个径向海拔模式。
然后使用 Plotly 的 `go.Figure` 函数创建一个等高线图。
`go.Contour` 方法接收 X、Y 和 Z 值并生成等高线图。
X 和 Y 值不需要展平，因为 Plotly 的 `go.Contour` 可以直接处理二维数组。
`fig.show()` 方法显示图表，使团队能够可视化该区域的地形。

【小知识】
等高线图广泛应用于地理、气象和工程等领域，用于在二维平面上表示三维数据。
它们有助于理解海拔、温度、压力等连续数据在表面上的变化。
Plotly 的交互功能使其成为可视化探索此类数据的绝佳选择。

### 69. 使用 Plotly 创建 3D 散点图

重要性 ★★★★☆
难度 ★★★☆☆

你是一家跨国电子商务公司的数据分析师。
公司希望可视化客户年龄、年消费额和过去一年购买次数之间的关系。
你的任务是使用 Plotly 创建一个 3D 散点图，以帮助营销团队更好地理解这些关系。
创建一个 Python 脚本，完成以下任务：
生成一个包含 100 位客户的数据集，信息如下：
- 年龄（18 到 70 岁之间）
- 年消费额（100 到 10,000 美元之间）
- 购买次数（1 到 50 次之间）
使用 Plotly 创建一个 3D 散点图，规格如下：
- X 轴：年龄
- Y 轴：年消费额
- Z 轴：购买次数
- 每个点代表一位客户
- 根据年消费额为点着色（使用从蓝色到红色的颜色刻度）
- 添加悬停文本以显示每位客户的精确值
- 使用适当的标题、标签和颜色条自定义图表。
在你的默认 web colab 中显示图表。
你的代码应在单个脚本中生成数据并创建图表，无需读取或写入外部文件。

# 【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
age = np.random.randint(18, 71, 100)
spending = np.random.uniform(100, 10000, 100)
purchases = np.random.randint(1, 51, 100)
```

# 【图表答案】

客户年龄、消费额和购买频率

![](img/80effc19d3cefe34248d5c16bd393fc1_400_0.png)

# 【代码答案】

```python
import numpy as np
import plotly.graph_objects as go
np.random.seed(42)
age = np.random.randint(18, 71, 100)
spending = np.random.uniform(100, 10000, 100)
purchases = np.random.randint(1, 51, 100)
fig = go.Figure(data=[go.Scatter3d(
    x=age,
    y=spending,
    z=purchases,
    mode='markers',
    marker=dict(
        size=5,
        color=spending,
        colorscale='Blues',
        opacity=0.8,
        colorbar=dict(title='Annual Spending ($)')
    ),
    text=[f'Age: {a} Spending: ${s:.2f} Purchases: {p}' for a, s,
    p in zip(age, spending, purchases)],
    hoverinfo='text'
)])
fig.update_layout(
    title='Customer Age, Spending, and Purchase Frequency',
    scene=dict(
        xaxis_title='Age',
        yaxis_title='Annual Spending ($)',
        zaxis_title='Number of Purchases'
    )
)
fig.show()
```

这段代码使用 Plotly 创建了一个 3D 散点图，以可视化客户年龄、年消费额和购买次数之间的关系。

让我们分解代码并解释其关键组成部分：

数据生成：
我们使用 NumPy 为 100 位客户生成随机数据。
`np.random.seed(42)` 确保随机数据的可重复性。
`age` 生成为 18 到 70 之间的整数。
`spending` 生成为 100 到 10,000 之间的浮点值。
`purchases` 生成为 1 到 50 之间的整数。

Plotly 设置：
我们导入 `plotly.graph_objects` 来创建 3D 散点图。

创建 3D 散点图：
我们使用 `go.Figure()` 初始化一个新图表。
在图表内部，我们创建一个 `go.Scatter3d` 对象，它代表我们的 3D 散点图。
`x`、`y` 和 `z` 参数分别设置为我们的生成数据：`age`、`spending` 和 `purchases`。
我们将模式设置为 `'markers'` 以创建散点图。

标记自定义：
`marker` 参数是一个字典，定义了每个点（标记）的外观。
我们将所有标记的大小设置为 5。
颜色设置为 `spending`，这意味着每个点的颜色将基于消费值。
`colorscale='Blues'` 设置了一个基于消费值从浅到深的蓝色渐变。
`opacity=0.8` 使标记略微透明。
我们添加了一个颜色条来显示消费值的刻度。

悬停信息：
我们使用列表推导式创建自定义悬停文本，格式化每个点的年龄、消费和购买次数。
`hoverinfo='text'` 告诉 Plotly 使用我们的自定义文本作为悬停信息。

布局自定义：
我们使用 `update_layout()` 设置图表的总体标题。
`scene` 参数用于设置 3D 图表中每个轴的标题。

显示图表：
`fig.show()` 在默认的 web colab 中打开图表。

这段代码展示了使用 Python 进行数据可视化的几个重要概念：
使用 NumPy 进行高效的数据生成和处理

使用 Plotly 创建交互式 3D 图表
自定义图表美学（颜色、大小、透明度）
添加信息丰富的悬停文本以增强用户交互
正确标注坐标轴并添加标题，以清晰传达数据
生成的图表允许用户交互式地探索客户年龄、消费和购买频率之间的关系，为营销团队提供有价值的见解。

## 【冷知识】

- Plotly 是一个开源图表库，允许你创建交互式、出版物质量的图表。
- 3D 散点图对于同时可视化三个变量之间的关系特别有用。
- 本示例中使用的 'Blues' 颜色标度只是 Plotly 中众多内置颜色标度之一。其他包括 'Viridis'、'Plasma'、'Inferno' 和 'Magma'。
- Plotly 图表可以轻松嵌入 Web 应用程序，使其非常适合创建仪表板。
- numpy.random.seed() 函数对于数据科学项目的可重复性至关重要，确保每次运行代码时都以相同的序列生成随机数。
- 在现实场景中，这种类型的可视化可以帮助识别客户细分或趋势，例如年长客户是否倾向于消费更多或购买更频繁。
- Plotly 允许广泛的自定义，包括添加下拉菜单、滑块和按钮以与图表交互的能力。

### 70. 使用 Plotly 进行客户满意度分析的 3D 曲面图

重要性★★★★☆
难度★★★☆☆

你是一家大型电子商务公司的数据分析师。
客户服务部门希望可视化客户满意度、产品价格和交货时间之间的关系。
他们认为这些因素对于改善整体客户体验至关重要。
你的任务是使用 Plotly 创建一个 3D 曲面图来表示这些数据。
x 轴应代表产品价格（范围从 $10 到 $100），y 轴应代表交货时间（范围从 1 到 10 天），z 轴应代表客户满意度评分（范围从 1 到 10）。
为 100 个具有不同价格和交货时间的产品生成样本数据，并分配随机的满意度评分。
然后，创建一个 3D 曲面图，清晰地展示客户满意度如何随价格和交货时间变化。
确保在你的可视化中包含适当的标签、标题和颜色标度。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd
np.random.seed(42)
product_prices = np.random.uniform(10, 100, 100)
delivery_times = np.random.randint(1, 11, 100)
satisfaction_scores = np.random.randint(1, 11, 100)
df = pd.DataFrame({'Price': product_prices, 'DeliveryTime': delivery_times, 'Satisfaction': satisfaction_scores})
```

### 【图表答案】

3D 曲面图：房产价格

![](img/80effc19d3cefe34248d5c16bd393fc1_406_0.png)

### 【代码答案】

```python
import numpy as np
import pandas as pd
import plotly.graph_objects as go
np.random.seed(42)
product_prices = np.random.uniform(10, 100, 100)
delivery_times = np.random.randint(1, 11, 100)
satisfaction_scores = np.random.randint(1, 11, 100)
df = pd.DataFrame({'Price': product_prices, 'DeliveryTime': delivery_times, 'Satisfaction': satisfaction_scores})
# 为 3D 曲面图创建数据透视表
pivot_table = df.pivot_table(values='Satisfaction', index='DeliveryTime', columns='Price', aggfunc=np.mean).sort_index(ascending=False)
# 创建 3D 曲面图
fig = go.Figure(data=[go.Surface(z=pivot_table.values,
                                x=pivot_table.columns, y=pivot_table.index)])
# 自定义布局
fig.update_layout(
    title='客户满意度 vs. 价格和交货时间',
    scene = dict(
        xaxis_title='价格 ($)',
        yaxis_title='交货时间 (天)',
        zaxis_title='满意度评分'
    ),
    width=800,
    height=800,
    margin=dict(r=20, b=10, l=10, t=40)
)
# 显示图表
fig.show()
```

此代码创建了一个 3D 曲面图，以可视化客户满意度、产品价格和交货时间之间的关系。

让我们分解数据处理和可视化步骤：

**数据生成：**
我们使用 NumPy 为 100 个产品生成随机数据。
产品价格范围从 $10 到 $100。
交货时间范围从 1 到 10 天。
满意度评分范围从 1 到 10。
我们创建一个 pandas DataFrame 来存储这些数据。

**数据处理：**
我们从 DataFrame 创建一个数据透视表。
数据透视表计算每个价格和交货时间组合的平均满意度评分。
这一步对于创建 3D 曲面图至关重要，因为它将数据转换为所需的格式。

**创建 3D 曲面图：**
我们使用 Plotly 的 graph_objects 模块来创建图表。
go.Surface() 函数用于创建 3D 曲面。
我们将数据透视表的值作为 z 参数传递，它代表曲面的高度。
x 和 y 参数分别设置为数据透视表的列（价格）和索引（交货时间）。

**自定义图表：**
我们使用 fig.update_layout() 来自定义图表的各个方面。
我们为整个图表设置一个标题。
我们为每个轴定义标签（x：价格，y：交货时间，z：满意度评分）。
我们设置图表的尺寸（宽度和高度）。
我们调整边距以确保图表在显示区域内良好适配。

**显示图表：**
最后，我们使用 fig.show() 来显示交互式 3D 曲面图。
此可视化使我们能够看到客户满意度如何随价格和交货时间的不同组合而变化。
x 轴代表产品价格，y 轴代表交货时间，z 轴（曲面的高度）代表平均满意度评分。
曲面的颜色渐变也有助于快速识别高满意度和低满意度的区域。
通过分析此图表，电子商务公司可以识别导致更高客户满意度的最佳价格点和交货时间。

例如，他们可能会注意到，对于价格较低且交货时间较短的商品，满意度通常较高，或者他们可能会发现可能为业务决策提供信息的意外模式。

### 【冷知识】

- 3D 曲面图对于可视化三个变量之间的关系特别有用，使其成为复杂数据分析任务的理想选择。
- Plotly 是一个开源图表库，可创建交互式、出版物质量的图表。它在创建基于 Web 的可视化方面特别受欢迎。
- pandas 中的 pivot_table 函数是重塑数据和计算聚合统计信息的强大工具，这通常是创建高级可视化所必需的。
- 在数据可视化中，颜色标度可以显著增强 3D 图表的可读性。Plotly 自动将颜色标度应用于曲面，使其更易于解释数据。
- 交互式 3D 图表允许用户旋转、缩放并悬停在数据点上，与静态 2D 图表相比，提供更具吸引力和信息丰富的体验。
- 处理真实数据时，在创建可视化之前处理缺失值和异常值非常重要，以确保数据的准确表示。
- 在电子商务中，理解价格、交货时间和客户满意度等因素之间的关系可以带来改进的业务策略和更高的客户忠诚度。

### 71. 使用 Plotly 创建 3D 折线图

重要性★★★★☆
难度★★★☆☆

你是一家物流公司的数据分析师。
你的任务是在 3D 空间中可视化一辆送货卡车随时间的移动。
卡车的坐标 (x, y, z) 随时间变化，你需要创建一个 3D 折线图来表示这种移动。
生成一段时间内卡车坐标的样本数据，并使用 Plotly 创建一个 3D 折线图。
确保图表有标注的坐标轴和标题。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd
# 生成样本数据
np.random.seed(0)
time = np.arange(0, 100, 1)
x = np.cumsum(np.random.randn(100))
y = np.cumsum(np.random.randn(100))
z = np.cumsum(np.random.randn(100))
# 创建 DataFrame
data = pd.DataFrame({'time': time, 'x': x, 'y': y, 'z': z})
```

## 【图表答案】

卡车运动的三维线图

![](img/80effc19d3cefe34248d5c16bd393fc1_411_0.png)

## 【代码答案】

```python
import numpy as np
import pandas as pd
import plotly.graph_objs as go
import plotly.express as px

# Generate sample data
np.random.seed(0)
time = np.arange(0, 100, 1)
x = np.cumsum(np.random.randn(100))
y = np.cumsum(np.random.randn(100))
z = np.cumsum(np.random.randn(100))

# Create a DataFrame
data = pd.DataFrame({'time': time, 'x': x, 'y': y, 'z': z})

# Create the 3D line plot
fig = go.Figure()
fig.add_trace(go.Scatter3d(x=data['x'], y=data['y'],
    z=data['z'], mode='lines', name='Truck Movement'))
fig.update_layout(title='3D Line Plot of Truck Movement',
    scene=dict(xaxis_title='X Coordinate', yaxis_title='Y Coordinate', zaxis_title='Z Coordinate'))
fig.show()
```

首先，我们使用NumPy生成卡车坐标的样本数据。我们使用`np.random.seed(0)`来确保每次代码运行时的随机性一致。然后，我们为时间变量创建一个数组，并使用`np.cumsum(np.random.randn(100))`为x、y和z坐标生成随机数的累积和。这为我们提供了卡车在三维空间中的轨迹。接下来，我们将这些数据存储在pandas DataFrame中，以便于处理和绘图。DataFrame包含时间、x、y和z列。使用Plotly，我们创建一个三维散点图，并用线连接各点以表示卡车的运动。我们使用`go.Scatter3d`创建三维线图，并使用`fig.update_layout`为坐标轴和图表本身添加标题。最后，我们使用`fig.show()`显示图表。

【小知识】
Plotly是一个交互式绘图库，支持多种图表类型，包括三维图，这使得它对于以更直观的方式可视化复杂数据非常有用。`np.cumsum`函数常用于时间序列分析，计算元素的累积和，可以表示随时间变化的累计总量或累积值。

### 72. 三维网格图可视化

重要性 ★★★★☆
难度 ★★★☆☆

你是一家地形研究公司的数据分析师。你的团队已经收集了特定区域的高程数据，你需要使用Plotly将这些数据可视化为三维网格图。你的目标是生成一个三维网格图，其中x和y坐标代表地理位置，z坐标代表高程。以编程方式生成数据，并使用Plotly创建三维网格图进行可视化。

【数据生成代码示例】

```python
import numpy as np
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
x, y = np.meshgrid(x, y)
z = np.sin(np.sqrt(x + y))
```

## 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_414_0.png)

## 【代码答案】

```python
import plotly.graph_objects as go
import numpy as np

x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
x, y = np.meshgrid(x, y)
z = np.sin(np.sqrt(x + y))

mesh = go.Mesh3d(x=x.flatten(), y=y.flatten(),
    z=z.flatten(), color='lightblue', opacity=0.50)
fig = go.Figure(data=[mesh])
fig.update_layout(scene=dict(zaxis=dict(nticks=4, range=[-1,1])))
fig.show()
```

这个任务涉及使用流行的数据可视化库Plotly创建三维网格图。首先，我们生成数据。我们使用numpy创建一个x和y值的网格，范围从-5到5，每个方向有50个点。然后，我们使用函数`z = sin(sqrt(x^2 + y^2))`计算z值，这给出了一个波浪状的表面。这模拟了特定区域的高程数据。为了可视化，我们使用Plotly。我们导入必要的模块，并使用`go.Mesh3d`生成三维网格图。该函数接受x、y和z坐标作为输入，并在三维空间中绘制它们。我们将x、y和z数组展平，转换为一维数组，这是`go.Mesh3d`所需的格式。我们还设置了网格的颜色和透明度。最后，我们使用`go.Figure`创建一个图形对象，并将网格数据添加到其中。我们更新布局以调整z轴刻度和范围，确保图表正确显示。然后使用`fig.show()`显示图表。这个练习对于理解如何处理和可视化三维数据至关重要，这是地形学和其他科学研究中的常见任务。

## 【小知识】

- Plotly的Mesh3d对于可视化三维表面和结构特别有用，这在地质学、气象学和工程学等领域至关重要。
- 函数`z = sin(sqrt(x^2 + y^2))`常用于可视化中，以创建美观的波浪状图案，模拟真实世界的地形。
- Plotly建立在D3.js之上，提供了高级接口来创建交互式和出版级质量的图形表示。

### 73. 使用Plotly创建三维体积图进行数据可视化

重要性 ★★★★☆
难度 ★★★☆☆

你是一家制药公司的数据分析师。公司开发了一种新药，并希望将其在人体三维模型不同部位的浓度可视化。你的任务是使用Plotly创建一个三维体积图来表示这些数据。数据表示人体躯干三维网格中的药物浓度水平，尺寸为20x20x20。网格中的每个点都有一个x、y和z坐标，以及相应的药物浓度值。你的目标是：
- 生成表示三维网格中药物浓度的样本数据。
- 使用Plotly创建一个三维体积图来可视化这些数据。
- 使用适当的标签、标题和颜色比例尺自定义图表。
- 确保图表是交互式的，允许用户旋转和缩放三维模型。

请编写Python代码来完成这些任务，重点关注数据处理和可视化技术。确保在代码中包含数据生成步骤。

【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
x, y, z = np.mgrid[0:20:20j, 0:20:20j, 0:20:20j]

# Generate random concentration values
values = np.random.rand(20, 20, 20) * 100

# Simulate higher concentration in the center
center = (10, 10, 10)
distance = np.sqrt((x - center)**2 + (y - center)**2 + (z - center)**2)
values = values * (1 / (1 + distance/10))
```

## 【图表答案】

脑部扫描的三维体积图

![](img/80effc19d3cefe34248d5c16bd393fc1_418_0.png)

## 【代码答案】

```python
import numpy as np
import plotly.graph_objects as go

np.random.seed(42)
x, y, z = np.mgrid[0:20:20j, 0:20:20j, 0:20:20j]

# Generate random concentration values
values = np.random.rand(20, 20, 20) * 100

# Simulate higher concentration in the center
center = (10, 10, 10)
distance = np.sqrt((x - center)**2 + (y - center)**2 + (z - center)**2)
values = values * (1 / (1 + distance/10))

# Create 3D volume plot
fig = go.Figure(data=go.Volume(
    x=x.flatten(),
    y=y.flatten(),
    z=z.flatten(),
    value=values.flatten(),
    isomin=0,
    isomax=100,
    opacity=0.1,
    surface_count=25,
    colorscale='Viridis'
))

# Customize the plot
fig.update_layout(
    title='Drug Concentration in Human Torso',
    scene=dict(
        xaxis_title='X Axis',
        yaxis_title='Y Axis',
        zaxis_title='Z Axis'
    ),
    width=700,
    margin=dict(r=20, b=10, l=10, t=40)
)

# Show the plot
fig.show()
```

这段代码使用Plotly创建了一个三维体积图，以可视化人体躯干中的药物浓度。让我们分解关键组件并解释所使用的数据处理和可视化技术：

数据生成：
我们使用NumPy的`mgrid`函数创建三个三维数组（x, y, z），表示一个20x20x20的网格。使用`np.random.rand()`生成随机浓度值，并乘以100进行缩放。为了模拟中心浓度较高，我们计算每个点到中心的距离，并相应地调整数值。

导入库：
我们导入NumPy用于数据处理，导入Plotly的graph_objects用于创建三维体积图。

创建三维体积图：
我们使用`go.Volume()`创建三维体积图。x、y和z数组被展平为一维数组，这是Plotly所要求的。`value`参数接受展平后的浓度值。`isomin`和`isomax`设置等值面值的范围。`opacity`控制体积的透明度。`surface_count`确定等值面的数量。`colorscale`设置图表的颜色方案（此处为Viridis）。

自定义图表：
`fig.update_layout()`用于自定义图表的外观。我们为图表设置标题，并为每个坐标轴设置标签。调整了图表的尺寸和边距以获得更好的可见性。

显示图表：
`fig.show()`渲染交互式三维图。这种可视化技术允许直观地表示三维数据，使得更容易理解药物在模拟躯干中的分布情况。图表的交互性允许用户旋转、缩放和从不同角度探索数据，提供了

## 【趣味知识】

-   三维体积图在医学成像、地质勘探和流体动力学模拟中特别有用。
-   本示例中使用的Viridis色阶旨在实现感知均匀且对色盲友好。
-   Plotly的三维绘图功能基于WebGL构建，可在网页协作环境中流畅渲染复杂的三维可视化。
-   体积图中的`surface_count`参数决定了可视化的细节程度。更高的值提供更多细节，但可能会减慢渲染速度。
-   不透明度设置在三维体积图中至关重要。较低的不透明度允许查看者看到内部结构，而较高的不透明度则强调表面特征。
-   除了体积图，Plotly还支持多种三维图类型，包括曲面图、散点图和网格图，每种类型都适用于不同类型的三维数据可视化。

### 74. 使用Plotly创建三维锥形图以进行销售数据可视化

重要性 ★★★★☆
难度 ★★★☆☆

你是一家跨国零售公司的数据分析师。公司希望使用三维锥形图来可视化其在不同国家和产品类别的销售数据。
你的任务是创建一个Python脚本，使用Plotly生成一个三维锥形图来表示销售数据。
该图应具有以下特征：
x轴代表不同的国家。
y轴代表各种产品类别。
z轴（锥体的高度）代表销售量。
锥体的颜色应表示利润率（使用从红色（低利润率）到绿色（高利润率）的色阶）。
创建一个函数，为5个国家、4个产品类别生成随机销售量和利润率的样本数据。
然后，使用这些数据通过Plotly创建三维锥形图。
确保包含适当的标签、标题和利润率的颜色条。

### 【数据生成代码示例】

```python
import numpy as np
np.random.seed(42)
countries = ['USA', 'China', 'Germany', 'Japan', 'Brazil']
categories = ['Electronics', 'Clothing', 'Food', 'Home Goods']
generate_data = lambda: [
    [country, category, np.random.randint(1000, 10000),
     np.random.uniform(0.05, 0.3)]
    for country in countries
    for category in categories
]
data = generate_data()
```

### 【图表答案】

分支销售业绩三维锥形图

![](img/80effc19d3cefe34248d5c16bd393fc1_424_0.png)

### 【代码答案】

```python
import numpy as np
import plotly.graph_objects as go
np.random.seed(42)
countries = ['USA', 'China', 'Germany', 'Japan', 'Brazil']
categories = ['Electronics', 'Clothing', 'Food', 'Home Goods']
generate_data = lambda: [
    [country, category, np.random.randint(1000, 10000),
     np.random.uniform(0.05, 0.3)]
    for country in countries
    for category in categories
]
data = generate_data()
# 提取用于绘图的数据
x, y, z, colors = zip(*[
    (countries.index(d[0]), categories.index(d[1]), d[2], d[3])
    for d in data
])
# 创建三维锥形图
fig = go.Figure(data=[go.Cone(
    x=x,
    y=y,
    z=z,
    u=np.zeros_like(z),
    v=np.zeros_like(z),
    w=z,
    colorscale='RdYlGn',
    colorbar=dict(title='利润率'),
    showscale=True,
    sizeref=0.5,
    colorbar_title_side='right',
    hoverinfo='text',
    text=[f'国家: {d[0]}<br>类别: {d[1]}<br>销量: {d[2]}<br>利润率: {d[3]:.2f}' for d in data]
)])
# 自定义布局
fig.update_layout(
    scene=dict(
        xaxis_title='国家',
        yaxis_title='产品类别',
        zaxis_title='销售量',
        xaxis_ticktext=countries,
        xaxis_tickvals=list(range(len(countries))),
        yaxis_ticktext=categories,
        yaxis_tickvals=list(range(len(categories))),
    ),
    title='按国家和产品类别划分的销售数据三维锥形图'
)
# 显示图表
fig.show()
```

此代码使用Plotly创建了一个三维锥形图，以可视化不同国家和产品类别的销售数据。

让我们分解代码并解释其关键组件：

**数据生成：**
我们使用NumPy生成用于可视化的随机样本数据。
`generate_data`函数创建了一个数据点列表，每个数据点包含一个国家、产品类别、销售量和利润率。
我们使用列表推导式和lambda函数来高效地创建这些数据。

**数据提取：**
我们使用`zip`函数和列表推导式从生成的数据集中提取必要的数据。
x和y值分别转换为国家和类别列表的索引，以便在图上正确定位锥体。
z值代表销售量，它将决定锥体的高度。
colors值代表利润率，它将决定锥体的颜色。

**创建三维锥形图：**
我们使用`go.Figure()`创建一个新的Plotly图形。
`go.Cone()`函数用于创建锥形图。
我们设置x、y和z参数来定位锥体。
u和v参数设置为零，而w设置为z，使锥体指向上方。
我们使用'RdYlGn'色阶，它从红色（低值）到绿色（高值），代表利润率。
`sizeref`参数用于调整锥体的大小。
我们使用`text`参数添加悬停信息，当鼠标悬停在锥体上时，会显示每个锥体的详细信息。

**自定义布局：**
我们使用`fig.update_layout()`来自定义图表的外观。
我们设置轴标题，并自定义刻度标签以显示国家名称和产品类别，而不是数字索引。
我们为整个图表添加标题。

**显示图表：**
最后，我们使用`fig.show()`来显示交互式三维锥形图。
此可视化允许轻松比较不同国家和产品类别的销售量，同时通过锥体的颜色提供利润率信息。
Plotly的交互性允许用户旋转图表、放大/缩小，并将鼠标悬停在锥体上以获取详细信息。

### 【趣味知识】

-   三维锥形图对于可视化方向数据或具有大小和方向的数据特别有用。
-   Plotly是一个开源图形库，可以轻松创建交互式、出版物质量的图表。
-   本示例中使用的'RdYlGn'色阶是一种发散色阶，对于突出数据中的极端值非常有效。
-   Python中的Lambda函数是小型匿名函数，可以有任意数量的参数，但只能有一个表达式。
-   列表推导式提供了一种在Python中创建列表的简洁方式，通常取代了对传统循环的需求。
-   NumPy库是Python科学计算的基础，支持大型多维数组和矩阵。
-   在处理三维可视化时，考虑信息密度和可读性之间的平衡非常重要。

### 75. 使用Plotly创建三维流线图

重要性 ★★★★☆
难度 ★★★☆☆

一家气象研究公司需要在三维空间中可视化风流，以分析特定区域周围的风模式。
你提供了x、y和z坐标的样本风速数据。
你的任务是使用Plotly创建一个三维流线图来可视化这些风模式。
生成风速的合成数据并创建三维流线图。
确保你的代码正确处理数据并显示图表。

### 【数据生成代码示例】

```python
import numpy as np
# 为三维空间生成网格点
x, y, z = np.meshgrid(np.linspace(-10, 10, 30),
                       np.linspace(-10, 10, 30), np.linspace(-10, 10, 30))
# 将风速分量定义为x、y、z的函数
u = -1 - x + y + z
v = 1 + x - y - z
w = 1 + x + y - z**2
```

### 【图表答案】

涡轮叶片周围气流的三维流线图

![](img/80effc19d3cefe34248d5c16bd393fc1_430_0.png)

### 【代码答案】

```python
import numpy as np
import plotly.graph_objects as go
# 为三维空间生成网格点
x, y, z = np.meshgrid(np.linspace(-10, 10, 30),
                       np.linspace(-10, 10, 30), np.linspace(-10, 10, 30))
# 将风速分量定义为x、y、z的函数
u = -1 - x + y + z
v = 1 + x - y - z
w = 1 + x + y - z**2
# 创建流线图
fig = go.Figure(data=go.Streamline(x=x.flatten(),
                                   y=y.flatten(), z=z.flatten(), u=u.flatten(), v=v.flatten(),
                                   w=w.flatten(), starts=dict(x=0, y=0, z=0)))
# 更新布局以获得更好的可视化效果
```

### 76. 使用 Plotly 创建 3D 箱线图

重要性 ★★★☆☆
难度 ★★★☆☆

你是一家房地产公司的数据分析师。你的任务是在 3D 图中可视化不同地区房产价格的分布情况。此可视化将帮助利益相关者理解价格不仅在不同地区之间存在差异，而且与房产类型和建造年份也有关。为此，请使用 Plotly 创建一个 3D 箱线图。生成房产价格、地区、房产类型和建造年份的样本数据。然后，编写代码生成一个 3D 箱线图，以展示价格在这些维度上的分布。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
## Generate sample data for regions, property types,
## years, and prices
regions = ['North', 'South', 'East', 'West']
property_types = ['House', 'Apartment', 'Condo']
years = np.arange(2000, 2021)
## Creating a DataFrame with random data
np.random.seed(42)
data = {
    'Region': np.random.choice(regions, 100),
    'Property_Type': np.random.choice(property_types, 100),
    'Year': np.random.choice(years, 100),
    'Price': np.random.uniform(100000, 500000, 100)
}
df = pd.DataFrame(data)
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_434_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import plotly.express as px
## Generate sample data for regions, property types,
## years, and prices
regions = ['North', 'South', 'East', 'West']
property_types = ['House', 'Apartment', 'Condo']
years = np.arange(2000, 2021)
## Creating a DataFrame with random data
np.random.seed(42)
data = {
    'Region': np.random.choice(regions, 100),
    'Property_Type': np.random.choice(property_types, 100),
    'Year': np.random.choice(years, 100),
    'Price': np.random.uniform(100000, 500000, 100)
}
df = pd.DataFrame(data)
## Create a 3D box plot
fig = px.box(df, x='Region', y='Price', color='Property_Type',
             animation_frame='Year')
fig.show()
```

要使用 Plotly 创建 3D 箱线图，我们首先导入必要的库：用于数据处理的 pandas、用于生成随机数据的 numpy，以及用于可视化的 plotly.express。

首先，我们定义数据的类别：地区、房产类型和年份。我们使用 numpy 创建一个从 2000 年到 2020 年的年份数组。接下来，我们为 100 条记录生成随机数据。地区和房产类型从各自的列表中随机选择，年份从定义的数组中随机选择。价格生成为 100,000 到 500,000 之间的随机浮点数。然后将这些数据存储在 pandas DataFrame 中。

可视化使用 Plotly Express 的 `px.box` 函数创建。此函数用于创建箱线图，显示数据集的分布。我们将 'Region' 设置为 x 轴，'Price' 设置为 y 轴，'Property_Type' 设置为颜色维度。将 `animation_frame` 参数设置为 'Year'，以创建显示价格分布随时间变化的动画。最终的图表使用 `fig.show()` 显示。

此练习对于学习如何在 pandas 中处理数据、生成随机样本数据以及使用 Plotly 创建交互式可视化非常有价值。3D 方面是通过使用不同维度（x、y、颜色和 animation_frame）来表示数据实现的，从而提供了数据集的全面视图。

### 【小知识】

- Plotly Express 是 Plotly 的高级接口，可以轻松使用简单命令创建复杂的可视化。
- 箱线图对于识别异常值和理解数据分布很有用。它们显示数据集的中位数、四分位数和潜在的异常值。
- 可视化中的动画有助于显示随时间或其他连续变量的变化，使趋势和模式更加明显。
- 在箱线图中，方框代表四分位距（IQR），其中包含 50% 的数据点，方框内的线是中位数，“须”延伸到距离四分位数 1.5 倍 IQR 范围内的最小值和最大值。超出此范围的点被视为异常值。

### 77. 使用 Plotly 创建 3D 小提琴图

重要性 ★★★☆☆
难度 ★★★★☆

你是一家金融服务公司的数据分析师。你被要求可视化三个不同部门的年收入分布：销售部、市场部和开发部。使用 3D 小提琴图来表示每个部门的收入分布。数据集包含每个部门的 200 个数据点。在代码中创建必要的数据，并使用 Plotly 生成图表。确保图表清晰区分各部门，并提供对收入分布的洞察。

### 【数据生成代码示例】

```python
import numpy as np
import pandas as pd
import plotly.graph_objects as go
# Generate random data for the example
departments = ['Sales', 'Marketing', 'Development']
data = pd.DataFrame({
    'Department': np.repeat(departments, 200),
    'Income': np.concatenate([np.random.normal(loc, 5000,
        200) for loc in [70000, 60000, 80000]])
})
```

### 【图表答案】

按部门划分的收入 3D 小提琴图

![](img/80effc19d3cefe34248d5c16bd393fc1_438_0.png)

### 【代码答案】

```python
import numpy as np
import pandas as pd
import plotly.graph_objects as go
# Generate random data for the example
departments = ['Sales', 'Marketing', 'Development']
data = pd.DataFrame({
    'Department': np.repeat(departments, 200),
    'Income': np.concatenate([np.random.normal(loc, 5000,
        200) for loc in [70000, 60000, 80000]])
})
# Create the 3D violin plot
fig = go.Figure(data=[
    go.Violin(x=data['Department'][data['Department'] == dept],
              y=data['Income'][data['Department'] == dept],
              name=dept,
              box_visible=True,
              meanline_visible=True)
    for dept in departments
])
# Customize the layout of the plot
fig.update_layout(title='3D Violin Plot of Incomes by Department',
                  xaxis_title='Department',
                  yaxis_title='Income',
                  width=800,
                  height=600)
fig.show()
```

首先，代码生成必要的数据。使用 numpy 和 pandas，它创建了一个包含销售部、市场部和开发部每个部门 200 个收入值的数据集。每个部门的收入值围绕指定均值呈正态分布，标准差为 5000。接下来，代码使用 plotly.graph_objects 创建 3D 小提琴图。`go.Figure` 函数用于创建图形对象，`go.Violin` 用于为每个部门创建小提琴图。对于每个部门，x 值对应部门名称，y 值对应收入值。`box_visible` 参数在小提琴图内部添加一个箱线图，而 `meanline_visible` 则添加一条表示分布均值的线。最后，`fig.update_layout` 方法用于自定义图表的布局，设置标题和轴标签，并调整图表的大小。调用 `fig.show` 方法来显示图表。

## 【小知识】

- 小提琴图是一种绘制数值数据的方法，可以理解为箱线图和核密度图的结合。
- 小提琴图在 y 轴上给定值处的宽度代表了数据在该值处的密度。
- 3D 小提琴图可以更全面地展示不同类别间的数据分布，使其在同时比较多个分布时非常有用。
- Plotly 是一个功能强大且灵活的绘图库，可以创建交互式图表，使其成为 Python 中数据可视化的热门选择。

### 78. 3D 平行坐标图

重要性 ★★★☆☆
难度 ★★★☆☆

你是一家汽车制造公司的数据分析师。公司希望可视化不同车型在各项指标上的表现，以识别趋势和异常值。你的任务是创建一个 3D 平行坐标图，根据马力、重量、加速性能和燃油效率等性能指标来比较这些车型。在代码中生成样本数据并绘制图表。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
# Generate sample data
np.random.seed(0)
car_models = ['Model ' + str(i) for i in range(1, 11)]
horsepower = np.random.randint(100, 400, size=10)
weight = np.random.randint(1000, 4000, size=10)
acceleration = np.random.uniform(5, 15, size=10)
fuel_efficiency = np.random.uniform(10, 30, size=10)
# Create a DataFrame
df = pd.DataFrame({
    'Car Model': car_models,
    'Horsepower': horsepower,
    'Weight': weight,
    'Acceleration': acceleration,
    'Fuel Efficiency': fuel_efficiency
})
```

### 【图表答案】

![](img/80effc19d3cefe34248d5c16bd393fc1_443_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import plotly.express as px
# Generate sample data
np.random.seed(0)
car_models = ['Model ' + str(i) for i in range(1, 11)]
horsepower = np.random.randint(100, 400, size=10)
weight = np.random.randint(1000, 4000, size=10)
acceleration = np.random.uniform(5, 15, size=10)
fuel_efficiency = np.random.uniform(10, 30, size=10)
# Create a DataFrame
df = pd.DataFrame({
    'Car Model': car_models,
    'Horsepower': horsepower,
    'Weight': weight,
    'Acceleration': acceleration,
    'Fuel Efficiency': fuel_efficiency
})
# Plot the 3D Parallel Coordinates Plot
fig = px.parallel_coordinates(df,
    dimensions=['Horsepower', 'Weight', 'Acceleration', 'Fuel Efficiency'],
    color='Horsepower',
    labels={
        'Horsepower': 'Horsepower',
        'Weight': 'Weight',
        'Acceleration': 'Acceleration',
        'Fuel Efficiency': 'Fuel Efficiency'
    },
    color_continuous_scale=px.colors.diverging.Tealrose,
    color_continuous_midpoint=df['Horsepower'].mean()
)
fig.show()
```

该任务涉及使用 Plotly 创建一个 3D 平行坐标图，以根据马力、重量、加速性能和燃油效率等各种性能指标来比较不同的车型。
首先，你生成样本数据。你使用 numpy 为各项指标创建随机值数组，并使用 pandas 将它们组合成一个 DataFrame。
DataFrame `df` 的结构包含 'Car Model'、'Horsepower'、'Weight'、'Acceleration' 和 'Fuel Efficiency' 列。
每一行代表一个不同的车型及其对应的性能指标。

接下来，你使用 Plotly Express 创建 3D 平行坐标图。调用 `px.parallel_coordinates` 函数，传入 DataFrame `df` 和指定要绘制指标的 `dimensions` 参数。
`color` 参数设置为 'Horsepower'，以便根据马力值为线条着色。`labels` 字典为坐标轴提供了可读的标签。`color_continuous_scale` 设置为 `px.colors.diverging.Tealrose` 以使用发散色标，`color_continuous_midpoint` 设置为平均马力以使颜色渐变居中。
最后，调用 `fig.show()` 来显示图表。这种可视化有助于识别不同车型在多个指标上的性能趋势和异常值。

### 【小知识】

- 平行坐标图对于多变量数据分析特别有用，允许在二维平面中可视化高维数据集。
- Plotly Express 是 Plotly 的高级接口，它通过简洁且富有表现力的语法简化了复杂可视化的创建。
- Plotly 中的 `color_continuous_scale` 参数允许自定义颜色渐变，增强了图表的视觉吸引力和可解释性。

### 79. 使用 Plotly 绘制 3D 安德鲁斯曲线图

重要性 ★★★★☆
难度 ★★★☆☆

你是一名数据分析师，为一家希望可视化高维数据以识别模式和关系的公司工作。你的任务是使用 Plotly 创建一个 3D 安德鲁斯曲线图，以帮助可视化这些模式。为此，你将生成一个具有多个特征的样本数据集，然后创建 3D 安德鲁斯曲线图。该数据集应至少包含 5 个特征和 50 行。编写 Python 代码来生成样本数据并使用 Plotly 创建 3D 安德鲁斯曲线图。

### 【数据生成代码示例】

```python
import pandas as pd
import numpy as np
# Create sample data
np.random.seed(0)
data = np.random.rand(50, 5)
columns = ['Feature1', 'Feature2', 'Feature3', 'Feature4', 'Feature5']
df = pd.DataFrame(data, columns=columns)
```

### 【图表答案】

3D 安德鲁斯曲线图

![](img/80effc19d3cefe34248d5c16bd393fc1_447_0.png)

### 【代码答案】

```python
import pandas as pd
import numpy as np
import plotly.express as px
# Create sample data
np.random.seed(0)
data = np.random.rand(50, 5)
columns = ['Feature1', 'Feature2', 'Feature3', 'Feature4', 'Feature5']
df = pd.DataFrame(data, columns=columns)
# Create 3D Andrews Curves plot
fig = px.line_3d(df, x='Feature1', y='Feature2',
    z='Feature3', color='Feature4')
fig.show()
```

要使用 Plotly 创建 3D 安德鲁斯曲线图，你首先需要生成一个样本数据集。这可以使用 NumPy 创建随机数据，并使用 Pandas 将其结构化为 DataFrame 来完成。在这个例子中，我们生成了一个包含 50 行和 5 个特征的数据集。
接下来，我们使用 Plotly Express 创建 3D 安德鲁斯曲线图。Plotly Express 是 Plotly 的高级接口，它简化了创建复杂可视化的过程。`px.line_3d` 函数用于创建 3D 折线图。我们使用数据集中的特征指定 x、y 和 z 轴，并使用另一个特征为线条着色。这有助于以更易理解的方式可视化高维数据。
然后调用 `fig.show()` 函数来显示图表。此图表将有助于识别高维数据中的模式和关系，从而更容易得出见解。

### 【小知识】

- 安德鲁斯曲线是一种通过将高维数据转换为连续函数来可视化它们的方法。这种方法有助于识别数据中的聚类和异常值。
- Plotly 是一个交互式绘图库，可以使用最少的代码轻松创建复杂的可视化。它支持广泛的图表类型，并且高度可定制。
- 使用 3D 图表有时可以通过提供额外的视角，更容易理解具有三个以上维度的数据之间的关系。然而，它们也可能比 2D 图表更难解释。

## 第四章 请求审阅评价

感谢您花时间阅读本书。我希望这 100 个关于 Python 数据操作和可视化的练习既信息丰富又令人愉快。每个练习都经过精心设计，通过提供源代码以及结果的详细解释和图表来增强您的理解。您的反馈对我来说极其宝贵。无论您觉得练习是否有帮助、解释是否清晰，或者您觉得哪些方面可以改进，我都非常乐意听取您的意见。像您这样的读者的评论和反馈帮助我改进并塑造未来的项目。如果您喜欢这本书，或者它未能达到您的预期，请分享您的想法。即使您时间紧迫，一个快速的星级评分也会意义重大。我会阅读每一条评论，并将您的反馈铭记于心，用它来完善我的工作并开发更好地满足您需求的新内容。您的见解和建议不仅受欢迎，而且至关重要。无论是您希望看到探讨的新主题，还是对练习和解释的具体改进，我都在这里倾听并向您学习。我们之间的这种对话帮助我创建更符合您需求和期望的资源。再次感谢您的时间和支持。我期待收到您的来信，并希望未来能通过更多书籍与您再次相遇。
您在Python数据处理与可视化的旅程才刚刚开始，我很荣幸能成为其中的一部分。
祝您编程愉快，下次再见！

## 附录：执行环境

在本电子书中，我们将使用Google Colab来运行Python代码。Google Colab是一个免费的Python执行环境，可在您的浏览器中运行。以下是使用Google Colab执行Python代码的步骤。

**使用Google账户登录**
首先，登录您的Google账户。如果您还没有账户，需要创建一个新账户。

**访问Google Colab**
打开您的网络浏览器，访问以下网址：http://colab.research.google.com

**创建新笔记本**
当Google Colab主页出现后，点击“新建笔记本”按钮。这将创建一个新的Python笔记本。

**输入Python代码**
在笔记本的单元格中输入Python代码。例如，输入以下简单代码：
`print("Hello, Google Colab!")`

**运行代码**
要运行代码，请点击代码单元格左侧的播放按钮（▶），或选择单元格后按Shift+Enter。

**检查执行结果**
如果代码运行成功，结果将显示在单元格下方。在上面的例子中，将显示“Hello, Google Colab!”。

**保存笔记本**
要保存笔记本，请从屏幕顶部的“文件”菜单中选择“保存到云端硬盘”。笔记本将保存到您的Google云端硬盘。

**安装库**
如果您需要任何Python库，请在单元格中输入以下内容并运行：
`!pip install library-name`
例如，要安装numpy，请执行以下操作：
`!pip install numpy`

**打开现有笔记本**
要打开现有笔记本，请从Google云端硬盘中选择笔记本，或从Colab的“文件”菜单中选择“打开笔记本”。

这些就是在Google Colab上运行Python代码的步骤。通过这些步骤，您可以轻松使用云端的Python执行环境。