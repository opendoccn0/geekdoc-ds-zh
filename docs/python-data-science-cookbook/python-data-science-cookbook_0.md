
# Python 数据科学手册

涵盖使用 `pandas`、`NumPy` 和 `scikit-learn` 进行快速数据清洗、处理和机器学习工作流的实用解决方案

Taryn Voska

## 前言

本书为数据科学专业人士提供了一系列便捷的解决方案，帮助他们应对使用 Python 工具和库时最常见的挑战。本书不赘述基础知识，而是通过每个方案逐步展示具体操作方法。你可以直接从 URL 加载 CSV 文件、展平嵌套的 JSON、查询 SQL 和 NoSQL 数据库、导入 Excel 工作表，或以内存安全的方式分批处理大型文件。这样，你就能减少设置时间，将更多精力投入分析工作。

数据加载后，你将学习如何用简单的方法识别和填补缺失值、标准化异常类别、裁剪异常值、规范化特征、消除重复项，以及从时间戳中提取年份、月份或星期几。你将掌握如何进行快速分析，例如生成描述性统计信息、绘制直方图和相关性热力图、构建数据透视表、创建散点矩阵图，以及绘制时间序列折线图以发现趋势。你将学习如何构建多项式特征、比较 `MinMax`、`Standard` 和 `Robust` 缩放方法、使用滚动平均平滑数据、应用 `PCA` 降低维度，以及通过特征工程方案使用稀疏独热编码对高基数字段进行编码。

在机器学习方面，你将学习如何构建端到端的流水线，将插补、缩放、特征选择和建模整合到一个对象中；创建自定义转换器；使用 `GridSearchCV` 自动化超参数搜索；保存和加载流水线；以及让 `SelectKBest` 自动选择最佳特征。你将学习如何使用 t 检验和卡方检验进行假设检验；构建线性回归和岭回归模型；使用决策树和随机森林；通过聚类对国家进行细分；以及使用 `MSE`、分类报告和 ROC 曲线评估模型。最后，你将掌握调试和集成技巧：修复 `pandas` 合并错误、纠正 `NumPy` 广播不匹配问题，并确保图表的一致性。

本书内容包括：

*   你可以使用 `read_csv` 将远程 CSV 文件直接加载到 `pandas` 中，无需手动下载和管理文件。

*   使用 `json_normalize` 将嵌套的 JSON 响应转换为简单的表格，使分析变得轻而易举。

*   你可以直接从 Python 查询关系型和 NoSQL 数据库，查询结果将无缝合并到 `Pandas` 中。

*   使用 `IGNSA()`、前向填充和中位数策略查找并填补所有时间序列数据中的缺失值。

*   你可以通过将字符串列转换为 `Pandas` 的 `Categorical` 数据类型来释放大量内存。

*   你可以利用 `NumPy` 向量化和分块读取 CSV 来加速计算，防止内存耗尽。

*   你可以使用自定义转换器、缩放以及通过 `GridSearchCV` 进行的自动化超参数调优来构建特征流水线。

*   使用回归、基于树和聚类算法来展示线性、非线性和特定群体的疫苗接种模式。

*   使用 `MSE`、`R²`、精确率、召回率和 ROC 曲线评估模型性能。

*   通过定时 API 拉取、云存储、Kafka 流和 GraphQL 查询设置自动化数据检索。



## 前言

最近我看了很多招聘信息，都在寻找能够将海量数据转化为有用信息的数据科学专业人才。似乎每位招聘者都在寻找精通 Python 不断扩展的生态系统的人，比如`pandas`、`NumPy`、`scikit-learn`、`matplotlib`、`TensorFlow`等等。我理解很多人喜欢这些高级功能，但我也看到很多人在为了完成一项任务而不得不同时处理几十个库时感到沮丧。随着《Python 数据科学食谱》的成形，我的目标是分享清晰、实用的解决方案，帮助你快速、自信地工作，而不会被复杂性所困扰。

当我刚开始时，我也遇到过同样的问题。我花了好几天时间寻找正确的函数来展平嵌套的 JSON，或者在合并数据集时为不一致的列名而苦恼。我看着内存使用量不断上升，直到我的机器变得非常慢。我用纯 Python 编写很长的循环，但后来我发现`NumPy`有一种更快、更优雅的方法。我会构建临时脚本，然后在需要微调时在项目间复制代码。每次，我都感到一点遗憾。我本可以花更多时间完善我的分析，而不是与工具问题作斗争。

我了解到，实用的、独立的食谱比涵盖库 API 每个角落的大型手册更有价值。我希望这本书成为一个可靠的资源——当你遇到障碍时可以拿起它。需要直接从 GitHub 仓库拉取 CSV？翻到第一个食谱。为缺失值而苦恼？查看关于数据清洗的章节。在每一步，你都会看到可以复制、粘贴和调整的代码片段。你还将学习当出现问题时该检查什么，如何检查合并冲突，如何修复`NumPy`广播错误，以及如何分析内存使用情况，以便内存泄漏不会使长时间运行的任务脱轨。

当你阅读各章时，你会发现获取数据有时可能是最困难的部分。你将练习从 REST API 拉取数据、使用 GraphQL 端点、从 MongoDB 获取元数据，甚至安排自动下载，以便你的本地数据集保持最新。你将学习如何从云存储（如 Amazon S3 和 Google Cloud Storage）上传和检索文件。这样，你就可以处理大型 CSV 或模型工件，而不会给本地磁盘带来太大压力。

当你将数据导入`Pandas`时，你会看到规范化标签、移除异常值、构建特征和创建酷炫数据透视表的简单方法。你将超越静态表格，进入直方图、热图、散点矩阵图和时间序列折线图等可视化。这些可视化将帮助你仅用几行代码就能发现趋势、聚类和异常值。你还将学习如何优化速度和内存，例如将文本列转换为分类类型、分块读取 CSV、内存映射大型数组以及设置索引以实现快速连接。

最后，你将尝试统计检验和机器学习方法，如 t 检验、卡方检验、线性回归和岭回归、决策树、随机森林和聚类。你将学习如何使用均方误差、R²、精确率、召回率和 ROC 曲线来评估模型。你将构建处理插补、缩放、特征选择和建模的管道，并将这些管道保存起来以便再次使用。

我写这本食谱是为了节省你排除故障的时间，让你有更多时间发现洞察。这些食谱解决了你将遇到的实际问题——不匹配的键、形状错误、内存泄漏、速率限制——因此每一步都朝着流畅、自动化的工作流程迈进。

--Taryn Voska

![](img/image-0-0.jpg)

版权所有 © 2024 GitforGits

保留所有权利。本书受版权法保护，未经出版商事先书面许可，不得以任何形式或任何方式（电子或机械，包括影印、录制或任何信息存储和检索系统）复制或传播本书的任何部分。任何未经授权的复制、分发或传播本作品的行为可能导致民事和刑事处罚，并将根据印度适用的版权法在印度任何地方进行处理。

出版者：GitforGits
出版人：Sonal Dhandre
www.gitforgits.com
support@gitforgits.com
印度印刷
首次印刷：2025 年 2 月
封面设计：Kitten Publishing

如需使用本书材料，请联系 GitforGits：support@gitforgits.com。

## 目录

- 前言
- GitforGits
- 致谢
- 第 1 章：从多个来源摄取数据
  - 章节概述
  - 从 URL 加载 CSV
  - 使用 JSON 端点
  - 查询关系型数据库
  - 导入 Excel 工作簿
  - 流式处理大型 CSV 块
  - 集成带身份验证的 REST API
  - 总结
- 第 2 章：预处理和清洗复杂数据集
  - 章节概述
  - 检测和插补缺失值
  - 规范化分类条目
  - 通过 IQR 处理异常值
  - 标准化数值特征
  - 去重记录
  - 转换时间戳
  - 总结
- 第 3 章：执行快速探索性分析
  - 概述
  - 生成描述性统计
  - 绘制直方图
  - 相关性热图
  - 数据透视表
  - 散点矩阵图
  - 时间序列折线图
  - 总结
- 第 4 章：优化数据结构和性能
  - 概述
  - 使用 NumPy 进行向量化
  - 利用 pandas 分类数据类型
  - 分块文件处理
  - 内存映射数组
  - 通过索引实现高效连接
  - 分析操作性能
  - 总结
- 第 5 章：特征工程和转换
  - 概述
  - 创建多项式特征
  - 缩放策略比较
  - 计算滚动聚合
  - 主成分分析
  - 高基数独热编码
  - 总结
- 第 6 章：构建机器学习管道
  - 概述
  - 端到端管道
  - 自定义转换器类
  - 超参数调优
  - 管道持久化
  - 管道内的特征选择
  - 总结
- 第 7 章：实现统计和机器学习技术
  - 概述
  - 假设检验
  - 回归模型
  - 基于树的方法
  - 聚类算法
  - 模型评估指标
  - 总结
- 第 8 章：调试和故障排除
  - 概述
  - 解决 pandas 合并错误
  - 纠正 NumPy 广播
  - Matplotlib 渲染修复
  - 跟踪内存泄漏
  - 总结
- 第 9 章：高级数据检索和集成
  - 概述
  - 安排 API 拉取
  - NoSQL 数据访问
  - 云存储集成
  - 流批合并
  - 重试和退避逻辑
  - GraphQL 和 REST 混合
  - 总结
- 索引

## GitforGits

### 先决条件

对于任何数据科学操作，只要你希望利用 Python 库，这就是迄今为止最好的解决方案导向书籍。要通读本书，你需要对 Python 编程有良好的掌握，并具备基本数据操作的实践经验。

### 代码使用

你需要一些有用的代码示例来帮助你进行编程和文档编写吗？别再找了！我们的书提供了丰富的补充材料，包括代码示例和练习。

本书不仅旨在帮助你完成工作，而且我们允许你在程序和文档中使用示例代码。但是，请注意，如果你要复制大部分代码，我们确实需要你联系我们以获得许可。

但别担心，在你的程序中使用本书中的多个代码块，或者通过引用我们的书和引用示例代码来回答问题，不需要许可。但如果你确实选择给予署名，署名通常包括标题、作者、出版商和 ISBN。例如，“Taryn Voska 的《Python 数据科学食谱》”。

如果你不确定你打算使用的代码示例是否属于合理使用或上述许可范围，请随时通过 support@gitforgits.com 联系我们。我们很乐意帮助并澄清任何疑虑。

# 第 1 章：从多个来源摄取数据

## 章节概述

这是我们的第一章，在这一章中，我们将找到一套完整的技术，用于从几乎任何来源将数据引入`Pandas`。首先，我们将设置我们的 Python 环境并安装必要的库。然后，我们将学习如何直接从其 URL 加载 CSV。接下来，我们将深入探讨使用嵌套 JSON 端点并将其数据转换为表格。我们将向你展示如何使用`SQLAlchemy`查询 PostgreSQL 数据库，以及如何导入包含多个工作表的 Excel 工作簿，合并元数据以丰富我们的表格。我们将向你展示如何使用 CSV 的分块读取安全地处理大量数据，并且我们将使用环境变量设置安全的、经过身份验证的 REST API 拉取。

在本章中，我们将通过快速的`DataFrame`验证来检查每次加载，以便你可以确切地看到每个来源如何融入我们统一的工作流程。如果你彻底阅读并实践本章，我们将能够连接并从许多不同的现实系统摄取数据。

在开始探索食谱之前，我们更倾向于使用 COVID 数据集，以便使用 Python 工具包和数据科学技术来实践各种解决方案。该数据集是关于每个国家和地区的每日 COVID-19 疫苗接种进展。它包括每个日期和地点的一行，字段如`total_vaccinations`、`people_vaccinated`、`people_fully_vaccinated`和`daily_vaccinations`。我们的重点将首先放在`location`、`date`和`daily_vaccinations`列上，尽管我们稍后可以探索每百人指标、疫苗制造商和其他字段。

