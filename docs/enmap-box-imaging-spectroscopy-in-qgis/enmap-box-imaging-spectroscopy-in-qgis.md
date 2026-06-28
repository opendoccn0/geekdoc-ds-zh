# EnMAP-Box：QGIS 成像光谱指南






**文章历史：**
收稿日期：2023年6月12日
修改稿收到日期：2023年8月4日
接受日期：2023年8月16日

**关键词：**
遥感
高光谱
多光谱
Python
光谱库

诸如EnMAP和PRISMA之类的卫星任务生成了具有高光谱分辨率的栅格图像来描述地球环境。此类成像光谱数据在例如地质、植被或水文研究等应用中具有很高的价值。由于其高维性，分析成像光谱数据仍然具有挑战性，并且通常需要使用专有软件。EnMAP-Box的动机正是为了弥合这一差距，并推动成像光谱数据与最先进的遥感方法相结合。EnMAP-Box作为QGIS地理信息系统的Python插件开发，集成到了一个成熟的、跨平台的、自由且开源的地理空间数据分析软件生态系统中。EnMAP-Box提供了高级功能来可视化和处理高光谱、多光谱以及多时相遥感数据，它实现了新颖的光谱库概念，并提供了对不同环境研究领域已发布算法的便捷访问。该工具在过去已被广泛使用，随着2022年首批业务化EnMAP数据的发布，如今可以充分发挥其潜力。


**代码元数据**

| 名称 | 值 |
| --- | --- |
| 当前代码版本 | 3.12.1 |
| 此代码版本所用代码/仓库的永久链接 | <https://github.com/ElsevierSoftwareX/SOFTX-D-23-00217> |
| 可复现版本的永久链接 | <https://plugins.qgis.org/plugins/enmapboxplugin/version/3.12.1/download/> |
| 法律代码许可 | GNU GPL-3 |
| 使用的代码版本控制系统 | git |
| 使用的软件代码语言、工具和服务 | Python |
| 编译要求、运行环境与依赖项 | 操作系统：Windows、macOS、Linux；必需项：PyQGIS、GDAL、NumPy、PyQtGraph（通过QGIS/EnMAP-Box源代码安装）；可选项：Scikit-Learn、SciPy、Matplotlib、astropy、opengl、numba |
| 开发者文档/手册链接（如有） | <https://enmap-box.readthedocs.io> |
| 问题支持邮箱 | enmapbox@enmap.org |

## 1. 动机与意义

星载成像光谱任务，如环境制图与分析计划（EnMAP）[1,2]、PRISMA（PRISMA）[3]，以及即将到来的哥白尼高光谱成像环境任务（CHIME）[4]和NASA的地表生物与地质计划（SBG）[5]，旨在比多光谱宽带传感器更详细地表征地球环境。由成像光谱传感器生成的具有200-300个光谱波段的高光谱栅格图像，描述了地球的反射率，通常涵盖从紫光到短波红外（400-2500 nm）。这类数据集能够高精度地识别和区分明显且光谱上狭窄的吸收特征[6–8]。

例如，成像光谱数据用于绘制矿藏和土壤属性图[9,10]；区分详细的植被类型和变量[11–16]；描述土地覆盖[17,18]以及水生生态系统[19,20]。此外，重复的卫星成像光谱数据采集将能够以前所未有的细节分析光谱模式及其潜在过程的时序变化[21]。

* 通讯作者。
电子邮件地址：<benjamin.jakimow@geo.hu-berlin.de> (Benjamin Jakimow)。

<https://doi.org/10.1016/j.softx.2023.101507>

地理信息系统（GIS），如自由开源软件（FOSS）QGIS [22]，允许可视化、探索和分析遥感数据，并将分析与其他数据源和格式相结合，例如栅格和矢量地图、与野外调查活动相关的数据或社区数据集如OpenStreetMap [23]。包括地理空间数据抽象库（GDAL）[24]、其Python API（PyQGIS）和插件系统在内的QGIS环境，便于在QGIS环境中进行遥感图像分析工作流。因此，已经开发了多种专注于遥感数据可视化和分析的QGIS插件[25–28]。

在QGIS中处理和分析成像光谱数据集面临着特定的挑战。用户面对的是具有数百个波段、数据量大且波段间高度相关的栅格图像。QGIS缺乏专有且主要为商业的专业软件（如ENVI [29]）所具有的功能，例如传感器特定的属性（如波段波长）或光谱库的集成。

## 2. 软件描述

### 2.1. 软件架构

