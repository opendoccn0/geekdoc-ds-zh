
![](img/Image00000.jpg)

![](img/Image00000.jpg)

# Python 数据分析：利用 Pandas、Numpy 和 Matplotlib 解锁洞察

Randolph K. Herman

## 版权所有 2025，Randolph K. Herman

保留所有权利。未经版权所有者事先书面许可，不得以任何形式或任何方式（电子、机械、影印、录制或其他方式）复制、存储在检索系统中或传播本书的任何部分。

# 前言

数据无处不在。从手机上的通知到早晨咖啡背后的交易，我们生活在一个由数据驱动的世界。但数据本身并无用处，重要的是我们如何利用它。这就是数据分析的用武之地，也正是本书旨在帮助你的地方。

无论你是踏入数据科学世界的学生，还是希望提升分析技能的专业人士，亦或是渴望从电子表格和数据集中解锁洞察的好奇学习者，你都来对地方了。本书旨在成为一本实用的、动手操作的指南，帮助你掌握使用当今数据科学生态系统中最流行的语言——Python 进行数据分析。

Python 的库，特别是 `pandas`、`NumPy`、`matplotlib`、`Seaborn` 和 `scikit-learn`，彻底改变了我们处理数据的方式。它们使分析比以往更快、更清晰、更直观。但学习有效使用这些工具不仅仅是记住语法，更是培养一种分析思维，并懂得如何向你的数据提出正确的问题。

这就是为什么本书不仅教你“怎么做”，还解释“为什么”。你不会在这里找到枯燥的理论或过于抽象的解释。相反，你会看到真实的例子、功能完整的代码和注释，帮助你理解底层发生了什么。每一章都建立在前一章的基础上，从基础开始，逐步深入到更复杂的概念，如自动化和机器学习。

本书分为几个关键部分：

*   首先，我们将介绍你将最常使用的工具和库。

*   然后，我们将介绍基本的数据操作，如清洗、转换和可视化。

*   从那里，我们将深入探讨探索性数据分析（EDA），揭示能引导现实世界决策的趋势和洞察。

*   最后，我们将探讨性能优化、案例研究，以及你迈向机器学习和自动化的第一步。

多年来，无论是作为学习者还是作为教授他人的人，我学到的一件事是：成长的最佳方式是实践。因此，本书的每一章都充满了你可以运行、调整和尝试的实用示例。目标不仅仅是阅读关于数据分析的内容，而是亲身体验它。

至于个人见解，我在全书中尽量保持简洁。但如果我可以提前分享一个教训，那就是：不要害怕混乱的数据。现实世界很少会给你干净的数据集。你在应对挑战——缺失值、不一致的格式、模糊的模式——时建立的技能，正是让你成为优秀分析师的关键。拥抱混乱，你的成长速度会超乎想象。

所以，准备好你的笔记本，启动你的 Python 环境，让我们一起开始理解数据吧。

感谢你加入我的这段旅程。我希望这本书能赋予你提出更好问题、找到更好答案的能力，并建立你作为数据分析师的信心。

让我们开始吧。

## 目录

前言

第 1 章

Python 数据分析简介

1.1 为什么选择 Python 进行数据分析？

1.2 关键库概览：NumPy、Pandas 和 Matplotlib

1.3 设置你的环境

1.4 理解数据类型和结构

第 2 章

使用 NumPy 进行数值计算

2.1 理解数组和矩阵

2.2 NumPy 基本操作（索引、切片、重塑）

2.3 NumPy 中的数学和统计函数

2.4 处理缺失数据和性能优化

第 3 章

使用 Pandas 进行数据整理

3.1 DataFrame 和 Series 简介

3.2 导入和导出数据（CSV、Excel、JSON、SQL）

3.3 清洗数据：处理缺失值和重复项

3.4 过滤、排序和聚合

第 4 章

数据转换和操作

4.1 分组和数据透视表

4.2 合并和连接数据集

4.3 应用函数和向量化操作

4.4 处理时间序列数据

第 5 章

使用 Matplotlib 和 Pandas 进行数据可视化

5.1 Matplotlib 基础：折线图、柱状图和散点图

5.2 自定义可视化（图例、颜色、注释）

5.3 使用 Pandas 进行快速数据可视化

5.4 创建多面板和交互式图表

第 6 章

使用 Seaborn 进行高级数据可视化

6.1 Seaborn 统计可视化简介

6.2 热力图、箱线图和配对图

6.3 时间序列可视化技术

6.4 结合多个库进行有效的数据呈现

第 7 章

探索性数据分析（EDA）实战

7.1 识别趋势、异常值和模式

7.2 特征工程以获得更好的洞察

7.3 相关性和统计摘要

7.4 使用 Pandas 和 Seaborn 自动化 EDA

第 8 章

真实世界案例研究

8.1 金融数据分析

8.2 使用 Pandas 和 NumPy 进行客户细分

8.3 社交媒体数据分析（Twitter、Reddit）

8.4 分析网络抓取数据

第 9 章

优化性能和最佳实践

9.1 高效处理大型数据集

9.2 Pandas 和 NumPy 的性能优化技术

9.3 调试和排除常见错误

第 10 章

数据分析的下一步

10.1 使用 scikit-learn 进行机器学习简介

10.2 自动化数据分析工作流

10.3 进一步学习的资源

# 第 1 章

## Python 数据分析简介



数据无处不在。从金融交易到社交媒体互动，企业和研究人员都依赖数据来做出明智的决策。但原始数据往往杂乱无章、结构混乱且难以解读。这就是 Python 数据分析的用武之地。凭借其简洁性、灵活性和丰富的库生态系统，Python 已成为数据分析师、科学家和工程师的首选语言。无论你是初学者还是经验丰富的开发者，掌握 Python 的数据分析工具都将帮助你解锁有意义的洞见、自动化重复任务，并自信地做出数据驱动的决策。

在本章中，我们将探讨为何 Python 是数据分析的理想语言，介绍`NumPy`、`Pandas`和`Matplotlib`等核心库，并指导你设置开发环境。学完本章后，你将准备好深入实际的数据处理和可视化工作。

### 1.1 为什么选择 Python 进行数据分析？

数据分析不仅仅是处理数字——它关乎发现模式、做出明智决策和解决现实世界的问题。无论你是追踪销售趋势、预测客户行为，还是分析科学数据，合适的工具都至关重要。Python 已成为数据分析领域的主导力量，被各行各业的公司、研究人员和专业人士广泛使用。但 Python 为何如此适合这个领域？这并非仅仅是炒作。Python 结合了易用性、丰富的库生态系统和无缝的可扩展性，使其成为初学者和专家的理想选择。

#### 简洁性的力量

Python 最大的优势在于其简洁性。这门语言的设计初衷就是易于人类阅读，降低了编写和理解代码的复杂性。与需要大量语法和内存管理的低级语言不同，Python 让你能够专注于解决问题，而不是与语言本身搏斗。

考虑一个简单的任务，比如读取数据集。在其他编程语言中，你可能需要几十行代码来处理文件输入、解析数据和管理内存。而在 Python 中，只需几行直观的代码即可实现：

```python
import pandas as pd

df = pd.read_csv("data.csv")

print(df.head())  # 显示前几行
```

这种用最少代码执行复杂任务的能力，正是 Python 在数据分析中备受青睐的原因之一。它让分析师能够更快、更高效地工作，专注于洞见而非语法。

#### 用于数据分析的庞大生态系统

Python 不仅仅是一门编程语言——它是一个为数据科学构建的生态系统。大量的库提供了数据处理、可视化、机器学习和自动化的工具。其中三个库构成了 Python 数据分析的基础：

*   `NumPy` – 通过高性能数组和数学函数驱动数值计算。

*   `Pandas` – 通过其直观的`DataFrame`格式为杂乱数据带来结构。

*   `Matplotlib` & `Seaborn` – 将原始数据转化为引人入胜的可视化图表。

这些库共同处理从数据清洗到统计分析和可视化的所有工作，创建了一个端到端的数据工作流。

#### 可扩展性：从小型数据集到大数据

Python 在小规模分析和大数据处理方面同样高效。如果你处理的是包含数千行的 Excel 表格，Python 可以快速在内存中过滤、分组和分析数据。但如果你的数据集增长到数百万甚至数十亿行呢？

Python 可以轻松扩展。借助`Dask`和`PySpark`等框架，它可以在多个 CPU 甚至集群上处理大型数据集。这种可扩展性使 Python 成为一个面向未来的选择，无论你是在处理个人分析项目，还是在构建企业级数据管道。

一个实际例子：假设你有过去十年的销售数据。你可以使用`Pandas`进行快速的探索性分析：

```python
import pandas as pd

df = pd.read_csv("sales_data.csv")

total_sales = df.groupby("year")["revenue"].sum()

print(total_sales)
```

但如果数据增长到单台计算机无法处理的程度，像`Dask`这样的工具可以让你只需对代码进行最小改动，就能将相同的逻辑扩展到多台机器上运行。

#### 与其他技术的集成

Python 并非孤立运行——它可以与 SQL 数据库、云服务、API 和机器学习框架无缝集成。你可以直接从`PostgreSQL`、`MySQL`或`MongoDB`中提取数据，在`Pandas`中进行分析，然后将结果推送到仪表板或 Web 应用程序。

这种灵活性在现实应用中至关重要，因为数据通常存在于多个来源。例如，一家电子商务公司的数据分析师可能会：

*   从 SQL 数据库中检索用户数据

*   将其与来自 Google Analytics API 的网站流量数据合并

*   在`Pandas`中分析客户购买模式

*   使用`Matplotlib`可视化趋势并创建报告

所有这些都可以在 Python 中完成，无需在多个工具之间来回切换。

#### 社区与支持

Python 一个常被忽视的优势是其社区驱动的开发模式。Python 是开源的，这意味着成千上万的开发者不断贡献改进、构建新库，并通过 Stack Overflow、GitHub 和 Kaggle 等论坛提供支持。

如果你遇到问题或需要指导，很可能已经有人解决了它，解决方案只需一次搜索即可找到。这个充满活力的社区使 Python 成为新手易于上手的语言，同时也为经验丰富的专业人士提供了高级工具。

Python 在数据分析领域的主导地位并非偶然。它结合了简洁性、强大的库、可扩展性和无缝集成，使其成为处理任何规模数据的理想语言。对于初学者，Python 提供了平缓的学习曲线——你只需几行代码就能从加载数据集到发现洞见。对于经验丰富的分析师，Python 庞大的生态系统和性能优化提供了高效解决复杂问题所需的所有工具。

随着本书的深入，我们将探索如何利用`NumPy`、`Pandas`和`Matplotlib`从数据中解锁洞见。前方的旅程充满了实践应用，将改变你处理数据的方式——那么，让我们开始吧！

### 1.2 核心库概览：NumPy、Pandas 和 Matplotlib

在 Python 中处理数据时，有三个库至关重要：`NumPy`、`Pandas`和`Matplotlib`。这些工具构成了现代数据分析的基础，帮助我们轻松地存储、处理和可视化数据。想象一下，你正在分析一家电子商务公司的客户交易数据。你有一个包含原始销售数据的 CSV 文件，但它杂乱无章——充满了缺失值、重复条目和不一致之处。你还需要计算平均订单价值等统计数据，并创建可视化图表来发现趋势。在 Excel 中手动完成这些工作会非常痛苦。但有了 Python，这些任务变得轻而易举。

每个库都有其独特的用途：

*   `NumPy`通过数组和数学函数提供高性能的数值计算。

*   `Pandas`通过其直观的`DataFrame`结构简化数据处理。

*   `Matplotlib`允许我们将原始数字转化为有意义的可视化图表。

理解这些库如何协同工作，将帮助你充分发挥 Python 在数据分析中的强大功能。

#### NumPy：数值计算的基础

`NumPy`（Numerical Python）的核心在于高效的数值计算。它引入了`ndarray`——一种比 Python 列表更快、更节省内存的强大数组结构。

假设你需要存储和处理一个大型销售数据集。在纯 Python 中，你会使用列表：

```python
sales = [2300, 4500, 1200, 3400, 5600]
```



total = sum(sales) / len(sales)  # 计算平均销售额

print(total)

这段代码运行良好，但当处理数百万条记录时，Python 列表会变得缓慢。NumPy 的数组提供了一种更快、更具扩展性的替代方案：

```python
import numpy as np

sales = np.array([2300, 4500, 1200, 3400, 5600])

total = np.mean(sales)  # 高效的平均值计算

print(total)
```

NumPy 的真正威力在于其高效处理大型多维数据集的能力。它提供了高级数学函数，如矩阵运算、统计计算和线性代数，使其成为 Python 数值计算的支柱。

#### Pandas：数据处理的终极工具

如果说 NumPy 是引擎，那么 Pandas 就是方向盘。它引入了 DataFrame，这是一种允许我们处理类似 Excel 电子表格的表格数据的结构，但灵活性要强得多。

想象一下，你正在分析存储在 CSV 文件中的客户交易数据。使用 Pandas，你可以在几秒钟内加载、清洗和分析数据：

```python
import pandas as pd

df = pd.read_csv("sales_data.csv")  # 加载销售数据

print(df.head())  # 预览前几行数据
```

数据加载后，你可以快速地进行筛选、分组和聚合。例如，要找出每个产品类别的总收入：

```python
category_sales = df.groupby("category")["revenue"].sum()

print(category_sales)
```

Pandas 使得处理缺失数据、合并数据集以及为分析而重塑数据变得轻而易举。没有 Pandas，许多这样的操作将需要复杂的循环和手动处理。

#### Matplotlib：让数据栩栩如生

光有数字并不总能讲述完整的故事。数据可视化帮助我们发现趋势、检测异常并有效地传达发现。这就是 Matplotlib 的用武之地。

让我们来可视化月度销售趋势：

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May"]

sales = [12000, 15000, 17000, 16000, 18000]

plt.plot(months, sales, marker="o", linestyle="-", color="b")

plt.xlabel("Month")

plt.ylabel("Sales ($)")

plt.title("Monthly Sales Trends")

plt.show()
```

只需几行代码，我们就能得到一条清晰的趋势线，展示随时间变化的销售表现。这样的可视化对于做出数据驱动的决策至关重要。

对于更高级的图表，我们可以使用 Seaborn，它基于 Matplotlib 构建，使得创建热力图和小提琴图等复杂可视化变得更加容易。

#### 这些库如何协同工作

每个库都扮演着特定的角色，但它们真正的威力在于协同使用。这里有一个现实世界的例子：

假设你正在分析网站流量数据，并且需要：

1.  加载和清洗数据集（Pandas）
2.  执行数值计算（NumPy）
3.  可视化用户趋势（Matplotlib）

以下是代码如何将这一切整合在一起：

```python
import numpy as np

import pandas as pd

import matplotlib.pyplot as plt

# 加载数据

df = pd.read_csv("web_traffic.csv")

# 清洗数据：用平均值填充缺失值

df["visits"] = df["visits"].fillna(df["visits"].mean())

# 计算平均每日访问量

daily_avg = np.mean(df["visits"])

# 绘制流量趋势图

plt.plot(df["date"], df["visits"], label="Daily Visits")

plt.axhline(y=daily_avg, color="r", linestyle="--", label="Average Visits")

plt.xlabel("Date")

plt.ylabel("Visits")

plt.title("Website Traffic Analysis")

plt.legend()

plt.show()
```

这个单一的工作流程在几步之内就完成了原始数据的加载、清洗、处理和趋势可视化。这就是结合 NumPy、Pandas 和 Matplotlib 的力量。

这三个库构成了 Python 数据分析生态系统的核心。NumPy 处理高性能数值运算，Pandas 提供了直观的数据处理结构，而 Matplotlib 则允许我们可视化我们的洞察。

掌握这些工具将为本书后续的所有内容奠定基础。随着我们深入，我们将更详细地探讨每一个库，展示如何利用它们来解决现实世界的数据问题。无论你处理的是小型数据集还是庞大的数据库，这三者都将是您从数据中提取洞察的最佳盟友。

### 1.3 设置你的环境

在深入数据分析之前，你需要合适的工具。设置一个正确的环境可以确保你能够高效地编写、测试和运行 Python 代码。好消息是？这是一个简单的过程，一旦设置完成，你将拥有开始像专业人士一样分析数据所需的一切。

在本节中，我们将逐步介绍：

*   安装 Python 和必要的库
*   设置 Jupyter Notebook 进行交互式编码
*   使用 VS Code 和 Anaconda 实现无缝工作流程

让我们开始吧！

#### 安装 Python 和必要的库

Python 是我们数据分析之旅的基础，而大多数现代计算机并未预装它。你可以通过打开终端（命令提示符、PowerShell 或 macOS 终端）并运行以下命令来检查 Python 是否已安装：

```bash
python --version
```

或

```bash
python3 --version
```

如果 Python 未安装，请从[Python 官方网站](https://www.python.org/downloads/)下载最新版本并按照安装步骤操作。请务必勾选“Add Python to PATH”选项，这使得 Python 可以从系统中的任何位置访问。

Python 安装后，你需要数据分析的必要库。打开终端并运行：

```bash
pip install numpy pandas matplotlib jupyter
```

此命令安装：

*   NumPy（数值计算）
*   Pandas（数据处理）
*   Matplotlib（数据可视化）
*   Jupyter Notebook（交互式编码）

Python 和库安装完成后，你就可以选择一个 IDE（集成开发环境）来编写和运行代码了。

#### 使用 Jupyter Notebook 进行交互式编码

Jupyter Notebook 是探索性数据分析的最佳工具之一。它允许你以小型、交互式的代码块编写代码，便于测试想法、可视化数据和记录发现。

要启动 Jupyter，只需打开终端并输入：

```bash
jupyter notebook
```

这将在你的网页浏览器中打开 Jupyter。现在你可以创建一个新的 notebook 并开始编码！Jupyter 中的每个单元格都是独立运行的，因此你可以执行脚本的一部分而无需重启整个程序。

例如，在 Jupyter Notebook 中尝试这个简单的测试：

```python
import numpy as np

# 创建一个示例数组

data = np.array([10, 20, 30, 40, 50])

# 计算平均值

mean_value = np.mean(data)

print("Mean value:", mean_value)
```

按`Shift + Enter`执行单元格，你将立即在下方看到输出。

Jupyter 还支持 Markdown（一种轻量级格式化语言），因此你可以在代码旁边编写笔记、标题和解释。这使其非常适合创建报告或与他人分享见解。

#### 设置 VS Code 进行 Python 开发

虽然 Jupyter 非常适合交互式工作，但 VS Code（Visual Studio Code）是编写和管理大型项目的理想选择。它提供了语法高亮、调试和版本控制等功能，使其成为 Python 开发者的热门选择。

#### 安装 VS Code

从官方网站下载并安装[VS Code](https://code.visualstudio.com/)。安装后，打开 VS Code 并安装 Python 扩展：

1.  点击扩展选项卡（`Ctrl+Shift+X`）。
2.  搜索“Python”并点击安装。

现在，VS Code 将识别 Python 文件并提供自动完成、调试和 Jupyter 集成等功能。

#### 在 VS Code 中创建 Python 文件

1.  打开 VS Code 并为你的项目创建一个新文件夹。
2.  在文件夹内，创建一个新文件并将其命名为`analysis.py`。
3.  编写一个简单的脚本来测试一切：

```python
import pandas as pd

# 创建一个小型数据集
```




data = {"Product": ["Laptop", "Tablet", "Phone"], "Sales": [3000, 2000, 5000]}

# 转换为 DataFrame

df = pd.DataFrame(data)

print(df)

4.  保存文件，然后在 VS Code 中打开终端并输入以下命令来运行它：

```bash
python analysis.py
```

如果一切设置正确，你将在终端看到一个打印出来的产品销售小表格。

#### 使用 Anaconda 进行预配置安装

Anaconda 是一个一体化发行版，捆绑了 Python、Jupyter 和基本的数据科学库。如果你想要一个省心的安装过程，它尤其有用。

#### 安装 Anaconda

1.  下载 [Anaconda](https://www.anaconda.com/) 并安装它。

2.  打开 Anaconda Navigator，然后从那里启动 Jupyter Notebook 或 VS Code。

Anaconda 自带一个内置的包管理器（`conda`），它有助于管理库而不会产生依赖问题。要安装额外的包，只需运行：

```bash
conda install seaborn scikit-learn
```

这使得 Anaconda 成为那些希望一切预配置好的初学者的绝佳选择。

设置你的 Python 环境是数据分析之旅的第一步。Jupyter Notebook 提供了一个交互式且用户友好的平台，VS Code 非常适合大型项目，而 Anaconda 则为那些希望将所有东西放在一个地方的人提供了一个预配置的解决方案。

现在你的环境已经准备好了，是时候开始处理数据了。在下一章中，我们将深入探讨 Python 的数据类型和结构，它们构成了任何数据分析任务的基础。

### 1.4 理解数据类型和结构

数据是每个分析的核心，理解 Python 如何处理不同类型的数据对于高效工作至关重要。无论你处理的是数字、文本还是复杂的数据集，了解正确的数据结构可以节省时间并防止错误。

在本章中，我们将探讨 Python 的内置数据类型以及数据分析中常用的数据结构，特别是使用 NumPy 和 Pandas。

#### 为什么数据类型很重要？

想象一下，你正在分析一个包含客户年龄、产品名称和销售数字的数据集。你不会以处理产品名称（字符串）的方式来处理年龄（数字）。你正在处理的数据类型决定了它如何被存储、处理和操作。

例如：

*   数值运算适用于整数和浮点数，但不适用于文本。

*   值的列表与键值对的字典行为不同。

*   NumPy 数组和 Pandas DataFrame 为大型数据集优化了性能。

选择正确的数据类型可以提高效率并确保分析准确。

#### Python 中的基本数据类型

Python 提供了几种内置类型，但数据分析中最常用的是：

##### 1. 整数（`int`）和浮点数（`float`）

数字是任何数据集的支柱。Python 区分整数（整数）和浮点数（小数值）。

```python
age = 25  # 整数
price = 19.99  # 浮点数

# 执行操作
new_price = price * 1.1
print("Updated price:", new_price)
```

为什么这很重要？

在现实世界的数据中，年龄应该始终是整数，而价格或测量值通常是浮点数。如果你将年龄存储为浮点数（`25.0` 而不是 `25`），可能会导致不必要的复杂性。

##### 2. 字符串（`str`）

字符串存储文本数据，例如名称、地址或产品描述。

```python
name = "Alice"
city = 'New York'

print(name.upper())  # 转换为大写
print(city.replace("New", "Old"))  # 替换字符串的一部分
```

为什么这很重要？

文本数据通常需要清理，例如去除空格、转换大小写或提取关键细节。在 Pandas 中，字符串操作对于数据预处理非常强大。

##### 3. 布尔值（`bool`）

布尔值表示 `True` 或 `False`，通常用于逻辑比较。

```python
is_active = True
has_discount = False

# 示例：检查条件
if is_active:
    print("User is active")
```

为什么这很重要？

在处理过滤器和条件时，布尔值允许你高效地对数据进行子集划分。

#### 数据结构：列表、元组、集合和字典

##### 1. 列表（`list`）：有序、可变的集合

列表存储多个值并允许修改。

```python
numbers = [10, 20, 30, 40]
numbers.append(50)  # 添加一个元素
print(numbers[1])  # 访问第二个元素
```

何时使用列表？

列表非常适合顺序数据，但对于大型数据集可能会变得低效。这就是 NumPy 数组的用武之地。

##### 2. 元组（`tuple`）：有序、不可变的集合

元组类似于列表，但在创建后不能修改。

```python
coordinates = (40.7128, -74.0060)  # 纬度和经度
print(coordinates[0])  # 访问第一个元素
```

何时使用元组？

元组非常适合固定数据，如地理坐标或不应更改的常量值。

##### 3. 集合（`set`）：无序、唯一的元素

集合自动删除重复项，对于查找唯一值等操作很有用。

```python
fruits = {"apple", "banana", "cherry", "apple"}
print(fruits)  # 输出：{'apple', 'banana', 'cherry'}
```

何时使用集合？

在处理类别和从数据中删除重复项时，集合很有帮助。

##### 4. 字典（`dict`）：键值对

字典以键值对的形式存储数据，使其非常适合结构化信息。

```python
user = {"name": "Alice", "age": 25, "city": "New York"}
print(user["name"])  # 通过键访问值
```

为什么这很重要？

字典允许快速查找，并且广泛用于 JSON 和 API 响应。

#### 用于数据分析的数据结构：NumPy 数组和 Pandas DataFrame

##### 1. NumPy 数组：更快、更高效的列表

列表对于小数据来说工作得很好，但 NumPy 数组能更高效地处理数值数据。

```python
import numpy as np

