

# 地理空间数据科学精要

101个实用Python技巧与窍门

作者

Milan Janosov

2024

## 版权页

**书名：** 地理空间数据科学精要：101个实用Python技巧与窍门

**作者：** Milan Janosov

**版权所有 © 2024 Milan Janosov**

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式（包括影印、录音或其他电子或机械方法）复制、分发或传播本出版物的任何部分，但版权法允许的简短引文用于评论和某些其他非商业用途的情况除外。如需获取许可，请写信至出版商，地址注明“收件人：许可协调员”，地址如下。

**免责声明：**

作者已尽一切努力确保本书所含信息的准确性和完整性。然而，作者对因使用本书信息而导致的任何错误、遗漏或损害不承担任何责任。内容按“原样”提供，如有更改，恕不另行通知。

**AI 免责声明：**

本书完全由 Milan Janosov 撰写。然而，在起草、编辑和校对过程中，使用了包括语言模型在内的各种 AI 工具。这些 AI 工具提供的见解和信息经过作者的审查和整理，以确保准确性、相关性和质量。作者对内容及其呈现方式承担全部责任。

**第一版：** 2024

## 目的

为这本书找到一个起点确实是一个挑战，即使在花费了无数个日日夜夜重写和修改一个又一个章节之后。因此，长话短说，我的目标很简单，就是汇编我开始处理空间数据时希望有人能交给我的那些地理空间数据科学的 Python 精要。

本书避免了过于繁重的细节和理论深度——这方面已有很棒的书籍。相反，我专注于最实用的方面和大量关于地理空间数据科学主题的 Python 编码。我的目标是向你展示如何使用 Python 进行地理空间分析，提供坚实的基础，并概述当前地理空间数据科学技术栈的不同工具和方法。鉴于该领域的快速发展，我甚至没有试图将其做成一本完美且完全详尽的指南；相反，它是一本技巧和窍门的集合，是让你开始下一个地理空间项目并加入这个令人惊叹的新兴数据分析分支的知识碎片。

虽然你现在肯定是在读一本书，但最初，我甚至不想写一本书。我原本只是想创建一个备忘单，但随着内容迅速扩展，我意识到它值得比一两个社交媒体帖子更好的包装。因此，它变成了一本关于地理空间科学的入门书。为了实现这一点，我特别感动于我的社区在社交媒体和我的课程中给予的支持。无数精彩的讨论和学习材料激励我认真地将内容整理成书本形式，使其成为易于消化、实用且可立即使用的东西。我希望这本书能实现这个目标，只有时间和你，亲爱的读者，才能告诉我在这方面有多成功。

## 为什么是现在？

我不是推销员，也没有打算向你推销地理空间数据科学。然而，我确实有两个令人信服的数据点，突显了为什么现在是深入并掌握这个领域的绝佳时机。根据 [Markets and Markets](https://www.marketsandmarkets.com/) 的数据，地理空间分析市场预计在未来几年将达到近 1500 亿美元。此外，GIS Geography 上的一篇近期文章 "[1000 GIS Applications & Uses](https://gisgeography.com/gis-applications-uses/)" 列出了整整一千个 GIS 的可能应用。虽然这些例子并非详尽的定量研究，但它们清楚地说明了空间分析从财务到应用领域的规模和多功能性。

那么，为什么是现在？当我分享写这本书的目的时，我提到我希望多年前有人能给我这些精要。这本书早已该写，也已经在我的待办事项清单上放了一年多。所以现在，我正在弥补这一点，终于将它带到生活中，并与你分享地理空间数据科学的基础知识。

## 本书包含什么？

这是一本技术书籍，涵盖十个主题，总共 101 个较小的部分，每个部分都致力于常见的地理空间分析任务。它假设读者在数据分析、统计和数学方面有一些初级经验。然而，我打算将这本书作为该领域的入门和开胃菜，因此你不需要多年的经验就能从中受益。

虽然你可以在目录中阅读整个大纲，但我也想解释结构背后的逻辑。首先，我们将学习作为数据结构的几何图形，它向我们展示了如何将地理位置与存储在表中的数据记录连接起来。然后，我们将把这些知识整合到 Pandas 和 GeoPandas 提供的 Pythonic 数据分析框架中，包括地理空间数据可视化——也称为绘制地图。接下来，我们将涵盖地图投影、空间索引和地理编码——这些主题你可能以前没有遇到过，但我们会从最基础开始讲解。

在探索了矢量数据之后，我们将用一整节来介绍栅格数据，其范围从卫星图像到本书的封面。然后，我们将探索广泛使用的众包地理空间数据平台 OpenStreetMap。最后，我们将研究两个更高级的主题：空间网络和结合机器学习的地理空间统计。这样，我旨在涵盖最典型的领域，尽管这个列表，像所有列表一样，永远不会完整。

关于章节结构的最后两点说明：每章包含编号的部分，从第一章的第 1 节开始，到最后一章的第 101 节结束。每节包括一个简短的理论介绍和对随后代码块的解释，通常辅以视觉图表和文字说明。虽然所有使用的 Python 包都在首次出现时进行了引用，但我也在书末的附录中收集了所有技术细节、环境和库版本信息。

## 本书不包含什么？

虽然涵盖的 101 个部分确实很全面，但远非完整。坦率地说，考虑到这个领域发展如此之快，我的意图既不是涵盖每一个可能的角度，也不是我认为现实可行的任务。尽管覆盖面相当广泛，但一些主题，尽管在我的日常实践中很重要且经常使用，却被有意地省略了。

我还想强调其中几个，以帮助你了解本书的内容。具体来说，本书不讨论任何 GIS 应用程序（如 QGIS 和 ArcGIS）、大数据分析框架（如 Dask 和 Spark）或从 SQL 到 DuckDB 的数据库。它也不包括基于 Web 的工具（如 Mapbox）、幕后强大的库（如 GDAL）以及快速发展的生成式 AI 领域。我的目标是保持焦点清晰且易于管理，以便深入探讨精要，而不会因过于宽泛的范围而让人不知所措。大纲中未列出的其他所有内容也超出了本书的范围。

## 这本书适合你吗？

是的，如果你符合以下情况，这本书就适合你：

-   对位置相关主题感兴趣的数据科学家或分析师。
-   计划学习数据科学的 GIS 专家。
-   热爱地图、Python 编程或两者兼爱的人。

## 为什么是我？

这是介绍我自己的部分，所以你好！我于 1991 年出生于匈牙利布达佩斯。拥有物理学和生物物理学背景，我于 2020 年获得了网络与数据科学博士学位。我曾在布达佩斯的罗兰大学和中欧大学学习和研究，在波士顿的巴拉巴西实验室和剑桥的贝尔实验室工作过。我于 2020 年入选福布斯 30 位 30 岁以下精英榜单，而 Data Science Connect 在 2023 年将我列入了他们的 99 位值得关注的数据影响者名单。我是 Towards Data Science 和数据可视化协会 Nightingale 的定期专栏作家。我的第一本书名为 DATA，于 2023 年由 OpenBooks 以匈牙利语首次出版。

我是 Geospatial Data Consulting 的创始人，Datapolis 的前联合创始人，以及 Baoba 的前首席数据科学家。此外，我曾是中欧大学的研究附属成员、欧盟委员会的研究专家以及 Maven7 的高级数据科学家。在每个角色中，我的职责都是将网络科学和空间分析付诸实践，从数据驱动的城市规划到与地理相关的保险科技产品以及全球政策制定。

我的作品曾在学术和公共媒体平台上发表，例如《自然·社会科学》、《GQ》、《泰晤士高等教育》、《新科学家》、《纽约时报》、《TechXplore》、《经济时报》、《Fosbytes》、《未来主义》、《泰晤士报》、《Phys.org》、《Gamestar》等。

## 如何联系我

有多种方式可以联系我并获取我的最新作品、研究和教程。你可以关注：

- 我在领英、X（前身为推特）、脸书和Instagram上的日常社交媒体动态。
- 我在Substack和领英上的通讯《米兰的数据科学洞见》。
- 我在YouTube、Substack和Medium上的教程《米兰的数据故事》。

或者直接访问我的网站：www.janosov.com。

## 你将获得什么

购买本书，你将获得以下内容：

- 一本.epub格式的电子书，可通过亚马逊获取。
- 一本排版精美的PDF，你可以从这里下载。
- 包含每章所有代码的原始Jupyter笔记本，可在此处访问。
- 一个requirements.txt文件，其中列出了此处使用的所有库及其版本。

## AI 免责声明

虽然这本书无疑是我自己的想法，但我也使用了多种AI工具来实现它。具体来说，我使用了ChatGPT进行头脑风暴和编辑，使用Grammarly进行语言检查，因为我的母语不是英语。这可能会引发一些问题，我已在此处回答。如果你还有更多问题，请随时联系我：

- 如果不使用AI工具，我是否能写出同等质量的作品？
    - 很可能，是的。
- 如果不使用AI工具，完成这本书是否需要更长时间？
    - 是的，它们无疑加速了这个过程。
- 我是否完全依赖AI工具来获取内容？
    - 不，内容基于我的专业知识和研究，AI工具用于增强和加速这个过程。
- AI工具是否取代了我的专业知识和判断？
    - 不，AI工具补充了我的专业知识，但最终的内容和决策权在我自己手中。
- 书中是否有AI工具特别有帮助的部分？
    - 有，尤其是在头脑风暴、组织内容、代码注释和语言润色方面。
- 是否有一个用于创建这本书的单一提示？
    - 不，相反，有数百个提示，通常需要重新运行十几次来编辑独立的部分。
- 我是否审阅和编辑了所有AI生成的内容？
    - 是的，所有AI生成的内容都经过了彻底的审阅、编辑，并在需要时进行了修正。

闲话少说，让我们开始学习，通过101个实用的Python技巧和窍门来掌握地理空间基础知识吧！

学习愉快，

米兰·亚诺索夫

## 入门指南

在这里，我想给你一些关于如何开始使用本书的建议，并分享一些我个人的最佳实践。

### 编程环境

多年来，我一直使用[Jupyter Notebook](https://jupyter.org/)进行数据分析，并结合[Anaconda](https://www.anaconda.com/)。

#### 环境安装

有多种并行的方法可以安装相关环境和库；这里，我向你展示一种我多年来在Linux和Mac上一直实践的方法。如果你更愿意听而不是读，我也制作了一个关于这个主题的[YouTube视频](https://www.youtube.com/)。

首先，你需要一个命令行终端，在其中运行以下命令来创建一个虚拟环境，例如命名为GEO。虽然OSMnx不是通常想到的头号地理空间包（即使它可能是我的最爱），但它有一个非常完善且完整的安装程序，这对我来说是迄今为止为新的空间分析环境启动和运行最快的方式：

```
conda create -n testgeo4 -c conda-forge --strict-channel-priority osmnx jupyter
```

安装完成后，对安装程序提出的任何可能问题回答“是”，然后让我们激活环境并打印它使用的Python版本：

```
conda activate testgeo4

python --version
```

在我的系统中，目前是**Python 3.12.4**。

##### 库安装概述

根据我的经验，正确安装所有地理相关依赖项可能既耗时又痛苦，这就是为什么我特别喜欢OSMnx安装程序。一旦完成，我们通常就脱离困境了，剩下的库即使在Jupyter笔记本中也足够容易安装（记住，在笔记本中安装包后，你应该重启内核）。

以下是如何快速安装库的方法，例如session_info，它告诉我们工作环境中包的确切版本：

```
import sys
!{sys.executable} -m pip install session_info
```

```
import session_info
session_info.show()
```

session_info包快速确认了我的基础设置，以及一些基本的系统信息：

```
-----
session_info        1.0.0
-----
IPython             8.26.0
    jupyter_client      8.6.2
jupyter_core        5.7.2
jupyterlab          4.2.3
notebook            7.2.1
-----
Python 3.12.4 | packaged by conda-forge | (main, Jun 17 2024, 10:11:10) [Clang 16.0.6 ]
macOS-14.3.1-x86_64-i386-64bit
-----
Session information updated at 2024-07-16 18:00
```

###### 检查并安装所有库

下面，我将为你提供完整的设置指南，按包逐个代码单元格划分。本节已在多种场景下进行了测试。但是，你仍然可能遇到一些初始安装错误。希望不会，但如果遇到——请告诉我！

首先，让我们回顾一下我们将要安装的包。这是一个快速列表，每个库将在接下来的章节中进行更详细的讨论和引用。

- **colorcet**：用于数据可视化的一组感知均匀的色彩映射。[文档](https://colorcet.holoviz.org/)。
- **contextily**：一个用于在Python地理空间可视化中添加背景地图的库。[文档](https://contextily.readthedocs.io/)。
- **datashader**：一个图形管道系统，用于快速创建大型数据集的有意义表示。[文档](https://datashader.org/)。
- **esda**：用于空间统计的探索性空间数据分析工具。[文档](https://pysal.org/esda/)。
- **folium**：一个使用Leaflet.js和Python创建交互式地图的库。[文档](https://python-visualization.github.io/folium/)。
- **geopandas**：一个开源项目，通过扩展pandas使Python中处理地理空间数据更容易。[文档](https://geopandas.org/)。
- **geopy**：一个用于地理编码、反向地理编码和获取地理坐标的Python库。[文档](https://geopy.readthedocs.io/)。
- **h3**：一个用于处理H3（六边形层次空间索引）的库。[文档](https://h3geo.org/)。
- **libpysal**：PySAL的核心库，为地理空间分析提供基础数据结构和算法。[文档](https://pysal.org/libpysal/)。
- **matplotlib**：一个用于在Python中创建静态、动画和交互式可视化的综合库。[文档](https://matplotlib.org/)。
- **mpl_toolkits**：一组扩展Matplotlib功能的实用工具包。[文档](https://matplotlib.org/stable/api/toolkits/index.html)。
- **networkx**：一个用于创建、操作和研究复杂网络的库。[文档](https://networkx.org/)。
- **numpy**：一个用于科学计算的Python基础包，提供对数组和矩阵的支持。[文档](https://numpy.org/)。
- **osmnx**：一个用于处理来自OpenStreetMap的街道网络和其他空间数据的Python包。[文档](https://osmnx.readthedocs.io/)。
- **pandas**：一个强大的Python数据操作和分析库。[文档](https://pandas.pydata.org/)。
- **plotly**：一个用于在线创建交互式、出版级图表的图形库。[文档](https://plotly.com/python/)。
- **pydeck**：一个由WebGL驱动的框架，用于大型数据集的可视化探索性数据分析。[文档](https://pydeck.gl/)。
- **random**：一个实现各种分布伪随机数生成器的模块。[文档](https://docs.python.org/3/library/random.html)。
- **rasterio**：一个用于读写地理空间栅格数据的库。[文档](https://rasterio.readthedocs.io/)。
- **rioxarray**：一个扩展xarray以处理栅格数据的库。[文档](https://corteva.github.io/rioxarray/)。
- **rtree**：一个提供空间索引以加速空间查询的库。[文档](https://rtree.readthedocs.io/)。
- **scipy**：一个用于科学和技术计算的Python库。[文档](https://scipy.org/)。
- **shapely**：一个用于操作和分析平面几何对象的库。[文档](https://shapely.readthedocs.io/)。

- **sklearn**：一个机器学习库，提供简单高效的数据分析工具。[文档](https://scikit-learn.org/stable/)。
- **spreg**：一个空间计量经济学库，是PySAL的一部分。[文档](https://pysal.org/spreg/)。
- **statsmodels**：一个用于统计建模和检验的库。[文档](https://www.statsmodels.org/stable/index.html)。
- **xarray**：一个用于处理带标签多维数组的库。[文档](https://docs.xarray.dev/en/stable/)。
- **IPython**：一个用于交互式计算的丰富架构。[文档](https://ipython.readthedocs.io/en/stable/)。
- **jupyter_client**：一个用于管理Jupyter协议客户端和服务端的包。[文档](https://jupyter-client.readthedocs.io/en/latest/)。
- **jupyter_core**：为Jupyter项目提供核心功能。[文档](https://jupyter-core.readthedocs.io/en/latest/)。
- **notebook**：Jupyter交互式笔记本。[文档](https://jupyter-notebook.readthedocs.io/en/latest/)。
- **session_info**：一个用于获取Python会话信息的库。[文档](https://github.com/jupyterlab/jupyterlab)。

###### 核心库

首先，让我们检查安装的核心部分，它始于OSMNx：

```
import osmnx as ox
```

我们将使用的另一个核心库是GeoPandas。虽然GeoPandas最近发布了新版本，但由于历史原因，我们这里仍在使用之前的某个版本。下一行代码确保我们安装了正确的版本：

```
!{sys.executable} -m pip install geopandas==0.14.4
import geopandas as gpd
```

###### 内置库

让我们确保以下核心分析库已就位：

```
import numpy as np
import scipy
import random
import pandas as pd
import matplotlib.pyplot as plt
import mpl_toolkits
```

###### 附加库安装

在本书中，我们将使用几个地理空间分析专用库。在接下来的代码块中，我们将安装它们，并通过快速导入每个库来测试它们。当我们需要特定版本的库时，会像处理GeoPandas那样进行标记。运行所有这些单元格后，您应该拥有一个可以处理整本书的工作空间。

```
!{sys.executable} -m pip install colorcet
import colorcet
```

```
!{sys.executable} -m pip install contextily==1.1.0
import contextily
```

```
!{sys.executable} -m pip install datashader
import datashader
```

```
!{sys.executable} -m pip install esda
import esda
```

```
!{sys.executable} -m pip install folium
import folium
```

```
!{sys.executable} -m pip install geopy
import geopy
```

```
!{sys.executable} -m pip install h3
import h3
```

```
!{sys.executable} -m pip install libpysal
import libpysal
```

```
!{sys.executable} -m pip install networkx
import networkx as nx
```

```
!{sys.executable} -m pip install rtree
import rtree
```

```
!{sys.executable} -m pip install plotly
import plotly.express as px
```

```
!{sys.executable} -m pip install pydeck
import pydeck as pdk
```

```
!{sys.executable} -m pip install rasterio
import rasterio
```

```
!{sys.executable} -m pip install rioxarray
import rioxarray
```

```
!{sys.executable} -m pip install shapely
import shapely
```

```
!{sys.executable} -m pip install scikit-learn
import sklearn
```

```
!{sys.executable} -m pip install spreg
import spreg
```

```
!{sys.executable} -m pip install xarray
import xarray
```

```
!{sys.executable} -m pip install statsmodels
import statsmodels.api as sm
```

###### 最终要求

最后，让我们根据完整的安装指南创建一个包含所有依赖项的标准文件。

```
session_info.show()
```

与我在开发本书时使用的所有库和版本匹配的最终会话信息：

```
-----
colorcet           3.1.0
contextily         1.1.0
datashader         0.16.3
esda               2.5.1
folium             0.17.0
geopandas          0.14.4
geopy              2.4.1
h3                 3.7.7
libpysal           4.11.0
matplotlib         3.9.1
mpl_toolkits       NA
networkx           3.3
numpy              2.0.0
osmnx              1.9.3
pandas             2.2.2
plotly             5.22.0
pydeck             0.9.1
rasterio           1.3.10
rioxarray          0.16.0
rtree              1.3.0
scipy              1.14.0
session_info       1.0.0
shapely            2.0.5
sklearn            1.5.1
spreg              1.5.0
statsmodels        0.14.2
xarray             2024.6.0
------
点击以查看作为依赖项导入的模块
------
IPython            8.26.0
jupyter_client     8.6.2
jupyter_core       5.7.2
jupyterlab         4.2.3
notebook           7.2.1
------
Python 3.12.4 | 由conda-forge打包 | (main, Jun 17 2024, 10:11:10) [Clang 16.0.6 ]
macOS-14.3.1-x86_64-i386-64bit
------
```

并将这些导出到“requirements.txt”文件中：

```python
# 从session_info输出中提取相关部分
import re
session_data = session_info.show().data
pattern = r'(\S+)\s+(\d+\.\d+\.\d+)'
matches = re.findall(pattern, session_data)

# 创建格式为"package==version"的字符串列表
requirements = [f"{match[0]}=={match[1]}" for match in matches if match[1] != '']

# 写入requirements.txt
with open("requirements.txt", "w") as file:
    for requirement in requirements:
        file.write(f"{requirement}\n")
```

## 大纲

### 几何对象简介

1. 创建点
2. 创建线段
3. 创建多边形和多重多边形
4. 几何对象缓冲区
5. 几何对象集合运算
6. 面积和周长计算
7. 计算质心
8. 包围多边形
9. 创建边界框
10. 包含测试
11. 距离计算
12. 简化几何对象
13. Shapely中的3D对象

### Python中的矢量数据

14. 查询GeoPandas中的内置数据集
15. 将数据文件解析为GeoDataFrame
16. 从头创建GeoDataFrame
17. 从DataFrame创建GeoDataFrame
18. 将GeoDataFrame写入文件
19. 将几何列作为GeoSeries访问
20. GeoSeries的边界
21. 面积和周长计算
22. 使用GeoPandas进行简单可视化
23. GeoDataFrame缓冲区
24. 使用GeoPandas进行空间连接
25. 叠加GeoDataFrame
26. 融合多边形
27. 分割GeoDataFrame中的几何对象
28. 在GeoDataFrame上应用简单函数
29. 生成随机合成数据
30. 统计多边形中的点数

### 可视化地理空间数据

31. 使用Matplotlib为地理空间数据进行分类着色
32. 使用Matplotlib进行线性比例连续值着色
33. 使用Matplotlib进行对数比例连续值着色
34. 可视化多个GeoDataFrame
35. 从点数据创建热力图
36. 使用Contextily添加底图
37. 使用Folium创建简单交互式地图
38. 使用Plotly创建简单交互式地图
39. 使用Matplotlib可视化3D几何对象
40. 使用Pydeck可视化3D几何对象

### 地图投影

41. 查询坐标参考系统
42. 设置默认CRS
43. 重新投影GeoDataFrame
44. 理解全局与局部CRS
45. 附加投影系统
46. 直接转换坐标
47. 获取EPSG代码

### 空间索引

48. 在GeoPandas中创建简单空间索引
49. 使用简单空间索引进行高效查询
50. 使用RTree进行高效空间索引
51. 从头创建方形网格
52. 可视化RTree索引
53. 使用RTree识别包围网格单元
54. H3索引简介
55. 可视化H3网格

### 地理编码

56. 使用GeoPy对单个地址进行地理编码
57. 坐标反向地理编码
58. 批量地理编码多个地址
59. 处理缺失的地理编码
60. 从地理编码到GeoDataFrame
61. 在DataFrame中进行地理编码

### Python中的栅格数据

62. 读取栅格数据
63. 使用GeoPandas裁剪栅格数据文件
64. 写入栅格数据
65. 可视化栅格数据
66. 栅格数据直方图均衡化
67. 在栅格数据上应用简单函数
68. 重新投影栅格数据
69. 计算分区统计
70. 将栅格网格转换为矢量数据
71. 高效读取大型栅格文件
72. 裁剪大型栅格文件
73. 可视化大型栅格文件
74. 降采样大型栅格文件

### OpenStreetMap数据简介

75. 从OpenStreetMap (OSM) 下载行政区划
76. 使用OSMNx下载兴趣点 (POIs)
77. 使用OSMNx下载公园多边形
78. 使用OSMNx下载建筑轮廓
79. 使用OSMNx下载道路网络
80. 可视化复杂城市区域

### 空间网络

81. GeoPandas中的道路网络
82. 从GeoDataFrame到空间网络
83. 可视化空间网络
84. 计算最短路径
85. 可视化最短路径
86. 生成步行距离等时线
87. 获取空间网络统计信息
88. 网络中心性度量
89. 空间网络中的社区检测

### 地理空间统计与机器学习

90. 使用GeoPandas进行描述性统计
91. 全局空间自相关
92. 局部空间自相关

#### 93. 空间特征生成
- 94. 空间数据的OLS回归
- 95. 空间回归模型
- 96. 空间随机森林
- 97. 比较空间回归模型
- 98. 热点分析
- 99. 核密度估计
- 100. 用于空间插值的反距离加权
- 101. 空间聚类

### 几何对象简介

几何对象是空间数据的基石，它们作为地理框架，将各种信息与地球表面的特定位置联系起来。它们提供了在地理空间数据科学中进行广泛分析所需的空间结构。因此，理解几何对象的理论并掌握其实现，对于有效处理任何地理空间数据都至关重要。

在本章中，我们将首先探索几何对象的基本类型，例如点、线和多边形。这些几何对象可以代表多种多样的地理实体，从酒吧和餐厅的位置，到街道段、河床、国界和农田。在探索了基本几何类型之后，我们将回顾用于转换和组合这些几何对象的基本操作。

学习这些概念将使我们能够执行高级空间分析并创建富有洞察力的可视化。

为此，我们将利用强大的Shapely库，该库专门用于创建、操作和分析几何对象。

#### 1. 创建点

**点**是最简单的几何对象类型，代表二维空间中的一个位置。它由一对坐标 (x, y) 定义，通常用于表示离散的地点，如城市、地标或任何感兴趣的特定位置。在地理空间数据科学中，点是制图和空间分析的基础。通常，这样的点位置被称为**兴趣点 (POI)**。

Shapely提供了一种使用`Point`构造函数创建点几何对象的直接方法。让我们看看如何创建一个位于 (1, 1) 点的点，打印该点对象，然后通过代码单元格输出该点来进行可视化。

```python
# Import the Point constructor
from shapely.geometry import Point

# Create a point with coordinates (1, 1)
point = Point(1, 1)

# Print the point
print("The type of the point: ", type(point), "\n")

# Print the point
print("The point itself: ", point, "\n")

# Show the point on the cell's output
point
```

The type of the point:  <class 'shapely.geometry.point.Point'>

The point itself:  POINT (1 1)

如本单元格所示，我们确实创建了一个点，它在Jupyter环境中以一个小圆圈的形式可视化。

#### 2. 创建线段

**线段**是一种几何对象，代表二维空间中一系列相连的点。它由一系列坐标对 (x, y) 定义，由多个直线段组成。

在Shapely中，线存储在`LineString`数据结构中，通常用于表示一维空间对象，如道路、河流和人行道。在地理空间数据科学中，LineString对于建模和分析线性空间特征至关重要。

Shapely提供了一种使用LineString构造函数创建和操作LineString几何对象的直接方法，我们将在下面的单元格中看到，我们将创建一个连接 (0, 0)、(1, 1) 和 (3, 4) 点的线段。创建对象后，我们将其打印出来并在单元格输出中进行可视化。

```python
# Import the LineString constructor
from shapely.geometry import LineString

# Create a line from two points (0, 0), (1, 1), and (3, 4)
line = LineString([(0, 0), (1, 1), (3, 4)])

# Print the line
print("The type of the line: ", type(line), "\n")

# Print the point
print("The line itself: ", line, "\n")

# Print the line
print(line, "\n")

# Show the line on the cell's output
line
```

The type of the line:  <class 'shapely.geometry.linestring.LineString'>

The line itself:  LINESTRING (0 0, 1 1, 3 4)

LINESTRING (0 0, 1 1, 3 4)

这里，我们创建了一个LineString，它由两个直线段组成，如单元格输出所示。

#### 3. 创建多边形和多部件多边形

**多边形**是一种二维几何对象，代表由一系列相连点定义的封闭形状，其中第一个点和最后一个点相同以闭合形状。多边形用于表示区域，如国家、湖泊或任何其他有界区域。在地理空间数据科学中，多边形是制图和分析空间区域的基础。稍后，我们将使用Shapely的`Polygon`构造函数来创建多边形对象。

更进一步，我们将遇到**多部件多边形**，这是一种几何对象，代表被视为单个实体的多个多边形的集合。这对于表示由多个不相连区域组成的空间特征非常有用，例如多个地块。Shapely提供了一种使用`MultiPolygon`构造函数创建和操作多部件多边形几何对象的直接方法。

类似于从多边形到多部件多边形的泛化，Shapely还实现了`MultiPoint`和`MultiLineString`类，它们分别是多个点和LineString的集合，被视为单个实体。最后，`GeometryCollections`是最通用的集合，可以包含不同几何对象的混合，例如点、LineString和多边形，所有这些都在一个对象中。这些集合对于涉及多种几何对象类型的复杂空间分析非常有用。

如前所述，Shapely提供了一种使用`Polygon`和`MultiPolygon`构造函数创建和操作多边形和多部件多边形几何对象的直接方法，我们将在下面进行探索。首先，我们创建一个名为`polygon_1`的多边形——一个顶点位于 (0, 0)、(1, 1) 和 (1, 0) 的三角形。其次，我们创建另一个三角形（`polygon_2`），其顶点位于 (1, 0)、(1, 1) 和 (1.5, 0) 点。第三，我们通过连接这两个三角形创建一个多部件多边形。在每个几何对象创建步骤之后，我们还会打印几何对象并在单元格输出中进行可视化。

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon, MultiPolygon

# Create the first polygon with a series of points
polygon_1 = Polygon([(0, 0), (1, 1), (1, 0)])

# Print the first polygon
print("The type of the first polygon: ", type(polygon_1), "\n")

# Print the point
print("The first polygon itself: ", polygon_1, "\n")

# Print and show the first polygon
print(polygon_1, "\n")
polygon_1
```

The type of the first polygon:  <class 'shapely.geometry.polygon.Polygon'>

The first polygon itself:  POLYGON ((0 0, 1 1, 1 0, 0 0))

POLYGON ((0 0, 1 1, 1 0, 0 0))

```python
# Create the second polygon with another series of points
polygon_2 = Polygon([(1, 0), (1, 1), (1.5, 0)])
polygon_2
```

```python
# Import the MultiPolygon constructor from Shapely
from shapely.geometry import MultiPolygon

# Combine the two polygons into a multipolygon
multipolygon = MultiPolygon([polygon_1, polygon_2])

# Print the multipolygon
print("The type of the multipolygon: ", type(multipolygon), "\n")

# Print the point
print("The first multipolygon itself: ", multipolygon, "\n")

# Print and show the multipolygon
print(multipolygon, "\n")

multipolygon
```

The type of the multipolygon:  <class 'shapely.geometry.multipolygon.MultiPolygon'>

The first multipolygon itself:  MULTIPOLYGON (((0 0, 1 1, 1 0, 0 0)), ((1 0, 1 1, 1.5 0, 1 0)))

MULTIPOLYGON (((0 0, 1 1, 1 0, 0 0)), ((1 0, 1 1, 1.5 0, 1 0)))

#### 4. 缓冲几何对象

**缓冲**意味着将现有几何对象转换为一个新几何对象，该新对象代表与原始几何对象在指定距离内的所有点。此操作对于在空间特征周围创建区域非常有用，例如自然资源周围的保护区、基础设施周围的影响区域，或任何需要考虑在给定地点一定距离内的区域。因此，我们也可以对点、线和多边形进行缓冲。所有缓冲操作都会生成一个多边形。

Shapely提供了一种使用`buffer`方法缓冲几何对象的直接方法，该方法可应用于任何几何对象。以下示例展示了我们如何对位于 (0, 0) 的点进行缓冲，缓冲半径为1个单位，这将生成一个圆。然后，我们使用常规方法输出该圆。

```python
# Import the Point constructor from Shapely
from shapely.geometry import Point

# Create a point at coordinates (0, 0)
point = Point(0, 0)

# Buffer the point by a specified distance (e.g. 1 unit) to create a circle
circle = point.buffer(1)

# Show the buffered geometry (circle)
circle
```

现在，我们对三角形重复相同的缓冲步骤，生成一个缓冲后的多边形，一个带有圆角顶点的三角形。

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon

# Create a polygon from a series of points
# (the first and last points must be the same to close the shape)
polygon = Polygon([(0, 0), (1, 1), (1, 0)])

# Buffer the polygon by a distance of 0.3 units
buffered_polygon = polygon.buffer(0.3)
```

#### 5. 几何对象的集合运算

几何对象的集合运算使我们能够量化空间关系，并在不同的几何形状之间执行操作。这些操作是空间分析的基础，被广泛应用于空间分析的无数领域。

Shapely 提供了一系列可对几何对象执行的集合运算，包括交集、并集、差集和对称差集。现在我们来回顾最常用的几种。

##### 交集

`intersection` 运算用于查找两个几何对象共享的公共区域。这对于确定空间要素（在空间上下文中代表现实世界实体的几何对象）之间的重叠区域非常有用。为了测试交集方法，在接下来的两个单元格中，我们使用之前介绍的步骤创建一个三角形和一个圆形。然后，我们创建它们的交集并输出生成的多边形。

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon

# Create the first polygon
polygon1 = Polygon([(0, 0), (2, 0), (1, 1.5)])
polygon1
```

```python
# Create the second polygon
polygon2 = Point(0,1).buffer(1)
polygon2
```

```python
# Compute the intersection of the two polygons
intersection = polygon1.intersection(polygon2)

# Print and show the intersected geometry
print(f"Intersection: {intersection}", "\n")

intersection
```

Intersection: POLYGON ((0.9230119102873612 1.3845178654310417, 0.9238795325112865 1.3826834323650905, 0.9569403357322088 1.2902846772544625, 0.9807852804032303 1.1950903220161286, 0.9951847266721969 1.0980171403295604, 1 1, 0.9951847266721969 0.9019828596704393, 0.9807852804032304 0.8049096779838718, 0.9569403357322088 0.7097153227455377, 0.9238795325112867 0.6173165676349102, 0.881921264348355 0.5286032631740023, 0.8314696123025452 0.4444297669803978, 0.773010453362737 0.3656067158363545, 0.7071067811865476 0.2928932188134525, 0.6343932841636456 0.2269895466372631, 0.5555702330196023 0.1685303876974549, 0.4713967368259978 0.1180787356516451, 0.3826834323650898 0.0761204674887133, 0.2902846772544623 0.0430596642677911, 0.1950903220161283 0.0192147195967696, 0.0980171403295608 0.0048152733278032, 0.0000000000000001 0, 0 0, 0.9230119102873612 1.3845178654310417))

##### 并集

`union` 运算将两个几何对象合并为一个单一的几何对象，该对象覆盖了所有输入几何对象的区域。这对于合并相邻区域或将多个要素组合成一个单一实体非常有用。正如本例所示，我们可以轻松地将之前创建的三角形和圆形连接起来，将它们转换成一个合并后的多边形，该多边形包含了这两个几何对象所覆盖的所有区域。

```python
# Compute the union of the two polygons
union = polygon1.union(polygon2)

# Show the union geometry
union
```

##### 差集

`difference` 运算从一个几何对象中减去另一个几何对象的区域，生成一个表示第一个几何对象中未与第二个几何对象重叠部分的几何对象。这对于查找位于另一个要素之外的要素区域非常有用。与并集命令类似，我们可以通过从第一个多边形中减去第二个多边形，然后再反过来操作来测试差集方法。计算两个方向的差集表明，在执行差集运算时，组件的顺序很重要。

```python
# Compute the difference of polygon1 and polygon2 (polygon1 minus polygon2)
difference = polygon1.difference(polygon2)

# Show the difference geometry
difference
```

```python
# Compute the difference of polygon2 and polygon1 (polygon2 minus polygon1)
difference = polygon2.difference(polygon1)

# Show the difference geometry
difference
```

##### 对称差集

`symmetric_difference` 运算查找位于任一输入几何对象中但不在其交集中的区域。这会生成一个表示两个几何对象非重叠区域的几何对象。与并集和差集命令类似，我们可以如下测试对称差集。

```python
# Compute the symmetric difference of the two polygons
symmetric_difference = polygon1.symmetric_difference(polygon2)
```

```python
# Show the symmetric difference geometry
symmetric_difference
```

#### 6. 面积和周长计算

Shapely 提供了强大的内置方法来计算各种形状的几何属性，例如面积和周长（或边界长度）。这些属性在许多空间分析中至关重要，例如土地利用规划、环境影响评估和自然资源管理。

##### 面积计算

几何对象的面积是其覆盖表面的度量。Shapely 可以计算二维对象——多边形和多多边形的面积。面积是在几何对象的坐标系中计算的，该坐标系通常表示所使用的空间参考系统的平方单位。稍后，我们将在专门的章节中讨论不同的坐标系。

为了测试面积计算，首先，我们创建两个三角形并计算和打印它们的面积。然后，我们将它们连接成一个多多边形并重复这些分析步骤。最后，我们还创建它们的并集，生成一个包含这两个三角形的单一多边形。我们再次重复相同的分析步骤。

```python
# Import the Polygon and MultiPolygon constructors from Shapely
from shapely.geometry import Polygon, MultiPolygon

# Create individual polygons
polygon1 = Polygon([(0, 0), (1, 1), (1, 0)])
polygon2 = Polygon([(1, 0), (1, 3), (3, 0)])

# Compute the area of the polygons
area_polygon1 = polygon1.area
area_polygon2 = polygon2.area

# Print the area
print(f"Area of the polygon1: {area_polygon1}", "\n")
print(f"Area of the polygon1: {area_polygon2}", "\n")

polygon1
```

Area of the polygon1: 0.5

Area of the polygon1: 3.0

```python
# Combine polygons into a multipolygon
multipolygon = MultiPolygon([polygon1, polygon2])

# Compute the area of the multipolygon
area_multipolygon = multipolygon.area

# Print the area
print(f"Area of the multipolygon: {area_multipolygon}", "\n")

multipolygon
```

Area of the multipolygon: 3.5

```python
# Combine polygons by taking their union
polygon = polygon1.union(polygon2)

# Compute the area of the multipolygon
area_polygon = polygon.area

# Print the area
print(f"Area of the polygon: {area_polygon}", "\n")

polygon
```

Area of the polygon: 3.5

由于这两个三角形只是相互接触（因此它们不重叠），因此由它们构建的多多边形以及它们的并集的面积都等于各个三角形的面积之和，总计为 0.5 + 3 = 3.5 平方单位。

##### 周长（边界长度）计算

几何对象的周长或边界长度是其边界线的总 `长度`。Shapely 可以计算一维和二维几何对象的周长，例如线串、多边形和多多边形。

现在，我们遵循之前的面积计算步骤，首先计算两个三角形作为独立多边形的周长，然后作为多多边形计算，最后作为统一的多边形计算。

```python
# Compute the perimeter of the polygons
perimeter_polygon1 = polygon1.length
perimeter_polygon2 = polygon2.length

# Print the perimeter  of the polygons
print(f"Perimeter of polygon1: {perimeter_polygon1}", "\n")
print(f"Perimeter of polygon2: {perimeter_polygon2}", "\n")
print(f"Combined perimeter: {perimeter_polygon1 + perimeter_polygon2}")
```

Perimeter of polygon1: 3.414213562373095

Perimeter of polygon2: 8.60555127546399

Combined perimeter: 12.019764837837084

```python
# Compute the perimeter of the multipolygon
perimeter_multipolygon = multipolygon.length

# Print the perimeter  of the multipolygon
print(f"Perimeter of the multipolygon: {perimeter_multipolygon}", "\n")
```

Perimeter of the multipolygon: 12.019764837837084

```python
# Compute the perimeter of the joint polygon
perimeter_polygon = polygon.length

# Print the perimeter  of the joint polygon
print(f"Perimeter of the unified polygon: {perimeter_polygon}", "\n")
```

Perimeter of the unified polygon: 10.019764837837085

这里，我们再次看到多多边形的周长与各个多边形周长之和相同。然而，当我们取并集时，两个三角形的接触边将被溶解。因此，生成的多边形的周长将比通过并集操作组合的两个独立多边形的周长更短。

#### 7. 计算质心

几何对象的质心是该形状的几何中心或“质量中心”。对于点、线和多边形等简单几何对象，质心可以被认为是几何对象中所有点的平均位置。因此，一个点是其自身的质心，而一条线的质心是其中点。

让我们计算三种不同几何图形的质心，并观察点 (0, 0) 如何保持自身不变，如何得到连接 (0, 0) 和 (0, 1) 的线段的中心点，以及如何得到由 (0, 0)、(1, 1) 和 (1, 0) 构成的三角形的中心点。

```python
# Import the Point constructor from Shapely
from shapely.geometry import Point

# Create a point
point = Point(0, 0)

# Compute the centroid of the point
centroid = point.centroid

# Print and show the centroid
print(f"Centroid of the point: {centroid}", "\n")
centroid
```

Centroid of the point: POINT (0 0)

```python
# Import the LineString constructor from Shapely
from shapely.geometry import LineString

# Create a line
line = LineString([(0, 0), (0, 1)])

# Compute the centroid of the line
centroid = line.centroid

# Print and show the centroid
print(f"Centroid of the line: {centroid}", "\n")
centroid
```

Centroid of the line: POINT (0 0.5)

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon

# Create a polygon from a series of points
polygon = Polygon([(0, 0), (1, 1), (1, 0)])

# Compute the centroid of the polygon
centroid = polygon.centroid

# Print and show the centroid
print(f"Centroid of the polygon: {centroid}", "\n")
centroid
```

Centroid of the polygon: POINT (0.6666666666666666 0.3333333333333333)

#### 8. 包围多边形

包围多边形是完全包含另一个几何图形的几何图形，代表原始形状的简化或概括版本。Shapely 提供了两种从现有几何图形创建包围多边形的主要方法：`envelope`（包络）和 `convex_hull`（凸包）方法。

##### 包络

几何图形的 `envelope` 是完全包含该图形的最小矩形（与坐标轴对齐）。在此示例中，我们创建一个凹多边形，并首先绘制其包围包络，正如预期的那样，这是一个在各个方向上覆盖该多边形的矩形。

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon

# Create a polygon from a series of points
polygon = Polygon([(-1, 1), (0, 0), (1, 1), (1, 0), (0.5, 0.5), (0, 2)])
print(f"The polygon: {polygon}", "\n")
print(f"Area of the polygon: {polygon.area}", "\n")

polygon
```

The polygon: POLYGON ((-1 1, 0 0, 1 1, 1 0, 0.5 0.5, 0 2, -1 1))

Area of the polygon: 1.25

```python
# Compute the envelope (bounding box) of the polygon
envelope = polygon.envelope
print(f"Envelope of the polygon: {envelope}", "\n")
print(f"Area of the envelope: {envelope.area}", "\n")
envelope
```

Envelope of the polygon: POLYGON ((-1 0, 1 0, 1 2, -1 2, -1 0))

Area of the envelope: 4.0

##### 凸包

几何图形的 `convex_hull` 是能够完全包含该图形的最小凸多边形。它可以被想象成在几何图形最外围的点上拉伸一根橡皮筋所形成的形状。下面的代码展示了如何获取多边形的凸包，它本身是一个遵循原始轮廓的凸多边形。

```python
# Compute the convex hull of the polygon
convex_hull = polygon.convex_hull
print(f"Convex hull of the polygon: {convex_hull}", "\n")
print(f"Area of the convex hull: {convex_hull.area}", "\n")
convex_hull
```

Convex hull of the polygon: POLYGON ((0 0, -1 1, 0 2, 1 1, 1 0, 0 0))

Area of the convex hull: 2.5

上面，我们还打印了每个几何图形的面积，以说明包络和凸包如何改变原始形状。正如预期的那样，原始多边形的总面积最小，其次是凸包，而包络是最大的。

#### 9. 创建边界框

**边界框**是一个完全包含一个或一组几何图形的矩形框。乍一看，它与包络的概念非常相似。然而，边界框是由其最小和最大的 x 和 y 坐标（`minx`、`miny`、`maxx`、`maxy`）定义的，而不是一个种子几何对象。边界框对于空间索引、快速重叠检查以及定义空间数据集的范围非常有用。在地理空间数据科学中，边界框通常用于快速确定对象是否可能相交，或限制空间查询的范围。

Shapely 提供了一种使用 `box` 构造函数创建边界框的便捷方法。在此示例中，我们创建一个左下角位于 (0, 0) 点、右上角位于 (1, 2) 点的矩形边界框。

```python
# Import the box constructor from Shapely
from shapely.geometry import box

# Create a bounding box with specified min and max coordinates
bbox = box(minx=0, miny=0, maxx=1, maxy=2)

# Print the type of the bounding box to confirm its creation
print(f"Type of bbox: {type(bbox)}", "\n")

# Print and show the bounding box
print(bbox, "\n")
bbox
```

Type of bbox: <class 'shapely.geometry.polygon.Polygon'>

POLYGON ((1 0, 1 2, 0 2, 0 0, 1 0))

#### 10. 包含测试

**包含测试**是一种空间操作，用于确定一个几何图形是否完全位于另一个几何图形内部。此操作对于空间分析任务至关重要，例如包含检查、识别点是否位于特定区域内，或确定不同几何图形之间的空间关系。

Shapely 提供了 `within` 方法来轻松执行此测试，我们现在用它来测试原点处的点是否位于以原点为中心、半径为一的圆内，以及是否位于以 (3, 3) 点为中心、单位半径的圆内。

```python
# Import the Point constructor from Shapely
from shapely.geometry import Point

# Create a point at coordinates (0, 0)
point = Point(0, 0)

# Create two polygons by buffering points (creating circles)
# with a radius of 1 unit
polygon_1 = Point(0, 0).buffer(1)
polygon_2 = Point(3, 3).buffer(1)

# Check if the point is within polygon_1 and print the result
is_within_polygon_1 = point.within(polygon_1)
print(f"Point is within polygon_1: {is_within_polygon_1}", "\n")

# Check if the point is within polygon_2 and print the result
is_within_polygon_2 = point.within(polygon_2)
print(f"Point is within polygon_2: {is_within_polygon_2}", "\n")

# Show the original point and the second polygon together
point.union(polygon_2)
```

Point is within polygon_1: True

Point is within polygon_2: False

由于第一个多边形是以原始点为中心的圆，它包含该点。然而，由于第二个多边形是一个半径为一、圆心在 (3, 3) 的圆，它不包含原始点。我们通过显示原始点和第二个圆的联合几何图形来说明这一点，这展示了它们彼此之间的距离。

#### 11. 距离计算

**距离计算**是地理空间分析中的一个基本操作，允许我们测量两个几何对象之间的间隔。此操作可用于确定要素的邻近性、分析空间关系以及执行各种空间查询。

Shapely 提供了 `distance` 方法来计算不同类型几何图形（如点、线和多边形）之间的距离。按此顺序，我们首先计算两个点之间的距离，然后计算点与多边形之间的距离，最后计算围绕初始点绘制的两个多边形之间的距离。我们通过首先使用 union 命令组合这些几何图形，然后简单地在各自的代码单元中输出它们来可视化这些几何图形。

```python
# Import the Point constructor from Shapely
from shapely.geometry import Point

# Create two points at coordinates (0, 0) and (0, 1)
point_1 = Point(0, 0)
point_2 = Point(0, 1)
```

#### 12. 简化几何图形

**简化**几何图形涉及在保留其基本形态的同时降低其形状的复杂度。这一过程有助于提升渲染和分析时的性能，尤其是在处理大型或复杂形状时。简化可以帮助减少几何图形中的顶点数量，使其更易于处理和可视化。

Shapely 提供了 `simplify` 方法，允许我们根据指定的容差级别来简化几何图形。容差定义了简化后的几何图形上的点与原始几何图形之间允许的最大偏差距离。

在此示例中，我们首先创建一个边缘线相对复杂的多边形，然后使用 `simplify` 函数的两个不同容差参数来观察简化效果。当容差级别为 1 时，我们得到的仍然是一个凹形对象；而容差级别为 5 时，多边形将被封闭并简化为四条边。

```python
# Import the Polygon constructor from Shapely
from shapely.geometry import Polygon

# Define the coordinates for the polygon
coords = [(0, 0), (2, 1), (4, 0), (4, 3), (3, 4), (1, 4),
          (0, 3), (1, 1), (3, 1), (2, 2), (1, 2), (0, 0)]

# Create a polygon from the coordinates
polygon = Polygon(coords)

# Print and show the original polygon
print(f"Original Polygon: {polygon}", "\n")
polygon
```

Original Polygon: POLYGON ((0 0, 2 1, 4 0, 4 3, 3 4, 1 4, 0 3, 1 1, 3 1, 2 2, 1 2, 0 0))

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_37_0.png)

```python
# Simplify the polygon with a tolerance of 1 unit
simplified_polygon_1 = polygon.simplify(1)

# Print and show the simplified polygon
print(f"Simplified Polygon with tolerance 1: {simplified_polygon_1}", "\n")
simplified_polygon_1
```

Simplified Polygon with tolerance 1: POLYGON ((0 0, 4 0, 4 3, 1 4, 0 3, 1 1, 3 1, 1 2, 0 0))

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_38_0.png)

```python
# Simplify the polygon with a tolerance of 5 units
simplified_polygon_5 = polygon.simplify(5)

# Print and show the simplified polygon
print(f"Simplified Polygon with tolerance 5: {simplified_polygon_5}", "\n")
simplified_polygon_5
```

Simplified Polygon with tolerance 5: POLYGON ((0 0, 4 0, 4 3, 1 4, 0 0))

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_38_1.png)

#### 13. Shapely 中的 3D 对象

Shapely 主要处理 2D 几何图形，但通过引入额外的 z 坐标，它也支持 3D 几何图形。这些 3D 几何图形可用于表示具有高程或深度信息的空间特征，使其在地理学、地质学和环境科学等领域的应用中非常有用。

我们可以使用之前示例中看到的常规 Shapely 工具来创建和操作这些几何图形；如下所示，我们创建了一个 3D 点、一条 3D 线和一个 3D 多边形。虽然坐标将定义这些 3D 对象，但当前的可视化技术仅允许 2D 视图。在接下来的章节中，我们将克服这一缺点，学习如何在 3D 中可视化地理空间数据。

```python
# Import the necessary constructors from Shapely
from shapely.geometry import Point, LineString, Polygon

# Create a 3D point with coordinates (x, y, z)
point_3d = Point(1.0, 2.0, 3.0)

# Print and show the 3D point
print(f"3D Point: {point_3d}", "\n")
point_3d
```

3D Point: POINT Z (1 2 3)

```python
# Create a 3D LineString from a list of 3D coordinates
line_3d = LineString([(1.0, 2.0, 3.0), (4.0, 5.0, 6.0), (10.0, 15.0, 9.0)])

# Print and show the 3D LineString
print(f"3D LineString: {line_3d}", "\n")
line_3d
```

3D LineString: LINESTRING Z (1 2 3, 4 5 6, 10 15 9)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_39_0.png)

```python
# Create a 3D Polygon from a list of 3D coordinates
# (the first and last points must be the same to close the shape)
polygon_3d = Polygon([(0.0, 0.0, 0.0), (1.0, 0.0, 1.0),
                      (1.0, 1.0, 2.0), (0.0, 1.0, 3.0),
                      (0.0, 0.0, 0.0)])

# Print and show the 3D Polygon
print(f"3D Polygon: {polygon_3d}", "\n")
polygon_3d
```

3D Polygon: POLYGON Z ((0 0 0, 1 0 1, 1 1 2, 0 1 3, 0 0 0))

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_39_1.png)

### 几何图形总结

在本章中，我们概述了使地理空间数据和分析具有地理空间特性的核心组成部分——几何图形。为此，我们探索了 Python 包 Shapely，并学习了如何使用它来创建基本的几何图形，例如 2D 和 3D 中的点、线和多边形。我们深入研究了如何转换和操作单个及多个几何图形，以及如何计算几何图形的质心点和各种外接多边形。最后，我们了解了几何函数，例如计算几何图形之间的距离。

### Python 中的矢量数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_40_0.png)

地理空间数据大致可分为两种类型：栅格数据和矢量数据。栅格数据将世界表示为一个由等大小单元格组成的网格，每个单元格（或像素）持有一个值，代表温度、高程或土地覆盖类型等信息。栅格数据通常用于连续数据，例如卫星图像或数字高程模型（DEM）。相比之下，矢量数据使用点、线和多边形来表示世界，正如我们之前在 Shapely 中看到的那样。点可以表示单个位置，如酒吧或城市；线可以表示道路或河流；多边形可以表示区域，如国家或湖泊。矢量数据非常适合离散数据，其中地理特征的精确位置和形状非常重要。

在本章中，我们将重点介绍矢量数据，并学习使用 Python 库 [GeoPandas](https://geopandas.org/)。GeoPandas 是流行的数据操作库 Pandas 的扩展，结合了 Shapely 的几何处理能力。它使我们能够利用 Pandas 丰富的工具来操作和分析表格数据，同时结合 Shapely 多功能的几何操作，为地理空间分析提供了一个强大的工具包。

#### 14. 查询 GeoPandas 中的内置数据集

GeoPandas 附带了一系列内置数据集，可用于学习和实验。虽然具体的数据集选择可能因版本而异，但通常这些数据集对于练习地理空间分析技术和理解如何使用 GeoPandas 的功能非常有用。我们可以轻松地访问和查询这些数据集以探索其内容。

**注意：**在我使用的 GeoPandas 版本中，有内置数据集——但在最新版本中，它们已被移除。请记住这一点。不过，如果您遵循初始设置说明，应该没有问题。

让我们看看如何查询 GeoPandas 中可用的内置数据集。

```python
# Import the GeoPandas library
import geopandas as gpd

# Query the available built-in datasets in GeoPandas
available_datasets = gpd.datasets.available

# Print the list of available datasets
print("Available built-in datasets in GeoPandas:", "\n")
print(available_datasets, "\n")
```

Available built-in datasets in GeoPandas:

['naturalearth_cities', 'naturalearth_lowres', 'nybb']

上一个单元格展示了如何列出我们 GeoPandas 版本的内置数据集。这些数据集旨在帮助用户开始地理空间分析，而无需寻找和加载外部数据。此版本的内置数据集称为 `naturalearth_cities`、`naturalearth_lowres` 和 `nybb`：

`naturalearth_cities`：此数据集包含表示全球主要城市的点几何图形。它来源于 [Natural Earth](https://www.naturalearthdata.com/)，一个公共领域的地图数据集。

`naturalearth_lowres`：此数据集包含表示相对较低空间分辨率的国家边界的多边形几何图形。它同样来源于 Natural Earth。

`nybb`：此数据集包含表示纽约市行政区边界的多边形几何图形。它代表“纽约行政区边界”。

#### 15. 将数据文件解析为 GeoDataFrame

GeoPandas 使得读取各种地理空间数据格式并将其转换为 `GeoDataFrame` 变得容易，`GeoDataFrame` 是我们将在本书中用于地理空间分析的核心数据结构。我们可以轻松地将数据文件（如 [shapefiles](https://en.wikipedia.org/wiki/Shapefile)、[GeoJSON](https://geojson.org/) 和其他格式）解析为 GeoDataFrame，以执行各种地理空间操作。

在此示例中，我们将把 GeoPandas 的内置数据集 `naturalearth_lowres` 解析为 GeoDataFrame，并首先通过使用 `datasets.get_path` 函数获取文件位置，然后使用此路径将其显示为代码单元格输出。作为 `read_file` 函数的输入。解析完成后，我们将显示 GeoDataFrame 的内容。

```python
# Import the GeoPandas library
import geopandas as gpd

# Query the location of the data file
file_name = 'naturalearth_lowres'
file_path = gpd.datasets.get_path(file_name)

# Print the file path of the sample data
print(file_path, "\n")

# Read a built-in dataset (naturalearth_lowres) into a GeoDataFrame
gdf = gpd.read_file(file_path)

import warnings
warnings.filterwarnings('ignore')

# Display the first 3 rows of the GeoDataFrame
gdf.head(3)
```

/Users/milan/anaconda3/envs/GE0/lib/python3.12/site-packages/geopandas/datasets/naturalearth_lowres/naturalearth_lowres.shp

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 0 | 889953.0 | Oceania | Fiji | FJI | 5496 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |

```python
# Display the last 3 rows of the GeoDataFrame
gdf.tail(3)
```

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 174 | 1794248.0 | Europe | Kosovo | -99 | 7926 | POLYGON ((20.59025 41.85541, 20.52295 42.21787... |
| 175 | 1394973.0 | North America | Trinidad and Tobago | TTO | 24269 | POLYGON ((-61.68000 10.76000, -61.10500 10.890... |
| 176 | 11062113.0 | Africa | S. Sudan | SSD | 11998 | POLYGON ((30.83385 3.50917, 29.95350 4.17370, ... |

如前面的单元格输出所示，这个表格有一个很容易转换为常规 Pandas DataFrame 的部分。这部分包括国家的名称（`name`）和代码（`iso_a3`）、它们所在的洲（`continent`），并辅以每个国家的估计人口（`pop_est`）和 GDP 水平（`gdp_md_est`）。然而，我们看到那里还有另一列——`geometry`。这个几何列使得 DataFrame 成为 GeoDataFrame，因为它包含每个数据记录在 Shapely 定义的几何数据结构中的位置，使用了 Polygon 和 MultiPolygon 类。

#### 16. 将几何列作为 GeoSeries 访问

在 GeoPandas 中，每个 GeoDataFrame 都包含一个用于几何数据的特殊列。此列存储几何图形，并可以作为 `GeoSeries` 访问。GeoSeries 是一种特殊类型的 Pandas Series，旨在处理几何对象，从而支持空间操作和分析。在这里，我们通过直接访问和打印内置全球地图的值来仔细查看该特定列。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample GeoDataFrame (using the built-in 'naturalearth_lowres'
# dataset for demonstration)
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Access the geometry column of the GeoDataFrame
geometry = gdf.geometry
geometry
```

```
Out[4]: 0       MULTIPOLYGON (((180.00000 -16.06713, 180.00000...
1       POLYGON ((33.90371 -0.95000, 34.07262 -1.05982...
2       POLYGON ((-8.66559 27.65643, -8.66512 27.58948...
3       MULTIPOLYGON (((-122.84000 49.00000, -122.9742...
4       MULTIPOLYGON (((-122.84000 49.00000, -120.0000...
...
172     POLYGON ((18.82982 45.90887, 18.82984 45.90888...
173     POLYGON ((20.07070 42.58863, 19.80161 42.50009...
174     POLYGON ((20.59025 41.85541, 20.52295 42.21787...
175     POLYGON ((-61.68000 10.76000, -61.10500 10.890...
176     POLYGON ((30.83385 3.50917, 29.95350 4.17370, ...
Name: geometry, Length: 177, dtype: geometry
```

```python
# Print the type of the geometry column to confirm it is a GeoSeries
print(f"Type of the geometry column: {type(geometry)}", "\n")

# Print the number of elements in the geometry column
print(f"Type of the geometry column: {len(geometry)}", "\n")
```

Type of the geometry column: <class 'geopandas.geoseries.GeoSeries'>

Type of the geometry column: 177

在这里，我们学习了如何快速访问 GeoDataFrame 中的几何列。通过将几何列作为 GeoSeries 访问，我们可以直接对 GeoDataFrame 中的几何数据执行各种空间操作和分析。

#### 17. 从头开始创建 GeoDataFrame

GeoPandas 还允许我们从头开始创建 GeoDataFrames，这在我们拥有自定义数据或想要手动构建地理空间数据集时特别有用。GeoDataFrame 类似于 Pandas DataFrame，但正如我们之前所见，它包含一个用于几何数据的列，从而支持空间操作和分析。

在这个例子中，我们将从一个包含城市名称及其位置的字典列表创建一个 `GeoDataFrame`，这些位置是使用 Shapely 根据城市对应的地理坐标构建的 Point 几何对象。

```python
# Import the necessary libraries
import geopandas as gpd
from shapely.geometry import Point

# Define a list of dictionaries with city
# names and their geographic locations
cities_points = [
    {'name': 'Budapest',    'geometry': Point(19.0402,  47.4979)},
    {'name': 'Vienna',      'geometry': Point(16.3738,  48.2082)},
    {'name': 'Barcelona',   'geometry': Point(2.1734,   41.3851)},
    {'name': 'New York',    'geometry': Point(-74.0060, 40.7128)},
    {'name': 'Los Angeles', 'geometry': Point(-118.243, 34.0522)},
    {'name': 'Helsinki',    'geometry': Point(24.9354,  60.1695)},
    {'name': 'Dublin',      'geometry': Point(-6.2603,  53.3498)},
    {'name': 'London',      'geometry': Point(-0.1278,  51.5074)},
    {'name': 'Amsterdam',   'geometry': Point(4.9041,   52.3676)}
]

# Create a GeoDataFrame from the list of dictionaries
gdf_cities = gpd.GeoDataFrame(cities_points)

# Show the GeoDataFrame
gdf_cities
```

| | name | geometry |
|---|---|---|
| 0 | Budapest | POINT (19.04020 47.49790) |
| 1 | Vienna | POINT (16.37380 48.20820) |
| 2 | Barcelona | POINT (2.17340 41.38510) |
| 3 | New York | POINT (-74.00600 40.71280) |
| 4 | Los Angeles | POINT (-118.24300 34.05220) |
| 5 | Helsinki | POINT (24.93540 60.16950) |
| 6 | Dublin | POINT (-6.26030 53.34980) |
| 7 | London | POINT (-0.12780 51.50740) |
| 8 | Amsterdam | POINT (4.90410 52.36760) |

此单元格输出显示了我们刚刚创建的示例 GeoDataFrame，其中包含这些选定城市的点级位置和名称。

#### 18. 从 DataFrame 创建 GeoDataFrame

在从头开始创建 GeoDataFrame 之后，让我们看看如何将 Pandas 转换为 GeoPandas。重要的是要知道，GeoPandas 允许我们轻松地将包含地理坐标的 Pandas DataFrame 转换为 GeoDataFrame。此过程涉及使用 Shapely 从坐标列创建几何对象（例如点），然后构建包含这些几何图形的 GeoDataFrame。这对于将传统的表格数据转换为地理空间格式以进行空间分析非常有用。

```python
# Import the necessary libraries
import pandas as pd
import geopandas as gpd
from shapely.geometry import Point

# Define a list of dictionaries with city
# names and their geographic locations
df_cities = pd.DataFrame([
    {'name': 'Budapest', 'longitude': 19.0402, 'latitude': 47.4979},
    {'name': 'Vienna', 'longitude': 16.3738, 'latitude': 48.2082},
    {'name': 'Barcelona', 'longitude': 2.1734, 'latitude': 41.3851},
    {'name': 'New York', 'longitude': -74.006, 'latitude': 40.7128},
    {'name': 'Los Angeles', 'longitude': -118.2437, 'latitude': 34.0522},
    {'name': 'Helsinki', 'longitude': 24.9354, 'latitude': 60.1695},
    {'name': 'Dublin', 'longitude': -6.2603, 'latitude': 53.3498},
    {'name': 'London', 'longitude': -0.1278, 'latitude': 51.5074},
    {'name': 'Amsterdam', 'longitude': 4.9041, 'latitude': 52.3676}
])
```

```python
# Display the first 5 rows of the DataFrame
print("Pandas DataFrame:", "\n")
display(df_cities.head(5))
```

Pandas DataFrame:

| | name | longitude | latitude |
|---|---|---|---|
| 0 | Budapest | 19.0402 | 47.4979 |
| 1 | Vienna | 16.3738 | 48.2082 |
| 2 | Barcelona | 2.1734 | 41.3851 |
| 3 | New York | -74.0060 | 40.7128 |
| 4 | Los Angeles | -118.2437 | 34.0522 |

```python
# Create a list of Shapely Point objects from the long and lat columns
geometry = [Point(xy) for xy in zip(df_cities['longitude'], df_cities['latitude'])]

# Print the first five geometries we created
geometry[0:5]
```

```
[<POINT (19.04 47.498)>,
 <POINT (16.374 48.208)>,
 <POINT (2.173 41.385)>,
 <POINT (-74.006 40.713)>,
 <POINT (-118.244 34.052)>]
```

```python
# Create a GeoDataFrame from the DataFrame, including the geometry column
gdf_cities = gpd.GeoDataFrame(df_cities, geometry=geometry)

# Optionally, drop the original longitude and latitude columns
gdf_cities = gdf_cities.drop(columns=['longitude', 'latitude'])

# Display the first 5 rows of the GeoDataFrame
print("\nGeoPandas GeoDataFrame:", "\n")
gdf_cities.head(5)
```

GeoPandas GeoDataFrame:

| | name | geometry |
|---|---|---|
| 0 | Budapest | POINT (19.04020 47.49790) |
| 1 | Vienna | POINT (16.37380 48.20820) |
| 2 | Barcelona | POINT (2.17340 41.38510) |
| 3 | New York | POINT (-74.00600 40.71280) |
| 4 | Los Angeles | POINT (-118.24370 34.05220) |

在本节中，我们学习了如何将包含城市名称及其浮点数地理坐标的 Pandas DataFrame 转换为 GeoPandas GeoDataFrame，方法是

#### 19. 将 GeoDataFrame 写入文件

GeoPandas 允许我们轻松地将 GeoDataFrame 导出为各种 GIS 文件格式，从而简化地理空间数据的共享、存储和可视化。最常见的格式包括 Shapefile 和 GeoJSON 等。将 GeoDataFrame 导出为这些格式可确保与许多 GIS 工具和应用程序的兼容性。

在下面的示例中，我们将使用之前定义的 `cities_points` 字典重新创建全球城市的 GeoDataFrame，并使用 `to_file` 方法将其导出为这两种不同的地理空间文件类型。

```python
# Import the necessary libraries
import geopandas as gpd
from shapely.geometry import Point

# Create the GeoDataFrame
gdf_cities = gpd.GeoDataFrame(cities_points)

# Write the GeoDataFrame to a Shapefile
gdf_cities.to_file('Cities.shp')

# Write the GeoDataFrame to a GeoJSON file
gdf_cities.to_file('Cities.geojson', driver='GeoJSON')

# Confirmation messages
print("GeoDataFrame has been written to 'Cities.shp'.", "\n")
print("GeoDataFrame has been written to 'Cities.geojson'.", "\n")
```

GeoDataFrame 已写入 'Cities.shp'。

GeoDataFrame 已写入 'Cities.geojson'。

#### 20. GeoSeries 的边界

存储 GeoDataFrame 几何信息的 GeoSeries 的 `bounds`（边界）提供了完全包含系列中每个几何体的最小边界框。该边界框由每个几何体的最小和最大 x 和 y 坐标（minx, miny, maxx, maxy）定义。了解几何体的边界对于各种空间分析非常有用，例如确定空间要素的范围和执行空间索引。让我们看看如何使用示例全球地图数据来获取它。

```python
# Import the necessary libraries
import geopandas as gpd
from shapely.geometry import Point

# Read a built-in dataset (naturalearth_lowres) into a GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Display the first five countries in the GeoDataFrame
display(gdf.head(5))

# Access the bounds of the geometry column
bounds = gdf.geometry.bounds

# Display the bounds of the first five geometries
print("Bounds of the geometries in the GeoDataFrame:", "\n")
bounds.head(5)
```

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 0 | 889953.0 | Oceania | Fiji | FJI | 5496 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |
| 3 | 37589262.0 | North America | Canada | CAN | 1736425 | MULTIPOLYGON (((-122.84000 49.00000, -122.9742... |
| 4 | 328239523.0 | North America | United States of America | USA | 21433226 | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... |

GeoDataFrame 中几何体的边界：

| | minx | miny | maxx | maxy |
|---|---|---|---|---|
| 0 | -180.000000 | -18.287990 | 180.000000 | -16.020882 |
| 1 | 29.339998 | -11.720938 | 40.316590 | -0.950000 |
| 2 | -17.063423 | 20.999752 | -8.665124 | 27.656426 |
| 3 | -140.997780 | 41.675105 | -52.648099 | 83.233240 |
| 4 | -171.791111 | 18.916190 | -66.964660 | 71.357764 |

正如这个例子快速展示的那样，通过访问 GeoSeries 的边界，我们可以确定单个几何体的空间范围，这对于空间索引、可视化以及地理空间分析中的各种分析任务非常有用。

#### 21. 面积和周长计算

由于 GeoPandas 构建在 Shapely 之上，它能够计算存储在 GeoDataFrame 中的几何体的面积和周长。面积计算对于多边形尤其有用，因为多边形代表了地理要素的表面积。长度和面积以几何体所使用的坐标参考系（CRS）的单位计算。稍后，我们将专门用一章来介绍 CRS，所以现在，就先保持原样。

在下面的示例中，我们将导入内置的全球国家地图数据文件，将其存储在 GeoDataFrame 中，然后调用其内置的长度和面积计算命令。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample GeoDataFrame (using the built-in
# 'naturalearth_lowres' dataset for demonstration)
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Display the first 3 rows of the GeoDataFrame
print("First 3 rows of the GeoDataFrame:", "\n")
display(gdf.head(3))
```

GeoDataFrame 的前 3 行：

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 0 | 889953.0 | Oceania | Fiji | FJI | 5496 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |

```python
# Calculate the length of each geometry in the GeoDataFrame
length = gdf.length

# Print the areas of the geometries
print("Data type of the length:", type(length), "\n")

# Print the areas of the geometries
print("Length of the geometries as country perimeters:", "\n")
length
```

长度的数据类型：<class 'pandas.core.series.Series'>

作为国家周长的几何体长度：

```
Out[13]: 0        8.991010
1       37.260671
2       27.662143
3      916.062855
4      356.977119
        ...
172     16.326071
173      5.679511
174      4.938975
175      3.387105
176     37.450164
Length: 177, dtype: float64
```

```python
# Calculate the area of each geometry in the GeoDataFrame
areas = gdf.area

# Print the areas of the geometries
print("Data type of the areas:", type(areas), "\n")

# Print the areas of the geometries
print("Areas of the geometries as country areas:", "\n")
areas
```

面积的数据类型：<class 'pandas.core.series.Series'>

作为国家面积的几何体面积：

```
Out[14]: 0        1.639511
1       76.301964
2        8.603984
3     1712.995228
4     1122.281921
        ...
172      8.604719
173      1.479321
174      1.231641
175      0.639000
176     51.196106
Length: 177, dtype: float64
```

通过计算 GeoDataFrame 中几何体的面积，我们可以执行各种需要表面积测量的空间分析，例如土地利用分析、栖息地估算和资源管理。

#### 22. 使用 GeoPandas 进行简单可视化

GeoPandas 通过提供内置的绘图功能，使地理空间数据的可视化变得轻而易举。使用 `plot` 方法，我们可以快速创建简单的地图来可视化 GeoDataFrame 中的几何体。此功能有助于快速创建空间数据的可视化表示。

在此示例中，我们首先读取全球国家地图数据，然后快速可视化 GeoDataFrame。

注意：虽然我们已经在幕后使用可视化库 `Matplotlib`，但我们将在接下来的章节中更深入地探讨地理空间数据可视化。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample GeoDataFrame (using the built-in
# 'naturalearth_lowres' dataset for demonstration)
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Plot the GeoDataFrame
gdf.plot()
```

Out[15]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_51_0.png)

通过使用 GeoPandas 的内置绘图功能，我们可以快速创建地理空间数据的可视化。在后面专门的章节中，我们将进一步探讨如何自定义这些地图以进行高级空间分析。

#### 23. GeoDataFrame 的缓冲区分析

缓冲区分析是 Shapely 中实现的一种常见空间操作，因此也被 GeoPandas 继承。几何体缓冲区分析涉及在几何要素周围创建区域。在 GeoPandas 中，我们可以使用 `buffer` 方法轻松地对 GeoDataFrame 中的几何体进行缓冲区分析，这对于各种空间分析非常有用，例如邻近性分析、影响评估以及在特定空间要素周围创建缓冲区。

在下面的代码块中，我们首先使用之前定义的 `cities_points` 字典创建一个由几个选定全球城市位置组成的示例 GeoDataFrame。然后，我们创建 GeoDataFrame 的副本，我们将通过应用半径为 5 个单位的缓冲区对其进行修改。作为对比，我们可视化了未缓冲和已缓冲的 GeoDataFrame。

# 导入必要的库
import geopandas as gpd
from shapely.geometry import Point

# 创建 GeoDataFrame
gdf_cities = gpd.GeoDataFrame(cities_points)

# 绘制原始 GeoDataFrame
gdf_cities.plot()

# 创建用于缓冲的 GeoDataFrame 副本
gdf_cities_buffered = gdf_cities.copy()

# 对每个几何体应用 5 个单位的缓冲区
gdf_cities_buffered['geometry'] = gdf_cities_buffered['geometry'].buffer(5)

# 显示缓冲后的 GeoDataFrame
print("缓冲后的 GeoDataFrame：", "\n")
display(gdf_cities_buffered)

# 绘制缓冲后的 GeoDataFrame
gdf_cities_buffered.plot()

缓冲后的 GeoDataFrame：

| | name | geometry |
|---|---|---|
| 0 | Budapest | POLYGON ((24.04020 47.49790, 24.01612 47.00781... |
| 1 | Vienna | POLYGON ((21.37380 48.20820, 21.34972 47.71811... |
| 2 | Barcelona | POLYGON ((7.17340 41.38510, 7.14932 40.89501, ... |
| 3 | New York | POLYGON ((-69.00600 40.71280, -69.03008 40.222... |
| 4 | Los Angeles | POLYGON ((-113.24300 34.05220, -113.26708 33.5... |
| 5 | Helsinki | POLYGON ((29.93540 60.16950, 29.91132 59.67941... |
| 6 | Dublin | POLYGON ((-1.26030 53.34980, -1.28438 52.85971... |
| 7 | London | POLYGON ((4.87220 51.50740, 4.84812 51.01731, ... |
| 8 | Amsterdam | POLYGON ((9.90410 52.36760, 9.88002 51.87751, ... |

Out[16]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_52_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_53_0.png)

通过基于底层 Shapely 库对 GeoDataFrame 进行缓冲，我们可以在空间要素周围创建区域，这对于各种分析非常有用，例如确定影响范围、影响区域和邻近性分析。正如本例所示，通过缓冲，我们可以将 GeoDataFrame 中存储的所有点替换为给定半径的圆。

#### 24. 使用 GeoPandas 进行空间连接

**空间连接**是一种强大的操作，它基于两个 GeoDataFrame 之间的空间关系将它们组合起来。此操作对于集成不同的空间数据集和执行复杂的空间分析非常有用。GeoPandas 提供了 `sjoin` 方法来执行空间连接，允许我们基于相交、包含和被包含等空间关系合并 GeoDataFrame。

在下一个示例中，我们将通过组合本节中先前使用的两个数据集来说明空间连接。首先，我们再次读取全球国家级数据，其中包含每个国家的多边形边界。其次，我们使用 `cities_points` 字典重新创建包含每个城市点位置的全球城市选择表。

```python
# 导入必要的库
import geopandas as gpd
from shapely.geometry import Point

# 加载一个示例 GeoDataFrame（使用内置的
# 'naturalearth_lowres' 国家数据集）
gdf_countries = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# 创建城市的 GeoDataFrame
gdf_cities = gpd.GeoDataFrame(cities_points)
```

然后，我们应用几个数据准备步骤，例如在这些 DataFrame 中选择和重命名目标列。

```python
# 筛选并准备国家 GeoDataFrame
gdf_countries_filtered = gdf_countries[['name', 'geometry']].rename(
    columns={'name': 'country'}).set_index('country')
```

```python
# 筛选并准备城市 GeoDataFrame
gdf_cities_filtered = gdf_cities[['name', 'geometry']].rename(
    columns={'name': 'city'}).set_index('city')

# 显示筛选后的国家 GeoDataFrame 的前 3 行
print("筛选后的国家 GeoDataFrame：", "\n")
display(gdf_countries_filtered.head(3))

# 显示筛选后的城市 GeoDataFrame 的前 3 行
print("筛选后的城市 GeoDataFrame：", "\n")
display(gdf_cities_filtered.head(3))

# 打印筛选后的 GeoDataFrame 中的条目数量
print(f"国家数量：{len(gdf_countries_filtered)}", "\n")
print(f"城市数量：{len(gdf_cities_filtered)}", "\n")
```

筛选后的国家 GeoDataFrame：

| country | geometry |
|---|---|
| Fiji | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| Tanzania | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| W. Sahara | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |

筛选后的城市 GeoDataFrame：

| city | geometry |
|---|---|
| Budapest | POINT (19.04020 47.49790) |
| Vienna | POINT (16.37380 48.20820) |
| Barcelona | POINT (2.17340 41.38510) |

国家数量：177

城市数量：9

现在，我们执行空间连接。首先，我们将城市连接到国家，然后，我们将国家连接到城市。顺序将决定我们从空间连接中获得的输出类型。

```python
# 执行空间连接：位于国家内的城市
cities_within_countries = gpd.sjoin(gdf_cities_filtered,
                                  gdf_countries_filtered,
                                  how="inner",
                                  op="within")

print("匹配到国家的城市数量：",
      len(set(cities_within_countries.index)), "\n")
```

```python
print("位于国家内的城市：", "\n")
display(cities_within_countries)
cities_within_countries.plot()
```

匹配到国家的城市数量：9

位于国家内的城市：

| city | geometry | index_right |
| :--- | :--- | :--- |
| **Budapest** | POINT (19.04020 47.49790) | Hungary |
| **Vienna** | POINT (16.37380 48.20820) | Austria |
| **Barcelona** | POINT (2.17340 41.38510) | Spain |
| **New York** | POINT (-74.00600 40.71280) | United States of America |
| **Los Angeles** | POINT (-118.24300 34.05220) | United States of America |
| **Helsinki** | POINT (24.93540 60.16950) | Finland |
| **Dublin** | POINT (-6.26030 53.34980) | Ireland |
| **London** | POINT (-0.12780 51.50740) | United Kingdom |
| **Amsterdam** | POINT (4.90410 52.36760) | Netherlands |

Out[19]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_55_0.png)

```python
# 执行空间连接：包含城市的国家
countries_containing_cities = gpd.sjoin(gdf_countries_filtered,
                                       gdf_cities_filtered,
                                       how="inner",
                                       op="contains")

print("包含城市的国家数量：",
      len(set(countries_containing_cities.index)), "\n")

print("包含城市的国家：", "\n")
display(countries_containing_cities)
countries_containing_cities.plot()
```

包含城市的国家数量：8

包含城市的国家：

| country | geometry | index_right |
| :--- | :--- | :--- |
| United States of America | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... | Los Angeles |
| United States of America | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... | New York |
| Austria | POLYGON ((16.97967 48.12350, 16.90375 47.71487... | Vienna |
| Hungary | POLYGON ((22.08561 48.42226, 22.64082 48.15024... | Budapest |
| Netherlands | POLYGON ((6.90514 53.48216, 7.09205 53.14404, ... | Amsterdam |
| Spain | POLYGON ((-7.45373 37.09779, -7.53711 37.42890... | Barcelona |
| Ireland | POLYGON ((-6.19788 53.86757, -6.03299 53.15316... | Dublin |
| United Kingdom | MULTIPOLYGON (((-6.19788 53.86757, -6.95373 54... | London |
| Finland | POLYGON ((28.59193 69.06478, 28.44594 68.36461... | Helsinki |

Out[20]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_56_0.png)

一方面，这些结果表明空间连接成功地将所有九个城市匹配到了它们各自的国家，因此匹配到国家的城市数量等于原始 GeoDataFrame 中的城市数量。由于所有城市都匹配到了一个国家，**cities_within_countries** 地图显示了我们最初拥有的所有城市。

另一方面，通过连接九个城市，我们将全球 177 个国家的列表筛选为仅八个国家，因为纽约市和洛杉矶都属于美国。因此，**countries_containing_cities** 地图仅包含八个国家。

#### 25. 叠加 GeoDataFrame

**叠加** GeoDataFrame 涉及基于两个空间数据集之间的空间关系将它们组合起来，以创建一个新的 GeoDataFrame。GeoPandas 提供了 `overlay` 方法来执行这些操作，使我们能够高效地集成和分析空间数据。

在以下示例中，我们首先准备输入数据，其中包括内置的世界地图和我们使用 `cities_points` 字典选择的示例城市。然后，我们对包含城市的 GeoDataFrame 进行缓冲区处理，如 **缓冲 GeoDataFrame** 部分所示。最后，我们调用 `overlay` 方法，用它来创建一个包含城市缓冲区与相交国家多边形交集几何体的 GeoDataFrame。

```python
# Import the necessary libraries
import geopandas as gpd
from shapely.geometry import Point

# Load a sample GeoDataFrame
gdf_countries = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create the GeoDataFrame for cities
gdf_cities = gpd.GeoDataFrame(cities_points)

# Buffer the cities GeoDataFrame to create buffer zones around each city
gdf_cities_buffered = gdf_cities.copy()
gdf_cities_buffered['geometry'] = gdf_cities_buffered['geometry'].buffer(5)

# Filter and prepare the countries GeoDataFrame
gdf_countries_filtered = gdf_countries[['name', 'geometry']].rename(
    columns={'name': 'country'}).set_index('country')

# Perform an overlay operation to find the intersection
# of buffered cities with countries
gdf_over = gpd.overlay(gdf_countries_filtered,
                       gdf_cities_buffered,
                       how='intersection')

# Display the first 10 rows of the overlay result
print("Overlay result (first 10 rows):", "\n")
display(gdf_over.head(10))

# Plot the overlay result
gdf_over.plot()
```

叠加结果（前10行）：

| | name | geometry |
|---|---|---|
| 0 | New York | POLYGON ((-71.50506 45.00820, -73.34783 45.007... |
| 1 | New York | POLYGON ((-77.73789 43.62906, -76.82003 43.628... |
| 2 | Los Angeles | POLYGON ((-114.81500 32.52528, -114.72139 32.7... |
| 3 | Helsinki | POLYGON ((27.85528 56.75933, 27.77002 57.24426... |
| 4 | Los Angeles | POLYGON ((-115.99135 32.61239, -114.72139 32.7... |
| 5 | Barcelona | POLYGON ((6.52925 43.12889, 4.55696 43.39965, ... |
| 6 | Dublin | POLYGON ((-4.59235 48.68416, -4.37350 48.72088... |
| 7 | London | POLYGON ((-2.22572 47.06436, -2.96328 47.57033... |
| 8 | Amsterdam | POLYGON ((6.65823 49.20196, 8.09928 49.01778, ... |
| 9 | Barcelona | POLYGON ((1.46692 36.60565, 3.16170 36.78390, ... |

Out [21]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_58_0.png)

通过叠加 GeoDataFrames，我们可以基于相交区域组合两个数据框来创建新的 GeoDataFrames，从而实现更复杂、更有洞察力的地理空间分析。在叠加过程中，我们捕获几何体的相交部分，前面的代码块生成的是多边形，它们是圆（缓冲后的城市位置点）和国家的并集，从而在世界地图上形成了这些奇怪的、被圆形裁剪的国家片段。

#### 26. 溶解多边形

**溶解**多边形是一种空间操作，它根据指定的属性将 GeoDataFrame 中的多个几何体组合起来。此过程会合并具有相同指定属性值的几何体，为每个唯一值创建一个单一、统一的几何体。溶解有助于聚合空间数据并简化地理要素的表示。

为了演示溶解 GeoDataFrame 的工作原理，我们将合并 `naturalearth_lowres` 数据集中属于同一洲的所有国家。根据此 `dissolve` 操作，此单元格的最终输出将是一张洲级地图，而非国家级地图，因为国家边界将沿着共享属性——共同的洲——被溶解。为了更好地说明操作效果，我们在 `plot` 方法中将每个多边形的边框颜色设置为红色。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Plot the country-level world map
gdf.plot(edgecolor = 'red')

# Dissolve polygons by the 'continent' attribute to
# combine countries into continents
gdf_dissolved = gdf.dissolve(by='continent')

# Display the dissolved GeoDataFrame
print("Dissolved GeoDataFrame:", "\n")
display(gdf_dissolved)

# Print the size of the GeoDataFrame before and after the operation
print("Number of records before the dissolve: ", len(gdf), "\n")
print("Number of records before the dissolve: ", len(gdf_dissolved), "\n")

# Plot the dissolved GeoDataFrame to visualize the combined continents
gdf_dissolved.plot(edgecolor = 'red')
```

溶解后的 GeoDataFrame：

| continent | geometry | pop_est | name | iso_a3 | gdp_md_est |
|---|---|---|---|---|---|
| Africa | MULTIPOLYGON (((-11.43878 6.78592, -11.70819 6... | 58005463.0 | Tanzania | TZA | 63177 |
| Antarctica | MULTIPOLYGON (((-61.13898 -79.98137, -60.61012... | 4490.0 | Antarctica | ATA | 898 |
| Asia | MULTIPOLYGON (((48.67923 14.00320, 48.23895 13... | 18513930.0 | Kazakhstan | KAZ | 181665 |
| Europe | MULTIPOLYGON (((-53.55484 2.33490, -53.77852 2... | 144373535.0 | Russia | RUS | 1699876 |
| North America | MULTIPOLYGON (((-155.22217 19.23972, -155.5421... | 37589262.0 | Canada | CAN | 1736425 |
| Oceania | MULTIPOLYGON (((147.91405 -43.21152, 147.56456... | 889953.0 | Fiji | FJI | 5496 |
| Seven seas (open ocean) | POLYGON ((68.93500 -48.62500, 69.58000 -48.940... | 140.0 | Fr. S. Antarctic Lands | ATF | 16 |
| South America | MULTIPOLYGON (((-68.63999 -55.58002, -69.23210... | 44938712.0 | Argentina | ARG | 445445 |

溶解前的记录数：177

溶解前的记录数：8

```
Out[22]: <Axes: >
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_60_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_61_0.png)

输出图像显示了国家级的原始地图和洲级的溶解地图，其中每个多边形的边线都标记为红色。这种边框着色在第一个图中突出了各个国家，而在第二个图中只显示了洲的边界。

#### 27. 拆分 GeoDataFrame 中的几何体

正如我们可以合并几何体（例如，基于共同属性进行溶解），我们也可以**拆分**它们。具体来说，拆分 GeoDataFrame 中的几何体涉及将多部件几何体（如 MultiPolygons 或 MultiLineStrings）分解为其各个组成部分。此过程对于分别详细分析和操作每个组成部分非常有用。GeoPandas 提供了 `explode` 方法来实现这一点，它将多部件几何体拆分为单个几何体，并为每个部分创建一个新行。通过拆分 GeoDataFrame 中的几何体，我们可以分别分析和操作多部件几何体的每个组成部分，从而实现更详细和精细的空间分析。

为了演示这一点，我们首先读取国家级世界地图数据集。通过显示其前十行，我们已经可以看到其中包含多个 MultiPolygons。一旦我们应用 explode 命令，我们将看到结果 GeoDataFrame 中的记录数量显著增加，每个几何体都存储为 Polygon。这说明所有的 MultiPolygons 都被高效地拆分成了单独的 Polygons，每个多边形都继承了初始数据记录的所有其他属性。这种转换允许进行更精细的空间分析和操作。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Display the original GeoDataFrame
print("Original GeoDataFrame:", "\n")
display(gdf.head(10))

# Split multi-part geometries into their individual components
# using the explode method
gdf_exploded = gdf.explode(index_parts=True)

# Display the exploded GeoDataFrame
print("Exploded GeoDataFrame:", "\n")
display(gdf_exploded.head(10))

# Print the size of the GeoDataFrame before and after the operation
print("Number of records before the explode: ", len(gdf), "\n")
print("Number of records before the explode: ", len(gdf_exploded), "\n")
```

原始 GeoDataFrame：

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 0 | 889953.0 | Oceania | Fiji | FJI | 5496 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |
| 3 | 37589262.0 | North America | Canada | CAN | 1736425 | MULTIPOLYGON (((-122.84000 49.00000, -122.9742... |
| 4 | 328239523.0 | North America | United States of America | USA | 21433226 | MULTIPOLYGON (((-122.84000 49.00000, -120.0000... |
| 5 | 18513930.0 | Asia | Kazakhstan | KAZ | 181665 | POLYGON ((87.35997 49.21498, 86.59878 48.54918... |
| 6 | 33580650.0 | Asia | Uzbekistan | UZB | 57921 | POLYGON ((55.96819 41.30864, 55.92892 44.99586... |
| 7 | 8776109.0 | Oceania | Papua New Guinea | PNG | 24829 | MULTIPOLYGON (((141.00021 -2.60015, 142.73525 ... |
| 8 | 270625568.0 | Asia | Indonesia | IDN | 1119190 | MULTIPOLYGON (((141.00021 -2.60015, 141.01706 ... |
| 9 | 44938712.0 | South America | Argentina | ARG | 445445 | MULTIPOLYGON (((-68.63401 -52.63637, -68.25000... |

展开后的 GeoDataFrame：

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 0 0 | 889953.0 | 大洋洲 | 斐济 | FJI | 5496 | POLYGON ((180.00000 -16.06713, 180.00000 -16.5... |
| 1 | 889953.0 | 大洋洲 | 斐济 | FJI | 5496 | POLYGON ((178.12557 -17.50481, 178.37360 -17.3... |
| 2 | 889953.0 | 大洋洲 | 斐济 | FJI | 5496 | POLYGON ((-179.79332 -16.02088, -179.91737 -16... |
| 1 0 | 58005463.0 | 非洲 | 坦桑尼亚 | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 2 0 | 603253.0 | 非洲 | 西撒哈拉 | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |
| 3 0 | 37589262.0 | 北美洲 | 加拿大 | CAN | 1736425 | POLYGON ((-122.84000 49.00000, -122.97421 49.0... |
| 1 | 37589262.0 | 北美洲 | 加拿大 | CAN | 1736425 | POLYGON ((-83.99367 62.45280, -83.25048 62.914... |
| 2 | 37589262.0 | 北美洲 | 加拿大 | CAN | 1736425 | POLYGON ((-79.77583 72.80290, -80.87610 73.333... |
| 3 | 37589262.0 | 北美洲 | 加拿大 | CAN | 1736425 | POLYGON ((-80.31539 62.08557, -79.92939 62.385... |
| 4 | 37589262.0 | 北美洲 | 加拿大 | CAN | 1736425 | POLYGON ((-93.61276 74.98000, -94.15691 74.592... |

展开前的记录数：177

展开后的记录数：287

#### 28. 在 GeoDataFrame 上应用简单函数

将函数应用于 GeoDataFrame 中的几何对象，使我们能够基于空间属性计算新的属性。GeoPandas 使得使用 Python 的列表推导式和 `apply` 方法来派生额外的列变得非常容易，例如长度和面积等几何属性。

在下面的示例中，我们将使用这两种方法向包含世界地图的 GeoDataFrame 添加新列。这些新列将包含长度和面积，以及几何对象的精确类型。

```python
# 导入必要的库
import geopandas as gpd

# 加载一个示例 GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# 筛选 GeoDataFrame 以仅包含
# 本示例所需的列
gdf_countries_filtered = gdf[['name', 'geometry']].rename(
    columns={'name': 'country'}).set_index('country')

# 显示 GeoDataFrame
gdf_countries_filtered.head(3)
```

| country | geometry |
|---|---|
| 斐济 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... |
| 坦桑尼亚 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... |
| 西撒哈拉 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... |

```python
# 计算每个几何对象的长度并将其作为新列添加
gdf_countries_filtered['geometry_length'] = \
    gdf_countries_filtered['geometry'].apply(
        lambda x: x.length)

# 计算每个几何对象的面积并将其作为新列添加
gdf_countries_filtered['geometry_area'] = \
    gdf_countries_filtered['geometry'].apply(
        lambda x: x.area)

# 计算每个几何对象的类型并将其作为新列添加
gdf_countries_filtered['geometry_type'] = \
    gdf_countries_filtered['geometry'].apply(
        lambda x: type(x).__name__)

# 显示 GeoDataFrame
gdf_countries_filtered.head(3)
```

| country | geometry | geometry_length | geometry_area | geometry_type |
|---|---|---|---|---|
| 斐济 | MULTIPOLYGON (((180.00000 -16.06713, 180.00000... | 8.991010 | 1.639511 | MultiPolygon |
| 坦桑尼亚 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 37.260671 | 76.301964 | Polygon |
| 西撒哈拉 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 27.662143 | 8.603984 | Polygon |

通过在 GeoDataFrame 上应用简单函数，我们可以轻松计算并添加新的几何属性，从而增强我们的空间数据分析能力。

#### 29. 生成随机合成数据

生成随机合成数据对于测试、模拟和演示地理空间技术非常有用。在这个示例中，我们将使用世界地图 GeoDataFrame，确定其边界框，并使用 NumPy 在该边界框内均匀随机地生成 1000 个点。一旦点被生成并存储在 GeoDataFrame 中，我们将可视化结果。

```python
# 导入必要的库
import geopandas as gpd
import numpy as np
from shapely.geometry import Point

# 加载一个示例 GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# 计算 GeoDataFrame 的最小和最大边界
bounds = gdf.total_bounds
minx, miny, maxx, maxy = bounds

# 初始化一个空列表以存储随机点
random_points = []

# 在边界内生成 1000 个随机点
for _ in range(1000):
    x = np.random.uniform(minx, maxx)
    y = np.random.uniform(miny, maxy)
    random_points.append(Point(x, y))

# 从随机点列表创建一个 GeoDataFrame
gdf_rand = gpd.GeoDataFrame(random_points, columns=['geometry'])

# 绘制带有随机点的 GeoDataFrame
gdf_rand.plot()
```

Out[26]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_66_0.png)

通过生成随机合成数据，我们可以为空间分析、模拟和演示创建测试数据集，从而增强我们开发和测试地理空间技术的能力。

#### 30. 统计多边形内的点数

统计多边形内的点数是一项常见的空间分析任务，它有助于确定有多少点要素落在每个多边形要素内。这对于各种应用非常有用，例如人口密度分析、事件聚类和资源分配。GeoPandas 提供了执行空间连接和分组操作的工具来实现这一点。

在本练习中，我们将结合前面章节的几种技术。首先，我们将创建 10,000 个随机点，分布在世界地图上（`gdf_rand`）。然后，我们将使用空间连接将每个点匹配到一个国家（`gdf_joined`），并统计每个国家内的点数（`gdf_counted`）。这个任务类似于之前的空间连接示例，但使用的数据规模更接近现实世界的预期。最后，我们将合并准备好的数据，将点计数值连接到原始 DataFrame（`gdf`），以准备一个适合进一步空间分析的数据表。

```python
# 导入必要的库
import geopandas as gpd
from shapely.geometry import Point
import numpy as np

# 加载一个示例 GeoDataFrame
gdf_countries = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# 计算 GeoDataFrame 的最小和最大边界
bounds = gdf_countries.total_bounds
minx, miny, maxx, maxy = bounds
```

```python
# 初始化一个空列表以存储随机点
random_points = []

# 在边界内生成 10000 个随机点
for _ in range(10000):
    x = np.random.uniform(minx, maxx)
    y = np.random.uniform(miny, maxy)
    random_points.append(Point(x, y))

# 从随机点列表创建一个 GeoDataFrame
gdf_rand = gpd.GeoDataFrame(random_points, columns=['geometry'])

# 筛选并准备国家 GeoDataFrame
gdf_countries_filtered = gdf_countries[['name', 'geometry']].rename(
    columns={'name': 'country'}).set_index('country')

# 执行空间连接以查找哪些点落在哪些国家内
gdf_joined = gpd.sjoin(gdf_rand,
                        gdf_countries_filtered,
                        how='left',
                        op='within')

# 统计每个多边形（国家）内的点数
gdf_counted = gdf_joined.groupby(by='index_right').count()[['geometry']]
gdf_counted = gdf_counted.rename(
    columns = {'geometry' : 'number_of_points'})

# 显示前 10 个多边形（国家）内的点数
gdf_counted.sort_values(by = 'number_of_points', ascending = False).head(10)
```

Out[27]:

| index_right | number_of_points |
| :--- | :--- |
| 南极洲 | 931 |
| 俄罗斯 | 447 |
| 加拿大 | 261 |
| 美利坚合众国 | 170 |
| 中国 | 135 |
| 巴西 | 112 |
| 格陵兰 | 110 |
| 澳大利亚 | 108 |
| 哈萨克斯坦 | 50 |
| 印度 | 48 |

```python
# 使用国家名称作为连接键
# 将原始 GeoDataFrame 与计数 DataFrame 合并
gdf_merged = gdf.merge(gdf_counted, left_on = 'name', right_index = True)
```

gdf_merged = gdf_merged[['name', 'number_of_points']]
gdf_merged.head(10)

| | name | number_of_points |
|---|---|---|
| 1 | Tanzania | 14 |
| 2 | W. Sahara | 2 |
| 3 | Canada | 261 |
| 4 | United States of America | 170 |
| 5 | Kazakhstan | 50 |
| 6 | Uzbekistan | 8 |
| 7 | Papua New Guinea | 7 |
| 8 | Indonesia | 26 |
| 9 | Argentina | 43 |
| 10 | Chile | 10 |

在这个例子中，我们结合了之前介绍的几个步骤，以创建新的地理空间洞察，并将其合并到现有的GeoDataFrame中。通过执行多边形内点计数练习，我们可以分析空间分布和关系，从而洞察诸如人口密度、事件聚类和资源分配等模式。

### GeoPandas 总结

在本章中，我们探索了GeoPandas的综合功能，它是Pandas库的一个扩展，专为地理空间矢量数据分析而设计。我们首先理解了栅格数据和矢量数据之间的区别，并强调了GeoPandas在处理点、线和多边形等矢量数据方面的优势。通过Shapely与GeoPandas的集成，我们获得了一个强大的工具包，可用于各种空间操作，例如缓冲、分割和合并几何图形。我们展示了实际应用，包括从头创建GeoDataFrames、将Pandas DataFrames转换为GeoDataFrames，以及将GeoDataFrames导出为常见的GIS文件格式，如Shapefile和GeoJSON。

此外，我们还探索了用于高级空间分析的工具，例如空间连接和叠加，以组合和分析不同的地理空间数据集。本章还涵盖了生成随机合成数据、执行点在多边形内分析以及使用GeoPandas内置绘图功能可视化地理空间数据的方法。通过实际示例和详细解释，我们阐明了如何使用GeoPandas从地理空间数据中提取有意义的洞察，使其成为任何从事空间分析工作的人不可或缺的工具。

### 可视化地理空间数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_69_0.png)

我们可以将地理空间数据科学称为地图的定量科学。因此，数据可视化是理解空间信息的主要支柱。如今，有许多强大的技术可以将原始空间数据转化为直观、交互且信息丰富的可视化表示。在接下来的章节中，我们将探索Python中最广泛使用的这些工具。

首先，我们将学习如何使用Matplotlib为分类和连续数据着色，以及如何使用Contextily的底图来增强我们可视化的上下文。然后，我们将绕道使用Folium和Plotly创建交互式地图。我们还将介绍高级可视化技术，例如生成热力图、叠加多个GeoDataFrames，以及使用Matplotlib和Pydeck可视化3D几何图形。这些示例将构建创建详细、引人入胜且富有洞察力的地理空间可视化所需的基本技能，这些技能可应用于广泛的数据分析任务。

#### 31. 使用Matplotlib为地理空间数据进行分类着色

使用**分类值**可视化地理空间数据可以为存储在GeoDataFrames中的不同类型的记录提供清晰且富有洞察力的表示。实现这一点的一种有效方法是使用[Matplotlib](https://matplotlib.org/)进行分类着色。

在下面的示例中，我们将依赖`GeoPandas`的内置世界地图数据集，并使用`Matplotlib`可视化世界地图，其中每个国家根据其存储在分类数据列`continent`中的大洲进行着色。首先，我们使用`plt.subplots`创建一个图形和坐标轴，以确保绘图的灵活性。在这个例子中，我们选择图形大小为(10, 4)，它以英寸为单位衡量画布在水平和垂直方向上的尺寸。

然后，我们为`plot`函数引入了几个进一步的参数。`alpha`参数控制透明度（值为0.9，表示10%的不透明度），`cmap`指定颜色映射（这里我使用了内置的`tab10`颜色映射）。其他格式化包括自定义边界线的样式以及向绘图添加自定义图例框。

```python
# Import the relevant packages
import geopandas as gpd
import matplotlib.pyplot as plt

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a figure and axis for the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 4))

# Plot the GeoDataFrame with categorical coloring by continent
gdf.plot(
    ax=ax,
    column='continent',  # Column to determine colors
    alpha=0.9,  # Transparency level
    cmap='tab10',  # Colormap
    edgecolor='w',  # Color of the edges
    linewidth=1,  # Width of the edges
    legend=True  # Display legend
)

# Customize the legend
legend = ax.get_legend()  # Get the legend object
legend.set_bbox_to_anchor((1, 1))  # Position the legend outside the plot
legend.set_frame_on(False)  # Turn off the legend frame

# Set font size for legend text
for text in legend.get_texts():
    text.set_fontsize(8)

# Further adjust the legend position
legend.set_bbox_to_anchor((1.25, 0.8))

# Remove axis for a cleaner look
ax.axis('off')

# Display the plot
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_71_0.png)

这种方法有助于创建清晰且视觉吸引力强的地图，有效地表示地理空间数据中的不同类别。通过使用Matplotlib广泛的自定义选项，我们可以进一步调整地图，将其转化为洞察和数据驱动的故事。

#### 32. 使用Matplotlib进行线性比例的连续值着色

使用**连续值**可视化地理空间数据可以深入了解数据中的空间变化和分布。实现这一点的一种有效方法是使用`Matplotlib`进行连续值着色，这将产生所谓的**分级统计图**。

在下面的示例中，我们将再次依赖GeoPandas的内置世界地图数据集，并使用Matplotlib可视化世界地图，其中每个国家根据其存储在连续数据列`pop_est`中的人口估计值进行着色。首先，我们使用`plt.subplots`创建一个图形和坐标轴，以确保绘图的灵活性。在这个例子中，我选择图形大小为(10, 4)，它以英寸为单位衡量画布在水平和垂直方向上的尺寸。

然后，我们为`plot`函数引入了几个参数。`column`参数指定要可视化的数据列（在本例中为`pop_est`），`cmap`定义颜色映射（这里我们使用`RdYlGn`颜色映射，它从红色过渡到黄色再到绿色）。`linewidth`和`edgecolor`参数控制国家边界的外观，确保国家之间的清晰分隔。`legend`参数设置为`True`以显示图例，为表示连续值的颜色渐变提供上下文。

```python
# Necessary package imports
import geopandas as gpd
import matplotlib.pyplot as plt

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a figure and axis for the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 4))

# Plot the GeoDataFrame with continuous value
# coloring by population estimate
gdf.plot(
    column='pop_est',  # Column to determine colors
    ax=ax,
    cmap='RdYlGn',  # Colormap
    linewidth=1,  # Width of the edges
    edgecolor='w',  # Color of the edges
    legend=True  # Display legend
)

# Remove axis for a cleaner look
ax.axis('off')

# Display the plot
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_72_0.png)

这个例子创建了一个分级统计图，这是一种地图类型，其中区域根据所表示变量的值按比例着色或填充图案。通过使用连续值着色，我们可以有效地可视化不同国家的人口估计值在全球范围内的比较，从而提供对数据的深刻洞察。

最后要指出的是，从这张地图中得出的一个关键观察是，中国和印度是迄今为止最绿的国家，巴西和美国紧随其后，呈橙色。与此同时，

#### 33. 使用 Matplotlib 进行连续值着色与对数刻度

通过应用不同的缩放技术来更好地表示数据分布，可以进一步增强地理空间数据的连续值可视化效果。一种有效的方法是使用**对数刻度**，它能为数值范围广泛的数据提供更多细节。在本节中，我们将探讨如何借助 Matplotlib，使用对数刻度来可视化具有连续值的地理空间数据。

我们将再次依赖 GeoPandas 的内置世界地图数据集，并使用 Matplotlib 可视化一张世界地图，其中每个国家根据其存储在连续数据列 `pop_est` 中的人口估计值进行着色。这一次，我们将对人口数据应用对数刻度，以更好地处理其广泛的数值范围。

要进行这种缩放，首先，我们使用 Matplotlib 中的 `LogNorm` 创建一个归一化对象，该对象对数据进行对数缩放。我们将 `vmin` 和 `vmax` 参数设置为人口估计值的最小值和最大值，以定义我们在上一段中引入的刻度范围。然后，我们使用相同的 `plt.subplots` 创建一个图形和坐标轴，图形尺寸为 (10, 4) 英寸。

最后，我们使用 `plot` 函数并设置多个参数：`column` 指定要可视化的数据列（`pop_est`），`cmap` 定义颜色映射（`RdYlGn`），`norm` 应用对数刻度。`linewidth` 和 `edgecolor` 参数控制国家边界的外观，`legend` 参数设置为 `True` 以显示图例。

```python
# Library imports
import geopandas as gpd
import matplotlib.pyplot as plt
from matplotlib.colors import LogNorm

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a logarithmic normalization object
norm = LogNorm(vmin=gdf['pop_est'].min(), vmax=gdf['pop_est'].max())

# Create a figure and axis for the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 4))

# Plot the GeoDataFrame with continuous value coloring
# by population estimate using logarithmic scale
gdf.plot(
    column='pop_est',  # Column to determine colors
    ax=ax,
    cmap='RdYlGn',  # Colormap
    linewidth=1,  # Width of the edges
    edgecolor='w',  # Color of the edges
    legend=True,  # Display legend
    norm=norm  # Apply logarithmic normalization
)

# Remove axis for a cleaner look
ax.axis('off')

# Display the plot
plt.show()
```

使用对数刻度有助于揭示数据中可能被线性刻度掩盖的模式和细节，尤其是在处理跨越多个数量级的数据时，例如从中国到南极洲不同地理区域的人口水平。这种缩放方法允许对地理空间数据进行更细致、更具洞察力的表示，突显了线性刻度下不易察觉的差异。

#### 34. 可视化多个 GeoDataFrame

在同一张图上可视化多个 GeoDataFrame 可以比较不同的数据集，并将附加信息叠加在单张地图上。当我们想要突出显示特定特征或比较各种地理数据集时，这种技术特别有用。

在下面的示例中，我们将使用两个 GeoDataFrame：一个代表世界地图（`gdf`），另一个包含我们在上一章中学习使用 `Numpy` 生成的随机地理点（`gdf_rand`）。我们将以灰色可视化世界地图，并将随机点叠加为深红色。这使我们能够在世界地图的背景下看到这些点，从而增强我们对其地理分布的理解。

在下面的代码块中，首先我们使用 `plt.subplots` 创建一个图形和坐标轴，图形尺寸为 (10, 4) 英寸。然后，我们使用 `plot` 函数绘制世界地图 GeoDataFrame（`gdf`），将 `column` 参数设置为 `continent` 进行分类，`color` 设置为灰色作为中性背景，`alpha` 设置透明度，`edgecolor` 和 `linewidth` 用于边界样式。接下来，我们通过使用 `plot` 函数添加包含随机点的 GeoDataFrame（`gdf_rand`），指定 `markersize` 和 `color` 参数以深红色突出显示这些点。

```python
# Import all necessary libraries
import geopandas as gpd
import matplotlib.pyplot as plt
import numpy as np
from shapely.geometry import Point

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Calculate the minimum and maximum bounds of the GeoDataFrame
bounds = gdf.total_bounds
minx, miny, maxx, maxy = bounds

# Initialize an empty list to store random points
random_points = []

# Generate 1000 random points within the bounds
for _ in range(1000):
    x = np.random.uniform(minx, maxx)
    y = np.random.uniform(miny, maxy)
    random_points.append(Point(x, y))

# Create a GeoDataFrame from the list of random points
gdf_rand = gpd.GeoDataFrame(random_points, columns=['geometry'])

# Create a figure and axis for the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 4))

# Plot the world map GeoDataFrame with grey color
gdf.plot(
    ax=ax,
    column='continent',  # Column to determine colors
    color='grey',  # Base color
    alpha=0.9,  # Transparency level
    edgecolor='w',  # Color of the edges
    linewidth=1  # Width of the edges
)

# Overlay the random points GeoDataFrame with crimson color
gdf_rand.plot(
    ax=ax,
    markersize=3,  # Size of the points
    color='crimson'  # Color of the points
)

# Remove axis for a cleaner look
ax.axis('off')

# Display the plot
plt.show()
```

通过在单张地图上可视化多个 GeoDataFrame，我们可以有效地组合和比较不同的数据集，增强地理空间可视化的可解释性和丰富性。这种技术对于将附加数据（如兴趣点）叠加在底图上特别有用，为我们提供了更全面的地理数据视图。

#### 35. 从点数据创建热力图

**热力图**是可视化地图上点数据的聚合和密度等度量的有效方法。它们清晰地表示了点高度集中的区域，这对于识别数据中的热点和其他空间模式特别有用。在本节中，我们将探讨如何使用先前介绍的 Matplotlib 和 GeoPandas 工具从点数据创建热力图。

我们将在 GeoDataFrame（`gdf`）的边界内生成一组通常的随机点，并创建热力图来可视化这些点的密度。我们将首先导入全球地图，然后使用 `Numpy` 生成随机点。接着，我们对随机点 GeoDataFrame 执行空间连接，将每个点附加到其所属的国家（在后台使用 within 测试），然后使用 `groupby` 函数计算每个国家内的点数（`gdf_counted`）。最后，我们将随机点绘制为深红色，并使用 `count` 列可视化热力图以表示点的密度。我们使用 `Reds` 颜色映射来创建渐变效果，突出显示点数较多的区域。

```python
# Import all necessary libraries
import geopandas as gpd
import matplotlib.pyplot as plt
import numpy as np
from shapely.geometry import Point

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Define the bounds of the GeoDataFrame
mins = gdf.bounds.min().to_dict()
maxs = gdf.bounds.max().to_dict()

# Generate random points within the bounds
random_points = []
for _ in range(1000):
    x = np.random.uniform(mins['minx'], maxs['maxx'])
    y = np.random.uniform(mins['miny'], maxs['maxy'])
    random_points.append(Point(x, y))

# Create a GeoDataFrame for the random points
gdf_rand = gpd.GeoDataFrame(random_points, columns=['geometry'])
gdf_rand.head(3)
```

| | geometry |
|---|---|
| 0 | POINT (-136.33069 -9.56068) |
| 1 | POINT (-151.32944 74.90048) |
| 2 | POINT (-32.81364 3.00328) |

```python
# Perform a spatial join to count the number
# of points within each geographic region
gdf_joined = gpd.sjoin(gdf_rand, gdf)
gdf_counted = gdf_joined.groupby(by='name').count()[['geometry']]

# Rename the 'geometry' column to 'count' and
# merge with the base GeoDataFrame
gdf_counted = gdf_counted.rename(
    columns={'geometry': 'count'}).merge(
    gdf[['name', 'geometry']],
    left_index=True, right_on='name')

gdf_counted = gpd.GeoDataFrame(gdf_counted)

# Display the first 3 entries of the counted GeoDataFrame
gdf_counted.head(3)
```

#### 36. 使用 Contextily 添加底图

通过添加底图来增强地理空间可视化，可以提供有价值的地理背景信息，使我们的数据更具信息量和视觉吸引力。Contextily 是一个 Python 库，它允许我们将来自不同提供商的底图添加到 GeoPandas 绘图中。

在下面的示例中，我们将使用通常的 GeoDataFrame（`gdf`）来表示世界地图，并将其绘制在 Esri 的 WorldTopoMap 提供的底图上。在可视化地图时，我们将调整和自定义本章前面介绍的绘图参数，并将数据集和底图都投影到 Web 墨卡托投影。此外，为了提高可见性，我们排除了南极洲。这张组合地图将为我们提供详细的地理背景，以更好地理解所绘数据的上下文。

```
# Import all necessary libraries
import geopandas as gpd
import matplotlib.pyplot as plt
import contextily as ctx

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
gdf = gdf[gdf.continent != 'Antarctica']
crs = 'EPSG:3857'
gdf = gdf.to_crs(crs)

# Create a figure and axis for the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 10))

# Plot the GeoDataFrame with transparent fill and white edges
gdf.plot(
    ax=ax,
    column='continent',  # Column to determine colors
    alpha=0.9,  # Transparency level
    color='None',  # Transparent fill
    edgecolor='r',  # Color of the edges
    linewidth=1  # Width of the edges
)

# Add basemap using Contextily
ctx.add_basemap(
    ax,
    crs=crs,  # Coordinate reference system of the GeoDataFrame
    url=ctx.providers.Esri.WorldTopoMap  # URL of the basemap provider
)

# Remove axis for a cleaner look
ax.axis('off')
```

```
Out[11]: (np.float64(-22041259.17706817),
         np.float64(22041259.177068174),
         np.float64(-8777603.387860391),
         np.float64(19736079.384779695))
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_80_0.png)

Tiles (C) Esri -- Esri, DeLorme, NAVTEQ, TomTom, Intermap, iPC, USGS, FAO, NPS, NRCAN, GeoBase, Kadaster NL, Ordnance Survey, Esri Japan, METI, Esri China (Hong Kong), and the GIS User Community

现在，我们再来看看如何进一步探索底图提供商并列出他们当前可用的底图类型：

```
In [12]: # Print the list of base map providers
        providers = ctx.providers
        print("Base map providers: ", dir(providers), "\n")

        # Print the available base maps from Esri
        esri_maps = providers.Esri
        print("\nBase maps by Esri: ", dir(esri_maps), "\n")
```

Base map providers:  ['BasemapAT', 'CartoDB', 'Esri', 'FreeMapSK', 'GeoportailFrance', 'HERE', 'HikeBike', 'Hydda', 'JusticeMap', 'MapBox', 'MtbMap', 'NASAGIBS', 'NLS', 'OneMapSG', 'OpenFireMap', 'OpenMapSurfer', 'OpenPtMap', 'OpenRailwayMap', 'OpenSeaMap', 'OpenStreetMap', 'OpenTopoMap', 'OpenWeatherMap', 'SafeCast', 'Stamen', 'Thunderforest', 'Wikimedia', 'nlmaps']

Base maps by Esri:  ['DeLorme', 'NatGeoWorldMap', 'OceanBasemap', 'WorldGrayCanvas', 'WorldImagery', 'WorldPhysical', 'WorldShadedRelief', 'WorldStreetMap', 'WorldTerrain', 'WorldTopoMap']

正如我们在本节所学，添加底图，例如使用 Contextily，可以通过详细的视觉地理背景显著增强我们地理空间数据的视觉上下文。

#### 37. 使用 Folium 创建简单的交互式地图

**交互式地图**可以通过允许我们实时探索数据集，提供一种更具吸引力和信息量的方式来可视化地理空间数据。[Folium](https://python-visualization.github.io/folium/) 是一个强大的 Python 库，它利用 Leaflet.js 库，使得创建此类交互式地图变得轻而易举。

在下面的示例中，我们将使用通常的 GeoDataFrame（`gdf`）来表示世界地图，并首先使用 `to_json` 方法将其转换为 GeoJSON 格式，以确保数据与 Folium 兼容。然后，我们使用 `folium.Map` 函数创建一个以坐标 `[0, 0]` 为中心、初始缩放级别为 2 的底图。我们使用 `folium.GeoJson` 函数将 GeoJSON 数据添加到地图中。我们还通过在 `folium.GeoJsonTooltip` 中指定 `fields` 和 `aliases` 参数来添加工具提示以显示国家名称。

最后，我们使用 `folium.LayerControl` 函数向地图添加图层控件，允许用户切换不同图层的显示和隐藏，将交互式地图保存为交互式 HTML 文件，并将其显示为代码单元格的输出。

```
# Import all necessary libraries
import geopandas as gpd
import folium

# Load the sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Convert GeoDataFrame to GeoJSON
geojson_data = gdf.to_json()

# Set the desired width and height in pixels
width = 800
height = 600

# Create a base map centered at coordinates [0, 0]
# with zoom level 2 and predefined size
m = folium.Map(location=[0, 0], zoom_start=2, width=width, height=height)

# Add GeoJSON data to the map with tooltips for country names
folium.GeoJson(
    geojson_data,
    name='Countries',
    tooltip=folium.GeoJsonTooltip(fields=['name'], aliases=['Country:'])
).add_to(m)

# Add layer control to the map
folium.LayerControl().add_to(m)
```

```
# Save the map to an HTML file
m.save('countries_map.html')

# Display the map in the notebook
# m
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_82_0.png)

通过使用 Folium，我们可以创建交互式地图，允许用户以动态方式探索地理空间数据。工具提示和图层控件的添加增强了用户体验，使得更容易获得洞察并理解数据中的空间关系。

#### 38. 使用 Plotly 创建简单的交互式地图

Plotly 是一个多功能的 Python 库，用于创建交互式可视化，包括地图。通过使用 Plotly，我们可以制作交互式地图，实现丰富的交互性和详细的数据探索。

在下面的示例中，我们将使用 GeoPandas 的另一个内置数据集，关于全球城市（`gdf_cities`），其中包含世界各地的城市位置。经过一些准备步骤后，我们将几何图形转换为一对二维数组，并将它们存储在我们称为 `lon` 和 `lat` 的列中。

然后，我们使用 Plotly Express 中的 `px.scatter_mapbox` 函数来创建交互式地图。我们指定刚刚创建的纬度和经度列，并包含各种格式化命令，如悬停信息、地图样式、缩放级别和地图中心。作为最后的修饰，我们更新布局以移除边距，使外观更整洁，并显示交互式地图。

```
# Import all necessary libraries
import geopandas as gpd
import plotly.express as px

# Load the sample dataset of cities (replace with your actual data)
gdf_cities = gpd.read_file(gpd.datasets.get_path('naturalearth_cities'))

# Ensure the GeoDataFrame has a unique identifier column
gdf_cities['id'] = gdf_cities.index.astype(str)

# Step 1: Convert the geometries to a format Plotly can understand
gdf_cities['lon'] = gdf_cities.geometry.x
gdf_cities['lat'] = gdf_cities.geometry.y

# Step 2: Create a Plotly map
fig = px.scatter_mapbox(
    gdf_cities,
    lat="lat",
    lon="lon",
    hover_name="name",
    mapbox_style="carto-positron",
    zoom=1,
    center={"lat": 0, "lon": 0},
)

# Set the desired width and height in pixels
width = 800
height = 600

# Remove margins for a cleaner look and set the figure size
fig.update_layout(
    margin={"r":0,"t":0,"l":0,"b":0},
    width=width,
    height=height
)

# Step 3: Show the figure
fig.show()
```

通过使用Plotly，我们可以创建高度交互且视觉吸引力强的地图，这些地图易于集成到Web应用程序和交互式报告中。添加悬停信息和自定义地图样式的能力提升了用户体验，使得探索和理解数据的空间方面变得更加容易。

#### 39. 使用Matplotlib可视化3D几何体

虽然我们大部分的地理空间之旅都涵盖了2D几何体，但有时可视化**3D几何体**可以提供对数据中空间关系和结构更全面的理解。Matplotlib的3D绘图功能允许我们创建和可视化在Shapely中创建的复杂3D几何体，例如点、线和多边形。

在本节中，我们将简要回顾如何操作。在几个示例中，我们将使用Shapely创建和绘制3D几何体，包括一个点、一条线和一个多边形，并使用Matplotlib的`mpl_toolkits.mplot3d`模块来创建可视化效果。

```python
# Import all necessary libraries
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
from shapely.geometry import Point, LineString, Polygon

# Create 3D geometries
point_3d = Point(1.0, 2.0, 3.0)
line_3d = LineString([(1.0, 2.0, 3.0), (4.0, 5.0, 6.0), (7.0, 8.0, 9.0)])
polygon_3d = Polygon([(0.0, 0.0, 0.0), (1.0, 0.0, 1.0), (1.0, 1.0, 2.0),
                      (0.0, 1.0, 3.0), (0.0, 0.0, 0.0)])

# Initialize the plot
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Plot the 3D point
ax.scatter(point_3d.x, point_3d.y, point_3d.z,
           color='red', s=100, label='3D Point')

# Plot the 3D LineString
line_x, line_y, line_z = zip(*[(p[0], p[1], p[2])
                               for p in line_3d.coords])
ax.plot(line_x, line_y, line_z,
        color='blue', label='3D LineString')

# Plot the 3D Polygon
poly_x, poly_y, poly_z = zip(*[(p[0], p[1], p[2])
                               for p in polygon_3d.exterior.coords])
ax.plot(poly_x, poly_y, poly_z,
        color='green', label='3D Polygon')

# Set labels
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')

# Add legend
ax.legend()

# Show the plot
plt.show()
```

这里，我们展示了可以使用Matplotlib创建由Shapely定义的地理空间数据的静态3D可视化效果。

#### 40. 使用Pydeck可视化3D几何体

虽然Matplotlib是任何基于Python的可视化任务的直接选择，但3D可视化有时需要更专门的工具。其中之一是[Pydeck](https://pydeck.gl/)，一个用于创建交互式且视觉吸引力强的3D可视化的强大库。它利用WebGL来渲染高性能的可视化效果，特别适合地理空间数据。

在下面的示例中，我们将使用Shapely创建一个代表地图上柱子的3D多边形。具体来说，我们将一个2D圆形拉伸成一个柱体，换句话说，垂直延伸以在指定高度赋予其3D形态。虽然柱子的高度是任意的，但其位置位于布达佩斯最具标志性的历史广场之一——自由广场。

一旦我们创建了输入的GeoDataFrame，我们就可以继续使用Pydeck以3D方式渲染此几何体并加入交互功能。首先，我们在Pydeck中定义一个`PolygonLayer`，指定数据源、多边形坐标和拉伸属性。`get_elevation`属性用于设置多边形的高度，我们通过颜色和高亮选项来自定义外观。

然后，我们设置地图的初始视图状态，包括编码地图中心的经纬度坐标，以及默认缩放级别，并将地图保存为HTML文件。最后，我们也在代码单元格输出中显示地图。

```python
# Importing all necessary libraries
import geopandas as gpd
from shapely.geometry import Point
import pydeck as pdk

# Define coordinates for the column
x, y = 19.050331618793937, 47.50461561293986

# Create a 3D polygon geometry (column) and store it in a GeoDataFrame
column = Point(x, y).buffer(0.0001)
gdf_column = gpd.GeoDataFrame([{'geometry': column, 'height': 30}])

# Define the Pydeck layer
layer = pdk.Layer(
    'PolygonLayer',
    data=gdf_column,
    get_polygon='geometry.coordinates',
    extruded=True,
    get_elevation='height',
    elevation_scale=1,
    pickable=True,
    auto_highlight=True,
    get_line_color=[155, 255, 255],
    get_fill_color='[255, 0, scaled * 255]'
)

# Set the initial view state
view_state = pdk.ViewState(
    latitude=y,
    longitude=x,
    zoom=16,
    bearing=0,
    pitch=45,
)

# Set the desired width and height in pixels
width = 800
height = 600

# Create the 3D map with specified width and height
r = pdk.Deck(layers=[layer],
             initial_view_state=view_state,
             width=width,
             height=height)

# Display the map (uncomment the next line to save the map as an HTML file)
# r.to_html('3d_column_map.html')
# r
```

通过使用Pydeck，我们可以创建交互式3D可视化，为探索地理空间数据提供丰富且沉浸式的体验。这种方法对于可视化复杂的三维空间结构（如建筑模型和高程图）特别有用。

### 地理空间数据可视化总结

在本章中，我们探索了在Python中可视化地理空间数据的多种可能性，从基础工具到高级交互式地图库。我们首先使用Matplotlib进行基本的地理空间绘图，包括分类和连续值着色。通过利用Matplotlib的功能，我们展示了如何创建清晰且富有洞察力的地图，使用线性和对数刻度。我们还探索了创建3D几何体，展示了Matplotlib的3D绘图功能如何为地理空间数据增加深度和维度，为分析提供更丰富的背景。

进而介绍更交互式和视觉上更吸引人的工具，我们引入了Folium、Plotly和Pydeck。Folium和Plotly使我们能够轻松创建简单的交互式地图，允许用户通过基于Web的界面动态探索地理空间数据。使用Pydeck，我们将地理空间可视化提升到了新的水平，渲染支持复杂几何体和实时交互的高性能3D地图。通过这些示例，我们展示了Python地理空间可视化库的多功能性和强大功能，使读者掌握在从城市规划到环境监测等广泛应用中可视化和分析空间数据的技能。

### 地图投影

在地理空间分析中，我们研究地球表面的位置，而地球是三维的。然而，我们大多数的分析，以及我们的印刷地图和计算机屏幕，都是二维的。地图投影是允许我们将三维表面投影到二维平面上的技术集合，这些平面根据我们正在处理的特定用例（从城市规划到航海导航）量身定制。因此，理解和使用地图投影对于准确的地理空间数据分析和可视化至关重要。

地图投影使我们能够在二维平面上表示地球的三维表面，从而能够创建地图和执行空间分析。然而，这些转换通常会在空间数据的各个方面引入扭曲，例如距离、方向和面积。必须仔细管理这些扭曲，以保持空间数据的完整性。

在本章中，我们将探讨地图投影的技术方面，这些技术编码在所谓的坐标参考系统中。我们将首先概述这个概念

#### 41. 查询坐标参考系统

理解我们地理空间数据的**坐标参考系统（CRS）**是进行精确空间分析和可视化的基础。CRS定义了我们GeoDataFrame中的二维投影地图与地球真实位置之间的关系。在本节中，我们将通过查询和打印GeoPandas三个不同内置数据集的CRS，来概述三个简单的示例。

```python
import warnings
warnings.filterwarnings('ignore')
# Import the necessary library
import geopandas as gpd

import warnings
warnings.filterwarnings('ignore')
# Load sample dataset of world countries
gdf_countries = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

import warnings
warnings.filterwarnings('ignore')
# Load sample dataset of world world cities
gdf_cities = gpd.read_file(gpd.datasets.get_path('naturalearth_cities'))
import warnings
warnings.filterwarnings('ignore')
# Load sample dataset of NYC borough boundaries
gdf_nyc = gpd.read_file(gpd.datasets.get_path('nybb'))

import warnings
warnings.filterwarnings('ignore')
```

```python
# Query the CRS of each GeoDataFrame
print("CRS of world countries GeoDataFrame:")
print(gdf_countries.crs, "\n")

print("CRS of world cities GeoDataFrame:")
print(gdf_cities.crs, "\n")

print("CRS of NYC borough boundaries GeoDataFrame:")
print(gdf_nyc.crs, "\n")
```

```
CRS of world countries GeoDataFrame:
EPSG:4326

CRS of world cities GeoDataFrame:
EPSG:4326

CRS of NYC borough boundaries GeoDataFrame:
EPSG:2263
```

此代码片段将输出每个GeoDataFrame的CRS信息，使我们能够理解空间数据的投影方式。通过了解CRS，我们可以确保在分析和可视化过程中，不同的空间数据集能够正确对齐。

#### 42. 设置默认坐标参考系统

在手动创建GeoDataFrame时，正确设置坐标参考系统（CRS）至关重要，以确保精确的空间分析和可视化。CRS定义了我们GeoDataFrame中的二维投影地图与地球真实位置之间的关系。

在本节中，我们将演示如何使用GeoPandas为手动创建的GeoDataFrame设置默认CRS。为此，我们创建一个城市GeoDataFrame，其中城市位置由其经纬度坐标描述。如前例所示，这些坐标属于EPSG:4326 CRS。EPSG:4326标准常用于地理坐标系，它基于WGS 84基准面，以经纬度度数表示坐标。以下是一些背景信息：

- **EPSG：** EPSG代表欧洲石油调查组织，它提供了一个广泛使用的标准来定义CRS代码。EPSG代码是特定CRS定义的数字标识符，允许对空间数据进行一致的引用和转换。
- **经纬度：** 经纬度是用于指定地球表面位置的地理坐标。纬度测量赤道以北或以南的距离，而经度测量本初子午线以东或以西的距离。
- **WGS 84：** WGS 84（世界大地测量系统1984）是全球定位系统（GPS）使用的标准大地基准面。它为测量地球表面位置提供了一致的参考框架，是EPSG:4326 CRS的基础。

```python
# Import the necessary library
import geopandas as gpd
from shapely.geometry import Point
```

```python
# Manually create a GeoDataFrame with city locations
data = {
    'city': ['New York', 'Los Angeles', 'Chicago'],
    'geometry': [Point(-74.006, 40.7128),
                 Point(-118.2437, 34.0522),
                 Point(-87.6298, 41.8781)]
}
gdf_cities = gpd.GeoDataFrame(data)

# Check the initial CRS of the GeoDataFrame (should be None)
print("There is no initial CRS of the GeoDataFrame:")
print(gdf_cities.crs, "\n")

# Set the CRS to EPSG:4326 (WGS 84)
gdf_cities.crs = 4326

# Verify that the CRS has been set correctly
print("\nCRS after setting to EPSG:4326:")
print(gdf_cities.crs, "\n")
```

```
There is no initial CRS of the GeoDataFrame:
None

CRS after setting to EPSG:4326:
EPSG:4326
```

此外，我们通过在下一个单元格中直接输出GeoDataFrame来展示其完整信息面板。

```python
gdf_cities.crs
```

```
<Geographic 2D CRS: EPSG:4326>
Name: WGS 84
Axis Info [ellipsoidal]:
- Lat[north]: Geodetic latitude (degree)
- Lon[east]: Geodetic longitude (degree)
Area of Use:
- name: World.
- bounds: (-180.0, -90.0, 180.0, 90.0)
Datum: World Geodetic System 1984 ensemble
- Ellipsoid: WGS 84
- Prime Meridian: Greenwich
```

我们可以从单元格输出中读取详细的CRS信息，如下所示。它描述了EPSG:4326，也称为WGS 84（世界大地测量系统1984），该系统使用大地经纬度指定位置，以度为单位测量，纬度范围从-90°到90°（从南到北），经度范围从-180°到180°（从西到东）。该系统使用WGS 84椭球体对地球形状进行建模，并使用格林尼治子午线作为本初子午线。

#### 43. 重新投影GeoDataFrame

重新投影GeoDataFrame是地理空间分析中的一项基本任务，因为它允许我们将数据转换到不同的坐标参考系统（CRS）。当我们需要对齐使用不同投影的数据集，或者特定分析需要特定CRS时，这种转换是必要的。

在下面的示例中，首先，我们使用GeoPandas的内置数据集加载一个世界国家的样本数据集，该数据集默认使用WGS 84（EPSG:4326）作为CRS，如前所述。然后，我们将GeoDataFrame从其原始CRS重新投影到**EPSG:3857（Web墨卡托投影）**，这是一种在Web地图应用程序（包括Google Maps和OpenStreetMap）中流行的投影。为此，我们将使用GeoPandas的`to_crs`方法。此外，我们还输出Web墨卡托投影的详细信息。

```python
# Import the necessary library
import geopandas as gpd

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Reproject the GeoDataFrame to EPSG:3857 (Web Mercator)
gdf_proj = gdf.to_crs(3857)

# Verify the new CRS of the reprojected GeoDataFrame
print("CRS before reprojecting to EPSG:3857:")
print(gdf.crs, "\n")
print("CRS after reprojecting to EPSG:3857:")
print(gdf_proj.crs, "\n")
```

```
CRS before reprojecting to EPSG:3857:
EPSG:4326

CRS after reprojecting to EPSG:3857:
EPSG:3857
```

```python
gdf_proj.crs
```

```
Out[20]: <Projected CRS: EPSG:3857>
Name: WGS 84 / Pseudo-Mercator
Axis Info [cartesian]:
- X[east]: Easting (metre)
- Y[north]: Northing (metre)
Area of Use:
- name: World between 85.06°S and 85.06°N.
- bounds: (-180.0, -85.06, 180.0, 85.06)
Coordinate Operation:
- name: Popular Visualisation Pseudo-Mercator
- method: Popular Visualisation Pseudo Mercator
Datum: World Geodetic System 1984 ensemble
- Ellipsoid: WGS 84
- Prime Meridian: Greenwich
```

如单元格输出所示，我们成功地将初始GeoDataFrame重新投影到EPSG:3857 CRS，其详细信息如上所述。该描述告诉我们，这种投影系统也称为伪墨卡托投影，它使用笛卡尔坐标系，其中东向（X）和北向（Y）以米为单位测量。该投影适用于全球纬度在南纬85.06°和北纬85.06°之间的区域，经度范围从-180°到180°。

#### 44. 理解全局与局部坐标参考系统

在地理空间分析中，选择合适的坐标参考系统（CRS）至关重要，因为选择全局CRS还是局部CRS会显著影响结果的准确性和相关性。全局CRS，如EPSG:4326（WGS 84），适用于全球数据集和可视化，但可能会在距离和面积计算中引入失真。相反，局部CRS旨在为特定区域提供更精确的测量，使其成为面积计算等任务的理想选择。在本节中，我们将演示全局和局部CRS之间的差异，以及如何相应地重新投影GeoDataFrame。

我们将通过地图可视化和面积计算来说明这些差异，以匈牙利为例。我们将使用全局CRS（EPSG:4326）和特定于匈牙利的局部CRS（EPSG:23700）来可视化匈牙利的全国地图和原始世界地图。这些比较将清楚地显示每种投影如何影响世界不同地区地理要素的表示，以及在使用不合适的CRS时可能出现的明显失真。

在视觉演示之后，我们将转向面积计算，因为准确的面积计算是在选择全局和局部CRS时的一个关键考虑因素。在像EPSG:4326这样的全局CRS中进行面积计算可能非常不准确，这是由于全局投影固有的失真造成的。然而，局部CRS旨在最小化特定区域的这些失真，使其适合精确的面积测量。在我们的示例中，我们将在全局和局部CRS中计算匈牙利的面积，以强调使用合适的CRS对于精确测量。这个练习强调了为地理空间分析选择正确坐标参考系统（CRS）的必要性，以确保结果的完整性和可靠性。让我们看看代码！

```python
# Import the necessary library
import geopandas as gpd
import matplotlib.pyplot as plt  # Import the plotting library

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Define the local CRS for Hungary (EPSG:23700)
crs_hun = 23700
hungary = gdf[gdf.name == 'Hungary']
hungary_hun = hungary.to_crs(crs_hun)
hungary_hun.crs
```

```
<Projected CRS: EPSG:23700>
Name: HD72 / EOV
Axis Info [cartesian]:
- Y[east]: Easting (metre)
- X[north]: Northing (metre)
Area of Use:
- name: Hungary.
- bounds: (16.11, 45.74, 22.9, 48.58)
Coordinate Operation:
- name: Egyseges Orszagos Vetuleti
- method: Hotine Oblique Mercator (variant B)
Datum: Hungarian Datum 1972
- Ellipsoid: GRS 1967
- Prime Meridian: Greenwich
```

```python
# Plot Hungary in global and local CRS
fig, ax = plt.subplots(1, 2, figsize=(15, 5))
hungary.plot(ax=ax[0])
hungary_hun.plot(ax=ax[1])
ax[0].set_title('Hungary in Global CRS (EPSG:4326)')
ax[1].set_title('Hungary in Local CRS (EPSG:23700)')

# Reproject the entire GeoDataFrame to the local CRS
gdf_hun = gdf.to_crs(crs_hun)

# Plot the world in global CRS and Hungary in local CRS
fig, ax = plt.subplots(1, 2, figsize=(15, 5))
gdf.plot(ax=ax[0], cmap = 'tab20')
gdf_hun.plot(ax=ax[1], cmap = 'tab20')
hungary_hun.plot(ax=ax[1], color='red', linewidth=5, edgecolor='red')
ax[0].set_title('World in Global CRS (EPSG:4326)')
ax[1].set_title('World in Local CRS (EPSG:23700) with Hungary Highlighted')
```

```
Text(0.5, 1.0, 'World in Local CRS (EPSG:23700) with Hungary Highlighted')
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_96_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_96_1.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_96_2.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_96_3.png)

```python
# Compute the area of Hungary in global CRS (EPSG:4326)
hungary['area_global'] = hungary.geometry.area
print(f"Area of Hungary in global CRS (EPSG:4326): \n    {hungary['area_global'].values[0]}", "\n")

# Compute the area of Hungary in local CRS (EPSG:23700)
hungary_hun['area_local'] = hungary_hun.geometry.area
print(f"Area of Hungary in local CRS (EPSG:23700): \n    {hungary_hun['area_local'].values[0]}", "\n")
```

Area of Hungary in global CRS (EPSG:4326): 10.980057532556389

Area of Hungary in local CRS (EPSG:23700): 92475472642.47691

前面代码块的结果说明了本地和全局坐标参考系统（CRS）之间的一些相似之处，但也存在显著差异。首先，我们观察到使用匈牙利的本地CRS完全没有改变该国的形状。然而，仔细观察轴标签，会发现从经纬度坐标切换到了国际单位制（SI units），长度以米为单位进行测量。这证明了本地CRS对匈牙利的适用性。

相反，当将匈牙利的本地CRS应用于整个地球时，结果则大相径庭。地图变得扭曲，以匈牙利为中心，其他国家被放置在完全无法识别的位置，这突显了本地匈牙利CRS对于全球数据集的不适用性。

在计算匈牙利面积时，差异变得更加明显。在EPSG:4326中，面积计算是模糊且不准确的，得出的值约为10.98，单位相当随意。这个值与该国官方公布的93,026平方公里面积相去甚远，而后者与使用本地CRS计算出的面积则吻合得很好。

这种差异突显了在全局CRS中进行面积计算的不准确性。相比之下，使用本地CRS提供的面积测量值更接近官方值，这强调了为精确的地理空间分析选择适当CRS的重要性。

#### 45. 其他投影系统

理解和使用不同的地图投影系统对于各种地理空间应用至关重要。每个投影系统都有其独特的属性和用途，使其适用于特定类型的空间分析和可视化。在本节中，我们将探讨以下额外的投影系统，展示如何使用GeoPandas将它们应用于GeoDataFrame，以及如何可视化转换为这些CRS的世界地图：

- **埃克特II投影（Eckert II）：** 一种等面积伪圆柱投影，用于世界地图，以减少面积和形状的变形而闻名。
- **等距圆柱投影（Equirectangular）：** 一种简单的等距圆柱投影，常用于栅格数据集。
- **拉格朗日投影（Lagrange）：** 一种罕见的投影系统，用于天文学和天体制图。
- **拉里夫投影（Larrivee）：** 一种伪圆柱投影，用于专题地图。
- **摩尔威德投影（Mollweide）：** 一种等面积投影，用于全球地图，以形状变形为代价最小化面积变形。通常用于世界或天球地图。
- **自然地球投影（Natural Earth）：** 一种为世界地图设计的伪圆柱投影，平衡了形状和面积变形。

```python
# Import the necessary libraries
import geopandas as gpd
import matplotlib.pyplot as plt

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Define a dictionary of projection systems
# with their corresponding PROJ strings
projection_systems = {
    'Eckert II': '+proj=eck2 +lon_0=0 +x_0=0 +y_0=0 \n                 +datum=WGS84 +units=m +no_defs',
    'Equirectangular': '+proj=eqc +lon_0=0 +lat_ts=0 \n                       +x_0=0 +y_0=0 +a=6378137 +b=6378137 \n                       +units=m +no_defs',
    'Lagrange': '+proj=lagrng',
    'Larrivee': '+proj=larr',
    'Mollweide': '+proj=moll +lon_0=0 +x_0=0 +y_0=0 \n            +datum=WGS84 +units=m +no_defs',
    'Natural Earth': '+proj=eqearth +lon_0=0 +x_0=0 +y_0=0 \n            +datum=WGS84 +units=m +no_defs',
}

# Apply each projection system to the GeoDataFrame and plot the results
for system_name, system_code in projection_systems.items():
    gdf_proj = gdf.to_crs(system_code)
    fig, ax = plt.subplots(1, 1, figsize=(6, 3))
    gdf_proj.plot(ax=ax, linewidth=1.5, alpha=0.3, cmap='tab20')
    ax.set_title(system_name)

plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_98_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_98_1.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_99_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_99_1.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_99_2.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_100_0.png)

通过探索这些（以及更多）额外的投影系统，我们可以为特定的地理空间分析和可视化需求选择最合适的投影，确保空间数据的准确和有意义的表示。

#### 46. 直接转换坐标

虽然我们已经了解了如何将整个GeoDataFrame从一个CRS转换到另一个CRS，但直接在不同坐标参考系统（CRS）之间转换坐标同样是地理空间分析中的一项基本任务。在本节中，我们将演示如何直接使用Python中的`pyproj`库来转换坐标。

为此，我们使用GeoPandas内置的数据集加载常用的世界国家样本数据集。然后，作为示例，我们选择了匈牙利的记录，并计算了其在全局CRS（EPSG:4326）中的质心。在下一步中，我们从质心几何体中提取两个坐标，并使用`pyproj`中的`Transformer`类将坐标从EPSG:4326转换到EPSG:3857，然后再从EPSG:3857转换到EPSG:23700。

```python
import geopandas as gpd  # Import the necessary library
from pyproj import Transformer  # Import the Transformer class from pyproj

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Get the centroid of Hungary
hungary = gdf[gdf.name == 'Hungary']
print("Centroid of Hungary in global CRS (EPSG:4326):")
print(hungary.centroid, "\n")
centroid = hungary.centroid.geometry.iloc[0]
```

#### 47. 获取 EPSG 代码

正如我们在本章中所见，EPSG 代码是不同坐标参考系统（CRS）的唯一标识符，对于精确的地理空间数据管理和转换至关重要。这些代码确保空间数据能够被正确投影和分析。在本节中，我们将探讨如何使用简单的网络爬虫技术获取特定地点的 EPSG 代码。

##### 获取 EPSG 代码的在线资源

- **EPSG.io**：一个全面的坐标参考系统在线数据库。我们可以按位置、名称或 CRS 属性搜索 EPSG 代码。在这里，我们也可以手动浏览 EPSG 代码。
- **MapTiler API**：由 MapTiler 提供的一个 API，允许我们按位置搜索坐标参考系统。我们需要创建一个账户并获取 API 密钥才能使用此服务。

下面我将展示一个如何使用 MapTiler API 获取 EPSG 代码的示例。首先，请确保注册 MapTiler API 并在简单的免费注册后获取我们的密钥。然后，将我们自己的密钥复制粘贴到 `key` 变量中，并运行代码单元的其余部分。此代码将使用 `requests` 库发起 API 调用，并检索 JSON 响应，从中我们可以提取并打印 EPSG 代码信息。

```python
# Import the necessary library
import requests

# Replace with your MapTiler API key
key = '<place your API key here>'
place = 'Hungary'

# Construct the API request URL
url = f'https://api.maptiler.com/coordinates/search/{place}.json?key={key}'

# Make the API request
response = requests.get(url)
data = response.json()

# Print the first two results
print("First result for Hungary:")
print(data['results'][0], "\n")

print("\nSecond result for Hungary:")
print(data['results'][1], "\n")
```

匈牙利的第一个结果：
{'id': {'authority': 'ESRI', 'code': 37257}, 'kind': 'CRS-GEOGCRS', 'name': 'S-42 Hungary', 'exports': None, 'unit': None, 'accuracy': None, 'area': 'Hungary', 'bbox': [16.11, 45.74, 22.9, 48.58], 'deprecated': False, 'default_transformation': None, 'transformations': None}

匈牙利的第二个结果：
{'id': {'authority': 'EPSG', 'code': 23700}, 'kind': 'CRS-PROJCRS', 'name': 'HD72 / EOV', 'exports': None, 'unit': 'metre', 'accuracy': 1.0, 'area': 'Hungary.', 'bbox': [16.11, 45.74, 22.9, 48.58], 'deprecated': False, 'default_transformation': {'authority': 'EPSG', 'code': 1242}, 'transformations': [1242, 1273, 1448, 1449, 1677, 1829, 1830, 1831, 8183]}

```python
# Repeat the process for New York
place = 'New_York'
url = f'https://api.maptiler.com/coordinates/search/{place}.json?key={key}'
response = requests.get(url)
data = response.json()

print("\nFirst result for New York:")
print(data['results'][0], "\n")

print("\nSecond result for New York:")
print(data['results'][1], "\n")
```

纽约的第一个结果：
{'id': {'authority': 'EPSG', 'code': 32118}, 'kind': 'CRS-PROJCRS', 'name': 'NAD83 / New York Long Island', 'exports': None, 'unit': 'metre', 'accuracy': 4.0, 'area': 'United States (USA) – New York – counties of Bronx; Kings; Nassau; New York; Queens; Richmond; Suffolk.', 'bbox': [-74.26, 40.47, -71.8, 41.3], 'deprecated': False, 'default_transformation': {'authority': 'EPSG', 'code': 1188}, 'transformations': [1188, 1251, 1252, 1308, 1474, 1475, 1476, 1477, 1478, 1479, 1480, 1481, 1482, 1483, 1484, 1485, 1486, 1487, 1488, 1489, 1490, 1491, 1492, 1493, 1494, 1495, 1496, 1497, 1498, 1499, 1500, 1501, 1502, 1503, 1515, 1520, 1521, 1522, 1523, 1524, 1525, 1526, 1553, 1554, 1572, 1601, 1696, 1697, 1702, 1704, 1705, 1706, 1707, 1708, 1709, 1710, 1711, 1712, 1713, 1714, 1715, 1716, 1717, 1718, 1719, 1720, 1721, 1722, 1723, 1724, 1725, 1726, 1727, 1728, 1729, 1730, 1731, 1732, 1733, 1734, 1735, 1736, 1737, 1738, 1739, 1740, 1741, 1742, 1743, 1744, 1745, 1746, 1747, 1748, 1749, 1750, 1752, 1843, 1848, 1849, 1950, 8421, 8422, 8550, 8556, 8566, 8660, 8669, 8971, 9110, 9116, 9117, 9118, 9119, 9241, 9243, 9244, 9550, 9795, 9887, 10013, 10014, 10015, 10016, 10017, 10018, 10019, 10020, 15834, 15835, 15836, 15837, 15838, 15839]}

纽约的第二个结果：
{'id': {'authority': 'EPSG', 'code': 6538}, 'kind': 'CRS-PROJCRS', 'name': 'NAD83(2011) / New York Long Island', 'exports': None, 'unit': 'metre', 'accuracy': 2.0, 'area': 'United States (USA) – New York – counties of Bronx; Kings; Nassau; New York; Queens; Richmond; Suffolk.', 'bbox': [-74.26, 40.47, -71.8, 41.3], 'deprecated': False, 'default_transformation': {'authority': 'EPSG', 'code': 9774}, 'transformations': [9774]}

通过使用像 MapTiler 这样的在线资源和 API，我们可以高效地获取各种地点的 EPSG 代码，确保我们的地理空间数据被正确引用和投影。这种能力对于精确的地理空间分析和数据管理至关重要。

### 地图投影总结

在本章中，我们回顾了与地图投影相关的基本概念和技术，这些对于精确的地理空间分析和可视化至关重要。我们首先理解了坐标参考系统（CRS）的重要性，以及如何为不同的 GeoDataFrames 查询它们。

然后，我们探讨了如何为手动创建的 GeoDataFrames 设置默认 CRS，以及如何将数据转换为不同的 CRS 以满足各种分析需求。我们还研究了全球和局部 CRS 之间的差异，以匈牙利为例展示了不同的投影如何影响空间表示和测量。

此外，我们介绍了多种额外的投影系统，并涵盖了使用 `pyproj` 库直接转换坐标，提供了如何在不同 CRS 之间转换以进行精确空间分析的实用示例。最后，我们讨论了获取 EPSG 代码的方法，利用像 MapTiler 这样的在线资源和 API 为不同地点找到合适的 CRS。

通过这些部分，我们掌握了关于地图投影和 CRS 管理的全面知识，确保我们的地理空间数据分析准确且有意义。这些知识对于任何在城市规划、环境科学和地理信息系统（GIS）等领域工作的人来说都至关重要，因为在这些领域中，精确的空间数据处理和不同数据源的合并是必不可少的。

### 空间索引

随着我们在各行各业使用的数据量与日俱增，作为数据专业人士，在日常工作中高效地管理和查询数据变得越来越重要。地理空间数据科学和分析也不例外。空间索引是一种强大的技术，可以增强各种空间操作的性能，即使对于大规模空间数据也能实现快速访问和操作。通过利用空间索引，我们可以以显著降低的计算开销执行复杂的查询和分析。

空间索引涉及创建底层数据结构，以实现对空间对象（如点、线和多边形）的高效查询。这些索引通过组织几何体来提高空间查询的性能，从而减少搜索过程中需要检查的数据量。相反，使用这些索引，我们可以快速搜索和检索地理要素，从而能够更高效地执行空间连接、邻近搜索和其他空间操作。在本章中，我们将探讨各种空间索引方法及其在地理空间分析中的应用。

#### 48. 在GeoPandas中创建简单的空间索引

空间索引是地理空间数据分析中的一项强大技术，它能够实现对空间数据的高效查询和管理。通过创建空间索引，我们可以通过查找邻近要素或执行空间连接来显著加速空间查询。GeoPandas内置了对空间索引的支持，使得增强我们地理空间工作流的性能变得轻而易举。

GeoPandas的`.sindex`是一个内置的空间索引机制。目前，我们理解为`.sindex`属性会为给定GeoDataFrame中存储的所有几何对象创建一个空间索引，从而在执行诸如相交、包含和邻近搜索等空间操作时，能够快速访问这些索引。通过将空间数据组织成结构化的索引，`.sindex`显著提升了空间查询的速度。

如下例所示，我们将演示如何在GeoPandas中创建一个简单的空间索引。我们将使用`sindex`属性为示例数据（一个包含全球国家的GeoDataFrame）生成此空间索引，并打印出结果。

```
# Import the necessary library
import geopandas as gpd

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a spatial index for the GeoDataFrame
sindex = gdf.sindex

# Print the details of the spatial index
print("Type of spatial index:", type(sindex), "\n")
print("Spatial index details:", "\n")
print(sindex.__repr__(), "\n")
```

空间索引类型: <class 'geopandas.sindex.PyGEOSSTRTreeIndex'>

空间索引详情:

<geopandas.sindex.PyGEOSSTRTreeIndex object at 0x115518140>

代码的输出显示了我们创建的空间索引的类型和详细信息。

#### 49. 使用简单空间索引进行高效查询

通过利用空间索引，我们可以显著加速诸如查找相交几何对象和计算空间连接等操作。在本节中，我们将演示如何在GeoPandas中使用简单的空间索引来执行高效查询，并比较使用与不使用空间索引时的性能差异。

在下一个示例中，我们将展示如何将全球地图数据集缩小到专注于欧洲的子集。我们将首先使用`sindex`属性为我们的全球国家GeoDataFrame创建一个空间索引，如上一节所示。接下来，我们使用Shapely的`box`几何函数定义一个包含欧洲大部分地区的边界框。借助空间索引，我们可以使用`intersection`方法快速检索与该边界框相交的可能匹配项。然后，我们通过检查可能匹配项中是否存在精确的几何相交来细化查询，以过滤掉任何误报。

为了突出所获得的效率提升，我们将比较这种基于空间索引的方法与依赖GeoPandas的`overlay`操作的简单、更直接的方法的性能。此比较将说明空间索引在计算时间上带来的显著性能提升。最后，为了更好的可解释性，我们还绘制了整个数据集、叠加部分和查询边界框。

```
# Import the necessary library
import geopandas as gpd
from shapely.geometry import box
import time
import matplotlib.pyplot as plt

# Load a sample dataset of world countries
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a spatial index for the GeoDataFrame
sindex = gdf.sindex

# Define a bounding box for Europe
bbox = box(-10, 34, 40, 72)

# Perform a spatial query using the spatial index
# To identify all spatial indices that falls into the bounding box
t1 = time.time()
possible_matches_index = list(sindex.intersection(bbox.bounds))
possible_matches = gdf.iloc[possible_matches_index]
print(f"Time taken for spatial index query: \n    {time.time() - t1} seconds", "\n")

# Refine the query using exact geometry intersection
precise_matches = possible_matches[possible_matches.intersects(bbox)]

# Print the number of possible and precise matches
print('Number of possible matches: ', len(possible_matches), "\n")
print('Number of precise matches: ', len(precise_matches), "\n")
print(f"Total time taken with spatial index: \n    {time.time() - t1} seconds", "\n")

# Return the subset of the GeoDataFrame which are
# selected by the matching indices
subset_gdf = precise_matches

# Display the subset GeoDataFrame
display(subset_gdf.head())
```

空间索引查询耗时: 0.005357027053833008 秒

可能匹配项数量: 48

精确匹配项数量: 47

使用空间索引的总耗时: 0.008306026458740234 秒

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry |
|---|---|---|---|---|---|---|
| 82 | 43053054.0 | Africa | Algeria | DZA | 171091 | POLYGON ((-8.68440 27.39574, -8.66512 27.58948... |
| 123 | 10716322.0 | Europe | Greece | GRC | 209852 | MULTIPOLYGON (((26.29000 35.29999, 26.16500 35... |
| 125 | 2854191.0 | Europe | Albania | ALB | 15279 | POLYGON ((21.02004 40.84273, 20.99999 40.58000... |
| 171 | 2083459.0 | Europe | North Macedonia | MKD | 12547 | POLYGON ((22.38053 42.32026, 22.88137 41.99930... |
| 174 | 1794248.0 | Europe | Kosovo | -99 | 7926 | POLYGON ((20.59025 41.85541, 20.52295 42.21787... |

```
# Comparison without spatial index by using GeoPandas'
# overlay function to get the overlaying part of Europe's bounding box
# and the full data set
t1 = time.time()
gdf_bbox = gpd.GeoDataFrame([bbox], columns=['geometry'])
gdf_over = gpd.overlay(gdf_bbox, gdf, how='intersection')
print('Number of matches with overlay: ', len(gdf_over), "\n")
print(f"Total time taken without spatial index: \n    {time.time() - t1} seconds", "\n")
```

使用叠加操作的匹配项数量: 47

不使用空间索引的总耗时: 0.042993783950805664 秒

```
# Plotting
fig, ax = plt.subplots(1, 1, figsize=(10, 10))
gdf_bbox.plot(ax=ax, edgecolor='k', color='None')
subset_gdf.plot(ax=ax)
gdf_over.plot(ax=ax, color='r', alpha=0.4)
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_109_0.png)

前面代码单元打印的结果表明，使用空间索引进行空间查询时，性能有显著提升。在我的计算机上，空间索引查询大约耗时0.0033秒来识别48个可能匹配项，而精确相交检查将其细化为47个精确匹配项（落入查询框的国家级数据记录），整个过程在大约0.0061秒内完成。相比之下，不使用空间索引执行相同任务大约耗时0.041秒，同时得到相同的47个匹配结果。虽然在不同硬件上具体数字可能有所不同，但空间索引带来的数量级更快的结果应该保持不变。

#### 50. 使用RTree进行高效空间索引

RTree是一种强大的数据结构，主要用于空间索引。RTree索引对于处理空间数据特别有用，因为它们能够快速搜索空间对象（如点、线和多边形），并对其执行空间操作，例如在多边形中查找点。在本节中，我们将演示如何使用RTree创建空间索引、将几何对象插入索引以及执行空间查询。

仔细观察，我们需要指出RTree是一种分层空间索引结构，它将数据组织在边界矩形的树中，从而实现对空间对象的高效查询。随着数据的插入或删除，它会动态调整，优化搜索操作。RTree是在各种地理空间分析任务中管理和查询空间数据的有效工具。要在下一个示例中使用RTree，我们依赖于RTree Python包。

在下面的示例中，我们将展示如何使用RTree将平面上的一组点过滤到落入给定边界框内的点子集。我们将首先使用`index.Index()`构造函数创建一个RTree索引。接下来，我们将几个`Point`几何对象插入索引。每个点将被分配一个唯一的标识符（索引），其边界框将用于插入。然后，我们将定义一个边界使用Shapely库的`box`函数创建一个查询框，该框将用于查询R树索引。然后，我们将使用`intersection`方法查询索引，该方法返回与查询边界框相交的点的索引列表。结果将被打印出来，以显示位于查询边界框内的点。

最后，我们使用Matplotlib可视化位于二维平面上的所有点，并辅以查询框和详细的色彩编码。

```python
# Import the R-tree index module
from rtree import index
from shapely.geometry import Point, box

# Create an R-tree index
idx = index.Index()

# Insert some points into the index
points = [
    Point(1, 1),    Point(2, 2),    Point(3, 3),    Point(4, 4.1),
    Point(1.5, 5),  Point(1.5, 1.5), Point(2.0, 2.5), Point(4.5, 3.5),
    Point(4.5, 4.9), Point(5.0, 5.5), Point(1, 2),    Point(2, 3),
    Point(3, 4.2), Point(4.1, 5), Point(5.5, 6)
]

for i, point in enumerate(points):
    idx.insert(i, point.bounds)

# Create a bounding box to query
query_box = box(1.2, 1.3, 2.75, 2.85)

# Query the index
result = list(idx.intersection(query_box.bounds))

# Output the results
print("Points within the query box:")
for i in result:
    print(points[i])
```

Points within the query box:
POINT (2 2)
POINT (1.5 1.5)
POINT (2 2.5)

```python
# Import matplotlib for plotting
import matplotlib.pyplot as plt

# Visualization
fig, ax = plt.subplots()
x, y = zip(*[(point.x, point.y) for point in points])
ax.plot(x, y, 'bo', label='Points')  # Plot the points

# Plot the query bounding box
x, y = query_box.exterior.xy
ax.plot(x, y, 'r-', label='Query Box')
```

```python
# Highlight the points within the query bounding box
for idx, i in enumerate(result):
    if idx == 0:
        ax.plot(points[i].x, points[i].y, 'go',
                label='Points in Query Box')
    else:
        ax.plot(points[i].x, points[i].y, 'go')

# Add labels and legend
ax.set_xlabel('X coordinate')
ax.set_ylabel('Y coordinate')
ax.set_title('RTree Spatial Query Visualization')
ax.legend(loc='upper left')

# Show plot
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_111_0.png)

输出将列出初始点集中落在定义的查询边界框内的点，如前面的可视化图所示。

#### 51. 从零开始创建方形网格

创建方形网格是一项简单的地理空间任务，可用于各种空间分析应用，从可视化到通过提供更可控的空间索引来支持高效的空间查询。每个手动创建的网格单元都可以作为一个索引。因此，在本节中，我们将学习如何从零开始创建方形网格。

我们将从一个种子几何体开始，在本例中，是从内置全球地图数据集中提取的德国行政边界。然后，我们将定义并实现一个名为`create_grid`的函数，该函数从给定的输入多边形生成网格多边形。具体来说，该函数接受输入多边形边界框的最小和最大x、y坐标，以及我们希望沿x轴和y轴生成的单元格数量。使用此函数在德国上创建一个10x10的网格后，我们将使用Matplotlib在同一图形上可视化网格和输入的行政区域多边形。

```python
# Import GeoPandas for geospatial data handling
import geopandas as gpd
from shapely.geometry import box
import matplotlib.pyplot as plt

# Step 1: Create the grid polygons
def create_grid(minx, miny, maxx, maxy, num_cells_x, num_cells_y):
    grid_polygons = []
    cell_width = (maxx - minx) / num_cells_x
    cell_height = (maxy - miny) / num_cells_y

    for i in range(num_cells_x):
        for j in range(num_cells_y):
            x = minx + i * cell_width
            y = miny + j * cell_height
            grid_polygons.append(box(x, y, x + cell_width, y + cell_height))

    return grid_polygons

# Extract the bounding box of Germany from the GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
gdf_example = gdf[gdf.name == 'Germany']
bounds = gdf_example.bounds

minx = bounds.minx.values[0]
miny = bounds.miny.values[0]
maxx = bounds.maxx.values[0]
maxy = bounds.maxy.values[0]

# Create a 10x10 grid within the bounding box of Germany
grid_polygons = create_grid(minx, miny, maxx, maxy, 10, 10)
gdf_grid = gpd.GeoDataFrame(grid_polygons, columns=['geometry'])

gdf_grid.head(5)
```

| | geometry |
|---|---|
| 0 | POLYGON ((6.89149 47.30249, 6.89149 48.07055, ... |
| 1 | POLYGON ((6.89149 48.07055, 6.89149 48.83861, ... |
| 2 | POLYGON ((6.89149 48.83861, 6.89149 49.60667, ... |
| 3 | POLYGON ((6.89149 49.60667, 6.89149 50.37473, ... |
| 4 | POLYGON ((6.89149 50.37473, 6.89149 51.14280, ... |

```python
# Visualize the grid overlaid on the map of Germany
f, ax = plt.subplots(1, 1, figsize=(8, 8))
gdf_example.plot(ax=ax, color='none', edgecolor='k', linewidth=3)
gdf_grid.plot(ax=ax, edgecolor='w', alpha=0.5)
ax.axis('off')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_113_0.png)

此示例展示了如何在指定区域（本例中为德国）上创建方形网格。网格通过将德国的边界框划分为等大小的单元格来创建，每个单元格表示为一个多边形。可视化图显示了网格和德国地图。此网格可用于各种空间分析，例如聚合每个单元格内的数据点或与其他数据集执行空间连接。

#### 52. 可视化R树索引

继我们之前创建方形网格的示例之后，我们可以将此网格用于更高级的空间操作，例如引入R树索引并可视化边界框与输入多边形之间的重叠。

为了创建网格，我们将使用上一节中定义的`create_grid`函数，该函数在边界框内生成网格多边形，例如给定输入多边形的边界框。在本例中，我们将再次使用从全球地图数据集中提取的德国行政边界。接下来，我们使用`create_grid`函数创建一个覆盖德国边界框的10x10网格。

然后，我们将网格多边形插入R树索引，并创建一个带索引的GeoDataFrame来存储这些多边形及其索引。之后，我们查询R树索引以找到哪些网格单元与德国的几何体相交。我们细化结果以获得精确匹配并标记相交的单元格。最后，我们使用Matplotlib可视化叠加在德国地图上的网格，并突出显示相交的单元格。

```python
# Import all used libraries
import geopandas as gpd
from shapely.geometry import box
from rtree import index
import matplotlib.pyplot as plt

# Extract the bounding box of Germany from the GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
gdf_example = gdf[gdf.name == 'Germany']
bounds = gdf_example.bounds

minx = bounds.minx.values[0]
miny = bounds.miny.values[0]
maxx = bounds.maxx.values[0]
maxy = bounds.maxy.values[0]

# Create a 10x10 grid within the bounding box of Germany
grid_polygons = create_grid(minx, miny, maxx, maxy, 10, 10)
grid_polygons[0]
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_114_0.png)

```python
# Insert the grid polygons into an R-tree and create an indexed GDF
idx = index.Index()
grid_data = []
for i, poly in enumerate(grid_polygons):
    idx.insert(i, poly.bounds)
    grid_data.append({'geometry': poly, 'index': i})

gdf_grid = gpd.GeoDataFrame(grid_data, columns=['geometry', 'index'])

# Find which grid cells intersect with gdf_example
intersecting_indices = []
for poly in gdf_example.geometry:
    possible_matches_index = list(idx.intersection(poly.bounds))
    possible_matches = gdf_grid.iloc[possible_matches_index]
    precise_matches = possible_matches[possible_matches.intersects(poly)]
    intersecting_indices.extend(precise_matches['index'].tolist())

# Remove duplicates
intersecting_indices = list(set(intersecting_indices))

# Add a column to indicate if the grid cell intersects with gdf_example
gdf_grid['intersects'] = gdf_grid['index'].apply(
    lambda x: x in intersecting_indices)
gdf_grid.head(5)
```

| | geometry | index | intersects |
|---|---|---|---|
| 0 | POLYGON ((6.89149 47.30249, 6.89149 48.07055, ... | 0 | False |
| 1 | POLYGON ((6.89149 48.07055, 6.89149 48.83861, ... | 1 | False |
| 2 | POLYGON ((6.89149 48.83861, 6.89149 49.60667, ... | 2 | True |
| 3 | POLYGON ((6.89149 49.60667, 6.89149 50.37473, ... | 3 | True |
| 4 | POLYGON ((6.89149 50.37473, 6.89149 51.14280, ... | 4 | True |

```python
# Visualize the grid polygons
f, ax = plt.subplots(1, 1, figsize=(8, 8))

# Plot the example GeoDataFrame
gdf_example.plot(ax=ax, color='none', edgecolor='k', linewidth=3)

# Plot the grid with intersecting cells highlighted
gdf_grid.plot(column='intersects', ax=ax, edgecolor='w', alpha=0.5)
ax.axis('off')
plt.show()
```

此示例通过创建网格、对网格单元进行索引以及查询索引以查找边界框与国家多边形之间的相交单元，展示了 RTree 索引的实际应用。

#### 53. 使用 RTree 识别包围网格单元

这里，我们深入探讨空间索引的内部机制，并演示如何使用 RTree 索引为给定点识别最近的包围网格单元。这种方法在各种空间分析任务中非常有用，例如我们需要找到包含或最接近特定点的网格单元。该过程包括定义一个感兴趣点、使用 RTree 查找最近的网格单元，以及可视化该点及其最近的网格单元。

要执行此任务，我们首先进行准备工作，例如加载全球国家地图并将目标数据集筛选为德国。我们还重用 `create_grid` 函数，并从德国的边界框创建一个方形网格。然后，我们使用 Shapely 的 `Point` 类定义一个从德国手动选取的随机点。

接下来，我们添加 RTree 索引。然后，我们使用 RTree 索引（`idx`）的 `nearest` 方法来查找给定点最近的网格单元。`nearest` 方法返回最近几何体的索引，在本例中即为包围网格单元。识别出最近的网格单元后，我们使用 Matplotlib 在地图上可视化该点和网格，并用红色突出显示最近的单元格。

```python
# Import all the necessary libraries
import geopandas as gpd
from shapely.geometry import Point, box
from rtree import index
import matplotlib.pyplot as plt

# Extract the bounding box of Germany from the GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
gdf_example = gdf[gdf.name == 'Germany']
bounds = gdf_example.bounds

minx = bounds.minx.values[0]
miny = bounds.miny.values[0]
maxx = bounds.maxx.values[0]
maxy = bounds.maxy.values[0]

# Create a 10x10 grid within the bounding box of Germany
grid_polygons = create_grid(minx, miny, maxx, maxy, 10, 10)
```

```python
# Define the point of interest
point = Point(13.01969, 52.05703)
print(point, "\n")
point

POINT (13.01969 52.05703)
```

```python
# Insert the grid polygons into an R-tree and create a GeoDataFrame
idx = index.Index()
grid_data = []
for i, poly in enumerate(grid_polygons):
    idx.insert(i, poly.bounds)
    grid_data.append({'geometry': poly, 'index': i})

gdf_grid = gpd.GeoDataFrame(grid_data, columns=['geometry', 'index'])

# Find the nearest grid cell to the point of interest
nearest = list(idx.nearest(point.bounds, 1))[0]
nearest

76
```

```python
# Visualize the point and the nearest grid cell
f, ax = plt.subplots(1, 1, figsize=(8, 8))

# Plot the point of interest
gpd.GeoDataFrame([point], columns=['geometry']).plot(ax=ax)

# Plot the grid
gdf_grid.plot(ax=ax, edgecolor='w', alpha=0.5)

# Highlight the nearest grid cell
gdf_grid[gdf_grid.index == nearest].plot(color='red',
                                        ax=ax,
                                        edgecolor='w',
                                        alpha=0.5)

ax.axis('off')
plt.show()
```

此示例演示了如何使用 RTree 索引查找包围特定点的网格单元（或任何其他几何体）。

#### 54. H3 索引简介

H3 是由 Uber 开发的空间索引系统，旨在将世界高效地划分为离散大小的六边形网格。与传统的方形网格不同，六边形网格由于其对称性，具有减少变形和更均匀距离度量的优势。H3 允许分层索引，这意味着不同分辨率的单元格相互嵌套，为可扩展的空间分析提供了解决方案。

H3 系统根据分辨率级别提供各种单元格大小，其中分辨率 0 最大（边长 1281 公里），覆盖地球的大部分区域；更高的分辨率则提供更详细的数据视图，六边形尺寸逐渐减小，直至分辨率 15（约 0.55 米）。例如，详细的城市分析项目通常使用 8-11 的分辨率。这种多功能性使 H3 成为当今最流行和广泛使用的空间索引系统之一。

在下面的示例中，我们将定义一组加利福尼亚州旧金山的坐标。然后，使用 `h3.geo_to_h3` 函数，我们在指定分辨率（本例中为分辨率 9）下查询这些坐标的 H3 索引。我们还将提取 H3 单元格的边界，并利用 `h3.k_ring` 函数查找指定距离（k-ring）内的相邻 H3 单元格。

```python
# Importing the H3 library
import h3

# Define some coordinates for San Francisco, CA
latitude, longitude = 37.7749, -122.4194

# Get the H3 index at a given resolution (e.g., resolution 9)
resolution = 9
h3_index = h3.geo_to_h3(latitude, longitude, resolution)
print("H3 Index:", h3_index, "\n")

# Get the boundary of the H3 cell
h3_boundary = h3.h3_to_geo_boundary(h3_index)
print("\nH3 Cell Boundary:")
for lat, lon in h3_boundary:
    print(lat, lon)

# Get the neighboring H3 cells within a distance of 1 k-ring
neighbors = h3.k_ring(h3_index, 1)
print("\nNeighboring H3 Cells:")
for neighbor in neighbors:
    print(neighbor)
```

H3 Index: 89283082803ffff

H3 Cell Boundary:
37.7720104773324 -122.41701147197291
37.773693172998044 -122.4159401398489
37.775197782893386 -122.41719971841657
37.77501967379261 -122.41953062807339
37.77333697800609 -122.42060189084881
37.77183239144092 -122.41934231331864

Neighboring H3 Cells:
8928308280fffff
8928308281bffff
89283082803ffff
89283082807ffff
89283082817ffff
89283082813ffff
8928308280bffff

此示例说明了 H3 在获取给定位置的包围六边形、其边界坐标和相邻单元格方面的基本用法。

#### 55. 可视化 H3 网格

一旦我们学会了如何获取上一节所示的 H3 索引，我们就可以将它们放置在地图上。可视化 H3 网格对于地理空间分析非常有用，因为它允许我们看到六边形单元格如何叠加在地理区域上。这对于理解空间模式和执行详细的空间分析尤其有益。在本节中，我们将演示如何通过将行政边界多边形分割成六边形单元格并在地图上绘制这些单元格来可视化 H3 网格。

我们将首先定义一个函数 `split_poly_to_hexagons`，该函数将多边形（例如城市的行政边界）转换为六边形网格。该函数提取边界多边形的坐标并将其转换为 GeoJSON 格式。然后，它使用 `h3.polyfill` 方法在给定分辨率下生成覆盖该多边形的六边形多边形，然后使用输入数据的 CRS 将它们打包成 GeoDataFrame。

然后，我们从内置的全球地图数据中提取德国的行政边界，使用 `split_poly_to_hexagons` 函数在分辨率 4 下创建一个六边形网格，并使用 Matplotlib 可视化叠加在德国地图上的网格。

```python
# Import all necessary libraries
import geopandas as gpd
from shapely.geometry import Polygon
import matplotlib.pyplot as plt
import h3

# Function to split an administrative boundary into a hexagon grid
def split_poly_to_hexagons(admin_gdf, resolution, crs):

    coords = list(admin_gdf.geometry.to_list()[0].exterior.coords)
    admin_geojson = {"type": "Polygon",  "coordinates": [coords]}
    hexagons = h3.polyfill(admin_geojson,
                           resolution,
                           geo_json_conformant=True)

    hexagon_geometries = {hex_id: Polygon(h3.h3_to_geo_boundary(hex_id,
                           geo_json=True)) for hex_id in hexagons}
    gdf_hexagon_geometries = gpd.GeoDataFrame(hexagon_geometries.items(),
                           columns=['hex_id', 'geometry'])
    gdf_hexagon_geometries.crs = crs

    return gdf_hexagon_geometries
```

```python
# Extract the administrative boundary of Germany from the GeoDataFrame
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
gdf_example = gdf[gdf.name == 'Germany']

# Define the H3 resolution
resolution = 4

# Create a hexagonal grid within the boundary of Germany
gdf_hexagons = split_poly_to_hexagons(gdf_example,
                                      resolution,
                                      gdf_example.crs)

# Visualize the hexagonal grid
f, ax = plt.subplots(1, 1, figsize=(10, 5))

# Plot the boundary of Germany
gdf_example.plot(ax=ax, color='none', edgecolor='k', linewidth=3)

# Plot the hexagonal grid
gdf_hexagons.plot(ax=ax, edgecolor='w', alpha=0.5)
ax.axis('off')
plt.show()
```

在本示例中，我们回顾了如何从给定的输入多边形创建 H3 六边形网格，以及如何使用 Matplotlib 将其与初始输入多边形一起可视化。

### 空间索引总结

在本章中，我们回顾了与空间索引相关的基本概念和技术，这些是处理大规模地理空间数据的强大工具。我们首先使用 GeoPandas 内置的空间索引方法创建了一个简单的空间索引，展示了这种基本索引技术如何通过快速定位地理要素（而无需扫描整个数据集）来显著提升查询性能。接着，我们进一步探索了 RTree，这是一种将数据组织成边界矩形树的层次化空间索引结构。我们深入研究了方形和六边形网格，了解了 Uber 的 H3 索引，并创建了多种可视化效果，以帮助更深入地理解我们概述的空间索引概念。

### 地理编码

地理编码是空间技术和地理空间分析中广泛使用的概念，涉及将地址转换为地理坐标，反之亦然。这种能力对于从制图和空间分析到基于位置的服务和数据验证等广泛的应用至关重要。虽然有许多专有的地理编码服务可用，但在本章中，我们将重点介绍使用 GeoPy 库的免费解决方案，该库与基于 OpenStreetMap 数据的 Nominatim 地理编码器进行交互。

我们将首先演示如何对单个地址进行地理编码以及如何进行批量地理编码。然后，我们将探索反向地理编码，即将地理坐标转换回人类可读的地址。接着，我们将这些地理编码技术与 Pandas 和 GeoPandas 的数据操作框架联系起来。在本章结束时，我们将全面理解并实践 Python 中的地理编码。

#### 56. 使用 GeoPy 对单个地址进行地理编码

地理编码是将地址转换为地理坐标的过程，这些坐标随后可用于在地图上放置标记、执行空间分析，或仅以经纬度形式理解位置。GeoPy 是一个流行的 Python 库，通过提供一致的接口简化了地理编码过程。我们将在下面进一步探讨它。

在这里，我们将演示如何使用 GeoPy 对单个地址进行地理编码。我们将使用 GeoPy 中的 `Nominatim` 地理编码器类（基于 OpenStreetMap 数据）将示例地址转换为地理坐标。首先，我们需要创建一个带有用户代理的 geolocator 对象。用户代理是向地理编码服务标识我们应用程序的必需参数。然后，我们使用 geolocator 对象的 `geocode` 方法将示例地址转换为地理坐标。该方法返回一个包含各种信息的位置对象，我们将在代码单元格的输出中打印其中一些信息。

```python
# Import the Nominatim geocoder from GeoPy
from geopy.geocoders import Nominatim

# Create a geolocator object with a user agent
geolocator = Nominatim(user_agent="geoapi")

# Geocode an address in New York City
location_nyc = geolocator.geocode("Flatiron Building, \n                                 175, 5th Avenue, Manhattan, New York City")
print("New York City Address:")

# Print the full address
print(location_nyc.address)

# Print the latitude and longitude
print((location_nyc.latitude, location_nyc.longitude))
```

New York City Address:
Flatiron Building, 175, 5th Avenue, Manhattan Community Board 5, Manhattan, New York County, City of New York, New York, 10010, United States
(40.741059199999995, -73.98964162240998)

```python
# Geocode an address in Budapest
location_budapest = geolocator.geocode("Budapest, Vadasz utca 35b")
print("\nBudapest Address:")

# Print the full address
print(location_budapest.address)

# Print the latitude and longitude
print((location_budapest.latitude, location_budapest.longitude))
```

Budapest Address:
35b, Vadasz utca, Lipótváros, V. kerület, Budapest, Közép-Magyarország, 1054, Magyarország
(47.5068163, 19.0535141)

单元格输出显示了纽约市（Flatiron Building, 175, 5th Avenue, Manhattan, New York City）和布达佩斯（Budapest, Vadasz utca 35b）两个示例的精确地址名称及其经纬度坐标对。

#### 57. 反向地理编码坐标

反向地理编码是将地理坐标转换为人类可读地址的过程。这对于理解地图上给定点的位置详情特别有用，使得应用程序能够显示用户点击地图时的位置信息和人类可读地址、验证地理空间数据，或用地址信息丰富数据集。GeoPy 提供了用于反向地理编码的直接接口，使得将坐标转换为地址变得容易。

在本节中，我们将演示如何使用 GeoPy 对坐标进行反向地理编码。我们将再次使用 `Nominatim` 地理编码器，并反向解析我们在上一节中地理编码的两个示例坐标的精确地址，一个在纽约市，另一个在布达佩斯。

```python
# Import the Nominatim geocoder from GeoPy
from geopy.geocoders import Nominatim

# Create a geolocator object with a user agent
geolocator = Nominatim(user_agent="geoapi")

# Reverse geocode coordinates in New York City
location_nyc = geolocator.reverse("40.741059199999995, -73.98964162240998")
print("Address for NYC Coordinates:")
print(location_nyc.address)  # Print the full address

# Reverse geocode coordinates in Budapest
location_budapest = geolocator.reverse("47.5068163, 19.0535141")
print("\nAddress for Budapest Coordinates:")
print(location_budapest.address)  # Print the full address
```

Address for NYC Coordinates:
Flatiron District, 5th Avenue, Manhattan Community Board 5, Manhattan, New York County, City of New York, New York, 10010, United States

Address for Budapest Coordinates:
35b, Vadász utca, Lipótváros, V. kerület, Budapest, Közép-Magyarország, 1054, Magyarország

将这些地址与上一节进行比较，我们可以确认反向地理编码确实成功了。

#### 58. 批量地理编码多个地址

在许多地理空间应用中，高效地对多个地址进行地理编码至关重要，例如处理和准备大型数据集、创建地图或执行空间分析。批量地理编码允许我们在单个过程中将地址列表转换为地理坐标，而不是单独对每个地址进行地理编码。GeoPy 通过提供无缝处理速率限制和批量处理的工具来支持这一点。

在本节中，我们将演示如何使用 GeoPy 对存储在 Python 列表中的多个地址进行批量地理编码。我们将再次使用基于免费 OpenStreetMap 数据的 `Nominatim` 地理编码器，并使用 `RateLimiter` 类来管理请求速率，确保我们不超过地理编码服务的使用限制。

```python
# Import the Nominatim and the RateLimiter from GeoPy
from geopy.geocoders import Nominatim
from geopy.extra.rate_limiter import RateLimiter

# Create a geolocator object with a user agent
geolocator = Nominatim(user_agent="geoapi")

# List of addresses to be geocoded
addresses = ["Flatiron Building, 175, 5th Avenue, Manhattan, New York City",
            "Budapest, Vadasz utca 35b"]

# Create a RateLimiter to manage the rate of requests
geocode = RateLimiter(geolocator.geocode, min_delay_seconds=1)

# Geocode each address in the list
locations = [geocode(address) for address in addresses]

# Print the geocoded locations
for loc in locations:
    print(loc.address, (loc.latitude, loc.longitude))
```

Flatiron Building, 175, 5th Avenue, Manhattan Community Board 5, Manhattan, New York County, City of New York, New York, 10010, United States (40.741059199999995, -73.98964162240998)
35b, Vádász utca, Lipótváros, V. kerület, Budapest, Közép-Magyarország, 1054, Magyarország (47.5068163, 19.0535141)

正如单元格输出所示，我们对每个地址进行了地理编码，并在 for 循环中输出了存储的位置名称和坐标。

#### 59. 处理缺失的地理编码

在处理大型真实世界数据时，经常会遇到至少几个由于各种原因（如不准确、拼写错误或地址不在地理编码服务数据库中）而无法进行地理编码的地址。在不破坏批量地理编码算法的情况下处理这些缺失的地理编码至关重要，以确保我们的地理空间流程在遇到此类数据质量问题时保持完整。

在本节中，我们将演示如何使用 GeoPy 处理缺失的地理编码。我们将对一个地址列表进行地理编码，其中一些地址可能不会返回有效坐标。我们将检查每个地址是否成功进行了地理编码，并通过提供适当的消息来处理地理编码失败的情况。

```python
# Import the Nominatim and the RateLimiter from GeoPy
from geopy.geocoders import Nominatim
from geopy.extra.rate_limiter import RateLimiter

# Create a geolocator object with a user agent
geolocator = Nominatim(user_agent="geoapi")

# List of addresses, including an unknown place
addresses = ["185 5th Avenue NYC", "175 5th Avenue NYC", "UnknownPlace"]

# Create a RateLimiter to manage the rate of requests
geocode = RateLimiter(geolocator.geocode, min_delay_seconds=1)

# Geocode each address in the list
locations = [geocode(address) for address in addresses]
```

# 打印地理编码位置，处理缺失的地理编码
for idx, loc in enumerate(locations):
    if loc:
        # 如果找到，则打印完整地址
        print(addresses[idx] + ": 已找到 - " , loc.address)
    else:
        # 如果地址无法进行地理编码，则打印地址和消息
        print(addresses[idx]  + ": 未找到")
    print()

185 5th Avenue NYC: 已找到 - 5th Ave. Market, 185, 5th Avenue, Brooklyn, Kings County, City of New York, New York, 11217, United States

175 5th Avenue NYC: 已找到 - Flatiron Building, 175, 5th Avenue, Manhattan Community Board 5, Manhattan, New York County, City of New York, New York, 10010, United States

UnknownPlace: 未找到

循环结果显示，我们成功对两个已知地址进行了地理编码，然而，我们称为 UnknownPlace 的第三个地点确实无法进行地理编码。

#### 60. 从地理编码到 GeoDataFrame

在地理空间分析中，我们经常需要将一批地址转换为 GeoDataFrame，以确保与现有数据表的兼容性。因此，我们现在学习如何将批量地理编码过程的结果快速转换为 GeoDataFrame。

我们将使用 GeoPy 对地址列表进行地理编码，提取经纬度，然后通过使用 Shapely 创建点几何对象，将这些结果打包成 GeoDataFrame。

```
# 导入所有必要的库
from geopy.geocoders import Nominatim
from geopy.extra.rate_limiter import RateLimiter
from shapely.geometry import Point
import geopandas as gpd

# 创建一个带有用户代理的地理定位器对象
geolocator = Nominatim(user_agent="geoapi")

# 要进行地理编码的地址列表
addresses = ["175 5th Avenue NYC", "Budapest, Vadasz utca 15"]

# 创建一个 RateLimiter 来管理请求速率
geocode = RateLimiter(geolocator.geocode, min_delay_seconds=1)

# 对列表中的每个地址进行地理编码并存储结果
geo_data = []
locations = [geocode(address) for address in addresses]
```

```
for loc in locations:
    if loc:
        geo_data.append({'address': loc.address,
                         'geometry': Point(loc.longitude, loc.latitude)})

# 将地理编码结果转换为 GeoDataFrame
gdf_geo = gpd.GeoDataFrame(geo_data, columns=['address', 'geometry'])

# 显示 GeoDataFrame
gdf_geo
```

| | address | geometry |
|---|---|---|
| 0 | Flatiron Building, 175, 5th Avenue, Manhattan ... | POINT (-73.98964 40.74106) |
| 1 | 15, Váci utca, Lipótváros, V. kerület, Budap... | POINT (19.05402 47.50427) |

将地理编码结果打包成 GeoDataFrame，使我们能够存储和使用地理编码后的地址及其坐标，并为后续执行各种空间操作、在地图上可视化数据以及与其他地理空间数据集集成做好准备。

#### 61. 在 DataFrame 中进行地理编码

在 Pandas DataFrame 中对地址进行地理编码，使我们能够将地理坐标与现有的表格数据无缝集成。此过程涉及对 DataFrame 中的每一行应用地理编码函数，以获取每个地址的经纬度。通过这样做，我们可以用地理空间信息丰富我们的数据集，而无需手动操作数据。

在本节中，我们将定义一个对地址进行地理编码的函数（`geocode_address`），然后将此函数应用于 DataFrame 中的一列，创建新的经纬度列。最后，我们显示结果 DataFrame。通过整合前面展示的创建 GeoDataFrame 的方法，我们也可以快速将这个 Pandas DataFrame 转换为 GeoDataFrame 以进行进一步分析。

```
##### 必要的导入
import pandas as pd
from geopy.geocoders import Nominatim

# 创建一个带有用户代理的地理定位器对象
geolocator = Nominatim(user_agent="geoapi")

# 包含城市名称的示例 DataFrame
gdf_cities = pd.DataFrame({
    'name': ['New York', 'Budapest', 'Paris', 'London', 'Berlin']
})

# 对地址进行地理编码的函数
def geocode_address(address):
    location = geolocator.geocode(address)
```

```
return pd.Series({'Latitude': location.latitude,
                  'Longitude': location.longitude}) \
        if location else pd.Series({'Latitude': \
                                    None, 'Longitude': None})

# 将地理编码函数应用于 'name' 列，以创建 'Latitude' 和 'Longitude' 列
gdf_cities[['Latitude', 'Longitude']] = \
    gdf_cities['name'].apply(geocode_address)

# 显示更新后的 DataFrame
gdf_cities
```

| | name | Latitude | Longitude |
|---|---|---|---|
| 0 | New York | 40.712728 | -74.006015 |
| 1 | Budapest | 47.481390 | 19.146094 |
| 2 | Paris | 48.853495 | 2.348391 |
| 3 | London | 51.507446 | -0.127765 |
| 4 | Berlin | 52.510864 | 13.398942 |

### 地理编码总结

在本章中，我们探讨了地理编码技术的各个方面，包括将地址转换为坐标、使用 GeoPy 库，以及利用基于 OpenStreetMap 数据的免费 Nominatim 地理编码器。我们首先演示了如何对单个地址进行地理编码，将其转换为地理坐标。接着，我们对坐标进行反向地理编码以获取人类可读的地址，展示了地理编码的双向能力。

然后，我们讨论了批量地理编码，这对于高效处理多个地址至关重要，并演示了如何处理缺失的地理编码以确保稳健的数据处理。此外，我们将地理编码结果转换为 GeoDataFrame，以便使用 GeoPandas 进行高级地理空间分析。最后，我们展示了如何在 Pandas DataFrame 中集成地理编码，用地理坐标丰富现有的表格数据。

# Python 中的栅格数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_130_0.png)

之前，我们回顾了地理空间分析中使用的两种主要数据格式：矢量数据和栅格数据。虽然我们到目前为止一直在广泛研究矢量数据，但现在是时候了解栅格数据了。

栅格数据是地理空间分析的核心组成部分，由像素网格组成，每个像素包含一个或多个数据点或波段，代表人口密度、土地覆盖或海拔等信息。在多波段数据的情况下，像素中的每个波段可以存储不同类型的数据，例如遥感中不同波长的光谱信息。这种类型的数据通常以 PNG 或 GeoTIFF 等文件格式存储，并且可以有多种分辨率，每种分辨率提供不同的细节级别和数据图层类型。高效地处理和处理栅格数据对于遥感、环境建模等领域的应用至关重要。

在本章中，我们将探索 Python 中处理大型栅格数据集的技术和工具。我们将首先演示如何读写栅格数据，然后介绍裁剪栅格以聚焦特定区域的方法。我们回顾地图投影的主题，并探索一些可视化技术。我们还将学习更高级的分析操作，例如计算分区统计、将栅格网格转换为矢量数据以及对大型栅格文件进行降采样。

# 全球人口栅格数据

在整个笔记本中，我们将依赖 [GHSL - 全球人类住区层](https://ghsl.jrc.ec.europa.eu/) 栅格数据库的各种版本，该数据库包含以栅格数据格式存储的全球人口估计值。

该数据集可免费获取，由欧盟哥白尼团队在联合研究中心创建。根据他们的网站，创建此数据集的目的是创建新的全球空间信息和公开可用的知识，描述地球上的人类存在。此数据集在完全开放和免费的数据许可政策下运行。我们可以在此处进一步研究详细的技术文档 [here](https://ghsl.jrc.ec.europa.eu/download.php)。

对于以下探索性部分，我们可以从他们的网站下载任何我们希望的栅格文件，在那里我们可以从多种时间纪元、两种坐标系和几种空间分辨率中选择 GHSL 数据集的预处理转换版本。例如，从 GHS-POP 产品中，我们可以选择 2030 年（未来预测）的纪元，分辨率为 100 米，坐标系为 Mollweide。

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_131_0.png)

#### 62. 读取栅格数据

栅格数据是地理空间数据的一种基本类型，用于各种应用，包括遥感和环境建模。在本节中，我们将学习如何使用 Python 读取栅格数据。作为示例，我们将使用 2030 年的全球人类住层 (GHSL) 数据，使用 WGS84 坐标参考系 (CRS)，分辨率为 30 弧秒，存储为 GeoTIFF 格式。我们注意到，分辨率定义为大小为 30 弧秒的网格单元，这指的是 WGS84 (EPSG:4326) 坐标系以经度和纬度角度存储位置信息。

在下面的示例中，首先，我们导入 [rasterio](https://rasterio.readthedocs.io/) 库，这是 Python 中处理栅格数据最常用的包。然后，我们定义栅格文件的路径基于下载文件的名称和位置。我们使用 `rasterio.open()` 打开此文件，并使用 `read()` 方法读取数据。在这里，我们可以指定要读取的波段——对于人口数据而言，这不是可选的，因为我们只有一个包含人口数据的波段。然而，例如在卫星图像的情况下，输入数据通常提供多个波段，如红、绿、蓝通道。

然后，我们还从栅格数据中提取额外信息，例如栅格配置文件、范围、分辨率和统计值（平均值、最小值和最大值）。配置文件包含关于栅格文件的元数据，例如数据类型、波段数量和坐标参考系统，我们将其打印出来以供进一步观察。

```python
import warnings
warnings.filterwarnings('ignore')

# Import rasterio
import rasterio

# Define the raster file path
folder = 'GHS_POP_E2030_GLOBE_R2023A_4326_30ss_V1_0'
file_name = 'GHS_POP_E2030_GLOBE_R2023A_4326_30ss_V1_0.tif'
raster_file = folder + '/' + file_name

# Read the raster file
with rasterio.open(raster_file) as src:
    # Read the raster data
    raster_data = src.read(1)

    # Read additional information
    profile = src.profile
    bounds = src.bounds
    resolution = src.res
    mean_val = raster_data.mean()
    min_val = raster_data.min()
    max_val = raster_data.max()

# Print the extracted information
print("Profile:", profile)
print("Bounds:", bounds)
print("Resolution:", resolution)
print("Mean value:", mean_val)
print("Minimum value:", min_val)
print("Maximum value:", max_val)
```

```
Profile: {'driver': 'GTiff', 'dtype': 'float64', 'nodata': None, 'width': 43202, 'height': 21384, 'count': 1, 'crs': CRS.from_epsg(4326), 'transform': Affine(0.008333333300326923, 0.0, -180.00791593130032,
       0.0, -0.00833333329979504, 89.0995831776456), 'blockxsize': 256, 'blockysize': 256, 'tiled': True, 'compress': 'lzw', 'interleave': 'band'}
Bounds: BoundingBox(left=-180.00791593130032, bottom=-89.10041610517152, right=180.00874930942342, top=89.0995831776456)
Resolution: (0.008333333300326923, 0.00833333329979504)
Mean value: 9.250757067224743
Minimum value: 0.0
Maximum value: 394367.2599414062
```

读取和分析栅格数据是地理空间分析中的一个基本步骤。在这个例子中，我们使用了GHSL数据来读取和提取2030年WGS84坐标参考系统下的人口估计值。

正如代码块的输出所示，这个以GeoTIFF格式存储的栅格数据，其数据类型为float64。它的宽度为43,202像素，高度为21,384像素，包含一个数据波段。该文件被分块，块大小为256x256像素，并使用LZW压缩。

数据的空间范围覆盖全球，经度范围从-180.0079到180.0087度，纬度范围从-89.1004到89.0996度。每个像素的分辨率约为0.0083度。栅格内的平均人口值约为9.25，最小值为0，最大值为394,367.26，这表明全球人口密度存在显著差异。这里，我们还注意到，表示居民人数的人口值是模型值，来自一系列数据处理步骤，从数据集成和增强到插值。因此，存储在网格中的最大值（以及所有其他值）是浮点数，而不是我们预期的整数。

#### 63. 使用GeoPandas裁剪栅格数据文件

将栅格数据文件裁剪到特定感兴趣区域是地理空间分析中的常见任务。这个过程使我们能够专注于特定区域，减少数据集大小并提高处理效率。

在本节中，我们将演示如何使用GeoPandas和Rasterio的`mask`函数裁剪GHSL栅格数据文件。通过使用这个工具，我们将把全球人口栅格地图缩小到仅关注欧洲的子集。我们将首先读取栅格文件，如前一节所示。然后，我们将使用Shapely的`box`函数来捕获覆盖大部分欧洲的框。最后，我们使用这个Shapely对象来裁剪栅格。正如输出的栅格文件的`profile`属性所示，裁剪后的栅格的元数据已相应更新，以反映较小的、裁剪后的栅格数据集的新维度。

```python
# Import all the libraries we use
import rasterio
from rasterio.mask import mask
from shapely.geometry import box
import geopandas as gpd

# Define the bounding box for Europe
bbox = box(-10.0, 34.0, 40.0, 72.0)
gdf = gpd.GeoDataFrame({'geometry': bbox}, index=[0], crs='EPSG:4326')

# Open the raster file
with rasterio.open(raster_file) as src:
    # Clip the raster using the bounding box
    out_image, out_transform = mask(src, gdf.geometry, crop=True)
    out_meta = src.meta.copy()
    out_meta.update({
        "driver": "GTiff",
        "height": out_image.shape[1],
        "width": out_image.shape[2],
        "transform": out_transform
    })

# Print the profile of the clipped raster
print("Profile of the clipped raster:")
for key, value in out_meta.items():
    print(f"{key}: {value}")
```

```
Profile of the clipped raster:
driver: GTiff
dtype: float64
nodata: None
width: 6001
height: 4561
count: 1
crs: EPSG:4326
transform: | 0.01, 0.00,-10.01|
| 0.00,-0.01, 72.01|
| 0.00, 0.00, 1.00|
```

输出显示，裁剪后的栅格文件与原始文件类似，以GeoTIFF格式保存，像素数据类型为`float64`。然而，栅格尺寸为宽度6,001像素，高度4,561像素，表明裁剪区域的面积减小，同时保留了单个波段和原始的WGS84坐标参考系统。

在输出中，我们看到了另一个应该为栅格数据分析阐述和学习的概念——即`transform`属性。在地理空间数据中，变换是一个数学函数，它将栅格数据集中的像素坐标转换为空间坐标，使每个像素映射到地球表面的特定位置。在`rasterio`中，变换表示为所谓的[仿射变换矩阵](https://en.wikipedia.org/wiki/Affine_transformation)，它包括平移、缩放、旋转和错切。矩阵`| 0.01, 0.00, -10.01 | | 0.00, -0.01, 72.01 | | 0.00, 0.00, 1.00 |`表示每个像素的宽度和高度为0.01地图单位（y坐标向下增加），左上角像素的x坐标为-10.01，y坐标为72.01。这个矩阵有助于将栅格的像素坐标转换为地理坐标，确保准确的空间表示。虽然理论部分可能比较棘手，但在rasterio中，我们手头有所有工具，可以轻松地使用这个变换在像素坐标和空间坐标之间高效转换。

#### 64. 写入栅格数据

一旦我们将栅格数据裁剪到感兴趣区域，下一步通常是将此修改后的数据保存到新文件中以供进一步使用或分析。写入栅格数据涉及指定输出文件路径，并使用Rasterio将裁剪后的栅格数据写入新文件，同时保留其元数据。

在下面的示例中，首先，我们读取原始栅格文件并将其裁剪到欧洲的边界框。然后，我们演示如何将裁剪后的栅格数据写入新的GeoTIFF文件。这涉及定义输出文件路径，并使用Rasterio的`open`函数以写入模式保存栅格数据。

```python
# Import all the libraries we use
import rasterio
from rasterio.mask import mask
from shapely.geometry import box
import geopandas as gpd

# Define the bounding box for Europe
bbox = box(-10.0, 34.0, 40.0, 72.0)
gdf = gpd.GeoDataFrame({'geometry': bbox}, index=[0], crs='EPSG:4326')

# Open the raster file
with rasterio.open(raster_file) as src:
    # Clip the raster using the bounding box
    out_image, out_transform = mask(src, gdf.geometry, crop=True)
    out_meta = src.meta.copy()
    out_meta.update({
        "driver": "GTiff",
        "height": out_image.shape[1],
        "width": out_image.shape[2],
        "transform": out_transform
    })

# Define the output file path
clipped_raster_file = 'clipped_raster_europe.tif'

# Save the clipped raster
with rasterio.open(clipped_raster_file, 'w', **out_meta) as dest:
    dest.write(out_image)

print(f"Clipped raster saved to {clipped_raster_file}")
```

```
Clipped raster saved to clipped_raster_europe.tif
```

#### 65. 栅格数据可视化

可视化栅格数据是地理空间分析中的重要一步，因为它有助于理解数据中的分布和模式。在这个代码示例中，我们首先导入必要的库，包括 `rasterio`、`rasterio.plot` 中的 `show` 以及 `matplotlib.pyplot`。然后，我们使用 `rasterio.open` 打开裁剪后的栅格文件，并使用 `src.read(1)` 读取数据。来自 Rasterio 的 `show` 函数用于使用指定的颜色映射（粉色）可视化栅格数据，而 `matplotlib.pyplot` 用于设置绘图的标题。此外，我们使用 `plt.hist` 创建栅格数据值的直方图，以观察像素级的人口值分布并解读可视化的栅格地图。

```python
# Import necessary libraries
import rasterio
from rasterio.mask import mask
from rasterio.plot import show
import matplotlib.pyplot as plt

# Define the output file path
clipped_raster_file = 'clipped_raster_europe.tif'

# Open the clipped raster file
with rasterio.open(clipped_raster_file) as src:
    out_image = src.read(1)
    out_meta = src.meta.copy()

# Visualize the clipped raster
fig, ax = plt.subplots(figsize=(10, 10))
show(out_image, ax=ax, cmap='pink')
ax.set_title('Clipped Raster Data')
plt.show()

# Visualize the histogram of the raster data
plt.hist(out_image.reshape(-1), bins=100)
plt.xlabel('Pixel Value')
plt.ylabel('Frequency')
plt.title('Histogram of Clipped Raster Data')
plt.show()
```

##### 裁剪后的栅格数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_137_0.png)

##### 裁剪后栅格数据的直方图

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_137_1.png)

虽然所有可视化参数似乎都设置正确，但我们仍然只看到一个大部分是黑色的画布，而我们期望看到的是欧洲的人口地图。其原因在于直方图，因为只有少数异常值具有极高的人口水平，这严重扭曲了栅格地图的着色，导致什么都看不见。然而，我们可以通过使用 `plt.yscale('log')` 将直方图的 y 轴设置为对数刻度来快速克服这个问题，从而更好地观察欧洲的人口分布情况，然后将此应用于二维栅格地图。

```python
# Visualize the histogram of the raster data
plt.hist(out_image.reshape(-1), bins=100)
plt.yscale('log')
plt.xlabel('Pixel Value')
plt.ylabel('Frequency')
plt.title('Histogram of Clipped Raster Data')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_138_0.png)

```python
# Import numpy
import numpy as np

# Apply a logarithmic transformation to the data
log_image = np.log1p(out_image)

# Visualize the transformed raster
fig, ax = plt.subplots(figsize=(10, 10))
show(log_image, ax=ax, cmap='pink')
ax.set_title('Log-Transformed Clipped Raster Data')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_139_0.png)

进行对数缩放后，我们已经得到了一个熟悉的图像——高亮显示了所有人口稠密区域的欧洲。

#### 66. 栅格数据的直方图均衡化

对数缩放是可视化偏斜栅格数据的一个很好的基础解决方案，因为它有助于拉伸低值并压缩高值，使数据分布更加可见。

然而，根据输入数据的不同，有时所谓的直方图均衡化可能是增强数据对比度的更有效方法。直方图均衡化的工作原理是重新分配像素值，使其更均匀地跨越整个可能的值范围。这是通过计算像素值的累积分布函数（CDF），然后使用此 CDF 重新映射原始像素值来实现的。此过程的结果是，原始图像中更频繁的像素值将在均衡化后的图像中分布在更大的范围内，从而增强对比度。通常，结果是图像的整体对比度得到改善。

让我们用之前裁剪的欧洲人口栅格网格来试试！

```python
# Import necessary libraries
import rasterio
from rasterio.plot import show
import matplotlib.pyplot as plt
import numpy as np
from sklearn.preprocessing import QuantileTransformer

# Define the output file path
clipped_raster_file = 'clipped_raster_europe.tif'

# Open the clipped raster file
with rasterio.open(clipped_raster_file) as src:
    out_image = src.read(1)
    out_transform = src.transform
    out_meta = src.meta.copy()
```

```python
# Apply histogram equalization for better contrast
def histogram_equalization(image):
    # Flatten the image array and calculate the histogram
    image_flat = image.flatten()
    histogram, bin_edges = np.histogram(image_flat, bins=256, density=True)

    # Cumulative distribution function
    cdf = histogram.cumsum()
    cdf_normalized = cdf * (histogram.max() / cdf.max())

    # Use linear interpolation of the cdf to find new pixel values
    image_equalized = np.interp(image_flat, bin_edges[:-1], cdf_normalized)

    return image_equalized.reshape(image.shape)

# Apply the equalization
equalized_data = histogram_equalization(out_image)
```

```python
# Visualize the clipped and equalized raster
fig, ax = plt.subplots(2, 1, figsize=(10, 10))

# Original visualization
show(out_image, transform=out_transform, ax=ax[0], cmap='pink')
ax[0].set_title('Original Clipped Raster Data')

# Enhanced visualization with histogram equalization
show(equalized_data, transform=out_transform, ax=ax[1], cmap='pink')
ax[1].set_title('Histogram Equalized Raster Data')

# Final touches on the plot
plt.tight_layout()
plt.show()
```

##### 原始裁剪栅格数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_141_0.png)

##### 直方图均衡化后的栅格数据

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_141_1.png)

虽然在本节中，我们使用了更高级的直方图均衡化技术来可视化分布广泛的人口数据；但很难判断这种方法还是简单得多的对数缩放方法在 GHSL 数据中提供了更好的解决方案。尽管如此，根据输入数据的不同，使用其中一种方法可能会提供显著更好的结果，因此它们都是地理空间数据分析工具箱中的便捷工具。

#### 67. 在栅格数据上应用简单函数

在本节中，我们将探索如何将简单函数应用于栅格数据。作为示例，我们将定义一组重新分类规则，根据特定阈值将数据分类为不同的类别。此类操作是地理空间分析的基础，可以帮助将原始数据转化为更有意义的见解。

在下面的代码中，我们首先使用 `rasterio` 库打开裁剪后的栅格文件并读取其数据。然后，我们编写一个名为 `reclassify` 的简单函数，其中包含将连续的人口数据值分类为三个类别（低、中、高人口）的重新分类规则。最后，我们使用 `numpy.vectorize` 函数将这些规则应用于整个栅格数据集并可视化结果。

```python
# Import necessary libraries
import rasterio
import numpy as np
from rasterio.plot import show

# Define the output file path
clipped_raster_file = 'clipped_raster_europe.tif'

# Open the raster file
with rasterio.open(clipped_raster_file) as src:
    raster_data = src.read(1)
    profile = src.profile

# Define reclassification rules
def reclassify(value):
    if value < 50:
        return 1  # Low population density
    elif value < 200:
        return 2  # Medium population density
    else:
        return 3  # High population density

# Apply reclassification
reclassified = np.vectorize(reclassify)(raster_data)

# Visualize the reclassified raster
show(reclassified, cmap='pink')

# Visualize the histogram of the reclassified raster data
plt.hist(reclassified.reshape(-1), bins=100)
plt.yscale('log')
plt.xlabel('Pixel Value')
plt.ylabel('Frequency')
plt.title('Histogram of Clipped Raster Data')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_143_0.png)

在本节中，我们演示了如何使用 `rasterio` 和 `numpy` 应用简单函数处理栅格数据，将原始人口栅格网格转换为区分低、中、高人口水平的分类地图。随后，我们可视化了这张分类栅格地图，并绘制了其值的直方图，以展示三个类别的频率分布。

#### 68. 重投影栅格数据

我们已经深入探讨了地理空间矢量数据的重投影主题，现在我们将这一概念扩展到栅格数据。需要提醒的是，地理空间数据采用不同的坐标参考系统（CRS），这些系统编码了将三维地球映射到二维平面的数学规则。不同的CRS服务于不同的目的，而在它们之间进行转换——即重投影数据——对于合并不同CRS的数据集或将数据对齐到特定任务至关重要。

在本节中，我们将演示如何使用Python中的 `rasterio` 库重投影栅格文件。我们将再次从打开裁剪后的欧洲人口栅格文件并读取其数据开始。然后，我们将定义目标CRS（本例中为EPSG:3857或Web墨卡托投影），并计算输出栅格的变换矩阵（记住，栅格就是空间变换矩阵）和尺寸。使用 `rasterio.warp` 中的 `calculate_default_transform` 和 `reproject` 函数，我们将把栅格数据转换为目标CRS，将重投影后的栅格保存到新文件，并打印结果以验证我们的处理过程。

```python
# Import necessary libraries
import rasterio
from rasterio.warp import calculate_default_transform, reproject
from rasterio.enums import Resampling

# Path to your input raster file
raster_file = 'clipped_raster_europe.tif'

# Define the target CRS (EPSG:3857 for Web Mercator)
target_crs = 'EPSG:3857'

# Open the raster file
with rasterio.open(raster_file) as src:
    # Read the raster data
    raster_data = src.read(1)
    original_transform = src.transform
    original_crs = src.crs

    # Calculate the transform and dimensions of the output raster
    transform, width, height = calculate_default_transform(
        src.crs, target_crs, src.width, src.height, *src.bounds)

    # Update the profile for the output raster
    profile = src.profile
    profile.update({
        'crs': target_crs,
        'transform': transform,
        'width': width,
        'height': height
    })

    # Reproject the raster data
    reprojected_raster = np.empty((height, width), dtype=src.dtypes[0])
    reproject(
        source=raster_data,
        destination=reprojected_raster,
        src_transform=src.transform,
        src_crs=src.crs,
        dst_transform=transform,
        dst_crs=target_crs,
        resampling=Resampling.nearest)

print(f"Reprojected raster transformation completed.")

# Compare their CRS of the original and the reprojected raster data
print(f"Original CRS: {original_crs}")
print(f"Original Transform: {original_transform}")

print(f"New CRS: {profile['crs']}")
print(f"New Transform: {transform}")
```

```
Reprojected raster transformation completed.
Original CRS: EPSG:4326
Original Transform: | 0.01, 0.00,-10.01|
| 0.00,-0.01, 72.01|
| 0.00, 0.00, 1.00|
New CRS: EPSG:3857
New Transform: | 1263.50, 0.00,-1114076.18|
| 0.00,-1263.50, 11756037.07|
| 0.00, 0.00, 1.00|
```

如输出所示，栅格数据的重投影已成功完成。原始栅格使用EPSG:4326 CRS，坐标单位为度，其变换矩阵表明像素大小为0.01度。新栅格使用EPSG:3857 CRS（通常称为Web墨卡托投影），坐标单位为米。新的变换矩阵显示像素大小约为1263.50米。这种重投影技术使我们能够将任何栅格数据文件调整到所需的CRS，使数据结构既符合用例，也与我们正在分析的其他所有数据集对齐。

#### 69. 计算分区统计

分区统计是一种地理空间分析技术，用于从定义的矢量区域内提取栅格数据的统计度量。通过计算分区统计，我们可以汇总特定区域（如国家或行政区）内的栅格数据，例如人口密度、高程或土地覆盖。这项技术有助于从复杂的地理空间数据集中提取有意义的见解和模式。

在本节中，我们将使用GHSL人口栅格数据集和一个包含欧洲国家几何形状的 `GeoDataFrame`，计算欧洲每个国家的总人口。我们将通过用每个国家的几何形状对栅格数据进行掩膜，然后对每个掩膜内的人口值求和来实现这一目标。

步骤包括读取全球国家的 `GeoDataFrame`，将其裁剪到感兴趣的区域，重投影以匹配栅格的坐标参考系统（CRS），并使用 `Rasterio` 和 `GeoPandas` 执行分区统计。然后，将得到的人口总数添加到国家级别的 `GeoDataFrame` 中，并使用 `Matplotlib` 进行可视化。

```python
# Import necessary libraries
import geopandas as gpd
from shapely.geometry import box
import rasterio
import numpy as np
from rasterio.mask import mask
import matplotlib.pyplot as plt

# Read the natural earth low resolution dataset
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Create a bounding box for Europe
bbox = box(minx=-10, miny=34, maxx=40, maxy=72)
bbox = gpd.GeoDataFrame([bbox], columns=['geometry'])

# Clip the GeoDataFrame to Europe and exclude Russia
gdf_europe = gdf[gdf.continent == 'Europe']
gdf_europe = gpd.overlay(gdf_europe, bbox)
gdf_europe = gdf_europe[gdf_europe.name != 'Russia']
```

```python
# Function to calculate total population for each country
def calculate_population(gdf_countries, raster_file):
    # Open the raster file
    with rasterio.open(raster_file) as src:
        raster_data = src.read(1)
        raster_transform = src.transform
        raster_crs = src.crs

        # Ensure the GeoDataFrame is in the same CRS as the raster
        gdf_countries = gdf_countries.to_crs(raster_crs)

        total_population = []

        for _, country in gdf_countries.iterrows():
            # Mask the raster with the country's geometry
            mask_array, mask_transform = mask(src,
                                             [country.geometry],
                                             crop=True,
                                             nodata=np.nan)
            mask_array = mask_array[0]

            # Calculate the total population within the country
            country_population = np.nansum(mask_array)
            total_population.append(country_population)

        # Add the total population to the GeoDataFrame
        gdf_countries['total_population'] = total_population

    return gdf_countries

# Path to your clipped raster file
clipped_raster_file = 'clipped_raster_europe.tif'

# Calculate the total population for each country
gdf_europe_with_population = calculate_population(gdf_europe,
                                                clipped_raster_file)

# Display the updated GeoDataFrame
gdf_europe_with_population.head(3)
```

Out[13]:

| pop_est | continent | name | iso_a3 | gdp_md_est | geometry | total_population |
|---|---|---|---|---|---|---|
| 5347896.0 | Europe | Norway | NOR | 403336 | POLYGON ((29.39955 69.15692, 28.59193 69.06478... | 4.847550e+06 |
| 67059887.0 | Europe | France | FRA | 2715518 | MULTIPOLYGON (((9.39000 43.00998, 9.56002 42.1... | 6.406178e+07 |
| 10285453.0 | Europe | Sweden | SWE | 530883 | POLYGON ((11.46827 59.43239, 12.30037 60.11793... | 9.929640e+06 |

In [14]:

```python
# Plot the population data on a map
f, ax = plt.subplots(1, 1, figsize=(6, 6))
gdf_europe_with_population.plot(column='total_population',
                                ax=ax,
                                cmap='Reds',
                                markersize=1,
                                legend=True)
plt.show()
```

区域统计允许在指定的矢量区域内聚合栅格数据，为理解空间数据分布提供有价值的见解。本示例演示了通过聚合GHSL的网格级人口数据来计算每个欧洲国家的总人口。

我们注意到，人口水平本应是整数，但这里我们看到的是浮点数——其背后的原因是GHSL数据包含的是建模后的人口水平，这些数值并未四舍五入为整数。

我们还注意到，当我们将计算出的各国人口水平与官方记录进行比较时，在某些情况下，可能会看到与当今人口存在高达约10%的差异，这可能有几个原因。首先，我们使用的是2030年的预测数据，其中可能包含了各种因素。其次，GHSL是一个全球数据集，这意味着它提供了来自全球各个角落的数据，而这通常以牺牲局部精度为代价。第三，我们的掩膜和国家边界可能无法与最新的官方边界线完全匹配。

#### 70. 将栅格网格转换为矢量数据

将栅格数据转换为矢量数据是一项地理空间分析练习，它允许在栅格和矢量数据之间来回切换时具有更大的灵活性。栅格数据由单元格网格组成，每个单元格有一个或多个数值，而矢量数据则将要素表示为点、线或多边形。

在本节中，我们将把裁剪后的欧洲人口栅格网格转换为矢量格式——一个在`Shapely`中创建的点几何`GeoDataFrame`，其中每个点对应一个具有人口值的栅格单元格。该过程包括使用`Rasterio`读取栅格数据，遍历栅格单元格，提取其坐标和值，并为非NaN和非零值创建`Point`几何。然后，使用这些点及其关联的人口值创建一个具有定义坐标参考系（CRS）的`GeoDataFrame`。最后，我们使用`Matplotlib`可视化生成的点数据。

```python
# Import necessary libraries
import geopandas as gpd
import rasterio
from shapely.geometry import Point
import matplotlib.pyplot as plt
from matplotlib.colors import LogNorm

# Path to your clipped raster file
clipped_raster_file = 'clipped_raster_europe.tif'

# Open the raster file and read the data
with rasterio.open(clipped_raster_file) as src:
    raster_data = src.read(1)
    transform = src.transform
    rows, cols = raster_data.shape

# Create lists to hold point geometries and cell values
points = []
values = []

# Loop through the raster data
for row in range(0, rows, 10):  # Adjust the step size as needed
    for col in range(0, cols, 10):  # Adjust the step size as needed
        value = raster_data[row, col]
        if value > 0:  # Only add non-NaN and non-zero values
            # Get the (x, y) coordinates for the cell
            x, y = rasterio.transform.xy(transform, row, col)
            points.append(Point(x, y))
            values.append(value)
```

```python
# Create a GeoDataFrame
gdf = gpd.GeoDataFrame({'population': values, 'geometry': points})

# Use the original CRS of the raster data
gdf.crs = src.crs
```

```python
# Print the size of the GeoDataFrame
print(len(gdf))

# Display the GeoDataFrame
display(gdf.head())

# Normalize the population values for better visualization
norm = LogNorm(vmin=gdf['population'].min(), vmax=gdf['population'].max())

# Plot the GeoDataFrame
f, ax = plt.subplots(1, 1, figsize=(8, 8))
gdf.plot(column='population',
         ax=ax,
         cmap='magma',
         markersize=1,
         alpha=0.7,
         norm=norm)

ax.set_facecolor("black")
plt.show()
```

64907

| | population | geometry |
|---|---|---|
| 0 | 2.718014 | POINT (23.91292 71.00375) |
| 1 | 9.466147 | POINT (24.66292 71.00375) |
| 2 | 0.971620 | POINT (24.99625 71.00375) |
| 3 | 40.819069 | POINT (25.49625 70.92042) |
| 4 | 1.112879 | POINT (27.41292 70.92042) |

将栅格网格转换为矢量数据支持更详细和灵活的地理空间分析。在本示例中，我们回顾了如何将人口栅格网格转换为由点几何组成的矢量格式，这些点根据相应网格单元格的坐标定位。

#### 71. 高效读取大型栅格文件

在处理可能达到数十GB大小的高分辨率数据集时，高效读取大型栅格文件对于地理空间分析至关重要。高效的数据处理可以防止过度的内存使用并加快处理速度。现在我们将了解一个名为[rioxarray](https://github.com/corteva/rioxarray)的库，它提供了便捷的工具，可以使用分块和并行处理来读取和操作大型栅格文件。

我们将读取两个包含2030年全球人口数据的大型栅格文件，这些数据由全球人类住区层（GHSL）项目提供。这些文件具有不同的空间分辨率，像素大小分别为1000米和100米，采用Mollweide投影。我们使用`rioxarray.open_rasterio`方法来解析这些文件，通过设置`chunks`参数，我们可以控制数据如何被分割成更小的块进行处理，同时使用`lock`参数，我们可以管理在并行计算环境中对数据的访问。这些优化使得处理大型数据集而不会使系统资源过载成为可能。

```python
# Import rioxarray
import rioxarray

# Define file paths for the raster files
folder_100 = 'GHS_POP_E2030_GLOBE_R2023A_54009_100_V1_0'
file_name_100 = 'GHS_POP_E2030_GLOBE_R2023A_54009_100_V1_0.tif'
raster_file_100 = folder_100 + '/' + file_name_100

folder_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0'
file_name_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0.tif'
raster_file_1000 = folder_1000 + '/' + file_name_1000
```

```python
# Read the 1000m resolution raster file using rioxarray
data_array_1000 = rioxarray.open_rasterio(raster_file_1000,
                                        chunks=True,
                                        lock=False)
data_array_1000
```

Out[18]: xarray.DataArray (band: 1, y: 18000, x: 36082)

| | Array | Chunk |
|---|---|---|
| Bytes | 4.84 GiB | 128.00 MiB |
| Shape | (1, 18000, 36082) | (1, 4096, 4096) |
| Dask graph | 45 chunks in 2 graph layers | |
| Data type | float64 numpy.ndarray | |

▼ Coordinates:

| | | | |
|---|---|---|---|
| **band** | (band) | int64 | 1 |
| **x** | (x) | float64 | -1.804e+07 -1.804e+07 ... 1.804e+07 |
| **y** | (y) | float64 | 9e+06 8.998e+06 ... -9e+06 |
| spatial_ref | () | int64 | 0 |

▶ Indexes: (3)

▼ Attributes:

- AREA_OR_POI...: Area
- STATISTICS_M...: 452635.11543083
- STATISTICS_M...: 61.892180872876
- STATISTICS_MI...: 0
- STATISTICS_ST...: 767.17038013196
- STATISTICS_VA...: 21.26
- _FillValue: -200.0
- scale_factor: 1.0
- add_offset: 0.0

```python
# Read the 100m resolution raster file using rioxarray
data_array_100 = rioxarray.open_rasterio(raster_file_100,
                                        chunks=True,
                                        lock=False)
data_array_100
```

Out[19]: xarray.DataArray (band: 1, y: 180000, x: 360820)

| | Array | Chunk |
|---|---|---|
| Bytes | 483.90 GiB | 128.00 MiB |
| Shape | (1, 180000, 360820) | (1, 4096, 4096) |
| Dask graph | 3916 chunks in 2 graph layers | |
| Data type | float64 numpy.ndarray | |

▼ Coordinates:

| | | |
|---|---|---|
| band | (band) | int64 1 |
| x | (x) | float64 -1.804e+07 -1.804e+07 ... 1.804e+07 |
| y | (y) | float64 9e+06 9e+06 9e+06 ... -9e+06 -9e+06 |
| spatial_ref | () | int64 0 |

▶ Indexes: (3)

▼ Attributes:

| | |
|---|---|
| AREA_OR_POI... | Area |
| STATISTICS_M... | 111627.53125 |
| STATISTICS_M... | 0.62104742656734 |
| STATISTICS_MI... | 0 |
| STATISTICS_ST... | 11.316912181764 |
| STATISTICS_VA... | 21.19 |
| _FillValue : | -200.0 |
| scale_factor : | 1.0 |
| add_offset : | 0.0 |

在读取并打印了这两个1000米和100米分辨率数据文件的属性后，我们可以观察到两个文件都只有一个波段，并且1000米分辨率的栅格数据维度为(1, 18000, 36082)，最大人口值为452,635，平均值约为61.89，表明其粒度较粗，适合大规模分析。相比之下，100米分辨率的栅格数据，其维度比(1, 180000, 360820)大十倍，显示最大人口值为111,627，平均值显著降低至约0.62，反映了更精细的细节和更精确的人口分布，适合详细的小规模分析。

#### 72. 裁剪大型栅格文件

裁剪栅格文件是一项常见的地理空间操作，用于聚焦于特定的感兴趣区域，从而减小数据大小并提高处理效率。虽然我们之前演示了使用Rasterio进行裁剪，但现在我们引入一个新工具，xarray 为大型数据集提供了先进且高效的数据处理能力。使用 xarray 进行裁剪，可以利用其与 rioxarray 的集成，为大规模地理空间数据分析提供无缝的工作流程。xarray 库与 rioxarray 一起，通过分块和并行处理的优势，实现了高效的栅格数据操作。

在本节中，我们将使用 xarray 和 rioxarray 将一个大型栅格文件裁剪到一个定义的边界框。该过程涉及将栅格数据读入 `xarray.DataArray`，然后使用 `rio.clip_box` 方法指定边界框坐标。接着，我们比较原始数据数组和裁剪后数据数组的大小，以观察裁剪的效果。同样，我们以欧洲为目标区域，在 Mollweide 坐标系中定义其边界框。

```python
# Import necessary libraries
import xarray as xr
import rioxarray

# Define file path for the raster file
folder_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0'
file_name_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0.tif'
raster_file_1000 = folder_1000 + '/' + file_name_1000

# Read the raster file using rioxarray with chunking and lock
data_array = rioxarray.open_rasterio(raster_file_1000,
                                    chunks=True,
                                    lock=False)

# Clip the data array to the defined bounding box
data_array_c = data_array.rio.clip_box(minx=-1_000_000.0,
                                       miny=4_250_000.0,
                                       maxx=2_500_000.0,
                                       maxy=7_750_000.0)

# Convert clipped data array to xarray DataArray
data_array_c = xr.DataArray(data_array_c)

# Print the size of the original and clipped data arrays
print(f"Original DataArray size: {data_array.size}")
print(f"Clipped DataArray size: {data_array_c.size}")

# Display the original data array
data_array
```

原始 DataArray 大小：649476000
裁剪后 DataArray 大小：12250000

Out [20]: xarray.DataArray **(band: 1, y: 18000, x: 36082)**

| | 数组 | 块 |
|---|---|---|
| **字节** | 4.84 GiB | 128.00 MiB |
| **形状** | (1, 18000, 36082) | (1, 4096, 4096) |
| **Dask 图** | 2 个图层中的 45 个块 | |
| **数据类型** | float64 numpy.ndarray | |

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_157_0.png)

▼ 坐标：

| | | | |
|---|---|---|---|
| **band** | (band) | int64 | 1 |
| **x** | (x) | float64 | -1.804e+07 -1.804e+07 ... 1.804e+07 |
| **y** | (y) | float64 | 9e+06 8.998e+06 ... -9e+06 |
| **spatial_ref** | () | int64 | 0 |

▶ 索引：(3)

▼ 属性：

| | |
|---|---|
| AREA_OR_POI... | Area |
| STATISTICS_M... | 452635.11543083 |
| STATISTICS_M... | 61.892180872876 |
| STATISTICS_MI... | 0 |
| STATISTICS_ST... | 767.17038013196 |
| STATISTICS_VA... | 21.26 |
| _FillValue : | -200.0 |
| scale_factor : | 1.0 |
| add_offset : | 0.0 |

```python
# Display the clipped data array
data_array_c
```

Out [21]: xarray.DataArray (band: 1, y: 3500, x: 3500)

| | 数组 | 块 |
|---|---|---|
| 字节 | 93.46 MiB | 74.67 MiB |
| 形状 | (1, 3500, 3500) | (1, 2846, 3439) |
| Dask 图 | 3 个图层中的 4 个块 | |
| 数据类型 | float64 numpy.ndarray | |

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_158_0.png)

▼ 坐标：

| | | | |
|---|---|---|---|
| **band** | (band) | int64 | 1 |
| **x** | (x) | float64 | -9.995e+05 -9.985e+05 ... 2.5e+06 |
| **y** | (y) | float64 | 7.75e+06 7.748e+06 ... 4.25e+06 |
| spatial_ref | () | int64 | 0 |

► 索引：(3)

▼ 属性：

| | |
|---|---|
| AREA_OR_POI... | Area |
| STATISTICS_M... | 452635.11543083 |
| STATISTICS_M... | 61.892180872876 |
| STATISTICS_MI... | 0 |
| STATISTICS_ST... | 767.17038013196 |
| STATISTICS_VA... | 21.26 |
| scale_factor : | 1.0 |
| add_offset : | 0.0 |
| _FillValue : | -200.0 |

原始 DataArray 的维度为 (1, 18000, 36082)，而裁剪后的大小为 (1, 3500, 3500)，这说明了将全球数据文件裁剪为仅包含欧洲区域的结果。

#### 73. 可视化大型栅格文件

可视化大型栅格文件对于理解和分析存储在该文件中的地理空间数据至关重要，尤其是在处理包含海量信息的高分辨率数据集时。传统的绘图方法对于如此大的数据集可能效率低下，因此使用 `datashader` 和 `colorcet` 等工具进行高效且视觉吸引力强的数据可视化。`datashader` 能够高效渲染大型数据集，而 `colorcet` 提供了广泛的色彩映射表以增强数据的视觉呈现。

在本节中，我们将首先读取 1000m 分辨率的全球 GHSL 数据，并将其裁剪为仅覆盖欧洲。然后，我们进行额外的数据处理步骤，例如确保所有值为正且方向正确。接着，我们使用 `datashader` 创建画布，定义绘图大小和纵横比，对数据进行栅格化，并应用来自 `colorcet` 的色彩映射表进行视觉增强。最后，我们使用 `datashader.transfer_functions` 显示栅格图像。

```python
# Import necessary libraries
import datashader as ds
from colorcet import palette
from datashader import transfer_functions as tf
import xarray as xr
import numpy as np
import rioxarray

# Define file path for the raster file
folder_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0'
file_name_1000 = 'GHS_POP_E2030_GLOBE_R2023A_54009_1000_V1_0.tif'
raster_file_1000 = folder_1000 + '/' + file_name_1000

# Read and clip the raster file using rioxarray with
data_array = rioxarray.open_rasterio(raster_file_1000,
                                    chunks=True,
                                    lock=False)
data_array_c = data_array.rio.clip_box(minx=-1_000_000.0,
                                       miny=4_250_000.0,
                                       maxx=2_500_000.0,
                                       maxy=7_750_000.0)
data_array_c = xr.DataArray(data_array_c)

# Transform the raster
data_array_c = xr.DataArray(data_array_c)[0]
data_array_c = data_array_c.where(data_array_c > 0)
data_array_c = data_array_c.compute()
data_array_c = np.flip(data_array_c, 0)

# Get the image size
size = 800
aspect_ratio = data_array_c.shape[0] / data_array_c.shape[1]

# Create the datashader canvas
cvs = ds.Canvas(plot_width=size, plot_height=int(aspect_ratio * size))
raster = cvs.raster(data_array_c)

# Draw the image
cmap = palette["kgy"]
img = tf.shade(raster, how="eq_hist", cmap=cmap)
img = tf.set_background(img, "black")
img
```

OMP: Info #276: omp_set_nested routine deprecated, please use omp_set_max_active_levels instead.

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_160_0.png)

#### 74. 对大型栅格文件进行降采样

降采样是一种用于降低栅格数据分辨率的技术，使其更易于分析和可视化。当在新的大型数据集上开发初步的探索性分析，为在完整数据库上进行最终计算做准备时，此技术特别有用。此过程背后的主要思想是聚合相邻单元格的值以创建一个较低分辨率的栅格，该栅格在显著减小数据大小的同时保留了基本信息。

在本节中，我们将演示如何使用 `xarray` 对 100m 分辨率的 GHSL 人口数据文件进行降采样。导入必要的库后，我们使用常规的栅格数据加载器。然后，我们定义一个 `downsample_raster` 函数，该函数接受一个 `data_array` 和一个 `factor` 作为输入，并通过平均指定因子内像素的值来返回降采样的栅格。为此，我们定义了不同的降采样级别，并将这些因子值应用于原始数据数组以完成降采样。在每个降采样步骤中，我们还打印剩余的网格单元格数量，以说明降采样的效率。

```python
# Library imports
import xarray as xr
import rioxarray
import numpy as np

# Define file path for the raster file
folder_100 = 'GHS_POP_E2030_GLOBE_R2023A_54009_100_V1_0'
file_name_100 = 'GHS_POP_E2030_GLOBE_R2023A_54009_100_V1_0.tif'
raster_file_100 = folder_100 + '/' + file_name_100

# Read the raster file using rioxarray with chunking and lock
data_array = rioxarray.open_rasterio(raster_file_100,
                                    chunks=True,
                                    lock=False)

# Downsampling function
def downsample_raster(data_array, factor):
    return data_array.coarsen(x=factor, y=factor, boundary='trim').mean()

# Different levels of downsampling
downsampling_factors = [2, 5, 10, 20, 100]

# Perform downsampling and print the number of cells (KPI)
for factor in downsampling_factors:
    downsampled_data_array = downsample_raster(data_array, factor)
    num_cells = downsampled_data_array.size
    print(f"Downsampling Factor: {factor}, Number of Cells: {num_cells}")
```

降采样因子：2，单元格数量：16236900000
降采样因子：5，单元格数量：2597904000
降采样因子：10，单元格数量：649476000
降采样因子：20，单元格数量：162369000
降采样因子：100，单元格数量：6494400

此示例展示了如何在不同级别对栅格数据集进行降采样，随着降采样因子的增加，单元格数量显著减少：从原始大小开始，降采样因子为 2 时，单元格数量减少到 16,236,900,000，而因子为 100 时，进一步减少到 6,494,400 个单元格。

### 栅格数据总结

在本章中，我们探讨了使用 Python 管理和分析栅格数据的各种技术。我们首先使用 Rasterio 读写栅格文件，然后演示了使用 GeoPandas 将栅格裁剪到特定区域。我们介绍了重投影栅格以促进坐标系转换，并探索了使用 Rasterio 和 Matplotlib 的可视化方法。

我们通过直方图均衡化增强了栅格可视化，并应用了归一化和重分类等简单函数。我们计算了分区统计以在矢量区域内汇总栅格数据，并将栅格网格转换为矢量数据，从而实现更灵活的分析。我们学习了如何使用Rioxarray和Xarray高效读取和处理大型栅格文件。最后，我们强调了对大型栅格文件进行降采样以减小数据尺寸同时保留关键信息的重要性。

这些技术使我们掌握了有效处理海量栅格数据集的能力，从而能够进行复杂的地理空间分析并优化数据处理工作流程。

### OpenStreetMap 数据简介

OpenStreetMap (OSM) 是一个全面且免费可用的众包地理空间数据平台，提供关于各种地理要素的详细信息，例如行政边界、兴趣点 (POIs)、公园、建筑轮廓和道路网络。利用这类数据对于城市规划、资源分配、环境研究和交通分析至关重要，这使得OSM成为我们专业领域最标准的数据源之一。

在本章中，我们将探讨如何使用Python下载和可视化不同类型的OpenStreetMap数据。我们将从查询行政区域（如国家、城市和区县）开始，并在地图上进行可视化。接下来，我们将学习下载和可视化兴趣点，包括咖啡馆和礼品店等便利设施。然后，我们将继续提取和显示公园多边形和建筑轮廓，以深入了解城市绿地和基础设施。最后，我们将演示如何下载和检查道路网络，这对于交通规划和城市连通性研究至关重要。

#### 75. 从 OpenStreetMap (OSM) 下载行政区域

行政区域（如国家、城市和区县）对于各种地理空间分析至关重要，包括城市规划、资源分配和人口统计研究。[OpenStreetMap (OSM)](https://www.openstreetmap.org/) 提供了丰富的此类地理空间数据源，而Python库 [OSMnx](https://osmnx.readthedocs.io/) 则提供了易于使用的方法来获取它们。

在本节中，我们将演示如何使用 `osmnx` 从OSM获取行政区域。作为示例，我们将提取并可视化匈牙利的国家边界、布达佩斯的城市边界以及布达佩斯第一区的区县边界，然后将这些边界合并到一个图表中。

此过程涉及使用 `osmnx` 的 `geocode_to_gdf` 函数下载每个区域的行政边界，该函数将地名转换为GeoDataFrames。在绘制各个边界进行目视检查后，我们将把这些GeoDataFrames合并为一个，以便进行组合可视化。最后，我们将通过自定义图例来增强图表，以清晰区分不同的行政级别。

```python
#Import all the libraries we use
import osmnx as ox
import pandas as pd
import matplotlib.pyplot as plt

# Download the administrative boundary of Hungary
admin_country = ox.geocode_to_gdf('Hungary')
admin_country.plot()

# Download the administrative boundary of Budapest
admin_city = ox.geocode_to_gdf('Budapest')
admin_city.plot()

# Download the administrative boundary of the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_district.plot()
```

Out[1]: <Axes: >

```python
# Combine all the administrative boundaries into a single GeoDataFrame
admin_all = pd.concat([admin_country, admin_city, admin_district])

# Create a plot to visualize the combined administrative boundaries
f, ax = plt.subplots(1, 1, figsize=(10, 4))
admin_all.plot(column='display_name', ax=ax, edgecolor='k', legend=True)

# Customize the legend
legend = ax.get_legend()
legend.set_bbox_to_anchor((1, 1))  # Position the legend outside the plot
legend.set_frame_on(False)  # Turn off the frame
for text in legend.get_texts():
    text.set_fontsize(8)  # Change the font size
legend.set_bbox_to_anchor((0.54, 1.0))  # Place legend outside the plot

ax.axis('off')  # Turn off the axis
plt.show()  # Display the plot
```

使用OSMnx从OpenStreetMap检索和可视化行政区域是一个简单直接的过程，它为各种地理空间分析任务（如捕捉空间关系和刻画特定区域特征）提供了一个有价值的基础图层。

#### 76. 使用 OSMnx 下载兴趣点 (POIs)

兴趣点 (POIs) 对于各种地理空间分析、城市规划任务和基于位置的服务至关重要。兴趣点是指地图上由一对坐标描述的实体，可能包括咖啡馆、餐厅和商店等便利设施，它们为了解一个区域的特征和功能提供了宝贵的见解。OpenStreetMap (OSM) 是一个优秀的免费兴趣点数据源，而 `osmnx` 库使得检索和可视化这些点变得轻而易举。

在本节中，我们将演示如何使用 `osmnx` 在指定的行政边界内下载兴趣点。作为示例，我们将提取并可视化布达佩斯第一区的咖啡馆和礼品店兴趣点。此过程涉及使用 `features_from_polygon` 函数查询给定边界多边形内的兴趣点，然后绘制结果。从 [OSM Wiki](https://wiki.openstreetmap.org/wiki/Map_features) 网站，我们可以为我们的用例选择相关的标签，例如匹配 `amenity` 类别下的 `cafe` 和 `shop` 类别下的 `gift`。

```python
# Import osmnx and matplotlib
import osmnx as ox
import matplotlib.pyplot as plt

# Define the polygon for the administrative
# boundary of the 1st district of Budapest
admin_poly = admin_district.geometry.values[0]

# Download POIs for cafes within the administrative boundary
cafe = ox.features_from_polygon(admin_poly, tags={'amenity': 'cafe'})
print("Number of cafes:", len(cafe))
print("Type of data:", type(cafe))
cafe.head()
```

Number of cafes: 47
Type of data: <class 'geopandas.geodataframe.GeoDataFrame'>

Out[3]:

| element_type | osmid | addr:city | addr:postcode | addr:street | amenity | cont |
|---|---|---|---|---|---|---|
| node | 344907128 | Budapest | 1011 | Corvin tér | cafe | corvincoffee@g |
| | 735220869 | Budapest | 1014 | Dísz tér | cafe | |
| | 735221987 | Budapest | 1014 | Úri utca | cafe | |
| | 735222199 | Budapest | 1014 | Szentharomság utca | cafe | |
| | 735275266 | NaN | NaN | NaN | cafe | |

5 rows × 72 columns

```python
# Download POIs for gift shops within the administrative boundary
gift_shops = ox.features_from_polygon(admin_poly, tags={'shop': 'gift'})
print("Number of gift shops:", len(gift_shops))
print("Type of data:", type(cafe))
gift_shops.head()
```

Number of gift shops: 14
Type of data: <class 'geopandas.geodataframe.GeoDataFrame'>

Out[4]:

| element_type | osmid | addr:city | addr:housenumber | addr:postcode | addr:street |
|---|---|---|---|---|---|
| node | 3392225658 | Budapest | 5 | 1014 | Szentharomság utca |
| | 3508763494 | Budapest | NaN | 1011 | Markovits Iván utca |
| | 5039257227 | NaN | NaN | NaN | NaN |
| | 5842060876 | NaN | NaN | NaN | NaN |
| | 5842060877 | NaN | NaN | NaN | NaN |

5 rows × 21 columns

```python
# Create a plot to visualize the administrative boundary and POIs
f, ax = plt.subplots(1, 1, figsize=(6, 6))

# Plot the administrative boundary
admin_district.plot(ax=ax, color='none', edgecolor='k')

# Plot the cafes and gift shops
cafes.plot(ax=ax, color='blue', marker='o', label='Cafes')
gift_shops.plot(ax=ax, color='red', marker='x', label='Gift Shops')

# Customize the plot
ax.legend()
ax.axis('off')
plt.show()
```

在此示例中，我们简要说明了如何从OSM在给定目标区域内查询兴趣点数据。具体来说，我们能够获取47家咖啡馆和14家礼品店及其存储在GeoDataFrames中的位置信息，并通过快速可视化补充了下载过程。

#### 77. 使用 OSMnx 下载公园多边形

公园和绿地是城市环境的重要组成部分，有助于提升生活质量和维持生态平衡。识别和分析这些区域可以提供为城市规划、环境研究和公共卫生评估提供了宝贵的定量见解。OpenStreetMap (OSM) 提供了关于公园的综合数据，而 `osmnx` 库使我们能够轻松地检索和可视化这些绿地。

在本节中，我们将提取布达佩斯第一区的公园多边形，并在地图上可视化这些区域。此过程涉及使用 `features_from_polygon` 函数查询给定边界多边形内的公园多边形，然后绘制结果。

```python
# Importing all libraries we use
import osmnx as ox
import matplotlib.pyplot as plt

# Define the polygon of the 1st district of Budapest
admin_poly = admin_district.geometry.values[0]

# Download park polygons within the administrative boundary
parks = ox.features_from_polygon(admin_poly, tags={'leisure': 'park'})
print("Number of parks:", len(parks))
parks.head()
```

Number of parks: 51

| element_type | osmid | geometry | access | name | wheelchair | operator |
|---|---|---|---|---|---|---|
| way | 15004290 | POLYGON ((19.02444 47.50432, 19.02441 47.50430... | NaN | Vérmező | NaN | NaN |
| | 32612302 | POLYGON ((19.03866 47.49067, 19.03877 47.49070... | NaN | NaN | NaN | NaN |
| | 37135055 | POLYGON ((19.03056 47.50468, 19.03050 47.50450... | NaN | Bécsi kapu tér | NaN | NaN |
| | 37135100 | POLYGON ((19.03771 47.49925, 19.03780 47.49927... | private | NaN | NaN | Miniszterelnökség |
| | 85552126 | POLYGON ((19.03724 47.50057, 19.03720 47.50053... | NaN | NaN | NaN | NaN |

5 rows × 27 columns

```python
# Create a plot to visualize the admin boundary and park polygons
f, ax = plt.subplots(1, 1, figsize=(6, 6))

# Plot the administrative boundary
admin_district.plot(ax=ax, color='none', edgecolor='k')

# Plot the parks
parks.plot(ax=ax, color='green', alpha=0.5, edgecolor='darkgreen')

# Customize the plot
ax.axis('off')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_171_0.png)

使用 osmnx 从 OpenStreetMap 下载并可视化公园多边形，是增强与城市绿地相关的地理空间分析、获取关于绿地分布和范围的宝贵见解，并将这些作为高级空间分析输入的强大方式。

#### 78. 使用 OSMnx 下载建筑轮廓

建筑轮廓为城市规划、基础设施发展和环境研究提供了至关重要的信息。通过分析建筑轮廓，我们可以获得关于城市密度、建筑风格和土地利用模式的定量见解。

OpenStreetMap (OSM) 包含关于建筑轮廓的详细数据，而 `osmnx` 库使得下载和可视化这些信息变得非常直接。

在本节中，我们将演示如何使用 `osmnx` 下载布达佩斯第一区内的建筑轮廓，并在地图上可视化这些轮廓。此过程涉及使用 `features_from_polygon` 函数查询给定边界多边形内的建筑轮廓，并使用 Matplotlib 绘制结果。

```python
# Import osmnx for and matplotlib
import osmnx as ox
import matplotlib.pyplot as plt

# Define the polygon for the admin boundary of the 1st district of Bp.
admin_poly = admin_district.geometry.values[0]

# Download building footprints within the administrative boundary
footprints = ox.features_from_polygon(admin_poly, tags={"building": True})
print("Type of the footprints data:", type(footprints))
print("Number of buildings:", len(footprints))

# Create a plot to visualize the admin boundary and building footprints
f, ax = plt.subplots(1, 1, figsize=(8, 8))

# Plot the administrative boundary
admin_district.plot(ax=ax, color='none', edgecolor='k')

# Plot the building footprints
footprints.plot(ax=ax,
                cmap = 'Greys',
                edgecolor='black',
                alpha=0.7,
                linewidth = 0.5)

# Customize the plot
ax.axis('off')
plt.show()
```

Type of the footprints data: <class 'geopandas.geodataframe.GeoDataFrame'>
Number of buildings: 1611

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_173_0.png)

使用 OSMnx 从 OpenStreetMap 下载并可视化建筑轮廓，是增强与城市发展和土地利用相关的地理空间分析的有效方式。通过提取指定区域内的建筑轮廓，我们可以获得关于城市密度和建筑模式的宝贵见解。

#### 79. 使用 OSMnx 下载道路网络

道路网络是城市基础设施的基本组成部分，在交通规划和导航系统中发挥着至关重要的作用。分析道路网络可以提供关于交通模式、连通性和可达性的见解。OpenStreetMap (OSM) 提供了关于道路网络的详细数据，而 `osmnx` 库专门设计用于有效地下载和可视化这些网络。

在本节中，我们将演示如何使用 `osmnx` 下载布达佩斯第一区内的道路网络，并检查这些图文件的类型和大小。此过程涉及使用 `graph_from_polygon` 函数查询给定边界多边形内的道路网络，然后探索生成的图。我们还设置并测试了不同的 `network_type` 参数，这使我们能够查询特定于不同交通方式的数据，即驾驶、骑行和步行。稍后，我们将在涵盖空间网络的章节中进一步探讨这些道路网络的细节。

```python
# Import osmnx for geospatial data from OpenStreetMap
import osmnx as ox

# Define the polygon for the 1st district of Budapest
admin_poly = admin_district.geometry.values[0]

# Download the road network for all transport modes
G_all = ox.graph_from_polygon(admin_poly, network_type='all')
print("Type of the road network graph (all modes):", type(G_all))
print("Number of nodes (all modes):", G_all.number_of_nodes())
print("Number of edges (all modes):", G_all.number_of_edges())

# Download the road network for walking within the administrative boundary
G_walk = ox.graph_from_polygon(admin_poly, network_type='walk')
print("\nType of the road network graph (walk):", type(G_walk))
print("Number of nodes (walk):", G_walk.number_of_nodes())
print("Number of edges (walk):", G_walk.number_of_edges())

# Download the road network for driving within the administrative boundary
G_drive = ox.graph_from_polygon(admin_poly, network_type='drive')
print("\nType of the road network graph (drive):", type(G_drive))
print("Number of nodes (drive):", G_drive.number_of_nodes())
print("Number of edges (drive):", G_drive.number_of_edges())

# Download the road network for biking within the administrative boundary
G_bike = ox.graph_from_polygon(admin_poly, network_type='bike')
print("\nType of the road network graph (bike):", type(G_bike))
print("Number of nodes (bike):", G_bike.number_of_nodes())
print("Number of edges (bike):", G_bike.number_of_edges())
```

Type of the road network graph (all modes): <class 'networkx.classes.multidigraph.MultiDiGraph'>
Number of nodes (all modes): 2092
Number of edges (all modes): 5597

Type of the road network graph (walk): <class 'networkx.classes.multidigraph.MultiDiGraph'>
Number of nodes (walk): 1909
Number of edges (walk): 5684

Type of the road network graph (drive): <class 'networkx.classes.multidigraph.MultiDiGraph'>
Number of nodes (drive): 359
Number of edges (drive): 706

Type of the road network graph (bike): <class 'networkx.classes.multidigraph.MultiDiGraph'>
Number of nodes (bike): 622
Number of edges (bike): 1254

遵循前面章节的逻辑，我们在这里学习了如何使用 OSMnx 从 OpenStreetMap 下载道路网络，以增强与城市基础设施和交通规划相关的地理空间分析。在这个例子中，我们使用了布达佩斯的一个中心区，并查询了其完整的道路网络以及指定用于步行、驾驶和骑行的道路网络变体。对于每种变体，我们都打印了每个道路网络内的节点（交叉口）和边（路段）的总数。

#### 80. 可视化复杂城市区域

城市规划和分析需要详细的可视化来理解城市内各种要素的空间分布。可视化复杂的城市场景涉及在底图上显示多层地理数据，例如行政边界、建筑轮廓、公园和兴趣点 (POIs)。虽然在前面的章节中，我们已经使用 `osmnx` 单独下载了像这样的数据层，但现在我们正在创建一个结合这些不同维度的综合可视化。

具体来说，我们将通过组合多个地理图层来可视化布达佩斯第一区，从区的行政边界开始，辅以当地公园的位置、所有可用的建筑轮廓以及各种对日常生活至关重要的兴趣点。此外，我们将使用之前介绍的 `contextily` 将这些图层叠加在底图上，以实现清晰且信息丰富的城市可视化。此外，我们将所有 GeoDataFrames 转换为匈牙利的本地坐标参考系统 (CRS)，即我们在 **地图投影** 章节中也看到的 EPSG23700，以更好地与本地环境对齐。

```python
# Import necessary libraries
import osmnx as ox
import geopandas as gpd
```

import matplotlib.pyplot as plt
import contextily as ctx

# 下载布达佩斯第一区的行政边界
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.unary_union

# 下载行政边界内的建筑轮廓
footprints = ox.features_from_polygon(admin_poly, tags={"building": True})

# 下载行政边界内的公园
parks = ox.features_from_polygon(admin_poly, tags={'leisure': 'park'})

# 下载行政边界内的咖啡馆
cafes = ox.features_from_polygon(admin_poly, tags={'amenity': 'cafe'})

# 下载行政边界内的其他兴趣点类型
restaurants = ox.features_from_polygon(admin_poly,
                                       tags={'amenity': 'restaurant'})
schools = ox.features_from_polygon(admin_poly,
                                   tags={'amenity': 'school'})
hospitals = ox.features_from_polygon(admin_poly,
                                     tags={'amenity': 'hospital'})
bus_stops = ox.features_from_polygon(admin_poly,
                                     tags={'highway': 'bus_stop'})
parking_areas = ox.features_from_polygon(admin_poly,
                                         tags={'amenity': 'parking'})

print('Number of restaurants:', len(restaurants))
print('Number of schools:', len(schools))
print('Number of hospitals:', len(hospitals))
print('Number of bus_stops:', len(bus_stops))
print('Number of parking_areas:', len(parking_areas))

Number of restaurants: 72
Number of schools: 12
Number of hospitals: 1
Number of bus_stops: 74
Number of parking_areas: 51

# 创建一个绘图来可视化行政边界和各种要素
f, ax = plt.subplots(1, 1, figsize=(12, 12))

# 定义一个兴趣点绘图函数
def plot_pois(pois, color, ax, crs, label, zorder):
    pois.to_crs(crs).plot(ax=ax,
                          color=color,
                          markersize=10,
                          alpha=0.8,
                          label=label,
                          zorder=zorder)

# 定义本地坐标参考系统
crs = 23700

# 绘制行政边界
admin_district.to_crs(crs).plot(ax=ax,
                                color='none',
                                edgecolor='k',
                                linewidth=2,
                                label='Administrative Boundary')

# 绘制建筑轮廓
footprints.to_crs(crs).plot(ax=ax,
                            color='grey',
                            alpha=0.7,
                            edgecolor='black',
                            linewidth=0.5,
                            label='Buildings')

# 绘制公园
parks.to_crs(crs).plot(ax=ax,
                       color='green',
                       alpha=0.5,
                       edgecolor='darkgreen',
                       linewidth=0.5,
                       label='Parks')

# 绘制兴趣点
plot_pois(cafes, 'red', ax, crs, 'Cafes', zorder=5)
plot_pois(restaurants, 'blue', ax, crs, 'Restaurants', zorder=6)
plot_pois(schools, 'purple', ax, crs, 'Schools', zorder=7)
plot_pois(hospitals, 'pink', ax, crs, 'Hospitals', zorder=8)
plot_pois(bus_stops, 'orange', ax, crs, 'Bus Stops', zorder=9)
plot_pois(parking_areas, 'yellow', ax, crs, 'Parking Areas', zorder=10)

# 添加来自 contextily 的底图
ctx.add_basemap(ax,
                crs=crs,
                source=ctx.providers.CartoDB.DarkMatterNoLabels)

# 添加图例
plt.legend(loc='upper right')

# 添加标题和坐标轴标签
plt.title('Visualization of the 1st District of Budapest', fontsize=15)
plt.xlabel('Longitude')
plt.ylabel('Latitude')
ax.axis('off')

# 显示绘图
plt.show()

/Users/milan/anaconda3/envs/testgeo2/lib/python3.12/site-packages/pyproj/transformer.py:820: DeprecationWarning: Conversion of an array with ndim > 0 to a scalar is deprecated, and will error in future. Ensure you extract a single element from your array before performing this operation. (Deprecated NumPy 1.25.)
    return self._transformer._transform_point(
/var/folders/mg/7mrwm6_x36d5k4b53n46_z500000gn/T/ipykernel_49474/1703580682.py:43: FutureWarning: The "url" option is deprecated. Please use the "source" argument instead.
    ctx.add_basemap(ax, crs = crs, url = ctx.providers.CartoDB.DarkMatterNoLabels)
/var/folders/mg/7mrwm6_x36d5k4b53n46_z500000gn/T/ipykernel_49474/1703580682.py:46: UserWarning: Legend does not support handles for PatchCollection instances.
See: https://matplotlib.org/stable/tutorials/intermediate/legend_guide.html#implementing-a-custom-legend-handler
    plt.legend(loc='upper right')

##### 布达佩斯第一区的可视化

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_179_0.png)

在本节中，我们结合了各种地理图层来可视化布达佩斯第一区。通过将行政边界、建筑轮廓、公园、咖啡馆、餐厅、学校、医院、公交车站和停车场叠加在 CartoDB Dark Matter 底图上，我们创建了该城市区域的详细且信息丰富的可视化。我们注意到，虽然我们在批量下载兴趣点时包含了停车场，但结果显示它们在 OpenStreetMap 中通常以多边形形式存储。这种综合方法有助于更好地理解和分析城市场景，从而支持有效的城市规划和管理。

### OpenStreetMap 总结

在本章中，我们利用 OSMnx 库来访问和可视化来自 OpenStreetMap 的各种类型的地理空间数据。我们首先检索了匈牙利、布达佩斯和布达佩斯第一区的行政边界，并将它们合并到一个可视化中。然后，我们提取并绘制了同一区域内的兴趣点，例如咖啡馆和礼品店。接着，我们下载了公园多边形和建筑轮廓，并可视化了这些核心城市特征。最后，我们探索了如何下载布达佩斯第一区内不同类型的路网。这种对地理空间数据检索和可视化的综合方法，突显了 OSMnx 在空间数据科学中的多功能性和强大能力。

### 空间网络

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_181_0.png)

分析空间网络，例如路网或基础设施网络，是地理空间科学的一个热门领域，它为城市规划、交通系统、电网优化等提供了见解。本章探讨了使用专用 Python 库（如 OSMnx、GeoPandas 和 NetworkX）获取、转换、分析和可视化空间网络的各种方法和技术。作为主要示例，我们将分析路网，这是空间网络的完美范例，其中节点（道路交叉口）和边（路段）都嵌入在地理空间中。

我们将首先从 OpenStreetMap 下载路网并将其转换为 GeoPandas GeoDataFrames，然后将这些 GeoDataFrames 转换回空间网络。接下来，我们将探索可视化空间网络的方法，以理解其结构和连通性。然后，我们将进行对空间网络特别有用的网络分析步骤，例如计算和可视化节点之间的最短路径，以及生成步行距离等时线。最后，我们将获取和解释网络统计数据，计算中心性度量，并执行社区检测以识别网络中的集群。

#### 81. GeoPandas 中的路网

我们关于空间网络的主要示例将是路网，它为城市规划、交通系统以及空间分析的许多其他用例提供了见解。作为第一个技术步骤，我们回顾如何从 OpenStreetMap 下载路网并将其存储在 GeoDataFrames 中，这允许使用 GeoPandas 的强大功能进行更详细的空间分析和可视化。

我们将首先使用 `osmnx` 和目标区域的名称作为输入，下载指定行政边界内的路网。作为示例，我们将使用布达佩斯第一区，并专注于驾驶路网。然后，使用 `graph_from_polygon` 函数查询路网，并借助 `graph_to_gdfs` 函数将图对象投影为节点和边的独立 GeoDataFrames。最后，我们打印出所获得网络的一些基本信息。

```python
# Import osmnx for geospatial data from OpenStreetMap
import osmnx as ox

# Define the polygon for the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Download the road network for driving within the admin boundary
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# Print the number of nodes and edges in the road network
print("Number of nodes in the original graph:", G.number_of_nodes())
print("Number of edges in the original graph:", G.number_of_edges())
print()

# Convert the network graph to GeoDataFrames for nodes and edges
nodes, edges = ox.graph_to_gdfs(G)

# Display the first few rows of the nodes GeoDataFrame
display(nodes.head(3))

# Display the first few rows of the edges GeoDataFrame
display(edges.head(3))

# Print the features stored in each GeoDataFrame
print("Keys in the nodes table:", list(nodes.keys()))
print("Keys in the edges table:", list(edges.keys()))
print()

# Print the total number of nodes and edges
print("Number of nodes in the node table:", len(nodes))
print("Number of edges in the node table:", len(edges))
```

原始图中的节点数：359
原始图中的边数：706

| osmid | y | x | street_count | highway | geometry |
|---|---|---|---|---|---|
| 35500835 | 47.490114 | 19.045628 | 4 | NaN | POINT (19.04563 47.49011) |
| 35523878 | 47.491303 | 19.045614 | 4 | NaN | POINT (19.04561 47.49130) |
| 35523895 | 47.498558 | 19.040555 | 3 | NaN | POINT (19.04055 47.49856) |

| u | v | key | osmid | oneway | lanes | ref | highway | maxspeed | rev |
|---|---|---|---|---|---|---|---|---|---|
| 35500835 | 1676318037 | 0 | [464432632, 8107826, 800411669] | True | 3 | 3 | primary | [50, 30] | |
| | 1676318015 | 0 | [287891665, 292642956, 56066399] | True | 2 | NaN | secondary | [50, 30] | |
| 35523878 | 10921844764 | 0 | [24255970, 56066397] | True | [1, 2] | NaN | secondary | 50 | |

节点表中的键：['y', 'x', 'street_count', 'highway', 'geometry']
边表中的键：['osmid', 'oneway', 'lanes', 'ref', 'highway', 'maxspeed', 'reversed', 'length', 'bridge', 'geometry', 'name', 'junction', 'tunnel', 'width', 'access']

节点表中的节点数：359
节点表中的边数：706

上一个单元格的输出提供了关于布达佩斯第一区道路网络的详细信息。例如，它显示了特定于驾驶的道路网络包含359个节点和706条边，无论是作为查询到的图还是转换为节点和边表时都是如此。

打印存储在这些表中的特征的详细查询揭示了存储在OSM数据中的更多信息，例如几何形状、OSM ID或路段长度，使我们能够浏览和利用描述这些空间网络的各种类型的信息。

#### 82. 从GeoDataFrames到空间网络

在将道路网络图转换为GeoDataFrames之后，我们现在正在执行相反的操作，将GeoDataFrames转换为空间网络。这一步骤与前一步骤相辅相成，使我们能够利用图论进行交通规划、网络优化和其他用例。通过将存储在GeoPandas GeoDataFrames中的节点和边表转换为NetworkX图，我们将能够执行广泛的网络分析练习，正如我们将在本章后面学到的那样。

在本节中，我们将演示如何将道路网络GeoDataFrame的边转换为networkx图。由于两个交叉点之间可能存在多个链接（如行车道），我们使用`nx.MultiGraph`对象进行高效的数据存储。此过程涉及遍历边GeoDataFrame，并将每条边及其适当的属性（例如每条路段的长度）添加到NetworkX图中。我们还从节点表中提取信息，将节点位置作为坐标对包含进来，以确保生成的图包含相关的空间信息。

```python
# Import the libraries we use for network analysis
import networkx as nx
import osmnx as ox

# Define the polygon for the admin boundary the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Download the road network for driving within the administrative boundary
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# Print the number of nodes and edges in the road network
print("Number of nodes in the original graph:", G.number_of_nodes())
print("Number of edges in the original graph:", G.number_of_edges())
```

```
Number of nodes in the original graph: 359
Number of edges in the original graph: 706
```

```python
# Convert the network graph to GeoDataFrames for nodes and edges
nodes, edges = ox.graph_to_gdfs(G)

# Print the number of nodes and edges in the road network
print("Number of nodes in the node table:", len(nodes))
print("Number of edges in the edge table:", len(edges))
```

```
Number of nodes in the node table: 359
Number of edges in the edge table: 706
```

```python
# Create an empty graph
G = nx.MultiGraph()

# Add edges to the graph
for idx, row in edges.iterrows():
    G.add_edge(idx[0], idx[1], weight=row['length'])
```

```python
# Add nodes with location data to the graph
for idx, row in nodes.iterrows():
    G.add_node(idx, y=row['y'], x=row['x'])

# Print the number of nodes and edges in the graph
print("Number of nodes in the reconstructed graph:", G.number_of_nodes())
print("Number of edges in the reconstructed graph:", G.number_of_edges())
```

```
Number of nodes in the reconstructed graph: 359
Number of edges in the reconstructed graph: 706
```

```python
# Convert node attributes to a list
nodes_dict = list(G.nodes(data=True))
print(nodes_dict[0:5])
print()

# Convert edge attributes to a list
edges_dict = list(G.edges(data=True))
print(edges_dict[0:5])
```

```
[[(35500835, {'y': 47.4901141, 'x': 19.0456276}), (1676318037, {'y': 47.4899404, 'x': 19.046544}), (1676318015, {'y': 47.4892281, 'x': 19.0467569}), (35523878, {'y': 47.4913026, 'x': 19.0456141}), (10921844764, {'y': 47.4912206, 'x': 19.0452095})]]

[[(35500835, 1676318037, {'weight': 74.333}), (35500835, 1676318015, {'weight': 132.01100000000002}), (35500835, 1676318029, {'weight': 723.6199999999999}), (35500835, 1676318118, {'weight': 71.951}), (1676318037, 1676318015, {'weight': 100.84100000000002})]]
```

在本节中，我们概述了如何通过将最初从道路网络图导出的节点和边GeoDataFrame表转换回道路网络图格式，同时保留图中的所有节点和链接，来创建空间网络。除了在整个处理步骤中跟踪网络的大小外，我们还通过打印节点和边的列表确认了所有属性都已添加到空间网络中。

#### 83. 可视化空间网络

可视化空间网络是地理空间分析中的一个关键步骤，它使我们能够手动观察和解释网络元素（如道路和交叉口）的结构、连通性和空间分布。通过创建空间网络的可视化表示，我们可以获得对各种用例的宝贵见解，建立模型假设，并相应地选择建模和分析方法。

在本节中，我们将演示如何可视化空间网络。首先，我们将使用osmnx的内置可视化例程，然后使用matplotlib更可定制的绘图工具包，设置特定的绘图参数，例如用于为边着色的属性（长度）、颜色映射表或线条样式。在这两种可视化中，我们将创建网络图的可视化表示，突出显示节点和边，以展示布达佩斯第一区网络的整体结构和连通性。与之前的示例一样，下面的代码片段可以轻松地适用于任何其他地名或多边形几何图形。

```python
# Import osmnx and matplotlib
import osmnx as ox
import matplotlib.pyplot as plt

# Define the polygon for the admin boundary the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Download the road network for driving within the administrative boundary
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# Plot the network using OSMnx
fig, ax = ox.plot_graph(G,
                        node_size=10,
                        node_color='blue',
                        edge_color='gray',
                        bgcolor='white',
                        show=False,
                        close=False)

# Show the road network
ax.set_title('Spatial Network Visualization with OSMnx', fontsize=16)
plt.show()
```

# 使用OSMnx进行空间网络可视化

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_187_0.png)

```python
# Create a plot to visualize the spatial network
f, ax = plt.subplots(1, 1, figsize=(8, 8))

# Convert the network graph to GeoDataFrames for nodes and edges
nodes, edges = ox.graph_to_gdfs(G)

# Plot the edges and nodes, coloring edges based on their length
edges.plot(column='length', ax=ax, linewidth=2, cmap='Reds')
nodes.plot(ax=ax, markersize=15, alpha=0.9, color='crimson')

# Customize the plot
ax.set_title('Spatial Network Visualization with Matplotlib', fontsize=16)
ax.set_axis_off()
plt.show()
```

##### 使用 Matplotlib 进行空间网络可视化

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_188_0.png)

使用 `osmnx` 和 `matplotlib` 可视化空间网络，可以清晰详细地描绘网络的结构和连通性。例如，我们可以观察到代表布达城堡和城堡区的同心圆状线条。在第二张图中，不同颜色突出了可行驶路段的不同长度。这样的地图和道路网络结构对于城市规划者和交通工程师来说非常宝贵，能够提供对城市固有结构所定义的本地环境和约束的见解。

#### 84. 计算最短路径

在空间网络中计算最短路径是交通、路线规划或导航等领域的基本任务。通过识别两点之间最有效的路线，我们可以优化出行时间、减少拥堵并提高整体网络效率。使用先前介绍的专为图分析设计的 NetworkX 库，我们可以结合基于图的算法来计算空间网络中的最短路径。

在本节中，我们将演示如何计算布达佩斯第一区示例道路网络中两个随机选择节点之间的最短路径。我们将使用 NetworkX 中的 `shortest_path` 函数，指定道路路段长度作为权重，以找到最有效的路线，并输出由一系列相连节点表示的最短路径，每个节点由其 OSM ID 标识。

```python
# 必要的库导入
import networkx as nx
import random

# 定义布达佩斯第一区的多边形
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# 下载行政边界内的驾驶道路网络
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# 将 GeoDataFrame 节点转换为唯一节点索引列表
nodes_l = list(set(nodes.index))

# 定义起点和终点节点
origin = random.choice(nodes_l)
destination = random.choice(nodes_l)
print("随机选择的起点交叉口: ", origin)
print("随机选择的终点交叉口: ", destination)

# 计算最短路径
shortest_path = nx.shortest_path(G,
                                source=origin,
                                target=destination,
                                weight='weight')
print("\n最短路径:", shortest_path)

# 计算最短路径的总长度
total_length = 0
for i in range(len(shortest_path) - 1):
    total_length += G[shortest_path[i]][shortest_path[i + 1]][0]['length']

print("\n最短路径的总节点数:", len(shortest_path), "个节点")
print("最短路径的总长度:", total_length, "米")
```

随机选择的起点交叉口: 265597672
随机选择的终点交叉口: 35523895

最短路径: [265597672, 265597674, 277888713, 277888709, 4886199474, 153420889, 277166845, 153420899, 495374891, 48826133, 255652400, 1692096452, 699789615, 4303193426, 699789617, 699789621, 699789622, 35523895]

最短路径的总节点数: 18 个节点
最短路径的总长度: 1616.851 米

此计算结果显示了两个随机选择节点的 OSM ID、由一系列相连节点（每个节点由其 OSM ID 标识）表示的最短路径、总的图跳数以及根据边长度属性计算出的总距离。

#### 85. 可视化最短路径

在本节中，我们将学习如何可视化连接道路网络中两个随机交叉口的最短路径。通常，通过在地图上突出显示最短路径，城市规划者和交通工程师可以获得关于网络性能的宝贵见解，并识别需要改进的区域。

使用 GeoPandas 和 Matplotlib，我们可以可视化整个网络中的最短路径，正如我们在布达佩斯的示例区中所演示的那样。这里，我们首先选择两个随机节点，然后使用 `NetworkX` 库的 `shortest_path` 方法计算它们之间的最短路径。接着，我们定义一个名为 `get_path_edges` 的函数，该函数将最短路径（一个相连节点列表）转换为一个相连边列表。最后，我们绘制整个网络，并将属于最短路径的边用红色突出显示。

```python
# 必要的库导入
import matplotlib.pyplot as plt
import random
import networkx as nx

# 定义布达佩斯第一区的多边形
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# 下载行政边界内的驾驶道路网络
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# 将 GeoDataFrame 节点转换为唯一节点索引列表
nodes_l = list(set(nodes.index))

# 定义起点和终点节点
origin = random.choice(nodes_l)
destination = random.choice(nodes_l)

# 计算最短路径
shortest_path_nodes = nx.shortest_path(G, source=origin,
                                       target=destination, weight='weight')
```

```python
print("最短路径的前三个节点: ",
      shortest_path_nodes[0:3])
```

最短路径的前三个节点:  [699789613, 1692096452, 259023010]

```python
def get_path_edges(G, path):
    edges = []
    for i in range(len(path) - 1):
        edges.append((path[i], path[i + 1], 0))
    return edges

shortest_path_edges = get_path_edges(G, shortest_path_nodes)
print("最短路径的前三条边: ", shortest_path_edges[0:3])
```

最短路径的前三条边:  [(699789613, 1692096452, 0), (1692096452, 259023010, 0), (259023010, 255653417, 0)]

```python
# 绘制整个网络和最短路径
f, ax = plt.subplots(1, 1, figsize=(8, 8))

# 绘制所有边和节点
edges.plot(ax=ax, linewidth=0.5, color='grey')
nodes.plot(ax=ax, markersize=10, color='grey')

# 用红色绘制最短路径的边
shortest_path_edges_gdf = edges.loc[shortest_path_edges]
shortest_path_edges_gdf.plot(ax=ax, linewidth=3, edgecolor='red')

# 用红色绘制最短路径的节点
shortest_path_nodes_gdf = nodes.loc[shortest_path_nodes]
shortest_path_nodes_gdf.plot(ax=ax, markersize=50, color='red', zorder=5)

ax.set_title('最短路径可视化', fontsize=16)
ax.set_axis_off()
plt.show()
```

##### 最短路径可视化

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_192_0.png)

这里，我们可视化了布达佩斯第一区驾驶道路网络中两个随机点之间的最短路径，展示了如何在空间网络上进行高效的路线规划。通过整合这些可视化技术，我们可以更好地理解城市环境中的路线优化、交通规划以及各种其他网络过程。

#### 86. 生成步行距离等时线

在地理空间科学中，等时线代表从特定点出发，在一定时间内可以到达的区域。在步行距离的背景下，等时线有助于城市规划者和交通工程师理解城市区域内的可达性和连通性。通过可视化等时线，我们可以深入了解社区的步行友好性，并识别出连通性良好的区域，或者例如，需要改善行人基础设施的区域。

在本节中，我们将演示如何使用 `osmnx` 和 `networkx` 生成步行距离等时线。首先，我们在布达佩斯第一区的网络中随机选择一个道路网络节点作为起点。其次，假设恒定的步行速度为 5 公里/小时，我们计算遍历道路网络每条边所需的旅行时间。然后，我们使用基于多边形的计算来确定从中心点出发，在 1、2、5 和 10 分钟步行时间内可以到达的区域边界。最后，我们使用 `matplotlib` 将等时线可视化为叠加的多边形，并根据到达时间从绿色到红色进行着色。

```python
# 必要的库导入
import osmnx as ox
import networkx as nx
import matplotlib.pyplot as plt
import geopandas as gpd
from shapely.geometry import Point, Polygon
import matplotlib.patches as mpatches

# 定义布达佩斯第一区的多边形
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# 从 OSMnx 加载图
G = ox.graph_from_polygon(admin_poly, network_type='walk')

# 定义步行速度 (5 km/h -> 1.39 m/s)
walking_speed = 1.39  # 单位：米/秒
```

```python
# 计算每条边的旅行时间
for u, v, data in G.edges(data=True):
    # 计算旅行时间（秒）
    data['travel_time'] = data['length'] / walking_speed

# 生成等时线
center_node = list(G.nodes())[30]  # 起点
isochrone_times = [1, 2, 5, 10]  # 等时线时间（分钟）
isochrone_polys = []

for time in isochrone_times:
    subgraph = nx.ego_graph(G,
                            center_node,
                            radius=time*60,
                            distance='travel_time')

    node_points = [Point((data['x'], data['y']))
                   for node, data in subgraph.nodes(data=True)]

    polygon = Polygon(gpd.GeoSeries(node_points).unary_union.convex_hull)
    isochrone_polys.append(gpd.GeoSeries([polygon]))
```

##### 等时线

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_195_0.png)

等时线图展示了不同的等时线层如何随时间范围的增加而按比例增长，代表了从起点步行1、2、5和10分钟内可到达的区域。

#### 87. 获取空间网络统计信息

分析空间网络的统计特性对于理解其结构、效率和整体连通性至关重要。网络统计提供了关于网络各个方面的宝贵见解，例如节点和边的数量、网络密度、平均节点度等。使用`osmnx`库内置的`stats`工具，我们可以轻松地为我们的示例空间网络计算这些基本的描述性统计量。

```python
# Import osmnx for geospatial data from OpenStreetMap
import osmnx as ox

# Define the polygon for the admin boundary of the 1st district
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Load the graph from OSMnx
G = ox.graph_from_polygon(admin_poly, network_type='drive')

# Obtain basic statistics for the spatial network
basic_stats = ox.stats.basic_stats(G)
basic_stats
```

```
{'n': 359,
 'm': 706,
 'k_avg': 3.933147632311978,
 'edge_length_total': np.float64(79922.76399999994),
 'edge_length_avg': np.float64(113.20504815864014),
 'streets_per_node_avg': 3.01949860724234,
 'streets_per_node_counts': {0: 0, 1: 28, 2: 12, 3: 249, 4: 65, 5: 5},
 'streets_per_node_proportions': {0: 0.0,
  1: 0.07799442896935933,
  2: 0.033426183844011144,
  3: 0.6935933147632312,
  4: 0.181058495821727,
  5: 0.013927576601671309},
 'intersection_count': 331,
 'street_length_total': np.float64(56695.931999999986),
 'street_segment_count': 523,
 'street_length_avg': np.float64(108.405223709369),
 'circuity_avg': np.float64(1.0571277079153225),
 'self_loop_proportion': 0.0019120458891013384}
```

上述对示例道路网络的简单统计概览提供了关于网络结构和连通性的广泛见解。例如，网络有359个节点和706条边，平均节点度相对较高，为3.93，表明连通性良好。平均边长113.35米和总边长80,023米提供了关于网络规模和典型路段长度的信息。

#### 88. 网络中心性度量

中心性度量是图论和网络分析中的数学工具，旨在从不同角度识别网络中最重要的节点。这些度量既捕捉了关于网络整体结构和节点重要性的见解，例如连通性、影响力和可达性。通过分析中心性度量，领域专家可以精确定位对网络高效运行至关重要的关键交叉口和路线，并识别需要外部干预以改善网络的点。

在本节中，我们将首先创建关于布达佩斯第一区的常规示例空间网络。然后，我们计算三种常见的中心性度量：度中心性、介数中心性和接近中心性，我们将在本段之后进一步解释这些度量。虽然我们计算了每个指标的网络级平均值，但在最后一步，我们还构建了一个包含每个节点完整中心性概况的DataFrame。

- **度中心性**：此度量量化了一个节点拥有的连接数量。在地理空间背景下，它代表连接到交叉口的道路数量，突出了特定节点在网络中的连接程度。
- **介数中心性**：此度量捕捉了一个节点位于其他节点之间最短路径上的程度。在地理空间分析中，它识别出作为网络中关键桥梁和瓶颈的关键交叉口，表明可能控制交通流量或对区域连通性有重大影响的点。
- **接近中心性**：此度量反映了一个节点与网络中所有其他节点的接近程度。在地理空间网络的背景下，它表示从给定节点可以多快地到达所有其他交叉口，强调位于中心且易于访问的节点。

```python
# Library imports
import networkx as nx
import osmnx as ox
import pandas as pd

# Define the polygon for the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Load the graph from OSMnx
G = ox.graph_from_polygon(admin_poly, network_type='walk')
```

```python
# Degree centrality
degree_centrality = nx.degree_centrality(G)

# Betweenness centrality
betweenness_centrality = nx.betweenness_centrality(G, weight='length')

# Closeness centrality
closeness_centrality = nx.closeness_centrality(G)

# Calculate the number of nodes
num_nodes = G.number_of_nodes()

# Print the average values for each centrality measure
print(f"Average degree centrality: \n        {sum(degree_centrality.values()) / num_nodes:.4f}")
print(f"Average betweenness centrality: \n        {sum(betweenness_centrality.values()) / num_nodes:.4f}")
print(f"Average closeness centrality: \n        {sum(closeness_centrality.values()) / num_nodes:.4f}")
```

平均度中心性：0.0031
平均介数中心性：0.0157
平均接近中心性：0.0451

```python
# Create DataFrames for each centrality measure
df_degree_centrality = pd.DataFrame(degree_centrality.items(), \
                                    columns=['osmid', 'degree_centrality']).set_index('osmid')
df_betweenness_centrality = pd.DataFrame(betweenness_centrality.items(), \
                                         columns=['osmid', 'betweenness_centrality']).set_index('osmid')
df_closeness_centrality = pd.DataFrame(closeness_centrality.items(), \
                                       columns=['osmid', 'closeness_centrality']).set_index('osmid')

# Merge the DataFrames into a single DataFrame
df_centralities = df_degree_centrality.merge(df_betweenness_centrality,
                                            left_index=True,
                                            right_index=True)

df_centralities = df_centralities.merge(df_closeness_centrality,
                                        left_index=True,
                                        right_index=True)

# Display the first few rows of the DataFrame
df_centralities.head()
```

| osmid | degree_centrality | betweenness_centrality | closeness_centrality |
|---|---|---|---|
| 35500835 | 0.003145 | 0.016748 | 0.045933 |
| 35523878 | 0.004193 | 0.007375 | 0.046996 |
| 35523895 | 0.003145 | 0.059845 | 0.052487 |
| 35610710 | 0.003145 | 0.073738 | 0.050534 |
| 36689148 | 0.003145 | 0.002098 | 0.044827 |

在本节中，我们在选定的示例道路网络层面上计算了三种不同的网络中心性。虽然我们将唯一的中心性值附加到存储在DataFrame中的每个节点，但我们也计算了网络级的平均值。

#### 89. 空间网络中的社区检测

社区检测是网络分析的基础分析步骤之一，旨在识别彼此之间连接更紧密、而与网络其余部分连接较不紧密的节点组。在地理空间网络（如街道网络）中，检测社区可以揭示形成城市内自然分区的交叉口和街道集群。这些信息对于城市规划者非常有价值，

##### 街道网络中的社区检测

交通工程师和市政官员理解城市区域的功能组织。

在本节中，我们将演示如何使用 networkx 中实现的贪心模块度优化算法，在空间网络中执行社区检测。然后，我们将根据节点所属的社区为其着色，对网络进行可视化。

```python
# Necessary imports
import osmnx as ox
from networkx.algorithms.community import greedy_modularity_communities

# Define the polygon for the 1st district of Budapest
admin_district = ox.geocode_to_gdf('1st district, Budapest')
admin_poly = admin_district.geometry.values[0]

# Load the graph from OSMnx
G = ox.graph_from_polygon(admin_poly, network_type='walk')

# Perform community detection
communities = greedy_modularity_communities(G)

# Create a dictionary mapping nodes to their community
node_community = {}
for i, community in enumerate(communities):
    for node in community:
        node_community[node] = i

# Add community data to the nodes GeoDataFrame
nodes['community'] = nodes.index.map(node_community)
```

```python
# Plot the network with nodes colored by community
fig, ax = plt.subplots(figsize=(8, 8))
nodes_plot = nodes.plot(ax=ax,
                        column='community',
                        categorical=True,
                        legend=True,
                        markersize=60,
                        alpha=0.9,
                        cmap='tab20')

edges.plot(ax=ax, color='gray', linewidth=1)

# Set the title
ax.set_title('Community Detection in Street Network', fontsize=16)
ax.axis('off')

# Change the font size of the legend and remove the frame
legend = ax.get_legend()
if legend is not None:
    plt.setp(legend.get_texts(), fontsize=8)
    legend.get_frame().set_linewidth(0)
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_200_0.png)

此图显示了每个节点根据其网络社区（一个密集互连的节点子集）着色。这些群组通常在整个网络内形成更强大、更连贯的子网络，对应于城市道路网络中各种高度互联、更同质的城市形态。

### 空间网络总结

在本章中，我们涵盖了分析和可视化空间网络的全面技术。我们首先将道路网络从 OSM 转换为 GeoPandas GeoDataFrames，然后将这些 GeoDataFrames 转换回空间网络。我们演示了如何计算和可视化最短路径、生成步行距离等时线以及获取网络统计数据。此外，我们还探讨了中心性度量以识别关键交叉口和路线，并执行了社区检测以揭示网络内的自然细分。总体而言，我们回顾了几种能够支持空间数据科学家、城市规划师和 GIS 分析师日常工作的网络科学和图分析工具与方法。

### 地理空间统计与机器学习

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_202_0.png)

在最后一章中，我们概述了空间统计、机器学习模型和空间建模主题中的几种工具和技术，并使用一些相关的 Python 库提供了实际示例。

我们首先从描述性统计开始，使用 GeoPandas 推导基本统计量并可视化地理空间属性的分布。接下来，我们探索全局和局部空间自相关，使用 Moran's I 分析全局空间模式，使用 Local Moran's I 分析局部聚类和离散模式。

然后，我们继续介绍空间特征工程，演示如何基于空间关系创建新属性。在这些特征的基础上，我们介绍了各种回归模型，例如普通最小二乘（OLS）回归和空间滞后模型（SLM），并提出了一个框架来比较它们的拟合优度指标和预测能力。

接下来，我们深入探讨空间机器学习工具，例如使用 Getis-Ord Gi* 统计量进行热点分析，以及使用核密度估计（KDE）进行点模式分析。我们以插值方法（如反距离加权（IDW））和使用 DBSCAN（基于密度的带噪声应用空间聚类）与 K-Means 算法的空间聚类结束本章。

在本章结束时，我们将全面了解如何利用各种统计工具、空间建模技术和机器学习模型来有效分析和预测空间模式。

#### 准备欧洲和非洲地图

在接下来的几节中，我们将使用从 Natural Earth 数据集中的全球地图派生的欧洲和非洲地图。此外，我们将计算每个包含所选国家的多边形的 `area` 和 `length`。为了确保我们不会一遍又一遍地重复相同的步骤，我们从准备这些数据集开始本章。

```python
# Library import
import geopandas as gpd
from shapely.geometry import box
import matplotlib.pyplot as plt

# Define bounding box for Europe
bbox = box(minx=-45, miny=20, maxx=50, maxy=75)
bbox = gpd.GeoDataFrame([bbox], columns=['geometry'])

# Load world countries dataset
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Calculate area and length of each geometry
gdf['area'] = gdf.geometry.area
gdf['length'] = gdf.geometry.length

# Filter to Europe and exclude Russia
gdf_europe = gdf[gdf.continent == 'Europe']
gdf_europe = gpd.overlay(gdf_europe, bbox)
gdf_europe = gdf_europe[gdf_europe.name != 'Russia']

# Plot Europe dataset
gdf_europe.plot(cmap = 'tab20')
```

Out[33]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_204_0.png)

```python
# Filter for African countries
gdf_africa = gdf[gdf['continent'] == 'Africa']

# Calculate area and length of each geometry
gdf_africa['area'] = gdf_africa.geometry.area
gdf_africa['length'] = gdf_africa.geometry.length

gdf_africa.plot(cmap = 'tab20')
```

Out[2]: <Axes: >

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_205_0.png)

##### 90. 使用 GeoPandas 进行描述性统计

对地理空间数据进行描述性统计，可以首次定量地窥探任何信息集背后隐藏的模式和关系，为更高级的统计和机器学习应用以及数据探索奠定基础。

在本节中，我们将使用先前准备好的欧洲地图。然后，我们计算其连续特征的描述性统计，即每个国家边界多边形的 `area` 和 `length`，以及每个国家的内置人口估计值（`pop_est`）和 GDP 估计值（`gdp_md_est`）。

我们使用 `GeoDataFrame.describe()` 方法为数值列生成基本描述性统计，显示均值、标准差和四分位数等关键度量。然后，我们通过排序和显示 GeoDataFrame 来显示最大和最小、最贫穷和最富裕的国家。为了进一步深入了解这些特征的特性，我们还使用 `matplotlib.pyplot` 创建直方图，以显示四个连续特征的分布。

```python
# Library import
import geopandas as gpd
import matplotlib.pyplot as plt

# Show the largest and smaller countries
print("The largest and smallest countries:")
display(gdf_europe.sort_values(by = 'area',
                              ascending = True).head(3)[["name", "area"]])
```

```python
display(gdf_europe.sort_values(by = 'area',
                     ascending = False).head(3)[["name", "area"]])
```

最大和最小的国家：

| | name | area |
|---|---|---|
| 20 | Luxembourg | 0.301516 |
| 38 | Kosovo | 1.231641 |
| 37 | Montenegro | 1.479321 |

| | name | area |
|---|---|---|
| 1 | Norway | 90.496255 |
| 3 | Sweden | 79.446214 |
| 5 | Ukraine | 73.965180 |

```python
# Show the most and least populated countries
print("The most and least populated countries:")
display(gdf_europe.sort_values(by = 'pop_est',
                     ascending = True).head(3)[["name", "pop_est"]])
display(gdf_europe.sort_values(by = 'pop_est',
                     ascending = False).head(3)[["name", "pop_est"]])
```

人口最多和最少的国家：

| | name | pop_est |
|---|---|---|
| 29 | Iceland | 361313.0 |
| 20 | Luxembourg | 619896.0 |
| 37 | Montenegro | 622137.0 |

| | name | pop_est |
|---|---|---|
| 14 | Germany | 83132799.0 |
| 2 | France | 67059887.0 |
| 28 | United Kingdom | 66834405.0 |

```python
# Show the poorest and richest countries
print("The poorest and richest countries:")
display(gdf_europe.sort_values(by = 'gdp_md_est',
                     ascending = True).head(3)[["name", "gdp_md_est"]])
display(gdf_europe.sort_values(by = 'gdp_md_est',
                     ascending = False).head(3)[["name", "gdp_md_est"]])
```

最贫穷和最富裕的国家：

| | name | gdp_md_est |
|---|---|---|
| 37 | Montenegro | 5542 |
| 38 | Kosovo | 7926 |
| 9 | Moldova | 11968 |

| | 名称 | gdp_md_est |
|---|---|---|
| 14 | 德国 | 3861123 |
| 28 | 英国 | 2829108 |
| 2 | 法国 | 2715518 |

```python
# 显示基本描述性统计
gdf_europe.describe()
```

| | pop_est | gdp_md_est | area | length |
|---|---|---|---|---|
| count | 3.800000e+01 | 3.800000e+01 | 38.000000 | 38.000000 |
| mean | 1.581681e+07 | 5.233677e+05 | 21.791634 | 25.006665 |
| std | 2.176608e+07 | 8.867839e+05 | 25.259506 | 23.046008 |
| min | 3.613130e+05 | 5.542000e+03 | 0.301516 | 2.107370 |
| 25% | 2.803681e+06 | 5.214975e+04 | 5.504317 | 11.207438 |
| 50% | 6.960368e+06 | 1.866605e+05 | 9.600579 | 16.260675 |
| 75% | 1.129212e+07 | 5.094310e+05 | 32.727508 | 31.748700 |
| max | 8.313280e+07 | 3.861123e+06 | 90.496255 | 127.160983 |

```python
# 创建直方图子图
f, ax = plt.subplots(2, 2, figsize=(10, 7))

# 要绘制的特征
features = ['pop_est', 'gdp_md_est', 'area', 'length']
indices = [(i, j) for i in range(2) for j in range(2)]

# 为每个特征绘制直方图
for idx, feature in enumerate(features):
    bx = ax[indices[idx]]
    gdf_europe[feature].plot.hist(bins=20, ax=bx)
    bx.set_title('Distribution of ' + feature)
    bx.set_xlabel(feature)
    bx.set_yscale('log')

# 调整布局以获得更好的可视化效果
plt.tight_layout()
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_208_0.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_208_1.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_208_2.png)

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_208_3.png)

之前的代码单元输出，包括直方图，显示人口估计值和GDP估计值都高度偏向较低值，只有少数国家的值显著较高，这表明欧洲国家之间存在巨大差异。同样，面积和长度分布显示，大多数国家的面积和边界长度较小，只有少数例外导致数据集的分布范围较大。

#### 91. 全局空间自相关

全局空间自相关是一个广泛使用的分析概念，它衡量一组空间特征及其关联数据值在空间上聚集在一起的程度。换句话说，空间自相关捕捉了一个变量通过地理空间与其自身的相关性。量化这一点的一个流行方法是使用莫兰指数（Moran's I）统计量。与普通相关性类似，莫兰指数的正值表示正相关关系——相似值的空间聚集，而负值表示空间离散。在本节中，我们将使用`libpysal`库计算莫兰指数，以评估欧洲国家面积大小的空间自相关性。我们依赖之前准备好的欧洲数据集作为输入数据。

我们首先导入必要的库，包括`numpy`和`libpysal`。我们使用Queen邻接法定义空间权重矩阵，该方法认为如果两个区域共享边界或顶点，则它们是邻居。这是通过`ps.weights.Queen.from_dataframe`函数完成的。空间权重矩阵（w）通过指示哪些观测值是邻居以及它们之间的连接强度来定义数据集的空间结构，并作为我们自相关计算的主要空间输入。

接下来，我们使用`libpysal`的`esda`（ESDA：探索性空间数据分析）模块中的`Moran`类，计算GeoDataFrame `gdf_europe`的`area`列的莫兰指数。`Moran`函数接受GeoDataFrame中的感兴趣变量（面积）和空间权重矩阵作为输入，并计算莫兰指数统计量，该统计量直接衡量数据集中的空间自相关性。

最后，我们打印结果，包括莫兰指数值及其关联的p值。p值有助于确定观察到的空间自相关的统计显著性。

```python
# 导入库
import geopandas as gpd
import libpysal as ps
from esda.moran import Moran

# 使用Queen邻接法定义空间权重矩阵
w = ps.weights.Queen.from_dataframe(gdf_europe)

# 计算GeoDataFrame中area列的莫兰指数
moran = Moran(gdf_europe['area'], w)

# 打印莫兰指数及其p值
print(f"Moran's I: {moran.I}, p-value: {moran.p_sim}")

# 显示结果
gdf_europe.iloc[28]
```

('WARNING: ', 28, ' is an island (no neighbors)')
Moran's I: 0.42902696545113683, p-value: 0.001

pop_est 361313.0
continent Europe
name Iceland
iso_a3 ISL
gdp_md_est 24188
area 20.569244
length 29.433457
geometry POLYGON ((-14.739637417041607 65.8087482774403...
Name: 29, dtype: object

输出表明其中一个地理单元（索引28）是一个“岛屿”，这意味着根据Queen邻接法，它没有相邻单元。在显示该特定记录后，我们看到它是冰岛，因此结果听起来是合理的。然后，我们可能观察到计算出的莫兰指数值约为0.4，p值低于0.01，这表明数据集中存在显著的正空间自相关，意味着面积大小相似的国家在欧洲倾向于聚集在一起。

#### 92. 局部空间自相关

局部空间自相关提供了特定变量在局部而非全局层面的空间聚集或离散的见解。全局度量用一个单一数字描述整个数据集，而局部度量则为空间数据集中的每个多边形分配一个聚集分数。

局部莫兰指数（也称为LISA - 空间关联的局部指标）是用于识别数据中聚类或异常值的常用统计量。在本节中，我们将使用`libpysal`和`esda`库计算并可视化欧洲国家面积大小的局部莫兰指数。

同样，我们将使用为欧洲准备的地图。然后，我们调用`esda`库中的`Moran_Local`类来计算`gdf_europe` GeoDataFrame的`area`属性的局部莫兰指数。该函数接受感兴趣变量和空间权重矩阵作为输入。然后，我们在GeoDataFrame中创建一个新列`moran_local`，用于存储计算出的LISA值。最后，我们绘制并显示结果，展示局部莫兰指数在欧洲的空间分布。

```python
# 导入库
import geopandas as gpd
import matplotlib.pyplot as plt
import libpysal as ps
from esda.moran import Moran_Local

# 计算局部莫兰指数
w = ps.weights.Queen.from_dataframe(gdf_europe)
moran_local = Moran_Local(gdf_europe['area'], w)

# 将LISA值存储在GeoDataFrame中
gdf_europe['moran_local'] = moran_local.Is

# 绘制LISA值
gdf_europe.plot(column='moran_local', cmap='coolwarm', legend=True)
plt.title("Local Moran's I")
plt.show()

# 按LISA值对GeoDataFrame进行排序
gdf_europe_sorted = gdf_europe.sort_values(by='moran_local', ascending=False)
display(gdf_europe_sorted.head(3))
```

('WARNING: ', 28, ' is an island (no neighbors)')

# 局部莫兰指数

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_211_0.png)

| | pop_est | continent | name | iso_a3 | gdp_md_est | area | length | geometry |
|---|---|---|---|---|---|---|---|---|
| 1 | 5347896.0 | Europe | Norway | NOR | 403336 | 90.496255 | 127.160983 | POLYGON ((29.39955 69.15692, 28.59193 69.06478... |
| 3 | 10285453.0 | Europe | Sweden | SWE | 530883 | 79.446214 | 46.690995 | POLYGON ((11.46827 59.43239, 12.30037 60.11793... |
| 31 | 5520314.0 | Europe | Finland | FIN | 269296 | 63.782393 | 45.337372 | POLYGON ((28.44594 68.36461, 29.97743 67.69830... |

局部莫兰指数地图显示了欧洲国家面积大小存在显著的局部空间自相关，其中瑞典、芬兰和挪威显示出最高的正值，表明存在大面积区域的聚集，我们甚至可以通过观察邻近的斯堪的纳维亚国家明显更大的尺寸来初步确认这一点。相比之下，值较低或为负的区域表明其周边国家的面积大小更为多样，突显了整个欧洲大陆的空间异质性。

#### 93. 空间特征生成

空间特征生成是指在地理空间分析中，基于所研究地理实体之间的空间关系，为地理单元创建新属性的步骤。这些特征能够为理解空间模式和依赖关系提供有价值的见解，这对于高级地理空间分析和机器学习模型至关重要。在本节中，我们将演示如何生成一个新的空间特征，例如邻国数量。

我们首先导入必要的库，并在本节中重点关注非洲国家。然后，我们执行空间连接以识别相交（相邻）的国家。使用 `gpd.sjoin` 函数来查找共享边界的国家，同时过滤掉国家与自身连接的情况以避免自连接。接着，我们使用 `groupby` 方法计算每个国家的邻国数量，并将这些计数存储在一个名为 `df_neighbor_counts` 的 DataFrame 中。这个计数代表了每个国家的邻国数量。

此外，我们注意到，从前面的章节中，我们已经准备了一些额外的空间特征，即每个非洲国家的多边形面积和长度，以及 LISA 聚类值。

```python
# Library import
import geopandas as gpd
import libpysal as ps
from esda.moran import Moran_Local
import pandas as pd

# Spatial join to find intersecting (neighboring) countries
gdf_neighbors = gpd.sjoin(gdf_africa.set_index('name'),
                          gdf_africa.set_index('name'),
                          how="inner", op='intersects')

# Exclude self-joins (where a country is joined with itself)
gdf_neighbors = gdf_neighbors[gdf_neighbors.index
                              != gdf_neighbors['index_right']]

# Count the number of neighbors for each country
neighbor_counts = gdf_neighbors.groupby('index_right').size()
df_neighbor_counts = pd.DataFrame(neighbor_counts,
                                  columns=['neighbor_count'])

# Add the neighbor count as a new column in the original GeoDataFrame
if 'neighbor_count' not in gdf_africa:
    gdf_africa = gdf_africa.merge(df_neighbor_counts,
                                  left_on='name',
                                  right_index=True)
```

```python
# Replace NaN values with 0 (for countries with no neighbors)
gdf_africa['neighbor_count'] = gdf_africa['neighbor_count'].fillna(0)

# Calculate area and length of each geometry
gdf_africa['area'] = gdf_africa.geometry.area
gdf_africa['length'] = gdf_africa.geometry.length

# Compute the Moran I LISA values in the GeoDataFrame
w = ps.weights.Queen.from_dataframe(gdf_africa)
moran_local = Moran_Local(gdf_africa['area'], w)
gdf_africa['moran_local'] = moran_local.Is

# Display the first 3 rows
display(gdf_africa.head(3))

# Print the spatial features
keys = gdf_africa.keys()
print("The Africa GeoDataFrame contains the following features:")
for feature in keys:
    if feature not in ['continent', 'name', 'iso_a3', 'geometry']:
        print(feature)
```

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|---|
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 11 | 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

非洲 GeoDataFrame 包含以下特征：
pop_est
gdp_md_est
area
length
neighbor_count
moran_local

生成的电子表格显示了上述所有空间和非空间特征的值。

#### 94. 空间数据的 OLS 回归

回归分析，包括普通最小二乘法（OLS），是理解和量化变量之间关系的基本统计工具集。它使我们能够通过检查自变量的变化如何影响因变量来进行预测和推断因果关系。在空间数据的背景下，OLS 回归有助于识别空间模式和依赖关系，使其成为地理空间分析的宝贵工具。在本节中，我们将演示如何使用 `geopandas` 和 `statsmodels` 库对空间数据执行 OLS 回归。具体来说，我们将使用之前推导出的几个非洲国家层面的特征来估计存储在 `gdp_md_est` 数据列中的 GDP 水平。

我们首先导入必要的库：用于处理空间数据的 `geopandas`，用于执行 OLS 回归的 `statsmodels`，以及用于可视化的 `matplotlib.pyplot`。接下来，我们通过选择因变量和自变量来准备回归数据。在这个例子中，我们使用 `gdp_md_est`（GDP 估计值）作为因变量，使用 `neighbor_count`、`area`、`moran_local` 和 `pop_est` 作为自变量（特征）。我们使用 `statsmodels.api` 中的 `OLS` 类拟合 OLS 回归模型。拟合模型后，我们打印回归结果摘要以解释系数及其统计显著性。最后，我们通过绘制观测值与预测 GDP 值来可视化回归结果。

```python
# Library import
import geopandas as gpd
import statsmodels.api as sm
import matplotlib.pyplot as plt
import pandas as pd

# Displaying the input data to confirm we have all the features
display(gdf_africa.head(3))
```

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|---|
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 11 | 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

```python
# Prepare data for regression
# Dependent variable
y = gdf_africa['gdp_md_est']

# Independent variable
X = gdf_africa[['neighbor_count', 'area', 'moran_local', 'pop_est']]

# Add a constant term for the intercept
X = sm.add_constant(X)

# Fit the OLS regression model
model = sm.OLS(y, X).fit()

# Print the regression results
print(model.summary())
```

##### OLS 回归结果

```
==============================================================================
Dep. Variable:              gdp_md_est   R-squared:                       0.740
Model:                            OLS   Adj. R-squared:                  0.717
Method:                 Least Squares   F-statistic:                     2.07
Date:                Tue, 16 Jul 2024   Prob (F-statistic):              1.18e-12
Time:                        16:20:58   Log-Likelihood:                -60.693
No. Observations:                  50   AIC:                             124.
Df Residuals:                      45   BIC:                             123.
Df Model:                           4                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          3.8e+04   1.7e+04      2.235      0.030    3759.587    7.22e+04
neighbor_count -1.392e+04   4527.248     -3.074      0.004   -2.3e+04   -4798.333
area            402.0043    222.919      1.803      0.078     -46.977     850.986
moran_local    5779.1621  1.22e+04      0.474      0.638   -1.88e+04    3.04e+04
pop_est           0.0020      0.000      9.208      0.000       0.002       0.002
==============================================================================
Omnibus:                       50.621   Durbin-Watson:                   2.171
Prob(Omnibus):                  0.000   Jarque-Bera (JB):              418.152
Skew:                           2.295   Prob(JB):                     1.58e-91
Kurtosis:                      16.403   Cond. No.                     1.13e+08
==============================================================================
```

注：
[1] 标准误差假设误差的协方差矩阵被正确指定。
[2] 条件数很大，为 1.13e+08。这可能表明存在强多重共线性或其他数值问题。

# 绘制观测值与预测值对比图
# 使用回归模型预测GDP，并将预测结果添加到GeoDataFrame中
gdf_africa['predicted_gdp'] = model.predict(X)

# 绘制观测值与预测值对比图
f, ax = plt.subplots(1,1,figsize=(6,6))
ax.scatter(gdf_africa['gdp_md_est'], gdf_africa['predicted_gdp'],
           alpha=0.6, edgecolor='k')
ax.set_xlabel('观测GDP（百万美元）')
ax.set_ylabel('预测GDP（百万美元）')
ax.set_title('观测值与预测值GDP对比')

# 绘制参考线 y = x
min_val = min(gdf_africa['gdp_md_est'].min(),
              gdf_africa['predicted_gdp'].min())
max_val = max(gdf_africa['gdp_md_est'].max(),
              gdf_africa['predicted_gdp'].max())
ax.plot([min_val, max_val], [min_val, max_val],
        color='red', linestyle='--', linewidth=2)

# 设置双轴对数刻度
ax.set_yscale('log')
ax.set_xscale('log')

# 为后续分析，我们不需要此列
gdf_africa = gdf_africa.drop(columns = ['predicted_gdp'])

# 显示图表
plt.show()

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_218_0.png)

回归结果显示，模型的R平方值为0.740，意味着它解释了GDP估计值（`gdp_md_est`）74.0%的方差。在预测变量中，人口估计值（`pop_est`）高度显著（p < 0.000），表明其与GDP存在强烈的正相关关系。另一方面，`neighbor_count`具有显著的负系数，表明邻国数量越多，GDP估计值越低。变量`area`和`moran_local`在该模型中不具有统计显著性。

需要注意的是，条件数很大（1.13e+08），这表明模型可能存在多重共线性或其他数值问题。虽然我们在此重点关注核心技术，但在实际项目中，建议进一步探索和解决多重共线性问题，以确保回归结果的可靠性。

#### 95. 空间回归模型

空间回归模型是用于直接处理数据中空间依赖性的高级技术，可提高预测的准确性和可靠性。本节将介绍两种常见的空间回归模型：空间滞后模型（SLM）和空间误差模型（SEM）。这些模型通过引入空间权重矩阵来捕捉观测值之间的空间关系：

- **空间滞后模型（SLM）**：考虑了邻近值对因变量的影响。
- **空间误差模型（SEM）**：考虑了回归误差项中的空间自相关性。

同样，我们将使用已经生成了多个特征的国家级非洲地图。首先，我们使用Queen邻接法创建一个空间权重矩阵，该方法在前面的章节中已介绍，它将共享公共边或顶点的观测值定义为邻居。然后，将该矩阵转换为行标准化形式。接下来，我们定义回归模型的因变量和自变量。`target`变量是因变量，而`features`代表自变量。在此示例中，我们将以国家的GDP水平作为目标变量，并尝试使用先前生成的空间特征对其进行预测。

我们使用`spreg`模块中的`ML_Lag`类拟合空间滞后模型（SLM），该模型通过在模型中加入空间滞后的因变量来纳入空间依赖性。结果将被汇总并打印。

最后，我们使用`spreg`模块中的`ML_Error`类拟合空间误差模型（SEM）。该模型考虑了误差项中的空间依赖性，为存在空间自相关性的回归分析提供了一个稳健的框架。该模型的结果也将被汇总并打印。

```python
# 导入库
import geopandas as gpd
import libpysal as ps

# 显示输入数据以确认我们拥有所有特征
display(gdf_africa.head(3))
```

| pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|
| 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

```python
# 在GeoDataFrame中计算Moran I LISA值
w = ps.weights.Queen.from_dataframe(gdf_africa)
w.transform = 'r'
```

```python
# 空间滞后模型（SLM）
from spreg import ML_Lag

# 定义因变量和自变量
target = 'gdp_md_est'
features = ['neighbor_count', 'area', 'moran_local', 'pop_est']
y = gdf_africa[[target]].values
X = gdf_africa[features].values

# 拟合空间滞后模型
lag_model = ML_Lag(y, X, w, name_y=target, name_x=features)
print(lag_model.summary)
```

# 回归结果

输出摘要：最大似然空间滞后（方法 = 完整）

数据集：未知
权重矩阵：未知
因变量：gdp_md_est
因变量均值：48828.0000
因变量标准差：89671.0462
伪R平方：0.7431
空间伪R平方：0.7396
对数似然值：-606.7002
Sigma平方 ML：2024418543.6593
回归标准误：44993.5389

观测数：50
变量数：6
自由度：44
赤池信息准则：1225.400
施瓦茨准则：1236.872

| 变量 | 系数 | 标准误 | z统计量 | 概率 |
|---|---|---|---|---|
| CONSTANT | 46291.44090 | 17918.64238 | 2.58342 | 0.00978 |
| neighbor_count | -14953.63965 | 4273.32600 | -3.49930 | 0.00047 |
| area | 456.74445 | 212.08670 | 2.15357 | 0.03127 |
| moran_local | 2070.94658 | 11819.89823 | 0.17521 | 0.86092 |
| pop_est | 0.00195 | 0.00021 | 9.36586 | 0.00000 |
| W_gdp_md_est | -0.08489 | 0.14788 | -0.57403 | 0.56595 |

空间滞后模型影响
使用“简单”方法计算的影响。

| 变量 | 直接影响 | 间接影响 | 总影响 |
|---|---|---|---|
| neighbor_count | -14953.6397 | 1170.0653 | -13783.5744 |
| area | 456.7445 | -35.7385 | 421.0059 |
| moran_local | 2070.9466 | -162.0437 | 1908.9029 |
| pop_est | 0.0019 | -0.0002 | 0.0018 |

============================== 报告结束 ==============================

```python
# 空间误差模型（SEM）
from spreg import ML_Error

# 拟合空间误差模型
error_model = ML_Error(y, X, w, name_y=target, name_x=features)
print(error_model.summary)
```

回归结果
------------------

输出摘要：ML空间误差（方法 = 完整）
--------------------------------------------------
数据集                :    未知
权重矩阵          :    未知
因变量      :    gdp_md_est
观测数: 50
因变量均值      :    48828.0000
变量数     : 5
因变量标准差      :    89671.0462
自由度      : 45
伪R平方        :    0.7389
对数似然值          :    -606.6713
Sigma平方 ML         :2019314066.7433
赤池信息准则   : 1223.343
回归标准误       :    44936.7786
施瓦茨准则       : 1232.903

| 变量 | 系数 | 标准误 | z统计量 | 概率 |
| :--- | :--- | :--- | :--- | :--- |
| CONSTANT | 45037.02271 | 16068.84183 | 2.80275 | 0.00507 |
| neighbor_count | -15847.20454 | 4216.06890 | -3.75876 | 0.00017 |
| area | 481.83181 | 198.57870 | 2.42640 | 0.01525 |
| moran_local | 2190.28337 | 11107.53734 | 0.19719 | 0.84368 |
| pop_est | 0.00194 | 0.00020 | 9.57190 | 0.00000 |
| lambda | -0.11619 | 0.20108 | -0.57782 | 0.56338 |

============================== 报告结束 ==============================

空间滞后模型结果显示拟合良好，伪R平方值为0.7431，表明模型解释了GDP估计值方差的很大一部分。空间滞后因变量（`W_gdp_md_est`）的系数不具有统计显著性，表明该模型中的空间依赖性可能不强。`pop_est`变量高度显著，显示出强烈的正相关与GDP的关系。`neighbor_count`和`area`变量也具有显著性，其中`neighbor_count`呈负相关关系，`area`呈正相关关系。然而，`moran_local`变量并不显著。

空间误差模型（SEM）也表现出良好的拟合度，伪R平方值为0.7389。`pop_est`变量仍然高度显著，而`neighbor_count`和`area`也具有显著性，其中`neighbor_count`呈负相关关系，`area`呈正相关关系。`moran_local`变量在此模型中也不显著。表示空间误差项的`lambda`参数不显著，这表明空间误差依赖性可能不强。

总体而言，两个模型都突出了人口估计对GDP的显著影响，但其他预测变量（如`neighbor_count`和`area`）的显著性和影响在不同模型间存在差异。SLM显示了通过滞后因变量直接考虑空间关系的重要性，而SEM则考虑了空间误差依赖性，这在本例中似乎不太显著。

建议进一步探索多重共线性，以确保这些回归结果的可靠性。通过解决多重共线性问题、确保正确的模型设定以及纳入进一步的空间特征，可以提高这些空间模型的可靠性、预测能力和可解释性。

#### 96. 空间随机森林

随机森林是一种流行的机器学习算法，它通过在训练过程中构建多个决策树，并输出各个树的平均预测值来进行操作。当将随机森林应用于空间数据时，必须考虑空间依赖性和自相关性。这可以通过整合从数据点之间的空间关系中得出的空间属性和特征来实现。在本节中，我们将演示如何使用世界地图的非洲子集来训练和评估空间随机森林模型，重点是预测GDP水平。

在下面的代码单元格中，我们首先进行必要的导入和数据准备步骤。为了进行回归，我们使用`sklearn`库中的`RandomForestRegressor`，并设置100个估计器。然后，我们将数据集分为训练集和测试集，使用均方误差和R平方指标来评估模型的性能。最后，我们可视化观测值与预测的人口密度，并绘制每个特征的重要性图，以理解每个特征对模型预测的贡献。

```python
# Importing libraries
import geopandas as gpd
import numpy as np
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score
import matplotlib.pyplot as plt

# Displaying the input data to confirm we have all the features
display(gdf_africa.head(3))
```

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|---|
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 11 | 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

```python
# Compute the Moran I LISA values in the GeoDataFrame
w = ps.weights.Queen.from_dataframe(gdf_africa)
w.transform = 'r'

# Prepare the feature matrix and target vector
features = gdf_africa[['neighbor_count', 'area', 'moran_local', 'pop_est']]
target = gdf_africa['gdp_md_est']

# Handle missing values
features = features.fillna(features.mean())
target = target.fillna(target.mean())

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(features,
                                                    target,
                                                    test_size=0.3,
                                                    random_state=42)

# Train the Random Forest model
rf = RandomForestRegressor(n_estimators=100, random_state=42)
rf.fit(X_train, y_train)

# Make predictions
y_pred = rf.predict(X_test)

# Evaluate the model
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)
print(f'Mean Squared Error: {mse}')
print(f'R-squared: {r2}')
```

Mean Squared Error: 4281842457.6505995
R-squared: 0.671629891746841

```python
# Plot observed vs. predicted values
f, ax = plt.subplots(1, 1, figsize=(6, 6))
ax.scatter(y_test, y_pred, alpha=0.6, edgecolor='k')
ax.set_xlabel('Observed GDP (in millions USD)')
ax.set_ylabel('Predicted GDP (in millions USD)')
ax.set_title('Observed vs. Predicted GDP')

# Plot the line y = x for reference
min_val = min(y_test.min(), y_test.min())
max_val = max(y_test.max(), y_test.max())
ax.plot([min_val, max_val], [min_val, max_val],
        color='red', linestyle='--', linewidth=2)

# Setting up a log scale on both axes
ax.set_yscale('log')
ax.set_xscale('log')

# Show the plot
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_225_0.png)

```python
# Calculate feature importances
importances = rf.feature_importances_
feature_names = features.columns
indices = np.argsort(importances)

# Plot feature importances
f, ax = plt.subplots(1, 1, figsize=(6, 4))
ax.barh(range(len(indices)), importances[indices], align='center')
ax.set_yticks(range(len(indices)))
ax.set_yticklabels([feature_names[i] for i in indices])
ax.set_xlabel('Relative Importance')
ax.set_title('Feature Importances')

# Show the plot
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_226_0.png)

一方面，最终模型在散点图上的性能显示预测值与原始值之间拟合得相当好，R平方值约为0.67。这表明模型解释了约67%的人口密度方差。同时提供了均方误差（MSE），表示观测值与预测值之间的平均平方差。虽然存在一些异常值，但大多数数据点聚集在对角线附近，表明模型的预测总体上是准确的。

另一方面，我们可以放大并比较不同特征的预测能力，如第二张图所示。该图揭示了估计人口是GDP最具影响力的预测因子，其次是局部莫兰I统计量和邻居数量。这种特征重要性排序有助于理解哪些变量对预测人口密度贡献最大，为后续分析和决策提供了有价值的见解。

#### 97. 比较空间回归模型

在本节中，我们将比较四种回归模型的拟合优度指标：OLS（普通最小二乘法）、空间滞后模型（SLM）、空间误差模型（SEM）和随机森林回归。这些指标包括R平方、AIC（赤池信息准则）和对数似然值，有助于评估模型的性能和对空间数据分析的适用性。

首先，我们导入必要的库。此外，我们将依赖于先前准备的非洲地图GeoDataFrame的特征。然后，我们使用`ps.weights.Queen.from_dataframe`构建一个基于Queen邻接的空间权重矩阵，并使用`w.transform`将其转换为行标准化权重。

接下来，我们定义回归模型的目标变量（`gdp_md_est`）和特征。我们通过使用`dropna`命令删除目标列和特征列中任何存在缺失值的行，确保数据准备正确。然后，我们从输入GeoDataFrame中提取存储在`y`中的因变量和存储在`X`中的自变量。

对于OLS模型，我们使用`sm.add_constant`向特征矩阵添加一个常数项，并使用`sm.OLS.fit`函数拟合模型。对于空间滞后模型，我们使用`ML_Lag`拟合模型；对于空间误差模型，我们使用`ML_Error`。最后，我们使用`sklearn.ensemble`中的`RandomForestRegressor`拟合一个随机森林模型。

然后，我们从每个模型中提取R平方、AIC和对数似然值。OLS模型的指标从`ols_model`对象中获取，而空间滞后和误差模型的指标分别从相应的`lag_model`和`error_model`对象中提取。对于随机森林模型，我们使用`sklearn.metrics`中的`mean_squared_error`函数来计算R平方值。

最后，我们打印一个比较OLS、SLM、SEM和随机森林模型拟合优度指标的表格。

```python
# Import necessary libraries
import geopandas as gpd
import libpysal as ps
import statsmodels.api as sm
from spreg import ML_Lag, ML_Error
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error, r2_score

# Displaying the input data to confirm we have all the features
display(gdf_africa.head(3))
```

# 在GeoDataFrame中计算Moran I LISA值
w = ps.weights.Queen.from_dataframe(gdf_africa)
moran_local = Moran_Local(gdf_africa['area'], w)
gdf_africa['moran_local'] = moran_local.Is
w.transform = 'r'

# 定义目标变量和特征
target = 'gdp_md_est'
features = ['neighbor_count', 'area', 'moran_local', 'pop_est']

# 准备数据
gdf_africa = gdf_africa.dropna(subset=[target] + features)
y = gdf_africa[[target]].values
X = gdf_africa[features].values

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|---|
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 11 | 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

# 为OLS添加常数项
X_ols = sm.add_constant(X)

# 拟合OLS模型
ols_model = sm.OLS(y, X_ols).fit()

# 拟合空间滞后模型
lag_model = ML_Lag(y, X, w, name_y=target, name_x=features)

# 拟合空间误差模型
error_model = ML_Error(y, X, w, name_y=target, name_x=features)

# 拟合随机森林模型
X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                    test_size=0.3,
                                                    random_state=42)

rf_model = RandomForestRegressor(n_estimators=100, random_state=42)
rf_model.fit(X_train, y_train)
y_pred_rf = rf_model.predict(X_test)
rf_r2 = r2_score(y_test, y_pred_rf)
rf_mse = mean_squared_error(y_test, y_pred_rf)

# 提取OLS拟合优度指标
ols_r2 = ols_model.rsquared
ols_aic = ols_model.aic
ols_loglik = ols_model.llf

# 提取空间滞后模型拟合优度指标
lag_r2 = lag_model.pr2
lag_aic = lag_model.aic
lag_loglik = lag_model.logll

# 提取空间误差模型拟合优度指标
error_r2 = error_model.pr2
error_aic = error_model.aic
error_loglik = error_model.logll

# 打印拟合优度比较
print("\nGoodness of Fit Comparison:")
print(f"{'Model':<20} {'R-squared':<15} {'AIC':<15} \n      {'Log-Likelihood':<15}")

print(f"{'OLS':<20} {ols_r2:<15.4f} {ols_aic:<15.4f} \n      {ols_loglik:<15.4f}")

print(f"{'Spatial Lag Model':<20} {lag_r2:<15.4f} \n      {lag_aic:<15.4f} {lag_loglik:<15.4f}")

print(f"{'Spatial Error Model':<20} {error_r2:<15.4f} \n      {error_aic:<15.4f} {error_loglik:<15.4f}")

print(f"{'Random Forest':<20} {rf_r2:<15.4f} \n      {'N/A':<15} {'N/A':<15}")

拟合优度比较：
模型                R-squared        AIC              Log-Likelihood
OLS                  0.7403           1223.8576        -606.9288
空间滞后模型         0.7431           1225.4004        -606.7002
空间误差模型         0.7389           1223.3425        -606.6713
随机森林             0.6716           N/A              N/A

对普通最小二乘法（OLS）、空间滞后模型（SLM）、空间误差模型（SEM）和随机森林模型的拟合优度比较，揭示了它们在处理空间数据时性能的关键见解。OLS、SLM、SEM和随机森林模型的R-squared值分别为0.7403、0.7431、0.7389和0.6713。虽然OLS、SLM和SEM模型解释了因变量（GDP）约74%的方差，但随机森林模型仅解释了约67%，这表明它仍然捕捉到了相当大的一部分，但略低于其他模型。

考察赤池信息准则（AIC），SEM具有最低值（1223.3425），表明它在拟合度和复杂度之间提供了最佳平衡。SEM和SLM的Log-Likelihood值较高，也表明与OLS模型相比拟合度更好。随机森林模型作为一种非参数方法，不提供AIC和Log-Likelihood值，但通过特征重要性和预测准确性展示了其实用性。

总之，基于AIC和Log-Likelihood，SEM是最佳模型，使其在考虑空间误差自相关至关重要时非常适用。SLM略优于OLS，当因变量中的空间滞后显著时很有用。OLS模型仍然是没有强空间依赖性的更简单分析的稳健基线。随机森林模型虽然在此背景下精确度略低，但提供了关于特征重要性的宝贵见解，并且对于捕捉非线性关系和交互作用非常有益。

**模型选择指南：**

- **SEM：** 当预期存在空间误差自相关时使用，提供最佳拟合和平衡。
- **SLM：** 当因变量中的空间滞后很重要时选择此模型。
- **OLS：** 适用于没有显著空间效应的更简单模型，易于解释和实现。
- **随机森林：** 选择此模型以了解特征的重要性并捕捉非线性关系，特别是在可解释性和变量间交互作用至关重要时。

#### 98. 热点分析

空间分析中的热点分析是一种统计技术，用于识别事件或值高度集中的区域，以及浓度较低的区域，通常称为冷点。这种分析有助于理解空间模式，广泛应用于犯罪分析、流行病学、环境科学和城市规划等领域。

热点分析最常用的方法之一是Getis-Ord Gi*统计量，它衡量给定数据集中高值或低值的聚类强度。Getis-Ord Gi*统计量识别空间数据中高值或低值的聚类，高分表示热点，低分表示冷点。

在下面的示例中，我们将使用之前介绍的`esda`库及其`G_Local`函数，利用之前准备的数据来识别人口热点。为此，我们将使用人口水平特征（`pop_est`）作为Getis-Ord Gi*统计量的输入，并使用Matplotlib可视化结果。

##### 必要的导入
import geopandas as gpd
import numpy as np
from esda.getisord import G_Local
import matplotlib.pyplot as plt
import libpysal as ps

# 为非洲创建空间权重矩阵（例如，Queen邻接）
w = ps.weights.Queen.from_dataframe(gdf_africa)

w.transform = 'r'

# 示例变量（例如，人口估计）
variable = gdf_africa['pop_est'].values

# 计算Getis-Ord Gi*统计量
g_local = G_Local(variable, w)

# 将结果添加到GeoDataFrame
gdf_africa['Gi*'] = g_local.Zs
gdf_africa.head(3)

| | pop_est | continent | name | iso_a3 | gdp_md_est | geometry | area | length |
|---|---|---|---|---|---|---|---|---|
| 1 | 58005463.0 | Africa | Tanzania | TZA | 63177 | POLYGON ((33.90371 -0.95000, 34.07262 -1.05982... | 76.301964 | 37.260671 |
| 2 | 603253.0 | Africa | W. Sahara | ESH | 907 | POLYGON ((-8.66559 27.65643, -8.66512 27.58948... | 8.603984 | 27.662143 |
| 11 | 86790567.0 | Africa | Dem. Rep. Congo | COD | 50400 | POLYGON ((29.34000 -4.49998, 29.51999 -5.41998... | 189.515232 | 75.277618 |

# 绘制非洲的热点图
fig, ax = plt.subplots(1, 1, figsize=(7, 7))
gdf_africa.plot(column='Gi*', cmap='coolwarm', legend=True, ax=ax)
ax.set_title("Hotspot Analysis (Getis-Ord Gi*) - Africa")
plt.show()

##### 热点分析 (Getis-Ord Gi*) - 非洲

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_232_0.png)

使用Getis-Ord Gi*统计量对非洲国家人口估计进行的热点分析，揭示了与邻国相比具有显著高值或低值的区域。在上图中，这些区域使用从红到蓝的颜色图进行可视化，我们可以这样解释。

- **红色区域：** 这些被识别为热点，意味着它们具有高人口估计值，并且被具有类似高人口估计值的国家所包围。例如，东非地区主要显示为红色，表明高人口估计值存在显著的聚类。
- **蓝色区域：** 这些被识别为冷点，意味着它们具有低人口估计值，并且被具有类似低人口估计值的国家所包围。西非和中非的几个国家显示为蓝色，表明低人口估计值存在显著的聚类。
- **中性区域：** 未显示高值或低值强聚类的区域以中性颜色（浅色调）显示。与邻国相比，这些区域没有统计上显著的人口估计空间模式。

此分析有助于识别人口密度高和低的区域，这对于城市规划、资源分配和政策制定非常有用。

#### 99. 核密度估计

核密度估计（KDE）是一种非参数方法，用于估计随机变量的概率密度函数。在空间分析中，KDE通常用于识别地理区域内事件的高浓度（热点）或密度区域。KDE对于可视化点模式的强度非常有用，例如犯罪事件、疾病爆发或其他空间现象。

KDE的工作原理是在每个数据点上放置一个平滑的核（通常是高斯核），并将所有核的贡献相加，以估计研究区域内每个位置的密度。结果是一个连续的表面，表示点的强度或密度。

在此代码中，我们首先提取质心的坐标，用作代表每个国家的锚点，并进一步通过GeoDataFrame `gdf_africa` 中的人口估计值进行丰富。使用`scipy.stats`中的`gaussian_kde`函数执行KDE。然后，我们在研究区域上创建一个网格来评估密度函数，并绘制生成的密度表面。非洲国家的边界绘制在密度表面之上，以提供地理背景。

```python
# Library imports
import geopandas as gpd
import numpy as np
from scipy.stats import gaussian_kde
import matplotlib.pyplot as plt

# Extract coordinates of centroids and values for KDE
coordinates = np.vstack([gdf_africa.geometry.centroid.x,
                        gdf_africa.geometry.centroid.y])
values = gdf_africa['pop_est']

# Perform Kernel Density Estimation
kde = gaussian_kde(coordinates, weights=values, bw_method='scott')

# Create grid for evaluation
minx, miny, maxx, maxy = gdf_africa.total_bounds
x, y = np.mgrid[minx:maxx:100j, miny:maxy:100j]
positions = np.vstack([x.ravel(), y.ravel()])

# Evaluate KDE on the grid
density = kde(positions).reshape(x.shape)
```

```python
# Plot KDE result
fig, ax = plt.subplots(1, 1, figsize=(12, 8))
ax.imshow(np.rot90(density), cmap=plt.cm.Reds, extent=[minx, maxx,
                                                    miny, maxy])
gdf_africa.boundary.plot(ax=ax, linewidth=1, edgecolor='black')
ax.set_title('Kernel Density Estimation')
plt.show()
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_234_0.png)

核密度估计（KDE）生成的图像突出了非洲人口密度最高的区域。最深的红色区域代表最高的人口密度，表明人口最集中的热点。相反，较浅的红色区域显示较低的人口密度。这种可视化有助于识别人口强度不同的区域，这对于各种应用非常有用，例如资源分配、城市规划和理解人口分布。基于KDE的估计结果图与**98. 热点分析**之间可能存在的差异，主要可以归因于此处应用的连续空间近似与之前使用的国家级空间单元。

#### 100. 插值方法 - 反距离加权

反距离加权（IDW）是一种流行的空间插值方法，用于根据周围点的已知值估计特定位置的未知值。IDW背后的基本思想是，距离感兴趣位置较近的点对插值的值影响大于距离较远的点。这也与著名的格言——托布勒地理学第一定律有关：“一切事物都与其他事物相关，但近处的事物比远处的事物更相关”。

我们首先导入必要的库，准备数据集，并使用非洲作为通常的示例进行数据准备步骤。然后，我们计算每个国家的人口密度值，并在人口密度列中为几个随机选择的国家引入NaN值。这将模拟现实世界中某些数据可能不可用的情况；因此，我们需要使用分析技术来估计它们的值。我们并排呈现地图可视化，以突出显示缺失值。

然后，我们提出一种IDW方法来近似这些缺失数字的值。我们定义了一个函数`idw_interpolation`，该函数使用`scipy.spatial`模块中的`cKDTree`算法来查找每个数据缺失点的k个最近邻。该函数根据反距离计算权重，为较近的点赋予更高的权重，并对这些权重进行归一化。然后，它将插值计算为已知点的加权平均值。

最后，我们总结结果。我们通过分离已知值和未知值并提取它们的坐标和人口密度来准备数据。执行IDW插值后，将插值分配回GeoDataFrame。我们通过并排绘制原始地图和插值地图来可视化结果，并呈现原始值和插值值之间的相关性分析。

```python
# Library import
import geopandas as gpd
import numpy as np
import matplotlib.pyplot as plt

# Load world countries dataset
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Filter for Africa
gdf_africa = gdf[gdf['continent'] == 'Africa']

gdf_africa['area'] = gdf_africa.geometry.area
gdf_africa['pop_density'] = gdf_africa['pop_est'] / gdf_africa['area']
gdf_africa_missing = gdf_africa.copy()
```

```python
# Simulating missing data, with 4 randomly picked countries
# By introduce missing values
indices_to_replace = np.asarray([57, 78, 48, 65])
gdf_africa_missing.loc[indices_to_replace, 'pop_density'] = np.nan

# Show missing data
vmin = gdf_africa_missing.pop_density.min()
vmax = gdf_africa_missing.pop_density.max()

f, ax = plt.subplots(1, 2, figsize=(10, 5))

gdf_africa.plot(column='pop_density', ax=ax[0], cmap='pink',
                edgecolor='k', vmin=vmin, vmax=vmax, legend=True)

gdf_africa_missing.plot(color='none', ax=ax[1], edgecolor='k')

gdf_africa_missing.plot(column='pop_density', ax=ax[1], cmap='pink',
                edgecolor='k', vmin=vmin, vmax=vmax, legend=True)

ax[0].set_title("Population density - Original",
                fontsize = 12, pad = 12)
ax[1].set_title("Population density - Missing values",
                fontsize = 12, pad = 12)

for aax in ax:
    aax.axis('off')
```

![](img/608af5524dbc02cdeb7718f0e6fa0eb0_236_0.png)

接下来，我们执行IDW插值来估计缺失的人口密度值。

```python
# Importing scipy
from scipy.spatial import cKDTree

# Defining a function to perform the IDW
def idw_interpolation(xi, yi, zi, xi_interp, yi_interp, power=2):
    """
    Perform IDW interpolation.
    xi, yi: Coordinates of known points
    zi: Values of known points
    xi_interp, yi_interp: Coordinates of points to interpolate
    power: Inverse distance power
    """
    tree = cKDTree(np.c_[xi, yi])
    # k nearest neighbors
    distances, idx = tree.query(np.c_[xi_interp, yi_interp], k=8)
    weights = 1 / distances**power
    weights /= weights.sum(axis=1)[:, None]
    zi_interp = np.sum(weights * zi[idx], axis=1)
    return zi_interp

# Prepare data for interpolation
gdf_africa_interpol = gdf_africa_missing.copy()
known = gdf_africa_interpol[gdf_africa_interpol['pop_density'].notna()]
unknown = gdf_africa_interpol[gdf_africa_interpol['pop_density'].isna()]

xi = known.geometry.centroid.x.values
yi = known.geometry.centroid.y.values
zi = known['pop_density'].values

xi_interp = unknown.geometry.centroid.x.values
yi_interp = unknown.geometry.centroid.y.values

# Perform IDW interpolation
zi_interp = idw_interpolation(xi, yi, zi, xi_interp, yi_interp)

# Assign interpolated values back to the GeoDataFrame
gdf_africa_interpol.loc[gdf_africa_interpol['pop_density'].isna(),
                        'pop_density'] = zi_interp
```

```python
# Plot the results
f, ax = plt.subplots(1, 2, figsize=(10, 5))

gdf_africa.plot(column='pop_density', ax=ax[0],
                cmap='pink', edgecolor='k',
                vmin=vmin, vmax=vmax, legend=True)

gdf_africa_interpol.plot(color='none',
                         ax=ax[1], edgecolor='k')

gdf_africa_interpol.plot(column='pop_density', ax=ax[1],
                         cmap='pink', edgecolor='k',
                         vmin=vmin, vmax=vmax, legend=True)

ax[0].set_title("Population density - Original",
                fontsize = 12, pad = 12)
ax[1].set_title("Population density - Interpolated",
                fontsize = 12, pad = 12)

for aax in ax:
    aax.axis('off')
```

#### 101. 空间聚类

空间聚类是一种用于识别空间数据中相似观测组的方法。该技术在环境科学、城市规划和流行病学等多个领域特别有用，它有助于识别空间数据集中的模式和簇。在本示例中，我们将使用两种流行的聚类算法——DBSCAN和K-Means，根据非洲国家的地理质心对其进行聚类。

**DBSCAN**（基于密度的带噪声应用空间聚类）是一种基于密度的聚类算法，它根据区域中点的密度来识别簇。它需要两个参数：epsilon (ε)，定义被视为邻居的两点之间的最大距离；以及形成密集区域所需的最小点数。DBSCAN能有效识别不同形状和大小的簇，并且可以通过将噪声和异常点分类为不属于任何簇的点来处理它们。

另一方面，K-Means是一种基于质心的聚类算法，它将数据划分为k个簇，其中每个簇由其点的均值（质心）表示。该算法通过迭代将每个点分配给最近的簇质心，然后根据更新的簇成员关系重新计算质心。K-Means对于大型数据集效率很高，最适合用于分离良好、呈球形的簇。

在第一个代码块中，我们导入必要的库，包括从`sklearn.cluster`导入`DBSCAN`和`KMeans`，以及用于绘图的`matplotlib.pyplot`。我们还导入`numpy`用于数值运算，以及`geopandas`用于处理空间数据。我们将再次使用最初准备好的非洲国家级数据集。此外，我们计算这些国家的质心并提取其x和y坐标。这些坐标作为我们聚类算法的输入。

我们应用epsilon值为6、最小样本数为3的DBSCAN算法。生成的簇标签被添加到我们的GeoDataFrame中。接下来，我们应用K-Means聚类算法，使用DBSCAN识别的簇数量作为K-Means的簇数。K-Means的簇标签也被添加到我们的GeoDataFrame中。

最后，我们创建一个包含两个子图的绘图，每个子图对应一种聚类方法。我们使用GeoDataFrame的`plot`方法在地图上可视化簇。`cmap`参数指定颜色映射，`set_title`方法为每个子图设置标题。生成的图表显示了DBSCAN和K-Means识别的簇，帮助我们可视化簇的空间分布。

```python
# Import necessary libraries
from sklearn.cluster import DBSCAN, KMeans
import matplotlib.pyplot as plt
import numpy as np
import geopandas as gpd

# Load world countries dataset
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Filter for Africa
gdf_africa = gdf[gdf['continent'] == 'Africa']

# Extract coordinates of centroids for clustering
gdf_africa['centroid_x'] = gdf_africa.geometry.centroid.x
gdf_africa['centroid_y'] = gdf_africa.geometry.centroid.y
coords = np.vstack((gdf_africa.centroid_x, gdf_africa.centroid_y)).T

# DBSCAN Clustering
db = DBSCAN(eps=6, min_samples=3).fit(coords)
gdf_africa['dbscan_cluster'] = db.labels_

# K-Means Clustering
kmeans = KMeans(n_clusters=len(set(db.labels_)),
random_state=42).fit(coords)
gdf_africa['kmeans_cluster'] = kmeans.labels_

# Plot the clusters
fig, ax = plt.subplots(1, 2, figsize=(12, 6))
gdf_africa.plot(column='dbscan_cluster', cmap='tab20', ax=ax[0])
gdf_africa.plot(column='kmeans_cluster', cmap='tab20', ax=ax[1])
ax[0].set_title('DBSCAN Clusters')
ax[1].set_title('K-Means Clusters')
plt.show()
```

左侧的DBSCAN聚类结果显示了几个小而独特的簇，以及大量被分配到同一簇的国家，这表明根据所选参数，许多国家在空间上具有相似性。相比之下，右侧的K-Means聚类结果显示了在非洲更均匀分布的簇，每个簇覆盖更大、连续的区域，这表明与DBSCAN更局部化的聚类相比，K-Means识别的是更广泛的区域相似性。像这样的比较地图有助于我们根据输入数据的特性和具体用例选择合适的聚类方法。

### 空间统计与机器学习总结

在本章中，我们涵盖了基础统计以及一系列针对地理空间数据分析的空间回归模型和机器学习技术。我们从描述性统计开始，以理解空间数据的基本特征，接着使用莫兰指数（Moran's I）和局部莫兰指数（Local Moran's I）统计量来评估全局和局部空间自相关。这些技术帮助我们识别数据中的聚类和离散模式。

然后，我们演示了空间特征生成，基于空间关系创建新属性，这些属性用于后续的回归分析。我们介绍了普通最小二乘（OLS）回归模型，为空间数据回归提供了基线。我们进一步探索了高级空间回归模型，包括空间滞后模型（SLM）、空间误差模型（SEM）和随机森林，以考虑空间依赖性和自相关。本章还比较了不同回归模型的拟合优度指标，指导在不同空间数据场景下选择最合适的模型。

接着，我们使用Getis-Ord Gi*统计量和核密度估计（KDE）探索了热点分析，同时学习了反距离加权（IDW），它提供了一种稳健的空间插值方法。此外，我们介绍了使用DBSCAN和K-Means算法的空间聚类技术，这有助于识别空间数据中相似观测的簇。

通过掌握这些技术，我们现在能够处理复杂的空间数据集，应用高级空间回归模型，并利用机器学习算法进行富有洞察力的地理空间分析和预测。

## 总结

本书的目的是创建一本实用、不尚空谈的Python地理空间数据科学指南，为你提供应对实际项目所需的基本技能和知识。我旨在将其打造为一本恰好包含101个实用技巧和窍门的Python食谱。

撰写本书是一段整合多年在学术界、初创公司和咨询项目中实践经验的旅程——现在将其打包并与你分享。我希望它能激励你更深入地探索地理空间数据科学，并通过你未来的项目做出有影响力的贡献。

在全书中，我涵盖了广泛的主题，分为十章和101个小节，主要里程碑包括：理解如何将地理位置与数据记录关联起来，使用Pandas和GeoPandas进行有效的数据操作和可视化，空间分析的核心领域和技术（如地理编码和空间索引），探索矢量和栅格数据，以及深入探讨空间网络和结合机器学习的地理空间统计等高级主题。

在各小节中，我通过实践示例展示了这些概念的实际应用，重点是如何在各种场景（从城市规划到交通）中使用Python进行地理空间分析。此外，我分享了大量技巧和最佳实践，帮助你编写高效代码、执行准确分析并创建有意义的可视化——从读取数据表到显示最终地图。

为了继续你的学习之旅，可以考虑探索更多资源，例如更高级的书籍（为此，请查看我的[书架](https://example.com/bookshelf)）、在线课程（包括我的课程），并确保在[LinkedIn](https://example.com/linkedin)上加入我的地理空间数据科学社区。

既然你已经掌握了基础知识和技能，就将其付诸实践吧。启动一个新项目，探索新的数据集，并分享你的发现。你的地理空间数据科学之旅才刚刚开始！

**布达佩斯，2024年**
**米兰·亚诺索夫**