EnMAP-Box是QGIS的Python插件，根据GNU GPL-3许可证[32]分发。与QGIS一样，EnMAP-Box是跨平台的，可在多种操作系统（Windows、macOS和Linux）上运行。新版本会上传到QGIS插件仓库<sup>1</sup>，用户可以从中通过QGIS插件对话框安装或更新。

EnMAP-Box由三个主要部分组成（图1）：（i）主图形用户界面（GUI），用于在多个视图中可视化数据源2.2.1；（ii）EnMAP-Box处理提供器，向QGIS处理框架添加了超过150种算法2.2.2；以及（iii）在遥感领域通用及特定用途的各种应用程序2.2.4。

EnMAP-Box使用Qt [33]、QGIS、GDAL和numpy [34]的Python API，这些是标准QGIS安装的一部分。嵌入式库如qgispluginsupport<sup>2</sup>和PyQtGraph [35]允许EnMAP-Box在QGIS中运行，实现基本的数据可视化而无需额外的安装步骤。然而，EnMAP-Box的若干组件依赖于其他Python包。例如，scikit-learn [36]和SciPy [37]对于许多与机器学习和统计数据分析相关的处理算法2.2.2至关重要。

图2. EnMAP-Box主图形用户界面：（a）数据源面板；（b）数据视图面板，包含每个地图视图的图层树，此处地图视图显示（c）EnMAP和（d）高分辨率正射影像；激活的光标位置地图工具（e）用于提取光谱剖面；（f）栅格图层样式面板，可快速选择合适的波段组合；（g）光谱库视图，包含光谱剖面图、（h）绘图设置和（i）属性表。

### 2.2. 软件功能

#### 2.2.1. 图形用户界面

EnMAP-Box主GUI是一个带有菜单栏、工具栏、中央*数据视图区域*和可附加到其外部的面板的应用程序窗口（图2）。与QGIS将附加地图和表格安排在中央地图周围的面板不同，EnMAP-Box*数据视图*（如地图视图、属性表视图和光谱库视图）可以任意排列，甚至可以嵌套为垂直、水平或标签页布局。这些数据视图布局可以放置在额外的屏幕上，例如当需要并排解释来自不同传感器的卫星观测数据时。

数据源面板列出了可以通过上下文菜单操作或拖放可视化到数据视图中的数据源。其上下文菜单提供了快捷方式，例如，直接将带有波段信息的栅格源可视化为“真彩色”或“彩色红外”波段组合。

数据视图面板允许修改数据视图，例如显示、隐藏、重命名或关闭它们，或修改栅格和矢量图层。与QGIS不同，数据视图面板显示每个地图的图层树，并允许通过拖放在不同地图之间复制或移动图层。地图可以通过空间范围、比例尺或两者链接起来，以方便视觉比较。

栅格图层样式面板评估栅格元数据，提供快捷方式以优化栅格图层的可视化，突出感兴趣的光谱特性。例如，用户可以选择与感兴趣光谱特征相关的已知波段组合。不同栅格图层的波段组合可以链接起来，以便始终显示光谱上相似的波段组合，尽管传感器特性可能不同。

工具栏提供了常用的地图工具，例如缩放、平移或操作矢量数据。与QGIS中这些地图工具仅适用于中央地图画布不同，EnMAP-Box的地图工具适用于所有地图。使用光标位置地图工具进行鼠标左键点击会触发一个信号<sup>3</sup>，提供点击的光标坐标。应用程序可以利用此信息，例如更新十字准线位置、从栅格源收集光谱剖面，或显示光标位置处的矢量图层属性。

#### 2.2.2. 处理算法

EnMAP-Box向QGIS处理框架（Graser and Olaya 2015）添加了超过150个QGIS处理算法（QPA，图1）。其范围从通用任务（如文件类型转换）到应用和传感器特定的用途。EnMAP-Box QPA为底层库（如scikit-learn的分类和回归方法）的算法提供了易于使用的接口，允许它们使用栅格和矢量数据运行。自动生成的GUI允许用户编辑所有底层scikit-learn算法的参数，在保持GUI简单的同时提供高度的灵活性。

遥感产品通常以文件夹形式提供，其中波段数据和元数据存储在单独的文件中。EnMAP-Box提供了传感器特定的QPA，如“Import EnMAP L2 product”，用于读取这些文件结构并生成虚拟栅格图像<sup>5</sup>（VRT），即几KB的文本文件。VRT根据GDAL数据模型<sup>5</sup>提供多波段栅格图像形式的数据和元数据访问。然后，波段波长和波长单位等光谱元数据可以由GDAL例程读取，就像读取ENVI头文件格式<sup>6</sup>的栅格图像一样，这是成像光谱中栅格元数据的“事实”标准。若干EnMAP-Box例程会评估光谱元数据，例如自动

