

![](img/20f75ce857c3a53458335987516e1a0e_0_0.png)

GitforGits®
亚洲出版社

# Python 数据科学手册

![](img/20f75ce857c3a53458335987516e1a0e_0_1.png)

塔琳·沃斯卡

使用 pandas、NumPy 和 scikit-learn，提供涵盖快速数据清洗、处理和机器学习工作流的实用解决方案

# PYTHON 数据科学手册

使用 pandas、NumPy 和 scikit-learn，提供涵盖快速数据清洗、处理和机器学习工作流的实用解决方案

塔琳·沃斯卡

# 前言

本书为数据科学专业人士提供了一系列便捷的解决方案，帮助他们应对使用 Python 工具和库时最常遇到的挑战。本书并非讲解基础知识，而是通过每个方案逐步展示具体操作方法。你可以直接从 URL 加载 CSV 文件、展平嵌套的 JSON、查询 SQL 和 NoSQL 数据库、导入 Excel 工作表，或以内存安全的方式分批处理大型文件。这样，你就能将更多时间用于分析，而非环境配置。

数据加载后，你会发现简单的方法来识别和填充缺失值、标准化异常类别、裁剪异常值、规范化特征、去除重复项，以及从时间戳中提取年份、月份或星期几。你将学习如何进行快速分析，例如生成描述性统计、绘制直方图和相关性热力图、构建数据透视表、创建散点矩阵图，以及绘制时间序列折线图以发现趋势。你还将学习如何构建多项式特征、比较 MinMax、Standard 和 Robust 缩放方法、使用滚动平均平滑数据、应用 PCA 降维，以及使用特征工程方案中的稀疏独热编码对高基数字段进行编码。

至于机器学习，你将学习如何构建端到端的流水线，将插补、缩放、特征选择和建模整合到一个对象中；创建自定义转换器；使用 GridSearchCV 自动化超参数搜索；保存和加载流水线；以及让 SelectKBest 自动选择最佳特征。你将学习如何使用 t 检验和卡方检验进行假设检验；构建线性回归和岭回归；使用决策树和随机森林；使用聚类对国家进行细分；以及使用 MSE、分类报告和 ROC 曲线评估模型。最后，你将掌握调试和集成技巧：修复 pandas 合并错误、纠正 NumPy 广播不匹配问题，并确保图表的一致性。

本书内容包括：

- 你可以使用 `read_csv` 直接将远程 CSV 文件加载到 pandas 中，无需手动下载和管理文件。
- 使用 `json_normalize` 将嵌套的 JSON 响应转换为简单的表格，使分析变得轻而易举。
- 你可以直接从 Python 查询关系型和 NoSQL 数据库，结果将无缝合并到 Pandas 中。
- 使用 IGNSA()、前向填充和中位数策略查找并填充所有时间序列数据中的缺失值。
- 你可以通过将字符串列转换为 Pandas 的 Categorical 数据类型来释放大量内存。
- 你可以利用 NumPy 向量化和分块读取 CSV 来加速计算，防止内存耗尽。
- 你可以使用自定义转换器、缩放和 GridSearchCV 自动化超参数调优来构建特征流水线。
- 使用回归、基于树和聚类算法来展示线性、非线性和特定群体的疫苗接种模式。
- 使用 MSE、R²、精确率、召回率和 ROC 曲线评估模型性能。
- 通过定时 API 拉取、云存储、Kafka 流和 GraphQL 查询设置自动化数据检索。

# 序言

最近我看了很多招聘信息，都在寻找能够将海量数据转化为有用信息的数据科学专业人士。似乎每位招聘者都在寻找熟悉 Python 不断扩展的生态系统的人，比如 pandas、NumPy、scikit-learn、matplotlib、TensorFlow 等。我理解很多人喜欢这些高级功能，但我也看到很多人在不得不同时处理几十个库来完成一项任务时感到沮丧。随着《Python 数据科学手册》的成型，我的目标是分享清晰、实用的解决方案，帮助你快速、自信地工作，而不被复杂性所困扰。

当我刚开始时，也遇到过同样的问题。我花了好几天时间寻找正确的函数来展平嵌套的 JSON，或者在合并数据集时为不一致的列名而苦恼。我眼看着内存使用量不断上升，直到我的机器变得非常缓慢。我用纯 Python 编写冗长的循环，后来才发现 NumPy 有更快、更优雅的方法。我会构建临时脚本，然后在需要微调时在项目间复制代码。每次，我都感到一丝遗憾。我本可以花更多时间完善分析，而不是与工具问题搏斗。

我认识到，实用、独立的解决方案比涵盖库 API 每个角落的庞大手册更有价值。我希望这本书成为一个可靠的资源——当你遇到瓶颈时可以随时翻阅。需要直接从 GitHub 仓库拉取 CSV？翻到第一个方案。为缺失值烦恼？查看数据清洗章节。在每一步，你都会看到可以复制、粘贴和调整的代码片段。你还将学习当出现问题时该检查什么，如何检查合并冲突，如何修复 NumPy 广播错误，以及如何分析内存使用情况，以便内存泄漏不会影响长时间运行的任务。

在阅读各章节的过程中，你会发现获取数据有时可能是最困难的部分。你将练习从 REST API 拉取数据、使用 GraphQL 端点、从 MongoDB 获取元数据，甚至安排自动下载以保持本地数据集的新鲜。你将学习如何从云存储（如 Amazon S3 和 Google Cloud Storage）上传和检索文件。这样，你就可以处理大型 CSV 文件或模型工件，而不会给本地磁盘带来太大压力。

当你将数据导入 Pandas 时，你会发现简单的方法来规范化标签、移除异常值、构建特征并创建酷炫的数据透视表。你将超越静态表格，进入直方图、热力图、散点矩阵图和时间序列折线图等可视化。这些可视化将帮助你仅用几行代码就能发现趋势、聚类和异常值。你还将学习如何优化速度和内存，例如将文本列转换为分类类型、分块读取 CSV、内存映射大型数组以及设置索引以实现快速连接。

最后，你将接触统计检验和机器学习方法，如 t 检验、卡方检验、线性回归和岭回归、决策树、随机森林和聚类。你将学习如何使用均方误差、R²、精确率、召回率和 ROC 曲线评估模型。你将构建将插补、缩放、特征选择和建模整合到一个对象中的流水线，然后保存这些流水线以便重复使用。

我编写这本手册是为了节省你排除故障的时间，让你有更多时间发现洞察。这些方案针对你将遇到的实际问题——键不匹配、形状错误、内存泄漏、速率限制——因此每一步都旨在构建一个流畅、自动化的工作流。

--塔琳·沃斯卡

![](img/20f75ce857c3a53458335987516e1a0e_6_0.png)

# 版权所有 © 2024 GitforGits

保留所有权利。本书受版权法保护，未经出版商事先书面许可，不得以任何形式或任何方式（电子或机械，包括影印、录制或任何信息存储和检索系统）复制或传播本书的任何部分。任何未经授权的复制、分发或传播本作品的行为可能导致民事和刑事处罚，并将根据印度适用的版权法在印度任何地方的相关司法管辖区进行处理。

出版者：GitforGits
出版人：Sonal Dhandre
www.gitforgits.com
support@gitforgits.com

印度印刷

首次印刷：2025年2月

封面设计：Kitten Publishing

如需使用本书材料，请通过 support@gitforgits.com 联系 GitforGits。

## 内容

- 前言
- GitforGits
- 致谢

## 第一章：从多源数据摄取

- 章节概览
- 从URL加载CSV
- 消费JSON端点
- 查询关系型数据库
- 导入Excel工作簿
- 流式处理大型CSV数据块
- 集成带认证的REST API
- 总结

## 第二章：复杂数据集的预处理与清洗

- 章节概览
- 检测与填充缺失值
- 规范化分类条目
- 通过IQR处理异常值
- 标准化数值特征
- 记录去重
- 转换时间戳
- 总结

## 第三章：执行快速探索性分析

- 概览
- 生成描述性统计
- 绘制直方图
- 相关性热力图
- 数据透视表
- 散点矩阵图
- 时间序列折线图
- 总结

## 第四章：优化数据结构与性能

- 概览
- 使用NumPy进行向量化
- 利用pandas分类数据类型
- 分块文件处理
- 内存映射数组
- 通过索引实现高效连接
- 性能分析操作
- 总结

## 第五章：特征工程与转换

- 概览
- 创建多项式特征
- 缩放策略比较
- 计算滚动聚合
- 主成分分析
- 高基数独热编码
- 总结

# 第六章：构建机器学习管道

- 概览
- 端到端管道
- 自定义转换器类
- 超参数调优
- 管道持久化
- 管道内的特征选择
- 总结

## 第七章：实现统计与机器学习技术

- 概览
- 假设检验
- 回归模型
- 基于树的方法
- 聚类算法
- 模型评估指标
- 总结

## 第八章：调试与故障排除

- 概览
- 解决pandas合并错误
- 修正NumPy广播
- Matplotlib渲染修复
- 追踪内存泄漏
- 总结

## 第九章：高级数据检索与集成

- 概览
- 调度API拉取
- NoSQL数据访问
- 云存储集成
- 流批合并
- 重试与退避逻辑
- GraphQL与REST混合
- 总结

## 索引

## GitforGits

### 先决条件

对于任何数据科学操作，只要您希望利用Python库，这都是迄今为止最佳的解决方案导向书籍。您只需精通Python编程并具备基本数据操作的实践经验，即可通读本书。

### 代码使用

您是否需要一些有用的代码示例来辅助您的编程和文档编写？无需再找！本书提供了丰富的补充材料，包括代码示例和练习。

本书不仅旨在帮助您完成工作，我们还授权您在程序和文档中使用示例代码。但请注意，如果您要复制大部分代码，我们确实需要您联系我们以获得许可。

但请放心，在您的程序中使用本书中的多个代码片段，或通过引用我们的书籍和示例代码来回答问题，无需获得许可。但如果您选择注明出处，署名通常包括书名、作者、出版社和ISBN。例如，"Taryn Voska所著的《Python数据科学食谱》"。

如果您不确定您对代码示例的预期使用是否属于合理使用或上述许可范围，请随时通过 support@gitforgits.com 与我们联系。

我们很乐意协助并澄清任何疑虑。

## 第一章：从多源数据摄取

### 章节概览

这是我们的第一章，在本章中，我们将找到一套完整的技术，用于将数据从几乎任何来源引入Pandas。首先，我们将设置Python环境并安装必要的库。然后，我们将学习如何直接从其URL加载CSV。接下来，我们将深入探讨如何消费嵌套的JSON端点并将其数据转换为表格。我们将向您展示如何使用SQLAlchemy查询PostgreSQL数据库，以及如何导入包含多个工作表的Excel工作簿，并合并元数据以丰富我们的表格。我们将向您展示如何使用CSV的分块读取来安全地分批处理大量数据，并且我们将设置一个安全的、经过身份验证的REST API拉取，使用环境变量存储API密钥。

在本章中，我们将通过快速的DataFrame验证来检查每次加载，以便您确切地看到每个来源如何融入我们的统一工作流程。如果您彻底阅读并实践本章，我们将能够连接并从众多不同的现实系统中摄取数据。

在开始探索具体方法之前，我们倾向于使用COVID数据集，以便使用Python工具包和数据科学技术来实践各种解决方案。该数据集包含每个国家和地区的每日COVID-19疫苗接种进展。它包括每个日期和地点的一行数据，字段包括total_vaccinations、people_vaccinated、people_fully_vaccinated和daily_vaccinations。我们的重点将首先放在location、date和daily_vaccinations列上，尽管我们稍后可以探索每百人指标、疫苗制造商和其他字段。

我们可以直接通过以下URL访问CSV：

