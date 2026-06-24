

# Jay Gopalakrishnan

波特兰州立大学

© 2020 Jay Gopalakrishnan

本作品采用 [知识共享署名-相同方式共享 4.0 国际许可协议](https://creativecommons.org/licenses/by-sa/4.0/) 进行许可。

*您有权：*

-   分享：在任何媒介或格式中复制和重新分发材料，以及
-   改编：为任何目的，甚至商业目的，对材料进行混音、转换和构建。

只要您遵守许可条款，许可方就不能撤销这些自由。

*在以下条件下：*

-   署名：您必须提供适当的署名，提供指向许可的链接，并注明是否进行了更改。您可以以任何合理的方式进行，但不得以任何方式暗示许可方认可您或您的使用。
-   相同方式共享：如果您对材料进行混音、转换或构建，则必须在与原始材料相同的许可下分发您的贡献。
-   无附加限制：您不得应用法律条款或技术措施，从法律上限制他人做许可允许的任何事情。

## 数字对象标识符 (DOI)：

10.15760/pdxopen-28
(https://doi.org/10.15760/pdxopen-28)

## 推荐引用：

Gopalakrishnan, J., *Lectures on Mathematical Computing with Python*, PDXOpen: Open Educational Resource 28, Portland State University Library, DOI: 10.15760/pdxopen-28, July 2020.

本修订版日期为 2020 年 8 月 4 日。

# 前言

这些讲义是为波特兰州立大学 2020 年春季学期一个（主要是）二年级数学和统计学本科生班级准备的。这个学期与以往任何学期都不同。COVID-19 的爆发将课程会议转移到了线上，这是一次我们中很少有人准备好的紧急过渡。许多讲座反映了我们对病毒所造成损害的关注。我没有试图将这些内容编辑掉，因为我觉得一门实用的计算课程不必脱离现实世界。

这些材料提供了使用 Python 编程语言学习数学计算基础知识的课堂活动，并介绍了科学计算和数据科学的现代主题。讲座试图通过示例来阐释计算思维。它们并不试图从头开始介绍编程，尽管学生出于必要性将从外部材料中学习编程技能。根据我的经验，学生能够并且渴望利用介绍 Python 编程的丰富免费在线资源自学编程。特别是，我和我的学生发现 Jake VanderPlas 的两本（免费在线）书籍非常宝贵。这两本书的许多部分（在本讲义中通过超链接链接）在课程期间被指定为必修的预备阅读材料（参见[预备材料列表](https://example.com)）。

通常在本科线性代数课程和一元微分学课程中涵盖的材料构成了某些讲座的数学先修知识。诸如收敛之类的概念可能在这些先修课程中没有严格涵盖，但我并没有回避谈论它们：我觉得通过计算首次接触这些概念是完全合适的。

每篇讲义都有一个准备日期。它可能有助于读者理解与当前事件和新闻头条相关的背景。时间戳也作为模块在不断变化的科学计算 Python 模块生态系统中状态的指示器。所使用的模块的具体版本号列在背面。代码可能需要进行调整以确保与未来版本的兼容性。这些材料最好被视为为您自己的改编提供一个起点。

如果您是一位讲师，将这些材料声明为您课程大纲中的资源，我将很乐意提供任何所需的练习解答或数据文件。如果您发现错误，请提醒我。如果您希望通过更新或添加材料来贡献，请 fork 这些材料所在的公共 [GitHub 仓库](https://github.com) 并向我发送拉取请求。

Jay Gopalakrishnan
(gjay@pdx.edu)

## 软件要求：

-   Python >= 3.7
-   Jupyter >= 1

使用的主要模块：

-   cartopy==0.18.0b2.dev48+
-   geopandas==0.7.0
-   gitpython==3.1.0
-   matplotlib==3.2.1
-   numpy==1.18.2
-   pandas==1.0.4
-   scipy==1.4.1
-   scikit-learn==0.23.1
-   seaborn==0.10.0
-   spacy==2.2.4

使用的其他（可选）工具包括 line_profiler、memory_profiler、numexpr、pandas-datareader 和 primesieve。

# 目录

讲义笔记本

-   01 一些工具概述 ........................................................................ 10
-   02 与 Python 交互 ........................................................................ 20
-   03 使用 Git .................................................................................... 24
-   04 转换表 .................................................................................... 29
-   05 近似导数 ................................................................................ 35
-   06 SARS-CoV-2 病毒的基因组 .............................................................. 40
-   07 斐波那契素数 .................................................................................... 48
-   08 Numpy 速览 ............................................................................................ 58
-   09 传染病的 SEIR 模型 .................................................... 71
-   10 奇异值分解 ................................................................ 83
-   11 Tilikum Crossing 上的自行车 ...................................................................... 95
-   12 地理空间数据可视化 .................................................................. 109
-   13 赌徒破产 ...................................................................................... 120
-   14 谷歌的 PageRank ................................................................................ 138
-   15 通过回归进行监督学习 ........................................................ 154
-   16 通过 PCA 进行无监督学习 .............................................................. 166
-   17 潜在语义分析 ........................................................................ 185

练习

-   幂和 ................................................................................................ 198
-   图函数 ........................................................................................ 198
-   参数传递 .................................................................................... 199
-   分段函数 .................................................................................. 199
-   行交换 .................................................................................................. 200
-   平均矩阵 ...................................................................................... 200
-   微分矩阵 ................................................................................ 200
-   成对差值 .................................................................................. 201
-   豪斯多夫距离 .................................................................................... 201
-   k-近邻 .................................................................................. 202
-   捕食者-猎物模型 ................................................................................ 202
-   列空间 ............................................................................................ 203
-   零空间 .................................................................................................. 203
-   从字典创建 Pandas .......................................................................... 204
-   鸢尾花 .................................................................................................. 204
-   股票价格 ................................................................................................ 205
-   泰坦尼克号上的乘客 ........................................................................ 206
-   函数动画化 .................................................................................... 207

## 项目

- 保险公司 ........................................................................ 208
- 小图上的概率 .................................................................... 208
- 埃伦费斯特瓮 .................................................................... 210
- 大图的幂法 ...................................................................... 210
- 谷歌的玩具图 .................................................................... 211
- 大气中的二氧化碳 .............................................................. 212
- 卵巢癌数据 ...................................................................... 212
- 特征脸 ............................................................................ 212
- 词向量 ............................................................................ 214

## 项目

- 二分法 ............................................................................ 216
- 大气中二氧化碳的上升 ...................................................... 217
- 美国西海岸的COVID-19病例 .............................................. 218
- COVID-19病例世界地图 ...................................................... 218
- 邻居的颜色 ...................................................................... 219

## 各项活动的预备材料清单

目录中的活动在下表中以线性顺序再次列出，并附有指向每项活动外部在线预备材料的超链接。

| 所需预备 | 活动 |
| --- | --- |
| 观看44个微软Python视频中的前几个。观看SIAM 2014年的视频：什么是数据科学？浏览官方Python教程或 [JV-W] 中的基本语言设施。 | 01 工具概述 |
| 阅读 [JV-H] 第一章中关于iPython shell设施的内容。 | 02 与Python交互 |
| 浏览Git手册 | 03 使用git |
| 使用Python教程或 [JV-W] 练习 `if`、`while`、`for`、`range`、`print`、列表 `[]`、元组 `()` 和列表推导式。 | 04 转换表<br>练习：幂和 |
| 使用Python教程或 [JV-W]，学习函数、`def` 和 `lambda`。 | 05 近似导数<br>项目：二分法 |
| 使用Python教程或 [JV-W]，学习字典 `{}`、字符串和文件操作 `open`、`readlines` | 06 SARS-CoV-2病毒的基因组<br>项目：大气中二氧化碳的上升 |
| 学习 `pytest`、生成器表达式、`yield`、行和单元格魔法 | 07 斐波那契素数 |
| 从 [JV-H] 学习numpy基础，ufuncs、广播索引、掩码 | 08 Numpy速成<br>练习：参数传递<br>练习：分段函数 |
| 学习排序、分区 [JV-H]，以及从 [numpy.org] 快速创建矩阵的方法。 | 练习：行交换 |
| | 练习：矩阵平均 |
| | 练习：微分矩阵 |
| 学习如何使用matplotlib制作简单图表。阅读 [JV-H] 中关于聚合和掩码的内容。 | 练习：绘制函数 |
| | 练习：成对差值 |
| | 练习：豪斯多夫距离 |
| | 练习：$k$-近邻 |
| 了解scipy设施的概览。在线的scipy讲义非常有帮助。熟悉scipy的稀疏和积分模块。 | 09 传染病的SEIR模型 |
| | 练习：捕食者-猎物模型 |
| 学习用于矩阵分解、特征值等的numpy设施。 | 10 奇异值分解 |
| | 练习：列空间 |
| | 练习：零空间 |
| 介绍数据分析模块pandas。 | 练习：从字典创建Pandas |
| | 练习：鸢尾花数据集 |
| 巩固你的pandas技能。 | 11 蒂利库姆大桥上的自行车 |
| | 练习：股票价格 |
| | 练习：泰坦尼克号上的乘客 |
| | 项目：美国西海岸COVID-19病例的增长 |
| 熟悉geopandas、cartopy和matplotlib.animation。 | 12 地理空间数据可视化 |
| | 练习：函数动画 |
| | 项目：COVID-19病例世界地图 |
| 复习scipy.sparse。介绍NetworkX。 | 13 赌徒破产 |
| | 练习：保险公司 |
| | 练习：小图上的概率 |
| | 练习：埃伦费斯特思想实验 |
| 熟悉scipy.sparse的矩阵格式，特别是COO和CSR格式。 | 项目：邻居的颜色<br>练习：大图的幂法<br>练习：谷歌的玩具图 |
| 阅读 [JV-H] 中关于机器学习的优秀介绍。 | 15 通过回归进行监督学习<br>练习：大气中的二氧化碳 |
| 阅读关于无监督机器学习的内容，特别关注PCA。同时复习之前关于SVD的讲座。 | 16 通过PCA进行无监督学习<br>练习：卵巢癌数据<br>练习：特征脸 |
| 从 [JV-H] 学习机器学习中的文本特征。 | 17 潜在语义分析<br>练习：词向量 |

# I 部分 工具概述

2020年3月31日

本讲座是一个入门概述，旨在让你了解在后续讲座中将遇到的一些Python工具的广泛用途。每个讲座或课堂活动都由一个[Jupyter Notebook](https://jupyter.org/)（如本文档）引导，它结合了可执行代码、数学公式和文本注释。这个概述笔记本也用于检查和验证你是否已正确安装了我们稍后需要使用的一些Python模块。我们将在本概述和一些进一步的启动说明之后，从后续讲座开始深入学习使用Python进行基本编程。

编程、分析和计算数据的能力是生活技能。它们的用途远远超出了你的数学课程。为了说明这一点，让我们首先考虑我们在开始这些讲座时心中最紧迫的问题：COVID-19疾病在全球的进展。你稍后将深入学习的技能可以应用于理解许多类型的数据，包括COVID-19疾病进展的数据。在这个概述中，我们将使用一些Python工具来快速获取和可视化全球COVID-19疾病的数据。COVID-19的实时数据（其变化方式尚不清楚）也将在后续的几项活动中使用。

具体来说，这个笔记本包含执行这些任务所需的所有代码：

- 从云存储库下载今天的COVID-19数据，
- 从数据创建一个数据框对象，
- 使用地理空间模块将数据放在世界地图上，
- 从美国人口普查局下载县级地图，
- 可视化限制在俄勒冈州的COVID-19数据。

这里的材料旨在让你对我们稍后将深入学习的各种工具有一个概览。不期望你能立即消化这里的代码。这个概述的目标仅仅是激发你的兴趣，并激励你分配时间来学习接下来的材料。

## 1.1 你需要的模块

这些是我们将在下面使用的Python模块。

- matplotlib（用于Python中的各种绘图和可视化工具）
- descartes（用于使用matplotlib进行地图的专门可视化）
- gitpython（用于在Python中处理Git仓库）
- pandas（用于从原始数据创建数据框结构）
- geopandas（用于地理空间数据分析）
- urllib（用于从互联网URL获取资源）

如果你还没有安装这些模块，请安装它们。（如果你没有安装这些模块，尝试运行下一个单元格将会出错。）

```
import pandas as pd
import os
from git import Repo
import matplotlib.pyplot as plt
import geopandas as gpd
import urllib
import shutil
%matplotlib inline
```

## I.2 获取数据

约翰斯·霍普金斯大学系统科学与工程中心从多个来源整理了COVID-19数据，并将其作为“git”仓库在线提供在云服务器 https://github.com/CSSEGISandData/COVID-19 上。（我们将在后面的讲座中更多地了解git。）这些天，随着疾病的进展，每天都有新数据被推送到这个仓库中。

云服务器上的Git仓库可以被克隆，以在我们的计算机上获得一个相同的本地副本。让我们首先将约翰斯·霍普金斯COVID-19数据仓库的一个副本克隆到你计算机上的一个位置。请在下面名为covidfolder的变量中指定你计算机上的这个位置。一旦你克隆了仓库，下次运行相同的代码行时，它不会再次克隆。相反，它只会从云端拉取更新，以将你的本地副本与远程原始版本同步。

```
### 你想要下载covid数据的本地文件夹

covidfolder = '../../data_external/covid19'
```

记住你存储COVID-19数据的这个位置。当你在后续几天的活动中（包括作业项目）使用数据时，你需要返回到这个位置。

```
if os.path.isdir(covidfolder):    # 如果仓库存在，拉取最新数据
    repo = Repo(covidfolder)
    repo.remotes.origin.pull()
else:                              # 否则，从远程克隆
    repo = Repo.clone_from('https://github.com/CSSEGISandData/COVID-19.git',
                           covidfolder)
datadir = repo.working_dir + '/csse_covid_19_data/csse_covid_19_daily_reports'
```

文件夹datadir包含许多文件（如果需要，可以使用命令os.listdir(datadir)在这里列出所有文件）。文件名以像03-27-2020这样的日期开头，以.csv结尾。后缀csv代表“逗号分隔值”，这是一种用于存储未压缩数据的常见简单格式。

## I.3 检查特定日期的数据

Python 模块 pandas 是 Python 中所有数据科学任务的主力工具，它可以将每个这样的 .csv 文件转换为 DataFrame 对象。你将在本课程的后续部分学习更多关于 pandas 的知识。现在，让我们选择一个最近的日期，比如 2020 年 3 月 27 日，并检查该日期的 COVID-19 数据。

```python
c = pd.read_csv(datadir+'/03-27-2020.csv')
```

DataFrame 对象 `c` 有超过 3000 行。检查前五行已经让我们对数据布局有了很多了解：

```python
c.head()
```

```
[5]:
      FIPS    Admin2 Province_State Country_Region          Last_Update
0  45001.0  Abbeville   South Carolina             US  2020-03-27 22:14:55
1  22001.0      Acadia       Louisiana             US  2020-03-27 22:14:55
2  51001.0   Accomack        Virginia             US  2020-03-27 22:14:55
3  16001.0        Ada            Idaho             US  2020-03-27 22:14:55
4  19001.0      Adair             Iowa             US  2020-03-27 22:14:55

        Lat      Long_  Confirmed  Deaths  Recovered  Active
0  34.223334  -82.461707          4       0          0       0
1  30.295065  -92.414197          8       1          0       0
2  37.767072  -75.632346          2       0          0       0
3  43.452658 -116.241552         54       0          0       0
4  41.330756  -94.471059          1       0          0       0

          Combined_Key
0  Abbeville, South Carolina, US
1        Acadia, Louisiana, US
2       Accomack, Virginia, US
3            Ada, Idaho, US
4           Adair, Iowa, US
```

请注意，根据你阅读此内容时输出的渲染方式，后面的列可能会换行显示，或者只有滚动到边缘才能看到。这个对象 `c`（其头部部分如上所示）看起来像一个结构化数组。有与位置对应的特征，如纬度 `Lat` 和经度 `Long_` 所指定。列 `Confirmed`、`Deaths` 和 `Recovered` 分别代表相应位置因 COVID-19 导致的确认病例数、死亡数和康复病例数。

## I.4 将数据放在地图上

像 `c` 中那样的数据包含地理空间信息。可视化地理空间数据的一种方法是在地图上标出感兴趣的数量。我们将通过在其地理位置放置一个标记来可视化 `Confirmed` 列中的数据，并使标记大小与该位置的确认病例数相对应。模块 `geopandas`（`gpd`）非常适合可视化地理空间数据。它建立在 pandas 库之上。因此，很容易将我们的 pandas 对象 `c` 转换为 geopandas 对象。

```python
### 从 Lat, Long 创建几何对象
geo = gpd.points_from_xy(c['Long_'], c['Lat'])
### 将几何对象与 c 一起提供给 geopandas
gc = gpd.GeoDataFrame(c, geometry=geo)
gc.head()
```

```
[6]:
      FIPS  Admin2 Province_State Country_Region          Last_Update
0  45001.0  Abbeville  South Carolina             US  2020-03-27 22:14:55
1  22001.0     Acadia       Louisiana             US  2020-03-27 22:14:55
2  51001.0  Accomack        Virginia             US  2020-03-27 22:14:55
3  16001.0        Ada            Idaho             US  2020-03-27 22:14:55
4  19001.0      Adair             Iowa             US  2020-03-27 22:14:55

        Lat      Long_  Confirmed  Deaths  Recovered  Active
0  34.223334  -82.461707          4       0          0       0
1  30.295065  -92.414197          8       1          0       0
2  37.767072  -75.632346          2       0          0       0
3  43.452658 -116.241552         54       0          0       0
4  41.330756  -94.471059          1       0          0       0

                  Combined_Key                        geometry
0  Abbeville, South Carolina, US  POINT (-82.46171 34.22333)
1          Acadia, Louisiana, US  POINT (-92.41420 30.29506)
2       Accomack, Virginia, US  POINT (-75.63235 37.76707)
3            Ada, Idaho, US  POINT (-116.24155 43.45266)
4          Adair, Iowa, US  POINT (-94.47106 41.33076)
```

`gc` 和 `c` 之间的唯一区别是最后一列，它包含代表地球上点的新几何对象。接下来，为了在世界地图上这些点处放置标记，我们需要获取一个简单的低分辨率世界地图：

```python
[7]:
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world.plot();
```

![](img/05657437dd5f364bae70a1ac707c2a6f_12_0.png)

你可以从 [Natural Earth](https://www.naturalearthdata.com/) 下载并使用分辨率更好的地图，但这对于本概述来说就太偏离主题了。在上述低分辨率地图的基础上，我们现在可以放置大小与确认病例数成比例的标记。

```python
[8]: base = world.plot(alpha=0.3)
msz = 500 * gc['Confirmed'] / gc['Confirmed'].max()
gc.plot(ax=base, column='Confirmed', markersize=msz, alpha=0.7);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_13_0.png)

这些 Python 工具使我们能够极其轻松地立即识别出世界上的 COVID-19 问题区域。此外，随着其他日期数据的可用，只需重新运行此代码即可轻松更新这些可视化。

## I.5 限制到俄勒冈州

聚焦于我们所在的地区，让我们看看如何将数据框 `c` 中的 COVID-19 数据限制为俄勒冈州。

```python
[9]: co = c[c['Province_State']=='Oregon']
```

变量 `co` 现在包含限制为俄勒冈州的数据。然而，我们现在面临一个问题。为了可视化受限数据，我们需要一张俄勒冈州的地图。模块 `geopandas` 不包含任何关于俄勒冈州及其县的信息。但是，这些信息可以从 [美国人口普查局](https://www.census.gov/) 获得。（顺便说一下，2020 年人口普查正在进行中！不要忘记回复他们的调查。他们是我们高质量数据的权威来源之一。）

为了在俄勒冈州地图上可视化 COVID-19 信息，我们需要从人口普查局获取县界信息。这说明了在尝试分析数据时经常出现的一种情况：通常需要从多个来源获取和合并数据，以理解现实世界的现象。

快速的互联网搜索揭示了包含县信息的人口普查页面。信息可在以下 URL 的在线文件 `cb_2018_us_county_500k.zip` 中获得。Python 允许你使用其 `urllib` 模块下载此文件，甚至无需离开此笔记本。

```python
[10]: # 数据的 URL
census_url = 'https://www2.census.gov/geo/tiger/GENZ2018/shp/cb_2018_us_county_500k.zip'
```

```python
### 你的下载位置
your_download_folder = '../../data_external'
if not os.path.isdir(your_download_folder):
    os.mkdir(your_download_folder)
us_county_file = your_download_folder + '/cb_2018_us_county_500k.zip'

### 如果文件不存在则下载
if not os.path.isfile(us_county_file):
    with urllib.request.urlopen(census_url) as response, \
         open(us_county_file, 'wb') as out_file:
        shutil.copyfileobj(response, out_file)
```

现在，你的本地计算机上有一个 zip 文件，其内容中包含 geopandas 可以读取的县界几何信息文件。我们让 geopandas 直接读取 zip 文件：它知道从 zip 存档中提取哪些信息来制作带有几何的数据框。

```python
[11]: us_counties = gpd.read_file(f"zip://{us_county_file}")
us_counties.head()
```

```
[11]:   STATEFP COUNTYFP  COUNTYNS        AFFGEOID  GEOID       NAME LSAD  ALAND
0       21      007  00516850  0500000US21007  21007    Ballard   06  639387454
1       21      017  00516855  0500000US21017  21017    Bourbon   06  750439351
2       21      031  00516862  0500000US21031  21031     Butler   06  1103571974
3       21      065  00516879  0500000US21065  21065     Estill   06  655509930
4       21      069  00516881  0500000US21069  21069    Fleming   06  902727151

   AWATER                                           geometry
0  69473325  POLYGON ((-89.18137 37.04630, -89.17938 37.053...
1   4829777  POLYGON ((-84.44266 38.28324, -84.44114 38.283...
2  13943044  POLYGON ((-86.94486 37.07341, -86.94346 37.074...
3   6516335  POLYGON ((-84.12662 37.64540, -84.12483 37.646...
4   7182793  POLYGON ((-83.98428 38.44549, -83.98246 38.450...
```

对象 `us_counties` 包含所有县的信息。现在，我们需要将此数据限制为仅俄勒冈州的数据。查看列，我们发现一个名为 `STATEFP` 的列。通过搜索政府页面，我们发现 `STATEFP` 指的是一个 2 位的州 FIPS 代码。FIPS 代码指的是联邦信息处理标准，它曾经是一个“标准”，后来被认为过时，但至今仍在使用。撇开这些不谈，只需注意俄勒冈州的 FIPS 代码是 41。一旦我们知道这一点，python 使得将数据限制在俄勒冈州变得非常简单：

```python
ore = us_counties[us_counties['STATEFP']=='41']
ore.plot();
```

现在我们有了两个数据框中的俄勒冈州数据：`ore` 和 `co`。我们必须合并这两个数据框。这是处理真实数据时经常遇到的情况，因此 pandas 中有一个名为 `merge` 的功能。两个数据都有 FIPS 代码：在 `ore` 中，它位于 `GEOID` 列下；在 `co` 中，它被称为 `FIPS`。合并后的数据框由下面的变量 `orco` 表示：

```python
ore = ore.astype({'GEOID': 'int64'}).rename(columns={'GEOID' : 'FIPS'})
co = co.astype({'FIPS': 'int64'})
orco = pd.merge(ore, co.iloc[:,:-1], on='FIPS')
```

`orco` 对象现在同时包含了地理信息和 COVID-19 信息，这使得可视化变得极其容易。

```python
### 按确诊病例数为县着色绘图

fig, ax = plt.subplots(figsize=(12, 8))
orco.plot(ax=ax, column='Confirmed', legend=True,
          legend_kwds={'label': '# confirmed cases',
                       'orientation':'horizontal'})

### 标注县名

for x, y, county in zip(orco['Long_'], orco['Lat'], orco['NAME']):
    ax.text(x, y, county, color='grey')

ax.set_title('Confirmed COVID-19 cases in Oregon as of March 27 2020')
ax.set_xlabel('Latitude'); ax.set_ylabel('Longitude');
```

这是一个[等值区域图](chloropleth map)的例子，即根据某个数据变量的值对区域进行着色或阴影处理的地图。这是一种常用的数据可视化工具。

## I.6 向数据提问

不同的数据展示方式通常能带来不同的洞察。Python 生态系统中有许多可视化工具，随着学习的深入，你会对这些工具越来越熟悉。

与此同时，你可能有很多问题，而答案已经存在于我们下载的数据中。例如，你可能想知道俄勒冈州在 COVID-19 疫情方面与另外两个西海岸州相比情况如何。以下是从相同数据中提取的答案：

纽约的感染进程与疾病发源地湖北相比如何？同样，基于我们截至今日的数据，答案很容易提取，并显示在下方。

当然，COVID-19 形势在不断演变，因此这些数字在今天的课程之后立即就会过时。这种情况正以尚不清楚的方式演变。我相信，你和我一样，想知道在未来几个月内这些图表将如何变化。你将能够生成这样的图表，并从这些讲座中学到更多数据分析技能。随着你积累更多的技术技能，我鼓励你通过回到这个概览、获取最新数据并根据需要修改此处的代码，来回答你自己关于 COVID-19 的问题。事实上，一些后续作业将要求你进一步使用这个约翰·霍普金斯 COVID-19 全球数据集。通过稍微修改本讲座的代码，可以轻松地为任何其他州，或者实际上，世界上任何其他地区可视化 COVID-19 数据。

# II 与 Python 交互

2020年3月31日

Python 是一种现代的、通用的、面向对象的高级编程语言，具有简洁而富有表现力的语法。以下特性使得在 Python 中进行代码开发和调试变得容易：

- *Python 代码是解释型的*：无需编译代码。你的代码由 Python 解释器读取，并实时转换为计算机可执行的指令。
- *Python 是动态类型的*：无需声明变量的类型或函数输入的类型。
- *Python 具有自动垃圾回收或内存管理*：无需在使用变量前显式分配内存，也无需在使用后释放内存。

然而，请记住，由于需要反复检查对象的类型，这些特性也使得纯 Python 代码在重复循环中比（例如 C）更慢。因此，许多 Python 模块（例如我们很快将详细看到的 numpy）包含 C 或其他编译代码，然后将其包装在 Python 中，以利用 Python 的易用性而不损失速度。

与你的 Python 3 安装交互至少有四种方式。

1. 使用 Python shell
2. 使用 iPython shell
3. 将代码放在以 .py 结尾的 Python 文件中
4. 在 Jupyter notebook 中编写代码 + 文本

## II.1 Python shell

在你的系统中输入你使用的 python 命令（`python` 或 `python3`）来获取此 shell。我将使用 `python3`，因为这是我的系统所需的，但请确保在你的系统需要时将其替换为 `python`。这是终端中交互式 Python shell 的图像。

请注意上图中显示的交互式会话中的以下几点：

- 使用 `sqrt` 计算一个数的平方根，只有在*导入* `math` 模块后才能成功。Python 中的大部分功能由*模块*提供，例如 `math` 模块。有些模块，如 `math`，随 Python 一起提供，而其他模块则必须在安装 Python 后安装。
- 以 `#` 开头的字符串（如图中的“# works!”）将*注释*与代码区分开来。这在 Python shell 中以及下面讨论的其他 Python 交互形式中都是如此。
- `dir` 命令显示模块提供的功能。如你所见，`math` 模块除了 `sqrt` 之外还包含许多函数。

## II.2 iPython shell

iPython shell（在命令提示符中输入 `ipython` 或 `ipython3`，或从 Anaconda navigator 启动）提供了更强大的 shell 交互环境。iPython shell 具有自动完成、着色、命令历史记录、通过附加 `?` 获得自动帮助、与操作系统命令交互等功能。

## II.3 Jupyter Notebook

Jupyter notebook 是一个基于网络浏览器的图形环境，由单元格组成，单元格可以包含代码或文本。文本单元格应包含 markdown 语法的文本，这允许你不仅输入粗体和斜体文字，还可以输入表格、使用 latex 的数学公式等。Jupyter 的代码单元格可以包含各种语言的代码，但在这里我们将专门关注包含 Python 3 的代码单元格。

例如，从这句话开始的这段文本块标志着一个包含 *markdown* 内容的 jupyter notebook *单元格*的开始。如果你正在从 jupyter 查看此内容，请单击 jupyter 的顶部菜单 -> Cell -> Cell Type 以查看当前单元格的类型，或更改单元格类型。计算必须在*代码*单元格中进行，而不是在 *markdown* 单元格中。例如，要计算

$$\cos(\pi\sqrt{\pi})^7$$

我们接下来打开一个代码单元格，输入以下两行 Python 代码：

```python
from math import cos, sqrt, pi

cos(pi*sqrt(pi))**7
```

```
[1]: 0.14008146171564725
```

这种文本和代码的无缝集成使得 Jupyter 在为科学计算开发可重现环境方面具有吸引力。

## II.4 Python 文件

打开你喜欢的文本编辑器，输入一些 Python 代码，然后将文件保存为 `myfirstpy.py`。这是一个此类文件的简单示例。

```python
#------- myfirstpy.py -------------------------------
from math import cos, sqrt, pi

print('Hello, I can compute! ')
x = 3
y = cos(pi*sqrt(pi)*x)**7
print('Starting from x =', x, 'we have computed y=', y)
#----------------------------------------------------
```

通过在命令行输入以下命令来执行这样的 Python 文件

```
python3 ../pyfiles/myfirstpy.py
```

请注意，根据你的操作系统，你可能需要将上述命令替换为 `python ..\pyfiles\myfirstpy.py` 或类似的变体。

你也可以通过将文件内容加载到单元格中，以平台无关的方式从*本 Jupyter notebook 内部*执行 Python 文件。这是使用*行魔法*命令 `%load ../pyfiles/myfirstpy.py` 完成的。一旦你将此命令输入到代码单元格并执行该单元格，文件的内容将被复制到单元格中（同时，load 命令将被注释掉）。然后，返回到该单元格并*第二次*执行该单元格，将运行文件中相同的代码。

```python
### %load ../pyfiles/myfirstpy.py
from math import cos, sqrt, pi

print('Hello, I can compute! ')
x = 3
y = cos(pi*sqrt(pi)*x)**7
print('Starting from x =', x, 'we have computed y=', y)
```

```
Hello, I can compute!
Starting from x = 3 we have computed y= -0.013884089495354414
```

上述输出单元格应显示与在命令行上执行 Python 文件时获得的相同输出。

对于较大的项目（包括家庭作业），你将需要创建包含许多行 Python 代码的此类 Python 文件。因此，了解如何在你的系统中创建和执行 Python 文件至关重要。

## III

## 使用 Git

2020年4月2日

**Git** 是一个分布式版本控制系统（也是一个常独立于 Python 使用的程序）。版本控制系统用于跟踪包含许多文件（包括数据文件和代码）的项目变更历史，这些文件常被多人同时访问。Git 便于识别所做的更改、从 git 格式的云仓库获取修订版本，以及将修订版本推送到云端。

*GitHub* 是一个专门以 *git* 仓库形式提供数据的云服务器。还有许多其他类似的云服务，例如 Atlassian 的 *BitBucket*。

构成这些讲座的笔记本位于一个由 GitHub 托管的 git 仓库中。在本笔记本中，我们将描述如何从此远程 git 仓库获取材料。我们还将借此机会介绍一些*面向对象术语*，如类、对象、构造函数、数据成员和方法，这些术语在 Python 中非常普遍。已经熟悉这些术语和 GitHub 的用户可以跳转到[下一个活动](next activity)。

## III.1 我们在 GitHub 上的材料

讲义、练习、代码及所有配套材料可在 GitHub 仓库中找到，地址为 https://github.com/jayggg/mth271content

我们使用 git 的原因之一是，许多持续更新的数据集（如 COVID-19 数据集）是以 git 格式提供的。另一个原因是我们可能希望在活动中使用最新的新闻和数据。此类活动可能准备时间很短，因此云 git 仓库非常适合在开发过程中推送新材料：一旦材料上传到云端，你就可以立即访问它们。讲座结束后，材料可能会根据你的反馈进行修订和更新，这些修订版本也可以从 GitHub 获取。因此，熟悉 GitHub 是很有用的。

今天让我们花几分钟时间了解如何从 git 仓库获取材料。特别是，执行本笔记本将从 GitHub 拉取更新的数据，并将其放置在你指定的位置（如下所述）。

如果你想了解更多关于 git 的信息，网上有许多资源，例如 [Git 手册](Git Handbook)。从远程仓库获取材料最常用的方法是使用 git 的命令行工具，但就我们的目的而言，本笔记本中的 Python 代码就足够了。

## III.2 Python 中的 Git Repo 类

我们将使用 Python 模块 gitpython 来操作 git。（我们在第一次概述讲座中已经使用过这个模块。）gitpython 的文档包含大量关于如何使用其功能的信息。主要功能是一个名为 Repo 的类，它用于表示 git 仓库。

```
[1]: from git import Repo
```

Python 是一种面向对象的语言。工作区中的所有内容都是一个对象。对象是类的实例。类 Repo 的定义和特性通过上面的代码行导入到此工作区中。类有成员，可以是数据成员或属性（它们本身是驻留在类内存布局中的对象），或者称为方法的函数成员，它们提供类的功能。

你可以使用 help 查询 Repo 的功能。打开一个单元格并输入

```
help(Repo)
```

你会看到输出包含类 Repo 对象的详细文档，包括其所有可用的方法。

下面，我们将使用一个名为 clone_from 的方法。以下是该方法的类文档：

```
[2]: help(Repo.clone_from)
```

```
Help on method clone_from in module git.repo.base:

clone_from(url, to_path, progress=None, env=None, multi_options=None, **kwargs) method of builtins.type instance
    Create a clone from the given URL

    :param url: valid git url, see http://www.kernel.org/pub/software/scm/git/docs/git-clone.html#URLS
    :param to_path: Path to which the repository should be cloned to
    :param progress: See 'git.remote.Remote.push'.
    :param env: Optional dictionary containing the desired environment variables.
        Note: Provided variables will be used to update the execution
        environment for 'git'. If some variable is not specified in 'env'
        and is defined in 'os.environ', value from 'os.environ' will be used.
        If you want to unset some variable, consider providing empty string
        as its value.
    :param multi_options: See ``clone`` method
    :param kwargs: see the ``clone`` method
    :return: Repo instance pointing to the cloned directory
```

类有一个特殊的方法称为构造函数，你会在它的方法列表中找到 `__init__`。

```
[3]: help(Repo.__init__)
```

```
Help on function __init__ in module git.repo.base:

__init__(self, path=None, odbt=<class 'git.db.GitCmdObjectDB'>, search_parent_directories=False, expand_vars=True)
    Create a new Repo instance

    :param path:
        the path to either the root git directory or the bare git repo::

            repo = Repo("/Users/mtrier/Development/git-python")
            repo = Repo("/Users/mtrier/Development/git-python.git")
            repo = Repo("~/Development/git-python.git")
            repo = Repo("$REPOSITORIES/Development/git-python.git")
            repo = Repo("C:\Users\mtrier\Development\git-python\.git")

        - In *Cygwin*, path may be a ``cygdrive/...`` prefixed path.
        - If it evaluates to false, :envvar:`GIT_DIR` is used, and if this also evals to false,
          the current-directory is used.
    :param odbt:
        Object DataBase type - a type which is constructed by providing
        the directory containing the database objects, i.e. .git/objects. It will
        be used to access all object data
    :param search_parent_directories:
        if True, all parent directories will be searched for a valid repo as well.

        Please note that this was the default behaviour in older versions of GitPython,
        which is considered a bug though.
    :raise InvalidGitRepositoryError:
    :raise NoSuchPathError:
    :return: git.Repo
```

当你输入 `Repo(...)` 并传入 `__init__` 允许的参数时，`__init__` 方法会被调用。下面，我们将看到如何使用我们的 GitHub 仓库初始化一个 Repo 对象。

## III.3 你本地的仓库副本

接下来，你们每个人需要在*你的*计算机上指定一个位置，用于存放课程材料。这个位置可以指定为一个字符串，其中子文件夹用正斜杠分隔。请根据你的需要修改下面的字符串。

```
coursefolder = '/Users/Jay/tmpdir/'
```

Python 提供了一个 `os` 模块，以可移植（平台无关）的方式执行依赖于操作系统的任务。如果你没有给出文件夹的*完整*名称，`os` 可以尝试如下生成它：

```
import os
os.path.abspath(coursefolder)
```

```
'/Users/Jay/tmpdir'
```

请仔细检查输出是否是你在操作系统上预期的结果：如果不是，请在继续之前返回并修改 `coursefolder`。（Windows 用户应看到正斜杠转换为双反斜杠，而 Mac 和 Linux 用户通常会保留正斜杠。）

我们继续从 GitHub 下载课程材料。这些材料将存储在 `coursefolder` 的一个名为 `mth271content` 的*子文件夹*中，这是 git 仓库的名称。

```
[6]: repodir = os.path.join(os.path.abspath(coursefolder), 'mth271content')
repodir    # 子文件夹的完整路径名
```

```
[6]: '/Users/Jay/tmpdir/mth271content'
```

同样，上面输出的字符串变量 `repodir` 的值描述了你计算机上存放从 GitHub 获取的课程材料副本的位置。

## III.4 两种情况

现在有两种情况需要考虑：

1.  你是否是第一次下载远程 git 仓库？
2.  或者，你是否要返回远程仓库以更新材料？

在情况 1 中，你想要**克隆**仓库。这将在你的计算机上创建远程云仓库的本地副本。

在情况 2 中，你想要**拉取**仓库的更新（仅），即仅获取远程云中你现有本地副本中没有的更改。

为了确定你处于哪种情况，我将做如下假设。如果名为字符串 `repodir` 值的文件夹*已经存在*，那么我将假设你处于情况 2。否则，你处于情况 1。要查明文件夹是否存在，我们可以使用 `os` 的另一个功能：

```
[7]: os.path.isdir(repodir)
```

```
[7]: True
```

根据我上面的假设，如果你是第一次运行此笔记本，上面的输出应该是 `False`。当你在至少成功执行一次此笔记本后再次运行它时，你已经克隆了仓库，因此该文件夹将存在。

## III.5 克隆或拉取

下面的代码使用条件语句 `if` 和 `else`（包含在本讲座的先修阅读材料中）来检查文件夹是否存在：如果不存在，则将 GitHub 仓库的新本地副本克隆到你的本地硬盘驱动器。如果存在，则仅获取你的本地副本与远程仓库之间的差异（或更新），以便你的本地副本与远程保持同步。

```
[8]: if os.path.isdir(repodir):          # 如果仓库存在，拉取最新数据
        repo = Repo(repodir)
        repo.remotes.origin.pull()
    else:                                # 否则，从远程克隆
        repo = Repo.clone_from('https://github.com/jayggg/mth271content',
                              repodir)
```

- 这里 `repo` 是类 Repo 的一个**对象**。
- `Repo(repodir)` 调用构造函数，即 `__init__` 方法。

+   - `Repo.clone_from(...)` 调用了 `clone_from(...)` 方法。

现在，你已经将更新后的课程材料下载到计算机上的本地文件夹中。对象 `repo` 存储了关于这个文件夹的信息，你通过字符串变量 `repodir` 将其传递给了构造函数，这些信息存储在一个名为 `working_dir` 的**数据成员**中。你可以访问内存中对象的任何数据成员，访问方式与访问方法相同，使用点号 `.` 后跟成员名称。以下是一个示例：

```
[9]: repo.working_dir
[9]: '/Users/Jay/tmpdir/mth271content'
```

请注意，`Repo` 对象要么是用 `repodir` 初始化的（如果该文件夹存在），要么被设置为克隆一个位于某个 URL 的远程仓库。

## III.6 更新与未来材料

以下说明适用于那些希望在未来持续跟踪 git 仓库的用户。假设你想用 GitHub 上的新材料更新你的本地文件夹。但与此同时，你又想随心所欲地实验和修改笔记本。这可能会产生冲突的版本，我们应该知道如何处理这种情况。

考虑这样一种情况：我已经将对某个文件的更改推送到了远程 git 仓库，而你希望你的本地文件夹能反映这些更改。但是，你一直在本地处理同一个文件，并且已经对它进行了修改——也许你给自己留了个笔记要查点东西，或者你找到了比我提供的更好的解释或更好的代码。你想保留你的更改。

你应该知道，一旦你修改了一个被 git *跟踪*为远程文件本地副本的文件，并且你要求 git 更新，*git 将拒绝覆盖你的更改*。因为远程版本的文件和本地版本的文件现在处于*冲突*状态，简单的 `git pull` 命令将会失败。Git 提供了帮助解决此类冲突的机制，但今天我们尽量保持简单。以下方法虽然会使文件数量翻倍，但优点是简单易行：

前往你计算机上的 `repodir` 位置。将 `jupyter` 子文件夹复制一份，比如命名为 `jupyterCopy`。用你修改了变量（如上面的 `coursefolder`）后保存的这个文件，覆盖 `jupyterCopy` 文件夹中此笔记本（名为 `03_Working_with_git.ipynb`）的副本。请注意，`jupyterCopy` 未被 git 跟踪：云仓库中没有同名的远程文件夹。因此，你在 `jupyterCopy` 中所做的任何更改都不会被 git 干扰。所以你可以自由地修改此文件夹内的任何 jupyter 笔记本。下次你从 `jupyterCopy` 运行此文件时，它会将远程仓库的更新拉取到原始的 `jupyter` 文件夹中。这样，你既可以从云端在 `jupyter` 中获取更新，同时又能在 `jupyterCopy` 中保留你的修改。

或者，如果你喜欢在命令行上工作，你可以不运行这个笔记本，而是在命令行上运行 python 文件 `update_course.py`。你应该将此文件移到仓库外部，并在将字符串 `coursefolder` 的值更改为你的特定本地文件夹名称后保存它。

# IV 转换表

2020年4月2日

这个基础练习旨在检查和巩固你对非常基本的 python 语言特性的理解。它模仿了 [HPL] 中的一个类似活动，涉及一个简单的温度转换公式。你可能见过或自己拥有类似下面这样的厨房速查表：

| | 华氏度 | 摄氏度 |
|---|---|---|
| 低温烤箱 | 200 F | 90 C |
| 极慢烤箱 | 250 F | 120 C |
| 慢烤箱 | 300-325 F | 150-160 C |
| 中慢烤箱 | 325-350 F | 160-180 C |
| 中温烤箱 | 350-375 F | 180-190 C |
| 中高温烤箱 | 375-400 F | 190-200 C |
| 高温烤箱 | 400-450 F | 200-230 C |
| 极高温烤箱 | 450-500 F | 230-260 C |

这是模仿网站 [Cooking Conversions for Old Time Recipes](https://www.ochef.com/) 上的一个转换表，许多人发现它对于转换欧洲的老食谱特别有用。当然，“旧大陆”已经转向更新、更合理的公制系统，所以所有欧洲食谱，无论新旧，都必然使用摄氏度（C）标注温度。即使食谱不能引起你的兴趣，也要知道每个科学家都必须学会使用公制系统。

摄氏度值可以通过以下公式转换为华氏度系统：

$$F = \frac{9}{5}C + 32.$$

本练习的任务是根据此公式打印一个 F 和 C 值的表格。在完成此任务的过程中，你将回顾基本的 python 语言特性，如 `while` 循环、`for` 循环、`range`、`print`、列表和元组、`zip` 以及列表推导式。

## IV.1 使用 while 循环

我们首先使用 `while` 循环制作一个从 0 C 到 250 C 的 F 和 C 值表。

```
[i]: print('F    C')
```

```
C = 0
while C <= 250:
    F = 9 * C / 5 + 32
    print(F, C)
    C += 10
```

F    C
32.0 0
50.0 10
68.0 20
86.0 30
104.0 40
122.0 50
140.0 60
158.0 70
176.0 80
194.0 90
212.0 100
230.0 110
248.0 120
266.0 130
284.0 140
302.0 150
320.0 160
338.0 170
356.0 180
374.0 190
392.0 200
410.0 210
428.0 220
446.0 230
464.0 240
482.0 250

这个单元格展示了如何进行加法、乘法、赋值、递增、打印以及运行 while 循环。这些基本的语言特性在本讲座的先修阅读材料——官方 python 教程中题为“Python 非正式入门”的部分——中介绍得非常好。（请注意，所有指向先修阅读材料的指针都列在开头目录之后。）

## IV.2 调整打印输出

检查上面的输出，我们注意到它并不像打印的表格那样完美对齐。以下是我们如何使用 print 的特性来按照我们的喜好格式化或对齐它们。

像 `%10.3f` 这样的格式化选项可用于对齐。通过一个例子很容易描述这一点：

%10.3f：打印 3 位小数，字段宽度 10
%9.2e：打印 2 位小数，字段宽度 9，科学计数法

输入 `help(print)` 可以回顾这些以及其他选项。下面，我们使用固定宽度 4 来格式化 F 和 C 值。

```
[2]: print('   F   C')

C = 0
```

```
while C <= 250:
    F = 9 * C / 5 + 32
    print('%4.0f %4.0f' % (F, C))
    C += 10
```

F  C
32  0
50  10
68  20
86  30
104  40
122  50
140  60
158  70
176  80
194  90
212  100
230  110
248  120
266  130
284  140
302  150
320  160
338  170
356  180
374  190
392  200
410  210
428  220
446  230
464  240
482  250

## IV.3 使用 for 循环执行相同操作

除了 while 循环结构，python 还有 for 循环，它通常更安全，可以避免意外错误导致系统进入无限循环。还要回忆一下非常有用的 `range` 结构。循环语句

```
for i in range(4):
```

隐式地遍历 i=0,1,2,3，使用 range 的默认起始值 0 和默认步长值 1。对于我们的温度转换任务，我们以 10 度为步长，而不是默认的 1：

```
[3]: print('  F  C')
for C in range(0, 250, 10):
    F = 9 * C / 5 + 32
    print('%4.0f %4.0f' % (F, C))
```

F  C
32  0
50  10
68  20
86  30
104  40
122  50
140  60
158  70
176  80
194  90
212  100
230  110
248  120
266  130
284  140
302  150
320  160
338  170
356  180
374  190
392  200
410  210
428  220
446  230
464  240

## IV.4 是否存在一个温度，其华氏度和摄氏度值相等？

从上面的值可以看出，对于摄氏度列每增加 10 度，我们看到华氏度列相应增加 18 度。由于这些不同的增长率，我们应该会看到在较低的摄氏度值处数值重合。专注于较低的摄氏度值，让我们再次运行 for 循环：

```
[4]: print('   F   C')
for C in range(-50, 50, 5):
    F = 9 * C / 5 + 32
    print('%4.0f %4.0f' % (F, C))
```

F   C
-58 -50
-49 -45
-40 -40
-31 -35
-22 -30
-13 -25
 -4 -20
  5 -15
 14 -10
 23  -5
 32   0
 41   5
 50  10
 59  15
 68  20
 77  25
 86  30
 95  35
104  40
113  45

正如你从上面的输出所见，在 −40 度时，华氏度和摄氏度刻度重合。如果你在明尼苏达州生活过，你可能知道 −40 度是什么感觉，而且你很可能已经知道我们刚刚发现的这个事实（明尼苏达人在寒冷中互相安慰时，经常会提到这个小知识）。

## IV.5 存储到列表中

如果我们想在之后使用上面打印的表格，就必须再次运行循环。我们的转换问题非常小，因此可以随意运行任意多次循环而没有代价，但在许多实际问题中，循环包含昂贵的计算。因此，人们通常希望将循环中计算的量存储起来，以便以后重用。列表是实现这一目的的良好结构。

首先我们应当注意，Python 有*列表*和*元组*。只有前者可以在创建后修改。这里是一个列表的例子：

```
[5]: Cs = [0, 10]    # 使用 [] 创建列表
    Cs.append(20)  # 通过追加条目进行修改
    Cs
```

[5]: [0, 10, 20]

这里是一个元组的例子：

```
[6]: Cs = (0, 10)    # 使用 () 创建元组
```

你访问元组元素的方式与列表元素相同，因此无论 Cs 是列表还是元组，`Cs[0]` 都会给出第一个元素。但是，更改容器元素的语句 `Cs[0] = -10` 只有在 Cs 是列表时才有效。我们说列表是*可变的*，而元组是*不可变的*。元组通常比列表更快，但列表比元组更灵活。

下面是一个如何在循环中将计算出的 C 和 F 值存储到列表中的例子。

```
[7]: Cs = []    # 空列表
    Fs = []

    for C in range(0, 250, 25):
        Cs.append(C)
        Fs.append(9 * C / 5 + 32)
```

列表 Cs 和 Fs 可以在之后被访问：

```
[8]: print(Cs)
```

[0, 25, 50, 75, 100, 125, 150, 175, 200, 225]

```
[9]: print(Fs)
```

[32.0, 77.0, 122.0, 167.0, 212.0, 257.0, 302.0, 347.0, 392.0, 437.0]

这不像之前的输出那么美观。但我们可以轻松地运行一个循环，并以任何我们喜欢的格式打印存储的值。这是一个展示 *pythonic* 特性 `zip` 的好机会，它允许你*同时*遍历两个列表：

```
print('   F   C')
for C, F in zip(Cs, Fs):
    print('%4.0f %4.0f' % (F, C))
```

F   C
32   0
77  25
122  50
167  75
212 100
257 125
302 150
347 175
392 200
437 225

## IV.6 列表推导式

在 Python 中创建列表的另一种非常有趣的方式是使用*列表推导式*特性。使用列表推导式的代码读起来几乎像英语。让我们通过从现有的 C 值列表 Cs 创建 F 值列表来说明这一点。我们不是像上面那样在循环中创建 Fs，而是在*列表推导式*中，我们只需说明列表 Fs 的每个值是通过对列表 Cs 中的*每个 C* 应用一个公式得到的：

```
Fs = [9 * C / 5 + 32    for C in Cs]
```

注意这如何使代码紧凑而不牺牲可读性：正是这样的结构让你听到那么多对 Python 表达能力的赞誉。对于数学家来说，列表推导式语法也让人想起数学中的集合表示法：集合（列表）Fs 用数学符号描述为

$$Fs = \left\{ \frac{9}{5}C + 32 : C \in Cs \right\}.$$

注意它与列表推导式代码的相似之处。（可以随意检查上面单行代码计算的 Fs 是否与我们之前在循环中计算的 Fs 相同。）

# V

近似导数

2020年4月7日

在微积分中，你学习了导数及其在建模变化率重要的过程中的核心作用。我们如何在计算机上计算导数？

回想一下你在第一门微积分课程中计算导数的方法。你记住了简单函数如 cos x、sin x、exp x、x^n 等的导数。然后你学习了乘积法则、商法则、链式法则等规则。最终，你可以通过将复杂函数分解为更简单的部分并应用规则来系统地计算复杂函数的导数。我们可以教计算机同样的规则，并提出一个计算导数的算法。这就是自动微分背后的思想。像 sympy 这样的 Python 模块可以以这种方式符号化地计算导数。然而，这种方法有其局限性。

在现实世界中，我们经常遇到复杂的函数，例如无法用简单分量函数表示的函数，或者只能从某些专有公司代码查询其值的函数，或者其值基于表格的函数，比如这个函数。

![](img/05657437dd5f364bae70a1ac707c2a6f_34_0.png)

这个函数代表了特斯拉今年截至昨天的股票价格（如果你好奇的话，我是用几行 Python 代码获取的）。这个函数很复杂（更不用说令人沮丧了——它反映了因疫情导致的市场低迷）。但它的变化率驱动着一些投资决策。分析师们通常不看波动的每日股票价值，而是看趋势线（如上面的滚动周均值）的变化率，这个函数当然不能用几个简单的函数如正弦或余弦来表示。

在这个活动中，我们将使用你在微积分中学到的东西来计算导数的数值近似。

## V.1 数值微分

假设 $f$ 是一个单变量实函数 $x$。它在任何点 $x$ 的导数是其图像在 $x$ 处切线的斜率。正如你从微积分中无疑记得的那样，这个斜率可以通过割线的斜率进行数值近似：

$$f'(x) \approx \frac{f(x+h/2) - f(x-h/2)}{h}$$

下面是某个函数 $f$ 在 $x$ 处的切线图，其斜率为 $f'(x)$，以及斜率为上述右侧近似值的割线。显然，随着间距 $h$ 的减小，割线成为切线越来越好的近似。

![](img/05657437dd5f364bae70a1ac707c2a6f_35_0.png)

右侧公式

$$\frac{f(x+h/2) - f(x-h/2)}{h}$$

只要我们能计算出 $f(x+h/2)$ 和 $f(x-h/2)$ 的值，就可以在 Python 中实现。当 $h \to 0$ 时，我们应该能得到 $f'(x)$ 的良好近似。

## V.2 二阶导数

我们再进一步，通过以下方式近似二阶导数：

$$f''(x) \approx \frac{f'(x+h/2) - f'(x-h/2)}{h}$$
$$\approx \frac{\left(\frac{f(x+h/2+h/2)-f(x+h/2-h/2)}{h}\right) - \left(\frac{f(x-h/2)-f(x-h/2-h/2)}{h}\right)}{h}$$
$$\approx \frac{f(x+h) - 2f(x) + f(x-h)}{h^2}$$

这就是二阶导数的**中心差分公式**。
这个活动的第一个任务是编写一个函数来计算上述二阶导数近似值，

$$\frac{f(x-h) - 2f(x) + f(x+h)}{h^2}$$

给定任何单变量函数 $f$。参数 $h$ 也应该是输入，但可以取默认值 $10^{-6}$。

这个活动的先决阅读材料包括 Python 函数、关键字参数、位置参数和 lambda 函数。让我们在计算导数近似值时应用所有这些概念。注意 Python 允许你将函数本身作为参数传递给其他函数。因此，即使不知道要对哪个具体函数 $f$ 应用中心差分公式，我们也可以编写一个通用函数 D2 来为任何 $f$ 实现该公式。

```
def D2(f, x, h=1E-6):
    return (f(x-h) - 2*f(x) + f(x+h)) / (h*h)
```

让我们将这个公式应用于一些不错的函数，比如正弦函数。

```
from math import sin

D2(sin, 0.2)
```

-0.19864665468105613

当然我们知道 $\sin(x)$ 的二阶导数是其自身的负数，因此一个快速的正确性测试是将上述值与 $-\sin(0.2)$ 的值进行比较。

```
-sin(0.2)
```

-0.19866933079506122

我们如何将 D2 应用于，比如 $\sin(2x)$？一种方法是定义一个返回 $\sin(2 * x)$ 的函数，然后将其传递给 D2，如下所示。

```
def g(x):
    return sin(2*x)

D2(g, 0.2)
```

-1.5576429035490946

另一种方法是使用 `lambda` 函数。这提供了一种单行写法，而不会损害代码可读性。

```
D2(lambda x: sin(2*x), 0.2)  # 中心差分近似
```

[5]: -1.5576429035490946

当然，在这两种情况下，计算值都近似于 $\sin''(2x) = -4\sin(2x)$ 的实际值，从而验证了我们的代码。

```
[6]: -4*sin(2* 0.2) # 实际的二阶导数值
```

[6]: -1.557673369234602

## V.3 误差

我们刚刚实现的近似公式的误差是

$$\varepsilon(x) = f''(x) - \frac{f(x-h) - 2f(x) + f(x+h)}{h^2}$$

虽然我们无法在不知道真实值 $f''(x)$ 的情况下知道误差 $\varepsilon(x)$，但微积分为你提供了所有工具来界定这个误差。

将泰勒展开式

$$f(x+h) = f(x) + hf'(x) + \frac{h^2}{2}f''(x) + \frac{h^3}{6}f'''(x) + \frac{h^4}{24}f''''(x) + \cdots$$

和

$$f(x-h) = f(x) - hf'(x) + \frac{h^2}{2}f''(x) - \frac{h^3}{6}f'''(x) + \frac{h^4}{24}f''''(x) + \cdots$$

代入 $\varepsilon(x)$ 的定义，我们发现经过几次消去后，主导项是 $O(h^2)$，当 $h \to 0$ 时。

这意味着如果 $h$ 减半，误差应该减少 4 倍。让我们看看应用于简单函数

$$f(x) = x^{-6}$$

在，比如 $x = 1$ 处的导数近似误差。我相信你可以用你的微积分知识计算出精确的导数。在下面的代码中，我们从计算出的导数近似值中减去这个精确导数以获得误差。

```
[7]: print(' h D2 Result Error')
for k in range(4,8):
    h = 2**(-k)
    d2g = D2(lambda x: x**-6, 1, h=h)
    e = d2g - 42
    print('%.0e %.5f %7.6f' %(h, d2g, e))
```

h D2 Result Error
6e-02 42.99863 0.998629
3e-02 42.24698 0.246977
2e-02 42.06158 0.061579
8e-03 42.01538 0.015384

显然，我们观察到当 $h$ 减半时，误差减少了 4 倍。这与我们从上面的泰勒展开分析中预期的相符。

## V.4 局限性

当我们取 $h$ 非常接近 0 的值时，可以看到像这样的数值微分公式存在一个严重的局限性。尽管微积分中的极限过程依赖于 $h$ 趋近于 0，但你的计算机并不擅长处理非常小的数字。这会产生问题。与其将 $h$ 减半，不如让我们将 $h$ 激进地减少 10 倍，降至 $10^{-13}$，并观察结果。

```python
for k in range(1,14):
    h = 10**(-k)
    d2g = D2(lambda x: x**-6, 1, h)
    print('%.0e %18.5f' % (h, d2g))
```

```
1e-01          44.61504
1e-02          42.02521
1e-03          42.00025
1e-04          42.00000
1e-05          41.99999
1e-06          42.00074
1e-07          41.94423
1e-08          47.73959
1e-09        -666.13381
1e-10          0.00000
1e-11          0.00000
1e-12  -666133814.77509
1e-13  66613381477.50939
```

尽管数学论证让我们预期随着 $h \to 0$ 会得到更好的近似值，但我们发现计算机对于 $h < 10^{-8}$ 的结果完全错误！问题在于计算机无法进行精确算术：无限的实数系统被所谓的 IEEE 标准中允许的有限数字集所取代。这会导致误差，称为*舍入误差*，这与我们讨论的近似误差 $\varepsilon(x)$ 不同。具体来说，发生的情况是，对于小的 $h$，我们减去了非常接近的数字，产生了舍入误差；然后我们乘以一个大数（$1/h^2$），放大了这些舍入误差。本课程不会深入探讨舍入误差，但值得警惕。

# VI SARS-CoV-2 的基因组

2020年4月7日

由于大多数数据以文件和流的形式出现，数据科学家必须能够有效地处理它们。Python 提供了许多便利设施来简化这一过程。在这次课堂活动中，我们将通过检查一个包含本学期一直扰乱我们生活的病毒的遗传密码的文件，来回顾 Python 的一些文件、字符串和字典功能。这是一张显示该病毒的透射电子显微照片（来自 [CDC 的公共领域图像](https://www.cdc.gov)，由 H. A. Bullock 和 A. Tamin 提供）。

![](img/05657437dd5f364bae70a1ac707c2a6f_39_0.png)

每个生物体的遗传密码都是由称为**核苷酸**或**碱基**的简单分子组成的长序列。尽管自然界中存在许多核苷酸，但在 DNA 中只发现了 4 种核苷酸，分别标记为 A、C、G 和 T。它们是腺嘌呤、胞嘧啶、鸟嘌呤和胸腺嘧啶的缩写。尽管[很难将病毒归类为生物体](https://example.com)，但它们也有由核苷酸组成的遗传密码。

## VI.1 获取基因组

NCBI（美国国家生物技术信息中心）最近开始维护一个与导致 COVID-19 的病毒相关的遗传序列的[数据中心](https://example.com)。回想一下，该病毒的名称是 SARS-CoV-2（与疾病名称 COVID-19 不同），全称是“严重急性呼吸综合征冠状病毒 2”。使用正确的病毒名称在 NCBI 网站上搜索将帮助你找到许多公开可用的数据集。

让我们下载 [NCBI 的参考序列 NC_045512](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512)，它提供了从武汉海鲜市场采集的 SARS-CoV-2 样本中提取的完整基因组，称为武汉-Hu-1 分离株。下面是一段使用 urllib 的代码，它将尝试直接从下面指定的 URL 下载。目前尚不清楚此 URL 是否会作为稳定的永久链接。如果你在执行下一个单元格时遇到问题，请直接访问 [NC_045512 的网页](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512)，点击“FASTA”（一种数据格式），然后点击“Send to”一个文件。然后将文件保存在下面 f 中提到的相对位置，即我们本课程中存放所有数据文件的文件夹内。

```python
### NCBI url:

url = 'https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?tool=portal&' + \
      'save=file&log$=seqview&db=nuccore&report=fasta&id=1798174254&' + \
      'extrafeat=null&conwithfeat=on&hide-cdd=on'

### your local downloaded file:

f = '../../data_external/SARS-CoV-2-Wuhan-NC_045512.2.fasta'
```

```python
import os
import urllib
import shutil

if not os.path.isdir('../../data_external/'):
    os.mkdir('../../data_external/')

r = urllib.request.urlopen(url)
fo = open(f, 'wb')
shutil.copyfileobj(r, fo)
fo.close()
```

如[描述数据](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512)的页面中所述，此文件提供了病毒的 RNA。

```python
lines = open(f, 'r').readlines()
```

文件已以只读模式打开。变量 lines 包含文件所有行的列表。以下是前五行：

```python
lines[0:5]
```

```
['>NC_045512.2 Severe acute respiratory syndrome coronavirus 2 isolate\u2028-Wuhan-Hu-1, complete genome\n',
 'ATTAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCTGTTCTCTAAA\n',
 'CGAACTTAAAATCTGTGTGGCTGTCACTCGGCTGCATGCTTAGTGCACTCACGCAGTATAATTAATAAC\n',
 'TAATTACTGTCGTTGACAGGACACGAGTAACTCGTCTATCTTCTGCAGGCTGCTTACGGTTTCGTCCGTG\n',
 'TTGCAGCCGATCATCAGCACATCTAGGTTTCGTCCGGGTGTGACCGAAAGGTAAGATGGAGAGCCTTGTC']
```

第一行是数据的描述。长的遗传密码被分成以下几行。我们需要从每一行中去除行尾字符，以重新组装 RNA 字符串。以下是去除行尾字符的一种方法：

```python
lines[1].strip()
```

```
'ATTAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCTGTTCTCTAAA'
```

让我们对从第一行开始的每一行都这样做。由于 lines 是一个列表对象，忽略列表的第一个元素是通过 lines[1:] 完成的。（如果你还不知道这一点，你必须复习列表访问结构。）以下代码使用字符串操作 join 将各行组合成一个长字符串。这就是病毒的 RNA。

```python
rna = ''.join([line.strip() for line in lines[1:]])
```

下面打印了冠状病毒 RNA 的前一千个字符和后一千个字符：

```python
rna[:1000]
```

```
'ATTAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCTGTTCTCTAAACGAACTTAAAATCTGTGTGGCTGTCACTCGGCTGCATGCTTAGTGCACTCACGCAGTATAATTAATAACTAATTACTGTCGTTGACAGGACACGAGTAACTCGTCTATCTTCTGCAGGCTGCTTACGGTTTCGTCCGTGTTGCAGCCGATCATCAGCACATCTAGGTTTCGTCCGGGTGTGACCGAAAGGTAAGATGGAGAGCCTTGTCCCTGGTTTCAACGAGAAAACACACGTCCAACTCAGTTTGCCTGTTTTACAGGTTCGCGACGTGCTCGTACGTGGCTTTGGAGACTCCGTGGAGGAGGTCTTATCAGAGGCACGTCAACATCTTAAAGATGGCACTTGTGGCTTAGTAGAAGTTGAAAAAGGCGTTTTGCCTCAACTTGAACAGCCCTATGTGTTCATCAACGTTCGGATGCTCGAACTGCACCTCATGGTCATGTTATGGTTGAGCTGGTAGCAGAACTCGAAGGCATTCAGTACGGTCGTAGTGGTGAGACACTTGGTGTCCTTGTCCCTCATGTGGCGAAATACCAGTGGCTTACCGCAAGGTTCTTCTTCGTAAGAACGGTAATAAAGGAGCTGGTGGCCATAGTTACGGCGCCGATCTAAAGTCATTTGACTTAGGCGACGAGCTTGGCACTGATCCTTATGAAGATTTTCAAGAAAACTGGAACACTAAACATAGCAGTGGTGTTACCCGTGAACTCATGCGTGAGCTTAACGGAGGGGCATACACTCGCTATGTCGATAACAACTTCTGTGGCCCTGATGGCTACCCTCTTGAGTGCATTAAAGACCTTCTAGCACGTGCTGGTAAAGCTTCATGCACTTTGTCCGAACAACTGGACTTTATTGACACTAAGAGGGGTGTATACTGCTGCCGTGAACATGAGCATGAAATTGCTTGGTACACGGAACGTTCT'
```

```python
rna[-1000:]
```

```
'GCTGGCAATGGCGGTGATGCTGCTCTTGCTTGCTGCTGCTTGACAGATTGAACCAGCTTGAGAGCAAAATGTCTGGTAAAGGCCAACAACAACAAGGCCAAACTGTCACTAGAAATCTGCTGCTGAGGCTTCTAAGAAGCCTCGGCAAAAACGTACTGCCACTAAAGCATACAATGTAACACAAGCTTTCGGCAGACGTGGTCCAGAACAAACCCAAGGAAATTTTGGGGACCAGGAACTAATCAGACAAGGAACTGATTACAAACATTGGCCGCAAATTGCACAATTTGCCCCCAGCGCTTCAGCGTTCTTCGGAATGTCGCGCATTGGCATGGAAGTCACACCTTCGGGAACGTGGTTGACCTACACAGGTGCCATCAAATTGGATGACAAAGATCCAAATTCAAAGATCAAGTCATTTTGCTGAATAAGCATATTGACGCATACAAAACATTCCCACCAACAGAGCCTAAAAGGACAAAAAGAAGAAGGCTGATGAAACTCAAGCCTTACCGCAGAGACAGAAGAAACAGCAAACTGTGACTCTTCTTCCTGCTGCAGATTTGGATGATTTCTCCAAACAATTGCAACAATCCATGAGCAGTGCTGACTCAACTCAGGCTAAACTCATGCAGACCACACAAGGCAGATGGGCTATATAAACGTTTTCGCTTTTCCGTTTACGATATATAGTCTACTCTTGTGCAGAATGAATTCTCGTAACTACATAGCACAAGTAGATGTAGTTAACTTTAATCTCACATAGCAATCTTTAATCAGTGTGTAACATTAGGGAGGACTTGAAAGAGCCACCACATTTTCACCGAGGCCACGCGGAGTACGATCGAGTGTACAGTGAACAATGCTAGGGAGAGCTGCCTATATGGAAGAGCCCTAATGTGTAAAATTAATTTTAGTAGTGCTATCCCCATGTGATTTTAATAGCTTCTTAGGAGAATGACAAAAAAAAAAAAAAAAAAAAAAAAAAAA'
```

以下是 RNA 的总长度：

```python
len(rna)
```

```
29903
```

虽然人类基因组长度超过 30 亿，但这种病毒的基因组长度甚至不到 30000。

## VI.2 寻找一种蛋白质

在描述 RNA 时，T（胸腺嘧啶）通常被 U（尿嘧啶）取代。例如，在上周五发表的一篇有趣的《纽约时报》文章中就是这样做的。该文章解释了这种 RNA 密码如何使受感染的宿主细胞产生多种蛋白质。科学家对其中一些蛋白质的功能有很好的了解，但并非全部。

以下是文章中关于一种被昵称为**病毒释放器 ORF7a** 的蛋白质的引述：

> 当新病毒试图逃离细胞时，细胞可以用一种叫做 tetherin 的蛋白质将其捕获。一些研究表明，ORF7a 会减少受感染细胞的 tetherin 供应，从而允许更多的病毒逃逸。研究人员还发现，该蛋白质可以触发受感染细胞自杀——这导致了 Covid-19 对肺部的损害。

文章随后给出了 **ORF7a** 序列，我已将其复制并粘贴到下一个单元格中，并添加了一些字符串换行。注意文章使用了小写字符和字符 u 而不是 T。

```python
orf7a = \
    'augaaaauuauucuuuucuuggcacugauaacacucgcuacuugugagcuuuaucacuaccaag' + \
    'aguguguuagagguacaacaguacuuuuaaagaaccuugcucuucuggaacaucgagggcaa' + \
    'uucaccauuucauccucuagcugauaacaaauuugcacugacuugcuuuagcacucauuugcu' + \
    'uuugcuuguccugacggcguaaaacacgucuaucaauacgugccagaucaguuucacuaaac' + \
    'uguucaucagacaagaggaagucaagaacuuuacucuccaauuuuucuuauuguugcggcaau' + \
    'aguguuauaacacuuugcuucacacucaaaagaagacagaaugauugaacuuucauuuaauug' + \
    'acuucuauuuguguuuuagccuuucgcuauuccuuguuuuaauuagcuuauuauucuuuug' + \
    'guucucacuugaacugcaagaaucauaaugaaacuugucacgccuaaacgaac'
```

## VI.3 核苷酸频率

遗传密码中某个碱基或核苷酸的**频率**是其出现次数除以密码长度。不同核苷酸频率的变化，称为**核苷酸偏性**，在不同生物体间存在差异，并且已知具有生物学意义。生物学家也常讨论*GC含量*，即RNA或DNA中含氮碱基（G和C）的百分比，以此了解其稳定性。

本活动的下一个任务是创建一个名为`freq`的*python字典*，其键为核苷酸字符，值为该字符在病毒RNA中出现的次数。创建完成后，例如`freq['A']`应输出核苷酸A的频率。

```python
freq = {b: rna.count(b)/len(rna)    for b in 'ATGC'}
```

```python
freq
```

```
{'A': 0.29943483931378123,
 'T': 0.32083737417650404,
 'G': 0.19606728421897468,
 'C': 0.18366050229074005}
```

## VI.4 华盛顿样本

美国国家生物技术信息中心（NCBI）最近的一个数据集，显然于4月3日刚提交同行评审，声称包含来自我们邻州华盛顿的一个病毒样本的基因组。你可以在那里找到它，标记为[数据集 MT293201](https://www.ncbi.nlm.nih.gov/nuccore/MT293201)。让我们来看看。（同样，如果下面的网址失效，请前往NCBI网页，找到并下载该样本的相应数据文件，同样是FASTA格式，并使用下面的名称f2保存。）

```python
url2 = 'https://www.ncbi.nlm.nih.gov/sviewer/viewer.cgi?' + \
    'tool=portal&save=file&log$=seqview&db=nuccore&report=fasta&' + \
    'id=1828694245&extrafeat=null&conwithfeat=on&hide-cdd=on'
f2 = '../../data_external/SARS-CoV-2-Washington_MT293201.1.fasta'
```

```python
r2 = urllib.request.urlopen(url2)
fo2 = open(f2, 'wb')
shutil.copyfileobj(r2, fo2)
```

你可能已经在新闻中听说，全球存在多种病毒毒株。让我们更仔细地研究一下这个遗传密码。

**这与武汉样本的遗传密码相同吗？** 对这个新文件重复之前的过程，我们现在创建一个包含华盛顿样本RNA的字符串对象。我们将在下面称其为rna2。

```python
lines = open(f2, 'r').readlines()
rna2 = ''.join([line.strip() for line in lines[1:]])
```

我们应该注意，并非所有数据集都只使用ATGC。存在一种[标准表示法](https://en.wikipedia.org/wiki/FASTA_format)，扩展了这四个字母，例如，N用于表示*任何*核苷酸。因此，首先回答这个问题可能是个好主意：新的rna2中有哪些不同的字符？在python中，如果你使用set数据结构（它会移除重复项），这可以非常简单地完成。

```python
set(rna2)
```

```
{'A', 'C', 'G', 'T'}
```

下一个自然的问题可能是：rna和rna2的长度相同吗？

```python
len(rna2), len(rna)
```

```
(29846, 29903)
```

我们也可以查看前30个和后30个字符，检查它们是否相同，如下所示：

```python
rna2[:30], rna2[-30:]
```

```
('AACCTTTAAACTTTCGATCTCTTGTAGATC', 'TTTAATAGCTTCTTAGGAGAATGACAAAAA')
```

```python
rna[:30], rna[-30:]
```

```
('ATTAAAGGTTTATACCTTCCCAGGTAACAA', 'AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA')
```

显然，rna和rna2是不同的字符串。

### 比较它们的核苷酸频率

```python
freq2 = {b: rna2.count(b)/len(rna2) for b in 'ATGC'}
```

```python
freq2
```

```
{'A': 0.29866648797158746,
 'T': 0.3214166052402332,
 'G': 0.1963077129263553,
 'C': 0.18360919386182403}
```

尽管华盛顿基因组与武汉基因组不完全相同，但它们的核苷酸频率与武汉样本非常接近，此处重现：

```python
freq
```

```
{'A': 0.29943483931378123,
 'T': 0.32083737417650404,
 'G': 0.19606728421897468,
 'C': 0.18366050229074005}
```

**它包含ORF7a吗？**

```python
s in rna2
```

```
True
```

```python
rna2.find(s)
```

```
27364
```

因此，我们在这个病毒中定位到了相同的ORF7a指令，但位置不同。尽管华盛顿样本和武汉样本的遗传密码不同，但它们可以产生相同的蛋白质ORF7a，并且它们的核苷酸频率非常接近。

本活动让你初步了解了生物信息学这一广阔领域，该领域研究的内容包括核苷酸排列模式等。如果你对这个领域感兴趣，应该看看[Biopython](https://biopython.org/)，一个生物信息学python包。

# VII
斐波那契素数

2020年4月9日

斐波那契数出现在许多意想不到的地方，我相信你已经见过它们了。它们是斐波那契数列 $F_n$ 的元素，该数列定义为

$F_0 = 0, \quad F_1 = 1,$
$F_n = F_{n-1} + F_{n-2}, \quad \text{for } n > 1.$

显然，这个递归公式给出了无穷多个斐波那契数。我们也知道存在无穷多个素数：古希腊人在公元前300年就知道了（实际上证明了）这一点！

但是，直到今天，我们仍然不知道*斐波那契数列中是否存在无穷多个素数*。这些数构成了**斐波那契素数**的集合。其（有）穷性是数学中尚未解决的问题之一（[unsolved problems in mathematics](https://en.wikipedia.org/wiki/List_of_unsolved_problems_in_mathematics)）。

在本次活动中，你将计算一些初始的斐波那契素数，同时回顾一些Python特性，例如生成器表达式、`yield`、`next`、`all`、行魔法命令、模块和测试函数。我们将遇到的包包括 `memory_profiler`、`primesieve` 和 `pytest`。

## VII.1 生成器表达式

表示序列是任何编程语言都应该能很好完成的基本任务之一。Python列表当然可以用于此目的。例如，以下列表推导式简洁地给出了序列的元素

$n^i, \quad n = 0, 1, 2, \ldots, N-1$

```
[1] : i=2; N=10

L = [n**i for n in range(1, N)]
```

如果你*将方括号改为圆括号*，那么你得到的就不是列表推导式，而是一个不同的对象，称为*生成器表达式*。

```
[2] : G = (n**i for n in range(1, N))
```

`L` 和 `G` 都是**迭代器**的例子，迭代器是对一系列事物的抽象，它能够根据给定的元素，确定序列的*下一个*元素是什么。由于 `L` 和 `G` 都是迭代器，如果你运行一个循环来打印它们的值，或者在列表推导式中使用它们，通常不会看到结果上的差异。

```
[l for l in L]
```

[1, 4, 9, 16, 25, 36, 49, 64, 81]

```
[g for g in G]
```

[1, 4, 9, 16, 25, 36, 49, 64, 81]

然而，如果你再次运行最后一条语句，会发生什么？

```
[g for g in G]
```

[]

生成器表达式 `G` 和列表 `L` 的区别在于，生成器表达式实际上不会在需要之前计算值。一旦序列的一个元素被计算出来，下一次生成器只能计算序列中的下一个元素。如果在之前使用生成器时已经到达了有限序列的末尾，那么就没有更多的序列元素可以计算了。这就是为什么我们上面得到了空的输出。

## VII.2 生成器函数

正如列表推导式可以看作是循环的缩写，生成器表达式也可以使用 `yield` 语句这样看待。语句

```
G = (n**i for n in range(1, N))
```

是以下带循环函数的缩写，其中 `yield` 出现在你可能期望 `return` 语句的位置。

```
def GG():
    for n in range(1, N):
        yield n**i
```

```
G2 = GG()
print(*G2)  # 看到你得到了与之前相同的值
```

1 4 9 16 25 36 49 64 81

`yield` 语句告诉Python，这个函数不仅仅返回一个值，而是返回一个作为序列元素或迭代器的值。在内部，为了使某个东西在Python中成为迭代器，它必须有一个定义良好的 `__next__()` 方法：即使你在定义 `GG` 时没有显式定义任何名为 `__next__` 的东西，Python看到 `yield` 后会在幕后为你定义一个。

回想一下，你见过另一个名称也以两个下划线开头的方法，即特殊的 `__init__` 方法，它允许你使用类名后跟圆括号来构造一个对象。`__next__` 方法也是一个“特殊”方法，因为它允许你在迭代器上调用 `next` 来获取其下一个值，如下所示：

```
[8]: G2 = GG()

### 使用 next 获取序列的前3个值：

next(G2), next(G2), next(G2)
```

[8]: (1, 4, 9)

```
[9]: print(*G2)   # 打印序列的剩余值
```

16 25 36 49 64 81

如你所见，生成器“记住”了它在上一次迭代中停止的位置。

## VII.3 一次性生成器还是可重用列表？

生成器可能看起来是危险的一次性对象，在某种程度上不如具有所有相同属性的可重用列表。这里有一个例子来检验这种想法：

```
[10]: i = -20
     N = 10**8
```

要计算和
$$\sum_{n=1}^{10^8} \frac{1}{n^{20}}$$
你会使用以下列表推导式吗？

```
sum([n**i for n in range(1, N)])
```

如果你这样做，你需要将创建的列表存储在内存中。如果你安装了 `memory_profiler` 并按照 [JV-H] 先决条件阅读材料中的描述使用它，那么你可以轻松查看内存使用情况。如果你没有1GB的空闲内存，请注意运行此列表推导式（上面提到的，以及下一个单元格中的）可能会使你的计算机崩溃。

```
[11]: %load_ext memory_profiler
```

```
[12]: %memit sum([n**i for n in range(1, N)])
```

peak memory: 3884.82 MiB, increment: 3842.59 MiB

根据官方标准，内存应以二进制兆字节（MiB）为单位报告，这是一个接近10³的2的幂（“mebi”由“mega”和“binary”组成），尽管商业世界继续使用基于10的MB、GB等。上面输出中报告的“增量”（以MiB为单位）是峰值内存与调用 `memit` 之前使用的内存之间的差值：这给出了该语句使用的内存量。

显然，对于如此简单的任务，我们不应该需要这么多内存。生成器表达式提供了一个更好的解决方案。它没有内存问题，因为它不会一次存储序列的所有元素。此外，我们可以决定在序列中的数字低于机器精度时停止迭代，从而更快地得到总和。

```
[13]: G3 = (n**i for n in range(1, N))

s = 0

for g in G3:
    s += g
    if g < 1e-15:
        break

print(s)

1.0000009539620338
```

## VII.4 无限序列

到现在你可能会想，如果我们能处理10⁸个条目的序列，那么为什么我们不能处理一个无限序列呢？是的，Python让你很容易创建一个无限序列结构：

```
[14]: def natural_numbers():
        n = 0
        while True:
            yield n
            n += 1
```

```
[15]: for n in natural_numbers():
        print(n)
        if n >= 5:  break  # 不要进入无限循环！

0
1
2
3
4
5
```

事实上，`itertools` 模块中的 `count` 函数正是这样做的。Python确实假设你足够聪明，可以使用这些而不会让自己陷入无限循环。如果你想保持安全，那么避免使用 `while True`，将其替换为 `while n < max`，其中 `max` 是某个你永远不打算超过的最大数字，一个哨兵值。

## VII.5 斐波那契生成器

为了生成满足以下条件的 $F_n$

$$F_0 = 0, F_1 = 1, \quad \forall n > 1 : F_n = F_{n-1} + F_{n-2},$$

我们使用一个生成器，它在内存中保留序列的两个先前元素，如下所示。

```
[16]: def fibonacci(max):
        f, fnext = 0, 1
        while f < max:
            yield f
            f, fnext = fnext, f + fnext
```

```
[17]: Fn = fibonacci(10000)
      print(*Fn)
```

0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765

请注意，我们在上面的 `fibonacci` 定义中使用了Python的**元组交换惯用法**。要理解它，请注意表达式

`expr3, expr4 = expr1, expr2`

的求值顺序，根据[官方文档](https://docs.python.org/3/reference/expressions.html#evaluation-order)。元组交换惯用法是Python如何在不牺牲优雅性或可读性的情况下实现简洁性的又一个例子。

## VII.6 素数生成器

让我们为无限素数序列创建一个生成器。这个经典例子在 [JV-H] 中有精彩的讨论，我建议你阅读一下（如果你还没有读过的话）。这里有一个标准方法来生成所有小于某个 $N$ 的素数集合 $P$。假设在生成器算法的任何阶段，已经找到了一个包含直到并包括 $q$ 的素数子集 $P = \{2, 3, \dots, q\}$。素数生成器应该通过检查对于大于 $q$ 的数 $n$，$P$ 中的任何元素是否整除 $n$ 来找到下一个素数：如果对于所有 $p \in P$，$n$ 除以 $p$ 的余数都不为零，那么 $n$ 就是下一个素数。

例如，在某个阶段，假设 $P$ 是这样的：

```
[18]: P = [2, 3]
```

那么，下一个数 $n = 4$ 的余数 $4\%p$ 由下式给出

```
[19]: [4 % p for p in P]
```

```
[19]: [0, 1]
```

显然，并非所有余数都非零：

## VII.7 最初的几个斐波那契素数

现在我们可以生成所有小于任意数 N 的素数以及所有小于 N 的斐波那契数。通过简单地取这两个集合的交集，列出小于 N 的斐波那契素数就变得可能了。Python 确实有一个集合数据结构，它附带了一个方便的交集方法，因此代码非常简单：

```python
def fibonacci_primes(N):
    F = set(fibonacci(N))
    P = set(prime_numbers(N))
    print('Intersecting', len(P), 'primes with', len(F), 'fibonaccis.')
    return P.intersection(F)
fibonacci_primes(100000)
```

Intersecting 9592 primes with 25 fibonaccis.

{2, 3, 5, 13, 89, 233, 1597, 28657}

## VII.8 验证

验证是指在几个选定的情况下交叉检查程序是否按预期运行的过程。确保代码正确是开发者的责任。

这部分责任包括设计和添加**测试函数**，以验证代码在已知正确输出的几个情况下产生正确的输出。包含多个文件的复杂代码库通常有一套测试函数。当开发团队成员更改一个文件后，如果测试套件未能通过所有测试，则表明该更改由于在代码其他部分产生了一些未预料到的影响而破坏了代码功能。

你如何知道你的 `fibonacci_primes` 的结果是正确的？我们可以设计检查，例如通过验证我们的素数例程对前几个素数是正确的，再加上对斐波那契数的类似检查。或者，我们可以查找已知的斐波那契素数，看看我们是否正确得到了前几个。这种测试的设计就是验证过程。虽然没有标准方法，但一个常用的原则是*在编码时考虑到所有情况，并使用已知案例进行测试*。

让我们使用在线整数序列百科全书（OEIS），它报告了目前已知的使 $F_n$ 为素数的 *n 值*。它被列为[序列 A001605](https://oeis.org/A001605)。以下是该序列的前 10 个元素：

```python
nFP = [3, 4, 5, 7, 11, 13, 17, 23, 29, 43]
```

基于此，我们可以编写一个*测试函数*。测试函数的名称以 `test` 开头，不接受任何参数。在下面的测试函数中，你会看到一个形式为 `assert Proposition, Error` 的语句，如果 `Proposition` 的计算结果为 `False`（如果为 `True`，则 `assert` 让执行继续到下一行），它将引发一个 `AssertionError` 并打印 `Error`。该测试检查我们最初的斐波那契素数列表是否与上面 `nFP` 所暗示的列表一致。

```python
def test_fibonacci_prime():
        N = 10000
        F = list(fibonacci(N))
        nFP = [3, 4, 5, 7, 11, 13, 17, 23, 29, 43]

        our_list = fibonacci_primes(N)
        known_list = set([F[n] for n in nFP if n < len(F)])

        assert len(known_list.difference(our_list))==0, 'We have a bug!'
        print('Passed test!')
```

```python
test_fibonacci_prime()
```

Intersecting 1229 primes with 20 fibonaccis.
Passed test!

一个促进 Python 代码中自动化测试的 Python 模块是 [pytest 模块](https://docs.pytest.org/)。如果你在一个文件夹（目录）中运行 `pytest`，它将运行在当前目录及其子目录中所有名为 `test_*.py` 或 `*_test.py` 的文件中找到的所有测试函数。请以安装任何其他 Python 包的通常方式安装 `pytest`。

为了说明其用法，让我们构建一个简单的项目结构如下。这也作为你对 Python 中**模块**的介绍。请创建一个文件夹 `fibonacci_primes`，并在该文件夹中创建文件 my_simple_primes.py、fibonacci.py 和 test_fibonacci_primes.py，如下所示：

```
fibonacci_primes          <- 在 ../pyfiles 中创建此文件夹
|-- fibonacci.py          <- 定义函数 fibonacci 和 fibonacci_primes
|-- my_simple_primes.py   <- 将 prime_numbers 函数定义复制到这里
|-- test_fibonacci_primes.py <- 将 test_fibonacci_prime 函数复制到这里
```

单个文件可以被视为 [Python 模块](https://docs.python.org/3/glossary.html#term-module)，你可以像从外部包导入一样从它们导入。由于 fibonacci.py 使用了现在位于不同文件 my_simple_primes.py 中的 prime_numbers，你应该在 fibonacci.py 的顶部添加以下行：

```python
from my_simple_primes import prime_numbers
```

此外，由于 test_fibonacci_primes.py 使用了函数 fibonacci 和 fibonacci_primes，为了使测试函数能够找到这些函数定义，你应该在 test_fibonacci_primes.py 的顶部包含以下行：

```python
from fibonacci import fibonacci, fibonacci_primes
```

现在你有了一个名为 fibonacci_primes 的项目，你可以在其上应用像 pytest 这样的自动化测试程序，如下一个单元格所示。请注意，如果所有测试都通过，测试函数*将静默运行*（不打印任何输出）。

```python
!pytest ../pyfiles/fibonacci_primes
```

```
============================= test session starts =============================
platform darwin -- Python 3.8.0, pytest-5.3.2, py-1.8.0, pluggy-0.13.1
rootdir: /Users/jay/Dropbox/Jay/teaching/2019-20/MTH271/mth271content
collected 1 item

../pyfiles/fibonacci_primes/test_fibonacci_prime.py .                       [100%]

============================== 1 passed in 0.07s ===============================
```

为了看看如果测试失败输出会是什么样子，你可能想在故意创建一个错误后再次运行此测试：例如，在文件 fibonacci.py 中将斐波那契递推的初始化器设置为 2 而不是 1，然后返回运行上面的 pytest 看看会发生什么。

## VII.9 一定有一个现成的模块！

在编写素数生成器时，你是否在脑海中萦绕着那个恼人的问题，那个我们所有人在用 Python 编写基本算法任务时都会遇到的问题？*也许已经有一个现成的模块了？*

是的，确实如此，我们上面实现的几行获取素数的代码实际上构成了一个古老的算法，称为埃拉托斯特尼筛法，它在许多地方都有实现。一个例子是一个名为 [primesieve](https://github.com/kimwalisch/primesieve-python) 的 C 库的 Python 绑定。（根据你的系统，你可能需要安装 python-primesieve 和 primesieve。）安装后，以下两行代码将给你相同的素数列表。

```python
from primesieve import primes    # 在安装 primesieve 后执行
list(primes(70))
```

```
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67]
```

这个包比我们上面使用 Python 循环的简单代码快很多倍，你可以使用另一个 %magic 来验证。（回想一下，iPython/Jupyter 工具如 %timeit 和 %memit 被称为行魔法。你可以在你的 [JV-H] 中阅读更多关于行魔法和单元格魔法的内容。）

```python
%timeit primes(1000)
```

3.15 µs ± 53.4 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)

```python
%timeit list(prime_numbers(1000))
```

1.2 ms ± 37 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

## VII.10 素数中的斐波那契数（反之亦然）？

寻找越来越大的素数有点像寻找稀有的比特币。确实，分解两个大素数乘积的困难是几种加密技术的基础。全世界都在努力寻找越来越多的素数。例如，GIMPS（大互联网梅森素数搜索）发现了目前（截至 2018 年 12 月 7 日）已知的最大素数 $2^{82,589,933} - 1$，它有 24,862,048 位数字（使用佛罗里达州奥卡拉的一台计算机，其所有者决定下载免费的 GIMPS 软件来对其计算机进行压力测试）。

我们简单的函数 `fibonacci_primes` 并非设计用于超过有限的最大值 N，因此当然，它无法为回答斐波那契素数集合有限性的未解问题做出贡献。要编写一个寻找越来越大的斐波那契素数的代码，可以考虑两种选择：

1. 在斐波那契数集合中寻找素数。

或者

2. 在素数集合中寻找斐波那契数。

我们上面看到的几个斐波那契数看起来相当稀疏，所以选项 1 可能看起来不错，但这需要我们测试一个数是否是素数，正如我们所看到的，随着数字变大，这需要相当大的努力。

选项 2 可以作为一个好的策略，特别是当越来越多的素数被发现时，前提是我们知道如何测试一个数是否在斐波那契序列中。使用一些完全初等的数学（并且不需要使用你尚未学习的任何花哨定理），你可以证明以下内容。（请注意，证明这一点不是 5 分钟的练习；如果你能在 5 分钟内完成，我很想听听！）

### 定理 1。
一个数 $F$ 是斐波那契数，当且仅当 $5F^2 + 4$ 或 $5F^2 - 4$ 是一个完全平方数。

让我们最后通过使用 `math.sqrt` 来实现这个检查一个数是否为完全平方数的函数，并结合 `primesieve` 来寻找一个斐波那契素数。

```python
import primesieve, math

def is_square(n):
    s = int(math.sqrt(n))
    return s*s == n

it = primesieve.Iterator()
it.skipto(2**28-1)
p = it.next_prime()

while p < 2**30-1:
    if is_square(5*p*p+4) or is_square(5*p*p-4):
        print('¡¡ Got one !! ', p, 'is a Fibonacci prime!')
    p = it.next_prime()
```

¡¡ Got one !!  433494437 is a Fibonacci prime!

请随意尝试增加上面的 $2^{30}$ 限制。但现在也许是时候稍微调整一下你的期望了。几十年前，$2^{31} - 1$ 是大多数计算机上能表示的最大整数。既然 64 位计算已经普及，我们可以达到 $2^{63} - 1$（使用无符号整数还能再多一点）。要超越这个范围，我们不仅需要快得多的程序，还需要专门的软件来表示更大的整数并进行算术运算。

# VIII
Numpy 快速入门

2020年4月14日

Numpy 数组比列表更高效，因为 numpy 数组的所有元素都是相同的预定义类型。Numpy 还提供了高效的 ufuncs（通用函数），这些是向量化函数，其循环在 C 语言中预编译，用于遍历数组元素。Numpy 还表现出一些数学家可能认为麻烦的语法特性，但知道如何使用 numpy 对于 python 中几乎所有的科学计算都至关重要。要熟练使用 numpy 需要一些练习，而练习正是我们在这次活动中追求的目标。本次练习以一系列问题的形式组织。在你自己学习完本讲座关于 numpy 的先决条件后，你将能够理解这些问题（及其答案）。

```python
import numpy as np
import math
```

## VIII.0.1 列表和 numpy 数组有区别吗？

```python
A = [0.1, 1.3, 0.4, 0.5]    # list
a = np.array(A)              # numpy array

type(a), type(A)
```

```
(numpy.ndarray, list)
```

以下是如何找出 numpy 数组元素的通用数据类型（对于列表没有类似的属性，因为列表元素可以是不同类型）。

```python
a.dtype    # a 的通用元素类型（A.dtype 未定义！）
```

```
dtype('float64')
```

## VIII.0.2 2*a 和 2*A 有什么区别？

```python
2*a
```

```
array([0.2, 2.6, 0.8, 1. ])
```

```python
2*A
```

```
[0.1, 1.3, 0.4, 0.5, 0.1, 1.3, 0.4, 0.5]
```

### VIII.0.3 如何最好地计算许多 $x$ 的 $\sin(x)e^{-x}$？

这是一个选项：

`[sin(x[i]) * exp(-x[i]) for i in range(n)]`

这是另一个：

`np.sin(x) * np.exp(-x)`

哪个更好？

```python
n = 100000
x = np.linspace(0, 2*np.pi, n)
```

```python
### list comprehension
%timeit y = [math.sin(x[i]) * math.exp(-x[i]) for i in range(n)]

### use numpy ufuncs
%timeit y = np.sin(x) * np.exp(-x)
```

```
64.7 ms ± 246 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
1.79 ms ± 202 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

函数 `np.sin` 和 `np.exp` 是 numpy 通用函数（ufuncs）的例子，它们直接作用于数组。`np.sin` 是一元 ufunc，而像 `np.add` 这样的二元 ufunc 有很多：当你写 `x+y` 时，你实际上是在调用二元 ufunc `np.add(x, y)`。Ufuncs 是*向量化*函数。

## VIII.1 什么是向量化？

向量化根据上下文指以下一项或两项：

1.  一个便捷特性：一次性对集合的所有元素应用一个操作。
2.  一个性能特性：使用硬件指令集对多个数据执行单条指令（SIMD）。

像 `np.sin` 这样的 numpy ufunc 在上述两种意义上都是向量化的：(1) 你可以直接将其应用于数组，从而避免 python 循环（不像 `math.sin` 只能应用于单个值），(2) numpy 的 C 语言实现的 `np.sin` 使用了一些 SIMD 指令集，当在支持这些指令的硬件上运行时，可以自动获得加速。如果后者听起来仍然神秘，这里有一些你可能不需要的额外解释：如今大多数芯片都带有 SIMD 指令，可以一次处理 4 个数字（float64）（更高级的芯片可以处理更多），因此，如果你利用该指令，遍历 N 个浮点数的数组可以在 N/4 次迭代内完成。

为了考察便捷特性和性能特性的区别，请考虑以下函数，它被设计为只应用于一个数字：

```python
def f(v): # apply f to one scalar value v
    return math.sin(v) * math.exp(-v)
```

为了获得 (1) 便捷特性，除了使用 ufuncs 外，至少还有两个选项：

a) 使用 map

一个作用于标量值的函数 f 可以使用函数式编程工具 map(f, x) 转换为作用于值向量的函数，该工具返回一个迭代器，将 f 应用于 x 的每个元素。

```python
vectorizedf = map(f, x) # apply same f to a vector of values x
```

b) 使用 numpy 的 vectorize

```python
F = np.vectorize(f) # F can be applied to a array x
```

选项 (a) 和 (b) 都提供了便捷特性 (1)，让你避免 python 循环，并允许你编写简洁明了的代码。

然而，选项 (a) 和 (b) 都无法给你 numpy ufuncs 的全部性能。

```python
### use map
%timeit y = list(map(f, x))

### use numpy's vectorize
%timeit y = F(x)

### use numpy's ufunc
%timeit y = np.sin(x) * np.exp(-x)
```

```
48.2 ms ± 2 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)
36 ms ± 312 µs per loop (mean ± std. dev. of 7 runs, 10 loops each)
1.63 ms ± 9.14 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)
```

### VIII.1.1 range 和 np.arange 一样高效吗？

```python
%timeit for x in range(1000000): x**3
%timeit for x in np.arange(1000000): x**3
```

```
356 ms ± 3.24 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
333 ms ± 14.6 ms per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

曾经有一段时间（在 Python 2 中），range 效率不高，但那些日子已经过去了。

### VIII.1.2 你真的理解索引和切片了吗？

- 数组 a 的切片 a[b:e:s] 指的是从起始索引 b（包含）到结束索引 e（不包含）的元素数组，步长为 s。
- 在切片规范中，可以省略默认值 b=0、e=len(a) 和 s=1。
- 负索引从数组末尾开始计数：a[-1] 是 a 的最后一个元素，a[-k] = a[len(a)-k]。
- 正索引照常从开头开始计数。

```python
a = np.random.randint(0,9,5)
a
```

```
array([2, 0, 5, 7, 3])
```

如果你理解了这些，那么你应该能够说出以下每个语句的预期结果。

```python
a[:]
a[-1]
a[len(a)-1]
a[-3:]
a[-4:-1:2]
slice = range(-4,-1,2)
a[-4:-1:2], a[slice]
```

验证你的答案：

```python
a[:]
```

```
array([2, 0, 5, 7, 3])
```

```python
a[-3:]
```

```
array([5, 7, 3])
```

```python
a[-1], a[len(a)-1]
```

```
(3, 3)
```

```python
a[-4:-1:2]
```

```
array([0, 7])
```

```python
slice = range(-4,-1,2)  # Think of b:e:s specification as a range.
a[-4:-1:2], a[slice]      # In older versions, a[slice] may not work
                          # but will work with slice=arange(-4,-1,2).
```

```
(array([0, 7]), array([0, 7]))
```

### VIII.1.3 你真的知道 = 是做什么的吗？

```python
a = np.array([1,2,3])
b = np.array([3,4,5,6])
```

通过 = 将 a 赋值给 b 后，当你改变 a 的一个元素时会发生什么？

```python
a = b
a[0] = 1
a
```

```
array([1, 4, 5, 6])
```

我们当然预期 a 中的 3 会变成 1。你也预期了以下情况吗？

```python
b
```

```
array([1, 4, 5, 6])
```

如果这让你惊讶，请密切关注下一个问题。

### VIII.1.4 python 变量到底是什么？

在大多数语言中，每个变量都有自己的内存地址。例如，考虑这段简单的 C++ 代码（如果你不懂 C++，可以忽略它）。

```cpp
#include <vector>
std::vector<int> a{1,2,3}, b{3,4,5,6};
// Objects a and b each have their own memory addresses.
// Assignment a=b copies contents of b's memory into a.
a = b;
// a's memory address has not changed, but its contents have.
```

如果你用 C 或 C++ 编程过，你可能已经习惯了变量与其内存位置永久关联。

相比之下，python 变量只是名字。在 python 中，像 a 和 b 这样的变量是名字，它们不与固定的内存地址关联。名字可以绑定到内存中的一个对象，之后再绑定到另一个对象。多个名字可以绑定到同一个对象（在其他语言中有时称为别名）。这样做的结果是，在 python 中，赋值“=”改变的是名字，而不一定复制内存内容。

```python
a = np.array([1,2,3])    # This is Object1 and "a" is a name for it.
b = np.array([3,4,5,6])    # This is Object2 and "b" is a name for it.
```

我们可以使用 python 的 id 函数来仔细检查这些对象是否占据不同的内存位置。

```python
id(a), id(b)
```

## VIII.1.5 如果我确实想复制数据怎么办？

```python
a = np.array([1,2,3])    # 对象1
b = np.array([3,4,5,6])  # 对象2
a = b.copy()              # 复制对象2，并将a绑定到副本上
a[0] = 2                  # 只有被复制的（新的）对象被修改
```

```python
a, b
```

(array([2, 4, 5, 6]), array([3, 4, 5, 6]))

## VIII.1.6 numpy有矩阵吗？

当然，numpy的核心就是向量和矩阵（甚至更高阶的张量）。二维数据，或表格数据，或如下形式的矩阵数据

![](img/05657437dd5f364bae70a1ac707c2a6f_62_0.png)

可以在python中表示——既可以表示为列表的列表，也可以表示为numpy数组。

numpy数组比列表的列表更高效，并且为一些矩阵运算提供了构造。（注意，你可能会在一些旧代码中发现一个与数组类不同的`numpy.matrix`类，但请注意它已被弃用。由于在python代码中混合使用矩阵和数组对象会产生问题，本课程将不使用这个已弃用的矩阵类。你不应在提交的工作中使用它。）

```python
Amat = [[1,2],
         [3,4]]
Amat
```

[[1, 2], [3, 4]]

```python
amat = np.array(Amat)
amat
```

```
array([[1, 2],
       [3, 4]])
```

```python
type(A), type(a)
```

```
(list, numpy.ndarray)
```

请注意，二维和一维numpy数组属于同一类型，称为numpy.ndarray。

## VIII.1.7 乘以列表还是矩阵？

对于上面创建的对象`Amat`（列表的列表）和`amat`（numpy数组），`2*Amat`和`2*amat`有什么区别？

```python
2*Amat
```

```
[[1, 2], [3, 4], [1, 2], [3, 4]]
```

```python
2*amat
```

```
array([[2, 4],
       [6, 8]])
```

## VIII.1.8 如何进行矩阵乘法？

```python
amat
```

```
array([[1, 2],
       [3, 4]])
```

```python
amat * amat
```

```
array([[ 1,  4],
       [ 9, 16]])
```

看看输出：*这真的是矩阵乘法吗？！* 这是让数学家第一次看到numpy时抓狂的一件事。数学家希望乘法运算符`*`在应用于numpy数组时表示矩阵乘法。不幸的是，python默认的`*`执行的是**逐元素乘法**，而不是矩阵乘法。自从几十年前numpy首次提出以来，为了解决这个尴尬问题，已经进行了许多争论。

终于，几年前传来了一些好消息。从Python 3.5开始，`@`符号被专门用于表示矩阵乘法运算符。你可以在[PEP 465](https://www.python.org/dev/peps/pep-0465/)中阅读更多相关信息。

```python
import sys
print(sys.version)  # 在尝试@之前，请检查你的版本是否 >= 3.5
```

3.8.0 (v3.8.0:fa919fdf25, Oct 14 2019, 10:23:27)
[Clang 6.0 (clang-600.0.57)]

```python
amat @ amat
```

array([[ 7, 10],
       [15, 22]])

当然，在`@`出现之前，我们中的许多人就需要矩阵乘法了，所以你一定猜到了，还有另一种进行矩阵乘法的方法：

```python
np.dot(amat, amat)  # dot(A,B) = 矩阵A乘以矩阵B
```

array([[ 7, 10],
       [15, 22]])

```python
amat.dot(amat)
```

array([[ 7, 10],
       [15, 22]])

我想你会同意我的看法，这不如`@`简洁。

你应该知道，这种尴尬在矩阵幂运算中依然存在。如果你认为`amat ** 2`应该给你一个等于`amat`与自身乘积的矩阵幂，那就再想想吧。

```python
amat**2  # 不等于矩阵幂！！
```

array([[ 1,  4],
       [ 9, 16]])

Numpy提供了一个`matrix_power`例程来计算矩阵$M$的$n$次幂$M^n$（其中$n$为整数）。

```python
np.linalg.matrix_power(amat, 2)
```

array([[ 7, 10],
       [15, 22]])

它完成了任务，但失去了优雅。

## VIII.1.9 如何切片二维数组？

二维数组的切片与一维数组的切片类似。如果`rslice`和`cslice`是我们用于一维数组的一维切片（或范围），那么当应用于二维数组`A`时，

```python
A[rslice, cslice]
```

结果是`A`的一个子矩阵，使用`rslice`中的行索引和`cslice`中的列索引。

```python
A = np.array([[7, 8, 5, 1], [2, 5, 5, 2], [9, 6, 8, 9]])
A
```

```
array([[7, 8, 5, 1],
       [2, 5, 5, 2],
       [9, 6, 8, 9]])
```

```python
A[1, :], A[:, 2]
```

```
(array([2, 5, 5, 2]), array([5, 5, 8]))
```

```python
A[:3:2, :3]
```

```
array([[7, 8, 5],
       [9, 6, 8]])
```

## VIII.1.10 二维数组是如何存储的？

与其他编程工具一样，numpy在内部将二维数组数据存储为一维数组，以获得连续的内存块便于存储。对于二维数组，Fortran和Matlab使用列主序，而C使用行主序。例如，二维数组

```
[[7, 8, 5, 1],
 [2, 5, 5, 2],
 [9, 6, 8, 9]]
```

在*行主序*中看起来像

```
7, 8, 5, 1, 2, 5, 5, 2, 9, 6, 8, 9
```

而在*列主序*中，它看起来如下。

```
7, 2, 9, 8, 5, 6, 5, 5, 8, 1, 2, 9
```

Numpy默认以行主序（像C一样）存储数组。这种思想体现在一些numpy的方法中：例如，当你要求numpy重塑或展平一个数组时，结果就像它是以行主序存储的那样。

```python
M = np.array([[7, 8, 5, 1], [2, 5, 5, 2], [9, 6, 8, 9]])
M
```

```
array([[7, 8, 5, 1],
       [2, 5, 5, 2],
       [9, 6, 8, 9]])
```

```python
M.reshape(2, 6)    # 只是同一数据的不同视图
```

```
array([[7, 8, 5, 1, 2, 5],
       [5, 2, 9, 6, 8, 9]])
```

```python
M.ravel() # M的一维数据，行主序
```

```
array([7, 8, 5, 1, 2, 5, 5, 2, 9, 6, 8, 9])
```

但实际情况更复杂，因为numpy允许用户*覆盖默认的存储*顺序。你可以决定像C或像Fortran那样存储一个数组。以下是将同一个数组以Fortran的列主序存储的方法。

```python
A = np.array(M, order='F')
A
```

```
array([[7, 8, 5, 1],
       [2, 5, 5, 2],
       [9, 6, 8, 9]])
```

显然，这是同一个矩阵。数据在内部如何存储大多无关紧要（除了某些性能优化）。即使用户选择以不同的顺序存储数组，（大多数）numpy方法的行为也不会改变。如果你确实需要查看矩阵的内部顺序，可以通过调用`ravel`方法并指定关键字参数`order='A'`来实现。

```python
A.ravel(order='A') # A的内部顺序是Fortran风格
```

```
array([7, 2, 9, 8, 5, 6, 5, 5, 8, 1, 2, 9])
```

```python
M.ravel(order='A') # M的内部顺序是默认的C风格
```

```
array([7, 8, 5, 1, 2, 5, 5, 2, 9, 6, 8, 9])
```

## VIII.1.11 我可以用布尔值作为索引吗？

如果给numpy数组的索引是布尔值（而不是整数），那么将根据True索引选择行或列。这称为**掩码**。它与向量化条件结合使用非常有用。

```python
N = np.arange(25).reshape(5,5)
N
```

```
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14],
       [15, 16, 17, 18, 19],
       [20, 21, 22, 23, 24]])
```

你将如何分离出N中值在7和18之间的元素？

```python
mask = (N>7) & (N<18)
mask
```

```
array([[False, False, False, False, False],
       [False, False, False,  True,  True],
       [ True,  True,  True,  True,  True],
       [ True,  True,  True, False, False],
       [False, False, False, False, False]])
```

这些是我们需要的元素：

```python
N[mask]
```

```
array([ 8,  9, 10, 11, 12, 13, 14, 15, 16, 17])
```

而这些是它们的位置：

```python
i, j = np.where(mask) # 返回mask[i,j]为True的i和j索引。
i, j                 # mask的第一个True值在i[0],j[0]，
                     # 第二个True值在i[1],j[1]，依此类推。
```

```
(array([1, 1, 2, 2, 2, 2, 2, 3, 3, 3]), array([3, 4, 0, 1, 2, 3, 4, 0, 1,
       2]))
```

## VIII.1.12 如何表示高阶张量？

Numpy可以处理多维数组，而不仅仅是一维或二维数组。对于一个n维数组，numpy数组的形状是一个包含n个整数的元组，给出每个维度的大小。

```python
data = np.random.randint(low=0, high=10, size=30) # 一维数组
```

```python
T2 = np.reshape(data, (6, 5)) # 二维数组
T2
```

```
array([[3, 7, 2, 4, 2],
       [2, 6, 1, 1, 7],
       [0, 0, 5, 5, 9],
       [9, 1, 8, 7, 1],
       [2, 8, 8, 1, 3],
       [1, 6, 5, 3, 8]])
```

```python
T3 = np.reshape(data, (2, 3, 5)) # 三维数组
T3
```

```
array([[[3, 7, 2, 4, 2],
        [2, 6, 1, 1, 7],
        [0, 0, 5, 5, 9]],
```

## VIII.1.13 你想对不同形状的矩阵进行加法运算吗？

在数学中，对不同形状的矩阵进行加法是非法操作。但我们想要这样做并不奇怪：例如，将数字10视为一个1x1矩阵，并考虑任意其他大小的矩阵A，如果能说10 + A来将10加到A的所有元素上，岂不是很好？如果还能使用+将一个向量加到具有多列的矩阵的所有列上，岂不也很好？所有这些以及更多功能，在numpy中通过**广播**规则得以实现，它扩展了向量化操作的可能性。关于广播的一个非常清晰的解释可以在[JV-H]中找到。

要查看你是否可以对不同形状的数组进行加法（或应用另一个二元通用函数），请遵循以下算法，该算法使用了我们刚刚看到的ndim和shape属性。

步骤1. 如果两个数组的ndim不同，则通过在左侧添加1来修改ndim较低的那个数组的形状，直到ndim相等。

步骤2. 如果两个数组的shape[i]（在步骤1可能修改后）不相等，并且其中一个等于1，则将后者增加以匹配另一个的shape[i]。

如果修改后的数组形状仍然不相等，则广播失败，你无法将它们相加。在步骤1中，当我们通过在形状前添加1来增加ndim时，我们并没有真正改变数组：我们只是想象它多了一个维度。在步骤2中，当我们把shape[i]从1增加到更大的值时，我们是在想象数组元素沿着第i个维度重复（而没有实际执行复制元素的操作）。这里有几个例子来说明这些规则。

示例1：

```
a + b = [1, 8, 3] + [1]
[0, 6, 5]       [8]       <= 无需步骤1修改
a.ndim=2        b.ndim=2
a.shape=(2, 3)  b.shape=(2, 1)  <= 应用步骤2使形状相等

步骤2：  a.shape=(2, 3)  b.shape=(2, 3)

a + b = [1, 8, 3]  +  [1, 1, 1]  =  [ 2,  9,  4]
        [0, 6, 5]     [8, 8, 8]     [ 8, 14, 13]
```

示例2：

```
a + b = [1, 8, 3]  +  [1]
        [0, 6, 5]
        a.ndim=2        b.ndim=0       <= 应用步骤1使ndim相等
        a.shape=(2, 3)  b.shape=()     (在左侧添加1直到ndim相等)

步骤1：  a.shape=(2, 3)  b.shape=(1, 1)  <= 接下来应用步骤2使形状相等

步骤2：  a.shape=(2, 3)  b.shape=(2, 3)

a + b = [1, 8, 3]  +  [1, 1, 1]  =  [ 2,  9,  4]
        [0, 6, 5]     [1, 1, 1]     [ 1,  7,  5]
```

示例3：

```
a + b = [1, 8, 3]  +  [1, 3]
        [0, 6, 5]
        a.ndim=2        b.ndim=1       <= 应用步骤1使ndim相等
        a.shape=(2, 3)  b.shape=(2, )

步骤1：  a.shape=(2, 3)  b.shape=(1, 2)  <= 接下来应用步骤2使形状相等

步骤2：  a.shape=(2, 3)  b.shape=(2, 2)  <= 仍然不相等：广播失败
```

作为进一步巩固概念的简单练习，请遵循上述过程，看看你是否能解释广播规则是否适用于以下情况（其中T2和T3如前所述）。

- T2 + T3
- T3 + 1
- T2[:3, :] + T3

# IX
## 传染病的SEIR模型

2020年4月22日

最近关于COVID-19的新闻让我们关注到世界上许多早期大流行的故事。一个经典案例是1968-1969年侵袭纽约市的一种流感，当时被称为香港流感。以下数据（来自[DM]）显示了那个冬天纽约市因该流感导致的死亡人数。

```
import matplotlib.pyplot as plt
%matplotlib inline
import seaborn; seaborn.set();
plt.bar(range(1,14), [14,28,50,66,156,190,156,108,68,77,33,65,24])
plt.xlabel('Week'); plt.ylabel('Excess deaths');
plt.xticks(range(1,14)); plt.title('1968-69 Influenza in New York City');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_70_0.png)

注意从第1周到第13周的数据大致符合钟形曲线。你到现在无疑已经多次听说，我们都必须尽自己的一份力来*拉平曲线*。这种在许多疾病进程中被识别出的钟形曲线，就是我们想要拉平的曲线。一些**数学模型**，例如[DM]中讨论的著名的“SIR模型”，会产生这样的钟形曲线。那么，拉平曲线可以解释为将相关模型参数调整到产生平缓钟形曲线的范围内。

数学模型通常被用作预测工具。然而，我们应该警惕，模型只近似现实的少数特征，并且只有在提供现实的参数值（这些值通常缺失）时才有效。然而，正如俗话所说，“所有模型都是错误的，但有些是有用的。”即使一个模型远离“真相”、“全部真相”，它也能通过揭示各种假设的结果来帮助我们理解被建模的过程。因此，数学模型是计算思维的关键工具。

在这个活动中，我们将研究一个称为*传染病进展的SEIR模型*的数学模型。在过去的几周里，许多研究人员一直在疯狂地将新兴的COVID-19数据拟合到SEIR模型的变体中。许多贡献可以在[世界卫生组织（WHO）公报](https://www.who.int/bulletin)上查看，该公报现在维护着一个专门的[COVID-19开放档案](https://www.who.int/emergencies/diseases/novel-coronavirus-2019/covid-19-open-research-resource-portal)。

从SIR或SEIR模型等模型中出现的一个数字，称为$R_0$，或*基本再生数*，经常出现在科普中。它甚至在2011年的一部名为[《传染病》](https://www.imdb.com/title/tt1598778/)的电影中得到了解释，由于其近乎预言性的情节，该电影现在人气大增。*$R_0$的流行病学定义*是，一个感染者引入完全由易感个体组成的人群中所产生的继发病例的平均数量。从这个定义可以推测，如果$R_0 > 1$，那么就会发生疫情爆发。我们将看到这个数字也自然地从数学模型中产生。一篇相当[可读的关于$R_0$的综述](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3890445/)（写于COVID-19大流行之前）给出了20世纪60年代加纳麻疹爆发的$R_0$为14.5。根据目前所有数据，COVID-19的$R_0$似乎在2到3之间。

## IX.1 SEIR模型的构建

SEIR模型将人群分为四类，称为“S”、“E”、“I”和“R”。

- “S”类由对正在建模的疾病易感的个体组成。
- “E”类由暴露于疾病的个体组成。疾病（如COVID-19）通常有潜伏期或潜伏期，这一类别适应了这一点。（SIR模型没有这个类别。）
- “I”类由感染疾病并能够感染他人的个体组成。
- “R”类由可以从系统中移除的个体组成，例如，因为他们获得了对疾病的免疫力，或者因为他们已经死于该疾病。

![](img/05657437dd5f364bae70a1ac707c2a6f_71_0.png)

然后，模型假设了每个类别中的人口如何移动到其他类别的规则。让我们考虑以下简单的规则集。

- 假设个体以*暴露率* $\lambda$ 从S移动到E，即类别$S$中的人口相对于时间$t$以速率 $\lambda \times S$ *减少*，而E中的人口相应地以相同速率*增加*：

$$\frac{dS}{dt} = -\lambda S + \cdots$$
$$\frac{dE}{dt} = +\lambda S + \cdots$$

其中“$\cdots$”提醒我们可能存在其他未建模的因素。在本讨论中，每个类别（S、E等）中的个体*数量*用相同字母的斜体表示（$S$、$E$等）。

-   暴露率 $\lambda$ 应随感染者数量 $I$ 增长。一个标准假设是 $\lambda$ 是**传播率**（或*接触率*）$\beta$ 与接触发生后感染概率的乘积，在*总人口为 $N$ 个体*的情况下，该概率为 $I/N$，即

$$\lambda = \frac{\beta I}{N}.$$

-   **发病率** $\sigma$ 是暴露宿主变为感染者的速率，即

$$\frac{dE}{dt} = +\lambda S - \sigma E + \cdots$$
$$\frac{dI}{dt} = \quad +\sigma E + \cdots$$

-   **恢复率** $\gamma$ 是感染者移至 R 类别的速率：

$$\frac{dI}{dt} = +\sigma E - \gamma I + \cdots$$
$$\frac{dR}{dt} = \quad +\gamma I + \cdots$$

收集上述推导的方程（并省略未知/未建模的“$\cdots$”），我们得到以下基本 SEIR 模型系统：

$$\frac{dS}{dt} = -\frac{\beta I}{N}S,$$
$$\frac{dE}{dt} = \frac{\beta I}{N}S - \sigma E,$$
$$\frac{dI}{dt} = \sigma E - \gamma I$$
$$\frac{dR}{dt} = \gamma I$$

模型中的三个关键参数是 $\beta$、$\sigma$ 和 $\gamma$。

请注意，我们保留了几个*未建模*的特征：暴露个体“E”可能对 $\lambda$ 有贡献以传播感染；一些暴露个体“E”可能直接移至“R”类别；一些感染者“I”可能未获得完全免疫力，因此可能移回易感类别“S”。尽管存在这些局限性，即使这个基本的 SEIR 模型也能为疾病演变提供一些有用的见解。

## IX.2 初始值问题

像上面这样的常微分方程（ODE）系统，加上一些初始条件（模型变量在*初始*起始时间，例如 $t = 0$ 时的值），构成一个*初始值问题*，或 **IVP**。IVP 在随时间演化的系统建模中无处不在。它们封装了系统的未来状态如何由当前状态（初始数据）加上某些量如何演化的规则（ODE）决定。

在讨论用于数值求解 IVP 的 Python 模块之前，让我们进行简化。系统中的总人口 $N$（所有类别个体的总和）可能是一个巨大的数字。与其处理如此大的数字，不如将每个方程的两边除以 $N$，转而处理比例

$$s = \frac{S}{N}, \quad e = \frac{E}{N}, \quad i = \frac{I}{N}, \quad r = \frac{R}{N}.$$

待求解的未知函数 $s(t), e(t), i(t)$ 和 $r(t)$ 的等效 ODE 系统现在变为

$$\begin{aligned}
\frac{ds}{dt} &= -\beta i s, \\
\frac{de}{dt} &= \beta i s - \sigma e, \\
\frac{di}{dt} &= \sigma e - \gamma i \\
\frac{dr}{dt} &= \gamma i.
\end{aligned}$$

当补充一些初始条件时，例如

$$s(0) = 0.99, \quad e(0) = 0.01, \quad i(0) = 0, \quad r(0) = 0,$$

我们就完成了待求解 IVP 的公式化。请注意，上述初始条件对应于只有 1% 人口暴露的起始场景。

## IX.3 使用 scipy 模块求解 IVP

```python
from scipy.integrate import solve_ivp
import numpy as np
```

Scipy 的 integrate 模块提供了一个 `solve_ivp` 工具，用于求解像上面这样的 IVP。该工具假设你有一个形式如下的 IVP

$$\begin{aligned}
\frac{d\vec{Y}}{dt} &= \vec{f}(t, \vec{Y}), \quad t_0 \le t \le t_1, \\
\vec{Y}(t_0) &= \vec{Y}_0, \quad t = t_0,
\end{aligned}$$

其中你知道函数 $\vec{f} : [t_0, t_1] \times \mathbb{R}^n \rightarrow \mathbb{R}^n$ 和初始数据 $\vec{Y}_0$。然后，它可以使用数值 ODE 求解器（如果你学习数值分析课程可能会了解到）来计算解 $\vec{Y}(t)$ 在区间 $[t_0, t_1]$ 内的近似值。在单元格中输入 help(solve_ivp) 以获取有关如何使用此函数的更多信息。

让我们将其应用于 SEIR 模型。为了适应 solve_ivp 所需的设置，我们设

$$\vec{Y} = \begin{bmatrix} s & e & i & r \end{bmatrix}$$

和

$$\vec{f}(t, \vec{Y}) = \begin{bmatrix} -\beta i s, & \beta i s - \sigma e, & \sigma e - \gamma i & \gamma i \end{bmatrix}.$$

我们必须将这个 $\vec{f}$ 作为函数参数传递给 solve_ivp。让我们首先定义这个 $\vec{f}$，在下面的代码中称为 seir_f，同时记住我们还需要提供一些 $\beta, \sigma$ 和 $\gamma$ 的值才能求解它。我们将这些值作为额外参数传递给 seir_f。

```python
def seir_f(t, y, beta, sigma, gamma):
    s, e, i, r = y
    return np.array([-beta * i * s,
                     -sigma * e + beta * i * s,
                     -gamma * i + sigma * e,
                     gamma * i])
```

```python
### 尝试一些参数值
beta = 1
sigma = 1
gamma = 0.1
```

遵循 help(solve_ivp) 的文档，我们现在通过调用 solve_ivp 来求解，如下所示。

```python
sol = solve_ivp(seir_f, [0, 60], [0.99, 0.01, 0, 0],
               rtol=1e-6, args=(beta, sigma, gamma))
```

检查结果解对象 sol，你会注意到它有一个 numpy 数组作为其数据成员 sol.y，其中包含在另一个数据成员 sol.t 中的 t 值处计算的解 $\vec{Y}(t)$ 的值。我们可以轻松地将这些数组发送到 matplotlib 模块以获得解的绘图。

```python
fig = plt.figure(); ax = fig.gca()
curves = ax.plot(sol.t, sol.y.T)
ax.legend(curves, ['S', 'E', 'I', 'R']);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_75_0.png)

如你所见，即使只有 1% 的暴露人口，感染人数也会迅速上升。然而，随着时间的推移，它们开始下降，形成钟形曲线，类似于之前提到的纽约市数据。

## IX.4 参数研究

拥有一个计算和绘制 $E$ 和 $I$ 的函数使得研究解相对于三个参数的变化变得容易。让我们通过组合前面的步骤来创建这样一个函数。

```python
def plot_ei(beta=1, sigma=1, gamma=0.1, s0=0.99,
          e0=0.01, i0=0, r0=0, t1=60):
    # 应用 ODE 求解器
    sol = solve_ivp(seir_f, [0, t1], [s0, e0, i0, r0], rtol=1e-7,
                    args=(beta, sigma, gamma))
    # 绘制 I 和 E 分量
    fig = plt.figure(); ax = fig.gca()
    ax.plot(sol.t, sol.y[1, :].T, color='brown',
            linestyle='dashed', label='Exposed')
    ax.plot(sol.t, sol.y[2, :].T, color='red', label='Infected')
    ax.legend()
    return ax
```

```python
plot_ei();   # 使用上述默认参数的基线
```

![](img/05657437dd5f364bae70a1ac707c2a6f_76_0.png)

```python
plot_ei(beta=0.5);    # 如果 beta 减小会发生什么？
```

![](img/05657437dd5f364bae70a1ac707c2a6f_76_1.png)

```python
plot_ei(gamma=0.5);   # 如果 gamma 增加会发生什么？
```

![](img/05657437dd5f364bae70a1ac707c2a6f_76_2.png)

```python
plot_ei(sigma=0.1);   # sigma 的影响是什么？
```

![](img/05657437dd5f364bae70a1ac707c2a6f_77_0.png)

## IX.5 平衡点

在研究像 SEIR 模型这样的动力系统演化时，平衡点起着重要作用。*平衡状态*是向量 $\vec{Y}$（即 $s, e, i$ 和 $r$ 的值）的一个值，使得变化率 $d\vec{Y}/dt = 0$，也就是说，如果系统恰好进入精确平衡，那么它将不再变化。

对于我们的 SEIR 系统，平衡状态 $s, e, i, r$ 满足

$$\begin{bmatrix} 0 & 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} -\beta i s, & \beta i s - \sigma e, & \sigma e - \gamma i & \gamma i \end{bmatrix}.$$

你应该能够得出结论（练习！）该系统的唯一解形式为

$$s \equiv \text{常数}, \quad e = i = 0, \quad r \equiv \text{常数}.$$

换句话说，由于 $e = i = 0$，我们模型的所有平衡点都是**无病平衡点**。这与我们之前从模拟中观察到的结果一致。在 $i$ 和 $e$ 根据钟形曲线增加和减少的过渡阶段之后，系统稳定为上述形式的平衡。

还有其他场景，感染持续存在并且从未从人群中完全消失。这种疾病流行的平衡点有时被称为**地方病平衡点**。

例如，假设我们的模型代表一个城市的人口，并且假设**允许进出城市旅行**。那么我们必须添加代表每个类别旅行者*流入*的项（进入人数减去离开人数）。即使我们假设感染者不旅行，易感类别 S 和暴露类别 E 的少量流入也会扰乱我们模型的无病平衡。让我们添加代表这些流入的项 a 和 b，看看会发生什么。

```python
def seir_f2(t, y, beta, sigma, gamma, a, b):
    s, e, i, r = y
    return np.array([-beta * i * s + a,
                    -sigma * e + beta * i * s + b,
```

## IX.6 $R_0$ 的涌现

平衡态的稳定性是动力系统研究中的另一个重要考量。粗略地说，如果一个解在偏离平衡态后，随着时间的推移能回到该平衡态，则该平衡态被认为是稳定的。回到我们简单的模型

$$\frac{d}{dt} \begin{bmatrix} s \\ e \\ i \\ r \end{bmatrix} = \begin{bmatrix} -\beta i s \\ \beta i s - \sigma e \\ \sigma e - \gamma i \\ \gamma i \end{bmatrix}$$

假设我们想猜测之前讨论过的某个无病平衡态的稳定性，

$$s = s_0, \quad e = i = 0, \quad r = r_0.$$

其中 $s_0$ 和 $r_0$ 是某些常数。将 $e$ 和 $i$ 的方程相加，我们观察到

$$\frac{d(e+i)}{dt} = (\beta s - \gamma) i.$$

因此，尽管感染人群的小幅激增（导致一个小的正 $i$ 值）会带来扰动，但如果上述导数为负，即如果

$$\beta s_0 - \gamma < 0,$$

那么，$e + i$ 的值将减少到其平衡值。这个简单的论证已经暗示了数字

$$R_0 = \frac{\beta}{\gamma} s_0,$$

的相关性，它就是该模型的基本再生数。在一些文献中，$R_0$ 的定义（为了与流行病学定义匹配）使用初始人口为 100% 易感者的情况，此时 $s_0 = 1$ 且 $R_0 = \beta / \gamma$。

上面概述的论证并非系统将返回无病平衡态的严格证明，而是一个示意图，旨在向你展示为什么 $R_0$ 会自然地从模型中涌现，仅使用你已经学过的微积分工具。（尽管如此，确实可以严格证明如果 $R_0 < 1$，无病平衡态是稳定的，例如参见 [HSW]。）

## IX.7 $R_0$ 的影响：爆发或不爆发

上面概述的简单论证表明，如果 $R_0 = \beta s_0 / \gamma > 1$，那么 $e + i$ 将增加（至少在一段时间内），而如果 $R_0 < 1$，那么 $e + i$ 将减少。让我们回到代码，检查模型的结果，看看是否一致。

这是一个 $R_0 = \beta s_0 / \gamma < 1$ 的例子。

```python
[14]: plot_ei(beta=0.6, gamma=1, s0=0.9, i0=0.1);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_79_0.png)

显然，感染人群尽管在感染初期有一个正向的波动，但如图所示最终衰减。换句话说，当 $R_0 < 1$ 时，*没有爆发*。

接下来，考虑一个 $R_0 > 1$ 的例子。

```python
[15]: plot_ei(beta=1, gamma=0.5, s0=0.9, i0=0.1);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_80_0.png)

这个输出清楚地表明，引入的少量感染迅速增加。（如果你担心输出中观察到的 $i$ 的初始小幅下降，请尝试绘制 $e + i$ 来说服自己。）系统最终会达到（唯一的）无病平衡态，但在此之前会造成一些损害。总结来说，当 $R_0 > 1$ 时，我们可以预期会发生疫情爆发。

关于**疫苗接种的影响**（假设存在疫苗），该模型确实有话要说。如果一部分人口，比如 $v$，接种了疫苗，那么这部分人口将直接从 S 类别转移到 R 类别。因此，将 $s_0$ 改为 $s_0(1 - v)$，我们看到 $R_0$ 减少到 $R_0 = \beta s_0(1 - v)/\gamma$。因此，如果足够多的人接种了疫苗，即如果 $v$ 足够大以使 $R_0$ 降至 1 以下，疫苗将能有效预防疫情爆发。

## IX.8 应用于 COVID-19

将 SEIR 模型应用于我们当前面临的 COVID-19 疫情存在一些困难。一个困难是将其应用于单个国家：我们必须仔细构建术语来模拟由于进出该国旅行而导致的人口流动。当然，如果我们考虑整个世界作为我们的系统，这个问题就消失了。但其他问题仍然存在。正如你在新闻中可能听到的，我们现在怀疑处于 E 类别（暴露期）的无症状个体可能正在传播感染（即 $\lambda$ 可能不仅取决于 $I$，还取决于 $E$）。我们的模型没有考虑这一点。虽然我们可以轻松添加术语来建模这一点，但如果没有对有症状和无症状人群的准确检测，就不可能得出所需的参数值。尽管存在这些（重大的）局限性，如果我们能收集到一些关于剩余参数值的数据，我们仍然可以继续前进，看看模拟会给我们什么结果。

最近提交给 WHO 公报的一篇论文使用了 $R_0$ 为 2.2，这是在 2020 年 1 月发表于《新英格兰医学杂志》的一篇早期论文中报道的。现在在互联网上找到的其他报告值似乎更高。（不精确的参数值确实是处理现实世界问题的困难之一。）尽管如此，让我们继续使用 $R_0 = \beta/\gamma = 2.2$。我们还使用其他人使用的 $\sigma$ 和 $\gamma$ 值：

- $\sigma = 1/5.2 \text{ days}^{-1}$,
- $\gamma = 1/2.3 \text{ days}^{-1}$,
- $\beta = R_0\gamma = 2.2\gamma$.

最后，让我们额外假设一个场景：在模拟开始时，世界人口的 0.02% 被感染，暴露者数量是其三倍。（目前全球活跃感染人数似乎约占世界人口的 0.02%。）以下是这些值下的模拟输出。

```python
[16]: ax = plot_ei(beta=2.2/2.3, sigma=1/5.2, gamma=1/2.3,
            i0=0.02/100, e0=3*0.02/100, t1=100)
ax.set_xlabel('days'); ax.set_ylabel('population fraction');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_81_0.png)

这些输出曲线似乎表明，感染将在接下来的两个月内持续发展，然后才会减弱。

我们现在正在实施的社交距离和其他政府措施可以从这个简单的 SEIR 模型的角度来理解。它们旨在降低传播率 $\beta$。请继续尝试，看看你能用更低的 $\beta$ 值得到什么结果。

你会看到，*稍微*降低 $\beta$ 有两个效果：

- 它降低了曲线的峰值（将百分比值乘以世界人口 $\approx 75$ 亿，以查看受影响人数减少的效果），并且
- 它将感染峰值的位置在时间上推得更远（即感染持续时间更长，但数量更少）。

另一方面，*大幅*降低 $\beta$（足以使 $R_0 < 1$）将使你进入一个 $e + i$ 减少的区域，这表明我们真正希望世界尽快达到的峰值另一侧。

# 奇异值分解

2020年4月27日

科学计算软件开发中早期且自然的一个想法是，围绕矩阵分解的稳健实现来打包线性代数软件，使其与特定应用脱钩。这使得像 LAPACK 这样具有稳定接口、可跨众多应用领域使用的持久线性代数工具得以发展。像 Matlab™ 这样的商业软件，以及像 octave、numpy 和 scipy 这样的开源软件，都充分利用了这些发展成果。这对于你这位有抱负的数据科学家意味着什么？当你面临一个具体的计算任务时，如果你能够使用现成的矩阵分解实现来重新表述你的任务，那么你可能已经完成了一半的工作。

你已经知道一些矩阵分解。在你的线性代数入门先修课程中，你学习了特征值和特征向量。特征值和特征向量的计算实际上就是矩阵分解的计算。这种分解被称为 $n \times n$ 矩阵 $A$ 的**对角化**或**特征值分解**，其形式为

$A = XDX^{-1}$

其中 $D$ 是对角矩阵，$X$ 是可逆矩阵，两者都与 $A$ 具有相同的大小。$A$ 的特征值位于 $D$ 的对角元素中，特征向量是 $X$ 的列，这可以通过将分解重写为

$AX = XD$

来看出。

特征值在各种应用中的重要性通常在第一门线性代数课程中就得到了很好的强调。

另一个重要的分解是 SVD，即**奇异值分解**，它在低年级课程中往往没有得到应有的重视。在某些方面，SVD 甚至比对角化更重要。这是因为并非所有矩阵都有对角化。相反，使用基本的实分析结果，可以证明任何矩阵都有 SVD。我们将看到，从 SVD 中，可以读出矩阵的重要性质，并轻松构建矩阵的压缩近似。下面陈述的两个定理通常在线性代数课程中证明，并可在许多教材中找到（例如参见 [TB]）。

## X.1 SVD 的定义

SVD 是 $m \times n$ 矩阵 $A$ 的一种分解，形式为

$A = U\Sigma V^*$

其中 $\Sigma$ 是一个 $m \times n$ 的对角矩阵，而 $U$ 和 $V$ 分别是 $m \times m$ 和 $n \times n$ 的酉矩阵。（回顾一下，一个方阵 $Q$ 被称为酉矩阵，如果它的逆等于 $Q^*$，即 $Q$ 的共轭转置。）$\Sigma$ 的对角元素是非负的，其中正数被称为 $A$ 的**奇异值**。按照惯例，奇异值沿对角线按非递增顺序排列。$U$ 和 $V$ 的列分别被称为左**奇异向量**和右**奇异向量**。

以下是我们使用 scipy 计算 SVD 的方法。

```python
from scipy.linalg import svd
import numpy as np
np.set_printoptions(precision=3, suppress=True)
```

```python
a = np.random.rand(4, 5) + 1j * np.random.rand(4, 5)
u, s, vh = svd(a)
```

```python
u @ u.T.conjugate()  # u 是酉矩阵。它的列是左奇异向量
```

```
array([[1.+0.j, 0.-0.j, 0.-0.j, 0.+0.j],
       [0.+0.j, 1.+0.j, 0.-0.j, 0.+0.j],
       [0.+0.j, 0.+0.j, 1.+0.j, 0.-0.j],
       [0.-0.j, 0.-0.j, 0.+0.j, 1.+0.j]])
```

```python
vh @ vh.T.conjugate() # vh 的行是右奇异向量
```

```
array([[ 1.+0.j, -0.+0.j, -0.+0.j, -0.-0.j,  0.-0.j],
       [-0.-0.j,  1.+0.j,  0.-0.j, -0.-0.j,  0.+0.j],
       [-0.-0.j,  0.+0.j,  1.+0.j,  0.+0.j,  0.+0.j],
       [-0.+0.j, -0.+0.j,  0.-0.j,  1.+0.j, -0.-0.j],
       [ 0.+0.j,  0.-0.j,  0.+0.j, -0.+0.j,  1.+0.j]])
```

```python
s  # s 中只返回了 Sigma 的对角元素
```

```
array([3.632, 1.088, 0.748, 0.473])
```

## X.2 SVD 的代数

一个 $x \in \mathbb{R}^m$ 和 $y \in \mathbb{R}^n$ 的*外积*是 $m \times n$ 矩阵 $xy^*$（它是 $m \times 1$ 和 $1 \times n$ 矩阵的乘积，因此形状为 $m \times n$）。如果我们在乘积中交换 $x$ 和 $y^*$ 的顺序，我们当然会得到熟悉的*内积*，它是一个 $1 \times 1$ 矩阵，或者说是一个标量。

尽管外积是一个 $m \times n$ 矩阵，有 $mn$ 个元素，但完全确定它只需要 $m + n$ 个元素（即向量 $x$ 和向量 $y$ 的元素）。注意外积 $xy^*$ 的列是

$\bar{y}_1 x, \bar{y}_2 x, \dots, \bar{y}_n x$。

换句话说，所有列都是同一个向量 $x$ 的标量倍数。因此，只要 $x$ 是一个非平凡向量，矩阵的*值域*（或*列空间*）的维数就是 1。

回顾你的线性代数先修知识，这个维数就是我们所说的*秩*。所有外积的秩都是 1（除非其中一个向量是平凡的）。

思考 SVD 的一个非常有用的方法是将分解展开如下。将 $U$ 和 $V$ 的列分别命名为 $u_i$ 和 $v_j$，我们有

$$A = U\Sigma V^* = [u_1, \dots, u_m] \begin{bmatrix} \sigma_1 & & \ & \sigma_2 & \ & & \ddots \end{bmatrix} [v_1, \dots, v_n]^* = \sum_{l=1}^{\min(m,n)} \sigma_l u_l v_l^*.$$

因此，SVD 可以看作是秩为 1 的外积之和。每个加项都会增加秩（如果对应的奇异值非零），直到达到 $A$ 的秩。让我们用一个小矩阵来看看这个过程。

```python
a = np.random.rand(4, 5)
u, s, vh = svd(a)
```

Numpy 的广播规则使得直接计算外积 $u_l v_l^*$ 并不容易。然而，一旦你仔细遵循广播规则，你会发现所需要的只是在正确的位置放置一个 newaxis。

```python
u[0, :, np.newaxis] @ vh[np.newaxis, 0, :]
```

```
array([[ 0.249,  0.213,  0.163,  0.211,  0.214],
       [-0.205, -0.176, -0.134, -0.174, -0.177],
       [ 0.196,  0.168,  0.128,  0.167,  0.169],
       [ 0.365,  0.313,  0.238,  0.31 ,  0.314]])
```

或者，你可以使用 numpy 本身专门为外积提供的功能，即 np.outer。

```python
np.outer(u[0, :], vh[0, :])
```

```
array([[ 0.249,  0.213,  0.163,  0.211,  0.214],
       [-0.205, -0.176, -0.134, -0.174, -0.177],
       [ 0.196,  0.168,  0.128,  0.167,  0.169],
       [ 0.365,  0.313,  0.238,  0.31 ,  0.314]])
```

执行求和 $\sum_l \sigma_l (u_l v_l^*)$，我们发现它等于 a：

```python
ar = np.zeros_like(a)
for i in range(4):
    ar += np.outer(u[:, i], s[i] * vh[i, :])
```

```python
a - ar    # a 和 ar 是相同的
```

```
array([[-0.,  0., -0., -0., -0.],
       [-0., -0., -0., -0., -0.],
       [-0., -0., -0., -0., 0.],
       [-0., -0., -0., 0., -0.]])
```

SVD 的因子立即告诉我们矩阵的所有重要性质，正如我们接下来所看到的。如果你喜欢线性代数，我鼓励你自己证明以下简单结果。

**定理 1.** 假设 $A = U\Sigma V^*$ 是 $m \times n$ 矩阵 $A$ 的 SVD。那么以下陈述成立。

1.  $A$ 的秩 $r$ 是非零奇异值的个数。
2.  $A$ 的值域（列空间）的一组基是 $\{u_1, u_2, \dots, u_r\}$。
3.  $A$ 的零空间（核）的一组基是 $\{v_{r+1}, \dots, v_{n-1}, v_n\}$。
4.  $A$ 的奇异值是 $A^*A$ 的特征值的非负平方根。

注意秩-零化度定理（这可能是你在第一门线性代数课程中被折磨过的东西）如何作为 (2) 和 (3) 的平凡推论而出现。

## X.3 SVD 的几何

$\mathbb{R}^n$ 中任何线性算子的几何都很容易描述：应用一个矩阵会将（超）球体变换为（超）椭圆——如果你不知道这一点，你马上就会从下面的代码中看到。酉算子是特殊的，因为它们是坐标变换，将（超）球体映射到（超）球体。通常，酉算子不改变角度——它们包括高维中的旋转和反射等操作。

SVD 中酉因子的存在意义重大。SVD 将线性算子几何分解为不改变形状的因子 $U$ 和 $V^*$，以及一个沿轴向拉伸的因子 $\Sigma$（使得形状变化是透明的）。让我们用一个 $2 \times 2$ 矩阵来看看这个过程。

```python
a = np.array([[0.1, 0.5], [0.4, 0.8]])
u, s, vh = svd(a)
```

为了看看几何是如何被线性算子（矩阵）a 变换（压缩）的，我们首先绘制单位圆以及 x 和 y 轴在其中的部分。然后，我们追踪这些点是如何被 a 以及 a 的 SVD 的每个分量映射的。

```python
import matplotlib.pyplot as plt
%matplotlib inline

def show(c):
    plt.plot(c[0, :], c[1, :])
    plt.axis('image');

### 绘制单位圆和轴段：
t = np.linspace(0, 3.5 * np.pi , num=300)
l = np.linspace(-1, 1, num=10)
z = np.zeros_like(l)
c = np.array([np.concatenate([l, np.cos(t), z]),
              np.concatenate([z, np.sin(t), l])])
show(c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_86_0.png)

这是 a 对这个几何所做的：

```python
show(a @ c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_86_1.png)

现在，让我们将这个变换看作以下三个几何操作的组合：

```python
show(vh @ c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_87_0.png)

```python
show(np.diag(s) @ c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_87_1.png)

```python
show(u @ c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_87_2.png)

当你组合这些操作时，你确实得到了由 a 生成的变换。

```python
show(u @ np.diag(s) @ vh @ c)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_88_0.png)

## X.4 低秩近似

有许多方法可以将矩阵表示为低秩矩阵的和，例如，

$$\begin{bmatrix} a & b \ c & d \end{bmatrix} = \begin{bmatrix} a & 0 \ 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & b \ 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 \ c & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 \ 0 & d \end{bmatrix}.$$

右边的每个矩阵的秩最多为 1。

正如我们已经看到的，SVD 也将 $A$ 表示为秩为 1 的外积之和。然而，SVD 做到这一点的方式是特殊的，因为可以从 SVD 中读出一个低秩最小化器，如下述（Eckart-Young-Mirksy）定理所述。这里我们使用 Frobenius 范数来比较相同大小的矩阵

$$\|A\|_F = \left( \sum_{i,j} |A_{ij}|^2 \right)^{1/2}.$$

该定理回答了以下问题：使用秩远低于 $A$ 的秩的矩阵，我们能多接近 $A$？

**定理 2.** 假设 $A$ 是一个 $m \times n$ 矩阵（复数或实数）。对于任何 $0 \le \ell \le r = \text{rank}(A)$，定义矩阵

$$A_\ell = \sum_{j=1}^\ell \sigma_j u_j v_j^*,$$利用 $A$ 的奇异值 $\sigma_j$ 以及左、右奇异向量 $u_j, v_j$，即 $A_\ell$ 是 $A$ 的奇异值分解（SVD）写成外积和形式时的前 $\ell$ 项之和。那么，对于所有秩不超过 $\ell$ 的 $m \times n$ 矩阵 $B$，$\|A - B\|_F$ 的最小值由 $\|A - A_\ell\|_F$ 达到，且该最小值为 $(\sigma_{\ell+1}^2 + \cdots + \sigma_r^2)^{1/2}$。

这个矩阵逼近的结果或许用图像来可视化最为直观。将图像视为一个矩阵。我们可以使用 matplotlib 的 imread 函数加载 PNG 图像。这里有一个例子。

```python
cats = plt.imread('../figs/GeoLea.png')
cats.shape
```

(1040, 758, 4)

这是一个三维数组，因为图像在每个像素点使用 RGBA 值（红、绿、蓝和一个表示透明度的 alpha 值）来表示。然而，我这张猫的图像实际上是黑白的，所以所有的 RGB 值都相同，可以立即验证：

```python
np.linalg.norm(cats[..., 0] - cats[..., 2], 'fro')
```

0.0

上面这行代码包含两个你可能想注意的特性：使用省略号来省略 numpy 切片的维度，以及在 numpy 中计算 Frobenius 范数的方法。我们只取三个相同图像通道中的第一个继续：

```python
c = cats[..., 0]
plt.imshow(c, cmap='gray');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_89_0.png)

让我们对这个 1040 x 758 的矩阵进行 SVD 分解。

```python
u, s, vh = svd(c)
```

```python
plt.plot(s);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_90_0.png)

你可以看到奇异值的大小急剧下降。这很好地表明，在 $A$ 的 SVD 表示中，

$$A = \sum_{j=1}^{\min(m,n)} \sigma_j u_j v_j^*$$

后面的求和项对 $A$ 的贡献远小于前几项。因此，我们应该能够使用前几个外积来表示相同的 $A$。

```python
### 猫的秩20逼近：
l = 20;   cl = u[:, :l] @ np.diag(s[:l]) @ vh[:l, :]
plt.imshow(cl, cmap='gray');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_91_0.png)

```python
### 猫的秩50逼近：
l = 50;   cl = u[:, :l] @ np.diag(s[:l]) @ vh[:l, :]
plt.imshow(cl, cmap='gray');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_91_1.png)

如果你将秩 l 增加到 100，你会发现结果在视觉上与原始图像无法区分。

回到定理 2，注意该定理还允许我们指定一个误差容限，并让其决定秩 l 的选择。例如，如果我不希望我的低秩逼近误差超过某个特定的 ε，那么我只需要选择 l 使得

$$(\sigma_{\ell+1}^2 + \cdots + \sigma_r^2)^{1/2} \leq \varepsilon.$$

举个例子，假设我声明我想要一个在 Frobenius 范数下满足以下相对误差的低秩逼近：

```python
relative_error = 1.e-1
```

那么我们可以使用*聚合*和*掩码*（相关预备知识见 [JV-H]）来找到所需的 $\ell$，如下所示。

```python
s2 = s**2
total = np.sum(s2)
diff = np.sqrt((total - np.add.accumulate(s2)) / total)
l = np.argmax(diff < relative_error) + 1
l
```

41

那么所需的低秩逼近为：

```python
c1 = u[:, :l] @ np.diag(s[:l]) @ vh[:l, :]
```

你可以验证误差确实小于规定的误差容限。

```python
np.linalg.norm(c - c1, 'fro') / np.linalg.norm(c, 'fro')
```

0.09942439

如你所见，低秩逼近确实提供了一定的图像压缩。存储一个 $m \times n$ 矩阵的秩 $\ell$ 逼近 c1 所需的条目数为 $m\ell + \ell + \ell n$：

```python
u.shape[0] * l + l + l * vh.shape[0]
```

73759

相比之下，存储原始图像（单通道）至少需要存储 $mn$ 个数：

```python
c.shape[0] * c.shape[1]
```

788320

比较前两个输出，我们当然可以得出结论：我们实现了一定程度的压缩。然而，对于图像压缩，有更好的算法。
使用 SVD 的低秩逼近技术的实用性并不真正体现在图像压缩上，而是体现在其他需要紧凑算子的应用中。成为一个*算子*（即矩阵）的压缩逼近，远不止是成为一个压缩的视觉图像。例如，不仅可以减少矩阵的存储空间，还可以通过低秩逼近减少将算子应用于向量的时间。因为 SVD 告诉了我们算子在低维空间中的本质，所以它在许多现代新兴概念中不断找到新的应用，其中一些我们将在后续课程中看到。

# XI
## 蒂利库姆大桥上的自行车

2020年5月1日

在我国许多地方，一座无车桥梁仍被认为是一个荒谬的想法。波特兰人则持不同看法。波特兰最新的桥梁——*蒂利库姆大桥*——于2015年开通，具有高度的多模式性，允许行人、自行车、电动滑板车、火车、有轨电车和公交车通行（但缺少个人汽车这种出行方式）。自行车道并非事后才想到，而是桥梁设计的一个组成部分。因此，人们预计会在蒂利库姆大桥上看到大量的自行车流量。

在这个活动中，我们研究由蒂利库姆大桥上的自行车计数器收集的数据。波特兰被向北流淌的威拉米特河分为东区和西区，蒂利库姆大桥通过东行和西行车道连接两岸。这是桥上的自行车计数器（黑色显示屏，位于有轨电车和自行车道之间）的照片。

![](img/05657437dd5f364bae70a1ac707c2a6f_94_0.png)

波特兰人利用这个小设备上实时显示的数字，与其他城市相比，夸耀波特兰的自行车文化。该设备的数据也可以用于更复杂的方式。本课的目标是分享从数据中提取知识或信息的兴奋感——这比福尔摩斯的故事更有趣。在这个活动中，你将扮演福尔摩斯先生，与数据打交道，并感受揭示以下事实的刺激，其中许多事实甚至许多当地人也不知道。(a) 在蒂利库姆大桥上骑车上班的人大多住在东区。(b) 蒂利库姆大桥上的休闲骑行者更喜欢下午骑行。(c) 社交距离措施实施后，桥上的骑行者减少了，并且他们似乎在下午使用这座桥。

与西雅图弗里蒙特大桥自行车计数器数据的比较揭示了更多内容，正如我们将看到的：(a) 总体而言，波特兰蒂利库姆大桥上的骑行者比西雅图弗里蒙特大桥上的少。(b) 在高峰时段，西雅图弗里蒙特大桥车道上的骑行者分布比蒂利库姆大桥上更均匀。(c) 社交距离措施实施后，两座大桥的自行车使用都转向了休闲模式。

BikePed Portal 提供了计数器收集的部分数据供公众使用，但目前只能从那里下载子采样数据。这里我们将使用计数器收集的完整原始数据集，该数据集尚未公开可下载。我衷心感谢 Tammy Lee 博士和 TREC 使这些数据得以获取。本活动的灵感来源于 [JV-H] 中“处理时间序列”部分的内容。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn; seaborn.set()
```

## XI.1 数据的初步检查

正如你在之前的活动中所看到的，处理真实数据的第一步是数据整理，使数据适合我们的工具。这个数据的情况也不例外。（如果你还没听说过 Hadley Wickham 的著名论文《整洁数据》，发表于《统计软件杂志》，我建议你看看。它以这句话开头：“花费了大量精力来清理数据，以便为分析做好准备……”）

```python
### 元数据文件（小文件）
tm = pd.read_csv('../../data_external/tilikum_metadata.csv')

### 数据文件（大文件）
td = pd.read_csv('../../data_external/tilikum_20200501.csv')
td.head()
```

| id | start_time | end_time | measure_period |
| :--- | :--- | :--- | :--- |
| 0 | 36586735 | 2015-08-09 08:00:00+00 | 2015-08-09 08:15:00+00 | 00:15:00 |
| 1 | 36586736 | 2015-08-09 08:15:00+00 | 2015-08-09 08:30:00+00 | 00:15:00 |
| 2 | 36586737 | 2015-08-09 08:30:00+00 | 2015-08-09 08:45:00+00 | 00:15:00 |
| 3 | 36586738 | 2015-08-09 08:45:00+00 | 2015-08-09 09:00:00+00 | 00:15:00 |
| 4 | 36586739 | 2015-08-09 09:00:00+00 | 2015-08-09 09:15:00+00 | 00:15:00 |

volume  flow_detector_id
0       0              1903
1       0              1903
2       0              1903
3       0              1903
4       0              1903

```
[3]: td.tail()
```

```
[3]:
        id       start_time       end_time  \n324700  96966870  2020-04-30 05:45:00+00  2020-04-30 06:00:00+00   
324701  96966871  2020-04-30 06:00:00+00  2020-04-30 06:15:00+00   
324702  96966872  2020-04-30 06:15:00+00  2020-04-30 06:30:00+00   
324703  96966873  2020-04-30 06:30:00+00  2020-04-30 06:45:00+00   
324704  96966874  2020-04-30 06:45:00+00  2020-04-30 07:00:00+00   

       measure_period  volume  flow_detector_id
324700       00:15:00       4              1905
324701       00:15:00       0              1905
324702       00:15:00       0              1905
324703       00:15:00       0              1905
324704       00:15:00       0              1905
```

浏览了上述超过30万条数据中的前几条，并检查了元数据文件中的内容后，我们得出结论：`volume` 给出了自行车流量计数。从 `measure_period` 可以看出，该流量是按15分钟间隔统计的。快速检查表明，每条数据条目都有一个符合15分钟测量周期的开始和结束时间。

```
[4]: dif = pd.to_datetime(td['end_time']) - pd.to_datetime(td['start_time'])
    (dif == dif[0]).all()
```

```
[4]: True
```

因此，让我们将 `start_time` 重命名为 `time`，并删除 `end_time` 和 `measure_period`（以及 `id`）列中的冗余数据。

```
[5]: td = td.rename(columns={'start_time':'time'}).drop(columns=['end_time',
    'measure_period', 'id'])
```

元数据还告诉我们，预期有三个检测器和三个 `flow_detector_id` 值。以下是元数据中的几条记录：

```
[6]: tm.T.loc[['detector_description', 'flow_detector_id', 'detector_make',
    'detector_name', 'facility_description'], :]
```

```
[6]:
                          0  \ndetector_description  Inbound towards East   
flow_detector_id                   1903
detector_make EcoCounter
detector_name Tilikum Crossing 1 EB
facility_description South bike lane of Tilikum Crossing Bridge

detector_description Inbound towards West
flow_detector_id 1904
detector_make EcoCounter
detector_name Tilikum Crossing (EAST)
facility_description North bike lane of Tilikum Crossing Bridge

detector_description Inbound towards West
flow_detector_id 1905
detector_make EcoCounter
detector_name Tilikum Crossing 2 WB
facility_description North bike lane of Tilikum Crossing Bridge
```

尽管上面列出了三个 `flow_detector_id` 值，但其中一个值似乎从未在数据文件中出现过。你可以通过以下方式验证它确实不存在：

```
[7]: (td.flow_detector_id==1904).sum()
```

[7]: 0

因此，再次查看元数据后，我们得出结论：东行和西行的自行车分别通过ID号为1903和1905的流量检测器。

下一步是将数据重塑为时间序列的形式。`start_time` 似乎是索引时间序列的一个好候选。但它是一个误导。仔细观察会发现，数据集中的时间是重复的。这是因为东行和西行流量有相同时间戳的不同数据条目。因此，我们将创建两个数据集（由于我们的数据不是GB级大小，内存不会成为问题），一个用于东行流量的 `tE`，一个用于西行流量的 `tW`。

```
[8]: tE = td.loc[td['flow_detector_id']==1903, ['time', 'volume']]
tE.index = pd.DatetimeIndex(pd.to_datetime(tE['time'])).tz_convert('US/Pacific')
tE = tE.drop(columns=['time']).rename(columns={'volume':'Eastbound'})
```

```
[9]: tW = td.loc[td['flow_detector_id']==1905, ['time', 'volume']]
tW.index = pd.DatetimeIndex(pd.to_datetime(tW['time'])).tz_convert('US/Pacific')
tW = tW.drop(columns=['time']).rename(columns={'volume':'Westbound'})
```

注意，我们现在已按时间戳索引了东行和西行数据，并分别将 `volume` 重命名为 `Eastbound` 和 `Westbound`。

我们现在可以首次查看完整的时间序列了。让我们先考虑东行数据。

```
[10] : tE.plot();
```

![](img/05657437dd5f364bae70a1ac707c2a6f_98_0.png)

显然，这些数据存在问题。即使对于像波特兰这样热爱自行车的城市来说，15分钟内有7000名骑行者通过的峰值似乎也不太合理。放大查看，我们发现情况更令人不安，在峰值之前有很多零读数：

```
[11] : tE['2018-11-25':'2019-06-01'].plot();
```

![](img/05657437dd5f364bae70a1ac707c2a6f_98_1.png)

有来自TriMet的2018年施工报告和2019年的城市交通公告，这些都可能影响自行车计数器的运行，但由于数据集似乎没有指示这些中断的方法，我们被迫自己制定一些策略来丢弃数据中看起来错误的条目。

首先，利用pandas处理缺失值的能力，我们将上述图表中日期的条目声明为缺失值。请注意，缺失数据与零数据不同。当自行车计数器不工作时，理想情况下数据应标记为缺失，而不是零。由于我们怀疑中断可能导致了有缺陷的计数，我们将有效地从数据集中移除这些日期的所有数据条目，如下所示：

```
[12] : tE['2018-11-25':'2019-06-01'] = np.nan
```

接下来，我们将声明西行和东行数据中所有流量超过每15分钟1000辆自行车的条目为缺失/缺陷值。

```
[13]: tE[tE > 1000] = np.nan
tW[tW > 1000] = np.nan
```

## XI.2 可视化清理后的数据

经过上述准备工作，我们现在可以进行可视化了。让我们将东行和西行两个数据集合并到同一个时间戳轴上。

```
[14]: t = pd.merge(tE, tW, on='time')
t.plot(alpha=0.7, style=['-',':']);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_99_0.png)

检查上述图表，我们仍然在数据开头看到一些看起来高得离谱的峰值，但它们可能是真实的，因为在官方[桥梁开通](https://bikeportland.org/events/)时，有3万到4万人以及至少1.3万辆自行车在周围活动。同样，其他峰值也可能是真实数据。可以尝试解释它们，例如，查阅 https://bikeportland.org/events/，你可能会得出结论：2019年8月25日的峰值是由于[Green Loop](https://bikeportland.org/events/)活动，而2019年6月29日的那个大峰值可能是由于所有人都来参加世界裸体自行车骑行活动；或者是Loud'n Lit活动的某个后续派对？我真的说不清。我们就到此为止吧，把剩余的峰值归因于波特兰充满活力的自行车文化。

上面图表中的15分钟采样点看起来过于密集。通过从数据中提取每周两个方向的自行车计数，可以获得更好的情况概览。

```
[15]: t.resample('W').sum().plot(style=['-',':'], title='Weekly bike counts on\nTilikum');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_100_0.png)

## XI.3 使用模式

Tilikum桥既被通勤者使用，也被休闲骑行者使用。我们可以通过将数据分为周末和工作日条目来更好地理解骑行者中的这种划分。

你唯一需要的技术技能是 `numpy.where` 和对 `pandas.Timestamp` 对象的理解。（请确保在继续之前，你已经学习了 [JV-H] 的[处理时间序列部分](https://example.com)。）结合使用 `pandas.groupby`，我们就可以提取一天中每个15分钟间隔的平均骑行者流量。

结果就是下面绘制的分布图。

```
python
[16]: def weekplot(d, onlyweekend=False, title=None):
        weekend = np.where(d.index.weekday < 5, 'Weekday', 'Weekend')
        by_time = d.groupby([weekend, d.index.time]).mean()
        if onlyweekend:
            if title is None: title = 'Bikes per 15-min during weekends'
            by_time.loc['Weekend'].plot(title=title)
        else:
            if title is None: title = 'Bikes per 15-min during weekdays'
            by_time.loc['Weekday'].plot(title=title)

weekplot(t)
```

每小时的分布呈现明显的“双峰”形态。早晨有一群西行的通勤者（去上班）在桥上，傍晚则有一群（很可能是同一批人）东行回家。仔细观察，你会发现还有两个稍小的波峰，表明早晨也有一些（尽管少得多）东行的骑行者，傍晚也有一些西行的骑行者。然而，总体而言，数据引导我们得出一个有趣的结论：**蒂利库姆桥上的自行车通勤者绝大多数住在东区**，每天通勤到西区工作，然后返回。

理解数据的目的通常是为了指导政策和行动。针对我们刚刚发现的模式，可以采取哪些措施呢？目前的自行车流量还不足以构成交通问题。但设想未来自行车流量增长的情况。如果增长的同时保持这种不平衡的使用模式，城市有哪些选择来鼓励桥梁的最优使用？是否需要调整自行车流量控制？在东区创造更多就业机会？在桥梁西端附近增加住宅区规划？这些都是需要城市规划师专业知识的复杂问题。尽管如此，我希望我已经让你相信了从数据（计数器的点击）到知识（使用模式）的重要性。

接下来，让我们看看非通勤的休闲使用情况，假设它们主要发生在周末。与工作日的分布形成鲜明对比，我们发现周末的分布只有一个峰值。

```
[17]: weekplot(t, onlyweekend=True)
```

东行和西行的车道在周末似乎都有相当大的使用量。毫无疑问，人们更倾向于在下午进行休闲骑行。我想这在波特兰并不令人意外，因为下午通常是我们摆脱阴云密布、战舰般灰色天空的时候。

## XI.4 隔离措施带来的变化

如你所知，2020年3月18日，俄勒冈州所有大学暂停了面授教学活动，3月23日，州长发布了“居家待命，拯救生命”的行政命令。由于蒂利库姆桥靠近波特兰的两所主要大学，我们预计工作日的自行车流量会受到这些措施的影响。让我们看看数据告诉了我们什么。

```
[18]: weekplot(t.loc[:'2020-03-17'], title='Before social distancing')
```

```
[19]: weekplot(t.loc['2020-03-17':], title='After social distancing')
```

显然，在我们所有人都开始自我隔离之后，强烈的双峰分布已经大大减弱。这或许并不奇怪，因为蒂利库姆桥西侧的两所大学都已转为远程授课。早晨西行的通勤者减少是合理的。那么下午的高峰呢？可以想象各种解释：人们整个上午都在隔离，下午变得焦躁不安，尤其是在四月异常好的天气里，决定骑车出去呼吸新鲜空气。无论如何，我们可以将数据得出的结论总结如下：**社交距离改变了蒂利库姆桥工作日的自行车使用模式，从通勤模式转变为休闲模式。**

当然，我们也可以比较社交距离措施前后的整体统计数据，但结果过于粗略，无法像上面那样指出具体差异。从下面的统计输出中，我们看到每个方向每刻钟的平均骑行者数量减少了约1人：

```
[20]: t.loc[:'2020-03-17'].mean() - t.loc['2020-03-17':].mean()
```

```
[20]: Eastbound    0.868757
Westbound    1.247903
dtype: float64
```

数据也可以告诉我们每周骑行者数量的减少，尽管我们或许应该谨慎使用这个数据，因为社交距离措施开始后经过的周数还不够多，无法形成一个稳健的样本。

```
[21]: t.loc[:'2020-03-17'].resample('W').sum().mean() - t.loc['2020-03-17':].resample('W').sum().mean()
```

```
[21]: Eastbound    208.005903
Westbound    1088.181228
dtype: float64
```

无论从哪个角度看，西行车道在社交距离措施后的交通量减少似乎都更为严重。

## XI.5 与西雅图弗里蒙特桥的比较

尽管波特兰声称是美国第一个采用开放数据计划的城市，但西雅图的开放数据计划令人羡慕。得益于他们的开放数据计划（网址如下），西雅图弗里蒙特桥的自行车计数器数据，甚至可以追溯到2012年，任何人都可以轻松下载。让我们来看看他们的数据。

```
[22]:
import os
import shutil
import urllib

url = "https://data.seattle.gov/api/views/65db-xm6k/rows.csv?--accessType=DOWNLOAD"
f = "../../data_external/Fremont_Bridge_Bicycle_Counter.csv"

if not os.path.isdir('../../data_external/'):
    os.mkdir('../../data_external/')

if not os.path.exists(f):
    with open(f, 'wb') as fo:
        r = urllib.request.urlopen(url)
        shutil.copyfileobj(r, fo)
```

```
[23]:
sd = pd.read_csv(f)
sd.tail()
```

```
[23]:
Date  Fremont Bridge Total  \n66403  04/30/2020 07:00:00 PM              156.0   
66404  04/30/2020 08:00:00 PM               51.0   
66405  04/30/2020 09:00:00 PM               25.0   
66406  04/30/2020 10:00:00 PM               15.0   
66407  04/30/2020 11:00:00 PM               13.0   

Fremont Bridge East Sidewalk  Fremont Bridge West Sidewalk
66403                       68.0                       88.0
66404                       30.0                       21.0
66405                       17.0                        8.0
66406                        4.0                       11.0
66407                        6.0                        7.0
```

让我们做一些快速的清理和重命名。

```
[24]:
sd = sd.rename(columns={'Date' : 'time',
                        'Fremont Bridge East Sidewalk' : 'East',
                        'Fremont Bridge West Sidewalk' : 'West'})
sd.index = pd.to_datetime(sd.loc[:, 'time'])
sd = sd.drop(columns=['time', 'Fremont Bridge Total'])
sd.head()
```

```
[24]:
    East  West
time
2012-10-03 00:00:00   4.0   9.0
2012-10-03 01:00:00   4.0   6.0
2012-10-03 02:00:00   1.0   1.0
2012-10-03 03:00:00   2.0   3.0
2012-10-03 04:00:00   6.0   1.0
```

### XI.5.1 流量比较

请注意，西雅图的数据是每小时的计数，而不是像蒂利库姆数据那样的每15分钟计数。为了比较总体统计数据，我们应该对蒂利库姆数据进行重采样以获得每小时的计数。

```
[25]:
th = t.resample('H').sum()
th.describe()   # Portland's Tilikum
```

```
[25]:
        Eastbound  Westbound
count  41423.000000  41423.000000
mean      28.467856     34.979504
std       53.384867     55.594878
min        0.000000      0.000000
25%        0.000000      2.000000
50%        7.000000     14.000000
75%       32.000000     46.000000
max     2606.000000   1577.000000
```

```
[26]:
sd.describe()   # Seattle's Fremont
```

```
[26]:
        East      West
count  66398.000000  66398.000000
mean      51.653047     61.499277
std       66.661856     90.060985
min        0.000000      0.000000
25%        6.000000      7.000000
50%       28.000000     30.000000
75%       69.000000     74.000000
max      698.000000    850.000000
```

蒂利库姆的数据比西雅图弗里蒙特的数据波动更大（比较上述输出中的`max`值），但平均流量（`mean`）在西雅图明显更高。如果我们在同一坐标轴上绘制两座桥的每周计数，西雅图的流量更高这一点就更加清晰了。

```
[27]:
sw = sd.resample('W').sum()
tw = t.resample('W').sum()
fig, axs = plt.subplots(1, 2, figsize=(13, 3), sharey=True)
plt.subplots_adjust(wspace=0.05)
```

```
sw.plot(ax=axs[0], title='Fremont bridge (Seattle) bikes/week');
tw.plot(ax=axs[1], title='Tilikum bridge (Portland) bikes/week');
```

### XI.5.2 每日模式

两座桥在工作日平均每小时自行车数量的分布存在显著差异。

```
[28]: weekplot(sd, title='Fremont (Seattle) on weekdays (Bikes/hr)')
weekplot(th, title='Tilikum (Portland) on weekdays (Bikes/hr)')
```

弗里蒙特桥在高峰时段双向都有良好的自行车流量，与蒂利库姆桥不同。我们得出结论：**在高峰时段，西雅图弗里蒙特桥的骑行者分布比波特兰的蒂利库姆桥更为均匀。**

### XI.5.3 社交距离措施后的变化

```python
[29]: weekplot(sd['2020-03-17':], title='Fremont (Seattle): Weekdays after social distancing'); plt.ylabel('Bikes/hour');
weekplot(th['2020-03-17':], title='Tilikum (Portland): Weekdays after social distancing'); plt.ylabel('Bikes/hour');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_107_0.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_107_1.png)

值得注意的是，尽管存在上述所有差异，两座城市工作日的自行车流量对社交距离措施的响应方式却相当相似：原本呈双峰分布的工作日通勤模式，已转变为单峰的下午休闲模式。

# XII 地理空间数据可视化

2020年5月6日

地理空间数据是指包含地理成分的数据。通常这意味着数据条目与地球表面的某个点相关联。因此，地理空间数据通常在地图上进行可视化。

由于地球是球形的，为了制作平面地图，必须将地球表面转换为平面。这种转换被制图学家称为*投影*（不要与线性代数中的线性投影混淆）。数学家知道，在拓扑结构不同的区域之间进行转换必然会在某处产生不连续性。因此，这些投影虽然非常有用，但无法完美复制现实。在尝试将地理空间数据可视化在地球仪上时，了解这一点以及更多关于用于投影的Python模块知识是很有用的。

许多参考资料，包括[JV-H]的[使用Basemap的地理数据](https://geographicdata.science/book/notebooks/geographic_data_with_basemap.html)，都使用了Python模块basemap。然而近年来，basemap模块已被弃用，取而代之的是名为Cartopy的新Python制图项目。因此，本活动旨在快速了解Cartopy。Cartopy与geopandas（一个构建在pandas之上的包）一起，在简化地理空间可视化方面展现出前景。尽管如此，它们仍然是相对较新的努力。你会注意到，虽然它们的文档在不断改进，但尚未像numpy那样成熟。随着这些项目的成熟，所提供的功能可能会发生许多变化。我们在此活动中的目标是熟悉这些用于可视化地理空间数据的新发展。

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import pandas as pd
import geopandas as gpd
from cartopy import crs
```

## XII.1 几何表示

geopandas的GeoDataFrame类是一个带有表示几何形状的特殊列的pandas数据框。此列是一个GeoSeries对象，可以看作是一个pandas序列，其中每个条目都是一组形状。这些形状是几何对象，如一组点、线、单个多边形或多个多边形。这些形状是使用shapely包创建的对象。它们共同使得与matplotlib交互绘制地理空间数据变得容易。

这是我们在01概述中已经使用过的一个GeoDataFrame对象：

```python
[2]: world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
type(world)
```

```
[2]: geopandas.geodataframe.GeoDataFrame
```

上述world数据框的特殊列就是这个。

```python
[3]: type(world.geometry)
```

```
[3]: geopandas.geoseries.GeoSeries
```

一个GeoDataFrame可以有多个GeoSeries类型的列，但只能有一个活动的几何列，即通过GeoDataFrame.geometry属性返回的列。还要注意，这个活动的GeoSeries的名称可以是任何名称（不一定是geometry），但在world对象中，该列恰好被称为geometry，如下所示。

```python
[4]: world.geometry.name
```

```
[4]: 'geometry'
```

```python
[5]: world.head()
```

| pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|
| 920938 | Oceania | Fiji | FJI | 8374.0 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 53950935 | Africa | Tanzania | TZA | 150600.0 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 603253 | Africa | W. Sahara | ESH | 906.5 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |
| 35623680 | North America | Canada | CAN | 1674000.0 | MULTIPOLYGON (((-122.84000 49.00000, -122.9742... |
| 326625791 | North America | United States of America | USA | 18560000.0 | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... |

数据框的plot方法在GeoDataFrame中被重新定义，以使用活动几何列中的几何对象。因此，要绘制此地图，我们只需使用plot方法：

```python
[6]: world.plot()
```

```
[6]: <matplotlib.axes._subplots.AxesSubplot at 0x119f93ca0>
```

![](img/05657437dd5f364bae70a1ac707c2a6f_110_0.png)

GeoDataFrame比常规的pandas数据框拥有更多属性。例如，它存储活动几何列中形状的质心。

```python
[7]: type(world.centroid)
```

```
[7]: geopandas.geoseries.GeoSeries
```

这是一个在我们查询`world.head()`时未显示的GeoSeries，但它是`world`的一个属性。当然，我们可以按照通常的pandas方式将其作为`world`的附加列。

```python
[8]: world['centroids'] = world.centroid
    world.head()
```

| pop_est | continent | name | iso_a3 | gdp_md_est | geometry | centroids |
|---|---|---|---|---|---|---|
| 920938 | Oceania | Fiji | FJI | 8374.0 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... | POINT (163.85316 -17.31631) |
| 53950935 | Africa | Tanzania | TZA | 150600.0 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | POINT (34.75299 -6.25773) |
| 603253 | Africa | W. Sahara | ESH | 906.5 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | POINT (-12.13783 24.29117) |
| 35623680 | North America | Canada | CAN | 1674000.0 | MULTIPOLYGON (((-122.84000 49.00000, -122.9742... | POINT (-98.14238 61.46908) |
| 326625791 | North America | United States of America | USA | 18560000.0 | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... | POINT (-112.59944 45.70563) |

现在，`world`有两个GeoSeries列。如果我们把`centroids`列设为*活动*几何列，那么`plot`方法的输出就会改变，因为它使用的是活动列的几何规范。

```python
[9]: world = world.set_geometry('centroids')    # change the active geometry column
world.plot();
```

![](img/05657437dd5f364bae70a1ac707c2a6f_111_0.png)

## XII.2 坐标参考系统

Cartopy的一个基本数据结构是CRS，即*坐标参考系统*，这是Cartopy（以及其他Python项目）用于地图投影的名称。一个常用的默认CRS是Plate Carrée投影，Cartopy提供如下。

```python
[10]: crs.PlateCarree()
```

```
[10]: <cartopy.crs.PlateCarree at 0x11c140a90>
```

正如您从上述输出中所猜测的，CRS对象能够使用matplotlib绘制自身。这指向了一种无需geopandas即可可视化地理空间数据的途径。Cartopy生成一个matplotlib坐标轴，您可以在其上根据需要叠加数据：如果您的数据包含经纬度信息，Cartopy可以自动应用相关的投影，将其放置在图形中的正确位置。下面，我们将重点介绍使用geopandas以及Cartopy与geopandas交互功能的替代可视化方法。

GeoDataFrame类的`world`对象带有一个CRS属性，这是另一个在`world.head()`输出中未显示的属性。

```python
[11]: world.crs
```

```
[11]: <Geographic 2D CRS: EPSG:4326>
Name: WGS 84
Axis Info [ellipsoidal]:
- Lat[north]: Geodetic latitude (degree)
- Lon[east]: Geodetic longitude (degree)
Area of Use:
- name: World
- bounds: (-180.0, -90.0, 180.0, 90.0)
Datum: World Geodetic System 1984
- Ellipsoid: WGS 84
```

## XII.3 另外两种坐标参考系统

*方位等距投影*和*阿尔伯斯等面积投影*坐标参考系统，正如其名称所示，比墨卡托投影能更好地呈现地球各区域的比例。这些投影已在cartopy中实现。我们希望在下一步中利用geopandas与cartopy协同工作的能力。并非所有坐标参考系统之间的任意转换都能产生有意义的图表，但官方支持的转换方式已在[当前geopandas文档](https://geopandas.org/en/stable/docs/user_guide/projections.html)中说明，该文档也是未来查阅变更的良好资料来源。

首先，为将默认的WGS 84转换为方位等距投影坐标参考系统，我们创建一个cartopy坐标参考系统对象。

```python
[14]: ae = crs.AzimuthalEquidistant()
      type(ae)

[14]: cartopy.crs.AzimuthalEquidistant
```

然后，我们通过一个中间步骤将cartopy对象转换为geopandas可用的形式。该步骤让我们得以一窥许多制图工具核心的[PROJ](https://proj.org/)项目。（正如我们在早期安装课程中所回忆的，所有这些依赖关系使得geopandas的安装过程更为复杂。）

```python
[15]: aeproj4 = ae.proj4_init            # 转换为可在gpd中使用的`proj4`字符串/字典
world_ae = world.to_crs(aeproj4)  # 然后调用to_crs方法
world_ae.plot()
```

[15]: <matplotlib.axes._subplots.AxesSubplot at 0x12794f3a0>

这代表了geopandas对象world_ae，即几何形状已转换为方位等距投影坐标参考系统的world对象。从上述输出中，我们可以看到方位等距投影以良好的比例展示了中心视图，尽管远离中心的区域有明显变形，但这些变形让人联想到地球的形状。然而，这种坐标参考系统通常难以用于展示分布在全球人口稠密地区的数据。（你可以在下一个单元格中更改中心视图。）例如，由于中间浩瀚的太平洋，很难在任何视角下同时清晰地展示远东、西欧和欧洲。

```python
[16]: crs.AzimuthalEquidistant(central_longitude=200, central_latitude=10)
```

[16]: <cartopy.crs.AzimuthalEquidistant at 0x127856310>

因此，了解cartopy中另一种名为阿尔伯斯等面积投影的投影方式很有用。

```python
[17]: aea = crs.AlbersEqualArea()
aea
```

[17]: <cartopy.crs.AlbersEqualArea at 0x127a86e50>

最后，作为如何将geopandas几何图形绘制到cartopy生成的坐标轴上的示例，我们将把world_ae中现有的几何对象转换或投影到阿尔伯斯等面积坐标参考系统，如下所示。

```python
[18]: aea_geo = [aea.project_geometry(ii, src_crs=ae)
            for ii in world_ae['geometry'].values]
```

由于cartopy直接与matplotlib协同工作，我们可以立即将生成的几何图形渲染到matplotlib的坐标轴中。

```python
[19]: fig, ax = plt.subplots(subplot_kw={'projection': aea})
      ax.add_geometries(aea_geo, crs=aea);
```

我们也可以使用geopandas生成基本相同的图表，如下所示。

```python
[20]: gpd.GeoDataFrame(world, geometry=aea_geo, crs=aea.proj4_init).plot();
```

## XII.4 在全球地图上绘制COVID-19病例

作为上述讨论的地理空间可视化技术的应用，我们现在将使用阿尔伯斯等面积坐标参考系统制作一张全球COVID-19病例地图。

```python
[21]: import os
from git import Repo
```

首先，通过从约翰斯·霍普金斯大学研究人员维护的GitHub仓库拉取最新的COVID-19报告来更新你的数据文件夹。

```python
[22]: covidfolder = '../../data_external/covid19'
if os.path.isdir(covidfolder):  # 如果仓库已存在，则拉取最新数据
    repo = Repo(covidfolder)
    repo.remotes.origin.pull()
else:                            # 否则，从远程克隆
    repo = Repo.clone_from('https://github.com/CSSEGISandData/COVID-19.git',
                           covidfolder)
datadir = repo.working_dir + '/csse_covid_19_data/csse_covid_19_time_series'
f = datadir + '/time_series_covid19_confirmed_global.csv'
```

```python
[23]: c = pd.read_csv(os.path.abspath(f))
c = c.rename(columns={'Country/Region': 'country'}).iloc[:, 1:]
c.head()
```

[23]:

|    | country     |       Lat |      Long | 1/22/20 | 1/23/20 | 1/24/20 | 1/25/20 | ... | 7/14/20 | 7/15/20 | 7/16/20 | 7/17/20 | 7/18/20 | 7/19/20 | 7/20/20 | 7/21/20 | 7/22/20 | 7/23/20 |
|----|-------------|-----------|-----------|---------|---------|---------|---------|-----|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
| 0  | Afghanistan | 33.93911  | 67.709953 |       0 |       0 |       0 |       0 | ... |   34740 |   34994 |   35070 |   35229 |   35301 |   35475 |   35526 |   35615 |   35727 |   35928 |
| 1  | Albania     | 41.15330  | 20.168300 |       0 |       0 |       0 |       0 | ... |    3667 |    3752 |    3851 |    3906 |    4008 |    4090 |    4171 |    4290 |    4358 |    4466 |
| 2  | Algeria     | 28.03390  |  1.659600 |       0 |       0 |       0 |       0 | ... |   20216 |   20770 |   21355 |   21948 |   22549 |   23084 |   23691 |   24278 |   24872 |   25484 |
| 3  | Andorra     | 42.50630  |  1.521800 |       0 |       0 |       0 |       0 | ... |     861 |     862 |     877 |     880 |     880 |     880 |     884 |     884 |     889 |     889 |
| 4  | Angola      | -11.20270 | 17.873900 |       0 |       0 |       0 |       0 | ... |     541 |     576 |     607 |     638 |     687 |     705 |     749 |     779 |     812 |     851 |

[5 rows x 187 columns]

一些国家被重复列出（因为它们的省份被作为单独的数据条目进行统计），这可以从以下非零差值中看出：

```python
[24]: len(c['country']) - len(set(c['country']))
```

[24]: 78

因此，我们使用pandas的groupby操作对每个国家每天的COVID-19确诊病例数进行求和。当然，对纬度和经度求和没有意义，所以我们取每个国家内的平均值。（对于当前目的，取纬度和经度的平均值是可行的，但这绝对不是一个完美的解决方案，这就是为什么我会在下一次作业中要求你通过制作分级统计图来改进它。）

```python
[25]: cg = c.groupby('country')[c.columns[3:]].sum()
cg['Lat'] = c.groupby('country')['Lat'].mean()
cg['Long'] = c.groupby('country')['Long'].mean()
```

这个新创建的数据框没有GeoSeries。我们使用纬度和经度信息来创建点几何图形。有了这些信息，我们可以创建一个GeoDataFrame。

```python
[26]: geo = gpd.points_from_xy(cg['Long'], cg['Lat'])
c_aea_geo = [aea.project_geometry(ii) for ii in geo]
cg = gpd.GeoDataFrame(cg, geometry=c_aea_geo, crs=aea.proj4_init)
```

现在，在cg中，我们有一个GeoDataFrame对象，它应该知道如何将其数据列绘制到数据在全球上的相应位置。

```python
[27]: def covidworldmap(date):
    fig, ax = plt.subplots(figsize=(12, 10))
    # 将世界地图放在坐标轴上
    w = gpd.GeoDataFrame(world, geometry=aea_geo, crs=aea.proj4_init)
    w.plot(ax=ax, color='midnightblue', edgecolor='darkslategray')
    ax.set_facecolor('dimgrey')
    mx = cg.iloc[:, :-3].max().max()    # 获取数据中的最大值
    # 设置标记大小，对于病例数 > 1000 的设置最小标记大小
    msz = 500 * np.where(cg[date]-1000, np.maximum(cg[date]/mx, 0.001), 0)
    cg.plot(ax=ax, cmap='Wistia', markersize=msz, alpha=0.5)
    ax.set_xticks([])    # 移除坐标轴刻度
    ax.set_yticks([]);
```

```python
[28]: covidworldmap('5/5/20')
```

# XIII 赌徒破产问题

赌徒 $G$ 在赌场的桌面游戏中以两枚筹码开局，并承诺一旦再赢到8枚筹码就退出。在每局游戏中，$G$ 可能赢一枚筹码或输一枚筹码，概率分别为 $p$ 和 $1-p$（与过去的游戏历史独立）。$G$ 在反复游戏中累积到总共10枚筹码，且在此过程中未破产的概率是多少？破产状态是指 $G$ 没有筹码且无法再继续游戏的状态。$G$ 在试图达到10枚筹码的过程中破产的概率是多少？

本活动的目标是向你介绍马尔可夫链这一丰富主题，并在此过程中让你熟悉图、随机游走和随机矩阵，以赌徒 $G$ 作为入门示例。由于概率课程并非本课程的先修要求，我将尝试以通俗的方式呈现结果，不进行证明，并提前向在座的概率学家们致歉。你将在下文看到的两个定理是使用概率工具证明的（例如，参见 [S]），这些内容通常出现在统计学课程中。在下一次活动中，我将把这些内容与其他领域的材料联系起来。

## XIII.1 马尔可夫链

马尔可夫链是一种抽象模型，用于描述系统根据给定概率从当前状态转移到下一状态的过程。由于其广泛的适用性，它已被证明是统计学中一个强大的工具。具体来说，给定

-   一组*状态* $S = \{S_0, S_1, \dots\}$，
-   以及一组数字 $0 \le p_{ij} \le 1$，

一个*马尔可夫链*是一个序列，其元素取自 $S$，使得从状态 $S_i$ 转移到 $S_j$ 的概率为 $p_{ij}$。数字 $p_{ij}$ 被称为*转移概率*。状态和转移概率通常用这样的图来表示：

考虑马尔可夫链时的假设是，系统必须从一个状态转移到另一个状态（下一个状态可以与当前状态相同），并且下一个状态仅由当前状态的转移概率决定（而非由先前状态决定）。后者被称为*无记忆性*或马尔可夫性质。前者意味着系统从当前状态转移出去的概率为1，因此对于任意 $i$，

$$\sum_j p_{ij} = 1.$$

注意，上面的求和可能是有限的或无限的：如果状态集是有限集，例如 $S = \{S_0, S_1, \dots, S_N\}$，那么上述求和从 $j = 0, 1$ 到 $N$；否则，求和应视为无限求和。无论状态集 $S$ 是否有限，马尔可夫链本身都被视为一个无限序列。

（可选说明：以下是使用条件概率符号 $\Pr(A|B)$ 的形式化定义。一个从状态集 $S = \{S_0, S_1, \dots\}$ 取值的随机序列 $X_n$ 被称为马尔可夫链，如果对于任意状态子集 $S_i, S_j, S_{k_0}, S_{k_1}, \dots, S_{k_{n-1}} \in S$，

$$\Pr(X_{n+1} = S_j | X_n = S_i)$$
$$= \Pr(X_{n+1} = S_j | X_n = S_i, X_{n-1} = S_{k_{n-1}}, X_{n-2} = S_{k_{n-2}}, \dots, X_0 = S_{k_0})$$
$$= p_{ij}.$$

我们始终只考虑所谓的*时间齐次*马尔可夫链，其中概率 $p_{ij}$ 与“时间”步 $n$ 无关。）

为了将其与随机游走的概念联系起来，让我们首先介绍图。

## XIII.2 图

在数学中，我们经常使用“图”这个词，其含义与函数的图形或绘图完全不同。

一个*图* $(V, E)$ 是由 $n$ 个*顶点*组成的集合 $V$，以及连接（某些）顶点的 $m$ 条*边*组成的集合 $E$。虽然顶点通常被描绘为点，但从技术上讲，它们可以是任何可以归入集合 $V$ 的事物，例如，

-   人、标签、公司、发电站、城市等。

边通常被描绘为连接两个代表顶点的点的线段（或曲线），但从技术上讲，它们只是从 $V$ 中“选择两个顶点”（不一定不同），例如，对应于上面列出的顶点示例，一条边可以表示

-   友谊、相似性、衍生公司、电线、道路等。

当上述“选择两个顶点”变为有序元组时，形成边的两个顶点选择的顺序就变得重要了，即边具有方向。因此，从顶点 $v_i$ 到顶点 $v_j$ 的有向边是元组 $(v_i, v_j)$。如果 $E$ 中的所有边都是有向的，则该图被称为*有向图*或*有向图*。如果一个非负数（*权重*）与有向图的每条边相关联，那么我们称该图为*加权有向图*。

Python 没有内置图数据结构。在你开始认为这与 Python 的“自带电池”哲学相悖之前，让我打断一下。Python 的内置字典数据结构可以非常清晰地封装一个图。这是一个顶点为 a, b, c, d 的图的示例：

```python
[1]: gd = {'a': ['b', 'd'],
        'b': ['c', 'd', 'a'] }
```

你可以使用字典的字典来包含更多的边属性，例如分配名称/标签，或者更重要的是，权重以获得加权有向图。

```python
[2]: gd = {'a': {'b': {'weight': 0.1},
              'd': {'weight': 0.8}},
        'b': {'d': {'weight': 0.5},
              'c': {'weight': 0.5}}
       }
```

虽然我们现在使用 Python 字典拥有了图数据结构，但要使其有用，我们必须在其上实现各种图算法。值得庆幸的是，有许多 Python 包实现了图算法。让我们选择一个名为 NetworkX 的包作为示例。请在执行下一个代码单元之前安装它。NetworkX 允许我们将上述字典传递给其有向图构造函数。

```python
[3]: import networkx as nx

     g = nx.DiGraph(gd)    # dictionary to graph
```

现在 g 是一个 DiGraph 对象，具有许多方法。要查看连接到顶点 a 的所有边，提供了字典类型的访问方式。我们可以用它来仔细检查对象是否按预期构建。

```python
[4]: g['a']
```

[4]: AtlasView({'b': {'weight': 0.1}, 'd': {'weight': 0.8}})

你可以使用 NetworkX 的功能（底层使用 matplotlib）绘制此图。

```python
[5]: import matplotlib.pyplot as plt
     %matplotlib inline

     def plot_gph(g):
         pos = nx.spectral_layout(g)
         nx.draw(g, pos, with_labels=True, node_color='orange')
         labels = nx.get_edge_attributes(g, 'weight')
         nx.draw_networkx_edge_labels(g, pos, edge_labels=labels);

     plot_gph(g)
```

## XIII.3 随机游走

考虑一个加权有向图 $(V, E)$，其中与有向边 $e = (v_i, v_j)$ 相关联的权重是一个数字 $0 < p_{ij} \leq 1$。让我们将这些数字扩展到每一对顶点 $v_i$ 和 $v_j$，使得如果 $(v_i, v_j)$ 不是图的边，则 $p_{ij} = 0$。让我们将自己限制在以下场景中：

$$\sum_j p_{ij} = 1$$

对于任意 $i$。

在此类有向图上的*随机游走*是 $V$ 中顶点的一个序列，其随机生成方式如下。假设序列的第 $n$ 个元素是 $V$ 中的第 $i$ 个顶点 $v_i$。然后，以概率 $p_{ij}$ 选择其一条出边 $(v_i, v_j)$，并将随机游走序列的第 $(n + 1)$ 个元素设置为 $v_j$。一旦选择了起始顶点，重复此过程即可获得完整的随机游走。

## XIII.4 概念等价性

有三种等价的方式来看待本质上相同的概念：

-   状态的概率性转移，
-   有向图中顶点到顶点的概率性移动，或
-   行和为1的非负矩阵。

给定一个加权有向图上的随机游走，它生成的序列是一个马尔可夫链。确实，有向图的边权重给出了转移概率。图顶点构成了马尔可夫链的状态。反过来，给定一个马尔可夫链，存在一个对应的随机游走。我们首先使用马尔可夫链状态作为图顶点生成一个有向图。正的转移概率指示图中应该存在哪些有向边以及它们的边权重应该是多少。马尔可夫链的状态序列现在可以被识别为该有向图上随机游走生成的顶点序列。这种等价性甚至在我们上面的第一张图中就显露出来了，我们在其中用图说明了马尔可夫链。

要理解为什么第三个概念是等价的，只需注意指定马尔可夫链或随机游走的所有信息都封装在一个数学对象，即矩阵 $P$，其第 $(i,j)$ 个元素为 $p_{ij}$。这个概率矩阵被称为*转移矩阵*（有时也称为*随机矩阵*），只要其行和为1，它就可以与马尔可夫链或随机游走相关联。

下面是一个转移矩阵的例子。

```python
import numpy as np
np.set_printoptions(suppress=True)

### S0    S1    S2    S3
P = np.array([[0,    0.0,  0.5,  0.5],   # S0
              [1.0,  0.0,  0.0,  0.0],   # S1
              [0.0,  0.0,  0.0,  1.0],   # S2
              [0,    1.0,  0.0,  0.0]])  # S3

### 这里的 S0, S1, S2, S3 是概念性标签，
### 代表马尔可夫链的状态或有向图的顶点
```

**矩阵到有向图** 上述概念上的等价性在图程序中经常被默认使用。例如，在 NetworkX 中，可以很容易地从上述转移矩阵 P 创建一个图，如下所示。

```python
gP = nx.from_numpy_array(P, create_using=nx.DiGraph)

plot_gph(gP)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_123_0.png)

**有向图到矩阵** 当然，我们也可以反向操作。例如，考虑我们之前“手工”创建的小图 g：

```python
plot_gph(g)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_124_0.png)

```python
g.nodes  # 注意顶点的顺序
```

```
NodeView(('a', 'b', 'd', 'c'))
```

这个 NetworkX 对象 g 可以生成图的边权重矩阵。通常将其表示为 scipy 稀疏矩阵，因为预期会有许多零元素（对应于现实大型图中不存在的边）。下面的结果 Pg 是一个稀疏矩阵，我们将其转换为稠密矩阵，仅用于打印。

```python
Pg = nx.convert_matrix.to_scipy_sparse_matrix(g)
Pg.todense()
```

```
matrix([[0. , 0.1, 0.8, 0. ],
        [0. , 0. , 0.5, 0.5],
        [0. , 0. , 0. , 0. ],
        [0. , 0. , 0. , 0. ]])
```

注意矩阵元素与图中边权重的对应关系。该矩阵通常称为加权图的*邻接矩阵*。（注意，许多教科书会将邻接矩阵的元素定义为1（代替上面的非零值），以适应无权重的图。）对于随机游走讨论中的有向图，我们将此邻接矩阵称为*转移矩阵*，如前所述。

## XIII.5 赌徒的例子

让我们回到我们在本活动开始时认识的赌徒 G。我们为 G 构建一个马尔可夫链如下。

设 $S_i$ 为 G 持有 $i$ 个筹码时的游戏状态。在游戏的下一步，G 可能以概率 $p$ 赢得游戏并进入 $S_{i+1}$，或者以概率 $q = 1 - p$ 输掉并进入状态 $S_{i-1}$。G 可能处于的唯一状态是 $S_0, S_1, \dots, S_{10}$。G 作为随机游走者的有向图如下所示。

![](img/05657437dd5f364bae70a1ac707c2a6f_125_0.png)

这里我们还指出了两个额外信息：G 承诺在达到状态 $S_{10}$ 时退出，因此一旦马尔可夫链达到 $S_{10}$，它将永远不会进入任何其他状态。此外，如果 G 的马尔可夫链达到破产状态 $S_0$，那么 G 将无法再玩，因此马尔可夫链也永远不会进入任何其他状态。

让我们看看相应的转移矩阵，假设 $p = 0.4$。

```python
def PforG(p=0.4, N=10):
    q = 1 - p
    P = np.diag(q*np.ones(N), k=-1) + np.diag(p*np.ones(N), k=1)
    P[0, :] = 0
    P[0, 0] = 1
    P[N, :] = 0
    P[N, N] = 1
    return P

PforG(p=0.4)
```

```
array([[1. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. ],
       [0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. ],
       [0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. , 0. , 0. ],
       [0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. , 0. ],
       [0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. ],
       [0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. ],
       [0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. ],
       [0. , 0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. ],
       [0. , 0. , 0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. ],
       [0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4],
       [0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 0. , 1. ]])
```

在开头描述的场景中，G 从 2 个筹码开始，希望达到总共 10 个筹码。这转化为以下问题：上述随机游走进入状态 $S_{10}$ 的概率是多少？事实证明，这类问题在马尔可夫链中经常被问到，其答案是马尔可夫链的一个基本理论结果（见下面的定理）。

## XIII.6 达到一个状态

设 $A$ 和 $B$ 是索引的一个划分，使得状态子集

$$S_A = \{S_i : i \in A\}, \quad S_B = \{S_i : i \in B\}$$

构成马尔可夫链所有状态集合 $S$ 的一个不相交划分。马尔可夫链从状态 $S_i$ 出发，在有限步内达到 $S_A$ 中某个状态（即，如果它曾经命中 $S_A$）的概率称为 $S_A$ 的*命中概率*，记为 $h_i$。当然，如果 $i \in A$，则 $h_i = 1$。不明显的是当链从 $i \in B$ 开始时 $h_i$ 的值。经典的概率论证证明 $h_i$ 值满足下一个定理中的方程组。

**定理 1.** 马尔可夫链中状态子集 $A$ 的命中概率是以下方程组的最小非负解
$$h_i = \sum_j p_{ij}h_j$$
对所有 $i \in B$ 成立，且若 $i \in A$，则 $h_i = 1$。这里最小性意味着如果 $x$ 是另一个解，则对所有 $i$ 有 $x_i \ge h_i$。

导出定理中方程组的推理如下：如果马尔可夫链从状态 $S_i$ 开始，那么在下一步，它可能以概率 $p_{ij}$ 处于任何状态 $S_j$，从那里命中概率为 $h_j$，因此从 $S_i$ 出发的命中概率 $h_i$ 必须是所有 $p_{ij} \times h_j$ 对所有状态 $S_j$ 求和。这个想法可以形式化为定理 1 的证明。让我再强调几点关于定理 1 的注意事项：

-   *第一个平凡解*：从马尔可夫链的定义，回忆
    $$\sum_j p_{ij} = 1.$$
    因此，定理中方程组的一个明显解是
    $$h_i = 1$$
    对所有 $i$ 成立。然而，这个解不一定是定理中提到的*最小*解。

-   *第二个平凡解*：最小非负解明显的一个情况是当 $A$ 满足对所有 $i \in B$ 和 $j \in A$ 有 $p_{ij} = 0$，即当不可能从 $B$ 到达 $A$ 时。那么
    $$h_i = \begin{cases} 1, & i \in A, \\ 0, & i \in B, \end{cases}$$
    显然满足定理中的方程组。由于 $i \in B$ 的 $h_i$ 值无法进一步减小，这就是最小解。

-   将 $h_i$ 收集成向量 $h$，定理中的方程组*几乎*可以写成特征值为 1 的特征值方程，
    $$h = Ph,$$
    但*不完全*是，因为该方程不一定对索引 $i \in A$ 成立。确实，如定理所述，如果 $i \in A$，则 $h_i$ 必须等于 1。

## XIII.7 应用于赌徒 $G$

在上述一般理论中设 $A = \{10\}$ 和 $B = \{0, 1, \dots, 9\}$，我们看到 G 以概率 $h_2$ 获胜。让我们尝试应用定理 1 来计算 $h_2$。

我在这里提出的方法不是标准的，但它的优点是使用了你在先修课程中熟悉的特征向量计算。尽管我在上一节末尾关于特征向量的评论是悲观的，但观察 G 的转移矩阵，我们发现条件 $h_i = 1$（对于 $i \in A$）可以与其余方程合并。确实，因为 $P$ 的最后一行只有一个非零元素（1），

$$h_{10} = \sum_j p_{10,j} h_j$$

成立。因此，在 G 的情况下，$h$ 是定理中方程组的解当且仅当 $h$ 是 $P$ 对应于特征值 1 的非负特征向量，并且缩放以满足 $h_{10} = 1$。（再次警告，对于其他马尔可夫链，这可能发生也可能不发生：见练习。）在 G 的例子中，给我们进一步希望的是我们有一个关键的额外信息：

$$h_0 = 0,$$

即，如果 G 从没有筹码开始，那么 G 无法玩，因此 G 将永远停留在状态 $S_0$。我们可能猜测这个条件将帮助我们过滤掉所有 $h_i = 1$ 的无关的第一个平凡解。

在我们开始计算之前，让我再做一点说明。在 G 的情况下，定理 1 的方程组简化为

$$h_i = p h_{i+1} + (1-p) h_{i-1}$$

对于 $1 \le i \le 9$，以及 $h_0 = 0$ 和 $h_{10} = 1$。你可以在定理的一般框架之外直观地理解这一点。如果 G 从 $i$ 个筹码开始（$1 \le i \le 9$），使得命中 $A$ 的概率为 $h_i$，那么在下一步有两种情况：(a) G 以概率 $p$ 有 $i+1$ 个筹码，或 (b) G 以概率 $1-p$ 有 $i-1$ 个筹码。在情况 (a) 下命中 $A$ 的概率是 $p \times h_{i+1}$，在情况 (b) 下命中 $A$ 的概率是 $q \times h_{i-1}$。因此 $h_i$ 必须等于这两者之和，从而解释了定理的方程 $h_i = p h_{i+1} + (1-p) h_{i-1}$。

现在让我们利用 G 的情况下 $h$ 是 $P$ 对应于特征值 1 的非负特征向量，并且缩放以满足 $h_{10} = 1$ 这一知识来计算 $h_i$。

```python
from numpy.linalg import eig, inv, det

P = PforG(p=0.4)
ew, ev = eig(P)
ew
```

```
array([-0.93184127, -0.79267153, -0.57590958, -0.30277358, -0.,
       0.93184127,  0.79267153,  0.30277358,  0.57590958,  1.,
       1.        ])
```

计算出的 $P$ 的特征值集合中包含 1 *两次*。由于对角化（`eig` 产生的分解）成功，我们知道 $P$ 对应于特征值 1 的特征空间是二维的。*如果*存在满足以下条件的向量 $h$ 在该特征空间中

$$h_0 = 0, \quad h_{10} = 1,$$

那么这样的向量显然满足定理1中的方程组。我们可以在二维空间中通过算法寻找满足这两个条件的特征向量：这是一个包含两个方程和两个未知数的方程组，其形式如下：

$$Mc = \begin{bmatrix} 0 \\ 1 \end{bmatrix}.$$

```python
[13]: H = ev[:, abs(ew - 1) < 1e-15]    # 特征值为1的特征向量
M = np.array([H[0, :], H[-1, :]])  # 两个条件构成的矩阵
det(M)
```

[13]: 0.2825542003687932

非零的行列式意味着 $M$ 是可逆的。这意味着存在唯一的解 $c$，因此在特征空间中存在一个*唯一的*向量同时满足这两个条件，可以立即计算如下。

```python
[14]: def Gchances(p=0.4, N=10):
    P = PforG(p, N)
    ew, ev = eig(P)
    H = ev[:, abs(ew - 1) < 1e-15]
    M = np.array([H[0, :], H[-1, :]])
    c = inv(M) @ np.array([0, 1])
    return H @ c
```

```python
[15]: h = Gchances(p=0.4)
h
```

[15]: array([0.        , 0.00882378, 0.02205946, 0.04191297, 0.07169324,
       0.11636364, 0.18336924, 0.28387764, 0.43464024, 0.66078414,
       1.        ])

上述唯一性的意义在于，我们不再需要检查这个 $\mathbf{h}$ 是否是定理1的*最小非负*解，因为我们没有更多的自由度来进一步减小上述非负分量。

我们刚刚解决了开头提出的 $G$ 的问题。

上面输出的答案 $\mathbf{h}$ 告诉我们，*当 $p = 0.4$ 时，$G$ 从2个筹码开始累积到10个筹码的概率是 $\mathbf{h}[2]$，其值约为0.022*。

这是一个糟糕的概率！我们是不是搞错了？我们一开始假设赌场给 $G$ *几乎*公平的赢面，概率为 $p = 0.4$，这非常接近完全公平的 $p = 0.5$（我们怀疑没有赌场会给出这个概率）。然而，根据我们的计算，$G$ 带着10个筹码离开的机会远小于 $p$。事实上，观察 $\mathbf{h}$ 中大于0.5的打印条目，我们发现只有当 $G$ 从9个筹码开始时，才有超过50%的机会赢得10个筹码！

## XIII.8 交叉验证

我们上面得到的答案是正确的，即使它不直观。事实上，这是被称为**赌徒破产**现象的一种体现。我们如何能对上述答案进行双重验证呢？一种双重验证的方法是下面可选练习中描述的解析技术。

可选练习：以封闭形式求解定理1的方程，得出结论：当 $p \neq q$ 时，$G$ 从 *i* 个筹码开始赢得10个筹码的概率为

$$h_i = \frac{1 - (q/p)^i}{1 - (q/p)^{10}}$$

我将省略更多关于这种解析验证方法的细节，因为本课程旨在学习计算思维。相反，让我们考虑另一种计算方法。

为了让计算机交叉验证答案，我们设计一个完全不同的算法，其输出“应该”近似于正确结果。也就是说，我们模拟大量的赌博，获得结果的统计数据，然后交叉验证 $G$ 赢钱的频率。（这“应该”给出正确的概率与大数定律有关。）

这里有一种使用Python内置的 `random` 模块（并使用 [0,1] 上的均匀分布）来实现多次赌博（每次赌博是一系列游戏，直到 $G$ 达到 $S_0$ 或 $S_{10}$）的简单方法。

```python
[16]: from random import uniform

def gamble(init=2, p=0.4, win=10, n=10000):
    """让 G 赌博 "n" 次，从 "init" 个筹码开始。"""
    wl = np.zeros(n)   # 在这里标记每次赌博 i 的输赢
    for i in range(n):
        chips = init
        while chips:
            if uniform(0, 1) > p:  # 输掉游戏
                chips -= 1
            else:                  # 赢得游戏
                chips += 1
            if chips == win:       # 达到想要的赢钱数
                wl[i] = 1
                break
    return wl
```

```python
[17]: n = 500000
wl = gamble(n=n)
print('赢的赌博比例:', np.count_nonzero(wl) / n)
```

赢的赌博比例: 0.02191

输出的数字与之前得到的 h[2] 非常接近。确实，随着赌博次数的增加，它会更接近 h[2]。既然我们对使用特征值求解器计算出的答案建立了更多信心，让我们继续更仔细地检查 h 的所有分量。

## XIII.9 赌徒破产

通过条形图可视化 h，我们发现 $G$ 计算出的赢钱概率似乎随着起始筹码数的减少而呈指数级下降。

```python
[18]: plt.bar(range(len(h)), h)
plt.title('$G$ 赢得10个筹码的概率');
plt.xlabel('起始筹码数'); plt.ylabel('概率');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_130_0.png)

由于 $G$ 要么赢了退出，要么破产变成0个筹码（不会同时发生），所以 $G$ 破产的概率是 $1 - h_i$。

```python
[19]: plt.bar(range(len(h)), 1-h, color='red')
plt.title('$G$ 破产的概率');
plt.xlabel('起始筹码数'); plt.ylabel('概率');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_131_0.png)

这例证了*赌徒破产*的概念：在一个有偏的游戏中（其中 $p < 1/2$），对于大多数起始值，$G$ 破产的概率可能远高于“直觉”上的 $1 - p$。

请注意，如果所有游戏都是无偏的，即 $p = 1/2$，那么我们会得到下面的线性图，这或许比无偏的情况更符合直觉。

```python
[20]: plt.bar(range(len(h)), Gchances(p=0.5, N=10))
plt.title('$G$ 在无偏游戏中赢得10个筹码的概率');
plt.xlabel('起始筹码数'); plt.ylabel('概率');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_131_1.png)

## XIII.10 吸收马尔可夫链

为了完整地讨论命中概率，我应该告诉你，在某些情况下，还有另一种更简单的方法来通过算法计算 $h_i$。

在 $G$ 的马尔可夫链例子中，我们能够从特征空间中唯一地提取出定理1的最小非负解。解的唯一表示构成了很好的算法处方。有一类马尔可夫链，我们总是可以通过唯一的表示找到某些命中概率，我们甚至不需要为它计算特征空间：我们只需要解一个线性方程组。这是下一个定理（下面的定理2）的主题，同样使用基本概率方法证明。

马尔可夫链的一个状态 $S_i$ 被称为*吸收状态*，如果 $p_{ii} = 1$。显然，一旦链到达一个吸收状态，它就永远无法转换到任何其他状态。

*吸收马尔可夫链*是一个至少有一个吸收状态，并且从任何状态到吸收状态都有由有向边组成的路径的马尔可夫链。

像之前一样，使用索引集 $A$ 和 $B$ 对吸收马尔可夫链中的状态进行划分，只是现在 $A$ 表示所有吸收状态的索引（而 $B$ 表示剩余的状态）。那么转移矩阵的以下划分既易于概念化，又易于使用 numpy 的切片操作实现：

$$P = \begin{bmatrix} P_{AA} & P_{AB} \\ P_{BA} & P_{BB} \end{bmatrix}$$

注意 $P_{AA}$ 是单位矩阵，$P_{AB}$ 是零矩阵，因为对于所有 $i \in A$，$p_{ii} = 1$。

*例子：* 赌徒 $G$ 有两个吸收状态 $S_0$ 和 $S_{10}$，$G$ 的马尔可夫链是一个吸收马尔可夫链。设 $A = \{0, 10\}$，$B = \{1, \dots, 9\}$，上述划分的块在此情况下如下：

```python
A = [0, 10]
B = range(1, 10)
P = PforG()
PAA = P[np.ix_(A, A)]
PBA = P[np.ix_(B, A)]
PBB = P[np.ix_(B, B)]
```

```python
PBA
```

```python
array([[0.6, 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0. ],
       [0. , 0.4]])
```

```python
PBB
```

```python
array([[0. , 0.4, 0. , 0. , 0. , 0. , 0. , 0. , 0. ],
       [0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. , 0. ],
       [0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. , 0. ],
       [0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. , 0. ],
       [0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. , 0. ],
       [0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. , 0. ],
       [0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4, 0. ],
       [0. , 0. , 0. , 0. , 0. , 0. , 0.6, 0. , 0.4],
       [0. , 0. , 0. , 0. , 0. , 0. , 0. , 0.6, 0. ]])
```

## XIII.11 贪婪的赌徒

让我们以*赌徒破产*概念的另一种表现形式来结束，当你提出以下问题时就会出现这种情况。如果$G$变得贪婪，并违背了在达到10个筹码时退出的承诺，会发生什么？换句话说，$G$将继续进行无限多局游戏，除非中途破产。$G$破产的概率是多少？

这等同于考虑我们之前设定中的$N = \infty$情况。这种情况导致了无限的状态集。定理1同时适用于有限和无限的状态集，但我们只能模拟具有有限状态数的马尔可夫链。尽管如此，我们当然可以应用定理2来计算越来越大的$N$的命中概率，并感受当$N = \infty$时可能发生的情况。

但首先，我们必须改进我们的代码以处理大的$N$。我们使用scipy的稀疏工具来重建矩阵并提高效率。

```python
from scipy.sparse import diags, eye
from scipy.sparse.linalg import spsolve
```

```python
def sparseGmats(p=0.4, N=10000):
    """ Return I - PBB and PBA as sparse matrices """
    q = 1 - p
    # Note that the first and last row of P are not accurate
    # in this construction, but we're going to trim them away:
    P = diags(q*np.ones(N), offsets=-1, shape=(N+1, N+1)) \
        + diags(p*np.ones(N), offsets=1, shape=(N+1, N+1))
    A = [0, N]
    B = range(1, N)
    I_PBB = (eye(N-1) - P[np.ix_(B, B)]).tocsc()
    PBA = P[np.ix_(B, A)].tocsc()
    return I_PBB, PBA

def ruinG(p=0.4, N=10000):
    """ Given that the winning probability of each game is "p",
    compute the probability of G's ruin for each starting state """
    I_PBB, PBA = sparseGmats(p, N)
    return spsolve(I_PBB, PBA[:, 0])
```

```python
ruinG(N=10)
```

```
array([0.99117622, 0.97794054, 0.95808703, 0.92830676, 0.88363636,
       0.81663076, 0.71612236, 0.56535976, 0.33921586])
```

在验证了对于$N = 10$的情况，我们得到了相同的结果后，我们继续检查更高的$N$值。一种快速可视化结果h值的方法是绘制它们随起始状态变化的图。

```python
fig = plt.figure()
ax = plt.gca()
```

```python
hs = ruinG(N=20)
ax.plot(hs[:21], 'r-', label='N=20')

hs = ruinG(N=30)
ax.plot(hs, 'r:', label='N=30')

hs = ruinG(N=40)
ax.plot(hs, 'r-.', label='N=40')

ax.set_ylabel('Probability of $G$\'s ruin')
ax.set_xlabel('Starting state index')
ax.legend();
```

![](img/05657437dd5f364bae70a1ac707c2a6f_135_0.png)

显然，随着$N$的增加，我们看到对于更大范围的起始索引，$G$几乎没有逃脱破产的机会。

对于一个特定情况，假设$G$最多只能以20个筹码开始，但愿意玩$N$局游戏，且$N$越来越大。那么我们计算$G$的*最小破产概率*，即在所有可能的起始值中，$G$破产的最低概率，即

$$\min_{i=0,\dots,20} h_i.$$

让我们研究这个最小值如何随$N$变化。

```python
def least_ruin_prob(p=0.4, N0=20, dbl=11):
    """ Compute least ruin probability starting with N="N0" and
    recompute "dbl" times, doubling N each time. """
    
    for i in range(dbl):
        print('N = %5d,  least ruin probability = %5.4f'
              %(N0*2**i,  min(ruinG(p=p, N=N0*2**i)[:21])))
```

```python
least_ruin_prob(p=0.4, dbl=7)
```

```
N =    20,  least ruin probability = 0.3334
N =    40,  least ruin probability = 0.9995
N =    80,  least ruin probability = 1.0000
N =   160,  least ruin probability = 1.0000
N =   320,  least ruin probability = 1.0000
N =   640,  least ruin probability = 1.0000
N =  1280,  least ruin probability = 1.0000
```

显然，当$N \to \infty$时，$G$*必然破产*，即概率为1。

如果游戏是公平的呢？上述结果是在$p = 0.4$的情况下得出的。用*公平*的概率$p = 0.5$重新运行代码，我们再次观察到收敛，尽管更慢，但最终仍不可避免。

```python
least_ruin_prob(p=0.5, dbl=11)
```

```
N =    20,  least ruin probability = 0.0500
N =    40,  least ruin probability = 0.4750
N =    80,  least ruin probability = 0.7375
N =   160,  least ruin probability = 0.8687
N =   320,  least ruin probability = 0.9344
N =   640,  least ruin probability = 0.9672
N =  1280,  least ruin probability = 0.9836
N =  2560,  least ruin probability = 0.9918
N =  5120,  least ruin probability = 0.9959
N = 10240,  least ruin probability = 0.9979
N = 20480,  least ruin probability = 0.9990
```

这个输出所说明的，通常被认为是*赌徒破产*概念的另一种、或许更强烈的表现形式：*即使游戏是公平的*，如果$G$永远玩下去，也必然破产。

# 谷歌的PageRank

2020年5月13日

在互联网历史上，一系列提出*PageRank*的论文具有影响力，特别是1998年由两位研究生谢尔盖·布林和劳伦斯·佩奇（现在更广为人知的是谷歌联合创始人）撰写的一篇论文。他们提出了一种客观指标来对用户的互联网搜索结果进行排序。对于那些不记得的人来说，确实有一段时间，“垃圾结果常常淹没了用户感兴趣的所有结果”，这是论文中的原话。当然，搜索引擎现在处于竞争激烈的商业世界中，谷歌和其他公司用于对其搜索结果排名的算法目前并非公开知识。但PageRank的概念现在已常规性地应用于谷歌之外，不仅应用于互联网，还应用于图和网络上的一般数据。它作为一个自动工具，用于对任何类似互联网的巨型网络中各部分的相对重要性进行排序。

我们将网络（互联网）视为一个有向图。每个互联网位置（一个网页）是图的一个顶点。从一个网页到另一个网页的超链接是图的一条有向边。从这个角度来看，布林和佩奇的核心思想是利用“网络的链接结构来计算每个网页的质量排名”。

为了介绍PageRank，我们将基于之前对马尔可夫链（来自赌徒破产）的讨论，那完全是*统计*或概率视角的。下面，我们将联系到Perron和Frobenius的定理，这些结果通常是在*数学*课程中学习的。当然，所有这些都有助于我们理解PageRank的有效性，这是一个在近几十年进入*计算机科学*课程的主题。综合来看，我们得到了一个来自*计算机科学*、*数学*和*统计学*不同领域的思想有利融合的例子。

## XIV.1 图上的概率分布

在整个讨论中，我们考虑一个具有顶点$V_1, \dots, V_N$的有向图，它与一个具有$N \times N$随机矩阵$P = (p_{ij})$的马尔可夫链相关联。我们考虑这个有向图上的一个随机游走者，我们称之为$W$。随机游走者$W$是一个“随机存在”。我们无法知道$W$在图上的确切位置；我们只知道$W$的位置由图上的一个概率分布决定。

一个*概率向量*是一个向量$x \in \mathbb{R}^N$，其分量$x_i$满足

$$0 \le x_i \le 1, \quad \sum_{i=1}^N x_i = 1.$$

这样的向量表示图顶点上的一个概率分布。我们可以将$x_i$视为系统处于状态$V_i$的概率。或者，我们可以将$x_i$视为在有向图顶点$V_i$找到随机游走者$W$的概率。

当 $W$ 移动一步时，在图上找到 $W$ 的概率如何变化？换一种方式来问同样的问题：如果 $x_i$ 是马尔可夫链处于状态 $V_i$ 的概率，那么马尔可夫链的下一个状态是 $V_j$ 的概率是多少？由于从 $V_k$ 到达 $V_j$ 的概率是 $p_{kj}$，并且前一个状态是 $V_k$ 的概率是 $x_k$，我们得出答案应该是所有前一个状态 $V_k$ 的 $p_{kj} \times x_k$ 之和。换句话说，下一个状态是 $V_j$ 的概率等于

$$\sum_{k=1}^N p_{kj}x_k,$$

这正是 $P^t x$ 的第 $j$ 个分量。这个论证可以形式化，从而得到以下基本结果。

**定理 1.** 在一个具有随机矩阵 $P$ 的有向图上，随机游走的概率分布在每一步从 $x$ 变为 $P^t x$（其中 $P^t$ 表示 $P$ 的转置）。

请注意，如果 $x$ 是一个概率向量，$P$ 是一个转移矩阵，那么 $P^t x$ 保证（练习！）会是一个概率向量。

## XIV.2 平稳分布

我们刚刚看到，随着随机游走的进行，初始概率分布 $x$ 按如下方式变化：

$$x, \quad P^t x, \quad (P^t)^2 x, \quad (P^t)^3 x, \quad \ldots$$

假设这个序列收敛到一个极限向量 $s$。那么，如果再对这个极限施加一次 $P^t$，它显然不应该改变，即它应该满足

$$P^t s = s.$$

任何满足 $P^t s = s$ 的概率向量 $s$ 被称为随机游走的*平稳分布*（或*平稳概率向量*或*平衡态*）。请注意，平稳概率向量总是 $P^t$ 对应于特征值 1 的一个特征向量。还要注意，如果极限存在，它*独立于初始分布 $x$*。

对于随机游走者 $W$，如果上述序列的极限存在，那么平稳分布可以用来识别图中那些在长期内找到 $W$ 的概率较高的顶点。

```python
import numpy as np
from numpy.linalg import eig, matrix_power, norm
```

### 示例 A

```python
PA = np.array([[1/2, 1/4, 1/4],
               [1/3, 1/3, 1/3],
               [1/3, 1/3, 1/3]])
```

对于这个马尔可夫链，概率分布序列 $x$, $P^t x$, $(P^t)^2 x$, $(P^t)^3 x$, $\ldots$ 是否收敛？为了回答这个问题，让我们计算矩阵幂 $(P^t)^n$ 并计算连续差值的 Frobenius 范数，

$\|(P^t)^{n+1} - (P^t)^n\|_F$。

如果这个值趋近于 0，那么我们就得到了收敛的数值指示。

```python
[norm(matrix_power(PA.T, n+1) - matrix_power(PA.T, n), 'fro') for n in range(1, 20)]
```

```
[0.1402709019216955,
 0.023378483653615948,
 0.0038964139422693537,
 0.0006494023237115095,
 0.00010823372061852081,
 1.80389534364696e-05,
 3.0064922394683963e-06,
 5.010820398912459e-07,
 8.351367329688623e-08,
 1.3918945514670359e-08,
 2.3198243477163972e-09,
 3.86637279525466e-10,
 6.44396235375308e-11,
 1.073992260029489e-11,
 1.789976112476022e-12,
 2.9830188647232445e-13,
 4.977570743895776e-14,
 8.26743511340278e-15,
 1.343782689223772e-15]
```

这表明收敛。让我们验证收敛确实发生到一个平稳分布 $s$，它是 $P^t$ 的一个特征向量。

```python
ew, ev = eig(PA.T)
ew
```

```
array([0.16666667, 1.        , 0.        ])
```

```python
v = ev[:, abs(ew-1) < 1.e-14]; print(v)
```

```
[[0.68599434]
 [0.51449576]
 [0.51449576]]
```

这是对应于特征值 1 的特征向量。为了使其成为一个概率分布，让我们通过求和进行归一化。

```python
sA = v / v.sum()
sA
```

```
array([[0.4],
       [0.3],
       [0.3]])
```

这是此示例的平稳分布 $s$。为了看到相同的向量作为 $(P^t)^n$ 的极限被获得，我们只需将矩阵提升到一个大的幂次并检查结果：

```python
matrix_power(PA.T, 1000)
```

```
array([[0.4, 0.4, 0.4],
       [0.3, 0.3, 0.3],
       [0.3, 0.3, 0.3]])
```

$s$ 的值表明，随机游走者 $W$ 在极限情况下，处于状态 $V_0$ 的概率（0.4）高于其他两个状态（0.3）。

### 示例 B

```python
PB = np.array([[0, 1/3, 1/3, 1/3],
               [0.9, 0, 0, 0.1],
               [0.9, 0.1, 0, 0],
               [0.9, 0, 0.1, 0]])
```

```python
ew, ev = eig(PB.T); print(ew)
```

```
[-0.9 +0.j          1. +0.j         -0.05+0.08660254j -0.05-0.08660254j]
```

```python
### 平稳分布：
v = ev[:, abs(ew-1) < 1.e-14];
sB = v.real / sum(v.real); print(sB)
```

```
[[0.47368421]
 [0.1754386 ]
 [0.1754386 ]
 [0.1754386 ]]
```

在这个例子中，幂次收敛到平稳分布，但比示例 A 慢。我们通过取比之前更高的幂次来发现这一点：

```python
[norm(matrix_power(PB.T, n) - sB, 'fro') for n in range(300, 305)]
```

```
[2.0819420081737047e-14,
 1.9224558387957245e-14,
 1.6814381771214046e-14,
 1.558237665379239e-14,
 1.3619335994971806e-14]
```

### 示例 C

```python
PC = np.array([[0, 1, 0],
               [0, 0, 1],
               [1, 0, 0]])
```

```python
ew, ev = eig(PC.T); print(ew)
```

```
[-0.5+0.8660254j -0.5-0.8660254j  1. +0.j       ]
```

```python
### 平稳分布：
v = ev[:, abs(ew-1) < 1.e-14].real; sC = v/v.sum(); print(sC)
```

```
[[0.33333333]
 [0.33333333]
 [0.33333333]]
```

在这个例子中，我们没有看到幂次 $P^t$ 收敛到上述平稳分布。似乎没有收敛到任何东西：

```python
[norm(matrix_power(PC.T, n+1) - matrix_power(PC.T, n)) for n in range(100, 105)]
```

```
[2.449489742783178,
 2.449489742783178,
 2.449489742783178,
 2.449489742783178,
 2.449489742783178]
```

这些数字显然没有趋近于零，这是不收敛的迹象。事实上，这里的转移矩阵使得它的所有幂次在三个矩阵 $P^t$, $(P^t)^2$ 和 $(P^t)^3$ 之间循环，从而阻止了收敛！

```python
[print('The %dth power:\n'%i, matrix_power(PC.T, i)) for i in range(300, 306)];
```

```
The 300th power:
 [[1 0 0]
 [0 1 0]
 [0 0 1]]
The 301th power:
 [[0 0 1]
 [1 0 0]
 [0 1 0]]
The 302th power:
 [[0 1 0]
 [0 0 1]
 [1 0 0]]
The 303th power:
 [[1 0 0]
 [0 1 0]
 [0 0 1]]
The 304th power:
 [[0 0 1]
 [1 0 0]
 [0 1 0]]
The 305th power:
 [[0 1 0]
 [0 0 1]
 [1 0 0]]
```

| 示例 A | 示例 B | 示例 C |
| :--- | :--- | :--- |
| ![示例 A 图](image_a) | ![示例 B 图](image_b) | ![示例 C 图](image_c) |
| 收敛：<br>$\lim_{n\to\infty} (P^t)^n x = s$ | 收敛：<br>$\lim_{n\to\infty} (P^t)^n x = s$ | 不收敛：<br>$\lim_{n\to\infty} (P^t)^n$ 不存在 |
| 平稳分布：<br>$s = \begin{bmatrix} 0.4 \\ 0.3 \\ 0.3 \end{bmatrix}$ | 平稳分布：<br>$s = \begin{bmatrix} 0.474 \\ 0.175 \\ 0.175 \\ 0.175 \end{bmatrix}$ | 平稳分布：<br>$s = \begin{bmatrix} 1/3 \\ 1/3 \\ 1/3 \end{bmatrix}$ |

**三个示例的总结：** 注意将 $s_i$ 的值与顶点 $V_i$ 关联起来，如何产生与我们关于在长期内何处找到随机游走者的直觉相匹配的结果。示例 A 中的收敛是我们接下来讨论的佩龙定理的一个推论。

## XIV.3 佩龙定理

以下线性代数中的著名结果由奥斯卡·佩龙证明（大约在 Brin 和 Page 的论文之前 90 年）。围绕该定理的研究论文仍在不断发表。该定理适用于任何*正矩阵*：如果一个方阵的所有元素都是正的，则称其为正矩阵。

**定理 2.** 对于任何正矩阵 $A$，以下陈述成立。

- 存在一个正实数 $\mu$ 是 $A$ 的一个特征值，使得 $A$ 的任何其他特征值 $\lambda$ 的绝对值都小于它：$|\lambda| < \mu$。（这个 $\mu$ 被称为 $A$ 的主特征值。）
- 特征值 $\mu$ 的特征空间是一维的，并且包含一个特征向量 $v$，其所有分量 $v_i$ 都是正的。
- 极限 $\lim_{n\to\infty} \frac{1}{\mu^n} A^n$ 存在，并且等于一个矩阵，该矩阵的列都是 $v$ 的标量倍数。

**图形化说明** 如果你从未见过定理1，你可能会感到困惑：为何仅凭正性假设就能得出如此多强有力的结论。我想通过以下一个简单的 $2 \times 2$ 正矩阵的例子，在不写出形式化证明的情况下，让你了解得出这些结论的推理思路。

```python
[17]: A = np.array([[0.1, 0.9],
                  [0.6, 0.4]])
ew, ev = eig(A)
ew
```

```
[17]: array([-0.5,  1.  ])
```

我们看到，在这种情况下，主特征值是1。为了理解为何 $A^n$ 会收敛（如定理所述），让我们看看当我们将 $A$ 乘以 $A$ 时，就 $A = [A_0, A_1]$ 的第一列和第二列（$A_0$ 和 $A_1$）而言会发生什么：

$$A^2 = A[A_0, A_1] = [AA_0, AA_1]$$

当 $A$ 乘以一个正向量时，结果是 $A$ 的列的线性组合，其组合系数为正。这一点最好通过图形来理解。为此，我们在下面定义一个函数，该函数绘制 $A$ 的列（作为两个粗箭头）以及它们之间的区域（一个二维锥体），使用交叉线表示。

使用它，我们可以看到在重复应用 $A$ 时，锥体区域会发生什么变化。

```python
[18]: import matplotlib.pyplot as plt
    %matplotlib inline

    def plotcone(A0, A1, xlim=(0,1.1), ylim=(0,1.), matlabel='$A$',
                 tt='Illustration of convergence of $A^n$'):
        t = np.linspace(0, 3, num=100)
        gridline0 = t[:, np.newaxis] * A0
        gridline1 = t[:, np.newaxis] * A1
        fig = plt.figure(); ax = plt.gca()
        for i in range(20):
            ax.plot(gridline0[:, 0], gridline0[:, 1], 'b')
            ax.plot(gridline1[:, 0], gridline1[:, 1], 'r')
            gridline0 += (1/5) * A1
            gridline1 += (1/5) * A0
        ax.set_xlim(xlim);  ax.set_ylim(ylim)
        ax.set_title(tt)
        a0 = ax.arrow(0, 0, A0[0], A0[1], width=0.05, color='blue', alpha=0.3)
        a1 = ax.arrow(0, 0, A1[0], A1[1], width=0.05, color='red', alpha=0.3)
        plt.legend((a0, a1), ('First column vector of '+matlabel, 'Second
                 column vector of '+matlabel), loc='lower right');
```

```python
[19]: M = A.copy()
    for i in range(5):  # plot the cone between columns for each matrix power
        A0 = M[:, 0]
        A1 = M[:, 1]
        plotcone(A0, A1, matlabel='$A^'+str(i+1)+'$')
        M = M @ A
```

![](img/05657437dd5f364bae70a1ac707c2a6f_144_0.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_144_1.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_144_2.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_145_0.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_145_1.png)

如你所见，重复应用 $A$ 最终会将锥体区域挤压成一个线性区域。被挤压区域的边界上的向量就是 $A^n$ 在 $n \to \infty$ 时的列，因此你刚刚看到了 $A^n$ 极限存在的图示说明，也看到了定理中声称的在极限情况下，各列会变成单个向量的倍数。此外，图中的极限线性区域在进一步应用 $A$ 后应保持不变，因此它必须代表 $A$ 的一个特征空间。还要注意，所有这些都发生在平面的正象限内，因此显然被挤压的线是一个具有正分量的向量 $v$ 的张成空间，所以这应该是定理中提到的正特征向量。

这种挤压现象发生是因为 $A$ 具有正元素。如果 $A$ 有负元素，其列向量之间的区域就不一定会被如此挤压，并且可能四处游走，从而阻止其幂次的收敛。考虑另一个矩阵，其主特征值也是1，但现在有一个负元素，你会得到如下图像：

```python
[20]: B = np.array([[0.1, -1.6],    # change sign of one entry of A to get B
                  [0.6, 0.4]])
    plotcone(B[:,0], B[:,1], xlim=(-2.1, 0.5), ylim=(-1.1, 1.1),
             matlabel='$B$', tt='Noncovergence')
    B = B @ B
    plotcone(B[:,0], B[:,1], xlim=(-2.1, 0.5), ylim=(-1.1, 1.1),
             matlabel='$B^2$', tt='Nonconvergence')
```

![](img/05657437dd5f364bae70a1ac707c2a6f_146_0.png)

![](img/05657437dd5f364bae70a1ac707c2a6f_146_1.png)

随着你取更高的幂次，锥体之间的任何重叠都会消失。
这就完成了我们关于元素正性、矩阵幂次收敛以及通过连续挤压锥体最终捕获正特征向量之间联系的图形化说明。在下一小节中，我们将把佩龙定理应用于转移矩阵，届时我们将更加严谨，但所用的不会超出你线性代数预备知识中已知的内容。

**应用于随机矩阵** 在本小节中，*我们考虑一个马尔可夫链，其转移矩阵 $P = (p_{ij})$ 具有正元素*。因此，存在一个主正特征值 $\mu$ 和一个具有正分量的对应特征向量 $v$：$Pv = \mu v$。将 $v$ 归一化，使其最大分量 $v_i$ 为1，则方程组 $Pv = \mu v$ 的第 $i$ 个方程为

$$\sum_{j=1}^N p_{ij}v_j = \mu v_i = \mu.$$

我们还有

$$\sum_{j=1}^N p_{ij}v_j \leq \sum_{j=1}^N p_{ij} = 1.$$

将这些结合起来，我们得出主特征值满足 $\mu \leq 1$。但任何转移矩阵 $P$ 总是以1为一个特征值。这是因为其行和为1的事实

$$\sum_{j=1}^N p_{ij} = 1$$

可以用矩阵形式重写为

$$P \begin{bmatrix} 1 \\ \vdots \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ \vdots \\ 1 \end{bmatrix}.$$

因此 $\mu$ 必须是1。让我们强调这个结论：

-   $\mu = 1$ 是任何正转移矩阵 $P$ 的主特征值，对应的特征向量是所有分量均为1的向量。

当然，佩龙定理适用于 $P$ 和 $P^t$，因为两者都是正矩阵。由于 $P$ 和 $P^t$ 的特征值相同，我们可以进一步说：

-   $\mu = 1$ 也是 $P^t$ 的主特征值（但 $P^t$ 和 $P$ 对应于特征值1的特征向量可能不同）。

该定理还告诉我们 $(P^t)^n$ 的极限存在。结合我们对平稳分布的讨论，我们得出结论：

-   对于满足 $p_{ij} > 0$ 的马尔可夫链，随机游走的概率分布序列

$$x, \quad P^t x, \quad (P^t)^2 x, \quad (P^t)^3 x, \quad \dots$$

总是收敛的，且极限 $s$ 与初始分布 $x$ 无关。

该定理还告诉我们 $P^n$ 的极限存在，并且极限矩阵的列必须是主特征值特征向量的标量倍数：换句话说，$\lim_{n \to \infty} P^n$ 的列必须是全1向量的标量倍数。另一方面，$(P^t)^n = (P^n)^t$ 的极限的列必须是满足 $P^t s = s$ 的特征向量 $s$ 的倍数，我们之前称之为平稳分布。因此，在确定了行和列之后，我们得出以下结论：

-   $P^n$ 在 $n \to \infty$ 时的极限具有以下形式

$$\lim_{n \to \infty} P^n = \begin{bmatrix} s_1 & s_2 & \dots & s_N \\ s_1 & s_2 & \dots & s_N \\ \vdots & \vdots & & \vdots \\ s_1 & s_2 & \dots & s_N \end{bmatrix}.$$

示例A有一个正转移矩阵。它提供了一个可以验证所有前述陈述的实例。例如，$\lim_{n \to \infty} P^n$ 可以用下面的矩阵近似，该矩阵揭示了上述每行平稳分布的模式。

```python
[21]: matrix_power(PA, 1000) # P^1000 for Example A
```

```
[21]: array([[0.4, 0.3, 0.3],
           [0.4, 0.3, 0.3],
           [0.4, 0.3, 0.3]])
```

```python
[22]: sA # the stationary distribution for Example A
```

```
[22]: array([[0.4],
           [0.3],
           [0.3]])
```

## XIV.4 PageRank

我们现在将定义具有 $N$ 个顶点的（无权）有向图上顶点的 *PageRank*。

1.  首先，如果图中存在从顶点 $v_i$ 到 $v_j$ 的边，则设 $a_{ij} = 1$，否则设 $a_{ij} = 0$。
2.  接下来，令
    $$m_i = \sum_{k=1}^N a_{ik}.$$
    如果 $m_i$ 为0，则第 $i$ 个顶点是一个 *悬挂节点*（没有出边）。定义
    $$w_{ij} = \begin{cases} \frac{a_{ij}}{m_i} & \text{if } m_i > 0, \\ \frac{1}{N} & \text{if } m_i = 0. \end{cases}$$
    这些可以被视为从 $v_i$ 到 $v_j$ 的有向边上的权重（如果边存在；如果不存在，权重为零）。权重 $w_{ij}$ 也可以被看作是为 $v_i$ 的所有出边提供了相等的概率。
3.  现在我们有了一个加权有向图，我们可以将其与一个马尔可夫链联系起来，将转移概率设为 $w_{ij}$，但是等等：如果我们这样做，图上的随机游走者 $W$ 可能会卡在没有出边的顶点或图中的循环里。（在像互联网这样复杂的图上，这肯定会发生。）为了避免这种情况，设置一个 *重启概率* $0 < r \ll 1$，允许 $W$ 从一个顶点跳转到图中的任何其他顶点。（Page称 $1-r$ 为 *阻尼因子*。）
4.  最后，通过以下方式设置马尔可夫链的转移概率
    $$p_{ij} = \frac{r}{N} + (1-r)w_{ij}.$$

> *一个顶点的 PageRank 定义为使用上述 $p_{ij}$ 作为转移概率获得的该顶点处的平稳概率分布值。*

注意，上面定义的转移矩阵 $(p_{ij})$ 是一个正矩阵。因此，由于佩龙定理以及我们之前关于其在随机矩阵上应用的讨论，

## XIV.4 PageRank

概率分布序列

$x, \quad P^t x, \quad (P^t)^2 x, \quad (P^t)^3 x, \quad \dots$

的极限存在，且等于我们刚刚决定称之为 PageRank 的平稳概率分布。特别地，PageRank 与随机游走的初始分布 $x$ 无关。此外，我们也可以将图顶点的 PageRank 理解为一个不知疲倦的随机游走者访问该顶点的极限概率。

以下是一个针对小型图的简单实现，使用了与上文相同的符号 $(a_{ij}, w_{ij}, p_{ij})$。（思考一下，对于像互联网这样的巨型图，需要做哪些改变。我们将在后续练习中讨论大型图。）

```python
def pagerank(a, r):
    """ Return pagerank based on adjacency matrix "a" (square matrix
    of 0s or 1s) and given restart probability "r". Use only for small
    dense numpy matrices a. """

    m = a.sum(axis=1)
    dangling = (m==0)
    m[dangling] = 1

    w = (1 / m[:, np.newaxis]) * a
    w[dangling, :] = 1 / a.shape[0]

    p = (1-r) * w  +  (r / a.shape[0])
    ew, ev = eig(p.T)
    s = ev[:, abs(ew-1) < 1e-15].real
    return  s / s.sum()
```

让我们快速看一个小例子来说明 PageRank。

### 示例 D

```python
### 0  1  2  3  4  5  6  7  8   (上述图的邻接矩阵)
A = np.array([[0, 1, 0, 0, 1, 0, 0, 0, 0],  # 0
              [0, 0, 0, 0, 1, 0, 0, 0, 0],  # 1
              [0, 0, 0, 0, 1, 0, 0, 0, 0],  # 2
              [0, 0, 0, 0, 1, 0, 0, 0, 0],  # 3
              [0, 0, 0, 0, 0, 0, 1, 0, 0],  # 4
              [0, 0, 0, 0, 1, 0, 0, 0, 0],  # 5
              [0, 0, 0, 0, 0, 1, 0, 0, 0],  # 6
              [0, 0, 0, 0, 0, 1, 0, 0, 0],  # 7
              [0, 0, 0, 0, 0, 1, 0, 0, 0]]) # 8
```

```python
pagerank(A, 0.1)
```

```
[25]: array([[0.01111111],
       [0.01611111],
       [0.01111111],
       [0.01111111],
       [0.32328823],
       [0.30297458],
       [0.30207052],
       [0.01111111],
       [0.01111111]])
```

从输出中注意 $V_4$ 的排名最高。一个被许多其他顶点指向的顶点通常会获得更高的 PageRank。同时注意，一个被高排名顶点指向的顶点会继承较高的 PageRank：顶点 $V_6$ 就是这种情况。顶点 $V_5$ 的排名也很高，因为它有自己的顶点簇（$V_6, V_7, V_8$）指向它，其中包含一个高排名顶点 $V_6$。

观察当重启概率降低到 0 时 PageRank 如何变化是很有启发性的：

```python
[26]: pagerank(A, 0.01)
```

```
[26]: array([[0.00111111],
       [0.00166111],
       [0.00111111],
       [0.00111111],
       [0.33239996],
       [0.33019631],
       [0.33018707],
       [0.00111111],
       [0.00111111]])
```

```python
[27]: pagerank(A, 0.0)
```

```
[27]: array([[-0.        ],
       [-0.        ],
       [-0.        ],
       [-0.        ],
       [ 0.33333333],
       [ 0.33333333],
       [ 0.33333333],
       [-0.        ],
       [-0.        ]])
```

这识别出了如果没有重启机制，随机游走者最终会陷入的循环。

**关于互联网搜索结果** 正如我上面提到的，PageRank 是专门为对万维网进行排序而提出的。鉴于我们之前的讨论，当应用于互联网这个巨型图时，一个网页的 PageRank 可以被解释为：一个随机的网络冲浪者（通过超链接从一个页面跳转到另一个页面，无比专注且没有主题偏好）处于该网页的稳态概率。

当用户输入搜索查询时，搜索引擎必须首先能够从其数据库中挖掘出所有与查询相关的网页。（PageRank 对此任务没有帮助。）然后，它必须以某种顺序将这些页面呈现给用户。如果搜索引擎已经计算出了每个网页相对重要性的排名，那么它就可以根据该排名向用户呈现结果。这就是 PageRank 发挥作用的地方。它确实需要搜索引擎求解一个巨大的特征向量（包含数十亿个条目）来计算整个万维网的 PageRank。这个计算结果（无法在用户搜索时实时完成）由搜索引擎存储。存储的排名随后用于对呈现给用户的结果进行排序。有报道称 Google 每年会进行几次这样的计算（但我不知道如何验证这一点）。

## XIV.5 Perron-Frobenius 定理

Georg Frobenius 将 Perron 定理推广到了非负矩阵。Frobenius 的关键发现是，尽管正矩阵的许多优良性质对于一般的非负矩阵不再成立，但对于那些有向图表现出“良好”性质的非负矩阵，这些性质仍然成立。回顾一下，一个 $N \times N$ 矩阵 $A = (a_{ij})$ 的有向图是一个顶点为 $1, 2, \ldots, N$ 的图，当 $a_{ij}$ 非零时，存在一条从顶点 $i$ 到顶点 $j$ 的有向边。这个“良好”性质如下。

如果一个方阵的有向图满足：从任意顶点到任意其他顶点都存在一条由有向边构成的路径，则称该方阵是*不可约的*。

**定理 3.** (Perron-Frobenius) 对于任何元素满足 $a_{ij} \ge 0$（即所有元素非负）的不可约 $N \times N$ 矩阵 $A = (a_{ij})$，以下陈述成立：

- $A$ 的所有特征值的绝对值的最大值 $\mu$ 是 $A$ 的一个特征值。
- 特征值 $\mu$ 的特征空间是一维的，并且包含一个特征向量 $v$，其所有分量 $v_i$ 均为正数。
- 极限 $\lim_{k \to \infty} \frac{1}{k} \sum_{n=0}^{k-1} \frac{1}{\mu^n} A^n$ 存在，并且等于一个矩阵，该矩阵的每一列都是 $v$ 的标量倍数。

注意定理 3 与定理 2 的主要区别：

- 与正矩阵不同，现在可能有多个特征值的绝对值为 $\mu$。
- 与正矩阵不同，我们不能再断言极限 $A^n / \mu^n$ 存在，只能断言 $A^n / \mu^n$ 的平均值的极限存在。

![](img/05657437dd5f364bae70a1ac707c2a6f_152_0.png)

**重新审视示例 B 和 C** 注意，示例 B 和 C 中的马尔可夫链都具有不可约的非负转移矩阵：通过查看每个示例的有向图的先前图形，不可约性是显而易见的。因此，Perron-Frobenius 定理适用于两者。因此，在这两种情况下，我们都可以得出结论：平稳分布 $s$ 是以下平均值的极限

$$\frac{x + P^t x + (P^t)^2 x + \cdots + (P^t)^k x}{k + 1}$$

当 $k \to \infty$ 时，对于任何初始分布 $x$。尽管对于示例 C，$(P^t)^n$ 不收敛，但这些平均值是收敛的。对于示例 B，我们观察到 $(P^t)^n$ 收敛，因此，平均值当然也收敛。

最后，让我就术语说几句。在统计学文献中，如果一个马尔可夫链可以从任何状态在一步或多步内到达任何其他状态，则称其为*遍历马尔可夫链*。换句话说，如果一个马尔可夫链的有向图具有从任何顶点到任何其他顶点的有向边路径，则该马尔可夫链是遍历的。因此，这个概念等价于其转移矩阵是*不可约的*，事实上，一些教材在研究此类马尔可夫链时使用形容词“不可约”而不是“遍历”。在计算机科学和图论中，一个顶点可以通过有向边路径连接的有向图被称为*强连通的*，这是同一概念的又一个名称。在本活动和之前的活动中，我们已经看到几个这样的例子，即本质上相同的概念有不同的名称。虽然名称不统一可能有些麻烦，但一个在不同学科中都显得重要的概念获得不同的名称并不令人惊讶；这甚至可能说明了该概念的普遍性。

# XV 基于回归的监督学习

2020年5月21日

*机器学习*是指构建*数据模型*的数学和统计技术。当一个程序从数据中选择模型或调整可调模型参数以适应观测数据时，就称该程序从数据中“学习”。大致上，机器学习技术可以划分如下：

- *监督学习*：基于带标签的训练数据预测标签的模型
    - *分类*：预测标签为两个或多个离散类别的模型
    - *回归*：预测连续标签的模型
- *无监督学习*：识别未标记数据中结构的模型
    - *聚类*：检测和识别数据中不同组的模型
    - *降维*：识别高维数据中低维结构的模型

在本活动中，我们专注于监督学习。注意监督学习类别中提到的上述两个进一步细分，以下是每个细分中的两个示例，以供进一步定位：

- 分类示例：根据触发词的计数，将电子邮件识别为垃圾邮件或非垃圾邮件（离散标签）。
- 回归示例：根据历史数据预测有轨电车到达车站的时间（连续标签）。

在本活动中，我们将进一步专注于*回归*。回归解决的是一个古老的拟合问题：给定一组数据，找到一条（或一条曲线，或一个曲面，或高维中的超曲面）近似拟合数据的线。这条线的方程，在机器学习语言中，就是数据的“模型”，该模型已被“学习”。然后，该模型可以“预测”值，即原始数据集未覆盖点的“标签”。找到通过给定点集的曲线方程是*插值*问题，这至少可以追溯到牛顿（1675年）。回归中的拟合问题，也至少可以追溯到高斯（1809年），是插值问题的一个宽松版本，因为它不要求曲线通过给定数据点，并且通常更适合处理带噪声的数据。如今，当机器学习以一个成就过人的新贵的傲慢姿态向你走来时，从具有丰富历史的成熟数学技术的角度来看待这个学科已经不流行了。相反，不知何故，将机器学习视为某种新的 AI 奇迹变得更加流行。请不要期待这里有任何奇迹。

## XV.1 线性回归

让我们从你之前见过的线性回归形式开始：给定数据点 $(x_i, f_i), i = 0, 1, \dots, N$，拟合一个线性方程

$$f(x) = a_0 + a_1 x$$

使得拟合误差

$$e = \sum_{i=0}^N |f(x_i) - f_i|^2$$

最小化。由于右边的量是平方和，这被称为*最小二乘*误差。求解这个最小化问题很简单。记

$$Y^{\text{data}} = \begin{bmatrix} f_0 \\ \vdots \\ f_N \end{bmatrix}, \quad Y^{\text{fit}} = \begin{bmatrix} f(x_0) \\ \vdots \\ f(x_N) \end{bmatrix} = \underbrace{\begin{bmatrix} 1 & x_0 \\ \vdots & \vdots \\ 1 & x_N \end{bmatrix}}_{X} \underbrace{\begin{bmatrix} a_0 \\ a_1 \end{bmatrix}}_{a}$$

误差 $e$ 也可以表示为 $e = \|Y^{\text{fit}} - Y^{\text{data}}\|^2 = \|Xa - Y^{\text{data}}\|^2 = (Xa - Y^{\text{data}})^t(Xa - Y^{\text{data}})$。现在，无论是从线性代数还是微积分的角度，都可以得出结论：当

$$a = (X^t X)^{-1} X^t Y^{\text{data}}$$

时，$e$ 被最小化。

这就是线性回归问题的*最小二乘解*。

用机器学习的语言来说，
- $f_i$ 是（连续的）“标签”，
- “模型”是线性公式 $a_0 + a_1 x$，
- “带标签的训练数据”是 $(x_i, f_i)$，而
- “预测值”是 $f(x)$ 在不同 $x$ 值处的取值。

这里有一个例子。

```python
[1]: import numpy as np
from numpy.linalg import inv
%matplotlib inline
import matplotlib.pyplot as plt
rng = np.random.default_rng(123)
```

```python
[2]: x = 5 * rng.random(20)
f = 3 * x + 5 * rng.random(20)
plt.scatter(x, f); plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_155_0.png)

数据呈现线性趋势，因此让我们尝试使用上面推导的线性回归公式来拟合一条直线。

```python
X = np.array([np.ones(len(x)), x]).T
a = inv(X.T @ X) @ X.T @ f
```

```python
x_predict = np.linspace(0, 5, num=100)
f_predict = a[0] + a[1] * x_predict
```

```python
plt.scatter(x, f)
plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
plt.plot(x_predict, f_predict, 'c');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_155_1.png)

为了直观地表示这条直线所最小化的误差，我们可以绘制线段（下面红色的粗线），其平方长度之和就是我们最小化的量：

```python
from matplotlib.collections import LineCollection
fp = X @ a
plt.scatter(x, f)
lc = LineCollection([[(x[i], f[i]), (x[i], fp[i])]
for i in range(len(x))], color='r', linewidth=4, alpha=0.5)
plt.gca().add_collection(lc)
plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
plt.plot(x_predict, f_predict, 'c');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_156_0.png)

让我们保存这些结果以备后续比较。

```python
linear_example = {'data': [x, f], 'model': a}
```

## XV.2 高维情况

线性回归的过程在高维情况下非常相似。为了在 $N + 1$ 个点 $\vec{x}_i$ 上拟合给定的数据 $f_i$，其中每个点都是 $m$ 维的，我们将这些点表示为坐标 $\vec{x}_i = (x_i^{(1)}, x_i^{(2)}, \dots, x_i^{(m)})$。现在的模型是

$$f(x^{(1)}, x^{(2)}, \dots, x^{(m)}) = a_0 + a_1 x^{(1)} + \dots + a_m x^{(m)}.$$

完全相同的代数运算得出*相同的解公式*

$$a = (X^t X)^{-1} X^t Y^{\text{data}},$$

唯一的区别现在在于

$$a = \begin{bmatrix} a_0 \\ \vdots \\ a_m \end{bmatrix}, \quad X = \begin{bmatrix} 1 & x_0^{(1)} & x_0^{(2)} & \dots & x_0^{(m)} \\ 1 & x_1^{(1)} & x_1^{(2)} & \dots & x_1^{(m)} \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & x_N^{(1)} & x_N^{(2)} & \dots & x_N^{(m)} \end{bmatrix}$$

这里有一个三维例子，我们仍然可以尝试可视化：

```python
[8]: x1 = 5 * rng.random(100)
x2 = 5 * rng.random(100)
f = 10 - (3*x1 + 2* x2 + 2 * rng.random(100))
```

```python
[9]: X = np.array([np.ones(len(x1)), x1, x2]).T
a = np.linalg.inv(X.T @ X) @ X.T @ f
```

```python
[10]: from mpl_toolkits.mplot3d import Axes3D
ax = plt.figure().gca( projection='3d')
ax.scatter(x1, x2, f)
ax.set_xlabel('$x_1$'); ax.set_ylabel('$x_2$');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_157_0.png)

```python
[11]: ax = plt.figure().gca( projection='3d')
ax.set_xlabel('$x_1$'); ax.set_ylabel('$x_2$')
xx1, xx2 = np.meshgrid(x1, x2)
zz = a[0] + a[1] * xx1 + a[2] * xx2
ax.plot_wireframe(xx1, xx2, zz, color='c', alpha=0.2)
ax.scatter(x1, x2, f); ax.set_title('Modeling data by a plane');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_157_1.png)

我们保存这些结果以备后续检查。

```python
[12]: planar_example = {'data': [np.array([x1, x2]).T, f], 'model': a}
```

## XV.3 曲线拟合

如果你知道你的数据是指数型的，那么使用指数函数而不是线性函数进行拟合可能会得到更好的结果。“线性”回归过程可以调整为使用指数函数、高斯函数，或者实际上任何你认为特别适合你的数据集的基函数。“线性”回归中的线性指的是模型对数据的线性依赖（与你的模型 $f$ 是否是线性的无关）。

推导通用公式的方法相同。使用基函数 $\phi_j(\vec{x})$，我们可以使用模型

$$f(\vec{x}) = a_0\phi_0(\vec{x}) + a_1\phi_1(\vec{x}) + \cdots + a_m\phi_m(\vec{x})$$

来拟合在 $N + 1$ 个点 $\vec{x}_i$ 上的给定数据 $f_i$。

同样，之前的代数运算得出*相同的解公式*

$$a = (X^t X)^{-1} X^t Y^{\text{data}},$$

用于提供

$$e = \sum_{i=0}^N |f(\vec{x}_i) - f_i|^2$$

最小值的模型参数。

唯一的区别现在在于

$$a = \begin{bmatrix} a_0 \\ \vdots \\ a_m \end{bmatrix}, \quad X = \begin{bmatrix} \phi_0(\vec{x}_0) & \phi_1(\vec{x}_0) & \cdots & \phi_m(\vec{x}_0) \\ \phi_0(\vec{x}_1) & \phi_1(\vec{x}_1) & \cdots & \phi_m(\vec{x}_1) \\ \vdots & \vdots & & \vdots \\ \phi_0(\vec{x}_N) & \phi_1(\vec{x}_N) & \cdots & \phi_m(\vec{x}_N) \end{bmatrix}.$$

这里有一个例子，我们对一个简单的一维数据集拟合二次曲线，即这里

$$f(x) = a_0 + a_1 x + a_2 x^2$$

而 $a$ 的值由上述公式求得。

```python
[13]: x = 5 * rng.random(50)
     f = 3 * np.exp(x/2) + 2 * rng.random(50)
     plt.scatter(x, f); plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_159_0.png)

```python
[14]: phi0 = np.ones(len(x))
phi1 = x
phi2 = x**2

X = np.array([phi0, phi1, phi2]).T
a = np.linalg.inv(X.T @ X) @ X.T @ f
```

```python
[15]: xcurve_predict = np.linspace(0, 5, num=500)
phi0 = np.ones(len(xcurve_predict))
phi1 = xcurve_predict
phi2 = xcurve_predict**2

fcurve_predict = a[0] * phi0 + a[1] * phi1 + a[2] * phi2
plt.scatter(x, f)
plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
plt.plot(xcurve_predict, fcurve_predict, 'c');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_159_1.png)

如果我们试图用一条直线拟合数据，那么我们就不会得到如此接近的拟合。用流行术语来说，线性特征*欠拟合*了这些数据，或者说线性模型具有*高偏差*。同样保存这个例子以备后续使用，我们继续。

```python
[16]: curve_example = {'data': [x, f], 'model': a, 'type': 'quadratic'}
```

## XV.4 scikit-learn 模块

我们上面所做的所有回归计算都可以使用 scikit-learn 模块来完成。当然，上面的公式很简单，易于实现。scikit-learn 的强大之处不在于其线性回归实现，而在于它在统一的用户界面下提供了大量其他现成的功能。当面对一个试图做这么多事情的软件包时，一个好的入门策略是确认它在我们知道的情况下表现符合我们的预期。这就是我们使用简单回归作为进入 scikit-learn 的切入点的目的。

让我们检查一下我们从第一性原理计算的回归解是否与 scikit-learn 产生的结果一致。

```python
[17]: from sklearn.linear_model import LinearRegression
model = LinearRegression(fit_intercept=True)
```

我们现在可以使用 fit 方法将数据拟合到这个模型。让我们拟合我们在本活动第一个例子中使用的相同数据。

```python
[18]: x, f = linear_example['data']   # 回忆第一个例子中保存的数据
model.fit(x[:, np.newaxis], f)   # 训练步骤
```

```python
[18]: LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None, normalize=False)
```

```python
[19]: xfit = np.linspace(0, 5, num=100)
ffit = model.predict(xfit[:, np.newaxis])   # 预测步骤
plt.scatter(x, f);
plt.xlabel('x'); plt.ylabel('Continuous labels (f)');
plt.plot(xfit, ffit, 'c');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_160_0.png)

显然，我们似乎得到了相同的结果。通过深入查看`model`对象中的解分量，我们可以确认结果*完全*相同，如下所示。（回顾一下，在 $f(x) = a_0 + a_1x$ 中，系数 $a_0$ 被称为*截距*。）

```
[20]: model.intercept_, model.coef_
```

```
[20]: (2.9548137487468367, array([2.90310325]))
```

这与我们之前求解的值完全相同：

```
[21]: linear_example['model']
```

```
[21]: array([2.95481375, 2.90310325])
```

**更高维度** 在`scikit-learn`中，更高维度的拟合过程是类似的。

```
[22]: x12, f = planar_example['data']
model.fit(x12, f)
```

```
[22]: LinearRegression(copy_X=True, fit_intercept=True, n_jobs=None,
                  normalize=False)
```

```
[23]: model.intercept_, model.coef_
```

```
[23]: (9.167204926561409, array([-3.03592026, -2.03048875]))
```

这与我们之前计算的结果一致：

```
[24]: planar_example['model']
```

```
[24]: array([ 9.16720493, -3.03592026, -2.03048875])
```

## XV.5 更多术语

当然，在`scikit-learn`中也可以进行曲线拟合的回归。现在的不同之处在于，你开始看到如果学习它们的语言，事情会变得多么容易。

Scikit-learn使用*估计器*一词来指代机器学习中的模型。在该模块中，估计器是实现了`fit`和`predict`方法的Python对象。我们已经在上述回归示例的上下文中看到了这两种方法。我们还应该知道的其他术语包括*转换器*（可以将数据映射/转换为其他形式的对象）和*管道*（一系列转换器后接一个估计器）。

*特征*这个术语可能是最难确定的，因为它被用于太多事情：数据属性、数据行的元素、数据数组的列、映射某些数据值的函数的范围等。当使用某些基函数（线性或非线性）拟合数据集时，特征一词用于指代基。事实上，选择这些基函数的过程是*特征工程*的一个例子。更一般地说，特征工程是将原始信息（数据）转换为数字或其他数学对象（*特征矩阵*内的东西）的任何过程。特征矩阵中的整洁数据将每个*变量/特征放在一列*，每个*观测/样本放在一行*。

```
[25]: from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures
```

使用多项式*特征*，我们创建二次基函数。

```
[26]: q = PolynomialFeatures(3, include_bias=False)
```

这是一个*转换器*的例子：

```
[27]: data = np.array([5, 7, 9])[:, np.newaxis]
q.fit_transform(data)
```

```
[27]: array([[  5.,  25., 125.],
       [  7.,  49., 343.],
       [  9.,  81., 729.]])
```

如你所见，特征 q 执行了数据转换

![](img/05657437dd5f364bae70a1ac707c2a6f_162_0.png)

对于 $\{\phi_i(x)\} = \{x, x^2, x^3\}$。

**曲线拟合** scikit-learn 对于曲线拟合的观点是，它是通过应用上述转换器后应用线性回归公式获得的过程。因此，可以使用管道对象来实现它，其中该转换器与线性回归估计器链接。以下是这个想法在我们之前看到的曲线拟合示例中的体现。

```
[28]: x, y = curve_example['data']  # 从之前的示例加载数据

### 创建模型/管道并将数据拟合到其中：
quadratic_model = make_pipeline(PolynomialFeatures(2), LinearRegression())
quadratic_model.fit(x[:, np.newaxis], y)
```

```
[28]: Pipeline(memory=None,
         steps=[('polynomialfeatures',
                 PolynomialFeatures(degree=2, include_bias=True,
                                    interaction_only=False, order='C')),
                ('linearregression',
                 LinearRegression(copy_X=True, fit_intercept=True,
                                  n_jobs=None, normalize=False))],
         verbose=False)
```

```
[29]: yfit = quadratic_model.predict(xfit[:, np.newaxis])
plt.scatter(x, y)
plt.plot(xfit, yfit);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_163_0.png)

我们可以通过检查二次模型管道中的 LinearRegression 对象来交叉验证拟合后的模型参数是否完全相同：

```
[30]: quadratic_model.named_steps
```

```
[30]: {'polynomialfeatures': PolynomialFeatures(degree=2, include_bias=True,
        interaction_only=False,
        order='C'),
 'linearregression': LinearRegression(copy_X=True, fit_intercept=True,
        n_jobs=None, normalize=False)}
```

```
[31]: quadratic_model.named_steps['linearregression'].intercept_
```

```
[31]: 4.963796378670274
```

```
[32]: quadratic_model.named_steps['linearregression'].coef_
```

```
[32]: array([ 0.        , -0.82755299,  1.39570211])
```

这些与我们之前计算的二次拟合结果一致：

```
[33]: curve_example['model']  # 之前从基本原理保存的结果
```

```
[33]: array([ 4.96379638, -0.82755299,  1.39570211])
```

总之，我们对 scikit-learn 底层的能力建立了一些信心。网上有大量材料，包括 [JV-H]，关于如何使用 scikit-learn 和其他机器学习包，以及关于过拟合等重要陷阱。然而，要找出每个软件功能背后的数学原理可能有点困难：文档是为快速变化的领域的快速用户设计的，因此可以理解的是，它没有深入探讨数学。对于作为数学学生的你来说，这可能并不令人欣慰，所以我在这里和接下来的几讲中的重点是将这些软件工具与你所知的数学联系起来。

# XVI 通过 PCA 进行无监督学习

2020年5月27日

回顾上一讲，*无监督学习*是指识别未标记数据中结构的机器学习模型。在本活动中，我们研究**主成分分析（PCA）**，这是无监督学习中常用的技术，通常用于发现高维数据中的结构，以及降维。

在本活动中，我将广泛借鉴你在一些早期活动中所学的内容。特别是，我将详细阐述 PCA 和 SVD 之间的联系、术语上的差异，突出 PCA 和回归之间的区别，并说明无监督机器学习与监督机器学习有何不同。

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import matplotlib.colors as colors
from matplotlib.collections import LineCollection
import matplotlib.cm as cm
from sklearn.decomposition import PCA
from scipy.linalg import svd
from numpy.linalg import norm
rng = np.random.default_rng(13)
```

## XVI.1 定义

- 给定一个*一维*数据向量 $x = [x_1, x_2, \dots, x_m]^t$，其*均值*或**样本均值**是

$$\bar{x} = \frac{1}{m} \sum_{i=1}^m x_i.$$

- 考虑一个*多维* $m \times n$ 数据数组 $X$，表示

$$m \text{ 个样本/观测/行} \quad \text{对应} \quad n \text{ 个变量/特征/列。}$$

$X$ 的第 $j$ 列，记为 $X_j$，表示单个变量的多个样本。我们说这样的 $X$ 代表**中心化数据**，如果对于每个列 $j$，$X_j$ 的样本均值为零。令 $R_i$ 表示数据矩阵 $X$ 的第 $i$ 行。我们使用 $R_i$ 来定义任何中心化数据的主成分，如下所示。

- 任何中心化数据 $X$ 的**第一主成分**定义为一个*单位*向量 $v_1 \in \mathbb{R}^n$，它最大化
$$\sum_{i=1}^m (v_1 \cdot R_i)^2.$$
- 任何中心化数据 $X$ 的**第二主成分**（当 $n \ge 2$ 时定义）是一个单位向量 $v_2 \in \mathbb{R}^n$，它与第一主成分 $v_1$ 正交，并最大化
$$\sum_{i=1}^m (v_2 \cdot R_i)^2, \quad \text{满足 } v_1 \cdot v_2 = 0.$$
- $X$ 的第三主成分（当 $n \ge 3$ 时定义）是一个单位向量 $v_3 \in \mathbb{R}^n$，它与 $v_1$ 和 $v_2$ 都正交，同时最大化 $\sum_{i=1}^m (v_3 \cdot R_i)^2$。

你现在应该看到定义任意数量的进一步主成分的模式。注意，如果 $v$ 是一个主成分向量，那么 $-v$ 也是一个。还要注意，主成分也经常被称为*主轴*或*主方向*。

要理解为什么这些主成分能揭示数据中的结构，首先回顾两个向量 $a$ 和 $b$ 的点积在向量共线时最大：记住 $|a \cdot b| = \|a\| \|b\| |\cos(\theta)|$，其中 $\theta$ 是 $a$ 和 $b$ 之间的夹角，而 $|\cos(\theta)|$ 在 $\theta$ 为 0 或 $\pi$ 的整数倍时最大。因此，第一主成分 $v_1$ 可以解释为与所有行/观测/样本 $R_i$ “最共线”的向量。$X$ 中许多样本/观测中隐藏的多个变量/特征/列之间的依赖关系，因此可以使用 $v_1$ 来揭示。虽然 $v_1$ 给出了主要的依赖关系，但后续的主成分揭示了在与先前主成分正交的空间中的进一步依赖关系。你现在应该开始明白为什么 PCA 可能能够自动发现数据中的隐藏结构，这是*无监督机器学习*的主要目标之一。

## XVI.2 二维示例

让我们考虑一个小型的二维示例，我们可以图形化地可视化所有方面。

```
x = 3 * rng.random(20)
y = x + 0.75* rng.random(20)
fig = plt.figure(); ax = plt.gca()
ax.scatter(x, y, color='b')
ax.scatter(x.mean(), y.mean(), color='r', marker='*', s=150, alpha=0.6);
ax.axis('equal');
```

我们将数据整理成 $m$ 个样本/观测值/行，对应 $n$ 个变量/特征/列的形式。

```python
[3]: XX = np.array([x, y]).T
    m, n = XX.shape
```

接下来，我们需要*中心化数据*。这仅仅意味着减去每个特征/变量的均值。请注意，均值在上图中已标记（红色星号）。

```python
[4]: X = XX - XX.mean(axis=0)
```

对于视觉型思考者来说，中心化数据只是将原点移动到均值（红色星号）处，如下图所示。

```python
[5]: def plotX(X, ax=None):
        if ax is None: fig = plt.figure(); ax = plt.gca()
        ax.scatter(X[:, 0], X[:, 1], color='b')
        t = np.linspace(-3, 3, 100); o = np.zeros_like(t)
        ax.plot(t, o, 'k', o, t, 'k', linewidth=0.5);
        ax.scatter(0, 0, color='r', marker='*', s=150, alpha=0.6);
        ax.axis('equal');
        ax.set(xlim=(-1.5,1.5), ylim=(-1.7,1.7));
    plotX(X);
```

现在来看较难理解的部分，即定义第一主成分的极大化问题的图形意义。考虑下图，其中绘制了多个彩色单位向量。

```python
[6]: fig = plt.figure(); ax = plt.gca()
ax.set_title('The maximization over unit vectors')
theta = np.linspace(0, 2*np.pi, num=100)    # draw unit circle
ax.plot(np.cos(theta), np.sin(theta), ':r', alpha=0.3)

theta = np.linspace(0, 2*np.pi, num=19)
v = np.array([np.cos(theta), np.sin(theta)]) # unit vectors
f = ((X @ v) ** 2).sum(axis=0)               # function to maximize over v

nrm  = colors.Normalize(vmin=np.min(f), vmax=np.max(f))
sm = cm.ScalarMappable(norm=nrm, cmap='YlOrRd')
for i in range(v.shape[1]):    # color vectors based on f value
    ax.arrow(0, 0, v[0, i], v[1, i], width=0.025, color=sm.to_rgba(f[i]), alpha=0.6)
plt.colorbar(sm); plotX(X, ax)
```

这里，箭头代表单位向量 $v$，它们根据向量 $v$ 的以下函数值进行着色：

$$f(v) = \sum_{i=1}^{m} (v \cdot R_i)^2.$$

从图中可以毫无疑问地看出，使该函数取最大值的向量 $v$ 指示了数据点的“主导”方向。一旦我们找到第一个极大化向量，就可以限制在该向量的正交补空间中，并重复相同的极大化过程来计算后续的主成分。（在二维情况下，这变得微不足道，因此我们忽略后续成分。）

统计文献通常考虑极大化函数

$$g(v) = \frac{1}{m-1} \sum_{i=1}^m (v \cdot R_i)^2$$

而不是上面的 $f$。当然，$f$ 和 $g$ 的极大化器是相同的。函数 $g$ 表示数据 $R_i$ 投影到 $v$ 上的*方差*，这是第一主成分所极大化的统计量。

我们如何解决这个极大化问题？答案在下一个定理中给出。

## XVI.3 PCA 与 SVD

PCA 的关键数学工具是我们在先前课程中研究过的 SVD。

**定理 1.** 设 $X = U\Sigma V^t$ 是 $X \in \mathbb{R}^{m \times n}$ 的一个 SVD，并设 $V = [v_1, v_2, \dots, v_n]$。如果 $X$ 表示中心化数据，那么它的第 $i$ 个主成分向量等于（符号可能相反）$X$ 的 SVD 的第 $i$ 个右奇异向量 $v_i$。

举个例子，我们回到之前的二维中心化数据集 X 并计算其 SVD。

```python
[7]: u, s, vt = svd(X)
```

将第一个右奇异向量绘制为穿过中心化数据的箭头，立即说明了定理的结论。我们发现第一个右奇异向量位于我们预期 $f$ 的极大化器的两个方向之一，参考上图。

```python
[8]: fig = plt.figure(); ax = plt.gca()
ax.arrow(0, 0, vt[0, 0], vt[0, 1], width=0.025, color='brown', alpha=0.6)
plotX(X, ax)
```

第二个奇异向量当然与所示向量正交。（回想一下，酉矩阵的列是标准正交的。）

你现在可能在想，这个图开始看起来像上一讲的线性回归图，特别是如果在该箭头上画一条线，并与回归线进行比较。让我立即检查一下这个想法。

## XVI.4 PCA 与回归不同

PCA 和线性回归有根本的不同。注意这些区别：

- 在回归的监督学习中，数据点表示为 $(x_i, f_i)$，以表明标签 $f_i$ *依赖于*数据 $x_i$。
- 相反，现在数据被视为平面上的点（没有任何标签），因此我们将相同的点表示为 $(x_i, y_i)$。我们不从一个数据分量依赖于另一个的假设开始。
- 在回归的监督学习中，任务是预测新 $x$ 值对应的标签 $f$ 的值。在 PCA 中，任务是发现 $x$ 和 $y$ 值之间存在什么关系（如果有的话）。

因此，尽管线性回归和 PCA 之间存在这些哲学上的差异，为什么在这个二维例子中它产生了看起来相似的图呢？

实际上，这些图并不完全相同。让我们计算并绘制对相同点应用线性回归得到的直线，现在将其中一个变量（第二个）视为依赖于另一个（第一个）。

```python
[9]: def plot_reg(X, ax):

    # hypothesizing that f depends on x, perform regression
    x = X[:, 0]; f = X[:, 1]

    X1 = np.array([np.ones(X.shape[0]), x]).T
    a = np.linalg.inv(X1.T @ X1) @ X1.T @ f
    x_predict = np.linspace(-2, 2, num=100)
    f_predict = a[0]  + a[1] * x_predict
    plotX(X, ax)
    ax.plot(x_predict, f_predict, 'c');
    fp = X1 @ a
    lc = LineCollection([[(x[i], f[i]), (x[i], fp[i])]
                         for i in range(len(x))],
                        color='r', linewidth=4, alpha=0.5)
    ax.add_collection(lc)
    ax.set_title('The minimization behind regression');
fig = plt.figure(); ax = plt.gca()
plot_reg(X, ax)
```

回想一下，这条线性回归中的直线是通过最小化（红色）垂直线段长度的平方和得到的。

在 PCA 中，最小化的是不同的量。虽然我们使用极大化来定义主成分，但我们可以将其转换为最小化，如下所示。回想线性代数，任何向量都可以分解为沿给定向量的投影和正交补空间中的分量。特别是，对于上述二维数据，向量 $R_i$ 可以分解为沿 $v$ 的投影 $(v \cdot R_i)v$ 加上 $R_i$ 在 $v$ 的正交补空间中的分量，使用垂直于 $v$ 的单位向量 $v^\perp$，可以表示为 $(v^\perp \cdot R_i)v^\perp$，即

$$R_i = (v \cdot R_i)v + (v^\perp \cdot R_i)v^\perp.$$

根据勾股定理，

$$\|R_i\|^2 = (v \cdot R_i)^2 + (v^\perp \cdot R_i)^2.$$

由于左边由数据固定，对所有 $v$ 极大化 $(v \cdot R_i)^2$ 等价于对垂直的 $v^\perp$ 最小化 $(v^\perp \cdot R_i)^2$。因此我们得出结论：极大化

$$\sum_{i=1}^m (v \cdot R_i)^2$$

的第一主成分 $v$ 也是使 $v^\perp$ 最小化

$$\sum_{i=1}^m (v^\perp \cdot R_i)^2$$

的同一个向量。

下面是 PCA 背后这种最小化的图形说明（左图）。我们从每个数据点 $R_i$ 沿 $v^\perp$ 方向绘制小的橙色线段，使其长度等于 $(v^\perp \cdot R_i)^2$。请将其与之前线性回归的图进行比较，该图也复制在旁边（右图）。

```python
def plot_pca(X, ax):
    u, s, vt = svd(X)
    t = np.linspace(-3, 3, 100); v1 = vt[0, :]
    ax.plot(t*v1[0], t*v1[1], color='orange')
```

## XVI.5 scikit-learn 中的 PCA

与其像我们上面那样，通过 SVD 从第一性原理获取主成分，你也可以直接使用 scikit-learn 的 PCA 功能来获得相同的结果。

```python
from sklearn.decomposition import PCA
```

要使用它，需要构建一个 PCA 对象，并指定一个假设的 `n_components`，该值可以小于数据维度 $m$ 和 $n$。为了与之前的计算进行类比，让我们将 PCA 应用于之前的数据集，并设置 `n_components=2`（注意，在这个例子中，min($m,n$) = 2）。

```python
pca = PCA(n_components=2)
```

你可以直接给 PCA 一个未经中心化的数据集。它会在后台自动进行中心化处理。

```python
pca.fit(XX); # 使用原始（未中心化）数据进行拟合
```

现在，你可以请求数据的主成分：

```python
pca.components_
```

```
array([[-0.69180966, -0.72207991],
       [ 0.72207991, -0.69180966]])
```

这与我们使用 SVD 计算出的主成分相匹配，结果如下所示。

```python
vt
```

```
array([[-0.69180966, -0.72207991],
       [ 0.72207991, -0.69180966]])
```

（注意，由于主成分的定义仅在符号上是确定的，因此向量通常只需要在符号上匹配即可。）

## XVI.6 PCA 与 SVD 术语的映射

为了进一步阐述上述看到的关系，让我们考虑一个更大的数据集（我们将在下一节更详细地研究它），以揭示 PCA 提供的结果与 SVD 提供的结果之间的对应关系。这将帮助我们从不同的角度理解这些概念。

```python
from sklearn.datasets import load_digits
digits = load_digits()
XX = digits.data
X = XX - XX.mean(axis=0)
m, n = XX.shape; m, n
```

```
(1797, 64)
```

以下两行代码分别计算了 PCA（使用 scikit-learn）和 SVD（使用 scipy）。我们将使用得到的输出来建立它们之间的对应关系，以便我们能熟练掌握这两种语言。

```python
pca = PCA(svd_solver='full').fit(XX)
```

```python
u, s, vt = svd(X)
```

**对应关系** 现在我们对 scipy 的 svd 应用于中心化数据的输出，以及 scikit-learn 的 PCA 的输出进行一系列观察。（注意，如果你将未经中心化的数据矩阵直接发送给 SVD，这些对应关系将不适用。）

*首先*，最明显的对应关系是 `pca.singular_values_` 与 scipy 的 svd 得到的奇异值是相同的：

```python
norm(pca.singular_values_ - s)
```

```
0.0
```

*其次*，pca 返回的主成分等于 SVD 的 ±（第 i 个右奇异向量）。让我用上面的 pca 和 svd 输出来说明这一点。为了检查两个向量是否除了符号“±”之外相等，我们定义一个函数来计算向量和与向量差的范数并打印出来。只有*其中一个*为零，才能匹配到 ±。

```python
def vectors_plus_minus_diff(v1, v2):
        print('%2.1f %2.1f' %(norm(v1 - v2), norm(v1 + v2)))
```

使用这个函数，我们检查前七个主成分是否等于相应的奇异向量（在 ± 意义下）。注意打印出的范数（和的范数或差的范数）中有一个为零。

```python
for i in range(7):
        vectors_plus_minus_diff(pca.components_[i, :], vt[i, :])
```

```
2.0 0.0
2.0 0.0
2.0 0.0
2.0 0.0
2.0 0.0
0.0 2.0
0.0 2.0
```

*第三*，原始数据在主轴上的投影可以通过 PCA 的 `transform`（或 `fit_transform`）方法获得。当然，这些投影只是数据 X 行的 V 分量，或者简单地说是 XV：因为 X = UΣV^t 且 V 具有正交列，所以这些投影也等于 UΣ。因此，我们有以下对应关系：

transform(XX) 的第 i 列 = ± UΣ 的第 i 列。

以下是当前示例中此对应关系的说明。

```python
### 来自 pca 的投影数据（也可以使用 pca.fit_transform(XX)）：
projX = pca.transform(XX)
```

```python
### 来自 svd 的投影数据：
us = u[:, :len(s)] @ np.diag(s)
```

```python
### 检查它们是否在符号 ± 意义下相同
for i in range(7):
    vectors_plus_minus_diff(projX[:, i], us[:, i])
```

```
1134.0 0.0
1084.5 0.0
1009.3 0.0
852.2 0.0
706.7 0.0
0.0 651.6
0.0 610.5
```

*第四*，为了与我们在 [SVD 讲座](the SVD lecture) 中研究的使用 SVD 的低秩近似联系起来，回顾一下，X 的 SVD 可以使用外积重写为

$$X = \sum_{j=1}^{\min(m,n)} \sigma_j u_j v_j^*$$

从中可以提取出 X 的最佳秩 $\ell$ 近似，记为 $X_\ell$，只需丢弃后面的求和项：

$$X_\ell = \sum_{j=1}^{\ell} \sigma_j u_j v_j^*.$$

在展示如何在 scikit-learn 中完成此操作之前，让我们使用 SVD 计算 $X_\ell$，例如当 $\ell = 5$ 时。我们实现上述公式，并加上均值以补偿 SVD 是在中心化数据上进行的事实。

```python
l = 5
Xl_svd = u[:, :l] @ np.diag(s[:l]) @ vt[:l, :] + XX.mean(axis=0)
```

scikit-learn 中有一个相应的功能。首先，注意我们可以给 PCA 的 `n_components` 参数，它告诉 PCA 要计算多少个主成分。

```python
### 秩 l 近似只需要 l 个主成分
pca1 = PCA(n_components=l, svd_solver='full').fit(XX)
```

现在，要从 PCA 获得最佳秩 $\ell$ 近似，我们使用 `transform` 方法，它给出数据投影到主轴上的分量（现在有 5 个主轴）。然后，我们可以使用 `inverse_transform` 方法将投影分量提升回原始的 64 像素数据空间。

```python
projX = pca1.transform(XX)
projX.shape    # 形状反映了投影数据的大小
```

```
(1797, 5)
```

```python
Xl_pca = pca1.inverse_transform(projX)
Xl_pca.shape  # 形状现在是原始数据的形状
```

```
(1797, 64)
```

现在可以轻松验证 Xl_pca 和 Xl_svd 之间的范数相对差异接近机器精度。

```python
norm(Xl_pca - Xl_svd) / norm(Xl_pca)
```

```
1.0648619605229708e-15
```

让我们总结一下这个对应关系：中心化数据 $X$ 的最佳秩 $\ell$ 近似 $X_\ell$ 满足
$$X_\ell = \text{inverse\_transform}(\text{transform}(XX) - \text{mean\_}(XX))$$
如果这个 `inverse_transform` 提升到数据空间听起来仍然神秘，那么也许这个逆向工程的公式能让它更清晰：
$$\text{inverse\_transform}(proj) = proj@pca.components\_ + \text{mean\_}(XX),$$
这也可以在我们的例子中立即得到验证：

```python
Xl_pca2 = projX @ pca1.components_ + pca1.mean_
norm(Xl_pca2 - Xl_pca)
```

```
0.0
```

*第五*，考虑 pca 对象的一个名为 `explained_variance` 的属性。这代表了主成分解释的方差（有关此术语的更多内容，请参见下面的协方差矩阵讨论）。该数组的元素与奇异值 $\sigma_i$ 的关系如下。
$$pca.explained\_variance\_[i] = \frac{1}{m-1}\sigma_i^2$$

```python
norm(pca.explained_variance_ - (s**2/(m-1)))
```

```
0.0
```

*第六*，考虑 pca 对象的另一个属性 `explained_variance_ratio_`。它与奇异值的关系如下：
$$pca.explained\_variance\_ratio\_[i] = \frac{\sigma_i^2}{\sum_j \sigma_j^2}$$
从这个定义可以明显看出，所有解释方差比率的总和应为一。以下是针对当前示例对上述公式的验证：

### 协方差矩阵

要理解主成分分析属性中某些术语的来源，请回顾*协方差矩阵*的定义：对于中心化数据，协方差矩阵为

$$C = \frac{1}{m-1} X^t X.$$

“解释方差”是矩阵C的特征值。当然，由于 $X = U\Sigma V^t$ 是X的奇异值分解，协方差矩阵C也可以表示为

$$C = V \frac{\Sigma^2}{m-1} V^t,$$

由此我们得出结论，C的*第i个*特征值为 $\sigma_i^2 / (m-1)$，这与我们之前的观察一致。

这一观察也告诉我们，右奇异向量（V的列）实际上是C的特征向量，因为C的上述分解实际上是C的对角化。因此，可以使用numpy或scipy的eig函数，通过计算*协方差矩阵的特征向量*来替代计算右奇异向量（即主成分）。实际上，对于当前示例，我们可以立即交叉验证得到相同的结果：

```python
ew, ev = np.linalg.eig(X.T @ X / (m-1)) # C的特征值和特征向量
ii = ew.argsort()[::-1]
ew = ew[ii]; ev = ev[:, ii] # 按特征值降序排序
```

```python
norm(ew - s**2 / (m-1)) # 特征值等于奇异值的平方除以(m-1)
```

```
6.25037049393972e-13
```

```python
for i in range(7): # 特征向量等于正负主成分
    vectors_plus_minus_diff(pca.components_[i, :], ev[:, i])
```

```
2.0 0.0
2.0 0.0
2.0 0.0
0.0 2.0
2.0 0.0
0.0 2.0
0.0 2.0
```

### 哪种方法更好，eig还是svd？

上述讨论的PCA/SVD与协方差矩阵特征向量之间的关系引出了一个自然的问题。如果两者给出相同的向量（主成分），那么在计算中应该推荐使用哪一种？

尽管两者在数学上给出相同的向量，但使用SVD（或scikit-learn的PCA，它使用SVD）更好，以避免在某些情况下形成 $X^tX$ 时产生的舍入误差。一个经典的例子是Läuchli矩阵的情况，这是一个 $N \times (N-1)$ 的矩形矩阵，形式为

$$X = \begin{bmatrix} 1 & 1 & \cdots & 1 \\ \epsilon & & & 0 \\ 0 & \epsilon & & \vdots \\ \vdots & & \ddots & \\ \vdots & & & \epsilon \\ 0 & & & 0 \end{bmatrix}$$

其中 $\epsilon$ 是一个很小的数。那么矩阵 $X^tX$ 的对角线上是 $1 + \epsilon^2$，其他位置都是1。这个矩阵在数值上非常接近奇异矩阵。例如，在 $N = 4$ 的情况下，矩阵

$$X^tX = \begin{bmatrix} 1+\epsilon^2 & 1 & 1 \\ 1 & 1+\epsilon^2 & 1 \\ 1 & 1 & 1+\epsilon^2 \end{bmatrix}$$

通过手工计算，其特征值为 $3 + \epsilon^2, \epsilon^2, \epsilon^2$。然而，eig函数无法将后两个特征值与零区分开来。

```python
N = 4
eps = 1e-8
X = np.diag(eps * np.ones(N), k=-1)
X[0, :] = 1; X = X[:, :(N-1)]; X
```

```
array([[1.e+00, 1.e+00, 1.e+00],
       [1.e-08, 0.e+00, 0.e+00],
       [0.e+00, 1.e-08, 0.e+00],
       [0.e+00, 0.e+00, 1.e-08],
       [0.e+00, 0.e+00, 0.e+00]])
```

```python
ew, ev = np.linalg.eig(X.T @ X)
ii = ew.argsort()[::-1]; ev = ev[:, ii]; ew = ew[ii]
ew
```

```
array([ 3.00000000e+00,  0.00000000e+00, -2.22044605e-16])
```

最后两个数字非常接近机器精度，以至于与0无法区分。协方差矩阵绝不应该有负特征值，但由于数值困难，eig可能会返回一个小的负值作为特征值。因此，特别是如果我们试图通过对这些特征值取平方根来计算奇异值，我们最终可能会对负数取平方根。

```python
np.sqrt(ew)
```

```
<ipython-input-39-6f1372a76c3a>:1: RuntimeWarning: invalid value encountered in sqrt
np.sqrt(ew)
```

```
array([1.73205081, 0.        ,        nan])
```

相比之下，SVD能够毫无困难地输出与精确值 $\sqrt{3+\epsilon^2}, \epsilon, \epsilon$ 相当接近的奇异值。

```python
u, s, vt = svd(X)
s
```

```
array([1.73205081e+00, 1.00000000e-08, 1.00000000e-08])
```

## XVI.7 手写数字数据集

Scikit-learn自带一个示例数据集，包含许多手写数字的图像，可用作光学字符识别的测试问题。实际上，这就是我们上面一直在处理的相同数字数据。让我们仔细看看这个数据集。

```python
from sklearn.datasets import load_digits
digits = load_digits()
digits.keys()
```

```
dict_keys(['data', 'target', 'target_names', 'images', 'DESCR'])
```

我们之前使用了digits.data。images键给出了手写数字的图像。

```python
digits.images.shape, digits.data.shape
```

```
((1797, 8, 8), (1797, 64))
```

共有1797张图像，每张为8 x 8像素。这些图像的展平数组版本在digits.data中，而8 x 8的图像版本在digits.images中。以下是1797张图像中的前几张：

```python
fig, axes = plt.subplots(10, 10, figsize=(8, 8), subplot_kw={'xticks':[], 'yticks':[]})
for i, ax in enumerate(axes.flat):
    ax.imshow(digits.images[i], cmap='binary')
```

![](img/05657437dd5f364bae70a1ac707c2a6f_180_0.png)

要应用PCA，我们需要将这些图像整理成 $m$ 个样本/观测/行 $\times$ $n$ 个变量/特征/列的整洁数据格式。我们设定

- 每个*像素*作为一个*特征*/变量，
- 每个*图像*作为一个*样本*/观测。

实际上，这就是数据在 `digits.data` 中的形式，其中每个 $8 \times 8$ 的图像是64变量数据集的1797个样本之一。

```python
m, n = digits.data.shape
m, n
```

```
(1797, 64)
```

我们使用这些数据构建一个PCA对象，特别要求只保留10个主成分。

```python
pca = PCA(n_components=10).fit(digits.data)
```

你敢猜测这10个主成分是通常的10个数字吗？
嗯……以下是这10个主成分的样子：

```python
fig, axes = plt.subplots(1, 10, figsize=(8, 4),
         subplot_kw={'xticks':[], 'yticks':[]})
for i, ax in enumerate(axes.flat):
    ax.imshow(pca.components_[i, :].reshape(8, 8), cmap='binary')
```

![](img/05657437dd5f364bae70a1ac707c2a6f_180_1.png)

显然，这些输出看起来一点也不像可识别的数字。重要的是要理解这些混乱的图像在何种意义上代表了原始数据集的“主要”信息。请继续阅读以获得这种理解。

## XVI.8 PCA是一个特征发现器

为了理解上述混乱图像作为基的意义，让我们使用 `transform` 方法（如你从上面的对应关系中回忆的，它计算 $U\Sigma$）。

```python
projdgt = pca.transform(digits.data)
projdgt.shape
```

```
(1797, 10)
```

`projdgt` 的每一行包含10个系数，当乘以10个主成分时，就能揭示发生了什么。当然，我们还必须校正之前减去的均值。那么 `dgt` 的第一行产生以下图像（左）。将其与数据中的原始第一张图像（右）进行比较。当然，这让人想起我们在之前的SVD讲座中讨论的单个图像的低秩近似；现在的区别在于，我们同时对1797张中心化图像应用相同的过程（尽管我们下面只显示第一张）。

```python
fig = plt.figure(figsize=(6, 2))
axl, axr = fig.subplots(1, 2)
reconstructed_dgts = pca.inverse_transform(projdgt)
im0 = reconstructed_dgts[0, :]
### 或者等效地，我们可以通过以下方式设置im0
### im0 = dgt[0, :] @ pca.components_ + pca.mean_
axl.imshow(im0.reshape(8, 8), cmap='binary')
axr.imshow(digits.images[0], cmap='binary');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_181_0.png)

让我们更深入地探讨一下。将中心化图像数据数组X的奇异值分解写为

$$X = \sum_k \sigma_k u_k v_k^t,$$

我们可以读出第 $i$ 行 $R_i$，它代表此数据集中的第 $i$ 张图像，如下所示：

$$[R_i]_j = X_{ij} = \sum_k \sigma_k [u_k]_i [v_k]_j.$$

上文中的 pca 对象通过将上述求和限制在前10个加项上，计算了秩为10的最佳近似。这正是通过以下代码行实现的：

```
reconstructed_dgts = pca.inverse_transform(projdgt)
```

根据先前讨论的第四种对应关系的 `inverse_transform` 等价形式，我们注意到上述语句也可以等价地写成：

```
reconstructed_dgts = projdgt @ pca.components_ + pca.mean_
```

其中，对零均值的修正被明确表示出来。这也清楚地表明，设置 `reconstructed_dgts` 的语句只是上述 $R_i$ 公式的一个实现。

将第 $i$ 张图像/行 $R_i$ 视为像素的函数 $f$，将上述 $R_i$ 的公式视为求和是有启发性的：

$$f(x) = a_0\phi_0(x) + a_1\phi_1(x) + \cdots a_9\phi_9(x)$$

其中

$$a_k = [\sigma_k u_k]_i, \quad \phi_k = v_k,$$

即，数字 $a_k = [\sigma_k u_k]_i$ 表示以 **基图像** $\phi_k = v_k$ 为基的展开系数，而 $x$ 代表64个像素中的一个。从这个角度看，PCA 所做的是将 $f$ 的10项公式拟合到包含1797张图像的数据集上。虽然这让人联想到回归，但请注意两个重要区别：

- PCA 找到了基 $\phi_k$（而回归需要将 $\phi_k$ 作为输入）。
- 系数 $a_k$ 对于每个数据行都会变化（不像回归中对于整个数据集是固定的）。

总而言之，**PCA 自动找到一个高效的基（或 *特征* 集）来表示数据**。（相比之下，回归需要你提供一个基 $\phi_k$ 作为输入，以输出最佳拟合系数 $a_k$；例如，参见我们之前见过的曲线拟合示例。）这体现了监督学习和无监督学习之间的一个区别。

## XVI.9 PCA 用于降维

上图中左侧（PCA）和右侧（原始数据）的图像强烈暗示了以下解释：原始的64维数据集实际上可能在10维空间中就能得到很好的表示！

当然，数字10是任意的，在一个包含10个数字图像的数据集中，它有点像误导。如果数据本身能引导我们找到它所拥有的相关维度的数量，那会更好。这就是 `explained_variance_ratio` 变得有用的地方。让我们回到完整的 PCA 并检查这个数组。回想一下，这是一个总和为1的数组，因此它的 *累积和* 表示我们离完全表示数据还有多近。

```
[49] : pca = PCA().fit(digits.data)
     plt.plot(np.cumsum(pca.explained_variance_ratio_))
     plt.grid(True)
     plt.xlabel('number of components')
     plt.ylabel('cumulative explained variance');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_183_0.png)

显然，使用10个成分，我们离累积和为1还很远。如果我们选择，比如说30个成分，我们离收益递减点会近得多，保留了大约95%的方差。

```
[50]: pca = PCA(n_components=30).fit(digits.data)
dgt = pca.fit_transform(digits.data)
fig = plt.figure(figsize=(6, 2))
axl, axr = fig.subplots(1, 2)
im0 = dgt[0, :] @ pca.components_ + pca.mean_
axl.imshow(im0.reshape(8, 8), cmap='binary')
axr.imshow(digits.images[0], cmap='binary');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_183_1.png)

换句话说，64维数据集可以有效地降维到30维数据集，同时保留95%的方差。（根据我们之前在 SVD 讲座中的讨论，你当然也可以将这个关于方差的陈述转化为 Frobenius 范数中相对误差的精确度量。）总结一下，PCA 也是一个有用的降维工具。

# XVII 潜在语义分析

2020年6月1日

在信息检索系统的研究中，一个基本问题是如何从大量文档集合中根据用户查询提取文档。一种简单的方法是挑选出所有包含查询词的文档。有没有更“智能”的方法？文档通常具有相互关联的 *概念*，如果查询能够匹配到一个概念，那么提取出的结果可能看起来更智能。文档是用自然语言编写的，使用了大量的 *词汇*，但人们写作的主题数量通常远少于他们使用的词汇数量。潜在语义分析（LSA）是一种将 *概念* 与比 *词汇* 空间维度低得多的空间相关联的技术，以帮助完成信息检索这一复杂任务。

当然，有许多细节需要解决。如何将词汇与向量空间关联起来？如何在这个空间中识别主题？如何表示查询？因此，这本身就是一个完整的研究领域也就不足为奇了：例如，参见 [MR5]。然而，我们能够窥探这个机制，因为 LSA 中使用的基本数学工具是你已经知道的，即 **SVD**。

我相信昨天的新闻在你脑海中挥之不去，人类的最好与最坏都展现在眼前。令人震惊的警察暴力事件和成功的宇航员发射占据了新闻头条。由于无法将这些新闻从脑海中抹去，我将使用当前新闻中的句子来介绍 LSA。

下图是通过 LSA 对本讲座中制作的二维空间中的 *四条新闻标题* 进行解释得到的，它很可能代表了这个国家的现状。今天的讲座将向你展示如何分析文本，并以图形方式显示词汇及其明显的联系，如下所示。

![](img/05657437dd5f364bae70a1ac707c2a6f_185_0.png)

如果这是这个国家现状的代理指标，那么我们此刻从这里走向何方似乎至关重要。

## XVII.1 自然语言处理

使用几条标题，我们制作了一个文本文档 *语料库*，以说明 LSA 的基础知识，将其表示为一个 python 字典，下面称为 c。

```
[1]: c = {'May31':
        'Two crises convulse a nation: a pandemic and police violence',

        'May30a':
        'Nation’s first astronaut launch to orbit from home soil in nearly a decade',

        'May30b':
        'Death of George Floyd at the hands of police set off protests',

        'May27':
        'SpaceX launch of NASA astronauts is postponed over weather'}
```

在这个语料库中，`c['May31']` 是一个 *文档*，而 `c` 还有另外三个文档。每个文档由许多单词或 *术语* 组成。我们需要简化自然语言的复杂性才能进行计算。在此向在座的作家们致歉，我们采取以下观点：单词的顺序、词形变化和动词变位，以及冠词和介词等常用词都是无关紧要的。然后，我们将 *概念* 视为剩余词根的关联，这些关联通过它们在文档中的共同出现来标记。LSA 只有在以下假设下才有用：随着文档语料库变大，语义上相近的词汇会出现在相似的文档中。

即使对于一个小语料库，应用上述语言简化也是一项繁重的工作，如果你试图从头开始的话。但值得庆幸的是，有几个 python 模块擅长自然语言处理（NLP）。下面，我将使用 spaCy，这是 python NLP 工具集最近新增的模块之一。（请安装它，并确保安装他们的英语数据集 `en_core_web_sm`，例如通过 `python3 -m spacy download en_core_web_sm`，然后再继续。）

```
[2]: import spacy
from spacy import displacy

### Install dataset: python3 -m spacy download en_core_web_sm
nlp = spacy.load('en_core_web_sm')
```

考虑我们语料库中的第一个句子。

```
[3]: doc0 = nlp('Two crises convulse a nation')
```

spacy 模块能够处理句子，并识别名词、动词、直接宾语及其相互关系。在下面的单元格中，处理完一个句子后，结果被保存为 SVG 图像。然后，保存的图像在下一个单元格中作为图像显示。

```
[4]: svg = displacy.render(doc0, style="dep", jupyter=False)
with open('../figs/sentence0.svg', 'w') as f: f.write(svg)
```

![](img/05657437dd5f364bae70a1ac707c2a6f_186_0.png)

在 Jupyter notebook 中，也可以通过指定 `jupyter=True` 来直接渲染生成的图像（而无需将图像保存到文件）。这里有一个例子。

```
[5]: doc1 = nlp('SpaceX launch of NASA astronauts is postponed over weather')
displacy.render(doc1, style='ent', jupyter=True, options={'distance':90})
```

<IPython.core.display.HTML object>

以防您不是在 Jupyter notebook 中阅读本文，且图像无法在您的阅读设备上正常显示，我在此重新呈现了 displacy 生成的图像：

**NASA ORG** 宇航员的 SpaceX 发射因天气原因推迟

从标注的句子中可以看出，该模块甚至能识别现实世界中的一些命名实体：它知道 NASA，但还不知道 SpaceX！（我们将在本讲后面通过添加自己的命名实体术语来解决这个问题。）

我们将使用该包的**分词**和**词形还原**功能。分词是通过空格等分隔符将句子或文档划分为单词的过程。词形还原是识别单词所谓“词元”的过程，这使我们能够将单词的各种屈折形式归为一类。以下是上述句子进行分词和词形还原的结果。请注意，原始找到的单词“astronauts”和“postponed”在输出中发生了变化。

```python
[w.lemma_ for w in doc1 if not w.is_stop]
```

```
['spacex', 'launch', 'NASA', 'astronaut', 'postpone', 'weather']
```

这里我们还移除了**停用词**，即由 NLP 程序预先识别和分类的语言中最常见的单词集合。在上面的例子中，单词“of”、“is”和“over”已被移除。如果您使用以下导入语句，可以查看 spacy 的所有停用词集合。

```python
from spacy.lang.en.stop_words import STOP_WORDS
```

## XVII.2 词项-文档矩阵

LSA 的重要数学对象是**词项-文档**矩阵，其行对应词项，列对应文档，位置 (t,d) 的元素为 1 表示第 d 列的文档包含第 t 行的词项，否则为 0。（您会在文献中发现该矩阵的变体，例如转置矩阵，或超越 0/1 条目的细化版本，经常被使用。）让我们用一个快速技巧来构建这个矩阵（这里我们也要求 spacy 忽略标点符号）。该矩阵将显示为 pandas 数据框，以便轻松可视化行和列的词项和文档标签。

```python
import pandas as pd
from scipy.sparse import lil_matrix

d = {}
for j, dok in enumerate(c.keys()):
    tokens = [w.lemma_ for w in nlp(c[dok])
              if not w.is_stop and w.pos_ != 'PUNCT']
    for t in tokens:
        d[t] = d.setdefault(t, [])
        d[t] += [j]
A = lil_matrix((len(d.keys()), len(c.keys())), dtype=int)
for i, t in enumerate(d.keys()):
    for j in d[t]:
        A[i, j] = 1
Adf = pd.DataFrame(A.toarray(), index=d.keys(), columns=c.keys()); Adf
```

| | May31 | May30a | May30b | May27 |
|---|---|---|---|---|
| crisis | 1 | 0 | 0 | 0 |
| convulse | 1 | 0 | 0 | 0 |
| nation | 1 | 1 | 0 | 0 |
| pandemic | 1 | 0 | 0 | 0 |
| police | 1 | 0 | 1 | 0 |
| violence | 1 | 0 | 0 | 0 |
| astronaut | 0 | 1 | 0 | 1 |
| launch | 0 | 1 | 0 | 1 |
| orbit | 0 | 1 | 0 | 0 |
| home | 0 | 1 | 0 | 0 |
| soil | 0 | 1 | 0 | 0 |
| nearly | 0 | 1 | 0 | 0 |
| decade | 0 | 1 | 0 | 0 |
| death | 0 | 0 | 1 | 0 |
| George | 0 | 0 | 1 | 0 |
| Floyd | 0 | 0 | 1 | 0 |
| hand | 0 | 0 | 1 | 0 |
| set | 0 | 0 | 1 | 0 |
| protest | 0 | 0 | 1 | 0 |
| spacex | 0 | 0 | 0 | 1 |
| NASA | 0 | 0 | 0 | 1 |
| postpone | 0 | 0 | 0 | 1 |
| weather | 0 | 0 | 0 | 1 |

我们可能希望将名和姓的组合视为一个单一实体，但代码还不够智能来做到这一点。我们将在介绍 LSA 的概念之后再解决这个问题。目前，请注意单词如何被表示为行向量，文档如何被表示为列向量。这足以理解 LSA 的基础，正如我们接下来所见。

## XVII.3 LSA 的思想

其思想是对词项-文档矩阵进行 SVD 分解，并使用其低秩近似，其中秩 $k$ 远小于单词数量。主要的奇异向量有望捕捉词项关联中的模式。当然，这不是一种精确的技术，但它确实为我们提供了可用于分析大量文本数据的数值工具。对于我们这个 4 文档语料库的例子，我们将使用最佳秩-2 近似（如 SVD 讲座中所讨论的），不同之处在于我们实际上不需要低秩矩阵，而是需要构成它的 SVD 分量。

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn; seaborn.set();
from numpy.linalg import norm
from scipy.linalg import svd
```

```python
u, s, vt = svd(A.toarray())
```

这是创建表示文档的数学对象的第一个重要步骤。使用最佳秩 $k$ 近似，前 $k$ 个右奇异向量用于*将每个文档表示为一个 $k$ 维向量*。

```python
k = 2 # Limit to rank k
Vt = vt[:k, :]
pd.DataFrame(Vt, columns=c.keys()) # Documents as k-vectors
```

| | May31 | May30a | May30b | May27 |
|---|---|---|---|---|
| 0 | -0.269907 | -0.829243 | -0.109002 | -0.477101 |
| 1 | 0.458490 | -0.149538 | 0.854138 | -0.194611 |

第二个重要步骤是在同一空间中将单词（或词项）表示为数学对象。与文档不同，单词/词项由前 $k$ 个左奇异向量表示，并由相关的奇异值加权。下面显示了前五个单词标记作为向量。

```python
US = u[:, :k] @ np.diag(s[:k])
usp = pd.DataFrame(US, index=d.keys()) # Words as k-vectors
usp.head()
```

| | 0 | 1 |
|---|---|---|
| crisis | -0.269907 | 0.458490 |
| convulse | -0.269907 | 0.458490 |
| nation | -1.099150 | 0.308952 |
| pandemic | -0.269907 | 0.458490 |
| police | -0.378909 | 1.312628 |

在这样一个小例子中，许多单词被映射到同一点。换句话说，我们的小型语料库中没有足够的数据来区分这些单词。尽管如此，即使在我们非常小的数据集中，看到单词之间基于词向量差异程度的关联也是非常有趣的。忽略词向量的大小，可以使用不同于范数的方法来衡量两个词向量（都从原点出发）之间的差异。当忽略大小时，向量之间的差异由词向量彼此之间的*角度*或角度的**余弦**来捕捉。两个大小相同的向量，如果它们角度的余弦值越小，则它们相距越远。请记住，计算两个单位向量之间角度的余弦值非常容易，因为它等于它们的点积。

```python
astronaut = usp.loc['astronaut', :].to_numpy()
crisis    = usp.loc['crisis', :].to_numpy()
police    = usp.loc['police', :].to_numpy()
```

以下是程序做出的一个奇妙关联的例子：单词 crisis 比 astronaut 更接近 police！这个结论来自下面的两个余弦计算。

```python
crisis.dot(police) / norm(police) / norm(crisis)
```

```
0.9686558216875333
```

```python
crisis.dot(astronaut) / norm(astronaut) / norm(crisis)
```

```
0.27103529721595343
```

让我们更深入地探讨一下。在我们的小例子中，由于单词是二维向量，我们可以绘制它们以查看它们在从原点测量的角度方面的分布情况。下面，原点标记为红色星号，表示词向量终点的点用单词进行了标注。

```python
w = {}; us = np.round(US, 8) # w[(x,y)] = list of words at that point
usr = list(set([tuple(us[i, :]) for i in range(us.shape[0])]))
for i in range(len(usr)):
    w[usr[i]] = []
    for j in range(usp.shape[0]):
        if norm(usp.iloc[j, :] - usr[i]) < 1e-6:
            w[usr[i]] += [usp.index[j]]
fig = plt.figure(figsize=(10, 8)); ax = fig.gca()
ax.arrow(0, 0, crisis[0], crisis[1],      width=0.015, alpha=0.3)
ax.arrow(0, 0, police[0], police[1],      width=0.015, alpha=0.3)
ax.arrow(0, 0, astronaut[0], astronaut[1], width=0.015, alpha=0.3)
ax.scatter(US[: , 0], US[: ,1], alpha=0.5)
ax.scatter(0, 0,  color='r', marker='*', s=150, alpha=0.6);
for i, key in enumerate(w.keys()):
    ax.annotate(', '.join(w[key]), (key[0], key[1]))
ax.set_xlim((-1.5, 0.7)); ax.set_ylim((-0.5, 1.5));
ax.set_title('Alignment of Word Vectors');
```

从这张图中得到的第一个启示是，词向量之间的夹角显然与之前的余弦计算结果相符。

第二个启示则更为神秘。在我们这个包含四个句子的小型语料库中，有两类新闻：一类关于暴力，一类关于探索。虽然我们人类能本能地做出这种分类，但令人惊奇的是，一些数学和几行简单的代码就能将与这两类相关的词语分隔到“词空间”的不同区域。而“国家”这个词似乎位于两类之间，这也很合理。（同一张图经过旋转、箭头修改和位置清理后，就是我在讲座开始时展示的那张。）现在你应该能理解，为什么当LSA应用于包含更多词汇、文档和隐藏关联（或潜在语义）的大型语料库时会如此有用。

## XVII.4 语言是复杂的

让我回到新闻标题这个话题。整个春季学期，坏消息不断累积，疫情及其影响如何冲击我们的国家，凸显并放大了许多系统性问题，最后又传来又一起警察暴力事件的坏消息。这一切使得上周末的几个辉煌时刻显得尤为珍贵。当SpaceX用一枚可回收火箭将NASA宇航员鲍勃·本肯和道格·赫尔利送入轨道，而这枚火箭又成功返回自主无人船时，那一刻让我们确信，我们的科学、工业和创新依然无与伦比。现在让我聚焦于这条积极的消息，并将更多关于这些激动人心进展的句子添加到我们的文本语料库中。

```
[16] : c.update(
{
    'May30Launch' :
    'Go NASA! Go SpaceX! Godspeed, Bob and Doug!',

    'NYTimes':
    'NASA and SpaceX officials more often than not ' +
    'just call the pilots of this historic mission Bob and Doug.',

    'May30NASAblog':
    'The first stage of the SpaceX rocket has landed ' +
    'successfully on the droneship, Of Course I Still Love You.',

    'May31NYTimes':
    'After a 19 hour trip, NASA astronauts Bob and Doug ' +
    'successfully docked their capsule and entered the space station.',
})
```

你看到处理真实自然语言示例的复杂性了吗？
那艘由自主机器人控制以帮助火箭着陆的海洋无人船，有一个奇特的名字：“Of Course I Still Love You”。标准的分词方法会简单地将其拆分为组成单词。最好将其作为一个整体保留。我们将在下面使用spacy的功能来实现这一点。但在此之前，以防你不知道，这艘船的奇特名字取自伊恩·M·班克斯的小说《游戏玩家》。埃隆·马斯克将他的无人船命名为此，以向班克斯致敬。让我将马斯克的一句话和班克斯小说中的一句话添加到我们的文本语料库中。

```
[17]: c.update(
{
'2015Musk':
'West Coast droneship under construction will ' +
'be named Of Course I Still Love You',

'IainBanks':
'These friends of yours are ships. ' +
'Yes, both of them. ' +
'What are they called? ' +
'Of Course I Still Love You and Just Read The Instructions. ' +
'They are not warships? ' +
'With names like that?'
})
```

为了处理像无人船名称这样的文本项，我们需要使用spacy的**短语匹配**功能。下面将三个待匹配的术语示例添加到TerminologyList中。spacy也会进行一些默认的短语匹配，例如，它将“nearly a decade”识别为一个时间单位。是否将整个短语作为一个标记，取决于我们自己。下面，我们将修改分词步骤，将所有短语保留为标记，用下划线代替空格，以便于识别。

```
[18]: from spacy.matcher import PhraseMatcher

terms = ['SpaceX',
         'Of Course I Still Love You',
         'Just Read The Instructions']

patterns = [nlp.make_doc(text) for text in terms]

matcher = PhraseMatcher(nlp.vocab)
matcher.add('TerminologyList', None, *patterns)
```

接下来，我们使用spacy的一个切片功能（称为Span）将匹配的短语捕获为标记。我们还使用spacy提供的ents属性，将*命名实体*（一个具有名称的真实世界对象）添加到文档对象中。

```
[19]: from spacy.tokens import Span

def tokensfromdoc(doc):
    d = nlp(doc)
    matches = matcher(d)
    for match_id, start, end in matches:
        term = Span(d, start, end, label='myterms')
        d.ents = list(d.ents) + [term]
    tokens = [w.lemma_ for w in d
              # no pronouns
              if w.pos_ != 'PRON'
              # no punctuations
              and w.pos_ != 'PUNCT'
              # not Beginning of a named entity
              and w.ent_iob_ != 'B'
              # not Inside a named entity
              and w.ent_iob_ != 'I'
              # not a stop word
              and not w.is_stop]
    tokens += [de.string.rstrip().replace(' ', '_') for de in d.ents]
    return tokens

def dictokens(corpora):
    d = {}
    for j, dok in enumerate(corpora.keys()):
        for t in tokensfromdoc(corpora[dok]):
            d[t] = d.setdefault(t, [])
            d[t] += [j]
    return d
```

上面的函数dictokens创建了一个字典，以词形还原后的单词为键，文档编号为值。这可以用来构建词项-文档矩阵，就像我们在初始示例中所做的那样。

```
[20]: def tdmatrix(d, corpora):
    A = lil_matrix((len(d.keys()), len(corpora.keys())), dtype=int)
    for i, t in enumerate(d.keys()):
        for j in d[t]:
            A[i, j] = 1
    return A

d = dictokens(c)
A = tdmatrix(d, c)
Adf = pd.DataFrame(A.toarray(), index=d.keys(), columns=c.keys())
```

这个数组现在有点太大了，无法在这里有意义地展示，但这里有一行中的几个元素，现在将无人船名称显示为一个单独的标记。

```
Adf.loc[['Of_Course_I_Still_Love_You'], 'NYTimes':].T
```

| | Of_Course_I_Still_Love_You |
|---|---|
| NYTimes | 0 |
| May30NASAblog | 1 |
| May31NYTimes | 0 |
| 2015Musk | 1 |
| IainBanks | 1 |

## XVII.5 查询与检索

回到讲座开始时提出的信息检索问题，让我们考虑如何处理查询。*自由文本查询*是互联网搜索中流行的一种查询形式，查询词直接输入，无需任何连接运算符。查询词可以是从语料库中提取的任何词语集合。可以通过取这些查询词向量的平均值并将其归一化为单位向量来构建查询向量。（再次说明，这不是万无一失的策略，但它是一个简单且通常效果良好的方法。）然后计算查询向量与每个文档向量之间的余弦分离度。最相关的文档被认为是与查询向量夹角最小的文档，因此它们在输出列表中首先返回。这是一个适用于小型数据集的快速实现。

```
def retrieve(querytokns, W, Vt, c):
    """给定查询词标记编号列表“querytokns”、
    从语料库c中提取的所有词向量“W”和所有文档向量“Vt.T”，
    检索与查询相关的文档。"""

    q = W[querytokns, :].mean(axis=0)
    nrm = norm(q)
    q /= nrm
    idx = np.argsort(Vt.T @ q)[::-1]
    kl = list(c.keys())
    keys = [kl[i] for i in idx]
    docs = [c[k] for k in keys]
    return docs, keys, idx
```

要在我们当前的语料库示例上使用此功能，让我们先生成词向量和文档向量。

```
[25]: uu, ss, vvt = svd(A.toarray())    # SVD & rank k approximation
k = 4
U = uu[:, :k]; S = ss[:k];
Vt = vvt[:k, :]                # Document vectors
W = uu[:, :k] @ np.diag(ss[:k])  # Word vectors
```

这是一个包含两个词“astronaut”和“first”的查询示例，以及由上述策略生成的前三个匹配文档。

```
[26]: myquery = np.where((Adf.index=='astronaut') | (Adf.index=='first'))[0]
docs, keys, idx = retrieve(myquery, W, Vt, c)
docs[:3]
```

```
['Nation's first astronaut launch to orbit from home soil in nearly a decade',
'SpaceX launch of NASA astronauts is postponed over weather',
'The first stage of the SpaceX rocket has landed successfully on the droneship, Of Course I Still Love You.']
```

第一个结果包含两个搜索词，而其他两个结果包含其中一个搜索词。下面是另一个例子，令人惊讶的是，一个不包含查询词（但肯定是我们认为相关的文档）的文档被列在前三个匹配结果中。

```
[27]: myquery = np.where(Adf.index=='droneship')[0]
docs, keys, idx = retrieve(myquery, W, Vt, c)
docs[:3]
```

```
['The first stage of the SpaceX rocket has landed successfully on the droneship, Of Course I Still Love You.',
'These friends of yours are ships. Yes, both of them. What are they called? Of Course I Still Love You and Just Read The Instructions. They are not warships? With names like that?',
'West Coast droneship under construction will be named Of Course I Still Love You']
```

让我以指出将词语映射到向量的概念正越来越多地应用于诸如自动翻译等领域，来结束对文本分析和信息检索主题的介绍。我试图通过最小化的示例来呈现这些想法，但你应该知道，文献中存在许多扩展。有些扩展很容易看出是源于计算经验的。例如，我们将在一个练习中看到的泛化，它修改了词-文档矩阵以考虑一个词在文档中出现的次数。由此产生的矩阵将具有频率加权的条目，而不仅仅是上面的0和1。这已经内置在scikit-learn的文本分析工具中，我们将在练习中使用它。

# A 练习

## A.1 练习：求和整数幂

**任务：** 编写代码计算
$$\sum_{n=1}^{N} n^i$$
对于任意整数 $i$ 和 $N$ 的值。（解决方案代码将根据正确性、可读性和简洁性进行排名。）

你如何知道你的答案是正确的？编写代码时，检查正确性很重要。初等数学告诉我们
$$\sum_{n=1}^{N} n^2 = \frac{N}{6}(N+1)(2N+1).$$

（如果你不知道这个，请证明它！）因此，你可以轻松检查你的代码是否给出了正确的答案，至少对于 $i=2$ 是如此。事实上，即使对于一般的幂 $i$，幂和也已经被研究得非常透彻，并且它们与黎曼ζ函数的关系表达式是[众所周知的](https://en.wikipedia.org/wiki/Faulhaber%27s_formula)，所以对于这个任务，确实有许多来源可以双重检查我们的代码结果。

Python有许多编写良好代码的风格指南。你可以在闲暇时浏览[PEP 8](https://peps.python.org/pep-0008/)。并花时间欣赏语言中的一个彩蛋（几个中的一个）：

```
[1]: import this
```

```
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

## A.2 练习：绘制函数图像

本练习检查你是否已学习了numpy和matplotlib的基本用法。

```
import matplotlib.pyplot as plt
import numpy as np
%matplotlib inline
```

**任务1：绘制单变量函数图像** 绘制 $\sin(x)$ 在区间 $[0, 10]$ 上的图像。

**任务2：绘制双变量函数图像** 绘制 $\cos(\sqrt{x^2 + y^2})$ 在 $(x, y) \in [-5, 5] \times [-5, 5]$ 上的图像。

## A.3 练习：传递函数参数

在编写数学算法时，了解你的程序是否进行了不必要的复制非常重要。复制大型矩阵代价高昂。考虑这个简单函数，其中 $w$ 可能是矩阵、向量、列表或字符串等。

```
def twice(w):
    """Replace w by 2*w"""
    w *= 2
```

考虑一个场景，你创建一个对象 $v$ 然后将其发送到此函数，如本例所示：

```
v = [2, 5, 1]
twice(v)
```

**任务：** 你的任务是确定当你调用 `twice(v)` 时，$v$ 是否被复制。换句话说，当你将 $v$ 作为参数传递给 `twice` 时，Python是否隐式地进行了 $v$ 的深拷贝？至少针对以下两种情况回答：

- $v$ 是一个numpy数组
- $v$ 是一个字符串

解释你的观察结果。

## A.4 练习：分段函数

**任务：** 编写一个高效的基于numpy的代码，计算

$$f(x) = \begin{cases} x \sin(x^2) & \text{if } x < 0, \\ \cos(x) & \text{if } x \ge 0 \end{cases}$$

在区间 $[-5,5]$ 上1000001个均匀分布点的值。计时并绘制函数图像。

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
```

## A.5 练习：行交换

**任务：** 考虑以下用于交换numpy数组A的行i和行j的简单python代码。

```
def swaprow(i, j, A):
    tmp = A[i, :]
    A[i, :] = A[j, :]
    A[j, :] = tmp
```

如果这有问题（正确性？效率？优雅性？简洁性？），请解释它们，并生成一个更好的函数。（请在检查其他任何事情之前先检查正确性。）

## A.6 练习：平均矩阵

**任务：** 创建一个 $n \times n$ 矩阵，其对角线、$k$ 条超对角线和 $k$ 条次对角线上的条目为1，其余条目为零。例如，对于 $k = 2$ 和 $n = 6$，矩阵如下所示

```
[[1., 1., 1., 0., 0., 0.],
 [1., 1., 1., 1., 0., 0.],
 [1., 1., 1., 1., 1., 0.],
 [0., 1., 1., 1., 1., 1.],
 [0., 0., 1., 1., 1., 1.],
 [0., 0., 0., 1., 1., 1.]]
```

现在修改每行中的单位条目为另一个常数，使得矩阵的所有行和等于1。我们将得到的矩阵称为平均算子 $A$。创建 $A$ 矩阵后，执行以下任务：

- 将A应用于一个向量 $x$，其条目为 $x_j = (-1)^j$，例如对于 $n = 20$ 和 $k = 2$，并评论结果向量。
- 将A应用于一个向量，其条目为 $f(x) = x^2 + 2\sin(10x)$ 的值，例如在区间 $[0, 10]$ 上 $n = 1000$ 个等距点，且 $k = 100$。

在两种情况下，研究改变 $k$ 的影响，报告任何边缘效应，并讨论你的观察结果。

## A.7 练习：微分矩阵

**任务：** 创建一个 $(n-1) \times n$ 矩阵 $D$，其性质是当它应用于向量 $f \in \mathbb{R}^n$ 时，我们得到 $Df \in \mathbb{R}^{n-1}$，其条目为

$$[Df]_i = f_{i+1} - f_i, \quad i = 0, 1, \dots, n-1.$$

使用numpy的diag工具快速创建D。令 $x_j = jh$，其中 $h$ 是某个正网格间距。如果 $f_j$ 等于某个可微函数 $f$ 在 $x_j$ 处的值 $f(x_j)$，那么 $h^{-1}Df$ 产生 $f$ 导数的近似值，因此我们将 $h^{-1}D$ 称为微分矩阵。

```
import numpy as np
from numpy import diag
```

- 应用 $D$ 获得 $f(x) = \sin(x)$ 导数的近似值，绘制结果，并验证你得到预期结果。
- 应用 $D$ 获得 $f(x) = x^2 + 2\sin(10x)$ 在一千个或更多等距 $x$ 值处的导数近似值。绘制结果。尝试将上一个练习中的平均算子加入混合会发生什么。

**可选额外任务：** 如果你还没有安装scipy，请安装它。然后使用scipy.sparse模块中的以下工具将D创建为稀疏矩阵（不存储零）：

```
from scipy.sparse import diags
```

将稀疏微分矩阵应用于上述函数，并注意是否有任何性能提升。

## A.8 练习：成对差

**任务：** 给定一个一维numpy数组 $x$，用一行代码生成二维numpy数组 $D$，其条目为

$$D_{ij} = x_i - x_j$$

```
import numpy as np
x = np.random.rand(5)
```

## A.9 练习：Hausdorff距离

**任务：** 给定平面中两个点集 $P$ 和 $Q$，计算集合 $P$ 和 $Q$ 之间的Hausdorff距离。$P$ 和 $Q$ 之间的Hausdorff距离，此处记为 $H(P, Q)$，定义如下。令

$$h(P, Q) = \max_{p \in P} \min_{q \in Q} \|p - q\|$$

其中，对于任何 $p \in \mathbb{R}^2$，符号 $\|p\|$ 表示欧几里得距离 $\sqrt{p \cdot p}$。使用此定义，Hausdorff距离定义为

$$H(P, Q) = \max [h(P, Q), h(Q, P)].$$

```
import numpy as np
P = np.random.rand(5, 2)
Q = np.random.rand(7, 2)
```

## A.10 练习：$k$ 近邻

**任务1：** 编写一个函数，给定平面中的有限点集和一个整数 $k$，使用numpy的向量化工具找到集合中每个点的 $k$ 个最近邻。

**任务2：** 将你的函数应用于这个点集，其中 $k = 3$。从每个点到其 $k$ 个最近邻绘制箭头。

```
import numpy as np

P = np.array([[0,0], [0.2, 0.22], [0.1, -0.1],
              [1,1], [1.1, 0.9], [0.8, 0.9], [1.1, 0.63],
              [0.58, -0.1], [0.63, 0.1], [0.67, -0.3], [0.8,-0.23],
              [0.8, 0.6]])
k = 3
```

![](img/05657437dd5f364bae70a1ac707c2a6f_201_0.png)

## A.11 练习：捕食者-猎物模型

假设丛林中兔子（用 $r(t)$ 表示）和狐狸（用 $x(t)$ 表示）在时间 $t$ 的种群数量由以下常微分方程组建模：

$$\frac{dr}{dt} = \alpha r - \beta rx$$
$$\frac{dx}{dt} = \delta rx - \gamma x$$

其中 $\alpha = 1.1$，$\beta = 0.4$，$\delta = 0.1$，$\gamma = 0.1$。

**任务 1：** 给定初始条件 $r(0) = 5$ 和 $x(0) = 2$，求解 $r(t)$ 和 $x(t)$，并绘制 $0 \le t \le 70$ 区间内的解曲线。

**任务 2：** 解的相图由不同 $t$ 值对应的点 $(x(t), r(t))$ 构成。请准备一幅图（*相图*），其中包含例如 10 个解的相图，每个解对应随机选择的初始值 $r(0)$ 和 $x(0)$（取值范围在 1 到 9 之间）。

**任务 3：** 该系统有两个平衡点。求解它们，并在你的相图中标记出来。

## A.12 练习：列空间

**任务 1：** 你已经知道，一个 $m \times n$ 矩阵 $A$ 的 SVD（奇异值分解）可以给出值域（列空间）的一组基。请为给定的矩阵计算这组基。

另一种获得值域基的方法是使用 QR 分解，该方法也在 `scipy` 中实现。请仔细阅读链接的 QR 文档页面。然后，分别使用 QR 分解和 SVD 计算给定矩阵 A 的列空间的一组基。

**任务 2：** 检查你用两种方法得到的列*空间*（不是基）是否相同。（你会如何检查两个给定的基是否张成同一个空间？）

**任务 3：** 对于一个 $500 \times 500$ 的随机矩阵，哪种方法更快？

```python
import numpy as np
from scipy.linalg import svd, qr

A = np.array([[1, -2, 3, -3], [2, -4, 9, -2], [-3, 6, -9, 9]])
```

## A.13 练习：零空间

**任务 1：** 使用 SVD 求给定矩阵 $A$ 的零空间。

**任务 2：** 使用 QR 分解求同一矩阵 $A$ 的零空间。利用线性代数定理：矩阵 $A$ 的零空间等于其转置 $A^t$ 的值域的正交补。（你会如何从完整的 QR 分解中提取正交补？）

**任务 3：** 检查上述两种方法得到的答案是否张成同一个空间。

```python
import numpy as np
from scipy.linalg import svd, qr

A = np.array([[1, -2, 9, 5, 4], [1, -1, 6, 5, -3], [-2, 0, -6, 1, -2],
              [4, 1, 9, 1, -9]])
A
```

```
array([[ 1, -2,  9,  5,  4],
       [ 1, -1,  6,  5, -3],
       [-2,  0, -6,  1, -2],
       [ 4,  1,  9,  1, -9]])
```

## A.14 练习：从字典创建 Pandas 对象

```python
import pandas as pd
```

虽然 numpy 数组使用*隐式定义*的整数索引来访问值，但 pandas 对象具有与值关联的*显式定义*的索引，这是与 python 字典结构共享的一个特性。开始我们的 pandas 练习，首先将字典转换为 pandas 对象。

**任务：**

- 1. 将 d0 转换为相应的 pandas 对象 pd0。

```python
d0 = {2: 'a', 1: 'b', 3: 'c'}
```

- 2. 对 pd0 的索引进行排序。
    （注意：较新版本的 pandas 不会对字典键进行排序。）

- 3. 将 d1, d2（一起）转换为 pandas 对象 dd。

```python
d1 = {'a': 1, 'b': 2}
d2 = {'b': 3, 'c': 4}
```

- 4. 给出在 dd 上进行索引和切片的示例。

在 pandas 中，*索引*指的是通过列名访问列，其语法类似于通过键访问字典，而*切片*指的是像 numpy 一样访问行。

- 5. 给出在 dd 上进行隐式和显式索引的示例。

- 6. 使用不同的轴向前填充和向后填充缺失值。

## A.15 练习：鸢尾花数据集

统计可视化包 `seaborn` 附带了著名的鸢尾花数据集。你的练习是用一行代码来解决下图之后提到的两个任务。

```python
import pandas as pd
%matplotlib inline
import seaborn; seaborn.set()

iris = seaborn.load_dataset('iris')
```

下图由以下代码生成：

```python
seaborn.pairplot(iris, hue='species');
```

![](img/05657437dd5f364bae70a1ac707c2a6f_204_0.png)

**任务 1：** 绘制每个物种花萼尺寸的平均值的条形图。

**任务 2：** 找出每个物种花瓣尺寸的最小值、最大值和平均值。

## A.16 练习：股票价格

```python
import pandas as pd
%matplotlib inline
```

如果你安装了 pandas_datareader，请使用以下代码下载当前股票价格：

```python
import pandas_datareader.data as web
s = web.DataReader(['AAPL', 'GOOG', 'TSLA'], data_source='yahoo', start='2020')
```

或者，从保存了截至昨日数据的文件中加载。从 D2L 下载该文件并将其移动到正确的位置，以便以下单元格能够运行。

```python
s = pd.read_pickle('../../data_external/stock_prices.pkl')
```

无论哪种方式，你最终都会得到一个数据框 s，其中包含三只科技股的三类价格。

**任务：**

- 查看此数据是否使用了分层索引（MultiIndex）。
- 访问并绘制 AAPL 在数据中所有交易日的收盘价。
- 打印昨天所有三只股票的收盘价。
- 提取一个不包含 MultiIndex 的较小数据框，其中仅包含 TSLA 数据。

## A.17 练习：泰坦尼克号乘客

泰坦尼克号于 1912 年沉没，船上有超过 2000 名乘客，包括数百名前往美国的移民以及一些世界上最富有的人。seaborn 库提供了一个较小的、匿名化的泰坦尼克号乘客数据集。没有身份信息，我们无法区分贫穷的移民和富人，但数据设法以其他方式讲述了一个故事。你在这个练习中的任务是回答一系列来自数据的问题，从平凡的问题开始，到最后谁幸存下来。

```python
import numpy as np
import pandas as pd
import seaborn
```

```python
t = seaborn.load_dataset('titanic')
t.head()
```

| | survived | pclass | sex | age | sibsp | parch | fare | embarked | class |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 3 | male | 22.0 | 1 | 0 | 7.2500 | S | Third |
| 1 | 1 | 1 | female | 38.0 | 1 | 0 | 71.2833 | C | First |
| 2 | 1 | 3 | female | 26.0 | 0 | 0 | 7.9250 | S | Third |
| 3 | 1 | 1 | female | 35.0 | 1 | 0 | 53.1000 | S | First |
| 4 | 0 | 3 | male | 35.0 | 0 | 0 | 8.0500 | S | Third |

| | who | adult_male | deck | embark_town | alive | alone |
|---|---|---|---|---|---|---|
| 0 | man | True | NaN | Southampton | no | False |
| 1 | woman | False | C | Cherbourg | yes | False |
| 2 | woman | False | NaN | Southampton | yes | True |
| 3 | woman | False | C | Southampton | yes | False |
| 4 | man | True | NaN | Southampton | no | True |

**任务：** 本练习旨在回答以下问题。

- 数据集中描述了多少名乘客？
- `who` 列中有多少个不同的值？
- 你在每个数据列中发现了多少个缺失值？
- 数据中是否包含年龄超过 60 岁的乘客？有多少？
- 乘客年龄分布是怎样的？（绘制图表。）
- 乘客年龄分布的 3-分位数是多少？

（有限样本通过 $q$-分位数被划分为 $q$ 个大小几乎相等的子集。2-分位数是中位数。）

- 你将如何删除所有没有登船数据的乘客？
- 乘客支付的平均、最低和最高票价是多少？
- 不同舱位等级的乘客比例如何？
- 每个旅行舱位等级中女性与男性的比例是多少？
- 幸存者的比例是多少？

（这个比例有时被称为*存活率*——尽管这个名称不恰当，因为这里没有“率”可言；问题是要计算一个无量纲的比例。）

- 男性和女性乘客的存活率是否不同？
- 头等舱、二等舱和三等舱乘客的存活率是否不同？
- 如何打印一个显示存活率与舱位等级和性别关系的表格？
- 如何打印一个表格，显示每个性别和船舱的幸存者人数和平均票价？

## A.18 练习：动画

令 $x$ 表示空间区间 $[0, 10]$ 中的一个点，令 $t > 0$ 表示时间，并令

$$f(x, t) = \frac{1}{2}(x + t)^2 + 2\sin(10(x - t)).$$

以下任务需要在 .py python 文件中完成（而不是在 jupyter notebook 中）。

## A.19 练习：保险公司

一家保险公司初始储备金为1000美元。公司每天赚取100美元，并每日将其加入储备金。然而，该公司从事风险极高的业务：每天有概率 $q = 0.46$ 可能收到索赔，这将要求其在收到索赔当天从储备金中支付200美元。

**问题1：** 保险公司最终耗尽储备金并破产的概率是多少？

（提示：[赌徒破产]中赌徒 $G$ 的情况与保险公司并无太大不同：每局结束时，赌徒 $G$ 的筹码会增减一枚；每天结束时，保险公司的储备金会增减100美元。当 $G$ 没有筹码可玩时，$G$ 就破产了；当保险公司的储备金降至0时，它就破产了。）

**问题2：** 公司的储备金应为多少，才能使公司破产的概率低于0.1%？

## A.20 练习：小图上的概率

考虑在以下小图上进行随机游走，图中给出了指定概率，并回答所提出的问题。

![](img/05657437dd5f364bae70a1ac707c2a6f_207_0.png)

**任务1：**

在这个马尔可夫链中，从一个状态到达另一个状态（任意步数）的概率是多少？通过观察图来回答，并用特征向量验证结果是否符合预期。

![](img/05657437dd5f364bae70a1ac707c2a6f_208_0.png)

**任务2：**

对于下面的每个问题，先从图中猜测答案，然后验证你的计算方法是否给出预期的答案。

- 从 $B = \{3\}$ 出发，在任意步数内到达 $A = \{0,1,2\}$ 的概率是多少？
- 从 $B = \{0,1,2\}$ 中的任意状态出发，在任意步数内到达 $A = \{3\}$ 的概率是多少？
- 这是一个吸收马尔可夫链吗？使用你学过的两种方法验证答案是否相同。

**任务3：**

![](img/05657437dd5f364bae70a1ac707c2a6f_208_1.png)

- 从剩余状态到达 $A = \{0,1,2\}$ 的命中概率是多少？
- 从剩余状态到达 $A = \{4,5,6\}$ 的命中概率是多少？
- 从剩余状态到达 $A = \{3\}$ 的命中概率是多少？

**任务4：**

![](img/05657437dd5f364bae70a1ac707c2a6f_208_2.png)

- 从状态1出发，在任意步数内到达状态0的概率是多少？
- 从状态3出发，在任意步数内到达状态6的概率是多少？

## A.21 练习：Ehrenfest 思想实验

以下思想实验在物理学中广为人知。从一个被分成两个相等部分的盒子开始。每一半包含许多空气分子。重复进行以下实验：在每一步中，从一半中随机选择一个分子并将其移动到另一半。如果我们从每一半的分子数量不等开始，长期会发生什么？

在概率文本中，这个实验是用“Ehrenfest 罐子”进行的。有两个罐子，总共包含 $2k$ 个球。在每一步中，随机选择一个球，并将其从所在的罐子移动到另一个罐子。

**任务1：** 将该过程建模为马尔可夫链。选择第一个罐子中的球数作为状态。编写一个函数，为一般的 $k$ 生成转移矩阵 $P$。打印出 $k = 2$（应为5 x 5）的转移矩阵。绘制 $k = 2$ 情况下该链的有向图。

**任务2：** $P$ 是不可约的吗？

**任务3：** 当 $n \rightarrow \infty$ 时，$P^n$ 是否收敛？

**任务4：** 绘制 $k = 100$ 时该马尔可夫链的平稳分布。

## A.22 练习：大型图的幂法

在讲座中，我们使用了 `eig` 函数来计算 pagerank。由于这不适用于大型图，我们采用讲座中的另一个想法：pagerank 向量作为正随机矩阵主特征值的特征向量，是序列

$x, \quad (P^t)x, \quad (P^t)^2x, \quad (P^t)^3x, \quad \dots,$

的极限，我们可以通过计算来逼近它。这是*幂法*的一个实例，这是数值分析中研究充分的一个主题。该方法只需要*重复应用*矩阵 $P^t$（并且不需要通用特征值求解器中具有更多内存开销的其他操作）。本练习向你展示随着图规模增大，使用通用特征值求解器的实际问题，并要求你实现幂法以能够在大型图上求解。

**任务1：** 计算赌徒破产中 $p = 0.4, N = 10$ 的马尔可夫链的平稳分布。（使用 `eig` 完成此任务。）你是否得到多个平稳分布？

**任务2：** 考虑随机游走的邻接矩阵（与 $p$ 无关）并引入重启概率。使用它，计算 $N = 10$ 且重启概率 $r = 0.1, 0.01, 10^{-3}, \text{和 } 10^{-4}$ 时马尔可夫链所有状态的 pagerank。

**任务3：** 计算 $r = 0.1, N = 1000$ 时破产状态的 pagerank。在你的计算环境中，继续使用 eig 时，增加 $N$ 还能走多远？

**任务4：** 将正随机矩阵 $P$ 的幂法实现为一个 python 函数，输入如下所示。

```python
def powerP(x, aPt, r=0.1, maxn=1000, tol=1e-10):
    """ Apply power iterations to a positive stochastic matrix P.
    INPUTS:
    - x: initial probability distribution for the power method,
    - aPt: function that returns P.T @ x given x
    - r: restart probability,
    - maxn: apply at most 'maxn' power iterations
    - tol: quit if successive iterations differ by less than 'tol'.
    OUTPUT: Vector of pageranks if converged. """
```

此函数应从一个随机的初始概率分布 $x$ 开始，并计算 $(P^t)^n x$，其中 $n$ 递增，直到 $\|(P^t)^n x - (P^t)^{n-1} x\|$ 小于给定的输入容差。为了节省内存和浮点运算，你*不应在内存中创建转移矩阵 $P$*，而应创建一个*函数*来将 $P^t$ 应用于向量，并将该函数作为参数之一 aPt 传递给 powerP 函数。

将你的函数应用于计算 $r = 0.1, N = 100000$ 时破产状态的 pagerank。

## A.23 练习：Google 的玩具图

在 [SNAP (Stanford Network Analysis Project)](https://snap.stanford.edu/)，你会找到一个大型图数据集（超过500万条边），名为 *Google Web Graph*。（此图由 Google 为编程竞赛发布。）下载此图，检查文件并猜测格式。你需要将此数据加载到计算机内存中以解决此练习。仔细思考你将使用什么工具，以免内存耗尽。

**任务：** 设置重启概率 $r = 1 - 0.85$，计算此图上所有顶点的 pagerank。重用你在*练习：大型图的幂法*中编写的幂法函数。

```python
import os
import urllib
import shutil
import numpy as np
```

```python
### The file is located here:
url = "https://snap.stanford.edu/data/web-Google.txt.gz"

### Download and copy it here using the code below:
f = '../../data_external/web-Google.txt.gz'

if not os.path.exists(f):
    r = urllib.request.urlopen(url)
    fo = open(f, 'wb')
    shutil.copyfileobj(r, fo)
    fo.close()
```

## A.24 练习：大气二氧化碳上升

**任务：** 重新考虑作业中关于大气 CO₂ 水平上升的问题。使用你已经为作业下载的数据，现在通过回归拟合二次曲线。由于二次函数的导数可以手动计算，你将能够估计回归拟合的变化率，并解决之前的作业任务：为决策者提供关于 *CO₂ 增长率* 是否在增加的“是或否”答案。

## A.25 练习：卵巢癌数据

下载并将数据文件 ovariancancer.npy 复制到 data_external 文件夹。此文件包含216名患者的数据，其中前121名患有卵巢癌，其余95名未患。对于每位患者，提供了通过4000次光谱测量获得的某些生物标志物的表达。原始数据来源是 ccr.cancer.gov。该数据也与 Matlab® 一起打包，并维护了一个在线文档页面。高维生物和遗传数据集通常高度相关，即可以预期患者在基因和生物标志物上有显著重叠。因此，此类数据集通常受益于 PCA 和降维。在本练习中，你将处理一个体现此类降维的真实数据集。

```python
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
%matplotlib inline
import numpy as np
X = np.load('../../data_external/ovariancancer.npy')
X.shape
```

```
(216, 4000)
```

**任务1：** 将4000变量数据投影到其前3个主成分上，并在三维图中查看投影。

**任务2：** 绘制此数据集的累积解释方差。将数据从4000维限制到3维时，损失的方差百分比是多少？需要多少维度才能保留95%的方差？

## A.26 练习：特征脸

在本练习中，你将对一个大型人脸图像库应用PCA，以提取图像中的主要模式。该数据集名为*Labeled Faces in the Wild*，简称*LFW*，（[来源](https://vis-www.cs.umass.edu/lfw/)），在计算机视觉和人脸识别领域广受欢迎。它由超过一千张来自互联网的62 x 47像素人脸图像组成，前几张图像如下所示。

```python
import matplotlib.pyplot as plt
%matplotlib inline
import numpy as np
from sklearn.datasets import fetch_lfw_people    # this will download images if
faces = fetch_lfw_people(min_faces_per_person=60) # you don't already have them
fig, ax = plt.subplots(4, 7, figsize=(12, 10))
for i, axi in enumerate(ax.flat):
    axi.imshow(faces.images[i], cmap='pink')
    axi.set(xticks=[], yticks=[], xlabel=faces.target_names[faces.target[i]])
```

![](img/05657437dd5f364bae70a1ac707c2a6f_212_0.png)

**任务1：** 我们将人脸图像数据集的主成分称为*特征脸*。显示该数据集的前28个特征脸。（它们与上面显示的前28张图像几乎没有相似之处。）

**任务2：** 设$N$为在Frobenius范数相对误差不超过5%的前提下，可以将数据集降维到的最小维度。求$N$。（这需要你结合在[SVD讲座](https://www.youtube.com/watch?v=H2O2bX6wSEQ)中学到的关于最佳低秩近似误差的Frobenius范数知识，以及你在[PCA讲座](https://www.youtube.com/watch?v=FgakZw6K1QQ)中刚学到的内容。）

**任务3：** 重复PCA，限制为$N$个特征脸（$N$同任务2），保留数据集中的最后七张图像。计算这最后七张图像在$N$个特征脸下的表示。它们与原始七张图像在视觉上相比如何？

**任务4：** 仅限Ariel Sharon和Hugo Chavez的图像，将它们表示（并绘制）为三维空间中的点，其坐标轴分别代表第4、5和6主轴。你是否看到这些点大致聚成两组？（本任务中排除了主方向0、1、2、3，因为它们似乎反映了光照、阴影和通用面部特征，因此可能对区分个体没有用处。）

## A.27 练习：词向量

以下语料库包含两位共和党总统的声明、一段圣经引文和三段来自互联网的引文。

```python
c = {
    'Lincoln1865':
    'With malice toward none, with charity for all ...' +
    'let us strive on to finish the work we are in ... ' +
    'to do all which may achieve and cherish a just and lasting peace, ' +
    'among ourselves, and with all nations.',

    'TrumpMay26':
    'There is NO WAY (ZERO!) that Mail-In Ballots ' +
    'will be anything less than substantially fraudulent.',

    'Wikipedia':
    'In 1998, Oregon became the first state in the US ' +
    'to conduct all voting exclusively by mail.',

    'FortuneMay26':
    'Over the last two decades, about 0.00006% of total ' +
    'vote-by-mail votes cast were fraudulent.',

    'TheHillApr07':
    'Trump voted by mail in the Florida primary.',

    'KingJamesBible':
    'Wherefore laying aside all malice, and all guile, and ' +
    'hypocrisies, and envies, and all evil speakings',
}
```

**任务1：** 使用scikit-learn的CountVectorizer构建词-文档矩阵，特别注意行和列分别对应什么（并与LSA讲座进行比较）。将其显示为带有单词和文档键标签的数据框。CountVectorizer是否对单词进行了词形还原？

**任务2：** 结合CountVectorizer（参见其文档字符串获取帮助）和你使用spacy词形还原（根据你在LSA讲座中学到的内容）编写的分词函数。重新构建词-文档矩阵。显示你的答案。（你的矩阵大小将取决于你是否使用了CountVectorizer的stop_words='english'参数，甚至可能取决于你使用的spacy版本，因为词形还原在不同版本中有所变化。）

**任务3：** 使用LSA，根据你在任务2中得到的词-文档矩阵，计算所有文档和单词的三维表示。打印出`vote`的向量表示（这显然取决于矩阵）。

**任务4：** 编写一个函数来计算两个词向量张成空间之间夹角的余弦值。计算`malice`和`vote`之间夹角的余弦值。计算`mail`和`vote`之间夹角的余弦值。

**任务5：** 为了减弱高频词的影响，通常使用TF-IDF矩阵代替词-文档矩阵。词频-逆文档频率（TF–IDF）矩阵根据[scikit-learn用户指南](https://scikit-learn.org/stable/user_guide.html)中的公式，对单词计数进行加权，该公式衡量了单词在文档中出现的频率。使用`TfidfVectorizer`计算上述语料库的TF-IDF矩阵。

**任务6：** 使用任务5的TF-IDF矩阵重新计算任务4中的两个余弦值，并进行比较。

```python
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer
import pandas as pd
```

## 项目

## B.1 作业：二分法

你的任务是实现*二分法*，用于求解方程
$$f(x) = 0$$
的解$x$。这里$f$是单个实变量$x$的实值函数，上述方程的解称为$f$的*根*。

许多非线性代数方程，例如$x = 1 + \cos x$，没有封闭形式的解。但数值方法可以通过找到$f(x) = x - 1 - \cos x$的根来找到近似解。

二分法是一种求解单个实变量$x$的函数$f(x)$根的数值方法。以下是其描述：

### 二分法

1.  从一个区间$[a, b]$开始，其中$f(x)$变号。
2.  那么在$[a, b]$中（至少）存在一个根。
3.  将区间减半，并设置中点$m = (a + b)/2$。
    - $f$在左半区间$[a, m]$内是否变号？
    - 如果是：在左区间$[a, m]$上重复（设置$b = m$）
    - 如果否：在右区间$[m, b]$上重复（设置$a = m$）
4.  在第$n$步，初始区间$[a, b]$已被减半$n$次，我们知道$f(x)$在长度为$2^{-n}(b - a)$的小子区间内必有一个根。由于根包含在此子区间内，误差$\le 2^{-n}(b - a)$。
5.  因此，当$n$满足以下条件时，我们可以停止细分：
    $$2^{-n}(b - a) \le \epsilon$$
    其中$\epsilon$是用户指定的误差容限，并取中点$m$作为根。

### 提示与建议

1.  在编码之前，用精确的算法（使用for/while、if、else等）写下你的步骤。用此来规划你将如何编写代码。
2.  编写代码的第一个版本，并确保它在测试问题上正常工作。你的代码应采用以下函数形式：

```python
def bisection(f, a, b, eps, niters):
    # Code goes here.
```

其中f、a、b和eps分别代表上述描述中的$f, a, b$和$\epsilon$，niter是最大迭代次数，在这种情况下是你将进行的初始区间最大细分次数（无论是否达到eps容限）。

3.  在你知道根的函数$f(x)$上测试你的二分法代码，例如$f(x) = \cos(x)$。一旦你确认当前代码工作正常，再进行下一步。如果你跳过这一步，请当心唐纳德·克努特所说的“过早优化是万恶之源”。
4.  重构/改进/优化：在减半区间时，你能否重用之前使用过的$f$值以使代码更高效？（当$f$的计算代价高昂时，这很重要。）另外，你是否确保包含了注释？你的函数是否有文档字符串？

## B.2 作业：大气中CO$_2$水平上升

莫纳罗亚天文台位于夏威夷大岛海拔3000多米处。美国国家海洋和大气管理局运营着该设施，并多年来一直在收集我们大气成分的数据。大气中CO$_2$的上升是气候变化的驱动因素之一，因为CO$_2$是一种温室气体。NOAA在该天文台测量CO$_2$水平，并已将其数据向所有人公开。

**任务**

在本次作业中，你的任务是

1.  使用urllib从python内部下载此数据，
2.  进行必要的数据整理以将数据放入数组，
3.  从名为average的数据列中提取测量到的CO$_2$月平均值，
4.  将月平均值绘制为时间的函数，
5.  根据此数据估计CO$_2$的变化率，以及
6.  将你估计的变化率绘制为时间的函数。

最后两项要求你尝试使用不完美的技术来估计变化率（我们在之前的课堂活动中看到过这些不完美之处）。请在作业结尾处，如果政策制定者想要一个关于*CO$_2$增长率*是否在增加的“是或否”答案，请给出你的结论。

你的评分产品应是一个jupyter笔记本，写得清晰（像学期论文一样），包括代码和图表，并对你得出图表和结论的所有步骤进行解释。

**提示**

- 这是数据可供下载的位置：

ftp://aftp.cmdl.noaa.gov/products/trends/co2/co2_mm_mlo.txt

- 数据存在空缺（阅读文件头），你可以使用numpy的掩码功能轻松移除它们。

## B.3 作业：确诊病例增长情况

### 任务

你的作业是使用[JHU-CSSE]的数据，绘制俄勒冈州、华盛顿州和加利福尼亚州的COVID-19确诊病例时间序列图。

首先，从概述讲座中复制下载/更新数据所需的代码。然后，查看你需要检查哪些文件才能获取数据以完成目标。

### 评分提交物

提交一个包含Jupyter笔记本的`.ipynb`文件，解释你如何生成该图。同时提交一个最终图表的`.png`文件。

如果你今天完成作业，你的图表将如下所示：

![](img/05657437dd5f364bae70a1ac707c2a6f_217_0.png)

但是，当然，你提交的图表应该是当天获得的图表。而我们目前都还不知道那会是什么样子。

## B.4 作业：COVID-19世界地图

### 任务

你的任务是制作一个可视化全球COVID-19病例的分级统计图。世界各国应使用阿尔伯斯等积投影显示。每个国家的病例数应通过一个合理的颜色比例尺（由你选择）来表示。

请提交三个文件：

- 1. 一个使用提交日最新可用数据的分级统计图`.png`图像文件。
- 2. 一个生成你的`.png`图像文件的`.py` Python文件（不是Jupyter笔记本）。
- 3. 一个包含从2020年1月22日到数据最新日期的分级统计图动画的`.mp4`视频文件，以及一个用于创建该动画的`.py` Python文件。

### 提示

- 制作mp4视频文件的最后一项任务比其他两项更难。请从较简单的任务开始。
- 分级统计图的示例在概述讲座中。
- 我们在“可视化地理空间数据”讲座中已经见过阿尔伯斯等积投影。
- 关于动画，请利用你在动画练习中的经验。
- 使用约翰·霍普金斯数据集。

一个数据截至2020年5月7日的示例解决方案，如果你在Jupyter笔记本中阅读，可以在下一个代码单元的输出中看到。

```
[1]: from IPython.display import Video
Video("../figs/covidworldmapanim.mp4")
```

```
[1]: <IPython.core.display.Video object>
```

或者，相同的解决方案视频可以从此网页链接下载或查看。

## B.5 作业：邻居的颜色

### 任务 1：

考虑一条简单闭合曲线被分成$n$段（弧），每段被涂成红色或蓝色。在每次迭代中，随机选择一段弧。被选中的弧然后随机选择其一个邻居，并采用该邻居的颜色。

![](img/05657437dd5f364bae70a1ac707c2a6f_218_0.png)

首先考虑$n = 3$（如上图所示）。将该过程建模为马尔可夫链。状态由弧上所有可能的颜色配置组成。回答以下问题：

- 有多少个状态？
- 画出马尔可夫链的有向图。
- 吸收状态是什么？
- 这是一个吸收马尔可夫链吗？

### 任务 2：

现在，考虑一般的$n$，而不是$n = 3$。

- 有多少个状态？
- 编写一个Python函数来计算对于一般的$n$，最终到达吸收状态的概率。（尽可能使用向量化操作。）

### 任务 3：

最后，考虑将上述设置从闭合曲线推广到环面表面。环面表面被分成$n \times n$个矩形，每个矩形具有$k$种颜色之一（参见下图示例）。该过程推广为随机选择这些矩形之一，被选中的矩形然后从其$8$个邻居之一采用一种颜色，然后重复。

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
fig = plt.figure(); ax = fig.gca(projection='3d')
angs = np.linspace(0, 2.*np.pi, 20)
theta, phi = np.meshgrid(angs, angs)
x = (2 + np.cos(theta)) * np.cos(phi)
y = (2 + np.cos(theta)) * np.sin(phi)
z = np.sin(theta)
rng = np.random.default_rng()
randind = rng.integers(5, size=x.shape)
colors = np.array(['crimson', 'coral', 'gold', 'blue', 'olive'])[randind]
ax.plot_surface(x, y, z, facecolors=colors, linewidth=1, edgecolors='k')
ax.view_init(46, 26); ax.set_zlim(-3,3);
```

![](img/05657437dd5f364bae70a1ac707c2a6f_219_0.png)

同样，将该过程建模为马尔可夫链。这个马尔可夫链出现在群体遗传学中。它向你展示了*组合爆炸*（或*维度灾难*）的一种表现，使得标准技术的计算很快变得不可行。

- 对于给定的$n$和$k$，有多少个状态？
- 将你在任务2中编写的Python函数扩展来计算这个马尔可夫链的吸收概率，例如对于$k=2, n=10$，是否可行？
- 想象将环面表面切割、展开并拉伸成一个具有$n \times n$颜色单元格网格的正方形，同时尊重从环面继承的*边界识别*。马尔可夫链的任何状态都可以因此实现为一个二维整数numpy数组（每个条目取$k$个值之一，代表颜色）。编写一个Python函数，使用numpy的随机模块模拟一般的$n$和$k$的过程。你应该会看到颜色分散、合并、迁移等，最终过程终止于一个吸收状态。
- 创建一个动画，显示在一次函数调用中获得的状态序列，例如$k=4, n=10$，从你选择的某个初始状态开始。（请注意，即使对于小的$n$和$k$，随机状态序列也可能太长而无法放入内存，因此请内置故障安全机制以避免计算机崩溃。）在环面网格或等效的平面$n \times n$网格上渲染动画。

一个解决方案动画的示例如下所示：

```
[2]: from IPython.display import Video
    Video("../figs/diversityloss.mp4", width=500)
```

[2]: <IPython.core.display.Video object>

如果视频在你的阅读设备上无法渲染，你可以从此网页链接下载。