<sup>3</sup> <https://doc.qt.io/qt-5/signalsandslots.html>
<sup>4</sup> <https://gdal.org/drivers/raster/vrt.html>
<sup>5</sup> <https://gdal.org/user/raster_data_model.html>
<sup>6</sup> <https://www.l3harrisgeospatial.com/docs/enviheaderfiles.html>



## SoftwareX 23 (2023) 101507

Benjamin Jakimow, Andreas Janz, Fabian Thiel 等人。

### 表 1
JavaScript 对象表示法 (JSON) 光谱剖面示例。

| JSON | 描述 |
| :--- | :--- |
| { "y": [0.1011,0.1018,...,0.1080] } | 光谱剖面最简单的定义仅描述 y 值。 |
| { "bbl": [1,1,...,1], "x": [418.24,423.874,...,2445.53], "xUnit": "nanometers", "y": [0.1011,0.1018,...,0.1080] } | 光谱值 (y)、波段波长 (x)、波长单位 (xUnit) 允许在相同图中比较来自不同传感器的剖面。一个乘数坏波段列表 (bbl) 可以排除有噪声的波段。 |
| { "x": [1984.326,1984.408,...], "xUnit": "decimal year", "y": [null,7724,...,6823] } | 植被指数的时间剖面。时间戳以十进制年值表示。剖面值可以包含数据缺失 (null)。 |

### 表 2
EnMAP-box 主要应用示例。

| 应用 | 备注 |
| :--- | :--- |
| 基于回归的分解、植物水分反演 (PWR)、光谱积分分析 (ASI)、植被处理器 | [42], [43], [44]，基于辐射传输模型 (RTM) 的机器学习回归算法训练 [45]。 |
| 植被反射率模型交互式可视化 (IVVRM) | [46] |
| 交互式红边拐点 (iREIP) | [47] |
| 植被指数工具箱和光谱指数创建器 | [47] |
| EnMAP 土壤制图 (EnSoMap) | [48] |
| EnMAP 地质制图 (EnGeoMap) | [49] |
| 遥感时间序列查看器 | [26] |
| GEE 时间序列浏览器 | [28] |
| 散点图 | 交互式散点图。 |
| OLCI 神经网络群 (ONNS) | 海洋颜色分析 [50]。 |
| OC-PFT | 从卫星或原位叶绿素-a (Chl-a) 测量中反演浮游植物功能类型 (PFTs) [51]。 |
| 图像立方体 | 使用 OpenGL 对栅格图像进行交互式 3D 可视化。 |
| 栅格计算 | 使用 Python 代码对栅格和（栅格化的）矢量图层数据进行增强数学计算。 |
| 分类工作流 | 结合工作流，使用 scikit-learn 分类器拟合和应用分类模型。 |
| 回归工作流 | 结合工作流，使用 scikit-learn 回归器拟合和应用回归模型。 |

定位与用于计算植被指数的光谱区域相关的栅格波段。

QPAs 可以从处理工具箱面板、Python 代码和命令行界面启动。QGIS 模型构建器允许将它们集成到大型工作流中，这些工作流也可能使用来自其他库的 QPAs，例如 GRASS [38] 或 SAGA [39]。

#### 2.2.3. 光谱库

光谱库是包含元数据的光谱剖面集合，例如被测表面的属性和传感器配置。光谱剖面通常在实验室中测量，或使用便携式光谱仪在野外测量，但也可以从机载或卫星 IS 数据的像素中推导出来。光谱库是许多遥感工作流的重要参考，例如校准传感器产品、运行大气校正或训练分类模型。

EnMAP-Box 使用 QGIS 矢量图层模型实现光谱库。单个光谱剖面被编码为 JSON 字符串（表 1），存储在文本、JSON 或 BLOB 属性字段中。与传统 CSV 文件或 ENVI 光谱库格式 [40] 相比，这种方法具有以下优点：(i) 光谱剖面可以由任意数量的属性描述，可以使用通用 SQL 表达式进行搜索。它们可以表达多对多关系，例如，白色参考的辐射剖面和相关的地面测量可以保存在同一矢量图层要素中。(ii) 所有属性都保存在指定的数据类型中，并可以指定额外的约束，提供结构完整性。这可以防止错误的输入，例如确保“矿物”名称必须存在于第二个表中（外键关系）。(iii) 空间信息可以根据 OGC 简单要素访问规范 [41] 进行搜索，即野外测量位置的点坐标。(iv) 光谱库可以使用数据格式无关的后端实现，例如内存中、本地文件格式（Geopackage、GeoJSON 或 ESRI Shapefiles）或使用像 PostgreSQL/PostGIS 这样的数据库管理系统。为方便起见，光谱库可以从“传统”格式（如 CSV 规范或 ENVI 光谱库格式）导入和导出。