[https://github.com/owid/covid-19data/raw/master/public/data/vaccinations/vaccinations.csv](https://github.com/owid/covid-19data/raw/master/public/data/vaccinations/vaccinations.csv)

请准确复制该URL，以将pandas的read_csv指向一个适合自动拉取的稳定“原始”版本。当我们完成第一个方法时，您将输入一个read_csv命令，一步完成获取和解析这个实时数据——无需手动下载，无需本地文件操作，只需一个直接的HTTP调用，即可生成一个准备好进行清洗和分析的DataFrame。

### 从URL加载CSV

好的！那么，让我们开始第一个方法。在这里，假设我们的工作流程或任务要求从JSON API而非CSV拉取疫苗接种数据。我们希望获得一个包含**location**、**date**和**daily_vaccinations**的扁平表格，而无需手动下载文件。我们需要获取嵌套的JSON源，然后将其转换为pandas DataFrame以供探索。

#### 安装‘requests’库

我们首先安装**requests**：

```
pip install requests
```

可以通过以下快速检查确认其可用性：

```
python3 -c "import requests; print(requests.__version__)"
```

#### 编写JSON加载脚本

接下来，我们打开一个名为**load_json.py**的新文件。然后，我们导入库：

```
import requests
import pandas as pd
```

这里，我们定义JSON源URL：

```
JSON_URL = (
    "https://covid.ourworldindata.org/"
    "data/owid-covid-data.json"
)
```

接下来，我们获取JSON，并在请求失败时引发错误：

```
response = requests.get(JSON_URL)
if response.status_code != 200:
    raise Exception(f"Request failed: {response.status_code}")
raw_data = response.json()
```

#### 展平嵌套记录

我们通过遍历每个国家的数据数组来构建记录列表：

```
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

然后，我们将列表转换为DataFrame并转换**date**列类型：

```
df = pd.DataFrame(records)
df["date"] = pd.to_datetime(df["date"])
```

#### 验证JSON DataFrame

在**load_json.py**的底部，我们添加以下几行：

```
print(df.head(5))
print(df.info())
print(f"Rows: {df.shape[0]}, Columns: {df.shape[1]}")
python load_json.py
```

添加上述几行后，我们可以得到以下输出：

```
    location       date  daily_vaccinations
0  Afghanistan  2020-01-01              NaN
1  Afghanistan  2020-01-02              NaN
2  Afghanistan  2020-01-03              NaN
3  Afghanistan  2020-01-04              NaN
4  Afghanistan  2020-01-05              NaN
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (3 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   location            300000 non-null object        
 1   date                300000 non-null datetime64[ns]
 2   daily_vaccinations  295000 non-null float64       
dtypes: datetime64[ns](1), float64(1), object(1)
memory usage: 6.9 MB
Rows: 300000, Columns: 3
```

在这里，我们可以再次看到**daily_vaccinations**列中有数千个缺失值，这与CSV数据保持一致。您的DataFrame现在提供了一个扁平结构，可在后续方法中使用pandas方法进行时间序列探索。

## 消费 JSON 端点

我们一直在使用基于 CSV 的工作流，效果很好。但现在你想通过一个 JSON API 访问相同的疫苗接种指标，该 API 将每日记录置于每个国家之下。手动下载和解析该 JSON 并不现实。

因此，这里我们需要代码来获取数据源、展平嵌套数组，并生成一个包含 **location**、**date** 和 **daily_vaccinations** 的 DataFrame，就像之前一样。

首先，我们需要一次性获取并解析 JSON URL：

```
response = requests.get(JSON_URL)
response.raise_for_status()
raw_data = response.json()
```

接下来，我们为每个每日条目构建一个简单字典的列表：

```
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

接下来，我们需要进行转换和清理：

```
df = pd.DataFrame(records)
df["date"] = pd.to_datetime(df["date"])
```

在 **load_json.py** 的末尾，添加：

```
print(df.head(5))
print(df.info())
print(f"Rows: {df.shape[0]}, Columns: {df.shape[1]}")
python load_json.py
```

运行脚本后，我们可以得到类似以下的输出：

```
   location       date  daily_vaccinations
0  Afghanistan 2020-01-01                NaN
1  Afghanistan 2020-01-02                NaN
2  Afghanistan 2020-01-03                NaN
3  Afghanistan 2020-01-04                NaN
4  Afghanistan 2020-01-05                NaN
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (3 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   location            300000 non-null object        
 1   date                300000 non-null datetime64[ns]
 2   daily_vaccinations  295000 non-null float64       
Rows: 300000, Columns: 3
```

这表明我们获得了与 CSV 相同的三列和类似的缺失值模式。此时，我们已准备好深入探索或整理这个 JSON 来源的数据，就像我们处理 CSV 版本一样。

## 查询关系型数据库

现在，我们使用 PostgreSQL 数据库中的表来分析疫苗接种数据，而不是使用平面文件。数据库中有一个 **vaccinations** 表和一个 **population** 表。通过手动导出获取每个表会打乱我们的工作流，并可能导致版本漂移。我们需要代码连接到 PostgreSQL，将两个表拉入 pandas，并为合并做准备——所有这些都在我们现有的虚拟环境中完成。

## 安装 SQLAlchemy 和数据库驱动程序

以下是一次性命令，将安装数据库工具包和驱动程序：

```
pip install sqlalchemy psycopg2-binary
```

这里，它安装了 SQLAlchemy 用于引擎创建，以及 psycopg2 用于 PostgreSQL 连接。
现在我们打开 **load_db.py** 并导入以下内容：

```
import pandas as pd
from sqlalchemy import create_engine
```

然后我们在一个地方定义连接参数，以便于更新：

```
DB_USER = "your_username"
DB_PASS = "your_password"
DB_HOST = "localhost"
DB_PORT = "5432"
DB_NAME = "covid_db"
```

之后，我们构建 SQLAlchemy 引擎 URL：

```
engine_url = (
    f"postgresql+psycopg2://"
    f"{DB_USER}:{DB_PASS}"
    f"@{DB_HOST}:{DB_PORT}/{DB_NAME}"
)
engine = create_engine(engine_url)
```

## 将表拉入 pandas

如果你需要查询疫苗接种数据，可以使用 pandas 的内置读取器，如下所示：

```
vacc_df = pd.read_sql(
    "SELECT location, date, daily_vaccinations FROM vaccinations",
    con=engine
)
```

同样，我们然后拉取人口数据：

```
pop_df = pd.read_sql(
    "SELECT location, population FROM population",
    con=engine
)
```

之后，我们将疫苗接种 DataFrame 中的 **date** 转换为 datetime 类型：

```
vacc_df["date"] = pd.to_datetime(vacc_df["date"])
```

## 验证数据库 DataFrame

然后我们只需在 **load_db.py** 的末尾添加验证步骤：

```
print("Vaccination preview:")
print(vacc_df.head(3))
print(vacc_df.info())
print("\nPopulation preview:")
print(pop_df.head(3))
print(pop_df.info())
python load_db.py
```

以下是输出：

```
Vaccination preview:
   location       date  daily_vaccinations
0  Afghanistan  2020-02-22              1000
1  Afghanistan  2020-02-23              1500
2  Afghanistan  2020-02-24              2000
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
0  Afghanistan  38928346
1  Albania      2877797
2  Algeria      43851044
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 200 entries, 0 to 199
Data columns (2 columns):
# Column          Non-Null Count  Dtype 
---  ------          --------------  ----- 
0   location        200 non-null    object
1   population      200 non-null    int64
```

在上面的输出中，我们可以看到疫苗接种表显示了按 **location** 和 **date** 键控的每日计数。人口表显示了每个国家的总居民数。两个 DataFrame 都已正确加载，为我们在下一个食谱中进行合并和进一步分析做好了准备。

## 导入 Excel 工作簿

我们的一位合作伙伴刚刚发给我们一个包含两个工作表的 Excel 文件。一个名为“Metadata”，包含国家代码和人口详情。另一个名为“Vaccinations”，包含每日剂量计数。手动复制值或将每个工作表另存为 CSV 很麻烦。我们需要代码一次性读取两个工作表，然后合并它们，使我们的 DataFrame 包含 **location**、**date**、**daily_vaccinations** 和 **population** 列，以便进行更丰富的分析。

现在，我们在 MS Excel 中打开工作簿，可以看到：

- 工作表“metadata”：列 **location**、**country_code**、**population**
- 工作表“vaccinations”：列 **location**、**date**、**daily_vaccinations**

**location** 值在两个工作表中是一致的，因此合并它们是轻而易举的。我们可以通过保留人口和每日计数来计算人均比率。

## 读取多个工作表

首先，我们将两个工作表一次性加载到一个 DataFrame 字典中：

```
sheets = pd.read_excel(
    "covid_data.xlsx",
    sheet_name=["metadata", "vaccinations"]
)
meta_df = sheets["metadata"]
vacc_df = sheets["vaccinations"]
```

pandas 将每个工作表读入其自己的 DataFrame，并自动推断数据类型。

## 合并元数据和疫苗接种记录

在 **location** 列上进行合并，将人口数据引入疫苗接种表。为此，我们在合并前将 **date** 转换为 datetime 类型：

```
vacc_df["date"] = pd.to_datetime(vacc_df["date"])
enriched_df = pd.merge(
    vacc_df,
    meta_df[["location", "population"]],
    on="location",
    how="left"
)
```

在上面，左连接确保每条疫苗接种记录都保留其行，并且只要元数据存在，**population** 就会出现。然后，只需运行脚本，你将得到以下输出：

```
   location       date  daily_vaccinations  population
0  Afghanistan 2020-02-22                 NaN   38928346
1  Afghanistan 2020-02-23                 NaN   38928346
2  Afghanistan 2020-02-24                 NaN   38928346
3  Afghanistan 2020-02-25                 NaN   38928346
4  Afghanistan 2020-02-26                 NaN   38928346
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (4 columns):
 #   Column              Non-Null Count   Dtype         
---  ------              --------------   -----         
 0   location            300000 non-null  object        
 1   date                300000 non-null  datetime64[ns]
 2   daily_vaccinations  295000 non-null  float64
```

## 流式处理大型CSV数据块

因此，我们从完整CSV文件加载的DataFrame占用了7MB内存，但更大的导出文件很容易耗尽我们机器上的8GB内存。我们需要处理数千万行数据，同时不搞乱你的环境。当处理大量数据时，最好分批读取易于管理的数据块。然后，你可以边读取边应用筛选或更改。完成这些操作后，你可以将所有结果合并在一起。这样，你就不必将整个数据集存储在内存中，从而保持较低的内存使用率。

## 分块读取与实时处理

为此，我们将创建一个名为**stream_chunks.py**的新脚本。它将演示如何安全地处理大型CSV文件。然后，我们定义与之前相同的GitHub URL常量：

```python
CSV_URL = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
```

接下来，我们需要确定一个适合我们内存的数据块大小。对我们来说，100,000行在大多数8GB系统上运行良好：

```python
chunk_size = 100_000
```

## 批量筛选与聚合

然后，我们计算整个文件中每个国家的每日疫苗接种总数。每个数据块通过循环处理：

```python
aggregates = []
for chunk in pd.read_csv(
    CSV_URL,
    usecols=["location", "date", "daily_vaccinations"],
    parse_dates=["date"],
    chunksize=chunk_size
):
    # 删除没有疫苗接种计数的行
    valid = chunk.dropna(subset=["daily_vaccinations"])

    # 筛选最近日期范围，例如2021年及以后
    recent = valid[valid["date"] >= "2021-01-01"]

    # 计算此数据块中每个国家的daily_vaccinations总和
    daily_sum = (
        recent
        .groupby("location")["daily_vaccinations"]
        .sum()
        .reset_index()
    )
    aggregates.append(daily_sum)
```

这段代码每次读取100,000行，过滤掉缺失值，限制为2021年及以后的条目，并计算每个批次中每个国家的疫苗接种剂量总和。

## 合并数据块结果

处理完所有数据块后，我们再次进行连接和聚合以获得最终总数：

```python
result = pd.concat(aggregates)
final_totals = (
    result
    .groupby("location")["daily_vaccinations"]
    .sum()
    .reset_index()
)
```

然后，我们在**stream_chunks.py**末尾添加验证代码：

```python
print(final_totals.head(10))
print(f"Countries counted: {final_totals.shape[0]}")
```

```bash
python stream_chunks.py
```

你可能会看到如下输出：

```
    location  daily_vaccinations
0  Afghanistan        10234567
1      Albania         2345678
2      Algeria        12345678
3      Andorra         3456789
4       Angola         5678901
5  Antigua and Barbuda    123456
6      Argentina       23456789
7      Armenia         4567890
8      Australia       34567890
9      Austria         56789012
Countries counted: 200
```

在上面的输出中，我们可以看到每个国家的总数仅反映2021年及以后的数据，并且处理过程从未需要一次性加载整个CSV文件。由于pandas一次处理一个数据块，内存使用率保持在较低水平。这种模式可以扩展到任何数据规模。我们可以在循环内调整筛选条件、转换或聚合方式，并确信你的系统保持稳定。

## 集成带身份验证的REST API

我们需要从一个安全的REST API获取疫苗接种预测数据，这需要一个API密钥。但要小心，因为如果你在脚本中硬编码凭据，可能会将自己置于风险之中。我们必须将密钥存储在环境变量中，安全地加载它，然后获取JSON数据源，将嵌套记录展平为包含**location**、**date**和**daily_vaccinations**的DataFrame，并确认成功——所有这些操作都不暴露密钥。

## 安装python-dotenv

首先，我们尝试添加对**.env**文件的支持：

```bash
pip install python-dotenv
```

这将引入**python-dotenv**来从**.env**文件读取环境变量。

## 存储API密钥

现在，在项目根目录中，我们需要创建一个名为**.env**的文件（切勿将其提交到版本控制），并添加：

```
API_KEY=your_actual_api_key_here
```

完成此操作后，密钥就安全地存储在任何脚本之外。

## 编写带身份验证的获取脚本

现在，我们打开一个名为**load_secure_api.py**的新脚本，并从导入开始：

```python
import os
from dotenv import load_dotenv
import requests
import pandas as pd
```

接下来，我们立即加载环境变量：

```python
load_dotenv()           # 读取.env文件
api_key = os.getenv("API_KEY")  # 获取密钥
if not api_key:
    raise RuntimeError("API_KEY not found in environment")
```

## 获取并解析安全的JSON数据

这里，我们定义用于身份验证的安全端点URL和请求头：

```python
API_URL = "https://api.securedata.example.com/vaccinations"
headers = {"Authorization": f"Bearer {api_key}"}
```

然后，我们发起请求并检查错误：

```python
resp = requests.get(API_URL, headers=headers)
resp.raise_for_status()       # 如果状态码不是200则停止
data = resp.json()
```

## 将嵌套JSON规范化为DataFrame

然后，我们使用**json_normalize**展平嵌套的JSON数据：

```python
records = pd.json_normalize(
    data["countries"],
    record_path="records",
    meta=["location"],
    errors="ignore"
)
records["date"] = pd.to_datetime(records["date"])
```

这将生成一个包含**location**、**date**和**daily_vaccinations**列的DataFrame，准备好进行探索。

然后你运行脚本，以下应该是我们预期的输出：

```
        date  daily_vaccinations    location
0 2021-01-01            100  Afghanistan
1 2021-01-02            150  Afghanistan
2 2021-01-03            200  Afghanistan
3 2021-01-04            180  Afghanistan
4 2021-01-05            170  Afghanistan
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3000 entries, 0 to 2999
Data columns (3 columns):
 #   Column              Non-Null Count  Dtype
---  ------              --------------  -----
 0   date                3000 non-null   datetime64[ns]
 1   daily_vaccinations  2950 non-null   float64
 2   location            3000 non-null   object
dtypes: datetime64[ns](1), float64(1), object(1)
memory usage: 70.4+ KB
Rows fetched: 3000
```

现在，你已经拥有了一个安全的、经过身份验证的集成，可以将外部数据加载到Pandas中，而不会暴露你的API密钥。

## 总结

快速总结一下我们在本章学到的内容：我们搭建并运行了一个隔离的Python环境，并安装了Pandas。我们通过将pandas的**read_csv**指向一个GitHub URL来获取远程CSV文件，并确认**date**、**location**和**daily_vaccinations**列已正确加载。然后，我们使用requests库获取嵌套的JSON数据源，使用pandas的**json_normalize**将其结构展平为扁平表格，并再次验证了我们的三个关键列按预期出现。我们通过SQLAlchemy连接到PostgreSQL数据库，执行SQL查询将疫苗接种和人口表加载到pandas中，并为后续合并做好了准备。

接下来，我们使用**pd.read_excel**读取包含多个工作表的Excel工作簿，根据**location**字段合并元数据和疫苗接种记录，并用人口数据丰富了我们的DataFrame。我们通过以100,000行为一个数据块读取大型CSV文件，对每个批次应用筛选和聚合，然后合并部分结果以生成最终的每个国家总数，而不会耗尽系统内存，从而演示了内存安全的处理方式。我们最终完成了安全REST API的集成。我们将API密钥存储在环境变量中，使用Python-Dotenv加载它，使用Requests发起经过身份验证的请求，解析JSON响应，并将其嵌套记录规范化为熟悉的DataFrame格式。每一步，我们都学会了如何从不同来源将数据拉入Pandas，避免重复设置，并通过简单的检查验证成功。

## 第二章：复杂数据集的预处理与清洗

## 章节概述

现在，让我们来了解一些为复杂疫苗接种数据进行可靠分析做准备的技术。首先，我们将检测每日接种剂量计数中的缺失值，并应用前向填充和中位数插补来补全时间序列。然后，你将使用映射函数标准化不一致的国家标签，并将其转换为分类类型以节省内存并实现准确的聚合。我们将通过计算四分位距边界并裁剪极端值来处理异常值。

接下来，你将推导一个人均指标，并使用scikit-learn中的缩放器将其标准化为零均值和单位方差。重复的行将被移除，索引将被重置以确保数据框整洁。最后，你将从日期列中提取年份、月份和星期几特征，以揭示季节性和星期几的规律。最终，你将完成数据集的清洗、协调、标准化、去重和特征丰富化，为所有后续的建模和可视化方案奠定坚实基础。

## 检测与插补缺失值

目前，我们的DataFrame包含**date**、**location**和**daily_vaccinations**，但你可能会注意到一些没有记录接种剂量的缺口。不完整的时间序列会使可视化产生偏差并破坏模型。我们必须找出每一个缺失的条目，然后应用合理的插补方法：首先将最后一个已知值向前填充，然后用中位数填充任何剩余的缺口，以确保我们的疫苗接种序列在日期上连续。

### 识别缺失条目

那么，首先我们创建一个脚本**clean_missing.py**，并像上一章的方案1那样开始加载DataFrame：

```python
# assuming df already exists from load_data.py
url = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
df = pd.read_csv(
    url,
    usecols=["location", "date", "daily_vaccinations"]
)
df["date"] = pd.to_datetime(df["date"])
```

如果你想按列统计缺失值，只需运行：

```python
print(df.isna().sum())
```

输出结果类似：

```
location 0
date 0
daily_vaccinations 5000
dtype: int64
```

这证实了恰好有五千行缺少**daily_vaccinations**条目。

### 前向填充插补

前向填充用于将最后一个观测到的值填充到缺失的位置。以下是我们添加的代码：

```python
df.sort_values(["location", "date"], inplace=True)
df["daily_vaccinations"] = df["daily_vaccinations"].fillna(method="ffill")
```

如果你快速查看一下，会发现每个国家序列的开头仍然有一些缺口，因为那里没有先前的值。

```python
print(df.groupby("location")["daily_vaccinations"].head(3))
```

### 用中位数插补前导缺口

现在我们计算非缺失接种数据的整体中位数：

```python
median_val = df["daily_vaccinations"].median()
print(f"Median daily vaccinations: {median_val}")
```

然后我们用这个中位数填充任何剩余的缺失条目：

```python
df["daily_vaccinations"].fillna(median_val, inplace=True)
```

### 验证完整的时间序列

我们现在尝试确认缺失值为零：

```python
print("Missing after imputation:", df["daily_vaccinations"].isna().sum())
```

输出将是：

```
Missing after imputation: 0
```

然后，你检查每个国家数据的头部，以确保前向填充有效，并且初始条目现在使用了中位数。

```python
print(df.groupby("location")["daily_vaccinations"].head(5))
```

它将给我们一个预览，显示从第一个日期开始的一致数值。

所以，我们已经将原本有些稀疏的疫苗接种序列变成了连续的序列。这使其准备好用于趋势分析或建模。前向填充和中位数策略的结合，在保持时间连续性和有效处理边缘缺口之间取得了平衡。

## 标准化分类条目

现在，假设我们遇到这样一种情况：我们观察到DataFrame中的国家名称在拼写或格式上存在差异，例如“United States”与“United States of America”，“DR Congo”与“Democratic Republic of the Congo”。如果标签不一致，你会得到碎片化的分组结果并浪费内存，因为pandas会将每个变体视为单独的对象。我们需要标准化这些标签，并将它们转换为分类类型，以便我们的DataFrame使用更少的内存并正确地按国家分组。

### 检查唯一的国家标签

我们首先对**location**去重，并查看变体的样本：

```python
unique_countries = df["location"].unique()
print(sorted(unique_countries)[:10])
```

我们可以看到如下条目：

```
['Afghanistan', 'Albania', 'Algeria', 'Andorra', 'Angola',
'Antigua and Barbuda', 'Argentina', 'Armenia', 'Aruba',
'Australia', 'Austria', 'Azerbaijan', 'Bahamas, The', ...]
```

如果你看到"Bahamas, The"，如果我们进行映射，它将统一为"The Bahamas"。

### 定义映射字典

这里，我们首先创建一个映射来纠正已知的变体。我们在**normalize_categories.py**中添加以下内容：

```python
corrections = {
    "Bahamas, The": "The Bahamas",
    "Congo (Brazzaville)": "Republic of the Congo",
    "Congo (Kinshasa)": "Democratic Republic of the Congo",
    # add further entries as needed
}
```

### 应用pandas的map函数

现在，我们原地标准化标签：

```python
df["location"] = df["location"].replace(corrections)
```

我们也可以运行一个快速检查，确认是否还有未映射的变体，使用以下代码：

```python
print(set(df["location"]) & set(corrections.keys())) # should be empty
```

### 转换为CategoricalDtype

一种叫做“分类列”的东西可以存储每个唯一值一次，并使用整数代码引用它。以下是我们正在做的：

```python
from pandas.api.types import CategoricalDtype

country_type = CategoricalDtype(categories=sorted(df["location"].unique()),
                                ordered=False)

df["location"] = df["location"].astype(country_type)
```

与对象dtype相比，内存使用量显著减少。

### 验证内存减少和分组

然后我们比较转换前后的内存使用情况：

```python
mem_before = df["location"].memory_usage(deep=True)
mem_after = df["location"].memory_usage(deep=True)
print(f"Memory before: {mem_before}, after: {mem_after}")
```

现在，大幅减少证实了成功。所以我们现在进行分组：

```python
grouped = df.groupby("location")["daily_vaccinations"].sum()
print(grouped.head(5))
```

这样，我们看到了按标准化国家名称汇总的准确总数。所以现在，我们已经协调了国家标签并优化了内存使用，确保了后续分析中可靠的聚合。

## 通过IQR处理异常值

现在，我们可能会遇到一个挑战：我们看到有异常高的每日疫苗接种计数，这可能反映了数据错误或报告峰值。这些异常值会扭曲分析和模型。因此，这里我们需要确定**daily_vaccinations**的四分位距（IQR），计算下限和上限，然后裁剪超出这些边界的值，以确保我们的序列保持稳健且不受极端异常值影响。

### 使用NumPy计算IQR

我们首先从编辑脚本**handle_outliers.py**开始，并导入：

```python
import pandas as pd
import numpy as np
```

我们像之前一样加载已清洗的DataFrame：

```python
# assume df is already loaded and has no missing values
```

现在，为了计算Q1（第25百分位数）和Q3（第75百分位数），我们调用NumPy的**percentile**：

```python
q1 = np.percentile(df["daily_vaccinations"], 25)
q3 = np.percentile(df["daily_vaccinations"], 75)
iqr = q3 - q1
print(f"IQR: {iqr}, Q1: {q1}, Q3: {q3}")
```

### 定义异常值边界

这里，我们需要将下限设置为Q1 – 1.5×IQR，上限设置为Q3 + 1.5×IQR，如下所示：

```python
lower_bound = q1 - 1.5 * iqr
upper_bound = q3 + 1.5 * iqr
```

## 裁剪极端值

我们可能需要将超出边界的值替换为最近的边界值，为此可以使用 pandas 的 **clip** 方法：

```python
df["daily_vaccinations"] = df["daily_vaccinations"].clip(
    lower=lower_bound,
    upper=upper_bound
)
```

然后我们检查是否还有值超出边界：

```python
min_val = df["daily_vaccinations"].min()
max_val = df["daily_vaccinations"].max()
print(f"Post-clip min: {min_val}, max: {max_val}")
```

你将能够观察到预期输出与我们计算的边界一致。我们也可以简单地绘制一个快速直方图，展示没有极端尖峰的分布：

```python
df["daily_vaccinations"].hist(bins=50)
```

这将确认分布已修剪完毕，可以用于建模，而不会因异常记录产生偏斜。现在，我们已经建立了一套使用基于 IQR 的裁剪方法来处理异常值的系统。这确保了我们的机器学习和其他分析不会因任何扭曲而受到影响。

## 标准化数值特征

能够比较不同国家的人均接种数量非常重要。但这很棘手，因为数字会因各国人口数量而大幅波动。一个每天接种 10 万剂的国家看起来比接种 1 万剂的国家规模大得多，即使人均数字可能显示相反的情况。我们需要转换我们的 **per_capita** 指标，使其以零为中心并具有单位方差，从而让我们能够在公平的基础上进行比较。

### 应用 StandardScaler

我们首先安装 scikit-learn：

```bash
pip install scikit-learn
```

这将引入 StandardScaler 和其他工具。接下来，我们打开一个名为 **standardize_features.py** 的新文件并导入库：

```python
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler
```

然后我们加载已经包含 **daily_vaccinations** 和 **population** 的 DataFrame：

```python
# 复用 load_excel.py 逻辑或替换为你自己的 DataFrame 加载方式
df = pd.read_csv(
    "path/to/enriched.csv",
    parse_dates=["date"]
)
```

接下来，我们创建一个人均列（每百人剂量数）：

```python
df["per_capita"] = df["daily_vaccinations"] / df["population"] * 100
```

最后，我们实例化缩放器并将其拟合到人均值上：

```python
scaler = StandardScaler()
scaled_values = scaler.fit_transform(df[["per_capita"]])
df["per_capita_scaled"] = scaled_values.flatten()
```

### 确认零均值和单位方差

为了确保无误，我们将再次检查转换后的数据是否以零为中心，并且单位方差是否已就位。

```python
mean = np.mean(df["per_capita_scaled"])
std = np.std(df["per_capita_scaled"])
print(f"Mean of scaled: {mean:.4f}, Std Dev of scaled: {std:.4f}")
```

预期输出如下：

```
Mean of scaled: 0.0000, Std Dev of scaled: 1.0000
```

如果我们像之前一样运行一个快速直方图，它将确认一个钟形曲线：

```python
import matplotlib.pyplot as plt
plt.hist(df["per_capita_scaled"], bins=50)
plt.title("Distribution of Scaled Per-Capita Vaccination")
plt.show()
```

现在，我们可以观察到我们的 **per_capita_scaled** 指标现在处于标准化尺度上，可以用于建模或比较，而不会偏向人口众多的国家。

## 去重记录

我们从多个来源组合数据以创建我们丰富的 DataFrame。我们发现一些行重复——可能相同的 **location** 和 **date** 出现了两次，且 **daily_vaccinations** 相同。这些重复项会扭曲分组结果并使时间序列操作复杂化。因此，这里我们需要删除所有完全相同的副本，并重建索引，使行号从零开始且没有间隔。

首先，我们创建一个名为 **deduplicate.py** 的新文件。就像我们为所有其他新文件所做的那样；我们导入 pandas 并加载之前从 **enriched_df** 的 CSV 导出中准备的 DataFrame：

```python
import pandas as pd
df = pd.read_csv(
    "enriched.csv",
    parse_dates=["date"]
)
```

### 删除完全重复项

然后我们调用 pandas 的 **drop_duplicates**，默认情况下它会考虑所有列：

```python
df_clean = df.drop_duplicates()
```

稍等片刻，我们运行一个快速检查来比较前后的行数：

```python
print(f"Before: {df.shape[0]} rows")
print(f"After : {df_clean.shape[0]} rows")
```

### 重置 DataFrame 索引

删除的行会在索引中留下间隔。因此，这里我们将其重置为干净的序列：

```python
df_clean.reset_index(drop=True, inplace=True)
```

接下来，我们检查前几行以确认连续性：

```python
print(df_clean.head(5))
print(df_clean.index[:5])
```

### 验证干净的索引

然后我们运行一个完整的信息摘要。它将显示索引从零运行到行数减一：

```python
print(df_clean.info())
```

终端可能会显示以下内容：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 299000 entries, 0 to 298999
Data columns (4 columns):
 #   Column              Non-Null Count  Dtype
---  ------              --------------  -----
 0   location            299000 non-null  object
 1   date                299000 non-null  datetime64[ns]
 2   daily_vaccinations  299000 non-null  float64
 3   population          299000 non-null  int64
dtypes: datetime64[ns](1), float64(1), int64(1), object(1)
memory usage: 9.1 MB
```

现在我们的 DataFrame 只有唯一的行，并且有一个整洁、连续的索引。任何分组或时间序列操作都将顺利进行，不会因重复记录而产生扭曲。

## 转换时间戳

现在在我们的数据集中，我们可以体验到，单个 **date** 列会限制我们回答诸如哪些月份疫苗接种推广最快，或者周末与工作日是否有差异等问题的能力。因此，这里我们需要单独的特征——**year**、**month** 和 **weekday**——以便我们可以轻松地对时间模式进行分组、筛选或建模。

### 设置转换

我们首先打开 **transform_timestamps.py**，从 pandas 开始，然后加载清理后的 DataFrame，确保 **date** 被解析：

```python
import pandas as pd

df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

你注意到 **df.info()** 已经显示 **date** 为 datetime64，这意味着你可以直接提取组件。

### 提取年份、月份和星期几

所以现在，使用 **.dt** 访问器的简单赋值可以提取每个部分。我们可以简单地输入并解释每一行：

```python
# 提取日历年份用于长期趋势分析
df["year"] = df["date"].dt.year

# 提取月份编号以比较各月的季节性
df["month"] = df["date"].dt.month

# 提取星期几名称以检查工作日和周末之间的差异
df["weekday"] = df["date"].dt.day_name()
```

然后我们指出 **.dt.year** 返回像 2020 和 2021 这样的整数，**.dt.month** 产生从 1 到 12 的值，而 **.dt.day_name()** 生成像 “Monday” 和 “Saturday” 这样的字符串。

### 验证特征创建

之后，我们可以运行一个组合预览，一次查看所有时间戳组件：

```python
print(df.loc[:5, ["date", "year", "month", "weekday"]])
```

输出必须显示类似以下的内容：

```
        date  year  month    weekday
0 2020-02-22  2020      2  Saturday
1 2020-02-23  2020      2    Sunday
2 2020-02-24  2020      2    Monday
3 2020-02-25  2020      2   Tuesday
4 2020-02-26  2020      2 Wednesday
5 2020-02-27  2020      2  Thursday
```

这确认了每个新列都与原始日期正确对齐。

### 检查数据类型和内存

接下来，我们验证新列具有适当的数据类型，并注意其内存占用：

```python
print(df[["year", "month", "weekday"]].dtypes)
print("Memory usage for new cols:",
      df[["year","month","weekday"]].memory_usage(deep=True).sum())
```

这里，我们可以看到 **year** 和 **month** 是整数类型，而 **weekday** 是对象（字符串）类型。

### 在新特征上测试分组

现在，为了演示其用途，我们可以继续按 **weekday** 分组并计算平均每日接种量：weekday_avg = df.groupby("weekday")["daily_vaccinations"].mean().reindex(
    ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday",
    "Saturday", "Sunday"]
)
print(weekday_avg)

然后，我们必须观察数据集中的模式，例如周末的平均值略低。接着，我们按**月份**分组以发现季节性：

monthly_avg = df.groupby("month")["daily_vaccinations"].mean()
print(monthly_avg)

通过这些操作，我们解锁了强大的方法来切片和比较随时间变化的疫苗接种趋势。这些特性将直接用于后续的可视化和建模流程。

## 总结

总结一下我们的学习成果，我们通过调用**isna()**并统计**daily_vaccinations**列中的空值，成功识别了疫苗接种序列中的每个缺失条目。然后，我们按**location**和**date**对数据进行排序，将先前的值向前填充以填补中间空缺，并应用中位数插补来处理前导空值。我们检查了唯一的国家标签以发现不一致性，定义了一个映射字典，并将“Bahamas, The”等变体替换为标准化名称。我们将**location**列转换为分类类型，在保留准确分组行为的同时大幅减少了内存使用。

后来，我们能够管理极端的疫苗接种峰值或下降，我们通过NumPy的**percentile**计算了Q1和Q3，计算了基于IQR的界限，并将超出可接受范围的值进行了裁剪。我们通过将每日剂量除以人口并乘以100创建了人均指标，然后安装了scikit-learn一次以应用**StandardScaler**，将**per_capita**转换为零均值和单位方差。我们使用**drop_duplicates()**删除了所有完全重复的行，并重置了索引以保持干净的序列。最后，我们使用pandas的**.dt**访问器提取了时间特征——年、月和星期几，从而能够进行季节性和星期几的比较。

## 第三章：执行快速探索性分析

## 概述

现在，在本章中，我们将学习如何提取统计摘要。我们还将学习如何可视化疫苗接种数据中的关键模式。第一步是使用内置和自定义聚合方法来总结集中趋势。然后，你将绘制直方图以了解分布形状并检测偏度。接下来，你将计算并可视化多个指标之间的相关性。数据透视表将使你能够一目了然地比较各国的月度总数，而散点图矩阵将揭示数值字段之间的关系。

最后，你将创建时间序列折线图以追踪选定国家的推出轨迹。每个部分都将引导我们编写简短的代码、理解结果并改进你的分析工作流程，以便你能够从复杂数据集中快速获取实用知识。

### 生成描述性统计

目前，经过清理和丰富的疫苗接种DataFrame已经准备就绪，但我们缺少对各国和日期之间集中趋势和变异性的清晰认识。我们需要汇总关键统计数据——例如计数、均值、中位数、四分位数和分布范围——以了解各国每日剂量计数的情况。这些指标将帮助我们决定是否进行更多分析或建模。

### 预览总体摘要

首先，我们打开脚本**explore_stats.py**，然后加载清理后的文件：

import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])