data = np.array([10, 20, 30, 40])
print(data.mean())  # 计算平均值
```

为什么使用 NumPy？

它加速了数学运算，是 Python 中数值计算的基础。

##### 2. Pandas DataFrame：数据分析的核心

Pandas DataFrame 就像一个 Excel 电子表格，但以代码形式存在。它以行和列的形式组织数据，并提供强大的操作工具。

```python
import pandas as pd

# 创建一个 DataFrame
data = {"Product": ["Laptop", "Tablet", "Phone"], "Sales": [3000, 2000, 5000]}
df = pd.DataFrame(data)
print(df)
```

为什么使用 Pandas？

DataFrame 使得过滤、排序、清理和分析数据变得容易，这就是为什么 Pandas 是数据分析中使用最广泛的库。

### 最后的思考

理解数据类型和结构是有效数据分析的基础。使用正确的数据类型可以确保准确性、效率和更好的性能。

现在我们已经牢固掌握了 Python 的数据处理，我们准备好在下一章中深入探讨使用 Pandas 进行真实世界的数据操作了！

# 第 2 章

## 使用 NUMPY 进行数值计算

NumPy 是 Python 中数值计算的基础。如果你正在处理大型数据集、执行数学运算或高效地处理数组，NumPy 是你最好的朋友。与 Python 的内置列表不同，NumPy 数组更快、更节省内存，并且针对复杂计算进行了优化。

在本章中，我们将深入探讨：

*   理解数组和矩阵

*   基本的 NumPy 操作，如索引、切片和重塑

*   数学和统计函数

*   处理缺失数据和优化性能

在本章结束时，你不仅能够熟练使用 NumPy，还能理解为什么它在数据分析中如此强大。

### 2.1 理解数组和矩阵




如果你使用过 Python 列表，就会知道它们虽然灵活，但在进行数值计算时效率并不总是很高。这时，NumPy 数组就派上用场了，它是 Python 数值计算的支柱。与列表不同，NumPy 数组存储相同类型的元素，这使得运算更快、内存效率更高。无论你处理的是简单的数字列表还是大型数据集，理解数组和矩阵对于有效的数据分析都至关重要。

在本节中，我们将探讨 NumPy 数组的特别之处、如何创建它们，以及如何操作它们以完成实际任务。

#### NumPy 数组的强大之处

Python 列表是一个通用容器，意味着它可以容纳不同的数据类型。虽然这种灵活性很好，但也有代价：Python 列表在进行数值运算时速度较慢，因为每个元素都被视为一个独立的 Python 对象。

另一方面，NumPy 数组存储同构数据（所有元素类型相同），从而实现更快的计算。让我们快速比较一下：

```python
import numpy as np
import time

# Using Python lists
py_list = list(range(1000000))
start = time.time()
squared_list = [x**2 for x in py_list]
print("List time:", time.time() - start)

# Using NumPy arrays
np_array = np.array(py_list)
start = time.time()
squared_array = np_array ** 2
print("NumPy time:", time.time() - start)
```

你会注意到 NumPy 完成任务的速度明显更快，因为它执行的是向量化操作，而不是逐个元素地循环。

#### 创建 NumPy 数组

要开始使用 NumPy，你需要导入它：

```python
import numpy as np
```

你可以通过将列表传递给 `np.array()` 来轻松创建一个 NumPy 数组：

```python
arr = np.array([10, 20, 30, 40, 50])
print(arr)
```

输出：

```
[10 20 30 40 50]
```

如果你处理的是多维数据，可以这样创建一个二维矩阵：

```python
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(matrix)
```

输出：

```
[[1 2 3]
 [4 5 6]
 [7 8 9]]
```

这个矩阵中的每一行本质上都是一个列表中的列表，但与常规 Python 列表不同，NumPy 将它们高效地存储在连续的内存块中，使得运算速度大大提升。

#### 常用的数组创建函数

有时，我们不需要手动定义值，而是需要动态创建数组。NumPy 提供了几个内置函数来实现这一点：

##### 创建零和一的数组

```python
zeros = np.zeros((3, 3))  # 3x3 矩阵，填充零
ones = np.ones((2, 4))  # 2 行 4 列，填充一
print(zeros)
print(ones)
```

这在初始化机器学习中的权重或填充数据集中的占位符时非常有用。

##### 生成序列和随机数

如果你需要一个数字序列，`np.arange()` 或 `np.linspace()` 可以帮到你：

```python
seq1 = np.arange(1, 10, 2)  # 从 1 开始，到 10 结束，步长为 2
seq2 = np.linspace(0, 1, 5)  # 0 到 1 之间的 5 个均匀分布的数字
print(seq1)
print(seq2)
```

对于随机值，`np.random` 是首选模块：

```python
rand_array = np.random.rand(3, 3)  # 3x3 随机值矩阵
print(rand_array)
```

这在模拟、测试和数据增强中特别有用。

#### 理解数组的形状和大小

NumPy 数组最大的优势之一是它们带有用于检查其结构的属性：

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
print("Shape:", arr.shape)  # (2, 3) → 2 行，3 列
print("Size:", arr.size)    # 6 → 总元素数
print("Data Type:", arr.dtype)  # int64（或其他整数类型）
```

这些属性在处理大型数据集时很有帮助，并确保在应用转换之前数组具有正确的结构。

#### 重塑数组

有时，我们需要在不改变数据的情况下改变数组的形状。NumPy 通过 `reshape()` 使这变得简单：

```python
arr = np.array([1, 2, 3, 4, 5, 6])
reshaped = arr.reshape(2, 3)  # 转换为 2 行 3 列
print(reshaped)
```

输出：

```
[[1 2 3]
 [4 5 6]]
```

这在机器学习和图像处理中特别有用，因为输入数据必须匹配特定的维度。

#### 基本数组操作

NumPy 允许快速、逐元素的操作，无需编写循环。如果你曾经使用过 Excel 公式，可以将其想象为同时对整列应用操作。

```python
arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])
print(arr1 + arr2)  # 逐元素加法
print(arr1 * arr2)  # 逐元素乘法
print(arr1 ** 2)    # 对每个元素求平方
```

这种同时对整个数组应用操作的能力正是 NumPy 如此强大的原因。

#### 数组中的索引和切片

你可以像访问 Python 列表一样访问单个元素：

```python
arr = np.array([10, 20, 30, 40, 50])
print(arr[0])  # 第一个元素
print(arr[-1])  # 最后一个元素
```

对于多维数组，使用行和列索引：

```python
matrix = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(matrix[1, 2])  # 第 1 行，第 2 列的元素 → 6
print(matrix[:, 1])  # 所有行，第二列
print(matrix[0, :])  # 第一行，所有列
```

切片的工作方式类似：

```python
print(arr[1:4])  # 索引 1 到 3 的元素
print(matrix[:2, 1:])  # 前两行，除第一列外的所有列
```

这些技术对于高效提取数据集的相关部分至关重要。

数组和矩阵构成了数据分析、科学计算和机器学习的基础。NumPy 使处理它们变得直观而高效。

既然你已经了解了如何创建和操作数组，下一步就是学习基本的 NumPy 操作，如索引、切片和重塑，我们将在下一节中介绍。有了这些知识，你已经踏上了掌握 Python 高效数值计算之路！

### 2.2 基本 NumPy 操作（索引、切片、重塑）

处理大型数据集时，高效地访问、修改和重构数据至关重要。NumPy 提供了强大的索引、切片和重塑工具，使你可以轻松操作数组，而无需不必要的循环。

想象一下 Excel 电子表格：你并不总是需要整个工作表——你可能只需要几行、一个特定的列，或者数据的重新格式化版本。这正是 NumPy 操作允许你做的事情，但性能要好得多。

在本节中，我们将探讨如何检索元素、提取子集以及重塑数组，以实现更好的组织和效率。

#### 使用索引访问元素

NumPy 数组使用从零开始的索引，这意味着第一个元素在索引 0，第二个在索引 1，依此类推。这与 Python 列表的工作方式类似：

```python
import numpy as np
arr = np.array([10, 20, 30, 40, 50])
print(arr[0])  # 第一个元素：10
print(arr[-1])  # 最后一个元素：50
```

对于多维数组（矩阵），索引需要行和列的位置：

```python
matrix = np.array([[1, 2, 3],
                   [4, 5, 6],
                   [7, 8, 9]])
print(matrix[1, 2])  # 第 1 行，第 2 列 → 6
print(matrix[2, 0])  # 第 2 行，第 0 列 → 7
```

在处理表格、图像或传感器读数等结构化数据时，这非常有用。

#### 使用切片提取数据

切片允许你检索数组的特定部分，而不仅仅是单个元素。基本格式是：

```
array[start:end]  # 从 start 到 end-1 的元素
```

对于一维数组：

```python
arr = np.array([10, 20, 30, 40, 50])
print(arr[1:4])  # [20, 30, 40]
print(arr[:3])   # 前三个元素 [10, 20, 30]
print(arr[2:])   # 从索引 2 开始的元素 [30, 40, 50]
```

对于二维数组，你可以跨行和列进行切片：

```python
matrix = np.array([[1, 2, 3],
                   [4, 5, 6],
                   [7, 8, 9]])
print(matrix[:2, 1:])  # 前两行，后两列
```

输出：

```
[[2 3]
 [5 6]]
```



你也可以提取单行或单列：

```python
print(matrix[1, :])  # 整个第二行 [4, 5, 6]
print(matrix[:, 2])  # 整个第三列 [3, 6, 9]
```

这些技术允许快速高效地提取数据，这对于分析传感器日志或金融数据等现实世界任务是必不可少的。

#### 重塑数组

通常，数据需要被重构以匹配处理所需的格式。NumPy 的`reshape()`函数可以在不改变数据本身的情况下实现这一点。

假设你有一个一维数组，但你的算法需要一个二维矩阵：

```python
arr = np.array([1, 2, 3, 4, 5, 6])
reshaped = arr.reshape(2, 3)  # 转换为 2 行，3 列
print(reshaped)
```

输出：

```
[[1 2 3]
 [4 5 6]]
```

对于三维重塑，请考虑以下示例：

```python
arr = np.arange(12)
reshaped = arr.reshape(2, 3, 2)  # 2 个块，每个块 3 行 2 列
print(reshaped)
```

输出：

```
[[[ 0  1]
  [ 2  3]
  [ 4  5]]

 [[ 6  7]
  [ 8  9]
  [10 11]]]
```

这在处理图像处理（图像通常存储为多维数组）或需要特定输入维度的深度学习模型时特别有用。

#### 展平和拉平数组

有时，你可能需要将多维数组转换回一维数组以便于处理。主要有两个函数用于此目的：

*   `flatten()`创建数据的新副本。
*   `ravel()`提供一个展平的视图，这意味着更改会影响原始数组。

```python
matrix = np.array([[1, 2, 3], [4, 5, 6]])
flat_copy = matrix.flatten()
flat_view = matrix.ravel()
print(flat_copy)  # [1 2 3 4 5 6]
print(flat_view)  # [1 2 3 4 5 6]
```

如果你修改`flat_view`，原始矩阵会改变，但修改`flat_copy`不会影响源数组。

#### 扩展和缩减维度

在处理机器学习或神经网络时，有时我们需要从数组中添加或移除维度。

要添加新轴，请使用`np.newaxis`：

```python
arr = np.array([10, 20, 30])
expanded = arr[:, np.newaxis]  # 从 (3,) 转换为 (3,1)
print(expanded.shape)  # (3,1)
```

要移除单一维度，请使用`squeeze()`：

```python
matrix = np.array([[[1, 2, 3]]])  # 形状 (1, 1, 3)
squeezed = matrix.squeeze()
print(squeezed.shape)  # (3,)
```

这在为期望特定输入形状的机器学习模型准备数据时非常有用。

#### 转置和交换轴

转置会翻转行和列，这在线性代数和图像变换中经常需要。

```python
matrix = np.array([[1, 2, 3],
                   [4, 5, 6]])
transposed = matrix.T
print(transposed)
```

输出：

```
[[1 4]
 [2 5]
 [3 6]]
```

对于更复杂的重排，`swapaxes()`很有用：

```python
arr = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
swapped = arr.swapaxes(0, 2)
print(swapped.shape)
```

这在图像处理和深度学习中特别方便，因为维度经常需要重新排序。

掌握索引、切片和重塑是高效使用 NumPy 的关键。这些技术使你能够快速访问、操作和构建数据，使你的代码更简洁、性能更高。

随着你处理更大的数据集，这些操作将变得得心应手。接下来，我们将深入探讨 NumPy 中的数学和统计函数，这将进一步增强你执行强大数据分析的能力。

### 2.3 NumPy 中的数学和统计函数

数学和统计函数是数据分析的核心。无论你是计算平均值、查找最大值，还是应用复杂数学变换，NumPy 都提供了一种优化且高效的方式来对数组执行这些操作。

如果你曾经使用 Excel 或 SQL 计算均值、中位数、标准差或总和，你会发现 NumPy 是一个快得多的替代方案，尤其是对于大型数据集。

#### 基本数学运算

NumPy 使数组上的算术运算变得简单直观。你可以像处理普通数字一样执行逐元素的加法、减法、乘法和除法。

```python
import numpy as np
arr1 = np.array([10, 20, 30])
arr2 = np.array([1, 2, 3])
# 逐元素运算
print(arr1 + arr2)  # [11 22 33]
print(arr1 - arr2)  # [ 9 18 27]
print(arr1 * arr2)  # [10 40 90]
print(arr1 / arr2)  # [10. 10. 10.]
```

这些操作比使用 Python 循环快得多，因为 NumPy 利用了向量化计算。

对于指数和对数等数学变换，NumPy 提供了内置函数：

```python
arr = np.array([1, 2, 3, 4])
print(np.exp(arr))   # 指数：[2.718 7.389 20.085 54.598]
print(np.log(arr))   # 自然对数：[0. 0.693 1.099 1.386]
print(np.sqrt(arr))  # 平方根：[1. 1.414 1.732 2.]
```

#### 聚合：求和、均值、最小值和最大值

总结数据是分析中最常见的任务之一。NumPy 使得计算整个数组或特定轴上的总和、均值、最小值和最大值等指标变得容易。

```python
arr = np.array([[10, 20, 30],
                [40, 50, 60]])
print(np.sum(arr))   # 210（所有元素的总和）
print(np.mean(arr))   # 35.0（均值/平均值）
print(np.min(arr))   # 10（最小值）
print(np.max(arr))   # 60（最大值）
```

对于多维数组，你可以指定一个轴来按行或按列执行操作。

```python
print(np.sum(arr, axis=0))  # 按列求和：[50 70 90]
print(np.mean(arr, axis=1)) # 按行求均值：[20. 50.]
```

这在处理大型数据集时非常方便，你需要分析行或列的趋势。

#### 标准差和方差

在统计分析中，标准差（`std`）和方差（`var`）衡量数据的离散程度。NumPy 提供了高效的函数来计算它们。

```python
arr = np.array([10, 20, 30, 40, 50])
print(np.var(arr))  # 方差：200.0
print(np.std(arr))  # 标准差：14.14
```

较高的标准差表示数据点更分散，而较低的值则表示它们更集中。

#### 中位数、百分位数和分位数

中位数是数据集的中间值，而百分位数和分位数有助于理解数据分布。

```python
arr = np.array([5, 15, 25, 35, 45])
print(np.median(arr))        # 25.0（中间值）
print(np.percentile(arr, 50)) # 第 50 百分位数（与中位数相同）
print(np.percentile(arr, 75)) # 第 75 百分位数（上四分位数）
```

这些指标在异常值检测、金融建模和风险分析中很有用。

#### 三角函数和双曲函数

对于科学和工程应用，NumPy 包含正弦、余弦和正切等三角函数。

```python
angles = np.array([0, np.pi/2, np.pi])
print(np.sin(angles))  # [ 0.  1.  0.]
print(np.cos(angles))  # [ 1.  0. -1.]
print(np.tan(angles))  # [ 0.  1.635e+16 -1.224e-16]
```

如果你使用弧度但需要角度，或者反之亦然：

```python
print(np.degrees(np.pi))  # 将π转换为角度：180.0
print(np.radians(180))    # 将 180°转换为弧度：3.1415...
```

这在几何、物理模拟和图像处理等机器学习应用中特别有用。

#### 线性代数运算

NumPy 还为线性代数运算提供了高效的函数，这对于机器学习和科学计算至关重要。

创建矩阵并执行矩阵乘法：

```python
A = np.array([[1, 2],
              [3, 4]])
B = np.array([[5, 6],
              [7, 8]])
product = np.dot(A, B)
print(product)
```

输出：

```
[[19 22]
 [43 50]]
```

对于行列式、特征值和矩阵求逆：

```python
from numpy.linalg import det, inv, eig
print(det(A))  # 行列式：-2.0
print(inv(A))  # 逆矩阵：
print(eig(A))  # 特征值和特征向量
```



这些操作是数据科学、物理学和人工智能模型的基础。

#### 随机数生成

NumPy 的`random`模块允许你创建随机数、模拟数据集，并为模型生成噪声。

```python
np.random.seed(42)  # 设置种子以确保结果可复现

rand_nums = np.random.rand(3)  # 三个介于 0 和 1 之间的随机数
print(rand_nums)

rand_ints = np.random.randint(1, 100, size=(2,3))  # 2x3 个介于 1 到 99 之间的随机整数
print(rand_ints)
```

对于正态（高斯）分布，这在统计学和机器学习中经常使用：

```python
normal_data = np.random.normal(loc=0, scale=1, size=5)
print(normal_data)
```

NumPy 的数学和统计函数提供了处理数值数据的快速高效方法。无论你需要基础算术运算、高级统计分析还是矩阵运算，NumPy 都是为高性能计算而构建的。

当你开始处理真实世界的数据集时，这些函数在数据清洗、预处理和高级分析中将非常宝贵。

接下来，我们将探讨如何处理缺失数据和性能优化，让你的工作流程更加高效！

### 2.4 处理缺失数据与性能优化

处理缺失数据是数据分析中最大的挑战之一。无论你处理的是财务记录、客户调查还是传感器数据，如果处理不当，缺失值都可能导致错误的结论。

同时，在处理大型数据集时，优化性能至关重要。NumPy 本身是为速度而设计的，但了解如何利用其优化功能可以显著提高效率。

让我们深入了解 NumPy 如何帮助处理缺失数据和提升性能。

#### 在 NumPy 中处理缺失数据

与 Pandas 使用`NaN`（非数字）内置处理缺失数据不同，NumPy 没有内置的“缺失值”表示。相反，它依赖于特殊值如`np.nan`（用于浮点数组）或掩码技术。

### 识别缺失值

如果你的数据集包含`NaN`值，NumPy 提供了检测它们的函数：

```python
import numpy as np

arr = np.array([1, 2, np.nan, 4, 5, np.nan])
print(np.isnan(arr))  # [False False  True False False  True]
```

要计算缺失值的数量：

```python
print(np.sum(np.isnan(arr)))  # 2
```

了解`NaN`值的位置有助于决定如何处理它们。

##### 移除缺失值

一种方法是移除包含`NaN`值的行或列，特别是当它们只占数据的一小部分时。

```python
clean_arr = arr[~np.isnan(arr)]
print(clean_arr)  # [1. 2. 4. 5.]
```

这种方法适用于少量缺失数据，但如果丢失的信息过多，可能不是理想的选择。

##### 替换缺失值（插补）

你可以用合理的估计值（如均值、中位数或零）来替换缺失值，而不是直接移除它们。

```python
arr[np.isnan(arr)] = np.nanmean(arr)  # 用数组的均值替换 NaN
print(arr)  # [ 1.  2.  3.  4.  5.  3.]
```

用均值替换在数据分析中很常见，但根据你的数据集，中位数或众数可能更合适。

#### 在 NumPy 中优化性能

处理大型数据集时，性能变得至关重要。NumPy 本身已经为速度进行了优化，但仍有方法可以进一步提高效率。

##### 使用向量化操作代替循环

NumPy 最大的优势之一是向量化，它允许你对整个数组应用操作，而无需使用缓慢的 Python 循环。

```python
arr = np.arange(1_000_000)

# 缓慢的基于循环的方法
squared_loop = np.array([x**2 for x in arr])

# 快速的向量化方法
squared_vectorized = arr**2
```

向量化方法比循环快数百倍。

##### 高效的数据类型

默认情况下，NumPy 使用`float64`，但如果你不需要那么高的精度，使用`float32`或`int32`可以节省内存。

```python
arr_float64 = np.array([1, 2, 3], dtype=np.float64)
arr_float32 = np.array([1, 2, 3], dtype=np.float32)

print(arr_float64.nbytes)  # 24 字节
print(arr_float32.nbytes)  # 12 字节
```

当处理数百万个数字时，选择正确的数据类型可以产生显著差异。

##### 使用内存映射处理大文件

如果你处理的是无法完全加载到内存中的大型数据集，内存映射允许 NumPy 仅按需加载文件的部分内容。

```python
memmap_array = np.memmap('large_dataset.dat', dtype='float32', mode='r', shape=(10000, 10000))
```

这在处理大于 RAM 的数据集时非常有用。

##### 利用 NumPy 的内置函数

NumPy 提供了用于排序、搜索和聚合的优化函数，这些函数比标准 Python 实现快得多。

例如，对数组进行排序：

```python
arr = np.random.randint(1, 100, size=1000000)

# 较慢的 Python 排序
sorted_arr = sorted(arr)

# 更快的 NumPy 排序
sorted_np_arr = np.sort(arr)
```

NumPy 的排序函数使用高度优化的算法，如快速排序和归并排序，以实现高速。

### 最终思考

处理缺失数据对于准确分析至关重要，NumPy 提供了灵活的工具来识别、移除和插补缺失值。同时，向量化、高效数据类型和内存映射等性能优化技术有助于提高效率，尤其是在处理大型数据集时。

掌握这些概念将使你的数据分析工作流程更快、更可靠。在下一章中，我们将探索 Pandas，这是一个建立在 NumPy 之上的强大库，专门用于数据操作和分析。

# 第三章：使用 PANDAS 进行数据整理

数据在初次收集时很少是完美的。无论你处理的是电子表格、数据库还是网络数据，你经常会遇到缺失值、不一致性、重复项或混乱的格式。这就是 Pandas 的用武之地——一个强大的 Python 库，旨在使数据操作变得简单高效。

在本章中，我们将探讨 Pandas 如何帮助你有效地构建、清洗和分析数据。学完本章，你将为使用 Pandas 处理真实世界的数据整理打下坚实的基础。

## 3.1 数据帧与序列简介

如果你在 Python 中处理数据，Pandas 是你最好的朋友。它简化了结构化数据的处理，让你可以轻松地清洗、操作和分析数据集。Pandas 的核心是两个强大的结构：`Series`和`DataFrame`。

可以将`Series`想象成单列数据，就像一个列表或带有标签的 Excel 列。而`DataFrame`则是一个包含多列多行的完整表格，类似于电子表格或 SQL 表。理解这些结构是在 Python 中进行高效数据处理的基础。

### 理解 Pandas 序列

`Series`是一个带标签的一维数组，也称为索引。与标准的 Python 列表或 NumPy 数组不同，Pandas 的`Series`具有内置索引，这使得访问和操作数据更加方便。

让我们使用 Pandas 创建一个简单的`Series`。

### 创建 Pandas 序列

首先，确保你已经安装了 Pandas：

```bash
pip install pandas
```

现在，让我们从一个 Python 列表创建一个基本的`Series`：

```python
import pandas as pd

data = [100, 200, 300, 400]
series = pd.Series(data)
print(series)
```

