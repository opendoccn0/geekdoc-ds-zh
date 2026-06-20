
![](img/cover.jpg)

![封面：《Python 地理计算》，Python 系列丛书，作者：Michael Dorman、Anita Graser、Jakub Nowosad 和 Robin Lovelace，由 CRC 出版社、泰勒弗朗西斯集团出版，地址：博卡拉顿、伦敦、纽约。CRC 出版社是泰勒弗朗西斯集团的商标，该集团是 Informa 旗下企业，也是 Chapman and Hall 图书品牌。](img/cover.jpg)

# Chapman & Hall/CRC Python 系列丛书

关于本系列

Python 已被评为最受欢迎的编程语言，并在教育和工业界得到广泛应用。本系列丛书将为学生和专业人士提供一系列关于 Python 的书籍。丛书中的书目将帮助用户从入门和高级层面学习这门语言，并探索其在数据科学、人工智能和机器学习领域的众多应用。丛书书目还可配合 Jupyter 笔记本进行补充学习。

《Python 统计与数据可视化》
Jesús Rogel-Salazar

《人文学者 Python 入门》
William J.B. Mattingly

《Python 科学计算与人工智能》
Stephen Lynch

《专业 Python 学习 第一卷：基础》
Usharani Bhimavarapu 和 Jude D. Hemanth

《专业 Python 学习 第二卷：进阶》
Usharani Bhimavarapu 和 Jude D. Hemanth

《从开源项目学习高级 Python》
Rongpeng Li

《Python 数据科学基础》
John Mark Shea

《Python 数据挖掘：理论、应用与案例研究》
Di Wu

《Python 简易入门》
Stephen Lynch

《Python 入门：优化、图像与视频处理及机器学习应用》
David Baez-Lopez 和 David Alfredo Báez Villegas

《Python 整洁金融》
Christoph Frey, Christoph Scheuch, Stefan Voigt 和 Patrick Weiss

《Python 定量社会科学入门》
Weiqi Zhang 和 Dmitry Zinoviev

《Python 数学编程》
Julien Guillod

《Python 地理计算》
Michael Dorman, Anita Graser, Jakub Nowosad 和 Robin Lovelace

欲了解本系列更多信息，请访问：[`www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH`](https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH)

封面设计图片：© Michael Dorman

第一版出版于 2025 年

由 CRC 出版社出版
地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及 CRC 出版社
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC 出版社是 Taylor & Francis Group, LLC 的商标*

© 2025 Michael Dorman, Anita Graser, Jakub Nowosad 和 Robin Lovelace

我们已尽合理努力发布可靠的数据和信息，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尝试追溯本出版物中所有复制材料的版权所有者，如果未获得以本形式出版的许可，我们向版权所有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在任何未来的重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或未来发明的，包括影印、缩微胶片和录音）或任何信息存储或检索系统进行转载、复制、传播或利用，且未经出版商书面许可。

如需获得影印或电子使用本作品材料的许可，请访问 [www.copyright.com](https://www.copyright.com) 或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923, 978-750-8400。对于 CCC 上不可用的作品，请联系 mpkbookspermissions@tandf.co.uk

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-032-45891-5 (精装)
ISBN: 978-1-032-46065-9 (平装)
ISBN: 978-1-003-37991-1 (电子书)

DOI: [10.1201/9781003379911](https://doi.org/10.1201/9781003379911)

由 KnowledgeWorks Global Ltd.使用 Latin Modern 字体排版

*出版商注：* 本书由作者提供的可直接印刷的副本编制而成。

献给 Ariel
献给 Marko
献给 Zosia 和 Czesia
献给 Katy 和 Kit

# 前言

**《Python 地理计算》** (`geocompy`) 的编写动机在于，需要一本使用世界上最流行的编程语言处理地理数据的入门资源。本书的一个独特卖点是其连贯且统一地涵盖了*矢量和栅格*地理数据模型，并保持了稳定的学习曲线。我们旨在*最小化意外*，每一节和每一章都建立在前一章的基础上。如果你刚开始使用 Python 处理地理数据，本书是一个绝佳的起点。

关于“GeoPython”的资源很多，但没有一本能满足这种对入门资源的需求，即为未来的工作打下坚实基础。我们希望避免重复造轮子，提供一些填补地理空间自由开源软件（FOSS4G）生态系统中“生态位”的内容。主要特点包括：

1.  做好基本操作
2.  集成矢量和栅格数据集操作
3.  清晰解释书中每一行代码，以最小化意外
4.  提供清晰的示例数据集和有意义的操作，以说明地理研究的应用性质

本书补充并增加了生态系统中其他项目的价值，正如以下*《Python 地理计算》*与相关 GeoPython 书籍的比较所示：

*   *《使用 Python 学习地理空间分析》¹* 和 *《使用 Python 进行地理处理》²* 是该领域的书籍，侧重于使用 GDAL 的低级 Python 接口（如`osgeo`中的`gdal`、`gdalnumeric`和`ogr`包）处理空间数据。这种方法需要编写更多行代码。鉴于`geopandas`和`rasterio`等包的发展，我们相信我们的方法更“Python 化”且更具前瞻性。

*   *《地理数据分析 Python 入门》³*（进行中）旨在提供“Python 中的 GIS”通用介绍，部分内容侧重于 Python 基础、将 Python 与 GIS 结合使用以及案例研究。与这本同样开源并托管在[pythongis.org](http://pythongis.org)的书相比，*《Python 地理计算》*的范围更窄（例如不涵盖空间网络分析），但对栅格数据处理和栅格-矢量互操作性的覆盖更多。

*   *《Python 地理数据科学》⁴* 是一个雄心勃勃的项目，其章节专门讨论高级主题，例如第 4 章关于空间权重的内容相对较早地进入了复杂主题。

*   *《Python 地理空间数据分析》⁵* 介绍了使用 Python 处理地理空间数据的广泛方法，包括专有和开源 GIS 软件的自动化，以及独立的开源 Python 包（这正是我们本书的重点和全面解释的内容）。Geocompy 更短、更简单、更入门，并且同等重要地涵盖了栅格和矢量数据。



本书的另一个独特之处在于它是一个更广泛社区的一部分。*Geocomputation with Python* 是 *Geocomputation with R⁶*（Lovelace, Nowosad, and Muenchow 2019）的姊妹项目，后者是一本关于使用 R 编程语言进行地理数据分析、可视化和建模的书籍，拥有 60 多位贡献者和一个活跃的社区，尤其是在相关的 Discord 群组⁷中。与充满活力的“R-spatial”社区以及其他社区（如 GeoRust 和 JuliaGeo）的联系，为跨开源生态系统的互惠互利创造了诸多机会。

## 先决条件

我们假设读者：

*   熟悉 Python 语言，

*   能够运行 Python 代码并安装 Python 包，并且

*   熟悉用于在 Python 中处理数据的 `numpy` 和 `pandas` 包。

在此基础上，本书将通过专门的第三方包——最重要的是 `geopandas` 和 `rasterio`——介绍在 Python 中处理*空间数据*的主题。

我们还假设读者熟悉地理数据和 GIS 的理论概念，例如坐标系、投影、空间图层文件格式等，这对于理解示例的推理过程是必要的。

## 代码和示例数据

要运行代码示例，你可以下载⁸ GitHub 仓库的 ZIP 文件。在 ZIP 文件中，`ipynb` 目录包含 Jupyter Notebook 格式的章节源文件，`data` 目录包含示例数据文件，`output` 目录包含在代码示例中创建的文件（其中一些也用作其他代码部分的输入）。将它们按如下方式放置在一起以运行代码：

```
 |--   data
|   |--    aut.tif
|   |--    ch.tif
|   |--    coffee data.csv
|   |--    cycle hire.gpkg
|   |--    cycle hire osm.gpkg
|   |--    cycle hire xy.csv
|   |--    dem.tif
|   |--    landsat.tif
|   |--    nlcd.tif
|   |--    nz elev.tif
|   |--    nz.gpkg
|   |--    nz height.gpkg
|   |--    seine.gpkg
|   |--    srtm.tif
|   |--    us states.gpkg
|   |--    world.gpkg
|   |--    world wkt.csv
|   |--    zion.gpkg
|   |__    zion points.gpkg
|--   output
|   |--    cycle hire xy.csv
|   |--    dem agg5.tif
|   |--    dem contour.gpkg
|   |--    dem resample maximum.tif
|   |--    dem resample nearest.tif
|   |--    elev.tif
|   |--    grain.tif
|   |--    map.html
|   |--    ne 10m airports.cpg
|   |--    ne 10m airports.dbf
|   |--    ne 10m airports.prj
|   |--    ne 10m airports.README.html
|   |--    ne 10m airports.shp
|   |--    ne 10m airports.shx
|   |--    ne 10m airports.VERSION.txt
|   |--    ne 10m airports.zip
|   |--    nlcd 4326 2.tif
|   |--    nlcd 4326.tif
|   |--    nlcd modified crs.tif
|   |--    plot geopandas.jpg
|   |--    plot rasterio2.svg
|   |--    plot rasterio.jpg
|   |--    r3.tif
|   |--    r nodata float.tif
|   |--    r nodata int.tif
|   |--    r.tif
|   |--    srtm 32612 aspect.tif
|   |--    srtm 32612 slope.tif
|   |--    srtm 32612.tif
|   |--    srtm masked cropped.tif
|   |--    srtm masked.tif
|   |--    w many features.gpkg
|   |--    w many layers.gpkg
|   |__    world.gpkg
|--  01-spatial-data.ipynb
|--  02-attribute-operations.ipynb
|--  03-spatial-operations.ipynb
|--  04-geometry-operations.ipynb
|--  05-raster-vector.ipynb
|--  06-reproj.ipynb
|--  07-read-write.ipynb
|__  08-mapping.ipynb
```

## 软件

渲染本书时使用的 Python 版本：

```
 3.12.6 (main, Sep 9 2024, 00:00:00)
        [GCC 14.2.1 20240801 (Red Hat 14.2.1-1)]
```

本书中使用的主要包版本：

```
 numpy==2.0.1
pandas==2.2.2
shapely==2.0.5
geopandas==1.0.1
rasterio==1.3.10
matplotlib==3.9.0
rasterstats==0.19.0
```

## 致谢

我们感谢 Robin Lovelace、Jakub Nowosad 和 Jannes Muenchow——*Geocomputation with R*（Robin 和 Jakub 也是本书的作者）的作者，这是一本关于同一主题但使用不同编程语言（R）的书籍。本书的结构、主题和大部分理论讨论都改编自那本早期的出版物。

我们感谢 Python 语言的作者，以及本书中广泛使用的 `numpy`、`pandas`、`shapely`、`geopandas` 和 `rasterio` 包的作者，感谢他们构建了这些出色的工具。

我们感谢 GitHub 用户 Will Deakin、Sean Gillies、Josh Cole、Jt Miclat 和 Zehui Yin（截至撰写本文时；完整列表见 GitHub⁹）在本书开源开发过程中的贡献。

# 作者

**Michael Dorman**，博士，是本-古里安大学内盖夫分校环境、地理信息学和城市规划科学系的程序员和讲师。他与研究人员和学生合作，主要通过 Python、R 和 JavaScript 编程来开发空间分析的计算工作流程，并教授这些科目。

**Anita Graser**，博士，是奥地利技术研究所（AIT）的高级科学家，QGIS PSC 成员和 MovingPandas 的首席开发者。Anita 出版了多本关于 QGIS 的书籍，包括“Learning QGIS”和“QGIS Map Design”，教授 QGIS 的 Python，并撰写了一个受欢迎的空间数据科学博客。

**Jakub Nowosad**，博士，是波兹南亚当·密茨凯维奇大学的副教授，也是明斯特大学的访问科学家。他专注于环境研究中的空间模式分析，将研究与对教育和开放科学原则的奉献相结合。Nowosad 博士致力于开发科学软件，并通过教学和开源贡献促进可获取的知识。

**Robin Lovelace**，博士，是利兹大学交通数据科学教授。他是高影响力应用程序的开发者，旨在实现更数据驱动的交通规划和政策。他在地理数据的数据科学研究和教学方面拥有十年经验，并开发了众多工具以支持更数据驱动的政策，包括屡获殊荣的 Propensity to Cycle Tool，该工具改变了英国战略性主动出行网络规划的实践。

# 1 Python 中的地理数据

DOI: [10.1201/9781003379911-1](https://doi.org/10.1201/9781003379911-1)

## 1.1 引言

本章概述了两种基本的地理数据模型（矢量和栅格），并介绍了用于处理它们的 Python 包。在演示它们在 Python 中的实现之前，我们将介绍每种数据模型背后的理论以及它们所主导的学科。

矢量数据模型（第 1.2 节）用点、线和多边形表示地理实体。这些实体具有离散、明确的边界，这意味着矢量数据集通常具有很高的精度（但不一定是准确性）。另一方面，栅格数据模型（第 1.3 节）将地表划分为大小恒定的单元格。栅格数据集是在线地图中使用的背景图像的基础，自航空摄影和卫星遥感设备出现以来，一直是地理数据的重要来源。栅格将空间特定特征聚合到给定分辨率，这意味着它们在空间上是一致的且可扩展的，有许多全球栅格数据集可用。

使用哪种？答案可能取决于你的应用领域和你可访问的数据集：

*   矢量数据集和方法在社会科学中占主导地位，因为人类聚落和过程（例如交通基础设施）往往具有离散的边界

*   栅格数据集和方法在许多环境科学中占主导地位，因为依赖于遥感数据

Python 对这两种数据模型都有强大的支持。我们将重点介绍用于处理地理矢量数据的 `shapely` 和 `geopandas`，以及用于处理栅格的 `rasterio`。



**shapely** 是一个用于处理单个矢量几何对象的‘低级’包。**geopandas** 是一个用于处理几何列（`GeoSeries` 对象，其内部包含 **shapely** 几何体）和矢量图层（`GeoDataFrame` 对象）的‘高级’包。**geopandas** 生态系统为在 Python 中处理矢量图层提供了一套全面的方法，许多包都建立在它之上。

有几个部分重叠的包可用于处理栅格数据，各有优缺点。在本书中，我们重点关注最突出的一个：**rasterio**，它通过组合一个 **numpy** 数组和一个提供地理元数据（如坐标系）的元数据对象（字典）来表示‘简单’的栅格数据集。**xarray** 是 **rasterio** 的一个显著替代方案，本书未涵盖，它使用原生的 `xarray.Dataset` 和 `xarray.DataArray` 类来有效表示复杂的栅格数据集，例如具有多个波段和元数据的 NetCDF 文件。

在某些领域存在大量重叠，栅格和矢量数据集可以一起使用：例如，生态学家和人口统计学家通常同时使用矢量和栅格数据。此外，可以在两种形式之间进行转换（参见第 5 章）。无论你的工作涉及使用矢量还是栅格数据集，在使用之前了解底层数据模型都是值得的，正如后续章节所讨论的那样。

## 1.2 矢量数据

地理矢量数据模型基于位于坐标参考系（CRS）中的点。点可以代表独立的要素（例如，公交车站的位置），或者它们可以连接在一起形成更复杂的几何图形，如线和多边形。大多数点几何体只包含两个维度（三维 CRS 可能包含一个额外的 *z* 值，通常代表海拔高度）。

在这个系统中，例如，伦敦可以用坐标（−0.1, 51.5）表示。这意味着它的位置在原点以东 −0.1 度，以北 51.5 度。在这种情况下，原点位于地理（‘经纬度’）CRS 中的 0 度经线（位于格林威治的本初子午线）和 0 度纬线（赤道）（图 1.1，左图）。同一点也可以在投影 CRS 中用英国国家网格的‘东向/北向’值（530000, 180000）来近似表示，这意味着伦敦位于该 CRS 原点以东 530 *公里*，以北 180 *公里*（图 1.1，右图）。国家网格原点的位置位于西南半岛以西的海中，确保了英国大部分地点都具有正的东向和北向值。

![左侧是一张显示地理坐标参考系的全球地图，原点位于零度经线和纬线。X 标记了伦敦的位置，而赤道附近的一个圆圈代表原点。右侧是英国的详细地图，显示了投影 CRS。X 再次标记了伦敦，而表示原点的圆圈位于西南半岛以西的海中。](img/fig1_1.jpg)

图 1.1： 矢量（点）数据示意图，其中伦敦的位置（红色 X）相对于原点（蓝色圆圈）表示。左图表示原点位于 0° 经线和纬线的地理 CRS。右图表示原点位于西南半岛以西海中的投影 CRS。

关于 CRS 的更多内容，如第 1.4 节和第 6 章所述，但就本节而言，只需知道坐标由两个数字组成，代表距离原点的距离，通常在 *x* 和 *y* 维度上。

**geopandas**（Bossche 等人，2023）提供了用于地理矢量数据的类，以及一个用于在 Python 中进行可复现地理数据分析的一致命令行接口。它还提供了对三个成熟的地理计算库的接口，这些库是许多地理应用构建的坚实基础：

*   GDAL，用于读取、写入和操作多种地理数据格式，在第 7 章中介绍

*   PROJ，一个强大的坐标系转换库，是第 6 章内容的基础

*   GEOS，一个平面几何引擎，用于在投影 CRS 数据上执行计算缓冲区和质心等操作，在第 4 章中介绍

与这些地理库的紧密集成使得可复现的地理计算成为可能：使用 Python 等高级语言访问这些库的一个优势是，你不需要了解底层组件的复杂性，从而能够专注于方法而不是实现。

### 1.2.1 矢量数据类

在 Python 中处理地理矢量数据的主要类是分层的，这意味着‘矢量图层’类由更简单的‘几何列’和单个‘几何体’组件组成。本节将按顺序介绍它们，从最高级的类开始。对于许多应用，矢量图层类（一个带有几何列的数据框）就足够了。然而，为了某些应用和深入理解，了解矢量地理对象的结构及其组件非常重要。Python 中的三个主要矢量地理数据类是：

*   `GeoDataFrame`，一个表示矢量图层的类，其中几何列（类 `GeoSeries`）是列之一

*   `GeoSeries`，一个用于表示 `GeoDataFrame` 对象中几何列的类

*   `shapely` 几何对象，表示单个几何体，例如 `GeoSeries` 对象中的点或多边形

前两个类（`GeoDataFrame` 和 `GeoSeries`）在 **geopandas** 中定义。第三个类在 **shapely** 包中定义，该包处理单个几何体，是 **geopandas** 包的主要依赖项。

### 1.2.2 矢量图层

最常用的地理矢量数据结构是矢量图层。在 Python 中处理矢量图层有几种方法，从低级包（例如 **osgeo, fiona**）到相对高级的 **geopandas** 包，这是本节的重点。在编写和运行创建和处理地理矢量对象的代码之前，我们需要导入 **geopandas**（按照惯例，为了代码更简洁，导入为 `gpd`）和 **shapely**。

```python
import pandas as pd
import shapely
import geopandas as gpd
```

我们还使用 **pandas** 的 ‘display.max_rows’ 选项将打印的最大行数限制为六行，以节省空间。

```python
pd.set_option('display.max_rows', 6)
```

项目通常从导入现有的矢量图层开始，该图层保存为 GeoPackage（`.gpkg`）文件、ESRI Shapefile（`.shp`）或其他地理文件格式。函数 `gpd.read_file` 将位于 Python 工作目录 `data` 目录中名为 `world.gpkg` 的 GeoPackage 文件导入到名为 `gdf` 的 `GeoDataFrame` 中。

```python
gdf = gpd.read_file('data/world.gpkg')
```

结果是一个类型（类）为 `GeoDataFrame` 的对象，包含 177 行（要素）和 11 列，如下列代码输出所示：

```python
type(gdf)
```

```
geopandas.geodataframe.GeoDataFrame
```

```python
gdf.shape
```

```
(177, 11)
```

`GeoDataFrame` 类是流行的 **pandas** 包（McKinney 2010）中 `DataFrame` 类的扩展。这意味着我们可以将矢量图层中的非空间属性视为表格，并使用普通的，即非空间的，既定函数方法进行处理。例如，可以使用标准的数据框子集方法。下面的代码创建了 `gdf` 数据集的一个子集，仅包含国家名称和几何体。



### 1.2.3 几何列

`GeoSeries`类的几何列是`GeoDataFrame`中的一个核心列。它包含了矢量图层的几何部分，是所有空间操作的基础。可以通过列名访问此列，通常（例如从文件读取时）列名为`'geometry'`，如`gdf['geometry']`。然而，建议使用固定的`.geometry`属性，无论其列名是否为`'geometry'`，该属性都指向几何列。在`gdf`对象中，几何列包含与每个国家关联的`'MultiPolygon'`（多边形）。

```
gdf.geometry
```

```
0      MULTIPOLYGON (((-180 -16.55522,...
1      MULTIPOLYGON (((33.90371 -0.95,...
2      MULTIPOLYGON (((-8.66559 27.656...
                      ...
174    MULTIPOLYGON (((20.59025 41.855...
175    MULTIPOLYGON (((-61.68 10.76, -...
176    MULTIPOLYGON (((30.83385 3.5091...
Name: geometry, Length: 177, dtype: geometry
```

几何列还包含空间参考信息（如果有的话），也可以通过快捷方式`gdf.crs`访问。

```
gdf.geometry.crs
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

许多几何操作，例如计算每个要素的质心、缓冲区或边界框，仅涉及几何部分。因此，在`GeoDataFrame`上应用此类操作，本质上是将其应用于几何列中的`GeoSeries`对象的快捷方式。例如，以下两个命令返回完全相同的结果，即一个包含边界框多边形的`GeoSeries`（使用`.envelope`方法）。

```
gdf.envelope
```

```
0      POLYGON ((-180 -18.28799, 179.9...
1      POLYGON ((29.34 -11.72094, 40.3...
2      POLYGON ((-17.06342 20.99975, -...
                      ...
174    POLYGON ((20.0707 41.84711, 21....
175    POLYGON ((-61.95 10, -60.895 10...
176    POLYGON ((23.88698 3.50917, 35....
Length: 177, dtype: geometry
```

```
gdf.geometry.envelope
```

```
0      POLYGON ((-180 -18.28799, 179.9...
1      POLYGON ((29.34 -11.72094, 40.3...
2      POLYGON ((-17.06342 20.99975, -...
                      ...
174    POLYGON ((20.0707 41.84711, 21....
175    POLYGON ((-61.95 10, -60.895 10...
176    POLYGON ((23.88698 3.50917, 35....
Length: 177, dtype: geometry
```

请注意，`.envelope`以及`geopandas`中其他类似的操作符，如`.centroid`（第 4.2.2 节）、`.buffer`（第 4.2.3 节）或`.convex_hull`，仅返回几何部分（即一个`GeoSeries`），而不是包含原始属性数据的`GeoDataFrame`。如果我们想要后者，可以创建`GeoDataFrame`的副本，然后“覆盖”其几何列（或者，如果我们不需要原始几何列，可以直接覆盖几何列，如`gdf.geometry=gdf.envelope`）。

```
gdf2 = gdf.copy()
gdf2.geometry = gdf.envelope
gdf2
```

|  | name_long | geometry |
| --- | --- | --- |
| 0 | Fiji | POLYGON ((-180 -18.28799, 179.9… |
| 1 | Tanzania | POLYGON ((29.34 -11.72094, 40.3… |
| 2 | Western Sahara | POLYGON ((-17.06342 20.99975, -… |
| … | … | … |
| 174 | Kosovo | POLYGON ((20.0707 41.84711, 21…. |
| 175 | Trinidad and Tobago | POLYGON ((-61.95 10, -60.895 10… |
| 176 | South Sudan | POLYGON ((23.88698 3.50917, 35…. |

几何列的另一个有用属性是几何类型，如下列代码所示。请注意，几何列（因此也是矢量图层）中包含的几何类型不一定对每一行都相同。一个`GeoSeries`中可能包含多种几何类型。因此，`.type`属性返回一个`Series`（其值为`str`类型，即字符串），而不是单个值（也可以使用快捷方式`gdf.geom_type`实现相同功能）。

```
gdf.geometry.type
```

```
0      MultiPolygon
1      MultiPolygon
2      MultiPolygon
           ...
174    MultiPolygon
175    MultiPolygon
176    MultiPolygon
Length: 177, dtype: object
```

要总结几何列中不同几何类型的出现情况，我们可以使用`pandas`的`.value_counts`方法。在本例中，我们看到`gdf`图层仅包含`'MultiPolygon'`几何类型。

```
gdf.geometry.type.value_counts()
```

```
MultiPolygon    177
Name: count, dtype: int64
```

一个`GeoDataFrame`也可以包含多个`GeoSeries`列，如下列代码部分所示。

```
gdf['bbox'] = gdf.envelope
gdf['polygon'] = gdf.geometry
gdf
```

一次只能有一个几何列处于“活动”状态，即在涉及几何的操作（如`.centroid`、`.crs`等）中被访问。要将活动几何列从一个`GeoSeries`列切换到另一个，我们使用`.set_geometry`。图 1.5 和图 1.6 分别展示了激活`'bbox'`和`'polygon'`几何列的`gdf`图层的交互式地图。

```
gdf = gdf.set_geometry('bbox')
gdf.explore()
```

```
gdf = gdf.set_geometry('polygon')
gdf.explore()
```

![一张世界地图显示了不同区域上各种重叠的、大小不一的矩形边界框。地图左上角包含导航控件，左下角有比例尺，显示以公里和英里为单位的距离。地图覆盖了南半球和北半球。](img/fig1_5.jpg)



图 1.5： 切换到世界图层的‘bbox’几何列，并进行绘制

![一张显示所有大洲国家边界的地图。地图左上角包含标准导航控件，左下角有比例尺，以公里和英里显示距离。](img/fig1_6.jpg)

图 1.6： 切换到世界图层的‘polygons’几何列，并进行绘制

### 1.2.4 简单要素标准

几何体是矢量图层的基本构建块。尽管简单要素标准定义了大约 20 种几何类型，但我们将重点关注最常用的七种类型：`POINT`、`LINESTRING`、`POLYGON`、`MULTIPOINT`、`MULTILINESTRING`、`MULTIPOLYGON` 和 `GEOMETRYCOLLECTION`。在 R 的 `sf` 包文档中可以找到一份有用的可能几何类型列表¹。

简单要素几何体可以通过众所周知的二进制（WKB）和众所周知的文本（WKT）编码来表示。WKB 表示通常是计算机易于读取的十六进制字符串，这就是 GIS 软件和空间数据库使用 WKB 来传输和存储几何对象的原因。另一方面，WKT 是简单要素的人类可读文本标记描述。两种格式可以互换，如果我们展示一种，自然会选择 WKT 表示。

每种几何类型的基础是点。点仅仅是二维、三维或四维空间中的一个坐标，如图 1.7 所示。

```
POINT (5 2)
```

![一个填充的小圆圈或点，轮廓颜色较深。](img/fig1_7.jpg)

图 1.7： 一个点几何体（由列表或 WKT 创建）

线串是一系列点，点之间由直线连接（图 1.8）。

```
LINESTRING (1 5, 4 4, 4 1, 2 2, 3 2)
```

![一个由四条相连直线组成的简单几何形状。这些线形成一个开放的、有角度的路径，类似于一个弯曲的形状。](img/fig1_8.jpg)

图 1.8： 一个线串几何体

多边形是一系列点，形成一个封闭的、不相交的环。封闭意味着多边形的第一个点和最后一个点具有相同的坐标（图 1.9）。

```
POLYGON ((1 5, 2 2, 4 1, 4 4, 1 5))
```

![一个带阴影的四边不规则多边形，中心包含一个未填充的较小正方形。](img/fig1_9.jpg)

图 1.9： 一个多边形几何体

到目前为止，我们创建的几何体每个要素只有一个几何实体。然而，简单要素标准允许在单个要素中存在多个几何体，使用每种几何类型的‘multi’版本，如图 1.10、图 1.11 和 图 1.12 所示。

```
MULTIPOINT (5 2, 1 3, 3 4, 3 2)
MULTILINESTRING ((1 5, 4 4, 4 1, 2 2, 3 2), (1 2, 2 4))
MULTIPOLYGON (((1 5, 2 2, 4 1, 4 4, 1 5), (0 2, 1 2, 1 3, 0 3, 0 2)))
```

![四个均匀分布的小点，代表坐标平面上的多个点。这些点以松散的、非线性的方式散布。](img/fig1_10.jpg)

图 1.10： 一个多点几何体

![一组相连的直线形成两个独立的形状。一组线形成一个开放的角状形状，类似于锯齿形，而第二条较短的线位于附近但未连接。](img/fig1_11.jpg)

图 1.11： 一个多线串几何体

![一个带阴影的不规则四边形和一个带阴影的较小正方形。](img/fig1_12.jpg)

图 1.12： 一个多边形几何体

最后，一个几何集合可以包含其他六种类型几何体的任意组合，例如下面所示的多点和线串的组合（图 1.13）。

```
GEOMETRYCOLLECTION (MULTIPOINT (5 2, 1 3, 3 4, 3 2),
                    LINESTRING (1 5, 4 4, 4 1, 2 2, 3 2))
```

![几何形状的组合，包括线和点。有两组独立的线形成开放的形状，其中一组类似于锯齿形，而另一组是一条较短的线。此外，四个填充的单个点散布在线周围。](img/fig1_13.jpg)

图 1.13： 一个‘几何集合’几何体

### 1.2.5 几何体

几何列（`GeoSeries`）中的每个元素都是一个 `shapely` 类的几何对象（Gillies 等人 2007–）。例如，这里通过隐式索引选择了一个特定的几何体（加拿大，`gdf` 几何列中的第 4^(th) 个元素）。

```
gdf.geometry.iloc[3]
```

![一张加拿大的抽象地图，中心区域有阴影，边界大致勾勒出来。](img/ufig1_1.jpg)

我们也可以基于‘name_long’属性选择特定的几何体（即，国家名称等于埃及的 `gdf` 子集中的第 1^(st) 个且唯一的元素）：

```
gdf[gdf['name_long'] == 'Egypt'].geometry.iloc[0]
```

![一张简化的埃及地图轮廓，中心区域有阴影，边界用较深的颜色勾勒。](img/ufig1_2.jpg)

`shapely` 包与简单要素标准兼容（第 1.2.4 节）。因此，支持七种几何类型。以下部分演示了从头开始创建每种类型的 `shapely` 几何体。在第一个示例（‘Point’）中，我们展示了两种创建几何体的输入类型：坐标列表或 WKT 格式的字符串。在其余几何体的示例中，我们使用前一种方法。

从坐标列表创建‘Point’几何体使用 `shapely.Point` 函数，表达式如下（图 1.7）。

```
point = shapely.Point([5, 2])
point
```

或者，我们可以使用 `shapely.from_wkt` 将 WKT 字符串转换为 `shapely` 几何对象。这里是从 WKT 创建相同‘Point’几何体的示例（图 1.7）。

```
point = shapely.from_wkt('POINT (5 2)')
point
```

‘LineString’几何体可以基于坐标元组或列表的列表创建（图 1.8）。

```
linestring = shapely.LineString([(1,5), (4,4), (4,1), (2,2), (3,2)])
linestring
```

创建‘Polygon’几何体类似，但我们的第一个和最后一个坐标必须相同，以确保多边形是封闭的。请注意，在以下示例中，有一个坐标列表定义了多边形的外部轮廓，后面跟着一个坐标列表的列表，定义了多边形中的孔洞（如果有）（图 1.9）。

```
polygon = shapely.Polygon(
    [(1,5), (2,2), (4,1), (4,4), (1,5)], ## 外部
    [[(2,4), (3,4), (3,3), (2,3), (2,4)]] ## 孔洞
)
polygon
```

‘MultiPoint’几何体也是从坐标元组的列表创建的（图 1.10），其中每个元素代表一个点。

```
multipoint = shapely.MultiPoint([(5,2), (1,3), (3,4), (3,2)])
multipoint
```

另一方面，‘MultiLineString’几何体为 MultiLineString 中的每条线有一个坐标列表（图 1.11）。

```
multilinestring = shapely.MultiLineString([
    [(1,5), (4,4), (4,1), (2,2), (3,2)], ## 第 1 个序列
    [(1,2), (2,4)] ## 第 2 个序列，等等
])
multilinestring
```

‘MultiPolygon’几何体（图 1.12）由多边形几何体的列表创建。例如，这里我们创建一个包含两个部分的‘MultiPolygon’，两者都没有孔洞。




### 1.2.5 Shapely 几何对象

```python
multipolygon = shapely.MultiPolygon([
    [[(1,5), (2,2), (4,1), (4,4), (1,5)], []],   ## Polygon 1
    [[(0,2), (1,2), (1,3), (0,3), (0,2)], []]    ## Polygon 2, etc.
])
multipolygon
```

由于所需的输入具有四个层级，更清晰的做法是先使用各自的函数（`shapely.Polygon`）创建单部分的 `Polygon` 几何对象，然后将它们传递给 `shapely.MultiPolygon`（图 1.12）。（同样的技术可用于其他 `shapely.Multi*` 函数。）

```python
multipolygon = shapely.MultiPolygon([
    shapely.Polygon([(1,5), (2,2), (4,1), (4,4), (1,5)]),   ## Polygon 1
    shapely.Polygon([(0,2), (1,2), (1,3), (0,3), (0,2)])    ## Polygon 2, etc.
])
multipolygon
```

最后，`GeometryCollection` 几何对象是一个包含一个或多个其他六种几何类型的列表（图 1.13）：

```python
geometrycollection = shapely.GeometryCollection([multipoint, multilinestring])
geometrycollection
```

`shapely` 几何对象作为矢量数据的原子单元，这意味着没有几何 *集合* 的概念：每个操作接受单个几何对象作为输入，并返回单个几何对象作为输出。（`GeoSeries` 和 `GeoDataFrame` 对象在 **geopandas** 中定义，用于集体处理 `shapely` 几何对象的集合。）例如，以下表达式计算缓冲（参见 第 4.2.3 节）后的 `multipolygon`（使用距离 0.2）与其自身的差异（参见 第 4.2.5 节）（图 1.14）：

```python
multipolygon.buffer(0.2).difference(multipolygon)
```

![显示了一个正方形和一个不规则的四边形，两者都有双轮廓。外线是缓冲区，紧密地跟随每个多边形的形状，创建了每个多边形的稍大版本。](img/fig1_14.jpg)

图 1.14： 缓冲后的 `MultiPolygon` 与其自身的差异

如最后几幅图所示，`shapely` 几何对象会自动评估为几何的小图像（当使用能够显示它的界面时，如 Jupyter Notebook）。要打印 WKT 字符串，我们可以使用 `print` 函数：

```python
print(linestring)
```

```
LINESTRING (1 5, 4 4, 4 1, 2 2, 3 2)
```

最后，需要注意的是，`shapely` 几何对象的原始坐标可以通过组合使用 `.coords`、`.geoms`、`.exterior` 和 `.interiors` 属性（取决于几何类型）来访问。这些访问方法在我们需要为特定任务开发自己的空间运算符时非常有用。例如，以下表达式返回多边形几何外环的所有坐标列表：

```python
list(polygon.exterior.coords)
```

```
[(1.0, 5.0), (2.0, 2.0), (4.0, 1.0), (4.0, 4.0), (1.0, 5.0)]
```

另请参阅 第 4.2.8 节，其中使用了 `.coords`、`.geoms` 和 `.exterior` 将给定的 `shapely` 几何对象转换为不同的类型（例如，`Polygon` 到 `MultiPoint`）。

### 1.2.6 从零开始创建矢量图层

在前面的章节中，我们从一个现有的 GeoPackage 文件中的矢量图层（`GeoDataFrame`）开始，并将其“分解”以提取几何列（`GeoSeries`，第 1.2.3 节）和单独的几何对象（`shapely`，参见 第 1.2.5 节）。在本节中，我们将演示相反的过程，即从 `shapely` 几何对象构建 `GeoDataFrame`，并将其组合成 `GeoSeries`。这将帮助您更好地理解 `GeoDataFrame` 的结构，并且在您需要以编程方式构建简单矢量图层（例如，两个给定点之间的线）时可能会派上用场。

矢量图层由两个主要部分组成：几何对象和非地理属性。图 1.15 展示了如何创建 `GeoDataFrame` 对象——几何对象来自 `GeoSeries` 对象（由 `shapely` 几何对象组成），而属性则取自 `Series` 对象。

![图示了创建 GeoDataFrame 的过程。两个 shapely 几何对象被括号包围。一个标有 g p d dot Geo Series, open and close parenthesis 的箭头从 shapely 几何对象指向 Geo Series Geometry 列，表示转换为 Geo Series。在其下方，三个标有 Series Ordinary column 的框代表额外的数据列。另一个标有 g p d dot Geo Data Frame open and close parentheses 的箭头从这些框指向一个标有 Geo Data Frame Vector layer 的框，表示创建 Geo Data Frame 的最后一步。](img/fig1_15.jpg)

图 1.15： 从零开始创建 `GeoDataFrame`

最终结果，即矢量图层（`GeoDataFrame`）因此是一个层次结构（图 1.16），包含几何列（`GeoSeries`），而几何列又包含几何对象（`shapely`）。每个“内部”组件都可以被访问或“提取”，这有时是必要的，我们将在后面看到。

![Geo Data Frame 包含 Geo Series, geometry 列。结构显示了四列，分别标记为 name, temperature, date 和 geometry。name 列包含值 London 和 Paris。temperature 列列出值 25 和 27，date 列显示两行均为 2017-06-21。geometry 列包含 POINT, open parenthesis, 0.10000 51.50000, close parenthesis 和 POINT, open parenthesis, 2.30000 48.90000, close parenthesis，代表 shapely 几何点。](img/fig1_16.jpg)

图 1.16： `GeoDataFrame` 的结构

非地理属性可以表示要素的名称，以及其他属性，如测量值、分组等。为了说明属性，我们将表示 2023 年 6 月 21 日伦敦 25°C 的温度。此示例包含一个几何对象（坐标）和三个具有三种不同类别的属性（地点名称、温度和日期）。`GeoDataFrame` 类的对象通过将属性（`Series`）与简单要素几何列（`GeoSeries`）组合来表示此类数据。首先，我们创建一个点几何对象，我们从 第 1.2.5 节 知道如何操作（图 1.17）。

```python
lnd_point = shapely.Point(0.1, 51.5)
lnd_point
```

![一个用较深颜色勾勒轮廓的小实心圆代表一个 shapely 点。](img/fig1_17.jpg)

图 1.17： 代表伦敦的 `shapely` 点

接下来，我们创建一个 `GeoSeries`（长度为 1），包含该点和一个 CRS 定义，在本例中为 WGS84（使用其 EPSG 代码 4326 定义）。还要注意，`shapely` 几何对象被放入一个列表中，以说明可以有多个几何对象，而不仅仅是本例中的一个。

```python
lnd_geom = gpd.GeoSeries([lnd_point], crs=4326)
lnd_geom
```

```
0    POINT (0.1 51.5)
dtype: geometry
```

接下来，我们将 `GeoSeries` 与其他属性组合成一个字典。几何列是一个名为 `geometry` 的 `GeoSeries`。其他属性（如果有）可以使用列表或 `Series` 对象定义。这里，为了简单起见，我们使用列表选项来定义三个属性 `name`、`temperature` 和 `date`。再次注意，如果我们创建的图层具有多个要素（即多行），则列表的长度可以 > 1。

```python
lnd_data = {
  'name': ['London'],
  'temperature': [25],
  'date': ['2023-06-21'],
  'geometry': lnd_geom
}
```

最后，可以将字典转换为 `GeoDataFrame` 对象，如下所示。

```python
lnd_layer = gpd.GeoDataFrame(lnd_data)
lnd_layer
```

|  | name | temperature | date | geometry |
| --- | --- | --- | --- | --- |
| 0 | London | 25 | 2023-06-21 | POINT (0.1 51.5) |




刚才发生了什么？首先，坐标被用来创建简单要素几何对象（`shapely`）。其次，该几何对象被转换为带有坐标参考系统的简单要素几何列（`GeoSeries`）。第三，属性与`GeoSeries`合并。这生成了一个名为`lnd_layer`的`GeoDataFrame`对象。

为了说明创建包含多个要素的图层是什么样子，这里有一个示例，我们创建一个包含两个点——伦敦和巴黎——的图层。

```python
lnd_point = shapely.Point(0.1, 51.5)
paris_point = shapely.Point(2.3, 48.9)
towns_geom = gpd.GeoSeries([lnd_point, paris_point], crs=4326)
towns_data = {
  'name': ['London', 'Paris'],
  'temperature': [25, 27],
  'date': ['2013-06-21', '2013-06-21'],
  'geometry': towns_geom
}
towns_layer = gpd.GeoDataFrame(towns_data)
towns_layer
```

|  | name | temperature | date | geometry |
| --- | --- | --- | --- | --- |
| 0 | London | 25 | 2013-06-21 | POINT (0.1 51.5) |
| 1 | Paris | 27 | 2013-06-21 | POINT (2.3 48.9) |

现在，我们能够创建`towns_layer`对象的交互式地图（图 1.18）。为了使点更容易看清，我们自定义了填充颜色和大小（我们在第 8.3 节中详细介绍了`.explore`选项）。

```python
towns_layer.explore(color='red', marker_kwds={'radius': 10})
```

![显示了英格兰南部和法国北部的部分地区，用圆圈突出了两个主要城市伦敦和巴黎的位置。地图显示了带有标签的城市和城镇。导航控件位于左上角，左下角的比例尺以公里和英里显示距离。](img/fig1_18.jpg)

图 1.18： 从头创建的`towns_layer`，使用`.explore`进行可视化

空间（点）图层也可以从包含坐标列的`DataFrame`对象（**pandas**包）创建。为此，我们首先从坐标创建一个`GeoSeries`对象，然后将其与`DataFrame`组合形成`GeoDataFrame`。

```python
towns_table = pd.DataFrame({
   'name': ['London', 'Paris'],
   'temperature': [25, 27],
   'date': ['2017-06-21', '2017-06-21'],
   'x': [0.1, 2.3],
   'y': [51.5, 48.9]
})
towns_geom = gpd.points_from_xy(towns_table['x'], towns_table['y'])
towns_layer = gpd.GeoDataFrame(towns_table, geometry=towns_geom, crs=4326)
```

输出结果与之前的`towns_layer`相同。当我们需要从 CSV 文件读取数据（例如，使用`pd.read_csv`）并希望将生成的`DataFrame`转换为`GeoDataFrame`时，这种方法特别有用（另一个示例见第 3.2.3 节）。

### 1.2.7 派生数值属性

矢量图层有两个基本的派生数值属性：*长度*（`.length`）——适用于线，和*面积*（`.area`）——适用于多边形。面积和长度可以为上述任何数据结构计算，无论是`shapely`几何对象（此时返回值是一个数字），还是`GeoSeries`或`DataFrame`（此时返回值是一个数值`Series`）。

```python
linestring.length
```

```
9.39834563766817
```

```python
multipolygon.area
```

```
8.0
```

```python
gpd.GeoSeries([point, linestring, polygon, multipolygon]).area
```

```
0    0.0
1    0.0
2    6.0
3    8.0
dtype: float64
```

与**geopandas**中的所有数值计算一样，结果假设使用平面坐标参考系统，并以其原生单位返回。这意味着 WGS84（`crs=4326`）中几何体的长度和面积测量值以十进制度返回，这基本上没有意义（要查看警告，请尝试运行`gdf.area`）。

为了获得地理坐标参考系统中数据的有意义的长度和面积测量值，首先需要将几何体转换为适用于感兴趣区域的投影坐标参考系统（见第 6.7 节）。例如，斯洛文尼亚的面积可以在 UTM 33N 区坐标参考系统（`crs=32633`）中计算。结果以*m*²为单位，即 UTM 33N 区坐标参考系统的单位。

```python
gdf[gdf['name_long'] == 'Slovenia'].to_crs(32633).area
```

```
150    1.910410e+10
dtype: float64
```

## 1.3 栅格数据

空间栅格数据模型用连续的单元格网格（通常也称为像素；图 1.19 (A)）来表示世界。该数据模型通常指所谓的规则网格，其中每个单元格具有相同的、恒定的大小——本书将只关注规则网格。然而，还存在其他几种类型的网格，包括旋转、剪切、直线和曲线网格（参见 Pebesma 和 Bivand (2022)的第 1 章或 Tennekes 和 Nowosad (2022)的第 2 章）。

![三个部分标记为 A、B 和 C，展示了栅格数据类型。A 部分显示了一个四行四列的网格，标记为单元格 ID，每个单元格包含从 1 到 16 的数字。B 部分显示了一个 4x4 的网格，标记为单元格值，显示每个单元格内的数值。一些单元格包含 NA，而其他单元格的值范围从 4 到 94。C 部分标记为彩色值，显示了一个 4x4 的方格网格，各种颜色代表不同的单元格值。](img/fig1_19.jpg)

图 1.19： 栅格数据类型：(A) 单元格 ID，(B) 单元格值，(C) 彩色栅格地图

栅格数据模型通常由栅格头文件（或元数据）和表示等间距单元格（通常也称为像素；图 1.19 (A)）的矩阵（包含行和列）组成。栅格头文件定义了坐标参考系统、原点和分辨率。原点（或起点）通常是矩阵左下角的坐标。元数据定义了原点和单元格大小，即分辨率。结合列数和行数，也可以推导出范围。矩阵表示避免了显式存储每个单元格四个角点的坐标（实际上它只存储一个坐标，即原点），而矩形矢量多边形则需要这样做。这一点以及地图代数（第 3.3.2 节）使得栅格处理比矢量数据处理更高效、更快。然而，与矢量数据相比，一个栅格图层的单元格只能容纳一个值。单元格值是数值，代表连续变量或分类变量（图 1.19 (C)）。

栅格地图通常表示连续现象，如高程、温度、人口密度或光谱数据。离散要素，如土壤或土地覆盖类别，也可以在栅格数据模型中表示。栅格数据集的这两种用途在图 1.20 中进行了说明，该图显示了离散要素的边界在栅格数据集中可能变得模糊。根据应用的性质，离散要素的矢量表示可能更合适。

![两个栅格数据类型示例，标记为连续数据和分类数据。连续数据：一张显示高程的栅格地图，颜色渐变从蓝色到红色。蓝色代表较低的高程，约 1500 米，而红色代表较高的高程，约 2500 米。地图显示了颜色之间的平滑过渡，表明高程的逐渐变化。分类数据：一张栅格地图显示各种土地覆盖类型。每种土地覆盖类型由不同的颜色表示。类别包括水体、开发用地、贫瘠地区、森林、灌木丛、草本区域、耕地和湿地。图例指示了每种颜色对应的土地覆盖类型。](img/fig1_20.jpg)

图 1.20： 连续和分类栅格示例



如上所述，在 Python 中处理栅格数据，不像处理矢量图层和`geopandas`那样围绕一个综合性的包来组织。相反，有几个包提供了处理栅格数据的不同方法子集。

在 Python 中处理栅格数据，最著名的两种方法由`rasterio`和`rioxarray`包提供。正如我们稍后将看到的，它们在范围和底层数据模型上有所不同。具体来说，`rasterio`将栅格表示为与一个单独存储空间元数据的对象相关联的`numpy`数组。而`rioxarray`包（`rasterio`的一个封装器）则使用`xarray`的“扩展”数组来表示栅格，这是`numpy`数组的扩展，旨在将轴标签和属性与栅格值数组一起存储在同一个对象中。不太知名的`xarray-spatial`和`geowombat`包也提供了类似的方法。相比之下，`rasterio`更为成熟，但它更底层（这既有优点也有缺点）。

然而，所有上述包都不像`geopandas`那样全面。例如，使用`rasterio`时，可能需要更多的包来完成常见任务，例如区域统计（`rasterstats`包）或计算地形指数（`richdem`包）。

在接下来的两节中，我们将介绍`rasterio`，这是本书后续部分将要使用的栅格相关包。

### 1.3.1 使用 `rasterio`

要使用`rasterio`包，我们首先需要导入它。此外，由于栅格数据存储在`numpy`数组中，我们还需要导入`numpy`包，并使其所有函数可访问，以便进行有效的数据操作。最后，我们导入`rasterio.plot`子模块，以使用其`rasterio.plot.show`函数来快速可视化栅格。

```python
import numpy as np
import rasterio
import rasterio.plot
```

栅格通常从现有文件导入。使用`rasterio`时，导入栅格实际上是一个两步过程：

*   首先，我们使用`rasterio.open`打开一个栅格文件“连接”
*   其次，我们使用`.read`方法从该连接中读取栅格值

这种分离类似于 Python 中用于从文件读取的基本函数，例如`open`和`.readline`用于从文本文件读取。其原理是，我们并不总是希望将文件中的所有信息都读入内存，这对于栅格大小可能大于内存大小的情况尤为重要。因此，第二步（`.read`）是选择性的，这意味着用户可以微调实际读取的值子集（波段、行/列、分辨率等）。例如，我们可能只想读取一个栅格波段，而不是所有波段。

在第一步中，我们将文件路径传递给`rasterio.open`函数，以创建一个`DatasetReader`文件连接，此处命名为`src`。在此示例中，我们使用一个代表锡安国家公园海拔的单波段栅格，存储在`srtm.tif`中。

```python
src = rasterio.open('data/srtm.tif')
src
```

```
<open DatasetReader name='data/srtm.tif' mode='r'>
```

为了对栅格值有一个初步印象，我们可以使用`rasterio.plot.show`函数绘制栅格（图 1.21）：

```python
rasterio.plot.show(src);
```

![一张基本的栅格图，显示了具有颜色渐变的地形特征。该图在垂直和水平轴上分别包含纬度和经度坐标，y 轴范围约为 37.15 至 37.50，x 轴范围从-113.20 至 112.90。](img/fig1_21.jpg)

图 1.21： 栅格的基本绘图，数据来自`rasterio`文件连接

`DatasetReader`包含栅格元数据，即除栅格值之外的所有信息。让我们用`.meta`属性来检查它。

```python
src.meta
```

```
{'driver': 'GTiff',
 'dtype': 'uint16',
 'nodata': 65535.0,
 'width': 465,
 'height': 457,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.0008333333332777796, 0.0, -113.23958321278403,
        0.0, -0.0008333333332777843, 37.512916763165805)}
```

即，它允许我们查看以下属性，我们将在下文及后续章节中详细阐述：

*   `driver`—栅格文件格式（参见第 7.6.2 节）
*   `dtype`—数据类型（参见表 7.2）
*   `nodata`—用作“无数据”标志的值（参见第 7.6.2 节）
*   尺寸：
    *   `width`—列数
    *   `height`—行数
    *   `count`—波段数
*   `crs`—坐标参考系统（参见第 6.3 节）
*   `transform`—栅格仿射变换矩阵

最后一项（即`transform`）值得更多关注。为了在地理空间中定位栅格，除了坐标参考系统外，我们还必须指定栅格的*原点*（*x*[*m**i**n*], *y*[*m**a**x*]）和分辨率（*d**e**l**t**a*[*x*], *d**e**l**t**a*[*y*]）。在变换矩阵表示法中，假设为规则网格，这些数据项存储如下：

```
Affine(delta_x, 0.0, x_min,
       0.0, delta_y, y_max)
```

请注意，按照惯例，栅格 y 轴原点设置为最大值（*y*[*m**a**x*]）而非最小值，因此 y 轴分辨率（*d**e**l**t**a*[*y*]）为负值。换句话说，由于原点位于*左上角*，沿 y 轴的移动是通过负步长（向下）完成的。

在第二步中，使用`DatasetReader`的`.read`方法读取实际的栅格值。重要的是，我们可以读取：

*   所有图层（如`.read()`）
*   通过传递数字索引读取特定图层（如`.read(1)`）
*   通过传递索引列表读取图层子集（如`.read([1,2])`）

请注意，图层索引从 1 开始，这与 Python 中第一个索引为 0 的惯例相反。

`.read`返回的对象是一个`numpy`数组（Harris et al. 2020），具有两个或三个维度：

*   *三个*维度，当读取多个图层时（例如，`.read()`或`.read([1,2])`）。在这种情况下，维度模式为（图层，行，列）
*   *两个*维度，当读取一个特定图层时（例如，`.read(1)`）。在这种情况下，维度模式为（行，列）

让我们使用文件连接对象`src`和`.read`方法，从`srtm.tif`栅格中读取第一个（也是唯一的）图层。

```python
src.read(1)
```

```
array([[1728,   1718, 1715, ..., 2654, 2674, 2685],
       [1737,   1727, 1717, ..., 2649, 2677, 2693],
       [1739,   1734, 1727, ..., 2644, 2672, 2695],
       ...,
       [1326,   1328, 1329, ..., 1777, 1778, 1775],
       [1320,   1323, 1326, ..., 1771, 1770, 1772],
       [1319,   1319, 1322, ..., 1768, 1770, 1772]], dtype=uint16)
```

结果是一个二维`numpy`数组，其中每个值代表对应像素的海拔。

`rasterio`文件连接与其派生属性之间的关系总结在图 1.22 中。文件连接（通过`rasterio.open`创建）提供了对栅格数据两个组成部分的访问：元数据（通过`.meta`属性）和值（通过`.read`方法）。

![图示了使用 rasterio 库从文件连接读取栅格数据以创建地理数据框的过程。](img/fig1_22.jpg) <details id="kfig1_22"><summary>图 1.22 的详细描述</summary>



文件连接通过命令 `src = rasterio.open("data/srtm.tif")` 显示，该命令打开一个名为 `data/srtm.tif` 的数据集。两条箭头从该文件连接分支出来。第一条箭头标记为 `.meta`，指向一个标记为 `dict Metadata` 的框，显示文件元数据，如驱动类型、维度、坐标参考系统和仿射变换矩阵。第二条箭头标记为 `.read()`，指向一个标记为 `ndarray values` 的框，显示一个二维数组，包含与文件中栅格数据对应的高程值。

图 1.22： 一个 `rasterio` 文件连接及其派生组件：元数据和栅格值

### 1.3.2 从零开始创建栅格

在本节中，我们将演示如何从零开始创建栅格。我们将构建两个小栅格 `elev` 和 `grain`，它们将在本书后续示例中使用。与创建矢量图层（参见第 1.2.6 节）不同，在实践中很少需要从零开始创建栅格，因为通过编程方式将栅格与正确的空间范围对齐具有挑战性（GIS 软件中的“地理配准”工具更适合这项工作）。然而，这些示例将有助于更熟悉 `rasterio` 数据结构。

从概念上讲，栅格是一个数组与地理配准信息的组合，后者包括：

*   一个变换矩阵，包含原点和分辨率，从而将像素索引与特定坐标系中的坐标联系起来

*   一个 CRS 定义，指定该坐标系与地球表面的关联（可选）

因此，要创建一个栅格，我们首先需要一个包含值的数组，然后补充地理配准信息。让我们创建数组 `elev` 和 `grain`。`elev` 数组是一个 6 × 6 的数组，包含从 1 到 36 的连续值。可以使用 `numpy` 的 `np.arange` 函数和 `.reshape` 方法按如下方式创建。

```
elev = np.arange(1, 37, dtype=np.uint8).reshape(6, 6)
elev
```

```
array([[ 1,    2,    3,    4,    5,    6],
       [ 7,    8,    9,   10,   11,   12],
       [13,   14,   15,   16,   17,   18],
       [19,   20,   21,   22,   23,   24],
       [25,   26,   27,   28,   29,   30],
       [31,   32,   33,   34,   35,   36]], dtype=uint8)
```

`grain` 数组代表一个分类栅格，值为 0、1、2，分别对应类别“黏土”、“粉砂”和“砂”。我们将使用 `numpy` 的 `np.array` 和 `.reshape` 从特定的像素值排列创建它。

```
v = [
  1, 0,   1,   2,   2,   2,
  0, 2,   0,   0,   2,   1,
  0, 2,   2,   0,   0,   2,
  0, 0,   1,   1,   1,   1,
  1, 1,   1,   2,   1,   1,
  2, 1,   2,   2,   0,   2
]
grain = np.array(v, dtype=np.uint8).reshape(6, 6)
grain
```

```
array([[1,   0,   1,   2,   2,   2],
       [0,   2,   0,   0,   2,   1],
       [0,   2,   2,   0,   0,   2],
       [0,   0,   1,   1,   1,   1],
       [1,   1,   1,   2,   1,   1],
       [2,   1,   2,   2,   0,   2]], dtype=uint8)
```

请注意，在这两种情况下，我们都使用了 `uint8`（8 位无符号整数，即 0-255）数据类型，这足以表示给定栅格的所有可能值（参见表 7.2）。这是实现最小内存占用的推荐方法。

现在缺少的是地理配准信息（参见第 1.3.1 节）。在这种情况下，由于栅格是任意的，我们也设置了一个任意的变换矩阵，其中：

*   原点（`x_min`，`y_max`）位于 -1.5, 1.5

*   栅格分辨率（`delta_x`，`delta_y`）为 0.5, -0.5

我们可以使用 `rasterio.transform.from_origin` 添加此信息，并指定 `west`、`north`、`xsize` 和 `ysize` 参数。生成的变换矩阵对象在此命名为 `new_transform`。

```
new_transform = rasterio.transform.from_origin(
    west=-1.5,
    north=1.5,
    xsize=0.5,
    ysize=0.5
)
new_transform
```

```
Affine(0.5, 0.0, -1.5,
       0.0, -0.5, 1.5)
```

请注意，令人困惑的是，`delta_y`（即 `ysize`）在 `rasterio.transform.from_origin` 中使用正值（0.5）定义，尽管它实际上是负值（-0.5）。

现在可以在其坐标系中绘制栅格，将数组 `elev` 与变换矩阵 `new_transform` 一起传递给 `rasterio.plot.show`（图 1.23）。

```
rasterio.plot.show(elev, transform=new_transform);
```

![一个表示高程值的连续栅格图。该图是一个网格，颜色从顶部的深色渐变到底部的亮色。x 轴和 y 轴范围从负 1.5 到正 1.5，网格线将图划分为若干部分。颜色平滑过渡，表示逐渐的高程变化。](img/fig1_23.jpg)

图 1.23： `elev` 栅格的绘图，一个从零开始创建的连续栅格最小示例

`grain` 栅格可以以相同方式绘制，因为我们将为它使用相同的变换矩阵（图 1.24）。

```
rasterio.plot.show(grain, transform=new_transform);
```

![一个表示不同类别的分类栅格图。该图是一个网格，各种颜色的方块代表不同的类别。x 轴和 y 轴范围从负 1.5 到正 1.5，网格线将图划分为若干部分。每个网格单元填充三种颜色之一：紫色、黄色或蓝绿色，以非连续模式排列。](img/fig1_24.jpg)

图 1.24： `grain` 栅格的绘图，一个从零开始创建的分类栅格最小示例

此时，我们有两个栅格，每个栅格由一个数组和相关的变换矩阵组成。我们可以通过以下方式使用 `rasterio` 处理栅格：

*   在需要实际栅格像素坐标的地方传递变换矩阵（例如上面的函数 `rasterio.plot.show`）

*   记住我们在分析中使用的任何其他图层都处于相同的 CRS

最后，要将栅格导出以进行永久存储，连同空间元数据，我们需要执行以下步骤：

1.  创建一个栅格文件连接（我们在其中设置变换和 CRS，以及其他设置）

2.  将包含栅格值的数组写入连接

3.  关闭连接

如果下面的代码不清楚，请不要担心；与将栅格数据写入文件相关的概念将在第 7.6.2 节中解释。现在，为了完整性，也为了在后续章节中使用这些栅格而无需从头重新创建它们，我们只提供将 `elev` 和 `grain` 栅格导出到输出目录的代码。对于 `elev`，我们使用 `rasterio` 包的 `rasterio.open`、`.write` 和 `.close` 函数及方法按如下方式操作。

```
new_dataset = rasterio.open(
    'output/elev.tif', 'w',
    driver='GTiff',
    height=elev.shape[0],
    width=elev.shape[1],
    count=1,
    dtype=elev.dtype,
    crs=4326,
    transform=new_transform
)
new_dataset.write(elev, 1)
new_dataset.close()
```

请注意，我们（任意地）为 `elev` 栅格设置的 CRS 是 WGS84，根据 EPSG 代码使用 `crs=4326` 定义。

导出 `grain` 栅格的方式相同，唯一的区别是文件名和我们写入连接的数组。

```
new_dataset = rasterio.open(
    'output/grain.tif', 'w',
    driver='GTiff',
    height=grain.shape[0],
    width=grain.shape[1],
    count=1,
    dtype=grain.dtype,
    crs=4326,
    transform=new_transform
)
new_dataset.write(grain, 1)
new_dataset.close()
```



因此，文件 `elev.tif` 和 `grain.tif` 被写入输出目录。我们将在后续示例中使用这些小型栅格文件（例如，第 2.3.1 节）。

请注意，`elev` 和 `grain` 的变换矩阵和维度是相同的。这意味着这些栅格是重叠的，可以合并成一个双波段栅格，用于栅格代数运算（第 3.3.2 节）等。

## 1.4 坐标参考系统

矢量和栅格空间数据类型共享空间数据固有的概念。其中最基本的概念可能是坐标参考系统（CRS），它定义了数据的空间元素如何与地球（或其他天体）表面相关联。CRS 分为地理坐标系和投影坐标系，正如本章开头（第 1.2 节）所介绍的那样。本节将解释每种类型，为第 6 章奠定基础，该章将深入探讨 CRS 的设置、转换和查询。

### 1.4.1 地理坐标系

地理坐标系使用两个值——经度和纬度（参见图 1.26 左侧面板）来确定地球表面的任何位置。经度是相对于本初子午线平面的东西方向角距离，而纬度是相对于赤道平面的南北方向角距离。因此，地理坐标系中的距离不是以米为单位测量的。这具有重要的影响，如第 6 章所示。

在地理坐标系中，球面或椭球面代表地球表面。球面模型假设地球是一个具有给定半径的完美球体——它们具有简单性的优点，但同时不准确：地球不是一个球体！椭球面模型由两个参数定义：赤道半径和极地半径。这些参数是合适的，因为地球是扁平的：赤道半径比极地半径长约 11.5 *公里*。地球也不是一个椭球体，但它比球体更接近真实形状。

椭球体是 CRS 更广泛组成部分——基准面的一部分。它包含使用哪个椭球体以及笛卡尔坐标与地球表面位置之间精确关系的信息。基准面有两种类型——地心基准面（如 `WGS84`）和局部基准面（如 `NAD83`）。你可以在图 1.25 中看到这两种基准面的示例。黑线代表地心基准面，其中心位于地球质心，并非针对特定位置进行优化。在局部基准面（以紫色虚线表示）中，椭球面被平移以与特定位置的表面对齐。这允许在局部 CRS 中考虑地球表面的局部变化，例如大型山脉。这可以在图 1.25 中看到，其中局部基准面拟合到菲律宾地区，但与地球其他大部分表面不匹配。图 1.25 中的两个基准面都置于大地水准面——全球平均海平面模型之上。

![地球大地水准面的三维伪彩色表示。大地水准面表面不平坦，不同的色调表示不同的海拔。在此大地水准面上叠加了两个参考椭球体，一条实线深色线标记为地心基准面，一条虚线标记为局部基准面。地心基准面与地球中心对齐，而局部基准面略有偏移。十字线标记了穿过地球中心的轴。](img/fig1_25.jpg)

图 1.25： 显示在大地水准面（伪彩色，垂直方向放大 10,000 倍）之上的地心和局部大地测量基准面。大地水准面图像改编自 Ince 等人 (2019) 的作品。

### 1.4.2 投影坐标参考系统

所有投影 CRS 都基于上一节描述的地理 CRS，并依赖地图投影将地球的三维表面转换为投影 CRS 中的东向和北向（x 和 y）值。投影 CRS 基于隐式平坦表面上的笛卡尔坐标（参见图 1.26 右侧面板）。它们有一个原点、x 和 y 轴，以及线性测量单位，例如米。

![左侧地图标记为 Geographic, WGS 84，使用纬度和经度坐标显示一个区域。x 轴范围从 -113.2 到 -112.9，y 轴从 37.15 到 37.50，网格线标记地理坐标的度数。右侧地图标记为 Projected, NAD 83, UTM zone 12 N，使用投影坐标系显示同一区域。x 轴范围从 310,000 到 330,000 米，y 轴从 4.115 到 4.155 百万米，网格线标记以米为单位的值。](img/fig1_26.jpg)

图 1.26： 矢量图层的坐标参考系统（CRS）示例

这种转换不可避免地会引入一些变形。因此，地球表面的某些属性在此过程中会失真，例如面积、方向、距离和形状。投影坐标系只能保留其中一到两种属性。投影通常根据其保留的属性命名：等积投影保留面积，等角投影保留方向，等距投影保留距离，正形投影保留局部形状。

投影类型主要有三组：圆锥投影、圆柱投影和方位投影（平面投影）。在圆锥投影中，地球表面沿单条切线或两条切线投影到圆锥上。在此投影中，沿切线的变形最小，并随着与这些线的距离增加而增大。因此，它最适合中纬度地区的地图。圆柱投影将表面映射到圆柱上。这种投影也可以通过沿单条切线或两条切线接触地球表面来创建。圆柱投影最常用于绘制整个世界的地图。方位投影将数据投影到与地球在一点或沿一条切线接触的平面上。它通常用于绘制极地地区的地图。

### 1.4.3 Python 中的 CRS

与大多数开源地理空间软件一样，`geopandas` 和 `rasterio` 包使用 PROJ 软件进行 CRS 定义和计算。`pyproj` 包是 PROJ 的低级接口。使用其函数，例如 `get_codes` 和 `from_epsg`，我们可以检查 PROJ 支持的投影列表。

```python
import pyproj
epsg_codes = pyproj.get_codes('EPSG', 'CRS') ## Supported EPSG codes
epsg_codes[:5] ## Print first five supported EPSG codes
```

```
['10150', '10151', '10156', '10157', '10158']
```

```python
pyproj.CRS.from_epsg(4326)   ## Printout of WGS84 CRS (EPSG:4326)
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

关于不同投影、其类型、属性和适用性的快速摘要可以在 [`www.geo-projections.com/`](https://www.geo-projections.com/) 找到。我们将在第 6 章 中扩展 CRS 并解释如何从一个 CRS 投影到另一个 CRS。但是，目前只需知道：

*   坐标系是地理对象的关键组成部分

*   了解你的数据使用的是哪种 CRS，以及它是地理坐标系（经度/纬度）还是投影坐标系（通常以米为单位），这很重要，并且会影响 Python 如何处理空间和几何操作



*   `geopandas`（矢量图层或几何列）和`rasterio`（栅格）对象的 CRS 可以通过`.crs`属性查询。

以下是对最后一点的演示，我们导入一个矢量图层，并使用`.crs`属性确定其 CRS（本例中为投影 CRS，即 UTM Zone 12）。

```
zion = gpd.read_file('data/zion.gpkg')
zion.crs
```

```
<Bound CRS: PROJCS["UTM Zone 12, Northern Hemisphere",GEOGCS[" ...>
Name: UTM Zone 12, Northern Hemisphere
Axis Info [cartesian]:
- [east]: Easting (Meter)
- [north]: Northing (Meter)
Area of Use:
- undefined
Coordinate Operation:
- name: Transformation from GRS 1980(IUGG, 1980) to WGS84
- method: Position Vector transformation (geog2D domain)
Datum: unknown
- Ellipsoid: GRS80
- Prime Meridian: Greenwich
Source CRS: UTM Zone 12, Northern Hemisphere
```

我们还可以通过在两种 CRS 中绘制`zion`数据来说明地理 CRS 和投影 CRS 之间的区别（图 1.26）。注意，我们使用`matplotlib`的`.grid`方法在绘图上绘制网格线。

```
# WGS84
zion.to_crs(4326).plot(edgecolor='black', color='lightgrey').grid()
# NAD83 / UTM zone 12N
zion.plot(edgecolor='black', color='lightgrey').grid();
```

我们将在第 6 章中详细讨论从一个 CRS 到另一个 CRS 的重投影（上述代码段中的`.to_crs`）。

## 1.5 单位

CRS 的一个重要特征是它们包含关于空间单位的信息。显然，了解房屋的测量单位是英尺还是米至关重要，地图也是如此。在地图上添加比例尺或其他距离指示器以展示页面或屏幕上的距离与地面距离之间的关系，是一种良好的制图实践。同样，用户需要了解几何坐标的单位，以确保后续计算在正确的上下文中进行。

`geopandas`和`rasterio`中的 Python 空间数据结构不原生支持测量单位的概念。矢量图层或栅格的坐标是简单的数字，指向一个任意平面。例如，根据`srtm.tif`的`.transform`矩阵，我们可以看到栅格分辨率为 0.000833，其 CRS 为 WGS84（EPSG: 4326）：

```
src.meta
```

```
{'driver': 'GTiff',
 'dtype': 'uint16',
 'nodata': 65535.0,
 'width': 465,
 'height': 457,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.0008333333332777796, 0.0, -113.23958321278403,
        0.0, -0.0008333333332777843, 37.512916763165805)}
```

您可能已经知道 WGS84 坐标系（EPSG:4326）的单位是十进制度。然而，该信息并未在任何数值计算中考虑，这意味着缓冲区等操作可能以度为单位返回结果，这在大多数情况下是不合适的。

因此，您应该始终注意数据集的 CRS 及其使用的单位。通常，在地理 CRS 中是十进制度，在投影 CRS 中是`*m*`，但也有例外。几何计算（如长度、面积或距离）以 CRS 的相同单位（如`*m*`或`*m*²`）返回简单的数字。用户需要确定结果的单位并相应地处理结果。例如，如果面积输出是以`*m*²`为单位，而我们需要以`*k**m*²`为单位的结果，则需要将结果除以 1000²。

# 2 属性数据操作

DOI: [10.1201/9781003379911-2](https://doi.org/10.1201/9781003379911-2)

## 先决条件

本章需要导入以下包：

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import geopandas as gpd
import rasterio
```

它还依赖于以下数据文件：

```
world = gpd.read_file('data/world.gpkg')
src_elev = rasterio.open('output/elev.tif')
src_grain = rasterio.open('output/grain.tif')
src_multi_rast = rasterio.open('data/landsat.tif')
```

## 2.1 简介

属性数据是与地理（几何）数据相关的非空间信息。一个公交车站提供了一个简单的例子：其位置通常由经纬度坐标（几何数据）表示，此外还有其名称。例如，伦敦的一个公交车站的坐标是经度-0.098 度，纬度 51.495 度，可以使用第 1 章中描述的简单要素表示法表示为`POINT (-0.098 51.495)`。属性，如公交车站的名称，是本章的主题。

属性的另一个例子是栅格数据中特定网格单元的高程值。与矢量数据模型不同，栅格数据模型间接存储网格单元的坐标，这意味着属性和空间信息之间的区别不那么清晰。考虑栅格矩阵中第 3 行第 4 列的像素：其空间位置由其在矩阵中的索引定义。在这种情况下，我们需要从原点沿 x 方向（通常是地图上的东/右）移动四个单元格，沿 y 方向（通常是南/下）移动三个单元格。栅格的分辨率也很重要，因为它定义了每个 x 和 y 步长的距离。分辨率和原点存储在栅格的元数据（头文件）中，这是栅格数据集的重要组成部分，它指定了像素如何与地理坐标相关（另见第 3 章）。

本章教授如何根据属性操作地理对象，例如矢量数据集中公交车站的名称和栅格数据集中像素的高程。对于矢量数据，这意味着诸如子集和聚合等技术（见第 2.2.1 节和第 2.2.2 节）。此外，第 2.2.3 节和第 2.2.4 节演示了如何使用共享 ID 将数据连接到简单要素对象以及如何创建新变量。这些操作中的每一个都有一个空间等价物：例如，用于使用布尔 Series 对（Geo）DataFrame 进行子集的`[]`运算符，既适用于基于属性的子集，也适用于使用`.intersects`等方法导出的空间关系；您还可以使用空间连接在两个地理数据集中连接属性。这是个好消息：本章开发的技能是可交叉转移的。第 3 章将此处介绍的方法扩展到空间世界。

在下一节深入探讨各种类型的矢量属性操作之后，第 2.3.1 节介绍了栅格属性数据操作，演示了如何从一个或多个图层中提取单元格值（栅格子集）。第 2.3.2 节概述了可用于汇总整个栅格数据集的“全局”栅格操作。

## 2.2 矢量属性操作

如第 1.2.2 节所述，矢量图层（`geopandas`包中的`GeoDataFrame`）基本上是扩展表（`pandas`包中的`DataFrame`），唯一的区别是几何列和类。因此，`pandas`包中所有普通的表相关操作也适用于`geopandas`矢量图层，如下所示。

### 2.2.1 矢量属性子集

`pandas`支持多种子集接口，尽管最推荐的是`.loc`（使用`pandas`索引）和`.iloc`（使用（隐式）`numpy`风格的数字索引）。

在这两种情况下，方法后面跟着方括号和两个由逗号分隔的索引。每个索引可以是：

*   一个特定值，如`1`

*   一个列表，如`[0,2,4]`

*   一个切片，如`0:3`

*   `:`——表示“所有”索引，如`[:]`



此规则的一个例外是使用列表选择列，我们采用更简短的表示法，例如 `df[['a','b']]`，而非 `df.loc[:, ['a','b']]`，以从 `df` 中选择列 `'a'` 和 `'b'`。

以下是子集化世界国家地理数据框（图 1.2）的几个示例。首先，我们按位置子集化行。在第一个示例中，我们使用 `[0:3,:]`，意为“第 1、2、3 行，所有列”。请记住，Python 中的索引从 0 开始，且切片包含起始值但不包含结束值；因此，`0:3` 表示索引 0、1、2，即本例中的前三行。

```
 world.iloc[0:3, :]
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | 8222.253784 | MULTIPOLYGON (((-180 -16.55522,… |
| 1 | TZ | Tanzania | … | 2402.099404 | MULTIPOLYGON (((33.90371 -0.95,… |
| 2 | EH | Western Sahara | … | NaN | MULTIPOLYGON (((-8.66559 27.656… |

按位置子集化列需要指定我们希望保留所有行（`:`），然后指定要保留的列的索引。

```
 world.iloc[:, 0:3]
```

|  | iso_a2 | name_long | continent |
| --- | --- | --- | --- |
| 0 | FJ | Fiji | Oceania |
| 1 | TZ | Tanzania | Africa |
| 2 | EH | Western Sahara | Africa |
| … | … | … | … |
| 174 | XK | Kosovo | Europe |
| 175 | TT | Trinidad and Tobago | North America |
| 176 | SS | South Sudan | Africa |

要按位置子集化行和列，我们需要同时指定行和列的索引，并用逗号分隔。

```
 world.iloc[0:3, 0:3]
```

|  | iso_a2 | name_long | continent |
| --- | --- | --- | --- |
| 0 | FJ | Fiji | Oceania |
| 1 | TZ | Tanzania | Africa |
| 2 | EH | Western Sahara | Africa |

按名称子集化列不使用 `.iloc` 方法，而是需要在 `.loc` 中指定列名，或直接使用双括号 `[[` 表示法。

```
 world[['name_long', 'geometry']]
```

|  | name_long | geometry |
| --- | --- | --- |
| 0 | Fiji | MULTIPOLYGON (((-180 -16.55522,… |
| 1 | Tanzania | MULTIPOLYGON (((33.90371 -0.95,… |
| 2 | Western Sahara | MULTIPOLYGON (((-8.66559 27.656… |
| … | … | … |
| 174 | Kosovo | MULTIPOLYGON (((20.59025 41.855… |
| 175 | Trinidad and Tobago | MULTIPOLYGON (((-61.68 10.76, -… |
| 176 | South Sudan | MULTIPOLYGON (((30.83385 3.5091… |

要选择多个连续的列，我们可以使用 `:`（切片）表示法，例如 `world.loc[:, 'name_long':'pop']`，它选择从 `name_long` 到 `pop`（包含）的所有列。

```
 world.loc[:, 'name_long':'pop']
```

|  | name_long | continent | … | area_km2 | pop |
| --- | --- | --- | --- | --- | --- |
| 0 | Fiji | Oceania | … | 19289.970733 | 885806.0 |
| 1 | Tanzania | Africa | … | 932745.792357 | 52234869.0 |
| 2 | Western Sahara | Africa | … | 96270.601041 | NaN |
| … | … | … | … | … | … |
| 174 | Kosovo | Europe | … | 11230.261672 | 1821800.0 |
| 175 | Trinidad and Tobago | North America | … | 7737.809855 | 1354493.0 |
| 176 | South Sudan | Africa | … | 624909.099086 | 11530971.0 |

删除行或列使用 `.drop` 方法。我们可以通过指定其 ID 来删除特定行，例如，在以下示例中删除第 2、3 和 5 行。

```
 world.drop([2, 3, 5])
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | 8222.253784 | MULTIPOLYGON (((-180 -16.55522,… |
| 1 | TZ | Tanzania | … | 2402.099404 | MULTIPOLYGON (((33.90371 -0.95,… |
| 4 | US | United States | … | 51921.984639 | MULTIPOLYGON (((-171.73166 63.7… |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | 8698.291559 | MULTIPOLYGON (((20.59025 41.855… |
| 175 | TT | Trinidad and Tobago | … | 31181.821196 | MULTIPOLYGON (((-61.68 10.76, -… |
| 176 | SS | South Sudan | … | 1935.879400 | MULTIPOLYGON (((30.83385 3.5091… |

要删除特定列，我们需要添加一个额外的参数 `axis=1`（即列）。

```
 world.drop(['name_long', 'continent'], axis=1)
```

|  | iso_a2 | region_un | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Oceania | … | 8222.253784 | MULTIPOLYGON (((-180 -16.55522,… |
| 1 | TZ | Africa | … | 2402.099404 | MULTIPOLYGON (((33.90371 -0.95,… |
| 2 | EH | Africa | … | NaN | MULTIPOLYGON (((-8.66559 27.656… |
| … | … | … | … | … | … |
| 174 | XK | Europe | … | 8698.291559 | MULTIPOLYGON (((20.59025 41.855… |
| 175 | TT | Americas | … | 31181.821196 | MULTIPOLYGON (((-61.68 10.76, -… |
| 176 | SS | Africa | … | 1935.879400 | MULTIPOLYGON (((30.83385 3.5091… |

我们也可以使用 `.rename` 方法重命名列，其中我们向 `columns` 参数传递一个字典，其项的形式为 `old_name:new_name`。

```
 world[['name_long', 'pop']].rename(columns={'pop': 'population'})
```

|  | name_long | population |
| --- | --- | --- |
| 0 | Fiji | 885806.0 |
| 1 | Tanzania | 52234869.0 |
| 2 | Western Sahara | NaN |
| … | … | … |
| 174 | Kosovo | 1821800.0 |
| 175 | Trinidad and Tobago | 1354493.0 |
| 176 | South Sudan | 11530971.0 |

标准的 `numpy` 比较运算符（表 2.1）可用于 `pandas`/`geopandas` 的布尔子集化。

表 2.1： 返回布尔值（`True`/`False`）的比较运算符。

| 符号 | 名称 |
| --- | --- |
| `==` | 等于 |
| `!=` | 不等于 |
| `>`, `<` | 大于/小于 |
| `>=`, `<=` | 大于等于/小于等于 |
| `&`, `|`, `~` | 逻辑运算符：与、或、非 |

以下示例演示了通过创建一个名为 `small_countries` 的新地理数据框对象来使用逻辑向量进行子集化，该对象仅包含 `world` 对象中表面积小于 10,000 *km²* 的国家和其他领土。第一步是创建一个逻辑向量（一个 `Series` 对象），对于面积小于 10,000 *km²* 的国家为 `True`，否则为 `False`。然后，我们使用此向量对 `world` 数据集进行子集化，返回一个仅包含小国家的新地理数据框对象。

```
 idx_small = world['area_km2'] < 10000   ## a logical 'Series'
small_countries = world[idx_small]
small_countries
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 45 | PR | Puerto Rico | … | 35066.046376 | MULTIPOLYGON (((-66.28243 18.51… |
| 79 | PS | Palestine | … | 4319.528283 | MULTIPOLYGON (((35.39756 31.489… |
| 89 | VU | Vanuatu | … | 2892.341604 | MULTIPOLYGON (((166.79316 -15.6… |
| … | … | … | … | … | … |
| 160 | None | Northern Cyprus | … | NaN | MULTIPOLYGON (((32.73178 35.140… |
| 161 | CY | Cyprus | … | 29786.365653 | MULTIPOLYGON (((32.73178 35.140… |
| 175 | TT | Trinidad and Tobago | … | 31181.821196 | MULTIPOLYGON (((-61.68 10.76, -… |

一个更简洁的命令，通过将两个步骤合并为一个来省略中间对象，生成相同的结果。

```
 small_countries = world[world['area_km2'] < 10000]
small_countries
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 45 | PR | Puerto Rico | … | 35066.046376 | MULTIPOLYGON (((-66.28243 18.51… |
| 79 | PS | Palestine | … | 4319.528283 | MULTIPOLYGON (((35.39756 31.489… |
| 89 | VU | Vanuatu | … | 2892.341604 | MULTIPOLYGON (((166.79316 -15.6… |
| … | … | … | … | … | … |
| 160 | None | Northern Cyprus | … | NaN | MULTIPOLYGON (((32.73178 35.140… |
| 161 | CY | Cyprus | … | 29786.365653 | MULTIPOLYGON (((32.73178 35.140… |
| 175 | TT | Trinidad and Tobago | … | 31181.821196 | MULTIPOLYGON (((-61.68 10.76, -… |

我们也可以使用逻辑运算符组合索引，例如 `&`（与）、`|`（或）和 `~`（非）。

```
 idx_small = world['area_km2'] < 10000
idx_asia = world['continent'] == 'Asia'
world.loc[idx_small & idx_asia, ['name_long', 'continent', 'area_km2']]
```

|  | name_long | continent | area_km2 |
| --- | --- | --- | --- |
| 79 | Palestine | Asia | 5037.103826 |
| 160 | Northern Cyprus | Asia | 3786.364506 |



| 161 | 塞浦路斯 | 亚洲 | 6207.006191 |

上述各种方法可以链接起来，用于任何包含多个子集步骤的组合。例如，以下代码仅选择亚洲的国家，只保留 `name_long` 和 `continent` 列，然后选择前五行。

```
 world[world['continent'] == 'Asia'] \
    .loc[:, ['name_long', 'continent']]   \
    .iloc[0:5, :]
```

|  | name_long | continent |

| --- | --- | --- |

| 5 | 哈萨克斯坦 | 亚洲 |

| 6 | 乌兹别克斯坦 | 亚洲 |

| 8 | 印度尼西亚 | 亚洲 |

| 24 | 东帝汶 | 亚洲 |

| 76 | 以色列 | 亚洲 |

逻辑运算符 `&`、`|` 和 `~`（表 2.1）可用于组合多个条件。例如，以下是所有位于北美洲或南美洲的国家。请记住，每个条件周围的括号（此处以及使用其他运算符的类似情况）至关重要；否则，由于 Python 的优先级规则¹，`|` 运算符会在 `==` 之前执行，从而导致错误。

```
 world[
        (world['continent'] == 'North America') |
        (world['continent'] == 'South America')
    ] \
    .loc[:, ['name_long', 'continent']]
```

|  | name_long | continent |

| --- | --- | --- |

| 3 | 加拿大 | 北美洲 |

| 4 | 美国 | 北美洲 |

| 9 | 阿根廷 | 南美洲 |

| … | … | … |

| 47 | 古巴 | 北美洲 |

| 156 | 巴拉圭 | 南美洲 |

| 175 | 特立尼达和多巴哥 | 北美洲 |

然而，具体来说，将多个与 `==` 结合的比较表达式与 `|` 组合的表达式，可以替换为 `.isin` 方法和一个要比较的值列表。`.isin` 的优势在于代码更简洁、易于管理，尤其是在比较数量较多时。例如，以下表达式与上面的结果相同。

```
 world[world['continent'].isin(['North America', 'South America'])]   \
    .loc[:, ['name_long', 'continent']]
```

|  | name_long | continent |

| --- | --- | --- |

| 3 | 加拿大 | 北美洲 |

| 4 | 美国 | 北美洲 |

| 9 | 阿根廷 | 南美洲 |

| … | … | … |

| 47 | 古巴 | 北美洲 |

| 156 | 巴拉圭 | 南美洲 |

| 175 | 特立尼达和多巴哥 | 北美洲 |

### 2.2.2 向量属性聚合

聚合涉及根据一个或多个*分组变量*（通常是列中的值；地理聚合在第 3.2.5 节中介绍）来汇总数据。这种基于属性的聚合的一个经典例子是根据国家级数据（每个国家一行）计算每个大洲的人数。`world` 数据集包含必要的要素：`pop` 和 `continent` 列，分别是目标变量和分组变量。目标是找到每个大洲的国家人口总和 `sum()`，从而得到一个更小的表格或矢量图层（大洲）。由于聚合是一种数据缩减形式，因此在处理大型数据集时，它可以是一个有用的早期步骤。

基于属性的聚合可以使用 `.groupby` 和 `.sum`（`pandas` 包）的组合来实现，前者按分组变量对数据进行分组，后者计算指定列的总和。`.reset_index` 方法将分组变量移至普通列，而不是索引（默认值），这通常是我们想要做的。

```
 world_agg1 = world.groupby('continent')[['pop']].sum().reset_index()
world_agg1
```

|  | continent | pop |

| --- | --- | --- |

| 0 | 非洲 | 1.154947e+09 |

| 1 | 南极洲 | 0.000000e+00 |

| 2 | 亚洲 | 4.311408e+09 |

| … | … | … |

| 5 | 大洋洲 | 3.775783e+07 |

| 6 | 七大洋（开放海洋） | 0.000000e+00 |

| 7 | 南美洲 | 4.120608e+08 |

在这种情况下，结果是一个（非空间）表，有八行，每行对应 `continent` 中的一个唯一值，以及两列，报告每个大洲的名称和人口。

如果我们想在聚合结果中包含几何信息，可以使用 `.dissolve` 方法。这样，除了汇总的人口外，我们还可以获得每个大洲的关联几何信息，即所有国家的并集。请注意，我们使用 `by` 参数来选择用于分组的列，使用 `aggfunc` 参数来选择非几何列的聚合函数。同样，请注意，`.reset_index` 方法（此处以及本书其他地方）用于将 `pandas` 和 `geopandas` 的行*索引*（在分组操作（如 `.dissolve`）中为分组变量自动创建）“转回”普通列，这在本书的范围内更合适。

```
 world_agg2 = world[['continent', 'pop', 'geometry']] \
    .dissolve(by='continent', aggfunc='sum') \
    .reset_index()
world_agg2
```

|  | continent | geometry | pop |

| --- | --- | --- | --- |

| 0 | 非洲 | MULTIPOLYGON (((-11.43878 6.785… | 1.154947e+09 |

| 1 | 南极洲 | MULTIPOLYGON (((-61.13898 -79.9… | 0.000000e+00 |

| 2 | 亚洲 | MULTIPOLYGON (((48.67923 14.003… | 4.311408e+09 |

| … | … | … | … |

| 5 | 大洋洲 | MULTIPOLYGON (((147.91405 -43.2… | 3.775783e+07 |

| 6 | 七大洋（开放海洋） | POLYGON ((68.935 -48.625, 68.86… | 0.000000e+00 |

| 7 | 南美洲 | MULTIPOLYGON (((-68.63999 -55.5… | 4.120608e+08 |

在这种情况下，生成的 `world_agg2` 对象是一个 GeoDataFrame，包含 8 个要素，代表世界各大洲，我们可以绘制它（图 2.1）。此处使用 `plt.subplots` 函数来控制绘图尺寸（使绘图更宽更窄）（参见第 8.2.2 节）。

```
 fig, ax = plt.subplots(figsize=(6, 3))
world_agg2.plot(column='pop', edgecolor='black', legend=True, ax=ax);
```

![一张世界地图，显示各大洲根据其总人口进行颜色编码。使用颜色渐变来表示人口范围，右侧的图例显示从 0 到超过 40 亿的值。非洲的人口在 10 亿到 20 亿之间。亚洲的人口超过 40 亿。北美洲、南美洲、欧洲和澳大利亚的人口较少。地图使用经纬线显示地理位置。x 轴范围从负 150 到 150，y 轴范围从负 50 到 50。](img/fig2_1.jpg)

图 2.1： 具有总人口的大洲

`.dissolve` 中 `aggfunc` 参数的其他选项包括 `'first'`、`'last'`、`'min'`、`'max'`、`'sum'`、`'mean'`、`'median'`。此外，我们还可以在此处传递自定义函数。

作为一个更复杂的例子，以下代码展示了如何计算每个大洲的总人口、面积和国家数量。这是通过向 `aggfunc` 参数传递一个字典来完成的，其中键是列名，值是聚合函数。结果是一个 GeoDataFrame 对象，有 8 行（每个大洲一行）和 4 列（一列用于大洲名称，三列用于三个聚合属性）。`rename` 方法用于将 `'name_long'` 列重命名为 `'n'`，因为它现在表示名称的数量（即国家数量）而不是它们的名称。

```
 world_agg3 = world.dissolve(
    by='continent',
    aggfunc={
        'name_long': 'count',
        'pop': 'sum',
        'area_km2': 'sum'
    }).rename(columns={'name_long': 'n'}).reset_index()
world_agg3
```

|  | continent | geometry | n | pop | area_km2 |

| --- | --- | --- | --- | --- | --- |

| 0 | 非洲 | MULTIPOLYGON (((-11.43878 6.785… | 51 | 1.154947e+09 | 2.994620e+07 |

| 1 | 南极洲 | MULTIPOLYGON (((-61.13898 -79.9… | 1 | 0.000000e+00 | 1.233596e+07 |

| 2 | 亚洲 | MULTIPOLYGON (((48.67923 14.003… | 47 | 4.311408e+09 | 3.125246e+07 |

| … | … | … | … | … | … |

| 5 | 大洋洲 | MULTIPOLYGON (((147.91405 -43.2… | 7 | 3.775783e+07 | 8.504489e+06 |

| 6 | 七大洋（开放海洋） | POLYGON ((68.935 -48.625, 68.86… | 1 | 0.000000e+00 | 1.160257e+04 |




| 7 | 南美洲 | MULTIPOLYGON (((-68.63999 -55.5… | 13 | 4.120608e+08 | 1.776259e+07 |

图 2.2 可视化了我们生成的图层 `world_agg3` 的三个聚合属性。

```
# Summed population
fig, ax = plt.subplots(figsize=(5, 2.5))
world_agg3.plot(column='pop', edgecolor='black', legend=True, ax=ax);
# Summed area
fig, ax = plt.subplots(figsize=(5, 2.5))
world_agg3.plot(column='area_km2', edgecolor='black', legend=True, ax=ax);
# Count of countries
fig, ax = plt.subplots(figsize=(5, 2.5))
world_agg3.plot(column='n', edgecolor='black', legend=True, ax=ax);
```

![三张世界地图，每张代表大洲的不同属性值，如总人口、总面积和国家数量。](img/fig2_2.jpg) <details id="kfig2_2"><summary>图 2.2 的详细描述</summary>

总人口：此地图显示了各大洲按总人口进行颜色编码的情况。从紫色到黄色的渐变色，数值范围从 0 到 4，代表人口数量，其中亚洲以黄色突出显示，表示人口最多，而其他大洲则以紫色和蓝色的不同色调显示。总面积：此地图展示了各大洲的总陆地面积。从紫色到绿色的渐变色，数值范围从 0 到 3，表示面积大小，亚洲和非洲以黄色显示，代表面积最大，而欧洲和澳大利亚等较小的大洲则以紫色和蓝色显示。国家数量：此地图显示了每个大洲的国家数量。从紫色到黄色的渐变色，数值范围从 0 到 50，代表国家数量，非洲和亚洲拥有最多的国家，而澳大利亚显示的国家数量较少。</details>

图 2.2： 使用不同函数进行空间聚合计算得出的大洲属性

还有其他一些与表格相关的操作是可能的，例如创建新列或对值进行排序。在下面的代码示例中，给定 `world_agg3` 大洲摘要（图 2.2），我们：

*   删除几何列，

*   计算每个大洲的人口密度，

*   按每个大洲包含的国家数量对大洲进行排序，并且

*   仅保留国家数量最多的 3 个大洲。

```
world_agg4 = world_agg3.drop(columns=['geometry'])
world_agg4['density'] = world_agg4['pop'] / world_agg4['area_km2']
world_agg4 = world_agg4.sort_values(by='n', ascending=False)
world_agg4 = world_agg4.head(3)
world_agg4
```

|  | continent | n | pop | area_km2 | density |

| --- | --- | --- | --- | --- | --- |

| 0 | Africa | 51 | 1.154947e+09 | 2.994620e+07 | 38.567388 |

| 2 | Asia | 47 | 4.311408e+09 | 3.125246e+07 | 137.954201 |

| 3 | Europe | 39 | 6.690363e+08 | 2.306522e+07 | 29.006283 |

### 2.2.3 矢量属性连接

合并来自不同来源的数据是数据准备中的常见任务。连接通过基于共享的“键”变量来组合表。`pandas` 有一个名为 `pd.merge` 的函数，用于基于共同列连接（地理）数据框，遵循数据库语言 SQL 中使用的约定（Grolemund and Wickham 2016）。`pd.merge` 的结果可以是 `DataFrame` 或 `GeoDataFrame` 对象，具体取决于输入。

空间数据上常见的属性连接类型是将数据框连接到地理数据框。为此，我们使用 `pd.merge`，将 `GeoDataFrame` 作为第一个参数，并从作为第二个参数指定的 `DataFrame` 向其添加列。在下面的示例中，我们将咖啡生产数据与世界数据集合并。咖啡数据位于一个名为 `coffee_data` 的 `DataFrame` 中，该数据框从一个主要咖啡生产国的 CSV 文件导入。

```
coffee_data = pd.read_csv('data/coffee_data.csv')
coffee_data
```

|  | name_long | coffee_production_2016 | coffee_production_2017 |

| --- | --- | --- | --- |

| 0 | Angola | NaN | NaN |

| 1 | Bolivia | 3.0 | 4.0 |

| 2 | Brazil | 3277.0 | 2786.0 |

| … | … | … | … |

| 44 | Zambia | 3.0 | NaN |

| 45 | Zimbabwe | 1.0 | 1.0 |

| 46 | Others | 23.0 | 26.0 |

其列包括 `name_long`（国家名称），以及 `coffee_production_2016` 和 `coffee_production_2017`（分别代表 2016 年和 2017 年的咖啡产量估计值，单位为每年 60 公斤袋）。

左连接（保留第一个数据集）基于共同的 `name_long` 列将 `world` 与 `coffee_data` 合并：

```
world_coffee = pd.merge(world, coffee_data, on='name_long', how='left')
world_coffee
```

|  | iso_a2 | name_long | … | coffee_production_2016 | coffee_production_2017 |

| --- | --- | --- | --- | --- | --- |

| 0 | FJ | Fiji | … | NaN | NaN |

| 1 | TZ | Tanzania | … | 81.0 | 66.0 |

| 2 | EH | Western Sahara | … | NaN | NaN |

| … | … | … | … | … | … |

| 174 | XK | Kosovo | … | NaN | NaN |

| 175 | TT | Trinidad and Tobago | … | NaN | NaN |

| 176 | SS | South Sudan | … | NaN | NaN |

结果是一个与原始 `world` 对象相同的 `GeoDataFrame` 对象，但增加了两个关于咖啡生产的新变量（`coffee_production_2016` 和 `coffee_production_2017`）。这可以绘制为地图，如图 2.3 所示（针对 `coffee_production_2017`）。请注意，在这里以及后面章节的许多其他示例中，我们使用了一种技术来同时绘制两个图层（所有世界国家轮廓和带有符号化的咖啡生产），这将在本书末尾的第 8.2.5 节中“正式”介绍。

```
base = world_coffee.plot(color='white', edgecolor='lightgrey')
coffee_map = world_coffee.plot(ax=base, column='coffee_production_2017');
```

![一张世界地图，按国家颜色编码以表示 2017 年的咖啡产量，单位为千袋 60 公斤。地图突出了主要的咖啡产区，颜色渐变表示产量。南美洲，特别是巴西，以亮色显示。其他咖啡产区，如哥伦比亚、越南和埃塞俄比亚，以不同的色调描绘，表示产量。](img/fig2_3.jpg)

图 2.3： 2017 年世界咖啡产量，按国家计，单位为千袋 60 公斤（来源：国际咖啡组织）。

为了使基于属性的连接工作，两个数据集中都需要一个“键变量”（`pd.merge` 的 `on` 参数）。在上面的示例中，`world_coffee` 和 `world` 数据框都包含一个名为 `name_long` 的列。

如果列名不同，你可以使用 `left_on` 和 `right_on` 来指定各自的列。

请注意，结果 `world_coffee` 的行数与原始数据集 `world` 相同。尽管 `coffee_data` 中只有 47 行，但所有 177 条国家记录在 `world_coffee` 中都保持完整。原始数据集中没有匹配的行，其新的咖啡生产变量被赋值为 `np.nan`。这是左连接（通过 `how='left'` 指定）的一个特征，也是我们通常想要做的。

如果我们只想保留那些在键变量中有匹配项的国家呢？在这种情况下，可以使用内连接，它只保留两个数据集中都有匹配项的行。我们可以使用 `how='inner'` 参数。

```
pd.merge(world, coffee_data, on='name_long', how='inner')
```

|  | iso_a2 | name_long | … | coffee_production_2016 | coffee_production_2017 |

| --- | --- | --- | --- | --- | --- |

| 0 | TZ | Tanzania | … | 81.0 | 66.0 |

| 1 | PG | Papua | … | 114.0 | 74.0 |

|   |  |  New Guinea |  |  |  |

| 2 | ID | Indonesia | … | 742.0 | 360.0 |

| … | … | … | … | … | … |

| 42 | ET | Ethiopia | … | 215.0 | 283.0 |

| 43 | UG | Uganda | … | 408.0 | 443.0 |

| 44 | RW | Rwanda | … | 36.0 | 42.0 |

### 2.2.4 创建属性和移除空间信息




通常，我们希望基于已有列创建新列。例如，我们要计算每个国家的人口密度。为此，我们需要将人口列（此处为`pop`）除以面积列（此处为`area_km2`）。请注意，我们操作的是`world`的一个副本`world2`，这样就不会修改原始图层。

```python
world2 = world.copy()
world2['pop_dens'] = world2['pop'] / world2['area_km2']
world2
```

|  | iso_a2 | name_long | … | geometry | pop_dens |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | MULTIPOLYGON (((-180 -16.55522,… | 45.920547 |
| 1 | TZ | Tanzania | … | MULTIPOLYGON (((33.90371 -0.95,… | 56.001184 |
| 2 | EH | Western Sahara | … | MULTIPOLYGON (((-8.66559 27.656… | NaN |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | MULTIPOLYGON (((20.59025 41.855… | 162.222400 |
| 175 | TT | Trinidad and Tobago | … | MULTIPOLYGON (((-61.68 10.76, -… | 175.048628 |
| 176 | SS | South Sudan | … | MULTIPOLYGON (((30.83385 3.5091… | 18.452237 |

要拼接（即连接）现有列，我们可以使用普通的 Python 字符串运算符`+`，就像处理单个字符串而不是`Series`一样。例如，我们想将`continent`和`region_un`列合并成一个名为`con_reg`的新列，使用`':'`作为分隔符。随后，我们使用`.drop`删除原始列：

```python
world2['con_reg'] = world['continent'] + ':' + world2['region_un']
world2 = world2.drop(['continent', 'region_un'], axis=1)
world2
```

|  | iso_a2 | name_long | … | pop_dens | con_reg |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | 45.920547 | Oceania:Oceania |
| 1 | TZ | Tanzania | … | 56.001184 | Africa:Africa |
| 2 | EH | Western Sahara | … | NaN | Africa:Africa |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | 162.222400 | Europe:Europe |
| 175 | TT | Trinidad and Tobago | … | 175.048628 | North America:Americas |
| 176 | SS | South Sudan | … | 18.452237 | Africa:Africa |

生成的`GeoDataFrame`对象有一个名为`con_reg`的新列，代表每个国家的洲和区域，例如阿根廷和其他南美国家的值为`'South America:Americas'`。相反的操作，即根据分隔符字符串将一列拆分为多列，使用`.str.split`方法完成。结果，我们回到了之前两个独立的`continent`和`region_un`列的状态（只是它们现在位于最后，因为它们是新创建的）。`.str.split`方法默认返回一个列表列；要将字符串放入单独的`str`列，我们使用`expand=True`参数。

```python
world2[['continent', 'region_un']] = world2['con_reg'] \
    .str.split(':', expand=True)
world2
```

|  | iso_a2 | name_long | … | continent | region_un |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | Oceania | Oceania |
| 1 | TZ | Tanzania | … | Africa | Africa |
| 2 | EH | Western Sahara | … | Africa | Africa |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | Europe | Europe |
| 175 | TT | Trinidad and Tobago | … | North America | Americas |
| 176 | SS | South Sudan | … | Africa | Africa |

重命名一列或多列可以使用`.rename`方法结合`columns`参数完成，该参数应是一个`旧名称:新名称`形式的字典，如上所示（第 2.2.1 节）。例如，以下命令将冗长的`name_long`列重命名为简单的`name`。

```python
world2.rename(columns={'name_long': 'name'})
```

|  | iso_a2 | name | … | continent | region_un |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | Oceania | Oceania |
| 1 | TZ | Tanzania | … | Africa | Africa |
| 2 | EH | Western Sahara | … | Africa | Africa |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | Europe | Europe |
| 175 | TT | Trinidad and Tobago | … | North America | Americas |
| 176 | SS | South Sudan | … | Africa | Africa |

要一次性更改所有列名，我们将一个“新”列名列表赋值给`.columns`属性。该列表的长度必须与列数相同（即`world.shape[1]`）。下面进行了说明，输出相同的`world2`对象，但使用了非常简短的名称。

```python
new_names = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'geom', 'i', 'j', 'k', 'l']
world2.columns = new_names
world2
```

|  | a | b | … | k | l |
| --- | --- | --- | --- | --- | --- |
| 0 | FJ | Fiji | … | Oceania | Oceania |
| 1 | TZ | Tanzania | … | Africa | Africa |
| 2 | EH | Western Sahara | … | Africa | Africa |
| … | … | … | … | … | … |
| 174 | XK | Kosovo | … | Europe | Europe |
| 175 | TT | Trinidad and Tobago | … | North America | Americas |
| 176 | SS | South Sudan | … | Africa | Africa |

要重新排列列，我们可以将修改后的列名列表传递给子集操作符`[`。例如，以下表达式按字母倒序重新排列`world2`的列。

```python
names = sorted(world2.columns, reverse=True)
world2 = world2[names]
world2
```

|  | l | k | … | b | a |
| --- | --- | --- | --- | --- | --- |
| 0 | Oceania | Oceania | … | Fiji | FJ |
| 1 | Africa | Africa | … | Tanzania | TZ |
| 2 | Africa | Africa | … | Western Sahara | EH |
| … | … | … | … | … | … |
| 174 | Europe | Europe | … | Kosovo | XK |
| 175 | Americas | North America | … | Trinidad and Tobago | TT |
| 176 | Africa | Africa | … | South Sudan | SS |

这些属性数据操作中的每一个，即使它们是在`pandas`包中定义的并适用于任何`DataFrame`，都会保留几何列和`GeoDataFrame`类。然而，有时移除几何是有意义的，例如为了加速聚合或仅导出属性数据进行统计分析。要从`GeoDataFrame`转换为`DataFrame`，我们需要：

1.  删除几何列

2.  从`GeoDataFrame`转换为`DataFrame`

例如，在以下代码段结束时，`world2`变成了一个常规的`DataFrame`。

```python
world2 = world2.drop('geom', axis=1)
world2 = pd.DataFrame(world2)
world2
```

|  | l | k | … | b | a |
| --- | --- | --- | --- | --- | --- |
| 0 | Oceania | Oceania | … | Fiji | FJ |
| 1 | Africa | Africa | … | Tanzania | TZ |
| 2 | Africa | Africa | … | Western Sahara | EH |
| … | … | … | … | … | … |
| 174 | Europe | Europe | … | Kosovo | XK |
| 175 | Americas | North America | … | Trinidad and Tobago | TT |
| 176 | Africa | Africa | … | South Sudan | SS |

## 2.3 操作栅格对象

栅格单元值可以被视为矢量属性值的对应物。在本节中，我们介绍以类似方式处理栅格值的操作，即将其视为一系列数字。这类操作包括栅格值子集化（第 2.3.1 节）和计算栅格值的全局摘要（第 2.3.2 节）。

### 2.3.1 栅格子集化

使用`rasterio`时，栅格值可以通过`numpy`数组访问，该数组可以使用`.read`方法导入（如我们在第 1.3.1 节所示，读取单个栅格图层（或单波段栅格的唯一图层，如此处）会生成一个二维数组：

```python
elev = src_elev.read(1)
elev
```

```
array([[ 1,    2,    3,    4,    5,    6],
       [ 7,    8,    9,   10,   11,   12],
       [13,   14,   15,   16,   17,   18],
       [19,   20,   21,   22,   23,   24],
       [25,   26,   27,   28,   29,   30],
       [31,   32,   33,   34,   35,   36]], dtype=uint8)
```

然后，我们可以使用`numpy`方法访问任何单元值子集，记住维度顺序是（行，列）。例如，`elev[1,2]`返回第 2 行、第 3 列的值。

```python
elev[1, 2]
```

```
np.uint8(9)
```

单元值可以通过结合子集操作覆盖现有值来修改，例如，`elev[1,2]=0`将`elev`的第 2 行、第 3 列的单元设置为 0。



### 2.3.2 栅格对象的汇总

可以通过对包含栅格值的数组应用 `numpy` 汇总函数（例如 `np.mean`）来计算栅格值的全局汇总。

```
np.mean(elev)
```

```
np.float64(18.083333333333332)
```

请注意，如果栅格包含需要忽略的“无数据”值，则应使用“无数据”安全函数，例如 `np.nanmean`。在演示这一点之前，我们必须将数组从整数类型转换为浮点类型，因为整数数组无法包含 `np.nan`（由于计算机内存限制）。

```
elev1 = elev.copy()
elev1 = elev1.astype('float64')
elev1
```

```
array([[ 0.,    0.,    0.,    4.,    5.,    6.],
       [ 7.,    8.,    0.,   10.,   11.,   12.],
       [13.,   14.,   15.,   16.,   17.,   18.],
       [19.,   20.,   21.,   22.,   23.,   24.],
       [25.,   26.,   27.,   28.,   29.,   30.],
       [31.,   32.,   33.,   34.,   35.,   36.]])
```

现在我们可以向数组中插入一个 `np.nan` 值，例如插入到第一行第三列的单元格中。（在原始的 `elev` 数组中执行此操作会引发错误，因为如上所述，整数数组无法容纳 `np.nan`；你可以自己尝试一下。）

```
elev1[0, 2] = np.nan
elev1
```

```
array([[ 0.,    0.,   nan,    4.,    5.,    6.],
       [ 7.,    8.,    0.,   10.,   11.,   12.],
       [13.,   14.,   15.,   16.,   17.,   18.],
       [19.,   20.,   21.,   22.,   23.,   24.],
       [25.,   26.,   27.,   28.,   29.,   30.],
       [31.,   32.,   33.,   34.,   35.,   36.]])
```

由于存在 `np.nan` 值，`np.mean` 的汇总值变为未知（`np.nan`）。

```
np.mean(elev1)
```

```
np.float64(nan)
```

要获取所有非缺失值的汇总，我们需要使用一个忽略“无数据”值的专用 `numpy` 函数，例如 `np.nanmean`：

```
np.nanmean(elev1)
```

```
np.float64(18.6)
```

栅格值统计可以通过多种方式进行可视化。一种方法是将栅格值“展平”为一维数组（使用 `.flatten`），然后使用图形函数，例如 `plt.hist` 或 `plt.boxplot`（来自 `matplotlib.pyplot`）。例如，以下代码段使用直方图显示了 `elev` 中值的分布（图 2.4）。

```
plt.hist(elev.flatten());
```

![一张直方图，x 轴代表单元格值，范围从 0 到 35，y 轴代表频率，范围从 0 到 4。大多数条形被阴影填充，表明这些范围内的值是一致的。然而，图表中存在一些空白点。整体模式显示值分布大致均匀，但存在一些不规则性。](img/fig2_4.jpg)

图 2.4： 连续栅格（`elev.tif`）中单元格值的分布

要汇总分类栅格中值的分布，我们可以计算唯一值的频率并使用条形图绘制它们。让我们使用 `grain.tif` 小分类栅格进行演示。

```
grain = src_grain.read(1)
grain
```

```
array([[1,   0,   1,   2,   2,   2],
       [0,   2,   0,   0,   2,   1],
       [0,   2,   2,   0,   0,   2],
       [0,   0,   1,   1,   1,   1],
       [1,   1,   1,   2,   1,   1],
       [2,   1,   2,   2,   0,   2]], dtype=uint8)
```

要计算数组中唯一值的频率，我们使用带有 `return_counts=True` 选项的 `np.unique`。结果是一个包含两个对应数组的元组：唯一值及其计数。

```
freq = np.unique(grain, return_counts=True)
freq
```

```
(array([0, 1, 2], dtype=uint8), array([10, 13, 13]))
```

这两个数组可以传递给 `plt.bar` 函数以绘制条形图，如 图 2.5 所示。

```
plt.bar(*freq);
```

![一张条形图，表示分类栅格数据集中单元格值的分布。x 轴代表单元格值，范围从 -0.5 到 2.5，y 轴代表频率，范围从 0 到 13。有三个条形，分别对应于 0、1 和 2 附近的分类值。第一个条形（0 附近）的频率为 10，而另外两个条形（1 和 2 附近）的频率约为 13。](img/fig2_5.jpg)

图 2.5： 分类栅格（`grain.tif`）中单元格值的分布

# 3 空间数据操作

DOI: [10.1201/9781003379911-3](https://doi.org/10.1201/9781003379911-3)

## 前提条件

本章需要导入以下包：

```
import   os
import   numpy as np
import   matplotlib.pyplot as plt
import   pandas as pd
import   scipy.ndimage
import   scipy.stats
import   shapely
import   geopandas as gpd
import   rasterio
import   rasterio.plot
import   rasterio.merge
import   rasterio.features
```

它还依赖于以下数据文件：

```
nz = gpd.read_file('data/nz.gpkg')
nz_height = gpd.read_file('data/nz_height.gpkg')
world = gpd.read_file('data/world.gpkg')
cycle_hire = gpd.read_file('data/cycle_hire.gpkg')
cycle_hire_osm = gpd.read_file('data/cycle_hire_osm.gpkg')
src_elev = rasterio.open('output/elev.tif')
src_landsat = rasterio.open('data/landsat.tif')
src_grain = rasterio.open('output/grain.tif')
```

## 3.1 简介

空间操作，包括矢量数据集之间的空间连接以及栅格数据集的局部和焦点操作，是地理计算的重要组成部分。本章展示了如何根据空间对象的位置和形状以多种方式修改它们。许多空间操作都有非空间（属性）等价物，因此上一章演示的数据集子集和连接等概念在这里也适用。对于矢量操作尤其如此：关于矢量属性操作的 第 2.2 节 为理解其空间对应部分（即空间子集，涵盖在 第 3.2.1 节 中）提供了基础。空间连接（第 3.2.3 节）和聚合（第 3.2.5 节）也有非空间对应部分，在上一章中有所介绍。



然而，空间操作在多个方面与非空间操作有所不同。例如，空间连接可以通过多种方式完成——包括匹配与目标数据集相交或位于其一定距离内的实体——而上一章第 2.2.3 节中讨论的属性连接只能以一种方式完成。对象之间不同类型的空间关系，包括相交和相离，在第 3.2.2 节中有描述。空间对象的另一个独特方面是距离：所有空间对象都通过空间相互关联，距离计算可用于探索这种关系的强度，如第 3.2.7 节中关于矢量数据的上下文所述。

对栅格对象的空间操作包括子集提取——在第 3.3.1 节中介绍——以及将多个栅格“图块”合并为一个对象，如第 3.3.8 节所示。地图代数涵盖了一系列修改栅格单元值的操作，无论是否参考周围单元值。地图代数的概念对许多应用至关重要，在第 3.3.2 节中介绍；局部、焦点和区域地图代数操作分别在第 3.3.3 节、第 3.3.4 节和第 3.3.5 节中讨论。全局地图代数操作生成代表整个栅格数据集的汇总统计信息，以及栅格上的距离计算，在第 3.3.6 节中讨论。

## 3.2 矢量数据上的空间操作

本节概述了使用`shapely`和`geopandas`包对表示为简单要素的矢量地理数据执行的空间操作。第 3.3 节随后介绍了使用`rasterio`和`scipy`包对栅格数据集执行的空间操作。

### 3.2.1 空间子集提取

空间子集提取是获取一个空间对象并返回一个新对象的过程，该新对象仅包含与另一个对象在空间上相关的要素。类似于属性子集提取（在第 2.2.1 节中介绍），可以使用方括号（`[`）运算符通过语法`x[y]`创建 GeoDataFrame 的子集，其中`x`是要返回行/要素子集的 GeoDataFrame，`y`是一个布尔 Series。不同之处在于，在空间子集提取中，`y`是基于另一个几何体并使用二元几何关系方法之一（如`.intersects`，参见第 3.2.2 节）创建的，而不是基于普通列的比较。

为了演示空间子集提取，我们将使用`nz`和`nz_height`图层，它们分别包含新西兰 16 个主要地区和 101 个最高点的地理数据（图 3.1 (a)），位于投影坐标系中。以下表达式创建一个新对象`canterbury`，仅代表一个地区——坎特伯雷。

```
canterbury = nz[nz['Name'] == 'Canterbury']
canterbury
```

![两张新西兰地图展示了基于与多边形相交的点空间子集提取。第一张地图显示了散布在南岛上的原始点。这些点被高亮显示，表示初始数据集。第二张地图显示了基于与相同点相交的空间子集，但仅包含位于代表坎特伯雷地区的阴影多边形内的点。该多边形标记了用于子集提取的区域，多边形内的点是原始数据的子集。两张地图使用相同的坐标系，轴以米为单位标注。](img/fig3_1.jpg)

图 3.1： 通过与多边形相交进行点的空间子集提取

|  | Name | Island | … | Sex_ratio | geometry |
| --- | --- | --- | --- | --- | --- |
| 10 | Canterbury | South | … | 0.975327 | MULTIPOLYGON (((1686901.914 535… |

然后，我们使用`.intersects`方法评估`nz_height`中的每个点是否与坎特伯雷相交。结果`canterbury_height`是一个包含“答案”的布尔 Series。

```
sel = nz_height.intersects(canterbury.geometry.iloc[0])
sel
```

```
0      False
1      False
2      False
       ...
98     False
99     False
100    False
Length: 101, dtype: bool
```

最后，我们可以使用获得的 Series 对`nz_height`进行子集提取，得到仅包含与坎特伯雷相交的点的子集`canterbury_height`。

```
canterbury_height = nz_height[sel]
canterbury_height
```

|  | t50_fid | elevation | geometry |
| --- | --- | --- | --- |
| 4 | 2362630 | 2749 | POINT (1378169.6 5158491.453) |
| 5 | 2362814 | 2822 | POINT (1389460.041 5168749.086) |
| 6 | 2362817 | 2778 | POINT (1390166.225 5169466.158) |
| … | … | … | … |
| 92 | 2380298 | 2877 | POINT (1652788.127 5348984.469) |
| 93 | 2380300 | 2711 | POINT (1654213.379 5349962.973) |
| 94 | 2380308 | 2885 | POINT (1654898.622 5350462.779) |

图 3.1 比较了原始`nz_height`图层（左）与子集`canterbury_height`（右）。

```
# Original
base = nz.plot(color='white', edgecolor='lightgrey')
nz_height.plot(ax=base, color='None', edgecolor='red');
# Subset (intersects)
base = nz.plot(color='white', edgecolor='lightgrey')
canterbury.plot(ax=base, color='lightgrey', edgecolor='darkgrey')
canterbury_height.plot(ax=base, color='None', edgecolor='red');
```

与属性子集提取（第 2.2.1 节）一样，我们使用一个布尔系列（`sel`），其长度与被过滤表（`nz_height`）的行数相同，基于应用于其自身的条件创建。不同之处在于，条件不是属性值的比较，而是空间关系的评估。具体来说，我们使用`.intersects`方法评估`nz_height`的每个几何体是否与`canterbury`几何体相交。

各种拓扑关系可用于空间子集提取，它们决定了目标对象中的要素必须与子集提取对象具有何种空间关系才能被选中。这些关系包括相接、相交或包含，我们将在第 3.2.2 节中看到。相交（`.intersects`）是我们上一个示例中使用的方法，是最常用的方法。这是一种“包罗万象”的拓扑关系，将返回目标中与源“子集提取”对象相接、相交或包含在其中的要素。作为另一种方法的示例，我们可以使用`.disjoint`获取所有*不*与坎特伯雷相交的点。

```
sel = nz_height.disjoint(canterbury.geometry.iloc[0])
canterbury_height2 = nz_height[sel]
```

结果如图 3.2 所示，比较了原始`nz_height`图层（左）与子集`canterbury_height2`（右）。

```
# Original
base = nz.plot(color='white', edgecolor='lightgrey')
nz_height.plot(ax=base, color='None', edgecolor='red');
# Subset (disjoint)
base = nz.plot(color='white', edgecolor='lightgrey')
canterbury.plot(ax=base, color='lightgrey', edgecolor='darkgrey')
canterbury_height2.plot(ax=base, color='None', edgecolor='red');
```

![两张新西兰地图，演示了与多边形相离的点的空间子集提取。第一张地图显示了散布在新西兰南岛上的原始点。这些点被标记出来，表示任何空间子集提取之前的初始数据集。第二张地图标注为“基于相离的空间子集”，显示了一个代表坎特伯雷地区的阴影多边形。只有多边形外的点被包含在子集中，表明与多边形相离的点已被选中。多边形内的点被排除在此子集之外。](img/fig3_2.jpg)



图 3.2： 与多边形不相交的点的空间子集

如果我们需要同时根据多个几何体进行子集筛选，例如，找出与坎特伯雷和南地都相交的点，我们可以在应用 `.intersects`（或任何其他）运算符之前，使用 `.union_all` 来合并过滤子集。例如，以下是如何筛选与坎特伯雷或南地相交的 `nz_height` 点。（注意，我们还使用了 `.isin` 方法，如 第 2.2.1 节 末尾所示。）

```
canterbury_southland = nz[nz['Name'].isin(['Canterbury', 'Southland'])]
sel = nz_height.intersects(canterbury_southland.union_all())
canterbury_southland_height = nz_height[sel]
canterbury_southland_height
```

|  | t50_fid | elevation | geometry |
| --- | --- | --- | --- |
| 0 | 2353944 | 2723 | POINT (1204142.603 5049971.287) |
| 4 | 2362630 | 2749 | POINT (1378169.6 5158491.453) |
| 5 | 2362814 | 2822 | POINT (1389460.041 5168749.086) |
| … | … | … | … |
| 92 | 2380298 | 2877 | POINT (1652788.127 5348984.469) |
| 93 | 2380300 | 2711 | POINT (1654213.379 5349962.973) |
| 94 | 2380308 | 2885 | POINT (1654898.622 5350462.779) |

图 3.3 展示了通过与坎特伯雷和南地相交对 `nz_height` 点进行空间子集筛选的结果。

```
# Original
base = nz.plot(color='white', edgecolor='lightgrey')
nz_height.plot(ax=base, color='None', edgecolor='red');
# Subset by intersection with two polygons
base = nz.plot(color='white', edgecolor='lightgrey')
canterbury_southland.plot(ax=base, color='lightgrey', edgecolor='darkgrey')
canterbury_southland_height.plot(ax=base, color='None', edgecolor='red');
```

![两张新西兰地图，展示了通过与多个多边形相交对点进行空间子集筛选。第一张地图显示了散布在南岛的原始点。这些点代表初始数据集，点分布在不同区域。第二张地图显示了基于与代表坎特伯雷和南地地区的两个阴影多边形相交的空间子集。这些多边形内的点被保留，显示了这些区域内的点的空间子集。多边形外的剩余点被排除在子集之外。](img/fig3_3.jpg)

图 3.3： 通过与多个多边形相交对点进行空间子集筛选

下一节将进一步探讨不同类型的空间关系，也称为二元谓词（`.intersects` 和 `.disjoint` 是其中的两个例子），这些关系可用于识别两个要素是否在空间上相关。

### 3.2.2 拓扑关系

拓扑关系描述了对象之间的空间关系。其全称是“二元拓扑关系”，是关于两个对象之间空间关系的逻辑陈述（因为答案只能是真或假），这些对象由两个或多个维度中的有序点集（通常形成点、线和多边形）定义（Egenhofer and Herring 1990）。这听起来可能相当抽象，事实上，拓扑关系的定义和分类基于 1966 年首次以书籍形式发表的数学基础（Spanier 1995），代数拓扑领域一直延续到 21 世纪（Dieck 2008）。

尽管拓扑关系起源于数学，但可以通过参考常用函数的可视化来直观理解，这些函数用于测试常见的空间关系类型。图 3.4 展示了各种几何体对及其相关关系。图 3.4 中的第三和第四对（从左到右，然后向下）表明，对于某些关系，顺序很重要：虽然 `equals`、`intersects`、`crosses`、`touches` 和 `overlaps` 关系是对称的，这意味着如果 `x.relation(y)` 为真，`y.relation(x)` 也将为真，但几何体顺序重要的关系，如 `contains` 和 `within`，则不是对称的。

![六张图示说明了矢量几何体之间的拓扑关系。每张图示显示了用两种颜色描绘的两个几何形状。D E 9 I M 字符串表示拓扑关系。](img/fig3_4.jpg) <details id="kfig3_4"><summary>图 3.4 的详细描述</summary>

左上角的图示显示了两个几何体之间的 `st_intersects` 和 `st_touches` 关系，D E 9 I M 字符串为：F F 2 F 11212。第二张图示显示了 `st_intersects` 和 `st_overlaps` 关系，D E 9 I M 字符串为：212 F 11212。第三张图示显示了 `st_intersects`、`st_contains`、`st_contains_properly` 和 `st_covers` 关系，D E 9 I M 字符串为：212 F F 1 F F 2。左下角的图示显示了 `st_intersects`、`st_within` 和 `st_covered_by` 关系，D E 9 I M 字符串为：2 F 2 F 1 F 212。底部中间的图示显示了 `st_intersects`、`st_contains` 和 `st_covers` 关系，D E 9 I M 字符串为：212 F 01 F F 2。右下角的图示显示了 `st_disjoint`，其中两个几何体不相交，D E 9 I M 字符串为：F F 2 F 1 F 212。</details>

图 3.4： 矢量几何体之间的拓扑关系，灵感来源于 Egenhofer and Herring (1990) 中的图 1 和图 2。对于每个几何体对，打印了 `x.relation(y)` 为真的关系，其中 `x` 用粉色表示，`y` 用蓝色表示。每对几何体的空间关系性质由维度扩展 9-交集模型字符串描述。

在 `shapely` 中，测试不同类型拓扑关系的方法被称为“关系”。`geopandas` 提供了它们的包装器（具有相同的方法名称），可以同时应用于多个几何体（例如应用于 `nz_height` 中所有点的 `.intersects` 和 `.disjoint`，参见 第 3.2.1 节）。为了了解拓扑关系在实践中如何工作，让我们创建一个简单的可重现示例，基于 图 3.4 中说明的关系，并巩固前一章（第 1.2.3 节 和 第 1.2.5 节）中关于矢量几何体如何表示的知识。

```
points = gpd.GeoSeries([
    shapely.Point(0.2,0.1),
    shapely.Point(0.7,0.2),
    shapely.Point(0.4,0.8)
])
line = gpd.GeoSeries([
    shapely.LineString([(0.4,0.2), (1,0.5)])
])
poly = gpd.GeoSeries([
    shapely.Polygon([(0,0), (0,1), (1,1), (1,0.5), (0,0)])
])
```

我们创建的示例数据集由三个 `GeoSeries` 组成：分别命名为 `points`、`line` 和 `poly`，它们在 图 3.5 中进行了可视化。最后一个表达式是一个 for 循环，用于添加文本标签（0、1 和 2）来标识这些点；我们将在 第 8.2.4 节 中解释使用 `geopandas` `.plot` 进行文本注释的概念。

```
base = poly.plot(color='lightgrey', edgecolor='red')
line.plot(ax=base, color='black', linewidth=7)
points.plot(ax=base, color='none', edgecolor='black')
for i in enumerate(points):
    base.annotate(
        i[0], xy=(i[1].x, i[1].y),
        xytext=(3, 3), textcoords='offset points', weight='bold'
    )
```



![使用三种不同几何对象（点、线和多边形）可视化拓扑关系的示意图。阴影区域代表一个多边形。两个标记为 0 和 2 的点位于多边形内部，其中点 0 靠近左下角，点 2 更靠近上方中心。第三个标记为 1 的点位于多边形外部，靠近右下侧。一条粗线段沿着多边形的一条边放置。坐标轴表示一个坐标网格，两个轴的值范围均为 0 到 1。](img/fig3_5.jpg)

图 3.5： 用于说明拓扑关系的点（`points`）、线（`line`）和多边形（`poly`）对象

一个简单的查询是：`points` 中的哪些点以某种方式与多边形 `poly` 相交？可以通过目视检查来回答这个问题（点 0 和点 2 分别接触和位于多边形内部）。或者，我们可以使用 `.intersects` 方法来获取答案，该方法报告 `GeoSeries`（`points`）中的每个几何对象是否与单个 `shapely` 几何对象（`poly.iloc[0]`）相交。

```
points.intersects(poly.iloc[0])
```

```
0     True
1    False
2     True
dtype: bool
```

上面显示的结果是一个布尔型 `Series`。其内容应与我们的直觉相符：点 0 和点 2 返回正结果（`True`），点 1 返回负结果（`False`）。此 `Series` 中的每个值代表第一个输入（`points`）中的一个要素。

本章前面的所有示例都演示了 `.intersects` 及类似方法的“多对一”模式，即评估 `GeoSeries`/`GeoDataFrame` 中的多个几何对象与单个 `shapely` 几何对象之间的关系。这些方法的第二种模式（此处未演示）是当两个输入都是 `GeoSeries`/`GeoDataFrame` 对象时。在这种情况下，会根据索引（`align=True`，默认值）或位置（`align=False`）对齐的几何对象进行“成对”评估。例如，表达式 `nz.intersects(nz)` 返回一个包含 16 个 `True` 值的 `Series`，这（毫不奇怪地）表明 `nz` 中的每个几何对象都与自身相交。

第三种模式是我们对“多对多”评估感兴趣，即获取来自两个 `GeoSeries` 对象的所有几何对象成对组合的矩阵。在撰写本文时，`geopandas` 中没有内置方法来执行此操作。但是，可以使用 `.apply` 方法（`pandas` 包）对第二个图层中的所有几何对象重复执行“多对一”评估，从而生成一个*成对*结果的矩阵。我们将创建另一个包含两个多边形的 `GeoSeries`，命名为 `poly2`，来演示这一点。

```
poly2 = gpd.GeoSeries([
    shapely.Polygon([(0,0), (0,1), (1,1), (1,0.5), (0,0)]),
    shapely.Polygon([(0,0), (1,0.5), (1,0), (0,0)])
])
```

我们的两个输入对象 `points` 和 `poly2` 如图 3.6 所示。

```
base = poly2.plot(color='lightgrey', edgecolor='red')
points.plot(ax=base, color='none', edgecolor='black')
for i in enumerate(points):
    base.annotate(
        i[0], xy=(i[1].x, i[1].y),
        xytext=(3, 3), textcoords='offset points', weight='bold'
    )
```

![三个标记为 0、1、2 的点与两个多边形之间成对相交关系的评估。](img/fig3_6.jpg) <details id="kfig3_6"><summary>图 3.6 的详细描述</summary>

阴影区域代表一个多边形。一条对角线从多边形的左下角延伸到右上角，将空间分成两部分。三个点分别标记为 0、1 和 2。点 0 位于将多边形分成两部分的对角线上。点 1 位于多边形较小部分的右侧附近，点 2 位于上方中心，在多边形较大的部分。坐标轴表示一个坐标网格，x 轴和 y 轴的范围均为 0 到 1。</details>

图 3.6： 用于演示三个点（`points`）和两个多边形（`poly2`）之间所有成对相交关系评估的输入

现在我们可以使用 `.apply` 来获取相交关系矩阵。结果是一个 `DataFrame`，其中每一行代表一个 `points` 几何对象，每一列代表一个 `poly2` 几何对象。我们可以看到点 0 与两个多边形都相交，而点 1 和点 2 各与其中一个多边形相交。

```
points.apply(lambda x: poly2.intersects(x))
```

|    | 0     | 1     |
|----|-------|-------|
| 0  | True  | True  |
| 1  | False | True  |
| 2  | True  | False |

即使要素只是接触，`.intersects` 方法也返回 `True`：`intersects` 是一个“包罗万象”的拓扑操作，可以识别多种类型的空间关系，如图 3.4 所示。更具限制性的问题包括哪些点位于多边形内部，以及哪些要素位于其边界上或与其共享边界？第一个问题可以用 `.within` 回答，第二个问题可以用 `.touches` 回答。

```
points.within(poly.iloc[0])
```

```
0    False
1    False
2     True
dtype: bool
```

```
points.touches(poly.iloc[0])
```

```
0     True
1    False
2    False
dtype: bool
```

请注意，尽管点 0 接触多边形边界，但它并不在多边形内部；点 2 位于多边形内部，但不接触其边界的任何部分。`.intersects` 的反面是 `.disjoint`，它只返回与选择对象没有任何空间关系的对象。

```
points.disjoint(poly.iloc[0])
```

```
0    False
1     True
2    False
dtype: bool
```

另一种有用的关系类型是“在距离范围内”，我们检测与经过特定距离缓冲的目标相交的要素。缓冲距离决定了目标对象需要多近才能被选中。这可以通过对目标几何对象进行缓冲（第 1.2.5 节）并评估相交（`.intersects`）来实现。另一种方法是使用 `.distance` 方法计算距离，然后评估它们是否在阈值距离内。

```
points.distance(poly.iloc[0]) < 0.2
```

```
0    True
1    True
2    True
dtype: bool
```

请注意，尽管点 1 距离 `poly` 的最近顶点超过 0.2 个单位距离，但当距离设置为 0.2 时，它仍被选中。这是因为距离是测量到最近的边的，在这种情况下，是图 3.4 中点 2 正上方的多边形部分。我们可以验证点 1 与多边形之间的实际距离为 0.13，如下所示。

```
points.iloc[1].distance(poly.iloc[0])
```

```
0.13416407864998736
```

这也是一个重申的好机会：`geopandas`（和 `shapely`）中的所有距离相关计算都假设为平面几何，并且仅考虑坐标值。用户有责任确保所有输入图层处于相同的投影坐标系中，以便此类计算有意义（参见第 6.4 节和第 6.5 节）。

### 3.2.3 空间连接

连接两个非空间数据集使用共享的“键”变量，如第 2.2.3 节所述。空间数据连接应用相同的概念，但依赖于上一节描述的空间关系。与属性数据一样，连接会向目标对象（连接函数中的参数 `x`）添加来自源对象（`y`）的新列。



以下示例说明了这一过程：想象一下，你有十个点随机分布在地球表面，然后你问，对于那些位于陆地上的点，它们分别属于哪个国家？在一个可复现的示例中实现这个想法，将提升你的地理数据处理技能，并展示空间连接的工作原理。起点是创建随机散布在代表地球地理坐标（以十进制度表示）的平面上的点（图 3.7 (a)）。

```python
np.random.seed(11)       ## set seed for reproducibility
bb = world.total_bounds ## the world's bounds
x = np.random.uniform(low=bb[0], high=bb[2], size=10)
y = np.random.uniform(low=bb[1], high=bb[3], size=10)
random_points = gpd.points_from_xy(x, y, crs=4326)
random_points = gpd.GeoDataFrame({'geometry': random_points})
random_points
```

![图示了根据点在世界地图上相对于国家的地理位置为其分配属性的过程。](img/fig3_7.jpg) <details id="kfig3_7"><summary>图 3.7 的详细描述</summary>

第一张地图显示了随机点，用小圆圈标记，散布在世界地图上。图注提到为这些随机点添加了一个新的属性变量。第二张地图显示了一个源世界对象，其中某些国家以不同颜色高亮显示。美国、俄罗斯联邦、马里和南极洲被高亮显示。第三张地图显示了空间连接的结果。第一张地图中的点现在与国家名称相关联，由每个点的颜色表示。图例列出了国家和相应的颜色。由于空间连接过程，地图上的每个点现在都链接到一个特定的国家名称。</details>

图 3.7： 空间连接示意图

|  | geometry |
| --- | --- |
| 0 | POINT (-115.10291 36.78178) |
| 1 | POINT (-172.98891 -71.02938) |
| 2 | POINT (-13.24134 65.23272) |
| … | … |
| 7 | POINT (-4.54623 -69.64082) |
| 8 | POINT (159.05039 -34.99599) |
| 9 | POINT (126.28622 -62.49509) |

图 3.7 所示的场景表明，`random_points` 对象（左上）缺乏属性数据，而 `world`（右上）具有属性，包括图例中显示的一些国家的国家名称。在创建连接数据集之前，我们使用空间子集来创建 `world_random`，它只包含包含随机点的国家，以验证连接数据集中返回的国家名称数量应为四个（参见图 3.7 (b)）。

```python
world_random = world[world.intersects(random_points.union_all())]
world_random
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 4 | US | United States | … | 51921.984639 | MULTIPOLYGON |
|   |  |  |  |  |  (((-171.73166 63.7… |
| 18 | RU | Russian Federation | … | 25284.586202 | MULTIPOLYGON |
|   |  |  |  |  |  (((-180 64.97971, … |
| 52 | ML | Mali | … | 1865.160622 | MULTIPOLYGON |
|   |  |  |  |  |  (((-11.51394 12.44… |
| 159 | AQ | Antarctica | … | NaN | MULTIPOLYGON |
|   |  |  |  |  |  (((-180 -89.9, 179… |

空间连接通过 `x.sjoin(y)` 实现，如下方代码块所示。输出是 `random_joined` 对象，如图 3.7 (c)所示。

```python
random_joined = random_points.sjoin(world, how='left')
random_joined
```

|  | geometry | index_right | … | lifeExp | gdpPercap |
| --- | --- | --- | --- | --- | --- |
| 0 | POINT (-115.10291 36.78178) | 4.0 | … | 78.841463 | 51921.984639 |
| 1 | POINT (-172.98891 -71.02938) | NaN | … | NaN | NaN |
| 2 | POINT (-13.24134 65.23272) | NaN | … | NaN | NaN |
| … | … | … | … | … | … |
| 7 | POINT (-4.54623 -69.64082) | NaN | … | NaN | NaN |
| 8 | POINT (159.05039 -34.99599) | NaN | … | NaN | NaN |
| 9 | POINT (126.28622 -62.49509) | NaN | … | NaN | NaN |

图 3.7 显示了输入点和国家、相交国家的图示以及连接结果。

```python
# Random points
base = world.plot(color='white', edgecolor='lightgrey')
random_points.plot(ax=base, color='None', edgecolor='red');
# World countries intersecting with the points
base = world.plot(color='white', edgecolor='lightgrey')
world_random.plot(ax=base, column='name_long');
# Points with joined country names
base = world.plot(color='white', edgecolor='lightgrey')
random_joined.geometry.plot(ax=base, color='grey')
random_joined.plot(ax=base, column='name_long', legend=True);
```

### 3.2.4 非重叠连接

有时两个地理数据集并不接触，但仍然具有很强的地理关系。数据集 `cycle_hire` 和 `cycle_hire_osm` 就是一个很好的例子。绘制它们可以发现它们通常密切相关，但似乎并不接触，如图 3.8 所示。

```python
base = cycle_hire.plot(edgecolor='blue', color='none')
cycle_hire_osm.plot(ax=base, edgecolor='red', color='none');
```

![一张散点图，表示伦敦自行车租赁点的空间分布。这些点根据两个数据源进行颜色编码：官方数据用蓝色圆圈表示，Open Street Map 数据用红色圆圈表示。x 轴代表经度，范围大约从 -0.20 到 0.00，y 轴代表纬度，范围大约从 51.46 到 51.54。该图显示了某些区域点的密集聚类。数据集在某些区域重叠，并且在某些区域一个数据集显示的点比另一个多。](img/fig3_8.jpg)

图 3.8： 基于官方数据（蓝色）和 OpenStreetMap 数据（红色）的伦敦自行车租赁点空间分布。

我们可以通过创建 `.intersects` 关系的成对布尔矩阵，然后评估其中是否有任何值为 `True`，来检查是否有任何点是相同的。请注意，应用了 `.to_numpy` 方法从 `DataFrame` 转换为 `ndarray`，对于 `ndarray`，`.any` 给出的是全局摘要而不是逐行摘要。这正是我们在此情况下想要的，因为我们感兴趣的是是否有任何点相交，而不是每行中的任何点是否相交。

```python
m = cycle_hire.geometry.apply(
  lambda x: cycle_hire_osm.geometry.intersects(x)
)
m.to_numpy().any()
```

```
np.False_
```

假设我们需要将 `cycle_hire_osm` 中的 `capacity` 变量（`'capacity'`）连接到 `cycle_hire` 中包含的官方 `'target'` 数据上，后者如下所示。

```python
cycle_hire
```

|  | id | name | … | nempty | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | River Street | … | 14 | POINT (-0.10997 51.52916) |
| 1 | 2 | Phillimore Gardens | … | 34 | POINT (-0.19757 51.49961) |
| 2 | 3 | Christopher Street | … | 32 | POINT (-0.08461 51.52128) |
| … | … | … | … | … | … |
| 739 | 775 | Little Brook Green | … | 17 | POINT (-0.22387 51.49666) |
| 740 | 776 | Abyssinia Close | … | 10 | POINT (-0.16703 51.46033) |
| 741 | 777 | Limburg Road | … | 11 | POINT (-0.1653 51.46192) |

这就是需要非重叠连接的时候。空间连接（`gpd.sjoin`）结合缓冲几何体（参见第 4.2.3 节）可以用来完成此操作，如下所示，使用 20 *米* 的阈值距离。请注意，我们将数据转换为投影坐标参考系（`27700`）以使用以米为单位的真实缓冲距离（参见第 6.4 节）。

```python
crs = 27700
cycle_hire_buffers = cycle_hire.copy().to_crs(crs)
cycle_hire_buffers.geometry = cycle_hire_buffers.buffer(20)
cycle_hire_buffers = gpd.sjoin(
    cycle_hire_buffers,
    cycle_hire_osm.to_crs(crs),
    how='left'
)
cycle_hire_buffers
```

|  | id | name_left | … | cyclestreets_id | description |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | River Street | … | None | None |




| 1 | 2 | 菲利莫尔花园 | … | 无 | 无 |
| 2 | 3 | 克里斯托弗街 | … | 无 | 无 |
| … | … | … | … | … | … |
| 739 | 775 | 小布鲁克格林 | … | NaN | NaN |
| 740 | 776 | 阿比西尼亚巷 | … | NaN | NaN |
| 741 | 777 | 林堡路 | … | NaN | NaN |

请注意，连接结果中的行数大于目标数据。这是因为 `cycle_hire_buffers` 中的一些共享单车站点在 `cycle_hire_osm` 中有多个匹配项。为了聚合重叠点的值并返回平均值，我们可以使用第 2.2.2 节中展示的聚合方法，从而得到一个与目标数据行数相同的对象。我们还使用 `.centroid` 方法从缓冲区回到点。

```
cycle_hire_buffers = cycle_hire_buffers[['id', 'capacity', 'geometry']] \
    .dissolve(by='id', aggfunc='mean') \
    .reset_index()
cycle_hire_buffers.geometry = cycle_hire_buffers.centroid
cycle_hire_buffers
```

|  | id | geometry | capacity |
| --- | --- | --- | --- |
| 0 | 1 | POINT (531203.517 182832.066) | 9.0 |
| 1 | 2 | POINT (525208.067 179391.922) | 27.0 |
| 2 | 3 | POINT (532985.807 182001.572) | NaN |
| … | … | … | … |
| 739 | 775 | POINT (523391.016 179020.043) | NaN |
| 740 | 776 | POINT (527437.473 175077.168) | NaN |
| 741 | 777 | POINT (527553.301 175257) | NaN |

通过比较源数据 `cycle_hire_osm` 的容量图与新对象 `cycle_hire_buffers` 中的连接结果，可以验证附近站点的容量（图 3.9）。

```
# 输入
fig, ax = plt.subplots(1, 1, figsize=(6, 3))
cycle_hire_osm.plot(column='capacity', legend=True, ax=ax);
# 连接结果
fig, ax = plt.subplots(1, 1, figsize=(6, 3))
cycle_hire_buffers.plot(column='capacity', legend=True, ax=ax);
```

![两张散点图展示了共享单车数据的非重叠空间连接。](img/fig3_9.jpg) <details id="kfig3_9"><summary>图 3.9 的详细描述</summary>

第一张图标记为“输入，cycle_hire_osm”，显示了来自 Open Street Map 的初始数据点，代表伦敦的共享单车位置。x 轴代表经度，范围大约从 -0.20 到 0.00，y 轴代表纬度，范围从 51.48 到 51.54。每个点根据其值进行颜色编码，颜色渐变从深蓝色到黄色，代表从 5 到 40 的值。第二张图标记为“连接结果，cycle_hire_buffers”，显示了围绕每个点进行缓冲区空间连接后的结果。x 轴代表以米为单位的坐标，范围大约从 524,000 到 538,000，y 轴显示的值范围从 176,000 到 184,000。与第一张图类似，每个点根据 5 到 40 的值范围进行颜色编码，使用蓝色到黄色的渐变。</details>

图 3.9： 非重叠连接

### 3.2.5 空间聚合

与属性数据聚合类似，空间数据聚合会精简数据：聚合后的输出行数少于未聚合的输入。统计聚合函数（如均值、平均值或总和）汇总一个变量的多个值，并为每个分组变量返回一个值。第 2.2.2 节演示了如何使用 `.groupby` 方法结合汇总函数（如 `.sum`）根据属性变量精简数据。本节展示了如何通过空间连接结合非空间聚合来实现按空间对象分组。

回到新西兰的例子，假设你想找出每个区域内 `nz_height` 点的平均高度。正是源数据（`nz`）的几何形状定义了目标对象（`nz_height`）中的值如何分组。这可以通过三个步骤完成：

1.  使用 `gpd.sjoin` 确定每个 `nz_height` 点落在哪个 `nz` 区域内。

2.  使用 `.groupby` 和 `.mean` 计算每个区域的平均海拔。

3.  使用 `pd.merge` 将结果连接回 `nz`。

首先，我们使用空间连接（第 3.2.3 节）“附加”每个点的区域分类。请注意，我们使用了所需的最小列集：几何形状（用于空间连接）、点海拔（用于后续计算平均值）和区域名称（用作将结果连接回 `nz` 时的键）。结果告诉我们每个海拔点落在哪个 `nz` 区域内。

```
nz_height2 = gpd.sjoin(
  nz_height[['elevation', 'geometry']],
  nz[['Name', 'geometry']],
  how='left'
)
nz_height2
```

|  | elevation | geometry | index_right | Name |
| --- | --- | --- | --- | --- |
| 0 | 2723 | POINT (1204142.603 5049971.287) | 12 | Southland |
| 1 | 2820 | POINT (1234725.325 5048309.302) | 11 | Otago |
| 2 | 2830 | POINT (1235914.511 5048745.117) | 11 | Otago |
| … | … | … | … | … |
| 98 | 2751 | POINT (1820659.873 5649488.235) | 2 | Waikato |
| 99 | 2720 | POINT (1822262.592 5650428.656) | 2 | Waikato |
| 100 | 2732 | POINT (1822492.184 5650492.304) | 2 | Waikato |

其次，我们使用普通（非空间）聚合（第 2.2.2 节）计算平均海拔。这个结果告诉我们位于每个 `nz` 区域内的所有 `nz_height` 点的平均海拔。

```
nz_height2 = nz_height2.groupby('Name')[['elevation']].mean().reset_index()
nz_height2
```

|  | Name | elevation |
| --- | --- | --- |
| 0 | Canterbury | 2994.600000 |
| 1 | Manawatu-Wanganui | 2777.000000 |
| 2 | Marlborough | 2720.000000 |
| … | … | … |
| 4 | Southland | 2723.000000 |
| 5 | Waikato | 2734.333333 |
| 6 | West Coast | 2889.454545 |

第三步也是最后一步，是将平均值连接回 `nz` 图层。

```
nz2 = pd.merge(nz[['Name', 'geometry']], nz_height2, on='Name', how='left')
nz2
```

|  | Name | geometry | elevation |
| --- | --- | --- | --- |
| 0 | Northland | MULTIPOLYGON (((1745493.196 600… | NaN |
| 1 | Auckland | MULTIPOLYGON (((1803822.103 590… | NaN |
| 2 | Waikato | MULTIPOLYGON (((1860345.005 585… | 2734.333333 |
| … | … | … | … |
| 13 | Tasman | MULTIPOLYGON (((1616642.877 542… | NaN |
| 14 | Nelson | MULTIPOLYGON (((1624866.278 541… | NaN |
| 15 | Marlborough | MULTIPOLYGON (((1686901.914 535… | 2720.000000 |

我们现在创建了 `nz2` 图层，它给出了每个多边形的平均 `nz_height` 海拔值。结果如图 3.10 所示。请注意，`missing_kwds` 部分决定了符号属性（`elevation`）缺失的几何形状的样式，因为没有 `nz_height` 点与它们重叠。默认是省略它们，这通常不是我们想要的，但使用 `{'color':'grey','edgecolor':'black'}`，这些多边形将以黑色轮廓和灰色填充显示。

```
nz2.plot(
  column='elevation',
  legend=True,
  cmap='Blues', edgecolor='black',
  missing_kwds={'color': 'grey', 'edgecolor': 'black'}
);
```

![一张按不同区域划分的彩色编码新西兰地图，显示了全国最高点的分布情况。](img/fig3_10.jpg) <details id="kfig3_10"><summary>图 3.10 的详细描述</summary>

每个区域使用右侧代表高度（米）的色标进行颜色编码。最浅的区域代表较低的平均高度，约 2,750 米，而最深的区域代表较高的平均高度，高达 2,950 米。南岛的一些地区显示较深的色调，表明海拔点较高。色调较浅的区域分布在南岛和北岛。坐标轴以米为单位标记，x 轴范围大约从 120 万到 200 万，y 轴范围大约从 480 万到 620 万。</details>

图 3.10： 新西兰各区域前 101 个高点的平均高度

### 3.2.6 连接不一致的图层




空间一致性是与空间聚合相关的一个重要概念。如果两个对象共享边界，则聚合对象（我们将称之为`y`）与目标对象（`x`）是一致的。这在行政边界数据中很常见，较大的单元——例如英国的中层超级输出区（MSOAs），或许多其他欧洲国家的区——由许多较小的单元组成。

相比之下，不一致的聚合对象与目标对象不共享公共边界（Qiu, Zhang, and Zhou 2012）。这对于图 3.11 所示的空间聚合（和其他空间操作）是有问题的：聚合每个子区域的质心将无法返回准确的结果。面积插值通过使用一系列算法（包括简单的面积加权方法和更复杂的方法，如“pycnophylactic”方法（Tobler 1979））将值从一组面积单元转移到另一组，从而克服了这个问题。

![一张新西兰的彩色编码地图显示了每个地区的人口规模，上面叠加了一个规则的矩形网格。右侧的颜色刻度从浅到深，数值从 0.2 到 160 万。北部地区颜色最深，表示人口最多，而其他地区则呈现较浅的色调。](img/fig3_11.jpg)

图 3.11： `nz`图层，显示每个地区的人口规模，上面叠加了一个规则的矩形网格

为了演示连接不一致的图层，我们将创建一个“合成”图层，该图层由大小为 100 × 100 *公里*的规则矩形网格组成，覆盖`nz`图层的范围。此方法可用于创建覆盖任何给定图层（除`nz`外）的规则网格，分辨率为指定值（`res`）。大多数函数已在前面的章节中解释过；我们将其作为练习留给读者，以探索代码的工作原理。

```python
# Settings: grid extent, resolution, and CRS
bounds = nz.total_bounds
crs = nz.crs
res = 100000
# Calculating grid dimensions
xmin, ymin, xmax, ymax = bounds
cols = list(range(int(np.floor(xmin)), int(np.ceil(xmax+res)), res))
rows = list(range(int(np.floor(ymin)), int(np.ceil(ymax+res)), res))
rows.reverse()
# For each cell, create 'shapely' polygon (rectangle)
polygons = []
for x in cols:
     for y in rows:
         polygons.append(
             shapely.Polygon([(x,y), (x+res, y), (x+res, y-res), (x, y-res)])
         )
# To 'GeoDataFrame'
grid = gpd.GeoDataFrame({'geometry': polygons}, crs=crs)
# Remove rows/columns beyond the extent
sel = grid.intersects(shapely.box(*bounds))
grid = grid[sel]
# Add consecutive IDs
grid['id'] = grid.index
grid
```

|  | geometry | id |
| --- | --- | --- |
| 0 | POLYGON ((1090143 6248536, 1190… | 0 |
| 1 | POLYGON ((1090143 6148536, 1190… | 1 |
| 2 | POLYGON ((1090143 6048536, 1190… | 2 |
| … | … | … |
| 156 | POLYGON ((1990143 5048536, 2090… | 156 |
| 157 | POLYGON ((1990143 4948536, 2090… | 157 |
| 158 | POLYGON ((1990143 4848536, 2090… | 158 |

图 3.11 显示了新创建的`grid`图层以及`nz`图层。

```python
base = grid.plot(color='none', edgecolor='grey')
nz.plot(
    ax=base,
    column='Population',
    edgecolor='black',
    legend=True,
    cmap='Reds'
);
```

我们的目标现在是将“人口”属性（图 3.11）“转移”到矩形网格多边形，这是不一致图层之间连接的一个例子。为此，我们基本上需要计算——对于每个网格单元——与该单元重合的`nz`多边形中人口的加权和。加权和计算中的权重是重合“部分”面积与整个`nz`多边形面积的比率。也就是说，我们（不可避免地）假设每个`nz`多边形中的人口在空间上是均匀分布的，因此部分`nz`多边形包含相应部分的人口规模。

我们首先使用`.area`方法（第 1.2.7 节）计算每个`nz`多边形的总面积，如下所示。

```python
nz['area'] = nz.area
nz
```

|  | Name | Island | … | geometry | area |
| --- | --- | --- | --- | --- | --- |
| 0 | Northland | North | … | MULTIPOLYGON (((1745493.196 600… | 1.289058e+10 |
| 1 | Auckland | North | … | MULTIPOLYGON (((1803822.103 590… | 4.911565e+09 |
| 2 | Waikato | North | … | MULTIPOLYGON (((1860345.005 585… | 2.458882e+10 |
| … | … | … | … | … | … |
| 13 | Tasman | South | … | MULTIPOLYGON (((1616642.877 542… | 9.594918e+09 |
| 14 | Nelson | South | … | MULTIPOLYGON (((1624866.278 541… | 4.080754e+08 |
| 15 | Marlborough | South | … | MULTIPOLYGON (((1686901.914 535… | 1.046485e+10 |

接下来，我们使用`.overlay`方法计算`nz`和`grid`之间的成对交集。结果，我们现在有了一个图层，其中每个`nz`多边形都根据`grid`多边形进行了分割，此处命名为`nz_grid`。

```python
nz_grid = nz.overlay(grid)
nz_grid = nz_grid[['id', 'area', 'Population', 'geometry']]
nz_grid
```

|  | id | area | Population | geometry |
| --- | --- | --- | --- | --- |
| 0 | 64 | 1.289058e+10 | 175500.0 | POLYGON ((1586362.965 6168009.0… |
| 1 | 80 | 1.289058e+10 | 175500.0 | POLYGON ((1590143 6162776.641, … |
| 2 | 81 | 1.289058e+10 | 175500.0 | POLYGON ((1633099.964 6066188.0… |
| … | … | … | … | … |
| 107 | 89 | 1.046485e+10 | 46200.0 | POLYGON ((1641283.955 5341361.1… |
| 108 | 103 | 1.046485e+10 | 46200.0 | POLYGON ((1690724.332 5458875.4… |
| 109 | 104 | 1.046485e+10 | 46200.0 | MULTIPOLYGON (((1694233.995 543… |

图 3.12 说明了`.overlay`的效果：

```python
nz_grid.plot(color='none', edgecolor='black');
```

![网格线叠加在新西兰地图上，与地区的边界相交。网格将该国划分为更小的部分，交点遍布南北两岛。坐标轴以米为单位标注，x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。](img/fig3_12.jpg)

图 3.12： 使用`.overlay`计算的`nz`和`grid`的成对交集

我们还需要计算交集的面积，这里放入一个新属性“area_sub”中。如果一个`nz`多边形完全位于单个`grid`多边形内，那么`area_sub`将等于`area`；否则，它将更小。

```python
nz_grid['area_sub'] = nz_grid.area
nz_grid
```

|  | id | area | Population | geometry | area_sub |
| --- | --- | --- | --- | --- | --- |
| 0 | 64 | 1.289058e+10 | 175500.0 | POLYGON | 3.231015e+08 ((1586362.965 6168009.0… |
| 1 | 80 | 1.289058e+10 | 175500.0 | POLYGON ((1590143 6162776.641, … | 4.612641e+08 |
| 2 | 81 | 1.289058e+10 | 175500.0 | POLYGON ((1633099.964 6066188.0… | 5.685656e+09 |
| … | … | … | … | … | … |
| 107 | 89 | 1.046485e+10 | 46200.0 | POLYGON ((1641283.955 5341361.1… | 1.826943e+09 |
| 108 | 103 | 1.046485e+10 | 46200.0 | POLYGON ((1690724.332 5458875.4… | 1.227037e+08 |
| 109 | 104 | 1.046485e+10 | 46200.0 | MULTIPOLYGON (((1694233.995 543… | 4.874611e+08 |

结果图层`nz_grid`（带有`area_sub`属性）如图 3.13 所示。

```python
base = grid.plot(color='none', edgecolor='grey')
nz_grid.plot(
    ax=base,
    column='area_sub',
    edgecolor='black',
    legend=True,
    cmap='Reds'
);
```



![一张新西兰地图显示了`nz_grid`图层内成对相交区域的范围。这些区域根据相交面积进行颜色编码，颜色从浅到深渐变。右侧的色标代表以十亿为单位的数值。较深的阴影表示较大的相交区域，而较浅的阴影表示较小的区域。地图上叠加了一个规则网格，相交区域在南北两岛都清晰可见。X 轴范围从 120 万到 200 万，Y 轴范围从 480 万到 620 万。](img/fig3_13.jpg)

图 3.13： `nz_grid`图层中的成对相交区域

请注意，每个相交区域仍然保留着其“来源”要素`nz`的`Population`属性，即`nz`区域的每个部分都与该区域原始的完整人口计数相关联。然而，每个`nz_grid`要素的实际人口规模更小或相等，这取决于它在原始`nz`要素中所占的地理面积比例。为了进行修正，我们首先计算比例（`area_prop`），然后将其乘以人口数。新的（小写）属性`population`现在包含了`nz_grid`中人口规模的正确估计值：

```python
nz_grid['area_prop'] = nz_grid['area_sub'] / nz_grid['area']
nz_grid['population'] = nz_grid['Population'] * nz_grid['area_prop']
nz_grid
```

|  | id | area | … | area_prop | population |
| --- | --- | --- | --- | --- | --- |
| 0 | 64 | 1.289058e+10 | … | 0.025065 | 4398.897141 |
| 1 | 80 | 1.289058e+10 | … | 0.035783 | 6279.925114 |
| 2 | 81 | 1.289058e+10 | … | 0.441071 | 77407.916241 |
| … | … | … | … | … | … |
| 107 | 89 | 1.046485e+10 | … | 0.174579 | 8065.550415 |
| 108 | 103 | 1.046485e+10 | … | 0.011725 | 541.709946 |
| 109 | 104 | 1.046485e+10 | … | 0.046581 | 2152.033881 |

接下来要做的是对构成同一网格单元的所有部分的人口进行求和（参见第 2.2.2 节），并将它们连接（参见第 2.2.3 节）回网格图层。请注意，许多网格单元的人口属性为“无数据”，因为它们与`nz`根本没有相交（图 3.11）。

```python
nz_grid = nz_grid.groupby('id')['population'].sum().reset_index()
grid = pd.merge(grid, nz_grid[['id', 'population']], on='id', how='left')
grid
```

|  | geometry | id | population |
| --- | --- | --- | --- |
| 0 | POLYGON ((1090143 6248536, 1190… | 0 | NaN |
| 1 | POLYGON ((1090143 6148536, 1190… | 1 | NaN |
| 2 | POLYGON ((1090143 6048536, 1190… | 2 | NaN |
| … | … | … | … |
| 147 | POLYGON ((1990143 5048536, 2090… | 156 | NaN |
| 148 | POLYGON ((1990143 4948536, 2090… | 157 | NaN |
| 149 | POLYGON ((1990143 4848536, 2090… | 158 | NaN |

图 3.14 展示了最终的结果网格，其中包含了从`nz`连接过来的、不一致的人口属性。

```python
base = grid.plot(
    column='population',
    edgecolor='black',
    legend=True,
    cmap='Reds'
);
nz.plot(ax=base, color='none', edgecolor='grey', legend=True);
```

![一张新西兰地图显示了`nz`图层与一个规则矩形网格叠加的最终结果。每个矩形根据从浅到深的渐变进行颜色编码，右侧的色标范围从 0 到 100 万。较深的矩形表示数值较高的区域，而较浅的区域数值较低。网格整齐地划分了地图，矩形与国家的各个区域对齐。X 轴范围从 120 万到 200 万，Y 轴范围从 480 万到 620 万。](img/fig3_14.jpg)

图 3.14： `nz`图层与规则矩形网格：最终结果

我们可以通过比较两个图层中`population`属性的`.sum`来证明，正如预期的那样，`nz`和`grid`中的人口总和是相同的，尽管几何形状不同（因为我们创建`grid`是为了完全覆盖`nz`）。

```python
nz['Population'].sum()
```

```
np.float64(4787200.0)
```

```python
grid['population'].sum()
```

```
np.float64(4787199.999999998)
```

本节中的过程被称为空间*广延*变量（例如人口）的面积加权插值。在广延插值中，我们假设感兴趣的变量代表在空间上均匀分布的计数（例如，此处的居民）。在这种情况下，给定多边形的每个部分捕获了相应比例的计数（例如，一个拥有*N*个居民的区域的一半包含*N*/2 个居民）。因此，将各部分求和即可得到整个区域的总计数。

空间*内涵*变量（例如人口密度）的面积加权插值几乎相同，只是我们需要计算加权`.mean`而不是`.sum`，以保留平均值而不是总和。在内涵插值中，我们假设感兴趣的变量代表单位面积的计数，即密度。由于密度（被假定为）是均匀的，给定多边形的任何部分都具有与整个多边形完全相同的密度。因此，密度值是通过各部分的加权平均值而不是总和来计算的。另请参阅 Pebesma and Bivand (2023) 中的“面积加权插值”部分。

### 3.2.7 距离关系

拓扑关系是二元的——一个要素要么与另一个要素相交，要么不相交——而距离关系是连续的。两个对象之间的距离通过`.distance`方法计算。该方法应用于`GeoSeries`（或`GeoDataFrame`），参数是一个单独的`shapely`几何对象。结果是一个成对距离的`Series`。

为了说明`.distance`方法，让我们用`.sort_values`和`.iloc`获取新西兰的三个最高点。

```python
nz_highest = nz_height.sort_values(by='elevation', ascending=False).iloc[:3, :]
nz_highest
```

|  | t50_fid | elevation | geometry |
| --- | --- | --- | --- |
| 64 | 2372236 | 3724 | POINT (1369317.63 5169132.284) |
| 63 | 2372235 | 3717 | POINT (1369512.866 5168235.616) |
| 67 | 2372252 | 3688 | POINT (1369381.942 5168761.875) |

此外，我们需要`Canterbury`地区（`canterbury`，在第 3.2.1 节中创建）的地理质心。

```python
canterbury_centroid = canterbury.centroid.iloc[0]
```

现在我们可以应用`.distance`来计算三个高程点到坎特伯雷地区质心的距离。

```python
nz_highest.distance(canterbury_centroid)
```

```
64    115539.995747
63    115390.248038
67    115493.594066
dtype: float64
```

要获得距离矩阵，即对象`x`和`y`中所有要素组合之间的成对距离集合，我们需要使用`.apply`方法（类似于我们在第 3.2.2 节中创建`.intersects`布尔矩阵的方式）。为了说明这一点，让我们现在从`nz`中选取两个地区，`Otago`和`Canterbury`，由对象`co`表示。

```python
sel = nz['Name'].str.contains('Canter|Otag')
co = nz[sel]
co
```

|  | Name | Island | … | geometry | area |
| --- | --- | --- | --- | --- | --- |
| 10 | Canterbury | South | … | MULTIPOLYGON (((1686901.914 535… | 4.532656e+10 |
| 11 | Otago | South | … | MULTIPOLYGON (((1335204.789 512… | 3.190356e+10 |

然后，前三个高程点与这两个地区之间的距离矩阵（技术上讲，是一个`DataFrame`）`d`如下获得。用简单的语言来说，我们从`nz_height.iloc[:3,:]`的每一行获取几何对象，并以`co`的行作为参数应用`.distance`方法。

```python
d = nz_height.iloc[:3, :].apply(lambda x: co.distance(x.geometry), axis=1)
d
```

|  | 10 | 11 |
| --- | --- | --- |
| 0 | 123537.158269 | 15497.717252 |
| 1 | 94282.773074 | 0.000000 |
| 2 | 93018.560814 | 0.000000 |



请注意，`nz_height` 中第二个和第三个特征之间的距离，以及 `co` 中第二个特征的距离为零。这证明了点与多边形之间的距离指的是到多边形任意部分的距离：`nz_height` 中的第二和第三个点位于奥塔哥地区，这可以通过绘制它们来验证（图 3.15 中两个几乎完全重叠的点）。

```python
fig, ax = plt.subplots()
co.plot(color='lightgrey', edgecolor='black', ax=ax)
co.apply(
    lambda x: ax.annotate(
        text=x['Name'],
        xy=x.geometry.centroid.coords[0],
        ha='center'
    ),
    axis=1
)
nz_height.iloc[:3, :].plot(color='none', edgecolor='black', ax=ax);
```

![新西兰的奥塔哥和坎特伯雷地区被标示并着色。地图上绘制了两个点，代表来自 n z underscore height 数据集的高度点。一个点位于奥塔哥，用实心圆标记，而第二个用空心圆标记的点位于奥塔哥之外；两者都位于奥塔哥边界附近。x 轴范围从 120 万到 170 万，y 轴从 490 万到 530 万。](img/fig3_15.jpg)

图 3.15： `nz_height` 的前三个点，以及来自 `nz` 的奥塔哥和坎特伯雷地区

## 3.3 栅格数据的空间操作

本节建立在第 2.3 节的基础上，该节重点介绍了操作栅格数据集的各种基本方法，以演示更高级和明确的空间栅格操作，并使用了在第 1.3.2 节中手动创建的 `elev.tif` 和 `grain.tif` 栅格。

### 3.3.1 空间子集

上一章（特别是第 2.3 节）演示了如何从栅格中检索与特定行和列组合相关的值。栅格值也可以通过位置（坐标）和其他空间对象来提取。要使用坐标进行子集化，我们可以使用栅格文件连接对象的 `.sample` 方法，并结合一个坐标元组列表。下面演示该方法，用于查找 `elev` 中覆盖坐标为 `(0.1,0.1)` 的点的单元格的值。返回的对象是一个*生成器*。返回生成器而不是列表的理由是内存效率。采样点的数量可能很大，在这种情况下，我们希望一次生成一个值，而不是一次全部生成。

```python
src_elev.sample([(0.1, 0.1)])
```

```
<generator object sample_gen at 0x7f43f83101c0>
```

如果我们仍然希望一次获取所有值，例如当点数较少时，我们可以使用 `list` 强制从生成器一次生成所有值。由于只有一个点，结果是一个提取的值，在本例中为 `16`。

```python
list(src_elev.sample([(0.1, 0.1)]))
```

```
[array([16], dtype=uint8)]
```

我们可以使用相同的技术一次提取多个点的值。例如，这里我们提取两个点 `(0.1,0.1)` 和 `(1.1,1.1)` 处的栅格值。结果值为 `16` 和 `6`。

```python
list(src_elev.sample([(0.1, 0.1), (1.1, 1.1)]))
```

```
[array([16], dtype=uint8), array([6], dtype=uint8)]
```

两个采样点在 `elev.tif` 栅格上的位置如图 3.16 所示。

```python
fig, ax = plt.subplots()
rasterio.plot.show(src_elev, ax=ax)
gpd.GeoSeries([shapely.Point(0.1, 0.1)]) \
    .plot(color='black', edgecolor='white', markersize=50, ax=ax)
gpd.GeoSeries([shapely.Point(1.1, 1.1)]) \
    .plot(color='black', edgecolor='white', markersize=50, ax=ax);
```

![一个栅格图，颜色渐变代表高程值。颜色渐变从顶部的较深色调过渡到底部的较亮颜色。图上用圆圈标记了两个点：一个位于右上角附近 (1, 1)，另一个位于中心附近 (0, 0)。这些点表示提取栅格值的位置。x 轴和 y 轴范围从负 1.5 到正 1.5，代表栅格网格的坐标。所有数据均为近似值。](img/fig3_16.jpg)

图 3.16： `elev.tif` 栅格，以及我们提取其值的两个点

空间子集的另一个常见用例是使用布尔掩码，基于另一个具有相同范围和分辨率的栅格，或原始栅格，如图 3.17 所示。为此，我们根据另一个相应的掩码栅格擦除一个栅格数组中的值。例如，让我们读取（第 1.3.1 节）`elev.tif` 栅格值到一个名为 `elev` 的数组中（图 3.17 (a)）。

```python
elev = src_elev.read(1)
elev
```

```
array([[ 1,    2,    3,    4,    5,    6],
       [ 7,    8,    9,   10,   11,   12],
       [13,   14,   15,   16,   17,   18],
       [19,   20,   21,   22,   23,   24],
       [25,   26,   27,   28,   29,   30],
       [31,   32,   33,   34,   35,   36]], dtype=uint8)
```

![三个并排的栅格图展示了如何将布尔掩码应用于栅格以子集化其值。](img/fig3_17.jpg) <details id="kfig3_17"><summary>图 3.17 的详细描述</summary>

第一个图，标记为原始栅格，显示了一个连续的栅格，颜色从顶部到底部渐变。第二个图标记为栅格掩码，显示了一个布尔掩码，区域用较深和较亮的色调标记。较亮颜色的区域代表将被保留的区域，而较深颜色的区域代表将被遮罩掉的区域。第三个图，标记为输出遮罩栅格，显示了将布尔掩码应用于原始栅格的结果。只有对应于亮色区域的区域被保留，而深色区域被遮罩掉。</details>

图 3.17： 使用布尔掩码子集化栅格值

并创建一个相应的随机布尔掩码，命名为 `mask`（图 3.17 (b)），其形状与 `elev.tif` 相同，值随机分配为 `True` 和 `False`。

```python
np.random.seed(1)
mask = np.random.choice([True, False], src_elev.shape)
mask
```

```
array([[False, False, True, True, False, False],
       [False, False, False, True, True, False],
       [ True, False, False, True, True, False],
       [ True, True, True, False, True, True],
       [False, True, True, True, False, True],
       [ True, True, False, False, False, False]])
```

接下来，假设我们只想保留 `elev` 中在 `mask` 中为 `False` 的值（即它们*未*被遮罩）。换句话说，我们想用 `mask` 遮罩 `elev`。结果将存储在一个名为 `masked_elev` 的副本中（图 3.17 (c)）。对于 `elev.tif`，为了能够在值数组中存储 `np.nan`，我们还需要将其转换为浮点数（参见第 2.3.2 节）。之后，遮罩就是使用 **numpy** 的“布尔数组索引”语法，将 `np.nan` 赋值给由掩码定义的子集。

```python
masked_elev = elev.copy()
masked_elev = masked_elev.astype('float64')
masked_elev[mask] = np.nan
masked_elev
```

```
array([[ 1.,    2.,   nan,   nan,    5.,    6.],
       [ 7.,    8.,    9.,   nan,   nan,   12.],
       [nan,   14.,   15.,   nan,   nan,   18.],
       [nan,   nan,   nan,   22.,   nan,   nan],
       [25.,   nan,   nan,   nan,   29.,   nan],
       [nan,   nan,   33.,   34.,   35.,   36.]])
```

图 3.17 显示了原始的 `elev` 栅格、`mask` 栅格和结果 `masked_elev` 栅格。

```python
rasterio.plot.show(elev);
rasterio.plot.show(mask);
rasterio.plot.show(masked_elev);
```

掩码可以使用条件从数组本身创建。这样，我们可以将一些值（例如，假定错误的值）替换为 `np.nan`，如以下示例所示。



```
elev2 = elev.copy()
elev2 = elev2.astype('float64')
elev2[elev2 < 20] = np.nan
elev2
```

```
array([[nan,   nan,   nan,   nan,   nan,   nan],
       [nan,   nan,   nan,   nan,   nan,   nan],
       [nan,   nan,   nan,   nan,   nan,   nan],
       [nan,   20.,   21.,   22.,   23.,   24.],
       [25.,   26.,   27.,   28.,   29.,   30.],
       [31.,   32.,   33.,   34.,   35.,   36.]])
```

这种技术也用于重新分类栅格值（参见第 3.3.3 节）。

### 3.3.2 地图代数

“地图代数”一词诞生于 20 世纪 70 年代末，用于描述分析地理栅格数据（以及相对次要的矢量数据）的“一套约定、能力和技术”（Tomlin 1994）。在此背景下，我们将地图代数定义得更狭义一些，即修改或汇总栅格单元值的操作，这些操作参考了周围的单元、区域或适用于每个单元的统计函数。

地图代数操作通常速度很快，因为栅格数据集只隐式存储坐标，因此有句老话：“栅格更快，但矢量更准”。栅格数据集中单元的位置可以通过其矩阵位置以及数据集的分辨率和原点（存储在栅格元数据中，第 1.3.1 节）来计算。然而，在处理过程中，只要确保处理后单元位置保持不变，单元的地理位置几乎无关紧要。此外，如果两个或多个栅格数据集具有相同的范围、投影和分辨率，可以将它们视为矩阵进行处理。

地图代数（或使用栅格数据的制图建模）将栅格操作分为四个子类（Tomlin 1990），每个子类同时处理一个或多个网格：

*   局部或逐单元操作（第 3.3.3 节）

*   焦点或邻域操作。最常见的情况是，输出单元值是 3 × 3 输入单元块的结果（第 3.3.4 节）

*   区域操作类似于焦点操作，但用于计算新值的周围像素网格可以具有不规则的大小和形状（第 3.3.5 节）

*   全局或逐栅格操作；这意味着输出单元的值可能来自一个或多个完整的栅格（第 3.3.6 节）

这种分类法根据每个像素处理步骤使用的单元数量和输出类型对地图代数操作进行分类。为了完整起见，我们还应提到，栅格操作也可以按学科分类，例如地形分析、水文分析或图像分类。以下各节将结合实例说明每种类型的地图代数操作如何使用。

### 3.3.3 局部操作

局部操作包括在一个或多个图层中进行的所有逐单元操作。栅格代数是局部操作的经典用例——这包括从栅格中加减值、平方以及栅格相乘。栅格代数还允许逻辑操作，例如查找所有大于特定值（例如，我们下面示例中的 5）的栅格单元。局部操作使用`numpy`数组操作语法应用，如下所示。

首先，让我们获取`elev.tif`栅格值的数组，我们之前已经读取过（第 3.3.1 节）。

```
elev
```

```
array([[ 1,    2,    3,    4,    5,    6],
       [ 7,    8,    9,   10,   11,   12],
       [13,   14,   15,   16,   17,   18],
       [19,   20,   21,   22,   23,   24],
       [25,   26,   27,   28,   29,   30],
       [31,   32,   33,   34,   35,   36]], dtype=uint8)
```

现在，可以使用`numpy`算术或条件运算符和函数应用任何逐元素数组操作，这在空间分析术语中称为局部栅格操作。例如，`elev+elev`将`elev`的值加到自身，结果是一个值加倍的栅格。

```
elev + elev
```

```
array([[ 2,    4,    6,    8,   10,   12],
       [14,   16,   18,   20,   22,   24],
       [26,   28,   30,   32,   34,   36],
       [38,   40,   42,   44,   46,   48],
       [50,   52,   54,   56,   58,   60],
       [62,   64,   66,   68,   70,   72]], dtype=uint8)
```

请注意，某些函数和运算符会自动更改数据类型以适应结果值，而其他运算符则不会，这可能导致溢出（即，对于超出数据类型范围的结果产生不正确的值，例如尝试在`int8`数组中容纳超过 255 的值）。例如，`elev**2`（`elev`的平方）会导致溢出。由于`**`运算符不会自动更改数据类型，仍保持为`int8`，因此结果数组对于`16**2`、`17**2`等值（这些值大于 255，因此无法容纳）具有不正确的值。

```
elev**2
```

```
array([[ 1,    4,   9, 16, 25, 36],
       [ 49, 64, 81, 100, 121, 144],
       [169, 196, 225,   0, 33, 68],
       [105, 144, 185, 228, 17, 64],
       [113, 164, 217, 16, 73, 132],
       [193,   0, 65, 132, 201, 16]], dtype=uint8)
```

为避免这种情况，我们可以在应用`**`运算符之前，使用`.astype`将`elev`转换为标准的`int64`数据类型。这样，所有结果，直到`36**2`（1296），都可以轻松容纳，因为`int64`数据类型支持高达 9223372036854775807 的值（表 7.2）。

```
elev.astype(int)**2
```

```
array([[     1,    4,    9,   16,   25,   36],
       [    49,   64,   81, 100, 121, 144],
       [   169, 196, 225, 256, 289, 324],
       [   361, 400, 441, 484, 529, 576],
       [   625, 676, 729, 784, 841, 900],
       [   961, 1024, 1089, 1156, 1225, 1296]])
```

现在我们得到了正确的结果。

图 3.18 展示了最后两个示例（`elev+elev`和`elev.astype(int)**2`）以及另外两个示例（`np.log(elev)`和`elev> 5`）的结果。

```
rasterio.plot.show(elev + elev, cmap='Oranges');
rasterio.plot.show(elev.astype(int)**2, cmap='Oranges');
rasterio.plot.show(np.log(elev), cmap='Oranges');
rasterio.plot.show(elev > 5, cmap='Oranges');
```

![四幅栅格图，每幅图展示了对 e l e v 栅格对象执行的各种操作示例，例如加法、平方、对数变换和逻辑比较。](img/fig3_18.jpg) <details id="kfig3_18"><summary>图 3.18 的详细描述</summary>

第一幅图标记为 e l e v 加 e l e v，显示了将栅格加到自身的结果。第二幅图标记为 e l e v 点 astype，左括号，I n t，右括号，加 2，显示了将栅格值转换为整数然后对每个值加 2 的结果。第三幅图标记为 n p 点 log of e l e v，显示了对栅格值应用对数变换的结果。第四幅图标记为 e l e v 大于 5，显示了逻辑操作的结果。栅格值大于 5 的区域显示为深色，而值小于或等于 5 的区域显示为较亮的色调。</details>

图 3.18： `elev`栅格对象的不同局部操作示例：两个栅格相加、平方、应用对数变换以及执行逻辑操作。

局部操作的另一个很好的例子是将数值区间分类为组，例如将数字高程模型分为低（类别 1）、中（类别 2）和高（类别 3）海拔。这里，范围在 0–12、12–24 和 24–36 的栅格值被重新分类，分别取值为 1、2 和 3。

```
recl = elev.copy()
recl[(elev > 0) & (elev <= 12)] = 1
recl[(elev > 12) & (elev <= 24)] = 2
recl[(elev > 24) & (elev <= 36)] = 3
```



图 3.19 对比了原始的 `elev` 栅格与重分类后的 `recl` 栅格。

```
rasterio.plot.show(elev, cmap='Oranges');
rasterio.plot.show(recl, cmap='Oranges');
```

![第一张图标记为“原始”，显示了连续栅格，其平滑的渐变色从浅到深，表示栅格中不同的值。第二张图标记为“重分类”，显示了同一栅格被重分类为三个不同类别后的结果。渐变色被三个纯色带取代，每个色带代表原始栅格中一个特定的值范围。](img/fig3_19.jpg)

图 3.19： 将连续栅格重分类为三个类别。

归一化差值植被指数（NDVI）² 的计算是一种众所周知的局部（逐像素）栅格运算。它返回一个值在 -1 到 1 之间的栅格；正值表示存在活体植物（通常 > 0.2）。NDVI 是根据遥感影像的红光波段和近红外（NIR）波段计算得出的，这些影像通常来自 Landsat 或 Sentinel-2 等卫星系统。植被在可见光光谱中，尤其是在红光通道中大量吸收光线，同时反射近红外光，这在 NDVI 公式（公式 3.1）中得到了体现，

$$\begin{array}{l} {NDVI = \frac{NIR - Red}{NIR + Red}} \end{array}$$(3.1)

，其中 `NIR` 是近红外波段，`Red` 是红光波段。

让我们计算锡安国家公园多光谱 Landsat 卫星文件（`landsat.tif`）的 NDVI。文件 `landsat.tif` 包含蓝光、绿光、红光和近红外（NIR）波段的地表反射率值（范围 0–1）。我们首先读取文件并提取 NIR 和红光波段，它们分别是第四和第三个波段。接下来，我们应用公式计算 NDVI 值。

```
landsat = src_landsat.read()
nir = landsat[3]
red = landsat[2]
ndvi = (nir-red)/(nir+red)
```

当使用 `rasterio.plot.show` 函数绘制 RGB 图像时，该函数假定浮点数的值范围是 [0,1]，整数的值范围是 [0,255]（否则会被截断），并且波段顺序是 RGB。因此，为了准备用于 `rasterio.plot.show` 的多波段栅格，我们反转前三个波段的顺序（从 B-G-R-NIR 变为 R-G-B），使用 `[:3]` 切片选择前三个波段，然后使用 `[::-1]` 切片反转波段顺序，并除以栅格最大值以将最大值设置为 1。

```
landsat_rgb = landsat[:3][::-1] / landsat.max()
```

图 3.20 显示了锡安国家公园 Landsat 卫星图像的 RGB 图像和计算出的 NDVI 值。

```
rasterio.plot.show(landsat_rgb, cmap='RdYlGn');
rasterio.plot.show(ndvi, cmap='Greens');
```

![RGB 图像显示了地形特征，深色主导了景观，突出了山脊和山谷等自然特征。第二张标记为 NDVI 的图代表植被密度，较深的阴影表示植被更茂密，较浅的阴影显示植被较少或没有植被的区域。](img/fig3_20.jpg)

图 3.20： 锡安国家公园 Landsat 卫星图像的 RGB 图像和计算出的 NDVI 值

### 3.3.4 焦点运算

局部函数一次处理一个单元格（尽管可能来自多个图层），而焦点运算则考虑一个中心（焦点）单元格及其邻域。所考虑的邻域（也称为核、滤波器或移动窗口）通常是 3 × 3 个单元格（即中心单元格及其周围的八个邻居），但也可以是用户定义的任何其他（不一定是矩形的）形状。焦点运算对指定邻域内的所有单元格应用一个聚合函数，使用相应的输出作为中心单元格的新值，然后移动到下一个中心单元格（图 3.21）。此操作的其他名称是空间滤波和卷积（Burrough, McDonnell, and Lloyd 2015）。

![对栅格进行焦点运算的结果，其中在 3 乘 3 的移动窗口中找到最小值。左侧和右侧分别是输入和输出栅格。](img/fig3_21.jpg) <details id="kfig3_21"><summary>图 3.21 的详细描述</summary>

输入栅格显示了一个值范围从 0 到 36 的网格，较深的颜色表示较高的值。一个 3 乘 3 的窗口被高亮显示，以演示焦点运算中使用的移动窗口。输出栅格显示了焦点运算的结果。输出包含输入栅格中每个 3 乘 3 窗口的最小值。由于栅格边缘而未计算的值被标记为 NA。最小值被映射到输出栅格上的相应位置，颜色反映了运算后新的值范围。</details>

图 3.21： 输入栅格（左）和由于焦点运算（在 3 × 3 移动窗口中查找最小值）产生的输出栅格（右）。

在 Python 中，`scipy.ndimage`（Virtanen et al. 2020）包拥有全面的函数集合来执行 `numpy` 数组的滤波，例如：

*   `scipy.ndimage.minimum_filter`，

*   `scipy.ndimage.maximum_filter`，

*   `scipy.ndimage.uniform_filter`（即均值滤波器），

*   `scipy.ndimage.median_filter` 等。

在这组函数中，我们通过 `size`（一个数字，例如 3，或一个元组，例如 (3,3)，表示该维度的滤波器）或 `footprint`（一个布尔数组，表示窗口形状和包含元素的标识）来定义移动窗口的形状。

除了特定的内置滤波器外，`convolve` 在乘以自定义权重数组后应用求和函数，而 `generic_filter` 使得可以传递任何自定义函数，用户可以指定任何类型的基于窗口的自定义计算。

例如，这里我们对 `elev` 应用窗口大小为 3 的最小值滤波器。结果，我们现在有了一个新的数组 `elev_min`，其中每个值都是 `elev` 中相应 3 × 3 邻域内的最小值。

```
elev_min = scipy.ndimage.minimum_filter(elev, size=3)
elev_min
```

```
array([[ 1, 1, 2, 3,       4,    5],
       [ 1, 1, 2, 3,       4,    5],
       [ 7, 7, 8, 9,      10,   11],
       [13, 13, 14, 15,   16,   17],
       [19, 19, 20, 21,   22,   23],
       [25, 25, 26, 27,   28,   29]], dtype=uint8)
```

应特别注意边缘像素——它们应如何计算？`scipy.ndimage` 滤波函数通过 `mode` 参数提供了多种选项（有关每个模式的定义，请参阅任何滤波函数的文档，例如 `scipy.ndimage.median_filter`）：`reflect`（默认）、`constant`、`nearest`、`mirror`、`wrap`。有时人为扩展栅格边缘被认为是不合适的。换句话说，我们可能希望结果栅格仅包含具有“完整”窗口的像素值，例如，为了具有统一的样本大小，或者因为所有方向的值都很重要（例如在地形计算中）。`scipy.ndimage` 中没有特定的选项*不*扩展边缘。但是，为了达到相同的效果，可以根据滤波器大小，将滤波后数组的边缘分配为 `np.nan`，行数和列数与滤波器大小一致。例如，当使用 `size=3` 的滤波器时，最外层的“像素层”可以被分配为 `np.nan`，这反映了这些像素具有不完整的 3 × 3 邻域（图 3.21）：

```
elev_min = elev_min.astype(float)
elev_min[:, [0, -1]] = np.nan
elev_min[[0, -1], :] = np.nan
elev_min
```



```
 array([[nan,   nan,   nan,   nan,   nan,   nan],
       [nan,    1.,    2.,    3.,    4.,   nan],
       [nan,    7.,    8.,    9.,   10.,   nan],
       [nan,   13.,   14.,   15.,   16.,   nan],
       [nan,   19.,   20.,   21.,   22.,   nan],
       [nan,   nan,   nan,   nan,   nan,   nan]])
```

我们可以快速检查输出是否符合预期。在我们的示例中，最小值必须始终位于移动窗口的左上角（请记住，我们创建输入栅格时，是从左上角开始，按行将单元格值递增 1）。

焦点函数或滤波器在图像处理中起着主导作用。例如，低通或平滑滤波器使用均值函数来去除极端值。相比之下，高通滤波器通常使用自定义邻域权重创建，用于突出特征。

对于分类数据，我们可以用众数（即最常见的值）来代替均值。为了演示众数滤波器的应用，让我们读取一个小型的示例分类栅格 `grain.tif`。

```
 grain = src_grain.read(1)
grain
```

```
 array([[1,   0,   1,   2,   2,   2],
       [0,   2,   0,   0,   2,   1],
       [0,   2,   2,   0,   0,   2],
       [0,   0,   1,   1,   1,   1],
       [1,   1,   1,   2,   1,   1],
       [2,   1,   2,   2,   0,   2]], dtype=uint8)
```

`scipy.ndimage` 中没有内置的众数滤波器函数，但我们可以使用 `scipy.ndimage.generic_filter` 函数和一个自定义的滤波函数，该函数内部利用 `scipy.stats.mode`。

```
 grain_mode = scipy.ndimage.generic_filter(
    grain,
    lambda x: scipy.stats.mode(x.flatten())[0],
    size=3
)
grain_mode = grain_mode.astype(float)
grain_mode[:, [0, -1]] = np.nan
grain_mode[[0, -1], :] = np.nan
grain_mode
```

```
 array([[nan, nan, nan, nan, nan,   nan],
       [nan, 0., 0., 0., 2.,       nan],
       [nan, 0., 0., 0., 1.,       nan],
       [nan, 1., 1., 1., 1.,       nan],
       [nan, 1., 1., 1., 1.,       nan],
       [nan, nan, nan, nan, nan,   nan]])
```

地形处理是焦点运算的另一个重要应用。多个 Python 包提供了此类功能，包括通用的 `xarray` 包，以及更专业的包如 `richdem` 和 `pysheds`。有用的地形指标包括：

*   坡度，以百分比、度或弧度为单位测量（Horn 1981）

*   坡向，指每个单元格的下坡方向（Horn 1981）

*   坡度曲率，包括“平面”和“剖面”曲率（Zevenbergen and Thorne 1987）

例如，所有这些以及其他地形指标都可以使用 `richdem` 包来计算。

![三张地图展示了如何从数字高程模型（DEM）推导出坡度和坡向，提供了地形陡峭程度和方向朝向的详细视图。第一张地图标注为“输入 DEM”，显示了原始高程数据，颜色渐变代表了该区域的地形。第二张地图标注为“坡度”，显示了以度为单位计算的坡度值。颜色渐变突出了地形陡峭和平坦的区域。第三张地图标注为“坡向”，显示了计算出的坡向值，代表了坡面的罗盘方向。](img/fig3_22.jpg)

图 3.22： 从 DEM 计算坡度和坡向

另一个极其快速、内存高效且简洁的替代方案是使用名为 `gdaldem` 的 GDAL 程序。`gdaldem` 可以通过单个命令计算坡度、坡向和其他地形指标，接受输入文件路径并将结果导出到新文件。这是本书中我们首次展示可能值得离开 Python 环境、直接使用 GDAL 程序（而非通过其包装器，如 `rasterio` 和其他 Python 包）的情况，无论是为了访问 Python 包中不易获得的计算算法，还是为了利用 GDAL 的内存效率和速度优势。

GDAL 及其所有程序应该在你的 Python 环境中可用，因为 GDAL 是 `rasterio` 的一个依赖项。以下示例应从命令行运行，它接受 `srtm_32612.tif` 栅格（我们将在第 6.8 节中创建它，因此它位于'output'目录中），计算坡度（以十进制度数表示，介于 0 到 90 之间），并将结果导出到新文件 `srtm_32612_slope.tif`。请注意，`gdaldem` 的参数是指标名称（`slope`），然后是输入文件路径，最后是输出文件路径。

```
 os.system('gdaldem slope output/srtm_32612.tif output/srtm_32612_slope.tif')
```

这里我们通过 `os.system` 运行 `gdaldem` 命令，以便留在 Python 环境中，即使我们正在调用外部程序。或者，你可以在你使用的命令行界面（如 Anaconda Prompt）中运行独立命令：

```
 gdaldem slope output/srtm_32612.tif output/srtm_32612_slope.tif
```

替换指标名称，我们可以计算其他地形属性。例如，以下是我们如何计算坡向栅格 `srtm_32612_aspect.tif` 的方法，同样以度为单位（介于 0 到 360 之间）。

```
 os.system('gdaldem aspect output/srtm_32612.tif output/srtm_32612_aspect.tif')
```

图 3.22 展示了结果，使用了我们更熟悉的来自 `rasterio` 的绘图方法。代码部分相对较长，因为需要变通方法来创建颜色图例（参见第 8.2.3 节）并从数组中移除“无数据”标志值，以使颜色图例不包含它们。另请注意，在绘制坡向时（图 3.22 (c)），我们使用了 `matplotlib` 的一个循环颜色比例尺（'twilight'）。

```
 # 输入 DEM
src_srtm = rasterio.open('output/srtm_32612.tif')
srtm = src_srtm.read(1).astype(float)
srtm[srtm == src_srtm.nodata] = np.nan
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm, cmap='Spectral_r', ax=ax)
fig.colorbar(ax.imshow(srtm, cmap='Spectral_r'), ax=ax);
# 坡度
src_srtm_slope = rasterio.open('output/srtm_32612_slope.tif')
srtm_slope = src_srtm_slope.read(1)
srtm_slope[srtm_slope == src_srtm_slope.nodata] = np.nan
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm_slope, cmap='Spectral_r', ax=ax)
fig.colorbar(ax.imshow(srtm_slope, cmap='Spectral_r'), ax=ax);
# 坡向
src_srtm_aspect = rasterio.open('output/srtm_32612_aspect.tif')
srtm_aspect = src_srtm_aspect.read(1)
srtm_aspect[srtm_aspect == src_srtm_aspect.nodata] = np.nan
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm_aspect, cmap='twilight', ax=ax)
fig.colorbar(ax.imshow(srtm_aspect, cmap='twilight'), ax=ax);
```

### 3.3.5 区域运算

与焦点运算类似，区域运算将聚合函数应用于多个栅格单元格。然而，在区域运算的情况下，第二个栅格（通常具有分类值）定义了区域滤波器（或“区域”），这与上一节介绍的焦点运算中预定义的邻域窗口不同。因此，定义区域滤波器的栅格单元格不一定是相邻的。我们的 `grain.tif` 栅格就是一个很好的例子，如图 1.24 所示：不同的粒度大小不规则地分布在整个栅格中。最后，区域运算的结果是一个按区域分组的汇总表，这就是为什么在 GIS 领域中此操作也被称为区域统计。这与焦点运算（第 3.3.4 节）形成对比，后者返回一个栅格对象。



为了演示，让我们回到`grain.tif`和`elev.tif`这两个栅格。要计算分区统计，我们使用之前已经导入的包含栅格值的数组。我们的目标是计算由*grain*值定义的每个区域内*高程*的平均值（或任何其他汇总函数）。为此，我们首先使用`np.unique`获取定义区域的唯一值。

```
np.unique(grain)
```

```
array([0, 1, 2], dtype=uint8)
```

现在，我们可以使用字典推导式（参见下方注释）将`elev`数组拆分为按谷物组划分的独立一维数组，其中键是唯一的谷物值。

```
z = {i: elev[grain == i] for i in np.unique(grain)}
z
```

```
{np.uint8(0): array([ 2,   7, 9, 10, 13, 16, 17, 19, 20, 35], dtype=uint8),
 np.uint8(1): array([ 1,   3, 12, 21, 22, 23, 24, 25, 26, 27, 29, 30, 32], dtype=uint8),
 np.uint8(2): array([ 4,   5, 6, 8, 11, 14, 15, 18, 28, 31, 33, 34, 36], dtype=uint8)}
```

在这个阶段，我们可以扩展字典推导式表达式，以计算与每个谷物等级相关的平均高程。也就是说，我们不再将高程值（`elev[grain==i]`）放入字典值中，而是放入它们的（四舍五入后的）平均值（`elev[grain==i].mean().round(1)`）。

```
z = {i: elev[grain == i].mean().round(1) for i in np.unique(grain)}
z
```

```
{np.uint8(0): np.float64(14.8),
 np.uint8(1): np.float64(21.2),
 np.uint8(2): np.float64(18.7)}
```

这将返回每个类别的统计信息，这里是每个谷物等级的平均高程。例如，谷物等级为 0 的像素的平均高程是 14.8，依此类推。

### 3.3.6 全局操作与距离

全局操作是分区操作的一个特例，其中整个栅格数据集代表一个单一区域。最常见的全局操作是整个栅格数据集的描述性统计，例如最小值或最大值——我们已经在第 2.3.2 节中讨论过这些。

除此之外，全局操作对于计算距离和权重栅格也很有用。在第一种情况下，可以计算每个单元格到特定目标单元格或矢量几何体的距离。例如，可能想要计算到最近海岸线的距离（参见第 5.6 节）。我们可能还想考虑地形因素，这意味着我们不仅对纯粹的距离感兴趣，还希望在前往海岸线时避免穿越山脉。为此，我们可以用高程对距离进行加权，使得每增加一米海拔都会“延长”欧几里得距离（这超出了本书的范围）。可视性和视域计算也属于全局操作的范畴（同样超出了本书的范围）。

### 3.3.7 矢量处理中的地图代数对应操作

许多地图代数操作在矢量处理中都有对应的操作（Liu and Mason 2009）。计算距离栅格（全局操作）同时仅考虑最大距离（逻辑焦点操作）等同于矢量缓冲区操作（第 4.2.3 节）。重新分类栅格数据（根据输入，可以是局部或分区函数）等同于矢量数据的融合（第 4.2.7 节）。叠加两个栅格（局部操作），其中一个包含代表掩膜的‘No Data’值，类似于矢量裁剪（第 4.2.5 节）。与空间裁剪非常相似的是相交两个图层（第 3.2.1 节，第 3.2.6 节）。区别在于这两个图层（矢量或栅格）只是共享一个重叠区域。但是，请注意措辞。有时相同的词语在栅格和矢量数据模型中具有略微不同的含义。聚合多边形几何体意味着融合边界，而对于栅格数据几何体，它意味着增大单元格尺寸，从而降低空间分辨率。分区操作使用聚合函数，根据另一个栅格数据集的区域（类别）来融合一个栅格的单元格。

### 3.3.8 合并栅格

假设我们想要计算 NDVI（参见第 3.3.3 节），并且还想根据研究区域内的观测数据计算地形属性。此类计算依赖于遥感信息。相应的源影像通常被划分为覆盖特定空间范围（即图块）的场景，并且通常一个研究区域会覆盖多个场景。那么，我们就需要合并（也称为镶嵌）覆盖我们研究区域的场景。如果所有场景都对齐（即共享相同的原点和分辨率），这可以简单地视为将它们粘合成一个大的栅格；否则，所有场景都需要重采样（参见第 4.3.3 节）到相同的网格（例如，由第一个场景定义的网格）。

例如，让我们合并来自两个 SRTM 高程图块的数字高程数据，奥地利（`aut.tif`）和瑞士（`ch.tif`）。合并可以使用`rasterio.merge.merge`函数完成，该函数接受一个栅格文件连接列表，并返回新的`ndarray`和相应的变换对象，表示生成的镶嵌图。

```
src_1 = rasterio.open('data/aut.tif')
src_2 = rasterio.open('data/ch.tif')
out_image, out_transform = rasterio.merge.merge([src_1, src_2])
```

图 3.23 显示了两个输入和生成的镶嵌图。

```
rasterio.plot.show(src_1);
rasterio.plot.show(src_2);
rasterio.plot.show(out_image, transform=out_transform);
```

![图示了将两个独立的栅格数据集合并以形成连续地图的过程。](img/fig3_23.jpg) <details id="kfig3_23"><summary>图 3.23 的详细描述</summary>

第一张地图，标记为 a u t dot t I f，显示了一个区域的栅格图像，颜色渐变表示高程或地形。所示区域跨越纬度 47 至 49，经度 10 至 17。第二张地图，标记为 c h dot t I f，显示了另一个区域的栅格图像，同样具有表示高程的颜色渐变。该区域跨越纬度 46 至 48，经度 6 至 10。第三张地图，标记为 mosaic, a u t dot t I f plus c h dot t I f，显示了合并两个栅格的结果。组合后的图像跨越了两个栅格覆盖的总区域，创建了一个包含两个区域的无缝镶嵌图。</details>

图 3.23： 栅格合并

在`rasterio.merge.merge`中，默认情况下，重叠区域保留*第一个*栅格的值（`method='first'`）。其他可能的方法有：

*   `'last'`—最后一个栅格的值

*   `'min'`—最小值

*   `'max'`—最大值

在处理不重叠的图块时，例如`aut.tif`和`ch.tif`（如上），`method`参数没有实际效果。然而，当我们想要合并不同日期拍摄的场景的光谱影像时，它就变得相关了。上述`method`的四个选项并未涵盖我们想要计算*平均*值的常见场景——例如，从一组部分重叠的卫星图像（如 Landsat）计算季节平均 NDVI 图像。除了`rasterio.merge.merge`之外，计算镶嵌图并对任何重叠区域进行平均的替代工作流程是分两步进行：

*   将所有场景重采样到一个共同的“全局”网格（第 4.3.3 节），从而生成一系列匹配的栅格（每个场景周围的区域设置为‘No Data’）



*   通过栅格代数（第 3.3.3 节）对栅格进行平均处理，使用 `np.mean(m,axis=0)` 或 `np.nanmean(m,axis=0)`（取决于我们是否希望忽略‘无数据’值），其中 `m` 是多波段数组，该操作将返回一个单波段的平均值数组。

# 4 几何操作

DOI: [10.1201/9781003379911-4](https://doi.org/10.1201/9781003379911-4)

## 前提条件

本章需要导入以下包：

```
import sys
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import shapely
import geopandas as gpd
import topojson as tp
import rasterio
import rasterio.plot
import rasterio.warp
import rasterio.mask
```

它还依赖以下数据文件：

```
seine = gpd.read_file('data/seine.gpkg')
us_states = gpd.read_file('data/us_states.gpkg')
nz = gpd.read_file('data/nz.gpkg')
src = rasterio.open('data/dem.tif')
src_elev = rasterio.open('output/elev.tif')
```

## 4.1 引言

到目前为止，本书已经解释了地理数据集的结构（第 1 章），以及如何基于其非地理属性（第 2 章）和空间关系（第 3 章）来操作它们。本章重点介绍如何操作地理对象的地理元素，例如通过简化和转换矢量几何体，以及裁剪栅格数据集。阅读后，你应该理解并能够控制矢量图层中的几何列，以及栅格中像素的范围和地理位置与其他地理对象的关系。

第 4.2 节 涵盖了使用‘一元’和‘二元’操作来变换矢量几何体。一元操作单独处理单个几何体，包括简化（线和多边形）、创建缓冲区和质心，以及使用‘仿射变换’（第 4.2.1 节 至 第 4.2.4 节）对单个几何体进行平移/缩放/旋转。二元变换根据另一个几何体的形状来修改一个几何体，包括裁剪和几何体联合，分别在 第 4.2.5 节 和 第 4.2.7 节 中介绍。类型转换（例如从多边形到线）在 第 4.2.8 节 中演示。

第 4.3 节 涵盖了对栅格对象的几何变换。这涉及更改底层像素的大小和数量，并为其分配新值。它教授如何手动更改栅格的范围和原点（第 4.3.1 节），如何通过聚合和分解以固定步长更改分辨率（第 4.3.2 节），以及最后如何将栅格重采样到任何现有模板中，这是最通用且通常最实用的方法（第 4.3.3 节）。如果希望对齐来自不同来源的栅格数据集，这些操作尤其有用。对齐的栅格对象在像素之间共享一一对应关系，允许使用地图代数操作（第 3.3.3 节）进行处理。

在下一章（第 5 章），我们将处理涉及栅格和矢量图层的几何操作的特殊情况。它展示了如何通过矢量几何体来‘掩膜’和‘提取’栅格值。重要的是，它展示了如何将栅格‘矢量化’以及将矢量数据集‘栅格化’，使这两种数据模型更具互换性。

## 4.2 矢量数据的几何操作

本节介绍以某种方式改变矢量图层几何体的操作。它比上一章（第 3.2 节）介绍的空间数据操作更高级，因为这里我们深入到几何体内部：本节讨论的函数作用于几何部分（几何列，它是一个 `GeoSeries` 对象），无论是作为独立对象还是作为 `GeoDataFrame` 的一部分。

### 4.2.1 简化

简化是矢量对象（线和多边形）的泛化过程，通常用于较小比例尺的地图。简化对象的另一个原因是减少它们消耗的内存、磁盘空间和网络带宽：在将复杂几何体发布为交互式地图之前进行简化可能是明智的。`geopandas` 包提供了 `.simplify` 方法，它使用 Douglas-Peucker 算法的 GEOS 实现来减少顶点数。`.simplify` 使用容差（以地图单位表示）来控制泛化级别（Douglas and Peucker 1973）。

例如，可以使用 `seine.simplify(2000)` 命令创建代表塞纳河及其支流的‘LineString’几何体的简化几何体，容差为 2000 米（图 4.1）。

```
seine_simp = seine.simplify(2000)
seine.plot();
seine_simp.plot();
```

![两张线图展示了简化如何在保留地理要素总体形式的同时降低其复杂性。第一张图标记为“原始”，显示了塞纳河原始的详细线条表示。该线条展示了河流弯曲和转折的精细细节。第二张图显示了应用容差为 2000 米的简化过程后的同一条线。线条更平滑，细节更少，一些较小的弯曲和转折被移除，同时仍然保持了河流的整体形状。](img/fig4_1.jpg)

图 4.1： `seine` 线图层的简化

生成的 `seine_simp` 对象是原始 `seine` 的副本，但顶点更少。这一点很明显，结果在视觉上更简单（图 4.1，右图），并且消耗的内存大约是原始对象的一半，如下所示。

```
print(f'Original: {sys.getsizeof(seine)} bytes')
print(f'Simplified: {sys.getsizeof(seine_simp)} bytes')
```

```
Original: 350 bytes
Simplified: 188 bytes
```

简化也适用于多边形。这使用代表美国本土的 `us_states` 进行了说明。正如我们在 第 6 章 中所示，对于许多计算，`geopandas`（通过 `shapely`，最终是 GEOS）假设数据处于投影坐标参考系中，这可能导致应用距离相关运算符时产生意外结果。因此，第一步是将数据投影到某个合适的投影坐标参考系，例如美国国家地图集等面积投影（EPSG:9311）（图 4.2 左图），使用 `.to_crs`（第 6.7 节）。

```
us_states9311 = us_states.to_crs(9311)
```

![美国原始几何体与使用不同包生成的简化版本的比较。第一张图标记为“原始”，显示了美国详细的边界，州界清晰定义。第二张图显示了使用 geopandas 包简化地图的结果。州界细节较少，线条更平滑，复杂性降低。第三张图显示了使用 topojson 包的另一个简化版本。与原始版本相比，州界进一步简化，细节更少，州的形状更概括。](img/fig4_2.jpg)

图 4.2： 多边形简化实例，比较了美国本土的原始几何体与使用 `geopandas`（中图）和 `topojson`（右图）包的函数生成的简化版本。

`geopandas` 的 `.simplify` 方法对‘Polygon’/‘MultiPolygon’图层（如 `us_states9311`）的工作方式相同：

```
us_states_simp1 = us_states9311.simplify(100000)
```



然而，`.simplify` 的一个局限性在于它是在每个几何对象的基础上进行简化。这意味着拓扑结构会丢失，导致重叠和“有孔”的面状单元，如 图 4.2 (b) 所示。`topojson` 包中的 `.toposimplify` 方法提供了一种克服此问题的替代方案。`.toposimplify` 的主要优势在于它具有拓扑“感知”能力：它简化的是多边形的组合边界（而非每个独立的多边形），从而确保了重叠关系得以保持。以下代码块使用 `.toposimplify` 来简化 `us_states9311`。请注意，使用 `topojson` 包时，我们首先需要使用函数 `tp.Topology` 计算一个拓扑对象，然后应用简化函数（如 `.toposimplify`）来获得一个简化的图层。我们还使用了 `.to_gdf` 方法来返回一个 `GeoDataFrame`。

```
topo = tp.Topology(us_states9311, prequantize=False)
us_states_simp2 = topo.toposimplify(100000).to_gdf()
```

图 4.2 比较了原始输入多边形和应用于 `us_states9311` 的两种简化方法。

```
us_states9311.plot(color='lightgrey', edgecolor='black');
us_states_simp1.plot(color='lightgrey', edgecolor='black');
us_states_simp2.plot(color='lightgrey', edgecolor='black');
```

### 4.2.2 质心

质心操作用于识别地理对象的中心。与集中趋势的统计度量（包括“平均值”的均值和中位数定义）类似，定义一个对象的地理中心有多种方法。所有这些方法都将更复杂的矢量对象表示为单点。

最常用的质心操作是地理质心。这种类型的质心操作（通常称为“质心”）代表空间对象的质心（想象一下将盘子平衡在手指上）。地理质心有许多用途，例如为复杂几何对象创建简单的点表示、估算多边形之间的距离，或指定多边形文本标签的放置位置。`GeoSeries` 或 `GeoDataFrame` 中几何对象的质心可以通过 `.centroid` 属性访问，如下方代码所示，该代码生成了新西兰各地区和塞纳河支流的地理质心（图 4.3 中的黑点）。

```
nz_centroid = nz.centroid
seine_centroid = seine.centroid
```

![两张地图，一张是新西兰，一张是塞纳河，展示了质心和表面点之间的区别。地图显示了表示每个标记区域几何中心的质心圆圈，以及显示特定表面点的圆圈。](img/fig4_3.jpg)

图 4.3： 新西兰和塞纳河数据集的质心（黑色）和表面点（红色）。

有时地理质心会落在其父对象边界之外（想象一下甜甜圈形状的矢量数据）。在这种情况下，可以使用通过 `.representative_point` 方法创建的“表面点”操作，以保证该点位于父对象内（例如，用于标注不规则的多面体对象，如岛国），如 图 4.3 中的红点所示。请注意，这些红点始终位于其父对象上。

```
nz_pos = nz.representative_point()
seine_pos = seine.representative_point()
```

质心和表面点在 图 4.3 中进行了说明。

```
# 新西兰
base = nz.plot(color='white', edgecolor='lightgrey')
nz_centroid.plot(ax=base, color='None', edgecolor='black')
nz_pos.plot(ax=base, color='None', edgecolor='red');
# 塞纳河
base = seine.plot(color='grey')
seine_pos.plot(ax=base, color='None', edgecolor='red')
seine_centroid.plot(ax=base, color='None', edgecolor='black');
```

### 4.2.3 缓冲区

缓冲区是表示几何要素给定距离内区域的多边形：无论输入是点、线还是多边形，输出都是多边形（当使用正缓冲距离时）。与通常用于可视化和减小文件大小的简化不同，缓冲区通常用于地理数据分析。这条线给定距离内有多少个点？哪些人口群体位于这家新商店的出行距离内？通过围绕感兴趣的地理实体创建缓冲区，可以回答并可视化这类问题。

图 4.4 展示了围绕塞纳河及其支流的两种不同大小（5 和 50 *公里*）的缓冲区。这些缓冲区是使用下方命令创建的，该命令将 `.buffer` 方法应用于 `GeoSeries` 或 `GeoDataFrame`。`.buffer` 方法需要一个重要的参数：缓冲距离，以 CRS 的单位提供，在本例中为米。

```
seine_buff_5km = seine.buffer(5000)
seine_buff_50km = seine.buffer(50000)
```

![两张线图，显示了围绕塞纳河数据集在不同距离处的缓冲区。第一张图显示了塞纳河，其几何形状周围有多条缓冲线，每条线距离河流 5 公里。缓冲区以不同颜色表示，指示数据集内的不同要素。第二张图显示了塞纳河周围更大的缓冲区，每个缓冲区从河流几何形状延伸 50 公里。同样，缓冲区以不同颜色显示，以表示不同的要素。](img/fig4_4.jpg)

图 4.4： 围绕塞纳河数据集的 5 *公里* 和 50 *公里* 缓冲区。请注意颜色，这反映了每个几何要素都会创建一个缓冲区的事实。

结果如 图 4.4 所示。

```
seine_buff_5km.plot(color='none', edgecolor=['c', 'm', 'y']);
seine_buff_50km.plot(color='none', edgecolor=['c', 'm', 'y']);
```

请注意，即使输入是 `GeoDataFrame`，`.centroid` 和 `.buffer` 都返回一个 `GeoSeries` 对象。

```
seine_buff_5km
```

```
0    POLYGON ((657550.332 6852587.97...
1    POLYGON ((517151.801 6930724.10...
2    POLYGON ((701519.74 6813075.492...
dtype: geometry
```

在需要保留输入要素原始属性的常见场景中，您可以通过创建原始 `GeoDataFrame` 的副本，并将新的缓冲区 `GeoSeries` 分配给几何列，来用新的 `GeoSeries` 替换现有的几何对象。

```
seine_buff_5km = seine.copy()
seine_buff_5km.geometry = seine.buffer(5000)
seine_buff_5km
```

|  | name | geometry |
| --- | --- | --- |
| 0 | Marne | POLYGON ((657550.332 6852587.97… |
| 1 | Seine | POLYGON ((517151.801 6930724.10… |
| 2 | Yonne | POLYGON ((701519.74 6813075.492… |

另一种选择是直接向原始 `GeoDataFrame` 添加一个辅助几何列。

```
seine['geometry_5km'] = seine.buffer(5000)
seine
```

|  | name | geometry | geometry_5km |
| --- | --- | --- | --- |
| 0 | Marne | MULTILINESTRING ((879955.277 67… | POLYGON ((657550.332 6852587.97… |
| 1 | Seine | MULTILINESTRING ((828893.615 67… | POLYGON ((517151.801 6930724.10… |
| 2 | Yonne | MULTILINESTRING ((773482.137 66… | POLYGON ((701519.74 6813075.492… |

然后，您可以使用 `.set_geometry` 切换到任一几何列（即，使其成为“活动”列），例如：

```
seine = seine.set_geometry('geometry_5km')
```

在进入下一节之前，让我们将 `seine` 恢复到原始状态。

```
seine = seine.set_geometry('geometry')
seine = seine.drop('geometry_5km', axis=1)
```

### 4.2.4 仿射变换



仿射变换包括平移（位移）、缩放和旋转，或这些操作的任意组合。它们保持直线和平行性，但角度和长度不一定保持不变。这些变换是地理计算的重要组成部分。例如，平移用于标签放置，缩放用于非连续区域地图，而在重新投影或改进基于扭曲或错误投影地图创建的几何体时，会应用许多仿射变换。

`geopandas` 包为 `GeoSeries` 和 `GeoDataFrame` 类的对象实现了仿射变换。在这两种情况下，该方法都应用于 `GeoSeries` 部分，仅返回变换后的几何体的 `GeoSeries`。

`GeoSeries` 的仿射变换可以使用 `.affine_transform` 方法完成，该方法是 `shapely.affinity.affine_transform` 函数的包装器。二维仿射变换需要一个六参数列表 `[a,b,d,e,xoff,yoff]`，它代表用于变换坐标的公式 4.1 和公式 4.2。

$$\begin{array}{l} {x^{\prime} = ax + by + x_{off}} \end{array}$$(4.1)

$$\begin{array}{l} {y^{\prime} = dx + ey + y_{off}} \end{array}$$(4.2)

还有一些针对特定场景的简化 `GeoSeries` 方法，例如：

*   `.translate(xoff=0.0, yoff=0.0)`

*   `.scale(xfact=1.0, yfact=1.0, origin='center')`

*   `.rotate(angle, origin='center', use_radians=False)`

例如，*平移*只需要 *x*[*o**f**f*] 和 *y*[*o**f**f*]，使用 `.translate`。下面的代码将 `nz` 的 y 坐标向北平移 100 *km*，但 x 坐标保持不变。

```python
nz_shift = nz.translate(0, 100000)
nz_shift
```

```
 0     MULTIPOLYGON (((1745493.196 610...
1     MULTIPOLYGON (((1803822.103 600...
2     MULTIPOLYGON (((1860345.005 595...
                     ...
13    MULTIPOLYGON (((1616642.877 552...
14    MULTIPOLYGON (((1624866.278 551...
15    MULTIPOLYGON (((1686901.914 545...
Length: 16, dtype: geometry
```

缩放通过一个因子放大或缩小对象，可以全局或局部应用。全局缩放相对于原点坐标增加或减少所有坐标值，同时保持所有几何体的拓扑关系不变。`geopandas` 使用 `.scale` 方法实现缩放。局部缩放独立处理几何体，并需要围绕几何体进行缩放的点，例如质心。在下面的示例中，每个几何体围绕其质心缩小一半（图 4.5 (b)）。为此，我们传递缩放因子 `0.5` 和 `0.5`（分别用于 x 和 y），以及原点选项 `'centroid'`。

```python
nz_scale = nz.scale(0.5, 0.5, origin='centroid')
nz_scale
```

```
 0     MULTIPOLYGON (((1710099.077 603...
1     MULTIPOLYGON (((1778686.524 591...
2     MULTIPOLYGON (((1839927.904 582...
                     ...
13    MULTIPOLYGON (((1593619.59 5418...
14    MULTIPOLYGON (((1628907.395 542...
15    MULTIPOLYGON (((1665262.436 536...
Length: 16, dtype: geometry
```

![三张地图展示了应用于新西兰图层的仿射变换，重点关注平移、缩放和旋转。第一张地图以较浅的阴影显示新西兰区域，以及一个经过水平和垂直平移的亮色变换图层。第二张地图显示新西兰区域，其中亮色变换图层相对于原始图层进行了缩放（放大或缩小）。第三张地图显示新西兰区域，其中亮色变换图层相对于其原始方向进行了旋转。](img/fig4_5.jpg)

图 4.5： `nz` 图层的仿射变换：平移、缩放和旋转

在 `.scale` 中设置原点时，除了 `'centroid'`，还可以使用 `'center'`（边界框中心）或特定的点坐标，例如 `(0,0)`。

旋转几何体可以使用 `.rotate` 方法完成。旋转时，我们需要指定旋转角度（正值表示顺时针旋转）和原点（使用与 `.scale` 相同的选项）。例如，以下表达式将 `nz` 绕几何质心逆时针旋转 30^∘。

```python
nz_rotate = nz.rotate(-30, origin='centroid')
nz_rotate
```

```
 0     MULTIPOLYGON (((1701904.887 597...
1     MULTIPOLYGON (((1779714.772 587...
2     MULTIPOLYGON (((1890843.462 582...
                     ...
13    MULTIPOLYGON (((1616991.636 539...
14    MULTIPOLYGON (((1617733.547 542...
15    MULTIPOLYGON (((1665898.669 533...
Length: 16, dtype: geometry
```

图 4.5 展示了原始图层 `nz`，以及平移、缩放和旋转的结果。

```python
# 平移
base = nz.plot(color='lightgrey', edgecolor='darkgrey')
nz_shift.plot(ax=base, color='red', edgecolor='darkgrey');
# 缩放
base = nz.plot(color='lightgrey', edgecolor='darkgrey')
nz_scale.plot(ax=base, color='red', edgecolor='darkgrey');
# 旋转
base = nz.plot(color='lightgrey', edgecolor='darkgrey')
nz_rotate.plot(ax=base, color='red', edgecolor='darkgrey');
```

### 4.2.5 成对几何生成操作

空间裁剪是空间子集化的一种形式，涉及至少对某些受影响要素的几何列进行更改。裁剪只能应用于比点更复杂的要素：线、多边形及其“多”等效物。为了说明这个概念，我们将从一个简单的例子开始：两个重叠的圆，圆心相距一个单位，半径为一（图 4.6）。

```python
x = shapely.Point((0, 0)).buffer(1)
y = shapely.Point((1, 0)).buffer(1)
shapely.GeometryCollection([x, y])
```

![一个维恩图，包含两个半径相同的重叠圆。](img/fig4_6.jpg)

图 4.6： 重叠的多边形（圆）几何体 `x` 和 `y`

想象一下，你想选择的不是一个圆或另一个圆，而是 `x` 和 `y` 覆盖的空间。这可以使用 `shapely` 的 `.intersection` 方法完成，该方法使用名为 `x` 和 `y` 的对象来表示左圆和右圆进行说明（图 4.7）。

```python
x.intersection(y)
```

![两个圆之间的相交区域被裁剪并描绘出来。它形成了一个杏仁形状。](img/fig4_7.jpg)

图 4.7： `x` 和 `y` 的交集

更一般地说，裁剪是“成对几何生成操作”的一个例子，其中新的几何体由两个输入生成。除了 `.intersection`（图 4.7）之外，还有其他三个标准成对运算符：`.difference`（图 4.8）、`.union`（图 4.9）和 `.symmetric_difference`（图 4.10）。

```python
x.difference(y)
```

```python
x.union(y)
```

```python
x.symmetric_difference(y)
```

![一个新月形状代表两个重叠圆 x 和 y 的差集。当从圆 x 中减去圆 y 时，就形成了这个月牙形图形。](img/fig4_8.jpg)

图 4.8： `x` 和 `y` 的差集（即 `x` “减去” `y`）

![两个重叠的圆 x 和 y；两者都被填充，包括重叠区域。](img/fig4_9.jpg)

图 4.9： `x` 和 `y` 的并集

![两个重叠的圆 x 和 y；两个圆都被填充，不包括重叠区域。](img/fig4_10.jpg)

图 4.10： `x` 和 `y` 的对称差集

请记住，在所有谓词中，`x` 和 `y` 都是可互换的，除了 `.difference`，其中 `x.difference(y)` 表示 `x` 减去 `y`，而 `y.difference(x)` 表示 `y` 减去 `x`。



后几个示例展示了单个 `shapely` 几何对象之间的成对操作。`geopandas` 包通常包含这些 `shapely` 函数的包装器，以便应用于多个或成对的用例。例如，将任一成对方法应用于 `GeoSeries` 或 `GeoDataFrame`，并结合一个 `shapely` 几何对象，将返回成对（多对一）的结果（这类似于其他操作符，如 `.intersects` 或 `.distance`，分别参见第 3.2.1 节和第 3.2.7 节）。

让我们通过计算 `GeoSeries` 中每个几何对象与一个固定的 `shapely` 几何对象之间的差集来演示“多对一”场景。为了创建后者，让我们取 `x` 并将其与自身平移（第 4.2.4 节）到 y 轴“向上”1 和 2 个单位的距离相结合。

```
geom1 = gpd.GeoSeries(x)
geom2 = geom1.translate(0, 1)
geom3 = geom1.translate(0, 2)
geom = pd.concat([geom1, geom2, geom3])
geom
```

```
0    POLYGON ((1 0, 0.99518 -0.09802...
0    POLYGON ((1 1, 0.99518 0.90198,...
0    POLYGON ((1 2, 0.99518 1.90198,...
dtype: geometry
```

图 4.11 展示了 `GeoSeries` `geom` 以及我们将与之相交的 `shapely` 几何对象（红色）。

```
fig, ax = plt.subplots()
geom.plot(color='#00000030', edgecolor='black', ax=ax)
gpd.GeoSeries(y).plot(color='#FF000040', edgecolor='black', ax=ax);
```

![x 轴范围从 -1 到 2，y 轴范围从 -1 到 3。显示了三个重叠的圆，垂直排列并略微向右偏移。第四个圆位于右下角，与右侧下方的两个圆重叠。](img/fig4_11.jpg)

图 4.11： 一个包含三个圆（灰色）的 `GeoSeries`，以及一个我们将从中减去的 `shapely` 几何对象（红色）

现在，使用 `.intersection` 会自动将同名的 `shapely` 方法应用于 `geom` 中的每个几何对象，返回一个新的 `GeoSeries`，我们将其命名为 `geom_inter_y`，其中包含成对的交集。注意第三个几何对象是空的（你能解释这个结果的含义吗？）。

```
geom_inter_y = geom.intersection(y)
geom_inter_y
```

```
0    POLYGON ((0.99518 -0.09802, 0.9...
0    POLYGON ((0.99518 0.90198, 0.98...
0                         POLYGON EMPTY
dtype: geometry
```

图 4.12 是结果 `geom_inter_y` 的绘图。

```
geom_inter_y.plot(color='#00000030', edgecolor='black');
```

![该图显示了两个重叠的形状，较深的阴影区域表示两个多边形之间的交集区域。一个形状从另一个形状中减去，在交集的每一侧留下剩余的浅色阴影区域。多边形有轮廓线，减法操作通过阴影的差异来说明。x 轴范围从 0 到 1，y 轴范围从 -0.75 到 1。](img/fig4_12.jpg)

图 4.12： 使用 `.intersection` 减去一个 `shapely` 几何对象后的输出 `GeoSeries`

`.overlay` 方法（参见第 3.2.6 节）进一步扩展了这种技术，使得可以在两个 `GeoDataFrames` 的所有成对之间应用“多对多”的成对几何生成。输出是一个新的 `GeoDataFrame`，包含成对输出，以及作为特定成对输出几何对象输入的两个输入的属性。另请参阅 `geopandas` 文档中的 *使用 overlay 进行集合操作¹* 文章以获取 `.overlay` 的示例。

### 4.2.6 子集化与裁剪

在最后两章中，我们介绍了两种类型的空间操作符：布尔型，如 `.intersects`（第 3.2.1 节），以及几何生成型，如 `.intersection`（第 4.2.5 节）。在这里，我们说明它们之间的区别。我们使用多边形子集化点的特定场景来说明这一点，在这种情况下（与其他情况不同），两种方法都可以用于相同的目的并给出相同的结果。

为了说明这一点，我们将从图 4.6 中的圆 `x` 和 `y` 的边界框中子集化点。一些点将只在一个圆内，一些点将在两个圆内，一些点将不在任何一个圆内。以下代码部分生成了本节的示例数据，即在圆 `x` 和 `y` 范围内的简单随机点分布，结果如图 4.13 所示。我们分两步创建示例点。首先，我们确定要生成随机点的边界。

```
bounds = x.union(y).bounds
bounds
```

```
(-1.0, -1.0, 2.0, 1.0)
```

![两个重叠的圆，边界框内随机分布的点。x 轴范围从 -1.0 到 2.0，y 轴范围从 -1.0 到 1.0。八个点放置在圆内的不同位置，两个点在圆外。](img/fig4_13.jpg)

图 4.13： 在包含圆 `x` 和 `y` 的边界框内随机分布的点

其次，我们使用 `np.random.uniform` 在给定边界内计算 `n` 个随机的 x 和 y 坐标。

```
np.random.seed(1)
n = 10
coords_x = np.random.uniform(bounds[0], bounds[2], n)
coords_y = np.random.uniform(bounds[1], bounds[3], n)
coords = list(zip(coords_x, coords_y))
coords
```

```
[(np.float64(0.2510660141077219), np.float64(-0.1616109711934104)),
 (np.float64(1.1609734803264744), np.float64(0.370439000793519)),
 (np.float64(-0.9996568755479653), np.float64(-0.5910955005369651)),
 (np.float64(-0.0930022821044807), np.float64(0.7562348727818908)),
 (np.float64(-0.5597323275486609), np.float64(-0.9452248136041477)),
 (np.float64(-0.7229842156936066), np.float64(0.34093502035680445)),
 (np.float64(-0.4412193658669873), np.float64(-0.16539039526574606)),
 (np.float64(0.03668218112914312), np.float64(0.11737965689150331)),
 (np.float64(0.1903024226920098), np.float64(-0.7192261228095325)),
 (np.float64(0.6164502020100708), np.float64(-0.6037970218302424))]
```

第三，我们将坐标列表转换为 `shapely` 点列表，然后转换为 `GeoSeries`。

```
pnt = [shapely.Point(i) for i in coords]
pnt = gpd.GeoSeries(pnt)
```

结果 `pnt`，背景为 `x` 和 `y` 圆，如图 4.13 所示。

```
base = pnt.plot(color='none', edgecolor='black')
gpd.GeoSeries(x).plot(ax=base, color='none', edgecolor='darkgrey');
gpd.GeoSeries(y).plot(ax=base, color='none', edgecolor='darkgrey');
```

现在，我们可以回到我们的问题：如何子集化点以仅返回与 `x` 和 `y` 都相交的点？下面的代码块演示了两种实现相同结果的方法。在第一种方法中，我们可以计算一个布尔 `Series`，评估 `pnt` 的每个点是否与 `x` 和 `y` 的交集相交（参见第 3.2.1 节），然后使用它来子集化 `pnt` 以获得结果 `pnt1`。

```
sel = pnt.intersects(x.intersection(y))
pnt1 = pnt[sel]
pnt1
```

```
0    POINT (0.25107 -0.16161)
7     POINT (0.03668 0.11738)
9     POINT (0.61645 -0.6038)
dtype: geometry
```

在第二种方法中，我们也可以找到由 `pnt` 表示的输入点之间的交集，使用 `x` 和 `y` 的交集作为子集化/裁剪对象。由于第二个参数是一个单独的 `shapely` 几何对象（`x.intersection(y)`），我们得到每个 `pnt` 与它的“成对”交集（参见第 4.2.5 节）：

```
pnt2 = pnt.intersection(x.intersection(y))
pnt2
```

```
0    POINT (0.25107 -0.16161)
1                 POINT EMPTY
2                 POINT EMPTY
               ...
7     POINT (0.03668 0.11738)
8                 POINT EMPTY
9     POINT (0.61645 -0.6038)
Length: 10, dtype: geometry
```



子集 `pnt2` 如 图 4.14 所示。

```
base = pnt.plot(color='none', edgecolor='black')
gpd.GeoSeries(x).plot(ax=base, color='none', edgecolor='darkgrey');
gpd.GeoSeries(y).plot(ax=base, color='none', edgecolor='darkgrey');
pnt2.plot(ax=base, color='red');
```

![两个重叠的圆，其内部随机分布着点，这些点位于一个边界框内。x 轴范围从-1.0 到 2.0，y 轴范围从-1.0 到 1.0。三个高亮点出现在两个圆的重叠区域。](img/fig4_14.jpg)

图 4.14： 在包围圆 `x` 和 `y` 的边界框内随机分布的点。与两个对象 `x` 和 `y` 都相交的点被高亮显示。

两种方法的唯一区别在于，`.intersection` 会返回所有交集，即使它们是空的。当过滤掉这些空交集后，`pnt2` 就与 `pnt1` 完全相同了：

```
pnt2 = pnt2[~pnt2.is_empty]
pnt2
```

```
0    POINT (0.25107 -0.16161)
7     POINT (0.03668 0.11738)
9     POINT (0.61645 -0.6038)
dtype: geometry
```

上面的例子相当刻意，主要是为了教学目的而非实际应用。然而，我们鼓励读者重现这些结果，以加深对在 Python 中处理地理矢量对象的理解。

### 4.2.7 几何并集

空间聚合可能会悄无声息地合并同一组内相邻多边形的几何形状，正如我们在 第 2.2.2 节 中所见。下面的代码块演示了这一点，其中 49 个 `us_states` 使用 `.dissolve` 方法聚合为 4 个区域。

```
regions = us_states[['REGION', 'geometry', 'total_pop_15']] \
    .dissolve(by='REGION', aggfunc='sum').reset_index()
regions
```

|  | REGION | geometry | total_pop_15 |
| --- | --- | --- | --- |
| 0 | Midwest | MULTIPOLYGON (((-89.10077 36.94… | 67546398.0 |
| 1 | Northeast | MULTIPOLYGON (((-75.61724 39.83… | 55989520.0 |
| 2 | South | MULTIPOLYGON (((-81.3855 30.273… | 118575377.0 |
| 3 | West | MULTIPOLYGON (((-118.36998 32.8… | 72264052.0 |

图 4.15 比较了原始的 `us_states` 图层与聚合后的 `regions` 图层。

```
# States
fig, ax = plt.subplots(figsize=(9, 2.5))
us_states.plot(ax=ax, edgecolor='black', column='total_pop_15', legend=True);
# Regions
fig, ax = plt.subplots(figsize=(9, 2.5))
regions.plot(ax=ax, edgecolor='black', column='total_pop_15', legend=True);
```

![两张美国本土地图。第一张地图显示了 49 个州，每个州根据人口使用色标进行着色。第二张地图显示了同一区域被划分为 4 个更大的区域，每个区域根据聚合后的人口使用色标进行着色。两张地图的 x 轴范围都是从-120 到-70，y 轴范围都是从 25 到 50。](img/fig4_15.jpg)

图 4.15： 对相邻多边形进行空间聚合，通过将 49 个美国州的人口聚合到 4 个区域来说明，人口由颜色表示。请注意，该操作会自动合并各州之间的边界。

这里的几何形状发生了什么？在后台，`.dissolve` 组合几何形状，并使用每组的 `.union_all` 方法合并它们之间的边界。下面的代码块通过使用独立的 `.union_all` 操作创建一个统一的美国西部来演示这一点。请注意，结果是一个 `shapely` 几何对象，因为各个属性在合并过程中被“丢失”了（图 4.16）。

```
us_west = us_states[us_states['REGION'] == 'West']
us_west_union = us_west.geometry.union_all()
us_west_union
```

![显示了美国西部的轮廓，一个简化的多边形形状代表该区域。](img/fig4_16.jpg)

图 4.16： 美国西部

要将 `GeoDataFrame` 的两个（或更多）组合并为一个几何对象，我们可以 (a) 使用组合条件，或者 (b) 连接两个独立的子集，然后使用 `.union_all` 进行合并。

```
# Approach 1
sel = (us_states['REGION'] == 'West') | (us_states['NAME'] == 'Texas')
texas_union = us_states[sel]
texas_union = texas_union.geometry.union_all()
# Approach 2
us_west = us_states[us_states['REGION'] == 'West']
texas = us_states[us_states['NAME'] == 'Texas']
texas_union = pd.concat([us_west, texas]).union_all()
```

两种方法的结果是相同的，如 图 4.17 所示。

```
texas_union
```

![显示了美国西部（包括德克萨斯州）的轮廓。该区域表示为一个简化的多边形。](img/fig4_17.jpg)

图 4.17： 美国西部和德克萨斯州

![三个点呈三角形排列。每个点表示为一个小型的实心圆形标记。](img/fig4_18.jpg)

图 4.18： 用于演示 `shapely` 类型转换的‘MultiPoint’几何对象

### 4.2.8 类型转换

几何对象从一种类型转换为另一种类型，也称为“几何类型转换”，通常是为了便于空间分析。根据转换类型和输入的组织方式（是单个几何对象还是矢量图层），可以使用 `geopandas` 或 `shapely` 包进行几何类型转换。因此，具体的表达式取决于我们感兴趣的特定转换。

通常，你需要根据“目标”几何类型（例如 `shapely.LineString` 等）确定相应构造函数所需的输入，然后将源几何对象的输入重塑为正确的形式以传递给该函数。或者，在可用的情况下，你可以使用 `geopandas` 中的包装器。

在本节中，我们演示几种常见场景。我们首先使用 `shapely` 方法演示单个几何对象从一种类型到另一种类型的转换：

*   ‘MultiPoint’ 到 ‘LineString’（图 4.19）
*   ‘MultiPoint’ 到 ‘Polygon’（图 4.20）
*   ‘LineString’ 到 ‘MultiPoint’（图 4.22）
*   ‘Polygon’ 到 ‘MultiPoint’（图 4.23）
*   ‘Polygon’ 到 ‘MultiPolygon’（图 4.24）
*   ‘MultiPolygon’ 到 ‘Polygon’（图 4.25、图 4.26）

![三个点通过两条线连接，形成一个倒 V 形。](img/fig4_19.jpg)

图 4.19： 由 图 4.18 中的‘MultiPoint’创建的‘LineString’

![一个填充的三角形代表从多点数据创建的多边形。](img/fig4_20.jpg)

图 4.20： 由 图 4.18 中的‘MultiPoint’创建的‘Polygon’

![三个部分，每个部分显示从 Multi Point 几何对象转换而来的不同几何形状。标记为 multi point 的部分显示了三个不同的点，它们沿着水平轴（范围约为 1.0 到 5.0）和垂直轴（范围为 1.0 到 3.0）排列。在标记为 line string 的部分，相同的点通过线连接形成一个倒 V 形。在标记为 polygon 的部分，这些点被连接起来，形状被填充形成一个实心三角形。在所有部分中，坐标轴保持相同的范围。](img/fig4_21.jpg)

图 4.21： 从‘MultiPoint’几何对象转换而来的‘LineString’和‘Polygon’示例

![三个不同的点以类似三角形顶点的模式间隔排列。](img/fig4_22.jpg)

图 4.22： 由 图 4.19 中的‘LineString’创建的‘MultiPoint’

![三个均匀分布的点呈三角形排列。](img/fig4_23.jpg)



图 4.23： 由图 4.20 中的`Polygon`创建的`MultiPoint`

![两个填充的多边形，一个三角形和一个圆形，用细边框勾勒。](img/fig4_24.jpg)

图 4.24： 由图 4.20 中的`Polygon`和另一个多边形创建的`MultiPolygon`

![一个三角形填充了较浅的颜色，周围有细轮廓。](img/fig4_25.jpg)

图 4.25： 从图 4.24 的`MultiPolygon`中提取的第 1 部分

![一个填充了较浅颜色的圆形，有细轮廓。](img/fig4_26.jpg)

图 4.26： 从图 4.24 的`MultiPolygon`中提取的第 2 部分

![三条几何线的简单排列。一条线垂直放置，与另外两条线相交。这些线的方向和长度各不相同。](img/fig4_27.jpg)

图 4.27： 由三条线组成的`MultiLineString`几何对象

接下来，我们将继续演示在 GeoDataFrame 上的类型转换工作流，其中我们有进一步的考虑，例如跟踪几何属性，以及融合（而不仅仅是组合）几何对象的可能性。正如我们将看到的，这些操作要么通过手动对给定图层中的所有几何对象应用`shapely`方法来完成，要么使用`geopandas`的包装方法自动完成：

*   `MultiLineString`转换为`LineString`s（使用`.explode`）（图 4.28）

*   `LineString`转换为`MultiPoint`s（使用`.apply`）（图 4.29）

*   `LineString`s 转换为`MultiLineString`（使用`.dissolve`）

*   `Polygon`s 转换为`MultiPolygon`（使用`.dissolve`或`.agg`）（图 4.30）

*   `Polygon`转换为`(Multi)LineString`（使用`.boundary`或`.exterior`）（在后续章节中演示，参见第 5.4.2 节）

![两个部分展示了将 MultiLineString 图层转换为 LineString 图层的过程。在 A 部分，显示了一个包含一个要素的 MultiLineString 图层，其中有三条相交的线：一条垂直线、一条水平线和一条对角线。这些线横跨整个图形。在 B 部分，使用 explode 操作将同一图层转换，结果得到三个独立的 LineString 要素，用不同颜色表示：一条从(1, 5)到(4, 3)的对角线，一条从(4, 1)到(4, 4)的垂直线，以及一条从(2, 2)到(4, 2)的水平线。](img/fig4_28.jpg)

图 4.28： 使用`.explode`将包含一个要素的`MultiLineString`图层转换为包含三个要素的`LineString`图层

![两个部分展示了将 LineString 图层转换为 MultiPoint 图层的过程。在 A 部分，显示了一个包含三个要素的 LineString 图层：一条从(1, 5)到(4, 3)的对角线，一条从(4, 1)到(4, 4)的垂直线，以及一条从(2, 2)到(4, 2)的水平线。在 B 部分，LineString 要素被转换为点，结果得到一个包含三个点的 MultiPoint 图层。这些点大致位于(1, 5)、(4, 3)、(2, 2)、(4, 2)、(4, 4)和(4, 1)。所有数据均为近似值。](img/fig4_29.jpg)

图 4.29： 使用`.apply`和`shapely`方法，将包含三个要素的`LineString`图层转换为`MultiPoint`图层（同样包含三个要素）

![A 部分展示了使用 geopandas 的 dissolve 方法融合新西兰几何对象的结果，将每个岛屿呈现为一个单一的连续形状。B 部分展示了将几何对象组合成多部分而不进行融合的结果。使用了基于 shapely 的函数，地图显示了每个岛屿内部区域之间的明显边界。在两个部分中，x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。](img/fig4_30.jpg)

图 4.30： 将新西兰的几何对象按岛屿组合成一个，分别展示了融合与不融合的情况

让我们从简单的单个几何对象转换示例开始，以说明几何转换如何在`shapely`几何对象上工作。首先，让我们创建一个`MultiPoint`（图 4.18）。

```python
multipoint = shapely.MultiPoint([(1,1), (3,3), (5,1)])
multipoint
```

可以使用`shapely.LineString`从点列表创建一个`LineString`。因此，可以通过将点传递到一个列表中，然后将它们传递给`shapely.LineString`，将`MultiPoint`转换为`LineString`（图 4.19）。在第 1.2.5 节中提到的`.geoms`属性，可以访问构成多部分几何对象的各个部分，作为一个类似于列表的可迭代对象；它是`shapely`访问几何对象内部部分的方法之一。

```python
linestring = shapely.LineString(multipoint.geoms)
linestring
```

类似地，可以使用函数`shapely.Polygon`创建一个`Polygon`，该函数接受一个点坐标序列。原则上，最后一个坐标必须等于第一个坐标，以形成一个封闭的形状。然而，`shapely.Polygon`能够自动完成最后一个坐标，因此我们可以将`MultiPoint`的所有坐标直接传递给`shapely.Polygon`（图 4.20）。

```python
polygon = shapely.Polygon(multipoint.geoms)
polygon
```

源`MultiPoint`几何对象，以及派生的`LineString`和`Polygon`几何对象显示在图 4.21 中。请注意，我们将 shapely 几何对象转换为 GeoSeries，以便能够使用`geopandas`的`.plot`方法。

```python
gpd.GeoSeries(multipoint).plot();
gpd.GeoSeries(linestring).plot();
gpd.GeoSeries(polygon).plot();
```

如上所示（图 4.19），从`MultiPoint`到`LineString`的转换是一个常见操作，它从有序的点观测（如 GPS 测量或地理标记媒体）创建线对象。这允许进行空间操作，例如计算所走路径的长度。从`MultiPoint`或`LineString`到`Polygon`的转换（图 4.20）通常用于计算面积，例如从围绕湖泊的一组 GPS 测量值或从建筑地块的角点。

我们的`LineString`几何对象可以通过将其坐标直接传递给`shapely.MultiPoint`转换回`MultiPoint`几何对象（图 4.22）。

```python
shapely.MultiPoint(linestring.coords)
```

`Polygon`（外部）坐标也可以传递给`shapely.MultiPoint`，以返回到`MultiPoint`几何对象（图 4.23）。

```python
shapely.MultiPoint(polygon.exterior.coords)
```

使用这些方法，我们可以在`Point`、`LineString`和`Polygon`几何对象之间进行转换，前提是点的数量足够（线至少需要两个点，多边形至少需要三个点）。当使用`shapely`处理多部分几何对象时，我们可以：

*   使用`.geoms[i]`访问单部分几何对象（例如，`MultiPolygon`几何对象中的每个`Polygon`），其中`i`是几何对象的索引

*   通过将后者的列表传递给构造函数函数，将单部分几何对象组合成多部分几何对象

例如，以下是如何将两个`Polygon`几何对象组合成一个`MultiPolygon`（同时使用了一个`shapely`仿射函数`shapely.affinity.translate`，它是之前使用的`geopandas` `.translate`方法的基础，参见第 4.2.4 节）（图 4.24）：

```python
multipolygon = shapely.MultiPolygon([
    polygon,
    shapely.affinity.translate(polygon.centroid.buffer(1.5), 3, 2)
])
multipolygon
```

给定`multipolygon`，以下是如何获取`Polygon`第 1 部分（图 4.25）：



```
`multipolygon.geoms[0]`
```

以及第二部分（图 4.26）：

```
`multipolygon.geoms[1]`
```

然而，使用 `geopandas` 处理多部件几何对象会更容易。得益于 `GeoDataFrame` 中的几何对象与属性相关联，我们可以追踪每个几何对象的来源：在从多部件转为单部件时复制属性（使用 `.explode`，见下文），或在从单部件转为多部件时通过聚合“折叠”属性（使用 `.dissolve`，见第 4.2.7 节）。

让我们用一个小的线图层来演示从多部件到单部件（图 4.28）然后再回到多部件（第 4.2.7 节）的过程。作为输入，我们将创建一个由三条线组成的 `MultiLineString` 几何对象（图 4.27）。

```
l1   =   shapely.LineString([(1, 5), (4, 3)])
l2   =   shapely.LineString([(4, 4), (4, 1)])
l3   =   shapely.LineString([(2, 2), (4, 2)])
ml   =   shapely.MultiLineString([l1, l2, l3])
ml
```

让我们将其放入一个 `GeoSeries`。

```
geom = gpd.GeoSeries(ml)
geom
```

```
0    MULTILINESTRING ((1 5, 4 3), (4...
dtype: geometry
```

然后，将其放入一个带有名为 `id` 属性的 `GeoDataFrame`：

```
dat = gpd.GeoDataFrame(geometry=geom, data=pd.DataFrame({'id': [1]}))
dat
```

|  | id | geometry |
| --- | --- | --- |
| 0 | 1 | MULTILINESTRING ((1 5, 4 3), (4… |

你可以将其想象为道路或河流网络。上面的图层 `dat` 只有一行，定义了所有的线。这限制了可以执行的操作数量，例如，它阻止了为每条线段添加名称或计算单条线的长度。使用我们已经熟悉的 `shapely` 方法（见上文），可以通过 `.geoms` 属性访问各个单部件几何对象（即“部件”）。

```
list(ml.geoms)
```

```
[<LINESTRING (1 5, 4 3)>, <LINESTRING (4 4, 4 1)>, <LINESTRING (2 2, 4 2)>]
```

然而，专门针对“多部件到单部件”类型的转换场景，还有一个名为 `.explode` 的方法，它可以将整个多部件 `GeoDataFrame` 转换为单部件的。其优点是保留了原始属性（如 `id`），因此我们可以追踪每个部件来自的原始多部件几何对象属性。`index_parts=True` 参数还让我们能够追踪原始多部件几何对象索引和部件索引，分别命名为 `level_0` 和 `level_1`。

```
dat1 = dat.explode(index_parts=True).reset_index()
dat1
```

|  | level_0 | level_1 | id | geometry |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | LINESTRING (1 5, 4 3) |
| 1 | 0 | 1 | 1 | LINESTRING (4 4, 4 1) |
| 2 | 0 | 2 | 1 | LINESTRING (2 2, 4 2) |

例如，这里我们看到所有的 `LineString` 几何对象都来自同一个多部件几何对象（`level_0=0`），它有三个部件（`level_1=0,1,2`）。图 4.28 展示了 `.explode` 将具有多部件几何对象的图层转换为具有单部件几何对象的图层的效果。

```
dat.plot(column='id', linewidth=7);
dat1.plot(column='level_1', linewidth=7);
```

作为旁注，让我们演示一下上述 `shapely` 类型转换方法如何转换为 `geopandas`。假设我们想将 `dat1`（一个包含三个要素的 `LineString` 类型图层）转换为一个 `MultiPoint` 类型（同样包含三个要素）的图层。回想一下，对于单个几何对象，我们使用表达式 `shapely.MultiPoint(x.coords)`，其中 `x` 是一个 `LineString`（图 4.22）。当处理 `GeoDataFrame` 时，我们将转换包装在 `.apply` 中，以将其应用于所有几何对象：

```
dat2 = dat1.copy()
dat2.geometry = dat2.geometry.apply(lambda x: shapely.MultiPoint(x.coords))
dat2
```

|  | level_0 | level_1 | id | geometry |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | MULTIPOINT (1 5, 4 3) |
| 1 | 0 | 1 | 1 | MULTIPOINT (4 4, 4 1) |
| 2 | 0 | 2 | 1 | MULTIPOINT (2 2, 4 2) |

结果如图 4.29 所示。

```
dat1.plot(column='level_1', linewidth=7);
dat2.plot(column='level_1', markersize=50);
```

相反的转换，即“单部件到多部件”，是通过 `.dissolve` 方法实现的（我们已经熟悉，见第 4.2.7 节）。例如，以下是如何从包含三个要素的 `LineString` 图层回到包含一个要素的 `MultiLineString` 图层（因为在这种情况下，只有一个组）：

```
dat1.dissolve(by='id').reset_index()
```

|  | id | geometry | level_0 | level_1 |
| --- | --- | --- | --- | --- |
| 0 | 1 | MULTILINESTRING ((1 5, 4 3), (4… | 0 | 0 |

下一个代码块是另一个示例，将 `nz` 中的 16 个多边形溶解为两个几何对象，分别代表北部和南部（即两个 `Island` 组）。

```
nz_dis1 = nz[['Island', 'Population', 'geometry']] \
    .dissolve(by='Island', aggfunc='sum') \
    .reset_index()
nz_dis1
```

|  | Island | geometry | Population |
| --- | --- | --- | --- |
| 0 | North | MULTIPOLYGON (((1865558.829 546… | 3671600.0 |
| 1 | South | MULTIPOLYGON (((1229729.735 479… | 1115600.0 |

请注意，`.dissolve` 不仅将单部件合并为多部件几何对象，还会溶解任何内部边界。因此，实际上，结果几何对象可能是单部件的（在所有部件彼此接触的情况下，与 `nz` 不同）。如果出于某种原因，我们想在*不*溶解的情况下将几何对象组合成多部件，我们可以回退到 `pandas` 的 `.agg` 方法（自定义表聚合），并补充一个 `shapely` 函数来指定我们究竟想如何将每组几何对象转换为一个新的单个几何对象。在以下示例中，例如，我们按组将 `nz` 的所有 `Polygon` 和 `MultiPolygon` 部分收集到一个包含许多独立部件的单个 `MultiPolygon` 几何对象中（即不溶解）。

```
nz_dis2 = nz \
    .groupby('Island') \
    .agg({
         'Population': 'sum',
         'geometry': lambda x: shapely.MultiPolygon(x.explode().to_list())
    }) \
    .reset_index()
nz_dis2 = gpd.GeoDataFrame(nz_dis2).set_geometry('geometry').set_crs(nz.crs)
nz_dis2
```

|  | Island | Population | geometry |
| --- | --- | --- | --- |
| 0 | North | 3671600.0 | MULTIPOLYGON (((1745493.196 600… |
| 1 | South | 1115600.0 | MULTIPOLYGON (((1557042.169 531… |

最后两个结果 `nz_dis1` 和 `nz_dis2`（分别对应溶解和不溶解）之间的差异在打印输出中并不明显：在两种情况下，我们都得到了一个包含两个 `MultiPolygon` 类型要素的图层。然而，在第一种情况下内部边界被溶解了，而在第二种情况下则没有。这在图 4.30 中得到了说明：

```
nz_dis1.plot(color='lightgrey', edgecolor='black');
nz_dis2.plot(color='lightgrey', edgecolor='black');
```

同样值得注意的是 `GeoSeries` 的 `.boundary` 和 `.exterior` 属性，它们用于将多边形转换为线，分别包含或不包含内部环（见第 5.4.2 节）。

## 4.3 栅格数据的几何操作

栅格几何操作包括图像的平移、翻转、镜像、缩放、旋转或扭曲。这些操作对于各种应用都是必要的，包括地理配准，用于允许图像叠加在具有已知 CRS 的精确地图上（Liu and Mason 2009）。存在多种地理配准技术，包括：

*   基于已知地面控制点的地理配准
*   正射配准，它还考虑了局部地形
*   图像配准用于组合从不同传感器拍摄的同一事物的图像，通过将一个图像与另一个图像对齐（在坐标系和分辨率方面）



Python 对于前两点来说相当不适用，因为这些通常需要手动干预，这也是为什么它们通常借助专用 GIS 软件来完成。另一方面，在 Python 中对齐多个图像是可行的，本节将展示如何操作。这通常涉及更改图像的范围、分辨率和原点。当然，匹配的投影也是必需的，但这已经在第 6.8 节中涵盖了。

无论如何，对单个栅格图像执行几何操作还有其他原因。例如，聚合栅格的一个常见原因是减少运行时间或节省磁盘空间。当然，这种方法仅在当前任务允许栅格数据具有更粗分辨率的情况下才推荐使用。

### 4.3.1 范围和原点

在合并或对栅格执行地图代数时，它们的分辨率、投影、原点和/或范围必须匹配。否则，我们如何将一个分辨率为 0.2 十进制度的栅格值与另一个分辨率为 1 十进制度的栅格值相加？当我们希望合并来自不同传感器、具有不同投影和分辨率的卫星图像时，也会出现同样的问题。我们可以通过对齐栅格来处理这种不匹配。通常，栅格对齐是通过重采样完成的——这样可以保证栅格精确匹配（第 4.3.3 节）。然而，有时手动修改栅格的位置和范围（通过添加或删除行和列，或修改原点，即轻微移动栅格）会很有用。有时，手动修改栅格范围和位置的原因并非为了与第二个栅格对齐。例如，在焦点操作之前向栅格添加额外的行和列可能很有用，这样更容易处理边缘。

让我们演示第一个操作，栅格填充。首先，我们将读取 `elev.tif` 的值数组：

```python
r = src_elev.read(1)
r
```

```
array([[ 1,    2,    3,    4,    5,    6],
       [ 7,    8,    9,   10,   11,   12],
       [13,   14,   15,   16,   17,   18],
       [19,   20,   21,   22,   23,   24],
       [25,   26,   27,   28,   29,   30],
       [31,   32,   33,   34,   35,   36]], dtype=uint8)
```

要填充一个 `ndarray`，我们可以使用 `np.pad` 函数。该函数接受一个数组和一个形式为 `((rows_top,rows_bottom),(columns_left, columns_right))` 的元组。此外，我们可以使用 `constant_values` 指定用于填充的值（例如，18）。例如，这里我们在 `r` 的两侧各填充一行额外的行和两列额外的列，得到数组 `r_pad`：

```python
rows = 1
cols = 2
r_pad = np.pad(r, ((rows,rows),(cols,cols)), constant_values=18)
r_pad
```

```
array([[18,   18,   18,   18,   18,   18,   18,   18,   18,   18],
       [18,   18,    1,    2,    3,    4,    5,    6,   18,   18],
       [18,   18,    7,    8,    9,   10,   11,   12,   18,   18],
       [18,   18,   13,   14,   15,   16,   17,   18,   18,   18],
       [18,   18,   19,   20,   21,   22,   23,   24,   18,   18],
       [18,   18,   25,   26,   27,   28,   29,   30,   18,   18],
       [18,   18,   31,   32,   33,   34,   35,   36,   18,   18],
       [18,   18,   18,   18,   18,   18,   18,   18,   18,   18]], dtype=uint8)
```

然而，为了使 `r_pad` 能用于任何空间操作，我们还必须更新其变换矩阵。每当我们向左侧添加额外的列，或向顶部添加额外的行时，栅格的*原点*就会改变。为了反映这一事实，我们必须取“原始”原点并加上所需的像素宽度或高度的倍数（即栅格分辨率步长）。栅格的变换矩阵可以从栅格文件元数据（第 1.3.2 节）中获取，或者作为快捷方式，通过栅格文件连接的 `.transform` 属性获取。例如，下一个代码块显示了 `elev.tif` 的变换矩阵。

```python
src_elev.transform
```

```
Affine(0.5, 0.0, -1.5,
       0.0, -0.5, 1.5)
```

从变换矩阵中，我们可以提取原点。

```python
xmin, ymax = src_elev.transform[2], src_elev.transform[5]
xmin, ymax
```

```
(-1.5, 1.5)
```

我们还可以获取数据的分辨率，即两个相邻像素之间的距离。

```python
dx, dy = src_elev.transform[0], src_elev.transform[4]
dx, dy
```

```
(0.5, -0.5)
```

这两部分信息足以计算填充后栅格的新原点（`xmin_new`, `ymax_new`）。

```python
xmin_new = xmin - dx * cols
ymax_new = ymax - dy * rows
xmin_new, ymax_new
```

```
(-2.5, 2.0)
```

使用更新后的原点，我们可以更新变换矩阵（第 1.3.2 节）。请记住，最后两个参数的含义是 `xsize`、`ysize`，因此我们需要传递 `dy` 的绝对值（因为它是负数）。

```python
new_transform = rasterio.transform.from_origin(
    west=xmin_new,
    north=ymax_new,
    xsize=dx,
    ysize=abs(dy)
)
new_transform
```

```
Affine(0.5, 0.0, -2.5,
       0.0, -0.5, 2.0)
```

图 4.31 显示了填充后的栅格，以及原始 `elev.tif` 的轮廓（红色），表明原点已正确移动，并且 `new_transform` 工作正常。

```python
fig, ax = plt.subplots()
rasterio.plot.show(r_pad, transform=new_transform, cmap='Greys', ax=ax)
elev_bbox = gpd.GeoSeries(shapely.box(*src_elev.bounds))
elev_bbox.plot(color='none', edgecolor='red', ax=ax);
```

![一个填充后的栅格网格，原始范围用轮廓标出。x 轴范围从 -2 到 2，y 轴范围从 -2 到 2。原始栅格（由边界突出显示）在两个轴上大约从 -1.5 延伸到 1.5。边界内的网格由从底部深色到顶部浅色的阴影方块组成，表示不同的高程值，而边界外的填充区域则用单一阴影表示。](img/fig4_31.jpg)

图 4.31： 填充后的 `elev.tif` 栅格，以及原始 `elev.tif` 栅格的范围（红色）

我们不仅可以填充时移动栅格原点，还可以在任何其他用例中移动，只需更改其变换矩阵。效果是栅格将被移动（这类似于用于移动矢量图层的 `.translate`，参见第 4.2.4 节）。在实际场景中很少需要手动将栅格移动任意距离，但至少了解如何操作有助于更好地理解*栅格原点*的概念。例如，让我们将 `elev.tif` 的原点移动 `(-0.25,0.25)`。首先，我们需要计算新的原点。

```python
xmin_new = xmin - 0.25   # 将 xmin 向左移动
ymax_new = ymax + 0.25   # 将 ymax 向上移动
xmin_new, ymax_new
```

```
(-1.75, 1.75)
```

要向其他方向移动原点，我们应该相应地更改两个运算符（–, +）。

然后，与填充时相同（见上文），我们创建一个更新的变换矩阵。

```python
new_transform = rasterio.transform.from_origin(
    west=xmin_new,
    north=ymax_new,
    xsize=dx,
    ysize=abs(dy)
)
new_transform
```

```
Affine(0.5, 0.0, -1.75,
       0.0, -0.5, 1.75)
```

图 4.32 显示了移动后的栅格和原始 `elev.tif` 栅格的轮廓（红色）。

```python
fig, ax = plt.subplots()
rasterio.plot.show(r, transform=new_transform, cmap='Greys', ax=ax)
elev_bbox.plot(color='none', edgecolor='red', ax=ax);
```



![一个栅格网格，其原始范围用轮廓线标出，显示高程栅格向右上方平移了 (0.25, 0.25)。x 轴范围从-1.5 到 1.5，y 轴范围从-1.5 到 1.5。边界线标记了栅格的原始范围，而平移后的栅格略有错位，超出了原始边界。网格方块从底部的深色渐变到顶部的浅色，表示高程变化。平移后的栅格保持了这种渐变，但相对于原始范围发生了位移。](img/fig4_32.jpg)

图 4.32： `elev.tif` 栅格向右上方平移了 (0.25, 0.25)，及其原始范围（红色）

### 4.3.2 聚合与分解

栅格数据集根据其分辨率而变化，从能够看到单个树木的高分辨率数据集，到覆盖地球大片区域的低分辨率数据集。栅格数据集可以被转换以降低（聚合）或提高（分解）其分辨率，原因多种多样。例如，聚合可用于减少栅格存储和后续步骤的计算资源需求，而分解可用于匹配其他数据集或增加细节。

例如，我们在此将 `dem.tif` 的空间分辨率改变 5 倍（图 4.33）。要使用 **rasterio** 聚合栅格，我们需经过两个步骤：

*   将栅格值（使用 `.read`）读入一个与原始 `.shape` 不同的 `out_shape` 中
*   根据 `out_shape` 更新 `transform`

![在 A 部分，显示了原始栅格，x 轴范围从 795,000 到 798,000，y 轴范围从 8,932,000 到 8,935,000。栅格显示了一个平滑的渐变，从下部区域的较深色调过渡到上部区域的较亮色调，表示高程或值的变化。在 B 部分，显示了聚合后的栅格，具有相同的 x 轴和 y 轴范围，但由于重采样，值变得更粗糙。栅格现在显示了更大、更块状的颜色区域，但保持了整体的渐变模式。](img/fig4_33.jpg)

图 4.33： 使用平均重采样将栅格聚合 5 倍

让我们使用 `dem.tif` 文件来演示。注意栅格的原始形状；它有 117 行和 117 列。

```
src.read(1).shape
```

```
(117, 117)
```

同时注意 `transform`，它告诉我们栅格分辨率约为 30.85 *m*。

```
src.transform
```

```
Affine(30.849999999999604, 0.0, 794599.1076146346,
       0.0, -30.84999999999363, 8935384.324602526)
```

要进行聚合，我们不是像通常那样使用 `src.read(1)` 读取栅格值，而是可以指定 `out_shape` 将值读入不同的形状。这里，我们计算一个缩小 5 倍的新形状，即行数和列数乘以 0.2。我们必须截断任何部分行和列，例如使用 `int`。每个新像素现在是从大约 5 × 5 = 25 个“旧”栅格值中获取或重采样得到的。通过 `resampling` 参数选择合适的*重采样方法*至关重要。这里我们使用 `rasterio.enums.Resampling.average`，即新的“大”像素值是所有重合小像素的平均值，这对于 `dem.tif` 中的高程数据是合理的。有关其他可用方法的列表，请参见 第 4.3.3 节。

```
factor = 0.2
r = src.read(1,
    out_shape=(
        int(src.height * factor),
        int(src.width * factor)
        ),
    resampling=rasterio.enums.Resampling.average
)
```

正如预期，结果数组 `r` 的维度大约小了 5 倍，如下所示。

```
r.shape
```

```
(23, 23)
```

接下来要做的是第二步，更新 `transform`，同时考虑栅格形状的变化。这可以使用 `.transform.scale` 完成，如下所示。

```
new_transform = src.transform * src.transform.scale(
    (src.width / r.shape[1]),
    (src.height / r.shape[0])
)
new_transform
```

```
Affine(156.93260869565017, 0.0, 794599.1076146346,
       0.0, -156.9326086956198, 8935384.324602526)
```

图 4.33 显示了原始栅格和聚合后的栅格。

```
rasterio.plot.show(src);
rasterio.plot.show(r, transform=new_transform);
```

这是演示导出具有修改后维度和变换矩阵的栅格的好机会。我们可以使用 `update` 方法更新写入所需的栅格元数据。

```
dst_kwargs = src.meta.copy()
dst_kwargs.update({
    'transform': new_transform,
    'width': r.shape[1],
    'height': r.shape[0],
})
dst_kwargs
```

```
{'driver': 'GTiff',
 'dtype': 'float32',
 'nodata': nan,
 'width': 23,
 'height': 23,
 'count': 1,
 'crs': CRS.from_epsg(32717),
 'transform': Affine(156.93260869565017, 0.0, 794599.1076146346,
        0.0, -156.9326086956198, 8935384.324602526)}
```

然后我们可以以写入模式创建一个新文件 (`dem_agg5.tif`)，并将聚合数组 `r` 的值写入文件的第 1 个波段（有关使用 **rasterio** 写入栅格文件的详细说明，请参见 第 7.6.2 节）。

```
dst = rasterio.open('output/dem_agg5.tif', 'w', **dst_kwargs)
dst.write(r, 1)
dst.close()
```

相反的操作，即分解，是指我们增加栅格对象的分辨率。可以使用任何支持的重采样方法（参见 第 4.3.3 节）。然而，由于我们实际上不是在汇总信息，而是将一个大像素的值转移到多个小像素中，因此使用以下方法是有意义的：

*   最近邻重采样 (`rasterio.enums.Resampling.nearest`)，当我们希望保持原始值不变时，因为修改它们将是不正确的（例如在分类栅格中）
*   平滑技术，如双线性重采样 (`rasterio.enums.Resampling.bilinear`)，当我们希望较小的像素反映原始值之间的渐变时，例如当分解后的栅格用于可视化目的时

要分解栅格，我们遵循与聚合完全相同的工作流程，只是使用不同的缩放因子，例如 `factor=5` 而不是 `factor=0.2`，即*增加*栅格像素的数量而不是减少。在下面的示例中，我们使用双线性插值进行分解，以获得平滑的高分辨率栅格。

```
factor = 5
r2 = src.read(1,
    out_shape=(
        int(src.height * factor),
        int(src.width * factor)
        ),
    resampling=rasterio.enums.Resampling.bilinear
)
```

正如预期，分解后的栅格的维度这次比原始维度大约大了 5 倍。

```
r2.shape
```

```
(585, 585)
```

要计算新的 `transform`，我们使用与聚合相同的表达式，只是使用新的 `r2` 形状。

```
new_transform2 = src.transform * src.transform.scale(
    (src.width / r2.shape[1]),
    (src.height / r2.shape[0])
)
new_transform2
```

```
Affine(6.169999999999921, 0.0, 794599.1076146346,
       0.0, -6.169999999998726, 8935384.324602526)
```

原始栅格 `dem.tif` 已经相当详细，因此在将其与分解结果一起绘制时，很难看出任何差异。放大栅格的一小部分效果更好。图 4.34 显示了原始栅格和分解后栅格的左上角，展示了通过分解增加的像素数量。

```
rasterio.plot.show(src.read(1)[:5, :5], transform=src.transform);
rasterio.plot.show(r2[:25, :25], transform=new_transform2);
```



![在 A 部分，原始栅格被显示，x 轴范围从 794,600 到 794,740，y 轴范围从 240 到 380。栅格由大块的方形像素组成，颜色从左下角向右上角过渡。在 B 部分，重采样后的栅格显示在相同的 x 轴和 y 轴范围内，由于双线性重采样，颜色之间的过渡更精细、更平滑，导致渐变区域内细节更丰富。](img/fig4_34.jpg)

图 4.34： 使用双线性重采样将栅格分辨率提高 5 倍。仅显示了栅格的一小部分（左上角），以放大并展示重采样的效果。

导出重采样后栅格的代码与上面用于聚合栅格的代码相同。

### 4.3.3 重采样

栅格聚合和重采样（第 4.3.2 节）仅适用于我们只想通过固定因子改变栅格分辨率的情况。然而，当我们有两个或多个具有不同分辨率和原点的栅格时该怎么办？这就是重采样的作用——一个为新像素位置计算值的过程。简而言之，此过程获取原始栅格的值，并为具有自定义分辨率和原点的目标栅格重新计算新值（图 4.35）。

![三个部分比较了原始栅格与两种不同重采样方法的结果。](img/fig4_35.jpg) <details id="kfig4_35"><summary>图 4.35 的详细描述</summary>

在标记为“输入”的 A 部分，原始栅格被显示，x 轴范围从 795,000 到 798,000，y 轴范围从 8,932,000 到 8,935,000。栅格显示了一个平滑的颜色渐变，从低区域向高区域过渡，表示高程或数值变化。在标记为“最近邻”的 B 部分，x 轴和 y 轴范围保持不变，但由于最近邻重采样方法，栅格显得更块状，块与块之间有明显的颜色变化。在标记为“最大值”的 C 部分，x 轴和 y 轴范围再次相同，栅格显示出与 B 部分类似的块状区域，但更强调顶部的较亮区域，这是最大值重采样方法的结果。</details>

图 4.35： 原始栅格 `dem.tif` 和两种不同重采样方法的结果

有几种方法可以为具有不同分辨率/原点的栅格估算值（图 4.35）。主要的重采样方法包括：

*   最近邻——将原始栅格中最近单元格的值分配给目标栅格的单元格。这是一种快速简单的技术，通常适用于重采样分类栅格

*   双线性插值——将原始栅格中四个最近单元格的加权平均值分配给目标栅格的单元格。这是适用于连续栅格的最快方法

*   三次插值——使用原始栅格中 16 个最近单元格的值来确定输出单元格值，应用三阶多项式函数。用于连续栅格，与双线性插值相比，结果表面更平滑，但计算要求更高

*   三次样条插值——也使用原始栅格中 16 个最近单元格的值来确定输出单元格值，但应用三次样条（分段三阶多项式函数）。用于连续栅格

*   Lanczos 窗口化 sinc 重采样——使用原始栅格中 36 个最近单元格的值来确定输出单元格值。用于连续栅格

*   此外，我们可以使用简单的汇总方法，考虑与目标像素重合的所有像素，例如平均值（图 4.33）、最小值、最大值（图 4.35）、中位数、众数和总和

上述解释强调，只有最近邻重采样适用于分类栅格，而所有其他方法都可以用于连续栅格（但结果不同）。

使用 `rasterio`，可以通过 `rasterio.warp.reproject` 函数进行重采样。为了澄清这个命名约定，请注意栅格*重投影*与*重采样*没有根本区别——区别仅在于目标网格是否与源具有相同的坐标参考系统（重采样）或不同的坐标参考系统（重投影）。换句话说，重投影是*重采样*到一个具有不同坐标参考系统的网格中。因此，重采样和重投影都使用相同的函数 `rasterio.warp.reproject` 完成。我们将在第 6.8 节中演示使用 `rasterio.warp.reproject` 进行*重投影*。

`rasterio.warp.reproject` 所需的信息，无论是重采样还是重投影，包括：

*   源和目标*坐标参考系统*。在重采样时，它们可能相同；在重投影时，则不同

*   源和目标*仿射变换*

重要的是，`rasterio.warp.reproject` 可以处理文件连接，例如以写入（`'w'`）模式连接到输出文件。这使得该函数对大型栅格非常高效。

目标和源坐标参考系统很容易指定，取决于我们的选择。源变换也可以通过源文件连接的 `.transform` 属性轻松获得。唯一复杂的部分是确定*目标变换*。在重采样时，变换通常从*模板*栅格（例如我们希望源栅格匹配的现有栅格文件）或从目标网格的数值规范（见下文）导出。否则，当精确网格不重要时，我们可以简单地聚合或重采样我们的栅格，如上所示（第 4.3.2 节）。（注意，在*重投影*时，目标变换更难确定，因此我们进一步使用 `rasterio.warp.calculate_default_transform` 函数来计算它，如第 6.8 节所示。）

最后，重采样方法通过 `rasterio.warp.reproject` 的 `resampling` 参数指定。默认是最近邻重采样。然而，如上所述，您应该意识到重采样方法之间的区别，并根据数据类型（连续/分类）、输入和输出分辨率以及重采样目的选择适当的方法。`resampling` 的可能参数包括：

*   `rasterio.enums.Resampling.nearest`——最近邻

*   `rasterio.enums.Resampling.bilinear`——双线性

*   `rasterio.enums.Resampling.cubic`——三次

*   `rasterio.enums.Resampling.lanczos`——Lanczos 窗口化

*   `rasterio.enums.Resampling.average`——平均值

*   `rasterio.enums.Resampling.mode`——众数，即最常见的值

*   `rasterio.enums.Resampling.min`——最小值

*   `rasterio.enums.Resampling.max`——最大值

*   `rasterio.enums.Resampling.med`——中位数

*   `rasterio.enums.Resampling.sum`——总和

让我们演示重采样到一个通过数值约束指定的目标网格，例如范围和分辨率。同样，这些可以手动指定（如此处所示），或从我们希望匹配的模板栅格元数据中获取。请注意，目标网格的分辨率比 `dem.tif` 的原始分辨率（约 30 *米*）粗约 10 倍（300 *米*）（图 4.35）。

```
xmin = 794650
xmax = 798250
ymin = 8931750
ymax = 8935350
res = 300
```

基于这些约束的相应变换可以使用 `rasterio.transform.from_origin` 函数创建，如下所示：

```
dst_transform = rasterio.transform.from_origin(
    west=xmin,
    north=ymax,
    xsize=res,
    ysize=res
)
dst_transform
```

```
Affine(300.0, 0.0, 794650.0,
       0.0, -300.0, 8935350.0)
```



假设我们需要重采样到由现有模板栅格指定的网格中，我们可以跳过这一步，直接从模板文件中读取变换信息，例如 `rasterio.open('template.tif').transform`。

我们可以继续创建目标文件连接。为此，我们还需要知道栅格的尺寸，这可以从范围和分辨率推导出来。

```
width = int((xmax - xmin) / res)
height = int((ymax - ymin) / res)
width, height
```

```
(12, 12)
```

现在我们可以创建目标文件连接了。我们使用与源文件相同的元数据，除了尺寸和变换信息，它们将有所不同并反映重采样过程。

```
dst_kwargs = src.meta.copy()
dst_kwargs.update({
    'transform': dst_transform,
    'width': width,
    'height': height
})
dst = rasterio.open('output/dem_resample_nearest.tif', 'w', **dst_kwargs)
```

最后，我们使用函数 `rasterio.warp.reproject` 进行重投影。请注意，源和目标是通过应用于两个文件连接的 `rasterio.band` 指定的，这反映了我们操作的是栅格的特定图层。这里使用的重采样方法是最近邻重采样 (`rasterio.enums.Resampling.nearest`)。

```
rasterio.warp.reproject(
    source=rasterio.band(src, 1),
    destination=rasterio.band(dst, 1),
    src_transform=src.transform,
    src_crs=src.crs,
    dst_transform=dst_transform,
    dst_crs=src.crs,
    resampling=rasterio.enums.Resampling.nearest
)
```

```
(Band(ds=<open DatasetWriter name='output/dem_resample_nearest.tif' mode='w'>,
      bidx=1, dtype='float32', shape=(12, 12)),
 Affine(300.0, 0.0, 794650.0,
        0.0, -300.0, 8935350.0))
```

最后，我们关闭文件连接，从而完成包含重采样结果的新文件 `output/dem_resample_nearest.tif` 的创建 (图 4.35)。

```
dst.close()
```

这里是另一段代码，仅用于演示不同的重采样方法，即最大值重采样，也就是说，每个新像素都获取与其重叠的所有原始像素中的最大值 (图 4.35)。请注意，`rasterio.warp.reproject` 函数调用中的所有参数与前一个示例相同，只是重采样方法不同。

```
dst = rasterio.open('output/dem_resample_maximum.tif', 'w', **dst_kwargs)
rasterio.warp.reproject(
    source=rasterio.band(src, 1),
    destination=rasterio.band(dst, 1),
    src_transform=src.transform,
    src_crs=src.crs,
    dst_transform=dst_transform,
    dst_crs=src.crs,
    resampling=rasterio.enums.Resampling.max
)
dst.close()
```

原始栅格 `dem.tif` 和两个重采样结果 `dem_resample_nearest.tif` 和 `dem_resample_maximum.tif` 如 图 4.35 所示。

```
# Input
fig, ax = plt.subplots(figsize=(4,4))
rasterio.plot.show(src, ax=ax);
# Nearest neighbor
fig, ax = plt.subplots(figsize=(4,4))
rasterio.plot.show(rasterio.open('output/dem_resample_nearest.tif'), ax=ax);
# Maximum
fig, ax = plt.subplots(figsize=(4,4))
rasterio.plot.show(rasterio.open('output/dem_resample_maximum.tif'), ax=ax);
```

# 5 栅格-矢量交互

DOI: [10.1201/9781003379911-5](https://doi.org/10.1201/9781003379911-5)

## 前提条件

本章需要导入以下包：

```
import os
import math
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import shapely
import geopandas as gpd
import rasterio
import rasterio.plot
import rasterio.mask
import rasterio.features
import rasterstats
```

它还依赖于以下数据文件：

```
src_srtm = rasterio.open('data/srtm.tif')
src_nlcd = rasterio.open('data/nlcd.tif')
src_grain = rasterio.open('output/grain.tif')
src_elev = rasterio.open('output/elev.tif')
src_dem = rasterio.open('data/dem.tif')
zion = gpd.read_file('data/zion.gpkg')
zion_points = gpd.read_file('data/zion_points.gpkg')
cycle_hire_osm = gpd.read_file('data/cycle_hire_osm.gpkg')
us_states = gpd.read_file('data/us_states.gpkg')
nz = gpd.read_file('data/nz.gpkg')
src_nz_elev = rasterio.open('data/nz_elev.tif')
```

## 5.1 引言

本章重点介绍栅格和矢量地理数据模型之间的交互，这两者在 第 1 章 中已介绍。它包括三种主要技术：

*   使用矢量对象进行栅格裁剪和掩膜 (第 5.2 节)

*   使用不同类型的矢量数据提取栅格值 (第 5.3 节)

*   栅格-矢量转换 (第 5.4 节 和 第 5.5 节)

这些概念使用前几章的数据进行演示，以理解它们在现实世界中的潜在应用。

## 5.2 栅格掩膜和裁剪

许多地理数据项目涉及整合来自许多不同来源的数据，例如遥感图像（栅格）和行政边界（矢量）。通常，输入栅格数据集的范围大于感兴趣的区域。在这种情况下，栅格*掩膜、裁剪*或两者兼有，有助于统一输入数据的空间范围 (图 5.2 (b) 和 (c)，以及以下两个示例，说明了掩膜和裁剪之间的区别)。这两种操作都减少了对象内存使用以及后续分析步骤的相关计算资源，并且可能是创建涉及栅格数据的精美地图之前的必要预处理步骤。

我们将使用两个图层来说明栅格裁剪：

*   代表海拔（以米为单位，高于海平面）的 `srtm.tif` 栅格，位于犹他州西南部：一个名为 `src_srtm` 的 `rasterio` 文件连接 (图 5.2 (a))

*   代表锡安国家公园边界的 `zion.gpkg` 矢量图层 (一个名为 `zion` 的 GeoDataFrame)

目标对象和裁剪对象必须具有相同的投影。由于与栅格相比，重新投影矢量图层更容易且更精确，我们使用以下表达式将矢量图层 `zion` 重新投影到栅格 `src_srtm` 的 CRS (第 6.7 节)。

```
zion = zion.to_crs(src_srtm.crs)
```

要掩膜图像，即将所有不与 `zion` 多边形相交的像素转换为“无数据”，我们使用 `rasterio.mask.mask` 函数。

```
out_image_mask, out_transform_mask = rasterio.mask.mask(
    src_srtm,
    zion.geometry,
    crop=False,
    nodata=9999
)
```

请注意，我们需要根据数据类型在有效范围内选择并指定一个“无数据”值。由于 `srtm.tif` 的类型是 `uint16`（我们如何检查？），我们选择 9999（一个保证不会出现在栅格中的正整数）。另请注意，`rasterio` 不直接支持 `geopandas` 数据结构，因此我们需要传递一个 `shapely` 几何对象的“集合”：一个 GeoSeries（见上文）或一个 `shapely` 几何对象列表（见下一个示例）都可以。输出由两个对象组成。第一个是包含掩膜值的 `out_image` 数组。

```
out_image_mask
```

```
array([[[9999,   9999, 9999, ..., 9999, 9999, 9999],
        [9999,   9999, 9999, ..., 9999, 9999, 9999],
        [9999,   9999, 9999, ..., 9999, 9999, 9999],
        ...,
        [9999,   9999, 9999, ..., 9999, 9999, 9999],
        [9999,   9999, 9999, ..., 9999, 9999, 9999],
        [9999,   9999, 9999, ..., 9999, 9999, 9999]]], dtype=uint16)
```

第二个是一个新的变换矩阵 `out_transform`。

```
out_transform_mask
```

```
Affine(0.0008333333332777796, 0.0, -113.23958321278403,
       0.0, -0.0008333333332777843, 37.512916763165805)
```

请注意，掩膜（不裁剪！）不会修改栅格范围。因此，新的变换与原始变换 (`src_srtm.transform`) 相同。



不幸的是，`out_image` 和 `out_transform` 对象不包含任何表明 9999 代表‘无数据’的信息。要将此信息与栅格关联起来，我们必须将其与相应的元数据一起写入文件。例如，要将遮罩后的栅格写入文件，我们首先需要修改元数据中的‘无数据’设置。

```python
dst_kwargs = src_srtm.meta
dst_kwargs.update(nodata=9999)
dst_kwargs
```

```python
{'driver': 'GTiff',
 'dtype': 'uint16',
 'nodata': 9999,
 'width': 465,
 'height': 457,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.0008333333332777796, 0.0, -113.23958321278403,
        0.0, -0.0008333333332777843, 37.512916763165805)}
```

然后，我们可以使用更新后的元数据对象将遮罩后的栅格写入文件。

```python
new_dataset = rasterio.open('output/srtm_masked.tif', 'w', **dst_kwargs)
new_dataset.write(out_image_mask)
new_dataset.close()
```

现在，我们可以重新导入栅格，并检查‘无数据’值是否已正确设置。

```python
src_srtm_mask = rasterio.open('output/srtm_masked.tif')
```

`.meta` 属性包含 `nodata` 条目。现在，任何相关操作（例如绘图，参见图 5.2 (b)）都会考虑‘无数据’值。

```python
src_srtm_mask.meta
```

```python
{'driver': 'GTiff',
 'dtype': 'uint16',
 'nodata': 9999.0,
 'width': 465,
 'height': 457,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.0008333333332777796, 0.0, -113.23958321278403,
        0.0, -0.0008333333332777843, 37.512916763165805)}
```

相关的操作——裁剪，会将栅格范围缩小到矢量图层的范围：

*   要*同时*进行裁剪和遮罩，我们可以使用 `rasterio.mask.mask`，与上面遮罩操作相同，同时设置 `crop=True`（图 5.2 (d)）

*   要*仅*进行裁剪，*不*进行遮罩，我们可以获取矢量图层的边界框多边形，然后使用该多边形进行裁剪，同样结合 `crop=True`（图 5.2 (c)）

对于仅裁剪的示例，`zion` 的范围多边形可以使用 `.union_all().envelope` 作为 `shapely` 几何对象获取（图 5.1）。

```python
bb = zion.union_all().envelope
bb
```

![一个填充浅色阴影、带有深色轮廓的方形边界框。](img/fig5_1.jpg)

图 5.1： `zion` 图层的边界框‘多边形’几何体

![四个部分分别显示原始栅格、遮罩后、裁剪后以及遮罩加裁剪后的图像。](img/fig5_2.jpg) <details id="kfig5_2"><summary>图 5.2 的详细描述</summary>

在 A 部分，x 轴范围从 -113.2 到 -112.9，y 轴范围从 37.15 到 37.50。栅格显示了一个高程梯度，颜色从低洼区域的较深色调过渡到较高区域的较亮色调，深色轮廓勾勒出关注区域。在 B 部分，显示了相同的 x 轴和 y 轴范围，但边界外的栅格被移除，仅保留边界内的数据。在 C 部分，栅格沿边界被裁剪。在 D 部分，栅格同时被遮罩和裁剪，仅保留边界内的高程数据。</details>

图 5.2： 栅格遮罩与裁剪

现在，该范围可用于遮罩。这里，我们还使用了 `all_touched=True` 选项，以便部分与范围重叠的像素也包含在输出中。

```python
out_image_crop, out_transform_crop = rasterio.mask.mask(
    src_srtm,
    [bb],
    crop=True,
    all_touched=True,
    nodata=9999
)
```

在裁剪的情况下，没有特别的理由将结果写入文件以便于绘图，就像其他两个示例那样，因为没有‘无数据’值（图 5.2 (c)）。

最后，第三个示例是同时执行裁剪和遮罩操作，使用 `rasterio.mask.mask` 并设置 `crop=True`，传递 `zion.geometry`。

```python
out_image_mask_crop, out_transform_mask_crop = rasterio.mask.mask(
    src_srtm,
    zion.geometry,
    crop=True,
    nodata=9999
)
```

在将结果写入文件时，这里至关重要的是更新 `transform` 和尺寸，因为它们因裁剪而被修改。还要注意，`out_image_mask_crop` 是一个三维数组（即使在这种情况下它只有一个波段），因此行数和列数分别在 `.shape[1]` 和 `.shape[2]` 中（而不是 `.shape[0]` 和 `.shape[1]`）。

```python
dst_kwargs = src_srtm.meta
dst_kwargs.update({
    'nodata': 9999,
    'transform': out_transform_mask_crop,
    'width': out_image_mask_crop.shape[2],
    'height': out_image_mask_crop.shape[1]
})
new_dataset = rasterio.open(
    'output/srtm_masked_cropped.tif',
    'w',
    **dst_kwargs
)
new_dataset.write(out_image_mask_crop)
new_dataset.close()
```

让我们也为新创建的文件 `srtm_masked_cropped.tif` 创建一个文件连接，以便绘制它（图 5.2 (d)）。

```python
src_srtm_mask_crop = rasterio.open('output/srtm_masked_cropped.tif')
```

图 5.2 显示了原始栅格以及三种遮罩和/或裁剪的结果。

```python
# 原始
fig, ax = plt.subplots(figsize=(3.5, 3.5))
rasterio.plot.show(src_srtm, ax=ax)
zion.plot(ax=ax, color='none', edgecolor='black');
# 遮罩后
fig, ax = plt.subplots(figsize=(3.5, 3.5))
rasterio.plot.show(src_srtm_mask, ax=ax)
zion.plot(ax=ax, color='none', edgecolor='black');
# 裁剪后
fig, ax = plt.subplots(figsize=(3.5, 3.5))
rasterio.plot.show(out_image_crop, transform=out_transform_crop, ax=ax)
zion.plot(ax=ax, color='none', edgecolor='black');
# 遮罩+裁剪后
fig, ax = plt.subplots(figsize=(3.5, 3.5))
rasterio.plot.show(src_srtm_mask_crop, ax=ax)
zion.plot(ax=ax, color='none', edgecolor='black');
```

## 5.3 栅格提取

栅格提取是根据一个（通常是矢量的）地理‘选择器’对象，识别并返回在特定位置与‘目标’栅格相关联的值的过程。栅格提取的反向操作——基于矢量对象分配栅格单元值——是栅格化，在第 5.4 节中描述。

在以下示例中，我们使用一个名为 `rasterstats` 的包，它专门用于提取栅格值：

*   提取到*点*（第 5.3.1 节）或*线*（第 5.3.2 节），通过 `rasterstats.point_query` 函数

*   提取到*多边形*（第 5.3.3 节），通过 `rasterstats.zonal_stats` 函数

### 5.3.1 提取到点

最简单的栅格提取类型是获取特定点处的栅格单元值。为了演示提取到点，我们将使用 `zion_points`，它包含锡安国家公园内的 30 个位置样本（图 5.3）。

```python
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm, ax=ax)
zion_points.plot(ax=ax, color='black', edgecolor='white');
```

![一张锡安国家公园地图，显示了叠加在高程梯度上的 30 个点位置。x 轴范围从 -113.2 到 -112.9，y 轴范围从 37.15 到 37.50。背景栅格显示高程，带有颜色渐变。30 个点位置由实心圆表示，分布在整个公园内，主要集中在地图的中部和左上部分。](img/fig5_3.jpg)

图 5.3： 锡安国家公园内的 30 个点位置，背景为高程

以下表达式使用 `rasterstats.point_query` 根据 `zion_points` 从 `srtm.tif` 中提取高程值。

```python
result1 = rasterstats.point_query(
    zion_points,
    src_srtm.read(1),
    nodata = src_srtm.nodata,
    affine = src_srtm.transform,
    interpolate='nearest'
)
```



前两个参数是矢量图层和包含栅格值的数组。`nodata`和`affine`参数用于将数组值对齐到坐标参考系，并正确处理‘无数据’标记。最后，`interpolate`参数控制单元格值分配给点的方式；`interpolate='nearest'`通常更有意义，而另一个选项`interpolate='bilinear'`是默认值。

或者，我们可以将栅格文件路径传递给`rasterstats.point_query`，在这种情况下，`nodata`和`affine`不是必需的，因为函数可以直接从栅格文件中理解这些属性。

```python
result2 = rasterstats.point_query(
    zion_points,
    'data/srtm.tif',
    interpolate='nearest'
)
```

无论哪种方式，结果对象都是一个栅格值列表，对应于`zion_points`。例如，以下是前五个点的高程。

```python
result1[:5]
```

```
[1802, 2433, 1886, 1370, 1452]
```

要获得一个包含原始点几何图形（以及其他属性，如果有的话）以及提取的栅格值的`GeoDataFrame`，我们可以将提取结果赋值给一个新列。如您所见，两种方法得到的结果相同。

```python
zion_points['elev1'] = result1
zion_points['elev2'] = result2
zion_points
```

|  | geometry | elev1 | elev2 |
| --- | --- | --- | --- |
| 0 | POINT (-112.91587 37.20013) | 1802 | 1802 |
| 1 | POINT (-113.09369 37.39263) | 2433 | 2433 |
| 2 | POINT (-113.02462 37.33466) | 1886 | 1886 |
| … | … | … | … |
| 27 | POINT (-113.03655 37.23446) | 1372 | 1372 |
| 28 | POINT (-113.13933 37.39004) | 1905 | 1905 |
| 29 | POINT (-113.09677 37.24237) | 1574 | 1574 |

该函数支持一次仅从一个栅格波段提取。传递数组时，我们可以读取所需的波段（例如，`.read(1)`、`.read(2)`等）。传递栅格文件路径时，我们可以使用`band_num`参数设置波段（默认为`band_num=1`）。

### 5.3.2 提取到线

栅格提取也适用于线选择器。典型的线提取算法是为线触及的每个栅格单元格提取一个值。然而，这种特定方法不建议用于获取沿横断面的值，因为很难获得每对提取的栅格值之间的正确距离。

对于线提取，更好的方法是将线分割成许多点（沿等距离），然后使用‘提取到点’技术（第 5.3.1 节）提取这些点的值。为了演示这一点，下面的代码创建了（回顾第 1.2 节）`zion_transect`，一条从锡安国家公园西北到东南的直线。

```python
coords = [[-113.2, 37.45], [-112.9, 37.2]]
zion_transect = shapely.LineString(coords)
print(zion_transect)
```

```
LINESTRING (-113.2 37.45, -112.9 37.2)
```

从线性选择器提取高程的实用性可以通过想象你正在计划一次徒步旅行来说明。下面演示的方法提供了路线的‘高程剖面图’（线不需要是直的），对于估计由于长距离爬升所需的时间很有用。

首先，我们需要创建一个由沿我们的线（`zion_transect`）的点组成的图层，间隔指定（例如，250）。为此，我们需要将线转换到投影坐标参考系（以便我们使用真实距离，单位为*米*），例如 UTM。这需要通过`GeoSeries`，因为`shapely`几何图形没有坐标参考系定义或重投影概念（参见第 1.2.6 节）。

```python
zion_transect_utm = gpd.GeoSeries(zion_transect, crs=4326).to_crs(32612)
zion_transect_utm = zion_transect_utm.iloc[0]
```

新几何图形的打印输出显示这仍然是两点之间的直线，只是坐标在投影坐标参考系中。

```python
print(zion_transect_utm)
```

```
LINESTRING (305399.67208180577 4147066.650206682, 331380.8917453843 4118750.0947884847)
```

接下来，我们需要计算沿线上将要生成点的距离。我们使用`np.arange`来完成此操作。结果是一个从 0 开始，到`line.length`结束，步长为 250（*米*）的数字序列。

```python
distances = np.arange(0, zion_transect_utm.length, 250)
distances[:7] ## 前 7 个距离截止点
```

```
array([   0.,   250.,   500.,   750., 1000., 1250., 1500.])
```

距离截止点用于沿线采样（‘插值’）点。`shapely`的`.interpolate`方法用于生成点，然后将这些点重新投影回栅格的地理坐标参考系（EPSG:4326）。

```python
zion_transect_pnt = [zion_transect_utm.interpolate(d) for d in distances]
zion_transect_pnt = gpd.GeoSeries(zion_transect_pnt, crs=32612) \
    .to_crs(src_srtm.crs)
zion_transect_pnt
```

```
0             POINT (-113.2 37.45)
1      POINT (-113.19804 37.44838)
2      POINT (-113.19608 37.44675)
                  ...
151    POINT (-112.90529 37.20443)
152     POINT (-112.90334 37.2028)
153     POINT (-112.9014 37.20117)
Length: 154, dtype: geometry
```

最后，我们提取横断面中每个点的高程值，并使用前面显示的点提取方法（第 5.3.1 节）将信息与`zion_transect_pnt`（在‘提升’为`GeoDataFrame`以容纳额外属性之后）合并。我们还附加了相应的距离截止点距离。

```python
result = rasterstats.point_query(
    zion_transect_pnt,
    src_srtm.read(1),
    nodata = src_srtm.nodata,
    affine = src_srtm.transform,
    interpolate='nearest'
)
zion_transect_pnt = gpd.GeoDataFrame(geometry=zion_transect_pnt)
zion_transect_pnt['dist'] = distances
zion_transect_pnt['elev'] = result
zion_transect_pnt
```

|  | geometry | dist | elev |
| --- | --- | --- | --- |
| 0 | POINT (-113.2 37.45) | 0.0 | 2001 |
| 1 | POINT (-113.19804 37.44838) | 250.0 | 2037 |
| 2 | POINT (-113.19608 37.44675) | 500.0 | 1949 |
| … | … | … | … |
| 151 | POINT (-112.90529 37.20443) | 37750.0 | 1837 |
| 152 | POINT (-112.90334 37.2028) | 38000.0 | 1841 |
| 153 | POINT (-112.9014 37.20117) | 38250.0 | 1819 |

`zion_transect_pnt`中的信息，即‘dist’和‘elev’属性，现在可以用来绘制高程剖面图，如图 5.4 所示。

```python
# 栅格和线横断面
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm, ax=ax)
gpd.GeoSeries(zion_transect).plot(ax=ax, color='black')
zion.plot(ax=ax, color='none', edgecolor='white');
# 高程剖面图
fig, ax = plt.subplots()
zion_transect_pnt.set_index('dist')['elev'].plot(ax=ax)
ax.set_xlabel('Distance (m)')
ax.set_ylabel('Elevation (m)');
```

![在标记为“栅格和线横断面”的 A 部分中，x 轴范围从-113.2 到-112.9，y 轴范围从 37.15 到 37.50。栅格背景显示使用颜色渐变指示的高程。一条对角线从左上角到右下角穿过栅格，并勾勒出特定区域的边界。在提取的高程剖面图中，x 轴代表距离（米），范围从 0 到 40,000，y 轴代表高程（米），范围从 1400 到 2400。折线图显示了高程的波动，有几个波峰和波谷。](img/fig5_4.jpg)

图 5.4： 提取栅格值剖面到线

### 5.3.3 提取到多边形



用于栅格提取的最后一种地理矢量对象是多边形。与线类似，多边形往往为每个矢量几何体返回多个栅格值。对于连续栅格（图 5.5 (a)），我们通常希望为每个多边形生成栅格值的汇总统计，例如用于表征单个区域或比较多个区域。下面的代码演示了如何使用 `rasterstats.zonal_stats` 按多边形生成栅格汇总统计，该函数创建一个汇总统计列表（在本例中是一个长度为 1 的列表，因为只有一个多边形）。

```python
result = rasterstats.zonal_stats(
    zion,
    src_srtm.read(1),
    nodata = src_srtm.nodata,
    affine = src_srtm.transform,
    stats = ['mean', 'min', 'max']
)
result
```

```
[{'min': 1122.0, 'max': 2661.0, 'mean': 1818.211830154405}]
```

![在 A 部分，标记为连续栅格，x 轴范围从 -113.2 到 -112.9，y 轴范围从 37.15 到 37.50。栅格显示了一个高程梯度，感兴趣的区域被勾勒出来。在 B 部分，标记为分类栅格，x 轴范围从 305,000 到 335,000，y 轴范围从 4.115 百万到 4.150 百万。栅格由各种颜色编码的类别组成，表示不同的土地分类或类别。感兴趣的区域同样被勾勒出来。](img/fig5_5.jpg)

图 5.5： 用于连续和分类栅格提取到多边形的示例数据

使用 `pd.DataFrame` 构造函数可以轻松地将列表转换为 DataFrame（例如，将派生属性附加到原始多边形图层）。

```python
pd.DataFrame(result)
```

| | min | max | mean |
| --- | --- | --- | --- |
| 0 | 1122.0 | 2661.0 | 1818.21183 |

由于示例中只有一个多边形，因此返回一个单行的 DataFrame。然而，如果 `zion` 由多个多边形组成，我们将在 DataFrame 中相应地获得更多的行。结果提供了有用的摘要，例如公园内的最高海拔为 2661 *米*。

注意 `stats` 参数，我们通过它来确定每个多边形计算哪些类型的统计信息。除了 `'mean'`、`'min'` 和 `'max'` 之外，其他可能的值包括：

*   `'count'`—有效（即，不包括“No Data”）像素的数量
*   `'nodata'`—“No Data”像素的数量
*   `'majority'`—出现频率最高的值
*   `'median'`—中位数

完整的列表请参阅 `rasterstats.zonal_stats` 的文档。此外，`rasterstats.zonal_stats` 函数接受用户自定义函数来计算任何自定义统计信息。

要计算多边形内分类栅格值的出现次数（图 5.5 (b)），我们可以结合使用掩膜（第 5.2 节）和 `np.unique`，如下所示。

```python
out_image, out_transform = rasterio.mask.mask(
    src_nlcd,
    zion.geometry.to_crs(src_nlcd.crs),
    crop=False,
    nodata=src_nlcd.nodata
)
counts = np.unique(out_image, return_counts=True)
counts
```

```
(array([   2,   3,  4,   5,   6,   7,   8, 255], dtype=uint8),
 array([   4205, 98285, 298299, 203701,    235,     62,    679, 852741]))
```

根据结果，例如，值 2（“已开发”类别）在 Zion 多边形内出现了 4205 个像素。

图 5.5 说明了上述两种栅格提取到多边形的类型。

```python
# 连续栅格
fig, ax = plt.subplots()
rasterio.plot.show(src_srtm, ax=ax)
zion.plot(ax=ax, color='none', edgecolor='black');
# 分类栅格
fig, ax = plt.subplots()
rasterio.plot.show(src_nlcd, ax=ax, cmap='Set3')
zion.to_crs(src_nlcd.crs).plot(ax=ax, color='none', edgecolor='black');
```

## 5.4 栅格化

栅格化是将矢量对象转换为其在栅格对象中的表示的过程。通常，输出栅格用于定量分析（例如，地形分析）或建模。正如我们在第 1 章中看到的，栅格数据模型具有一些特性，使其有利于某些方法。此外，栅格化过程有助于简化数据集，因为生成的值都具有相同的空间分辨率：栅格化可以被视为一种特殊的地理数据聚合类型。

`rasterio` 包包含 `rasterio.features.rasterize` 函数来完成这项工作。为了实现这一点，我们需要在 `rasterio.features.rasterize` 的 `out_shape`（输出维度）和 `transform`（变换矩阵）参数中提供“模板”网格定义，即定义输出范围、分辨率和坐标参考系统的“模板”栅格。如果我们有一个现有的模板栅格，我们只需要查询它的 `.shape` 和 `.transform`。另一方面，如果我们需要创建一个自定义模板，例如，以指定的分辨率覆盖矢量图层范围，则需要额外的工作来计算这两个对象（参见下一个示例）。

至于矢量几何体及其关联的值，`rasterio.features.rasterize` 函数要求输入矢量形状以 `geometry,value` 对的可迭代对象形式提供，其中：

*   `geometry` 是给定的几何体（`shapely` 几何对象）
*   `value` 是要“烧入”与几何体重合的像素的值（`int` 或 `float`）

此外，我们使用 `merge_alg` 参数定义如何处理烧入同一像素的多个值。默认的 `merge_alg=rasterio.enums.MergeAlg.replace` 意味着“后来”的值替换“较早”的值，即像素获得“最后”烧入的值。另一个选项 `merge_alg=rasterio.enums.MergeAlg.add` 意味着烧入的值被求和，即像素获得所有烧入值的总和。

在栅格化线和多边形时，我们还可以在两种像素匹配算法之间进行选择。默认情况下，`all_touched=False`，意味着选择由 Bresenham 直线算法¹（对于线）选中的像素，或中心位于多边形内的像素（对于多边形）。另一个选项 `all_touched=True`，顾名思义，意味着所有与几何体相交的像素都被匹配。

最后，我们可以使用 `fill=0`（默认值）设置填充值，这是“未受影响”像素获得的值。

`rasterio.features.rasterize` 函数如何与所有这些不同的参数一起工作将在接下来的示例中变得清晰。

“模板”栅格的地理分辨率对结果有重大影响：如果它太低（单元格尺寸太大），结果可能会遗漏矢量数据的全部地理变异性；如果它太高，计算时间可能会过长。在决定合适的地理分辨率时，没有简单的规则可循，这在很大程度上取决于结果的预期用途。通常，目标分辨率是由用户决定的，例如，当栅格化的输出需要与现有栅格对齐时。

根据输入数据，栅格化通常采用以下两种形式之一，我们接下来将进行演示：

*   在*点*栅格化（第 5.4.1 节）中，我们通常选择如何处理多个点：要么汇总存在/不存在、点计数，要么汇总属性值之和（图 5.6）
*   在*线*和*多边形*栅格化（第 5.4.2 节）中，通常没有这样的“重叠”，我们只需将属性值或固定值“烧入”与给定几何体重合的像素（图 5.7）

![四个部分显示了输入点和点栅格化的变体，例如存在或不存在、点计数和属性值之和。](img/fig5_6.jpg) <details id="kfig5_6"><summary>图 5.6 的详细描述</summary>



### 5.4.1 点要素栅格化

为了演示点要素栅格化，我们将准备一个“模板”栅格，其范围和坐标参考系统（CRS）与输入矢量数据`cycle_hire_osm_projected`（一个关于伦敦自行车租赁点的数据集，如图 5.6 (a)所示）相同，空间分辨率为 1000 *米*。为此，我们首先获取点图层并将其转换为投影坐标参考系统。

```python
cycle_hire_osm_projected = cycle_hire_osm.to_crs(27700)
```

接下来，我们计算模板栅格的`out_shape`和`transform`。为了计算`transform`，我们将`cycle_hire_osm_projected`边界框的左上角与所需分辨率（例如 1000 *米*）结合起来。

```python
bounds = cycle_hire_osm_projected.total_bounds
res = 1000
transform = rasterio.transform.from_origin(
    west=bounds[0],
    north=bounds[3],
    xsize=res,
    ysize=res
)
transform
```

```
Affine(1000.0, 0.0, np.float64(523038.61452275474),
       0.0, -1000.0, np.float64(184971.40854297992))
```

为了计算`out_shape`，我们将 x 轴和 y 轴的范围除以分辨率，并对结果向上取整。

```python
rows = math.ceil((bounds[3] - bounds[1]) / res)
cols = math.ceil((bounds[2] - bounds[0]) / res)
shape = (rows, cols)
shape
```

```
(11, 16)
```

最后，我们准备好进行栅格化了。如上所述，点要素栅格化可以是一个非常灵活的操作：结果不仅取决于模板栅格的性质，还取决于像素的“激活”方法，即我们处理多个点匹配同一像素的方式。

为了说明这种灵活性，我们将尝试三种不同的点要素栅格化方法（图 5.6 (b)、图 (d)）。首先，我们创建一个表示自行车租赁点存在或不存在的栅格（称为存在/不存在栅格）。在这种情况下，我们将值 1 传递给所有至少有一个点落入的像素。在`rasterio`框架中，我们使用`rasterio.features.rasterize`函数，该函数需要一个几何体,值对的可迭代对象。在这个第一个示例中，我们使用列表推导式将点`GeoDataFrame`转换为`shapely`几何体列表和（固定的）值 1，如下所示。列表的前五个元素被打印出来以说明其结构。

```python
g = [(g, 1) for g in cycle_hire_osm_projected.geometry]
g[:5]
```

```
[(<POINT   (532353.838 182857.655)>, 1),
 (<POINT   (529848.35 183337.175)>, 1),
 (<POINT   (530635.62 182608.992)>, 1),
 (<POINT   (532540.398 182495.756)>, 1),
 (<POINT   (530432.094 182906.846)>, 1)]
```

几何体,值对列表与定义栅格模板的`out_shape`和`transform`一起传递给`rasterio.features.rasterize`。结果`ch_raster1`是一个`ndarray`，其中像素与至少一个点重合的位置被烧录为值 1，而“未受影响”的像素为 0。注意这里使用了`merge_alg=rasterio.enums.MergeAlg.replace`（默认值），这意味着当一个或多个点落入像素时，该像素获得值 1，否则保持原始值 0。

```python
ch_raster1 = rasterio.features.rasterize(
    shapes=g,
    out_shape=shape,
    transform=transform
)
ch_raster1
```

```
array([[0,   0,   0,   0,   0,   1,   1,   0,   0,   0,   0,   0,   0,   1,   1,   1],
       [0,   0,   0,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   0],
       [0,   0,   0,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   0],
       [0,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   0],
       [1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   0,   0,   1,   1],
       [1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   1,   0,   0,   0,   0,   0],
       [1,   0,   1,   1,   1,   1,   1,   1,   1,   1,   0,   0,   0,   0,   0,   0],
       [0,   1,   1,   0,   0,   1,   1,   0,   1,   0,   0,   0,   0,   0,   0,   0],
       [0,   1,   1,   0,   1,   0,   1,   0,   0,   0,   0,   0,   0,   0,   0,   0],
       [0,   1,   0,   1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0],
       [0,   0,   0,   1,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0]], dtype=uint8)
```

在我们的第二个点要素栅格化变体中，我们统计自行车租赁站的数量。为此，我们使用固定的值 1（与上一个示例相同），但这次结合了`merge_alg=rasterio.enums.MergeAlg.add`参数。这样，烧录到同一像素的多个值会被*求和*，而不是替换保留最后一个（这是默认行为）。新的输出`ch_raster2`显示了每个网格单元中的自行车租赁点数量。

```python
g = [(g, 1) for g in cycle_hire_osm_projected.geometry]
ch_raster2 = rasterio.features.rasterize(
    shapes=g,
    out_shape=shape,
    transform=transform,
    merge_alg=rasterio.enums.MergeAlg.add
)
ch_raster2
```

```
array([[ 0, 0, 0, 0, 0, 1, 1,        0, 0, 0, 0,     0,   0,   1, 3,    3],
       [ 0, 0, 0, 1, 3, 3, 5,        5, 8, 9, 1,     3,   2,   6, 7,    0],
       [ 0, 0, 0, 8, 5, 4, 11,      10, 12, 9, 11,   4,   8,   5, 4,    0],
       [ 0, 1, 4, 10, 10, 11, 18,   16, 13, 12, 8,   6,   5,   2, 3,    0],
       [ 3, 3, 9, 3, 5, 14, 10,     15, 9, 9, 5,     8,   0,   0, 12,   2],
       [ 4, 5, 9, 11, 6, 7, 7,       3, 10, 9, 4,    0,   0,   0, 0,    0],
       [ 4, 0, 7, 8, 8, 4, 11,      10, 7, 3, 0,     0,   0,   0, 0,    0],
       [ 0, 1, 3, 0, 0, 1, 4,        0, 1, 0, 0,     0,   0,   0, 0,    0],
       [ 0, 1, 1, 0, 1, 0, 4,        0, 0, 0, 0,     0,   0,   0, 0,    0],
       [ 0, 1, 0, 5, 0, 0, 0,        0, 0, 0, 0,     0,   0,   0, 0,    0],
       [ 0, 0, 0, 1, 0, 0, 0,        0, 0, 0, 0,     0,   0,   0, 0,    0]],
      dtype=uint8)
```



自行车租赁点的容量各不相同，由`capacity`变量描述，这就引出了一个问题：每个网格单元的容量是多少？为了计算这个值，在我们的第三种点栅格化变体中，我们对字段（`'capacity'`）求和，而不是使用固定的值 1。这需要使用一个更复杂的列表推导式表达式，其中我们（1）提取几何图形和感兴趣的属性，以及（2）过滤掉`'No Data'`值，具体操作如下。建议您运行各个部分以了解其工作原理；重要的是，最终我们得到了一个包含待栅格化的几何图形-值对的列表`g`，只是这里的值在点之间是可变的，而不是固定的。

```python
g = [(g, v) for g, v in cycle_hire_osm_projected[['geometry', 'capacity']] \
        .dropna(subset='capacity')
        .to_numpy() \
        .tolist()]
g[:5]
```

```
[(<POINT   (532353.838 182857.655)>, 14.0),
 (<POINT   (530635.62 182608.992)>, 11.0),
 (<POINT   (532620.775 181944.736)>, 20.0),
 (<POINT   (527891.578 181374.392)>, 6.0),
 (<POINT   (530399.064 181205.925)>, 17.0)]
```

现在我们对这些点进行栅格化，再次使用`merge_alg=rasterio.enums.MergeAlg.add`来对每个像素的容量值求和。

```python
ch_raster3 = rasterio.features.rasterize(
    shapes=g,
    out_shape=shape,
    transform=transform,
    merge_alg=rasterio.enums.MergeAlg.add
)
ch_raster3
```

```
array([[    0.,    0.,   0.,  0.,   0., 11., 34.,     0.,    0.,    0.,    0.,
            0.,    0., 11., 35., 24.],
       [    0.,    0.,   0.,  7., 30., 46., 60., 73.,        72.,   75.,    6.,
           50.,   25., 47., 36.,    0.],
       [    0.,    0.,   0., 89., 36., 31., 167., 97.,      115.,   80., 138.,
           61.,   65., 109., 43.,   0.],
       [    0.,   11., 42., 104., 108., 138., 259., 206.,   203., 135., 107.,
           37.,    0., 25., 60.,    0.],
       [   88.,   41., 83., 28., 64., 115., 99., 249.,      107., 117.,    60.,
           33.,    0.,   0.,  0.,   0.],
       [    0.,   89., 107., 95., 73., 119., 69., 23.,      140., 141.,    46.,
            0.,    0.,   0.,  0.,   0.],
       [    0.,    0., 55., 97., 101., 59., 119., 109.,      75.,   12.,    0.,
            0.,    0.,   0.,  0.,   0.],
       [    0.,   10., 23.,   0.,   0.,   5., 41.,    0.,     8.,    0.,    0.,
            0.,    0.,   0.,  0.,   0.],
       [    0.,   19.,   9.,  0.,   0.,   0.,   0.,   0.,     0.,    0.,    0.,
            0.,    0.,   0.,  0.,   0.],
       [    0.,   29.,   0.,  0.,   0.,   0.,   0.,   0.,     0.,    0.,    0.,
            0.,    0.,   0.,  0.,   0.],
       [    0.,    0.,   0.,  0.,   0.,   0.,   0.,   0.,     0.,    0.,    0.,
            0.,    0.,   0.,  0.,   0.]], dtype=float32)
```

结果`ch_raster3`显示了每个网格单元中自行车租赁点的总容量。

输入点图层`cycle_hire_osm_projected`及其三种栅格化变体`ch_raster1`、`ch_raster2`和`ch_raster3`如图 5.6 所示。

```python
# Input points
fig, ax = plt.subplots()
cycle_hire_osm_projected.plot(column='capacity', ax=ax);
# Presence/Absence
fig, ax = plt.subplots()
rasterio.plot.show(ch_raster1, transform=transform, ax=ax);
# Point counts
fig, ax = plt.subplots()
rasterio.plot.show(ch_raster2, transform=transform, ax=ax);
# Summed attribute values
fig, ax = plt.subplots()
rasterio.plot.show(ch_raster3, transform=transform, ax=ax);
```

### 5.4.2 线和多边形的栅格化

另一个基于加利福尼亚州多边形和边界（在下面创建）的数据集说明了线的栅格化。有三个初步步骤。首先，我们提取加利福尼亚州的多边形。

```python
california = us_states[us_states['NAME'] == 'California']
california
```

|  | GEOID | NAME | … | total_pop_15 | geometry |
| --- | --- | --- | --- | --- | --- |
| 26 | 06 | California | … | 38421464.0 | MULTIPOLYGON (((-118.60338 33.4… |

其次，我们使用`GeoSeries`和`DataFrames`具有的`.boundary`属性，将多边形“转换”为`MultiLineString`几何图形。

```python
california_borders = california.boundary
california_borders
```

```
26    MULTILINESTRING ((-118.60338 33...
dtype: geometry
```

第三，我们使用与第 5.4.1 节相同的方法，创建描述我们模板栅格的`transform`和`shape`，分辨率为 0.5 度。

```python
bounds = california_borders.total_bounds
res = 0.5
transform = rasterio.transform.from_origin(
    west=bounds[0],
    north=bounds[3],
    xsize=res,
    ysize=res
)
rows = math.ceil((bounds[3] - bounds[1]) / res)
cols = math.ceil((bounds[2] - bounds[0]) / res)
shape = (rows, cols)
shape
```

```
(19, 21)
```

最后，我们基于计算出的模板的`shape`和`transform`对`california_borders`进行栅格化。在考虑线或多边形栅格化时，一个有用的额外参数是`all_touched`。默认情况下它是`False`，但当设置为`True`时——所有被线或多边形边界触及的单元格都会获得一个值。下面的代码演示了使用`all_touched=True`进行线栅格化（图 5.7，左）。我们还使用`fill=np.nan`将“背景”值设置为“No Data”。

```python
california_raster1 = rasterio.features.rasterize(
    [(g, 1) for g in california_borders],
    out_shape=shape,
    transform=transform,
    all_touched=True,
    fill=np.nan,
    dtype=np.float64
)
```

将其与使用`all_touched=False`（默认值）的多边形栅格化进行比较，后者仅选择质心位于选择器多边形内部的栅格单元，如图 5.7（右）所示。

```python
california_raster2 = rasterio.features.rasterize(
    [(g, 1) for g in california.geometry],
    out_shape=shape,
    transform=transform,
    fill=np.nan,
    dtype=np.float64
)
```

为了说明哪些栅格像素在栅格化过程中实际被选中，我们也将它们显示为点。这也需要以下代码段来计算这些点，我们在第 5.5 节中进行解释。

```python
height = california_raster1.shape[0]
width = california_raster1.shape[1]
cols, rows = np.meshgrid(np.arange(width), np.arange(height))
x, y = rasterio.transform.xy(transform, rows, cols)
x = np.array(x).flatten()
y = np.array(y).flatten()
z = california_raster1.flatten()
geom = gpd.points_from_xy(x, y, crs=california.crs)
pnt = gpd.GeoDataFrame(data={'value':z}, geometry=geom)
pnt
```

|  | value | geometry |
| --- | --- | --- |
| 0 | 1.0 | POINT (-124.15959 41.75952) |
| 1 | 1.0 | POINT (-123.65959 41.75952) |
| 2 | 1.0 | POINT (-123.15959 41.75952) |
| … | … | … |
| 396 | 1.0 | POINT (-115.15959 32.75952) |
| 397 | 1.0 | POINT (-114.65959 32.75952) |
| 398 | NaN | POINT (-114.15959 32.75952) |

图 5.7 显示了输入矢量图层、栅格化结果和点`pnt`。

```python
# Line rasterization
fig, ax = plt.subplots()
rasterio.plot.show(california_raster1, transform=transform, ax=ax, cmap='Set3')
gpd.GeoSeries(california_borders).plot(ax=ax, edgecolor='darkgrey', linewidth=1)
pnt.plot(ax=ax, color='black', markersize=1);
# Polygon rasterization
fig, ax = plt.subplots()
rasterio.plot.show(california_raster2, transform=transform, ax=ax, cmap='Set3')
california.plot(ax=ax, color='none', edgecolor='darkgrey', linewidth=1)
pnt.plot(ax=ax, color='black', markersize=1);
```

## 5.5 空间矢量化

空间矢量化是栅格化（第 5.4 节）的对应操作。它涉及将空间连续的栅格数据转换为空间离散的矢量数据，如点、线或多边形。将栅格转换为矢量图层有三种标准方法，我们接下来介绍：

*   栅格转多边形（第 5.5.1 节）——将栅格单元转换为矩形多边形，表示像素区域




### 5.5.1 栅格转多边形

`rasterio.features.shapes` 函数可以将栅格像素作为多边形几何体进行访问，并附带相关的栅格值。返回的对象是一个生成器（参见第 3.3.1 节中的说明），它会逐个产出几何体-值对。

例如，以下表达式返回一个名为 `shapes` 的生成器，它引用了像素多边形。

```
shapes = rasterio.features.shapes(rasterio.band(src_grain, 1))
shapes
```

```
<generator object shapes at 0x7fdcfc1cb540>
```

我们可以使用 `list(shapes)` 将所有形状一次性生成到一个名为 `pol` 的列表中。

```
pol = list(shapes)
```

`pol` 中的每个元素都是一个长度为 2 的元组，包含一个类似 GeoJSON 的字典——代表多边形几何体，以及构成该多边形的像素值。例如，以下是 `pol` 的第一个元素。

```
pol[0]
```

```
({'type': 'Polygon',
  'coordinates': [[(-1.5, 1.5),
    (-1.5, 1.0),
    (-1.0, 1.0),
    (-1.0, 1.5),
    (-1.5, 1.5)]]},
 1.0)
```

要将 `rasterio.features.shapes` 输出的列表转换为熟悉的 `GeoDataFrame`，我们需要进行几步数据重塑。首先，我们应用 `shapely.geometry.shape` 函数，将类似 GeoJSON 的字典列表转换为 `shapely` 几何对象列表。然后，该列表可以转换为 `GeoSeries`（参见第 1.2.6 节）。

```
geom = [shapely.geometry.shape(i[0]) for i in pol]
geom = gpd.GeoSeries(geom, crs=src_grain.crs)
geom
```

```
0     POLYGON ((-1.5 1.5, -1.5 1, -1 ...
1     POLYGON ((-1 1.5, -1 1, -0.5 1,...
2     POLYGON ((-0.5 1.5, -0.5 1, 0 1...
                     ...
11    POLYGON ((0 -0.5, 0 -1, -0.5 -1...
12    POLYGON ((0.5 -1, 0.5 -1.5, 1 -...
13    POLYGON ((1 -1, 1 -1.5, 1.5 -1....
Length: 14, dtype: geometry
```

值也可以从 `rasterio.features.shapes` 的结果中提取出来，并转换为相应的 `Series`。

```
values = [i[1] for i in pol]
values = pd.Series(values)
values
```

```
0     1.0
1     0.0
2     1.0
     ...
11    2.0
12    0.0
13    2.0
Length: 14, dtype: float64
```

最后，可以将两者合并为一个 `GeoDataFrame`，此处命名为 `result`。

```
result = gpd.GeoDataFrame({'value': values, 'geometry': geom})
result
```

|  | value | geometry |
| --- | --- | --- |
| 0 | 1.0 | POLYGON ((-1.5 1.5, -1.5 1, -1 … |
| 1 | 0.0 | POLYGON ((-1 1.5, -1 1, -0.5 1,… |
| 2 | 1.0 | POLYGON ((-0.5 1.5, -0.5 1, 0 1… |
| … | … | … |
| 11 | 2.0 | POLYGON ((0 -0.5, 0 -1, -0.5 -1… |
| 12 | 0.0 | POLYGON ((0.5 -1, 0.5 -1.5, 1 -… |
| 13 | 2.0 | POLYGON ((1 -1, 1 -1.5, 1.5 -1…. |

多边形图层 `result` 如图 5.8 所示。

```
result.plot(column='value', edgecolor='black', legend=True);
```

![一个显示栅格转换为多边形图层的网格。x 轴范围从负 1.5 到 1.5，y 轴范围从负 1.5 到 1.5。网格由各种形状的彩色多边形组成，右侧的颜色标尺从较深色调到较亮色调，对应 0 到 2 之间的值。多边形根据其栅格值进行颜色编码，网格的不同部分显示不同的值。](img/fig5_8.jpg)

图 5.8： `grain.tif` 转换为多边形图层

如使用 `edgecolor='black'` 所突出显示的，共享相同栅格值的相邻像素会融合成更大的多边形。遗憾的是，`rasterio.features.shapes` 函数没有提供避免这种融合的方法。一个建议是为所有像素添加 0 到 0.9999 之间的唯一值，转换为多边形，然后使用 `np.floor` 恢复到原始值。

### 5.5.2 栅格转点

要将栅格转换为点，我们可以使用 `rasterio.transform.xy` 函数。顾名思义，该函数接受行和列索引，并将它们转换为 x 和 y 坐标（使用栅格的变换矩阵）。例如，可以通过传递 (0,0) 的（行，列）索引来计算左上角像素的坐标。

```
src = rasterio.open('output/elev.tif')
rasterio.transform.xy(src.transform, 0, 0)
```

```
(np.float64(-1.25), np.float64(1.25))
```

![在标记为输入栅格的 A 部分，x 轴范围从负 1.5 到 1.5，y 轴范围从负 1.5 到 1.5。栅格由彩色块组成，颜色从上到下过渡，代表高程值。右侧的颜色标尺范围从 0 到 35。在标记为点的 B 部分，显示了相同的 x 轴和 y 轴范围，点以网格模式放置，代表相同的高程数据。每个点的颜色对应相同的高程标尺。](img/fig5_9.jpg)

图 5.9： `elev.tif` 的栅格和点表示

要将上述表达式推广以计算*所有*像素的坐标，我们首先需要生成所有可能的行/列索引组合的网格。这可以使用 `np.meshgrid` 来完成，如下所示。

```
height = src.shape[0]
width = src.shape[1]
cols, rows = np.meshgrid(np.arange(width), np.arange(height))
```

我们现在有两个数组 `rows` 和 `cols`，它们与 `elev.tif` 的形状匹配，并包含相应的行和列索引。

```
rows
```

```
array([[0,   0,   0,   0,   0,   0],
       [1,   1,   1,   1,   1,   1],
       [2,   2,   2,   2,   2,   2],
       [3,   3,   3,   3,   3,   3],
       [4,   4,   4,   4,   4,   4],
       [5,   5,   5,   5,   5,   5]])
```

```
cols
```

```
array([[0,   1,   2,   3,   4,   5],
       [0,   1,   2,   3,   4,   5],
       [0,   1,   2,   3,   4,   5],
       [0,   1,   2,   3,   4,   5],
       [0,   1,   2,   3,   4,   5],
       [0,   1,   2,   3,   4,   5]])
```

这些可以传递给 `rasterio.transform.xy`，将索引转换为点坐标，相应地存储在数组列表 `x` 和 `y` 中。

```
x, y = rasterio.transform.xy(src.transform, rows, cols)
```

```
x
```

```
[array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25]),
 array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25]),
 array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25]),
 array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25]),
 array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25]),
 array([-1.25,   -0.75,   -0.25,   0.25,   0.75,   1.25])]
```

```
y
```

```
[array([1.25, 1.25, 1.25, 1.25, 1.25, 1.25]),
 array([0.75, 0.75, 0.75, 0.75, 0.75, 0.75]),
 array([0.25, 0.25, 0.25, 0.25, 0.25, 0.25]),
 array([-0.25, -0.25, -0.25, -0.25, -0.25, -0.25]),
 array([-0.75, -0.75, -0.75, -0.75, -0.75, -0.75]),
 array([-1.25, -1.25, -1.25, -1.25, -1.25, -1.25])]
```

通常我们希望以 `GeoDataFrame` 的形式处理点，其中也包含作为点属性的属性值。为此，我们可以将坐标以及任何属性转换为一维数组，然后使用我们已经熟悉的方法（第 1.2.6 节）将它们组合成一个 `GeoDataFrame`。

```
x = np.array(x).flatten()
y = np.array(y).flatten()
z = src.read(1).flatten()
geom = gpd.points_from_xy(x, y, crs=src.crs)
pnt = gpd.GeoDataFrame(data={'value':z}, geometry=geom)
pnt
```

|  | value | geometry |
| --- | --- | --- |
| 0 | 1 | POINT (-1.25 1.25) |
| 1 | 2 | POINT (-0.75 1.25) |
| 2 | 3 | POINT (-0.25 1.25) |
| … | … | … |
| 33 | 34 | POINT (0.25 -1.25) |
| 34 | 35 | POINT (0.75 -1.25) |
| 35 | 36 | POINT (1.25 -1.25) |




这种“高级”工作流，与本书中介绍的许多其他基于`rasterio`的工作流一样，是常用的工作流，但`rasterio`包本身并未提供。从用户的角度来看，将工作流封装成一个函数（例如`raster_to_points(src)`），返回一个`GeoDataFrame`，以便在需要时重复使用，可能是个好主意。

图 5.9 展示了输入栅格和生成的点图层。

```
# Input raster
fig, ax = plt.subplots()
pnt.plot(column='value', legend=True, ax=ax)
rasterio.plot.show(src_elev, ax=ax);
# Points
fig, ax = plt.subplots()
pnt.plot(column='value', legend=True, edgecolor='black', ax=ax)
rasterio.plot.show(src_elev, alpha=0, ax=ax);
```

请注意，如果需要，可以从转换中过滤掉“无数据”像素（参见第 5.6 节）。

### 5.5.3 栅格转等值线

另一种常见的空间矢量化类型是创建等值线，例如表示连续高度或温度（*等温线*）的线条。我们将使用一个真实的数字高程模型（DEM），因为人工栅格`elev.tif`会产生平行线（留给读者的任务：验证这一点并解释原因）。*绘制*等值线很简单，使用`rasterio.plot.show`的`contour=True`选项即可（图 5.10）。

```
fig, ax = plt.subplots()
rasterio.plot.show(src_dem, ax=ax)
rasterio.plot.show(
    src_dem,
    ax=ax,
    contour=True,
    levels=np.arange(0,1200,50),
    colors='black'
);
```

![一张显示栅格等值线的等值线图。x 轴范围从 795,000 到 798,000，y 轴范围从 8,932,000 到 8,935,000。地图显示了高程等值线，线条以规则间隔标注，范围从 250 到 1050。背景中的颜色渐变从较低高程的较深色调过渡到较高高程的较亮色调。等值线遵循这种渐变，线条越密集表示高程变化越陡峭。](img/fig5_10.jpg)

图 5.10： 显示栅格等值线

不幸的是，`rasterio`没有提供任何方法来提取等值线作为矢量图层，以用于绘图以外的用途。

有两种可能的变通方法：

1.  在命令行上使用`gdal_contour`（见下文），或通过其 Python 接口`osgeo`
2.  编写自定义函数来导出由`matplotlib`或`skimage`等生成的等值线坐标

我们演示第一种方法，使用`gdal_contour`。虽然我们偏离了以 Python 为中心的方法，转向更直接地与 GDAL 交互，但`gdal_contour`的好处是经过验证的算法，针对空间数据进行了定制，并具有许多相关选项。`gdal_contour`程序（以及其他 GDAL 程序）及其`osgeo` Python 包装器应该已经安装在你的系统上，因为 GDAL 是`rasterio`的依赖项。使用命令行路径，生成`dem.tif`文件的 50 *米*等值线可以如下完成。

```
os.system('gdal_contour -a elev data/dem.tif output/dem_contour.gpkg -i 50.0')
```

与所有 GDAL 程序（另见第 3.3.4 节中的`gdaldem`示例）一样，`gdal_contour`处理文件。这里，输入是`data/dem.tif`文件，结果导出到`output/dem_contour.gpkg`文件。

为了说明结果，让我们将生成的`dem_contour.gpkg`图层读回 Python 环境。请注意，该图层包含一个名为'elev'的属性（如使用`-a elev`指定），其中包含等值线高程值。

```
contours1 = gpd.read_file('output/dem_contour.gpkg')
contours1
```

|  | ID | elev | geometry |

| --- | --- | --- | --- |

| 0 | 0 | 750.0 | LINESTRING (795382.355 8935384…. |

| 1 | 1 | 800.0 | LINESTRING (795237.703 8935384…. |

| 2 | 2 | 650.0 | LINESTRING (798098.379 8935384…. |

| … | … | … | … |

| 29 | 29 | 450.0 | LINESTRING (795324.083 8931774…. |

| 30 | 30 | 450.0 | LINESTRING (795488.616 8931774…. |

| 31 | 31 | 450.0 | LINESTRING (795717.42 8931774.8… |

图 5.11 展示了输入栅格和生成的等值线图层。

```
fig, ax = plt.subplots()
rasterio.plot.show(src_dem, ax=ax)
contours1.plot(ax=ax, edgecolor='black');
```

![一张等值线图，x 轴范围从 795,000 到 798,000，y 轴范围从 8,932,000 到 8,935,000。地图显示了规则间隔的高程等值线，遵循高程变化的颜色渐变。在高程变化陡峭的区域，等值线间距紧密，在较平坦的区域则间距较宽。](img/fig5_11.jpg)

图 5.11： 使用`gdal_contour`程序计算的`dem.tif`栅格等值线

## 5.6 到最近几何体的距离

计算到最近几何体的距离栅格是“全局”栅格操作的一个例子（第 3.3.6 节）。为了演示它，假设我们需要计算一个表示到新西兰最近海岸线距离的栅格。这个例子也综合了本章和前面章节介绍的许多概念，例如栅格聚合（第 4.3.2 节）、栅格转点（第 5.5.2 节）和点栅格化（第 5.4.1 节）。

对于海岸线，我们将融合新西兰行政区划多边形图层，并将边界“提取”为'MultiLineString'几何体（图 5.12）。请注意，`.dissolve(by=None)`（第 2.2.2 节）对所有几何体调用`.union_all`（即将所有内容聚合为一组），这正是我们这里想要做的。

```
coastline = nz.dissolve().to_crs(src_nz_elev.crs).boundary.iloc[0]
coastline
```

![新西兰海岸线几何体的简化轮廓图。地图显示了该国的两个主要岛屿，海岸线以平滑、连续的线条勾勒。](img/fig5_12.jpg)

图 5.12： 新西兰海岸线几何体

对于“模板”栅格，我们将`nz_elev.tif`文件中的新西兰 DEM 聚合到 5 倍更粗的分辨率。下面的代码部分遵循第 4.3.2 节中的聚合示例。

```
factor = 0.2
# Reading aggregated array
r = src_nz_elev.read(1,
    out_shape=(
        int(src_nz_elev.height * factor),
        int(src_nz_elev.width * factor)
        ),
    resampling=rasterio.enums.Resampling.average
)
# Updating the transform
new_transform = src_nz_elev.transform * src_nz_elev.transform.scale(
    (src_nz_elev.width / r.shape[1]),
    (src_nz_elev.height / r.shape[0])
)
```

生成的数组`r`/`new_transform`和线图层`coastline`绘制在图 5.13 中。请注意，栅格值是基于 5 × 5 像素的平均高程，但这与后续计算无关；该栅格将用作模板，其所有值都将被替换为到海岸线的距离（图 5.14）。

```
fig, ax = plt.subplots()
rasterio.plot.show(r, transform=new_transform, ax=ax)
gpd.GeoSeries(coastline).plot(ax=ax, edgecolor='red');
```

![一张新西兰地图，显示了该国的地形，海岸线以较亮的颜色突出显示。x 轴范围从 1.0 百万到 2.0 百万，y 轴范围从 4.8 百万到 6.0 百万。新西兰内部用代表高程的颜色渐变阴影表示。海岸线勾勒出岛屿的边界。](img/fig5_13.jpg)

图 5.13： 用于计算到最近几何体（海岸线，红色）距离的模板



![一张新西兰地图，显示了到最近海岸线的距离。x 轴范围从 1.0 百万到 2.0 百万，y 轴范围从 4.8 百万到 6.0 百万。国家内部用颜色渐变填充，从靠近海岸线的较深颜色过渡到中心的较亮颜色，表示距离海岸线的距离增加。海岸线被勾勒出来，标记了岛屿的边界。](img/fig5_14.jpg)

图 5.14： 新西兰到最近海岸线的距离

为了计算实际距离，我们必须将每个像素转换为矢量（点）几何对象。为此，我们使用第 5.5.2 节中演示的技术，但我们保留点作为 shapely 几何对象的列表，而不是 `GeoDataFrame`，因为这样的列表对于后续计算已经足够。

```python
height = r.shape[0]
width = r.shape[1]
cols, rows = np.meshgrid(np.arange(width), np.arange(height))
x, y = rasterio.transform.xy(new_transform, rows, cols)
x = np.array(x).flatten()
y = np.array(y).flatten()
z = r.flatten()
x = x[~np.isnan(z)]
y = y[~np.isnan(z)]
geom = gpd.points_from_xy(x, y, crs=california.crs)
geom = list(geom)
geom[:5]
```

```
[<POINT (1572956.546 6189460.927)>,
 <POINT (1577956.546 6189460.927)>,
 <POINT (1582956.546 6189460.927)>,
 <POINT (1587956.546 6189460.927)>,
 <POINT (1592956.546 6189460.927)>]
```

结果 `geom` 是一个 shapely 几何对象的列表，代表栅格单元的质心（排除了被过滤掉的 `np.nan` 像素）。

现在我们可以使用 `shapely` 的 `.distance` 方法计算相应的点几何对象列表和关联的距离：

```python
distances = [(i, i.distance(coastline)) for i in geom]
distances[0]
```

```
(<POINT (1572956.546 6189460.927)>, 826.7523956221047)
```

最后，我们将距离栅格化（参见第 5.4.1 节）到我们的栅格模板中。

```python
image = rasterio.features.rasterize(
    distances,
    out_shape=r.shape,
    dtype=np.float64,
    transform=new_transform,
    fill=np.nan
)
image
```

```
array([[nan, nan, nan, ..., nan, nan, nan],
       [nan, nan, nan, ..., nan, nan, nan],
       [nan, nan, nan, ..., nan, nan, nan],
       ...,
       [nan, nan, nan, ..., nan, nan, nan],
       [nan, nan, nan, ..., nan, nan, nan],
       [nan, nan, nan, ..., nan, nan, nan]])
```

最终结果，即到最近海岸线的距离栅格，如图 5.14 所示。

```python
fig, ax = plt.subplots()
rasterio.plot.show(image, transform=new_transform, ax=ax)
gpd.GeoSeries(coastline).plot(ax=ax, edgecolor='red');
```

# 6 重投影地理数据

DOI: [10.1201/9781003379911-6](https://doi.org/10.1201/9781003379911-6)

## 前提条件

本章需要导入以下包：

```python
import shutil
import math
import numpy as np
import matplotlib.pyplot as plt
import shapely
import pyproj
import geopandas as gpd
import rasterio
import rasterio.plot
import rasterio.warp
```

它还依赖以下数据文件：

```python
src_srtm = rasterio.open('data/srtm.tif')
src_nlcd = rasterio.open('data/nlcd.tif')
zion = gpd.read_file('data/zion.gpkg')
world = gpd.read_file('data/world.gpkg')
cycle_hire_osm = gpd.read_file('data/cycle_hire_osm.gpkg')
```

## 6.1 简介

第 1.4 节介绍了坐标参考系（CRS），重点介绍了两种主要类型：地理坐标系（'经度/纬度'，单位为经度和纬度度数）和投影坐标系（通常单位为距基准面的米）。本章在此基础上更进一步。它演示了如何设置和将地理数据从一个 CRS 转换到另一个 CRS，并且进一步强调了由于忽略 CRS 而可能出现的特定问题，这些问题你应该了解，特别是如果你的数据是以经度/纬度坐标存储的。

了解你的数据是投影坐标系还是地理坐标系，以及这对几何操作的影响非常重要。然而，如果你知道数据的 CRS 以及它对几何操作的影响（下一节将介绍），CRS 应该只是在后台工作：人们通常在出错时才突然需要了解 CRS。拥有一个明确定义的项目 CRS，所有项目数据都使用它，并且理解如何以及为何使用不同的 CRS，可以确保事情不会出错。此外，学习坐标系统将加深你对地理数据集以及如何有效使用它们的理解。

本章教授 CRS 的基础知识，演示使用不同 CRS 的后果（包括可能出错的情况），以及如何将数据集从一个坐标系“重投影”到另一个坐标系。在下一节中，我们在 Python 中介绍 CRS，然后第 6.3 节展示如何获取和设置与空间对象关联的 CRS。第 6.4 节通过一个创建缓冲区的实例，演示了了解数据处于哪个 CRS 的重要性。我们分别在第 6.5 节和第 6.6 节中探讨何时重投影以及使用哪个 CRS 的问题。最后，我们在第 6.7 节和第 6.8 节中介绍矢量和栅格对象的重投影，并在第 6.9 节中介绍使用自定义投影。

## 6.2 坐标参考系

大多数需要 CRS 转换的现代地理工具，包括 Python 包和桌面 GIS 软件（如 QGIS），都与 PROJ 接口，PROJ 是一个开源的 C++ 库，用于“将坐标从一个坐标参考系（CRS）转换到另一个”。CRS 可以用多种方式描述，包括以下几种：

*   简单但可能含糊的陈述，例如“它使用经度/纬度坐标”

*   正式但现已过时的“proj 字符串”，例如 `+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs`

*   使用标识性的“授权机构:代码”文本字符串，例如 `EPSG:4326`

每种方式都指代同一个事物：构成全球定位系统（GPS）坐标和许多其他数据集基础的“WGS84”坐标系。但哪一种是正确的？

简短的回答是，第三种识别 CRS 的方式是正确的：`EPSG:4326` 能被本书涵盖的 `geopandas` 和 `rasterio` 包理解，也能被许多其他处理地理数据的软件项目（包括 QGIS 和 PROJ）理解。`EPSG:4326` 是面向未来的。此外，尽管它是机器可读的，但与 proj 字符串表示不同，`EPSG:4326` 简短、易于记忆，并且在网上非常“容易找到”（例如，搜索 `EPSG:4326` 会在 epsg.io 网站上返回一个专用页面¹）。更简洁的标识符 `4326` 也能被 `geopandas` 和 `rasterio` 理解。

更长的回答是，这三种描述都不够充分，需要更多细节才能进行明确的 CRS 处理和转换：由于 CRS 的复杂性，不可能在如此短的文本字符串中捕获所有相关信息。因此，开放地理空间联盟（OGC，也是 `geopandas` 包实现的简单要素规范的制定者）开发了一种用于描述 CRS 的开放标准格式，称为 WKT（Well Known Text）。这在一份 100 多页的文档中有详细说明，该文档“定义了 ISO 19111:2019 中描述的坐标参考系抽象模型的文本字符串实现的结构和内容”（Open Geospatial Consortium 2019）。WGS84 CRS 的 WKT 表示（其标识符为 `EPSG:4326`）如下所示。

```python
crs = pyproj.CRS.from_string('EPSG:4326') # 或 '.from_epsg(4326)'
print(crs.to_wkt(pretty=True))
```



```
GEOGCRS["WGS 84",
    ENSEMBLE["World Geodetic System 1984 ensemble",
        MEMBER["World Geodetic System 1984 (Transit)"],
        MEMBER["World Geodetic System 1984 (G730)"],
        MEMBER["World Geodetic System 1984 (G873)"],
        MEMBER["World Geodetic System 1984 (G1150)"],
        MEMBER["World Geodetic System 1984 (G1674)"],
        MEMBER["World Geodetic System 1984 (G1762)"],
        MEMBER["World Geodetic System 1984 (G2139)"],
        ELLIPSOID["WGS 84",6378137,298.257223563,
            LENGTHUNIT["metre",1]],
        ENSEMBLEACCURACY[2.0]],
    PRIMEM["Greenwich",0,
        ANGLEUNIT["degree",0.0174532925199433]],
    CS[ellipsoidal,2],
        AXIS["geodetic latitude (Lat)",north,
            ORDER[1],
            ANGLEUNIT["degree",0.0174532925199433]],
        AXIS["geodetic longitude (Lon)",east,
            ORDER[2],
            ANGLEUNIT["degree",0.0174532925199433]],
    USAGE[
        SCOPE["Horizontal component of 3D system."],
        AREA["World."],
        BBOX[-90,-180,90,180]],
    ID["EPSG",4326]]
```

命令的输出展示了坐标参考系统标识符（也称为空间参考标识符，或 SRID）的工作原理：它本质上是一个查找表，提供一个与更完整的 WKT 格式 CRS 表示相关联的唯一标识符。这就引出了一个问题：如果标识符与更长的 WKT 格式 CRS 表示之间存在不匹配，会发生什么？对此，开放地理空间联盟（Open Geospatial Consortium 2019）有明确规定，即详细的 WKT 表示优先于标识符：

> 如果引用标识符中给出的任何属性或值与 WKT 描述中明确给出的属性或值发生冲突，则以 WKT 中的值为准。

以`AUTHORITY:CODE`形式引用 CRS 标识符的惯例，使得可以引用广泛定义的坐标系。CRS 标识符中最常用的授权机构是`EPSG`，这是欧洲石油调查组织的缩写，该组织发布了一份标准化的 CRS 列表。其他授权机构也可用于 CRS 标识符。例如，`ESRI:54030`指的是 ESRI 对罗宾逊投影的实现，其对应的 WKT 字符串如下。

```python
crs = pyproj.CRS.from_string('ESRI:54030')
print(crs.to_wkt(pretty=True))
```

```
PROJCRS["World_Robinson",
    BASEGEOGCRS["WGS 84",
        DATUM["World Geodetic System 1984",
            ELLIPSOID["WGS 84",6378137,298.257223563,
                LENGTHUNIT["metre",1]]],
        PRIMEM["Greenwich",0,
            ANGLEUNIT["Degree",0.0174532925199433]]],
    CONVERSION["World_Robinson",
        METHOD["Robinson"],
        PARAMETER["Longitude of natural origin",0,
            ANGLEUNIT["Degree",0.0174532925199433],
            ID["EPSG",8802]],
        PARAMETER["False easting",0,
            LENGTHUNIT["metre",1],
            ID["EPSG",8806]],
        PARAMETER["False northing",0,
            LENGTHUNIT["metre",1],
            ID["EPSG",8807]]],
    CS[Cartesian,2],
        AXIS["(E)",east,
            ORDER[1],
            LENGTHUNIT["metre",1]],
        AXIS["(N)",north,
            ORDER[2],
            LENGTHUNIT["metre",1]],
    USAGE[
        SCOPE["Not known."],
        AREA["World."],
        BBOX[-90,-180,90,180]],
    ID["ESRI",54030]]
```

WKT 字符串详尽、精确，能够实现无歧义的 CRS 存储和转换。它们包含了任何给定 CRS 的所有相关信息，包括其基准面和椭球体、本初子午线、投影和单位。

较新版本的 PROJ（6+）仍然允许使用 proj 字符串来定义坐标操作，但一些 proj 字符串键（`+nadgrids`、`+towgs84`、`+k`、`+init=epsg:`）要么不再被支持，要么不推荐使用。此外，只有三个基准面（即 WGS84、NAD83 和 NAD27）可以直接在 proj 字符串中设置。关于 CRS 定义和 PROJ 库演变的更详细解释，可以在 Bivand (2021)、Pebesma and Bivand (2022)的第 2 章以及 Floris Vanderhaeghe 的一篇博客文章²中找到。

## 6.3 查询和设置坐标系

让我们看看 CRS 如何在 Python 空间对象中存储，以及如何查询和设置它们。首先，我们将查看如何在矢量地理数据对象中获取和设置 CRS。考虑一个名为`world`的`GeoDataFrame`对象，它从文件`world.gpkg`导入，代表全球各国。可以使用`.crs`属性检索其 CRS。

```python
world.crs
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

输出指定了以下信息：

1.  CRS 类型（地理 2D CRS）和 SRID 代码（`EPSG:4326`）

2.  CRS 名称（WGS 84）

3.  坐标轴（纬度、经度）及其单位（度）

4.  适用区域名称（世界）和边界框（(-180.0, -90.0, 180.0, 90.0)）

5.  基准面（WGS 84）

WKT 表示在将对象保存到文件或执行任何坐标操作时在内部使用，可以使用`.crs.to_wkt()`提取，如上所示（第 6.2 节）。我们还可以看到`world`对象具有 WGS84 椭球体、经纬度轴顺序，并使用格林尼治本初子午线。我们还有适用于此 CRS 使用的区域规范和 CRS 标识符：`EPSG:4326`。

CRS 规范对象（如`world.crs`）具有几个有用的属性和方法，可以显式检索有关所用 CRS 的信息。例如，我们可以使用`.is_geographic`属性检查 CRS 是否为地理坐标系。

```python
world.crs.is_geographic
```

```
True
```

两个坐标轴的 CRS 单位（通常相同）可以通过`.axis_info`属性检索。

```python
world.crs.axis_info[0].unit_name, world.crs.axis_info[1].unit_name
```

```
('degree', 'degree')
```

`AUTHORITY`和`CODE`字符串可以通过`.to_authority()`方法获取。

```python
world.crs.to_authority()
```

```
('EPSG', '4326')
```

在坐标参考系统（CRS）缺失或设置了错误 CRS 的情况下，可以使用`.set_crs`方法在`GeoSeries`或`GeoDataFrame`上设置它。CRS 可以使用 EPSG 代码作为第一个参数来指定。如果对象已经具有不同的 CRS 定义，我们还必须指定`allow_override=True`来替换它（否则会出错）。在第一个示例中，我们设置了`EPSG:4326` CRS，这没有效果，因为`world`已经具有该确切的 CRS 定义，而第二个示例将现有 CRS 替换为新的`EPSG:3857`定义。

```python
world2 = world.set_crs(4326)
world3 = world.set_crs(3857, allow_override=True)
```

提供的数字被解释为 EPSG 代码。我们也可以使用字符串，例如`'EPSG:4326'`，这有助于使代码更清晰，并在使用 EPSG 以外的其他授权机构时很有用。

```python
world4 = world.set_crs('ESRI:54009', allow_override=True)
```



在`rasterio`中，坐标参考系统信息作为栅格文件连接元数据的一部分存储（第 1.3.1 节）。通常无需为`rasterio`文件连接替换坐标参考系统定义，因为任何操作都不会考虑它；只考虑变换矩阵和坐标。一个例外是在写入栅格时，这种情况下我们需要构建要写入的栅格文件的元数据，并在其中指定坐标参考系统（第 1.3.2 节）。然而，如果我们出于某种原因需要更改文件连接元数据中的坐标参考系统定义，可以在以`r+`（读写）模式打开文件时进行。为了演示，我们将创建`nlcd.tif`文件的一个副本，命名为`nlcd_modified_crs.tif`，

```python
shutil.copy('data/nlcd.tif', 'output/nlcd_modified_crs.tif')
```

```
'output/nlcd_modified_crs.tif'
```

并检查其现有的坐标参考系统。

```python
src_nlcd2 = rasterio.open('output/nlcd_modified_crs.tif', 'r+')
src_nlcd2.crs
```

```
CRS.from_epsg(26912)
```

要将其定义替换为新的定义，例如`EPSG:3857`，我们可以使用`.crs`方法，如下所示。

```python
src_nlcd2.crs = 3857
src_nlcd2.close()
```

接下来，检查文件连接可以证明坐标参考系统确实已更改。

```python
rasterio.open('output/nlcd_modified_crs.tif').crs
```

```
CRS.from_epsg(3857)
```

重要的是，如上所示的`.set_crs`（用于矢量图层）或对`.crs`的赋值（用于栅格），不会改变坐标值或几何形状。它们的作用仅是设置关于对象坐标参考系统的元数据信息。因此，我们创建的对象`world3`、`world4`和`src_nlcd2`是“不正确的”，因为几何形状实际上是在与关联的坐标参考系统定义不同的坐标参考系统中给出的。

在某些情况下，地理对象的坐标参考系统是未知的，如下方代码块中创建的伦敦数据集所示，该示例基于第 1.2.6 节中介绍的伦敦示例。

```python
lnd_point = shapely.Point(-0.1, 51.5)
lnd_geom = gpd.GeoSeries([lnd_point])
lnd_layer = gpd.GeoDataFrame({'geometry': lnd_geom})
lnd_layer
```

|  | geometry |
| --- | --- |
| 0 | POINT (-0.1 51.5) |

查询此类图层的`.crs`会返回`None`，因此不会打印任何内容。

```python
lnd_layer.crs
```

这意味着`geopandas`不知道坐标参考系统是什么，并且不愿意猜测。除非手动指定坐标参考系统或从具有坐标参考系统元数据的源加载，否则`geopandas`不会对坐标系统做出任何明确的假设，除了说“我不知道”。考虑到可用坐标参考系统的多样性，这种行为是合理的，但与某些方法不同，例如 GeoJSON 文件格式规范，它做出了一个简化的假设，即所有坐标都具有经度/纬度坐标参考系统：`EPSG:4326`。

可以使用上面提到的`.set_crs`方法将坐标参考系统添加到`GeoSeries`或`GeoDataFrame`对象。

```python
lnd_layer = lnd_layer.set_crs(4326)
```

在使用`geopandas`和`rasterio`时，未指定坐标参考系统的数据集在大多数工作流程中不是问题，因为只考虑坐标。用户有责任确保在使用多个图层时，所有坐标都以相同的坐标参考系统给出（无论是否指定）。然而，在导出结果时，保留坐标参考系统定义很重要，因为其他软件通常*确实*使用并需要坐标参考系统定义进行计算。还应提到，在某些情况下，坐标参考系统规范被故意留空，例如在任意或非地理空间中处理图层时（模拟、内部建筑规划、地块尺度生态模式分析等）。

## 6.4 投影数据和未投影数据上的几何操作

`geopandas`包通过其依赖项`shapely`假设平面几何，并使用假定为坐标参考系统单位的距离/面积值进行工作。事实上，坐标参考系统定义通常被忽略，相应的函数（如绘图和距离计算）应用于“裸”`shapely`几何形状。因此，确保以下几点至关重要：

*   几何计算仅在投影坐标参考系统中应用
*   如果涉及多个图层——所有图层必须处于相同的（投影）坐标参考系统中
*   距离和面积值以坐标参考系统单位传入和返回

例如，要计算伦敦周围 100 *公里*的缓冲区，我们需要使用一个在投影坐标参考系统（例如`EPSG:27700`）中表示伦敦的图层，并以坐标参考系统单位（例如 100000 *米*）传递距离值。

在下面的代码块中，我们从头开始创建一个点图层`lnd_layer_proj`，其中包含一个代表伦敦的点（将其与我们上面创建的、处于地理坐标参考系统中的`lnd_layer`进行比较，参见第 6.3 节）。

```python
lnd_point_proj = shapely.Point(530000, 180000)
lnd_geom_proj = gpd.GeoSeries([lnd_point_proj], crs=27700)
lnd_layer_proj = gpd.GeoDataFrame({'geometry': lnd_geom_proj})
lnd_layer_proj
```

|  | geometry |
| --- | --- |
| 0 | POINT (530000 180000) |

现在，我们可以使用`.buffer`方法（第 4.2.3 节）来计算伦敦周围 100 *公里*的缓冲区。

```python
lnd_layer_proj_buff = lnd_layer_proj.buffer(100000)
lnd_layer_proj_buff
```

```
0    POLYGON ((630000 180000, 629518...
dtype: geometry
```

生成的缓冲区显示在图 6.1 的左侧面板中。

![两个部分显示了使用不同投影方法围绕伦敦的缓冲区。](img/fig6_1.jpg) <details id="kfig6_1"><summary>图 6.1 的详细描述</summary>

在 A 部分，标记为围绕一个投影点和 100 公里的距离，x 轴范围从 0 到 600,000，y 轴范围从 0 到 1,000,000。地图勾勒出英格兰的形状，一个圆形缓冲区围绕着东南部地区的一个点，表示围绕投影点的 100 公里缓冲区。在 B 部分，标记为围绕一个经纬度点，使用 1 度的距离，错误地近似 100 公里，x 轴范围从-8 到 2，y 轴范围从 50 到 58。地图也勾勒出英格兰，一个椭圆形缓冲区围绕着同一地区的一个点，但由于使用经纬度度数错误地近似距离，缓冲区的形状和大小有所不同。</details>

图 6.1： 伦敦周围的缓冲区

直接为处于地理坐标参考系统中的`lnd_layer`计算 100 *公里*的缓冲区是不可能的。由于`lnd_layer`以十进制度为单位，最接近 100 *公里*缓冲区的做法是使用 1 度的距离，这大致相当于 100 *公里*（在赤道上 1 度约为 111 *公里*）：

```python
lnd_layer_buff = lnd_layer.buffer(1)
lnd_layer_buff
```

```
/tmp/ipykernel_151433/855451079.py:1: UserWarning:

Geometry is in a geographic CRS. Results from 'buffer' are
likely incorrect. Use 'GeoSeries.to_crs()' to re-project
geometries to a projected CRS before this operation.
```

```
0    POLYGON ((0.9 51.5, 0.89518 51....
dtype: geometry
```

然而，这是不正确的，正如警告消息所示，并在图 6.1 的右侧面板中显示。度数与真实距离之间的关系在地球表面各处不同，我们不能假设它是固定的。

```python
uk = world[world['name_long'] == 'United Kingdom']
uk_proj = uk.to_crs(27700)
# 围绕投影点
base = uk_proj.plot(color='none', edgecolor='darkgrey', linewidth=0.5)
lnd_layer_proj_buff.plot(color='grey', edgecolor='black', alpha=0.5, ax=base)
lnd_layer_proj.plot(color='red', ax=base);
# 围绕经纬度点
base = uk.plot(color='none', edgecolor='darkgrey', linewidth=0.5)
lnd_layer_buff.plot(color='grey', edgecolor='black', alpha=0.5, ax=base)
lnd_layer.plot(color='red', ax=base);
```

## 6.5 何时重新投影？



上一节展示了如何手动设置坐标参考系统（CRS），例如使用 `lnd_layer.set_crs(4326)` 这样的表达式。然而，在实际应用中，CRS 通常在数据读入时自动设置。因此，在许多项目中，与 CRS 相关的主要任务是将对象从一个 CRS 转换到另一个。但是，何时应该转换数据？应该转换到哪个 CRS？这些问题没有明确的答案，CRS 的选择总是涉及权衡取舍（Maling 1992）。不过，本节提供了一些通用原则，可以帮助你做出决定。

首先，值得考虑何时进行转换。在某些情况下，转换到地理坐标参考系统是必要的，例如在线发布数据时（例如，使用 Python 包 `folium` 的基于 Leaflet 的地图）。另一种情况是当两个具有不同 CRS 的对象必须进行比较或组合时，正如我们尝试计算两个具有不同 CRS 的对象之间的距离时所示。

```
lnd_layer.distance(lnd_layer_proj)
```

```
/tmp/ipykernel_151433/2145313019.py:1: UserWarning:

Geometry is in a geographic CRS. Results from 'distance' are
likely incorrect. Use 'GeoSeries.to_crs()' to re-project
geometries to a projected CRS before this operation.

/tmp/ipykernel_151433/2145313019.py:1: UserWarning:

CRS mismatch between the CRS of left geometries and the CRS of
right geometries.
Use ‘to_crs()‘ to reproject one of the input geometries to match
the CRS of the other.

Left CRS: EPSG:4326
Right CRS: EPSG:27700
```

```
0    559715.614087
dtype: float64
```

这里，我们得到了一个无意义的距离值 559715，以及一个警告。

为了使 `lnd_layer` 和 `lnd_layer_proj` 对象在地理上具有可比性，必须将其中一个转换到另一个的 CRS。但是使用哪个 CRS 呢？答案取决于具体情况：许多项目，特别是涉及网络地图的项目，要求输出为 EPSG:4326，在这种情况下，值得转换投影对象。然而，如果项目需要几何计算，这意味着平面几何，例如计算缓冲区（第 6.4 节），则有必要将具有地理 CRS 的数据转换为具有投影 CRS 的等效对象，例如英国国家网格（EPSG:27700）。这是第 6.6 节的主题。

## 6.6 使用哪个 CRS？

使用哪个 CRS 的问题很棘手，很少有“正确”的答案：“不存在万能的投影，当远离指定框架的中心时，所有投影都会产生变形”（Bivand, Pebesma, and Gómez-Rubio 2013）。此外，你不应该在所有任务中都只依赖一种投影。可以在分析的某个部分使用一种投影，在另一个部分使用另一种投影，甚至在可视化时使用其他投影。始终尝试选择最符合你目标的 CRS！

当选择*地理* CRS 时，答案通常是 WGS84。它不仅用于网络地图，还因为 GPS 数据集以及成千上万的栅格和矢量数据集默认以该 CRS 提供。WGS84 是世界上最常见的 CRS，因此值得知道它的 EPSG 代码：4326。这个“神奇数字”可用于将具有不常见投影 CRS 的对象转换为被广泛理解的形式。

那么，当需要*投影* CRS 时呢？在某些情况下，这不是我们可以自由决定的：“通常投影的选择是由公共制图机构做出的”（Bivand, Pebesma, and Gómez-Rubio 2013）。这意味着在处理本地数据源时，最好使用数据提供的 CRS 进行处理，以确保兼容性，即使官方 CRS 不是最精确的。伦敦的例子很容易回答，因为英国国家网格（及其关联的 EPSG 代码 27700）众所周知，且原始数据集（`lnd_layer`）已经具有该 CRS。

一个常用的默认选择是通用横轴墨卡托（UTM），这是一组将地球划分为 60 个经度楔形和 20 个纬度段的 CRS。UTM CRS 使用的横轴墨卡托投影是保形的，但随着距离 UTM 带中心的增加，其面积和距离的扭曲会越来越严重。因此，GIS 软件 Manifold 的文档建议将使用 UTM 带的项目的经度范围限制在中央经线 6 度以内⁴。因此，我们建议仅在你的重点是保持相对较小区域的角度时才使用 UTM！

地球上几乎每个地方都有一个 UTM 代码，例如“60H”，它指代新西兰北部等地。UTM EPSG 代码从 32601 到 32660 顺序排列，用于北半球位置；从 32701 到 32760 用于南半球位置。

为了展示该系统的工作原理，让我们创建一个函数 `lonlat2UTM`，用于计算与地球上任何点关联的 EPSG 代码。

```
def lonlat2UTM(lon, lat):
    utm = (math.floor((lon + 180) / 6) % 60) + 1
    if lat > 0:
        utm += 32600
    else:
        utm += 32700
    return utm
```

以下命令使用此函数来识别奥克兰的 UTM 带和关联的 EPSG 代码。

```
lonlat2UTM(174.7, -36.9)
```

```
32760
```

这是另一个伦敦的例子（我们将 `lnd_layer` 中第一个几何体的坐标“解包”到 `lonlat2UTM` 函数参数中）。

```
lonlat2UTM(*lnd_layer.geometry.iloc[0].coords[0])
```

```
32630
```

目前，我们也有工具帮助我们选择合适的 CRS。例如，网页 [`crs-explorer.proj.org/`](https://crs-explorer.proj.org/) 根据选定的位置和类型列出了 CRS。重要提示：虽然这些工具在许多情况下很有帮助，但在应用推荐的 CRS 之前，你需要了解其属性。

在无法立即确定合适 CRS 的情况下，CRS 的选择应取决于后续地图和分析中最重要的属性。所有 CRS 要么是等面积的、等距的、保形的（形状保持不变），要么是这些特性的某种组合（第 1.4.2 节）。可以为感兴趣的区域创建具有本地参数的自定义 CRS，并且当没有单一 CRS 适用于所有任务时，可以在项目中使用多个 CRS。如果没有合适的 CRS，“大地测量计算”可以作为后备方案⁵。无论使用何种投影 CRS，对于覆盖数百公里的几何体，结果可能都不准确。

在决定自定义 CRS 时，我们建议如下：

*   使用兰伯特方位角等面积（LAEA）投影作为自定义本地投影（将原点的纬度和经度设置为研究区域的中心），这是一种在所有位置都保持面积相等的投影，但在数千公里外会扭曲形状

*   使用方位角等距（AEQD）投影，以精确计算点与本地投影中心点之间的直线距离

*   使用兰伯特保形圆锥（LCC）投影，适用于覆盖数千公里的区域，将圆锥设置为在割线之间保持合理的距离和面积特性

*   使用立体（STERE）投影，适用于极地地区，但注意不要依赖距离中心数千公里外的面积和距离计算

自动选择特定于本地数据集的投影 CRS 的一种可能方法是为研究区域的中心点创建一个方位角等距（AEQD）投影。这涉及创建一个自定义 CRS（没有 EPSG 代码），单位为米，基于数据集的中心点。请注意，应谨慎使用此方法：没有其他数据集将与创建的自定义 CRS 兼容，并且当用于覆盖数百公里的广泛数据集时，结果可能不准确。



本节概述的原则同样适用于矢量和栅格数据集。然而，坐标参考系转换的某些特性对每种地理数据模型而言是独特的。我们将在第 6.7 节介绍矢量数据转换的特殊性，在第 6.8 节介绍栅格转换的特殊性。最后一节，第 6.9 节，展示了如何创建自定义地图投影。

## 6.7 重投影矢量几何

第 1.2 节演示了矢量几何如何由点构成，以及点如何构成更复杂对象（如线和多边形）的基础。因此，重投影矢量就是转换这些点的坐标，这些点构成了线和多边形的顶点。

第 6.4 节包含一个示例，其中必须将一个`GeoDataFrame`转换为具有不同坐标参考系的等效对象，以计算两个对象之间的距离。矢量图层的重投影使用`.to_crs`方法完成。

```
lnd_layer2 = lnd_layer.to_crs(27700)
```

既然已经创建了`lnd_layer`的转换版本，就可以使用`.distance`方法找到伦敦两个表示之间的距离。

```
lnd_layer2.distance(lnd_layer_proj)
```

```
0    2017.949587
dtype: float64
```

`lnd_layer`和`lnd_layer2`相距仅略超过 2 *公里*，这可能会令人惊讶！两个点之间的位置差异并非由于转换操作的不完善（实际上非常精确），而是由于在创建`lnd_layer`和`lnd_layer_proj`时手动指定坐标的精度较低。

下面还使用`cycle_hire_osm`演示了重投影到不同坐标参考系的过程，这是一个点图层，代表伦敦可以租用自行车的“停靠站”。当对象的坐标参考系被转换时，与给定几何列关联的坐标参考系对象的内容会发生变化。在下面的代码块中，我们创建了一个具有投影坐标参考系的`cycle_hire_osm`新版本。

```
cycle_hire_osm_projected = cycle_hire_osm.to_crs(27700)
cycle_hire_osm_projected.crs
```

```
<Projected CRS: EPSG:27700>
Name: OSGB36 / British National Grid
Axis Info [cartesian]:
- E[east]: Easting (metre)
- N[north]: Northing (metre)
Area of Use:
- name: United Kingdom (UK) - offshore to boundary of UKCS
within 4945'N to 61N and 9W to 2E; onshore Great Britain
(England, Wales and Scotland). Isle of Man onshore.
- bounds: (-9.01, 49.75, 2.01, 61.01)
Coordinate Operation:
- name: British National Grid
- method: Transverse Mercator
Datum: Ordnance Survey of Great Britain 1936
- Ellipsoid: Airy 1830
- Prime Meridian: Greenwich
```

生成的对象具有一个新的坐标参考系，其 EPSG 代码为 27700。如何查找有关此 EPSG 代码或任何代码的更多详细信息？一种选择是在线搜索。另一种选择是在 Python 环境中创建一个独立的坐标参考系对象（使用`pyproj.CRS.from_string`或`pyproj.CRS.from_epsg`，参见第 6.2 节），然后查询其属性，例如`.name`和`.to_wkt()`。

```
crs_lnd_new = pyproj.CRS.from_epsg(27700)
crs_lnd_new.name, crs_lnd_new.to_wkt()
```

```
('OSGB36 / British National Grid',
 'PROJCRS["OSGB36 / British National Grid",BASEGEOGCRS["OSGB36",
 DATUM["Ordnance Survey of Great Britain 1936",ELLIPSOID
 ["Airy 1830",6377563.396,299.3249646,LENGTHUNIT["metre",1]]],
 PRIMEM["Greenwich",0,ANGLEUNIT["degree",0.0174532925199433]],
 ID["EPSG",4277]],CONVERSION["British National Grid",
 METHOD["Transverse Mercator",ID["EPSG",9807]],
 PARAMETER["Latitude of natural origin",49,
 ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8801]],
 PARAMETER["Longitude of natural origin",-2,ANGLEUNIT["degree",
 0.0174532925199433],ID["EPSG",8802]],PARAMETER["Scale
 factor at natural origin",0.9996012717,SCALEUNIT["unity",1],
 ID["EPSG",8805]],PARAMETER["False easting",400000,
 LENGTHUNIT["metre",1],ID["EPSG",8806]],
 PARAMETER["False northing",-100000,LENGTHUNIT["metre",1],
 ID["EPSG",8807]]],CS[Cartesian,2],
 AXIS["(E)",east,ORDER[1],LENGTHUNIT["metre",1]],
 AXIS["(N)",north,ORDER[2],LENGTHUNIT["metre",1]],
 USAGE[SCOPE["Engineering survey, topographic mapping."],
 AREA["United Kingdom (UK) - offshore to boundary of UKCS
 within 4945\'N to 61N and 9W to 2E; onshore Great Britain
 (England, Wales and Scotland). Isle of Man onshore."],
 BBOX[49.75,-9.01,61.01,2.01]],ID["EPSG",27700]]')
```

结果显示 EPSG 代码 27700 代表英国国家网格，这个结果本可以通过在线搜索“EPSG 27700”找到。

## 6.8 重投影栅格几何

上一节描述的坐标参考系概念同样适用于栅格。然而，矢量和栅格的重投影存在重要差异：转换矢量对象涉及更改每个顶点的坐标，但这不适用于栅格数据。栅格由相同大小的矩形单元组成（以地图单位表示，如度或米），因此通常不切实际地单独转换像素的坐标。栅格重投影涉及在目标坐标参考系中创建一个新的栅格对象，通常其列数和行数与原始栅格不同。随后必须重新估算属性，以便用适当的值“填充”新像素。换句话说，栅格重投影可以被视为两个独立的空间操作：将栅格范围矢量重投影到另一个坐标参考系（第 6.7 节），以及通过重采样计算新的像素值（第 4.3.3 节）。由于这种额外的复杂性，在大多数同时使用栅格和矢量数据的情况下，最好避免重投影栅格，而是重投影矢量。

栅格重投影过程使用`rasterio.warp`子包中的两个函数完成：

1.  `rasterio.warp.calculate_default_transform`，用于根据源栅格的尺寸和范围，在目标坐标参考系中计算新的转换矩阵。或者，可以从现有栅格获取目标转换矩阵；当我们需要将一个栅格与另一个栅格对齐时，这是常见做法，例如为了能够在栅格代数运算中组合它们（第 3.3.3 节）（见下文）

2.  `rasterio.warp.reproject`，在第 4.3.3 节中介绍，使用用户选择的重采样方法（如最近邻或双线性）计算目标网格中的单元值

让我们看两个栅格转换的例子：使用分类数据和连续数据。土地覆盖数据通常由分类地图表示。`nlcd.tif`文件提供了美国犹他州一个小区域的信息，该信息来自 NAD83 / UTM zone 12N 坐标参考系下的 2011 年国家土地覆盖数据库。我们已经在本章开头创建了与`nlcd.tif`文件的连接，命名为`src_nlcd`。

```
src_nlcd
```

```
<open DatasetReader name='data/nlcd.tif' mode='r'>
```

回顾前面的章节，栅格转换矩阵和尺寸可以通过文件连接使用`src_nlcd.transform`、`src_nlcd.width`、`src_nlcd.height`和`src_nlcd.bounds`分别访问。

这些信息将用于计算目标转换矩阵。

首先，让我们定义目标坐标参考系。在本例中，我们选择 WGS84（EPSG 代码 4326）。

```
dst_crs = 'EPSG:4326'
```

现在，我们准备使用`rasterio.warp.calculate_default_transform`计算目标栅格转换矩阵（`dst_transform`）和目标尺寸（`dst_width`、`dst_height`），如下所示：

```
dst_transform, dst_width, dst_height = rasterio.warp.calculate_default_transform(
    src_nlcd.crs,
    dst_crs,
    src_nlcd.width,
    src_nlcd.height,
    *src_nlcd.bounds
)
```

以下是结果。



```
dst_transform
```

```
Affine(0.00031506316853514724, 0.0, -113.24138811813536,
       0.0, -0.00031506316853514724, 37.51912722777022)
```

```
dst_width
```

```
1244
```

```
dst_height
```

```
1246
```

回顾第 4.3.3 节，使用`rasterio.warp.reproject`进行重采样可以直接写入一个‘目标’栅格文件连接。因此，我们的下一步是创建用于将重投影后的栅格写入文件的元数据文件。为方便起见，我们获取源栅格的元数据（`src_nlcd.meta`），创建一个副本（`dst_kwargs`），然后更新那些需要更改的特定属性。请注意，重投影过程通常会创建‘无数据’像素，即使输入栅格中没有，因为栅格方向发生了变化，并且需要‘填充’边缘以恢复矩形范围。例如，一个重投影后的栅格可能呈现为一个‘倾斜的’矩形，位于一个更大的直角矩形范围内，而倾斜矩形周围的边距不可避免地被‘无数据’填充（例如，图 6.2 (b)中边缘周围的白色条纹就是重投影产生的‘无数据’像素）。如果不存在现有定义，我们需要指定一个我们选择的‘无数据’值，或者保留现有的源栅格‘无数据’设置，例如本例中的 255。

```python
dst_kwargs = src_nlcd.meta.copy()
dst_kwargs.update({
    'crs': dst_crs,
    'transform': dst_transform,
    'width': dst_width,
    'height': dst_height
})
dst_kwargs
```

```python
{'driver': 'GTiff',
 'dtype': 'uint8',
 'nodata': 255.0,
 'width': 1244,
 'height': 1246,
 'count': 1,
 'crs': 'EPSG:4326',
 'transform': Affine(0.00031506316853514724, 0.0, -113.24138811813536,
        0.0, -0.00031506316853514724, 37.51912722777022)}
```

![在标记为原始的 A 部分，E P S G:26912，x 轴范围从 305,000 到 335,000，y 轴范围从 4.115 百万到 4.150 百万。栅格使用颜色编码表示不同的分类值。在标记为重投影的 B 部分，E P S G:4326，x 轴范围从负 113.2 到负 112.85，y 轴范围从 37.15 到 37.50。栅格显示与 A 部分相同的分类数据，但由于重投影过程，形状略有改变。](img/fig6_2.jpg)

图 6.2： 使用最近邻重采样对分类栅格进行重投影

现在，我们准备创建重投影后的栅格。这里，重投影发生在两个文件连接之间，这意味着栅格值数组不会一次性读入内存。（也可以重投影到内存中的`ndarray`对象。）

要写入重投影后的栅格，我们首先使用之前创建的更新后的元数据对象（`dst_kwargs`），创建一个指向我们选择的输出文件路径（`'output/nlcd_4326.tif'`）的目标文件连接`dst_nlcd`：

```python
dst_nlcd = rasterio.open('output/nlcd_4326.tif', 'w', **dst_kwargs)
```

然后，我们使用`rasterio.warp.reproject`函数计算并将重投影结果写入`dst_nlcd`文件连接。

```python
rasterio.warp.reproject(
    source=rasterio.band(src_nlcd, 1),
    destination=rasterio.band(dst_nlcd, 1),
    src_transform=src_nlcd.transform,
    src_crs=src_nlcd.crs,
    dst_transform=dst_transform,
    dst_crs=dst_crs,
    resampling=rasterio.enums.Resampling.nearest
)
```

注意——就像第 4.3.3 节中的示例一样——源和目标接受一个使用`rasterio.band`创建的‘波段’对象。本例中只有一个波段。如果有更多波段，我们需要在循环中对每个波段重复此过程，使用`i`代替`1`。最后，我们关闭文件连接，以便数据实际写入。

```python
dst_nlcd.close()
```

新对象的许多属性与之前的不同，包括列数和行数（因此单元格数量）、分辨率（从米转换为度）以及范围，如下通过比较源和目标栅格的`.meta`对象总结所示。

```python
src_nlcd.meta
```

```python
{'driver': 'GTiff',
 'dtype': 'uint8',
 'nodata': 255.0,
 'width': 1073,
 'height': 1359,
 'count': 1,
 'crs': CRS.from_epsg(26912),
 'transform': Affine(31.530298224786595, 0.0, 301903.344386758,
        0.0, -31.52465870178793, 4154086.47216415)}
```

```python
src_nlcd_4326 = rasterio.open('output/nlcd_4326.tif')
src_nlcd_4326.meta
```

```python
{'driver': 'GTiff',
 'dtype': 'uint8',
 'nodata': 255.0,
 'width': 1244,
 'height': 1246,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.00031506316853514724, 0.0, -113.24138811813536,
        0.0, -0.00031506316853514724, 37.51912722777022)}
```

检查唯一的栅格值告诉我们，新栅格具有相同的类别，加上代表‘无数据’的值 255：

```python
np.unique(src_nlcd.read(1))
```

```python
array([1, 2, 3, 4, 5, 6, 7, 8], dtype=uint8)
```

```python
np.unique(src_nlcd_4326.read(1))
```

```python
array([   1,   2,   3,   4,   5,   6,   7,   8, 255], dtype=uint8)
```

图 6.2 直观地展示了重投影的效果，比较了`nlcd.tif`（输入）和`nlcd_4326.tif`（重投影结果）。

```python
rasterio.plot.show(src_nlcd, cmap='Set3');
rasterio.plot.show(src_nlcd_4326, cmap='Set3');
```

在上面的例子中，我们使用`rasterio.warp.calculate_default_transform`自动计算了一个最优（即最能保留信息）的目标网格。当对目标栅格的空间属性没有特定要求时，这是合适的。也就是说，我们不需要获得特定的原点和分辨率，而只是希望尽可能保留栅格值。为此，`rasterio.warp.calculate_default_transform`会‘尝试’保持目标栅格的范围和分辨率与源尽可能相似。然而，在其他情况下，我们需要将栅格重投影到一个特定的‘模板’中，以便它对应于，例如，我们在分析中使用的其他栅格。在下面的代码示例中，我们再次重投影`nlcd.tif`栅格，但这次使用`nlcd_4326.tif`重投影结果作为‘模板’来演示这种替代工作流程。

首先，我们创建一个到‘模板’栅格的连接以读取其元数据。

```python
template = rasterio.open('output/nlcd_4326.tif')
template.meta
```

```python
{'driver': 'GTiff',
 'dtype': 'uint8',
 'nodata': 255.0,
 'width': 1244,
 'height': 1246,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(0.00031506316853514724, 0.0, -113.24138811813536,
        0.0, -0.00031506316853514724, 37.51912722777022)}
```

然后，我们使用这个完全相同的元数据创建一个写模式连接到我们的目标栅格，这意味着重采样结果将具有与‘模板’相同的属性。

```python
dst_nlcd_2 = rasterio.open('output/nlcd_4326_2.tif', 'w', **template.meta)
```

现在，我们可以使用`rasterio.warp.reproject`进行重采样并写入结果。

```python
rasterio.warp.reproject(
    source=rasterio.band(src_nlcd, 1),
    destination=rasterio.band(dst_nlcd_2, 1),
    src_transform=src_nlcd.transform,
    src_crs=src_nlcd.crs,
    dst_transform=dst_nlcd_2.transform,
    dst_crs=dst_nlcd_2.crs,
    resampling=rasterio.enums.Resampling.nearest
)
dst_nlcd_2.close()
```

自然，最后两个示例的输出——`nlcd_4326.tif`和`nlcd_4326_2.tif`——是相同的，因为我们使用了相同的目标网格和相同的源数据。我们可以用`np.all`来检查。

```python
d = rasterio.open('output/nlcd_4326.tif').read(1) == \
    rasterio.open('output/nlcd_4326_2.tif').read(1)
np.all(d)
```

```python
np.True_
```

区别在于，在第一个示例中，我们使用`rasterio.warp.calculate_default_transform`自动计算了模板，而在第二个示例中，我们使用了一个现有的栅格作为‘模板’。



重要的是，当模板栅格的分辨率比源栅格“粗糙”得多时，应使用`rasterio.enums.Resampling.average`（用于连续栅格）或`rasterio.enums.Resampling.mode`（用于分类栅格）重采样方法，而不是`rasterio.enums.Resampling.nearest`。否则，大部分数据将会丢失，因为“最近邻”方法只能为每个目标栅格像素捕获一个像素值。

重投影连续栅格（具有数值或，本例中为整数值）遵循几乎相同的流程。下面以航天飞机雷达地形测绘任务（SRTM）的`srtm.tif`为例进行演示，该数据集使用 WGS84 坐标参考系统，以米为单位表示海平面以上的高度（高程）。

我们将把这个数据集重投影到一个投影坐标参考系统中，但不使用最近邻方法。相反，我们将使用双线性方法，该方法基于原始栅格中四个最近的单元格计算输出单元格值。投影数据集中的值是这四个单元格值的距离加权平均值：输入单元格距离输出单元格中心越近，其权重越大。以下代码段创建了一个表示 WGS 84 / UTM zone 12N 的文本字符串，并使用双线性方法将栅格重投影到此坐标参考系统中。代码与本节第一个示例中的代码几乎相同，只是更改了源文件和目标文件名，并将`rasterio.enums.Resampling.nearest`替换为`rasterio.enums.Resampling.bilinear`。

```python
dst_crs = 'EPSG:32612'
dst_transform, dst_width, dst_height = rasterio.warp.calculate_default_transform(
    src_srtm.crs,
    dst_crs,
    src_srtm.width,
    src_srtm.height,
    *src_srtm.bounds
)
dst_kwargs = src_srtm.meta.copy()
dst_kwargs.update({
    'crs': dst_crs,
    'transform': dst_transform,
    'width': dst_width,
    'height': dst_height
})
dst_srtm = rasterio.open('output/srtm_32612.tif', 'w', **dst_kwargs)
rasterio.warp.reproject(
    source=rasterio.band(src_srtm, 1),
    destination=rasterio.band(dst_srtm, 1),
    src_transform=src_srtm.transform,
    src_crs=src_srtm.crs,
    dst_transform=dst_transform,
    dst_crs=dst_crs,
    resampling=rasterio.enums.Resampling.bilinear
)
dst_srtm.close()
```

图 6.3 展示了输入和重投影后的 SRTM 栅格。

```python
rasterio.plot.show(src_srtm);
rasterio.plot.show(rasterio.open('output/srtm_32612.tif'));
```

![在标记为“原始 E P S G:4326”的 A 部分，x 轴范围从负 113.2 到负 112.9，y 轴范围从 37.15 到 37.50。栅格以颜色渐变显示高程数据。在标记为“重投影 E P S G:32612”的 B 部分，x 轴范围从 310,000 到 330,000，y 轴范围从 4.115 百万到 4.150 百万。显示的是相同的高程数据，但由于重投影过程，栅格被轻微拉伸和偏移。](img/fig6_3.jpg)

图 6.3： 使用双线性重采样重投影连续栅格

## 6.9 自定义地图投影

由`AUTHORITY:CODE`标识符（如`EPSG:4326`）捕获的已建立坐标参考系统非常适合许多应用。然而，在某些情况下，使用替代投影或创建自定义坐标参考系统是可取的。第 6.6 节提到了使用自定义坐标参考系统的原因，并提供了几种可能的方法。这里，我们展示如何在 Python 中应用这些想法。

一种方法是获取坐标参考系统的现有 WKT 定义，修改其一些元素，然后使用新定义进行重投影，使用上面为矢量图层（第 6.7 节）和栅格（第 6.8 节）所示的重投影方法。例如，让我们将`zion.gpkg`矢量图层转换为自定义的方位等距投影（AEQD）坐标参考系统。使用自定义 AEQD 坐标参考系统需要知道数据集中心点的坐标（以度为单位，地理坐标参考系统）。在我们的例子中，可以通过计算转换为 WGS84 的`zion`图层的质心来提取此信息：

```python
lon, lat = zion.to_crs(4326).union_all().centroid.coords[0]
lon, lat
```

```
(-113.02644198455553, 37.298236985233885)
```

接下来，我们可以在`coords`中使用获得的`lon`/`lat`坐标来更新下面所示的方位等距投影（AEQD）坐标参考系统的 WKT 定义。注意，我们只修改了下面的两个值——将“Central_Meridian”修改为经度，将“Latitude_Of_Origin”修改为质心的纬度。

```python
my_wkt = f'''PROJCS["Custom_AEQD",
 GEOGCS["GCS_WGS_1984",
  DATUM["WGS_1984",
   SPHEROID["WGS_1984",6378137.0,298.257223563]],
  PRIMEM["Greenwich",0.0],
  UNIT["Degree",0.0174532925199433]],
 PROJECTION["Azimuthal_Equidistant"],
 PARAMETER["Central_Meridian",{lon}],
 PARAMETER["Latitude_Of_Origin",{lat}],
 UNIT["Meter",1.0]]'''
print(my_wkt)
```

```
PROJCS["Custom_AEQD",
 GEOGCS["GCS_WGS_1984",
  DATUM["WGS_1984",
   SPHEROID["WGS_1984",6378137.0,298.257223563]],
  PRIMEM["Greenwich",0.0],
  UNIT["Degree",0.0174532925199433]],
 PROJECTION["Azimuthal_Equidistant"],
 PARAMETER["Central_Meridian",-113.02644198455553],
 PARAMETER["Latitude_Of_Origin",37.298236985233885],
 UNIT["Meter",1.0]]
```

这种方法的最后一步是将我们的原始对象（`zion`）转换到我们新的自定义坐标参考系统（`zion_aeqd`）。

```python
zion_aeqd = zion.to_crs(my_wkt)
```

自定义投影也可以交互式地创建，例如，使用 Projection Wizard⁶ Web 应用程序（Šavrič, Jenny, and Jenny 2016）。该网站允许您选择数据的空间范围和变形属性，并返回可能的投影列表。该列表还包含投影的 WKT 定义，您可以复制并用于重投影。有关使用 WKT 字符串创建自定义坐标参考系统定义的详细信息，请参阅 Open Geospatial Consortium（Open Geospatial Consortium 2019）。

PROJ 字符串也可用于创建自定义投影，接受投影固有的局限性，特别是覆盖大面积地理区域的几何体，如第 6.2 节所述。已经开发了许多投影，可以通过 PROJ 字符串的`+proj=`元素进行设置，仅 PROJ 网站上就详细描述了数十种投影。

在绘制世界地图并保持面积关系时，如图 6.4 所示的摩尔威德投影是一个流行且通常明智的选择（Jenny et al. 2017）。要使用此投影，我们需要在`.to_crs`方法中使用 proj-string 元素`'+proj=moll'`来指定它：

```python
world.to_crs('+proj=moll').plot(color='none', edgecolor='black');
```

![一张世界地图，x 轴范围从负 1500 万到 1500 万，y 轴范围从负 500 万到 500 万。大陆和国家的轮廓有轻微的水平拉伸，这是摩尔威德投影的特征。地图以扭曲的椭圆形显示了世界陆地和政治边界。](img/fig6_4.jpg)

图 6.4： 世界的摩尔威德投影

在绘制世界地图时，通常希望最小化所有空间属性（面积、方向、距离）的变形。实现这一目标最受欢迎的投影之一是温克尔三重投影（`'+proj=wintri'`），如图 6.5 所示。

```python
world.to_crs('+proj=wintri').plot(color='none', edgecolor='black');
```



![一张世界地图，x 轴范围从负 2000 万到 2000 万，y 轴范围从负 1000 万到 1000 万。各大洲和国家的轮廓在面积、方向和距离变形之间取得了轻微的折中，这是温克尔三重投影的特征。该地图以略微弯曲的矩形形状，对世界陆地和政治边界进行了平衡的呈现。](img/fig6_5.jpg)

图 6.5： 世界温克尔三重投影

此外，`proj-string` 参数可以在大多数 CRS 定义中进行修改，例如，可以使用 `+lon_0` 和 `+lat_0` 参数调整投影中心。下面的代码将坐标转换为以纽约市经纬度为中心的兰伯特方位角等面积投影（图 6.6）。

```
world.to_crs('+proj=laea +x_0=0 +y_0=0 +lon_0=-74 +lat_0=40') \
    .plot(color='none', edgecolor='black');
```

![一张使用兰伯特方位角等面积投影的世界地图，以纽约市为中心。x 轴范围从负 1000 万到 1000 万，y 轴范围从负 1000 万到 1000 万。地图显示了各大洲和国家的轮廓，边缘有显著的变形，这是该投影的特征。该投影保持等面积特性，纽约市位于中心，中心周围的陆地看起来更准确，而外部区域则被拉伸和压缩。](img/fig6_6.jpg)

图 6.6： 以纽约市为中心的世界兰伯特方位角等面积投影

关于 CRS 修改的更多信息可以在《使用 PROJ》文档⁷中找到。

# 7 地理数据 I/O

DOI: [10.1201/9781003379911-7](https://doi.org/10.1201/9781003379911-7)

## 前提条件

本章需要导入以下包：

```
import urllib.request
import zipfile
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import shapely
import pyogrio
import geopandas as gpd
import rasterio
import rasterio.plot
import cartopy
import osmnx as ox
```

它还依赖以下数据文件：

```
nz = gpd.read_file('data/nz.gpkg')
nz_elev = rasterio.open('data/nz_elev.tif')
```

## 7.1 简介

本章是关于读取和写入地理数据。地理数据输入对于地理计算至关重要：没有数据，现实世界的应用是不可能的。数据输出也至关重要，它使其他人能够使用你工作产生的有价值的新数据集或改进的数据集。总的来说，这些输入/输出过程可以称为数据 I/O。

地理数据 I/O 通常在项目的开始和结束时用几行代码完成。它常被忽视，认为是一个简单的一步过程。然而，在项目初期犯下的错误（例如，使用过时或在某些方面有缺陷的数据集）可能会在后期导致大问题，因此值得投入大量时间来识别哪些数据集可用、在哪里可以找到它们以及如何获取它们。这些主题在第 7.2 节中有所介绍，该节描述了几个地理门户，它们总共包含数太字节的数据，以及如何使用它们。为了进一步方便数据访问，已经开发了许多用于下载地理数据的包，如第 7.3 节所示。

有许多地理文件格式，每种格式都有其优缺点，在第 7.4 节中进行了描述。高效读取和写入文件的过程分别在第 7.5 节和第 7.6 节中介绍。

## 7.2 获取开放数据

互联网上有大量且不断增长的地理数据，其中许多可以免费访问和使用（需适当注明其提供者）¹。在某些方面，现在数据太多了，因为通常有多个地方可以访问同一数据集。有些数据集质量较差。在这种情况下，知道去哪里查找至关重要，因此第一节涵盖了一些最重要的来源。各种“地理门户”（提供地理空间数据集的网络服务，例如 [Data.gov](http://Data.gov)²）是一个很好的起点，提供广泛的数据，但通常仅限于特定位置（如该主题的更新维基百科页面³所示）。

一些全球地理门户克服了这个问题。例如，GEOSS 门户⁴和哥白尼数据空间生态系统⁵包含许多具有全球覆盖范围的栅格数据集。可以从美国国家航空航天局（NASA）运营的 SEDAC⁶ 门户和欧盟的 INSPIRE 地理门户⁷访问大量矢量数据集，这些数据集具有全球和区域覆盖范围。

大多数地理门户提供图形界面，允许根据空间和时间范围等特征查询数据集，美国地质调查局的 EarthExplorer⁸ 和 NASA 的 EarthData Search⁹ 是主要的例子。在浏览器上交互式地探索数据集是了解可用图层的有效方式。然而，从可重复性和效率的角度来看，最好使用代码下载数据。可以从命令行使用多种技术发起下载，主要是通过 URL 和 API（例如，参见 Sentinel API¹⁰）。

托管在静态 URL 上的文件可以使用以下方法下载，如下方代码块所示，该代码块访问 Natural Earth Data¹¹ 网站以下载世界机场图层 zip 文件并提取其中包含的 ESRI Shapefile。请注意，下载代码因服务器检查请求的 User-agent 头而变得复杂，这基本上是为了确保下载是通过浏览器进行的。为了克服这一点，我们在代码中添加了一个对应于来自浏览器（如 Firefox）请求的头。

```
# Set URL+filename
url = https://naciscdn.org/naturalearth/10m/cultural/ne_10m_airports.zip
filename = 'output/ne_10m_airports.zip'
# Download
urllib.request.urlretrieve(url, filename)
# Extract
f = zipfile.ZipFile(filename, 'r')
f.extractall('output')
f.close()
```

然后可以使用 `geopandas` 导入并在输出目录中创建的 ESRI Shapefile，并进行绘图（图 7.1），如下所示。

```
ne = gpd.read_file(filename.replace('.zip', '.shp'))
ne.plot();
```

![一张散点图，显示了世界机场的位置。x 轴范围从负 150 到 150，代表经度，y 轴范围从负 50 到 50，代表纬度。地图上布满了散布在世界各地的点，在某些区域密集聚集，代表全球的机场位置。](img/fig7_1.jpg)

图 7.1： 世界机场图层，使用 Python 从 Natural Earth Data 网站下载

## 7.3 地理数据包

已经开发了几个 Python 包用于访问地理数据，下面演示了其中两个。这些包为一个或多个空间库或地理门户提供接口，旨在使从命令行访问数据更快。

行政边界在空间分析中通常很有用。可以使用 **cartopy** 包（Met Office 2010-2015）中的 `cartopy.io.shapereader.natural_earth` 函数访问这些边界。例如，以下代码将美国县的 'admin_2_counties' 数据集加载到 GeoDataFrame 中。



```
filename = cartopy.io.shapereader.natural_earth(
    resolution='10m',
    category='cultural',
    name='admin_2_counties'
)
counties = gpd.read_file(filename)
counties
```

|  | FEATURECLA | SCALERANK | … | NAME_ZHT | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | Admin-2 scale rank | 0 | … | 霍特科姆縣 | MULTIPOLYGON (((-122.75302 48.9… |
| 1 | Admin-2 scale rank | 0 | … | 奧卡諾根縣 | POLYGON ((-120.85196 48.99251, … |
| 2 | Admin-2 scale rank | 0 | … | 費里縣 | POLYGON ((-118.83688 48.99251, … |
| … | … | … | … | … | … |
| 3221 | Admin-2 scale rank | 0 | … | 維拉爾巴 | POLYGON ((-66.44407 18.17665, -… |
| 3222 | Admin-2 scale rank | 0 | … | 大薩瓦納 | POLYGON ((-66.88464 18.02481, -… |
| 3223 | Admin-2 scale rank | 0 | … | 馬里考 | POLYGON ((-66.89856 18.1879, -6… |

生成的图层 `counties` 如图 7.2 所示。

```
counties.plot();
```

![x 轴范围从负 150 到 150，代表经度，y 轴范围从 25 到 50，代表纬度。地图勾勒出美国轮廓，包括阿拉斯加和夏威夷，并划定了各县界。](img/fig7_2.jpg)

图 7.2： 美国各县，使用 `cartopy` 包从 Natural Earth Data 网站下载

请注意，图 7.2 的 x 轴跨越了整个经度范围，介于-180 到 180 之间，因为阿留申群岛县（在地图上很小且难以看清）跨越了国际日期变更线。

其他来自 NaturalEarth 的图层可以通过相同方式访问。你需要在 Natural Earth Data 中指定所请求数据集的分辨率、类别和名称，然后运行 `cartopy.io.shapereader.natural_earth`，该函数会下载文件并返回路径，最后将文件读入 Python 环境，例如使用 `gpd.read_file`。这是与之前展示的“直接”下载文件（第 7.2 节）不同的另一种方法。

第二个示例使用 `osmnx` 包（Boeing 2017）从 OpenStreetMap (OSM) 数据库中查找公园。如下方代码块所示，OpenStreetMap 数据可以使用 `ox.features.features_from_place` 函数获取。第一个参数是一个字符串，该字符串会被地理编码为一个多边形（也可以使用 `ox.features.features_from_bbox` 和 `ox.features.features_from_polygon` 来查询自定义感兴趣区域）。第二个参数指定 OSM 标签¹²，用于选择我们感兴趣的 OSM 元素（本例中是公园），这些标签由键值对表示。

```
parks = ox.features.features_from_place(
    query='leeds uk',
    tags={'leisure': 'park'}
)
```

结果是一个包含利兹市公园的 GeoDataFrame。现在，我们可以使用 `explore` 函数绘制几何图形，并在工具提示中显示 `name` 属性（图 7.3）。

```
parks[['name', 'geometry']].explore()
```

![利兹市及其周边地区和公园的详细视图。公园散布在中心区域和周边社区。主要道路和街道被突出显示，河流和地形等地理特征在背景中可见。](img/fig7_3.jpg)

图 7.3： 利兹市的公园，基于 OpenStreetMap 数据，使用 `osmnx` 包下载

需要注意的是，`osmnx` 包从 Overpass API¹³ 下载 OSM 数据，该 API 有速率限制，因此不适合查询覆盖非常大的区域。为了克服这一限制，你可以下载 OSM 数据提取文件，例如从 Geofabrik¹⁴ 下载 Shapefile 格式的数据，然后将其从文件加载到 Python 环境中。

OpenStreetMap 是一个庞大的全球众包数据库，每天都在增长，并拥有更广泛的工具生态系统，可以轻松访问数据，从用于快速开发和测试 OSM 查询的 Overpass turbo¹⁵ 网络服务，到用于将数据导入 PostGIS 数据库的 `osm2pgsql`。尽管从 OSM 派生的数据集质量各不相同，但数据源和更广泛的 OSM 生态系统具有许多优势：它们提供全球可用、免费且由于志愿者大军而不断改进的数据集。使用 OSM 鼓励“公民科学”并回馈数字公地（你可以在 [`www.openstreetmap.org/`](https://www.openstreetmap.org/) 开始编辑代表你熟悉地区的数据）。

获取空间信息的一种方法是执行地理编码——将位置描述（通常是地址）转换为一组坐标。这通常通过向在线服务发送查询并获取位置作为结果来完成。存在许多此类服务，它们在地理编码方法、使用限制、成本或 API 密钥要求方面各不相同。Nominatim¹⁶ 是一个著名的免费服务，基于 OpenStreetMap 数据，还有许多其他免费和商业地理编码服务。

`geopandas` 提供了 `gpd.tools.geocode` 函数，可以将地址地理编码为 GeoDataFrame。它内部使用 `geopy` 包，通过 `provider` 参数支持多个提供商（使用 `geopy.geocoders.SERVICE_TO_GEOCODER` 查看可能的选项）。下面的示例搜索位于伦敦苏豪区一栋建筑上的约翰·斯诺蓝色牌匾¹⁷ 的坐标。结果是一个 GeoDataFrame，包含我们传递给 `gpd.tools.geocode` 的地址和检测到的点位置。

```
result = gpd.tools.geocode('54 Frith St, London W1D 4SJ, UK', timeout=10)
result
```

|  | geometry | address |
| --- | --- | --- |
| 0 | POINT (-0.13178 51.51377) | 54, Frith Street, W1D 3JD, Frit… |

重要的是，(1) 我们可以传递多个地址的列表，而不仅仅是一个，从而生成具有相应多行的 GeoDataFrame；(2) “无结果”响应由 `POINT EMPTY` 几何图形表示，如下例所示。

```
result = gpd.tools.geocode(
    ['54 Frith St, London W1D 4SJ, UK', 'abcdefghijklmnopqrstuvwxyz'],
    timeout=10
)
result
```

|  | geometry | address |
| --- | --- | --- |
| 0 | POINT (-0.13178 51.51377) | 54, Frith Street, W1D 3JD, Frit… |
| 1 | POINT EMPTY | None |

结果使用 `.explore` 函数在图 7.4 中可视化。我们使用 `.explore` 的 `marker_kwds` 参数使标记更大（参见第 8.3.2 节）。

```
result.iloc[[0]].explore(color='red', marker_kwds={'radius':20})
```

![伦敦某区域的详细视图，街道和建筑物有标签。一个大的圆形标记在地图上标出了一个特定位置，位于两条街道的交汇处附近。周围的建筑物、商店和兴趣点用图标标记，主要街道清晰可见。](img/fig7_4.jpg)

图 7.4： 伦敦的特定地址，已地理编码为 GeoDataFrame

## 7.4 文件格式

地理数据集通常存储为文件或空间数据库。文件格式通常可以存储矢量或栅格数据，而像 PostGIS 这样的空间数据库可以存储两者。文件格式的多样性可能令人困惑，但自 1960 年代 GIS 软件诞生以来，已经进行了大量的整合和标准化，当时哈佛大学创建了第一个广泛分发的空间分析程序 SYMAP（Coppock and Rhind 1991）。



GDAL（最初发音为“goo-dal”，其中双“o”代表面向对象），即地理空间数据抽象库，自 2000 年发布以来，已解决了许多与地理文件格式不兼容相关的问题。GDAL 为读取和写入多种栅格和矢量数据格式提供了统一且高性能的接口。许多开源和商业 GIS 程序，包括 GRASS、ArcGIS 和 QGIS，都在其图形用户界面背后使用 GDAL 来完成摄入和输出适当格式地理数据的繁重工作。大多数用于处理空间数据的 Python 包，包括本书中使用的`geopandas`和`rasterio`，也依赖 GDAL 来导入和导出空间数据文件。

GDAL 提供了对 200 多种矢量和栅格数据格式的访问。表 7.1 列出了一些常用空间文件格式的基本信息。

表 7.1： 常用空间数据文件格式

| 名称 | 扩展名 | 信息 | 类型 | 模型 |
| --- | --- | --- | --- | --- |
| ESRI Shapefile | .shp（主文件） | 流行格式，至少由三个文件组成。不支持：文件 > 2GB；混合类型；名称 > 10 个字符；列数 > 255。 | 矢量 | 部分开源 |
| GeoJSON | .geojson | 扩展了 JSON 交换格式，包含简单要素表示的一个子集；主要用于存储经纬度坐标；由 TopoJSON 格式扩展。 | 矢量 | 开源 |
| KML | .kml | 基于 XML 的空间可视化格式，为与 Google Earth 配合使用而开发。压缩的 KML 文件构成 KMZ 格式。 | 矢量 | 开源 |
| GPX | .gpx | 为交换 GPS 数据而创建的 XML 模式。 | 矢量 | 开源 |
| FlatGeobuf | .fgb | 单文件格式，允许快速读写矢量数据。具有流处理能力。 | 矢量 | 开源 |
| GeoTIFF | .tif/.tiff | 流行的栅格格式。包含额外空间元数据的 TIFF 文件。 | 栅格 | 开源 |
| Arc ASCII | .asc | 文本格式，前六行表示栅格头信息，随后是按行和列排列的栅格单元值。 | 栅格 | 开源 |
| SQLite/SpatiaLite | .sqlite | 独立的关系数据库，SpatiaLite 是 SQLite 的空间扩展。 | 矢量和栅格 | 开源 |
| ESRI FileGDB | .gdb | 由 ArcGIS 创建的空间和非空间对象。允许多个要素类；拓扑。GDAL 支持有限。 | 矢量和栅格 | 专有 |
| GeoPackage | .gpkg | 基于 SQLite 的轻量级数据库容器，允许轻松且与平台无关地交换地理数据。 | 矢量和（非常有限的）栅格 | 开源 |

确保文件格式标准化和开源的一个重要发展是 1994 年开放地理空间联盟（OGC）的成立。除了定义简单要素数据模型（参见第 1.2.4 节）外，OGC 还协调开放标准的开发，例如用于 KML 和 GeoPackage 等文件格式的标准。OGC 认可的这类开放文件格式相比专有格式有几个优势：标准是公开发布的，确保了透明度，并为用户进一步开发和调整文件格式以满足其特定需求提供了可能性。

ESRI Shapefile 是最流行的矢量数据交换格式；然而，它不是一个完全开放的格式（尽管其规范是开放的）。它开发于 1990 年代初，从现代角度来看，存在许多局限性。首先，它是一个多文件格式，至少由三个文件组成。它还只支持 255 列，列名限制为十个字符，文件大小限制为 2 GB。此外，ESRI Shapefile 不支持所有可能的几何类型，例如，它无法区分多边形和多多边形。尽管存在这些局限性，长期以来一直缺乏可行的替代方案。2014 年，GeoPackage 出现，似乎是一个非常合适的 ESRI Shapefile 替代候选者。GeoPackage 是一种用于交换地理空间信息的格式，也是 OGC 标准。该标准描述了如何在微小的 SQLite 容器中存储地理空间信息的规则。因此，GeoPackage 是一个轻量级的空间数据库容器，允许存储矢量和栅格数据，但也存储非空间数据和扩展。除了 GeoPackage，还有其他值得一看的地理空间数据交换格式（表 7.1）。

GeoTIFF 格式似乎是最突出的栅格数据格式。它允许将空间信息（如 CRS 定义和变换矩阵，参见第 1.3.1 节）嵌入到 TIFF 文件中。与 ESRI Shapefile 类似，该格式最初开发于 1990 年代，但作为开放格式。此外，GeoTIFF 仍在不断扩展和改进。GeoTIFF 格式最近最重要的新增内容之一是其称为 COG（云优化 GeoTIFF）的变体。保存为 COG 的栅格对象可以托管在 HTTP 服务器上，因此其他人可以只读取文件的一部分，而无需下载整个文件（第 7.5.2 节）。

还有大量其他空间数据格式，由于本书篇幅限制，我们未在表 7.1 中详细解释或提及。如果您需要使用其他格式，我们鼓励您阅读 GDAL 关于矢量和栅格驱动程序的文档。此外，一些空间数据格式可以存储除矢量或栅格之外的其他数据模型（类型）。两个例子是用于存储激光雷达点云的 LAS 和 LAZ 格式，以及用于存储多维数组的 NetCDF 和 HDF。

最后，空间数据也经常使用表格（非空间）文本格式存储，包括 CSV 文件或 Excel 电子表格。这对于与难以处理空间数据格式的人或软件共享空间（点）数据集可能很方便。如有必要，可以将表格转换为点图层（参见第 1.2.6 节和第 3.2.3 节中的示例）。

## 7.5 数据输入（I）

执行诸如`gpd.read_file`（我们用于加载矢量数据的主要函数）或`rasterio.open+.read`（用于加载栅格数据的主要函数组）之类的命令，会静默地触发一系列从文件读取数据的事件。此外，还有许多 Python 包包含各种各样的地理数据或提供对不同数据源的简单访问。所有这些都将数据加载到 Python 环境中，或者更准确地说，将对象分配到您的工作区，存储在 RAM 中，并在 Python 会话中可访问。后者是最直接的方法，适用于 RAM 不是限制因素的情况。对于大型矢量图层和栅格，可能需要部分读取。对于矢量图层，我们将演示如何读取矢量子集，按属性或位置进行过滤（第 7.5.1 节）。对于栅格，我们已经在本书前面展示了用户如何选择读取哪些特定波段（第 1.3.1 节），或读取重采样到较低分辨率的数据（第 4.3.2 节）。在本节中，我们还将展示如何从栅格文件中读取特定的矩形范围（“窗口”）（第 7.5.2 节）。

### 7.5.1 矢量数据

空间矢量数据有多种文件格式。最常见的表示形式，如.shp、.geojson 和.gpkg 文件，可以使用`geopandas`函数`gpd.read_file`和方法`.to_file`（在第 7.6 节中介绍）分别进行导入和导出。



**geopandas** 使用 GDAL 来读写数据，自 geopandas 1.0.0 版本起通过 **pyogrio** 实现（此前通过 **fiona**）。导入 **pyogrio** 后，可以使用 `pyogrio.list_drivers` 列出 GDAL 可用的驱动程序，包括它们是否支持读取（`'r'`）、追加（`'a'`）或写入（`'w'`）数据，或三者皆可。

```
pyogrio.list_drivers()
```

```
{'PCIDSK': 'rw',
'PDS4': 'rw',
...
'AVCE00': 'r',
'HTTP': 'r'}
```

**geopandas** 的通用数据导入函数 `gpd.read_file` 的第一个参数是 `filename`，它通常是一个字符串，但也可以是一个文件连接。字符串的内容可能因不同的驱动程序而异。在大多数情况下，例如 ESRI Shapefile（`.shp`）或 GeoPackage 格式（`.gpkg`），`filename` 参数将是实际文件的路径或 URL，例如 `geodata.gpkg`。驱动程序会根据文件扩展名自动选择，如下所示的 `.gpkg` 文件示例。

```
world = gpd.read_file('data/world.gpkg')
```

对于某些驱动程序，例如文件地理数据库（`OpenFileGDB`），`filename` 可以提供为文件夹名称。另一方面，GeoJSON 是一种纯文本格式，可以从 `.geojson` 文件读取，也可以从字符串读取。

```
gpd.read_file('{"type":"Point","coordinates":[34.838848,31.296301]}')
```

|  | geometry |
| --- | --- |
| 0 | POINT (34.83885 31.2963) |

一些矢量格式，如 GeoPackage，可以存储多个数据图层。默认情况下，`gpd.read_file` 读取 `filename` 中指定文件的第一个图层。但是，使用 `layer` 参数可以指定任何其他图层。要列出可用的图层，我们可以使用函数 `gpd.list_layers`（或 `pyogrio.list_layers`）。

`gpd.read_file` 函数还允许通过两种可能的机制将文件的部分内容读入内存。第一种与 `where` 参数相关，该参数允许使用 SQL WHERE 表达式指定要读取数据的哪一部分。下面的示例仅从 `world.gpkg` 文件中提取坦桑尼亚的数据（图 7.5 (a)）。这是通过指定我们想要获取 `name_long` 等于 `'Tanzania'` 的所有行来完成的。

```
tanzania = gpd.read_file('data/world.gpkg', where='name_long="Tanzania"')
tanzania
```

|  | iso_a2 | name_long | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | TZ | Tanzania | … | 2402.099404 | MULTIPOLYGON (((33.90371 -0.95,… |

![在 A 部分，使用 where 查询标记，匹配坦桑尼亚，地图显示了坦桑尼亚的轮廓，国家名称标注在中心。x 轴范围从 30 到 40，y 轴范围从 -12 到 -2。在 B 部分，使用 mask 标记，显示了一个红色的几何图形，地图显示了坦桑尼亚及其周边国家，包括乌干达、肯尼亚、赞比亚、莫桑比克等。x 轴范围从 15 到 40，y 轴范围从 -25 到 -5。一条亮色轮廓线突出了坦桑尼亚的边界。](img/fig7_5.jpg)

图 7.5： 读取矢量图层文件 `world.gpkg` 的子集

如果您不知道可用列的名称，一个好方法是使用 `pyogrio.read_info` 读取图层元数据。生成的对象包含列名（`fields`）和数据类型（`dtypes`）等属性：

```
info = pyogrio.read_info('data/world.gpkg')
info['fields']
```

```
array(['iso_a2', 'name_long', 'continent', 'region_un', 'subregion',
      'type', 'area_km2', 'pop', 'lifeExp', 'gdpPercap'], dtype=object)
```

```
info['dtypes']
```

```
array(['object', 'object', 'object', 'object', 'object', 'object',
      'float64', 'float64', 'float64', 'float64'], dtype=object)
```

第二种机制使用 `mask` 参数，根据与现有几何图形的相交情况来过滤数据。该参数需要一个几何图形（`GeoDataFrame`、`GeoSeries` 或 `shapely` 几何图形），表示我们想要提取数据的区域。让我们用一个小例子来尝试一下——我们想要从文件中读取与坦桑尼亚边界 50,000 *米* 缓冲区相交的多边形。为此，我们需要将几何图形转换为投影坐标系（如 `EPSG:32736`），通过创建缓冲区来准备我们的“过滤器”（第 4.2.3 节），然后转换回原始坐标系以用作掩膜（图 7.5 (a)）。

```
tanzania_buf = tanzania.to_crs(32736).buffer(50000).to_crs(4326)
```

现在，我们可以将“过滤器”几何图形 `tanzania_buf` 传递给 `gpd.read_file` 的 `mask` 参数。

```
tanzania_neigh = gpd.read_file('data/world.gpkg', mask=tanzania_buf)
```

我们的结果如 图 7.5 (b) 所示，包含坦桑尼亚以及与其 50,000 *米* 缓冲区相交的每个国家。请注意，最后两个表达式用于在每个国家的质心位置添加带有 `name_long` 的文本标签。

```
# 使用 'where'
fig, ax = plt.subplots()
tanzania.plot(ax=ax, color='lightgrey', edgecolor='grey')
tanzania.apply(
    lambda x: ax.annotate(text=x['name_long'],
    xy=x.geometry.centroid.coords[0], ha='center'), axis=1
);
# 使用 'mask'
fig, ax = plt.subplots()
tanzania_neigh.plot(ax=ax, color='lightgrey', edgecolor='grey')
tanzania_buf.plot(ax=ax, color='none', edgecolor='red')
tanzania_neigh.apply(
    lambda x: ax.annotate(text=x['name_long'],
    xy=x.geometry.centroid.coords[0], ha='center'), axis=1
);
```

另一个不同的函数 `gpd.read_postgis` 可用于从 PostGIS 数据库读取矢量图层。

我们经常需要读取包含 x 和 y 坐标列的 CSV 文件（或其他表格格式），并将它们转换为具有点几何图形的 `GeoDataFrame`。为此，我们可以使用 **pandas** 导入文件（例如，使用 `pd.read_csv` 或 `pd.read_excel`），然后使用 `gpd.points_from_xy` 函数从 `DataFrame` 转换为 `GeoDataFrame`，如本书前面所示（参见 第 1.2.6 节 和 第 3.2.3 节）。例如，表 `cycle_hire_xy.csv`，其中坐标存储在 `EPSG:4326` 的 `X` 和 `Y` 列中，可以导入、转换为 `GeoDataFrame` 并绘制，如下所示（图 7.6）。

```
cycle_hire = pd.read_csv('data/cycle_hire_xy.csv')
geom = gpd.points_from_xy(cycle_hire['X'], cycle_hire['Y'], crs=4326)
geom = gpd.GeoSeries(geom)
cycle_hire_xy = gpd.GeoDataFrame(data=cycle_hire, geometry=geom)
cycle_hire_xy.plot();
```

![一个散点图，x 轴范围从 -0.20 到 0.00，y 轴范围从 51.46 到 51.54，代表地理坐标。图中散布着许多点，呈集群状分布，代表自行车租赁站的位置或来自 CSV 表的数据点。](img/fig7_6.jpg)

图 7.6： `cycle_hire_xy.csv` 表转换为点图层

除了描述“XY”坐标的列之外，单个列也可以包含几何信息，不一定是点，也可能是任何其他几何类型。已知文本（WKT）、已知二进制（WKB）和 GeoJSON 是用于在此类列中编码几何图形的格式示例。例如，`world_wkt.csv` 文件有一个名为 `'WKT'` 的列，表示世界各国的多边形（WKT 格式）。当将 CSV 文件导入 `DataFrame` 时，`'WKT'` 列就像任何其他字符串列一样被解释。

```
world_wkt = pd.read_csv('data/world_wkt.csv')
world_wkt
```

|  | WKT | iso_a2 | … | lifeExp | gdpPercap |
| --- | --- | --- | --- | --- | --- |
| 0 | MULTIPOLYGON (((180.0 -16.06713… | FJ | … | 69.960000 | 8222.253784 |
| 1 | MULTIPOLYGON (((33.903711197104… | TZ | … | 64.163000 | 2402.099404 |
| 2 | MULTIPOLYGON (((-8.665589565454… | EH | … | NaN | NaN |
| … | … | … | … | … | … |
| 174 | MULTIPOLYGON (((20.590246546680… | XK | … | 71.097561 | 8698.291559 |
| 175 | MULTIPOLYGON (((-61.68 10.76,-6… | TT | … | 70.426000 | 31181.821196 |




| 176 | MULTIPOLYGON (((30.833852421715… | SS | … | 55.817000 | 1935.879400 |

要将其转换为 GeoDataFrame，我们可以对 WKT 字符串应用 `gpd.GeoSeries.from_wkt` 函数（该函数类似于 `shapely` 的 `shapely.from_wkt`，参见 第 1.2.5 节），从而将 WKT 字符串序列转换为包含几何对象的 GeoSeries。

```
world_wkt['geometry'] = gpd.GeoSeries.from_wkt(world_wkt['WKT'])
world_wkt = gpd.GeoDataFrame(world_wkt)
world_wkt
```

|  | WKT | iso_a2 | … | gdpPercap | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | MULTIPOLYGON (((180.0 -16.06713… | FJ | … | 8222.253784 | MULTIPOLYGON (((180 -16.06713, … |
| 1 | MULTIPOLYGON (((33.903711197104… | TZ | … | 2402.099404 | MULTIPOLYGON (((33.90371 -0.95,… |
| 2 | MULTIPOLYGON (((-8.665589565454… | EH | … | NaN | MULTIPOLYGON (((-8.66559 27.656… |
| … | … | … | … | … | … |
| 174 | MULTIPOLYGON (((20.590246546680… | XK | … | 8698.291559 | MULTIPOLYGON (((20.59025 41.855… |
| 175 | MULTIPOLYGON (((-61.68 10.76,-6… | TT | … | 31181.821196 | MULTIPOLYGON (((-61.68 10.76, -… |
| 176 | MULTIPOLYGON (((30.833852421715… | SS | … | 1935.879400 | MULTIPOLYGON (((30.83385 3.5091… |

生成的图层如 图 7.7 所示。

```
world_wkt.plot();
```

![一张世界地图，x 轴范围从负 150 到 150，y 轴范围从负 50 到 50，代表全球经度和纬度。大陆和国家被填充颜色，形成一个完整的世界地图，每个陆地内部都勾勒出国界线。](img/fig7_7.jpg)

图 7.7： `world_wkt.csv` 表转换为多边形图层

作为最后一个示例，我们将展示 `geopandas` 如何读取 KML 文件。KML 文件以 XML 格式存储地理信息——这是一种用于创建网页和以与应用程序无关的方式传输数据的数据格式（Nolan and Lang 2014）。这里，我们从网络访问一个 KML 文件。

示例 KML 文件 `KML_Samples.kml` 包含多个图层。

```
u = 'https://developers.google.com/kml/documentation/KML_Samples.kml'
gpd.list_layers(u)
```

|  | name | geometry_type |
| --- | --- | --- |
| 0 | Placemarks | Point Z |
| 1 | Highlighted Icon | Point Z |
| 2 | Paths | LineString Z |
| 3 | Google Campus | Polygon Z |
| 4 | Extruded Polygon | Polygon Z |
| 5 | Absolute and Relative | Polygon Z |

我们可以选择，例如，第一个图层 'Placemarks' 并使用 `gpd.read_file` 读取它，同时添加一个 `layer` 参数。

```
placemarks = gpd.read_file(u, layer='Placemarks')
placemarks
```

|  | Name | Description | geometry |
| --- | --- | --- | --- |
| 0 | Simple placemark | Attached to the ground. Intelli… | POINT Z (-122.0822 37.42229 0) |
| 1 | Floating placemark | Floats a defined distance above… | POINT Z (-122.08408 37.422 50) |
| 2 | Extruded placemark | Tethered to the ground by a cus… | POINT Z (-122.08577 37.42157 50) |

### 7.5.2 栅格数据

与矢量数据类似，栅格数据也有多种文件格式，其中一些支持多图层文件。`rasterio.open` 用于创建与栅格文件的连接，随后可用于读取元数据和/或值，如前所述（第 1.3.1 节）。

```
src = rasterio.open('data/srtm.tif')
src
```

```
<open DatasetReader name='data/srtm.tif' mode='r'>
```

所有前面的示例，如上所示，都是从存储在硬盘上的文件中读取空间信息。然而，GDAL 也允许直接从在线资源读取数据，例如 HTTP/HTTPS/FTP 网络资源。让我们尝试连接到 2000-2012 年期间分辨率为 500 *m* 的全球月度降雪概率数据（Hengl 2021）。12 月的降雪概率存储为 Cloud Optimized GeoTIFF (COG) 文件（参见 第 7.4 节），可以通过其 HTTPS URI 访问。

```
url = 'https://zenodo.org/record/5774954/files/'
url += 'clm_snow.prob_esacci.dec_p.90_500m_s0..0cm_2000..2012_v2.0.tif'
src = rasterio.open(url)
src
```

```
<open DatasetReader name='https://zenodo.org/record/5774954/
files/clm_snow.prob_esacci.dec_p.90_500m_s0..0cm_2000..2012_
v2.0.tif' mode='r'>
```

在上面的示例中，`rasterio.open` 创建了与文件的连接，但没有获取任何值，就像我们对本地 `srtm.tif` 文件所做的那样。可以使用文件连接的 `.read` 方法将值读入 `ndarray`（第 1.3.1 节）。使用 `.read` 的参数允许我们只读取数据的一小部分，而无需下载整个文件。当在资源受限的计算环境（如笔记本电脑）中处理托管在网上的大型数据集时，这非常有用。

例如，我们可以读取栅格的指定矩形范围。使用 `rasterio`，这可以通过所谓的*窗口读取*功能来完成。请注意，通过窗口读取，我们只将栅格范围的一个子集导入到覆盖任何部分范围的 `ndarray` 中。因此，窗口读取是内存（以及在这种情况下，带宽）高效的，因为它避免了将整个栅格读入内存。它也可以被视为*裁剪*的一种替代途径（第 5.2 节）。

要读取栅格*窗口*，让我们首先定义边界框坐标。例如，这里我们使用一个与雷克雅未克重合的 10 × 10 度范围。

```
xmin=-30
xmax=-20
ymin=60
ymax=70
```

使用范围坐标以及栅格变换矩阵，我们使用 `rasterio.windows.from_bounds` 函数创建一个窗口对象。该函数基本上将范围从坐标“转换”为行/列范围。

```
w = rasterio.windows.from_bounds(
    left=xmin,
    bottom=ymin,
    right=xmax,
    top=ymax,
    transform=src.transform
)
w
```

```
Window(col_off=35999.99999999998, row_off=4168.799999999996,
width=2399.9999999999927, height=2400.0)
```

现在我们可以通过将指定的窗口 `w` 传递给 `.read` 方法来读取部分数组。

```
r = src.read(1, window=w)
r
```

```
array([[100,   100, 100, ..., 255, 255, 255],
       [100,   100, 100, ..., 255, 255, 255],
       [100,   100, 100, ..., 255, 255, 255],
       ...,
       [255,   255, 255, ..., 255, 255, 255],
       [255,   255, 255, ..., 255, 255, 255],
       [255,   255, 255, ..., 255, 255, 255]], dtype=uint8)
```

请注意，窗口的变换矩阵与原始栅格的变换矩阵不同（除非它恰好从左上角开始）！因此，我们必须使用修改后的原点（`xmin`,`ymax`）重新创建变换矩阵，但保持相同的分辨率，如下所示。

```
w_transform = rasterio.transform.from_origin(
    west=xmin,
    north=ymax,
    xsize=src.transform[0],
    ysize=abs(src.transform[4])
)
w_transform
```

```
Affine(0.00416666666666667, 0.0, -30.0,
       0.0, -0.00416666666666667, 70.0)
```

数组 `r` 以及更新后的变换矩阵 `w_transform` 构成了部分窗口，我们可以像处理任何其他栅格一样继续处理它，如前面章节所示。图 7.8 显示了结果以及雷克雅未克的位置。

```
fig, ax = plt.subplots()
rasterio.plot.show(r, transform=w_transform, ax=ax)
gpd.GeoSeries(shapely.Point(-21.94, 64.15)).plot(ax=ax, color='red');
```

![一张彩色编码地图，x 轴范围从负 30 到负 20，y 轴范围从 60 到 70。陆地以深色显示，而周围区域则使用亮色填充，代表不同的数据值。一个点标记了陆地南部的一个特定位置，可能代表数据集中的一个兴趣点或特征。](img/fig7_8.jpg)

图 7.8： 从远程 Cloud Optimized GeoTIFF (COG) 文件源读取的栅格窗口




另一种选择是使用`.sample`方法，直接从文件连接中提取特定点的栅格值（参见第 3.3.1 节）。例如，我们可以通过指定坐标并应用`.sample`来获取雷克雅未克十二月的降雪概率（70%）。

```
coords = (-21.94, 64.15)
values = src.sample([coords])
list(values)
```

```
[array([70], dtype=uint8)]
```

上述示例高效地提取并下载了单个值，而非整个 GeoTIFF 文件，从而节省了宝贵的资源。

请注意，URI 也可以标识*矢量*数据集，使您能够使用`geopandas`从在线存储导入数据集，包括托管在网络上的 ZIP 压缩包中的数据集。

```
gpd.read_file("zip+https://github.com/Toblerity/Fiona/files/11151652/coutwildrnp.zip")
```

| | PERIMETER | FEATURE2 | … | STATE | geometry |
| --- | --- | --- | --- | --- | --- |
| 0 | 1.221070 | None | … | UT | POLYGON ((-111.73528 41.99509, … |
| 1 | 0.755827 | None | … | UT | POLYGON ((-112.00385 41.5527, -… |
| 2 | 1.708510 | None | … | CO | POLYGON ((-106.79289 40.98353, … |
| … | … | … | … | … | … |
| 64 | 0.263251 | None | … | CO | POLYGON ((-108.35329 37.26869, … |
| 65 | 0.119581 | None | … | CO | POLYGON ((-108.44212 37.29754, … |
| 66 | 0.120627 | None | … | CO | POLYGON ((-108.5527 37.28285, -… |

## 7.6 数据输出 (O)

写入地理数据允许您从一种格式转换到另一种格式，并将新创建的对象保存为永久存储。根据数据类型（矢量或栅格）、对象类（例如`GeoDataFrame`）以及存储信息的类型和数量（例如对象大小、值范围），了解如何以最有效的方式存储空间文件非常重要。接下来的两个小节将演示如何操作。

### 7.6.1 矢量数据

`gpd.read_file`的对应方法是`GeoDataFrame`所具有的`.to_file`方法。它允许您将`GeoDataFrame`对象写入多种地理矢量文件格式，包括最常见的格式，如`.geojson`、`.shp`和`.gpkg`。`.to_file`会根据文件名自动决定使用哪种驱动程序。写入过程的速度也取决于驱动程序。

例如，要将世界图层导出为 GeoPackage 文件，我们可以使用`.to_file`并指定输出文件名。

```
world.to_file('output/world.gpkg')
```

请注意，如果您尝试再次写入同一数据源，该函数将覆盖文件。

```
world.to_file('output/world.gpkg')
```

我们可以通过使用`mode='a'`（“追加”模式，与默认的`mode='w'`“写入”模式相对）来向文件添加新行，而不是覆盖文件。追加操作受到多种空间格式的支持，包括 GeoPackage。

```
world.to_file('output/w_many_features.gpkg')
world.to_file('output/w_many_features.gpkg', mode='a')
```

现在，`w_many_features.gpkg`包含一个名为`world`的多边形图层，其中每个国家都有两个“副本”（即 177×2=354 个要素，而世界图层有 177 个要素）。

```
gpd.read_file('output/w_many_features.gpkg').shape
```

```
(354, 11)
```

或者，您可以在同一文件中创建另一个独立的图层，这受到某些格式的支持，包括 GeoPackage。

```
world.to_file('output/w_many_layers.gpkg')
world.to_file('output/w_many_layers.gpkg', layer='world2')
```

在这种情况下，`w_many_layers.gpkg`有两个“图层”：`w_many_layers`（当未指定图层时，与文件名相同）和`world2`。顺便说一句，这两个图层的内容是相同的，但并非必须如此。可以使用`gpd.read_file`的`layer`参数分别导入此类文件中的每个图层。

```
layer1 = gpd.read_file('output/w_many_layers.gpkg', layer='w_many_layers')
layer2 = gpd.read_file('output/w_many_layers.gpkg', layer='world2')
```

### 7.6.2 栅格数据

要使用`rasterio`写入栅格文件，我们需要在写入（'w'）模式下将栅格文件路径传递给`rasterio.open`。这意味着创建一个新的空文件（或覆盖现有文件）。接下来，我们需要使用文件连接的`.write`方法将栅格值写入文件。最后，我们应该使用`.close`方法关闭文件连接。

与读取模式（'r'，默认）相反，写入模式下的`rasterio.open`函数除了文件路径和模式外，还需要相当多的信息：

*   `driver`——文件格式。通常建议使用'GTiff'表示 GeoTIFF，但也支持其他格式（参见表 7.1）
*   `height`——行数
*   `width`——列数
*   `count`——波段数
*   `nodata`——表示“无数据”的值（如果有的话）
*   `dtype`——栅格数据类型，驱动程序支持的`numpy`类型之一（例如`np.int64`）（参见表 7.2）
*   `crs`——坐标参考系统，例如使用 EPSG 代码（如 4326）
*   `transform`——变换矩阵
*   `compress`——要应用的压缩方法，例如'lzw'。这是可选的，对于大型栅格最有用。请注意，在撰写本文时，此功能在写入多波段栅格时效果不佳¹⁸

表 7.2： 栅格常用的`numpy`数据类型及其是否被 GeoTIFF（'GTiff'）文件格式支持

| 数据类型 | 描述 | GeoTIFF |
| --- | --- | --- |
| int8 | 单字节整数（-128 到 127） | |
| int16 | 16 位整数（-32768 到 32767） | + |
| int32 | 32 位整数（-2147483648 到 2147483647） | + |
| int64 | 64 位整数（-9223372036854775808 到 9223372036854775807） | |
| uint8 | 8 位无符号整数（0 到 255） | + |
| uint16 | 16 位无符号整数（0 到 65535） | + |
| uint32 | 32 位无符号整数（0 到 4294967295） | + |
| uint64 | 64 位无符号整数（0 到 18446744073709551615） | |
| float16 | 半精度（16 位）浮点数（-65504 到 65504） | |
| float32 | 单精度（32 位）浮点数（1e-38 到 1e38） | + |
| float64 | 双精度（64 位）浮点数（1e-308 到 1e308） | + |

一旦具有正确元数据的文件连接准备就绪，我们就可以使用文件连接的`.write`方法进行实际写入。如果有多个波段，我们可以多次执行`.write`方法，如`.write(a,n)`，其中`a`是表示单个波段的二维数组，`n`是波段索引（从 1 开始，见下文）。或者，我们可以一次性写入所有波段，如`.write(a)`，其中`a`是三维数组。完成后，我们使用`.close`方法关闭文件连接。一些函数，例如用于重采样和重投影的`rasterio.warp.reproject`（第 4.3.3 节和第 6.8 节），直接接受'w'模式下的文件连接，从而为我们处理（重采样或重投影栅格的）写入。

大多数属性要么根据我们的目标直接选择（例如`driver`、`crs`、`compress`、`nodata`），要么直接从栅格值数组本身派生（例如`height`、`width`、`count`、`dtype`）。最复杂的属性是`transform`，它指定了栅格的原点和分辨率。变换通常要么从现有栅格（作为“模板”）获取，要么根据手动指定的原点和分辨率值从头创建（例如使用`rasterio.transform.from_origin`），要么自动计算（例如使用`rasterio.warp.calculate_default_transform`），如前面章节所示。

在本书前面，我们已经演示了五种常见的写入栅格的场景，涵盖了上述考虑因素：

*   从头创建（第 1.3.2 节）——我们通过将`elev`和`grain`数组与任意空间范围关联，从头创建并写入了两个栅格。自定义的任意变换矩阵是使用`rasterio.transform.from_origin`创建的。




## 聚合（第 4.3.2 节）
我们通过从现有栅格文件重采样来编写聚合栅格，然后使用`.transform.scale`更新变换矩阵。

## 重采样（第 4.3.3 节）
我们将栅格重采样到自定义网格中，使用`rasterio.transform.from_origin`手动创建变换矩阵，然后使用`rasterio.warp.reproject`进行重采样并写入输出。

## 掩膜和裁剪（第 5.2 节）
我们从栅格中编写掩膜和/或裁剪后的数组，可能更新变换矩阵和尺寸（在裁剪时）。

## 重投影（第 6.8 节）
我们将栅格重投影到另一个坐标参考系统（CRS），通过使用`rasterio.warp.calculate_default_transform`自动计算最优变换，然后使用`rasterio.warp.reproject`进行重采样并写入输出。

总结来说，栅格编写场景在两个方面有所不同：

1.  输出栅格变换矩阵的获取方式：
    *   从现有栅格导入（见下文）
    *   使用`rasterio.transform.from_origin`从头创建（第 1.3.2 节）
    *   使用`rasterio.warp.calculate_default_transform`自动计算（第 6.8 节）

2.  栅格的写入方式：
    *   使用`.write`方法，给定一个现有数组（第 1.3.2 节, 第 4.3.2 节）
    *   使用`rasterio.warp.reproject`计算并写入重采样或重投影后的数组（第 4.3.3 节, 第 6.8 节）

下面是一个从头开始编写名为`r.tif`的栅格文件的最小示例，以回顾主要概念。首先，我们创建一个 2×2 的小数组。

```
r = np.array([1,2,3,4]).reshape(2,2).astype(np.int8)
r
```

```
array([[1, 2],
       [3, 4]], dtype=int8)
```

接下来，我们定义一个变换矩阵，指定原点和分辨率。

```
new_transform = rasterio.transform.from_origin(
    west=-0.5,
    north=51.5,
    xsize=2,
    ysize=2
)
new_transform
```

```
Affine(2.0, 0.0, -0.5,
       0.0, -2.0, 51.5)
```

然后，我们建立到`r.tif`的写模式文件连接，该文件将被创建或覆盖。

```
dst = rasterio.open(
    'output/r.tif', 'w',
    driver = 'GTiff',
    height = r.shape[0],
    width = r.shape[1],
    count = 1,
    dtype = r.dtype,
    crs = 4326,
    transform = new_transform
)
dst
```

```
<open DatasetWriter name='output/r.tif' mode='w'>
```

接下来，我们使用`.write`方法将值数组写入文件连接。请记住，这里的`r`是一个表示单波段的二维数组，`1`是数组写入文件的波段索引。

```
dst.write(r, 1)
```

最后，我们关闭连接。

```
dst.close()
```

这些表达式共同创建了一个新文件`output/r.tif`，这是一个 2×2 的栅格，具有 2 十进制度的分辨率，左上角位于伦敦上空。

为了完整地了解栅格导出，还有三个重要的概念我们尚未涵盖：数组和栅格数据类型、编写多波段栅格以及处理‘无数据’值。

数组（即包**numpy**中定义的`ndarray`对象）用于在从文件读取栅格值时存储它们，使用`.read`（第 1.3.1 节）。数组中的所有值都是相同的类型，而**numpy**包支持多种不同精度（以及相应的内存占用）的数值数据类型。栅格格式，如 GeoTIFF，支持（**numpy**支持的）完全相同的数据类型的子集，这意味着读取栅格文件使用尽可能少的 RAM。对栅格数据最有用的类型及其在 GeoTIFF 中的支持总结在表 7.2 中。

在编写栅格时需要指定栅格数据类型，通常使用与要写入的数组相同的类型（例如，参见上一个示例中的`dtype=r.dtype`部分）。对于现有栅格文件，可以通过元数据的`.dtype`属性（`.meta['dtype']`）查询数据类型。

```
rasterio.open('output/r.tif').meta['dtype']
```

```
'int8'
```

上述表达式显示 GeoTIFF 文件`r.tif`具有数据类型`np.int8`，这是在使用`rasterio.open`创建文件时根据我们写入文件的数组的数据类型（`dtype=r.dtype`）指定的。

```
r.dtype
```

```
dtype('int8')
```

当将栅格文件读回 Python 会话时，会重新创建完全相同的数组。

```
rasterio.open('output/r.tif').read().dtype
```

```
dtype('int8')
```

这些代码部分演示了 GeoTIFF（和其他文件格式）数据类型（它们是通用的，被许多程序和编程语言理解）与相应的`ndarray`数据类型（由**numpy**定义）之间的一致性（表 7.2）。

编写多波段栅格与编写单波段栅格类似，只是我们需要：
*   根据要编写的波段数量，定义一个非`count=1`的波段数
*   多次执行`.write`方法，每个图层一次

为了完整起见，让我们演示编写一个名为`r3.tif`的多波段栅格，它类似于`r.tif`，但具有三个波段，值分别为`r*1`、`r*2`和`r*3`（即数组`r`乘以 1、2 或 3）。由于大部分元数据将相同，这也是一个很好的机会来（重新）演示更新现有元数据对象而不是从头创建。首先，让我们复制`r.tif`中已有的元数据。

```
dst_kwds = rasterio.open('output/r.tif').meta
dst_kwds
```

```
{'driver': 'GTiff',
 'dtype': 'int8',
 'nodata': None,
 'width': 2,
 'height': 2,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(2.0, 0.0, -0.5,
        0.0, -2.0, 51.5)}
```

其次，我们使用`.update`方法更新`count`条目，将 1（单波段）替换为 3（三波段）。

```
dst_kwds.update(count=3)
dst_kwds
```

```
{'driver': 'GTiff',
 'dtype': 'int8',
 'nodata': None,
 'width': 2,
 'height': 2,
 'count': 3,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(2.0, 0.0, -0.5,
        0.0, -2.0, 51.5)}
```

最后，我们可以使用更新后的元数据创建文件连接，写入三个波段的值，并关闭连接（注意，我们在这里切换到了 Python 函数调用的‘关键字参数’语法；参见第 4.3.2 节中的注释）。

```
dst = rasterio.open('output/r3.tif', 'w', **dst_kwds)
dst.write(r*1, 1)
dst.write(r*2, 2)
dst.write(r*3, 3)
dst.close()
```

结果，创建了一个名为`r3.tif`的三波段栅格。

栅格通常包含‘无数据’值，代表缺失数据，例如，由于云层或拍摄范围外的像素导致的不可靠测量。在**numpy** `ndarray`对象中，‘无数据’值可以由特殊的`np.nan`值表示。然而，由于计算机内存限制，只有`float`类型的数组可以包含`np.nan`，而`int`类型的数组则不能。对于包含‘无数据’的`int`栅格，我们通常用有效范围之外的特定值（例如，-9999）来标记缺失数据。缺失数据‘标志’定义存储在文件中（通过文件连接的`nodata`属性设置，见上文）。当将带有‘无数据’的`int`栅格读回 Python 时，我们需要意识到这个标志（如果有的话）。让我们通过示例来演示。

我们将从更简单的情况开始，即`float`类型的栅格。由于`float`数组可以包含‘原生’值`np.nan`，表示‘无数据’是直接的。例如，假设我们有一个大小为 2×2 的`float`数组，包含一个`np.nan`值。

```
r = np.array([1.1,2.1,np.nan,4.1]).reshape(2,2)
r
```

```
array([[1.1, 2.1],
       [nan, 4.1]])
```




```
`r.dtype`

`dtype('float64')`

当将这种类型的数组写入栅格文件时，我们不需要指定任何特定的 nodata ‘标记’值。

```python
dst = rasterio.open(
    'output/r_nodata_float.tif', 'w',
    driver = 'GTiff',
    height = r.shape[0],
    width = r.shape[1],
    count = 1,
    dtype = r.dtype,
    crs = 4326,
    transform = new_transform
)
dst.write(r, 1)
dst.close()
```

这等同于 `nodata=None`。

```python
rasterio.open('output/r_nodata_float.tif').meta
```

```python
{'driver': 'GTiff',
 'dtype': 'float64',
 'nodata': None,
 'width': 2,
 'height': 2,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(2.0, 0.0, -0.5,
        0.0, -2.0, 51.5)}
```

从栅格读回 Python 会话会重现完全相同的数组，包括 `np.nan`。

```python
rasterio.open('output/r_nodata_float.tif').read()
```

```python
array([[[1.1, 2.1],
        [nan, 4.1]]])
```

现在，反过来，假设我们有一个带有缺失数据的整数数组，其中‘缺失’值必须不可避免地使用特定的整数‘标记’值来标记，例如 -9999（记住，我们无法在整数数组中存储 `np.nan`！）。

```python
r = np.array([1,2,-9999,4]).reshape(2,2).astype(np.int32)
r
```

```python
array([[    1,   2],
       [-9999,   4]], dtype=int32)
```

```python
r.dtype
```

```python
dtype('int32')
```

当将数组写入文件时，我们必须指定 `nodata=-9999` 来跟踪我们的‘无数据’标记。

```python
dst = rasterio.open(
    'output/r_nodata_int.tif', 'w',
    driver = 'GTiff',
    height = r.shape[0],
    width = r.shape[1],
    count = 1,
    dtype = r.dtype,
    nodata = -9999,
    crs = 4326,
    transform = new_transform
)
dst.write(r, 1)
dst.close()
```

检查我们刚刚创建的文件的元数据，确认 `nodata=-9999` 设置已存储在文件 `r_nodata_int.tif` 中。

```python
rasterio.open('output/r_nodata_int.tif').meta
```

```python
{'driver': 'GTiff',
 'dtype': 'int32',
 'nodata': -9999.0,
 'width': 2,
 'height': 2,
 'count': 1,
 'crs': CRS.from_epsg(4326),
 'transform': Affine(2.0, 0.0, -0.5,
        0.0, -2.0, 51.5)}
```

如果你尝试在 GIS 软件（如 QGIS）中打开该文件，你会看到缺失数据被解释（例如，像素显示为空白），这意味着软件知道该标记。然而，由于前面提到的整数数组的限制，将数据读回 Python 会重现一个带有 -9999 的整数数组。

```python
src = rasterio.open('output/r_nodata_int.tif')
r = src.read()
r
```

```python
array([[[    1,   2],
        [-9999,   4]]], dtype=int32)
```

因此，Python 用户必须注意‘无数据’整数栅格，例如，避免从字面上解释值 -9999。例如，如果我们‘忘记’了 nodata 标记，`.mean` 的字面计算将错误地包含值 -9999。

```python
r.mean()
```

```python
np.float64(-2498.0)
```

处理这种情况有两种基本方法：要么将栅格转换为浮点数，要么使用‘无数据’掩码。第一种方法简单，特别适用于内存限制无关紧要的小型栅格，即从整数转换为浮点数，以获得自然 `np.nan` 表示的能力。以下是我们如何用 `r_nodata_int.tif` 实现这一点。我们检测缺失数据标记，将栅格转换为浮点数，然后将 `np.nan` 分配给应该缺失的单元格。

```python
mask = r == src.nodata
r = r.astype(np.float64)
r[mask] = np.nan
r
```

```python
array([[[ 1.,   2.],
        [nan,   4.]]])
```

从那时起，我们以通常的方式处理 `np.nan`，例如使用 `np.nanmean` 计算排除‘无数据’后的平均值。

```python
np.nanmean(r)
```

```python
np.float64(2.3333333333333335)
```

第二种方法是使用 `.read` 方法的 `masked=True` 参数，将值读入所谓的*‘掩码’数组*。掩码数组可以看作是扩展的 `ndarray`，包含两个组件：`.data`（值）和 `.mask`（标记‘无数据’值的相应布尔数组）。

```python
r = src.read(masked=True)
r
```

```python
masked_array(
  data=[[[1, 2],
         [--, 4]]],
  mask=[[[False, False],
         [ True, False]]],
  fill_value=-9999,
  dtype=int32)
```

掩码数组的完整处理超出了本书的范围。然而，基本思想是许多 **numpy** 操作会‘尊重’掩码，因此用户不必跟踪‘无数据’值的标记方式，类似于自然的 `np.nan` 表示，并且与数据类型无关。例如，掩码数组的 `.mean` 忽略值 -9999，因为它被掩码了，只考虑有效值 1、2 和 4。

```python
r.mean()
```

```python
np.float64(2.3333333333333335)
```

转换为浮点数并分配 `np.nan` 是更简单的方法，因为这样我们可以继续使用熟悉的 `ndarray` 数据结构处理所有栅格类型，无论是整数还是浮点数。然而，当我们有充分的理由将栅格数据保留在整数数组中（例如，由于 RAM 限制）并且仍然执行考虑缺失值的操作时，学习如何使用掩码数组可能是有益的。

最后，请记住，令人困惑的是，浮点栅格可能使用特定的‘标记’（例如 -9999.0）来表示‘无数据’，而不是或同时（！）使用原生的 `np.nan` 表示。在这种情况下，为整数显示的相同考虑也适用于浮点栅格。

# 8 使用 Python 制作地图

DOI: [10.1201/9781003379911-8](https://doi.org/10.1201/9781003379911-8)

## 先决条件

本章需要导入以下包：

```python
import matplotlib.pyplot as plt
import geopandas as gpd
import rasterio
import rasterio.plot
import contextily as cx
import folium
```

它还依赖于以下数据文件：

```python
nz = gpd.read_file('data/nz.gpkg')
nz_height = gpd.read_file('data/nz_height.gpkg')
nz_elev = rasterio.open('data/nz_elev.tif')
```

## 8.1 引言

地理研究中一个令人满意且重要的方面是交流结果。地图制作——制图的艺术——是一项古老的技能，涉及交流、直觉和创造力元素。除了有趣和富有创造力之外，制图还有重要的实际应用。精心制作的地图可能是交流你工作成果的最佳方式，但设计不佳的地图可能会留下不好的印象。常见的设计问题包括文本放置、大小和可读性差，以及颜色选择随意，正如《地图杂志》的风格指南所概述的那样。此外，糟糕的地图制作会阻碍结果的交流（Brewer 2015）：

> 看起来业余的地图会削弱你的受众理解重要信息的能力，并削弱专业数据调查的呈现。

几千年来，地图一直被用于各种各样的目的。历史上的例子包括 3000 多年前古巴比伦王朝的建筑和土地所有权地图，以及近 2000 年前托勒密在其杰作《地理学》中的世界地图（Talbert 2014）。

历史上，制图一直是由精英阶层或代表精英阶层进行的活动。随着开源制图软件的出现，这种情况发生了变化，例如 Python、R 和其他语言中的制图包，以及 QGIS 中的‘打印布局器’，它们使任何人都能制作高质量的地图，从而实现‘公民科学’。地图也通常是呈现地理计算研究结果的最佳方式，使其易于理解。因此，地图制作是地理计算的关键部分，它不仅强调描述世界，还强调改变世界。



在 Python 中，矢量图层的基本静态显示通过`.plot`方法或`rasterio.plot.show`函数完成，分别用于矢量图层和栅格数据，正如我们在第 1.2.2 节和第 1.3.1 节中所见。这些方法的其他更高级用法也在后续章节中遇到，用于展示我们获得的各种输出。在本章中，我们将全面总结这两种方法创建静态地图的最常用工作流程（第 8.2 节）。静态地图易于共享和查看（无论是数字形式还是打印形式），但它们只能传达静态图像所能承载的信息量。交互式地图在用户体验和信息量方面提供了更大的灵活性，但通常需要更多的设计工作才能有效共享。因此，在第 8.3 节中，我们将详细阐述用于创建交互式地图的`.explore`方法，该方法也在第 1.2.2 节中简要介绍过。

## 8.2 静态地图

静态地图是地理计算最常见的可视化输出类型。例如，我们在整本书中一直使用`.plot`和`rasterio.plot.show`来分别显示`geopandas`和`rasterio`的地理计算结果。在本节中，我们将系统地回顾并详细说明使用这些函数时可以自定义的各种属性。

静态地图本质上是一个数字图像。存储在文件中时，标准格式包括用于图形栅格和矢量输出的`.png`和`.pdf`。由于其简单性，静态地图可以通过多种方式共享：打印、通过电子邮件发送文件、嵌入文档和网页等。

然而，制作静态地图时有许多美学考虑，并且使用新颖的呈现方式创建静态地图也有多种方法。这是制图学领域的重点，超出了本书的范围。

让我们继续介绍使用 Python 进行静态地图绘制的基础知识。

### 8.2.1 最小示例

矢量图层（`GeoDataFrame`）或几何列（`GeoSeries`）可以使用其`.plot`方法显示（第 1.2.2 节）。使用`.plot`仅采用默认值即可获得矢量图层地图的最小示例（图 8.1）。

```
nz.plot();
```

![显示了一张新西兰地图，x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。陆地被填充，岛屿被勾勒出轮廓。内部边界隐约可见，代表不同的区域。](img/fig8_1.jpg)

图 8.1： 使用`.plot`绘制静态矢量图层的最小示例

`rasterio`栅格文件连接或`numpy` `ndarray`可以使用`rasterio.plot.show`显示（第 1.3.1 节）。图 8.2 展示了静态栅格地图的最小示例。

```
rasterio.plot.show(nz_elev);
```

![显示了一张新西兰地图，x 轴范围从 100 万到 200 万，y 轴范围从 480 万到 600 万。栅格可视化使用颜色渐变，较深的阴影表示较低的海拔，较浅的阴影表示较高的海拔，显示了岛屿上详细的地形特征。](img/fig8_2.jpg)

图 8.2： 使用`rasterio.plot.show`绘制静态栅格图的最小示例

### 8.2.2 样式设置

可以在`.plot`中指定的几何体最有用的视觉属性包括`color`（颜色）、`edgecolor`（边框颜色）和`markersize`（标记大小，用于点）（图 8.3）。

```
nz.plot(color='lightgrey');
nz.plot(color='none', edgecolor='blue');
nz.plot(color='lightgrey', edgecolor='blue');
```

![三个部分展示了具有不同矢量图层样式的新西兰。](img/fig8_3.jpg) <details id="kfig8_3"><summary>图 8.3 的详细描述</summary>

在标记为“浅灰色填充”的 A 部分，国家被填充为纯浅灰色，没有突出显示边框。在标记为“无填充，蓝色边框”的 B 部分，显示了国家的轮廓，没有填充，边框以蓝色突出显示。在标记为“浅灰色填充，蓝色边框”的 C 部分，国家被填充为浅灰色，边框以蓝色勾勒。所有三个部分的 x 轴范围均为 120 万到 200 万，y 轴范围为 480 万到 620 万。</details>

图 8.3： 在静态矢量图层地图中设置`color`和`edgecolor`

下一个示例使用`markersize`来获得更大的点（图 8.4）。它还演示了如何控制整体图形大小，例如本例中的 4 × 4 *英寸*，使用`plt.subplots`初始化绘图，并通过其`figsize`参数指定尺寸。

```
fig, ax = plt.subplots(figsize=(4,4))
nz_height.plot(markersize=100, ax=ax);
```

![标记显示在坐标系中，大小不一，代表静态矢量图层地图中的不同值。x 轴范围从 120 万到 180 万，y 轴范围从 510 万到 560 万。几个标记聚集在左下角附近，而一些较大的标记则分布在地图上，特别是向右上方。每个标记的大小各不相同，展示了不同的标记大小设置。](img/fig8_4.jpg)

图 8.4： 在静态矢量图层地图中设置`markersize`

### 8.2.3 符号化

我们可以使用以下参数在`.plot`中设置符号化：

*   `column`—列名

*   `legend`—是否显示图例

*   `cmap`—颜色映射，也称为颜色比例尺，是从中采样颜色的调色板

例如，图 8.5 显示了根据`'Median_income'`属性（`column`）着色的`nz`多边形，并带有图例。

```
nz.plot(column='Median_income', legend=True);
```

![一张新西兰地图被划分为多个区域，每个区域由不同的颜色表示，对应右侧显示的值比例尺。x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。比例尺上的颜色渐变从较深的阴影过渡到较浅的阴影，值范围从 24,000 到 32,000，表示地图上每个区域关联的数据。](img/fig8_5.jpg)

图 8.5： 使用`.plot`创建的静态地图中的符号化

你在图 8.5 中看到的默认颜色比例尺是`cmap='viridis'`。`cmap`（“颜色映射”）参数可用于指定无数颜色比例尺中的一种。一个安全的首选通常是 ColorBrewer¹颜色比例尺集合，专为制图设计。任何颜色比例尺都可以使用`_r`后缀进行反转。最后，还有其他颜色比例尺可用：详情请参阅`matplotlib` colormaps 文章²。以下代码段演示了除默认值之外的三种颜色比例尺规范（图 8.6）。

```
nz.plot(column='Median_income', legend=True, cmap='Reds');
nz.plot(column='Median_income', legend=True, cmap='Reds_r');
nz.plot(column='Median_income', legend=True, cmap='plasma');
```

![三个部分展示了使用不同颜色比例尺的新西兰静态地图中的符号化。](img/fig8_6.jpg) <details id="kfig8_6"><summary>图 8.6 的详细描述</summary>



在 A 部分，标注为 Color Brewer 的红色色阶，地图使用红色渐变来表示数值，右侧的色标范围从 24,000 到 32,000。在 B 部分，标注为反转的红色色阶，相同的红色渐变被反转，较浅的颜色代表较高的数值。在 C 部分，标注为 mat plot l I b 的等离子色阶，地图使用多色渐变，数值范围保持不变，从 24,000 到 32,000。每个部分的 x 轴范围相同，从 120 万到 200 万，y 轴范围从 480 万到 620 万。

图 8.6： 使用`.plot`创建的矢量图层静态地图中的符号化

也支持分类符号化，例如当列指向一个`str`属性时。对于分类变量，使用定性色阶是合理的，例如 ColorBrewer 的`'Set1'`。例如，以下表达式根据`'Island'`列设置符号化（图 8.7）。

```
nz.plot(column='Island', legend=True, cmap='Set1');
```

![一张新西兰地图使用分类符号化分为两个区域：北岛和南岛。北岛用较亮的颜色填充，南岛用较浅的颜色填充。图例位于顶部。x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。](img/fig8_7.jpg)

图 8.7： 分类变量的符号化

如果图例干扰了内容（如图 8.7 所示），我们可以使用`legend_kwds`参数修改图例位置（图 8.8）。

```
nz.plot(column='Island', legend=True, cmap='Set1', legend_kwds={'loc': 4});
```

![一张新西兰地图分为北岛和南岛两个区域，图例位于右下角。两个区域用两种不同的颜色表示。x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。](img/fig8_8.jpg)

图 8.8： 在`.plot`中设置图例位置

`rasterio.plot.show`函数也基于`matplotlib`（Hunter 2007），因此支持相同类型的`cmap`参数（图 8.9）。

```
rasterio.plot.show(nz_elev, cmap='BrBG');
rasterio.plot.show(nz_elev, cmap='BrBG_r');
rasterio.plot.show(nz_elev, cmap='gist_earth');
```

![三个部分使用不同的色阶显示栅格符号化的新西兰地图。在 A 部分，标注为 Color Brewer 的 B r B G 色阶，地图使用颜色渐变来表示数值。在 B 部分，标注为反转的 B r B G 下划线 r 色阶，使用相同的渐变但颜色反转。在 C 部分，标注为 mat plot l I b 的 gist 下划线 earth 色阶，地图显示不同的颜色渐变。](img/fig8_9.jpg)

图 8.9： 使用`rasterio.plot.show`创建的栅格静态地图中的符号化

遗憾的是，`rasterio.plot.show`没有内置选项来显示图例。可以使用以下变通方法，即转而使用`matplotlib`方法来实现（图 8.10）。基本上，代码转而使用`matplotlib`的`.colorbar`方法来添加图例，使用`plt.imshow`函数绘制`numpy`数组的图像（`rasterio.plot.show`是其封装）。

![一张新西兰地图使用颜色渐变来表示海拔值，范围从 0 到 4,000，如右侧图例所示。x 轴范围从 100 万到 200 万，y 轴范围从 480 万到 600 万。较深的色调表示较低的海拔，而较浅的色调表示较高的海拔，展示了该国的地形特征。](img/fig8_10.jpg)

图 8.10： 在`rasterio.plot.show`中添加图例

```
fig, ax = plt.subplots()
i = plt.imshow(nz_elev.read(1), cmap='BrBG')
rasterio.plot.show(nz_elev, cmap='BrBG', ax=ax);
fig.colorbar(i, ax=ax);
```

### 8.2.4 标签

标签通常用于注释地图和识别特定要素的位置。与`matplotlib`相比，GIS 软件有专门的标签放置算法，例如避免相邻标签之间的重叠。此外，有时会使用图形编辑软件进行标签放置的微调。尽管如此，在 Python 环境中添加的简单标签可以作为一个良好的起点，既可用于交互式探索，也可用于分享分析结果。

为了演示，假设我们有一个包含新西兰南岛区域的图层`nz1`。

```
nz1 = nz[nz['Island'] == 'South']
```

要在`matplotlib`中添加标签，我们使用`.annotate`方法，其中重要的参数是标签字符串和放置位置（一个`(x,y)`形式的元组）。在为矢量图层添加标签时，我们通常希望根据每个要素的（一个或多个）属性添加大量标签。为此，我们可以运行一个 for 循环，或使用`.apply`方法，将标签文本和每个要素的坐标传递给`.annotate`。在下面的示例中，我们使用`.apply`方法将区域名称（`'Name'`属性）和几何质心坐标传递给`.annotate`。我们还使用了`ha`（`horizontalalignment`的缩写），值为`'center'`（其他选项是`'right'`和`'left'`）（图 8.11）。

```
fig, ax = plt.subplots()
nz1.plot(ax=ax, color='lightgrey', edgecolor='grey')
nz1.apply(
    lambda x: ax.annotate(
        text=x['Name'],
        xy=x.geometry.centroid.coords[0],
        ha='center'
    ),
    axis=1
);
```

![新西兰南岛显示区域标签，放置在每个区域的质心处。x 轴范围从 110 万到 170 万，y 轴范围从 480 万到 550 万。诸如 Southland、Otago、Canterbury、West Coast、Tasman、Nelson 和 Marlborough 等区域在其各自边界内用黑色文本标注。区域填充为浅灰色，由细黑线分隔。](img/fig8_11.jpg)

图 8.11： 多边形质心处的标签

再举一个例子，让我们创建一个包含新西兰所有区域的地图，并为岛屿名称添加标签。首先，我们将计算岛屿质心，这将是标签的放置位置。

```
ctr = nz[['Island', 'geometry']].dissolve(by='Island').reset_index()
ctr['geometry'] = ctr.centroid
ctr
```

|  | Island | geometry |
| --- | --- | --- |
| 0 | North | POINT (1834096.904 5732233.908) |
| 1 | South | POINT (1401304.646 5125013.652) |

然后，我们再次使用`.apply`结合`.annotate`来添加文本标签。与之前的示例（图 8.11）相比，主要区别在于我们直接传递几何坐标（`.geometry.coords[0]`），因为几何体是点而不是多边形。我们还使用了`weight='bold'`参数来使用粗体字体（图 8.12）。

```
fig, ax = plt.subplots()
nz.plot(ax=ax, color='none', edgecolor='lightgrey')
ctr.apply(
    lambda x: ax.annotate(
        text=x['Island'],
        xy=x.geometry.coords[0],
        ha='center',
        weight='bold'
    ),
    axis=1
);
```

![一张新西兰地图显示两个大标签“North”和“South”，分别位于北岛和南岛的中心点。x 轴范围从 120 万到 200 万，y 轴范围从 480 万到 620 万。](img/fig8_12.jpg)

图 8.12： 点处的标签



需要注意的是，有时我们希望“手动”逐个添加文本标签，而不是使用循环或`.apply`方法。例如，我们可能想为未存储在图层中的特定位置添加标签，或者希望控制每个标签的具体属性。要手动添加文本标签，我们可以逐个运行`.annotate`表达式，如下方代码部分所示，该部分以“手动”方式重现了上一个结果（图 8.13）。

```python
fig, ax = plt.subplots()
nz.plot(ax=ax, color='none', edgecolor='lightgrey')
ax.annotate('This is label 1', (1.8e6, 5.8e6), ha='center', weight='bold')
ax.annotate('This is label 2', (1.4e6, 5.2e6), ha='center', weight='bold');
```

![新西兰地图轮廓上放置了两个手动标签，标签 1 位于北岛，标签 2 位于南岛。X 轴范围从 120 万到 200 万，Y 轴范围从 480 万到 620 万。](img/fig8_13.jpg)

图 8.13： 点位标签（手动方式）

### 8.2.5 图层

要在同一静态地图中显示多个图层，我们可以：

1.  将第一个绘图存储在一个变量中（例如 `base`）
2.  将其作为任何后续绘图的 `ax` 参数传递（例如 `ax=base`）

例如，以下是如何将 `nz` 和 `nz_height` 一起绘制（图 8.14）。

![新西兰地图显示了两个图层：表示国家区域的多边形和标记特定位置的点。X 轴范围从 120 万到 200 万，Y 轴范围从 480 万到 620 万。国家轮廓清晰，点散布在北岛和南岛上，表示特定的高度相关数据。](img/fig8_14.jpg)

图 8.14： 绘制两个图层，`nz`（多边形）和 `nz_height`（点）

```python
base = nz.plot(color='none')
nz_height.plot(ax=base, color='red');
```

或者（参见第 8.2.2 节中的说明），我们可以：

1.  使用 `fig,ax=plt.subplots()` 初始化绘图
2.  将 `ax` 传递给任何后续绘图

```python
fig, ax = plt.subplots()
nz.plot(ax=ax, color='none')
nz_height.plot(ax=ax, color='red');
```

![新西兰地图显示了两个图层：表示区域的多边形和标记特定高度数据的点。X 轴范围从 120 万到 200 万，Y 轴范围从 480 万到 620 万。国家轮廓清晰，区域边界明确，点散布在两个岛屿上，表示特定的关注位置。](img/fig8_15.jpg)

图 8.15：使用 `plt.subplots` 绘制两个图层，`nz`（多边形）和 `nz_height`（点）

我们也可以在同一绘图中组合栅格和矢量图层，这在本书前面已经做过，例如在解释掩膜和裁剪时（图 5.2）。该技术是使用 `fig,ax=plt.subplots()` 初始化绘图，然后将 `ax` 传递给任何单独的绘图，使它们一起显示。

例如，图 8.16 展示了绘制栅格并逐步添加更复杂内容的过程：

![三个部分展示了新西兰栅格和矢量图层的组合。A 部分（标注为栅格加矢量图层）显示栅格图层叠加了国家边界和区域划分的矢量轮廓。B 部分（标注为栅格加计算矢量图层）显示栅格与矢量轮廓组合，类似于 A 部分，但增加了计算修改。C 部分（标注为栅格加两个矢量图层）显示栅格叠加了矢量轮廓和表示附加数据的点。](img/fig8_16.jpg)

图 8.16： 在同一绘图中组合栅格和矢量图层

*   面板 (a) 显示了一个栅格（新西兰高程）和一个矢量图层（新西兰行政区划）
*   面板 (b) 显示了栅格，周围有 22.2 *公里* 的缓冲区，该缓冲区基于合并后的行政边界，代表新西兰的领海（参见第 3.3.6 节）
*   面板 (c) 显示了栅格和两个矢量图层：领海（红色）和高程测量点（黄色）

```python
# Raster + vector layer
fig, ax = plt.subplots(figsize=(5, 5))
rasterio.plot.show(nz_elev, ax=ax)
nz.to_crs(nz_elev.crs).plot(ax=ax, color='none', edgecolor='red');
# Raster + computed vector layer
fig, ax = plt.subplots(figsize=(5, 5))
rasterio.plot.show(nz_elev, ax=ax)
gpd.GeoSeries(nz.union_all(), crs=nz.crs) \
    .to_crs(nz_elev.crs) \
    .buffer(22200) \
    .exterior \
    .plot(ax=ax, color='red');
# Raster + two vector layers
fig, ax = plt.subplots(figsize=(5, 5))
rasterio.plot.show(nz_elev, ax=ax)
gpd.GeoSeries(nz.union_all(), crs=nz.crs) \
    .to_crs(nz_elev.crs) \
    .buffer(22200) \
    .exterior \
    .plot(ax=ax, color='red')
nz_height.to_crs(nz_elev.crs).plot(ax=ax, color='yellow');
```

### 8.2.6 底图

底图，或背景图层，通常用于为显示的图层（位于“前景”）提供上下文。底图在交互式地图中无处不在（参见第 8.3 节）。然而，它们在静态地图中也很有用。

可以使用 `contextily` 包将底图添加到 `geopandas` 静态绘图中。一个初步步骤是将我们的图层转换为 `EPSG:3857`（“Web 墨卡托”），以与通常以此坐标参考系统提供的底图保持一致³。例如，让我们从 `nz` 中取出小的“Nelson”多边形，并将其重新投影到 3857。

```python
nzw = nz[nz['Name'] == 'Nelson'].to_crs(epsg=3857)
```

要添加底图，我们使用 `cx.add_basemap` 函数，类似于我们添加多个图层的方式（第 8.2.5 节）。默认底图是‘OpenStreetMap’。您可以使用 `source` 参数指定不同的底图，其值可以是 `cx.providers` 中的一个（图 8.17）。

```python
# OpenStreetMap
fig, ax = plt.subplots(figsize=(7, 7))
ax = nzw.plot(color='none', ax=ax)
cx.add_basemap(ax, source=cx.providers.OpenStreetMap.Mapnik);
# CartoDB.Positron
fig, ax = plt.subplots(figsize=(7, 7))
ax = nzw.plot(color='none', ax=ax)
cx.add_basemap(ax, source=cx.providers.CartoDB.Positron);
```

![两个部分显示了带有不同底图的地图。Open Street Map 底图显示了详细的地形和特征，叠加了多边形矢量轮廓。Carto D B Positron 底图显示了更简约的单色底图，也叠加了相同的多边形矢量轮廓。两个部分的 X 轴范围从 192.8 万到 193.2 万，Y 轴范围从负 507 万到负 502 万。](img/fig8_17.jpg)

图 8.17： 使用 `contextily` 为静态地图添加底图

请查看图库⁴以获取更多可能的底图。自定义底图（例如来自您自己的栅格瓦片服务器）也可以使用 URL 指定。最后，您可以阅读*为绘图添加背景地图⁵*教程以获取更多示例。

### 8.2.7 分面地图

分面地图是多个地图，它们对相同的空间图层使用相同的符号化，但每个面板中的数据不同。不同面板中显示的数据通常指代不同的属性或时间步长。例如，`nz` 图层中的每个多边形都有几个不同的属性，存储为单独的属性：

```python
vars = ['Land_area', 'Population', 'Median_income', 'Sex_ratio']
nz[vars]
```

|  | Land_area | Population | Median_income | Sex_ratio |
| --- | --- | --- | --- | --- |
| 0 | 12500.561149 | 175500.0 | 23400 | 0.942453 |
| 1 | 4941.572557 | 1657200.0 | 29600 | 0.944286 |
| 2 | 23900.036383 | 460100.0 | 27900 | 0.952050 |
| … | … | … | … | … |
| 13 | 9615.976035 | 51100.0 | 25700 | 0.971898 |



| 14 | 422.195242 | 51400.0 | 27200 | 0.925967 |
| 15 | 10457.745485 | 46200.0 | 27900 | 0.957792 |

我们可能希望将它们全部绘制在一个分面地图中，即四张显示 `nz` 不同变量的小地图。为此，我们用预期的面板数量初始化绘图，例如，如果我们希望有一行四列，可以使用 `ncols=len(vars)`，然后在一个 `for` 循环中遍历这些变量，每次将 `vars[i]` 绘制到 `ax[i]` 面板中（图 8.18）。

![四张新西兰地图以分面布局显示不同的变量。每张地图共享相同的 x 轴（范围从 1.0 百万到 2.0 百万）和 y 轴（范围从 5.0 百万到 6.0 百万）。](img/fig8_18.jpg) <details id="kfig8_18"><summary>图 8.18 的详细描述</summary>

第一张地图标记为 `land_area`，使用颜色渐变表示土地面积，数值范围从 10,000 到 40,000。第二张地图标记为 `population`，使用相同的颜色渐变显示人口分布。第三张地图标记为 `median_income`，表示中位数收入，数值范围从 24,000 到 32,000。第四张地图标记为 `sex_ratio`，使用相同的渐变来描绘性别比例，数值范围从 0.94 到 1.00。</details>

图 8.18： 分面地图，`nz` 的四个不同变量

```python
fig, ax = plt.subplots(ncols=len(vars), figsize=(9, 2))
for i in range(len(vars)):
    nz.plot(ax=ax[i], column=vars[i], legend=True)
    ax[i].set_title(vars[i])
```

如果我们更喜欢特定的布局，而不是一行或一列，我们可以初始化所需的行数和列数，例如 `plt.subplots(nrows,ncols)`，将 `ax` “展平”，这样仍然可以使用单个索引 `ax[i]`（而不是默认的 `ax[i][j]`）来访问分面，并将其绘制到 `ax[i]` 中。例如，以下是如何重现上一个绘图，这次使用 2 × 2 布局，而不是 1 × 4 布局（图 8.19）。我们在这里做的另一个修改是隐藏坐标轴刻度和标签，使地图看起来不那么“拥挤”，使用 `ax[i].xaxis.set_visible(False)`（对 `.yaxis` 同样操作）。

```python
fig, ax = plt.subplots(nrows=int(len(vars)/2), ncols=2, figsize=(6, 6))
ax = ax.flatten()
for i in range(len(vars)):
    nz.plot(ax=ax[i], column=vars[i], legend=True)
    ax[i].set_title(vars[i])
    ax[i].xaxis.set_visible(False)
    ax[i].yaxis.set_visible(False)
```

![四张新西兰地图以二维分面布局排列，每张显示不同的变量。左上角的地图使用颜色渐变显示土地面积，数值范围从 10,000 到 40,000。右上角的地图表示人口，数值范围从 0.25 百万到 1.50 百万。左下角的地图描绘中位数收入，数值在 24,000 到 32,000 之间，而右下角的地图显示性别比例，数值范围从 0.94 到 1.00。](img/fig8_19.jpg)

图 8.19： 分面地图中的二维布局，使用 `for` 循环

也可以“手动”指定每个面板的属性及其所在的行/列。当各个面板具有不同的组件，甚至是完全不同类型的绘图时（例如，图 5.4），这会很有用，使得使用 `for` 循环进行自动化变得不太适用。例如，这里有一个类似于 图 8.19 的绘图，但使用单独的表达式指定每个面板，而不是使用 `for` 循环（图 8.20）。

```python
fig, ax = plt.subplots(ncols=2, nrows=int(len(vars)/2), figsize=(6, 6))
nz.plot(ax=ax[0][0], column=vars[0], legend=True)
ax[0][0].set_title(vars[0])
nz.plot(ax=ax[0][1], column=vars[1], legend=True)
ax[0][1].set_title(vars[1])
nz.plot(ax=ax[1][0], column=vars[2], legend=True)
ax[1][0].set_title(vars[2])
nz.plot(ax=ax[1][1], column=vars[3], legend=True)
ax[1][1].set_title(vars[3]);
```

![四张新西兰地图以二维布局显示，每张代表一个不同的变量。](img/fig8_20.jpg) <details id="kfig8_20"><summary>图 8.20 的详细描述</summary>

左上角的地图显示土地面积，数值范围从 10,000 到 40,000。右上角的地图表示人口，数值范围从 0.25 百万到 1.50 百万。左下角的地图显示中位数收入，数值在 24,000 到 32,000 之间。右下角的地图代表性别比例，数值范围从 0.94 到 1.00。每张地图共享相同的 x 轴（范围从 1.0 百万到 2.0 百万）和 y 轴（范围从 4.75 百万到 6.25 百万）。</details>

图 8.20： 分面地图中的二维布局，使用“手动”指定面板

### 8.2.8 导出

静态地图可以使用 `matplotlib.pyplot.savefig` 函数导出到文件。例如，以下代码段重新创建了 图 8.14，但这次最后一个表达式将图像保存为名为 `plot_geopandas.jpg` 的 JPG 图像。

```python
base = nz.plot(color='none')
nz_height.plot(ax=base, color='red');
plt.savefig('output/plot_geopandas.jpg')
```

包含栅格的图形可以完全相同的方式导出。例如，以下代码段（第 8.2.5 节）创建了一个栅格和矢量图层的图像，然后将其导出到名为 `plot_rasterio.jpg` 的文件中。

```python
fig, ax = plt.subplots(figsize=(5, 5))
rasterio.plot.show(nz_elev, ax=ax)
nz.to_crs(nz_elev.crs).plot(ax=ax, facecolor='none', edgecolor='r');
plt.savefig('output/plot_rasterio.jpg')
```

图像文件属性可以通过 `plt.subplots` 和 `plt.savefig` 参数进行控制。例如，以下代码段将相同的栅格绘图导出到名为 `plot_rasterio2.svg` 的文件中，该文件具有不同的尺寸（宽度 = 5 *in*，高度 = 7 *in*）、不同的格式（SVG）和不同的分辨率（300 *DPI*）。

```python
fig, ax = plt.subplots(figsize=(5, 7))
rasterio.plot.show(nz_elev, ax=ax)
nz.to_crs(nz_elev.crs).plot(ax=ax, facecolor='none', edgecolor='r');
plt.savefig('output/plot_rasterio2.svg', dpi=300)
```

## 8.3 交互式地图

虽然静态地图可以为地理数据集增添活力，但交互式地图可以将其提升到一个新的水平。交互性可以采取多种形式，其中最常见和最有用的是能够平移和缩放叠加在“网络地图”上以显示上下文的地理数据集的任何部分。较不高级的交互性级别包括点击不同要素时出现的弹出窗口，这是一种交互式标签。更高级别的交互性包括倾斜和旋转地图的能力，以及提供“动态链接”的子图，当用户平移和缩放时自动更新（Pezanowski 等人 2018）。

然而，最重要的交互性类型是在交互式或“滑动”网络地图上显示地理数据。网络地图的重要特征是：（1）它们最终由静态 HTML 文件组成，易于共享并被广泛访问；（2）它们可以从互联网上的其他位置“抓取”内容（例如，底图）或使用服务，从而在无需地图创建者付出太多努力的情况下提供详细的上下文。在 Python 及其他地方，最流行的网络地图方法基于 Leaflet JavaScript 库（Dorman 2020）。`folium` Python 包提供了基于 Leaflet 创建自定义网络地图的广泛接口；它适用于高度自定义的地图。然而，在 第 1.2.2 节 中介绍的 `geopandas` 包装器 `.explore` 可用于各种场景，通常已经足够。这就是我们在本节中要介绍的内容。

### 8.3.1 最小示例

可以使用 `.explore`（第 1.2.2 节）创建 `GeoSeries` 或 `GeoDataFrame` 的交互式地图。



```
nz.explore()
```

![显示新西兰地图，突出显示奥克兰等主要城市。地图显示一个交互图层，左上角有缩放功能，底部有比例尺。](img/fig8_21.jpg)

图 8.21：使用 `.explore` 创建交互式矢量图层的最小示例

### 8.3.2 样式设置

`.explore` 方法有一个 `color` 参数，它同时影响填充和轮廓颜色。其他样式属性通过字典指定，使用 `style_kwds`（用于通用属性）和 `marker_kwds`（点图层特定属性），如下所示。

`style_kwds` 的键主要用于控制轮廓和填充的颜色与不透明度：

*   `stroke`—是否绘制轮廓
*   `color`—轮廓颜色
*   `weight`—轮廓宽度（以像素为单位）
*   `opacity`—轮廓不透明度（从 0 到 1）
*   `fill`—是否绘制填充
*   `fillColor`—填充颜色
*   `fillOpacity`—填充不透明度（从 0 到 1）

例如，以下是如何在 `.explore` 中设置 `nz` 多边形的绿色填充和 30% 不透明度的黑色轮廓（图 8.22）。

```
nz.explore(color='green', style_kwds={'color':'black', 'opacity':0.3})
```

![新西兰地图显示了带有边框和填充颜色的多边形，标注了奥克兰等主要城市名称。左侧有一个交互式缩放工具，左下角有一个比例尺，显示 200 英里和 300 公里的距离。](img/fig8_22.jpg)

图 8.22： `.explore` 中多边形的样式设置

传递给 `marker_kwds` 的字典控制点的显示方式：

*   `radius`—圆的半径，对于 `circle` 以 *米* 为单位（见下文），对于 `circle_marker` 以像素为单位
*   `fill`—是否绘制填充（用于 `circle` 或 `circle_marker`）

相应地，对于点，我们可以设置 `marker_type`，可选值为：

*   `'marker'`—标记的 PNG 图像
*   `'circle'`—半径以 *米* 指定的矢量圆
*   `'circle_marker'`—半径以像素指定的矢量圆（默认值）

例如，以下表达式绘制半径为 20 像素、绿色填充、黑色轮廓的 `'circle_marker'` 点（图 8.23）。

```
nz_height.explore(
    color='green',
    style_kwds={'color':'black', 'opacity':0.5, 'fillOpacity':0.1},
    marker_kwds={'radius':20}
)
```

![新西兰南岛上的点用样式化的圆表示，大小和强度各不相同。地图上标注了基督城等城市，点集中在城市区域和重要地区。左侧显示一个交互式缩放工具，比例尺显示 100 英里和 100 公里的距离。](img/fig8_23.jpg)

图 8.23： `.explore` 中点的样式设置（使用 `'circle_marker'`）

图 8.24 演示了 `'marker'` 选项。请注意，当使用 `marker_type='marker'` 时，上述样式属性（`opacity` 除外）不适用，因为标记是固定的 PNG 图像。

```
nz_height.explore(marker_type='marker')
```

![新西兰南岛上分布着由彩色标记表示的样式化点，主要集中在城市中心和关键位置。标记位于底图之上。左侧有一个缩放控制工具，左下角的比例尺以公里和英里显示距离。](img/fig8_24.jpg)

图 8.24： `.explore` 中点的样式设置（使用 `'marker'`）

### 8.3.3 图层

要使用 `.explore` 显示多个图层，一个叠在另一个上面，我们使用 `m` 参数，它代表之前的地图（图 8.25）。

```
m = nz.explore()
nz_height.explore(m=m, color='red')
```

![使用点探索函数在新西兰的交互式地图上显示多个图层。可视化了一个带有各种矢量图层（如多边形和点）的底图。标注了城市。标记强调了某些地理点，左侧有一个缩放控件。地图左下角包含一个显示公里和英里距离的比例尺。](img/fig8_25.jpg)

图 8.25： 使用 `.explore` 在交互式地图中显示多个图层

交互式地图的优势之一是能够“开启”和“关闭”图层。此功能在 **folium** 包的 `folium.LayerControl` 中实现，**geopandas** 的 `.explore` 方法是其封装。例如，以下是如何为 `nz` 和 `nz_height` 图层添加图层控制（图 8.26）。注意 `name` 属性，用于在控件中指定图层名称，以及 `collapsed` 属性，用于指定控件是始终完全可见（`False`），还是仅在鼠标悬停时显示（`True`，默认值）。

```
m = nz.explore(name='Polygons (adm. areas)')
nz_height.explore(m=m, color='red', name='Points (elevation)')
folium.LayerControl(collapsed=False).add_to(m)
m
```

![使用点探索函数在新西兰的交互式地图上显示多个图层。地图显示了一个底图，上面叠加了代表行政区域的多边形图层和代表高程数据的点图层。标注了城市。右上角的图层控件允许切换底图、多边形和点。左侧有一个缩放控件，左下角可见一个显示公里和英里距离的比例尺。](img/fig8_26.jpg)

图 8.26： 使用 `.explore` 在交互式地图中显示多个图层，并带有图层控件

### 8.3.4 符号化

符号化可以在 `.explore` 中使用与 `.plot` 类似的参数指定（第 8.2.3 节）。例如，图 8.27 是 图 8.6 (a) 的交互版本。

```
nz.explore(column='Median_income', legend=True, cmap='Reds')
```

![新西兰的交互式地图使用符号化来表示不同地区的收入中位数。颜色范围从较浅的色调表示较低的收入值到较深的色调表示较高的收入值。右上角的颜色条提供了收入比例的参考，并标有特定值。标注了城市和地区，并有缩放和比例尺控件。](img/fig8_27.jpg)

图 8.27： 使用 `.explore` 创建的矢量图层交互式地图中的符号化

固定样式（第 8.3.4 节）可以与符号化设置结合使用。例如，图 8.27 中的多边形轮廓颜色是根据 `'Median_income'` 设置的，但是，该图层有重叠的轮廓，其颜色是根据要素顺序（最顶层的要素）任意设置的，这可能会产生误导和混淆。要指定固定的轮廓颜色（例如，黑色），我们可以使用 `style_kwds` 的 `color` 和 `weight` 属性（图 8.28）：

```
nz.explore(
    column='Median_income',
    legend=True,
    cmap='Reds',
    style_kwds={'color':'black', 'weight': 0.5}
)
```

![新西兰地图结合了符号化和固定样式，按地区表示收入中位数。颜色范围从较浅的色调表示较低的收入到较深的色调表示较高的收入，顶部的颜色条提供了收入值的参考。标注了主要地区和城市。固定样式增强了区域边界和颜色变化的可见性，提供了区域之间的清晰区分。地图是交互式的，左侧有缩放和比例尺控件。](img/fig8_28.jpg)

图 8.28： `.explore` 中符号化与固定样式的结合

### 8.3.5 底图

`.explore` 中的底图可以使用 `tiles` 参数指定。几个流行的内置底图可以使用字符串指定：

*   `'OpenStreetMap'`



*   'CartoDB positron'

*   'CartoDB dark_matter'

其他底图可通过 `xyzservices` 包获取（参见 `xyzservices.providers` 获取列表），或使用自定义瓦片服务器 URL。例如，以下表达式在 `.explore` 地图中显示 'CartoDB positron' 瓦片（图 8.29）。

```
nz.explore(tiles='CartoDB positron')
```

![一张新西兰地图显示了区域边界，并标注了奥克兰等主要城市。地图左上角有缩放控件，左下角有比例尺指示器。](img/fig8_29.jpg)

图 8.29： 在 `.explore` 中指定底图

### 8.3.6 导出

交互式地图可以使用地图对象的 `.save` 方法导出为 HTML 文件。然后可以将 HTML 文件与其他人共享，或发布在服务器上并通过 URL 共享⁶。发布网络地图的一个很好的免费选项是通过 GitHub Pages。

例如，以下是如何将图 8.26 中显示的地图导出到名为 `map.html` 的文件。

```
m = nz.explore(name='Polygons (adm. areas)')
nz_height.explore(m=m, color='red', name='Points (elevation)')
folium.LayerControl(collapsed=False).add_to(m)
m.save('output/map.html')
```

# 参考文献

*   Bivand, Roger. 2021\. “R 生态系统中表示和处理空间数据的进展。” Journal of Geographical Systems 23 (4): 515–46\. [`doi.org/ghnwg3`](https://doi.org/ghnwg3).

*   Bivand, Roger, Edzer Pebesma, and Virgilio Gómez-Rubio. 2013\. Applied Spatial Data Analysis with R. Vol. 747248717. Springer. [`books.google.com?id=v0eIU9ObJXgC`](https://books.google.com?id=v0eIU9ObJXgC).

*   Boeing, Geoff. 2017\. “OSMnx：获取、构建、分析和可视化复杂街道网络的新方法。” Computers, Environment and Urban Systems 65: 126–39\. [`doi.org/10.1016/j.compenvurbsys.2017.05.004`](https://doi.org/10.1016/j.compenvurbsys.2017.05.004).

*   Bossche, Joris Van den, Kelsey Jordahl, Martin Fleischmann, James McBride, Jacob Wasserman, Matt Richards, Adrian Garcia Badaracco, et al. 2023\. “Geopandas/Geopandas: V0.14.0.” Zenodo. [`doi.org/10.5281/zenodo.8348034`](https://doi.org/10.5281/zenodo.8348034).

*   Brewer, Cynthia A. 2015. Designing Better Maps: A Guide for GIS Users. Second. Redlands, California: Esri Press. [`esripress.esri.com/storage/esripress/images/293/betmaped2_chapter%201.pdf`](http://esripress.esri.com/storage/esripress/images/293/betmaped2_chapter%201.pdf).

*   Burrough, P. A., Rachael McDonnell, and Christopher D. Lloyd. 2015\. Principles of Geographical Information Systems. Third. Oxford, New York: Oxford University Press.

*   Coppock, J Terry, and David W Rhind. 1991\. “GIS 的历史。” Geographical Information Systems: Principles and Applications, Vol. 1. 1 (1): 21–43\. [`www.geos.ed.ac.uk/~gisteac/ilw/generic_resources/books_and_papers/Thx1ARTICLE.pdf`](https://www.geos.ed.ac.uk/~gisteac/ilw/generic_resources/books_and_papers/Thx1ARTICLE.pdf).

*   Dieck, Tammo tom. 2008. Algebraic Topology. EMS Textbooks in Mathematics. Zürich: European Mathematical Society. [`www.maths.ed.ac.uk/~v1ranick/papers/diecktop.pdf`](https://www.maths.ed.ac.uk/~v1ranick/papers/diecktop.pdf).

*   Dorman, Michael. 2020. Introduction to Web Mapping. CRC Press. [`geobgu.xyz/web-mapping/`](https://geobgu.xyz/web-mapping/).

*   Douglas, David H, and Thomas K Peucker. 1973. “用于减少表示数字化线条或其草图所需点数的算法。” Cartographica: The International Journal for Geographic Information and Geovisualization 10 (2): 112–22. [`doi.org/bjwv52`](https://doi.org/bjwv52).

*   Egenhofer, Max, and John Herring. 1990\. “拓扑关系定义的数学框架。” In *Proc. The Fourth International Symposium on Spatial Data Handing*, 803–13.

*   Gillies, Sean et al. 2007–. “Shapely：几何对象的操纵和分析。” [toblerity.org](http://toblerity.org). [`github.com/Toblerity/Shapely`](https://github.com/Toblerity/Shapely).

*   Grolemund, Garrett, and Hadley Wickham. 2016. R for Data Science. O'Reilly Media.

*   Harris, Charles R., K. Jarrod Millman, Stéfan J. van der Walt, Ralf Gommers, Pauli Virtanen, David Cournapeau, Eric Wieser, et al. 2020\. “使用 NumPy 进行数组编程。” Nature 585 (7825): 357–62\. [`doi.org/10.1038/s41586-020-2649-2`](https://doi.org/10.1038/s41586-020-2649-2).

*   Hengl, T. 2021\. “基于 MODIS 的全球积雪覆盖月度长期数据（2000-2012）500 米分辨率，以及聚合月度值（2000-2020）1 公里分辨率。” Zenodo. [`doi.org/10.5281/zenodo.5774954`](https://doi.org/10.5281/zenodo.5774954).

*   Horn, B. K. P. 1981\. “山体阴影与反射率图。” Proceedings of the IEEE 69 (1): 14–47\. [`doi.org/10.1109/PROC.1981.11918`](https://doi.org/10.1109/PROC.1981.11918).

*   Hunter, J. D. 2007\. “Matplotlib：一个二维图形环境。” Computing in Science & Engineering 9 (3): 90–95. [`doi.org/10.1109/MCSE.2007.55`](https://doi.org/10.1109/MCSE.2007.55).

*   Ince, E. S., F. Barthelmes, S. Reißland, K. Elger, C. Förste, F. Flechtner, and H. Schuh. 2019\. “ICGEM – 全球重力模型成功收集与分发的 15 年、相关服务及未来计划。” Earth System Science Data 11 (2): 647–74. [`doi.org/gg5tzm`](https://doi.org/gg5tzm).

*   Jenny, Bernhard, Bojan Šavrič, Nicholas D Arnold, Brooke E Marston, and Charles A Preppernau. 2017\. “世界和半球地图投影选择指南。” In Choosing a Map Projection, edited by Miljenko Lapaine and Lynn Usery, 213–28\. Springer.

*   Liu, Jian-Guo, and Philippa J. Mason. 2009. Essential Image Processing and GIS for Remote Sensing. Chichester, West Sussex, UK, Hoboken, NJ: Wiley-Blackwell.

*   Lovelace, Robin, Jakub Nowosad, and Jannes Muenchow. 2019\. Geocomputation with R. CRC Press. [`r.geocompx.org`](http://r.geocompx.org).

*   Maling, D. H. 1992\. Coordinate Systems and Map Projections. Second. Oxford, New York: Pergamon Press.

*   McKinney, Wes. 2010\. “Python 中统计计算的数据结构。” In *Proceedings of the 9th Python in Science Conference*, edited by Stéfan van der Walt and Jarrod Millman, 56–61\. [`doi.org/10.25080/Majora-92bf1922-00a`](https://doi.org/10.25080/Majora-92bf1922-00a).

*   Met Office. 2010-2015\. Cartopy：一个具有 Matplotlib 接口的制图 Python 库。Exeter, Devon. [`scitools.org.uk/cartopy`](https://scitools.org.uk/cartopy).

*   Nolan, Deborah, and Duncan Temple Lang. 2014. XML and Web Technologies for Data Sciences with R. Use R! New York, NY: Springer.

*   Open Geospatial Consortium. 2019. “坐标参考系统的众所周知文本表示。” Implementation Standard 18-010r7\. Geographic Information. Open Geospatial Consortium. [`docs.opengeospatial.org/is/18-010r7/18-010r7.html`](https://docs.opengeospatial.org/is/18-010r7/18-010r7.html).




*   Pebesma, Edzer 与 Roger Bivand。2022。*《R 语言空间数据科学》*。[`r-spatial.org/book`](https://r-spatial.org/book)。

*   Pebesma, Edzer 与 Roger Bivand。2023。《空间数据科学：R 语言应用》。CRC 出版社。[`r-spatial.org/book/`](https://r-spatial.org/book/)。

*   Pezanowski, Scott、Alan M MacEachren、Alexander Savelyev 与 Anthony C Robinson。2018。“SensePlace3：一个分析社交媒体中地点-时间-属性信息的地理可视化框架。”《制图学与地理信息科学》45 (5): 420–37。[`doi.org/gc95n9`](https://doi.org/gc95n9)。

*   Qiu, Fang、Caiyun Zhang 与 Yuhong Zhou。2012。“一个区域插值 ArcGIS 扩展的开发与比较研究。”《GIScience 与遥感》49 (5): 644–63。[`doi.org/gkb5fn`](https://doi.org/gkb5fn)。

*   Šavrič, Bojan、Bernhard Jenny 与 Helen Jenny。2016。“投影向导——一个在线地图投影选择工具。”《制图学杂志》53 (2): 177–85。[`doi.org/ggsx6z`](https://doi.org/ggsx6z)。

*   Spanier, Edwin Henry。1995。《代数拓扑》。第 1 版（修订）。Springer 版。纽约 柏林 巴塞罗那 布达佩斯：Springer。

*   Talbert, Richard J. A。2014。《古代视角：地图及其在美索不达米亚、埃及、希腊和罗马的地位》。芝加哥大学出版社。[`books.google.com?id=srTbAgAAQBAJ`](https://books.google.com?id=srTbAgAAQBAJ)。

*   Tennekes, Martijn 与 Jakub Nowosad。2022。*《使用 Tmap 绘制优雅且信息丰富的地图》*。[`r-tmap.github.io/tmap-book/`](https://r-tmap.github.io/tmap-book/)。

*   Tobler, Waldo R。1979。“地理区域的平滑等值区域插值。”《美国统计协会杂志》74 (367): 519–30。[`doi.org/ghz78f`](https://doi.org/ghz78f)。

*   Tomlin, C. Dana。1990。《地理信息系统与制图建模》。恩格尔伍德克利夫斯，新泽西州：Prentice Hall。

*   Tomlin, C. Dana。1994。“地图代数：一个视角。”《景观与城市规划》30 (1-2): 3–12。[`doi.org/dm2qm2`](https://doi.org/dm2qm2)。

*   Virtanen, Pauli、Ralf Gommers、Travis E. Oliphant、Matt Haberland、Tyler Reddy、David Cournapeau、Evgeni Burovski 等。2020。“SciPy 1.0：Python 科学计算的基础算法。”《自然-方法》17: 261–72。[`doi.org/10.1038/s41592-019-0686-2`](https://doi.org/10.1038/s41592-019-0686-2)。

*   Zevenbergen, Lyle W 与 Colin R. Thorne。1987。“地表地形的定量分析。”《地球表面过程与地貌》12 (1): 47–56。[`doi.org/10.1002/esp.3290120107`](https://doi.org/10.1002/esp.3290120107)。

# 索引

## A

*   仿射变换，117–119，*120*

*   `.affine_transform` 方法，117

*   `aggfunc` 参数，45，46

*   `.apply` 方法，69，70，259，262

*   属性数据操作，37–38

    *   前提条件，37

    *   矢量属性操作，38–53

*   方位等距（AEQD）投影，204，215

## B

*   `'bbox'` 几何列，10，*10*

*   `.buffer` 方法，115

## C

*   坎特伯雷几何，62

*   `Cartopy` 包，222，*223*

*   分类栅格，*22*，57，*58*

*   `.centroid` 方法，76

*   云优化 GeoTIFF（COG）文件，235，*237*

*   `Contextily` 包，268

*   连续栅格，*22*

*   坐标参考系（CRSs），2，*3*，19，21，27，31，*35*，112，139，150，163，164，190–194，196，202–205，207，215，216，231

    *   地理坐标系，32

    *   投影坐标参考系，32–33

    *   在 Python 中，33–35

    *   空间单位，35

*   哥白尼数据空间生态系统，220

## D

*   `DataArray` 类，2

*   `DataFrame`，20，48，53，69，70，89，166，173

*   `DatasetReader`，24，25

*   DE-9IM 字符串，66

*   `dem.tif` 栅格，*185*

*   目标变换，150

*   `dict`，18

*   `.dissolve` 方法，45，46

*   `.distance` 方法，72，88，89，188，205

*   道格拉斯-普克算法，112

*   `.drop` 方法，40

## E

*   `elev` 栅格，*29*，30，*97*

*   `elev.tif` 栅格，92，*93*，106，*142*，*143*

*   椭球模型，32

*   `.envelope` 方法，8

*   ESRI Shapefile，221，228，229

*   `.explore` 方法，225，273，*274*，277，279

## F

*   浮点栅格，249

*   `folium`，201，273

*   `'f-strings'` 语法，216

## G

*   `gdaldem` 命令，104

*   `GDAL` 程序，3，104，184，226，229，235

*   生成器，91

*   地心基准，*33*




*   `GeoDataFrame`，1，4，5，7–9，17，*17*，18，19，39，42，46，48，49，51，53，61，69，88，113–117，122，123，129，134–135，162，164，170，177，181，194，204，223，225，*226*，231，233，239

    *   基本绘图，*6*

    *   `.explore` 方法，6，*6*

    *   子集，*7*

*   大地基准，*33*

*   地理坐标系，32

*   地理数据，重投影，190–191，201–202

    *   坐标参考系，191–194，202–204

    *   自定义地图投影，214–218

    *   几何操作，198–200

    *   查询和设置坐标系，194–198

    *   重投影栅格几何，206–214

    *   重投影矢量几何，204–206

*   地理数据输入/输出，219–220

    *   数据输入 (I)，229

        *   栅格数据，235–238

        *   矢量数据，229–235

    *   数据输出 (O)，238

        *   栅格数据，240–249

        *   矢量数据，239

    *   文件格式，226–228

    *   地理数据包，222–225

    *   开放数据，检索，220–222

    *   前提条件，219

*   `GeoJSON`，230

*   几何类型转换，129

*   ‘GeometryCollection’ 几何，11，12，15，*15*

*   几何列，7–11

*   几何操作，110–111

    *   前提条件，110

    *   对栅格数据，139

        *   聚合与分解，144–148，*146*

        *   范围与原点，139–144

        *   重采样，148–153

    *   对矢量数据，111

        *   仿射变换，117–119，*120*

        *   缓冲区，114–117，*116*

        *   质心操作，114

        *   几何并集，127–129

        *   成对几何生成操作，119–123

        *   简化，111–113

        *   子集选取 *与* 裁剪，123–127

        *   类型转换，129–139

*   `.geoms` 属性，130

*   `GeoPackage` 文件，4

*   `geopandas`，1，2，4，8，21，23，33，34，36，38，41，66，67，69，72，88，99，112，113，117，118，122，129–131，135，156，191，192，198，221，225，229，234，238，268

*   `geopy` 包，225

*   `GEOS`，3

*   `GeoSeries`，4，7–10，17–20，67–69，88，114–117，122，*123*，*124*，158，163，173，178

*   `GEOSS` 门户，220

*   `GeoTIFF` 格式，228，238，243，**243**，244

*   `geowombat` 包，23

*   GIS 软件，247，258

*   全局地图代数运算，60

*   `gpd.read_file` 函数，230

*   粒度栅格，28，30，*30*，31

*   `grain.tif` 栅格，105，106

*   `.grid` 方法，35

*   `.groupby` 方法，77

*   `.groupby` 包，44

I

*   `.iloc` 方法，40

*   `.interpolate` 方法，164

*   `.intersection` 方法，120

*   `.intersects` 方法，61–62，68，71

*   `.isin` 方法，44

*   迭代器，91

L

*   兰伯特方位等面积 (LAEA) 投影，204，*218*

*   兰伯特等角圆锥 (LCC) 投影，204




## L

*   `LineString` 几何对象，11，13，*13*，16，130，131，*131*，*132*，135，136，*136*，*137*

*   局部操作，96–99

*   伦敦，位置，2，*3*

## M

*   地图代数，95

*   地图，制作，250–251

    *   交互式地图，273

        *   底图，279

        *   导出，279–280

        *   图层，276–277

        *   样式设置，273–276

        *   符号化，277–278，*278*

    *   前提条件，250

    *   静态地图，251–252

        *   底图，267–269

        *   导出，271–272

        *   分面地图，269–271

        *   标签，258–262

        *   图层，263–267

        *   最小示例，252–253

        *   样式设置，253–255

        *   符号化，255–257，*258*

*   `marker` 选项，*275*

*   掩膜数组，248

*   `matplotlib`，35，105，255–259

*   `matplotlib.pyplot.savefig` 函数，271

*   摩尔威德投影，*217*

*   `MultiLineString` 几何对象，11，14，*14*，*134*，136，*136*，173，185

*   `MultiPoint` 几何对象，11，14，*14*，*130*，131，*131*，*132*，135，*137*

*   `MultiPolygon` 几何对象，9，11，15，*15*，16，133，*133*，137，138

## N

*   `ndarray` 数据类型，244

*   `No Data` 安全函数，55

*   非地理属性，17

*   非重叠连接，75–77，*77*

*   归一化差值植被指数 (NDVI)，98，108，109

*   `np.nan` 值，56

*   `np.pad` 函数，140

*   `numpy` 数组，2，23，26，27，54，71，96，99，100，103，240，243，**243**，244，257

## O

*   开放地理空间联盟 (OGC)，227

*   OpenStreetMap (OSM) 数据库，223，224

*   `osmnx` 包，223，224，*224*

*   `.overlay` 方法，83，122

## P

*   成对相交，*86*

*   `pandas`，5，9，38，41，48，53，99

*   像素 `activation` 方法，170

*   `.plot` 方法，5，*6*，131，251，252

*   `plt.bar` 函数，58

*   `plt.subplots` 函数，45

*   `Point` 几何对象，11，12–13，*13*，18，*18*

*   `Polygon` 几何对象，10，*10*，11，13，*14*，131，*131*–*133*，137，158

*   `Population` 属性，82，84，86

*   PROJ 软件，3，33，194，216

*   体积守恒方法，80

*   `pyogrio`，229

## Q

*   QGIS，251

## R

*   栅格数据，1，21–23，*22*

    *   几何操作，139

        *   聚合与分解，144–148，*146*

        *   范围与原点，139–144

        *   重采样，148–153

    *   使用 `rasterio` 包，23–26，*24*

    *   从零开始，27–31

    *   空间数据操作，91

        *   焦点操作，99–105

        *   全局操作与距离，107

        *   局部操作，96–99

        *   地图代数，95

        *   地图代数对应操作，矢量处理，107–108

        *   合并栅格，108–109

        *   空间子集，91–95，*94*

        *   区域操作，105–107

*   栅格头文件，21





## R

*   `rasterio`，1、2、23、*24*、26、*26*、33、36、54、91、105、144、150、156、158、168、170、191、192、196、198、207、235

*   `rasterio.features.rasterize` 函数，168–170

*   `rasterio.features.shapes`，177

*   `rasterio.mask.mask` 函数，155、158

*   `rasterio.merge.merge` 函数，108、109

*   `rasterio.open` 函数，23、24、147、197、240

*   `rasterio.plot.show` 函数，99、182、251、253、*253*、*260*

*   `rasterio.plot` 子模块，23

*   `rasterio.transform.from_origin` 函数，151

*   `rasterio.transform.xy` 函数，179、181

*   `rasterio.warp.calculate_default_transform`，207、211、213

*   `rasterio.warp.reproject` 函数，150、152、207、209、210、212、240、241

*   `rasterio.windows.from_bounds` 函数，236

*   栅格对象

    *   操作，53–54

    *   栅格子集，54–55

    *   汇总，55–58

*   栅格原点，142

*   `rasterstats`，23、92、161

*   `rasterstats.point_query` 函数，161

*   `rasterstats.zonal_stats` 函数，161、166–167

*   栅格-矢量交互，154–155

    *   到最近几何体的距离，185–189

    *   前提条件，154

    *   栅格提取，160–161

        *   到线，163–165

        *   到点，161–163

        *   到多边形，166–168、*167*

    *   栅格化，168–169

        *   线和多边形栅格化，169、173–176、*176*

        *   点栅格化，169–173、*174*

    *   栅格掩膜与裁剪，155–159、*160*

    *   空间矢量化，176–177

        *   栅格转等高线，182–184

        *   栅格转点，179–182、*182*

        *   栅格转多边形，177–179

*   `.read` 方法，23、25、54、236、248

*   `.rename` 方法，41、52

*   `.representative_point` 方法，114

*   重采样方法，145、148–153

*   `.reset_index` 方法，44

*   返回值，20

*   `richdem`，23、103

*   `rioxarray` 包，23

*   `.rotate` 方法，119

## S

*   `.sample` 方法，91

*   `.save` 方法，279

*   `.scale` 方法，118

*   `scipy.ndimage` 包，100–102

*   SEDAC 门户，220

*   塞纳河线图层，*112*

*   `.set_geometry`，10

*   `shapely` 几何体，1、4、12、16–18、20、66、68、72、88、118、120、122、124、129–131、134、135、137、156、163、188、198、200

*   航天飞机雷达地形任务 (SRTM)，213、214

*   简单要素标准，11–12

*   `.simplify` 方法，112、113

*   空间聚合，77–79、127、*128*

*   空间裁剪，119

*   空间一致性，79

*   空间数据操作，59–60

    *   前提条件，59

    *   栅格数据操作，91

        *   焦点操作，99–105

        *   全局操作与距离，107

        *   局部操作，96–99

        *   地图代数，95

        *   地图代数对应操作，矢量处理，107–108

        *   合并栅格，108–109

        *   空间子集，91–95、*94*

        *   区域操作，105–107

    *   矢量数据操作，60–61

        *   距离关系，88–90

        *   连接不一致图层，79–88

        *   非重叠连接，75–77

        *   空间聚合，77–79

        *   空间连接，72–74、*74*

        *   空间子集，61–65、*63*–*65*





## T

*   `topojson` 包，113
*   拓扑关系，65–72，*67*
*   `.toposimplify` 方法，113
*   `towns_layer` 对象，19，*20*
*   `.transform` 属性，140，150
*   `.type` 属性，9

## U

*   `uint8`，28
*   单位，35–36
*   通用横轴墨卡托投影 (UTM)，202，203
*   `.update` 方法，244

## V

*   `.value_counts` 方法，9
*   矢量属性聚合，44–48
*   矢量属性操作，38–53
    *   创建属性，50–53
    *   移除空间信息，50–53
    *   矢量属性聚合，44–48
    *   矢量属性连接，48–50
    *   矢量属性子集化，38–44
*   矢量属性子集化，38–44
*   矢量数据，2–3
    *   类，3–4
    *   派生数值属性，20–21
    *   几何对象，12–16
    *   几何列，7–11
    *   几何操作，111
        *   仿射变换，117–119，*120*
        *   缓冲区，114–117，*116*
        *   质心操作，114
        *   几何并集，127–129
        *   成对几何生成操作，119–123
        *   简化，111–113
        *   子集化 *与* 裁剪，123–127
        *   类型转换，129–139
    *   图层，4–6，20
        *   从零开始创建，16–20
    *   模型，1
    *   简单要素标准，11–12
    *   空间数据操作，60–61
        *   距离关系，88–90
        *   连接不一致图层，79–88
        *   非重叠连接，75–77
        *   空间聚合，77–79
        *   空间连接，72–74，*74*
        *   空间子集化，61–65，*63*–*65*
        *   拓扑关系，65–72，*67*

## W

*   通用二进制 (WKB) 编码，11，233
*   通用文本 (WKT) 编码，11，192–195，215，216，233
*   WGS84 坐标系，36
*   窗口读取功能，235
*   温克尔三重投影，216，*217*
*   `world_agg3` 大洲摘要，47
*   `.write` 方法，240–242，244

## X

*   `xarray`，2，23，103，207
*   `xarray-spatial` 包，23

## Z

*   分区操作，105–108