QgsExpressions<sup>7</sup>。这提供了极大的灵活性，可以根据个人属性值在图中区分剖面，例如使用不同的线条和颜色。

便捷功能有助于读取和修改光谱剖面数据，例如使用 QGIS 字段计算器。此外，光谱处理对话框（图 3）使用与处理栅格图像相同的 QPAs 来处理剖面：首先，矢量属性被转换为栅格图像，然后可以作为 QPA 的输入。最终的 QPA 栅格输出被转换回光谱库的新或现有矢量属性。这种方法允许在 QGIS 模型构建器中指定工作流，并在将其应用于计算成本高昂的更大图像之前，在示例光谱库上进行测试。类似地，分类或回归模型可以基于来自光谱库的输入进行训练。

#### 2.2.4. 研究应用

增强 EnMAP-Box 的一种简单方法是实现 EnMAP-Box 应用程序。这些应用程序在 EnMAP-Box 启动时加载，可以轻松集成到主 GUI 中，例如通过向上下文菜单添加按钮来启动应用程序，也可以集成到 QGIS GUI 小部件中，如图层属性对话框。如果出现错误，例如由于缺少包依赖项，EnMAP-Box 应用程序初始化失败不会阻碍其他应用程序的启动。

一些应用程序提供了大型且独特的功能集（表 2），针对特定研究背景进行定制，并通常在单独的出版物中描述。像 VRT Raster Builder、EO Time Series Explorer [26] 和 GEE Time Series Manager [28] 这样的应用程序已作为独立的 QGIS 插件发布。将它们集成到 EnMAP-Box 中增加了与 EnMAP-Box 环境中处理的数据源进行交互的额外功能。

<sup>7</sup> https://api.qgis.org/api/classQgsExpression.html

---

![](img/cb28d3e73f6cc7b787aa1af00f32e3b4_4_0.png)

图 4. 使用 (a) QGIS 处理框架 GUI、(b) Python 和 (c) 命令行接口，将 EnMAP 数据集重采样至 Sentinel-2 MSI 的光谱特性。

```python
from qgis import processing

path_enmap = 'EnMAP.tif'
path_sentinel2 = 'Sentinel2.tif'
result = processing.run('enmapbox:SpectralResamplingToSentinel2Msi',
                       {'raster': path_enmap,
                        'outputResampledRaster': path_sentinel2})
```

```bash
$ qgis_process run enmapbox:SpectralResamplingToSentinel2Msi \
    --raster='EnMAP.tif' \
    --outputResampledRaster='Sentinel2.tif'
```

---

## 3. 示例

### 3.1. 文档

HYPERedu [52] YouTube 频道提供了演示 EnMAP-Box 使用的屏幕录像。例如，如何在 EnMAP-Box 中加载和比较来自两个不同来源的图像数据。

图 4 展示了如何从图形用户界面、Python 和命令行界面使用 EnMAP-Box 处理算法。

有关 EnMAP 产品及其下载方式的描述，请访问 https://www.enmap.org/data_access/。

### 3.2. 可视化基准测试

交互式图像解释需要在不同缩放级别下流畅地可视化栅格数据。通过使用 QGIS API 渲染栅格图像，EnMAP-Box 受益于诸如内部数据缓存和图像金字塔 [53] 等方法，这些方法旨在减少耗时的数据读取，同时保持较低的机器内存要求。为了展示 EnMAP-Box 渲染栅格数据通常需要多长时间，我们进行了一次基准测试，测量了渲染随机选择的 3 个栅格波段和具有不同范围的空间子集所需的时间。我们比较了不同文件大小和格式的栅格源的渲染时间，特别是那些可以从 EnMAP 数据门户下载的 EnMAP 数据格式：具有波段、行或像素交错的 ENVI 格式、具有波段交错的 GeoTIFF 和 JPEG2000。

此外，我们测试了使用图像金字塔的可视化加速。金字塔使用 QGIS 生成，并存储在外部 sidecar 文件 (*.ovr) 中，未压缩。基准测试在配备 16 GB 内存的 Intel Core i7-2600 3.4 GHz PC、Windows 11 (64 位) 和 QGIS 3.32 上运行。所有栅格文件均从网络区域存储访问。