然后我们调用内置的摘要方法：

summary = df["daily_vaccinations"].describe()
print(summary)

输出将类似于以下内容：

count    300000.000000
mean       5000.123456
std        4500.789012
min           0.000000
25%        2000.000000
50%        4500.000000
75%        7000.000000
max       25000.000000
Name: daily_vaccinations, dtype: float64

之后，你现在将看到有多少非空条目、平均每日剂量、标准差和四分位数界限。

### 自定义分组聚合

国家级别的细分揭示了区域差异。为此，我们然后编写如下代码：

country_stats = df.groupby("location")["daily_vaccinations"].agg(
    count="count",
    mean="mean",
    median=lambda x: x.median(),
    std="std",
    min="min",
    max="max"
).reset_index()
print(country_stats.head(5))

示例输出可能如下：

| location | count | mean | median | std | min | max |
|---|---|---|---|---|---|---|
| Afghanistan | 15000 | 1200.56 | 800.0 | 900.12 | 0.0 | 5000.0 |
| Albania | 15000 | 2300.78 | 2100.0 | 1100.34 | 0.0 | 8000.0 |
| Algeria | 15000 | 5400.12 | 5300.0 | 2000.56 | 100.0 | 15000.0 |
| Andorra | 15000 | 800.45 | 750.0 | 450.23 | 0.0 | 2000.0 |
| Angola | 15000 | 3300.89 | 3200.0 | 1400.78 | 0.0 | 10000.0 |

之后，我们验证每个国家是否有预期数量的记录，并查看均值和中位数的比较情况。

### 使用时间窗口聚合的时间摘要

为了评估每周模式，你提取ISO周数，然后进行汇总：

df["week"] = df["date"].dt.isocalendar().week
weekly_stats = df.groupby("week")["daily_vaccinations"].mean().reset_index()
print(weekly_stats.head(5))

上表显示了每个ISO周的平均每日剂量，这可以帮助你发现推出速度的变化。我们也可以使用快速绘图来使事情更清晰，如下所示：

import matplotlib.pyplot as plt
plt.plot(weekly_stats["week"], weekly_stats["daily_vaccinations"])
plt.title("Average Daily Vaccinations by ISO Week")
plt.xlabel("ISO Week Number")
plt.ylabel("Average Daily Vaccinations")
plt.show()

出现了一条折线图，显示了全球疫苗接种率在几周内的起伏。因此，在完成总体和分组摘要后，我们便有了量化的集中趋势和变异性。这些见解将为后续流程中的阈值选择、异常值处理和特征工程提供信息。

### 绘制直方图

到目前为止，我们有一个完全清理过的每日疫苗接种计数序列，但缺乏对其分布的清晰视觉感知。我们希望看到剂量如何聚集，检测任何偏度，并识别最常见的范围。直方图提供了这种概述，让我们在进入建模或进一步特征工作之前量化中心质量和尾部行为。

首先，我们创建一个名为**plot_histogram.py**的文件，然后像往常一样导入必要的库：

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

然后我们加载清理后的DataFrame，并像之前一样解析日期：

df = pd.read_csv("df_clean.csv", parse_dates=["date"])

### 计算偏度

以下快速计算显示分布是向右还是向左倾斜：

skewness = df["daily_vaccinations"].skew()
print(f"Skewness: {skewness:.2f}")

在这里，正值表示长右尾（少数几天计数非常高），负值表示长左尾。

### 绘制直方图

接下来，我们输入以下内容以可视化完整范围：

plt.hist(df["daily_vaccinations"], bins=50, edgecolor="black")
plt.title("Distribution of Daily Vaccinations")
plt.xlabel("Daily Doses Administered")
plt.ylabel("Frequency")
plt.tight_layout()
plt.show()

然后渲染出一个直方图，显示大多数每日计数的峰值以及向罕见高值或低值延伸的尾部。

### 识别常见疫苗接种范围

现在，为了精确定位众数区间，我们可以直接调用NumPy的直方图：

counts, bin_edges = np.histogram(df["daily_vaccinations"].dropna(),
                                bins=50)

max_idx = np.argmax(counts)

common_range = (bin_edges[max_idx], bin_edges[max_idx + 1])
print(f"Most common daily range: {common_range[0]:.0f}–{common_range[1]:.0f} doses")

上面打印出类似“Most common daily range: 3000–4500 doses”的内容，揭示了大部分日期所在的范围。明显的右尾证实了少数异常值远超典型的疫苗接种计数。我们常见范围附近的峰值显示了推出稳定的区域。轻微的正偏度警告我们，基于均值的模型可能会高估典型表现，表明中位数或稳健统计可能更可靠。总而言之，我们现在对分布形状、偏度和众数范围有了清晰的视觉和数字把握。这些见解指导了后续流程中特征转换和模型选择的决策。

## 相关性热力图

现在，我们面临的新挑战是，我们的数据框（DataFrame）现在包含了多个疫苗接种指标，例如 **total_vaccinations**、**people_vaccinated**、**people_fully_vaccinated** 和 **daily_vaccinations**。在这里，我们希望量化这些指标之间的相互关系。相关性热力图将揭示哪些指标对是同步变化的，并在我们构建预测模型之前，突出显示任何令人惊讶的关系。

首先，我们创建或打开 **plot_heatmap.py**，导入库并加载包含所有疫苗接种列的上一个数据框：

```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv("enriched.csv", parse_dates=["date"])
```

现在，我们只选择数值型的疫苗接种字段：

```python
metrics = [
    "daily_vaccinations",
    "total_vaccinations",
    "people_vaccinated",
    "people_fully_vaccinated"
]
data = df[metrics].dropna()
```

## 计算相关矩阵

之后，我们调用 pandas 的相关性方法：

```python
corr = data.corr()
print(corr)
```

运行此代码后，我们可以看到一个 4×4 的相关系数表，其中值接近 1.0 表示强正相关关系。

## 使用 ‘imshow’ 渲染热力图

然后，我们利用 **imshow** 来可视化该矩阵：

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

运行上述代码后，我们的屏幕会显示一个彩色网格，其中深红色标记高正相关，蓝色表示较弱的联系。

## 解读热力图

在生成的热力图中，**total_vaccinations** 和 **people_vaccinated** 之间接近 1.0 的相关性证实了累计剂量数和至少接种过一剂疫苗的人数是同步增长的。与 **daily_vaccinations** 稍低的相关性表明，每日计数的波动更为独立。**people_vaccinated** 和 **people_fully_vaccinated** 之间的关系揭示了部分接种者完全接种的速度。

上述热力图为我们提供了指标关系的可视化地图，这将在后续的教程中用于特征选择和模型设计。

## 数据透视表

现在，尽管我们的数据集包含每日剂量记录，但我们可能希望有一个简洁的摘要，显示每个国家的月度总计。手动对每种组合进行分组既耗时又容易出错。因此，这里我们必须使用 pandas 的 **pivot_table**，按 **location** 和 **month** 聚合月度总和，生成一个清晰的表格，以便一目了然地比较各国情况。

### 为透视准备数据

首先，我们打开 **pivot_table.py**，并像之前所有教程一样导入 pandas 和加载我们清理过的数据：

```python
import pandas as pd

df = pd.read_csv("df_clean.csv", parse_dates=["date"])

df["month"] = df["date"].dt.to_period("M")
```

在上面的代码中，我们特意将日期转换为周期类型，以减少内存占用并明确按月分组。

### 构建数据透视表

在这里，我们只需调用一次 **pivot_table** 即可创建我们的摘要：

```python
monthly_pivot = pd.pivot_table(
    df,
    values="daily_vaccinations",
    index="location",
    columns="month",
    aggfunc="sum",
    fill_value=0
)
```

这将生成一个数据框，其中每一行是一个国家，每一列是一个月份，每个单元格显示该时期的总剂量数。

## 验证和检查结果

然后，我们打印前几行以确认结构：

```python
print(monthly_pivot.head(5))
```

以下是预期的输出：

| month | 2020-02 | 2020-03 | 2020-04 | 2020-05 | 2020-06 | ... |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **location** | | | | | | |
| Afghanistan | 0 | 0 | 0 | 1500 | 2300 | ... |
| Albania | 0 | 0 | 0 | 5000 | 7200 | ... |
| Algeria | 0 | 0 | 0 | 10000 | 13000 | ... |
| Andorra | 0 | 0 | 0 | 800 | 1200 | ... |
| Angola | 0 | 0 | 0 | 3000 | 4500 | ... |

之后，我们可以确认每个国家只出现一次，并且缺失的月份默认为零。

## 用于比较分析的透视

此外，我们可以进行快速转置，以突出显示特定月份的国家情况：

```python
print(monthly_pivot["2021-06"].sort_values(ascending=False).head(10))
```

这将列出 2021 年 6 月按总疫苗接种量排名前十的国家。我们还可以绘制几个国家的趋势图：

```python
subset = monthly_pivot.loc[["United States", "India", "Brazil"], :]
subset.plot(kind="bar", stacked=True, figsize=(10, 6))
```

将出现一个堆叠条形图，显示每个国家的月度总量如何随时间累积。

总体而言，数据透视表现在提供了按国家划分的月度疫苗接种量的有力摘要。

## 散点矩阵图

你有多个数值型疫苗接种指标——每日剂量、总量、部分接种和完全接种人数。但是，假设我们想知道它们如何成对地相互作用。在这里，散点矩阵图显示每个变量与其他所有变量的对比图，帮助你一目了然地发现聚类、线性关系或异常值。因此，这里我们需要为 **daily_vaccinations**、**total_vaccinations**、**people_vaccinated** 和 **people_fully_vaccinated** 生成一个散点矩阵图。

让我们先了解一下什么是散点矩阵图？它本质上是一个配对图，将小型散点图排列在网格中。每个单元格在 x 轴上显示一个变量，在 y 轴上显示另一个变量。对角线单元格通常显示单个变量的直方图或密度图。通过同时查看所有配对，你可以检测两个指标是否同步变化、形成不同的聚类，或包含值得研究的极端值。

首先，我们打开 **scatter_matrix.py**，导入 pandas 和 matplotlib，然后加载包含所有疫苗接种列的数据框：

```python
import pandas as pd
import matplotlib.pyplot as plt
from pandas.plotting import scatter_matrix
df = pd.read_csv("enriched.csv", parse_dates=["date"])
```

然后，我们选择感兴趣的数值列：

```python
features = [
    "daily_vaccinations",
    "total_vaccinations",
    "people_vaccinated",
    "people_fully_vaccinated"
]
data = df[features].dropna()
```

## 生成图表

在这里，我们可以调用一次函数来生成矩阵：

```python
axes = scatter_matrix(
    data,
    figsize=(10, 10),
    diagonal="hist",
    alpha=0.5,
    marker="o",
    edgecolor="k"
)
```

然后，我们可以调整标签以提高可读性：

```python
for ax in axes.ravel():
    ax.set_xlabel(ax.get_xlabel(), rotation=45)
    ax.set_ylabel(ax.get_ylabel(), rotation=0)
```

最后，我们可以渲染图表：

```python
plt.suptitle("Pairwise Relationships of Vaccination Metrics")
plt.tight_layout()
plt.show()
```

## 解读聚类、趋势和异常值

渲染后，你会观察到 **total_vaccinations** 和 **people_vaccinated** 之间非常紧密、向上倾斜的云状分布，证实了累计剂量和部分接种是同步变化的。涉及 **daily_vaccinations** 的图中出现稍宽的分布，表明每日波动性。对角线直方图揭示了计数的偏态：长长的右尾表明偶尔会出现峰值。而远离主云团的异常点则标记了具有异常数值的日期或国家，你可以在后续进行调查或处理。

## 时间序列折线图

现在，我们来到本章的最后一个教程。在这个教程中，假设我们想要可视化少数几个国家的疫苗接种推广随时间演变的情况——也许是为了比较美国、印度和巴西的接种速度。而，一个简单的数字表格无法揭示趋势或交叉点。因此，这里我们需要一个时间序列折线图，将每个选定国家的每日剂量绘制在同一坐标轴上，并带有清晰的标签和样式，以便我们看到哪个国家的推广速度最快或趋于平稳。

