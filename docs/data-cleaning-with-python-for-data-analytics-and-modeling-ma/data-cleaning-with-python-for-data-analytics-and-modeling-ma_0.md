
# 使用 Python 进行数据分析与建模的数据清洗

掌握数据清洗、转换与准备的艺术，为稳健的分析和机器学习模型奠定基础

![](img/image_rsrc3AB.jpg)![](img/image_rsrc3AC.jpg)

使用 Python 进行数据分析与建模的数据清洗

第 1 章：数据清洗简介

第 3 章：理解数据类型与结构

第 4 章：处理缺失数据

第 5 章：数据转换技术

第 6 章：数据归一化与标准化

第 9 章：文本数据清洗

第 10 章：日期与时间数据清洗

第 11 章：处理分类数据

第 12 章：数据验证与质量检查

第 13 章：使用 API 进行数据清洗

第 16 章：使用 NumPy 进行数据清洗

第 17 章：使用正则表达式进行数据清洗

第 19 章：为机器学习模型进行数据清洗

第 20 章：案例研究：清洗真实世界数据集

第 21 章：数据清洗最佳实践

第 22 章：数据清洗术语表

# 第 1 章：数据清洗简介

#### 目录

1.1 什么是数据清洗？

1.2 数据清洗在数据分析与建模中的重要性

1.3 常见的数据质量问题

1.4 数据清洗流程

1.5 Python 中的数据清洗工具与库

1.6 为实践数据清洗做好准备

1.7 总结

1.8 延伸阅读与资源

---

### 1.1 什么是数据清洗？

数据清洗，也称为数据清理或数据整理，是检测并纠正（或移除）数据集中损坏、不准确或无关部分的过程。它是数据准备流程中的关键步骤，确保用于分析和建模的数据准确、一致且可靠。

在数据分析和建模的背景下，干净的数据对于生成有意义的洞见和构建稳健的模型至关重要。相反，脏数据可能导致误导性结论、决策失误以及模型性能不佳。

#### 数据清洗的关键目标：

*   **准确性**：确保数据正确地表示其旨在建模的现实世界实体。

*   **一致性**：保持数据格式、单位和约定的统一性。

*   **完整性**：填补缺失值或处理数据中的空白。

*   **相关性**：移除无关或冗余数据。

*   **时效性**：确保数据是最新的，并且与分析相关。

---

### 1.2 数据清洗在数据分析与建模中的重要性

数据清洗是数据科学工作流程中的基础步骤。其重要性怎么强调都不为过，因为它直接影响分析的质量和预测模型的性能。以下是数据清洗至关重要的一些原因：

#### 1.2.1 提升数据质量

干净的数据确保从分析中得出的洞见是准确可靠的。例如，缺失或不正确的值会扭曲均值、中位数和标准差等统计度量。

#### 1.2.2 增强模型性能

机器学习模型的好坏取决于其训练数据的质量。脏数据可能导致过拟合、欠拟合或有偏见的模型。清洗数据有助于提高模型的准确性和泛化能力。

#### 1.2.3 节省时间和成本

在流程早期识别并修复数据问题，可以节省原本用于在分析或建模期间排查错误的时间和资源。

#### 1.2.4 法规遵从性

在医疗保健和金融等行业，干净的数据对于遵守 GDPR、HIPAA 和 SOX 等法规至关重要。

---

### 1.3 常见的数据质量问题

数据质量问题可能源于多种因素，包括人为错误、系统故障和集成挑战。以下是数据集中常见的一些问题：

#### 1.3.1 缺失数据

当某些变量或观测值没有存储数据时，就会出现缺失值。这可能是由于数据录入错误、系统故障或数据收集不完整造成的。

#### 1.3.2 重复数据

重复记录会膨胀数据集并导致分析错误。例如，同一个客户可能在销售数据库中被多次表示。

#### 1.3.3 不一致数据

不一致性可能源于数据格式、单位或约定的差异。例如，日期可能以不同格式记录（例如，MM/DD/YYYY 与 DD/MM/YYYY）。

#### 1.3.4 异常值

异常值是显著偏离其余数据的极端值。它们可能是由测量误差引起的，也可能代表罕见但有效的观测值。

#### 1.3.5 不正确数据

不正确的数据包括拼写错误、分类错误或无效条目。例如，客户的年龄可能被记录为 150 岁，这在生物学上是不合理的。

---

### 1.4 数据清洗流程

数据清洗流程通常包括以下步骤：

#### 1.4.1 数据检查

第一步是检查数据集以识别潜在问题。这可以通过摘要统计、可视化和探索性数据分析（EDA）来完成。

#### 1.4.2 处理缺失数据

缺失数据可以通过插补值、删除记录或使用预测建模等高级技术来处理。

#### 1.4.3 移除重复项

应识别并移除重复记录，以确保数据集准确且简洁。

#### 1.4.4 标准化数据

标准化涉及将数据转换为一致的格式。例如，日期应转换为单一格式，分类变量应统一编码。

#### 1.4.5 检测和处理异常值

异常值可以使用统计方法或可视化工具来检测。根据具体情况，可以移除、转换或将其视为有效观测值。

#### 1.4.6 验证数据

数据验证确保清洗后的数据集满足所需的质量标准。这可能涉及检查完整性、准确性和一致性。

---

### 1.5 Python 中的数据清洗工具与库

Python 提供了丰富的数据清洗库生态系统。以下是一些最常用的工具：

#### 1.5.1 Pandas

`Pandas`是一个强大的数据操作和分析库。它提供了处理缺失数据、删除重复项和转换数据集的函数。

```python
import pandas as pd

# 示例：加载数据集
data = pd.read_csv('data.csv')

# 示例：处理缺失数据
data.fillna(0, inplace=True) # 用 0 替换缺失值
```

#### 1.5.2 NumPy

`NumPy`是一个用于数值计算的库。它通常与`Pandas`结合使用，用于数据转换和归一化等任务。

```python
import numpy as np

# 示例：归一化数据
data['normalized_column'] = (data['column'] - np.mean(data['column'])) / np.std(data['column'])
```

#### 1.5.3 正则表达式（`re`）

`re`模块用于模式匹配和文本处理。它对于清洗文本数据特别有用。

```python
import re

# 示例：从文本中移除特殊字符
text = "Hello, World! 123"
cleaned_text = re.sub(r'[^a-zA-Z0-9\s]', '', text)
print(cleaned_text) # 输出："Hello World 123"
```

#### 1.5.4 OpenRefine

`OpenRefine`是一个独立的数据清洗工具。它可以与 Python 结合使用，用于去重和标准化等任务。

---

### 1.6 为实践数据清洗做好准备



在接下来的章节中，我们将使用真实数据集和实际示例，深入探讨数据清洗的各个方面。读完本书，你将全面理解如何为分析和建模清洗和预处理数据。

---

### 1.7 总结

数据清洗是数据科学工作流程中的关键步骤。它确保用于分析和建模的数据准确、一致且可靠。通过解决常见的数据质量问题并利用 Python 强大的库，你可以为获取有意义的洞见和构建稳健的模型准备好数据。

---