渲染在全屏模式下的 EnMAP-Box 中进行，地图区域为 1699 x 1045 像素。各个 EnMAP 场景始终可以流畅可视化，通常只需要不到 0.5 秒。图 5 显示了组合 13 个 EnMAP 瓦片的 4678 x 13021 像素的较大虚拟栅格 (VRT) 镶嵌图的渲染时间。在较小的地图比例尺和较大的像素子集上，交互式可视化明显受益于波段顺序交错，而像素交错图像的渲染时间最慢。使用图像金字塔的概览图 (VRT+OVR) 克服了这个问题，并保持可视化流畅。在较大的像素子集上，由于使用缓存数据的概率增加，它变得更快。另一方面，未压缩的概览图需要更多的磁盘空间，对于 VRT 而言，增加幅度为 +106%（未压缩的 ENVI 源）至 +306%（JPEG2000 压缩源）。基准测试的更多详细信息在补充材料中提供。

---

## 4. 影响

EnMAP-Box 作为免费和开源软件提供，无需注册，因此限制了有关其使用的精确信息。自 EnMAP-Box 于 2019 年 3 月首次上传到 QGIS 插件仓库以来，它已被下载 30,574 次。这些数字表明，在 2022 年首次获得 EnMAP 数据之前，EnMAP-Box 已经受到了 IS 社区的好评。

通过使用不同的科学出版物搜索平台 [54–58]，我们确定了 522 篇提及“EnMAP-Box”或其变体（如“EnMAP-Toolbox”）的出版物和会议贡献（图 6）。其中 276 篇自 2019 年以来发表，当时第一个 EnMAP-Box 3 在 QGIS 插件仓库中发布。在这些出版物中，使用了 EnMAP-Box 或其算法之一，涵盖了 IS 应用的全部范围，例如矿物填图 [59,60]、植被和植被变化分析 [61–63] 或估计海草碳储量 [64]。

EnMAP-Box 也在几所大学的遥感教育中使用，例如慕尼黑大学、波茨坦大学和特里尔大学（德国）、布鲁塞尔自由大学和鲁汶大学（比利时）以及巴塞罗那自治大学（西班牙），以及 HYPERedu 电子学习计划 [52]。像 GAF AG 这样的公司使用 EnMAP-Box 作为内部应用程序的平台 [65]。

---

## 5. 结论

EnMAP-Box 是一个用于 QGIS 的 Python 插件，它将成像光谱学 (IS) 领域的最新方法集成到 QGIS 图形用户界面和 QGIS 用户社区所熟知的工作流概念中。它通过利用 IS 数据的功能增强了 QGIS，并面向有和无编程经验的用户。鉴于第一批 EnMAP 数据自 2022 年 11 月起向 IS 社区开放，可以预期 EnMAP-Box 对未来研究和应用的重要性将显著增加。

---

## 利益冲突声明

作者声明他们没有已知的可能影响本文报告工作的竞争性经济利益或个人关系。

---

## 数据可用性

数据将根据要求提供。

---

## 致谢

我们感谢 EnMAP-Box 项目的众多支持者，特别是 Henrike Dierkes、Matthias Wocher、Tobias Hank、Daniel Scheffler、Saskia Förster 和 Agustin Lobo。EnMAP-Box 由作者在波茨坦亥姆霍兹中心 GFZ 的合同下开发，是 EnMAP 核心科学团队活动的一部分。该开发由德国航天中心 (DLR) 使用德国联邦经济和气候行动部 (BMWK; 资助号 50EE1923) 的资源资助。

---

## 附录 A. 补充数据

与本文相关的补充材料可在 https://doi.org/10.1016/j.softx.2023.101507 在线找到。

<sup>8</sup> https://plugins.qgis.org/plugins/vrtbuilderplugin/
<sup>9</sup> https://www.youtube.com/@HYPERedu_GFZ
<sup>10</sup> https://www.youtube.com/watch?v=3lFQ5zXl2Rw
<sup>11</sup> EnMAP 数据访问门户 https://planning.enmap.org/



![](img/cb28d3e73f6cc7b787aa1af00f32e3b4_6_0.png)

图 5. 可视化包含13次EnMAP观测的虚拟栅格（VRT）镶嵌图中随机3波段组合所需的处理时间，展示了不同文件格式和附加图像金字塔（VRT+OVR）的效果。