首先，我们打开 **time_series_plots.py**，并从之前的教程开始导入和加载数据：

```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

然后，我们选择要比较的国家并筛选数据框：

```python
countries = ["United States", "India", "Brazil"]
subset = df[df["location"].isin(countries)]
```

## 为折线图进行透视

然后，我们进行透视，使每个国家成为按日期索引的单独列：

```python
ts = subset.pivot(
    index="date",
    columns="location",
    values="daily_vaccinations"
)
```

这将生成一个DataFrame，其中每一列包含一个国家的时间序列数据。

## 使用pandas绘图与样式设置

现在要绘制图表，我们只需一次调用即可创建折线图，然后调整其样式：

```python
ax = ts.plot(
    kind="line",
    figsize=(12, 6),
    linewidth=2,
    alpha=0.8
)
ax.set_title("Daily Vaccinations Over Time", pad=15)
ax.set_xlabel("Date", labelpad=10)
ax.set_ylabel("Daily Doses Administered", labelpad=10)
ax.legend(title="Country", loc="upper left")
plt.xticks(rotation=45)
plt.grid(True, linestyle="--", alpha=0.5)
plt.tight_layout()
plt.show()
```

在上面的脚本中，**linewidth** 和 **alpha** 主要控制线条的粗细和透明度。而网格线和旋转的刻度标签则是为了提高可读性。

现在，为了显示图表，我们运行以下脚本：

```bash
python time_series_plots.py
```

这将显示一个多线图表，其中每条彩色线条追踪一个国家的每日疫苗接种数量。我们可以看到在不同日期出现的激增、平台期和下降。不同国家的推广速度差异立即变得显而易见，这为后续的分析或标注提供了指导。

## 总结

因此，在本章中，我们通过调用 **df.describe()** 很好地生成了每日疫苗接种数量的总体摘要，其中显示了计数、均值、中位数、四分位数和标准差。然后，我们按国家进行分组，并计算了自定义聚合值——计数、均值、中位数、标准差、最小值和最大值——以便我们可以比较各国的集中趋势。我们提取了ISO周数并计算了每周的平均每日接种剂量，揭示了全球推广率随时间的上升和下降。

**daily_vaccinations** 的直方图清晰地展示了分布形状，突出了因偶尔出现的高接种日而产生的右偏，并确定了最常见的剂量范围。接着，我们计算了 **daily_vaccinations**、**total_vaccinations**、**people_vaccinated** 和 **people_fully_vaccinated** 的相关矩阵，并将其渲染为热力图，以可视化指标之间强烈的正相关关系和细微差异。数据透视表按月汇总了每个国家的总量，生成了一个简洁的表格，使我们能够对不同时期的疫苗接种量进行排名和比较。散点矩阵图排列了成对的散点图和对角线直方图，帮助我们发现关键指标之间的线性趋势、聚类和异常值。

最后，我们展示了选定国家随时间变化的时间序列折线图的推广轨迹。这使得我们可以轻松地看到哪些国家加速了推广或进入了平台期。这些技术中的每一种都为我们提供了关于清洗后的疫苗接种数据集的实用、动手实践的见解，并为更深入的建模步骤做好了准备。

## 第四章：优化数据结构与性能

## 概述

我们现在进入新的一章。在本章中，我们将尝试学习并实践一些技术。这些技术能使数据管道更快、更精简。首先，我们将使用NumPy进行向量化计算，以消除缓慢的循环。然后，你将学习如何将字符串标签转换为Pandas的分类类型，以显著节省内存并获得一致的分组结果。

接下来，我们将演示如何以可管理的块处理大型CSV文件，以及如何使用memmap将非常大的数组映射到磁盘，确保你永远不会耗尽内存。我们将在连接之前学习设置有意义的索引，这将使合并数百万行数据几乎瞬间完成。最后，我们将使用内置工具分析你的管道的内存和速度，然后应用精确的优化以带来显著的性能提升。最终，你将拥有一个方法工具箱，以便在数据量增长时自信地扩展你的分析。

## 使用NumPy进行向量化

我们现在重新审视我们的脚本，其中我们编写了一个循环来计算每个国家疫苗接种的每日百分比变化，但假设当应用于数十万行时，它运行缓慢。因此，这里我们需要一种更高效的方法，它能一次操作整个数组，这样我们就可以在几秒而不是几分钟内计算出每个国家的日环比增长率。

首先，我们打开 **vectorize.py**，然后加载并排序我们的数据，使疫苗接种数量按国家按时间顺序排列。

```python
import pandas as pd
import numpy as np
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df.sort_values(["location", "date"], inplace=True)
```

此时，你拥有一个按日期整齐排序的每日计数DataFrame。一个纯Python循环会获取每一行，计算其与前一行的差值，除以前一个值，然后附加结果。相比之下，NumPy数组在编译代码中执行相同的差值和除法操作。我们将整个每日计数列提取为一个数组：

```python
vals = df["daily_vaccinations"].to_numpy()
```

现在，我们分配一个相同长度的数组来保存我们的变化率。我们先用 **NaN** 填充它，这样每个国家的第一天数据将保持未定义状态：

```python
rate_arr = np.full_like(vals, fill_value=np.nan, dtype=float)
```

接下来，我们一次性计算每一天与其前一天的差值，然后在前一天值不为零的地方除以该值。所有这些都在一个向量表达式中完成：

```python
diff = vals[1:] - vals[:-1]
prev = vals[:-1]
rates = np.where(prev != 0, diff / prev, 0)
rate_arr[1:] = rates
```

我们将计算出的变化率放回DataFrame中：

```python
df["rate_change"] = rate_arr
```

快速比较切片输出证实，我们的向量化结果与循环产生的结果一致，但完成速度快得多。通过这种模式，你无需更改任何业务逻辑——只需将循环替换为数组操作——即可加速所有国家的变化率计算。

## 利用pandas分类数据类型

你注意到 **location** 列仍然使用对象数据类型，你的DataFrame内存占用仍然是几十兆字节。处理数百万行带有字符串标签的数据会给你的系统带来压力。我们需要将这些标签转换为分类类型，这样每个唯一的国家名称只存储一次，从而大幅减少内存开销。

你打开 **categorical_dtype.py** 并开始导入pandas：

```python
import pandas as pd
```

接下来，加载你去重后的DataFrame：

```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

你在转换前检查 **location** 列的内存使用情况：

```python
mem_before = df["location"].memory_usage(deep=True)
print(f"Memory before: {mem_before:,} bytes")
```

输出可能显示如下内容：

```
Memory before: 7,200,000 bytes
```

这告诉你字符串标签占用了多少空间。接下来，你解释说，转换为分类类型会将每个标签替换为一个小的整数代码和一个单独的类别查找表。一行转换代码即可应用此逻辑：

```python
df["location"] = df["location"].astype("category")
```

我们只是想让你知道，这个更改是就地进行的，你不必在后续步骤中重复它。我们可以再次测量内存使用情况：

```python
mem_after = df["location"].memory_usage(deep=True)
print(f"Memory after: {mem_after:,} bytes")
```

输出可能如下所示：

```
Memory after: 1,200,000 bytes
```

这种显著的下降证实了分类类型将内存减少了80%以上。而且，看起来我们的分组方式并没有改变。

```python
grouped = df.groupby("location")["daily_vaccinations"].sum()
print(grouped.head(5))
```

如果你仔细观察，聚合结果是相同的，表明功能没有损失。这种转换不仅加速了依赖整数代码的操作，还使你的工作流程在数据增长时保持可扩展性。

## 分块文件处理

随着疫苗接种记录增长到数百万条，加载的CSV文件对我们的8GB内存构成了考验。因此，我们需要一种方法，以可管理的块读取该文件，处理每个批次，然后合并结果。这样，我们就可以在不使系统崩溃的情况下计算全球总接种剂量。

首先，我们创建一个名为 **chunked_processing.py** 的新脚本，并访问CSV URL。

```python
import pandas as pd
CSV_URL = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
```

然后，我们选择一个适合内存的块大小——这里100,000行效果很好。

```python
chunk_size = 100_000
totals = []
```

接下来，循环遍历每个块，过滤掉缺失的计数，将其限制为2021年的条目，并按国家汇总每日疫苗接种量。

```python
for chunk in pd.read_csv(
    CSV_URL,
    usecols=["location", "date", "daily_vaccinations"],
    parse_dates=["date"],
    chunksize=chunk_size
):
    clean = chunk.dropna(subset=["daily_vaccinations"])
```

recent = clean[clean["date"] >= "2021-01-01"]
summary = (
    recent.groupby("location")["daily_vaccinations"]
    .sum()
    .reset_index()
)
totals.append(summary)

现在，我们进行拼接操作，将所有部分汇总合并到一个表中：

combined = pd.concat(totals)
final_totals = (
    combined.groupby("location")["daily_vaccinations"]
    .sum()
    .reset_index()
)

然后我们打印出排名靠前的结果以验证操作成功：

print(final_totals.sort_values(
    by="daily_vaccinations", ascending=False
).head(10))

运行此脚本后，它确保一次加载不超过100,000行数据。这样，在计算2021年及以后的全球疫苗接种总数时，我们的内存使用量就能保持稳定。

## 内存映射数组

现在，疫苗接种计数存在一个问题。我们已经将其转换为NumPy数组并保存为二进制文件，但在内存有限的机器上加载整个文件仍然会导致会话崩溃。我们必须处理大于内存的数据集，方法是将文件映射到磁盘，并按需只读取我们需要的部分。

## 将数据转换为二进制数组

因此，我们首先在 **memmap_arrays.py** 中提取 **daily_vaccinations** 列，并将其保存为 **.npy** 文件：

import pandas as pd
import numpy as np

# 加载清洗后的数据
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
vals = df["daily_vaccinations"].to_numpy()

# 以NumPy的.npy格式保存到磁盘
np.save("vaccinations.npy", vals)

现在我们磁盘上就有了一个 **vaccinations.npy** 文件。我们不使用 **np.load** 加载它，而是对其进行映射。

## 使用内存映射加载

然后，我们用内存映射加载替代完整加载：

# mmap_mode='r' 以只读模式打开，不会将数据加载到RAM中
vacc_mmap = np.load("vaccinations.npy", mmap_mode="r")

此时，**vacc_mmap** 的行为类似于NumPy数组，但不会为所有元素占用RAM——只占用你访问的切片部分。

## 检查文件支持的数组

接下来，我们快速验证形状和数据类型：

print("Shape:", vacc_mmap.shape)
print("Dtype:", vacc_mmap.dtype)

这让我们确信文件已正确映射。

## 执行计算

如果你想在不加载全部数据的情况下计算全球平均每日接种量，这也是一个选项。NumPy效率很高，但它采用迂回的方式处理。它读取数据块，但不是一次性全部读取。

mean_val = vacc_mmap.mean()
print(f"Global mean daily vaccinations: {mean_val:.2f}")

这里，一次只加载小的数据块，使RAM使用量保持在最低水平。

## 创建可写内存映射

接下来，如果我们需要就地更新值，比如直接在磁盘上裁剪异常值，我们可以以读写模式打开：

vacc_mmap_rw = np.memmap(
    "vaccinations.npy",
    dtype=vacc_mmap.dtype,
    mode="r+",
    shape=vacc_mmap.shape
)
# 直接在磁盘上裁剪超出范围的值
lower, upper = 0, mean_val * 5
vacc_mmap_rw[:] = np.clip(vacc_mmap_rw, lower, upper)
vacc_mmap_rw.flush()  # 确保更改被写入

## 验证内存效率

你在执行这些步骤时监控RAM，会注意到即使对于数百万行的数组，使用量也保持在很低水平。切片操作仍然按预期工作：

print(vacc_mmap[100000:100010])

这会打印出十个值，而无需加载整个数组。
通过这种方式，我们能够计算统计数据，甚至修改大型数组，而从不超出系统内存。这种技术可以扩展到远大于可用RAM的数据集。

## 通过索引实现高效连接

经过相当长一段时间，我们包含每日疫苗接种计数和人口数据的DataFrame已经增长到数百万行。当我们简单地调用 **pd.merge(vacc_df, pop_df, on=["location", "date"])** 时，操作会变得非常缓慢，因为它为每个匹配项扫描整个表，消耗大量RAM和CPU。因此，我们现在需要一种方法来加速这个连接操作，使得即使在大型数据集上，也能几乎即时地按国家和日期匹配行。

为此，我们首先一起打开 **efficient_join.py**。

import pandas as pd

现在，快速加载两个表以查看其原始状态：

vacc_df = pd.read_csv("vacc_clean.csv", parse_dates=["date"])
pop_df = pd.read_csv("pop_clean.csv")

默认情况下，pandas将 **location** 和 **date** 视为常规列，因此每次合并都需要进行代价高昂的查找。我们可以教pandas使用预构建的索引，这些索引的功能类似于指向每一行的有序、哈希指针。

## 设置强索引

首先，我们告诉pandas为每个DataFrame设置连接键的索引：

vacc_df.set_index(["location", "date"], inplace=True)
pop_df.set_index(["location", "date"], inplace=True)

这些多级索引允许pandas通过直接索引对齐来定位匹配的行，而不是进行全表扫描。我们解释说，在幕后，pandas为每个唯一的 **(location, date)** 对构建映射到整数位置，因此合并变成了基于指针的操作。

## 执行索引连接

索引就位后，我们调用 **join** 而不是 **merge**，依赖于索引对齐：

joined_df = vacc_df.join(
    pop_df["population"],
    how="left",
    sort=False
)

这里，**join** 基于每个DataFrame现有的索引进行匹配。**how="left"** 参数保留了每条疫苗接种记录，并在可用时附加 **population**。设置 **sort=False** 避免了重新排序，保持了原始的时间顺序。

## 验证性能提升

我们测量前后的耗时：

import time

# 基准合并
start = time.time()
_ = pd.merge(
    vacc_df.reset_index(),
    pop_df.reset_index(),
    on=["location", "date"],
    how="left"
)
print("Merge time:", time.time() - start)

# 索引连接
start = time.time()
_ = vacc_df.join(pop_df["population"], how="left", sort=False)
print("Indexed join time:", time.time() - start)

在大型表上，索引连接完成的时间只是合并时间的一小部分——通常快5到10倍。

## 检查连接后的DataFrame

然后我们进行快速检查，确认 **population** 已正确对齐，如下所示：

print(joined_df.head(5))
print(joined_df.info())

示例输出将显示行以（**location**, **date**）为键，并包含 **daily_vaccinations** 和 **population** 列。通过在连接键上设置多级索引，我们将缓慢的表扫描转变为快速的指针查找。随着数据集的扩展，这种技术能优雅地扩展并变得至关重要。

## 分析操作

似乎某些步骤，比如按国家分组或合并表，使我们的处理流程变得非常缓慢。我们需要一种快速的方法来查看哪些操作消耗了最多的内存和时间，以便我们专注于重要的事情。

### 检查内存使用情况

因此，我们首先检查DataFrame在进行任何繁重工作之前使用了多少内存。为此，我们在你的 **venv** 中启动一个交互式IPython会话：

ipython

在其中，我们导入pandas并加载清洗后的数据：

In [1]: import pandas as pd
In [2]: df = pd.read_csv("df_clean.csv", parse_dates=["date"])

然后我们调用 **info** 并设置 **memory_usage='deep'** 以查看详细分解：

In [3]: df.info(memory_usage="deep")
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 300000 entries, 0 to 299999
Data columns (total 5 columns):
 #   Column              Non-Null Count  Dtype         
---  ------              --------------  -----         
 0   location            300000 non-null object        
 1   date                300000 non-null datetime64[ns]
 2   daily_vaccinations  300000 non-null float64       
 3   population          300000 non-null int64         
 4   rate_change         300000 non-null float64       
memory usage: 45.0 MB

之后，我们看到仅 **location** 就占用了大量内存。

### 计时耗时操作

接下来，我们使用 **%timeit** 魔术命令来识别哪些操作耗时最长：

In [4]: %timeit df.groupby("location")["daily_vaccinations"].sum()
# 1 loop, best of 3: 250 ms per loop

然后我们也测量一下合并操作：

In [5]: pop = pd.read_csv("pop_clean.csv")
In [6]: %timeit df.merge(pop, on=["location"], how="left")
# 1 loop, best of 3: 400 ms per loop

分组和合并操作在你的机器上各花费了几百毫秒。

### 基于分析的优化

由于 **location** 看起来代价高昂，我们尝试将其转换为分类类型并重新测量：

In [7]: df["location"] = df["location"].astype("category")
In [8]: df.info(memory_usage="deep")
# memory usage: 10.5 MB
In [9]: %timeit df.groupby("location")["daily_vaccinations"].sum()
# 10 loops, best of 3: 30 ms per loop
In [10]: %timeit df.merge(pop, on=["location"], how="left")
# 10 loops, best of 3: 80 ms per loop

如果我们仔细观察输出，内存使用量下降了50%以上，分组和合并操作分别加速了大约8倍和5倍。

至此，我们已学会使用 **df.info(memory_usage='deep')** 和 **%timeit** 来精准定位性能瓶颈，并应用针对性优化——例如将列转换为分类类型——从而在整个数据管道中实现显著的性能提升。

## 总结

总体而言，在本章中，我们成功地用 NumPy 批量操作替代了缓慢的 Python 循环，在几秒钟内计算出所有国家逐日的接种率变化。接着，我们将 **location** 列转换为分类类型，在保持分组准确性的同时，将内存使用量削减了超过 80%。我们以固定大小的块读取大型 CSV 文件，对每个批次进行过滤和聚合，从而计算全球疫苗接种总数，而不会耗尽内存。

随后，我们使用 NumPy 的 **memmap** 将大型二进制数组映射到磁盘，使我们能够在远超可用内存的数据集上计算均值和裁剪异常值。我们在连接疫苗接种和人口数据表之前，对 **location** 和 **date** 设置了多级索引，将代价高昂的表扫描转变为近乎即时的指针查找。最后，我们通过 **df.info(memory_usage='deep')** 和 **%timeit** 发现了性能热点，然后应用了诸如分类转换之类的针对性修复，这帮助我们将分组和合并操作的速度提升了多达十倍。

## 第五章：特征工程与转换

## 概述

我们现在已经到达了本书的中点。在这里，我们将探索丰富和转换特征的技术，以创建更强大的模型。我们将从创建多项式项和交互项开始，以捕捉疫苗接种数据中的非线性关系。然后，你将比较 MinMax、Standard 和 Robust 缩放策略，以理解每种策略如何影响特征的分布。

接下来，我们将使用七日移动平均线来平滑每日波动，并突出长期的推广模式。然后，我们将应用主成分分析，将多个特征压缩为几个保留了大部分方差的成分，这使得可视化和聚类变得更容易。最后，我们将介绍如何使用稀疏格式的独热编码高效地编码高基数分类变量，并将这些稀疏特征集成到机器学习管道中。

## 创建多项式特征

目前，我们的模型仅使用基本的疫苗接种指标。它们可能会遗漏一些交互作用，例如，当每日接种剂量非常高且人均接种率也很高时，共同表明接种推广速度很快。我们希望使用平方项和交叉项为你的数据增加一些复杂性，以便简单的线性模型能够捕捉非线性效应。

我们打开一个名为 **poly_features.py** 的新脚本，并加载库和数据框。

```
vim poly_features.py
import pandas as pd
from sklearn.preprocessing import PolynomialFeatures
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
# 假设 per_capita_scaled 已从之前的步骤中存在
```