输出：

```
0    100
1    200
2    300
3    400
dtype: int64
```

默认情况下，Pandas 分配数字索引（0, 1, 2, …）。但是，我们可以设置自定义标签以提高可读性。

### 序列中的自定义索引

在处理真实世界的数据时，添加有意义的标签会很有帮助：

```python
labels = ['A', 'B', 'C', 'D']
series = pd.Series(data, index=labels)
print(series)
```

输出：

```
A    100
B    200
C    300
D    400
dtype: int64
```

使用带标签的索引，检索值更加直观：

```python
print(series['B'])  # 输出：200
```



这种结构对于元素具有有意义标签的数据集非常有用，例如股票价格、传感器读数或分类数据。

### Pandas DataFrame 简介

`Series` 是单列，而 `DataFrame` 是包含多列的完整表格。可以将其视为 `Series` 对象的字典，其中每一列都是一个独立的 `Series`。

让我们从字典创建一个 `DataFrame`：

```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35],
    'City': ['New York', 'Los Angeles', 'Chicago']
}
df = pd.DataFrame(data)
print(df)
```

输出：

```
     Name  Age         City
0   Alice   25     New York
1     Bob   30  Los Angeles
2  Charlie   35      Chicago
```

每一列都有一个名称，每一行都有一个索引。默认情况下，Pandas 会分配数字索引，但我们可以自定义它们。

### DataFrame 中的自定义索引

我们可以将某一列设置为索引：

```python
df.set_index('Name', inplace=True)
print(df)
```

输出：

```
        Age         City
Name                    
Alice    25     New York
Bob      30  Los Angeles
Charlie  35      Chicago
```

现在，我们可以使用有意义的标签来访问行：

```python
print(df.loc['Bob'])
```

### 访问 DataFrame 中的数据

你可以像访问字典一样访问特定列：

```python
print(df['Age'])
```

要访问多列：

```python
print(df[['Name', 'City']])
```

你也可以根据条件选择行。例如，如果你想要所有年龄大于 28 的人：

```python
print(df[df['Age'] > 28])
```

Pandas 也支持像 NumPy 一样的切片：

```python
print(df.iloc[0:2])  # 前两行
```

### 修改 DataFrame

添加新列很简单：

```python
df['Salary'] = [50000, 60000, 70000]
```

更新值：

```python
df.loc['Alice', 'Age'] = 26
```

删除列：

```python
df.drop(columns=['Salary'], inplace=True)
```

Pandas 的 `Series` 和 `DataFrame` 是 Python 中数据操作的基石。掌握它们将使处理数据集变得直观而高效。

在下一节中，我们将探讨如何导入和导出数据，确保你能够无缝地处理 CSV、Excel、JSON 和 SQL 数据库等文件。

## 3.2 导入和导出数据（CSV、Excel、JSON、SQL）

数据很少孤立存在。无论你是在处理财务报告、客户数据库还是机器学习数据集，你的数据很可能来自外部来源，如 CSV 文件、Excel 电子表格、JSON API 或 SQL 数据库。Pandas 使得导入、操作和导出这些格式的数据变得异常简单，让你能够将 Python 无缝集成到实际工作流程中。

### 处理 CSV 文件

CSV（逗号分隔值）是存储结构化数据最常见的格式之一。它因其简单和轻量级而被广泛使用。

### 导入 CSV 数据

让我们从将 CSV 文件加载到 Pandas `DataFrame` 开始。假设我们有一个名为 `employees.csv` 的文件，内容如下：

```
Name,Age,Department,Salary
Alice,25,HR,50000
Bob,30,IT,60000
Charlie,35,Finance,70000
```

要将此文件读入 Pandas：

```python
import pandas as pd
df = pd.read_csv('employees.csv')
print(df)
```

Pandas 自动将 CSV 转换为结构化的 `DataFrame`：

```
     Name  Age Department  Salary
0   Alice   25        HR   50000
1     Bob   30        IT   60000
2  Charlie   35  Finance   70000
```

如果你的 CSV 文件没有表头，请指定 `header=None` 并手动提供列名：

```python
df = pd.read_csv('employees.csv', header=None, names=['Name', 'Age', 'Department', 'Salary'])
```

### 将数据导出为 CSV

修改数据集后，你可能希望将其保存回 CSV 文件。你可以这样做：

```python
df.to_csv('updated_employees.csv', index=False)
```

设置 `index=False` 可防止 Pandas 将行索引写入文件，保持格式整洁。

### 处理 Excel 文件

Excel 在商业和数据分析中被广泛使用。Pandas 为读写 Excel 文件提供了强大的支持。

### 导入 Excel 数据

要读取 Excel 文件，请确保已安装 `openpyxl`：

```bash
pip install openpyxl
```

现在，加载一个 Excel 文件（`data.xlsx`）：

```python
df = pd.read_excel('data.xlsx', sheet_name='Sheet1')
print(df)
```

如果 Excel 文件有多个工作表，请指定工作表名称。你也可以将所有工作表加载到一个字典中：

```python
sheets = pd.read_excel('data.xlsx', sheet_name=None)  # 返回一个 DataFrame 字典
```

### 将数据导出为 Excel

将你的 `DataFrame` 保存为 Excel 文件：

```python
df.to_excel('output.xlsx', index=False)
```

要将多个工作表保存在一个 Excel 文件中：

```python
with pd.ExcelWriter('multi_sheet.xlsx') as writer:
    df.to_excel(writer, sheet_name='Employees')
    another_df.to_excel(writer, sheet_name='Departments')
```

### 处理 JSON 数据

JSON（JavaScript 对象表示法）在 Web API 和现代数据存储系统中常用。

### 导入 JSON 数据

考虑一个 `data.json` 文件：

```json
[
  {"name": "Alice", "age": 25, "department": "HR"},
  {"name": "Bob", "age": 30, "department": "IT"}
]
```

要将其加载到 Pandas `DataFrame` 中：

```python
df = pd.read_json('data.json')
print(df)
```

这会自动将 JSON 结构化为表格格式。

### 将数据导出为 JSON

将 `DataFrame` 转换为 JSON 文件：

```python
df.to_json('output.json', orient='records', indent=4)
```

`orient='records'` 选项确保数据以字典列表的形式存储，`indent=4` 使其更具可读性。

### 处理 SQL 数据库

对于大规模应用，SQL 数据库是数据存储的支柱。Pandas 可以连接到 SQLite、MySQL、PostgreSQL 和其他数据库来读写结构化数据。

### 设置 SQLite 数据库

首先，如果你还没有安装 SQLite，请安装它：

```bash
pip install sqlite3
```

然后，将 Pandas 连接到 SQLite 数据库：

```python
import sqlite3
conn = sqlite3.connect('company.db')  # 创建数据库或连接到现有数据库
df = pd.read_sql_query("SELECT * FROM employees", conn)
print(df)
```

### 将数据写入数据库

要将 Pandas `DataFrame` 存储到 SQL 表中：

```python
df.to_sql('employees', conn, if_exists='replace', index=False)
```

`if_exists='replace'` 选项确保如果表已存在，则用新数据替换它。

无缝的数据导入和导出对于实际数据分析至关重要。无论你使用的是 CSV、Excel、JSON 还是 SQL 数据库，Pandas 都提供了直观的函数来高效处理数据。

在下一节中，我们将深入探讨数据清洗技术，确保你导入的数据没有缺失值、重复项和不一致之处。

## 3.3 清洗数据：处理缺失值和重复项

数据很少是完美的。无论是缺失值、重复条目还是不一致的格式，现实世界的数据集在分析前通常需要清洗。Pandas 提供了强大的工具来识别、处理和清理混乱的数据，确保你的分析准确可靠。

### 识别缺失值

缺失值可能由多种原因造成：数据录入错误、记录不完整或系统故障。在 Pandas 中，缺失值通常表示为 `NaN`（非数字）。

让我们从一个包含缺失值的数据集开始：

```python
import pandas as pd
import numpy as np

# 创建一个包含缺失值的示例 DataFrame
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David', np.nan],
    'Age': [25, np.nan, 30, 35, 40],
    'Department': ['HR', 'IT', 'Finance', np.nan, 'Marketing'],
    'Salary': [50000, 60000, np.nan, 70000, 80000]
}
df = pd.DataFrame(data)
print(df)
```

输出：

```
     Name   Age Department   Salary
0   Alice  25.0        HR  50000.0
1     Bob   NaN        IT  60000.0
2  Charlie  30.0   Finance      NaN
3   David  35.0       NaN  70000.0
```




4     NaN  40.0  Marketing  80000.0

要检查缺失值，请使用：

```python
print(df.isnull())  # Returns True for missing values

print(df.isnull().sum())  # Counts missing values per column
```

### 处理缺失数据

### 1. 删除缺失值

如果缺失值很少，且删除它们不会影响分析，你可以将其删除：

```python
df_cleaned = df.dropna()

print(df_cleaned)
```

默认情况下，`dropna()` 会删除任何包含至少一个缺失值的行。要仅删除所有值都缺失的行，请使用：

```python
df_cleaned = df.dropna(how='all')
```

要删除包含缺失值的列：

```python
df_cleaned = df.dropna(axis=1)  # axis=1 drops columns instead of rows
```

### 2. 填充缺失值

如果删除数据不是理想的选择，你可以使用以下方法填充缺失值：

#### 用特定值填充

例如，用平均年龄替换缺失的年龄：

```python
df['Age'].fillna(df['Age'].mean(), inplace=True)
```

你也可以用占位符替换分类列中的缺失值：

```python
df['Department'].fillna('Unknown', inplace=True)
```

#### 前向填充和后向填充

要传播前一个或后一个值：

```python
df.fillna(method='ffill', inplace=True)  # Forward fill

df.fillna(method='bfill', inplace=True)  # Backward fill
```

这些方法在处理时间序列数据时非常有用。

### 处理重复数据

重复记录可能会扭曲分析，尤其是在聚合或计数数据时。

要检查重复项：

```python
print(df.duplicated())  # Returns True for duplicate rows

print(df.duplicated().sum())  # Count of duplicate rows
```

要删除重复项：

```python
df = df.drop_duplicates()
```

如果只有某些列定义了重复项，请指定它们：

```python
df = df.drop_duplicates(subset=['Name', 'Age'])
```

清理数据是数据分析和机器学习中的关键步骤。无论是处理缺失值、重复项还是不一致的数据，Pandas 都提供了灵活的工具来高效地清理数据集。

在下一节中，我们将探讨排序、筛选和聚合数据——这些是从结构化数据中组织和提取有意义见解的基本技能。

## 3.4 筛选、排序和聚合

数据清理完成后，下一步是通过筛选特定记录、对数据进行排序以提高可读性，以及聚合值来总结信息，从而提取有意义的见解。这些操作是探索性数据分析（EDA）的基础，并有助于揭示数据集中的模式。

### 在 Pandas 中筛选数据

筛选允许你根据条件选择特定的行。让我们使用一个示例数据集来演示：

```python
import pandas as pd

# Sample employee dataset

data = {

    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],

    'Age': [25, 30, 35, 40, 45],

    'Department': ['HR', 'IT', 'Finance', 'IT', 'Marketing'],

    'Salary': [50000, 60000, 70000, 80000, 90000]

}

df = pd.DataFrame(data)

print(df)
```

输出：

```markdown
     Name  Age Department  Salary
0   Alice   25        HR  50000
1     Bob   30        IT  60000
2  Charlie   35   Finance  70000
3   David   40        IT  80000
4     Eve   45  Marketing  90000
```

筛选年龄大于 30 的员工：

```python
df_filtered = df[df['Age'] > 30]

print(df_filtered)
```

筛选 IT 部门的员工：

```python
df_it = df[df['Department'] == 'IT']

print(df_it)
```

对于多个条件，使用 `&`（与）或 `|`（或）：

```python
df_high_salary = df[(df['Salary'] > 60000) & (df['Department'] == 'IT')]

print(df_high_salary)
```

### 排序数据

排序使大型数据集更易于解释。你可以按单列或多列排序。

按薪资升序排序：

```python
df_sorted = df.sort_values(by='Salary')

print(df_sorted)
```

按降序排序：

```python
df_sorted = df.sort_values(by='Salary', ascending=False)
```

按多列排序（先按部门，再按薪资）：

```python
df_sorted = df.sort_values(by=['Department', 'Salary'], ascending=[True, False])

print(df_sorted)
```

### 聚合：总结数据

聚合有助于计算汇总统计信息，如总计、平均值和计数。

计算平均薪资：

```python
average_salary = df['Salary'].mean()

print("Average Salary:", average_salary)
```

获取每个部门的摘要：

```python
df_grouped = df.groupby('Department')['Salary'].mean()

print(df_grouped)
```

统计每个部门的员工人数：

```python
df_count = df.groupby('Department')['Name'].count()

print(df_count)
```

进行多个聚合：

```python
df_summary = df.groupby('Department').agg({'Salary': ['mean', 'max', 'min']})

print(df_summary)
```

### 最终思考

筛选、排序和聚合是高效操作和分析数据的基本技能。掌握这些技术将帮助你揭示驱动决策的模式和见解。

# 第 4 章

## 数据转换与操作

数据转换和操作是数据分析的核心。一旦我们清理并准备好了数据集，我们通常需要对其进行重构、合并和应用操作，以获得更深入的见解。本章涵盖：

*   分组和数据透视表以总结数据

*   合并和连接数据集以组合多个来源

*   应用函数和向量化操作以提高效率

*   处理时间序列数据以进行时间分析

这些技术将帮助你有效地重塑和分析数据，使其对决策更有用。

### 4.1 分组和数据透视表

数据分析通常涉及总结大型数据集以揭示趋势和模式。在处理结构化数据时，两种基本技术——分组和数据透视表——使我们能够高效地聚合和分析信息。

在本节中，我们将探讨如何对数据进行分组、创建数据透视表，以及如何使用这些技术来获取见解。我们将通过实际示例来确保你理解如何在现实场景中有效地应用它们。

#### 使用 `groupby()` 对数据进行分组

分组是分析数据时的基本操作。它帮助我们根据特定类别聚合值。

#### 理解 Pandas 中的 `groupby()`

让我们从一个包含不同商店和产品销售记录的简单数据集开始。

```python
import pandas as pd

# Sample sales data

data = {

    'Store': ['A', 'A', 'B', 'B', 'C', 'C'],

    'Product': ['X', 'Y', 'X', 'Y', 'X', 'Y'],

    'Sales': [100, 200, 150, 250, 120, 300]

}

df = pd.DataFrame(data)

print(df)
```

此数据集包含三个商店（A、B、C）的销售数据，每个商店销售两种产品（X 和 Y）。

#### 按单列分组

如果我们想找出每个商店的总销售额，可以使用 `groupby()`。

```python
df_grouped = df.groupby('Store')['Sales'].sum()

print(df_grouped)
```

输出：

```css
Store
A    300
B    400
C    420
```

每个商店的总销售额已被聚合为一个值。

#### 按多列分组

如果我们需要每个商店每个产品的销售额，可以按多列分组。

```python
df_grouped = df.groupby(['Store', 'Product'])['Sales'].sum()

print(df_grouped)
```

输出：

```css
Store Product
A     X         100
      Y         200
B     X         150
      Y         250
C     X         120
      Y         300
```

这提供了每个商店内每个产品的销售结构化视图。

#### 应用多个聚合函数

Pandas 允许我们一次应用多个聚合函数：

```python
df_grouped = df.groupby('Store')['Sales'].agg(['sum', 'mean', 'max'])

print(df_grouped)
```

输出：

```css
       sum  mean  max
Store                
A      300  150.0  200
B      400  200.0  250
C      420  210.0  300
```

这显示了每个商店的总销售额、平均销售额和最高单笔销售额。

#### 创建数据透视表




数据透视表提供了另一种汇总和重构数据的方式，比`groupby()`更具灵活性。

#### 构建简单的数据透视表

让我们将销售数据转换为数据透视表，其中：

*   门店作为行
*   产品作为列
*   销售额作为值

```python
df_pivot = df.pivot_table(values='Sales', index='Store', columns='Product', aggfunc='sum', fill_value=0)
print(df_pivot)
```

输出：

```css
Product    X    Y
Store           
A        100  200
B        150  250
C        120  300
```

这使得比较更加容易。现在我们可以看到每个产品在每个门店的表现。

#### 使用数据透视表进行多级聚合

数据透视表允许我们在多个层级上聚合数据。让我们计算每个产品在每个门店的总销售额和平均销售额。

```python
df_pivot_multi = df.pivot_table(values='Sales', index='Store', columns='Product', aggfunc=['sum', 'mean'], fill_value=0)
print(df_pivot_multi)
```

输出：

```css
         sum       mean     
Product    X    Y     X      Y
Store                         
A        100  200  100.0  200.0
B        150  250  150.0  250.0
C        120  300  120.0  300.0
```

这以结构化的格式添加了总销售额和平均销售额。

#### 在数据透视表中筛选数据

数据透视表也可以进行筛选。例如，要仅显示产品 Y 销售额超过 200 的门店，我们使用：

```python
df_filtered = df_pivot[df_pivot['Y'] > 200]
print(df_filtered)
```

输出：

```mathematica
Product    X    Y
Store           
B        150  250
C        120  300
```

门店 A 被排除，因为其产品 Y 的销售额为 200 或更低。

分组和数据透视表是汇总数据的强大工具。

*   当你需要以结构化格式进行聚合时，使用`groupby()`。
*   当你需要使用多个聚合函数进行灵活汇总时，使用数据透视表。

掌握这些技术将使你能够快速高效地提取洞察，为后续章节的深入分析奠定基础。

### 4.2 合并与连接数据集

数据很少存储在单个、结构完美的文件中。大多数现实世界的数据集分布在多个来源中，需要我们在进行有意义的分析之前将其组合和整合。

在处理关系型数据时，合并和连接数据集至关重要，因为信息存储在不同的表或文件中。Pandas 提供了强大的工具来高效地组合数据集，使你能够轻松地对齐、匹配和丰富你的数据。

在本节中，我们将探讨如何在 Pandas 中合并和连接数据集，并提供实践示例以巩固你的理解。

#### 理解 Pandas 中的数据合并

合并数据集类似于执行 SQL 连接，我们基于共享列（也称为键）来组合表。

Pandas 为此提供了`merge()`和`join()`函数，我们将对两者进行探讨。

让我们从创建两个小数据集开始：

```python
import pandas as pd

# 第一个数据集：员工详情
employees = pd.DataFrame({
    'Employee_ID': [101, 102, 103, 104],
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Department': ['HR', 'IT', 'Finance', 'Marketing']
})

# 第二个数据集：员工薪资
salaries = pd.DataFrame({
    'Employee_ID': [101, 102, 103, 105],
    'Salary': [50000, 60000, 55000, 70000]
})

print(employees)
print(salaries)
```

这代表两个独立的数据集：一个包含员工详情，另一个包含他们的薪资。请注意，`Employee_ID` 105 存在于`salaries`中，但不存在于`employees`中。

#### 使用`merge()`组合数据集

`merge()`函数允许我们基于共同列组合数据集。

#### 执行内连接

内连接仅保留两个数据集中匹配的记录。

```python
merged_df = employees.merge(salaries, on='Employee_ID', how='inner')
print(merged_df)
```

输出：

```nginx
   Employee_ID     Name Department  Salary
0         101    Alice        HR   50000
1         102      Bob        IT   60000
2         103  Charlie  Finance   55000
```

由于`Employee_ID` 104（来自`employees`）和 105（来自`salaries`）在另一个数据集中没有匹配项，因此它们被排除。

#### 执行外连接

如果我们想保留两个数据集中的所有记录，我们使用外连接：

```python
merged_df = employees.merge(salaries, on='Employee_ID', how='outer')
print(merged_df)
```

输出：

```pgsql
   Employee_ID     Name Department    Salary
0         101    Alice        HR   50000.0
1         102      Bob        IT   60000.0
2         103  Charlie  Finance   55000.0
3         104    David  Marketing       NaN
4         105      NaN       NaN   70000.0
```

*   员工 104 在`Salary`列中显示为`NaN`，因为他们不存在于`salaries`中。
*   员工 105 在`Name`和`Department`列中显示为`NaN`，因为他们不存在于`employees`中。

#### 使用`join()`连接数据

当基于索引值而非列合并数据集时，`join()`函数非常有用。

让我们修改数据集，使`Employee_ID`成为索引。

```python
employees.set_index('Employee_ID', inplace=True)
salaries.set_index('Employee_ID', inplace=True)

merged_df = employees.join(salaries, how='inner')
print(merged_df)
```

输出：

```markdown
             Name Department  Salary
Employee_ID                           
101        Alice        HR   50000
102          Bob        IT   60000
103      Charlie  Finance   55000
```

这与`merge()`的工作方式类似，但需要匹配的索引。

如果我们想执行外连接：

```python
merged_df = employees.join(salaries, how='outer')
print(merged_df)
```

这将保留所有员工和薪资，就像`merge(how='outer')`一样。

#### 处理不同的列名

有时，数据集对相同的键使用不同的列名。我们可以在`merge()`中显式指定它们。

```python
salaries_renamed = salaries.rename(columns={'Employee_ID': 'ID'})
merged_df = employees.merge(salaries_renamed, left_on='Employee_ID', right_on='ID', how='inner')
print(merged_df)
```

这确保我们将`employees`中的`Employee_ID`与`salaries`中的`ID`进行匹配。

#### 合并多个数据集

我们可以顺序合并多个数据集。假设我们添加第三个包含员工绩效评级的数据集：

```python
performance = pd.DataFrame({
    'Employee_ID': [101, 102, 103, 104],
    'Rating': [4.5, 4.0, 3.8, 4.2]
})

merged_all = employees.merge(salaries, on='Employee_ID', how='left').merge(performance, on='Employee_ID', how='left')
print(merged_all)
```

这为我们提供了一个完整的数据集，包含员工详情、薪资和绩效评级。

合并和连接是处理关系型数据的关键技术。

*   当处理共同键时，使用`merge()`。
*   当基于索引值合并时，使用`join()`。
*   根据你想要保留的数据，选择适当的连接类型（`inner`、`outer`、`left`、`right`）。

通过掌握这些技术，你可以自信地组合数据集，丰富你的数据，并为其进行更深入的分析做好准备。

### 4.3 应用函数和向量化操作

使用 Python 进行数据分析的最大优势之一，尤其是在使用 Pandas 等库时，是能够轻松地对整个数据集应用操作。无论你是在清理、转换还是丰富数据，知道如何应用自定义函数并利用向量化操作，都可以显著提高代码的效率和可读性。

让我们以友好、实践的方式探讨这个概念，并了解如何使用 Pandas 对整个 DataFrame 和 Series 应用操作。

#### 为什么首先要应用函数？

在处理数据时，你经常发现自己需要转换值。例如，你可能想要：

*   标准化数值列
*   从文本中提取信息
*   格式化日期值
*   应用条件逻辑



与其逐行循环处理（这种方法速度慢且不够 Pythonic），你可以使用`.apply()`、`.map()`、`.applymap()`以及向量化操作等强大工具，直接对整列或整个表格应用函数。

#### 使用示例数据集入门

让我们创建一个小数据集来进行实验：

```python
import pandas as pd

data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 32, 45, 28],
    'Salary': [50000, 62000, 58000, 52000]
}

df = pd.DataFrame(data)
print(df)
```

你应该会看到：

```
      Name  Age  Salary
0    Alice   25   50000
1      Bob   32   62000
2  Charlie   45   58000
3    David   28   52000
```

#### 使用向量化操作

向量化操作是对整列执行算术或逻辑运算最快、最高效的方式。

假设我们想给每位员工的工资增加 10%的奖金：

```python
df['Salary_With_Bonus'] = df['Salary'] * 1.10
print(df)
```

搞定。就是这样。不需要循环。Pandas 在底层以极快的速度处理了它。

#### 使用`.apply()`应用自定义函数

如果你想对每一行或每一列应用自定义函数怎么办？

假设我们想根据年龄对员工进行分类：

```python
def age_group(age):
    if age < 30:
        return 'Young'
    elif age < 40:
        return 'Mid-age'
    else:
        return 'Senior'

df['Age_Group'] = df['Age'].apply(age_group)
print(df)
```