![](img/cb28d3e73f6cc7b787aa1af00f32e3b4_6_1.png)

图 6. 引用“EnMAP-Box”或“EnMAP-Toolbox”的科学文章和会议论文数量。注意，谷歌学术使用的是全文搜索。

## 参考文献

[1] Guanter L, Kaufmann H, Segl K, Foerster S, Rogass C, Chabrillat S, et al. The EnMAP spaceborne imaging spectroscopy mission for earth observation. Remote Sens 2015;7(7):8830–57. http://dx.doi.org/10.3390/rs70708830.

[2] Storch T, Honold H-P, Chabrillat S, Habermeyer M, Tucker P, Brell M, et al. The EnMAP imaging spectroscopy mission towards operations. Remote Sens Environ 2023;294:113632. http://dx.doi.org/10.1016/j.rse.2023.113632.

[3] Cogliati S, Sarti F, Chiarantini L, Cosi M, Lorusso R, Lopinto E, et al. The PRISMA imaging spectroscopy mission: overview and first performance analysis. Remote Sens Environ 2021;262:112499. http://dx.doi.org/10.1016/j.rse.2021.112499.

[4] Nieke J, Rast M. Status: Copernicus hyperspectral imaging mission for the environment (CHIME). In: IGARSS 2019 - 2019 IEEE international geoscience and remote sensing symposium. Yokohama, Japan: IEEE; 2019, p. 4609–11. http://dx.doi.org/10.1109/IGARSS.2019.8899807.

[5] Cawse-Nicholson K, Townsend PA, Schimel D, Assiri AM, Blake PL, Buongiorno MF, et al. NASA’s surface biology and geology designated observable: A perspective on surface imaging algorithms. Remote Sens Environ 2021;257:112349. http://dx.doi.org/10.1016/j.rse.2021.112349.

[6] Clark RN, King TVV, Klejwa M, Swayze GA, Vego N. High spectral resolution reflectance spectroscopy of minerals. J Geophys Res 1990;95(B8):12653. http://dx.doi.org/10.1029/JB095iB08p12653.

[7] Mark H. Chemometrics in near-infrared spectroscopy. Anal Chim Acta 1989;223:75–93. http://dx.doi.org/10.1016/S0003-2670(00)84075-1.

[8] van der Meer F. Analysis of spectral absorption features in hyperspectral imagery. Int J Appl Earth Obs Geoinf 2004;5(1):55–68. http://dx.doi.org/10.1016/j.jag.2003.09.001.

[9] Chabrillat S, Ben-Dor E, Cierniewski J, Gomez C, Schmid T, van Wesemael B. Imaging spectroscopy for soil mapping and monitoring. Surv Geophys 2019;40(3):361–99. http://dx.doi.org/10.1007/s10712-019-09524-0.

[10] Yu H, Kong B, Wang Q, Liu X, Liu X. Hyperspectral remote sensing applications in soil: a review. In: Hyperspectral remote sensing. Elsevier; 2020, p. 269–91. http://dx.doi.org/10.1016/B978-0-10-102894-0.00011-5.

[11] Buchhorn M, Walker D, Heim B, Raynolds M, Epstein H, Schwieder M. Ground-based hyperspectral characterization of alaska tundra vegetation along environmental gradients. Remote Sens 2013;5(8):3971–4005. http://dx.doi.org/10.3390/rs5083971.

[12] Féret J-B, Berger K, de Boissieu F, Malenovský Z. PROSPECT-PRO for estimating content of nitrogen-containing leaf proteins and other carbon-based constituents. Remote Sens Environ 2021;252:112173. http://dx.doi.org/10.1016/j.rse.2020.112173.

[13] Hennessy A, Clarke K, Lewis M. Hyperspectral classification of plants: A review of waveband selection generalisability. Remote Sens 2020;12(1):113. http://dx.doi.org/10.3390/rs12010113.

[14] Marcinkowska-Ochtyra A, Zagajewski B, Ochtyra A, Jarocińska A, Wojtuń B, Rogass C, et al. Subalpine and alpine vegetation classification based on hyperspectral APEX and simulated EnMAP images. Int J Remote Sens 2017;38(7):1839–64. http://dx.doi.org/10.1080/01431161.2016.1274447.

[15] Okujeni A, Jancic C, Cooper P, Frantz D, Hostert P, Clark M, et al. Multi-season unmixing of vegetation class fractions across diverse California ecoregions using simulated spaceborne imaging spectroscopy data. Remote Sens Environ 2021;264:112558. http://dx.doi.org/10.1016/j.rse.2021.112558.