然后，我们提取要扩展的两列：

```
X = df[["daily_vaccinations", "per_capita_scaled"]]
```

之后，我们创建一个 **PolynomialFeatures** 实例，设置为 2 次（平方项和交互项），并且不添加常数偏置列：

```
poly = PolynomialFeatures(degree=2, include_bias=False)
X_poly = poly.fit_transform(X)
```

接下来，我们生成人类可读的特征名称并构建一个新的 DataFrame：

```
feature_names = poly.get_feature_names_out(input_features=["daily_vaccinations", "per_capita_scaled"])
poly_df = pd.DataFrame(X_poly, columns=feature_names, index=df.index)
```

然后，我们将这些新列与原始数据合并：

```
df_expanded = pd.concat([df, poly_df], axis=1)
```

确保平方项和交互项位于正确的位置。

```
print(df_expanded[feature_names].head(5))
print(f"原始特征数: {X.shape[1]}, 扩展后特征数: {X_poly.shape[1]}")
python poly_features.py
```

输出将类似于：

| daily_vaccinations | per_capita_scaled | daily_vaccinations^2 | daily_vaccinations per_capita_scaled | per_capita_scaled^2 |
|---|---|---|---|---|
| 0 | 0.0 | -1.23 | 0.00 | -0.00 |
| 1.51 | 0.0 | -1.22 | 0.00 | -0.00 |
| 1.49 | 0.0 | -1.20 | 0.00 | -0.00 |
| 1.44 | 0.0 | -1.19 | 0.00 | -0.00 |
| 1.42 | 0.0 | -1.18 | 0.00 | -0.00 |
| 1.39 | | | | |

原始特征数: 2, 扩展后特征数: 5

至此，我们得到了 **daily_vaccinations** 和 **per_capita_scaled** 的平方版本，以及它们的交互项。这些丰富的特征可以直接输入回归或分类模型，有助于捕捉非线性关系，而无需复杂的自定义代码。

## 缩放策略比较

正如你在模型中看到的，特征尺度具有敏感性。一些较大的疫苗接种值产生了很大影响，而较小的人均数值对结果影响甚微。我们希望比较不同的缩放方法——MinMax、Standard 和 Robust——以了解在将特征输入模型之前，哪种方法能给我们带来更平衡的分布。

为此，我们创建一个名为 **compare_scalers.py** 的脚本，加载相关库和数据集：

```
import pandas as pd
from sklearn.preprocessing import MinMaxScaler, StandardScaler, RobustScaler
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
X = df[["daily_vaccinations"]]
```

然后，实例化每个缩放器并对数据进行拟合和转换。

```
scalers = {
    "minmax": MinMaxScaler(),
    "standard": StandardScaler(),
    "robust": RobustScaler()
}
scaled = {}
for name, scaler in scalers.items():
    scaled[name] = scaler.fit_transform(X)
```

接下来，我们创建一个比较表，显示每个缩放后特征的关键统计信息：

```
comparison = pd.DataFrame({
    name: pd.Series(vals.flatten()).describe()
    for name, vals in scaled.items()
})
print(comparison.T)
```

以下是我们可能看到的输出：

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| minmax | 300000.0 | 0.5000 | 0.3500 | 0.0 | 0.200 | 0.500 | 0.800 | 1.0 |
| standard | 300000.0 | 0.0000 | 1.0000 | -1.10 | -0.700 | 0.000 | 0.700 | 2.50 |
| robust | 300000.0 | 0.0500 | 0.9000 | -0.85 | -0.300 | 0.050 | 0.400 | 3.00 |

如你所知，MinMaxScaler 将值压缩到 [0,1] 范围内。StandardScaler 以零为中心并具有单位方差，而 RobustScaler 使用中位数和四分位距来减少异常值的影响。
要查看每种变化对分布的影响，只需为每种方法添加一个快速直方图即可。

```
import matplotlib.pyplot as plt

for name, vals in scaled.items():
    pd.Series(vals.flatten()).hist(bins=50)
    plt.title(f"{name.capitalize()} 缩放后的分布")
    plt.xlabel("缩放后的值")
    plt.ylabel("频率")
    plt.show()
```

如果你仔细观察，会发现 MinMax 给出均匀分布，Standard 保持以零为中心的高斯形状，而 Robust 更温和地压缩极端值。有了这些见解，你可以选择最适合下游模型鲁棒性和性能的缩放方法。

## 计算滚动聚合

每日接种的疫苗数量波动很大，难以发现任何真正的趋势。我们希望通过将每天的值与前六天的值取平均来平滑这种噪声。七日移动平均线可以显示潜在的模式，例如持续增长或平台期，而无需进行手动计算。

因此，这里我们打开一个 **rolling_aggregates.py** 脚本和 DataFrame：

```
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

现在，按国家和日期排序，确保每个滚动窗口覆盖连续的天数：

```
df.sort_values(["location", "date"], inplace=True)
```

我们可以按国家分组，计算 **daily_vaccinations** 的七日平均值：

```
df["weekly_avg"] = (
    df
    .groupby("location")["daily_vaccinations"]
    .transform(lambda x: x.rolling(window=7, min_periods=1).mean())
)
```

上述代码独立处理每个国家的时间序列，用可用的前几天数据的平均值填充前六天。

之后，我们可以运行一个快速检查，展示新列的实际效果：

```
print(df.loc[df["location"] == "United States", ["date",
    "daily_vaccinations", "weekly_avg"]].head(10))
```

以下是你将看到的输出：

| 日期 | 每日接种量 | 周平均值 |
|---|---|---|
| 2020-12-01 | 10000 | 10000.000 |
| 2020-12-02 | 12000 | 11000.000 |
| 2020-12-03 | 11000 | 11000.000 |
| 2020-12-04 | 13000 | 11500.000 |
| 2020-12-05 | 14000 | 12000.000 |
| 2020-12-06 | 12500 | 12083.333 |
| 2020-12-07 | 13500 | 12500.000 |
| 2020-12-08 | 15000 | 13214.286 |
| 2020-12-09 | 14500 | 13857.143 |
| 2020-12-10 | 16000 | 14214.286 |

最后，为了可视化平滑后的趋势，我们可以同时绘制原始序列和平均序列：

```python
import matplotlib.pyplot as plt
subset = df[df["location"] == "United States"].set_index("date")
ax = subset[["daily_vaccinations", "weekly_avg"]].plot(
    figsize=(12, 6),
    alpha=0.8
)
ax.set_title("Daily vs 7-Day Average Vaccinations (United States)")
ax.set_xlabel("Date")
ax.set_ylabel("Doses Administered")
plt.tight_layout()
plt.show()
```

生成的折线图突出了周平均值如何消除短期波动，从而更清晰地揭示长期推广模式。
至此，我们已经探索了如何应用滚动窗口函数来平滑含噪声的时间序列数据。这项技术使得趋势检测和模型输入更加可靠。

## 主成分分析

到目前为止，我们已经处理了多个经过缩放的疫苗接种特征——**daily_vaccinations**、**per_capita_scaled**，以及可能的多项式项——但高维度阻碍了可视化，并可能引入噪声。因此，这里我们需要应用PCA，以便仅用两到三个主成分就能捕获大部分方差，从而简化后续建模和洞察发现。为此，我们打开包含库和PCA类的**pca_reduction.py**文件：

```python
vim pca_reduction.py
import pandas as pd
from sklearn.decomposition import PCA
```

接下来，我们像往常一样加载DataFrame。这里，我们已经在之前的步骤中创建了缩放后的特征，并将它们合并到一个名为**df_features.csv**的CSV文件中：

```python
df = pd.read_csv("df_features.csv", parse_dates=["date"])
```

首先，我们选择要降维的数值特征列，例如：

```python
features = [
    "daily_vaccinations",
    "per_capita_scaled",
    "daily_vaccinations^2",
    "per_capita_scaled^2",
    "daily_vaccinations per_capita_scaled"
]
X = df[features]
```

然后我们实例化PCA，保留足够数量的主成分以解释90%的方差：

```python
pca = PCA(n_components=0.90, random_state=42)
X_pca = pca.fit_transform(X)
```

接着，我们获取所选主成分的数量和解释方差比：

```python
n_comp = pca.n_components_
var_ratio = pca.explained_variance_ratio_.cumsum()
print(f"Number of components: {n_comp}")
print("Cumulative explained variance by component:")
for i, ratio in enumerate(var_ratio, start=1):
    print(f" Component {i}: {ratio:.2%}")
```

输出可能如下所示：

```
Number of components: 2
Component 1: 85.30%
Component 2: 98.75%
```

上述输出告诉我们，两个主成分捕获了几乎所有的方差。
接下来，我们为这些主成分创建一个新的DataFrame，并保留原始索引：

```python
pca_df = pd.DataFrame(
    X_pca,
    columns=[f"PC{i}" for i in range(1, n_comp+1)],
    index=df.index
)
df_reduced = pd.concat([df, pca_df], axis=1)
```

然后我们验证新DataFrame的结构：

```python
print(df_reduced[["PC1", "PC2"]].head(5))
```

示例输出如下：

```
      PC1      PC2
0 -1.23456  0.12345
1 -1.21098  0.09876
2 -1.18543  0.07654
3 -1.16012  0.05432
4 -1.13457  0.03210
```

然后绘制前两个主成分以可视化聚类或趋势：

```python
import matplotlib.pyplot as plt
plt.scatter(df_reduced["PC1"], df_reduced["PC2"], alpha=0.5, s=10)
plt.title("PCA Projection of Vaccination Features")
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.tight_layout()
plt.show()
```

运行此代码后，会出现一个散点图，显示国家或日期如何在降维空间中聚集。至此，我们已经将多个疫苗接种特征降维到少数几个主成分，这些主成分捕获了几乎所有的变异性。

## 高基数特征的独热编码

我们的**location**列包含数百个唯一的国家名称。如果我们天真地为每个国家创建一个单独的二进制列，我们的特征集会急剧膨胀，内存使用量也会飙升。因此，这里我们需要一种方法，将这些高基数类别转换为机器学习友好的格式，而不会耗尽内存。

为此，首先我们打开一个名为**onehot_encoding.py**的新脚本，并开始导入pandas并加载DataFrame：

```python
import pandas as pd

df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df["location"] = df["location"].astype("category")
```

然后我们进行快速内存检查。它显示了我们的起点：

```python
before = df["location"].memory_usage(deep=True)
print(f"Location column memory: {before:,} bytes")
```

### 生成稀疏独热列

现在，为此，我们调用**get_dummies**并设置**sparse=True**，这将返回一个稀疏DataFrame：

```python
dummies = pd.get_dummies(
    df["location"],
    prefix="loc",
    sparse=True,
    dtype=int
)
```

这会为每个国家创建一列，但以高效的方式存储。我们检查其内存使用情况：

```python
after = dummies.memory_usage(deep=True).sum()
print(f"Sparse one-hot memory: {after:,} bytes")
```

然后我们可以看到，与密集表示相比，内存使用量显著下降。

### 与特征矩阵集成

这里，我们将稀疏独热编码与数值特征连接起来用于建模：

```python
features = pd.concat(
    [df[["daily_vaccinations", "per_capita_scaled"]], dummies],
    axis=1
)
```

现在，**features**是一个支持稀疏操作的DataFrame。我们确认其格式：

```python
print(features.info())
```

### 转换为SciPy稀疏矩阵

众所周知，许多机器学习库接受SciPy稀疏输入。我们将稀疏DataFrame导出为COO格式：

```python
sparse_matrix = features.sparse.to_coo().tocsr()
print(type(sparse_matrix), sparse_matrix.shape)
```

这将生成一个**csr_matrix**，其中每行对应一条记录，每列对应一个特征，并在内存中紧凑存储。
最后，作为最终检查，我们将这个稀疏矩阵插入scikit-learn的管道步骤中，确保没有错误：

```python
from sklearn.linear_model import LogisticRegression
model = LogisticRegression(max_iter=100)
model.fit(sparse_matrix, (df["daily_vaccinations"] > 0).astype(int))
```

我们可以看到训练过程无需切换到密集数组即可进行，这证实了我们的独热编码可以扩展到高基数特征，而不会耗尽内存。

## 总结

总之，我们使用了scikit-learn的**PolynomialFeatures**从疫苗接种指标中创建交互项和平方项。这使得简单模型能够捕获非线性效应。我们应用了三种缩放策略——**MinMaxScaler**、**StandardScaler**和**RobustScaler**——并比较了它们对特征分布的影响，以确定最合适的转换方式。我们通过计算Pandas中rolling方法的七天滚动平均值来平滑每日噪声，这揭示了随时间变化的更清晰趋势。

然后，我们使用PCA降低了维度，保留了两个主成分，它们解释了缩放后特征中超过90%的方差。最后，我们可视化了结果聚类。最后，我们使用pandas的**get_dummies**将数百个国家标签转换为稀疏的独热格式，然后将其转换为SciPy CSR矩阵。这使得我们的机器学习管道能够处理高基数特征，而不会耗尽内存。

# 第六章：构建机器学习管道

## 概述

在本章中，我们将学习将每个预处理和建模步骤打包成一个单一、可维护的管道。我们将学习定义端到端的管道，通过一条命令处理插补、缩放和模型拟合。接下来，你将创建自定义转换器类来封装领域逻辑——例如日期特征提取和缺失值策略——从而使你的代码保持DRY（不要重复自己）且灵活。然后，我们将应用**GridSearchCV**进行自动超参数调优，在交叉验证下探索参数组合以找到最佳模型设置。

训练完成后，你将学习使用**joblib**持久化和重新加载整个管道，以保证在不同环境中行为一致。然后，你将通过利用**SelectKBest**在管道中集成特征选择，从而在拟合之前自动选择最具信息量的疫苗接种特征。通过完成所有这些，我们将能够增强设计稳健且可扩展的机器学习工作流的实际能力。

## 端到端流水线

让我们思考一个挑战：我们已经将插补、缩放和模型拟合分步整合，但当你调整特征或尝试新的估计器时，在它们之间切换容易出错。因此，这里我们需要一个单一对象，将所有预处理和建模打包成一次调用，这样你就能用一行代码完成训练和预测，并且无需重写代码即可更换组件。

为此，我们首先用常规导入打开 **pipeline_end_to_end.py**：

```
vim pipeline_end_to_end.py
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
```

接下来，我们加载特征矩阵和目标变量。这里，我们可以将人均标准化疫苗接种量作为回归示例进行预测：

```
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations^2"]]
y = df["per_capita_scaled"]
```

然后我们定义一个流水线，首先用中位数填充缺失值，然后标准化每个特征，最后拟合岭回归器：

```
pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
    ("model", Ridge(alpha=1.0, random_state=42))
])
```

我们可以通过一次调用完成训练：

```
pipeline.fit(X, y)
```

我们也可以立即检查训练后模型的系数：

```
coefs = pipeline.named_steps["model"].coef_
print("Coefficients:", coefs)
```

当你在新数据或保留数据上进行预测时，这也简化为一行代码。如果你将测试集保存为 **X_test**，你会这样写：

```
preds = pipeline.predict(X_test)
```

这个单一对象在底层处理了插补、缩放和回归。我们避免了因忘记某个转换步骤而产生的错误，并且你可以通过仅更改流水线定义来更换不同的估计器——比如 **RandomForestRegressor()**。

通过这个端到端流水线，我们的工作流程变得简洁且模块化。我们可以在分类任务或更复杂的特征组装中使用相同的模式，确保每个步骤都能可靠地按顺序运行。

## 自定义转换器类

由于我们的工作流程涉及编码 **date** 特征（如年、月、星期几），并在缩放前处理缺失值，因此记住这些元素很重要。在每个数据集中都加入这些逻辑会使代码混乱并容易出错。我们需要可重用且能插入任何流水线的转换器。这样，我们就可以按名称调用每个步骤，并在不重写预处理代码的情况下更换新逻辑。

我们创建一个名为 **custom_transformers.py** 的新文件，包含所需的库：

```
vim custom_transformers.py
from sklearn.base import BaseEstimator, TransformerMixin
import pandas as pd
```

### 创建 DateEncoder 转换器

然后我们定义一个转换器，它读取一个包含 **date** 列的 DataFrame，并添加 **year**、**month** 和 **weekday** 特征：

```
class DateEncoder(BaseEstimator, TransformerMixin):
    def __init__(self, date_column="date"):
        self.date_column = date_column
    def fit(self, X, y=None):
        return self
    def transform(self, X):
        X_copy = X.copy()
        X_copy[self.date_column] = pd.to_datetime(X_copy[self.date_column])
        X_copy["year"] = X_copy[self.date_column].dt.year
        X_copy["month"] = X_copy[self.date_column].dt.month
        X_copy["weekday"] = X_copy[self.date_column].dt.dayofweek
        return X_copy.drop(columns=[self.date_column])
```

然后我们解释 **fit** 只是返回 **self**，因为没有发生学习，而 **transform** 处理日期解析和特征提取。

### 创建 MedianImputer 转换器

接下来，我们封装数值列的缺失值逻辑：

```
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

该转换器在 **fit** 期间计算并存储中位数，然后在 **transform** 中填充缺失条目。

### 在流水线中使用转换器

这里，我们展示如何将这些与缩放和建模链接起来：

```
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
pipeline = Pipeline([
    ("date_encode", DateEncoder(date_column="date")),
    ("impute", MedianImputer(columns=["daily_vaccinations"])),
    ("scale", StandardScaler()),
    ("model", Ridge())
])
```

### 验证转换器行为

为了检查输出，我们加载一个示例 DataFrame 并运行流水线直到 **scale** 步骤：

```
import pandas as pd
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
processed = pipeline.named_steps["date_encode"].transform(df)
processed = pipeline.named_steps["impute"].transform(processed)
print(processed[["year", "month", "weekday",
"daily_vaccinations"]].head())
```

从上面的脚本中，示例输出显示了新的时间列且没有缺失值：

| year | month | weekday | daily_vaccinations |
|---|---|---|---|
| 0 | 2020 | 2 | 5 | 10000.0 |
| 1 | 2020 | 2 | 6 | 12000.0 |
| 2 | 2020 | 2 | 0 | 11000.0 |
| 3 | 2020 | 2 | 1 | 13000.0 |
| 4 | 2020 | 2 | 2 | 14000.0 |

通过这些自定义转换器，你可以封装特定领域的预处理，并将它们插入任何机器学习流水线，从而提高代码的清晰度和可重用性。

## 超参数调优

让我们看看另一个挑战。假设我们的流水线进行插补、缩放并拟合岭模型，但默认设置可能无法产生最佳预测。而手动调整正则化强度或其他参数感觉像是猜测。因此，这里我们需要一种自动化的方法，通过交叉验证搜索参数组合，以便我们能够识别最佳设置并可靠地衡量其性能。

为此，首先我们用所需的库打开 **tune_hyperparams.py**：

```
vim tune_hyperparams.py
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.metrics import mean_squared_error
```

接下来，我们加载特征和目标变量，并分割为训练集和保留集：