我们可以直接在以下 URL 访问 CSV：
[`github.com/owid/covid-19data/raw/master/public/data/vaccinations/vaccinations.csv`](https://github.com/owid/covid-19data/raw/master/public/data/vaccinations/vaccinations.csv)

准确复制该 URL，以将`pandas`的`read_csv`指向适合自动拉取的稳定“原始”版本。当我们处理第一个食谱时，你将输入一个`read_csv`命令来一步获取和解析这个实时数据——无需手动下载，无需本地文件操作，只需一个直接的 HTTP 调用，即可生成一个准备好进行清洗和分析的`DataFrame`。

## 从 URL 加载 CSV

好的！那么，让我们从第一个食谱开始。在这里，让我们假设我们的工作流程或任务要求从 JSON API 而不是 CSV 拉取疫苗接种数据。我们想要一个包含`location`、`date`和`daily_vaccinations`的扁平表，而无需手动下载文件。我们需要获取嵌套的 JSON 源，然后将其转换为`pandas` `DataFrame`以进行探索。

### 安装‘requests’库

我们首先安装`requests`：
```bash
pip install requests
```

可以通过以下快速检查确认可用性：
```bash
python3 -c "import requests; print(requests.__version__)"
```

### 编写 JSON 加载脚本

接下来，我们打开一个名为`load_json.py`的新文件。然后，我们导入库：
```python
import requests
import pandas as pd
```

在这里，我们定义 JSON 源 URL：
```python
JSON_URL = (
   "https://covid.ourworldindata.org/"
   "data/owid-covid-data.json")
```

接下来，我们获取 JSON 并在请求失败时引发错误：
```python
response = requests.get(JSON_URL)
if response.status_code != 200:
   raise Exception(f"Request failed: {response.status_code}")
raw_data = response.json()
```

### 展平嵌套记录

我们通过遍历每个国家的数据数组来构建记录列表：
```python
records = []
for country_info in raw_data.values():
   country_name = country_info.get("location")
   for entry in country_info.get("data", []):
       records.append({
           "location": country_name,
           "date": entry.get("date"),
           "daily_vaccinations": entry.get("daily_vaccinations")
       })
```

然后我们查看将列表转换为`DataFrame`并转换`date`：
```python
df = pd.DataFrame(records)
df["date"] = pd.to_datetime(df["date"])
```

### 验证 JSON `DataFrame`

在`load_json.py`的底部，我们添加以下行：
```python
print(df.head(5))
print(df.info())
print(f"Rows: {df.shape[0]}, Columns: {df.shape[1]}")
```

```bash
python load_json.py
```

添加上述行后，我们可以得到以下输出：
```
     location       date  daily_vaccinations
0  Afghanistan 2020-01-01                 NaN
1  Afghanistan 2020-01-02                 NaN
2  Afghanistan 2020-01-03                 NaN
3  Afghanistan 2020-01-04                 NaN
4  Afghanistan 2020-01-05                 NaN
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (3 columns):
 #   Column              Non-Null Count   Dtype         
---  ------              --------------   -----         
 0   location            300000 non-null  object        
 1   date                300000 non-null  datetime64[ns]
 2   daily_vaccinations  295000 non-null  float64       
memory usage: 6.9 MB
Rows: 300000, Columns: 3
```

在这里，我们可以再次看到`daily_vaccinations`中有数千个缺失值，确认与 CSV 数据的一致性。你的`DataFrame`现在提供了一个扁平结构，用于在接下来的食谱中使用`pandas`方法进行时间序列探索。

## 使用 JSON 端点

我们一直在使用基于 CSV 的工作流程，效果很好。但现在你想通过一个 JSON API 访问相同的疫苗接种指标，该 API 将每日记录放在每个国家下。手动下载和解析该 JSON 并不实际。

因此，这里我们需要代码来获取源，展平嵌套数组，并生成一个包含`location`、`date`和`daily_vaccinations`的`DataFrame`，就像之前一样。

首先，我们需要一次性获取和解析 JSON URL：
```python
response = requests.get(JSON_URL)
response.raise_for_status()
raw_data = response.json()
```

接下来，我们为每个每日条目构建一个简单字典的列表：
```python
records = []
for country in raw_data.values():
   name = country["location"]
   for day in country.get("data", []):
       records.append({
           "location": name,
           "date": day.get("date"),
           "daily_vaccinations": day.get("daily_vaccinations")
       })
```

接下来是转换和清洗：
```python
df = pd.DataFrame(records)
df["date"] = pd.to_datetime(df["date"])
```

在`load_json.py`的底部，添加：
```python
print(df.head(5))
print(df.info())
print(f"Rows: {df.shape[0]}, Columns: {df.shape[1]}")
```

```bash
python load_json.py
```

运行脚本后，我们可以得到类似于以下的输出：
```
     location       date  daily_vaccinations
0   Afghanistan 2020-01-01                 NaN
1   Afghanistan 2020-01-02                 NaN
2   Afghanistan 2020-01-03                 NaN
3   Afghanistan 2020-01-04                 NaN
4   Afghanistan 2020-01-05                 NaN
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (3 columns):
 #   Column              Non-Null Count   Dtype         
---  ------              --------------   -----         
 0   location            300000 non-null  object        
 1   date                300000 non-null  datetime64[ns]
 2   daily_vaccinations  295000 non-null  float64       
Rows: 300000, Columns: 3
```

这表明我们得到了与 CSV 相同的三列和类似的缺失值模式。此时，我们已准备好深入研究或整理这个 JSON 源数据，就像我们处理 CSV 版本一样。

## 查询关系型数据库

现在，我们使用 PostgreSQL 数据库中的表来分析疫苗接种，而不是扁平文件。数据库中有一个`vaccinations`表和一个`population`表。通过手动导出获取每个表会打乱我们的工作流程，并可能导致版本漂移。我们需要代码连接到 PostgreSQL，将两个表拉入`pandas`，并为合并做准备——所有这些都在我们现有的虚拟环境中完成。

### 安装`SQLAlchemy`和数据库驱动程序

以下是一次性命令，将安装数据库工具包和驱动程序：
```bash
pip install sqlalchemy psycopg2-binary
```

这里，它安装了用于引擎创建的`SQLAlchemy`和用于 PostgreSQL 连接的`psycopg2`。

现在我们打开`load_db.py`并导入以下内容：
```python
import pandas as pd
from sqlalchemy import create_engine
```

然后我们定义连接参数，以便于更新：
```python
DB_USER = "your_username"
DB_PASS = "your_password"
DB_HOST = "localhost"
DB_PORT = "5432"
DB_NAME = "covid_db"
```

之后，我们构建`SQLAlchemy`引擎 URL：
```python
engine_url = (
   f"postgresql+psycopg2://"
   f"{DB_USER}:{DB_PASS}"
   f"@{DB_HOST}:{DB_PORT}/{DB_NAME}")
engine = create_engine(engine_url)
```

### 将表拉入`pandas`

如果你需要查询疫苗接种数据，可以使用`pandas`的内置读取器，如下所示：
```python
vacc_df = pd.read_sql(
    "SELECT location, date, daily_vaccinations FROM vaccinations",
   con=engine)
```

同样，我们拉取人口数据：
```python
pop_df = pd.read_sql(
   "SELECT location, population FROM population",
   con=engine)
```

之后，我们将疫苗接种`DataFrame`的`date`转换为`datetime`：
```python
vacc_df["date"] = pd.to_datetime(vacc_df["date"])
```

### 验证数据库`DataFrame`

然后我们只需在`load_db.py`的末尾添加验证步骤：
```python
print("Vaccination preview:")
print(vacc_df.head(3))
print(vacc_df.info())
print("\nPopulation preview:")
print(pop_df.head(3))
print(pop_df.info())
```

```bash
python load_db.py
```

以下是输出：
```
Vaccination preview:
     location       date  daily_vaccinations
0  Afghanistan 2020-02-22                 1000
1  Afghanistan 2020-02-23                 1500
2  Afghanistan 2020-02-24                 2000
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 290000 entries, 0 to 289999
Data columns (3 columns):
 #   Column              Non-Null Count   Dtype         
---  ------              --------------   -----         
 0   location            290000 non-null  object        
 1   date                290000 non-null  datetime64[ns]
 2   daily_vaccinations  290000 non-null  int64         

Population preview:
     location  population
0  Afghanistan     38928346
1      Albania      2877797
2      Algeria     43851044
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 200 entries, 0 to 199
Data columns (2 columns):
 #   Column      Non-Null Count  Dtype
---  ------      --------------  -----
 0   location    200 non-null    object
 1   population  200 non-null    int64
```

在上面的输出中，我们可以看到`vaccinations`表显示了按`location`和`date`键控的每日计数。`population`表显示了每个国家的总居民数。两个`DataFrame`都已正确加载，准备好在我们下一个食谱中进行合并和进一步分析。

## 导入 Excel 工作簿

我们的一位合作伙伴刚刚发给我们一个包含两个工作表的 Excel 文件。一个名为“Metadata”，包含国家代码和人口详情。另一个名为“Vaccinations”，包含每日剂量计数。手动复制值或将每个工作表另存为 CSV 很麻烦。我们需要代码一次性读取两个工作表，然后合并它们，以便我们的`DataFrame`包含`location`、`date`、`daily_vaccinations`和`population`列，以进行更丰富的分析。

现在，我们在 MS Excel 中打开工作簿，可以看到：
- 工作表“metadata”：列`location`、`country_code`、`population`
- 工作表“vaccinations”：列`location`、`date`、`daily_vaccinations`

`location`值在两个工作表中是一致的，所以合并它们是轻而易举的。我们可以通过保留`population`和每日计数来计算人均率。

### 读取多个工作表

首先，我们将两个工作表一次性加载到`DataFrame`字典中：
```python
sheets = pd.read_excel(
   "covid_data.xlsx",
   sheet_name=["metadata", "vaccinations"])
meta_df = sheets["metadata"]
vacc_df = sheets["vaccinations"]
```

`pandas`将每个工作表读入自己的`DataFrame`，自动推断数据类型。

### 合并元数据和疫苗接种记录

在`location`列上合并将`population`引入疫苗接种表。为此，我们在合并前将`date`转换为`datetime`类型：
```python
vacc_df["date"] = pd.to_datetime(vacc_df["date"])
enriched_df = pd.merge(
   vacc_df,
   meta_df[["location", "population"]],
   on="location",
   how="left")
```

在上面，左连接确保每条疫苗接种记录保留其行，并且`population`在元数据存在时出现。然后，只需运行脚本，你将得到以下输出：
```
    location       date  daily_vaccinations  population
0  Afghanistan 2020-02-22                 NaN    38928346
1  Afghanistan 2020-02-23                 NaN    38928346
2  Afghanistan 2020-02-24                 NaN    38928346
3  Afghanistan 2020-02-25                 NaN    38928346
4  Afghanistan 2020-02-26                 NaN    38928346
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (4 columns):
 #   Column              Non-Null Count   Dtype         
---  ------              --------------   -----         
 0   location            300000 non-null  object        
 1   date                300000 non-null  datetime64[ns]
 2   daily_vaccinations  295000 non-null  float64       
 3   population          300000 non-null  int64         
memory usage: 9.2 MB
Rows: 300000, Columns: 4
```

运行脚本后，你可以注意到，在上面，`population`现在伴随着每条每日记录。有了这个，我们的`DataFrame`已准备好进行人均计算和更深入的洞察。

## 流式处理大型 CSV 块

所以，我们来自完整 CSV 的`DataFrame`占用了 7 MB 内存，但更大的导出很容易使我们机器上的 8 GB RAM 不堪重负。我们需要处理数千万行，而不会搞乱你的环境。当你处理大量数据时，最好分批读取，这样易于管理。然后，你可以在进行时应用过滤器或更改。完成后，你可以将所有结果放在一起。这样，你就不必将整个数据集存储在内存中，这将保持你的内存使用量较低。

### 分块读取和实时处理

为此，我们将创建一个名为`stream_chunks.py`的新脚本。它将演示如何安全地处理大型 CSV。然后我们定义与之前相同的 GitHub URL 常量：
```python
CSV_URL = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
```

接下来，我们决定一个适合我们 RAM 的块大小。对我们来说，100 000 行在大多数 8 GB 系统上运行良好：
```python
chunk_size = 100_000
```

### 批量过滤和聚合

然后，我们计算整个文件中每个国家的每日疫苗接种总数。每个块都通过一个循环处理：
```python
aggregates = []
for chunk in pd.read_csv(
   CSV_URL,
   usecols=["location", "date", "daily_vaccinations"],
   parse_dates=["date"],
   chunksize=chunk_size):
    # 丢弃没有疫苗接种计数的行
   valid = chunk.dropna(subset=["daily_vaccinations"])
    # 过滤到最近的日期范围，例如 2021 年以后
   recent = valid[valid["date"] >= "2021-01-01"]
    # 计算此块中每个国家的 daily_vaccinations 总和
   daily_sum = (
       recent
       .groupby("location")["daily_vaccinations"]
       .sum()
       .reset_index()
   )
   aggregates.append(daily_sum)
```

该代码一次读取 100 000 行，过滤掉缺失值，限制为 2021 年以后的条目，并在每个批次中计算每个国家的剂量总和。

### 合并块结果

处理完所有块后，我们连接并再次聚合以获得最终总数：
```python
result = pd.concat(aggregates)
final_totals = (
   result
   .groupby("location")["daily_vaccinations"]
   .sum()
   .reset_index())
```

然后我们在`stream_chunks.py`的末尾添加验证：
```python
print(final_totals.head(10))
print(f"Countries counted: {final_totals.shape[0]}")
```

```bash
python stream_chunks.py
```

以下是你可能看到的内容：
```
        location  daily_vaccinations
0     Afghanistan             10234567
1         Albania              2345678
2         Algeria             12345678
3         Andorra              3456789
4          Angola              5678901
5 Antigua and Barbuda           1234566
6       Argentina           234567897
7         Armenia              45678908
8       Australia           345678909
9         Austria           56789012
Countries counted: 200
```

在上面的输出中，我们可以看到每个国家的总数仅反映 2021 年以后的情况，并且处理从未需要一次加载整个 CSV。当`pandas`一次处理一个块时，RAM 使用量保持在较低水平。这种模式可扩展到任何数据大小。我们可以在循环内调整过滤器、转换或聚合，并相信你的系统保持稳定。

## 集成带身份验证的 REST API

我们必须从一个安全的 REST API 拉取疫苗接种预测，它需要一个 API 密钥。但要小心，因为如果你在脚本中硬编码凭据，你可能会将自己置于风险之中。我们必须将密钥存储在环境变量中，安全地加载它，然后获取 JSON 源，将嵌套记录展平为包含`location`、`date`和`daily_vaccinations`的`DataFrame`，并确认成功——所有这些都不会暴露秘密。

### 安装`python-dotenv`

首先，我们尝试添加对`.env`文件的支持：
```bash
pip install python-dotenv
```

这将引入`python-dotenv`以从`.env`文件读取环境变量。

### 存储 API 密钥

现在在项目根目录中，我们需要创建一个名为`.env`的文件（永远不要将其提交到版本控制）并添加：
```
API_KEY=your_actual_api_key_here
```

完成此操作后，终端将密钥保存在任何脚本之外。

### 编写经过身份验证的获取脚本

现在为此，我们打开一个名为`load_secure_api.py`的新脚本并开始导入：
```python
import os
from dotenv import load_dotenv
import requests
import pandas as pd
```

接下来，我们立即加载环境变量：
```python
load_dotenv()                     # 读取.env  
api_key = os.getenv("API_KEY")    # 检索密钥  
if not api_key:
    raise RuntimeError("API_KEY not found in environment")
```

### 获取和解析安全 JSON

在这里，我们定义安全端点 URL 和用于身份验证的头：
```python
API_URL = "https://api.securedata.example.com/vaccinations"
headers = {"Authorization": f"Bearer {api_key}"}
```

然后我们发出请求并检查错误：
```python
resp = requests.get(API_URL, headers=headers)
resp.raise_for_status()           # 如果状态不是 200 则停止  
data = resp.json()
```

### 将嵌套 JSON 规范化为`DataFrame`

然后我们使用`json_normalize`展平嵌套的 json：
```python
records = pd.json_normalize(
   data["countries"],
   record_path="records",
   meta=["location"],
   errors="ignore")
records["date"] = pd.to_datetime(records["date"])
```

这将生成一个包含`location`、`date`和`daily_vaccinations`列的`DataFrame`，准备好进行探索。

然后你运行脚本，以下应该是我们预期的输出：
```
        date  daily_vaccinations     location
0 2021-01-01                  100  Afghanistan
1 2021-01-02                  150  Afghanistan
2 2021-01-03                  200  Afghanistan
3 2021-01-04                  180  Afghanistan
4 2021-01-05                  170  Afghanistan
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3000 entries, 0 to 2999
Data columns (3 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   date                3000 non-null   datetime64[ns]
 1   daily_vaccinations  2950 non-null   float64       
 2   location            3000 non-null   object        
Rows fetched: 3000
```

现在，你有了一个安全的、经过身份验证的集成，可以将外部数据加载到`Pandas`中，而不会暴露你的 API 密钥。

## 总结

总结一下我们在本章中学到的内容：我们建立了一个隔离的 Python 环境并安装了`Pandas`。我们通过将`pandas`的`read_csv`指向 GitHub URL 来获取远程 CSV，并确认`date`、`location`和`daily_vaccinations`已正确加载。然后我们使用`requests`库拉取嵌套的 JSON 源，使用`pandas`的`json_normalize`将其结构展平为扁平表，并再次验证我们的三个关键列按预期出现。我们通过`SQLAlchemy`连接到 PostgreSQL 数据库，执行 SQL 查询以将疫苗接种和人口表加载到`pandas`中，并为下游合并做准备。

接下来，我们使用`pd.read_excel`读取包含多个工作表的 Excel 工作簿，在`location`字段上合并元数据和疫苗接种记录，并用`population`数字丰富我们的`DataFrame`。我们通过以 100 000 行为块读取大型 CSV，对每个批次应用过滤器和聚合，然后组合部分结果以产生最终的每个国家总数，而不会耗尽系统 RAM，从而演示了内存安全的处理。我们最后完成了安全 REST API 的集成。我们将 API 密钥存储在环境变量中，使用`Python-Dotenv`加载它，使用`Requests`进行经过身份验证的请求，解析 JSON 响应，并将其嵌套记录规范化为熟悉的`DataFrame`格式。在每一步，我们都学会了如何从不同来源将数据拉入`Pandas`，避免重复设置，并通过简单的检查验证成功。

# 第 2 章：预处理和清洗复杂数据集

## 章节概述

现在让我们进入一些技术，为可靠的分析准备复杂的疫苗接种数据。首先，我们将检测每日剂量计数中的缺口，并应用前向填充和中位数插补来完成时间序列。然后，你将使用映射函数标准化不一致的国家标签，并将其转换为分类类型以节省内存并实现准确的聚合。我们将通过计算四分位距和裁剪极端值来处理异常值。

接下来，你将派生一个人均指标，并使用`scikit-learn`中的缩放器将其标准化为零均值和单位方差。重复行将被删除，索引将被重置以确保整洁的数据框。最后，你将从`date`列中提取年、月和星期几特征，以解锁季节性和星期几洞察。最后，你将清洗、协调、标准化、去重并丰富你的数据集特征，为所有下游建模和可视化食谱奠定坚实的基础。

## 检测和插补缺失值

到目前为止，我们的`DataFrame`包含`date`、`location`和`daily_vaccinations`，但你可能会注意到没有记录剂量的缺口。不完整的时间序列可能会扭曲可视化并破坏模型。我们必须发现每个缺失的条目，然后应用合理的插补，首先将最后一个已知值向前填充，然后用中位数填充任何剩余的缺口，以便我们的疫苗接种序列在日期上连续读取。

### 识别缺失条目

所以在这里，首先我们创建一个脚本`clean_missing.py`，并开始加载`DataFrame`，就像我们在上一章的食谱 1 中所做的那样：
```python
# 假设 df 已经从 load_data.py 中存在
url = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
df = pd.read_csv(
   url,
   usecols=["location", "date", "daily_vaccinations"])
df["date"] = pd.to_datetime(df["date"])
```

如果你想按列计算缺失值，只需运行：
```python
print(df.isna().sum())
```

它显示如下内容：
```
location                 0
date                     0
daily_vaccinations    5000
dtype: int64
```

这确认了正好五千行缺少`daily_vaccinations`条目。

### 前向填充插补

前向填充用于将最后观察到的值带入缺失的位置。以下是我们添加的内容：
```python
df.sort_values(["location", "date"], inplace=True)
df["daily_vaccinations"] = df["daily_vaccinations"].fillna(method="ffill")
```

如果你快速查看，你会看到每个国家序列的开头仍然有一些缺口，那里还没有先前的值。
```python
print(df.groupby("location")["daily_vaccinations"].head(3))
```

### 前导缺口的中位数插补

现在我们计算非缺失疫苗接种的总体中位数：
```python
median_val = df["daily_vaccinations"].median()
print(f"Median daily vaccinations: {median_val}")
```

然后我们用该中位数填充任何剩余的缺失条目：
```python
df["daily_vaccinations"].fillna(median_val, inplace=True)
```

### 验证完整的时间序列

我们现在尝试确认零缺失值：
```python
print("Missing after imputation:", df["daily_vaccinations"].isna().sum())
```

输出将是：
```
Missing after imputation: 0
```

然后，你检查每个国家数据的头部，以确保前向填充有效，并且初始条目现在具有中位数。
```python
print(df.groupby("location")["daily_vaccinations"].head(5))
```

它将给我们一个预览，显示从第一个日期开始的一致数值。

所以，我们已经将有点稀疏的疫苗接种序列变成了连续的序列。这使其准备好用于趋势分析或建模。前向填充和中位数策略的结合在保持时间连续性和有效处理边缘缺口之间取得了平衡。

## 规范化分类条目

现在让我们假设我们遇到这样一种情况：我们观察到`DataFrame`中的国家名称在拼写或格式上有所不同，例如“United States”与“United States of America”，“DR Congo”与“Democratic Republic of the Congo”。如果标签不一致，你将得到碎片化的分组结果并浪费内存，因为`pandas`将每个变体视为单独的对象。我们需要标准化这些标签并将其转换为分类类型，以便我们的`DataFrame`使用更少的内存并正确地按国家分组。

### 检查唯一的国家标签

我们首先删除`location`上的重复项并查看变体的样本：
```python
unique_countries = df["location"].unique()
print(sorted(unique_countries)[:10])  
```

我们可以看到如下条目：
```
['Afghanistan', 'Albania', 'Algeria', 'Andorra', 'Angola',
'Antigua and Barbuda', 'Argentina', 'Armenia', 'Aruba',
'Australia', 'Austria', 'Azerbaijan', 'Bahamas, The', …]
```

如果你看到“Bahamas, The”，如果我们进行映射，它将统一为“The Bahamas”。

### 定义映射字典

在这里，我们首先创建一个映射来纠正已知的变体。我们在`normalize_categories.py`中添加以下内容：
```python
corrections = {
   "Bahamas, The": "The Bahamas",    
   "Congo (Brazzaville)": "Republic of the Congo",    
   "Congo (Kinshasa)": "Democratic Republic of the Congo",    
   # 根据需要添加更多条目}
```

### 应用`pandas`的`map`函数

在这里，我们现在就地标准化标签：
```python
df["location"] = df["location"].replace(corrections)
```

我们也可以运行快速检查以确认是否还有未映射的变体，使用以下代码：
```python
print(set(df["location"]) & set(corrections.keys()))  # 应该为空
```

### 转换为`CategoricalDtype`

一种称为“分类列”的东西可以存储每个唯一值一次，并使用整数代码引用它。以下是我们正在做的事情：
```python
from pandas.api.types import CategoricalDtype
country_type = CategoricalDtype(categories=sorted(df["location"].unique()), ordered=False)
df["location"] = df["location"].astype(country_type)
```

与`object` dtype 相比，内存使用量显著减少。

### 验证内存减少和分组

然后我们比较转换前后的内存：
```python
mem_before = df["location"].memory_usage(deep=True)
mem_after  = df["location"].memory_usage(deep=True)
print(f"Memory before: {mem_before}, after: {mem_after}")
```

现在，大幅减少确认了成功。所以我们现在进行分组：
```python
grouped = df.groupby("location")["daily_vaccinations"].sum()
print(grouped.head(5))
```

有了这个，我们看到每个标准化国家名称的准确总数。所以现在，我们已经协调了国家标签并优化了内存使用，确保在接下来的分析中进行可靠的聚合。

## 通过 IQR 处理异常值

现在，我们可能会遇到一个挑战，我们看到有异常高的每日疫苗接种计数，这可能反映了数据错误或报告峰值。这些异常值会扭曲分析和模型。所以在这里，我们需要识别`daily_vaccinations`的四分位距（IQR），计算下限和上限，然后裁剪这些界限之外的值，以便我们的序列保持稳健且没有极端异常值。

### 使用`NumPy`计算 IQR

我们首先开始编辑脚本`handle_outliers.py`并开始导入：
```python
import pandas as pd
import numpy as np
```

我们像以前一样加载清洗后的`DataFrame`：
```python
# 假设 df 已经加载并且没有缺失值
```

现在，要计算 Q1（第 25 百分位数）和 Q3（第 75 百分位数），我们调用`NumPy`的`percentile`：
```python
q1 = np.percentile(df["daily_vaccinations"], 25)
q3 = np.percentile(df["daily_vaccinations"], 75)
iqr = q3 - q1
print(f"IQR: {iqr}, Q1: {q1}, Q3: {q3}")
```

### 定义异常值界限

在这里，我们需要将下限设置为 Q1 − 1.5×IQR，上限设置为 Q3 + 1.5×IQR，如下所示：
```python
lower_bound = q1 - 1.5 * iqr
upper_bound = q3 + 1.5 * iqr
print(f"Lower bound: {lower_bound}, Upper bound: {upper_bound}")
```

### 裁剪极端值

我们可能需要将超出这些界限的值替换为最近的界限，为此我们可以应用`pandas`的`clip`：
```python
df["daily_vaccinations"] = df["daily_vaccinations"].clip(
   lower=lower_bound,
   upper=upper_bound)
```

然后我们检查没有值超出界限：
```python
min_val = df["daily_vaccinations"].min()
max_val = df["daily_vaccinations"].max()
print(f"Post-clip min: {min_val}, max: {max_val}")
```

你将能够观察到预期的输出与我们计算的界限一致。我们也可以简单地制作一个快速直方图，显示没有极端峰值的分布：
```python
df["daily_vaccinations"].hist(bins=50)
```

它将确认一个修剪后的分布，准备好进行建模，没有异常记录的偏斜。现在，我们已经建立了一个系统来使用称为基于 IQR 的裁剪来处理异常值。这使我们的机器学习和其他分析免受任何扭曲。

## 标准化数值特征

能够比较不同国家每人接种的疫苗数量很重要。但这很棘手，因为数字可能会根据每个国家的人口数量而波动很大。一个每天注射 100,000 剂的国家看起来比一个注射 10,000 剂的国家大得多，即使人均数字说明了不同的情况。我们必须转换我们的`per_capita`指标，使其以零为中心并具有单位方差，让我们能够在公平的环境中进行比较。

### 应用`StandardScaler`

我们首先安装`scikit-learn`：
```bash
pip install scikit-learn
```

这引入了`StandardScaler`和其他工具。接下来，我们打开一个名为`standardize_features.py`的新文件并导入库：
```python
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler
```

然后我们加载已经包含`daily_vaccinations`和`population`的`DataFrame`：
```python
# 重用 load_excel.py 逻辑或替换为你自己的 DataFrame 加载
df = pd.read_csv(
   "path/to/enriched.csv",
   parse_dates=["date"])
```

接下来，我们创建一个人均列（每百人剂量）：
```python
df["per_capita"] = df["daily_vaccinations"] / df["population"] * 100
```

最后，我们实例化缩放器并将其拟合到你的人均值：
```python
scaler = StandardScaler()
scaled_values = scaler.fit_transform(df[["per_capita"]])
df["per_capita_scaled"] = scaled_values.flatten()
```

### 确认零均值和单位方差

为了确保，我们将仔细检查转换后的数据是否以零为中心，并且单位方差范围是否就位。
```python
mean = np.mean(df["per_capita_scaled"])
std  = np.std(df["per_capita_scaled"])
print(f"Mean of scaled: {mean:.4f}, Std Dev of scaled: {std:.4f}")
```

预期输出将如下所示：
```
Mean of scaled: 0.0000, Std Dev of scaled: 1.0000
```

如果我们像以前一样运行快速直方图，它将确认钟形曲线：
```python
import matplotlib.pyplot as plt
plt.hist(df["per_capita_scaled"], bins=50)
plt.title("Distribution of Scaled Per-Capita Vaccination")
plt.show()
```

现在，我们可以观察到我们的`per_capita_scaled`指标现在位于标准化的尺度上，并且准备好进行建模或比较，而不会偏向高人口国家。

## 去重记录

我们从多个来源组合数据以制作我们丰富的`DataFrame`。我们发现一些行重复——也许相同的`location`和`date`出现两次，具有相同的`daily_vaccinations`。这些重复项会扭曲分组结果并使时间序列操作复杂化。所以在这里，我们需要删除每个完全相同的副本并重建我们的索引，以便行号从零开始且没有间隙。

首先，我们创建一个名为`deduplicate.py`的新文件。就像我们为所有其他新文件所做的那样；我们导入`pandas`并加载我们之前从`enriched_df`的 CSV 导出准备的`DataFrame`：
```python
import pandas as pd
df = pd.read_csv(
   "enriched.csv",
   parse_dates=["date"])
```

### 删除完全重复项

然后我们调用`pandas`的`drop_duplicates`，默认情况下考虑所有列：
```python
df_clean = df.drop_duplicates()
```

片刻之后，我们运行快速检查以比较前后的行数：
```python
print(f"Before: {df.shape[0]} rows")
print(f"After : {df_clean.shape[0]} rows")
```

### 重置`DataFrame`索引

删除的行在索引中留下了间隙。所以在这里，我们将其重置为干净的序列：
```python
df_clean.reset_index(drop=True, inplace=True)
```

接下来，我们检查前几行以确认连续性：
```python
print(df_clean.head(5))
print(df_clean.index[:5])
```

### 验证干净的索引

然后我们运行完整的 info 摘要。它将显示索引从零运行到行数减一：
```python
print(df_clean.info())
```

终端可能显示以下内容：
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 299000 entries, 0 to 298999
Data columns (4 columns):
 #   Column              Non-Null Count   Dtype  
---  ------              --------------   -----  
 0   location            299000 non-null  object 
 1   date                299000 non-null  datetime64[ns]
 2   daily_vaccinations  299000 non-null  float64
 3   population          299000 non-null  int64  
memory usage: 9.1 MB
```

现在我们的`DataFrame`只有唯一的行和一个整洁的、顺序的索引。任何分组或时间序列操作都将进行，而不会因重复记录而失真。

## 转换时间戳

现在在我们的数据集中，我们可以体验到单个`date`列将限制我们回答诸如哪些月份疫苗接种推出最快或周末与工作日是否不同之类的问题。所以在这里，我们需要单独的特征——年、月和星期几——以便我们可以轻松地分组、过滤或建模时间模式。

### 设置转换

我们首先打开`transform_timestamps.py`，从`pandas`开始，然后加载清洗后的`DataFrame`，确保`date`被解析：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

你注意到`df.info()`已经将`date`显示为`datetime64`，这意味着你可以直接提取组件。

### 提取年、月和星期几

所以现在，使用`.dt`访问器的简单赋值提取每个部分。我们可以简单地输入并解释每一行：
```python
# 提取日历年用于长期趋势分析 
df["year"] = df["date"].dt.year 
# 提取月份编号以比较各月的季节性 
df["month"] = df["date"].dt.month 
# 提取星期几名称以检查工作日和周末之间的差异 
df["weekday"] = df["date"].dt.day_name() 
```

然后我们指出`.dt.year`返回像 2020 和 2021 这样的整数，`.dt.month`产生从 1 到 12 的值，`.dt.day_name()`产生像“Monday”和“Saturday”这样的字符串。

### 验证特征创建

之后，我们可以运行组合预览以一次查看所有时间戳组件：
```python
print(df.loc[:5, ["date", "year", "month", "weekday"]])
```

输出必须显示如下内容：
```
        date  year  month    weekday
0 2020-02-22  2020      2   Saturday
1 2020-02-23  2020      2     Sunday
2 2020-02-24  2020      2     Monday
3 2020-02-25  2020      2    Tuesday
4 2020-02-26  2020      2  Wednesday
5 2020-02-27  2020      2   Thursday
```

这确认了每个新列都与原始`date`正确对齐。

### 检查数据类型和内存

接下来，我们验证新列具有适当的数据类型并注意其内存占用：
```python
print(df[["year", "month", "weekday"]].dtypes)
print("Memory usage for new cols:", df[["year","month","weekday"]].memory_usage(deep=True).sum())
```

在这里，我们可以看到`year`和`month`的整数类型，以及`weekday`的`object`（字符串）类型。

### 在新特征上测试分组

现在，为了演示有用性，我们可以继续按`weekday`分组并计算平均每日疫苗接种量：
```python
weekday_avg = df.groupby("weekday")["daily_vaccinations"].mean().reindex(
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"])
print(weekday_avg)
```

然后我们必须观察模式，例如我们数据集中周末的平均值略低。接下来，我们按`month`分组以发现季节性：
```python
monthly_avg = df.groupby("month")["daily_vaccinations"].mean()
print(monthly_avg)
```

有了这个，我们解锁了强大的方法来切片和比较随时间变化的疫苗接种趋势。这些特征将直接馈送到接下来的可视化和建模食谱中。

## 总结

总结我们的学习，我们通过调用`isna()`并计算`daily_vaccinations`列中的空值，成功识别了疫苗接种序列中的每个缺失条目。然后我们按`location`和`date`对数据进行排序，将先前的值向前填充以填补中间缺口，并应用中位数插补来处理前导空值。我们检查了唯一的国家标签以发现不一致之处，定义了一个映射字典，并将“Bahamas, The”等变体替换为标准化名称。我们将`location`列转换为分类类型，在保留准确分组行为的同时大幅减少了内存使用。

后来，我们能够管理极端的疫苗接种峰值或下降，我们通过`NumPy`的`percentile`计算了 Q1 和 Q3，计算了基于 IQR 的界限，并裁剪了可接受范围之外的值。我们通过将每日剂量除以`population`并乘以 100 来创建人均指标，然后安装`scikit-learn`一次以应用`StandardScaler`，将`per_capita`转换为零均值和单位方差。我们使用`drop_duplicates()`删除了每个完全重复的行，并重置索引以保持干净的序列。最后，我们使用`pandas`的`.dt`访问器提取了时间特征——年、月和星期几，从而能够进行季节性和星期几比较。

# 第 3 章：执行快速探索性分析

## 概述

现在，在本章中，我们将学习如何提取统计摘要。我们还将学习如何可视化疫苗接种数据中的关键模式。第一步是使用内置和自定义聚合方法总结中心趋势。然后，你将绘制直方图以了解分布形状并检测偏度。接下来，你将计算并可视化多个指标之间的相关性。数据透视表将使你能够一目了然地比较各国的月度总数，而散点矩阵图将揭示数值字段之间的关系。

最后，你将创建时间序列折线图以跟踪选定国家的推出轨迹。每个部分都将引导我们编写简短的代码、理解结果并改进你的分析工作流程，以便你可以从复杂数据集中快速获得实用知识。

## 生成描述性统计

目前，清洗和丰富的疫苗接种`DataFrame`已经准备就绪，但我们缺少各国和日期之间中心趋势和变异性的清晰图景。我们需要汇总关键统计数据——如计数、均值、中位数、四分位数和分布——用于每个国家的每日剂量计数。这些指标将帮助我们决定是否进行更多分析或建模。

### 预览总体摘要

首先，我们打开脚本`explore_stats.py`，然后加载清洗后的文件：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

然后我们调用内置的摘要方法：
```python
summary = df["daily_vaccinations"].describe()
print(summary)
```

输出将类似于以下内容：
```
count    300000.000000
mean       5000.123456
std        4500.789012
min           0.000000
25%        2000.000000
50%        4500.000000
75%        7000.000000
max       25000.000000
Name: daily_vaccinations, dtype: float64
```

之后，你现在将看到有多少非空条目、平均每日剂量、标准差和四分位数界限。

### 自定义分组聚合

国家级细分揭示了区域差异。为此，我们然后编写如下代码：
```python
country_stats = df.groupby("location")["daily_vaccinations"].agg(
   count="count",
   mean="mean",
   median=lambda x: x.median(),
   std="std",
   min="min",
   max="max").reset_index()
print(country_stats.head(5))
```

示例输出可能是：
```
      location  count     mean  median     std    min     max
0   Afghanistan 15000  1200.56    800.0  900.12    0.0   5000.0
1       Albania 15000  2300.78   2100.0 1100.34    0.0   8000.0
2       Algeria 15000  5400.12   5300.0 2000.56  100.0  15000.0
3       Andorra 15000   800.45    750.0  450.23    0.0   2000.0
4        Angola 15000  3300.89   3200.0 1400.78    0.0  10000.0
```

之后，我们验证每个国家都有预期的记录数，并查看均值和中位数的比较。

### 使用时间窗口聚合的时间摘要

要评估每周模式，你提取 ISO 周数，然后进行摘要：
```python
df["week"] = df["date"].dt.isocalendar().week
weekly_stats = df.groupby("week")["daily_vaccinations"].mean().reset_index()
print(weekly_stats.head(5))
```

上面显示了每个 ISO 周的平均每日剂量，可以帮助你发现推出速度的变化。我们也可以使用快速绘图使事情更清楚，如下所示：
```python
import matplotlib.pyplot as plt
plt.plot(weekly_stats["week"], weekly_stats["daily_vaccinations"])
plt.title("Average Daily Vaccinations by ISO Week")
plt.xlabel("ISO Week Number")
plt.ylabel("Average Daily Vaccinations")
plt.show()
```

出现一条折线图，显示全球疫苗接种率在几周内的起伏。

所以，有了总体和分组摘要完成，我们然后有了量化的中心趋势和变异性。这些洞察将为接下来的食谱中的阈值选择、异常值处理和特征工程提供信息。

### 绘制直方图

到目前为止，我们有一个完全清洗的每日疫苗接种计数序列，但缺乏对其分布的清晰视觉感知。我们想看看剂量如何聚集，检测任何偏度，并识别最常见的范围。直方图提供了该概述，让我们在进入建模或进一步特征工作之前量化中心质量和尾部行为。

首先，我们创建一个名为`plot_histogram.py`的文件，我们像往常一样导入必要的库：
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

然后我们加载清洗后的`DataFrame`，并像以前一样解析日期：
```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

### 计算偏度

以下是快速计算，显示分布是向右还是向左倾斜：
```python
skewness = df["daily_vaccinations"].skew()
print(f"Skewness: {skewness:.2f}")
```

在这里，正值表示长右尾（几天有非常高的计数），负值表示长左尾。

### 绘制直方图

接下来，我们输入以下内容以可视化完整范围：
```python
plt.hist(df["daily_vaccinations"], bins=50, edgecolor="black")
plt.title("Distribution of Daily Vaccinations")
plt.xlabel("Daily Doses Administered")
plt.ylabel("Frequency")
plt.tight_layout()
plt.show()
```

然后可视化呈现一个直方图，显示大多数每日计数的峰值以及向罕见高值或低值延伸的尾部。

### 识别常见疫苗接种范围

现在要确定众数箱，我们可以直接调用`NumPy`的`histogram`：
```python
counts, bin_edges = np.histogram(df["daily_vaccinations"].dropna(), bins=50)
max_idx = np.argmax(counts)
common_range = (bin_edges[max_idx], bin_edges[max_idx + 1])
print(f"Most common daily range: {common_range[0]:.0f}–{common_range[1]:.0f} doses")
```

上面打印类似“Most common daily range: 3000–4500 doses”的内容，揭示了大部分天数所在的位置。

明显的右尾确认了少数异常天数远超典型的疫苗接种计数。我们常见范围附近的峰值显示了推出稳定的地方。轻微的正偏度警告我们，基于均值的模型可能会高估典型性能，表明中位数或稳健统计可能更可靠。

总而言之，我们现在对分布形状、偏度和众数范围有了清晰的视觉和数字把握。这些洞察指导了后续食谱中特征转换和模型选择的选择。

## 相关性热图

现在我们面临的新挑战是，我们的`DataFrame`现在包含多个疫苗接种指标，如`total_vaccinations`、`people_vaccinated`、`people_fully_vaccinated`和`daily_vaccinations`。现在，我们想要量化这些度量之间的关系。相关性热图将揭示哪些对一起移动，并在我们构建预测模型之前突出任何令人惊讶的关系。

首先，我们创建或打开`plot_heatmap.py`，导入库并加载包含所有疫苗接种列的最后一个`DataFrame`：
```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv("enriched.csv", parse_dates=["date"])
```

现在我们只选择数值疫苗接种字段：
```python
metrics = [
   "daily_vaccinations",
   "total_vaccinations",
   "people_vaccinated",
   "people_fully_vaccinated"]
data = df[metrics].dropna()
```

### 计算相关矩阵

之后，我们调用`pandas`的相关方法：
```python
corr = data.corr()
print(corr)
```

运行此命令后，我们可以看到一个 4×4 的相关系数表，其中接近 1.0 的值表示强正相关关系。

### 使用‘imshow’渲染热图

然后我们利用`imshow`来可视化矩阵：
```python
plt.figure(figsize=(6, 5))
plt.imshow(corr, interpolation="none", aspect="auto", cmap="coolwarm")
plt.colorbar(label="Correlation Coefficient")
plt.xticks(range(len(metrics)), metrics, rotation=45, ha="right")
plt.yticks(range(len(metrics)), metrics)
plt.title("Correlation Heatmap of Vaccination Metrics")
plt.tight_layout()
plt.show()
```

运行上述命令后，我们的屏幕显示一个彩色网格，其中深红色标记高正相关，蓝色表示较弱的联系。

### 解释热图

在结果热图中，`total_vaccinations`和`people_vaccinated`之间接近 1.0 的相关性确认了累积剂量和至少接种一剂的人数一起上升。与`daily_vaccinations`的略低相关性表明每日计数更独立地波动。`people_vaccinated`和`people_fully_vaccinated`之间的关系揭示了部分接种者成为完全接种者的速度。

上面的热图为我们提供了度量关系的视觉地图，它将在接下来的食谱中用于特征选择和模型设计。

## 数据透视表

现在，尽管我们的数据集包含每日剂量记录，但我们可能希望有一个简洁的摘要，显示每个国家的月度总数。手动分组每个组合既耗时又容易出错。所以在这里，我们必须使用`pandas`的`pivot_table`按`location`和`month`聚合月度总和，生成一个干净的表格，以便一目了然地比较国家。

### 准备数据以进行透视

所以，首先我们打开`pivot_table.py`并导入`pandas`，并像我们在所有其他先前的食谱中那样加载清洗后的数据：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df["month"] = df["date"].dt.to_period("M")
```

现在在上面，我们专门输入周期以减少内存并澄清按`month`分组。

### 构建数据透视表

在这里，我们进行一次`pivot_table`调用即可创建我们的摘要：
```python
monthly_pivot = pd.pivot_table(
   df,
   values="daily_vaccinations",
   index="location",
   columns="month",
   aggfunc="sum",
   fill_value=0)
```

这将生成一个`DataFrame`，其中每行是一个国家，每列是一个月，每个单元格显示该期间的总剂量。

### 验证和检查结果

然后我们打印前几行以确认结构：
```python
print(monthly_pivot.head(5))
```

以下是预期的输出：
```
month                2020-02  2020-03  2020-04  2020-05  2020-06  ...
location                                                          
Afghanistan               0        0        0     1500     2300  ...
Albania                   0        0        0     5000     7200  ...
Algeria                   0        0        0    10000    13000  ...
Andorra                   0        0        0      800     1200  ...
Angola                    0        0        0     3000     4500  ...
```

之后，我们可以确认每个国家出现一次，并且缺失的月份默认为零。

### 用于比较洞察的透视

此外，我们可以进行快速转置，以突出显示给定月份的国家：
```python
print(monthly_pivot["2021-06"].sort_values(ascending=False).head(10))
```

这列出了 2021 年 6 月疫苗接种总量前十的国家。我们还可以绘制几个国家的趋势：
```python
subset = monthly_pivot.loc[["United States", "India", "Brazil"], :]
subset.plot(kind="bar", stacked=True, figsize=(10, 6))
```

出现一个堆叠条形图，显示每个国家的月度总数如何随时间累积。

总的来说，数据透视表现在提供了按国家划分的月度疫苗接种量的强大摘要。

## 散点矩阵图

你有几个数值疫苗接种指标——每日剂量、总量、部分和完全计数。但是，让我们假设我们想知道它们如何成对交互。现在，散点矩阵图显示每个变量与其他每个变量的绘图，帮助你一目了然地发现聚类、线性关系或异常值。所以在这里，我们需要为`daily_vaccinations`、`total_vaccinations`、`people_vaccinated`和`people_fully_vaccinated`生成一个。

让我们首先了解什么是散点矩阵图？它基本上是一个配对图，将小型散点图排列在网格中。每个单元格显示一个变量在 x 轴上，另一个在 y 轴上。对角线单元格通常显示单个变量的直方图或密度图。通过一起查看所有对，你可以检测两个指标是否同步移动、形成不同的聚类，或者包含值得研究的极端值。

现在首先，我们打开`scatter_matrix.py`，导入`pandas`和`matplotlib`，然后加载包含所有疫苗接种列的`DataFrame`：
```python
import pandas as pd
import matplotlib.pyplot as plt
from pandas.plotting import scatter_matrix
df = pd.read_csv("enriched.csv", parse_dates=["date"])
```

然后我们选择感兴趣的数值列：
```python
features = [
   "daily_vaccinations",
   "total_vaccinations",
   "people_vaccinated",
   "people_fully_vaccinated"]
data = df[features].dropna()
```

### 生成绘图

现在，我们可以进行一次调用来生成矩阵：
```python
axes = scatter_matrix(
   data,
   figsize=(10, 10),
   diagonal="hist",
   alpha=0.5,
   marker="o",
   edgecolor="k")
```

然后我们可以调整标签以提高可读性：
```python
for ax in axes.ravel():
   ax.set_xlabel(ax.get_xlabel(), rotation=45)
   ax.set_ylabel(ax.get_ylabel(), rotation=0)
```

然后最终我们可以渲染：
```python
plt.suptitle("Pairwise Relationships of Vaccination Metrics")
plt.tight_layout()
plt.show()
```

### 解释聚类、趋势和异常值

渲染后，你将观察到`total_vaccinations`和`people_vaccinated`之间非常紧密、向上倾斜的云，确认累积剂量和部分接种一起移动。涉及`daily_vaccinations`的图中出现稍宽的分布，表明每日波动性。对角线直方图揭示了计数的偏度：长右尾表明偶尔的峰值。而且，远离主云的异常点标记了具有非凡数字的日期或国家，你稍后可以调查或裁剪。

## 时间序列折线图

我们现在来到本章的最后一个食谱。现在，在这个食谱中，让我们假设我们想要可视化几个国家的疫苗接种推出如何随时间演变——也许是为了比较美国、印度和巴西的接种速度。而且，简单的数字表不会揭示趋势或交叉点。所以在这里，我们需要一个时间序列折线图，在同一轴上绘制每个选定国家的每日剂量，并带有清晰的标签和样式，以便我们可以看到哪个推出上升最快或趋于平稳。

要继续，我们首先打开`time_series_plots.py`，并从早期的食谱开始导入和数据加载：
```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

然后我们选择要比较的国家并过滤`DataFrame`：
```python
countries = ["United States", "India", "Brazil"]
subset = df[df["location"].isin(countries)]
```

### 为折线图进行透视

然后我们进行透视，因为它使每个国家成为按`date`索引的单独列：
```python
ts = subset.pivot(
   index="date",
   columns="location",
   values="daily_vaccinations")
```

这将生成一个`DataFrame`，其中每列包含一个国家的时间序列。

### 使用`pandas`绘图和样式设置

现在要绘图，我们可以简单地在一次调用中创建折线图，然后调整其样式：
```python
ax = ts.plot(
   kind="line",
   figsize=(12, 6),
   linewidth=2,
   alpha=0.8)
ax.set_title("Daily Vaccinations Over Time", pad=15)
ax.set_xlabel("Date", labelpad=10)
ax.set_ylabel("Daily Doses Administered", labelpad=10)
ax.legend(title="Country", loc="upper left")
plt.xticks(rotation=45)
plt.grid(True, linestyle="--", alpha=0.5)
plt.tight_layout()
plt.show()
```

在上面的脚本中，`linewidth`和`alpha`主要控制线的粗细和透明度。网格线和旋转的刻度旨在提高可读性。

现在要显示绘图，我们运行以下脚本：
```bash
python time_series_plots.py
```

这将显示一个多线图，其中每条彩色线跟踪一个国家的每日疫苗接种计数。我们可以在不同日期看到激增、平稳和下降。推出速度的差异立即变得明显，指导进一步的分析或注释。

## 总结

所以在本章中，我们通过调用`df.describe()`生成了每日疫苗接种计数的总体摘要，显示了计数、均值、中位数、四分位数和标准差。然后我们按国家分组并计算自定义聚合——计数、均值、中位数、标准差、最小值和最大值——以便我们可以比较各国的中心趋势。我们提取了 ISO 周数并计算了每周的平均每日剂量，揭示了全球推出率随时间的起伏。

`daily_vaccinations`的直方图图澄清了分布形状，突出了偶尔高计数日的右偏度，并确定了最常见的剂量范围。然后我们计算了`daily_vaccinations`、`total_vaccinations`、`people_vaccinated`和`people_fully_vaccinated`的相关矩阵，然后将其渲染为热图，以可视化指标之间的强正相关关系和细微差异。数据透视表聚合了每个国家的月度总数，生成了一个简洁的表格，让我们能够对疫苗接种量进行排名和比较。散点矩阵图排列了成对的散点图和对角线直方图，帮助我们发现关键指标之间的线性趋势、聚类和异常值。

最后，我们展示了选定国家随时间变化的时间序列折线图的推出轨迹。这使得可以简单地看到哪些国家加速或趋于平稳。这些技术中的每一种都为我们清洗后的疫苗接种数据集提供了实用的、实践性的洞察，并为更深入的建模步骤做好了准备。

# 第 4 章：优化数据结构和性能

## 概述

我们现在进入新的一章。在本章中，我们尝试通过并实践技术。这些技术使数据管道更快、更精简。首先，我们将使用`NumPy`向量化计算以消除缓慢的循环。然后，你将学习将字符串标签转换为`Pandas`分类类型，以显著节省内存并获得一致的分组结果。

接下来，我们将演示如何以可管理的块处理巨大的 CSV 文件，以及如何使用`memmap`将非常大的数组映射到磁盘，确保你永远不会耗尽内存。我们将在连接之前学习设置有意义的索引，这使得合并数百万行几乎瞬间完成。最后，我们将使用内置工具分析你的管道的内存和速度，然后我们将应用精确的优化，这些优化将带来显著的性能提升。最终，你将拥有一个方法工具箱，以便在数据量增长时自信地扩展你的分析。

## 使用`NumPy`进行向量化

我们现在重新审视我们的脚本，其中我们编写了一个循环来计算每个国家疫苗接种的每日百分比变化，但让我们假设当应用于数十万行时它运行缓慢。所以在这里，我们需要一种更高效的方法，一次对整个数组进行操作，以便我们可以在几秒钟而不是几分钟内计算每个国家的逐日比率。

首先，我们打开`vectorize.py`，然后加载并排序我们的数据，以便疫苗接种计数按国家按时间顺序排列。
```python
import pandas as pd
import numpy as np
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df.sort_values(["location", "date"], inplace=True)
```

此时，你有一个`DataFrame`，其中每日计数按顺序排列。纯 Python 循环将获取每一行，计算与其前驱的差值，除以先前的值并附加结果。现在，相比之下，`NumPy`数组在编译代码中执行相同的差值和除法。我们将整个每日计数列提取为数组：
```python
vals = df["daily_vaccinations"].to_numpy()
```

现在我们分配一个相同长度的数组来保存我们的比率变化。我们用`NaN`短暂填充它，以便每个国家的第一天保持未定义：
```python
rate_arr = np.full_like(vals, fill_value=np.nan, dtype=float)
```

接下来，我们一次性计算每一天与其前驱之间的差值，然后在先前值不为零的地方除以先前值。所有这些都在一个向量表达式中发生：
```python
diff = vals[1:] - vals[:-1]
prev = vals[:-1]
rates = np.where(prev != 0, diff / prev, 0)
rate_arr[1:] = rates
```

我们将计算出的比率放回`DataFrame`：
```python
df["rate_change"] = rate_arr
```

切片输出的快速比较确认我们的向量化结果与循环将产生的结果匹配，但完成得快得多。使用这种模式，你可以加速所有国家的比率计算，而无需更改任何业务逻辑——只需将循环换成数组操作。

## 利用`pandas`分类数据类型

你注意到`location`列仍然使用`object` dtype，你的`DataFrame`的内存占用仍然是几十兆字节。处理数百万行带有字符串标签的数据会给你的系统带来压力。我们需要将这些标签转换为分类类型，以便每个唯一的国家名称只存储一次，从而大幅减少内存开销。

你打开`categorical_dtype.py`并开始导入`pandas`：
```python
import pandas as pd
```

接下来，加载你去重的`DataFrame`：
```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

你在转换前检查`location`列的内存使用情况：
```python
mem_before = df["location"].memory_usage(deep=True)
print(f"Memory before: {mem_before:,} bytes")
```

输出可能显示如下内容：
```
Memory before: 7,200,000 bytes
```

这告诉你字符串标签占用了多少空间。

接下来，你解释说转换为`category`会将每个标签替换为一个小整数代码和一个单独的类别查找表。

一行转换应用该逻辑：
```python
df["location"] = df["location"].astype("category")
```

我们只是想让你知道这个更改是就地发生的，你不必在以后的食谱中重复它。我们可以再次测量内存使用情况：
```python
mem_after = df["location"].memory_usage(deep=True)
print(f"Memory after:  {mem_after:,} bytes")
```

输出可能如下所示：
```
Memory after:  1,200,000 bytes
```

这种急剧下降确认了分类类型将内存减少了 80%以上。而且，看起来我们分组的方式没有改变。
```python
grouped = df.groupby("location")["daily_vaccinations"].sum()
print(grouped.head(5))
```

如果你仔细观察，聚合结果相同，显示没有功能损失。这种转换不仅加速了依赖整数代码的操作，而且随着数据增长保持你的工作流程可扩展。

## 分块文件处理

加载的 CSV 文件对我们的 8 GB RAM 进行了测试，因为疫苗接种记录增长到数百万。所以，我们需要一种方法来以可管理的块读取该文件，处理每个批次，然后组合结果。这样，我们就可以计算全球总剂量而不会使系统崩溃。

首先，我们创建一个名为`chunked_processing.py`的新脚本并访问 CSV URL。
```python
import pandas as pd
CSV_URL = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
```

然后我们选择一个适合内存的块大小——100 000 行在这里运行良好。
```python
chunk_size = 100_000
totals = []
```

接下来，循环遍历每个块，过滤掉缺失计数，将其限制为 2021 年的条目，并按国家累加每日疫苗接种量。
```python
for chunk in pd.read_csv(
   CSV_URL,
   usecols=["location", "date", "daily_vaccinations"],
   parse_dates=["date"],
   chunksize=chunk_size):
   clean = chunk.dropna(subset=["daily_vaccinations"])
   recent = clean[clean["date"] >= "2021-01-01"]
   summary = (
       recent.groupby("location")["daily_vaccinations"]
       .sum()
       .reset_index()
   )
   totals.append(summary)
```

现在，我们进行连接，将所有部分摘要拉入一个表中：
```python
combined = pd.concat(totals)
final_totals = (
   combined.groupby("location")["daily_vaccinations"]
   .sum()
   .reset_index())
```

然后我们打印顶部结果以验证成功：
```python
print(final_totals.sort_values(
   by="daily_vaccinations", ascending=False).head(10))
```

一旦我们运行此脚本，它确保一次不会加载超过 100 000 行。这样，我们的 RAM 保持稳定，同时你可以计算 2021 年以后的全球疫苗接种总数。

## 内存映射数组

现在，疫苗接种计数有一个问题。我们已将它们转换为`NumPy`数组并保存到二进制文件，但在内存有限的机器上加载整个文件仍然会使会话崩溃。我们必须通过将文件映射到磁盘并仅按需读取我们需要的部分来处理大于内存的数据集。

### 将数据转换为二进制数组

所以在这里，我们从`memmap_arrays.py`开始，提取我们的`daily_vaccinations`列并将其保存为`.npy`文件：
```python
import pandas as pd
import numpy as np
# 加载清洗后的数据
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
vals = df["daily_vaccinations"].to_numpy()
# 以 NumPy 的.npy 格式保存到磁盘
np.save("vaccinations.npy", vals)
```

我们现在可以在磁盘上有一个文件`vaccinations.npy`。我们不是用`np.load`加载，而是映射它。

### 使用内存映射加载

然后我们用内存映射加载替换完整加载：
```python
# mmap_mode='r'以只读模式打开，不加载到 RAM 中
vacc_mmap = np.load("vaccinations.npy", mmap_mode="r")
```

此时，`vacc_mmap`的行为类似于`NumPy`数组，但不会占用所有元素的 RAM——仅占用你访问的切片。

### 检查文件支持的数组

接下来，我们快速验证形状和 dtype：
```python
print("Shape:", vacc_mmap.shape)
print("Dtype:", vacc_mmap.dtype)
```

这给了我们信心，文件已正确映射。

### 执行计算

如果你想要全球平均每日疫苗接种量而无需加载所有内容，这也是一个选项。`NumPy`非常高效，但它以迂回的方式做事。它读取块，但不是一次全部读取。
```python
mean_val = vacc_mmap.mean()
print(f"Global mean daily vaccinations: {mean_val:.2f}")
```

在这里，只有小块一次加载，保持 RAM 使用量最小。

### 创建可写内存映射

接下来，如果我们需要就地更新值，例如直接在磁盘上裁剪异常值，我们可以以读写模式打开：
```python
vacc_mmap_rw = np.memmap(
   "vaccinations.npy",
   dtype=vacc_mmap.dtype,
   mode="r+",
   shape=vacc_mmap.shape)
# 直接在磁盘上裁剪超出界限的值
lower, upper = 0, mean_val * 5
vacc_mmap_rw[:] = np.clip(vacc_mmap_rw, lower, upper)
vacc_mmap_rw.flush()  # 确保更改被写入
```

### 验证内存效率

你在执行这些步骤时监控 RAM，并注意到即使对于数百万行的数组，使用量也保持在较低水平。切片仍然按预期工作：
```python
print(vacc_mmap[100000:100010])
```

这打印十个值，而无需加载整个数组。

有了这个，我们能够计算统计信息甚至修改大型数组，而永远不会超出系统内存。这种技术可扩展到远大于可用 RAM 的数据集。

## 通过索引实现高效连接

经过一段时间，我们包含每日疫苗接种计数和`population`数字的`DataFrame`已增长到数百万行。当我们简单地调用`pd.merge(vacc_df, pop_df, on=["location", "date"])`时，操作会变得缓慢，因为它扫描整个表以进行每次匹配，从而消耗 RAM 和 CPU。所以在这里，我们现在需要一种方法来加速此连接，以便按国家和日期匹配行几乎瞬间完成，即使在大型数据集上也是如此。

为此，我们首先打开`efficient_join.py`。
```python
import pandas as pd
```

现在，快速加载两个表显示它们的原始状态：
```python
vacc_df = pd.read_csv("vacc_clean.csv", parse_dates=["date"])
pop_df  = pd.read_csv("pop_clean.csv")
```

默认情况下，`pandas`将`location`和`date`都视为常规列，因此每次合并都需要昂贵的查找。我们可以教`pandas`使用预构建的索引，这些索引就像指向每行的有序、哈希指针。

### 设置强索引

首先，我们告诉`pandas`在连接键上索引每个`DataFrame`：
```python
vacc_df.set_index(["location", "date"], inplace=True)
pop_df.set_index(["location", "date"], inplace=True)
```

这些多级索引允许`pandas`通过直接索引对齐而不是全表扫描来定位匹配行。我们解释说，在幕后，`pandas`从每个唯一的（`location`，`date`）对构建映射到整数位置，因此合并变成基于指针的。

### 执行索引连接

索引就位后，我们调用`join`而不是`merge`，依靠索引对齐：
```python
joined_df = vacc_df.join(
   pop_df["population"],
   how="left",
   sort=False)
```

在这里，`join`匹配每个`DataFrame`的现有索引。`how="left"`参数保留每条疫苗接种记录，在可用时附加`population`。设置`sort=False`避免重新排序，保持原始时间顺序。

### 验证性能提升

我们测量前后的时间：
```python
import time
# 基线合并
start = time.time()
_ = pd.merge(
   vacc_df.reset_index(),
   pop_df.reset_index(),
   on=["location", "date"],
   how="left")
print("Merge time:", time.time() - start)
# 索引连接
start = time.time()
_ = vacc_df.join(pop_df["population"], how="left", sort=False)
print("Indexed join time:", time.time() - start)
```

在大型表上，索引连接在合并时间的一小部分内完成——通常快 5 到 10 倍。

### 检查连接的`DataFrame`

然后我们运行快速检查，确认`population`正确对齐，如下所示：
```python
print(joined_df.head(5))
print(joined_df.info())
```

示例输出将显示行由（`location`，`date`）键控，包含`daily_vaccinations`和`population`列。通过在连接键上设置多级索引，我们将缓慢的表扫描转变为快速的指针查找。随着数据集扩展，这种技术优雅地扩展并变得至关重要。

## 分析操作性能

似乎某些步骤，如按国家分组或合并表，使我们的管道变得非常缓慢。我们需要一种快速的方法来查看哪些操作使用最多的内存和时间，以便我们可以专注于重要的事情。

### 检查内存使用情况

所以在这里，我们首先检查我们的`DataFrame`在任何繁重工作之前使用了多少内存。为此，我们在你的 venv 中启动一个交互式`IPython`会话：
```bash
ipython
```

在内部，我们导入`pandas`并加载清洗后的数据：
```python
In [1]: import pandas as pd
In [2]: df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

然后我们使用`memory_usage='deep'`调用`info`以查看详细细分：
```python
In [3]: df.info(memory_usage="deep")
```
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (total 5 columns):
 #   Column               Non-Null Count   Dtype        
---  ------               --------------   -----        
 0   location             300000 non-null  object       
 1   date                 300000 non-null  datetime64[ns]
 2   daily_vaccinations   300000 non-null  float64      
 3   population           300000 non-null  int64        
 4   rate_change          300000 non-null  float64      
memory usage: 45.0 MB
```

之后，我们看到仅`location`就使用了大量内存。

### 计时昂贵操作

接下来，我们使用`%timeit`魔术命令识别哪些操作耗时最长：
```python
In [4]: %timeit df.groupby("location")["daily_vaccinations"].sum()
# 1 loop, best of 3: 250 ms per loop
```

然后我们也测量合并：
```python
In [5]: pop = pd.read_csv("pop_clean.csv")
In [6]: %timeit df.merge(pop, on=["location"], how="left")
# 1 loop, best of 3: 400 ms per loop
```

分组和合并在你的机器上各花费了几百毫秒。

### 基于分析的优化

由于`location`看起来成本高昂，我们尝试将其转换为分类类型并重新测量：
```python
In [7]: df["location"] = df["location"].astype("category")
In [8]: df.info(memory_usage="deep")
# memory usage: 10.5 MB
In [9]: %timeit df.groupby("location")["daily_vaccinations"].sum()
# 10 loops, best of 3: 30 ms per loop
In [10]: %timeit df.merge(pop, on=["location"], how="left")
# 10 loops, best of 3: 80 ms per loop
```

如果我们仔细观察输出，内存使用量减少了 50%以上，分组和合并速度分别提高了大约 8 倍和 5 倍。

有了这个，我们现在学会了使用`df.info(memory_usage='deep')`和`%timeit`来定位瓶颈，并应用有针对性的优化——例如将列转换为分类类型——以在你的数据管道中实现显著的性能提升。

## 总结

总的来说，在本章中，我们成功地用`NumPy`批量操作替换了缓慢的 Python 循环，以在几秒钟内计算所有国家的逐日比率变化。然后我们将`location`列转换为分类类型，在保留准确分组的同时将内存使用量减少了 80%以上。我们以固定大小的块读取巨大的 CSV，过滤并聚合每个批次以计算全球疫苗接种总数，而从未耗尽 RAM。

接下来，我们使用`NumPy`的`memmap`将大型二进制数组映射到磁盘，让我们能够在比可用内存大得多的数据集上计算均值和裁剪异常值。我们在连接疫苗接种和人口表之前在`location`和`date`上设置多级索引，将昂贵的表扫描转变为近乎即时的指针查找。最后，我们使用`df.info(memory_usage='deep')`和`%timeit`发现了性能热点，然后应用了有针对性的修复，例如分类转换，这帮助我们将分组和合并操作的速度提高了多达十倍。

# 第 5 章：特征工程和转换

## 概述

我们现在到达了本书的中点。在这里，我们将探索丰富和转换特征以创建更强大模型的技术。我们将从创建多项式和交互项开始，以捕获疫苗接种数据中的非线性关系。然后，你将比较最小最大、标准和稳健缩放策略，以了解每种策略如何影响特征的分布。

接下来，我们将使用七天移动平均线来平滑每日波动并突出显示长期推出模式。然后，我们将应用主成分分析将多个特征折叠成几个保留大部分方差的成分，这使得可视化和聚类更容易。最后，我们将介绍如何使用稀疏格式的独热编码高效地编码高基数分类变量，并将这些稀疏特征集成到机器学习管道中。

## 创建多项式特征

现在，我们的模型只使用基本的疫苗接种指标。它们可能会错过交互，例如当每日剂量非常高且人均率也很高时，表明推出速度快。我们想使用平方项和交叉项为你的数据添加一些复杂性，以便简单的线性模型可以捕获非线性效应。

我们打开一个名为`poly_features.py`的新脚本并加载库和数据框。
```bash
vim poly_features.py
```
```python
import pandas as pd
from sklearn.preprocessing import PolynomialFeatures
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
# 假设 per_capita_scaled 已经从前一个食谱中存在
```

然后我们提取要扩展的两列：
```python
X = df[["daily_vaccinations", "per_capita_scaled"]]
```

之后，我们创建一个`PolynomialFeatures`实例，用于 2 次（平方和交互项），不添加常数偏差列：
```python
poly = PolynomialFeatures(degree=2, include_bias=False)
X_poly = poly.fit_transform(X)
```

接下来，我们生成人类可读的特征名称并构建一个新的`DataFrame`：
```python
feature_names = poly.get_feature_names_out(input_features=["daily_vaccinations", "per_capita_scaled"])
poly_df = pd.DataFrame(X_poly, columns=feature_names, index=df.index)
```

然后我们将这些新列与你的原始数据组合：
```python
df_expanded = pd.concat([df, poly_df], axis=1)
```

只需确保平方项和交互项在正确的位置。
```python
print(df_expanded[feature_names].head(5))
print(f"Original features: {X.shape[1]}, Expanded features: {X_poly.shape[1]}")
```

```bash
python poly_features.py
```

它将产生类似以下内容：
```
daily_vaccinations  per_capita_scaled  daily_vaccinations²  daily_vaccinations per_capita_scaled  per_capita_scaled²
0                0.0               -1.23                   0.00                                  -0.00                1.51
1                0.0               -1.22                   0.00                                  -0.00                1.49
2                0.0               -1.20                   0.00                                  -0.00                1.44
3                0.0               -1.19                   0.00                                  -0.00                1.42
4                0.0               -1.18                   0.00                                  -0.00                1.39
Original features: 2, Expanded features: 5
```

有了这个，我们现在有了`daily_vaccinations`和`per_capita_scaled`的平方版本，以及它们的交互项。这些丰富的特征可以直接馈送到回归或分类模型中，帮助捕获非线性关系，而无需复杂的自定义代码。

## 缩放策略比较

正如你在模型中看到的，对特征尺度很敏感。一些大的疫苗接种值产生了很大影响，而小的人均数字几乎没有影响结果。我们想比较不同的缩放方法——最小最大、标准和稳健——以查看在将特征馈送到模型之前，哪种方法给我们平衡的分布。

为此，我们创建一个名为`compare_scalers.py`的脚本，加载相关库和数据集：
```python
import pandas as pd
from sklearn.preprocessing import MinMaxScaler, StandardScaler, RobustScaler
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
X = df[["daily_vaccinations"]]
```

然后，实例化每个缩放器并拟合转换数据。
```python
scalers = {
   "minmax": MinMaxScaler(),
   "standard": StandardScaler(),
   "robust": RobustScaler()}
scaled = {}
for name, scaler in scalers.items():
   scaled[name] = scaler.fit_transform(X)
```

接下来，我们创建一个比较表，显示每个缩放特征的关键统计信息：
```python
comparison = pd.DataFrame({
   name: pd.Series(vals.flatten()).describe()
   for name, vals in scaled.items()})
print(comparison.T)
```

以下是我们可能看到的内容：
```
           count      mean       std   min    25%    50%    75%    max
minmax   300000.0   0.5000   0.3500  0.0   0.200  0.500  0.800  1.0
standard 300000.0   0.0000   1.0000 -1.10 -0.700  0.000  0.700  2.50
robust   300000.0   0.0500   0.9000 -0.85 -0.300  0.050  0.400  3.00
```

如你所知，`MinMaxScaler`将值压缩到[0,1]范围内。`StandardScaler`以零为中心并具有单位方差，而`RobustScaler`使用中位数和四分位距来减少异常值的影响。

要查看每个更改对分布的影响，只需为每个添加快速直方图。
```python
import matplotlib.pyplot as plt
for name, vals in scaled.items():
   pd.Series(vals.flatten()).hist(bins=50)
   plt.title(f"{name.capitalize()} Scaled Distribution")
   plt.xlabel("Scaled Value")
   plt.ylabel("Frequency")
   plt.show()
```

如果你仔细观察，你会看到最小最大给出均匀分布，标准保持以零为中心的高斯形状，稳健更温和地压缩极端值。有了这些洞察，你可以选择最适合下游模型稳健性和性能的缩放方法。

## 计算滚动聚合

每日疫苗接种数字波动很大，使得难以发现任何真正的趋势。我们想通过将每天的值与前六天的平均值来平滑该噪声。七天移动平均线显示了基本模式，如持续增长或平稳，而无需进行手动计算。

所以在这里，我们打开`rolling_aggregates.py`和`DataFrame`：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

现在，按国家和`date`排序确保每个滚动窗口覆盖连续的天数：
```python
df.sort_values(["location", "date"], inplace=True)
```

我们可以按国家分组计算`daily_vaccinations`的七天平均值：
```python
df["weekly_avg"] = (
   df
   .groupby("location")["daily_vaccinations"]
   .transform(lambda x: x.rolling(window=7, min_periods=1).mean()))
```

上面的代码独立处理每个国家的时间序列，用可用先前天数的平均值填充前六天。

稍后，我们可以运行快速检查，显示新列的实际效果：
```python
print(df.loc[df["location"] == "United States", ["date", "daily_vaccinations", "weekly_avg"]].head(10))
```

以下是你将看到的输出：
```
        date  daily_vaccinations  weekly_avg
0  2020-12-01               10000   10000.000
1  2020-12-02               12000   11000.000
2  2020-12-03               11000   11000.000
3  2020-12-04               13000   11500.000
4  2020-12-05               14000   12000.000
5  2020-12-06               12500   12083.333
6  2020-12-07               13500   12500.000
7  2020-12-08               15000   13214.286
8  2020-12-09               14500   13857.143
9  2020-12-10               16000   14214.286
```

最后，为了可视化平滑的趋势，我们可以绘制原始和平均序列：
```python
import matplotlib.pyplot as plt
subset = df[df["location"] == "United States"].set_index("date")
ax = subset[["daily_vaccinations", "weekly_avg"]].plot(
   figsize=(12, 6),
   alpha=0.8)
ax.set_title("Daily vs 7-Day Average Vaccinations (United States)")
ax.set_xlabel("Date")
ax.set_ylabel("Doses Administered")
plt.tight_layout()
plt.show()
```

生成的折线图突出了周平均值如何消除短期峰值，阐明了长期推出模式。

有了这个，我们现在探索了应用滚动窗口函数来平滑有噪声的时间序列数据。这种技术使趋势检测和模型输入更加可靠。

## 主成分分析

到目前为止，我们已经处理了多个缩放的疫苗接种特征——`daily_vaccinations`、`per_capita_scaled`以及可能的多项式项——但高维性阻碍了可视化并可能引入噪声。所以在这里，我们需要应用 PCA，以便我们仅用两个或三个成分捕获大部分方差，从而简化下游建模和洞察发现。

为此，我们打开`pca_reduction.py`，包含库和`PCA`类：
```bash
vim pca_reduction.py
```
```python
import pandas as pd
from sklearn.decomposition import PCA
```

接下来，我们像往常一样加载`DataFrame`。现在，我们已经在早期的食谱中创建了缩放的特征，并将它们连接到名为`df_features.csv`的 CSV 中：
```python
df = pd.read_csv("df_features.csv", parse_dates=["date"])
```

首先，我们选择要降维的数值特征列，例如：
```python
features = [
   "daily_vaccinations",
   "per_capita_scaled",
   "daily_vaccinations²",
   "per_capita_scaled²",
   "daily_vaccinations per_capita_scaled"]
X = df[features]
```

然后我们实例化`PCA`以保留足够的成分来解释 90%的方差：
```python
pca = PCA(n_components=0.90, random_state=42)
X_pca = pca.fit_transform(X)
```

然后我们检索选择的成分数量和解释方差比：
```python
n_comp = pca.n_components_
var_ratio = pca.explained_variance_ratio_.cumsum()
print(f"Number of components: {n_comp}")
print("Cumulative explained variance by component:")
for i, ratio in enumerate(var_ratio, start=1):
   print(f"  Component {i}: {ratio:.2%}")
```

输出可能如下所示：
```
Number of components: 2
Component 1: 85.30%
Component 2: 98.75%
```

上面的输出告诉我们两个主成分捕获了几乎所有的方差。

接下来，我们为这些成分创建一个新的`DataFrame`，并保留原始索引：
```python
pca_df = pd.DataFrame(
   X_pca,
   columns=[f"PC{i}" for i in range(1, n_comp+1)],
   index=df.index)
df_reduced = pd.concat([df, pca_df], axis=1)
```

然后我们验证新的`DataFrame`结构：
```python
print(df_reduced[["PC1", "PC2"]].head(5))
```

示例输出将如下所示：
```
        PC1        PC2
0 -1.23456   0.123451
1 -1.21098   0.098762
2 -1.18543   0.076543
3 -1.16012   0.054324
4 -1.13457   0.03210
```

然后绘制前两个成分以可视化聚类或趋势：
```python
import matplotlib.pyplot as plt
plt.scatter(df_reduced["PC1"], df_reduced["PC2"], alpha=0.5, s=10)
plt.title("PCA Projection of Vaccination Features")
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.tight_layout()
plt.show()
```

运行此命令后，出现一个散点图，显示国家或日期在降维空间中的聚类情况。有了这个，我们现在已将多个疫苗接种特征减少到少数几个主成分，这些成分捕获了几乎所有的变异性。

## 高基数独热编码

我们的`location`列包含数百个唯一的国家名称。如果我们天真地为每个国家编码一个单独的二进制列，我们的特征集会膨胀，内存使用量会飙升。所以在这里，我们需要一种方法将这些高基数分类转换为机器学习友好的格式，而不会耗尽 RAM。

为此，首先我们打开一个名为`onehot_encoding.py`的新脚本，开始导入`pandas`并加载`DataFrame`：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df["location"] = df["location"].astype("category")
```

然后我们运行快速内存检查。它显示了我们的起点：
```python
before = df["location"].memory_usage(deep=True)
print(f"Location column memory: {before:,} bytes")
```

### 生成稀疏独热列

现在为此，我们使用`sparse=True`调用`get_dummies`，它返回一个稀疏`DataFrame`：
```python
dummies = pd.get_dummies(
   df["location"],
   prefix="loc",
   sparse=True,
   dtype=int)
```

这为每个国家创建一列，但高效存储。我们检查其内存：
```python
after = dummies.memory_usage(deep=True).sum()
print(f"Sparse one-hot memory: {after:,} bytes")
```

然后我们可以看到与密集表示相比的急剧下降。

### 与特征矩阵集成

在这里，我们将稀疏虚拟变量与数值特征连接以进行建模：
```python
features = pd.concat(
   [df[["daily_vaccinations", "per_capita_scaled"]], dummies],
   axis=1)
```

现在，`features`是一个稀疏感知的`DataFrame`。我们确认其格式：
```python
print(features.info())
```

### 转换为`SciPy`稀疏矩阵

众所周知，许多 ML 库接受`SciPy`稀疏输入。我们将稀疏`DataFrame`导出为 COO 格式：
```python
sparse_matrix = features.sparse.to_coo().tocsr()
print(type(sparse_matrix), sparse_matrix.shape)
```

这将生成一个`csr_matrix`，每行一条记录，每列一个特征，在内存中紧凑存储。

最后，作为最终检查，我们将此稀疏矩阵插入`scikit-learn`管道步骤而没有错误：
```python
from sklearn.linear_model import LogisticRegression
model = LogisticRegression(max_iter=100)
model.fit(sparse_matrix, (df["daily_vaccinations"] > 0).astype(int))
```

我们可以看到训练在没有切换到密集数组的情况下进行，确认我们的一热编码可扩展到高基数而不会耗尽 RAM。

## 总结

总之，我们使用`scikit-learn`的`PolynomialFeatures`从疫苗接种指标创建了交互项和平方项。这允许简单模型捕获非线性效应。我们应用了三种缩放策略——`MinMaxScaler`、`StandardScaler`和`RobustScaler`——并比较了它们对特征分布的影响，以确定最合适的转换。我们使用`Pandas`中的`rolling`方法计算七天滚动平均值来平滑每日噪声，这揭示了随时间变化的更清晰趋势。

然后，我们使用`PCA`降低了维度，保留了两个成分，这些成分解释了缩放特征中超过 90%的方差。最后，我们可视化了结果聚类。最后，我们使用`pandas`的`get_dummies`将数百个国家标签转换为稀疏的一热格式，然后将其转换为`SciPy` CSR 矩阵。这使我们的机器学习管道能够处理高基数而不会耗尽内存。

# 第 6 章：构建机器学习管道

## 概述

在本章中，我们将学习将每个预处理和建模步骤打包到一个可维护的管道中。我们将学习定义端到端管道，这些管道使用一个命令处理插补、缩放和模型拟合。接下来，你将创建自定义转换器类来封装领域逻辑——例如日期特征提取和缺失值策略——以便你的代码保持 DRY 和灵活。然后，我们将使用`GridSearchCV`应用自动超参数调优，在交叉验证下探索参数组合以找到最佳模型设置。

训练后，你将学习使用`joblib`持久化和重新加载整个管道，保证跨环境的相同行为。然后，你将通过利用`SelectKBest`将特征选择集成到你的管道中，从而在拟合之前自动选择最具信息性的疫苗接种特征。通过做所有这些，我们将能够加强我们设计稳健和可扩展机器学习工作流程的实践能力。

## 端到端管道

让我们考虑一个挑战，我们已经将插补、缩放和模型拟合拼接在单独的步骤中，但当你调整特征或尝试新估计器时，在它们之间切换感觉容易出错。所以在这里，我们需要一个单一对象，将所有预处理和建模捆绑到一个调用中，以便你可以一行训练和预测，并在不重写代码的情况下交换组件。

为此，我们首先打开`pipeline_end_to_end.py`，包含通常的导入：
```bash
vim pipeline_end_to_end.py
```
```python
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
```

接下来，我们加载特征矩阵和目标。在这里，我们可以预测人均缩放疫苗接种作为回归示例：
```python
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations²"]]
y = df["per_capita_scaled"]
```

然后我们定义一个管道，首先用中位数填充缺失值，然后标准化每个特征，然后拟合`Ridge`回归器：
```python
pipeline = Pipeline([
   ("imputer", SimpleImputer(strategy="median")),
   ("scaler", StandardScaler()),
   ("model", Ridge(alpha=1.0, random_state=42))])
```

我们可以在一次调用中获得训练：
```python
pipeline.fit(X, y)
```

我们也可以立即检查训练模型的系数：
```python
coefs = pipeline.named_steps["model"].coef_
print("Coefficients:", coefs)
```

当你在新的或保留的数据上预测时，它也简化为一行。如果你将测试集保存为`X_test`，你会写：
```python
preds = pipeline.predict(X_test)
```

这个单一对象在幕后处理插补、缩放和回归。我们避免了忘记转换步骤的错误，你可以通过仅更改管道定义来交换不同的估计器——比如`RandomForestRegressor()`。

有了这个端到端管道，我们的工作流程变得简洁和模块化。我们可以在分类任务或更复杂的特征组装中使用相同的模式，确保每个步骤按顺序可靠运行。

## 自定义转换器类

由于我们的工作流程涉及编码日期特征，如年、月和星期几，以及在缩放之前处理缺失值，因此记住这些元素很重要。为每个数据集放入该逻辑会使我们的代码混乱并容易出错。我们需要可重用的转换器，可以插入任何管道。这样，我们就可以按名称调用每个步骤，并在不重写预处理代码的情况下交换新逻辑。

我们创建一个名为`custom_transformers.py`的新文件，包含所需的库：
```bash
vim custom_transformers.py
```
```python
from sklearn.base import BaseEstimator, TransformerMixin
import pandas as pd
```

### 创建`DateEncoder`转换器

然后我们定义一个转换器，读取包含`date`列的`DataFrame`并附加年、月和星期几特征：
```python
class DateEncoder(BaseEstimator, TransformerMixin):
   def __init__(self, date_column="date"):
       self.date_column = date_column
   def fit(self, X, y=None):
       return self
   def transform(self, X):
       X_copy = X.copy()
       X_copy[self.date_column] = pd.to_datetime(X_copy[self.date_column])
       X_copy["year"]    = X_copy[self.date_column].dt.year
       X_copy["month"]   = X_copy[self.date_column].dt.month
       X_copy["weekday"] = X_copy[self.date_column].dt.dayofweek
       return X_copy.drop(columns=[self.date_column])
```

然后我们解释`fit`只是返回`self`，因为没有发生学习，而`transform`处理日期解析和特征提取。

### 创建`MedianImputer`转换器

接下来，我们封装数值列的缺失值逻辑：
```python
class MedianImputer(BaseEstimator, TransformerMixin):
   def __init__(self, columns=None):
       self.columns = columns
       self.medians_ = {}
   def fit(self, X, y=None):
       data = X if self.columns is None else X[self.columns]
       self.medians_ = data.median().to_dict()
       return self
   def transform(self, X):
       X_copy = X.copy()
       for col, med in self.medians_.items():
           X_copy[col].fillna(med, inplace=True)
       return X_copy
```

该转换器在`fit`期间计算并存储中位数，然后在`transform`中填充缺失条目。

### 在管道中使用转换器

在这里，我们展示如何将这些与缩放和建模链接起来：
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
pipeline = Pipeline([
   ("date_encode", DateEncoder(date_column="date")),
   ("impute", MedianImputer(columns=["daily_vaccinations"])),
   ("scale", StandardScaler()),
   ("model", Ridge())])
```

### 验证转换器行为

要检查输出，我们加载一个示例`DataFrame`并运行管道直到缩放：
```python
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
processed = pipeline.named_steps["date_encode"].transform(df)
processed = pipeline.named_steps["impute"].transform(processed)
print(processed[["year", "month", "weekday", "daily_vaccinations"]].head())
```

从上面的脚本，示例输出显示新的时间列且没有缺失值：
```
 year  month  weekday  daily_vaccinations
0  2020      2        5              10000.0
1  2020      2        6              12000.0
2  2020      2        0              11000.0
3  2020      2        1              13000.0
4  2020      2        2              14000.0
```

有了这些自定义转换器，你可以封装特定领域的预处理，并将它们插入任何机器学习管道，从而提高代码清晰度和可重用性。

## 超参数调优

让我们看看其他挑战。假设我们的管道进行插补、缩放并拟合`Ridge`模型，但默认设置可能不会产生最佳预测。手动调整正则化强度或其他参数感觉像是猜测。所以在这里，我们需要一种自动化的方法，通过交叉验证搜索参数组合，以便我们可以识别最佳设置并可靠地测量其性能。

为此，首先我们打开`tune_hyperparams.py`，包含所需的库：
```bash
vim tune_hyperparams.py
```
```python
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.metrics import mean_squared_error
```

接下来，我们加载特征和目标，并拆分为训练集和保留集：
```python
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations²"]]
y = df["per_capita_scaled"]
X_train, X_test, y_train, y_test = train_test_split(
   X, y, test_size=0.2, random_state=42)
```

然后我们定义一个处理缺失值、缩放和回归的管道：
```python
pipeline = Pipeline([
   ("impute", SimpleImputer(strategy="median")),
   ("scale", StandardScaler()),
   ("model", Ridge())])
```

在这里，参数网格列出了要尝试的`Ridge`的`alpha`值：
```python
param_grid = {
    "model__alpha": [0.01, 0.1, 1.0, 10.0, 100.0]}
```

然后我们设置`GridSearchCV`，使用 5 折交叉验证和负均方误差作为我们的评分指标：
```python
grid = GridSearchCV(
   pipeline,
   param_grid,
   cv=5,
   scoring="neg_mean_squared_error",
   n_jobs=-1)
```

然后我们通过在训练数据上拟合来启动搜索：
```python
grid.fit(X_train, y_train)
```

如果我们尝试获取打印摘要，它可能会显示最佳`alpha`及其对应的分数：
```python
print("Best alpha:", grid.best_params_["model__alpha"])
print("Best CV MSE:", -grid.best_score_)
```

之后，我们在保留集上评估以确认泛化：
```python
preds = grid.predict(X_test)
mse_test = mean_squared_error(y_test, preds)
print("Test set MSE:", mse_test)
```

示例运行可能显示：
```
Best alpha: 1.0 
Best CV MSE: 0.035 
Test set MSE: 0.038 
```

这将告诉我们`alpha=1.0`在折之间最好地平衡了偏差和方差，并在未见数据上产生了可靠的性能。通过将所有内容包装在`GridSearchCV`中，你自动化了超参数选择并获得了可靠的性能估计，而无需手动调整。

## 管道持久化

你已经调整并训练了一个复杂的管道，该管道插补值、缩放特征并拟合回归模型。每次你重启脚本或切换机器时，你必须从头开始训练——浪费时间并可能导致批处理和实时推理之间的不一致。我们必须将整个管道保存在其训练状态，以便我们可以稍后重新加载它并立即调用`predict`，保证在每个环境中具有相同的行为。

我们首先打开`persist_pipeline.py`。
```bash
vim persist_pipeline.py
```

然后，我们导入所需内容：
```python
import pandas as pd
import joblib
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
```

接下来，加载并拆分你的数据——复制你最初使用的设置：
```python
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations²"]]
y = df["per_capita_scaled"]
```

然后我们完全像以前一样定义和训练管道：
```python
pipeline = Pipeline([
   ("imputer", SimpleImputer(strategy="median")),
   ("scaler", StandardScaler()),
   ("model", Ridge(alpha=1.0, random_state=42))])
pipeline.fit(X, y)
```

现在我们使用`joblib`将训练后的对象持久化到磁盘：
```python
joblib.dump(pipeline, "vaccination_pipeline.joblib")
print("Pipeline saved to vaccination_pipeline.joblib")
```

在这里，消息确认整个管道——包括拟合的插补器、缩放器参数和模型系数——位于一个文件中。

之后，在新的 Python 会话或生产脚本中，你只需加载并预测：
```python
import joblib
import pandas as pd
# 重新加载管道
loaded_pipeline = joblib.load("vaccination_pipeline.joblib")
# 准备新数据（或重用之前的 X）
new_X = pd.read_csv("new_data.csv", parse_dates=["date"])[
   ["daily_vaccinations", "daily_vaccinations²"]]
# 无需重新训练即可立即预测
predictions = loaded_pipeline.predict(new_X)
print(predictions[:5])
```

那一行加载确保批处理作业和实时服务共享相同的预处理逻辑和模型权重。没有漂移，没有重新训练错误——只有一致的、即时的推理。

## 管道内的特征选择

我们生成了数十个特征，如原始指标、多项式项和人均率。但在所有特征上训练会减慢模型拟合速度并可能导致过拟合。每次手动选择最佳特征感觉很乏味。我们希望我们的管道在拟合之前自动选择前 K 个疫苗接种相关特征，以便模型训练专注于最具信息性的输入，而无需额外的脚本。

首先，我们打开一个名为`select_kbest_pipeline.py`的新文件。包含通常的库：
```bash
nano select_kbest_pipeline.py
```
```python
import pandas as pd
from sklearn.feature_selection import SelectKBest, f_regression
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.pipeline import Pipeline
```

接下来，我们加载特征数据。我们假设你已将所有候选特征（包括平方项和交互项）导出到`df_expanded.csv`中，目标列为`per_capita_scaled`：
```python
df = pd.read_csv("df_expanded.csv", parse_dates=["date"])
X = df.drop(columns=["date", "per_capita_scaled"])
y = df["per_capita_scaled"]
```

然后我们决定根据单变量 F 检验保留前 5 个特征。管道定义了选择、缩放和回归：
```python
pipeline = Pipeline([
   ("select", SelectKBest(score_func=f_regression, k=5)),
   ("scale", StandardScaler()),
   ("model", Ridge(alpha=1.0, random_state=42))])
```

之后，我们在完整数据上拟合管道：
```python
pipeline.fit(X, y)
```

现在，要查看选择了哪些特征，我们提取布尔掩码并将其映射回列名：
```python
mask = pipeline.named_steps["select"].get_support()
selected_features = X.columns[mask].tolist()
print("Selected features:", selected_features)
```

这将打印类似以下内容：
```
Selected features: ['daily_vaccinations', 'per_capita_scaled', 'daily_vaccinations²', 'PC1', 'PC2']
```

最后，我们执行快速交叉验证以确认仅使用这些特征不会降低性能：
```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(
    pipeline, X, y, cv=5, scoring="neg_mean_squared_error", n_jobs=-1)
print("CV MSE scores:", -scores)
print("Average CV MSE:", -scores.mean())
```

有了这个，我们可以看到一致的错误率，表明管道的内置选择步骤简化了特征选择，而无需手动过滤。通过将`SelectKBest`集成到你的管道中，你自动化了特征选择，并确保每个模型拟合仅使用顶级预测器。这为你节省了时间，并使你的工作流程简洁且可维护。

## 总结

总的来说，我们构建了一个端到端管道，使用一次调用插补缺失值、缩放特征并训练`Ridge`回归。这简化了我们的工作流程，并减少了手动步骤链接的错误。我们通过继承`BaseEstimator`和`TransformerMixin`将日期编码和中位数插补封装在自定义转换器中，这使这些步骤可重用且清晰。然后我们使用`GridSearchCV`自动化了超参数调优。

接下来，我们使用`joblib`的`dump`和`load`函数持久化了训练后的管道，确保一致的批处理和实时推理，而无需重新训练。我们使用`SelectKBest`和 F 检验将特征选择直接集成到我们的管道中，以便在模型拟合之前自动识别顶级预测器。本章中的每个食谱都加强了在`scikit-learn`中组装、调优和部署稳健、模块化工作流程的能力。整个本章教会了我们如何轻松地将疫苗接种数据从原始输入平滑地转移到预测，而最少的样板代码和最大的可重复性。

# 第 7 章：实现统计和机器学习技术

## 概述

本章将解决与疫苗接种数据上的严格统计测试和机器学习方法相关的挑战。首先，我们将应用 t 检验和卡方检验来确定不同地区的每日比率和高覆盖率事件是否存在显著差异。接下来，你将学习训练和解释线性回归和`Ridge`回归模型，以量化人口统计和比率变化预测因子对人均接种率的影响。然后，我们将介绍基于树的学习器，如决策树和随机森林，以捕获非线性模式并提取特征重要性。

接下来，我们将介绍聚类算法，这些算法将允许你使用 K 均值和层次方法根据推出行为对国家进行细分。我们将学习使用适当的指标评估每个模型：回归的均方误差和 R²，分类的精确率/召回率报告，以及分类器性能的 ROC 曲线和 AUC。在本章结束时，你将拥有一个统计和机器学习方法的工具箱，用于发现、验证和预测疫苗接种趋势。

## 假设检验

你想知道疫苗接种率在两个地区之间是否存在显著差异——比如欧洲和亚洲。手动观察平均值感觉不足。我们必须应用 t 检验来比较平均每日疫苗接种量，并应用卡方检验来检查高覆盖率天数在一个地区是否比另一个地区更常见。

首先，我们打开`hypothesis_tests.py`，导入库并加载清洗后的`DataFrame`：
```python
import pandas as pd
from scipy.stats import ttest_ind, chi2_contingency
df = pd.read_csv("df_clean_with_region.csv", parse_dates=["date"])
```

### 执行双样本 t 检验

然后我们提取欧洲和亚洲的每日疫苗接种数组：
```python
europe = df[df["region"] == "Europe"]["daily_vaccinations"].dropna()
asia   = df[df["region"] == "Asia"]["daily_vaccinations"].dropna()
```

我们只是说`t.test`显示两个均值是否不同。
```python
t_stat, p_val = ttest_ind(europe, asia, equal_var=False)
print(f"t-statistic: {t_stat:.3f}, p-value: {p_val:.3e}")
```

在这里，p 值低于 0.05 表明平均每日比率存在显著差异。

### 进行卡方检验

如果每日疫苗接种量超过总体中位数，我们将每天分类为“高”：
```python
median_val = df["daily_vaccinations"].median()
df["high_coverage"] = df["daily_vaccinations"] > median_val
```

列联表计算每个地区的高与低天数：
```python
ct = pd.crosstab(df["region"], df["high_coverage"])
print(ct)
```

这可能显示：
```
high_coverage   False   True
region                       
Asia             80000  70000
Europe           60000  90000
```

然后我们应用`chi2_contingency`来测试独立性：
```python
chi2, p, dof, _ = chi2_contingency(ct)
print(f"chi2: {chi2:.2f}, p-value: {p:.3e}, dof: {dof}")
```

现在，低 p 值表明高覆盖率天数在两个地区发生的可能性不相等。

有了这个，我们现在应用了 t 检验和卡方检验来评估不同地区疫苗接种模式的差异。这些统计方法指导你选择适当的建模策略或标记区域差异以进行更深入的调查。

## 回归模型

到目前为止，我们已经构建了诸如`per_capita`和人口统计预测因子（如`population`和`增长率`）等特征，但我们需要量化这些因素如何驱动疫苗接种率。一个简单的线性模型可以揭示哪些预测因子最重要，而`Ridge`回归有助于在预测因子相关时防止过拟合。我们将在我们的数据上训练这两个模型，并解释它们的系数以获得可操作的洞察。

首先，我们打开`regression_models.py`并加载数据。
```bash
vim regression_models.py
```
```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression, Ridge
from sklearn.metrics import mean_squared_error, r2_score
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

我们可以快速浏览一下，显示`df`包含`per_capita`（每 100 人剂量）、`population`和我们之前计算的`rate_change`：
```python
print(df[["per_capita", "population", "rate_change"]].head(5))
```

输出可能如下：
```
 per_capita  population  rate_change
0    0.012345    38928346          NaN
1    0.015678    38928346     0.270270
2    0.014321    38928346    -0.086419
3    0.017810    38928346     0.243902
4    0.019876    38928346     0.115702
```

然后我们删除第一行以消除`rate_change`中的`NaN`：
```python
df = df.dropna(subset=["rate_change"])
```

接下来，我们选择预测矩阵`X`和目标向量`y`：
```python
X = df[["population", "rate_change"]]
y = df["per_capita"]
```

我们拆分为训练集和测试集以进行诚实评估：
```python
X_train, X_test, y_train, y_test = train_test_split(
   X, y, test_size=0.2, random_state=42)
```

### 训练线性回归

现在我们必须知道线性模型通过最小化平方误差来拟合系数。所以在这里，我们实例化并拟合：
```python
linreg = LinearRegression()
linreg.fit(X_train, y_train)
```

然后我们打印学习到的系数和截距：
```python
print("Linear Regression intercept:", linreg.intercept_)
print("Coefficients:", dict(zip(X.columns, linreg.coef_)))
```

以下是预期的输出：
```
Linear Regression intercept: 0.005123
Coefficients: {'population': 1.23e-10, 'rate_change': 0.0456}
```

然后我们解释`rate_change`每增加一个单位，人均剂量率大约增加 0.0456，而`population`的系数非常小，表明其影响随其他因素而变化。

### 评估线性模型

预测和指标主要揭示拟合质量：
```python
y_pred = linreg.predict(X_test)
print("Linear MSE:", mean_squared_error(y_test, y_pred))
print("Linear R2:", r2_score(y_test, y_pred))
```

所以在这里，我们可能会看到：
```
Linear MSE: 0.000123
Linear R2: 0.72
```

R²为 0.72 表示 72%的人均方差由我们的两个预测因子解释。

### 训练岭回归

岭回归添加 L2 惩罚以收缩系数并在特征相关时减少过拟合。在这里，我们使用α=1.0 进行拟合：
```python
ridge = Ridge(alpha=1.0, random_state=42)
ridge.fit(X_train, y_train)
print("Ridge coefficients:", dict(zip(X.columns, ridge.coef_)))
```

在这里，我们可以注意到与`LinearRegression`相比，系数幅度略小，反映了正则化。

### 评估岭模型

然后我们检查`Ridge`在测试集上的性能：
```python
y_pred_r = ridge.predict(X_test)
print("Ridge MSE:", mean_squared_error(y_test, y_pred_r))
print("Ridge R2:", r2_score(y_test, y_pred_r))
```

如果`Ridge` R²相似或略高，则确认正则化有所帮助。

我们使用了`LinearRegression`和`Ridge`来找出如何建模人均疫苗接种与人口统计预测因子之间的关系。解释系数显示了每个特征的影响，比较性能指标显示了正则化是否改善了泛化。

## 基于树的方法

我们已经看到了线性和正则化模型，但发现它们难以捕获疫苗接种模式中的复杂非线性关系——例如不遵循直线的阈值或交互效应。我们需要能够灵活适应数据形状、自动按特征值分割并揭示哪些变量驱动这些分割的模型。决策树和随机森林符合这一需求，让我们能够学习非线性模式并提取特征重要性，而无需手动特征工程。

首先，我们打开`tree_models.py`并引入基于树的回归器，以及用于拆分和评估的实用程序：
```bash
vim tree_models.py
```
```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error, r2_score
```

接下来，我们加载清洗后的最后一个`DataFrame`，该`DataFrame`已经包含数值特征，如`daily_vaccinations`、`per_capita_scaled`、`rate_change`和`weekly_avg`：
```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df["weekly_avg"] = (
   df.groupby("location")["daily_vaccinations"]
    .transform(lambda x: x.rolling(window=7, min_periods=1).mean()))
```

### 准备特征和目标

我们选择四个预测因子，基于树的模型无需缩放即可自然处理：
```python
X = df[[
   "daily_vaccinations",
   "per_capita_scaled",
   "rate_change",
   "weekly_avg"]]
y = df["per_capita_scaled"]
```

训练-测试拆分保留 20%的数据用于评估：
```python
X_train, X_test, y_train, y_test = train_test_split(
   X, y, test_size=0.2, random_state=42)
```

### 训练决策树回归器

我们实例化一棵深度有限的树以避免过拟合——深度 5 在灵活性和可解释性之间取得平衡：
```python
tree = DecisionTreeRegressor(max_depth=5, random_state=42)
tree.fit(X_train, y_train)
```

单个决策树学习诸如“如果`daily_vaccinations` > 10 000 则……”之类的分割，这些分割捕获数据中的非线性阈值。

### 评估树

我们在测试集上预测并计算性能：
```python
y_pred_tree = tree.predict(X_test)
mse_tree = mean_squared_error(y_test, y_pred_tree)
r2_tree  = r2_score(y_test, y_pred_tree)
print(f"Decision Tree – MSE: {mse_tree:.6f}, R²: {r2_tree:.3f}")
```

R²接近 1.0 表示树比线性模型更好地捕获了复杂模式。

### 检查特征重要性

`DecisionTreeRegressor`公开`feature_importances_`，显示每个分割标准减少了多少不纯度：
```python
importances = tree.feature_importances_
feature_names = X.columns
for name, imp in zip(feature_names, importances):
   print(f"{name}: {imp:.3f}")
```

在这里，`weekly_avg`或`rate_change`的高重要性告诉我们，当预测人均疫苗接种率时，这些非线性模式最重要。

### 训练随机森林回归器

尽管深度有限，单棵树也可能过拟合。`RandomForestRegressor`在数据和特征的随机子集上构建许多树的集成，平均它们的预测以实现稳健的非线性建模：
```python
forest = RandomForestRegressor(
   n_estimators=100,
   max_depth=5,
   random_state=42,
   n_jobs=-1)
forest.fit(X_train, y_train)
```

### 评估森林

我们用森林预测并比较指标：
```python
y_pred_forest = forest.predict(X_test)
mse_forest = mean_squared_error(y_test, y_pred_forest)
r2_forest  = r2_score(y_test, y_pred_forest)
print(f"Random Forest – MSE: {mse_forest:.6f}, R²: {r2_forest:.3f}")
```

通常森林会提高 R²并降低 MSE，证明其在无需手动调整特征交互的情况下捕获更微妙的非线性趋势的能力。

### 平均特征重要性

然后我们提取并平均所有树的重要性：
```python
importances_forest = forest.feature_importances_
for name, imp in zip(feature_names, importances_forest):
   print(f"{name}: {imp:.3f}")
```

当你比较树与森林的重要性时，你可以看到哪些预测因子总是导致准确的结果。

### 可视化单棵树（可选）

要查看分割如何发生，你可以从森林中绘制一棵树：
```python
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt
plt.figure(figsize=(12, 8))
plot_tree(
   forest.estimators_[0],
   feature_names=feature_names,
   filled=True,
   max_depth=3,
   fontsize=8)
plt.show()
```

从绘图图中，你可以探索诸如“如果`rate_change` ≤ 0.2 则……否则……”之类的决策规则，说明模型如何划分数据。我们可以观察到树捕获了机制——当每日疫苗接种量超过某些阈值时，会导致明显更高的人均率。森林重要性突出了在不同条件下哪些指标最重要。与线性模型不同，基于树的方法无需显式交互项即可适应非线性。

## 聚类算法

我们想根据疫苗接种活动的进展对国家进行分组——识别快速采用者与缓慢启动者。手动检查每个国家的统计数据很乏味。我们必须应用聚类，根据平均每日剂量和人均接种率等特征对国家进行细分，以便模式自动出现。

我们打开`clustering.py`，导入`pandas`、聚类工具和缩放器以准备我们的特征：
```bash
vim clustering.py
```
```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans, AgglomerativeClustering
import matplotlib.pyplot as plt
```

然后我们加载清洗后的数据集并计算国家级摘要：
```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
summary = (
   df.groupby("location")
    .agg(
       avg_daily=("daily_vaccinations", "mean"),
       avg_weekly=("weekly_avg", "mean"),
       per_capita_mean=("per_capita", "mean")
    )
    .reset_index())
```

快速查看`summary.head()`显示每个国家的三个数值特征。
```python
print(summary.head())
```

然后我们将这些特征提取到`X`中并标准化它们，以便聚类不会被尺度差异所主导：
```python
features = ["avg_daily", "avg_weekly", "per_capita_mean"]
X = summary[features]
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

### K 均值聚类

我们选择四个聚类作为起点。
```python
kmeans = KMeans(n_clusters=4, random_state=42)
kmeans_labels = kmeans.fit_predict(X_scaled)
summary["kmeans_cluster"] = kmeans_labels
```

我们通过反向缩放检查原始特征空间中的聚类中心：
```python
centers = scaler.inverse_transform(kmeans.cluster_centers_)
centers_df = pd.DataFrame(centers, columns=features)
print("Cluster centers:\n", centers_df)
```

两个特征的散点图显示了不同的分组：
```python
plt.figure(figsize=(8,6))
for cluster in range(4):
   mask = summary["kmeans_cluster"] == cluster
   plt.scatter(
       summary.loc[mask, "avg_daily"],
       summary.loc[mask, "per_capita_mean"],
       label=f"Cluster {cluster}",
       alpha=0.7
   )
plt.xlabel("Average Daily Vaccinations")
plt.ylabel("Average Per-Capita Vaccinations")
plt.legend()
plt.title("KMeans Clusters of Countries")
plt.tight_layout()
plt.show()
```

### 凝聚聚类

我们可以采用层次方法，可以揭示嵌套的组结构。
```python
agg = AgglomerativeClustering(n_clusters=4, linkage="ward")
summary["agg_cluster"] = agg.fit_predict(X_scaled)
```

然后我们比较方法之间的聚类分配：
```python
comparison = summary.groupby(["kmeans_cluster", "agg_cluster"]).size()
print("Cluster assignment overlap:\n", comparison)
```

这给出了一个表格，显示在两种方法下有多少国家共享相同的标签。有了这个，我们现在已根据疫苗接种推出特征将国家细分为聚类。在这里，`KMeans`为我们提供了质心来解释平均行为，而`AgglomerativeClustering`突出了层次分组。这些聚类可以指导针对不同国家组的有针对性的政策分析或进一步建模。

## 模型评估指标

我们已经使用回归和分类算法来预测疫苗接种结果，但我们不确定它们的效果如何。简单的准确率分数无法显示你的回归误差是否保持较小，或者你的分类模型是否正确处理不平衡类。我们需要一些可靠的指标——如回归的均方误差、分类的精确率/召回率报告，以及分类器判别的 ROC 曲线——来评估模型的质量并进行改进。

### 使用 MSE 进行回归评估

我们首先加载回归模型和测试数据。在`evaluate_regression.py`中，导入库并重新加载保存的管道或模型：
```python
import pandas as pd
import joblib
from sklearn.metrics import mean_squared_error, r2_score
# 重新加载训练用于预测 per_capita_scaled 的管道
pipeline = joblib.load("vaccination_pipeline.joblib")
# 加载之前准备的测试集
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations²"]]
y = df["per_capita_scaled"]
# 拆分或加载之前的拆分；为了可重复性我们再次拆分
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
   X, y, test_size=0.2, random_state=42)
```

一次调用在保留集上计算预测：
```python
y_pred = pipeline.predict(X_test)
```

然后我们计算均方误差和 R²：
```python
mse = mean_squared_error(y_test, y_pred)
r2  = r2_score(y_test, y_pred)
print(f"Mean Squared Error: {mse:.6f}")
print(f"R² Score            : {r2:.4f}")
```

以下是预期的示例输出：
```
Mean Squared Error: 0.032150 
R² Score            : 0.7542
```

这些值告诉你预测和实际人均率之间的平均平方偏差为 0.032。R²为 0.75 表示 75%的方差由你的模型解释。

你可以检查误差分布以识别系统偏差：
```python
import matplotlib.pyplot as plt
errors = y_test - y_pred
plt.hist(errors, bins=50, edgecolor="black")
plt.title("Distribution of Prediction Errors")
plt.xlabel("Error (Actual – Predicted)")
plt.ylabel("Frequency")
plt.tight_layout()
plt.show()
```

如果直方图居中且对称，则意味着误差是无偏的。长尾表明偶尔有一些大的遗漏，你可以使用非线性模型或特征增强来处理。

### 使用精确率、召回率和 ROC 曲线进行分类评估

我们继续研究如何分类事物。一个例子是尝试预测一个国家是否会达到一定数量的疫苗接种（例如每 100 人超过 50 剂）。我们准备一个二元目标：
```python
# 在 evaluate_regression.py 中继续或打开 evaluate_classification.py
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_curve, auc
# 定义二元目标
df["high_coverage"] = (df["per_capita"] > 50).astype(int)
# 选择分类特征
X_cls = df[["daily_vaccinations", "per_capita_scaled", "rate_change"]]
y_cls = df["high_coverage"]
Xc_train, Xc_test, yc_train, yc_test = train_test_split(
   X_cls, y_cls, test_size=0.2, random_state=42)
# 训练逻辑回归
clf = LogisticRegression(solver="liblinear", random_state=42)
clf.fit(Xc_train, yc_train)
```

然后我们可以有一个分类报告，总结精确率、召回率和 F1 分数：
```python
yc_pred = clf.predict(Xc_test)
report = classification_report(yc_test, yc_pred, target_names=["Low", "High"])
print(report)
```

你可能期望类似的输出如下：
```
              precision    recall  f1-score   support
         Low       0.82      0.88      0.85     12000
        High       0.80      0.72      0.76      8000
    accuracy                           0.81     20000
   macro avg       0.81      0.80      0.80     20000
weighted avg       0.81      0.81      0.81     20000
```

在这里，我们可以观察到“High”类的精确率为 0.80，意味着 80%的预测高覆盖率案例是正确的。召回率为 0.72 表示 72%的实际高覆盖率天数被识别。

### 绘制 ROC 曲线

然后我们计算预测概率和 ROC 指标：
```python
# 正类的概率
y_prob = clf.predict_proba(Xc_test)[:, 1]
fpr, tpr, thresholds = roc_curve(yc_test, y_prob)
roc_auc = auc(fpr, tpr)
# 绘制 ROC
plt.figure(figsize=(6, 6))
plt.plot(fpr, tpr, label=f"AUC = {roc_auc:.3f}", linewidth=2)
plt.plot([0, 1], [0, 1], linestyle="--", color="gray")
plt.title("ROC Curve for High Coverage Classifier")
plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.legend(loc="lower right")
plt.tight_layout()
plt.show()
```

在这里，AUC 高于 0.80 显示了强大的判别能力。我们根据所需的权衡调整阈值；例如，一个阈值以更多假阳性为代价产生更高的真阳性率。

### 比较多个模型

之后，我们将评估包装到一个可重用的函数中以比较分类器：
```python
def evaluate_classifier(model, X_train, X_test, y_train, y_test):
   model.fit(X_train, y_train)
   y_pred = model.predict(X_test)
   print(classification_report(y_test, y_pred))
   y_prob = model.predict_proba(X_test)[:, 1]
    fpr, tpr, _ = roc_curve(y_test, y_prob)
   print(f"AUC: {auc(fpr, tpr):.3f}")
   plt.plot(fpr, tpr, label=type(model).__name__)
plt.figure(figsize=(6, 6))
evaluate_classifier(LogisticRegression(solver="liblinear"), Xc_train, Xc_test, yc_train, yc_test)
evaluate_classifier(RandomForestRegressor(random_state=42), Xc_train, Xc_test, yc_train, yc_test)  # 在这里使用分类器
plt.plot([0, 1], [0, 1], "--", color="gray")
plt.title("ROC Comparison")
plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.legend()
plt.tight_layout()
plt.show()
```

就像切换模型一样简单，你可以在同一图上比较性能。

你已经使用了均方误差和 R²来检查回归的性能，使用了分类报告和 ROC 曲线进行二元预测，并构建了可重用的评估例程。有了这些指标，你可以衡量模型的优缺点，调整阈值以适应现实世界的需求，并为预测疫苗接种的每个任务选择最佳算法。

## 总结

简而言之，我们成功地应用了双样本 t 检验来比较欧洲和亚洲的平均每日疫苗接种量。然后，我们使用卡方检验对高覆盖率天数的列联表进行检验，以确认区域差异。我们在`population`和`rate_change`预测因子上训练了线性回归模型和`Ridge`回归器。然后我们检查了它们的系数，并使用均方误差（MSE）和 R²评估了性能。我们发现正则化改善了泛化。

接下来，我们转向灵活的、基于树的方法——`DecisionTreeRegressor`和`RandomForestRegressor`——在原始和派生特征上训练每个模型。我们测量了它们的 M²和 R²，并提取了特征重要性以突出显示哪些疫苗接种指标驱动了预测。然后，我们使用 K 均值和凝聚聚类根据平均每日剂量、周平均值和人均接种率对国家进行了细分。之后，我们可视化了聚类并比较了分配。

最终，我们开发了稳健的评估例程：回归的均方误差和 R²；二元高覆盖率预测的精确率和召回率分类报告；以及带有 AUC 的 ROC 曲线来评估分类器判别能力。由于可重用函数，我们可以使用相同的指标比较多个模型。所有这些技术都提供了模型有效性的具体证据，指导了特征选择，并揭示了疫苗接种模式的可操作洞察。

# 第 8 章：调试和故障排除

## 概述

在本章中，我们探索并实践关键 Python 数据科学库的常见调试和故障排除技术。我们将首先学习如何通过检查`_merge`指标、对齐数据类型和清理空格来诊断和解决`pandas`中的合并冲突，以便表连接时不会丢失行。

接下来，你将通过检查数组形状、将向量重塑为正确的维度以及理解广播规则如何应用于行和列操作来处理`NumPy`广播错误。然后，我们将看到如何通过选择适当的后端、设置全局图形尺寸和 DPI 以及使用`savefig`选项来确保`matplotlib`的一致视觉输出，以便在笔记本和脚本中获得相同的绘图。

最后，你将发现如何使用`memory_profiler`跟踪长时间运行循环中的内存泄漏，以及如何清除引用并触发垃圾回收以防止 RAM 膨胀。在本章结束时，你将拥有一个诊断步骤和实用修复的工具箱，使你的数据管道保持稳健、可重现和高性能。

## 解决`pandas`合并错误

我们尝试使用`pd.merge`将疫苗接种`DataFrame`与`population`表连接，但结果有缺失的匹配和意外的行数。我们注意到不匹配的键——也许一列是整数，另一列是字符串，或者国家名称中有多余的空格。我们需要检查键类型和索引对齐，然后修复这些不匹配，以便每个国家的疫苗接种计数与其`population`数据正确对齐。

### 检查合并行为

让我们在名为`merge_debug.py`的脚本中重现该问题。我们首先加载两个表：
```python
import pandas as pd
vacc = pd.read_csv("vacc_clean.csv", parse_dates=["date"])
pop   = pd.read_csv("pop_clean.csv")
```

然后我们尝试合并：
```python
merged = pd.merge(
   vacc,
   pop,
   on=["location"],
   how="left",
   indicator=True)
print(merged["_merge"].value_counts())
```

`_merge`列显示有多少行来自两个表，与仅左或仅右。`left_only`的高计数意味着许多疫苗接种行没有找到人口匹配。

### 检查键数据类型和空格

我们现在检查数据类型和唯一标签的样本：
```python
print(vacc["location"].dtype, pop["location"].dtype)
print(vacc["location"].unique()[:5])
print(pop["location"].unique()[:5])
```

如果一个显示`object`而另一个显示`category`，或者如果名称如“United States ”（尾随空格）出现，这些不匹配会导致合并失败。

### 清洗键列

然后我们决定通过去除空格并转换为字符串来标准化两列：
```python
for df in (vacc, pop):
   df["location"] = df["location"].astype(str).str.strip()
```

如果数据类型不同，你强制相同：
```python
vacc["location"] = vacc["location"].astype("category")
pop["location"]  = pop["location"].astype("category")
```

### 如果是分类类型则对齐类别

使用分类数据类型时，我们需要确保两者共享相同的类别：
```python
common = sorted(set(vacc["location"]).intersection(pop["location"]))
cat_type = pd.api.types.CategoricalDtype(categories=common)
vacc["location"] = vacc["location"].astype(cat_type)
pop["location"]  = pop["location"].astype(cat_type)
```

### 执行更正的合并

键已清洗并对齐后，重新运行合并：
```python
merged = pd.merge(
   vacc,
   pop,
   on="location",
   how="left",
   indicator=True)
print(merged["_merge"].value_counts())
```

到现在，我们应该看到所有行都在`both`下，只有少数`left_only`用于真正缺失的`population`条目。

### 验证干净的连接

我们现在删除指标并确认在期望两者的地方没有缺失的`population`值：
```python
merged = merged.drop(columns="_merge")
missing_pop = merged["population"].isna().sum()
print(f"Rows with missing population after fix: {missing_pop}")
```

零或最小计数确认`location`键现在完美匹配。在检查合并指标、统一数据类型、消除多余空格并调整分类域之后，我们使疫苗接种和`population`表干净可靠地合并。

## 纠正`NumPy`广播

我们试图通过将国家级因子的 1-D 数组与每日疫苗接种计数的 2-D 数组相乘来计算每个国家的比率变化，但我们从`NumPy`得到了“形状不匹配”错误。首先，我们必须检查数组形状，然后我们将重塑其中一个数组，以便在进行广播时行与国家对齐，这样我们就不会有任何问题。

### 重现广播错误

我们需要打开`broadcast_debug.py`并加载`pandas`和`NumPy`：
```python
import pandas as pd
import numpy as np
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df.sort_values(["location", "date"], inplace=True)
```

然后我们提取一个 2-D 的每日计数数组，按国家分组（每行一个国家，每列一天）：
```python
countries = df["location"].unique()
daily_matrix = np.array([
   df[df["location"] == loc]["daily_vaccinations"].to_numpy()
   for loc in countries])
print("daily_matrix shape:", daily_matrix.shape)
```

现在，假设我们有一个 1-D 数组中的每个国家缩放因子：
```python
factors = np.random.rand(len(countries))
print("factors shape      :", factors.shape)
```

最好尝试直接应用缩放失败：
```python
scaled = daily_matrix * factors
# ValueError: operands could not be broadcast together with shapes (200,1500) (200,)
```

### 检查形状和推理

然后我们打印两个形状：
```
daily_matrix shape: (200,1500)
factors shape      : (200,)
```

我们可以让`NumPy`尝试对齐尾随维度：
- 第一个数组：(200, 1500)
- 第二个：(200,)

行与国家数量（200）匹配，但有 1,500 个每日列，因此我们需要每个列的匹配因子，而不是每行。

### 用于正确广播的显式重塑

我们将`factors`重塑为列向量，以便每个因子乘以其国家的整行：
```python
factors_col = factors.reshape(-1, 1)  # 形状 (200,1)
print("factors_col shape:", factors_col.shape)
```

现在广播规则对齐：
- (200,1500)
- (200,1)

`NumPy`自动将第二维度扩展到 1500 列。

### 应用固定的广播

然后我们计算缩放矩阵而没有错误：
```python
scaled = daily_matrix * factors_col
print("scaled shape       :", scaled.shape)
```

以下是预期的输出：
```
scaled shape       : (200, 1500)
```

下面的简单检查显示每个国家的第一天值乘以其因子：
```python
country0_vals = daily_matrix[0, :5]
country0_scaled = scaled[0, :5]
print("Original  :", country0_vals)
print("Factor    :", factors[0])
print("Scaled    :", country0_scaled)
```

在这里，你然后观察到`scaled[i, j] == daily_matrix[i, j] * factors[i]`对每个条目都成立。

通过检查形状并将因子数组重塑为列向量，你避免了`NumPy`广播错误，并确保每个国家的整个时间序列被正确缩放。当 1-D 数组必须乘以 2-D 数组的行或列而没有维度不匹配时，使用此模式。

## `Matplotlib`渲染修复

我们的图表在笔记本中看起来不错，但当我们从终端运行相同的脚本时，图形会变小或轴会重叠。我们需要在交互式绘图或保存文件时保持一致的视觉效果。首先，我们需要设置图形尺寸和分辨率。我们还需要选择一个在 Jupyter 和独立脚本中都能良好工作的后端，以便每个绘图在每个环境中都以相同的方式渲染。

所以在这里，我们创建`render_fixes.py`。
```bash
vim render_fixes.py
```

然后我们指定一个非交互式后端——`Agg`适用于脚本中的 PNG 输出：
```python
import matplotlib
matplotlib.use("Agg")  # 在脚本中使用非 GUI 后端
```

接下来，我们导入`pyplot`并调整全局设置：
```python
import matplotlib.pyplot as plt
# 为所有绘图设置默认图形尺寸和 DPI
plt.rcParams["figure.figsize"] = (10, 6) 
plt.rcParams["figure.dpi"]     = 150  
```

这将解释`rcParams`适用于每个图形，确保一致性而无需重复参数。

### 生成测试绘图

现在，我们加载样本数据并生成折线图：
```python
import numpy as np
# 用于演示的虚拟疫苗接种推出
days = np.arange(1, 31)
vaccines = np.random.randint(1000, 5000, size=30)
plt.plot(days, vaccines, linewidth=2, marker="o", alpha=0.8)
plt.title("Test Vaccination Trend")
plt.xlabel("Day of Month")
plt.ylabel("Doses Administered")
plt.grid(True, linestyle="--", alpha=0.5)
plt.tight_layout()  
plt.savefig("vaccination_trend.png")  # plt.show()  # 可选，但使用 Agg 时不显示
```

```bash
python render_fixes.py
```

运行脚本后，我们可以检查`vaccination_trend.png`。它应该与你的笔记本外观完全匹配。

如果你需要更高分辨率的演示文稿，那么我们可以覆盖 DPI：
```python
plt.savefig("vaccination_trend_hd.png", dpi=300)
```

这会生成 300 dpi 的图像，而不更改全局设置。

### 在笔记本中切换后端

当你返回 Jupyter 时，重置为内联后端以进行交互式查看：
```python
import matplotlib
matplotlib.use("module://ipykernel.pylab.backend_inline")
```

或者只需在单元格开头使用`%matplotlib inline`以恢复默认行为。

通过在脚本中将后端固定为`Agg`，通过`rcParams`设置`figure.figsize`和`figure.dpi`，以及使用带有显式 DPI 的`savefig`，你保证每个图表在笔记本中绘图或运行独立脚本时看起来都一样。

## 跟踪内存泄漏

尽管我们的分块处理循环有效，但在几十次迭代后 RAM 使用量稳步攀升，直到笔记本崩溃。我们需要找出内存积累的位置并释放未使用的对象，以便长时间运行的管道保持稳定。

所以在这里，我们打开一个名为`track_memory.py`的新脚本。
```bash
vim track_memory.py
```

### 安装‘memory_profiler’

我们首先安装分析器：
```bash
pip install memory_profiler
```

这引入了`@profile`装饰器和`memory_usage`函数。不需要进一步的安装。

### 分析函数

然后我们导入工具并编写一个示例处理函数：
```python
import pandas as pd
from memory_profiler import memory_usage
import gc
CSV_URL = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
def process_chunk(chunk):
   # 模拟一些工作
   result = chunk.dropna(subset=["daily_vaccinations"])
   summary = result["daily_vaccinations"].sum()
   return summary
def run_pipeline():
   totals = []
   for chunk in pd.read_csv(
       CSV_URL,
       usecols=["location", "date", "daily_vaccinations"],
       parse_dates=["date"],
       chunksize=100000
   ):
       totals.append(process_chunk(chunk))
       # 清除引用并收集垃圾
       del chunk
       gc.collect()
   return sum(totals)
```

然后我们可以装饰`run_pipeline`以逐行测量内存：
```python
@profile
def run_and_profile():
   total = run_pipeline()
   print(f"Total vaccinations since 2021: {total}")
```

```bash
mprof run track_memory.py
mprof plot
```

运行上述命令后，出现随时间变化的内存使用图。然后我们可以查看它以寻找表示泄漏的稳定上升趋势。

### 清除对象引用

在这里，我们可以注意到每个块之后的内存峰值。提醒一下，循环内的`del chunk`和`gc.collect()`确保没有剩余引用。如果你创建了中间`DataFrame`或大型数组，你也会删除它们：
```python
# 在循环内
intermediate = chunk[chunk["location"] == "USA"]
# 处理...
del intermediate
gc.collect()
```

### 使用‘memory_usage’进行测量

为了更多控制，我们可以在代码块周围调用`memory_usage`：
```python
from memory_profiler import memory_usage
mem_before = memory_usage()[0]
result = run_pipeline()
mem_after  = memory_usage()[0]
print(f"Memory before: {mem_before} MiB, after: {mem_after} MiB")
```

在这里，如果有最小的增加，那么确认你的清理有效。

有了这个，我们现在学会了使用`memory_profiler`定位内存泄漏，清除对象引用，并强制垃圾回收，以便迭代处理循环稳定运行而不会逐渐 RAM 膨胀。

## 总结

快速总结一下我们学到的内容：我们通过添加`_merge`指标检查了合并失败，并发现`location`列中不匹配的键类型和多余的空格阻止了正确的连接。我们通过去除空格并调整分类域来标准化这些键，然后重新运行`pd.merge`，这产生了完整的匹配。我们通过打印数组形状调试了`NumPy`广播错误，意识到（n,）因子数组需要重塑为（n,1），以便逐行乘法可以正确广播。

接下来，我们通过在脚本中设置`Agg`后端、通过`rcParams`配置`figure.figsize`和`dpi`以及使用带有显式 DPI 的`savefig`来修复跨环境的不一致绘图渲染，以保证在 Jupyter 和独立脚本中输出相同。我们通过使用`memory_profiler`分析识别了迭代处理循环中的内存泄漏，然后为临时`DataFrame`插入了`del`语句并调用`gc.collect()`以释放未使用的对象。通过这些食谱，我们将模糊的错误转变为对数据类型、形状、后端和内存使用的系统检查，应用有针对性的修复，恢复了`pandas`、`NumPy`和`matplotlib`工作流程的可靠性和性能。

# 第 9 章：高级数据检索和集成

## 概述

这是我们的最后一章。它带领我们了解从多个外部系统检索和集成数据的高级技术。首先，你将安排自动 API 拉取以定期更新你的疫苗接种数据集。

之后，你将连接到 MongoDB 并使用`PyMongo`使用基于文档的元数据，将其与现有的 CSV 记录合并以丰富你的表格。然后，你将学习如何以编程方式将大型文件卸载到 Amazon S3 和 Google Cloud Storage，并在需要时在 Python 脚本中检索它们。我们还将设置 Kafka 消费者以摄取实时疫苗接种流，并将其与`Pandas`中的历史批处理快照对齐。这将使你能够随时间维护一个单一的、连贯的`DataFrame`。我们将围绕你的 HTTP 请求实现稳健的重试和指数退避逻辑，以优雅地处理速率限制和网络故障。

最后，你将使用 GraphQL 查询和`requests`，将嵌套响应转换为扁平表，并将其与基于 REST 的数据混合。这创建了利用两种 API 优势的混合数据集。在本章结束时，你将构建一个完全自动化的、有弹性的数据管道，可以以最少的手动工作处理不同的来源和格式。

## 安排 API 拉取

如果我们的疫苗接种数据框可以保持最新而无需手动下载，那就太好了。每天手动获取 CSV 很麻烦且容易出错。我们想要一个自动任务，定期拉取最新数据——比如每天早上 8:00——以便我们的分析始终使用最新的记录。

所以再次，我们创建一个名为`scheduled_fetch.py`的脚本并安装轻量级的`schedule`库：
```bash
vim scheduled_fetch.py
pip install schedule
```

这引入了我们需要的调度函数。未来的食谱将假设它可用。

### 编写获取作业

在`scheduled_fetch.py`中，我们首先导入库并定义 URL：
```python
import pandas as pd
import schedule
import time
CSV_URL = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
```

然后我们定义一个函数来获取 CSV 并在本地保存：
```python
def fetch_latest():
   df = pd.read_csv(
       CSV_URL,
       usecols=["location", "date", "daily_vaccinations"],
       parse_dates=["date"]
   )
   df.to_csv("latest_vaccinations.csv", index=False)    
   print("Fetched and saved latest data:", pd.Timestamp.now())
```

### 安排作业

现在我们安排`fetch_latest`每天在 08:00 运行：
```python
schedule.every().day.at("08:00").do(fetch_latest)
```

如果我们更喜欢每小时以进行更频繁的更新，那么我们使用：
```python
schedule.every().hour.do(fetch_latest)
```

### 运行调度器循环

然后我们添加一个循环，使脚本保持活动状态并检查待处理任务：
```python
if __name__ == "__main__":
print("Scheduler started. Waiting for next fetch...")
   fetch_latest()  # 初始运行
   while True:
       schedule.run_pending()
       time.sleep(60)  # 每分钟检查一次
```

### 启动调度器

之后，我们在专用终端中或作为后台进程运行脚本：
```bash
python scheduled_fetch.py &
```

我们可以看到立即进行初始获取，然后在 08:00 进行每日更新。每次运行都会写入`latest_vaccinations.csv`，确保你的管道始终读取最新的数据。有了这个设置，你不再担心过时的输入。你的分析脚本可以简单地加载`latest_vaccinations.csv`，确信它反映了最新的数据。

## NoSQL 数据访问

可能存在这样一种情况：我们的疫苗接种 CSV 没有丰富的元数据，如区域代码或特殊属性，这些存储在 MongoDB 集合中。手动导出文档并将其转换为 CSV 很麻烦，特别是当它打乱我们的工作流程时。我们需要代码连接到 MongoDB，获取疫苗接种元数据作为文档，将它们转换为`DataFrame`，并将其与你现有的 CSV 记录合并以获得统一视图。

### 安装`PyMongo`

要安装，我们然后在活动虚拟环境中运行一个命令：
```bash
pip install pymongo python-dotenv
```

这引入了 MongoDB 驱动程序和`dotenv`支持。这些库不需要进一步的安装步骤。

### 存储 MongoDB 凭据

在我们的项目根目录中，我们然后创建或更新`.env`文件（永远不要提交此文件）：
```
MONGO_URI=mongodb+srv://username:password@cluster0.mongodb.net/mydb?retryWrites=true&w=majority
```

### 编写 MongoDB 访问脚本

首先，我们在编辑器中打开`nosql_access.py`并开始导入：
```python
import os
from dotenv import load_dotenv
import pandas as pd
from pymongo import MongoClient
```

然后我们加载环境变量并连接：
```python
load_dotenv()
uri = os.getenv("MONGO_URI")
if not uri:
    raise RuntimeError("MONGO_URI must be set in .env")
client = MongoClient(uri)
db = client["covid_db"]
meta_coll = db["vaccination_metadata"]
```

### 获取文档并创建`DataFrame`

然后我们查询所有元数据文档，只选择你需要的字段——`location`、`country_code`和`continent`：
```python
cursor = meta_coll.find(
   {},
   {"_id": 0, "location": 1, "country_code": 1, "continent": 1})
meta_list = list(cursor)
meta_df = pd.DataFrame(meta_list)
print(meta_df.head())
```

### 加载现有 CSV 记录

之后，我们像以前一样加载每日计数的主 CSV：
```python
vacc_df = pd.read_csv(
   "latest_vaccinations.csv",
   parse_dates=["date"])
```

### 将 NoSQL 元数据与 CSV 数据合并

如果我们在`location`上合并，它将用其代码和`continent`丰富每条每日记录：
```python
enriched = pd.merge(
   vacc_df,
   meta_df,
   on="location",
   how="left")
print(enriched.head())
print("Rows without metadata:", enriched["country_code"].isna().sum())
```

有了这个，我们确认每个`location`现在都携带`country_code`和`continent`（如果可用）。

### 验证和保存结果

最终的 info 检查确保数据类型和非空计数：
```python
print(enriched.info())
enriched.to_csv("vacc_with_metadata.csv", index=False)
print("Enriched data saved to vacc_with_metadata.csv")
```

我们现在已经将 MongoDB 中的基于文档的元数据集成到你的`pandas`工作流程中，将其与 CSV 记录连接以产生丰富的、统一的数据集。

## 云存储集成

我们可能希望在云中存储和检索大型疫苗接种 CSV 或模型工件，以便我们的本地磁盘保持干净，并且你的数据管道在分布式环境中运行。通过浏览器手动上传很慢且无法扩展，这很麻烦。我们需要代码可以将文件上传到 Amazon S3 或 Google Cloud Storage（GCS），并在需要时下载它们，所有这些都在同一个 Python 工作流程中。

### 安装云客户端

我们首先安装两个客户端：
```bash
pip install boto3 google-cloud-storage python-dotenv
```

这引入了 AWS 和 GCS SDK 以及用于管理凭据的`dotenv`。

### 设置凭据

然后我们创建一个`.env`文件（永远不要提交此文件），包含两个提供商的条目：
```
AWS_ACCESS_KEY_ID=YOUR_AWS_KEY  
AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET  
GCP_SERVICE_ACCOUNT_JSON=/path/to/service-account.json  
GCS_BUCKET_NAME=your-gcs-bucket  
S3_BUCKET_NAME=your-s3-bucket  
```

### 编写云上传脚本

然后我们打开`cloud_storage.py`并开始导入和凭据加载：
```python
import os
from dotenv import load_dotenv
load_dotenv()
# AWS
import boto3
s3 = boto3.client(
   "s3",
   aws_access_key_id=os.getenv("AWS_ACCESS_KEY_ID"),
   aws_secret_access_key=os.getenv("AWS_SECRET_ACCESS_KEY"))
# GCS
from google.cloud import storage
os.environ["GOOGLE_APPLICATION_CREDENTIALS"] = os.getenv("GCP_SERVICE_ACCOUNT_JSON")
gcs_client = storage.Client()
gcs_bucket = gcs_client.bucket(os.getenv("GCS_BUCKET_NAME"))
```

### 上传到 S3 和 GCS

接下来，我们定义一个函数，将本地文件推送到两个存储桶：
```python
def upload_to_cloud(local_path, s3_key=None, gcs_blob_name=None):
   s3_key = s3_key or os.path.basename(local_path)
   gcs_blob_name = gcs_blob_name or os.path.basename(local_path)
   # S3 上传
   s3.upload_file(local_path, os.getenv("S3_BUCKET_NAME"), s3_key)
   print(f"Uploaded to S3://{os.getenv('S3_BUCKET_NAME')}/{s3_key}")
   # GCS 上传
   blob = gcs_bucket.blob(gcs_blob_name)
   blob.upload_from_filename(local_path)
   print(f"Uploaded to GCS://{os.getenv('GCS_BUCKET_NAME')}/{gcs_blob_name}")
```

### 从 S3 和 GCS 下载

然后我们添加一个函数，将文件检索回本地磁盘：
```python
def download_from_cloud(cloud_key, local_path=None, provider="s3"):
   local_path = local_path or cloud_key
   if provider == "s3":
       s3.download_file(
           os.getenv("S3_BUCKET_NAME"), cloud_key, local_path
       )
       print(f"Downloaded S3://{os.getenv('S3_BUCKET_NAME')}/{cloud_key} to {local_path}")
   elif provider == "gcs":
       blob = gcs_bucket.blob(cloud_key)
       blob.download_to_filename(local_path)
       print(f"Downloaded GCS://{os.getenv('GCS_BUCKET_NAME')}/{cloud_key} to {local_path}")
   else:
       raise ValueError("Provider must be 's3' or 'gcs'")
```

### 演示工作流程

在`cloud_storage.py`的底部，我们添加一个快速演示：
```python
if __name__ == "__main__":
   # 假设 latest_vaccinations.csv 在本地存在
   local_file = "latest_vaccinations.csv"
   upload_to_cloud(local_file)    
   # 稍后或在其他地方，下载回来
   download_from_cloud(local_file, provider="s3")
   download_from_cloud(local_file, provider="gcs")
```

```bash
python cloud_storage.py
```

运行上述脚本后，我们可以看到每次上传和下载的确认消息，确保你的疫苗接种数据在本地和云存储之间无缝移动。

有了这个设置，我们可以将 S3 或 GCS 集成到你的数据管道中，将大型文件卸载到云中并按需获取它们——所有这些都在程序控制下，无需手动步骤。

## 流批合并

我们从 Kafka 流获取实时疫苗接种事件，我们也保存历史 CSV 快照。将原始流和平面文件组合成一个`DataFrame`很棘手，因为它们存在于不同的格式和时间窗口中。我们需要一个过程，可以获取传入的消息，将它们转换为`pandas`表，加载最新的 CSV 文件批次，合并它们而不重复，并保持它们正确的时序顺序以进行下游分析。

### 安装`kafka-python`

所以在这里，我们首先创建`stream_batch_merge.py`并安装 Kafka 客户端。
```bash
vim stream_batch_merge.py
pip install kafka-python
```

### 编写流批合并脚本

我们首先像在所有其他食谱中那样开始导入和配置：
```python
import json
import pandas as pd
from kafka import KafkaConsumer
```

然后我们定义 Kafka 主题和批处理文件的设置：
```python
KAFKA_TOPIC = "vaccination_events"
BATCH_FILE  = "historical_vaccinations.csv"
BOOTSTRAP_SERVERS = ["localhost:9092"]
```

### 消费固定窗口的消息

然后我们编写一个函数来收集，比如 5 秒的消息：
```python
def consume_stream(timeout=5):
   consumer = KafkaConsumer(
       KAFKA_TOPIC,
       bootstrap_servers=BOOTSTRAP_SERVERS,
       auto_offset_reset="latest",
       value_deserializer=lambda m: json.loads(m.decode("utf-8"))
   )
   records = []
   end_time = pd.Timestamp.now().timestamp() + timeout
   print("Consuming stream for", timeout, "seconds…")
   for message in consumer:
       records.append(message.value)
       if pd.Timestamp.now().timestamp() >= end_time:
           break
   consumer.close()
   return records
```

### 将流转换为`DataFrame`

之后，我们将收集的 JSON 解析为`DataFrame`：
```python
def stream_to_df(records):
   df_stream = pd.json_normalize(records)
    # 确保与批处理相同的列
   df_stream = df_stream[["location", "date", "daily_vaccinations"]]
   df_stream["date"] = pd.to_datetime(df_stream["date"])
   return df_stream
```

### 与历史批处理合并

有一个函数加载 CSV 快照并合并：
```python
def merge_with_batch(df_stream):
   df_batch = pd.read_csv(BATCH_FILE, parse_dates=["date"])
    # 组合并按 location+date 删除重复项
   combined = pd.concat([df_batch, df_stream], ignore_index=True)
   combined.drop_duplicates(subset=["location", "date"], keep="last", inplace=True)
    # 排序以保持时序完整性
   combined.sort_values(["location", "date"], inplace=True)
   combined.reset_index(drop=True, inplace=True)
    # 覆盖批处理文件以供下一个周期使用
   combined.to_csv(BATCH_FILE, index=False)
    print("Merged", len(df_stream), "stream records; batch now has", combined.shape[0], "rows")
   return combined
```

在`stream_batch_merge.py`的底部，我们然后编排所有步骤：
```python
if __name__ == "__main__":
# 1. 消费新事件
   records = consume_stream(timeout=5)
   if not records:
       print("No new events received.")
   else:
# 2. 转换为 DataFrame
       df_stream = stream_to_df(records)
       print(df_stream.head())
# 3. 与批处理 CSV 合并
       merged_df = merge_with_batch(df_stream)
       print(merged_df.tail(5))
```

```bash
python stream_batch_merge.py
```

运行上述脚本后，我们可以观察打印的消息，显示有多少事件到达、新行的预览以及最终的批处理大小。`merged_df`的尾部确认新的流行正确地与历史记录交错出现。

整个设置自动化了实时流和批处理快照的对齐。每次运行消费新事件，将它们合并到 CSV 中，删除重复项，按时间顺序排序，并写回统一的存储以供分析——无需手动拼接。

## 重试和退避逻辑

现在，尽管脚本从疫苗接种 API 获取数据，但偶尔的速率限制或网络故障会导致`requests.get`因 429 或 500 错误而失败。单次重试通常会成功，但如果没有退避，你就有敲击服务器的风险。我们需要包装我们的 HTTP 调用，以便失败触发一系列间隔的重试，指数退避以尊重 API 限制并从瞬态故障中优雅恢复。

### 安装‘tenacity’

我们首先安装`tenacity`和`requests`：
```bash
pip install tenacity requests
```

这引入了两个库。

### 编写重试装饰器

然后我们打开`retry_backoff.py`，导入工具并定义一个带有装饰器的获取函数：
```python
import requests
from tenacity import (
   retry,
   stop_after_attempt,
   wait_exponential,
   retry_if_exception_type)
API_URL = "https://api.somedomain.com/vaccinations"
@retry(
   retry=retry_if_exception_type((requests.exceptions.RequestException,)),
   stop=stop_after_attempt(5),
   wait=wait_exponential(multiplier=1, min=2, max=30),
   reraise=True)
def fetch_with_retry(params=None, headers=None):
    """使用重试和指数退避从 API 获取 JSON。"""
    response = requests.get(API_URL, params=params, headers=headers, timeout=10)
   response.raise_for_status()
   return response.json()
```

在上面，每个参数执行以下操作：
- `retry_if_exception_type`在网络和 HTTP 异常时重试。
- `stop_after_attempt(5)`在五次尝试后放弃。
- `wait_exponential`从 2 秒开始，每次加倍，上限为 30 秒。
- `reraise=True`在所有尝试失败时显示最终错误。

### 使用重试函数

在`retry_backoff.py`的底部，我们可以添加一个执行块：
```python
if __name__ == "__main__":
   try:
       data = fetch_with_retry(params={"date": "2021-10-01"})
       print("Fetched records:", len(data.get("records", [])))
   except Exception as e:
       print("Failed to fetch after retries:", e)
```

运行`python retry_backoff.py`后，它显示在发生瞬态故障时自动重试并带有间隔延迟。

### 不使用`tenacity`的自定义退避

如果你更喜欢最小依赖，那么尝试实现你自己的循环：
```python
import time
def fetch_with_backoff(params=None, max_attempts=5):
   delay = 2    
   for attempt in range(1, max_attempts + 1):
       try:
           resp = requests.get(API_URL, params=params, timeout=10)
           resp.raise_for_status()
           return resp.json()
       except requests.exceptions.RequestException as err:
           print(f"Attempt {attempt} failed: {err}")
           if attempt == max_attempts:
               raise
           time.sleep(delay)
           delay = min(delay * 2, 30)
```

你可以以相同的方式调用它：
```python
if __name__ == "__main__":
   try:
       data = fetch_with_backoff(params={"date": "2021-10-01"})
       print("Fetched records:", len(data.get("records", [])))
   except Exception as e:
       print("Final failure:", e)
```

通过将你的 HTTP 调用包装在重试和退避逻辑中——无论是使用`tenacity`还是自定义循环——你保护你的管道免受瞬态 API 故障和速率限制的影响，确保稳健、尊重的数据检索。

## GraphQL 和 REST 混合

我们可能需要按国家和日期的疫苗详细信息等信息，你可以从 GraphQL API 获取，而你的主要疫苗接种计数来自 REST CSV。手动查询 GraphQL 并将其嵌套 JSON 重塑为`pandas`很麻烦，与 REST 数据合并只会增加更多复杂性。我们必须编写代码发送 GraphQL POST 请求，将其响应规范化为扁平表，然后将这些结果与我们基于 CSV 的`DataFrame`合并，以便每条每日记录都携带计数和元数据。

所以在这里，我们首先打开`graphql_rest_hybrid.py`，并引入`requests`和`pandas`：
```bash
vim graphql_rest_hybrid.py
```
```python
import requests
import pandas as pd
```

然后我们定义两个端点：
```python
CSV_URL = (
   "https://github.com/owid/covid-19-data/"
   "raw/master/public/data/vaccinations/vaccinations.csv")
GRAPHQL_URL = "https://api.example.com/graphql"
```

### 编写 GraphQL 查询

接下来，我们创建一个包含查询的字符串，请求每个国家的`manufacturer`和`date`：
```python
query = """
query($start: String!, $end: String!) {
  vaccineRecords(filter: {date_between: {start: $start, end: $end}}) {
   country
   date
   manufacturer
  }
}"""
variables = {
   "start": "2021-01-01",
   "end":   "2021-12-31"}
```

### 获取和规范化 GraphQL 数据

然后我们发送 POST 请求并检查错误：
```python
resp = requests.post(
   GRAPHQL_URL,
   json={"query": query, "variables": variables},
   headers={"Content-Type": "application/json"})
resp.raise_for_status()
data = resp.json()["data"]["vaccineRecords"]
```

接下来，我们调用`pd.json_normalize`将记录列表展平为`DataFrame`：
```python
gdf = pd.json_normalize(data)
gdf["date"] = pd.to_datetime(gdf["date"])
print(gdf.head())
```

### 加载基于 REST 的疫苗接种计数

之后，我们通过 REST 拉取主 CSV：
```python
rdf = pd.read_csv(
   CSV_URL,
   usecols=["location", "date", "daily_vaccinations"],
   parse_dates=["date"])
```

### 合并 GraphQL 和 REST 数据

现在，让我们假设 GraphQL 中的`country`与我们 CSV 中的`location`匹配，所以我们在这些键上合并：
```python
combined = pd.merge(
   rdf,
   gdf.rename(columns={"country": "location"}),
   on=["location", "date"],
   how="left")
```

现在，有一个快速 info 检查确认计数和`manufacturer`元数据共存：
```python
print(combined.info())
print(combined.head())
```

### 验证混合表

我们现在也可以查找`manufacturer`缺失的行——表示该日期没有 GraphQL 记录：
```python
missing_meta = combined["manufacturer"].isna().sum()
print(f"Rows without manufacturer info: {missing_meta}")
```

之后，我们检查其中一些以确保逻辑正确，然后保存丰富的表：
```python
combined.to_csv("vaccinations_with_manufacturer.csv", index=False)
print("Saved hybrid data with manufacturer metadata")
```

通过这种方法，我们无缝地查询 GraphQL 端点，将其嵌套 JSON 展平为`pandas`表，并将其与基于 REST 的 CSV 数据合并。我们最终的`DataFrame`同时携带来自两个来源的每日疫苗接种计数和元数据，准备好进行统一分析。

## 总结

我们已经到达本章和本书的结尾。我们学习了如何安排每日 API 拉取以自动获取最新的疫苗接种 CSV，确保我们的数据保持最新而无需手动干预。使用`PyMongo`，我们连接到 MongoDB，检索基于文档的元数据，并将其与`Pandas`中的 CSV 记录无缝合并。我们通过使用`Boto3`上传和下载大型文件到 S3 以及 Google Cloud Storage 到 GCS 来集成云存储，将这些操作直接嵌入到我们的工作流程中。

我们通过使用 Kafka 获取有关疫苗接种的信息，将其转换为`DataFrame`，将其添加到旧 CSV 文件中，并确保顺序相同来处理大量数据。为了保护我们的 API 调用免受速率限制和瞬态故障的影响，我们使用`Tenacity`将请求包装在重试和退避逻辑中，并演示了自定义实现。最后，我们查询 GraphQL 端点，使用`json_normalize`函数将其嵌套 JSON 展平为`Pandas`表，并将这些结果与我们基于 REST 的疫苗接种计数合并。每个食谱都演示了如何自动化和组合各种数据源，包括 REST、JSON、NoSQL、云存储、流和 GraphQL，到统一的、分析就绪的`DataFrame`中。

## 致谢

我非常感谢 GitforGits，在整个撰写本书的过程中，他们始终如一的热情和明智的建议。他们的知识和仔细的编辑帮助确保了这篇文章对所有阅读水平和理解能力的人都有用。此外，我要感谢参与出版过程的每个人，感谢他们为使本书成为现实所做的努力。他们的努力，从文字编辑到广告，使这个项目成为今天的样子。

最后，我要向所有在我一生中给予我无条件的爱和鼓励的人表示感谢。他们的支持对于完成这本书至关重要。我感谢你在这项努力中的帮助以及你对我职业生涯的持续兴趣。

谢谢