你现在得到：

```
      Name  Age  Salary  Salary_With_Bonus Age_Group
0    Alice   25   50000            55000.0     Young
1      Bob   32   62000            68200.0   Mid-age
2  Charlie   45   58000            63800.0    Senior
3    David   28   52000            57200.0     Young
```

这非常强大。`.apply()`让你可以使用自己的逻辑——代码清晰、可读且高效。

#### 对行应用函数

你也可以使用`axis=1`按行应用函数。让我们将姓名和年龄合并成一个描述性列：

```python
df['Summary'] = df.apply(lambda row: f"{row['Name']} is {row['Age']} years old", axis=1)
print(df[['Name', 'Summary']])
```

这会得到：

```
      Name                Summary
0    Alice    Alice is 25 years old
1      Bob     Bob is 32 years old
2  Charlie  Charlie is 45 years old
3    David    David is 28 years old
```

这对于创建自定义报告或摘要非常有用。

#### 何时使用`.map()`与`.apply()`

`.map()`非常适合转换 Series（单列）中的值，特别是当使用字典或简单函数时。

示例：为每个年龄组分配一个简短代码：

```python
group_codes = {
    'Young': 'Y',
    'Mid-age': 'M',
    'Senior': 'S'
}

df['Group_Code'] = df['Age_Group'].map(group_codes)
print(df[['Age_Group', 'Group_Code']])
```

当你只是映射值时，这比使用`.apply()`更简单、更快。

#### 使用`.applymap()`对整个 DataFrame 应用函数

假设你想将整个 DataFrame 中的每个字符串转换为大写（仅在适用时）。为此，`.applymap()`是你的朋友：

```python
def to_upper(val):
    if isinstance(val, str):
        return val.upper()
    return val

df_upper = df.applymap(to_upper)
print(df_upper.head())
```

此方法遍历 DataFrame 中的每个单元格并应用函数，使其在全局格式化或清理数据时非常方便。

掌握函数和向量化操作将为你节省大量时间，并使你的代码更清晰、更高效。

对于速度使用向量化操作，对于灵活性使用`.apply()`，对于简单转换使用`.map()`，当你需要处理 DataFrame 中的每个元素时使用`.applymap()`。

一旦你熟悉了这些工具，数据操作就不再是编写循环，而是更多地从转换的角度思考——而这正是 Pandas 真正魅力开始闪耀的地方。

### 4.4 处理时间序列数据

时间序列数据无处不在，从股票价格和天气报告到网站流量和服务器日志。如果你的数据包含时间戳，你就是在处理时间序列。Pandas 使分析这类数据不仅易于管理，而且实际上很有趣，一旦你知道使用哪些工具。

在本节中，我们将探讨如何处理日期和时间、执行基于时间的索引、重采样数据，以及从时间序列数据集中提取有意义的见解。

#### 准备工作：加载时间序列数据

让我们从一个模拟每日销售的简单数据集开始：

```python
import pandas as pd
import numpy as np

# 创建一个日期范围
dates = pd.date_range(start="2023-01-01", periods=10, freq="D")

# 创建一个包含虚拟销售数据的 DataFrame
data = {
    "Date": dates,
    "Sales": np.random.randint(100, 200, size=10)
}

df = pd.DataFrame(data)
print(df)
```

你会得到类似这样的结果：

```
        Date  Sales
0 2023-01-01    157
1 2023-01-02    120
2 2023-01-03    168
...
```

在进行任何时间序列操作之前，你需要确保`Date`列已设置为索引。

```python
df.set_index("Date", inplace=True)
```

现在 DataFrame 已按日期索引，这为各种基于时间的操作打开了大门。

#### 日期索引和筛选

一旦你的数据按日期时间列索引，查询就变得更加直观。

想获取 1 月 3 日的销售数据？

```python
df.loc["2023-01-03"]
```

需要前 3 天的数据？

```python
df.loc["2023-01-01":"2023-01-03"]
```

这之所以有效，是因为 Pandas 识别基于时间的索引，并允许你自然地进行切片。

#### 重采样：改变频率

有时你会想改变时间序列的粒度——也许你有每日数据，想要月度平均值，或者你需要从小时降采样到天。

以下是如何重采样以计算周平均值：

```python
weekly_avg = df.resample("W").mean()
print(weekly_avg)
```

这会将你的数据分组到每周的桶中，并计算每个桶的平均销售额。对于平滑噪声或在更广泛的层面上比较趋势非常有用。

你也可以重采样以获取总和而不是平均值：

```python
weekly_sum = df.resample("W").sum()
```

如果你想上采样——比如从每日到每小时，并填充缺失的数据点，同样的逻辑也适用：

```python
hourly = df.resample("H").ffill()
```

这会用最后一个已知值向前填充以填补空隙。

#### 滚动窗口：移动平均和趋势

假设你想通过移动平均来平滑数据以发现趋势。这就是滚动窗口大显身手的地方。

```python
df['7D_MA'] = df['Sales'].rolling(window=3).mean()
print(df)
```

这计算了销售额的 3 日移动平均值。它有助于在不被每日波动干扰的情况下观察短期趋势。

#### 日期和时间组件

有时你会想将日期时间索引分解为更小的部分——比如提取月份或星期几。Pandas 让你可以直接访问日期时间组件。

```python
df['DayOfWeek'] = df.index.day_name()
df['Month'] = df.index.month
```

你现在可以按星期几分析趋势或按月汇总。

#### 一个真实世界的用例：按星期几分析销售

让我们通过一个快速示例，看看如何将所有这些结合起来使用。

```python
# 生成更多天数以便更好地分析
dates = pd.date_range(start="2023-01-01", periods=60, freq="D")
df = pd.DataFrame({
    "Date": dates,
    "Sales": np.random.randint(100, 300, size=60)
})
df.set_index("Date", inplace=True)

# 添加星期几
df["DayOfWeek"] = df.index.day_name()

# 按天计算平均销售额
weekday_avg = df.groupby("DayOfWeek")["Sales"].mean()
print(weekday_avg)
```

这会告诉你哪几天最适合销售。想可视化它吗？

```python
import matplotlib.pyplot as plt

weekday_avg.plot(kind="bar", title="Average Sales by Day of the Week")
plt.ylabel("Sales")
plt.show()
```

现在你不仅提取了见解，还以清晰、直观的方式将它们可视化了。

### 总结




在 Pandas 中处理时间序列数据，就像是解锁了数据分析的新关卡。一旦将索引设置为日期时间对象，你就可以按时间筛选、重采样、应用滚动窗口、提取时间成分等等——所有这些只需几行代码即可完成。

无论你是在分析业务指标的趋势、进行预测，还是仅仅探索随时间变化的模式，这些技巧都将成为你常用的工具之一。

在下一章中，我们将深入探讨使用 Matplotlib 进行数据可视化——因为观察数据往往与分析数据同样重要。

# 第五章：使用 MATPLOTLIB 和 PANDAS 进行数据可视化

数据讲述着故事，但如果你只盯着电子表格中的数字，很容易错过故事的真正含义。这就是可视化的作用所在。一个好的图表可以让复杂数据变得直观，让模式变得明显，让洞察变得可操作。

在本章中，我们将探索如何使用 Python 中最广泛使用的可视化库 Matplotlib 来让数据生动起来。我们还将探讨 Pandas 如何与之集成，以便在需要快速可视化时简化绘图过程。

## 5.1 Matplotlib 基础：折线图、柱状图和散点图

在 Python 中进行数据可视化时，Matplotlib 往往是首选。它功能强大、灵活，并在学术界和工业界被广泛采用。虽然有时它可能显得有些冗长，但一旦你理解了其基本机制，它就会成为你数据分析工具箱中宝贵的一部分。

在本节中，我们将介绍基础知识：折线图、柱状图和散点图。这些是大多数日常任务的首选图表类型。我们将探讨何时使用它们，以及如何使用真实的 Python 代码逐步构建它们。

### Matplotlib 入门

在开始绘图之前，我们需要确保 Matplotlib 已准备就绪。

如果尚未安装，可以使用以下命令安装：

```bash
pip install matplotlib
```

安装后，在 Python 脚本或 Jupyter Notebook 中导入它的方式如下：

```python
import matplotlib.pyplot as plt
```

这是标准约定。`pyplot` 是提供基本绘图功能的子模块。

让我们从一个简单的折线图开始。

### 折线图：显示随时间变化的趋势

折线图非常适合展示事物随时间的变化。假设你有一周的销售数据，并希望将其可视化。

#### 分步示例：

```python
import matplotlib.pyplot as plt

# 示例数据
days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri']
sales = [120, 135, 150, 170, 160]

# 创建图表
plt.plot(days, sales)

# 添加标题和标签
plt.title('Weekly Sales Performance')
plt.xlabel('Day')
plt.ylabel('Sales ($)')

# 添加网格线以提高可读性
plt.grid(True)

# 显示图表
plt.show()
```

这将生成一个简单但清晰的折线图。你可以立即看到一周内的上升趋势，以及周五的轻微下降。

### 柱状图：清晰比较类别

当你想比较不同类别而不关心顺序时，柱状图非常有用。当数值不需要连续时，它们尤其适用。

#### 示例：

```python
products = ['Apples', 'Bananas', 'Oranges', 'Grapes']
quantities = [80, 55, 90, 70]

plt.bar(products, quantities, color='orange')
plt.title('Fruit Inventory')
plt.xlabel('Fruit')
plt.ylabel('Quantity Available')
plt.show()
```

在这里，你可以快速判断哪种水果需求最高，或者可能只是库存过多！

### 散点图：探索关系

当你想了解两个变量如何相互关联时，散点图是你的好帮手。它们有助于揭示相关性、聚类或异常值。

#### 示例：

```python
import numpy as np

# 模拟一些数据
x = np.random.rand(50) * 100  # 例如，学习小时数
y = x * 1.5 + np.random.randn(50) * 10  # 例如，考试分数

plt.scatter(x, y, color='green', alpha=0.7)
plt.title('Study Hours vs Test Score')
plt.xlabel('Hours Studied')
plt.ylabel('Test Score')
plt.show()
```

这是可视化关系的好方法。在上面的例子中，我们可以发现一个正向趋势：学习时间越长，分数越高（带有一些噪声）。

### 混合使用：绘制多条线

有时，你会想在同一图表上比较两个或更多数据集。

#### 示例：

```python
days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri']
sales_A = [120, 135, 150, 170, 160]
sales_B = [100, 125, 140, 160, 155]

plt.plot(days, sales_A, label='Store A', marker='o')
plt.plot(days, sales_B, label='Store B', linestyle='--', marker='x')
plt.title('Sales Comparison: Store A vs Store B')
plt.xlabel('Day')
plt.ylabel('Sales ($)')
plt.legend()
plt.grid(True)
plt.show()
```

添加标记、不同的线型和图例使比较更加清晰。这对于需要在有限空间内传达更多信息的演示或报告非常有用。

### 额外提示：保存你的图表

如果你想将图表保存为图像：

```python
plt.savefig('weekly_sales.png', dpi=300)
```

这会将你当前的图表保存为高分辨率 PNG 图像，非常适合报告或在演示中分享。

Matplotlib 可能并不总是最炫酷的可视化工具，但它是最可靠的工具之一。只需几行代码，你就可以将原始数据转化为清晰的视觉效果，突出趋势、比较类别或揭示关系。一旦你熟悉了这些基础知识，你会发现自己几乎每天都在数据工作中使用它们。如果你觉得想增加一些亮点，我们将在下一节中介绍自定义颜色、注释和图例等内容。

## 5.2 自定义可视化（图例、颜色、注释）

一个精心制作的可视化不仅仅是呈现数据——它讲述一个故事。虽然 Matplotlib 中的默认图表可以完成任务，但一些深思熟虑的自定义可以使你的图表更具信息量、视觉吸引力，并适合演示。

在本节中，我们将探讨如何：

*   添加和定位图例
*   使用颜色增强清晰度
*   添加注释以突出重要数据点

最后，你将能够超越简单的图表，构建出不言自明的图表。

### 从一个基本图表开始

我们将从一个基本的折线图开始作为基础，并在其上添加自定义。

```python
import matplotlib.pyplot as plt

# 示例数据
months = ['Jan', 'Feb', 'Mar', 'Apr', 'May']
temperature_ny = [30, 35, 45, 60, 70]
temperature_sf = [50, 55, 58, 62, 65]

plt.plot(months, temperature_ny, label='New York', marker='o')
plt.plot(months, temperature_sf, label='San Francisco', marker='s')
plt.title('Average Monthly Temperature')
plt.xlabel('Month')
plt.ylabel('Temperature (°F)')
```

到目前为止，这给了我们一个可读的图表，但让我们更进一步。

### 添加图例

当你有多个数据系列时，图例可以帮助用户区分它们。添加图例很简单：

```python
plt.legend()
```

你可以像这样自定义位置：

```python
plt.legend(loc='upper left')  # 或 'upper right', 'lower center' 等。
```

你可能需要调整它以避免与线条重叠。如果你的图表内容很多，你甚至可以将图例放在图表区域之外：

```python
plt.legend(loc='center left', bbox_to_anchor=(1, 0.5))
```

这会将图例固定在绘图区域的左侧外部。

### 为图表着色

颜色不仅仅是美观——它们还有助于区分数据系列并吸引注意力。

你可以在绘图调用中直接指定颜色：

```python
plt.plot(months, temperature_ny, label='New York', color='red')
plt.plot(months, temperature_sf, label='San Francisco', color='blue')
```

Matplotlib 支持多种颜色名称，如 `'green'`、`'orange'`，或十六进制代码如 `'#FF5733'`。

如果你想在仪表板或演示中保持一致性，最好定义自己的调色板：

```python
colors = {
    'New York': '#1f77b4',
    'San Francisco': '#ff7f0e'
}
```




plt.plot(months, temperature_ny, label='New York', color=colors['New York'], marker='o')
plt.plot(months, temperature_sf, label='San Francisco', color=colors['San Francisco'], marker='s')

这种方法使得在多个图表间管理视觉样式变得更加容易。

### 标注数据点

标注可以让你将注意力引向关键时刻，例如峰值、低谷或交叉点。

假设我们想指出纽约温度超过 60°F 的那个月份：

```python
plt.annotate('NY warms up!',
             xy=('Apr', 60),
             xytext=('Mar', 65),
             arrowprops=dict(facecolor='black', arrowstyle='->'),
             fontsize=10)
```

这会从三月画一个箭头指向四月的实际点，并清晰地标记出来。你可以用这种方法来解释趋势、异常现象，甚至是预测预期。

你也可以用标记和自定义文本来突出显示特定的数据点：

```python
# Highlight the warmest month
max_temp = max(temperature_ny)
max_index = temperature_ny.index(max_temp)
plt.plot(months[max_index], max_temp, 'ro')  # red circle marker
plt.text(months[max_index], max_temp + 2, f'{max_temp}°F', color='red')
```

这使得强调数据集中的极端值或值得注意的值变得容易。

### 优化布局

在添加了图例、颜色和标注之后，图表可能会显得有点拥挤。一个好的最后步骤是调整布局：

```python
plt.tight_layout()
```

这可以确保标签、图例和标注不会被裁剪掉——在导出图表时尤其有用。

### 整合所有内容

这是我们自定义图表的最终、优化版本：

```python
import matplotlib.pyplot as plt

months = ['Jan', 'Feb', 'Mar', 'Apr', 'May']
temperature_ny = [30, 35, 45, 60, 70]
temperature_sf = [50, 55, 58, 62, 65]
colors = {
    'New York': '#1f77b4',
    'San Francisco': '#ff7f0e'
}

plt.plot(months, temperature_ny, label='New York', color=colors['New York'], marker='o')
plt.plot(months, temperature_sf, label='San Francisco', color=colors['San Francisco'], marker='s')
plt.title('Average Monthly Temperature')
plt.xlabel('Month')
plt.ylabel('Temperature (°F)')
plt.grid(True)

# Highlight the key moment
plt.annotate('NY warms up!',
             xy=('Apr', 60),
             xytext=('Mar', 65),
             arrowprops=dict(facecolor='black', arrowstyle='->'),
             fontsize=10)

# Add legend
plt.legend(loc='upper left')
plt.tight_layout()
plt.show()
```

你将得到一个简洁、信息丰富且视觉上引人入胜的图表，它易于解读，并且可以用于报告或讲述数据故事。

添加图例、颜色和标注等自定义功能不仅仅是为了让图表更美观。它关乎清晰度和沟通。一个深思熟虑的配色方案和一个恰到好处的标注可以帮助用户理解你的故事，而无需任何额外的解释。

即使在我自己的项目中，我也发现多花五分钟来优化图表会产生巨大的差异——尤其是在向非技术背景的利益相关者展示时。

接下来，我们将探讨如何使用 Pandas 快速生成可视化图表，这在探索性分析阶段可以真正节省时间。

## 5.3 使用 Pandas 进行快速数据可视化

当你深入项目的“数据整理”阶段时，很容易陷入清洗、转换和特征工程的细节中。但有时，理解数据集最快的方法就是直接“看到”它。这就是 Pandas 的用武之地——它不仅是一个强大的数据处理工具，也是一个出人意料有效的可视化工具。

你并不总是需要编写十行 Matplotlib 代码来生成一个有用的图表。事实上，Pandas 内置的方法使得可视化就像调用 `.plot()` 一样简单。无论你是进行数据合理性检查、探索性数据分析，还是快速比较变量，Pandas 都能用几行代码搞定。

### Pandas 绘图入门

让我们从一个简单的数据集开始，看看如何快速让它“活”起来。

```python
import pandas as pd
import matplotlib.pyplot as plt

# Sample data
data = {
    'Month': ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
    'New York': [30, 35, 45, 60, 70],
    'San Francisco': [50, 55, 58, 62, 65]
}

df = pd.DataFrame(data)
df.set_index('Month', inplace=True)
```

我们现在有了一个显示两个城市月平均温度的 DataFrame。我们无需设置一个完整的 Matplotlib 图形，只需简单地这样做：

```python
df.plot()
plt.title("Average Monthly Temperatures")
plt.ylabel("Temperature (°F)")
plt.grid(True)
plt.show()
```

就是这样！这一行 `.plot()` 会自动选择折线图，并为你放置好图例、坐标轴标签和颜色。

### 选择正确的图表类型

Pandas 的绘图功能构建在 Matplotlib 之上，因此你可以通过使用 `kind` 参数来指定你想要的图表类型。

让我们看一些例子。

#### 柱状图

```python
df.plot(kind='bar')
plt.title("Bar Chart of Monthly Temperatures")
plt.ylabel("Temperature (°F)")
plt.show()
```

非常适合并排比较数值，当你的类别有限且定义清晰（如月份或地区）时，柱状图非常有用。

#### 水平柱状图

```python
df.plot(kind='barh')
plt.title("Horizontal Bar Chart")
plt.show()
```

当你有很长的标签或很多类别时，水平柱状图可能更容易阅读。

#### 面积图

```python
df.plot(kind='area', alpha=0.5)
plt.title("Area Chart")
plt.ylabel("Temperature (°F)")
plt.show()
```

面积图在视觉上很引人注目，有助于展示数值如何随时间或类别堆叠，尤其是在跟踪累计数据时。

#### 饼图

Pandas 中的饼图仅适用于 Series，不适用于 DataFrame。因此，如果你想将五月份的温度可视化为饼图：

```python
df.loc['May'].plot(kind='pie', autopct='%1.1f%%', startangle=90)
plt.title("Temperature Distribution in May")
plt.ylabel("")  # Hide y-label for better look
plt.show()
```

只是要小心——如果使用不当，饼图有时可能会产生误导。

### 绘制单列数据

如果你只想可视化一个序列，你可以直接在它上面调用 `.plot()`：

```python
df['New York'].plot(kind='line', marker='o', color='green')
plt.title("New York Monthly Temperatures")
plt.ylabel("Temperature (°F)")
plt.grid(True)
plt.show()
```

当只探索一个变量的趋势时，这尤其方便。

### 自定义快速绘图

尽管 Pandas 抽象了大部分的 Matplotlib 设置，你仍然可以完全访问自定义功能：

```python
df.plot(figsize=(10, 5), linewidth=2, style='.-')
plt.title("Stylized Monthly Temperatures")
plt.xlabel("Month")
plt.ylabel("Temperature (°F)")
plt.legend(loc='upper left')
plt.tight_layout()
plt.show()
```

你可以传递像 `figsize`、`linewidth` 和 `style` 这样的参数，让你的图表看起来更精致。

### 真实用例：COVID-19 数据

让我们尝试一个稍微更实际的例子——可视化 COVID-19 病例趋势。

```python
url = 'https://raw.githubusercontent.com/datasets/covid-19/main/data/countries-aggregated.csv'
covid_df = pd.read_csv(url)

# Filter for a specific country
nigeria = covid_df[covid_df['Country'] == 'Nigeria']

# Convert date column
nigeria['Date'] = pd.to_datetime(nigeria['Date'])
nigeria.set_index('Date', inplace=True)

# Plot confirmed cases over time
nigeria['Confirmed'].plot(title="COVID-19 Confirmed Cases in Nigeria", figsize=(12, 6))
plt.xlabel("Date")
plt.ylabel("Number of Cases")
plt.grid(True)
plt.tight_layout()
plt.show()
```

这是数据管道中的一行绘图代码——快速、高效，并且在探索性分析中极其有用。

### 何时使用 Pandas 与 Matplotlib

需要明确的是，Pandas 并不是 Matplotlib 的替代品——它是一个捷径。在以下情况下使用 Pandas：

*   你正在进行快速 EDA（探索性数据分析）
*   你想通过可视化来检查数据的合理性




*   你正在 Jupyter 环境中工作，并希望快速迭代

在以下情况下，切换到完整的 Matplotlib（或 Seaborn）：

*   你需要创建复杂的可视化图表

*   你正在为生产环境、仪表板或演示文稿准备图表

*   你需要进行大量的样式设置、添加注释或创建多个子图

Pandas 让你几乎无需额外代码，就能轻松地从数据生成可视化图表。虽然这些快速绘制的图表并非总是适合直接展示，但它们非常适合用于发现趋势、理解分布或捕捉异常值。

即使在我自己的工作流程中，我也经常将 Pandas 绘图作为“第一眼”查看——我的“数据草稿本”，然后再使用 Matplotlib 或 Seaborn 制作更精美的图表。

在下一节中，我们将探讨如何将多个图表组合成面板，甚至创建超越我们目前所涵盖的静态图表的交互式可视化。

## 5.4 创建多面板和交互式图表

当你分析数据时，单个图表有时会显得局限——特别是当你处理多个变量、类别或时间序列时。你真正需要的是能够并排比较、跨维度查看模式，或以视觉方式叠加洞察的能力。这就是多面板和交互式图表的用武之地。

在本节中，我们将了解如何使用 Matplotlib 创建多面板可视化，以及如何利用 Plotly 实现交互性。无论你是在构建仪表板，还是试图理解原始数据，这些工具都将帮助你超越静态的、单一图表的洞察。

### 使用 Matplotlib 创建多面板图表：子图变得简单

多面板（或子图）布局允许你将多个图表放置在一个图形中，每个图表都有自己的坐标轴和内容。可以将其想象为构建一个图表网格，其中每个单元格都有有意义的内容要展示。

让我们从基础开始。

```python
import matplotlib.pyplot as plt
import numpy as np

# Sample data
x = np.linspace(0, 10, 100)
y1 = np.sin(x)
y2 = np.cos(x)
y3 = np.tan(x)
y4 = np.exp(-x)

# Create a 2x2 grid of subplots
fig, axs = plt.subplots(2, 2, figsize=(10, 6))

# Plot on each subplot
axs[0, 0].plot(x, y1, color='blue')
axs[0, 0].set_title("Sine Wave")
axs[0, 1].plot(x, y2, color='green')
axs[0, 1].set_title("Cosine Wave")
axs[1, 0].plot(x, y3, color='red')
axs[1, 0].set_title("Tangent Wave")
axs[1, 0].set_ylim(-10, 10)  # Limit y-axis for better view
axs[1, 1].plot(x, y4, color='purple')
axs[1, 1].set_title("Exponential Decay")

# Improve layout
fig.tight_layout()
plt.show()
```

