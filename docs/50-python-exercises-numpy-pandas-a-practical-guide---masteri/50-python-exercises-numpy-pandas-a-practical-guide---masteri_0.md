
![](img/image_rsrc1JG.jpg)

# 50 个 Python 练习：NumPy 与 Pandas

实用指南 - 掌握数据框、数据操作与图表创建

Daniel Christofis

## 目录

标题页

简要说明

引言

安装所需库

项目 1：Pandas 与 NumPy 基础入门

项目 2：数据筛选与排序

项目 3：数据分组与聚合

项目 4：数据清洗与探索

项目 5：数据合并、连接与拼接

项目 6：数据可视化与描述性统计

项目 7：Pandas 高级函数与技巧

项目 8：特征工程与选择项目

项目 1 解答

项目 2 解答

项目 3 解答

项目 4 解答

项目 5 解答

项目 6 解答

项目 7 解答

项目 8 解答

## 简要说明

我们希望您享受最近从亚马逊购买的商品！我们想借此机会善意提醒您，为您购买的产品留下评论非常重要。您的反馈对我们和其他潜在买家都极其宝贵。

通过分享您对产品的想法和体验，您能帮助他人做出明智的决定。您的评论可以成为其他客户的指路明灯，确保他们选择最适合自身需求的产品。

如果您能抽出几分钟时间撰写一篇诚实的评论，我们将不胜感激。您的反馈有助于我们改进产品和服务，实现多方共赢。

感谢您成为尊贵的客户，并考虑撰写评论。我们真心感谢您的支持。

介绍我的个人博客。保持联系！