### 1.8 延伸阅读与资源

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [NumPy 文档](https://numpy.org/doc/)
*   [Python 中的正则表达式](https://docs.python.org/3/library/re.html)
*   [OpenRefine 官方网站](https://openrefine.org/)
*   [数据清洗最佳实践](https://towardsdatascience.com/data-cleaning-best-practices-8e1a7b5b5f5a)

---

#### 图表占位符

*   图 1.1：数据清洗工作流程图

    ![](img/image_rsrc3AD.jpg)

    描述：一个流程图，说明了数据清洗过程涉及的步骤。

*   图 1.2：常见的数据质量问题

    ![A screenshot of a computer Description automatically generated](img/image_rsrc3AE.jpg)

    描述：对缺失数据、重复数据、不一致性和异常值的可视化表示。

*   图 1.3：用于数据清洗的 Python 库

    ![](img/image_rsrc3AF.jpg)

    描述：一个图表，展示了 Pandas、NumPy 以及其他用于数据清洗的 Python 库之间的关系。

---

本章为本书的其余部分奠定了基础，全面概述了数据清洗及其在数据分析和建模中的重要性。

## 第 2 章：设置你的 Python 环境

#### 目录

1.  简介
2.  安装 Python
3.  设置虚拟环境
4.  安装必要的库
5.  配置 Jupyter Notebook
6.  设置集成开发环境（IDE）
7.  验证你的设置
8.  排查常见问题
9.  总结

---

### 1. 简介

在深入数据清洗之前，至关重要的是设置一个专为数据分析和建模量身定制的、稳健的 Python 环境。本章将指导你完成安装 Python、设置虚拟环境、安装必要的库以及配置 Jupyter Notebook 和 IDE 等工具。读完本章，你将拥有一个功能齐全的 Python 环境，为数据清洗任务做好准备。

---

### 2. 安装 Python

Python 是数据清洗和分析的支柱。请按照以下步骤安装 Python：

#### 步骤 1：下载 Python

访问 Python 官方网站：[`www.python.org/downloads/`](https://www.python.org/downloads/)。下载最新版本的 Python（最好是 Python 3.x）。

#### 步骤 2：安装 Python

运行安装程序，并确保勾选“Add Python to PATH”复选框。这允许你从命令行运行 Python。

#### 步骤 3：验证安装

打开你的终端或命令提示符，输入：

```
python --version
```

你应该会看到已安装的 Python 版本，例如 `Python 3.9.7`。

---

### 3. 设置虚拟环境

虚拟环境可以隔离你的项目依赖，防止包之间的冲突。

#### 步骤 1：安装 `virtualenv`

运行以下命令：

```
pip install virtualenv
```

#### 步骤 2：创建虚拟环境

导航到你的项目目录并创建一个虚拟环境：

```
virtualenv myenv
```

#### 步骤 3：激活虚拟环境

*   在 Windows 上：

    ```
    myenv\Scripts\activate
    ```

*   在 macOS/Linux 上：

    ```
    source myenv/bin/activate
    ```

你应该会在终端提示符中看到环境名称（`myenv`）。

---

### 4. 安装必要的库

对于数据清洗，你需要 Pandas、NumPy 和 Matplotlib 等库。使用 `pip` 安装它们：

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

#### 验证安装

运行以下代码以确保库已正确安装：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

print("Pandas version:", pd.__version__)
print("NumPy version:", np.__version__)
```

输出：

```
Pandas version: 1.3.3
NumPy version: 1.21.2
```

---

### 5. 配置 Jupyter Notebook

Jupyter Notebook 是一个用于数据分析的交互式环境。

#### 步骤 1：安装 Jupyter Notebook

```
pip install notebook
```

#### 步骤 2：启动 Jupyter Notebook

```
jupyter notebook
```

这将在你的网页浏览器中打开 Jupyter。

#### 步骤 3：创建新笔记本

点击 `New` > `Python 3` 来创建一个新笔记本。

---

### 6. 设置集成开发环境（IDE）

IDE 通过提供代码补全和调试等功能来提高生产力。

#### 常用的 Python IDE：

1.  VS Code：[`code.visualstudio.com/`](https://code.visualstudio.com/)
2.  PyCharm：[`www.jetbrains.com/pycharm/`](https://www.jetbrains.com/pycharm/)
3.  Spyder：[`www.spyder-ide.org/`](https://www.spyder-ide.org/)

#### 示例：设置 VS Code

1.  下载并安装 VS Code。
2.  从扩展市场安装 Python 扩展。
3.  在 VS Code 中打开你的项目文件夹。

---

### 7. 验证你的设置

运行以下代码来验证你的设置：

```python
import pandas as pd
import numpy as np

# Create a sample DataFrame
data = {'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35]}
df = pd.DataFrame(data)
print(df)
```

输出：

```
      Name  Age
0    Alice   25
1      Bob   30
2  Charlie   35
```

---

### 8. 排查常见问题

*   Python 未被识别：确保在安装过程中将 Python 添加到了 PATH。
*   库安装错误：使用 `pip install --upgrade pip` 来更新 `pip`。
*   Jupyter Notebook 无法启动：确保它已安装在正确的环境中。

---

### 9. 总结

你现在拥有一个专为数据清洗和分析量身定制的、功能齐全的 Python 环境。在下一章中，我们将深入理解数据类型和结构。

---

### 图表与占位符

*   图 2.1：Python 安装界面中 PATH 选项的截图。

    ![A screenshot of a computer Description automatically generated](img/image_rsrc3AG.jpg)

*   图 2.2：显示虚拟环境已激活的终端。

    ![A screenshot of a computer program Description automatically generated](img/image_rsrc3AH.jpg)

*   图 2.3：Jupyter Notebook 界面。

    ![A screenshot of a computer Description automatically generated](img/image_rsrc3AJ.jpg)

*   图 2.4：已安装 Python 扩展的 VS Code。

#### 获取更多信息的网页链接

*   [Python 官方文档](https://docs.python.org/3/)
    https://docs.python.org/3/
*   [Pandas 文档](https://pandas.pydata.org/docs/)
    [pandas documentation — pandas 2.2.3 documentation](https://pandas.pydata.org/docs/)
*   [Jupyter Notebook 文档](https://jupyter.org/documentation)
    https://jupyter.org/documentation
*   [VS Code Python 设置指南](https://code.visualstudio.com/docs/python/python-tutorial)
    https://code.visualstudio.com/docs/python/python-tutorial

---

本章提供了设置 Python 环境的全面指南，确保你为接下来的数据清洗之旅做好准备。

# 第 3 章：理解数据类型和结构

#### 目录

1.  数据类型和结构简介
2.  Python 中的基本数据类型
    *   数值类型
    *   字符串类型
    *   布尔类型
3.  复合数据类型
    *   列表
    *   元组
    *   字典
    *   集合
4.  Pandas 中的数据结构
    *   Series
    *   DataFrame
5.  处理嵌套数据结构
6.  识别数据集中的数据类型
7.  在数据类型之间转换
8.  实际示例和代码演练
9.  总结
10. 延伸阅读与资源

---



### 1. 数据类型与结构简介

数据类型与结构是任何数据分析或建模任务的基础。理解数据的存储、操作和访问方式对于有效的数据清洗至关重要。本章将深入探讨 Python 中的核心数据类型与结构，并重点关注它们在数据分析和建模中的相关性。

---

### 2. Python 中的基本数据类型

Python 支持多种基本数据类型，它们对于表示简单值至关重要。

#### 数值类型

*   整数（`int`）：整数，例如 `5`、`-3`。
*   浮点数（`float`）：小数，例如 `3.14`、`-0.001`。
*   复数（`complex`）：包含实部和虚部的数字，例如 `2 + 3j`。

```python
# Example: Numeric Types
num_int = 10
num_float = 20.5
num_complex = 1 + 2j

print(type(num_int))  # Output: <class 'int'>
print(type(num_float))  # Output: <class 'float'>
print(type(num_complex))  # Output: <class 'complex'>
```

#### 字符串类型

字符串（`str`）是字符序列，用单引号或双引号括起来。

```python
# Example: String Type
text = "Hello, Data Cleaning!"
print(type(text))  # Output: <class 'str'>
```

#### 布尔类型

布尔值（`bool`）表示真值：`True` 或 `False`。

```python
# Example: Boolean Type
is_valid = True
print(type(is_valid))  # Output: <class 'bool'>
```

---

### 3. 复合数据类型

复合数据类型允许你存储值的集合。

#### 列表

列表是有序、可变的项目集合。

```python
# Example: List
fruits = ["apple", "banana", "cherry"]
print(type(fruits))  # Output: <class 'list'>
```

#### 元组

元组是有序、不可变的项目集合。

```python
# Example: Tuple
coordinates = (10.0, 20.0)
print(type(coordinates))  # Output: <class 'tuple'>
```

#### 字典

字典存储键值对。

```python
# Example: Dictionary
person = {"name": "Alice", "age": 30}
print(type(person))  # Output: <class 'dict'>
```

#### 集合

集合是无序的唯一项目集合。

```python
# Example: Set
unique_numbers = {1, 2, 3, 3}
print(type(unique_numbers))  # Output: <class 'set'>
```

---

### 4. Pandas 中的数据结构

Pandas 提供了两种主要的数据结构：`Series` 和 `DataFrame`。

#### Series

`Series` 是一个一维的类数组对象。

```python
import pandas as pd

# Example: Series
data = pd.Series([1, 2, 3, 4])
print(data)
# Output:
# 0    1
# 1    2
# 2    3
# 3    4
# dtype: int64
```

#### DataFrame

`DataFrame` 是一个二维的表格状结构。

```python
# Example: DataFrame
data = {"Name": ["Alice", "Bob"], "Age": [25, 30]}
df = pd.DataFrame(data)
print(df)
# Output:
#     Name  Age
# 0  Alice   25
# 1    Bob   30
```

---

### 5. 处理嵌套数据结构

嵌套结构，例如字典列表或列表字典，在现实世界的数据集中很常见。

```python
# Example: Nested Data Structure
employees = [
    {"name": "Alice", "skills": ["Python", "SQL"]},
    {"name": "Bob", "skills": ["R", "Tableau"]}
]
print(employees)
# Output:
# [{'name': 'Alice', 'skills': ['Python', 'SQL']}, {'name': 'Bob', 'skills': ['R', 'Tableau']}]
```

---

### 6. 识别数据集中的数据类型

使用 Pandas 中的 `dtypes` 属性来识别 `DataFrame` 中的数据类型。

```python
# Example: Identifying Data Types
data = {"Name": ["Alice", "Bob"], "Age": [25, 30], "Salary": [50000.0, 60000.0]}
df = pd.DataFrame(data)
print(df.dtypes)
# Output:
# Name      object
# Age        int64
# Salary    float64
# dtype: object
```

---

### 7. 数据类型之间的转换

使用 Pandas 函数（如 `astype()`）来转换数据类型。

```python
# Example: Converting Data Types
df["Age"] = df["Age"].astype("float64")
print(df.dtypes)
# Output:
# Name      object
# Age       float64
# Salary    float64
# dtype: object
```

---

### 8. 实践示例与代码演练

让我们通过识别和转换数据类型来清洗一个示例数据集。

```python
# Example: Data Cleaning Workflow
data = {"Product": ["A", "B", "C"], "Price": ["10.5", "20.0", "30.5"], "Stock": [5, 10, 15]}
df = pd.DataFrame(data)

# Convert 'Price' to float
df["Price"] = df["Price"].astype("float64")
print(df.dtypes)
# Output:
# Product     object
# Price      float64
# Stock        int64
# dtype: object
```

---

### 9. 总结

理解数据类型与结构对于有效的数据清洗至关重要。本章涵盖了 Python 中的基本和复合数据类型、Pandas 数据结构，以及识别和转换数据类型的实用技术。

---

### 10. 延伸阅读与资源

*   [Python 数据类型文档](https://docs.python.org/3/library/stdtypes.html)
*   [Pandas 数据结构文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/dsintro.html)
*   [Real Python: 数据类型与结构](https://realpython.com/python-data-types/)

---

#### 图表占位符

*   图 3.1：Python 数据类型层次结构图。
    ![自动生成的数据结构描述图](img/image_rsrc3AK.jpg)
*   图 3.2：Pandas DataFrame 结构示例。
    ![自动生成的计算机屏幕截图](img/image_rsrc3AM.jpg)
*   图 3.3：识别和转换数据类型的流程图。
    ![自动生成的数据类型描述图](img/image_rsrc3AN.jpg)

本章为处理数据类型与结构奠定了坚实的基础，为后续章节中的高级数据清洗技术做好了铺垫。

# 第四章：处理缺失数据

#### 目录

1.  缺失数据简介
2.  缺失数据的类型
    *   完全随机缺失 (MCAR)
    *   随机缺失 (MAR)
    *   非随机缺失 (MNAR)
3.  识别缺失数据
    *   使用 Pandas 检测缺失值
    *   可视化缺失数据
4.  处理缺失数据的策略
    *   删除缺失数据
    *   插补缺失数据
        *   均值/中位数/众数插补
        *   前向/后向填充
        *   插值
        *   高级插补技术 (KNN, MICE)
5.  Python 实践示例
    *   处理真实世界数据集中的缺失数据
6.  处理缺失数据的最佳实践
7.  结论

---

### 1. 缺失数据简介

缺失数据是现实世界数据集中的常见问题，会显著影响分析或模型的质量。无论数据缺失是由于人为错误、系统故障还是其他原因，适当处理它以避免产生有偏或错误的结果都至关重要。本章将探讨缺失数据的类型、识别它们的技术，以及使用 Python 有效处理它们的策略。

---

### 2. 缺失数据的类型

理解缺失数据的性质对于选择正确的处理策略至关重要。缺失数据可分为三种类型：

#### 完全随机缺失 (MCAR)

缺失性与任何观测到或未观测到的数据无关。例如，传感器随机故障未能记录数据。

#### 随机缺失 (MAR)

缺失性与观测到的数据有关，但与缺失数据本身无关。例如，年长的患者可能不太可能报告他们的年龄。

#### 非随机缺失 (MNAR)

缺失性与缺失数据本身有关。例如，收入较高的人可能不太愿意透露他们的薪水。

---

### 3. 识别缺失数据

在处理缺失数据之前，你需要识别其在数据集中的存在和程度。

#### 使用 Pandas 检测缺失值

Pandas 提供了多种检测缺失值的方法，例如 `isnull()` 和 `info()`。

```python
import pandas as pd

# Sample dataset
data = {'A': [1, 2, None, 4], 'B': [None, 2, 3, 4]}
df = pd.DataFrame(data)

# Check for missing values
print(df.isnull())
```

输出：

```
       A      B
0  False   True
1  False  False
2   True  False
3  False  False
```

#### 可视化缺失数据



可视化缺失数据可以揭示数据缺失的模式。`missingno`等库对此非常有用。

```python
import missingno as msno
import matplotlib.pyplot as plt

#### 可视化缺失数据
msno.matrix(df)
plt.show()
```

图 4.1：显示数据集中缺失值的矩阵图。白色线条表示缺失数据。

![一张自动生成的图表描述，置信度中等](img/image_rsrc3AP.jpg)

---

### 4. 处理缺失数据的策略

处理缺失数据有多种策略，各有优缺点。

#### 删除缺失数据

如果缺失数据很少，可以删除包含缺失值的行或列。

```python
# 删除包含缺失值的行
df_dropped = df.dropna()
print(df_dropped)
```

输出：

```
   A    B
1  2.0  2.0
3  4.0  4.0
```

#### 插补缺失数据

插补是指用估计值替换缺失值。

##### 均值/中位数/众数插补

用列的均值、中位数或众数替换缺失值。

```python
# 均值插补
df['A'].fillna(df['A'].mean(), inplace=True)
print(df)
```

输出：

```
          A    B
0  1.0  NaN
1  2.0  2.0
2  2.333333  3.0
3  4.0  4.0
```

##### 前向/后向填充

使用前一个或后一个值来填充缺失数据。

```python
# 前向填充
df['B'].fillna(method='ffill', inplace=True)
print(df)
```

输出：

```
          A    B
0  1.0  NaN
1  2.0  2.0
2  2.333333  3.0
3  4.0  4.0
```

##### 插值

使用插值方法估计缺失值。

```python
# 线性插值
df['B'].interpolate(method='linear', inplace=True)
print(df)
```

输出：

```
          A    B
0  1.0  NaN
1  2.0  2.0
2  2.333333  3.0
3  4.0  4.0
```

##### 高级插补技术

K-近邻（KNN）和链式方程多重插补（MICE）等技术可用于更复杂的数据集。

```python
from sklearn.impute import KNNImputer

# KNN 插补
imputer = KNNImputer(n_neighbors=2)
df_imputed = pd.DataFrame(imputer.fit_transform(df), columns=df.columns)
print(df_imputed)
```

输出：

```
          A    B
0  1.0  2.0
1  2.0  2.0
2  2.333333  3.0
3  4.0  4.0
```

---

## 5. Python 实践示例

让我们将这些技术应用于真实数据集，例如 Kaggle 上的泰坦尼克号数据集。

```python
import seaborn as sns

# 加载泰坦尼克号数据集
titanic = sns.load_dataset('titanic')

# 检查缺失值
print(titanic.isnull().sum())

# 用中位数插补缺失的年龄
titanic['age'].fillna(titanic['age'].median(), inplace=True)

# 删除缺失 'embarked' 的行
titanic.dropna(subset=['embarked'], inplace=True)

print(titanic.isnull().sum())
```

输出：

```
survived         0
pclass           0
sex              0
age            177
sibsp            0
parch            0
fare             0
embarked         2
class            0
who              0
adult_male       0
deck           688
embark_town      2
alive            0
alone            0
dtype: int64
```

---

### 6. 处理缺失数据的最佳实践

*   理解缺失数据的性质（完全随机缺失 MCAR、随机缺失 MAR、非随机缺失 MNAR）。
*   使用可视化工具识别模式。
*   根据数据集和上下文选择合适的插补方法。
*   记录处理缺失数据的步骤以确保可重复性。

---

## 7. 结论

处理缺失数据是数据清洗的关键步骤。通过理解缺失数据的类型并应用适当的技术，可以确保分析和建模的完整性。Python 提供了强大的工具，如 `Pandas`、`NumPy` 和 `Scikit-learn`，可以有效地处理缺失数据。

---

## 附加资源

*   [Pandas 关于缺失数据的文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html)
*   [Scikit-learn 插补技术](https://scikit-learn.org/stable/modules/impute.html)
*   [用于可视化的 Missingno 库](https://github.com/ResidentMario/missingno)

---

本章提供了处理缺失数据的综合指南，结合了理论知识和实际的 Python 示例。这里讨论的技术将帮助你为分析和建模准备干净可靠的数据集。

# 第 5 章：数据转换技术

#### 目录

1.  数据转换简介
2.  为什么数据转换至关重要
3.  常见的数据转换技术
    *   3.1 数据重塑
    *   3.2 聚合
    *   3.3 编码分类变量
    *   3.4 特征缩放
    *   3.5 对数和幂变换
    *   3.6 分箱和离散化
4.  Python 实践示例
    *   4.1 使用 Pandas 重塑数据
    *   4.2 使用 GroupBy 聚合数据
    *   4.3 编码技术：独热编码和标签编码
    *   4.4 使用 Scikit-Learn 缩放数据
    *   4.5 应用对数和幂变换
    *   4.6 对连续数据进行分箱
5.  数据转换的最佳实践
6.  常见陷阱及如何避免
7.  总结
8.  延伸阅读和资源

---

### 1. 数据转换简介

数据转换是数据清洗过程中的关键一步，它将原始数据转换为适合分析和建模的格式。本章探讨了重塑、聚合和缩放数据的各种技术，确保其满足下游任务（如分析和机器学习）的要求。

---

### 2. 为什么数据转换至关重要

数据转换至关重要，原因如下：

*   提高数据质量和一致性。
*   使数据与分析工具和算法兼容。
*   提高机器学习模型的性能。
*   减少异常值和偏态分布的影响。

---

### 3. 常见的数据转换技术

#### 3.1 数据重塑

重塑涉及更改数据的结构，例如将宽格式数据转换为长格式，反之亦然。这通常使用 Pandas 的 `melt()` 和 `pivot()` 函数来完成。

图 1：数据重塑

![一张带有不同颜色文本的数据图表描述，自动生成，置信度中等](img/image_rsrc3AR.jpg)

描述：宽格式和长格式数据结构的比较。

#### 3.2 聚合

聚合通过根据特定标准对数据进行分组来汇总数据。例如，计算组内值的均值或总和。

#### 3.3 编码分类变量

分类变量必须转换为数值格式才能用于机器学习模型。常见技术包括：

*   标签编码：为每个类别分配一个唯一的整数。
*   独热编码：为每个类别创建二进制列。

#### 3.4 特征缩放

缩放确保数值特征处于相似的尺度，这对于 k-means 聚类和梯度下降等算法至关重要。技术包括：

*   最小-最大缩放：将数据缩放到特定范围（例如 0 到 1）。
*   标准化：将数据缩放为均值为 0，标准差为 1。

#### 3.5 对数和幂变换

这些变换用于处理偏态数据并减少异常值的影响。

#### 3.6 分箱和离散化

分箱将连续数据转换为离散区间，这可以简化分析并减少噪声。

---

### 4. Python 实践示例

#### 4.1 使用 Pandas 重塑数据

```python
import pandas as pd

# 示例数据
data = {
    'Date': ['2023-01-01', '2023-01-02', '2023-01-03'],
    'Temperature': [22, 24, 23],
    'Humidity': [60, 65, 63]
}
df = pd.DataFrame(data)

# 从宽格式重塑为长格式
df_long = df.melt(id_vars=['Date'], var_name='Metric', value_name='Value')
print(df_long)
```

输出：

```
         Date        Metric  Value
0  2023-01-01  Temperature     22
1  2023-01-02  Temperature     24
2  2023-01-03  Temperature     23
3  2023-01-01      Humidity     60
4  2023-01-02      Humidity     65
5  2023-01-03      Humidity     63
```

#### 4.2 使用 GroupBy 聚合数据

```python
# 按 'Metric' 分组并计算均值
df_agg = df_long.groupby('Metric').mean()
print(df_agg)
```

输出：

```
                Value
Metric               
Humidity    62.666667
Temperature 23.000000
```



#### 4.3 编码技术：独热编码与标签编码

```python
from sklearn.preprocessing import OneHotEncoder, LabelEncoder

# Sample data
categories = ['Red', 'Blue', 'Green', 'Blue']

# Label Encoding
label_encoder = LabelEncoder()
encoded_labels = label_encoder.fit_transform(categories)
print("Label Encoded:", encoded_labels)

# One-Hot Encoding
one_hot_encoder = OneHotEncoder(sparse=False)
encoded_one_hot = one_hot_encoder.fit_transform(np.array(categories).reshape(-1, 1))
print("One-Hot Encoded:\n", encoded_one_hot)
```

输出：

```
Label Encoded: [2 0 1 0]

One-Hot Encoded:
[[0. 0. 1.]
 [1. 0. 0.]
 [0. 1. 0.]
 [1. 0. 0.]]
```

#### 4.4 使用 Scikit-Learn 缩放数据

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler

# Sample data
data = [[10], [20], [30], [40]]

# Min-Max Scaling
min_max_scaler = MinMaxScaler()
scaled_min_max = min_max_scaler.fit_transform(data)
print("Min-Max Scaled:\n", scaled_min_max)

# Standardization
standard_scaler = StandardScaler()
scaled_standard = standard_scaler.fit_transform(data)
print("Standardized:\n", scaled_standard)
```

输出：

```
Min-Max Scaled:
[[0.  ]
 [0.33333333]
 [0.66666667]
 [1.  ]]

Standardized:
[[-1.26491106]
 [-0.63245553]
 [ 0.        ]
 [ 0.63245553]]
```

#### 4.5 应用对数与幂变换

```python
import numpy as np

# Log transformation
data = [1, 10, 100, 1000]
log_transformed = np.log(data)
print("Log Transformed:", log_transformed)

# Power transformation
power_transformed = np.sqrt(data)
print("Power Transformed:", power_transformed)
```

输出：

```
Log Transformed: [0.         2.30258509 4.60517019 6.90775528]
Power Transformed: [ 1.          3.16227766 10.         31.6227766 ]
```

#### 4.6 分箱连续数据

```python
# Binning into 3 bins
bins = pd.cut(df['Temperature'], bins=3, labels=['Low', 'Medium', 'High'])
print("Binned Data:\n", bins)
```

输出：

```
0    Medium
1      High
2    Medium
Name: Temperature, dtype: category
Categories (3, object): ['Low' < 'Medium' < 'High']
```

---

### 5. 数据转换的最佳实践

*   始终验证转换后的数据以确保准确性。
*   记录所有转换步骤以确保可重现性。
*   使用领域知识指导转换决策。

---

### 6. 常见陷阱及避免方法

*   过度转换：避免不必要的转换，以免扭曲数据。
*   忽略数据分布：在应用转换前，务必分析数据分布。
*   数据泄露：在模型开发过程中，确保转换仅应用于训练数据。

---

### 7. 总结

本章涵盖了基本的数据转换技术，包括重塑、聚合、编码、缩放和分箱。实践示例展示了如何使用 `Pandas` 和 `Scikit-Learn` 等 Python 库来实现这些技术。

---

### 8. 延伸阅读与资源

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Scikit-Learn 预处理指南](https://scikit-learn.org/stable/modules/preprocessing.html)
*   [使用 Python 进行数据整理](https://www.amazon.com/Data-Wrangling-Python-Tools-Efficient/dp/1491948817)

---

本章为中级读者提供了数据转换技术的全面指南，使其掌握为分析和建模有效准备数据的技能。

# 第 6 章：数据归一化与标准化

#### 目录

1.  数据归一化与标准化简介
2.  为什么归一化和标准化很重要
3.  归一化技术类型
    *   最小-最大缩放
    *   Z 分数标准化
    *   小数定标
    *   对数变换
4.  在 Python 中实现归一化和标准化
    *   使用 Scikit-Learn
    *   使用 Pandas 和 NumPy
5.  实际示例与用例
    *   用于机器学习模型的归一化
    *   用于统计分析的标准化
6.  常见陷阱与最佳实践
7.  结论
8.  参考资料与延伸阅读

---

### 1. 数据归一化与标准化简介

数据归一化和标准化是数据清理和准备中必不可少的预处理步骤。这些技术将数据转换为一致的尺度，确保特征在分析或建模过程中贡献均等。归一化通常将数据缩放到 `[0, 1]` 范围，而标准化将数据转换为均值为 0、标准差为 1。

图 1：原始数据、归一化数据和标准化数据的比较

![一组不同颜色的条形图，自动生成描述](img/image_rsrc3AS.jpg)

---

### 2. 为什么归一化和标准化很重要

*   提高模型性能：许多机器学习算法，如 k 近邻（`KNN`）和基于梯度下降的模型，在特征处于相同尺度时表现更好。
*   增强可解释性：标准化数据使线性模型中的系数更易于解释。
*   加速收敛：归一化数据可加速优化算法的收敛。

---

### 3. 归一化技术类型

#### 最小-最大缩放

最小-最大缩放将数据转换为固定范围，通常是 `[0, 1]`。公式为：

[ X_{} =  ]

#### Z 分数标准化

Z 分数标准化将数据转换为均值为 0、标准差为 1。公式为：

[ X_{} =  ]

其中 () 是均值，() 是标准差。

#### 小数定标

小数定标通过移动数值的小数点来归一化数据。公式为：

[ X_{} =  ]

其中 (j) 是最大绝对值的位数。

#### 对数变换

对数变换可用于减少数据的偏度。公式为：

[ X_{} = (X + 1) ]

---

### 4. 在 Python 中实现归一化和标准化

#### 使用 Scikit-Learn

`Scikit-Learn` 提供了用于归一化和标准化的内置函数。

```python
from sklearn.preprocessing import MinMaxScaler, StandardScaler
import numpy as np

# Sample data
data = np.array([[1, 2], [2, 3], [3, 4]])

# Min-Max Scaling
scaler = MinMaxScaler()
normalized_data = scaler.fit_transform(data)
print("Normalized Data:\n", normalized_data)

# Z-Score Standardization
scaler = StandardScaler()
standardized_data = scaler.fit_transform(data)
print("Standardized Data:\n", standardized_data)
```

输出：

```
Normalized Data:
[[0.  0. ]
 [0.5 0.5]
 [1.  1. ]]

Standardized Data:
[[-1.22474487 -1.22474487]
 [ 0.          0.        ]
 [ 1.22474487  1.22474487]]
```

#### 使用 Pandas 和 NumPy

你也可以使用 `Pandas` 和 `NumPy` 手动实现这些技术。

```python
import pandas as pd
import numpy as np

# Sample DataFrame
df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6]})

# Min-Max Scaling
df_normalized = (df - df.min()) / (df.max() - df.min())
print("Normalized DataFrame:\n", df_normalized)

# Z-Score Standardization
df_standardized = (df - df.mean()) / df.std()
print("Standardized DataFrame:\n", df_standardized)
```

输出：

```
Normalized DataFrame:
      A    B
0  0.0  0.0
1  0.5  0.5
2  1.0  1.0

Standardized DataFrame:
     A    B
0 -1.0 -1.0
1  0.0  0.0
2  1.0  1.0
```

---

### 5. 实际示例与用例

#### 用于机器学习模型的归一化

归一化对于 `KNN`、神经网络和支持向量机（`SVM`）等算法至关重要。

#### 用于统计分析的标准化

标准化通常用于主成分分析（`PCA`）和 k-means 等聚类算法。

---

### 6. 常见陷阱与最佳实践

*   避免对分类数据进行归一化：仅将这些技术应用于数值特征。
*   处理异常值：异常值会扭曲归一化和标准化。在缩放前对其进行预处理。
*   在训练数据上拟合：始终在训练数据上拟合缩放器，并将相同的转换应用于测试数据，以避免数据泄露。

---



## 7. 结论

数据归一化和标准化是确保数据为分析和建模做好准备的强大技术。通过理解和应用这些方法，你可以提升模型的性能和可解释性。

---

### 8. 参考资料与延伸阅读

*   [Scikit-Learn 预处理文档](https://scikit-learn.org/stable/modules/preprocessing.html)
*   [Pandas 用户指南](https://pandas.pydata.org/docs/user_guide/index.html)
*   [NumPy 文档](https://numpy.org/doc/)

---

本章提供了关于数据归一化和标准化的全面指南，包含实际示例和代码片段。此处讨论的技术是任何数据分析或建模工作流程的基础。

### 第 7 章：处理异常值

#### 目录

1.  异常值简介
2.  异常值在数据分析和建模中的重要性
3.  异常值的类型
    *   点异常值
    *   上下文异常值
    *   集体异常值
4.  检测异常值
    *   统计方法
        *   Z 分数
        *   四分位距 (IQR)
    *   可视化技术
        *   箱线图
        *   散点图
    *   基于机器学习的方法
        *   孤立森林
        *   局部离群因子 (LOF)
5.  处理异常值
    *   移除异常值
    *   转换异常值
    *   截断与封顶
    *   插补异常值
6.  Python 中的实际应用
    *   使用 Pandas 和 NumPy 检测异常值
    *   使用 Matplotlib 和 Seaborn 可视化异常值
    *   使用 Scikit-Learn 处理异常值
7.  案例研究：处理真实数据集中的异常值
8.  处理异常值的最佳实践
9.  结论
10.  参考资料与延伸阅读

---

### 1. 异常值简介

异常值是显著偏离其余数据的数据点。它们可能由测量错误、数据录入错误或数据中的真实变异性引起。在数据分析和建模中，异常值会扭曲结果，导致不准确的结论。因此，识别和处理异常值是数据清洗中的关键步骤。

---

### 2. 异常值在数据分析和建模中的重要性

异常值可能对统计分析和机器学习模型产生深远影响。例如：

- 均值和标准差：异常值可能使这些指标产生偏差，导致其不可靠。
- 回归模型：异常值可能对模型的系数产生不成比例的影响。
- 聚类算法：异常值可能创建人为的聚类或扭曲现有的聚类。

---

### 3. 异常值的类型

理解异常值的类型有助于选择正确的检测和处理技术。

#### 点异常值

这些是远离其余数据的单个数据点。例如，在一个大多数值介于 20°C 和 30°C 之间的数据集中，出现 100°C 的温度读数。

#### 上下文异常值

这些异常值依赖于上下文。例如，高收入对于 CEO 来说可能是正常的，但对于教师来说则可能是异常值。

#### 集体异常值

一组集体偏离其余数据的数据点。例如，由于病毒式事件导致的网站流量突然激增。

---

### 4. 检测异常值

有几种方法可以检测异常值，从简单的统计技术到先进的机器学习算法。

#### 统计方法

##### Z 分数

Z 分数衡量一个数据点偏离均值多少个标准差。一个常见的阈值是 `|Z| > 3`。

```python
import numpy as np
from scipy import stats

data = np.array([10, 12, 12, 13, 12, 14, 13, 15, 100])
z_scores = stats.zscore(data)
outliers = np.where(np.abs(z_scores) > 3)
print("Outliers:", data[outliers])
```

输出：

```
Outliers: [100]
```

##### 四分位距 (IQR)

IQR 是第一四分位数（第 25 百分位数）和第三四分位数（第 75 百分位数）之间的范围。超出 `1.5 * IQR` 的数据点被视为异常值。

```python
Q1 = np.percentile(data, 25)
Q3 = np.percentile(data, 75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
outliers = data[(data < lower_bound) | (data > upper_bound)]
print("Outliers:", outliers)
```

输出：

```
Outliers: [100]
```

#### 可视化技术

##### 箱线图

箱线图提供了数据分布的可视化表示，并突出显示异常值。

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.boxplot(data)
plt.title("Box Plot to Detect Outliers")
plt.show()
```

![一张带有矩形条的图表，描述自动生成，置信度中等](img/image_rsrc3AT.jpg)

图描述：一个箱线图，显示在值 100 处有一个异常值。

##### 散点图

散点图对于检测双变量数据中的异常值很有用。

```python
x = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
y = np.array([10, 12, 12, 13, 12, 14, 13, 15, 100, 14])
plt.scatter(x, y)
plt.title("Scatter Plot to Detect Outliers")
plt.show()
```

![一张带有红点和蓝点的图表，描述自动生成](img/image_rsrc3AU.jpg)

图描述：一个散点图，显示在 (9, 100) 处有一个异常值。

#### 基于机器学习的方法

##### 孤立森林

孤立森林是一种无监督算法，通过随机选择特征和分割数据来隔离异常值。

```python
from sklearn.ensemble import IsolationForest

model = IsolationForest(contamination=0.1)
model.fit(data.reshape(-1, 1))
outliers = data[model.predict(data.reshape(-1, 1)) == -1]
print("Outliers:", outliers)
```

输出：

```
Outliers: [100]
```

##### 局部离群因子 (LOF)

LOF 衡量一个数据点相对于其邻居的局部密度偏差。

```python
from sklearn.neighbors import LocalOutlierFactor

model = LocalOutlierFactor(n_neighbors=5, contamination=0.1)
outliers = data[model.fit_predict(data.reshape(-1, 1)) == -1]
print("Outliers:", outliers)
```

输出：

```
Outliers: [100]
```

---

### 5. 处理异常值

一旦检测到异常值，有几种处理方法：

#### 移除异常值

如果异常值是由于错误引起的或与分析无关，可以将其移除。

```python
cleaned_data = data[~np.isin(data, outliers)]
print("Cleaned Data:", cleaned_data)
```

输出：

```
Cleaned Data: [10 12 12 13 12 14 13 15]
```

#### 转换异常值

对数或平方根等转换可以减少异常值的影响。

```python
transformed_data = np.log(data)
print("Transformed Data:", transformed_data)
```

输出：

```
Transformed Data: [2.30258509 2.48490665 2.48490665 2.56494936 2.48490665 2.63905733 2.56494936 2.7080502  4.60517019]
```

#### 截断与封顶

封顶设置一个最大值，而截断设置一个最小值。

```python
capped_data = np.clip(data, a_min=10, a_max=20)
print("Capped Data:", capped_data)
```

输出：

```
Capped Data: [10 12 12 13 12 14 13 15 20]
```

#### 插补异常值

异常值可以用均值、中位数或众数替换。

```python
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='median')
imputed_data = imputer.fit_transform(data.reshape(-1, 1))
print("Imputed Data:", imputed_data.flatten())
```

输出：

```
Imputed Data: [10. 12. 12. 13. 12. 14. 13. 15. 13.]
```

---

### 6. Python 中的实际应用

本节提供了使用 Pandas、NumPy、Matplotlib、Seaborn 和 Scikit-Learn 等 Python 库检测和处理异常值的分步指南。

---

### 7. 案例研究：处理真实数据集中的异常值

我们将使用 [波士顿房价数据集](https://www.kaggle.com/c/boston-housing) 来演示异常值的检测和处理。

---

### 8. 处理异常值的最佳实践

*   在决定如何处理异常值之前，务必调查其原因。
*   使用多种方法检测异常值以获得稳健的结果。
*   记录处理异常值的步骤以确保可重复性。

---

### 9. 结论



处理异常值是数据清洗中的关键步骤。通过理解异常值的类型并使用适当的检测与处理技术，你可以确保数据分析和建模工作的准确性与可靠性。

* * *

### 10\. 参考资料与延伸阅读

*   [Scikit-Learn 文档](https://scikit-learn.org/stable/)

*   [Pandas 文档](https://pandas.pydata.org/docs/)

*   [Matplotlib 文档](https://matplotlib.org/stable/contents.html)

*   [Seaborn 文档](https://seaborn.pydata.org/)

*   [Isolation Forest 论文](https://cs.nju.edu.cn/zhouzh/zhouzh.files/publication/icdm08b.pdf)

*   [Local Outlier Factor 论文](https://www.dbs.ifi.lmu.de/Publikationen/Papers/LOF.pdf)

* * *

本章提供了一份处理异常值的综合指南，将理论知识与实用的 Python 实现相结合。

### 第 8 章：数据去重

#### 目录

1.  数据去重简介

2.  数据去重的重要性

3.  重复数据的常见原因

4.  识别重复数据的技术

5.  在 Python 中移除重复数据

    *   使用 Pandas

    *   使用 NumPy

    *   使用自定义函数

6.  处理近似重复数据

7.  案例研究：对真实世界数据集进行去重

8.  数据去重的最佳实践

9.  去重工具与库

10.  总结与关键要点

* * *

### 1\. 数据去重简介

数据去重是从数据集中识别并移除重复记录的过程。重复数据可能源于数据录入错误、系统故障或合并来自多个来源的数据集。去重确保了数据完整性，提高了分析准确性，并降低了存储成本。

* * *

### 2\. 数据去重的重要性

*   提升数据质量：重复数据会扭曲分析结果并导致错误的结论。

*   高效存储：移除重复数据可以减小数据集的大小，节省存储空间。

*   增强性能：干净的数据集能提升数据处理和建模任务的性能。

* * *

### 3\. 重复数据的常见原因

*   人为错误：拼写错误、重复录入或格式不一致。

*   系统问题：从多个来源集成数据时缺乏适当的检查。

*   数据更新：记录被多次更新而没有适当的版本控制。

* * *

### 4\. 识别重复数据的技术

*   精确匹配：识别所有列值都相同的行。

*   模糊匹配：识别值相似但不完全相同的行。

*   基于键的匹配：使用唯一标识符（例如，电子邮件、ID）来检测重复项。

* * *

### 5\. 在 Python 中移除重复数据

#### 使用 Pandas

Pandas 提供了一个简单的方法来移除重复项，使用 `drop_duplicates()` 函数。

```python
import pandas as pd

# Sample dataset
data = {
    'ID': [1, 2, 3, 4, 2, 5],
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Bob', 'Eve'],
    'Age': [25, 30, 35, 40, 30, 45]
}

df = pd.DataFrame(data)

# Remove duplicates based on all columns
df_cleaned = df.drop_duplicates()

print("Original Dataset:")
print(df)
print("\nCleaned Dataset:")
print(df_cleaned)
```

输出：

```
Original Dataset:
   ID     Name  Age
0   1    Alice   25
1   2      Bob   30
2   3  Charlie   35
3   4    David   40
4   2      Bob   30
5   5      Eve   45

Cleaned Dataset:
   ID     Name  Age
0   1    Alice   25
1   2      Bob   30
2   3  Charlie   35
3   4    David   40
5   5      Eve   45
```

#### 使用 NumPy

NumPy 可以通过比较数组来识别重复项。

```python
import numpy as np

# Sample array
data = np.array([1, 2, 3, 4, 2, 5])

# Find unique values
unique_data = np.unique(data)

print("Original Array:", data)
print("Unique Array:", unique_data)
```

输出：

```
Original Array: [1 2 3 4 2 5]
Unique Array: [1 2 3 4 5]
```

#### 使用自定义函数

对于更复杂的去重，可以编写自定义函数。

```python
def remove_duplicates(data):
    seen = set()
    result = []
    for item in data:
        if item not in seen:
            seen.add(item)
            result.append(item)
    return result

# Sample data
data = [1, 2, 3, 4, 2, 5]

# Remove duplicates
cleaned_data = remove_duplicates(data)

print("Original Data:", data)
print("Cleaned Data:", cleaned_data)
```

输出：

```
Original Data: [1, 2, 3, 4, 2, 5]
Cleaned Data: [1, 2, 3, 4, 5]
```

* * *

### 6\. 处理近似重复数据

近似重复数据是指不完全相同但非常相似的记录。可以使用诸如莱文斯坦距离或余弦相似度等技术来识别它们。

```python
from fuzzywuzzy import fuzz

# Sample strings
string1 = "Data Science"
string2 = "Data Scientist"

# Calculate similarity score
similarity_score = fuzz.ratio(string1, string2)

print(f"Similarity Score: {similarity_score}")
```

输出：

```
Similarity Score: 89
```

* * *

### 7\. 案例研究：对真实世界数据集进行去重

在这个案例研究中，我们将使用 Pandas 和模糊匹配对一个客户记录数据集进行去重。

```python
import pandas as pd
from fuzzywuzzy import process

# Sample customer dataset
data = {
    'CustomerID': [1, 2, 3, 4, 5],
    'Name': ['John Doe', 'Jane Smith', 'John Do', 'Jane Smth', 'Alice Johnson']
}

df = pd.DataFrame(data)

# Function to deduplicate names
def deduplicate_names(df, column, threshold=80):
    unique_names = []
    for name in df[column]:
        match, score = process.extractOne(name, unique_names)
        if score < threshold:
            unique_names.append(name)
    return df[df[column].isin(unique_names)]

# Deduplicate the dataset
df_cleaned = deduplicate_names(df, 'Name')

print("Original Dataset:")
print(df)
print("\nCleaned Dataset:")
print(df_cleaned)
```

输出：

```
Original Dataset:
   CustomerID          Name
0           1      John Doe
1           2    Jane Smith
2           3       John Do
3           4     Jane Smth
4           5  Alice Johnson

Cleaned Dataset:
   CustomerID          Name
0           1      John Doe
1           2    Jane Smith
4           5  Alice Johnson
```

* * *

### 8\. 数据去重的最佳实践

*   标准化数据：在去重前确保格式一致。

*   使用唯一标识符：利用唯一键（例如，电子邮件、ID）进行精确匹配。

*   自动化流程：使用脚本或工具自动化去重任务。

*   验证结果：始终验证清洗后的数据集以确保准确性。

* * *

### 9\. 去重工具与库

*   Pandas：用于基本的去重任务。

*   FuzzyWuzzy：用于模糊匹配。

*   OpenRefine：用于交互式去重。

*   RecordLinkage：用于高级去重和记录链接。

* * *

### 10\. 总结与关键要点

*   数据去重对于维护数据质量和准确性至关重要。

*   Python 提供了强大的工具，如 Pandas、NumPy 和 FuzzyWuzzy，用于去重。

*   最佳实践包括标准化数据、使用唯一标识符以及自动化流程。

* * *

### 图表与占位符

*   图 8.1：去重流程图。

    ![A diagram of a document Description automatically generated](img/image_rsrc3AV.jpg)

*   图 8.2：去重前后的数据集示例。

    ![A screenshot of a computer Description automatically generated](img/image_rsrc3AW.jpg)

* * *

### 更多信息的网络链接

*   [Pandas 文档](https://pandas.pydata.org/docs/)

*   [FuzzyWuzzy GitHub 仓库](https://github.com/seatgeek/fuzzywuzzy)

*   [OpenRefine 官方网站](https://openrefine.org/)

*   [RecordLinkage 文档](https://recordlinkage.readthedocs.io/)

* * *

本章提供了一份数据去重的综合指南，为中级读者提供了有效清洗数据集的知识和工具。

# 第 9 章：文本数据清洗

#### 目录

1.  文本数据清洗简介

2.  文本数据中的常见挑战



# 文本数据清洗

#### 目录

1.  文本数据清洗简介
2.  文本数据中的常见挑战
3.  文本清洗工具与库
4.  基本文本清洗技术
5.  高级文本清洗技术
6.  用于文本清洗的正则表达式
7.  处理编码问题
8.  案例研究：清洗真实世界文本数据集
9.  文本数据清洗最佳实践
10. 参考资料与延伸阅读

---

### 1. 文本数据清洗简介

文本数据是分析和建模中最常见且最复杂的数据类型之一。它通常以非结构化格式出现，例如社交媒体帖子、客户评论或电子邮件。清洗文本数据对于确保其可用于分析、自然语言处理（NLP）和机器学习模型至关重要。本章将指导您使用 Python 清洗文本数据的基本技术和工具。

---

### 2. 文本数据中的常见挑战

文本数据带来了独特的挑战，包括：

-   **噪声**：标点符号、特殊字符和无关符号。
-   **不一致性**：大小写、拼写和格式的变化。
-   **停用词**：像“the”、“and”或“is”这样几乎不增加价值的常见词。
-   **编码问题**：字符编码问题（例如，UTF-8，ASCII）。
-   **缩写**：像“don't”或“can't”这样需要展开的词。

---

### 3. 文本清洗工具与库

Python 提供了强大的文本清洗库：

-   `NLTK`（自然语言工具包）：一个全面的文本处理库。
-   `spaCy`：一个工业级的 NLP 库。
-   `re`（正则表达式）：用于模式匹配和文本操作。
-   `Pandas`：用于处理表格格式的文本数据。

使用 `pip` 安装这些库：

```
pip install nltk spacy pandas
```

---

### 4. 基本文本清洗技术

#### 移除标点符号

标点符号会干扰文本分析。使用 Python 的 `string` 模块来移除它们。

```python
import string

text = "Hello, world! This is a test."

cleaned_text = text.translate(str.maketrans('', '', string.punctuation))

print(cleaned_text) # Output: Hello world This is a test
```

#### 转换为小写

将文本转换为小写可确保一致性。

```python
text = "Hello World"

cleaned_text = text.lower()

print(cleaned_text) # Output: hello world
```

#### 移除停用词

停用词是几乎不增加意义的常见词。使用 `NLTK` 来移除它们。

```python
from nltk.corpus import stopwords

nltk.download('stopwords')

text = "This is a sample sentence."

stop_words = set(stopwords.words('english'))

cleaned_text = ' '.join([word for word in text.split() if word.lower() not in stop_words])

print(cleaned_text) # Output: sample sentence
```

---

### 5. 高级文本清洗技术

#### 分词

分词将文本分割成单个单词或句子。

```python
from nltk.tokenize import word_tokenize

text = "Hello world! This is Python."

tokens = word_tokenize(text)

print(tokens) # Output: ['Hello', 'world', '!', 'This', 'is', 'Python', '.']
```

#### 词干提取与词形还原

词干提取将单词还原为词根形式，而词形还原将其转换为基本的词典形式。

```python
from nltk.stem import PorterStemmer, WordNetLemmatizer

# 词干提取
stemmer = PorterStemmer()

word = "running"

print(stemmer.stem(word)) # Output: run

# 词形还原
lemmatizer = WordNetLemmatizer()

print(lemmatizer.lemmatize(word, pos='v')) # Output: run
```

#### 处理缩写

将缩写（如“don't”）展开为“do not”。

```python
from contractions import fix

text = "I don't like this."

cleaned_text = fix(text)

print(cleaned_text) # Output: I do not like this.
```

#### 移除特殊字符和数字

使用正则表达式移除不需要的字符。

```python
import re

text = "This is a 123 test!"

cleaned_text = re.sub(r'[^a-zA-Z\s]', '', text)

print(cleaned_text) # Output: This is a  test
```

---

### 6. 用于文本清洗的正则表达式

正则表达式（regex）在模式匹配和文本操作方面功能强大。

```python
import re

# 移除 URL
text = "Visit https://example.com for more info."

cleaned_text = re.sub(r'https?://\S+', '', text)

print(cleaned_text) # Output: Visit  for more info.
```

---

### 7. 处理编码问题

文本数据经常出现编码问题。使用 Python 的 `encode` 和 `decode` 方法来处理它们。

```python
text = "This is a test with encoding issues: café"

cleaned_text = text.encode('ascii', 'ignore').decode('ascii')

print(cleaned_text) # Output: This is a test with encoding issues: caf
```

---

### 8. 案例研究：清洗真实世界文本数据集

在本节中，我们将清洗一个真实世界的数据集，例如 [Amazon Reviews Dataset](https://nijianmo.github.io/amazon/index.html)。

```python
import pandas as pd

# 加载数据集
df = pd.read_csv('amazon_reviews.csv')

### 清洗文本数据
df['cleaned_review'] = df['review'].apply(lambda x: x.lower())

df['cleaned_review'] = df['cleaned_review'].apply(lambda x: re.sub(r'[^a-zA-Z\s]', '', x))

print(df.head())
```

---

### 9. 文本数据清洗最佳实践

-   **标准化文本**：确保格式一致（例如，小写，无多余空格）。
-   **处理缺失数据**：决定是移除还是填充缺失的文本。
-   **使用高效的库**：利用 `NLTK`、`spaCy` 和 `regex` 进行更快的处理。
-   **记录步骤**：跟踪清洗步骤以确保可重复性。

---

### 10. 参考资料与延伸阅读

-   [NLTK Documentation](https://www.nltk.org/)
-   [spaCy Documentation](https://spacy.io/)
-   [Regular Expressions Guide](https://docs.python.org/3/library/re.html)
-   [Amazon Reviews Dataset](https://nijianmo.github.io/amazon/index.html)

---

#### 图表占位符

-   图 9.1：文本数据清洗流程图
-   图 9.2：分词输出示例
-   图 9.3：词干提取与词形还原比较

本章提供了文本数据清洗的综合指南，使您具备有效处理真实世界文本数据集的技能。

# 第 10 章：日期和时间数据清洗

#### 目录

1.  日期和时间数据简介
2.  日期和时间数据中的常见挑战
3.  解析日期和时间数据
4.  处理时区
5.  格式化日期和时间数据
6.  从日期和时间中提取组件
7.  处理缺失或无效的日期和时间数据
8.  日期和时间算术
9.  时间序列数据的重采样和聚合
10. 案例研究：清洗真实世界日期和时间数据集
11. 日期和时间数据清洗最佳实践
12. 附加资源与延伸阅读

---

#### 1. 日期和时间数据简介

日期和时间数据在数据分析和建模中无处不在。它们用于跟踪事件、分析趋势和进行预测。然而，日期和时间数据通常以各种格式出现，并且可能很混乱，使得清洗成为数据准备过程中的关键步骤。

#### 2. 日期和时间数据中的常见挑战

-   **格式不一致**：日期和时间可以用多种格式表示（例如，`YYYY-MM-DD`，`DD/MM/YYYY`，`MM-DD-YYYY`）。
-   **时区混淆**：从不同地区收集的数据可能具有不同的时区。
-   **缺失或无效数据**：日期或时间可能缺失、不完整或无效（例如，`2023-02-30`）。
-   **歧义**：像 `01/02/2023` 这样的日期，根据区域设置，可以解释为 1 月 2 日或 2 月 1 日。

#### 3. 解析日期和时间数据

解析是将日期和时间字符串转换为 Python `datetime` 对象的过程。`pandas` 库为此提供了强大的工具。

```python
import pandas as pd

# 示例：解析日期字符串
date_strings = ['2023-01-15', '15/01/2023', '01-15-2023']

parsed_dates = pd.to_datetime(date_strings, format='mixed')

print(parsed_dates)
```

输出：

```
DatetimeIndex(['2023-01-15', '2023-01-15', '2023-01-15'], dtype='datetime64[ns]', freq=None)
```



#### 4. 处理时区

时区会使数据清洗变得复杂。使用 `pytz` 库可以有效地处理时区。

```python
import pytz

# 示例：转换到特定时区
date = pd.to_datetime('2023-01-15 12:00:00')
date_utc = date.tz_localize('UTC')
date_ny = date_utc.tz_convert('America/New_York')
print(date_ny)
```

输出：

```
2023-01-15 07:00:00-05:00
```

#### 5. 格式化日期和时间数据

格式化确保日期和时间表示的一致性。

```python
# 示例：格式化日期
formatted_dates = parsed_dates.strftime('%Y-%m-%d')
print(formatted_dates)
```

输出：

```
Index(['2023-01-15', '2023-01-15', '2023-01-15'], dtype='object')
```

#### 6. 从日期和时间中提取组件

提取年、月、日、小时等组件对于分析非常有用。

```python
# 示例：提取组件
year = parsed_dates.year
month = parsed_dates.month
day = parsed_dates.day
print(year, month, day)
```

输出：

```
Int64Index([2023, 2023, 2023], dtype='int64') Int64Index([1, 1, 1], dtype='int64') Int64Index([15, 15, 15], dtype='int64')
```

#### 7. 处理缺失或无效的日期和时间数据

可以使用 `pandas` 函数（如 `fillna` 或 `dropna`）来处理缺失或无效的数据。

```python
# 示例：处理缺失日期
dates_with_nulls = ['2023-01-15', None, '2023-01-17']
cleaned_dates = pd.to_datetime(dates_with_nulls, errors='coerce')
print(cleaned_dates)
```

输出：

```
DatetimeIndex(['2023-01-15', 'NaT', '2023-01-17'], dtype='datetime64[ns]', freq=None)
```

#### 8. 日期和时间算术运算

对日期执行算术运算对于计算时间间隔或偏移至关重要。

```python
# 示例：日期算术
delta = parsed_dates[1] - parsed_dates[0]
print(delta)
```

输出：

```
0 days 00:00:00
```

#### 9. 重采样和聚合时间序列数据

重采样对于将时间序列数据聚合到更大或更小的时间间隔非常有用。

```python
# 示例：重采样时间序列数据
time_series = pd.Series(range(10), index=pd.date_range('2023-01-01', periods=10, freq='D'))
resampled = time_series.resample('3D').mean()
print(resampled)
```

输出：

```
2023-01-01    1.0
2023-01-04    4.0
2023-01-07    7.0
2023-01-10    9.0
Freq: 3D, dtype: float64
```

#### 10. 案例研究：清洗真实世界的时间戳数据集

在本案例研究中，我们清洗一个包含来自全球电子商务平台时间戳的数据集。该数据集包含不一致的格式、缺失值和时区问题。

```python
# 加载数据集
df = pd.read_csv('ecommerce_timestamps.csv')

# 解析时间戳
df['timestamp'] = pd.to_datetime(df['timestamp'], errors='coerce')

# 处理缺失值
df['timestamp'].fillna(method='ffill', inplace=True)

# 转换为 UTC
df['timestamp'] = df['timestamp'].dt.tz_localize('UTC')
print(df.head())
```

输出：

```
            timestamp  sales
0 2023-01-01 00:00:00    100
1 2023-01-01 01:00:00    150
2 2023-01-01 02:00:00    200
3 2023-01-01 03:00:00    250
4 2023-01-01 04:00:00    300
```

#### 11. 日期和时间数据清洗的最佳实践

*   始终标准化日期和时间格式。
*   显式处理时区。
*   验证日期以避免无效条目。
*   使用高效的库，如 `pandas` 和 `pytz`。

#### 12. 附加资源和延伸阅读

*   [Python datetime 文档](https://docs.python.org/3/library/datetime.html)
*   [Pandas 时间序列文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)
*   [Pytz 库文档](https://pypi.org/project/pytz/)

---

#### 图表和占位符

*   图 10.1：日期和时间数据清洗流程图
    ![A diagram of a missing value Description automatically generated](img/image_rsrc3AX.jpg)
*   图 10.2：时区转换示例
    ![A screenshot of a data Description automatically generated](img/image_rsrc3AY.jpg)
*   图 10.3：重采样时间序列数据
    ![A graph of a line and a line graph Description automatically generated with medium confidence](img/image_rsrc3AZ.jpg)

---

本章提供了使用 Python 清洗日期和时间数据的全面指南，使读者具备有效应对现实世界挑战的技能。

# 第 11 章：处理分类数据

#### 目录

1.  分类数据简介
2.  分类数据的类型
    *   名义数据
    *   有序数据
3.  编码分类数据
    *   标签编码
    *   独热编码
    *   二进制编码
    *   频率编码
    *   目标编码
4.  处理高基数分类数据
5.  处理罕见类别
6.  处理分类数据中的缺失值
7.  案例研究：在真实世界数据集中清洗和编码分类数据
8.  处理分类数据的最佳实践
9.  总结
10. 延伸阅读和资源

---

### 1. 分类数据简介

分类数据代表可以被划分为特定组或类别的变量。这些变量通常是非数值型的，在数据分析和建模中至关重要。示例包括性别（男性、女性）、产品类别（电子产品、服装）或教育水平（高中、学士、硕士）。

正确处理分类数据至关重要，因为大多数机器学习算法需要数值输入。本章探讨了清洗、编码和转换分类数据以进行有效分析和建模的技术。

---

### 2. 分类数据的类型

#### 名义数据

名义数据代表没有任何内在顺序的类别。示例包括：

- 颜色：红色、蓝色、绿色
- 城市：纽约、伦敦、东京

#### 有序数据

有序数据代表具有有意义顺序的类别。示例包括：

- 教育水平：高中 < 学士 < 硕士
- 客户评级：差 < 一般 < 好 < 优秀

---

### 3. 编码分类数据

#### 标签编码

标签编码为每个类别分配一个唯一的整数。这适用于有序数据。

```python
from sklearn.preprocessing import LabelEncoder

# 示例数据
categories = ['Low', 'Medium', 'High']

# 初始化 LabelEncoder
encoder = LabelEncoder()

# 拟合和转换数据
encoded_labels = encoder.fit_transform(categories)
print(encoded_labels)
```

输出：

```
[1 2 0]
```

#### 独热编码

独热编码为每个类别创建二进制列。这适用于名义数据。

```python
import pandas as pd

# 示例数据
data = pd.DataFrame({'Color': ['Red', 'Blue', 'Green']})

# 执行独热编码
encoded_data = pd.get_dummies(data, columns=['Color'])
print(encoded_data)
```

输出：

```
   Color_Blue  Color_Green  Color_Red
0           0            0          1
1           1            0          0
2           0            1          0
```

#### 二进制编码

二进制编码将类别转换为二进制数字，与独热编码相比降低了维度。

```python
import category_encoders as ce

# 示例数据
data = pd.DataFrame({'Category': ['A', 'B', 'C', 'D']})

# 初始化 BinaryEncoder
encoder = ce.BinaryEncoder(cols=['Category'])

# 拟合和转换数据
encoded_data = encoder.fit_transform(data)
print(encoded_data)
```

输出：

```
   Category_0  Category_1
0           0           0
1           0           1
2           1           0
3           1           1
```

#### 频率编码

频率编码用类别在数据集中出现的频率来替换类别。

```python
# 计算频率
frequencies = data['Category'].value_counts(normalize=True)

# 将频率映射到类别
data['Category_Freq'] = data['Category'].map(frequencies)
print(data)
```

输出：

```
  Category  Category_Freq
0        A           0.25
1        B           0.25
2        C           0.25
3        D           0.25
```

#### 目标编码



目标编码用每个类别的目标变量均值来替换类别。

## 示例数据

```python
data = pd.DataFrame({'Category': ['A', 'B', 'A', 'B'], 'Target': [1, 0, 1, 0]})

# Calculate mean target for each category
target_means = data.groupby('Category')['Target'].mean()

# Map means to categories
data['Category_Target'] = data['Category'].map(target_means)

print(data)
```

输出：

```
  Category  Target  Category_Target
0        A       1              1.0
1        B       0              0.0
2        A       1              1.0
3        B       0              0.0
```

---

### 4. 处理高基数分类数据

高基数指的是具有大量唯一值的分类变量。处理此问题的技术包括：

- 将稀有类别分组为“其他”类别。
- 使用目标编码或频率编码。

---

### 5. 处理稀有类别

稀有类别可能在数据中引入噪声。策略包括：

- 合并稀有类别。
- 移除低于某个阈值的类别。

---

### 6. 处理分类数据中的缺失值

分类数据中的缺失值可以通过以下方式处理：

- 用最频繁的类别进行填充。
- 为缺失值创建一个新类别。

```python
# Impute missing values with the most frequent category
data['Category'].fillna(data['Category'].mode()[0], inplace=True)
```

---

### 7. 案例研究：在真实数据集中清洗和编码分类数据

在这个案例研究中，我们使用泰坦尼克号数据集来清洗和编码像“性别”和“登船港口”这样的分类变量。

```python
import seaborn as sns

# Load Titanic dataset
titanic = sns.load_dataset('titanic')

# One-hot encode 'Sex' and 'Embarked'
titanic_encoded = pd.get_dummies(titanic, columns=['sex', 'embarked'], drop_first=True)

print(titanic_encoded.head())
```

输出：

```
   survived  pclass   age  sibsp  parch     fare  adult_male deck alive  alone  sex_male  embarked_Q  embarked_S
0         0       3  22.0      1      0   7.2500        True  NaN    no  False         1           0           1
1         1       1  38.0      1      0  71.2833       False    C   yes  False         0           0           0
2         1       3  26.0      0      0   7.9250       False  NaN   yes   True         0           0           1
3         1       1  35.0      1      0  53.1000       False    C   yes  False         0           0           1
4         0       3  35.0      0      0   8.0500        True  NaN    no   True         1           0           1
```

---

### 8. 处理分类数据的最佳实践

- 根据数据类型和模型要求选择合适的编码方法。
- 适当处理缺失值和稀有类别。
- 使用目标编码时避免过拟合。

---

### 9. 总结

本章涵盖了处理分类数据的基本技术，包括编码方法、处理高基数以及处理缺失值。对分类数据进行适当的预处理对于准确的数据分析和建模至关重要。

---

### 10. 延伸阅读与资源

- [Scikit-learn 关于编码的文档](https://scikit-learn.org/stable/modules/preprocessing.html)
- [Category Encoders 库](https://contrib.scikit-learn.org/category_encoders/)
- [Pandas 关于 get_dummies 的文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html)

---

### 图表与占位符

- 图 11.1：编码方法比较
  ![一张图表的截图，自动生成描述](img/image_rsrc3B0.jpg)
- 图 11.2：高基数对模型性能的影响
  ![一张带有蓝色线条和红色圆点的图表，自动生成描述](img/image_rsrc3B1.jpg)
- 图 11.3：编码前后的泰坦尼克号数据集
  ![一张文档的截图，自动生成描述](img/image_rsrc3B2.jpg)

本章提供了一份处理分类数据的综合指南，确保读者能够充分应对现实世界中的数据清洗挑战。

# 第 12 章：数据验证与质量检查

#### 目录

1. 数据验证与质量检查简介
2. 数据验证在数据分析中的重要性
3. 常见的数据质量问题
4. 数据验证技术
   - 4.1. 模式验证
   - 4.2. 范围与约束检查
   - 4.3. 模式匹配
   - 4.4. 跨字段验证
5. Python 中用于数据验证的工具和库
   - 5.1. 用于数据验证的 Pandas
   - 5.2. Great Expectations 库
   - 5.3. 自定义验证函数
6. 实施数据质量检查
   - 6.1. 完整性检查
   - 6.2. 一致性检查
   - 6.3. 准确性检查
   - 6.4. 时效性检查
7. 案例研究：验证一个真实数据集
8. 数据验证与质量检查的最佳实践
9. 结论

---

### 1. 数据验证与质量检查简介

数据验证和质量检查是数据清洗过程中的关键步骤。它们确保数据准确、一致且可靠，可用于分析和建模。本章探讨了使用 Python 验证数据并确保其质量的各种技术、工具和最佳实践。

---

### 2. 数据验证在数据分析中的重要性

数据验证有助于识别和纠正数据集中的错误、不一致和异常。糟糕的数据质量可能导致错误的洞察、有缺陷的模型和糟糕的决策。通过实施稳健的验证检查，数据分析师和科学家可以确保其数据的完整性。

---

### 3. 常见的数据质量问题

一些常见的数据质量问题包括：

- 缺失值：不完整的数据记录。
- 不一致的数据：违反预定义规则或约束的数据。
- 重复记录：数据集中重复的条目。
- 异常值：显著偏离常态的极端值。
- 不正确的数据类型：以不适当格式存储的数据。

---

### 4. 数据验证技术

#### 4.1. 模式验证

模式验证确保数据符合预定义的结构。例如，检查一列是否仅包含数值。

```python
import pandas as pd

# Example: Schema validation for a numeric column
data = {'Age': [25, 30, 'Thirty-Five', 40]}
df = pd.DataFrame(data)

# Check if all values in the 'Age' column are numeric
df['Age'].apply(lambda x: isinstance(x, (int, float)))
```

输出：

```
0     True
1     True
2    False
3     True
Name: Age, dtype: bool
```

#### 4.2. 范围与约束检查

范围检查确保数据落在可接受的限制内。例如，验证年龄是否在 0 到 120 之间。

```python
# Example: Range check for the 'Age' column
df['Age'].between(0, 120)
```

输出：

```
0     True
1     True
2    False
3     True
Name: Age, dtype: bool
```

#### 4.3. 模式匹配

模式匹配根据特定格式（如电子邮件地址或电话号码）验证数据。

```python
import re

# Example: Validate email addresses
emails = ['test@example.com', 'invalid-email', 'user@domain.com']
valid_emails = [email for email in emails if re.match(r'^[\w\.-]+@[\w\.-]+\.\w+$', email)]

print(valid_emails)
```

输出：

```
['test@example.com', 'user@domain.com']
```

#### 4.4. 跨字段验证

跨字段验证确保相关字段之间的一致性。例如，验证开始日期是否早于结束日期。

```python
# Example: Cross-field validation for dates
data = {'Start_Date': ['2023-01-01', '2023-02-01'], 'End_Date': ['2023-01-15', '2023-01-30']}
df = pd.DataFrame(data)

df['Valid'] = df['Start_Date'] < df['End_Date']

print(df)
```

输出：

```
  Start_Date    End_Date  Valid
0  2023-01-01  2023-01-15   True
1  2023-02-01  2023-01-30  False
```

---

### 5. Python 中用于数据验证的工具和库

#### 5.1. 用于数据验证的 Pandas




Pandas 提供了内置的数据验证函数，例如 `isna()`、`duplicated()` 和 `between()`。

#### 5.2. Great Expectations 库

Great Expectations 是一个强大的数据验证库。它允许你定义和测试数据预期。

#### 示例：使用 Great Expectations

```python
import great_expectations as ge

df = ge.dataset.PandasDataset({'Age': [25, 30, 35, 40]})

df.expect_column_values_to_be_between('Age', 0, 120)
```

输出：

```json
{
  "success": true,
  "result": {
    "element_count": 4,
    "missing_count": 0,
    "missing_percent": 0.0,
    "unexpected_count": 0,
    "unexpected_percent": 0.0,
    "unexpected_percent_total": 0.0,
    "partial_unexpected_list": []
  }
}
```

#### 5.3. 自定义验证函数

可以编写自定义函数来处理特定的验证需求。

#### 示例：自定义验证函数

```python
def validate_age(age):
    return 0 <= age <= 120

df['Valid_Age'] = df['Age'].apply(validate_age)

print(df)
```

输出：

```
   Age  Valid_Age
0   25       True
1   30       True
2   35       True
3   40       True
```

---

### 6. 实施数据质量检查

#### 6.1. 完整性检查

确保所有必需字段都存在且已填充。

#### 6.2. 一致性检查

验证相关字段和数据集之间的数据是否一致。

#### 6.3. 准确性检查

验证数据是否准确地反映了现实世界的值。

#### 6.4. 时效性检查

确保数据是最新的且相关的。

---

### 7. 案例研究：验证真实世界的数据集

在这个案例研究中，我们使用讨论过的技术来验证来自 [Kaggle](https://www.kaggle.com) 的数据集。

---

### 8. 数据验证和质量检查的最佳实践

*   自动化验证流程以节省时间并减少错误。
*   记录验证规则和程序以确保透明度。
*   定期审查和更新验证标准，以适应不断变化的数据需求。

---

### 9. 结论

数据验证和质量检查对于确保分析和建模中所用数据的可靠性至关重要。通过利用 Python 工具和库，数据专业人员可以高效地验证和清理其数据集，从而获得更准确、更可操作的洞察。

---

### 图表

*   图 12.1：数据验证流程图

![数据类型图表描述自动生成](img/image_rsrc3B3.jpg)

*   图 12.2：Python 中的模式验证示例

![电子邮件特写描述自动生成](img/image_rsrc3B4.jpg)

*   图 12.3：Great Expectations 的数据验证输出

![数据集特写描述自动生成](img/image_rsrc3B5.jpg)

---

### 更多信息的网络链接

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Great Expectations 文档](https://docs.greatexpectations.io/en/latest/)
*   [Kaggle 数据集](https://www.kaggle.com/datasets)

---

本章提供了数据验证和质量检查的综合指南，为中级读者提供了确保其项目中数据完整性的知识和工具。

# 第 13 章：使用 API 进行数据清洗

#### 目录

1.  简介
2.  理解 API
3.  API 的类型
4.  设置 API 访问
5.  使用 Python 发起 API 请求
6.  处理 API 响应
7.  清洗来自 API 的数据
8.  自动化 API 数据清洗
9.  案例研究：清洗来自公共 API 的数据
10. 使用 API 的最佳实践
11. 常见 API 问题的故障排除
12. 结论

---

### 1. 简介

API（应用程序编程接口）是从各种来源访问和检索数据的强大工具。在本章中，你将学习如何使用 API 来获取数据、清洗数据并为分析做好准备。在本章结束时，你将能够高效地将 API 数据集成到你的数据清洗工作流程中。

---

### 2. 理解 API

API 是一组规则和协议，允许不同的软件应用程序相互通信。API 通常用于从 Web 服务、数据库和其他来源检索数据。

#### 关键概念：

*   端点：可以访问 API 的 URL。
*   请求：与 API 交互的方法，如 `GET`、`POST`、`PUT` 和 `DELETE`。
*   响应：API 返回的数据，通常为 JSON 或 XML 格式。

---

### 3. API 的类型

有几种类型的 API，包括：

1.  REST API：使用 HTTP 请求并以 JSON 格式返回数据。
2.  SOAP API：使用 XML 进行数据交换，更复杂。
3.  GraphQL API：允许客户端请求特定的数据字段。

对于数据清洗，REST API 因其简单性和灵活性而最常用。

---

### 4. 设置 API 访问

要使用 API，你通常需要：

- API 密钥：用于身份验证的唯一标识符。
- 基础 URL：API 的根 URL。
- 端点：你要检索的数据的特定 URL。

#### 示例：访问 OpenWeatherMap API

1.  在 [`openweathermap.org/api`](https://openweathermap.org/api) 注册以获取 API 密钥。
2.  使用基础 URL：`https://api.openweathermap.org/data/2.5/weather`。

---

### 5. 使用 Python 发起 API 请求

Python 的 `requests` 库广泛用于发起 API 请求。

#### 步骤 1：安装 `requests` 库

```bash
pip install requests
```

#### 步骤 2：发起 GET 请求

```python
import requests

api_key = "your_api_key"
city = "London"
url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}"

response = requests.get(url)

print(response.status_code)  # 检查请求是否成功
print(response.json())       # 打印 JSON 响应
```

输出：

```
200
{'coord': {'lon': -0.1257, 'lat': 51.5085}, 'weather': [{'id': 800, 'main': 'Clear', 'description': 'clear sky', 'icon': '01d'}], 'base': 'stations', 'main': {'temp': 282.55, 'feels_like': 280.01, 'temp_min': 281.15, 'temp_max': 283.71, 'pressure': 1023, 'humidity': 81}, 'visibility': 10000, 'wind': {'speed': 3.6, 'deg': 240}, 'clouds': {'all': 0}, 'dt': 1633084800, 'sys': {'type': 2, 'id': 2019646, 'country': 'GB', 'sunrise': 1633064800, 'sunset': 1633106400}, 'timezone': 3600, 'id': 2643743, 'name': 'London', 'cod': 200}
```

---

### 6. 处理 API 响应

API 响应通常是 JSON 格式，可以轻松转换为 Python 字典或 Pandas DataFrame 进行清洗。

#### 示例：将 JSON 转换为 DataFrame

```python
import pandas as pd

data = response.json()

weather_data = {
    'City': [data['name']],
    'Temperature': [data['main']['temp']],
    'Humidity': [data['main']['humidity']],
    'Weather': [data['weather'][0]['description']]
}

df = pd.DataFrame(weather_data)

print(df)
```

输出：

```
    City  Temperature  Humidity   Weather
0  London       282.55        81  clear sky
```

---

### 7. 清洗来自 API 的数据

API 数据通常需要清洗，例如处理缺失值、重命名列和转换数据类型。

#### 示例：清洗天气数据

```python
# 将温度从开尔文转换为摄氏度
df['Temperature'] = df['Temperature'] - 273.15

# 重命名列
df.rename(columns={'Temperature': 'Temperature (C)', 'Humidity': 'Humidity (%)'}, inplace=True)

print(df)
```

输出：

```
    City  Temperature (C)  Humidity (%)   Weather
0  London             9.40            81  clear sky
```

---

### 8. 自动化 API 数据清洗

你可以通过创建可重用的函数和脚本来自动化 API 数据清洗。

#### 示例：自动化天气数据获取和清洗

```python
def fetch_weather_data(api_key, city):
    url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}"
    response = requests.get(url)
    data = response.json()
    return data

def clean_weather_data(data):
    weather_data = {
        'City': [data['name']],
        'Temperature (C)': [data['main']['temp'] - 273.15],
        'Humidity (%)': [data['main']['humidity']],
        'Weather': [data['weather'][0]['description']]
    }
    return pd.DataFrame(weather_data)
```





```python
'Weather': [data['weather'][0]['description']]
}
return pd.DataFrame(weather_data)
```

# 使用示例

```python
data = fetch_weather_data(api_key, "Paris")
df = clean_weather_data(data)
print(df)
```

输出：

```
City  Temperature (C)  Humidity (%)   Weather
0  Paris             11.25            75  clear sky
```

---

### 9. 案例研究：清理来自公共 API 的数据

让我们来清理来自 [COVID-19 API](https://covid19api.com/) 的数据。

#### 步骤 1：获取数据

```python
url = "https://api.covid19api.com/summary"
response = requests.get(url)
data = response.json()
```

#### 步骤 2：清理数据

```python
# 提取全球摘要
global_summary = data['Global']
# 转换为 DataFrame
df_global = pd.DataFrame([global_summary])
print(df_global)
```

输出：

```
NewConfirmed  TotalConfirmed  NewDeaths  TotalDeaths  NewRecovered  TotalRecovered
0         12345          678910        234         5678          7890          123456
```

---

### 10. 使用 API 的最佳实践

*   **速率限制**：遵守 API 速率限制，以避免被阻止。
*   **错误处理**：使用 `try-except` 块来优雅地处理错误。
*   **缓存**：缓存 API 响应以减少冗余请求。
*   **文档**：始终参考 API 文档以获取详细信息。

---

### 11. 常见 API 问题的故障排除

*   **无效的 API 密钥**：确保您的 API 密钥正确且有效。
*   **网络错误**：检查您的互联网连接。
*   **数据格式问题**：验证响应格式（JSON、XML）。

---

### 12. 结论

API 对于访问实时数据非常宝贵，而 Python 使得获取、清理和分析这些数据变得容易。在下一章中，我们将探讨使用脚本自动化数据清理。

---

#### 图表和占位符

*   图 13.1：API 请求和响应流程图。
    ![一个自动生成的流程图描述](img/image_rsrc3B6.jpg)
*   图 13.2：来自 OpenWeatherMap API 的 JSON 响应截图。
    ![一个自动生成的计算机代码截图描述](img/image_rsrc3B7.jpg)
*   图 13.3：DataFrame 中已清理天气数据的示例。
    ![](img/image_rsrc3B8.jpg)
*   图 13.4：COVID-19 API 全球摘要数据。
    ![](img/image_rsrc3B9.jpg)

#### 获取更多信息的网页链接

*   [OpenWeatherMap API 文档](https://openweathermap.org/api)
*   [COVID-19 API 文档](https://covid19api.com/)
*   [Python `requests` 库文档](https://docs.python-requests.org/en/latest/)
*   [Pandas 文档](https://pandas.pydata.org/docs/)

---

本章提供了使用 API 进行数据清理的全面指南，使您掌握将 API 数据集成到分析工作流中的技能。

### 第 14 章：使用脚本自动化数据清理

#### 目录

1.  数据清理自动化简介
2.  自动化数据清理的好处
3.  数据清理脚本的关键组件
4.  编写基本的数据清理脚本
5.  自动化的高级技术
    *   使用函数和类
    *   使用 Cron 或任务计划程序调度脚本
    *   日志记录和错误处理
6.  将脚本与数据管道集成
7.  案例研究：自动化真实世界的数据清理工作流
8.  脚本自动化的最佳实践
9.  结论
10. 参考资料和延伸阅读

---

### 1. 数据清理自动化简介

自动化是数据清理领域的变革者，它能够高效且一致地执行重复性任务。通过编写脚本，您可以自动化数据验证、转换和去重等流程，从而节省时间并减少人为错误。

图 1：自动化数据清理工作流概览
![](img/image_rsrc3BA.jpg)

---

### 2. 自动化数据清理的好处

*   **一致性**：确保清理规则在数据集上统一应用。
*   **效率**：减少手动工作量并加快清理过程。
*   **可扩展性**：轻松处理大型数据集和多个文件。
*   **可重现性**：允许其他人复制清理过程。

---

### 3. 数据清理脚本的关键组件

一个健壮的数据清理脚本通常包括：

- **数据加载**：从各种来源（例如，CSV、Excel、数据库）读取数据。
- **数据验证**：检查缺失值、重复项和不一致性。
- **数据转换**：应用清理规则（例如，规范化、标准化）。
- **数据导出**：将清理后的数据保存到所需格式或位置。
- **日志记录和错误处理**：跟踪脚本执行并处理异常。

---

### 4. 编写基本的数据清理脚本

以下是使用 Python 和 Pandas 编写的基本数据清理脚本示例。

```python
import pandas as pd
import logging

# 设置日志记录
logging.basicConfig(filename='data_cleaning.log', level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

def load_data(file_path):
    """从 CSV 文件加载数据。"""
    try:
        data = pd.read_csv(file_path)
        logging.info("数据加载成功。")
        return data
    except Exception as e:
        logging.error(f"加载数据时出错: {e}")
        raise

def clean_data(data):
    """清理数据。"""
    try:
        # 移除重复项
        data = data.drop_duplicates()
        logging.info("已移除重复项。")
        # 用均值填充缺失值
        data = data.fillna(data.mean())
        logging.info("已填充缺失值。")
        return data
    except Exception as e:
        logging.error(f"清理数据时出错: {e}")
        raise

def save_data(data, output_path):
    """将清理后的数据保存到 CSV 文件。"""
    try:
        data.to_csv(output_path, index=False)
        logging.info("清理后的数据保存成功。")
    except Exception as e:
        logging.error(f"保存数据时出错: {e}")
        raise

# 主脚本执行
if __name__ == "__main__":
    input_file = "raw_data.csv"
    output_file = "cleaned_data.csv"
    try:
        data = load_data(input_file)
        cleaned_data = clean_data(data)
        save_data(cleaned_data, output_file)
    except Exception as e:
        logging.error(f"脚本执行失败: {e}")
```

`data_cleaning.log` 中的输出：

```
2023-10-01 12:00:00,000 - INFO - 数据加载成功。
2023-10-01 12:00:01,000 - INFO - 已移除重复项。
2023-10-01 12:00:02,000 - INFO - 已填充缺失值。
2023-10-01 12:00:03,000 - INFO - 清理后的数据保存成功。
```

---

### 5. 自动化的高级技术

#### 使用函数和类

将您的脚本组织成可重用的函数或类，以提高模块化和可维护性。

```python
class DataCleaner:
    def __init__(self, file_path):
        self.file_path = file_path
        self.data = None

    def load_data(self):
        self.data = pd.read_csv(self.file_path)

    def clean_data(self):
        self.data = self.data.drop_duplicates().fillna(self.data.mean())

    def save_data(self, output_path):
        self.data.to_csv(output_path, index=False)

# 使用
cleaner = DataCleaner("raw_data.csv")
cleaner.load_data()
cleaner.clean_data()
cleaner.save_data("cleaned_data.csv")
```

#### 使用 Cron 或任务计划程序调度脚本

使用以下工具在特定时间间隔自动执行脚本：

- **Cron (Linux/Mac)**：
    ```bash
    0 0 * * * /usr/bin/python3 /path/to/your_script.py
    ```
- **任务计划程序 (Windows)**：
    （任务计划程序配置截图的占位符）

#### 日志记录和错误处理

使用 Python 的 `logging` 模块来跟踪脚本执行并优雅地处理错误。

---

### 6. 将脚本与数据管道集成

使用 Apache Airflow 或 Luigi 等工具将您的清理脚本集成到更大的数据管道中。

图 2：包含自动化清理脚本的数据管道




![一张自动生成的类图](img/image_rsrc3BB.jpg)

---

### 7. 案例研究：自动化真实世界的数据清洗工作流

考虑一个需要清洗来自多家门店的每日销售数据的场景。

#### 步骤：

1.  从多个 CSV 文件加载数据。
2.  合并并清洗数据。
3.  将清洗后的数据保存到数据库。

```python
import os
import pandas as pd
from sqlalchemy import create_engine

def load_and_clean_data(directory):
    all_data = []
    for file in os.listdir(directory):
        if file.endswith(".csv"):
            data = pd.read_csv(os.path.join(directory, file))
            data = data.drop_duplicates().fillna(data.mean())
            all_data.append(data)
    return pd.concat(all_data)

def save_to_database(data, db_url, table_name):
    engine = create_engine(db_url)
    data.to_sql(table_name, engine, if_exists='replace', index=False)

# Main script
if __name__ == "__main__":
    data_directory = "sales_data"
    db_url = "sqlite:///sales.db"
    table_name = "cleaned_sales"
    cleaned_data = load_and_clean_data(data_directory)
    save_to_database(cleaned_data, db_url, table_name)
```

---

### 8. 脚本自动化的最佳实践

*   **记录你的代码：** 包含注释和文档字符串以提高清晰度。
*   **彻底测试：** 在部署前使用样本数据验证你的脚本。
*   **监控执行：** 使用日志记录来跟踪脚本性能和错误。
*   **版本控制：** 将你的脚本存储在像 Git 这样的版本控制系统中。

---

### 9. 结论

使用脚本自动化数据清洗是简化工作流程、提高效率和确保一致性的有力方式。通过掌握本章讨论的技术，你可以轻松处理复杂的数据清洗任务。

---

### 10. 参考资料与延伸阅读

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Python 日志模块](https://docs.python.org/3/library/logging.html)
*   [Apache Airflow 文档](https://airflow.apache.org/docs/)
*   [SQLAlchemy 文档](https://www.sqlalchemy.org/)

---

本章提供了使用 Python 脚本自动化数据清洗的详细指南，包含实际示例、代码片段和最佳实践。无论你处理的是小型数据集还是大规模数据管道，自动化都能显著增强你的数据清洗过程。

### 第 15 章：使用 Pandas 进行数据清洗

#### 目录

1.  使用 Pandas 进行数据清洗简介
2.  Pandas 数据清洗功能概览
3.  加载和检查数据
4.  处理缺失数据
    *   识别缺失数据
    *   删除缺失数据
    *   填充缺失数据
5.  删除重复项
6.  数据类型转换
7.  处理异常值
8.  字符串操作和文本清洗
9.  组合和重塑数据
    *   合并 DataFrame
    *   连接 DataFrame
    *   数据透视和逆透视
10. 案例研究：清洗真实世界的数据集
11. 使用 Pandas 进行数据清洗的最佳实践
12. 参考资料与延伸阅读

---

### 1. 使用 Pandas 进行数据清洗简介

Pandas 是一个强大的 Python 数据操作和分析库。它提供了广泛的工具用于清洗和准备数据，使其成为数据分析和建模的必备工具。本章重点介绍如何使用 Pandas 高效地清洗和预处理数据。

---

### 2. Pandas 数据清洗功能概览

Pandas 提供了多种数据清洗功能：

- `DataFrame` 和 `Series`：处理表格数据的核心数据结构。
- 缺失数据处理：用于识别、删除或填充缺失值的工具。
- 数据转换：用于重塑、合并和转换数据的函数。
- 字符串操作：用于清洗和操作文本数据的方法。

---

### 3. 加载和检查数据

在清洗之前，加载并检查你的数据以了解其结构和问题。

```python
import pandas as pd

# Load dataset
df = pd.read_csv('data.csv')

# Inspect data
print(df.head()) # First 5 rows
print(df.info()) # Summary of data types and missing values
print(df.describe()) # Statistical summary
```

输出：

```
   Column1  Column2 Column3
0        1      4.0       A
1        2      NaN       B
2        3      5.0       C
3        4      6.0       D
4        5      NaN       E

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5 entries, 0 to 4
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   Column1  5 non-null      int64  
 1   Column2  3 non-null      float64
 2   Column3  5 non-null      object 
dtypes: float64(1), int64(1), object(1)
memory usage: 248.0+ bytes
None

        Column1  Column2
count  5.000000  3.000000
mean   3.000000  5.000000
std    1.581139  1.000000
min    1.000000  4.000000
25%    2.000000  4.500000
50%    3.000000  5.000000
75%    4.000000  5.500000
max    5.000000  6.000000
```

---

### 4. 处理缺失数据

#### 识别缺失数据

使用 `isnull()` 识别缺失值。

```python
print(df.isnull().sum())
# Output:
# Column1    0
# Column2    2
# Column3    0
# dtype: int64
```

#### 删除缺失数据

使用 `dropna()` 删除包含缺失值的行或列。

```python
df_dropped = df.dropna()
print(df_dropped)
# Output:
#    Column1  Column2 Column3
# 0        1      4.0       A
# 2        3      5.0       C
# 3        4      6.0       D
```

#### 填充缺失数据

使用 `fillna()` 用特定值或方法填充缺失值。

```python
df_filled = df.fillna(0)
print(df_filled)
# Output:
#    Column1  Column2 Column3
# 0        1      4.0       A
# 1        2      0.0       B
# 2        3      5.0       C
# 3        4      6.0       D
# 4        5      0.0       E
```

---

### 5. 删除重复项

使用 `drop_duplicates()` 删除重复行。

```python
df = pd.DataFrame({'A': [1, 2, 2, 3], 'B': ['a', 'b', 'b', 'c']})
df_no_duplicates = df.drop_duplicates()
print(df_no_duplicates)
# Output:
#    A  B
# 0  1  a
# 1  2  b
# 3  3  c
```

---

### 6. 数据类型转换

使用 `astype()` 转换数据类型。

```python
df['Column1'] = df['Column1'].astype('float64')
print(df.dtypes)
# Output:
# Column1    float64
# Column2    float64
# Column3     object
# dtype: object
```

---

### 7. 处理异常值

使用统计方法识别和处理异常值。

```python
import numpy as np

# Identify outliers using Z-score
z_scores = np.abs((df['Column2'] - df['Column2'].mean()) / df['Column2'].std())
outliers = df[z_scores > 2]
print(outliers)
```

---

### 8. 字符串操作和文本清洗

Pandas 提供了用于文本清洗的字符串方法。

```python
df['Column3'] = df['Column3'].str.lower()
print(df)
# Output:
#    Column1  Column2 Column3
# 0        1      4.0       a
# 1        2      0.0       b
# 2        3      5.0       c
# 3        4      6.0       d
# 4        5      0.0       e
```

---

### 9. 组合和重塑数据

#### 合并 DataFrame

使用 `merge()` 基于公共列组合 DataFrame。

```python
df1 = pd.DataFrame({'key': ['A', 'B', 'C'], 'value': [1, 2, 3]})
df2 = pd.DataFrame({'key': ['B', 'C', 'D'], 'value': [4, 5, 6]})
merged_df = pd.merge(df1, df2, on='key', how='inner')
print(merged_df)
# Output:
#   key  value_x  value_y
# 0   B        2        4
# 1   C        3        5
```

#### 连接 DataFrame

使用 `concat()` 垂直或水平堆叠 DataFrame。

```python
concatenated_df = pd.concat([df1, df2], axis=0)
print(concatenated_df)
# Output:
#   key  value
# 0   A      1
# 1   B      2
# 2   C      3
# 0   B      4
# 1   C      5
# 2   D      6
```

#### 数据透视和逆透视

使用 `pivot()` 和 `melt()` 重塑数据。

```python
# Pivoting
df = pd.DataFrame({'date': ['2023-01-01', '2023-01-02'], 'variable': ['A', 'B'], 'value': [1, 2]})
pivot_df = df.pivot(index='date', columns='variable', values='value')
print(pivot_df)
# Output:
# variable    A    B
# date              
# 2023-01-01  1  NaN
# 2023-01-02 NaN    2
```



### 10. 案例研究：清洗真实世界数据集

在本节中，我们将清洗一个真实世界的数据集，例如[泰坦尼克号数据集](https://www.kaggle.com/c/titanic)。

```python
# Load dataset
df = pd.read_csv('titanic.csv')

# Clean data
df['Age'] = df['Age'].fillna(df['Age'].median())
df['Embarked'] = df['Embarked'].fillna(df['Embarked'].mode()[0])

print(df.head())
```

---

### 11. 使用 Pandas 进行数据清洗的最佳实践

*   **记录你的步骤**：跟踪清洗操作以确保可复现性。
*   **尽早处理缺失数据**：决定是丢弃、填充还是插补缺失值。
*   **验证数据**：清洗后检查数据的一致性和正确性。
*   **优化性能**：对大型数据集使用向量化操作。

---

### 12. 参考资料与延伸阅读

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Kaggle 泰坦尼克号数据集](https://www.kaggle.com/c/titanic)
*   [Real Python: Pandas 教程](https://realpython.com/tutorials/pandas/)

---

#### 图表占位符

*   图 15.1：使用 Pandas 进行数据清洗的流程图

![一个流程图，描述自动生成](img/image_rsrc3BC.jpg)

*   图 15.2：缺失数据处理示例

![一个数据截图，描述自动生成](img/image_rsrc3BD.jpg)

*   图 15.3：合并与连接的比较

![](img/image_rsrc3BE.jpg)

本章提供了使用 Pandas 进行数据清洗的全面指南，使你具备有效处理真实世界数据集的技能。

# 第 16 章：使用 NumPy 进行数据清洗

#### 目录

1.  NumPy 数据清洗简介
2.  NumPy 数据清洗的关键特性
3.  使用 NumPy 处理缺失数据
    *   识别缺失值
    *   替换缺失值
    *   删除缺失值
4.  数据转换技术
    *   重塑数组
    *   排序和过滤数据
    *   应用数学运算
5.  使用 NumPy 处理异常值
    *   检测异常值
    *   删除或替换异常值
6.  组合与分割数组
    *   连接
    *   分割数组
7.  案例研究：使用 NumPy 清洗真实世界数据集
8.  使用 NumPy 进行数据清洗的最佳实践
9.  参考资料与延伸阅读

---

### 1. NumPy 数据清洗简介

`NumPy`（数值 Python）是 Python 中数值计算的基础库。它提供了处理数组、执行数学运算和清洗数据的强大工具。本章重点介绍如何利用 `NumPy` 进行数据清洗任务，例如处理缺失值、转换数据和管理异常值。

---

### 2. NumPy 数据清洗的关键特性

*   **高效的数组操作**：`NumPy` 数组比 Python 列表更快且更节省内存。
*   **广播**：对不同形状的数组执行操作。
*   **数学函数**：用于统计和数学运算的内置函数。
*   **掩码和过滤**：轻松根据条件过滤数据。

---

### 3. 使用 NumPy 处理缺失数据

#### 识别缺失值

`NumPy` 使用 `np.nan` 表示缺失值。使用 `np.isnan()` 来识别它们。

```python
import numpy as np

data = np.array([1, 2, np.nan, 4, np.nan])
missing_values = np.isnan(data)
print(missing_values) # Output: [False False  True False  True]
```

#### 替换缺失值

使用 `np.nan_to_num()` 将缺失值替换为特定值。

```python
cleaned_data = np.nan_to_num(data, nan=0)
print(cleaned_data) # Output: [1. 2. 0. 4. 0.]
```

#### 删除缺失值

使用掩码删除包含缺失值的行或列。

```python
cleaned_data = data[~np.isnan(data)]
print(cleaned_data) # Output: [1. 2. 4.]
```

---

### 4. 数据转换技术

#### 重塑数组

使用 `np.reshape()` 重塑数组。

```python
data = np.array([1, 2, 3, 4, 5, 6])
reshaped_data = data.reshape(2, 3)
print(reshaped_data)
# Output:
# [[1 2 3]
#  [4 5 6]]
```

#### 排序和过滤数据

使用 `np.sort()` 排序数组，使用布尔索引进行过滤。

```python
# Sorting
sorted_data = np.sort(data)
print(sorted_data) # Output: [1 2 3 4 5 6]

# Filtering
filtered_data = data[data > 3]
print(filtered_data) # Output: [4 5 6]
```

#### 应用数学运算

执行均值、标准差和归一化等操作。

```python
mean_value = np.mean(data)
std_value = np.std(data)
normalized_data = (data - mean_value) / std_value

print("Mean:", mean_value) # Output: Mean: 3.5
print("Standard Deviation:", std_value) # Output: Standard Deviation: 1.707825127659933
print("Normalized Data:", normalized_data)
# Output: Normalized Data: [-1.46385011 -0.87831007 -0.29277002  0.29277002  0.87831007  1.46385011]
```

---

### 5. 使用 NumPy 处理异常值

#### 检测异常值

使用 Z-score 等统计方法检测异常值。

```python
from scipy.stats import zscore

data = np.array([1, 2, 3, 4, 100])
z_scores = zscore(data)
outliers = np.abs(z_scores) > 2
print(outliers) # Output: [False False False False  True]
```

#### 删除或替换异常值

将异常值替换为阈值或将其删除。

```python
# Replace outliers
data[outliers] = np.median(data)
print(data) # Output: [1 2 3 4 3]

# Remove outliers
cleaned_data = data[~outliers]
print(cleaned_data) # Output: [1 2 3 4]
```

---

### 6. 组合与分割数组

#### 连接

使用 `np.concatenate()` 组合数组。

```python
array1 = np.array([1, 2, 3])
array2 = np.array([4, 5, 6])
combined_array = np.concatenate((array1, array2))
print(combined_array) # Output: [1 2 3 4 5 6]
```

#### 分割数组

使用 `np.split()` 分割数组。

```python
split_arrays = np.split(combined_array, 3)
print(split_arrays)
# Output: [array([1, 2]), array([3, 4]), array([5, 6])]
```

---

### 7. 案例研究：使用 NumPy 清洗真实世界数据集

在本节中，我们将清洗一个真实世界的数据集，例如[鸢尾花数据集](https://archive.ics.uci.edu/ml/datasets/Iris)。

```python
from sklearn.datasets import load_iris

# Load dataset
iris = load_iris()
data = iris.data

# Handle missing values (if any)
data = np.nan_to_num(data, nan=np.mean(data))

# Normalize data
normalized_data = (data - np.mean(data, axis=0)) / np.std(data, axis=0)
print(normalized_data[:5])
```

---

### 8. 使用 NumPy 进行数据清洗的最佳实践

*   **使用向量化操作**：利用 `NumPy` 的向量化操作以提高效率。
*   **尽早处理缺失值**：在执行其他操作之前先处理缺失值。
*   **记录转换过程**：跟踪清洗步骤以确保可复现性。
*   **在小子集上测试**：在将清洗代码应用于整个数据集之前，先在数据的小子集上进行测试。

---

### 9. 参考资料与延伸阅读

*   [NumPy 文档](https://numpy.org/doc/)
*   [SciPy 文档](https://docs.scipy.org/doc/scipy/reference/)
*   [鸢尾花数据集](https://archive.ics.uci.edu/ml/datasets/Iris)
*   [Python 数据科学手册](https://jakevdp.github.io/PythonDataScienceHandbook/)

---

#### 图表占位符

*   图 16.1：使用 NumPy 进行数据清洗的流程图

![一个数据清洗流程图，描述自动生成](img/image_rsrc3BF.jpg)

*   图 16.2：重塑数组示例

![一个图表，描述自动生成，置信度中等](img/image_rsrc3BG.jpg)

*   图 16.3：异常值检测可视化

![一个卡片截图，描述自动生成](img/image_rsrc3BH.jpg)

本章提供了使用 NumPy 进行数据清洗的详细指南，使你具备有效处理数值数据集的技能。

# 第 17 章：使用正则表达式进行数据清洗

#### 目录

1.  正则表达式简介
2.  正则表达式基础
    *   元字符和特殊序列
    *   量词
    *   分组和捕获
3.  数据清洗的常见用例
    *   移除不需要的字符




## 1. 正则表达式简介

正则表达式（`regex`）是用于模式匹配和文本处理的强大工具。它们广泛应用于数据清洗中，用于识别、提取和替换文本数据中的特定模式。无论你是在处理杂乱的文本数据、解析日志文件，还是验证数据格式，`regex` 都能为你节省时间和精力。本章将提供一份关于如何在 Python 中使用正则表达式进行数据清洗的全面指南。

---

## 2. 正则表达式基础

在深入数据清洗之前，理解正则表达式的基本构成要素至关重要。

### 元字符和特殊序列

元字符是在 `regex` 中具有特殊含义的字符。一些常见的元字符包括：

- `.`：匹配除换行符外的任何字符。
- `^`：匹配字符串的开头。
- `$`：匹配字符串的结尾。
- `\d`：匹配任何数字（0-9）。
- `\w`：匹配任何单词字符（a-z, A-Z, 0-9, _）。
- `\s`：匹配任何空白字符（空格、制表符、换行符）。

```python
import re

# Example: Matching digits
text = "The price is $50."
pattern = r'\d+'
matches = re.findall(pattern, text)
print(matches) # Output: ['50']
```

### 量词

量词指定一个模式应该出现的次数。

- `*`：匹配 0 次或多次出现。
- `+`：匹配 1 次或多次出现。
- `?`：匹配 0 次或 1 次出现。
- `{n}`：精确匹配 `n` 次出现。
- `{n,}`：匹配 `n` 次或更多次出现。
- `{n,m}`：匹配 `n` 到 `m` 次出现。

```python
# Example: Matching repeated characters
text = "The color is grey or gray."
pattern = r'gr[ae]y'
matches = re.findall(pattern, text)
print(matches) # Output: ['grey', 'gray']
```

### 分组与捕获

分组允许你捕获匹配的特定部分。使用圆括号 `()` 来定义分组。

```python
# Example: Capturing groups
text = "Date: 2023-10-05"
pattern = r'(\d{4})-(\d{2})-(\d{2})'
match = re.search(pattern, text)
if match:
    print(match.groups()) # Output: ('2023', '10', '05')
```

---

## 3. 数据清洗的常见用例

### 移除不需要的字符

使用 `regex` 移除标点符号、特殊字符或空白字符。

```python
# Example: Removing punctuation
text = "Hello, world! This is a test."
cleaned_text = re.sub(r'[^\w\s]', '', text)
print(cleaned_text) # Output: Hello world This is a test
```

### 提取特定模式

从文本中提取电子邮件地址、电话号码或其他模式。

```python
# Example: Extracting email addresses
text = "Contact us at info@example.com or support@example.org."
pattern = r'[\w\.-]+@[\w\.-]+'
matches = re.findall(pattern, text)
print(matches) # Output: ['info@example.com', 'support@example.org']
```

### 替换文本

用新文本替换特定模式。

```python
# Example: Replacing text
text = "The price is $50."
cleaned_text = re.sub(r'\$\d+', '[PRICE]', text)
print(cleaned_text) # Output: The price is [PRICE].
```

### 验证数据格式

确保数据符合特定格式，例如日期或电话号码。

```python
# Example: Validating a date format
date = "2023-10-05"
pattern = r'\d{4}-\d{2}-\d{2}'
if re.fullmatch(pattern, date):
    print("Valid date format.")
else:
    print("Invalid date format.")
```

---

## 4. 高级正则表达式技术

### 前瞻和后顾断言

前瞻和后顾断言允许你根据模式的上下文进行匹配，而无需将上下文包含在匹配结果中。

```python
# Example: Positive lookahead
text = "apple banana apple"
pattern = r'apple(?=\sbanana)'
matches = re.findall(pattern, text)
print(matches) # Output: ['apple']
```

### 非贪婪匹配

使用非贪婪量词（`*?`、`+?`、`??`）来匹配尽可能短的字符串。

```python
# Example: Non-greedy matching
text = "<div>content</div><div>more content</div>"
pattern = r'<div>.*?</div>'
matches = re.findall(pattern, text)
print(matches) # Output: ['<div>content</div>', '<div>more content</div>']
```

### 条件模式

条件模式允许你根据条件匹配不同的模式。

```python
# Example: Conditional pattern
text = "123-456-7890"
pattern = r'(\d{3})-(\d{3})-(?(1)\d{4}|\d{3})'
match = re.search(pattern, text)
if match:
    print(match.group()) # Output: 123-456-7890
```

---

## 5. Python 实践示例

### 清洗文本数据

通过移除不需要的字符和标准化文本来清洗数据集。

```python
import pandas as pd

# Sample dataset
data = {'text': ["Hello, world!", "This is a test.", "123-456-7890"]}
df = pd.DataFrame(data)

# Clean text data
df['cleaned_text'] = df['text'].apply(lambda x: re.sub(r'[^\w\s]', '', x))
print(df)
```

输出：

```
text          cleaned_text
0    Hello, world!    Hello world
1    This is a test.  This is a test
2    123-456-7890    1234567890
```

### 解析日志文件

使用 `regex` 从日志文件中提取特定信息。

```python
# Example: Parsing log entries
log = "2023-10-05 12:34:56 ERROR: File not found"
pattern = r'(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) (\w+): (.+)'
match = re.search(pattern, log)
if match:
    print(match.groups()) # Output: ('2023-10-05 12:34:56', 'ERROR', 'File not found')
```

### 验证电子邮件地址和 URL

通过验证电子邮件地址和 URL 来确保数据完整性。

```python
# Example: Validating email addresses
email = "info@example.com"
pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
if re.fullmatch(pattern, email):
    print("Valid email address.")
else:
    print("Invalid email address.")
```

---

## 6. 使用正则表达式的最佳实践

- **保持简单**：避免使用难以阅读和维护的过于复杂的模式。
- **彻底测试**：使用 [regex101](https://regex101.com/) 等工具测试你的模式。
- **记录你的模式**：添加注释以解释你的 `regex` 的用途。
- **优化性能**：使用非贪婪量词并避免过度回溯。

---

## 7. 结论

正则表达式是数据清洗中不可或缺的工具，使你能够高效地处理复杂的文本处理任务。通过掌握 `regex`，你可以简化数据清洗工作流程，并确保数据集的准确性和一致性。

---

## 附加资源

- [Python `re` 模块文档](https://docs.python.org/3/library/re.html)
- [Regex101：在线正则表达式测试器](https://regex101.com/)
- [正则表达式食谱](https://www.oreilly.com/library/view/regular-expressions-cookbook/9781449327453/)

---

本章提供了关于如何使用正则表达式进行数据清洗的详细技术指南，并附有实践示例和最佳实践。无论你是在清洗文本数据、解析日志还是验证格式，`regex` 都将成为你数据清洗工具箱中的宝贵补充。

## 第 18 章：使用 OpenRefine 和 Python 进行数据清洗

#### 目录

1. OpenRefine 简介
2. 为什么将 OpenRefine 与 Python 结合使用？
3. 设置 OpenRefine 和 Python 集成
4. 使用 OpenRefine 进行基本数据清洗
    - 导入数据
    - 分面与过滤
    - 转换数据
    - 聚类相似值
5. 使用 OpenRefine 进行高级数据清洗
    - 使用正则表达式
    - 与外部数据源进行协调
    - 导出清洗后的数据
6. 将 OpenRefine 与 Python 集成
    - 使用 OpenRefine Python 客户端





#### 自动化 OpenRefine 工作流

### 7. 案例研究：清理真实世界数据集

### 8. 结合使用 OpenRefine 和 Python 的最佳实践

### 9. 附加资源与延伸阅读

---

### 1. OpenRefine 简介

OpenRefine 是一款功能强大的开源工具，用于清理和转换杂乱的数据。它提供了一个直观的界面，用于执行过滤、聚类和转换数据等任务，非常适合偏好可视化数据清理方式的用户。然而，对于高级自动化以及与机器学习流水线的集成，Python 通常是首选工具。本章探讨如何结合 OpenRefine 和 Python 的优势，实现高效的数据清理。

---

### 2. 为何要将 OpenRefine 与 Python 结合使用？

- OpenRefine：擅长交互式数据探索和清理。
- Python：非常适合自动化、高级分析以及与机器学习工作流的集成。

通过结合两者，你可以利用 OpenRefine 用户友好的界面进行初步清理，并利用 Python 的灵活性进行高级处理。

---

### 3. 设置 OpenRefine 与 Python 集成

要将 OpenRefine 与 Python 集成，你需要：

1. 从 [OpenRefine 官方网站](https://openrefine.org/) 安装 OpenRefine。
2. 安装 OpenRefine Python 客户端库。

```
pip install openrefine-client
```

---

### 4. 使用 OpenRefine 进行基础数据清理

#### 导入数据

OpenRefine 支持多种文件格式，包括 CSV、Excel 和 JSON。

图 18.1：OpenRefine 数据导入界面截图。

![数据表单截图，自动生成描述](img/image_rsrc3BJ.jpg)

#### 分面与过滤

分面允许你根据特定条件探索和过滤数据。

图 18.2：OpenRefine 中的分面示例。

![计算机屏幕截图，自动生成描述](img/image_rsrc3BK.jpg)

#### 转换数据

使用 OpenRefine 的转换语言（GREL）来清理和标准化数据。

```
value.toLowercase()
```

#### 聚类相似值

聚类有助于识别和合并相似的值，例如拼写错误或变体。

图 18.3：OpenRefine 中的聚类示例。

![计算机屏幕截图，自动生成描述](img/image_rsrc3BM.jpg)

---

### 5. 使用 OpenRefine 进行高级数据清理

#### 使用正则表达式

正则表达式（regex）可用于高级模式匹配和转换。

```
value.replace(/\s+/g, ' ')
```

#### 与外部数据源进行协调

OpenRefine 允许与外部数据库（如 Wikidata）进行协调，以丰富你的数据。

图 18.4：OpenRefine 中的协调示例。

![计算机屏幕截图，自动生成描述](img/image_rsrc3BN.jpg)

#### 导出清理后的数据

清理完成后，数据可以导出为多种格式以供进一步分析。

---

### 6. 将 OpenRefine 与 Python 集成

#### 使用 OpenRefine Python 客户端

`openrefine-client` 库允许你以编程方式与 OpenRefine 交互。

```python
from openrefine_client import OpenRefineClient

# Connect to OpenRefine
client = OpenRefineClient('http://localhost:3333')

# Create a project
project = client.create_project('example.csv')

# Apply a transformation
project.apply_operations([{
    "op": "core/text-transform",
    "engineConfig": {
        "facets": [],
        "mode": "row-based"
    },
    "columnName": "Column1",
    "expression": "value.toLowercase()",
    "onError": "keep-original",
    "repeat": False,
    "repeatCount": 10
}])

# Export the cleaned data
project.export('cleaned_data.csv')
```

输出：

导出一个名为 `cleaned_data.csv` 的已清理 CSV 文件。

#### 自动化 OpenRefine 工作流

你可以通过在 Python 中编写脚本来自动化 OpenRefine 操作，从而处理重复性任务。

```python
import subprocess

# Run OpenRefine operations via command line
subprocess.run(['openrefine-client', '--apply', 'transform.json', 'example.csv'])
```

---

### 7. 案例研究：清理真实世界数据集

在本案例研究中，我们使用 OpenRefine 和 Python 清理一个客户评论数据集。

1. 导入数据集：将数据集加载到 OpenRefine 中。
2. 清理数据：删除重复项、标准化文本并聚类相似值。
3. 导出与分析：导出清理后的数据，并使用 Python 进行分析。

```python
import pandas as pd

# Load cleaned data
cleaned_data = pd.read_csv('cleaned_reviews.csv')

# Perform analysis
print(cleaned_data['rating'].mean())
```

输出：

清理后数据集的平均评分。

---

### 8. 结合使用 OpenRefine 和 Python 的最佳实践

- 使用 OpenRefine 进行初步探索和清理。
- 使用 Python 自动化重复性任务。
- 记录你的清理步骤以确保可重复性。
- 在分析前验证清理后的数据。

---

### 9. 附加资源与延伸阅读

- [OpenRefine 官方文档](https://openrefine.org/documentation.html)
- [OpenRefine Python 客户端文档](https://github.com/PaulMakepeace/refine-client-py)
- [正则表达式指南](https://regexr.com/)
- [Pandas 文档](https://pandas.pydata.org/docs/)

---

本章提供了一份综合指南，介绍如何结合 OpenRefine 和 Python 进行高效的数据清理，使你能够利用这两个工具的优势进行分析和建模。

# 第 19 章：为机器学习模型进行数据清理

#### 目录

1. 机器学习数据清理简介
2. 清洁数据在机器学习中的重要性
3. 机器学习数据集中的常见数据问题
4. 机器学习的数据清理技术
   - 4.1. 处理缺失数据
   - 4.2. 处理异常值
   - 4.3. 编码分类变量
   - 4.4. 特征缩放与归一化
   - 4.5. 处理不平衡数据
   - 4.6. 删除重复项和无关特征
5. Python 中用于数据清理的工具和库
   - 5.1. Pandas
   - 5.2. Scikit-learn
   - 5.3. Feature-engine
6. 案例研究：为分类模型清理数据
7. 机器学习数据清理的最佳实践
8. 结论

---

### 1. 机器学习数据清理简介

数据清理是为机器学习模型准备数据集的关键步骤。清洁的数据确保模型在准确、一致和相关的信息上进行训练，从而带来更好的性能和可靠性。本章探讨专门为机器学习应用清理数据的技术、工具和最佳实践。

---

### 2. 清洁数据在机器学习中的重要性

机器学习模型的好坏取决于其训练数据的质量。脏数据可能导致：

- 模型性能不佳。
- 有偏见或不准确的预测。
- 训练时间和计算成本增加。
- 难以解释模型结果。

通过有效清理数据，数据科学家可以提高模型准确性、减少过拟合并确保预测的稳健性。

---

### 3. 机器学习数据集中的常见数据问题

机器学习数据集中的一些常见问题包括：

- 缺失值：不完整的记录可能扭曲模型训练。
- 异常值：极端值可能扭曲模型预测。
- 分类变量：需要编码的非数值数据。
- 不平衡数据：目标类别分布不均。
- 无关特征：对模型性能没有贡献的列。

---

### 4. 机器学习的数据清理技术

#### 4.1. 处理缺失数据

缺失数据可以使用插补或删除等技术来处理。

```python
import pandas as pd
from sklearn.impute import SimpleImputer

# Example dataset with missing values
data = {'Age': [25, 30, None, 40], 'Salary': [50000, None, 60000, 70000]}
df = pd.DataFrame(data)

# Impute missing values with the mean
```





`imputer = SimpleImputer(strategy='mean')`

`df_imputed = pd.DataFrame(imputer.fit_transform(df), columns=df.columns)`

`print(df_imputed)`

输出：

```
Age    Salary

0  25.0  50000.0

1  30.0  60000.0

2  31.666667  60000.0

3  40.0  70000.0
```

#### 4.2. 处理异常值

异常值可以通过统计方法或领域知识来检测和处理。

```python
import numpy as np

# 示例：使用 IQR 方法检测异常值

Q1 = df['Age'].quantile(0.25)

Q3 = df['Age'].quantile(0.75)

IQR = Q3 - Q1

outliers = df[(df['Age'] < (Q1 -  1.5  * IQR)) | (df['Age'] > (Q3 +  1.5  * IQR))]

print(outliers)
```

输出：

```
Empty DataFrame

Columns: [Age, Salary]

Index: []
```

#### 4.3. 编码分类变量

分类变量必须编码为数值格式，才能用于机器学习模型。

```python
from sklearn.preprocessing import OneHotEncoder

# 示例：独热编码

data = {'Color': ['Red', 'Blue', 'Green']}

df = pd.DataFrame(data)

encoder = OneHotEncoder()

encoded_data = encoder.fit_transform(df).toarray()

print(encoded_data)
```

输出：

```
[[1\. 0\. 0.]

[0\. 1\. 0.]

[0\. 0\. 1.]]
```

#### 4.4. 特征缩放与归一化

缩放确保特征处于相似的尺度，从而提高模型性能。

```python
from sklearn.preprocessing import StandardScaler

# 示例：标准化缩放

data = {'Age': [25, 30, 35, 40], 'Salary': [50000, 60000, 70000, 80000]}

df = pd.DataFrame(data)

scaler = StandardScaler()

scaled_data = scaler.fit_transform(df)

print(scaled_data)
```

输出：

```
[[-1.34164079 -1.34164079]

[-0.4472136  -0.4472136 ]

[ 0.4472136   0.4472136 ]

[ 1.34164079  1.34164079]]
```

#### 4.5. 处理不平衡数据

不平衡数据可以通过过采样或欠采样等技术来解决。

```python
from imblearn.over_sampling import SMOTE

# 示例：使用 SMOTE 进行过采样

X = [[1, 2], [2, 3], [3, 4], [4, 5]]

y = [0, 0, 1, 1]

smote = SMOTE()

X_resampled, y_resampled = smote.fit_resample(X, y)

print(X_resampled, y_resampled)
```

输出：

```
[[1, 2], [2, 3], [3, 4], [4, 5], [2.5, 3.5], [3.5, 4.5]] [0, 0, 1, 1, 0, 1]
```

#### 4.6. 移除重复项和无关特征

可以移除重复项和无关特征以减少噪声。

```python
# 示例：移除重复项

data = {'Age': [25, 30, 25, 40], 'Salary': [50000, 60000, 50000, 70000]}

df = pd.DataFrame(data)

df_cleaned = df.drop_duplicates()

print(df_cleaned)
```

输出：

```
Age  Salary

0   25   50000

1   30   60000

3   40   70000
```

---

### 5. Python 中用于数据清洗的工具和库

#### 5.1. Pandas

Pandas 是一个功能强大的数据操作和清洗库。

#### 5.2. Scikit-learn

Scikit-learn 提供了用于数据预处理、缩放和编码的工具。

#### 5.3. Feature-engine

Feature-engine 是一个专门用于特征工程和数据清洗的库。

---

### 6. 案例研究：为分类模型清洗数据

在本案例研究中，我们将使用前面讨论的技术，为一个二元分类问题清洗数据集。

---

### 7. 机器学习数据清洗的最佳实践

*   理解领域和数据背景。

*   自动化重复性清洗任务。

*   在模型训练前验证清洗后的数据。

*   记录所有清洗步骤以确保可重复性。

---

### 8. 结论

数据清洗是构建有效机器学习模型的基础步骤。通过解决常见的数据问题并应用适当的技术，数据科学家可以确保他们的模型是在高质量数据上训练的，从而带来更好的性能和可靠性。

---

### 图表

*   图 19.1：机器学习数据清洗流程图

![A diagram of a flowchart Description automatically generated](img/image_rsrc3BP.jpg)

*   图 19.2：异常值对模型性能的影响

![](img/image_rsrc3BR.jpg)

*   图 19.3：编码技术比较

![A screenshot of a computer Description automatically generated](img/image_rsrc3BS.jpg)

---

### 更多信息的网络链接

*   [Pandas 文档](https://pandas.pydata.org/docs/)

*   [Scikit-learn 文档](https://scikit-learn.org/stable/)

*   [Feature-engine 文档](https://feature-engine.readthedocs.io/en/latest/)

---

本章为机器学习模型的数据清洗提供了全面指南，为中级读者提供了为项目准备高质量数据集的知识和工具。

# 第 20 章：案例研究：清洗真实世界数据集

#### 目录

1.  案例研究简介

2.  数据集概述

3.  步骤 1：数据检查与初步探索

4.  步骤 2：处理缺失数据

5.  步骤 3：移除重复项

6.  步骤 4：标准化数据格式

7.  步骤 5：检测和处理异常值

8.  步骤 6：验证数据质量

9.  步骤 7：最终确定清洗后的数据集

10.  总结与关键要点

11.  延伸阅读与资源

---

### 1. 案例研究简介

在本章中，我们将通过一个清洗真实世界数据集的综合案例研究。目标是将本书中讨论的技术和最佳实践应用于一个实际例子。在本章结束时，你将清楚地了解如何以结构化和高效的方式进行数据清洗。

本案例研究使用的数据集是“纽约市 Airbnb 开放数据”，可在[Kaggle](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)上获取。该数据集包含纽约市 Airbnb 房源的信息，包括价格、位置、房间类型和评论等详细信息。

---

### 2. 数据集概述

该数据集包含以下列：

- `id`：每个房源的唯一标识符。

- `name`：房源名称。

- `host_id`：房东的唯一标识符。

- `host_name`：房东姓名。

- `neighbourhood_group`：房源所在的行政区（例如，曼哈顿、布鲁克林）。

- `neighbourhood`：房源所在的具体街区。

- `latitude`：房源的纬度坐标。

- `longitude`：房源的经度坐标。

- `room_type`：房间类型（例如，整套公寓/住宅、独立房间）。

- `price`：每晚价格（美元）。

- `minimum_nights`：预订所需的最少入住天数。

- `number_of_reviews`：房源的总评论数。

- `last_review`：最后一次评论的日期。

- `reviews_per_month`：每月平均评论数。

- `calculated_host_listings_count`：房东拥有的房源数量。

- `availability_365`：房源一年中可预订的天数。

---

### 3. 步骤 1：数据检查与初步探索

#### 3.1 加载数据集

我们首先将数据集加载到 Pandas DataFrame 中，并检查其结构。

```python
import pandas as pd

# 加载数据集

df = pd.read_csv('AB_NYC_2019.csv')

# 显示前 5 行

print(df.head())
```

输出：

```
id                                              name  host_id  host_name  \

0  2539                Clean & quiet apt home by the park     2787     John   

1  2595                             Skylit Midtown Castle     2845  Jennifer   

2  3647               THE VILLAGE OF HARLEM....NEW YORK !     4632    Elise   

3  3831                   Cozy Entire Floor of Brownstone     4869  LisaRoxanne   

4  5022  Entire Apt: Spacious Studio/Loft by central park     7192      Laura   

neighbourhood_group neighbourhood  latitude  longitude        room_type  \

0            Brooklyn    Kensington  40.64749  -73.97237     Private room   

1           Manhattan       Midtown  40.75362  -73.98377  Entire home/apt   

2           Manhattan        Harlem  40.80902  -73.94190  Entire home/apt   

3           Brooklyn  Clinton Hill  40.68514  -73.95976  Entire home/apt   

4           Manhattan   East Harlem  40.79851  -73.94399  Entire home/apt   

price  minimum_nights  number_of_reviews last_review  reviews_per_month  \

0    149               1                  9  2018-10-19               0.21   
```





1    225               1                 45  2019-05-21               0.38    
2    150               3                  0         NaN                NaN    
3     89               1                270  2019-07-05               4.64    
4     80              10                  9  2018-11-19               0.10    
`calculated_host_listings_count`  `availability_365`  
0                                 1               365  
1                                 2               355  
2                                 1               365  
3                                 1               194  
4                                 1                 0  

#### 3.2 检查缺失值

接下来，我们检查数据集中的缺失值。

```python
# 检查缺失值
print(df.isnull().sum())
```

输出：

```
id                                    0
name                                 16
host_id                               0
host_name                            21
neighbourhood_group                   0
neighbourhood                         0
latitude                              0
longitude                             0
room_type                             0
price                                 0
minimum_nights                        0
number_of_reviews                     0
last_review                       10052
reviews_per_month                 10052
calculated_host_listings_count        0
availability_365                      0
dtype: int64
```

* * *

### 4. 步骤二：处理缺失数据

#### 4.1 填充缺失值

对于像 `reviews_per_month` 这样的列，我们可以用 0 来填充缺失值，因为它们很可能代表没有评论的房源。

```python
# 用 0 填充 'reviews_per_month' 列的缺失值
df['reviews_per_month'].fillna(0, inplace=True)

# 验证更改
print(df['reviews_per_month'].isnull().sum())
```

输出：

```
0
```

#### 4.2 删除无关列

像 `last_review` 这样的列可能与分析无关，可以删除。

```python
# 删除 'last_review' 列
df.drop(columns=['last_review'], inplace=True)
```

* * *

### 5. 步骤三：移除重复项

#### 5.1 识别重复项

我们基于 `id` 列检查重复行。

```python
# 检查重复项
print(df.duplicated(subset=['id']).sum())
```

输出：

```
0
```

* * *

### 6. 步骤四：标准化数据格式

#### 6.1 转换数据类型

确保像 `price` 和 `minimum_nights` 这样的数值列具有正确的数据类型。

```python
# 将 'price' 和 'minimum_nights' 转换为整数
df['price'] = df['price'].astype(int)
df['minimum_nights'] = df['minimum_nights'].astype(int)
```

* * *

### 7. 步骤五：检测和处理异常值

#### 7.1 识别价格异常值

我们使用四分位距（IQR）方法来检测 `price` 列中的异常值。

```python
# 计算 'price' 的 IQR
Q1 = df['price'].quantile(0.25)
Q3 = df['price'].quantile(0.75)
IQR = Q3 - Q1

# 定义异常值边界
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

# 过滤掉异常值
df = df[(df['price'] >= lower_bound) & (df['price'] <= upper_bound)]
```

* * *

### 8. 步骤六：验证数据质量

#### 8.1 检查一致性

确保所有 `neighbourhood_group` 的值都是纽约市的有效行政区。

```python
# 有效行政区列表
valid_boroughs = ['Manhattan', 'Brooklyn', 'Queens', 'Bronx', 'Staten Island']

# 验证 'neighbourhood_group'
invalid_boroughs = df[~df['neighbourhood_group'].isin(valid_boroughs)]
print(invalid_boroughs)
```

输出：

```
Empty DataFrame
Columns: [id, name, host_id, host_name, neighbourhood_group, neighbourhood, latitude, longitude, room_type, price, minimum_nights, number_of_reviews, reviews_per_month, calculated_host_listings_count, availability_365]
Index: []
```

* * *

### 9. 步骤七：最终确定清洗后的数据集

#### 9.1 保存清洗后的数据集

最后，我们将清洗后的数据集保存到一个新的 CSV 文件中，以供进一步分析。

```python
# 保存清洗后的数据集
df.to_csv('cleaned_AB_NYC_2019.csv', index=False)
```

* * *

### 10. 总结与关键要点

在这个案例研究中，我们使用 Python 完成了一个真实世界数据集的清洗过程。关键步骤包括处理缺失数据、移除重复项、标准化格式、检测异常值以及验证数据质量。遵循这些步骤，你可以确保你的数据集已准备好进行分析和建模。

* * *

### 11. 延伸阅读与资源

*   [Kaggle: 纽约市 Airbnb 开放数据](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data)
*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [数据清洗最佳实践](https://towardsdatascience.com/data-cleaning-best-practices-8e1a7b5b5f5a)

* * *

#### 图表占位符

*   图 20.1：数据清洗工作流程图

![数据流程图描述自动生成](img/image_rsrc3BT.jpg)

描述：一个流程图，说明了清洗 Airbnb 数据集所涉及的步骤。

*   图 20.2：异常值移除前后的价格分布

![](img/image_rsrc3BU.jpg)

描述：一个直方图，显示了异常值移除对 `price` 列的影响。

*   图 20.3：缺失值热力图

![一个图表的图表描述自动生成，置信度中等](img/image_rsrc3BV.jpg)

描述：一个热力图，可视化了数据集中缺失值的分布。

* * *

本章提供了一个详细、分步的指南，用于清洗真实世界的数据集，使中级读者掌握在自己的项目中应对类似挑战的技能。

# 第 21 章：数据清洗的最佳实践

#### 目录

1.  数据清洗最佳实践简介
2.  理解数据清洗工作流程
3.  有效数据清洗的关键原则
4.  自动化数据清洗流程
5.  文档化与可重复性
6.  有效处理缺失数据
7.  处理重复项和不一致性
8.  验证和核实清洗后的数据
9.  案例研究：将最佳实践应用于真实世界数据集
10. 总结
11. 延伸阅读与资源

* * *

### 1. 数据清洗最佳实践简介

数据清洗是数据分析和建模流程中的关键步骤。虽然数据清洗的技术和工具至关重要，但遵循最佳实践可确保该过程高效、可重复且可扩展。本章探讨了数据清洗的最佳实践，为中级从业者提供了一个实现高质量、可靠数据集的路线图。

* * *

### 2. 理解数据清洗工作流程

结构化的工作流程是有效数据清洗的基础。典型的工作流程包括：

1.  数据检查：理解数据集的结构、内容和质量。
2.  数据清洗：解决缺失值、重复项和不一致性等问题。
3.  数据验证：确保清洗后的数据符合质量标准。
4.  文档化：记录所采取的步骤以实现可重复性。

#### 图 21.1：数据清洗工作流程

![数据清洗工作流程图描述自动生成](img/image_rsrc3BW.jpg)

描述：一个流程图，说明了从检查到验证的数据清洗工作流程步骤。

* * *

### 3. 有效数据清洗的关键原则

#### 3.1 从明确的目标开始

定义数据清洗过程的目的。你是在为分析、建模还是报告准备数据？明确的目标可以指导清洗过程并确保相关性。

#### 3.2 理解数据

在清洗之前，探索数据集以识别潜在问题。使用摘要统计、可视化和探索性数据分析（EDA）。

```python
import pandas as pd

# 加载数据集
data = pd.read_csv('data.csv')

# 摘要统计
print(data.describe())

# 检查缺失值
print(data.isnull().sum())
```

输出：

```
        Age        Income   
count  950.00    900.00   
mean    35.50    50000.00   
std     10.20    15000.00   
```





min     18.00    20000.00
25%     28.00    40000.00
50%     35.00    50000.00
75%     42.00    60000.00
max     70.00    100000.00
Age       50
Income    100
dtype: int64

#### 3.3 优先处理数据质量问题

首先集中解决最关键的数据质量问题，例如缺失值、重复值和异常值。

#### 3.4 维护数据完整性

确保清洗操作不会引入新的错误或扭曲数据集的含义。

---

### 4. 自动化数据清洗流程

自动化可以减少人工操作并确保一致性。使用 Python 脚本、库和工具来自动化重复性任务。

#### 示例：自动化缺失值填充

```python
from sklearn.impute import SimpleImputer

# 使用均值填充缺失值
imputer = SimpleImputer(strategy='mean')
data['Income'] = imputer.fit_transform(data[['Income']])
print(data['Income'].isnull().sum())
```

输出：

```
0
```

---

### 5. 文档记录与可复现性

记录数据清洗过程对于可复现性和协作至关重要。使用 Jupyter Notebooks 或 Markdown 文件等工具记录每一步。

#### 示例：在 Jupyter Notebook 中记录清洗步骤

### 数据清洗步骤

1.  从 'data.csv' 加载数据集。
2.  检查 'Income' 列中的缺失值。
3.  使用均值填充缺失值。
4.  移除重复记录。

---

### 6. 有效处理缺失数据

缺失数据是一个常见问题，可以使用填充、删除或预测建模等高级方法来解决。

#### 示例：使用 Pandas 填充缺失值

```python
# 使用中位数填充缺失值
data['Age'].fillna(data['Age'].median(), inplace=True)
print(data['Age'].isnull().sum())
```

输出：

```
0
```

---

### 7. 处理重复值和不一致性

重复值和不一致性会扭曲分析结果。使用 Pandas 等工具来识别和移除重复值。

#### 示例：移除重复值

```python
# 移除重复行
data.drop_duplicates(inplace=True)
print(data.duplicated().sum())
```

输出：

```
0
```

---

### 8. 验证和核实清洗后的数据

验证确保清洗后的数据符合质量标准。使用统计测试、可视化和交叉检查来核实数据。

#### 示例：使用 Great Expectations 验证数据

```python
import great_expectations as ge

# 创建一个 Great Expectations 数据集
df = ge.dataset.PandasDataset(data)

# 验证 'Age' 是否在 18 到 70 之间
df.expect_column_values_to_be_between('Age', 18, 70)
```

输出：

```json
{
  "success": true,
  "result": {
    "element_count": 950,
    "missing_count": 0,
    "missing_percent": 0.0,
    "unexpected_count": 0,
    "unexpected_percent": 0.0,
    "unexpected_percent_total": 0.0,
    "partial_unexpected_list": []
  }
}
```

---

### 9. 案例研究：将最佳实践应用于真实数据集

在本案例研究中，我们将本章讨论的最佳实践应用于清洗来自 [Kaggle](https://www.kaggle.com) 的真实数据集。

---

### 10. 总结

遵循数据清洗的最佳实践可确保流程高效、可复现且可扩展。通过自动化任务、记录步骤和验证结果，你可以获得用于分析和建模的高质量数据集。

---

### 11. 延伸阅读与资源

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Great Expectations 文档](https://docs.greatexpectations.io/en/latest/)
*   [Scikit-learn 填充技术](https://scikit-learn.org/stable/modules/impute.html)
*   [Kaggle 数据集](https://www.kaggle.com/datasets)

---

本章提供了数据清洗最佳实践的全面指南，为中级从业者提供了获取用于分析和建模的高质量数据集的知识和工具。

# 第 22 章：数据清洗术语表

#### 目录

1.  术语表简介
2.  数据清洗关键术语
    *   2.1 数据清洗
    *   2.2 数据整理
    *   2.3 数据验证
    *   2.4 数据去重
    *   2.5 缺失数据
    *   2.6 异常值
    *   2.7 数据转换
    *   2.8 数据标准化
    *   2.9 数据归一化
    *   2.10 数据填充
    *   2.11 数据集成
    *   2.12 数据剖析
    *   2.13 数据质量
    *   2.14 数据一致性
    *   2.15 数据完整性
3.  Python 中数据清洗术语的实践示例
4.  总结与关键要点
5.  延伸阅读与资源

---

### 1. 术语表简介

本术语表提供了与数据清洗相关的关键术语的定义和解释。理解这些术语对于有效准备分析和建模数据至关重要。每个术语都附有 Python 实践示例以说明其应用。

---

### 2. 数据清洗关键术语

#### 2.1 数据清洗

定义：检测并纠正（或移除）数据集中损坏、不准确或无关部分的过程。

示例：移除重复记录或填充缺失值。

```python
import pandas as pd

# 示例：移除重复值
data = {'ID': [1, 2, 3, 2], 'Name': ['Alice', 'Bob', 'Charlie', 'Bob']}
df = pd.DataFrame(data)
df_cleaned = df.drop_duplicates()
print(df_cleaned)
```

输出：

```
   ID     Name
0   1    Alice
1   2      Bob
2   3  Charlie
```

#### 2.2 数据整理

定义：将原始数据转换和映射为可用于分析的格式的过程。

示例：重塑数据或合并数据集。

```python
# 示例：合并数据集
df1 = pd.DataFrame({'ID': [1, 2], 'Name': ['Alice', 'Bob']})
df2 = pd.DataFrame({'ID': [2, 3], 'Age': [25, 30]})
df_merged = pd.merge(df1, df2, on='ID')
print(df_merged)
```

输出：

```
   ID   Name  Age
0   2    Bob   25
```

#### 2.3 数据验证

定义：确保数据符合预定义质量标准的过程。

示例：检查有效的电子邮件地址。

```python
import re

# 示例：验证电子邮件地址
emails = ['test@example.com', 'invalid-email']
valid_emails = [email for email in emails if re.match(r'^[\w\.-]+@[\w\.-]+\.\w+$', email)]
print(valid_emails)
```

输出：

```
['test@example.com']
```

#### 2.4 数据去重

定义：识别并移除数据集中重复记录的过程。

示例：基于特定列移除重复行。

```python
# 示例：基于 'ID' 去重
df = pd.DataFrame({'ID': [1, 2, 3, 2], 'Name': ['Alice', 'Bob', 'Charlie', 'Bob']})
df_deduplicated = df.drop_duplicates(subset=['ID'])
print(df_deduplicated)
```

输出：

```
   ID     Name
0   1    Alice
1   2      Bob
2   3  Charlie
```

#### 2.5 缺失数据

定义：数据集中缺失或不完整的数据。

示例：使用默认值填充缺失值。

```python
# 示例：填充缺失值
df = pd.DataFrame({'ID': [1, 2, None], 'Name': ['Alice', None, 'Charlie']})
df_filled = df.fillna({'ID': 0, 'Name': 'Unknown'})
print(df_filled)
```

输出：

```
   ID     Name
0  1.0    Alice
1  2.0  Unknown
2  0.0  Charlie
```

#### 2.6 异常值

定义：显著偏离其余数据的极端值。

示例：使用 Z-score 方法检测异常值。

```python
import numpy as np
from scipy import stats

# 示例：检测异常值
data = np.array([1, 2, 3, 4, 100])
z_scores = np.abs(stats.zscore(data))
outliers = data[z_scores > 2]
print("Outliers:", outliers)
```

输出：

```
Outliers: [100]
```

#### 2.7 数据转换

定义：将数据从一种格式或结构转换为另一种格式或结构的过程。

示例：对数转换以减少偏度。

```python
# 示例：对数转换
data = np.array([1, 10, 100, 1000])
transformed_data = np.log(data)
print("Transformed Data:", transformed_data)
```

输出：

```
Transformed Data: [0.         2.30258509 4.60517019 6.90775528]
```

#### 2.8 数据标准化





#### 2.8 数据标准化

**定义：** 将数据缩放至均值为 0、标准差为 1 的过程。

**示例：** 对数据集进行标准化。

```python
from sklearn.preprocessing import StandardScaler

# Example: Standardizing data
data = np.array([[1, 2], [3, 4], [5, 6]])
scaler = StandardScaler()
standardized_data = scaler.fit_transform(data)
print("Standardized Data:\n", standardized_data)
```

**输出：**

```
Standardized Data:
[[-1.22474487 -1.22474487]
 [ 0.          0.        ]
 [ 1.22474487  1.22474487]]
```

#### 2.9 数据归一化

**定义：** 将数据缩放到特定范围（通常是[0, 1]）的过程。

**示例：** 对数据集进行归一化。

```python
from sklearn.preprocessing import MinMaxScaler

# Example: Normalizing data
data = np.array([[1, 2], [3, 4], [5, 6]])
scaler = MinMaxScaler()
normalized_data = scaler.fit_transform(data)
print("Normalized Data:\n", normalized_data)
```

**输出：**

```
Normalized Data:
[[0.  0. ]
 [0.5 0.5]
 [1.  1. ]]
```

#### 2.10 数据填充

**定义：** 用替代值替换缺失数据的过程。

**示例：** 使用均值填充缺失值。

```python
from sklearn.impute import SimpleImputer

# Example: Imputing missing values
data = np.array([[1, 2], [np.nan, 3], [7, 6]])
imputer = SimpleImputer(strategy='mean')
imputed_data = imputer.fit_transform(data)
print("Imputed Data:\n", imputed_data)
```

**输出：**

```
Imputed Data:
[[1.  2. ]
 [4.  3. ]
 [7.  6. ]]
```

#### 2.11 数据集成

**定义：** 将来自不同来源的数据合并为统一视图的过程。

**示例：** 合并来自不同来源的数据集。

```python
# Example: Merging datasets
df1 = pd.DataFrame({'ID': [1, 2], 'Name': ['Alice', 'Bob']})
df2 = pd.DataFrame({'ID': [2, 3], 'Age': [25, 30]})
df_integrated = pd.merge(df1, df2, on='ID', how='outer')
print(df_integrated)
```

**输出：**

```
   ID   Name   Age
0   1  Alice   NaN
1   2    Bob  25.0
2   3    NaN  30.0
```

#### 2.12 数据剖析

**定义：** 检查和总结数据集特征的过程。

**示例：** 使用 `Pandas Profiling` 生成摘要报告。

```python
from pandas_profiling import ProfileReport

# Example: Generating a profile report
df = pd.DataFrame({'ID': [1, 2, 3], 'Name': ['Alice', 'Bob', 'Charlie']})
profile = ProfileReport(df, title="Data Profiling Report")
profile.to_file("profile_report.html")
```

**输出：**

生成一个包含数据集详细统计信息的 HTML 报告。

#### 2.13 数据质量

**定义：** 衡量数据集对其预期用途的适用程度。

**示例：** 使用完整性和准确性指标评估数据质量。

```python
# Example: Calculating completeness
df = pd.DataFrame({'ID': [1, 2, None], 'Name': ['Alice', None, 'Charlie']})
completeness = df.notna().mean()
print("Completeness:\n", completeness)
```

**输出：**

```
Completeness:
ID      0.666667
Name    0.666667
dtype: float64
```

#### 2.14 数据一致性

**定义：** 数据统一且无矛盾的程度。

**示例：** 检查数据格式的一致性。

```python
# Example: Checking date consistency
df = pd.DataFrame({'Date': ['2023-01-01', '01/01/2023', '2023-01-01']})
consistent_dates = df['Date'].apply(lambda x: pd.to_datetime(x, errors='coerce')).notna()
print("Consistent Dates:\n", consistent_dates)
```

**输出：**

```
Consistent Dates:
0     True
1    False
2     True
Name: Date, dtype: bool
```

#### 2.15 数据完整性

**定义：** 数据集中所有必需数据存在的程度。

**示例：** 计算缺失值的百分比。

```python
# Example: Calculating missing values
df = pd.DataFrame({'ID': [1, 2, None], 'Name': ['Alice', None, 'Charlie']})
missing_percentage = df.isna().mean()
print("Missing Percentage:\n", missing_percentage)
```

**输出：**

```
Missing Percentage:
ID      0.333333
Name    0.333333
dtype: float64
```

---

### 3. Python 中数据清洗术语的实际应用示例

本节提供了如何在 Python 中应用所讨论术语的实际示例。每个示例都演示了一种特定的数据清洗技术，以巩固术语表中涵盖的概念。

---

### 4. 总结与关键要点

*   理解数据清洗术语对于有效的数据准备至关重要。
*   Python 提供了强大的工具和库来实现数据清洗技术。
*   实际示例有助于巩固概念，并展示其在现实场景中的应用。

---

### 5. 延伸阅读与资源

*   [Pandas 文档](https://pandas.pydata.org/docs/)
*   [Scikit-Learn 文档](https://scikit-learn.org/stable/)
*   [Pandas Profiling GitHub 仓库](https://github.com/pandas-profiling/pandas-profiling)
*   [数据清洗最佳实践](https://towardsdatascience.com/data-cleaning-best-practices-8e1a7b5b5f5a)

---

本术语表为中级读者提供了一个全面的参考，涵盖了 Python 中关键数据清洗术语的定义、示例和实际应用。