你可以通过 `figsize`、`tight_layout` 和特定于坐标轴的方法来控制布局。这种设置非常适合仪表板、报告或以比较为重点的分析。

### 自定义子图

每个坐标轴（`axs[i, j]`）都像一个功能齐全的 Matplotlib 图表。你可以：

*   使用 `axs[i, j].grid(True)` 添加网格线

*   单独自定义刻度、标签和图例

*   甚至可以为了设计目的而留空一个面板或完全移除坐标轴线

是的，`fig.suptitle("My Multi-Panel Visualization")` 可以为整个布局提供一个标题。

### 使用子图绘制 Pandas DataFrame

如果你正在处理 DataFrame，并希望自动将列拆分为单独的图表，Pandas 使这变得非常方便。

```python
import pandas as pd

# Sample DataFrame
data = {
    'Product A': np.random.randint(20, 100, size=12),
    'Product B': np.random.randint(30, 90, size=12),
    'Product C': np.random.randint(10, 70, size=12)
}
months = pd.date_range('2023-01-01', periods=12, freq='M')
df = pd.DataFrame(data, index=months)

# Multi-panel line plots
df.plot(subplots=True, layout=(3, 1), figsize=(8, 8), title="Monthly Sales")
plt.tight_layout()
plt.show()
```

每一列都成为自己的子图，在这里垂直排列——但你也可以尝试 `(1, 3)` 进行水平布局，或者如果你有四列，可以使用 `(2, 2)`。

### 使用 Plotly 创建交互式图表

有时，静态图表是不够的，特别是当你与希望亲自探索数据的利益相关者分享结果时。为此，我们可以引入 Plotly，一个强大的交互式图表库。

首先，安装它（如果尚未安装）：

```bash
pip install plotly
```

以下是使用 Plotly 的 `make_subplots` 创建交互式多面板图表的方法。

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots

# Create subplot structure
fig = make_subplots(rows=2, cols=2, subplot_titles=("Sine", "Cosine", "Tangent", "Exponential"))

# Add traces (plots)
fig.add_trace(go.Scatter(x=x, y=y1, name="Sine"), row=1, col=1)
fig.add_trace(go.Scatter(x=x, y=y2, name="Cosine"), row=1, col=2)
fig.add_trace(go.Scatter(x=x, y=y3, name="Tangent"), row=2, col=1)
fig.add_trace(go.Scatter(x=x, y=y4, name="Exponential"), row=2, col=2)

# Update layout
fig.update_layout(height=600, width=800, title_text="Interactive Multi-Panel Chart")
fig.show()
```

图表渲染后，你可以放大、悬停查看数值、导出为 PNG 等——无需编写额外的代码来实现交互性。

### 实际应用技巧：跨团队比较 KPI 指标

假设你正在分析销售团队的绩效指标。多面板图表可以并排比较趋势，而交互式元素则允许你放大查看异常情况。

```python
team_data = {
    'Team A': np.random.randint(80, 150, size=12),
    'Team B': np.random.randint(90, 160, size=12),
    'Team C': np.random.randint(70, 140, size=12),
    'Team D': np.random.randint(85, 155, size=12)
}
df_teams = pd.DataFrame(team_data, index=months)

# Use Plotly for an interactive experience
fig = make_subplots(rows=2, cols=2, subplot_titles=df_teams.columns)
for i, team in enumerate(df_teams.columns):
    row = i // 2 + 1
    col = i % 2 + 1
    fig.add_trace(go.Scatter(x=df_teams.index, y=df_teams[team], name=team), row=row, col=col)

fig.update_layout(title="Monthly KPI Metrics by Team", height=600, width=900)
fig.show()
```

现在你有了一个简洁的交互式仪表板——无需在选项卡或数据集之间来回切换。

### 总结

多面板和交互式图表不仅视觉上吸引人——它们是进行高影响力数据叙事的必备工具。无论你是在验证趋势还是制作高管仪表板，这些技术都能让你优雅地扩展洞察。

就我个人而言，我通常从 Matplotlib 开始以控制布局，然后在需要交互性时转向 Plotly。这种切换很顺畅，并且每次当利益相关者问“我可以在这里筛选或放大吗？”时，它都会带来回报。

接下来，我们将转向更高级的可视化技术，并探索像 Seaborn 这样专注于统计叙事的库。准备好提升技能了吗？

# 第 6 章

## 使用 SEABORN 进行高级数据可视化

随着你对数据处理越来越熟练，你会开始注意到标准图表已经无法满足需求。你想要的可视化不仅能讲述故事，而且要以清晰、优雅且具有统计洞察力的方式呈现。这就是 Seaborn 的用武之地。Seaborn 建立在 Matplotlib 之上，使你能够用最少的代码创建美观、信息丰富的图表，尤其擅长统计图形。

在本章中，我们将探讨如何开始使用 Seaborn，深入了解其最强大的图表类型，甚至学习如何将其与其他库结合，以制作精美且专业的数据展示。

### 6.1 Seaborn 统计可视化简介

如果你之前使用过 Matplotlib，你可能知道虽然它功能强大，但有时感觉有点底层——特别是当你只是想让数据看起来体面，而不想编写几十行代码时。这就是 Seaborn 作为游戏规则改变者登场的地方。




Seaborn 构建于 Matplotlib 之上，并与 pandas DataFrame 完美集成。它的优势在于让统计可视化变得更简单、更美观。只需几行代码，你就能揭示数据中那些原本需要更长时间才能发现的模式、关系和趋势。

#### Seaborn 入门

在开始绘图之前，让我们确保已安装 Seaborn：

```bash
pip install seaborn
```

安装完成后，将其导入你的脚本或笔记本：

```python
import seaborn as sns
import matplotlib.pyplot as plt
```

我们还将使用一个内置数据集进行演示：

```python
# 加载一个示例数据集
tips = sns.load_dataset("tips")

# 快速查看前几行
print(tips.head())
```

`tips` 数据集是一个经典数据集——它包含了餐厅账单、小费、星期几、顾客性别等信息。它非常适合用于探索统计图表。

#### 创建你的第一个图表：散点图

假设你想看看总账单和小费金额之间是否存在关系。使用 Seaborn，只需一行代码就能实现：

```python
sns.scatterplot(x="total_bill", y="tip", data=tips)
plt.title("Tip vs Total Bill")
plt.xlabel("Total Bill ($)")
plt.ylabel("Tip ($)")
plt.show()
```

就这样，你得到了一个精美的散点图。它甚至自动添加了一点透明度和样式——无需费心调整标记大小或颜色。

#### 使用 Hue 添加类别

Seaborn 最棒的功能之一是它能轻松地将额外变量可视化。例如，你可能想知道性别如何影响小费行为。

```python
sns.scatterplot(x="total_bill", y="tip", hue="sex", data=tips)
plt.title("Tip vs Total Bill by Gender")
plt.show()
```

通过设置 `hue="sex"`，Seaborn 会自动为男性和女性顾客分配不同的颜色。这有助于你在不使图表混乱的情况下，从另一个维度探索数据。

#### 探索分类数据：条形图和计数图

统计可视化通常涉及比较组别或计数出现次数。Seaborn 通过条形图和计数图优雅地处理了这一点。

##### 条形图（按天计算的平均小费）

```python
sns.barplot(x="day", y="tip", data=tips)
plt.title("Average Tip by Day")
plt.show()
```

这展示了平均小费金额如何随星期几而变化。

##### 计数图（按天统计的顾客频率）

```python
sns.countplot(x="day", data=tips)
plt.title("Number of Customers by Day")
plt.show()
```

这对于理解数据集中哪些类别占主导地位非常有用。

#### 可视化分布

分布是统计分析的核心。无论你是想了解小费的分布情况，还是想判断它们是否呈正态分布，Seaborn 都能满足你的需求。

##### 带 KDE 的直方图

```python
sns.histplot(tips["tip"], kde=True)
plt.title("Distribution of Tip Amounts")
plt.xlabel("Tip")
plt.ylabel("Frequency")
plt.show()
```

`kde=True` 标志会叠加一个核密度估计——一条代表概率分布的平滑曲线。这是 Seaborn 最受欢迎的功能之一，因为它将清晰度与统计深度结合在了一起。

#### 用于展示分布和异常值的箱线图

当你需要按类别检查数据分布时，箱线图是你的得力助手。

```python
sns.boxplot(x="day", y="total_bill", data=tips)
plt.title("Total Bill Distribution by Day")
plt.show()
```

这有助于你一目了然地发现中位数、四分位距和潜在的异常值。

Seaborn 承担了统计绘图中的繁重工作。只需最少的配置，你就能获得简洁、富有洞察力的可视化图表，并与你的 pandas DataFrame 紧密集成。无论你是分析趋势、发现异常值还是比较分布，Seaborn 很可能都是你可视化工作流程中的首选工具。

在本节中，我们只是浅尝辄止。在接下来的章节中，我们将探索更高级的 Seaborn 图表，如热力图、配对图和分类可视化，这些图表将揭示数据中更深层次的见解。尝试在 Seaborn 图表中使用 `hue`、`style` 和 `size` 参数。你会惊讶于仅用几行代码就能讲述如此丰富的故事。

### 6.2 热力图、箱线图和配对图

有些数据洞察就隐藏在眼前——它们等待被发现，不是通过表格或原始数字，而是通过模式、分布和相关性。Seaborn 恰好为我们提供了合适的工具。在本节中，我们将探索热力图、箱线图和配对图，这三种强大的可视化类型可以帮助我们深入探索多变量数据集。

让我们继续使用 Seaborn 的内置数据集，以确保操作顺畅且可复现。

#### 准备工作：加载工具

在开始绘图之前，让我们加载必要的包和数据：

```python
import seaborn as sns
import matplotlib.pyplot as plt

# 设置美观的样式
sns.set(style="whitegrid")

# 加载著名的 'flights' 和 'tips' 数据集
flights = sns.load_dataset("flights")
tips = sns.load_dataset("tips")
```

#### 可视化关系：热力图

热力图是理解相关性或矩阵数据最直观、最强大的方式之一。它们使用颜色渐变来显示数值的大小，这使得一目了然地发现高值、低值和聚类变得更容易。

让我们使用 `flights` 数据集创建一个显示多年来每月乘客流量的热力图。

##### 分步操作：创建热力图

```python
# 透视数据，使月份为行，年份为列
pivot_flights = flights.pivot("month", "year", "passengers")

# 绘制热力图
plt.figure(figsize=(12, 6))
sns.heatmap(pivot_flights, annot=True, fmt="d", cmap="YlGnBu", linewidths=0.5)
plt.title("Monthly Airline Passengers (1949–1960)")
plt.ylabel("Month")
plt.xlabel("Year")
plt.show()
```

`annot=True` 标志会在每个单元格中添加确切的数值。结合 `cmap` 的颜色渐变，这使得夏季高峰和冬季低谷等模式跃然屏上。

#### 探索分布：箱线图

当你想要检查跨类别的分布、识别异常值或比较离散程度时，箱线图是完美的选择。可以将它们视为任何数值列的摘要可视化。

让我们探索 `tips` 数据集中不同日期的餐厅账单变化情况。

##### 分步操作：箱线图示例

```python
plt.figure(figsize=(8, 5))
sns.boxplot(x="day", y="total_bill", data=tips, palette="pastel")
plt.title("Distribution of Total Bill by Day")
plt.xlabel("Day of the Week")
plt.ylabel("Total Bill ($)")
plt.show()
```

这里的每个方框都讲述了一个完整的故事：中位数、四分位距，以及那些在须线之外的“点”？没错，它们是潜在的异常值。

现在，如果你想深入挖掘，比如同时按性别和日期进行比较，也可以这样做：

```python
plt.figure(figsize=(10, 6))
sns.boxplot(x="day", y="total_bill", hue="sex", data=tips, palette="coolwarm")
plt.title("Total Bill Distribution by Day and Gender")
plt.show()
```

这增加了另一层分析——男性和女性在周日的小费行为有差异吗？这个图表可以给我们一个快速的提示。

#### 多变量探索：配对图

配对图就像是可视化领域的瑞士军刀。它将每个数值变量与其他所有变量进行配对绘图，一次性为你提供散点图矩阵和直方图。

当你试图弄清楚哪些变量可能相关时，这些图表非常有用。

让我们用 `tips` 数据集来试试。

##### 分步操作：配对图示例

```python
sns.pairplot(tips, diag_kind="kde", hue="sex", palette="Set2")
plt.suptitle("Pair Plot of Tips Dataset", y=1.02)
plt.show()
```

在这里，每个散点图显示了两个变量之间的关系，而对角线上的直方图则揭示了分布情况。`hue` 参数按性别为数据着色，提供了更多的洞察。

如果你的数据集很大，你可以筛选列以减少杂乱：




python

```python
sns.pairplot(tips[["total_bill", "tip", "size"]], diag_kind="kde")

plt.show()
```

这很简单，但在探索性数据分析中却非常有效。

这三种可视化方式——热力图、箱线图和配对图——是你处理真实世界数据时的得力助手。它们不仅仅是为了让图表看起来美观（虽然它们确实做到了）；更重要的是，它们能让洞察从数据中跃然而出。

这里有一个快速的尝试思路：下次当你看到一个包含超过三个数值列的数据集时，快速运行一个配对图。你可能会发现一个之前未曾想到的相关性。

接下来，我们将深入探讨时间序列可视化技术，探索数据如何随时间演变，以及如何让这个故事在视觉上清晰呈现。

### 6.3 时间序列可视化技术

时间序列数据无处不在——无论你是在追踪股票的表现、记录每日的温度，还是统计商店的日销售额。但仅仅因为我们拥有随时间变化的数据，并不意味着趋势和模式会立即显而易见。时间序列可视化让我们能够更深入地挖掘，并更轻松地发现那些洞察。在本节中，我们将探索如何通过可视化让时间序列数据变得生动，并了解 `Seaborn` 和 `Matplotlib` 如何帮助你实现这一点。

#### 理解时间序列数据

在开始之前，理解时间序列数据的本质至关重要。它是在特定时间间隔内收集或记录的一系列数据点，通常按时间顺序排列。时间序列数据往往表现出趋势、季节性模式，有时还有周期性。例如，股票价格、天气数据和网站流量都是时间序列数据的例子。

#### 准备工作

让我们使用一个包含每日股票价格的数据集。我们将使用 `yfinance` 库来获取一家公司在一段时间内的股票价格数据。如果你还没有安装，可以通过 `pip` 进行安装：

bash

```bash
pip install yfinance
```

安装完成后，让我们加载股票数据并为可视化做准备。

python

```python
import yfinance as yf

import pandas as pd

import matplotlib.pyplot as plt

import seaborn as sns

# 下载股票数据（例如，苹果公司从 2010 年 1 月 1 日至今的数据）

stock_data = yf.download("AAPL", start="2010-01-01", end="2023-01-01")

# 查看前几行数据

stock_data.head()
```

这将给我们一个包含 `Open`、`High`、`Low`、`Close`、`Adj Close` 和 `Volume` 等列的数据框。我们将首先关注 `Close`（收盘价）。

#### 基础折线图：追踪趋势

可视化时间序列数据最基础也最简单的方法是使用折线图。折线图非常适合展示随时间变化的趋势，因为它们将数据点连接成一个连续的序列，使得上升或下降的趋势一目了然。

##### 分步操作：绘制随时间变化的股票价格

python

```python
plt.figure(figsize=(12, 6))

plt.plot(stock_data.index, stock_data['Close'], label='Apple Close Price', color='blue', linewidth=2)

plt.title("Apple Stock Price (2010–2023)", fontsize=16)

plt.xlabel("Date")

plt.ylabel("Price in USD")

plt.legend(loc='upper left')

plt.grid(True)

plt.show()
```

在这个图中，x 轴代表时间（日期），y 轴代表股票价格。这条线连接了每天的收盘价，帮助我们可视化股票随时间的表现。

#### 添加移动平均线：平滑数据

股票价格通常每天都有很多波动。这可能会使我们更难发现潜在的趋势。一种平滑噪声、更好理解长期趋势的方法是添加移动平均线。

##### 分步操作：绘制移动平均线

让我们计算一个 20 日移动平均线，并将其叠加在折线图上。

python

```python
# 计算 20 日移动平均线

stock_data['20_MA'] = stock_data['Close'].rolling(window=20).mean()

plt.figure(figsize=(12, 6))

plt.plot(stock_data.index, stock_data['Close'], label='Apple Close Price', color='blue', linewidth=1)

plt.plot(stock_data.index, stock_data['20_MA'], label='20-Day Moving Average', color='red', linewidth=2)

plt.title("Apple Stock Price with 20-Day Moving Average", fontsize=16)

plt.xlabel("Date")

plt.ylabel("Price in USD")

plt.legend(loc='upper left')

plt.grid(True)

plt.show()
```

注意红色的线（移动平均线）是如何平滑每日波动的。这在试图理解总体趋势时非常有帮助。

#### 可视化季节性模式：年度趋势

时间序列可视化所能揭示的最有价值的信息之一就是季节性——在特定时间段内重复出现的模式或趋势。可视化季节性的一个常用方法是绘制逐年对比图。

##### 分步操作：年度对比

让我们按年份对股票数据进行分组并可视化。

python

```python
# 从日期时间索引中提取年份

stock_data['Year'] = stock_data.index.year

# 按年份分组并绘制每年的平均收盘价

yearly_avg = stock_data.groupby('Year')['Close'].mean()

plt.figure(figsize=(10, 6))

yearly_avg.plot(kind='bar', color='teal')

plt.title("Average Apple Stock Price Per Year", fontsize=16)

plt.xlabel("Year")

plt.ylabel("Average Price in USD")

plt.grid(True)

plt.show()
```

这里的柱状图有助于快速评估股票价格逐年如何演变，揭示趋势和模式。

#### 处理时间间隔和缺失数据

在现实世界的数据中，尤其是在时间序列中，经常会遇到缺失数据或时间序列中的间隔。例如，股市在周末或节假日休市时，价格数据可能会缺失。在绘图时，`Seaborn` 和 `Matplotlib` 会优雅地处理这些间隔，但你可能仍然希望填充或插值缺失的数据点以保持连续性。

以下是如何用前一天的值填充缺失数据（这称为前向填充）。

python

```python
# 前向填充缺失数据

stock_data['Close'] = stock_data['Close'].fillna(method='ffill')

# 绘制填充后的数据

plt.figure(figsize=(12, 6))

plt.plot(stock_data.index, stock_data['Close'], label='Apple Close Price', color='blue', linewidth=2)

plt.title("Apple Stock Price with Forward Fill (Missing Data Handled)", fontsize=16)

plt.xlabel("Date")

plt.ylabel("Price in USD")

plt.legend(loc='upper left')

plt.grid(True)

plt.show()
```

#### 实现交互性：使用 Plotly 进行时间序列分析

虽然静态图表适用于许多场景，但有时拥有交互式图表会非常方便。像 `Plotly` 这样的工具可以成为交互式探索时间序列数据的利器，允许你缩放、悬停并探索特定的数据点。

这里有一个快速示例，展示如何实现：

python

```python
import plotly.express as px

# 使用 Plotly 创建交互式折线图

fig = px.line(stock_data, x=stock_data.index, y='Close', title="Interactive Apple Stock Price")

fig.show()
```

`Plotly` 的交互性让你可以悬停在数据点上、放大到特定时间段，甚至导出图表。当你需要探索大型数据集或让演示文稿更具吸引力时，它尤其有用。

时间序列可视化对于揭示数据随时间变化的模式、趋势和异常至关重要。无论你处理的是股票价格、天气数据还是销售数字，这些技术都将帮助你理解正在发生的事情，并做出数据驱动的决策。

我们已经涵盖了：

*   用于追踪趋势的折线图。

*   用于平滑波动的移动平均线。

*   用于揭示季节性模式的年度对比。

*   处理缺失数据并使图表更稳健。

*   用于更深入探索的交互式图表。

时间序列数据可以讲述一个故事，但如何将其可视化以揭示你所寻求的洞察，则取决于你。在下一节中，我们将讨论如何组合多个库来进一步提升你的数据呈现效果。

### 6.4 组合多个库以实现有效的数据呈现





谈到数据可视化，每个库都有其优势，在许多情况下，将它们结合起来可以产生更强大、更通用的解决方案。无论您是寻求高级自定义、交互性，还是更丰富的展示方式，利用 `Matplotlib`、`Seaborn`、`Plotly` 和 `Pandas` 等库的最佳功能，都能帮助您以引人入胜且富有洞察力的方式呈现数据。

在本节中，我们将探讨如何结合这些库，将您的可视化提升到新的水平，在可定制性、交互性和清晰度之间取得平衡。

#### 为什么要结合库？

每个可视化库的设计都有其特定的目标：

*   `Matplotlib` 非常适合对图表进行底层、细致的控制。它是 `Seaborn` 和 `Plotly` 等其他库构建的基础。

*   `Seaborn` 通过更美观的默认样式和更简洁的统计绘图语法，增强了 `Matplotlib`。

*   `Plotly` 擅长创建交互式图表，非常适合演示文稿或仪表板。

*   `Pandas` 可以用最少的代码快速生成可视化，并与 `Matplotlib` 和 `Seaborn` 无缝集成。

通过结合这些库，您可以实现精细控制、精美的统计可视化和交互式探索的融合。

#### 结合库的分步指南

让我们假设我们有一个包含一年内每日温度和降雨量数据的数据集。我们将演示如何：

1.  使用 `Pandas` 快速可视化数据。

2.  结合 `Seaborn` 获取统计洞察。

3.  使用 `Plotly` 添加交互性，以进行更动态的探索。

我们将为此示例创建一个数据集：

```python
import pandas as pd
import numpy as np

# Create a sample dataframe
np.random.seed(42)
dates = pd.date_range('2023-01-01', periods=365, freq='D')
temperatures = np.random.normal(15, 5, 365)  # Average temperature with some noise
rainfall = np.random.normal(50, 10, 365)  # Average rainfall with some noise

data = pd.DataFrame({
    'Date': dates,
    'Temperature': temperatures,
    'Rainfall': rainfall
})
data.set_index('Date', inplace=True)
data.head()
```

这为我们提供了一个简单的每日温度和降雨量数据集，我们将使用 `Matplotlib`、`Seaborn` 和 `Plotly` 来可视化和结合它。

##### 1. 使用 Pandas 进行快速可视化

`Pandas` 允许用最少的代码快速绘图，尤其是在您只是想初步了解数据时。让我们首先将温度和降雨量可视化为折线图。

```python
import matplotlib.pyplot as plt

# Quick line plot of both temperature and rainfall
data.plot(figsize=(12, 6), title="Daily Temperature and Rainfall")
plt.xlabel("Date")
plt.ylabel("Value")
plt.grid(True)
plt.show()
```

在这里，`Pandas` 承担了主要工作。`data.plot()` 方法自动处理绘制全年 `Temperature` 和 `Rainfall` 的过程。

##### 2. 使用 Seaborn 添加统计洞察

虽然 `Pandas` 让我们快速查看数据，但 `Seaborn` 在添加统计背景和改善可视化美观度方面表现出色。我们可以使用 `Seaborn` 创建相关性热力图和配对图，以探索数据中不同变量之间的关系。

###### 分步指南：相关性热力图

相关性热力图可以帮助我们可视化温度和降雨量之间的关系。在深入分析之前，查看相关性通常很有帮助。

```python
import seaborn as sns

# Calculate correlation matrix
corr_matrix = data.corr()