[16] Verrelst J, Malenovský Z, Van der Tol C, Camps-Valls G, Gastellu-Etchegorry J-P, Lewis P, et al. Quantifying vegetation biophysical variables from imaging spectroscopy data: A review on retrieval methods. Surv Geophys 2019;40(3):589–629. http://dx.doi.org/10.1007/s10712-018-9478-y.

[17] Clark ML. Comparison of simulated hyperspectral HySpIRI and multispectral Landsat 8 and Sentinel-2 imagery for multi-seasonal, regional land-cover mapping. Remote Sens Environ 2017;200:311–25. http://dx.doi.org/10.1016/j.rse.2017.08.028.

[18] Kuras A, Brell M, Rizzi J, Burud I. Hyperspectral and lidar data applied to the urban land cover machine learning and neural-network-based classification: A review. Remote Sens 2021;13(17):3393. http://dx.doi.org/10.3390/rs13173393.

[19] Bracher A, Vountas M, Dinter T, Burrows JP, Röttgers R, Peeken I. Quantitative observation of cyanobacteria and diatoms from space using PhytoDOAS on SCIAMACHY data. Biogeosciences 2009;6(5):751–64. http://dx.doi.org/10.5194/bg-6-751-2009.

[20] Isada T, Hirawake T, Kobayashi T, Nosaka Y, Natsuike M, Imai I, et al. Hyperspectral optical discrimination of phytoplankton community structure in Funka Bay and its implications for ocean color remote sensing of diatoms. Remote Sens Environ 2015;159:134–51. http://dx.doi.org/10.1016/j.rse.2014.12.006.

[21] Liu S, Marinelli D, Bruzzone L, Bovolo F. A review of change detection in multitemporal hyperspectral images: Current techniques, applications, and challenges. IEEE Geosci Remote Sens Mag 2019;7(2):140–58. http://dx.doi.org/10.1109/MGRS.2019.2898520.

[22] QGIS Development Team. QGIS Geographic Information System. 2013, QGIS Association. URL: https://www.qgis.org.

[23] OSM. OpenStreetMap website. 2023, URL: https://www.openstreetmap.org.

[24] GDAL/OGR contributors. GDAL/OGR geospatial data abstraction software library. 2022, http://dx.doi.org/10.5281/zenodo.5884351, Open Source Geospatial Foundation. URL: https://gdal.org.

[25] Congedo L. Semi-automatic classification plugin: A Python tool for the download and processing of remote sensing images in QGIS. J Open Source Softw 2021;6(64):3172. http://dx.doi.org/10.21105/joss.03172.

[26] Jakimow B, van der Linden S, Thiel F, Frantz D, Hostert P. Visualizing and labeling dense multi-sensor earth observation time series: The EO time series viewer. Environ Model Softw 2020;125:104631. http://dx.doi.org/10.1016/j.envsoft.2020.104631.

[27] Karasiak N. Dzetsaka : classification tool. 2016, http://dx.doi.org/10.5281/zenodo.2552284, URL: https://github.com/nkarasiak/dzetsaka.

[28] Rufin P, Rabe N, Lil H, Hostert P. GEE Timeseries Explorer for QGIS – Instant Access to Petabytes of Earth Observation Data. Int Arch Photogramm Remote Sens Spatial Inf Sci 2021;XLIII-W4/W2-2021:155–8. http://dx.doi.org/10.5194/isprs-archives-XLIII-W4-W2-2021-155-2021.

[37] Virtanen P, Gommers R, Oliphant TE, Haberland M, Reddy T, Cournapeau D, et al. SciPy 1.0: fundamental algorithms for scientific computing in Python. Nature Methods 2020;17(3):261–72. http://dx.doi.org/10.1038/s41592-019-0686-2.

[38] GRASS Development Team. Geographic resources analysis support system (GRASS) software. USA: Open Source Geospatial Foundation; 2022, URL: https://grass.osgeo.org.

[39] Conrad O, Bechtel B, Bock M, Dietrich H, Fischer E, Gerlitz L, et al. System for automated geoscientific analyses (SAGA) v. 2.1.4. Geosci Model Dev 2015;8(7):1991–2007. http://dx.doi.org/10.5194/gmd-8-1991-2015.

[40] NV5 Geospatial Solutions. ENVI spectral libraries. 2023, URL: https://www.nv5geospatialsoftware.com/docs/spectrallibraries.html.