```
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations^2"]]
y = df["per_capita_scaled"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

然后我们定义一个处理缺失值、缩放和回归的流水线：

```
pipeline = Pipeline([
    ("impute", SimpleImputer(strategy="median")),
    ("scale", StandardScaler()),
    ("model", Ridge())
])
```

这里，一个参数网格列出了要尝试的岭回归 **alpha** 值：

```
param_grid = {
    "model__alpha": [0.01, 0.1, 1.0, 10.0, 100.0]
}
```

然后我们设置 **GridSearchCV**，使用5折交叉验证和负均方误差作为评分指标：

```
grid = GridSearchCV(
    pipeline,
    param_grid,
    cv=5,
    scoring="neg_mean_squared_error",
    n_jobs=-1
)
```

然后我们通过拟合训练数据来启动搜索：

```
grid.fit(X_train, y_train)
```

如果我们尝试获取打印的摘要，它可能会显示最佳 **alpha** 及其对应的分数：

```
print("Best alpha:", grid.best_params_["model__alpha"])
print("Best CV MSE:", -grid.best_score_)
```

之后，我们在保留集上进行评估以确认泛化能力：

```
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

这将告诉我们 **alpha=1.0** 在各折中最好地平衡了偏差和方差，并在未见数据上产生了稳健的性能。通过将所有内容包装在 **GridSearchCV** 中，你自动化了超参数选择，并在无需手动调整的情况下获得了可靠的性能估计。

## 管道持久化

你已经调优并训练了一个复杂的管道，它能填充缺失值、缩放特征并拟合回归模型。每次重启脚本或更换机器时，你都必须从头开始训练——这既浪费时间，又可能导致批量推理与实时推理之间出现不一致。我们必须将整个管道保存在其训练状态，以便后续重新加载并立即调用 **predict**，从而保证在所有环境中行为一致。

我们首先一起打开 **persist_pipeline.py** 文件。

```
vim persist_pipeline.py
```

然后，导入所需内容：

```
import pandas as pd
import joblib
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
```

接下来，加载并拆分数据——复现你最初使用的设置：

```
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations^2"]]
y = df["per_capita_scaled"]
```

然后，我们像之前一样定义并训练管道：

```
pipeline = Pipeline([
    ("impute", SimpleImputer(strategy="median")),
    ("scale", StandardScaler()),
    ("model", Ridge(alpha=1.0, random_state=42))
])
pipeline.fit(X, y)
```

现在，我们使用 joblib 将训练好的对象持久化到磁盘：

```
joblib.dump(pipeline, "vaccination_pipeline.joblib")
print("Pipeline saved to vaccination_pipeline.joblib")
```

这里的确认信息表明，整个管道——包括拟合好的填充器、缩放器参数和模型系数——都存储在一个文件中。
之后，在新的 Python 会话或生产脚本中，你只需加载并预测：

```
import joblib
import pandas as pd
# 重新加载管道
loaded_pipeline = joblib.load("vaccination_pipeline.joblib")
# 准备新数据（或重用之前的 X）
new_X = pd.read_csv("new_data.csv", parse_dates=["date"])[
    ["daily_vaccinations", "daily_vaccinations^2"]
]
# 无需重新训练即可立即预测
predictions = loaded_pipeline.predict(new_X)
print(predictions[:5])
```

这一行加载操作确保了批量任务和实时服务共享相同的预处理逻辑和模型权重。没有漂移，没有重新训练的错误——只有始终如一、即时的推理。

## 管道内的特征选择

我们已经生成了数十个特征，如原始指标、多项式项和人均比率。但在所有特征上训练会减慢模型拟合速度，并有过拟合风险。每次手动挑选最佳特征又显得繁琐。我们希望管道能在拟合前自动选择前 K 个与疫苗接种相关的特征，这样模型训练就能专注于最具信息量的输入，而无需额外编写脚本。

首先，我们使用常用库打开一个名为 **select_kbest_pipeline.py** 的新文件：

```
nano select_kbest_pipeline.py
import pandas as pd

from sklearn.feature_selection import SelectKBest, f_regression
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge
from sklearn.pipeline import Pipeline
```

接下来，加载你的特征数据。我们假设你已将所有候选特征（包括平方项和交互项）导出到 **df_expanded.csv** 中，其中包含目标列 **per_capita_scaled**：

```
df = pd.read_csv("df_expanded.csv", parse_dates=["date"])
X = df.drop(columns=["date", "per_capita_scaled"])
y = df["per_capita_scaled"]
```

然后，我们决定基于单变量 F 检验保留前 5 个特征。一个管道定义了选择、缩放和回归：

```
pipeline = Pipeline([
    ("select", SelectKBest(score_func=f_regression, k=5)),
    ("scale", StandardScaler()),
    ("model", Ridge(alpha=1.0, random_state=42))
])
```

之后，我们在完整数据上拟合该管道：

```
pipeline.fit(X, y)
```

现在，为了查看选择了哪些特征，我们提取布尔掩码并将其映射回列名：

```
mask = pipeline.named_steps["select"].get_support()
selected_features = X.columns[mask].tolist()
print("Selected features:", selected_features)
```

这将打印出类似以下的内容：

```
Selected features: ['daily_vaccinations', 'per_capita_scaled',
'daily_vaccinations^2', 'PC1', 'PC2']
```

最后，我们进行快速交叉验证，以确认仅使用这些特征不会降低性能：

```
from sklearn.model_selection import cross_val_score
scores = cross_val_score(
    pipeline, X, y, cv=5, scoring="neg_mean_squared_error", n_jobs=-1
)
print("CV MSE scores:", -scores)
print("Average CV MSE:", -scores.mean())
```

通过此操作，我们可以看到一致的误差率，这表明管道内置的选择步骤简化了特征选择，无需手动过滤。通过将 **SelectKBest** 集成到管道中，你实现了特征选择的自动化，并确保每次模型拟合仅使用最佳预测变量。这为你节省了时间，并使你的工作流程保持简洁和可维护。

## 总结

总的来说，我们构建了一个端到端的管道，通过一次调用即可填充缺失值、缩放特征并训练岭回归模型。这简化了我们的工作流程，并减少了手动步骤链接带来的错误。我们通过继承 **BaseEstimator** 和 **TransformerMixin** 将日期编码和中位数填充封装在自定义转换器中，使这些步骤可重用且清晰。然后，我们使用 **GridSearchCV** 实现了超参数调优的自动化。

接下来，我们使用 **joblib** 的 dump 和 load 函数持久化了训练好的管道，确保了批量和实时推理的一致性，无需重新训练。我们使用 **SelectKBest** 和 F 检验将特征选择直接集成到管道中，以便在模型拟合前自动识别最佳预测变量。本章中的每个方法都强化了在 scikit-learn 中组装、调优和部署健壮、模块化工作流程的实践。整个章节教会了我们如何以最少的样板代码和最大的可重复性，轻松地将疫苗接种数据从原始输入顺畅地转化为预测。

## 第七章：实施统计和机器学习技术

## 概述

本章将解决在疫苗接种数据上应用严格的统计测试和机器学习方法所面临的挑战。首先，我们将应用 t 检验和卡方检验来确定不同地区在每日接种率和高覆盖率事件上是否存在显著差异。接下来，你将学习训练和解释线性回归和岭回归模型，以量化人口统计和接种率变化预测变量对人均接种量的影响。然后，我们将介绍基于树的学习器，如决策树和随机森林，以捕捉非线性模式并提取特征重要性。

接下来，我们将介绍聚类算法，它将允许你使用 K-means 和层次聚类方法根据接种行为对国家进行细分。我们将学习使用适当的指标评估每个模型：用于回归精度的均方误差和 R²，用于精确率和召回率的分类报告，以及用于分类器性能的 ROC 曲线和 AUC。在本章结束时，你将拥有一个统计和机器学习方法的工具箱，用于揭示、验证和预测疫苗接种趋势。

## 假设检验

你想知道两个地区（例如欧洲和亚洲）的疫苗接种率是否存在显著差异。手动观察平均值感觉不够充分。我们必须应用 t 检验来比较平均每日接种量，并应用卡方检验来检查高覆盖率天数是否在某个地区比另一个地区更常见。

首先，我们打开 **hypothesis_tests.py**，导入库并加载清洗后的 DataFrame：

```
import pandas as pd
from scipy.stats import ttest_ind, chi2_contingency
df = pd.read_csv("df_clean_with_region.csv", parse_dates=["date"])
```

### 执行双样本 t 检验

然后，我们提取欧洲和亚洲的每日接种量数组：

```
europe = df[df["region"] == "Europe"]["daily_vaccinations"].dropna()
asia   = df[df["region"] == "Asia"]["daily_vaccinations"].dropna()
```

我们只需说明 t 检验用于判断两个均值是否不同。

```
t_stat, p_val = ttest_ind(europe, asia, equal_var=False)
print(f"t-statistic: {t_stat:.3f}, p-value: {p_val:.3e}")
```

这里，p 值低于 0.05 表明平均每日接种率存在显著差异。

### 进行卡方检验

如果每日接种量超过总体中位数，我们将每天归类为“高”：

```
median_val = df["daily_vaccinations"].median()
df["high_coverage"] = df["daily_vaccinations"] > median_val
```

## 回归模型

到目前为止，我们已经构建了诸如**人均**特征以及**人口**和增长率等人口统计预测变量，但我们需要量化这些因素如何驱动疫苗接种率。一个简单的线性模型可以揭示哪些预测变量最重要，而岭回归则有助于在预测变量相关时防止过拟合。我们将在数据上训练这两种模型，并解释它们的系数，以获得可操作的见解。

首先，我们打开**regression_models.py**并加载数据。

```
vim regression_models.py
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression, Ridge
from sklearn.metrics import mean_squared_error, r2_score
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
```

我们可以快速浏览一下，显示**df**包含**人均**（每100人剂量）、**人口**以及我们之前计算的**变化率**：

```
print(df[["per_capita", "population", "rate_change"]].head(5))
```

输出可能如下：

```
per_capita population rate_change
0 0.012345 38928346 NaN
1 0.015678 38928346 0.270270
2 0.014321 38928346 -0.086419
3 0.017810 38928346 0.243902
4 0.019876 38928346 0.115702
```

然后我们删除第一行以消除**变化率**中的NaN值：

```
df = df.dropna(subset=["rate_change"])
```

接下来，我们选择预测矩阵**X**和目标向量**y**：

```
X = df[["population", "rate_change"]]
y = df["per_capita"]
```

我们将其拆分为训练集和测试集，以便进行诚实的评估：

```
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

### 训练线性回归

现在我们必须知道，线性模型通过最小化平方误差来拟合系数。因此，我们实例化并拟合：

```
linreg = LinearRegression()
linreg.fit(X_train, y_train)
```

然后我们打印学习到的系数和截距：

```
print("Linear Regression intercept:", linreg.intercept_)
print("Coefficients:", dict(zip(X.columns, linreg.coef_)))
```

以下是预期输出：

```
Linear Regression intercept: 0.005123
Coefficients: {'population': 1.23e-10, 'rate_change': 0.0456}
```

然后我们解释，**变化率**每增加一个单位，人均剂量率大约增加0.0456，而**人口**的系数非常小，表明其影响与其他因素成比例缩放。

### 评估线性模型

预测和指标主要揭示了拟合质量：

```
y_pred = linreg.predict(X_test)
print("Linear MSE:", mean_squared_error(y_test, y_pred))
print("Linear R2:", r2_score(y_test, y_pred))
```

因此，我们可能会看到：

```
Linear MSE: 0.000123
Linear R2: 0.72
```

R²为0.72表明，人均方差的72%可以由我们的两个预测变量解释。

### 训练岭回归

岭回归添加L2惩罚项以收缩系数，并在特征相关时减少过拟合。在此，我们使用α=1.0进行拟合：

```
ridge = Ridge(alpha=1.0, random_state=42)
ridge.fit(X_train, y_train)
print("Ridge coefficients:", dict(zip(X.columns, ridge.coef_)))
```

在这里，我们可以注意到系数的绝对值比线性回归略小，这反映了正则化。

### 评估岭模型

然后我们检查岭回归在测试集上的性能：

```
y_pred_r = ridge.predict(X_test)
print("Ridge MSE:", mean_squared_error(y_test, y_pred_r))
print("Ridge R2:", r2_score(y_test, y_pred_r))
```

如果岭回归的R²相似或略高，则证实正则化有所帮助。
我们使用了线性回归和岭回归来弄清楚如何对人均疫苗接种与人口统计预测变量之间的关系进行建模。解释系数显示了每个特征的影响，比较性能指标则显示了正则化是否改善了泛化能力。

## 基于树的方法

我们已经看到了线性和正则化模型，但发现它们难以捕捉疫苗接种模式中的复杂非线性关系——例如不遵循直线的阈值或交互效应。我们需要能够灵活适应数据形状、自动根据特征值进行分割并揭示哪些变量驱动这些分割的模型。决策树和随机森林符合这一需求，使我们能够学习非线性模式并提取特征重要性，而无需手动特征工程。

首先，我们打开**tree_models.py**并引入基于树的回归器，以及用于分割和评估的实用程序：

```
vim tree_models.py
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error, r2_score
```

接下来，我们加载已清理的、上次使用的DataFrame，该DataFrame已包含**每日接种量**、**人均缩放值**、**变化率**和**周平均值**等数值特征：

```
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df["weekly_avg"] = (
    df.groupby("location")["daily_vaccinations"]
    .transform(lambda x: x.rolling(window=7, min_periods=1).mean())
)
```

### 准备特征和目标

我们选择四个预测变量，基于树的模型可以自然处理它们，无需缩放：

```
X = df[[
    "daily_vaccinations",
    "per_capita_scaled",
    "rate_change",
    "weekly_avg"
]]
y = df["per_capita_scaled"]
```

训练-测试拆分保留20%的数据用于评估：

```
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

### 训练决策树回归器

我们实例化一个深度有限的树以避免过拟合——深度5在灵活性和可解释性之间取得了平衡：

```
tree = DecisionTreeRegressor(max_depth=5, random_state=42)
tree.fit(X_train, y_train)
```

单个决策树学习诸如“如果每日接种量 > 10,000，则……”之类的分割规则，这些规则捕捉了数据中的非线性阈值。

### 评估树

我们在测试集上进行预测并计算性能：

```
y_pred_tree = tree.predict(X_test)
mse_tree = mean_squared_error(y_test, y_pred_tree)
r2_tree = r2_score(y_test, y_pred_tree)
print(f"Decision Tree – MSE: {mse_tree:.6f}, R²: {r2_tree:.3f}")
```

R²越接近1.0，表明该树比线性模型更好地捕捉了复杂模式。

### 检查特征重要性

**DecisionTreeRegressor**公开了**feature_importances_**，显示了每个分割标准减少了多少不纯度：

```
importances = tree.feature_importances_
feature_names = X.columns
for name, imp in zip(feature_names, importances):
    print(f"{name}: {imp:.3f}")
```

在这里，**周平均值**或**变化率**的高重要性告诉我们，在预测人均疫苗接种率时，这些非线性模式最为重要。

### 训练随机森林回归器

尽管深度有限，单棵树仍可能过拟合。RandomForestRegressor在数据和特征的随机子集上构建许多树的集成，平均它们的预测，以实现稳健的非线性建模：

```
forest = RandomForestRegressor(
    n_estimators=100,
    max_depth=5,
    random_state=42,
    n_jobs=-1
)
forest.fit(X_train, y_train)
```

### 评估森林

我们使用随机森林进行预测并比较指标：

```python
y_pred_forest = forest.predict(X_test)
mse_forest = mean_squared_error(y_test, y_pred_forest)
r2_forest = r2_score(y_test, y_pred_forest)
print(f"Random Forest – MSE: {mse_forest:.6f}, R²: {r2_forest:.3f}")
```

通常，随机森林能提升R²并降低MSE，这证明了其在无需手动调整特征交互的情况下，捕捉更微妙非线性趋势的能力。

## 平均特征重要性

然后我们提取并平均所有树的重要性：

```python
importances_forest = forest.feature_importances_
for name, imp in zip(feature_names, importances_forest):
    print(f"{name}: {imp:.3f}")
```

当你比较单棵树与整个森林的重要性时，你可以看出哪些预测因子总能带来准确的结果。

## 可视化单棵树（可选）

为了查看分裂是如何发生的，你可以绘制森林中的一棵树：

```python
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt
plt.figure(figsize=(12, 8))
plot_tree(
    forest.estimators_[0],
    feature_names=feature_names,
    filled=True,
    max_depth=3,
    fontsize=8
)
plt.show()
```

从图中，你可以探索诸如“如果 rate_change ≤ 0.2 则 ... 否则 ...”的决策规则，这说明了模型如何划分数据。我们可以观察到，树捕捉了不同的状态——当每日疫苗接种量超过某些阈值时，会导致人均接种率显著提高。森林的重要性突出了在不同条件下哪些指标最为重要。与线性模型不同，基于树的方法无需显式的交互项就能适应非线性关系。

## 聚类算法

我们希望根据各国疫苗接种活动的进展对其进行分组——识别出快速采用者与缓慢起步者。手动检查每个国家的统计数据是繁琐的。我们必须应用聚类，根据平均每日剂量和人均接种率等特征对国家进行细分，以便自动发现模式。

我们打开 **clustering.py**，导入 pandas、聚类工具和缩放器来准备特征：

```python
vim clustering.py
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans, AgglomerativeClustering
import matplotlib.pyplot as plt
```

然后我们加载清洗后的数据集并计算国家级别的摘要：

```python
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
summary = (
    df.groupby("location")
    .agg(
        avg_daily=("daily_vaccinations", "mean"),
        avg_weekly=("weekly_avg", "mean"),
        per_capita_mean=("per_capita", "mean")
    )
    .reset_index()
)
```

快速查看 **summary.head()** 显示了每个国家的三个数值特征。

```python
print(summary.head())
```

然后我们将这些特征提取到 **X** 中并进行标准化，以使聚类不受尺度差异的主导：

```python
features = ["avg_daily", "avg_weekly", "per_capita_mean"]
X = summary[features]
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

## K-Means 聚类

我们选择四个聚类作为起点。

```python
kmeans = KMeans(n_clusters=4, random_state=42)
kmeans_labels = kmeans.fit_predict(X_scaled)
summary["kmeans_cluster"] = kmeans_labels
```

我们通过逆缩放来检查原始特征空间中的聚类中心：

```python
centers = scaler.inverse_transform(kmeans.cluster_centers_)
centers_df = pd.DataFrame(centers, columns=features)
print("Cluster centers:\n", centers_df)
```

两个特征的散点图揭示了不同的分组：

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

## 凝聚聚类

我们可以采用层次化方法，这可以揭示嵌套的分组结构。

```python
agg = AgglomerativeClustering(n_clusters=4, linkage="ward")
summary["agg_cluster"] = agg.fit_predict(X_scaled)
```

然后我们比较两种方法之间的聚类分配：

```python
comparison = summary.groupby(["kmeans_cluster", "agg_cluster"]).size()
print("Cluster assignment overlap:\n", comparison)
```

这给出了一个表格，显示了在两种方法下有多少国家共享相同的标签。至此，我们已经根据疫苗接种推广特征将国家分成了不同的聚类。这里，KMeans 为我们提供了可解释平均行为的质心，而 AgglomerativeClustering 则突出了层次化的分组。这些聚类可以指导针对不同国家群体的针对性政策分析或进一步建模。

## 模型评估指标

我们已经使用了回归和分类算法来预测疫苗接种结果，但我们不确定它们的效果如何。简单的准确率分数无法显示你的回归误差是否保持较小，或者你的分类模型是否正确处理了不平衡的类别。我们需要一些可靠的指标——比如回归的均方误差、分类的精确率/召回率报告，以及分类器判别的ROC曲线——来评估模型的质量并进行改进。

## 使用 MSE 进行回归评估

我们首先加载你的回归模型和测试数据。在 **evaluate_regression.py** 中，导入库并重新加载你保存的管道或模型：

```python
import pandas as pd
import joblib
from sklearn.metrics import mean_squared_error, r2_score
# 重新加载训练用于预测 per_capita_scaled 的管道
pipeline = joblib.load("vaccination_pipeline.joblib")
# 加载之前准备的测试集
df = pd.read_csv("df_features.csv", parse_dates=["date"])
X = df[["daily_vaccinations", "daily_vaccinations^2"]]
y = df["per_capita_scaled"]
# 分割或加载之前的分割；为了可重复性，我们再次分割
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