# Create a heatmap
plt.figure(figsize=(6, 4))
sns.heatmap(corr_matrix, annot=True, cmap="coolwarm", fmt=".2f", linewidths=1)
plt.title("Correlation Heatmap of Temperature and Rainfall")
plt.show()
```

在热力图中，相关系数越接近 1 或 -1，两个变量之间的关系就越强。这种类型的可视化对于快速洞察不同变量如何相互作用非常有用。

###### 分步指南：配对图

当您想检查变量之间所有成对关系时，配对图非常有用。在我们的例子中，我们只有两个变量：`Temperature` 和 `Rainfall`。这将显示每个变量的分布以及它们的联合关系。

```python
# Seaborn pairplot
sns.pairplot(data, diag_kind="kde", plot_kws={'alpha': 0.7})
plt.suptitle("Pair Plot of Temperature and Rainfall", y=1.02)
plt.show()
```

配对图显示了每个变量的分布（在对角线上）以及它们在散点图（非对角线）中如何相互关联。它非常适合发现趋势和异常值。

##### 3. 使用 Plotly 添加交互性

现在，让我们通过使可视化具有交互性，将其提升到一个新的水平。这正是 `Plotly` 的优势所在，它允许用户放大、悬停在数据点上并与图表进行交互。

###### 分步指南：使用 Plotly 创建交互式折线图

`Plotly` 允许轻松实现交互性。以下是如何创建交互式折线图来探索温度和降雨量数据：

```python
import plotly.express as px

# Create an interactive plot with Plotly
fig = px.line(data, x=data.index, y=['Temperature', 'Rainfall'],
              title="Interactive Temperature and Rainfall Plot",
              labels={'value': 'Value', 'Date': 'Date'})
fig.show()
```

使用 `Plotly`，我们添加了交互性。您可以将鼠标悬停在任何点上以查看确切值，放大到特定时间段，甚至可以导出图表以与他人分享。

##### 4. 在单个可视化中组合多个图表

有时，仅仅比较一组可视化是不够的。假设我们想在一个图表中可视化温度、降雨量和温度的滚动平均值。以下是我们如何有效地结合不同的库：

```python
# Calculate rolling average for temperature
data['Rolling Avg Temp'] = data['Temperature'].rolling(window=7).mean()

# Create a combined plot with Matplotlib for the static chart
plt.figure(figsize=(12, 6))

# Plot temperature, rainfall, and rolling average on the same chart
plt.plot(data.index, data['Temperature'], label='Temperature', color='blue', alpha=0.7)
plt.plot(data.index, data['Rolling Avg Temp'], label='7-Day Rolling Average (Temperature)', color='red', linestyle='--', linewidth=2)
plt.bar(data.index, data['Rainfall'], label='Rainfall', color='green', alpha=0.3, width=1)

plt.title("Temperature and Rainfall with Rolling Average")
plt.xlabel("Date")
plt.ylabel("Value")
plt.legend(loc='upper left')
plt.grid(True)
plt.show()
```

在这个例子中，我们在一个图表中结合了折线图和条形图。我们使用 `Matplotlib` 对图表进行更细致的控制，并使用 `Pandas` 计算滚动平均值。折线图（温度和滚动平均值）和条形图（降雨量）的结合，完整地展示了温度和降雨量之间的相互作用。

#### 结论：为什么结合库有效

至此，您应该已经看到，结合 `Matplotlib`、`Seaborn`、`Plotly` 和 `Pandas` 等库如何能为数据展示开辟一个全新的可能性世界：

*   `Pandas` 在您需要快速可视化数据时，提供快速简便的绘图。

*   `Seaborn` 提供增强的统计可视化和精美的外观。

*   `Plotly` 添加了交互性，使其成为 Web 应用程序和仪表板的理想选择。

*   `Matplotlib` 让您能够根据自定义需求微调可视化的每一个细节。

在实际场景中，结合这些工具可以节省您的时间并提供更深入的洞察。无论您需要简单、清晰的静态图表，还是复杂、交互式的可视化，利用每个库的优势都能帮助您有效地传达您的发现。

现在，掌握了这些技能，您已经准备好不仅制作美观，而且交互性强、富有洞察力的可视化。继续尝试和结合工具，为您的数据找到合适的组合。

# 第 7 章




## 探索性数据分析（EDA）实战

探索性数据分析（EDA）是任何数据科学项目的第一步。它就像深入挖掘你的数据集，以揭示其中的模式、趋势、异常值和相关性。EDA 帮助你理解正在处理的数据，并指导后续的分析。在本章中，我们将探讨关键的 EDA 技术，以及如何使用`Pandas`和`Seaborn`在实践中应用它们。

### 7.1 识别趋势、异常值和模式

理解你的数据就像认识一个新朋友——在花时间相处之前，你无法完全信任它。你想观察它的行为方式，它何时表现异常，以及什么会影响它的情绪。用数据术语来说，这意味着识别趋势、异常值和模式——这些都是探索性数据分析（EDA）的关键部分。这些洞察为后续的一切工作奠定了基础，从数据清洗到建模。

在本节中，我们将探讨如何使用`Pandas`、`Matplotlib`和`Seaborn`来发现这三个关键要素。你将看到可视化如何使这个过程变得直观，以及简单的 Python 代码如何揭示关于你数据集的深层真相。

#### 趋势：把握全局

趋势告诉我们一个变量随时间如何变化。无论是产品销量的逐步增长、网站流量的季节性变化，还是用户参与度的长期转变，趋势都是窥探数据故事的一扇窗口。

让我们使用一个显示月度网站访问量的简单数据集。

```python
import pandas as pd
import matplotlib.pyplot as plt

# Simulated web traffic data
data = {
    'Month': pd.date_range(start='2023-01', periods=12, freq='M'),
    'Visitors': [1200, 1350, 1500, 1600, 1700, 2500, 3000, 2800, 2600, 2200, 2000, 2100]
}
df = pd.DataFrame(data)

# Plotting the trend
plt.figure(figsize=(10, 5))
plt.plot(df['Month'], df['Visitors'], marker='o', linestyle='-', color='blue')
plt.title('Monthly Website Visitors (2023)')
plt.xlabel('Month')
plt.ylabel('Number of Visitors')
plt.grid(True)
plt.tight_layout()
plt.show()
```

从这个折线图中，我们可以立即发现一个趋势：从一月到七月稳步增长，然后在年底略有下降。这可能暗示了季节性、产品周期或用户疲劳——无论情况如何，它都告诉了我们哪里需要深入挖掘。

#### 异常值：人群中的异类

异常值是那些格格不入的值。它们可能是错误，也可能是重要的边缘情况。无论如何，它们都值得关注。

让我们扩展之前的数据集，在七月添加一个异常高的访问量——也许是机器人攻击或病毒式营销活动？

```python
df.loc[6, 'Visitors'] = 6000  # Overwrite July with an outlier

# Boxplot to identify outliers
import seaborn as sns
plt.figure(figsize=(8, 4))
sns.boxplot(x=df['Visitors'], color='orange')
plt.title('Boxplot of Monthly Visitors')
plt.xlabel('Visitors')
plt.show()
```

箱线图清楚地表明：七月的访问量是一个异常值。是保留还是丢弃它，取决于具体情况。如果这次激增是由一次性活动引起的，它可能对营销洞察有用，但对预测则不然。

单个异常值可能会扭曲均值、标准差，甚至影响模型的性能。在采取行动之前，务必调查异常值背后的“原因”。

#### 模式：表面之下的关系

趋势关注单个变量随时间的变化，而模式则揭示变量之间的关系。这些关系可以是线性的、非线性的，甚至隐藏在多个维度之后。

假设我们想检查广告支出与网站流量之间是否存在联系：

```python
# Simulated ad spend data
df['Ad_Spend'] = [500, 600, 650, 700, 750, 800, 1000, 950, 900, 850, 800, 780]

# Scatter plot to see the relationship
plt.figure(figsize=(8, 5))
sns.scatterplot(x='Ad_Spend', y='Visitors', data=df, color='green')
plt.title('Ad Spend vs. Website Visitors')
plt.xlabel('Ad Spend (USD)')
plt.ylabel('Website Visitors')
plt.grid(True)
plt.show()
```

这个散点图显示了一种松散的相关性：支出增加通常意味着流量增加，但存在一些收益递减。这种模式可以为预算规划提供信息，或促使我们深入研究哪些活动是有效的。

为了获得更量化的视角，可以使用相关性分析：

```python
# Correlation coefficient
correlation = df[['Ad_Spend', 'Visitors']].corr()
print(correlation)
```

接近 1 的值表示强正相关，接近-1 表示强负相关，接近 0 则表示没有明确关系。模式也可能是非线性的或有条件的——可视化通常比原始数字更能说明问题。

### 综合运用

你并不总是需要复杂的模型来发现洞察。有时，一个精心制作的图表或一个描述性统计量就能为关键的业务问题提供答案。趋势展示事物如何演变，异常值需要解释，而模式则暗示了因果关系。

最后一点建议：在视觉探索数据之前，抵制住过度处理数据的冲动。原始模式往往包含最真实的真相。在求助于机器学习之前，让数据自己说话——通常，它会低语出你需要的洞察。

接下来，我们将进入特征工程，开始为更深入的分析塑造数据。

### 7.2 特征工程以获得更好的洞察

特征工程是数据科学发挥创造力的地方。它是将原始数据转化为有意义特征的过程，这些特征有助于模型更好地运行，并使分析更具洞察力。可以把它想象成雕塑——你不是在改变材料本身，而是在将其塑造成更有用的东西。

在本节中，我们将使用`Pandas`和`NumPy`介绍现实世界中的特征工程技术。你将学习如何通过创建新列、转换格式和编码模式，从现有数据中提取更多价值，这些模式起初可能并不明显。

#### 理解“好特征”的力量

让我们从一个例子开始。假设你正在处理一个来自电商平台的客户交易数据集：

```python
import pandas as pd

data = {
    'CustomerID': [101, 102, 103, 104],
    'PurchaseAmount': [250, 120, 500, 90],
    'SignupDate': ['2023-01-15', '2023-03-22', '2022-12-30', '2023-01-10'],
    'LastPurchaseDate': ['2023-07-01', '2023-06-15', '2023-06-28', '2023-06-01']
}
df = pd.DataFrame(data)
df['SignupDate'] = pd.to_datetime(df['SignupDate'])
df['LastPurchaseDate'] = pd.to_datetime(df['LastPurchaseDate'])
```

表面上看，这很干净。但我们可以提取更多信息。例如，我们不仅要看原始日期，还要推导出客户忠诚度、最近购买时间和购买频率。

#### 创建“客户任期”和“最近购买时间”

首先，让我们计算每个客户与公司合作的时间长度以及他们最近一次购买的时间。

```python
from datetime import datetime

today = pd.to_datetime('2023-07-15')

# Customer tenure in days
df['TenureDays'] = (today - df['SignupDate']).dt.days

# Recency in days
df['DaysSinceLastPurchase'] = (today - df['LastPurchaseDate']).dt.days

print(df[['CustomerID', 'TenureDays', 'DaysSinceLastPurchase']])
```

这两个特征能说明很多问题。你现在知道每个客户存在了多久，以及他们最近一次参与是什么时候。这对于客户细分或流失预测来说是宝贵的信息。

#### 分箱以简化和制定策略

有时，你想将连续数据简化为类别。假设我们想根据客户的通常消费水平对他们进行标记。

```python
def categorize_spend(amount):
    if amount > 400:
        return 'High'
    elif amount >= 150:
        return 'Medium'
    else:
        return 'Low'

df['SpenderType'] = df['PurchaseAmount'].apply(categorize_spend)
print(df[['CustomerID', 'PurchaseAmount', 'SpenderType']])
```

这种分类使得创建仪表板、运行聚合或训练分类模型变得更加容易。



##### 提取日期部分以分析季节性趋势

你也可以提取日期的部分信息来揭示季节性规律。例如，客户行为是否会因月份或星期几而变化？

```python
df['SignupMonth'] = df['SignupDate'].dt.month
df['SignupDayOfWeek'] = df['SignupDate'].dt.day_name()
print(df[['CustomerID', 'SignupMonth', 'SignupDayOfWeek']])
```

突然间，你的日期列变得更有价值了。你可能会发现，周末注册的客户与工作日用户的行为有所不同——这是仅查看原始时间戳无法捕捉到的。

##### 创建布尔标志和比率

另一种巧妙的特征类型是标志。这些二进制列在你的模型中充当简单的开关。

例如，高消费客户是否也是近期购买者？

```python
df['IsRecent'] = df['DaysSinceLastPurchase'] < 30
df['IsHighSpender'] = df['PurchaseAmount'] > 400
print(df[['CustomerID', 'IsRecent', 'IsHighSpender']])
```

你也可以创建比率，这有助于归一化数值。如果你有总购买次数，就可以轻松计算出平均购买规模。

##### 运用领域知识（在最重要的地方）

特征工程在与专业知识结合时才能真正大放异彩。营销分析师可能知道，过去 90 天的购买频率能预测未来的购买行为，而金融分析师则可能从历史回报中构建波动性指标。

不要低估这些背景信息的价值。模型喜欢好的特征，但这些特征并非凭空而来。它们来自那些了解数据及其背后故事的人。

特征工程不仅仅是一个技术过程，它是用数字讲故事。每一个新特征都增加了一层理解，揭示了原始数据隐藏的细微差别。无论你是在构建预测模型还是进行一次性分析，经过工程化的特征往往成为整个过程的亮点。

接下来，我们将深入探讨相关性和统计摘要，你将学习如何评估哪些特征在发挥作用，以及它们之间如何相互关联。

### 7.3 相关性与统计摘要

理解数据不仅仅是观察它，更是要解读行与行之间的信息。统计摘要和相关性分析就像是数据科学家的 X 光视觉。它们帮助你揭示变量之间的关系，识别关键驱动因素，并精确定位哪些特征真正重要。

在本指南中，我们将探索如何生成有意义的统计摘要，并使用相关性来揭示特征之间的关系。在此过程中，我们将使用清晰的示例和简单的 pandas 技巧，这些技巧足够强大，可用于任何实际项目。

#### 探索数据的形态与感觉

在深入探讨相关性之前，先从了解数据集的整体结构开始。让我们使用一个产品销售的示例数据集：

```python
import pandas as pd

# Sample dataset
data = {
    'Product': ['A', 'B', 'C', 'D', 'E'],
    'Price': [100, 150, 200, 130, 170],
    'UnitsSold': [500, 400, 300, 450, 390],
    'Rating': [4.5, 4.0, 3.8, 4.2, 4.1],
    'DiscountPercent': [5, 10, 15, 7, 12]
}
df = pd.DataFrame(data)
```

要快速概览，可以使用`describe()`方法。这会给你提供均值、标准差、最小值、最大值和百分位数等统计数据。

```python
print(df.describe())
```

输出将显示，例如，平均产品价格约为 150，而`UnitsSold`的范围在 300 到 500 之间。这不仅仅是琐碎信息，它让你立即洞察数据的规模和分布。

如果你想快速查看数据的分类方面：

```python
print(df.describe(include='object'))
```

这会告诉你关于唯一值、主要类别和频率的信息。

##### 寻找关系：相关性分析

相关性告诉你两个数值列的变化有多紧密。高度正相关（接近 1）意味着它们一起上升。负相关（接近-1）意味着一个上升时，另一个下降。

让我们看看`Price`、`UnitsSold`、`Rating`和`DiscountPercent`之间的相关性：

```python
correlation_matrix = df.corr(numeric_only=True)
print(correlation_matrix)
```

你可能会发现，例如，`Price`和`UnitsSold`呈负相关——这并不奇怪，因为更高的价格可能导致销售数量减少。`DiscountPercent`可能与`UnitsSold`呈正相关，表明折扣能促进销售。

为了可视化这一点：

```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm', linewidths=0.5)
plt.title('Correlation Matrix')
plt.show()
```

这个热力图是探索性数据分析中最强大的工具之一。你会立即发现哪些特征一起变化，哪些则不然。

##### 聚焦关键关系

有时，完整的相关性矩阵信息量过大。如果你特别关注价格如何影响其他指标：

```python
print(df.corr(numeric_only=True)['Price'].sort_values(ascending=False))
```

这为你提供了一个专注于单个特征相关性的视图。这是隔离你所关心的关系的好方法——也许是为了特征选择，也许只是为了理解行为。

##### 用标准差理解变异性

并非所有特征都具有相同的变化水平。标准差为 50 的列与标准差为 2 的列行为非常不同。当你查看`describe()`输出时，请密切关注`std`（标准差）值。

如果你手动比较各列：

```python
print(df.std(numeric_only=True))
```

高变异性可能表明不一致或潜在的异常值。低变异性可能意味着该特征在建模中帮助不大。

##### 用 Z 分数识别异常值

异常值会扭曲相关性和平均值。如果你正在为更深入的建模或异常检测做准备，可以计算 Z 分数来标记远离均值的值：

```python
from scipy.stats import zscore

df['UnitsSold_zscore'] = zscore(df['UnitsSold'])

# View rows where z-score is more than 2 standard deviations from the mean
outliers = df[df['UnitsSold_zscore'].abs() > 2]
print(outliers)
```

这有助于你捕捉那些边缘情况——也许是一次促销活动，或者是一个失败的产品。

相关性和统计摘要虽然不那么引人注目，但它们是基础。它们帮助你建立对数据的直觉，确认或挑战假设，并发现故事隐藏的地方。在现实世界的数据科学中，这些技术通常是将杂乱的表格转化为可操作见解的关键。

接下来，我们将探讨如何自动化你的探索性数据分析工作流程，这样你就可以快速将我们在这里所做的应用到任何数据集，而无需每次都重新发明轮子。

### 7.4 使用 Pandas 和 Seaborn 自动化 EDA

探索性数据分析（EDA）是那种前几次做时令人兴奋的事情。你可以揭开数据中隐藏的故事，发现模式，识别异常值，并开始做出预测。但当你做了十几次 EDA 后，可能会感觉似曾相识——相同的图表，相同的摘要，只是数据集不同。

这就是自动化介入的地方。

自动化你的 EDA 工作流程并不意味着跳过分析，而是构建一种可重复、一致且更快的方式来理解数据。借助`Pandas`和`Seaborn`等工具，你可以创建一个简单但强大的 EDA 流程，帮助你快速上手任何数据集。

让我们以清晰、分步的方式深入探讨如何做到这一点。

#### 步骤 1：加载数据

首先，获取你的数据。在这个例子中，我们将使用一个零售销售数据集。

```python
import pandas as pd

# Load dataset
df = pd.read_csv('https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv')
df.head()
```

`tips`数据集非常适合练习。它很简单，但有足够的多样性来探索趋势、分布和关系。

#### 步骤 2：生成快速摘要



此函数将最实用的统计摘要整合到一处。

```python
def data_summary(df):
    print("Shape:", df.shape)
    print("\nData Types:\n", df.dtypes)
    print("\nMissing Values:\n", df.isnull().sum())
    print("\nBasic Statistics:\n", df.describe(include='all'))

data_summary(df)
```

这能让你全面了解数据概况：包含多少行、特征类型、缺失值位置以及各列的分布情况。

#### 步骤 3：自动可视化分布

了解数据概况后，接下来我们自动化绘制数值分布图。

```python
import seaborn as sns
import matplotlib.pyplot as plt

def plot_distributions(df):
    numeric_cols = df.select_dtypes(include='number').columns
    for col in numeric_cols:
        plt.figure(figsize=(6, 4))
        sns.histplot(df[col], kde=True, color='skyblue')
        plt.title(f'Distribution of {col}')
        plt.show()

plot_distributions(df)
```

通过此方法，你可以即时检查特征是否存在偏态分布，或数据中是否存在异常缺口。

#### 步骤 4：一行代码生成相关性热力图

相关性矩阵有助于揭示变量间的紧密关联——这通常是特征选择的首要步骤。

```python
def plot_correlation(df):
    corr = df.corr(numeric_only=True)
    plt.figure(figsize=(8, 6))
    sns.heatmap(corr, annot=True, cmap='coolwarm', linewidths=0.5)
    plt.title('Correlation Matrix')
    plt.show()

plot_correlation(df)
```

这是我个人最喜爱的功能。它免去了每次启动新项目时手动检查变量配对关系的繁琐。

#### 步骤 5：分类变量与数值分析的自动箱线图

想观察数值变量在不同类别中的变化规律？在处理客户分群、产品类型或用户行为数据时，此方法堪称利器。

```python
def boxplot_by_category(df):
    numeric_cols = df.select_dtypes(include='number').columns
    categorical_cols = df.select_dtypes(include='object').columns
    for cat in categorical_cols:
        for num in numeric_cols:
            plt.figure(figsize=(7, 5))
            sns.boxplot(x=df[cat], y=df[num], palette='pastel')
            plt.title(f'{num} by {cat}')
            plt.xticks(rotation=45)
            plt.tight_layout()
            plt.show()

boxplot_by_category(df)
```

虽然可能生成大量图表，建议选择性使用，但这是快速发现组内趋势与异常值的有效途径。

#### 步骤 6：自动化配对图深度探索

当需要同时探索多个数值列时，配对图是绝佳工具。它能展示变量间的散点图关系，并在对角线呈现分布情况。

```python
def plot_pairwise(df):
    sns.pairplot(df.select_dtypes(include='number'))
    plt.suptitle('Pairwise Plots of Numeric Features', y=1.02)
    plt.show()

plot_pairwise(df)
```

这相当于特征关联的“鸟瞰图”，还能直观呈现聚类、异常值及多重共线性问题。

#### 可选：整合为单一函数

若需频繁处理新数据集，可将所有步骤封装为可复用函数。

```python
def automate_eda(df):
    data_summary(df)
    plot_distributions(df)
    plot_correlation(df)
    boxplot_by_category(df)
    plot_pairwise(df)

# 对 tips 数据集执行完整 EDA 分析
automate_eda(df)
```

这种方法不仅提升效率，更保证了分析的一致性。无论面对何种数据集，都能系统性地完成缺失值检查、分布分析和相关性可视化。

#### 总结思考

使用 Pandas 和 Seaborn 自动化 EDA 流程，并不会取代你的分析思维——而是让你从重复劳动中解放，更专注于结果解读。建立自己的 EDA 工具箱后，你会发现新项目启动将变得更流畅、更高效、更有趣。

# 第八章：真实案例研究

至此，你已通过 Pandas、NumPy、Matplotlib 和 Seaborn 掌握了数据处理、可视化与探索性分析的坚实基础。但坦白说，真正的学习价值在于解决实际问题——这正是本章的核心。

我们将深入四个实战案例。这些不是教科书习题，而是基于真实场景的数据挑战。你将看到所学工具如何协同解决实际问题：从分析金融趋势、客户分群、社交媒体数据探索，到处理网络爬取数据。

## 8.1 金融数据分析

金融数据分析是数据科学最具威力的应用场景之一。无论你任职于金融科技初创公司、协助传统银行实现洞察现代化，还是自主探索市场，掌握金融时间序列分析技能都至关重要。幸运的是，Pandas、Matplotlib 和开放数据 API 等工具让入门变得前所未有的简单。

本节将探索如何获取历史股票数据、清洗准备数据、执行基础技术分析（如计算移动平均线和收益率），并可视化关键趋势。目标不仅是生成图表，更是提取能辅助投资决策、发现市场趋势或理解波动模式的洞察。

### 获取金融数据

首先使用`yfinance`包获取历史股票数据，该工具可轻松从雅虎财经拉取数据。

```bash
pip install yfinance
```

假设我们要分析苹果公司（`AAPL`）股票，获取一年期日线数据。

```python
import yfinance as yf
import pandas as pd

# 下载苹果股票数据
aapl = yf.download('AAPL', start='2022-01-01', end='2023-01-01')
aapl.head()
```

你将获得包含`Open`、`High`、`Low`、`Close`、`Adj Close`和`Volume`等列的 DataFrame。金融分析师通常关注`Close`或`Adj Close`价格，因为它们反映交易日收盘时的市场共识，并经过拆股和分红调整。

### 计算移动平均线

移动平均线有助于平滑短期波动并凸显长期趋势。我们来计算 20 日和 50 日移动平均线。

```python
aapl['MA20'] = aapl['Close'].rolling(window=20).mean()
aapl['MA50'] = aapl['Close'].rolling(window=50).mean()
```

这些滚动计算对识别牛市或熊市趋势极为有用。当短期均线上穿长期均线时，通常被视为买入信号（即“黄金交叉”）。

### 可视化价格与趋势

获得均线数据后，我们进行可视化呈现。

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(12, 6))
plt.plot(aapl['Close'], label='Close Price', color='black')
plt.plot(aapl['MA20'], label='20-Day MA', color='blue')
plt.plot(aapl['MA50'], label='50-Day MA', color='red')
plt.title('Apple (AAPL) Stock Price with Moving Averages')
plt.xlabel('Date')
plt.ylabel('Price ($)')
plt.legend()
plt.grid(True)
plt.show()
```