[`premiumbookself.wordpress.com/`](https://premiumbookself.wordpress.com/)

![黑色背景上的二维码，自动生成描述](img/image_rsrc1JH.jpg)![](img/image_rsrc1JJ.jpg)![](img/image_rsrc1JK.jpg)![](img/image_rsrc1JM.jpg)![](img/image_rsrc1JN.jpg)

## 引言

在数据研究的广阔领域中，NumPy 和 Pandas 已成为 Python 数据环境的王者。这些库不仅让专业人士能够轻松管理和操作数据，也让新手能够轻松、直观地深入数据分析领域。《50 个 Python 练习：NumPy 与 Pandas》经过精心设计，旨在让您体验真实世界的问题，锻炼您的问题解决能力，并磨练您的编程技巧。

本书提供了广泛的活动，分为八个项目。每个项目专注于一个独特的主题，将您从数据操作的基础知识带入特征工程的深度。

## 项目 1：Pandas 与 NumPy 基础入门

掌握数据处理的基础。深入从加载数据集到基本计算的任务，为更高级的项目奠定基础。

## 项目 2：数据筛选与排序

学习如何筛选数据并以有意义的方式呈现。本节强调结构化和组织数据以进行更好分析的重要性。

## 项目 3：数据分组与聚合

更深入地探究数据，将其分解为有意义的组，并提取可用于驱动业务决策或支持数据模型的聚合洞察。

## 项目 4：数据清洗与探索

每位数据科学家都知道原始数据通常很杂乱。在这里，我们承担清洗、转换和探索数据集的关键任务，为后续分析或建模做好准备。

### 项目 5：数据合并、连接与拼接

数据并不总是以单一、整洁的包形式出现。探索如何组合数据集，无论是将它们堆叠起来，还是基于共同属性进行连接。

### 项目 6：数据可视化与描述性统计

图片通常比数字更有说服力。深入数据可视化的艺术与科学，同时运用描述性统计来捕捉数据集的精髓。

### 项目 7：Pandas 高级函数与技巧

进入高级数据操作的领域。本节深入探讨 Pandas 提供的一些更复杂的功能，这些功能可以极大地简化您的数据处理工作流程。

### 项目 8：特征工程与选择

在机器学习和预测建模的世界中，您提供给模型的特征至关重要。掌握制作、选择和转换特征的艺术，以提升后续模型的性能。

## 安装所需库

在开始练习之前，确保您已安装所有必需的库至关重要。本书主要利用 NumPy 和 Pandas 的强大功能，以及一些用于特定任务的额外库。

要安装必要的库，您可以使用 Python 的包管理器`pip`。只需打开您的终端或命令提示符，输入以下命令：

![带有白色文本的黑色屏幕，自动生成描述](img/image_rsrc1JP.jpg)

安装完成后，您就可以开始《50 个 Python 练习：NumPy 与 Pandas》的精彩旅程了。编码愉快！

## 项目 1：Pandas 与 NumPy 基础入门

导入'NumPy'和'Pandas'库，以及来自 seaborn 的'Titanic'数据集。

```python
import seaborn as sns
import numpy as np
import pandas as pd
titanic = sns.load_dataset('titanic')
```

1-1. 使用 Seaborn 加载 Titanic 数据集并显示前 5 行。

1-2. 显示数据集的最后 5 行。

1-3. 获取每列的数据类型。

1-4. 将'sex'列转换为分类类型。

1-5. 计算'fare'列的总和。

1-6. 获取'age'列的均值和标准差。

1-7. 从 Titanic 数据框的'age'列创建一个 NumPy 数组。

## 项目 2：数据筛选与排序

导入'NumPy'和'Pandas'库，以及来自 seaborn 的'Titanic'数据集。

```python
import seaborn as sns
import numpy as np
import pandas as pd
titanic = sns.load_dataset('titanic')
```

2-1. 筛选出'age'列值缺失的行。

2-2. 检索年龄大于 50 的行。

2-3. 基于多个条件筛选数据（例如，年龄 > 30 且 'sex' 为 'female'）。

2-4. 按'fare'列升序对数据集进行排序。

2-5. 按多列对数据集进行排序（例如，先按'class'，然后按'age'）。

2-6. 排序后重置数据框的索引。

2-7. 查找并显示'embarked'列值为'C'（瑟堡）且'fare'在 90 百分位数内的行。

## 项目 3：数据分组与聚合

导入'Pandas'库，以及来自 seaborn 的'iris'数据集。

```python
import pandas as pd
import seaborn as sns
iris = sns.load_dataset('iris')
```

3-1：显示数据集的前 5 行。

3-2：获取数据集中每个数值列的描述（计数、均值、标准差、最小值、最大值）。

3-3：按'species'列对数据集进行分组，并获取每个物种每列的平均值。

3-4：哪个物种的平均花萼长度最高？

3-5：筛选出'setosa'物种的数据集。该物种的'petal_width'列有多少个唯一值，每个唯一值的计数是多少？

3-6：识别花瓣宽度最大的物种。此外，找到其对应的平均花萼宽度。

3-7：创建一个以物种为行的数据透视表。该表应显示每个物种的平均花瓣长度和花萼长度。

## 项目 4：数据清洗与探索

数据集：

```python
import seaborn as sns
import pandas as pd
# 从 seaborn 加载 mpg 数据集
mpg = sns.load_dataset('mpg')
```

4-1：显示数据集的最后 7 行。



### 4-2：'horsepower' 列中有多少个缺失值？请用该列的中位数替换它们。

### 4-3：筛选出 'origin' 为 'usa' 且 'cylinders' 等于 4 的汽车。数据集中有多少辆这样的汽车？

### 4-4：找出 'mpg' 最高的汽车的品牌和型号。它的 mpg 是多少？

### 4-5：创建一个新列 'displacement_to_power'，其值为 'displacement' 与 'horsepower' 的比值。哪款汽车的品牌和型号拥有最高的 'displacement_to_power' 比率？

### 4-6：按 'origin' 对数据集进行分组，并计算每个组的平均 'mpg'。哪个 'origin' 的平均 mpg 最高？

### 4-7：筛选出 'mpg' 低于第 10 百分位数的汽车。执行此操作后，数据集中还剩下多少辆汽车？

## 项目 5：合并、连接与拼接

导入两个数据集：

```python
import seaborn as sns
import pandas as pd

# 加载数据集
tips = sns.load_dataset('tips')
flights = sns.load_dataset('flights')
```

### 5-1：将 'tips' 和 'flights' 数据框垂直拼接（请注意，这两个数据集是不同的；这更多是为了练习而非实际用途）。

### 5-2：将 'tips' 与一个包含额外列（例如 "discount"）的数据框基于共同列 "total_bill" 进行合并。

### 5-3：在 'tips' 数据框与另一个包含 "total_bill" 和新列 "feedback" 的数据框之间执行左连接。

### 5-4：在 'tips' 与一个包含 "total_bill" 和 "restaurant_review" 列的数据框之间执行外连接。

### 5-5：将 'tips' 和 'flights' 数据框水平拼接。

### 5-6：处理合并两个数据框时的重叠列：'tips' 与一个包含 "total_bill"、"tip" 和 "dining_experience" 的数据框。

### 5-7：使用基于 "total_bill" 和 "tip" 列的多级索引合并 'tips' 与另一个数据框。

## 项目 6：可视化与描述性统计

使用的数据集和额外库：

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt
import scipy.stats as stats

tips = sns.load_dataset('tips')
```

### 6-1：使用 Pandas 为 'total_bill' 列生成直方图。

### 6-2：计算并显示整个 tips 数据集的相关矩阵。

### 6-3：使用 Pandas 生成 'total_bill' 和 'tip' 列之间的散点图。

### 6-4：计算并显示 'total_bill' 列的偏度和峰度。

### 6-5：使用 `value_counts` 方法显示 'day' 列中唯一值的频率。随后，将其可视化为条形图。

### 6-6：为 'total_bill' 列生成箱线图以可视化异常值。

### 6-7：计算 'total_bill' 列的 IQR（四分位距）。

## 项目 7：高级 Pandas 函数与技术

数据集：

```python
import seaborn as sns
import numpy as np
import pandas as pd

diamonds = sns.load_dataset('diamonds')
```

### 7-1：使用 `query` 方法筛选 diamonds 数据集中切割为 "Ideal" 且价格大于 $500 的行。

### 7-2：从 diamonds 数据集中提取颜色列匹配正则表达式模式 "^[EF]$" 的行。

### 7-3：将 diamonds 数据集的 'color' 列设置为索引，然后将其重置回一列。

### 7-4：使用 `eval` 函数计算价格除以克拉数，并将结果存储在名为 "price_per_carat" 的新列中。

### 7-5：在 diamonds 数据集中创建一个名为 'high_price' 的新列，如果价格大于 $1000 则为 True，否则为 False。为此使用 `np.where` 函数。

### 7-6：查找并删除 diamonds 数据集中方差低于阈值 1 的列。

### 7-7：使用 `melt` 函数重塑 diamonds 数据集，以 'color' 和 'cut' 作为 ID 变量。

## 项目 8：特征工程与选择项目

（可选）

使用的数据集和额外库：

```python
import seaborn as sns
import pandas as pd
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.decomposition import PCA
from statsmodels.stats.outliers_influence import variance_inflation_factor

titanic = sns.load_dataset('titanic')
```

### 8-1：基于泰坦尼克号数据集中的现有列，即表示船上兄弟姐妹/配偶数量的 'sibsp' 和表示父母/子女数量的 'parch'，你能否创建一个名为 'family_size' 的新列来表示每位乘客的总家庭规模？

### 8-2：泰坦尼克号数据集中的 'class' 列指的是乘客等级，是一个分类列。你能否使用独热编码转换此列，同时确保删除第一个类别以避免多重共线性？

### 8-3：年龄是泰坦尼克号数据集中的一个基本连续变量。你能否使用 z-score 标准化技术对 'age' 列进行归一化？这有助于根据年龄与平均年龄的偏差来表示年龄。

### 8-4：降维有助于减少噪声并提高计算效率。使用 PCA（主成分分析），你能否降低数据集的维度？对于此任务，仅考虑 'age' 和 'fare' 列。

### 8-5：多重共线性在构建预测模型时可能是一个问题。对于泰坦尼克号数据集，你能否计算 'age'、'fare' 和独热编码后的 'class' 列的方差膨胀因子（VIF）？VIF 大于 10 的特征通常被认为具有高度多重共线性。

### 8-6：为了更好的可解释性和分类，你能否将泰坦尼克号数据集的 'age' 列分组到自定义组中：'child'（0-18 岁）、'young_adult'（18-35 岁）、'adult'（35-60 岁）和 'senior'（60 岁以上）？

### 8-7：目标均值编码，也称为似然编码，是一种基于目标变量的平均值对分类列进行编码的方法。使用此技术，你能否根据 'survived' 列对泰坦尼克号数据集中的 'embark_town' 列进行编码？

## 项目 1 解答

```python
import seaborn as sns
import numpy as np
import pandas as pd

# 加载数据集
titanic = sns.load_dataset('titanic')

# 1-1. 使用 Seaborn 加载泰坦尼克号数据集并显示前 5 行。
print("#1-1:\n", titanic.head())

# 1-2. 显示数据集的后 5 行。
print("#1-2:\n", titanic.tail())

# 1-3. 获取每列的数据类型。
print("#1-3:\n", titanic.dtypes)

# 1-4. 将 'sex' 列转换为分类类型。
titanic['sex'] = titanic['sex'].astype('category')
print("#1-4:\n", titanic['sex'].dtypes)

# 1-5. 计算 'fare' 列的总和。
fare_sum = titanic['fare'].sum()
print("#1-5: Fare 列总和:", fare_sum)

# 1-6. 获取 'age' 列的平均值和标准差。
age_mean = titanic['age'].mean()
age_std = titanic['age'].std()
print("#1-6:\n 平均年龄:", age_mean, "\n 年龄标准差:", age_std)

# 1-7. 从泰坦尼克号数据框的 'age' 列创建一个 NumPy 数组。
age_array = titanic['age'].to_numpy()
print("#1-7:\n", age_array)
```

## 项目 1 输出

```
#1-1:
survived  pclass     sex   age  sibsp  parch ...
0        0       3    male  22.0      1      0  
1        1       1  female  38.0      1      0
2        1       3  female  26.0      0      0  
3        1       1  female  35.0      1      0
4        0       3    male  35.0      0      0

#1-2:
survived  pclass     sex   age  sibsp  parch ...
886        0       2    male  27.0      0      0
887        1       1  female  19.0      0      0
888        0       3  female   NaN      1      2
889        1       1    male  26.0      0      0
890        0       3    male  32.0      0      0  

#1-3:
survived         int64
pclass           int64
sex             object
age            float64
sibsp            int64
parch            int64
fare           float64
embarked        object
class          category
who             object
adult_male        bool
deck          category
embark_town     object
alive           object
alone             bool
dtype: object

#1-4:
category

#1-5: Fare 列总和: 28693.9493

#1-6:
平均年龄: 29.69911764705882
```



年龄标准差：14.526497332334044

#1-7:

[22\. 38\. 26\. ... nan 26\. 32.]

## 项目 2 解答

```python
import seaborn as sns
import numpy as np
import pandas as pd

titanic = sns.load_dataset('titanic')

# 2-1. 过滤掉'age'列值缺失的行。
age_not_missing = titanic.dropna(subset=['age'])
print("#2-1", age_not_missing.head())

# 2-2. 检索年龄大于 50 的行。
age_above_50 = titanic[titanic['age'] > 50]
print("#2-2", age_above_50.head())

# 2-3. 基于多个条件过滤数据（例如，年龄 > 30 且 'sex' 为 'female'）。
females_above_30 = titanic[(titanic['age'] > 30) & (titanic['sex'] == 'female')]
print("#2-3", females_above_30.head())

# 2-4. 根据'fare'列按升序对数据集进行排序。
sorted_by_fare = titanic.sort_values(by='fare')
print("#2-4", sorted_by_fare.head())

# 2-5. 根据多个列对数据集进行排序（例如，先按'class'，然后按'age'）。
sorted_by_class_age = titanic.sort_values(by=['class', 'age'])
print("#2-5", sorted_by_class_age.head())

# 2-6. 排序后重置 DataFrame 的索引。
reset_index_df = sorted_by_class_age.reset_index(drop=True)
print("#2-6", reset_index_df.head())

# 2-7. 查找并显示'embarked'列值为'C'（瑟堡）且'fare'在 90 百分位数内的行。
cherbourg_high_fare = titanic[(titanic['embarked'] == 'C') &
    (titanic['fare'] > titanic['fare'].quantile(0.90))]
print("#2-7", cherbourg_high_fare)
```

## 项目 2 输出

```
#2-1:
   survived  pclass     sex   age  sibsp  parch ...
0         0       3    male  22.0      1      0
1         1       1  female  38.0      1      0
2         1       3  female  26.0      0      0
3         1       1  female  35.0      1      0
4         0       3    male  35.0      0      0

#2-2:
   survived  pclass     sex   age  sibsp  parch ...
6         0       1    male  54.0      0      0
11        1       1  female  58.0      0      0
15        1       2  female  55.0      0      0

#2-3:
   survived  pclass     sex   age  sibsp  parch     fare ...
1         1       1  female  38.0      1      0  71.2833
3         1       1  female  35.0      1      0  53.1000
11        1       1  female  58.0      0      0  26.5500

#2-4:
   survived  pclass  sex  age  sibsp  parch  fare ...
179       0       3  male  NaN      0      0   0.0
263       0       1  male  NaN      0      0   0.0
302       0       3  male  NaN      0      0   0.0

#2-5:
   survived  pclass  sex   age  ...    class    who ...
20        0       2  male  35.0  ...   Second    man
21        1       2  male  34.0  ...   Second    man
33        0       2  male  66.0  ...   Second    man

#2-6:
   survived  pclass     sex   age  sibsp  parch  ...
0         0       2    male  35.0      0      0
1         1       2    male  34.0      0      0
2         0       2    male  66.0      0      0

#2-7:
   survived ...      fare embarked ... deck ...  embark_town alive  alone
31        1       146.5208        C      Cherbourg   yes  False
195       1       146.5208        C      Cherbourg   yes   True
305       1       151.5500        C      Cherbourg   yes  False
```

## 项目 3 解答

```python
import pandas as pd
import seaborn as sns

iris = sns.load_dataset('iris')

# 3-1: 显示数据集的前 5 行。
print(iris.head())

# 3-2: 获取每个数值列的描述（计数、均值、标准差、最小值、最大值）。
print(iris.describe())

# 3-3: 按'species'对数据集进行分组，并获取每个物种各列的平均值。
grouped_by_species = iris.groupby('species').mean()
print(grouped_by_species)

# 3-4: 找出平均花萼长度最高的物种。
max_sepal_length_species = grouped_by_species['sepal_length'].idxmax()
print("平均花萼长度最高的物种:", max_sepal_length_species)

# 3-5: 筛选 setosa 物种的数据，并获取'petal_width'列中每个唯一值的计数。
setosa_petal_width_count = iris[iris['species'] == 'setosa']['petal_width'].value_counts()
print(setosa_petal_width_count)

# 3-6: 使用聚合，找出花瓣宽度最大的物种及其对应的平均花萼宽度。
agg_data = iris.groupby('species').agg({'petal_width': 'max',
                                        'sepal_width': 'mean'})
species_max_petal_width = agg_data['petal_width'].idxmax()
avg_sepal_width = agg_data.loc[species_max_petal_width, 'sepal_width']
print(f"花瓣宽度最大的物种: {species_max_petal_width}, 其平均花萼宽度为: {avg_sepal_width}")

# 3-7: 创建一个透视表，以物种为行，平均花瓣长度和花萼长度为值。
pivot_table = iris.pivot_table(index='species', values=['petal_length', 'sepal_length'], aggfunc='mean')
print(pivot_table)
```

## 项目 3 输出

```
#3-1:
   sepal_length  sepal_width  petal_length  petal_width species
0           5.1          3.5           1.4          0.2  setosa
1           4.9          3.0           1.4          0.2  setosa
2           4.7          3.2           1.3          0.2  setosa
3           4.6          3.1           1.5          0.2  setosa
4           5.0          3.6           1.4          0.2  setosa

#3-2:
       sepal_length  sepal_width  petal_length  petal_width
count    150.000000   150.000000    150.000000   150.000000
mean       5.843333     3.057333      3.758000     1.199333
std        0.828066     0.435866      1.765298     0.762238
min        4.300000     2.000000      1.000000     0.100000
...

#3-3:
            sepal_length  sepal_width  petal_length  petal_width
species
setosa            5.006        3.428         1.462        0.246
versicolor        5.936        2.770         4.260        1.326
virginica         6.588        2.974         5.552        2.026

#3-4:
平均花萼长度最高的物种: virginica

#3-5:
0.2    28
0.4     7
0.3     7
0.1     6
0.5     1
0.6     1
Name: petal_width, dtype: int64

#3-6:
花瓣宽度最大的物种: virginica, 其平均花萼宽度为: 2.974

#3-7:
            petal_length  sepal_length
species
setosa            1.462         5.006
versicolor        4.260         5.936
virginica         5.552         6.588
```

## 项目 4 解答

```python
import seaborn as sns
import pandas as pd

# 从 seaborn 加载 mpg 数据集
mpg = sns.load_dataset('mpg')

# 4-1: 显示数据集的最后 7 行。
print("#4-1:")
print(mpg.tail(7))

# 4-2: 找出'horsepower'中的缺失值并用中位数替换。
missing_values_count = mpg['horsepower'].isna().sum()
mpg['horsepower'].fillna(mpg['horsepower'].median(), inplace=True)
print("\n#4-2:")
print(f"'horsepower'中替换的缺失值数量: {missing_values_count}")

# 4-3: 筛选'origin'为'usa'且气缸数为 4 的数据。
filtered_cars = mpg[(mpg['origin'] == 'usa') & (mpg['cylinders'] == 4)]
print("\n#4-3:")
print(f"来自'usa'且气缸数为 4 的汽车数量: {len(filtered_cars)}")

# 4-4: 找出 mpg 最高的汽车。
highest_mpg_row = mpg[mpg['mpg'] == mpg['mpg'].max()]
print("\n#4-4:")
print(f"""mpg 最高的汽车:
  {highest_mpg_row['name'].values[0]} - MPG:
  {highest_mpg_row['mpg'].values[0]}""")

# 4-5: 创建'displacement_to_power'列并找出比率最高的汽车。
mpg['displacement_to_power'] = mpg['displacement'] / mpg['horsepower']
highest_ratio_row = mpg[mpg['displacement_to_power'] == mpg['displacement_to_power'].max()]
print("#4-5:")
print(f"'displacement_to_power'比率最高的汽车: {highest_ratio_row['name'].values[0]} - 比率: {highest_ratio_row['displacement_to_power'].values[0]}")

# 4-6: 按'origin'分组并计算平均 mpg。
avg_mpg_by_origin = mpg.groupby('origin')['mpg'].mean()
highest_avg_mpg_origin = avg_mpg_by_origin.idxmax()
print("\n#4-6:")
```



## 项目 4 输出

### #4-1

```
mpg  cylinders  displacement  horsepower ...
387  27.0        4             140.0        86.0     
388  44.0        4             97.0         52.0     
389  32.0        4             135.0        84.0     
390  28.0        4             120.0        79.0     
391  31.0        4             119.0        82.0     
```

### #4-2

`'horsepower'` 中替换的缺失值数量：6

### #4-3

来自 `'usa'` 且拥有 4 个气缸的汽车数量：72

### #4-4

燃油效率最高的汽车：
`mazda glc` - 燃油效率：46.6

### #4-5

`'displacement_to_power'` 比率最高的汽车：
`peugeot 504` - 比率：2.5396825396825395

### #4-6

平均燃油效率最高的产地：
`europe` - 平均燃油效率：27.89

### #4-7

移除燃油效率低于第 10 百分位数的汽车后剩余的数量：356

## 项目 5 解决方案

```python
import seaborn as sns
import pandas as pd

# 加载数据集
tips = sns.load_dataset('tips')
flights = sns.load_dataset('flights')

#5-1
concat_vertically = pd.concat([tips, flights], axis=0)
print("#5-1:")
print(concat_vertically.head())

#5-2
df_discount = pd.DataFrame({
    'total_bill': [16.99, 10.34, 21.01],
    'discount': [10, 5, 7]
})
merged_df = pd.merge(tips, df_discount, on='total_bill', how='inner')
print("\n#5-2:")
print(merged_df.head())

#5-3
df_feedback = pd.DataFrame({
    'total_bill': [16.99, 10.34, 21.01],
    'feedback': ['Good', 'Average', 'Excellent']
})
left_joined = pd.merge(tips, df_feedback, on='total_bill', how='left')
print("\n#5-3:")
print(left_joined.head())

#5-4
df_review = pd.DataFrame({
    'total_bill': [16.99, 10.34, 15.00],
    'restaurant_review': ['4 stars', '3 stars', '5 stars']
})
outer_joined = pd.merge(tips, df_review, on='total_bill', how='outer')
print("\n#5-4:")
print(outer_joined.head())

#5-5
concat_horizontally = pd.concat([tips, flights], axis=1)
print("\n#5-5:")
print(concat_horizontally.head())

#5-6
df_experience = pd.DataFrame({
    'total_bill': [16.99, 10.34, 21.01],
    'tip': [1.01, 1.66, 3.50],
    'dining_experience': ['Casual', 'Formal', 'Casual']
})
merged_overlapping = pd.merge(tips, df_experience, on=['total_bill', 'tip'], how='inner')
print("\n#5-6:")
print(merged_overlapping.head())

#5-7
multi_index_df = pd.DataFrame({
    'total_bill': [16.99, 10.34, 21.01],
    'tip': [1.01, 1.66, 3.50],
    'meal_preference': ['Veg', 'Non-Veg', 'Non-Veg']
}).set_index(['total_bill', 'tip'])
merged_multiindex = pd.merge(tips.set_index(['total_bill', 'tip']), multi_index_df, left_index=True, right_index=True)
print("\n#5-7:")
print(merged_multiindex.head())
```

## 项目 5 输出

### #5-1

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner   2.0   
1       10.34  1.66    Male     No  Sun  Dinner   3.0   
2       21.01  3.50    Male     No  Sun  Dinner   3.0   
3       23.68  3.31    Male     No  Sun  Dinner   2.0
4       24.59  3.61  Female     No  Sun  Dinner   4.0
```

### #5-2

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
2       21.01  3.50    Male     No  Sun  Dinner     3
```

### #5-3

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
```

### #5-4

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner     2
1       10.34  1.66    Male     No  Sun  Dinner     3
```

### #5-5

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner   2.0
1       10.34  1.66    Male     No  Sun  Dinner   3.0
2       21.01  3.50    Male     No  Sun  Dinner   3.0
3       23.68  3.31    Male     No  Sun  Dinner   2.0
4       24.59  3.61  Female     No  Sun  Dinner   4.0
```

### #5-6

```
total_bill   tip     sex smoker  day    time  size ...
0       16.99  1.01  Female     No  Sun  Dinner     2           
1       10.34  1.66    Male     No  Sun  Dinner     3
```

### #5-7

```
sex smoker  day    time  size ...
total_bill tip                                        
16.99      1.01 Female     No  Sun  Dinner     2
10.34      1.66   Male     No  Sun  Dinner     3
```

## 项目 6 解决方案

```python
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt
import scipy.stats as stats

# 加载数据集
tips = sns.load_dataset('tips')

#6-1:
tips['total_bill'].hist(edgecolor='black')
plt.xlabel('Total Bill')
plt.ylabel('Frequency')
plt.title('Histogram of Total Bill')
plt.show()

#6-2:
correlation_matrix = tips.corr()
print(correlation_matrix)

#6-3:
tips.plot.scatter(x='total_bill', y='tip')
plt.xlabel('Total Bill')
plt.ylabel('Tip')
plt.title('Scatter plot of Total Bill vs Tip')
plt.show()

#6-4:
skewness = tips['total_bill'].skew()
kurtosis = tips['total_bill'].kurt()
print(f"Skewness: {skewness}")
print(f"Kurtosis: {kurtosis}")

#6-5:
value_counts = tips['day'].value_counts()
print(value_counts)
value_counts.plot(kind='bar')
plt.xlabel('Day')
plt.ylabel('Frequency')
plt.title('Frequency of unique values in Day column')
plt.show()

#6-6:
tips.boxplot(column='total_bill')
plt.xlabel('Total Bill')
plt.ylabel('Value')
plt.title('Box plot of Total Bill')
plt.show()

#6-7:
Q1 = tips['total_bill'].quantile(0.25)
Q3 = tips['total_bill'].quantile(0.75)
IQR = Q3 - Q1
print(f"IQR for total_bill: {IQR}")
```

## 项目 6 输出

### #6-1

![](img/image_rsrc1JR.jpg)

### #6-2

```
total_bill       tip      size
total_bill  1.000000  0.675734  0.598315
tip         0.675734  1.000000  0.489299
size        0.598315  0.489299  1.000000
```

### #6-3

![](img/image_rsrc1JS.jpg)

### #6-4

偏度：1.1332130376158205
峰度：1.2184840156638854

### #6-5

```
Sat      87
Sun      76
Thur    62
Fri      19
Name: day, dtype: int64
```

![](img/image_rsrc1JT.jpg)

### #6-6

![](img/image_rsrc1JU.jpg)

### #6-7

`total_bill` 的四分位距：10.779999999999998

## 项目 7 解决方案

```python
import seaborn as sns
import numpy as np
import pandas as pd

# 加载数据集
diamonds = sns.load_dataset('diamonds')

#7-1:
filtered_diamonds = diamonds.query('cut == "Ideal" and price > 500')
print(filtered_diamonds)

#7-2:
pattern_matched_rows = diamonds[diamonds['color'].str.match('^[EF]$')]
print(pattern_matched_rows)

#7-3:
diamonds_with_color_index = diamonds.set_index('color')
reset_diamonds = diamonds_with_color_index.reset_index()
print(reset_diamonds)

#7-4:
diamonds['price_per_carat'] = diamonds.eval('price / carat')
print(diamonds[['price', 'carat', 'price_per_carat']])

#7-5:
diamonds['high_price'] = np.where(diamonds['price'] > 1000, True, False)
print(diamonds[['price', 'high_price']])

#7-6:
low_variance_cols = diamonds.var()[diamonds.var() < 1].index.tolist()
diamonds_dropped = diamonds.drop(columns=low_variance_cols)
print(diamonds_dropped)

#7-7:
melted_diamonds = diamonds.melt(id_vars=['color', 'cut'])
print(melted_diamonds)
```

## 项目 7 输出

### #7-1

```
carat    cut color clarity  depth  table  price ...    
60      0.35  Ideal     I     VS1   60.9   57.0    552
62      0.30  Ideal     D     SI1   62.5   57.0    552
63      0.30  Ideal     D     SI1   62.1   56.0    552
65      0.28  Ideal     G    VVS2   61.4   56.0    553
66      0.32  Ideal     I    VVS1   62.0   55.3    553
...      ...    ...   ...     ...    ...    ...    ...
53925   0.79  Ideal     I     SI1   61.6   56.0   2756
53926   0.71  Ideal     E     SI1   61.9   56.0   2756
53929   0.71  Ideal     G     VS1   61.4   56.0   2756
```



## 项目 7 解答

### 7-1

```
53935   0.72  Ideal     D     SI1   60.8   57.0   2757

53939   0.75  Ideal     D     SI2   62.2   55.0   2757

[20919 行 x 10 列]
```

### 7-2

```
carat        cut color clarity  depth  table  price ...    

0       0.23      Ideal     E     SI2   61.5   55.0    326

1       0.21    Premium     E     SI1   59.8   61.0    326

2       0.23       Good     E     VS1   56.9   65.0    327

8       0.22       Fair     E     VS2   65.1   61.0    337

12      0.22    Premium     F     SI1   60.4   61.0    342

...      ...        ...   ...     ...    ...    ...    ...   

53928   0.79    Premium     E     SI2   61.4   58.0   2756

53930   0.71    Premium     E     SI1   60.5   55.0   2756

53931   0.71    Premium     F     SI1   59.8   62.0   2756

53932   0.70  Very Good     E     VS2   60.5   59.0   2757

53933   0.70  Very Good     E     VS2   61.2   59.0   2757

[19339 行 x 10 列]
```

### 7-3

```
color  carat        cut clarity  depth  table  price ...

0         E   0.23      Ideal     SI2   61.5   55.0    326

1         E   0.21    Premium     SI1   59.8   61.0    326

2         E   0.23       Good     VS1   56.9   65.0    327

3         I   0.29    Premium     VS2   62.4   58.0    334

4         J   0.31       Good     SI2   63.3   58.0    335

...     ...    ...        ...     ...    ...    ...    ...

53935     D   0.72      Ideal     SI1   60.8   57.0   2757

53936     D   0.72       Good     SI1   63.1   55.0   2757

53937     D   0.70  Very Good     SI1   62.8   60.0   2757

53938     H   0.86    Premium     SI2   61.0   58.0   2757

53939     D   0.75      Ideal     SI2   62.2   55.0   2757

[53940 行 x 10 列]
```

### 7-4

```
price  carat  price_per_carat

0        326   0.23      1417.391304

1        326   0.21      1552.380952

2        327   0.23      1421.739130

3        334   0.29      1151.724138

4        335   0.31      1080.645161

...      ...    ...              ...

53935   2757   0.72      3829.166667

53936   2757   0.72      3829.166667

53937   2757   0.70      3938.571429

53938   2757   0.86      3205.813953

53939   2757   0.75      3676.000000

[53940 行 x 3 列]
```

### 7-5

```
price  high_price

0        326       False

1        326       False

2        327       False

3        334       False

4        335       False

...      ...         ...

53935   2757        True

53936   2757        True

53937   2757        True

53938   2757        True

53939   2757        True

[53940 行 x 2 列]
```

### 7-6

```
cut color clarity  depth  table  price ...

0          Ideal     E     SI2   61.5   55.0    326

1        Premium     E     SI1   59.8   61.0    326

2           Good     E     VS1   56.9   65.0    327  

3        Premium     I     VS2   62.4   58.0    334

4           Good     J     SI2   63.3   58.0    335

...          ...   ...     ...    ...    ...    ...

53935      Ideal     D     SI1   60.8   57.0   2757

53936       Good     D     SI1   63.1   55.0   2757

53937  Very Good     D     SI1   62.8   60.0   2757

53938    Premium     H     SI2   61.0   58.0   2757

53939      Ideal     D     SI2   62.2   55.0   2757   
```

### 7-7

```
color        cut    variable value

0          E      Ideal       carat  0.23

1          E    Premium       carat  0.21

2          E       Good       carat  0.23

3          I    Premium       carat  0.29

4          J       Good       carat  0.31

...      ...        ...         ...   ...

539395     D      Ideal  high_price  True

539396     D       Good  high_price  True

539397     D  Very Good  high_price  True

539398     H    Premium  high_price  True

539399     D      Ideal  high_price  True

[539400 行 x 4 列]
```

## 项目 8 解答

```python
import seaborn as sns

import pandas as pd

from sklearn.preprocessing import StandardScaler, OneHotEncoder

from sklearn.decomposition import PCA

from statsmodels.stats.outliers_influence import variance_inflation_factor

# 加载数据集

titanic = sns.load_dataset('titanic')

# 8-1

titanic['family_size'] = titanic['sibsp'] + titanic['parch']

print("#8-1:\n", titanic['family_size'].head())

### 8-2

encoder = OneHotEncoder(drop='first', sparse=False)

encoded_class = encoder.fit_transform(titanic[['class']])

encoded_df = pd.DataFrame(encoded_class, columns=encoder.get_feature_names(['class']))

titanic = pd.concat([titanic, encoded_df], axis=1)

print("#8-2:\n", titanic[encoded_df.columns].head())

### 8-3

scaler = StandardScaler()

titanic['age_z'] = scaler.fit_transform(titanic[['age']])

print("#8-3:\n", titanic['age_z'].head())

### 8-4

# 注意：通常情况下，你会移除分类变量或对其进行独热编码，但为了简单起见，这里我们只使用 'age' 和 'fare'。

pca = PCA(n_components=1)

titanic['pca_component'] = pca.fit_transform(titanic[['age', 'fare']])

print("#8-4:\n", titanic['pca_component'].head())

# 8-5

# 计算 age、fare 和独热编码后的 class 列的 VIF

features = ['age', 'fare', 'class_Second', 'class_Third']

vif_data = pd.DataFrame()

vif_data['feature'] = features

vif_data['VIF'] = [variance_inflation_factor(titanic[features].values, i) for i in range(titanic[features].shape[1])]

print("#8-5:\n", vif_data)

# 8-6

bins = [0, 18, 35, 60, 100]

labels = ['child', 'young_adult', 'adult', 'senior']

titanic['age_group'] = pd.cut(titanic['age'], bins=bins, labels=labels, right=False)

print("#8-6:\n", titanic['age_group'].head())

### 8-7

mean_encode = titanic.groupby('embark_town')['survived'].mean()

titanic['embark_encoded'] = titanic['embark_town'].map(mean_encode)

print("#8-7:\n", titanic['embark_encoded'].head())
```

## 项目 8 输出

```
#8-1:

0    1

1    1

2    0

3    1

4    0

Name: family_size, dtype: int64

#8-2:

class_Second  class_Third

0          0.0          1.0

1          0.0          0.0

2          0.0          1.0

3          0.0          0.0

4          0.0          1.0

#8-3:

0   -0.592481

1    0.638789

2   -0.284663

3    0.407926

4    0.407926

Name: age_z, dtype: float64

#8-4:

0   -20.493525

1    40.918998

2   -18.387374

3    23.506727

4   -17.887235

Name: pca_component, dtype: float64

#8-5:

feature       VIF

0        age  4.395834

1       fare  1.691754

2  class_Second  1.859111

3  class_Third  2.931346

#8-6:

0    young_adult

1          adult

2    young_adult

3          adult

4          adult

Name: age_group, dtype: category

Categories (4, object): ['child' < 'young_adult' < 'adult' < 'senior']

#8-7:

0
```