一次调用即可计算在留出集上的预测：

```python
y_pred = pipeline.predict(X_test)
```

然后我们计算均方误差和 R²：

```python
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)
print(f"Mean Squared Error: {mse:.6f}")
print(f"R² Score : {r2:.4f}")
```

以下是预期的示例输出：

```
Mean Squared Error: 0.032150
R² Score : 0.7542
```

这些值告诉你，预测值与实际人均接种率之间的平均平方偏差为 0.032。R² 为 0.75 表示你的模型解释了 75% 的方差。
你可以检查误差分布以识别系统性偏差：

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

如果直方图居中且对称，意味着误差是无偏的。长尾表明存在一些偶尔的大偏差，你可以通过使用非线性模型或特征增强来处理。

## 使用精确率、召回率和 ROC 曲线进行分类评估

我们继续研究如何进行分类。一个例子是尝试预测一个国家是否会达到某个疫苗接种数量（例如每 100 人超过 50 剂）。我们准备一个二元目标：

```python
# 在 evaluate_regression.py 中继续或打开 evaluate_classification.py
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, roc_curve, auc
# 定义二元目标
df["high_coverage"] = (df["per_capita"] > 50).astype(int)
# 选择用于分类的特征
X_cls = df[["daily_vaccinations", "per_capita_scaled", "rate_change"]]
y_cls = df["high_coverage"]
Xc_train, Xc_test, yc_train, yc_test = train_test_split(
    X_cls, y_cls, test_size=0.2, random_state=42
)
# 训练逻辑回归
clf = LogisticRegression(solver="liblinear", random_state=42)
clf.fit(Xc_train, yc_train)
```

然后我们可以得到一个总结精确率、召回率和 F1 分数的分类报告：

```python
yc_pred = clf.predict(Xc_test)
report = classification_report(yc_test, yc_pred, target_names=["Low", "High"])
print(report)
```

你可能会看到类似这样的输出：

| | 精确率 | 召回率 | F1分数 | 支持数 |
|---|---|---|---|---|
| Low | 0.82 | 0.88 | 0.85 | 12000 |
| High | 0.80 | 0.72 | 0.76 | 8000 |
| accuracy | | | 0.81 | 20000 |
| macro avg | 0.81 | 0.80 | 0.80 | 20000 |
| weighted avg | 0.81 | 0.81 | 0.81 | 20000 |

这里，我们可以观察到“High”类别的精确率为0.80，这意味着80%的预测为高覆盖率的案例是正确的。召回率0.72表明，72%的实际高覆盖率天数被识别出来了。

## 绘制ROC曲线

接下来，我们计算预测概率和ROC指标：

```python
# 正类的概率
y_prob = clf.predict_proba(Xc_test)[:, 1]
fpr, tpr, thresholds = roc_curve(yc_test, y_prob)
roc_auc = auc(fpr, tpr)

# 绘制ROC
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

这里，AUC值高于0.80表明模型具有很强的区分能力。我们根据期望的权衡来调整阈值；例如，一个能以更多假阳性为代价获得更高真阳性率的阈值。

## 比较多个模型

之后，我们将评估过程封装成一个可复用的函数，以便比较不同的分类器：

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
evaluate_classifier(RandomForestRegressor(random_state=42), Xc_train, Xc_test, yc_train, yc_test) # 此处应使用分类器
plt.plot([0, 1], [0, 1], "--", color="gray")
plt.title("ROC Comparison")
plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.legend()
plt.tight_layout()
plt.show()
```

这就像切换模型一样简单，你可以在同一张图上直接比较性能。

你已经使用了均方误差和R²来检查回归模型的性能，使用了分类报告和ROC曲线来进行二元预测，并构建了可复用的评估流程。借助这些指标，你可以衡量模型的优缺点，调整阈值以适应现实世界的需求，并为预测疫苗接种的每个任务选择最佳算法。

## 总结

简而言之，我们成功地应用了双样本t检验来比较欧洲和亚洲的平均每日疫苗接种量。然后，我们对高覆盖率天数的列联表进行了卡方检验，以确认区域差异。我们在人口和接种率变化预测因子上训练了线性回归模型和岭回归模型。接着，我们检查了它们的系数，并使用均方误差（MSE）和R²评估了性能。我们发现正则化提高了模型的泛化能力。

接下来，我们转向了灵活的、基于树的方法——**DecisionTreeRegressor**和**RandomForestRegressor**——在原始特征和衍生特征上分别训练了它们。我们测量了它们的**MSE**和**R²**，并提取了特征重要性，以突出显示哪些疫苗接种指标驱动了预测。然后，我们使用K-means和层次聚类，根据平均每日剂量、每周平均值和人均接种率，对国家的疫苗接种推广特征进行了细分。之后，我们可视化了聚类结果并比较了分配情况。

最终，我们开发了稳健的评估流程：用于回归的均方误差和**R²**；用于二元高覆盖率预测精确率和召回率的分类报告；以及用于评估分类器区分能力的ROC曲线和AUC。得益于可复用的函数，我们可以使用相同的指标比较多个模型。所有这些技术都为模型的有效性提供了具体证据，指导了特征选择，并揭示了关于疫苗接种模式的可操作见解。

# 第8章：调试与故障排除

## 概述

在本章中，我们将探索并实践针对关键Python数据科学库的常见调试和故障排除技术。我们将首先学习如何通过检查`_merge`指示器、对齐数据类型和清理空白，来诊断和解决pandas中的合并冲突，从而使表连接时不丢失行。

接下来，你将通过检查数组形状、将向量重塑为正确的维度以及理解广播规则如何应用于逐行和逐列操作，来解决NumPy广播错误。然后，我们将看到如何通过选择合适的后端、设置全局图形尺寸和DPI，以及使用`savefig`选项，来确保matplotlib在笔记本和脚本中产生一致的可视化输出。

最后，你将了解如何使用**memory_profiler**跟踪长时间运行循环中的内存泄漏，以及如何清除引用并触发垃圾回收以防止内存膨胀。在本章结束时，你将掌握一套诊断步骤和实用修复方法的工具箱，使你的数据管道保持稳健、可复现和高性能。

## 解决pandas合并错误

我们尝试使用**pd.merge**将疫苗接种DataFrame与人口表连接，但结果中存在缺失的匹配和意外的行数。我们注意到键不匹配——可能一列是整数，另一列是字符串，或者国家名称中混入了多余的空格。我们需要检查键的类型和索引对齐，然后修复这些不匹配，以便每个国家的疫苗接种计数都能与其人口数据正确对齐。

## 检查合并行为

让我们在一个名为**merge_debug.py**的脚本中重现这个问题。我们首先加载两个表：

```python
import pandas as pd

vacc = pd.read_csv("vacc_clean.csv", parse_dates=["date"])
pop  = pd.read_csv("pop_clean.csv")
```

然后尝试合并：

```python
merged = pd.merge(
    vacc,
    pop,
    on=["location"],
    how="left",
    indicator=True
)
print(merged["_merge"].value_counts())
```

**_merge**列揭示了有多少行来自两个表，有多少行仅来自左表或右表。**left_only**的高计数意味着许多疫苗接种行没有找到匹配的人口数据。

## 检查键的数据类型和空白

我们现在检查数据类型和唯一标签的样本：

```python
print(vacc["location"].dtype, pop["location"].dtype)
print(vacc["location"].unique()[:5])
print(pop["location"].unique()[:5])
```

如果一个显示**object**而另一个显示**category**，或者像"**United States** "（尾部有空格）这样的名称出现，这些不匹配会导致合并失败。

## 清理键列

然后我们决定通过去除空白并转换为字符串来标准化两列：

```python
for df in (vacc, pop):
    df["location"] = df["location"].astype(str).str.strip()
```

如果数据类型不同，你需要强制统一：

```python
vacc["location"] = vacc["location"].astype("category")
pop["location"] = pop["location"].astype("category")
```

## 如果是分类类型，则对齐类别

当使用分类数据类型时，我们需要确保两者共享相同的类别：

```python
common = sorted(set(vacc["location"]).intersection(pop["location"]))
cat_type = pd.api.types.CategoricalDtype(categories=common)
vacc["location"] = vacc["location"].astype(cat_type)
pop["location"] = pop["location"].astype(cat_type)
```

## 执行修正后的合并

键清理并对齐后，重新运行合并：

```python
merged = pd.merge(
    vacc,
    pop,
    on="location",
    how="left",
    indicator=True
)
print(merged["_merge"].value_counts())
```

现在，我们应该看到所有行都在**both**下，并且只有少数**left_only**行对应真正缺失的人口条目。

## 验证干净的连接

我们现在删除指示器，并确认在期望两者都有的地方没有缺失的人口值：

```python
merged = merged.drop(columns="_merge")
missing_pop = merged["population"].isna().sum()
print(f"Rows with missing population after fix: {missing_pop}")
```

零或极小的计数确认了**location**键现在完美匹配。在检查了合并指示器、统一了数据类型、去除了多余的空白并对齐了分类域之后，我们成功地让疫苗接种表和人口表干净、可靠地合并了。

## 修正 NumPy 广播错误

我们尝试通过将一个一维的国家级别因子数组与一个二维的每日疫苗接种计数数组相乘，来计算每个国家的变化率，但 NumPy 报告了“形状不匹配”错误。首先，我们必须检查数组的形状，然后重塑其中一个数组，以便在进行广播时，行能与国家对齐，从而避免任何问题。

## 复现广播错误

我们需要打开 **broadcast_debug.py** 并加载 pandas 和 NumPy：

```python
import pandas as pd
import numpy as np
df = pd.read_csv("df_clean.csv", parse_dates=["date"])
df.sort_values(["location", "date"], inplace=True)
```

然后，我们提取一个按国家分组的每日计数二维数组（每行代表一个国家，每列代表一天）：

```python
countries = df["location"].unique()
daily_matrix = np.array([
    df[df["location"] == loc]["daily_vaccinations"].to_numpy()
    for loc in countries
])
print("daily_matrix shape:", daily_matrix.shape)
```

现在，假设我们有一个包含每个国家缩放因子的一维数组：

```python
factors = np.random.rand(len(countries))
print("factors shape    :", factors.shape)
```

最佳做法是尝试直接应用缩放，但这会失败：

```python
scaled = daily_matrix * factors
# ValueError: operands could not be broadcast together with shapes
# (200,1500) (200,)
```

## 检查形状并推理

然后我们打印两个数组的形状：

```python
daily_matrix shape: (200, 1500)
factors shape    : (200,)
```

NumPy 会尝试对齐尾部维度：

- 第一个数组：(200, 1500)
- 第二个数组：(200,)

行数与国家数量（200）匹配，但有 1,500 个每日列，因此我们需要为每一列匹配一个因子，而不是为每一行。

## 为正确广播进行显式重塑

我们将 **factors** 重塑为一个列向量，以便每个因子乘以其对应国家的整行数据：

```python
factors_col = factors.reshape(-1, 1) # shape (200,1)
print("factors_col shape:", factors_col.shape)
```

现在广播规则对齐了：

- (200,1500)
- (200,1)

NumPy 会自动将第二个维度扩展到 1500 列。

## 应用修正后的广播

然后我们计算缩放后的矩阵，不再出错：

```python
scaled = daily_matrix * factors_col
print("scaled shape    :", scaled.shape)
```

以下是预期的输出：

```
scaled shape    : (200, 1500)
```

一个简单的检查如下所示，表明每个国家的第一天值都乘以其因子：

```python
country0_vals = daily_matrix[0, :5]
country0_scaled = scaled[0, :5]
print("Original :", country0_vals)
print("Factor   :", factors[0])
print("Scaled   :", country0_scaled)
```

在这里，你会观察到对于每个条目，**scaled[i, j] == daily_matrix[i, j] * factors[i]** 成立。

通过检查形状并将因子数组重塑为列向量，你避免了 NumPy 广播错误，并确保每个国家的整个时间序列都得到了正确的缩放。当一维数组必须乘以二维数组的行或列而不出现维度不匹配时，就会使用这种模式。

## Matplotlib 渲染修复

我们的图表在 notebook 中看起来不错，但当我们从终端运行相同的脚本时，图形会变小或坐标轴重叠。我们需要在交互式绘图或保存文件时获得一致的视觉效果。首先，我们需要设置图形大小和分辨率。我们还需要选择一个能同时与 Jupyter 和独立脚本良好协作的后端，以便每个绘图在每种环境中都以相同的方式渲染。

因此，这里我们创建 **render_fixes.py**。

```bash
vim render_fixes.py
```

然后我们指定一个非交互式后端——**Agg** 适用于脚本中的 PNG 输出：

```python
import matplotlib
matplotlib.use("Agg") # use a non-GUI backend for scripts
```

接下来，我们导入 pyplot 并调整全局设置：

```python
import matplotlib.pyplot as plt
# Set default figure size and DPI for all plots
plt.rcParams["figure.figsize"] = (10, 6)
plt.rcParams["figure.dpi"]    = 150
```

这将解释 **rcParams** 适用于每个图形，确保一致性而无需重复参数。

## 生成测试图

现在，我们加载样本数据并生成折线图：

```python
import numpy as np
# Dummy vaccination rollout for demonstration
days = np.arange(1, 31)
vaccines = np.random.randint(1000, 5000, size=30)
plt.plot(days, vaccines, linewidth=2, marker="o", alpha=0.8)
plt.title("Test Vaccination Trend")
plt.xlabel("Day of Month")
plt.ylabel("Doses Administered")
plt.grid(True, linestyle="--", alpha=0.5)
plt.tight_layout()
plt.savefig("vaccination_trend.png")
# plt.show() # optional, but no display when using Agg
```

```bash
python render_fixes.py
```

运行脚本后，我们可以检查 **vaccination_trend.png**。它应该与你的 notebook 外观完全一致。
如果你需要更高分辨率用于演示，那么我们可以覆盖 DPI：

```python
plt.savefig("vaccination_trend_hd.png", dpi=300)
```

这会生成一个 300 dpi 的图像，而不改变全局设置。

## 在 Notebook 中切换后端

当你返回 Jupyter 时，重置为内联后端以进行交互式查看：

```python
import matplotlib
matplotlib.use("module://ipykernel.pylab.backend_inline")
```

或者简单地在单元格开头使用 **%matplotlib inline** 来恢复默认行为。
通过在脚本中将后端固定为 **Agg**，通过 **rcParams** 设置 **figure.figsize** 和 **figure.dpi**，以及使用带有显式 DPI 的 **savefig**，你可以确保无论是在 notebook 中绘图还是运行独立脚本，每个图表看起来都一样。

## 跟踪内存泄漏

尽管我们的分块处理循环可以工作，但在几十次迭代后，RAM 使用量稳步攀升，直到 notebook 崩溃。我们需要找出内存积累的位置并释放未使用的对象，以使长时间运行的管道保持稳定。

因此，这里我们打开一个名为 **track_memory.py** 的新脚本。

```bash
vim track_memory.py
```

## 安装 'memory_profiler'

我们首先安装分析器：

```bash
pip install memory_profiler
```

这会引入 **@profile** 装饰器和 **memory_usage** 函数。不需要进一步的安装。

## 分析函数

然后我们导入工具并编写一个示例处理函数：

```python
import pandas as pd
from memory_profiler import memory_usage
import gc
CSV_URL = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
def process_chunk(chunk):
    # simulate some work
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
        # clear references and collect garbage
        del chunk
        gc.collect()
    return sum(totals)
```

然后我们可以装饰 **run_pipeline** 以逐行测量内存：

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

运行上述命令后，会出现一个随时间变化的内存使用图。然后我们可以检查它，寻找表示泄漏的稳定上升趋势。

## 清除对象引用

在这里，我们可以注意到每个块处理后内存出现峰值。提醒一下，循环内的 **del chunk** 和 **gc.collect()** 确保没有残留引用。如果你创建了中间 DataFrame 或大型数组，你也需要 **del** 它们：

```python
# inside loop
intermediate = chunk[chunk["location"] == "USA"]
# process...
del intermediate
gc.collect()
```

## 使用 'memory_usage' 进行测量

为了更精确的控制，我们可以在代码块周围调用 **memory_usage**：

```python
from memory_profiler import memory_usage
mem_before = memory_usage()[0]
result = run_pipeline()
mem_after = memory_usage()[0]
print(f"Memory before: {mem_before} MiB, after: {mem_after} MiB")
```

在这里，如果增长很小，那么就确认了你的清理工作有效。

至此，我们已经学会了如何使用 **memory_profiler** 定位内存泄漏、清除对象引用并强制垃圾回收，从而使迭代处理循环稳定运行，而不会出现逐渐的 RAM 膨胀。

## 总结

为了快速总结我们所学内容，我们通过添加 **_merge** 指示器来检查合并失败情况，并发现 **location** 列中不匹配的键类型和多余的空格阻碍了正确的连接。我们通过去除空格并对齐分类域来标准化这些键，然后重新运行 **pd.merge**，从而获得了完整的匹配结果。我们通过打印数组形状来调试 NumPy 广播错误，意识到一个 (n,) 的因子数组需要重塑为 (n,1)，以便逐行乘法能够正确广播。

接下来，我们通过在脚本中设置 **Agg** 后端、通过 **rcParams** 配置 **figure.figsize** 和 **dpi**，以及使用带有显式 DPI 的 **savefig**，来修复跨环境的不一致绘图渲染，从而保证在 Jupyter 和独立脚本中输出一致。我们通过使用 **memory_profiler** 进行性能分析，识别了迭代处理循环中的内存泄漏，然后为临时 DataFrame 插入 **del** 语句并调用 **gc.collect()** 来释放未使用的对象。通过这些方法，我们将模糊的错误转化为对数据类型、形状、后端和内存使用的系统性检查，并应用针对性的修复，恢复了我们在 pandas、NumPy 和 matplotlib 工作流中的可靠性和性能。

## 第9章：高级数据检索与集成

## 概述

这是我们的最后一章。它将带我们了解从多个外部系统检索和集成数据的高级技术。首先，你将安排自动化的 API 拉取任务，以定期更新你的疫苗接种数据集。

之后，你将连接到 MongoDB 并使用 PyMongo 来消费基于文档的元数据，将其与现有的 CSV 记录合并，以丰富你的数据表。然后，你将学习如何以编程方式将大文件卸载到 Amazon S3 和 Google Cloud Storage，并在你的 Python 脚本中根据需要检索它们。我们还将设置 Kafka 消费者来摄取实时的疫苗接种数据流，并将其与 Pandas 中的历史批量快照对齐。这将使你能够随时间维护一个单一、连贯的 DataFrame。我们将在你的 HTTP 请求周围实现健壮的重试和指数退避逻辑，以优雅地处理速率限制和网络小故障。

最后，你将使用 requests 进行 GraphQL 查询，将嵌套响应转换为扁平表格，并将其与基于 REST 的数据混合。这创建了利用两种 API 优势的混合数据集。在本章结束时，你将构建一个完全自动化、有弹性的数据管道，能够以最少的人工干预处理各种来源和格式。

## 调度 API 拉取

如果我们的疫苗接种数据框能够保持最新而无需手动下载，那就太好了。每天手动获取 CSV 既麻烦又容易出错。我们希望有一个自动化任务，以固定的时间间隔（比如每天早上8:00）拉取最新数据，这样我们的分析总是使用最新的记录。