该图表能直观展示价格演变过程，以及移动平均线的收敛与发散情况。

### 计算日收益率与波动率

投资者不仅关注趋势，更想知道股票的波动幅度。这就需要引入收益率和波动率指标。

```python
aapl['Daily Return'] = aapl['Close'].pct_change()
aapl['Volatility'] = aapl['Daily Return'].rolling(window=20).std()
```

可视化日收益率：

```python
plt.figure(figsize=(10, 4))
aapl['Daily Return'].plot(title='AAPL Daily Return', color='purple')
plt.ylabel('Percent Change')
plt.grid(True)
plt.show()
```

可视化波动率：

```python
plt.figure(figsize=(10, 4))
aapl['Volatility'].plot(title='20-Day Rolling Volatility', color='orange')
plt.ylabel('Standard Deviation')
plt.grid(True)
plt.show()
```



这些指标对于风险管理尤为重要。高回报的股票可能颇具吸引力，但如果它同时具有高波动性，那么对长期投资者而言可能风险较大。

### 比较多只股票

假设我们想比较苹果公司与谷歌（`GOOG`）和亚马逊（`AMZN`）。以下是如何获取并对齐它们的收盘价：

```python
tickers = ['AAPL', 'GOOG', 'AMZN']
data = yf.download(tickers, start='2022-01-01', end='2023-01-01')['Close']
data.head()
```

我们可以将这些价格标准化到一个共同的尺度上，以便更好地比较：

```python
normalized = data / data.iloc[0] * 100
normalized.plot(figsize=(12, 6), title='Normalized Stock Prices: AAPL vs GOOG vs AMZN')
plt.ylabel('Normalized Price (Base = 100)')
plt.grid(True)
plt.show()
```

这能告诉你每只股票相对于其在该时期开始时的价值，涨跌了多少。这对于比较不同价格范围的股票表现非常有用。

### 综合运用

至此，你已经接触了标准金融分析工作流程的关键部分：

*   收集真实的股票数据
*   进行基本的趋势和风险分析
*   清晰地可视化洞察
*   比较不同资产的表现

你可以更深入地计算夏普比率、探索布林带，或运行蒙特卡洛模拟进行预测。但我们在这里所做的，已经为大多数用例提供了坚实的基础。

即使使用这个相对简单的工作流程，其可能性也是巨大的。无论你是在为投资者构建仪表板、开发内部风险评估工具，还是仅仅管理个人投资组合，掌握金融数据分析的基础知识都能为你带来显著的优势。

在下一节中，我们将从金融转向营销，探讨数据如何帮助我们理解和细分客户。但分析思维保持不变：观察数据，提出正确的问题，并使用工具来揭示重要的答案。

## 8.2 使用 Pandas 和 NumPy 进行客户细分

客户细分是数据分析中最有价值的练习之一。无论你是在零售、银行业还是数字营销领域工作，了解你所服务的不同类型的客户，都可以帮助你定制产品、信息和营销活动。借助 `Pandas` 和 `NumPy` 等工具，即使处理大型数据集，我们也能快速有效地完成此类分析。

在本节中，我们将逐步介绍如何根据行为数据对客户进行分组。考虑诸如购买频率、总消费额和平均交易金额等指标。我们将使用这些指标来构建有意义的客户细分——这是任何企业都能受益的。

### 步骤 1：模拟或加载数据集

让我们创建一个模拟交易客户数据的合成数据集。在实际案例中，你会从 CRM 或电子商务数据库中提取这些数据。

```python
import pandas as pd
import numpy as np

# For reproducibility
np.random.seed(42)

# Simulate 1000 customers
num_customers = 1000
data = {
    'CustomerID': np.arange(1, num_customers + 1),
    'TotalSpend': np.random.gamma(shape=2.0, scale=500.0, size=num_customers).round(2),
    'Transactions': np.random.poisson(lam=10, size=num_customers),
    'DaysSinceLastPurchase': np.random.randint(1, 365, size=num_customers)
}
df = pd.DataFrame(data)
df['AvgTransactionValue'] = (df['TotalSpend'] / df['Transactions']).replace([np.inf, -np.inf], 0).round(2)
df.head()
```

我们现在有了一个看起来很真实的数据集，其中包含关键的客户指标。这些特征——总消费额、交易次数、最近一次购买距今天数以及平均交易价值——是细分任务中常见的指标。

### 步骤 2：为聚类标准化数据

原始的财务数值可能存在严重偏斜。为了进行细分，最好对这些特征进行标准化，使每个特征贡献相等。

```python
from sklearn.preprocessing import StandardScaler

features = ['TotalSpend', 'Transactions', 'DaysSinceLastPurchase', 'AvgTransactionValue']
scaler = StandardScaler()
scaled_features = scaler.fit_transform(df[features])
df_scaled = pd.DataFrame(scaled_features, columns=features)
df_scaled.head()
```

现在每个特征都经过了中心化和缩放，这对于像 `K-Means` 这样的聚类算法很重要。

### 步骤 3：应用 K-Means 聚类

`K-Means` 是一种经典的无监督细分算法。它根据特征的相似性将客户分组到不同的簇中。

```python
from sklearn.cluster import KMeans

# Choose number of segments
kmeans = KMeans(n_clusters=4, random_state=42)
df['Segment'] = kmeans.fit_predict(scaled_features)
df.head()
```

你现在有了一个新列 `Segment`，它为每个客户标记了一个组号。接下来的任务是解释这些组。

### 步骤 4：分析每个细分市场

按细分市场对数据进行分组，以了解每个细分市场的特征。

```python
segment_profile = df.groupby('Segment')[features].mean().round(2)
segment_profile
```

这些概况揭示了每个细分市场的行为特征。一个群体可能由高价值、频繁购买的客户组成。另一个群体可能包含一段时间没有回头的客户。以下是你可能如何解释一个细分市场的摘要：

*   细分市场 0：高消费、频繁购买者
*   细分市场 1：低消费、高流失风险（流失风险）
*   细分市场 2：消费尚可的偶尔购物者
*   细分市场 3：新客户，参与度低

解释完全取决于具体数值，但即使没有太多业务背景，这些统计数据也开始讲述一个故事。

### 步骤 5：可视化细分市场

可视化聚类结果通常有助于验证其分离度和行为。

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(10, 6))
sns.scatterplot(data=df, x='TotalSpend', y='AvgTransactionValue', hue='Segment', palette='tab10')
plt.title('Customer Segments by Spend and Avg Transaction Value')
plt.grid(True)
plt.show()
```

你可以更改 x 轴和 y 轴，以探索不同特征对之间的关系，例如频率与最近一次购买时间，或消费额与交易次数。

这种细分是个性化策略的基础。企业使用细分市场来：

*   用奖励回馈忠诚客户。
*   重新吸引有流失风险的客户。
*   向高消费用户追加销售。
*   定制电子邮件或广告活动。

我们这里使用的只是 `Pandas`、`NumPy` 和 `Scikit-learn`——没有昂贵的企业工具，没有复杂的流程。然而，其洞察力却极其强大。

如果你身处一个需要影响商业决策的岗位，这就是那种能引起关注的分析。这是最实用的数据科学：简单、清晰且可操作。

接下来，我们将深入探讨社交媒体分析，看看如何运用类似的原则，将来自 Twitter 和 Reddit 等平台的非结构化数据转化为金矿。

## 8.3 社交媒体数据分析（Twitter、Reddit）

社交媒体平台是非结构化数据的金矿——想法、观点、投诉和赞扬，全部实时呈现。企业、研究人员和分析师转向 Twitter 和 Reddit 等平台，以追踪公众情绪、发现趋势、监控品牌认知，甚至预测市场行为。在本指南中，我们将深入探讨如何使用 Python 收集、处理和分析社交媒体数据。

我们将重点关注两个流行的平台：Twitter（非常适合实时数据）和 Reddit（非常适合社区驱动的讨论）。这里的目标不仅仅是收集文本，而是将其转化为有意义的洞察。

### 从 Twitter 收集数据

Twitter 提供了一个结构化的 API 来访问推文，但由于近年来的 API 限制，通常需要付费访问。幸运的是，仍然有一个可靠的选项可以抓取公开推文：`snscrape`，一个不需要 API 密钥的 Python 包。

首先安装 `snscrape`：

```bash
pip install snscrape
```

现在，让我们收集一些与热门话题相关的推文——比如电动汽车。

```python
import snscrape.modules.twitter as sntwitter
```




import pandas as pd

query = "electric vehicles since:2023-12-01 until:2024-03-01"

tweets = []

for i, tweet in enumerate(sntwitter.TwitterSearchScraper(query).get_items()):

    if i > 300:

        break

    tweets.append([tweet.date, tweet.user.username, tweet.content])

df_twitter = pd.DataFrame(tweets, columns=['Date', 'User', 'Tweet'])

df_twitter.head()

这为我们提供了一个包含推文内容、作者和时间戳的基本数据框。我们已经可以开始发现一些模式，比如重复出现的词语或主题。

### 清洗和预处理推文

社交媒体文本很杂乱，包含标签、提及、URL、表情符号。在进行任何分析之前，我们需要先清理它。

```python
import re

def clean_tweet(text):

    text = re.sub(r"http\S+|www\S+|https\S+", '', text)

    text = re.sub(r'@\w+|#\w+', '', text)

    text = re.sub(r'\s+', ' ', text)

    return text.strip()

df_twitter['CleanedTweet'] = df_twitter['Tweet'].apply(clean_tweet)

df_twitter.head()
```

现在我们准备好分析这个清洗后的版本，进行词频、情感等分析。

### 基础情感分析

让我们使用 TextBlob 进行简单的情感评分。

```python
from textblob import TextBlob

df_twitter['Polarity'] = df_twitter['CleanedTweet'].apply(lambda x: TextBlob(x).sentiment.polarity)

df_twitter['Sentiment'] = df_twitter['Polarity'].apply(lambda x: 'Positive' if x > 0 else ('Negative' if x < 0 else 'Neutral'))

df_twitter['Sentiment'].value_counts()
```

这次快速扫描让我们对公众情绪有了一个大致的了解。你可能会发现，大多数关于电动汽车的推文是中性或积极的，这可能反映了市场接受度的提高。

### 可视化推文趋势

让我们创建一个简单的推文数量随时间变化的时间序列图。

```python
df_twitter['Date'] = pd.to_datetime(df_twitter['Date'])

df_twitter.set_index('Date', inplace=True)

tweet_volume = df_twitter.resample('D').size()

import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5))

tweet_volume.plot()

plt.title('Tweet Volume Over Time')

plt.ylabel('Number of Tweets')

plt.xlabel('Date')

plt.grid(True)

plt.show()
```

这个可视化有助于识别活动高峰，这些高峰通常与新闻事件、公告或病毒式传播的内容有关。

### 分析 Reddit 讨论

Reddit 比 Twitter 更具结构化和对话驱动性。用户参与的是长篇评论和讨论，而不是简短的片段。要获取 Reddit 数据，`praw` 库（Python Reddit API Wrapper）是首选。

首先，安装它：

```bash
pip install praw
```

在 [Reddit 的开发者门户](https://www.reddit.com/prefs/apps) 设置你的凭证，然后配置访问权限：

```python
import praw

reddit = praw.Reddit(

    client_id='your_client_id',

    client_secret='your_client_secret',

    user_agent='social_media_analysis_app'

)

subreddit = reddit.subreddit('technology')

posts = []

for post in subreddit.top(time_filter='month', limit=100):

    posts.append([post.title, post.selftext, post.score, post.num_comments])

df_reddit = pd.DataFrame(posts, columns=['Title', 'Content', 'Upvotes', 'Comments'])

df_reddit.head()
```

从这里开始，流程类似：清洗文本、分析情感并提取模式。

### 从 Reddit 提取关键词

我们可以使用简单的自然语言处理来找出哪些主题正在流行。这里是一个使用 `CountVectorizer` 的基本示例。

```python
from sklearn.feature_extraction.text import CountVectorizer

vectorizer = CountVectorizer(stop_words='english', max_features=20)

X = vectorizer.fit_transform(df_reddit['Content'].fillna(''))

keywords = vectorizer.get_feature_names_out()

print("Top keywords:", keywords)
```

这些关键词让我们了解用户在该子版块中关心或兴奋的主题是什么。

社交媒体分析的核心是处理非结构化数据，但借助合适的工具，你可以从中提取结构化的洞察。Twitter 为你提供实时的情感和趋势数据，而 Reddit 让你能够深入挖掘更长的对话，进行深度的意见挖掘。

这些技术已经在各行各业得到应用：

*   金融领域利用推文情感来追踪市场认知。

*   零售业监控评论和提及以获取产品反馈。

*   政治和公共卫生领域追踪错误信息或选民情绪。

最棒的是什么？你不需要昂贵的仪表板或专有工具。有了 `Pandas`、`NumPy` 和一些自然语言处理库，你就能够挖掘这些数字对话，获取现实世界的价值。

接下来，我们将探讨如何将同样的技术应用于从网络爬取收集的数据，为更强大、更定制化的数据管道打开大门。

## 8.4 分析网络爬取数据

在信息过载的时代，网络爬取就像挥舞一把数字铲子，挖掘隐藏在 HTML 中的宝藏。无论你是追踪产品价格、分析招聘信息，还是监控新闻趋势，爬取网站都能让你为特定用例构建定制的数据集。但爬取只是开始。真正重要的是你拿到数据后如何处理。

在本指南中，我们将介绍完整的流程：使用 Python 从网络爬取、清洗和分析数据。我们将保持实用性和相关性，使用一个真实世界的例子。

### 用例：从电子商务网站爬取产品列表

假设你想分析一个模拟电子商务网站上销售的笔记本电脑。你的目标是识别定价模式、热门功能和品牌主导地位。

我们将使用：

*   `requests` 来获取网页

*   `BeautifulSoup` 来解析 HTML

*   `pandas` 来构建和分析数据

首先，如果你还没有安装这些库，请安装它们：

```bash
pip install requests beautifulsoup4 pandas
```

### 步骤 1：爬取网页

假设我们使用的是像 Books to Scrape 这样的测试网站（为了本例，我们假设它销售笔记本电脑）。对于真实网站，流程类似，但在爬取之前，请务必检查网站的 `robots.txt` 文件和服务条款。

```python
import requests

from bs4 import BeautifulSoup

import pandas as pd

url = "http://books.toscrape.com/catalogue/category/books_1/page-1.html"

response = requests.get(url)

soup = BeautifulSoup(response.text, 'html.parser')
```

我们现在已经获取并解析了 HTML。让我们提取关键细节：产品标题、价格和库存状态。

### 步骤 2：提取产品数据

```python
products = []

for product in soup.find_all('article', class_='product_pod'):

    title = product.h3.a['title']

    price = product.find('p', class_='price_color').text.strip()

    availability = product.find('p', class_='instock availability').text.strip()

    products.append({'Title': title, 'Price': price, 'Availability': availability})

df = pd.DataFrame(products)

df.head()
```

这为我们提供了一个整洁的产品详情数据框。然而，价格仍然是一个字符串，比如 `'£51.77'`。让我们清理它。

### 步骤 3：清洗和准备数据

```python
df['Price'] = df['Price'].replace('£', '', regex=True).astype(float)

df['Availability'] = df['Availability'].str.contains('In stock')

df.head()
```

现在我们的数据已经结构化并准备好进行分析。价格是数值型，库存状态是布尔型。

### 步骤 4：分析数据

让我们快速问几个问题：

*   平均价格是多少？

*   有多少产品有库存？

*   价格分布如何？

```python
print("Average price:", df['Price'].mean())

print("Products in stock:", df['Availability'].sum())

import matplotlib.pyplot as plt

plt.hist(df['Price'], bins=10, color='skyblue', edgecolor='black')

plt.title('Price Distribution')

plt.xlabel('Price (£)')

plt.ylabel('Number of Products')

plt.grid(True)

plt.show()
```

直方图直观地展示了大多数产品在价格谱系中的位置。你可能会看到低价产品集中，以及一些价格较高的异常值。

### 步骤 5：通过分页扩展规模




许多网站的产品都有多个页面。让我们增强爬虫，使其能够循环遍历多个页面并收集更多数据。

```python
all_products = []

for page in range(1, 6):  # scraping first 5 pages
    page_url = f"http://books.toscrape.com/catalogue/category/books_1/page-{page}.html"
    res = requests.get(page_url)
    soup = BeautifulSoup(res.text, 'html.parser')
    for product in soup.find_all('article', class_='product_pod'):
        title = product.h3.a['title']
        price = product.find('p', class_='price_color').text.strip()
        availability = product.find('p', class_='instock availability').text.strip()
        all_products.append({
            'Title': title,
            'Price': float(price.replace('£', '')),
            'Availability': 'In stock' in availability
        })

df_all = pd.DataFrame(all_products)
df_all.head()
```

有了更多数据，我们现在可以提出更广泛的问题，例如昂贵的产品是否更可能缺货，或者价格与产品名称中的关键词有何关联。

### 第 6 步：关键词分析

```python
df_all['Title'] = df_all['Title'].str.lower()
df_all['has_python'] = df_all['Title'].str.contains('python')
df_all.groupby('has_python')['Price'].mean()
```

这是一个简单的检查，看看包含“python”（或任何关键词）的产品定价是否不同。你可以将`'python '`替换为`'advanced '`、`'basic '`或任何其他术语，以识别命名和定价中的趋势。

### 总结

网络爬虫为无尽的分析可能性打开了大门，特别是当所需的数据并非以整洁的 CSV 格式提供时。通过使用`requests`和`BeautifulSoup`，我们能够提取原始 HTML 并将其转换为可供分析的结构化数据集。真正的魔力在于，我们将爬虫与`pandas`、`matplotlib`，甚至`seaborn`和`scikit-learn`等分析工具结合起来。

几点临别建议：

*   始终尊重网站政策。并非每个网站都欢迎爬虫。
*   避免过度请求服务器。采用礼貌的爬虫实践，添加延迟，并尽可能缓存结果。
*   尽早清洗，经常清洗。网络数据本质上是杂乱的。投入时间进行预处理。

一旦你掌握了窍门，你就会将网络视为一个巨大的、尚未开发的数据集，正等待着被转化为洞察。

# 第 9 章：优化性能与最佳实践

处理数据有时可能感觉一帆风顺，直到你的笔记本电脑风扇高速运转、Jupyter Notebook 开始卡顿，而你那个 2GB 的 CSV 文件让一切崩溃。如果你曾尝试加载一个庞大的数据集，却眼睁睁看着系统陷入停滞，那么你并非孤例。本章旨在让你的工作流程保持快速、高效和可扩展，即使你的数据并非如此。

我们将重点介绍如何高效处理大型数据集、使用`Pandas`和`NumPy`等工具优化性能，以及在错误和漏洞毁掉你的一天之前将其扼杀。无论你是要清理数百万行数据，还是仅仅想加快一个运行缓慢的 Notebook 的速度，本章都将帮助你提升性能水平。

## 9.1 高效处理大型数据集

处理大型数据集的感觉很像是试图从消防水管里喝水。数据源源不断地涌来——数百万行、几十（或几百）列——突然之间，即使是基本操作似乎也需要永远。你的电脑变得极其缓慢，内存错误弹出，简单的绘图或聚合变成了耗时的苦差事。

在本节中，我们将探讨使用`Pandas`、`NumPy`以及一些明智实践来驯服大型数据集的实用策略，这些策略可以显著减少内存使用并加快处理速度。无论你处理的是比内存还大的 CSV 文件，还是仅仅希望让你的数据管道更精简，这些技巧都将帮助你保持掌控。

### 理解问题：为什么规模很重要

大型数据集的核心问题不仅仅是它们占用空间，而是从加载到筛选再到分析的每一个操作，都需要更多的内存和处理能力。一旦你的数据集超过了机器的 RAM 容量，性能就会急剧下降。这就是为什么管理内存和避免不必要的计算至关重要。

### 技巧 1：只加载你需要的数据

管理大型数据集最简单的方法之一是从一开始就避免加载无关数据。使用`pandas.read_csv()`读取文件时，使用`usecols`和`nrows`等参数来限制内存使用。

```python
import pandas as pd

# Only load specific columns
df = pd.read_csv("transactions.csv", usecols=["transaction_id", "amount", "timestamp"])
```

你也可以只加载几行数据，在扩展规模之前测试你的管道：

```python
df_sample = pd.read_csv("transactions.csv", nrows=1000)
```

这使得调试更快，资源消耗更少。

### 技巧 2：使用分块处理数据

并非总是需要一次性读取整个文件。当你执行筛选或聚合等操作时，可以分块处理数据。

```python
chunk_size = 50000
results = []
for chunk in pd.read_csv("transactions.csv", chunksize=chunk_size):
    filtered = chunk[chunk['amount'] > 1000]
    results.append(filtered)
df_filtered = pd.concat(results)
```

这种方法具有可扩展性，让你能够处理几乎任何规模的数据——而不会遇到内存问题。

### 技巧 3：优化数据类型

默认情况下，`Pandas`将数字加载为`float64`，整数加载为`int64`，这通常比你需要的精度更高。降低精度可以节省大量内存。

```python
df["amount"] = pd.to_numeric(df["amount"], downcast="float")
df["user_id"] = pd.to_numeric(df["user_id"], downcast="unsigned")
```

分类变量也可以优化：

```python
df["region"] = df["region"].astype("category")
```

这些更改不会影响代码的工作方式，但它们显著减少了`DataFrame`在内存中的大小。

### 技巧 4：使用生成器进行惰性求值

当处理不需要一次性加载所有数据的管道时，可以考虑使用 Python 生成器。这适用于文件读取、流式 API 或预处理例程，在这些情况下你一次只需要一行数据。

```python
def read_in_chunks(file_path):
    for chunk in pd.read_csv(file_path, chunksize=10000):
        yield chunk
```

这让你能更好地控制数据的处理方式和时机，避免不必要的内存使用。

### 技巧 5：利用 Dask 等工具进行扩展

即使优化了`Pandas`代码，你仍然遇到性能限制，那么可能是时候尝试`Dask`了。它提供了一个熟悉的 API，用于并行处理大型数据集。

```python
import dask.dataframe as dd

# Read large file using Dask
ddf = dd.read_csv("transactions.csv")
filtered = ddf[ddf["amount"] > 1000]

# Compute result
result = filtered.compute()
```

`Dask`是处理核外计算的绝佳选择，可以跨多个 CPU 核心甚至多台机器进行扩展。

数据处理的效率不仅仅关乎速度，更关乎可扩展性。无论你是在笔记本电脑上进行原型设计，还是在准备生产管道，高效处理大型数据集都意味着要对你加载什么、如何处理以及使用哪些工具有明确的意图。

总结如下：

*   避免加载不必要的数据。
*   分块处理数据。
*   在可能的情况下降低数据类型精度。
*   对管道使用生成器和惰性求值。
*   在需要时考虑使用`Dask`等可扩展工具。

这些策略构成了健壮、高效的数据工作流的基础，它们可以随着你的需求增长而扩展，而不会让你的系统不堪重负。

## 9.2 Pandas 和 NumPy 的性能优化技巧



# Python 中的数据处理：优化与调试

在 Python 中处理数据，通常意味着要大量依赖 Pandas 和 NumPy。它们快速、灵活且用户友好，但随着数据集的增长，即使是最优雅的代码也可能开始变慢。好消息是，这两个库都提供了一些底层工具和模式，可以显著提升速度。通过一些调整和对这些库实际运作方式的了解，我们可以解锁显著的性能提升。

本节将探讨关键的优化策略，帮助你更高效地工作，避免大规模数据处理带来的迟滞感。

### 理解向量化：速度的基础

NumPy 和 Pandas 性能的核心在于向量化。这些库不是在 Python 中编写众所周知的缓慢循环，而是在底层使用编译后的 C 代码执行操作。这就是为什么直接对数组或 Series 应用函数比逐行迭代要快得多。

比较这两种方法：

```python
# 较慢：逐行处理
squared = []
for x in range(1_000_000):
    squared.append(x ** 2)