[41] OGC. OpenGIS® implementation standard for geographic information - Simple feature access - Part 1: Common architecture. 2010, Open Geospatial Consortium Inc. URL: http://www.opengis.net/doc/is/sfa/1.2.1.

[42] Okujeni A, van der Linden S, Suess S, Hostert P. Ensemble learning from synthetically mixed training data for quantifying urban land cover with support vector regression. IEEE J Sel Top Appl Earth Obs Remote Sens 2017;10(4):1640–50. http://dx.doi.org/10.1109/JSTARS.2016.2634859.

[43] Wochnik K, Berger K, Danner M, Mauser W, Hank T. Physically-based retrieval of canopy equivalent water thickness using hyperspectral data. Remote Sens 2018;10(12):1924. http://dx.doi.org/10.3390/rs10121924.

[44] Wochnik M, Berger K, Danner M, Mauser W, Hank T. RTM-based dynamic absorption integrals for the retrieval of biochemical vegetation traits. Int J Appl Earth Obs Geoinf 2020;93:102219. http://dx.doi.org/10.1016/j.jag.2020.102219.

[45] Danner M, Berger K, Wochnik M, Mauser W, Hank T. Efficient RTM-based training of machine learning regression algorithms to quantify biophysical & biochemical traits of agricultural crops. ISPRS J Photogramm Remote Sens 2021;173:278–96. http://dx.doi.org/10.1016/j.isprsjprs.2021.01.017.

[46] Danner M, Wochnik M, Berger K, Mauser W, Hank T. Developing a sandbox environment for prosail, suitable for education and research. In: 2018 IEEE international geoscience and remote sensing symposium. 2018, p. 783–6. http://dx.doi.org/10.1109/IGARSS.2018.8519378.

[47] Hank T, Berger K, Wochnik M, Danner M, Mauser W. Introducing the potential of the EnMAP-box for agricultural applications using desis and prisma data. In: 2021 IEEE international geoscience and remote sensing symposium. 2021, p. 467–70. http://dx.doi.org/10.1109/IGARSS47720.2021.9554729.

[48] Mieli C, Chabrillat S, Rogass C, Boesche NK, Guillaso S, Foerster S, et al. Enogeomap and ensomap: Software interfaces for mineral and soil mapping under development in the frame of the enmap mission. In: 2018 IEEE international geoscience and remote sensing symposium. 2018, p. 8369–72. http://dx.doi.org/10.1109/IGARSS.2018.8517902.

[49] Mieli C, Rogass C, Boesche N, Segl K, Altenberger U. EnGeoMAP 2.0—Automated hyperspectral mineral identification for the German EnMAP space mission. Remote Sens 2016;8(2):127. http://dx.doi.org/10.3390/rs8020127.

[50] Hieronymi M, Müller D, Doerffler R. The OLCI neural network swarm (ONNS): A bio-geo-optical algorithm for open ocean and coastal waters. Front Mar Sci 2017;4:140. http://dx.doi.org/10.3389/fmars.2017.00140.

[61] Borges J, Higginbottom TP, Cain B, Gadiye DE, Kisingo A, Jones M, 等. Landsat 时间序列揭示了坦桑尼亚恩戈罗恩戈罗保护区的森林损失和木本植物侵占。刊于：Disney M, Levick S, 编辑. 遥感生态与保护 2022;8(6):808–26. http://dx.doi.org/10.1002/rse2.277.

[62] Leitão PJ, Schwieder M, Pedroni F, Sanchez M, Pinto JRR, Maracahipes L, 等. 利用星载高光谱数据绘制木本植物群落演替图——以塞拉多地区为例。刊于：Nagendra H, Horning N, 编辑. 遥感生态与保护 2019;5(1):107–15. http://dx.doi.org/10.1002/rse2.91.

[63] Stanimirova R, Graesser J, Olofsson P, Friedl MA. 21世纪阿根廷、巴拉圭和乌拉圭植被覆盖的广泛变化。遥感环境 2022;282:113277. http://dx.doi.org/10.1016/j.rse.2022.113277.

[64] Wicaksono P, Maishella A, Arjasakusuma S, Lazuardi W, Harahap SD. 评估WorldView-2影像用于绘制斑块状和连续海草草甸中地上海草碳储量地图的适用性。国际遥感杂志 2022;43(8):2915–41. http://dx.doi.org/10.1080/01431161.2022.2074809.

[65] Fourie C, Sybrand JM, Ramminge G. 一个面向资源受限环境、用于绘制热带干旱和湿润森林区域树木覆盖密度的自足操作系统（海报）。刊于：欧洲航天局地球观测峰会。 2022.