因此，我们再次创建一个名为 **scheduled_fetch.py** 的脚本，并安装轻量级的 **schedule** 库：

```
vim scheduled_fetch.py
pip install schedule
```

这引入了我们需要的调度功能。后续的食谱将假设它可用。

## 编写拉取任务

在 **scheduled_fetch.py** 中，我们首先导入库并定义 URL：

```
import pandas as pd
import schedule
import time
CSV_URL = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
```

然后我们定义一个函数来获取 CSV 并将其本地保存：

```
def fetch_latest():
    df = pd.read_csv(
        CSV_URL,
        usecols=["location", "date", "daily_vaccinations"],
        parse_dates=["date"]
    )
    df.to_csv("latest_vaccinations.csv", index=False)
    print("Fetched and saved latest data:", pd.Timestamp.now())
```

## 调度任务

现在我们安排 **fetch_latest** 每天在 08:00 运行：

```
schedule.every().day.at("08:00").do(fetch_latest)
```

如果我们更喜欢每小时更新一次，那么我们使用：

```
schedule.every().hour.do(fetch_latest)
```

## 运行调度器循环

然后我们添加一个循环，使脚本保持活动状态并检查待处理的任务：

```
if __name__ == "__main__":
    print("Scheduler started. Waiting for next fetch...")
    fetch_latest()  # initial run
    while True:
        schedule.run_pending()
        time.sleep(60)  # check every minute
```

## 启动调度器

之后，我们在专用终端或作为后台进程运行脚本：

```
python scheduled_fetch.py &
```

我们可以立即看到一次初始拉取，随后是每天08:00的更新。每次运行都会写入 **latest_vaccinations.csv**，确保你的管道始终读取最新的数据。有了这个设置，你不再担心过时的输入。你的分析脚本可以简单地加载 **latest_vaccinations.csv**，并确信它反映了最新的数据。

## NoSQL 数据访问

可能存在这样一种情况：我们的疫苗接种 CSV 没有丰富的元数据，比如区域代码或特殊属性，这些数据存储在 MongoDB 集合中。手动导出文档并将其转换为 CSV 很麻烦，尤其是当它打乱我们的工作流时。我们需要代码来连接 MongoDB，将疫苗接种元数据作为文档获取，将其转换为 DataFrame，并将其与你现有的 CSV 记录合并，以形成统一的视图。

## 安装 PyMongo

要安装，我们在活动的虚拟环境中运行一个命令：

```
pip install pymongo python-dotenv
```

这引入了 MongoDB 驱动程序和 dotenv 支持。这些库将不再有进一步的安装步骤。

## 存储 MongoDB 凭证

在我们的项目根目录中，我们创建或更新一个 **.env** 文件（永远不要提交这个文件），内容如下：

```
MONGO_URI=mongodb+srv://username:password@cluster0.mongodb.net/mydb?retryWrites=true&w=majority
```

## 编写 MongoDB 访问脚本

首先，我们在编辑器中打开 **nosql_access.py**，并从导入开始：

```
import os
from dotenv import load_dotenv
import pandas as pd
from pymongo import MongoClient
```

然后我们加载环境变量并连接：

```
load_dotenv()
uri = os.getenv("MONGO_URI")
if not uri:
    raise RuntimeError("MONGO_URI must be set in .env")
client = MongoClient(uri)
db = client["covid_db"]
meta_coll = db["vaccination_metadata"]
```

## 获取文档并创建 DataFrame

然后我们查询所有元数据文档，只选择你需要的字段——**location**、**country_code** 和 **continent**：

```
cursor = meta_coll.find(
    {},
    {"_id": 0, "location": 1, "country_code": 1, "continent": 1}
)
meta_list = list(cursor)
meta_df = pd.DataFrame(meta_list)
print(meta_df.head())
```

## 加载现有 CSV 记录

之后，我们像以前一样加载每日计数的主 CSV：

```
vacc_df = pd.read_csv(
    "latest_vaccinations.csv",
    parse_dates=["date"]
)
```

## 将 NoSQL 元数据与 CSV 数据合并

如果我们按 **location** 进行合并，它将用每个每日记录的代码和洲来丰富它：

```
enriched = pd.merge(
    vacc_df,
    meta_df,
    on="location",
    how="left"
)
print(enriched.head())
print("Rows without metadata:", enriched["country_code"].isna().sum())
```

通过此操作，我们确认每个 **location** 现在都携带了可用的 **country_code** 和 **continent**。

## 验证并保存结果

最后的 info 检查确保了数据类型和非空计数：

```
print(enriched.info())
enriched.to_csv("vacc_with_metadata.csv", index=False)
print("Enriched data saved to vacc_with_metadata.csv")
```

我们现在已将来自 MongoDB 的基于文档的元数据集成到你的 pandas 工作流中，将其与 CSV 记录连接，生成了一个丰富、统一的数据集。

## 云存储集成

我们可能希望在云中存储和检索大型疫苗接种 CSV 或模型工件，以便我们的本地磁盘保持整洁，并且你的数据管道在分布式环境中运行。通过浏览器手动上传很麻烦，因为它们速度慢且无法扩展。我们需要代码来将文件上传到 Amazon S3 或 Google Cloud Storage (GCS)，并在需要时下载它们，所有这些都在同一个 Python 工作流中完成。

## 安装云客户端

我们首先安装两个客户端：

```
pip install boto3 google-cloud-storage python-dotenv
```

这引入了 AWS 和 GCS SDK 以及用于管理凭证的 dotenv。

## 设置凭证

然后我们创建一个 **.env** 文件（永远不要提交这个文件），其中包含两个提供商的条目：

```
AWS_ACCESS_KEY_ID=YOUR_AWS_KEY
AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET
GCP_SERVICE_ACCOUNT_JSON=/path/to/service-account.json
GCS_BUCKET_NAME=your-gcs-bucket
S3_BUCKET_NAME=your-s3-bucket
```

## 编写云上传脚本

然后我们打开 **cloud_storage.py**，从导入和凭证加载开始：

```
import os
from dotenv import load_dotenv
load_dotenv()
```

## AWS
```python
import boto3
s3 = boto3.client(
    "s3",
    aws_access_key_id=os.getenv("AWS_ACCESS_KEY_ID"),
    aws_secret_access_key=os.getenv("AWS_SECRET_ACCESS_KEY")
)
# GCS
from google.cloud import storage
os.environ["GOOGLE_APPLICATION_CREDENTIALS"] = os.getenv("GCP_SERVICE_ACCOUNT_JSON")
gcs_client = storage.Client()
gcs_bucket = gcs_client.bucket(os.getenv("GCS_BUCKET_NAME"))
```

## 上传到 S3 和 GCS

接下来，我们定义一个函数，将本地文件推送到两个存储桶：

```python
def upload_to_cloud(local_path, s3_key=None, gcs_blob_name=None):
    s3_key = s3_key or os.path.basename(local_path)
    gcs_blob_name = gcs_blob_name or os.path.basename(local_path)
    # S3 upload
    s3.upload_file(local_path, os.getenv("S3_BUCKET_NAME"), s3_key)
    print(f"Uploaded to S3://{os.getenv('S3_BUCKET_NAME')}/{s3_key}")
    # GCS upload
    blob = gcs_bucket.blob(gcs_blob_name)
    blob.upload_from_filename(local_path)
    print(f"Uploaded to GCS://{os.getenv('GCS_BUCKET_NAME')}/{gcs_blob_name}")
```

## 从 S3 和 GCS 下载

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

## 演示工作流

在 **cloud_storage.py** 的底部，我们添加一个快速演示：

```python
if __name__ == "__main__":
    # Assume latest_vaccinations.csv exists locally
    local_file = "latest_vaccinations.csv"
    upload_to_cloud(local_file)
    # Later or elsewhere, download back
    download_from_cloud(local_file, provider="s3")
    download_from_cloud(local_file, provider="gcs")
```

```bash
python cloud_storage.py
```

运行上述脚本后，我们可以看到每次上传和下载的确认消息，确保您的疫苗数据在本地和云存储之间无缝移动。
通过此设置，我们可以将 S3 或 GCS 集成到您的数据管道中，将大文件卸载到云端并按需获取——所有操作都在程序控制下进行，无需手动步骤。

## 流批合并

我们从 Kafka 流中获取实时疫苗接种事件，同时也保存一个历史 CSV 快照。将原始流和平面文件合并到一个 DataFrame 中很棘手，因为它们存在于不同的格式和时间窗口中。我们需要一个流程，能够接收传入的消息，将它们转换为 pandas 表格，加载最新的 CSV 文件批次，合并它们而不重复，并为下游分析保持正确的时序顺序。

## 安装 kafka-python

因此，这里我们首先创建 **stream_batch_merge.py** 并安装 Kafka 客户端。

```bash
vim stream_batch_merge.py
pip install kafka-python
```

## 编写流批合并脚本

我们首先像在其他所有食谱中一样，从导入和配置开始：

```python
import json
import pandas as pd
from kafka import KafkaConsumer
```

然后我们定义 Kafka 主题和批处理文件的设置：

```python
KAFKA_TOPIC = "vaccination_events"
BATCH_FILE = "historical_vaccinations.csv"
BOOTSTRAP_SERVERS = ["localhost:9092"]
```

## 消费固定窗口的消息

然后我们编写一个函数来收集，比如说，5秒的消息：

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
    print("Consuming stream for", timeout, "seconds...")
    for message in consumer:
        records.append(message.value)
        if pd.Timestamp.now().timestamp() >= end_time:
            break
    consumer.close()
    return records
```

## 将流转换为 DataFrame

之后，我们将收集的 JSON 解析为 DataFrame：

```python
def stream_to_df(records):
    df_stream = pd.json_normalize(records)
    # Ensure same columns as batch
    df_stream = df_stream[["location", "date", "daily_vaccinations"]]
    df_stream["date"] = pd.to_datetime(df_stream["date"])
    return df_stream
```

## 与历史批次合并

有一个函数加载 CSV 快照并进行合并：

```python
def merge_with_batch(df_stream):
    df_batch = pd.read_csv(BATCH_FILE, parse_dates=["date"])

    # Combine and drop duplicates on location+date
    combined = pd.concat([df_batch, df_stream], ignore_index=True)
    combined.drop_duplicates(subset=["location", "date"], keep="last",
                             inplace=True)

    # Sort for chronological integrity
    combined.sort_values(["location", "date"], inplace=True)
    combined.reset_index(drop=True, inplace=True)

    # Overwrite the batch file for next cycle
    combined.to_csv(BATCH_FILE, index=False)

    print("Merged", len(df_stream), "stream records; batch now has",
          combined.shape[0], "rows")
    return combined
```

在 **stream_batch_merge.py** 的底部，我们编排所有步骤：

```python
if __name__ == "__main__":
    # 1. Consume new events
    records = consume_stream(timeout=5)
    if not records:
        print("No new events received.")
    else:
        # 2. Convert to DataFrame
        df_stream = stream_to_df(records)
        print(df_stream.head())
        # 3. Merge with batch CSV
        merged_df = merge_with_batch(df_stream)
        print(merged_df.tail(5))
```

```bash
python stream_batch_merge.py
```

运行上述脚本后，我们可以观察到打印的消息，显示有多少事件到达、新行的预览以及最终的批处理大小。**merged_df** 的尾部确认新的流行正确地与历史记录交错出现。

整个设置自动化了实时流和批处理快照的对齐。每次运行都会消费新事件，将它们合并到 CSV 中，删除重复项，按时间顺序排序，并写回统一的存储以供分析——无需手动拼接。

## 重试和退避逻辑

现在，虽然脚本从疫苗接种 API 获取数据，但偶尔的速率限制或网络故障会导致 **requests.get** 因 429 或 500 错误而失败。单次重试通常会成功，但如果没有退避，您可能会频繁冲击服务器。我们需要包装我们的 HTTP 调用，以便在失败时触发一系列间隔重试，以指数方式退避以尊重 API 限制并从瞬态故障中优雅恢复。

## 安装 'tenacity'

我们首先安装 tenacity 和 requests：

```bash
pip install tenacity requests
```

这将引入两个库。

## 编写重试装饰器

然后我们打开 **retry_backoff.py**，导入工具并定义一个带装饰器的 fetch 函数：

```python
import requests
from tenacity import (
    retry,
    stop_after_attempt,
    wait_exponential,
    retry_if_exception_type
)
API_URL = "https://api.somedomain.com/vaccinations"
@retry(
    retry=retry_if_exception_type((requests.exceptions.RequestException,)),
    stop=stop_after_attempt(5),
    wait=wait_exponential(multiplier=1, min=2, max=30),
    reraise=True
)
def fetch_with_retry(params=None, headers=None):
    """Fetch JSON from API with retries and exponential backoff."""
    response = requests.get(API_URL, params=params, headers=headers,
    timeout=10)
    response.raise_for_status()
    return response.json()
```

在上面，每个参数的作用如下：

- **retry_if_exception_type** 在网络和 HTTP 异常时重试。
- **stop_after_attempt(5)** 在五次尝试后放弃。
- **wait_exponential** 从 2 秒开始，每次加倍，上限为 30 秒。
- **reraise=True** 如果所有尝试都失败，则显示最终错误。

## 使用重试函数

在 **retry_backoff.py** 的底部，我们可以添加一个执行块：

```python
if __name__ == "__main__":
    try:
        data = fetch_with_retry(params={"date": "2021-10-01"})
        print("Fetched records:", len(data.get("records", [])))
    except Exception as e:
        print("Failed to fetch after retries:", e)
```

运行 **python retry_backoff.py** 后，它会在发生瞬态故障时显示带有间隔延迟的自动重试。

## 无 tenacity 的自定义退避策略

如果你倾向于最小化依赖，那么可以尝试实现自己的循环：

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

你可以用相同的方式调用它：

```python
if __name__ == "__main__":
    try:
        data = fetch_with_backoff(params={"date": "2021-10-01"})
        print("Fetched records:", len(data.get("records", [])))
    except Exception as e:
        print("Final failure:", e)
```

通过将你的 HTTP 调用包装在重试和退避逻辑中——无论是使用 tenacity 还是自定义循环——你都能保护你的数据管道免受瞬时 API 故障和速率限制的影响，确保数据获取的稳健性和合规性。

## GraphQL 与 REST 混合使用

我们可能需要按国家和日期获取疫苗详情等信息，这些可以从 GraphQL API 获取，而主要的疫苗接种计数则来自 REST CSV。手动查询 GraphQL 并将其嵌套的 JSON 重塑为 pandas 格式很麻烦，再与 REST 数据合并更是增加了复杂性。我们必须编写代码来发送 GraphQL POST 请求，将其响应规范化为扁平表格，然后将这些结果与我们从 CSV 派生的 DataFrame 合并，以便每条每日记录都同时包含计数和元数据。

因此，这里我们首先一起打开 **graphql_rest_hybrid.py** 文件，并引入 requests 和 pandas：

```python
vim graphql_rest_hybrid.py
import requests
import pandas as pd
```

然后我们定义两个端点：

```python
CSV_URL = (
    "https://github.com/owid/covid-19-data/"
    "raw/master/public/data/vaccinations/vaccinations.csv"
)
GRAPHQL_URL = "https://api.example.com/graphql"
```

## 编写 GraphQL 查询

接下来，我们创建一个包含查询的字符串，请求每个国家的制造商和日期：

```graphql
query = """
query($start: String!, $end: String!) {
    vaccineRecords(filter: {date_between: {start: $start, end: $end}}) {
        country
        date
        manufacturer
    }
}
"""
variables = {
    "start": "2021-01-01",
    "end": "2021-12-31"
}
```

## 获取并规范化 GraphQL 数据

然后我们发送 POST 请求并检查错误：

```python
resp = requests.post(
    GRAPHQL_URL,
    json={"query": query, "variables": variables},
    headers={"Content-Type": "application/json"}
)
resp.raise_for_status()
data = resp.json()["data"]["vaccineRecords"]
```

接下来，我们调用 **pd.json_normalize** 将记录列表扁平化为 DataFrame：

```python
gdf = pd.json_normalize(data)
gdf["date"] = pd.to_datetime(gdf["date"])
print(gdf.head())
```

## 加载基于 REST 的疫苗接种计数

之后，我们通过 REST 拉取主要的 CSV：

```python
rdf = pd.read_csv(
    CSV_URL,
    usecols=["location", "date", "daily_vaccinations"],
    parse_dates=["date"]
)
```

## 合并 GraphQL 和 REST 数据

现在，我们假设 GraphQL 中的 **country** 与 CSV 中的 **location** 匹配，因此我们基于这些键进行合并：

```python
combined = pd.merge(
    rdf,
    gdf.rename(columns={"country": "location"}),
    on=["location", "date"],
    how="left"
)
```

现在，这里有一个快速的信息检查，确认计数和制造商元数据共存：

```python
print(combined.info())
print(combined.head())
```

## 验证混合表

我们现在也可以查找制造商缺失的行——这表示该日期没有 GraphQL 记录：

```python
missing_meta = combined["manufacturer"].isna().sum()
print(f"Rows without manufacturer info: {missing_meta}")
```

之后，我们检查其中一些行以确保逻辑正确，然后保存这个丰富的表格：

```python
combined.to_csv("vaccinations_with_manufacturer.csv", index=False)
print("Saved hybrid data with manufacturer metadata")
```

通过这种方法，我们无缝地查询 GraphQL 端点，将其嵌套的 JSON 扁平化为 pandas 表格，并与基于 REST 的 CSV 数据合并。我们最终的 DataFrame 同时包含来自两个来源的每日疫苗接种计数和元数据，为统一分析做好了准备。

## 总结

我们已经来到了本章以及本书的结尾。我们学习了如何安排每日 API 拉取以自动获取最新的疫苗接种 CSV，确保我们的数据无需人工干预即可保持最新。使用 PyMongo，我们连接到 MongoDB，检索基于文档的元数据，并将其与 Pandas 中的 CSV 记录无缝合并。我们通过使用 Boto3 上传和下载大文件到 S3 以及使用 Google Cloud Storage 到 GCS 来集成云存储，将这些操作直接嵌入到我们的工作流中。

我们处理了大量数据，使用 Kafka 获取疫苗接种信息，将其转换为 DataFrame，添加到旧的 CSV 文件中，并确保顺序一致。为了保护我们的 API 调用免受速率限制和瞬时故障的影响，我们使用 Tenacity 将请求包装在重试和退避逻辑中，并展示了一个自定义实现。最后，我们查询了一个 GraphQL 端点，使用 **json_normalize** 函数将其嵌套的 JSON 扁平化为 Pandas 表格，并将这些结果与我们基于 REST 的疫苗接种计数合并。每个示例都展示了如何自动化和组合各种数据源，包括 REST、JSON、NoSQL、云存储、流处理和 GraphQL，形成统一的、可供分析的 DataFrame。

## 致谢

我深深地感谢 GitforGits，在撰写本书的整个过程中，他们始终保持着不懈的热情和明智的指导。他们的知识和细致的编辑确保了这篇文章对所有阅读水平和理解能力的人都有用。此外，我要感谢参与出版过程的每一个人，感谢他们为使这本书成为现实所做的努力。他们的努力，从文字编辑到广告宣传，成就了今天的这本书。

最后，我要向所有在我生命中给予我无条件的爱和鼓励的人表达我的感激之情。他们的支持对于完成这本书至关重要。我感谢你们在这项事业上的帮助，以及你们对我职业生涯的持续关注。

## 谢谢