# 较快：使用 NumPy 进行向量化
import numpy as np
arr = np.arange(1_000_000)
squared = arr ** 2
```

向量化版本不仅更短、更可读——而且速度显著更快。

Pandas 也受益于这种策略。直接对整列应用算术运算，而不是使用`.apply()`或循环，几乎总是性能更佳。

### 有效使用`.loc[]`、`.iloc[]`和布尔掩码

访问数据子集时，性能在很大程度上取决于你如何切片和过滤。

例如，使用`.loc[]`和`.iloc[]`通常比在复杂的 lambda 表达式中链接条件和过滤器更高效。

```python
# 高效的布尔索引
df_filtered = df[df['sales'] > 1000]

# 高效的行选择
subset = df.loc[100:200]  # 基于标签
subset = df.iloc[100:200]  # 基于整数
```

这种方式更清晰、更符合惯用法，并且速度显著更快，尤其是在处理大型 DataFrame 时。

### 避免不必要地使用`apply()`

`.apply()`方法功能强大，有时是必要的，但它也比使用内置的向量化操作或方法要慢。让我们看一个例子。

```python
# 使用 apply 较慢
df['discounted'] = df['price'].apply(lambda x: x * 0.9)

# 使用向量化乘法更快
df['discounted'] = df['price'] * 0.9
```

如果逻辑简单且可以用向量化方式重写，你将获得显著的速度提升。

### 使用智能数据类型减少内存使用

内存使用会影响性能，尤其是当 DataFrame 完全加载到 RAM 中时。使用更小的数据类型意味着更多的数据可以放入内存，从而加快计算速度。

以下是检查和优化的方法：

```python
print(df.memory_usage(deep=True))

# 降低数值列的精度
df['rating'] = pd.to_numeric(df['rating'], downcast='float')
df['votes'] = pd.to_numeric(df['votes'], downcast='unsigned')

# 转换低基数的文本列
df['category'] = df['category'].astype('category')
```

即使在多列上进行适度的节省，也会迅速累积，尤其是在处理数十万（或数百万）行数据时。

### 为任务选择合适的数据结构

NumPy 非常适合数值数据和快速的数学运算。Pandas 更灵活，但在循环遍历数据时较慢。知道何时在两者之间切换可以提升性能。

如果你正在进行大量的数值计算且不需要标签，可以转换为 NumPy 数组：

```python
# 将 DataFrame 列转换为 NumPy 以进行更快的数学运算
arr = df['value'].to_numpy()
result = np.log1p(arr)
```

同样，使用`df.values`（或`.to_numpy()`）可以帮助减少将数据传递给期望原始数组的外部库时的开销。

### 尽早丢弃不必要的数据

越早消除不需要的列或行越好。在执行合并或分组等昂贵操作之前修剪 DataFrame，可以节省内存和处理时间。

```python
# 丢弃未使用的列
df = df.drop(columns=['raw_text', 'url', 'temp_id'])
```

### 在 NumPy 中预分配内存

在 NumPy 中构建数组时，避免在循环中向列表追加或增长数组。相反，预分配整个数组并根据需要填充。

```python
# 预分配的数组
result = np.empty(1000000)
for i in range(1000000):
    result[i] = i * 2  # 直接填充值
```

这避免了代价高昂的内存重新分配，从而防止速度变慢。

### 使用`.query()`进行快速过滤

Pandas 的`.query()`方法在过滤行时可能出奇地快速和表达力强，尤其是在有多个条件时：

```python
# 快速且可读
df_filtered = df.query("sales > 1000 and region == 'West'")
```

这避免了 Python 的求值过程，加快了内部执行速度。优化 Pandas 和 NumPy 的性能不仅仅是知道一些技巧——它关乎理解这些库在底层是如何工作的。最常见的瓶颈来自未向量化的操作、低效的过滤、不必要的类型开销和糟糕的内存管理。

通过我们探讨的技术：

*   优先选择向量化而非迭代
*   使用高效的索引和切片
*   尽早降低数据精度并清理数据
*   在性能至关重要时利用 NumPy
*   选择`.query()`或`.loc[]`等工具进行过滤

方法上的小改变可以带来速度和内存效率的巨大提升——将缓慢、笨重的脚本转变为高性能的数据引擎。

## 9.3 调试与常见错误排查

当你深陷数据分析时，没有什么比无法解读的错误信息更能扼杀动力了。无论是突然出现的`KeyError`，还是看似毫无道理的`ValueError`，调试对于任何使用 Pandas 和 NumPy 的人来说都是一项必备技能。但关键在于——错误不是敌人，它们是线索。一旦你知道如何解读它们并追踪问题，调试就不会那么令人头疼，反而更像是一场侦探工作。

本节将引导你了解 Pandas 和 NumPy 中的常见问题、如何调试它们，以及一些从一开始就避免这些问题的实用策略。

### “KeyError”之谜：列去哪了？

Pandas 中最常见的错误之一是`KeyError`。它通常意味着你试图访问一个不存在的列或行标签。例如：

```python
import pandas as pd
data = {'name': ['Alice', 'Bob'], 'age': [25, 30]}
df = pd.DataFrame(data)

# 尝试访问不存在的列
print(df['gender'])
```

这会抛出：

```
KeyError: 'gender'
```

如何排查：

1.  仔细检查列名——拼写错误和尾随空格通常是罪魁祸首。
2.  使用`df.columns`检查可用的列：

```python
print(df.columns.tolist())
```

专业提示：如果你处理的是外部数据集，请去除列名中的空格，以避免隐藏的空白字符问题：

```python
df.columns = df.columns.str.strip()
```

### 数据类型意外：为什么这行不通？

有时操作失败是因为数据类型不是你预期的那样。假设你对一个看起来是数值但实际上是字符串的列进行数学运算。

```python
df = pd.DataFrame({'price': ['100', '200', '300']})

# 尝试计算
df['discounted'] = df['price'] * 0.9
```

这不会报错，但结果是错误的——它乘的是字符串，而不是数字！

```
0    100100100...
1    200200200...
```

通过转换类型来修复：

```python
df['price'] = pd.to_numeric(df['price'])
df['discounted'] = df['price'] * 0.9
```

始终使用以下命令验证列类型：

```python
print(df.dtypes)
```

### 形状不匹配错误

在 NumPy 中，当你尝试对形状不兼容的数组进行操作时，经常会看到这个错误。

```python
import numpy as np
a = np.array([1, 2, 3])
b = np.array([[4], [5]])
a + b  # 抛出 ValueError
```

这会导致：

```
ValueError: operands could not be broadcast together with shapes (3,) (2,1)
```



翻译？NumPy 无法对齐两个数组的形状以进行逐元素操作。通过显式重塑数组来修复：

```python
a = np.array([[1, 2, 3]])
b = np.array([[4], [5]])
print(a + b)
```

现在形状兼容了：`(1, 3)` + `(2, 1)` → 广播为 `(2, 3)`。

### Pandas 中的链式赋值：一个无声的危险

这是那种不总是抛出错误但会导致意外行为的隐蔽 bug 之一。

```python
df = pd.DataFrame({'score': [90, 85, 70]})
df[df['score'] > 80]['score'] = df['score'] - 5
```

没有错误，但也没有改变。为什么？这是链式赋值。Pandas 给你的是 DataFrame 的视图而不是副本，所以修改不会“生效”。

正确的方法：

```python
df.loc[df['score'] > 80, 'score'] -= 5
```

在条件修改 DataFrame 时，始终优先使用`.loc[]`。

### SettingWithCopyWarning：令人困惑的警告信息

与链式赋值相关的是臭名昭著的`SettingWithCopyWarning`。它不是错误，但它警告你可能会出问题。例如：

```python
subset = df[df['score'] > 80]
subset['grade'] = 'A'
```

尽管这可能看起来有效，但 Pandas 不确定`subset`是视图还是副本。它只是以防万一警告你。

如何修复：

显式创建副本：

```python
subset = df[df['score'] > 80].copy()
subset['grade'] = 'A'
```

### 真正有帮助的调试技巧

当事情变得混乱时，以下是一些使调试更容易的实践：

1.  打印中间结果。不要害怕插入`print()`语句，只是为了看看发生了什么。
2.  大方地使用`.head()`和`.info()`。这些可以帮助你检查结构和数据类型，而不会淹没你的控制台。
3.  隔离问题。如果你的代码在长链操作中中断，将其分解为步骤并逐一测试。
4.  谨慎使用`try/except`块。它们非常适合捕获错误，但不要在不记录的情况下静默它们：

```python
try:
    # 有风险的操作
    df['result'] = df['value'] / df['other']
except ZeroDivisionError as e:
    print(f"Error: {e}")
```

### 总结

在 Pandas 和 NumPy 中调试，与其说是修复拼写错误，不如说是理解数据如何在你的管道中流动。密切关注列名、数据类型以及数据如何被切片或转换。学会阅读错误信息，而不是害怕它们。它们通常比看起来更有帮助。

一旦你开始像数据侦探一样思考，调查问题，提出正确的问题，并验证你的假设，调试就只是你数据科学工具箱中的另一项技能。而且是一项强大的技能。

# 第 10 章：数据分析的下一步

那么，你已经用 Pandas 处理了数据，用 Matplotlib 和 Seaborn 制作了漂亮的可视化，并自信地探索了真实世界的数据集。接下来该去哪里？本章是你进入数据分析下一阶段的跳板——将你的工具包扩展到包括机器学习、自动化和持续学习资源。你已经打下了坚实的基础。现在是时候建得更高了。

## 10.1 使用 scikit-learn 的机器学习入门

掌握数据分析后，机器学习常常感觉像是下一个大的飞跃。如果你已经能够熟练地使用 Pandas 探索数据、用 Seaborn 可视化趋势，甚至运行一些统计摘要，那么你已经在像机器学习从业者一样思考了。好消息是？你不必一开始就跳入复杂的神经网络或海量数据的深水区。你可以从你所在的地方开始，使用像`scikit-learn`这样的工具。

本节将带你了解什么是机器学习，为什么`scikit-learn`是完美的起点，以及如何使用真实世界的数据构建和评估一个基本模型。

### 机器学习到底是什么？

从本质上讲，机器学习是关于教计算机从数据中学习模式，并在没有明确编程的情况下做出决策或预测。我们不是硬编码规则，而是提供数据，让算法自己找出逻辑。

机器学习有三种常见类型：

*   **监督学习**，我们预测一个已知的标签（例如，将电子邮件分类为垃圾邮件或非垃圾邮件）。
*   **无监督学习**，我们发现隐藏的模式（例如，根据购买行为对客户进行分组）。
*   **强化学习**，模型通过试错学习（就像 AI 玩游戏一样）。

在本章中，我们将专注于监督学习，特别是分类，因为它是一个实用且直观的起点。

### 为什么选择 scikit-learn？

`scikit-learn`（也称为`sklearn`）是一个为简单性和一致性而设计的 Python 库。它将许多强大的算法包装在简洁、可读的语法后面。你不需要理解每一个数学细节就可以开始——你只需要数据和好奇心。

它与 Pandas 和 NumPy 完美集成，可以轻松地融入你的工作流程，而无需学习一个新的生态系统。

### 动手实践：构建你的第一个分类器

让我们通过使用著名的鸢尾花数据集来构建一个简单的机器学习模型。这个数据集包括不同花卉物种的测量值及其对应的标签——非常适合分类。

#### 步骤 1：导入库并加载数据

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# 加载数据集
iris = load_iris()
X = iris.data  # 特征：花萼和花瓣的测量值
y = iris.target  # 标签：物种 (0, 1, 2)
```

#### 步骤 2：将数据分为训练集和测试集

你想用一部分数据来训练模型，并在未见过的数据上测试它以评估性能。

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 步骤 3：训练模型

我们将使用随机森林，它功能强大且对初学者来说易于使用。

```python
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)
```

#### 步骤 4：进行预测并评估

现在我们来看看模型表现如何。

```python
y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred, target_names=iris.target_names))
```

这将为你提供每个物种的精确率、召回率和 F1 分数。这些是分类问题中常用的指标。

### 理解输出

每个指标都讲述了一个不同的故事：

*   **精确率**：在模型标记为特定物种的花卉中，有多少是正确的？
*   **召回率**：在所有实际属于某个物种的花卉中，有多少被模型正确识别？
*   **F1 分数**：精确率和召回率之间的平衡。

在所有类别中取得良好平衡的分数通常是你追求的目标，特别是在每个类别同等重要的情况下。

### 快速一窥幕后

那么随机森林在做什么？它基本上是构建许多决策树并结合它们的预测。每棵树本身可能有点“嘈杂”，但它们一起形成了一个强大、更准确的模型。这个概念被称为集成学习。

如果你好奇，可以尝试在`scikit-learn`中将随机森林换成其他模型，如`LogisticRegression`、`KNeighborsClassifier`或`SVC`。它们都遵循相同的`.fit()`和`.predict()`语法，所以实验很容易。

### 处理真实世界数据的技巧

虽然鸢尾花数据集是干净且经过预处理的，但真实世界的数据很少如此。在开始模型训练之前，你通常需要：

*   处理缺失值
*   归一化或缩放特征
*   编码分类变量（例如，使用`LabelEncoder`或`OneHotEncoder`）
*   如果特征太多，使用 PCA 降低维度

`scikit-learn`为所有这些提供了工具，你可以将它们与管道链接在一起，以实现流畅的工作流程。

### 展望未来




随着你越来越得心应手，可以尝试超越小型数据集。探索：

*   回归问题（预测连续值，如房价）

*   聚类（例如，用于市场细分的 K-Means 算法）

*   模型调优（使用`GridSearchCV`进行超参数优化）

*   交叉验证（以多种方式划分数据以测试泛化能力）

机器学习不必令人生畏。借助`scikit-learn`，你只需几行代码就能从数据走向洞察，再到预测。这是一个供你学习、测试并提升数据分析师或有志数据科学家技能的游乐场。

你无需一次掌握所有内容。从简单开始。构建。迭代。提出诸如“如果我使用不同的算法会怎样？”或“如何提高准确性？”之类的问题。真正的学习正是从这里开始。

在下一节中，我们将探讨如何自动化你的分析工作流，以便更有效地扩展你的工作。但首先，去玩转你的第一个分类器吧。它或许会点燃你的下一个伟大创意。

## 10.2 自动化数据分析工作流

在数据分析领域，重复是不可避免的。你清理数据、探索数据、生成可视化、运行摘要，也许还会构建一个模型，然后当下一个新数据集到来时，你又得重复这一切。自动化这个工作流不仅仅是为了节省时间——更是为了确保一致性、减少人为错误并实现可扩展性。

让我们探索如何使用 Python 工具（如函数、类以及`pandas`、`seaborn`和`scikit-learn`等库）将你的一次性分析转变为可重复、精简的流水线。我们还将涉及 Jupyter Notebooks、脚本和任务调度，使你的工作流能够以最少的精力运行。

### 为何要自动化？

想象一下，你被要求每周分析来自多个分支机构的销售数据。如果你每次都复制粘贴相同的代码来进行清理、汇总和绘图，你就有出错的风险并浪费时间。通过自动化这个过程，你可以将你的代码变成一个随时可用的活模板，适用于任何新数据。

自动化可以帮助你：

*   减少代码中的冗余。

*   标准化输出，以便其他人（或未来的你）能够快速理解。

*   扩展分析规模，以处理更多数据或更频繁的请求。

### 分步指南：构建自动化工作流

让我们构建一个基本示例，它接收一个 CSV 文件，清理它，执行探索性数据分析（EDA），并自动保存可视化结果。

#### 步骤 1：定义一个清晰的函数来加载和清理数据

```python
import pandas as pd

def load_and_clean_data(filepath):
    df = pd.read_csv(filepath)
    df.dropna(inplace=True)  # Simple example: drop missing values
    df.columns = df.columns.str.lower().str.replace(' ', '_')
    return df
```

这个函数就成为你的即插即用数据加载器。放入一个新文件，你就可以开始了。

#### 步骤 2：自动化探索性数据分析（EDA）

```python
import seaborn as sns
import matplotlib.pyplot as plt
import os

def automated_eda(df, output_dir='eda_outputs'):
    os.makedirs(output_dir, exist_ok=True)
    # Histogram for all numerical columns
    for col in df.select_dtypes(include='number').columns:
        plt.figure()
        sns.histplot(df[col], kde=True)
        plt.title(f'Distribution of {col}')
        plt.savefig(f"{output_dir}/{col}_distribution.png")
        plt.close()
    # Correlation heatmap
    plt.figure(figsize=(10, 8))
    corr = df.corr(numeric_only=True)
    sns.heatmap(corr, annot=True, cmap='coolwarm')
    plt.title("Correlation Heatmap")
    plt.savefig(f"{output_dir}/correlation_heatmap.png")
    plt.close()
```

现在，你无需手动绘制每一列，只需一次函数调用就能生成一整套可视化图表。

#### 步骤 3：自动化生成摘要报告

```python
def generate_summary(df):
    summary = df.describe(include='all')
    print("Summary statistics generated.")
    return summary
```

你甚至可以将此摘要保存为 CSV 或 HTML 文件以便轻松分享：

```python
summary.to_csv("eda_outputs/data_summary.csv")
```

### 整合所有步骤

你现在可以编写一个简短的脚本来整合所有内容：

```python
if __name__ == "__main__":
    data = load_and_clean_data('sales_data.csv')
    automated_eda(data)
    summary = generate_summary(data)
```

运行此脚本将为任何新数据集创建一个完整的 EDA 报告。你刚刚构建了一个模块化、可重用的流水线！

### 使用 Notebooks 与脚本进行自动化

Jupyter Notebooks 非常适合探索和演示，但对于完全自动化，Python 脚本提供了更多的控制权以及与调度器（如 Linux/macOS 的`cron`或 Windows 的任务计划程序）的集成。话虽如此，你仍然可以使用像[Papermill](https://papermill.readthedocs.io/en/latest/)这样的工具来参数化和自动执行 notebooks。

使用 Papermill 的示例：

```bash
papermill my_notebook.ipynb output.ipynb -p filepath 'new_data.csv'
```

这让你可以为不同的数据集或参数重用一个 notebook——非常适合模板化报告。

### 超越基础：流水线与可重用性

随着你的分析趋于成熟，考虑使用`scikit-learn`的`Pipeline`对象将预处理和建模链接起来。即使在纯分析工作流中，你也可以将代码组织成模块化的 Python 包或按功能分组的 notebooks——一个用于清理，一个用于 EDA，一个用于建模，等等。

使用 Python 内置的`logging`模块添加日志记录也有助于跟踪你的脚本在做什么，尤其是在它们自动运行时。

### 个人见解（关键所在）

在许多客户项目中，我发现自己花在清理和可视化同类数据上的时间，比花在实际洞察上的时间还多。自动化那些“枯燥但必要”的部分帮助我更快、更自信地进入核心内容。这正是自动化大放异彩的地方：将你的大脑从电子表格的纠缠中解放出来，专注于战略思考。

自动化是连接随意分析与专业级工作流的桥梁。你无需过度设计——只需从将你已有的工作打包成可重用的模块开始。随着时间的推移，你将开发出自己的工具库，完美地量身定制以适应你的工作。

在下一节中，我们将探讨从这里出发的方向——课程、工具和社区，它们可以支持你在数据分析和机器学习领域的成长。你已经走了很长一段路，而旅程才刚刚开始。

## 10.3 进一步学习的资源

学习数据分析不是一劳永逸的任务——它是一段旅程。你探索现实世界的问题、新工具和多样化数据集越多，你的技能就变得越好。无论你刚刚完成第一个主要分析项目，还是已经像专业人士一样自动化工作流，总有新的东西等待发现。本章旨在为你指明“下一步”——一个工具包，用于深化你的知识并保持敏锐。

### 超越基础的书籍

如果你喜欢这种动手实践的方法，有几本书将带你更进一步，兼具深度、清晰度和现实世界的背景。

*   《利用 Python 进行数据分析》（"Python for Data Analysis"），作者：Wes McKinney

    这本质上是使用`pandas`的圣经。它由该库的创建者撰写，因此你能获得超越基本语法的内部知识和最佳实践。

*   《机器学习实战：基于 Scikit-Learn、Keras 和 TensorFlow》（"Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow"），作者：Aurélien Géron

    当你准备好在更结构化的指导下深入机器学习时，这本书提供了理论与实践示例的绝佳结合。

*   《用数据讲故事》（"Storytelling with Data"），作者：Cole Nussbaumer Knaflic

    虽然代码至关重要，但能够以视觉方式传达洞察力同样重要。这本书有助于弥合这一差距。

这些书服务于不同的目的——技术精通、机器学习流畅度和演示技巧——但它们都是你数据科学书架上强有力的补充。




### 在线课程与平台

当你需要互动性或结构化学习路径时，在线课程可以成为自学的绝佳补充。

Coursera、edX 和 DataCamp 都是优秀的平台。它们各自提供从入门到高级的数据科学、机器学习和统计学课程。其中，Coursera 特别适合深入的专业学习。可以关注：

*   [IBM 数据科学专业证书（Coursera）](https://www.coursera.org/professional-certificates/ibm-data-science)
*   Python 数据科学家学习路径（DataCamp）
*   [HarvardX 数据科学专业证书（edX）](https://pll.harvard.edu/series/data-science)

另外，不要忽视像 StatQuest、Corey Schafer 和 Krish Naik 这样的 YouTube 频道——它们是教程和概念解析的宝库。

### 社区与论坛

有时，学习最快的方式就是提问。这正是在线社区大放异彩的地方。像 Stack Overflow、Reddit 的 r/datascience 和 Data Science Stack Exchange 这样的网站，提供实时帮助，并让你了解他人如何解决类似问题。

对于更有结构的交流与协作，像 Kaggle 这样的平台让你能接触到数据集、竞赛以及经验丰富的数据科学家的笔记本。你可以研究他人的代码，进行修改，并在此基础上构建自己的项目。

如果你有兴趣建立专业作品集，Kaggle kernels 和 GitHub 仓库是展示你学习成果的绝佳方式。

### 通讯、博客与播客

保持信息更新很重要。技术、工具和趋势发展迅速。一些持续提供价值的通讯和博客包括：

*   Data Elixir – 每周精选的数据科学新闻通讯。
*   Towards Data Science (Medium) – 来自专业人士和爱好者的文章，涵盖从教程到观点评论的方方面面。
*   KDnuggets – 汇总关键趋势和就业市场洞察。

如果你更喜欢听播客，可以尝试：

*   Hilary Parker 和 Roger D. Peng 的 Not So Standard Deviations
*   Data Skeptic
*   Linear Digressions

这些资源提供了技术见解和职业建议的结合，帮助你保持灵感和信息灵通。

### 值得关注和尝试的工具

随着你对 `pandas`、`NumPy` 和 `scikit-learn` 越来越熟悉，你可能想拓展到其他强大的工具：

*   `Dask` 和 `Modin` 用于在大数据集上进行并行化 DataFrame 操作。
*   `Polars` 用于极速的 DataFrame 操作。
*   `Apache Arrow` 用于内存高效的数据传输。
*   `Streamlit` 或 `Dash` 用于构建交互式数据仪表板。
*   `Great Expectations` 用于自动化数据测试和验证。

你不需要一次性掌握所有这些工具。但将它们纳入视野，有助于你成长为更高级和可扩展的工作流程。

### 最后的思考

你能为自己的学习之旅做的最好的事情就是保持好奇心。数据分析既关乎处理数字，也关乎提出好问题。每一个新工具、新书或新教程，都只是从不同角度审视数据的另一个镜头。

虽然本书侧重于为你打下坚实基础，但这些资源将帮助你专业化、探索和创新。材料从不匮乏——只需选择最让你兴奋的内容，然后全力以赴。

请记住：真正的学习始于你将所学应用于现实问题之时。所以，行动起来，找一个杂乱的数据集，开始探索吧。
