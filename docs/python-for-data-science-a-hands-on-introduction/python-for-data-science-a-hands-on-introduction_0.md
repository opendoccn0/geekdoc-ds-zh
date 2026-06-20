# 数据科学的 Python 实用入门指南

![](img/cover.png)

## 关于作者

Yuli Vasiliev 是一名程序员、作家和顾问，专注于开源开发、构建数据结构和模型以及实现数据库后端。他是 *Natural Language Processing with Python and spaCy*（No Starch Press，2020）的作者。

## 关于技术审阅者

Daniel Zingaro 博士是多伦多大学计算机科学副教授兼获奖教师。他的研究重点是理解和增强学生对计算机科学的学习。他是两本近期 No Starch Press 书籍的作者：*Algorithmic Thinking*（2020），一本关于算法和数据结构的实用、无数学指南；以及 *Learn to Code by Solving Problems*（2021），一本学习 Python 和计算思维的入门书。

# 引言

![](img/chapterart.png)

我们生活在一个信息技术（IT）世界中，计算机系统收集、处理海量数据，并从中提取有用信息。这种数据驱动的现实不仅影响着现代企业的运营方式，也影响着我们的日常生活。如果没有众多采用数据聚焦技术的设备和系统，我们许多人将难以与社会保持联系。移动地图和导航、在线购物以及智能家居设备是日常生活中数据聚焦技术的一些常见例子。

在商业世界中，公司通常使用 IT 系统从大量数据中提取可操作信息来做出决策。数据可能来自不同来源、不同格式，并且在准备好进行分析之前可能需要转换。例如，许多在线业务的公司使用数据分析来推动客户获取和留存，收集和衡量他们能衡量的一切，以建模和理解用户的行为。他们经常结合和分析来自许多不同来源的定量和定性用户数据，例如用户资料、社交媒体和公司网站。在许多情况下，他们使用 Python 编程语言完成所有这些任务。

本书将向您介绍 Python 数据处理的世界，没有学术术语的污染或过度的复杂性。您将学习使用 Python 进行数据导向的应用程序，编写代码来支持共享出行服务、生成产品推荐、预测股票市场趋势等等。通过这些现实世界的例子，您将获得使用关键 Python 数据科学库的实践、动手经验。

## 使用 Python 进行数据科学

易于理解的 Python 编程语言是访问、操作和洞察任何类型数据的理想选择。它既拥有用于基本操作的丰富内置数据结构，也拥有用于任何复杂程度数据分析和操作的强大开源库生态系统。我们将在本书中探索许多这样的库，包括 NumPy、pandas、scikit-learn、Matplotlib 等等。

使用 Python，您可以以最少的时间和精力编写简洁直观的代码，仅用几行代码就能表达大多数概念。事实上，Python 灵活的语法允许您用一行代码实现多个数据操作。例如，您可以编写一个单行代码，同时过滤、转换和聚合数据。




作为一门通用语言，Python 适用于各种各样的任务。当你使用 Python 时，可以将数据科学与其他任务无缝集成，从而创建功能齐全、全面的应用程序。例如，你可以构建一个机器人应用程序，该程序能根据用户的自然语言请求对股市进行预测。要创建这样的应用程序，你需要一个机器人 API、一个用于预测的机器学习模型，以及一个用于与用户交互的自然语言处理工具。Python 拥有强大的库来支持所有这些功能。

## 谁应该阅读本书？

本书面向希望更好地理解 Python 数据处理和分析能力的开发者。也许你所在的公司希望利用数据来改进业务流程、做出更好的决策并吸引更多客户。或者，你可能希望开发自己的数据驱动应用程序，或者仅仅是将 Python 知识扩展到数据科学领域。

本书假设你具备一些 Python 基础知识，并且能够按照说明执行诸如安装数据库或获取 API 密钥等任务。然而，本书从基础开始讲解 Python 数据科学概念，通过所有都经过详细解释的实践示例进行教学。你将通过实践来学习，无需任何数据经验。

## 本书包含什么？

本书首先从概念上介绍数据处理和分析，解释典型的数据处理流程。然后，我们将介绍 Python 的内置数据结构以及一些广泛用于数据科学应用的第三方 Python 库。接下来，我们将探索越来越复杂的技术，用于获取、组合、聚合、分组、分析和可视化不同大小和数据类型的数据集。随着本书的深入，我们将把 Python 数据科学技术应用于商业管理、市场营销和金融领域的实际用例。在此过程中，每章都包含“练习”部分，以便你可以练习并巩固刚刚学到的内容。

以下是每章内容的概览：

1.  第 1 章：数据基础 提供了理解数据处理要点的必要背景。你将了解到数据有不同的类别，包括结构化、非结构化和半结构化数据。然后，你将逐步了解典型数据分析过程所涉及的步骤。

2.  第 2 章：Python 数据结构 介绍了 Python 内置的四种数据结构：列表、字典、元组和集合。你将看到如何使用每种结构，以及如何将它们组合成更复杂的结构来表示现实世界的对象。

3.  第 3 章：Python 数据科学库 讨论了 Python 强大的第三方库生态系统，用于数据分析和操作。你将认识`pandas`库及其主要数据结构`Series`和`DataFrame`，它们已成为面向数据的 Python 应用程序的事实标准。你还将了解`NumPy`和`scikit-learn`，这两个也常用于数据科学的库。

4.  第 4 章：从文件和 API 访问数据 深入探讨获取数据并将其加载到脚本中的细节。你将学习如何从不同来源（如文件和 API）将数据加载到 Python 脚本中的数据结构中，以进行进一步处理。

5.  第 5 章：使用数据库 继续讨论将数据导入 Python，涵盖如何处理数据库数据。你将看到访问和操作存储在不同类型数据库中的数据的示例，包括关系数据库（如`MySQL`）和 NoSQL 数据库（如`MongoDB`）。

6.  第 6 章：聚合数据 通过将数据分组并执行聚合计算来解决数据汇总问题。你将学习使用`pandas`对数据进行分组，并生成小计、总计和其他聚合结果。

7.  第 7 章：组合数据集 涵盖如何将来自不同来源的数据组合成单个数据集。你将学习 SQL 开发者用于连接数据库表的技术，并将其应用于 Python 内置数据结构、`NumPy`数组和`pandas` `DataFrame`。

8.  第 8 章：创建可视化 讨论可视化作为揭示数据中隐藏模式的最自然方式。你将了解不同类型的可视化，如折线图、条形图和直方图，并看到如何使用领先的 Python 绘图库`Matplotlib`来创建它们。你还将使用`Cartopy`库生成地图。

9.  第 9 章：分析位置数据 解释如何使用`geopy`和`Shapely`库处理位置数据。你将学习获取和使用静态及移动对象的 GPS 坐标的方法，并探索一个实际例子：共享出行服务如何为给定的上车点识别最佳车辆。

10.  第 10 章：分析时间序列数据 介绍一些可以应用于时间序列数据的分析技术，以从中提取有意义的统计数据。特别是，本章的示例说明了如何将时间序列数据分析应用于股票市场数据。

11.  第 11 章：从数据中获取洞察 探索从数据中获取洞察以做出明智决策的策略。作为一个例子，你将学习如何发现超市销售产品之间的关联，从而确定哪些商品组合经常在单次交易中被一起购买（这对推荐和促销很有用）。

12.  第 12 章：用于数据分析的机器学习 涵盖使用`scikit-learn`进行高级数据分析任务。你将训练机器学习模型，根据星级评分对产品评论进行分类，并预测股票价格趋势。

# 1 数据基础

![](img/chapterart.png)

*数据*对不同的人意味着不同的东西：股票交易员可能认为数据是实时股票报价，而 NASA 工程师可能将数据与来自火星探测器的信号联系起来。然而，当涉及到数据处理和分析时，相同或相似的方法和技术可以应用于各种数据集，无论其来源如何。重要的是数据的结构。

本章从概念上介绍数据处理和分析。我们将首先了解你可能需要处理的主要数据类别，然后触及常见的数据来源。接下来，我们将考虑典型数据处理流程中的步骤（即获取、准备和分析数据的实际过程）。最后，我们将探讨 Python 作为数据科学工具的独特优势。

## 数据类别

程序员将数据分为三大类：非结构化、结构化和半结构化。在数据处理流程中，源数据通常是非结构化的；由此，你形成结构化或半结构化的数据集以进行进一步处理。然而，有些流程从一开始就使用结构化数据。例如，处理地理位置的应用程序可能直接从 GPS 传感器接收结构化数据。以下部分将探讨三大类数据以及时间序列数据，这是一种可以是结构化或半结构化的特殊数据类型。

### 非结构化数据

非结构化数据是没有预定义组织系统或模式的数据。这是最普遍的数据形式，常见示例包括图像、视频、音频和自然语言文本。为了说明，考虑以下制药公司的财务声明：

```
GoodComp shares soared as much as 8.2% on 2021-01-07 after the company announced positive early-stage trial results for its vaccine.
```



这段文本被视为非结构化数据，因为其中的信息并非按照预定义的模式组织。相反，信息随机散布在陈述中。你可以用多种方式重写这段陈述，同时传达相同的信息。例如：

```
Following the January 7, 2021, release of positive results from its vaccine trial, which is still in its early stages, shares in GoodComp rose by 8.2%.
```

尽管缺乏结构，非结构化数据可能包含重要信息，你可以通过适当的转换和分析步骤提取这些信息，并将其转换为结构化或半结构化数据。例如，图像识别工具首先将图像中的像素集合转换为预定义格式的数据集，然后分析这些数据以识别图像中的内容。同样，下一节将展示几种从我们的财务报表中提取数据并将其结构化的方法。

## 结构化数据

结构化数据具有预定义的格式，指定了数据的组织方式。此类数据通常存储在存储库中，例如关系数据库或仅仅是 `*.csv`（逗号分隔值）文件。输入到此类存储库的数据称为 `记录`，其中的信息按 `字段` 组织，这些字段必须按照与预期结构匹配的顺序排列。在数据库中，相同结构的记录在称为 `表` 的容器中进行逻辑分组。一个数据库可以包含多个表，每个表都有一组固定结构的字段。

结构化数据有两种基本类型：数值型和分类型。`分类型数据` 是指可以根据相似特征进行分类的数据；例如，汽车可以按品牌和型号分类。另一方面，`数值型数据` 以数字形式表达信息，允许你对其进行数学运算。

请记住，分类型数据有时可以取数值。例如，考虑邮政编码或电话号码。尽管它们以数字表示，但对它们进行数学运算（如找到中位数邮政编码或平均电话号码）没有任何意义。

我们如何将上一节介绍的文本样本组织成结构化数据？我们对这段文本中的特定信息感兴趣，例如公司名称、日期和股票价格。我们希望以以下格式将这些信息呈现在字段中，以便插入数据库：

```
Company:   ABC
Date:      yyyy-mm-dd
Stock:     nnnnn
```

使用 `自然语言处理 (NLP)` 技术（一门训练机器理解人类可读文本的学科），我们可以提取适合这些字段的信息。例如，我们通过识别一个分类型数据变量来查找公司名称，该变量只能是多个预设值之一，例如 Google、Apple 或 GoodComp。同样，我们可以通过将其显式排序与一组显式排序格式（如 `yyyy-mm-dd`）进行匹配来识别日期。在我们的示例中，我们按如下方式识别、提取并呈现数据：

```
Company:   GoodComp
Date:      2021-01-07
Stock:     +8.2%
```

要将此记录存储在数据库中，最好将其呈现为行状的字段序列。因此，我们可能将记录重组为矩形数据对象或二维矩阵：

```
Company  | Date      | Stock
---------------------------
GoodComp |2021-01-07 | +8.2%
```

你选择从同一非结构化数据源中提取的信息取决于你的需求。我们的示例陈述不仅包含 GoodComp 在特定日期的股票价值变化，还通过短语“该公司宣布其疫苗的早期试验结果呈阳性”指出了变化的原因。从这个角度来看待该陈述，你可能会创建一个包含以下字段的记录：

```
Company:   GoodComp
Date:      2021-01-07
Product:   vaccine
Stage:     early-stage trial
```

将其与我们提取的第一个记录进行比较：

```
Company:   GoodComp
Date:      2021-01-07
Stock:     +8.2%
```

请注意，这两个记录包含不同的字段，因此具有不同的结构。因此，它们必须存储在两个不同的数据库表中。

## 半结构化数据

在信息的结构特征不符合严格格式要求的情况下，我们可能需要处理半结构化数据格式，这允许我们在同一容器（数据库表或文档）中拥有不同结构的记录。与非结构化数据一样，半结构化数据不依赖于预定义的组织模式；然而，与非结构化数据不同的是，半结构化数据样本确实表现出一定程度的结构，通常以自描述标签或其他标记的形式出现。

最常见的半结构化数据格式包括 XML 和 JSON。我们的财务报表以 JSON 格式可能如下所示：

```json
{
  "Company": "GoodComp",
  "Date":    "2021-01-07",
  "Stock":   8.2,
  "Details": "the company announced positive early-stage trial results for its vaccine."
}
```

在这里，你可以识别出我们之前从陈述中提取的关键信息。每条信息都与一个描述性标签配对，例如 `"Company"` 或 `"Date"`。得益于这些标签，信息的组织方式与上一节中出现的方式类似，但现在我们有了第四个标签 `"Details"`，它与原始陈述的整个片段配对，而该片段看起来是非结构化的。这个示例展示了半结构化数据格式如何在单个记录中同时容纳结构化和非结构化的数据片段。

此外，你可以将多个结构不等的记录放入同一个容器中。在这里，我们将从示例财务报表中得出的两个不同记录存储在同一个 JSON 文档中：

```json
[
  {
    "Company": "GoodComp",
    "Date":    "2021-01-07",
    "Stock":   8.2
  },
  {
    "Company": "GoodComp",
    "Date":    "2021-01-07",
    "Product": "vaccine",
    "Stage":   "early-stage trial"
  }
]
```

回顾上一节的讨论，关系数据库作为一个严格结构化的数据存储库，无法在同一表中容纳不同结构的记录。

## 时间序列数据

时间序列是按时间顺序索引或列出的一组数据点。许多金融数据集以时间序列的形式存储，因为金融数据通常由特定时间的观测值组成。

时间序列数据可以是结构化的，也可以是半结构化的。想象一下，你正在从出租车的 GPS 跟踪设备中按固定时间间隔接收位置记录。数据可能以以下格式到达：

```json
[
  {
    "cab": "cab_238",
    "coord": (43.602508,39.715685),
    "tm": "14:47",
    "state": "available"
  },
  {
    "cab": "cab_238",
    "coord": (43.613744,39.705718),
    "tm": "14:48",
    "state": "available"
  }
  ...
]
```

每分钟都会到达一条新的数据记录，其中包含来自 `cab_238` 的最新位置坐标（纬度/经度）。每条记录具有相同的字段序列，并且每个字段在记录之间具有一致的结构，允许你将此时间序列数据作为常规结构化数据存储在关系数据库表中。

现在假设数据以不等间隔到达（这在实践中很常见），并且在一分钟内收到多组坐标。传入的结构可能如下所示：

```json
[
  {
    "cab": "cab_238",
    "coord": [(43.602508,39.715685),(43.602402,39.709672)],
    "tm": "14:47",
    "state": "available"
  },
  {
    "cab": "cab_238",
    "coord": (43.613744,39.705718),
    "tm": "14:48",
    "state": "available"
  }
]
```




请注意，第一个`coord`字段包含两组坐标，因此与第二个`coord`字段不一致。此数据是半结构化的。

## 数据来源

既然你已经了解了数据的主要类别，那么你可能会从哪些来源接收这些数据呢？一般来说，数据可能来自许多不同的来源，包括文本、视频、图像和设备传感器等。然而，从你将编写的 Python 脚本的角度来看，最常见的数据来源是：

*   应用程序编程接口（API）

*   网页

*   数据库

*   文件

此列表并非旨在详尽无遗或具有限制性；还有许多其他数据来源。例如，在第 9 章中，你将看到如何将智能手机用作数据处理管道的 GPS 数据提供者，具体是通过使用一个机器人应用程序作为连接智能手机和你的 Python 脚本的中间件。

从技术上讲，此处列出的所有选项都需要你使用相应的 Python 库。例如，在从 API 获取数据之前，你需要安装该 API 的 Python 封装器，或者使用 Requests Python 库直接向 API 发出 HTTP 请求。同样，为了从数据库访问数据，你需要在 Python 代码中安装一个连接器，使你能够访问特定类型的数据库。

虽然这些库中的许多必须下载和安装，但一些用于加载数据的库是 Python 默认附带的。例如，要从 JSON 文件加载数据，你可以利用 Python 内置的`json`包。

在第 4 章和第 5 章中，我们将更详细地讨论数据来源问题。特别是，你将学习如何将特定数据从不同来源加载到 Python 脚本中的数据结构中以进行进一步处理。现在，我们将简要介绍前面列表中提到的每种常见来源类型。

### API

如今，获取数据最常见的方式或许是通过 API（一种使两个应用程序能够相互通信的软件中间件）。如前所述，要在 Python 中使用 API，你可能需要以 Python 库的形式安装该 API 的封装器。如今最常见的方法是通过`pip`命令。

并非所有 API 都有自己的 Python 封装器，但这并不一定意味着你不能从 Python 调用它们。如果 API 提供 HTTP 服务，你可以使用 Requests 库从 Python 与该 API 交互。这为你打开了成千上万个 API 的大门，你可以在 Python 代码中使用它们来请求数据集以进行进一步处理。

在为特定任务选择 API 时，你应该考虑以下几点：

1.  **功能** 许多 API 提供类似的功能，因此你需要了解你的具体需求。例如，许多 API 允许你从 Python 脚本中进行网络搜索，但只有一部分允许你按发布日期缩小搜索结果范围。

2.  **成本** 许多 API 允许你使用所谓的`开发者密钥`，这通常是免费提供的，但有一定的限制，例如每天的调用次数有限。

3.  **稳定性** 得益于 Python 包索引（PyPI）仓库（[`pypi.org`](https://pypi.org)），任何人都可以将 API 打包成`pip`包并公开发布。因此，几乎任何你能想象到的任务都有一个（或多个）API，但并非所有这些都完全可靠。幸运的是，PyPI 仓库会跟踪包的性能和使用情况。

4.  **文档** 流行的 API 通常有相应的文档网站，允许你查看所有 API 命令及其示例用法。作为一个好的范例，请查看纳斯达克数据链接（又名 Quandl）API 的文档页面（[`docs.data.nasdaq.com/docs/python-time-series`](https://docs.data.nasdaq.com/docs/python-time-series)），在那里你可以找到进行不同时间序列调用的示例。

许多 API 以以下三种格式之一返回结果：JSON、XML 或 CSV。任何这些格式的数据都可以轻松地转换为 Python 内置或常用的数据结构。例如，雅虎财经 API 检索和分析股票数据，然后返回已经转换为 pandas DataFrame 的信息，这是一个我们将在第 3 章讨论的广泛使用的结构。

### 网页

网页可以是静态的，也可以是根据用户交互动态生成的，在这种情况下，它们可能包含来自许多不同来源的信息。无论哪种情况，程序都可以读取网页并提取其部分内容。这被称为`网页抓取`，只要页面是公开可用的，这完全是合法的。

Python 中典型的抓取场景涉及两个库：Requests 和 BeautifulSoup。Requests 获取页面的源代码，然后 BeautifulSoup 为页面创建一个`解析树`，这是页面内容的层次表示。你可以使用 Pythonic 的惯用法搜索解析树并从中提取数据。例如，以下解析树片段：

```
[<td title="03/01/2020 00:00:00"><a href="Download.aspx?ID=630751" id="lnkDownload630751" 
 target="_blank">03/01/2020</a></td>,
<td title="03/01/2020 00:00:00"><a href="Download.aspx?ID=630753" id="lnkDownload630753" 
 target="_blank">03/01/2020</a></td>,
<td title="03/01/2020 00:00:00"><a href="Download.aspx?ID=630755" id="lnkDownload630755" 
 target="_blank">03/01/2020</a></td>]
```

可以轻松地在 Python 脚本的`for`循环中转换为以下项目列表：

```
[
  {'Document_Reference': '630751', 'Document_Date': '03/01/2020', 
   'link': 'http://www.dummy.com/Download.aspx?ID=630751'}
  {'Document_Reference': '630753', 'Document_Date': '03/01/2020', 
   'link': 'http://www.dummy.com/Download.aspx?ID=630753'}
  {'Document_Reference': '630755', 'Document_Date': '03/01/2020', 
   'link': 'http://www.dummy.com/Download.aspx?ID=630755'}
]
```

这是将半结构化数据转换为结构化数据的一个例子。

### 数据库

另一个常见的数据来源是关系型数据库，它提供了一种机制来高效地存储、访问和操作你的结构化数据。你使用结构化查询语言（SQL）请求从数据库中的表中获取数据或将部分数据发送到表中。例如，以下对数据库中`employees`表发出的请求仅检索在 IT 部门工作的程序员列表，从而无需获取整个表：

```
SELECT first_name, last_name FROM employees WHERE department = 'IT' and title = 'programmer'
```

Python 有一个内置的数据库引擎 SQLite。或者，你也可以使用任何其他可用的数据库。在访问数据库之前，你需要在你的环境中安装数据库客户端软件。

除了传统的严格结构化数据库外，近年来对能够将异构和非结构化数据存储在类似数据库的容器中的需求不断增长。这导致了所谓的`NoSQL`（`非 SQL`或`不仅仅是 SQL`）数据库的兴起。NoSQL 数据库使用灵活的数据模型，允许你使用`键值`方法存储大量非结构化数据，其中每个数据项都可以使用关联的键进行访问。如果我们之前示例的财务报表存储在 NoSQL 数据库中，它可能看起来像这样：

```
key   value
---   -----
...   
26    GoodComp shares soared as much as 8.2% on 2021-01-07 after the company announced ...
```

整个报表与一个标识键`26`配对。将整个报表存储在数据库中可能看起来很奇怪。然而，请记住，可以从单个报表中提取多个可能的记录。存储整个报表使我们能够灵活地在以后提取不同的信息片段。

### 文件





文件可能包含结构化、半结构化和非结构化数据。Python 内置的 `open()` 函数允许你打开文件，以便在脚本中使用其数据。然而，根据数据格式（例如 CSV、JSON 或 XML）的不同，你可能需要导入相应的库，才能对其进行读取、写入和/或追加操作。

纯文本文件不需要额外的库来处理，在 Python 中它们简单地被视为行的序列。例如，看看以下 Cisco 路由器可能发送到日志文件的消息：

```
dat= 'Jul 19 10:30:37'
host='sm1-prt-highw157'
syslogtag='%SYS-1-CPURISINGTHRESHOLD:'
msg=' Threshold: Total CPU Utilization(Total/Intr): 17%/1%, 
           Top 3 processes(Pid/Util):  85/9%, 146/4%, 80/1%'
```

你将能够逐行读取此内容，寻找所需的信息。因此，如果你的任务是查找包含 CPU 使用率信息的消息并从中提取特定数据，你的脚本应将代码片段中的最后一行识别为要选择的消息。在第 2 章中，你将看到一个如何使用文本处理技术从文本数据中提取特定信息的示例。

## 数据处理流程

在本节中，我们将从概念上了解数据处理所涉及的步骤，也称为数据处理流程。应用于数据的通常步骤是：

1.  获取

2.  清洗

3.  转换

4.  分析

5.  存储

正如你将看到的，这些步骤并非总是泾渭分明。在某些应用中，你可以将多个步骤合并为一个，或者完全省略某些步骤。

### 获取

在处理数据之前，你需要先获取它。这就是为什么数据获取是任何数据处理流程的第一步。在上一节中，你了解了最常见的数据源类型。其中一些源允许你仅根据请求加载所需的数据部分。

例如，对 Yahoo Finance API 的请求要求你指定公司的股票代码以及检索该公司股票价格的时间段。同样，允许你检索新闻文章的 News API 可以处理多个参数以缩小所请求文章的列表，包括来源和发布日期。然而，尽管有这些限定参数，检索到的列表可能仍需要进一步过滤。也就是说，数据可能需要清洗。

### 清洗

数据清洗是检测和纠正损坏或不准确数据，或删除不必要数据的过程。在某些情况下，此步骤不是必需的，获取的数据可立即用于分析。例如，`yfinance` 库（Yahoo Finance API 的 Python 封装）将股票数据作为可直接使用的 `pandas` `DataFrame` 对象返回。这通常允许你跳过清洗和转换步骤，直接进入数据分析。

但是，如果你的获取工具是网络爬虫，数据肯定需要清洗，因为 HTML 标记片段可能会与有效负载数据一起包含在内，如下所示：

```
6.\tThe development shall comply with the requirements of DCCâ\x80\x99s Drainage Division as follows\r\n\r\n
```

清洗后，此文本片段应如下所示：

```
6\. The development shall comply with the requirements of DCC's Drainage Division as follows
```

除了 HTML 标记，抓取的文本可能包含其他不需要的文本，如以下示例所示，其中短语 *A View full text* 仅仅是超链接文本。你可能需要打开此链接才能访问其中的文本：

```
Permission for proposed amendments to planning permission received on the 30th A View full text
```

你还可以使用数据清洗步骤来过滤特定实体。例如，在从 News API 请求一组文章后，你可能需要仅选择指定时间段内标题包含货币或百分比短语的文章。此过滤可被视为数据清洗操作，因为其目标是删除不必要数据并为数据转换和数据分析操作做准备。

### 转换

数据转换是更改数据格式或结构以准备分析的过程。例如，为了从我们的 GoodComp 非结构化文本数据中提取信息（如我们在“结构化数据”中所做的那样），你可能会将其分解为单个单词或 *标记*，以便命名实体识别（NER）工具可以查找所需信息。在信息提取中，*命名实体* 通常代表现实世界中的对象，例如人、组织或产品，可以通过专有名词来识别。还有代表日期、百分比、金融术语等的命名实体。

许多 NLP 工具可以自动为你处理这种转换。经过这样的转换后，分解后的 GoodComp 数据将如下所示：

```
['GoodComp', 'shares', 'soared', 'as', 'much', 'as', '8.2%', 'on',
 '2021-01-07', 'after', 'the', 'company', 'announced', 'positive',
 'early-stage', 'trial', 'results', 'for', 'its', 'vaccine']
```

其他形式的数据转换更为深入，将文本数据转换为数值数据。例如，如果我们收集了一系列新闻文章，我们可以通过执行 *情感分析* 来转换它们，这是一种文本处理技术，生成一个代表文本中表达情感的数字。

情感分析可以使用 `SentimentAnalyzer` 等工具实现，该工具可在 `nltk.sentiment` 包中找到。典型的分析输出可能如下所示：

```
Sentiment  URL
---------  ----------------------------------------------------------------
0.9313     https://mashable.com/uk/shopping/amazon-face-mask-store-july-28/
0.9387     https://skillet.lifehacker.com/save-those-crustacean-shells-to
                -make-a-sauce-base-1844520024
```

我们数据集中的每个条目现在都包含一个数字，例如 `0.9313`，代表相应文章中表达的情感。由于每篇文章的情感都以数字形式表示，我们可以计算整个数据集的平均情感，从而确定对感兴趣对象（如某家公司或产品）的整体情感。

### 分析

分析是数据处理流程中的关键步骤。在这里，你解释原始数据，从而得出并非显而易见的结论。

继续我们的情感分析示例，你可能想要研究在指定时间段内对某家公司的情感与其股价之间的关系。或者，你可能将股票市场指数数据（如标准普尔 500 指数）与同一时期广泛采样的新闻文章中表达的情感进行比较。以下片段说明了数据集可能的样子，其中标准普尔 500 数据与当天新闻的整体情感并列显示：

```
Date         News_sentiment   S&P_500
---------------------------------------
2021-04-16    0.281074         4185.47 
2021-04-19    0.284052         4163.26
2021-04-20    0.262421         4134.94 
```

由于情感数据和股票数据都以数字表示，你可以在同一图表上绘制两个对应的图形进行可视化分析，如 图 1-1 所示。

![一张折线图使用两条不同的线，在相同的日期序列（x 轴）上绘制不同的数据点（y 轴）。](img/f01001.png)

图 1-1：可视化数据分析示例

可视化分析是解释数据最常用且最有效的方法之一。我们将在第 8 章更详细地讨论可视化分析。

### 存储




在大多数情况下，你需要存储数据分析过程中生成的结果，以便后续使用。你的存储选项通常包括文件和数据库。如果你预计数据会被频繁重用，后者是更优的选择。

## Pythonic 之道

使用 Python 进行数据科学时，你的代码应以*Pythonic*的方式编写，这意味着它应该简洁高效。Pythonic 代码通常与*列表推导式*相关联，这是一种用单行代码实现有用数据处理功能的方法。

我们将在第 2 章更详细地介绍列表推导式，但目前，以下快速示例展示了 Pythonic 概念在实践中如何运作。假设你需要处理这段多句话的文本片段：

```
txt = ''' Eight dollars a week or a million a year - what is the difference? A mathematician or a wit would give you the wrong answer. The magi brought valuable gifts, but that was not among them. - The Gift of the Magi, O'Henry'''
```

具体来说，你需要按句子拆分文本，为每个句子创建一个单独的单词列表，并排除标点符号。得益于 Python 的列表推导式功能，所有这些都可以在单行代码中实现，即所谓的*单行代码*：

```
word_lists = [[w.replace(',','') ❶ for w in line.split() if w not in ['-']]
            ❷ for line in txt.replace('?','.').split('.')]
```

`for line in txt`循环❷将文本拆分成句子，并将这些句子存储在一个列表中。然后，`for w in line`循环❶将每个句子拆分成单独的单词，并将这些单词存储在更大列表中的一个列表里。结果，你得到了以下的列表的列表：

```
[['Eight', 'dollars', 'a', 'week', 'or', 'a', 'million', 'a', 'year', 'what',
  'is', 'the', 'difference'], ['A', 'mathematician', 'or', 'a', 'wit',
  'would', 'give', 'you', 'the', 'wrong', 'answer'], ['The', 'magi',
  'brought', 'valuable', 'gifts', 'but', 'that', 'was', 'not', 'among',
  'them'], ['The', 'Gift', 'of', 'the', 'Magi', "O'Henry"]]
```

在这里，你成功地在单行代码中完成了数据处理流程的两个步骤：清洗和转换。你通过从文本中移除标点符号来清洗数据，并通过将单词彼此分离以形成每个句子的单词列表来转换数据。

如果你是从其他编程语言转向 Python 的，尝试用那种语言来实现这个任务。它需要多少行代码？

## 总结

阅读本章后，你应该对数据的主要类别、数据的来源以及典型的数据处理流程如何组织有了一个粗略的了解。

正如你所看到的，数据有三大类别：非结构化、结构化和半结构化。数据处理流程中的原始输入材料通常是**非结构化数据**，它经过清洗和转换步骤，变成可供分析的结构化或半结构化数据。你还了解了从一开始就使用结构化或半结构化数据的数据处理流程，这些数据通过 API 或关系数据库获取。

# 2 Python 数据结构

![](img/chapterart.png)

数据结构组织和存储数据，使数据更易于访问。Python 自带四种数据结构：列表、元组、字典和集合。这些结构易于使用，但可用于处理复杂的数据操作，使 Python 成为最受欢迎的数据分析语言之一。

本章将介绍 Python 的四种内置数据结构，重点介绍那些能让你以最少的编码轻松构建功能性数据密集型应用的功能。你还将学习如何将基本结构组合成更复杂的结构，例如字典列表，以更准确地表示现实世界的对象。你将把这些知识应用于自然语言处理领域，并简要介绍如何处理照片。

## 列表

Python 的*列表*是一个有序的对象集合。列表中的元素用逗号分隔，整个列表用方括号括起来，如下所示：

```
[2,4,7]
['Bob', 'John', 'Will']
```

列表是可变的，这意味着你可以添加、删除和修改列表的元素。与我们将在本章后面讨论的集合不同，列表可以包含重复的元素。

列表包含的元素代表一系列通常相关、相似的事物，这些事物可以逻辑地分组在一起。一个典型的列表只包含属于单一类别的元素（即同质数据，如人名、文章标题或参与者编号）。在为手头的任务选择合适的工具时，理解这一点至关重要。如果你需要一个包含具有不同属性的对象的结构，请考虑使用元组或字典。

### 创建列表

要创建一个基本列表，只需将一系列元素放在方括号内，并将该序列赋值给一个变量名：

```
regions = ['Asia', 'America', 'Europe']
```

然而，在实践中，列表通常是从头开始动态填充的，通常使用一个在每次迭代中计算一个项目的循环。在这种情况下，你的第一步是创建一个空列表，如下所示：

```
regions = []
```

一旦创建了列表，你就可以根据需要添加、删除和排序列表中的项目。你可以使用 Python 的各种列表对象方法来执行这些以及其他任务。

### 使用常见的列表对象方法

列表对象方法是在列表中实现特定行为的函数。在本节中，我们将介绍一些常见的列表对象方法，包括`append()`、`index()`、`insert()`和`count()`。为了练习使用它们，首先创建一个空白列表。你将逐步将其构建为一个待办事项列表，填充家务事并进行组织：

```
my_list = []
```

也许最常见的列表对象方法是`append()`。它将一个项目添加到列表的末尾。你可以使用`append()`向你的待办事项列表添加一些家务事，如下所示：

```
my_list.append('Pay bills')
my_list.append('Tidy up')
my_list.append('Walk the dog')
my_list.append('Cook dinner')
```

列表现在包含四个项目，按它们被添加的顺序排列：

```
['Pay bills', 'Tidy up', 'Walk the dog', 'Cook dinner']
```

列表中的每个项目都有一个称为*索引*的数字键。这个特性使列表能够按指定的顺序保存其项目。Python 使用从零开始的索引，这意味着序列的第一个项目被分配索引 0。

要从列表中访问单个项目，请指定列表的名称，后跟方括号中所需项目的索引。例如，以下是如何仅打印待办事项列表中的第一项：

```
print(my_list[0])
```

`print()`函数产生以下输出：

```
Pay bills
```

你不仅可以使用列表的索引来访问所需的项目，还可以在列表的特定位置插入新项目。假设你想在遛狗和做晚饭之间向待办事项列表添加一项新的家务。要进行此插入，你首先使用`index()`方法确定你想在其之前插入新项目的项目的索引。在这里，你将其存储在变量`i`中：

```
i = my_list.index('Cook dinner')
```

这将成为新家务的索引，你现在可以使用`insert()`方法添加它，如下所示：

```
my_list.insert(i, 'Go to the pharmacy')
```

新的家务被添加到列表的指定索引处，将所有后续家务向下移动一位。更新后的列表如下所示：

```
['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner']
```



由于列表允许重复项，你可能需要检查某个项目在列表中出现了多少次。这可以通过`count()`方法来实现，如下例所示：

```
print(my_list.count('Tidy up'))
```

`print()`函数显示列表中只有一个`'Tidy up'`实例，但将这个项目在你的每日清单中多次列出可能是个好主意！

### 使用切片表示法

可以通过*切片表示法*从列表等顺序数据类型中访问一系列项目。要获取列表的切片，请指定起始位置的索引和结束位置的索引加 1。用冒号分隔两个索引，并将它们括在方括号中。例如，你可以按如下方式打印待办事项列表的前三项：

```
print(my_list[0:3])
```

结果是索引为 0 到 2 的项目列表：

```
['Pay bills', 'Tidy up', 'Walk the dog']
```

切片中的起始索引和结束索引都是可选的。如果省略起始索引，切片将从列表的开头开始。这意味着前面示例中的切片可以安全地更改为：

```
print(my_list[:3])
```

如果省略结束索引，切片将一直持续到列表的末尾。以下是打印索引为 3 及更高项目的示例：

```
print(my_list[3:])
```

结果是待办事项列表中的最后两项：

```
['Go to the pharmacy', 'Cook dinner']
```

最后，你可以同时省略两个索引，这样你将获得整个列表的副本：

```
print(my_list[:])
```

结果是：

```
['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner']
```

切片表示法不仅限于从列表中提取子序列。你也可以用它来代替`append()`和`insert()`方法，用数据填充列表。例如，你可以向列表末尾添加两个项目：

```
my_list[len(my_list):] = ['Mow the lawn', 'Water plants']
```

`len()`函数返回列表中的项目数量，这也是列表外第一个未使用位置的索引。你可以安全地从这个索引开始添加新项目。以下是列表现在的样子：

```
['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner',
 'Mow the lawn', 'Water plants']
```

类似地，你可以使用`del`命令和切片来删除项目，如下所示：

```
del my_list[5:]
```

这将删除索引为 5 及以上的项目，从而使列表恢复到之前的形式：

```
['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner']
```

### 将列表用作队列

*队列*是一种抽象数据类型，可以使用列表数据结构来实现。队列的一端始终用于插入项目（*入队*），另一端用于移除项目（*出队*），从而遵循*先进先出（FIFO）*原则。在实践中，FIFO 原则常用于仓储：最先到达仓库的产品是最先离开的产品。以这种方式组织商品销售有助于防止产品过期，确保较旧的产品最先被售出。

使用 Python 的`deque`对象（*双端队列*的缩写）可以轻松地将 Python 列表转换为队列。在本节中，我们将使用你的待办事项列表来探讨这是如何工作的。要使列表作为队列运行，已完成的任务应从开头移除，而新任务则出现在列表末尾，如图 2-1 所示。

![待办事项列表任务以从左到右的块状图排列。新任务添加在右侧；已完成的任务在左侧移除。](img/f02001.png)

图 2-1：将列表用作队列的示例

以下是实现图中所示过程的代码：

```
from collections import deque
queue = deque(my_list)
queue.append('Wash the car')
print(queue.popleft(), ' - Done!')
my_list_upd = list(queue)
```

在此脚本中，你首先将前面示例中的`my_list`对象转换为`deque`对象，该对象是 Python `collections`模块的一部分。`deque()`对象构造函数为传入的列表对象添加了一组方法，使其更容易用作队列。在这个特定示例中，你使用`append()`方法向队列右侧添加一个新元素，然后使用`popleft()`方法从队列左侧移除一个项目。此方法不仅移除最左边的项目，还返回它，从而将其输入到你的打印消息中。你应该会看到以下消息：

```
Pay bills - Done!
```

在脚本的最后一行将`deque`对象转换回列表后，更新后的待办事项列表如下所示：

```
['Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner', 'Wash the car']
```

如你所见，第一个项目已被推出列表，而新项目已被追加。

### 将列表用作栈

与队列类似，*栈*是一种抽象数据结构，你可以基于列表来组织。栈遵循*后进先出（LIFO）*原则，即最后添加的项目是最先被检索的。要使你的待办事项列表作为栈运行，你需要按相反顺序完成任务，从最右边的任务开始。以下是在 Python 中实现此概念的方法：

```
my_list = ['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner']
stack = []
for task in my_list:
  stack.append(task)
while stack:
  print(stack.pop(), ' - Done!'))
print('\nThe stack is empty')
```

在`for`循环中，你将待办事项列表中的任务推入另一个定义为列表的栈中，从第一个任务开始。这是在循环中使用`append()`动态填充空列表的示例。然后，在`while`循环中，你从栈中移除任务，从最后一个开始。你使用`pop()`方法来完成此操作，该方法移除列表中的最后一个项目并返回被移除的项目。栈的输出将如下所示：

```
Cook dinner - Done!
Go to the pharmacy - Done!
Walk the dog - Done!
Tidy up - Done!
Pay bills - Done!

The stack is empty
```

### 将列表和栈用于自然语言处理

列表和栈有许多实际应用，包括在自然语言处理（NLP）领域。例如，你可以使用列表和栈从文本中提取所有名词短语。名词短语由一个名词及其左侧的句法子节点（即所有在名词左侧且在句法上依赖于该名词的词，如形容词或限定词）组成。因此，要从文本中提取名词短语，你需要搜索文本中的所有名词及其左侧的句法子节点。这可以通过基于栈的算法来实现，如图 2-2 所示。

![短语“a ubiquitous data structure”被逐个单词地添加到栈中，从左到右，单词从右到左被移除。对该短语的解析显示箭头从“structure”指向其他每个单词。](img/f02002.png)

图 2-2：将列表用作栈的示例

该图以单个名词短语*A ubiquitous data structure*为例。右侧句法树中的箭头说明了单词*A*、*ubiquitous*和*data*如何成为名词*structure*的句法子节点，该名词被称为这些句法子节点的*中心词*。该算法从左到右分析文本，一次一个单词，如果该单词是名词或名词的左侧句法子节点，则将其推入栈中。当算法遇到不符合此描述的单词，或者文本中没有剩余单词时，就找到了一个完整的名词短语，并将其从栈中提取出来。



要实现这种基于栈的名词短语提取算法，你需要安装 spaCy——领先的开源 Python 自然语言处理库，以及其英文模型之一。使用以下命令：

```
$ pip install -U spacy
$ python -m spacy download en_core_web_sm
```

以下脚本使用 spaCy 实现了这一领先的开源 Python 自然语言处理库：

```python
import spacy
txt = 'List is a ubiquitous data structure in the Python programming language.'

nlp = spacy.load('en_core_web_sm')
doc = nlp(txt)
stk = []
for w in doc:
  if w.pos_ == 'NOUN' or w.pos_ == 'PROPN': ❶
    stk.append(w.text)
  elif (w.head.pos_ == 'NOUN' or w.head.pos_ == 'PROPN') and (w in w.head.lefts): ❷
    stk.append(w.text)
  elif stk: ❸
    chunk = ''
    while stk:
      chunk = stk.pop() + ' ' + chunk ❹
    print(chunk.strip())
```

脚本的前几行遵循了使用 spaCy 分析文本短语的标准设置流程。你导入 spaCy 库，定义待处理的句子，并加载 spaCy 的英文模型。之后，你将 `nlp` 管道应用于该句子，指示 spaCy 生成句子的句法结构，这是名词短语提取等任务所必需的。

接下来，你实现前面描述的算法，遍历文本中的每个单词。如果你找到一个名词 ❶ 或其左侧句法子节点之一 ❷，就使用 `append()` 操作将其发送到栈中。你使用 spaCy 的内置属性（如 `w.head.lefts`）进行这些判断，这些属性允许你遍历句子的句法结构并找到所需的单词。因此，通过 `w in w.head.lefts`，你查找一个单词的中心词（`w.head`），然后查找该中心词的左侧句法子节点（`.lefts`），并确定该单词是否是其中之一。举例来说，当评估单词 *ubiquitous* 时，`w.head` 会返回 *structure*（*ubiquitous* 的句法中心词），而 *structure* 的 `.lefts` 会返回单词 *a*、*ubiquitous* 和 *data*，这证明 *ubiquitous* 确实是 *structure* 的一个左子节点。

完成算法后，一旦你确定文本中的下一个单词不属于当前名词短语（既不是名词，也不是名词的左子节点）❸，你就得到了一个完整的名词短语，并从栈中提取单词 ❹。此脚本找到并输出以下三个名词短语：

```
List
a ubiquitous data structure
the Python programming language.
```

### 使用列表推导式进行改进

在第 1 章中，你看到了一个使用列表推导式创建列表的例子。在本节中，我们将使用列表推导式来改进我们的名词短语提取算法。改进解决方案的功能通常需要你对现有代码进行重大增强。然而，在这种情况下，由于涉及列表推导式，要进行的增强将非常紧凑。

查看 图 2-2 中显示的句法依赖树，你可能会注意到图中描绘的短语的每个元素都通过句法弧直接与名词 *structure* 相关。然而，名词短语也可以遵循另一种模式，其中一些单词与短语的名词没有直接的句法关系。图 2-3 展示了这样一个短语的依赖树可能是什么样子。注意，副词 *most* 是形容词 *useful* 的子节点，而不是名词 *type* 的子节点，但它仍然是以 *type* 为中心词的名词短语的一部分。

![解析短语 “the most useful type.” 箭头从 “type” 指向 “the”，从 “type” 指向 “useful”，从 “useful” 指向 “most。”](img/f02003.png)

图 2-3：一个更复杂名词短语的句法依赖树

我们需要改进上一节的脚本，使其也能提取像 图 2-3 中所示的名词短语，其中短语中的一些单词与短语的名词没有直接连接。为了完善我们的算法，让我们首先比较图 2-2 和图 2-3 中描绘的句法依赖树，找出它们的共同点。重要的相似之处在于，在两棵树中，名词短语中每个从属单词的中心词都可以在其右侧找到。然而，构成短语的名词可能不遵循此模式。例如，在句子 “List is a ubiquitous data structure in the Python programming language” 中，单词 *structure* 是一个名词短语的中心词，但它自身的中心词（动词 *is*）位于其左侧。为确保如此，你可以运行以下脚本，输出句子中每个单词的中心词：

```python
txt = 'List is a ubiquitous data structure in the Python programming language.'
import spacy
nlp = spacy.load('en')
doc = nlp(txt)
for t in doc:
  print(t.text, t.head.text)
```

我们的新算法需要扫描文本，寻找中心词在其右侧的单词，从而指示潜在的名词短语。其思想是为句子创建一种矩阵，指示一个单词的中心词是否在其右侧。为了可读性，中心词在右侧的单词可以按其在句子中的原样包含在矩阵中，而所有其他单词可以用零替换。因此，对于以下句子：

```
List is arguably the most useful type in the Python programming language.
```

你会得到以下矩阵：

```
['List', 0, 0, 'the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
```

你可以使用列表推导式创建此矩阵：

```python
txt = 'List is arguably the most useful type in the Python
                                      programming language.'
import spacy
nlp = spacy.load('en')
doc = nlp(txt)
❶ head_lefts = [t.text if t in t.head.lefts else 0 for t in doc]
print(head_lefts)
```

在这里，你在列表推导式内的循环中遍历提交句子的单词，将那些中心词不在右侧的单词替换为零 ❶。

生成的列表如下所示：

```
['List', 0, 0, 'the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
```

你可能会注意到，列表中的元素比句子中的单词多一个。这是因为 spaCy 实际上将文本分解为标记，这些标记可以是单词或标点符号。列表中的最后一个 `0` 代表句子末尾的句号。

现在你需要一种方法来遍历此列表，以查找和提取名词短语。你需要创建一系列文本片段，每个片段从某个位置开始，一直持续到文本末尾。在以下代码片段中，你从开头逐个单词地移动到文本的其余部分，在每次迭代中生成一个中心词位置的矩阵：

```python
for w in doc:
  head_lefts = [t.text if t in t.head.lefts else 0 for t in ❶ doc[w.i:]]
  print(head_lefts)
```

你使用 `doc` 对象中的切片表示法来获取所需的片段 ❶。此机制允许你在 `for` 循环的每次迭代中将结果切片的最左位置向右移动一个单词。代码生成以下矩阵集：

```
['List', 0, 0, 'the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
[0, 0, 'the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
[0, 'the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
['the', 'most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
['most', 'useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
['useful', 0, 0, 'the', 'Python', 'programming', 0, 0]
[0, 0, 'the', 'Python', 'programming', 0, 0]
[0, 'the', 'Python', 'programming', 0, 0]
['the', 'Python', 'programming', 0, 0]
['Python', 'programming', 0, 0]
['programming', 0, 0]
[0, 0]
[0]
```



接下来，你必须分析每个片段，寻找第一个零。从开头到并包括该零的所有词语可能构成一个名词短语。以下是实现此功能的代码：

```
for w in doc:
  head_lefts = [t.text if t in t.head.lefts else 0 for t in doc[w.i:]]
❶ i0 = head_lefts.index(0)
  if i0 > 0:
  ❷ noun = [1 if t.pos_== 'NOUN' or t.pos_== 'PROPN' else 0 for t in
                   reversed(doc[w.i:w.i+i0 +1])]
    try:
    ❸ i1 = noun.index(1)+1
    except ValueError:
      pass
    print(head_lefts[:i0 +1])
  ❹ print(doc[w.i+i0 +1-i1])
```

你将 `i0` 设置为 `head_lefts.index(0)`，以找到片段中第一个零的索引 ❶。如果存在多个零元素，`head_lefts.index(0)` 会返回第一个元素的索引。然后，你检查 `i0 > 0` 以排除那些不以中心词左侧元素开头的片段。

接着，你使用另一个列表推导式来处理要发送到栈的名词短语元素。在这个第二个列表推导式中，你在每个可能构成名词短语的片段中寻找名词或专有名词。你以相反的顺序遍历片段，以便首先找到构成该短语、因此应该出现在片段末尾位置的名词或专有名词 ❷。当找到任何名词或专有名词时，你实际发送到列表的是 `1`，对于其他每个元素则发送 `0`。因此，列表中找到的第一个 `1` 表示片段中主要名词相对于片段末尾的位置 ❸。在计算代表名词短语的文本切片时，你需要用到它 ❹。

目前，你只需输出生成的片段以及其中找到的名词。你将看到以下输出：

```
['List', 0]
List
['the', 'most', 'useful', 0]
type
['most', 'useful', 0]
type
['useful', 0]
type
['the', 'Python', 'programming', 0]
language
['Python', 'programming', 0]
language
['programming', 0]
language
```

现在，你可以将新代码整合到上一节介绍的解决方案中。将所有内容组合在一起，你得到以下脚本：

```
txt = 'List is arguably the most useful type in the Python
                                      programming language.'
import spacy
nlp = spacy.load('en')
doc = nlp(txt)
stk = []
❶ for w in doc:
❷ head_lefts = [1 if t in t.head.lefts else 0 for t in doc[w.i:]]
  i0 = 0
  try: i0 = head_lefts.index(0)
  except ValueError: pass
  i1 = 0
  if i0 > 0:
    noun = [1 if t.pos_== 'NOUN' or t.pos_== 'PROPN' else 0 for t in 
                   reversed(doc[w.i:w.i+i0 +1])]
    try: i1 = noun.index(1)+1  
    except ValueError: pass
  if w.pos_ == 'NOUN' or w.pos_ == 'PROPN':
  ❸ stk.append(w.text)
  elif (i1 > 0):
  ❹ stk.append(w.text)
  elif stk:
    chunk = ''
    while stk:
    ❺ chunk = stk.pop() + ' ' + chunk
    print(chunk.strip())
```

你遍历提交句子中的每个词元 ❶，在每次迭代中生成一个 `head_lefts` 列表 ❷。回想一下，这个列表是一个矩阵，对于句子中那些句法中心词在其左侧的词语，矩阵中对应位置为零。这些矩阵用于识别名词短语。对于你识别出的每个短语，你将每个名词或专有名词发送到栈 ❸，同时也将属于该短语但不是名词的任何其他词语发送到栈 ❹。一旦到达短语末尾，你就从栈中提取词元，形成一个短语 ❺。

该脚本将产生以下输出：

```
List
the most useful type
the Python programming language
```

## 元组

与列表类似，*元组* 是一个对象的有序集合。然而，与列表不同的是，元组是不可变的。一旦创建了元组，就无法更改它。元组中的项目由逗号分隔，并且可以选择性地用括号括起来，如下所示：

```
('Ford', 'Mustang', 1964)
```

元组通常用于存储异构数据的集合；即不同类型的数据，例如汽车的品牌、型号和年份。正如这个例子所示，当你需要一个结构来保存现实世界对象的属性时，它们特别有用。

### 元组列表

将 Python 数据结构相互嵌套是很常见的。例如，你可以有一个列表，其中每个元素都是一个元组，这让你可以为列表中的每个元素分配多个属性。假设你想为本章前面创建的待办事项列表中的每个任务分配一个开始时间。列表中的每个项目本身将成为一个数据结构，由两个元素组成：任务的描述及其计划的开始时间。

要实现这样的结构，元组是一个理想的选择，因为它们旨在将异构数据收集到一个结构中。你的元组列表可能如下所示：

```
[('8:00','Pay bills'), ('8:30','Tidy up'), ('9:30','Walk the dog'),
 ('10:00','Go to the pharmacy'), ('10:30','Cook dinner')]
```

你可以从以下两个简单的列表构建这个元组列表：

```
task_list = ['Pay bills', 'Tidy up', 'Walk the dog', 'Go to the pharmacy', 'Cook dinner']
tm_list = ['8:00', '8:30', '9:30', '10:00', '10:30']
```

如你所见，第一个列表是原始的 `my_list`，第二个列表包含相应的开始时间。将它们组合成元组列表的最简单方法是使用列表推导式，如下所示：

```
sched_list = [(tm, task) for tm, task in zip(tm_list, task_list)]
```

在列表推导式中，你使用了 Python 的 `zip()` 函数，它同时遍历两个简单的列表，将相应的时间和任务组合成元组。

与列表一样，要访问元组中的项目，你需要在元组名称后跟上用方括号括起来的项目索引。但请注意，嵌套在列表中的元组没有被分配名称。要访问嵌套元组中的项目，你首先需要指定列表的名称，然后是元组在列表中的索引，最后是项目在元组中的索引。例如，要查看分配给待办事项列表中第二个任务的时间，你将使用以下语法：

```
print(sched_list[1][0])
```

这将生成以下输出：

```
8:30
```

### 不可变性

关于元组，需要记住的一件重要事情是它们是不可变的。也就是说，你不能修改它们。例如，如果你尝试更改其中一个任务的开始时间：

```
sched_list[1][0] = '9:00'
```

你将得到以下错误：

```
TypeError: 'tuple' object does not support item assignment
```

因为它们是不可变的，所以元组不适合保存需要定期更新的数据值。

## 字典

*字典* 是 Python 中另一种广泛使用的内置数据结构。字典是可变的、无序的 *键值对* 集合，其中每个 *键* 是一个唯一的名称，用于标识一个数据项，即 *值*。字典由花括号分隔。每个键与其值之间用冒号分隔，键值对之间用逗号分隔，如下所示：

```
{'Make': 'Ford', 'Model': 'Mustang', 'Year': 1964}
```

字典与元组一样，对于存储关于现实世界对象的异构数据很有用。正如这个例子所示，字典还有一个额外的好处，就是为每个数据项分配一个标签。

### 字典列表

与其他数据结构一样，字典可以嵌套在其他结构中。你的待办事项列表，当实现为字典列表时，可能如下所示：

```
dict_list = [
  {'time': '8:00', 'name': 'Pay bills'},
  {'time': '8:30', 'name': 'Tidy up'},
  {'time': '9:30', 'name': 'Walk the dog'},
  {'time': '10:00', 'name': 'Go to the pharmacy'},
  {'time': '10:30', 'name': 'Cook dinner'}
]
```

与元组不同，字典是可变的，这意味着你可以轻松地更改键值对中的值：

```
dict_list[1]['time'] = '9:00'
```



此示例还说明了如何访问字典中的值：与列表和元组不同，你使用的是键名而非数字索引。

### 使用 `setdefault()` 向字典添加数据

`setdefault()` 方法提供了一种向字典添加新数据的便捷方式。它接受一个键值对作为参数。如果指定的键已存在，该方法仅返回该键的当前值。如果键不存在，`setdefault()` 会插入该键并赋予指定的值。要查看示例，首先创建一个名为 `car` 的字典，其中车型为 `Jetta`：

```python
car = {
  "brand": "Volkswagen",
  "style": "Sedan",
  "model": "Jetta"
}
```

现在尝试使用 `setdefault()` 添加一个新的 `model` 键，其值为 `Passat`：

```python
print(car.setdefault("model", "Passat"))
```

这将产生以下输出，表明 `model` 键的值保持不变：

```
Jetta
```

但是，如果你指定一个新键，`setdefault()` 会插入该键值对并返回该值：

```python
print(car.setdefault("year", 2022))
```

输出将如下所示：

```
2022
```

如果你现在打印整个字典：

```python
print(car)
```

你会看到：

```
{
  "brand": "Volkswagen",
  "style": "Sedan",
  "model": "Jetta",
  "year": 2022
}
```

如你所见，`setdefault()` 方法免去了你手动检查要插入的键值对中的键是否已存在于字典中的麻烦。你可以安全地尝试向字典插入键值对，而无需担心覆盖已存在键的值。

既然你了解了 `setdefault()` 的工作原理，让我们来看一个实际例子。统计文本短语中每个单词出现的次数是自然语言处理中的常见任务。以下示例展示了如何借助字典，使用 `setdefault()` 方法完成此任务。这是你将处理的文本：

```python
txt = '''Python is one of the most promising programming languages today. Due to the simplicity of Python syntax, many researchers and scientists prefer Python over many other languages.'''
```

第一步是从文本中移除标点符号。没有这一步，`'languages'` 和 `'languages.'` 会被计为两个不同的单词。这里，你移除句号和逗号：

```python
txt = txt.replace('.', '').replace(',', '')
```

接下来，你将文本分割成单词，放入一个列表中：

```python
lst = txt.split()
print(lst)
```

生成的单词列表如下：

```
['Python', 'is', 'one', 'of', 'the', 'most', 'promising', 'programming',
 'languages', 'today', 'Due', 'to', 'the', 'simplicity', 'of', 'Python',
 'syntax', 'many', 'researchers', 'and', 'scientists', 'prefer', 'Python',
 'over', 'many', 'other', 'languages']
```

现在你可以统计列表中每个单词的出现次数。这可以使用字典和 `setdefault()` 方法实现，如下所示：

```python
dct = {}
for w in lst:
  c = dct.setdefault(w,0)
  dct[w] += 1
```

首先，你创建一个空字典。然后，你使用列表中的单词作为键，向其中添加键值对。`setdefault()` 方法将每个键的初始值设置为 `0`。然后，对于每个单词的首次出现，该值增加 1，得到计数 1。在该单词后续出现时，`setdefault()` 将保留之前的计数值不变，但计数值会通过 `+=` 运算符增加 1，从而产生准确的计数。

在输出字典之前，你可能想按出现次数对单词进行排序：

```python
dct_sorted = dict(sorted(dct.items(), key=lambda x: x[1], reverse=True))
print(dct_sorted)
```

使用字典的 `items()` 方法，你可以将此字典转换为元组列表，其中每个元组包含一个键及其值。因此，当你在 `sorted()` 函数的 `key` 参数的 `lambda` 中指定 `x[1]` 时，你是在根据元组中索引为 `1` 的项进行排序——即原始字典中的值（单词计数）。结果字典如下所示：

```
{'Python': 3, 'of': 2, 'the': 2, 'languages': 2, 'many': 2, 'is': 1, 'one': 1,
 'most': 1, 'promising': 1, 'programming': 1, 'today': 1, 'Due': 1, 'to': 1,
 'simplicity': 1, 'syntax': 1, 'researchers': 1, 'and': 1, 'scientists': 1,
 'prefer': 1, 'over': 1, 'other': 1}
```

### 将 JSON 加载到字典中

借助字典，你可以轻松地将 Python 数据结构转换为 JSON 字符串，反之亦然。以下是如何仅使用赋值运算符将表示 JSON 文档的字符串加载到字典中：

```python
d = { "PONumber"             : 2608,
      "ShippingInstructions" : {"name"   : "John Silver",
                                "Address": {  "street"  : "426 Light Street",
                                              "city"    : "South San Francisco",
                                              "state"   : "CA",
                                              "zipCode" : 99237,
                                              "country" : "United States of America" },
                                 "Phone" : [ { "type" : "Office", "number" : "809-123-9309" },
                                             { "type" : "Mobile", "number" : "417-123-4567" }
                                           ] 
                               } 
    }
```

你可能注意到，这个字典具有复杂的结构。`ShippingInstructions` 键的值本身就是一个字典，其中 `Address` 键的值是另一个字典，而 `Phone` 键的值是一个字典列表。

你可以使用 Python 的 `json` 模块，通过 `json.dump()` 方法将字典直接保存到 JSON 文件：

```python
import json
with open("po.json", "w") as outfile:
  json.dump(d, outfile)
```

类似地，你可以使用 `json.load()` 方法将 JSON 文件的内容直接加载到 Python 字典中：

```python
with open("po.json",) as fp:
    d = json.load(fp) 
```

结果，你将得到与本节开头所示相同的字典。我们将在第 4 章更详细地讨论文件操作。

## 集合

Python *集合*是唯一项的无序集合。集合中不允许有重复项。集合用花括号定义，其中包含用逗号分隔的项，如下所示：

```
{'London', 'New York', 'Paris'}
```

### 从序列中移除重复项

由于集合的成员必须是唯一的，因此当你需要从列表或元组中移除重复项时，集合非常有用。假设一家企业希望查看其客户列表。你可能通过从客户下的订单中提取客户姓名来获得这样的列表。由于一个客户可能下了多个订单，列表中可能会有重复的姓名。可以借助集合移除重复项，如下所示：

```python
lst = ['John Silver', 'Tim Jemison', 'John Silver', 'Maya Smith']
lst = list(set(lst))
print(lst)
```

你只需将原始列表转换为集合，然后再转换回列表。集合构造函数会自动删除重复项。更新后的列表如下所示：

```
['Maya Smith', 'Tim Jemison', 'John Silver']
```

这种方法的一个缺点是它不保留元素的初始顺序。这是因为集合是项的无序集合。实际上，如果你运行前面的代码两到三次，每次输出的顺序可能不同。

要执行相同的操作而不丢失初始顺序，请使用 Python 的 `sorted()` 函数，如下所示：

```python
lst = ['John Silver', 'Tim Jemison', 'John Silver', 'Maya Smith']
lst = list(sorted(set(lst), key=lst.index))
```

这会根据原始列表的索引对集合进行排序，从而保留顺序。更新后的列表如下：

```
['John Silver', 'Tim Jemison', 'Maya Smith']
```

### 执行常见集合操作



集合对象提供了用于对序列执行常见数学运算的方法，例如并集和交集。这些方法让你可以轻松地组合集合或提取多个集合共有的元素。

假设你需要根据照片内容将大量照片分类成组。为了自动化这个任务，你可能会从像 Clarifai API 这样的视觉识别工具开始，它会为每张照片生成一组描述性标签。然后，可以使用 `intersection()` 方法比较这些标签集合。该方法比较两个集合，并创建一个包含两个集合中所有共有元素的新集合。在这个特定情况下，两个集合共有的标签越多，两张图片在主题上就越相似。

为简单起见，以下示例仅使用两张照片。使用它们对应的描述性标签集合，你可以确定两张照片主题内容的重合程度：

```python
photo1_tags = {'coffee', 'breakfast', 'drink', 'table', 'tableware', 'cup', 'food'}
photo2_tags = {'food', 'dish', 'meat', 'meal', 'tableware', 'dinner', 'vegetable'}
intersection = photo1_tags.intersection(photo2_tags)
if len(intersection) >= 2:
  print("The photos contain similar objects.")
```

在这段代码中，你执行交集操作以找到两个集合共有的项目。如果两个集合共有的项目数量大于或等于两个，你就可以得出结论：这些照片具有相似的主题，因此可以将它们分组在一起。

## 总结

本章介绍了 Python 的四种内置数据结构：列表、元组、字典和集合。你看到了大量示例，展示了这些结构如何表示现实世界中的对象，并学习了它们如何组合成嵌套结构，包括元组列表、字典列表以及值为列表的字典。

本章还探讨了让你能够轻松构建功能性数据分析应用程序的特性。例如，你学习了如何使用列表推导式从现有列表创建新列表，以及如何使用 `setdefault()` 方法高效地访问和操作字典中的数据。通过示例，你看到了这些特性如何应用于文本处理和照片分析等常见挑战。

# 3 Python 数据科学库

![](img/chapterart.png)

Python 提供了强大的第三方库生态系统，你会发现它们对于数据分析和操作非常有用。本章将向你介绍三个更受欢迎的数据科学库：NumPy、pandas 和 scikit-learn。正如你将看到的，许多数据分析应用程序都广泛使用这些库，无论是显式地还是隐式地。

## NumPy

NumPy，即 Numeric Python 库，对于处理*数组*非常有用，数组是存储相同数据类型值的数据结构。许多其他执行数值计算的 Python 库都依赖于 NumPy。

NumPy 数组是相同类型元素的网格，是 NumPy 库的关键组件。NumPy 数组中的元素由一个非负整数元组索引。NumPy 数组类似于 Python 列表，但它们需要更少的内存，并且通常更快，因为它们使用了优化的、预编译的 C 代码。

NumPy 数组支持*逐元素操作*，这允许你使用紧凑且可读的代码对整个数组执行基本算术运算。逐元素操作是对两个相同维度的数组执行的操作，产生另一个相同维度的数组，其中每个元素 *i*, *j* 是对原始两个数组的元素 *i*, *j* 执行计算的结果。图 3-1 展示了对两个 NumPy 数组执行的逐元素操作。

![一个包含数字 0、1、2 和 3 的二乘二数组与一个包含数字 3、2、1 和 0 的二乘二数组相加。结果是一个包含数字 3、3、3 和 3 的二乘二数组。](img/f03001.png)

图 3-1：两个 NumPy 数组相加

如你所见，结果数组与原始两个数组具有相同的维度，每个新元素是原始数组中对应元素的和。

### 安装 NumPy

NumPy 是一个第三方库，这意味着它不是 Python 标准库的一部分。最简单的安装方法是使用以下命令：

```
$ pip install NumPy
```

Python 将 NumPy 视为一个模块，因此你需要在使用它之前将其导入到你的脚本中。

### 创建 NumPy 数组

你可以从一个或多个 Python 列表中的数据创建 NumPy 数组。假设你有一个公司每位员工的列表，其中包含该员工过去三个月的基本工资支付情况。你可以使用如下代码将所有工资信息放入一个数据结构中：

```python
❶ import numpy as np
❷ jeff_salary = [2700,3000,3000]
nick_salary = [2600,2800,2800]
tom_salary = [2300,2500,2500]
❸ base_salary = np.array([jeff_salary, nick_salary, tom_salary])
print(base_salary)
```

你首先导入 NumPy 库 ❶。然后你定义一组列表，其中每个列表包含一位员工过去三个月的基本工资数据 ❷。最后，你将这些列表组合成一个 NumPy 数组 ❸。该数组如下所示：

```
[[2700 3000 3000]
 [2600 2800 2800]
 [2300 2500 2500]]
```

这是一个二维数组。它有两个轴，由整数索引，从 0 开始。轴 0 垂直向下穿过数组的行，而轴 1 水平穿过列。

你可以按照相同的过程创建一个包含员工月度奖金的数组：

```python
jeff_bonus = [500,400,400]
nick_bonus = [600,300,400]
tom_bonus = [200,500,400]
bonus = np.array([jeff_bonus, nick_bonus, tom_bonus])
```

### 执行逐元素操作

对多个相同维度的 NumPy 数组执行逐元素操作很容易。例如，你可以将 `base_salary` 和 `bonus` 数组相加，以确定每月支付给每位员工的总金额：

```python
❶ salary_bonus = base_salary + bonus
print(type(salary_bonus))
print(salary_bonus)
```

如你所见，加法操作是一行代码 ❶。结果数据集也是一个 NumPy 数组，其中每个元素是 `base_salary` 和 `bonus` 数组中对应元素的和：

```
<class 'NumPy.ndarray'>
[[3200 3400 3400]
 [3200 3100 3200]
 [2500 3000 2900]]
```

### 使用 NumPy 统计函数

NumPy 的统计函数允许你分析数组的内容。例如，你可以找到整个数组的最大值或沿给定轴的最大值。

假设你想找到你在上一节创建的 `salary_bonus` 数组中的最大值。你可以使用 NumPy 数组的 `max()` 函数来完成：

```python
print(salary_bonus.max())
```

该函数返回数据集中任何员工在过去三个月内获得的最大金额：

```
3400
```

NumPy 还可以找到数组沿给定轴的最大值。如果你想确定过去三个月支付给每位员工的最大金额，你可以使用 NumPy 的 `amax()` 函数，如下所示：

```python
print(np.amax(salary_bonus, axis = 1))
```

通过指定 `axis = 1`，你指示 `amax()` 在 `salary_bonus` 数组中水平搜索列以找到最大值，从而对每一行应用该函数。这计算了过去三个月支付给每位员工的最大月度金额：

```
[3400 3200 3000]
```

类似地，你可以通过将 `axis` 参数更改为 `0` 来计算每月支付给任何员工的最大金额：

```python
print(np.amax(salary_bonus, axis = 0))
```

结果如下：

```
[3200 3400 3400]
```

## pandas



pandas 库是面向数据的 Python 应用程序的事实标准。（如果你好奇，这个名字在某种程度上源自 Python 数据分析库。）该库包含两种数据结构：一维的`Series`和二维的`DataFrame`。虽然`DataFrame`是 pandas 的主要数据结构，但`DataFrame`实际上是一系列`Series`对象的集合。因此，理解`Series`与`DataFrame`同样重要。

### pandas 安装

标准的 Python 发行版不包含 pandas 模块。你可以使用以下命令安装 pandas：

```
$ pip install pandas
```

`pip`命令还会解析该库的依赖项，隐式安装 NumPy、pytz 和 python-dateutil 包。

与 NumPy 一样，你需要在脚本中导入 pandas 模块才能使用它。

### pandas Series

pandas 的`Series`是一个带标签的一维数组。默认情况下，`Series`中的元素根据其位置用整数标记，就像 Python 列表一样。但是，你可以指定自定义标签。这些标签不必唯一，但必须是可哈希的类型，例如整数、浮点数、字符串或元组。

`Series`的元素可以是任何类型（整数、字符串、浮点数、Python 对象等），但如果所有元素类型相同，`Series`的工作效果最佳。最终，`Series`可能成为更大`DataFrame`中的一列，而你不太可能希望在同一列中存储不同类型的数据。

#### 创建 Series

有多种方法可以创建`Series`。在大多数情况下，你会向其提供某种一维数据集。以下是如何从 Python 列表创建`Series`：

```
❶ import pandas as pd
❷ data = ['Jeff Russell','Jane Boorman','Tom Heints']
❸ emps_names = pd.Series(data)
print(emps_names)
```

首先导入 pandas 库并将其别名为`pd` ❶。然后创建一个项目列表，用作`Series`的数据 ❷。最后，创建`Series`，将列表传递给`Series`构造函数方法 ❸。

这将给你一个带有默认数字索引的单个列表，从 0 开始：

```
0    Jeff Russell
1    Jane Boorman
2      Tom Heints
dtype: object
```

`dtype`属性表示给定`Series`底层数据的类型。默认情况下，pandas 使用数据类型`object`来存储字符串。

你可以按如下方式创建带有用户定义索引的`Series`：

```
data = ['Jeff Russell','Jane Boorman','Tom Heints']
emps_names = pd.Series(data,index=[9001,9002,9003])
print(emps_names)
```

这次`emps_names` `Series`对象中的数据显示如下：

```
9001    Jeff Russell
9002    Jane Boorman
9003      Tom Heints
dtype: object
```

#### 访问 Series 中的数据

要访问`Series`中的元素，请指定`Series`名称，后跟方括号内的元素索引，如下所示：

```
print(emps_names[9001])
```

这将输出与索引 9001 对应的元素：

```
Jeff Russell
```

或者，你可以使用`Series`对象的`loc`属性：

```
print(emps_names.loc[9001])
```

尽管你在此`Series`对象中使用了自定义索引，但你仍然可以通过位置（即使用基于整数位置的索引）通过`iloc`属性访问其元素。例如，这里你打印`Series`中的第一个元素：

```
print(emps_names.iloc[0])
```

你可以通过切片操作按索引访问多个元素，如第 2 章所述：

```
print(emps_names.loc[9001:9002])
```

这将产生以下输出：

```
9001    Jeff Russell
9002    Jane Boorman
```

请注意，使用`loc`进行切片包含右端点（在本例中为索引 9002），而通常 Python 切片语法不包含。

你也可以使用切片按位置而非索引定义元素范围。例如，前面的结果也可以通过以下代码生成：

```
print(emps_names.iloc[0:2])
```

或者简单地如下：

```
print(emps_names[0:2])
```

如你所见，与使用`loc`切片不同，使用`[]`或`iloc`切片的工作方式与常规 Python 切片相同：包含起始位置但不包含停止位置。因此，`[0:2]`排除了位置 2 的元素，只返回前两个元素。

#### 将 Series 组合成 DataFrame

多个`Series`可以组合形成一个`DataFrame`。让我们尝试通过创建另一个`Series`并将其与`emps_names` `Series`组合来实现这一点：

```
data = ['jeff.russell','jane.boorman','tom.heints']
❶ emps_emails = pd.Series(data,index=[9001,9002,9003], name = 'emails')
❷ emps_names.name = 'names'
❸ df = pd.concat([emps_names,emps_emails], axis=1)
print(df)
```

要创建新的`Series`，你需要调用`Series()`构造函数 ❶，传递以下参数：要转换为`Series`的列表、`Series`的索引以及`Series`的名称。

在将`Series`连接成`DataFrame`之前，你需要为它们命名，因为它们的名称将成为相应`DataFrame`列的名称。由于你在之前创建`emps_names` `Series`时没有为其命名，因此你在此处通过将其`name`属性设置为`'names'`来为其命名 ❷。之后，你可以将其与`emps_emails` `Series`连接 ❸。你指定`axis=1`以沿列进行连接。

生成的`DataFrame`如下所示：

```
 names        emails
9001  Jeff Russell  jeff.russell
9002  Jane Boorman  jane.boorman
9003    Tom Heints    tom.heints
```

### pandas DataFrames

pandas 的`DataFrame`是一个二维带标签的数据结构，其列可以是不同类型。`DataFrame`可以被视为`Series`对象的类字典容器，其中字典中的每个键是列标签，每个值是一个`Series`。

如果你熟悉关系数据库，你会注意到 pandas 的`DataFrame`类似于常规的 SQL 表。图 3-2 展示了一个 pandas `DataFrame`的示例。

![一个包含股票市场数据行的 DataFrame。最左侧的列，行号从 0 到 4，被高亮显示为索引。](img/f03002.png)

图 3-2：一个 pandas DataFrame 示例

请注意，`DataFrame`包含一个索引列。与`Series`一样，pandas 默认对`DataFrame`使用从零开始的数字索引。但是，你可以用一个或多个现有列替换默认索引。图 3-3 显示了相同的`DataFrame`，但将`Date`列设置为索引。

![与上图相同的 DataFrame，但行号被替换，Date 列被高亮显示为索引。](img/f03003.png)

图 3-3：使用列作为索引的 pandas DataFrame

在这个特定示例中，索引是`date`类型的列。实际上，pandas 允许你拥有任何类型的`DataFrame`索引。最常用的索引类型是整数和字符串。但是，你不仅限于使用简单类型。你可以定义序列类型的索引，例如`List`或`Tuple`，甚至使用 Python 中没有内置的对象类型；这可以是第三方类型，甚至是你自己的对象类型。

#### 创建 pandas DataFrame

你已经了解了如何通过组合多个`Series`对象来创建 pandas `DataFrame`。你也可以通过使用 pandas 库的*reader*方法从数据库、CSV 文件、API 请求或其他外部源加载数据来创建`DataFrame`。读取器允许你将不同类型的数据（如 JSON 和 Excel）读取到`DataFrame`中。

考虑图 3-2 中显示的`DataFrame`。它可能是通过 yfinance 库向 Yahoo Finance API 发出请求的结果创建的。要自己创建`DataFrame`，首先使用`pip`安装 yfinance，如下所示：

```
$ pip install yfinance
```

然后请求股票数据，如下所示：



```
import yfinance as yf
❶ tkr = yf.Ticker('TSLA')
❷ hist = tkr.history(period="5d")
❸ hist = hist.drop("Dividends", axis = 1)
hist = hist.drop("Stock Splits", axis = 1)
❹ hist = hist.reset_index()
```

在此脚本中，你向 API 发送请求以获取给定股票代码❶的股价数据，并使用 yfinance 的`history()`方法指定你想要五天期间的数据❷。生成的数据存储在变量`hist`中，已经是 pandas DataFrame 的形式。你无需显式创建 DataFrame；yfinance 会在后台为你完成此操作。获得 DataFrame 后，你移除其部分列❸并切换到数字索引❹，从而得到图 3-2 所示的结构。

要将索引设置为 Date 列，如图 3-3 所示，你需要执行以下代码行：

```
hist = hist.set_index('Date')
```

现在让我们尝试将 JSON 文档转换为 pandas 对象。此处使用的示例数据集包含三名员工的月薪数据，这些员工通过`Empno`列中的 ID 进行标识：

```
import json
import pandas as pd
data = [
 {"Empno":9001,"Salary":3000},
 {"Empno":9002,"Salary":2800},
 {"Empno":9003,"Salary":2500}
]
❶ json_data = json.dumps(data)
❷ salary = pd.read_json(json_data)
❸ salary = salary.set_index('Empno')
print(salary)
```

你使用 pandas 的`read_json()`读取器方法将 JSON 字符串传递到 DataFrame 中❷。为简单起见，此示例使用通过`json.dumps()`从列表转换而来的 JSON 字符串❶。或者，你也可以将一个`path`对象传递给读取器，该对象指向一个 JSON 文件或一个发布 JSON 格式数据的 HTTP API 的 URL。最后，你将`Empno`列设置为 DataFrame 索引❸，从而替换默认的数字索引。

生成的 DataFrame 将如下所示：

```
 Salary
Empno        
9001     3000
9002     2800
9003     2500
```

另一个常见做法是从上一章介绍的标准 Python 数据结构创建 pandas DataFrame。例如，以下是如何从列表的列表创建 DataFrame：

```
import pandas as pd
❶ data = [['9001','Jeff Russell', 'sales'],
        ['9002','Jane Boorman', 'sales'],
        ['9003','Tom Heints', 'sales']]
❷ emps = pd.DataFrame(data, columns = ['Empno', 'Name', 'Job'])
❸ column_types = {'Empno': int, 'Name': str, 'Job': str}
emps = emps.astype(column_types)
❹ emps = emps.set_index('Empno')
print(emps)
```

首先，你用要发送到 DataFrame 的数据初始化一个列表的列表❶。每个嵌套列表将成为 DataFrame 中的一行。然后你显式创建 DataFrame，定义要使用的列❷。接下来，你使用一个字典`column_types`来更改默认设置的列数据类型❸。此步骤是可选的，但如果你计划将 DataFrame 与另一个 DataFrame 连接，则可能至关重要。这是因为你只能在相同数据类型的列上连接两个 DataFrame。最后，你将`Empno`列设置为 DataFrame 索引❹。生成的 DataFrame 将如下所示：

```
 Name       Job
Empno                        
9001   Jeff Russell     sales
9002   Jane Boorman     sales
9003     Tom Heints     sales
```

请注意，`emps`和`salary` DataFrame 都使用`Empno`作为索引列来唯一标识每一行。在这两种情况下，你都将此列设置为 DataFrame 索引，以简化将两个 DataFrame 合并为一个的过程，我们将在下一节中讨论这一点。

#### 合并 DataFrame

pandas 允许你将 DataFrame 合并（或连接）在一起，就像你可以在关系数据库中连接不同的表一样。这使你可以将数据汇集在一起进行分析。DataFrame 通过两种方法支持数据库风格的连接操作：`merge()`和`join()`。尽管这些方法有一些不同的参数，但你可以或多或少地互换使用它们。

首先，让我们连接上一节中定义的`emps`和`salary` DataFrame。这是一个*一对一连接*的示例，因为一个 DataFrame 中的一行与另一个 DataFrame 中的一行相关联。图 3-4 说明了这是如何工作的。

![来自 emps DataFrame 的一行与来自 salary DataFrame 的一行组合，形成 emps_salary DataFrame 中的一行。一个钥匙图标显示了 emps 和 salary 之间共享的列。](img/f03004-r.png)

图 3-4：连接具有一对一关系的两个 DataFrame

这里我们看到来自`emps` DataFrame 的一个条目和来自`salary` DataFrame 的一个条目。这些条目共享相同的索引值`9001`，因此它们可以连接成新的`emps_salary` DataFrame 中的单个条目。在关系数据库术语中，表之间关联的列称为*键列*。尽管 pandas 使用*索引*一词来表示此类列，但图 3-4 使用钥匙图标进行视觉关联。

借助`join()`方法，实现非常直接：

```
emps_salary = emps.join(salary)
print(emps_salary)
```

`join()`方法旨在轻松地基于其索引连接 DataFrame。在这个特定示例中，你甚至不需要提供任何额外参数来连接这两个 DataFrame；基于索引进行连接是默认行为。

生成的数据集如下所示：

```
 Name       Job  Salary
Empno                                
9001   Jeff Russell     sales    3000
9002   Jane Boorman     sales    2800
9003     Tom Heints     sales    2500
```

在实践中，你可能需要连接两个 DataFrame，即使其中一个 DataFrame 中的行在另一个 DataFrame 中没有匹配项。假设`emps` DataFrame 中还有一行，并且在`salary` DataFrame 中没有对应的行：

```
new_emp = pd.Series({'Name': 'John Hardy', 'Job': 'sales'}, name = 9004)
emps = emps.append(new_emp)
print(emps)
```

这里你创建一个 pandas Series 对象，然后使用`append()`方法将其添加到`emps` DataFrame 中。这是向 DataFrame 添加新行的常用方法。

更新后的`emps` DataFrame 将如下所示：

```
 Name       Job
Empno                        
9001   Jeff Russell     sales
9002   Jane Boorman     sales
9003     Tom Heints     sales
9004     John Hardy     sales
```

如果你现在再次应用连接操作：

```
emps_salary = emps.join(salary)
print(emps_salary)
```

结果是以下 DataFrame：

```
 Name       Job  Salary
Empno                                
9001   Jeff Russell     sales  3000.0
9002   Jane Boorman     sales  2800.0
9003     Tom Heints     sales  2500.0
9004     John Hardy     sales     NaN
```

请注意，添加到`emps` DataFrame 中的行出现在结果数据集中，即使它在`salary` DataFrame 中没有相关行。最后一行 Salary 字段中的`NaN`条目表示薪资值缺失。在某些情况下，你可能希望允许这样的不完整行，但在其他情况下，你可能希望排除在另一个 DataFrame 中没有相关行的行。

默认情况下，`join()`方法使用调用 DataFrame 的索引作为结果连接 DataFrame 的索引，从而执行*左连接*。在此示例中，调用 DataFrame 是`emps`。它被视为连接操作中的左侧 DataFrame，因此其所有行都包含在结果数据集中。你可以通过将`how`参数传递给`join()`方法来更改此默认行为。此参数接受以下值：

1.  `left` 使用调用 DataFrame 的索引（或如果指定了`on`参数则使用另一列），返回调用（左）DataFrame 的所有行以及另一个（右）DataFrame 的匹配行

2.  `right` 使用另一个（右）DataFrame 的索引，返回该 DataFrame 的所有行以及调用（左）DataFrame 的匹配行



3.  `outer` 形成调用 DataFrame 的索引（或如果指定了 `on` 参数则为另一列）与另一个 DataFrame 索引的组合，返回两个 DataFrame 的所有行。

4.  `inner` 形成调用 DataFrame 的索引（或如果指定了 `on` 参数则为另一列）与另一个 DataFrame 索引的交集，仅返回索引在两个 DataFrame 中都出现的行。

图 3-5 说明了每种连接类型。

![一张图表展示了左连接、右连接、内连接和外连接如何处理在另一个 DataFrame 中没有匹配的行。](img/f03005.png)

图 3-5：不同连接类型的结果

如果你希望结果 DataFrame 仅包含 `emps` 中那些在 `salary` DataFrame 中有相关行的行，请将 `join()` 的 `how` 参数设置为 `inner`：

```
emps_salary = emps.join(salary, how = 'inner')
print(emps_salary)
```

结果 DataFrame 如下所示：

```
 Name       Job  Salary
Empno                                
9001   Jeff Russell     sales    3000
9002   Jane Boorman     sales    2800
9003     Tom Heints     sales    2500
```

获得此结果的另一种方法是将 `right` 作为 `how` 参数传入。在这种情况下，`join()` 返回 `salary` DataFrame 的所有行，并将 `emps` DataFrame 中匹配行的字段附加到它们上。然而，重要的是要认识到，在许多其他情况下，右连接并不等于内连接。例如，如果你向 `salary` DataFrame 添加一行在 `emps` DataFrame 中没有匹配的行，右连接将包含此行以及在 `emps` 中有匹配的行。

#### 一对多连接

在*一对多连接*中，一个 DataFrame 中的一行可以与另一个 DataFrame 中的多行匹配。考虑 `emps` DataFrame 中的每个销售人员都处理了多个订单的情况。这可能在 `orders` DataFrame 中反映如下：

```
import pandas as pd
data = [[2608, 9001,35], [2617, 9001,35], [2620, 9001,139],
        [2621, 9002,95], [2626, 9002,218]]
orders = pd.DataFrame(data, columns = ['Pono', 'Empno', 'Total'])
print(orders)
```

`orders` DataFrame 将如下所示：

```
 Pono  Empno  Total
0  2608   9001     35
1  2617   9001     35
2  2620   9001    139
3  2621   9002     95
4  2626   9002    218
```

现在你有了一个订单 DataFrame，可以将其与之前定义的员工 DataFrame 组合。这是一个一对多连接，因为 `emps` DataFrame 中的一个员工可以与 `orders` DataFrame 中的多行相关联：

```
emps_orders = emps.merge(orders, how='inner', left_on='Empno',
                         right_on='Empno').set_index('Pono')
print(emps_orders)
```

在此代码中，你使用 `merge()` 方法定义一对多连接，组合来自 `emps` 和 `orders` DataFrame 的数据。`merge()` 方法允许你指定两个 DataFrame 中要连接的列，使用 `left_on` 指定调用 DataFrame 中的列，使用 `right_on` 指定另一个 DataFrame 中的列。使用 `join()` 时，你只能指定调用 DataFrame 中要连接的列。对于另一个 DataFrame，`join()` 使用索引列。

在此示例中，你使用内连接类型仅包含两个 DataFrame 中的相关行。结果数据集如下所示：

```
 Empno          Name       Job  Total
Pono                                      
2608   9001  Jeff Russell     sales     35
2617   9001  Jeff Russell     sales     35
2620   9001  Jeff Russell     sales    139
2621   9002  Jane Boorman     sales     95
2626   9002  Jane Boorman     sales    218
```

图 3-6 说明了这种一对多连接的工作原理。

![emps DataFrame 中的一行与 orders DataFrame 中的三行组合，形成 emps_orders DataFrame 中的三行。一个钥匙图标显示了 emps 和 orders 之间共享的列。](img/f03006.png)

图 3-6：连接两个具有一对多关系的 DataFrame

如你所见，图中的一对多连接为连接中*多*侧数据集的每一行包含一行。由于你使用的是内连接类型，因此不会包含其他行。然而，在左连接或外连接的情况下，连接还将包含连接中*一*侧数据集中在*多*侧没有匹配的行。

除了一对多和一对一连接，还有*多对多连接*。作为这种关系的一个例子，考虑两个数据集：一个列出书籍，另一个列出作者。作者数据集中的每条记录都可以链接到书籍数据集中的一个或多个记录，书籍数据集中的每条记录也可以链接到一个或多个作者记录。我们将在第 7 章更详细地讨论这种类型的关系，该章涵盖连接、合并和连接数据集。

#### 使用 groupby() 聚合数据

pandas 的 `groupby()` 函数允许你对 DataFrame 的多行数据进行聚合。例如，它可以计算某一列的总和或获取某一列值子集的平均值。

假设你需要计算之前创建的 `orders` DataFrame 中每个员工处理的订单的平均总额。你可以按如下方式使用 `groupby()` 函数：

```
print(orders.groupby(['Empno'])['Total'].mean())
```

`groupby()` 返回一个 GroupBy 对象，该对象支持多个聚合函数。在这个特定示例中，你使用 `mean()` 计算与某个员工相关联的订单组的平均总额。为此，你按 `Empno` 列对 `orders` DataFrame 中的行进行分组，然后对 `Total` 列应用 `mean()` 操作。生成的数据集是一个 Series 对象：

```
Empno
9001     69.666667
9002    156.500000
Name: Total, dtype: float64
```

现在假设你想对组内订单的总额求和。这就是 GroupBy 对象的 `sum()` 函数派上用场的地方：

```
print(orders.groupby(['Empno'])['Total'].sum())
```

生成的 Series 对象中的数据将如下所示：

```
Empno
9001    209
9002    313
Name: Total, dtype: int64
```

## scikit-learn

scikit-learn 是一个为机器学习应用设计的 Python 包。与 NumPy 和 pandas 一起，它是 Python 数据科学生态系统的另一个核心组件。scikit-learn 提供了高效、易于使用的工具，可应用于常见的机器学习问题，包括探索性和预测性数据分析。我们将在本书末尾更深入地探讨机器学习。目前，本节提供了 Python 如何应用于机器学习领域的初步体验，特别是用于预测性数据分析。

预测性数据分析是机器学习的一个领域，依赖于分类和回归算法。分类和回归都使用过去的数据来预测新数据，但分类将数据划分为离散类别，而回归可以输出连续范围的数值。在本节中，我们将看一个使用 scikit-learn 实现的分类示例。我们将构建一个预测模型，该模型可以分析客户产品评论并将其分为两类：正面评论和负面评论。该模型将从已分类的样本中学习如何预测其他样本的类别。一旦我们训练好模型，我们将向其展示一些新的评论，以将其分类为正面或负面。

### 安装 scikit-learn

与 NumPy 和 pandas 一样，scikit-learn 是一个第三方 Python 库。你可以按如下方式安装它：

```
$ pip install sklearn
```

scikit-learn 包有许多子模块，每个子模块都有其特定的功能。因此，通常只导入特定任务所需的子模块（例如 `sklearn.model_selection`），而不是整个模块。



### 获取样本数据集

为了确保准确性，预测模型应在大量标注样本上进行训练。因此，构建能够分类产品评论的模型的第一步，是获取一组已标注为正面或负面的评论。这样可以省去自行收集评论并手动标注的麻烦。

标注数据集有多个在线来源。其中最佳来源之一是加州大学欧文分校的机器学习库，网址为 [`archive.ics.uci.edu/ml/index.php`](https://archive.ics.uci.edu/ml/index.php)。使用“customer product reviews”（客户产品评论）作为关键词搜索该库，您将找到指向“情感标注句子数据集”的链接（或者，您也可以直接将浏览器指向 [`archive.ics.uci.edu/ml/datasets/Sentiment+Labelled+Sentences`](https://archive.ics.uci.edu/ml/datasets/Sentiment+Labelled+Sentences)）。从该数据集的网页下载并解压 `sentiment labelled sentences.zip` 文件。

该 `.zip` 文件包含来自 IMDb、Amazon 和 Yelp 的评论，分布在三个不同的 `.txt` 文件中。评论标注了正面或负面情感（分别对应 `1` 或 `0`）；每个来源包含 500 条正面评论和 500 条负面评论，整个数据集共有 3,000 条标注评论。为简化起见，我们将仅使用来自 Amazon 的实例。这些实例可以在 `amazon_cells_labelled.txt` 文件中找到。

### 将样本数据集加载到 pandas DataFrame 中

为了简化后续计算，您需要将文本文件中的评论加载到更易于管理的数据结构中。您可以按照以下方式将 `amazon_cells_labelled.txt` 中的数据读入 pandas DataFrame：

```python
import pandas as pd
df = pd.read_csv('/usr/Downloads/sentiment labelled sentences/amazon_cells_labelled.txt',
                 names=[❶ 'review', ❷ 'sentiment'], ❸ sep='\t')
```

这里，您使用 pandas 的 `read_csv()` 读取器方法将数据加载到 DataFrame 中。您指定了两列：第一列用于存放评论 ❶，第二列用于存放相应的情感分数 ❷。由于原始文件中评论与其对应的情感分数之间用制表符分隔，因此您指定 `\t` 作为分隔符 ❸。

### 将样本数据集拆分为训练集和测试集

导入数据集后，下一步是将其拆分为两部分：一部分用于训练预测模型，另一部分用于测试其准确性。scikit-learn 让您只需几行代码即可完成此操作：

```python
from sklearn.model_selection import train_test_split
reviews = df['review'].values
sentiments = df['sentiment'].values
reviews_train, reviews_test, sentiment_train, sentiment_test = train_test_split(reviews,
                                         sentiments, ❶ test_size=0.2, ❷ random_state=500)
```

您使用 `sklearn.model_selection` 模块中的 `train_test_split()` 函数来拆分数据集。评论及其对应的情感（情感分数）作为 NumPy 数组传递给该函数，这些数组是通过从 DataFrame 中提取的相应 Series 对象的 `values` 属性获得的。您传递 `test_size` 参数 ❶ 来控制数据集的拆分方式。值 `0.2` 表示 20% 的评论将被随机分配到测试集。因此，您遵循 80/20 的模式；剩余的 80% 评论将构成训练集。`random_state` 参数 ❷ 初始化了随机拆分数据所需的内部随机数生成器。

### 将文本转换为数值特征向量

为了训练和测试模型，您需要一种将文本数据数值化的方法。这就是 *词袋 (BoW)* 模型的用武之地。该模型将文本表示为其单词的集合（袋），以生成关于文本的数值数据。从 BoW 模型生成的最典型的数值特征是词频，即每个单词在文本中出现的次数。这个简单的例子展示了 BoW 模型如何基于词频将文本转换为数值特征向量：

```
Text: I know it. You know it too.
BoW: {"I":1,"know":2,"it":2,"You":1,"too":1}
Vector: [1,2,2,1,1]
```

您可以使用 scikit-learn 的 `CountVectorizer()` 函数为文本数据创建 BoW 矩阵。`CountVectorizer()` 将文本数据转换为数值特征向量（表示某个对象的数值特征的 *n* 维向量），并使用默认分词器或自定义分词器执行分词（将文本拆分为单个单词和标点符号）。自定义分词器可以使用上一章介绍的 spaCy 等自然语言处理工具来实现。在本例中，为简单起见，我们将使用默认选项。

以下是将评论转换为特征向量的方法：

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer()
vectorizer.fit(reviews)
X_train = vectorizer.transform(reviews_train)
X_test = vectorizer.transform(reviews_test)
```

首先，您创建一个 `vectorizer` 对象。然后，您应用向量化器的 `fit()` 方法来构建在 `reviews` 数据集中找到的标记词汇表，该数据集包含来自训练集和测试集的所有评论。之后，您使用 `vectorizer` 对象的 `transform()` 方法将训练集和测试集中的文本数据转换为数值特征向量。

### 训练和评估模型

现在您已经拥有了数值向量形式的训练集和测试集，可以开始训练和测试模型了。您将首先训练 scikit-learn 的 `LogisticRegression()` 分类器来预测评论的情感。*逻辑回归* 是一种基础但流行的解决分类问题的算法。

这里，您创建一个 `LogisticRegression()` 分类器，然后使用其 `fit()` 方法根据给定的训练数据训练模型：

```python
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
classifier.fit(X_train, sentiment_train)
```

现在您必须评估模型在新数据上进行预测的准确性。为此，您需要一组标注数据，这就是为什么通常将标注数据集拆分为训练集和测试集，正如您之前所做的那样。这里，您使用测试集评估模型：

```python
accuracy = classifier.score(X_test, sentiment_test)
print("Accuracy:", accuracy)
```

准确率通常显示如下：

```
Accuracy: 0.81
```

这意味着模型的准确率为 81%。如果您尝试调整 `train_test_split()` 函数中的 `random_state` 参数，可能会得到略有不同的值，因为训练集和测试集的实例是从原始集中随机选择的。

### 对新数据进行预测

现在您已经训练并测试了模型，它可以分析新的、未标注的数据了。这将让您更全面地了解模型的工作效果。尝试向模型输入一些新的样本评论：

```python
new_reviews = ['Old version of python useless', 'Very good effort, but not
               five stars', 'Clear and concise']
X_new = vectorizer.transform(new_reviews)
print(classifier.predict(X_new))
```

您首先创建一个新评论列表，然后将这些新文本转换为数值特征向量。最后，您预测新样本的类别情感。情感以列表形式返回：

```
[0, 1, 1]
```

请记住，`0` 表示负面评论，`1` 表示正面评论。如您所见，模型对这些样本评论的处理是正确的，显示第一条是负面评论，另外两条是正面评论。

## 总结



本章向您介绍了一些在数据科学应用中最为流行的第三方 Python 库。我们首先探索了 NumPy 库及其多维数组对象，接着研究了 pandas 库及其 Series 和 DataFrame 数据结构。您学会了如何从内置的 Python 结构（如列表）以及存储在标准格式（如 JSON）中的数据源创建 NumPy 数组、pandas Series 和 pandas DataFrame 对象。您还了解了如何访问和操作这些对象中的数据。最后，您使用了流行的机器学习 Python 库 scikit-learn 来构建一个用于分类的预测模型。

# 4 从文件和 API 获取数据

![](img/chapterart.png)

获取数据并将其导入脚本是数据分析的第一步。本章介绍了几种将数据从文件和其他来源导入 Python 应用程序的方法，以及将数据导出到文件的方法。您将了解如何访问不同类型文件的内容，包括存储在本地机器上的文件和通过 HTTP 请求远程访问的文件。您还将学习如何通过向可通过 URL 访问的 API 发送请求来获取数据。最后，您将学习如何将不同类型的数据加载到 pandas DataFrame 中。

## 使用 Python 的`open()`函数导入数据

Python 内置的`open()`函数可以打开任何类型的文件，以便在脚本中进行处理。该函数返回一个`file`对象，该对象附带允许您访问和操作文件中内容的方法。但是，如果文件包含特定格式的数据，如 CSV、JSON 或 HTML，您还需要导入相应的库来访问和操作数据。处理纯文本文件不需要特殊的库；您可以简单地依赖`open()`返回的`file`对象的方法。

### 文本文件

文本文件（*.txt*）可能是您会遇到的最常见的文件类型。对 Python 来说，文本文件是字符串对象的序列。每个字符串对象是文本文件的一行——即以非显示的换行符（`\n`）或硬回车结尾的字符序列。

Python 有内置函数来处理文本文件，允许您对它们执行读取、写入和追加操作。在本节中，我们将重点介绍如何从文本文件中读取数据。首先，在文本编辑器中键入以下段落，并将其保存为*excerpt.txt*。请务必在第一段末尾按两次 ENTER 键，以在段落之间创建空行（但不要按 ENTER 键来断行长行）：

```
Today, robots can talk to humans using natural language, and they’re getting smarter. Even so, very few people understand how these robots work or how they might use these technologies in their own projects.

Natural language processing (NLP) – a branch of artificial intelligence that helps machines understand and respond to human language – is the key technology that lies at the heart of any digital assistant product.
```

对人类来说，这个段落由两个段落组成，总共包含三个句子。然而，对 Python 来说，这个段落包含两个非空行和它们之间的一个空行。以下是将文件的全部内容读入 Python 脚本并打印出来的方法：

```
❶ path = "/path/to/excerpt.txt"
with open(❷ path, ❸ "r") as ❹ f:
❺ content = f.read()
print(content)
```

首先，您指定文件的路径❶。您需要根据文件保存的位置，将`/path/to/excerpt.txt`替换为您自己的文件路径。您将路径作为第一个参数传递给`open()`函数❷。第二个参数控制文件的使用方式。该参数默认为以文本模式读取，这意味着文件的内容将被打开以供读取（而非编辑），并被视为字符串。您显式地指定了`"r"`表示*读取*❸，但这并非严格必要。（传递`"rt"`将显式指定文本模式并指定读取。）`open()`函数返回指定模式下的文件对象❹。然后，您使用`file`对象的`read()`方法读取文件的全部内容❺。

在`open()`中使用`with`关键字可确保即使发生异常，`file`对象在您使用完毕后也能正确关闭。否则，您需要调用`f.close()`来关闭文件对象并释放其消耗的系统资源。

以下代码片段逐行读取相同的`/path/to/excerpt.txt`文件内容，仅打印非空行：

```
path = "/path/to/excerpt.txt"
with open(path,"r") as f:
❶ for i, line in enumerate(f):
  ❷ if line.strip():
      print(f"Line {i}: ", line.strip())
```

在此示例中，您使用`enumerate()`函数为每一行添加行号❶。然后，您使用`strip()`方法过滤掉空行❷，该方法移除每行字符串对象开头和结尾的任何空白字符。文本文件的空白第二行仅包含一个字符，即换行符，`strip()`会将其移除。因此，第二行变成一个空字符串，`if`语句将评估其为假并跳过。输出如下所示。如您所见，没有`Line 1`：

```
Line 0:  Today, robots can talk to humans using natural language, and they're getting smarter. Even so, very few people understand how these robots work or how they might use these technologies in their own projects.
Line 2:  Natural language processing (NLP) - a branch of artificial intelligence that helps machines understand and respond to human language - is the key technology that lies at the heart of any digital assistant product.
```

与其打印这些行，您可以通过使用列表推导式将它们发送到一个列表中：

```
path = "/path/to/excerpt.txt"
with open(path,"r") as f:
  lst = [line.strip() for line in f if line.strip()]
```

每个非空行将成为列表中的一个单独项。

### 表格数据文件

*表格*数据文件是一种将数据组织成行的文件。每行通常包含关于某人或某物的信息，如下所示：

```
Jeff Russell, jeff.russell, sales
Jane Boorman, jane.boorman, sales
```

这是一个*平面文件*的示例，平面文件是最常见的表格数据文件类型。其名称源于其结构：平面文件包含简单结构（扁平）的记录，这意味着记录不包含嵌套结构或子记录。通常，平面文件是 CSV 或制表符分隔值（TSV）格式的纯文本文件，每行包含一条记录。在*.csv*文件中，记录中的值用逗号分隔，而*.tsv*文件使用制表符作为分隔符。这两种格式都被广泛支持，通常用于在不同应用程序之间交换表格数据。

以下是 CSV 格式数据的示例，其中第一行包含描述其下方各行内容的标题。标题描述用作后续行数据的*键*。将此数据复制到文本编辑器中并保存为*cars.csv*：

```
Year,Make,Model,Price
1997,Ford,E350,3200.00
1999,Chevy,Venture,4800.00
1996,Jeep,Grand Cherokee,4900.00
```

Python 的`open()`函数可以以文本模式打开*.csv*文件。然后，您可以使用`csv`模块中的读取器函数将数据加载到 Python 对象中，如下所示：

```
import csv
path = "/path/to/cars.csv"
with open(path, "r") as ❶ csv_file:
  csv_reader = ❷ csv.DictReader(csv_file)
  cars = []
  for row in csv_reader:
  ❸ cars.append(dict(row))
print(cars)
```

`open()`函数返回一个`file`对象❶，您将其传递给`csv`模块的读取器。在这种情况下，您使用`DictReader()`❷，它使用第一行中的相应标题作为键，将每行中的数据映射到一个字典。您将这些字典追加到一个列表中❸。生成的字典列表如下所示：



```
[
 {'Year': '1997', 'Make': 'Ford', 'Model': 'E350', 'Price': '3200.00'},
 {'Year': '1999', 'Make': 'Chevy', 'Model': 'Venture', 'Price': '4800.00'},
 {'Year': '1996', 'Make': 'Jeep', 'Model': 'Grand Cherokee', 'Price': '4900.00'}
]
```

或者，你也可以使用 `csv` 模块的 `reader()` 方法将 `*.csv` 文件转换为一个列表的列表，其中每个内部列表代表一行，包括标题行：

```python
import csv
path = "cars.csv"
with open(path, "r") as csv_file:
  csv_reader = csv.reader(csvfile)
  cars = []
  for row in csv_reader:
    cars.append(row)
print(cars)
```

输出如下：

```
[
  ['Year', 'Make', 'Model', 'Price']
  ['1997', 'Ford', 'E350', '3200.00']
  ['1999', 'Chevy', 'Venture', '4800.00']
  ['1996', 'Jeep', 'Grand Cherokee', '4900.00']
]
```

`csv.DictReader()` 和 `csv.reader()` 方法都有一个可选的 `delimiter` 参数，允许你指定表格数据文件中分隔字段的字符。该参数默认为逗号，这对于 `*.csv` 文件来说是完美的。然而，通过将参数设置为 `delimiter = "\t"`，你可以改为读取 `*.tsv` 文件的制表符分隔数据。

### 二进制文件

文本文件并非你可能需要处理的唯一文件类型。还有可执行文件（`*.exe*`）和图像文件（`*.jpeg*`、`*.bmp*` 等），它们包含二进制格式的数据，表示为字节序列。由于这些字节通常旨在被解释为文本字符以外的内容，因此你无法在文本模式下打开二进制文件来访问和操作其内容。相反，你必须使用 `open()` 函数的二进制模式。

以下示例展示了如何以二进制模式打开图像文件。尝试在文本模式下执行此操作将导致错误。你可以使用计算机上的任何 `*.jpg` 文件运行此代码：

```python
image = "/path/to/file.jpg"
with open(image, ❶ "rb") as image_file:
  content = ❷ image_file.read()
❸ print(len(content))
```

你通过传入 `"rb"` 作为第二个参数 ❶，指示 `open()` 函数以二进制模式打开文件以供读取。检索到的对象，与在文本模式下检索到的对象一样，具有 `read()` 方法来获取文件内容 ❷。在这里，内容被检索为一个 `bytes` 对象。在此示例中，你只是确定了从文件中读取的字节数 ❸。

## 将数据导出到文件

经过一些处理后，你可能需要将数据存储到文件中，以便在下次执行脚本时使用数据，或将其导入到其他脚本或应用程序中。你可能还需要将信息存储在文件中，以便你或其他人可以查看它。例如，你可能希望记录应用程序生成的错误和异常信息以供日后审查。

你可以从 Python 脚本创建一个新文件并向其写入数据，或者你可以覆盖现有文件中的数据。我们将在此探讨后者的示例。回到“表格数据文件”中的示例，假设你需要修改 `*cars.csv*` 文件中的一行，更改某辆车的价格。回想一下，数据是从 `*cars.csv*` 文件读取到一个名为 `cars` 的字典列表中。要查看该列表中每个字典的值，你可以运行以下循环：

```python
for row in cars:
  print(list(row.values()))
```

在循环体中，你对列表中的每个字典调用 `values()` 方法，从而将字典的值转换为一个 `dict_values` 对象，该对象可以轻松转换为列表。每个列表代表原始 `*.csv` 文件中的一行，如下所示：

```
['1997', 'Ford', 'E350', '3200.00']
['1999', 'Chevy', 'Venture', '4800.00']
['1996', 'Jeep', 'Grand Cherokee', '4900.00']
```

假设你需要更新第二行（Chevy Venture）中的 `Price` 字段，并将此更改存储在原始的 `*cars.csv*` 文件中。你可以按如下方式进行更改：

```python
❶ to_update = ['1999', 'Chevy', 'Venture']
❷ new_price = '4500.00'
❸ with open('path/to/cars.csv', 'w') as csvfile:
❹ fieldnames = cars[0].keys()
❺ writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
  writer.writeheader()
❻ for row in cars:
    if set(to_update).issubset(set(row.values())):
      row['Price'] = new_price
    writer.writerow(row)
```

首先，你需要一种方法来识别要更新的行。你创建一个名为 `to_update` 的列表，其中包含该行的足够字段以唯一标识该行 ❶。然后，你将要更改的字段的新值指定为 `new_price` ❷。接下来，你打开文件以进行写入，向 `open()` 函数传入 `'w'` 标志 ❸。此处使用的 `w` 模式将覆盖文件的现有内容。因此，你必须定义要发送到文件的字段名 ❹。这些是表示汽车行的字典中使用的键的名称。

使用 `csv.DictWriter()` 函数 ❺，你创建一个写入器对象，该对象将把 `cars` 列表中的字典映射到要发送到 `*cars.csv*` 文件的输出行。在遍历 `cars` 列表中的字典的循环中 ❻，你检查每一行是否与你指定的标识符匹配。如果是，你更新该行的 `Price` 字段。最后，仍在循环内，你使用 `writer.writerow()` 方法将每一行写入文件。

执行脚本后，你将在 `*cars.csv*` 文件中看到以下内容：

```
Year,Make,Model,Price
1997,Ford,E350,3200.00
1999,Chevy,Venture,4500.00
1996,Jeep,Grand Cherokee,4900.00
```

如你所见，它看起来与原始内容相同，但第二行中 `Price` 字段的值已被更改。

## 访问远程文件和 API

一些第三方 Python 库，包括 `urllib3` 和 `Requests`，允许你从 URL 可访问的远程文件获取数据。你也可以使用这些库向 HTTP API（那些使用 HTTP 作为传输协议的 API）发送请求，其中许多 API 以 JSON 格式返回请求的数据。`urllib3` 和 `Requests` 都通过基于你输入的信息制定自定义 HTTP 请求来工作。

*HTTP（超文本传输协议）* 是构成网络数据交换基础的客户端/服务器协议，其结构是一系列请求和响应。客户端发送的 HTTP 消息是 *请求*，而服务器返回的应答消息是 *响应*。例如，每当您在浏览器中单击链接时，浏览器（充当客户端）会向相应的 Web 服务器发送 HTTP 请求以获取所需的网页。你可以从 Python 脚本中执行相同的操作。该脚本充当客户端，以 JSON 或 XML 文档的形式获取请求的数据。

### HTTP 请求的工作原理

有几种类型的 HTTP 请求。最常见的包括 `GET`、`POST`、`PUT` 和 `DELETE`。这些也称为 *HTTP 请求方法*、*HTTP 命令* 或简称 *HTTP 动词*。任何 HTTP 请求中的 HTTP 命令定义了要对指定资源执行的操作。例如，`GET` 请求从资源检索数据，而 `POST` 请求将数据推送到目标。

HTTP 请求还包括请求 *目标*（通常包含一个 URL）和 *头信息*，后者是随请求一起传递附加信息的字段。某些请求还包括 *正文*，其中携带实际的请求数据，例如表单提交。`POST` 请求通常包含正文，而 `GET` 请求则不包含。

例如，考虑以下 HTTP 请求：

```
❶ GET ❷ /api/books?bibkeys=ISBN%3A1718500521&format=json HTTP/1.1
❸ Host: openlibrary.org
❹ User-Agent: python-requests/2.24.0
❺ Accept-Encoding: gzip, deflate
Accept: */*
❻ Connection: keep-alive
```



此请求使用 `GET` HTTP 命令 ❶，通过指定的 URI ❷ 从给定的服务器（表示为 `Host` ❸）检索数据。其余行包含其他头部信息，用于指定附加信息。`User-Agent` 请求头标识发出请求的应用程序及其版本 ❹。`Accept` 头部声明客户端能够理解的内容类型 ❺。`Connection` 头部设置为 `keep-alive` ❻，指示服务器与客户端建立持久连接，从而允许后续请求的发送。

在 Python 中，你无需完全理解 HTTP 请求的内部结构即可发送它们并接收响应。正如你将在后续章节中了解到的，像 `Requests` 和 `urllib3` 这样的库让你能够轻松高效地操作 HTTP 请求，只需调用相应的方法并传入所需的参数即可。

借助 `Requests` 库，上述 HTTP 请求可以通过一个简单的 Python 脚本生成，如下所示：

```python
import requests
PARAMS = {'bibkeys':'ISBN:1718500521', 'format':'json'}
requests.get('http://openlibrary.org/api/books', params = PARAMS)
```

我们很快会详细讨论 `Requests` 库。目前，请注意该库使你免于手动设置请求头。它在后台设置默认值，仅凭几行代码就能自动为你生成格式完整的 HTTP 请求。

### `urllib3` 库

`urllib3` 是一个 URL 处理库，允许你访问和操作可通过 URL 访问的资源，例如 HTTP API、网站和文件。该库旨在高效操作 HTTP 请求，使用线程安全的连接池来最小化服务器端所需的资源。与我们接下来将讨论的 `Requests` 库相比，`urllib3` 需要更多的手动操作，但它也让你对准备的请求有更直接的控制，这在例如需要自定义连接池行为或显式解码 HTTP 响应时非常有用。

#### 安装 `urllib3`

由于 `urllib3` 是许多流行 Python 包（如 `Requests` 和 `pip`）的依赖项，很可能你的 Python 环境中已经安装了它。要检查这一点，请尝试在 Python 会话中导入它。如果出现 `ModuleNotFoundError`，你可以使用以下命令显式安装它：

```bash
$ pip install urllib3
```

#### 使用 `urllib3` 访问文件

要了解如何使用 `urllib3` 从可通过 URL 访问的文件加载数据，你可以使用之前创建的 *excerpt.txt* 文件。要使此文件可通过 URL 访问，你可能会将其放入本地主机上运行的 HTTP 服务器的文档文件夹中。或者，使用以下 URL 从本书附带的 GitHub 仓库获取它：[`github.com/pythondatabook/sources/blob/main/ch4/excerpt.txt`](https://github.com/pythondatabook/sources/blob/main/ch4/excerpt.txt)。

运行以下代码，必要时替换 URL：

```python
import urllib3
❶ http = urllib3.PoolManager()
❷ r = http.request('GET', 'http://localhost/excerpt.txt')
for i, line in enumerate(❸ r.data.decode('utf-8').split('\n')):
  if line.strip():
  ❹ print("Line %i: " %(i), line.strip())
```

首先，你创建一个 `PoolManager` 实例 ❶，这是 `urllib3` 发出请求的方式。之后，你使用 `PoolManager` 的 `request()` 方法向指定的 URL 发出 HTTP 请求 ❷。`request()` 方法返回一个 `HTTPResponse` 对象。你通过该对象的 `data` 属性访问请求的数据 ❸。然后，你只输出非空行，并在每行开头进行编号 ❹。

#### 使用 `urllib3` 进行 API 请求

你也可以使用 `urllib3` 向 HTTP API 发出请求。在以下示例中，你向新闻 API（[`newsapi.org`](https://newsapi.org)）发出请求，该 API 从广泛的新闻源中搜索文章，找到与你的请求最相关的文章。与当今许多其他 API 一样，它要求你在每次请求中传入一个 API 密钥。你可以在 [`newsapi.org/register`](https://newsapi.org/register) 填写简单的注册表后免费获取开发者 API 密钥。然后使用此代码搜索关于 Python 编程语言的文章：

```python
import json
import urllib3
http = urllib3.PoolManager()
r = http.request('GET', 'https://newsapi.org/v2/everything? ❶ q=Python
        programming language& ❷ apiKey=your_api_key_here& ❸ pageSize=5')
❹ articles = json.loads(r.data.decode('utf-8'))
for article in articles['articles']:
  print(article['title'])
  print(article['publishedAt'])
  print(article['url'])
  print()
```

你在请求 URL 中将搜索短语作为 `q` 参数传入 ❶。在请求 URL 中需要指定的唯一其他必需参数是 `apiKey` ❷，你需要传入你的 API 密钥。还有许多其他可选参数。例如，你可以指定你希望文章来自的新闻源或博客。在这个特定示例中，你使用 `pageSize` 将检索的文章数量设置为五篇 ❸。所有支持的参数列表可以在新闻 API 文档 [`newsapi.org/docs`](https://newsapi.org/docs) 中找到。

`request()` 返回的 `HTTPResponse` 对象的 `data` 属性是一个 `bytes` 对象形式的 JSON 文档。你将其解码为字符串，然后传递给 `json.loads()` 方法将其转换为字典 ❹。要查看此字典中数据的结构，你可能会输出它，但此步骤在此代码清单中省略了。如果你查看输出，你会看到关于文章的信息可以在返回文档中名为 `articles` 的列表中找到，该列表中的每条记录都有 `title`、`publishedAt` 和 `url` 字段。

利用这些信息，你可以以更易读的格式打印检索到的文章列表，产生类似以下的内容：

```
A Programming Language To Express Programming Frustration
2021-12-15T03:00:05Z
https://hackaday.com/2021/12/14/a-programming-language-to-express-programming-frustration/

Raise Your Business's Potential by Learning Python
2021-12-24T16:30:00Z
https://www.entrepreneur.com/article/403981

TIOBE Announces that the Programming Language of the Year Was Python
2022-01-08T19:34:00Z
https://developers.slashdot.org/story/22/01/08/017203/tiobe-announces-that-the-programming-language-of-the-year-was-python

Python is the TIOBE programming language of 2021 — what does this title even mean?
2022-01-04T12:28:01Z
https://thenextweb.com/news/python-c-tiobe-programming-language-of-the-year-title-analysis

Which programming language or compiler is faster
2021-12-18T02:15:28Z
```

此示例说明了如何通过 `urllib3` 库使用直接 HTTP 请求将新闻 API 集成到 Python 应用程序中。另一种选择是使用 [`newsapi.org/docs/client-libraries/python`](https://newsapi.org/docs/client-libraries/python) 中介绍的非官方 Python 客户端库。

### `Requests` 库

`Requests` 是另一个流行的 URL 处理库，允许你轻松发送 HTTP 请求。`Requests` 底层使用 `urllib3`，使得发出请求和检索数据变得更加容易。你可以使用 `pip` 命令安装 `Requests` 库：

```bash
$ pip install requests
```

HTTP 动词被实现为库的方法（例如，`requests.get()` 用于 HTTP `GET` 请求）。以下是使用 `Requests` 远程访问 *excerpt.txt* 的方法。必要时将 URL 替换为文件的 GitHub 链接：

```python
import requests
❶ r = requests.get('http://localhost/excerpt.txt')
for i, line in enumerate(❷ r.text.split('\n')):
  if line.strip():
  ❸ print("Line %i: " %(i), line.strip())
```



你使用 `requests.get()` 方法发起一个 HTTP `GET` 请求，并将文件的 URL 作为参数传递 ❶。该方法返回一个 `Response` 对象，其中包含在 `text` 属性中检索到的内容 ❷。Requests 会自动解码检索到的内容，并对编码进行智能猜测，因此你无需手动处理。与 urllib3 示例一样，你只输出非空行，并在每行开头添加行号 ❸。

## 在 DataFrame 中导入和导出数据

pandas 提供了一系列读取器方法，每种方法都旨在加载特定格式和/或来自特定类型源的数据。这些方法允许你通过一次调用将表格数据加载到 DataFrame 中，从而使导入的数据集立即可用于分析。pandas 还提供了将 DataFrame 数据转换为其他格式（如 JSON）的方法。本节将探讨这些用于向 DataFrame 导入或从 DataFrame 导出数据的方法示例。我们还将介绍 pandas-datareader 库，该库对于从各种在线源加载数据到 pandas DataFrame 非常有用。

### 导入嵌套的 JSON 结构

由于 JSON 已成为应用程序之间数据交换的事实标准，因此拥有一种快速导入 JSON 文档并将其转换为 Python 数据结构的方法非常重要。在上一章中，你看到了一个使用 pandas `read_json()` 读取器将简单的非嵌套 JSON 结构加载到 DataFrame 中的示例。在本节中，你将学习如何加载更复杂的嵌套 JSON 文档，如下所示：

```python
data = [{"Emp":"Jeff Russell",
  "POs":[{"Pono":2608,"Total":35},
         {"Pono":2617,"Total":35},
         {"Pono":2620,"Total":139}
  ]},
  {"Emp":"Jane Boorman",
  "POs":[{"Pono":2621,"Total":95},
        {"Pono":2626,"Total":218}
   ]
}]
```

如你所见，JSON 文档中的每个条目都以一个简单的键值对开始，键为 `Emp`，后面是一个嵌套结构，键为 `POs`。你可以使用 pandas 库的 `json_normalize()` 读取器方法将该分层 JSON 结构转换为表格形式的 pandas DataFrame，该方法接受一个嵌套结构并将其展平或 *规范化* 为一个简单的表格。具体方法如下：

```python
import json
import pandas as pd
df = pd.json_normalize(❶ data, ❷ "POs", ❸ "Emp").set_index([❹ "Emp","Pono"])
print(df)
```

除了要由 `json_normalize()` 处理的 JSON 样本 ❶ 外，你还指定了 `POs` 作为要展平的嵌套数组 ❷，以及 `Emp` 作为要在结果表中用作复合索引一部分的字段 ❸。在同一行代码中，你将两列设置为索引：`Emp` 和 `Pono` ❹。结果，你将看到以下 pandas DataFrame：

```
 Total
Emp          Pono       
Jeff Russell 2608     35
             2617     35
             2620    139
Jane Boorman 2621     95
             2626    218
```

### 将 DataFrame 转换为 JSON

在实践中，你可能经常需要执行相反的操作，即将 pandas DataFrame 转换为 JSON。以下代码将我们的 DataFrame 转换回最初生成它的 JSON 样本：

```python
❶ df = df.reset_index()
json_doc = (❷ df.groupby(['Emp'], as_index=True)
             ❸ .apply(lambda x: x[['Pono','Total']].to_dict('records'))
             ❹ .reset_index()
             ❺ .rename(columns={0:'POs'})
             ❻ .to_json(orient='records'))
```

你首先删除 DataFrame 的两列索引，使 `Emp` 和 `Pono` 成为常规列 ❶。然后，你使用一个复合的一行代码将 DataFrame 转换为 JSON 文档。首先，你对 DataFrame 应用 `groupby` 操作，按 `Emp` 列对行进行分组 ❷。你将 `groupby()` 与 `apply()` 结合使用，对每个组中的每条记录应用一个 lambda 函数 ❸。在 lambda 表达式中，你指定了希望在与每个 `Emp` 记录关联的嵌套数组的一行中看到的字段列表。你使用带有 `records` 参数的 `DataFrame.to_dict()` 方法，将数组中的字段格式化如下：`[{``column``:``value``}, ... , {``column``:``value``}]`，其中每个字典代表与给定员工关联的一个订单。

此时，你拥有一个 Series 对象，其索引为 `Emp`，并包含一个包含与员工关联的订单数组的列。要为该列命名（在本例中为 `POs`），你需要将 Series 转换为 DataFrame。一个简单的方法是使用 `reset_index()` ❹。除了将 Series 转换为 DataFrame 外，`reset_index()` 还会将 `Emp` 从索引更改为常规列，这在将 DataFrame 转换为 JSON 格式时非常重要。最后，你使用 DataFrame 的 `rename()` 方法显式设置包含嵌套数组的列的名称（`POs`）❺，并将修改后的 DataFrame 转换为 JSON ❻。

`json_doc` 的内容如下所示：

```json
[{"Emp": "Jeff Russell",
    "POs": [{"Pono": 2608, "Total": 35},
      {"Pono": 2617, "Total": 35},
      {"Pono": 2620, "Total": 139}
    ]},
  {"Emp": "Jane Boorman",
    "POs": [{"Pono": 2621, "Total": 95},
      {"Pono": 2626, "Total": 218}
    ]
}]
```

为了提高可读性，你可以使用以下命令打印它：

```python
print(json.dumps(json.loads(json_doc), indent=2))
```

### 使用 pandas-datareader 将在线数据加载到 DataFrame 中

一些第三方库提供了与 pandas 兼容的读取器方法，用于从各种在线源（如 Quandl ([`data.nasdaq.com`](https://data.nasdaq.com)) 和 Stooq ([`stooq.com`](https://stooq.com))）访问数据。其中最流行的是 pandas-datareader。在撰写本文时，该库包含 70 个方法，每个方法都旨在从特定源将数据加载到 pandas DataFrame 中。该库的许多方法是金融 API 的包装器，允许你轻松获取 pandas 格式的金融数据。

#### 安装 pandas-datareader

输入以下命令安装 pandas-datareader：

```bash
$ pip install pandas-datareader
```

有关该库读取器方法的描述，请查阅 pandas-datareader 文档 [`pandas-datareader.readthedocs.io/en/latest/remote_data.html`](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html)。你也可以使用 Python 的 `dir()` 函数打印可用方法的列表：

```python
import pandas_datareader.data as pdr
print(dir(pdr))
```

#### 从 Stooq 获取数据

在以下示例中，你使用 `get_data_stooq()` 方法获取指定时间段的标普 500 指数数据：

```python
import pandas_datareader.data as pdr
spx_index = pdr.get_data_stooq('^SPX', '2022-01-03', '2022-01-10')
print(spx_index)
```

`get_data_stooq()` 方法从 Stooq 获取数据，这是一个提供多个市场指数信息的免费网站。将你想要的市场指数代码作为第一个参数传入。可用选项可在 [`stooq.com/t`](https://stooq.com/t) 找到。

获取的标普 500 指数数据通常会以以下格式显示：

```
 Open     High      Low    Close      Volume
Date                                                      
2022-01-10  4655.34  4673.02  4582.24  4670.29  2668776356
2022-01-07  4697.66  4707.95  4662.74  4677.03  2414328227
2022-01-06  4693.39  4725.01  4671.26  4696.05  2389339330
2022-01-05  4787.99  4797.70  4699.44  4700.58  2810603586
2022-01-04  4804.51  4818.62  4774.27  4793.54  2841121018
2022-01-03  4778.14  4796.64  4758.17  4796.56  2241373299
```

默认情况下，`Date` 列被设置为 DataFrame 的索引。

## 总结



在本章中，你学习了如何从不同来源获取数据，并将其引入你的 Python 脚本以进行进一步处理。具体来说，你了解了如何使用 Python 内置函数从文件导入数据，如何从 Python 脚本向在线 API 发送 HTTP 请求，以及如何利用 pandas 读取器从各种来源获取不同形式的数据。你还学习了如何将数据导出到文件，以及如何将 DataFrame 数据转换为 JSON 格式。

# 5 使用数据库

![](img/chapterart.png)

*数据库*是一种有组织的数据集合，可以方便地访问、管理和更新。即使你的项目初始架构中没有数据库，流经应用程序的数据在某个时刻也很可能会涉及一个或多个数据库。

延续上一章关于将数据导入 Python 应用程序的讨论，本章将介绍如何处理数据库数据。这里的示例将向你展示如何访问和操作存储在不同类型数据库中的数据，包括那些将 SQL 作为主要数据处理工具的数据库，以及不使用 SQL 的数据库。你将探索如何使用 Python 与各种流行的数据库进行交互，包括 MySQL、Regis 和 MongoDB。

数据库提供了许多优势。首先，在数据库的帮助下，你可以在脚本的不同调用之间持久化数据，并在不同应用程序之间高效地共享数据。此外，数据库语言可以帮助你系统地组织数据并回答关于数据的问题。再者，许多数据库系统允许你在数据库本身内部实现编程代码，这可以提高应用程序的性能、模块化和可重用性。例如，你可以在数据库中存储一个*触发器*；这是一段代码，每当特定事件发生时（例如每次向特定表中插入新行时），它就会自动被调用。

数据库分为两类：关系型数据库和非关系型（NoSQL）数据库。关系型数据库具有严格的结构，以模式的形式实现用于存储的数据。这种方法有助于确保数据的完整性、一致性和整体准确性。然而，关系型数据库的主要缺点是随着数据量的增加，其扩展性不佳。相比之下，NoSQL 数据库不对存储的数据结构施加限制，从而提供了更大的灵活性、适应性和可扩展性。本章将涵盖在关系型和非关系型数据库中存储和检索数据。

## 关系型数据库

*关系型数据库*，也称为*行-列数据库*，是当今最常用的数据库类型。它们提供了一种结构化的数据存储方式。就像亚马逊上的书籍列表有一套固定的结构来存储信息（包含书名、作者、描述、评分等字段）一样，存储在关系型数据库中的数据必须符合预定义的正式模式。使用关系型数据库从设计那个正式模式开始：你定义一组表，每个表由一组字段或列组成，并指定每个字段将存储的数据类型。你还需要建立表之间的关系。然后，你可以将数据存储到数据库中，从数据库中检索数据，或者根据需要更新数据。

关系型数据库旨在允许高效地插入、更新和/或删除少量到大量的结构化数据。有许多应用场景可以很好地利用这类数据库。特别是，关系型数据库非常适合*在线事务处理（OLTP）*应用程序，这类应用程序处理大量用户的高并发事务。

一些常见的关系型数据库系统包括 MySQL、MariaDB 和 PostgreSQL。本节将重点介绍 MySQL，它可以说是世界上最流行的开源数据库，以此来说明如何与数据库交互。你将学习如何设置 MySQL、创建新数据库、定义其结构，以及编写 Python 脚本来向数据库存储数据和从数据库检索数据。

### 理解 SQL 语句

*SQL*，即*结构化查询语言*，是与关系型数据库交互的主要工具。尽管我们这里的重点是使用 Python 与数据库交互，但 Python 代码本身必须包含 SQL 语句才能实现这一点。全面介绍 SQL 超出了本书的范围，但对这种查询语言进行简要介绍仍然是必要的。

SQL 语句是数据库引擎（如 MySQL）识别和执行的文本命令。例如，以下 SQL 语句要求数据库从名为`orders`的表中检索所有`status`字段设置为`Shipped`的行：

```sql
SELECT * FROM orders WHERE status = 'Shipped';
```

SQL 语句通常包含三个主要部分：要执行的*操作*、该操作的*目标*以及缩小操作范围的*条件*。在前面的示例中，`SELECT`是 SQL 操作，表示我们正在从数据库访问行。`orders`表是操作的目标，由`FROM`子句定义，条件则在语句的`WHERE`子句中指定。所有 SQL 语句都必须有一个操作和一个目标，但条件是可选的。例如，以下语句缺少条件，因此它检索`orders`表中的所有行：

```sql
SELECT * FROM orders;
```

你还可以细化 SQL 语句，使其仅影响表的某些列。以下是仅检索`orders`表中所有行的`pono`和`date`列的方法：

```sql
SELECT pono, date FROM orders;
```

按照惯例，SQL 中的语言保留字（如`SELECT`和`FROM`）通常用大写字母书写。然而，SQL 是一种不区分大小写的语言，因此这种大写并非严格必要。每个 SQL 语句应以分号结尾。

像刚才展示的`SELECT`操作是*数据操作语言（DML）语句*的示例，这是用于访问和操作数据库数据的一类 SQL 语句。其他 DML 操作包括`INSERT`、`UPDATE`和`DELETE`，它们分别用于向数据库添加、更改和删除记录。*数据定义语言（DDL）语句*是另一类常见的 SQL 语句。你使用这些语句来实际定义数据库结构。典型的 DDL 操作包括`CREATE`（创建）、`ALTER`（修改）和`DROP`（删除）数据容器，无论是列、表还是整个数据库。

### MySQL 入门

MySQL 可在大多数现代操作系统上使用，包括 Linux、Unix、Windows 和 macOS。有免费版和商业版可供选择。就本章而言，你可以使用 MySQL 社区版（[`www.mysql.com/products/community`](https://www.mysql.com/products/community)），这是 MySQL 的免费可下载版本，根据 GPL 许可证提供。有关你操作系统的详细 MySQL 安装说明，请参阅最新版本 MySQL 的参考手册，该手册可在[`dev.mysql.com/doc`](https://dev.mysql.com/doc)获取。

安装后启动 MySQL 服务器，你需要使用安装指南中为你的操作系统指定的命令。然后，你可以使用*mysql*客户端程序从系统终端连接到 MySQL 服务器：

```bash
$ mysql -uroot -p
```

系统会要求你输入在 MySQL 服务器安装过程中设置的密码。之后，你将看到 MySQL 提示符：

```
mysql>
```

如果你愿意，可以使用以下 SQL 命令为 root 用户选择新密码：

```sql
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'your_new_pswd';
```

现在你可以创建应用程序所需的数据库。在`mysql>`提示符下输入以下命令：



```
这将创建一个名为 `sampledb` 的数据库。接下来，你必须选择该数据库以供使用：

```
mysql> USE sampledb;
Database changed
```

现在，任何后续命令都将应用于你的 `sampledb` 数据库。

### 定义数据库结构

关系型数据库的结构源于其组成表的构成以及这些表之间的连接。连接不同表的字段被称为*键*。有两种类型：*主键*和*外键*。主键唯一地标识表中的一条记录。外键是另一个表中的字段，它对应于第一个表中的主键。通常，主键及其对应的外键在两个表中共享相同的名称。

既然你已经创建了 `sampledb` 数据库，就可以开始创建一些表并定义它们的结构了。为了演示，这些表的结构将与你在第 3 章中使用过的一些 pandas DataFrame 相同。以下是将在你的数据库中实现的三个表格数据结构：

```
emps

empno  empname         job
----------------------------
9001   Jeff Russell    sales
9002   Jane Boorman    sales
9003   Tom Heints      sales

salary

empno     salary
----------------
9001      3000
9002      2800
9003      2500

orders

pono   empno  total
-------------------
2608   9001   35
2617   9001   35
2620   9001   139
2621   9002   95
2626   9002   218
```

要回顾这些结构之间可以建立哪些关系，请回顾第 3 章的图 3-4 和图 3-6。如图 3-4 所示，`emps` 和 `salary` 表中的行通过一对一关系相关联。这种关系是通过 `empno` 字段建立的。`emps` 和 `orders` 表也通过 `empno` 字段相关联。如图 3-6 所示，这是一种一对多的关系。

你可以使用 `mysql>` 提示符下的 SQL 命令将这些数据结构添加到你的关系型数据库中。首先创建 `emps` 表：

```
mysql> CREATE TABLE emps (
        empno INT NOT NULL,
        empname VARCHAR(50),
        job VARCHAR(30),
        PRIMARY KEY (empno)
      );
```

你使用 `CREATE TABLE` 命令创建表，指定每一列及其类型，以及可选的、可以存储的数据大小。例如，`empno` 列用于整数（类型 `INT`），对其应用的 `NOT NULL` 约束保证你无法插入 `empno` 字段为空的行。同时，`empname` 列可以存储最长 50 个字符的字符串（类型 `VARCHAR`），而 `job` 可以存储最长 30 个字符的字符串。你还指定 `empno` 是表中的主键列，这意味着它在整个表中不应有重复值。

成功执行此命令后，你将看到以下消息：

```
Query OK, 0 rows affected (0.03 sec)
```

类似地，以下是创建 `salary` 表的方法：

```
mysql> CREATE TABLE salary (
        empno INT NOT NULL,
        salary INT,
        PRIMARY KEY (empno)
       );

Query OK, 0 rows affected (0.05 sec)
```

接下来，你将为 `salary` 表的 `empno` 列添加一个外键约束，引用 `emps` 表的 `empno` 列：

```
mysql> ALTER TABLE salary ADD FOREIGN KEY (empno) REFERENCES emps (empno);
```

此命令创建了 `salary` 和 `empno` 表之间的关系。它确立了 `salary` 表中的员工编号必须与 `emps` 表中的员工编号匹配。此约束保证如果 `emps` 表中没有对应的行，你将无法向 `salary` 表中插入行。

由于 `salary` 表目前没有行，`ALTER TABLE` 操作不影响任何行，这可以从结果消息中看出：

```
Query OK, 0 rows affected (0.14 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

最后，创建 `orders` 表：

```
mysql> CREATE TABLE orders (
        pono INT NOT NULL,
        empno INT NOT NULL,
        total INT,
        PRIMARY KEY (pono),
        FOREIGN KEY (empno) REFERENCES emps (empno)
       );

Query OK, 0 rows affected (0.13 sec)
```

这次你在 `CREATE TABLE` 命令中添加了外键约束，从而在创建表时立即定义了外键。

### 向数据库插入数据

现在你已准备好向新创建的表中插入行。虽然你可以使用 `mysql>` 提示符来完成此操作，但这种类型的操作通常是从应用程序执行的。你将通过 MySQL Connector/Python 驱动程序从你的 Python 代码与数据库交互。你可以通过 `pip` 安装它，如下所示：

```
$ pip install mysql-connector-python
```

运行以下脚本以向你的数据库表填充数据：

```python
import mysql.connector

try:
❶ cnx = mysql.connector.connect(user='root', password='your_pswd',
                                host='127.0.0.1',
                                database='sampledb')
❷ cursor = cnx.cursor()
  # 定义员工行
❸ emps = [
   (9001, "Jeff Russell", "sales"),
   (9002, "Jane Boorman", "sales"),
   (9003, "Tom Heints", "sales")
  ]
  # 定义查询
❹ query_add_emp = ("""INSERT INTO emps (empno, empname, job)
                      VALUES (%s, %s, %s)""")
  # 插入员工行
  for emp in emps:
  ❺ cursor.execute(query_add_emp, emp)
  # 定义并插入薪资
  salary = [
    (9001, 3000),
    (9002, 2800),
    (9003, 2500)
  ]
  query_add_salary = ("""INSERT INTO salary (empno, salary)
                         VALUES (%s, %s)""")
  for sal in salary:
    cursor.execute(query_add_salary, sal)
  # 定义并插入订单
  orders = [
    (2608, 9001, 35),
    (2617, 9001, 35),
    (2620, 9001, 139),
    (2621, 9002, 95),
    (2626, 9002, 218)
  ]
  query_add_order = ("""INSERT INTO orders(pono, empno, total)
                        VALUES (%s, %s, %s)""")
  for order in orders:
    cursor.execute(query_add_order, order)
  # 使插入操作在数据库中永久生效
❻ cnx.commit()
❼ except mysql.connector.Error as err:
  print("Error-Code:", err.errno)
  print("Error-Message: {}".format(err.msg))
❽ finally:
  cursor.close()
  cnx.close()
```

在此脚本中，你将 MySQL Connector/Python 驱动程序导入为 `mysql.connector`。然后你打开一个 `try/except` 块，它为你需要在脚本中执行的任何与数据库相关的操作提供了一个模板。你在 `try` 块中编写操作代码，如果在执行操作时发生错误，执行将转移到 `except` 块。

在 `try` 块内，你首先建立与数据库的连接，指定你的用户名和密码、主机 IP 地址（在本例中是你的本地主机）和数据库名称 ❶。然后你获取与此连接相关的 `cursor` 对象 ❷。`cursor` 对象提供了执行语句以及获取结果的接口。

你将 `emps` 表的行定义为元组列表 ❸。然后，你定义要执行的 SQL 语句，以将这些行插入表中 ❹。在此 `INSERT` 语句中，你指定了要填充数据的字段，以及将这些字段映射到每个元组成员的 `%s` 占位符。在循环中，你使用 `cursor.execute()` 方法执行该语句，一次插入一行 ❺。类似地，你随后将行插入到 `salary` 和 `orders` 表中。在 `try` 块的末尾，你使用连接的 `commit()` 方法使所有插入到数据库中的操作永久生效 ❻。

如果任何与数据库相关的操作失败，`try` 子句的其余部分将被跳过，`except` 子句将执行 ❼，打印出 MySQL 服务器生成的错误代码以及相应的错误消息。
```



`finally` 子句在任何情况下都会被执行 ❽。在此子句中，你显式地关闭 `cursor`，然后关闭连接。

### 查询数据库数据

既然你已经向表中填充了数据，就可以查询这些数据以在 Python 代码中使用。假设你想检索 `emps` 表中所有 `empno` 大于 `9001` 的行。为此，你可以使用上一节的脚本作为模板，仅修改 `try` 块如下：

```
--snip--
try:
  cnx = mysql.connector.connect(user='root', password='your_pswd',
                                host='127.0.0.1',
                                database='sampledb')
  cursor = cnx.cursor()
  query = ("SELECT ❶ * FROM emps WHERE ❷ empno > %s")
❸ empno = 9001
❹ cursor.execute(query, (empno,))
❺ for (empno, empname, job) in cursor:
    print("{}, {}, {}".format(
      empno, empname, job))
--snip--
```

与插入操作不同，选择行不需要你在循环中为每一行执行多次 `cursor.execute()` 操作。相反，你编写一个查询来指定要选择的行的条件，然后通过一次 `cursor.execute()` 操作一次性获取它们。

在构成查询的 `SELECT` 语句中，你指定了星号符号（`*`），这意味着你想查看检索到的行中的所有字段 ❶。在 `WHERE` 子句中，你指定了行必须满足的条件才能被选中。这里，你表明行的 `empno` 必须大于绑定到 `%s` 占位符的变量的值 ❷。变量 `empno` 在执行期间绑定到占位符 ❸。当你使用 `cursor.execute()` 执行查询时，你需要将绑定变量作为第二个参数在一个元组中传入 ❹。`execute()` 方法要求绑定变量必须在元组或字典中传递，即使你只需要传递一个变量。

你通过 `cursor` 对象访问检索到的行，在循环中对其进行迭代。每一行都可以作为一个元组访问，其元素代表该行字段的值 ❺。这里，你只需打印字段的值，逐行输出结果，如下所示：

```
9002, Jane Boorman, sales
9003, Tom Heints, sales
```

你也可以编写将来自不同表的行连接在一起的 `SELECT` 语句。连接关系数据库表的过程类似于连接 pandas DataFrame，如第 3 章所述。你通常通过在设置数据库时定义的外键关系来连接表。

例如，假设你想连接 `emps` 和 `salary` 表，同时保持 `empno` 大于 `9001` 的条件。你通过它们共享的 `empno` 列来实现这一点，因为你在 `salary` 表中将 `empno` 定义为引用 `emps` 表中 `empno` 的外键。你可以通过再次修改脚本的 `try` 块来实现此连接：

```
--snip--
try:
  cnx = mysql.connector.connect(user='root', password='your_pswd',
                                host='127.0.0.1',
                                database='sampledb')
  cursor = cnx.cursor()
  query = ("""SELECT ❶ e.empno, e.empname, e.job, s.salary
              FROM ❷ emps e JOIN salary s ON ❸ e.empno = s.empno
              WHERE ❹ e.empno > %s""")

  empno = 9001
  cursor.execute(query, (empno,))
  for (empno, empname, job, salary) in cursor:
    print("{}, {}, {}, {}".format(
      empno, empname, job, salary))
--snip--
```

这一次，`query` 包含一个连接 `emps` 和 `salary` 表的 `SELECT` 语句。在 `SELECT` 列表中，你指定了要包含在连接中的两个表的列 ❶。在 `FROM` 子句中，你指定了两个表，用 `JOIN` 关键字连接它们，并使用别名 `e` 和 `s`，这是区分两个表中同名列所必需的 ❷。在 `ON` 子句中，你定义了连接条件，说明两个表的 `empno` 列中的值应该匹配 ❸。在 `WHERE` 子句中，与前面的示例一样，你使用 `%s` 占位符来设置最小的 `empno` 值 ❹。

脚本输出以下行，每位员工的薪资与其来自 `emps` 表的记录连接在一起：

```
9002, Jane Boorman, sales, 2800
9003, Tom Heints, sales, 2500
```

### 使用数据库分析工具

在 MySQL 中持久化数据时，你可以利用数据库内置的分析工具，例如分析型 SQL，以显著减少应用程序和数据库之间传输的数据量。*分析型 SQL* 是一组额外的 SQL 命令，旨在实际分析存储在数据库中的数据，而不仅仅是存储、检索和更新数据。举个例子，假设你只想导入在特定时期内价格未比前一天价格下跌超过 1% 的那些公司的股票市场数据。你可以使用分析型 SQL 执行此初步分析，从而避免必须将整个股票价格数据集从数据库加载到你的 Python 脚本中。

为了了解这是如何工作的，你将通过第 3 章介绍的 `yfinance` 库获取股票数据并将其存储到数据库表中。然后，你将从 Python 脚本查询该表，仅加载满足指定条件的那部分股票数据。首先，你需要在 `sampledb` 数据库中创建一个表来存储股票数据。该表应有三列：`ticker`、`date` 和 `price`。在 `mysql>` 提示符下输入以下命令：

```
mysql> CREATE TABLE stocks(
        ticker VARCHAR(10),
        date VARCHAR(10),
        price DECIMAL(15,2)
       ); 
```

现在使用此脚本通过 `yfinance` 获取一些股票数据：

```
import yfinance as yf
❶ data = []
❷ tickers = ['TSLA', 'FB', 'ORCL', 'AMZN']
for ticker in tickers:
❸ tkr = yf.Ticker(ticker)
  hist = tkr.history(period='5d')
  ❹ .reset_index()
❺ records = hist[['Date','Close']].to_records(index=False)❻ records = list(records)
  records = [(ticker, ❼ str(elem[0])[:10], round(elem[1],2)) for elem in records]
❽ data = data + records
```

首先，你定义一个名为 `data` 的空列表，它将被填充股票数据 ❶。正如你在本章前面所看到的，`cursor.execute()` 方法在执行 `INSERT` 语句时期望数据以列表对象的形式提供。接下来，你定义一个包含你想要获取数据的股票代码的列表 ❷。然后，在一个循环中，你将 `tickers` 列表中的每个股票代码传递给 `yfinance` 的 `Ticker()` 函数 ❸。该函数返回一个 `Ticker` 对象，其 `history()` 方法为你提供与相应股票代码相关的数据。在此示例中，你获取每个股票代码过去五个工作日（`period='5d'`）的股票数据。

`history()` 方法返回一个以 `Date` 列为索引的 pandas DataFrame 形式的股票数据。最终，你想将该 DataFrame 转换为元组列表以插入数据库。由于你需要在数据集中包含 `Date` 列，你使用 DataFrame 的 `reset_index()` 方法将其从索引中移除，从而将 `Date` 变成一个常规列 ❹。然后，你从检索到的 DataFrame 中仅获取 `Date` 和 `Close` 列，其中 `Close` 包含每日收盘时的股票价格，并将它们转换为 NumPy 记录数组，这是转换输入数据过程中的一个中间步骤 ❺。接下来，你将数据转换为元组列表 ❻。之后，你仍然需要重新格式化每个元组，以便它可以作为一行插入到 `stocks` 数据库表中。特别是，每个 `Date` 字段包含大量无关信息（小时、分钟、秒等）。通过仅提取每个元组中字段 0 的前 10 个字符，你只提取了年、月、日，这正是你分析所需的全部信息 ❼。例如，`2022-01-06T00:00:00.000000000` 将变成简单的 `2022-01-06`。最后，仍在循环内，你将与该股票代码相关的元组追加到 `data` 列表中 ❽。



因此，`data` 元组列表的内容可能如下所示：

```
[
 ('TSLA', '2022-01-06', 1064.7),
 ('TSLA', '2022-01-07', 1026.96),
 ('TSLA', '2022-01-10', 1058.12),
 ('TSLA', '2022-01-11', 1064.4),
 ('TSLA', '2022-01-12', 1106.22),
 ('FB', '2022-01-06', 332.46),
 ('FB', '2022-01-07', 331.79),
 ('FB', '2022-01-10', 328.07),
 ('FB', '2022-01-11', 334.37),
 ('FB', '2022-01-12', 333.26),
 ('ORCL', '2022-01-06', 86.34),
 ('ORCL', '2022-01-07', 87.51),
 ('ORCL', '2022-01-10', 89.28),
 ('ORCL', '2022-01-11', 88.48),
 ('ORCL', '2022-01-12', 88.31),
 ('AMZN', '2022-01-06', 3265.08),
 ('AMZN', '2022-01-07', 3251.08),
 ('AMZN', '2022-01-10', 3229.72),
 ('AMZN', '2022-01-11', 3307.24),
 ('AMZN', '2022-01-12', 3304.14)
]
```

要将此数据集作为一组行插入到 `stocks` 表中，请将以下代码附加到前面的脚本中并重新执行：

```python
import mysql.connector
from mysql.connector import errorcode
try:
  cnx = mysql.connector.connect(user='root', password='your_pswd',
                                host='127.0.0.1',
                                database='sampledb')
  cursor = cnx.cursor()
  # 定义查询
  query_add_stocks = ("""INSERT INTO stocks (ticker, date, price)
                         VALUES (%s, %s, %s)""")
  # 添加股票价格行
❶ cursor.executemany(query_add_stocks, data)
  cnx.commit()
except mysql.connector.Error as err:
  print("Error-Code:", err.errno)
  print("Error-Message: {}".format(err.msg))
finally:
  cursor.close()
  cnx.close()
```

该代码遵循了你之前用于向数据库插入数据的相同模型。然而，这次你使用了 `cursor.executemany()` 方法，它允许你高效地为 `data` 元组列表中的每个元组多次执行 `INSERT` 语句 ❶。

现在你已经将数据存入数据库，可以使用分析性 SQL 对其进行查询，尝试回答问题。例如，要筛选出价格较前一日下跌超过 1% 的股票（正如本节开头所建议的），你需要一个能够分析同一股票代码在多天内价格的查询。作为第一步，以下查询生成一个数据集，其中在同一行中包含当前股票价格及其前一日的价格。请在 `mysql>` 提示符下尝试：

```sql
SELECT
  date,
  ticker,
  price,
  LAG(price) OVER(PARTITION BY ticker ORDER BY date) AS prev_price
FROM stocks;
```

`SELECT` 列表中的 `LAG()` 函数是一个分析性 SQL 函数。它允许你从当前行访问前一行的数据。`OVER` 子句中的 `PARTITION BY` 子句将数据集划分为多个组，每个股票代码一个组。`LAG()` 函数在每个组内单独应用，确保数据不会从一个股票代码溢出到另一个。该查询生成的结果将类似于：

```
+------------+--------+---------+------------+
| date       | ticker | price   | prev_price |
+------------+--------+---------+------------+
| 2022-01-06 | AMZN   | 3265.08 |       NULL |
| 2022-01-07 | AMZN   | 3251.08 |    3265.08 |
| 2022-01-10 | AMZN   | 3229.72 |    3251.08 |
| 2022-01-11 | AMZN   | 3307.24 |    3229.72 |
| 2022-01-12 | AMZN   | 3304.14 |    3307.24 |
| 2022-01-06 | FB     |  332.46 |       NULL |
| 2022-01-07 | FB     |  331.79 |     332.46 |
| 2022-01-10 | FB     |  328.07 |     331.79 |
| 2022-01-11 | FB     |  334.37 |     328.07 |
| 2022-01-12 | FB     |  333.26 |     334.37 |
| 2022-01-06 | ORCL   |   86.34 |       NULL |
| 2022-01-07 | ORCL   |   87.51 |      86.34 |
| 2022-01-10 | ORCL   |   89.28 |      87.51 |
| 2022-01-11 | ORCL   |   88.48 |      89.28 |
| 2022-01-12 | ORCL   |   88.31 |      88.48 |
| 2022-01-06 | TSLA   | 1064.70 |       NULL |
| 2022-01-07 | TSLA   | 1026.96 |    1064.70 |
| 2022-01-10 | TSLA   | 1058.12 |    1026.96 |
| 2022-01-11 | TSLA   | 1064.40 |    1058.12 |
| 2022-01-12 | TSLA   | 1106.22 |    1064.40 |
+------------+--------+---------+------------+
20 rows in set (0.00 sec)
```

该查询生成了一个新列 `prev_price`，其中包含前一日的股票价格。如你所见，`LAG()` 本质上让你在同一行中访问两行的数据，这意味着你可以在同一个数学表达式中操作这两行的数据，作为查询的一部分。例如，你可以将一个价格除以另一个价格来计算每日的百分比变化。考虑到这一点，以下查询用于解决原始需求，仅选择那些在指定期间内价格未较前一日下跌超过 1% 的股票代码的行：

```sql
❶ SELECT s.* FROM stocks AS s
LEFT JOIN
❷ (SELECT DISTINCT(ticker) FROM
  ❸ (SELECT
     ❹ price/LAG(price) OVER(PARTITION BY ticker ORDER BY date) AS dif,
       ticker 
     FROM stocks) AS b
❺ WHERE dif <0.99) AS a
❻ ON a.ticker = s.ticker
❼ WHERE a.ticker IS NULL;
```

该 SQL 语句是针对同一张表 `stocks` 发出的两个不同查询的连接。连接的第一个查询从 `stocks` 表中检索所有行 ❶，而第二个查询仅检索那些在分析期间内价格至少有一次较前一日下跌 1% 或更多的股票代码的名称 ❷。连接的第二个查询结构复杂：它从一个子查询中选择数据，而不是直接从 `stocks` 表中选择。从 ❸ 开始的子查询从表中检索那些 `price` 字段的值至少比前一行低 1% 的行。你通过将 `price` 除以 `LAG(price)` ❹ 并检查结果是否小于 `0.99` ❺ 来确定这一点。然后，在主查询的 `SELECT` 列表中，你对 `ticker` 字段应用 `DISTINCT()` 函数，以从结果集中消除重复的股票代码名称 ❷。

你通过 `ticker` 列连接查询 ❻。在 `WHERE` 子句中，你指示连接仅检索 `a.ticker` 字段（价格下跌超过 1% 的股票代码）和 `s.ticker` 字段（所有股票代码）之间没有匹配的行 ❼。由于你使用的是左连接，因此只检索第一个查询中的匹配行。结果，该连接返回 `stocks` 表中所有股票代码不在第二个查询检索到的股票代码中的行。

根据前面显示的股票数据，该查询生成的结果集如下：

```
+--------+------------+---------+
| ticker | date       | price   |
+--------+------------+---------+
| ORCL   | 2022-01-06 |   86.34 |
| ORCL   | 2022-01-07 |   87.51 |
| ORCL   | 2022-01-10 |   89.28 |
| ORCL   | 2022-01-11 |   88.48 |
| ORCL   | 2022-01-12 |   88.31 |
| AMZN   | 2022-01-06 | 3265.08 |
| AMZN   | 2022-01-07 | 3251.08 |
| AMZN   | 2022-01-10 | 3229.72 |
| AMZN   | 2022-01-11 | 3307.24 |
| AMZN   | 2022-01-12 | 3304.14 |
+--------+------------+---------+
10 rows in set (0.00 sec)
```

如你所见，并非 `stocks` 表中的所有行都被检索出来。特别是，你找不到与 FB 和 TSLA 股票代码相关的行。后者被排除的原因是，在前面查询生成的输出中找到了以下行：

```
+------------+--------+---------+------------+
| date       | ticker | price   | prev_price |
+------------+--------+---------+------------+
  ...
  2022-01-07 | TSLA   | 1026.96 |    1064.70 |
  ...
```

该行显示下跌了 3.54%，超过了 1% 的阈值。

在下面的脚本中，你从 Python 代码中发出相同的查询，并将结果获取到 pandas DataFrame 中：



```
import pandas as pd
import mysql.connector
from mysql.connector import errorcode
try:
  cnx = mysql.connector.connect(user='root', password='your_pswd',
                                host='127.0.0.1',
                                database='sampledb')
  query = ("""
    SELECT s.* FROM stocks AS s
    LEFT JOIN
     (SELECT DISTINCT(ticker) FROM
       (SELECT
         price/LAG(price) OVER(PARTITION BY ticker ORDER BY date) AS dif,
         ticker
        FROM stocks) AS b
      WHERE dif <0.99) AS a
    ON a.ticker = s.ticker
    WHERE a.ticker IS NULL""")
❶ df_stocks = pd.read_sql(query, con=cnx)
❷ df_stocks = df_stocks.set_index(['ticker','date'])
except mysql.connector.Error as err:
  print("Error-Code:", err.errno)
  print("Error-Message: {}".format(err.msg))
finally:
  cnx.close()
```

这个脚本看起来与本章前面展示的脚本大同小异。关键区别在于，你将数据库数据直接加载到了一个 pandas DataFrame 中。为此，你使用了 pandas 的 `read_sql()` 方法，该方法将一个 SQL 查询字符串作为第一个参数，一个数据库连接对象作为第二个参数 ❶。然后，你将 `ticker` 和 `date` 列设置为 DataFrame 的索引 ❷。

根据前面展示的股票数据，生成的 `df_stocks` DataFrame 将如下所示：

```
 price
ticker date               
ORCL   2022-01-06    86.34
       2022-01-07    87.51
       2022-01-10    89.28
       2022-01-11    88.48
       2022-01-12    88.31
AMZN   2022-01-06  3265.08
       2022-01-07  3251.08
       2022-01-10  3229.72
       2022-01-11  3307.24
       2022-01-12  3304.14
```

现在你已经将数据放入了 DataFrame，就可以在 Python 中进行进一步分析了。例如，你可能想计算每个股票代码在特定时间段内的平均价格。在下一章中，你将看到如何解决此类问题，即在 DataFrame 的分组级别应用适当的聚合函数。

## NoSQL 数据库

*NoSQL 数据库*，或称*非关系型数据库*，不要求为存储的数据预定义组织结构模式，也不支持标准的关系型数据库操作，如连接（join）。相反，它们提供了更具结构灵活性的数据存储方式，使得处理海量数据变得更加容易。例如，键值存储（一种 NoSQL 数据库）允许你以键值对的形式存储和检索数据，例如时间-事件对。文档型数据库（另一种 NoSQL 数据库）旨在处理结构灵活的数据容器，如 JSON 文档。这允许你将与给定对象相关的所有信息作为数据库中的单个条目存储，而不是像关系型数据库中常见的那样将信息分散到多个表中。

尽管 NoSQL 数据库的历史不如关系型数据库悠久，但它们迅速流行起来，因为它们允许开发者以简单、直接的格式存储数据，并且访问和操作数据不需要高级专业知识。它们的灵活性使其特别适合实时和大数据应用，例如 Google Gmail 或 LinkedIn。

### 键值存储

*键值存储*是一种保存键值对的数据库，类似于 Python 字典。Redis 是一个很好的键值存储示例，它代表远程字典服务。Redis 支持 `GET`、`SET` 和 `DEL` 等命令来访问和操作键值对，如下例所示：

```
$ redis-cli
127.0.0.1:6379> SET emp1 "Maya Silver"
OK
127.0.0.1:6379> GET emp1
"Maya Silver"
```

在这里，你使用 `SET` 命令创建了一个键 `emp1`，其值为 `Maya Silver`，然后使用 `GET` 通过其键检索该值。

#### 设置 Redis

要亲自探索 Redis，你需要安装它。你可以在 Redis 快速入门页面 [`redis.io/topics/quickstart`](https://redis.io/topics/quickstart) 找到详细信息。在系统中安装 Redis 服务器后，你还需要安装 redis-py，这是一个允许你从 Python 代码与 Redis 交互的 Python 库。你可以使用 `pip` 命令完成此操作：

```
$ pip install redis
```

然后，你可以使用命令 `import redis` 将 redis-py 导入到你的脚本中。

#### 使用 Python 访问 Redis

以下是一个通过 redis-py 库从 Python 访问 Redis 服务器的简单示例：

```
> import redis
❶ > r = redis.Redis()
❷ > r.mset({"emp1": "Maya Silver", "emp2": "John Jamison"})
True
❸ > r.get("emp1")
b'Maya Silver'
```

你使用 `redis.Redis()` 方法建立与 Redis 服务器的连接 ❶。由于该方法的参数被省略，将采用默认值，这些默认值假设服务器在你的本地机器上运行：`host='localhost'`、`port=6379` 和 `db=0`。

建立连接后，你使用 `mset()` 方法设置多个键值对 ❷（*m* 是 *multiple* 的缩写）。当数据成功存储时，服务器返回 `True`。然后，你可以使用 `get()` 方法获取任何已存储键的值 ❸。

像任何其他数据库一样，Redis 允许你持久化插入的数据，因此你可以在另一个 Python 会话或脚本中通过键获取值。Redis 还允许你在设置键值对时为键设置一个*过期标志*，指定它应保留多长时间。这在实时应用中尤其有用，因为输入数据在一段时间后会变得无关紧要。例如，如果你的应用是为出租车服务设计的，你可能想存储每辆出租车的可用性数据。由于这些数据会经常变化，你会希望它在短时间内过期。以下是其工作原理：

```
--snip--
> from datetime import timedelta
> r.setex("cab26", timedelta(minutes=1), value="in the area now")
True
```

你使用 `setex()` 方法设置一个键值对，该键值对将在指定时间后自动从数据库中删除。在这里，你将过期时间指定为一个 `timedelta` 对象。或者，你也可以将其指定为以秒为单位的数字。

到目前为止，我们只看了简单的键值对，但你也可以使用 Redis 存储关于同一对象的多条信息，如下所示：

```
> cabDict = {"ID": "cab48", "Driver": "Dan Varsky", "Brand": "Volvo"}
> r.hmset("cab48", cabDict)
> r.hgetall("cab48")
{'Cab': 'cab48', 'Driver': 'Dan Varsky', 'Brand': 'Volvo'}
```

你首先定义一个 Python 字典，它可以包含任意数量的键值对。然后，你将整个字典发送到数据库，使用 `hmset()` 将其存储在键 `cab48` 下（*h* 是 *hash* 的缩写）。然后，你使用 `hgetall()` 函数检索存储在 `cab48` 键下的所有键值对。

### 文档型数据库

*文档型数据库*将每条记录存储为一个单独的文档。与必须遵循预定义模式（如关系型数据库表的字段）不同，文档型数据库中的每个文档都可以有自己的结构。这种灵活性使得文档型数据库成为最受欢迎的 NoSQL 数据库类别，而在文档型数据库中，MongoDB 无疑是领导者。MongoDB 旨在管理类似 JSON 的文档集合。我们将在本节中探讨如何使用 MongoDB。

#### 设置 MongoDB

有几种方法可以尝试 MongoDB。一种是在你的系统上安装 MongoDB 数据库。有关详细信息，请参阅 MongoDB 文档 [`docs.mongodb.com/manual/installation`](https://docs.mongodb.com/manual/installation)。另一种无需安装开销的选择是使用 MongoDB Atlas 创建一个免费的托管 MongoDB 数据库。你需要在 [`www.mongodb.com/cloud/atlas/register`](https://www.mongodb.com/cloud/atlas/register) 注册。



在开始使用 Python 与 MongoDB 数据库交互之前，你需要安装 PyMongo，这是 MongoDB 的官方 Python 驱动程序。可以通过`pip`命令完成安装：

```
$ pip install pymongo
```

### 使用 Python 访问 MongoDB

使用 Python 操作 MongoDB 的第一步是通过 PyMongo 的`MongoClient`对象建立与数据库服务器的连接，如下所示：

```
> from pymongo import MongoClient
> client = MongoClient('connection_string')
```

连接字符串可以是 MongoDB 连接 URI，例如`mongodb://localhost:27017`。此连接字符串假设你已在本地系统上安装了 MongoDB。如果你使用的是 MongoDB Atlas，则需要使用 Atlas 提供的连接字符串。更多详情，请参阅 Atlas 文档中的“通过驱动程序连接”页面：[`docs.atlas.mongodb.com/driver-connection`](https://docs.atlas.mongodb.com/driver-connection)。你可能还想查看 MongoDB 文档中的“连接字符串 URI 格式”页面：[`docs.mongodb.com/manual/reference/connection-string`](https://docs.mongodb.com/manual/reference/connection-string)。

你也可以不使用连接字符串，而是将主机和端口作为`MongoClient()`构造函数的单独参数指定：

```
> client = MongoClient('localhost', 27017)
```

单个 MongoDB 实例可以支持多个数据库，因此一旦与服务器建立连接，你需要指定要使用的数据库。MongoDB 没有提供单独的命令来创建数据库，因此你使用相同的语法来创建新数据库和访问现有数据库。例如，要创建一个名为`sampledb`的数据库（或访问已存在的数据库），你可以使用以下类似字典的语法：

```
> db = client['sampledb']
```

或使用属性访问语法：

```
> db = client.sampledb
```

与关系型数据库不同，MongoDB 不将数据存储在表中。相反，文档被分组到*集合*中。创建或访问集合类似于创建或访问数据库：

```
> emps_collection = db['emps']
```

如果`emps`集合尚未创建，此命令将在`sampledb`数据库中创建它。然后，你可以使用`insert_one()`方法将文档插入集合中。在此示例中，你插入一个格式为字典的`emp`文档：

```
> emp = {"empno": 9001,
...         "empname": "Jeff Russell",
...         "orders": [2608, 2617, 2620]}
> result = emps_collection.insert_one(emp)
```

插入文档后，会自动为其添加一个`"_id"`字段。此字段的值被生成为在集合中唯一。你可以通过`insert_one()`返回对象的`inserted_id`字段访问该 ID：

```
> result.inserted_id
ObjectId('69y67385ei0b650d867ef236')
```

现在数据库中已有数据，如何查询它呢？最常见的查询类型可以使用`find_one()`执行，它返回一个匹配搜索条件的单个文档：

```
> emp = emps_collection.find_one({"empno": 9001})
> print(emp)
```

如你所见，`find_one()`不需要你使用文档的 ID（该 ID 在插入时自动添加）。相反，你可以查询特定元素，假设结果文档匹配这些元素。

结果将类似于：

```
{
 u'empno': 9001,
 u'_id': ObjectId('69y67385ei0b650d867ef236'),
 u'empname': u'Jeff Russell',
 u'orders': [2608, 2617, 2620]
}
```

## 总结

在本章中，你看到了在不同类型数据库（包括关系型和 NoSQL 数据库）之间移动数据的示例。你使用了 MySQL，这是最受欢迎的关系型数据库之一。然后你了解了 Redis，这是一种 NoSQL 解决方案，允许你高效地存储和检索键值对。你还探索了 MongoDB，它可以说是当今最受欢迎的 NoSQL 数据库，允许你以 Python 友好的方式处理类似 JSON 的文档。

# 6 聚合数据

![](img/chapterart.png)

为了从数据中获得最大的决策价值，你通常需要生成数据的聚合。*聚合*是收集数据的过程，以便可以将其以摘要形式呈现，按小计、总计、平均值或其他统计数据分组。本章探讨了 pandas 内置的聚合技术，并讨论了如何使用它们来分析数据。

聚合是获取大数据集概览的有效方式，使你能够回答关于数据值的问题。例如，大型零售企业可能希望根据品牌确定产品表现，或查看不同地区的销售总额。网站所有者可能希望根据访问者数量确定网站上最有吸引力的资源。气候学家可能需要根据每年平均晴天数确定一个地区阳光最充足的地方。

聚合可以通过收集特定数据值并以摘要格式呈现来回答此类问题。由于聚合基于相关数据簇呈现信息，因此它意味着首先按一个或多个属性对数据进行分组。对于大型零售商，这可能意味着按品牌分组数据，或者按地区和日期分组。

在接下来的示例中，你将看到在使用 pandas DataFrame 时，如何实现分组以及应用于每组行的*聚合函数*。聚合函数基于整组行返回单个结果行，从而为每组形成单个聚合摘要行。

## 要聚合的数据

为了了解聚合的工作原理，我们将创建一组示例 DataFrame，其中包含在线户外时尚零售商的销售数据。数据将包括订单号和日期等值；每个订单中购买物品的详细信息，如价格和数量；履行每个订单的员工；以及公司履行仓库的位置。在实际应用中，这些数据很可能存储在数据库中，你可以从 Python 代码中访问，如第 5 章所述。为简单起见，我们将从元组列表中将数据加载到 DataFrame 中。你可以从本书的 GitHub 仓库下载这些元组列表。

让我们从一些示例订单开始。名为`orders`的列表包含多个元组，每个元组代表一个订单。每个元组有三个字段：订单号、日期和履行订单的员工 ID：

```
orders = [
 (9423517, '2022-02-04', 9001),
 (4626232, '2022-02-04', 9003),
 (9423534, '2022-02-04', 9001),
 (9423679, '2022-02-05', 9002),
 (4626377, '2022-02-05', 9003),
 (4626412, '2022-02-05', 9004),
 (9423783, '2022-02-06', 9002),
 (4626490, '2022-02-06', 9004)
]
```

导入 pandas 并将列表加载到 DataFrame 中，如下所示：

```
import pandas as pd
df_orders = pd.DataFrame(orders, columns =['OrderNo', 'Date', 'Empno'])
```

订单详情（也称为*订单行*）通常存储在另一个数据容器中。在本例中，我们有一个名为`details`的元组列表，你将将其加载到另一个 DataFrame 中。每个元组代表订单的一行，字段对应于订单号、物品名称、品牌、价格和数量：



```
details = [
 (9423517, 'Jeans', 'Rip Curl', 87.0, 1),
 (9423517, 'Jacket', 'The North Face', 112.0, 1),
 (4626232, 'Socks', 'Vans', 15.0, 1),
 (4626232, 'Jeans', 'Quiksilver', 82.0, 1),
 (9423534, 'Socks', 'DC', 10.0, 2),
 (9423534, 'Socks', 'Quiksilver', 12.0, 2),
 (9423679, 'T-shirt', 'Patagonia', 35.0, 1),
 (4626377, 'Hoody', 'Animal', 44.0, 1),
 (4626377, 'Cargo Shorts', 'Animal', 38.0, 1),
 (4626412, 'Shirt', 'Volcom', 78.0, 1),
 (9423783, 'Boxer Shorts', 'Superdry', 30.0, 2),
 (9423783, 'Shorts', 'Globe', 26.0, 1),
 (4626490, 'Cargo Shorts', 'Billabong', 54.0, 1),
 (4626490, 'Sweater', 'Dickies', 56.0, 1)
]
# 将列表转换为 DataFrame
df_details = pd.DataFrame(details, columns =['OrderNo', 'Item', 'Brand', 'Price', 'Quantity'])
```

我们将把公司员工的信息存储在第三个 DataFrame 中。从另一个名为 `emps` 的元组列表创建它，该列表包含员工编号、姓名和地点：

```
emps = [
 (9001, 'Jeff Russell', 'LA'),
 (9002, 'Jane Boorman', 'San Francisco'),
 (9003, 'Tom Heints', 'NYC'),
 (9004, 'Maya Silver', 'Philadelphia')
]

df_emps = pd.DataFrame(emps, columns =['Empno', 'Empname', 'Location'])
```

最后，我们有一个名为 `locations` 的元组列表，其中包含每个仓库的城市和区域，你将把它存储在第四个 DataFrame 中：

```
locations = [
 ('LA', 'West'),
 ('San Francisco', 'West'),
 ('NYC', 'East'),
 ('Philadelphia', 'East')
]

df_locations = pd.DataFrame(locations, columns =['Location', 'Region'])
```

现在你已经将数据加载到 DataFrame 中，你可以用多种方式对其进行聚合，从而回答关于业务状况的各种问题。例如，你可能想查看不同区域的销售业绩，并按日期生成小计。为此，你首先需要将相关数据合并到一个 DataFrame 中。然后，你可以对数据进行分组，并对各组应用聚合函数。

## 合并 DataFrame

在获得所需的所有数据以进行所需的聚合之前，你通常需要从许多不同的容器中收集数据。我们的示例也不例外。即使是代表订单的数据也分布在两个不同的 DataFrame 中：`df_orders` 和 `df_details`。你的目标是生成按区域和日期划分的销售总额。你需要合并哪些 DataFrame，以及每个 DataFrame 中应包含哪些列？

由于你需要汇总销售数字，因此必须包含 `df_details` 中的 `Price` 和 `Quantity` 列。还必须包含 `df_orders` 中的 `Date` 列和 `df_locations` 中的 `Region` 列。这意味着你必须连接以下 DataFrame：`df_orders`、`df_details` 和 `df_locations`。

`df_orders` 和 `df_details` DataFrame 可以通过一次调用 pandas 的 `merge()` 方法直接连接，如下所示：

```
df_sales = df_orders.merge(df_details)
```

你基于 `OrderNo` 列连接 DataFrame。你不必显式指定这一点，因为 `OrderNo` 在两个 DataFrame 中都存在，因此默认被选中。新合并的 DataFrame 现在包含每个订单行的一条记录，就像 `df_details` 中一样，但添加了来自 `df_orders` 中相应记录的信息。要查看合并后的 DataFrame 中的记录，你可以简单地打印该 DataFrame：

```
print(df_sales)
```

`df_sales` 的内容将如下所示：

```
 OrderNo        Date  Empno          Item           Brand  Price  Quantity
0   9423517  2022-02-04   9001         Jeans        Rip Curl   87.0         1
1   9423517  2022-02-04   9001        Jacket  The North Face  112.0         1
2   4626232  2022-02-04   9003         Socks            Vans   15.0         1
3   4626232  2022-02-04   9003         Jeans      Quiksilver   82.0         1
4   9423534  2022-02-04   9001         Socks              DC   10.0         2
5   9423534  2022-02-04   9001         Socks      Quiksilver   12.0         2
6   9423679  2022-02-05   9002       T-shirt       Patagonia   35.0         1
7   4626377  2022-02-05   9003         Hoody          Animal   44.0         1
8   4626377  2022-02-05   9003  Cargo Shorts          Animal   38.0         1
9   4626412  2022-02-05   9004         Shirt          Volcom   78.0         1
10  9423783  2022-02-06   9002  Boxer Shorts        Superdry   30.0         2
11  9423783  2022-02-06   9002        Shorts           Globe   26.0         1
12  4626490  2022-02-06   9004  Cargo Shorts       Billabong   54.0         1
13  4626490  2022-02-06   9004       Sweater         Dickies   56.0         1
```

正如你在 `Quantity` 列中看到的，单个订单行中可能有多个商品。因此，你需要将 `Price` 和 `Quantity` 字段的值相乘，以计算订单行的总额。你可以将此乘法的结果存储在 DataFrame 的一个新字段中，如下所示：

```
df_sales['Total'] = df_sales['Price'] * df_sales['Quantity']
```

这会在现有的七列之外，为 DataFrame 添加一个 `Total` 列。你现在可以选择删除那些在生成按区域和日期划分的销售总额时不需要的列。在此阶段，你只需要保留 `Date`、`Total` 和 `Empno` 列。前两列显然对你的计算至关重要。我们稍后会讨论 `Empno` 的必要性。

要将 DataFrame 筛选到必要的列，请将列名列表传递给 DataFrame 的 `[]` 运算符，如下所示：

```
df_sales = df_sales[['Date','Empno','Total']]
```

你现在需要将刚刚创建的 `df_sales` DataFrame 与 `df_regions` DataFrame 连接起来。然而，你不能直接连接它们，因为它们没有任何共同的列。相反，你必须通过 `df_emps` DataFrame 来连接它们，该 DataFrame 与 `df_sales` 共享一列，与 `df_regions` 共享一列。具体来说，`df_sales` 和 `df_emps` 可以基于 `Empno` 列连接，这就是我们保留 `df_sales` 中该列的原因，而 `df_emps` 和 `df_locations` 可以基于 `Location` 列连接。使用 `merge()` 方法实现这些连接：

```
df_sales_emps = df_sales.merge(df_emps)
df_result = df_sales_emps.merge(df_locations)
```

打印此 `df_result` DataFrame 将如下所示：

```
 Date  Empno  Total       Empname       Location Region
0   2022-02-04   9001   87.0  Jeff Russell             LA   West
1   2022-02-04   9001  112.0  Jeff Russell             LA   West
2   2022-02-04   9001   20.0  Jeff Russell             LA   West
3   2022-02-04   9001   24.0  Jeff Russell             LA   West
4   2022-02-04   9003   15.0    Tom Heints            NYC   East
5   2022-02-04   9003   82.0    Tom Heints            NYC   East
6   2022-02-05   9003   44.0    Tom Heints            NYC   East
7   2022-02-05   9003   38.0    Tom Heints            NYC   East
8   2022-02-05   9002   35.0  Jane Boorman  San Francisco   West
9   2022-02-06   9002   60.0  Jane Boorman  San Francisco   West
10  2022-02-06   9002   26.0  Jane Boorman  San Francisco   West
11  2022-02-05   9004   78.0   Maya Silver   Philadelphia   East
12  2022-02-06   9004   54.0   Maya Silver   Philadelphia   East
13  2022-02-06   9004   56.0   Maya Silver   Philadelphia   East
```

再次，你可能想要删除不必要的列，只保留实际需要的列。这次你可以去掉 `Empno`、`Empname` 和 `Location` 列，只留下 `Date`、`Region` 和 `Total`：

```
df_result = df_result[['Date','Region','Total']]
```

现在 `df_result` 的内容显示如下：



```
 Date Region  Total
0   2022-02-04   West   87.0
1   2022-02-04   West  112.0
2   2022-02-04   West   20.0
3   2022-02-04   West   24.0
4   2022-02-04   East   15.0
5   2022-02-04   East   82.0
6   2022-02-05   East   44.0
7   2022-02-05   East   38.0
8   2022-02-05   West   35.0
9   2022-02-06   West   60.0
10  2022-02-06   West   26.0
11  2022-02-05   East   78.0
12  2022-02-06   East   54.0
13  2022-02-06   East   56.0
```
在不包含不必要列的情况下，`df_result` DataFrame 现在已形成理想格式，可用于按区域和日期汇总销售数据。

## 分组与聚合数据

要对数据执行聚合计算，必须先将其划分为相关组。pandas 的 `groupby()` 函数将 DataFrame 的数据拆分为子集，这些子集在一个或多个列上具有匹配的值。对于我们的示例，你可以使用 `groupby()` 将 `df_result` DataFrame 按日期和区域分组。然后，你可以对每个组应用 pandas 的 `sum()` 聚合函数。你可以在一行代码中同时执行这两个操作：

```python
df_date_region = df_result.groupby(['Date','Region']).sum()
```

首先按 `Date` 列分组。然后，在每个日期内，再按 `Region` 分组。`groupby()` 函数返回一个对象，你随后对其应用 `sum()` 聚合函数。该函数对数值列的值求和。在这个特定示例中，`sum()` 仅应用于 `Total` 列，因为这是 DataFrame 中唯一的数值列。（如果 DataFrame 有其他数值列，聚合函数也会应用于这些列。）最终你会得到以下 DataFrame：

```
 Total
Date       Region       
2022-02-04 East     97.0
           West    243.0
2022-02-05 East    160.0
           West     35.0
2022-02-06 East    110.0
           West     86.0
```

`Date` 和 `Region` 都是新 DataFrame 的索引列。它们共同构成一个*层次化索引*，也称为*多级索引*，或简称 *MultiIndex*。

MultiIndex 使得在 DataFrame 的二维结构中处理具有任意维度的数据成为可能，它使用多个列来唯一标识每一行。在我们的例子中，`df_date_region` DataFrame 可以被视为一个三维数据集，三个轴分别对应日期、区域和聚合值（每个轴代表相应的维度），如 表 6-1 所述。

| **轴** | **坐标** |
| --- | --- |
| 日期 | 2022-02-04, 2022-02-05, 2022-02-06 |
| 区域 | 西部, 东部 |
| 聚合 | 总计 |

表 6-1：`df_date_region` DataFrame 的三个维度

我们 DataFrame 的 MultiIndex 使我们能够编写查询来导航 DataFrame 的维度，按日期、区域或两者访问总计值。我们将能够唯一标识 DataFrame 的每一行，并访问不同数据组内的选定聚合值。

### 通过 MultiIndex 查看特定聚合

查看 DataFrame 中特定类别的信息是一个常见需求。例如，对于你刚刚创建的 `df_date_region` DataFrame，你可能需要仅获取某个日期的聚合销售数据，或者同时获取特定区域和特定日期的聚合销售数据。你可以使用 DataFrame 的索引（或 MultiIndex）来查找所需的聚合。

为了熟悉 MultiIndex 的使用，了解每个 MultiIndex 值在 Python 中的表示方式会很有帮助。你可以使用 `df_date_region` DataFrame 的 `index` 属性来实现：

```python
print(df_date_region.index)
```

`index` 属性返回 DataFrame 的所有索引值或行标签，无论该 DataFrame 具有简单索引还是 MultiIndex。以下是 `df_date_region` 的 MultiIndex 值：

```
MultiIndex([('2022-02-04', 'East'),
            ('2022-02-04', 'West'),
            ('2022-02-05', 'East'),
            ('2022-02-05', 'West'),
            ('2022-02-06', 'East'),
            ('2022-02-06', 'West')],
           names=['Date', 'Region'])
```

如你所见，每个 MultiIndex 值都是一个元组，你可以用它来访问 `Total` 字段中对应的销售数据。考虑到这一点，以下是如何访问特定日期和区域的总计数据：

```python
df_date_region❶ [df_date_region.index.isin(❷ [('2022-02-05', 'West')])]
```

你将表示所需 MultiIndex 的元组放入 `[]` 运算符 ❷ 中，并将其传递给 pandas 的 `index.isin()` 方法。该方法要求传递的参数是可迭代对象（列表或元组）、Series、DataFrame 或字典，这就是为什么你需要将所需的 MultiIndex 放在方括号中。该方法返回一个布尔数组，指示 DataFrame 索引值中的每个数据是否与你指定的索引值匹配：匹配为 `True`，否则为 `False`。在这个特定示例中，`isin()` 方法生成数组 `[False, False, False, True, False, False]`，这意味着第四个索引值匹配。

然后，你将布尔数组传递给 `[]` 运算符 ❶ 中的 `df_date_region` DataFrame，从而选择相应的销售数据，如下所示：

```
 Total
Date       Region       
2022-02-05 West     35.0
```

你不仅限于从 DataFrame 中检索单行。你可以将多个索引值传递给 `index.isin()` 以获取一组相应的销售数据，如下所示：

```python
df_date_region[df_date_region.index.isin([('2022-02-05', 'East'), ('2022-02-05', 'West')])]
```

这将从 `df_date_region` 中检索以下两行：

```
 Total
Date       Region       
2022-02-05 East    160.0
           West     35.0
```

尽管这个特定示例使用了两个相邻的索引，但你实际上可以按任意顺序将任何索引传递给 `index.isin()`，如下所示：

```python
df_date_region[df_date_region.index.isin([('2022-02-06', 'East'),
               ('2022-02-04', 'East'), ('2022-02-05', 'West')])]
```

检索到的行集将显示如下：

```
 Total
Date       Region       
2022-02-04 East     97.0
2022-02-05 West     35.0
2022-02-06 East    110.0
```

请注意，检索到的记录的顺序与 DataFrame 中记录的顺序一致，而不是你指定索引的顺序。

### 切片聚合值范围

就像你可以使用切片从列表中获取一系列值一样，你也可以使用它从 DataFrame 中提取一系列聚合值。在 `df_date_region` DataFrame 中，你可以通过提供两个元组来指定切片范围的起始和结束位置的 MultiIndex 键来实现。以下示例获取从 `2022-02-04` 到 `2022-02-05` 所有区域的聚合值范围。你只需将起始和结束 MultiIndex 键放在方括号中，用冒号分隔：

```python
df_date_region[('2022-02-04', 'East'):('2022-02-05', 'West')]
```

结果，你将得到以下 DataFrame 行：

```
 Total
Date       Region       
2022-02-04 East     97.0
           West    243.0
2022-02-05 East    160.0
           West     35.0
```

由于在这个特定示例中，你获取的是指定日期范围内所有区域的销售数据，因此你可以省略区域名称，只传递日期：

```python
df_date_region['2022-02-04':'2022-02-05']
```

这应该会给你与前面示例完全相同的结果。

### 在聚合级别内切片

你可能希望在层次化索引的不同级别内切片聚合数据。在我们的示例中，最高的聚合级别是 `Date` 级别，其下是 `Region` 级别。假设你需要获取特定日期切片的销售数据，选择 `Region` 级别的所有内容。你可以使用 Python 的 `slice()` 函数结合 DataFrame 的 `loc` 属性来实现，如下所示：




# 7 合并数据集

![](img/chapterart.png)

数据分散在多个容器中是很常见的。因此，你经常需要将不同的数据集合并成一个。在前面的章节中，你已经进行过一些合并操作，但在本章中，我们将更深入地探讨合并数据集的技术。

## 选择组中的所有行

除了辅助聚合之外，`groupby()` 函数还可以帮助你选择属于某个组的所有行。为此，`groupby()` 返回的对象提供了 `get_group()` 方法。其工作原理如下：

```python
group = df_result.groupby(['Date','Region'])
group.get_group(('2022-02-04','West'))
```

你将 `df_result` DataFrame 按 `Date` 和 `Region` 进行分组，将列名作为列表传递给 `groupby()`，就像你之前所做的那样。然后，你在生成的 GroupBy 对象上调用 `get_group()` 方法，并传递一个包含所需索引的元组。这将返回以下 DataFrame：

```
 Date Region  Total
0  2022-02-04   West   87.0
1  2022-02-04   West  112.0
2  2022-02-04   West   20.0
3  2022-02-04   West   24.0
```

如你所见，结果集并非聚合结果。相反，它包含了与指定日期和区域相关的所有订单行。

## 总结

你在本章中学到，聚合是收集数据并以汇总格式表达的过程。通常，这个过程涉及将数据分成组，然后为每组计算摘要。本章的示例展示了如何聚合 pandas DataFrame 中包含的数据，使用了 DataFrame 的方法和属性，如 `merge()`、`groupby()`、`sum()`、`index` 和 `loc`。你学会了利用 DataFrame 的分层索引（或称 MultiIndex）来对正在聚合的数据中的多级关系进行建模。你还学会了使用 MultiIndex 有选择地查看和切片聚合数据。

## 添加小计

除了添加总计之外，你可能还想为 DataFrame 中的每个日期添加小计，以便生成的 DataFrame 如下所示：

```
 Total
Date       Region       
2022-02-04 East     97.0
           West    243.0
           All     340.0
2022-02-05 East    160.0
           West     35.0
           All     195.0
2022-02-06 East    110.0
           West     86.0
           All     196.0
All        All     731.0
```

生成这个 DataFrame 需要几个步骤。首先，你按索引的 `Date` 级别对 DataFrame 进行分组。然后，你遍历生成的 GroupBy 对象，访问每个日期以及包含该日期区域和总计信息的一组行（称为 *子帧*）。接着，你选择每个子帧并将其附加到一个空的 DataFrame 中，同时附加一个相应的小计行。具体操作如下：

```python
❶ df_totals = pd.DataFrame()
for date, date_df in ❷ df_date_region.groupby(level=0):
❸ df_totals = df_totals.append(date_df)
❹ ps = date_df.sum(axis = 0)
❺ ps.name=(date,'All')
❻ df_totals = df_totals.append(ps)
```

你首先创建一个空的 DataFrame `df_totals` 来接收最终数据 ❶。然后，你创建一个 GroupBy 对象 ❷，将 `df_date_region` DataFrame 按其索引的最高层级（`level=0`，即 `Date` 列）进行分组，并进入一个 `for` 循环遍历 GroupBy 对象。每次迭代，你都会得到一个日期及其对应的子帧。你将子帧附加到 `df_totals` DataFrame ❸，然后创建一个包含子帧各行总和的 Series 形式的小计行 ❹。接下来，你用关联的日期和 `'All'`（表示所有区域）为该 Series 命名 ❺，然后将该 Series 附加到 `df_totals` DataFrame ❻。

最后，你将总计行附加到 DataFrame，如下所示：

```python
df_totals = df_totals.append(df_date_region_total.loc[('All','All')])
```

结果，你得到了一个 DataFrame，其中既包含每个日期的销售总和，也包含所有日期的总体总计。

## 添加总计

在聚合销售数据时，你最终可能想要计算总计，即所有其他销售值总和的总和，并将其添加到 DataFrame 中。在我们的示例中，由于所有总计都在单个 DataFrame `df_date_region` 中，你可以使用 pandas 的 `sum()` 方法来计算所有区域和所有日期的总销售额。该方法计算指定轴上的值的总和，如下所示：

```python
ps = df_date_region.sum(axis = 0)
print(ps)
```

这里，`sum()` 返回一个 pandas Series，其中包含 `df_date_region` DataFrame 中 `Total` 列的总和。请记住，在调用 `sum()` 时无需指定 `Total` 列，因为它会自动应用于任何数值数据。`ps` Series 的内容将如下所示：

```
Total    731.0
dtype: float64
```

要将新创建的 Series 附加到 `df_date_region` DataFrame，你必须先给它一个名称。这个名称将用作 DataFrame 中总计行的索引。因为 `df_date_region` DataFrame 中的索引键是元组，所以你也使用元组作为 Series 的名称：

```python
ps.name=('All','All')
```

元组中的第一个 `'All'` 对应于索引键的 `Date` 部分，第二个对应于 `Region` 索引键部分。现在你可以将 Series 附加到 DataFrame：

```python
df_date_region_total = df_date_region.append(ps)
```

如果你打印出新创建的 DataFrame，其内容将如下所示：

```
 Total
Date       Region       
2022-02-04 East     97.0
           West    243.0
2022-02-05 East    160.0
           West     35.0
2022-02-06 East    110.0
           West     86.0
All        All     731.0
```

你可以通过索引访问总计行，就像访问 DataFrame 中的任何其他行一样。这里，你将表示行索引的元组传递给 `index.isin()` 方法，如前所述：

```python
df_date_region_total[df_date_region_total.index.isin([('All', 'All')])]
```

这将给你总计行：

```
 Total
Date Region       
All  All     731.0
```

## 使用 `slice()` 进行切片

你在这里使用了两次 `slice()`。第一次，`slice()` 为最高聚合级别 `Date` 定义切片范围，生成指定开始和结束日期的 `slice` 对象。第二次调用 `slice()` 是针对 `Region` 级别（下一个较低的级别）。通过指定 `None`，你选择了 `Region` 级别的所有内容。在 `loc` 属性的 `[]` 运算符中，你还包含了一个逗号后跟一个冒号（`:`）。此语法指定你使用的是行标签而不是列标签。

结果集如下：

```
 Total
Date       Region       
2022-02-05 East    160.0
           West     35.0
2022-02-06 East    110.0
           West     86.0
```

在下一个示例中，你将 `slice(None)` 替换为 `slice('East')`，从而将检索的销售数据缩减为仅包含指定日期范围内 `East` 的行：

```python
df_date_region.loc[(slice('2022-02-05', '2022-02-06'), slice('East')), :]
```

这将检索以下行：

```
 Total
Date       Region       
2022-02-05 East    160.0
2022-02-06 East    110.0
```

你可以为 `Region` 级别指定一个范围，而不是单个值，就像你为 `Date` 级别指定范围一样。然而，在这个特定示例中，该范围只能以 `'East'` 开头，以 `'West'` 结尾，实现为 `slice('East','West')`。由于这是最大可能的范围，调用 `slice('East','West')` 将等于调用 `slice(None)`。

```python
df_date_region.loc[(slice('2022-02-05', '2022-02-06'), slice(None)), :]
```




在某些情况下，合并数据集可能仅仅是将一个数据集添加到另一个数据集的末尾。例如，金融分析师可能每周都会收到一批新的股票数据，需要将其添加到现有的股票数据集中。而在其他时候，你可能需要更有选择性地合并共享一个公共列的数据集，将它们连接成一个汇总数据集。例如，零售商可能希望将关于在线订单的通用数据与所订购商品的具体细节合并起来，正如你在第 6 章中看到的那样。无论哪种情况，一旦你合并了数据，就可以将其用于进一步分析。例如，你可以在合并后的数据集上运行一系列的过滤、分组或聚合操作。

正如你在前面章节中学到的，Python 中的数据集可以采用内置数据结构的形式，如列表、元组和字典，也可以使用第三方数据结构来组织，如 NumPy 数组或 pandas DataFrame。在后一种情况下，你拥有更丰富的工具集来合并数据，因此在需要满足某些连接条件时，你有更多的选择。然而，这并不意味着你无法有效地合并 Python 内置数据结构。本章将向你展示如何做到这一点，以及如何合并第三方数据结构。

## 合并内置数据结构

合并 Python 内置数据结构的语法非常简单。在本节中，你将看到如何使用`+`运算符合并列表或元组。然后，你将学习使用`**`运算符合并字典。你还将探索如何对元组列表执行连接、聚合和其他操作，本质上将它们视为数据库表，其中每个元组代表一行。

### 使用 + 合并列表和元组

合并两个或多个列表或两个或多个元组的最简单方法是使用`+`运算符。你只需编写一个将列表或元组相加的语句，就像将多个数字相加一样。当你需要将被合并结构中的元素放入一个新的单一结构中而不改变元素本身时，这种方法非常有效。这个过程通常被称为*连接*。

为了演示，我们将回到上一章介绍的在线时尚零售商的例子。假设一天中下的订单信息被收集在一个列表中，因此你每天都有一个列表。你可能有以下三个列表：

```
orders_2022_02_04 = [
 (9423517, '2022-02-04', 9001),
 (4626232, '2022-02-04', 9003),
 (9423534, '2022-02-04', 9001)
]
orders_2022_02_05 = [
 (9423679, '2022-02-05', 9002),
 (4626377, '2022-02-05', 9003),
 (4626412, '2022-02-05', 9004)
]
orders_2022_02_06 = [
 (9423783, '2022-02-06', 9002),
 (4626490, '2022-02-06', 9004)
]
```

为了进一步分析，你可能需要将这些列表合并成一个。`+`运算符使这变得简单；你只需将三个列表相加：

```
orders = orders_2022_02_04 + orders_2022_02_05 + orders_2022_02_06
```

生成的`orders`列表如下所示：

```
[
 (9423517, '2022-02-04', 9001),
 (4626232, '2022-02-04', 9003),
 (9423534, '2022-02-04', 9001),
 (9423679, '2022-02-05', 9002),
 (4626377, '2022-02-05', 9003),
 (4626412, '2022-02-05', 9004),
 (9423783, '2022-02-06', 9002),
 (4626490, '2022-02-06', 9004)
]
```

如你所见，来自三个原始列表的元素现在都出现在一个列表中，它们的顺序由你编写连接语句的顺序决定。在这个特定的例子中，被合并的列表的元素都是元组。然而，`+`运算符也适用于连接元素为任何类型的列表。因此，你同样可以轻松地合并整数列表、字符串列表、字典列表或任何其他类型的列表。

你可以使用相同的`+`语法来合并多个元组。但是，如果你尝试使用`+`来合并字典，你将得到一个`unsupported operand type(s)`错误。下一节将解释合并字典的正确语法。

### 使用 ** 合并字典

`**`运算符会拆分或解包一个字典，将其分解为单独的键值对。要将两个字典合并为一个，你可以用`**`解包两个字典，并将结果存储在一个新字典中。即使其中一个或两个字典具有层次结构，这也适用。在我们的零售商示例的背景下，考虑以下包含一些与订单相关的额外字段的字典：

```
extra_fields_9423517 = {
  'ShippingInstructions' : { 'name'   : 'John Silver',
                             'Phone' :  [{ 'type' : 'Office', 'number' : '809-123-9309' },
                                         { 'type' : 'Mobile', 'number' : '417-123-4567' }
                                        ]}
}
```

得益于有意义的键名，字典的嵌套结构一目了然。实际上，当处理层次数据结构时，通过键而不是位置访问数据的能力使得字典比列表更可取。

现在假设你有这个订单的其他字段在另一个字典中：

```
order_9423517 = {'OrderNo':9423517, 'Date':'2022-02-04', 'Empno':9001}
```

你的任务是将这些字典连接成一个包含两个原始字典所有键值对的单一字典。你可以按如下方式使用`**`运算符：

```
order_9423517 = {**order_9423517, **extra_fields_9423517}
```

你将要连接的字典放在花括号内，并在每个字典名称前加上`**`。`**`运算符将两个字典解包为它们的键值对，然后花括号将它们重新打包成一个单一的字典。现在`order_9423517`看起来像这样：

```
{
 'OrderNo': 9423517,
 'Date': '2022-02-04',
 'Empno': 9001,
 'ShippingInstructions': {'name': 'John Silver',
                          'Phone': [{'type': 'Office', 'number': '809-123-9309'},
                                    {'type': 'Mobile', 'number': '417-123-4567'}
                                   ]}
}
```

如你所见，原始字典中的所有元素都存在，并且它们的层次结构得到了保留。

### 合并两个结构中的对应行

你已经知道如何将几个列表合并成一个列表，而不改变这些列表的元素。在实践中，你通常还需要将两个或多个共享一个公共列的数据结构连接成一个单一结构，将这些数据结构中的对应行合并成一行。如果你的数据结构是 pandas DataFrame，你可以使用`join()`和`merge()`等方法，正如你在前面章节中看到的那样。然而，如果你的数据结构是包含元组“行”的列表，这些方法就不可用了。相反，你需要遍历列表并逐行连接。

为了说明，我们将把本章前面“使用 + 合并列表和元组”中创建的`orders`列表与第 6 章“要聚合的数据”中介绍的`details`列表连接起来。提醒一下，该列表如下所示：

```
details = [
 (9423517, 'Jeans', 'Rip Curl', 87.0, 1),
 (9423517, 'Jacket', 'The North Face', 112.0, 1),
 (4626232, 'Socks', 'Vans', 15.0, 1),
 (4626232, 'Jeans', 'Quiksilver', 82.0, 1),
 (9423534, 'Socks', 'DC', 10.0, 2),
 (9423534, 'Socks', 'Quiksilver', 12.0, 2),
 (9423679, 'T-shirt', 'Patagonia', 35.0, 1),
 (4626377, 'Hoody', 'Animal', 44.0, 1),
 (4626377, 'Cargo Shorts', 'Animal', 38.0, 1),
 (4626412, 'Shirt', 'Volcom', 78.0, 1),
 (9423783, 'Boxer Shorts', 'Superdry', 30.0, 2),
 (9423783, 'Shorts', 'Globe', 26.0, 1),
 (4626490, 'Cargo Shorts', 'Billabong', 54.0, 1),
 (4626490, 'Sweater', 'Dickies', 56.0, 1)
]
```



两个列表都包含元组，其中第一个元素是订单号。目标是找到订单号匹配的元组，将它们合并成一个元组，并将所有元组存储在一个列表中。具体操作如下：

```
❶ orders_details = []
❷ for o in orders:
  for d in details:
  ❸ if d[0] == o[0]:
      orders_details.append(o + ❹ d[1:])
```

首先，你创建一个空列表来接收合并后的元组❶。然后，你使用嵌套循环遍历列表❷，并使用`if`语句❸仅合并订单号匹配的元组。为了避免在合并并添加到`orders_details`列表的元组中重复出现订单号，你对每个`details`元组使用切片❹，获取除第一个字段（包含冗余订单号）之外的所有字段。

查看这段代码，你可能会想，是否可以用更优雅的方式将其实现为单行代码。确实，在列表推导式的帮助下，你可以通过以下方式实现相同的结果：

```
orders_details =  [[o for o in orders if d[0] == o[0]][0] + d[1:] for d in details]
```

在外层列表推导式中，你遍历`details`列表中的元组。在内层列表推导式中，你找到`orders`列表中订单号与当前`details`元组匹配的元组。由于`details`中的每个订单行在`orders`中应该只有一个匹配的元组，因此内层列表推导式应该生成一个包含单个元素（代表一个订单的元组）的列表。所以，你使用`[0]`运算符获取内层列表推导式的第一个元素，然后使用`+`运算符将这个订单的元组与`details`中对应的元组连接起来，并通过`[1:]`排除冗余的订单号。

无论你是通过列表推导式还是如前所述使用两个`for`循环创建`orders_details`，生成的列表都将如下所示：

```
[
 (9423517, '2022-02-04', 9001, 'Jeans', 'Rip Curl', 87.0, 1),
 (9423517, '2022-02-04', 9001, 'Jacket', 'The North Face', 112.0, 1),
 (4626232, '2022-02-04', 9003, 'Socks', 'Vans', 15.0, 1),
 (4626232, '2022-02-04', 9003, 'Jeans', 'Quiksilver', 82.0, 1),
 (9423534, '2022-02-04', 9001, 'Socks', 'DC', 10.0, 2),
 (9423534, '2022-02-04', 9001, 'Socks', 'Quiksilver', 12.0, 2),
 (9423679, '2022-02-05', 9002, 'T-shirt', 'Patagonia', 35.0, 1),
 (4626377, '2022-02-05', 9003, 'Hoody', 'Animal', 44.0, 1),
 (4626377, '2022-02-05', 9003, 'Cargo Shorts', 'Animal', 38.0, 1),
 (4626412, '2022-02-05', 9004, 'Shirt', 'Volcom', 78.0, 1),
 (9423783, '2022-02-06', 9002, 'Boxer Shorts', 'Superdry', 30.0, 2),
 (9423783, '2022-02-06', 9002, 'Shorts', 'Globe', 26.0, 1),
 (4626490, '2022-02-06', 9004, 'Cargo Shorts', 'Billabong', 54.0, 1),
 (4626490, '2022-02-06', 9004, 'Sweater', 'Dickies', 56.0, 1)
]
```

该列表包含`details`列表中的所有元组，并且每个元组还包含来自`orders`列表中对应元组的附加信息。

### 为列表实现不同类型的连接

你在上一节执行的操作是标准的一对多连接：`details`中的每个订单行在`orders`中都有一个匹配的订单，而`orders`中的每个订单在`details`中有一个或多个订单行。然而，在实践中，被连接的两个数据集中可能有一个或两个都包含在另一个数据集中没有匹配行的行。为了处理这些情况，你必须能够执行等同于我们在第 3 章讨论的各种数据库风格连接的操作：左连接、右连接、内连接和外连接。

例如，`details`列表可能包含在`orders`列表中找不到的订单行。一种可能的情况是，你按某个日期范围筛选了`orders`；由于`details`不包含日期字段，你无法相应地筛选`details`列表。为了模拟这种情况，向`details`列表添加一个引用不在`orders`中的订单的新行：

```
details.append((4626592, 'Shorts', 'Protest', 48.0, 1))
```

如果你现在尝试像之前那样生成`orders_details`列表：

```
orders_details = [[o for o in orders if d[0] == o][0] + d[1:] for d in details]
```

你将得到以下错误：

```
IndexError: list index out of range
```

问题出现在你处理`details`列表中不匹配的订单号，并尝试检索相应内层列表推导式的第一个元素时。由于该订单号不在`orders`列表中，因此不存在这样的元素。一种解决方法是在外层列表推导式中的`for d in details`循环后添加一个`if`子句，检查`details`行中的订单号是否能在`orders`的任何行中找到，如下所示：

```
orders_details = [[o for o in orders if d[0] in o][0] + d[1:] for d in details
                ❶ if d[0] in [o[0] for o in orders]]
```

你通过排除任何在`orders`列表中没有匹配行的`details`行来消除问题，该检查在`for d in details`循环后的`if`子句中实现❶。因此，此处显示的列表推导式实现的是内连接。

但如果你想将所有`details`行都包含在生成的`orders_details`列表中呢？例如，你可能希望这样做，以便汇总所有订单的总额，而不仅仅是当前订单列表（假设已按日期筛选）中的那些订单。然后，你可能希望汇总当前`orders`列表中*存在*的订单总额，并进行比较。

在这种情况下，你想实现的是右连接，假设`orders`列表在关系的左侧，`details`列表在右侧。回想一下，右连接返回右侧数据集的所有行以及左侧数据集的匹配行。按如下方式更新之前的列表推导式：

```
orders_details_right = [[o for o in orders if d[0] in o][0] + d[1:] if d[0] in [o[0] for o
                        in orders] ❶ else (d[0], None, None) + d[1:] for d in details]
```

这里，你为分配给`for d in details`循环的`if`子句添加了一个`else`子句❶。这个`else`子句适用于任何在`orders`中没有匹配行的`details`行。它创建一个包含订单号加上两个`None`条目（以替代缺失的`orders`字段）的新元组，并将该元组与`details`中的行连接起来，生成一个与其他所有行结构相同的行。因此，生成的数据集将包含所有匹配行以及在`orders`中没有匹配行的`details`行：

```
[
 --snip--
 (4626490, '2022-02-06', 9004, 'Sweater', 'Dickies', 56.0, 1),
 (4626592, None, None, 'Shorts', 'Protest', 48.0, 1)
]
```

现在你有了`orders_details_right`列表（`orders`和`details`列表的右连接），你可以汇总所有订单，并将结果与仅包含`orders`列表中订单的总额进行比较。你使用 Python 内置的`sum()`函数计算所有订单的总额：

```
sum(pr*qt for _, _, _, _, _, pr, qt in orders_details_right)
```

传递给`sum()`的`for`循环与列表推导式中使用的循环有些相似，因为它允许你在每次循环迭代中只获取必要的元素。在这个特定示例中，每次迭代你需要找到的是`pr*qt`，即当前元组中价格和数量值的乘积。由于你实际上对每个元组的其他值不感兴趣，因此在`for`关键字后的子句中使用`_`占位符来表示它们。

如果你遵循了本章到目前为止介绍的步骤，前面的调用将返回：

```
779.0
```

你可以使用修改后的`sum()`调用来计算仅包含在`orders`列表中的订单总额：

```
sum(pr*qt for _, dt, _, _, _, pr, qt in orders_details_right ❶ if dt != None)
```



在此处，你向循环中添加了一个`if`子句，以过滤掉不在`orders`列表中的订单❶。你忽略了日期（`dt`）字段包含`None`的行，这表明该行的订单信息未从`orders`中检索到。生成的总和将是：

```
731.0
```

## 连接 NumPy 数组

与列表不同，你不能使用`+`运算符来连接 NumPy 数组。这是因为，正如第 3 章所讨论的，NumPy 将`+`运算符保留用于对多个数组执行逐元素加法操作。要连接两个 NumPy 数组，你需要改用`numpy.concatenate()`函数。

为了演示，我们将使用第 3 章“创建 NumPy 数组”中的`base_salary`数组，该数组是如下创建的（这里，我们称其为`base_salary1`）：

```python
import numpy as np
jeff_salary = [2700,3000,3000]
nick_salary = [2600,2800,2800]
tom_salary = [2300,2500,2500]
base_salary1 = np.array([jeff_salary, nick_salary, tom_salary])
```

回想一下，数组中的每一行包含特定员工三个月的基本工资数据。现在假设你有另外两名员工的工资信息在另一个数组`base_salary2`中：

```python
maya_salary = [2200,2400,2400]
john_salary = [2500,2700,2700]
base_salary2 = np.array([maya_salary, john_salary])
```

你想将所有五名员工的工资信息存储在同一个数组中。为此，你可以使用`numpy.concatenate()`连接`base_salary1`和`base_salary2`，如下所示：

```python
base_salary = np.concatenate((base_salary1, base_salary2), axis=0)
```

第一个参数是一个包含要连接的数组的元组。第二个参数`axis`至关重要：它指定数组应该水平连接还是垂直连接，换句话说，第二个数组是作为新行还是新列添加。第一个轴（`axis` 0）是垂直方向的。因此，`axis=0`指示`concatenate()`函数将`base_salary2`的行追加到`base_salary1`的行下方。结果数组将如下所示：

```
[[2700 3000 3000]
 [2600 2800 2800]
 [2300 2500 2500],
 [2200 2400 2400],
 [2500 2700 2700]]
```

现在想象下个月的工资信息已经到了。你可能会将这些新数字放入另一个 NumPy 数组中，如下所示：

```python
new_month_salary = np.array([[3000],[2900],[2500],[2500],[2700]])
```

如果你打印该数组，你将看到以下输出：

```
[[3000]
 [2900]
 [2500]
 [2500]
 [2700]]
```

你需要将这个`new_month_salary`数组作为额外的一列添加到`base_salary`数组中。假设两个数组中员工的顺序相同，你可以使用`concatenate()`来完成此操作，如下所示：

```python
base_salary = np.concatenate((base_salary, new_month_salary), axis=1)
```

由于`axis` 1 是水平跨越列的，`axis=1`指示`concatenate()`函数将`new_month_salary`数组作为一列追加到`base_salary`数组列的右侧。现在`base_salary`将如下所示：

```
[[2700 3000 3000 3000]
 [2600 2800 2800 2900]
 [2300 2500 2500 2500]
 [2200 2400 2400 2500]
 [2500 2700 2700 2700]]
```

## 组合 pandas 数据结构

在第 3 章中，我们介绍了一些组合 pandas 数据结构的基本技术。你看到了如何将`Series`对象组合成`DataFrame`，以及如何根据索引连接两个`DataFrame`的示例。你还了解了在将两个`DataFrame`合并为一个时，通过向 pandas 的`join()`或`merge()`方法传递`how`参数可以创建的不同类型的连接。在本节中，你将看到更多使用此参数创建非默认`DataFrame`连接（例如右连接）的示例。然而，在此之前，你将学习如何沿特定轴连接两个`DataFrame`。

### 连接 DataFrames

与 NumPy 数组类似，你可能需要沿特定轴连接两个`DataFrame`，将一个`DataFrame`的行或列追加到另一个`DataFrame`。本节中的示例展示了如何使用 pandas 的`concat()`函数来完成此操作。在继续示例之前，你需要创建两个要连接的`DataFrame`。

使用本章前面的`jeff_salary`、`nick_salary`和`tom_salary`列表，你可以使用字典创建一个`DataFrame`，如下所示：

```python
import pandas as pd
salary_df1 = pd.DataFrame(
    {'jeff': jeff_salary,
     'nick': nick_salary,
     'tom': tom_salary
    }) 
```

每个列表成为字典中的一个值，而字典又成为新`DataFrame`中的一列。字典的键（即相应的员工名称）成为列标签。`DataFrame`的每一行包含单个月份的所有工资数据。默认情况下，行是按数字索引的，但按月份索引会更有意义。你可以如下更新索引：

```python
salary_df1.index = ['June', 'July', 'August']
```

`salary_df1` `DataFrame`现在将如下所示：

```
 jeff  nick   tom
June    2700  2600  2300
July    3000  2800  2500
August  3000  2800  2500
```

你可能会发现将员工的工资数据视为行而不是列更方便。你可以使用`DataFrame`的`T`属性进行此更改，这是`DataFrame.transpose()`方法的简写：

```python
salary_df1 = salary_df1.T
```

此语句*转置*了`DataFrame`，将其列变为行，反之亦然。`DataFrame`现在按员工名称索引，如下所示：

```
 June  July  August
jeff  2700  3000    3000
nick  2600  2800    2800
tom   2300  2500    2500
```

现在你需要创建另一个具有相同列的`DataFrame`，以便与`salary_df1`连接。按照连接 NumPy 数组的示例，这里你创建一个包含另外两名员工工资数据的`DataFrame`：

```python
salary_df2 = pd.DataFrame(
    {'maya': maya_salary,
     'john': john_salary
    },
    index = ['June', 'July', 'August']
).T 
```

你创建`DataFrame`、设置索引并转置行和列，所有这些都在一个语句中完成。新创建的`DataFrame`将如下所示：

```
 June  July  August
maya  2200  2400    2400
john  2500  2700    2700
```

现在你已经创建了两个`DataFrame`，可以准备连接它们了。

#### 沿轴 0 连接

pandas 的`concat()`函数沿某个轴连接 pandas 对象。默认情况下，此函数使用`axis` 0，这意味着参数列表中第二个出现的`DataFrame`的行将被追加到第一个出现的`DataFrame`的行下方。因此，要以这种方式连接`salary_df1`和`salary_df2` `DataFrame`，你可以在不显式传递`axis`参数的情况下调用`concat()`。你所要做的就是在方括号内指定`DataFrame`的名称：

```python
salary_df = pd.concat([salary_df1, salary_df2])
```

这将生成以下`DataFrame`：

```
 June  July  August
jeff  2700  3000    3000
nick  2600  2800    2800
tom   2300  2500    2500
maya  2200  2400    2400
john  2500  2700    2700
```

如你所见，第二个`DataFrame`中的`maya`和`john`行已被添加到第一个`DataFrame`的行下方。

#### 沿轴 1 连接

当沿`axis` 1 连接时，`concat()`函数会将第二个`DataFrame`的列追加到第一个`DataFrame`列的右侧。为了说明这一点，你可以使用上一节中的`salary_df`作为第一个`DataFrame`。对于第二个`DataFrame`，创建以下结构，其中包含另外两个月的工资数据：

```python
salary_df3 = pd.DataFrame(
    {'September': [3000,2800,2500,2400,2700],
     'October': [3200,3000,2700,2500,2900]
    },
    index = ['jeff', 'nick', 'tom', 'maya', 'john']
)
```

现在调用`concat()`，传入两个`DataFrame`并指定`axis=1`以确保连接是水平的：

```python
salary_df = pd.concat([salary_df, salary_df3], axis=1)
```

结果`DataFrame`将如下所示：



```
  六月  七月  八月  九月  十月
jeff  2700  3000  3000  3000  3200
nick  2600  2800  2800  2800  3000
tom   2300  2500  2500  2500  2700
maya  2200  2400  2400  2400  2500
john  2500  2700  2700  2700  2900
```

第二个 DataFrame 的薪资数据会作为新列出现在第一个 DataFrame 薪资数据的右侧。

### 从 DataFrame 中删除列/行

合并 DataFrame 后，你可能需要删除一些不必要的行或列。例如，假设你想从 `salary_df` DataFrame 中删除 `September` 和 `October` 列。你可以使用 `DataFrame.drop()` 方法来实现，如下所示：

```python
salary_df = salary_df.drop(['September', 'October'], axis=1)
```

第一个参数接受要从 DataFrame 中删除的列或行的名称。然后你使用 `axis` 参数来指定它们是行还是列。在这个例子中，你正在删除列，因为 `axis` 被设置为 `1`。

使用 `drop()` 时，你不仅可以删除 DataFrame 的最后几列/行。你可以传入要删除的任意列或行的列表，如下所示：

```python
salary_df = salary_df.drop(['nick', 'maya'], axis=0)
```

执行完上述两个操作后，`salary_df` 将如下所示：

```
  六月  七月  八月
jeff  2700  3000  3000
tom   2300  2500  2500
john  2500  2700  2700
```

你已经删除了九月和十月的列，以及 Nick 和 Maya 的行。

### 使用分层索引连接 DataFrame

到目前为止，你已经看到了使用简单索引连接 DataFrame 的例子。现在让我们考虑如何连接具有 MultiIndex 的 DataFrame。以下示例使用了第 6 章“分组和聚合数据”中介绍的 `df_date_region` DataFrame。该 DataFrame 是经过一系列连续操作后创建的，如下所示：

```
          Total
Date       Region       
2022-02-04 East     97.0
           West    243.0
2022-02-05 East    160.0
           West     35.0
2022-02-06 East    110.0
           West     86.0
```

要重新创建这个 DataFrame，你不必遵循第 6 章的步骤。相反，执行以下语句：

```python
df_date_region1 = pd.DataFrame(
 [      
  ('2022-02-04', 'East', 97.0),
  ('2022-02-04', 'West', 243.0),
  ('2022-02-05', 'East', 160.0),
  ('2022-02-05', 'West', 35.0),
  ('2022-02-06', 'East', 110.0),
  ('2022-02-06', 'West', 86.0)
 ],
 columns =['Date', 'Region', 'Total']).set_index(['Date','Region'])
```

现在你需要另一个同样以 `Date` 和 `Region` 为索引的 DataFrame。像这样创建它：

```python
df_date_region2 = pd.DataFrame(
 [      
  ('2022-02-04', 'South', 114.0),
  ('2022-02-05', 'South', 325.0),
  ('2022-02-06', 'South', 212.0)
 ],
 columns =['Date', 'Region', 'Total']).set_index(['Date','Region'])
```

第二个 DataFrame 具有与第一个相同的三个日期，但包含了一个新区域 `South` 的数据。连接这两个 DataFrame 的挑战在于保持结果按日期排序，而不是简单地将第二个 DataFrame 追加到第一个下面。你可以这样做：

```python
df_date_region = pd.concat([df_date_region1,
            df_date_region2]).sort_index(level=['Date','Region'])
```

你从一个 `concat()` 调用开始，它看起来与连接具有单列索引的 DataFrame 时相同。你指定了要合并的 DataFrame，并且由于你省略了 `axis` 参数，它们将默认垂直连接。为了按日期和区域对结果 DataFrame 中的行进行排序，你随后需要调用 `sort_index()` 方法。结果，你将得到以下 DataFrame：

```
          Total
Date       Region       
2022-02-04 East     97.0
           South   114.0
           West    243.0
2022-02-05 East    160.0
           South   325.0
           West     35.0
2022-02-06 East    110.0
           South   212.0
           West     86.0
```

如你所见，第二个 DataFrame 的行已经被整合到第一个 DataFrame 的行中，保持了按日期的顶层分组。

### 连接两个 DataFrame

当你连接两个 DataFrame 时，你是将一个数据集中的每一行与另一个数据集中匹配的行组合起来，而不是简单地将一个 DataFrame 的行或列追加到另一个的下方或旁边。要回顾连接 DataFrame 的基础知识，请回顾第 3 章的“合并 DataFrame”，其中涵盖了你可以实现的不同类型的连接。在本节中，你将超越第 3 章所学的内容，实现一个右连接和一个基于多对多关系的连接。

#### 实现右连接

右连接获取第二个 DataFrame 的所有行，并将它们与第一个 DataFrame 中任何匹配的行组合起来。正如你将看到的，这种类型的连接可能导致结果 DataFrame 中的一些行具有未定义的字段，这可能会带来意想不到的挑战。

为了演示，你将对第 6 章介绍的 `orders` 和 `details` 列表创建的 `df_orders` 和 `df_details` DataFrame 执行右连接，这些列表在本章开头部分的示例中使用过。从这些列表创建 DataFrame，如下所示：

```python
import pandas as pd
df_orders = pd.DataFrame(orders, columns =['OrderNo', 'Date', 'Empno'])
df_details = pd.DataFrame(details, columns =['OrderNo', 'Item', 'Brand',
                                             'Price', 'Quantity'])
```

回想一下，原始 `details` 列表中的每一行在 `orders` 列表中都有匹配的行。因此，`df_details` 和 `df_orders` DataFrame 也是如此。为了正确演示右连接，你需要向 `df_details` 添加一个或多个在 `df_orders` 中没有匹配项的新行。你可以使用 `DataFrame.append()` 方法添加一行，该方法接受要追加的行作为字典或 Series。

如果你在本章前面的“为列表实现不同类型的连接”示例中跟着操作，你已经将以下行添加到了 `details` 列表中，因此它应该已经出现在 `df_details` DataFrame 中。在这种情况下，你可以忽略以下追加操作。否则，将此行作为字典追加到 `df_details`。请注意，新行的 `OrderNo` 字段的值在 `df_orders` DataFrame 的 `OrderNo` 列的值中找不到：

```python
df_details = df_details.append(
  {'OrderNo': 4626592,
   'Item': 'Shorts',
   'Brand': 'Protest',
   'Price': 48.0,
   'Quantity': 1
  },
  ignore_index = True
)
```

你必须将 `ignore_index` 参数设置为 `True`，否则你将无法将字典追加到 DataFrame。将此参数设置为 `True` 还会重置 DataFrame 的索引，为行保持连续的索引值（`0, 1, ...`）。

接下来，你使用 `merge()` 方法连接 `df_orders` 和 `df_details` DataFrame。如第 3 章所述，`merge()` 提供了一种方便的方式来连接两个具有公共列的 DataFrame：

```python
df_orders_details_right = df_orders.merge(df_details, how='right',
                  left_on='OrderNo', right_on='OrderNo')
```

你使用 `how` 参数来指定连接类型——在这个例子中，是右连接。使用 `left_on` 和 `right_on` 参数，你分别指定要从 `df_orders` 和 `df_details` DataFrame 连接的列。

结果 DataFrame 将如下所示：




# 8 创建可视化

```
 OrderNo        Date   Empno          Item           Brand  Price  Quantity
0   9423517  2022-02-04  9001.0         Jeans        Rip Curl   87.0         1
1   9423517  2022-02-04  9001.0        Jacket  The North Face  112.0         1
2   4626232  2022-02-04  9003.0         Socks            Vans   15.0         1
3   4626232  2022-02-04  9003.0         Jeans      Quiksilver   82.0         1
4   9423534  2022-02-04  9001.0         Socks              DC   10.0         2
5   9423534  2022-02-04  9001.0         Socks      Quiksilver   12.0         2
6   9423679  2022-02-05  9002.0       T-shirt       Patagonia   35.0         1
7   4626377  2022-02-05  9003.0         Hoody          Animal   44.0         1
8   4626377  2022-02-05  9003.0  Cargo Shorts          Animal   38.0         1
9   4626412  2022-02-05  9004.0         Shirt          Volcom   78.0         1
10  9423783  2022-02-06  9002.0  Boxer Shorts        Superdry   30.0         2
11  9423783  2022-02-06  9002.0        Shorts           Globe   26.0         1
12  4626490  2022-02-06  9004.0  Cargo Shorts       Billabong   54.0         1
13  4626490  2022-02-06  9004.0       Sweater         Dickies   56.0         1
14  4626592         NaN     NaN        Shorts         Protest   48.0         1
```

由于新追加到 `df_details` 的行在 `df_orders` 中没有匹配的行，因此结果 DataFrame 中对应的行在 `Date` 和 `Empno` 字段中包含 `NaN`（默认的缺失值标记）。然而，这会导致一个问题：`NaN` 无法存储在整数列中，因此当插入 `NaN` 时，pandas 会自动将整数列转换为浮点数列。因此，`Empno` 列中的值已被转换为浮点数。你可以使用 `df_orders_details_right` DataFrame 的 `dtypes` 属性来确认这一点，该属性显示了每列的类型：

```
print(df_orders_details_right.dtypes)
```

这将给你以下输出：

```
OrderNo       int64
Date         object
Empno       float64
Item         object
Brand        object
Price       float64
Quantity      int64
dtype: object
```

如你所见，`Empno` 列的类型是 `float64`。如果你同样检查 `df_orders` 的 `dtypes` 属性，你会看到 `Empno` 列最初是 `int64` 类型。

显然，这种从整数到浮点数的转换不是理想的行为：员工编号不应该有小数点！有没有办法将 `Empno` 列转换回整数？一种解决方法是将此列中的 `NaN` 替换为某个整数值，比如 `0`。只要 `0` 不是任何人的员工 ID，这种替换就是完全可以接受的。以下是实现此更改的方法：

```
df_orders_details_right = df_orders_details_right.fillna({'Empno':0}).astype({'Empno':'int64'})
```

你使用 DataFrame 的 `fillna()` 方法，该方法将指定列中的 `NaN` 替换为指定的值。列和替换值被定义为一个字典。在这个特定示例中，你将 `Empno` 列中的 NaN 替换为 `0`。然后，你使用 `astype()` 方法将列的类型转换为 `int64`。同样，列和新类型在字典中指定为键值对。

你最终得到以下 DataFrame：

```
 OrderNo        Date  Empno          Item           Brand  Price  Quantity
0   9423517  2022-02-04   9001         Jeans        Rip Curl   87.0         1
1   9423517  2022-02-04   9001        Jacket  The North Face  112.0         1
--snip--
14  4626592         NaN      0        Shorts         Protest   48.0         1
```

`Empno` 列中的 `NaN` 已经变成了 `0`，员工编号再次以整数形式出现。不再有烦人的小数点了！

## 实现多对多连接

可以在数据集之间建立多对多连接，其中每个数据集中的一行可能与另一个数据集中的多行相关。例如，假设你有两个分别包含书籍和作者的数据集。作者数据集中的每条记录都可以链接到书籍数据集中的一条或多条记录，而书籍数据集中的每条记录也可以链接到作者数据集中的一条或多条记录。

通常，你使用*关联表*（也称为*匹配表*）来连接具有多对多关系的数据集。此表通过引用每个数据集的主键将两个（或更多）数据集映射在一起。关联表与每个数据集都具有一对多关系，并充当它们之间的中介，允许它们被合并。

要了解如何通过匹配表实现多对多连接，请按如下方式创建一个 `books` DataFrame 和一个 `authors` DataFrame：

```
import pandas as pd
books = pd.DataFrame({'book_id': ['b1', 'b2', 'b3'],
                      'title': ['Beautiful Coding', 'Python for Web
                                 Development', 'Pythonic Thinking'],
                      'topic': ['programming', 'Python, Web', 'Python']})
authors = pd.DataFrame({'author_id': ['jsn', 'tri', 'wsn'],
                        'author': ['Johnson', 'Treloni', 'Willson']})
```

`books` DataFrame 包含三本书，每本书都有一个唯一的 `book_id`，而 `authors` DataFrame 包含三位作者，每位作者都有一个唯一的 `author_id`。现在创建第三个 DataFrame `matching`，它将作为关联表，将每本书与其各自的作者连接起来，反之亦然：

```
matching = pd.DataFrame({'author_id': ['jsn', 'jsn','tri', 'wsn'],
                           'book_id': ['b1', 'b2', 'b2', 'b3']})
```

`matching` DataFrame 有两列：一列对应作者 ID，一列对应书籍 ID。与其他两个 DataFrame 不同，`matching` 中的每一行不仅仅代表单个作者或单本书。相反，它包含关于一个特定作者和一个特定书籍之间*关系*的信息。该 DataFrame 如下所示：

```
 author_id book_id
0       jsn      b1
1       jsn      b2
2       tri      b2
3       wsn      b3
```

第一行和第二行都引用了 `jsn` 的 `author_id`，表明 Johnson 是两本不同书籍的作者。同样，第二行和第三行都引用了 `b2` 的 `book_id`，表明 *Python for Web Development* 有两位作者。

现在你可以通过 `matching` 在 `authors` 和 `books` 数据集之间创建多对多连接，如下所示：

```
authorship = books.merge(matching).merge(authors)[['title','topic','author']]
```

该操作实际上由两个使用 `merge()` 方法的独立连接组成。首先，你根据各自的 `book_id` 列连接 `books` 和 `matching` DataFrame。然后，你根据 `author_id` 列将第一次连接的结果与 `authors` DataFrame 连接。这两个都是简单的一对多连接，但它们共同产生了一个新的 DataFrame，展示了 `books` 和 `authors` 数据集之间的多对多关系。你过滤 DataFrame 以仅包含 `title`、`topic` 和 `author` 列，因此结果如下所示：

```
 title        topic   author
0            Beautiful Coding  programming  Johnson
1  Python for Web Development  Python, Web  Johnson
2  Python for Web Development  Python, Web  Treloni
3           Pythonic Thinking       Python  Willson
```

如你所见，Johnson 被列出了两次，作为 *Beautiful Coding* 和 *Python for Web Development* 的作者，而 *Python for Web Development* 也被列出了两次，分别对应其两位作者。

## 总结

在本章中，你研究了以内置数据结构（如列表）或第三方数据结构（如 NumPy 数组和 pandas DataFrame）形式呈现的数据集的不同组合方式。你学会了连接数据集，将一个数据集的列或行追加到另一个数据集。你还学会了连接数据集，合并它们的匹配行。




![](img/chapterart.png)

与原始数字相比，数据以可视化形式呈现时能让人看得更清楚。例如，你可能想创建一个折线图来绘制股票价格随时间的变化。或者，你可以使用直方图来跟踪网站文章的每日浏览量，从而了解读者的兴趣。诸如此类的可视化图表能帮助你立即识别数据中的趋势。

本章概述了最常见的数据可视化类型，并介绍了如何使用流行的 Python 绘图库 Matplotlib 来创建它们。你还将学习如何将 Matplotlib 与 pandas 集成，以及如何使用 Matplotlib 和 Cartopy 库创建地图。

## 常见的可视化图表

有多种图表类型可用于数据可视化，包括折线图、柱状图、饼图和直方图。在本节中，我们将讨论这些常见的可视化图表，并探讨每种图表的典型用例。

### 折线图

*折线图*，也称为*线形图*，在需要说明数据随时间变化的趋势时非常有用。在折线图中，你将数据集的时间戳列放在 x 轴上，将一个或多个数值列放在 y 轴上。

假设有一个网站，用户可以在上面查看不同的文章。你可以为某篇文章创建一个图表，其中 x 轴绘制一系列日期，y 轴显示该文章每天的浏览次数。如图 8-1 所示。

![一张折线图，x 轴标注日期，y 轴显示文章浏览量。](img/f08001.png)

图 8-1：显示文章浏览量随时间变化的折线图

你可以在一个折线图中叠加多个参数的数据，以说明它们之间的相关性，每个参数的数据用不同颜色的线条绘制。例如，图 8-2 在文章每日浏览量之上，叠加了网站的每日独立访客数。

![与图 8-1 相同的折线图，但添加了第二条线以显示每日独立访客数。两条线的形状大致相同。](img/f08002.png)

图 8-2：显示不同参数之间关系的折线图

此折线图的左侧 y 轴显示文章浏览量，而右侧 y 轴显示独立访客数。通过叠加这两个参数的数据，可以直观地看出文章浏览量和独立访客数之间存在普遍的相关性。

### 柱状图

*柱状图*，也称为*条形图*或*列状图*，使用矩形条来显示分类数据，条的高度与其所代表的值成比例，从而便于进行类别间的比较。例如，考虑以下数据，它们代表一家公司按地区汇总的年度销售额：

```
New England   $882,703
Mid-Atlantic  $532,648
Midwest       $714,406
```

图 8-3 展示了这些销售数据在柱状图上的样子。

![一张柱状图，有三个地区的垂直柱。柱的高度表示每个地区的销售总额。](img/f08003.png)

图 8-3：显示比较性分类数据的柱状图

在此图表中，y 轴显示 x 轴上所示地区的比较性销售数字。

### 饼图

*饼图*说明每个类别在完整数据集中所占的比例，以百分比表示。图 8-4 展示了上一个示例中的销售数据在饼图上的样子。

![一张饼图，有三个扇区，其大小显示了三个地区各自的销售总额。](img/f08004.png)

图 8-4：饼图将每个类别的百分比表示为圆的一个扇区。

这里，每个扇区的大小直观地表示了每个类别对整体的贡献比例。你可以轻松看出每个地区的销售额相互比较的情况。当每个扇区都占据饼图的相当大一部分时，这种方法效果很好，但正如你可能猜到的那样，当你需要表示非常小的部分时，饼图并不是最佳选择。例如，一个代表整体 0.01% 的扇区在图表中可能根本不可见。

### 直方图

*直方图*显示频率分布，即某个特定值或值范围在数据集中出现的次数。每个值或结果由一个垂直条表示，其高度对应于该值的频率。例如，图 8-5 中的直方图立即清晰地显示了销售部门不同薪资组的频率。

在此直方图中，薪资被分为每 $50 一个区间，每个垂直条代表薪资在某个区间内的人数。该可视化让你能快速看出有多少员工的薪资在 $1,200 到 $1,250 之间，与其他区间（如 $1,250 到 $1,300）相比如何。

![一张直方图，其 x 轴从 $1,100 到 $1,850 按 $50 的增量划分。垂直条显示每个增量区间内的人数。有些区间是空白的。](img/f08005.png)

图 8-5：显示薪资分布的直方图

## 使用 Matplotlib 绘图

既然你已经了解了最常见的图表类型，我们将考虑如何使用 Matplotlib（最受欢迎的 Python 数据可视化库之一）来创建它们。你将学习如何制作折线图、饼图、柱状图和直方图。

每个 Matplotlib 可视化图表，或称为*图形*，都是由嵌套对象的层次结构构建的。你可以直接操作这些对象来创建高度可定制的可视化图表，也可以通过 `matplotlib.pyplot` 模块提供的函数间接操作这些对象。后一种方法更简单，并且通常足以创建基本的图表和图形。

### 安装 Matplotlib

通过在 Python 解释器会话中尝试导入它来检查 Matplotlib 是否已安装：

```
> import matplotlib
```

如果收到 `ModuleNotFoundError`，请使用 `pip` 安装 Matplotlib，如下所示：

```
$ python -m pip install -U matplotlib
```

### 使用 matplotlib.pyplot

`matplotlib.pyplot` 模块在代码中通常简称为 `plt`，它提供了一组用于构建美观图形的函数。该模块让你可以轻松定义图形的各个方面，例如其标题、轴标签等。例如，以下是构建一个折线图来绘制特斯拉连续五天收盘价的方法：

```
from matplotlib import pyplot as plt

days = ['2021-01-04', '2021-01-05', '2021-01-06', '2021-01-07', '2021-01-08']
prices = [729.77, 735.11, 755.98, 816.04, 880.02]

plt.plot(days,prices)
plt.title('NASDAQ: TSLA')
plt.xlabel('Date')
plt.ylabel('USD')
plt.show()
```

首先，你将数据集定义为两个列表：`days`，包含将绘制在 x 轴上的日期；以及 `prices`，包含将绘制在 y 轴上的价格。然后，你使用 `plt.plot()` 函数创建一个*绘图*（即图形中实际显示数据的部分），并为其传递 x 轴和 y 轴的数据。在接下来的三行代码中，你自定义图形：使用 `plt.title()` 添加标题，使用 `plt.xlabel()` 和 `plt.ylabel()` 为 x 轴和 y 轴添加标签。最后，你使用 `plt.show()` 显示图形。图 8-6 展示了结果。

![一张折线图，绘制了特斯拉股价在五天内的上涨情况。](img/f08006.png)

图 8-6：使用 `matplotlib.pyplot` 模块生成的简单折线图

默认情况下，`plt.plot()` 生成的可视化图表呈现为一系列连接数据点的线条，这些数据点绘制在 x 轴和 y 轴上。Matplotlib 自动为 y 轴选择了 720 到 880 的范围，并以 20 为间隔进行划分，使得每天的股价一目了然。



构建一个基础的饼图与制作折线图一样简单。例如，以下代码生成了前面图 8-4 中展示的饼图：

```python
import matplotlib.pyplot as plt

regions = ['New England', 'Mid-Atlantic', 'Midwest']
sales = [882703, 532648, 714406]

plt.pie(sales, labels=regions, autopct='%1.1f%%')
plt.title('Sales per Region')
plt.show()
```

该脚本遵循与制作折线图相同的基本模式：你定义要绘制的数据，创建一个图表，自定义其部分特征，然后显示它。这次，数据由一个区域列表（将用作饼图每个扇区的标签）和一个各区域销售总额列表（将定义每个扇区的大小）组成。为了将图表制作成饼图而非折线图，你需要调用 `plt.pie()` 函数，将 `sales` 作为要绘制的数据传入，并将 `regions` 作为数据的标签。你还可以使用 `autopct` 参数在饼图扇区中显示百分比值，并使用 Python 字符串格式化将值显示到最接近的十分之一百分比。

在这里，你将相同的输入数据可视化为柱状图，如图 8-3 所示：

```python
import matplotlib.pyplot as plt
regions = ['New England', 'Mid-Atlantic', 'Midwest']
sales = [882703, 532648, 714406]

plt.bar(regions, sales)
plt.xlabel("Regions")
plt.ylabel("Sales")
plt.title("Annual Sales Aggregated on a Regional Basis")

plt.show()
```

你将 `regions` 列表作为柱状图的 x 轴标签传递给 `plt.bar()` 函数。传递给 `plt.bar()` 的第二个参数是包含与 `regions` 中各项对应的销售数字的列表。无论是在这里还是在饼图示例中，你都能够为标签和销售数字使用单独的列表，因为 Python 列表中元素的顺序是持久的。

### 使用 Figure 和 Axes 对象

从根本上说，Matplotlib 可视化是由两种主要类型的对象构建的：一个 `Figure` 对象和一个或多个 `Axes` 对象。在前面的示例中，`matplotlib.pyplot` 作为间接操作这些对象的接口，允许你自定义可视化的某些元素。但是，你可以通过直接操作 `Figure` 和 `Axes` 对象本身来对可视化施加更多控制。

`Figure` 对象是 Matplotlib 可视化的顶层、最外层容器。它可以包含一个或多个绘图。当你需要对整个可视化进行某些操作（例如调整大小或保存到文件）时，你会使用 `Figure` 对象。同时，每个 `Axes` 对象代表图形中的一个绘图。你使用 `Axes` 对象来自定义绘图并定义其布局。例如，你可以设置绘图的坐标系并在轴上标记位置。

你通过 `matplotlib.pyplot.subplots()` 函数访问 `Figure` 和 `Axes` 对象。当不带参数调用时，此函数返回一个 `Figure` 实例和一个与该 `Figure` 关联的单个 `Axes` 实例。通过向 `subplots()` 函数添加参数，你可以创建一个 `Figure` 实例和多个关联的 `Axes` 实例。换句话说，你将创建一个包含多个绘图的图形。例如，调用 `subplots(2,2)` 会创建一个包含四个绘图的图形，排列成两行两列。每个绘图由一个 `Axes` 对象表示。

#### 使用 subplots() 创建直方图

在下面的脚本中，你使用 `subplots()` 创建一个 `Figure` 对象和一个 `Axes` 对象。然后你操作这些对象来生成前面图 8-5 中展示的直方图，显示一组员工的薪资分布。除了使用 `Figure` 和 `Axes` 对象外，你还使用了一个名为 `matplotlib.ticker` 的 Matplotlib 模块来格式化绘图 x 轴上的刻度，以及使用 NumPy 来定义以 $50 为增量的直方图分箱序列：

```python
# importing modules
import numpy as np
from matplotlib import pyplot as plt
import matplotlib.ticker as ticker

# data to plot
❶ salaries = [1215, 1221, 1263, 1267, 1271, 1274, 1275, 1318, 1320, 1324, 1324,
            1326, 1337, 1346, 1354, 1355, 1364, 1367, 1372, 1375, 1376, 1378,
            1378, 1410, 1415, 1415, 1418, 1420, 1422, 1426, 1430, 1434, 1437,
            1451, 1454, 1467, 1470, 1473, 1477, 1479, 1480, 1514, 1516, 1522,
            1529, 1544, 1547, 1554, 1562, 1584, 1595, 1616, 1626, 1717]

# preparing a histogram
❷ fig, ax = plt.subplots()
❸ fig.set_size_inches(5.6, 4.2)
❹ ax.hist(salaries, bins=np.arange(1100, 1900, 50), edgecolor='black',
        linewidth=1.2)
❺ formatter = ticker.FormatStrFormatter('$%1.0f')
❻ ax.xaxis.set_major_formatter(formatter)
❼ plt.title('Monthly Salaries in the Sales Department')
plt.xlabel('Salary (bin size = $50)')
plt.ylabel('Frequency')
# showing the histogram
plt.show()
```

你首先定义一个包含要可视化的薪资数据的 `salaries` 列表 ❶。然后你调用不带参数的 `subplots()` 函数 ❷，从而指示它创建一个包含单个绘图的图形。该函数返回一个包含两个对象的元组，`fig` 和 `ax`，分别代表图形和绘图。

现在你有了这些 `Figure` 和 `Axes` 实例，就可以开始自定义它们了。首先，你调用 `Figure` 对象的 `set_size_inches()` 方法来调整整个图形的大小 ❸。然后你调用 `Axes` 对象的 `hist()` 方法来绘制直方图 ❹。你将 `salaries` 列表作为直方图的输入数据传递给该方法，以及一个定义直方图分箱 x 轴点的 NumPy 数组。你使用 NumPy 的 `arange()` 函数生成该数组，该函数在给定区间内生成一个等间距值的数组（在本例中，是 `1100` 和 `1900` 之间以 `50` 为增量）。你使用 `hist()` 方法的 `edgecolor` 参数为分箱绘制黑色线条边界，并使用 `linewidth` 参数定义这些边界的宽度。

接下来，你使用 `matplotlib.ticker` 模块中的 `FormatStrFormatter()` 函数创建一个格式化器，该格式化器将在每个 x 轴标签前添加美元符号 ❺。你使用 `ax.xaxis` 对象的 `set_major_formatter()` 方法将格式化器应用于 x 轴标签 ❻。最后，你通过 `matplotlib.pyplot` 接口设置绘图的通用方面，例如其标题和主轴标签 ❼，并显示绘图。

#### 在饼图上显示频率分布

虽然直方图非常适合可视化频率分布，但你也可以使用饼图来传达百分比形式的频率分布。作为示例，本节展示如何将你刚刚创建的薪资分布直方图转换为饼图，以显示薪资作为整体各部分的分布情况。

在创建这样的饼图之前，你需要从直方图中提取并组织一些关键信息。特别是，你需要了解每个 $50 范围内的薪资数量。你可以使用 NumPy 的 `histogram()` 函数来完成此操作；它计算直方图而不显示它：

```python
import numpy as np
count, labels = np.histogram(salaries, bins=np.arange(1100, 1900, 50))
```

在这里，你调用 `histogram()` 函数，传递你之前创建的相同 `salaries` 列表，并再次使用 NumPy 的 `arange()` 函数生成等间距的分箱。调用 `histogram()` 返回两个 NumPy 数组：`count` 和 `labels`。`count` 数组表示每个区间内薪资的员工数量，如下所示：

```
[0,  0,  2,  5,  7,  9, 10,  8,  6,  4,  2,  0,  1,  0,  0]
```

同时，`labels` 数组包含分箱区间的边界：

```
[1100, 1150, 1200, 1250, 1300, 1350, 1400, 1450, 1500, 1550, 1600, 1650,
 1700, 1750, 1800, 1850]
```



接下来，你需要将 `labels` 数组中相邻的元素组合起来，将它们转换为饼图各切片的标签。例如，相邻的元素 `1100` 和 `1150` 应该合并成一个格式为 `'$1100-1150'` 的单一标签。使用以下列表推导式：

```python
labels = ['$'+str(labels[i])+'-'+str(labels[i+1]) for i, _ in enumerate(labels[1:])]
```

结果，`labels` 列表将如下所示：

```python
['$1100-1150', '$1150-1200', '$1200-1250', '$1250-1300', '$1300-1350',
 '$1350-1400', '$1400-1450', '$1450-1500', '$1500-1550', '$1550-1600',
 '$1600-1650', '$1650-1700', '$1700-1750', '$1750-1800', '$1800-1850']
```

`labels` 中的每个元素都与 `count` 数组中相同索引的元素相对应。然而，回顾 `count` 数组，你可能会注意到一个问题：某些区间的计数为 `0`，而你不会希望将这些空区间包含在饼图中。为了排除它们，你需要生成一个对应于 `count` 数组中非空区间的索引列表：

```python
non_zero_pos = [i for i, x in enumerate(count) if x != 0]
```

现在，你可以使用 `non_zero_pos` 来过滤 `count` 和 `labels`，排除那些代表空区间的元素：

```python
labels = [e for i, e in enumerate(labels) if i in non_zero_pos]
count = [e for i, e in enumerate(count) if i in non_zero_pos]
```

现在，剩下的就是使用 `matplotlib.pyplot` 接口和 `plt.pie()` 来创建并显示饼图了：

```python
from matplotlib import pyplot as plt
plt.pie(count, labels=labels, autopct='%1.1f%%')
plt.title('Monthly Salaries in the Sales Department')
plt.show()
```

图 8-7 展示了结果。

该饼图可视化了与图 8-5 中直方图相同的数据，但它将每个区间显示为整体的百分比，而不是精确地显示有多少员工的工资落在该区间内。

![一张饼图，其切片显示了工资在$1,200 至$1,750 之间、每$50 增量区间的人数百分比。有几个切片非常薄。](img/f08007.png)

图 8-7：可视化频率分布的饼图

## 将其他库与 Matplotlib 结合使用

Matplotlib 可以轻松地与其他 Python 库对接，以绘制来自不同来源的数据或创建其他类型的可视化。例如，你可以将 Matplotlib 与 pandas 结合使用来绘制 DataFrame 中的数据，或者通过将 Matplotlib 与 Cartopy（一个专门处理地理空间数据的库）结合来创建地图。

### 绘制 pandas 数据

pandas 库与 Matplotlib 紧密集成。事实上，每个 pandas Series 或 DataFrame 都有一个 `plot()` 方法，它实际上是 `matplotlib.pyplot.plot()` 方法的一个封装。它允许你直接将 pandas 数据结构转换为 Matplotlib 图。为了演示，你将使用美国城市人口数据的 DataFrame 创建一个条形图。你将使用来自 [`github.com/plotly/datasets`](https://github.com/plotly/datasets) 的 *us-cities-top-1k.csv* 文件中的原始数据。该条形图将显示每个美国州的特大城市（人口在 1,000,000 或以上的城市）数量。具体操作如下：

```python
import pandas as pd
import matplotlib.pyplot as plt

# 准备 DataFrame
❶ us_cities = pd.read_csv("https://raw.githubusercontent.com/plotly/datasets/
                               master/us-cities-top-1k.csv")
❷ top_us_cities = us_cities[us_cities.Population.ge(1000000)]
❸ top_cities_count = top_us_cities.groupby(['State'], as_index = False)
                   .count().rename(columns={'City': 'cities_count'})
                      [['State','cities_count']]

# 绘制图表
❹ top_cities_count.plot.bar('State', 'cities_count', rot=0)
❺ plt.xlabel("States")
plt.ylabel("Top cities count")
plt.title("Number of Megacities per US State")
❻ plt.yticks(range(min(top_cities_count['cities_count']),
                 max(top_cities_count['cities_count'])+1 ))
plt.show()
```

你首先使用 pandas 的 `read_csv()` 方法将数据集加载到 DataFrame 中 ❶。该数据集包含美国 1,000 个最大城市的人口、纬度和经度。为了筛选出特大城市，你使用 DataFrame 的 `ge()` 方法（*大于或等于*的缩写），仅要求 `Population` 字段大于或等于 `1000000` 的行 ❷。然后，你按 `State` 列对数据进行分组，并应用 `count()` 聚合函数来找出每个州的特大城市总数 ❸。在 `groupby` 操作期间，你将 `as_index` 设置为 `False`，以避免将 `State` 列转换为结果 DataFrame 的索引。这是因为你稍后需要在脚本中引用 `State` 列。你将 `City` 列重命名为 `cities_count`，以反映它现在包含的是聚合信息，并且在结果 `top_cities_count` DataFrame 中仅包含 `State` 和 `cities_count` 列。

接下来，你使用 DataFrame 的 `plot.bar()` 方法绘制条形图 ❹。记住，`plot()` 实际上是 Matplotlib 的 `pyplot.plot()` 方法的一个封装。在此调用中，你指定了将用作图表 x 轴和 y 轴的 DataFrame 列名，并将 x 轴刻度标签旋转 0 度。创建图形后，你就可以像前面的示例一样，使用 `matplotlib.pyplot` 接口对其进行自定义。你设置了轴标签和图形标题 ❺，并使用 `plt.yticks()` 设置 y 轴的数字标签以反映特大城市数量 ❻。最后，你使用 `plt.show()` 显示图形。图 8-8 展示了结果。

![一张条形图，垂直条形显示了亚利桑那州、加利福尼亚州、伊利诺伊州、纽约州、宾夕法尼亚州和德克萨斯州的特大城市数量。](img/f08008.png)

图 8-8：从 pandas DataFrame 生成的条形图

如你所见，该图形与你在本章中创建的其他图形具有相同的整体外观，特别是图 8-3 中的条形图。这并不奇怪，因为它是由同一个 Matplotlib 库生成的，而 pandas 在底层使用的就是这个库。

### 使用 Cartopy 绘制地理空间数据

Cartopy 是一个用于创建地理空间可视化（或地图）的 Python 库。它包含了 `matplotlib.pyplot` 编程接口，这使得绘制地图变得容易。本质上，使用 Cartopy 绘制地图变成了创建一个 Matplotlib 图形，其中经度坐标沿 x 轴绘制，纬度坐标沿 y 轴绘制。Cartopy 处理了将地球的球形形状转换为绘图的二维平面的复杂性。为了演示，你将使用上一节介绍的 *us-cities-top-1k.csv* 数据集来绘制南加州的轮廓地图，显示各个城市的位置。但首先你需要设置 Cartopy。

#### 在 Google Colab 中使用 Cartopy

安装 Cartopy 可能比较棘手，且过程因系统而异。因此，本节将展示如何通过 Google Colab 网页 IDE 使用 Cartopy，该 IDE 允许你通过浏览器编写和执行 Python 代码。

要加载 Colab，请访问 [`colab.research.google.com`](https://colab.research.google.com)。然后点击 **新建笔记本** 以启动一个新的 Colab 笔记本，在其中你可以创建、填充和运行任意数量的代码单元格。在每个代码单元格中，你可以将一行或多行 Python 代码组合在一起，并通过点击单元格左上角的运行按钮来执行它们。Colab 会记住任何先前执行的单元格所构建的执行状态，类似于一个 Python 解释器会话。你可以使用 Colab 窗口左上角的 +Code 按钮创建新的代码单元格。

在第一个代码单元格中，输入并运行以下命令以在你的 Colab 笔记本中安装 Cartopy：

```python
!pip install cartopy
```



一旦 Cartopy 安装完成，你就可以继续学习下一节的示例，将每个独立的代码清单作为单独的代码单元格运行。

## 创建地图

在本节中，你将使用 Cartopy 创建两张南加州的地图。首先，你将绘制一张显示 *us-cities-top-1k.csv* 数据集中所有南加州城市的地图。你首先导入所有必需的模块：

```python
import pandas as pd
%matplotlib inline 
import matplotlib.pyplot as plt
import cartopy.crs as ccrs
from cartopy.mpl.ticker import LongitudeFormatter, LatitudeFormatter
```

你需要 pandas、`matplotlib.pyplot` 接口以及几个不同的 Cartopy 模块：`cartopy.crs` 用于生成地图，`LongitudeFormatter` 和 `LatitudeFormatter` 用于正确格式化刻度标签。`%matplotlib inline` 命令是在 Google Colab 笔记本中将 Matplotlib 图表与代码一起显示所必需的。

接下来，你加载所需的数据并绘制地图：

```python
❶ us_cities = pd.read_csv("https://raw.githubusercontent.com/plotly/datasets/
                               master/us-cities-top-1k.csv")
❷ calif_cities = us_cities[us_cities.State.eq('California')]
❸ fig, ax = plt.subplots(figsize=(15,8))
❹ ax = plt.axes(projection=ccrs.Mercator())
❺ ax.coastlines('10m')
❻ ax.set_yticks([32,33,34,35,36], crs=ccrs.PlateCarree())
ax.set_xticks([-121, -120, -119, -118, -117, -116, -115],
              crs=ccrs.PlateCarree())
❼ lon_formatter = LongitudeFormatter()
lat_formatter = LatitudeFormatter()
ax.xaxis.set_major_formatter(lon_formatter)
ax.yaxis.set_major_formatter(lat_formatter)
❽ ax.set_extent([-121, -115, 32, 36])
X = calif_cities['lon']
Y = calif_cities['lat']
❾ ax.scatter(X, Y, color='red', marker='o', transform=ccrs.PlateCarree())
plt.show()
```

你将 *us-cities-top-1k.csv* 数据集加载到一个 DataFrame 中 ❶，就像你在上一节中所做的那样。请记住，它包含以经纬度坐标形式呈现的地理空间数据以及人口数据。然后，你使用 DataFrame 的 `eq()` 方法 ❷（*等于* 的缩写）过滤数据，仅包含加利福尼亚州的城市。

由于绘制地图需要比 `matplotlib.pyplot` 接口允许的更多自定义，你需要直接操作可视化的底层 Matplotlib 对象。因此，你调用 `plt.subplots()` 函数来获取一个 `Figure` 对象和一个单独的 `Axes` 对象，并在此过程中设置图表大小 ❸。然后，你调用 `plt.axes()` 来覆盖 `Axes` 对象，将其转换为 Cartopy 地图 ❹。你通过告诉 Matplotlib 在图表的平面上绘制坐标时使用 Cartopy 的墨卡托投影来实现这一点。墨卡托投影是一种标准的制图技术，它将地球从球体转换为圆柱体，然后将该圆柱体展开成一个矩形。

接下来，你调用 `ax.coastlines()` 来显示地图上的陆地轮廓 ❺。海岸线轮廓是从 Natural Earth *海岸线* 形状文件集合中添加到当前 `Axes` 对象的。通过指定 `10m`，你以 1 比 1000 万的比例绘制海岸线；也就是说，地图上的 1 厘米相当于现实中的 100 公里。

为了定义 y 轴和 x 轴上的刻度，你使用 `set_yticks()` 和 `set_xticks()` 方法，分别传递纬度和经度列表 ❻。具体来说，你传递 `32` 到 `36` 作为 y 轴刻度，`-121` 到 `-115` 作为 x 轴刻度（即北纬 32° 到 36°，西经 121° 到 115°），因为这些经纬度覆盖了南加州地区。在这两种情况下，你都添加 `crs=ccrs.PlateCarree()` 来指定经纬度信息应如何投影到平面上。与墨卡托投影类似，Plate Carrée 将地球视为一个被展平成矩形的圆柱体。

接下来，你使用 Cartopy 的 `LongitudeFormatter()` 和 `LatitudeFormatter()` 对象创建格式化器，并将它们应用于 x 轴和 y 轴 ❼。使用这些格式化器可确保经度和纬度值显示时带有度数符号以及表示 *西* 或 *北* 的 *W* 或 *N*。你还设置了绘图的范围，指定适当的经纬度以将地图限制为仅显示南加州 ❽。然后，你从 DataFrame 中提取两个 pandas Series 对象 `X` 和 `Y`，分别用于经度和纬度值。最后，你使用 Matplotlib 的 `scatter()` 方法绘制地图 ❾，将要绘制的数据传递给 x 轴和 y 轴，并附带将城市显示为红点的指令。图 8-9 展示了结果。

![一张南加州地图，点表示城市。纬度和经度坐标标注在地图的左侧和底部。](img/f08009.png)

图 8-9：南加州城市轮廓图

该地图清晰地展示了人口密度高的区域。但如果你只想看到标注了名称的最大城市呢？你可以这样做：

```python
❶ top_calif_cities = calif_cities[calif_cities.Population.ge(400000)]
fig, ax = plt.subplots(figsize=(15,8))
ax = plt.axes(projection=ccrs.Mercator())
ax.coastlines('10m')
ax.set_yticks([32,33,34,35,36], crs=ccrs.PlateCarree())
ax.set_xticks([-121, -120, -119, -118, -117, -116, -115],
              crs=ccrs.PlateCarree())
lon_formatter = LongitudeFormatter()
lat_formatter = LatitudeFormatter()
ax.xaxis.set_major_formatter(lon_formatter)
ax.yaxis.set_major_formatter(lat_formatter)
ax.set_extent([-121, -115, 32, 36])
X = top_calif_cities['lon']
Y = top_calif_cities['lat']
❷ cities = top_calif_cities['City']
ax.scatter(X, Y, color='red', marker='o', transform=ccrs.PlateCarree())
❸ for i in X.index:
  label = cities[i]
  plt.text(X[i], Y[i]+0.05, label, clip_on = True, fontsize = 20,
           horizontalalignment='center', transform=ccrs.Geodetic())
plt.show()
```

你过滤上一个清单中生成的 `calif_cities` DataFrame，仅包含人口在 40 万或以上的城市 ❶。然后，你按照与之前相同的过程生成图表，但添加了一些用于添加城市标签的额外步骤。你将城市名称存储在一个名为 `cities` 的 pandas Series 中 ❷，然后遍历城市名称，使用 Matplotlib 的 `plt.text()` 方法将它们作为居中标签分配到地图上的点上方 ❸。你指定 `transform=ccrs.Geodetic()` 以使 Matplotlib 在添加标签时使用 Cartopy 的大地坐标系。该系统将地球视为一个球体，并将坐标指定为经纬度值。图 8-10 展示了结果。

![一张显示与上图相同区域的地图。三个带有文本标签的点显示了洛杉矶、长滩和圣迭戈市。](img/f08010.png)

图 8-10：南加州最大的城市

该地图现在显示了南加州人口超过 40 万的三个城市的位置和名称。

## 总结

正如你所看到的，数据可视化是发现趋势和从数据中获取见解的强大工具。例如，折线图可以立即揭示股票价格的趋势，而地图可以清晰地展示人口密度高的区域。在本章中，你学习了如何使用 Matplotlib 库创建常见的可视化图表，如折线图、条形图、饼图和直方图。你了解了如何使用 `matplotlib.pyplot` 接口构建简单而强大的可视化图表，以及如何通过直接操作可视化的底层 `Figure` 和 `Axes` 对象来对结果施加更多控制。你还学习了如何将 Matplotlib 与 pandas 结合使用来可视化 DataFrame 数据，并练习了使用 Matplotlib 和 Cartopy 地理空间数据处理库创建地图。

# 9 分析位置数据

![](img/chapterart.png)



万事万物皆有其所在。因此，在数据分析中，物体的位置信息与其非空间属性同等重要。事实上，空间数据与非空间数据常常相辅相成。

以一款网约车应用为例。一旦你叫了车，你可能希望在地图上实时追踪车辆前往你所在位置的轨迹。同时，你也可能想了解分配给你订单的车辆和司机的一些基本非空间信息：比如车辆的品牌型号、司机的评分等等。

在上一章中，你学习了如何利用位置数据生成地图。在本章，你将更深入地了解如何使用 Python 来收集和分析位置数据，并学习如何在分析中整合空间数据与非空间数据。我们将以一个出租车管理服务为例，探讨如何回答一个核心问题：应该将哪辆出租车分配给特定的订单。

## 获取位置数据

执行空间分析的第一步，是获取感兴趣对象的位置数据。具体来说，这种位置数据应采用*地理坐标*（简称*geo 坐标*）的形式，即纬度和经度值。这种坐标系统使得地球上的每一个位置都能用一组数字来表示，这意味着位置数据可以通过程序进行分析。在本节中，我们将探讨获取静止物体和移动物体地理坐标的方法。这将展示我们的示例出租车服务如何确定客户的上车地点，以及其各辆出租车的实时位置。

### 将人类可读的地址转换为地理坐标

大多数人习惯使用街道名称和门牌号来思考位置，而不是地理坐标。这就是为什么出租车服务、外卖应用等通常允许用户将上车和下车地点指定为街道地址。然而，在后台，许多此类服务会将人类可读的地址转换为相应的地理坐标。这样，应用就可以利用位置数据进行计算，例如确定距离指定上车地点最近的可用出租车。

如何将街道地址转换为地理坐标？一种方法是使用地理编码（Geocoding），这是 Google 为此目的提供的 API。要从 Python 脚本与地理编码 API 交互，你需要使用`googlemaps`库。使用`pip`命令安装它，如下所示：

```
$ pip install -U googlemaps
```

你还需要使用 Google Cloud 账户获取地理编码 API 的 API 密钥。有关获取 API 密钥的信息，请参阅[`developers.google.com/maps/documentation/geocoding/get-api-key`](https://developers.google.com/maps/documentation/geocoding/get-api-key)。API 的费用结构详情可在[`cloud.google.com/maps-platform/pricing`](https://cloud.google.com/maps-platform/pricing)找到。截至本文撰写时，Google 为 API 用户提供每月 200 美元的信用额度，这足以让你尝试本书中的代码。

以下脚本演示了使用`googlemaps`调用地理编码 API 的示例。此调用获取与地址`1600 Amphitheatre Parkway, Mountain View, CA`对应的纬度和经度坐标：

```
import googlemaps

gmaps = googlemaps.Client(key='YOUR_API_KEY_HERE')
address = '1600 Amphitheatre Parkway, Mountain View, CA'
geocode_result = gmaps.geocode(address)

print(geocode_result[0]['geometry']['location'].values())
```

在此脚本中，你建立与 API 的连接并发送要转换的地址。API 返回一个具有嵌套结构的 JSON 文档。地理坐标存储在`location`键下，该键是`geometry`的子字段。在最后一行，你访问并打印坐标，得到以下输出：

```
dict_values([37.422388, -122.0841883])
```

### 获取移动物体的地理坐标

你现在知道了如何通过街道地址获取固定位置的地理坐标，但如何获取移动物体（如出租车）的实时地理坐标呢？一些出租车服务可能会使用专门的 GPS 设备来实现此目的，但我们将专注于一种低成本、易于实现的解决方案。所需的一切只是一部智能手机。

智能手机通过内置的 GPS 传感器检测其位置，并可以设置为共享该信息。在这里，我们将探讨如何通过流行的即时通讯应用 Telegram 收集智能手机的 GPS 坐标。使用 Telegram Bot API，你将创建一个*机器人*，这是一个在 Telegram 内运行的应用程序。机器人通常用于自然语言处理，但这个机器人将收集并记录选择与机器人共享数据的 Telegram 用户的地理位置数据。

#### 设置 Telegram 机器人

要创建一个 Telegram 机器人，你需要下载 Telegram 应用并创建一个账户。然后按照以下步骤操作，可以使用智能手机或电脑：

1.  在 Telegram 应用中，搜索`@BotFather`。`BotFather`是一个 Telegram 机器人，用于管理你账户中的所有其他机器人。

2.  在`BotFather`页面，点击**Start**以查看可用于设置 Telegram 机器人的命令列表。

3.  在消息框中输入`/newbot`。系统会提示你为机器人输入名称和用户名。然后你会收到新机器人的授权令牌。记下这个令牌；在编写机器人程序时需要用到它。

完成这些步骤后，你可以使用`python-telegram-bot`库用 Python 实现该机器人。安装该库的方法如下：

```
$ pip install python-telegram-bot –upgrade
```

你需要用来编写机器人程序的工具位于该库的`telegram.ext`模块中。它构建在 Telegram Bot API 之上。

#### 编写机器人程序

在这里，你使用`python-telegram-bot`库的`telegram.ext`模块来编程机器人，使其监听并记录 GPS 坐标：

```
from telegram.ext import Updater, MessageHandler, Filters
from datetime import datetime
import csv

❶ def get_location(update, context):
  msg = None
  if update.edited_message:
    msg = update.edited_message
  else:
    msg = update.message
❷ gps = msg.location
  sender = msg.from_user.username
  tm = datetime.now().strftime("%H:%M:%S")
  with open(r'/HOME/PI/LOCATION_BOT/LOG.CSV', 'a') as f:
    writer = csv.writer(f)
  ❸ writer.writerow([sender, gps.latitude, gps.longitude, tm])
  ❹ context.bot.send_message(chat_id=msg.chat_id, text=str(gps))

def main():
❺ updater = Updater('TOKEN', use_context=True)
❻ updater.dispatcher.add_handler(MessageHandler(Filters.location,
                                 get_location))
  ❼ updater.start_polling()
  ❽ updater.idle()

if __name__ == '__main__':
    main()
```

`main()`函数包含了实现 Telegram 机器人脚本中的常见调用。你首先创建一个`Updater`对象❺，传入你的机器人授权令牌（由`BotFather`生成）。此对象在整个脚本中协调机器人的执行过程。然后，你使用与`Updater`关联的`Dispatcher`对象，为传入消息添加一个名为`get_location()`的处理函数❻。通过指定`Filters.location`，你为处理程序添加了一个过滤器，使其仅在机器人收到包含发送者位置数据的消息时才被调用。你通过调用`Updater`对象的`start_polling()`方法来启动机器人❼。由于`start_polling()`是一个非阻塞方法，你还必须调用`Updater`对象的`idle()`方法❽，以阻塞脚本直到收到消息。



在脚本开头，你定义了 `get_location()` 处理程序 ❶。在该处理程序内部，你将传入的消息存储为 `msg`，然后使用消息的 `location` 属性提取发送者的位置数据 ❷。你还会记录发送者的用户名，并生成一个包含当前时间的字符串。接着，使用 Python 的 `csv` 模块，你将所有这些信息作为一行存储在你选择的 CSV 文件中 ❸。你还会将位置数据回传给发送者，以便他们知道其位置已被接收 ❹。

#### 从机器人获取数据

在联网的机器上运行该脚本。一旦运行起来，用户只需遵循几个简单步骤，即可开始与机器人共享其实时位置数据：

1.  创建一个 Telegram 账户。

2.  在 Telegram 中，点击机器人的名称。

3.  点击回形针图标，并从菜单中选择 **位置**。

4.  选择 **分享我的位置**，并设置 Telegram 将与机器人共享实时位置数据的时长。选项包括 15 分钟、1 小时或 8 小时。

图 9-1 中的截图展示了在 Telegram 中分享你的实时位置是多么简单。

![Telegram 应用程序截图，已选择位置选项。](img/f09001.png)

图 9-1：在 Telegram 中分享你智能手机的实时位置

一旦用户开始共享其位置数据，机器人就会开始将这些数据以行的形式发送到 CSV 文件，其格式可能如下所示：

```
cab_26,43.602508,39.715685,14:47:44
cab_112,43.582243,39.752077,14:47:55
cab_26,43.607480,39.721521,14:49:11
cab_112,43.579258,39.758944,14:49:51
cab_112,43.574906,39.766325,14:51:53
cab_26,43.612203,39.720491,14:52:48
```

每行的第一个字段包含用户名，第二和第三个字段包含用户位置的纬度和经度，第四个字段包含时间戳。对于某些任务，例如查找距离特定上车点最近的汽车，你只需要每辆车的最新行数据。然而，对于其他任务，例如计算一次行程的总距离，则需要该给定车辆的多行数据，并按时间排序。

## 使用 geopy 和 Shapely 进行空间数据分析

空间数据分析归结为回答关于关系的问题：哪个对象距离某个特定位置最近？两个对象是否在同一区域内？在本节中，你将使用两个 Python 库 `geopy` 和 `Shapely` 来回答这些常见的空间分析问题，所有这些都在我们示例出租车服务的背景下进行。

由于 `geopy` 旨在执行基于地理坐标的计算，因此它特别适合回答关于距离的问题。同时，`Shapely` 专门用于定义和分析几何平面，因此它非常适合确定一个对象是否落在某个特定区域内。正如你将看到的，这两个库都可以在为给定任务识别最佳出租车方面发挥作用。

在继续之前，请按如下方式安装这些库：

```
$ pip install geopy
$ pip install shapely
```

### 查找最近的对象

继续我们的出租车服务示例，我们将研究如何使用位置数据来识别距离上车点最近的出租车。首先，你需要一些示例位置数据。如果你部署了上一节讨论的 Telegram 机器人，你可能已经拥有一些 CSV 文件形式的数据。在这里，你将数据加载到 pandas DataFrame 中，以便轻松地对其进行排序和筛选：

```
import pandas as pd
df = pd.read_csv("HOME/PI/LOCATION_BOT/LOG.CSV", names=['cab', 'lat',
                                                        'long', 'tm'])
```

如果你没有部署 Telegram 机器人，你可以改为创建一个包含一些示例位置数据的元组列表，并按如下方式将其加载到 DataFrame 中：

```
import pandas as pd
locations = [
  ('cab_26',43.602508,39.715685,'14:47:44'),
  ('cab_112',43.582243,39.752077,'14:47:55'),
  ('cab_26',43.607480,39.721521,'14:49:11'),
  ('cab_112',43.579258,39.758944,'14:49:51'),
  ('cab_112',43.574906,39.766325,'14:51:53'),
  ('cab_26',43.612203,39.720491,'14:52:48')
]

df = pd.DataFrame(locations, columns =['cab', 'lat', 'long', 'tm'])
```

无论哪种方式，你都会得到一个名为 `df` 的 DataFrame，其中包含出租车 ID、纬度、经度和时间戳的列。

该 DataFrame 为每辆出租车包含多行数据，但要识别距离上车点最近的出租车，你只需要每辆出租车的最新位置。你可以按如下方式筛选掉不必要的行：

```
latestrows = df.sort_values(['cab','tm'],ascending=False).drop_duplicates('cab')
```

在这里，你按 `cab` 和 `tm` 字段降序对行进行排序。此操作按 `cab` 列对数据集进行分组，并将每辆出租车的最新行放在其组内的第一位。然后，你应用 `drop_duplicates()` 方法，为每辆出租车仅保留第一行。生成的 `latestrows` DataFrame 如下所示：

```
 cab        lat       long        tm
5   cab_26  43.612203  39.720491  14:52:48
3  cab_112  43.574906  39.766325  14:51:53
```

你现在拥有一个仅包含每辆出租车最新位置数据的 DataFrame。为了方便后续计算，你接下来将 DataFrame 转换为更简单的 Python 结构，即列表的列表。这样你将能够更轻松地为每行附加新字段，例如出租车与上车点之间距离的字段：

```
latestrows = latestrows.values.tolist()
```

`latestrows` 的 `values` 属性返回 DataFrame 的 NumPy 表示，然后你使用 `tolist()` 将其转换为列表的列表。

你现在准备好计算每辆出租车与上车点之间的距离了。你将使用 `geopy` 库，它只需几行代码即可完成此任务。在这里，你使用 `geopy` 的 `distance` 模块中的 `distance()` 函数进行必要的计算：

```
from geopy.distance import distance
pick_up = 43.578854, 39.754995

for i,row in enumerate(latestrows):
❶ dist = distance(pick_up, (row[1],row[2])).m
  print(row[0] + ':', round(dist))
  latestrows[i].append(round(dist))
```

为简单起见，你通过手动定义纬度和经度坐标来设置上车点。然而，在实践中，你可能会使用 Google 的地理编码 API 从街道地址自动生成坐标，正如本章前面所讨论的那样。接下来，你遍历数据集中的每一行，并通过调用 `distance()` ❶ 来计算每辆出租车与上车点之间的距离。此函数接受两个包含纬度/经度坐标的元组作为参数。通过添加 `.m`，你以米为单位检索距离。为了演示目的，你将打印每次距离计算的结果；然后将其作为新字段附加到行的末尾。该脚本产生以下输出：

```
cab_112: 1015
cab_26: 4636
```

显然 `cab_112` 更近，但你如何以编程方式确定这一点呢？使用 Python 内置的 `min()` 函数，如下所示：

```
closest = min(latestrows, key=lambda x: x[4])
print('The closest cab is: ', closest[0], ' - the distance in meters: ', closest[4])
```

你将数据提供给 `min()`，并使用 lambda 函数根据每行索引 `4` 处的项来评估其排序顺序。这是新附加的距离计算。然后，你以人类可读的格式打印结果，得到以下内容：

```
The closest cab is:  cab_112  - the distance in meters:  1015
```

在此示例中，你计算了每辆出租车与上车点之间的直线距离。虽然这些信息肯定有用，但现实世界中的汽车几乎永远不会从一个地方到另一个地方走完美的直线。街道的布局意味着出租车到达上车点所需的实际行驶距离将大于直线距离。考虑到这一点，接下来我们将研究一种更可靠的方法来将上车点与出租车进行匹配。

### 在特定区域内查找对象



通常，要确定最适合某项工作的出租车，正确的提问方式不是“哪辆出租车最近？”，而是“哪辆出租车位于包含上车地点的特定区域内？”。这不仅仅是因为两点之间的行驶距离几乎总是大于它们之间的直线距离。实际上，河流或铁路轨道等障碍物常常将地理区域分割成独立的区域，这些区域仅通过桥梁、隧道等有限的点相连。这可能使得直线距离具有高度误导性。请参考图 9-2 中的示例。

![一张被河流分割的地图，河流一侧标有上车地点和 cab_112 的位置，另一侧标有 cab_26 的位置。](img/f09002.png)

图 9-2：河流等障碍物可能使距离测量产生误导。

如你所见，在这个场景中，`cab_26`在空间上离上车地点最近，但由于河流的存在，`cab_112`可能更快到达那里。你查看地图可以很容易地得出这个结论，但如何用 Python 脚本得出相同的结论呢？一种方法是将该区域划分为若干个较小的*多边形*（即由一组相连的直线围成的区域），然后检查哪些出租车与上车地点位于同一个多边形内。

在这个特定示例中，你应该定义一个包含上车地点且边界沿河流的多边形。你可以通过 Google 地图手动识别多边形的边界：右键单击几个点以形成一个封闭的多边形，并记下每个点的地理坐标。一旦你有了坐标，就可以使用 Shapely 库在 Python 中定义该多边形。

以下是使用 Shapely 创建多边形并检查给定点是否在该多边形内的方法：

```
❶ from shapely.geometry import Point, Polygon

coords = [(46.082991, 38.987384), (46.075489, 38.987599), (46.079395, 
           38.997684), (46.073822, 39.007297), (46.081741, 39.008842)]
❷ poly = Polygon(coords)
❸ cab_26 = Point(46.073852, 38.991890)
cab_112 = Point(46.078228, 39.003949)
pick_up = Point(46.080074, 38.991289)

❹ print('cab_26 within the polygon:', cab_26.within(poly))
print('cab_112 within the polygon:', cab_112.within(poly))
print('pick_up within the polygon:', pick_up.within(poly))
```

你首先导入两个 Shapely 类，`Point`和`Polygon` ❶，然后使用纬度/经度元组列表创建一个`Polygon`对象 ❷。该对象代表河流以北的区域，包括上车地点。接下来，你创建几个`Point`对象，分别表示`cab_26`、`cab_112`和上车地点的位置 ❸。最后，你使用 Shapely 的`within()`方法执行一系列空间查询，以检测某个点是否在多边形内 ❹。因此，脚本应产生以下输出：

```
cab_26 within the polygon: False
cab_112 within the polygon: True
pick_up within the polygon: True
```

### 结合两种方法

到目前为止，我们通过计算直线距离和在特定区域内寻找最近的出租车来选择最佳出租车。实际上，找到正确出租车最准确的方法可能是结合两种方法的元素。这是因为盲目排除所有与上车地点不在同一多边形内的出租车并不一定安全。即使考虑到出租车必须绕过河流或其他障碍物的可能性，相邻多边形中的出租车在实际行驶距离上可能仍然是最近的。关键在于考虑一个多边形与另一个多边形之间的入口点。图 9-3 展示了我们如何考虑这一点。

![与图 9-2 相同的地图。一条虚线沿着河流的形状延伸。一个等号标记了横跨河流的桥梁。箭头从 cab_26 指向桥梁，再从桥梁指向上车地点。另一个箭头从 cab_112 指向上车地点。](img/f09003-r.png)

图 9-3：使用入口点连接相邻区域

横跨图中间的虚线代表将区域划分为两个多边形的边界：河流以北的多边形和河流以南的多边形。放置在桥梁上的等号标记了出租车可以从一个多边形移动到另一个多边形的入口点。对于位于与上车地点相邻多边形中的出租车，到上车地点的距离由两段组成：出租车当前位置到入口点的距离，以及入口点到上车地点的距离。

因此，要找到最近的出租车，你应该确定每辆出租车所在的多边形，并根据该判断决定如何计算从该出租车到上车地点的距离：如果出租车与上车地点在同一多边形内，则计算直接直线距离；如果在相邻多边形内，则计算经由入口点的距离。这里你仅为`cab_26`进行此计算：

```
from shapely.geometry import Point, Polygon
from geopy.distance import distance

coords = [(46.082991, 38.987384), (46.075489, 38.987599), (46.079395,
           38.997684), (46.073822, 39.007297), (46.081741, 39.008842)]
❶ poly = Polygon(coords)
❷ cab_26 = Point(46.073852, 38.991890)
pick_up = Point(46.080074, 38.991289)
entry_point = Point(46.075357, 39.000298)

if cab_26.within(poly):
❸ dist = distance((pick_up.x, pick_up.y), (cab_26.x,cab_26.y)).m
else:
❹ dist = distance((cab_26.x,cab_26.y), (entry_point.x,entry_point.y)).m +
         distance((entry_point.x,entry_point.y), (pick_up.x, pick_up.y)).m

print(round(dist))
```

该脚本同时使用了 Shapely 和 geopy。首先，你像之前一样定义一个包含上车地点的 Shapely `Polygon`对象 ❶。同样，你为出租车、上车地点和入口点定义`Point`对象 ❷。然后，你借助 geopy 的`distance()`函数以米为单位计算距离。如果出租车在多边形内，你直接计算出租车与上车地点之间的距离 ❸。如果不在，你首先计算出租车与入口点之间的距离，然后计算入口点与上车地点之间的距离，将它们相加得到总距离 ❹。结果如下：

```
1544
```

## 结合空间与非空间数据

到目前为止，本章你只处理了空间数据，但重要的是要认识到，空间分析通常也需要考虑非空间数据。例如，如果你不知道你想要的商品当前是否有库存，那么知道一家商店位于你当前位置 10 英里内有什么用呢？或者，回到我们的出租车示例，如果你不知道那辆出租车是否可用或当前正在服务另一个订单，那么能够确定离上车地点最近的出租车又有什么用呢？在本节中，我们将研究如何在空间分析中考虑非空间数据。

### 推导非空间属性

关于出租车当前可用性的信息可以从包含乘车订单的数据集中推导出来。一旦订单分配给出租车，此信息可能会被放入一个`orders`数据结构中，其中订单被列为开放（进行中）或关闭（已完成）。根据此方案，仅识别那些开放的订单将告诉你哪些出租车无法服务新订单。以下是你如何在 Python 中实现此逻辑：



```
import pandas as pd
orders = [
  ('order_039', 'open', 'cab_14'),
  ('order_034', 'open', 'cab_79'),
  ('order_032', 'open', 'cab_104'),
  ('order_026', 'closed', 'cab_79'),
  ('order_021', 'open', 'cab_45'),
  ('order_018', 'closed', 'cab_26'),
  ('order_008', 'closed', 'cab_112')
]

df_orders = pd.DataFrame(orders, columns =['order','status','cab'])
df_orders_open = df_orders[df_orders['status']=='open']
unavailable_list = df_orders_open['cab'].values.tolist()
print(unavailable_list)
```

`orders`列表中的元组可能源自更完整的数据集，例如过去两小时内所有已开启订单的集合，其中包含每个订单的附加信息（上车地点、下车地点、开始时间、结束时间等）。为简化起见，此处的数据集已缩减为仅包含当前任务所需的字段。你将列表转换为`DataFrame`，然后筛选出状态为`open`的订单。最后，你将`DataFrame`转换为仅包含`cab`列值的列表。这个不可用车辆列表如下所示：

```
['cab_14', 'cab_79', 'cab_104', 'cab_45']
```

有了这个列表，你需要检查其他车辆并确定哪一辆离上车地点最近。将此代码附加到前面的脚本中：

```
from geopy.distance import distance
pick_up = 46.083822, 38.967845
cab_26 = 46.073852, 38.991890
cab_112 = 46.078228, 39.003949
cab_104 = 46.071226, 39.004947
cab_14 = 46.004859, 38.095825
cab_79 = 46.088621, 39.033929
cab_45 = 46.141225, 39.124934
cabs = {'cab_26': cab_26, 'cab_112': cab_112, 'cab_14': cab_14,
        'cab_104': cab_104, 'cab_79': cab_79, 'cab_45': cab_45}
dist_list = []

for cab_name, cab_loc in cabs.items():
  if cab_name not in unavailable_list:
    dist = distance(pick_up, cab_loc).m
    dist_list.append((cab_name, round(dist)))

print(dist_list)
print(min(dist_list, key=lambda x: x[1]))
```

出于示例目的，你手动定义了上车地点和所有车辆的地理坐标为元组，并将车辆的坐标发送到一个字典中，其中键是车辆名称。然后你遍历该字典，对于不在`unavailable_list`中的每辆车，你使用`geopy`计算车辆与上车地点之间的距离。最后，你打印出所有可用车辆及其到上车地点距离的完整列表，以及最近的车辆，产生以下输出：

```
[('cab_26', 2165), ('cab_112', 2861)]
('cab_26', 2165)
```

在这种情况下，`cab_26`是最近的可用车辆。

### 连接空间与非空间数据集

在前面的示例中，你将空间数据（每辆车的位置）和非空间数据（哪些车辆可用）保存在单独的数据结构中。然而，有时将空间和非空间数据组合在同一结构中可能更有利。

考虑一辆车除了可用性之外，可能还需要满足其他条件才能被分配给订单。例如，客户可能需要一辆带有婴儿座椅的车辆。为了找到合适的车辆，你需要依赖一个包含车辆非空间信息以及每辆车与上车地点距离的数据集。对于前者，你可以使用一个仅包含两列的数据集：车辆名称和是否有婴儿座椅。你在此创建它：

```
cabs_list = [
  ('cab_14',1),
  ('cab_79',0),
  ('cab_104',0),
  ('cab_45',1),
  ('cab_26',0),
  ('cab_112',1)
]
```

第二列为`1`的车辆有婴儿座椅。接下来，你将列表转换为`DataFrame`。你还从`dist_list`（你在上一节中生成的可用车辆及其到上车地点距离的列表）创建第二个`DataFrame`：

```
df_cabs = pd.DataFrame(cabs_list, columns =['cab', 'seat'])
df_dist = pd.DataFrame(dist_list, columns =['cab', 'dist'])
```

你现在基于`cab`列合并这些`DataFrame`：

```
df = pd.merge(df_cabs, df_dist, on='cab', how='inner')
```

你使用内连接，这意味着只有同时包含在`df_cabs`和`df_dist`中的车辆才会进入新的`DataFrame`。实际上，由于`df_dist`仅包含当前可用的车辆，这从结果集中排除了不可用的车辆。合并后的`DataFrame`现在同时包含空间数据（每辆车到上车地点的距离）和非空间数据（每辆车是否有婴儿座椅）：

```
 cab  seat  dist
0   cab_26     0  2165
1  cab_112     1  2861
```

你将`DataFrame`转换为元组列表，然后进行筛选，仅保留`seat`字段设置为`1`的行：

```
result_list = list(df.itertuples(index=False,name=None))
result_list = [x for x in result_list if x[1] == 1]
```

你使用`DataFrame`的`itertuples()`方法将每一行转换为元组，然后用`list()`函数将元组包装成列表。

最后一步是确定距离字段值最低的行，该行由索引`2`标识：

```
print(min(result_list, key=lambda x: x[2]))
```

结果如下：

```
('cab_112', 1, 2861)
```

将其与上一节末尾显示的结果进行比较。如你所见，对婴儿座椅的需求导致我们为这项工作选择了一辆不同的车。

## 总结

本章以出租车服务的真实世界示例为例，说明了如何执行空间数据分析。首先，你查看了一个使用 Google 地理编码 API 和`googlemaps` Python 库将人类可读地址转换为地理坐标的示例。然后，你学习了使用 Telegram 机器人从智能手机收集位置数据。接下来，你使用`geopy`和`Shapely`库执行基本的地理空间操作，例如测量点之间的距离和确定点是否在某个区域内。借助这些库、内置的 Python 数据结构和`pandas` `DataFrame`，你设计了一个应用程序，根据各种空间和非空间标准为给定的上车地点识别最佳车辆。

# 10

分析时间序列数据

![](img/chapterart.png)

*时间序列数据*，或*带时间戳的数据*，是按时间顺序索引的一组数据点。常见示例包括经济指数、天气记录和患者健康指标，所有这些都随时间推移而捕获。本章涵盖使用`pandas`库分析时间序列数据并从中提取有意义统计信息的技术。我们将重点分析股票市场数据，但相同的技术可以应用于各种时间序列数据。

## 规则与不规则时间序列

可以为任何随时间变化的变量创建时间序列，这些变化可以以规则或不规则的时间间隔记录。规则间隔更为常见。例如，在金融领域，通常使用时间序列来跟踪股票从一天到下一天的价格，如下所示：

```
Date         Closing Price
-----------  -------------
16-FEB-2022  10.26
17-FEB-2022  10.34
18-FEB-2022  10.99
```

如你所见，此时间序列中的`Date`列包含按时间顺序排列的连续几天的时间戳。相应的数据点（通常称为*观测值*）在`Closing Price`列中呈现。这种类型的时间序列被称为*规则*或*连续*时间序列，因为观测值是在规则间隔内连续进行的。

规则时间序列的另一个示例是车辆的纬度和经度坐标集合，每分钟记录一次，如下所示：

```
Time      Coordinates
-------   ----------------
20:43:00  37.801618, -122.374308
20:44:00  37.796599, -122.379432
20:45:00  37.788443, -122.388526
```

这里的时间戳是时间而不是日期，但它们仍然按时间顺序逐分钟进行。




与常规时间序列不同，*不规则时间序列*用于记录事件按发生或计划发生的时间顺序排列，而非按固定间隔。一个简单的例子是会议日程：

```
Time      Event
-------   ----------------
8:00 AM   Registration
9:00 AM   Morning Sessions
12:10 PM  Lunch
12:30 PM  Afternoon Sessions
```

该数据点的时间戳分布不规则，取决于每个事件预计所需的时间。

不规则时间序列通常用于数据不可预测的应用场景。对于软件开发者来说，典型的不规则时间序列是运行服务器或执行应用程序时遇到的错误日志。错误发生的时间难以预测，且几乎不会以固定间隔出现。再举一例，跟踪电力消耗的应用程序可能使用不规则时间序列来记录随机发生的异常情况，如突发故障和中断。

常规和不规则时间序列的共同点在于，其中的数据点按时间顺序排列。事实上，时间序列分析的关键就在于此。严格的时间顺序使你能够一致地比较时间序列中的事件或值，识别关键统计信息和趋势。

以股票数据为例，时间顺序让你能够跟踪股票随时间的表现。对于车辆的逐分钟地理坐标，你可能会使用相邻坐标对来计算每分钟行驶的距离，然后利用该距离比较车辆每分钟的平均速度。同时，会议日程的时间顺序让你能立即看到每个事件的预期持续时间。

在某些情况下，时间戳本身可能并非分析时间序列所必需；重要的是序列中的记录按时间顺序排列。考虑以下不规则时间序列，它包含你的脚本在尝试使用错误密码连接 MySQL 数据库时可能返回的两条连续错误消息：

```
_mysql_connector.MySQLInterfaceError: Access denied for user
'root'@'localhost' (using password: YES)
NameError: name 'cursor' is not defined
```

第二条错误消息告诉你名为`cursor`的变量未定义。然而，只有查看前一条错误消息才能理解问题的根源：由于密码不正确，无法建立与数据库的连接，因此无法创建`cursor`对象。

分析一系列错误消息是程序员的常见任务，但通常是手动完成，无需编码。在本章的剩余部分，我们将重点讨论具有数值数据点的时间序列，因为这些可以方便地使用 Python 脚本进行分析。具体来说，我们将探讨如何从包含股票市场数据的常规时间序列中提取有意义的信息。

## 常见时间序列分析技术

假设你想分析某只股票在特定时间段内的每日收盘价时间序列。在本节中，你将学习一些常用的分析技术，但首先你需要一些股票数据。

正如你在第 3 章和第 5 章中所看到的，你可以在 Python 脚本中使用`yfinance`库获取股票市场数据。例如，这里你收集 TSLA（特斯拉公司）股票代码过去五个交易日的数据：

```
import yfinance as yf
ticker = 'TSLA'
tkr = yf.Ticker(ticker)
df = tkr.history(period='5d')
```

结果以 pandas DataFrame 的形式呈现，大致如下所示（你的日期和返回的数据会有所不同）：

```
 Open     High      Low    Close    Volume  Dividends  Stock Splits
Date
2022-01-10  1000.00  1059.09   980.00  1058.11  30605000          0             0
2022-01-11  1053.67  1075.84  1038.81  1064.40  22021100          0             0
2022-01-12  1078.84  1114.83  1072.58  1106.21  27913000          0             0
2022-01-13  1109.06  1115.59  1026.54  1031.56  32403300          0             0
2022-01-14  1019.88  1052.00  1013.38  1049.60  24246600          0             0
```

如你所见，DataFrame 以日期为索引，这意味着数据是按时间顺序排列的合适时间序列。有开盘价和收盘价列，以及当日的最高价和最低价列。同时，`Volume`列显示了当日交易的总股数，最右边的两列提供了公司向股东发放的股息和拆股的详细信息。

你可能不需要所有这些列进行分析。事实上，目前你只需要`Close`列。这里你将其打印为 pandas Series：

```
print(df['Close'])
```

该 Series 将类似于以下内容：

```
Date
2022-01-10    1058.11
2022-01-11    1064.40
2022-01-12    1106.21
2022-01-13    1031.56
2022-01-14    1049.60
```

现在你已准备好开始时间序列分析。我们将重点介绍两种常见技术：计算随时间变化的百分比变化，以及在滚动时间窗口内执行聚合计算。你将看到这些技术如何协同工作以揭示数据中的趋势。

### 计算百分比变化

也许最典型的时间序列分析技术是跟踪观测数据随时间的变化。在股票市场数据的情况下，这可能涉及计算股票价值在特定时间间隔内的百分比变化。这样，你就可以量化股票的表现并制定短期投资策略。

从技术上讲，百分比变化是两个不同时间点的值之间的差值（以百分比表示）。因此，要计算这种变化，你需要能够在时间上移动数据点。也就是说，你将较旧的数据点向前移动，使其与较新的数据点对齐；然后你可以比较这些数据点并计算百分比变化。

当时间序列实现为 pandas Series 或 DataFrame 时，你可以使用`shift()`方法按所需周期数在时间上移动数据点。继续我们的 TSLA 股票代码示例，你可能想知道股票收盘价在两天内的变化情况。在这种情况下，你会使用`shift(2)`将两天前的收盘价与给定日期的收盘价对齐。为了了解移动的工作原理，这里你将`Close`列向前移动两天，将结果保存为`2DaysShift`，并将结果与原始`Close`列连接：

```
print(pd.concat([df['Close'], df['Close'].shift(2)], axis=1, keys= ['Close', '2DaysShift']))
```

输出应类似于以下内容：

```
 Close  2DaysShift
Date
2022-01-10  1058.11        NaN
2022-01-11  1064.40        NaN
2022-01-12  1106.21    1058.11
2022-01-13  1031.56    1064.40
2022-01-14  1049.60    1106.21
```

如你所见，`Close`列中的值在`2DaysShift`列中重复出现，偏移了两天。`2DaysShift`中的前两个值为`NaN`，因为对于时间序列中的前两天，你没有两天前的价格。

要找出两天前的价格与给定日期价格之间的百分比变化，你可以取给定日期的值与较早值之间的差值，然后除以较早的值：

```
(df['Close'] - df['Close'].shift(2))/ df['Close'].shift(2)
```




然而，在金融分析中，通常的做法是将新值除以旧值，然后对结果取自然对数。当变化幅度在正负 5%范围内时，这种计算方法能提供几乎精确的百分比变化近似值；即使在正负 20%的范围内，其结果也依然非常接近。在这里，你使用自然对数计算两日百分比差异，并将结果存储为`df`数据框中一个名为`2daysRise`的新列：

```python
import numpy as np
df['2daysRise'] = np.log(df['Close'] / df['Close'].shift(2))
```

你获取某日的收盘价，将其除以两个交易日前的收盘价（通过`shift(2)`获取）。然后，你使用 NumPy 的`log()`函数对结果取自然对数。现在，你可以打印数据框的`Close`和`2daysRise`列：

```python
print(df[['Close','2daysRise']])
```

输出的时间序列将类似于以下内容：

```
 Close   2daysRise
Date
2022-01-10  1058.11        NaN
2022-01-11  1064.40        NaN
2022-01-12  1106.21   0.044455
2022-01-13  1031.56  -0.031339
2022-01-14  1049.60  -0.052530
```

`2daysRise`列显示了股票相对于两天前的百分比变化。同样，该列的前两个值为`NaN`，因为对于时间序列中的前两天，你没有两天前的价格数据。

### 滚动窗口计算

另一种常见的时间序列分析技术是将每个值与*n*个周期内的平均值进行比较。这被称为*滚动窗口计算*：你创建一个固定大小的时间窗口，并在该窗口在时间序列上移动或*滚动*时，对窗口内的值执行聚合计算。以股票数据为例，你可能会使用滚动窗口计算来找出前两天的平均收盘价，然后将当天的收盘价与该平均值进行比较。这将让你了解股价随时间变化的稳定性。

每个 pandas 对象都有一个`rolling()`方法，用于查看值的滚动窗口。在这里，你将其与`shift()`和`mean()`结合使用，以找出特斯拉股票前两天的平均价格：

```python
df['2daysAvg'] = df['Close'].shift(1).rolling(2).mean()
print(df[['Close', '2daysAvg']])
```

在第一行中，你使用`shift(1)`将序列中的数据点向后移动一天。这样做是因为你想在计算平均值以进行比较时，排除当天的价格。接下来，你使用`rolling(2)`形成滚动窗口，表示你希望在计算时使用连续两行的数据。最后，你调用`mean()`方法，为滚动窗口覆盖的每对连续行计算平均值。你将结果存储在一个名为`2daysAvg`的新列中，并将其与`Close`列一起打印。生成的数据框将类似于这样：

```
 Close  2daysAvg
Date
2022-01-10  1058.11      NaN
2022-01-11  1064.40      NaN
2022-01-12  1106.21  1061.26
2022-01-13  1031.56  1085.30
2022-01-14  1049.60  1068.89
```

`2daysAvg`列中的价格是前两个交易日的平均值。例如，分配给`2022-01-12`的值是`2022-01-10`和`2022-01-11`两天价格的平均值。

### 计算滚动平均值的百分比变化

给定前两天收盘价的滚动平均值，下一个合乎逻辑的步骤是计算每天价格与其相关滚动平均值之间的百分比变化。在这里，你执行该计算，再次使用自然对数来近似百分比变化：

```python
df['2daysAvgRise'] = np.log(df['Close'] / df['2daysAvg'])
print(df[['Close','2daysRise','2daysAvgRise']])
```

你将结果存储在一个名为`2daysAvgRise`的新列中。然后，你将`Close`、`2daysRise`和`2daysAvgRise`列一起打印。输出将类似于以下内容：

```
 Close  2daysRise  2daysAvgRise
Date
2022-01-10  1058.11        NaN          NaN
2022-01-11  1064.40        NaN          NaN
2022-01-12  1106.21   0.044455     0.041492
2022-01-13  1031.56  -0.031339    -0.050793
2022-01-14  1049.60  -0.052530    -0.018202
```

对于这个特定的时间序列，新创建的两个指标`2daysRise`和`2daysAvgRise`都显示出负值和正值。这表明在观察期间，该股票的收盘价波动较大。当然，你自己的结果可能会揭示不同的趋势。

## 多变量时间序列

*多变量时间序列*是指包含多个随时间变化的变量的时间序列。例如，当你最初通过`yfinance`库获取特斯拉股票数据时，它就是一个多变量时间序列，因为它不仅包含了股票的收盘价，还包含了每天的开盘价、最高价、最低价以及其他几个数据点。在这种情况下，多变量时间序列跟踪的是同一对象（单只股票）的多个特征。其他多变量时间序列可能跟踪多个不同对象的同一特征，例如收集同一时间段内多只股票的收盘价。

在下面的脚本中，你创建第二种类型的多变量时间序列，获取多个股票代码五天的股票数据：

```python
import pandas as pd
import yfinance as yf
stocks = pd.DataFrame()
tickers = ['MSFT','TSLA','GM','AAPL','ORCL','AMZN']
for ticker in tickers:
  tkr = yf.Ticker(ticker)
  hist = tkr.history(period='5d')
  hist = pd.DataFrame(hist[['Close']].rename(columns={'Close': ticker}))
  if stocks.empty:
    stocks = hist
  else:
    stocks = stocks.join(hist)
```

你首先定义`stocks`数据框，用于累积多个股票代码的收盘价。然后你定义一个股票代码列表并遍历该列表，使用`yfinance`库获取每个股票代码最近五天的数据。在循环内部，你将`yfinance`返回的`hist`数据框缩减为一个单列数据框，其中包含给定股票的收盘价，以及相应的时间戳作为索引。然后你检查`stocks`数据框是否为空。如果为空，说明这是你第一次进入循环，因此你用`hist`数据框初始化`stocks`数据框。在后续的迭代中，`stocks`将不为空，因此你将当前的`hist`数据框连接到`stocks`数据框，将另一只股票的收盘价添加到数据集中。需要`if/else`结构是因为你无法对空数据框执行连接操作。

生成的`stocks`数据框将类似于以下内容：

```
 MSFT    TSLA     GM    AAPL   ORCL     AMZN
Date
2022-01-10  314.26  1058.11  61.07  172.19  89.27  3229.71
2022-01-11  314.98  1064.40  61.45  175.08  88.48  3307.23
2022-01-12  318.26  1106.21  61.02  175.52  88.30  3304.13
2022-01-13  304.79  1031.56  61.77  172.19  87.79  3224.28
2022-01-14  310.20  1049.60  61.09  173.07  87.69  3242.76
```

你得到了一个多变量时间序列，不同的列显示了不同股票在相同时间段内的收盘价。

### 处理多变量时间序列

处理多变量时间序列与处理单变量时间序列类似，不同之处在于你必须处理每行中的多个变量。因此，你的计算通常发生在遍历序列中各列的循环内部。例如，假设你想筛选`stocks`数据框，剔除那些在给定期间内至少有一次价格跌幅超过某个阈值（比如 3%）低于前一天价格的股票代码。在这里，你遍历各列并分析每个股票代码的数据，以确定哪些股票应保留在数据框中：



### 分析变量间的依赖关系

分析多元时间序列时，一项常见任务是识别数据集中不同变量之间是否存在关系。这些关系可能存在，也可能不存在。例如，股票的开盘价和收盘价之间很可能存在一定程度的依赖关系，因为在特定交易日，收盘价与开盘价的差异通常不会超过几个百分点。另一方面，你可能无法发现来自不同经济部门的两只股票的收盘价之间存在依赖关系。

本节将介绍一些验证时间序列变量间是否存在关系的技术。为了演示，我们将研究股票价格变动与其成交量之间是否存在依赖关系。首先，运行以下脚本获取一个月的股票数据用于分析：

```python
import yfinance as yf
import numpy as np
ticker = 'TSLA'
tkr = yf.Ticker(ticker)
df = tkr.history(period='1mo')
```

如你所见，`yfinance` 生成了一个包含多列的 `DataFrame` 形式的多元时间序列。在本例中，你只需要其中两列：`Close` 和 `Volume`。因此，你相应地缩减了 `DataFrame`，并将 `Close` 列重命名为 `Price`：

```python
df = df[['Close','Volume']].rename(columns={'Close': 'Price'})
```

为了确定 `Price` 和 `Volume` 列之间是否存在关系，你应该计算每一列的每日百分比变化。这里，你使用 `shift(1)` 和 NumPy 的 `log()` 函数（如前所述）计算 `Price` 列的每日百分比变化，并将结果存储在新的 `priceRise` 列中：

```python
df['priceRise'] = np.log(df['Price'] / df['Price'].shift(1))
```

你使用相同的技术创建 `volumeRise` 列，该列显示成交量相对于前一天的百分比变化：

```python
df['volumeRise'] = np.log(df['Volume'] / df['Volume'].shift(1))
```

如前所述，自然对数在 +/- 20% 的范围内提供了百分比变化的近似值。虽然 `volumeRise` 列中的某些值可能超出此范围，但你仍然可以在这里使用 `log()`，因为本例不需要很高的精度；股市分析通常更侧重于预测趋势，而非寻找精确值。

如果你现在打印 `df` `DataFrame`，它将如下所示：

```
 Price    Volume  priceRise  volumeRise
Date
2021-12-15   975.98  25056400        NaN         NaN
2021-12-16   926.91  27590500  -0.051585    0.096342
2021-12-17   932.57  33479100   0.006077    0.193450
2021-12-20   899.94  18826700  -0.035616   -0.575645
2021-12-21   938.53  23839300   0.041987    0.236059
2021-12-22  1008.86  31211400   0.072271    0.269448
2021-12-23  1067.00  30904400   0.056020   -0.009885
2021-12-27  1093.93  23715300   0.024935   -0.264778
2021-12-28  1088.46  20108000  -0.005013   -0.165003
2021-12-29  1086.18  18718000  -0.002097   -0.071632
2021-12-30  1070.33  15680300  -0.014700   -0.177080
2021-12-31  1056.78  13528700  -0.012750   -0.147592
2022-01-03  1199.78  34643800   0.126912    0.940305
2022-01-04  1149.58  33416100  -0.042733   -0.036081
2022-01-05  1088.11  26706600  -0.054954   -0.224127
2022-01-06  1064.69  30112200  -0.021758    0.120020
2022-01-07  1026.95  27919000  -0.036090   -0.075623
2022-01-10  1058.11  30605000   0.029891    0.091856
2022-01-11  1064.40  22021100   0.005918   -0.329162
2022-01-12  1106.21  27913000   0.038537    0.237091
2022-01-13  1031.56  32403300  -0.069876    0.149168
2022-01-14  1049.60  24246600   0.017346   -0.289984
```

如果价格和成交量之间存在依赖关系，你会预期价格的高于平均值的变化（即波动性增加）与成交量的高于平均值的变化相关联。为了验证这一点，你应该为 `priceRise` 列设置一个阈值，并仅查看价格百分比变化超过该阈值的行。例如，查看此特定输出中 `priceRise` 列的值，你可能会选择 5% 的阈值。另一个数据集可能建议不同的阈值，例如 3% 或 7%。其思想是只有少数记录应超过阈值，因此作为一般规则，股票波动性越大，阈值应设得越高。

这里你仅打印 `priceRise` 超过阈值的行：

```python
print(df[abs(df['priceRise']) > .05])
```

你使用 `abs()` 函数获取百分比变化的绝对值，这样例如 `0.06` 和 `-0.06` 都满足此处指定的条件。根据前面显示的样本数据，你最终得到以下结果：

```
 Price    Volume  priceRise  volumeRise
Date
2021-12-16   926.91  27590500  -0.051585    0.096342
2021-12-22  1008.86  31211400   0.072271    0.269448
2021-12-23  1067.00  30904400   0.056020   -0.009885
2022-01-03  1199.78  34643800   0.126912    0.940305
2022-01-05  1088.11  26706600  -0.054954   -0.224127
2022-01-13  1031.56  32403300  -0.069876    0.149168
```

接下来，你计算整个序列的平均成交量变化：

```python
print(df['volumeRise'].mean().round(4))
```

对于这个特定序列，结果如下：

```
-0.0016
```

最后，你仅计算那些价格变化高于平均值的行的平均成交量变化。如果结果大于整个序列的平均成交量变化，你就会知道波动性增加与成交量增加之间存在联系：

```python
print(df[abs(df['priceRise']) > .05]['volumeRise'].mean().round(4))
```

对于这个特定序列，你得到的结果是：

```
0.2035
```



如你所见，基于筛选后序列计算的平均成交量变化远高于基于整个序列计算的平均成交量变化。这表明价格波动性与销售量波动性之间可能存在正相关关系。

## 总结

正如你在本章所学，时间序列是按时间顺序组织的数据集，其中一到多个变量随时间变化。以股市数据为例，你了解了使用 pandas 分析时间序列数据以从中提取有用统计信息的一些技巧。你学会了如何移动时间序列中的数据点以计算随时间的变化。你还学会了执行滚动窗口计算，即在整个序列上移动的固定时间间隔内的聚合。这些技巧共同帮助你判断数据中的趋势。最后，你了解了识别多元时间序列中不同变量之间依赖关系的方法。

# 11 从数据中获取洞察

![](img/chapterart.png)

公司每天都会生成大量原始事实、数字和事件形式的数据，但所有这些数据到底能告诉你什么？要从数据中提取知识并获得洞察，你需要对其进行转换、分析和可视化。换句话说，你需要将原始数据转化为有意义的信息，以便用于决策、回答问题和解决问题。

考虑一家收集大量客户交易数据的超市案例。超市的分析师可能希望研究这些数据，以深入了解客户的购买偏好。特别是，他们可能希望执行*购物篮分析*，这是一种数据挖掘技术，用于分析交易并识别经常一起购买的商品。掌握了这些知识，超市就能做出更明智的商业决策——例如，关于商店内商品的布局，或者如何将商品捆绑成折扣套餐。

在本章中，我们将详细探讨这个案例，研究如何通过使用 Python 执行购物篮分析从交易数据中获取洞察。你将学习如何使用 `mlxtend` 库和 Apriori 算法来识别经常一起购买的商品，并了解如何利用这些知识做出明智的商业决策。

尽管识别买家偏好将是本章的重点，但这并非购物篮分析的唯一应用。该技术也用于电信、网络使用挖掘、银行和医疗保健等领域。例如，在网络使用挖掘中，购物篮分析可以确定网页用户接下来可能访问的位置，并生成经常一起访问的页面关联。

## 关联规则

购物篮分析是基于对象在同一交易中的共现来衡量对象之间关系强度的方法。对象之间的关系表示为*关联规则*，其表示如下：

```
X -> Y
```

`X` 和 `Y` 分别称为规则的*前项*和*后项*，代表不同的*项集*，即来自被挖掘的交易数据的一个或多个商品的组。例如，描述商品 *curd* 和 *sour cream* 之间关系的关联规则可以表示为：

```
curd -> sour cream
```

在这种情况下，`curd` 是前项，`sour cream` 是后项。该规则断言，购买 curd 的人也可能购买 sour cream。

单独来看，这样的关联规则实际上并不能告诉你太多信息。成功进行购物篮分析的关键是使用交易数据，根据各种指标评估关联规则的强度。为了演示，我们举一个简单的例子。假设我们有 100 笔客户交易，其中 25 笔包含 curd，30 笔包含 sour cream。在这 30 笔包含 sour cream 的交易中，有 20 笔也包含 curd。表 11-1 总结了这些数据。

|  | **Curd** | **Sour cream** | **Curd and sour cream** | **Total** |
| --- | --- | --- | --- | --- |
| **Transactions** | 25 | 30 | 20 | 100 |

表 11-1：Curd 和 Sour cream 的交易数据

根据这些交易数据，我们可以使用支持度、置信度和提升度等指标来评估关联规则 `curd -> sour cream` 的强度。这些指标将帮助我们衡量 curd 和 sour cream 之间是否确实存在关联。

### 支持度

*支持度*是包含一个或多个商品的交易数与总交易数的比率。例如，示例交易数据中 curd 的支持度可以计算如下：

```
support(curd) = curd/total = 25/100 = 0.25
```

在关联规则的上下文中，支持度是同时包含前项和后项的交易数与总交易数的比率。因此，关联规则 `curd -> sour cream` 的支持度为：

```
support(curd -> sour cream) = (curd & sour cream)/total = 20/100 = 0.2
```

支持度指标的范围在 0 到 1 之间，它告诉你某个项集在交易中出现的百分比。在这种情况下，我们可以看到 20% 的交易同时包含了 curd 和 sour cream。对于任何给定的关联规则，支持度是对称的；也就是说，`curd -> sour cream` 的支持度与 `sour cream -> curd` 的支持度相同。

### 置信度

关联规则的*置信度*是同时购买前项和后项的交易数与购买前项的交易数的比率。换句话说，置信度衡量的是包含前项的交易中也包含后项的比例。关联规则 `curd -> sour cream` 的置信度可以计算如下：

```
confidence(curd -> sour cream) = (curd & sour cream)/curd = 20/25 = 0.8
```

你可以将其解释为：如果一个客户购买了 curd，那么他们也购买了 sour cream 的可能性是 80%。

与支持度一样，置信度也在 0 到 1 的范围内，但与支持度不同，置信度不是对称的。这意味着规则 `curd -> sour cream` 的置信度可能与规则 `sour cream -> curd` 的置信度不同，如下所示：

```
confidence(sour cream -> curd) = (curd & sour cream)/sour cream = 20/30 = 0.66
```

在这种情况下，当关联规则的前项和后项互换时，你会得到一个较低的置信度值。这告诉你，购买 sour cream 的人也购买 curd 的可能性，低于购买 curd 的人也购买 sour cream 的可能性。

### 提升度

*提升度*评估关联规则相对于规则中出现的商品随机共现的强度。关联规则 `curd -> sour cream` 的提升度是 `curd -> sour cream` 的观测支持度与假设 curd 和 sour cream 相互独立时期望的支持度的比率。可以计算如下：

```
lift(sour cream -> curd) = support(curd & sour cream)/(support(curd)*support(sour cream))
                         = 0.2/(0.25*0.3) = 2.66
```



提升值是对称的——如果你交换前项和后项，提升值保持不变。提升值的可能范围从 0 到无穷大，提升比率越大，关联性越强。具体来说，提升比率大于 1 表明前项和后项之间的关系比它们独立时预期的要强，意味着这两件商品经常被一起购买。提升比率等于 1 表示前项和后项之间没有相关性。提升比率小于 1 则表明前项和后项之间存在负相关，意味着它们不太可能被一起购买。在这种情况下，你可以将 2.66 的提升比率解释为：当顾客购买凝乳时，他们同时购买酸奶油的预期概率增加了 166%。

## Apriori 算法

你已经了解了什么是关联规则，也看到了一些评估其强度的指标，但如何为购物篮分析实际生成关联规则呢？一种方法是使用*Apriori 算法*，这是一种分析交易数据的自动化流程。概括来说，该算法包含两个步骤：

1.  识别数据集中所有的*频繁项集*，即出现在许多交易中的一项或多项的组合。算法通过找出所有支持度值超过特定阈值的项或项组来实现这一点。

2.  为这些频繁项集生成关联规则，方法是考虑每个项集的所有可能二分划分（即将项集划分为前项组和后项组的所有方式），并为每个划分计算一组关联指标。

一旦生成了关联规则，你就可以根据上一节讨论的指标对其进行评估。

一些第三方 Python 库提供了 Apriori 算法的实现。其中之一是`mlxtend`库。`mlxtend`是*machine learning extensions*（机器学习扩展）的缩写，包含用于执行多种常见数据科学任务的工具。在本节中，我们将通过一个示例，使用`mlxtend`的 Apriori 算法实现来演示购物篮分析。但首先，使用`pip`安装`mlxtend`库，如下所示：

```
$ pip install mlxtend
```

### 创建交易数据集

要进行购物篮分析，你需要一些示例交易数据。为简单起见，你可以只使用少量交易，定义为一个列表的列表，如下所示：

```
transactions = [
 ['curd', 'sour cream'], ['curd', 'orange', 'sour cream'],
 ['bread', 'cheese', 'butter'], ['bread', 'butter'], ['bread', 'milk'],
 ['apple', 'orange', 'pear'], ['bread', 'milk', 'eggs'], ['tea', 'lemon'],
 ['curd', 'sour cream', 'apple'], ['eggs', 'wheat flour', 'milk'],
 ['pasta', 'cheese'], ['bread', 'cheese'], ['pasta', 'olive oil', 'cheese'],
 ['curd', 'jam'], ['bread', 'cheese', 'butter'],
 ['bread', 'sour cream', 'butter'], ['strawberry', 'sour cream'],
 ['curd', 'sour cream'], ['bread', 'coffee'], ['onion', 'garlic']
]
```

每个内部列表包含单次交易的项集，整个`transactions`列表总共包含 20 笔交易。为了保持原始凝乳/酸奶油示例中定义的数量比例，数据集包含五笔包含凝乳的交易，六笔包含酸奶油的交易，以及四笔同时包含凝乳和酸奶油的交易。

要将交易数据输入`mlxtend`的 Apriori 算法，你需要将其转换为*独热编码的布尔数组*，这是一种结构，其中每列代表一个可购买的商品，每行代表一笔交易，每个值要么是`True`，要么是`False`（如果交易包含该特定商品则为`True`，否则为`False`）。这里你使用`mlxtend`的`TransactionEncoder`对象执行必要的转换：

```
import pandas as pd
from mlxtend.preprocessing import TransactionEncoder

❶ encoder = TransactionEncoder()
❷ encoded_array = encoder.fit(transactions).transform(transactions)
❸ df_itemsets = pd.DataFrame(encoded_array, columns=encoder.columns_)
```

你创建一个`TransactionEncoder`对象❶，并用它将`transactions`列表的列表转换为一个名为`encoded_array`的独热编码布尔数组❷。然后你将该数组转换为一个名为`df_itemsets`的 pandas DataFrame❸，其片段如下所示：

```
 apple  bread  butter  cheese  coffee   curd   eggs  ...
0   False  False   False   False   False   True  False  ...
1   False  False   False   False   False   True  False  ...
2   False   True    True    True   False  False  False  ...
3   False   True    True   False   False  False  False  ...
4   False   True   False   False   False  False  False  ...
5    True  False   False   False   False  False  False  ...
6   False   True   False   False   False  False   True  ...
--snip--

[20 rows x 20 columns]
```

该 DataFrame 由 20 行和 20 列组成，其中行代表交易，列代表商品。要确认原始列表的列表包含了 20 笔交易，涉及 20 种可能的商品，请使用以下代码：

```
print('Number of transactions: ', len(transactions))
print('Number of unique items: ', len(set(sum(transactions, []))))
```

两种情况下，你都应该得到`20`。

### 识别频繁项集

现在交易数据已处于可用格式，你可以使用`mlxtend`的`apriori()`函数来识别交易数据中所有的频繁项集——即所有支持度指标足够高的项或项组。方法如下：

```
from mlxtend.frequent_patterns import apriori
frequent_itemsets = apriori(df_itemsets, min_support=0.1, use_colnames=True)
```

你从`mlxtend.frequent_patterns`模块导入`apriori()`函数。然后调用该函数，将包含交易数据的 DataFrame 作为第一个参数传递。你还将`min_support`参数设置为`0.1`，以返回支持度至少为 10%的项集。（记住，支持度指标表示一个项或项组出现在交易中的百分比。）你将`use_colnames`设置为`True`，以便通过名称（如`curd`或`sour cream`）而不是索引号来识别每个项集中包含的列。结果，`apriori()`返回以下 DataFrame：

```
 support                 itemsets
0      0.10                  (apple)
1      0.40                  (bread)
2      0.20                 (butter)
3      0.25                 (cheese)
4      0.25                   (curd)
5      0.10                   (eggs)
6      0.15                   (milk)
7      0.10                 (orange)
8      0.10                  (pasta)
9      0.30             (sour cream)
10     0.20          (bread, butter)
11     0.15          (bread, cheese)
12     0.10            (bread, milk)
13     0.10         (cheese, butter)
14     0.10          (pasta, cheese)
15     0.20       (sour cream, curd)
16     0.10             (milk, eggs)
17     0.10  (bread, cheese, butter)
```

如前所述，一个项集可以由一个或多个商品组成，实际上，`apriori()`返回了几个单项项集。最终，`mlxtend`在制定关联规则时会省略这些单项项集，但它仍然需要*所有*频繁项集（包括单项的）的数据才能成功生成规则。不过，出于兴趣，你可能此时只想查看那些包含多个商品的项集。为此，首先向`frequent_itemsets` DataFrame 添加一个`length`列，如下所示：

```
frequent_itemsets['length'] = frequent_itemsets['itemsets'].apply(lambda itemset: len(itemset))
```

然后，使用 pandas 的选择语法过滤 DataFrame，仅保留`length`字段为`2`或更大的行：

```
print(frequent_itemsets[frequent_itemsets['length'] >= 2])
```



你将看到以下结果，其中不包含任何单元素项集：

```
10     0.20          (bread, butter)       2
11     0.15          (bread, cheese)       2
12     0.10            (bread, milk)       2
13     0.10         (cheese, butter)       2
14     0.10          (pasta, cheese)       2
15     0.20       (sour cream, curd)       2
16     0.10             (milk, eggs)       2
17     0.10  (bread, cheese, butter)       3
```

然而，需要重申的是，`mlxtend` 在生成关联规则时需要所有频繁项集的信息。因此，请确保你实际上没有从原始的 `frequent_itemsets` DataFrame 中删除任何行。

### 生成关联规则

你已经识别出了所有满足所需支持度阈值的项集。Apriori 算法的第二步是为这些项集生成关联规则。为此，你需要使用 `mlxtend` 的 `frequent_patterns` 模块中的 `association_rules()` 函数：

```python
from mlxtend.frequent_patterns import association_rules
rules = association_rules(frequent_itemsets, metric="confidence", min_threshold=0.5)
```

这里你调用了 `association_rules()` 函数，并将 `frequent_itemsets` DataFrame 作为第一个参数传入。你还选择了一个评估规则的度量标准，并为该度量标准设置了一个阈值。具体来说，你指定该函数只返回置信度度量值为 0.5 或更高的关联规则。如前一节所述，该函数将自动跳过为单成员项集生成规则。

`association_rules()` 函数以 DataFrame 的形式返回规则，其中每一行代表一条关联规则。该 DataFrame 包含前件、后件以及各种度量标准的列，包括支持度、置信度和提升度。这里，你打印了部分列：

```python
print(rules.iloc[:,0:7])
```

你将看到以下输出：

```
 antecedents    consequents  antecedent sup. consequent sup.  support  confidence    lift
0          (bread)       (butter)           0.40            0.20     0.20    0.500000 2.500000
1         (butter)        (bread)           0.20            0.40     0.20    1.000000 2.500000
2         (cheese)        (bread)           0.25            0.40     0.15    0.600000 1.500000
3           (milk)        (bread)           0.15            0.40     0.10    0.666667 1.666667
4         (butter)       (cheese)           0.20            0.25     0.10    0.500000 2.000000
5          (pasta)       (cheese)           0.10            0.25     0.10    1.000000 4.000000
6     (sour cream)         (curd)           0.30            0.25     0.20    0.666667 2.666667
7           (curd)   (sour cream)           0.25            0.30     0.20    0.800000 2.666667
8           (milk)         (eggs)           0.15            0.10     0.10    0.666667 6.666667
9           (eggs)         (milk)           0.10            0.15     0.10    1.000000 6.666667
10 (bread, cheese)       (butter)           0.15            0.20     0.10    0.666667 3.333333
11 (bread, butter)       (cheese)           0.20            0.25     0.10    0.500000 2.000000
12(cheese, butter)        (bread)           0.10            0.40     0.10    1.000000 2.500000
13        (butter)(bread, cheese)           0.20            0.15     0.10    0.500000 3.333333

[14 rows x 7 columns]
```

审视这些规则，有些可能看起来是冗余的。例如，既有 `bread -> butter` 规则，也有 `butter -> bread` 规则。同样，基于 `(bread, cheese, butter)` 项集有几条规则。部分原因在于，正如本章前面所指出的，置信度不是对称的；如果你交换规则中的前件和后件，置信度值可能会改变。此外，对于一个三成员项集，提升度会根据哪些物品属于前件、哪些属于后件而变化。因此，`(bread, cheese) -> butter` 的提升度与 `(bread, butter) -> cheese` 的不同。

### 可视化关联规则

正如你在第 8 章所学，可视化是分析数据的一种简单而强大的技术。在购物篮分析的背景下，可视化提供了一种便捷的方式来评估一组关联规则的强度，方法是查看不同前件/后件对的度量标准。在本节中，你将使用 Matplotlib 将上一节生成的关联规则可视化为带注释的热力图。

*热力图*是一种网格状的图表，其中单元格通过颜色编码来表示其值。在这个例子中，你将创建一个显示各种关联规则提升度度量的热力图。你将把所有前件沿 y 轴排列，后件沿 x 轴排列，并在规则的前件和后件相交的区域填充颜色，以表示该规则的提升度值。颜色越深，提升度越高。

要创建可视化，你首先创建一个空的 DataFrame，并将之前创建的 `rules` DataFrame 的 `antecedents`、`consequents` 和 `lift` 列复制进去：

```python
rules_plot = pd.DataFrame()
rules_plot['antecedents']= rules['antecedents'].apply(lambda x: ','.join(list(x)))
rules_plot['consequents']= rules['consequents'].apply(lambda x: ','.join(list(x)))
rules_plot['lift']= rules['lift'].apply(lambda x: round(x, 2))
```

你使用 lambda 函数将 `rules` DataFrame 中 `antecedents` 和 `consequents` 列的值转换为字符串，这将使它们更容易在可视化中用作标签。最初这些值是 frozensets，即 Python 集合的不可变版本。你使用另一个 lambda 函数将提升度值四舍五入到两位小数。

接下来，你需要将新创建的 `rules_plot` DataFrame 转换为一个矩阵，用于创建热力图，其中后件水平排列，前件垂直排列。为此，你可以对 `rules_plot` 进行重塑，使 `antecedents` 列中的唯一值形成索引，`consequents` 列中的唯一值成为新列，同时 `lift` 列的值用于填充重塑后的 DataFrame 的值。你可以使用 `rules_plot` DataFrame 的 `pivot()` 方法来实现这一点，如下所示：

```python
pivot = rules_plot.pivot(index = 'antecedents', columns = 'consequents', values= 'lift')
```

你指定 `antecedents` 和 `consequents` 列作为结果 `pivot` DataFrame 的轴，并使用 `lift` 列作为值。如果你打印 `pivot`，它将如下所示：

```
consequents    bread  butter  cheese  cheese,bread  curd  eggs  milk  sour cream
antecedents                                                                     
bread            NaN    2.50     NaN           NaN   NaN   NaN   NaN         NaN
bread,butter     NaN     NaN     2.0           NaN   NaN   NaN   NaN         NaN
butter          2.50     NaN     2.0          3.33   NaN   NaN   NaN         NaN
cheese          1.50     NaN     NaN           NaN   NaN   NaN   NaN         NaN
cheese,bread     NaN    3.33     NaN           NaN   NaN   NaN   NaN         NaN
cheese,butter   2.50     NaN     NaN           NaN   NaN   NaN   NaN         NaN
curd             NaN     NaN     NaN           NaN   NaN   NaN   NaN        2.67
eggs             NaN     NaN     NaN           NaN   NaN   NaN  6.67         NaN
milk            1.67     NaN     NaN           NaN   NaN  6.67   NaN         NaN
pasta            NaN     NaN     4.0           NaN   NaN   NaN   NaN         NaN
sour cream       NaN     NaN     NaN           NaN  2.67   NaN   NaN         NaN
```



这个 DataFrame 包含了构建热力图所需的一切：索引值（前项）将成为 y 轴标签，列名（后项）将成为 x 轴标签，而数字和`NaN`组成的网格将成为绘图的值。（在此上下文中，`NaN`表示该前项/后项对未生成任何关联规则。）接下来，你将这些组件提取到单独的变量中：

```python
antecedents = list(pivot.index.values)
consequents = list(pivot.columns)
import numpy as np
pivot = pivot.to_numpy()
```

现在，你将 y 轴标签存储在`antecedents`列表中，x 轴标签存储在`consequents`列表中，绘图值存储在`pivot` NumPy 数组中。你在以下脚本中使用所有这些组件，用 Matplotlib 构建热力图：

```python
import matplotlib
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots()
❶ im = ax.imshow(pivot, cmap = 'Reds')
ax.set_xticks(np.arange(len(consequents)))
ax.set_yticks(np.arange(len(antecedents)))
ax.set_xticklabels(consequents)
ax.set_yticklabels(antecedents)
❷ plt.setp(ax.get_xticklabels(), rotation=45, ha="right",
         rotation_mode="anchor")
❸ for i in range(len(antecedents)):
  for j in range(len(consequents)):
  ❹ if not np.isnan(pivot[i, j]):
    ❺ text = ax.text(j, i, pivot[i, j], ha="center", va="center")
ax.set_title("Lift metric for frequent itemsets")
fig.tight_layout()
plt.show()
```

第 8 章已经介绍了使用 Matplotlib 绘图的关键点。这里，我们只考虑这个特定示例中涉及的代码行。`imshow()`方法将`pivot`数组中的数据转换为颜色编码的二维图像❶。通过该方法的`cmap`参数，你可以指定如何将数组中的数值映射到颜色。Matplotlib 提供了多种内置的颜色映射方案供你选择，包括这里使用的`Reds`映射。

创建轴标签后，你使用`setp()`方法将 x 轴标签旋转 45 度❷。这有助于将标签适配到分配的水平空间内。然后，你遍历`pivot`数组中的数据❸，并使用`text()`方法为热力图中的每个方格创建文本注释❺。前两个参数`j`和`i`是标签的 x 和 y 坐标。下一个参数`pivot[i, j]`是标签的文本，其余参数设置标签的对齐方式。在调用`text()`方法之前，你使用`if`语句过滤掉没有任何提升度数据的前项/后项对❹。否则，热力图的每个空白方格中都会出现一个`NaN`标签。

图 11-1 展示了最终的可视化结果。

![一张图表，产品沿 x 轴和 y 轴排列。在某些产品的交叉点处，一个阴影方格包含这些产品的提升度指标。数值越高，阴影越深。](img/f11001.png)

图 11-1：示例关联规则的提升度热力图

热力图帮助你根据阴影的深浅，立即看出哪些关联规则具有最高的提升度值。观察这个可视化结果，你可以高度确信地判断，购买牛奶的顾客也很可能购买鸡蛋。同样，你可以相当确定购买意大利面的顾客也会购买奶酪。其他关联，如黄油和奶酪，也存在，但正如你所看到的，它们并没有得到提升度指标的强力支持。

热力图还说明了提升度指标的对称性。例如，观察`bread -> butter`和`butter -> bread`规则的值，它们是相同的。然而，你可能会注意到，图中一些前项/后项对的提升度值并不对称。例如，`cheese -> bread`规则的提升度显示为`1.5`，但图中没有`bread -> cheese`的提升度值。这是因为当你最初使用 mlxtend 的`association_rules()`函数生成关联规则时，你设置了 50%的置信度阈值。这排除了许多潜在的关联规则，包括`bread -> cheese`，其置信度为 37.5%，而`cheese -> bread`的置信度为 60%。因此，没有`bread -> cheese`规则的数据可供绘图。

## 从关联规则中获取可操作的洞察

使用 Apriori 算法，你从一批示例交易数据中识别出了频繁项集，并基于这些项集生成了关联规则。这些规则本质上告诉你，如果顾客购买了一种产品，他们购买另一种产品的可能性有多大。通过将规则的提升度指标可视化在热力图上，你看到了哪些规则特别有说服力。接下来需要考虑的逻辑问题是，企业如何实际从这些信息中获益。

在本节中，我们将探讨企业从一组关联规则中获取有用洞察的两种不同方式。我们将研究如何根据顾客已购买的商品生成产品推荐，以及如何根据频繁项集高效地规划折扣。这两种应用都有潜力在为企业增加收入的同时，为顾客提供更好的体验。

### 生成推荐

当一件商品出现在顾客的购物篮中后，接下来最可能添加哪件商品？当然，你无法确定，但你可以根据从交易数据中挖掘出的关联规则进行预测。这个预测的结果可以构成一组推荐的基础，这些推荐是与购物篮中当前商品经常一起购买的商品。零售商通常使用此类推荐向顾客展示他们可能想购买的其他商品。

生成此类推荐最自然的方式可能是查看所有以购物篮中当前商品为前项的关联规则。然后，你识别出最强的规则——可能是置信度值最高的三条规则——并提取它们的后项。以下示例展示了如何为商品*butter*执行此操作。你首先使用 pandas 库的过滤功能查找*butter*为前项的规则：

```python
butter_antecedent = rules[rules['antecedents'] == {'butter'}][['consequents','confidence']]
            .sort_values('confidence', ascending = False)
```

这里你按`confidence`列对规则进行排序，以便置信度最高的规则出现在`butter_antecedent` DataFrame 的开头。接下来，你使用列表推导式提取前三个后项：

```python
butter_consequents = [list(item) for item in butter_antecedent.iloc[0:3:,]['consequents']]
```

在这个列表推导式中，你遍历`butter_antecedent` DataFrame 中的`consequents`列，获取前三个值。基于`butter_consequents`列表，你可以生成一个推荐：

```python
item = 'butter'
print('Items frequently bought together with', item, 'are:', butter_consequents)
```

推荐结果将如下所示：

```
Items frequently bought together with butter are: [['bread'], ['cheese'], ['cheese', 'bread']]
```

这表明购买黄油的顾客也经常购买面包或奶酪，或者两者都买。

### 基于关联规则规划折扣

为频繁项集生成的关联规则也可用于选择哪些产品进行折扣。理想情况下，你应该在每个重要的产品组中都有一件折扣商品，以满足尽可能多的顾客。换句话说，你应该在每个频繁项集中选择一件商品进行折扣。



要完成此任务，首先需要一组可供处理的频繁项集。不幸的是，之前由 `association_rules()` 函数生成的 `rules` 数据框虽然包含前件和后件列，却没有包含规则的完整项集。因此，你需要通过合并 `antecedents` 和 `consequents` 列来创建一个 `itemsets` 列，如下所示：

```python
from functools import reduce
rules['itemsets'] = rules[['antecedents', 'consequents']].apply(lambda x:
                reduce(frozenset.union, x), axis=1)
```

这里使用了 Python `functools` 模块中的 `reduce()` 函数，对 `antecedents` 和 `consequents` 列的值应用 `frozenset.union()` 方法。这会将这两列中独立的冻结集合合并为一个。

为了查看结果，你可以打印新创建的 `itemsets` 列以及 `antecedents` 和 `consequents` 列：

```python
print(rules[['antecedents','consequents','itemsets']])
```

输出将如下所示：

```
 antecedents      consequents                 itemsets
0           (butter)          (bread)          (butter, bread)
1            (bread)         (butter)          (butter, bread)
2           (cheese)          (bread)          (bread, cheese)
3             (milk)          (bread)            (milk, bread)
4           (butter)         (cheese)         (butter, cheese)
5            (pasta)         (cheese)          (pasta, cheese)
6       (sour cream)           (curd)       (sour cream, curd)
7             (curd)     (sour cream)       (sour cream, curd)
8             (milk)           (eggs)             (milk, eggs)
9             (eggs)           (milk)             (milk, eggs)
10  (butter, cheese)          (bread)  (bread, butter, cheese)
11   (butter, bread)         (cheese)  (butter, cheese, bread)
12   (bread, cheese)         (butter)  (bread, butter, cheese)
13          (butter)  (bread, cheese)  (butter, cheese, bread)
```

请注意，新的 `itemsets` 列中存在一些重复项。如前所述，同一个项集可能形成多条关联规则，因为物品的顺序会影响某些规则度量。然而，对于当前任务，项集中物品的顺序并不重要，因此你可以安全地移除重复的项集，如下所示：

```python
rules.drop_duplicates(subset=['itemsets'], keep='first', inplace=True)
```

这里使用了数据框的 `drop_duplicates()` 方法，指定在 `itemsets` 列中查找重复项。你保留了每组重复项中的第一行，并通过将 `inplace` 设置为 `True`，直接从现有数据框中删除了重复行，而不是创建一个移除了重复项的新数据框。

如果你现在打印 `itemsets` 列：

```python
print(rules['itemsets'])
```

你将只看到以下内容：

```
0             (bread, butter)
2             (bread, cheese)
3               (bread, milk)
4            (butter, cheese)
5             (cheese, pasta)
6          (curd, sour cream)
8                (milk, eggs)
10    (bread, cheese, butter)
```

接下来，你从每个项集中选择一个物品进行折扣：

```python
discounted = []
others = []
❶ for itemset in rules['itemsets']:
❷ for i, item in enumerate(itemset):
  ❸ if item not in others:
    ❹ discounted.append(item)
      itemset = set(itemset)
      itemset.discard(item)
    ❺ others.extend(itemset)
      break
  ❻ if i == len(itemset)-1:
      discounted.append(item)
      itemset = set(itemset)
      itemset.discard(item)
      others.extend(itemset)
print(discounted)
```

你首先创建 `discounted` 列表来累积被选中进行折扣的物品，以及 `others` 列表来接收项集中未被选中进行折扣的物品。然后你遍历每个项集 ❶ 及其每个物品 ❷。你寻找一个尚未包含在 `others` 列表中的物品，因为这样的物品要么不在前面的任何项集中，要么已经被选为前面某个项集的折扣物品，这意味着选择它作为当前项集的折扣物品也是高效的 ❸。你将选中的物品放入 `discounted` 列表 ❹，然后将项集中剩余的物品放入 `others` 列表 ❺。如果你遍历了项集中的所有物品，却未能找到一个未包含在 `others` 列表中的物品，那么你就选择项集中的最后一个物品，并将其放入 `discounted` 列表 ❻。

生成的 `discounted` 列表会有所不同，因为表示项集的 Python 冻结集合是无序的，但它看起来会类似于以下内容：

```
['bread', 'bread', 'bread', 'cheese', 'pasta', 'curd', 'eggs', 'bread']
```

将结果与前面显示的 `itemsets` 列进行比较，你会看到每个项集中都有一个折扣物品。此外，你非常高效地分配了折扣，因此实际折扣的物品数量远少于项集的数量。你可以通过从 `discounted` 列表中移除重复项来验证这一点：

```python
print(list(set(discounted)))
```

如输出所示，尽管有八个项集，但你只需要折扣五种物品：

```
['cheese', 'eggs', 'bread', 'pasta', 'curd']
```

因此，你成功地在每个项集中折扣了一件商品（这对许多顾客来说是一个显著的好处），而实际上并没有折扣太多商品（这对企业来说也是一个显著的好处）。

## 总结

正如你所看到的，执行市场篮子分析是从大量交易数据中提取有用信息的一种有价值的方法。在本章中，你学习了如何使用 Apriori 算法从交易数据中挖掘关联规则，并了解了如何根据不同的度量标准来评估这些规则。通过这种方式，你能够深入了解哪些商品经常被一起购买。你利用这些知识向客户推荐产品，并高效地规划折扣。

# 12 用于数据分析的机器学习

![](img/chapterart.png)

*机器学习*是一种数据分析方法，应用程序利用现有数据来发现模式并做出决策，而无需被显式编程来执行这些任务。换句话说，应用程序独立于人类干预，自主学习。作为一种强大的数据分析技术，机器学习被应用于许多领域，包括但不限于分类、聚类、预测分析、关联学习、异常检测、图像分析和自然语言处理。

本章概述了一些基本的机器学习概念，然后深入探讨了两个机器学习示例。首先，我们将进行情感分析，开发一个模型来预测与产品评论相关的星级数量（从一星到五星）。之后，我们将开发另一个模型来预测股票价格的变化。

## 为什么选择机器学习？

机器学习使计算机能够执行使用传统编程技术难以（甚至不可能）完成的任务。例如，假设你需要构建一个图像处理应用程序，能够根据提交的照片区分不同类型的动物。在这个假设场景中，你已经拥有一个代码库，可以识别图像中物体（如动物）的边缘。通过这种方式，你可以将照片中显示的动物转换为一组特征线条。但是，如何通过编程区分代表两种不同动物（比如猫和狗）的线条呢？



传统的编程方法是手动编写规则，将每一种特征性的线条组合映射到一种动物。不幸的是，这种解决方案需要大量的代码，并且当提交的新照片的边缘不符合任何一条手动定义的规则时，它可能会完全失效。相比之下，基于机器学习算法构建的应用程序不依赖于预定义的逻辑，而是依赖于应用程序从先前见过的数据中自动学习的能力。因此，一个基于机器学习的照片标签应用程序会寻找从先前照片中提取的线条组合中的模式，然后基于概率统计对新照片中的动物进行预测。

## 机器学习的类型

数据科学家区分几种类型的机器学习。最常见的两种是监督学习和无监督学习。在本章中，我们将主要关注监督学习，但本节将对这两种类型进行简要概述。

### 监督学习

*监督学习*使用一个带标签的数据集（称为*训练集*）来训练模型，使其在给定新的、先前未见过的数据时能够产生期望的输出。从技术上讲，监督学习是一种基于训练集推断出将输入映射到输出的函数的技术。你已经在第 3 章中看到了监督学习的一个例子，我们使用了一组示例产品评论来训练模型，以预测新的产品评论是正面的还是负面的。

监督学习算法的输入数据可以表示现实世界对象或事件的特征。例如，你可能会使用待售房屋的特征（平方英尺数、卧室和浴室的数量等）作为旨在预测房屋价值的算法的输入。这些值将是算法的输出。你会用一组输入-输出对来训练算法，这些对由各种房屋的特征及其相关价值组成，然后将新房屋的特征输入算法，并接收这些新房屋的估计价值作为输出。

其他监督学习算法旨在处理*观测数据*：通过观察活动或行为收集的数据，而不是特征。例如，考虑由监测机场噪音水平的传感器产生的时间序列。这些观测到的噪音水平数据可能会与一天中的时间和星期几等信息一起提交给机器学习算法，以便算法能够学习预测未来几小时的噪音水平。在这个例子中，时间和星期几是输入，噪音水平是输出。换句话说，该算法将被设计用于预测未来的观测数据。

房屋价值预测和噪音水平预测都是*回归*的例子，这是一种常见的监督学习技术，用于预测连续值。另一种常见的监督学习技术是*分类*，其中模型为每个输入分配有限数量的类别标签之一。区分正面和负面的产品评论是分类的一个例子，其他*情感分析*应用程序也是如此，在这些应用程序中，文本片段被识别为正面或负面。我们将在本章后面探讨一个情感分析的例子。

### 无监督学习

*无监督学习*是一种机器学习技术，其中没有训练阶段。你只给应用程序输入数据，没有任何相应的输出值可供学习。从这个意义上说，无监督机器学习模型必须自行工作，发现输入数据中的隐藏模式。

无监督学习的一个很好的例子是*关联分析*，其中机器学习应用程序识别一组中彼此具有亲和力的项目。在第 11 章中，你对一组交易数据进行了关联分析，识别了经常一起购买的项目。你使用了 Apriori 算法，它不需要示例输出数据来学习；相反，它将所有交易数据作为输入，并在交易中搜索频繁项集，从而实现了无训练的学习。

## 机器学习的工作原理

一个典型的机器学习流程依赖于三个主要组件：

*   用于学习的数据

*   应用于数据的统计模型

*   要处理的新数据（先前未见过）

以下各节将更详细地探讨这些组件中的每一个。

### 用于学习的数据

机器学习基于计算机系统可以学习的理念，因此任何机器学习算法都需要数据来学习。正如我们已经讨论过的，这些数据的性质根据机器学习模型是监督的还是无监督的而有所不同。在监督机器学习的情况下，用于学习的数据采用输入-输出对的形式，这些对训练模型以便稍后根据新输入预测输出。另一方面，在无监督学习中，模型只接收输入数据，它挖掘这些数据以寻找模式，从而产生输出。

虽然所有机器学习应用程序都需要数据来学习，但这些数据的必要格式可能因算法而异。许多算法从组织成表格的数据集中学习，其中行代表各种实例，例如单个对象或特定时间点，列代表与这些实例相关的属性。一个经典的例子是鸢尾花数据集（[`archive.ics.uci.edu/ml/datasets/Iris`](https://archive.ics.uci.edu/ml/datasets/Iris)）。它有 150 行，每行包含关于不同鸢尾花标本的观察数据。以下是该数据集的前四行：

```
sepal length   sepal width   petal length   petal width   species
5.1            3.5           1.4            0.2           Iris-setosa
4.9            3.0           1.4            0.2           Iris-setosa
4.7            3.2           1.3            0.2           Iris-setosa
4.6            3.1           1.5            0.2           Iris-setosa
```

前四列代表标本的不同属性或特征。第五列包含每个实例的标签：鸢尾花的确切物种名称。如果你用这个数据集训练一个分类模型，你会使用前四列的值作为自变量或输入，而第五列将是因变量或输出。在从这些数据中学习之后，理想情况下，该模型将能够按物种对新的鸢尾花标本进行分类。

其他机器学习算法从非表格数据中学习。例如，我们在上一章讨论的用于关联分析的 Apriori 算法，将一组不同大小的交易（或购物篮）作为输入数据。以下是一个此类交易集的简单示例：

```
(butter, cheese)
(cheese, pasta, bread, milk)
(milk, cheese, eggs, bread, butter)
(bread, cheese, butter)
```

除了机器学习数据如何结构化的问题之外，所使用的数据类型也因算法而异。如前面的例子所示，一些机器学习算法处理数字或文本数据。也有算法被设计用于处理照片、视频或音频数据。

### 统计模型

无论机器学习算法需要什么数据格式，输入数据都必须以能够被分析以产生输出的方式进行转换。这就是*统计模型*发挥作用的地方：统计用于创建数据的表示，以便算法可以识别变量之间的关系、发现见解、对新数据进行预测、生成推荐等。统计模型是任何机器学习算法的核心。



例如，Apriori 算法使用支持度指标作为统计模型来发现频繁项集。（如第 11 章所述，支持度是指包含某个项集的事务所占的百分比。）具体而言，该算法会识别所有可能的项集并计算相应的支持度指标，然后仅选择那些支持度足够高的项集。以下是一个简单的示例，展示了该算法在后台的工作原理：

```
项集              支持度
--------------  -------
黄油，奶酪        0.75
面包，奶酪        0.75
牛奶，面包        0.50
面包，黄油        0.50
```

此示例仅展示了包含两个项目的项集。实际上，在计算了所有可能的两个项目项集的支持度后，Apriori 算法会继续分析所有三个项目项集、四个项目项集，依此类推。然后，算法会利用所有大小项集的支持度值来生成一个频繁项集列表。

### 未见过的数据

在监督式机器学习中，一旦你在示例数据上训练了一个模型，就可以将其应用于新的、之前未见过的数据。然而，在此之前，你可能希望评估模型，这就是为什么通常的做法是将初始数据集划分为训练集和测试集。前者是模型学习的数据，后者则成为用于测试目的的未见过的数据。

测试数据仍然包含输入和输出，但只有输入会展示给模型。然后，将真实输出与模型建议的输出进行比较，以评估其预测的准确性。一旦你确保模型的准确性可以接受，就可以使用新的输入数据进行预测分析。

在无监督学习的情况下，用于学习的数据和未见过的数据之间没有区别。所有数据本质上都是未见过的，模型试图通过分析其底层特征来从中学习。

## 情感分析示例：对产品评论进行分类

既然我们已经回顾了机器学习的基础知识，你就可以进行一个示例情感分析了。如前所述，这种自然语言处理技术允许你以编程方式判断一段文字是积极的还是消极的。（在某些应用中，也可能有更多类别，如中性、非常积极或非常消极。）本质上，情感分析是一种分类形式，一种监督式机器学习技术，它将数据分类到离散的类别中。

在第 3 章中，你使用了`scikit-learn`对一组来自亚马逊的产品评论进行了基本的情感分析。你训练了一个模型来识别评论是好的还是坏的。在本节中，你将扩展在那一章中所做的工作。你将直接从亚马逊获取一组实际的产品评论，并用它来训练一个分类模型。该模型的目标是预测评论的星级评分，范围从一星到五星。因此，该模型将评论分为五个可能的类别，而不仅仅是两个。

### 获取产品评论

构建模型的第一步是从亚马逊下载一组实际的产品评论。一个简单的方法是使用 Amazon Reviews Exporter，这是一个 Google Chrome 浏览器扩展程序，可以将亚马逊产品的评论下载为 CSV 文件。你可以通过此页面一键将此扩展程序安装到你的 Chrome 浏览器中：[`chrome.google.com/webstore/detail/amazon-reviews-exporter-c/njlppnciolcibljfdobcefcngiampidm`](https://chrome.google.com/webstore/detail/amazon-reviews-exporter-c/njlppnciolcibljfdobcefcngiampidm)。

安装扩展程序后，在 Chrome 中打开一个亚马逊产品页面。在本示例中，我们将使用 Eric Matthes 所著的*Python Crash Course*（https://www.amazon.com/Python-Crash-Course-2nd-Edition/dp/1593279280）的亚马逊页面，在撰写本文时，该页面有 445 条评论。要下载该书的评论，请在你的 Chrome 工具栏中找到并点击 Amazon Reviews Exporter 按钮。

一旦你将评论保存为 CSV 文件，就可以按照以下方式将其读入`pandas` DataFrame：

```python
import pandas as pd
df = pd.read_csv('reviews.csv')
```

在继续之前，你可能想查看评论总数以及加载到 DataFrame 中的前几条评论：

```python
print('The number of reviews: ', len(df))
print(df[['title', 'rating']].head(10))
```

输出应如下所示：

```
The number of reviews:  445
                                               title  rating
0  Great inner content! Not that great outer qual...       4
1                                Very enjoyable read       5
2                                The updated preface       5
3  Good for beginner but does not go too far or deep       4
4                                 Worth Every Penny!       5
5                                 Easy to understand       5
6                             Great book for python.       5
7                   Not bad, but some disappointment       4
8  Truely for the person that doesn't know how to...       3
9        Easy to Follow, Good Intro for Self Learner       5
```

此视图仅显示了每条记录的`title`和`rating`字段。我们将把评论标题视为模型中的自变量（即输入），将评分视为因变量（输出）。请注意，我们忽略了每条评论的完整文本，只关注标题。这对于训练情感分类模型的目的来说似乎是合理的，因为标题通常代表了评论者对产品的感受总结。相比之下，完整的评论文本通常包含其他非情感信息，例如对书籍内容的描述。

### 清洗数据

在处理现实世界的数据之前，几乎总是需要进行清洗。在这个特定的示例中，你需要过滤掉非英语撰写的评论。为此，你需要一种以编程方式确定每条评论语言的方法。有几个具有语言检测功能的 Python 库；我们将使用`google_trans_new`。

#### 安装 `google_trans_new`

使用`pip`安装`google_trans_new`库，如下所示：

```
$ pip install google_trans_new
```

在继续之前，请确保`google_trans_new`已修复了在语言检测期间引发`JSONDecodeError`异常的已知错误。为此，请在 Python 会话中运行以下测试：

```
$ from google_trans_new import google_translator
$ detector = google_translator()
$ detector.detect('Good')
```

如果此测试运行没有错误，你就可以继续了。如果它引发`JSONDecodeError`异常，你需要对`google_trans_new.py`中的库源代码进行一些小的修改。使用`pip`定位该文件：

```
$ pip show google_trans_new
```

该命令将显示有关该库的一些基本信息，包括其源代码在你本地机器上的位置。转到该位置，并在文本编辑器中打开`google_trans_new.py`。然后找到第 151 行和第 233 行，它们看起来像这样：

```
response = (decoded_line + ']')
```

并将其更改为：

```
response = decoded_line
```

保存更改，重新启动你的 Python 会话，并重新运行测试。现在它应该能正确地将*good*识别为英语单词：

```
$ from google_trans_new import google_translator
$ detector = google_translator()
$ detector.detect('Good')
['en', 'english']
```

#### 移除非英语评论

现在你已准备好检测每条评论的语言并过滤掉非英语评论。在下面的代码中，你使用`google_trans_new`中的`google_translator`模块来确定每个评论标题的语言，并将语言存储在 DataFrame 的新列中。检测大量样本的语言可能需要一些时间，因此运行代码时请耐心等待：



```
from google_trans_new import google_translator
detector = google_translator()
df['lang'] = df['title'].apply(lambda x: detector.detect(x)[0])
```

你首先创建一个 `google_translator` 对象，然后使用 lambda 表达式将该对象的 `detect()` 方法应用于每个评论标题。你将结果保存到一个名为 `lang` 的新列中。这里你打印该列，连同 `title` 和 `rating`：

```
print(df[['title', 'rating', 'lang']])
```

输出将类似于以下内容：

```
 title  rating   lang
0    Great inner content! Not that great outer qual...       4     en
1                                  Very enjoyable read       5     en
2                                  The updated preface       5     en
3    Good for beginner but does not go too far or deep       4     en
4                                   Worth Every Penny!       5     en
--snip--
440                                            Not bad       1     en
441                                               Good       5     en
442                                              Super       5     en
443                           内容はとても良い、作りは×      4     ja
444                                           非常实用       5  zh-CN
```

你的下一步是过滤数据集，只保留那些用英语写成的评论：

```
df = df[df['lang'] == 'en']
```

此操作应减少数据集中的总行数。为验证其是否有效，请计算更新后 DataFrame 的行数：

```
print(len(df))
```

行数应少于原始行数，因为所有非英语评论都已被移除。

### 拆分和转换数据

在继续之前，你需要将评论拆分为用于开发模型的训练集和用于评估其准确性的测试集。你还需要将评论标题的自然语言转换为模型可以理解的数值数据。正如你在第 3 章“将文本转换为数值特征向量”中所看到的，词袋（BoW）技术可用于此目的；要回顾其工作原理，请参考该章节。

以下代码使用 scikit-learn 来拆分和转换数据。代码遵循第 3 章中使用的相同格式：

```
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
reviews = df['title'].values
ratings = df['rating'].values
❶ reviews_train, reviews_test, y_train, y_test = train_test_split(reviews,
                ratings, test_size=0.2, random_state=1000)
vectorizer = CountVectorizer()
vectorizer.fit(reviews_train)
❷ x_train = vectorizer.transform(reviews_train)
x_test = vectorizer.transform(reviews_test)
```

回顾一下，scikit-learn 的 `train_test_split()` 函数将数据随机拆分为训练集和测试集 ❶，而该库的 `CountVectorizer` 类提供了将文本数据转换为数值特征向量的方法 ❷。代码生成以下结构，将训练集和测试集实现为 NumPy 数组，其对应的特征向量实现为 SciPy 稀疏矩阵：

1.  `reviews_train` 一个包含为训练选择的评论标题的数组

2.  `reviews_test` 一个包含为测试选择的评论标题的数组

3.  `y_train` 一个包含与 `reviews_train` 中评论对应的星级评分的数组

4.  `y_test` 一个包含与 `reviews_test` 中评论对应的星级评分的数组

5.  `x_train` 一个包含 `reviews_train` 数组中评论标题的特征向量集合的矩阵

6.  `x_test` 一个包含 `reviews_test` 数组中评论标题的特征向量集合的矩阵

我们最感兴趣的是 `x_train` 和 `x_test`，即 scikit-learn 使用 BoW 技术从评论标题生成的数值特征向量。这些矩阵中的每一个都应包含每条评论标题一行，其中该行代表标题的数值特征向量。要检查从 `reviews_train` 数组生成的矩阵中的行数，请使用：

```
print(len(x_train.toarray()))
```

结果数字应为英语评论总数的 80%，因为你使用 80/20 模式将数据拆分为训练集和测试集。`x_test` 矩阵应包含另外 20% 的特征向量，你可以通过以下方式验证：

```
print(len(x_test.toarray()))
```

你可能还想检查训练矩阵中特征向量的长度：

```
print(len(x_train.toarray()[0]))
```

你打印矩阵中仅第一行的长度，但每行的长度相同。结果可能如下所示：

```
442
```

这意味着训练集评论标题中出现了 442 个独特的单词。这个单词集合称为数据集的 *词汇表*。

如果你好奇，以下是打印整个矩阵的方法：

```
print(x_train.toarray())
```

结果将类似于以下内容：

```
[[0 0 0 ... 1 0 0]
 [0 0 0 ... 0 0 0]
 [0 0 0 ... 0 0 0]
 --snip--
 [0 0 0 ... 0 0 0]
 [0 0 0 ... 0 0 0]
 [0 0 0 ... 0 0 0]]
```

矩阵的每一列对应于数据集词汇表中的一个单词，数字告诉你每个单词在任何给定评论标题中出现的次数。如你所见，矩阵主要由零组成。这是预料之中的：示例集中平均评论标题仅包含 5 到 10 个单词，但整个集合的词汇表包含 442 个单词，这意味着在典型行中，442 个元素中只有 5 到 10 个会被设置为 1 或更高。尽管如此，这种示例数据的表示正是你训练情感分析分类模型所需要的。

### 训练模型

现在你已准备好训练模型。具体来说，你需要训练一个 *分类器*，一种将数据分类到不同类别的机器学习模型，以便它可以预测评论的星级数量。为此，你可以使用 scikit-learn 的 `LogisticRegression` 分类器：

```
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
classifier.fit(x_train, y_train)
```

你导入 `LogisticRegression` 类并创建一个 `classifier` 对象。然后你通过向其传递 `x_train` 矩阵（训练集中评论标题的特征向量）和 `y_train` 数组（对应的星级评分）来训练分类器。

### 评估模型

模型训练完成后，你可以使用 `x_test` 矩阵来评估其准确性，将模型的预测评分与 `y_test` 数组中的实际评分进行比较。在第 3 章中，你使用了 `classifier` 对象的 `score()` 方法来评估其准确性。这里你将使用一种不同的评估方法，它允许更高的精度：

```
import numpy as np
❶ predicted = classifier.predict(x_test)
accuracy = ❷ np.mean(❸ predicted == y_test)
print("Accuracy:", round(accuracy,2))
```

你使用分类器的 `predict()` 方法基于 `x_test` 特征向量预测评分 ❶。然后你测试模型的预测与实际星级评分之间的等价性 ❸。此比较的结果是一个布尔数组，其中 `True` 和 `False` 分别表示准确和不准确的预测。通过对数组取算术平均值 ❷，你得到模型的整体准确性评分。（为了计算平均值，每个 `True` 被视为 `1`，每个 `False` 被视为 `0`。）打印结果应给你类似以下内容：

```
Accuracy: 0.68
```



这表明模型的准确率为 68%，意味着平均而言，大约每 10 次预测中有 7 次是正确的。然而，要更细致地理解模型的准确性，你需要使用其他 scikit-learn 功能来检查更具体的指标。例如，你可以研究模型的*混淆矩阵*，这是一个将预测分类与实际分类进行比较的网格。混淆矩阵有助于揭示模型在每个单独类别中的准确性，并显示模型是否可能混淆两个类别（将一个类别错误标记为另一个类别）。你可以按如下方式为你的分类模型创建混淆矩阵：

```python
from sklearn import metrics
print(metrics.confusion_matrix(y_test, predicted, labels = [1,2,3,4,5]))
```

你导入 scikit-learn 的`metrics`模块，然后使用`confusion_matrix()`方法生成矩阵。你向该方法传递测试集的实际评分（`y_test`）、你的模型预测的评分（`predicted`）以及与这些评分对应的标签。矩阵将大致如下所示：

```
[[ 0,  0,  0,  1,  7],
 [ 0,  0,  1,  0,  1],
 [ 0,  0,  0,  4,  3],
 [ 0,  0,  0,  1,  6],
 [ 0,  0,  0,  3, 54]]
```

这里，行对应于实际评分，列对应于预测评分。例如，查看第一行中的数字，你可以知道测试集中包含八个实际的一星评分，其中一个被预测为四星评分，七个被预测为五星评分。

混淆矩阵的主对角线（从左上到右下）显示了每个评分级别的正确预测数量。检查这条对角线，你可以看到模型对五星评论做出了 54 次正确预测，而对四星评论只做出了 1 次正确预测。没有一星、二星或三星评论被正确识别。总体而言，在 81 条评论的测试集中，有 55 条被正确预测。

这个结果引发了一些问题。首先，为什么模型只对五星评论效果良好？问题可能在于示例数据集中只有五星评论的数量是充足的。要检查是否是这种情况，你可能需要统计每个评分组中的行数：

```python
print(df.groupby('rating').size())
```

你按`rating`列对包含训练和测试数据的原始 DataFrame 进行分组，并使用`size()`方法获取每个组中的条目数。输出可能大致如下：

```
rating
1     25
2     15
3     23
4     51
5    290
```

如你所见，这个计数证实了我们的假设：五星评论的数量远多于任何其他评分，这表明模型没有足够的数据来有效学习四星及以下评论的特征。

为了进一步探索模型的准确性，你可能还想查看其主要的分类指标，比较`y_test`和`predicted`数组。你可以借助 scikit-learn 的`metrics`模块中的`classification_report()`函数来完成：

```python
print(metrics.classification_report(y_test, predicted, labels = [1,2,3,4,5]))
```

生成的报告将大致如下：

```
 precision    recall  f1-score   support

           1       0.00      0.00      0.00         8
           2       0.00      0.00      0.00         2
           3       0.00      0.00      0.00         7
           4       0.11      0.14      0.12         7
           5       0.76      0.95      0.84        57

    accuracy                           0.68        81
   macro avg       0.17      0.22      0.19        81
weighted avg       0.54      0.68      0.60        81
```

这份报告展示了每个评论类别的主要分类指标摘要。在这里，我们将重点关注支持度和召回率；有关报告中其他指标的更多信息，请参阅[`scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html#sklearn.metrics.classification_report`](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html#sklearn.metrics.classification_report)。

支持度指标显示了每个评分类别的评论数量。特别是，它揭示了评论在评分组中的分布极不均衡，测试集表现出与整个数据集相同的趋势。在总共 81 条评论中，有 57 条五星评论，而只有 2 条二星评论。

召回率显示了正确预测的评论数与具有某个评分的所有评论数之比。例如，五星评论的召回率指标为 0.95，意味着模型在预测五星评论时准确率为 95%，而四星评论的同一指标仅为 0.14。由于其他评分的评论没有任何正确预测，报告底部显示的整个测试集的加权平均召回率为 0.68。这与你在本节开始时得到的准确率评级相同。

考虑到所有这些要点，你可以合理地得出结论：问题在于你使用的示例集中每个评分组的评论数量高度不均衡。

## 预测股票趋势

为了进一步探索如何将机器学习应用于数据分析，接下来我们将创建一个用于预测股票市场趋势的模型。为简单起见，我们将创建另一个分类模型：一个预测明天股票价格是高于、低于还是与今天相同的模型。一个更复杂的模型可能会改用回归来预测股票每日的实际价格。

与本章的情感分析示例相比，我们的股票预测模型（实际上，许多涉及非文本数据的模型）提出了一个新问题：我们如何决定使用哪些数据作为模型的特征或输入？对于情感分析模型，你使用了通过 BoW 技术从评论标题文本生成的特征向量。这种向量的内容完全取决于相应文本的内容。从这个意义上说，向量的内容是预定义的，是根据某个规则从相应文本中提取的特征形成的。

相比之下，当你的模型涉及非文本数据（如股票价格）时，通常由你来决定，甚至可能需要计算，用作模型输入数据的特征集。自前一天以来的价格百分比变化、过去一周的平均价格以及前两天的总交易量？也许。自两天前以来的价格百分比变化、过去一个月的平均价格以及自昨天以来的交易量变化？有可能。金融分析师使用各种此类指标，以不同的组合作为其股票预测模型的输入数据。

在第 10 章中，你学习了如何通过计算随时间变化的百分比变化、滚动窗口平均值等从股票市场数据中推导指标。我们将在本节后面重新讨论其中一些技术，以为我们的预测模型生成特征。但首先，我们需要获取一些数据。

### 获取数据

要训练你的模型，你需要一只个股一年的数据。出于本示例的目的，我们将使用苹果公司（AAPL）。在这里，你使用`yfinance`库获取该公司过去一年的股票数据：

```python
import yfinance as yf
tkr = yf.Ticker('AAPL')
hist = tkr.history(period="1y")
```



你将使用生成的`hist` DataFrame 来推导关于股票的指标，例如价格的逐日百分比变化，并将这些指标输入到你的模型中。然而，你可以合理地假设，也存在外部因素（即无法从股票数据本身推导出的信息）影响着苹果公司的股价。例如，更广泛股票市场的整体表现可能会影响单只股票的表现。因此，将更广泛的股票市场指数数据作为模型的一部分来考虑，将会很有趣。

最著名的股票市场指数之一是标准普尔 500 指数（S&P 500）。它衡量了 500 家大公司的股票表现。正如你在第 4 章所看到的，你可以通过`pandas-datareader`库在 Python 中获取标准普尔 500 指数数据。这里，你使用该库的`get_data_stooq()`方法从 Stooq 网站检索一年的标准普尔 500 指数数据：

```python
import pandas_datareader.data as pdr
from datetime import date, timedelta
end = date.today()
❶ start = end - timedelta(days=365)
❷ index_data = pdr.get_data_stooq('^SPX', start, end)
```

使用 Python 的`datetime`模块，你相对于当前日期定义查询的开始和结束日期❶。然后你调用`get_data_stooq()`方法，使用`'^SPX'`来请求标准普尔 500 指数数据，并将结果存储在`index_data` DataFrame 中❷。

现在你拥有了同一一年时间段内的苹果股票数据和标准普尔 500 指数数据，你可以将这些数据合并到一个 DataFrame 中：

```python
df = hist.join(index_data, rsuffix = '_idx')
```

被合并的 DataFrame 具有同名的列。为避免重叠，你使用了`rsuffix`参数。它指示`join()`方法为`index_data` DataFrame 中的所有列名添加后缀`'_idx'`。

出于我们的目的，你只会对苹果和标准普尔 500 指数的每日收盘价和交易量感兴趣。这里你将 DataFrame 筛选为仅包含这些列：

```python
df = df[['Close','Volume','Close_idx','Volume_idx']]
```

如果你现在打印`df` DataFrame，你应该会看到类似这样的内容：

```
 Close     Volume  Close_idx  Volume_idx
Date                                                    
2021-01-15  126.361000  111598500    3768.25  2741656357
2021-01-19  127.046791   90757300    3798.91  2485142099
2021-01-20  131.221039  104319500    3851.85  2350471631
2021-01-21  136.031403  120150900    3853.07  2591055660
2021-01-22  138.217926  114459400    3841.47  2290691535
--snip--
2022-01-10  172.190002  106765600    4670.29  2668776356
2022-01-11  175.080002   76138300    4713.07  2238558923
2022-01-12  175.529999   74805200    4726.35  2122392627
2022-01-13  172.190002   84505800    4659.03  2392404427
2022-01-14  173.070007   80355000    4662.85  2520603472
```

该 DataFrame 包含一个连续的多变量时间序列。下一步是从数据中提取特征，这些特征可以用作机器学习模型的输入。

### 从连续数据中提取特征

你想根据价格和交易量的逐日变化信息来训练你的模型。正如你在第 10 章所学到的，你通过在时间上移动数据点来计算连续时间序列数据的百分比变化，将过去的数据点与当前的数据点对齐以便进行比较。在下面的代码中，你使用`shift(1)`来计算 DataFrame 中每一列从一天到下一天的百分比变化，并将结果保存在新的一批列中：

```python
import numpy as np
df['priceRise'] = np.log(df['Close'] / df['Close'].shift(1))
df['volumeRise'] = np.log(df['Volume'] / df['Volume'].shift(1))
df['priceRise_idx'] = np.log(df['Close_idx'] / df['Close_idx'].shift(1))
df['volumeRise_idx'] = np.log(df['Volume_idx'] / df['Volume_idx'].shift(1))
df = df.dropna()
```

对于这四列中的每一列，你将每个数据点除以前一天的数据点，然后取结果的自然对数。记住，自然对数提供了百分比变化的近似值。你最终得到了几个新列：

1.  `priceRise` 苹果股价从一天到下一天的百分比变化

2.  `volumeRise` 苹果交易量从一天到下一天的百分比变化

3.  `priceRise_idx` 标准普尔 500 指数价格从一天到下一天的百分比变化

4.  `volumeRise_idx` 标准普尔 500 指数交易量从一天到下一天的百分比变化

你现在可以再次筛选 DataFrame，仅包含新列：

```python
df = df[['priceRise','volumeRise','priceRise_idx','volumeRise_idx']]
```

DataFrame 的内容现在将类似于以下内容：

```
 priceRise  volumeRise  priceRise_idx  volumeRise_idx
Date                                                            
2021-01-19   0.005413   -0.206719       0.008103       -0.098232
2021-01-20   0.032328    0.139269       0.013839       -0.055714
2021-01-21   0.036003    0.141290       0.000317        0.097449
2021-01-22   0.015946   -0.048528      -0.003015       -0.123212
2021-01-25   0.027308    0.319914       0.003609        0.199500
--snip--
2022-01-10   0.000116    0.209566      -0.001442        0.100199
2022-01-11   0.016644   -0.338084       0.009118       -0.175788
2022-01-12   0.002567   -0.017664       0.002814       -0.053288
2022-01-13  -0.019211    0.121933      -0.014346        0.119755
2022-01-14   0.005098   -0.050366       0.000820        0.052199
```

这些列将成为模型的特征，或称自变量。

### 生成输出变量

下一步是为现有数据集生成输出变量（也称为目标变量或因变量）。这个变量应该传达股票价格在第二天会发生什么：是上涨、下跌还是保持不变？你可以通过查看第二天的`priceRise`列来了解这一点，你可以通过`df['priceRise'].shift(-1)`来访问它。负向移动将未来的值在时间上向后移动。基于这个移动，你可以生成一个新列，如果价格下跌则为`-1`，如果价格保持不变则为`0`，如果价格上涨则为`1`。方法如下：

```python
❶ conditions = [
    (df['priceRise'].shift(-1) > 0.01),
    (df['priceRise'].shift(-1)< -0.01)
]
❷ choices = [1, -1]
df['Pred'] = ❸ np.select(conditions, choices, default=0)
```

这里实现的算法假设如下：

1.  相对于第二天，价格上涨超过 1%被视为上涨（`1`）。

2.  相对于第二天，价格下跌超过 1%被视为下跌（`-1`）。

3.  其余情况被视为持平（`0`）。

为了实现该算法，你定义了一个`conditions`列表，根据第 1 点和第 2 点检查数据❶，以及一个`choices`列表，其中包含值`1`和`-1`以表示价格上涨或下跌❷。然后你将这两个列表输入到 NumPy 的`select()`函数中❸，该函数通过根据`conditions`中的值从`choices`中选择值来构建一个数组。如果两个条件都不满足，则分配默认值`0`，满足第 3 点。你将该数组存储在一个新的 DataFrame 列`Pred`中，你可以将其用作训练和测试模型的输出。本质上，`-1`、`0`和`1`现在是模型在对新数据进行分类时可以选择的可能类别。

### 训练和评估模型

为了训练你的模型，`scikit-learn`要求你将输入和输出数据分别表示为独立的 NumPy 数组。你在这里从`df` DataFrame 生成这些数组：

```python
features = df[['priceRise','volumeRise','priceRise_idx','volumeRise_idx']].to_numpy()
features = np.around(features, decimals=2)
target = df['Pred'].to_numpy()
```



`features` 数组现在包含四个自变量（输入），而 `target` 数组包含一个因变量（输出）。接下来，你可以将数据拆分为训练集和测试集，并训练模型：

```
from sklearn.model_selection import train_test_split
rows_train, rows_test, y_train, y_test = train_test_split(features, target, test_size=0.2)
from sklearn.linear_model import LogisticRegression
clf = LogisticRegression()
clf.fit(rows_train, y_train)
```

正如你在本章前面的情感分析示例中所做的那样，你使用 scikit-learn 的 `train_test_split()` 函数按照 80/20 的模式划分数据集，并使用 `LogisticRegression` 分类器来训练模型。接下来，你将数据集的测试部分传递给分类器的 `score()` 方法来评估其准确率：

```
print(clf.score(rows_test, y_test))
```

结果可能如下所示：

```
0.6274509803921569
```

这表明该模型在大约 62% 的时间里准确预测了苹果公司股票的次日走势。当然，你可能会得到不同的数字。

## 总结

在本章中，你学习了如何通过机器学习来完成一些数据分析任务，例如分类。机器学习是一种使计算机系统能够从历史数据或过去经验中学习的方法。具体来说，你研究了如何将机器学习算法用于自然语言处理任务——情感分析。你将亚马逊产品评论的文本数据转换为机器可读的数值特征向量，然后训练了一个模型，根据星级评分对评论进行分类。你还学习了如何基于数值型股市数据生成特征，并使用这些特征训练了一个模型来预测股票价格的变化。

将机器学习、统计方法、公共 API 以及 Python 中可用数据结构的功能相结合，存在着许多可能性。本书向你展示了其中的一些可能性，涵盖了各种主题，并希望激发你寻找许多新的创新解决方案的灵感。

# 索引

请注意，索引链接指向每个术语的大致位置。

**符号**

`+` 运算符，110

`[]` 运算符，99，103

`**` 运算符，111

**A**

`abs()` 函数，171

获取，10

聚合，95

聚合级别，103

`ALTER TABLE` 操作，78

Amazon Reviews Exporter，198

分析，11

分析型 SQL，82

分析位置数据，145

前件，176，183

API（应用程序编程接口），6–7

`append()` 方法，16，48，123

应用程序编程接口，6–7

Apriori 算法，178，197

`apriori()` 函数，180，191

`arange()` 函数，135

数组，37

关联分析，195

关联规则，176

`association_rules()` 函数，181，187，192

关联表，125

`astype()` 方法，125

`Axes` 对象，133

`axis` 参数，40，116，119

**B**

词袋模型（BoW），54

条形图，129

条形图，129

二进制文件，62

`bytes` 对象，62，66

**C**

Cartopy，139

分类数据，2

数据类别，2

子节点，句法，21

分类，53，195

`classification_report()` 函数，205

`classifier` 对象，203

数据清洗，10，199

Colab 笔记本，139

`collections` 模块，20

合并 DataFrame，98

合并数据集，109

合并字典，111

合并列表，110

合并元组，110

常见可视化，128

连接 DataFrame，118

连接，110

沿轴，119

`concat()` 函数，118，120

置信度，177

混淆矩阵，204

`confusion_matrix()` 方法，204

后件，176，183

`count()` 方法，17

`CREATE TABLE` 命令，79

创建列表，16

*.csv*，2，59

`csv.DictReader()` 方法，61

`csv` 模块，148

`csv.reader()` 方法，61

`cursor.executemany()` 方法，84

`cursor.execute()` 方法，80，83

`cursor` 对象，80

**D**

数据，1

数据库，8，73

数据定义语言（DDL），75

DataFrame，40，96

数据操作语言（DML），75

数据处理管道，9

数据结构，15

`Date` 列，71

`date` 类型，44

`del` 命令，19

`deque` 对象，19

字典，28，111

`DictReader()`，60

`distance()` 函数，152，156

`DISTINCT()` 函数，86

`doc` 对象，25

面向文档的数据库，90

双端队列，19

`drop_duplicates()` 方法，151，188

`drop()` 方法，120

`dtype` 属性，41

`dtypes` 属性，124

**E**

逐元素操作，38–39

`else` 子句，列表推导式，115

`enumerate()` 函数，59

评估模型，203

`except` 子句，80

**F**

特征，195

`features` 数组，210

字段，2

`Figure` 对象，133

`file` 对象，57

文件，9

`fillna()` 方法，124，172

`finally` 子句，80

金融数据集，5

先进先出（FIFO），19

平面文件，59

外键，76

`for` 循环，20，25，34，115

`FormatStrFormatter()` 函数，135

`frozenset.union()` 方法，187

**G**




生成关联规则，181

地理编码 API，146

地理坐标，146

geopy，150

geopy 库，151

地理空间数据，137，139

`get_data_stooq()` 方法，71，207

`get_group()` 方法，107

`get_location()` 处理程序，148

获取数据，207

Google Colab，139

googlemaps 库，146

`google_translator` 模块，200

google_trans_new 库，199

`groupby()` 函数，52，69，100，106

GroupBy 对象，52

`groupby` 操作，69

## H

head，句法，21

热力图，183

层次化索引，100

`histogram()` 函数，135

直方图，130

`history()` 方法，83

`how` 参数，48

HTTP（超文本传输协议），63

HTTP 头，64

HTTP 请求方法，64

`HTTPResponse` 对象，65–66

## I

`if` 子句，列表推导式，114

`iloc` 属性，42

`imshow()` 方法，184

自变量，195

`index.isin()` 方法，102，105

内部列表推导式，113

内部参数，49

机器学习中的输入与输出，195

`insert_many()` 方法，92

`insert_one()` 方法，92

`INSERT` 语句，83–84

`intersection()` 方法，33

不规则时间序列，162

项集，176

`itertuples()` 方法，159

## J

连接两个 DataFrame，122

`join()` 方法，47–48，112，118，208

JSON，4，31，61，70

`json.dump()` 方法，32

`json.dumps()` 方法，46

`json.load()` 方法，32，61

`json.loads()` 方法，66

`json` 模块，61

`json_normalize()` 方法，68，70

## K

键值方法，8

键值对，28，88，112

键值存储，89

## L

`LAG()` 函数，85

lambda 函数，31，152

后进先出（LIFO），20

左连接，48

`len()` 函数，19

提升度，178

折线图，128

折线图，128

`linewidth` 参数，135

列表，16，96，110

列表推导式，13，23，158，186

`list()` 函数，159

`list.index()` 方法，17

`list.insert()` 方法，17

列表对象方法，16

字典列表，29

元组列表，27，96–97，150

位置坐标，5

位置数据，5

`loc` 属性，42

逻辑回归，55

`LogisticRegression` 分类器，203，210

## M

机器学习，53，193

扩展库（mlxtend），178

多对多连接，52，125

购物篮分析，175

匹配表，125

Matplotlib，127，131

`matplotlib.pyplot` 模块，131

`mean()` 函数，52

`mean()` 方法，52

`merge()` 方法，47，51，98–99，112，118，126

`min()` 函数，152

mlxtend 库，178

`MongoClient()` 构造函数，91

MongoDB，90

`mset()` 方法，89

MultiIndex，101

键，103

多级索引，100

多变量时间序列，167

MySQL，74–75

MySQL Connector/Python 驱动程序，79

MySQL 数据库，163

`mysql>` 提示符，79，85

## N

命名实体识别（NER），11

`NaN`，48，124–125，165，184，190

自然语言处理（NLP），3，21

使用 Python 和 spaCy，27

News API，10，66

`nlp` 管道，22

`nltk.sentiment` 包，11

`None` 条目，115

非关系型数据库，74，88

非空间属性，156

NoSQL，8

数据库，88

`NOT NULL`，78

`np.amax()`，40

`np.average()`，40

`np.median()`，40

数值数据，3

NumPy，37

`numpy.append()` 函数，117

NumPy 数组，38，210

`numpy.concatenate()` 函数，116

NumPy 的 `amax()` 函数，40

NumPy 统计函数，39

## O

独热编码布尔数组，179

单行代码，13

一对多连接，50

一对一连接，47

联机事务处理（OLTP），74

`open()` 函数，9，57，60，63

openpyxl 库，189

`OVER` 子句，85

## P

pandas，40

pandas-datareader，71

解析树，8

`PARTITION BY` 子句，85

饼图，130

`pip` 命令，7

`pivot()` 方法，183

纯文本文件，9

`plot()` 方法，137

`plt.bar()` 函数，133

`plt.pie()` 函数，133





`plt.plot()` 函数，132

`plt.show()` 函数，132

`plt.subplots()` 函数，140

`plt.text()` 方法，142

`plt.xlabel()` 函数，132

`plt.ylabel()` 函数，132

`plt.yticks()` 方法，138

`Point` 类，153

`Point` 对象，156

`Polygon` 类，153

`Polygon` 对象，156

多边形，153

`popleft()` 方法，20

`predict()` 方法，204

先前未见过的数据，197

主键，76

Pythonic 方式，13

## Q

队列抽象数据类型，19

## R

`rb` 参数，62

`read_csv()` 方法，54，138

`reader()` 方法，60

pandas 的读取器方法，45

`read_json()` 方法，46

`read()` 方法，62

`read_sql()` 方法，87

记录，2

数据库中的记录，3

Redis，89

回归，53，195

关系型数据库，74

`rename()` 方法，69

`request()` 方法，65

HTTP 请求，63

`requests.get()`，67

Requests 库，67

`reset_index()` 方法，45，69，83

`Response` 对象，67

HTTP 响应，63

右连接，115，122

`rolling()` 方法，166

滚动窗口计算，166

## S

`scatter()` 方法，141

scikit-learn，52

`select()` 函数，210

`SELECT` 语句，81

半结构化数据，4

情感分析，11，198

序列，40

`Series()` 构造函数，43

方法，41

`setdefault()` 方法，29，35

`setex()` 方法，90

`set_index()` 方法，45

集合，32

`set_size_inches()` 方法，135

Shapely，150

Shapely 库，153

`shift()` 方法，165，169

`size()` 方法，205

`slice()` 函数，103

`slice(None)`，104

切片表示法，18

切片，43，103

`sorted()` 函数，33

`sort_index()` 方法，122

数据源，6

标普 500 指数，12

数据，207

指数，71

spaCy，22

空间分析，146，150

SQL，75

请求，8

语句，75

栈，20

统计模型，197

存储，12

`strip()` 方法，59

结构化数据，2

结构化查询语言。*参见* SQL

`subplots()` 函数，134

`sum()` 函数，52，115

监督学习，194

支持度，177

## T

表，2

表格数据文件，59

`target` 数组，210

出租车服务示例，146，150

Telegram Bot API，147

第三方库，37

3D 数据集，101

`timedelta` 对象，90

时间序列数据，5，161

带时间戳的数据，161

训练集，194，201

训练模型，203

`train_test_split()` 函数，54，56，202，210

`TransactionEncoder` 对象，179

转换，11

`transpose()` 方法，118

触发器，74

`try` 子句，80

`try/except` 块，80

*.tsv*，59–60

元组，27，110

机器学习类型，194

## U

UCI 机器学习库，53

无序集合，28

非结构化数据，2

无监督学习，195

urllib3 库，65

## V

`values()` 方法，62

`values` 属性，54

`VARCHAR` 类型，78

可视化数据分析，12

可视化，127

可视化关联规则，182

## W

网页，7

网络爬虫，7

`WHERE` 子句，81

`while` 循环，20

`within()` 方法，154

`with` 关键字，59

`writer.writerow()` 方法，63

## Y

Yahoo Finance API，10

yfinance 库，10，45，82，168，207

