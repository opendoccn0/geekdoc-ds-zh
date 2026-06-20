 
 ![](img/9781718502673.jpg)

![Image](img/9781718502673.jpg)

# 面向科学家的 Python 工具

## Anaconda、JupyterLab 及 Python 科学库入门

### 作者：Lee Vaughan

![image](img/pub.jpg)

San Francisco

**PYTHON TOOLS FOR SCIENTISTS.** 版权所有 © 2023 Lee Vaughan。

保留所有权利。未经版权所有者和出版商事先书面许可，不得以任何形式或任何方式复制或传播本作品的任何部分，无论是电子方式还是机械方式，包括影印、录音，或通过任何信息存储或检索系统。

首次印刷

26 25 24 23 22     1 2 3 4 5

ISBN-13: 978-1-7185-0266-6 (印刷版)

ISBN-13: 978-1-7185-0267-3 (电子书)

出版商：William Pollock

执行编辑：Jill Franklin

生产经理：Sabrina Plomitallo-González

生产编辑：Katrina Horlbeck Olsen

发展编辑：Frances Saux

封面插画师：Gina Redman

内页设计：Octopod Studios

技术审校：John Mayhew

生产服务：Octal Publishing, LLC

如需了解分销、批量销售、企业销售或翻译事宜，请直接联系 No Starch Press, Inc.：info@nostarch.com 或：

No Starch Press, Inc.

245 8th Street, San Francisco, CA 94103

电话：1.415.863.9900

[www.nostarch.com](http://www.nostarch.com)

国会图书馆控制号：2022942882

No Starch Press 和 No Starch Press 标志是 No Starch Press, Inc. 的注册商标。此处提及的其他产品和公司名称可能是其各自所有者的商标。我们没有在每次出现商标名称时都使用商标符号，而是仅以编辑方式使用这些名称，以维护商标所有者的利益，无意侵犯其商标权。

本书中的信息按"原样"分发，不附带任何担保。尽管我们在准备本作品时已采取一切预防措施，但作者和 No Starch Press, Inc. 对因本书所含信息直接或间接导致或据称导致的任何损失或损害，不对任何个人或实体承担任何责任。

本书献给全球开源软件开发者大军。我对你们的辛勤工作及其产生的不可估量的价值深表感谢。

## 关于作者

Lee Vaughan 是一位程序员、教育工作者，著有 `Impractical Python Projects`（No Starch Press，2019）和 `Real-World Python`（No Starch Press，2021）。在埃克森美孚担任高管级科学家期间，他构建并审核计算机模型，开发和测试软件，培训地球科学家和工程师。他的著作致力于帮助自学者培养和提升 Python 技能，并从中获得乐趣！

## 关于技术审校

John Mayhew 是一位地球科学家，在数学、数据分析和科学计算方面拥有丰富背景。他是非营利组织 Land of Jershon 的联合创始人，目前在该组织董事会任职并担任首席执行官。他还创立了慈善捐赠顾问机构 East Gate Advocates，旨在为捐赠者与非营利项目搭建桥梁。

## 简明目录

致谢

引言

第一部分：搭建科学编程环境

第 1 章：安装并启动 Anaconda

第 2 章：使用 Conda 环境保持有序

第 3 章：在 Jupyter Qt 控制台中进行简单脚本编写

第 4 章：使用 Spyder 进行严肃脚本编写

第 5 章：Jupyter Notebook：计算研究的交互式日志

第 6 章：JupyterLab：你的科学中心

第二部分：Python 入门

第 7 章：整数、浮点数和字符串

第 8 章：变量

第 9 章：容器数据类型

第 10 章：流程控制

第 11 章：函数和模块

第 12 章：文件和文件夹

第 13 章：面向对象编程

第 14 章：记录你的工作

第三部分：Anaconda 生态系统

第 15 章：科学库

第 16 章： Visualisation 库、科学可视化库和仪表板库

第 17 章：地理可视化库

第四部分：核心库

第 18 章：NumPy：数值 Python

第 19 章：揭秘 Matplotlib

第 20 章：pandas、seaborn 和 scikit-learn

第 21 章：使用 Python 和 pandas 管理日期和时间

附录："检验你的知识"挑战答案

索引

引言

为什么选择 Python？

本书导航

第一部分：搭建科学编程环境

第二部分：Python 入门

第三部分：Anaconda 生态系统

第四部分：核心库

附录

更新与勘误

撰写评论

第一部分：搭建科学编程环境

1 安装并启动 ANACONDA

关于 Anaconda

在 Windows 上安装 Anaconda

在 macOS 上安装 Anaconda

在 Linux 上安装 Anaconda

认识 Anaconda Navigator

启动 Navigator

主页选项卡

环境选项卡

学习选项卡

社区选项卡

文件菜单

小结

2 使用 CONDA 环境保持有序

理解 Conda 环境

使用 Navigator 管理 Conda 环境

启动 Navigator

创建新环境

管理软件包

复制环境

备份环境

删除环境

使用命令行界面管理 Conda 环境

启动命令行界面

创建新环境

指定环境位置

管理软件包

复制和共享环境

恢复环境

删除环境

清理软件包缓存

小结

3 在 JUPYTER QT 控制台中进行简单脚本编写

安装 seaborn

使用 Navigator 安装并启动 Jupyter Qt 控制台

使用 CLI 安装并启动 Jupyter Qt 控制台

Qt 控制台控件

选择语法样式

使用键盘快捷键

使用标签页和内核

打印和保存

多行编辑


 
 摘要

# 4 使用 Spyder 进行严肃脚本编写

使用 Anaconda Navigator 安装和启动 Spyder

使用 CLI 安装和启动 Spyder

从“开始”菜单启动 Spyder

配置 Spyder 界面

在 Spyder 中使用环境与包

朴素方法

模块化方法

使用项目文件和文件夹

在新目录中创建项目

在现有目录中创建项目

使用项目窗格

帮助窗格

IPython 控制台

使用控制台进行输出和绘图

在控制台中使用内核

清除命名空间

历史窗格

特殊控制台

编辑器窗格

使用编辑器编写程序

定义代码单元格

设置运行配置

自动补全文本

代码分析窗格

变量资源管理器窗格

分析器窗格

调试器窗格

摘要

# 5 Jupyter Notebook：计算研究的交互式日志

安装 Jupyter Notebook

朴素方法

模块化方法

你的第一个 Jupyter Notebook

创建专用项目文件夹

浏览 Notebook 仪表板和用户界面

为 Notebook 命名

使用 Markdown 单元格添加文本

使用代码单元格添加代码和绘图

处理输出单元格

使用 Markdown 单元格添加图像

保存 Notebook

关闭 Notebook

获取帮助

键盘快捷键

命令面板

使用 Notebook 扩展

安装扩展

启用扩展

使用小部件

安装 `ipywidgets`

使用 Interact 创建小部件

使用 Interactive 创建小部件

手动创建小部件

处理事件

自定义小部件

将小部件嵌入其他格式

分享 Notebook

使用内核菜单检查和运行 Notebook

下载 Notebook

通过 GitHub 和 Gist 分享 Notebook

通过 Jupyter Notebook Viewer 分享 Notebook

通过 Binder 分享 Notebook

其他分享选项

信任 Notebook

将 Notebook 转换为幻灯片

安装 RISE 扩展

创建幻灯片

使用演讲者备注

摘要

# 6 JupyterLab：你的科学中心

何时使用 JupyterLab 而非 Notebook？

安装 JupyterLab

朴素方法

模块化方法

构建 3D 天文模拟

使用专用项目文件夹

JupyterLab 界面

菜单栏

左侧边栏

创建新 Notebook

为 Notebook 命名

使用 Markdown 单元格

添加代码和绘图

添加控制台

显示图像文件

探索模拟

打开多个 Notebook

保存工作区

清除工作区

关闭工作区

充分利用 JupyterLab 界面

创建同步视图

在 Notebook 之间复制单元格

使用单文档模式保持专注

使用文本编辑器

在终端中运行脚本

在 Notebook 中运行脚本

同时编写和记录代码

使用 JupyterLab 扩展

使用扩展管理器安装和管理扩展

使用 CLI 安装和管理扩展

为 JupyterLab 安装 `ipywidgets`

创建自定义扩展

分享

摘要

#### 第二部分：Python 入门

# 7 整数、浮点数和字符串

数学表达式

[](#infer](#ch07.xhtml_ch00lev2sec104)

赋值运算符

增强赋值运算符

优先级

`math` 模块

错误消息

数据类型

访问数据类型

整数

浮点数

字符串

摘要

# 8 变量

变量具有标识

赋值变量

使用表达式

运算符重载

使用函数

链式赋值和驻留

使用 f-字符串

命名变量

保留关键字

变量区分大小写

命名变量的最佳实践

管理动态类型问题

处理无关紧要的变量

获取用户输入

使用比较运算符

摘要

# 9 容器数据类型

元组

创建元组

将其他类型转换为元组


 
 使用元组

列表

创建列表

操作列表

集合

创建集合

操作集合

创建冻结集合

字典

创建字典

将两个序列组合成字典

创建空字典和值

操作字典

小结

**10 流程控制**

if 语句

使用代码块

使用 else 和 elif 子句

使用三元表达式

使用布尔运算符

循环

while 语句

for 语句

循环控制语句

用推导式替代循环

异常处理

使用 try 和 except

使用 raise 关键字强制引发异常

忽略错误

使用日志追踪执行过程

小结

**11 函数与模块**

定义函数

使用参数和实参

位置参数和关键字参数

使用默认值

返回值

命名函数

内置函数

函数与执行流程

使用命名空间和作用域

使用全局变量

使用 `main()` 函数

高级函数主题

递归

设计函数

Lambda 函数

生成器

模块

导入模块

检查模块

编写自己的模块

命名模块

编写可在独立模式下运行的模块

内置模块

小结

**12 文件与文件夹**

创建新的 Spyder 项目

操作目录路径

操作系统模块

绝对路径与相对路径

`pathlib` 模块

Shell 工具模块

操作文本文件

读取文本文件

使用 with 语句关闭文件

写入文本文件

使用 `pathlib` 读写文本文件

操作复杂数据

数据序列化（Pickling）

序列化数据的持久化存储（Shelving）

使用 JSON 存储数据

打开文件时的异常捕获

其他存储方案

小结

**13 面向对象编程**

何时使用面向对象编程

创建新的 Spyder 项目

定义护卫舰类

定义实例方法

实例化对象并调用实例方法

使用继承定义导弹护卫舰类

实例化新的导弹护卫舰对象

使用 `super()` 函数实现继承

对象中的对象：定义舰队类

使用数据类减少代码冗余

使用装饰器

定义舰船类

使用字段和初始化后处理识别敌我

使用 `__slots__` 优化数据类

将类制作为模块

小结

**14 文档编写**

注释

单行注释

多行注释

内联注释

注释掉代码

文档字符串

为模块编写文档

为类编写文档

为函数和方法编写文档

使用 `doctest` 保持文档字符串最新

在 Spyder 代码分析面板中检查文档字符串

小结

**第三部分：Anaconda 生态系统**

**15 科学计算库**

SciPy 技术栈

`NumPy`

`SciPy`

`SymPy`

`pandas`

通用机器学习库：`scikit-learn`

深度学习框架

`TensorFlow`

`Keras`

`PyTorch`

计算机视觉库

`OpenCV`

`scikit-image`

`PIL`/`Pillow`

自然语言处理库

[`NLTK`](#ch15.

 
 地理空间库

GeoPandas

Cartopy

Geoplot

Plotly

folium

ipyleaflet

GeoViews：HoloViz 方法

KeplerGL

pydeck

Bokeh

选择地理可视化库

小结

**第四部分：核心库**

**18

NumPy：数值 Python**

数组简介

用维度和形状描述数组

创建数组

访问数组属性

数组索引与切片

操作数组

重塑与转置

连接数组

拆分数组

使用数组进行数学运算

向量化

广播

矩阵点积

数组的递增与递减

使用 NumPy 函数

读写数组数据

小结

**19

揭秘 Matplotlib**

图表的解剖结构

pyplot 方法与面向对象方法

使用 pyplot 方法

用 pyplot 方法创建和操作图表

使用子图

使用 GridSpec 构建多面板显示

使用面向对象风格

用面向对象风格创建和操作图表

使用子图

使用 GridSpec 构建多面板显示

嵌入图表

三维绘图

动画图表

图表样式设置

更改运行时配置参数

创建和使用样式文件

应用样式表

小结

**20

Pandas、Seaborn 和 scikit-learn**

初识 pandas 的 Series 和 DataFrame

Series 数据结构

DataFrame 数据结构

帕尔默企鹅项目

项目大纲

项目设置

导入包并设置显示

加载数据集

显示 DataFrame 并重命名列

检查重复值

处理缺失值

探索数据集

使用 K 近邻算法预测企鹅物种

小结

**21

使用 Python 和 Pandas 管理日期与时间**

Python datetime 模块

获取当前日期和时间

指定时间戳并计算时间差

格式化日期和时间

将字符串转换为日期和时间

使用 datetime 对象绘图

创建简单对象与感知对象

pandas 的时间序列与日期功能

解析时间序列信息

创建日期范围

创建时期

创建时间差

使用偏移量平移日期

时间序列的索引与切片

时间序列重采样

小结

**附录

"检验你的知识"挑战题答案**

**索引**

## 致谢

感谢 No Starch Press 创始人兼总裁 Bill Pollock，让我有机会再次著书。感谢 Frances Saux，她陪我完成了两本书的编写，并提供了最优质的编辑服务。感谢 Gina Redman、Jill Franklin 和 Octopod Studios 创作的又一幅精美封面插图。感谢 Sarah De Vos 的市场协助，Katrina Horlbeck Olsen 的出版编辑，以及 No Starch Press 全体员工的辛勤工作，他们致力于制作"最优质的极客娱乐读物"。

特别感谢 Anaconda Inc. 联合创始人兼首席执行官 Peter Wang，他有着"让全世界具备数据素养"的愿景。感谢 Anaconda 定制服务总监 James Bednar，他在数据可视化章节方面给予了宝贵的时间、指导和建议。还要感谢 Anaconda 数据科学家 Albert DeFusco，他在安装 Anaconda 发行版方面提供了技术支持，并就项目管理的最佳实践以及理解 Anaconda Cloud 和 Nucleus 等产品之间的关系进行了有益的讨论。

感谢 John Mayhew 的详尽技术审阅和有益建议。三个臭皮匠顶个诸葛亮！还要感谢 Real Python 内容撰稿人 Mike Driscoll，他在 Jupyter Notebook 和 JupyterLab 章节方面提供了建议。

最后，特别感谢埃克森美孚的地质建模师 Andy Maas，他坦诚而沮丧地讨论了 Python 中大量的绘图和编码工具选择。虽然其他人也有同样的顾虑，但他直接启发了这本书的创作。希望我已经为这些问题增添了一些清晰度。

## 引言

![image](img/common.jpg)

本书面向希望在工作中使用 Python 编程语言的科学家和准科学家们。它教授 Python 的基础知识，展示获取 Python 科学库宇宙的最简单、最流行的方式，记录工作的首选方法，以及如何保持各个项目的独立性和安全性。

Python 作为一种成熟、开源且易于学习的语言，拥有庞大的用户群体和热情的社区，渴望帮助你提升技能。这个用户群体为科学事业贡献了丰富的工具和支持库（预编译例程的集合），涵盖数据科学、机器学习、语言处理、机器人、计算机视觉等领域。因此，Python 已成为学术界和工业界最重要的科学计算语言之一。

然而， popularity 是有代价的。Python 生态系统正在成长为一片难以穿透的丛林。事实上，这本书源于与企业界科学同事的对话。他们刚接触 Python，感到沮丧、焦虑，并饱受*分析瘫痪*之苦。在每一步，他们都觉得自己必须做出关键而艰难的决定，比如用哪个库来绘制图表，用哪个文本编辑器来编写程序。他们没有时间和 inclination 去学习多种工具，因此希望选择未来影响最小的方案。


 
本书旨在解决这些顾虑。它的目标是帮助你尽可能快速、轻松地入门科学计算。你可以把它想象成一把砍刀，用来劈开茂密的 Python 发行版、工具和库丛林（图 1）。

![Image](img/fig01.jpg)

*图 1：在 Python 丛林中开辟道路*

为了实现这一目标，我将帮助你做出一些决策。由于每个人的需求各不相同，这些选择未必总是完美的，但它们应该是合理的、"无悔"的选择，让你在有更多经验后能够自定义自己的设置。

首先，你将使用免费的 Python *Anaconda 发行版*。作为最受欢迎的 Python 发行版平台，它在全球拥有超过 3000 万用户。由 Anaconda 公司（*[`www.anaconda.com/`](https://www.anaconda.com/)*）提供，它是 Python 数据科学的首选平台。Anaconda 将使 Python 的安装、计算环境的设置以及长期的组织管理和更新变得轻松便捷。

请注意，本书面向的是为自己或团队编写脚本的科研人员。它不面向专业的软件开发人员或从事*企业级*软件工作的工程师。此外，本书仅涉及免费的开源软件。你的工作场所可能会使用专有的或商业的库，这些库会取代此处列出的库。

最后，本书不会教你如何*做*科学研究、数据分析或任何你工作所需的内容。它不会教你如何使用操作系统，也不会提供如何使用每一个重要科学库的详细说明。这些都需要大部头的专著，你可以在书店或网上轻松找到。相反，本书将向你介绍对广泛的科学学科都有用的基本工具和库，帮助你安装它们，并帮助你开始使用它们。而且，希望它能大大减轻你为科学用途设置和使用 Python 的压力。

### 为什么选择 Python？

既然你正在阅读本书，你可能已经下定决心使用 Python 了。然而，如果你还在犹豫，让我们来看看选择 Python 进行科学编程的一些理由。否则，你可以直接跳到下一节，"本书导航"（第 xxvii 页）。

Python 的设计理念强调简洁性、可读性和灵活性。这些优先事项使其成为研究和科学工作各个阶段的有用语言，包括通用计算、实验设计、构建设备接口、连接和控制多个硬件/软件工具、繁重的数值计算以及数据分析和可视化。让我们来看看 Python 的一些关键特性，以及为什么它们是科学计算的绝佳卖点：

**免费且开源：** Python 是*开源*的，这意味着原始源代码是免费提供的，任何人都可以重新分发和修改。它由一支志愿者团队持续开发，并由非营利组织 Python 软件基金会（*[www.python.org/](http://www.python.org/)*）管理。开源软件的一个强项是它经过了*锤炼*；也就是说，由庞大且积极的用户群体清除了错误和其他问题。此外，这些用户经常发布和分享他们的代码，让整个社区都能获得最新的技术。缺点是，与商业替代品相比，开源软件可能更容易受到恶意用户的攻击，用户友好性较差，文档和支持也可能不够完善。

**高级语言：** Python 是一种*高级*编程语言。这意味着计算系统的重要领域，如内存管理，都是自动化的，并且对使用者隐藏。因此，Python 的语法对人类来说非常易读，使其易于学习和使用。

**解释型：** Python 是一种*解释型*语言，这意味着它立即执行指令——类似于在电子表格中进行计算——无需编译代码。这为你提供了即时反馈，使 Python 具有高度的交互性，并帮助你在错误发生时立即发现它们。然而，与 Java 和 C++ 等编译型语言相比，这确实会降低语言的运行速度。

**平台无关：** Python 可在 Windows、macOS 和 Linux/Unix 上运行，并且有适用于 Android 和 iOS 的应用程序。

**广泛的支持和共享学习：** 数以百万计的开发者为 Python 提供了强大的支持系统。得益于这个庞大的社区，所有主要的 Python 产品都包含在线文档，你可以通过免费和付费的在线支持网站和教程轻松找到帮助和指导。同样，近年来与 Python 相关的印刷书籍和电子书的数量激增，涵盖了从初学者到高级用户的广泛主题。

Python 乐于助人的用户群体很重要，因为编程的关键不在于记住所有命令，而在于*理解你想要做什么*。你在在线搜索引擎上花费的时间将与在 Python 上花费的时间一样多，知道如何构建一个*针对特定任务*的问题（例如"如何在 `OpenCV` 中在图像上添加文字？"）将成为一项基本技能（图 2）。

![Image](img/fig02.jpg)

*图 2：程序员的秘密生活*

更受欢迎的支持网站之一是 Stack Overflow（*[`stackoverflow.com/`](https://stackoverflow.com/)*）。在很多情况下，你会发现你的问题已经被回答了。如果没有，请务必参加导览（*[`stackoverflow.com/tour/`](https://stackoverflow.com/tour/)*）并访问*提问*部分（*[`stackoverflow.com/help/asking/`](https://stackoverflow.com/help/asking/)*），了解正确发布问题的方式。

你还可以找到专门面向特定科学领域使用 Python 的网站。例如，*Practical Python for Astronomers*（*[`python4astronomers.github.io/`](https://python4astronomers.github.io/)*）是对天文学家有用的网站，而 *Analytics Vidhya*（*[`www.analyticsvidhya.com/`](https://www.analyticsvidhya.com/)*）则是为数据科学家设计的。

**内置电池：** Python 的一个座右铭是"内置电池"，这意味着它配备了实现完整可用性所需的所有可能部件。除了大量有用的*标准库*工具外，Python 还可以从广泛的第三方库中轻松升级。这些是由领域专家编写和测试的 Python 程序，你可以在自己的工作中应用。一些例子包括 `OpenCV`，用于处理图像和视频数据；`TensorFlow`，用于机器学习项目；以及 `Matplotlib`，用于生成图表和图示。这些库将大大减少你进行实验、分析和可视化数据、设计模拟以及完成项目所需编写的代码量。

**可扩展：** Python 可以轻松处理科学和工程中常用的大型数据集。你的主要限制将是计算机的处理速度和内存。相比之下，Microsoft Excel 电子表格在仅有数万个数据点时就会出现速度和稳定性问题。复杂的 Excel 项目会随着电子表格数量的增加而变得脆弱，导致难以识别、查找和修复的错误。

Python 支持过程式编程和面向对象编程，这将帮助你为小型和大型项目编写清晰、合乎逻辑的代码。Python 还会在错误发生时立即为你捕获它们。


 
 **灵活：** Python 可以处理多种数据格式，并能为科学实验和数据采集运行仪器与传感器。作为一种"胶水"语言，它易于与 C、C++ 和 FORTRAN 等底层语言集成，也适用于连接多个脚本或系统，包括数据库和 Web 服务。大量可用的第三方库使 Python 能够扩展到众多任务中。

### 本书导航

本书既面向真正的初学者，也面向熟悉 Python 但不熟悉 Anaconda 或某些科学库的读者。本书旨在提供"一站式"服务，让你掌握足够的知识，能够开始处理数据并编写自己的程序。

希望快速入门学习 Python 的初学者应首先阅读 图 3 中方框标注的章节，然后返回 第一部分 完成 第 5 章 和 第 6 章。

![Image](img/fig03.jpg)

*图 3：Python 学习快速通道*

更有经验的用户可能想要跳过某些内容（例如，跳过 Python 入门部分）。考虑到这一点，以下是本书内容的简要概述。

#### 第一部分：搭建科学编程环境

第一部分 提供如何安装、启动和导航 Anaconda 的说明，以及如何使用 `conda` 包管理器——这是一个在 Windows、macOS 和 Linux 上运行的开源包和环境管理系统。此外，你还将了解 Shell、解释器、文本编辑器、笔记本和集成开发环境（IDE）的世界，包括何时以及为什么需要它们。第一部分 包含以下章节：

**第 1 章，安装和启动 Anaconda：** 如何在 Windows、macOS 和 Linux 上安装 Anaconda，随后介绍 Anaconda Navigator 图形用户界面（GUI）以及基于终端的命令提示符替代方案。

**第 2 章，使用 Conda 环境保持有序：** 介绍虚拟环境的概念，让你能够隔离项目并使用不同版本的 Python 及其科学库。你将设置你的第一个 `conda` 环境——一个包含特定版本 Python 的目录，并在其中安装特定的一组 `conda` 包。这将帮助你保持项目有序，并防止不同版本的 Python 和/或各种库之间产生冲突。

**第 3 章，在 Jupyter Qt Console 中进行简单脚本编写：** 介绍 `Jupyter (IPython) Qt console`，这是一个轻量级界面，适用于交互式编码、快速概念测试和数据探索。

**第 4 章，使用 Spyder 进行严肃编程：** 介绍 `Spyder`，即 Anaconda 附带的 `Scientific Python Development Environment`（科学 Python 开发环境）。Spyder 由科学家、工程师和数据分析师设计，提供了综合开发工具的高级编辑、分析、调试和分析功能，以及科学应用的数据探索、交互式执行、深度检查和可视化能力。如果你是完全的 Python 新手，请跳至 第二部分，在那里你将使用此工具和 Qt Console 学习 Python 基础知识。

**第 5 章，Jupyter Notebook：计算研究的交互式期刊：** 介绍 `Jupyter (IPython) Notebook`，一个基于 Web 的交互式计算平台，结合了实时代码、方程式、描述性文本、交互式可视化和其他类型的媒体。在 Jupyter 中编写的程序可以进行详尽的现场文档记录，并转化为可发表的文章、交互式仪表板和演示质量的幻灯片。

**第 6 章，JupyterLab：你的科学中心：** 介绍 `JupyterLab`，一个用于 Jupyter 笔记本、代码和数据的基于 Web 的交互式开发环境。JupyterLab 的灵活界面可以配置为支持数据科学、科学计算和机器学习中的广泛工作流程。事实上，你可能会在这里度过大部分科学计算"生涯"，尤其是如果你是一名数据科学家。

#### 第二部分：Python 入门

第二部分 是对 Python 编程语言的快速介绍。如果你已经熟悉基础知识，可以跳过这一部分，仅在需要时作为参考使用。第二部分 包含以下章节：

**第 7 章，整数、浮点数和字符串：** 介绍 Python 的一些基本数据类型、运算符和错误消息。

**第 8 章，变量：** 介绍变量和变量命名约定。

**第 9 章，容器数据类型：** 介绍 Python 的 `tuple`、`list`、`set` 和 `dictionary` 数据类型。

**第 10 章，流程控制：** 介绍流程控制语句、行结构以及处理异常（错误）的方法。

**第 11 章，函数和模块：** 介绍抽象和封装等重要概念，用于使程序更易于阅读和维护。

**第 12 章，文件和文件夹：** 介绍用于处理文件、文件夹和目录路径的模块和函数。

**第 13 章，面向对象编程：** 介绍面向对象编程（OOP）的基础知识，用于使程序更易于维护和更新。

**第 14 章，记录你的工作：** 介绍代码内文档的最佳实践。

# 第三部分：Anaconda 生态系统

第三部分 介绍 Anaconda Python 生态系统，并包含许多重要科学和可视化库的高级概述，如 `NumPy`、`pandas` 和 `Matplotlib`，以及如何在众多可用选项中进行选择。第三部分 包含以下章节：

**第 15 章，科学库：** 按功能分组的核心科学库概述，如数据分析、机器学习、语言处理、计算机视觉、深度学习等。提供了在竞争库中进行选择的指导，以及处理超大数据集的方法和库的讨论。

**第 16 章，信息可视化、科学可视化和仪表板库：** 用于绘制统计和三维数据以及生成仪表板的最重要库概述。提供了在竞争库中进行选择的指导。

**第 17 章，地理可视化库：** 用于绘制地理空间数据的最重要库概述。提供了在竞争库中进行选择的指导。

# 第四部分：核心库

第四部分 向你介绍使用 `NumPy`、`Matplotlib` 和 `pandas` 的基础知识——Python 科学库的"三巨头"。这些库非常重要且广受欢迎，许多其他库都建立在它们之上。第四部分 包含以下章节：

**第 18 章，NumPy：数值 Python：** 介绍 `NumPy`，即用于 Python 数学计算的模块。许多有用的科学库如 `pandas` 和 `Matplotlib` 都建立在 `NumPy` 之上。本节涵盖其一些关键概念和基础功能。

**第 19 章，揭秘 Matplotlib：** 涵盖 `Matplotlib`（Python 绘图领域的鼻祖）的基础知识，包括其一些更令人困惑的方面。


 
**第 20 章，pandas、seaborn 和 scikit-learn：** 介绍 `pandas`，这是一个专为数据加载、操作和分析而设计的 Python 库。它提供了用于操作数值表格和时间序列的数据结构和运算功能，并包含数据可视化功能。本章围绕一个机器学习分类问题展开，该问题还涉及 `seaborn`（用于更简便的 Matplotlib 绘图）和 `scikit-learn`（用于构建预测模型）。

**第 21 章，使用 Python 和 Pandas 管理日期和时间：** 介绍在原生 Python 和 `pandas` 中处理日期和时间的方法。

# 附录

附录提供了本书中"检验你的知识"挑战题的答案。

### 更新与勘误

本书可能会有多次印刷，你可以在 [`www.nostarch.com/python-tools-scientists`](https://www.nostarch.com/python-tools-scientists) 查看任何更新或更正。如果你发现任何排版错误或错误，请发送至 errata@nostarch.com 报告。请务必注明书名以及受影响的页码（电子书读者应注明章节和小节）。

由于 Python、Anaconda 和科学库在不断发展，我在适当的地方提供了它们的官方网站链接，以便你随时找到有关这些产品的最新信息。

### 撰写评论

如果你觉得本书有帮助，请花点时间留下在线评论，即使只是星级评分。你的公正意见将帮助其他用户在日益繁多的 Python 编程书籍市场中做出选择。

# 第一部分

## 搭建你的科学编程环境

在第一部分中，你将创建一个可以长期使用的科学编程环境。首先安装 `Anaconda`，这是一个适用于 Windows、macOS 和 Linux 的 Python 发行版，提供了本书将使用的科学库。然后，你将学习使用 `conda` 包和环境管理器来保持项目的组织性和时效性。之后，你将熟悉流行的编程工具：Jupyter Qt console、Spyder、Jupyter Notebook 和 JupyterLab。

这些编程工具帮助你编写代码、运行代码和查看输出，其概述见表 I-1。如果你不确定表中任何术语的含义，请参阅"术语"侧边栏。

**表 I-1：** 编程工具概要

![Image](img/part02_table1fig1.jpg)

Jupyter Qt console 让你在一个名为 IPython 解释器的窗口中执行命令，并立即显示结果。你可以使用此控制台与数据交互并进行可视化。它也非常适合学习 Python。

著名的 Jupyter Notebook 是一个 Web 应用程序，允许你创建和共享包含实时代码、方程式、可视化和叙述性文本的文档。它是数据科学领域广受欢迎的工具，让你可以完成从探索和清理数据到生成精美的交互式报告、演示文稿和仪表板的所有工作。使用基于云的 `JupyterHub`，你可以向多个用户（如学生班级或科学研究小组）提供 Jupyter notebook。

Spyder 和 JupyterLab 是*集成开发环境（IDEs）*。IDE 是为程序员提供一组软件开发工具的应用程序。例如，IDE 可能包括用于调试软件和测量代码或代码部分运行时间的工具。IDE 专为特定的应用平台构建，消除了开发生命周期中的障碍。它们通常用于比控制台或 notebook 中通常进行的更重量级的编程。`JupyterLab` 是 Anaconda 的 Project Jupyter 的下一代用户界面，将经典的 Jupyter Notebook 与提供类 IDE 体验的用户界面相结合。它终有一天会取代 Jupyter Notebook。

这些编程工具是*交互式 Python（IPython）*的产物，IPython 是一种用于交互式计算的命令 shell。（*命令 shell* 将操作系统的服务暴露给程序或人类用户。）IPython 仍在不断发展，2015 年该项目进行了拆分，将语言无关的部分（如 notebook 格式、Qt console、Web 应用程序、消息协议等）放入 Jupyter 项目。

`Jupyter` 这个名字参考了 Julia、Python 和 R 语言，尽管该项目支持 40 多种语言。拆分后，一些术语发生了变化。最值得注意的是，IPython Notebook 变成了 Jupyter Notebook。IPython 产品的功能也存在一些重叠。这可能会造成混淆，尤其是考虑到大量引用旧术语的在线文章和教程。如果你对 IPython 和 Jupyter Notebook 的历史感兴趣，请查看 DataCamp 博客文章"IPython or Jupyter?"，网址为 [`www.datacamp.com/community/blog/ipython-jupyter/`](https://www.datacamp.com/community/blog/ipython-jupyter/)。

## 术语

以下是我们在第一部分中将使用的一些重要术语。

### 调试

一个多步骤过程，用于查找、隔离和解决阻止程序正常操作的问题，即 *bug*。调试通常使用一个恰如其分的称为 *调试器* 的程序来执行。调试器在受控条件下以逐步模式运行有问题的程序，以跟踪其操作。这通常涉及在特定点运行或停止程序、跳过某些部分、显示内存内容、显示导致程序崩溃的错误位置等。

### 可扩展性

*可扩展性* 是软件工程和系统设计中使用的原则，表明工具是否提供了未来增长的空间。例如，JupyterLab 被设计为可扩展环境。JupyterLab *扩展* 是向 JupyterLab 界面提供新的交互功能的附加组件。例如，`JupyterLab LaTeX` 是一个让你实时编辑 LaTeX 文档的扩展，`JupyterLab Plotly` 是一个用于渲染 Plotly 图表的扩展，`JupyterLab System Monitor` 让你监控自己的资源使用情况，如内存和 CPU 时间。你甚至可以为自己的项目编写自定义插件。

### IDE

IDE 是一种编码工具，将其他专用工具集成到单一的编程环境中。这些专用工具包括文本编辑器、调试器、代码自动补全功能、错误高亮功能、文件管理器、项目管理器、性能分析器、部署工具、编译器等。通过将常见的软件编写工具组合到单个应用程序中，IDE 提高了程序员的生产力，并使管理包含大量相互关联脚本的大型项目变得更加容易。缺点是 IDE 可能很 *笨重*，意味着它们会占用大量系统资源。对于初学者和只需要编写相对简单脚本的人来说，它们也可能有点过于复杂。

### 内省

在运行时确定对象类型并检查其属性的能力。在 Python 中，*对象* 是具有属性和方法的代码特性；你将在第 13 章中了解更多相关内容。代码内省动态地检查这些对象并提供有关它们的信息。当内省功能可用时，将光标悬停在代码中的对象上会弹出一个窗口，列出对象的类型以及有关使用它的有用提示。

### 内核


 
操作系统核心的计算引擎。它始终驻留在内存中，这意味着操作系统不允许将其交换到存储设备。内核管理磁盘、任务和内存，并充当应用程序与硬件层面数据处理之间的桥梁。

### 性能分析（Profiling）

一种测量程序或其组件运行所需时间或内存量的分析方法。性能分析信息可以优化代码并提升其性能。`Spyder`等 IDE 内置了性能分析工具。

### Qt

发音为 `cute`，这是一个用于创建图形用户界面和跨平台应用程序的控件（"Windows 小工具"）工具包，可在 Windows、macOS、Linux 和 Android 上运行。

### 终端（Terminal）

在现代用法中，`terminal` 指的是 `terminal emulator`（终端模拟器），而非显示器和键盘等实际硬件。模拟器提供基于文本的界面用于输入命令，也可称为 `command line interface (CLI)`（命令行界面）、`command prompt`（命令提示符）、`console`（控制台）或 `shell`（外壳程序）。主要操作系统都自带某种类型的终端。Windows 包含 Command Prompt 可执行文件 `cmd.exe`，用于运行磁盘操作系统（DOS）命令并连接其他服务器。macOS 自带 aptly named `Terminal`（终端），可用于在操作系统内运行 Unix 命令，或使用 `Zsh` 或 `Z shell` 访问其他机器。Unix 通常包含名为 `xterm` 的程序，可以运行 `Bash` 或其他 Unix shell。

终端对用户不太友好，但它们允许访问信息和软件，而这些有时仅在中央计算机（如文件传输协议（FTP）服务器）上可用。在终端中操作操作系统中的数千个文件和文件夹也比在图形窗口中更容易。你可以自动化和加速计算机上的工作流程，节省时间和减少烦恼。此外，你可以从终端运行 Python 程序以及大量 Anaconda 操作（作为使用 Anaconda Navigator GUI 的替代方案）。最重要的是，知道如何使用终端会给你的同事留下深刻印象。

完成 第一部分 的 第 4 章 后，你可以继续阅读 第二部分 "Python 入门"，了解 Python 编程的基础知识。如果你已熟悉 Python，完成 第一部分 后直接前往 第三部分 "Anaconda 生态系统"，了解科学计算的基本软件包。

# 1 安装和启动 Anaconda

![image](img/common.jpg)

Anaconda 是全球最受欢迎的数据科学平台，提供对大量常用科学库的访问。本章将引导你完成 Windows、macOS 和 Linux 上的 Anaconda 安装过程。为了验证安装，你将启动 Navigator（Anaconda 的 GUI 界面），并快速了解其功能。

## 关于 Anaconda

除其他功能外，Anaconda 还包括帮助编写代码和处理数据集的工具；Python 语言本身；称为 `packages`（包）的预编写程序集合；Navigator GUI；以及 `Nucleus`，一个社区学习和共享资源。如 图 1-1 总结所示，其中大部分内容由其他组织创建和维护，并通过 Anaconda 分发。

![Image](img/01fig01.jpg)

*图 1-1：Anaconda 的关键组件*

如果你是编程新手，可能不熟悉包的概念。包是 `modules`（模块）的集合，模块是执行其他程序可使用任务的单个程序。例如，一个模块可能加载图像并将其从彩色转换为灰度。另一个模块可能调整图像大小或裁剪图像。几个这样的图像处理模块可能组合成一个包，而包组形成 `library`（库）（图 1-2）。例如，`OpenCV` 计算机视觉库包含执行简单图像处理的包、处理流视频的包，以及执行检测人脸等机器学习任务的包。

![Image](img/01fig02.jpg)

*图 1-2：模块、包和库的定义*

不幸的是，`module`、`package` 和 `library` 这些术语经常被互换使用，以至于它们几乎可以指代同一事物。更糟糕的是，`package` 也可能指一种分发单元，可与社区共享，包含库、可执行文件或两者兼有。因此，你不必过于纠结于定义。

Anaconda 附带的许多科学包需要大量 `dependencies`（依赖项，即其他支持包的特定版本）才能运行。它们可能还需要特定版本的 Python。为了防止各种 Python 安装和其他包相互交互导致损坏，并保持其最新状态，Anaconda 使用名为 `conda` 的二进制包和环境管理器。你可以使用 `conda` 从 Anaconda 公共仓库安装数千个包。还有来自 `conda-forge` 等社区渠道的数万个包。这些都是在 Anaconda 自动安装的数百个包之外的额外资源。

`conda` 将确保每个库都安装了所有必要的依赖项，为你省去大量麻烦。如果缺少依赖项，它也会提醒你。最后，为了防止各种包冲突，`conda` 允许你创建 `conda environments`（conda 在环境），这是用于科学项目的安全、隔离的实验室。`conda` 环境中的包不会干扰其他位置的包，而且当你共享环境时，可以确保包含所有必要的包。你将在 第 2 章 学习如何创建 `conda` 环境。

下载 Anaconda 后，你可以访问 [Anaconda.org](http://Anaconda.org)，这是一个包管理系统，可让你轻松查找、访问、存储和共享公共笔记本、环境、数据库以及 `conda` 和 Python 包索引（`PyPI`）中的包。你可以使用它在云端协作共享你的工作，或搜索和下载流行的 Python 包和笔记本。你还可以使用 `conda-build` 构建新的 `conda` 包，然后上传到云端与他人共享（或从任何地方访问）。

Anaconda 由 Anaconda, Inc. 开发和维护。除了我们将要使用的免费 Anaconda Distribution（以前称为 `Anaconda Individual Edition`）外，该公司还提供商业版本。你可以在 [`docs.anaconda.com/anacondaorg/`](https://docs.anaconda.com/anacondaorg/) 找到所有版本的官方文档。Anaconda 也是 R 编程语言的发行版，`conda` 为 Ruby、Lua、Scala、Java、JavaScript、C/C++、FORTRAN 等语言提供包、依赖项和环境管理。然而，在本书中，我们将仅专注于其与 Python 的使用。

安装 Anaconda 需要约 5GB 的可用硬盘空间。否则，你需要安装 `Miniconda`，这是一个最小化安装，需要约 400MB，包含 Python 但不包含其他预安装库。在安装 Anaconda 之前，也无需卸载任何现有的 Python 安装或包。

如果遇到问题，请参阅 [`docs.anaconda.com/anaconda/user-guide/troubleshooting/`](https://docs.anaconda.com/anaconda/user-guide/troubleshooting/) 上的故障排除指南和 [`docs.anaconda.com/anaconda/user-guide/faq/`](https://docs.anaconda.com/anaconda/user-guide/faq/) 上的常见问题解答。如果说明有任何出入，请以安装向导中的说明为准。

## 在 Windows 上安装 Anaconda


 
你可以在 [`docs.anaconda.com/anaconda/install/windows/`](https://docs.anaconda.com/anaconda/install/windows/) 找到官方 Windows 专用安装说明。第一步是下载 Anaconda 安装程序。你可能需要在 32 位或 64 位安装程序之间进行选择。除非你的电脑非常老旧，否则你应该选择 64 位选项。如果不确定，你可以通过导航到**设置** ▸ **系统** ▸ **关于**来验证你的系统类型。

点击安装程序会将一个 `.exe` 文件下载到你的 `Downloads` 文件夹中（这可能需要几分钟才能完成）。此时，你可以选择使用 SHA-256 *校验和*来检查安装程序的完整性，这是一种用于检查文件是否损坏的数学算法。将新生成的校验和与提前生成的校验和进行比较，可以让你检测数据传输过程中引入的错误。如果你选择运行校验和，请参阅 [`docs.anaconda.com/anaconda/install/hashes/`](https://docs.anaconda.com/anaconda/install/hashes/) 上的说明。

要开始安装，右键单击下载的 `.exe` 文件，然后从弹出窗口中选择**以管理员身份运行**选项。作为管理员，你将获得在系统上任意位置安装 Anaconda 的权限。安装程序会请求你允许对计算机进行更改。点击**是**。现在应该会出现安装向导。点击**下一步**，然后同意许可协议。

下一个窗口要求你选择安装类型。选择推荐的**仅为我安装**选项，然后点击**下一步**。接下来，系统会要求你选择安装位置。安装程序会建议在 `C:\` 驱动器下你用户名对应的文件夹。请注意，此路径应仅包含 7 位 ASCII 字符（数字、字母和某些符号），且不能有空格。记下此默认位置，然后点击**下一步**。

在高级安装选项窗口中，将 Anaconda *注册为默认 Python*，并且不要将其添加到 PATH。这是推荐的方法。这只是意味着你需要使用开始菜单打开 Anaconda Navigator 或 Anaconda 命令提示符。通过选择环境变量复选框"将 Anaconda3 添加到我的 PATH"，你将能够在命令提示符中使用 Anaconda；然而，这可能会在将来引起问题。此外，你可以随时稍后添加 Anaconda 到 PATH。点击**安装**继续。安装完成后，点击**下一步**。

安装窗口关闭后，你可能会看到安装 PyCharm 或 DataSpell IDE 的选项。如果是这样，忽略它并点击**下一步**。我们将使用 Spyder IDE，它已预装在 Anaconda 中。

现在安装应该已经完成。在最终窗口中，如果你想稍后查看教程，请勾选教程复选框，然后点击**完成**。此时，可能会打开一个窗口，欢迎你使用 Anaconda 并邀请你注册 Anaconda Nucleus。你还应该会在开始菜单中看到一个 `Anaconda3` 文件夹（图 1-3）。此文件夹应包含多个项目，例如 Navigator 和提示符，这些是用于输入文本命令的终端。你还可能会看到启动 Jupyter 和 Spyder 的图标。

要验证 Anaconda 是否正确加载，点击 Windows **开始**按钮，导航到 Anaconda3 应用，然后从下拉菜单中启动 Anaconda Navigator。你也可以在 Anaconda Prompt 终端中输入 `anaconda-navigator`。此窗口并不总是自动弹出，因此请务必检查屏幕底部的任务栏。

要查看有关你的 Anaconda 发行版和 Python 版本的详细信息，请在 Anaconda Prompt 中输入 `conda info`。

![Image](img/01fig03.jpg)

*图 1-3：Windows 开始菜单上的 Anaconda3 程序文件夹*

## 在 macOS 上安装 Anaconda

你可以使用图形设置向导或通过命令行在 macOS 上安装 Anaconda Individual Edition。你可以在 [`docs.anaconda.com/anaconda/install/mac-os/`](https://docs.anaconda.com/anaconda/install/mac-os/) 找到这两种方法的说明。通过滚动到下载页面底部，选择适合你操作系统版本的安装程序。下载完成后，你可以选择使用 SHA-256 校验和算法验证数据完整性（参见第 9 页上的"在 Windows 上安装 Anaconda"部分）。然后，双击下载的文件并点击**继续**以启动安装过程。

你将依次浏览必要的介绍、阅读须知和许可协议屏幕。阅读须知屏幕中的重要信息框将包含特定说明，以防你想偏离任何推荐的默认选择。完成这些屏幕后，点击**安装**按钮将 Anaconda 安装到你的 `~/opt` 目录中。这是推荐的位置，不过你可以选择使用"更改安装位置"按钮来更改它。

在下一个屏幕上，选择**仅为我安装**，然后点击**继续**。你现在可能会有安装 PyCharm 或 DataSpell IDE 的选项。我们将使用 Anaconda 预装的 Spyder IDE，因此通过点击**继续**跳过此步骤。此时你应该会看到一个显示安装成功的屏幕。我强烈建议花时间查看快速入门指南和教程。

要结束安装过程，点击**关闭**。

要验证安装，点击**启动台**，然后选择**Anaconda Navigator**。或者，使用 CMD-SPACE 打开 Spotlight 搜索，然后输入 Navigator 打开程序。你还可以通过打开 Mac 终端并输入 `conda info` 来查看已安装的 Anaconda 发行版和 Python 版本的详细信息。

## 在 Linux 上安装 Anaconda

由于 Linux 的版本众多，我强烈建议你 Canonical 官方 Anaconda 安装说明，访问 [`docs.anaconda.com/anaconda/install/linux/`](https://docs.anaconda.com/anaconda/install/linux/)。如果你在 IBM PowerPC 或 Power ISA 计算机上运行 Linux，请参阅 [`docs.anaconda.com/anaconda/install/linux-power8/`](https://docs.anaconda.com/anaconda/install/linux-power8/)。这些网站将帮助你安装使用特定 Linux 发行版的 GUI 包所需的依赖项。本节中介绍的说明适用于 x86 架构。

Linux 没有安装 Anaconda 的图形安装选项，因此你需要在大部分过程中使用命令行。首先，滚动到下载页面底部并点击适合你系统的安装程序。下载完成后，你可以选择使用 SHA-256 校验和算法验证数据完整性（参见第 9 页上的"在 Windows 上安装 Anaconda"部分）。打开终端并输入以下内容：

```
sha256sum /path/filename
```

然后，输入以下内容开始安装：

```
bash ~/Downloads/Anaconda4-202x.xx-Linux-x86_64.sh
```

注意上面 `.sh` 文件名中的日期。这应该设置为你下载的文件名。如果你没有将安装程序下载到 `Downloads` 目录，请将 `~/Downloads/` 替换为正确的路径。

在安装程序提示处，点击**回车**查看许可条款，然后点击**是**表示同意。接下来，安装程序会提示你点击**回车**接受默认安装位置（推荐），或指定备用安装目录。如果你接受默认值，安装程序将显示以下内容：

```
PREFIX=/home/<user>/anaconda<2 or 3>
```


 
随后安装会继续进行，可能需要几分钟才能完成。当安装程序询问"Do you wish the installer to initialize Anaconda3 by running `conda` init?"时，推荐的答案是"yes"。如果由于某种原因你决定回答"no"，请参阅安装网站上的说明和常见问题解答。

安装程序完成后，你会看到一条消息，感谢你安装 Anaconda。忽略安装 PyCharm 或 DataSpell IDE 的链接，因为我们将使用预装的 Spyder IDE。

要使安装生效，你需要么关闭并重新打开终端窗口，要么输入命令`source ~/.bashrc`。要控制每个 shell 会话是否默认激活 base 环境，请运行`conda config –set auto_activate_base True`。如果不希望激活 base 环境，请将其设置为`False`。一般来说，你会希望将 base 环境作为默认环境。

要验证安装，请打开终端并输入`conda list`。如果 Anaconda 正常工作，这将显示所有已安装软件包及其版本号的列表。你也可以输入`anaconda-navigator`来打开 Navigator。

### 认识 Anaconda Navigator

Anaconda Navigator 是一个桌面 GUI。它提供了一个友好的点击式替代方案，无需打开命令提示符或终端并使用键入的命令来操作 Anaconda。你可以使用 Navigator 来启动应用程序、在[Anaconda.org](http://Anaconda.org)或本地 Anaconda 仓库中搜索软件包、管理`conda`环境、通道和软件包，以及访问大量的培训材料。它适用于 Windows、macOS 和 Linux。

### 启动 Navigator

在 Windows 上，安装程序会为 Navigator 创建一个开始菜单快捷方式。对于通过`.sh`安装程序安装 Anaconda 的 Linux 或 macOS（如我们之前所做的），请打开终端并输入`anaconda-navigator`。如果你在 macOS 上使用了 GUI（`.pkg`）安装程序，请点击 Launchpad 中的 Navigator 图标。

#### "主页"选项卡

Navigator 打开时显示的窗口类似于图 1-4 所示。应用程序图块，例如 Jupyter Notebook 和 Spyder 的图块，在你的视图中可能排列方式不同。

![Image](img/01fig04.jpg)

*图 1-4：Anaconda Navigator 的"主页"选项卡*

你看到的初始窗口是"主页"选项卡➊。其他页面列在"主页"下方，包括"环境"、"学习"和"社区"。启动 Navigator 时，你将从 base（root）环境➋开始。环境只是用于隔离和管理软件包的文件夹或目录。base 环境是安装 Anaconda 的文件夹，例如 Windows 上的`C:\Users\<your_username>\anaconda3\`。

可滚动的主屏幕上排列着各种应用程序的方形图块，如 Datalore、Spyder、命令提示符等➌。每个图块包含一个徽标图标、应用程序名称、应用程序描述，以及根据当前状态显示的"启动"➍或"安装"➎按钮。每个图块右上角的"齿轮"图标还可以让你安装应用程序，以及更新、移除或安装特定版本。Anaconda 的优点在于，当它安装应用程序时，会自动查找并安装该应用程序运行所需的所有依赖项（其他软件包），并在弹出窗口中显示这些依赖项的列表。

如果你从 Anaconda Prompt 命令行界面安装软件包或工具，Navigator 的"主页"选项卡可能不会反映该更改。要确保此选项卡始终是最新的，你可以点击右上角的"刷新"按钮➏。

在"主页"选项卡的左下角，你可能会看到 Anaconda Nucleus 的链接➐。你可以在这里加入，或使用右上角的按钮➑登录现有账户。请注意，此按钮可能名为"Sign in"或"Connect"。只有当你要通过云共享项目访问 Anaconda Nucleus，或访问[Anaconda.org](http://Anaconda.org)等仓库时，才需要登录。

#### "环境"选项卡

现在让我们来看看"环境"选项卡（图 1-5）。要打开它，请点击"主页"下方的**Environments**链接➊。在这里，你可以管理`conda`环境，并从 Anaconda、`conda` forge 和其他站点安装和卸载库。我们将在第 2 章中详细介绍这些内容。

![Image](img/01fig05.jpg)

*图 1-5：Anaconda Navigator 的"环境"选项卡*

此时，你应该只能看到 base（root）环境➋。显示的其他环境，如"Levy"、"golden_spiral"和"penguins"，是我之前使用屏幕底部的"创建"按钮➌创建的。请注意，还有其他用于克隆、导入和移除环境的按钮。较新的版本可能会显示一个额外的按钮，用于将环境备份到云端。

一次只能有一个环境处于活动状态。点击环境链接会停用当前环境（如"base"），并激活你点击的环境（如"penguins"）。屏幕更新可能需要几秒钟。屏幕的右半部分现在会显示该环境中已安装的软件包列表，以及描述和版本号。另请注意，你可以使用"主页"选项卡上拉菜单中的应用程序来更改环境。

如果你点击"已安装"下拉菜单，你会看到"未安装"、"可更新"、"已选择"和"全部"➍等选项。在屏幕底部，你会看到当前已安装和可用的软件包数量➎。对于 base 环境，Anaconda 预安装的软件包可能会随时间略有变化，因此你看到的数字可能有所不同。

**注意**

*你还可以通过访问[`docs.anaconda.com/anaconda/packages/pkg-docs/`](https://docs.anaconda.com/anaconda/packages/pkg-docs/)来查看 Anaconda 预安装了哪些软件包。你需要知道你的操作系统和 Python 版本。*

当你选择**Not installed**时，你会看到 Anaconda 提供但当前未在所选环境中安装的软件包列表。要查看来自其他来源的软件包，例如`conda-forge`，只需点击**Channels**按钮➏并选择或添加新通道（图 1-6）。*通道*只是`conda`查找软件包的路径。其他处理软件包的选项包括更新已启用通道的软件包列表（更新索引）和搜索软件包。

![Image](img/01fig06.jpg)

*图 1-6："通道"下拉菜单可让你添加、更新和删除通道。*

要从活动环境中移除软件包，请点击软件包旁边的复选框（图 1-7）。这会打开一个菜单，提供诸如标记软件包以待移除或安装特定版本号等选项，后者会打开另一个菜单。

![Image](img/01fig07.jpg)

*图 1-7：标记软件包以执行操作*

我们将在下一章中更多地讨论管理软件包的内容。你还可以访问 Anaconda 文档以获取更多相关信息（[`docs.anaconda.com/anaconda/navigator/tutorials/manage-packages/`](https://docs.anaconda.com/anaconda/navigator/tutorials/manage-packages/)）。

#### "学习"选项卡

在"学习"选项卡（图 1-8）上，你可以了解更多关于 Navigator、Anaconda 平台和开放数据科学的信息。要打开它，请点击"主页"下方的**Learning**链接➊。

![Image](img/01fig08.jpg)

*图 1-8：Anaconda Navigator 的"学习"选项卡*

点击"文档"、"培训"、"网络研讨会"或"视频"按钮➋可查看相关的图块项目➌。你可以同时打开所有类别。要关闭高亮显示的类别，只需再次点击它。点击图块项目按钮将在浏览器窗口中打开它➍。按钮选项包括"阅读"、"查看"和"探索"。

#### "社区"选项卡


 
在 Community 选项卡（图 1-9）上，你可以了解与 Navigator 相关的活动、免费支持论坛和社交网络信息。要打开它，请点击 Home 下方的 `Community` 链接 ➊。

![Image](img/01fig09.jpg)

*图 1-9：Anaconda Navigator 的 Community 选项 fcc 选项卡*

点击 Events、Forum 或 Social 按钮 ➋ 会切换显示的内容块。根据内容块的类型，你可以 Learn More ➌、Explore ➍ 或 Engage ➎。点击内容块按钮会在浏览器窗口中打开它。

#### File 菜单

Navigator 屏幕左上角的 File 菜单包含一些选项，可让你设置首选项（图 1-10）和退出程序。macOS 用户会在 Preferences 菜单中看到额外的选项，包括 Services（用于链接到计算机的系统首选项菜单）、Hide Anaconda-Navigator（用于隐藏 Navigator 窗口）、Hide Others（用于隐藏除 Navigator 外的所有窗口）以及 Show All（用于显示所有窗口）。有关 Preferences 菜单选项的详细说明，请参阅 *[`docs.anaconda.com/anaconda/navigator/overview/`](https://docs.anaconda.com/anaconda/navigator/overview/)*。

Quit 选项会关闭 Navigator 并释放 Anaconda 使用的内存资源。

至此，Anaconda Navigator 的概述已经完成。你可以在官方文档 *[`docs.anaconda.com/anaconda/navigator/`](https://docs.anaconda.com/anaconda/navigator/)* 中找到更多信息。在下一章中，我们将使用 Navigator 以及命令行界面来设置 conda 环境，使你的项目保持在一个个独立、安全且有条理的环境中。

![Image](img/01fig10.jpg)

*图 1-10：Windows 上的 Anaconda Navigator File ▸ Preferences 菜单*

## 小结

Anaconda 安装到你的计算机上后，你现在可以轻松访问 Python 及其数以千计的有用包生态系统。你也成为了 Anaconda 社区的一员，拥有存储选项、大量的学习机会，以及上传和分享你自己构建的包的能力。最后，你已经熟悉了 Navigator 界面，可以用点击操作方便地运行 Anaconda。

# 2 使用 Conda 环境保持井井有条

![image](img/common.jpg)

你的每个 Python 项目都应该有自己的 conda 环境。Conda 环境让你可以使用任何版本的任何包，包括 Python，而不会有兼容性冲突的风险。你可以根据项目需求来组织包，而不是用不必要的包把基础目录弄得杂乱无章。而且你可以与他人分享你的环境，让他们能够完美地复现你的项目。

上一章介绍的 Anaconda Navigator 提供了一个易于点击操作的界面来管理环境和包。为了获得更强的控制力，conda 还允许你在 Anaconda Prompt（适用于 Windows）或终端（适用于 macOS 或 Linux）中使用文本命令来执行类似的任务。

在本章中，我们将同时使用 Navigator 和 conda 来创建 conda 环境、安装包、管理包、删除环境等等。在开始之前，让我们更仔细地了解一下为什么 conda 环境很有用。

## 理解 Conda 环境

你可以将 conda 环境视为独立的 Python 安装。图 2-1 中的货船所代表的 `conda environment manager`（conda 环境管理器）将每个环境视为一个安全的集装箱。每个"集装箱"可以拥有自己特定版本的 Python 以及运行特定项目所需的任何其他包。这些集装箱实际上只是你 eventual 计算机目录树中的专用目录。

![Image](img/02fig01.jpg)

*图 2-1：conda 环境和包管理器的概念示意图*

如 图 2-1 所示，你的计算机上可以加载不同版本的 Python 以及同一库的不同版本。如果它们位于不同的环境中，它们将被隔离，不会相互冲突。这一点很重要，因为你可能会接手一些遗留项目，这些项目只能使用某些包的旧版本运行。

图 2-1 中的起重机所代表的 `conda package manager`（conda 包管理器）负责查找包并将其安装到你的环境中。将每个包想象成装在集装箱中的独立物品，就像那箱你早该回收的沉重的《国家地理》杂志。

包管理器确保你拥有包的最新稳定版本，或你指定的某个版本。它还会查找并加载主包需要运行的所有 *dependencies*（依赖项），且版本正确匹配。依赖项就是提供支持功能的另一个 Python 包。例如，Matplotlib（用于绘图）和 pandas（用于数据分析）都建立在 NumPy（Numerical Python，数值 Python）之上，没有 NumPy 就无法运行。因此，最好尽可能同时安装项目所需的所有包，以避免依赖冲突。

如果你担心在每个 conda 环境中安装包会造成空间管理不善，请放心。不会创建副本。Conda 将包下载到一个包缓存中，每个环境链接到此缓存中的相应包。

默认情况下，这个包缓存位于你的 Anaconda 发行版的 `pkgs` 目录中。要找到它，请打开 Anaconda Prompt 或终端（参见 第 1 章 中的说明）并 aving 输入 `conda info`。根据你的操作系统，你可以在以下位置找到包缓存：`C:\Users\<username>\anaconda3\pkgs`（Windows）、`~/opt/anaconda3`（macOS）或 `/home/<username>/anaconda3/pkgs`（Linux）。

当然，这里的 `<username>` 指的是你的个人用户名。所示的 macOS 位置适用于图形化安装。如果你使用 shell 安装 Anaconda，可以在 `/Users/<username>/anaconda3` 找到它。无论如何，`conda info` 命令都会显示其位置。

**注意**

*默认情况下，每个用户都有自己的包缓存，不与其他人共享。可以设置共享包缓存来节省磁盘空间并减少安装时间。如果你想在多个用户之间共享包，请参阅 [`docs.anaconda.com/anaconda/user-guide/tasks/shared-pkg-cache/`](https://docs.anaconda.com/anaconda/user-guide/tasks/shared-pkg-cache/) 上的说明。*

你还可以使用 `conda info` 命令（或 `conda info --envs`）来显示你的 conda 环境存储在哪里。例如，在 Windows 中，默认位置是 `C:\Users\<username>\anaconda3\envs`。

base 环境在安装 Anaconda 时默认创建，它包含一个 Python 安装以及 conda 的核心系统库和依赖项。作为一般准则，*避免在 base 环境中安装额外的包*。如果你需要为新项目安装额外的包，请先创建一个新的 conda 环境。

**CONDA 和 PIP**

你偶尔会遇到无法用 conda 安装的包。在这种情况下，你需要使用 Python *package management system (pip)*（包管理系统 pip）来安装。Conda 和 pip 的工作方式类似，但有两个例外。首先，pip 仅适用于 Python，而 conda 适用于多种语言。其次，pip 从 *Python Package Index*（*[`pypi.org/`](https://pypi.org/)*），即 *PyPI* 安装包，而 conda 从 *Anaconda repository*（*[`repo.anaconda.com/`](https://repo.anaconda.com/)*）和 *[Anaconda.org](http://Anaconda.org)*（*[`anaconda.org/`](https://anaconda.org/)*）安装包。你也可以使用 pip 在活动 conda 环境中从 PyPI 安装包。为了方便起见，conda 会在你创建的每个新环境中自动安装一份 pip。


 
遗憾的是，当 `conda` 和 `pip` 一起用于创建环境时，可能会出现问题，尤其是当这两个工具多次交替使用时，会产生难以复现的状态。这些问题大多源于这样一个事实：`conda` 与其他包管理器一样，对其未安装的包控制能力有限。同时使用 `conda` 和 `pip` 时，请遵循以下一般准则：

* 先安装可通过 `conda` 获取的包，然后再安装需要使用 `pip` 的包。
* 不要在 root 环境中运行 `pip`。
* 如需更改，请从头重新创建 `conda` 环境。
* 将 `conda` 和 `pip` 的需求保存在环境（文本）文件中。

有关此问题的更多详情，请参阅 [`www.anaconda.com/blog/using-pip-in-a-conda-environment/`](https://www.anaconda.com/blog/using-pip-in-a-conda-environment/)。有关 `pip` 的更多信息，请参阅 [`packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment`](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment)。我们将在本章稍后介绍如何创建需求文本文件。

## 使用 Navigator 管理 Conda 环境

设置你的第一个 `conda` 环境非常简单。在接下来的章节中，我们将使用 Anaconda Navigator 图形界面来管理 `conda` 环境。在本章稍后，我们将在 Anaconda Prompt（或终端）中使用 `conda` 来完成相同的操作。Anaconda Prompt 和 Navigator 在第 1 章中已作介绍。

### 启动 Navigator

在 Windows 中，打开开始菜单并点击 Anaconda Navigator 桌面应用。在 macOS 中，打开 Launchpad 然后点击 Anaconda-Navigator 图标。在 Linux 中，打开终端窗口并输入 `anaconda-navigator`。

Navigator 启动时会自动检查新版本。如果看到"Update Application"消息框询问是否更新 Navigator，请点击 `Yes`。有关 Navigator 界面的回顾，请参阅第 1 章。

### 创建新环境

在 Navigator 中，选择 `Environments` 选项卡，然后点击 `Create` 按钮。这将打开"Create New Environment"对话框（图 2-2）。由于这是你的第一个环境，将其命名为 `my_first_env`。

![Image](img/02fig02.jpg)

*图 2-2：Navigator 的"Create New Environment"对话框*

注意图 2-2 中的 Location 信息。默认情况下，`conda` 环境存储在 Anaconda 安装目录下的 `envs` 文件夹中。因此，使用 Navigator 时必须为每个环境指定唯一的名称。也可以通过命令行界面在其他位置创建环境。我们将在本章稍后"指定环境位置"一节（第 37 页）中介绍此选项。

安装的第一个包是 Python。默认情况下，这与下载和安装 Anaconda 时使用的 Python 版本相同。如果你想安装其他版本，可以使用下拉菜单进行选择。

点击 `Create`。大约一分钟后，你应该能在 Environments 选项卡中看到新环境。你现在应该有两个环境：`base (root)` 和 `my_first_env`。名称右侧的箭头表示 `my_first_env` 现在是活动环境（图 2-3）。*活动*意味着这是你当前正在使用的环境，你加载的任何包都将放入此文件夹。点击列表中的名称即可激活该名称并停用其他环境。

![Image](img/02fig03.jpg)

*图 2-3：Navigator Environments 选项卡上新创建的活动环境（my_first_env）*

Environments 选项卡中还列出了 `my_first_env` 中已安装的包及其版本号（图 2-4）。在窗口底部，你可以看到已安装 12 个包。这些都是与 Python 相关的包。随着时间的推移，包的数量可能会发生变化，因此你看到的数字可能有所不同。

![Image](img/02fig04.jpg)

*图 2-4：Navigator Environments 选项卡上初始安装的包列表*

恭喜你，刚刚创建了你的第一个 `conda` 环境！你可以立即开始使用 Python。但如果你需要额外的包，例如 `pandas` 和 `NumPy`，则必须在此环境中安装它们。那么让我们开始吧。

### 管理包

创建环境后，你可以使用 Environments 选项卡查看已安装的包、检查可用的包、查找并安装特定包，以及更新和移除包。

#### 查找和安装包

要查找已安装的包，通过点击其名称激活你要搜索的环境（见图 2-3）。如果右侧窗格中已安装包的列表很长且不想滚动，可以在 Search Packages 框中开始输入包的名称。这将减少显示的包数量，直到只剩下你想要的包。

要查找未安装的包，通过点击其上方的下拉菜单并选择 `Not installed` 来更改右侧窗格中显示的包（见图 2-5）。

![Image](img/02fig05.jpg)

*图 2-5：Navigator Environments 选项卡上可用但未安装的包列表*

如图 2-5 左下角所示，创建新环境后当前有 8,601 个包自动可用（此数字可能会随时间变化，因此你看到的数字可能不同）。要查看更多包，可以使用 Environments 选项卡上的 Channels 按钮添加频道。

点击 `Channels` 打开对话框（图 2-6）。然后，输入 `conda-forge` 以访问 conda-forge 社区频道。该频道由数千名贡献者组成，他们为各种软件提供包（更多信息请参阅 [`conda-forge.org/docs/user/introduction.html`](https://conda-forge.org/docs/user/introduction.html)）。

![Image](img/02fig06.jpg)

*图 2-6：使用 Channels 对话框添加 conda-forge*

按 `ENTER` 键，然后点击 `Update channels` 按钮以添加 `conda-forge`（图 2-7）。

![Image](img/02fig07.jpg)

*图 2-7：使用 Channels 对话框更新频道*

Environments 选项卡右侧的窗格现在应该会刷新，显示你有数万个包可用。你可以点击对话框中对应的垃圾桶图标来移除频道（见图 2-7）。

**注意**

*如果 Anaconda 没有你想要的包，你可以尝试从 Python 包索引（[PyPI.org](http://PyPI.org/)）使用 `pip` 安装它，`conda` 默认会在 `conda` 环境中安装 `pip`（参见第 24 页的"Conda 和 PIP"边栏）。*

请记住，我们想要添加 `NumPy` 和 `pandas`。由于 `NumPy` 是 `pandas` 的依赖项，它已包含在 `pandas` 的依赖列表中。因此，你只需安装 `pandas`。在右侧窗格顶部的搜索框中输入 `pandas`（图 2-8）。然后，点击 `pandas` 包旁边的复选框，并点击右下角的 `Apply`。要同时安装多个包，请在点击 Apply 之前点击每个对应包的复选框。

![Image](img/02fig08.jpg)

*图 2-8：在 Environments 选项卡上查找并安装 pandas 包*

将打开一个新对话框，片刻后显示 `pandas` 所依赖的包列表（图 2-9）。如你所见，`NumPy` 也在其中。点击 `Apply` 按钮完成 `pandas` 的安装。


 
如果你切换到“已安装”列表，已安装包的数量会增加，列表中会同时包含 `pandas` 和 `NumPy`。注意，你可能需要清空“搜索包”框才能看到完整列表。

![Image](img/02fig09.jpg)

*图 2-9：待安装包列表，包含依赖项*

你可能会注意到，一些主要库似乎在未安装列表中重复出现。例如，你可以在 `matplotlib` 和 `matplotlib-base` 之间选择（图 2-10）。`-base` 选项通常是轻量级版本，用于像 `Matplotlib` 这样的包被其他包作为依赖使用时。因此，它可能无法完全正常工作；所以，在安装 `Matplotlib` 或 `NumPy` 等包时，不应安装这种 `-base` 版本。这样，你可以确保一切正常工作，不会有意外情况。

![Image](img/02fig10.jpg)

*图 2-10：在未安装包列表中，matplotlib 库有两个选项*

### 更新和移除包

随着时间的推移，已安装包的新版本可能会发布。要检查这些更新，请在“环境”选项卡右窗格的顶部选择 `可更新` 筛选器（图 2-11）。你看到的列表可能与所示的不完全一致。

![Image](img/02fig11.jpg)

*图 2-11：“环境”选项卡的右窗格，显示有可用更新的已安装包*

在这个例子中，`Python` 版本已过时，让我们将其更新到当前版本。如果你的版本已经是最新的，请尝试更新“可更新”列表中的另一个包。

首先，点击 `Python` 旁边的复选框，然后从弹出菜单中选择 `标记为更新`（图 2-12）。

![Image](img/02fig12.jpg)

*图 2-12：点击包复选框，打开更新和移除包的菜单*

点击右下角的 `应用` 按钮。这将打开“更新包”窗口，显示哪些包将被修改，哪些将被安装（图 2-13）。

![Image](img/02fig13.jpg)

*图 2-13：更新 Python 的“更新包”窗口*

点击 `应用` 继续。几分钟后，`Python` 将从“可更新”列表中消失。将筛选器改为 `已安装`，你会看到 `Python` 的版本已经改变。基础（root）环境中的 `Python` 版本没有改变，因为你所做的所有更改仅针对 *活动的* conda 环境，即 *my_first_env*。

你不应无缘无故地更新包，因为其他包可能依赖于旧版本。如果你确实以这种方式破坏了环境，也不必太担心；你可以使用环境文件来恢复它，我们将在本章后面讨论。

如果你想安装包的*特定版本*，点击已安装包名称旁边的复选框，并使用 图 2-12 中的菜单。点击 `标记为安装特定版本`，然后从出现的弹出窗口中选择版本号。点击 `应用` 启动安装。

如果可更新包列表很长，你不想逐个点击复选框，可以使用命令行来提高效率。在“环境”选项卡上，点击活动环境名称旁边的三角形箭头（参见 图 2-3）。然后，选择 `打开终端` 并输入以下内容：

```
conda update --all
```

系统会显示将要更新的包列表，并询问你是否继续。在本章后面，当我们查看命令行界面时，会更详细地讨论这个命令。我们还将讨论如何锁定或冻结包，使其不更新。

要从环境中移除包，点击其复选框，选择 `标记为移除` 选项（参见 图 2-12），然后点击 `应用`。这将移除该包，*包括其依赖项*。最后一点很重要。如果你从 *my_first_env* 中移除 `pandas`，`NumPy` 也会被移除！要防止这种情况，你需要在安装 `pandas` 之前显式安装 `NumPy`。

### 复制环境

“环境”窗格底部的“克隆”和“导入”按钮（图 2-14）分别用于精确复制环境和从规格文件创建新环境。要克隆环境，首先必须通过点击其名称来激活该环境。使用“导入”时，系统会提示你为新环境命名并指定规格文件。我们将在本章后面“复制和共享环境”一节中更深入地介绍如何从文件创建新环境。

![Image](img/02fig14.jpg)

*图 2-14：“环境”选项卡中间窗格底部的按钮可帮助你管理 conda 环境。*

### 备份环境

在较新版本的 Anaconda Navigator 中，你可能会在“导入”按钮旁边看到“备份”按钮。此按钮允许你将环境备份到云端，并将其导入回来。你可以用它来检查点你的工作、保留副本以进行灾难恢复，或在不同机器之间迁移。你需要有一个 Anaconda Nucleus 账户。详情请访问 [`www.anaconda.com/blog/keeping-your-conda-environments-safe-and-secure-with-your-anaconda-nucleus-account/`](https://www.anaconda.com/blog/keeping-your-conda-environments-safe-and-secure-with-your-anaconda-nucleus-account/)。

### 移除环境

要删除 conda 环境，首先点击要移除的环境名称，然后点击“环境”选项卡底部的 `移除` 按钮（带垃圾桶图标）（图 2-14）。随后会弹出一个窗口，显示该环境的位置并要求确认。

在删除环境之前，最好创建一个环境文件，以便在需要时可以恢复它。我们将在后面的章节中介绍如何操作。

还要注意，环境是文件夹，你存储在该文件夹中的任何数据在移除环境时都会被删除。你应该将数据保存在单独的文件夹或多个文件夹中。

## 使用命令行界面处理 Conda 环境

你也可以在*命令行界面*（*command line interface*），或 *CLI*（发音为 *Clie*）中处理 conda 环境。高级用户可能更喜欢这种基于文本的界面所提供的控制，而不是 Navigator 提供的点击功能。

### 启动命令行界面

在 Windows 中，使用“开始”菜单启动 Anaconda Prompt；在 macOS 或 Linux 中，打开终端窗口。在 CLI 中，`conda` 命令是管理环境和各种包安装的主要接口。与 Navigator 类似，你可以用它来执行以下操作：

* 查询和搜索 Anaconda 包索引和当前 Anaconda 安装
* 创建和管理 conda 环境
* 在现有 conda 环境中安装和更新包

与 Navigator 一样，你应该先创建一个新的 conda 环境或激活现有环境。表 2-1 列出了一些更有用的单行 `conda` 命令，用于处理环境。这些命令让你能够复现和增强 Navigator 中的功能。你需要将全大写的单词替换为具体的名称。例如，对于 `ENVNAME`，你应该替换为环境的实际名称，如 *my_first_env*。你还可以将许多以两个破折号（`--`）开头的命令选项缩写为单个破折号加上选项的首字母。换句话说，你可以使用 `-n` 代替 `--name`，`-e` 代替 `--envs`。我们将在后面的章节中更详细地介绍这些命令。


 
 **表 2-1：** 用于环境管理的实用 `conda` 命令

| **命令** | **说明** |
| --- | --- |
| `conda help` | 显示 `conda` 位置参数的说明 |
| `conda info` | 验证安装、版本号、目录位置 |
| `conda update --name base conda` | 将 `conda` 更新到当前版本 |
| `conda create --name ENVNAME python` | 创建新环境并安装 Python |
| `conda create --name ENVNAME python=3.x` | 使用特定 Python 版本创建新环境 |
| `conda create --prefix path\ENVNAME` | 在指定的磁盘位置创建新环境 |
| `conda activate ENVNAME` | 激活指定名称的环境 |
| `conda activate path\to\environment-dir` | 激活指定磁盘位置的环境 |
| `conda deactivate` | 停用当前环境 |
| `conda list` | 列出活动环境中的所有包及其版本 |
| `conda list --name ENVNAME` | 列出指定名称环境中的所有包及其版本 |
| `conda list --revisions` | 列出活动环境的版本历史 |
| `conda install -n ENVNAME --revision REVNUM` | 将环境恢复到之前的版本 |
| `conda remove --name ENVNAME --all` | 删除已停用的环境 |
| `conda create --clone ENVNAME --name NEWENV` | 精确复制一个环境 |
| `conda env export --name ENVNAME > envname.yml` | 将环境导出为可读的 YAML 文件 |
| `conda env create --file ENVNAME.yml` | 从 YAML 文件创建环境 |
| `conda list --explicit > pkgs.txt` | 导出包含精确版本的环境（针对单一操作系统） |
| `conda create --name NEWENV --file pkgs.txt` | 基于精确的包版本创建环境 |

有关完整命令列表，请参阅 [conda 速查表](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf)。

**注意**

*本章假设你已按照第 1 章中的说明安装了 Anaconda。这样做可以确保 Anaconda 正确添加到你的 `PATH` 中，`PATH` 是指定计算机上可执行程序所在目录集合的环境变量。这对于在 macOS 和 Linux 的终端中使用 `conda` 命令非常重要。*

### 创建新环境

鉴于我们已经使用 Navigator 创建了 `my_first_env`，现在让我们创建一个名为 `my_second_env` 的新 `conda` 环境。在 Anaconda Prompt 窗口或终端中，输入以下内容：

```
conda create --name my_second_env python
```

这将使用当前版本的 Python 创建一个新环境。当询问是否继续时，输入 `y`（在本章中继续执行此操作）。

**注意**

*你可以通过在命令末尾添加 `--yes` 或 `-y` 标志来禁用确认提示。这在自动化流程时很有帮助，但应避免在日常工作中使用，以减少出错的可能性。*

如果你想安装特定版本的 Python，比如 3.9，可以使用以下命令（但现在不要运行）：

```
conda create --name my_second_env python=3.9
```

这个命令有些微妙。因为我们在指定 Python 版本时使用了*单个*等号（`=`），结果是 Python 3.9 分支中的*最新*版本（例如 Python 3.9.4）。要获得*精确的* Python 3.9，必须在指定版本号时使用双等号（`==`）。

要在创建环境时安装多个包，请将它们列在 Python 安装之后（现在也不要这样做）：

```
conda create --name my_second_env python numpy pandas
```

要激活新环境，请输入以下内容：

```
conda activate my_second_env
```

接下来，让我们检查环境是否已创建并处于活动状态：

```
conda env list
```

这将生成 图 2-15 中所示的列表。星号（`*`）标记活动环境。你还可以看到我们在上一节中使用 Navigator 创建的 `my_first_env`，以及我之前创建的一些环境，其中一些我们将在本书后面使用。

为了让你始终清楚哪个环境处于活动状态，命令提示符现在会包含环境的名称（图 2-15 中的第一行）。

要查看当前环境中已安装的包列表，请输入 `conda list`。这将返回包名称、版本、构建和通道信息。要查看*非活动*环境的内容，例如 `my_first_env`，请使用 `conda list -n my_first_env`。请记住，`-n` 只是 `--name` 的简写。

![Image](img/02fig15.jpg)

*图 2-15：Anaconda Prompt 窗口中 `conda env list` 命令的输出*

### 指定环境位置

你创建的 `conda` 环境默认存储在 Anaconda 安装目录下的 `envs` 文件夹中。例如，在我的 Windows 机器上，我们刚刚创建的环境存储在 `C:\Users\hanna\anaconda3\envs\my_second_env`。（我的妻子 Hannah 设置了这台电脑；因此，她被列为用户。）

然而，也可以将环境存储在其他位置。这让你可以将 `conda` 环境放在项目文件夹中，并始终将其命名为类似 `conda_env` 的名称（图 2-16）。

![Image](img/02fig16.jpg)

*图 2-16：在默认位置之外存储 `conda` 环境的示例目录树*

要在默认 `envs` 文件夹之外创建 `conda` 环境，请将 `--name`（`-n`）标志替换为 `--prefix`（`-p`）：

```
conda create -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

要激活该环境，请运行以下命令：

```
conda activate D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

将 `conda` 环境放在项目目录中有几个好处。首先，你可以立即确定项目是否使用了隔离环境。其次，它使你的项目自成一体，而不是将环境、数据以及 Jupyter 笔记本等存储在不同且不相关的位置。第三，你可以对所有环境使用相同的名称，例如 `conda_env`，使它们对任何人来说都一目了然。

与默认位置的环境一样，你的新环境在使用 `conda env list` 和 `conda info -e` 命令时也会显示出来，但它不会有官方名称，例如 `my_first_env` 或 `base`（参见 图 2-17 中的 `*`）。

![Image](img/02fig17.jpg)

*图 2-17：`conda info -e` 命令的输出，显示 `D:\` 驱动器上的活动环境*

毫不奇怪，在创建 `conda` 环境时指定默认位置以外的安装路径也有一些缺点。例如，`conda` 将无法使用 `--name` 标志找到你的环境。例如，要列出位于默认位置的 `my_first_env` 的内容，你只需输入以下内容：

```
conda list -n my_first_env
```

对于其他位置的环境，你必须使用 `--prefix` 标志加上完整路径：

```
conda list -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

另一个问题是，你的命令提示符现在会以活动环境的*绝对路径*而不是环境的*名称*作为前缀。这可能会导致一些冗长而笨重的提示，如 图 2-17 中的第一行所示。


 
你可以通过修改 `.condarc` 文件中的 `env_prompt` 设置，强制 conda 始终使用环境名称作为提示符。`.condarc` 是 conda 的配置文件，这是一个可选的运行时配置文件，允许高级用户配置 conda 的各个方面，例如搜索软件包的通道。你可以在 [`conda.io/projects/conda/en/latest/user-guide/configuration/index.html`](https://conda.io/projects/conda/en/latest/user-guide/configuration/index.html) 的文档中了解更多信息。

如果你想修改（或创建）`.condarc` 文件以缩短 shell 提示符中的长前缀，请使用以下命令：

```
conda config --set env_prompt ′({name})′
```

现在，无论环境存储在哪里，你都将在提示符中只看到环境名称。如果你使用通用的 `conda_env` 名称，这并不会提供太多信息，而且你可能会面临混淆并在错误的环境中工作的风险。因此，你可能希望坚持使用长前缀格式，或者为每个环境名称附加项目名称，例如 `conda_env_penguins` 或 `conda_env_covid`。

### 管理软件包

创建环境后，你可以使用 conda 检查所有可用的软件包、查找特定软件包并安装它，以及更新和移除软件包。正如"启动 Navigator"部分所述，你应该同时安装项目所需的所有软件包，以确保没有依赖冲突。

表 2-2 列出了一些用于处理软件包的有用的 conda 命令。该表主要显示在活跃环境中工作的命令，因为这被认为是最佳实践。你需要将所有大写的单词替换为具体的名称。

**表 2-2：** 用于处理软件包的有用的 conda 命令

| **命令** | **描述** |
| --- | --- |
| `conda search PKGNAME` | 在当前配置的通道中搜索软件包 |
| `conda search PKGNAME=3.9` | 在配置的通道中搜索特定版本 |
| `conda search PKGNAME --info` | 获取软件包的详细信息，包括其依赖项 |
| `conda install PKGNAME` | 在活跃环境中安装软件包的当前版本 |
| `conda install PKGNAME=3.4.2` | 在活跃环境中安装特定版本的软件包 |
| `conda install PKG1 PKG2 PKG3` | 在活跃环境中安装多个软件包 |
| `conda install -c CHANNELNAME PKGNAME=3.4.2` | 在活跃环境中从指定通道安装特定版本 |
| `conda uninstall PKGNAME` | 从活跃环境中移除软件包 |
| `conda update PKGNAME` | 在活跃环境中更新特定软件包 |
| `conda update --all` | 在活跃环境中更新所有可更新的软件包 |
| `conda list` | 列出活跃环境中的所有软件包 |
| `conda list anaconda` | 显示已安装 Anaconda 发行版的版本号 |
| `conda clean --all` | 移除未使用的缓存文件，包括未使用的软件包 |
| `conda config --show` | 查看 conda 配置文件 |
| `PKGNAME 参 --version` | 显示已安装软件包的版本号 |

有关完整的命令列表，请参阅 [`docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf`](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf) 上的"conda 速查表"。

#### 安装软件包

使用 conda 安装软件包的推荐方式是从活跃环境内部进行。或者，你可以通过使用 `--name` 或带有目录路径的 `--prefix` 标志从环境外部安装软件包。这种方法并不推荐。这不仅更麻烦，而且你可能会面临在错误的环境中安装软件包的风险。

为了演示如何使用 conda 查找和安装软件包，让我们向 `my_second_env` 添加两个软件包：Matplotlib（用于绘图）和 pillow（用于处理图像）。首先，激活环境：

```
conda activate my_second_env
```

安装时最好指定每个软件包的版本。这将帮助你在将来想要重建或共享项目时，明确捕获环境中的内容。由于我们不需要使用旧版本的 Matplotlib 或 pillow，让我们搜索该软件包以查看其当前版本号：

```
conda search matplotlib
```

这将返回 Matplotlib 所有可用版本的长列表，在下面的示例中为了简洁起见进行了截断。最右侧的列代表通道信息。当然，版本号会随时间变化，因此你会看到不同的列表：

```
--snip--
matplotlib                     3.3.4  py39haa95532_0  pkgs/main
matplotlib                     3.3.4  py39hcbf5309_0  conda-forge
matplotlib                     3.4.1  py37h03978a9_0  conda-forge
matplotlib                     3.4.1  py38haa244fe_0  conda-forge
matplotlib                     3.4.1  py39hcbf5309_0  conda-forge
matplotlib                     3.4.2  py37h03978a9_0  conda-forge
matplotlib                     3.4.2  py38haa244fe_0  conda-forge
matplotlib                     3.4.2  py39hcbf5309_0  conda-forge
```

`pkgs/main` 通道是 conda `defaults` 通道中的最高优先级通道，默认设置为 Anaconda 仓库。在此示例中，请注意 defaults 通道有 Matplotlib 3.3.4，而 conda-forge 通道有 Matplotlib 3.4.2。

conda-forge 上的软件包可能比 defaults 通道上的更新，而且你可以在 conda-forge 上找到 defaults 中没有的软件包。然而，使用 defaults 通道，你可以确定可用的软件包已经过兼容性检查，因此它是"最安全"的选择。

如果你不指定通道，Anaconda 将自动使用 `.condarc` 文件中优先级配置列表顶部的通道。要查看你的通道列表，请输入：

```
conda config --show channels
```

这将产生以下输出：

```
channels:
  - conda-forge
  - defaults
```

如本示例中所配置的，Anaconda 将首先在 conda-forge 通道中查找软件包。

如果所需的软件包在最高优先级通道中，即使列表中下一个通道中有更新的版本可用，它也会被安装。在这种情况下，如果你在不指定版本或通道的情况下安装 Matplotlib，你最终会获得最新的可用版本，因为 conda-forge 具有最高优先级。

当我为 pillow 软件包重复上述操作时，我看到两个通道使用相同的版本（8.2.0），因此通道并不重要。现在，让我们在 `my_second_env` 中一起安装这两个软件包，指定最新版本（使用此处显示的版本号，或将其更新为你当前的版本）：

```
conda install matplotlib=3.4.2 pillow=8.2.0
```

现在让我们验证安装：

```
conda list
```

你应该能看到软件包的正确版本以及 conda-forge 源通道。然而，defaults 通道在"Channel"列中将显示为空白。

如果你想让 conda 安装任何列出通道中软件包的最新版本，可以使用以下命令关闭通道优先级顺序：

```
conda config --set channel_priority: false
```

你可以通过使用 `--channel` 标志和通道名称来强制 conda 使用特定通道，如下所示（对于 defaults 通道）：

```
conda install -c defaults matplotlib=3.3.4
```

要获取该通道上可用的最新版本，你可以省略版本号，尽管这并不推荐。

要更改配置文件中通道列表的成员资格和排序，你可以使用 `--remove`、`--append` 和 `--prepend` 等标志。通常，你会希望 defaults 通道位于顶部，因此让我们通过先移除它然后再添加回来将其上移：


 
 ```
conda config --remove channels defaults
conda config --prepend channels defaults
```

**注意**

*你可以通过在 [`anaconda.org/`](https://anaconda.org/) 注册并上传自己的 conda 软件包来添加自己的频道。*

如果你无法通过 Anaconda 找到所需的软件包，可以尝试 Python 软件包索引（*[`pypi.org/`](https://pypi.org/)*）。有关此资源的更多信息，请参阅 第 24 页 中的"Conda 与 PIP"边栏。当你使用 `pip` 安装软件包，然后使用 `conda list` 命令时，该软件包的频道标识将为 "`pypi`"。

最后，如果你想在每个创建的环境中安装基础软件包或一组软件包，可以编辑配置文件以自动添加它们。例如，要始终默认安装最高版本的 Python，请运行以下命令：

```
conda config --add create_default_packages python
```

现在，每次创建新的 `conda` 环境时，Python 都会默认包含在内。如果你经常进行数据科学工作，你可能还想添加 `NumPy`、`pandas` 和绘图库。你可以通过输入以下命令查看默认软件包列表：

```
conda config --show
```

要从默认软件包列表中移除某个软件包，请使用 `--remove` 标志代替 `--add`。你也可以在命令提示符下使用 `--no-default-packages` 标志覆盖此选项。

有关编辑配置文件的更多选项，请输入 `conda config --help`。有关安装软件包和管理频道的更多信息，请访问 *[`docs.conda.io/`](https://docs.conda.io/)*，并分别搜索"installing with conda"和"managing channels"。

### 更新和移除软件包

随着时间的推移，已安装软件包的新版本可能会变得可用。以下命令将帮助你保持环境最新。

首先，确保 `conda` 是最新的，通过运行以下命令（从任何位置）：

```
conda update -n base conda
```

要检查活动环境中特定软件包（如 `pip`）是否有可用更新，请输入：

```
conda update pip
```

如果有可用更新，你将看到新软件包的信息，如版本、构建、内存需求和频道，并会提示你接受或拒绝更新。

要将活动环境中的所有软件包更新到当前版本，请输入：

```
conda update --all
```

要更新非活动环境，请输入以下内容，其中 `ENV_NAME` 是环境的名称：

```
conda update -n ENV_NAME --all
```

尽管 `update` 命令试图使所有内容尽可能新，但它可能无法将所有软件包升级到最新版本。如果你的环境中存在冲突的约束条件，Anaconda 可能会在更新时使用某些软件包的旧版本以满足依赖约束。

能力越大，责任越大。在更新 Anaconda 软件包本身时要小心，因为此元软件包的升级发布频率低于其他软件包。因此，你可能会在更新时无意中降级软件包。另外，永远不要尝试在基础（根）环境中管理一组确切的软件包。后者是特定 `conda` 环境的工作。

有关这些主题的更多信息，请参阅 *[`www.anaconda.com/blog/keeping-anaconda-date/`](https://www.anaconda.com/blog/keeping-anaconda-date/)*、*[`docs.anaconda.com/anaconda/install/update-version/`](https://docs.anaconda.com/anaconda/install/update-version/)* 和 *[`www.anaconda.com/blog/whats-in-a-name-clarifying-the-anaconda-metapackage/`](https://www.anaconda.com/blog/whats-in-a-name-clarifying-the-anaconda-metapackage/)*。

**注意**

*可以通过创建例外列表并将其保存为名为 `pinned.txt` 的文件，放在环境的 `conda-meta` 目录中，来阻止某些软件包更新。你可以在 [`docs.conda.io/`](https://docs.conda.io/) 的"Preventing packages from updating (pinning)"中了解更多信息。*

要从活动环境中*移除*软件包（如 `Matplotlib`），请输入：

```
conda remove matplotlib
```

要同时移除多个软件包，请将它们一个接一个地列出。现在让我们为 *my_second_env* 执行此操作：

```
conda remove matplotlib pillow
```

要从非活动环境中移除相同的软件包，请使用 `--name`（`-n`）标志提供环境的名称：

```
conda remove -n ENV_NAME matplotlib
```

请记住，由于出错的可能性增加，不鼓励以这种方式处理非活动环境。无论你使用 Navigator 还是 `conda`，都很容易忘记自己正在哪个环境中工作，从而导致各种混乱。

要验证更新和移除软件包的结果，请在活动环境中使用 `conda list` 命令。

### 复制和共享环境

你可以通过克隆环境或使用列出其内容的特殊文件来精确复制环境，这使得与他人共享环境、存档或恢复已删除版本变得容易。

#### 克隆环境

复制环境最简单的方法是使用 `--clone` 标志。例如，要生成 *my_second_env* 的精确副本，名为 *my_third_env*，请使用以下命令：

```
conda create --name my_third_env --clone my_second_env
```

要验证结果，请输入：

```
conda env list
```

#### 使用环境文件

你也可以通过记录环境的内容来复制环境。*环境文件*是一个文本文件，列出了环境中安装的所有软件包和版本，包括使用 `pip` 安装的软件包。这有助于你恢复环境并与他人共享。

环境文件使用 *YAML*（`.yml`）编写，这是一种人类可读的数据序列化格式，用于数据存储。YAML 最初代表"Yet Another Markup Language"，但现在代表"YAML Ain't Markup Language"，以强调它不仅仅是文档标记工具。

要生成环境文件，你必须先激活环境，然后导出环境。以下是为 *my_second_env* 创建文件的方法：

```
conda activate my_second_env
conda env export > environment.yml
```

你可以将文件命名为任何有效的文件名，如 *my_second_env.yml*，但要小心，因为同名的现有文件将被覆盖。

默认情况下，此文件会写入用户目录。对于我的 Windows 设置，这是 `C:\Users\hanna`。以下是文件内容（具体版本和日期已替换为 x，因为这些值是时间相关的，你的输出可能会有所不同）：

```
name: my_second_env
channels:
  - conda-forge
  - defaults
dependencies:
  - ca-certificates=202x.xx.x=h5b45459_0
  - certifi=202x.xx.x=py39hcbf5309_1
  - openssl=1.1.1k=h8ffe710_0
  - pip=21.1.x=pyhd8ed1ab_0
  - python=3.x.x=h7840368_0_cpython
  - python_abi=3.x=1_cp39
  - setuptools=49.x.x=py39hcbf5309_3
  - sqlite=3.xx.x=h8ffe710_0
  - tzdata=202x=he74cb21_0
  - vc=14.c=hb210afc_4
  - vs20xx _runtime=14.28.29325=h5e1d092_4
  - wheel=0.xx.x=pyhd3deb0d_0
  - wincertstore=0.x=py39hcbf5309_1006
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

你现在可以将此文件通过电子邮件发送给同事，他们可以完美地重现你的环境。如果他们使用不同的操作系统，你可以使用 `--from-history` 标志生成一个可在跨平台工作的文件：

```
conda env export --from-history > environment.yml
```

新的环境文件如下所示：

```
name: my_second_env
channels:
  - conda-forge
  - defaults
dependencies:
  - python
prefix: C:\Users\hanna\anaconda3\envs\my_second_env
```

在这种情况下，环境文件仅包含你明确要求安装的软件包，如 `Python`，而不包含它们的依赖项。解决依赖关系可能会引入可能无法跨平台兼容的软件包，因此它们未被包含。


 
还记得我说过，安装包时最好指定版本号，即使你想安装最新版本？看看上一个环境文件列表中的`-python`：*没有版本号*。当你使用 history 标志时，环境文件会包含*你要求的精确内容*。由于没有指定版本，你告诉`conda`安装当前版本的 Python。如果有人在你文件生成后、新版本 Python 发布时使用你的文件，他们不仅无法复现你的环境（假设你没有更新），而且他们还*不会知道*自己没有复现！

有了`environment.yml`文件后，你可以用它来重新创建环境。例如，同事可以通过输入以下命令来复制`my_second_env`：

```
conda env create -n my_second_env -f \directory\path\to\environment.yml
```

你也可以将文件中的包添加到另一个环境中，只需提供环境名称，这里用`ENV_NAME`表示：

```
conda env update -n ENV_NAME -f \directory\path\to\environment.yml
```

有关环境文件的更多信息，包括如何手动创建它们，请访问[`conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#sharing-an-environment/`](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#sharing-an-environment/)。

### 使用规格文件

如果你的环境不包含使用`pip`安装的包，你也可以使用*规格文件*在同一操作系统上复现`conda`环境。要创建规格文件，先激活一个环境，例如`my_second_env`，然后输入以下命令：

```
conda list --explicit > exp_spec_list.txt
```

这会生成以下输出，为简洁起见进行了截断：

```
# This file may be used to create an environment using:
# $ conda create --name <env> --file <this file>
# platform: win-64
@EXPLICIT
https://conda.anaconda.org/conda-forge/win-64/ca-certificates-202x.xx.x-h5b45459_0.tar.bz2
https://conda.anaconda.org/conda-forge/noarch/tzdata-202xx-he74cb21_0.tar.bz2
--snip--
```

要使用此文本文件重新创建`my_second_env`，请运行以下命令：

```
conda create -n my_second_env -f \directory\path\to\exp_spec_list.txt
```

注意，`--explicit`标志确保目标平台在文件中注明，在本例中是第三行的`# platform: win-64`。

### 恢复环境

由于`conda`会记录对环境的全部更改历史，你随时可以回滚到之前的版本。要查看可用版本列表，首先激活环境，然后输入以下内容：

```
conda list --revisions
```

在修订列表中，包名称前的加号（`+`）表示该包被添加，减号（`–`）表示被卸载，名称前没有符号表示被更新。

要将环境恢复到之前的版本，例如`rev 3`，使用以下命令：

```
conda install --revision 3
```

或者，输入以下内容：

```
conda install --rev 3
```

如果你恢复到较早的修订版本，该修订版本将获得自己的编号，因此你仍然可以恢复到更早的版本。例如，如果修订列表显示八个修订版本，而你恢复到修订版本 6，当你重新生成修订列表时，你会看到九个修订版本。修订版本 9 将与修订版本 6 完全相同。

### 删除环境

要删除`conda`环境，首先必须通过运行以下命令将其停用：

```
conda deactivate
```

然后，要删除已停用的环境，请运行此命令，将`ENVNAME`替换为环境名称：

```
conda remove -n ENVNAME --all
```

或者，你可以运行以下命令：

```
conda env remove -n ENVNAME --all
```

要验证删除是否成功，请运行：

```
conda env list
```

你也可以使用 info 命令来验证：

```
conda info -e
```

被删除的环境应该不在环境列表中。

请记住，对于 Anaconda 的`envs`文件夹之外的环境，你需要包含目录路径：

```
conda remove -p PATH\ENVNAME --all
```

### 清理包缓存

随着时间的推移，当你创建和删除环境、安装和卸载包时，你的`anaconda3`文件夹会占用越来越多的磁盘空间。你可以通过清理包缓存来回收部分空间。如第 22 页的"理解 Conda 环境"中所述，这是存放所有已安装包的文件夹。

要清理包缓存，请从任何环境运行`conda clean`命令。要预览它标记为删除的文件，可以进行模拟运行：

```
conda clean --all --dry-run
```

要确认执行，请使用：

```
conda clean --all
```

这将从`pkgs`目录下删除索引缓存、未使用的缓存包（不再与任何环境关联的包）、tarball（组合并压缩多个文件的文件）和锁定文件。Windows 用户在运行此命令后需要重新启动。

有关运行`conda clean`的更多选项，请参见[`docs.conda.io/projects/conda/en/latest/commands/clean.html`](https://docs.conda.io/projects/conda/en/latest/commands/clean.html)。

## 小结

每个 Python 项目都应该有自己的`conda`环境，以保持你的工作有条理、相互隔离、保持最新、可复现且可共享。虽然 Anaconda Navigator 提供了简单的点击式环境操作，但你还是需要学习一些命令行接口命令以实现完全控制。

# 3 在 Jupyter Qt Console 中进行简单脚本编写

![image](img/common.jpg)

*Jupyter Qt 控制台*是一款轻量级应用程序，它融合了终端的简洁性与仅 GUI 才能实现的功能，例如查看内联图形。它专为快速测试想法、探索数据集和完成教程而设计，而非用于长时间的交互式使用。

当我说 Qt 控制台是"轻量级"时，我的意思是它占用内存小，不会给 CPU 带来负担。同样，它也不会用令人困惑的大量控件和选项让用户不知所措。界面简洁清爽（图 3-1），很像 Python 自带的交互式 shell，但有许多改进。这些改进包括行号、打开多个标签页的能力、支持富媒体输出（如图像、视频、音频和交互元素）、跨会话的命令历史检索、带语法高亮的正确多行编辑、会话导出等等。

![Image](img/03fig01.jpg)

*图 3-1：Jupyter Qt 控制台，带有两个标签页（内核 0 和内核 1）和一个内联图形*

接下来的章节将对 Qt 控制台进行广泛的介绍。如需更深入的学习，你可以在[`qtconsole.readthedocs.io/`](https://qtconsole.readthedocs.io/)找到官方文档。

## 安装 seaborn

如果你想复现本章中展示的图表，你需要安装`seaborn`数据可视化库。使用上一章创建的`my_first_env` `conda`环境。

打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后输入以下内容：

```
conda activate my_first_env

conda install seaborn
```

你还需要了解多行编辑的知识，相关内容可以在本章后面的"多行编辑"部分找到。

## 使用 Navigator 安装和启动 Jupyter Qt Console

使用 Anaconda Navigator 安装 Jupyter Qt Console 有两种方法。如果第一种方法遇到问题，请尝试第二种。


 
最简单的方法是使用 Home 选项卡上的 Qt Console 磁贴。首先，在 Home 选项卡顶部附近的 **Applications on** 下拉菜单中选择环境名称来激活环境（图 3-2）。在本例中，我们使用的是上一章创建的 `my_first_env`。接下来，点击 Qt Console 应用磁贴上的 **Install** 按钮。你可能需要向下滚动 Home 选项卡才能找到该磁贴。

![Image](img/03fig02.jpg)

*图 3-2：Anaconda Navigator 的 Home 选项卡，显示活动环境（my_first_env）和 Qt Console 磁贴*

**注意**

*忽略名为 `jupyter console` 的软件包。这个版本的控制台纯粹基于终端，不涉及用于图形的 Qt。*

片刻之后，Install 按钮应该会变为 Launch 按钮。点击此按钮启动控制台。请注意，尽管 Home 选项卡上的磁贴带有 IPython (IP[y]) 图标，但控制台窗口的名称是 Qt Console。

如果由于某种原因你在 Home 选项卡上看不到安装磁贴，请点击 **Environments** 选项卡，将视图切换为 **Not installed**，在 **Search Packages** 框中搜索 `qtconsole`，然后点击列表中 `qtconsole` 旁边的按钮（图 3-3）。

![Image](img/03fig03.jpg)

*图 3-3：通过 Environments 选项卡安装 Jupyter Qt 控制台*

接下来，点击屏幕底部的 **Apply** 按钮，然后在弹出的窗口中点击 **Apply**。你现在应该在 Home 选项卡上看到 Qt Console 磁贴了（图 3-3）。如果没有，请尝试点击 Home 选项卡右上角的 **Refresh** 按钮。

通过在每个环境中安装 Qt 控制台，你将能够导入和使用该环境中的其他软件包。

### 使用 CLI 安装和启动 Jupyter Qt 控制台

要通过 CLI 而非 Anaconda Navigator 在新环境中安装 Jupyter Qt 控制台，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后激活 conda 环境。让我们为上一章创建的 `my_first_env` 执行此操作：

```
conda activate my_first_env
```

接下来，使用 `conda` 安装控制台：

```
conda install qtconsole
```

注意待安装软件包列表中的 PyQt。该库支持在同一窗口中使用图形和代码，这也解释了 Jupyter Qt 控制台中 "Qt" 的含义。在提示时输入 `Y` 以完成安装。

要启动程序，请输入：

```
jupyter qtconsole
```

如果控制台没有自动出现，请检查你的任务栏。稍后，如果你想更新该应用，请输入以下命令：

```
conda update qtconsole
```

**注意**

*如果你同时打开了 Navigator 和 Anaconda Prompt（或终端），并在它们之间进行操作，在使用 `conda` 安装或删除软件包后，你需要点击 Navigator 主屏幕上的 Refresh 按钮。这将更新 Navigator 应用磁贴上的 Install 和 Launch 按钮，使其显示正确的状态。*

### Qt 控制台控件

Qt 控制台是*交互式*的，这意味着它的行为类似于电子计算器。你输入的任何指令都会立即执行。事实上，你可以将控制台用作计算器：

```
In [1]: 5 * 2 + (10 / 2)
Out[1]: 15.0
```

注意控制台如何标记输入与输出，并包含行号。虽然在这本黑白书中看不到，但 Qt 控制台还使用不同的颜色来区分关键字、注释、错误消息等。这种颜色编码称为*语法高亮*，可帮助你从视觉上对代码进行分类。

你还可以选择浅色或深色背景。事实上，现在正是尝试一些屏幕配置选项的好时机，看看哪种最适合你。

#### 选择语法样式

在 Jupyter Qt 控制台窗口顶部，点击 **View** ▸ **Syntax Style**。你会看到大约 36 种样式类型，包括流行的 `emacs`、`vim` 和 `vs` 样式。选择一种，然后输入你在 图 3-4 中看到的代码，这样你就能看到该主题的一些颜色选择。除非另有说明，本书使用默认的语法样式。

要比较样式，请使用 **File** ▸ **New Tab with New kernel** 打开新标签页。然后使用 **Window** ▸ **Rename Current Tab** 为当前显示的样式命名标签页（例如 图 3-4 中的 "Monokai"）。你可以将代码从一个标签页复制到另一个标签页，以查看高亮显示的变化。

![Image](img/03fig04.jpg)

*图 3-4：Monokai 语法样式*

如果从命令行启动 Jupyter Qt 控制台，你可以同时指定样式。例如，要选择 Monokai，请输入以下命令：

```
jupyter qtconsole --style monokai
```

当然，无需指定默认样式。

你甚至可以配置控制台并设置自己的样式（参见 *[`qtconsole.readthedocs.io/_/downloads/en/stable/pdf/`](https://qtconsole.readthedocs.io/_/downloads/en/stable/pdf/)* 中的 "Colors and Highlighting" 和 "Fonts"）。

#### 使用键盘快捷键

Jupyter Qt 控制台支持键盘快捷键，或称为*键绑定*，包括熟悉的用于复制和粘贴的 `CTRL-C` 和 `CTRL-V`（表 3-1）。你可以通过点击 **Help** ▸ **Show QtConsole help** 来启动键绑定列表。要退出帮助，请使用 `ESC` 键。

**表 3-1：** Jupyter Qt 控制台中一些常用的键绑定

| **键绑定** | **说明** |
| --- | --- |
| `CTRL-C` | 将高亮文本复制到剪贴板，不带提示符 |
| `CTRL-SHIFT-C` | 将高亮文本复制到剪贴板，带提示符 |
| `CTRL-V` | 从剪贴板粘贴文本 |
| `CTRL-Z` | 撤销 |
| `CTRL-SHIFT-Z` | 重做 |
| `CTRL-S` | 保存为 HTML/XHTML |
| `CTRL-L` | 清除终端 |
| `CTRL-A` | 转到行首 |
| `CTRL-E` | 转到行尾 |
| `CTRL-U` | 从光标删除到行首 |
| `CTRL-K` | 从光标删除到行尾 |
| `CTRL-P` | 上一行（类似上箭头） |
| `CTRL-N` | 下一行（类似下箭头） |
| `CTRL-F` | 向前（类似右箭头） |
| `CTRL-B` | 向后（类似左箭头） |
| `CTRL-D` | 删除下一个字符，如果输入为空则退出 |
| `ALT-D` | 删除下一个词 |
| `ALT-BACKSPACE` | 删除上一个词 |
| `CTRL-.` | 强制重启内核 |
| `CTRL-+` | 增大字体大小 |
| `CTRL-hyphen` | 减小字体大小 |
| `CTRL-T` | 打开新标签页并新建内核 |
| `CTRL-SHIFT-P` | 打印 |
| `F11` | 切换全屏模式 |
| `CTRL-R` | 重命名当前标签页 |
| `ALT-R` | 重命名窗口 |

更有用的快捷键之一是上下箭头键。它们让你可以循环浏览已输入的行，以便再次使用。

#### 使用标签页和内核

Jupyter Qt 控制台支持多个标签页，你可以从 **File** 菜单中打开。你必须选择一个内核选项，即执行代码的活动"计算引擎"。有三种选择：

**New tab with new kernel** 打开带有新 IPython 内核的新标签页。

**New tab with same kernel** 创建加载在特定标签页上的父内核的子内核。在父标签页上初始化的对象在两个标签页中都可以访问。

**New tab with existing kernel** 打开新标签页，并让你选择 IPython 以外的内核。

#### 打印和保存

如果你是那种喜欢将程序打印到纸上并用红笔编辑的"老派"人士，你会喜欢 **File** ▸ **Print** 命令，它会产生一份代码的硬拷贝，与控制台中的显示一致。

你可以使用 **File** ▸ **Save to HTML/XHTML** 将 Qt 控制台会话保存为 HTML 或 XHTML 文件。如果有任何内联图形或图像，你可以选择将它们写入外部 PNG 文件。PNG 图像可以保存在外部文件夹中，也可以内联以创建更大但更可移植的文件。在 Windows 中，外部文件夹名为 `ipython_files`，存储在 HTML 文件位置下方。


 
使用 XHTML 选项时，你的图表将以 SVG 文件形式内联显示。要将内联图表的格式从默认的 PNG 格式切换为 SVG，请参阅 *[`qtconsole.readthedocs.io/`](https://qtconsole.readthedocs.io/)* 中的"Saving and Printing"。

虽然 Qt 控制台是为交互式工作设计的，但你可以从保存的 HTML/XHTML 文件或从外部文本编辑器中复制代码到控制台再次运行。不过，你需要去掉所有的输出行，而且你会丢失行号格式（对比 图 3-5 和 图 3-1）。

![Image](img/03fig05.jpg)

*图 3-5：从 HTML 文件中复制代码并在新的 Qt 控制台会话中再次运行*

你还可以使用 `%load` 魔法命令来获取任何脚本，例如文本文件或现有的 Python 文件，并将其内容粘贴为 Qt 控制台中的下一个输入。然后你可以编辑它或按原样执行它。

**注意**

*魔法命令是 IPython 在普通 Python 代码基础上添加的特殊增强功能，用于简化加载文件等常见任务。在 Qt 控制台中使用的行魔法命令以百分号（`%`）为前缀。*

要了解 `%load` 命令的工作原理，请打开你所在平台的文本编辑器并输入以下内容：

```
print()
print("This is just a test.")
```

`print()` 函数是 Python 的内置例程（小程序），用于将输出打印到屏幕。我们将在 第 11 章 中更详细地介绍函数。

将其保存为 `test.py` 或 `test.txt`。在 Qt 控制台中，输入 `%load` 加上文件路径，如我在 图 3-6 中的示例所示。按 `ENTER` 加载文件，再按一次执行代码。

![Image](img/03fig06.jpg)

*图 3-6：使用 `%load` 魔法命令从文本文件加载并执行代码*

`%load` 命令还可以从其他来源加载代码，例如 URL。

表 3-2 列出了一些常用的魔法命令。你可以在 *[`ipython.readthedocs.io/en/stable/interactive/magics.html`](https://ipython.readthedocs.io/en/stable/interactive/magics.html)* 上阅读更多相关信息。

从这个例子可以看出，你不需要什么花哨的工具来编写 Python 程序；一个简单的记事本应用程序就足够了。但你可以做得更好。专门用于编程的文本编辑器，如 Emacs、Vim、IDLE、Notepad++、Sublime Text 等，都具有内置功能，可以帮助你更高效地编码。我们将在下一章介绍 Spyder 的文本编辑器。

**表 3-2：** 常用行魔法命令

| **命令** | **说明** |
| --- | --- |
| `%cd` | 更改当前工作目录 |
| `%cls`（或 `%clear`） | 清除屏幕 |
| `%conda` | 在当前内核中运行 conda 包管理器 |
| `%load` | 将代码加载到当前前端 |
| `%lsmagic` | 列出当前可用的魔法函数（按 `ESC` 退出） |
| `%matplotlib` qt | 在交互式 Qt 窗口中显示 Matplotlib 图表，而非内联显示 |
| `%pprint` | 切换美化打印的开启/关闭 |
| `%precision` | 设置美化打印的浮点精度 |
| `%pwd` | 返回当前工作目录路径 |
| `%quickref` | 显示魔法函数的参考材料（按 `ESC` 退出） |
| `%reset` | 从会话内存中移除所有变量 |
| `%timeit` | 对 Python 语句或表达式的执行进行计时 |
| `%MAGIC?` | 在魔法命令后添加"?"可显示其文档字符串 |

### 多行编辑

*多行编辑*是一个在终端中不可用但 Qt 控制台支持的有用功能。它让你可以使用 `CTRL-ENTER` 代替 `ENTER` 来输入多行而不执行它们。

**注意**

*本书使用 Windows 惯例。macOS 用户在使用键盘快捷键时，应将 `CONTROL` 键替换为 `COMMAND` 键，将 `ALT` 键替换为 `OPTION` 键。*

如果你仔细观察 图 3-1 中的代码，你会发现第 4 行看起来有些奇怪。第二行没有编号；相反，它前面有三个点：

```
In [4]: chart = sns.FacetGrid(tips, row='day', ...
   ...: chart.map(sns.kdeplot, 'tip');
```

因为我在输入第 4 行后按了 `CTRL-ENTER`，所以该行没有执行。因此，我能够在绘制图表之前完整地定义它。如果我独立输入并执行这些行，就会得到 图 3-7 所示的不可接受的结果。

![Image](img/03fig07.jpg)

*图 3-7：单独执行每一行会导致图表在没有数据的情况下绘制*

此外，在多行代码块的任何位置，你都可以使用 `SHIFT-ENTER` 强制执行它（无需转到末尾）。

多行编辑是一个方便的功能，它使 Jupyter Qt 控制台与更基本的解释器区别开来。它非常适合短代码片段，但随着程序变长，你会需要真正的文本编辑器所带来的效率和持久性。

## 小结

Jupyter Qt 控制台是一个轻量级应用程序，用于编写代码片段、快速探索数据集和测试想法，以及完成编程教程。对于编写大型持久性程序，你会想使用其他编码工具，如 Jupyter Notebook、JupyterLab 或 Spyder。

# 4 使用 SPYDER 进行严肃脚本编写

![image](img/common.jpg)

*Scientific Python Development IDE (Spyder)* 是一个开源交互式开发环境，*由*科学家*为*科学家设计。它将众多专业工具（如文本编辑器、调试器、分析器、代码检查器和控制台）集成到一个全面的软件开发工具中。

Spyder 是为重型工作而构建的，因此比上一章介绍的 Jupyter Qt 控制台具有更大的系统占用和更复杂的界面（图 4-1）。但这并不意味着你不能将其用于小任务。它既包含用于执行临时代码的控制台，也包含用于编写任何大小的持久、易于编辑的脚本的文本编辑器。我们在本书 第二部分 中使用 Spyder，该部分提供了 Python 编程入门，以防你需要学习 Python 或复习某些概念。

![Image](img/04fig01.jpg)

*图 4-1：Scientific Python Development IDE (Spyder)*

一般来说，如果你计划编写复杂的程序或开发应用程序，你会想使用 Spyder 或类似的 IDE。

## 使用 Anaconda Navigator 安装和启动 Spyder

Spyder 已预装在你的 `base` 环境中。要使用 Anaconda Navigator 在其他环境中安装它，首先通过在 Home 选项卡顶部附近的 **Applications on** 下拉菜单中选择环境名称来激活该环境（图 4-2）。在此示例中，我们使用在 第 2 章 中创建的 `my_first_env`。接下来，点击 Spyder 应用图块上的 **Install** 按钮进行安装。你可能需要向下滚动 Home 选项卡才能找到该图块。

几分钟后，Install 按钮应变为 Launch 按钮。点击它以启动 Spyder。请记住，如果你想安装特定版本的 Spyder，请点击图块右上角的齿轮图标以查看可用版本号列表。

有关安装 Spyder 的更多信息，请参阅 *[`docs.spyder-ide.org/current/installation.html`](https://docs.spyder-ide.org/current/installation.html)* 上的安装指南。

![Image](img/04fig02.jpg)

*图 4-2：Anaconda Navigator 的 Home 选项卡，显示活动环境（my_first_env）和 Spyder 图块*

## 使用 CLI 安装和启动 Spyder

Spyder 已预装在你的 `base` 环境中。要使用 conda 在新环境中安装它，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中）并激活 conda 环境。让我们通过输入以下命令来为 `my_first_env` 执行此操作：

```
conda activate my_first_env
```

接下来，使用 conda 安装 spyder：

```
conda install spyder
```


 
要安装特定版本，例如 `5.0.3`，请输入：

```
conda install spyder=5.0.3
```

要从命令行启动 Spyder，请输入：

```
spyder
```

有关安装 Spyder 的更多信息，请参阅安装指南 [`docs.spyder-ide.org/current/installation.html`](https://docs.spyder-ide.org/current/installation.html)

## 从“开始”菜单启动 Spyder

在大多数平台上，官方文档建议从 Anaconda Navigator 启动 Spyder。然而，在 Windows 中，推荐的方法是从“开始”菜单启动 Spyder（图 4-3）。

![Image](img/04fig03.jpg)

*图 4-3：Windows“开始”菜单中 Anaconda3 文件夹下的 Spyder 安装项*

在那里，你应该能看到 `Anaconda3` 文件夹下所有 Spyder 安装及其加载环境的列表。

## 配置 Spyder 界面

图 4-4 展示了标注了主要窗格和工具栏的 Spyder 界面。请注意，我已将其外观从"出厂设置"视图进行了调整，以便进行本教程的讲解，并使其在黑白印刷的书籍中更易于查看。不要被众多的控件和窗格吓倒。Spyder 可以像你希望的那样简单或复杂。

为了让你更容易跟上，让我们将你的屏幕配置成更接近 图 4-4 所示的样子。首先，在"首选项"窗口中设置语法高亮主题，可以通过以下方式之一：在 Windows 和 Linux 中点击顶部工具栏的 `Tools` ▸ `Preferences`；在 macOS 中点击 `Python/Spyder` ▸ `Preferences`；或者点击屏幕顶部主工具栏上的扳手图标（图 4-4）。

找到 Syntax highlighting theme 菜单，选择 `Spyder` 选项，然后点击 `Ok`。这将把背景设置为白色（如果你的眼睛比较敏感，可以使用 `Spyder Dark`）。请注意，你有许多代码高亮颜色可供选择，就像你在上一章中使用 Jupyter Qt 控制台时一样。

![Image](img/04fig04.jpg)

*图 4-4：标注了关键组件的 Spyder 界面*

现在，让我们将"文件资源管理器"窗格移到屏幕左侧。从界面顶部的工具栏中，点击 `View` ▸ `Unlock panes and toolbars`。这样你就可以像移动桌面上的窗口一样拖动它们。在右上角的窗格中，找到标有 `Files` 的灰色选项卡并点击它。右上角的窗格现在应该显示文件资源管理器窗口。抓住它的顶部，将其拖到界面左侧，如 图 4-4 所示。你可以抓住窗格的边缘来调整它们的大小。

从顶部工具栏，点击 `Run` ▸ `Run profiler`，然后点击 `Source` ▸ `Run code analysis`。这些应该会自动作为选项卡出现在右上角的窗格中，如 图 4-4 所示。使用分析器，你可以测量代码的运行时间；而代码分析则用于检查风格违规和潜在的 bug。

要保存此布局或任何布局，在顶部工具栏选择 `View` ▸ `Window layouts` ▸ `Save current layout`，并为该布局指定一个唯一的名称。这将成为你启动 Spyder 时的默认布局。要选择其他布局，请在 `View` ▸ `Window layouts` 下查找。

如你所见，Spyder 具有高度的可配置性。你可以通过将窗格拖出 Spyder 来取消停靠。你可以分别使用 `View` ▸ `Panes` 和 `View` ▸ `Toolbars` 来打开和关闭窗格及工具栏。随着时间的推移，你的界面会不断演变，成为独一无二的专属界面。只是记得保存那个窗口布局！

在接下来的章节中，我们将介绍如何在不同环境中使用 Spyder、设置 Spyder 项目，以及使用 Spyder 的窗格和工具栏。其他不错的参考资料包括 Spyder 主页（[`www.spyder-ide.org/`](https://www.spyder-ide.org/)）、文档（[`docs.spyder-ide.org/current/index.html`](http://docs.spyder-ide.org/current/index.html)）和常见问题解答（[`docs.spyder-ide.org/5/faq.html`](https://docs.spyder-ide.org/5/faq.html)）。

## 在环境和包中使用 Spyder

Spyder 与其他包一样，必须安装在*某个* conda 环境中。这意味着如果你尝试导入并使用与 Spyder 不在同一环境中的包，就会出错。为了处理这个问题，让我们来看看简单但资源消耗大的*简单方法*，以及更轻量但更复杂的*模块化方法*。

### 简单方法

在环境中使用 Spyder 最简单的解决方案是直接将 Spyder 安装到每个 conda 环境中，并从那里运行，就像我们在前面的安装示例中所做的那样。这适用于所有版本的 Spyder，并且在 IDE 安装后应该不需要额外的配置。不幸的是，这会导致需要管理多个安装，而且不如其他替代方案灵活或可配置。

例如，假设你在 1 月份启动一个新项目并创建一个新环境，将当前版本的 Spyder 安装到该环境中。六个月后，也就是 7 月，你启动另一个项目，并将 Spyder 加载到该项目的新环境中。这个版本的 Spyder 可能比你 1 月份安装的版本更新。此时，你的 `pkgs` 文件夹中有两个独立的 Spyder 安装占用了空间。如果你不需要保留旧版本，一个选择是在你的环境中运行 `conda update spyder`，将它们全部更新到当前版本，然后运行 `conda clean -all` 来删除任何未链接到环境的版本。

如果你不打算大量使用 Spyder，如果你不会同时处理很多项目，或者如果你的系统没有严重的资源限制，你可能会发现简单方法是一个合适的解决方案。它当然符合*科学优先，编程次之*的理念。否则，请查看下一节中的模块化方法。

### 模块化方法

处理现有环境的另一种方法是将 Spyder 安装在一个位置，然后更改其默认的 Python 解释器。解释器是位于每个 conda 环境文件夹中的 `python.exe` 文件。根据你的系统，你可能会看到它被称为 `python.exe`、`pythonw.exe`、`python` 或 `pythonw`。

使用模块化方法，你只需安装一次 Spyder，并将其放在一个专用的环境中（我们称之为 `spyder_env`）。这样，你可以独立于其他包进行更新，避免冲突。你可以执行 Spyder 的最小安装，也可以执行包含所有可选依赖项的完整安装以获得完整功能。

让我们使用命令行来创建专用环境并执行完整安装，添加 NumPy、pandas 等包：

```
conda create -n spyder_env spyder numpy scipy pandas matplotlib sympy cython
```

从现在开始，你将从这个专用环境启动 Spyder。

为了允许 `spyder_env` 中的 Spyder 包导入和使用另一个环境中的包，你必须将轻量级的 `spyder_kernels` 包安装到另一个环境中，可以使用 Navigator 或 conda 进行安装。例如，我们还没有在 第 2 章 中创建的 `my_second_env` 中安装 Spyder。要在那里使用 Spyder，请激活该环境并运行如下安装命令：

```
conda activate my_second_env
conda install spyder_kernels
```

现在，你可以将运行在 `spyder_env` 中的 Spyder 应用程序指向 `my_second_env` 中的解释器，这样它就能找到并使用安装在 `my_second_env` 中的包了。


 
要在 Spyder 中更改 Python 解释器，请点击`状态`栏中当前环境的名称（参见图 4-4），然后选择`在首选项中更改默认环境`（也可以使用主工具栏上的"扳手"图标）。在"首选项"对话框中，选择`Python 解释器`，然后点击`使用以下 Python 解释器`旁边的单选按钮（图 4-5）。从下拉列表中选择环境，或使用文本框（或文本框右侧的"选择文件"图标）提供您想要使用的 Python 解释器的路径。

![Image](img/04fig05.jpg)

*图 4-5：使用"首选项"对话框更改 Python 解释器*

点击`确定`以更改解释器，然后点击顶部工具栏上的`控制台` ▸ `重启内核`以使更改生效。状态栏（`状态`）上的环境名称应从`spyder_env`变为`my_second_env`（图 4-6）。现在，无论 Spyder 包的位置在哪里，Spyder 都可以从选定的环境中查找和导入包。

![Image](img/04fig06.jpg)

*图 4-6：Spyder 状态栏显示 Python 解释器的源环境名称*

请注意，如果您将解释器更改为未安装 Spyder 或`spyder-kernels`包的环境，则在尝试重启控制台时会收到错误消息。同样，如果您尝试启动新控制台，您将收到图 4-7 中所示的提示信息。

![Image](img/04fig07.jpg)

*图 4-7：在没有 spyder-kernels 包的环境中启动新控制台会产生有用的错误消息。*

正如您所想象的，使用多个环境的模块化方法可能会变得繁琐，而且您可能会忘记自己正在哪个环境中工作。Spyder 的某些功能（如变量资源管理器）可能无法正确处理特定数据类型。而且，如果您需要在特定项目中锁定特定版本的 Spyder，您可能最终不得不运行多个 Spyder 安装，以便其他项目使用最新版本。

有关模块化方法的更多详细信息，请参阅 Spyder 开发团队关于在 Spyder 中使用环境和包的指南：[`github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder/`](https://github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder/)。

## 使用项目文件和文件夹

Spyder 允许您创建特殊的`项目文件`来存储您所做的所有工作。这些文件可帮助您保持井然有序，并让您稍后重新加载项目以无缝地继续工作。项目通过 Spyder 顶部工具栏上的`项目`菜单进行管理（打开、关闭、创建等）。

### 在新目录中创建项目

要在新目录中创建新的项目文件，请在顶部工具栏上点击`项目` ▸ `新建项目`。这将打开图 4-8 所示的"创建新项目"对话框。将新项目命名为`my_spyder_proj`，选择磁盘位置，然后点击`创建`。

![Image](img/04fig08.jpg)

*图 4-8："创建新项目"对话框*

这将创建图 4-9 所示的目录结构。除了所示的文件夹外，Spyder 还将创建八个文件来帮助它管理您的项目。

![Image](img/04fig09.jpg)

*图 4-9：使用 Spyder 创建新项目后的初始目录结构*

为了使您的项目保持井然有序，您可以向`my_spyder_proj`添加额外的文件夹。理想情况下，这些文件夹应使用标准化名称，名称清晰简洁，以便您可以轻松地在项目之间工作并与他人共享。我们现在就来举个例子。如果您已经有自己的系统，请随意使用。

在 Spyder 的文件资源管理器窗格中，右键点击`my_spyder_proj`，然后从弹出菜单中选择`新建` ▸ `文件夹`。在现有的`.spyproject`文件夹下方添加如下所示的文件夹，如图 4-10 所示。

![Image](img/04fig10.jpg)

*图 4-10：文件资源管理器窗格中显示的新项目文件夹*

在所示的命名格式中，`code`用于您的 Python 代码；`data`用于数据文件，如 Excel 电子表格、`.csv`文件、图像等；`documents`用于文本文档，如报告；`output`用于代码生成的图形和表格等；`misc`用于其他所有内容。

要使您的项目真正自包含，我建议将您的 conda 环境及其 Python 包列表包含在项目文件夹中。为此，请在现有目录中创建 Spyder 项目，如下一节所述。

### 在现有目录中创建项目

有时您会希望在`现有`目录中创建 Spyder 项目。一个很好的例子是当您希望将 conda 环境包含在项目中时，这样这个重要的文件夹就会与您的其他项目文件捆绑在一起，让您可以轻松地共享或归档项目。

存储在 Spyder 项目中时，环境文件夹应命名为`env`或`conda_env`之类的名称。如果您正在处理多个项目，您需要在项目名后附加项目名称（如果较长则使用缩写），例如`env_PROJ_NAME`。这样，当您从 Windows`开始`菜单启动时，您可以识别正确的 Spyder 安装。回想一下，在默认的`pkgs`文件夹之外创建环境有一些小缺点，因此在提交之前，您需要查看第 37 页上的"指定环境的位置"。

要将 conda 环境文件夹包含在您的 Spyder 项目中，我们将使用命令行同时创建项目文件夹和环境文件夹。让我们将项目文件夹命名为`spyder_proj_w_env`，并使用 conda 同时创建这两个文件夹。在此示例中，我将其放在 Windows 的`C:\Users\hanna\`文件夹下，但您可以将其放在任何您想要的位置。

**注意**

*以下说明遵循本章前面"将 Spyder 与环境和包一起使用"中描述的简单方法。如果您使用的是`模块化方法`，则只需在项目的 conda 环境中安装`spyder-kernels`包。之后，从其专用环境启动 Spyder，然后将其 Python 解释器更改为项目的 conda 环境。*

首先，如果 Spyder 当前正在运行，请使用顶部工具栏上的`文件` ▸ `退出`来退出它。接下来，打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后输入以下内容：

```
conda create -p C:\Users\hanna\spyder_proj_w_env\conda_env python=3.9 spyder=5.0.3
```

请记住，`-p`是`--prefix`的缩写，它允许您包含目录路径。我们还同时安装了 Python 和 Spyder，并按照建议指定了版本号。这代表了 Spyder 的最小安装。要安装所有可选依赖项以实现完整功能，您可以在上一个命令中的 Spyder 之后附加这些包名称（为简洁起见，我省略了版本号）：

```
numpy scipy pandas matplotlib sympy cython
```

现在，激活新环境并通过输入以下两行来启动 Spyder，将路径替换为您的环境路径：

```
conda activate C:\Users\hanna\spyder_proj_w_env\conda_env
spyder
```

此时，您可以通过从 Spyder 的顶部工具栏选择`项目` ▸ `新建项目`来创建新项目。只是这次，选择`现有目录`，将项目名称留空，并将位置设置为新项目文件夹`spyder_proj_w_env`的路径，如图 4-11 所示。

![Image](img/04fig11.jpg)

*图 4-11：使用现有目录创建新的 Spyder 项目*


 
你现在可以像上一节那样，为代码、数据等添加额外的文件夹。至此，你将拥有一个独立的项目（图 4-12）。

![Image](img/04fig12.jpg)

*图 4-12：带有嵌入式 conda 环境（conda_env 文件夹）的新 Spyder 项目*

同样，你可以使用任何你喜欢的文件组织方式，但我强烈建议不要把所有东西都直接丢进项目文件夹。这会造成混乱，尤其是在大型项目中。

### 使用项目窗格

在处理项目文件夹时，你有多种选择。图 4-10 来自 Spyder 的文件资源管理器窗格。如果你希望在使用 Spyder 时只看到项目文件夹，可以通过点击顶部工具栏的 `View` ▸ `Panes` ▸ `Project` 来打开项目窗格。要关闭文件资源管理器窗格，可以使用窗格右上角的"汉堡"图标，或者使用顶部工具栏的 `View` ▸ `Panes`，然后取消选择该窗格。

**注意**

*你也可以在 Spyder 中通过操作系统的文件资源管理器查看项目文件夹。在项目窗格或文件资源管理器窗格中，右键点击项目文件夹，然后选择 `Show in folder`。*

## 帮助窗格

无论你是初学者还是经验丰富的程序员，Spyder 的帮助窗格都很有用。要激活它，请点击 图 4-4 中右上窗格底部的 `Help` 标签。

首次启动 Spyder 时，你会在帮助窗格中看到一条消息，邀请你阅读一个简短的入门教程（图 4-13）。我强烈推荐你阅读，但如果你想稍后再看，也可以稍后通过顶部工具栏的帮助菜单来阅读。

![Image](img/04fig13.jpg)

*图 4-13：首次启动时的帮助窗格*

除了入门导览外，工具栏的帮助菜单还提供了更长的 Spyder 教程，显示在帮助窗格中（图 4-14）。你还可以观看视频、访问 Spyder 和 IPython 的文档、查看键盘快捷键摘要等。

![Image](img/04fig14.jpg)

*图 4-14：帮助菜单和显示在帮助窗格中的 Spyder 教程*

如果你在编码时保持帮助窗格打开，它可以查找、渲染并显示任何带有 *docstring*（描述性文本摘要）的对象的文档，包括模块、类、函数和方法。这让你可以直接从 Spyder 访问文档，无需中断工作流程去别处查找。

帮助窗格顶部的 Source 菜单允许你在编辑器和 IPython 控制台之间进行选择（图 4-15）。手动点击一个对象，例如 图 4-15 中的 `print()` 函数，然后按 `CTRL-I`（macOS 中为 `CMD-I`）将显示该项目的相关信息。你也可以通过在窗格顶部的 `Object` 文本框中手动输入对象名称（如 `"print"`）来获取帮助。

![Image](img/04fig15.jpg)

*图 4-15：在编辑器中使用 `print()` 函数的帮助输出，在 Windows 中通过 CTRL-I 调用*

要为编辑器和控制台都启用自动帮助，首先点击主工具栏上的扳手图标（见 图 4-4），然后选择 `Help`，并在 Automatic connections 下点击 Editor 和 IPython console 的单选按钮。之后，可以使用帮助窗格顶部的"锁"图标来开启或关闭此功能。开启后，只需在函数或方法名称后输入左括号字符（`(`），就会显示相关的帮助文档。

你还可以通过在编辑器中将鼠标悬停在对象上来访问摘要帮助。点击悬停弹窗将在帮助窗格中打开完整文档。只需确保 Source 菜单设置为 "Editor"。

最后，帮助窗格右上角的"汉堡"图标可以让你切换显示模式中的功能，如富文本或纯文本、停靠和取消停靠窗格、关闭窗口等。

## IPython 控制台

IPython 控制台位于 图 4-4 中的右下窗格，它代表与 Python 的直接连接，让你可以交互式地运行代码。我们在 第 3 章 中已经回顾了它的大部分功能，因此这里不再重复。

使用 Spyder，你可以打开多个控制台、重启内核、清除命名空间、查看历史日志、取消停靠窗口以及执行类似任务。你可以通过点击 IPython 控制台窗格顶部的命名标签、使用窗格右上角的"汉堡"图标，或点击顶部工具栏的 `Consoles` 来选择部分或全部选项。你还可以与增强型 Spyder 调试器和变量资源管理器实现完整的 GUI 集成，我们将在后面的章节中介绍。

### 使用控制台进行输出和绘图

当你使用 Spyder 的文本编辑器时，任何基于文本的输出都会显示在控制台中。同样，任何基于 Matplotlib 的图形将显示在控制台中（如你在 第 3 章 中所见），或显示在 Spyder 的绘图窗格中。绘图窗格是默认位置，但你可以通过打开 `Plots` 窗格，点击右上角的"汉堡"图标，然后取消选择 `Mute inline plotting`，来强制在控制台*内部*显示图形。你还可以通过顶部工具栏选择 `Tools` ▸ `Preferences` ▸ `IPython console` ▸ `Graphics`，然后从 Graphics backend 菜单中进行选择来控制图形显示（图 4-16）。

![Image](img/04fig16.jpg)

*图 4-16：IPython 控制台图形对话框*

如果你想保存交互式会话的记录，在控制台中显示图形是一个不错的选择。然而，如果你需要与图形交互，例如缩放、配置子图、操作文件以及使用不同格式保存它们，你会希望在新窗口中打开它。你可以通过在程序顶部的导入语句后添加魔法命令 `%matplotlib qt` 来实现这一点。

**注意**

*某些类型的图形无法在 Spyder 内部显示，而是会在浏览器或外部原生窗口中打开。这些包括基于 Web 的图形以及 Turtle 和 TKinter 窗口。*

### 在控制台中使用内核

Python 内核是执行代码的计算引擎。在控制台中有多种使用内核的选项，包括启动新内核和中断正在运行的内核。这些功能可以通过顶部工具栏的 Consoles、命名的控制台标签，或 IPython 控制台窗格上的"汉堡"图标来访问。

你还可以通过 Consoles 菜单连接到外部本地和远程内核（包括由 Jupyter Notebook 或 Qt console 管理的内核）。要了解更多信息，请参阅 *[`docs.spyder-ide.org/5/panes/ipythonconsole.html`](https://docs.spyder-ide.org/5/panes/ipythonconsole.html)*。

### 清除命名空间

Python 内核会跟踪你在编码时使用的对象，如变量和函数。在任何时候定义在控制台中的这组对象称为 *namespace*（命名空间）。为了防止命名空间变得杂乱，Spyder 允许你随时清除它。

让我们来看一个例子。图 4-17 中的左窗格是文本编辑器，右窗格是控制台。你可以用两者来编写代码。在编辑器中，我设置了 `x = 5`，然后按 `F5` 运行程序。因为我没有包含 `print()` 函数，所以看起来什么都没发生，但在内部，Python 已经为变量 `x` 赋了值 `5`。

![Image](img/04fig17.jpg)

*图 4-17：文本编辑器（左）和控制台（右）共享相同的 x 值*


 
现在我决定停下来，在控制台中测试一个编程想法。我想使用`x`值为`10`，但我忘记输入了。相反，我立即将`x`乘以`10`，得到输出`50`（图 4-17）。通常情况下，这会引发错误，因为我还没有定义`x`，但由于我之前在编辑器中已经这样做了（我认为这是一个单独的程序），`x`已经在命名空间中了。从我的角度来看，这个结果是出乎意料的。

在 tiny snippet 中调试这个问题很容易，但想象一下你正在处理更长、更复杂的程序。`x`变量的单次出现可能 buried 在 200 行代码中。即使对于小程序，一个常见的错误是运行程序，删除某些重要的东西，然后没有注意到这个错误，因为程序运行正常——被删除的对象驻留在内存中。

这些持久化对象很容易被遗忘，可能来自多种来源，包括先前执行的代码、在控制台中的交互式工作，或者库的便捷导入（Spyder 可能会自动进行一些便捷导入）。要移除这些对象并在不重启内核的情况下清除命名空间，你可以点击顶部工具栏上 Consoles 菜单下的`Remove all variables`，或者 Console 窗格中 Console 选项卡下的相应选项。你也可以在控制台中输入以下内容来移除所有变量：

```
%reset
```

如果你想查看会话全局命名空间中定义的对象，请使用：

```
dir()
```

请注意，即使移除了所有变量，仍有大约十几个内置对象会保留下来。命名空间永远不会完全为空。

作为一条规则，每当你完成一个程序的编码时，你应该先移除所有变量或启动一个新的内核，来检查程序是否能独立运行。

### 历史窗格

历史窗格（图 4-4）包含你在控制台中运行的所有命令和代码的带时间戳的记录。你可以使用此日志来追溯你的步骤并重现你的工作。然而，它不会显示输出或消息，而且如果你在编辑器窗格中运行程序，它只会显示该文件被`run`，而不会显示执行了哪些命令。无论你打开多少个控制台，都只有一个历史窗格。来自各个控制台的所有命令将按执行顺序列出，不显示来源控制台。

你可以从历史窗格复制命令并粘贴到控制台和编辑器中。目前，窗格中只能显示 1,000 行历史记录，且无法清除历史。命令列表存储在用户主文件夹中`.spyder-py3`目录下的`history.py`文件中（例如 Windows 上的`C:/Users/<username>`，macOS 上的`/Users/<username>`，以及 GNU/Linux 上的`/home/<username>`）。

### 特殊控制台

除了 IPython 控制台之外，Spyder 还支持几种`特殊控制台`，你可以从顶部工具栏的 Consoles 或使用 IPython 控制台窗格上的"汉堡"图标启动。例如，Cython 控制台允许你使用 Cython（Python 语言的超集）来加速代码并直接从 Python 调用 C 函数。SymPy 控制台支持创建和显示符号数学表达式。你也可以通过`Preferences` ▸ `IPython console` ▸ `Advanced Settings` ▸ `Use symbolic math`来激活符号数学的使用，前提是你已安装 SymPy 包。有关更多信息，请点击顶部工具栏上的`Help` ▸ `Spyder tutorial`。

## 编辑器窗格

文本编辑器（图 4-4）是 Spyder 的核心和灵魂。控制台基本上是一个"草稿本"，设计用于一次性的交互式脚本编写，几乎没有持久性，而 Spyder 的编辑器窗格允许你创建可以保存并在稍后运行（或编辑）的程序。你可以将其视为具有编码友好功能的文字处理器，如语法高亮、实时代码和样式分析、按需补全、常用键盘快捷键、水平和垂直拆分等。

### 使用编辑器编写程序

要试用编辑器，请使用命令行或 Navigator 激活本章前面"在现有目录中创建项目"中创建的`spyder_proj_w_env`环境。要在 IDE 中尝试绘图，请使用 Navigator 或命令行在活动环境中安装 NumPy 和 Matplotlib 包。在命令行中，如下所示：

```
conda install matplotlib numpy -y
```

`-y`（`--yes`的缩写）只是在执行时确认安装命令，这样你就不需要在过程中手动确认。我这样做是为了方便，但手动确认安装和移除总是更安全的。这给了你另一个机会来确认正确的环境已激活，并且`conda`不需要因为某些依赖关系而降级现有包。

接下来，从同一环境启动 Spyder，使用 Windows 开始菜单（请务必选择带有正确环境名称的图标）、Anaconda Navigator 或命令行。你现在准备好用编辑器编写你的第一个程序了。

为了评估 Spyder 的绘图能力，让我们使用 Matplotlib 图库中的"Stem Plot"示例（*[`matplotlib.org/stable/gallery/index.html`](https://matplotlib.org/stable/gallery/index.html)*）。通过点击顶部工具栏上的`File` ▸ `New file`或使用`CTRL-N`来创建一个新文件。你会看到一个新的"untitled"选项卡出现在编辑器窗格中。

删除编辑器窗格中的样板文本，然后输入以下代码。与控制台不同，按`ENTER`添加新行是可以的。在脚本模式下，你的代码稍后使用特殊命令执行。如果你是初学者，不要担心代码细节；现在，专注于编辑器窗格是如何工作的：

```
"""Stem plot example from matplotlib gallery"""

import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0.1, 2 * np.pi, 41)
y = np.exp(np.sin(x))
plt.stem(x, y)
print("\nThis is a stem plot.")
```

虽然现在可以运行此代码，但让我们先使用顶部工具栏上的`File` ▸ `Save as`保存它。将文件命名为`stem_plot.py`，并保存在 Spyder 项目的`code`文件夹中。

**注意**

*文本编辑器支持许多键盘快捷键。要查看列表，请点击顶部工具栏上的`Help` ▸ `Shortcuts summary`。要搜索特定快捷键，请点击顶部工具栏上的`Tools` ▸ `Preferences` ▸ `Keyboard shortcuts`。*

要执行代码，你有几种选择。你可以使用运行工具栏左侧的"播放"箭头（图 4-4），点击编辑器窗格内部并按`CTRL-ENTER`，或者在编辑器窗格内按`F5`（或`FN-F5`，取决于你的键盘）。

如果这是你第一次在 Spyder 中运行程序，系统会要求你选择运行配置（图 4-18）。选择默认选项`Execute in current console`。我们将在本章后面的"设置运行配置"中讨论这意味着什么。

![Image](img/04fig18.jpg)

*图 4-18：运行设置对话框*

你现在应该看到图 4-19 所示的结果。

![Image](img/04fig19.jpg)

*图 4-19：执行 stem_plot.py 程序后的 Spyder 界面*

在图 4-19 中需要注意的一点是，文本输出"This is a stem plot"出现在控制台窗口中。与在控制台中编程相比，这是一个更干净的结果，在控制台中你的代码以及任何输出——包括错误消息——都显示在同一个窗口中。


 
在编辑器中运行程序后，控制台会"记住"该程序。这意味着它会记住命名变量和已定义函数等内容。要查看示例，请在 IPython 控制台中输入以下内容，然后按 `ENTER`：

```
plt.stem(x, y)
```

这将在图 4-19 中重新生成茎叶图。

这种行为在开发和调试复杂程序以及探索不想多次加载的大型数据集时非常有用。但也可能导致意外结果，正如本章前面"清除命名空间"部分所讨论的那样。

现在，让我们看看另一种显示图表的方式。在编辑器窗格中，在导入语句下方添加 `%matplotlib qt` 魔法命令，如下所示：

```
"""Stem plot example from matplotlib gallery"""

import matplotlib.pyplot as plt
import numpy as np
%matplotlib qt
--snip--
```

将文件保存为 `stem_plot.py`，然后使用 `CTRL-ENTER` 运行程序。在这种情况下，图表会显示在外部窗口中（如果没有弹出窗口，请检查任务栏上的图标）。这个 Qt 窗口有一个工具栏，比内联显示提供更多选项（图 4-20）。

![Image](img/04fig20.jpg)

*图 4-20：在外部 Qt 窗口中显示的茎叶图*

现在是时候重新审视全局命名空间了。关闭 Qt 窗口。现在，从文件中删除 `%matplotlib qt` 魔法命令，然后按 `CTRL-S` 保存。无论你从编辑器重新运行文件，还是像我们之前那样在控制台中使用 `plt.stem(x, y)`，Qt 窗口都会再次弹出。即使你从文件中移除了该命令，旧命令仍然在内存中持续存在。

要恢复内联绘图，请重启内核或运行魔法命令 `%matplotlib inline`，可以在控制台中或通过编辑器执行。

### 定义代码单元格

在前面的示例中，你在编辑器窗格中输入了完整的程序，然后运行它。你也可以逐行运行，或者运行一段相关的代码行，称为"代码单元格"。

要查看示例，请创建一个新文件，不过这次使用文件工具栏左侧的矩形"新建文件"图标（图 4-4）。将文件命名为 `temperature_converter.py`，并将其保存在 `code` 文件夹中。

在这个示例中，假设你总是需要将温度测量值从一个刻度转换为另一个刻度，并且为了方便起见，你想将几个转换公式放在一个文件中。你不想每次都运行整个程序，因为你通常只执行一次转换，比如华氏度到摄氏度，或摄氏度到开尔文。在这种情况下，代码单元格是一个方便的解决方案。

将以下代码输入到新文件中并保存。使用 `#%%` 将代码分成独立的单元格：

```
#%% Convert Temperature: Fahrenheit to Celsius
degrees_f = 0
degrees_c = (degrees_f - 32) * 5 / 9
print(f"{degrees_f} F = {degrees_c} C")

#%% Convert Temperature: Celsius to Fahrenheit
degrees_c = -40
degrees_f = (degrees_c * 9 / 5) + 32
print(f"{degrees_c} C = {degrees_f} F")

#%% Convert Temperature Celsius to Kelvin
degrees_c = 0
degrees_k = degrees_c + 273.15
print(f"{degrees_c} C = {degrees_k} K")
```

在分隔符右侧添加描述不仅可以记录单元格的功能，还能在"大纲"窗格中命名该单元格。要激活此窗格，请转到顶部工具栏并点击 `View` ▸ `Panes` ▸ `Outline`。图 4-21 显示了编辑器和大纲窗格并排显示的效果。

![Image](img/04fig21.jpg)

*图 4-21：temperature_converter.py 程序的编辑器窗格（左）和大纲窗格（右）*

在图 4-21 的编辑器窗格中，注意水平线如何将脚本分成以 `#%%` 分隔符开头的单元格。在大纲窗格中，单元格的描述从上到下按顺序显示。如果你点击某个描述，编辑器窗格中对应的单元格将被高亮显示并激活。你也可以通过在文本编辑器中点击某个单元格来高亮显示它。

要查看运行单元格的选项，请将光标悬停在运行工具栏的图标上（图 4-4）。这还会显示键盘快捷键。要仅运行将摄氏度转换为华氏度的中间单元格，请点击该单元格，然后按 `CTRL-ENTER` 或点击工具栏上的 `Run current cell` 图标。你也可以使用图标或 `F9` 键运行选定的代码或单行代码。

运行选定单元格或单行代码的能力在设计和调试程序时非常有用。它也很方便，例如，更改图表参数并评估结果，而无需重新加载所有输入数据。你还可以使用此功能更新程序的一部分，而无需重新运行所有代码，但请记住，控制台只会"记住"最后运行的内容。如果这变得令人困惑，你需要通过重启内核或从命名空间中移除所有变量来刷新控制台。

### 设置运行配置

当你第一次在编辑器中运行程序时，无论是使用工具栏上的 `Run` ▸ `Run` 还是按 `F5`，都会打开一个对话框，要求你选择执行文件的方法（参见图 4-18）。你将有三个选择：

* 在当前控制台中执行（默认）
* 在专用控制台中执行
* 在外部系统控制台中执行

我们将在下面更详细地介绍前两个选项，但对初学者的建议是使用默认选项 `在当前控制台中执行`，然后验证完成的代码是否独立执行。这需要在检查程序之前通过移除所有变量或重启内核来清除命名空间。

不用担心会被锁定在某个决定中。你可以随时通过选择顶部工具栏上的 `Run` ▸ `Configuration per file` 来更改运行配置。

#### 在当前控制台中执行

当文件在当前控制台中执行时，你可以在文件运行后继续与控制台交互。这让你可以检查和交互执行期间创建的任何对象。这是增量编码、测试和调试的有用功能。正如你在"使用编辑器编写程序"中看到的，它允许你从控制台调用命令和函数，而无需再次执行文件。

然而，这是有代价的。对象可能在代码执行之前就已经持久存在于全局命名空间中（参见第 76 页上的"清除命名空间"）。确保你的代码不依赖于命名空间中现有但临时对象的一种方法是将文件在新控制台中执行，如下所述。

#### 在专用控制台中执行

选择 `在专用控制台中执行` 选项意味着每次在编辑器中执行代码时都会打开一个新的 IPython 控制台。使用此选项，你可以确保没有持久的全局对象污染命名空间，例如未定义的函数、未命名的变量或未导入的包。这是一个安全的选项，但它为与代码交互提供的灵活性稍差。它还可能产生大量需要管理的控制台标签页。因此，如果你了解命名空间问题，则首选 `在当前控制台中执行` 选项。

### 自动补全文本

为了节省你的按键次数，文本编辑器和控制台都支持使用 `TAB` 键进行*自动补全*。例如，在编辑器中输入以下长变量名：

```
supercalifragilisticexpialidocious = 'wonderful'
```

现在，慢慢地再次输入它，看看会发生什么。

当你开始输入对象（如命令、函数、变量、类等）的名称时，编辑器会向你显示以这些字母开头的对象列表（图 4-22）。在控制台中，你必须按 `TAB` 才能显示列表。

![Image](img/04fig22.jpg)


 
 *图 4-22：使用自动补全功能*

如果名称是唯一的，或者位于列表顶部，你可以立即按 `TAB` 或 `ENTER` 键，Spyder 会自动补全剩余部分。如果有多个选项，你可以继续输入直到只剩下你想要的名称，然后按 `TAB` 或 `ENTER`；使用方向键选择正确的名称并按 `TAB` 或 `ENTER`；或者用鼠标双击正确的名称。你可以通过顶部工具栏的 `Tools` ▸ `Preferences` ▸ `Completion and Linting` 更改需要输入多少个字符才会显示建议补全列表。

自动补全是一个很棒的功能，因为它支持编写易于阅读的"Pythonic"代码。借助自动补全，你可以使用高度描述性的变量名和函数名，比如 `photoshpere_temperature_in_celsius` 或 `step_2_apply_Gaussian_blur()`，而不会导致重复性劳损。

## 代码分析窗格

Python 对于编写代码有特定的规范，社区成员应当遵循。目标是产出其他人能够轻松上手并理解的 Pythonic 代码。我们将在后面的第二部分中详细探讨这些规范。目前需要了解的是，*linter*（代码检查工具）是审查你的代码并提供反馈的工具，指出你可能违反规范的地方。Spyder 在其代码分析窗格中使用了最出色的 *Pylint* 代码检查工具。

代码分析将帮助你通过检测风格问题、不良实践和潜在 bug 来改进代码。你不应认为程序已经完成——或者可以发布到在线求助网站——直到你运行过代码检查工具。

让我们看看这是如何工作的。使用顶部工具栏的 `Projects` ▸ `Open Project` 打开之前在"在现有目录中创建项目"中创建的 `spyder_proj_w_env` 项目。然后，使用顶部工具栏的 `File` ▸ `Open` 在编辑器中打开 `stem_plot.py` 文件。我们之前在"使用编辑器编写程序"中创建了这个文件。接下来，在编辑器窗格中点击并按 `F8`，或者使用顶部工具栏的 `Source` ▸ `Run Code Analysis` 打开代码分析窗格。你应该会得到图 4-23 所示的结果。

![Image](img/04fig23.jpg)

*图 4-23：stem_plot.py 程序的编辑器窗格（左）和代码分析窗格（右）*

在右侧代码分析窗格的顶部，你可以看到代码获得了 10 分中的 8.33 分的高评价。唯一的违规是在程序末尾存在尾随换行（空行）。

你可以通过点击 `Tools` ▸ `Preferences`，然后从 `General`、`Linting`、`Code style and formatting` 和 `Docstring style` 标签页中进行选择来自定义代码分析。有很多选项可供选择，包括忽略某些错误和警告、更改用于格式化代码的工具、选择用于检查文档字符串的约定、为错误和警告添加下划线等等。

你还可以通过在代码中添加特定注释来抑制消息。例如，预期全局空间中的大多数变量代表*常量*，应该使用全大写命名。在短程序中，你可以选择在文件顶部插入以下注释来忽略这一点：

```
# pylint: disable=invalid-name
```

要找到正确的消息名称，如 "trailing-newlines"，请查看代码分析窗格中的结果（参见图 4-23）。

有关代码分析的更多信息，请参阅 Spyder 文档中的"Panes in Depth"部分（*[`docs.spyder-ide.org/`](https://docs.spyder-ide.org/)*）。有关 Python 风格指南的更多信息，请参阅 *[`pep8.org/`](https://pep8.org/)*。

## 变量资源管理器窗格

变量资源管理器窗格允许你查看和编辑在文本编辑器中程序执行期间生成的变量，或直接在 IPython 控制台中输入的变量。这些是当前 IPython 控制台会话的命名空间内容，你可以使用变量资源管理器通过多种基于 GUI 的编辑器来检查、添加、删除和编辑它们的值。

我们来试一试。首先，在顶部工具栏点击 `Consoles` ▸ `Restart kernel` 以启动新的 IPython 控制台会话。这将删除可能保留在内存中的任何旧变量。现在，在右上角的窗格中点击 `Variable Explorer` 标签页，或者在顶部工具栏点击 `View` ▸ `Panes` ▸ `Variable Explorer`。

在 IPython 控制台中输入以下内容：

```
In [1]: import numpy as np

In [2]: an_array = np.random.randn(10, 5)

In [3]: a_list = ['talc', 'gypsum', 'calcite']

In [4]: a_dictionary = {'gold': 'Au', 'silver': 'Ag'}

In [5]: a_sum = 1 + 2 + 3

In [6]: a_float = 10 / 3

In [7]: a_string = "latchstring"
```

每次按 `ENTER` 时，变量资源管理器窗格应该会更新，直到看起来像图 4-24 所示。

![Image](img/04fig24.jpg)

*图 4-24：变量资源管理器窗格*

该窗格显示变量的名称；其类型，如整数、字符串、字典等；其大小；以及其值。在变量资源管理器中右键单击对象会显示进一步绘图和分析的选项。该窗格支持编辑列表、字符串、字典、NumPy 数组、pandas DataFrame、pandas Series、Pillow 图像等，让你可以一键绘图和可视化。例如，虽然 10 行 5 列的 NumPy 数组太大而无法在"值"列中显示，但如果你双击它，会出现一个对象查看器窗口，让你可以查看数组并操作其内容（图 4-25）。

![Image](img/04fig25.jpg)

*图 4-25：an_array 对象的对象查看器显示*

同样，在变量资源管理器窗格中列表对象的行内双击任何位置都会启动对象查看器（图 4-26）。通过在对象查看器中的某一行右键单击，你可以执行插入行和添加新项（如"fluorite"）等操作。

如果你在当​​前会话中再次使用 `a_list` 变量，它将包含新项"fluorite"。你还可以使用变量资源管理器的工具栏将当前会话的数据保存为 `.spydata` 文件，以后可以加载该文件来恢复所有存储的变量。但是，请注意，在对象查看器中更改对象的值不会修改你的代码。如果你重新运行生成 `a_list` 变量的代码，无论是从文件还是控制台，它都不会包含"fluorite"。

![Image](img/04fig26.jpg)

*图 4-26：显示列表对象的对象查看器*

你可以通过点击窗格右上角的"汉堡"图标来过滤变量资源管理器中的项目。如果某个项目可以绘图，你可以通过右键单击该对象来生成适合其数据类型的值图表。例如，右键单击 `an_array` 对象，然后选择 `Show image`。这将生成该数组的彩色热图（图 4-27）。

![Image](img/04fig27.jpg)

*图 4-27：an_array 对象的热图*

变量资源管理器无法做到的一件事是让你查看函数内定义的"局部"变量（我们将在第 11 章中介绍函数）。如果你使用以下代码定义函数，你将无法在窗格中看到 `var1` 和 `var2` 变量。

```
In [1]: def a_function():
   ...:      var1 = 42
   ...:      var2 = "spam"
   ...:
```

变量资源管理器让你能够跟踪程序的全局变量。它通过允许以友好的 GUI 格式检查和编辑变量来帮助你开发和测试程序。有关可用选项的更多信息，请参阅 Spyder 文档 *[`docs.spyder-ide.org/5/panes/variableexplorer.html`](https://docs.spyder-ide.org/5/panes/variableexplorer.html)*。

## 分析器窗格


 
性能分析器（Profiler）通过测量文件中每个函数或方法的运行时间和调用次数，帮助你优化代码。你可以用它来识别瓶颈，并在修改后定量地衡量性能提升。

让我们来看一个例子，了解它是如何工作的。在顶部工具栏中，点击 `File` ▸ `New file` 在编辑器中打开一个新文件。将此文件保存在 `spyder_proj_w_env` 项目的 `code` 文件夹中（或任何你想要的位置），命名为 `hoot.py`。现在，输入以下代码：

```
def search_list(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

def search_set(my_iterable):
    if 'hoot' in my_iterable:
        print("Hooty hoot!")

my_list = [i for i in range(1000)]
my_list[998] = 'hoot'

my_set = set(my_list)

search_list(my_list)
search_set(my_set)
```

在这个例子中，我们定义了两个函数，`search_list` 和 `search_set`，它们除了名称之外完全相同。我们将使用性能分析器来证明，在 Python `set` 中搜索项目比在 Python `list` 中快得多，因此我们需要区分这两个函数（我们在第 9 章中更详细地介绍了集合和列表）。

接下来，我们创建了一个包含数字 0 到 999 的列表（Python 从 0 开始计数，而不是 1），并将倒数第二个项目（索引 998）替换为 "hoot"。然后，我们从这个列表创建了一个集合，命名为 `my_set`。现在我们调用每个函数，并分别传入列表或集合（`pass` 意味着我们在函数的括号中输入列表或集合的名称）。当每个函数在列表或集合中找到 "hoot" 项目时，它会立即在控制台中打印 "Hooty hoot!"。

通过在编辑器窗格中点击并按下 `F5` 来运行文件。你应该会在 IPython 控制台中看到 Hooty hoot! 显示两次。

要查看每个函数运行了多长时间，从顶部工具栏点击 `Run` ▸ `Run profiler`。这将启动性能分析器窗格并显示运行统计信息（图 4-28）。

![Image](img/04fig28.jpg)

*图 4-28：性能分析器窗格*

"Total Time" 列显示了指定项目及其调用的每个函数所花费的时间（在其下方缩进显示）。"Local Time" 列仅计算在特定可调用对象自身范围内花费的额外时间。根据 Local Time，列表对象运行需要 14.8 微秒，而集合仅需 400 纳秒。由于两个函数除了输入之外完全相同，我们可以推断出，对于成员资格搜索来说，可哈希的集合是比列表更好的数据类型。

注意，你可以使用性能分析器窗格顶部的文本框选择文件，并使用框右侧的绿色"播放"箭头运行它们（图 4-28）。其他选项包括显示程序输出、保存性能分析数据、加载性能分析数据进行比较以及清除比较。

要了解更多关于性能分析器的信息，包括测量代码内存使用量的选项，请参见 *[`docs.spyder-ide.org/5/panes/profiler.html`](https://docs.spyder-ide.org/5/panes/profiler.html)*。

## 调试器窗格

调试是检测和移除代码中可能导致崩溃、返回错误结果或以其他方式意外行为的错误（"bug"）的过程。Python 会自动生成错误消息，帮助你确定代码的哪部分出现了故障。

对于更复杂的方法，Spyder -py 集成了增强型 `ipdb` 调试器，它是 Python 标准库的一部分。借助调试器工具，你可以逐行检查代码中的问题。

深入调试器的细节超出了本书的范围，而且你可能在编写大量代码时都不需要它。然而，如果你感兴趣，可以在 *[`docs.spyder-ide.org/5/panes/debugging.html`](https://docs.spyder-ide.org/5/panes/debugging.html)* 获得良好的概述，还有许多使用真实编码示例的在线教程和视频。

## 小结

Spyder 对于全职开发者来说足够强大，因此这里还有很多内容我们没有涵盖。但尽管它功能复杂，初学者也能轻松上手使用，如果你只是想快速编写短脚本，它的编辑器和 IPython 控制台非常出色。虽然你的大部分科学编程可能将在接下来介绍的 Jupyter Notebook 中进行，但有许多编码任务更适合使用 Spyder，你会很高兴将它纳入你的工具库。

如果你是 Python 新手，想立即开始学习这门语言，你可以跳到 第二部分，"Python 入门 primer"。完成后，别忘了回到 第一部分，查看关于 Jupyter Notebook 和 JupyterLab 的章节（第 5 章和第 6 章）。

# 5 Jupyter Notebook：计算研究的交互式日志

![image](img/common.jpg)

经典的 Jupyter Notebook 是全球最受欢迎的数据科学工具。作为一个可保存的基于 Web 的应用程序，Notebook 让你能够捕获整个计算过程，从加载和探索数据到开发和执行代码，甚至记录和展示结果。难怪 Notebook 已成为基于代码的研究的默认环境。

用 Anaconda 定制服务总监 James Bednar 的话来说，*notebook 讲述故事*。它们旨在捕获和传达具有线性流程的基于代码的叙事，由小而易于理解的步骤组成。它们可以包含简洁精确地解释正在发生什么的文档。这帮助科学家、研究人员、开发者和学生生成*可复现的*基于代码的研究。

就像个人科学日志一样，Jupyter notebook 可以作为计算会话的完整记录。为了使你的工作更易理解和可重复，你可以将输入和输出与叙述性文本、数学公式、图像、链接等交错排列。你还可以直接分享你的 notebook，或将它们转换为交互式幻灯片或仪表板。

在本章中，我们使用经典版本深入探讨 Jupyter Notebook 的细节。在下一章中，我们将看看 JupyterLab 中的新实现，这是 Project Jupyter 的下一代界面。除了菜单的一些轻微重新排列外，新版本的工作方式与经典 Notebook 相同，并使用相同的文件格式。事实上，两者可以在同一台计算机上并排运行，而且 JupyterLab 甚至带有一个启动经典版本的按钮。

**注意**

*在接下来的页面中，Jupyter Notebook 或 Notebook（大写 "N"）指的是应用程序，而 Jupyter notebook 或 notebook（小写 "n"）指的是由应用程序生成的实际 notebook 文件。这些文件具有 `.ipynb` 扩展名，是 "IPython notebook" 的缩写。*

要补充本章内容，你可以在 *[`jupyter-notebook-beginner-guide.readthedocs.io/en/latest/`](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/)* 找到快速入门指南，在 *[`jupyter-notebook.readthedocs.io/en/stable/notebook.html`](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html)* 找到完整文档。

## 安装 Jupyter Notebook

Jupyter Notebook 是一个开源包，预先安装在 Anaconda 的 `base` 环境中。然而，在 `base` 中处理项目并不是一个好主意，因为这可能会变得混乱。为了保持项目包的有序、安全和可共享，它们需要放在专用的 conda 环境中。


 
要在 conda 环境中使用 Jupyter Notebook，你有两种主要选择。你可以在每个 conda 环境中直接安装 Jupyter Notebook，也可以将每个环境链接到 `base` 环境中的 Notebook 安装。为了模仿我们在第 4 章中对 Spyder 的做法，我们将第一种选择称为 `naive` 方法，第二种称为 `modular` 方法。虽然通常推荐使用 `modular` 方法，但如果某个项目需要锁定特定版本的 Notebook，你就需要使用 `naive` 方法。

## The Naive Approach

`naive` 方法是在每个 conda 环境中直接安装 Jupyter Notebook。这样 Notebook 就可以导入并使用同一环境中安装的任何包。

这是最简单的方法，但随着你的 `pkgs` 文件夹中积累了不同版本的 Notebook，时间久了可能会变得占用大量资源。你也可能难以让所有安装保持最新，而且可能无法在 Notebook 中查看或切换到其他环境。

### 使用 Anaconda Navigator 安装和启动 Jupyter Notebook

要使用 Anaconda Navigator 在新环境中安装 Jupyter Notebook，首先通过 Windows 的"开始"菜单、macOS 的 Launchpad 或在 Linux 终端中输入 `anaconda-navigator` 来启动 Navigator。然后，在 Home 选项卡顶部附近的 Applications on 下拉菜单（图 5-1）中，通过选择环境名称来激活该环境。在本例中，我们使用的是在第 2 章中创建的 `my_first_env`。如果你在第 2 章中跳过了这一步，请参阅第 36 页的"Creating a New Environment"。

![Image](img/05fig01.jpg)

*图 5-1：Anaconda Navigator 的 Home 选项卡，显示活动环境（my_first_env）和 Notebook 磁贴*

接下来，找到 `Jupyter Notebook` 应用磁贴，然后点击 `Install` 按钮。你可能需要向下滚动 Home 选项卡才能找到该磁贴。这将安装 Channels 列表中顶部频道提供的最新版本的 Notebook，Channels 列表位于 Home 顶部附近。如果你想安装特定版本的 Jupyter Notebook，请点击 Notebook 磁贴右上角的"齿轮"图标，查看可用版本号列表（见图 5-1）。

片刻之后，Install 按钮应该会变为 Launch 按钮。此按钮会在你的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。由于它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Navigator 处于打开状态，因为它正在为 Notebook 运行本地服务器，让你可以与 Web 浏览器进行交互。

### 使用 CLI 安装和启动 Jupyter Notebook

要使用 conda 在新环境中安装 Jupyter Notebook，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中），然后激活 conda 环境。让我们为在第 2 章中创建的 `my_second_env` 执行此操作。

如果你在第 2 章中跳过了这一步，请使用以下命令创建环境：

```
conda create --name my_second_env
```

现在，通过输入以下命令激活环境：

```
conda activate my_second_env
```

接下来，使用 conda 安装 Notebook：

```
conda install notebook
```

要安装特定版本，例如 6.4.1，你可以使用：

```
conda install notebook=6.4.1
```

要启动 Notebook，请输入：

```
jupyter notebook
```

这会在你的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。由于它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Prompt 窗口或终端处于打开状态，因为它正在为 Notebook 运行本地服务器，让你可以与 Web 浏览器进行交互。

**NOTE**

*名为 `notebook` 和 `jupyter` 的 conda 包。`notebook` 包是经典的 Jupyter Notebook 应用程序。更大的 `jupyter` 包捆绑了 Jupyter Notebook、Qt 控制台和 IPython 内核。*

## The Modular Approach

`modular` 方法将每个 conda 环境链接回安装 Anaconda 时在 `base` 环境中加载的 Notebook 包。这种方法节省资源，让你可以轻松保持 Notebook 包为最新版本，并且让你可以在同一个 Notebook 中查看和选择不同的环境。

你可以使用 Navigator 或 CLI 来采用 `modular` 方法。为简单起见，我们使用 CLI。打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下命令创建一个名为 `my_jupe_env` 的新环境：

```
conda create --name my_jupe_env
```

在提示时输入 `y` 以接受安装。接下来，激活新环境：

```
conda activate my_jupe_env
```

要将此环境与 `base` 环境中的 Jupyter Notebook 安装链接起来，请使用以下命令：

```
conda install ipykernel
```

由于我们使用的是 `ipykernel` 包，我们不需要在环境中显式安装 Python。但是，如果你的项目中确实需要使用特定版本的 Python，你需要在环境中安装它。

现在，停用 `my_jupe_env`，这会返回到 `base`，然后安装 `nb_conda_kernels` 包（你只需要执行一次）：

```
conda deactivate
conda install nb_conda_kernels
```

`nb_conda_kernels` 包使某个环境中的 Jupyter 实例能够自动识别任何其他安装了 `ipykernel` 包的环境。正是 `base` 环境中的 `nb_conda_kernels` 与其他 conda 环境中的 `ipykernel` 的这种组合，让你可以使用单个 Jupyter Notebook 安装。

要从 `base` 启动 Notebook，你需要输入：

```
jupyter notebook
```

这会在你的计算机上启动一个本地 Web 服务器，显示 Jupyter 仪表板。由于它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Prompt 窗口或终端处于打开状态，因为它正在为 Notebook 运行本地服务器，让你可以与 Web 浏览器进行交互。

## Your First Jupyter Notebook

首先，让我们通过一个示例来操作。在本例中，我们将使用一个笔记本来总结黄石国家公园著名的老忠实间歇泉的喷发周期。我们将加载一些数据，准备数据，绘制图表，然后添加一张装饰性图片。

如果你在上一节中启动了 Notebook，你的浏览器会打开一个类似图 5-2 所示的仪表板页面。现在使用页面右上角的 `Quit` 按钮将其关闭，然后关闭浏览器标签页。如果 Navigator 处于打开状态，通过选择 `File` ▸ `Quit` 将其关闭。

![Image](img/05fig02.jpg)

*图 5-2：启动 Jupyter Notebook 时，Jupyter 仪表板会出现在你的浏览器中。*

接下来，我们将使用上一节中描述的 `modular` 方法，因此请确保你已经在 `base` 环境中安装了 `nb_conda_kernels` 包（如果尚未安装）。要使用 CLI 执行此操作，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后激活 `base`：

```
conda activate base
```

然后输入以下命令：

```
conda install nb_conda_kernels
```

`notebook` 包随 Anaconda 一起提供，因此它已经在 `base` 环境中。

### Creating Dedicated Project Folders


 
Jupyter notebooks 会保存到你启动应用程序时所在的文件夹。这意味着笔记本文件往往会堆积在你的主目录或用户目录中。此外，Anaconda 会使用专用文件夹来跟踪已安装的包和 conda 环境（参见第 2 章）。尽管 Anaconda 的设计使其能够与此结构顺畅协作并帮助你进行导航，但并非所有人都希望项目文件分散在目录树中。正如我们在上一章中讨论的，将所有项目文件集中存放在一个文件夹中有诸多好处。

对于这个项目，让我们将 conda 环境和 Jupyter notebooks 存放在名为 `my_nb_proj` 的文件夹中，这是 "my notebook project" 的缩写。我将在 Windows 的用户目录中创建这个文件夹，建议你也在系统中的类似位置创建。虽然你可以通过 Anaconda Navigator 来完成这些操作，但命令行更为简洁，因此我们接下来将使用命令行。

要为项目创建目录，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下内容（使用你自己的目录路径）：

```
mkdir C:\Users\hanna\my_nb_proj
mkdir C:\Users\hanna\my_nb_proj\notebooks
mkdir C:\Users\hanna\my_nb_proj\data
```

这会创建一个 `my_nb_proj` 目录，其中包含 `notebooks` 和 `data` 子目录。接下来，在项目目录中创建一个名为 `my_nb_proj_env` 的 conda 环境，激活它，并安装一些库（在需要的地方替换为你自己的路径）：

```
conda create --prefix C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda activate C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda install ipykernel pandas seaborn
```

如前所述，`ipykernel` 包让你可以在 `base` 环境中使用 Jupyter Notebook 应用程序。`pandas` 包是 Python 的主要数据分析库，`seaborn` 是一个绘图库，包含一些有用的数据集。（我们在本书后面会更详细地介绍这些库。）

此时，你的项目目录结构应该如图 5-3 所示。当然，对于真实的项目，你可能还会为特定类型的数据、非笔记本脚本、杂项内容等添加额外的文件夹。

![Image](img/05fig03.jpg)

*图 5-3：my_nb_proj 的目录结构*

Jupyter Notebook 倾向于保存到当前目录。第一次保存文件时，最简单的方法是从该文件夹内启动 Notebook。之后，你可以从任何地方启动 Notebook，仍然可以访问该文件。要在新的 `notebooks` 文件夹中启动 Notebook，首先激活 `base` 环境（Jupyter Notebook 安装在此处），然后使用 `cd` 命令切换目录：

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
```

因为这个文件夹已经在我的用户目录中，我也可以使用相对路径：

```
cd my_nb_proj\notebooks
```

要启动 Notebook，请输入：

```
jupyter notebook
```

你现在应该在浏览器中看到 Jupyter 仪表板。

## 导航 Notebook 仪表板和用户界面

Jupyter Notebook 仪表板，也称为*主页*，打开时会显示一个直观的文件浏览器标签页（参见图 5-4）。该标签页显示从你启动 Notebook 的目录（即*当前目录*）中的笔记本文档和其他文件。当你点击文件或文件夹时，会显示标准选项，如复制、重命名、删除等。仪表板还可以帮助你创建新笔记本、退出应用程序，以及管理当前正在运行的 Jupyter 进程和用于并行处理的集群。

因为我们是从空的 `notebooks` 文件夹启动 Notebook 的，所以看不到任何文件或文件夹。让我们通过创建一个新笔记本解决这个问题。首先点击 Files 标签页右上角的 `New` 按钮，打开下拉菜单，如图 5-4 所示。

![Image](img/05fig04.jpg)

*图 5-4：从 Jupyter 仪表板的 New 菜单中选择内核*

该菜单为你提供在各种已创建的 conda 环境中选择内核的选项，包括不在默认 `envs` 文件夹中的环境。这得益于安装在 `base` 中的 `nb_conda_kernels` 包和安装每个环境中的 `ipykernel` 包。在列表底部，你还有其他选择，包括创建新的文本文件、文件夹或终端。

要激活 `my_nb_proj` 环境中的内核，请从列表中选择 `Python [conda env:my_nb_proj_env]`。这会打开笔记本的用户界面（UI）。笔记本 UI 是你交互式构建笔记本文档的地方。它的主要组成部分是菜单栏、工具栏和单元格（图 5-5）。我建议你点击菜单中的 `Help` ▸ `User Interface Tour`，快速浏览这些组件的交互式导览。

![Image](img/05fig05.jpg)

*图 5-5：笔记本用户界面*

在菜单栏的右侧，你会看到活动的内核和 conda 环境（`Python[conda env:my_nb_proj_env]`）。如果这不是你预期的名称，说明你正在使用不同环境中的包，这可能不包含你需要的包或其正确版本。

Jupyter Notebook 的模块化特性是其成功的关键。它由称为*单元格*的块组成，单元格可以包含代码或"文本"（如标题、项目符号列表、图像和超链接）。代码单元格可以独立运行或全部一起运行，每个单元格都有自己的输出区域。这让你可以将计算问题分解成多个部分，并将相关想法组织到单元格中。当你让一个单元格（或多个单元格）正常工作时，就可以继续下一步。这对于交互式探索非常方便，对于只需要在每个会话中运行一次的长时运行进程尤其有用。

## 命名笔记本

让我们通过实际创建笔记本来了解 UI 组件和工作流程。首先，给你的新笔记本命名：点击位于菜单栏上方的 `Untitled`，在文本框中输入 `geyser`，然后点击 `Rename`（图 5-6）。

![Image](img/05fig06.jpg)

*图 5-6：重命名笔记本*

此时，你应该会在项目的 `notebooks` 文件夹中看到出现的新文件和文件夹。`geyser.ipynb` 文件是笔记本文档。这只是一个以 `.ipynb` 扩展名保存的纯文本 JSON 文件。`.ipynb_checkpoints` 文件夹包含 `geyser-checkpoint.ipynb` 文件，它可以让你将笔记本恢复到之前的版本。

你还会在仪表板中看到笔记本文件出现（图 5-7）。如果你点击其名称旁边的方框，会启动一个菜单栏，其中包含处理该文件的选项，如移动、重命名和删除（"垃圾桶"图标）。

![Image](img/05fig07.jpg)

*图 5-7：文件操作菜单处于活动状态的 Jupyter 仪表板*

以后要打开 geyser 笔记本，只需在仪表板中点击文件名。"书本"图标会变绿，表示笔记本正在积极运行，你可以使用文件名上方的下拉菜单来筛选所有正在运行的笔记本。请注意，你无法访问仪表板中显示的目录树根目录之外（之上）的笔记本文件。根目录是你启动 Notebook 时所在的目录。

## 使用 Markdown 单元格添加文本

现在让我们为笔记本添加一个描述性标题，让人们了解它的内容，并注明 geyser 数据的来源。点击第一个单元格，左侧标记为 `In [ ]:`。接下来，在工具栏上，将单元格类型从 `Code` 改为 `Markdown`，如图 5-8 所示。

![Image](img/05fig08.jpg)

*图 5-8：使用工具栏更改单元格类型*


 
 `Markdown`（[`daringfireball.net/projects/markdown/`](https://daringfireball.net/projects/markdown/)），作为 HTML 标记语言的超集，让你可以为笔记本添加说明性文字。你可以通过多种方式设置这些文本的样式，包括文本大小、粗体、斜体和删除线。你可以更改颜色、使用样式表、创建列表和添加超链接。你甚至可以将图像和视频拖放到 Markdown 单元格中。

表 5-1 列出了一些常用的 Markdown 样式。将 ALL-CAPS 的单词替换为你自己的文本。要查看其他样式，请在 [`jupyter-notebook.readthedocs.io/`](https://jupyter-notebook.readthedocs.io/) 搜索"Markdown cells"。

## 表 5-1：常用 Markdown 样式

| **样式语法** | **说明** |
| --- | --- |
| `# YOUR TEXT` | 标题大小；`#`（最大）→ `#####`（最小） |
| `**YOUR TEXT**` | 使文本**加粗** |
| `*YOUR TEXT*` | 使文本*斜体* |
| `~~YOUR TEXT~~` | 为文本添加删除线 |
| `- YOUR TEXT` | 创建项目符号列表（也接受 `+` 和 `*`） |
| `<span style="color:red">YOUR TEXT</span>` | 将文本更改为指定颜色（在 JupyterLabAccumulate 中） |
| `Text` | 插入指向网站 URL 的超链接 |
| `![title](img/FILENAME)` `![title](img/URL)` | 使用文件名或 URL 地址插入图像。你也可以将图像拖放到单元格中。 |

**注意**

*样式菜单中的"Heading"选项已被弃用，不再有效。Notebook 会引导你使用 Markdown 选项来创建标题。*

要为笔记本创建标题，请在单元格中点击并输入以下内容：

```
## Old Faithful geyser eruption dataset
### (Weisberg (2005) in *Applied Linear Regression*)
```

请务必在井号后包含一个空格。你的单元格应如图 5-9 所示。

![Image](img/05fig09.jpg)

*图 5-9：使用 Markdown 单元格创建标题*

要运行单元格，请点击工具栏上的**Run**按钮，或者在键盘上按 `SHIFT-ENTER`。你的单元格应如图 5-10 所示。注意"Applied Linear Regression"是斜体。要返回并再次编辑单元格，只需双击它。

![Image](img/05fig10.jpg)

*图 5-10：格式化后的标题*

**注意**

*`SHIFT-ENTER` 执行单元格并将光标移动到下一个单元格，如有必要会创建新单元格。`CTRL-ENTER` 执行当前单元格，但不会移动到下一个单元格。*

## 使用代码单元格添加代码和绘制图表

Notebook 支持在浏览器中编辑代码，并包含 Spyder 中的功能，如自动语法高亮、缩进和制表符补全/内省。换句话说，你可以从浏览器执行代码，并在笔记本的专用输出单元格中查看计算输出，包括图表和图像。

要开始编码，请在新的代码单元格中点击并输入以下内容：

```
%matplotlib inline
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser')  # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})
```

这次，使用 `CTRL-ENTER` 来运行单元格。你可能已经注意到，这与 Jupyter Qt 控制台相反，在那里你按 `ENTER` 执行代码，使用 `CTRL-ENTER` 添加多行而不执行。

要以不同方式添加另一个单元格，从菜单栏点击 **Insert** ▸ **Insert Cell Below**。在这个新单元格中点击并输入以下代码，然后运行，以制作一个"小提琴图"：

```
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);
```

行末的分号可以防止 Notebook 显示有关图表对象的*文本*信息。你的笔记本现在应如图 5-11 所示。

![Image](img/05fig11.jpg)

*图 5-11：带有内联图表的 geyser.ipynb 笔记本*

刚才发生了一些重要的事情。在第一个单元格中，你导入了包，将 seaborn 的"geysers"数据集加载为 pandas `DataFrame`，查看了 `DataFrame` 的前五行（`df.head()`），然后将其中一列的名称改为更有意义的名称。在第二个单元格中，你绘制了 `DataFrame`。

这里的关键是，你将（可能）耗时的数据加载和准备步骤隔离在它们自己的单元格中。如果你在第一个单元格（标记为 `In [1]:`）中导入包并加载数据集，那么你就可以在后续单元格中自由"操作"数据。没有理由在每次执行时都等待数据加载。你在 Spyder 中看到了类似的单元格方法（参见第 81 页上的"Defining Code Cells"）。

另一件值得注意的事情是，你使用了一个魔法命令来让 Matplotlib 在笔记本*内部*绘图（你不需要显式导入 Matplotlib 库，因为它是 seaborn 的依赖项）。你也可以使用 `%matplotlib notebook` 为图表添加简单的交互性，但这可能会降低渲染速度。魔法命令首次在第 3 章中介绍。要查看魔法命令列表，包括*单元格*魔法，请在单元格中运行 `%lsmagic`。单元格魔法前面有*两个*百分号（`%%`）。

图表本身显示，Old Faithful 有短和长两种喷发周期。等待时间越长，喷发持续时间往往越长，所以作为游客，你的耐心会得到回报。

## 处理输出单元格

默认情况下，Notebook 只显示代码单元格中最后一条命令的输出。根据具体情况，你可以使用 `print()` 或 `display()` 函数来解决这个问题。在上一节中，我们使用 `display()` 来显示 `DataFrame` 的头部（前几行）。将多个命令用逗号分隔放在同一行也有效。或者，你可以在笔记本开头导入 IPython 的 `InteractiveShell` 并将其交互性选项设置为"all"：

```
from IPython.core.interactiveshell import InteractiveShell
InteractiveShell.ast_node_interactivity = "all"
```

除了 `all` 之外，其他 `InteractiveShell` 选项还包括 `none`、`last`、`last_expr` 和 `last_expr_or_assign`（其中 "expr" 代表 "expression"，"assign" 代表 "assignment"）。

要更精细地控制输出单元格，请使用 Cell 菜单（图 5-12）。Current Outputs 和 All Output 选项分别允许你隐藏输出、清除输出或为单个单元格或整个笔记本切换滚动。

![Image](img/05fig12.jpg)

*图 5-12："Toggle Scrolling"选项为输出单元格添加滚动条*

如果你要显示的对象对于输出单元格来说太大，滚动选项会很有帮助。图 5-12 在 geyser 笔记本中显示完整的 `DataFrame`（使用 `display(df)`），开启滚动条后，你可以查看 `DataFrame` 的最后几行。

## 使用 Markdown 单元格添加图像

要完成笔记本，让我们添加 Jim Peaco 从空中拍摄的 Old Faithful 照片，该照片来自国家公园管理局图像库。插入一个新单元格并将其类型更改为 **Markdown**。输入并运行以下代码，该代码引用图像的网络地址：

```
![title](https://www.nps.gov/npgallery/GetAsset/393757C9-1DD8
-B71B-0BEF06BE19C76D4D/proxy/hires)
```

假设你有活跃的网络连接，这将产生图 5-13 中的输出。

![Image](img/05fig13.jpg)

*图 5-13：笔记本下半部分，包含国家公园管理局的 Old Faithful 图像*

如果你想控制图像的大小，请使用此命令：

```
<img src=https://www.nps.gov/npgallery/GetAsset/393757C9-1DD8-B71B
-0BEF06BE19C76D4D/proxy/hires width="250">
```


 
如果你不想担心链接失效、网络连接不稳定或跟踪外部文件的问题，可以通过菜单栏中的 `Edit` ▸ `Insert Image` 将图片嵌入到笔记本中，也可以从剪贴板粘贴，或者将图片拖放到 Markdown 单元格中。嵌入图片使你的笔记本更具可移植性，但缺点是会增加文件大小，并使代码修订变得不太方便。

Markdown 单元格以及笔记本总体上，使得在格式化文档中包含代码、方程和图形变得容易。事实上，许多在线文章，例如 *Medium* 和 *Towards Data Science* 上的文章，都是使用 Jupyter Notebook 创建的。

## 保存笔记本

笔记本会在设定的时间后自动保存，通常是 120 秒。你可以通过在单元格中运行 `%autosave n` 魔法命令来覆盖此设置，其中 `n` 是秒数，`n=0` 表示禁用自动保存。这仅适用于单个笔记本和当前会话。每次打开笔记本时，你都需要运行包含该魔法命令的单元格才能使其生效。有关如何全局更改所有笔记本的自动保存设置的说明，请在线搜索 `autosavetime` Jupyter 扩展（我们将在本章后面介绍如何使用扩展）。

要在任何时候手动保存笔记本，可以使用工具栏上的 `Save` 图标、键盘快捷键 `CTRL-S`，或从菜单栏选择 `File` ▸ `Save and Checkpoint`。

每次手动保存笔记本时，都会在名为 `.ipynb_checkpoints` 的文件夹中创建一个*检查点*文件，该文件夹位于初始 `.ipynb` 文件的同一文件夹中。你可以通过单击菜单中的 `File` ▸ `Revert to Checkpoint`，然后单击最后一个检查点的日期戳，将笔记本重置为检查点版本。

检查点很重要，因为自动保存只更新 `.ipynb` 文件。这使你可以安全地工作一段时间而无需手动保存。如果你发现自己走进了死胡同或犯了某些错误，你总是可以使用检查点文件恢复到较早的版本。

## 关闭笔记本

要正确关闭笔记本，请从菜单栏选择 `File` ▸ `Close and Halt`。接下来，在仪表板中按 `Quit` 按钮，然后关闭窗口。

如果你登录到另一台服务器，而不是在本地工作，则需要使用笔记本右上角的 `Logout` 按钮或 Jupyter 仪表板右上角的 `Logout` 按钮来注销。

## 获取帮助

Help 菜单虽然非常直观，但值得提及。除了笔记本界面导览和文档外，它还提供了许多有用库的文档的便捷链接，如 Python、NumPy、pandas、Matplotlib 等（图 5-14）。

![Image](img/05fig14.jpg)

*图 5-14：Help 菜单*

### 键盘快捷键

你还可以调出*命令*模式和*编辑*模式的键盘快捷键列表。你可能已经注意到，单元格边框开始时是蓝色的，当你点击它们时会变成绿色。*蓝色*单元格表示你处于命令模式；*绿色*单元格表示编辑模式。

在命令模式下，整个笔记本被选中。在编辑模式下，焦点集中在单个单元格上。虽然有一些重叠，但命令模式的键盘快捷键（表 5-2）帮助你操作*单元格*，而编辑模式的快捷键（表 5-3）帮助你在单元格中处理*文本*。

**表 5-2：** 选定的命令模式键盘快捷键

| **快捷键** | **说明** |
| --- | --- |
| `H` | 显示所有键盘快捷键 |
| `ENTER` | 进入单元格编辑模式 |
| `SHIFT-ENTER` | 运行单元格并选择下方单元格 |
| `CTRL-ENTER` | 运行选中的单元格 |
| `F` | 查找和替换 |
| `Y` | 将单元格模式更改为代码 |
| `M` | 将单元格模式更改为 Markdown |
| `1` 到 `6` | 将单元格更改为标题模式（1 = 最大；6 = 最小） |
| `UP` | 选择上方单元格 |
| `DOWN` | 选择下方单元格 |
| `A` | 在上方插入单元格 |
| `B` | 在下方插入单元格 |
| `X` | 剪切选中的单元格 |
| `C` | 复制选中的单元格 |
| `V` | 在下方粘贴单元格 |
| `SHIFT-V` | 在上方粘贴单元格 |
| `D`, `D` | 删除选中的单元格 |
| `Z` | 撤销删除单元格 |
| `SHIFT-M` | 合并选中的单元格，或如果只选中一个则与下方单元格合并 |
| `S`（或 `CTRL-S`） | 保存并创建检查点 |
| `L` | 切换行号 |
| `O` | 切换选中单元格的输出 |
| `I`, `I` | 中断内核 |
| `SPACE` | 向下滚动笔记本 |
| `SHIFT-SPACE` | 向上滚动笔记本 |

**表 5-3：** 选定的编辑模式键盘快捷键

| **快捷键** | **说明** |
| --- | --- |
| `CTRL-M`（或 `ESC`） | 进入命令模式 |
| `UP` | 光标上移 |
| `DOWN` | 光标下移 |
| `CTRL-UP` | 转到单元格开头 |
| `CTRL-DOWN` | 转到单元格末尾 |
| `CTRL-LEFT` | 向左移动一个单词 |
| `CTRL-RIGHT` | 向右移动一个单词 |
| `CTRL-]` | 缩进 |
| `CTRL-` | 取消缩进 |
| `CTRL-/` | 切换注释 |
| `CTRL-D` | 删除整行 |
| `CTRL-A` | 全选 |
| `CTRL-Z` | 撤销 |
| `CTRL-Y` | 重做 |
| `CTRL-BACKSPACE` | 删除前一个单词 |
| `CTRL-DELETE` | 删除后一个单词 |
| `SHIFT-ENTER` | 运行单元格并选择下方 |
| `CTRL-ENTER` | 运行选中的单元格 |
| `CTRL-SHIFT-hyphen` | 在光标处拆分单元格 |
| `INSERT` | 切换覆盖标志 |
| `CTRL-S` | 保存并创建检查点 |

要查看完整的可用快捷键列表，请单击 `Help` ▸ `Keyboard Shortcuts`，或在命令模式下按键盘上的 `H`。如果这些快捷键还不够，你可以在 Notebook 应用程序本身中使用 `Edit keyboard Shortcuts` 项来自定义命令模式快捷键。一个对话框将指导你完成添加自定义键盘快捷键的过程。之后，从 Notebook 中设置的键盘快捷键将保存到你的配置文件中。

### 命令面板

你可以将光标悬停在工具栏上的项目（[图 5-5）上以显示它们的用途。这些都很简单，除了可能是命令面板图标，它的形状像一个键盘。

在 Jupyter Notebook 和 JupyterLab 中，所有用户操作都通过一个集中式的命令系统处理。这些包括菜单栏、上下文菜单、键盘快捷键等。为了方便起见，命令面板提供了一种基于键盘驱动的方式来搜索和运行这些命令（图 5-15）。

![Image](img/05fig15.jpg)

*图 5-15：命令面板的一部分*

你也可以在命令模式下使用 `P` 和在编辑模式下使用 `CTRL-SHIFT-P` 打开命令面板。要退出命令面板，请按 `ESC` 键。

## 使用笔记本扩展

你可以通过使用 JavaScript 编写的扩展来扩展 Notebook 环境的功能。这些模块被称为 *nbextensions*，基本上是附加组件或插件，可以自动完成代码、隐藏代码单元格、拼写检查 Markdown 单元格、创建目录、打开用于隔离实验的"草稿"单元格等。你也可以编写自己的自定义扩展。要查看完整的可用扩展列表，请访问 *[`jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions.html`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions.html)*。

**注意**

*经典 Notebook 扩展在 JupyterLab 版本中无法工作，后者有自己的一套扩展。你可以在下一章中了解这些扩展。*

### 安装扩展

`jupyter_contrib_nbextensions` 包是一个社区贡献的 nbextensions 集合。要在浏览器中本地加载这些扩展，你需要将其安装在你的 *base* 环境中（如果你使用模块化方法）或你的项目环境中（如果你使用简单方法）。例如，要在 *base* 中使用 CLI 安装，首先使用以下命令激活环境：

```
conda activate base
```

然后，输入以下内容：


 
 ```
conda install -c conda-forge jupyter_contrib_nbextensions
```

最后，将 JavaScript 和 CSS 文件安装到 Notebook 可以找到的位置：

```
jupyter contrib nbextension install --user
```

`CSS`（`Cascading Style Sheets` 的缩写）描述了笔记本中的 HTML 元素如何显示。`--user` 标志安装到用户的主 Jupyter 目录中。或者，使用 `--system` 标志将安装到系统范围的 Jupyter 目录中。

确认安装完成后，重新启动 notebook 服务器。

### 启用扩展

现在，你应该在 Jupyter 主页上看到一个 Nbextensions 选项卡，其中列出了可选的 nbextensions，如图 5-16 所示。

![Image](img/05fig16.jpg)

*图 5-16：Jupyter 仪表板上的新 Nbextensions 选项卡（显示为截断）*

点击扩展名称会启动其 README 文件。例如，如果你点击 `Tree Filter` nbextension 并向下滚动，你会看到对其功能的描述以及如何使用它的演示（图 5-17）。

![Image](img/05fig17.jpg)

*图 5-17：点击 nbextension 名称会启动其描述性的 README 文件。*

点击扩展名称旁边的复选框即可启用该扩展。你也可以从 CLI 启用和禁用 nbextensions（其中 `<extension_name>` 代表扩展的名称）：

```
jupyter nbextension enable <extension_name>
```

以及：

```
jupyter nbextension disable <extension_name>
```

要了解更多关于 `jupyter_contrib_nbextension` 包的信息，请访问 *[`jupyter-contrib-nbextensions.readthedocs.io/`](https://jupyter-contrib-nbextensions.readthedocs.io/)*。要查找最新的扩展，请在线搜索"useful Jupyter Notebook extensions"。

## 使用 Widgets

`Widgets`，是"Windows Gadgets"的缩写，是交互式对象，如滑块、单选按钮、下拉菜单、复选框等。Widgets 让你可以为笔记本构建 GUI，使其更容易探索数据、设置模拟、接受用户输入等。

在本节中，我们将使用 `ipywidgets` 扩展来创建 widgets。一些示例显示在图 5-18 中。有关 widgets 的完整列表及其可配置参数，请访问文档 *[`ipywidgets.readthedocs.io/en/stable/examples/Widget%20List.html`](https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20List.html)*。

![Image](img/05fig18.jpg)

*图 5-18：ipywidgets 中可用的多种 widget 类型*

我们不会在这里涵盖每一种 widget 类型，但会涵盖足够的内容，让你有信心自行探索。

### 安装 ipywidgets

`ipywidgets` 扩展可以像任何包一样安装。以下说明将使用 CLI，但你可以轻松地使用 Navigator GUI 复制它们。

如果你使用的是朴素方法，即 notebook 包安装在你的 conda 环境中，请打开 Anaconda Prompt（Windows）或终端（macOS 和 Linux），激活目标环境，然后输入以下内容：

```
conda install -c conda-forge ipywidgets
```

如果你使用的是模块化方法，即 Jupyter Notebook 和 IPython 内核安装在不同的环境中，你还需要在包含 Jupyter Notebook 服务器的环境中安装 `widgetsnbextension` 包。`widgetsnbextension` 包配置经典的 Jupyter Notebook 以显示和使用 widgets。现在让我们为 `base` 和 `my_nb_proj_env` 环境执行此操作（你需要替换 `my_nb_proj_env` 的路径）：

```
conda install -n base -c conda-forge widgetsnbextension
conda install -p C:\Users\hanna\my_nb_proj\my_nb_proj_env -c conda-forge ipywidgets
```

安装 `ipywidget` 包后，你可以轻松地手动创建 widgets，或者使用 `interact` 或 `interactive` 类。

### 使用 Interact 创建 Widgets

`ipywidgets.interact` 类帮助你生成用于探索和交互数据的 widgets。让我们在一个新的笔记本中尝试一下。

打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中）。你应该在 `base` 环境中（如果没有，请输入 `conda activate base`）。因为我们要保存一个新的笔记本，在启动 Jupyter Notebook 之前，导航到你的 `my_nb_proj\notebooks` 目录：

```
cd C:\Users\hanna\my_nb_proj\notebooks
jupyter notebook
```

从 Jupyter 仪表板中，选择 **New** ▸ **Python [conda env:my_nb_proj_env]**。当无标题的笔记本出现在浏览器中时，将其重命名为 `widgets` 并保存。

在第一个单元格中，输入并运行以下代码：

```
 import numpy as np
   import matplotlib.pyplot as plt
➊ from ipywidgets import interact

   x = np.linspace(0, 6)

   def sine_wave(w=1.0):
       plt.plot(x, np.sin(w * x))
       plt.show()

➋ interact(sine_wave);
```

使用此代码，你导入 NumPy、Matplotlib 和 `ipywidgets` 中的 `interact` 类 ➊。然后你使用 NumPy 的 `linspace()` 方法返回指定区间（0-6）内均匀分布的数字数组，并将其赋值给 `x` 变量（我们在第 18 章中详细介绍 NumPy）。接下来，你定义一个简短的函数，将 `x` 值乘以 `x` 的正弦值再乘以一个名为 `w` 的标量，并绘制结果。最后，你调用 `interact()` 并传递 `sine_wave()` 函数 ➋。这将产生如图 5-19 所示的滑块 widget。滑动控制旋钮会重新定义 `w` 的值，并自动调用 `sine_wave()` 函数来更新绘图。

![Image](img/05fig19.jpg)

*图 5-19：交互式地更改滑块会更新正弦波绘图。*

请注意，你不需要指定滑块 widget。Ipywidgets 检测到我们在 `sine_wave()` 函数中传递了一个浮点值（`w=1.0`），因此知道要使用浮点滑块。如果我们传递的是整数，它就会创建一个整数滑块。

你也可以将 `interact()` 用作 Python *装饰器*。我们在第 13 章中介绍了装饰器；这些是用于增强另一个函数行为的函数。要将 `interact()` 用作装饰器，请在 `widgets` 笔记本底部插入一个新单元格并运行以下代码：

```
➊ @interact(w=1.0)
   def sine_wave(w):
       plt.plot(x, np.sin(w * x))
       plt.show()
```

你必须运行前面的单元格才能使其工作，因为我们没有重新导入库或重新赋值 `x` 值。当你运行当前单元格时，装饰器 ➊ 会为你调用正弦波函数。

在这些示例中，当你移动滑块时，`interact()` 会尝试更新绘图，有时会引入显示延迟。为了防止 `interact()` 立即更新，你可以改为从 `ipywidgets` 导入 `interact_manual()` 方法，并使用它来调用 `sine_wave()` 函数。在这种情况下，直到你停止移动滑块并按下 **Run Interact** 按钮，绘图才会更新（图 5-20）。

![Image](img/05fig20.jpg)

*图 5-20：interact_manual() 方法生成一个用于手动运行 interact 的按钮。*

如你所见，`interact` 根据输入确定要生成的 widget 类型。如果你传递一个布尔值，例如 `x=True`，它将生成一个复选框。一个字符串，如 `x='Hello, World!'`，会生成一个文本框。传递列表或字典将生成一个下拉菜单。例如，在 `widgets` 笔记本底部插入一个新单元格并运行以下代码：

```
def languages(descriptor):
    return descriptor

options = {'The King': 'Python', 'Not bad': 'Julia', 'Up and Coming': 'Go'}
interact(languages, descriptor=options);
```

你应该得到如图 5-21 所示的输出。

![Image](img/05fig21.jpg)

*图 5-21：由 interact 生成的下拉菜单*

`interact` 类抽象了许多决策，因此很容易使用。对于更多的控制，你可以尝试 `interactive` 类或手动生成 widgets。

### 使用 Interactive 创建 Widgets


 
 `ipywidgets.interactive` 类让你能够访问与控件绑定的信息，例如其关键字参数和结果。与 `interact()` 不同，你需要使用 `display()` 方法在屏幕上显式显示控件。

让我们来看一个示例。在你的控件笔记本底部插入一个新单元格，然后输入以下代码：

```
from ipywidgets import interactive

def my_function(x):
    return x

widget = interactive(my_function, x=5)
display(widget)
```

运行该单元格，然后将滑块移动到值 8。现在，在其下方插入一个单元格并运行以下代码：

```
print(widget.result)
```

输出应该是 `8`。这让你可以在后续代码中使用控件的结果，而不仅仅是查看结果。

### 手动创建控件

`interact` 和 `interactive` 类几乎能自动创建控件。但如果你想对过程有更多控制，可以通过指定想要的控件来"手动"创建它们。你将能够定义布局和样式、命名控件、将它们链接在一起、获取事件等。

让我们来实践一个示例。首先在你的 `widgets.ipynb` 笔记本底部插入一个新单元格，然后运行以下代码：

```
import ipywidgets as widgets

slider = widgets.IntSlider(value=0,
                           min=0, 
                           max=20, 
                           step=2, 
                           description='A Slider',
                           orientation='horizontal')
display(slider)
```

这会生成 图 5-22 中的整数滑块条。

![Image](img/05fig22.jpg)

*图 5-22：一个命名整数滑块条*

通过直接构建控件，你能够指定额外的参数，如显示名称（`description`）和方向（水平或垂直）。要查看所有可用参数，请在当前单元格中添加 `display(slider.keys)`，或者在新单元格中运行 `slider.keys`。你可以在前面引用的文档链接中找到示例用例。

单独的滑块条用处不大，但与 `interactive` 类类似，你可以访问滑块的值，这里是通过 `.value` 属性。在新单元格中运行以下代码：

```
print(f"Slider value = {slider.value}")
```

这应该会产生以下输出：

```
Slider value = 0
```

### 处理事件

用户与控件交互会产生一个*事件*。例如，当你按下按钮控件时会发生*点击*事件。处理事件时，你要告诉程序如何处理结果。这通常涉及编写一个"事件处理"函数。

要捕获输出并确保其显示，你必须将其发送到 `Output` 控件，或将想要显示的信息放入 `HTML` 控件。让我们来看一个 `Output` 示例。

在你的控件笔记本底部插入一个新单元格，然后运行以下代码：

```
 import ipywidgets as widgets
 from IPython.display import clear_output

   button1 = widgets.Button(description='Python')
   button2 = widgets.Button(description='Go')
   button3 = widgets.Button(description='Rust')
   output = widgets.Output()

   print("Pick your favorite language:")
   display(button1, button2, button3, output)

   def event_handler(button):
       with output:
           clear_output()
           print("Your favorite language is {}".format(button.description))

   button1.on_click(event_handler)
   button2.on_click(event_handler)
   button3.on_click(event_handler)
```

这会生成 图 5-23 中的输出。点击按钮会打印出按钮的描述（名称）。

![Image](img/05fig23.jpg)

*图 5-23：处理按钮点击事件*

每次点击按钮时，输出都会保留在输出单元格中，因此需要从 `IPython` 导入 `clear_output()` 方法。该方法让你在每次点击按钮时都能重新开始。接下来，创建三个按钮控件和一个用于显示结果的输出控件。

要处理按钮点击事件，定义一个名为 `event_handler()` 的函数，它接受一个按钮对象作为参数。使用输出控件，首先清除显示以移除之前任何按钮点击的输出，然后打印被点击按钮的名称。最后，对于每个按钮，使用 `Button` 控件的 `on_click()` 方法并传入事件处理函数。这会将函数绑定到按钮点击事件。

### 自定义控件

`ipywidgets` 提供的控件开箱即用就很美观，但你可以根据需要修改它们。控件的 `layout` 属性让你能够控制控件的大小、边框、对齐方式和位置等。你还可以将控件排列成网格图案。

在上一节的事件处理代码示例中，在 `button1` 变量赋值上方添加以下行，并按所示修改 `button1` 代码：

```
layout = widgets.Layout(width='300px', height='50px', border='solid 2px')
button1 = widgets.Button(description='Python', layout=layout)
```

运行该单元格，你应该会得到 图 5-24 所示的输出。正如你可能猜到的，*px* 代表*像素*。

![Image](img/05fig24.jpg)

*图 5-24：Python 按钮（button1）的新布局*

方便的是，许多控件允许你使用预定义样式。在前面的示例中，按如下方式修改 `button1` 赋值，然后运行该单元格：

```
button1 = widgets.Button(description='Python', button_style='danger')
```

Python 按钮应该会变成红色。其他预定义的按钮样式选项有 `primary`（蓝色）、`success`（绿色）、`info`（青色）和 `warning`（橙色）。

如果你需要更多控制，`style` 属性会公开控件的非布局相关样式属性。该属性的属性是控件特定的；你可以使用 `keys` 属性列出它们。例如，对于前面示例中的 `button1`，你可以运行 `button1.style.keys`。

假设你想让 Python 按钮变成粉色，这是一种预定义样式中没有的颜色。在这种情况下，你首先需要将 `button1` 改回原始状态，然后使用 `style` 属性设置其背景颜色：

```
button1 = widgets.Button(description='Python')
button1.style.button_color = 'pink'
```

这些示例只是你能做的事情的一小部分。要查看更多选项，请访问文档 *[`ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html`](https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html)*。

### 将控件嵌入其他格式

笔记本菜单栏提供了 Widgets 选项，用于将交互式控件嵌入静态网页、Sphinx 文档（熟悉的"Read the Docs"网页）以及 `nbviewer` 网页应用上的 HTML 转换笔记本。以下是菜单项：

**Save Notebook Widget State** 将当前控件状态作为元数据保存，允许笔记本文件以渲染后的控件进行渲染。

**Clear Notebook Widget State** 删除保存的状态（你需要重启内核）。

**Download Widget State** 触发下载一个 JSON 文件，其中包含当前使用的所有控件模型的序列化状态。

**Embed Widgets** 提供一个包含 HTML 页面的对话框，用于嵌入当前控件。为了支持自定义控件，它使用 RequireJS 嵌入器。

要了解更多关于嵌入的信息，请访问 *[`ipywidgets.readthedocs.io/en/latest/embedding.html#`](https://ipywidgets.readthedocs.io/en/latest/embedding.html#)*。

## 分享笔记本


 
科学工作很少在孤立的环境中进行。你需要一种分享笔记本的方式。在某些情况下，你希望分享一个`可执行`版本；例如，给会运行和修改笔记本的同事（面向程序员）。在其他情况下，你希望分享一个`已执行`笔记本的静态副本，其中包含所有生成的图表和输出（面向非程序员）。后者可能包括那些不想安装 Notebook、处理其数据或包依赖项，或等待长时间运行的笔记本完成的利益相关者。

笔记本以 JSON 格式保存，需要渲染才能阅读。在接下来的章节中，我们将讨论一些下载和分享笔记本的方法。

## 使用 Kernel 菜单检查和运行笔记本

笔记本的一个问题是，单元格可能不按顺序运行，它们可能被删除，而且无法保证正确的执行顺序可以轻松重复。正如我们在前面关于 Jupyter Qt 控制台和 Spyder 的章节中所看到的，驻留在内存中的导入和变量赋值可能会导致混淆和意外后果。

因此，在分享工作之前，强烈建议你从`Kernel`菜单中点击`Restart & Run All`（图 5-25）。如果发生错误，修复第一个错误，重复该命令，然后继续下一个。

![Image](img/05fig25.jpg)

*图 5-25：Notebook Kernel 菜单*

另一个有用的菜单项是`Interrupt`。这对于长时间运行的笔记本很方便，以防你忘记更改参数或发现代码或输入中的某些错误。

## 下载笔记本

笔记本会自动保存为交互式的 `.ipynb` 文件。你可以直接通过电子邮件将这些文件发送给使用 Notebook 的同事。或者，`File` ▸ `Download as` 命令允许你将笔记本保存为多种不同的格式（图 5-26）。其中一些格式，如通过 LaTeX 的 PDF，需要安装某些包（如果没有安装，不用担心，你会收到一条错误消息，告知你需要什么）。其中更重要的格式包括 HTML 和 Python。

![Image](img/05fig26.jpg)

*图 5-26：Notebook File 菜单*

Python 选项将你的笔记本保存为下载文件夹中带有 `.py` 扩展名的文本文件。然后，你可以在控制台或 Spyder 等 IDE 中将此文件作为 Python 脚本运行。Markdown 单元格、单元格编号和其他非代码材料通过使用 `#` 符号进行注释。

例如，如果你使用 Python (`*.py*`) 下载上一节的 geyser 笔记本，你将获得以下脚本：

```
#!/usr/bin/env python
# coding: utf-8

#  ## Old Faithful geyser eruption dataset   
#  ### (Weisberg (2005) in *Applied Linear Regression*)

# In[1]:
get_ipython().run_line_magic('matplotlib', 'inline')
import pandas as pd
import seab as sns

df = sns.load_dataset('geyser')  # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})

# In[2]:
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);

# ![title](https://www.nps.gov/npgallery/GetAsset/393757C9-1DD8-B71B-0BEF06BE19C76D4D/proxy/
hires)
```

如果你在 Spyder 中打开这个 `geyser.py` 文件并运行它，你会看到表格形式的 DataFrame 输出和小提琴图，但看不到标题或老忠实泉的图片。

你还可以使用 `nbconvert` 工具从命令行导出笔记本。此工具已经支持 `Download as` 菜单选项，但在 CLI 中使用时（调用为 `jupyter nbconvert`），你可以方便地用一条命令将一批笔记本文件转换为另一种格式。要了解更多信息，请访问 *[`nbconvert.readthedocs.io/`](https://nbconvert.readthedocs.io/)*。

在你以适当的格式下载笔记本后，你仍然需要分享它。电子邮件是一种选择，但对于协作工作，你需要包含使用的任何外部数据文件。如果你的笔记本使用第三方包，你会希望分享环境或 requirements 文件（参见 第 2 章），以便那些体验分享的人可以设置相同的环境。在接下来的章节中，我们将看看通过第三方网站分享笔记本的一些便捷方式。

## 通过 GitHub 和 Gist 分享笔记本

部署笔记本的一种简单且灵活的方式是将它们放入`代码仓库`。这些网站存储源代码档案，提供版本控制来跟踪更改，并具有公共和私有组件。虽然有许多免费主机可供选择，但最受欢迎的是 `GitHub`。

GitHub, Inc. 是微软的子公司，是一家使用 `Git` 程序提供软件开发和版本控制的互联网托管服务的提供商。Git 允许你将想要分享的笔记本存储在计算机上的文件夹中，你可以将其视为`本地`仓库。要使此文件夹作为仓库运行，Git 还会在一个名为 `.git` 的隐藏文件夹中存储快照（特定时间点版本状态的记录）和元数据。这使其能够跟踪内容和文件的更改。你还可以包含支持性的数据文件和文件夹。

GitHub 网站允许你在线托管这些 Git 仓库的克隆，以便分享、进行协作工作和提供安全备份。你可以包含一个 `README.md` 文件来描述仓库中的内容。其他用户可以下载你的笔记本来运行和编辑它们。他们可以使用 Git 的版本控制系统上传他们的更改，这确保你的原始工作不会被覆盖。

要查看示例仓库，请点击此链接：*[`github.com/rlvaugh/Impractical_Python_Projects/`](https://github.com/rlvaugh/Impractical_Python_Projects/)*。请务必向下滚动查看 README 文件。

你可以从命令行运行 Git，但如果你是新手，或者只是想分享笔记本，我建议使用 `GitHub Desktop` GUI。Desktop 网站 (*[`docs.github.com/en/desktop/`](https://docs.github.com/en/desktop/)*) 将引导你完成设置免费账户和创建第一个仓库的步骤。此外，快速的在线搜索将揭示许多使用 GitHub 的优秀教程。

或者，如果你想要一种快速、简单且轻量级的分享笔记本的方式，你可以使用 `GitHub Gist`。Gist 基本上是一种分享文本的工具，因为笔记本以 JSON 格式保存，所以它们符合条件。Gist 是一个简单的解决方案，适用于你不需要大型仓库的情况，但你仍然可以获得 Git 的版本控制系统。事实上，`gist` 就是一个 Git 仓库，具有完整的提交历史、差异（diffs）、fork 和 clone 选项等。

当你创建 gist 时，你可以选择添加多个文件，但有限制。例如，要添加 Excel 电子表格，你需要将其保存为逗号分隔值（CSV）文件。同样，你不能添加图像文件。也不能添加目录。因此，如果你的项目数据量很大，你可能需要使用 GitHub Desktop 或命令行 Git 创建一个完整的 GitHub 仓库。

鉴于我们的 `geyser.ipynb` 笔记本简单且独立，让我们将其添加到 Gist。首先，访问 *[`gist.github.com/`](https://gist.github.com/)* 网站。如果你已经有 GitHub 账户，请点击 Gist 横幅右侧的 `Sign in`（图 5-27）。否则，点击 `Sign up` 创建一个免费账户。

![Image](img/05fig27.jpg)

*图 5-27：GitHub Gist 启动横幅*

登录后，点击横幅上的加号 (`+`)（图 5-28）创建一个 gist。

![Image](img/05fig28.jpg)

*图 5-28：登录后的 GitHub Gist 横幅*


 
在下一个窗口中，你会看到一大片空白区域用于添加文本（图 5-29）。系统还会提示你输入带有扩展名的文件名。输入`geyser.ipynb`，然后在**Gist description**框中输入`Old Faithful eruption notebook`。

![Image](img/05fig29.jpg)

*图 5-29：Gist 创建页面*

现在到了有趣的部分。在操作系统的文件资源管理器中，找到我们之前构建的`geyser.ipynb`文件，并将其拖放到 Gist 创建页面的空白文本框区域中。你应该能看到笔记本的 JSON 文本文件（图 5-30）。

![Image](img/05fig30.jpg)

*图 5-30：将笔记本拖放到 Gist 中的结果*

最后，点击右下角绿色按钮上的*箭头*查看保存选项。你可以创建私有（秘密）或公共的 gist（图 5-31）。选择秘密选项时，只有知道你的 URL 的人才能查看内容。让我们保密吧，所以点击**Create secret gist**。

![Image](img/05fig31.jpg)

*图 5-31：创建 gist 的选项*

**注意**

*如果有人猜测或偶然发现了秘密 gist 的 URL，他们将能够查看它。为了更安全，你需要使用 GitHub Desktop 或 Git 来创建私有仓库（见"Creating Your First Repository Using GitHub Desktop"，[`docs.github.com/`](https://docs.github.com/)）。*

几秒钟后，你应该能看到你的笔记本完全渲染为静态 HTML 文件。只有在保存之前执行过笔记本，小提琴图等输出才会显示出来。

如果向下滚动，你会看到添加评论的框。如果滚动到顶部，你会看到删除或编辑文件等操作的图标，如图 5-32 所示。如果你点击 Edit，笔记本将恢复为 JSON 格式（图 5-30）。虽然可以编辑此文本并更改笔记本，但我猜你不会想这样做。让我们看看其他选项。

![Image](img/05fig32.jpg)

*图 5-32：处理 gist 的选项*

通过点击**Download ZIP**按钮，用户可以将你的 gist 下载为机器上的文件夹，在那里他们可以编辑和运行笔记本。Embed 下拉菜单提供了将 gist 嵌入网站（如博客文章）、复制可共享链接或克隆 gist 的选项。嵌入选项适用于任何支持 JavaScript 的文本字段。在**Download ZIP**按钮左侧，有一个图标用于将 gist 保存到你的电脑并在 GitHub Desktop 中使用。

**注意**

*如果你在 GitHub 上分享笔记本的主要原因是协作处理笔记本内容，你应该在将笔记本添加到仓库之前清除其输出。这将使跟踪代码更改更加容易。要了解更多信息，请访问 [`mg.readthedocs.io/git-jupyter.html`](https://mg.readthedocs.io/git-jupyter.html)。*

要查看 Gist 的完整文档，请访问 *[`docs.github.com/en/github/writing-on-github/editing-and-sharing-content-with-gists/creating-gists/`](https://docs.github.com/en/github/writing-on-github/editing-and-sharing-content-with-gists/creating-gists/)*。还有一个名为`gist-it`的笔记本扩展，用于创建 gist（*[`jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/gist_it/readme.html`](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/gist_it/readme.html)*）。

将笔记本放入仓库后，你将有更多分发它们的选项。让我们看看一些最受欢迎的。

## 通过 Jupyter Notebook Viewer 分享笔记本

`Jupyter nbviewer`，或称`Notebook Viewer`，是一项免费服务，用于在线渲染托管在 GitHub 上的笔记本。当 GitHub 渲染引擎遇到困难时，例如处理大型笔记本、使用移动设备或使用某些基于 JavaScript 的库时，它非常有用。同事和利益相关者可以使用 nbviewer 查看输入和输出，但要执行代码，他们必须将笔记本下载到本地 Jupyter 安装中。

要使用 nbviewer，你只需启动网站（*[`nbviewer.jupyter.org/`](https://nbviewer.jupyter.org/)*）并将笔记本的 URL 粘贴到文本框中（图 5-33）。这会将笔记本渲染为静态 HTML 网页，并为你提供一个稳定的页面链接，你可以与他人分享。只要 GitHub 仓库中的笔记本位置不变，该链接将保持有效。

![Image](img/05fig33.jpg)

*图 5-33：nbviewer 网页应用程序*

该应用程序还支持浏览笔记本集合以及以其他格式渲染笔记本，如幻灯片和脚本。要分享多个笔记本，首先将它们全部放在同一个仓库中。然后，将 nbviewer 指向仓库地址，它会自动为用户创建可导航的索引。

你可以使用我们在上一节中创建的 gist 来测试 nbviewer。只需使用 Embed 菜单或剪贴板图标复制链接（见图 5-32），然后将其粘贴到 nbviewer 中。

## 通过 Binder 分享笔记本

`Binder`（*[`mybinder.org`](https://mybinder.org)*）是一个免费网站，专为与 GitHub 等*公共*仓库配合使用而设计。Binder 通过构建仓库的`Docker image`来运行存储在这些静态仓库中的笔记本。Docker image 是文件系统和参数的组合（见 *[`www.docker.com/`](https://www.docker.com/)*）。当你通过 URL 分享笔记本时，Binder 会提供你的代码以及运行它所需的所有软件。用户无需下载或安装任何内容。

Binder 的基础环境是精简的。如果你的项目使用任何第三方包，如`Matplotlib`或`NumPy`，你的 GitHub 仓库应包含`environment.yml`或`requirements.txt`文件。这些文件列出了你项目的包需求（见第 44 页的"Duplicating and Sharing Environments"）。Binder 会读取该文件并将任何包包含在 Docker image 中。如果你向 GitHub 提交新的更改，它会更新此 image。

image 构建完成后，你可以使用 Binder URL 分享你的笔记本。Binder 使用免费的`JupyterHub`（*[`jupyter.org/hub`](https://jupyter.org/hub)*）服务器来托管你的仓库。JupyterHub 是一项开源服务，允许机构在大量用户池中分享笔记本。使用你提供的公共 IP 地址，用户可以在实时 JupyterHub 实例中与你的代码和环境进行交互。

图 5-34 显示了 Binder 启动屏幕。我强烈建议点击此图顶部可见的 Python 链接，查看"Zero-to-Binder"初学者教程。主页底部还包含其他指导（未显示）。

![Image](img/05fig34.jpg)

*图 5-34：用于分享交互式笔记本的 Binder 在线表单*

用户可以执行你的笔记本，因此你需要提供任何数据依赖项。如果这些数据文件需要 10MB 或更少的内存，最简单的解决方案是将它们直接添加到你的 GitHub 仓库中。记住，Binder 必须能够访问公共仓库，因此你不应包含任何敏感信息。另外，请记住 Binder 仅在构建 Docker image 时下载数据，而不是在点击 Binder 链接时下载。仅当仓库有新的提交时，image 才会重新构建。


 
对于数据量在 10MB 到几百兆字节之间的情况，你需要在仓库中添加一个名为 `postBuild` 的文件。该文件是一个 shell 脚本，在 Docker 镜像构建过程中执行，且仅在构建新镜像时执行一次。欲了解更多信息，请参阅文档 [`mybinder.readthedocs.io/en/latest/using/config_files.html#postbuild-run-code-after-installing-the-environment/`](https://mybinder.readthedocs.io/en/latest/using/config_files.html#postbuild-run-code-after-installing-the-environment/)。

将大型文件放在 GitHub 仓库中或直接包含在 Binder 构建的镜像里是不现实的。你最好使用针对特定数据格式的库来流式传输数据。或者，你也可以在代码中按需下载。出于安全原因，出站流量仅限于 HTTP 或 GitHub 连接，因此你无法使用 FTP 站点通过 Binder 获取数据。

如果用户通过 Binder 修改了你的笔记本，他们将无法保存或推送更改到 GitHub 仓库。要保存更改，他们需要点击 `File` ▸ `Download as` ▸ `Notebook (.ipynb)` 将笔记本下载到自己的电脑上。

由于其数据限制、保存问题以及缺乏版本控制，Binder 最适合用于查看和运行笔记本。要协作`开发`笔记本，建议使用 Git 配合 GitHub。

## 其他分享选项

分享笔记本的其他选项包括但不限于 `Jovian` ([`jovian.ai/docs/`](https://jovian.ai/docs/))、`Google Colaboratory` ([`colab.research.google.com/notebooks/intro.ipynb/`](https://colab.research.google.com/notebooks/intro.ipynb/)) 和 `Microsoft Azure Notebooks` ([`notebooks.azure.com/`](https://notebooks.azure.com/))。这些选项通常比我们之前讨论的需要更多的设置，而且可能与 GitHub 兼容性不佳。所有这些都需要你有账户，并且 Jovian 需要在本地安装。在 Google 和 Microsoft 的选项中，笔记本界面看起来会有些不同。

Colab 允许用户协作并运行利用 Google 云资源的代码。这包括使用免费 GPU、将文档保存到 Google Drive，以及直接在浏览器中运行 `TensorFlow` 机器学习库。事实上，Google 有一个名为 "Seedbank" 的示例深度学习笔记本仓库，你只需点击一下按钮即可打开并运行。

Jovian 支持单元格级别的评论和讨论，以促进协作。Azure 可以帮助你从笔记本创建交互式演示文稿并轻松分享，不过无论如何，这做起来都很简单。

最后，如果你想完全控制谁可以访问你的笔记本以及如何使用它们，你可以设置自己的 `JupyterHub` 多用户 `Hub`。这让你可以为班级学生、企业数据科学工作组、科学研究项目等提供笔记本服务器。

要使用 JupyterHub，你需要一台运行中的 Unix 服务器（通常是 Linux），该服务器位于你的用户可以通过网络访问的某个地方。这可能需要配置公共服务器，最好由 IT 团队来完成，以确保安全问题得到妥善处理。欲了解更多信息，请访问 [`jupyterhub.readthedocs.io/en/latest/`](https://jupyterhub.readthedocs.io/en/latest/) 和 [`jupyter-server.readthedocs.io/en/latest/operators/public-server.html`](https://jupyter-server.readthedocs.io/en/latest/operators/public-server.html)。

**注意**

如果你只需要远程访问你的个人机器，你可以按照 [`jupyter-notebook.readthedocs.io/en/stable/public_server.html`](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html) 上的说明设置一个单用户的公共服务器。

## 信任笔记本

如果你在本地自己的电脑上运行 Notebook，你的笔记本就和你的电脑一样安全。但如果你是远程访问笔记本、分享笔记本，或者为多用户创建服务器，黑客利用笔记本的可能性就会增加。

问题在于笔记本包含存在于可执行代码上下文中的输出（通过 JavaScript）。理想情况下，代码不应该仅仅因为用户打开笔记本就执行，尤其是用户自己没有编写的代码。但在用户决定在笔记本中执行代码之后，无论代码做什么，都应该被视为受信任的。

为了解决这个问题，Jupyter 开发人员实现了旨在防止未经明确用户输入就执行不可信代码的安全模型。为了确保笔记本是"可信的"，每当它被执行和保存时，都会根据笔记本内容的摘要连同密钥一起计算签名。这存储在一个只能由当前用户写入的数据库中。默认情况下，该数据库的位置如下：

- Windows 中：`%APPDATA%/jupyter/nbsignatures.db`
- macOS 中：`~/Library/Jupyter/nbsignatures.db`
- Linux 中：`~/.local/share/jupyter/nbsignatures.db`

每个签名代表一系列输出，这些输出是由用户执行的代码产生的。如前所述，任何在交互式会话中生成并保存的输出都被视为可信的。

当用户打开笔记本时，服务器会计算其签名。如果在用户的数据库中找到该签名，任何 HTML 和 JavaScript 输出都将被信任。否则，它就是不可信的。

在协作处理笔记本时，其他用户会有不同的密钥，因此笔记本共享给他们时将处于不可信状态。管理这种情况有三种推荐方法：

- 打开后重新运行笔记本（并非总是可行，而且你应该信任发送者）。
- 通过 `File` ▸ `Trusted notebook` 显式信任笔记本（参见 图 5-26），或者在命令行中运行 `jupyter trust /path/to/notebook.ipynb`。这些方法会加载笔记本，计算新的签名，并将该签名添加到用户的数据库中。
- 共享"笔记本签名数据库"，并使用专为项目配置的配置。

关于最后一种方法的详细说明，以及有关笔记本和服务器安全的更多信息，请参阅文档 [`jupyter-notebook.readthedocs.io/en/stable/security.html`](https://jupyter-notebook.readthedocs.io/en/stable/security.html)。

## 将笔记本转换为幻灯片

完成项目后，你可以直接将笔记本转换为幻灯片来展示结果。这很像 Microsoft PowerPoint，但显著的区别是你可以实时运行代码，获得动态和沉浸式的体验。让我们通过一个示例来演示，采用模块化方法，即从 `base` 环境运行 Jupyter Notebook。

### 安装 RISE 扩展

要在幻灯片中实现交互式编码，你需要安装 `Reveal.js – Jupyter/IPython Slideshow Extension (RISE)`。首先，关闭当前正在运行的任何 Jupyter 笔记本。接下来，打开 Anaconda Prompt（在 Windows 上）或终端（在 macOS 或 Linux 上），并在 `base` 环境中运行以下命令：

```
conda install -c conda-forge rise
```

现在，Notebook 可以找到这个扩展，并在仪表板页面的 nbextensions 选项卡中显示它。确保你在安装 Notebook 的 conda 环境中安装 RISE。

### 创建幻灯片

让我们创建一个新的笔记本，用于演示幻灯片功能。因为我们要保存新文件，所以将从之前创建的 `notebooks` 文件夹启动 Notebook。

激活 `base` 环境（Jupyter Notebook 安装的位置）。接下来，使用 `cd` 命令和你的个人路径打开你的 `notebooks` 目录，然后启动 Notebook：

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
jupyter notebook
```


 
当 Notebook 仪表板在浏览器中打开时，点击 Files 选项卡右上角的 `New` 按钮，打开一个下拉菜单（图 5-4）。要在 `my_nb_proj` 环境中激活内核，请从列表 SPLM 中选择 `Python [conda env:my_nb_proj_env]`。请记住，这让我们可以从 `base` 环境启动 Notebook，然后在 `another` 环境中工作。

当空白笔记本出现时，点击窗口顶部附近的 `Untitled`，将新笔记本重命名为 `slideshow` 并保存。你还应该在工具栏的最右侧看到新的 RISE 图标（图 5-35）。

![Image](img/05fig35.jpg)

*图 5-35：工具栏末端的 RISE 图标*

从顶部菜单中，点击 `View` ▸ `Cell Toolbar` ▸ `Slideshow`。笔记本中的第一个空单元格现在应该包含一个用于选择幻灯片类型的下拉菜单，如（图 5-36）所示。

![Image](img/05fig36.jpg)

*图 5-36：幻灯片模式下的空笔记本单元格。注意右侧的选择幻灯片类型菜单。*

此菜单提供了六个选项，描述见 表 5-4。最常用的是 Slide、Skip 和 Notes。

**表 5-4：** 幻灯片类型菜单

| **幻灯片类型** | **描述** |
| --- | --- |
| Slide | 开始新幻灯片。演示时，使用左右箭头键切换幻灯片。 |
| Sub-slide | 创建带有过渡动画的子页面。使用上下箭头键切换。 |
| Fragment | 创建幻灯片的隐藏部分，使用空格键切换显示。 |
| Skip | 指示所选幻灯片应被跳过且不显示。适用于隐藏不会生成演示可视化效果的代码。 |
| Notes | 指示所选幻灯片代表演讲者备注。 |
| - | 指示当前单元格应与上一个单元格行为相同。 |

现在，让我们制作一个关于 `logarithmic spirals`（对数螺旋）的简短幻灯片，这是自然界中常见的形状（图 5-37）。

![Image](img/05fig37.jpg)

*图 5-37：自然界中对数螺旋的一些示例*

首先制作一个标题幻灯片。在第一个单元格中，将 `Slide Type` 菜单设置为 `Slide`。然后，使用顶部工具栏，将单元格类型更改为 `Markdown` 并输入以下内容：

```
# Spira mirabilis:  The Miraculous Spiral
```

在键盘上，按 `CTRL-ENTER` 退出 Markdown 模式。

在标题下方插入一个新单元格，将其类型设置为 `Slide` 和 `Markdown`，如前所述，然后输入以下内容：

```
### - Why does a hurricane look like a galaxy? Or the chambers in a nautilus
shell resemble the swirls in a pinecone?  

### - Growth in nature is a geometric progression, and spirals that increase
geometrically are *logarithmic*. 

### - Logarithmic spirals can be plotted using Python with the polar equation:  
## $r = ae^{b\theta}$  
*Where:
r = radius   
a is the scaling factor (size of spiral)   
b is the growth factor that controls the ″openness″  
$\theta$ controls length of spiral*
```

按 `CTRL-ENTER` 执行代码。

插入一个新单元格，将其类型设置为 `Slide` 和 `Code`。接下来，输入以下代码，该代码应用极坐标方程并生成交互式滑块。这些滑块让你可以评估 `a`、`b` 和 `θ` 参数的影响。现在不要担心所有细节；我们将在本书后面介绍 NumPy 和 Matplotlib 库。

```
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

def log_spiral(a=1, b=0.2, t=4):
    theta_radians = np.arange(0, t * np.pi, 0.1)
    radii = [a * np.exp(b * rad) for rad in theta_radians]
    plt.polar(theta_radians, radii, 'o', c='black')

interact(log_spiral);
```

接下来，在前一个单元格下方插入一个新单元格，将其类型设置为 `Notes` 和 `Markdown`。这个单元格可以在你向观众描述动态图表时提示你参数的含义。输入以下内容，然后按 `CTRL-ENTER` 执行：

```
##### a: (scaling factor) controls size
##### b: (growth factor) controls openness
##### t: (theta) controls length
```

代表"幻灯片备注"的单元格必须紧跟在与其关联的单元格之后。

用一个新的单元格完成演示，其类型设置为 `Slide` 和 `Markdown`。输入以下内容，然后按 `CTRL-ENTER`：

```
## The End
```

要启动幻灯片，首先保存笔记本，然后点击顶部单元格，再点击 `RISE` 按钮（图 5-35）。要操作幻灯片，请使用 表 5-5 中的键盘快捷键。有关完整快捷键列表，包括操作虚拟黑板的功能，请点击每张幻灯片左下角可见的 `?` 图标。

**表 5-5：** 选定的 RISE 键盘快捷键

| **快捷键** | **结果** |
| --- | --- |
| `ALT-R` | 进入或退出 RISE（幻灯片模式） |
| `SPACE` | 前进到下一张幻灯片 |
| `SHIFT-SPACE` | 返回上一张幻灯片 |
| `SHIFT-ENTER` | 评估并选择下一个可见单元格 |
| `HOME/END` | 跳转到开头/结尾 |
| `T` | 打开演讲者备注窗口 |

使用空格键导航到代码单元格。如果你尚未执行此单元格，请立即按 `CTRL-ENTER` 或 `SHIFT-ENTER` 执行。你可能需要手动调整窗口以使图表正确显示。缓慢移动滑块，查看参数如何影响图表。这在 PowerPoint 中是无法做到的！

### 使用演讲者备注

幻灯片附带一个演讲者备注窗口，可以帮助你运行演示。它显示当前幻灯片、即将出现的幻灯片、演讲者备注以及当前和已用时间（图 5-38）。你可以在笔记本电脑屏幕上打开此窗口，同时投影幻灯片。要进入此模式，请在幻灯片模式下按 `T` 键。

![Image](img/05fig38.jpg)

*图 5-38：RISE 演讲者备注窗口*

对于远程会议，Binder（在 第 129 页 的"通过 Binder 共享笔记本"中讨论）让你可以在浏览器内免费主持实时幻灯片会话，用户无需 Python 或 Jupyter 即可查看。对于非实时查看，幻灯片可以导出为单个 HTML 文件。

关于幻灯片的更多内容，我无法在此一一涵盖。Jupyter 项目文档对幻灯片模式的介绍不多，但你可以通过在线搜索"Jupyter Notebook slideshow"找到大量详细的教程和技巧。

## 小结

Jupyter Notebook 非常受欢迎，这是有充分理由的；它有用、简单且有趣！通过允许你将所有分析和评论存储在一个地方，笔记本使记录工作、分享工作、展示工作以及快速从上次离开的地方继续变得简单。

尽管如此，不要`过于`迷恋笔记本，因为它们并非完美无缺。它们的单元格组织方式鼓励全局命名空间的污染，不鼓励编写可重用的函数和类，并使源代码控制和单元测试变得困难。这些就是我们在 第 4 章 中学习 Spyder 的原因，也是接下来我们将要介绍 JupyterLab 的原因。掌握了 Notebook、Spyder 和 JupyterLab 的知识，你将始终能够为手头的任务选择最佳工具。

## 6 JUPYTERLAB：你的科学中心

![image](img/common.jpg)

`JupyterLab` 是 Project Jupyter 的基于 Web 的界面。它将你需要的每一个科学计算组件整合到一个交互式协作环境中。其灵活的布局让你能够高效地执行完整的计算工作流，从加载数据到生成最终报告。其架构也是可 hack 的，这意味着它是可扩展的，并且对开发者开放。


 
如果你从本书开头就开始阅读，那么你已经接触过多个 JupyterLab 组件，例如控制台（第 3 章）、文本编辑器（第 4 章）和 Jupyter Notebook（第 5 章）。因此，我们不会在这里重复之前的内容；相反，我们将重点介绍 JupyterLab 的新界面以及其他一些功能。

**注意**

*JupyterLab 正在积极开发中，新功能正在定期添加。为了确保你了解 JupyterLab 的最新状态，请务必查看 [`jupyterlab.readthedocs.io/`](https://jupyterlab.readthedocs.io/) 上的完整文档。*

## 何时使用 JupyterLab 而不是 Notebook？

JupyterLab 开发人员基于 2015 年用户体验调查的结果创建了新界面，该调查表明 Jupyter Notebook 需要更大的灵活性和集成度。用户不仅希望轻松访问笔记本，还希望轻松访问文本编辑器、终端、数据查看器、调试器、Markdown 编辑器、CSV 编辑器、文件浏览器、IPython 集群管理器等。

JupyterLab 不仅提供了这些工具，还允许你在它们之间共享内核。在单个浏览器窗口中，你可以在一个标签页中处理笔记本，在另一个标签页中编辑相关的数据文件，在终端中检查资源或进程，在控制台中测试概念，在文件管理器中轻松查找和打开文件，更改显示语言等等。与 Notebook 一样，它也是免费且开源的。

Jupyter Notebook 非常适合数据探索、增量软件开发和文档编写，而 JupyterLab 通过提供许多传统 IDE 中的功能，支持更严肃的软件开发。但如果你热爱 Notebook，别担心；JupyterLab 基本上是一个建立在现有 Jupyter 架构之上的新前端。它使用与经典 Jupyter Notebook 相同的服务器和文件格式，因此与你现有的笔记本完全兼容。事实上，你可以在同一个计算机上并排运行经典 Notebook 应用和 JupyterLab。

## 安装 JupyterLab

正如我们在 第 2 章 中讨论的，最好为每个项目创建专用的 conda 环境。要在 JupyterLab 中使用这些环境，你有两个主要选择：你可以在每个 conda 环境中直接安装 JupyterLab，或者将每个环境链接到 `base` 环境中的 JupyterLab 安装。我们将第一种选择称为 `naive` 方法，第二种称为 `modular` 方法。虽然通常推荐模块化方法，但如果某个项目需要锁定特定版本的 JupyterLab，你会希望使用 naive 方法。

### Naive 方法

使用 naive 方法，你可以直接在 conda 环境中安装 JupyterLab。然后，你可以导入和使用同一环境中安装的任何包。这是最简单的方法，但随着你的 `pkgs` 文件夹中积累了不同版本的 JupyterLab，它可能会变得资源密集。

#### 使用 Anaconda Navigator 安装和启动 JupyterLab

要使用 Anaconda Navigator 在新环境中安装 JupyterLab，首先通过 Windows 的"开始"菜单、macOS 的 Launchpad 或在 Linux 终端中输入 `anaconda-navigator` 来启动 Navigator。然后，通过选择 Home 选项卡顶部附近的 **Applications on** 下拉菜单中的环境名称来激活环境（图 6-1）。在此示例中，我们使用 `base` 环境。

![Image](img/06fig01.jpg)

*图 6-1：Anaconda Navigator 的 Home 选项卡，显示活动环境（base 或 root）和 JupyterLab 磁贴*

接下来，找到 JupyterLab 应用磁贴并点击 **Install** 按钮。你可能需要向下滚动 Home 选项卡才能找到该磁贴。如果找不到该磁贴，则使用下一节描述的 CLI 安装 JupyterLab。

**注意**

*如果你看到 Launch 按钮而不是 Install 按钮，说明 JupyterLab 现在已随 Anaconda 预装。*

Install 按钮将安装你的 Channels 列表中顶部频道提供的最新版本的 JupyterLab，该列表位于 Home 选项卡的顶部附近。如果你想安装特定版本，请点击 JupyterLab 磁贴右上角的"齿轮"图标（参见 图 6-1）以查看可用版本号的列表。

如果你需要绝对最新版本的 JupyterLab，请确保 `conda-forge` 频道位于你的频道列表顶部。defaults 频道中的包可能稍旧一些，但作为补偿，它们通过了最严格的兼容性测试。有关使用频道的更多信息，请参阅 第 2 章。

片刻之后，Install 按钮应该会变为 Launch 按钮。此按钮会在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。由于它在本地运行，你不需要活动的互联网连接；但是，你需要保持 Navigator 运行。

#### 使用 CLI 安装和启动 JupyterLab

要使用 conda 在新环境中安装 JupyterLab，首先打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 和 Linux 中）并激活 conda 环境。让我们为在 第 2 章 中创建的 `my_second_env` 执行此操作。如果你在 第 2 章 中跳过了此步骤，请通过以下方式创建环境：

```
conda create --name my_second_env
```

现在，激活环境：

```
conda activate my_second_env
```

接下来，使用 conda 安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本，例如 3.1.4，你可以使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

要从命令行启动 JupyterLab，请输入：

```
jupyter lab
```

这会在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。由于它在本地运行，你不需要活动的互联网连接。但是，你需要保持 Prompt 窗口或终端打开，因为它正在运行 Notebook 的本地服务器，让你可以与 Web 浏览器交互。

### 模块化方法

使用模块化方法，你将每个 conda 环境链接回 `base` 环境中的 JupyterLab 包。这种方法资源高效。它还让你可以轻松保持包更新，并从同一个 JupyterLab 实例中选择不同的环境。

你可以使用 Navigator 或 CLI 来采用模块化方法。为简单起见，让我们使用 CLI。打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中）并输入以下内容以创建一个名为 `my_lab_env` 的新环境：

```
conda create --name my_lab_env
```

在提示时输入 `y` 以接受安装。接下来，激活新环境：

```
conda activate my_lab_env
```

要将此环境与 `base` 环境中的 JupyterLab 安装链接起来，请输入以下内容：

```
conda install ipykernel
```

多亏了 `ipykernel`，我们不需要在环境中显式安装 Python。但是，如果你确实需要在项目中使用 `specific` 版本的 Python，你会希望在环境中显式安装它。

现在，停用 `my_lab_env`，这将返回到 `base`：

```
conda deactivate
```

如果 JupyterLab 已经安装在 `base` 中，你可以跳过下一步。否则，使用以下命令安装 JupyterLab：

```
conda install -c conda-forge jupyterlab
```

要安装特定版本，例如 3.1.4，你可以使用以下命令：

```
conda install -c conda-forge jupyterlab=3.1.4
```

接下来，将 `nb_conda_kernels` 包安装到 `base` 中。你只需要执行此操作一次，因此如果你已经完成了 第 5 章 的内容，它应该已经安装了（你可以在激活环境后运行 `conda list nb_conda_kernels` 来检查）：

```
conda install nb_conda_kernels
```


 
`nb_conda_kernels` 包使得某个环境中的 Jupyter 实例能够自动识别任何其他安装了 `ipykernel` 包的环境。正是 `base` 环境中的 `nb_conda_kernels` 与其他 conda 环境中的 `ipykernel` 的这种组合，让你能够使用单个 JupyterLab 安装。

要从活动的 `base` 环境启动 JupyterLab，请输入以下命令：

```
jupyter lab
```

这会在你的计算机上启动一个本地 Web 服务器，显示 JupyterLab 界面。由于它在本地运行，你不需要活动的互联网连接。不过，你需要保持 Prompt 窗口或终端处于打开状态，因为它正在运行一个本地服务器，让你可以与 Web 浏览器进行交互。

## 构建 3D 天文模拟

是时候开始使用 JupyterLab 了！在这个示例中，我们将使用 JupyterLab 来构建一个天文奇观的 3D 模拟：`球状星团`。球状星团是球形的恒星集合，围绕大多数螺旋星系（如我们的银河系）运行。它们是星系中最古老的特征之一，可以包含数百万颗紧密排列的恒星。

让我们重新开始，以避免混淆。如果你在之前的章节中启动了 JupyterLab，请转到它打开的浏览器页面，通过点击 **File** ▸ **Shut Down** 将其关闭。如果 Navigator 处于打开状态，通过选择 **File** ▸ **Quit** 将其关闭。

接下来，我们将使用模块化的方法，因此请确保按照上一节所述，在 `base` 环境中安装 JupyterLab 和 `nb_conda_kernels` 包。

### 使用专用项目文件夹

Anaconda 使用专用文件夹来跟踪已安装的包和 conda 环境（参见 第 2 章）。尽管 Anaconda 旨在与该结构顺畅协作并帮助你进行导航，但并非所有人都希望他们的项目文件分散在目录树中。正如我们在 第 4 章 中讨论的，将所有项目的文件和文件夹保存在单个主文件夹中有诸多好处。

让我们通过一个示例来说明，我们将 conda 环境和 Jupyter 笔记本存储在一个名为 `my_jlab_proj` 的文件夹中，这是 "my JupyterLab project" 的缩写。我将在 Windows 的用户目录（`C:\Users\hanna\`）中创建这个文件夹，并建议你在你的系统中使用类似的位置。

**注意**

`JupyterLab 文件浏览器的根目录（即层次结构中的最高目录）是你启动 JupyterLab 的目录。这通常是包含 anaconda3 文件夹的主目录。因此，你将无法在 JupyterLab 中访问此目录结构之上的文件或文件夹。`

虽然你可以使用 Anaconda Navigator 创建目录和环境，但命令行更加简洁，因此我们接下来将使用命令行。要创建项目目录，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下内容（使用你自己的目录路径，直到 `\my_jlab_proj`）：

```
mkdir C:\Users\hanna\my_jlab_proj
mkdir C:\Users\hanna\my_jlab_proj\notebooks
mkdir C:\Users\hanna\my_jlab_proj\data
```

这会创建一个 `my_jlab_proj` 目录，其中包含 notebooks 和 data 子目录。接下来，在项目目录下创建一个名为 `my_jlab_proj_env` 的 conda 环境，激活它，并安装一些库（在需要的地方替换你自己的路径）：

```
conda create --prefix C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install ipykernel matplotlib
```

如前所述，`ipykernel` 包让你能够使用安装在 `base` 环境中的单个 JupyterLab 应用程序。Matplotlib 包是 Python 的主要绘图库。它包含 NumPy（Numerical Python）包作为依赖项。我们在本书的后续章节中会更详细地探讨这些库。

此时，你的项目目录结构应该如 图 6-2 所示。当然，对于真实的项目，你可能会包含额外的文件夹，用于特定类型的数据、非笔记本脚本、杂项等。

![Image](img/06fig02.jpg)

`图 6-2：my_jlab_proj 的目录结构`

要启动 JupyterLab，首先返回 base 环境：

```
conda deactivate
```

然后，输入以下内容：

```
jupyter lab
```

### JupyterLab 界面

当你启动 JupyterLab 时，浏览器中应该会出现一个新标签页，左侧是文件管理器，主工作区是 Launcher 标签页（图 6-3）。如果由于某种原因你没有看到 Launcher 窗格，请在顶部的菜单栏中选择 **File** ▸ **New Launcher**。

图 6-3 中的默认视图只是一个起点。事实上，JupyterLab 的构建块非常灵活且可定制，因此不存在所谓的标准视图，尽管有一些常见的功能。

JupyterLab 会话位于一个 `工作区` 中，该工作区包含 JupyterLab 的 `状态`；也就是说，当前打开的文件、应用程序区域和标签页的布局等。工作区由一个 `主工作区` 或 `Launcher` 窗格组成，其中包含文档和活动标签页；一个 `菜单栏`；以及一个可折叠的 `左侧边栏`。左侧边栏包含文件浏览器以及用于打开标签页列表、正在运行的内核和终端、目录表和扩展管理器的图标。

![Image](img/06fig03.jpg)

`图 6-3：标注了主要组件的 JupyterLab 工作区`

在 Launcher 窗格中，你会看到 Notebooks 和 Consoles 部分。其中包含你各种 conda 环境中内核的磁贴（你的视图会与 图 6-3 不同，因为我在自己的环境中设置了一些环境）。你还会看到一个 Other 部分，从中你可以打开终端、文本文件、Markdown 文件、Python 文件或上下文帮助页面。

### 菜单栏

JupyterLab 顶部的菜单栏（图 6-3）提供顶级菜单，显示可用操作及其键盘快捷键。这些操作特定于主工作区中活动的标签页；不可用的操作将可见但呈灰色（半强度）。为了方便起见，某些操作也在左侧边栏中重复显示。以下是默认菜单：

**File** 与文件和文件夹相关的操作，包括关闭和注销

**Edit** 与编辑文档和使用笔记本单元格相关的操作

**View** 更改 JupyterLab 外观和打开命令面板的操作

**Run** 在笔记本和控制台中运行代码的操作

**Kernel** 管理内核的操作

**Tabs** 使用标签页的操作，以及打开标签页的列表

**Settings** 主题、语言、键映射、字体大小等的设置

**Help** JupyterLab 帮助的链接，以及经典 Jupyter Notebook 的启动器

JupyterLab 扩展也可以在菜单栏中创建新的顶级菜单。这些将特定于该扩展。

### 左侧边栏

左侧边栏提供对常用标签页的访问，例如文件浏览器、打开标签页和正在运行的终端及内核的列表、目录生成器和第三方扩展管理器，如 图 6-4 所示。

![Image](img/06fig04.jpg)

`图 6-4：文件浏览器处于活动状态的左侧边栏`

当你关闭笔记本、代码控制台或终端时，服务器上运行的底层内核或终端会继续运行。这使你可以执行长时间运行的操作，稍后再返回。"Running" 面板（图 6-5）让你可以重新打开链接到给定终端或内核的文档。你还可以关闭任何打开的内核或终端。

![Image](img/06fig05.jpg)

`图 6-5："Running Terminals and Kernels" 面板`


 
目录扩展功能现已内置到 JupyterLab 中，使您能够轻松查看和导航文档结构。当您打开笔记本、Markdown、LaTeX 或 Python 文件时，目录会自动在左侧边栏中生成。每个列出的部分都超链接到文档中的实际部分。您可以为标题编号、折叠部分并导航到文件中。

该工具使用 Markdown 单元格中的标题来生成目录。当您打开文件时，可以看到“切换自动编号”选项，它会遍历笔记本并根据标题指定的内容对章节和小节进行编号。这样，您可以移动大部分内容，而无需遍历文档并重新编号。

扩展管理器可帮助您管理已安装的任何第三方扩展。稍后我们会详细讨论扩展。

左侧边栏是可折叠的。只需点击活动面板的图标，或从菜单栏中选择 `View` ▸ `Show Left Sidebar` 即可将其关闭。

## 创建新笔记本

让我们在 `notebooks` 文件夹中创建一个新的 Jupyter 笔记本，用于存放我们的球状星团代码和输出。在文件管理器视图（也称为 `left sidebar`）中，导航到该文件夹并将其打开。然后，在 Launcher 窗格的 Notebook 部分中，找到并点击标记为 `Python[conda env:my_jlab_proj_env]` 的磁贴（如果磁贴标签被截断，将光标悬停在磁贴上以查看完整名称）。这将打开一个新的未命名笔记本，使用指定环境中的内核（图 6-6）。

![Image](img/06fig06.jpg)

*图 6-6：JupyterLab 工作区中的新未命名笔记本*

请注意，笔记本的标签顶部带有彩色边框（默认为蓝色）。工作区只允许一个当前活动，这可以让您知道哪个标签是活动的。

如果您阅读了 第 5 章，您可能会认出笔记本界面，尽管与经典 Notebook 相比有一些变化。单元格顶部的图标和菜单选项（`Untitled.ipynb` 标签下方的工具栏）更加精简和简化，它们与界面顶部功能更全面的菜单栏共享功能。花点时间将鼠标悬停在工具栏图标上，然后点击主菜单项，如 `File`、`Edit` 和 `Run`，以查看可用选项。这些应该对您来说很熟悉，来自 第 5 章。

## 命名笔记本

现在，让我们重命名笔记本。您可以通过几种方式之一来完成。您可以使用主菜单中的 `File` ▸ `Rename Notebook`。或者，您可以通过右键点击 `Untitled.ipynb` 标签或右键点击文件浏览器中的文件名并选择 `Rename` 来打开上下文菜单（图 6-7）。

![Image](img/06fig07.jpg)

*图 6-7：用于处理文件的文件浏览器上下文菜单*

**注意**

*JupyterLab 带有许多方便的上下文菜单。几乎任何可点击的内容，包括笔记本单元格下方的空白区域，都有可用的菜单。*

使用 图 6-7 中所示的上下文菜单将笔记本命名为 `globular.ipynb`。笔记本标签名称也应更改。

## 使用 Markdown 单元格

要制作描述性标题，请点击第一个单元格，并使用笔记本顶部的工具栏（图 6-8）将单元格类型从 `Code` 更改为 `Markdown`。

![Image](img/06fig08.jpg)

*图 6-8：笔记本工具栏*

现在，输入以下内容并按 `CTRL-ENTER` 运行单元格：

```
## Simulate a Globular Star Cluster with Matplotlib
```

有关更多 Markdown 信息，请参阅 第 102 页 上的"使用 Markdown 单元格添加文本"。

## 添加代码和绘图

您可以轻松地在单个单元格中运行模拟器代码，但为了叙述方便，让我们将其分散到多个单元格中。像这样创建模块化程序有其优势。例如，您可以将导入和数据加载隔离在第一个单元格中，这样当您更改后续单元格时就不需要重新运行它们。

首先使用笔记本工具栏中的 "`+`" 添加一个新单元格（图 6-8）。新单元格自动为代码单元格，因此您可以开始编码。第一步是导入构建模拟所需的库：

```
%matplotlib inline
import numpy as np
from matplotlib import pyplot as plt
plt.style.use('dark_background')
```

这段代码以一个魔法命令开头，该命令使 Matplotlib 进行 `inline` 绘图。这意味着它将绘制到笔记本 `within` 的输出单元格中。接下来的两行导入 NumPy 和 Matplotlib。最后一行选择 Matplotlib 的深色主题用于绘图，这样我们的白色星星将拥有黑色背景。按 `SHIFT-ENTER` 执行单元格，这将运行单元格并在下方添加一个新的代码单元格，或点击工具栏中的三角形"播放"图标（`▸`）（图 6-8）。

现在定义一个通用函数，该函数创建一个在球体体积内排列的 x、y、z 坐标列表。在新单元格中，输入以下内容：

```
def spherical_coords(num_pts, radius):
    """Return list of uniformly distributed points in a sphere."""
  position_list = []
    for _ in range(num_pts):
      coords = np.random.normal(0, 1, 3)     
        coords *= radius   
        position_list.append(list(coords))
    return position_list
```

该函数接受点数（`num_pts`）和球体半径（`radius`）作为参数。这决定了星团的大小和包含的恒星数量。然后创建一个空列表来保存坐标，并遍历点数，每次从均值为 0、标准差为 1 的正态分布中抽取三个随机值。这三个值将代表恒星的 x、y、z 坐标。将坐标乘以半径会拉伸或缩小星团的大小。在每次循环结束时，将坐标附加到列表中，并通过返回列表来结束函数。

按 `SHIFT-ENTER` 运行单元格，以在笔记本底部添加一个新单元格。

现在，创建一个球状星团并绘制它。在新单元格中，输入以下代码：

```
 rim_radius = 1
   num_rim_stars = 3000
   rim_stars = spherical_coords(num_rim_stars, rim_radius)
 core_stars = spherical_coords(int(num_rim_stars/4), rim_radius/2.5)

 fig, ax = plt.subplots(1, 1, subplot_kw={'projection':'3d'})
   ax.axis('off')
 ax.scatter(*zip(*core_stars), s=0.5, c='white')
   ax.scatter(*zip(*rim_stars), s=0.1, c='white')
 ax.set_xlim(-(rim_radius * 4), (rim_radius * 4))
   ax.set_ylim(-(rim_radius * 4), (rim_radius * 4))
   ax.set_zlim(-(rim_radius * 3), (rim_radius * 3))
   ax.set_aspect('auto')
```

"`rim`" 变量代表完整星团的半径和恒星数量。通过调用函数来生成坐标。然后，再次调用它以生成星团中心密集核心区域恒星的坐标。请注意，如何在将参数传递给函数时通过除以比例因子来更改输入参数，并确保恒星数量变量保持为整数。您可以调整这些比例因子来改变核心区域的外观。

是时候绘制恒星了。暂时不要担心 Matplotlib 的神秘语法；我们将在本书后面更详细地介绍这一点。基本上，绘图（称为 Axes，简称为 `ax`）位于 Figure（`fig`）对象中，这些对象充当容器。要创建单个 3D `ax` 对象，您调用 `plt.subplots()` 方法并将投影类型设置为 `3d`。然后，关闭绘图的 x、y 和 z 轴；我们希望我们的星团漂浮在黑暗的太空之中。


 
要绘制星点，需调用两次`scatter()`方法：一次用于边缘恒星，一次用于核心恒星➌。这样可以为两个区域指定不同的点大小。`scatter()`方法需要 x、y、z 坐标点，但当前数据是一个列表的列表，每个点的坐标都在各自的列表中：

```
[[-1.3416146295620397, 0.24853387721205472, -1.3228171973149565],
 [-0.23230429303889005, 0.04705622148151854, 0.7578767084376479]...]
```

要提取这些坐标，我们将使用 Python 内置的`zip()`函数，配合其*展开*（`*`）运算符来解包多个变量。最后设置坐标轴范围，使它们的纵横比相等，并且足够大以容纳整个星团➍。通过将范围与`rim_radius`变量关联，而不是指定绝对大小，当你更改半径值时，绘图会自动调整。

按`CTRL-ENTER`运行单元格并生成绘图，而不添加新单元格。完成的笔记本应如图 6-9 所示。

![Image](img/06fig09.jpg)

*图 6-9：完成的球状星团笔记本*

要保存工作，请在工具栏上点击软盘图标，或使用`CTRL-S`。

## 添加控制台

到目前为止，我们所做的一切都可以在经典的 Jupyter Notebook 应用程序中完成。现在让我们看看 JupyterLab 能带来什么，即处理连接到同一内核的多个选项卡的能力。

在处理代码时，尤其是处理从团队成员那里继承的代码时，你可能需要调查数据类型、列表内容、函数返回值等。通常，调查旁支问题会使笔记本变得杂乱。但 JupyterLab 允许你打开多个选项卡，*并且*将这些选项卡连接到正在运行的内核。这使你可以在笔记本之外但在工作区之内进行探索性工作。

要打开连接到当前内核的控制台，请在任意单元格中右键单击，然后在打开的上下文菜单中选择`New Console for Notebook`。控制台应出现在笔记本下方，如图 6-10 所示。

![Image](img/06fig10.jpg)

*图 6-10：连接到 globular.ipynb 笔记本的新控制台*

要查看`rim_stars`列表中坐标的格式，将光标放在控制台底部的空框中，输入以下内容，然后按`SHIFT-ENTER`运行：

```
print(rim_stars[:3])
```

这将显示列表的前三行：

```
[[0.9223767036280706, -1.0746823426729988, 0.30774451034833233],
[0.25440816717656933, 0.21302429871155004, 0.7991568645529153], 
[-0.922974317327836, 0.49065537767349343, 0.5170958730770349]]
```

你可以看到这是一个列表的列表，每个嵌套列表包含三个浮点值，分别代表 x、y 和 z 坐标。由于笔记本和控制台共享同一个内核，一旦你运行笔记本，任何导入、变量赋值、函数定义等都会驻留在内存中，并可供控制台访问。你甚至可以将单元格 [3] 的全部内容复制到控制台中，调整参数，并在那里绘制结果，而你的笔记本保持原样不动。

要保持控制台整洁，打开其上下文菜单并选择`Clear Console Cells`。

## 显示图像文件

如果你想将输出与球状星团的照片进行比较，以帮助你调整输入变量以获得逼真的模拟效果，该怎么办？你总是可以将图像添加到 Markdown 单元格中，但可能需要向下滚动才能看到它，而且你必须记住稍后删除它。为了避免这种麻烦，你可以在单独的 JupyterLab 窗口中显示图像。

首先，访问 Wikimedia Commons 网站（*[`commons.wikimedia.org/`](https://commons.wikimedia.org/)*），搜索"The Great Globular Cluster in Hercules – M13"。将图像保存或下载到你的`my_jlab_proj\data`文件夹。我使用的是 *[`upload.wikimedia.org/wikipedia/commons/thumb/6/6f/The_Great_Globular_Cluster_in_Hercules_-_M13.jpg/640px-The_Great_Globular_Cluster_in_Hercules_-_M13.jpg`](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/The_Great_Globular_Cluster_in_Hercules_-_M13.jpg/640px-The_Great_Globular_Cluster_in_Hercules_-_M13.jpg)* 提供的 640 像素分辨率图像。

回到 JupyterLab，在文件浏览器中导航到该图像，通过右键单击文件名并选择`Open`，或双击它来打开。接下来，将新的图像窗格和控制台都拖动并堆叠到屏幕右侧，以产生图 6-11 所示的布局。

![Image](img/06fig11.jpg)

*图 6-11：我们的最终工作区，包含文件浏览器（左）、笔记本（中）、控制台（右上）和 .jpg 图像（右下）*

像这样的工作区，包含文件浏览器、笔记本和控制台，对初学者来说是一个很好的设置。

## 探索模拟

你可以通过在外部窗口中打开模拟、更改背景颜色、添加网格线等方式来改变模拟的外观。要在 3D 中探索模拟，将单元格 [1] 中的第一行更改为：

```
%matplotlib qt
```

然后，从主菜单选择`Run` ▸ `Run All Cells`。这将打开一个外部 Qt 窗口，让你可以旋转星团，从各个角度查看它。如果窗口没有自动出现，请检查你的任务栏。

如果你想查看绘图的 3D 网格，最好使用负片效果。首先，使用`CTRL /`或`CMD /`快捷键找到并注释掉以下两行：

```
# plt.style.use('dark_background')
# ax.axis('off')
```

然后，将恒星颜色更改为黑色：

```
ax.scatter(*zip(*core_stars), s=0.5, c='black')
ax.scatter(*zip(*rim_stars), s=0.1, c='black')
```

将笔记本保存为`globular_black.ipynb`并运行所有单元格。你可能需要重启内核以清除深色背景绘图样式。如果需要，从菜单栏选择`Kernel` ▸ `Restart Kernel and Run All Cells`。你应该会得到如图 6-12 所示的绘图。

![Image](img/06fig12.jpg)

*图 6-12：带有网格线的"黑色"星团模拟*

**注意**

*你可以使用 jupyterlab-matplotlib 扩展在笔记本输出单元格中与绘图交互。我们将在本章稍后介绍 JupyterLab 扩展。*

## 打开多个笔记本

JupyterLab 的一个优势是它允许你同时处理多个 Notebook 项目。假设你想编辑在第 5 章中创建的`geyser.ipynb`文件。使用 JupyterLab，你可以在文件管理器中导航到该笔记本，然后双击它以打开新选项卡（图 6-13）。

![Image](img/06fig13.jpg)

*图 6-13：在同一浏览器窗口中打开的两个笔记本*

现在你在同一浏览器窗口中有两个笔记本打开，它们使用不同的内核，如每个笔记本右上角所示。

## 保存工作区

工作区中的文档，如 Jupyter 笔记本和文本文件，可以使用标准命令保存，如`CTRL-S`、`File` ▸ `Save Notebook`等。此外，你的工作区*布局*（即你打开的选项卡、它们的排列方式及其内容）可以保存为`.jupyterlab-workspace`文件。

如果你计划多次使用当前布局，或者计划拥有多个依赖于项目的布局，你会希望为每个工作区指定一个唯一的名称。要将此布局文件存储在你的项目文件夹中，请转到 JupyterLab 文件浏览器并确保你在`my_jlab_proj`文件夹中。接下来，使用"新建文件夹"图标（一个带有"+"的文件夹）创建一个名为`workspaces`的文件夹（图 6-14）。现在打开此文件夹。

![Image](img/06fig14.jpg)

*图 6-14：添加 workspaces 文件夹*


 
要保存 JupyterLab 的当前状态，请在菜单栏中选择 `File` ▸ `Save Current Workspace As`。会弹出一个窗口要求你输入名称，格式如下：

`my_jlab_proj/new-workspace.jupyterlab-workspace`

将 `new-workspace` 文本改为 `globular`，然后点击 `Save`：

`my_jlab_proj/globular.jupyterlab-workspace`

要恢复到已保存的工作区，只需打开 `.jupyterlab-workspace` 文件。

### 清空工作区

要清空工作区的内容，请使用 reset URL 参数。下面的示例展示了一般格式：

```
http(s)://<server:port>/<lab-location>/lab/workspaces/<workspace-name>?reset
```

例如，要重置我们的 globular 工作区，在浏览器的地址栏中使用 reset，如下所示：

```
http://localhost:8888/lab/workspaces/globular?reset
```

这会将你的工作区配置为类似于 图 6-3 所示的样子。如果你之前将布局保存在 `.jupyterlab-workspace` 文件中，仍然可以恢复之前的布局，如上一节所述。

有关更多关于准备工作区的信息，请访问 [`jupyterlab.readthedocs.io/en/stable/user/urls.html`](https://jupyterlab.readthedocs.io/en/stable/user/urls.html)。

### 关闭工作区

与 Jupyter Notebook 一样，仅仅关闭浏览器标签页并不会停止 JupyterLab。要完全关闭它，请在菜单栏中使用 `File` ▸ `Shut Down`。如果你登录的是另一台服务器而不是在本地工作，可以使用 `File` ▸ `Log Out` 注销。

**注意**

`请注意，某些服务提供商（如大学）可能对其服务器有特定的注销程序。不遵守这些协议可能会浪费分配的时间资源，并可能导致意外的使用费用。`

## 充分利用 JupyterLab 界面

希望前面的示例让你对 JupyterLab 界面有了初步了解。在接下来的章节中，我们将更仔细地了解它的一些众多组件和控件。其中许多都是不言自明的，因此我们将重点介绍最有用且不太直观的那些。

正如你在球状星团练习中看到的，工作区允许你将工具以自定义布局的方式组合在一起。它还为 Jupyter 笔记本带来了一些不错的功能，包括通过拖放单元格来重新排列笔记本、在笔记本之间拖动单元格以复制内容，以及创建同一笔记本的多个同步视图。

### 创建同步视图

让我们来看看同步视图的最后一个案例。想要同时查看长笔记本的顶部和底部，或者向下滚动查看交互式输出，这是很常见的需求。为了解决这个问题，JupyterLab 允许你多次打开同一个笔记本。

要了解这是如何工作的，在球状星团会话中，点击 `globular` 笔记本，然后选择 `File` ▸ `New View for Notebook`。接下来，调整布局使两个笔记本并排显示。然后，缩短你的浏览器窗口，使其无法看到整个笔记本及其输出，模拟一个长笔记本。在左侧的笔记本中，向上滚动查看代码。在右侧的笔记本中，向下滚动查看图表，如 图 6-15 所示。现在，在第一个笔记本中重新运行单元格。右侧的图表应该会更新。

![Image](img/06fig15.jpg)

*图 6-15：同一笔记本在不同标签页中的同步视图*

或者，你可以将输出单元格移动到一个新的窗格中。只需在包含球状星团模拟的输出单元格中打开上下文菜单，然后选择 `Create New View for Output`（图 6-16）。然后你可以将其拖动到工作区中的任何位置。

如果你使用滑块或其他小部件来交互式地更改参数并更新可视化效果，这些内容也会包含在新视图中。这让你可以在工作区内创建伪仪表板。

### 在笔记本之间复制单元格

要在笔记本之间拖动并复制单元格，请使用 `File` ▸ `New` ▸ `Notebook` 打开一个新笔记本。将新笔记本拖动到 `globular` 笔记本旁边。从 `globular` 笔记本中，点击单元格 `number`（如 `[1]:`）并将其拖动到新的未命名笔记本中。你应该会看到类似于 图 6-17 所示的结果。

![Image](img/06fig16.jpg)

*图 6-16：输出单元格在单独窗格中的球状星团笔记本*

![Image](img/06fig17.jpg)

*图 6-17：将左侧笔记本的第一个单元格拖动到右侧笔记本中的结果*

### 使用单文档模式保持专注

经典 Jupyter Notebook 的一个优点是，你可以专注于任务，而不会被应用程序"干扰"。JupyterLab 开发人员注意到了这一点，并添加了一个设置，让你可以专注于单个文档或活动，而无需关闭主工作区中的所有其他标签页。

要切换此设置，请点击标签页将其激活，然后从菜单栏中选择 `View` ▸ `Simple Interface`，或者使用 JupyterLab 窗口左下角的 `Simple` 切换开关。工作区应该只显示活动标签页。如果你为 `globular` 工作区反复切换此设置，你可能会发现一个缺点。当你返回常规视图时，你`可能`会丢失首选的标签页排列（比较 图 6-18 和 6-11）。

![Image](img/06fig18.jpg)

*图 6-18：为球状星团会话关闭简单界面模式后的工作区标签页排列*

如果你的视图确实发生了变化，你可以手动恢复原始布局，或者使用保存的 `.jupyterlab-workspace` 文件。因为这有点繁琐，所以你只应在计划长时间专注于单个文档或活动时才使用简单界面选项。

## 使用文本编辑器

JupyterLab 包含一个文本编辑器，你可以用它来编写 Python 脚本。我们在 `globular` 会话中没有涉及这个，所以这里用一个简单的例子来说明，使用勾股定理。这就是著名的 `a`² + `b`² = `c`² 公式，用于求直角三角形的斜边。

如果你已经关闭了 JupyterLab，请从 `base` 环境启动它。打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后输入以下内容：

```
jupyter lab
```

这应该打开 图 6-3 所示的默认布局。

如果你已经运行着 JupyterLab，请通过编辑 URL 使其以 `/lab` 结尾来返回默认工作区。例如：

`http://localhost :8888/lab`

如果由于工作区看起来不像 图 6-3 所示的那样，请通过添加 `?reset` URL 参数来重置它，如下所示：

`http://localhost:8888/lab?reset`

现在，从启动器窗格中，新建一个文本文件或 Python 文件。应该会为未命名文件打开一个新标签页。点击文件并输入以下内容：

```python
def pythagoras(a, b):
    return (a**2 + b**2)**0.5

for i in range(9):
     a = i
     b = i + 1
     print(f″a = {a}, b = {b}, c = {pythagoras(a, b)}″)
```

从菜单栏中，选择 `File` ▸ `Save As`（如果你选择了 Python 文件选项，则为 `File` ▸ `Save Python File As`），并将文件命名为 `pythagoras.py`。当你点击 `Save` 时，该文件应该会出现在你的文件浏览器中。如果你返回并再次点击 File 菜单，你会注意到保存选项现在变成了 `Save Python File` 和 `Save Python File As`，即使你最初是从文本文件开始的。JupyterLab 现在将其识别为 Python 文件。

你需要在运行脚本之前保存它们。你可以通过查看标签页来判断文件是否已保存。未保存的文件在文件名旁边会有一个黑点，而已保存的文件则会有一个 X（图 6-19）。

![Image](img/06fig19.jpg)

*图 6-19：标签页中带 • 的未保存文本文件与带 X 的已保存文本文件*


 
尽管 JupyterLab 的文本编辑器不如 Spyder 中的编辑器功能强大（第 4 章），但它比 Notepad 等简单编辑器更为高级。如果你点击菜单栏上的 `Settings`，会看到多个用于调整其外观和行为的子菜单，如图 6-20 所示。

![Image](img/06fig20.jpg)

*图 6-20：Settings 菜单*

其中有一个 Key Map，可让你使用与 Sublime Text、vim 和 emacs 编辑器相同的按键。还有多种 Editor Theme 可供选择，可以更改字体大小、设置制表符缩进级别以及自动闭合括号。在 Advanced Settings Editor 下，你可以更改编辑器的配置文件。键盘快捷键也可用，具体取决于你选择的键位映射。你可以在线搜索每种映射的键位绑定列表。

默认情况下，编辑器使用 `Plain Text` 语法高亮样式，但你可以通过从菜单栏选择 `View` ▸ `Text Editor Syntax Highlighting`（或 `Text Editor Theme`）从详尽的列表中进行选择。接下来，我将使用默认的 Jupyter 主题、键位映射和语法高亮。有关高亮的更多信息，请参阅第 3 章。

回到我们的脚本。你有多种选项来运行你在编辑器中编写的代码。在以下各节中，我们将查看涉及终端和笔记本的选项。

## 在终端中运行脚本

要在终端模拟器中运行已保存的 `pythagoras.py` 文件，请在菜单栏上选择 `File` ▸ `New` ▸ `Terminal`。接下来，在终端窗格中单击并输入以下内容：

```
python pythagoras.py
```

按 `ENTER`，脚本应该会运行（图 6-21）。

![Image](img/06fig21.jpg)

*图 6-21：在终端窗格中运行 Python 文件*

根据你的机器，你可能需要使用 `python3` 代替 `python`：

```
python3 pythagoras.py
```

如果你编辑了 Python 文件并想在终端中重新运行它，请记住你可以使用箭头键选择之前的命令，从而节省按键次数。

## 在笔记本中运行脚本

要在笔记本中运行已保存的 `pythagoras.py` 文件，请在菜单栏上选择 `File` ▸ `New` ▸ `Notebook`。如果提示选择内核，请接受 `Python3` 或从下拉菜单中选择 `my_jlab_proj_env` 中的那个。接下来，在笔记本单元格中单击并输入以下内容：

```
%run pythagoras.py
```

按 `CTRL-ENTER`，你应该会在笔记本中看到输出（图 6-22）。

![Image](img/06fig22.jpg)

*图 6-22：在笔记本中运行 Python 文件*

请注意，你不需要保存或重命名笔记本即可使用它来运行脚本。

## 同时编写和记录代码

JupyterLab 允许你在单个工作区中记录代码、检查文档中的代码是否运行正常，并预览结果。让我们来看一个示例。

在文件浏览器中，导航到你的用户目录。使用菜单栏上的 `File` ▸ `New` ▸ `Text File` 打开一个新的文本编辑器。将其重命名为 `doc.md`（`.md` 文件是使用 Markdown 语言的纯文本格式文件，类似于笔记本的 Markdown 单元格），然后输入以下内容：

```
## Example of Previewing Code Documentation in JupyterLab.
```

现在，在编辑器窗格中，打开上下文菜单，然后选择 `Show Markdown Preview`。

回到编辑器，输入以下内容：

```
### Let's run some code in a console.

import matplotlib.pyplot as plt

plt.plot([0, 1, 2, 3], [0, 1, 2, 3])
plt.savefig('doc_test.png')
```

在编辑器窗格中，打开上下文菜单，然后选择 `Create Console for Editor`。如果提示选择内核，请选择一个安装了 Matplotlib 的内核，例如 `Python [conda env:my_jlab_proj_env]`。现在，将前面的代码（从 import 语句开始）复制到控制台中，然后使用 `SHIFT-ENTER` 运行它。

接下来，在编辑器中输入以下代码，以便在 Markdown 预览中显示图表：

```
![](img/doc_test.png)
```

你的布局应该类似于图 6-23。

你也可以使用 `Create Console for Editor` 选项在文本编辑器中运行代码。打开控制台后，在编辑器中高亮显示代码，然后从菜单中选择 `Run` ▸ `Run Code`。

JupyterLab 的多功能布局和可共享内核支持高效的工作流程，从而提高生产力。如果你在编写代码时不断切换标签页和滚动窗格，那么你可能没有充分利用 JupyterLab 的功能。

![Image](img/06fig23.jpg)

*图 6-23：使用编辑器、控制台和 Markdown 窗格预览代码*

## 使用 JupyterLab 扩展

JupyterLab 扩展是即插即用的附加组件，用于"扩展" JupyterLab 的功能。每个扩展可能包含一个或多个插件（可扩展性的基本单元）。任何人都可以创建扩展，包括你自己。引用文档中的话，"[JupyterLab 的整个本身]就是一系列扩展的集合，这些扩展并不比任何自定义扩展更强大或更特权。"

表 6-1 列出了少量流行的 JupyterLab 扩展。一些以前流行的扩展，如目录扩展和调试器扩展，现已内置到 JupyterLab 中。还有用于处理绘图和仪表板库的扩展，如 Plotly、Bokeh 和 Dash。我们将在第 16 章中介绍这些库。

JupyterLab 扩展包含在浏览器中运行的 JavaScript。扩展有两种类型：`source` 和 `prebuilt`。激活 source 扩展需要安装 Node.js 并重新构建 JupyterLab。Prebuilt 扩展（如以 Python 包形式发布的扩展）不需要重新构建 JupyterLab。扩展还可以包含扩展正常运行所必需的服务器端组件。

**表 6-1：** 有用的 JupyterLab 扩展

| **扩展** | **描述** | **网站** |
| --- | --- | --- |
| nbdime | 用于 diff 和合并 Jupyter 笔记本的工具 | *[`nbdime.readthedocs.io/en/latest/`](https://nbdime.readthedocs.io/en/latest/)* |
| jupyterlab-git | 使用 Git 进行版本控制 | *[`github.com/jupyterlab/jupyterlab-git/`](https://github.com/jupyterlab/jupyterlab-git/)* |
| JupyterLab GitHub |  Repositories 访问笔记本 | *[`www.npmjs.com/package/@jupyterlab/github/`](https://www.npmjs.com/package/@jupyterlab/github/)* |
| Jupyter-ML Workspace | 面向机器学习的 IDE | *[`github.com/ml-tooling/ml-workspace/`](https://github.com/ml-tooling/ml-workspace/)* |
| JupyterLab System Monitor | 监控内存和 CPU 使用情况 | *[`github.com/jtpio/jupyterlab-system-monitor/`](https://github.com/jtpio/jupyterlab-system-monitor/)* |
| jupyterlab_html | 查看渲染后的 HTML 文件 | *[`github.com/mflevine/jupyterlab_html`](https://github.com/mflevine/jupyterlab_html)* |
| jupyterlab matplotlib | 交互式内联 Matplotlib | *[`github.com/matplotlib/ipympl/`](https://github.com/matplotlib/ipympl/)* |
| JupyterLab LaTeX | 实时编辑 LaTeX 文档 | *[`github.com/jupyterlab/jupyterlab-latex/`](https://github.com/jupyterlab/jupyterlab-latex/)* |
| JupyterLab Code Formatter | 使用 Black 或 Autopep8 等格式化工具强制执行样式规范 | *[`github.com/ryantam626/jupyterlab_code_formatter/`](https://github.com/ryantam626/jupyterlab_code_formatter/)* |
| jupyterlab-spellchecker | Markdown 单元格和文本文件的拼写检查器 | *[`github.com/ocordes/jupyterlab_spellchecker/`](https://github.com/ocordes/jupyterlab_spellchecker/)* |
| jupyterlab-google-drive | 通过 Google Drive 进行云存储 | *[`github.com/jupyterlab/jupyterlab-google-drive`](https://github.com/jupyterlab/jupyterlab-google-drive)* |

**注意**


 
 *我们在第五章中介绍的经典 Jupyter Notebook 扩展与 JupyterLab 不兼容。尽管许多有用的扩展已经移植到了 JupyterLab，但其他扩展仍在更新中。如果你想要的扩展还不可用，请耐心等待，并定期检查扩展管理器以获取更新。该扩展的网站也可能包含有关更新的新闻。*

## 使用扩展管理器安装和管理扩展

你可以使用左侧边栏上的扩展管理器（参见图 6-3）来安装和管理以单个 JavaScript 包形式发布在 `npm`（*node package manager*，*[`www.npmjs.com/`](https://www.npmjs.com/)*）上的扩展。扩展管理器默认是关闭的，但你可以通过点击 `Enable` 按钮来开启它（图 6-24）。

![Image](img/06fig24.jpg)

*图 6-24：从左侧边栏开启扩展管理器*

安装扩展允许它们在服务器、内核和浏览器上执行任意代码。由于第三方扩展未经审核，可能会引入安全风险或包含恶意代码，因此系统会要求你明确启用此操作。

扩展管理器面板有三个部分：搜索栏、已安装扩展列表，以及用于 NPM 注册表中所有 JupyterLab 扩展的"发现"部分。结果按照注册表的排序顺序列出（参见 *[`docs.npmjs.com/searching-for-and-choosing-packages-to-download#package-search-rank-criteria/`](https://docs.npmjs.com/searching-for-and-choosing-packages-to-download#package-search-rank-criteria/)*）。此顺序的一个例外是由 Jupyter 组织发布的扩展。这些扩展名称旁边有一个小的 Jupyter 图标，并且始终会出现在搜索结果列表的顶部（图 6-25）。

![Image](img/06fig25.jpg)

*图 6-25：由 Jupyter 组织发布的扩展有明确标记，并出现在搜索结果的顶部。*

要查找可用的扩展，你可以向下滚动列表或使用扩展管理器的搜索框。要了解有关某个扩展的更多信息，请点击其名称。这会在新的浏览器窗口中打开该扩展的网站（通常在 GitHub 上）。

你可以使用管理器的 `Install` 按钮来安装扩展。对于源扩展，你需要 Node.js。要在你的 *base* 环境 *from the defaults channel* 中安装它，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）并输入以下内容：

```
conda install nodejs
```

要从 *conda-forge* 通道安装，请输入：

```
conda install -c conda-forge nodejs
```

你现在可以开始安装扩展了。

由于大多数扩展都是 *source* 扩展，当你点击管理器的 `Install` 按钮时，搜索栏下方应该会出现一个下拉菜单，指示该扩展已下载，但需要重新构建才能完成安装。你应该点击 `Rebuild`，但如果你出于某种原因忽略了这个提示，下次刷新浏览器、更改工作区 Writerspaces 或启动 JupyterLab 时，系统会显示一个 `Build` 按钮。点击该按钮后，系统会询问你是"不保存就重新加载"还是"保存并重新加载"。

如果你想同时管理其他扩展，可以忽略重新构建的通知，直到完成所有想要的更改。之后，点击 `Rebuild` 按钮以在后台开始重新构建。完成后，会弹出一个对话框，指示需要重新加载页面才能将最新构建加载到浏览器中。此时，该扩展将出现在管理器的已安装部分，你可以在其中选择卸载或禁用它（图 6-26）。禁用扩展将阻止其被激活，但无需重新构建应用程序。

**注意**

*避免安装你不信任的扩展，并注意任何试图伪装成可信扩展的扩展。通过 Jupyter 组织发布的扩展名称右侧会有一个小的 Jupyter 图标。*

在安装过程中，JupyterLab 会检查包元数据中是否有任何配套包，例如 Notebook 服务器扩展或内核包。如果 JupyterLab 找到配套包的说明，它会显示一个信息对话框来通知你这些配套包。是否考虑这些配套包由你决定。

要了解更多关于扩展管理器的信息，请访问文档 *[`jupyterlab.readthedocs.io/en/stable/user/extensions.html`](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html)*。

![Image](img/06fig26.jpg)

*图 6-26：用户安装的扩展可以在扩展管理器中卸载或禁用*

## 使用 CLI 安装和管理扩展

除了扩展管理器之外，还有其他安装扩展的方法。安装源扩展仍然需要安装 Node.js 并重新构建 JupyterLab，而且你需要注意相同的安全问题（详情请参见上一节）。

在管理器中点击扩展名称会带你进入该扩展的网站。在这里，你可能会找到使用 CLI 安装的说明。例如，要安装 `jupyterlab-git` 扩展（它可以让你使用 Git 进行版本控制），请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux）并输入以下内容：

```
conda install -c conda-forge jupyterlab-git
```

要卸载该扩展，请使用：

```
conda remove jupyterlab-git
```

此外，在 CLI 中，你可以使用 `jupyter labextension` 命令从 NPM 安装或卸载源扩展、列出所有已安装的扩展，或禁用某个扩展。

要安装扩展，请使用以下格式，其中 `<extension-name>` 代表扩展的名称：

```
jupyter labextension install <extension-name>
```

要安装多个扩展，请输入：

```
jupyter labextension install <extension-name> <another-extension-name>
```

要安装特定版本的扩展，请使用以下命令：

```
jupyter labextension install <extension-name>@1.2.3
```

要卸载扩展，请使用：

```
jupyter labextension uninstall <extension-name> <another-extension-name>
```

如果你要在多个阶段安装/卸载多个扩展，你可能希望在安装/卸载步骤中包含 `--no-build` 标志来推迟重新构建 JupyterLab。当你准备好重新构建时，可以运行以下命令：

```
jupyter lab build
```

你可以使用以下命令列出扩展：

```
jupyter labextension list
```

**注意**

*`jupyter labextension` 命令使用扩展的 JavaScript 包名称，这可能与用于分发扩展的 conda 包名称不同。*

要在不重新构建 JupyterLab 的情况下禁用扩展，请使用：

```
jupyter labextension disable <extension-name>
```

禁用扩展会保留加载的代码，但阻止插件运行。

你可以使用以下命令启用已禁用的扩展：

```
jupyter labextension enable <extension-name>
```

已安装的扩展默认是启用的，除非有配置明确禁用了它们。

要获取 `jupyter labextension` 命令的帮助，请输入：

```
jupyter labextension --help
```

要了解更多关于此命令的信息，请访问文档 *[`jupyterlab.readthedocs.io/en/stable/user/extensions.html`](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html)*。

## 为 JupyterLab 安装 ipywidgets

在第五章中，我们使用 `ipywidgets` 扩展在经典 Jupyter Notebook 中使用小部件。大多数情况下，安装 `ipywidgets` 会自动配置 JupyterLab 以使用小部件，因为它依赖于 `jupyterlab_widgets` 包，该包配置 JupyterLab 以显示和使用小部件。


 
如果你采用模块化方法，即 JupyterLab 和 IPython 内核安装在不同的环境中，那么安装 `ipywidgets` 需要两个步骤：

1. 在包含 JupyterLab 的环境中安装 `jupyterlab_widgets` 包。

2. 在每个将使用 `ipywidgets` 的内核环境中安装 `ipywidgets`。

例如，JupyterLab 安装在你的 `base` 环境中，而内核安装在之前创建的 `my_jlab_proj_env` 环境中，使用以下命令，并将路径替换为你自己的 `my_jlab_proj_env` 文件夹路径：

```
conda activate base
conda install -c conda-forge jupyterlab_widgets
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install -c conda-forge ipywidgets
```

### 创建自定义扩展

JupyterLab 扩展是一个包含一个或多个 JupyterLab 插件的包。你可以编写自己的插件，并将它们打包成 JupyterLab 扩展。具体细节超出了本书的范围，但你可以在 [Extension Developer Guide](https://jupyterlab.readthedocs.io/en/stable/extension/extension_dev.html) 中找到所需信息。

## 共享

当我们在 JupyterLab 中谈论共享时，主要指的是共享笔记本。由于我们在 第 122 页 的"Sharing Notebooks"一节中已经介绍过这个主题，这里不再重复。作为补充，你可以在 [`jupyterlab.readthedocs.io/en/stable/user/jupyterhub.html`](https://jupyterlab.readthedocs.io/en/stable/user/jupyterhub.html) 找到更多关于在 JupyterHub 上使用 JupyterLab 的信息。关于使用 JupyterLab 进行实时协作，请参阅 [`jupyterlab.readthedocs.io/en/stable/user/rtc.html`](https://jupyterlab.readthedocs.io/en/stable/user/rtc.html)。

## 小结

JupyterLab 在 Jupyter Notebook 的基础上更进一步，提供了一个类似 IDE 的环境，用于开发代码、探索数据集和进行实验。凭借其可扩展的环境，JupyterLab 让我们离真正的*文学编程*更近了一步，在这种编程范式中，逻辑阐述与普通人类语言融为一体。

尽管 JupyterLab 已经投入使用，但它仍在开发中，你需要查阅官方文档以了解最新的新增功能、变更和弃用内容。除了核心程序的开发，第三方扩展的开发也将继续。*nbdev* ([`nbdev.fast.ai/`](https://nbdev.fast.ai/)) 和调试器 ([`jupyterlab.readthedocs.io/en/stable/user/debugger.html`](https://jupyterlab.readthedocs.io/en/stable/user/debugger.html)) 等新工具正在将 JupyterLab 转变为一个功能完备的 IDE。

2021 年末的一项发展是跨平台独立 *JupyterLab App* ([`github.com/jupyterlab/jupyterlab-desktop/`](https://github.com/jupyterlab/jupyterlab-desktop/)) 的发布。借助该应用，JupyterLab 不再"生活"在网页浏览器中，而是作为一个独立的桌面应用程序存在。为了方便起见，它捆绑了一个 Python 环境，其中包含多个流行的库，可直接用于科学计算和数据科学工作流。这些库包括 `pandas`、`NumPy`、`Matplotlib`、`SciPy` 等。然而，目前的一个缺点是，该应用仅提供 `pip` 安装，而非 `conda` 安装。这意味着与网页版相比，安装某些库并不那么方便。

本书的 第一部分 到此结束。在 第 4 章 的末尾，建议 Python 新手学习 第二部分，这是一个 Python 入门教程。如果你已经完成了这部分——或者不需要——请继续阅读 第三部分，该部分概述了 Anaconda 提供的重要科学计算和可视化包，包括如何选择最适合你需求的包的建议。

# 第二部分

## Python 入门教程

如果你以前从未使用过 Python 编程语言，本教程将帮助你快速上手。你将学习该语言的基础知识，以及解决实际问题时有用的提示和技巧。如果你已经了解一些 Python，可以将本教程作为参考资料，在需要时唤起记忆。

当你在学校学习一门人类语言时，你从字母表和词性开始，如名词、动词和副词。接下来，你可能会学习如何使用这些构建块来图解句子，将它们串联起来形成连贯的思想。

学习编程语言的方式大致相同。正如人类语言使用语法规则将词性组合成可理解的表达，Python 使用语法规则将对象组合成可执行的程序。但这不是一个线性的过程。就像学说话的幼儿一样，很多事情同时发生。

从一开始，你就会获得大量"嵌套"的知识。不理解对象就无法理解变量是什么，不理解值就无法 Objects 无法理解，不理解数据类型就无法理解值。因此，如果你浏览初学者编程书籍的目录，不会看到呈现信息的一致方法。

在接下来的章节中，我将尝试按逻辑顺序逐步介绍这门语言，使每一步都建立在前一步的基础上。然而，有时我们需要在定义函数之前就运行函数，或者在充分展开某个概念之前就触及它。这没关系。人类通过实践学习，我们擅长利用上下文和内插来填补知识空白。

当然，这个简短的介绍无法详细涵盖 Python 的所有特性，但它应该能为你独立编程打下良好的基础。如果你想要更详尽的 Python 入门，我建议阅读 Eric Matthes 的 *Python Crash Course, 2nd edition: A Hands-On, Project-Based Introduction to Programming*（No Starch Press，2019）。或者，如果你想要更技术性和硬核的介绍，可以尝试 Mark Lutz 的 *Learning Python,* 5th edition（O'Reilly Media，2013）。要扩展初学者书籍之外的知识，我建议 Al Sweigart 的 *Beyond the Basic Stuff with Python: Best Practices for Writing Clean Code*（No Starch Press，2021）。

要查找在线教程、训练营、视频等，请访问 [`wiki.python.org/moin/BeginnersGuide/Programmers/`](https://wiki.python.org/moin/BeginnersGuide/Programmers/)。这个 Wiki 页面包含面向非程序员的部分（[`wiki.python.org/moin/BeginnersGuide/NonProgrammers/`](https://wiki.python.org/moin/BeginnersGuide/NonProgrammers/)），也面向具有各种编程经验的人，将帮助你找到更多资源。我还发现 *Real Python* 网站（[`realpython.com/`](https://realpython.com/)）是 Python 教程和信息的绝佳来源。它包含免费和付费内容。

而要成为真正的 Python 爱好者，你会想要了解 *Zen of Python*（[`www.python.org/dev/peps/pep-0020/`](https://www.python.org/dev/peps/pep-0020/)），这是一组影响 Python 语言设计的 19 条指导原则。根据这些原则，"做一件事应该只有一种——最好只有一种——显而易见的方式"。本着提供一种显而易见的"正确方式"并围绕这些实践建立共识的精神，Python 社区发布了称为 *Python Enhancement Proposals*（*PEPs*）的编码规范。


 
最重要的 PEP 是 `PEP 8`（[`www.python.org/dev/peps/pep-0008/`](https://www.python.org/dev/peps/pep-0008/)），这是一套 Python 代码风格标准。它包括命名约定；关于空行、制表符和空格使用的规则；最大行长度；注释格式等等。其目标是提高代码的可读性，并使其在各种 Python 程序中保持一致。另一个有用的风格指南是 `PEP 257`（[`www.python.org/dev/peps/pep-0257/`](https://www.python.org/dev/peps/pep-0257/)），它涵盖了代码文档。我们将在后续章节中介绍这两个指南。

最后，如果书籍和在线搜索无法满足你的需求，下一步就是向他人求助。如果没有同事或同学可以帮忙，你可以在网上寻求帮助，可以是付费的，也可以是 Stack Overflow（[`stackoverflow.com/`](https://stackoverflow.com/)）等免费论坛。但要注意：这些网站的成员不会容忍愚蠢的问题。在发帖之前，务必阅读他们的"如何提出好问题？"页面。你可以在 [`stackoverflow.com/help/how-to-ask/`](http://stackoverflow.com/help/how-to-ask/) 找到 Stack Overflow 的建议和指导。

# 7 整数、浮点数和字符串

在本章中，你将了解表达式和语句之间的区别，学习如何为变量赋值，并熟悉 Python 中最常见的数据类型：整数、浮点数和字符串。在此过程中，你可能会惊讶于仅使用简单的数学运算就能完成如此多的编程工作。

在学习本章及后续章节时，我建议你运行代码示例，而不仅仅是阅读它们。输入命令将帮助你记住它们，并减少你对编码可能存在的任何顾虑。在本入门教程中，我将使用 Spyder 中的控制台和文本编辑器来演示示例。我建议你也这样做，以便能够跟上。如果你需要复习这些工具，请参阅第 3 章了解 Jupyter Qt 控制台，第 4 章了解 Spyder IDE。

## 数学表达式

在计算机科学中，*表达式*是计算为单个值的指令。最常见的表达式是数学表达式，例如 `1 + 2`，其计算结果为 `3`。使用 Python，你可以将方程式融入程序中（甚至可以将交互式控制台用作计算器）。为此，你需要熟悉数学运算符。

### 数学运算符

用于表示动作或过程的符号称为*运算符*。它们执行某种功能或以某种方式操作值。常见的运算符是加号（`+`）和减号（`-`），分别用于加法和减法。表 7-1 列出了 Python 中一些可用的数学运算符。其中大多数你应该都很熟悉，有几个例外我们将在下面详细说明。

**表 7-1：** 数学运算符

| **运算符** | **说明** | **示例** | **结果** |
| --- | --- | --- | --- |
| `+` | 加法 | `5 + 3` | `8` |
| `-` | 减法 | `5 - 3` | `2` |
| `*` | 乘法 | `5 * 3` | `15` |
| `/` | 除法 | `5/3` | `1.6666666666666667` |
| `//` | 除法（向下取整或整数） | `5 // 3` | `1` |
| `%` | 取模（余数） | `5 % 3` | `2` |
| `**` | 幂运算 | `5**3` | `125` |

除法运算符（`/`）表示真除法，而*向下取整*除法（`//`）返回一个整数，忽略任何小数部分。请注意，向下取整除法不会向上取整。如果结果是 `1.99999`，你仍然会得到 `1` 作为答案。

如果你只想要除法运算的分数部分，即*余数*，请使用*取模*运算符（`%`）。余数看起来可能是一个奇怪的东西，但它可能很有用。例如，你可以用它来识别偶数和奇数。在控制台中输入以下代码：

```
In [1]: 4 % 2
Out[1]: 0
```

**注意**

*执行代码的命令取决于你使用的工具。对于 Jupyter Qt 控制台，这是按键盘上的 ENTER（如果你在缩进代码中，则是 SHIFT-ENTER）。*

在前面的示例中，使用取模运算符将 `4` 除以 `2` 返回了 `0`，这意味着运算没有余数，因此 `4` 是偶数。取模的其他用途包括指示程序每隔 *n* 次执行某事，以及将秒转换为小时、分钟和秒。

幂运算，即*指数*运算符，也有一个非直观的功能。你不仅可以将数字提升到某个幂，还可以通过在 `**` 运算符后使用小数值来计算根。例如，要计算 `9` 的平方根，请输入以下内容：

```
In [2]: 9**0.5
Out[2]: 3.0
```

要计算 `27` 的立方根，请输入：

```
In [3]: 27**(1/3)
Out[3]: 3.0
```

### 赋值运算符

将 Python 用作手持计算器有点像用空袭来对付蚂蚁。要使程序真正有用，你需要以可重用的方式存储表达式的输出。这就是赋值语句、赋值运算符和变量发挥作用的地方。

表达式计算为单个值，而*语句执行*某种操作。例如，*赋值*语句创建一个新的*变量*。变量只是内存中存储数据的*引用*。在赋值语句中，等号（`=`）是一个赋值*运算符*，它将值或表达式赋给变量（图 7-1）。一个简单的例子是 `my_name = 'Lee'`。

在赋值语句中，等号左边的项目是变量的名称。它充当访问内存中信息的标签。右边的项目是变量的值。这些值不一定是数字。文本数据、项目列表，甚至图像和音乐都可以存储为变量。

现在你已经了解了赋值语句，让我们用它们使我们的数学表达式更加持久和有意义，将结果赋给变量。由于这是一个非常常见的编程任务，Python 通过提供特殊的*增强*赋值运算符来帮助你，我们将在下面讨论。

### 增强赋值运算符

为了方便起见，你可以组合数学运算符形成*增强赋值运算符*，让你同时执行两个操作。以下是一个*没有*增强运算符的例子：

```
In [4]: x = 5

In [5]: x = x + 5

In [6]: x
Out[6]: 10
```

注意，你可以将一个变量加到它自身，在控制台中输入变量名称将显示其值。在文本编辑器中，你需要使用 `print(x)` 来将值显示到屏幕上。

使用增强赋值运算符（`+=`），你可以将 `5` 加到 `x` 上，而无需重复 `x`：

```
In [7]: x += 5

In [8]: x
Out[8]: 15
```

要创建增强赋值运算符，只需在等号（`=`）前添加数学运算符（表 7-1）。例如，要将 `x` 乘以 `2`，你可以输入以下内容：

```
In [9]: x *= 2

In [10]: x
Out[10]: 30
```

注意，由于你将每个表达式的结果赋给变量 `x`，每个表达式都可以在前一个的基础上构建。

### 优先级

Python 中的数学表达式使用熟悉的优先级规则（表 7-2）。括号内的表达式总是最先执行，同一优先级级别的运算从左到右计算。

**表 7-2：** 数学优先级

| **级别** | **运算符** | **说明** |
| --- | --- | --- |
| 1（最高） | `()` | 括号 |
| 2 | `**` | 幂运算 |
| 3 | `-n`, `+n` | 负数和正数参数 |
| 4 | `*`, `/`, `//`, `%` | 乘法、除法、向下取整除法、取模 |
| 5 | `+`, `-` | 加法和减法 |


 
下面是一个优先级实际应用的例子。请在心里跟着计算，看看你的答案是否与 Python 一致：

```
In [11]: 10**2 + (6 - 2) / 2 * 3
Out[11]: 106.0
```

优先级会影响你在表达式中使用`whitespace`（空白字符）的方式。例如，下面的表达式可以正常执行，但你可能会觉得它不如之前的版本易读：

```
In [12]: 10 ** 2 + (6-2)/2*3
Out[12]: 106.0
```

你可以在 PEP8（[`pep8.org/`](https://pep8.org/)）中找到提高表达式可读性的指导原则。虽然有一些既定规则——比如不要使用超过一个空格，数学运算符两侧的空格数量要一致，赋值运算符（`=`）和增强赋值运算符（如`+=`）两侧要留一个空格——但大多数情况下你可以自由判断。如果你视力不佳，可能会倾向于使用比推荐更多的空格。

## `The math Module`（math 模块）

Python 标准库包含一个`math`模块，它提供了对底层 C 库函数的访问。`Functions`（函数）就像是执行某些任务的小型程序。它们将这些程序的细节隐藏起来，让你能够编写更简洁的代码。

要使用函数，输入函数名后跟括号。你在括号中输入的值或变量将作为函数的输入。我们将在第 11 章中更详细地介绍函数，包括如何编写你自己的自定义版本。

相关的函数通常被组织到`modules`（模块）中。`math`模块让你能够高效地执行常见且有用的数学计算，包括阶乘、二次方程、三角函数、指数函数和双曲函数。它还包括`π`和`e`等常量。可用函数的部分列表见表 7-3。

要使用`math`模块，你首先必须使用 import 语句`import`（导入）它。可以把这想象成从图书馆借书。由于可用的模块有数千个之多，你不会希望它们全部默认加载。这就好比把图书馆书架上的所有书一下子都搬到你的桌上。相反，你只取需要的书。导入模块遵循这一原则，以节省计算机的内存。

**表 7-3：** Python math 模块的部分函数

| **Function**（函数） | **Description**（描述） |
| --- | --- |
| `ceil(x)` | 返回大于或等于 x 的最小整数 |
| `fabs(x)` | 返回 x 的绝对值，以浮点数表示 |
| `factorial(x)` | 返回 x 的阶乘 |
| `floor(x)` | 返回小于或等于 x 的最大整数 |
| `frexp(x)` | 返回 x 的尾数和指数，以数对 (m, e) 表示 |
| `isnan(x)` | 如果 x 是 NaN（非数字），返回 True |
| `exp(x)` | 返回 e**x |
| `log(x[, b])` | 返回以 b 为底 x 的对数（默认为 e） |
| `log2(x)` | 返回以 2 为底 x 的对数 |
| `log10(x)` | 返回以 10 为底 x 的对数 |
| `pow(x, y)` | 返回 x 的 y 次幂 |
| `sqrt(x)` | 返回 x 的平方根 |
| `acos(x)` | 返回 x 的反余弦 |
| `asin(x)` | 返回 x 的反正弦 |
| `atan(x)` | 返回 x 的反正切 |
| `atan2(y, x)` | 返回 y / x 的反正切 |
| `cos(x)` | 返回 x 的余弦 |
| `hypot(x, y)` | 返回欧几里得范数，sqrt(x**2 + y**2) |
| `sin(x)` | 返回 x 的正弦 |
| `tan(x)` | 返回 x 的正切 |
| `degrees(x)` | 将 x 从弧度转换为角度 |
| `radians(x)` | 将 x 从角度转换为弧度 |

让我们使用`math`模块来计算 45 度的余弦值：

```
In [13]: import math

In [14]: x = math.radians(45)

In [15]: math.cos(x)
Out[15]: 0.7071067811865476
```

首先导入`math`模块，将 45 转换为弧度（Python 中所有三角函数计算都使用弧度），并将结果赋值给变量`x`。注意，你要输入模块名后跟一个点（`.`），然后是`radians()`函数，括号中放入要转换的角度。这种使用点的方式称为`dot notation`（点号表示法）。它告诉 Python 使用`math`模块的`radians()`函数。你可以把它理解为表示所有格的撇号："`math`的`radians()`函数"。

最后，对`x`调用`cos()`函数。你也可以将这个值赋值给一个变量，如下所示：

```
In [16]: cos_x = math.cos(x)

In [17]: cos_x
Out[17]: 0.7071067811865476
```

接下来，让我们使用`math`来访问`π`，并计算直径为 100 的圆的周长：

```
In [18]: 100 * math.pi
Out[18]: 314.1592653589793
```

`math`模块能很好地处理基础数学，但对于更高级的功能，比如微积分，你会需要使用外部库如`SymPy`，我们将在后面的章节中介绍。同时，要了解更多关于`math`的信息，查看完整的可用函数和常量列表以及详细文档，请访问 [`docs.python.org/3/library/math.html`](https://docs.python.org/3/library/math.html)。

**NOTE**（注意）

`回顾你最近学到的信息有助于巩固知识。花几分钟完成这个简短的小测验吧。你可以在附录中找到答案和建议。`

**TEST YOUR KNOWLEDGE**（检验你的知识）

1. 判断正误：语句是计算指令，求值结果为单个值。

2. 表达式`12%4`的求值结果为：
   a. 3
   b. 48
   c. 0
   d. 12.4

3. 优先级最高的数学运算符是：
   a. 幂运算（`**`）
   b. 整除（`//`）
   c. 括号（`()`）
   d. 负数和正数参数（`-n`，`+n`）

4. 写一行代码，先计算 42 的平方根，然后将结果提升到 4 次幂。

## Error Messages（错误信息）

一旦你开始编程，就会犯错误。一个问题是计算机比人更加字面化。你我在语境含义、语法甚至拼写方面可以非常灵活，但对于计算机来说，`what you see is what you get`（所见即所得）（图 7-2）。

![Image](img/07fig02.jpg)

`图 7-2：计算机会按字面意思理解一切。`

你无法像弯曲支配人类语言的语法规则那样弯曲 Python 的句法规则。当你尝试在 Python 中执行非法操作时，比如用零除以一个数，它会停止执行并显示错误信息，这个过程称为`raising an exception`（引发异常）。

让我们看一个人类能处理但 Python 无法处理的例子：

```
In [16]: 25 / 'five'
Traceback (most recent call last):

File ″C:\Users\hanna\AppData\Local\Temp/ipykernel_8852/1797604750.py″, line 1, in <module>
25 / 'five'

TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

Python 显示了一条错误信息，指出`TypeError`（类型错误），因为你尝试用一个整数（`int`）除以一个文本字符串（`str`）。虽然你和我能轻易猜出正确答案，但 Python 甚至不会尝试，因为你混合了`data types`（数据类型）（稍后会详细介绍）。对 Python 来说，这就好比用 25 除以"`Steve`"一样荒谬。

现在，让我们尝试除以零：

```
In [20]: x = 42 / 0
Traceback (most recent call last):

File ″C:\Users\hanna\AppData\Local\Temp/ipykernel_22688/3599633117.py″, line 1, in <module>
42 / 0

ZeroDivisionError: division by zero
```

这引发了 aptly named（ aptly 命名的）`ZeroDivisionError`（零除错误），并再次提供了一条记录，称为`traceback`（回溯），它描述了解释器在你的代码中遇到问题的位置。在本例中，回溯包括引发异常的赋值语句和遇到的错误类型。对于某些错误，它还会提供一个指针（`^`）指向该行中异常发生的位置。

**NOTE**（注意）

`在很多情况下，是回溯中引用的行之前的行导致了问题。所以永远记得往上看！`


 
了解解释器遇到的错误类型将有助于你在犯错时调试代码。表 7-4 列出了一些你可能会遇到的常见错误类型（你可以在*[`docs.python.org/3/library/exceptions.html`](https://docs.python.org/3/library/exceptions.html)*找到更多）。如果你现在还不能全部理解，也不用担心。到本入门教程结束时，它们应该会更清楚。

**表 7-4：** 一些常见的 Python 错误类型

| **错误类型** | **触发条件…** |
| --- | --- |
| `SyntaxError` | 遇到语法错误时。 |
| `IndexError` | 尝试访问无效索引处的项目时。 |
| `ModuleNotFoundError` | 找不到模块或包时。 |
| `KeyError` | 找不到字典键时。 |
| `ImportError` | 加载模块或包时出现问题。 |
| `StopIteration` | `next()` 函数超出迭代器项目时。 |
| `TypeError` | 对不适当类型的数据应用操作或函数时。 |
| `ValueError` | 函数的参数类型不适当。 |
| `NameError` | 找不到对象（变量、函数等）时。 |
| `RecursionError` | 超过最大递归深度（终止长时间运行的循环）。 |
| `ZeroDivisionError` | 除法运算中的分母为零时。 |
| `MemoryError` | 操作耗尽内存时。 |
| `KeyboardInterrupt` | 执行期间用户按下中断键（如 CTRL-C）时。 |

错误没什么大不了的。回溯的最后一行包括错误类型和简要说明（例如 `NameError: name 'load' is not defined`）。如果你将这一行复制粘贴到搜索引擎中，会找到很多友好的解释，比回溯报告和官方文档中提供的技术性过强的解释更容易理解。

稍后，我们将探讨处理某些异常的方法，以便程序在遇到异常时能够继续运行，而不是崩溃。如果提供的异常不够用，也可以为特定程序编写自定义异常。

## 数据类型

正如错误有类型一样，Python 中的每个值都会自动分配给特定的数据类型。这让 Python 能够区分字母，如 "abc"，和数字，如 "123"。

同样的原则也适用于人类。我们不会尝试将字母相乘（除非我们在做代数）。也不会用数字给孩子取名（除非我们是埃隆·马斯克）。无需刻意思考，我们的大脑就能识别不同类型的数据，在对数据进行分类后，我们知道如何使用它。

在计算机科学中，*数据类型*是一种分类，它决定了对象可以持有哪些值（换句话说，什么是可接受的输入）以及如何使用它们（可以对它们执行哪些操作，例如将文本转换为小写）。许多编程语言使用*静态类型*，要求你显式声明所创建变量的数据类型，而 Python 使用*动态类型*，变量可以是任何数据类型，甚至可以在执行期间更改类型。这使 Python 成为一种更友好的语言，但这是有代价的。使用静态类型的语言更擅长捕捉错误，因为它们可以在程序运行之前检查数据是否被正确使用。

**注意**

*Python 允许使用类型提示进行可选的静态类型。我们这里不会介绍这些，但你可以在 [`www.python.org/dev/peps/pep-0484/`](https://www.python.org/dev/peps/pep-0484/) 了解更多。*

让我们从查看一些 Python 的内置数据类型开始（表 7-5）。由于数字和文本几乎出现在每个计算机程序中，这里我们将重点介绍三种数据类型：*字符串*、*整数*和*浮点数*；我们在后续章节中介绍其他数据类型。这三种数据类型在表 7-5 中以粗体显示。

**表 7-5：** 一些常见的数据类型

| **类别** | **数据类型** | **示例** |
| --- | --- | --- |
| **数值类型** | **整数** | -1**,** 0**,** 1**,** 4000 |
| **数值类型** | **浮点数** | -1.5**,** 0.0**,** 0.33**,** 4000.001 |
| 数值类型 | 复数 | `a = 4 + 3j` |
| **文本类型** | **字符串** | 'a'**,** "b"**,** "Hello, world" |
| 序列类型 | 元组 | `(2, 5, 'Pluto', 4.56)` |
| 序列类型 | 列表 | `[2, 5, 'Pluto', 4.56]` |
| 序列类型 | 范围 | `range(0, 10, 1)` |
| 集合类型 | 集合 | `{2, 5, 'Pluto', 4.56}` |
| 集合类型 | 冻结集合 | `frozenset({2, 5, 'Pluto', 4.56})` |
| 映射类型 | 字典 | `{'key': 'value'}` |
| 布尔类型 | 布尔 | `True`, `False` |

表 7-5 中未列出的其他二进制类型包括*字节*、*字节数组*和*内存视图*。有关所有这些内置类型的更多信息，请访问 *[`docs.python.org/3/library/stdtypes.html`](https://docs.python.org/3/library/stdtypes.html)*。

### 访问数据类型

你可以使用 Python 内置的 `type()` 函数来查询数据类型。在括号中输入值或变量，如下面的代码所示：

```
In [21]: type(0.5)
Out[21]: float

In [22]: type(0)
Out[22]: int
```

你也可以使用 `isinstance()` 函数来检查变量是否是特定数据类型的实例。例如，要检查整数 42 是整数还是字符串，在括号中输入 42，以及你要检查的数据类型，如下所示：

```
In [23]: x = 42

In [24]: isinstance(x, int)
Out[24]: True

In [25]: isinstance(x, str)
Out[25]: False
```

就像人脑一样，Python 可以根据上下文识别数据类型。没有小数点的数字被视为整数。有小数点的数字是浮点数，即使小数点后没有值（如 `5.`）。字符串通过将字符括在引号中来识别（如 `"Hello"` 或 `'123'`）。

### 整数

*整数*类型表示整数，如 0、42 和 5,280。整数的长度仅受系统最大可用内存的限制。

Python 通过没有小数点来识别整数：

```
In [26]: whole_number = 42

In [27]: type(whole_number)
Out[27]: int
```

处理大数字时，你可以使用下划线（`_`）来分隔千位，例如用 `15_000_000` 表示 `15000000`。Python 不需要这个分隔符来理解这些值，但你会更容易阅读它们。它减少了输入错误，也省去了你数很多零的麻烦：

```
In [28]: 30_000_000 * 2
Out[28]: 60000000
```

在本本章稍后，我们还将介绍如何让输出更易读。

### 浮点数

*浮点数*，或*浮点小数*，有小数点。它们包括 `0.0`、`0.42` 和 `3.14159`。使用浮点数时，你可以获得 15 到 17 位的精度。由于 CPU 普遍需要以二进制数字系统存储数字，导致的小舍入误差意味着浮点数并不总是完全准确。例如，注意以下加法结果中多出的 `0.00000000000000004`：

```
In [29]: 0.1 + 0.1 + 0.1
Out[29]: 0.30000000000000004
```

如果你需要更精确的科学计算，可以使用内置的 `decimal` 模块（*[`docs.python.org/3/library/decimal.html`](https://docs.python.org/3/library/decimal.html)*）。有关浮点数精度的更多信息，请参阅 *[`docs.python.org/3/tutorial/floatingpoint.html`](https://docs.python.org/3/tutorial/floatingpoint.html)*。

#### 转换浮点数和整数

使用整数的运算有时会返回整数，有时会返回浮点数。在控制台中尝试以下操作：

```
In [30]: x = 42 * 2

In [31]: x
Out[31]: 84

In [32]: type(x)
Out[32]: int

In [33]: y = 42 / 2

In [34]: y
Out[34]: 21.0

In [35]: type(y)
Out[35]: float
```


 
尽管整数之间的大多数运算结果总是整数，但除法可能不是（例如 `42 / 5`）。因为整数除以整数可能得到浮点数，所以 Python 会自动将商转换为浮点数值，即使结果仍然是整数。

将一种数据类型转换为另一种数据类型的过程称为`类型转换`。这可以`隐式`发生，如前面的例子所示；也可以`显式`发生，即使用预定义的函数。显式类型转换通常用于用户输入，以确保输入值是后续操作的正确类型。

在 Python 中，你可以通过多种方式将整数转换为浮点数。一种是将它们组合在同一个数学运算中。注意，将浮点值加到整数上会使该整数变成浮点数：

```
In [36]: x = 5

In [37]: type(x)
Out[37]: int

In [38]: x += 0.0

In [39]: type(x)
Out[39]: float
```

你也可以使用 `float()` 内置函数进行显式类型转换：

```
In [40]: x = float(5)
```

如果 `x` 是整数，以下方式也同样有效：

```
In [41]: x = float(x)
```

要将浮点数转换为整数，请使用 `int()` 内置函数：

```
In [42]: y = 5.8

In [43]: y = int(y)

In [44]: y
Out[44]: 5
```

注意，`int()` 只是简单地去掉小数部分，保留小数点左边的整数。如果你想考虑任何小数余数，你需要使用四舍五入。

## 四舍五入

要将浮点数向上或向下舍入到最近的整数，而不是仅仅去掉小数部分，你需要使用内置的 `round()` 函数。在下面的例子中，我们使用 `round()` 将浮点数 `5.89` 转换为最近的整数 `6`：

```
In [45]: y = 5.89

In [46]: y = round(5.89)

In [47]: y
Out[47]: 6

In [48]: type(y)
Out[48]: int
```

`round()` 函数默认舍入到零位小数，并返回一个整数。要指定舍入的有效数字位数，请在要舍入的值后面加上数字。在下面的例子中，我们将 `y` 变量的值舍入到一位小数：

```
In [49]: y = 5.89

In [50]: y = round(y, 1)

In [51]: y
Out[51]: 5.9
```

因为你保留了小数点后的值，所以 `y` 仍然是浮点数。

在交互式控制台中工作时，你也可以直接对数字进行舍入，而不需要变量：

```
In [52]: round(5.678, 2)
Out[52]: 5.68
```

如果浮点值正好在两个整数的中间，舍入函数会将奇数向上舍入，偶数向下舍入，如下所示：

```
In [53]: round(5.5)
Out[53]: 6

In [54]: round(4.5)
Out[54]: 4
```

从前面的例子中可以看出，在处理数字时，你应该始终注意数据类型。整数可以在代码处理过程中自动转换为浮点数，反之亦然。例如，执行任何`使用`浮点数的操作（如 `5 *= 1.0`），或`产生`浮点数的操作（如 `5 /= 3`），都会产生浮点数。

**测试你的知识**

5. 写一个会引发 `SyntaxError` 的表达式。

6. 对于表达式 `round('Alice')`，你预期会出现什么错误：
   a. `TypeError`
   b. `ValueError`
   c. `NameError`
   d. `SyntaxError`

7. 将 `π` 舍入到五位小数。

8. 使用 Python 确定这个对象的数据类型：`(1, 2, 3)`。

9. 判断正误：浮点数中有时出现的微小不准确性是 Python 特有的问题。

## 字符串

`字符串`，也称为`字符串字面量`，是我们所认为的文本值。你可以通过它们的引号来识别它们。编程中最著名的字符串值 `"Hello, World!"` 通常是你学习打印的第一件事。

字符串应该用引号括起来，引号标记字符串的开始和结束。在控制台中输入：

```
In [55]: a_string = "Hello, World!"

In [56]: print(a_string)
Hello, World!

In [57]: type(a_string)
Out[57]: str 

In [58]: type('1234')
Out[58]: str

In [59]: """Multiline strings can be encased in triple quotes \
    ...: so you don't have to type the marks over and over \
    ...: like a chump."""
Out[59]: "Multiline strings can be encased in triple quotes so you don't have
to type the marks over and over like a chump."
```

通常，你应该用单引号括起字符串，但如果你需要在字符串中包含单引号，比如说作为撇号，你可以使用双引号，如 `In [55]` 行所示。在 `In [58]` 行中，注意数字如果被引号包围，就会被当作字符串处理。如果不将它们转换为整数或浮点数等数字类型，你将无法在数学表达式中使用这些数字。

三引号（`"""`）允许你将字符串跨多行书写。虽然计算机不关心一行代码有多长，但人类关心。为了可读性，PEP 8 建议最大行长度为 79 个字符。如果你想写一个很长的字符串，比如说用于代码内文档，你可以在字符串的开头和结尾使用三引号，如 `In [59]` 行所示。

为了遵守行长度指南，你可以使用行继续字符（`\`）在三引号之间断行。但请注意，如果你使用的是单引号或双引号的字符串，你需要将它放在字符串`外部`，如下所示：

```
In [60]: 'Hello, ' \
    ...: 'World!'
Out[60]: 'Hello, World!'
```

三引号还允许你在程序中添加简单的图形，例如一个网格来显示井字棋游戏中的棋盘位置：

```
"""

0 | 1 | 2
---------
3 | 4 | 5
---------
6 | 7 | 8

"""
```

最后，你可以使用 `str()` 函数将其他数据类型转换为字符串。下面的例子将整数转换为字符串：

```
In [61]: x = 42

In [62]: type(x)
Out[62]: int

In [63]: x = str(x)

In [64]: type(x)
Out[64]: str
```

**注意**

`在幕后，字符串是 Unicode 中的字符序列，Unicode 是一种国际编码标准，其中每个字母、数字或符号都被分配了一个唯一的数值。Unicode 确保世界各地的计算机都能将 A 识别为 A，将 ☺ 识别为笑脸。`

### 转义序列

`转义序列`是特殊字符，允许你在字符串中插入原本非法的文本。在上一节中，我们能够通过首先用三引号括起字符串来包含单引号撇号。使用反斜杠（`\`）转义字符，在引号`内部`使用，我们可以专门使用单引号：

```
In [65]: print('I don\'t have a banana.')
I don't have a banana.
```

注意，反斜杠不会出现在最终字符串中。要打印反斜杠字符，你需要用另一个反斜杠来转义它：

```
In [66]: print("I don't have an apple\\banana.")
I don't have an apple\banana.
```

表 7-6 列出了一些有用的转义序列及其结果。

**表 7-6：** 有用的 Python 转义序列

| `转义序列` | `结果` |
| --- | --- |
| `\'` | 单引号（`'`） |
| `\"` | 双引号（`"`） |
| `\\` | 反斜杠（`\`） |
| `\a` | 响铃 ASCII 蜂鸣（例如在 Windows 10 中 `print('\a')`） |
| `\n` | ASCII 换行符（newline） |
| `\r` | ASCII 回车符 |
| `\t` | ASCII 制表符 |

有关转义序列的完整列表，请访问文档 `https://docs.python.org/3/reference/lexical_analysis.html`。

### 原始字符串

`原始字符串`不识别转义序列。当你需要处理大量反斜杠时，这些字符串很有帮助，例如在 Windows 路径名中。在普通字符串中，你必须用 `\\` 转义序列来转义反斜杠，这可能变得很麻烦：

```
In [67]: print('C:\\Users\\hanna\\anaconda3\\envs')
C:\Users\hanna\anaconda3\envs
```

使用原始字符串，所见即所得。要使用原始字符串，只需在字符串的第一个引号前加上 `r` 前缀：

```
In [68]: print(r'C:\Users\hanna\anaconda3\envs')
C:\Users\hanna\anaconda3\envs
```

### 运算符重载


 
Python 可以根据操作数是用于数字还是字符串，为某些运算符应用不同的上下文。同一个运算符在不同数据类型上执行不同操作的现象称为`operator overloading`（运算符重载）。这听起来很糟糕，但实际上并非如此。要查看示例，请输入以下代码：

```
In [69]: 'Hello, ' + 'world!'
Out[69]: 'Hello, world!'
```

当与字符串一起使用时，`+`加法运算符变成了`string concatenation`（字符串连接）运算符。还要注意，空格也是合法字符，所以我在 Hello 末尾的单引号前加了一个空格。或者，也可以在 world 前添加空格，或者完全分开，如下所示：

```
In [70]: 'Hello,' + ' ' + 'world!'
Out[70]: 'Hello, world!'
```

同样，当字符串乘以整数时，`*`乘法运算符变成了`string replication`（字符串复制）运算符：

```
In [71]: 'Ha' * 7
Out[71]: 'HaHaHaHaHaHaHa'
```

这在脚本绘图时很有用，例如在代码中生成分隔线：

```
In [72]: '-' * 20
Out[72]: '--------------------'
```

当然，你不能轻易地在不同数据类型之间混合使用这些操作。例如，你不能将数字加到字符串上，或者将两个单词相乘。

## 字符串格式化

在很多情况下，你会想要创建包含其他字符串的字符串。例如，你可能想在`print()`函数中引用变量。`Format strings`（格式字符串），也称为`f-strings`（f 字符串），让这变得简单。你只需要在字符串前加上`f`，并将变量名放在花括号中，如下所示：

```
In [73]: solute = 'salt'

In [74]: solvent = 'water'

In [75]: print(f'{solute} dissolves in {solvent}')
salt dissolves in water
```

**注意**

`如果你在控制台中工作，可以省略 print() 函数，直接应用 f 字符串（例如：f'{solute} dissolves in {solvent}'）。`

在 f 字符串中，花括号中的表达式在运行时求值：

```
In [76]: print(f"The circumference of a 10-inch circle is {10 * 3.14159}")
The circumference of a 10-inch circle is 31.4159
```

你还可以使用 f 字符串指定文本的对齐方式，从而创建表格输出。在下面的示例中，预留了 25 个空格，`<`将这些空格左对齐，`^`将文本居中，`>`将文本右对齐：

```
In [77]: print(f'{"output1" : <25}') 
    ...: print(f'{"output2" : ²⁵}') 
    ...: print(f'{"output3" : >25}') 
output1 
           output2 
                       output3
```

你可以使用 f 字符串格式化数值。要为长数字添加逗号，请使用以下格式：

```
In [78]: long_number = 93000000

In [79]: print(f'{long_number:,}')
93,000,000
```

要使用指数记数法，请使用`e`限定符：

```
In [80]: speed_of_light = 299792458

In [81]: print(f'{speed_of_light:e}')
2.997925e+08
```

要将数字格式化为特定精度，请使用`f`限定符。例如，要将欧拉数`e`打印到小数点后三位，请输入：

```
In [82]: e = 2.718281828459045

In [83]: print(f'{e:.3f}')
2.718
```

要将数字转换为百分比，请使用`%`限定符。包含一个数字来指定保留的小数位数：

```
In [84]: num = 0.456

In [85]: print(f'{num:.2%}')
45.60%
```

如你所见，只要变量名有意义，f 字符串就能让代码非常易读。

**测试你的知识**

10. 如果`x = '30_000_000'`，`x`是什么数据类型？

11. 在 Jupyter Qt 控制台中运行代码`f'{3.14159:.2f}'`的结果是什么？

a. `'3.14'`

b. `'314,159'`

c. `'3.141590e+00'`

d. `'314.15%'`

12. 在文本编辑器中画一只猫头鹰并将其打印到屏幕上。每行代码不应超过 79 个字符。

13. 编写一个程序，将 1,824 秒转换为分钟和秒，然后打印结果。

## 字符串切片

字符串中的每个字符都有一个唯一的索引，用于定位它在字符串中的位置。可以将其视为字符的地址。Python 从 0 开始计数；因此，字符串中第一个字符的索引是 0，而不是 1。

在控制台中，输入以下内容以检索字符串`'PYTHON'`中的第一个和最后一个字符：

```
In [86]: x = 'PYTHON'

In [87]: x[0]
Out[87]: 'P'

In [88]: x[5]
Out[88]: 'N'
```

要使用索引，请输入变量名（如`x`），并在方括号（`[]`）中放入你想要的索引。注意，尽管`PYTHON`有六个字符，但最后一个索引是 5，同样是因为 Python 从 0 开始计数。

如果你请求的索引超出了字符串的末尾，你会得到（非常常见的）索引越界错误：

```
In [89]: x[6]
Traceback (most recent call last):

File "<ipython-input-89-04aa5bc9ecce>", line 1, in <module>
x[6]

IndexError: string index out of range
```

你还可以使用索引来`slice`（切片）字符串（以及许多其他数据类型）。切片让你可以将字符串切成小块。例如，你可以取前三个字符、最后两个字符、中间的一个字符，等等。

要切片字符串，请输入包含你感兴趣的字符的端点。例如，要获取`PYTHON`中的前三个字符，请输入以下内容：

```
In [90]: x[0:3]
Out[90]: 'PYT'
```

注意，你得到了索引 0、1 和 2 处的字符，但没有得到索引 3 处的字符。切片时，Python 会取*直到*但不*包括*结束索引的所有内容。

由于起始索引和结束索引经常使用，Python 提供了一种简写技术，让你可以省略这些索引。重新运行前面的代码，省略 0：

```
In [91]: x[:3]
Out[91]: 'PYT'
```

要返回整个字符串，你可以只使用冒号：

```
In [92]: x[:]
Out[92]: 'PYTHON'
```

你还可以通过指定步长来在字符串中采取更大的步幅。默认步长为 1。如果你想从开头开始并每隔一个字符取一个，请添加另一个冒号，后跟步长 2：

```
In [93]: x[::2]
Out[93]: 'PTO'
```

需要额外的冒号是因为我们使用的是语法`x[start:end:step]`。当没有提供值时，Python 默认使用起始索引和结束索引，以方便使用。

你可以向前或向后切片字符串。要反向切片，你需要使用`negative`（负）索引。例如，如果你字符串的末尾部分，你可以在切片时使用负索引。要分别获取最后一个字符和最后三个字符，请输入：

```
In [94]: x[-1]
Out[94]: 'N'

In [95]: x[-3:]
Out[95]: 'HON'
```

注意，反向的"第一个"索引是 -1，而不是你可能预期的 0。

要反向打印字符串，使用 -1 每次向后步进一个字符：

```
In [96]: x[::-1]
Out[96]: 'NOHTYP'
```

## 成员运算符

`in`和`not in`运算符告诉你某个字符或子字符串是否存在于字符串中。例如：

```
In [97]: 'e' in 'scientist'
Out[97]: True

In [98]: 'engineer' not in 'I am a scientist'
Out[98]: True
```

此功能在条件语句中很有用，我们将在后面更详细地介绍。例如，如果你想知道`'Waldo'`是否是变量`x`中包含的字符串的一部分，你可以输入以下内容：

```
In [99]: x = "Here's Waldo!"

In [100]: if 'Waldo' in x:
     ...:      print("I found Waldo!")
I found Waldo!
```

## 字符串方法

数据类型的一个优点是它们带有方法（一种函数），可以帮助你操作它们。方法代表数据类型可以执行的操作。例如，虽然`in`运算符告诉你某个字符或子字符串`present`（存在），但它不告诉你它出现了多少次。如果你想计算出现次数，可以使用`count()`方法。

要计算小写字母"i"在字符串"I am a scientist"中出现的次数，请输入该字符串（或代表该字符串的变量），后跟一个点（`.`）和`count()`方法，并在括号中放入你要搜索的字符或子字符串：

```
In [101]: 'I am a scientist'.count('i')
Out[101]: 2
```


 
Python 自带了大量的字符串方法（参见 [`docs.python.org/3/library/stdtypes.html#string-methods/`](https://docs.python.org/3/library/stdtypes.html#string-methods/)）。一些较常用的方法列在表 7-7 中。你应该将**粗体**文本替换为你的特定字符串或子字符串。*斜体*文本是可选的。例如，如果你选择忽略 `start` 和 `end` 索引选项，它们分别默认为字符串的起始和结束索引。

**表 7-7：** 常用字符串方法

| **方法** | **描述** |
| --- | --- |
| `str.capitalize()` | 将首字符大写，其余字符小写 |
| `str.count(sub, start, end)` | 统计字符或子字符串出现的次数 |
| `str.endswith(suffix, start, end)` | 如果字符串以指定后缀结尾，返回 `True` |
| `str.find(sub, start, end)` | 返回子字符串在切片中找到的最低索引 |
| `str.isalnum()` | 如果所有字符都是字母数字，返回 `True` |
| `str.isalpha()` | 如果所有字符都是字母，返回 `True` |
| `str.isdigit()` | 如果所有字符都是数字，返回 `True` |
| `str.islower()` | 如果所有字符都是小写，返回 `True` |
| `str.isupper()` | 如果所有字符都是大写，返回 `True` |
| `str.lower()` | 将所有字母字符转换为小写 |
| `str.replace(old, new, count)` | 将旧子字符串替换为新子字符串 |
| `str.split(sep=None, maxsplit=-1)` | 返回单词列表，以 `sep` 字符作为分隔符 |
| `str.startswith(prefix, start, end)` | 如果字符串以指定前缀开头，返回 `True` |
| `str.strip(chars)` | 移除首尾字符；如果未指定字符，则移除空白字符 |
| `str.title()` | 将每个单词的首字符大写 |
| `str.upper()` | 将所有字母字符转换为大写 |

由于字符串是*不可变的*（不可更改的），这些方法返回字符串的*副本*，而不是修改原始对象。在控制台中输入以下内容：

```
In [102]: x = 'string'

In [103]: print(x.upper())
STRING

In [104]: x
Out[104]: 'string'
```

在这个例子中，你将一个小写字符串（`'string'`）赋值给变量 `x`。然后你在打印时对 `x` 调用 `upper()` 字符串方法。Python 能够查看并使用大写字符串，但当你稍后使用变量 `x` 时，它仍然是原来的小写形式。

要让 `x` 始终指向大写字符串，你需要将其重新赋值给自己，如下所示：

```
In [105]: x = x.upper()

In [106]: x
Out[106]: 'STRING'
```

为了再看一个字符串不可变性的例子，我们尝试使用索引将 `'STRING'` 中的 `I` 改为 `A`：

```
In [107]: x[3] = 'A'
Traceback (most recent call last):

File "<ipython-input-106-124534701dc6>", line 1, in <module>
x[3] = 'A'

TypeError: 'str' object does not support item assignment
```

这引发了一个 `TypeError`，因为字符串数据类型是不可变的。

为了（某种程度上）绕过不可变性，可以使用 `replace()` 方法，这需要创建一个新变量：

```
In [108]: old_string = "I'm the old string."

In [109]: new_string = old_string.replace('old', 'new')

In [110]: new_string
Out[110]: "I'm the new string."
```

`split()` 方法将字符串拆分并返回一个*列表*数据类型（在第 9 章中介绍）。例如：

```
In [111]: caesar_said = 'Tee-hee, Brutus.'

In [112]: words = caesar_said.split()

In [113]: print(words)
Out[113]: ['Tee-hee,', 'Brutus.']
```

如果你仔细观察结果，会发现标点符号被归并到了单词中。

默认情况下，`split()` 使用空格作为*分隔符*字符来拆分字符串。你也可以指定分隔符，比如连字符，或者像下面这样，使用逗号加尾随空格：

```
In [114]: words = caesar_said.split(sep=', ')

In [115]: words
Out[115]: ['Tee-hee', 'Brutus.']
```

注意，与 `Out[113]` 行相比，逗号不再附加在 `Tee-hee` 上，但句号仍然附加在 `Brutus` 项上。

要去除标点符号，导入 `string` 模块，它包含一个标点字符串，并使用内置的 `translate()` 函数来消除它们：

```
In [116]: from string import punctuation

In [117]: print(punctuation)
!"#$%&'()*+,-./:;<=>?@[\]^_'{|}~

In [118]: no_punc = caesar_said.translate(str.maketrans('', '', punctuation))

In [119]: no_punc
Out[119]: 'Teehee Brutus'
```

`maketrans()` 方法接受三个参数；前两个是空字符串（`''`），第三个是要移除的标点符号列表。这告诉函数将所有标点符号替换为 `None`。

现在，你可以在空白处拆分字符串，只得到单词列表：

```
In [120]: no_punc.split()
Out[120]: ['Teehee', 'Brutus']
```

注意，`Out[120]` 行中剩余的逗号是列表的一部分，用于分隔列表中的项目，如 `Teehee` 和 `Brutus`。它不算作字符串的一部分。还要注意，`Teehee` 中的连字符不见了。这是因为标点字符串包含连字符。

Python 有很多方法可以从字符串中去除不需要的字符。对于处理大量文本，你会想使用*正则表达式*（*regex*）或*自然语言处理*库。这些工具是专门为处理文本而设计的，我们将在第 15 章中探讨其中一些。

**测试你的知识**

14. 运行代码 `'latchstring'[2:8]` 的结果是以下哪一项？

a. `'atchstr'`

b. `'tchstr'`

c. `'gnirts'`

d. `'atchst'`

15. 要获取字符串值的子集，你应该使用：

a. 负索引

b. 字符串迭代

c. 增强运算符

d. 字符串切片

16. 运行代码 `'latchstring'[12]` 会导致：

a. `SyntaxError`

b. `StopIteration` 错误

c. `IndexError`

d. `ValueError`

17. 使用前面的 `caesar_said` 示例，使用 `translate()` 函数去除所有标点符号，*但保留*连字符。

18. 将字符串 `'impractical python projects'` 转换为"标题"格式。

## 小结

在本章中，你了解到*表达式*是计算为单个值的指令，就像数学公式一样。*语句*表达要执行的某些操作，但不计算为值。*运算符*是用于表示动作或过程、执行功能或以某种方式操纵值的符号。

你还了解到*变量*是内存中存储数据的*标签*。变量有*名称*和*值*。Python 中的每个值都会自动分配一个*数据类型*，你了解了三种最基本的类型：*整数*、*浮点数*和*字符串*。

在下一章中，你将了解更多关于变量的知识，变量是让你连接和操作数据的对象。

# 8 变量

变量是初学者程序员需要理解的最重要的概念之一，因此本章将详细探讨这些特性。从技术上讲，变量是用于存储值的保留内存位置。它是对内存中对象的引用，或*指针*，但它本身不是对象。变量让你能够访问和操作每个对象的相关元数据（*属性*）和功能（*方法*）。

在上一章中，你学习了如何赋值变量。在本章中，你将学习更多关于赋值语句的知识，了解如何清晰地命名变量，使用内置函数获取用户输入，并练习将一个变量与另一个变量进行比较。

## 变量具有标识


 
 Python 将数据以及操作这些数据的函数封装到名为`对象`的命名实体中。作为该语言的基本构建块，Python 中的一切都是对象，每个对象都有一个`identity`（内存地址）、一个`type`和一个`value`。数字`42`是一个对象，句子 "Hello, world!" 也是一个对象。对象的标识和类型永远不会改变，但其值有时可以改变。

变量可以被看作对象的标签。正如你可以通过多个名字和昵称来指代（图 8-1），Python 中的对象也可以被多个变量引用。

![Image](img/08fig01.jpg)

*图 8-1：我们可以有多个名字；Python 中的对象也可以。*

当你使用赋值语句，例如`x = 5`时，变量`x`被初始化为对等号右侧对象的引用。它还被赋予一个整数作为标识。这个编号对所有现有对象而言都是唯一的。你可以使用 Python 内置的`id()`函数来查看这个编号。注意，你在自己电脑上看到的 ID 编号可能与我的不同。

```
In [1]: x = 5

In [2]: id(x)
Out[2]: 140718638636928
```

你可以通过赋予新值来覆盖一个变量：

```
In [3]: x = 15

In [4]: id(x)
Out[4]: 140718638637248
```

重新赋值后的`x`现在有了新的标识。在第一个例子中，变量`x`是对值为`5`的整数对象的引用。当你用新值`15`覆盖`x`时，旧对象仍然存在，但如果没有变量引用它，其`reference count`就会变为零。此时，它将受到`garbage collection`的影响，这是 Python 定期回收不再使用的内存块的过程。在某些其他语言中，你必须在代码中手动指定和释放内存分配。Python 自动管理内存并"清理自己的烂摊子"的能力使其成为一种非常友好的语言！

因为变量只是引用，多个变量可以指向同一个对象：

```
In [5]: x = 42

In [6]: id(x)
Out[6]: 140718638638112

In [7]: y = x

In [8]: y
Out[8]: 42

In [9]: id(y)
Out[9]: 140718638638112
```

通过在`In [7]`行将`x`赋值给`y`，两个变量现在都引用同一个对象，这从它们具有相同的标识可以看出。这种节省内存的行为称为`aliasing`。

如果你覆盖`x`，它的标识将会改变，但`y`仍然指向"旧"对象：

```
In [10]: x = 50

In [11]: id(x)
Out[11]: 140718638638368

In [12]: y
Out[12]: 42

In [13]: id(y)
Out[13]: 140718638638112
```

结果，旧对象的引用计数大于一，因此它不会在垃圾 Collected 期间被删除，而会继续存在，供你在表达式、函数等中使用。

## 变量赋值

在 Python 中，将值赋给变量称为`binding`。除了直接的`x = y`方法来赋值变量外，你还可以使用表达式、运算符重载、函数等方式进行赋值。基本上，值和返回值的东西都可以赋给变量。

### 使用表达式

表达式的结果可以赋给变量：

```
In [14]: x = 6 * 7

In [15]: x
Out[15]: 42
```

### 运算符重载

同样，你可以在赋值变量时使用运算符重载。如前一章所述，运算符重载是指运算符能够以不同方式处理不同数据类型的能力。经典例子是使用`+`号来相加数字和连接字符串。

运算符重载可以直接用于字符串或其他变量。这里，我们将其用于字符串：

```
In [16]: name = 'Hari ' + 'Seldon'

In [17]: print(name)
Hari Seldon
```

而这里，用于变量：

```
In [18]: first_name = 'Hari'

In [19]: surname = 'Seldon'

In [20]: full_name = first_name + ' ' + surname

In [21]: print(full_name)
Hari Seldon
```

在`In [20]`行，注意我如何在名字之间添加了一个空格。没有它，输出将是`HariSeldon`。

这是运算符重载的另一个例子：

```
In [22]: repeat_name = (full_name + ' ') * 5

In [23]: print(repeat_name)
Hari Seldon Hari Seldon Hari Seldon Hari Seldon Hari Seldon
```

注意你可以使用运算符的优先级。要查看其影响，请再次运行`In [22]`行，但去掉括号，然后打印结果。

### 使用函数

尽管我们尚未介绍函数，但你可以在赋值语句中使用函数。这里，我们将使用内置的`count()`字符串方法与赋值语句：

```
In [24]: number_of_y_in_python = 'Python'.count('y')

In [25]: number_of_y_in_python
Out[25]: 1
```

在这种情况下，`count()`方法返回了值`1`，然后被存储在变量中。

### 链式赋值与驻留

你可以使用`chained assignment`同时将相同的值赋给多个变量：

```
In [26]: answer_to_life = answer_to_the_universe = answer_to_everything = 42
```

有趣的是，Python 不会为这些变量中的每一个创建新对象；它们都具有相同的标识：

```
In [27]: id(answer_to_life)
Out[27]: 140718641390624

In [28]: id(answer_to_the_universe)
Out[28]: 140718641390624

In [29]: id(answer_to_everything)
Out[29]: 140718641390624
```

为了提高处理速度，Python 在启动时创建了一个小的内存地址缓存。它将其中一些用于一小部分整数值（`-5`到`256`）。使用引用代替相等对象的副本的编程实践称为`interning`。不在缓存中的较大值将获得新地址。例如：

```
In [30]: big_var1 = 5**9

In [31]: big_var2 = 5**9

In [32]: id(big_var1)
Out[32]: 2642973757040

In [33]: id(big_var2)
Out[33]: 2642973756016
```

一些字符串也会被 Python 驻留以进行优化。当 Python 代码被编译时，标识符如变量名、函数名和类名会被驻留。其他字符串也可能被驻留。Python 会基于代码自动做出这一判断。

字符串驻留的一个优点是，当你比较两个变量时，Python 可以比较`memory addresses`。这比逐个字符比较字符串更快。

通常，Python 的默认驻留已经绰绰有余，但你绝不应该依赖它。如果你需要确保某个字符串被驻留，请导入系统模块（`import sys`）并使用`sys.intern()`方法，将你的字符串放在括号中（参见 [`docs.python.org/3/library/sys.html`](https://docs.python.org/3/library/sys.html)）。

### 使用 f-字符串

你可以将 f-字符串（参见 第 192 页 的"字符串格式化"部分）与变量一起使用。只需在赋值前加上`f`，后跟一个起始单引号或双引号。将你要使用的变量放在花括号中，然后添加结束引号。下面是一个例子：

```
In [34]: first_component = 'hydrogen'

In [35]: second_component = 'sulfide'

In [36]: compound = f'{first_component} {second_component}'

In [37]: print(compound)
hydrogen sulfide
```

你甚至可以在赋值语句中格式化字符串。例如：

```
In [38]: compound = f'{first_component.title()} {second_component.title()}'

In [39]: print(compound)
Hydrogen Sulfide
```

在这种情况下，我们在花括号中的每个变量上调用了`title()`字符串方法。该方法将单词的首字母大写，并将其余字母转换为小写。

## 命名变量

程序被阅读的次数远多于被编写的次数。你的代码应该尽可能可读，不仅是为了其他用户，也是为了你自己。几个月后回到你写的程序却完全不知道它如何工作，这种情况太常见了。


 
俗话说，“代码应该自解释。”这意味着读者应该能够在不依赖解释性注释的情况下理解你的代码。为了让代码“自解释”，你需要非常注意变量的命名方式。这包括确保名称合法，并使其尽可能逻辑清晰且简洁。

变量命名有三条主要规则：

* 变量只能包含字母、数字或下划线（`_`）
* 第一个字符不能是数字
* 名称不能是`保留关键字`

### 保留关键字

Python 保留了一组关键字供自身使用（表 8-1）。你不能将这些关键字用作变量名、函数名或任何其他标识符。

**表 8-1：** Python 的保留关键字

| **关键字** | **描述** |
| --- | --- |
| `and` | 逻辑运算符 |
| `as` | 用于为导入的模块或工具设置别名 |
| `assert` | 用于调试 |
| `async` | 用于定义异步函数 |
| `await` | 指定异步函数中将控制权交还给事件循环的点 |
| `break` | 跳出循环 |
| `class` | 用于在面向对象编程中定义类 |
| `continue` | 继续循环的下一个迭代 |
| `def` | 定义函数 |
| `del` | 删除对象 |
| `elif` | 否则如果条件语句 |
| `else` | 条件语句 |
| `except` | 关于如何处理异常的说明 |
| `False` | 布尔值 |
| `finally` | 用于即使发生异常也会执行的代码块 |
| `for` | 创建 for 循环 |
| `from` | 从模块中导入特定部分 |
| `global` | 声明全局变量 |
| `if` | 条件语句 |
| `import` | 加载模块 |
| `in` | 检查某个值是否存在 |
| `is` | 测试两个变量是否相等 |
| `lambda` | 即时创建匿名函数 |
| `None` | 空值 |
| `nonlocal` | 声明非局部变量 |
| `not` | 逻辑运算符 |
| `or` | 逻辑运算符 |
| `pass` | 什么都不做的语句 |
| `raise` | 引发异常 |
| `return` | 退出函数并返回一个或多个值 |
| `True` | 布尔值 |
| `try` | 构成 try/except 语句 |
| `while` | 创建 while 循环 |
| `with` | 简化异常处理；加载后自动关闭文件 |
| `yield` | 暂停生成器函数并返回一个值 |

你不需要记住所有这些关键字；如果你尝试将其中一个用作变量名，Python 会引发 `SyntaxError`。如果你尝试将值 5 赋给 `pass` 关键字，会发生以下情况：

```
In [40]: pass = 5
File "<ipython-input-40-85539e45a032>", line 1
pass = 5
^
SyntaxError: invalid syntax
```

你也可以通过 Python 查看关键字列表。只需运行 `import keyword`，然后运行 `keyword.kwlist`。

除了关键字，你还应避免使用 Python 内置函数的名称作为变量名，例如 `print()` 或 `id()`。然而，没有什么能阻止这种情况发生。例如：

```
In [41]: print = 5

In [42]: print
Out[42]: 5
```

你会后悔这样做，因为 `print` 现在指的是整数 5。如果你尝试使用 `print()` 函数，Python 会引发错误：

```
In [43]: print("Hello, World!")
Traceback (most recent call last):

File "<ipython-input-43-2223c92d0779>", line 1, in <module>
print(print)

TypeError: 'int' object is not callable
```

要解决这个问题，你需要使用 `del(print)` 删除 `print` 变量。这将恢复 `print()` 函数并使其再次正常工作。

这些函数名称中有很多是你可能会忍不住使用的，例如 `min`、`max`、`sorted`、`list`、`set`、`slice` 和 `sum`。我们将在第 11 章中查看这些内置函数及其用途的列表。与此同时，你只需要在命名变量时保持警惕。Spyder 中的控制台和文本编辑器会用独特的颜色高亮显示这些特殊名称。我无法在这本黑白书中展示这一点，但你可以通过在控制台中输入以下代码自行查看：

```
In [44]: spam = 42

In [45]: list
```

`spam` 变量应该与 `list` 变量颜色不同，因为 `list` 是内置函数名称。如果你的控制台中 `list` 显示为紫色，请避免使用紫色名称作为变量名。

**注意**

*如果你坚持使用保留关键字或内置函数名称，可以通过在变量名后添加下划线来避免冲突，例如 `sum_`、`max_` 或 `class_`。更好的是，在下划线后添加描述符，例如 `max_pressure`。皆大欢喜！*

### 变量区分大小写

Python 是一种区分大小写的编程语言。你不仅要正确拼写变量名才能访问它们，还必须使用相同的大小写字符组合。例如：

```
In [46]: declination = 80

In [47]: print(declination)
80

In [48]: print(Declination)
Traceback (most recent call last):

File "<ipython-input-48-d1839757958b>", line 1, in <module>
print(Declination)

NameError: name 'Declination' is not defined
```

由于首字母大写，Python 无法识别 `Declination` 变量，因此引发了 `NameError`。

### 变量命名的最佳实践

以下是一些确保你的变量名符合 Python 风格的建议。你还可以在 Python 的 PEP8 风格指南中找到关于命名约定的章节，网址为 *[`pep8.org/#naming-conventions/`](https://pep8.org/#naming-conventions/)*。

你应该使用下划线（`_`）来分隔变量名中的单词。例如：

```
In [49]: the_answer_to_life_the_universe_and_everything = 42
```

在大多数情况下，你还应该使用*小写*字符，并将大写保留给特殊对象，例如*常量*。常量是在程序执行过程中不应更改的值，你可以通过全部大写的命名方式让其他人知道某个变量代表常量。例如，要将光速赋值给常量，可以使用以下方式：

```
In [50]: SPEED_OF_LIGHT = 299_792_458
```

Python 中的常量具有*上下文*含义，Python 解释器不会强制执行。使用全大写名称只是提醒其他程序员你的意图。否则，常量可以像任何其他变量一样被覆盖。

变量名应该逻辑清晰且具有描述性，但尽量使用尽可能少的字符来实现这一目标。长变量名不仅难以输入，还可能导致行换行，使代码难以阅读。

以下是一个过于冗长的名称示例：

```
In [51]: distance_from_earth_to_the_sun_in_kilometers = 149_597_870
```

有几种方法可以缩短这个名称，例如：

```
In [52]: earth_sun_distance_km = 149_597_870
```

或者：

```
In [53]: earth_to_sun_km = 149_597_870
```

另外，你可以将重要信息（如单位）放在*非执行注释*中。这将帮助你控制变量名的长度。我们将在第 14 章中讨论注释，但以下是一个内联注释的示例：

```
In [54]: SPEED_OF_LIGHT = 299_792_458  # Meters per second in a vacuum.
```

Python 会忽略 `#` 标记后的所有文本，但阅读你代码的人将能够获取比变量名所传达的更多信息。

命名变量是一种优化练习。你会惊讶地发现，你经常可以回到程序中改进你的名称。然而，你应该避免走向极端，因为很容易过度优化。如果你习惯使用英制单位，`mps` 对你来说可能显然表示英里每秒，但对世界上大多数人来说，它是米每秒。


 
同样，应避免使用以数字后缀结尾的变量名，如`step1`或`step2`。这些名称没有实际意义，而且如果你添加或删除一个步骤，就需要重构整个程序。更好的做法是使用描述性的名称来指代步骤，例如`denoised_image`或`kalman_filtered`。此外，永远不要在名称中使用`final`。这会触怒神明，而且你肯定会在"最终"变量之后还需要另一个变量。

你还应避免使用字符"l"（小写字母 L）、"O"（大写字母 O）或"I"（大写字母 i）作为单字符变量名。这些字符容易与数字 1 和 0 混淆。事实上，你应该完全避免使用单字符名称，除非该单字母已被普遍理解，例如使用`x`和`y`表示笛卡尔坐标值。在进行简单的教程练习时，使用短名称也是可以接受的，就像我们在这里使用的那些。

### 管理动态类型问题

在上一章中，我们讨论了 Python 是一种动态类型语言，这意味着 Python 可以根据上下文分配数据类型，变量没有固定类型。这可能导致代码复杂且难以调试，因为一个名为`x`的变量在程序的不同位置可能代表整数、字符串甚至函数。

管理这个问题的一种方法是当变量改变数据类型时更改其名称。比较以下代码：

```
In [55]: x = '42'

In [56]: x = int(x)

In [57]: x = float(x)
In [58]: type(x)

Out[58]: float
```

与这段代码：

```
In [59]: x_string = '42'

In [60]: x_integer = int(x_string)

In [61]: x_float = float(x_integer)

In [62]: type(x_float)
Out[62]: float
```

在两个示例中，`x`变量最初都是字符串，最终都变成了浮点数。然而，第二个示例中谨慎周到的命名实践有助于你跟踪程序的运行情况，即使程序有很多分支和循环，且赋值语句相隔多行。

**注意**

通过`Spyder`获取的`Linters`，如`Pylint`（[`pylint.pycqa.org/`](https://pylint.pycqa.org/)），会在你将变量重新赋值为不同类型时发出警告。

没有理由重复使用变量名，因为每次赋值都会创建一个新对象。你也不需要像前面的示例那样在名称中明确包含数据类型。重要的是在改变数据类型时更改名称。

### 处理无关紧要的变量

作为占位符的变量通常使用单个小写字母命名，通常是"i"。以下是使用`for`循环的示例（我们在第 10 章中介绍）：

```
In [63]: for i in 'Python':
    ...:      print(i)
P
y
t
h
o
n
```

记住在`print(i)`后使用`SHIFT-ENTER`在 Qt 控制台中执行代码。

虽然从技术上讲这种策略没有问题，但检查代码是否符合 PEP8 规范的 linter（如我们在第 4 章中讨论的）会将`i`标记为"未使用变量"。虽然你可以忽略这一点，但这很烦人。

为了避免违反编码标准，你可以使用下划线作为一次性变量名，如以下示例所示：

```
In [64]: for _ in 'Python':
    ...:      print(_)
P
y
t
h
o
n
```

这会让 linter 保持安静和满意。

**测试你的知识**

1. 哪些变量名是有效的？

a. `_steve`

b. `br549`

c. `light-speed`

d. `O579`

2. 常量推荐使用哪种命名风格？

a. `GravConstant`

b. `GRAV_CONSTANT`

c. `GRAV_constant`

d. `grav_constant`

3. 什么时候应该使用单下划线作为变量名？

a. 当你想使用保留关键字时

b. 当你想保持变量私有时

c. 当你需要迭代的占位符时

d. 当你想不出好名字时

4. 当你改变变量的数据类型时，你应该 ___________。

5. 创建一个新变量，然后删除它。

## 获取用户输入

到目前为止，我们一直在为变量赋值。在很多情况下，你会希望直接从用户那里获取输入；例如，用于单位转换程序。因为这是一种常见做法，Python 提供了内置的`input()`函数。它的工作方式如下：

```
In [65]: first_name = input('Enter your first name: ')

Enter your first name: Robert

In [66]: first_name
Out[66]: 'Robert'
```

`input()`函数接受一个问题，称为*提示*，并将其呈现给用户。这个提示应该尽可能明确，以便用户知道要输入什么（以及以什么格式）。然后该函数会暂停程序，直到用户输入一个值。因为该函数期望字符串，所以输入时不需要使用引号。

`input()`函数返回一个*字符串*，这意味着数字可能需要转换为整数或浮点数，具体取决于你的程序将如何处理该输入。要进行转换，请在赋值语句中调用`int()`或`float()`函数。例如，要确保`age`变量是整数，请输入以下内容：

```
In [67]: age = int(input('Enter your age in years: '))

Enter your age in years: 42

In [68]: type(age)
Out[68]: int
```

你可能还希望输入保持一致。因为 Python 区分大小写，所以通常将输入转换为小写以避免以后出现任何问题。在控制台中输入以下内容：

```
In [69]: name = input('Enter your full name: ').lower()

Enter your full name: Chesterfield Walkingstick

In [70]: print(name)
chesterfield walkingstick
```

在这种情况下，我们调用了`lower()`字符串方法来自动将输入转换为小写。

**注意**

当你的程序与实际用户交互时，如果可能出错，就一定会出错。无法阻止用户将年龄输入为"forty-two"而不是"42"。幸运的是，Python 提供了`while`循环、`try`语句和条件语句等功能，让你可以检查输入中的错误，并直接修复问题或要求用户以期望的格式重新输入值。我们将在后面的章节中探讨这些内容。

`input()`函数是一种相当原始的用户输入获取方式。稍后，在本书中，我们将介绍更复杂的方法，例如使用带有菜单、单选按钮、文本框等的 GUI。

## 使用比较运算符

Python 提供了*比较*运算符，也称为*关系*运算符（见表 8-2），用于比较变量并确定它们之间的关系。每个运算符返回`True`或`False`。

**表 8-2：** Python 关系运算符

| **运算符** | **描述** | **示例** |
| --- | --- | --- |
| `==` | 如果值相等，条件为 True | `(a == a)` 为 True |
| `!=` | 如果值不相等，条件为 True | `(a != b)` 为 True |
| `<>` | 如果值不相等，条件为 True | `(a <> b)` 为 True |
| `>` | 如果左边的值大于右边的值，则为 True | `(2 > 6)` 为 False |
| `<` | 如果左边的值小于右边的值，则为 True | `(2 < 6)` 为 True |
| `>=` | 如果左边的值大于或等于右边的值，则为 True | `(2 >= 6)` 为 False |
| `<=` | 如果左边的值小于或等于右边的值，则为 True | `(2 <= 6)` 为 True |
| `is` | 对象身份 | `(a is a)` 为 True |
| `is not` | 否定对象身份 | `(a is not b)` 为 True |

运算符从左到右进行求值。例如，要检查 10 是否大于 2：

```
In [71]: 10 > 2
Out[71]: True
```

比较运算符求值为*布尔*数据类型，该类型有两个值：`True`和`False`。这些值始终大写，与字符串不同，它们不需要引号。你可以像检查其他值一样检查它们的类型：

```
In [72]: type(False)
Out[72]: bool
```

因为计算机以二进制工作，`True`代表 1（或 1.0），`False`代表 0（或 0.0）。你可以在控制台中自行测试，如下所示：


 
 ```
In [73]: a = True
In [74]: int(a)
Out[74]: 1

In [75]: b = False

In [76]: float(b)
Out[76]: 0.0
```

从这个例子可以看出，你可以将布尔值存储在变量中，在表达式中使用它们，并将它们转换为整数和浮点数，而不会引发异常。

前两个运算符都用于评估相等性，适用于任何数据类型：

```
In [77]: 42 == 42
Out[77]: True

In [78]: 'Steve' != 'Steve'
Out[78]: False
```

其他运算符，如`>`和`<=`，仅适用于浮点值和整数。为方便起见，你可以将它们链式写在同一行中，例如`2 < x < 5`，这表示`x`大于 2 但小于 5。

你可以使用这些关系来控制程序的执行。下面是一个使用条件语句的例子，我们将在第 10 章中详细探讨。这个例子比较了三个样本的 pH 值，以确定哪个酸性最强：

```
In [79]: sample1_pH = 1.6

In [80]: sample2_pH = 6.0

In [81]: sample3_pH = 7.8

In [82]: if sample1_pH <= sample2_pH:
   ...:       print('Sample 1 is more acidic.')
   ...:  else:
   ...:       print('Sample 2 is more acidic.')
Sample 1 is more acidic.
```

在前面的例子中，关系运算符决定了打印哪条语句。你还可以为多个变量链式比较，如下所示：

```
In [83]: sample1_pH < sample2_pH < sample3_pH
Out[83]: True
```

`is`和`is not`运算符检查两个对象是否共享相同的标识（换句话说，指向内存中的同一个对象）。这与等于（`==`）和不等于（`!=`）运算符不同，后者检查的是`相等性`。让我们看一个例子：

```
In [84]: x = 1_000_000

In [85]: y = 1_000_000

In [86]: x == y
Out[86]: True

In [87]: x is y
Out[87]: False
```

因为我们给`x`和`y`赋了一个大数值，它们的值相等，但不是同一个对象。然而，如果我们使用小数值，它们将是同一个对象，这是由于 Python 使用了启动内存缓存，如第 205 页的"链式赋值与驻留"中所讨论的。例如：

```
In [88]: a = 256

In [89]: b = 256

In [90]: a is b
Out[90]: True
```

**测试你的知识**

6. 如果`x = 257`且`y = 257`，代码`x is y`的评估结果是什么？

a. `True`

b. `False`

7. 编写一个代码片段，提示用户输入他们的姓名，然后将姓名反向打印出来。

8. 编写一个赋值语句，生成一个`NameError`。

9. 编写一个赋值语句，生成一个`TypeError`。

10. 在控制台中，`'hydrogen sulfide'.title()`的输出是什么？

a. `'Hydrogen S Sulfide'`

b. `'HYDROGEN SULFIDE'`

c. `AttributeError: 'str' object has no attribute 'title'`

d. `NameError: name 'title' is not defined`

## 小结

在本章中，你更深入地了解了变量的工作原理以及如何使用它们。你学习了更多关于变量赋值的知识，以及一些命名规则和建议，还有如何比较变量和获取用户输入。

因为变量只是内存中对象的标签，所以它们有时会表现出意想不到的行为，尤其是在处理可变对象时。这在下一章中将变得明显，届时我们将探索容器数据类型，如列表、集合和字典。

# 9 容器数据类型

![image](img/common.jpg)

根据*韦氏词典*，*data*（数据）在形式上是复数。如果你正在处理数据，你就是在处理*集合*，比如班级中学生的姓名或星系中恒星的亮度。你需要一个地方来存放所有这些集合。这就是元组、列表、集合和字典等容器数据类型派上用场的地方。每一种都有其特殊用途和特殊能力。它们将帮助你把老鼠、基因、土壤样本和温度测量值组织得井井有条。

在本章中，我们将探索表 9-1 中列出的内置数据结构，以及它们的一些主要特性。请记住，*可变性*指的是某物在创建后是否可以更改（突变）。不可变对象必须复制到新对象中，才能更改、追加或删除其值。

**表 9-1：** 容器数据类型

| **类别** | **数据类型** | **可变性** | **特性** | **示例** |
| --- | --- | --- | --- | --- |
| 序列类型 | 元组 | 不可变 | 快速、高效且不可更改 | `(2, 5, 'Pluto', 4.56)` |
| 序列类型 | 列表 | 可变 | 灵活，具有许多内置函数 | `[2, 5, 'Pluto', 4.56]` |
| 集合类型 | 集合 | 可变 | 无重复元素，搜索快速 | `{2, 5, 'Pluto', 4.56}` |
| 集合类型 | 冻结集合 | 不可变 | 无重复元素，搜索快速 | `frozenset({2, 5, 'Pluto', 4.56})` |
| 映射类型 | 字典 | 可变 | 将唯一键映射到值 | `{'key': 'value'}` |

让我们从最简单的开始，即元组。

## 元组

*元组*（发音为*TOO-pul*）是一种固定长度、可迭代、不可变、有序的值序列。这些值通常被称为*项*或*元素*。下面是一个元组的例子，其中每个名称代表一项：

```
('K. L. Putney', 'M. B. Clark', 'S. B. Vaughan')
```

**注意**

*可迭代对象是一个你可以遍历的项集合，如字符串、元组、列表和集合。序列是一个按位置有序排列的项集合，充当单个存储单元。*

元组与字符串非常相似，但字符串只能包含字符，而元组是异构的，可以容纳任何类型的值，包括不同类型的混合。你甚至可以创建元组的元组。

元组的使用频率低于*列表*数据类型，并且适用于它们的方法也更少。但正如老话所说，"马看场地"。在某些情况下，元组比其他容器类型更可取。

例如，由于它们是不可变的，元组是存储密码等对象的好地方。当你使用元组时，其他程序员会明白你不希望这些值发生变化。元组还由于其不可变性而比列表更节省内存，而且元组操作的大小更小，使得在处理大量元素时速度稍快。

### 创建元组

元组由一系列逗号分隔的值组成，并用括号括起来。但 Python 很聪明，正如它可以通过上下文识别不同的数据类型（如浮点数和整数）一样，你在创建元组时可以打破规则，省略括号：

```
In [1]: tup = 1, 2, 3

In [2]: tup
Out[2]: (1, 2, 3)
```

然而，大多数时候，你会希望包含括号，既为了清晰起见，也为了在使用更复杂的代码（如嵌套元组（存储在元组中的元组））时：

```
In [3]: nested = (1, 2, 3), ('Alice', 'Bob')

In [4]: nested
Out[4]: ((1, 2, 3), ('Alice', 'Bob'))
```

因为元组可以容纳单个值，所以用逗号分隔值比使用括号更重要。要理解原因，请在控制台中输入以下内容并检查对象的类型：

```
In [5]: what_am_I = (1)
In [6]: type(what_am_I)
Out[6]: int
```

在这种情况下，Python 认为你只是输入了一个带括号的整数！现在，添加一个尾随逗号：

```
In [7]: what_am_I = (1,)

In [8]: type(what_am_I)
Out[8]: tuple
```

要点是，单元素元组需要一个尾随逗号。

### 将其他类型转换为元组

你还可以使用内置的`tuple()`函数将其他数据类型转换为元组来创建元组。在控制台中输入以下内容：

```
In [9]: x = tuple('Hello, World!')

In [10]: x
Out[10]: ('H', 'e', 'l', 'l', 'o', ',', ' ', 'W', 'o', 'r', 'l', 'd', '!')
```

这段代码将字符串`Hello, World!`转换成了元组。请注意，字符串中的每个字符现在都是元组中的一个单独元素。

**注意**

*因为`tuple`是一个函数的名称，所以你绝不应该将它用作变量名。*


 
你还可以使用 `tuple()` 将列表（用方括号 `[]` 表示）转换为元组，如下所示：

```
In [11]: planet_list = ['Venus', 'Earth', 'Mars']

In [12]: planet_tup = tuple(planet_list)

In [13]: planet_tup
Out[13]: ('Venus', 'Earth', 'Mars')
```

在这种情况下，字符串被保留为单词，因为每个字符串都是列表中的独立项。

## 使用元组

元组可以像字符串一样进行索引和切片（参见第 7 章）。由于元组是**不可变的**，无法修改，因此它们没有很多内置方法。不过，为了增强实用性，你可以在使用元组时利用 Python 标准库中的通用内置函数。其中一些函数和方法列在表 9-2 中。你应该用实际的变量名和值名替换斜体*所示的名称*。

**表 9-2：** 有用的内置函数和元组方法

| **函数** | **描述** | **示例** |
| --- | --- | --- |
| `tuple()` | 将序列转换为元组 | `tuple(seq_name)` |
| `len()` | 返回序列的长度 | `len(tuple_name)` |
| `min()` | 返回序列中值最小的项 | `min(tuple_name)` |
| `max()` | 返回序列中值最大的项 | `max(tuple_name)` |
| **方法** | **描述** | **示例** |
| `count()` | 返回指定值的出现次数 | `tuple_name.count(value)` |
| `index()` | 返回指定值的位置 | `tuple_name.index(value)` |

注意，元组的*方法*是在元组名称之后使用点号表示法调用的，例如 `tuple_name.count(value)`。你在上一节中已经看到 `tuple()` 的实际应用，所以让我们从 `len()` 开始了解。

### 获取元组的长度

创建元组后，它的长度始终是固定的。你可以使用内置的 `len()` 函数来查找这个长度。——让我们用上一节中创建的元组来看看它是如何工作的：

```
In [14]: len(tup)
Out[14]: 3

In [15]: len(nested)
Out[15]: 2
```

第一个结果 `3` 很直观，因为 `tup` 中有三个项。但嵌套元组的长度只有 `2`，而明显有五个项存在。

要理解发生了什么，让我们使用索引来查看每个元组中的第一个项：

```
In [16]: tup[0]
Out[16]: 1

In [17]: nested[0]
Out[17]: (1, 2, 3)
```

被括号括起来的值在元组的整体项序列中被视为*单个项*。如果你需要访问某个项*内部*的值，可以添加另一个索引。例如，要查看每个嵌套项中的第一个元素，输入以下内容：

```
In [18]: nested[0][0]
Out[18]: 1

In [19]: nested[1][0]
Out[19]: 'Alice' 

In [20]: nested[1][0][0]
Out[20]: 'A'
```

这在图 9-1 中以图示方式展示。因为第二个嵌套元组中的项是字符串（`'Alice'`、`'Bob'`），而字符串又是由元素（字母）组成的，所以你需要索引到三层才能访问 `nested[1]` 中的所有元素。第一个索引获取嵌套元组，第二个索引获取嵌套元组中的字符串，第三个索引获取字符串中的字符。

![Image](img/09fig01.jpg)

*图 9-1：嵌套元组索引示例*

理解这种行为很重要，以防你想要遍历元组逐个获取其值（我们还没有讲到循环，所以请耐心点）。对于非嵌套元组，这很直接：

```
In [21]: for i in tup:
    ...:      print(i * 10)
10
20
30
```

对于嵌套元组，你需要遍历*每个*嵌套元组中的元素才能获取所有项：

```
In [22]: for item in nested:
    ...:      for element in item:
    ...:           print(element * 5)
5
10
15
AliceAliceAliceAliceAlice
BobBobBobBobBob
```

"item" 和 "element" 这两个术语没有特殊含义。你也可以把它们叫做 "i" 和 "j" 或者 "Fred" 和 "George"。

### 获取元组的最小值和最大值

`min()` 和 `max()` 函数分别返回元组中的最小值和最大值。下面是一个例子：

```
In [23]: min(tup)
Out[23]: 1

In [24]: max(tup)
Out[24]: 3
```

这很简单，但如果我们在嵌套元组上尝试呢？让我们看看会发生什么：

```
In [25]: min(nested)
Traceback (most recent call last):

File ″C:\Users\hanna\AppData\Local\Temp/ipykernel_25576/1378168620.py″, line 1, in <module>
min(nested)

TypeError: '<' not supported between instances of 'str' and 'int'
```

Python 抛出了 `TypeError`，因为它不知道如何区分最小字符串和最小整数。不过，你可以在字符串元组中找到最小值。看看这个：

```
In [26]: test = ('c', 'bob', 'z')

In [27]: min(test)
Out[27]: 'bob'

In [28]: test = ('a', 'A')

In [29]: min(test)
Out[29]: 'A'
```

`min()` 和 `max()` 函数使用 ASCII 排序顺序来对字符串进行排序。在 ASCII 表中（参见 *[`www.asciitable.com/`](https://www.asciitable.com/)*），特殊字符（如标点符号）排在字母表之前，大写字母排在小写字母之前。

许多其他内置函数适用于多种数据类型。例如，`len()` 函数适用于字符串、元组、集合、列表和字典。你在第 7 章中学到的成员运算符也适用于多种类型。下面是一个例子：

```
In [30]: elements = 'carbon', 'calcium', 'oxygen'

In [31]: 'carbon' in elements
Out[31]: True
```

### 解包元组

你可以使用一种称为*解包*的过程，将元组中的值同时赋给多个变量。假设你写了一个函数，返回一个笛卡尔坐标 (`x`, `y`) 对作为元组。你想在程序后面使用单独的 `x` 和 `y` 值。下面是你获取这些值的方法：

```
In [32]: coordinates = (45, 160)

In [33]: x, y = coordinates

In [34]: x
Out[34]: 45

In [35]: y
Out[35]: 160
```

对于嵌套元组，使用相同的括号结构来赋值变量。让我们回顾一下我们的嵌套元组：

```
In [36]: nested = (1, 2, 3), ('Alice', 'Bob'), 549

In [37]: (a, b, c), (d, e), f = nested

In [38]: a
Out[38]: 1

In [39]: e
Out[39]: 'Bob'
```

你不需要获取所有元素。假设你只想获取嵌套元组中的前三个数字。如果你直接尝试获取，会引发异常：

```
In [40]: (a, b, c) = nested
Traceback (most recent call last):

File ″C:\Users\hanna\AppData\Local\Temp/ipykernel_25576/3799313898.py″, line 1, in <module>
(a, b, c) = nested

ValueError: not enough values to unpack (expected 3, got 2)
```

Python 期望你解包元组中的每一项。为了解决这个问题，你可以使用*splat*（或*星号*）运算符 (`*`) 配合无意义变量符号 (`_`) 来解包元组。Splat 允许任意数量的项，所以在这种情况下，你是在告诉 Python "获取其余的" 并将它们赋给 `_`：

```
In [41]: (a, b, c), *_ = nested

In [42]: a
Out[42]: 1

In [43]: b
Out[43]: 2

In [44]: c
Out[44]: 3

In [45]: _
Out[45]: [('Alice', 'Bob'), 549]
```

你不需要使用 `_` 中的值。这些值稍后会在 Python 执行常规垃圾回收时从内存中清除。

### 元组的运算符重载

你可以像对字符串一样对元组使用运算符重载。例如，将两个元组相加会产生一个包含两个元组值的新元组：

```
In [46]: tup1 = 1, 2, 3

In [47]: tup2 = 4, 5, 6

In [48]: tup3 = tup1 + tup2

In [49]: tup3
Out[49]: (1, 2, 3, 4, 5, 6)
```

将乘法运算符与整数一起使用会将元组的多个副本以及它们包含的对象引用的副本连接起来：

```
In [50]: tup1 * 3
Out[50]: (1, 2, 3, 1, 2, 3, 1, 2, 3)
```

### 元组的意外行为


 
元组不可变这一规则存在漏洞。例如，如果元组包含一个`mutable`（可变）数据类型，你就可以在元组内部修改该元素。让我们用一个可变列表（用方括号括起来；我们将在下一节中更多地了解列表）来尝试一下：

```
In [51]: tup_with_list = (1, 2, ['Alice', 'Bob'], 3)

In [52]: tup_with_list
Out[52]: (1, 2, ['Alice', 'Bob'], 3)

In [53]: tup_with_list[2][1] = 'Steve'

In [54]: tup_with_list
Out[54]: (1, 2, ['Alice', 'Steve'], 3)
```

在这个例子中，尽管元组是不可变的，我们还是能够将列表中的第二个元素（`[2][1]`）从`Bob`改为`Steve`。这属于那种你`可以`做，但`不应该`做的事情！

## 打印元组

对元组运行`print()`可能会令人沮丧，因为默认显示会包含逗号和引号：

```
In [55]: names = 'Harry', 'Ron', 'Hermione'

In [56]: print(names)
('Harry', 'Ron', 'Hermione')
```

要解决这个问题，你可以使用`join()`字符串方法来仅打印元组中的字符串：

```
In [57]: print(' '.join(names))
Harry Ron Hermione
```

在这个例子中，我们使用一个空格（`' '`）将元组中的每个元素连接起来。你也可以使用其他字符来连接元素，比如换行转义序列（`\n`）：

```
In [58]: print('\n'.join(names))
Harry
Ron
Hermione
```

`join()`方法仅适用于由字符串组成的序列。要处理混合数据类型，需要包含`map()`内置函数：

```
In [59]: tup = 'Steve', 5, 'a', 5

In [60]: print(' '.join(map(str, tup)))
Steve 5 a 5
```

你还可以使用展开运算符（`*`）来高效且美观地打印元组：

```
In [61]: print(*tup, sep='\n')
Steve
5
a
5
```

Splat 将元组作为输入，并将其展开为函数调用中的位置参数。最后一个参数是用于打印时元素之间的分隔符。默认分隔符是空格（`sep=' '`）。

**测试你的知识**

1. 对于`tup = (1, 2, 3)`，运行这段代码会发生什么：`tup[3]`？

2. 如果`test = ('a', '!')`，运行`min(test)`的结果是什么？

3. 使用索引在`tup = ('Rust', 'R', 'Go', 'Julia'), ('Python')`中单独提取字母"y"。

4. 以下哪些是元组的特性？

   a. 固定长度

   b. 有序值

   c. 内容不可更改

   d. 仅包含整数、浮点数和字符串

5. 创建一个包含以下五项的"实地考察"元组：遮阳帽、地质锤、手持放大镜、登山靴和太阳镜。然后，编写代码从元组中移除遮阳帽（因为我不戴那个！）。

## 列表

列表是一种可变长度、可迭代、可变、有序的值序列。它们看起来像元组，但用方括号而不是圆括号括起来：

```
['K. L. Putney', 'M. B. Clark', 'S. B. Vaughan']
```

因为列表是可变的，你可以随意更改它们的值。你可以添加元素、修改元素和删除元素。除此之外，列表与元组类似。它们可以容纳多种数据类型，包括混合类型。你可以对它们进行索引、切片、连接、嵌套、使用内置函数等操作。列表是 Python 中真正的工作主力，你会一直使用它们。

**注意**

`列表`是可以被视为值的对象。也就是说，它们可以存储在变量中并传递给函数。如果你听到"列表值"这个术语，要知道它指的是整个列表，而不是其中的某个值。

### 创建列表

要创建列表，将一个值或多个逗号分隔的值用方括号（`[]`）括起来：

```
In [62]: dna_bases = ['adenosine', 'guanine', 'cytosine', 'thymidine']

In [63]: dna_bases
Out[63]: ['adenosine', 'guanine', 'cytosine', 'thymidine']
```

因为列表是可变的，你可以从一个空列表开始。例如，你可能会设置一个空列表，以便在程序稍后保存用户输入。方法如下：

```
In [64]: empty_list = []
```

你还可以使用内置的`list()`函数将其他数据类型（如元组和字符串）转换为列表：

```
In [65]: my_tuple = 1, 2, 3

In [66]: my_tuple
Out[66]: (1, 2, 3)

In [67]: my_list = list(my_tuple)

In [68]: my_list
Out[68]: [1, 2, 3]
```

**注意**

因为"`list`"是一个函数的名称，永远不要将其用作变量名。

### 列表操作

因为列表是可变的，你可以对它们做比元组更多的事情，而且它们带有更多的内置功能。表 9-3 总结了列表的方法。你需要将斜体名称替换为你自己的名称。此外，你还可以将表 9-2 中的`len()`、`min()`和`max()`内置函数用于列表。

**表 9-3：** 内置列表方法

| **方法** | **描述** | **示例** |
| --- | --- | --- |
| `append()` | 在列表末尾添加单个元素 | `list_name.append(item)` |
| `extend()` | 在列表末尾添加可迭代元素 | `list_name.extend(iterable)` |
| `insert()` | 在给定索引 (i) 之前插入元素 | `list_name.insert(i, item)` |
| `remove()` | 从列表中移除第一个值等于 item 的元素 | `list_name.remove(item)` |
| `pop()` | 移除并返回给定索引处的元素 | `list_name.pop(index)` |
| `clear()` | 移除列表中的所有元素 | `list_name.clear()` |
| `index()` | 返回第一个值等于 item 的元素的索引 | `list_name.index(item)` |
| `count()` | 返回元素在列表中出现的次数 | `list_name.count(item)` |
| `sort()` | 原地排序列表元素 | `list_name.sort()` |
| `reverse()` | 原地反转列表元素 | `list_name.reverse()` |
| `copy()` | 返回列表的浅拷贝 | `list_name.copy()` |

列表方法的工作方式与你在第 7 章中学到的字符串方法不同。字符串方法执行任务后会返回一个新字符串，而列表方法通常会修改列表并返回`None`。例如，要对列表进行排序，你应该使用`list_name.sort()`，而不是`list_name = list_name.sort()`。

**注意**

所有用于打印元组的方法也适用于列表，因此请参阅第 228 页的"打印元组"。

#### 向列表添加元素

`append` 方法允许你在列表末尾添加一个元素。

```
In [69]: patroni = ['stag', 'otter', 'dog']

In [70]: patroni.append('doe')

In [71]: patroni
Out[71]: ['stag', 'otter', 'dog', 'doe']
```

要向列表末尾添加`多个`元素，这些元素需要以可迭代的形式存在。让我们尝试向`patroni`列表中添加一只苍鹭和一只野兔：

```
In [72]: patroni.extend('heron', 'hare')
Traceback (most recent call last):

File ″C:\Users\hanna\AppData\Local\Temp/ipykernel_24452/4246633803.py″, line 1, in <module>
patroni.extend('heron', 'hare')

TypeError: extend() takes exactly one argument (2 given)
```

你得到了一个`TypeError`，因为`extend()`方法需要一个参数（括号中的内容），而不是两个。现在，尝试传递一个名称元组给它：

```
In [73]: extra_patroni = 'heron', 'hare'

In [74]: patroni.extend(extra_patroni)

In [75]: patroni
Out[75]: ['cat', 'stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

成功！`append()`和`extend()`在遍历值并将其中一些添加到列表时，或者在添加函数返回的值时都非常有用。

#### 在列表中插入值

如果你需要在列表的特定位置插入元素，而不仅仅是在末尾，使用`insert()`方法并`传递`给它（在括号中添加）你想要放置元素之前的索引，然后是元素，用逗号分隔。例如，要在`patroni`列表的开头添加一个元素，使用索引`0`：

```
In [76]: patroni.insert(0, 'cat')

In [77]: patroni
Out[77]: ['cat', 'stag', otter, dog, 'doe']
```

`insert()`方法会移动每个元素的索引以容纳新元素。然而，这在计算上是昂贵的，应尽可能避免。

#### 从列表中移除元素


 
如果你想从列表中的任意位置移除一个元素，可以使用 `pop()` 方法。我们来移除 cat 守护神。因为 `pop()` 在移除元素的同时会返回该元素，所以我们还可以对其进行利用，比如将其赋值给一个变量，不过这是可选的。让我们来看一下：

```
In [78]: Umbridge_patronus = patroni.pop(0)

In [79]: Umbridge_patronus
Out[79]: 'cat'
In [80]: patroni
Out[80]: ['stag', 'otter', 'dog', 'doe', 'heron', 'hare']
```

我们现在有了一个保存字符串 `cat` 的新变量，而 `patroni` 列表中不再包含该元素。

如果你不指定索引，`pop()` 会移除列表中的最后一个元素。

另一种移除元素的方法是使用 `del` 运算符，它是 "delete" 的缩写。只需向其传递索引即可：

```
In [81]: names = ['Harry', 'Ron', 'Hermione', 'Ginny']

In [82]: del names[1]

In [83]: names
Out[83]: ['Harry', 'Hermione', 'Ginny']
```

`del` 运算符也支持切片：

```
In [84]: del names[:2]

In [85]: names
Out[85]: ['Ginny']
```

你还可以通过在 `remove()` 方法中指定元素名称来移除它：

```
In [86]: my_list = ['a', 'b', 'c', 'a', 'b', 'c']

In [87]: my_list.remove('a')

In [88]: my_list
Out[88]: ['b', 'c', 'a', 'b', 'c']
```

注意，只有第一个出现的 `'a'` 被移除了。此外，如果指定的元素在列表中不存在，Python 会引发 `ValueError`。

## 更改列表中元素的值

你可以通过索引来更改列表中元素的值。让我们将 hare 守护神改为 wolf：

```
In [89]: patroni[5] = 'wolf'

In [90]: patroni
Out[90]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']
```

因为 hare 位于列表末尾，我们也可以使用内置的 `len()` 函数来找到列表的末尾，并使用其返回值：

```
In [91]: patroni[len(patroni) - 1] = 'wolf'
```

你需要将列表长度减一，因为 Python 中的迭代和索引从 0 开始，所以最后一个索引总是比列表长度小一。

## 查找列表中元素的索引

与 `remove()` 方法类似，`index()` 方法会返回列表中指定元素第一次出现的从零开始的索引。如果元素不存在，它也会引发 `ValueError`。让我们获取 `dog` 在 `patroni` 列表中的索引：

```
In [92]: patroni

Out[92]: ['stag', 'otter', 'dog', 'doe', 'heron', 'wolf']

In [93]: patroni.index('dog')
Out[93]: 2
```

你还可以在列表上使用切片表示法，将搜索限制在特定的子序列中。只需在元素名称后添加可选的起始和结束参数即可。然而，返回的索引仍然是相对于整个序列的开头计算的：

```
In [94]: patroni.index('dog', 2, 5)
Out[94]: 2
```

在这个例子中，`index()` 方法查看了索引 2 到 5 之间的元素（从 `dog` 到 `wolf`）。

`count()` 方法返回一个元素在列表中出现的次数：

```
In [95]: my_list.count('b')
Out[95]: 2
```

## 对列表中的值进行排序

`sort()` 方法就地排序列表，可以按字母顺序或数字顺序。例如：

```
In [96]: letters = ['c', 'a', 'c', 'b', 'd']

In [97]: letters.sort()

In [98]: letters
Out[98]: ['a', 'b', 'c', 'c', 'd']
```

然而，计算机非常字面化，事情可能不会按计划进行。注意如果你尝试对包含不同大小写字母的列表进行字母排序时会发生什么：

```
In [99]: letters_mixed_case = ['C', 'a', 'c', 'B', 'd']

In [100]: letters_mixed_case.sort()

In [101]: letters_mixed_case
Out[101]: ['B', 'C', 'a', 'c', 'd']
```

Python 的默认做法是将大写字母放在小写字母之前。所以，这个混合大小写的例子按照 Python 的标准是正确的，但可能不是你期望或想要的结果。为了强制 Python 进行同类比较，你可以使用可选的 `key` 参数，在排序前将所有字符串转换为小写：

```
In [102]: letters_mixed_case.sort(key=str.lower)

In [103]: letters_mixed_case
Out[103]: ['a', 'B', 'C', 'c', 'd']
```

`sort()` 方法还有第二个可选参数，用于反转列表中元素的顺序：

```
In [104]: letters_mixed_case.sort(reverse=True)

In [105]: letters_mixed_case
Out[105]: ['d', 'c', 'a', 'C', 'B']
```

你可以向 `sort()` 传递一个排序键，让它知道你想按哪个参数排序。在这个例子中，我们使用 `len` 排序键根据字符串的长度进行排序：

```
In [106]: my_list = ['longest', 'long', 'longer']

In [107]: my_list.sort(key=len)

In [108]: my_list
Out[108]: ['long', 'longer', 'longest']
```

你甚至可以编写并传递一个自定义函数给 `sort()` 来进行更复杂的排序。要了解更多信息，请访问 [`docs.python.org/3/howto/sorting.html`](https://docs.python.org/3/howto/sorting.html) 上的排序教程。

## 复制的奇特案例

复制列表的行为揭示了 Python 语言中最大的"陷阱"之一。给自己倒杯咖啡，因为这可能是你今天学到的最重要的事情。

还记得变量名是对对象的引用，而不是对象本身吗？同样，当你使用赋值语句复制对象时，你只复制了对该对象的引用。当这种行为与可变对象结合时，可能会导致混乱。

让我们将一个列表赋值给另一个列表，这看似是一件简单的事情：

```
In [109]: my_patroni = ['cat', 'hare', 'doe']

In [110]: your_patroni = my_patroni

In [111]: your_patroni
Out[111]: ['cat', 'hare', 'doe']
```

你可能认为 `my_patroni` 和 `your_patroni` 是包含相同值的独立列表，但它们不是。每个名称都指向内存中的同一个对象。你可以通过检查它们的标识来确认这一点：

```
In [112]: id(my_patroni), id(your_patroni)
Out[112]: (2181240760640, 2181240760640)
```

它们是同一个对象。所以，如果你修改其中一个，另一个也会被修改：

```
In [113]: my_patroni[0] = 'stag'

In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

更改 `my_patroni` 中的第一个元素也改变了 `your_patroni` 中的同一个元素。这种行为可能让你整晚都在找 bug。

要正确复制一个可变对象，比如列表，可以使用 `copy()` 方法：

```
In [116]: my_patroni = ['cat', 'hare', 'doe']

In [117]: your_patroni = my_patroni.copy()

In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

或者，你可以使用切片表示法从头到尾复制整个列表：

```
In [119]: your_patroni = my_patroni[:]
```

无论使用哪种方法，每个列表对象都有独立的标识：

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (2181240443968, 2181240620288)
```

这很好，但我们还没完。切片和 `copy()` 方法执行的是浅拷贝。这意味着如果列表包含嵌套列表，`copy()` 只会复制对内部嵌套列表的引用。让我们看一个例子：

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]

In [122]: your_patroni = my_patroni.copy()

In [123]: id(my_patroni), id(your_patroni)
Out[123]: (2181240513024, 2181240710976)
```

正如预期的那样，这两个列表有不同的标识，意味着它们是不同的对象。现在让我们检查索引 0 处第一个嵌套列表的标识：

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (2181240520640, 2181240520640)
```

这个内部列表在两个列表中是同一个对象。为了证明这一点，将这个列表中的第一个元素改为 `wolf`。记住，第一个索引引用第一个嵌套列表，第二个索引引用该列表中的第一个元素。

```
In [125]: my_patroni[0][0] = 'wolf'

In [126]: my_patroni
Out[126]: [['wolf', 'hare'], ['doe', 'stag']]

In [127]: your_patroni
Out[127]: [['wolf', 'hare'], ['doe', 'stag']]
```

同样，在一个列表中更改元素也会改变另一个列表中的相同元素。注意，这种行为只延伸到嵌套列表。如果你向 `my_patroni` 列表追加一个新元素，它不会影响 `your_patroni`：


 
 ```
In [128]: my_patroni.append('Manx cat')

In [129]: my_patroni
Out[129]: [['wolf', 'hare'], ['doe', 'stag'], 'Manx cat']

In [130]: your_patroni
Out[130]: [['wolf', 'hare'], ['doe', 'stag']]
```

为了避免这种行为，你应该导入内置的 `copy` 模块，并使用其 `deepcopy()` 方法：

```
In [131]: import copy

In [132]: their_patroni = copy.deepcopy(your_patroni)

In [133]: their_patroni
Out[133]: [['wolf', 'hare'], ['doe', 'stag']]

In [134]: id(your_patroni[0]), id(their_patroni[0])
Out[134]: (2181240520640, 2181240818368)
```

现在，嵌套列表是独立的对象，你已经创建了原始列表的真正副本。不再有"量子纠缠"和"幽灵般的超距作用"了。

虽然代码运行速度会略有下降，但 `deepcopy()` 可以确保你复制了所有内部对象引用。这包括列表中每一层级的所有可变对象，从而避免那些可能花费你更多时间去查找和修正的 bug。

### 检查成员资格

你可以使用 `in` 和 `not in` 关键字来检查某个元素是否存在于列表中。这些方法也适用于其他容器数据类型，如下所示：

```
In [135]: my_patroni = ['cat', 'hare', 'doe']

In [136]: 'hare' in my_patroni
Out[137]: True

In [138]: 'wolf' in my_patroni
Out[138]: False
```

然而，对于大型列表不建议这样做。在列表中检查成员资格的计算成本很高，因此速度较慢。Python 必须遍历列表中的每个值来执行此操作，而在其他集合数据类型（如集合和字典）中，它可以使用非常快速的哈希表，从而显著提升性能。为此，你可以轻松地将列表转换为集合，我们将在本章后面进行介绍。

**检验你的知识**

6. 创建一个名为 `patroni` 的空列表，然后一次性向其中添加 tiger、shark 和 weasel。

7. 删除前面 `patroni` 列表中的所有元素。

8. 哪种方式不能正确地将 "shrew" 添加到 `patroni` 列表中？

a. `patroni.append('shrew')`

b. `patroni += ['shrew']`

c. `patroni = patroni + 'shrew'`

d. `patroni = patroni + ['shrew']`

9. 为什么不应该使用 `patroni += 'shrew'`？

a. 你会引发 `TypeError: can only concatenate list (not "str") to list`

b. 增强运算符仅适用于字符串和数学表达式

c. "shrew" 中的每个字母都会成为列表中的独立元素

d. 没人会用鼩鼱作为守护神

10. J.K. 罗琳个人的守护神是：

a. 马恩岛猫

b. 杰克罗素梗

c. 苍鹭

d. 蜂鸟

## 集合

*集合（set）* 是一种可变的、无序的、可迭代的*唯一*元素集合（不允许重复）。集合的设计与其数学对应物类似，因此支持并集、交集和差集等操作。集合看起来像元组和列表，只不过它们用花括号括起来：

```
{'K. L. Putney', 'M. B. Clark', 'S. B. Vaughan'}
```

集合基于一种称为*哈希表*的数据结构，这使得在其中添加和搜索元素非常快速（我们在第 90 页的"调试器窗格"中介绍过这种数据结构）。对哈希表的深入讨论超出了本书的范围，但简单来说，哈希是一个将键或字符串转换为更短的固定长度值的过程，这些值更容易查找，并存储在哈希表中以便快速检索。

除了在进行成员资格测试时明显快于元组和列表之外，集合还可以让你通过将这些数据类型转换为集合来高效地去除重复值。另一方面，集合在迭代时稍慢，并且占用更多内存。而且由于集合是无序的，你无法像元组和列表那样使用索引来访问元素。

### 创建集合

集合由一系列用逗号分隔的值组成，并用花括号（`{}`）括起来：

```
In [139]: a_set = {1, 2, 3}

In [140]: a_set
Out[140]: {1, 2, 3}
```

你也可以使用内置的 `set()` 函数来复制集合：

```
In [141]: new_set = set(a_set)

In [142]: new_set
Out[142]: {1, 2, 3}
```

`set()` 函数还可以将其他数据类型转换为集合：

```
In [143]: a_string = ('Hello, World!')

In [144]: a_set = set(a_string)

In [145]: a_set
Out[145]: {' ', '!**bold**', ',', 'H', 'W', 'd', 'e', 'l', 'o', 'r'}
```

这段代码将字符串 `a_string` 转换成了集合。注意，字符串中的每个字符现在都是集合中的独立元素，重复项已被移除，且元素是无序的。

顺便一提，要创建空集合必须使用 `set()`，而不能用 `{}`，因为后者会创建一个空字典，这是我们在下一节将要介绍的数据结构。

**注意**

*由于 `set` 是函数名，你不应将其用作变量名。*

集合中的元素必须是*可哈希的*，这意味着它们必须是不可变的。因为 Python 会对集合中的每个元素进行哈希并存储哈希值，如果你就地修改某个元素，它会再次被哈希，新的哈希值会被存储在哈希表中的不同位置。这可能导致冲突和元素丢失，使集合无法正常工作。

整数、浮点数和字符串是不可变的，由不可变元素组成的元组也是不可变的。你可以使用 `hash()` 函数检查 Python 中的对象是否可哈希：

```
In [146]: hash('astrolabe')
Out[146]: -4570350835965251752
```

由于字符串 `'astrolabe'` 是不可变的，它被分配了一个哈希值。然而，如果你尝试对可变的列表这样做，就会引发 `TypeError`。

要在集合中使用可变序列，你必须先将其转换为元组。在这个例子中，我们在将列表赋值给集合的同时将其转换为元组：

```
In [147]: my_set = {tuple(['a', 'list'])}

In [148]: my_set
Out[148]: {('a', 'list')}
```

这仅在元组不包含可变元素（如列表）时才有效：

```
In [149]: a_tuple = (1, 2, 3, ['Hello, World!'])

In [150]: my_set = set(a_tuple)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_3856/1713377465.py", line 1, in <module>
    my_set = set(a_tuple)

TypeError: unhashable type: 'list'
```

如果你的元组中包含列表，你也需要将它们转换为元组。

由于集合使用哈希表，它们比元组和列表占用更多内存。在控制台中输入以下代码来查看差异：

```
In [151]: import sys  # 导入系统模块。

In [152]: a_list = list(range(10_000))

In [153]: a_tuple = tuple(a_list)

In [154]: a_set = set(a_list)

In [155]: sys.getsizeof(a_list)
Out[155]: 87616

In [156]: sys.getsizeof(a_tuple)
Out[156]: 80040

In [157]: sys.getsizeof(a_set)
Out[157]: 524504
```

包含 10,000 个元素的集合占用的内存大约是列表的六倍，是同等大小元组的 6.5 倍。

### 集合的操作

表 9-4 列出了一些常用的集合方法。你应该用你自己的变量名替换用*斜体*显示的变量名。除了这些方法之外，你还可以对集合使用许多 Python 内置函数，如 `min()`、`max()` 和 `len()`。

**表 9-4：** 有用的内置集合方法

| 方法 | 运算符语法 | 描述 |
| --- | --- | --- |
| `set1.add(item)` |  | 向集合中添加元素 |
| `set1.clear()` |  | 重置为空集合 |
| `set1.copy()` |  | 返回集合的浅拷贝 |
| `set1.difference(set2)` | `set1 - set2` | 返回不共有的元素 |
| `set1.difference_update(set2)` | `set1 -= set2` | 将 set1 设置为不在 set2 中的元素 |
| `set1.discard(item)` |  | 从集合中移除指定元素 |
| `set1.intersection(set2)` | `set1 & set2` | 返回两个集合共有的元素 |
| `set1.intersection_update(set2)` | `set1 &= set2` | 将 set1 设置为交集元素 |
| `set1.isdisjoint(set2)` |  | 如果没有共有元素则返回 True |
| `set1.issubset(set2)` | `set1 <= set2` | 如果 set2 包含 set1 则返回 True |
| `set1.issuperset(set2)` | `set1 >= set2` | 如果 set1 包含 set2 则返回 True |


 
 | `set_name.pop()` |  | 从集合中移除任意元素 |

| `set_name.remove(item)` |  | 从集合中移除指定项 |

| `set1.symmetric_difference(set2)` | `set1 ^ set2` | 返回 set1 和 set2 中不共有的项 |

| `set1.symmetric_difference_update(set2)` | `set1 ^= set2` | 将 set1 设置为不共有的项 |

| `set1.union(set2)` | `set1 &#124; set2` | 返回两者中所有不重复的项 |

| `set1.update(set2)` | `set1 &#124;= set2` | 将 set1 设置为 set1 和 set2 的不重复项 |

运算符语法列表示可以与某些方法一起使用的简写语法。这些显然不如完整的方法名称可读。

集合非常适合用于不能包含重复项且需要与其他数据集进行比较的数据集。假设你正在研究两个农场池塘中的动物群。为了方便起见，我们将数据集设得较短，但请想象它是一个更长的列表（并使用恰当的分类学命名）：

```
In [158]: pond1 = {'catfish', 'bullfrog', 'snail', 'planaria', 'turtle'}

In [159]: pond2 = {'bullfrog', 'crayfish', 'snail', 'leech', 'planaria'}
```

接下来，向 `pond1` 中添加一条雀鳝：

```
In [160]: pond1.add('gar')

In [161]: pond1
Out[161]: {'bullfrog', 'catfish', 'gar', 'planaria', 'turtle', 'snail'}
```

如果你尝试向 `pond1` 中再添加一条雀鳝，一切看起来都会正常工作，但集合中仍然只会有一条雀鳝记录，因为不允许存在重复项。

### 查找两个集合的差异

假设你已经完成调查，每个集合中的动物太多，无法直观比较。没关系；你可以使用 `difference()` 方法来查看每个池塘独有的动物。图 9-2 使用维恩图来演示此方法返回的内容。

![Image](img/09fig02.jpg)

*图 9-2：`difference()` 集合方法*

将此方法应用于我们的池塘集合，得到以下结果：

```
In [162]: pond1_unique_animals = pond1.difference(pond2)

In [163]: pond1_unique_animals
Out[163]: {'catfish', 'gar', 'turtle'}

In [164]: pond2_unique_animals = pond2.difference(pond1)

In [165]: pond2_unique_animals
Out[165]: {'crayfish', 'leech'}
```

因为不存在没有乌龟的池塘，这些结果表明你需要再去 `pond2` 进行一次野外考察。

### 查找两个集合中的重复项

要查看两个池塘中共同的动物，请使用 `intersection()` 方法，如图 9-3 所述。

![Image](img/09fig03.jpg)

*图 9-3：`intersection()` 集合方法*

将此方法应用于我们的池塘数据，得到以下结果：

```
In [166]: pond_common_animals = pond1.intersection(pond2)

In [167]: pond_common_animals
Out[167]: {'bullfrog', 'planaria', 'snail'}
```

你只需要对 `pond1` 执行此操作，因为 `pond2.intersection(pond1)` 会得到相同的结果。

### 合并集合

现在，假设你采样了一个大湖，发现的动物种类比小池塘更多：

```
In [168]: lake1 = {′bream′, ′planaria′, ′mussel′, ′catfish′, ′gar′, ′snail′, ′crayfish′,
′turtle′, ′bullfrog′, ′cottonmouth′, ′leech′, ′alligator′}
```

你想知道这个湖泊环境是否 behaves like a big pond that includes the same animals plus a few more. 要确定这一点，首先必须使用 `union()` 方法将池塘中的动物合并为一个集合，如图 9-4 所示。

![Image](img/09fig04.jpg)

*图 9-4：`union()` 集合方法*

```
In [170]: pond_animals = pond1.union(pond2)

In [171]: print(pond_animals)
{'planaria', 'catfish', 'gar', 'snail', 'crayfish', 'turtle', 'bullfrog', 'leech'}
```

**注意**

*你可以使用以下语法一次合并多个集合：`set1.union(set2, set3, set4...)`*

### 判断一个集合是否为另一个集合的超集

如果 `lake1` 集合包含 `pond_animals` 集合中的所有动物，则它被认为是*超集*。图 9-5 展示了超集和子集的工作原理。

![Image](img/09fig05.jpg)

*图 9-5：`issuperset()` 和 `issubset()` 集合方法*

如果你对湖泊集合运行 `issuperset()`，它将返回 `True`，表明所有池塘动物都存在于湖泊中：

```
In [172]: lake1.issuperset(pond_animals)
Out[172]: True
```

## 创建冻结集合

内置的 `frozenset()` 函数接受一个可迭代对象作为输入，并使其不可变。生成的"冻结集合"是一个集合，其元素无法添加、移除或修改。

冻结集合主要用作字典键（必须是不可变的）或其他集合中的元素，因为集合不能插入到集合中。冻结集合比集合"更安全"，因为在代码后期不会有意外更改冻结集合中元素的风险。

要创建冻结集合，请向该函数传递一个可迭代对象，例如另一个集合：

```
In [173]: a_set = {1, 2, 3}

In [174]: a_frozenset = frozenset(a_set)

In [175]: a_frozenset
Out[175]: frozenset({1, 2, 3})
```

你可以在冻结集合上使用与集合相同的函数和方法，只要它们不会更改冻结集合。数学集合运算如交集、差集和并集都可以在冻结集合上正常工作。

**测试你的知识**

11. 为什么不应该对集合使用 `count()`？

12. 要获取 `set1` 和 `set2` 中的所有元素但不包括两者共有的元素，应该使用以下哪一项？

a. `set1.difference(set2)`

b. `set1.intersection(set2)`

c. `set1.symmetric_difference(set2)`

d. `set1.issubset(set2)`

13. 判断正误：创建空集合的最佳方式是使用 `set()` 函数。

14. 哪个方法不能在冻结集合上使用？

a. `frozenset1.union(frozenset2)`

b. `len(frozenset1)`

c. `frozenset1.pop()`

d. `frozenset1.copy()`

## 字典

*字典*（dict）数据类型的全称是 dictionary，是一种有序的、可迭代的、可变的值集合，通过*键*而非数字进行索引。键几乎可以是任何数据类型，并映射到一个或多个值。字典被认为是用于存储和访问数据的最重要的 Python 结构。

字典看起来与元组、列表和集合不同，因为它具有键值对。但和集合一样，它由花括号包围：

```
{'a_key': 'a_value', 'another_key': 'another_value'}
```

键具有与集合中元素相同的属性：它们必须是唯一的且不可变的，因为它们会被哈希处理。事实上，集合只是没有对应值的字典键的集合。而且和集合一样，由于使用了哈希处理过程，字典会占用更多内存。

字典键就像语言词典中的单词，而值则代表该单词的定义。键可以是多个对象（如单词对），只要这些多个对象是不可变的（可以使用元组但不能使用列表）。

另一方面，值可以是可变对象。而且就像语言词典中的单词可以有多个定义一样，多个值映射到单个键也是可以的。

由于字典将一件事与另一件事相关联或映射，它们往往用于集合中的项带有标签的情况。你可以将它们用作简单的数据库，其数据具有键值关系，例如学生姓名和学生 ID。

### 创建字典

字典由花括号（`{}`）括起来的逗号分隔的键值对组成。键值对由冒号分隔，如下所示：

```
{'hello': 'hola', 'goodbye': 'adios'}
```

冒号的使用将字典与同样使用花括号的集合区分开来。

现在让我们创建一个字典，将一些字母映射到它们对应的摩尔斯电码符号：

```
In [176]: morse = {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}

In [177]: morse
Out[177]: {'e': '.', 'h': '....', 'l': '.-..', 'o': '---', 's': '...'}
```

如你所见，字典保留了键值对的*插入*顺序。这主要影响查看字典时的可读性，你在输入数据时应考虑到这一点。


 
现在，使用这个摩斯电码字典，你可以遍历一个单词并将其翻译成摩斯电码：

```
In [178]: for letter in 'hello':
    ...:      print(morse[letter])
....
.
.-..
.-..
---
```

注意字典的键是区分大小写的，所以下面的代码会引发`KeyError`：

```
In [179]: morse['S']
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_6456/1793354668.py", line 1, in <module>
morse['S']

KeyError: 'S'
```

如果你要遍历字典中的字母，可以通过将字母转换为小写来避免这个错误，作为键索引的一部分，如下所示：

```
In [180]: for letter in 'SOS':
    ...:       print(morse[letter.lower()])
...
---
...
```

你也可以使用内置的`dict()`函数来创建字典。这样做的好处是可以使用关键字参数作为键，从而减少输入单引号的次数：

```
In [181]: frank_sez = dict(bread='good', fire='bad')

In [182]: frank_sez
Out[182]: {'bread': 'good', 'fire': 'bad'}
```

**注意**

因为`dict`是一个函数的名称，所以你不应该将其用作变量名。

### 将两个序列组合成字典

你可以将两个序列（如元组或列表）配对成字典。当然，这些序列应该包含相同数量的项，并且应该适当排序，以便一个列表中的索引 5 与第二个列表中的索引 5 配对。下面是一个将英语单词翻译成西班牙语单词的例子。`zip()`内置函数通过映射相似索引将两个列表逐项配对：

```
In [183]: english = ['then', 'but', 'cold']

In [184]: spanish = ['entonces', 'pero', ['frio', 'fria']]

In [185]: translation = {}

In [186]: for key, value in zip(english, spanish):
    ...: translation[key] = value

In [187]: translation
Out[187]: 
{'then': 'entonces',
'but': 'pero',
'cold': ['frio', 'fria']}
```

因为西班牙语中"冷"这个词既有阳性形式也有阴性形式，所以两种形式存储在一个嵌套列表中（为了节省内存，你也可以使用元组）。你可以使用标准的列表索引来访问列表中的项：

```
In [188]: translation['cold'][0]
Out[188]: 'frio'
```

当然，你会希望阳性形式或阴性形式在嵌套列表中始终排在第一位，这样你总是使用相同的索引来获取它。或者，你可以嵌套一个字典来指定阳性（`m`）和阴性（`f`）：

```
In [189]: english = ['then', 'but', 'cold']

In [190]: spanish = ['entonces', 'pero', {'m': 'frio', 'f': 'fria'}]

In [191]: translation = {}

In [192]: for key, value in zip(english, spanish):
    ...:      translation[key] = value

In [193]: translation['cold']['f']
Out[193]: 'fria'

In [194]: translation['cold']['m']
Out[194]: 'frio'
```

通过使用字典，你不需要将翻译映射到任意索引，而且你的代码更易读且更不容易出错。如果你想更简洁一些，可以使用以下方式构建翻译字典：`translation = dict(zip(english, spanish))`。

### 创建空字典和空值

要创建一个空字典，使用花括号：

```
In [195]: empty_dict = {}
```

值也可以是空的。这对于设置占位键很有用，你将在稍后为其赋值，比如当你加载一个新列表或用户提供一些输入时。下面是一个例子：

```
In [196]: empty_dict['color'] = None

In [197]: empty_dict['weight'] = ''

In [198]: empty_dict
Out[198]: {'color': None, 'weight': ''}
```

### 字典的操作

表 9-5 总结了一些字典方法。你需要用你自己的名称替换斜体中的名称。此外，你还可以将许多内置函数（如`len()`、`min()`和`max()`）与字典一起使用。

**表 9-5：** 内置字典方法

| **方法** | **描述** | **示例** |
| --- | --- | --- |
| `clear()` | 移除所有字典元素 | `dict_name.clear()` |
| `copy()` | 返回字典的副本 | `dict_name.copy()` |
| `fromkeys()` | 返回一个具有指定键和值的字典 | `dict_name = dict.fromkeys(key_tuple, value)` |
| `get()` | 返回指定键的值 | `dict_name.get(key)` |
| `items()` | 返回所有键值对的元组 | `dict_name.items()` |
| `keys()` | 返回字典键的列表 | `dict_name.keys()` |
| `pop()` | 移除指定键的元素 | `dict_name.pop(key)` |
| `popitem()` | 移除最后插入的键值对 | `dict_name.popitem()` |
| `setdefault()` | 如果没有键则插入指定的键和值，否则如果键存在则返回值 | `dict_name.setdefault(key, value)` |
| `update()` | 使用指定的键值更新字典 | `dict_name.update({key: value})` |
| `values()` | 返回字典中值的列表 | `dict_name.values()` |

**注意**

虽然你可以更改映射到键的值，但没有字典方法允许你向现有键添加值。要做到这一点，你需要导入并使用`collections`第三方模块。我们将在第 11 章中介绍`collections`和其他有用的模块。

#### 获取字典的内容

`keys()`、`values()`和`items()`方法分别以名为`dict_keys`、`dict_values`和`dict_items()`的类列表数据类型返回字典的内容。你可以遍历（循环）这些结构，但除此之外它们的行为不像真正的列表。它们的工作原理如下：

```
In [199]: chems = dict(HCl='acid', NaOH='base', HNO3='acid')

In [200]: chems.keys()
Out[200]: dict_keys(['HCl', 'NaOH', 'HNO3'])

In [201]: chems.values()
Out[201]: dict_values(['acid', 'base', 'acid'])

In [202]: chems.items()
Out[202]: dict_items([('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')])
```

如果你想将此输出用作列表，可以使用`list()`函数进行转换：

```
In [203]: chems_keys = list(chems.keys())
In [204]: chems_keys
Out[204]: ['HCl', 'NaOH', 'HNO3']
```

当与`items()`一起使用时，这会返回一个键值对元组的列表：

```
In [205]: list(chems.items())
Out[205]: [('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')]
```

#### 获取字典键的值

如你所见，如果你只想获取字典中某个键的值，你可以像使用列表索引一样使用该键，如下所示：

```
In [206]: chems['HCl']
Out[206]: 'acid'
```

这很好用，直到你请求一个不存在的键，此时 Python 会引发`KeyError`。为了避免这种情况，使用`get()`方法，它允许你为不存在的键提供默认值：

```
In [207]: chems.get('KOH', 'unknown')
Out[207]: 'unknown'
```

传递给`get()`方法的第二个参数（`'unknown'`）是默认返回值。现在，当你请求一个缺失的键（如氢氧化钾）时，该方法返回`'unknown'`。

你还可以使用`in`关键字检查键是否存在：

```
In [208]: 'NaOH' in chems
Out[208]: True
```

#### 向字典添加键值对

要向字典添加键值对，你可以使用索引方法（参见第`In [196]:`行）或使用`update()`方法：

```
In [209]: chems.update({'KOH': 'base'})

In [210]: chems
Out[210]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

要添加多个键值对，用逗号分隔它们：

```
In [211]: chems.update({'KOH': 'base', 'Ca(OH)2': 'base'})
```

#### 合并字典

你也可以使用`update()`将一个字典添加到另一个字典中，但更简洁的方法是使用`**`运算符。让我们将三个字典链式组合起来，创建第四个字典：

```
In [212]: d1 = dict(Harry='good', Draco='bad')

In [213]: d2 = dict(Hermione='good', Tom='bad')

In [214]: d3 = dict(Ron='good', Dolores='bad')

In [215]: d4 = {**d1, **d2, **d3}

In [216]: d4
Out[216]: 
{'Harry': 'good',
'Draco': 'bad',
'Hermione': 'good',
'Tom': 'bad',
'Ron': 'good',
'Dolores': 'bad'}
```


 
 ### 从字典中删除键值对

要删除一个键值对，将键传递给 `pop()` 方法：

```
In [217]: chems.pop('Ca(OH)2')
Out[217]: 'base'

In [218]: chems
Out[218]: {'HCl': 'acid', 'NaOH': 'base', 'HNO3': 'acid', 'KOH': 'base'}
```

注意，该方法会返回值，因此你可以在弹出时将其赋值给一个变量：

```
In [219]: val = chems.pop('KOH')

In [220]: val
Out[220]: 'base'
```

你也可以使用 `del` 关键字来删除元素；例如，`del chems['KHO']`。

### 为键创建默认值

`setdefault()` 方法让你检查一个键是否存在，如果不存在则为该键设置一个值。否则，它会返回该键的值。下面是一个示例：

```
In [221]: solar_system = {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3}

In [222]: solar_system.setdefault('Mars', 4)
Out[222]: 4

In [223]: solar_system
Out[223]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

因为键 `'Mars'` 不存在，所以该方法添加了它以及它在太阳系中的顺序 `4`。但如果你尝试更改一个已存在的键，比如 `'Earth'`，该方法只会返回它的值，不做任何更改：

```
In [224]: solar_system.setdefault('Earth', 42)
Out[224]: 3

In [225]: solar_system
Out[225]: {'Sol': 0, 'Mercury': 1, 'Venus': 2, 'Earth': 3, 'Mars': 4}
```

假设你想统计辉瑞（Pfizer）、莫德纳（Moderna）和强生（Johnson & Johnson）这三家公司在 2021 年与冠状病毒相关的文章中被提及的次数。你计划将这些计数存储在一个字典中。`fromkeys()` 方法可以帮助你设置这个字典，用相同的初始值填充键。默认值是 `None`，但在这种情况下，使用 `0`。你需要以元组的形式传递键，后跟一个值：

```
In [226]: companies = ('Pfizer', 'Moderna', 'Johnson & Johnson')

In [227]: company_counts = dict.fromkeys(companies, 0)

In [228]: company_counts
Out[228]: {'Pfizer': 0, 'Moderna': 0, 'Johnson & Johnson': 0}
```

### 执行反向查找

字典经过优化，可以高效地查找给定键的值或多个值。但有时你可能想查找与给定值对应的所有键（比如查找与电话号码关联的姓名）。没有内置功能来执行"反向查找"，因此你需要定义一个函数来完成这项任务。让我们来看一下：

```
In [229]: def lookup_keys(d, v):
     ...:      keys = []
     ...:      for k in d:
     ...:           if d[k] == v:
     ...:                keys.append(k)
     ...:      return keys
```

我们还没有讲过函数，所以让我解释一下。我们使用 `def` 关键字定义了一个名为 `lookup_keys` 的函数，它有两个参数：`d`（表示字典）和 `v`（表示值）。当你按下 `ENTER` 时，Python 会自动缩进四个空格，这表示你在函数内部工作。因为同一个值可能与多个键相关联，所以我们创建了一个名为 `keys` 的空列表来保存值。接下来，我们遍历字典中的键，如果键的值与指定的值（`v`）匹配，就将其追加到列表中。循环结束后，我们使用 `return` 关键字返回列表，这结束了函数并使列表可以被程序的其他部分访问。

让我们使用上一节的 `solar_system` 字典来测试这个函数。在括号中传入字典的名称和 `3`，表示第三颗行星：

```
In [230]: lookup_keys(solar_system, 3)
Out[230]: ['Earth']
```

正如你所料，反向查找比正向查找运行得更慢。

### 打印字典

如果你使用 `print()` 函数打印字典，你会得到用于构建字典的所有大括号、引号和逗号。为了解决这个问题，你可以使用"美化打印"技术。

如果你在网上搜索"pretty print a Python dictionary"，你会找到许多方法，比如 `pprint()`，它们比内置的 `print()` 函数产生更可读的输出。让我们在这里看看其中一种方法，`json.dumps()` 方法。

`json.dumps()` 方法将 Python 对象转换为 JSON 字符串。这反过来将字典格式化为美观的 JSON 格式。该方法接受三个用于美化打印的参数：字典名称、一个布尔值（`True` 或 `False`）表示是否对键进行排序，以及缩进的空格数。

在下面的示例中，我们导入 `json`，创建一个字典（`d`），然后分别使用 `print()` 函数和 `json.dumps()` 打印它，以便比较：

```
In [231]: import json

In [232]: letter_order = dict(z=26, c=3, a=1, b=2, g=7, t=20)

In [233]: print(letter_order)
{'z': 26, 'c': 3, 'a': 1, 'b': 2, 'g': 7, 't': 20}

In [234]: print(json.dumps(letter_order, sort_keys=False, indent=4))
{
     "z": 26,
     "c": 3,
     "a": 1,
     "b": 2,
     "g": 7,
     "t": 20
}
```

JSON 输出比 `print()` 返回的水平布局更容易理解。然而，它只适用于 JSON 支持的数据类型，这意味着嵌入式集合和函数会失败。

虽然我们有点超前了，但值得注意的是，你可以使用 `for` 循环、内置的 `sorted()` 函数和 `print()` 来遍历、排序和打印字典。你甚至可以用 f-string 来"美化"它，就像这个例子：

```
In [235]: for k in sorted(letter_order):
     ...:      print(f'{k}: {letter_order[k]}')
a: 1
b: 2
c: 3
g: 7
t: 20
z: 26
```

你可以在 `print` 命令中第一个单引号后添加空格或制表符（`\t`），使输出缩进类似于 `json.dumps()` 方法。试试看。

## 测试你的知识

15. 你会用什么来初始化一个所有值都为空的字典？

    a. `setdefault()` 方法

    b. `fromkeys()` 方法

    c. `update()` 方法

    d. 内置的 `zip()` 函数

16. 关于字典的哪个陈述是*错误*的？

    a. 成员搜索非常快。

    b. 字典经过优化，可以查找给定值的键或多个键。

    c. 你可以使用 `pprint()` 模块美化打印字典。

    d. 字典比列表更占用内存。

17. 创建一个笑话字典，将铺垫映射到笑点。这里有几个让你开始："你听说绑架案了吗？他睡了三个小时。""我组建了一个叫'999 兆字节'的乐队。""你永远都接不到演出。""我听说你不得不射杀你的狗。他疯了吗？""他对此不太高兴！"

18. 在 `contacts['Nix', 'Goaty'] = 'goatynix@gmail.com'` 中，方括号里是什么数据类型？

    a. 字符串

    b. 列表

    c. 元组

    d. 集合

## 小结

在本章中，你学习了 Python 中用于处理集合的四种数据类型。元组是一种不可变的序列类型，它按定义的顺序保存由整数索引的对象集合。列表是一种可变的序列类型，它按定义的顺序保存由整数索引的对象集合。集合是一种可变的集合类型，它保存无序的唯一对象集合。字典是一种可变的映射类型，它保存唯一对象（键）的有序集合，这些键映射到关联的对象（值）。

这些内置数据结构各有用途，也有各自独特的行为。元组内存效率高，是保持对象"安全"的好地方，因为它们创建后不可更改。列表由于是可变的，灵活且适用于许多工作，尽管成员搜索较慢。集合可用于从数据集中高效删除重复项，提供非常快速的成员搜索，并让你执行数学集合操作，如并集和交集。字典也提供快速的成员搜索，让你轻松地为标记数据建立关联数据库。如果你不确定某种数据类型会如何表现，请花时间先在交互式控制台中测试它，然后再将其纳入你的代码。


 
还有很多内容需要学习。`Comprehensions`（推导式）将在下一章介绍，它提供了创建列表、集合和字典的快捷方法。可导入的模块，例如 `collections` 和 `itertools`，提供了用于处理容器数据类型的有用工具。我们将在第 11 章中介绍这些内容。然后，在第 12 章中，我们将学习如何将外部数据集加载到列表、集合等中，而不是逐条输入。现在，是时候学习`流程控制`了。

# 10 流程控制

![image](img/common.jpg)

到目前为止，我们一直专注于程序的组成部分，例如表达式、变量和数据类型。我们已经将其中一些组合成了简单的可执行指令，但这些指令大多是线性的；换句话说，它们是按照编写的顺序执行的。更复杂的程序将包含分支指令，这些指令会跳过整个代码段、跳回开头或在多个选项中进行选择。要处理这些情况，你需要一种控制代码流程的方法。

`执行流程`指的是程序中语句运行的顺序。执行从代码的顶部开始，即第一条语句，然后按顺序读取语句。但这种顺序不一定是从上到下的。事实上，大多数程序中的流程就像繁忙十字路口的汽车一样改变方向。

`流程控制语句`赋予 Python 决定接下来执行哪些指令的能力。你可以将这些语句视为流程图中表示需要做出决策才能继续前进的菱形形状（图 10-1）。

![Image](img/10fig01.jpg)

*图 10-1：菱形形状代表流程图中的决策*

该流程图评估 number 变量是否大于或等于 3。由此产生的决策导致代码选择一条路径或另一条路径，这一过程称为`分支`。

在本章中，我们将讨论 `if`、`else`、`elif`、`while`、`for`、`break` 和 `continue` 流程控制语句和子句。我们还将探讨监控流程执行以及处理可能发生的任何异常的方法。

## if 语句

`if` 语句是一种条件语句，或称为关系语句。所有控制语句，包括 `if` 语句，都以冒号（`:`）结尾，后面跟着一个缩进的代码块。只有当 `if` 语句的条件为 `True` 时，这个缩进的子句才会执行。否则，该子句将被跳过。

例如，以下代码片段检查 42 是否小于 2。只有当条件测试为 `True` 时，它才会打印一条消息：

```
In [1]: if 42 < 2:
    ...:      print("That's crazy!")
In [2]:
```

所有 `if` 语句都必须表达一个`条件`，即一个要么为真要么为假的表达式。本例使用了比较运算符（`<`）来表达条件。另一种选择是使用布尔值（在第 8 章中介绍）。

如果你运行这段代码，你应该会注意到什么都没有发生。这是因为该语句的评估结果为 `False`。这没关系，但在大多数情况下，你会希望显式处理 `False` 结果，哪怕只是为了明确没有遗漏代码。

你可以通过添加一个 `else` 子句来实现这一点，该子句在 `if` 语句不执行时运行。图 10-1 中的菱形代表一个 `if-else` 语句，其工作原理如下：

```
In [3]: number = 2

In [4]: if number <= 3:
   ...:      print(number)
   ...: else:
   ...:      print('Out of range.')
2
```

`else` 子句代表图 10-1 中的 `False` 分支。如果 `if` 语句中的条件未满足，它将打印字符串 `'Out of range.'`

### 代码块的使用

`if` 语句和 `else` 子句正下方的代码行是缩进的。缩进代码告诉 Python 解释器，一组语句属于特定的`代码块`。这些代码块作为一个单元执行，当缩进级别减少回零或与包含块相同的级别时结束。

大多数编程语言使用特定的语法来构建其代码，例如用于标记代码块的花括号（`{}`）和用于结束行的分号（`;`）。Python 使用空白字符，因为它在视觉上更容易理解，如图 10-2 所示，该图展示了前面的 `if` 语句。

![Image](img/10fig02.jpg)

*图 10-2：代码块示例*

第一行末尾的冒号让 Python 知道一个新的代码块即将到来。该代码块中的每一行都必须缩进相同的量。在图中，代码块 1 是在 `if` 语句条件为 `True` 时运行的代码。

下面的 `else` 子句返回到之前的缩进级别。`else` 后面的冒号表示另一个代码块的开始（如果 `if` 语句条件为 `False` 时运行的代码块，即代码块 2），这也必须缩进。

我们一直在处理单一层次的缩进，但代码块可以包含更深层次的缩进，或称为`嵌套`的代码块。在以下示例中，`In [7]` 行之后的每一行输入都代表一个新的代码块：

```
In [5]: genus = 'rattus'

In [6]: species = 'norvegicus'

In [7]: if genus == 'rattus':
    ...:      if species == 'norvegicus':
    ...:           print('The common brown rat.')
The common brown rat.
```

如果你在缩进代码时犯了错误，不用担心，Python 会告诉你的。根据错误发生的位置（例如在函数外部或内部），它会引发 `SyntaxError` 或 `IndentationError`。

**注意**

*根据 PEP8 风格指南（[`pep8.org/#indentation/`](https://pep8.org/#indentation/)），每个缩进级别应使用四个空格，并且优先使用空格而非制表符。默认情况下，Spyder 文本编辑器将一个制表符转换为四个空格，因此可以减少你的重复性劳损风险。你可以在 Tools ▸ Preferences ▸ Editor ▸ Source Code ▸ Indentation characters 下找到此选项。*

### 使用 else 和 elif 子句

`if` 语句还有另一个可选子句，称为 `elif`（"else-if" 的缩写），当 `if` 语句评估为 `False` 时，它会测试另一个条件。`elif` 子句允许你检查多个表达式是否为 `True`，并在其中一个条件评估为 `True` 时立即执行一个代码块。然后你可以使用 `else` 子句作为最终的"兜底"子句，在之前的所有条件都不满足时运行。

让我们使用 `elif` 和 `else` 来比较一个变量，该变量代表核反应堆的核心温度（摄氏度），以及几种可能的响应：

```
In [8]: core = 300

In [9]: if core < 200:
    ...:      print("Core is shut down")
    ...: elif 200 <= core < 300:
    ...:      print("Core is below optimum")
    ...: elif core == 300:
    ...:      print("Core is at optimum")
    ...: elif 300 < core < 1800:
    ...:      print("Core is above optimum")
    ...: else:
    ...:      print("Meltdown! Run for your life!")
Core is at optimum
```

代码首先将最佳运行温度 300° 摄氏度赋值给 `core` 变量。接下来，`if` 语句测试温度是否低于 200°。如果是，则应关闭核心，因此打印一条相应的消息。接下来，一系列 `elif` 子句检查其他结果，例如核心温度恰好为 300°，并打印适当的响应。最后，如果所有前面的条件都评估为 `False`，则执行 `else` 子句。这将捕获大于或等于 1800 的 ` ear` 值。用 `else` 子句结束 `if` 语句块可以确保至少执行一个子句，你不会得到空白的响应。


 
使用 `else` 子句时，你需要非常小心，确保代码能正确处理所有可能的取值范围。例如，以下代码打印了熔毁警告，尽管核心温度只有 200°。看看你能不能找出问题所在：

```
In [10]: core = 200

In [11]: if core < 200:
    ...:      print("Core is shutdown")
    ...: elif 200 < core < 300:
    ...:      print("Core is below optimum")
    ...: elif core == 300:
    ...:      print("Core is at optimum")
    ...: elif 300 < core < 1800:
    ...:      print("Core is above optimum")
    ...: else:
    ...:      print("Meltdown! Run your life!")
Meltdown! Run your life!
```

因为这段代码没有显式处理核心值恰好为 200 的情况，所以它被归入 `else` 子句进行评估，导致了错误的信息和不必要的恐慌。

还要确保只有一个条件求值为 `True`。使用 `elif` 的一个优点是，如果某个条件求值为 `True`，程序会立即执行对应的代码块并退出该语句。这很高效，但如果多个 `elif` 条件都求值为 `True`，只有与第一个 `True` 条件相关联的代码块会执行。

为了说明这一点，下面是一段写得不好的代码，它使用 `elif` 来递增多个条件有重叠的计数变量：

```
In [12]: dogs = ('poodle', 'bulldog', 'husky')

In [13]: cats = ('persian', 'siamese', 'burmese')

In [14]: popular_breeds = ('poodle', 'persian', 'siamese')

In [15]: dog_count = 0

In [16]: cat_count = 0

In [17]: popular_breeds_count = 0

In [18]: animal = 'poodle'

In [19]: if animal in dogs:
    ...:      dog_count += 1
    ...: elif animal in cats:
    ...:      cat_count += 1
    ...: elif animal in popular_breeds:
    ...:      popular_breeds_count += 1

In [20]: dog_count
Out[20]: 1

In [21]: cat_count
Out[21]: 0

In [22]: popular_breeds_count
Out[22]: 0
```

这段代码首先为犬种、猫种以及合并后的热门品种分配元组。然后为每个类别分配计数变量，之后将一个贵宾犬品种赋值给 `animal` 变量。

接下来，一系列条件语句对 `animal` 变量进行评估。如果它在 `dogs` 元组中，`dog_count` 变量加 1。否则，如果它在 `cats` 元组中，`cat_count` 变量加 1，然后，如果它只在 `popular_breeds` 元组中，`popular_breeds_count` 加 1。

当你运行代码并检查计数时，它们是不正确的。尽管 "poodle" 同时存在于 `dogs` 和 `popular_breeds` 元组中，但只有 `dog_count` 变量被更新了。因为第一个 `elif` 子句求值为 `True`，`if` 语句立即终止，热门品种的评估从未执行。

## 使用三元表达式

为了方便，Python 允许你将 `if-else` 代码块合并为一个称为三元表达式的单一表达式，其语法如下：

```
true expression if condition else false expression
```

下面是一个例子：

```
In [23]: core = 1801

In [24]: 'Run for your lives!' if core >= 1800 else 'So far so good!'
Out[24]: 'Run for your lives!'
```

三元表达式让你能够以牺牲可读性为代价编写简洁的代码。它们只应在条件和表达式简单明了时使用。

## 使用布尔运算符

为了进一步帮助你进行比较，Python 提供了 `and`、`or` 和 `not` 运算符。这三个运算符比较布尔值并求值为一个布尔值。

布尔运算符的可能结果可以用真值表表示，我们在表 10-1 中展示。

**表 10-1：** `and`/`or` 运算符的真值表

| 表达式 | 求值结果 |
| --- | --- |
| `True` and `True` | `True` |
| `True` and `False` | `False` |
| `False` and `True` | `False` |
| `False` and `False` | `False` |
| `True` or `True` | `True` |
| `True` or `False` | `True` |
| `False` or `True` | `True` |
| `False` or `False` | `False` |

如你所见，`and` 运算符只有在两个布尔值都为 `True` 时才将表达式求值为 `True`。`or` 运算符在任一布尔值为 `True` 时求值为 `True`。例如，你可以说你早餐吃了 "cereal"（麦片），如果你吃了玉米片或葡萄干麦麸，但你不能说吃了 "bacon and eggs"（培根和鸡蛋），除非你同时有培根和鸡蛋。

`not` 运算符作用于*一个*表达式或布尔值，并求值为相反的布尔值。例如：

```
In [25]: not False
Out[25]: True
```

借助 `and`、`or` 和 `not`，你可以构建更复杂的比较来控制代码的执行流程。在控制台中尝试几个例子：

```
In [26]: 'a' == 'a' and 10 > 2
Out[26]: True

In [27]: (10 > 2) and (42 > 2) and ('a' == 'b')
Out[27]: False

In [28]: (10 < 2) or ('a' != 'b')
Out[28]: True
```

Python 会从左到右对每个表达式求值，直到得到一个单一的布尔值。然后它将这些布尔值归约为一个单一值，即 `True` 或 `False`。运算顺序如下：

数学运算符 → 比较运算符 → `not` 运算符 → `and` 运算符 → `or` 运算符

使用布尔运算符，你可以在 `if` 语句中比较多个变量。下面是一个例子，根据腿的数量和发出的声音来区分动物：

```
In [29]: legs = 4

In [30]: sound = 'bark'

In [31]: if legs == 4 and sound == 'bark':
    ...:      print('a dog')
    ...: elif legs == 4 and sound == 'meow':
    ...:      print('a cat')
a dog
```

在前面的例子中，`if` 语句执行需要两个条件都为 `True`。在下面的例子中，只需要其中一个条件为 `True`：

```
In [32]: today = 'Sunday'

In [33]: if today in ('Saturday', 'Sunday'):
    ...:      print('Enjoy your weekend!')
Enjoy your weekend!
```

如果 `today` 是周六或周日，你就到了周末，`print()` 函数被调用。

注意，使用 `if` 语句语法时很容易出错。以下代码看起来合乎逻辑，但无论 `today` 变量的值是什么，它都会求值为 `True`：

```
In [34]: today = 'Saturday'

In [35]: if today == 'Saturday' or 'Sunday':
    ...:      print('Enjoy your weekend!')
Enjoy your weekend!
```

## 循环

循环允许重复执行缩进在关键字下的某些步骤。重复持续直到满足某个条件，这使得循环很像 `if` 语句，但它们可以运行多次。

Python 使用 `while` 和 `for` 关键字来实现循环。它们分别对应条件控制循环和集合控制循环。

`while` 关键字加上一个条件构成 `while` 语句。这些语句用于重复执行代码块，直到给定条件求值为 `False`。此时，程序中紧接在循环之后的行被执行。语法如下：

```
while some condition is True:
   do something
```

`for` 关键字用于重复执行代码块固定次数，或遍历一系列项目。基本语法如下：

```
for something in something:
  do something
```

当 `for` 循环的项目耗尽时，其底层条件变为 `False`，循环结束，并将控制权返回给 `for` 循环代码块下方的第一行代码。

### while 语句

`while` 语句测试一个条件并反复执行代码块，直到条件为 `False`（图 10-3）或你用 `break` 语句显式结束循环（稍后详述）。事实上，`while` 循环可以永远运行下去。

![Image](img/10fig03.jpg)

*图 10-3：通用 while 循环的流程图*


 
 `while` 循环在达到某个目标之前执行某些操作时非常有用。例如，你可以模拟鹿群的数量增长，直到数量达到目标值，此时模拟循环可以停止并记录详细信息，比如达到目标所需的时间或成年鹿的平均体重。

一个简单得多的例子是密码验证。在下面的代码中，我们给用户一定次数的机会来输入正确的值。

```
In [36]: password = ''

In [37]: count = 0

In [38]: ➊ while password != 'Python':
    ...:        password = input("Enter your password: ")
    ...:        count += 1
    ...:    ➋ if count > 3:
    ...:           print("No more tries.")
    ...:           break
```

在这个例子中，我们首先创建一个空的 `password` 变量，并将 `count` 变量设置为 `0`。然后我们使用 `while` 关键字开始一个循环 ➊。如果 `password` 不等于 "Python"，缩进的 `while` 子句将提示用户输入密码。然后它将 `count` 变量增加 `1`，并使用 `if` 语句检查是否已超过允许的次数 ➋。如果判断结果为 `True`，则告知用户已超过允许的尝试次数，`break` 关键字结束循环。如果 `count` 小于或等于 `3`，循环将继续提示用户输入密码。如果用户输入了正确的密码，循环将悄然结束。

图 10-4 用流程图记录了这个循环。注意 `while` 和 `if` 条件都用菱形标记。这是因为它们代表决策点。

![Image](img/10fig04.jpg)

*图 10-4：密码 while 循环的流程图标题*

循环的每次执行称为一次*迭代*。`while` 循环可以*无限*迭代，因为循环次数在开始时没有明确指定。`while` 循环可以运行一百万次，也可以在第一次迭代后结束，这取决于其条件是否满足。

**注意**

*如果你的程序陷入无限循环，可以使用 CTRL-C 停止程序并退出。*

**测试你的知识**

1. 每个新的代码块应该缩进 _____ 个空格。

2. 判断正误：`or` 运算符仅在*两个*布尔值都为 `True` 时才将表达式求值为 `True`。

3. 编写一个永不结束的 `while` 循环，然后使用 CTRL-C 停止它。

4. 哪些值可以用来表示 `False`？

a. `0`

b. `0.0`

c. `F`

d. 以上所有

5. 要构成 Pig Latin（儿童黑话），取一个以辅音开头的英语单词，将辅音移到末尾，然后在后面加上 "ay"。如果单词以元音开头，只需在末尾加上 "way"。使用 Spyder 文本编辑器编写一个程序，接受一个单词作为输入，并使用索引和切片返回其 Pig Latin 等价形式。让程序持续运行，直到用户决定退出。

### for 语句

`for` 语句让你可以执行固定次数的循环。这个次数通常使用内置的 `range()` 函数来指定。这个内存高效的函数返回一个等差数列，从 `0`（默认）开始，到指定的终点之前结束。`range()` 函数的语法如下：

```
range(start, stop, step)
```

`start` 和 `step` 参数是可选的。如果省略，`start` 参数默认为 `0`，`step` 默认为 `1`。

下面是一个例子，`for` 循环使用 `range()` 打印五个数字：

```
In [39]: for i in range(5):
    ...:      print(i)
0
1
2
3
4
```

注意 `5` 没有包含在输出中。这是因为函数读取到 `stop` 值为止，但不包含它。`for` 语句下方的块是缩进的，与 `while` 循环一样。

下面是使用 `range()` 中所有三个参数（`start`、`stop`、`step`）的例子，打印从 `1` 到 `6` 的每隔一个数字：

```
In [40]: for i in range(1, 6, 2):
    ...:      print(i)
1
3
5
```

注意前面代码中的 `i` 是在一定范围内迭代时按惯例使用的。任何合法的变量名（如 `num` 或 `number`）都可以。如果你使用 linter 检查代码，则首选下划线（`_`）；其他名称有时会触发未使用变量警告。

你可以将 `range()` 与 `len()` 函数结合使用，以获取任意大小序列的终点。下面是一个例子：

```
In [41]: my_list = ['a', 'b', 'c', 'd', 'e']

In [42]: for i in range(len(my_list)):
    ...:      print(my_list[i])
a
b
c
d
e
```

这段代码首先将一个列表赋值给 –



 
 `continue` 关键字会立即将控制权返回到循环的开头，跳过其下方的任何循环子句。例如，下面的示例使用 `while` 循环来验证用户的用户名和密码。在 Jupyter Qt 控制台中输入代码，然后使用 `SHIFT-ENTER` 运行它：

```
In [50]: while True:
    ...:      name = input('Enter your username: ')
    ...:      if name != 'Alice':
    ...:        ➊ continue
    ...:   ➋ pwd = input('Enter your password: ')
    ...:      if pwd == 'Star_Lord':
    ...:        ➌ break
    ...:      else:
    ...:           print('That password is incorrect')
```

当然，第一步是获取正确的用户名。如果第一个 `if` 语句的条件求值为 `True`（用户名 `not` "Alice"），`continue` 语句会中断循环并重新启动序列 ➊。如果用户名通过了测试，`continue` 语句被跳过，系统会提示用户输入密码 ➋。如果他们输入了正确的值，`break` 语句会结束循环 ➌。否则，他们会收到错误提示，然后循环重新开始。

### `pass` 语句

你可以使用 `pass` 关键字来构建"空"循环，即不执行任何操作的代码块。这些关键字用作未来代码的占位符，或者标记你故意省略某些内容的地方。以这个片段为例，我们选择不打印 Python 中的 `h`：

```
In [51]: word = 'Python'
In [52]: count = 0
In [53]: while count < len(word):
    ...:      if count < 3:
    ...:           print(word[count])
    ...:   ➊ elif count == 3:
    ...:           pass
    ...:      else:
    ...:           print(word[count])
    ...:      count += 1
P
y
t
o
n
```

这段代码将 `"Python"` 赋值给 `word` 变量，将 `0` 赋值给 `count` 变量。当 `count` 值小于 `word` 的长度时，循环会打印 `word` 中当前 `count` 值索引位置的每个字符。然而，如果 `count` 等于 `3`，它会使用 `pass` 关键字继续循环而不执行任何操作。

你也可以通过只打印 `count < 3` 和 `count > 3` 来实现相同的效果，但事后看来，这可能被视为索引错误（参见前面核心温度示例中的 `In [10]-[11]` 行）。通过包含对 `h` 的引用并使用 `pass` ➊，可以清楚地表明你知道自己在做什么。你基本上是在说："我知道这个索引位置有一个字母，我是故意不打印它的。"

## 用推导式替换循环

在 Python 中，*推导式（comprehension）* 是一种从现有序列构建新序列（如列表、集合或字典）的方法。例如，你可能想要创建一个新列表，其中包含另一个列表中各数字的对数。作为标准 `for` 循环的替代方案，推导式更快、更优雅、更简洁。

推导式的缺点是你无法在循环中嵌入 `print()` 函数来帮助你跟踪正在发生的事情。当使用复杂表达式时，它们也可能相当难以阅读，但对于简单表达式，它们是无与伦比的。Python 支持列表、字典、集合以及我们将在下一章讨论的一种结构：生成器的推导式。

### 列表推导式

要使用*列表推导式*创建新列表，请将推导式表达式放在方括号中。要使用条件从现有可迭代对象中选择项目，请使用以下语法：

```
new_list = [item for item in iterable if item satisfies condition]
```

如果你想在将这些项目添加到新列表之前修改它们，或生成新项目，请使用以下语法：

```
new_list = [expression for item in iterable if condition]
```

例如，下面这个示例接受一个字符串，遍历它，将每个字母大写，然后将大写字母追加到新列表中：

```
In [54]: word = 'Python'

In [55]: letters = [letter.upper() for letter in word]

In [56]: letters
Out[56]: ['P', 'Y', 'T', 'H', 'O', 'N']
```

在这里，我们将一个字符串赋值给 `word` 变量，然后使用列表推导式 `[letter.upper() for letter in word]` 创建了 `letters` 列表。注意语法有点倒装，因为循环变量（`letter`）在定义之前就出现了。

下面的示例从 `"Python"` 中提取大写的 `"P"`。注意你可以在推导式中使用 `if` 语句：

```
In [57]: cap = [letter.upper() for letter in word if letter.isupper()]

In [58]: cap
Out[58]: ['P']
```

`In [57]` 行中的单行列表推导式等价于使用标准 `for` 循环的以下代码：

```
In [59]: cap = []

In [60]: for letter in word:
    ...:      if letter.isupper():
    ...:           cap.append(letter)
```

在这种情况下，列表推导式为你节省了三行代码。

你还可以使用嵌套 `for` 循环创建列表推导式，如下所示：

```
In [61]: first = ['Python is']

In [62]: last = ['fun', 'easy', 'neat']

In [63]: print([f + ' ' + l for f in first for l in last])
['Python is fun', 'Python is easy', 'Python is neat']
```

你可以在 [`docs.python.org/3/tutorial/datastructures.html`](https://docs.python.org/3/tutorial/datastructures.html) 查看更多列表推导式的示例。

### 字典推导式

*字典推导式*与列表推导式类似，只是它们使用键值（`k`, `v`）对代替项目，用大括号括起来，并返回字典而不是列表。

你可以在现有字典上使用字典推导式，在这种情况下，你可以根据某些条件从现有字典中选择键值（`k`, `v`）对，或者根据条件对键和/或值使用表达式。一般语法是：

```
new_dict = {k:v for (k, v) in dictionary if k, v satisfy condition}
```

或者：

```
new_dict = {k-expr:v-expr for (k, v) in dictionary if condition}
```

当在另一种类型的可迭代对象（如列表）上使用字典推导式时，你可以选择和/或更改可迭代对象中的现有项目，使其作为新字典中的键值对。语法有所不同，但看起来像这样：

```
new_dict = {item:item-expr for item in iterable if condition}
```

注意，表达式可以修改用于键、值或两者的项目。

下面是一个示例，我们从列表中提取偶数并将它们映射到其平方：

```
In [64]: inputs = [1, 2, 3, 4, 5, 6]

In [65]: new_dict = {item:item**2 for item in inputs if item % 2 == 0}

In [66]: new_dict
Out[66]: {2: 4, 4: 16, 6: 36}
```

在这里，我们将两个元组（`mineral` 和 `hardness` 变量）压缩在一起，创建莫氏著名矿物硬度标度的一部分：

```
In [67]: mineral = 'talc', 'gypsum', 'calcite'

In [68]: hardness = 1, 2, 3

In [69]: mohs = {m: h for (m, h) in zip(mineral, hardness)}

In [70]: mohs
Out[70]: {'talc': 1, 'gypsum': 2, 'calcite': 3}
```

注意，你也可以通过调用内置的 `dict()` 函数来生成 `mohs` 字典，如下所示：

```
In [71]: mohs = dict(zip(mineral, hardness))
```

### 集合推导式

*集合推导式*用大括号括起来，返回无序集合。你可以使用以下语法从可迭代对象中*选择*现有项目：

```
new_set = {item for item in iterable if item satisfies condition}
```

或者，你可以通过应用基于条件的表达式来修改项目或派生新项目，然后再将项目添加到新集合中：

```
new_set = {expression for item in iterable if condition}
```

下面是一个示例，返回字符串中的所有唯一字符，因为集合不允许重复值（这与 `set()` 函数相同）：

```
In [72]: pond_animals = ['turtle', 'duck', 'frog', 'turtle', 'snail', 'duck']

In [73]: unique_animals = {animal for animal in pond_animals}

In [74]: unique_animals
Out[74]: {'duck', 'frog', 'snail', 'turtle'}
```

在这里，我们使用表达式来计算单词长度：

```
In [75]: unique_word_lengths = {len(word) for word in pond_animals}

In [76]: unique_word_lengths
Out[76]: {4, 5, 6}
```


 
 ### 异常处理

当 Python 在执行过程中遇到错误时，就会发生*异常*。这会导致 Python "抛出异常"并生成一个代表错误的 Python 对象。如果不立即处理，异常会导致程序终止并显示错误消息。

幸运的是，异常可以被"捕获"并通过流程控制来处理。这让你有机会修复问题、重试、提供更友好的错误消息，或者抑制错误。

## 使用 `try` 和 `except`

Python 提供了带有 `except` 子句的 `try` 语句来帮助你处理异常。`try` 语句让你隔离可能包含错误并导致程序崩溃的代码。如果代码中包含错误，`except` 子句将通过提供仅在抛出异常时才执行的代码来处理它。

最简单的异常处理仅仅是防止你的程序突然崩溃。它会显示一个警告和（希望是）一条有用的消息。下面是一个旨在处理用户错误输入的示例：

```
In [77]: try:
    ...:      age = int(input("Enter your age in years: "))
    ...: except:
    ...:      print("Please start again and enter a whole number.")

Enter your age in years: Harry
Please start again and enter a whole number.
```

在这个示例中，`age` 值被转换为整数，因为我们希望 `age` 是以年为单位的整数。但用户输入了字母（`Harry`），这抛出了 `ValueError` 异常，因为字母无法转换为整数。然而，你看不到这个错误消息，因为我们使用 `try` 语句捕获了异常，它确实如其名所示。它尝试隔离执行代码，让我们在程序崩溃前有机会做些什么。在这里，我们向用户打印了一条消息，使程序能够相对优雅地结束。

在大多数情况下，你希望指定要处理的异常类型，而不是像前面的代码片段那样捕获所有内置异常。你可以在 第 183 页 的 表 7-4 中找到异常类型的列表。你也可以在控制台中创建你要查找的错误，并从生成的 Traceback 消息中读取异常名称。

让我们重写前面的代码片段来捕获 `ValueError`。只需在 `except` 后面放置正确的异常名称，如下所示：

```
In [78]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError:
    ...:     print("Please start again and enter a whole number.")
```

你也可以通过在 `except` 后面用括号将它们作为元组放置来捕获多种异常类型：

```
In [79]: except (ValueError, TypeError):
```

如果你想对每种错误类型使用不同的消息或采取不同的操作，只需在 `try` 语句中使用多个堆叠的 `except` 子句，格式如下：

```
try:
   something...
except ValueError:
   do something...
except TypeError:
   do something else...
```

你也可以将 Python 的错误消息整合到你自己的定制版本中。异常有*参数*，这是来自 Python 的官方消息，描述发生了什么。你可以通过在异常类型后指定一个变量，前面加上关键字 `as` 来使用参数。下面是一个示例：

```
In [80]: try:
     ...:     age = int(input("Enter your age in years: "))
     ...: except ValueError as e:
     ...:      print(e)
     ...:      print("Please start again and enter a whole number.")

Enter your age in years: Steve
invalid literal for int() with base 10: "Steve"
Please start again and enter a whole number.
```

现在你拥有了两个世界的最佳结合：Python 精确但技术性的解释，以及对非程序员更友好的说明。

最后，你可以在所有 `except` 子句的末尾添加一个 `else` 子句。这让你可以在 `try` 块的其他地方没有抛出异常时执行某些操作，比如确认操作成功：

```
In [81]: try:
    ...:     age = int(input("Enter your age in years: "))
    ...: except ValueError as e:
    ...:     print(f'\n{e}')
    ...:     print("Please start again and enter a whole number.")
    ...: else:
    ...:     print(f"You entered an age of {age} years")

Enter your age in years: 42
You entered an age of 42 years
```

## 使用 `raise` 关键字强制抛出异常

Python 的 `raise` 关键字允许你在条件发生时强制抛出指定的异常。你可以用它来抛出内置错误类型或你自己的自定义错误。它对于验证输入特别有用，比如强制使用最大值，或者当你处理正数时处理负数的输入。

要了解如何创建你自己的自定义错误，在 Spyder 的文本编辑器中输入并保存为任意你喜欢的名称：

```
word = input("Enter Harry's last name: ")
if word.lower()!= 'potter':
    raise Exception('I was looking for Potter!')
```

在这里，你接受用户输入的姓名，将其转换为小写，并与 `"potter"` 进行比较。如果姓名不匹配，你使用 `raise` 关键字并调用 `Exception` 类，向它传递一条自定义消息。

现在，运行该文件并在提示时输入 `"Houdini"`。你应该会在控制台中看到如下的一般输出（为简洁起见已截断）：

```
Enter Harry's last name: Houdini
Traceback (most recent call last):

--snip--

  File "C:/Users/hanna/file_play/junk.py", line 1, in <module>
    raise Exception('I was looking for Potter!')

Exception: I was looking for Potter!
```

要强制 Python 抛出其内置异常之一，用内置异常类的名称（参见 表 7-4）替换你之前使用的 `Exception` 类。在这个示例中，我们抛出 Python 内置的 `TypeError` 异常：

```
number = 'Steve'
if isinstance(number, int):
    pass
else:
    raise TypeError("Only integers are accepted.")
```

你可以在 [`docs.python.org/3/tutorial/errors.html`](https://docs.python.org/3/tutorial/errors.html) 阅读更多关于 `raise` 的内容。

## 忽略错误

如果你想在循环中忽略错误怎么办？例如，假设你已经使用 Python 的 `None` 关键字在数据集中定义了缺失或空样本值（`data`）：

```
In [82]: data = [24, 42, 5, 26, None, 101]
```

你不想将这个占位符从数据集中移除，因为它包含有价值的信息。它让你知道数据集不完整以及缺失数据的位置。但如果你尝试遍历数据并对它进行某些操作，比如将每个值除以 2，`None` 值会抛出 `TypeError` 并使程序崩溃：

```
In [83]: for sample in data:
    ...:     print(f'{sample / 2}')
12.0
21.0
2.5
13.0
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_5140/163932511.py", line 2, in <module>
print(f'{sample / 2}')

TypeError: unsupported operand type(s) for /: 'NoneType' and 'int'
```

我们可以结合多种流程控制元素来处理这个缺失数据。在这里，我们在 `for` 循环中使用带有 `except` 子句的 `try` 语句：

```
In [84]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:     except TypeError:
    ...:         print("missing data")
12.0
21.0
2.5
13.0
missing data
50.5
```

现在，循环运行完成并标记出数据缺失的位置。

然而，如果你想完全跳过缺失数据呢？例如，你想将输出传递给其他数学运算，而 `"missing data"` 值会造成干扰？在这种情况下，使用 `continue` 语句，如下所示：

```
In [85]: for sample in data:
    ...:     try:
    ...:         x = sample / 2
    ...:         print(x)
    ...:      except TypeError:
    ...:         continue
12.0
21.0
2.5
13.0
50.5
```


 
 现在循环会将缺失值视为不存在，因为当遇到该值时会继续执行循环。请记住，`continue` 会立即将控制权返回到循环的开头。

## 使用日志追踪执行过程

要控制程序的流程，你需要知道它在关键位置返回了什么。跟踪这一点的一种方法是使用 `print()` 函数。这让你可以打印输出、变量的数据类型，或者关于重要步骤的其他有用信息。

`print()` 函数对小程序很有效，但如果你只是用它来把控代码质量，它可能会带来代价。为了清理代码和输出，你可能需要稍后返回并删除所有包含 `print()` 的行，或者将它们注释掉（在行首放置 `#`），使它们不会运行。

对于大型程序，更好的选择是使用 `logging` 模块。该模块是 Python 自带的标准库的一部分，它可以提供关于你的程序在你选择的任何位置正在做什么的定制报告。五个 `logging levels`（日志级别）让你可以按重要性对消息进行分类。这些列在 表 10-3 中。

**表 10-3：** Python 的日志级别

| 级别 | 函数 | 描述 |
| --- | --- | --- |
| DEBUG | `logging.debug()` | 用于诊断问题的详细信息 |
| INFO | `logging.info()` | 确认事物按预期工作 |
| WARNING | `logging.warning()` | 意外事件或工作代码中潜在的未来问题 |
| ERROR | `logging.error()` | 错误阻止代码按预期运行 |
| CRITICAL | `logging.critical()` | 可能导致程序停止的严重错误 |

需要记录日志的大型程序很难在控制台中编写，因此在 Spyder 的文本编辑器中输入以下示例，并将其保存为类似 `logging.py` 的名称。此代码使用日志来检查元音计数程序是否正常工作：

```
import logging
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
word = 'scarecrow'
VOWELS = 'aeiouy'
num_vowels = 0

for letter in word:
    if letter in VOWELS:
        num_vowels += 1
    logging.debug('letter & vowel count = %s-%s', letter, num_vowels)
```

保存文件并按 `F5`（或点击 `Run` 按钮）执行代码。你应该会看到以下大致输出：

```
In [86]: runfile(′C:/Users/hanna/.spyder-py3/temp.py′, wdir=′C:/Users/hanna/.spyder-py3′)
202x-09-27 14:37:30,578 DEBUG - letter & vowel count = s-0
202x-09-27 14:37:30,580 DEBUG - letter & vowel count = c-0
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = a-1
202x-09-27 14:37:30,581 DEBUG - letter & vowel count = r-1
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = e-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = c-2
202x-09-27 14:37:30,582 DEBUG - letter & vowel count = r-2
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = o-3
202x-09-27 14:37:30,583 DEBUG - letter & vowel count = w-3
```

让我们看看你做了什么。导入模块后，你使用 `basicConfig()` 方法设置并格式化你想查看的调试信息。`DEBUG` 级别是最低级别的信息，用于诊断细节。添加时间戳（`%(asctime)s`）在这里不是必需的，但在调试长时间运行的程序时它可能变得重要。

设置好要计数的单词、元音常量和计数变量后，你开始了一个遍历单词中字母的 `for` 循环，并将每个字母与 `VOWELS` 的内容进行比较。如果字母匹配，你将 `num_vowels` 计数器增加 1。

对于每个被评估的字母，你使用 `logging.debug()` 输入要显示的自定义文本消息以及当前计数。日志输出显示在控制台中。你可以看到时间戳、日志级别和累计元音计数，以及哪些字母改变了计数。在这种情况下，只有元音改变了计数，所以程序似乎按预期工作。

你可以将记录的消息重定向到永久的 `text file`（文本文件），而不是在屏幕上显示它们。只需在 `logging.basicConfig()` 函数中使用 `filename` 关键字，如下所示：

```
logging.basicConfig(filename='vowel_counter_log.txt',
                    level=logging.DEBUG,
                    format='%(asctime)s %(levelname)s - %(message)s')
```

按原样编写，此代码会将日志文件保存到与 Python 文件相同的文件夹中。要将其保存到其他地方，你需要指定路径。

`print()` 函数和日志记录都会降低程序的速度。然而，禁用日志消息更容易。使用 `logging.disable()` 函数，你可以用一行代码关闭某个级别的所有消息，如下所示：

```
import logging
logging.disable(logging.CRITICAL)
```

将 `logging.disable()` 放在程序顶部附近，紧接在 import 语句下方，可以让你轻松找到它，并通过用井号注释掉来切换消息的开关，如下所示：

```
import logging
#logging.disable(logging.CRITICAL)
```

`logging.disable()` 方法会抑制指定级别及更低级别的所有消息。由于 `CRITICAL` 是最高级别，你可以用它来禁用每个级别的消息。这比查找并删除（或注释掉）多个 `print()` 调用要容易得多。

有关 `logging` 模块的更多详细信息，请查看 [`docs.python.org/3/library/logging.html`](https://docs.python.org/3/library/logging.html)处的文档。有关基本教程，请访问 [`docs.python.org/3/howto/logging.html`](https://docs.python.org/3/howto/logging.html)。

## 测试你的知识

6. 编写一个代码片段，向用户询问用户名和密码。如果用户名不正确，继续询问直到用户输入正确。如果只有密码不正确，继续询问正确的密码，但不要重复请求用户名。

7. `for` 循环只是 `while` 循环的简洁版本。编写一个行为类似于 `for` 循环的 `while` 循环，并打印单词 "Python" 五次。

8. 使用列表推导式生成一个包含 1 到 10 之间所有 `even`（偶数）数字的列表。

9. 使用带有 `range()` 函数的 `for` 循环，打印从 10 到 0 的 NASA 风格倒计时。

10. 一条秘密信息隐藏在以下每个单词的中心："age"、"moody"、"knock"、"adder"、"project"、"stoop"、"blubber"。使用 `for` 循环查找并打印该信息。

11. 使用文本编辑器编写一个"猜数字"游戏，随机选择 1 到 100 之间的一个整数（使用 `random.randint()`），并告诉玩家他们的答案是太高还是太低，直到他们猜对为止。在玩家获胜时通知他们，并显示他们尝试了多少次。

12. 使用文本编辑器编写一个"幸运饼干"程序，向用户展示包含三个选项的菜单：退出、打开幸运饼干或打开厄运饼干。制作一个积极幸运的列表和一个有趣的"厄运"列表，并使用 `random` 模块的 `choice()` 函数从每个列表中随机选择。将结果打印到屏幕上。

## 小结

编程的魔力在于程序能够在执行过程中做出决策。这些决策由评估为 `True` 或 `False` 的条件促成。使用比较运算符和布尔运算符与 `conditional statements`（条件语句）如 `if`、`elif` 和 `else`，你可以控制代码做什么以及何时做。

`Indentation`（缩进）用于将代码划分为功能相似的段，称为 `blocks`（代码块）。缩进级别让 Python 知道代码块何时开始和结束。这反过来帮助你控制程序的执行流程。


 
`while` 循环会让代码反复执行，直到满足某个条件为止。另一方面，`for` 循环会运行指定的次数，或者直到遍历完容器数据类型（如列表）中的所有项目为止。这两种循环都可以通过 `break` 语句手动中断，或者使用 `continue` 语句强制跳回起点。

`for` 循环可以通过`推导式`简化为单行代码。你可以将推导式用于列表、集合和字典。对于简单的表达式，推导式不仅比 `for` 循环更简洁，而且速度也更快。

由于错误会影响代码的流程，Python 提供了带有 `except` 子句的 `try` 语句，帮助你通过抑制错误、修复错误、创建自定义错误信息或让用户重试来处理错误。为了帮助你查找和调试错误及其他问题，Python 提供了 `logging` 模块。与 `print()` 函数相比，日志记录是一种更复杂、更易于管理的方式，用于监控大型程序的执行流程。

另一种控制流程的方法是编写函数。我们将在下一章 ulos 这些重要的"小程序"。

# 11 函数与模块

`函数`是可重用的指令集，用于执行特定任务。当函数完成其任务时，执行流程会返回到更大代码结构中的适当位置。`模块`是程序，通常由函数组成，用于执行一项任务或一组相关任务。虽然你可以就地定义函数，但必须将模块导入到 Python 程序中才能使用。

函数和模块都能让你通过`抽象`过程来简化代码。抽象是将某些过程的细节移入看似更简单的对象中，远离主程序的行为。之后，你可以通过在一行代码中调用该对象的名称来执行任务。

最佳的函数和模块名称是简短且描述性的。它们让你能够浏览程序的主程序并了解正在发生什么，就像阅读摘要一样。一个很好的类比是本书的目录。尽管实际章节中隐藏着大量细节，但标题和副标题能让你很好地了解每章的内容。

在前面的章节中，你导入了 `math` 和 `os` 等模块，并使用了 `print()` 和 `input()` 等内置函数。它们的代码被抽象到了你从未见过的程度。你只需调用一个函数，就会发生某些事情。然而，有时预构建的解决方案要么不可用，要么不够用，这时你就需要自己创建函数。

通过编写自己的函数来重用代码单元，你可以创建更易读、更有条理、冗余更少的程序。在本章中，你将编写自定义函数和模块，并熟悉额外的内置函数和第三方模块，它们旨在让你的生活更轻松。

## 定义函数

要在 Python 中编写函数，你需要使用 `def` 关键字，后跟函数名称、括号和冒号来定义它。一如既往，冒号后的代码必须缩进，缩进的行代表可执行代码。以下是 Spyder IDE 中 IPython 控制台的一个示例：

```
In [1]: def warning():
   ...:     print("WARNING: Converting units from metric to Imperial!")
```

**注意**

在控制台中，你可以按两次 `ENTER` 或使用 `SHIFT-ENTER` 来完成函数。在编辑器中，函数的代码块在你返回到与 `def` 关键字相同的缩进级别时结束。

你现在已将警告消息封装在 `warning()` 函数中。要再次使用该消息，你只需`调用`该函数，输入其名称和括号即可。这使你不必反复输入完整消息：

```
In [2]: warning()
WARNING: Converting units from metric to Imperial!
```

在函数名称中，括号 `()`（有时称为`调用运算符`）让 Python 知道一个对象可以被`调用`，这是"执行此命令"的一种花哨说法。

与 Python 中的其他一切一样，函数也是对象。它们属于函数数据类型：

```
In [3]: type(warning)
Out[3]: function
```

你可以将函数赋值给变量，在其他函数中使用它们，在其他函数中定义它们，将它们作为值从其他函数返回，并将它们存储在数据结构中（例如，作为列表中的项目）。

根据 Python 的 PEP 8 风格指南（`https://pep8.org/`），你应该在顶层函数（那些在缩进级别 0 处定义的函数）周围留出两个空行。在函数内部，你应该（谨慎地）使用空行来表示逻辑部分。

### 使用参数和实参

你可以向函数提交或`传递`输入；对输入执行某些操作；然后输出或`返回`结果。为此，你在括号内使用参数和实参，并用逗号分隔它们。

`参数`是由函数定义的特殊变量，在调用函数时接收值。它们指的是作为输入提供的数据片段，但不是数据本身。例如，以下代码定义了一个函数，当传入质量和加速度参数时，使用著名的方程 `F=MA` 计算力值：

```
In [4]: def calc_force(mass, acceleration):
   ...:      return mass * acceleration
```

`实参`是调用函数时输入的实际数据值。例如，你可以用这些实参调用 `calc_force()` 函数：

```
In [5]: calc_force(15000, 9.78033)
Out[5]: 146704.94999999998
```

图 11-1 标识了 `calc_force()` 函数定义中的参数以及调用时传递给它的实参。

![Image](img/11fig01.jpg)

*图 11-1：函数定义使用参数，函数调用使用实参*

像 `calc_force()` 这样返回值的函数称为`有返回值`函数。执行操作但不返回值的函数称为`无返回值`函数。上一节中的 `warning()` 函数就是无返回值函数的一个例子。

对于有返回值函数，`return` 语句会导致执行退出函数，并在调用该函数的指令之后立即恢复代码中的位置，即其`返回地址`。列在 `return` 关键字之后且在同一行上的值会传递回调用该函数的代码。对于 `calc_force()` 函数，这将是 `Out[5]` 行中的值。

`return` 关键字总是结束函数，并阻止执行函数内的任何后续代码。

**注意**

从技术上讲，所有函数都需要计算出一个返回值。无返回值函数通过自动返回 Python 的空值 `None` 来满足这一要求，`None` 属于 `NoneType` 数据类型。

### 位置参数和关键字参数

函数参数可以分为两种类型：`位置`参数和`关键字`参数。位置参数必须按照函数定义中参数的顺序正确输入。如图 11-1 所示，`calc_force()` 函数使用位置参数，因此提交的第一个实参对应于质量，第二个对应于加速度。

关键字（或`命名`）参数在提交的值之前包含关键字和等号。这些用于增加清晰度，使函数的意图明确。以下是如何使用关键字调用 `calc_force()` 函数：

```
In [6]: calc_force(mass=15000, acceleration=9.78)
Out[6]: 146700.0
```

**注意**

根据 Python 风格指南，关键字参数中的等号周围不应使用空格。

关键字参数的另一个优点是，你不需要记住参数定义的顺序。在这里，我们按相反的顺序输入实参：


 
 ```
In [7]: calc_force(acceleration=9.78, mass=15000)
Out[7]: 146700.0
```

调用函数时，你可以同时使用位置参数和关键字参数。但是，一旦使用了关键字参数，就不能在同一个函数调用中再回头使用位置参数。所以，这段代码可以正常工作：

```
In [8]: calc_force(15000, acceleration=9.78)
Out[8]: 146700.0
```

但这段代码会失败：

```
In [9]: calc_force(mass=15000, 9.78)

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_3212/3649549750.py", line 1
calc_force(mass=15000, 9.78)
^
SyntaxError: positional argument follows keyword argument
```

你可以通过在定义函数时将星号（`*`）作为第一个参数来强制使用关键字参数：

```
In [10]: def calc_force(*, mass, acceleration):
    ...:      return(mass * acceleration)
```

现在，如果你尝试使用位置参数，Python 将抛出异常并告知你不接受位置参数：

```
In [11]: calc_force(15000, 9.78)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_3212/2133932729.py", line 1, in <module>
calc_force(15000, 9.78)

TypeError: calc_force() takes 0 positional arguments but 2 were given
```

## 使用默认值

你可以为一个或多个参数指定默认值。这样，如果某个参数通常使用特定值，就可以简化函数调用。同时，当用户不确定该输入什么时，也可以引导用户接受一个合理的值。

默认参数应放在任何非默认参数*之后*。下面是一个示例，当用户面对提示问题按下`ENTER`而不作回应时，函数会使用默认值：

```
In [12]: def default_input(prompt, default=None):
    ...:   ➊ prompt = f'{prompt} [{default}]:'
    ...:      response = input(prompt)
    ...:   ➋ if not response and default:
    ...:           return default
    ...:      else:
    ...:           return response
```

这个函数接受一个提示和一个默认值作为参数。提示和默认值在调用函数时指定，程序会将默认值显示在方括号中➊。`response`变量保存用户的输入。如果用户没有输入任何内容且存在默认值，则返回默认值➋。否则，返回用户的回应。

让我们用这个函数来获取用户的出生国家。对于目前在美国境内的用户，我们将默认值设为`"USA"`，这样他们只需按`ENTER`即可，无需输入国家名称。注意这个默认值如何让你*控制*存在多种选择时的回应（例如`"America"`、`"United States"`、`"United States of America"`、`"US"`等等）：

```
In [13]: birth_country = default_input('Enter your country of birth:', 'USA')
Enter your country of birth: [USA]:

In [14]: birth_country
Out[14]: 'USA'
```

用户可以通过输入回应来覆盖默认值：

```
In [15]: birth_country = default_input('Enter your country of birth:', 'USA')

Enter your country of birth: [USA]: Scotland

In [16]: birth_country
Out[16]: 'Scotland'
```

在大多数情况下，你应该避免在 Python 中使用字典、集合或列表等可变对象作为默认参数值。这是因为默认的可变对象只在函数*定义*时初始化*一次*，而不是在每次函数*调用*时都初始化。这可能会产生意外的输出。下面是一个例子：

```
In [17]: def dog_breeds(new, current=['bulldog', 'dachshund']):
    ...:     current.append(new)
    ...:     return current

In [18]: my_dogs = dog_breeds('pomeranian')

In [19]: my_dogs
Out[19]: ['bulldog', 'dachshund', 'pomeranian']

In [20]: your_dogs = dog_breeds('poodle')

In [21]: his_dogs = dog_breeds('mutt')

In [22]: his_dogs
Out[22]: ['bulldog', 'dachshund', 'pomeranian', 'poodle', 'mutt']
```

这里的朴素预期是，每个调用`dog_breeds()`函数的人都会从斗牛犬和腊肠犬开始，然后添加他们自己的犬种到这个列表中。但由于`current`列表是在`In [17]`行函数定义时创建一次的，之后每次调用函数都会向这*同一个*列表追加项目。

## 返回值

当函数返回一个值时，你可以使用赋值语句将结果存储在变量中。例如，下面的代码将运行`calc_force()`函数返回的值存储在名为`force`的变量中：

```
In [23]: force = calc_force(15000, 9.78033)

In [24]: force
Out[24]: 146704.94999999998
```

你甚至可以返回多个值，用逗号分隔。你需要为每个值准备一个变量来接收，如下例所示，该函数接受一个数字作为参数，返回该数字的平方和立方：

```
In [25]: def square_and_cube(a_number):
    ...:      return a_number**2, a_number**3

In [26]: squared, cubed = square_and_cube(2)

In [27]: squared, cubed
Out[27]: (4, 8)
```

最后，函数可以包含多个`return`语句。每个语句在特定条件下执行，一旦其中一个执行，函数就结束了。在控制台中试试这个：

```
In [28]: def goldilocks(a_number):
    ...:      num = int(a_number)
    ...:      if num > 42:
    ...:           return "too high"
    ...:      elif num < 42:
    ...:           return "too low"
    ...:      else:
    ...:           return "just right!"

In [29]: goldilocks(43)
Out[29]: 'too high'

In [30]: goldilocks(41)
Out[30]: 'too low'

In [31]: goldilocks(42)
Out[31]: 'just right!'
```

在这个例子中，`goldilocks()`函数接受一个数字作为参数，将其转换为整数，然后与`42`进行比较。三种可能的结果（大于、小于或等于）各有自己的`return`语句。

## 命名函数

命名函数的准则与命名变量的准则相同（参见第 206 页的"命名变量"）。你可以使用字母、下划线和数字，只要第一个字符不是数字即可。所有字符都应使用小写，并且应该用下划线分隔单词。你应该避免使用保留关键字和内置函数的名称。

由于函数执行一个动作，一个好的命名策略是包含一个描述该动作的动词和名词。一些例子包括`reset_password()`、`register_image()`和`plot_light_curve()`。

有关命名和定义函数的更多信息，请访问文档*[`docs.python.org/3/tutorial/controlflow.html#defining-functions/`](https://docs.python.org/3/tutorial/controlflow.html#defining-functions/)*。

## 内置函数

Python 自带多个内置函数，让你的编程生活更轻松。你已经使用过其中的许多函数，包括`print()`、`len()`、`type()`、`list()`、`input()`、`round()`等等。

表 11-1 列出了一些更常用的内置函数。要查看完整列表以及每个函数的详细说明，请访问*[`docs.python.org/3/library/functions.html`](https://docs.python.org/3/library/functions.html)*。

**表 11-1：** 常用内置函数

| **函数** | **说明** |
| --- | --- |
| `abs()` | 返回一个数的绝对值。 |
| `all()` | 如果可迭代对象的所有元素都为真或该可迭代对象为空，则返回`True`。 |
| `any()` | 如果可迭代对象的任一元素为真则返回`True`，如果可迭代对象为空则返回`False`。 |
| `chr()` | 返回表示输入 Unicode 码点的字符串（`chr(97)`返回`'a'`）。 |
| `dict()` | 创建一个新的字典对象。 |
| `dir()` | 无参数时，返回当前局部作用域中的名称。如果传入对象作为参数，则返回该对象的属性和方法列表。 |
| `enumerate()` | 为可迭代对象的每个项目添加一个计数器，并返回一个枚举对象。 |
| `filter()` | 返回可迭代对象中使函数返回`True`的那些元素的迭代器。 |


 
 | `float()` | 返回由数字或字符串构造的浮点数。 |

| `frozenset()` | 返回一个 frozenset 对象。 |

| `hash()` | 如果对象有哈希值，则返回其哈希值。 |

| `help()` | 调用内置帮助系统（用于交互式使用）。 |

| `hex()` | 将整数转换为带 "0x" 前缀的小写十六进制字符串。 |

| `id()` | 返回对象的标识。 |

| `input()` | 使用提示符获取用户输入，并将其作为字符串返回。 |

| `int()` | 返回由数字或字符串构造的整数。 |

| `isinstance()` | 如果指定对象是指定类型，则返回 True；否则返回 False。 |

| `len()` | 返回序列或集合（如字符串、列表或集合）中的项目数。 |

| `list()` | 创建一个新的列表对象。 |

| `max()` | 返回可迭代对象中的最大项，或两个及以上参数中的最大值。 |

| `min()` | 返回可迭代对象中的最小项，或两个及以上参数中的最小值。 |

| `next()` | 从迭代器中检索下一项。 |

| `open()` | 打开文件并返回相应的文件对象。 |

| `ord()` | 返回字符的 Unicode 码点（`ord('a')` 返回 97）。 |

| `pow()` | 返回指定次幂的数字。 |

| `print()` | 将指定消息打印到屏幕或其他标准输出设备。 |

| `range()` | 为给定的起始和停止整数生成不可变的数字序列。 |

| `repr()` | 返回包含对象可打印表示形式的字符串。 |

| `reversed()` | 返回反向迭代器。 |

| `round()` | 返回小数点后四舍五入到 *n* 位精度的数字。 |

| `set()` | 创建一个新的集合对象。 |

| `sorted()` | 从可迭代对象的项中返回新的排序列表（正向或反向）。 |

| `str()` | 返回对象的字串符版本。 |

| `sum()` | 返回可迭代对象中所有项的和。 |

| `tuple()` | 创建一个新的元组对象。 |

| `type()` | 返回对象的类型。 |

| `zip()` | 并行遍历多个可迭代对象，生成包含每个可迭代对象中一项的元组。 |

在自行编写代码之前，最好先检查是否存在可用于特定任务的内置函数，这是一个好习惯。

## 测试你的知识

1. 当你调用一个接受输入的函数时，你传递给它的是：
   a. 参数（parameters）
   b. 对象
   c. 参数（arguments）
   d. def 关键字

2. 理想情况下，函数名应同时包含：
   a. 名词和下划线
   b. 动词和下划线
   c. 动词和名词
   d. 数字和下划线

3. 不返回值的函数称为：
   a.  fruitful 函数
   b.  void 函数
   c.  warning 函数
   d. 模块

4. 编写一个函数，接受用户的姓名，然后返回去掉元音后的姓名。你需要创建一个元音字符串，遍历姓名中的字母，并将每个字母与元音字符串中的内容进行比较。

5. 编写一个仅使用关键字参数计算动量（质量 * 速度）的函数。

## 函数与执行流程

与条件语句和循环类似，函数可以导致代码分支或跳转。在下面的示例中，我们定义了两个函数，并在第二个函数内部调用第一个函数：

```
In [32]: def success():
    ...:      print("You found the number 3!")   

In [33]: def find_3():
    ...:      for i in range(6):
    ...:           if i == 3:
    ...:                success()

In [34]: find_3()
You found the number 3!
```

当你调用 `find_3()` 函数时，执行流程进入该函数。但该函数不是返回值并将控制权交还给主程序，而是调用另一个函数，后者理论上可以调用在代码中更上方定义的另一个函数。

这两个函数的定义不需要按顺序排列，可以被其他代码隔开，只要对函数的调用出现在它们的定义之后即可。在 Spyder 主菜单上，点击 `Consoles` ▸ `Restart kernel`，然后输入以下代码，这次在 `success()` 之前定义 `find_3()`，中间夹有其他代码：

```
In [35]: def find_3():
    ...:     for i in range(6):
    ...:         if i == 3:
    ...:             success()

In [36]: print("Here's some other code...")
Here's some other code...

In [37]: print("Here's some more code...")
Here's some more code...

In [38]: def success():
    ...:      print("You found the number 3!")

In [39]: find_3()
You found the number 3!
```

如你所见，两个函数的定义顺序并不重要；重要的是你在定义之后调用 `find_3()`。

### 使用命名空间和作用域

*命名空间*是名称的集合。在幕后，Python 使用命名空间将名称映射到内存中的相应对象。这使 Python 能够跟踪当前使用的所有名称，并防止*冲突*，即两个不同的对象共享同一名称。

不同的、独立的命名空间，称为*作用域*，可以在单个程序中同时存在。当你在控制台或文本编辑器中开始输入程序时，你处于*全局*作用域，所有对象名称共享同一个命名空间。每次定义函数时，你进入函数的*局部*作用域，函数内使用的所有名称共享一个新的命名空间，该命名空间对全局作用域和其他函数的局部作用域都是隐藏的。因此，可以在一个函数中使用与另一个函数或全局作用域主程序中相同的对象名称（参见 图 11-2）。

![Image](img/11fig02.jpg)

*图 11-2：该程序有一个全局作用域（灰色）和两个函数内的独立局部作用域（白色）。*

让我们在实践中看看作用域的行为。在控制台中输入以下内容：

```
In [40]: x = 42

In [41]: print(x)
42

In [42]: def local_scope():
    ...:     x = 5
    ...:     print(x)

In [43]: local_scope()
5

In [44]: print(x_initialized)
42
```

在前面的代码片段中，你两次使用了相同的变量名（`x`），但没有问题。这是因为第一个 `x` 在全局作用域中，第二个 `x` 安全地隐藏在函数的局部作用域中。按照所写，全局作用域无法访问局部作用域中的 `x`。因此，当你在 In [44] 行中重用 `print(x)` 时，你得到的是全局作用域中的值，尽管 `x` 似乎在函数中被重新赋值为 5。函数终止后，Python 会"忘记"其所有局部变量，因此不会发生名称冲突。

使用作用域将代码分隔开也有助于调试。更容易追踪错误值的来源，因为函数只能通过传递给它们的参数和返回的值与程序的其他部分交互。

### 使用全局变量

在全局作用域中分配的任何变量对全局和局部作用域都是可见的。要表明你正在访问全局变量而不将其作为参数传递给函数，并使其完全可供函数使用，你必须使用 *global 语句* 将其在函数内指定为 *全局变量*，如下所示：

```
In [45]: x = 42

In [46]: def local_scope():
    ...:      global x
    ...:      x = 5
    ...:      print(x)

In [47]: local_scope()
5

In [48]: print(x)
5
```

通过在 `local_scope()` 函数的定义中添加 `global x` 这一行，你赋予了函数访问全局作用域中 `x` 变量的权限。现在，当你在函数中更改 `x` 的值时，该更改会反映在全局作用域中，打印 `x` 返回 5 而不是之前的 42。

**注意**

*全局空间中的变量如果是可变对象，可以在不使用 `global` 语句的情况下从函数内部更改。*


 
因为在函数局部作用域中可以使用全局变量，所以应避免为局部变量和全局变量使用相同的名称。同样，也应避免在局部作用域中为变量使用相同的名称。尽管局部变量不可能在全局范围内共享或与其他函数共享，但这可能会造成混淆。为两个不同的事物使用相同的名称通常都不是好主意，即使它们永远不会交互。

通常不鼓励使用全局变量，尤其是在大型复杂程序中。想象一下，你有数百行代码和数十个函数。其中一个函数由于错误或逻辑故障将全局变量更改为了错误的值。要查找并纠正这个问题，你必须搜索`整个`程序，而不是专注于单个函数或函数调用。

**注意**

`"不要使用全局变量"这一规则的一个例外是全局常量。在程序顶部的全局作用域中赋值常量是可以的。因为常量不应该改变值，所以它们不会给你的代码引入复杂性。`

## 使用 `main()` 函数

除了简短简单的程序外，将程序的主要代码封装到一个名为 `main()` 的函数中是一种常见做法。这段代码通过执行表达式和语句以及调用函数来运行程序的其他部分。将其从全局作用域中移除，使其更易于查找和管理。

你可以在任何地方定义 `main()` 函数，但通常它位于程序的开头或结尾附近。如果你的代码和函数名称非常易读，将 `main()` 放在程序开头可以作为程序功能的一个良好摘要。

下面是一个使用 `main()` 函数计算一些统计数据的程序。在 Spyder 文本编辑器中输入以下内容，并将其保存为 `main_function_example.py`：

```python
from random import uniform

def main():
    data = generate_data()
    print(f"data = {data}")
    calc_mean(data)
    calc_max_value(data)
    calc_min_value(data)

def generate_data():
    samples = []
    for _ in range(10):
     ➊ sample = round(uniform(0.0, 50.0), 1)
        samples.append(sample)
    return samples

def calc_mean(data):
    print(f"\nMean = {round(sum(data) / len(data), 1)}")

def calc_max_value(data):
    print(f"Max = {max(data)}")

def calc_min_value(data):
    print(f"Min = {min(data)}")

main()
```

在这段代码中，我们首先从 `random` 模块导入 `uniform()` 方法，以便生成随机浮点值作为数据（在实际应用中，你会将一些数据加载或输入到程序中）。接下来，我们定义 `main()` 函数。在这种情况下，这个函数所做的只是调用其他函数。注意它是如何读起来像程序功能的摘要的。

下一个函数 `generate_data()` 返回一个包含 10 个随机浮点值的列表，这些值来自均匀分布，并四舍五入到小数点后一位。要使用 `uniform` 方法，需要向它传递你想要使用的范围的起始值和结束值，在本例中是 `0.0` 和 `50.0` ➊。接下来的三个函数将把这个列表作为输入（参数），分别返回平均值、最大值和最小值。

到目前为止，你只定义了函数。如果你想让程序执行某些操作，需要在执行前调用 `main()` 函数。

对于这样简单的代码，你可以不使用 `main()` 函数，将其内容移到全局作用域中，放在被调用函数定义的`下方`。但随着代码变得越来越长、越来越复杂，`main()` 函数将帮助你保持代码的整洁和有序，并使其易于查找和审查程序的功能。

## 高级函数主题

到目前为止，你已经掌握了足够的函数知识来处理大多数（如果不是全部）你会遇到的编程问题。然而，总有更多东西需要学习。本节将简要介绍递归、函数设计、lambda 函数和生成器。递归是一个特别深奥的主题，如果你发现它有趣或有用的，我建议你自己进一步阅读。

### 递归

`递归`是一种强大的编程技术，函数在其中调用自身。虽然递归可以使用更高效的 `for` 和 `while` 循环来实现，但这些循环有时会变得复杂和混乱。

对于困难的问题，递归函数可以提供一种更简单、更易读的方式来构建代码。你通常会看到递归用于解决阶乘、查找斐波那契数列中的数字，以及使用额外数据（如定期付款）计算贷款的复利。

下面是一个名为 `beer()` 的简单递归函数示例。注意 `elif` 和 `else` 语句中包含了对 `beer()` 函数的调用。

```python
In [49]: def beer(bottles):
    ...:   ➊ if bottles <= 0:
    ...:           print("No more bottles of beer on the wall!")
    ...:      elif bottles == 1:
    ...:           print(f"{bottles} bottle of beer on the wall!")
    ...:           beer(bottles - 1)
    ...:      else:
    ...:           print(f"{bottles} bottles of beer on the wall!")
    ...:           beer(bottles - 1)

In [50]: beer(3)
3 bottles of beer on the wall!
2 bottles of beer on the wall!
1 bottle of beer on the wall!
No more bottles of beer on the wall!
```

这个函数的灵感来自著名的"99 Bottles of Beer"歌曲。它接受一个数字——代表啤酒瓶数——作为参数，然后更新剩余的啤酒瓶数并再次调用自身，直到数字达到零。中间的 `elif` 子句仅在剩余一瓶时用于修正语法。

`if` 语句 ➊ `不` 包含对 `beer()` 的递归调用，因为这是函数的`基本条件`，或`基本情形`。基本条件是在满足时将会终止函数的条件。

你需要一个基本情形，因为递归和 `while` 循环一样，可能会无限进行下去。要查看示例，请在控制台中输入以下内容：

```python
In [51]: def keep_on_keeping_on():
    ...:      print("Somebody stop me!")
    ...:      keep_on_keeping_on()

In [52]: keep_on_keeping_on()
```

此示例将引发以下异常：

```
RecursionError: maximum recursion depth exceeded while calling a Python object
```

因为 `keep_on_keeping_on()` 函数不断调用自身，它造成了无限递归，导致了`栈溢出`。当你试图向内存块写入超过其容量的数据时，就会发生此错误。包含一个可达的基本情形可以阻止这种情况发生，但如果它允许过多的递归调用，则仍然不行。

为了防止无限递归，Python 解释器限制了`递归深度`；即，对函数的递归调用次数，限制为一个默认值。要查看此值，在控制台中使用系统模块（`sys`），如下所示：

```python
In [53]: import sys

In [54]: print(sys.getrecursionlimit())
3000
```

虽然你可以通过向 `sys.setrecursionlimit()` 函数传递一个整数来增加此递归限制，但需要谨慎操作，因为可能的最高限制取决于平台，而且高限制仍然可能导致崩溃。更好的选择是重写你的代码，不使用递归。

**注意**

`实际的递归限制通常比 sys.getrecursionlimit() 返回的值略小。在我的机器上，尽管限制设置为 3,000，但在 2,967 次调用后就会引发 RecursionError。`

### 设计函数

在编写函数方面，有一种观点认为函数"应该只做一件事，而且只做一件事"。虽然保持函数简短简单是一个好的指导原则，但在许多情况下，更长、更复杂的函数是更好的选择。


 
较长的函数可以将相关任务合并在一起，同时减少代码的总行数。因此，在函数中*局部*地增加一点复杂性，可以降低程序的*全局*复杂性。

不过，在编写函数时，牢记"只做一件事"的原则仍然是个好主意。下面是一个涉及内嵌`print()`函数的简单示例：

```
In [55]: def area_of_square(side_length):
    ...:      area = side_length**2
    ...:      print(f"Area is {area}")
    ...:      return area

In [56]: area_of_square(50)
Area is 2500
Out[56]: 2500
```

如果这个函数在程序中作为中间步骤使用——也就是说，你只是计算面积以便将其传递给另一个函数——你真的希望它把答案打印到屏幕上吗？不必要的打印会增加程序的运行时间，还可能让屏幕上充斥着不需要的信息。

另一方面，假设你想获取用户的名字，将其转换为小写，然后按字母顺序排序字母，以便在字典中查找该名字的变位词。为了遵循"只做一件事"的指导原则而将这些任务拆分成多个函数，那就太愚蠢了。

在他的著作*Beyond the Basic Stuff with Python*（No Starch Press，2021）中，作者 Al Sweigart 建议函数应尽可能短，但也不要过短。它们不应超过 200 行代码，理想情况下应少于 30 行。

## Lambda 函数

还记得如何使用推导式将`for`循环缩减为一行代码吗？Lambda 函数让你可以对函数做类似的事情。

*Lambda 函数*是一种一次性的、无名的函数，由单个语句组成。它们有时被称为*匿名*函数，因为它们是用`lambda`关键字定义的，而不是用自己的名称。语法如下：

```
lambda parameter_1, parameter_2: expression
```

直接跟在`lambda`后面的单词和字符被视为参数。表达式位于冒号之后，返回值是自动的，不需要`return`关键字。下面是一个将两个数相乘的例子：

```
In [57]: multiply = lambda a, b: a * b

In [58]: multiply(6, 7)
Out[58]: 42
```

Lambda 函数的一个优点是，你可以即时创建它们，无需进行变量赋值。只需将函数放在括号中，并在末尾添加同样用括号括起来的参数：

```
In [59]: (lambda a, b: a * b)(6, 7)
Out[59]: 42
```

Lambda 函数通常与内置的`filter()`函数结合使用，以从序列中选择特定元素。Lambda 函数定义了过滤约束条件，然后由`filter()`函数应用于序列。在下面的例子中，我们从列表中返回所有小于 10 的数：

```
In [60]: numbers = [5, 42, 26, 55, 12, 0, 99]

In [61]: filtered = filter(lambda x: x < 10, numbers)

In [62]: print(list(filtered))
[5, 0]
```

注意，你需要将过滤后的对象类型转换为列表或元组等其他数据类型，然后才能打印它。

在数据分析中，当你需要将函数作为参数传递给数据转换函数时，Lambda 函数非常有用。它们还能帮你省去输入完整函数定义的麻烦，同时保持代码的可读性。

## 生成器

*生成器*是一种用于控制循环迭代行为的特殊例程。它让你可以*一次生成一个值*，而不是一次性生成所有值。相比之下，普通函数必须在内存中创建整个序列后才能返回结果，无论序列的大小如何。

生成器使用*惰性*求值，这意味着它们只在被调用时计算项的值，而无需先将所有内容加载到内存中。因此，生成器对象的内存占用比其他可迭代对象（如列表）更低。

当处理大到足以占用系统大部分（甚至全部）RAM 的序列时，生成器非常有用。当你只需要使用一次序列时，它们也是一个不错的选择。

最常见的生成器是你之前使用过的内置`range()`函数。使用`range()`时，无论你设置的上限是十还是一万亿，对系统内存都没有影响，因为每个数字都是在需要时生成的，然后就被丢弃了。

生成器函数的定义方式与普通函数类似，只是它们使用`yield`语句代替`return`语句。下面是一个生成序列中每个数字的立方的例子：

```
In [63]: def cubes(my_range):
    ...:      for i in range(1, my_range + 1):
    ...:           yield i**3 
In [64]:
```

`return`语句会*结束*并*退出*函数，而`yield`语句会*暂停*函数的执行并将值发送回调用者。之后，函数可以从暂停的地方继续执行。当生成器到达末尾时，它就"空了"，无法再次调用。

如果你尝试像调用普通函数一样调用生成器函数并传递参数，结果可能会让你惊讶：

```
In [65]: cubes(5)
Out[65]: <generator object cubes at 0x0000017FE06834A0>
```

这里的问题在于，函数返回了一种称为*生成器对象*的迭代器。这个对象不会开始执行其代码，直到你*请求*其中的元素，例如在`for`循环中使用它，或者调用内置的`next()`函数。

下面的例子创建了一个生成器对象（`cube_gen`），然后使用`next()`从中获取下一个值。在幕后，生成器在每次调用`next()`函数后暂停，并在函数再次调用时恢复。这个过程持续进行，直到生成器对象耗尽并引发`StopIteration`异常：

```
In [66]: cube_gen = cubes(5)

In [67]: next(cube_gen)
Out[67]: 1

In [68]: next(cube_gen)
Out[68]: 8

In [69]: next(cube_gen)
Out[69]: 27

In [70]: next(cube_gen)
Out[70]: 64

In [71]: next(cube_gen)
Out[71]: 125

In [72]: next(cube_gen)
Traceback (most recent call last):
File "C:\Users\hanna\AppData\Local\Temp/ipykernel_23936/2492540236.py", line 1, in <module>
next(cube_gen)

StopIteration
```

此时，生成器对象已经空了，无法再次使用。如果你尝试用`for`循环遍历它，什么也得不到：

```
In [73]: for i in cube_gen:
    ...:      print(i)

In [74]:
```

你必须重新创建生成器才能再次使用：

```
In [75]: cube_gen = cubes(5)

In [76]: for i in cube_gen:
    ...:      print(i)
1
8
27
64
125
```

如果你的生成器使用简单的表达式，你可以使用*生成器表达式*更简洁地定义它。生成器表达式看起来很像列表推导式，但不是用方括号，而是用*圆括号*将包含`for`循环的表达式括起来：

```
In [77]: my_gen = (i for i in range(5))

In [78]: my_gen
Out[78]: <generator object <genexpr> at 0x000001C0DC3280B0>
```

由于其高效性，生成器表达式经常在`min`、`max`和`sum`等函数中代替列表推导式使用：

```
In [79]: sum(x**2 for x in range(500))
Out[79]: 41541750
```

最后，你可以使用类型转换将生成器转换为列表或元组。在这个例子中，我们将生成器表达式包装在内置的`list()`函数中，将结果转换为列表：

```
In [80]: my_list = list(range(5))

In [81]: my_list
Out[81]: [0, 1, 2, 3, 4]
```

当你使用非常大的序列来生成一个内存占用足够小、可以存储在列表中的较小序列时，可能会执行此操作。

在这里，我们使用`tuple()`内置函数将结果转换为元组：

```
In [82]: my_tuple = tuple(i**2 for i in my_list)

In [83]: my_tuple
Out[83]: (0, 1, 4, 9, 16)
```

同样，当你需要从较大的输入序列高效地生成相对较小的元组时，可能会执行此操作。

**检验你的知识**

6. 生成器函数总是包含哪个关键字？

a. `return`


 
 b. `main`

c. `yield`

d. `range`

7. 重写第 295 页"使用 `main()` 函数"中的 `generate_data()` 函数，使其使用列表推导式而非 `for` 循环。

8. 编写一个 lambda 表达式，打印此列表中 5 的倍数：`[3, 10, 16, 25, 88, 75]`。

9. 判断正误：在代码末尾定义 `main()` 函数的目的是使其能够访问前面定义的任何函数。

10. 要在不将 lambda 函数赋值给变量的情况下运行它，必须将其包裹在：

a. 花括号

b. 方括号

c. 圆括号

d. 根本不需要包裹

## 模块

*模块*是文件——通常用 Python 编写——包含相关函数的集合。模块可以嵌入到 Python 程序中，用于执行常见和专门的任务。例如，Python 的*标准库*包含 `os` 模块，它提供了与操作系统相关的广泛实用功能。它还包含更专门的 `math` 模块，提供基本的数学函数。

与函数一样，模块让你能够隐藏那些不想看到其血腥细节的代码。事实上，许多模块以及内置函数甚至不是用 Python *编写*的。例如，标准库中熟悉的 `len()` 函数就是用 C 语言实现的。以下是其部分源代码：

```
static PyObject *
builtin_len(PyObject *module, PyObject *obj)
/*[clinic end generated code: output=fa7a270d314dfb6c input=bc55598da9e9c9b5]*/
{
    Py_ssize_t res;

    res = PyObject_Size(obj);
    if (res < 0) {
        assert(PyErr_Occurred());
        return NULL;
    }
    return PyLong_FromSsize_t(res);
}
```

想象一下，每次你想获取列表或字符串的长度时，都必须在程序中包含这样的代码！

通过封装，模块将复杂的代码简化为单行函数调用。这反过来帮助你编写更简洁、更易读的代码。而且模块本身让你能够将代码分解为功能组，更易于访问和维护。

模块为你节省时间、精力，甚至金钱，因为大多数第三方模块都是开源的。最重要的是，模块让你能够利用该领域专家经过实战检验的成果。例如，OpenCV 计算机视觉模块让你能够识别人脸、跟踪物体、处理图像等，即使你对此主题知之甚少。如果第三方版本不可用，你也可以编写自己的模块。

### 导入模块

除了标准库中的某些模块外，你需要在使用前导入模块。按照惯例，你应该将这些导入放在 Python 程序的顶部，并在最后一个导入后插入一个 empty line。因此，你可以将导入视为执行流程的"源头"。

在顶部导入模块可以很容易地看到正在使用哪些模块。这很重要，因为很多时候用户需要在运行程序之前安装模块，他们不想在你的代码中进行"模块寻宝"。

让我们使用 `random` 模块来了解导入过程，该模块让你能够处理伪随机数。导入此模块最简单的方法是使用 `import` 关键字后跟模块名：

```
In [84]: import random
```

现在，要使用 `random` 模块中的函数，你需要使用点号表示法，输入模块名，后跟一个句点，再跟函数名。以下示例中，你使用 `choice()` 函数从列表中随机选择项目：

```
In [85]: planets = ['Mars', 'Venus', 'Jupiter']

In [86]: planet = random.choice(planets)

In [87]: planet
Out[87]: 'Venus'
```

你可以使用逗号分隔的值一次导入多个函数，如下所示：

```
In [88]: from random import choice, randint, shuffle
```

为了省去每次输入 `random` 的麻烦，并使你的代码行更短，你可以只导入 `choice`，在 import 语句中使用 `from` 关键字：

```
In [89]: from random import choice

In [90]: planet = choice(planets)

In [91]: planet
Out[91]: 'Mars'
```

这更简洁，但可读性稍差，因为你可能会忘记 `choice()` 来自哪里（不过你总是可以向上滚动到顶部检查）。

另一种减少输入的方法是使用模块名的别名：

```
In [92]: import random as ran

In [93]: planet = ran.choice(planets)

In [94]: planet
Out[94]: 'Jupiter'
```

一般来说，我会避免这样做，除非对于别名被广泛使用的模块，例如 seaborn 绘图库的 `sns` 和 pandas 数据分析库的 `pd` 等。

同样，永远不要使用 `*` 通配符导入模块中的所有函数，如下所示：

```
In [95]: from random import *
```

这基本上是说，"导入 `random` 模块中所有可用的函数。"你可能会在文献或他人的代码中遇到这种做法，但它被认为是不良实践。它将模块中的所有函数和类导入到你的命名空间中。结果，模块中的名称可能与你定义的函数名称或导入的其他库函数名称冲突。虽然冲突很少发生，但保持命名空间尽可能整洁是一个好习惯，所以避免使用 `import *`。

最后，当导入多个模块时，最佳实践是在*单独的行*上导入每个模块。这更具可读性，并让你可以按 Python 标准库 → 第三方模块 → 用户自定义模块的首选顺序对模块进行分组。每组之间应有一个空行，最后一个 import 语句后也应有一个空行。

如果你担心多个导入的模块可能使用相同的函数名，可以通过模块名导入——或使用简短的别名——并使用点号表示法调用它们。这样，模块名将与函数名明确关联，避免混淆和冲突。

**注意**

*Python 库是包的集合，而包是模块的集合。因此，这三者都以相同的方式导入：使用由 import 关键字和要导入的库、包或模块名称组成的 import 语句。*

### 检查模块

你可以使用内置的 `dir()` 函数查看模块中可用的函数。让我们看看用于生成随机数的 `random` 模块。输出很长，所以我在这里截断了：

```
In [96]: import random

In [97]: dir(random)
Out[97]: 
['BPF',
--snip--
'betavariate',
'choice',
'choices',
'expovariate',
'gammavariate',
'gauss',
'getrandbits',
'getstate',
'lognormvariate',
'normalvariate',
'paretovariate',
'randint',
'random',
'randrange',
'sample',
'seed',
'setstate',
'shuffle',
'triangular',
'uniform',
'vonmisesvariate',
'weibullvariate']
```

要查看每个函数的源代码，你可以使用 `inspect` 模块的 `getsource()` 方法。让我们看看 `random` 模块的 `choice()` 函数，用于从序列中随机选择元素。请注意，这些模块是开源的，会不断更新和修订，所以你的输出可能看起来不同：

```
In [98]: import inspect

In [99]: print(inspect.getsource(random.choice))
def choice(self, seq):
     """Choose a random element from a non-empty sequence."""
     try:
          i = self._randbelow(len(seq))
     except ValueError:
          raise IndexError('Cannot choose from an empty sequence') from None
     return seq[i]
```

你可以看到 `choice()` 就像你之前定义的函数一样。模块并没有什么神奇之处。

如果你只想查看模块的文档，请使用 `getdoc()` 方法：

```
In [100]: print(inspect.getdoc(random.choice))
Choose a random element from a non-empty sequence.
```


 
如前所述，Python 标准库中的内置函数是用 C 语言编写的，因此无法通过 `inspect` 访问。要查看它们的源代码，你需要从 [`www.python.org/downloads/source/`](https://www.python.org/downloads/source/) 下载。

除了检查模块在做什么之外，查看源代码还可以帮助你学习如何编写自己的自定义函数，以扩展或修改现有模块的功能。

## 编写你自己的模块

Python（`.py`）文件可以作为模块使用。导入后，它会变成一个特殊的模块对象，其函数可以通过点号表示法调用。

假设你正在做一个项目，需要反复求解二次方程并计算球体的体积。由于这些方程不是标准 `math` 模块的一部分，你需要自己实现它们。与其在每个需要执行这些任务的程序中都定义函数，不如将它们一次性定义在一个名为 `mymath` 的可重用模块中，并在需要时导入该模块。文件名即作为模块名。

接下来，我们需要确定将模块保存在哪里。当导入模块时，Python 解释器首先搜索具有该名称的内置模块。如果找不到内置模块，则会在 `sys` 模块的内置 `sys.path` 变量给出的目录列表中搜索文件名。根据文档，该路径从以下位置初始化：

* 包含输入脚本的目录（或未指定文件时的当前目录）。
* `PYTHONPATH`（目录名称列表，语法与 shell 变量 `PATH` 相同）。
* 与安装相关的默认值（按照惯例，包括由 `site` 模块处理的 `site-packages` 目录）。

接下来，我们将使用第一个选项，将自定义模块保存在项目目录中。对于初学者以及科学家和工程师等非开发人员来说，这将是最简单、最直接的方法。但是，该模块只能供从项目目录运行的脚本使用。要在其他项目中使用该模块，你需要么将文件复制到那些目录，要么使用前面列表中的其他选项之一。最简单的方法是将路径添加到 `PATH` 变量中，如下所示：

```
In [101]: import sys

In [102]: sys.path.append(r'/path/to/my_module')
```

`mymath` 模块将包含用于求解二次方程和计算球体体积的函数。我将把它保存在我们在第 70 页"在现有目录中创建项目"中创建的 `spyder_proj_w_env` 项目中。如果你不想使用这个项目，可以随意使用第 4 章中的说明创建自己的项目文件夹。

首先，通过转到 Spyder 的顶部工具栏，然后点击 **Projects** ▸ **Open Project** ▸ `spyder_proj_w_env` 来打开项目。你会希望看到 Spyder 的文件资源管理器、文本编辑器和 IPython 控制台，如图 4-4 所示。

现在，在文本编辑器中输入以下代码：

```
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

`quad()` 函数接受二次方程的标准系数 `a`、`b` 和 `c` 作为参数。然后计算并返回方程的两个解。`sphere_vol()` 函数接受半径作为参数，并返回具有该半径的球体的体积，保留两位小数。

**注意**

*`mymath` 模块导入了内置的 `math` 模块。这没问题，但要注意编写和导入多个相互依赖的模块。这会导致循环依赖，变得混乱，并可能引起 `ImportError`。*

现在，通过点击顶部工具栏的 **File** ▸ **Save as**，将程序保存为 `code` 文件夹中的 `mymath.py`。或者，你也可以将其保存在项目文件夹级别（图 11-3），仍然可以从 `code` 文件夹中的脚本访问它。就我个人而言，我不喜欢用单个文件弄乱项目文件夹，因此决定将其放在 `code` 中。

![Image](img/11fig03.jpg)

*图 11-3：`mymath.py` 模块可以保存在 `code` 文件夹或主项目文件夹中。*

如果你好奇 Python 解释器当前正在哪个文件夹中工作，可以导入操作系统模块（`os`）并使用其 `getcwd()` 函数返回当前工作目录。以下是控制台中的示例：

```
In [103]: import os

In [104]: os.getcwd()
Out[104]: 'C:\\Users\\hanna\\spyder_proj_w_env\\code'
```

由于当前目录是 `code` 文件夹，你不需要指定路径来导入或以其他方式访问此文件夹中的其他文件。

现在，让我们在控制台中测试该模块：

```
In [105]: import mymath

In [106]: mymath.quad(2, 5, -3)
Out[106]: (-3.0, 0.5)

In [107]: mymath.sphere_vol(100)
Out[107]: 4188790.2
```

如果你想将 `quad()` 函数的结果赋值给变量，请记住二次方程有两个解，因此你需要在赋值语句中使用两个变量：

```
In [108]: soln1, soln2 = mymath.quad(大马士革, 5, -3)

In [109]: soln1, soln2 
Out[109]: (-3.0, 0.5)
```

就是这样！现在，`code` 文件夹中的任何程序都可以导入并使用 `mymath` 模块，就像使用内置模块一样。

**注意**

*如果你尝试导入已经导入过的模块，什么都不会发生。因此，如果你更改了模块并希望重新导入它，最好的做法是重启内核，然后再次导入该模块。事实上，每当 Python 表现异常时，你都应该考虑重启内核。就像你的 IT 支持人员喜欢说的："你试过重启吗？"*

## 命名模块

命名模块时，最佳做法是使用小写字母，并用下划线分隔单词。名称最好只有一个单词，因为带下划线的名称可能会被误认为变量名。你还应避免使用点号（`.`）和问号（`?`）等特殊符号。由于 Python 查找模块的方式，这些符号可能会导致问题。例如，像 `my.module.py` 这样的文件名会让 Python 认为应该在名为 `my` 的文件夹中找到 `module.py` 文件。

## 编写可在独立模式下运行的模块

你在第 307 页"编写你自己的模块"中编写的 `mymath.py` 程序只定义了两个函数。作为模块它工作得很好，但单独使用时不太实用，因为没有对函数的调用。所以，让我们将 `mymath.py` 变成一个可以在独立模式下运行并作为模块工作的程序。

在 Spyder 中，在文本编辑器中打开 `mymath.py`，并使用顶部工具栏的 **File** ▸ **Save as** 制作一个副本。将新文件命名为 `mymath2.py`。

现在，在 ➊ 和 ➋ 处添加代码块，以定义和调用 `main()` 函数：

```
 import math

➊ def main():
       a = 2
       b = 5
       c = -3
       r = 100
       soln1, soln2 = quad(a, b, c)
       vol = sphere_vol(r)
       print(f'solution1 = {soln1}')
       print(f'solution2 = {soln2}')
       print(f'sphere volume = {vol}')

   def quad(a, b, c):
       x1 = (–b - (b**–2 - 4 * a * c)**0.5) / (2 * a)
       x2 = (-b + (b**–2 - 4 * a * c)**0.5) / (2 * a)
       return x1, x2

   def sphere_vol(r):
       vol = (4 / 3) * math.pi * r**3
       return round(vol, 2)

➋ if __name__ == '__main__':
       main()
```

在 ➊ 处，你定义了一个 `main()` 函数来运行程序，为变量赋值以作为模块函数的参数，调用两个函数，并打印结果。


 
 为了让 Python 判断一个程序是以独立模式运行，还是作为导入模块运行，你需要使用特殊的内置变量 `__name__` ➋。如果你直接运行程序，`__name__` 会被设置为 `__main__`，并调用 `main()` 函数。如果程序是被导入的，`__name__` 会被设置为模块的文件名，`main()` 不会被调用，程序也不会执行，直到你调用它的某个函数，比如 `quad()` 或 `sphere_vol()`。

保存程序并使用 F5 或运行工具栏上的"播放"图标来运行它。你应该会在控制台中看到以下输出：

```
In [110]: runfile('C:/Users/hanna/spyder_proj_w_env/code/mymath2.py', wdir='C:/Users/hanna/
spyder_proj_w_env/code')
solution1 = -3.0
solution2 = 0.5
sphere volume = 4188790.2
```

程序的运行效果就像你在最后一行直接调用 `main()` 一样。

### 内置模块

Python 自带多个内置模块。要涵盖所有这些模块超出了本书的范围，但表 11-2 列出了一些常用的模块，以及每个模块的简要说明。你已经使用过其中几个模块，包括 `math`、`random`、`logging` 和 `inspect`。我们将在后续章节中介绍其他一些模块。

**表 11-2：** 常用的 Python 内置模块

| **模块** | **说明** |
| --- | --- |
| `os` | 操作系统任务，如创建和删除目录与文件、识别当前目录等。 |
| `sys` | 系统操作和运行时环境任务，如退出程序、获取路径、命令行使用等。 |
| `shutil` | 用于高级文件操作的 shell 工具，如复制、移动、删除目录树等。 |
| `inspect` | 获取有关活动对象（如模块、类、方法、函数、回溯、帧对象和代码对象）信息的函数。 |
| `logging` | 用于监控程序执行流程的灵活事件日志系统。 |
| `math` | 基本数学运算和常量。 |
| `random` | 实现各种分布的伪随机数生成器。 |
| `statistics` | 用于计算数学统计量的函数，如均值、几何平均数、中位数、众数、协方差等。 |
| `collections` | 提供专门的容器数据类型，作为 Python 通用内置容器（如字典、列表、集合和元组）的替代方案。有用的工具包括 `namedtuple()`、`deque`、`defaultdict` 和 `Counter`。 |
| `itertools` | 创建用于高效循环的迭代器。包括用于压缩、计算笛卡尔积、生成排列和组合、循环等的快速函数。 |
| `datetime` | 提供获取和操作日期和时间的工具。 |
| `re` | 用于处理正则表达式的工具，正则表达式指定一组匹配的字符串。用于搜索和解析文本数据。 |
| `http` | 收集多个用于处理超文本传输协议的模块 |
| `json` | 用于处理 JSON 格式数据的方法。 |
| `threading` | 用于创建、控制和管理线程（程序指令的最小序列），使程序的不同部分能够并发运行，以提高速度和简化操作。 |
| `multiprocessing` | 允许在给定机器上高效使用多个处理器。 |

了解内置模块是个好主意，这样你就不会发现自己正在重复造轮子，复制已经存在的模块。你可以在 *[`docs.python.org/3/tutorial/modules.html`](https://docs.python.org/3/tutorial/modules.html)* 找到官方文档。但不要认为你需要记住这些模块或其内容。针对特定任务进行简单的在线搜索，通常会返回有关模块的信息以及完成该任务的 actual 代码示例。

## 测试你的知识

11. 编写一个函数，使用公式 *F* = (*G* × mass1 × mass2) / radius² 计算重力，其中 *G* 是引力常数（6.67 × 10⁻¹¹ N·m²/kg²）。将 *G* 视为*全局*常量。

12. 导入 `math` 模块并列出它包含的所有函数。

13. 导入模块中*所有*可用函数的首选方式是：
    a. `from module import *`
    b. `import module`
    c. `import module as *`
    d. `from module import func1, func2, func3...`

14. 当你导入一个模块时，Python 首先搜索：
    a. 当前工作目录中该名称的模块
    b. *PYTHONPATH* 中该名称的模块
    c. site-packages 目录中该名称的模块
    d. 该名称的内置模块

15. 编写一个函数，接受全局作用域中的变量作为参数。然后，重写该函数以使用同一变量作为全局变量。

## 小结

函数是可调用的代码集合，让你可以将程序组织成模块化、逻辑化的组。如果你发现自己正在重复代码，就应该停下来编写一个函数。

递归的意思是"回溯"，递归函数会一遍又一遍地调用自身。递归函数用于解决可以分解为相同类型的更小问题的复杂问题，而这些问题如果使用循环将难以实现。

Lambda 函数是一次性的、未命名的函数，由单个语句组成。对于简单任务，它们省去了定义完整命名函数的麻烦。

生成器是返回一个可迭代对象的函数，该对象只能迭代一次。生成器不会一次性计算所有值，而是等待请求，然后逐个*yield*（生成）其值。因此，生成器具有较低的内存占用，这使它们对于只需要使用一次的大型数据集非常有用。

模块是包含一组相关函数的 Python 文件。模块必须导入到其他 Python 文件中才能使用。模块让你能够利用他人的专业知识和努力成果，同时保持代码的整洁和清晰。你也可以为自己的项目编写自定义模块。

# 12 文件和文件夹

![image](img/common.jpg)

文件让你能够以持久且可共享的方式存储数据。没有文件，几乎不可能完成任何实际工作。Python 自带许多用于处理文件、文件夹和目录路径的模块和方法。这些让你能够读取和写入文本文件；在退出程序后保留复杂数据；创建、移动和删除文件夹；以及执行其他系统级任务。

在本章中，我们将使用内置的操作系统（`os`）、路径库（`pathlib`）和 shell 工具（`shutil`）模块来处理文件、文件夹和目录路径。然后，我们将使用内置函数来打开、读取、写入和关闭文本文件，并使用内置的 `pickle`、`shelve` 和 `json` 模块来保留和存储更复杂的数据类型，如 Python 列表和字典。最后，我们将探讨在打开文件时处理异常的方法。

## 创建新的 Spyder 项目

让我们创建一个新的 Spyder 项目来在本章中使用。如果你需要复习 Spyder 项目，请参阅第 68 页上的"使用项目文件和文件夹"。

首先，启动 Spyder（从开始菜单或 Anaconda Navigator），然后在顶部工具栏中点击 **Projects** ▸ **New Project**。在打开的 Create New Project 对话框中（图 12-1），确保 Location 框包含你的主目录，将 Project name 设置为 **file_play**，然后点击 **Create** 按钮。

![Image](img/12fig01.jpg)

*图 12-1：Spyder 创建新项目对话框*

你现在应该在 Spyder 的文件资源管理器窗格中看到这个新文件夹。

## 处理目录路径

在能够处理文件和文件夹（也称为*目录*）之前，你需要知道如何找到它们以及在哪里保存它们。为此，你需要一个地址，也就是所谓的*目录路径*。


 
目录路径是一个字符字符串，用于在目录结构中唯一标识一个位置。在 Windows 中，路径以根目录开头，根目录由字母指定（例如 `C:\`）；在基于 Unix 的系统中，路径以正斜杠（`/`）开头。Windows 中的其他驱动器会被分配不同于 `C` 的字母，macOS 中的其他驱动器位于 `/volume` 下，而 Unix 中的其他驱动器位于 `/mnt` 下（"mount" 的缩写）。

路径名因操作系统而异。Windows 使用反斜杠（`\`）分隔文件夹，而 macOS 和 Unix 系统使用正斜杠（`/`）。在 Unix 中，文件夹名和文件名也区分大小写。

如果你试图编写能在任何系统上运行的代码，这些操作系统之间的差异可能会带来问题。如果你在 Windows 中编写程序并输入带有反斜杠的路径名，其他平台将无法识别这些路径。幸运的是，Python 提供了 `os` 和 `pathlib` 等标准库模块来帮助你处理这个问题。

### 操作系统模块

操作系统（`os`）模块被描述为"与系统相关内容的杂物抽屉"。表 12-1 总结了该模块中最常用的一些方法。有关这些方法的完整列表及其使用详情，请访问文档 [`docs.python.org/3/library/os.html`](https://docs.python.org/3/library/os.html)。

**表 12-1：** 有用的 `os` 模块方法

| **方法** | **描述** |
| --- | --- |
| `os.getcwd()` | 返回当前工作目录（cwd）的位置 |
| `os.chdir()` | 将 cwd 更改为指定路径 |
| `os.getsize()` | 返回文件的大小（以字节为单位） |
| `os.listdir()` | 返回指定目录中的文件和文件夹列表（默认为 cwd） |
| `os.mkdir()` | 根据指定路径创建新目录 |
| `os.makedirs()` | 根据指定路径创建多个嵌套目录 |
| `os.rename()` | 重命名指定的文件或目录 |
| `os.rmdir()` | 删除空目录 |
| `os.walk()` | 在目录树中生成文件名 |
| `os.path.join()` | 连接路径组件并返回包含连接路径的字符串 |
| `os.path.split()` | 将路径名拆分为头部和尾部（尾部=最后一个路径名组件） |
| `os.path.abspath()` | 返回指定路径的规范化绝对版本 |
| `os.path.normpath()` | 为当前使用的系统修正路径分隔符 |
| `os.path.isdir()` | 检查指定路径是否对应现有目录 |
| `os.path.isfile()` | 检查指定路径是否对应现有文件 |
| `os.path.isabs()` | 检查指定路径是否为绝对路径 |
| `os.path.exists()` | 检查指定路径是否存在 |

这些 `os` 方法中有几个对于发现你尚不知道的路径名很有帮助。例如，要确定你当前工作的目录名称（称为*当前工作目录*，或 *cwd*），导入 `os` 模块并在控制台中输入以下内容：

```
In [1]: import os

In [2]: os.getcwd()
Out[2]: 'C:\\Users\\hanna\\file_play'
```

在这个例子中，你使用 `os.getcwd()` 方法获取了当前工作目录的路径（你的路径会有所不同）。这是一个 Windows 示例，因此反斜杠分隔目录名，而且，由于这是一个字符串，反斜杠必须用另一个反斜杠进行转义（有关转义序列的复习，请参阅 第 190 页 的"转义序列"）。`os.getcwd()` 方法会为你插入这些反斜杠，但如果你试图在其他操作系统中使用此路径，它们会导致问题。

当前工作目录在进程（程序的运行实例）启动时分配给该进程。对于 Python 程序，当前工作目录始终是包含正在运行的程序的文件夹。

你可以使用 `os.chdir()` 从当前工作目录移动到另一个目录，如下所示：

```
In [3]: os.chdir('C:\\Users\\hanna')

In [4]: os.getcwd()
Out[4]: 'C:\\Users\\hanna'
```

如你所见，这个新目录成为了当前工作目录。

如果你在 Windows 中工作，不想输入双反斜杠，可以在路径名参数字符串前输入 `r`，将其转换为原始字符串：

```
In [5]: os.chdir(r'C:\Users\hanna')

In [6]: os.getcwd()
Out[6]: 'C:\\Users\\hanna'
```

要使你的程序兼容所有操作系统，请使用 `os.path.join()` 方法，并向其传递文件夹名和文件名，不带分隔符字符，作为单独的字符串。`os.path` 方法知道你正在使用的系统，并返回适当的分隔符。这允许跨平台独立操作文件和文件夹名。下面是一个例子：

```
In [13]: path = '/Users/'

In [14]: path2 = os.path.join(path, 'hanna', 'file_play')

In [15]: path2
Out[15]: '/Users/hanna\\file_play'

In [16]: os.chdir(path2)

In [17]: os.getcwd()
Out[17]: 'C:\\Users\\hanna\\file_play'
```

在这段代码中，你将一个路径名作为字符串赋值给 `path` 变量。注意在 Windows 中你可以安全地使用正斜杠。接下来，你使用 `os.path.join()` 方法创建了一个新的路径变量（`path2`）。尽管第 `Out[15]` 行的输出看起来很混乱，但 `os.path.join()` 方法知道你正在使用的操作系统，并根据需要修正分隔符（第 `In[16]` - `Out[17]` 行）。

你还可以使用 `os.normpath()` 获取一个带有错误分隔符的现有路径，并将其*规范化*为你正在使用的系统格式。下面是一个将 Unix 正斜杠更改为 Windows 反斜杠的例子：

```
In [18]: path = 'C//Users//hanna'

In [19]: os.path.normpath(path)
Out[19]: 'C\\Users\\hanna'
```

### 绝对路径与相对路径

从驱动器到当前文件或文件夹的完整目录路径称为*绝对路径*。你可以使用称为*相对路径*的快捷方式来简化目录操作。

相对路径是从当前工作目录的角度来解释的。绝对路径以正斜杠或驱动器标签开头，而相对路径则不是。在以下代码片段中，你可以在不输入绝对路径的情况下更改目录，因为 Python 知道当前工作目录内的文件夹：

```
In [20]: import os

In [21]: os.getcwd()
Out[21]: 'C:\\Users\\hanna'

In [22]: os.chdir('file_play')

In [23]: os.getcwd()
Out[23]: 'C:\\Users\\hanna\\file_play'
```

在幕后，相对路径与通向当前工作目录的路径连接，形成第 `Out[23]` 行所示的完整绝对路径。

在 Windows、macOS 和 Linux 中，你可以使用点（`.`）和双点（`..`）来标识文件夹并节省输入。例如，在 Windows 中，`.\` 指当前工作目录，`..\` 指包含当前工作目录的父目录。你还可以使用点来获取当前工作目录的绝对路径：

```
In [24]: os.path.abspath('.')
Out[24]: 'C:\\Users\\hanna\\file_play'
```

如果你需要访问的文件、文件夹或用户自定义模块与你的代码存储在同一文件夹中，你只需在代码中引用该项的名称，无需路径或"点"快捷方式。以下是一个例子，我们在 *file_play* 文件夹内创建多个嵌套文件夹。由于 *file_play* 是当前工作目录，且这些文件夹将存在于其中，因此无需包含文件路径：

```
In [25]: os.makedirs(r'test1/test2/test3')
```

在这个例子中，`os.makedirs()` 方法使用原始字符串创建了三个嵌套文件夹（*test1*、*test2* 和 *test3*）。你现在应该在 Spyder 项目的文件资源管理器窗格中看到三个文件夹（图 12-2）。

![Image](img/12fig02.jpg)

*图 12-2：Spyder 项目中的三个新文件夹*

### pathlib 模块


 
`os`模块应用广泛，你应该熟悉它的方法和语法。但它将路径视为字符串，这可能比较繁琐，而且需要你使用标准库中多个模块的功能（仅收集和移动目录间的文件就需要三个模块）。

另一种选择是使用更小、更专注的`pathlib`模块。该模块将路径视为对象而非字符串，并将必要的路径功能集中在一处。它还与操作系统无关，因此有助于编写跨平台程序。

该模块的`Path`和`PurePath`类不仅能帮助你处理目录路径，还复刻了`os`模块中有用的方法，用于执行以下任务：

* 获取当前工作目录：`Path.cwd()`
* 创建目录：`Path.mkdir()`
* 重命名目录：`Path.rename()`
* 删除目录：`Path.rmdir()`

**注意**

`pathlib`中的`Path`类分为*纯*路径和具体路径。`PurePath`对象的行为类似于字符串，提供路径处理操作，如编辑路径、连接路径、查找父路径等，但它们不访问文件系统。具体路径继承自`PurePath`，既提供纯路径操作，也提供对路径对象进行系统调用的新方法。具体路径让你能够访问文件系统，以搜索目录、删除目录、写入文件等。

Table 12-2 总结了`pathlib`模块中一些较有用的方法。完整列表请访问文档*[`docs.python.org/3/library/pathlib.html`](https://docs.python.org/3/library/pathlib.html)*。该文档还包含各种`os`方法与其对应的`Path`和`PurePath`等效方法的完整映射。

**表 12-2：** 处理路径时实用的`Path`和`PurePath`方法

| **方法** | **说明** |
| --- | --- |
| `Path.cwd()` | 返回当前工作目录的路径对象 |
| `Path.exists()` | 返回布尔值，指示路径是否指向现有文件或文件夹 |
| `Path.home()` | 返回表示用户主目录的路径对象 |
| `PurePath.is_absolute()` | 返回布尔值，指示路径是否为绝对路径 |
| `Path.is_dir()` | 如果给定路径指向目录（或符号链接），则返回`True` |
| `Path.iterdir()` | 生成给定目录的内容 |
| `PurePath.joinpath()` | 将给定路径与其他参数依次组合 |
| `Path.mkdir()` | 在给定路径创建新目录 |
| `Path.readlink()` | 返回给定符号链接的路径 |
| `Path.resolve()` | 将路径转为绝对路径，解析所有符号链接；返回新路径 |
| `Path.rmdir()` | 删除空目录 |
| `Path.unlink()` | 删除文件或符号链接 |

以下是如何使用`Path`创建路径变量。首先从模块中导入该类，如下所示：

```
In [26]: from pathlib import Path

In [27]: a_path = Path('folder1', 'folder2', 'file1.txt')

In [28]: a_path
Out[28]: WindowsPath('folder1/folder2/file1.txt')
```

注意，`Path`返回了一个`WindowsPath`对象。如果你使用的是 macOS 或 Linux，应该会看到`PosixPath`对象。还要注意，虽然`WindowsPath`对象显示时使用正斜杠，但它在后台使用正确的 Windows 反斜杠：

```
In [29]: print(a_path)
folder1\folder2\file1.txt
```

`Path`包含的方法可以让你的代码更易读、更方便编写。假设你想在主目录后追加一个路径。无需输入完整路径，只需使用`home()`方法获取路径即可：

```
In [30]: home = Path.home()

In [31]: another_path = Path(home, 'folder1', 'folder2', 'file1.txt')

In [32]: print(another_path)
C:\Users\hanna\folder1\folder2\file1.txt
```

或者，你可以在一行中完成上述操作，并使用正斜杠而非逗号来分隔路径组件：

```
In [33]: another_path = Path.home() / 'folder1' / 'folder2' / 'file1.txt'

In [34]: another_path
Out[34]: WindowsPath('C:/Users/hanna/folder1/folder2/file1.txt')
```

如果你使用的是 Windows，不必担心那些正斜杠。如前所述，路径对象会感知所使用的平台，并返回适用于该系统的正确格式。

每个`Path`对象都包含用于处理文件和文件夹的便捷属性。这些属性让你能够获取路径的主干、文件名或扩展名（后缀）等信息。例如，`parent`属性返回给定文件路径的最近一级祖先。在以下示例中，我们获取`another_path`变量中文本文件*所在路径*：

```
In [35]: print(another_path.parent)
C:\Users\hanna\folder1\folder2
```

你可以多次访问此属性，以遍历给定文件的祖先树，如下所示：

```
In [36]: print(another_path.parent.parent.parent)
C:\Users\hanna
```

如前所述，`pathlib`让你能够执行移动、重命名、删除文件和文件夹等基本文件系统操作。这些方法在执行前不会警告你或等待确认，因此使用时需要非常小心。否则，你可能会轻易删除或覆盖想要保留的数据。

#### Shell 工具模块

内置的 shell 工具模块（`shutil`）提供了用于处理文件和文件夹的高级函数，如复制、移动和删除。Table 12-3 总结了一些最常用的方法。有关所有可用方法及其详细使用说明的列表，请访问文档*[`docs.python.org/3/library/shutil.html`](https://docs.python.org/3/library/shutil.html)*。

**表 12-3：** 实用的`shutil`模块方法

| **方法** | **说明** |
| --- | --- |
| `copy()` | 复制文件（如果包含路径，将复制到新目录） |
| `copy2()` | 与`copy()`相同，但保留源文件的所有元数据 |
| `copytree()` | 递归复制以源目录为根的整个目录树到新的目标目录，并返回目标目录路径 |
| `disk_usage()` | 返回文件系统的磁盘使用统计信息，以命名元组形式呈现，包含 total、used 和 free 属性，单位为字节 |
| `move()` | 将文件或目录移动到另一位置，并返回目标路径 |
| `rmtree()` | 删除整个目录树（非常危险） |
| `make_archive()` | 创建归档文件（zip 或 tar），并返回其名称 |

以下示例中，我使用点号表示绝对路径，获取当前系统的磁盘使用情况：

```
In [37]: import shutil

In [38]: gb = 10**9

In [39]: total, used, free = shutil.disk_usage('.')

In [40]: print(f"Total memory (GB): {total / gb:.2f}")
Total memory (GB): 238.06

In [41]: print(f"Used memory (GB): {used / gb:.2f}")
Used memory (GB): 146.85

In [42]: print(f"Free memory (GB): {free / gb:.2f}")
Free memory (GB): 91.22
```

在下一个示例中，我们将*test2*文件夹移动到*file_play*文件夹下的新位置。为此，我们将当前路径（当前工作目录用点号文件夹表示）和目标路径传递给`move()`方法（注意，该路径配置为 Windows 格式）：

```
In [43]: shutil.move('.\\test1\\test2', '.\\')
Out[43]: '.\\test2'
```

你应该会在 Spyder 的文件资源管理器中看到此更新（将图 12-2 与图 12-3 进行比较）。子文件夹会随父文件夹一起移动，因此*test3*文件夹仍保留在*test2*下方。

![Image](img/12fig03.jpg)

*图 12-3：test2 文件夹已移动到 file_play 文件夹下方*

**注意**


 
 *在使用 `shutil` 方法时务必小心；它不会提供任何警告，而且可能导致意外行为。`rmtree()` 方法尤其危险，因为它会永久删除文件夹及其内容。你可能会清除系统中的大量数据，丢失与 Python 项目无关的重要文档，甚至损坏你的电脑！*

现在，你已经对使用 Python 操作文件和文件夹有了一定了解，是时候开始写入和读取文件了。我们将从简单的文本文件开始，然后再介绍更复杂的数据结构。

## 测试你的知识

1. `'.'` 文件夹表示：
   - a. 当前工作目录
   - b. 当前工作目录的父目录
   - c. 绝对路径
   - d. 当前工作目录的子目录

2. 你应该特别注意使用哪个方法？
   - a. `shutil.move()`
   - b. `shutil.copytree()`
   - c. `Path.resolve()`
   - d. `shutil.rmtree()`

3. 判断正误：相对目录路径是相对于根目录而言的。

4. 你可以使用 `os.path.join()` 方法来：
   - a. 将目录路径作为对象而非字符串返回
   - b. 将目录路径作为列表而非字符串返回
   - c. 返回适用于你操作系统的正确路径分隔符
   - d. 修正你操作系统中现有的路径分隔符

5. `pathlib` 模块将路径视为 ___________ 。

## 处理文本文件

*纯文本*文件由人类可读的字符组成，使用 ASCII 等某种标准进行编码，除了空格、制表符和换行符之外，不包含任何格式信息。纯文本文件的一些例子包括文本文件（`.txt`）、Python 文件（`.py`）和逗号分隔值文件（`.csv`）。纯文本文件是跨平台的。你可以使用 Windows 的记事本和 macOS 的 TextEdit 应用程序来打开和阅读它们。

Python 的标准库包含用于读写文本文件的内置函数。`pathlib` 模块也包含处理文本文件的方法。在接下来的章节中，我们将首先使用内置函数，然后再介绍 `pathlib` 的替代方案。

### 读取文本文件

使用 Python，你可以通过多种方式从文本文件中读取字符串。例如，你可以读取单个字符、完整行、整个文件，等等。为了演示，请打开系统的文本编辑器并输入以下内容。确保在前两行之后按 ENTER 键：

```
This is the first line.
This is the second line.
This is the third line.
```

将文件保存在 *file_play* 文件夹中，文件名为 *lines.txt*。

**注意**

*你可以在 Spyder 文件资源管理器中双击文本文件来编辑和查看其内容。也可以使用顶部工具栏上的 文件 ▸ 新建文件 来生成文本文件。使用"另存为"命令选择 `.txt` 扩展名。*

现在，在控制台中输入以下内容以打开、读取和关闭文件：

```
In [44]: f = open('lines.txt', 'r')

In [45]: f
Out[45]: <_io.TextIOWrapper name='lines.txt' mode='r' encoding='cp1252'>
```

在第一行中，我们使用内置的 `open()` 函数打开文件，并将其内容赋值给变量 `f`（"file" 的缩写）。`open()` 函数接受两个参数。第一个是文本文件的名称。由于此文件位于当前工作目录中，因此不需要包含路径。对于不在当前工作目录中的文件，你需要传递绝对路径或相对路径。

第二个参数是*访问模式*，它设置打开文件后可进行的操作类型，例如读取、写入、追加等。`'r'` 告知 Python 你希望以*只读*方式打开文件。这可以防止文件被修改。虽然只读是默认模式，但显式包含 `'r'` 参数可以使你的意图更加明确。表 12-4 列出了 Python 中一些常见的文件访问模式。

**表 12-4：** 选定的文本文件访问模式

| **模式** | **描述** |
| --- | --- |
| `'r'` | 从文本文件读取。如果文件不存在，则引发异常。 |
| `'w'` | 写入文本文件。创建新文件，否则覆盖现有文件。 |
| `'x'` | 写入文本文件，但如果文件已存在则返回错误。 |
| `'a'` | 追加到文本文件。如果文件不存在则创建新文件。 |
| `'r+'` | 允许读写模式。 |
| `'b'` | 添加到模式中用于二进制文件（例如 `'rb'`）。 |

`open()` 函数返回了一个类型为 `_io.TextIOWrapper` 的文件对象。这是一种类似于列表或元组的对象类型。

现在，让我们看看一些用于读取文件的文件对象方法（表 12-5）。这些方法使用点号表示法在文件对象上调用。

**表 12-5：** 选定的文件对象方法和属性

| **方法** | **描述** |
| --- | --- |
| `close()` | 关闭文件。 |
| `closed` | 如果文件已关闭，则返回 `True` 的属性。 |
| `read()` | 从文件中读取指定数量的字符并返回字符串。 |
| `readline()` | 从文件中读取指定数量的字符并返回字符串。默认情况下，返回从当前位置到行尾的所有字符。 |
| `readlines()` | 读取文件中的所有行，并将它们作为列表中的项目返回。 |
| `seek()` | 将文件指针的位置更改为文件中的特定位置。 |
| `tell()` | 返回文件读/写指针在文件中的当前位置。 |
| `write()` | 将指定的字符串写入文件。 |
| `writelines()` | 将指定列表中的字符串写入文件。 |

其中最重要的方法之一是 `close()`。在终止进程之前关闭文件是一个好习惯。如果不关闭文件，你可能会耗尽文件描述符（唯一标识计算机操作系统中打开文件的数字）、在 Windows 中锁定文件使其无法进一步访问、损坏文件，或者如果在写入文件时丢失数据。

要关闭文件，请使用点号表示法调用 `close()`：

```
In [46]: f.close()
```

你只能对打开的文件对象进行操作。文件对象关闭后，你将无法再对其进行操作。

现在，让我们看看获取文件内容的方法。在以下控制台片段中，重新打开文件并使用 `read()` 方法读取第一个字符。此方法返回字符串数据类型（记住，在控制台中你可以使用上下箭头键来检索之前的命令）：

```
In [47]: f = open('lines.txt', 'r')

In [48]: f.read(1)
Out[48]: 'T'

In [49]: f.read(10)
Out[49]: 'his is the'
```

向 `read()` 方法传递值 `1` 返回了文件中的第一个字符。但传递 `10` 并没有返回文件中的前 10 个字符。这是因为 `read()` 会记住它上次离开的位置。要查找文件中的当前位置，请使用 `tell()` 方法：

```
In [50]: f.tell()
Out[50]: 11

```

要手动更改文件中指针的位置，请向 `seek()` 方法传递一个数字，如下所示：

```
In [51]: f.seek(12)
Out[51]: 12

In [52]: f.read(1)
Out[52]: 'f'

In [53]: f.close()
```

要从头开始重新读取，你必须么关闭并重新打开文件，要么使用 `seek()` 返回到开头。

如果不指定要读取的字符数，Python 将返回整个文件。对于小文件来说这不是问题，但对于非常大的文件可能会成为问题。为了演示读取整个文件，重新打开文件并调用不带参数的 `read()` 方法：

```
In [54]: f = open('lines.txt', 'r')

In [55]: f.read()
Out[55]: 'This is the first line.\nThis is the second line.\nThis is the third
line.'

In [56]: f.close()
```

请注意，文件对象包含换行转义序列（`\n`）。这让它知道如何正确打印行：

```
In [57]: f = open('lines.txt', 'r')

In [58]: print(f.read())

This is the first line.
This is the second line.
This is the third line.

In[59]: f.close()
```

你可以使用 `readline()` 方法一次读取一行，如下所示：


 
 ```
In [60]: f = open('lines.txt', 'r')

In [61]: print(f.readline())
This is the first line.

In [62]: print(f.readline())
This is the second line.

In [63]: print(f.readline())
This is the third line.

In [64]: f.close()
```

在本例中，"行"由换行转义序列（`\n`）的存在来定义。与`read()`函数一样，`readline()`会记住它离开的位置，因此要回到开头，必须关闭并重新打开文件。

使用`readline()`时要小心。不要假设你传递给它的值代表一行；它实际上代表一个字符，与`read()`方法相同。事实上，你可以复制`In[48]`-`In[49]`行的结果：

```
In [65]: f = open('lines.txt', 'r')

In [66]: f.readline(1)
Out[66]: 'T'

In [67]: f.readline(10)
Out[67]: 'his is the'

In [68]: f.close()
```

要一次性读取整个文件，可以使用`readlines()`方法。与返回字符串的前述方法不同，此方法将文件读取到一个列表中。文件中的每一行都成为列表中的一个单独项。下面是一个示例：

```
In [69]: f = open('lines.txt', 'r')

In [70]: lines = f.readlines()

In [71]: lines
```

Out[71]: 
['This is the first line.\n',
'This is the second line.\n',
'This is the third line.']

In [72]: f.close()
```

由于输出是一个列表，你可以像处理任何列表一样获取其长度、对其进行迭代等：

```
In [73]: len(lines)
Out[73]: 3

In [74]: for line in lines:
    ...:     print(line)
This is the first line.

This is the second line.

This is the third line.
```

在前述方法中，行尾（EOL）标记被保留。这些是字符编码规范（如 ASCII）使用的控制字符，用于表示文本行的结束。如果你不需要这些标记，可以使用列表推导式将其去除：

```
In [75]: lines = [line.rstrip() for line in open('lines.txt', 'r')]

In [76]: lines
Out[76]: 
['This is the first line.',
'This is the second line.',
'This is the third line.']
```

将前面的输出与`Out[71.]`行中的输出进行比较。换行字符（`\n`）已经消失。`rstrip()`字符串方法从字符串右侧移除指定的尾部字符。如果未指定字符，它会移除行尾的任何换行字符或空白字符。

### 使用 with 语句关闭文件

由于关闭文件非常重要（而且容易被忽视），Python 提供了`with`语句，它会在嵌套代码块结束后自动关闭文件。在本例中，我们使用`with`语句和`open()`函数加载文本文件，然后使用`read()`方法获取文件的完整内容，并将其赋值给`lines`变量：

```
In [77]: with open('lines.txt') as f:
    ...:     lines = f.read()
    ...:     print(lines)
This is the first line.
This is the second line.
This is the third line.
```

只要可能，在打开文件时尽量使用`with`语句，以确保文件被正确关闭。要检查文件是否已关闭，可以使用其`closed`属性，该属性返回`True`或`False`：

```
In [78]: f = open('lines.txt', 'r')

In [79]: f.closed
Out[79]: False

In [80]: f.close()

In [81]: f.closed
Out[82]: True
```

### 写入文本文件

你可以使用`write()`和`writelines()`文件对象方法将字符串写入文本文件（表 12-5）。让我们用一首我写的俳句来试试。

要写入文件，首先必须使用写入（`'w'`）文件访问模式打开它（参见表 12-4）。在控制台中输入以下内容：

```
In [83]: f = open('haiku.txt', 'w')
```

以写入模式对文件调用`open()`时，要么创建一个指定名称的新文件（如果不存在），要么完全覆盖同名的现有文件，删除其内容。在本例中，我们只需要输入文件名，因为我们要写入当前工作目录。要写入其他位置，你需要么使用`chdir()`方法更改目录，要么在文件名中包含目录路径。

现在我们有了文件对象，可以向其中写入字符串，在需要回车的地方使用换行字符：

```
In [84]: f.write('Faraway cloudbanks\n')
Out[84]: 19

In [85]: f.write('That I let myself pretend\n')
Out[85]: 26

In [86]: f.write('Are distant mountains')
Out[86]: 21

In [87]: f.close()
```

输出表示每个字符串中的字符数，包括换行字符。最后关闭文件可以释放系统资源，并防止你不小心向文件写入更多数据。

让我们使用`read()`方法来检查它是否有效：

```
In [88]: with open('haiku.txt', 'r') as f:
    ...:     print(f.read())
Faraway cloudbanks
That I let myself pretend
Are distant mountains
```

记住，当你使用`with`语句打开文件时，它会自动关闭。

逐行输入很繁琐。`writelines()`方法允许你将字符串列表写入文件，就像`readlines()`方法提供了将文本文件读取到列表中的能力一样。以下示例创建一个新的俳句作为列表，覆盖现有的`haiku.txt`文件，将列表写入文件，然后读取文件：

```
In [89]: poem = ['In city fields\n',
    ...:         'Contemplating cherry trees\n',
    ...:         'Strangers are like friends\n']

In [90]: with open('haiku.txt', 'w') as f:
    ...:     f.writelines(poem)

In [91]: with open('haiku.txt', 'r') as f:
    ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
```

哎呀，我们忘了注明这首俳句出自大师一茶之手。没问题。使用追加（`'a'`）文件访问模式，你可以向现有文本文件添加字符串，而不会覆盖原始内容：

```
In [92]: with open('haiku.txt', 'a') as f:
    ...:     f.write('                        --Issa')

In [93]: with open('haiku.txt', 'r') as f:
    ...:     print(f.read())
In city fields
Contemplating cherry trees
Strangers are like friends
                        --Issa
```

你还可以使用`writelines()`即时生成新的文件内容，如下所示：

```
In [94]: with open('a_random_thought.txt', 'w') as f:
    ...:     f.writelines(line for line in poem if line.startswith('C'))

In [95]: with open('a_random_thought.txt', 'r') as f:
    ...:     print(f.read())
Contemplating cherry trees
```

在本例中，我们过滤了`poem`列表，以便只有以`C`开头的行才会被写入新文件。

### 使用 pathlib 读写文本文件

`pathlib`模块的`Path`类还提供了用于处理文件和文件夹的方法（表 12-6）。这些方法整合了`open()`等内置函数，可以使简单的读写操作更加方便（假设你喜欢使用路径对象）。

**表 12-6：** 用于处理文件和文件夹的一些有用 Path 方法

| **方法** | **描述** |
| --- | --- |
| `Path.glob()` | 生成与给定模式匹配的所有文件（如`*.py`） |
| `Path.is_file()` | 如果给定路径指向常规文件（或符号链接），则返回`True` |
| `Path.open()` | 基于名称或路径 + 名称打开文件 |
| `Path.read_bytes()` | 将给定文件的内容作为 bytes 对象返回 |
| `Path.read_text()` | 将给定文件的内容作为字符串返回并关闭文件 |
| `Path.rename()` | 重命名文件或目录并返回新路径 |
| `Path.replace()` | 无条件重命名文件或目录并返回新路径 |
| `Path.touch()` | 在给定路径创建文件 |
| `Path.write_text()` | 以文本模式打开指定文件，写入内容，然后关闭文件 |

`Path.read_text()`方法在后台调用`open()`，并将文件内容作为字符串返回。它还会像`with`语句一样自动关闭文件。以下是控制台中使用本章前面`lines.txt`文件的 example：


 
 ```
In [96]: from pathlib import Path

In [97]: p = Path('lines.txt')

In [98]: p.read_text()
Out[98]: 'This is the first line.\nThis is the second line.\nThis is the third
line.'
```

注意，你首先必须创建一个路径对象（`p`）。对于不熟悉`pathlib`的用户来说，与前面章节介绍的传统文件打开技术相比，这可能会令人困惑。

现在，让我们在`test1`文件夹中创建一个文件，并使用`Path`向其写入内容。在控制台中输入以下内容：

```
In [99]: path = Path(Path.cwd() / 'test1' / 'another_haiku.txt')

In [100]: lines2 = 'Desolate moors fray\nBlack cloudbank, broken, scatters\nIn the pines, the
graves'

In [101]: path.write_text(lines2)
Out[101]: 78

In [102]: print(path.read_text())
Desolate moors fray
Black cloudbank, broken, scatters
In the pines, the graves
```

`Path.write_text()`方法接受一个字符串作为参数。与`open()`类似，它会覆盖同名现有文件。但与`open()`不同的是，它不允许使用追加模式。不过，它会**自动关闭文件**。

你可以在 https://docs.python.org/3/library/pathlib.html 了解更多关于`pathlib`的信息。

## 测试你的知识

6. 哪些语句或方法可以关闭文本文件？

a. `with`语句

b. `Path.read_text()`方法

c. `Path.write_text()`方法

d. `close()`方法

e. 以上全部

7. 将上一节创建的`another_haiku.txt`文件重命名为`haiku_2.txt`。使用`os`或`pathlib`模块均可。

8. 从第 15 个字符开始打印`haiku.txt`文件。

9. 哪种文件访问模式用于向现有文本文件添加文本？

a. `w`

b. `r`

c. `a`

d. `b`

10. 判断正误：`os.writelines()`方法将列表写入文件；`Path.write_text()`方法将字符串写入文件。

## 处理复杂数据

文本文件方便且流行，但它们绝不是唯一的选择。到目前为止我们回顾的各种文件写入方法只接受字符串或字符串列表作为输入。但 Python 包含许多不同的数据类型，例如字典，这些你会在日常工作中使用，而且你也需要一种方法来保存它们。

要保存这些其他数据类型，你需要使用*数据序列化*。此过程将结构化数据（如 Python 字典）转换为可存储和可共享的格式。这种格式保留了从存储中读取或传输时重建内存中对象所需的信息。这个过程称为*反序列化*。

在本节中，我们将查看`pickle`和`json`等用于序列化和反序列化数据的模块。`pickle`模块是 Python 的原生序列化模块。它将对象转换为称为*字节流*的有序字节序列（0 和 1）。Pickling 和 unpickling 使我们能够轻松地将数据从一个服务器或系统传输到另一个，然后将其存储在文件或数据库中。

`json`模块将 Python 对象转换为称为*JavaScript 对象表示法*（简称*JSON*）的序列化表示，并在需要时进行反序列化。我们在第 9 章中使用`json`来美化打印字典。它几乎适用于所有语言。

这两个模块各有优缺点（表 12-7）。Pickling 适用于大多数 Python 对象和数据类型，而 JSON 仅限于某些对象和数据类型。

**表 12-7：** 序列化之 Pickle 与 JSON 对比

| **特性** | **Pickle** | **JSON** |
| --- | --- | --- |
| 存储格式 | 字节流 | 人类可读的字符串对象 |
| Python 对象 | 所有对象 | 仅限于某些对象 |
| Python 数据类型 | 几乎所有数据类型 | 仅列表、字典、空值、布尔值、数字、字符串、数组和 JSON 对象 |
| 兼容性 | 仅限 Python | 独立于语言 |
| 速度 | 相对较慢 | 相对较快 |
| 安全性 | 存在安全问题 | 安全且可靠 |

**注意**

*Pickling 比使用 JSON 安全性更低。你应该非常小心地反序列化来自未知来源的数据，因为它可能包含恶意数据。Pickling 也适用于相对短期的数据存储，因为模块的修订版本可能并不总是向后兼容。*

### Pickling 数据

Pickle 某物意味着保存它。`pickle`模块（https://docs.python.org/3/library/pickle.html）在二进制文件中 pickle Python 数据对象。与文本文件不同，人类无法读取二进制文件。

Pickling 非常类似于将字符串写入文件，只是你写入的是 pickled 对象。访问模式相同，只是增加了`'b'`表示"二进制"（表 12-8）。

**表 12-8：** 选定的二进制文件访问模式

| **模式** | **描述** |
| --- | --- |
| `'rb'` | 从二进制文件读取。 |
| `'wb'` | 写入二进制文件。根据需要创建或覆盖文件。 |
| `'ab'` | 追加到二进制文件。根据需要创建或修改文件。 |

让我们 pickle 一些列表。在控制台中输入以下内容：

```
In [103]: import pickle

In [104]: dragon_prefix = ['Hungarian', 'Chinese', 'Peruvian']

In [105]: dragon_suffix = ['Horntail', 'Fireball', 'Vipertooth']

In [106]: f = open('dragons.dat', 'wb')

In [107]: pickle.dump(dragon_prefix, f)

In [108]: pickle.dump(dragon_suffix, f)

In [109]: f.close()
```

导入`pickle`模块并创建两个 dragon 列表后，我们打开了一个名为`dragons.dat`的新二进制文件。接下来，我们使用`pickle.dump()`函数将这两个列表存储在此文件中，向其传递列表名称和文件对象名称作为参数。最后，我们关闭了文件（你应该能在`file_play`文件夹中看到它）。

`pickle.dump()`函数将每个列表作为单独的对象写入文件。要检索这些对象，我们再次以二进制模式打开文件，并调用`pickle.load()`函数，如下所示：

```
In [110]: f = open('dragons.dat', 'rb')

In [111]: dragon_prefix = pickle.load(f)

In [112]: dragon_suffix = pickle.load(f)

In [113]: print(dragon_prefix)
['Hungarian', 'Chinese', 'Peruvian']

In [114]: print(dragon_suffix)
['Horntail', 'Fireball', 'Vipertooth']

In [115]: f.close()
```

`pickle.load()`函数接受文件对象作为参数，并返回（或 unpickle）第一个 pickled 对象，将其赋值给变量`dragon_prefix`。下一次调用`pickle.load()`返回下一个 pickled 对象。这里需要注意的一点是，你不需要知道列表的原始名称（如`dragon_prefix`）来提取数据。你可以将它们命名为`poodledoodle`和`snickerdoodle`，你仍然会以相同的顺序检索到相同的列表。

但是如果你想以其他顺序检索 pickled 对象呢，比如只检索 dragon 后缀？为此，你需要`shelve`模块，它将 pickling 更进一步。

### 存放 Pickled 数据

*数据库*是用于存储数据的特殊文件。大多数数据库类似于 Python 字典，因为它们将键映射到值。然而，与字典不同的是，数据库在程序结束后仍然存在。

Python 自带`dbm`模块用于创建和更新数据库文件。不过，该模块有一个限制，即其键和值必须是字符串或字节。`pickle`模块通过将多种数据类型转换为适合在数据库中使用的字符串来帮助克服这一限制。

由于在数据库中存储非字符串对象的需求非常普遍，该功能已被整合到一个名为`shelve`的模块中，该模块帮助你在文件中存储和访问 pickled 对象。它建立在`pickle`之上，并实现了一个序列化字典，其中对象使用由字符串组成的关联键进行 pickle。这些键让你可以加载你的 shelved 数据文件并随机访问由 pickled 对象组成的值。


 
 `shelve` 模块生成一个 `shelf`，它是一个持久化的、类似字典的对象。虽然可以直接对字典进行 pickle 操作，但使用 `shelve` 模块更加节省内存。

**注意**

*由于此过程涉及 `pickle` 模块，加载 shelf 可能会执行意外代码，因此从不可信来源加载 shelf 是不安全的。*

让我们使用上一节中的龙数据来了解 shelve 的工作原理：

```
In [116]: import shelve

In [117]: s = shelve.open('dragon_shelf', 'c')

In [118]: type(s)
Out[118]: shelve.DbfilenameShelf
```

导入模块后，我们使用 `shelve.open()` 方法在当前工作目录中创建了一个名为 `dragon_shelf` 的新 shelf，将其赋值给变量 `s`，然后获取了 `s` 的数据类型。为了创建这个 shelf，我们使用了 `'c'` 访问模式。其他 shelve 访问模式列在表 12-9 中。

**表 12-9：** Shelve 访问模式

| **模式** | **说明** |
| --- | --- |
| `'c'` | 打开一个 shelf 进行读写，必要时创建它 |
| `'n'` | 创建一个新的空 shelf 用于读写，需要时覆盖 |
| `'r'` | 以只读方式打开现有的 shelf |
| `'w'` | 以读写方式打开现有的 shelf |

现在，让我们使用键值组合将龙数据添加到 shelf 中。这将在后台对数据进行 pickle 操作。虽然我们在这里创建了列表，但也可以像之前 `pickle.dump()` 示例中那样，使用已赋值给列表的变量名。

```
In [119]: s['prefix'] = ['Hungarian', 'Chinese', 'Peruvian']

In [120]: s['suffix'] = ['Horntail', 'Fireball', 'Vipertooth']

In [121]: s.close()
```

关闭 shelf 会通过确保内存缓存或缓冲区中的任何数据都写入磁盘来*同步*数据。然后通过清除缓存来释放系统资源。

这里需要注意两点：`shelve` 会自动为文件名添加 `.dat` 扩展名，并且会创建支持 shelf 的附加文件（在图 12-4 中以灰色高亮显示）。这些附加文件因操作系统而异。例如，在 macOS 上，你可能只会看到一个名为 `dragon_shelf.db` 的文件。

![Image](img/12fig04.jpg)

*图 12-4：Windows 中与 dragon_shelf 相关的文件*

**注意**

*Spyder 文件资源管理器中的二进制文件图标上带有"01"。文本文件图标使用两条直线。*

现在，让我们重新打开 shelf 并检索一些数据：

```
In [122]: s = shelve.open('dragon_shelf', 'r')

In [123]: type(s['prefix'])
Out[123]: list

In [124]: print(f"Dragon suffixes: {s['suffix']}")
Dragon suffixes: ['Horntail', 'Fireball', 'Vipertooth']

In [125]: s.close()
```

以只读模式打开 `dragon_shelf` 文件后，你可以看到 `prefix` 键引用的是一个列表对象。你也可以先打印后缀列表，尽管它是第二个加载到 shelf 中的列表。这与上一节中的 `pickle.load()` 方法形成对比，后者按顺序返回 pickle 对象。

## 使用 `with` 语句关闭 Shelves

存储大量数据可能会占用大量内存，因此在完成操作后关闭 shelf 非常重要。因为这很容易被忽略，Python 允许你在打开 shelf 时使用 `with` 语句，以便在某些操作后自动关闭文件。以下是一个示例：

```
In [126]: with shelve.open('dragon_shelf', 'r') as s:
     ...:     print(type(s['prefix']))
<class 'list'>
```

由于 `with` 语句在其代码块执行后关闭了 shelf，后续对 `s` 的操作将引发 `ValueError`：

```
ValueError: invalid operation on closed shelf
```

## 使用 Shelve 方法

Shelf 对象支持字典支持的大多数方法和操作（表 12-10）。这是有意设计的，旨在方便从基于字典的脚本过渡到需要持久化存储的脚本。

如果你忘记了 shelf 中的键名，或者正在使用不是你创建的 shelf，可以使用 `keys()` 方法来检索名称。注意，你需要使用 `list()` 函数将输出转换为列表：

```
In [127]: with shelve.open('dragon_shelf', 'r') as s:
     ...:     print(list(s.keys()))
['prefix', 'suffix']
```

**表 12-10：** Shelve 模块方法

| **方法** | **说明** |
| --- | --- |
| `close()` | 同步并关闭 shelf 对象 |
| `get()` | 返回与键关联的 shelf 值 |
| `items()` | 将 shelf 的键值对作为元组返回 |
| `keys()` | 返回 shelf 键的列表 |
| `pop()` | 移除指定的 shelf 键并返回关联的 shelf 值 |
| `sync()` | 如果 shelf 以 writeback 设置为 True 打开，则写回缓存中的所有条目 |
| `update()` | 从另一个字典或可迭代对象更新 shelf |
| `values()` | 返回 shelf 值的列表 |

其他一些方法返回可迭代对象，你可以对其进行循环遍历。以下是使用 `items()` 方法的示例，该方法将键值对作为元组返回：

```
In [128]: with shelve.open('dragon_shelf', 'r') as s:
     ...:     print(s.items())
ItemsView(<shelve.DbfilenameShelf object at 0x000001D3956BAF70>)
```

打印输出得到了一个对象名称，而不是你可能预期的键值对。要获取键值元组，请对输出进行循环遍历，如下所示：

```
In [129]: with shelve.open('dragon_shelf', 'r') as s:
     ...:     for item in s.items():
     ...:         print(item)
('prefix', ['Hungarian', 'Chinese', 'Peruvian'])
('suffix', ['Horntail', 'Fireball', 'Vipertooth'])
```

你可以在 *[`docs.python.org/3/library/shelve.html`](https://docs.python.org/3/library/shelve.html)* 上阅读更多关于 `shelve` 及其方法的信息。

## 使用 JSON 存储数据

使用 `json` 模块 (*[`docs.python.org/3/library/json.html`](https://docs.python.org/3/library/json.html)*)，你可以将数据存储为单个可读的字符串。以下是存储在 JSON 格式中的 Python 字典示例：

```
'{″key1″: ″value1″, ″key2″: ″value2″, ″key3″: ″value3″}'
```

它看起来就像一个普通的 Python 字典，但有一点不同：它被单引号括起来，使整个内容成为一个字符串。

与 `pickle` 和 `shelve` 相比，`json` 模块提供了一种更快、更安全的方式来存储和检索复杂的 Python 数据类型。然而，它支持的数据类型比 `pickle` 少，因为它仅限于字典、列表、空值、布尔值、数字（整数和浮点数）、字符串和 JSON 对象。

JSON 还将帮助你访问万维网上的信息。作为一种轻量级的数据交换格式，JSON 易于人类阅读，也易于机器解析，许多网站的 API 都使用 JSON 格式来传递数据。

### 以 JSON 格式保存数据

要了解 `json` 的工作原理，让我们为三种著名航天器的乘员容量创建一个 Python 字典，并将其保存为 JSON 格式。在控制台中输入以下内容：

```
In [130]: import json

In [131]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [132]: crew
Out[132]: {'Mercury': 1, 'Gemini': 2, 'Apollo': 3}

In [133]: capsules_data = json.dumps(crew)

In [134]: capsules_data
Out[134]: '{"Mercury": 1, "Gemini": 2, "Apollo": 3}'

In [135]: with open('capsules_data.json', 'w') as f:
    ...:      f.write(capsules_data)
```

`json.dumps()` 方法将字典转换为 JSON 字符串。你可以像以前一样，使用 `open()` 函数以写入模式将 JSON 字符串写入持久化文件。新的 `capsules_data.json` 文件应该会出现在 Spyder 文件资源管理器窗格中（图 12-5）。

![Image](img/12fig05.jpg)

*图 12-5：文件资源管理器窗格中的 capsules_data.json 文件*

注意 Spyder 如何使用特殊图标来表示该文件。由于它是可读的，你可以像打开文本文件一样打开并阅读其内容。

### 加载 JSON 格式的数据


 
现在，让我们打开、加载并使用 JSON 文件。我们将继续在控制台中操作，但以下示例也可以轻松地在文本编辑器或 Jupyter Notebook 中保存的程序中完成：

```
In [136]: with open('capsules_data.json', 'r') as f:
     ...:     crew = json.load(f)

In [137]: print(f"The Mercury capsule had {crew['Mercury']} seat.")
The Mercury capsule had 1 seat.

In [138]: print(f"The Apollo capsule had {crew['Apollo']} seats.")
The Apollo capsule had 3 seats.
```

### 以 JSON 格式保存元组

JSON 格式中没有元组的概念。如果你以 JSON 格式保存元组，你会得到一个列表。在控制台中输入以下内容以查看示例：

```
In [139]: import json

In [140]: t = (1, 2, 3)

In [141]: type(t)
Out[141]: tuple

In [142]: t_json = json.dumps(t)

In [143]: t_json
Out[143]: '[1, 2, 3]'

In [144]: t2 = json.loads(t_json)

In [145]: t2
Out[145]: [1, 2, 3]

In [146]: type(t2)
Out[146]: list
```

在简单情况下，你可以通过将输出转换回元组来处理这个问题：

```
In [147]: t2 = tuple(t2)

In [148]: t2
Out[148]: (1, 2, 3)

In [149]: type(t2)
Out[149]: tuple
```

对于更复杂的情况，你可以在线搜索如何在 JSON 中使用元组。

### 打开文件时捕获异常

读写文件属于用户交互的范畴，正如我们在第 10 章中看到的，当用户参与时，很多事情都可能出错。对于文件操作，这些问题包括尝试打开不存在的文件或使用不存在的路径、尝试在没有适当权限的情况下打开文件或文件夹、尝试打开文件夹而不是文件，等等。

这些问题无法在你的代码中修复，但你可以捕获这些异常并向用户提供一些有用的建议，而不是让程序崩溃并在屏幕上乱码。

大多数常见的文件加载错误都属于名为 `OSError` 的操作系统异常类。这些错误如表 12-11 所示。

**表 12-11：** 与文件加载相关的常见错误

| `Class` | `Subclass` |
| --- | --- |
| `BlockingIOError` |  |
| `ChildProcessError` |  |
| `ConnectionError` | `BrokenPipeError` |
| `ConnectionError` | `ConnectionAbortedError` |
| `ConnectionError` | `ConnectionRefusedError` |
| `ConnectionError` | `ConnectionResetError` |
| `FileExistsError` |  |
| `FileNotFoundError` |  |
| `InterruptedError` |  |
| `IsADirectoryError` |  |
| `NotADirectoryError` |  |
| `PermissionError` |  |
| `ProcessLookupError` |  |
| `TimeOutError` |  |

以下是一个示例，我们使用 `OSError` 来捕获由不存在的文件（`fluffybunnyfeet.lol`）引发的异常。关于使用 `try` 和 `except` 的复习，请参阅第 10 章。

```
In [150]: try:
     ...:     with open('fluffybunnyfeet.lol', 'r') as f:
     ...:         data = f.read()
     ...: except OSError as e:
     ...:     print(e)
     ...: else:
     ...:     print('File successfully loaded.')
     ...: finally:
     ...:     print('File load process complete.')
[Errno 2] No such file or directory: 'fluffybunnyfeet.lol'
File load process complete.
```

`except` 子句打印了一条有用的消息，告知用户文件不存在（因为这是一个 `FileNotFoundError`）。`finally` 子句让用户知道文件加载过程已终止。注意，`finally` 块无论结果如何都会执行，而 `else` 代码块仅在成功时执行。

以下是使用我们之前创建的 `haiku.txt` 文件成功完成的示例：

```
In [151]: try:
     ...:     with open('haiku.txt', 'r') as f:
     ...:         data = f.read()
     ...: except OSError as e:
     ...:     print(e)
     ...: else:
     ...:     print('File successfully loaded.')
     ...: finally:
     ...:     print('File load process complete.')
File successfully loaded.
File load process complete.
```

有关 Python 内置异常的更多信息，请访问文档 [`docs.python.org/3/library/exceptions.html`](https://docs.python.org/3/library/exceptions.html)。

### 其他存储解决方案

如果你的数据足够复杂，可能需要更强大的存储解决方案。*可扩展标记语言（XML）* 旨在存储和传输中小量的数据，广泛用于共享结构化信息。*YAML* 是另一种人类可读的数据序列化语言，用于配置文件以及数据被存储或传输的应用程序中。与 XML 相比，它的语法更简洁。*SQLite* 是一种轻量级数据库，可以提供零配置的关系数据库管理系统。*分层数据格式（HDF5）* 用于存储大量科学数组数据。涵盖这些存储系统超出了本书的范围，但你可以在网上找到关于每种系统的大量信息。

## 测试你的知识

11. 判断正误：`shelve` 模块帮助你在文件中存储和访问腌制对象。

12. 在本章讨论的保存和加载复杂数据的方法中，最安全的是：
    a. Pickling
    b. Syncing
    c. JSON format
    d. Shelving

13. 重写本章"使用 JSON 存储数据"部分中的乘员容量程序，使其自动打印太空舱名称以及语法正确的"seat"版本（`seat` 或 `seats`），具体取决于乘员人数。

14. 使用控制台调查 JSON 如何处理引号。使用列表 `["don't", "do"]` 和 `['don\'t', 'do']`。

15. 用于打开和关闭文件的 Python 内置异常属于哪个异常类？
    a. `IOError`
    b. `FileNotFoundError`
    c. `PermissionError`
    d. `OSError`

16. 使用 Python 模块将 `lines.txt` 文件的副本移动到 `test1` 文件夹，然后将其归档为 ZIP 文件。

## 总结

文件让你能够以持久且可共享的方式保存你的工作——包括你在程序中赋值的变量。要处理文件，你需要对计算机的文件系统如何工作、如何操作目录路径以及如何打开、读取和写入文件有基本的了解。

*绝对*目录路径是指从根目录开始的完整目录路径（例如 Windows 上的 `C:\`）。*相对*目录是相对于当前工作目录定义的。你可以使用快捷方式，例如 `.` 表示绝对目录，`.` 表示当前工作目录，使目录操作更加便捷。

Python 内置的 `os`、`pathlib` 和 `shutil` 模块包含用于处理文件和文件夹的有用高级方法。然而，这些方法执行时不会发出警告，因此在移动、重命名或删除数据时需要小心。

Python 还有其他用于处理人类可读文本文件的内置工具。要读取文件，首先必须使用 `open()` 函数将其作为文件对象打开。然后可以在此对象上调用 `read()` 和 `readlines()` 等方法。要写入文件，必须以写入模式打开它，然后调用 `write()` 和 `writelines()` 等方法。要向现有文件添加数据而不覆盖其内容，必须以追加模式打开它。

完成文件操作后，应始终关闭文件以释放系统资源并保护文件不被意外覆盖。你可以使用 `close()` 方法手动关闭文件，或者使用 `with` 语句自动关闭文件。

更复杂的数据，如 Python 字典和列表，可以使用 `pickle` 模块以二进制格式保存，或使用 `json` 模块以人类可读的字符串形式保存。`shelve` 模块帮助你在 *shelf* 文件中存储和访问腌制对象，这是一个持久的、类似字典的对象，为每个腌制对象分配一个唯一的 *key* 名称。使用 JSON 格式比腌制更快、更安全，但并非所有 Python 对象和数据类型都能用 JSON 存储。


 
 虽然理解使用 Python 进行文件和文件夹管理的基本工具很重要，但如果你的大部分工作涉及存储在磁盘上的数据，你会想要了解 `Python Data Analysis Library`，也就是众所周知的 `pandas`。这个库包含高级工具，用于将数据从磁盘移入 Python 数据结构，以及反向操作。它支持多种文件格式，包括 Excel、CSV、TXT、SQL、HTML、JSON、Pickle 和 HDF5。我们将在第 15 章和第 20 章中介绍 `pandas`。

# 13 面向对象编程

![image](img/common.jpg)

到目前为止，在本入门教程中，你一直在使用围绕执行操作和评估逻辑构建的过程式编程技术来编写代码。你已经学会了如何使用函数和模块来组织代码，并使用内置数据类型来组织数据。在本章中，你将学习如何使用面向对象编程来定义自己的类型，以组织代码和数据。

`面向对象编程（OOP）`是一种语言模型，它让你将相关数据与作用于该数据的功能捆绑在一起。数据由 `属性`（类似于变量）组成，由 `方法`（类似于函数）操作。这些"捆绑包"形成了称为 `类` 的自定义数据类型。类帮助你把程序分成不同的部分，分别处理不同的信息，而不是让所有内容混成一个无结构的混乱。

类让你创建具有特定属性和行为的独立 `对象`。使用类模板，你可以高效地"批量生产"多个对象，就像一套蓝图让你建造多辆相同的汽车一样。每辆汽车一开始都具有相同的属性，如颜色和里程，以及相同的方法，如加速和制动，但出厂后这些可能会改变。有些汽车可能被重新喷漆，有些可能失去四轮定位而向左偏，它们的里程也会有所不同，等等。

在本章中，你将学习如何定义创建对象的类，为对象编写属性和方法，然后实例化这些对象。你还将编写从其他类继承属性和方法的类，并使用数据类来减少代码冗余。这个主题的介绍应该能让你理解 OOP 的基础知识，并认识到作为程序员如何从中受益。

## 何时使用 OOP

当你编写大型、复杂的程序时，OOP 更容易被理解，因为它帮助你结构化代码，使其分成更易于理解的小部分。它还减少了代码重复，使代码更易于维护、更新和重用。因此，现在大多数商业软件都是使用 OOP 构建的。

因为 Python 是一种面向对象编程语言，你已经在使用由他人定义的对象和方法了。但与 Java 等语言不同，Python 并不强迫你在自己的程序中使用 OOP。它提供了使用其他方法（如过程式或函数式编程）来封装和分离抽象层的方式。

拥有这种选择很重要。如果你在小型程序中实现 OOP，大多数程序会感觉过度设计。正如计算机科学家 Joe Armstrong 所说："面向对象语言的问题在于它们带着所有这些隐式环境。你想要一根香蕉，但得到的是一只拿着香蕉的大猩猩和整个丛林！"

作为科学家或工程师，你可以在没有 OOP 的情况下完成很多工作，但这并不意味着你应该忽视它。OOP 使得同时模拟许多对象变得容易，比如一群鸟或一个星系团。当需要操作的事物（如 GUI 按钮或窗口）必须在计算机内存中持久存在很长时间时，它也很重要。而且因为你将遇到的大多数科学包都是使用 OOP 构建的，你会想要对这种范式有不止肤浅的了解。

## 创建新的 Spyder 项目

让我们创建一个新的 Spyder 项目来在本章中使用。如果你需要复习 Spyder 项目，请参阅第 68 页上的"使用项目文件和文件夹"。

首先从你的 `base`（根）环境启动 Spyder（可以从开始菜单或 Anaconda Navigator 启动）。在开始窗口中，这可能显示为 `Spyder (anaconda3)`。关于 `conda` 环境的复习，请参阅第 2 章。

接下来，在顶部工具栏上，点击 `Projects` ▸ `New Project`。在打开的 Create New Project 对话框中（图 13-1），确保 Location 框包含你的主目录，将 Project name 设置为 `oop`，然后点击 `Create` 按钮。

![Image](img/13fig01.jpg)

*图 13-1：Spyder 创建新项目对话框*

你现在应该在 Spyder 的文件资源管理器窗格中看到这个新文件夹。

为了方便起见，我们将使用位于 `anaconda3` 文件夹中的默认 `conda` 环境文件夹来存放第三方库。如果你想使用与此项目关联的环境文件夹，请参阅第 37 页上"指定环境的位置"中的说明。

## 定义护卫舰类

演示 OOP 比谈论它要容易得多，所以让我们构建一些可能在（非常）简单的战争游戏模拟器中使用的船只对象。每种独特的船只类型都需要自己的类，该类可以生成该船只类型的多个版本。然后我们可以独立跟踪和操作这些对象中的每一个。使用 OOP，船只类、船只对象以及作用于这些对象的方法之间的关系将是清晰、合乎逻辑且紧凑的。

让我们开始定义一个类来构建最常见的战舰类型，称为"护卫舰"（图 13-2）。护卫舰设计为快速、机动且多用途，用于护航和保护大型舰艇免受空中、水面和水下威胁。

![Image](img/13fig02.jpg)

*图 13-2：巴西塔曼达雷级护卫舰*

要建造护卫舰，你需要一个虚拟造船厂，所以在你的 `oop` 项目中，打开 Spyder 的文本编辑器并创建一个名为 `ships.py` 的新文件。将其保存在你喜欢的任何位置。

要作为护卫舰的蓝图，使用 `class` 语句定义一个 `Frigate` 类。在 `class` 关键字之后，输入类的名称，后跟括号：

```
class Frigate(object):
    designation = 'USS'

    def __init__(self, name):
        self.name = name
        self.crew = 200     
        self.length_ft = 450
        self.tonnage = 5_000
        self.fuel_gals = 500_000
        self.guns = 2
        self.ammo = self.guns * 300
        self.heading = 0
        self.max_speed = 24
        self.speed = 0
```

根据 PEP 8 风格指南，类名应该使用首字母大写。如果你需要使用多个单词，请使用 `CapWords` 约定，即每个新单词都大写，单词之间没有空格（也称为 `CamelCase`）。

`Frigate` 类使用单个参数 `object`。这个 `object` 参数代表 Python 中所有类型的基类。因为 `object` 是默认参数，所以在定义类时可以省略显式声明它。

接下来，将字符串 `USS`（代表"United States Ship"，即美国海军舰艇）赋值给一个名为 `designation` ➊ 的属性。这是船名的前缀。你也可以使用 `HMS`（"Her Majesty's Ship"，英国皇家海军舰艇）、`INS`（"Indian Naval Ship"，印度海军舰艇）或你喜欢的任何前缀。在 Python 中，属性是与对象关联的任何变量。与函数一样，类会为属性创建一个新的局部命名空间。

类也是对象，所以它们可以有自己的属性。`类属性` 对从该类创建的所有对象都是通用的，行为有点像全局变量。在这种情况下，你建造的所有护卫舰都将具有 "`USS`" 的命名，例如 "`USS Saratoga`"。类属性是高效的，因为它们让你将共享属性存储在单个位置。


 
接下来，你定义一个*初始化*方法 ➋，用于为对象设置初始属性值。方法就是定义在类内部的函数。`__init__()` 方法是一个特殊的内置方法，Python 会在创建新对象时自动调用它。在本例中，它接受两个参数：`self` 和对象的名称，名称可以是你想给这艘船起的任何名字。

**注意**

*`__init__()` 方法是一个 dunder（双下划线）方法，意味着它的名称前后都有双下划线。它们也被称为魔术方法或特殊方法，让你能够创建行为类似于 Python 原生数据结构（如列表、元组和集合）的类。它们也是运算符重载和其他函数行为定制背后的奥秘。例如，当你调用内置的 `len()` 函数时，实际上会在后台调用一个 `__len__` 方法。*

每个类方法的第一个参数，包括 `__init__()`，始终是对类当前实例的引用，按照惯例称为 `self`。（新创建的对象被称为类的*实例*，而设置实例的初始值和行为的过程称为*实例化*。）

你可以将 `self` 视为你将给对象起的实际名称的占位符。如果你创建一艘船对象并将其命名为 "Intrepid"，那么 `self` 就会变成 `Intrepid`。`self.speed` 属性将成为 "Intrepid 的速度" 的引用。如果你再实例化另一艘名为 "Indefatigable" 的船对象，那么该对象的 `self` 就会变成 `Indefatigable`。这样，`Intrepid` 对象的速度属性的作用域就与 `Indefatigable` 对象的作用域保持分离。

现在是时候为护卫舰列出一些属性了。你需要给每艘船起一个名字，以便区分不同的船。你还需要指定关键操作和战斗特性的值，如燃料、航向和速度。由于这些属性与类的实例相关联，它们被称为*实例属性*，并在 `__init__()` 方法内赋值（使用 `self.name = name` 这样的代码）。

其中一些属性，如炮的数量和船的长度，代表每艘船共有的、不应随时间改变的值。然而，最好不要将这些设为*类*属性，因为它们*可能*会改变。例如，某艘船可能会额外装备一门实验性火炮，或者其直升机甲板可能会从船尾延伸出去。其他属性如航向和速度代表*预期*会改变的占位符。一般来说，你应该将属性设置为良好的默认值，例如将燃料箱加满。

**注意**

*虽然可以稍后使用方法来分配新属性，但最好在 `__init__` 方法中将它们全部初始化。这样，所有可用的属性都方便地列在一个易于找到的位置。*

花点时间浏览一下初始化方法中的属性列表。为简洁起见，我省略了一些在真实模拟中可能需要的属性，如船只的当前位置、当前"生命值"以及倒车速度的最大限制。你甚至可能想要为建造和运营船只设置"成本"属性，迫使你保持在预算之内。

还要注意，你可以在赋值属性时使用表达式，就像使用变量时一样。例如，我们假设这艘船为每门大炮携带 300 发弹药 ➌。

现在让我们定义一些方法来驾驶船只和开炮。

## 定义实例方法

*实例方法*访问或修改对象的状态。它们必须有一个 `self` 参数来引用当前对象。

让我们定义一个 `helm()` 方法来设置船的航向和速度，并将速度限制在最大值以内。在文本编辑器中，输入以下内容（`def` 语句相对于类定义应缩进四个空格）：

```
 def helm(self, heading, speed):
     ➊ self.heading = heading
        self.speed = speed
        if self.speed > self.max_speed:
         ➋ self.speed = self.max_speed
        print(f"\n{self.name} heading = {self.heading} degrees")
        print(f"{self.name} speed = {self.speed} knots")
```

除了 `self` 参数外，你还需要向该方法传递一个航向角（0 到 359 度之间）和一个速度（以节为单位）。

方法定义内部的代码使用传递给它的参数值来更新对象的现有属性。要访问和更改属性，请使用点号表示法。你之前已经使用过这种语法来调用 `os` 和 `random` 等模块中的方法。要覆盖最初在 `__init__()` 方法中分配的航向和速度属性，只需将它们设置为传递给方法的值 ➊。

此时，你需要验证用户输入。确保速度值不超过船只的最大速度。将 `self.speed` 属性与 `self.max_speed` 属性进行比较。如果更大，则将其设置为 `self.max_speed` ➋。通过打印航向和速度到屏幕上来完成该方法。

现在，让我们定义一个名为 `fire_guns()` 的方法，一次性发射所有大炮。除了 `self` 之外，你不需要向该方法传递任何参数：

```
 def fire_guns(self):
      ➌ if self.ammo >= self.guns:
            print("\nBOOM!")
          ➍ self.ammo -= self.guns
            print(f"\n{self.name} ammo remaining = {self.ammo} shells")
        else:
            print("\nInsufficient ammunition!")
```

首先，检查弹药是否耗尽 ➌。如果没有，打印 "BOOM!"。然后，将 `self.ammo` 属性减少大炮的数量（`self.guns`）➍，并显示剩余弹药数量。否则，打印弹药不足的消息。

这里需要注意的一点是，我们定义的方法都没有返回任何内容。相反，它们直接就地更改属性值。这种行为与在函数中修改全局变量的不明智技术非常相似（参见第 12 章）。然而，这些方法之所以可接受，是因为这些属性存在于类的保护伞下，而不是在全局命名空间中。由于更改被限制在类的局部命名空间内，因此比使用全局变量更容易跟踪和调试问题。

## 实例化对象和调用实例方法

我们已经定义了 `Frigate` 类以及一些用于操作 `Frigate` 对象的方法。现在，让我们实例化一艘船并开始使用它。将以下代码不加缩进地添加到 *ships.py* 中并保存文件：

```
garcia = Frigate('garcia')
print(f"\n----------{Frigate.designation} {garcia.name.upper()}----------")
print(f"\nCrew complement = {garcia.crew}")
garcia.fire_guns()
garcia.fire_guns()
garcia.helm(heading=180, speed=30)
```

这段代码首先实例化一个名为 "Garcia" 的新 `Frigate` 对象，并将其赋值给 `garcia` 变量。然后打印船名，调用内置的 `upper()` 方法以大写字符打印。

注意，这段代码通过使用类名（`Frigate.designation`）访问 `designation` 类属性来打印 "USS" 标识。你可能已经注意到，在这里直接输入 "USS" 会比访问 `designation` 属性更容易。我们使用这个属性是为了演示类属性的工作原理，但也是为了强调类属性的一个常见问题：在很多情况下，你可以找到同样好的替代方案来避免使用它们。

接下来，代码打印船员编制，使用点号表示法访问 `crew` 属性。最后，它开炮两次，然后改变船只的方向和速度。

如果你运行该文件，应该会得到以下输出：

```
----------USS GARCIA----------

Crew complement = 200

BOOM!

garcia ammo remaining = 598 shells

BOOM!

garcia ammo remaining = 596 shells

garcia heading = 180 degrees
garcia speed = 24 knots
```


 
使用我们的 `Frigate` 类模板，我们可以创建任意数量的舰船。让我们再创建一艘名为 "Boone" 的舰船。在文本编辑器中输入以下内容并保存：

```
boone = Frigate('Boone')
print(f"\n----------{Frigate.designation} {boone.name.upper()}----------")
boone.fire_guns()
boone.fire_guns()
boone.helm(heading=270, speed=-1)
```

现在运行它，可以看到如下输出：

```
----------USS BOONE----------

BOOM!

Boone ammo remaining = 598 shells

BOOM!

Boone ammo remaining = 596 shells

Boone heading = 270 degrees
Boone speed = -1 knots
```

你现在拥有了两艘使用相似代码但具有不同速度和航向的舰船。借助 `Frigate` 类和面向对象编程，你可以轻松创建并追踪数百艘具有数十种属性的舰船。

## 测试你的知识

1. 面向对象编程通过以下方式使代码更易于阅读、维护和更新：

a. 消除对函数的需求

b. 减少代码重复

c. 使用方法代替函数

d. 为大猩猩提供香蕉

2. 从类创建的对象的名称是什么：

a. 子类

b. 属性

c. 实例

d. 方法

3. 判断正误：方法是在类中定义并使用点号表示法调用的函数。

4. 在面向对象编程中，你可以将 `self` 参数视为：

a. 被调用类名称的占位符

b. 被调用方法名称的占位符

c. 被创建对象名称的占位符

d. 以上全部

5. 编写一个 `Parrot` 类，包含 `name`、`color` 和 `age` 属性，以及用于尖叫和"鹦鹉学舌"（重复）输入的方法。

## 使用继承定义导弹护卫舰类

如今，战舰上的火炮已基本被导弹系统所取代（图 13-3）。我们可以通过继承技术，简单地改装现有的 `Frigate` 类来构建新型导弹护卫舰。

![Image](img/13fig03.jpg)

*图 13-3：护卫舰 HMS Iron Duke 发射其鱼叉反舰导弹系统*

*继承*是面向对象编程中的一个关键概念，它允许你基于现有的父类或祖先类定义新的子类。（技术上，原始类称为*基类*或*超类*。新类称为*派生类*或*子类*。）新的子类继承现有超类的所有属性和方法。这使得通过添加子类特有的新属性和方法来复制和扩展现有基类变得十分容易。

让我们创建一个名为 `GMFrigate` 的新型导弹类，它继承并修改我们当前的 `Frigate` 类。在你的 `ships.py` 程序底部输入以下内容：

```
class GMFrigate(Frigate):
 ➊ designation = Frigate.designation

    def __init__(self, name):
     ➋ Frigate.__init__(Frigate, name)
     ➌ self.missiles = 100 
        self.ammo = self.guns * 100

    def fire_missile(self):
        if self.missiles > 0:
            print("\nSSSSSSSSSSSttttt!")
            self.missiles -= 1
            print(f"\n{self.name} missiles remaining = {self.missiles}")
        else:
            print("\nMissiles depleted")
        self.missiles -= 1
```

要创建子类，需要向 class Translator: 语句传递父类或超类的名称，在本例中是 `Frigate`。请记住，当你最初定义 `Frigate` 时，你向它传递了 `object`。这意味着 `Frigate` 继承自 `object` 类，而 `object` 类是所有 Python 对象的根。`object` 类提供了所有派生类可能需要的通用方法的默认实现。现在通过传递 `Frigate` 而不是 `object`，你可以获得 `object` 下的属性和方法，以及你添加到 `Frigate` 类中的新属性和方法。

导弹护卫舰将与护卫舰具有相同的 "USS" 称谓，因此使用点号表示法引用 `Frigate` 类属性，将 `designation` 类属性赋值为相同的 `Frigate` 类属性 ➊。你可以跳过这一步，在需要时直接使用 `Frigate.designation` 属性，但通过显式重新赋值类属性，可以增加代码的清晰度。

接下来，我们为 `GMFrigate` 类定义 `__init__()` 初始化方法，它与 `Frigate` 类一样，具有 `self` 和 `name` 参数。在其下方，我们调用 `Frigate` 类的初始化方法 ➋，并向它传递 `Frigate` 而不是 `self`，以及一个 `name` 参数。传入 `Frigate` 类使你可以访问 `Frigate.__init__()` 方法中的所有属性，因此你不需要重复任何代码，例如 `crew`、`tonnage`、`guns` 等。

如果你不为子类定义 `__init__()` 方法，它将使用父类的 `__init__()` 方法。如果你想覆盖父类中的某些属性值，或添加新属性，则需要为子类包含一个 `__init__()` 方法，正如我们在这个例子中所做的。

我们原始的护卫舰类没有考虑导弹，因此添加一个新的 `self.missile` 属性 ➌。将导弹配备数量设置为 100。由于这些导弹占用空间，你用于其他弹药的空间就减少了，因此*覆盖* `self.ammo` 属性，将其设置为枪支数量的 100 倍，而不是之前使用的 300 倍 Ling: 请注意，这不会影响直接从原始 `Frigate` 类实例化的舰船的弹药数量；它们将使用超类的弹药设置。

你的舰船需要一种发射导弹的方式，因此定义一个名为 `fire_missile()` 的新方法，它的行为与你之前定义的 `fire_guns()` 类似，但一次只发射一枚导弹。

### 实例化新型导弹护卫舰对象

你现在可以实例化一艘新型导弹护卫舰。让我们将其命名为 "Ticonderoga"：

```
ticonderoga = GMFrigate('Ticonderoga')
print(f"\n------{ticonderoga.designation} {ticonderoga.name.upper()}------")
for _ in range(3):
    ticonderoga.fire_guns()
ticonderoga.fire_missile()
ticonderoga.helm(95, 22)
```

这段代码生成以下输出：

```
------USS TICONDEROGA------

BOOM!

Ticonderoga ammo remaining = 198 shells

BOOM!

Ticonderoga ammo remaining = 196 shells

BOOM!

Ticonderoga ammo remaining = 194 shells

SSSSSSSSSSSttttt!

Ticonderoga missiles remaining = 99

Ticonderoga heading = 95 degrees
Ticonderoga speed = 22 knots
```

通过让你的新类从 `Frigate` 类继承属性和方法，你能够遵循软件开发的 *DRY*（"不要重复自己"）原则，旨在减少软件模式的重复。然而，你需要小心不要对 `Frigate` 类进行任何更改，除非你也希望这些更改反映在 `GMFrigate` 类中。

**注意**

*Python 允许多重继承，即子类继承自多个父类。这是通过向类定义传递父类的名称（用逗号分隔）来实现的。如果父类中的方法名称不重叠，使用多个父类是直接的。当它们重叠时，Python 使用一种称为方法解析顺序（MRO）的过程来解决。这可能很棘手，因此在大多数情况下，你应该坚持使用单一继承、无继承，或所有父类包含不同属性和方法名称的情况。*

### 使用 super() 函数进行继承

`super()` 内置函数消除了调用基类方法时需要显式调用基类名称的需求。它适用于单一继承和多重继承。例如，在 `GMFrigate` 类定义中，你在 `GMFrigate` 类的 `__init__()` 方法中调用了 `Frigate` 类的 `__init__()` 方法，如下所示：

```
 def __init__(self, name):
        Frigate.__init__(Frigate, name)
```

这让 `GMFrigate` 类继承自 `Frigate`。或者，你可以使用 `super()` 函数，它返回一个代理对象，允许访问基类的方法：

```
 def __init__(self, name):
        super().__init__(name)
```


 
在这种情况下，`super()` 消除了显式调用 `Frigate` 类的需要。在使用单继承时，`super()` 只是引用基类型的一种更花哨的方式。它使代码更易于维护。例如，如果你到处都使用 `super()`，并且想要更改基类的名称（比如从 `Frigate` 改为 `Type26Frigate`），你只需要在定义基类时更改一次名称。

`super()` 的另一个用途是访问在新类中被重写的继承方法。让我们来看一个例子，我们定义一个 `Destroyer` 类，它包含小型护卫舰（另一种战舰类别）上的火炮，以及一些更大的火炮。在文本编辑器中新建一个 `super_destroyer.py` 文件，然后输入以下内容：

```
 class Corvette:
       def fire_guns(self):
           print('boom!')

➊ class Destroyer(Corvette):
       def fire_guns(self):
        ➋ super().fire_guns()
           print('BOOM!')
```

首先，我们定义一个 `Corvette` 类，其中包含一个发射火炮的方法。因为这些火炮相对较小，它们发出小写的 "boom"。接下来，我们定义一个继承自 `Corvette` 类的 `Destroyer` 类 ➊。它有自己的 `fire_guns()` 方法，为其大型火炮打印 "BOOM!"。

要发射驱逐舰上可用的小型火炮，使用 `super()` 函数 ➋。因为 "super" 指的是基类，所以它调用了 `Corvette` 类的 `fire_guns()` 方法。

现在，让我们实例化一艘护卫舰和一艘驱逐舰对象，并发射它们的火炮：

```
print('-----A Corvette-----')
corvette = Corvette()
corvette.fire_guns()

print('\n-----A Destroyer-----')
destroyer = Destroyer()
destroyer.fire_guns()
```

这是输出结果。注意驱逐舰对象打印了两个版本的 "boom"：

```
-----A Corvette-----
boom!

-----A Destroyer-----
boom!
BOOM!
```

**注意**

`super() 的使用存在一些争议。一方面，它使代码更易于维护。另一方面，它使代码不够明确，这违反了 Python 之禅中的教诲"明确优于隐晦"。`

## 对象中的对象：定义 Fleet 类

回到我们的战争游戏模拟，让我们创建一个 `Fleet` 类来操控我们一直在实例化的所有舰船对象。没错：使用面向对象编程，对象可以控制其他对象。

在编辑器中，将以下代码添加到你的 `ships.py` 文件底部：

```
class Fleet():

    def __init__(self, name, list_of_ships):
        self.fleet_name = name
        self.ships = list_of_ships
        self.fleet_heading = 0  
        self.fleet_max_speed = 0  
        self.fleet_speed = 0
```

这个类的初始化方法看起来与 `Frigate` 类的非常相似，只是现在它有一个舰船列表的参数。这将是一个列表数据类型，其项目是之前实例化的舰船对象，比如 `garcia` 和 `boone`。

现在为该类定义一些方法：

```
 def find_fleet_max_speed(self):
     ➊ max_speeds = [ship.max_speed for ship in self.ships]
        print(f'\nMaximum ship speeds = {max_speeds} knots')
     ➋ self.fleet_max_speed = min(max_speeds)
        print(f'Fleet maximum speed = {self.fleet_max_speed} knots')

    def fleet_helm(self, heading, speed):
        self.fleet_heading = heading
        self.fleet_speed = speed
     ➌ if self.fleet_speed > self.fleet_max_speed:
            self.fleet_speed = self.fleet_max_speed
        print(f"\n{self.fleet_name} heading = {self.fleet_heading} degrees")
        print(f"{self.fleet_name} speed = {self.fleet_speed} knots") 
        for ship in self.ships:
            ship.heading = self.fleet_heading
            ship.speed = self.fleet_speed
```

舰队的航行速度不能超过其最慢舰船的速度，因此我们需要定义一个方法来设置舰队的最大速度，就像我们之前对单个舰船所做的那样。第一步是使用列表推导式遍历 `self.ships` 列表中的舰船，并将它们的最大速度（在 `ship.max_speed` 属性中找到）添加到一个名为 `max_speeds` 的新列表中 ➊。

当列表完成后，你打印它，然后将 `self.fleet_max_speed` 属性设置为最慢舰船的最大速度，通过对列表调用内置的 `min()` 函数来找到 ➋。最后通过打印舰队的最大速度属性来结束这个方法。

接下来，定义一个设置舰队航向和速度的方法。同样，这与我们用于设置单个舰船这些值的技术类似。和之前一样，我们将速度限制在最大速度限制内，以防用户输入无效速度 ➌。然后我们打印信息，并遍历 `self.ships` 列表中的每艘舰船，设置其航向和速度。

让我们通过实例化一个由之前创建的 `Garcia`、`Boone` 和 `Ticonderoga` 舰船对象组成的"第七"舰队来测试 `Fleet` 类。输入以下内容，然后保存并运行程序：

```
ships = [garcia, boone, ticonderoga]
seventh = Fleet("Seventh", ships) 
print(f"\nShips in {seventh.fleet_name} fleet:") 
for ship in seventh.ships:
    print(f"\t{ship.name.capitalize()}") 

seventh.find_fleet_max_speed()
seventh.fleet_helm(42, 28)
print(f"\ngarcia helm = {garcia.heading, garcia.speed}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

这会产生以下输出：

```
Ships in Seventh fleet:
     Garcia
     Boone
     Ticonderoga

Maximum ship speeds = [24, 24, 24] knots
Fleet maximum speed = 24 knots

Seventh heading = 42 degrees
Seventh speed = 24 knots

garcia helm = (42, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

由于所有舰船都是护卫舰，它们的最大速度没有区别，但如果你有驱逐舰、航空母舰等，你会在 `max_speeds` 列表中看到不同的值。

有了 `Fleet` 类及其 `fleet_helm()` 方法，你可以同时为舰船分配相同的航向和速度。如果需要，你也可以通过调用单个舰船的 `self.helm()` 方法来覆盖这些设置，像这样：

```
garcia.helm(heading=50, speed=24)
print(f"\ngarcia helm = {garcia.heading, garcia.speed}")
print(f"boone helm = {boone.heading, boone.speed}")
print(f"ticonderoga helm = {ticonderoga.heading, ticonderoga.speed}")
```

现在，Garcia 的航向与舰队其他舰船不同：

```
garcia heading = 50 degrees
garcia speed = 24 knots

garcia helm = (50, 24)
boone helm = (42, 24)
ticonderoga helm = (42, 24)
```

## 使用数据类减少代码冗余

Python 3.7 中引入的内置 `dataclass` 模块提供了一种便捷的方式，使类不那么冗长。虽然数据类主要设计用于存储数据的类，但它们与普通类一样工作，并且可以包含与数据交互的方法。一些用例包括银行账户类、科学文章内容和员工信息。

数据类带有基本的"样板"功能已经实现。你可以直接实例化、打印和比较数据类实例，而且你在类中常见的许多操作，比如基于传递给类的参数来实例化属性，都可以简化为几条基本指令。

**注意**

`代码检查工具通常会抱怨你在一个类中使用了超过七个左右的实例属性。这似乎与数据类的目的相矛盾，因为数据类就是用来存储数据的。此外，在科学领域，这个限制很难遵守，因为通常需要很多属性。虽然可以忽略检查工具的建议，但你仍然应该努力限制每个类的实例属性数量以减少复杂性。你可以将一些作为类属性，将另一些移到父类中，将一些合并为单个属性，等等。`

### 使用装饰器


 
数据类是通过一种名为`decorator`（装饰器）的实用且强大的 Python 工具来实现的。装饰器是一种专门设计用来包裹（封装）另一个函数或类的函数，其目的是改变或增强被包裹对象的行为。它让你无需永久修改对象就能调整其行为。此外，当你需要对多个函数执行相同操作时——例如检查内存使用、添加日志记录或测试性能——装饰器还能帮你避免代码重复。

## 装饰器基础

要了解装饰器的工作原理，我们先定义一个对数字进行平方的函数。然后，再定义一个装饰器函数，对前述结果再次平方。在控制台中输入以下内容：

```
In [1]: def square_it(x):
   ...:     return x**2

In [2]: def square_it_again(func):
   ...:     def wrapper(*args, **kwargs):
   ...:         result = (func(*args, **kwargs))**2 
   ...:         return result
   ...:     return wrapper
```

第一个函数`square_it()`接收一个用`x`表示的数字，并返回其平方。第二个函数`square_it_again()`将作为第一个函数的装饰器，稍微复杂一些。

该装饰器函数有一个`func`参数，代表一个函数。由于函数是对象，你可以将一个函数作为参数传递给另一个函数，甚至可以在一个函数内部定义另一个函数。当我们调用这个装饰器函数时，会将`square_it()`函数作为参数传递给它。

接下来，我们定义一个内部函数，命名为`wrapper()`。由于`square_it()`需要接收参数，因此我们需要通过使用特殊的可变位置参数`*args`和可变关键字参数`**kwargs`来设置内部函数，使其能够处理参数。

在`wrapper()`函数内部，我们调用传递给装饰器的函数（`func`），对其输出结果进行平方运算，将得到的数值赋值给`result`变量，并返回`result`。最后，我们返回`wrapper()`函数。

要使用`square_it_again()`装饰器，需要调用它，将你想要装饰的函数（`square_it()`）传递给它，并将结果赋值给一个变量（`square`），该变量也代表一个函数：

```
In [3]: square = square_it_again(square_it)

In [4]: type(square)
Out[4]: function
```

现在你可以调用这个新函数并传入合适的参数：

```
In [5]: print(square(3))
81
```

在这个例子中，我们手动调用了装饰器函数。这展示了装饰器的工作原理，但略显冗长且曲折。在下一节中，我们将介绍一种更便捷的装饰器使用方法。

## 装饰器的语法糖

在计算机科学中，`syntactic sugar`（语法糖）是指清晰、简洁的语法，它简化了语言，使其对人类用户更加"甜美"。装饰器的语法糖是`@`符号，它必须紧跟在装饰器函数的名称之后。下一行必须是被包裹函数或类的定义语句，如下所示：

```
@decorator_func_name
def new_func():
     do something
```

在这个例子中，`decorator_func_name`代表装饰器函数，`new_func()`是被包裹的函数。`def`语句也可以替换为类定义。

要了解其工作原理，让我们重新创建数字平方的示例。使用方向键在控制台中调出之前定义的`square_it_again()`函数。由于我们必须在定义待包裹函数*之前*调用装饰器，因此与前面的示例相比，我们需要按相反的顺序重写代码。

现在，添加装饰器并在下一行定义`square_it()`函数。注意，使用`@`符号时，装饰器函数名后面不加括号：

```
In [7]: @square_it_again
   ...: def square_it(x):
   ...:     return x**2
```

要使用被装饰的函数，只需调用它并传入一个数字：

```
In [8]: square_it(3)
Out[8]: 81
```

注意，使用`@`装饰器时，我们不需要像`In [3]`中那样使用平方函数。

如果装饰器让你有点头晕，别担心。只要你能打出`@dataclass`，你就能使用数据类。这个装饰器会修改普通的 Python 类，让你可以用更短更简洁的语法来定义它们。

## 定义 Ship 类

要了解数据类的优势，我们先定义一个普通类，然后再用数据类重复同样的练习。我们的目标是创建通用的船只对象，以便在模拟网格上进行跟踪。对于每艘船，我们需要提供名称、分类（如"护卫舰"）、注册国家以及位置。

### 将 Ship 定义为普通类

要定义一个名为`Ship`的普通类，请在文本编辑器中输入以下内容，然后保存为`ship_tracker.py`：

```
class Ship:
 ➊ def __init__(self, name, classification, registry, location):
        self.name = name
        self.classification = classification
        self.registry = registry
        self.location = location
    ➋  self.obj_type = 'ship'
        self.obj_color = 'black'
```

这段代码看起来很像我们之前定义的`Frigate`类。不过，这次`__init__()`方法包含了更多的参数➊。实例化基于该类的对象时，所有这些数据都需要作为参数传递。

注意我们是如何被迫重复代码的：每个参数名称（如`classification`）都要重复三次——一次作为参数，两次在赋值实例属性时。需要传递给方法的数据越多，这种冗余就越严重。

除了传递给初始化方法的参数外，`Ship`类还包含两个"固定"属性，分别表示对象类型➋和颜色。这些属性使用等号赋值，与普通类一样。由于这些属性对于给定对象来说始终相同，因此无需将它们作为参数传递。

现在，让我们实例化一个新的船只对象。输入以下内容，保存文件并运行：

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
print(garcia)
```

这创建了一艘名为`garcia`的美国护卫舰，位于网格位置`(20, 15)`。但当你打印该对象时，输出信息并不太有用：

```
<__main__.Ship object at 0x0000021F5FF501F0>
```

这里的问题在于，打印对象信息需要你定义额外的双下划线方法（dunder methods），如`__str__`和`__repr__`，这些方法返回对象的字符串表示形式，用于信息展示和调试。另一个有用的方法是`__eq__`，它允许你比较类的实例。Python 中的特殊方法列表很长，但表 13-1 中列出了一些基本示例。

**表 13-1：** 基本特殊方法

| **特殊方法** | **说明** |
| --- | --- |
| `__init__(self)` | 从类初始化对象时调用。 |
| `__del__(self)` | 销毁对象时调用。 |
| `__repr__(self)` | 返回用于调试的对象可打印字符串。 |
| `__str__(self)` | 返回用于美观打印对象有用信息的字符串。如果未实现，则改用`__repr__`。 |
| `__eq__(self, other)` | 对两个对象执行等于（`==`）比较。 |

为编写的每个类定义这些方法可能会成为负担，而这就是数据类派上用场的地方。数据类会自动处理与属性和双下划线方法相关的冗余问题。

### 将 Ship 定义为数据类

现在，让我们再次将`Ship`类定义为数据类。在一个名为`ship_tracker_dc.py`（"ship tracker dataclass"的缩写）的新文件中执行此操作：

```
 from math import dist
   from dataclasses import dataclass

   @dataclass
➊ class Ship:
    ➋ name: str
       classification: str
       registry: str
       location: tuple
    ➌ obj_type = 'ship'
       obj_color = 'black'
```

首先导入`math`和`dataclass`模块。我们将使用`math`中的`dist`方法来计算船只之间的距离，并使用`dataclass`来装饰我们的`Ship`类。要使用`dist`，你需要 Python 3.8 或更高版本。


 
接下来，在 `dataclass` 前加上 `@` 符号，使其成为一个装饰器。在下一行定义 `Ship` 类，让装饰器知道它正在包装这个类 ➊。

通常，下一步是使用 `self` 和其他参数来定义 `__init__()` 方法，但数据类不需要这样做。初始化在后台自动处理，无需编写这部分代码。不过，你仍然需要列出属性，只是相比以前冗余少了很多。

对于每个必须作为参数传递的属性，输入属性名，后跟冒号，再跟一个*类型提示* ➋。类型提示，或称类型*注解*，告诉阅读你代码的人应该期望什么类型的数据。静态分析工具可以利用类型提示来检查代码中的错误。类型提示是在 PEP 484 中引入的（[`www.python.org/dev/peps/pep-0484/`](https://www.python.org/dev/peps/pep-0484/)）。

带有类型提示的类变量称为*字段*。`@dataclass` 装饰器会检查类以查找字段。如果没有类型提示，该属性就不会成为数据类中的字段。在这个例子中，`Ship` 类中的所有字段都使用字符串数据类型（`str`），除了 `location`，它使用 `tuple`（用于一对 x, y 坐标）。如需回顾一些常见的数据类型，请参见第 184 页的表 7-5。

**注意**

*你可以在类型注解中使用默认值。例如，`location: tuple = (0, 0)` 会在创建对象时未指定坐标的情况下，将新的 `Ship` 对象放置在 x = 0, y = 0 的位置。然而，当你使用默认参数时，其后的所有参数都必须有默认值。*

因为我们在创建新对象时不需要将 `obj_type` 和 `obj_color` 属性作为参数传递，所以我们使用等号而不是冒号来定义它们，并且没有类型提示 ➌。通过像普通类中那样赋值，每个 `Ship` 对象默认都会被指定为"ship"，并具有用于绘图的一致颜色属性。

数据类可以像普通类一样拥有方法。让我们定义一个计算两艘船之间欧几里得距离的方法。`def` 语句应该相对于类定义缩进四个空格：

```
def distance_to(self, other):
    distance = round(dist(self.location, other.location), 2)
    return str(distance) + ' ' + 'km'
```

`distance_to()` 方法将当前船只对象和另一艘船只对象作为参数。然后它使用内置的 `dist` 方法来获取它们之间的距离。该方法返回两点（x 和 y）之间的欧几里得距离，其中 x 和 y 是该点的坐标。距离以字符串形式返回，这样我们就可以包含对公里的引用。

现在，在没有缩进的全局作用域中，创建三个船只对象，向它们传递以下信息：

```
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```

当你开始输入 `Ship()` 类的参数时，Spyder 文本编辑器中应该会出现一个窗口，提示你正确的输入方式（图 13-4）。

![Image](img/13fig04.jpg)

*图 13-4：Spyder 文本编辑器的弹出窗口，显示 Ship 类中参数的名称和数据类型。*

因为你创建的类在 Python 中是合法的数据类型，它们的行为类似于内置数据类型。因此，Spyder 编辑器会在你创建船只对象时使用类型提示来引导你。在下一章中，我们将探讨如何正确地为类编写文档，以便将图 13-4 中的"无可用文档"消息替换为类的一行摘要，例如"用于在网格上跟踪船只的对象"。

还值得注意的是，你不需要为参数使用正确的数据类型。因为 Python 是一种*动态*类型语言（参见第 7 章第 184 页），你可以将整数作为分类参数赋值，程序仍然会运行。下面是一个错误参数以灰色突出显示的例子（不要将其添加到你的代码中）：

```
test = Ship('Test', 42, 'HMS', (15, 15))
```

**注意**

*尽管 Python 解释器会忽略类型提示，但你可以使用第三方静态类型检查工具，如 Mypy（[`mypy.readthedocs.io/`](https://mypy.readthedocs.io/)），在程序运行之前分析你的代码并检查错误。*

`@dataclass` 装饰器是一个代码生成器，会自动在后台添加方法。这包括 `__repr__` 方法。这意味着当你调用 `print(garcia)` 时，你会获得有用的信息：

```
print(garcia)
Ship(name='Garcia', classification='frigate', registry='USA', location=(20, 15))
```

现在，让我们检查一下数据是否存在以及方法是否有效。添加以下行并重新运行脚本：

```
ships = [garcia, ticonderoga, kobayashi]
for ship in ships:
    print(f"The {ship.classification} {ship.name} is visible.")
    print(f"{ship.name} is a {ship.registry} {ship.obj_type}.")
    print(f"The {ship.name} is currently at grid position {ship.location}\n")

print(f"Garcia is {garcia.distance_to(kobayashi)} from the Kobayashi")
```

通过将船只对象放入列表中，我们可以遍历列表，使用点符号访问属性，并打印结果：

```
The frigate Garcia is visible.
Garcia is a USA ship.
The Garcia is currently at grid position (20, 15)

The destroyer Ticonderoga is visible.
Ticonderoga is a USA ship.
The Ticonderoga is currently at grid position (5, 10)

The maru Kobayashi is visible.
Kobayashi is a Federation ship.
The Kobayashi is currently at grid position (10, 22)

Garcia is 12.21 km from the Kobayashi
```

`Ship` 数据类让你可以实例化一个船只对象，并将船只的名称和位置等数据存储在带有类型注解的字段中。通过减少冗余并自动生成 `__init__()` 和 `__repr__()` 等必需的类方法，`@dataclass` 装饰器让你能够生成更易读、更易写的代码。

**注意**

*`@classmethod` 和 `@staticmethod` 装饰器允许你在类命名空间内定义与类的特定实例无关的方法。这两种方法都不常用，通常可以用普通函数替代。然而，你应该了解它们的存在，因为它们在面向对象编程教程中经常被提及，并且在某些情况下可能很有用。*

## 使用 Ship 数据类进行绘图

为了更好地感受如何使用面向对象编程，让我们将这个项目推进一步，在网格上绘制我们的船只对象。为了绘制船只，我们将使用 Matplotlib 绘图库。（我们将在本书后面更详细地介绍 Matplotlib。）要在你的基础环境中安装该库，请打开 Anaconda Prompt（在 Windows 中）或终端（在 macOS 或 Linux 中），然后输入以下内容：

```
conda activate base
conda install matplotlib
```

如果提示，请输入 `y`，如果你已经安装了 Matplotlib 也不用担心，因为 Anaconda 只会在需要时更新该包。

**注意**

*如果你在 Spyder 中工作，不确定当前激活的是哪个 conda 环境，请在控制台中输入 `conda info`。这将显示激活的环境及其路径。*

在文本编辑器中，保存或复制你的 `ship_tracker_dc.py` 文件到一个名为 `ship_display.py` 的新文件中，并按如下方式编辑：


 
 ```
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'

garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))

VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]

def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2)  
    for ship in VISIBLE_SHIPS:
        plt.scatter(ship.location[0], ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
    plt.plot([ship1.location[0], ship2.location[0]],
             [ship1.location[1], ship2.location[1]],
             color='gray', 
             linestyle="--")
    plt.text((ship2.location[0]), (ship2.location[1] - 2), sep, c='gray')
    plt.xlim(0, 30)
    plt.ylim([0, 30])
    plt.show()

plot_ship_dist(kobayashi, garcia)
```

首先添加一行代码来导入 Matplotlib ➊。在实例化三个舰船对象之后，替换从 ➋ 开始的剩余代码。这一行将三个舰船对象的列表赋值给变量 `VISIBLE_SHIPS`，它代表你可以在模拟网格上看到的舰船。我们将此视为常量，因此采用全大写格式。

接下来，定义一个函数，用于计算两艘舰船（`ship1` 和 `ship2`）之间的距离，并绘制所有可见舰船 ➌。调用 `Ship` 类的 `distance_to()` 方法来计算两艘舰船的距离，将结果赋值给名为 `sep` 的变量（代表 *separation*，即间距），然后遍历 `VISIBLE_LIST`，在散点图中绘制每艘舰船 ➍。为此，Matplotlib 需要舰船的 x 和 y 坐标位置、标记样式（`'d'` 表示菱形）以及颜色（`ship.obj_color` 属性）。注意，你可以在每个参数相关的逗号后换行，以获得更易读的"堆叠式"输入。

现在，使用 Matplotlib 的 `plt.plot()` 方法在用于距离测量的舰船之间绘制一条虚线 ➎。该方法接收每艘舰船的 x–y 坐标位置、颜色和线条样式作为参数。接着使用 `plt.text()` 方法向图中添加文本。向其传递位置、`sep` 变量和颜色作为参数。

通过设置图表的 x 和 y 轴范围，然后调用 `plt.show()` 方法来显示图表，从而完成该函数的定义。回到全局作用域，调用该函数并传入 `kobayashi` 和 `garcia` 舰船对象 ➏。

保存并运行文件。你应该能看到 图 13-5 所示的图表。

![Image](img/13fig05.jpg)

*图 13-5：ship_display.py 程序的输出*

将数据和方法捆绑到类中，可以生成紧凑、直观的对象，便于批量操作。得益于面向对象编程（OOP），我们可以轻松地在网格上生成和追踪数千个舰船对象。

### 使用字段和初始化后处理来识别友军或敌军

有时，你希望初始化一个依赖于另一个属性值的属性。由于这个其他属性必须已经存在，你需要在 `__init__` 函数之外初始化第二个属性。幸运的是，Python 提供了内置的 `__post_init__` 函数，专门为此目的而设计。

让我们来看一个基于战争游戏模拟的示例。由于联盟可能随时间变化，注册于某个国家的舰船可能从盟友变为敌人。虽然 `registry` 属性是固定的，但其忠诚度不确定，你可能希望在初始化后评估其友军或敌军状态。

为了创建满足此需求的 `Ship` 数据类版本，在文本编辑器中输入以下内容，然后将其保存为 `ship_allegiance_post_init.py`：

```
from dataclasses import dataclass, field

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
    friendly: bool = field(init=False)

    def __post_init__(self):
        unfriendlies = ('IKS')
        self.friendly = self.registry not in unfriendlies
```

在本例中，我们首先从 `dataclasses` 模块导入 `dataclass` 和 `field`。`field` 函数帮助你更改数据类中属性的各种特性，例如为它们提供默认值。

接下来，我们像之前在 `ship_tracker_dc.py` 程序中那样初始化 `Ship` 类，只是添加了一个新属性 `friendly`，它设置为布尔数据类型，默认值为 `False` ➊。注意，我们通过调用 `field` 函数并使用关键字参数 `init` 来设置此默认值。

现在我们定义 `__post_init__()` 方法，以 `self` 作为参数 ➋。然后将不友好的注册标识元组赋值给名为 `unfriendlies` 的变量。最后，通过检查当前对象的 `self.registry` 属性是否存在于 `unfriendlies` 元组中，将 `True` 或 `False` 赋值给 `self.friendly` 属性。

让我们通过创建两艘舰船来测试一下，一艘是友军，一艘是敌军。注意，你不需要向 `Ship` 类传递 `friendly` 属性的参数；这是因为它使用默认值，并且最终由 `__post_init__()` 方法确定：

```
homer = Ship('Homer', 'tug', 'USA', (20, 9))
bortas = Ship('Bortas', 'D5', 'IKS', (15, 25))

print(homer)
print(bortas)
```

这会产生以下结果：

```
Ship(name='Homer', classification='tug', registry='USA', location=(20, 9), friendly=True)
Ship(name='Bortas', classification='D5', registry='IKS', location=(15, 25), friendly=False)
```

你可能已经注意到，你不需要显式调用 `__post_init__()` 方法。这是因为数据类生成的 `__init__()` 代码会在该方法已在类中定义时自动调用它。

**注意**

*数据类的继承与普通类基本相同。需要注意的一点是，数据类会以某种方式组合属性，导致当子类包含没有默认值的属性时，无法在父类中使用带有默认值的属性。因此，你应该避免在将要作为基类使用的类上设置字段默认值。*

### 使用 `__slots__` 优化数据类

如果你使用数据类来存储大量数据，或者期望从单个类实例化数千到数百万个对象，你应该考虑使用类变量 `__slots__`。这个特殊属性通过减少内存消耗和属性访问时间来优化类的性能。

普通类将实例属性存储在名为 `__dict__` 的内部管理字典中。`__slots__` 变量使用 C 编程语言实现的高效数组相关数据结构来存储它们。

以下是一个使用标准数据类 `Ship` 的示例，以及一个使用 `__slots__` 的 `ShipSlots` 数据类。在文本编辑器中输入此代码并将其保存为 `ship_slots.py`：

```
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple

@dataclass
class ShipSlots:
    __slots__ = 'name', 'classification', 'registry', 'location'

    name: str
    classification: str
    registry: str
    location: tuple
```


 
两个类定义之间的唯一区别是将属性名称元组赋值给 `__slots__` 变量 ➊。该变量让你能够显式声明期望对象拥有的实例属性。现在，你不再拥有允许在对象创建后向其添加属性的*动态*字典（`__dict__`），而是拥有一个*静态*结构，可以为每个使用 `__slots__` 的对象节省一个字典的开销。因为将所有对象的属性一次性初始化被认为是良好的实践，所以 `__slots__` 无法动态添加属性并不一定是一件坏事。

然而，在多继承中使用 `__slots__` 可能会变得有问题。同样，当你通过类属性为实例变量提供默认值时，也应避免使用它。你可以在官方文档 [`docs.python.org/3/reference/datamodel.html#slots/`](https://docs.python.org/3/reference/datamodel.html#slots/) 以及这个 Stack Overflow 回答 [`stackoverflow.com/questions/472000/usage-of-slots/`](https://stackoverflow.com/questions/472000/usage-of-slots/) 中找到更多注意事项。

## 制作类模块

在上一章中，我们使用模块来抽象代码。包含一个或多个 `class` 语句的程序也可以作为模块，让你无需在当前代码中定义这些类就能使用它们。

让我们通过一个示例来演示，使用你在上一节中创建的 `ship_slots.py` 程序。在控制台中，首先导入 `ship_slots.py` 程序：

```
In [9]: import ship_slots as slots
```

现在你可以像已经在控制台中定义了这些类一样使用它们：

```
In [10]: garcia = slots.Ship('Garcia', 'frigate', 'USS', (10, 20))

In 11]: garcia
Out[11]: Ship(name='Garcia', classification='frigate', registry='USS', location=(10, 20))
```

如果你正在构建一个完整的战争游戏模拟，创建类模块将会很有用。你可以将各种舰船、舰队和显示类转换为模块化类库，然后在构建单个模拟时导入这些模块。这样可以让你专注于当前模拟的代码，而不会遇到类语句的"杂乱"。

如果你忘记了类名或每个类所需的参数，只需开始实例化一个新对象。Spyder 会弹出一个窗口来提示你这些值（图 13-6 和 13-7）。

![Image](img/13fig06.jpg)

*图 13-6：Spyder 弹出窗口，列出 ship_slots 模块中的类*

![Image](img/13fig07.jpg)

*图 13-7：Spyder 弹出窗口，列出 Ship 类使用的参数和数据类型*

如果你使用的是普通类而不是数据类，这些提示会不那么详细。在下一章中，你将学习如何为类编写文档，图 13-7 中的文档注释将会很有用。

## 测试你的知识

6. `super()` 内置函数消除了以下哪项需求：
   a. 为每个实例属性指定适当的数据类型
   b. 每个类实例共有的类属性
   c. 调用方法时显式调用基类名称
   d. 初始化（`__init__()`）方法

7. 数据类适用于以下哪种情况：
   a. 大量接受大量参数的方法
   b. 属性多但方法少的类
   c. 接受大量参数的初始化方法
   d. a 和 b
   e. b 和 c

8. 装饰器的"语法糖"符号是：
   a. `#`
   b. `@`
   c. `**`
   d. `//`

9. 判断正误：类型提示指定了应与属性一起使用的数据类型。

10. 初始化后处理用于：
    a. 替换类定义中的 `__init__()` 方法
    b. 在 `__init__()` 方法之外初始化属性
    c. 优化大数据集的内存使用
    d. 优化创建大量对象时的处理速度

11. 类变量 `__slots__` 通过以下方式减少内存占用：
    a. 替换通常用于存储实例属性的 `__dict__` 字典
    b. 在幕后实现 C
    c. 使用动态字典而非静态数据结构
    d. a 和 b
    e. b 和 c

12. 编辑 `ship_display.py` 程序，使其在网格上移动 Garcia，同时持续更新与 Kobayashi 的距离（提示：你需要一个 `for` 循环）。

## 小结

*面向对象编程*帮助你组织代码，同时减少代码冗余。*类*让你将相关数据以及作用于这些数据的函数组合成新的自定义数据类型。

OOP 中的函数称为*方法*。当你使用 `class` 语句定义类时，你将相关元素耦合在一起，使数据与方法之间的关系清晰明了，并且确保适当的方法与相应的数据一起使用。因此，当你有多种数据、每种数据对应多个函数，以及日益复杂且不断增长的代码库时，你会考虑使用类。

类作为制作*对象*（也称为类的*实例*）的模板或工厂。你通过使用函数表示法调用类名来创建对象。与常规函数坐标一样，这种做法引入了一个新的局部名称作用域，并且在 `class` 语句中分配的所有名称都会生成由类的所有实例共享的对象*属性*。属性存储数据，每个对象的属性可能会随时间变化以反映对象状态的变化。

类可以从其他类*继承*属性和方法，让你能够重用代码。在这种情况下，新类是子类或*派生类*，而预先存在的类是父类或*基*类。继承的属性和方法可以在子类中被覆盖，以修改或增强继承的行为。借助 `super()` 函数，你可以在基类中的原始方法已在子类中被修改的情况下调用它们。因为 Python 允许类从多个父类继承，这可能导致难以理解的复杂代码。

*装饰器*是修改另一个函数行为而不永久改变被修改函数的函数。它们还能帮助你避免重复代码。`@dataclass` 装饰器装饰 `class` 语句，使其更加简洁。尽管*数据类*是为主要存储数据的类设计的，但它们仍可作为常规类使用。然而，一个缺点是，与常规类相比，在多继承中使用数据类可能会更加困难。

`__slots__` 类变量优化了内存使用和属性访问速度。然而，它也有一些限制，例如但不限于无法在初始化后动态创建属性，以及在使用多继承时增加复杂性。

你可以将相关的 `class` 语句组合起来并保存为 Python 文件。这些*类库*随后可以作为模块在其他程序中导入。像 Spyder 这样的 IDE 会向用户提示正确的类名、参数、方法和文档，无需查看所有类定义代码。

关于 OOP 的内容远不止我们在这里涵盖的；毕竟，它*就是*整个丛林。如果你认为你的项目会从 OOP 中受益，并且想进一步探索该主题，可以在 [`docs.python.org/3/tutorial/classes.html`](https://docs.python.org/3/tutorial/classes.html) 找到官方的 Python 类教程，在 [`docs.python.org/3/library/dataclasses.html`](https://docs.python.org/3/library/dataclasses.html) 找到官方的数据类文档，以及在 [`www.python.org/dev/peps/pep-0557/`](https://www.python.org/dev/peps/pep-0557/) 找到 PEP 557 数据类增强提案。

# 14 记录你的工作

![image](img/common.jpg)


 
 Python 以其代码的可读性而闻名，但这种可读性只能帮你到此为止。要与他人协作，并提醒自己当初为何这样做，你需要依赖自然人类语言来传达信息、尽可能清晰地表达含义，或解释程序的目的。Python 通过注释和文档字符串来实现这一点。

`comment`（注释）是计算机程序中不可执行的注解。`docstring`（文档字符串）是 `documentation string` 的简称，是一个多行字符串，未赋值给任何变量，用于为 Python 模块、类、方法和函数添加文档。注释和文档字符串共同构成了代码文档。

良好的文档能让你的意图清晰明了，为未来的使用者（包括你自己）节省时间和精力。不应出现需要逆向工程代码部分，或浪费时间试图理解没有上下文的晦涩参数或数值的情况。

适当的文档还可能包括编程过程中学到的经验教训，并能标记潜在问题，例如跨操作系统工作时遇到的问题。这些能让你传递宝贵的知识，使他人免于自行发现和应对这些问题。

鉴于在控制台中生成的代码通常是临时的，你只需要为 `persistent`（持久性）程序编写文档，例如在文本编辑器或 Jupyter Notebook 中生成的程序。这些类型的文件会保存到磁盘并重复使用，有时数月之后还会用到，因此记录任何并非不言自明的意图和假设非常重要。

## 注释

`Comments`（注释）是你添加到代码中的备注，用于提醒自己正在做什么、解释新代码块的目的、标记待办事项，以及临时"关闭"不想运行的代码。当其他人需要理解和修改你的工作时，它们尤其有帮助。

注释以井号（`#`）开头，它告诉 Python 忽略（不执行）同一行中剩余的任何代码。下面是一个示例：

```
# Step 1: Crop image to 50x50 pixels.
```

在控制台和文本编辑器中，注释以不同于常规代码的颜色显示。如果你使用的是 "Spyder" 语法高亮主题（参见第 64 页的"配置 Spyder 界面"），注释将显示为灰色，文档字符串则为绿色。

注释可以出现在单行上，扩展到多行，或嵌入到一行代码中。后者称为 `inline`（内联）注释。

与变量名一样，注释应尽可能简洁，并且需要多次迭代才能写好。如果注释太长或太多，它们会变得分散注意力，用户可能会忽略它们。如果太短且晦涩难懂，它们的目的就白费了。如果缺少注释，用户可能会最终浪费时间解读代码。而这个用户可能就是你自己！

当然，你要始终避免粗鲁的注释：

```
# Added this to fix Steve's stupid mistake.
```

这样的注释会冒犯他人，对团队合作产生负面影响，并让你显得不专业。

另一个注释错误是违反 DRY（Don't Repeat Yourself，不要重复自己）原则，对已经可读且明确的代码进行详细说明。下面是一个没有价值且造成视觉干扰的多余注释示例：

```
force = mass * acceleration  # multiply mass variable by acceleration variable.
```

以下注释陈述了显而易见的内容，使代码变得杂乱而没有增加太多价值，因为代码本身很容易理解：

```
# As Step 1, enter the mass of the object.
mass = 549
# As Step 2, enter the acceleration of the object.
acceleration = 42
# As Step 3, calculate Force.
force = mass * acceleration
```

下面这个晦涩的内联注释可能是作为临时提醒而写的，但程序员忘记删除了，因此现在它增加的是困惑而非清晰度：

```
acceleration = 42  # Intermediate for now.
```

以此类推，与代码相矛盾的注释比没有注释更糟糕。因此，你应该保持注释的时效性，并针对任何代码变更进行更新。这在实践中很难做到，这也是将注释数量限制在严格必要范围内的有力论据。

你可以在 PEP8 `Style Guide for Python Code`（Python 代码风格指南）中找到 Python 注释的官方指南，网址为 `https://pep8.org/`。大部分内容将在接下来的章节中总结。

### 单行注释

注释通常占据单行并总结其后的某些代码，如下所示：

```
# Use Cartesian product to generate permutations with repetition.
for perm in product([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], repeat=len(combo)):
```

由于用户可能不熟悉内置 `itertools` 模块中的 `product` 函数，注释为他们省去了查阅的麻烦。

编写单行注释时，你应该在井号后插入一个空格，并使用带句号的完整句子。如果注释包含多个句子，每个句号后应跟两个空格。注释应以大写字母开头，除非第一个词是以小写字母开头的标识符。

此外，所有注释都应缩进到与其所针对的代码相同的级别。例如，由于物质无法达到或超过光速（`C`），以下注释解释了将 `velocity` 变量重新赋值为光速减去 `0.000001` 的目的：

```
if velocity >= C:
    # Don't let the ship reach light speed.
    velocity = C - 0.000001
```

由于所引用的变量赋值发生在 `if` 语句块 `within`（内部），注释缩进了四个空格。

### 多行注释

跨越多行的注释称为 `multiline`（多行）注释或 `block`（块）注释。Python 没有多行注释的官方语法。处理它们的一种方法是将其视为以井号开头的一系列单行注释，如下所示：

```
# This is a really long-winded comment that probably should be 
# shortened or left off or broken up and inserted before various
# bits of code or in a docstring somewhere.
```

这种方法的缺点是不太易读。另一种方法是使用三引号的多行字符串。这之所以有效，是因为 Python 会忽略未赋值给变量的字符串。它也更具可读性：

```
"""
This is a really long-winded comment that probably should be 
shortened or left off or broken up and inserted before various
bits of code or in a docstring somewhere.
"""
```

你也可以将三引号放在与注释相同的行上，如下所示：

```
"""This is a really long-winded comment that probably should be 
shortened or left off or broken up and inserted before various
bits of code or in a docstring somewhere."""
```

如果块注释包含多个段落，请用空行分隔段落。

块注释会破坏代码的连续性，应仅在特殊情况下使用。这些情况包括记录重要的经验教训、添加许可证和版权信息，以及插入临时提醒，例如 `TODO` 列表、`FIXME` 标记和警告。

### 内联注释

内联注释出现在语句的末尾。常见的用途是指定计量单位，如下所示：

```
C = 299_792_458  # Speed of light in a vacuum in meters per second.
```

通过包含注释来指定数值的单位，而不是将该单位包含在变量名中，我们能够使用更简洁的变量名。

内联注释应与代码至少间隔两个空格，`#` 后应跟一个空格。如果注释无法与代码放在同一行，请改用语句上方的单行或多行注释。


 
行内注释会分散注意力，应谨慎使用。它们绝不应陈述显而易见的内容，而应增加清晰度。例如，某些函数和方法带有非直观的参数值，如内置的`turtle`模块的`screen()`方法，它用于设置绘图窗口。通常，你以像素为单位传入想要的窗口大小，如`width=800`、`height=900`，但要使用全屏时，只需传入`1`。行内注释可以说明这一点：

```
screen.setup(width=1.0, height=1.0)  # For fullscreen view.
```

行内注释还可以为变量赋值提供上下文：

```
apogee = 25_500  # Highest point in the orbit.
```

或者，行内注释可以提供格式提示：

```
url = https://www.python.org/  # Cut and paste from website address.
```

而在这里，注释为用户自定义函数中的参数增加了清晰度：

```
trajectory = rocket(dx=25, dy=-100)  # Negative y moves down the screen.
```

你会忍不住比实际需要更频繁地使用行内注释。在大多数情况下，可以通过使用清晰的对象名称来避免或减少它们。

### 注释掉代码

由于 Python 会忽略注释，你可以使用`#`符号来阻止某些代码的执行。这可以通过关闭和打开部分代码来帮助你测试和调试代码。

例如，你可能希望程序打印大量信息，但在开发过程中，这些打印输出可能会减慢代码速度，并掩盖你想看到的其他输出。在编写代码时，你可以通过将这些行变成注释来`注释掉`它们，如下所示：

```
# print(key_used)
# print(ciphertext)
# print(plaintext)
# print('Program complete.')
```

为了方便起见，你可以使用键盘快捷键高亮并注释掉代码块。在 Spyder 中，你可以通过点击顶部工具栏的`File` ▸ `Edit`来查看适用于你系统的快捷键。例如，在 Windows 中，你可以用`CTRL-1`来切换代码的开启和关闭。要注释掉包含说明性注释的代码块，使用`CTRL-4`来注释掉该块，使用`CTRL-1`来恢复它。

## 测试你的知识

1. 行内注释的井号前应有多少个空格？

   a. 1

   b. 2

   c. 0

   d. 行内注释应使用三引号

2. 判断正误：多行注释如果使用三引号会更易读。

3. 在 Python 中，井号（`#`）表示以下哪项：

   a. 注释

   b. 数字

   c. 不可执行的代码行

   d. 磅重

4. 使用行内注释的一个好替代方案是：

   a. 多行文档字符串

   b. 单行注释

   c. 良好的命名约定

   d. 审慎使用常量

## 文档字符串

文档字符串是出现在模块、函数、类或方法定义中第一条语句的三引号字符串字面量。由于这种位置和三引号的使用，各种帮助工具可以发现并显示文档字符串。

文档字符串通常由一行摘要和更详细的描述组成：

```
"""
A one-line summary.

More info such as:
    function summaries
    method summaries
    attribute summaries
    exceptions raised
    and so on
"""
```

由于摘要行可以被自动索引工具使用，它应该在一行内完成，并通过空行与文档字符串的其余部分隔开。摘要行可以与开头的引号在同一行，也可以在下一行。除非整个文档字符串能放在一行内，否则你应该将结束引号单独放在一行上。文档字符串应缩进到与其第一行引号相同的级别。

当文档字符串设置正确时，你可以通过特殊的`__doc__`属性访问它们。要查看使用我们在第 12 章中用过的`pickle`模块的示例，请在控制台中输入以下内容：

```
In [1]: import pickle

In [2]: print(pickle.__doc__)
```

这将显示该模块的文档字符串：

```
Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:

    Pickler
    Unpickler

Functions:

    dump(object, file)
    dumps(object) -> string
    load(file) -> object
    loads(string) -> object

Misc variables:

    __version__
    format_version
    compatible_formats
```

你也可以在 Spyder 的帮助窗格中看到这一点，方法是在对象框中输入`pickle`（图 14-1）。

![Image](img/14fig01.jpg)

*图 14-1：在 Spyder 的帮助窗格中显示的 pickle 模块文档字符串*

对于简单的函数或方法，文档字符串可以完全由一行摘要组成。即使这个摘要不跨多行，你仍然应该使用三引号，如下所示：

```
"""Accept number as n and return cube of n."""
```

这是文档字符串最简洁的形式，但对于简单函数和你为自己使用而定义的函数来说已经足够。然而，如果你计划从事企业级代码工作或为开源项目做贡献，你会希望遵循 PEP 257 中的说明，该文档涵盖了文档字符串约定（`https://www.python.org/dev/peps/pep-0257/`）。其中一些情况可能相当复杂，文档字符串长达数个屏幕。

在接下来的章节中，我们将探讨适合科学家和工程师单独工作或在小团队中工作的文档字符串约定。在这些情况下，用户将比修改代码更频繁地应用代码，简单的文档字符串应该能满足他们的需求。

### 记录模块

模块的文档字符串应放在模块顶部、任何 import 语句之上。第一行应描述模块的用途。文档字符串的其余部分通常应列出模块导出的类、异常、函数和任何其他对象，每个对象附有一行摘要。如果这些摘要提供的信息比对象自身文档字符串中的摘要行少，这是可以接受的。

以下是`pickle`模块的文档字符串在实际代码中的样子：

```
"""Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:

    Pickler
    Unpickler

Functions:

    dump(object, file)
    dumps(object) -> string
    load(file) -> object
    loads(string) -> object

Misc variables:

    __version__
    format_version
    compatible_formats
"""
```

随着模块变得越来越大、越来越复杂，它们的文档字符串也会变得非常技术化。这使得初学者和非开发者难以编写和阅读。对于为你自己或你的直接团队编写的程序，更简单的摘要可能更合适。以下是我们第 11 章中编写的`mymath.py`模块的一个友好的模块文档字符串（加粗显示）：

```
"""
Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
"""
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

你可以使用`__doc__`获取此文档：

```
In [3]: import my_math

In [4]: print(my_math.__doc__)

Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```

同样，内置的`help()`函数可以检索此文档字符串并提供更多信息，包括文件的位置：


 
 ```
In [5]: help(my_math)
Help on module my_math:

NAME
my_math - Functions to solve the quadratic equation and get the volume of a sphere.

DESCRIPTION
    Functions:
    quad(a, b, c) -> soln1, soln2
    sphere_vol(radius) -> volume rounded to 2 decimal places
FUNCTIONS
    quad(a, b, c)
    sphere_vol(r)

FILE
    C:\Users\hanna\spyder_proj_w_env\code\my_math.py
```

这个文档字符串为用户提供了`my_math`模块的清晰概览。不用担心函数描述略显简略。正如你在后面章节中会看到的，函数有自己的文档字符串，你可以在其中详细阐述函数的用途、参数、输出等内容。

## 为类编写文档

类的文档字符串应遵循与模块级文档字符串相同的模式。它应该总结类的行为，并列出公共方法和实例变量。任何子类、构造函数和方法都应该有自己的文档字符串。在记录类的所有文档字符串之后，你应该插入一个空行。

下面是一个`Starship`类的文档字符串示例：

```
class Starship:
    """
    A class to represent a starship.

    Attributes
    ----------
    name : str
        name of the ship
    torpedoes : int
        number of photon torpedoes
    phasers: int
        number of phaser banks
    crew: int
        number of crew members

    Methods
    -------
    info():
        Print the ship's attributes.

    fire_all():
        Return the sum of the weapon attributes as an integer.
    """
```

这个文档字符串很简单，但这没关系，因为文档字符串的主要用途之一是在使用类时提供动态提示（参见图 13-4）。因此，你应该尽可能简洁地呈现信息。

在这个例子中，我们以一行摘要开始文档字符串，然后列出属性列表。该列表包括属性名称、数据类型和简要描述。接下来，我们列出类方法以及每个方法的单行摘要。

## 为函数和方法编写文档

函数或方法的文档字符串应总结其行为，并记录其参数、返回值、副作用，以及任何引发的异常和调用限制（如适用）。你应该将可选参数和关键字参数标明为可选。

一般来说，如果你的函数或方法不接受任何参数并返回单个值，一行摘要就足以提供足够的文档。该摘要应使用**祈使语气**；换句话说，使用"Return"而不是"Returns"：

```
def warning():
    """Print structural integrity warning message."""
    print("She canna take it Capt'n! She's gonna blow!")
```

下面是一个更长的文档字符串示例，该函数接受两个单词，如果这两个单词是变位词（由相同字母以不同顺序组成）则返回`True`，否则返回`False`。它提供了有关函数参数和返回值的信息：

```
def is_anagram(word1, word2):
    """
    Check if two strings are anagrams and return a Boolean.

    Arguments:
        word1: a string
        word2: a string

    Returns:
        Boolean
    """
    return sorted(word1.lower()) == sorted(word2.lower())

print(is_anagram('forest', 'softer'))
```

这是这段代码的输出。因为"softer"是"forest"的变位词，所以比较返回`True`：

```
In [6]: runfile('C:/Users/hanna/oop/junk.py', wdir='C:/Users/hanna/oop')
True
```

如果函数的参数有默认值，你应该提及它们。下面是一个使用`tax_rate`参数的示例：

```
def calc_taxes(taxable_income, tax_rate=0.24):
    """
    Calculate Federal taxes based on taxable income and rate.

    Args:
        taxable_income: int
                           Income after qualified deductions.
        tax_rate: float 
                    Federal tax rate as decimal value. 
                    Defaults to 24% tax bracket.

    Returns: int
               Federal taxes owed. 
"""
```

## 使用 doctest 保持文档字符串更新

更新程序时很容易忘记编辑相关的文档字符串。借助内置的`doctest`模块，你可以在文档字符串中嵌入使用示例，以检查代码与其文档之间是否存在差异。

`doctest`模块会搜索看起来像交互式 Python 会话的文本片段，然后执行这些会话来验证它们是否完全按所示方式工作。让我们看一个简单的函数，它接收星舰的曲速因子值并将其调整到可接受的操作范围内。加粗显示的代码代表嵌入的测试用例：

```
def warp(factor):
    """Return input warp factor adjusted to allowable values.

    Args:
        factor: int
                  warp factor

    Returns: int
               warp factor adjusted to operating limits

    Raise: ValueError
            factor value must be float or integer

    >>> warp(5)
    5
    >>> warp(3.5)
    3
    >>> warp(12)
    10
    >>> warp(-4) 
    0
    >>> warp(0)
    0
    >>> warp('ten')
    Traceback (most recent call last):
        ...
    ValueError: factor must be a number
 """  
    if isinstanceBattleship isinstance(factor, (int, float)):
        speed = int(factor)
        if speed < 0:
            speed = 0
        elif speed > 10:
            speed = 10   
        return speed
    else:
        raise ValueError("factor must be a number")

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

测试用例检查了可接受和不可接受的值。不可接受的值是那些会使比较语句失败的值，例如`12`和`-4`。

你可以通过多种方式运行`doctest`。一种方式是在文本编辑器中按`F5`运行脚本。另一种方式是打开控制台，导入`doctest`模块和你的自定义模块（不带`.py`扩展名），然后调用`testmod()`方法，如下所示：

```
In [7]: import doctest
In [8]: import set_warp

In [9]: doctest.testmod(set_warp)
Out[9]: TestResults(failed=0, attempted=6)
```

由于所有测试都通过了，你得到了测试结果的简要摘要。如果你回到文档字符串中，将`warp(-4)`的预期结果从`0`编辑为`4`，重新运行该方法时会看到以下输出（记得先保存你的脚本）：

```
In [10]: doctest.testmod(set_warp)
**********************************************************************
File "C:\Users/hanna/file_play\set_warp.py", line 21, in set_warp.warp
Failed example:
warp(-4) 
Expected:
4
Got:
0
**********************************************************************
1 items had failures:
1 of 6 in set_warp.warp
***Test Failed*** 1 failures.
Out[10]: TestResults(failed=1, attempted=6)
```

要打印`doctest`模块正在尝试什么、期望什么以及发现了什么的详细日志，请将`verbose=True`传递给`testmod()`。以下是无失败情况的结果：

```
In [11]: doctest.testmod(set_warp, verbose=True) 
Trying:
    warp(5)
Expecting:
    5
ok
Trying:
    warp(3.5)
Expecting:
    3
ok
Trying:
    warp(12)
Expecting:
    10
ok
Trying:
    warp(-4) 
Expecting:
    0
ok
Trying:
    warp(0)
Expecting:
    0
ok
Trying:
    warp('ten')  
Expecting:
    Traceback (most recent call last):
        ...
    ValueError: factor must be a number
ok
1 items had no tests:
    set_warp
1 items passed all tests:
   6 tests in set_warp.warp
6 tests in 2 items.
6 passed and 0 failed.
Test passed.
```

你也可以从 Anaconda Prompt 或终端运行`doctest`。只需导航到存放 Python 文件的目录，然后使用`-v`开关（详细模式）运行以下命令：

```
python <your_filename.py> -v
```

省略`-v`开关以获得简单摘要。


 
除了检查模块的文档字符串是否最新之外，你还可以使用 `doctest` 来验证测试文件或测试对象中的交互式示例是否按预期工作。这被称为**回归测试**，它确保先前开发和测试过的软件在发生变更后仍能正常运行。

你也可以使用 `doctest` 为包编写教程文档，并大量配以输入输出示例。要了解更多信息，请访问 [`docs.python.org/3/library/doctest.html`](https://docs.python.org/3/library/doctest.html)。

## 在 Spyder 代码分析窗格中检查文档字符串

你可以使用 Spyder IDE 来检查你的文档字符串是否符合既定规范。结果会显示在代码分析窗格中，该窗格在 第 4 章 的 第 85 页 中介绍过，同时也会显示在文本编辑器本身中。

### 设置 Spyder 首选项

要设置 Spyder 以检查文档字符串，请在顶部工具栏中点击 **工具** ▸ **首选项**。在"首选项"窗口中，点击 **补全与代码检查**。然后，选择 **文档字符串样式** 选项卡。你应该会看到 图 14-2 所示的窗口。确保已选中 **启用文档字符串样式检查** 复选框。

![Image](img/14fig02.jpg)

*图 14-2：Spyder 的文档字符串样式窗口*

**选择用于检查文档字符串的约定** 下拉菜单提供了三个选项：`PEP 257`、`NumPy` 和 `自定义`。如前所述，`PEP 257` 是 Python 官方的文档字符串指南，因此我们将在这里使用它。

除了 `PEP 257` 之外，科学界的一些成员还使用 `NumPy` 文档字符串标准（[`numpydoc.readthedocs.io/en/latest/install.html`](https://numpydoc.readthedocs.io/en/latest/install.html)）。你可以在 [`sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html`](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html) 找到这种风格的示例。

你还可以根据 [`www.pydocstyle.org/en/stable/error_codes.html`](http://www.pydocstyle.org/en/stable/error_codes.html) 中的代码选择显示或忽略某些错误。

**注意**

除了 `PEP 257` 和 `NumPy` 之外，还有其他可以遵循的文档字符串格式。Google 有自己的格式和一份优秀的风格指南（[`google.github.io/styleguide/pyguide.html`](https://google.github.io/styleguide/pyguide.html)）。你可以在 [`sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html`](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) 看到这种风格的示例。此外，`reStructuredText` 是一种流行的格式，主要与名为 `Sphinx` 的工具配合使用。`Sphinx` 使用文档字符串为 Python 项目生成 HTML 和 PDF 等格式的文档。如果你曾经阅读过 Python 模块的文档（[`readthedocs.org/`](https://readthedocs.org/)），你就已经见识过 `Sphinx` 的实际应用。

### 运行分析

要了解使用 Spyder 检查文档字符串的实际操作，让我们编写一些文档字符串有问题的代码。打开文本编辑器，输入以下内容，并将其保存为 `test_docs.py`（你可以在上一章的 `oop` Spyder 项目中或其他地方执行此操作）：

```
class Volcano():
    'A volcano object'
    def __init__(self, name, classification, active):
        """sfsds"""
        self.name = name
        self.classification = classification
        self.active = active

    def erupt(self):
        'lsjljl'
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nRUMBLE!\n")

    def pyroclastic_cloud(self):
        if self.classification == 'stratovolcano' and self.active is True:
            print("\nWHOOSH!\n")

mountain = Volcano('Krakatoa', 'stratovolcano', True)
mountain.erupt()
mountain.pyroclastic_cloud()
```

希望你在这里已经注意到了几个文档错误，但如果你没有发现，也不要绝望，Spyder 会为你找出并标记这些问题。首先，在顶部工具栏中点击 **源文件**。这将生成 图 14-3 所示的菜单。

![Image](img/14fig03.jpg)

*图 14-3：Spyder 顶部工具栏中的"源文件"菜单*

确保已选中 **显示文档字符串样式警告** 复选框，然后在菜单底部点击 **运行代码分析** 选项（或按 `F8` 快捷键）。代码分析窗格应该会出现（图 14-4）。

![Image](img/14fig04.jpg)

*图 14-4：显示与文档字符串相关消息的代码分析窗格*

点击 **约定** 标题旁边的右向箭头（`>`）符号，以展开代码和文档字符串的样式消息。在 `test_docs.py` 示例中，我们缺少两个推荐的文档字符串：一个是针对整个程序的，称为模块文档字符串；另一个是针对 `pyroclastic_cloud` 方法的。

代码分析窗格中的消息来自代码检查工具，但在文档字符串方面缺乏细致程度。要查看具体的文档错误，请将光标悬停在文本编辑器中行号左侧的橙色三角形上（图 14-5）。你会看到多个错误代码及其描述。

![Image](img/14fig05.jpg)

*图 14-5：第 1 行的代码分析消息*

关于缺少模块文档字符串的消息被重复显示，但错误代码与代码分析窗格中的不同。然后，对于 `Volcano` 类定义，有消息标记缺少空行、引号使用不正确，以及文档字符串末尾需要句号。

如果你将光标悬停在第 3 行的三角形上，该三角形指的是 `__init__()` 方法，你会看到一个包含类似错误的窗口（图 14-6）。

![Image](img/14fig06.jpg)

*图 14-6：第 3 行的代码分析消息*

请注意，该工具检查的是摘要描述的*存在性*，但不会评估描述的*内容*。像 `"""sfsds"""` 这样毫无意义的摘要也能通过测试。

Spyder 的代码分析工具是确保你的代码及其文档符合 Python 社区标准的好方法。

**测试你的知识**

5. 以下哪些选项可以帮助你访问文档字符串？

a. `__doc__` 特殊属性

b. `help()`

c. Spyder 帮助窗格

d. 以上全部

6. 导入内置的 `itertools` 模块，并获取其 `product()` 方法的帮助信息。

7. 哪些 Python 增强提案为代码文档提供了指导？

a. `PEP 248`

b. `PEP 8`

c. `PEP 549`

d. `PEP 257`

8. 以下哪些做法可以使文档字符串被自动帮助工具访问？

a. 使用三引号

b. 描述输入和输出数据类型

c. 紧跟在 `def` 语句之后

d. 结束三引号后跟一个空格

9. Spyder 的代码分析工具可以检查你的文档字符串是否符合：

a. `PEP 8` 约定

b. `PEP 257` 和 Google 约定

c. `PEP 8` 和 Google 约定

d. `PEP 257` 和 `NumPy` 约定

10. 为 第 13 章 中 `ships.py` 程序里定义的 `Frigate` 类编写一个文档字符串。

## 小结

良好的文档可以最大化代码的可用性，并随着时间的推移保持其可维护性。在 Python 社区中，编写良好的代码与编写良好的文档是等同的。注释和文档字符串让你可以在程序中添加人类语言，以填补关于其目的、含义和可用性的任何解释空白。

注释代表用于注释代码或临时注释掉某些行使其不运行的非执行性备注。你应该谨慎使用注释来解释你的意图、记录重要的编程经验教训、提供警告、包含许可证和版权数据等法律信息、指定单位等。大多数注释占据单行，或以内联方式放置，并以 `#` 符号开头。多行注释可以使用三引号以提高可读性。


 
文档字符串是特殊的、用三引号括起来的字符串，出现在模块的顶部，或者紧跟在类或 `def` 语句之后。它们为用户提供代码功能和使用方法的概述，并且可以通过自动帮助工具访问。你应该 oro 你应该为每个模块、类、方法和函数使用文档字符串，并且随着代码的变更及时更新这些文档字符串。

各种工具可以帮助你检查文档字符串是否最新且格式良好。借助内置的 `doctest` 模块，你可以在文档字符串中嵌入可测试的用例。这些用例让你能够检查代码更新是否改变了预期行为。它们还可以为新用户提供示例用例。Spyder IDE 包含一个工具，用于根据 PEP 257 和 NumPy 规范检查你的文档字符串。检查结果会显示在代码分析面板以及文本编辑器的边距中，紧邻问题行。

# 第三部分：Anaconda 生态系统

Python 科学生态系统非常健壮，这意味着它试图以多种方式满足相同的需求。正如本书引言中所讨论的，这可能导致用户面对令人困惑的、由各种包和工具组成的迷宫。通过 `conda` 和 `conda-forge`，有数千个可用的 Python 包，你很容易感到不知所措。

幸运的是，只有少数包被认为是科学工作所必需的。这些库构成了科学研究的基本 Python 生态系统，如图 III-1 所示，其中还包含一些重叠的、辅助性的和竞争性的库（例如，PyCharm 和 Spyder 是 Anaconda 提供的类似编程工具）。

这个生态系统的核心是 Python。在图 III-1 中，Anaconda 像一条蛇一样盘绕在 Python 和其他库及工具的外围，帮助你高效地使用它们。在 Python 和 Anaconda 之间有几个环，或者说层，意在表明某些库是构建在其他库之上的。

最外两层包含帮助你编写代码、运行代码和查看输出的工具。这些包括（现在已经熟悉的）Jupyter Qt 控制台、Jupyter Notebook、Spyder 和 JupyterLab。

最内三层包含通过 Anaconda 可用的众多科学和绘图库中的一些。我们将在第三部分中快速浏览其中的许多库，以便你能够了解它们的功能、为什么需要它们，以及如何在重叠或竞争的版本之间做出选择。在第四部分中，我们将更深入地——尽管不是全面地——探讨一些更重要的库。

![Image](img/IIIfig01.jpg)

*图 III-1：科学研究的基本 Python 生态系统（改编自 [`indranilsinharoy.com/`](https://indranilsinharoy.com/)，2013）*

## 15：科学库

![image](img/common.jpg)

在本章中，我们将概述用于数学、数据分析、机器学习、深度学习、计算机视觉、语言处理、网络爬虫和并行处理的核心 Python 库（表 15-1）。我们还将探讨在竞争产品之间进行选择的一些指导原则。在后续章节中，我们将更深入地研究其中几个库的功能，然后将它们应用于实际场景。

表 15-1 将这些库按子类别组织，列出它们的网站，并提供每个库的简要说明。由于这些都是流行的、在许多情况下已经成熟的库，你应该能够轻松地在互联网上或书店中找到关于每个库的更多指导。

**表 15-1：** Python 必备科学库

| **任务** | **库** | **说明** | **网站** |
| --- | --- | --- | --- |
| 数学和数据分析 | `NumPy` | 用于数组的数值计算工具 | *[`numpy.org/`](https://numpy.org/)* |
| | `SciPy` Library | 友好且高效的数值计算例程 | *[`www.scipy.org/`](https://www.scipy.org/)* |
| | `SymPy` | 符号数学/计算机代数工具 | *[`www.sympy.org/`](https://www.sympy.org/)* |
| | `Pandas` | 数据操作、分析和可视化工具 | *[`pandas.pydata.org/`](http://pandas.pydata.org/)* |
| 机器学习和深度学习 | `Scikit-learn` | 通用机器学习工具包 | *[`scikit-learn.org/`](https://scikit-learn.org/)* |
| | `TensorFlow` | 用于深度学习神经网络的符号数学库 | *[`www.tensorflow.org/`](https://www.tensorflow.org/)* |
| | `Keras` | `TensorFlow` 的更友好的封装 | *[`keras.io/`](https://keras.io/)* |
| | `PyTorch` | 快速高效的人工神经网络 | *[`pytorch.org/`](https://pytorch.org/)* |
| 图像处理 | `OpenCV` | 实时计算机视觉库 | *[`opencv.org/`](https://opencv.org/)* |
| | `Scikit-image` | 科学图像处理和分析工具 | *[`scikit-image.org/`](https://scikit-image.org/)* |
| | `Pillow` | 基本图像处理工具 | *[`python-pillow.org/`](https://python-pillow.org/)* |
| 语言处理 | `NLTK` | 符号和统计语言处理库 | *[`www.nltk.org/`](http://www.nltk.org/)* |
| | `spaCy` | 快速的生产级语言处理库 | *[`spacy.io/`](https://spacy.io/)* |
| 辅助库 | `requests` | 用于 HTTP 请求的网络爬虫 | *[`pypi.org/project/requests/`](https://pypi.org/project/requests/)* |
| | `BeautifulSoup` | 从 HTML 和 XML 文件中提取文本的工具 | *[`www.crummy.com/software/`](https://www.crummy.com/software/)* |
| | `re` | 用于处理正则表达式的库 | *[`docs.python.org/3/library/re.html`](https://docs.python.org/3/library/re.html)* |
| | `Dask` | 用于 Python 并行计算的库 | *[`dask.org/`](https://dask.org/)* |
| | `Spark` | 用于大数据的 `Dask` 的"更重"替代品 | *[`spark.apache.org/`](https://spark.apache.org/)* |

## SciPy 栈

SciPy 开源库栈已预装在 Anaconda 中，包括 `NumPy`、`SciPy` 库、`Matplotlib`、`IPython`、`SymPy` 和 `pandas`（图 15-1）。这些库被称为"Python 中数值计算和可视化的基石"，是使用最广泛的科学库之一。

![Image](img/15fig01.jpg)

*图 15-1：SciPy 生态系统的核心组件（由 [`SciPy.org`](https://SciPy.org) 提供）*

在以下各节中，我们将对这些库进行高层次的概述。然后，在后续章节中，我们将更深入地研究 `NumPy`、`Matplotlib` 和 `pandas`。

### NumPy

`NumPy` 是 *Numerical Python* 的缩写，是 Python 专门用于执行数值计算的库。它支持创建大型多维数组和矩阵，并提供大量高级数学函数来操作这些数组。`NumPy` 被认为是使用 Python 进行科学计算的基础包，但我也会称其为*基石*，因为许多其他重要的库（如 `pandas`、`Matplotlib`、`SymPy` 和 `OpenCV`）都是构建在它之上的。

`NumPy` 包含了大多数涉及数值数据的科学应用所需的数据结构、算法和"粘合剂"。`NumPy` 中的运算比 Python 自带标准库中的同类功能更快、更高效。掌握 `NumPy` 对于使用大多数（如果不是全部）科学 Python 包至关重要，因此我们将在第 18 章中更仔细地研究它。

### SciPy


 
科学库 `SciPy` 专为数学、科学和工程设计，解决了科学计算中的许多标准问题领域。它构建于 `NumPy` 之上并对其进行补充，提供了许多用户友好且高效的数值例程，例如数值积分、插值、优化、线性代数、统计、快速傅 horseshoe 变换、信号和图像处理以及微分方程求解等例程。它扩展了 `NumPy` 中提供的线性代数例程和矩阵分解，并提供了对许多物理常数和转换因子的访问。

## `SymPy`

`SymPy` 是一个用于符号数学的开源库。其目标是成为一个功能齐全的**计算机代数系统（CAS）**。

大多数计算机代数系统都发明自己的语言，而 `SymPy` 是用 Python 编写和执行的。这使得熟悉 Python 的人更容易使用。它还允许你将其作为库使用。因此，除了在交互式环境中使用 `SymPy` 外，你还可以将其导入到自己的 Python 应用程序中，在其中进行自动化或扩展。

`SymPy` 使你能够进行各种符号计算。它可以简化表达式；计算导数、积分和极限；求解方程；处理矩阵，等等。它包含用于绘图、打印（包括数学公式的精美打印输出或 LaTeX）、代码生成、物理、统计、组合数学、数论、几何、逻辑等的包。

理解 `SymPy` 的一个简单方法是考虑无理数 √8，使用 Python 的基本数学库计算：

```
In [1]: import math

In [2]: math.sqrt(8)
Out[2]: 2.8284271247461903
```

输出是一个截断的数字答案，因为 √8 无法用有限数字表示。使用 `SymPy` 时，非完全平方数的平方根默认保持未计算状态；因此，符号结果默认进行符号简化（如 2 × √2）：

```
In [2]: import sympy
   ...: sympy.pprint(sympy.sqrt(8))
Out[2]: 2⋅√2
```

如前所述，`SymPy` 包含许多有用的方法，例如用于求解方程的方法。例如，求解 `x`² – 2 = 0：

```
In [3]: import sympy

In [4]: x = sympy.symbols('x')

In [5]: sympy.pprint(sympy.solve(x**2 - 2, x))
[-√2, √2]
```

`SymPy` 还自带了方便的绘图模块：

```
In [6]: from sympy import symbols, cos
   ...: from sympy.plotting import plot3d

In [7]: x, y = symbols('x y')

In [8]: plot3d(cos(x * 2) * cos(y * 4) - (y / 4), (x, -1, 1), (y, -1, 1))
```

![Image](img/f0403-01.jpg)

要了解更多 `SymPy` 的功能，请访问 [`docs.sympy.org/latest/tutorial/index.html`](https://docs.sympy.org/latest/tutorial/index.html)。

你可能会想，既然有 `NumPy` 和 `SciPy` 库，为什么还要使用 `SymPy`？简短的答案是：`SymPy` 用于代数运算和理论数学或物理；`NumPy` 和 `SciPy` 用于对实际数据进行分析。

## `pandas`

`Python Data Analysis` 库是数据科学中最流行的开源库。简称为 `pandas`，它包含旨在促进数据提取、清洗、分析和可视化的数据结构和操作工具。它采用了 `NumPy` 的重要部分，并能与其他库如 `SciPy`、`statsmodels`、`scikit-learn` 和 `Matplotlib` 很好地协同工作。

此外，`pandas` 对于处理表格数据和常见数据源（如 SQL 关系数据库和 Excel 电子表格）非常有用。它特别适合处理时间索引数据，并集成了基于 Python 核心可视化库 `Matplotlib` 的绘图功能，使数据可视化变得容易。

`pandas` 中最常见的数据结构是 `DataFrame`，一种类似于电子表格的表格格式，包含列、行和数据。你可以从多种输入类型构建 `DataFrame`，在以下示例中，使用 Jupyter Notebook 从列表的列表构建：

```
import pandas as pd
data = [['Carbon', 'C', 6], ['Nitrogen', 'N', 7], ['Oxygen', 'O', 8]]
df = pd.DataFrame(data, columns=['Element', 'Symbol', 'Atomic #'])
df
```

|  | Element | Symbol | Atomic # |
| --- | --- | --- | --- |
| 0 | Carbon | C | 6 |
| 1 | Nitrogen | N | 7 |
| 2 | Oxygen | O | 8 |

使用 `DataFrame`，你就拥有了 Python 中相当于 Excel 电子表格或 SQL 表的功能。然而，`DataFrame` 往往更快、更易用、更强大，因为它们是 Python 和 `NumPy` 生态系统的组成部分。

`pandas` 库对科学家来说是最重要的库之一，正如老笑话所说，科学家 80% 的时间花在查找和准备数据上，另外 20% 的时间花在抱怨这件事上！因此，掌握 `pandas` 至关重要，你将在 第 20 章 中获得良好的开端，该章涵盖了一些基础知识。

> **注意**
> 其他库开始挑战 `pandas`，在保持其简洁性的同时解决了一些效率问题，例如无法通过多核处理、GPU 处理或集群计算来扩展项目。`Modin` 提供了 `pandas` 的完全即插即用替代品，让你在使用 `pandas` 的同时获得更多优化访问。`Vaex` ([`vaex.io/`](https://vaex.io/)) 通过使用高效的惰性求值和巧妙的内存映射，帮助你在普通硬件上探索和可视化大型数据集。`Dask` ([`dask.org/`](https://dask.org/)) 实现了 `pandas` 的许多相同方法，并提供比 `Modin` 或 `Vaex` 更多的功能。`Dask` 使用更复杂，但帮助你处理海量数据集并使用计算机集群提高处理速度。

## 通用机器学习库：`scikit-learn`

数据分析的一部分是构建和验证**预测模型**，这些模型使用已知结果来预测未来结果或解释过去行为。这属于**机器学习**的范畴，而机器学习本身是人工智能的一个类别（图 15-2）。机器学习处理数据集中的模式识别方法，使机器学习算法能够通过经验自动改进。这些算法基于训练数据构建**监督**模型，以及**非监督**模型，在非监督模型中，模型"自行发现"模式。算法可以使用这些模型做出决策，而无需明确编程。

开源 `scikit-learn` 库构建于 `NumPy`、`SciPy` 和 `Matplotlib` 之上。被认为是 Python 程序员首屈一指的通用机器学习工具包，`scikit-learn` 对于使 Python 成为高效的数据科学工具至关重要。`scikit-learn` 预装在 Anaconda 上，也易于使用，使其成为机器学习的一个绝佳切入点。

![Image](img/15fig02.jpg)

*图 15-2：人工智能的一些分支*

如 图 15-3 所示，`scikit-learn` 库包含用于预测数据分析的包，包括分类（支持向量机、随机森林、最近邻等）、回归、聚类（`k` 均值、谱聚类等）、降维（主成分分析、矩阵分解、特征选择等）、预处理（特征提取和归一化）以及模型选择（指标、交叉验证和网格搜索）。涵盖了监督和非监督方法。你可以在 第 20 章 中了解 `scikit-learn` 的工作原理。

![Image](img/15fig03.jpg)

*图 15-3：使用 `scikit-learn` 进行回归、分类和聚类分析的示例（由 [`scikit-learn.org/`](https://scikit-learn.org/) 提供）*


 
 *与 scikit-learn 相辅相成的是一个名为 statsmodels 的库（[`www.statsmodels.org/`](https://www.statsmodels.org/)），它包含了经典统计学和经济学的算法。scikit-learn 更侧重于预测，而 statsmodels 更关注统计推断、p 值和不确定性估计。*

## 深度学习框架

*深度学习*是机器学习的一个分支，超越了 scikit-learn 所包含的方法。深度学习网络不是通过为学习而*设计*的结构化训练集来修改固定模型的参数，而是能够从非结构化或未标记的数据中进行*无监督*学习。因此，深度学习系统模仿人类大脑的非线性工作机制来处理数据并创建模式，用于决策制定。

这些系统中最广为人知的被称为*人工神经网络（ANNs）*。这些网络通常需要极其复杂的数学运算，涉及数百万到数十亿个参数，而它们之所以成为可能，得益于为电子游戏开发的图形处理单元（GPU）的速度和效率。应用实例包括自动驾驶汽车和谷歌翻译。

为深度学习设计的 Python 库被称为深度学习*框架*。这些接口将底层算法的细节抽象化，让你能够使用预构建和优化的组件集合来快速、轻松地定义模型。在众多可用框架中，有三个占据主导地位：TensorFlow、Keras 和 PyTorch。

尽管这三个系统仍在不断发展，但它们已经拥有良好的文档、训练集、教程和支持，你可以信赖这三个框架都能提供稳健的深度学习解决方案。

### TensorFlow

最古老、最流行的 Python 深度学习框架是一个名为 *TensorFlow* 的开源库。TensorFlow 由谷歌创建，以支持其大规模应用，是一个面向多种机器学习任务的端到端平台。得益于其庞大的用户群、良好的文档以及在所有主要操作系统上运行的能力，TensorFlow 在工业界和学术界、跨多个领域都很受欢迎。你可以在网上找到许多文章来帮助你实现复杂问题的解决方案。你还可以在线完成认证项目。

TensorFlow 非常强大，能够通过在数百台多 GPU 服务器上分布式计算来高效处理大型数据集。它提供了大量功能，包括一个名为 *TensorBoard* 的工具，帮助你创建美观且易于理解的可视化效果，并从中获得有用的分析见解。

### Keras

尽管 TensorFlow 文档完善并附带入门指南，但它仍被认为是最具挑战性的深度学习框架之一，具有复杂的界面和陡峭的学习曲线。幸运的是，谷歌工程师 François Challet 编写了另一个库 *Keras*，作为 TensorFlow 的接口。虽然它现在已成为 TensorFlow 核心应用程序编程接口（API）的一部分，但你也可以独立使用 Keras。

与 TensorFlow 一样，Keras 是开源的，可在所有平台上运行。与 TensorFlow 不同的是，Keras 是用 Python 编写的，这使其更加用户友好。Keras 专为快速原型设计和在较小数据集上进行快速实验而设计，其轻量、简洁的界面采用极简主义方法，使得构建能够与 TensorFlow 配合使用的神经网络变得容易。而且由于 Keras 可以作为包装器使用，当你需要使用 Keras 更简单界面中未包含的功能时，随时可以"深入"到 TensorFlow 中。

Keras 在 CPU 和 GPU 上都能无缝运行。它主要用于分类、语音识别以及文本生成、摘要和标注。通过最小化操作并使模型易于理解，Keras 是初学者的绝佳深度学习工具。

### PyTorch

*PyTorch* 由 Facebook 的人工智能研究实验室开发，是 TensorFlow 的直接竞争对手。PyTorch 可在所有平台上运行，最近还整合了 *Caffe*，这是一个在伯克利开发的、面向图像处理领域的流行深度学习框架。PyTorch 在 Anaconda 上预装。

PyTorch 正成为学术研究的首选框架，尽管它在 Facebook、微软和富国银行等行业巨头中仍有广泛应用。它擅长原型设计，非常适合非生产性实现的项目。其优势包括灵活性、调试能力和较短的训练时间。

与 TensorFlow 不同，PyTorch 被描述为对 Python 更"原生"，使得开发和实现机器学习模型变得容易。其语法和应用非常符合 Python 风格，并且与 NumPy 等基本库无缝集成。尽管 Keras 在易用性方面似乎占有优势，尤其是对深度学习新手而言，但 PyTorch 更快、更灵活，且具有更好的内存优化。

PyTorch 的另一个优势是调试。Keras 通过各种函数封装隐藏了构建神经网络的许多细节。这意味着你只需几行代码就能构建人工神经网络。使用 PyTorch，你需要在代码中明确指定更多细节；因此，查找错误变得简单得多。更改权重、偏置和网络层并重新运行模型也更加简单。

总体而言，PyTorch 被认为比 TensorFlow 更容易使用，但比 Keras 更难使用。TensorFlow 的可视化能力也更受推崇。

## 选择深度学习框架

据马克·吐温所说："所有概括都是错误的，包括这一句。"许多个人和项目相关的问题都会影响你选择哪个深度学习框架。不过，如果你在互联网上搜索足够多，还是可以找到一些选择深度学习框架的通用指导原则：

* 如果你是深度学习的新手，考虑 Keras，其次是 PyTorch。
* 如果你是新手且属于研究社区，考虑 PyTorch。
* 如果你是经验丰富的研究人员，你可能会更喜欢 PyTorch。
* 想要即插即用快速框架的开发者会倾向于 Keras。
* 如果你经验丰富且想要一份行业工作，考虑 TensorFlow。
* 如果你处理大型数据集且需要速度和性能，选择 PyTorch 或 TensorFlow。
* 如果调试是关注点，使用 PyTorch，因为可以使用标准的 Python 调试器（不过使用 Keras 时，由于界面简单，很少需要调试）。
* 如果你需要多后端支持，选择 Keras 或 TensorFlow。
* Keras 和 TensorFlow 提供更多部署选项，并简化模型导出到 Web；使用 PyTorch 时，你必须使用 Flask 或 Django 作为后端服务器。
* 对于快速原型设计，使用 Keras，其次是 PyTorch。
* 如果可视化是优先事项，选择 Keras 或 TensorFlow。
* 如果你已经在使用 Keras 或 TensorFlow，将 Keras 用于深度神经网络，将 TensorFlow 用于机器学习应用。

## 计算机视觉库

计算机视觉是人工智能的一个分支，专注于训练计算机以类似于人类视觉的方式查看和处理数字图像和视频。目标是让计算机从图像中获得对世界状态的高级理解，并返回适当的输出。例如，自动驾驶汽车应该检测到你何时偏离车道，并警告你或自动将汽车驶回。这需要检测、跟踪和分类图像中的特征。除了自动驾驶汽车，常见应用还包括人脸检测和识别、皮肤癌诊断、事件检测和相机自动对焦。


 
有不少 Python 库专门用于计算机视觉和图像处理，但 `OpenCV`、`scikit-image` 和 `Pillow` 这三个库应该足以满足你的大部分需求。让我们在接下来的章节中快速了解一下它们。

### OpenCV

`OpenCV`，全称 `Open-Source Computer Vision`（开源计算机视觉），是全球最受欢迎的开源计算机视觉库。它的核心重点是实时应用，例如识别流视频中的面部，但它也能完成从简单图像编辑到机器学习应用的各种任务。`OpenCV` 使用 `C++` 编写以保证速度，但提供了 Python 封装，可在 Windows、Linux、Android 和 macOS 上运行。

`OpenCV` 采用模块化结构，包含数千种优化算法，涵盖简单图像处理、视频分析、二维特征框架、目标检测、目标跟踪、相机标定、三维重建等。`OpenCV` 将图像转换为高效的 `NumPy` 数组，并且由于它使用优化的 `C/C++` 编写，能够利用快速的多核处理。

`OpenCV` 已经存在超过 20 年，拥有庞大且活跃的用户群体。许多大公司如 Google、Yahoo、Microsoft、Intel、IBM、Sony 和 Honda 都在积极使用 `OpenCV`。得益于其成熟度和流行度，你可以找到许多书籍和在线教程来帮助你使用该库。

### scikit-image

开源的 `scikit-image` 库是 `SciPy` 的图像处理工具箱。它的使命是成为 Python 科学图像分析的参考库。它随 Anaconda 预装。

`scikit-image` 库包含大量适用于工业、研究和教育的算法和工具。它使用 Python 编写，与 `OpenCV excavator` 类似，通过转换原始图片将 `NumPy` 数组作为图像对象。尽管它缺少一些 `OpenCV` 中用于实时图像处理的复杂算法，但它仍然拥有许多对科学家有用的算法，包括特征和斑点检测。它还包含一些 `OpenCV` 所没有的算法实现。

该库相当易于使用，文档完善，附有大量示例和用例。所有代码都经过同行评审，质量很高。它为许多机器学习模型提供了一致的接口，使其相对容易学习新模型。它还提供了许多选项——带有合理的默认值——用于调整模型以达到最佳性能。你可以在 [`scikit-image.org/docs/stable/auto_examples/`](https://scikit-image.org/docs/stable/auto_examples/) 找到示例画廊。

### PIL/Pillow

`Pillow` 是 `Python Image Library (PIL)` 的"友好"分支，PIL 是 Python 中最古老的图像处理核心库之一。`Pillow` 可在所有主流操作系统上运行，随 Anaconda 预装，主要设计用于基本图像处理。

如果你不需要 `OpenCV` 或 `scikit-image` 的功能，`Pillow` 因其更轻量、更易用，而被广泛用于网页项目中的图像转换。它支持大量图像文件类型和预定义的图像增强滤镜，包括锐化、模糊、轮廓、平滑、边缘检测、调整大小、像素操作等。它在自动处理大量图像时尤其有用。

## 选择图像处理库

以下是选择图像处理库的一些建议。仅考虑开源库。

- 如果你的工作或研究涉及实时计算机视觉应用，你应该学习 `OpenCV`。
- 如果你的数据集包含静态图像和流视频的混合，你应该同时考虑 `OpenCV` 和 `scikit-image`。后者的一些方法和工具可以补充 `OpenCV`。关于这两者如何协同工作的简短示例，请访问 Adrian Rosebrock 关于检测低对比度图像的教程（[`www.pyimagesearch.com/2021/01/25/detecting-low-contrast-images-with-opencv-scikit-image-and-python/`](https://www.pyimagesearch.com/2021/01/25/detecting-low-contrast-images-with-opencv-scikit-image-and-python/)）。
- 如果你主要处理静态图像，`scikit-image` 或 `Pillow` 应该足够，并为你省去 `OpenCV` 的所有"开销"。在这两者之间，如果你经常处理图像并进行相当复杂的分析和操作，`scikit-image` 会更合适。
- 对于基本图像处理，如加载图像、裁剪图像或简单滤波，`Pillow` 应该足够。同样，你可以在 `NumPy` 和 `SciPy` 的 `ndimage` 模块中直接完成大量简单操作。

## 自然语言处理库

`Natural language processing (NLP)`（自然语言处理）是语言学和人工智能的一个分支，致力于让计算机具备从书面和口头语言中提取含义的能力。NLP 的一些常见应用包括：语音识别；文本转语音转换；机器翻译；聊天机器人；垃圾邮件检测；分词（称为 tokenization）；情感分析、光学字符识别（OCR），即将手写或印刷文本的图像转换为数字文本；当然还有 Amazon 的 Alexa。

比较流行的 NLP 库包括 `NLTK`、`spaCy`、`Gensim`、`Pattern` 和 `TextBlob`。`NLTK` 和 `spaCy` 都是通用 NLP 库，将在接下来的章节中更详细地讨论。其他库如 `Gensim` 则更为专业，专注于语义分析（检测词语含义）、主题建模（基于词频统计确定文档含义）和文本挖掘等子学科。

### NLTK

`Natural Language Tool Kit`（自然语言工具包），简称 `NLTK`，是 Python 中最古老、最强大、最受欢迎的 NLP 库之一。`NLTK` 是开源的，可在 Windows、macOS 和 Linux 上运行。它于 2001 年作为宾夕法尼亚大学计算语言学课程的一部分创建，在数十名贡献者的帮助下不断发展和扩展。`NLTK` 随 Anaconda 预装。

由于它是为学术研究群体设计和使用的，`NLTK` 功能多样，但对于快节奏的生产使用来说可能有些慢。它也被认为有点难学，不过其开发者编写的免费实用在线教材 *Natural Language Processing with Python*（[`www.nltk.org/book/`](http://www.nltk.org/book/)）在很大程度上缓解了这一问题。

`NLTK` 的一个优势是它附带大量语料库（文本集合）和预训练模型。因此，它可以被认为是 NLP 学术研究人员的事实标准库。

### spaCy

`spaCy` 库比 `NLTK` 更年轻，设计用于与 `scikit-learn`、`TensorFlow`、`PyTorch` 等机器学习框架以及其他 NLP 库如 `Gensim` 良好配合。它标榜自己具有"工业级强度"，意味着它可扩展、经过优化，并且在生产应用中非常快速。与 `NLTK` 类似，它拥有出色的文档，并附带实用的语言模型。其支持社区不如 `NLTK` 庞大，但正在快速增长，有朝一日可能在流行度上超越 `NLTK`。

## 选择 NLP 库

尽管 NLP 技术栈中有数十个库，但你只需了解少数几个就能在该领域游刃有余。以下是选择 NLP 库的一些指导原则：

- 如果你在学术界或从事研究工作，你可能愿意花时间学习 `NLTK`。
- `spaCy` 库将有助于将 NLP 与机器学习模型结合。
- 如果你需要高度优化的性能，考虑 `spaCy`。
- 如果你只是打算抓取网站并分析结果，考虑 `Pattern`（[`github.com/clips/pattern/`](https://github.com/clips/pattern/)），这是一个具有基本 NLP 功能的专用网络挖掘工具。


 
 *   如果你是初学者，或者只是想在工作中轻度使用 NLP，可以考虑 `TextBlob`（*[`textblob.readthedocs.io/en/dev/`](https://textblob.readthedocs.io/en/dev/)*）。`TextBlob` 是 NLTK 和 Pattern 库的用户友好型前端，将两者包装在高级且易于使用的接口中。它适合学习和快速原型设计，随着你越来越熟练，可以添加功能来完善你的原型。

*   如果你专注于主题建模和统计语义学（分析和评分文档的相似性），可以考虑 `Gensim`（*[`radimrehurek.com/gensim/`](https://radimrehurek.com/gensim/)*）。`Gensim` 通过将文档流式传输到其分析引擎，并对它们进行增量式无监督学习，能够处理非常大的文件。其内存优化和快速处理速度是通过使用 NumPy 库实现的。`Gensim` 是一种专门的工具，不适用于通用 NLP。

*   如果你想同时对多种语言执行 NLP，可以考虑 `Polyglot`（*[`polyglot.readthedocs.io/en/latest/index.html`](https://polyglot.readthedocs.io/en/latest/index.html)*）。

## 辅助库

*辅助库*帮助你使用本章讨论的科学库。这里讨论的辅助库可以帮助你下载数据、准备数据，并尽快分析数据。

### Requests

*数据整理*（或*数据清洗*）是指将数据从其"原始"形式转换为更易于分析的可用格式的过程。这包括检查、纠正、重新映射等操作。你可以使用前面讨论过的 pandas 库来完成很多这样的工作，但首先你需要获取数据。

鉴于人类知识的绝大部分都可以在网上找到，你可能需要一种从万维网上获取数据的方法。请注意，我说的不是简单地从在线数据库下载 Excel 电子表格，这很容易；也不是手动从网页复制和粘贴文本。我指的是自动提取和处理内容，这个过程称为*网络爬虫*。让我们看看两个开源库来帮助完成这项工作：`requests` 和 `Beautiful Soup`，以及第三个库 `re`，它可以帮助你清理和纠正数据。

流行且可信赖的 `requests` 库旨在使*超文本传输协议（HTTP）*请求更简单、更人性化。HTTP 是万维网数据通信的基础，其中超文本文档包含指向其他资源的超链接，用户可以轻松访问这些资源，例如通过鼠标点击或在网络浏览器中点击屏幕。`requests` 库随 Anaconda 预装。

让我们看一个例子，使用 Jupyter Notebook 从网站（*[`www.analytictech.com/mb021/mlk.htm`](http://www.analytictech.com/mb021/mlk.htm)*）抓取马丁·路德·金博士的《我有一个梦想》演讲：

```
import requests

url = 'http://www.analytictech.com/mb021/mlk.htm'
page = requests.get(url)
```

导入 `requests` 后，你以字符串形式提供 `url` 地址。你可以从想要提取文本的网站复制粘贴这个地址。`requests` 库抽象了在 Python 中进行 HTTP 请求的复杂性。`get()` 方法检索 `url` 并将输出赋值给 `page` 变量，该变量引用网页为请求返回的 Response 对象。该对象的 `text` 属性以可读的文本字符串形式保存网页，包括演讲内容。

此时，数据处于*超文本标记语言（HTML）*中，这是用于创建网页的标准格式：

```
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML//EN">
<html>

<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1">
<meta name="GENERATOR" content="Microsoft FrontPage 4.0">
<title>Martin Luther King Jr.'s 1962 Speech</title>
</head>
--snip--
<p>I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. </p>
--snip--
```

如你所见，HTML 有很多*标签*，如 `<head>` 和 `<p>`，让浏览器知道如何格式化网页。开始标签和结束标签之间的文本称为*元素*。例如，文本 "Martin Luther King Jr.'s 1962 Speech" 是一个标题元素，夹在开始标签 `<title>` 和结束标签 `</title>` 之间。段落使用 `<p>` 和 `</p>` 标签格式化。

因为这些标签不属于原始文本，所以在进行任何进一步分析（如自然语言处理）之前，应该将它们移除。要移除这些标签，你需要 `Beautiful Soup` 库。

### Beautiful Soup

`Beautiful Soup` 是一个开源 Python 库，用于从 HTML 和 XML 文件中提取可读数据。它随 Anaconda 预装。

让我们在前一节 `requests` 返回的 HTML 文件上使用 `Beautiful Soup`（简称为 `bs4`）：

```
import bs4

soup = bs4.BeautifulSoup(page.text, 'html.parser')
p_elems = [element.text for element in soup.find_all('p')]
speech = ' '.join(p_elems)
print(speech)
pj
```

导入 `bs4` 后，我们调用 `bs4.BeautifulSoup()` 方法，并向它传递包含 HTML 的字符串。`soup` 变量现在引用一个 `BeautifulSoup` 对象，这意味着你可以使用 `find_all()` 方法来定位埋藏在 HTML 文档中段落标签（`<p>`）之间的演讲内容。这会生成一个列表，你可以通过在空格（`' '`）上连接段落元素将其转换为连续的文本字符串。截断后的打印结果如下：

```
I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation.  Five score years ago a great American in whose
symbolic shadow we stand today signed the Emancipation Proclamation.
This momentous decree came as a great beckoning light of hope to
--snip--
```

你现在拥有了可以轻松阅读以及使用 Python 众多语言处理工具进行分析的文本。

### Regex

无论你从哪里获取原始数据，它可能都包含拼写错误、格式问题、缺失值和其他问题，使你无法立即使用它。你需要以某种方式处理它，例如重新格式化、替换或删除某些部分，而且你希望*批量*完成这些操作。幸运的是，*正则表达式*为你提供了广泛的工具来解析原始文本并执行这些任务。

正则（或*理性*）表达式，通常简称为*regex*，是指定*搜索模式*的字符序列。如果你曾在文本编辑器中使用过"查找"或"查找和替换"操作，你可能熟悉这些模式。使用模式匹配，regex 帮助你从不需要的文本中隔离和提取你想要的文本。

Regex 可以完成繁琐但重要的工作，这些工作你通常会交给助理或技术人员。例如，它可以扫描文本以查找与你的研究领域相关的信息。如果你是研究地震的地震学家，你可以编写程序扫描新闻源中关于这些事件的报道，抓取数据，格式化数据，并将其存储在数据库中。

Python 有一个名为 `re` 的内置模块，你可以用它来使用正则表达式。让我们看一个例子，在文本中搜索 10 位电话号码。在这个数据库中，人们以多种方式输入了电话号码，例如区号加括号、使用破折号、使用空格等，但你想使用没有空格的 10 个连续数字。以下是 `re` 和 Python 如何帮助你提取和格式化这些号码：

```
import re

data = 'My phone number: (601)437-4455, also my number: (601) 437-4455, \
          again my number: 601-437-4455, still my number: 601.437.4455'

nums = re.findall(r'[\(]?[1-9][0-9\ \.\-\(\)]-masterpiece]{10,}[0-9]', data)

print(nums)
```


 
导入`re`并输入数据后，你赋值一个名为`nums`的变量，并调用`re.findall()`方法。这种恶魔般的语法看起来像是某种代码（双关语），而且和任何代码一样，你必须知道其中的关键。不深入那些血腥的细节，你基本上是在告诉`findall()`方法以下内容：

- 匹配的文本字符串可能以`(`符号或数字一到九开头`[\(]?[1-9]`。
- 中间可以有数字、空格、句点、破折号或括号`[0-9\ \.\-\(\)]`。
- 匹配的字符串必须包含至少 10 个字符`{10,}`。
- 最后，它必须以零到九之间的数字结尾`[0-9]`。

这第一次尝试找到了所有输入的号码：

```
['(601)437-4455', '(601) 437-4455', '601-437-4455', '601.437.4455']
```

接下来，你需要使用`re.sub()`方法移除非数字字符，该方法将你提供的字符替换为目标字符。`^`告诉该方法找到除零到九之间数字以外的所有内容，并将它们替换为空，用`''`表示：

```
nums_nospace = re.sub('[⁰-9]', '', str(nums))
print(nums_nospace)
```

这产生了一个连续的数字字符串：

```
6014374455601437445560143744556014374455
```

你现在可以使用列表推导式遍历这个字符串，并提取你想要的 10 位数字分组：

```
phone_list = [nums_nospace[x:x+10] for x in range(0, len(nums_nospace), 10)]
print(phone_list)
```

这产生了一个你所需格式的数字列表（作为字符串）：

```
[' drafts6014374455', '6014374455', '6014374455', '6014374455']
```

这个简单的例子既展示了正则表达式的强大，也展示了其语法的令人生畏之处。事实上，正则表达式可能是 Python 中最不 Pythonic 的东西。幸运的是，因为几乎每个人都在与语法作斗争，有很多工具、教程、书籍和备忘单可以帮助你使用它。

你可以在[`docs.python.org/3/howto/regex.html`](https://docs.python.org/3/howto/regex.html)和[`realpython.com/regex-python/`](https://realpython.com/regex-python/)找到不错的"入门"教程。Al Sweigart 的书*Automate the Boring Stuff with Python*，第 2 版（No Starch Press，2019）的第 7 章提供了正则表达式模式匹配的高级概述，Jeffrey Friedl 的*Mastering Regular Expressions*（O'Reilly，2006）则深入涵盖了它们。你可以在网上很多地方找到带示例的备忘单，包括[`learnbyexample.github.io/python-regex-cheatsheet/`](https://learnbyexample.github.io/python-regex-cheatsheet/)。其他网站如[`regexr.com/`](https://regexr.com/)和[`www.regexpal.com/`](https://www.regexpal.com/)让你可以实际操作正则表达式，学习它们的工作原理。

如果你需要处理大量文本，正则表达式将大幅减少你需要编写的代码量，为你节省时间和减少挫折。稍加努力，你就能完全掌控你的数据，解决问题，并将你可能从未意识到可以自动化的东西自动化。

## Dask

`Dask`是一个用 Python 编写的开源并行计算库。它的开发目的是将 Python 生态系统库（如`pandas`、`NumPy`、`scikit-learn`、`Matplotlib`、`Jupyter Notebook`等）从单台计算机扩展到多核机器和分布式集群。Dask 预装在 Anaconda 上。

为了理解 Dask 提供的好处，我们先来谈谈术语。`线程`是程序指令的最小序列，可以由调度器独立管理。`并行处理`指的是将计算任务的不同部分——线程——分配给两个或更多处理器，以加速程序执行。

在过去，计算机的中央处理器（CPU）只有一个微处理器，或者说`核心`，一步一步地执行代码，就像军队排成单列行进。如今，计算机至少配备双核 CPU，即包含两个完整微处理器的芯片，共享一条通往内存和外围设备的路径。高端工作站可以有八个或更多核心。所以，理论上，你的程序不再需要单列行进；它们可以并排运行。也就是说，如果存在非依赖线程，它们可以同时运行，节省大量时间。

但 Python 在并行计算方面存在局限性。尽管计算机现在拥有不止一个 CPU，Python 使用`全局解释器锁（GIL）`来提升单线程的性能，鼓励一次只执行单个线程。这阻碍了使用多个 CPU 核心来实现更快的计算。

使用 Dask，你可以在多核机器上本地或跨数千台机器远程使用 Python 执行并行计算。而且 Dask 还能高效地完成，同时管理内存。为了保持低内存占用，它将大数据集存储在磁盘上，并复制数据块进行处理。它还在生成中间值后尽快丢弃它们。因此，Dask 允许在笔记本电脑上处理 100GB 及更大的数据集，在工作站上处理超过 1TB 的数据。

Dask 由两部分组成：分布式数据结构（API 类似于`pandas` DataFrame 和`NumPy`数组）和任务图/调度器（图 15-4）。它实现了许多与`pandas`相同的方法，这意味着在许多情况下它可以完全替代`pandas`。Dask 还提供`NumPy`和`scikit-learn`的替代品，并且能够扩展`任何`Python 代码。

![Image](img/15fig04.jpg)

*图 15-4：Dask 集合生成由调度器执行的图（由[`dask.org/`](https://dask.org/)提供）*

Dask 会给你的项目增加额外的复杂性，因此你应该主要在有庞大数据集并需要使用集群计算时使用它。Dask 的文档非常出色，网上有很多教程可以帮助你使用该库。

**注意**

你可能听说过 Apache Spark，这是一个比 Dask 更成熟、更"重量级"的替代品，已成为大数据企业领域的主导和受信任工具。它是一个一体化项目，有自己的生态系统，用 Scala 编写，对 Python 有一定支持。你可以在[`docs.dask.org/en/latest/spark.html`](https://docs.dask.org/en/latest/spark.html)找到这两个库的比较。一般来说，如果你已经在使用 Python 和相关库如`NumPy`和`pandas`，你可能会更喜欢使用 Dask。

## 小结

Python 通过其易于使用的核心语言和构建其上的众多库来支持科学工作。这些包不仅免费，而且健壮、可靠、文档完善，这要归功于庞大而活跃的用户社区。

你了解了科学领域一些最重要和最受欢迎的库，包括用于数值和数组计算的`NumPy`和`SciPy`；用于数据分析的`pandas`；用于机器学习的`scikit-learn`；用于神经网络的`Tensorflow`、`Keras`和`PyTorch`；用于计算机视觉的`OpenCV`；以及用于语言处理的`NLTK`。在第 16 章和第 17 章中，我们将介绍用于处理地理数据和创建可视化的库。在第 18 章、19 章、20 章和 21 章中，我们将更深入地探讨`NumPy`、`Matplotlib`、`pandas`和`scikit-learn`。

# 16

## 信息可视化、科学可视化和仪表板库

![image](img/common.jpg)


 
数据可视化是科学不可或缺的一部分。人类天生就是视觉动物，以图形方式查看数据比阅读字符串或数字列表更高效、更直观。有效的图表有助于你清洗、准备和探索数据。你可以用它们来发现异常值和虚假样本、识别模式以及比较数据集。也许最重要的是，它们帮助你与他人清晰沟通，并以易于理解的方式传达你的想法。难怪图形被称为"**交流的巅峰**"。

数据可视化是一个非常广泛的类别，涵盖从用于数据探索和报告的简单图表，到实时运行的复杂交互式 Web 应用。使用 Python，你可以轻松覆盖这一范围。事实上，在创建图形方面，Python 可谓"**富得流油**"。拥有 40 多种不同的绘图库，总有一款适合你。但这正是问题的一部分。

在 Python 的绘图 API 中摸索令人疲惫不堪。用户可能被所有选择所淹没，这些选择涵盖了广泛的功能，既有独特的，也有重叠的。结果，他们通常把更多精力放在学习 API 上，而不是他们的实际工作：探索数据。事实上，这本书的灵感就来自于与其他科学家的交流，他们正因这个问题而感到沮丧。

Python 绘图库的另一个问题是，绝大多数库迫使你编写代码来创建哪怕最简单的可视化。相比之下，像 Tableau 或 Excel 这样的软件，只需点击几下鼠标就能生成合理、美观的图表，对用户的认知负担很小。

幸运的是，许多用户有着相似的需求，只要稍加考虑，你就可以避免走上次优的道路。一般来说，这涉及选择一个高级工具，它能简洁方便地覆盖最常见的任务，通常是在现有工具之上提供更简单的 API。

在接下来的章节中，我们将概览一些 Python 最受欢迎和最有用的绘图和仪表板库。然后，我们将回顾一些逻辑问题，帮助你选择最适合自己需求的绘图库或库。

**注意**

本章中的绘图示例旨在展示代码的复杂性和生成的图表类型。你不需要运行这些代码片段，因为所讨论的许多库并未随 Anaconda 预装。但如果你想亲自测试，可以在产品网页中找到安装说明。我建议你将它们全部安装在一个专用的 conda 环境中（参见第 2 章），而不是把它们塞进你的基础环境。

## InfoVis 和 SciVis 库

我们可以将可视化分为三大类别：InfoVis、SciVis 和 GeoVis（图 16-1）。InfoVis，即信息可视化（Information Visualization）的简称，指的是数据的 2D 或简单 3D 静态或交互式表示。常见例子是统计图表，如饼图和直方图。SciVis，即科学可视化（Scientific Visualization）的简称，指的是物理情境数据的图形表示。这些可视化旨在提供对数据的洞察，尤其是当数据以新颖非常规的方式被研究时。例子包括磁共振成像（MRI）和湍流模拟。GeoVis，即地理可视化（Geovisualization）的简称，指的是通过静态和交互式可视化对地理空间（地理位置）数据进行分析。例子包括卫星图像和地图制作。

![Image](img/16fig01.jpg)

*图 16-1：三种可视化类别及其示例*

表 16-1 列出了 Python 一些较重要的 InfoVis 和 SciVis 绘图库。我们将在接下来的章节中更仔细地了解其中一些，然后再转向仪表板库。然后，在第 17 章中，我们将对 GeoVis 库重复这一工作。

**表 16-1：** Python 主要的 InfoVis 和 SciVis 库

| **类型** | **库** | **描述** | **网站** |
| --- | --- | --- | --- |
| InfoVis | `Matplotlib` | 出版物质量的 2D 和简单 3D 绘图 | *[`matplotlib.org/`](https://matplotlib.org/)* |
| | `seaborn` | 更简单、更美观绘图的 `Matplotlib` 包装器 | *[`seaborn.pydata.org/`](https://seaborn.pydata.org/)* |
| | `pandas` | 便于 `DataFrame` 绘图的 `Matplotlib` 包装器 | *[`pandas.pydata.org/`](http://pandas.pydata.org/)* |
| | `Altair` | 小数据集的简单 2D 绘图 | *[`altair-viz.github.io/`](https://altair-viz.github.io/)* |
| | `ggplot` | 使用 `pandas` 的简单"图形语法"绘图 | *[`yhat.github.io/ggpy/`](https://yhat.github.io/ggpy/)* |
| | `Bokeh` | 支持大型或流式数据集的 Web 交互工具 | *[`bokeh.org/`](https://bokeh.org/)* |
| | `Chartify` | 更易于绘图的 `Bokeh` 包装器 | *[`github.com/spotify/chartify/`](https://github.com/spotify/chartify/)* |
| | `Plotly` | 用于 Web 应用的动态交互式图形 | *[`plotly.com/python/`](https://plotly.com/python/)* |
| | `HoloViews` | 可被多个库使用的可视化数据结构 | *[`holoviews.org/`](http://holoviews.org/)* |
| | `hvPlot` | 基于 `HoloViews`/`Bokeh` 的简易交互式绘图库 | *[`hvplot.holoviz.org/`](https://hvplot.holoviz.org/)* |
| | `Datashader` | 将巨型数据集栅格化以便可视化的工具 | *[`datashader.org/`](https://datashader.org/)* |
| SciVis | `VTK` | 3D 计算机图形可视化工具包 | *[`vtk.org/`](https://vtk.org/)* |
| | `Mayavi` | 支持交互性的 3D 科学可视化工具 | *[`docs.enthought.com/mayavi/`](https://docs.enthought.com/mayavi/)* |
| | `ParaView` | 支持交互性的 3D 科学可视化工具 | *[`www.paraview.org/`](https://www.paraview.org/)* |

**注意**

如果你好奇我们是如何陷入这种混乱局面的，不妨花几分钟看看 James Bednar 的博客文章"Python Data Visualization 2018: Why So Many Libraries?"（[`www.anaconda.com/blog/python-data-visualization-2018-why-so-many-libraries/`](https://www.anaconda.com/blog/python-data-visualization-2018-why-so-many-libraries/)）。你还应该看看他的电子书 *Python Data Visualization* 和 PyViz 网站（[`pyviz.org/`](https://pyviz.org/)），它们旨在帮助用户选择最适合其需求的开源 Python 数据可视化工具，提供了链接、概述、比较、示例和详尽的工具列表。

### Matplotlib

`Matplotlib` 库是一个开源、综合性的库，用于在 Python 中创建出版物质量的静态、动画和交互式可视化。这些主要是 2D 绘图，如条形图、饼图、散点图等，尽管也可以进行一些 3D 绘图（图 16-2）。`Matplotlib` 已有近 20 年历史，旨在为早期版本的 Python 提供熟悉的 `MATLAB` 式界面。`MATLAB` 是一种专有的科学编程语言，其流行度已被 Python 取代。

![Image](img/16fig02.jpg)

*图 16-2：Matplotlib 绘图类型的小样本（由 [`matplotlib.org/`](https://matplotlib.org/) 提供）*

`Matplotlib` 的重点是创建用于出版物的静态图像，以及用于数据探索和分析的交互式图形。这些交互式图形使用 `Qt` 等 GUI 工具包，而非 Web 应用。该库随 Anaconda 预装。

`Matplotlib` 是 Python 可视化的**王者**、**鼻祖**和**大人物**。它是一个庞大而详尽的库，许多替代产品都建立在它之上，正如其他库建立在 `NumPy` 之上一样（包括 `Matplotlib`）。同样，`pandas` 等库的内部可视化工具也利用了 `Matplotlib` 的方法。


 
 Matplotlib 的宗旨是"让简单的事情简单，让困难的事情成为可能"。它适用于所有操作系统，并支持所有常见的图像格式。它的功能非常广泛，让你能够构建几乎任何你能想象到的图表，而且由于 Matplotlib 与 IPython 社区之间的合作，它与其他流行的科学库（如 `pandas`、`NumPy` 和 `scikit-learn`) 高度兼容。

Matplotlib 是一个功能强大但低级的绘图引擎。这意味着你可以通过逐个组件组装图表，从而拥有极大的灵活性和精确控制绘图的选项。但这种自由也带来了复杂性。当创建超出简单图表的任何东西时，你的代码可能会变得丑陋、密集且繁琐。

Matplotlib API 的不友好性在一定程度上被其流行度和成熟度所抵消。简单的在线搜索就能找到几乎任何你想绘制的图表的示例代码。它最宝贵的资源无疑是 Matplotlib `gallery` ([`matplotlib.org/gallery/index.html/`](https://matplotlib.org/gallery/index.html/))，这是一个包含大量图表代码配方的"食谱"。

Matplotlib 的其他问题在于其图表的外观和"可探索性"。虽然 Matplotlib 图表配备了交互功能，如缩放、平移、保存和显示光标的 `location` (图 16-3)，但与更现代库中直接可用的功能相比，这些功能显得有些过时。

![Image](img/16fig03.jpg)

*图 16-3：Matplotlib 图表在外部 Qt 窗口中（左）与在 Jupyter notebook 中内联显示（右）*

默认情况下，Matplotlib 的交互性设计为在 `external` 窗口中工作，而不是与代码在同一屏幕上 `inline` 显示。你可以在 Jupyter Notebook 和 JupyterLab 中强制使用内联交互性，但结果可能会有问题。例如，"保存"按钮可能只是打开一个空白网页，而不是下载图表。其他库还提供了更智能的光标悬停功能，可以显示有关标注数据的自定义信息。

作为 Matplotlib 主导地位和实用性的证明，许多外部包扩展或构建在 Matplotlib 功能之上（参见 [`matplotlib.org/3.2.1/thirdpartypackages/`](https://matplotlib.org/3.2.1/thirdpartypackages/)）。其中两个，`mpldatacursor` 和 `mplcursors`，让你只需几行代码就能为图表添加 `some` 交互式数据光标功能。

同样，还有一些附加的可视化工具包在底层依赖 Matplotlib。其中最重要的是 `seaborn`，它旨在简化绘图并生成比 Matplotlib 默认设置更美观的图表。`seaborn` 和 `pandas` 都是 Matplotlib 的封装器，让你可以用更少的代码访问 Matplotlib 的一些方法。

## `seaborn`

`seaborn` 库是一个基于 Matplotlib 构建的免费开源可视化库。它提供了一个更高级（即更易用）的接口，用于绘制美观且信息丰富的 `statistical` 图形，如条形图、散点图、直方图等。它还内置了密度估计器、置信区间和回归函数。不出所料，它与 `pandas` 和 `NumPy` 中的数据结构集成良好。Seaborn 随 Anaconda 预装。

`seaborn` 的一个目标是通过使用面向数据集的绘图函数，使可视化成为探索和理解数据的核心部分。它使默认图表更美观，并支持构建复杂的可视化。它通过使用高级多图网格和不同的调色板来帮助揭示数据模式（访问 [`seaborn.pydata.org/examples/index.html`](https://seaborn.pydata.org/examples/index.html) 查看一些示例）。

Seaborn 旨在与 `pandas` 中流行的 `DataFrame` 对象良好配合，你可以轻松地将列名分配给绘图轴。它也被认为比 Matplotlib 更适合制作多维图表。

在下面的示例中，最后一行代码生成了一张美观的散点图，包括带有 95% 置信区间的线性回归线、边缘直方图和分布：

```
import seaborn as sns
tips = sns.load_dataset('tips')
sns.jointplot(data=tips, x='total_bill', y='tip', kind='reg');
```

![Image](img/f0424-01.jpg)

`seaborn` 最好的功能之一是 `pairplot`。这种内置绘图类型让你可以在一个图中探索整个 `some` 整个数据集中的成对关系，并可选择查看直方图、分层核密度估计、散点图等。以下是使用帕尔默群岛数据集创建的 `pairplot` 示例，用于识别企鹅物种。数据以 `pandas` `DataFrame` 的形式加载（有关 `pandas` 库的概述，请参见 第 15 章 中的 `pandas` 部分）。

```
import seaborn as sns
penguins = sns.load_dataset('penguins')
sns.pairplot(data=penguins, hue='species', markers=['o', 'X', 's']);
```

![Image](img/f0425-01.jpg)

另一个内置绘图类型 `stripplot` 是一种散点图，其中一个变量是分类变量。它非常适合比较不同企鹅物种的喙长：

```
sns.set_theme(style='whitegrid')
strip = sns.stripplot(x='bill_length_mm', y='species', data=penguins);
```

![Image](img/f0425-02.jpg)

与 Matplotlib 不同，`seaborn` 让你在绘图操作 `during` 期间操作数据。例如，你可以通过在 `barplot()` 方法中调用内置的长度函数 (`len`) 来计算企鹅数据集中体重样本的数量：

```
bar = sns.barplot(data=penguins, x='species', y='body_mass_g', estimator=len)
bar.set(xlabel='Penguin Species', ylabel='Number of Samples');
```

![Image](img/f0426-01.jpg)

让我们看看使用 `seaborn` 自定义图表有多容易。表 16-2 列出了在病毒传播的大约第一年中受 COVID-19 影响最严重的 10 个国家（基于病例数）。死亡率列列出了每 100 例确诊病例中的死亡人数。每 10 万人死亡数列根据国家的总人口计算死亡人数。

**表 16-2：** COVID-19 统计数据

| **国家** | **地区** | **病例数** | **死亡数** | **每 10 万人死亡数** | **死亡率** |
| --- | --- | --- | --- | --- | --- |
| United States | North America | 31,197,873 | 562,066 | 171.80 | 0.018 |
| India | Asia | 13,527,717 | 170,179 | 12.58 | 0.013 |
| Brazil | Latin America | 13,482,023 | 353,137 | 168.59 | 0.026 |
| France | Europe | 5,119,585 | 98,909 | 147.65 | 0.019 |
| Russia | Asia | 4,589,209 | 101,282 | 70.10 | 0.022 |
| UK | Europe | 4,384,610 | 127,331 | 191.51 | 0.029 |
| Turkey | Middle East | 3,849,011 | 33,939 | 41.23 | 0.009 |
| Italy | Europe | 3,769,814 | 114,254 | 189.06 | 0.030 |
| Spain | Europe | 3,347,512 | 76,328 | 163.36 | 0.023 |
| Germany | Europe | 3,012,158 | 78,500 | 94.66 | 0.026 |

来源：[`coronavirus.jhu.edu/data/mortality`](https://coronavirus.jhu.edu/data/mortality)

让我们将 表 16-2 保存为逗号分隔值 (`.csv`) 文件，并使用 `seaborn` 来查看死亡数、每 10 万人死亡率和死亡率之间的关系：

```
import pandas as pd
import seaborn as sns

sns.set_style('whitegrid')
df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
scatter = sns.scatterplot(data=df, 
                          x='Deaths', 
                          y='Deaths/100K Popl', 
                          hue='Country', 
                          style='Country',
                          size='Fatality Rate', 
                          sizes=(50, 200))
scatter.legend(loc='center right', bbox_to_anchor=(1.4, 0.5), ncol=1);
```

![Image](img/f0427-01.jpg)


 
导入`pandas`和`seaborn`后，你设置绘图样式，使其具有白色背景和网格线。然后，以`.csv`格式加载的数据被加载为名为`df`的 pandas `DataFrame`。创建散点图（`scatter`）只需一个命令。标记的颜色（`hue`）和形状（`style`）基于国家，其大小反映致死率，大小范围为 50 到 200。最后，你创建图例并调用绘图。注意，通过使用表 16-2 中的`DataFrame`列名，代码易于阅读和理解。

尽管`seaborn`是`Matplotlib`之上的抽象层，但它提供了对底层`Matplotlib`对象的访问，因此你仍然可以精确控制绘图。当然，你需要在一定程度上了解`Matplotlib`，才能以这种方式调整`seaborn`的默认设置。

`Seaborn`绘图被认为比`Matplotlib`生成的绘图更美观，因此更适合出版物和演示。如果你只想要用更简单的代码和更好的默认设置生成静态图像，这是一个不错的选择。

**注意**

即使你选择使用`Matplotlib`而不是`seaborn`包装器，你仍然 sensible 导入`seaborn`并使用其主题来改善绘图的视觉效果。示例请参见[`www.python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot`](https://www.python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot)和[`seaborn.pydata.org/generated/seaborn.set_theme.html?highlight=themes`](https://seaborn.pydata.org/generated/seaborn.set_theme.html?highlight=themes)。

### pandas 绘图 API

上一章讨论的`pandas`库有自己的绘图 API，`Pandas.plot()`（*[`pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html`](https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html)*）。该 API 已成为创建二维图表的事实标准，因为它可以使用`Matplotlib`和许多其他库作为其绘图后端。这使得你可以使用`pandas`学习一组绘图命令，然后将其应用于广泛的库，以生成静态或交互式绘图。

在`pandas`中绘图可以说是使用 Python 创建可视化最简单的方法。它特别擅长用于数据探索的快速"一次性"绘图。让我们来看一下：

```
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                  'weight': [31.2, 45.2, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar('weight');
```

![Image](img/f0428-01.jpg)

导入`pandas`并制作一个包含女性身高与体重测量数据的 Python 字典后，我们将字典转换为 pandas `DataFrame`。然后，最后两行代码可以立即构建两个绘图！还有什么比这更简单的呢？

这些绘图非常朴素，缺乏任何交互性，但别担心，`pandas`与其他绘图库配合良好。只需很少的努力，你就可以切换到替代绘图工具以获得额外的功能。通过将`pandas`的绘图后端更改为`HoloViews`（我们稍后会讨论的库），你可以生成一个交互式绘图，让你可以缩放、平移、保存，并将光标悬停在数据点上以查看其值。以下是代码及其结果的示例：

```
import pandas as pd

pd.options.plotting.backend = 'holoviews'
female_ht_vs_wt = {'height': [137, 152, 168, 183, 196, 213],
                  'weight': [31.2, 45.2, 58.8, 72.3, 84.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
```

![Image](img/f0429-01.jpg)

请注意，尽管更改了绘图库，你也不需要更改原始绘图代码的任何一行。要查看`Pandas.plot()` API 的其他一些即插即用替代品，请参见*[`pyviz.org/high-level/index.html#pandas-plot-api/`](https://pyviz.org/high-level/index.html#pandas-plot-api/)*。

### Altair

`Altair`是 Python 中一个开源的统计可视化库，与`pandas` `DataFrames`紧密对齐。它深受希望快速可视化小型数据集的人们的欢迎。

`Altair`自动处理许多绘图细节，让你专注于想要做什么，而不是繁琐的"如何做"部分。与上一节中的女性身高与体重示例非常相似，你只需将数据列链接到编码通道，例如 x 轴和 y 轴，即可生成绘图。但这种易用性也有一些缺点。绘图不如`Matplotlib`中制作的绘图可定制，而且没有三维绘图功能。

另一方面，所有`Altair`绘图都可以做成交互式的，这意味着你可以缩放、平移、高亮绘图区域、使用选定数据更新链接图表、启用`tooltips`以将光标悬停在数据点上获取详细信息，等等。`Altair`可视化需要 JavaScript 前端来显示图表，因此应与 Jupyter notebooks 或支持 notebook 的集成开发环境（IDE）一起使用。

与`Matplotlib`和其他*命令式*绘图库逐步构建绘图、没有中间阶段不同，`Altair`本质上是*声明式*的，它生成一个 JSON 格式的绘图对象，从中可以重建绘图。JSON，即 JavaScript Object Notation 的缩写，是一种文件和数据交换格式，使用人类可读的文本来存储和传输数据对象。因此，`Altair`生成的不是由像素组成的绘图，而是由数据加上可视化规范组成的绘图。

因为声明式绘图对象存储了你的数据和相关元数据，所以在绘图渲染命令期间操作数据，或将其与其他数据并排或叠加可视化都很容易。这也可能导致非常大的可视化文件大小，或整个数据集存储在你的 Jupyter notebook 中。尽管有一些变通方法可以帮助你管理内存和性能问题，但该库的文档建议绘图数据不超过 5,000 行（参见*[`altair-viz.github.io/user_guide/faq.html#altair-faq-large-notebook/`](https://altair-viz.github.io/user_guide/faq.html#altair-faq-large-notebook/)*）。

使用 JSON 的另一个缺点是，如果与不可信的服务或不可信的浏览器一起使用，它可能会被黑客攻击。这可能使托管的 Web 应用程序容易受到各种攻击。

### Bokeh

`Bokeh`是一个开源可视化库，支持从非常大或流式数据集创建交互式、支持 Web 的绘图。`Bokeh`（发音为"BO-kay"）获取使用 Python 定义的绘图，并使用 HTML 和 JavaScript（用于交互式网页的主要编程语言）在 Web 浏览器中自动渲染它们。它是维护和支持较好的库之一，并且预装在 Anaconda 中。

`Bokeh`可以输出 JSON 对象、HTML 文档或交互式 Web 应用程序。它有一个三级界面，提供对绘图越来越高的控制，从简单快速到精细详尽。然而，与`Matplotlib`不同，`Bokeh`没有一些常见图表的高级方法，例如饼图、环形图或直方图。这需要额外的工作，并使用`NumPy`等附加库。对三维绘图的支持也有限。因此，从实际角度来看，`Bokeh`的原生 API 主要用于将绘图发布为 Web 应用程序或基于 HTML/JavaScript 的报告的一部分，或者当你需要生成高度交互式的绘图或仪表板时。

`Bokeh`在 Jupyter notebooks 中工作良好，并允许你使用*主题*，你可以预先规定绘图的外观，例如字体大小、轴刻度、图例等。绘图还附带一个工具栏（图 16-4）用于交互，包括缩放、平移和保存。

![Image](img/16fig04.jpg)


 
 *图 16-4：Bokeh 绘图工具栏（由 [`bokeh.org/`](https://bokeh.org/) 提供）*

最后，如果你将数据保存在 pandas 中，可以使用一个名为 `Pandas-Bokeh` 的库（[`github.com/PatrikHlobil/Pandas-Bokeh/`](https://github.com/PatrikHlobil/Pandas-Bokeh/)），它直接消费 pandas 数据对象并使用 Bokeh 进行渲染。这提供了一个比单独使用 Bokeh 更高级、更易用的接口。其他基于 Bokeh 构建的高级 API 包括用于绘图的 `HoloViews`、`hvPlot` 和 `Chartify`，以及用于创建仪表盘的 `Panel`。我们将在本章后面介绍其中大部分内容。

### Plotly

`Plotly` 是一个开源的基于 Web 的工具包，用于制作交互式、出版质量的图形。它与 Bokeh 类似，都构建交互式绘图，从 Python 生成所需的 JavaScript。而且与 Bokeh 和 Matplotlib 一样，Plotly 是一个核心 Python 库，多个更高级的库都构建在其之上。

Plotly 图形以 JSON 数据格式存储。这使它们具有可移植性，并可以使用 R、Julia、MATLAB 等其他编程语言的脚本读取。其基于 Web 的可视化可以在 Jupyter 笔记本中显示，保存为独立的 HTML 文件，或集成到 Web 应用程序中。由于 Plotly 使用 JSON，它存在与 Altair 类似的内存和安全问题（参见 第 429 页 的"Altair"）。

与 Matplotlib 和 seaborn 不同，Plotly 专注于在 Python 中创建动态的交互式图形，以嵌入到 Web 应用程序中。你可以创建基本绘图以及更独特的等高线图、树状图和 3D 图表（图 16-5）。

![Image](img/16fig05.jpg)

*图 16-5：使用 Plotly Express 制作的 3D 散点图*

图 16-6 展示了一个 3D 网格的示例。你甚至可以在图例和标题中显示 LaTeX 公式。

![Image](img/16fig06.jpg)

*图 16-6：在 Plotly/Dash 中绘制的凉鞋 3D 网格*

Plotly 还支持滑块、过滤器以及鼠标悬停和光标点击事件。只需几行代码，你就可以创建吸引人的交互式绘图，在探索数据集时节省时间，并且可以轻松修改和导出。该工具包还允许对多个来源进行复杂的可视化，这与 Tableau 等产品形成对比，后者每个图表只接受一个数据表作为输入。

Plotly 使用 JavaScript 编写，并为 `Dash`（[`dash.plotly.com/introduction`](https://dash.plotly.com/introduction)）提供支持，Dash 是一个用于构建 Web 分析应用程序（称为仪表盘）的开源 Python 框架。Dash 构建在 `Plotly.js` 之上，极大地简化了在 Python 中构建高度定制化的仪表盘。这些应用程序在 Web 浏览器中渲染，可以部署到服务器并通过 URL 共享。Dash 是跨平台的，并且支持移动设备。我们将在 第 445 页 的"Dashboards"部分进一步了解 Dash。

Plotly 还附带了一个更高级、更直观的 API，称为 `Plotly Express`（[`plotly.com/python/plotly-express/`](https://plotly.com/python/plotly-express/)），它提供了用于一次性创建完整图形的简写语法。它有 30 多个用于创建不同类型图形的函数，每个函数都经过精心设计，尽可能保持一致且易于学习，让你在整个数据探索过程中可以轻松地从散点图切换到条形图再到旭日图等。因此，Plotly Express 是使用 Plotly 创建常见图形的推荐起点。

Plotly Express 图表很容易设置样式，使其发挥真正有用的作用。假设你想查看二十年期间的月降雨总量，并看看八月和十月与其他月份相比如何。使用 Plotly Express，你可以轻松突出显示这些月份的线条，使其脱颖而出。借助交互式工具栏，你可以切换 spike lines 和悬停功能来查询数值（图 16-7）。

![Image](img/16fig07.jpg)

*图 16-7：带有突出显示线条、spike lines 和悬停框的 Plotly Express 折线图*

Plotly Express 的另一个有用特性是图例是"活的"。单击图例中的某个类别一次，就会暂时将其从绘图中移除。双击它，所有其他线条都会消失，只留下该类别。这在 图 16-8 中对八月（Aug）类别进行了演示。你甚至可以对绘图进行动画处理，以查看事物随时间的变化。这是解开混乱的"意大利面"式绘图的好方法！

![Image](img/16fig08.jpg)

*图 16-8：双击图例类别会通过移除其他数据来隔离该类别。*

让我们重新审视捕获病毒传播第一年死亡统计数据的 COVID-19 数据集。你需要将以下代码和结果与 第 427 页 的 seaborn 示例进行比较。

```
import pandas as pd
import plotly.express as px

df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
fig = px.scatter(data_frame=df, 
                 x='Deaths', 
                 y='Deaths/100K Popl', 
                 color='Country', 
                 size='Fatality Rate', 
                 text='Country')
fig.update_layout(showlegend=False)
fig.show()
```

![Image](img/f0434-01.jpg)

与之前的 seaborn 代码一样，它非常易读且易于理解。还要注意，Plotly Express 有一个名为 `data_frame` 的特定参数，让你毫无疑问地知道它是为与 pandas 一起工作而构建的。

这里的一个优点是，你可以轻松地在标记上方标注国家名称，让你使用一致的标记形状进行大小比较。你不会获得 seaborn 那样的自动"大小"图例，但 Plotly Express 通过自动允许鼠标悬停事件来弥补这一点，如英国绘图中所示。

Plotly Express 的另一个有用特性是 `facet plot`，它可以让你按地理区域查看之前的散点图：

```
--snip--
fig = px.scatter(data_frame=df, 
                 x='Deaths', 
                 y='Deaths/100K Popl', 
                 color='Country', 
                 size='Fatality Rate', 
                 text='Country',
              ➊ facet_col='Region')
fig.update_layout(showlegend=False)
fig.show()
```

![Image](img/f0435-01.jpg)

我们通过向 `px.scatter()` 方法添加单个参数 ➊ 实现了这一点。

Plotly Express 主要设计用于探索性数据分析。你的数据必须采用非常特定的格式（它针对 pandas DataFrame），你自定义绘图的总体能力有限，而且你可能难以将可视化放入演示文稿中。为了能够完成你可能想要做的一切，你偶尔需要降级到完整的 Plotly API，或者将 Plotly Express 与 Matplotlib 或 seaborn 等其他库结合使用。

还存在一个围绕 Plotly 的独立第三方包装库，称为 `cufflinks`（[`github.com/santosjorge/cufflinks/`](https://github.com/santosjorge/cufflinks/)），它提供了 Plotly 和 pandas 之间的绑定。这帮助你使用 `Pandas.plot()` 接口从 pandas DataFrame 创建绘图，但输出为 Plotly。

Plotly 和 Plotly Express 都便于直接从 pandas DataFrame 构建用于 Web 的图表。而且在 Jupyter 笔记本中创建的绘图基本上可以复制粘贴到 Dash 应用程序中，以实现仪表盘的快速部署。你可以在 [`plotly.com/python/scientific-charts/`](https://plotly.com/python/scientific-charts/) 查看一些使用 Plotly 构建的科学图表示例。

### HoloViews


 
`HoloViews` 是一个开源库（注意，我并没有说它是`绘图`库），旨在通过抽象化绘图过程来简化可视化。`HoloViews` 提供了一组声明式绘图对象，用于存储数据及其关联的元数据，从而使数据交互式可视化变得更加容易。其目标是支持科学研究的整个生命周期，从最初的探索到发表成果，再到工作的复现和新的扩展。

`HoloViews` 允许你将各种容器类型组合成数据结构，以便直观地探索数据。一些容器类型的示例包括：`Layout`，用于将元素并排显示为独立的子图；`Overlay`，用于将元素叠加显示；以及 `DynamicMap`，用于动态绘图，能够自动更新并响应用户交互。要充分理解 `DynamicMap` 容器的妙处，请查看 [`holoviews.org/user_guide/Streaming_Data.html`](https://holoviews.org/user_guide/Streaming_Data.html) 和 [`holoviews.org/user_guide/Responding_to_Events.html`](https://holoviews.org/user_guide/Responding_to_Events.html) 中的动画示例。

`HoloViews` 使用合适的绘图库（如 `Matplotlib`、`Plotly` 或 `Bokeh`）作为后端来生成最终图形。这让你可以专注于数据本身，而不必浪费时间编写绘图代码。作为绘图的"中间人"，`HoloViews` 与 `seaborn` 和 `pandas` 等库集成良好，并且特别适用于使用 `Dask` 和 `Datashader` 等库可视化大型数据集——多达数十亿条数据（例如 [`holoviz.org/tutorial/Plotting.html`](https://holoviz.org/tutorial/Plotting.html)）。

Python 绘图未来的一个愿景是使用一组库来简化在 Web 浏览器中处理小型和大型数据集的过程（图 16-9）。这包括进行探索性分析、制作简单的基于小部件的工具，或构建功能完备的仪表板。

![Image](img/16fig09.jpg)

*图 16-9：HoloViz 维护的库（由 [holoviz.org](http://holoviz.org) 提供）*

在这一协调努力中，`HoloViews` 和 `GeoViews` 为 `Matplotlib`、`Bokeh`、`Datashader`、`Cartopy` 和 `Plotly` 等库提供了单一、简洁且高层次的 API。`Panel` 提供了一种统一的仪表板构建方法，`Datashader` 则支持绘制非常大的数据集。`Param` 支持声明与用户相关的参数，以便在笔记本环境内外使用小部件。这种安排让你可以轻松地在不同后端之间切换，而无需学习每个新绘图库的命令。

认识到典型的图形是由多种视觉表示组合而成的对象，`HoloViews` 使得以两种最常见的方式组合元素变得轻而易举：将多种表示连接成单个图形，或在同一组坐标轴内叠加视觉元素。在制作多图图形时，`HoloViews` 通过自动链接每个图形的坐标轴和选择来提供帮助。它对于创建动态更新的图表也很有用，尤其是那些使用滑块的图表。使用 `Bokeh` 后端，你可以将各种小部件与缩放和平移工具结合使用，以辅助数据探索。

让我们来看一个 Jupyter Notebook 示例，改编自 `HoloViews` 图库（[`holoviews.org/gallery/index.html`](https://holoviews.org/gallery/index.html)），它同时使用 `HoloViews` 和 `Panel` 来生成图形。数据方面，我们将再次使用帕尔默群岛数据集，该数据集量化了三种企鹅物种之间的形态变异。借助 `Panel`，你将能够使用下拉菜单在单个图形中切换和装饰显示的数据。

```
 import seaborn as sns  # For access to penguins dataset.
   import holoviews as hv
   import panel as pn, panel.widgets as pnw
   hv.extension('bokeh')

➊ hv.opts.defaults(hv.opts.Points(height=400, width=500, 
                                   legend_position='right',
                                   show_grid=True))

   penguins = sns.load_dataset('penguins')
   columns = penguins.columns
   discrete = [x for x in columns if penguins[x].dtype == object]
   continuous = [x for x in columns if x not in discrete]
➋ x = pnw.Select(name='X-Axis', value='bill_length_mm', options=continuous)
   y = pnw.Select(name='Y-Axis', value='bill_depth_mm', options=continuous)
   size = pnw.Select(name='Size', value='None', options=['None'] + continuous)
   color = pnw.Select(name='Color', value='None', 
                      options=['None'] + ['species'] + ['island'] + ['sex'])
   @pn.depends(x.param.value, y.param.value, 
               color.param.value, size.param.value) 

➌ def create_figure(x, y, color, size):
       opts = dict(cmap='Category10', line_color='black')
       if color != 'None':
           opts['color'] = color 
       if size != 'None':
           opts['size'] = hv.dim(size).norm() * 20
       return hv.Points(penguins, [x, y], label="{} vs {}".
                        format(x.title(), y.title())).opts(**opts)

   widgets = pn.WidgetBox(x, y, color, size, width=200)
   pn.Row(widgets, create_figure).servable('Cross-selector')
```

在导入 `seaborn`（用于数据）、`HoloViews` 和 `Panel` 之后，你告诉 `HoloViews` 使用哪个绘图库。`Bokeh` 是默认选项，但你可以通过将代码行改为 `hv.extension('matplotlib')` 或 `hv.extension('plotly')` 来轻松更改为 `Matplotlib` 或 `Plotly`。大多数情况下，更改后端不需要对代码的其余部分做任何修改。

下一行 ➊ 是可选的，但展示了 `HoloViews` 的一个不错特性：能够设置你自己的默认选项，以决定你希望图形的外观。在本例中，你设置了图形的大小、图例的位置以及用于所有散点图的背景网格。

接下来，你加载企鹅数据集，该数据集随 `seaborn` 库一起提供，是一个 `pandas` 的 `DataFrame`。为了向用户提供菜单选项，遍历 `penguins` `DataFrame` 中的列，并将内容分配到名为 `discrete` 或 `continuous` 的列表中。`discrete` 列表包含对象，如物种名称、岛屿名称或企鹅的性别。`continuous` 列表用于数值数据，如喙长和喙深。

从 ➋ 开始，你必须指定 `Panel` 小部件将为 x 轴和 y 轴、标记大小和颜色显示哪些选项，包括初始显示内容的默认选项。之后，你定义一个函数来创建图形 ➌，并返回一个 `HoloViews` 的 `Points` 元素。最后两行使用菜单小部件创建图形。

该程序的输出显示在 图 16-10 中。注意图形左侧的下拉菜单和右侧的交互式工具栏。由于我们将大小和颜色的默认值设置为 `'None'`，所有点看起来都一样。

你现在可以使用菜单小部件按物种为点着色（图 16-11），这会在图形的右下角生成图例。将大小选项设置为体重，可以让你定性地将第三个测量值纳入二维散点图中。现在你可以看到，巴布亚企鹅（Gentoo）明显比其他两种企鹅更大。

![Image](img/16fig10.jpg)

*图 16-10：三种不同企鹅物种的喙深与喙长*

![Image](img/16fig11.jpg)

*图 16-11：喙深与喙长，按物种着色，按体重大小显示*

在 图 16-12 中，我们使用下拉菜单更改了数据和大小参数。如你所见，这是一种交互式探索和熟悉数据集的好方法，无需生成大量图形。

![Image](img/16fig12.jpg)

*图 16-12：喙长与体重，按物种着色，按鳍长大小显示*


 
这里的关键点在于，代码引用了`DataFrame`来创建 HoloViews 的`Points`元素。这个对象本质上是`DataFrame`加上关于 x 轴和 y 轴的知识。这使得`DataFrame`变得可绘制。但与其他库中的绘图对象不同，`hv.Points`元素会保留你的原始数据。这使其能够在后续的处理管道中使用（动态演示请参见 HoloViews Showcase，*[`holoviews.org/Tutorials/Showcase.html`](http://holoviews.org/Tutorials/Showcase.html)*）。

正如 Plotly 有 Plotly Express 一样，HoloViz 库也有`hvPlot`，这是一个构建在 HoloViews 之上的更简单的绘图替代方案。这个完全交互式的高级 API 补充了基于 Matplotlib 构建的库（如 pandas 和 GeoPandas）所提供的主要静态绘图，这些库需要额外的库支持才能实现基于 Web 的交互式绘图。它是为 PyData 生态系统及其核心数据容器设计的，允许用户处理多种数据类型（图 16-13）。

![Image](img/16fig13.jpg)

*图 16-13：hvPlot 库为 HoloViews 提供了高级绘图 API。*

hvPlot 库基于 Bokeh 的交互式 API 支持平移、缩放、悬停以及可点击/可选择的图例。在下面的示例中，hvPlot 与 pandas 结合使用来生成交互式绘图：

```
import hvplot.pandas
from bokeh.sampledata.degrees import data as degrees

degrees.hvplot.line(x='Year', y=['Art and Performance', 
                                 'Business', 'Biology', 
                                 'Education', 'Computer Science'], 
                    value_label='% of Degrees Earned by Women', 
                    legend='top')
```

![Image](img/f0440-01.jpg)

这与在 pandas 中绘图一样简单，但请注意图表右侧的工具栏，带有平移、缩放、保存和悬停的图标。后者允许你使用光标查询图表详情，如计算机科学变量所示的弹出窗口。这些选项在使用原生 pandas 绘图时是不可用的。

有关这些库的更多信息，请查看`HoloViz`（*[`holoviz.org/`](https://holoviz.org/)*），这是一个协调一致的项目，旨在让基于浏览器的 Python 数据可视化更易于使用、更易于学习，并且更强大。

### `Datashader`

`Datashader`是一个开源库，专为可视化非常大的数据集而设计。它不是将整个数据集从 Python 服务器传递到浏览器进行渲染，而是将数据集栅格化（像素化）为更小的热图或图像，然后传输进行渲染。像 Matplotlib 这样的流行库在处理仅 100,000 个点时就可能遇到性能问题，而 Datashader 可以处理数亿甚至数十亿个点。例如，图 16-14 绘制了 3 亿个数据点。

![Image](img/16fig14.jpg)

*图 16-14：Datashader 创建的 3 亿个 2010 年人口普查数据点图（由 Datashader 提供）*

Datashader 使得在标准硬件（如笔记本电脑）上处理非常大的数据集成为可能。虽然计算密集型步骤是用 Python 编写的，但它们通过名为`Numopr`（*[`numba.pydata.org/`](https://numba.pydata.org/)*）的工具透明地编译为机器代码，并使用 Dask 分布在多个处理器上。

Datashader 文档强调了该工具在绘图预处理阶段的功能。这意味着 Datashader 通常与其他绘图库配合使用，以执行与大数据集相关的繁重工作。因此，虽然它更侧重于性能和效率，而不是直接生成基本统计图，但它可以与其他工具协作，帮助您绘制大数据集——例如，在散点图中处理常见的过度绘制点问题，即分布点的密度被掩盖（图 16-15）。

![Image](img/16fig15.jpg)

*图 16-15：Datashader（右）能很好地处理过度绘制的点（由[`holoviews.org/`](https://holoviews.org/)提供）。*

在另一个例子中，假设你使用 Bokeh 将数据直接复制到浏览器中，以便用户即使没有正在运行的 Python 进程也能与数据交互。如果数据集包含数百万或数十亿个样本，你将遇到 Web 浏览器的限制。但使用 Datashader，你可以将这个巨大的数据集预渲染为固定大小的栅格图像，以捕获数据的分布。然后，Bokeh 的交互式绘图可以在缩放和平移时动态重新渲染这些图像，使得在 Web 浏览器中处理巨大的数据集变得更加容易（图 16-16）。

![Image](img/16fig16.jpg)

*图 16-16：使用 HoloViews + Bokeh 生成基于 Datashader 的交互式绘图（由[`datashader.org/`](https://datashader.org/)提供）*

你可以在*[`examples.pyviz.org/`](https://examples.pyviz.org/)*的"gerrymandering"示例中看到 Datashader 的精彩应用。与 HoloViews 和多个绘图库协同工作，Datashader 生成了休斯顿人口地图，按种族进行颜色编码，将绘图变成了精美的艺术，具有令人惊叹的水彩般渲染效果，必须亲眼看到彩色版本才能欣赏。

有关将 Datashader 与统计图结合使用的精彩示例，请参见*[`holoviews.org/user_guide/Large_Data.html`](https://holoviews.org/user_guide/Large_Data.html)*。Datashader 的联合创始人 Peter Wang 在*[`www.youtube.com/watch?v=fB3cUrwxMVY/`](https://www.youtube.com/watch?v=fB3cUrwxMVY/)*上提供了关于该库的易于理解的视频概述。

在所有这些示例中，请注意使用 Datashader 会牺牲一些交互性。你仍然可以缩放和平移，但如果没有特殊支持，鼠标悬停事件等将不再起作用，因为浏览器不会保存所有数据点以供检查。作为回报，你将能够可视化数百万个数据点，而无需看着你的电脑陷入停顿。

### `Mayavi`和`ParaView`

一种常见的科学实践是可视化点云，例如你可能在光探测和测距（LIDAR）扫描中找到的那些。像 Matplotlib 这样的通用主力库在一定程度上能够执行此任务，但在交互式可视化点云和其他 3D 绘图时，性能会迅速下降。例如，如果你尝试与大量样本交互，Matplotlib 会变慢，甚至可能使你的计算机崩溃。即使 3D 表示成功渲染，它们看起来也不会很好，而且你可能难以理解所看到的内容。

Datashader 可以帮助解决这个问题，但对于物理过程等图形密集型的 3D 和 4D 可视化，你需要像 Mayavi（发音为 MA-ya-vee）这样的专用库，它能够处理*物理 situated*的规则和不规则网格数据。这在某种程度上将 Mayavi 与 Datashader 区分开来，因为后者更侧重于*任意空间*中的信息可视化，不一定是三维物理世界。

Mayavi2 是一个开源、通用、跨平台的 3D 科学数据可视化工具。它从一开始就被设计为支持脚本编写和可扩展性。你可以将 Mayavi2 导入 Python 脚本，像 Matplotlib 一样将其用作简单的绘图库。它还提供了一个可以独立使用的应用程序（图 16-17）。


 
Mayavi2 使用 Python 编写，采用了功能强大的可视化工具包（VTK）库，并通过 Tkinter 提供图形用户界面。它是跨平台的，可以在任何同时支持 Python 和 VTK 的平台上运行（几乎所有 Unix、macOS 或 Windows 系统）。在一定程度上，你也可以在 Jupyter 笔记本中使用 Mayavi。要查看 Mayavi2 绘图的示例，请访问图库 [`docs.enthought.com/mayavi/mayavi/auto/examples.html`](https://docs.enthought.com/mayavi/mayavi/auto/examples.html)。

![Image](img/16fig17.jpg)

*图 16-17：用于三维可视化的 Mayavi2 应用程序。注意右下角的 Python 控制台。*

`ParaView`（图 16-18）是 Mayavi2 的替代方案。虽然它是为三维设计的，但也支持二维，交互性很强，并且具有 Python 脚本接口。

![Image](img/16fig18.jpg)

*图 16-18：用于三维可视化的 ParaView 应用程序。注意左下角的 Python 控制台。*

`ParaView` 由桑迪亚国家实验室开发，而 Mayavi 是 Enthought 公司的产品，该公司的 Canopy 发行版是 Anaconda 的直接竞争对手。

## 仪表板

`仪表板`是一种易于阅读的交互式图形用户界面，通常实时呈现。仪表板通常显示在链接到数据库的单个网页上，这使得显示的信息能够不断更新。科学仪表板的例子包括气象站、地震监测和航天器跟踪（图 16-19）。

![Image](img/16fig19.jpg)

*图 16-19：NASA 航天器跟踪仪表板（由 [`www.nasa.gov`](https://www.nasa.gov) 提供）*

仪表板可以真正提升数据的可用性和交互性，尤其对于非技术用户而言。只要有互联网连接，它们还可以让数据随时随地可访问。在与外部合作或向分散的利益相关者提供结果时，这一点可能非常重要。

仪表板需要执行多项任务，如分析和可视化数据、监听和接受用户请求，以及通过 Web 服务器返回网页。你可以将不同的库拼凑起来处理这些任务，或者干脆使用专门的仪表板库。

Python 支持五种主要的基于 Web 的高级仪表板库：`Dash`、`Streamlit`、`Voilà`、`Panel` 和 `Bokeh`（表 16-4）。这些库让你可以用纯 Python 创建仪表板，因此无需学习底层的支持语言如 JavaScript 和 HTML。我们之前已经介绍过 `Bokeh`，所以这里将重点介绍其他四个。

**表 16-4：** Python 最重要的仪表板库

| **库** | **描述** | **网站** |
| --- | --- | --- |
| Plotly Dash | 高级生产级/企业级仪表板 | [`plotly.com/dash/`](https://plotly.com/dash/) |
| Streamlit | 从多种绘图库快速轻松地构建 Web 应用 | [`streamlit.io/`](https://streamlit.io/) |
| Voilà | 将 Jupyter 笔记本渲染为独立的 Web 应用 | [`voila.readthedocs.io/`](https://voila.readthedocs.io/) |
| Panel | 与几乎任何库配合使用的交互式 Web 应用 | [`panel.holoviz.org/`](https://panel.holoviz.org/) |
| Bokeh | 大型或流式数据集的 Web 交互性 | [`bokeh.org/`](https://bokeh.org/) |

在我们快速了解这四个工具之前，请注意其他一些库也可以实现仪表板的某些功能。绘图老牌工具 `Matplotlib` 支持多种 GUI 工具包接口，如 `Qt`，可以生成本地应用程序，作为基于 Web 的仪表板的替代方案。虽然有几个库使用 JavaScript 来帮助构建仪表板，但 `Bowtie`（[`bowtie-py.readthedocs.io/`](https://bowtie-py.readthedocs.io/)）让你可以用纯 Python 构建它们。你可以使用 `ipywidgets` 与 Jupyter Notebook 一起构建仪表板，但需要使用单独的部署服务器（如 `Voilà`）来共享它。

如需更多见解，PyViz 托管了一个关于仪表板的页面，其中包括博客文章、比较文章的链接以及替代或支持工具的列表。你可以在 [`pyviz.org/dashboarding/`](https://pyviz.org/dashboarding/) 找到它。

> **注意**
> 我们之前介绍过的 `Bokeh` 包含一个部件和应用库，以及用于绘图和仪表板的服务器。它还支持大数据集的实时流式传输。但是，如果你打算用 `Bokeh` 开发复杂的数据可视化，你需要一些 JavaScript 知识。`Panel` 构建在 `Bokeh` 之上，就像 `seaborn` 构建在 `Matplotlib` 之上一样，同样提供了更高级的工具包来简化仪表板制作。除了 `Bokeh` 之外，它还支持多种绘图库。

### Dash

`Dash` 是 Plotly 开发的开源 Python 框架，作为部署 Web 分析应用的完整解决方案。`Dash` 构建在 `Plotly.js`、`React.js` 和 `Flask`（一个用于从头开始构建 Web 应用的底层框架）之上。`Dash` 应用在 Web 浏览器中渲染，部署到服务器，并通过 URL 共享。这使得 `Dash` 平台无关且支持移动设备。2020 年，Plotly 发布了 `JupyterDash`（[`github.com/plotly/jupyter-dash/`](https://github.com/plotly/jupyter-dash/)），这是一个专为从 Jupyter 环境构建 `Dash` 应用而设计的新库。

使用 `Dash`，只需几个小时就可以用纯 Python 构建一个响应式、自定义的界面。*响应式*，顺便说一下，意味着网页将在各种设备和屏幕尺寸上良好渲染。`Dash` 使用简单的模式来抽象掉仪表板构建过程中的许多工作，例如生成所需的 JavaScript、React 组件、HTML 和服务器 API。事实上，你基本上可以直接从 Jupyter 笔记本中将 Plotly 图形复制粘贴到 `Dash` 应用中。

就仪表板的外观而言，`Dash` 提供了开箱即用的精美默认样式表，但也允许你轻松添加第三方样式。`Dash-bootstrap-components`（[`dash-bootstrap-components.opensource.faculty.ai/`](https://dash-bootstrap-components.opensource.faculty.ai/)）是一个开源库，可以更轻松地构建具有复杂响应式布局的一致风格应用。你还可以使用 Bootswatch 主题（[`www.bootstrapcdn.com/bootswatch/`](https://www.bootstrapcdn.com/bootswatch/）中的任何主题。这些省时的附加组件将让你毫不费力地构建专业的仪表板。

由于其相对成熟的特性、不断扩大的用户社区以及大型企业的采用，`Dash` 现在拥有大量的专业模块、众多仓库以及出色的文档和教程，以帮助构建定制化仪表板。虽然大多数科学家可能旨在制作简单的单页仪表板，但 `Dash` 还可以构建多页、可扩展、高性能的仪表板，并能够在最终布局中融入组织风格指南。这是 `Dash` 与 `Streamlit` 和 `Voilà` 等更友好的工具相比的一个显著特点。

另一方面，`Dash` 主要是为 Plotly 设计的，尽管也可以使用其他第三方绘图库（参见 [https://github.com/plotly/dash-alternative-viz-demo/](https://github.com/plotly/dash-alternative-viz-demo/)）。`Dash` 还要求你使用 HTML 和层叠样式表（CSS）语法工作，而这通常不是 Python 用户愿意做的。这催生了更简单的工具，如 `Streamlit`，我们将在下面介绍。

### Streamlit

`Streamlit` 是一个相对较新的开源库，用于快速构建吸引人的仪表板 Web 应用。作为一个一体化工具，它同时解决了 Web 服务和数据分析的问题。


 
Streamlit 简洁的 API 让你能够专注于数据分析和可视化，而不必为前端和后端的技术问题分心。分享和部署快速便捷，学习曲线可以说是所有 Python 仪表板工具中最短的。因此，Streamlit 的受欢迎程度迅速上升，新功能也在不断添加。

如果说 Dash 侧重于生产环境和企业级场景，那么 Streamlit 则是为快速原型设计而生。它能让你用更少的代码实现更多功能，而且与主要配合 Plotly 使用的 Dash 不同，Streamlit 让你能够轻松混合搭配来自多个库的图表，包括 Plotly、Altair、Bokeh、seaborn 和 Matplotlib。这让你可以为特定的绘图任务选择最佳工具，也让团队成员能够使用自己偏好的绘图库。

对于现有的 Python 脚本来说，Streamlit 可以说是将其快速轻松地转化为交互式仪表板的最佳方式。然而，它不支持 Jupyter Notebook，将代码迁移到 Streamlit 时会遇到一些阻力。另一方面，它与 scikit-learn、TensorFlow/Keras、NumPy、OpenCV、PyTorch、pandas 等主要库非常兼容。如果你对 Streamlit 的默认设计满意，且不需要大量自定义，那么它是快速搭建并运行仪表板的绝佳选择。

## `Voilà`

`Voilà` 是一个开源库，让你能够快速将 Jupyter notebook 转换为可与他人分享的独立交互式仪表板。作为构建在 Jupyter 之上的轻量级封装，它代表了一种非常特定的使用场景，而非完整的仪表板解决方案。

`Voilà` 让项目中非技术背景的人员无需了解 Python 或 Jupyter，也无需在电脑上安装它们，就能使用你的 Jupyter notebooks。如果你已经拥有一个具备所需交互性的 notebook，那么这是将工作转化为仪表板的最短路径。

`Voilà` 主要侧重于渲染。常见的方法是使用 bqplot、Plotly 或 ipywidgets 等 Python 库为 Jupyter notebook 添加交互性（控件），这些库都受到 `Voilà` 的支持。（我们在第 5 章介绍 Jupyter Notebook 时已经了解过 `ipywidgets`。）之后你可能需要格式化 notebook，以隐藏未使用的代码和 Markdown 内容。

`Voilà` 运行 notebook 中的代码，收集输出，并将其转换为 HTML。默认情况下，notebook 的代码单元格会被隐藏。输出内容按其在 notebook 中出现的顺序垂直显示（图 16-20），但你可以使用 `widget layout templates` 来改变单元格输出的位置，例如通过拖拽将其调整为水平布局。然后页面会被保存为网页应用，页面上的控件可以访问底层的 Jupyter 内核。

此时，仪表板仅存在于你的电脑上。要让其他人能够访问，你需要使用公共云计算平台将仪表板部署到云端，例如 Binder、Heroku、Amazon Web Services (AWS)、Google Cloud Platform (GCP)、IBM Cloud 或 Microsoft Azure。

`Binder` 是一个免费的开源 Web 应用，用于管理数字代码仓库，是部署 `Voilà` 应用最便捷的方式之一。使用场景包括研讨会、科学工作流以及团队间的简化共享。Heroku ([`www.heroku.com/`](https://www.heroku.com/)) 对于技术能力较弱且预算有限的人来说也是不错的选择。它管理底层的硬件和服务器基础设施，让你可以专注于完善应用。缺点是，由于网络性能较低，应用可能运行缓慢。你可以在 [`voila.readthedocs.io/en/stable/deploy.html`](https://voila.readthedocs.io/en/stable/deploy.html) 查看更多部署选项。

`Voilà` 生成的仪表板与 Streamlit 大体相似，而且如果你已经准备好 Jupyter notebook，使用起来可能更简单。Jupyter 爱好者也会欣赏 `Voilà` 与 Jupyter 共享控件库，而 Streamlit 则需要你学习它自己的一套自定义控件。你可以在 [`voila-gallery.org/`](https://voila-gallery.org/) 查看一些仪表板示例。

![Image](img/16fig20.jpg)

*图 16-20：仪表板元素保留 Jupyter Notebook 的布局（由 [`voila-gallery.org`](https://voila-gallery.org) 提供）*

## `Panel`

`Panel` 是一个开源 Python 库，让你通过将用户自定义的控件与图表、图像、表格或文本连接，来创建自定义交互式 Web 应用和仪表板。`Panel` 由 Anaconda 创建和维护，是 HoloViz 统一绘图工具家族的一部分（参见图 16-9），并使用 Bokeh 服务器。

`Panel` 有助于支持你的整个工作流程，让你无需承诺只以一种方式使用数据和分析，也无需为了以不同方式使用而重写代码。你可以无缝地从探索数据、创建可复现步骤、在 notebook 中讲述故事，过渡到为目标受众创建仪表板，甚至从仪表板创建 notebook。

`Panel` 基于 Python 语法自动创建前端，无需你编写 HTML 或使用 CSS 创建样式表。它比 Dash 或 Streamlit 更好地与 Jupyter Notebook 集成。如果你已经在使用 Jupyter Notebook，而 `Voilà` 又不够灵活，那么它可以说是你的下一个选择。

与 Streamlit 类似，`Panel` 可以处理来自多个库的可视化内容，包括 Bokeh、Matplotlib、HoloViews 等，让它们能够单独或与控制它们的交互式控件组合时即时显示。由于与 HoloViz 家族（包括 GeoViews）集成，`Panel` 尤其擅长处理地理空间数据。

`Panel` 对象是响应式的，会立即更新以反映其状态的变化。这使得组合可查看对象并将它们链接到简单的单次应用中以完成特定探索任务变得容易。然后你可以在更复杂的组合中重用相同的对象，构建更复杂的应用。你还可以在多个页面之间共享信息，从而构建功能完整的多页面应用。要查看一些仪表板示例以及 `Panel` 如何与多个绘图库配合工作，请访问 [`panel.holoviz.org/gallery/index.html`](https://panel.holoviz.org/gallery/index.html)。

## 选择绘图库

即使是最简单的 Python 绘图库也需要一定的时间和精力来学习，所以不可能 realistically 学会所有库。但面对如此多的绘图选择，该如何取舍呢？

敷衍的答案是，这取决于你想做什么。但事情远不止于此。你需要超越眼前的需求。明年你会做什么？你的团队成员和客户在使用什么？如何从长远角度定位自己，以减少需要学习的库的数量？

以下各节旨在帮助你选择最适合你的库或库的组合。它们包括我们到目前为止讨论过的库，并涉及以下标准：

**数据集大小** 你需要绘制的数据点数量

**图表类型** 你计划制作的图表类型，从统计图表到复杂的 3D 可视化

**格式** 你计划呈现数据的方式，如静态图表、Jupyter notebooks、交互式仪表板等

**多功能性** 库的能力范围，如易用性、制作复杂图表的能力以及仪表板支持

**成熟度** 库的年龄


 
对于前四项标准，我们将考察原生的、开箱即用的功能。尽管通过使用其他库来扩展某个库的功能总是可能的（例如，为了实现交互性），但这里的假设是，普通用户希望避免这类复杂情况。

请记住，我们只讨论了一部分最流行的绘图库。如果你有高度专业化的需求，你需要进行在线搜索以找到最合适的工具。

### 数据集大小

选择绘图库时最重要的起始考虑因素是你计划使用的数据集大小。在当今的大数据世界中，你无法承受可视化过程中出现性能低下或内存问题。尽管有多种方法可以对大数据集进行降采样或以其他方式操作，使其表现得像较小的数据集，但通常应尽可能避免这样做。

图 16-21 展示了使用不同库可以实际绘制的数据大小的粗略范围。这些更多是*相对的*而非*绝对的*，因为最大限制可能取决于你绘制的图表类型、使用的硬件、浏览器性能、是否在 Jupyter notebook 中工作等因素。

![Image](img/16fig21.jpg)

*图 16-21：InfoVis 和 SciVis 库与数据集大小（样本数量）的对比*

我们讨论的大多数 InfoVis 库可以绘制十万到一百万个数据点之间的图表。`Bokeh` 支持基于 `Canvas` 和 `WebGL` 的绘图，默认的 `Canvas` 绘图限制可能在几十万左右。但如果为 `Bokeh` 使用 `WebGL` JavaScript API（*[`get.webgl.org/`](https://get.webgl.org/)*），假设所涉及的特定图表类型支持它，其限制应该与 `Matplotlib` 和 `Plotly` 相似。

更大的数据集需要 `Datashader`，它将图表渲染为图像。SciVis 库 `Mayavi` 和 `ParaView` 可以使用编译的数据库和原生 GUI 应用程序处理数十亿个样本。由于 `HoloViews` 可以使用 `Matplotlib`、`Bokeh` 或 `Plotly` 作为其绘图后端，也可以使用 `Datashader`，因此理论上它可以覆盖图 16-21 中所示的整个范围。

### 图表类型

了解你计划制作的图表类型及其交互程度，将帮助你选择最适合需求的用户友好工具。图 16-22 展示了绘图库的能力，左侧是简单的统计图表，右侧是复杂的 3D 可视化。

![Image](img/16fig22.jpg)

*图 16-22：InfoVis 和 SciVis 库与图表类型的对比*

所有 InfoVis 库都可以处理统计绘图。即使是 SciVis 工具 `Mayavi` 和 `ParaView` 在某种程度上也具有这种能力，尽管它们绝非最佳选择。同样，虽然几个 InfoVis 库可以生成 3D 散点图（图 16-5）和网格图（图 16-2 和 图 16-6），但对于大型复杂 3D 图表（如 图 16-17 和 图 16-18）的高性能可视化，你仍然需要 `Mayavi` 或 `ParaView`。在三大绘图库中，只有 `Bokeh` 没有内置的 3D 功能，但可以通过安装其他库来扩展。

### 格式

了解你将如何展示可视化结果将有助于你选择库，同时尽可能保持简单。除了 `Mayavi`、`ParaView` 等专业产品和仪表板工具外，你可以使用大多数库来生成静态图表和图像，用于打印或报告。如果你需要，请确认是否可以输出平滑的 `SVG` 格式，不过大多数库都支持此选项。图 16-23 展示了更复杂的选项，从 Jupyter notebook 到在浏览器中查看的高度交互式 Web 应用程序。

![Image](img/16fig23.jpg)

*图 16-23：InfoVis 和 SciVis 库与发布格式的对比*

仪表板库的排列方式是：最简单、outh-of-the-box 的位于左侧，更强大、可定制的位于右侧。例如，`Voilà` 仅适用于 Jupyter Notebook，而 `Dash` 可以生成企业级可视化。`Bokeh` 通过 `WebSockets` 运行，`WebSockets` 是一种在客户端和服务器之间保持持久连接的库，允许持续连接的会话，你可以轻松用于多次来回交互。

### 多功能性

有时是有机地，有时是有意地，绘图库会发展成某种"家族"（图 16-24）。例如，`Plotly` 家族有 `Plotly Express` 用于快速简单的绘图，以及 `Dash` 用于仪表板。同样，`HoloViews` 有 `hvPlot` 和 `Panel`，`pandas` 和 `seaborn` 则尽可能简化使用 `Matplotlib` 进行绘图。一个真正多功能的家族可以让你使用简单的语法快速生成图表，深入核心库添加复杂元素，并无缝地将结果作为 Web 仪表板共享。

尽管在一定程度上可以混合搭配这些库，但不得不学习多个库的语法并不太有吸引力。`Plotly` 和 `HoloViews` 都为你提供了完整的内置端到端功能，但这并不意味着你仅限于这两个选项。`Matplotlib` 家族可以"采用"仪表板库，如 `Streamlit`、`Panel` 或 `Voilà`，而 `Chartify`、`Pandas-Bokeh` 和 `hvPlot` 可以作为 `Bokeh` 的"简易"选项。

![Image](img/16fig24.jpg)

*图 16-24：InfoVis 和 SciVis 库的多功能性*

### 成熟度

图 16-25 展示了绘图库的相对年龄。一个库存在的时间越长，它越可能可靠、文档完善，并拥有建立用户基础，产生有用的教程、示例库和扩展。随着时间的推移，用户会遇到 bug、学习使用模式并分享他们的经验。因此，你将能够在 Stack Overflow（*[`stackoverflow.com/`](https://stackoverflow.com/)*）等帮助网站上找到大多数问题的答案。

`Paraview`、`Matplotlib` 和 `pandas` 已经存在很长时间，而 `Voilà` 和 `Panel` 等库则较新。请记住，成熟度是一个某种程度上可扩展的标准。 wildly popular 的库会快速成熟。一个很好的例子是较新的仪表板库 `Dash` 和 `Streamlit`，它们拥有快速增长的用户群，不断添加新功能并补充文档。

![Image](img/16fig25.jpg)

*图 16-25：InfoVis 和 SciVis 库的相对年龄*

## 做出最终选择

尽管最好的绘图库确实可能取决于你的用例以及你的背景和技能水平，但没有人希望每个新项目都从一个工具跳到另一个工具。尽管如此，你很可能无法仅用一个可视化库就应付所有需求，特别是如果你需要做一系列事情，包括可视化复杂的 3D 模拟。

如果你期望*大量*使用 Python，你应该寻找一个尽可能覆盖图 16-21 到 图 16-25 中最大范围的库，例如 `Matplotlib`、`Plotly` 或 `HoloViz` 家族。这些库可能更难学习，但从长远来看是值得的。


 
学习`Matplotlib`的理由一直都很充分，因为它成熟、功能多样、与生态系统集成良好，而且许多其他库都是基于它构建的。作为默认的绘图工具，它是一个稳妥的选择，但如果你更倾向于使用更简单的库，也并非没有办法。如前所述，图 16-21 到 16-24 假设你使用的是所介绍库的原生功能。它们还假设你希望缩放和平移等功能开箱即用。但还有许多其他库只需稍加努力，就能扩展其原生功能。早些时候，你看到了如何通过额外的一行代码，`HoloViews`就能为`pandas`绘图 API 生成的静态图表添加交互性。

使用`Anaconda`，可以轻松安装绘图库并在`Jupyter Notebook`中试用。你应该花点时间通过在线教程进行一些实验。如果你发现自己更喜欢一个相当简单的库或此处未讨论的库，可以搜索能够补充任何缺失功能的库。你也许能够拼凑出一个完美符合你需求的"弗兰肯斯坦"式产品。

最后一点评论：`HoloViz`的概念令人着迷。它的目标是为 Python 提供一个统一、一致且面向未来的绘图解决方案。这值得认真考虑，尤其是如果你还有很长的职业生涯。

**注意**

选择绘图库之后，你仍然需要为数据选择合适的图表类型。一个很好的起点是 From Data to Viz 网站，网址为 [`www.data-to-viz.com/`](https://www.data-to-viz.com/)。在这里，你会找到一个决策树，帮助你根据数据集的格式确定最合适的图表。你还会找到一个"注意事项"页面，帮助你理解并避免一些最常见的数据展示错误。

## 小结

在本章中，我们回顾了用于二维或简单三维静态或交互式数据表示的 InfoVis 库，以及用于物理情境数据图形化表示的更复杂的 SciVis 库。由于 InfoVis 库处理的是条形图和散点图等常见显示，因此有许多库可供选择。

最流行的 InfoVis 库是`Matplotlib`。由于其成熟性和灵活性，其他绘图库如`seaborn`会"包装"`Matplotlib`，使其更易于使用，并提供额外的主题和样式。较新的绘图库如`Bokeh`、`Plotly`和`Holoviews`提供了`Matplotlib`的大部分功能，但还专注于 Web 应用和交互式仪表板的构建。其他工具如`Datashader`则解决了高效绘制大量数据的需求。

选择首选绘图库是一个个人化的决定，受你需要完成的任务以及你愿意付出的努力的影响。由于大多数用户希望尽可能少地学习软件包，最佳解决方案是选择一个绘图"家族"，它能广泛覆盖图表类型、格式、数据集大小等。这需要与成熟（但可能不够统一）的解决方案所带来的价值进行权衡，后者有大量支持，而较新的、文档不够完善的库则试图提供一种无缝、整体的方法，能够经受时间的考验。

# 17 GeoVis 库

![image](img/common.jpg)

*地理空间*数据是指任何包含地理位置参考的数据，例如纬度和经度、街道地址和邮政编码。它对许多科学领域都很重要，包括地质学、地理学、气象学、气候学、生物学、考古学、人类学、海洋学、经济学和社会学。因此，有许多 Python 库专门用于处理地理空间数据。

地理空间数据包括*矢量*数据和*栅格*数据（图 17-1）。对于矢量数据，空间元素（想想多边形、线和点）由 x 和 y 坐标表示。例子包括道路中心线、国家边界和星巴克位置。栅格数据由行和列的矩阵组成，每个单元格（想想像素）关联着某些信息。例子包括航拍照片和卫星图像。这些数据类型可以作为*图层*应用到地图上，让你只显示给定任务所需的内容，例如仅使用基于矢量的街道地图进行导航。你还可以使用矢量数据来计算距离和面积。

![Image](img/17fig01.jpg)

*图 17-1：用矢量数据和栅格数据的组合来表示世界*

*地理信息系统（GIS）*、*全球定位系统（GPS）*和遥感是用于获取、处理和存储地理空间数据的技术示例。Python 的灵活性使其非常适合将数据从文件或数据库整理成可用的形式。大约在 2008 年，主要的 GIS 平台如`ArcGIS`和`QGIS`采用 Python 进行脚本编写、工具制作和分析。因此，Python 现在已成为执行地理空间分析的主要计算机语言。正如统计可视化一样，有数量惊人的 Python 库旨在帮助你可视化地理空间数据。

## 地理空间库

地理空间库的目的是跟踪和使用空间对象类型（如点和多边形）、空间参考系统（用于将地球曲面投影到平面上）、地理和几何格式（用于准确或快速地测量距离和面积）、常见的 GIS 数据格式（用于输入/输出）、空间索引（以加快处理速度）以及地图装饰（如国家边界和海岸线）。大多数库允许你创建动画，要么将帧转换为`MP4`，要么直接作为实时动画。

表 17-1 列出了一些更重要和流行的地理空间库，以及一些专业库。我们将在接下来的章节中对其中几个进行高层次的介绍。

**表 17-1：** Python 中更重要的地理空间库

| 库 | 描述 | 网站 |
| --- | --- | --- |
| `GeoPandas` | GIS 库遇上"带几何的 pandas" | [`geopandas.org/`](https://geopandas.org/) |
| `Cartopy` | 用于投影感知绘图的工具，与 Matplotlib 配合使用 | [`scitools.org.uk/cartopy/`](https://scitools.org.uk/cartopy/) |
| `geoplot` | Cartopy 扩展（"地理空间版的 seaborn"） | [`residentmario.github.io/geoplot/`](https://residentmario.github.io/geoplot/) |
| `Plotly` | 简单的交互式地图 | [`plotly.com/python/maps/`](https://plotly.com/python/maps/) |
| `folium` | 低资源占用的简单交互式地图 | [`python-visualization.github.io/folium/`](https://python-visualization.github.io/folium/) |
| `ipyleaflet` | 基于 ipywidgets 的 Jupyter-LeafletJS 桥接 | [`github.com/jupyter-widgets/ipyleaflet/`](https://github.com/jupyter-widgets/ipyleaflet/) |
| `GeoViews` | 使用 HoloViews 和 Cartopy 的地理绘图 | [`geoviews.org/`](http://geoviews.org/) |
| `KeplerGL` | 在 Jupyter 中可视化大型数据集的工具 | [`docs.kepler.gl/docs/keplergl-jupyter/`](https://docs.kepler.gl/docs/keplergl-jupyter/) |
| `pydeck` | 为 Jupyter 优化的大规模交互性工具 | [`pydeck.gl/`](https://pydeck.gl/) |
| `PyGMT` | 通用制图工具的 Python 包装器 | [`www.pygmt.org/`](https://www.pygmt.org/) |
| `Bokeh` | 响应式绘图，包括 Google 地图上的绘图 | [`docs.bokeh.org/`](https://docs.bokeh.org/) |
| `EarthPy` | 处理空间数据的辅助函数 | [`earthpy.readthedocs.io/`](https://earthpy.readthedocs.io/) |
| `gmplot` | 类 Matplotlib 接口，用于在 Google 地图上绘图 | [`github.com/gmplot/gmplot/`](https://github.com/gmplot/gmplot/) |


 
 | MovingPandas | 用于追踪和分析移动数据的工具 | *[`anitagraser.github.io/movingpandas/`](https://anitagraser.github.io MovingPandas)* |

| cuSpatial | 用于常见空间操作的 GPU 加速工具 | *[`github.com/rapidsai/cuspatial/`](https://github.com/rapidsai/cuspatial/)* |

**注意**

*本章中的绘图示例旨在展示代码的复杂性以及所生成的图表类型。你不需要运行这些代码片段，因为所讨论的大多数库并未随 Anaconda 预装。如果你确实想亲自测试，可以在每个章节引用的产品网页中找到安装说明。我建议你将它们全部安装在一个专用的 conda 环境中（参见第 2 章），而不是直接丢进你的基础环境。*

## GeoPandas

`GeoPandas` 是 Python 中用于解析地理空间数据的最流行的开源库。从名字就可以看出，它扩展了 `pandas` 使用的数据类型（参见第 403 页上的"`pandas`"），使得处理地理空间矢量数据变得类似于处理表格数据。它还支持在 Python 中执行那些原本需要专用空间数据库（如 PostGIS）才能完成的操作。

`GeoPandas` 中的 `GeoDataFrame` 看起来很像 `pandas` 中的表格 `DataFrame`，但多了一个特殊的 "`geometry`" 列来存放位置数据（图 17-2）。

![Image](img/17fig02.jpg)

*图 17-2：geometry 列（方框标注）是 GeoDataFrame 与 DataFrame 的区别所在。*

这个 `geometry` 列将几何对象的*类型*（表 17-2）和绘制所需的*坐标*（经度和纬度）捆绑在一起。

**表 17-2：** GeoPandas 中使用的几何图形

| **几何类型** | **描述** |
| --- | --- |
| `Point` | 点 |
| `MultiPoint` | 一组点 |
| `LineString` | 线段 |
| `MultiLineSting` | 一系列相连的线段 |
| `LinearRing` | 闭合的线集合（零面积多边形） |
| `Polygon` | 由一系列点定义的闭合形状 |
| `MultiPolygon` | 多边形集合 |

`GeoPandas` 不仅使用 `pandas`，还依赖多个其他重要的开源库，以提供一个简单便捷的地理空间数据处理框架。它借助 `Shapely`（*[`pypi.org/project/Shapely/`](https://pypi.org/project/Shapely/)*）处理平面几何形状（如街道中心线或国家边界多边形），`Fiona`（*[`pypi.org/project/Fiona/`](https://pypi.org/project/Fiona/)*）读写地理数据文件格式，`pyproj`（*[`pypi.org/project/pyproj/`](https://pypi.org/project/pyproj/)*）处理投影，`Matplotlib` 绘图，以及 `descartes`（*[`pypi.org/project/descartes/`](https://pypi.org/project/descartes/)*）将 `Shapely` 几何对象与 `Matplotlib` 集成。

因此，你只需几行代码就能从 `GeoSeries` 或 `GeoDataFrame` 绘制地图：

```python
import geopandas as gpd

world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world.plot();
```

![Image](img/f0461-01.jpg)

在这个 Jupyter Notebook 示例中，`world` 变量代表由 `GeoPandas` 内置的全球数据集之一创建的 `GeoDataFrame`。当然，这个简单的图可以进一步定制。你可以传递给 `Matplotlib` 的样式选项，尤其是线条相关的选项，都可以用于 `plot()` 方法。

下面是一个等值区域图（choropleth map）的例子——根据数据值对区域进行着色，展示各国人口：

```python
import geopandas as gpd

world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
world = world[(world.name != 'Antarctica')]  # 省略南极洲。
world.plot(column='pop_est', 
           legend=True,
           legend_kwds={'label': "Population by Country in Billions",
                        'orientation': "horizontal"});
```

![Image](img/f0462-01.jpg)

将 `world` 数据加载为 `GeoDataFrame` 后，筛选数据并重新绘图变得很容易。在之前的图中，我们去掉了南极洲，因为它没有常住人口。现在让我们通过修改一行代码，来看看所有人口超过 3 亿的国家：

```python
world = world[(world.pop_est > 300000000) & (world.name != 'Antarctica')]
```

重新运行代码块后，只显示中国、印度和美国：

![Image](img/f0462-02.jpg)

从历史上看，`GeoPandas` 只能绘制静态地图。现在，借助 `Contextily`（*[`github.com/geopandas/contextily`](https://github.com/geopandas/contextily)*）提供底图，以及 `IPYMPL`（*[`github.com/matplotlib/ipympl`](https://github.com/matplotlib/ipympl)*）在 Jupyter 中实现交互式 `Matplotlib` 绘图，`GeoPandas` 已经可以制作交互式地图了。同样，`hvPlot` 基于 `HoloViews` 构建（参见第 16 章），使用交互式的 `Bokeh` 绘图 API，为 `pandas` 和 `GeoPandas` 输出添加缩放、平移、查询、滑块和可点击图例等功能（图 17-3）。

![Image](img/17fig03.jpg)

*图 17-3：一个带有工具栏和滑块控件的交互式 hvPlot（由 [holoviz.org](http://holoviz.org) 提供）*

安装并导入 `Contextily` 库后，`GeoPandas` 除了支持前面展示的基于轮廓的地理地图外，还可以支持*基于瓦片*的地图。瓦片地图（或*网络地图瓦片*）是在浏览器中通过无缝拼接数十个单独请求的图片或矢量数据文件来显示的地图。Google 地图中的街道和地形图层就是基于瓦片的地图的常见例子。`Contextily` 提供了对 `OpenStreetMap` 和 `Stamen` 等热门瓦片源的便捷访问，让你可以添加类似 Google 地图的背景（图 17-4）。

![Image](img/17fig04.jpg)

*图 17-4：日本东京部分区域的瓦片地图*

与 `pandas` 一样，`GeoPandas` 在单核上运行，但它也支持*空间索引*，这种技术可以在查询大型地理空间数据集时显著提升性能。`GeoPandas` 可以生成空间索引，在某些情况下自动生成，在其他情况下手动生成，方法是让你在 `GeoDataFrame` 上调用 `sindex` 属性。此外，一个新库 `geofeather`（*[`pypi.org/project/geofeather/`](https://pypi.org/project/geofeather/)*）可以显著加快标准空间文件格式（如 `shapefile`）的读写速度。

如果你不打算执行复杂的数据转换或处理数百万条记录，`GeoPandas` 是一个不错的通用工具。使用这个工具绘图需要掌握 somewhat 晦涩的 `Matplotlib` 语法，而且需要额外插件才能添加交互性。`GeoPandas` 最适合处理矢量数据，但你也可以使用 `rasterio`（*[`rasterio.readthedocs.io/en/latest/`](https://rasterio.readthedocs.io/en/latest/)*）进行有限的栅格处理。幸运的是，许多其他地理空间库与 `GeoPandas` 配合良好，所以你可以选择用 `GeoPandas` 组织数据，再用其他工具绘图。

## Cartopy

`Cartopy` 是一个用于制作地图和执行地理空间分析的开源库。它为科学家设计，由活跃的开发社区维护。`Cartopy` 是 Python 标准绘图库 `Matplotlib` 的扩展，并利用了其他库，包括 `NumPy`、`Shapely` 和 `PROJ.4`。

`Cartopy` 以非常"注重投影"而自豪。也就是说，它能处理大量投影（图 17-5），并在这些投影之间转换点、线、矢量、多边形和图像。它还与 `GeoPandas` 配合良好，让你能够轻松创建制图精确的地图，同时比单独使用 `GeoPandas` 更容易地处理栅格数据。如果你使用 `Matplotlib` 进行基本绘图，`Cartopy` 能让你以很少的额外努力将技能拓展到制图领域。


 
 ![Image](img/17fig05.jpg)

*图 17-5：Cartopy 中众多可用地图投影中的几种*

与许多其他地理空间库一样，你只需几行代码即可制作基础地图：

```
import cartopy.crs as ccrs
import matplotlib.pyplot as plt

ax = plt.axes(projection=ccrs.Robinson())
ax.coastlines()
plt.show()
```

![Image](img/f0465-01.jpg)

根据你的配置，Cartopy 可以快速渲染多达一百万个点，但数据量更大时性能会明显下降。你可以在 Cartopy 的图库页面（*[`scitools.org.uk/cartopy/docs/latest/gallery/index.html`](https://scitools.org.uk/cartopy/docs/latest/gallery/index.html)*）查看更多绘图示例，并在 *[`scitools.org.uk/cartopy/docs/v0.19/crs/projections.html`](https://scitools.org.uk/cartopy/docs/v0.19/crs/projections.html)* 查看支持的地图投影列表。

### `Geoplot`

`Geoplot` 是一个相对较新的高级开源地理空间绘图库。作为 Cartopy 和 Matplotlib 的扩展，它自称是"地理空间领域的 seaborn"，这意味着它在底层库的基础上构建，使绘图变得更加简单。

`Geoplot` 旨在与 `GeoPandas` 输入良好配合，并提供一系列易于使用的地理空间可视化功能（ presumably 涵盖你 90% 的需求）。而且由于 `geoplot` 构建在 Cartopy 之上，它可以利用 Cartopy 丰富的地图投影列表。

`geoplot` 的一个突出特性是 `cartogram`（变形地图），这是一种专题地图，其中的多边形（如省份或州）的地理大小会根据所选变量（如人口、国内生产总值或肥胖水平）进行扭曲以成比例显示。在以下来自 `geoplot` 绘图参考页面的示例中，你使用 `geopandas` 和 `geoplot` 的本地数据集 `contiguous_usa` 轻松生成了一幅美国各州人口的变形地图：

```
import geopandas as gpd
import geoplot as gplt
import geoplot.crs as gcrs

contiguous_usa = gpd.read_file(gplt.datasets.get_path('contiguous_usa'))
gplt.cartogram(contiguous_usa, scale='population', 
               projection=gcrs.AlbersEqualArea(), 
               color='black');
```

![Image](img/f0466-01.jpg)

在这幅变形地图中，人口最多的加利福尼亚州显示为其真实大小。其余各州则根据其相对人口规模缩小。

`Geoplot` 还可以让你制作桑基图（Sankey diagram）。这是一种流程图，其中线条和箭头的宽度与所可视化的移动量成比例，例如城市街道上的交通流量（图 17-6）。最著名的桑基图描绘了拿破仑臭名昭著的俄罗斯战役及从莫斯科撤退。

![Image](img/17fig06.jpg)

*图 17-6：华盛顿特区街道日均车流量的桑基图（由 geoplot 提供）*

与 `GeoPandas` 一样，`geoplot` 只能制作静态地图。然而，通过一些额外的工作，例如将图形写入 HTML 并使用 `mplleaflet` 库，你可以实现缩放和平移等交互功能。

如果你愿意放弃大量设计控制权，`Geoplot` 可以让你轻松制作地图。要超越基本功能并制作高度定制化的地图，你需要熟悉 Matplotlib。而且尽管核心文档还不错，但 `geoplot` 的不成熟意味着你可能难以找到与你特定用例匹配的教程或示例。`Geoplot` 目前也处于"维护"状态，没有计划添加新功能。

### `Plotly`

`Plotly` 和 `Plotly Express`（在 第 16 章 中介绍）具有广泛的地理空间数据可视化功能。它们提供多种地图选项，且 `Plotly Express` API 易于使用。你可以用一行代码制作动画等值区域图（choropleth map），并使用 `Dash` 将其部署到 Web 上。

`Plotly` 地图对于快速探索数据、识别异常值和识别趋势非常有用。你可以使用 `GeoPandas` 的便利性，或者如果列中有纬度和经度，可以直接从 `pandas` `DataFrame` 绘图。以下 Jupyter Notebook 示例使用 `Plotly Express`，将 `Plotly` 的全球火山数据集转换为高度交互的图形，仅需几行代码。

```
➊ import pandas as pd
   import plotly.express as px

   f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
   df = pd.read_csv(f, encoding="iso-8859-1")
➋ fig = px.scatter_geo(data_frame=df,
                        lat='Latitude',
                        lon='Longitude',
                        hover_name='Type',
                        hover_data={'Type':False,
                                    'Country':True, 
                                    'Volcano Name':True},
                        symbol='Type',
                        color='Type',
                        projection='orthographic')
   fig.show()
```

![Image](img/f0468-01.jpg)

大部分代码由导入库 ➊ 和加载数据组成，然后才执行实际绘图 ➋。在此图中，你可以使用光标抓取并旋转地图，就像它是一个真实的三维地球仪一样。你可以将光标悬停在火山标记上，获取一个弹出窗口，列出火山的类型以及其他信息，如位置、国家和名称。你还可以选择让标记可点击，这样只有在你故意使用鼠标按钮时才会出现弹出窗口。

如果你查看此图的右上角，会看到一个工具栏，允许你截图、平移、缩放等。这些工具非常有帮助，尤其是当你需要分辨紧密排列的数据点时，例如冰岛众多的火山（图 17-7）。

![Image](img/17fig07.jpg)

*图 17-7：Plotly Express 根据缩放级别以适当的比例重新呈现数据。*

你还可以使用 `Plotly` 制作 3D 曲面图，其自动工具栏允许围绕多个轴旋转。以下是一个单座火山的示例：

```
import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv(
"https://raw.githubusercontent.com/plotly/datasets/master/volcano.csv")
fig = go.Figure(data=[go.Surface(z=df.values)])
fig.update_layout(title='Volcano', 
                  autosize=False,
                  width=600, height=600,
                  margin=dict(l=65, r=50, b=65, t=90))
fig.show()
```

![Image](img/f046 proseguir-01.jpg)

与大多数其他地理空间库一样，`Plotly` 和 `Plotly Express` 支持基于 `瓦片` 的地图（参见 图 17-4），用于添加街道、地形、影像等。与 `GeoPandas` 不同，你可以直接访问这些功能，无需单独的库（如 `Contextily`）。

如果你想快速构建交互式绘图，在其中可以通过将光标悬停在区域上来查询地图，或在地图同一屏幕上放置用户输入控件（如滑块），`Plotly` 和 `Plotly Express` 是不错的选择。而且借助 `Plotly` 的 `Dash` 库（参见 第 446 页 的"Dash"），你可以无缝将工作转换为仪表板。

### `folium`

开源 `folium` 库让你可以使用 `Leaflet.JS` 可视化地图，`Leaflet.JS` 是一个功能强大的 JavaScript 库，用于在大多数移动和桌面平台上构建交互式 Web 地图应用程序。`folium` 于 2013 年首次发布，非常受欢迎，因此你会在互联网上找到大量材料来帮助你学习如何使用它并根据你的需求进行定制。

使用 `folium`，你可以从 `OpenStreetMap`、`Mapbox` 和 `Stamen` 等地图服务中选择多种 `瓦片集`（tilesets）。`瓦片集` 是将栅格或矢量数据分割成统一网格的正方形瓦片集合，最多有 22 个预设缩放级别。它们让你毫不费力地制作出精美的 leaflet 地图：

```
import folium

map = folium.Map(location=[29.7, -95.2147])
map
```

![Image](img/f0470-01.jpg)


 
这个 Jupyter Notebook 示例默认使用 OpenStreetMap 瓦片。地图中心的位置坐标采用纬度和经度表示（这可能会让你困惑，因为许多现代库使用经度-纬度的顺序）。你可以使用 `LatLong.net` (`https://www.latlong.net/geo-tools`) 等工具查找某个地址的这些值，或者简单地通过在线搜索地理特征的坐标来获取。也可以使用鼠标在 folium 地图上查询这些信息。该地图还支持缩放；当你放大时，会获得越来越详细的信息，直到用尽可用瓦片集的缩放级别。

folium 的另一个优势是对 `markers`（标记）的支持。你可能见过这些泪滴形状的图标，它们用于在谷歌地图上标识搜索位置。Folium 自带几种预定义标记，还允许你使用自定义图像或访问免费图标库来构建自定义标记。你还可以包含带有内容的弹出窗口。让我们来看一个示例：

```
import folium

map = folium.Map(location=[37.15, -111.1], tiles='stamen terrain') 
folium.Marker(location=[37.1, -111.17],
              popup="Water Sample #2",
              icon=folium.Icon(color="black")).add_to(map)
map
```

![Image](img/f0471-01.jpg)

这段代码使用"Stamen Terrain"瓦片来描绘犹他州鲍威尔湖周围的区域。该标记代表水质采样的位置，点击它可以显示样本编号。

现在让我们回顾一下第 467 页"Plotly"中使用的火山数据集。如果你正在运行代码，可以从 Free `onlinewebfonts.com` (`https://onlinewebfonts.com/fonts`) 或 `Iconfinder` (`https://iconfinder.com/`) 等网站下载火山图标。

```
import pandas as pd
import folium
from folium import plugins

f = "https://raw.githubusercontent.com/plot FAR/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
map = folium.Map(tile='Stamen Terrain', control_scale=True)
for index, row in df.iterrows():
    volcano_icon = folium.features.CustomIcon('volcano_icon.png', 
                                              icon_size=(25, 25))
    folium.Marker(location=(row['Latitude'], row['Longitude']),
                  popup=row['Type'],
                  icon=volcano_icon,
                  tooltip=(row['Type'],
                           row['Country'], 
                           row['Volcano Name'])
                 ).add_to(map)
mini_map = folium.plugins.MiniMap(toggle_display=True)
map.add_child(mini_map)
map
```

这段脚本生成了另一张世界火山位置地图。图 17-8 是该地图放大到冰岛的区域，与图 17-7 类似。注意自定义的火山图标、地形背景、悬停窗口、右下角的索引地图以及左下角的比例尺。所有这些都只需几行代码即可实现。

![Image](img/17fig08.jpg)

*图 17-8：使用 folium 绘制的冰岛火山*

由于 folium 嵌入了大量信息，文件大小可能会变得相当大。例如，前面的代码生成了一个 138MB 的 notebook 文件。

将 folium 与流行的 GeoPandas 库结合使用，是可视化地理参考数据的好方法。假设你正在研究法国巴黎周围的城市"热岛"效应。你记录了城市东部 Thousands of temperature measurements，并使用 GeoPandas 来处理这些数据。使用 folium 热力图，这些测量值会根据地图的缩放级别进行聚合或分离（图 17-9）。你还可以添加时间序列，从而能够查看一天、一个月、一年等时间内的温度变化。借助 folium 的 `MarkerCluster` 插件，你可以将相同的技术应用于单个标记。只是不要尝试添加图例；folium 对此功能的支持仅限于等值线图。

![Image](img/17fig09.jpg)

*图 17-9：温度数据热力图——缩小视图（左）与放大视图（右）*

folium 库专为简洁性、性能和易用性而设计。通过将 GeoPandas 等 Python 库的数据分析能力与 LeafletJS 的地图优势相结合，folium 让你能够生成具有多层数据表示的地图。包含街道地图和地形地图等实用背景非常容易，而且有许多插件可用于扩展 folium 的功能（参见 `https://python-visualization.github.io/folium/plugins.html#folium-plugins`）。

### `ipyleaflet`

`ipyleaflet` 开源交互式小部件库基于 `ipywidgets` (`https://github.com/jupyter-widgets/ipywidgets/`)。与 folium 类似，`ipyleaflet` 封装了 Leaflet.JS，为 Jupyter Notebook 和 JupyterLab 提供地图功能。虽然 folium 被认为更易于使用，但 `ipyleaflet` 被认为更具可定制性，并提供了更多交互途径。

`ipyleaflet` 中的所有内容，如瓦片地图和标记，都是交互式的，你可以从 Python 或 Notebook 界面动态更新属性。而且由于 `ipyleaflet` 构建在 `ipywidgets` 之上，你可以编写使用小部件来捕获用户输入的程序。

假设你正在编制地球撞击坑的统计数据。在这个示例中，你使用测量控件和鼠标来交互式地查找乍得共和国 Aorounga 撞击坑的半径和面积：

```
from ipyleaflet import Map, MeasureControl, basemaps

m = Map(basemap=basemaps.OpenTopoMap,center=(19.0933, 19.2431), zoom=11)
measure = MeasureControl(position='bottomleft', 
                         active_color = 'black',
                         primary_length_unit = 'kilometers')
m.add_control(measure)
measure.completed_color = 'red'
m
```

![Image](img/f0474-01.jpg)

点击地图上的方形 (![Image](img/icon01.jpg)) 图标可激活"测量距离和面积"工具。然后你可以点击两个位置来获取它们之间的线性测量值，或者绘制多边形来获取面积，如前面的示例所示。你甚至可以自定义单位。

另一个有趣的控件选项是 `SplitMap`，它允许你在同一位置比较不同的图层集。假设你正在研究欧洲的夜景，你想知道是哪个城市造成了明亮的光点。只需几行代码，你就可以生成一个双层显示来回答这个问题：

```
from ipyleaflet import Map, basemaps, basemap_to_tiles, SplitMapControl

m = Map(center=(42.6824, 365.581), zoom=5)
left_layer = basemap_to_tiles(basemaps.Esri.WorldStreetMap)
right_layer = basemap_to_tiles(basemaps.NASAGIBS.ViirsEarthAtNight2012)
control = SplitMapControl(left_layer=left_layer, right_layer=right_layer)
m.add_control(control)
m
```

![Image](img/f0475-01.jpg)

前面的代码生成了一张"分割"地图，左侧显示城市和街道，右侧显示夜间卫星视图。你可以抓住屏幕中央的圆形"|||"标记并向两侧拖动，以牺牲一方为代价扩展另一方（图 17-10）。这样可以让你窥视夜间地图下方的城市和道路，而无需通过组合地图或调整上层地图的透明度来使单一地图变得杂乱。你还可以放大以查看较小的城市。

![Image](img/17fig10.jpg)

*图 17-10：SplitMap 边界向右拖动*


 
 `Magnifying Glass`（放大镜）是一个非常有趣的功能，它可以让你在不改变地图整体缩放级别的情况下查看细节。激活后，你只需用光标在地图上移动一个圆形区域，即可在圆圈内获得放大的视图（图 17-11）。它在任何缩放级别和所有可用的基础地图上都能工作。

![Image](img/17fig11.jpg)

*图 17-11：ipyleaflet 中的放大镜选项*

这些功能中的大部分，以及标记聚类等功能，在 folium 中也可用，不过你可能需要使用插件（*[`python-visualization.github.io/folium/plugins.html#folium-plugins/`](https://python-visualization.github.io/folium/plugins.html#folium-plugins/)*）来复现 ipyleaflet 中的功能。然而，这种功能重叠不包括将用户交互（如选择）返回到 Python 进行进一步处理的方法，因为 folium 只提供从 Python 到 JavaScript 地图的单向路径。

**注意**

`Similar`（与 ipyleaflet 类似），Jupyter-gmaps（[`github.com/pbugnion/gmaps/`](https://github.com/pbugnion/gmaps/)）也是基于 Jupyter 交互式小部件框架构建的，但它连接的是 Jupyter 和 Google Maps，而不是 Leaflet.JS。

## `GeoViews`：HoloViz 方案

HoloViz 维护的库在第 16 章中讨论过（见图 16-9），它们为处理地理空间数据提供了统一的解决方案。这包括仪表板和其他类型的交互式可视化。在这个开源库集合中，HoloViews 为地理空间数据提供了很多支持，包括执行基础地球科学工作的能力。

对于更高级的工作，尤其是涉及地图投影的工作，HoloViz 包含一个专门的地学库，称为 `GeoViews`。GeoViews 构建在 HoloViews 之上，地理绘图类型基于 Cartopy 库，可以使用 Matplotlib 或 Bokeh 作为绘图后端。

GeoViews 让你能够处理大型、多维的地理数据集，快速可视化子集或组合，并访问底层原始数据。它设计为与 `Iris` 和 `xarray` 库配合使用，调取数据格式包括 NumPy arrays、pandas DataFrames 和 GeoPandas GeoDataFrames。在这些情况下，数据被包装在 HoloViews 或 GeoViews 对象中，提供即时交互式可视化（见第 436 页的 "HoloViews"）。地理投影使用广泛的 Cartopy 坐标参考系统。

与其他地学库一样，GeoViews 让你能够访问各种有用的数据库、多边形集合（如国家边界）以及 Primates 和地形的瓦片地图。绘图只需几行代码即可完成，如下面的官方网页 Jupyter Notebook 示例所示：

```
import geoviews as gv
import geoviews.feature as gf
from cartopy import crs

gv.extension('bokeh')
(gf.ocean + gf.land + gf.ocean * gf.land * gf.coastline * gf.borders).opts(
'Feature', projection=crs.Geostationary(), global_extent=True, height=325).cols(3)
```

![Image](img/f0477-01.jpg)

GeoViews 对 GeoPandas 数据结构的支持使得 shapefile 和 choropleth 图的绘制变得容易。以下是使用 GeoPandas 数据集绘制人口 choropleth 地图的示例：

```
import geopandas as gpd
import geoviews as gv
from cartopy import crs

gv.extension('bokeh')
gv.Polygons(gpd.read_file(gpd.datasets.get_path('naturalearth_lowres')),
            vdims=['pop_est', ('name', 'Country')]).opts(width=600,
            projection=crs.Robinson())
```

![Image](img/f0478-01.jpg)

最后，这是火山示例的一个变体。由于 GeoViews 是 HoloViz 的一部分，你可以选择使用 `hvPlot` 进行绘图，我个人觉得它更容易使用（就像 Plotly Express 之于 Plotly）：

```
 import pandas as pd
   import holoviews as hv
   import hvplot.pandas

   f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
   df = pd.read_csv(f, encoding="iso-8859-1")

   # Reassign the dataframe with only 3 volcano types:
   df = df[(df['Type'] == 'Cone') | 
           (df['Type'] == 'Stratovolcano') | 
           (df['Type'] == 'Shield volcano')] 
   marker = hvBacked by hv.dim('Type').categorize({'Cone': 'triangle', 
                                       'Shield volcano': 'circle', 
                                       'Stratovolcano': 'square'}) 
   size = hv.dim('Type').categorize({'Cone': 6,
                                     'Shield volcano': 5,
                                     'Stratovolcano': 4})
   df.hvplot.points('Longitude', 'Latitude', 
                    color='Type',
                    marker=marker,
                    size=size,
                    hover_cols=['Volcano Name'],
                    coastline=True)
```

![Image](img/f0479-01.jpg)

在这种情况下，`DataFrame` ➊ 中除盾状火山、层状火山和锥状火山之外的所有火山类型都被删除了。然后对地图进行了自定义，用独特的形状 ➋、大小和颜色来绘制这些火山类型。虽然这里没有展示，但你也可以选择分配默认的形状和大小。

注意右侧的工具栏，有平移、缩放、保存等图标，以及可自定义的悬停窗口。遗憾的是，没有像 Plotly Express 那样可以在正射投影中旋转地球的工具，因为 `hvPlot` 只使用 Bokeh 而不是 Plotly 作为绘图后端。

GeoViews 的一个主要卖点是，它是一个整体的、面向未来的解决方案的一部分，旨在满足你所有的绘图和制图需求。缺点是，与其他库相比，文档相对有限。

## `KeplerGL`

`KeplerGL JupyterLab extension` 是一个高级的开源地学库，构建在 Mapbox GL（*[`www.mapbox.com/`](https://www.mapbox.com/)*）和 deck.gl（*[`deck.gl/`](https://deck.gl/)*）之上。后者是一个由 WebGL（GPU）驱动的框架，使用分层方法可视化探索大型数据集。它有广泛的图层类型目录，包括位图、图标、点云、网格、等高线、地形等（见 *[`deck.gl/docs/api-reference/layers/`](https://deck.gl/docs/api-reference/layers/)*）。

Uber 开发了 `KeplerGL`（*[`kepler.gl/`](https://kepler.gl/)*），作为一个基于 Web 的工具，使各种经验和技能水平的用户都能更轻松地创建有意义的数据可视化。它专为处理大型地理空间数据集而设计，尤其是与移动性相关的数据集。它包含令人印象深刻的功能，包括 GUI（图 17-12），让你可以拖放数据集、使用内置的时间序列动画、进行 3D 可视化、处理数百万个数据点、实时执行空间聚合，以及通过调整颜色、更改大小、过滤等方式自定义地图。

![Image](img/17fig12.jpg)

*图 17-12：KeplerGL 中用于自定义地图的界面在 JupyterLab 中运行（由 KeplerGL 提供）。*

在 Jupyter 中运行 KeplerGL GUI 时，你可以完全不用 Python。你可以将数据文件拖放到浏览器中，用不同的地图图层进行可视化，通过过滤和聚合来探索它，最终将最终可视化导出为静态地图或动画视频。该网站将引导你完成地图制作工作流程（*[`docs.kepler.gl/docs/user-guides/b-kepler-gl-workflow/`](https://docs.kepler.gl/docs/user-guides/b-kepler-gl-workflow/)*），并向你展示如何使用 GUI 的友好菜单（图 17-13）。

![Image](img/17fig13.jpg)

*图 17-13：KeplerGL 界面中用于选择地图图层类型的菜单（由 KeplerGL 提供）*


 
KeplerGL 提供了一组 Mapbox 底图作为背景，包括陆地、水域、道路、建筑物轮廓、3D 建筑和标注。你需要注册 Mapbox，免费计划每月包含 50,000 次地图下载，对于大多数小型应用来说已经足够。此外，你只能使用 CSV、GeoJSON、pandas `DataFrame` 或 GeoPandas `GeoDataFrame` 格式的数据，这排除了实时流数据的可能性。

设置和使用 KeplerGL 比其他地理空间库稍微复杂一些。它可以在 JupyterLab 中运行，并且（目前）必须使用 Python 的标准包管理器（`pip`）安装，而不能使用 `conda` 或 `conda-forge`。

## `pydeck`

`pydeck` 图形库是一组 Python 绑定，针对 Jupyter Notebook 环境进行了优化，用于使用 `deck.gl` 制作空间可视化。如上一节所述，`deck.gl` 是一个基于 WebGL 的框架，通过分层方式可视化探索大型数据集。

`pydeck` 库让你能够在 Python 中访问完整的 `deck.gl` 图层目录。你可以创建精美的 `deck.gl` 地图（图 17-14），而无需使用大量 JavaScript，并且可以将这些地图嵌入到 Jupyter notebook 中，或导出为独立的 HTML 文件。该库设计为与流行的 JavaScript 底图提供商（尤其是 Mapbox）协同工作，但其他地图瓦片解决方案（如 OpenStreetMap）可能具有不同程度的兼容性。

![Image](img/17fig14.jpg)

*图 17-14：英国人身伤害道路交通事故（[`pydeck.gl/gallery/hexagon_layer.html`](https://pydeck.gl/gallery/hexagon_layer.html)）*

`Pydeck` 支持大规模更新，例如颜色更改或数据修改，可处理数十万可视化数据点的 2D 和 3D 更新。与 `ipyleaflet` 类似，它也支持双向通信，即可视化中选中的数据可以传递回 Jupyter Notebook 内核。例如，你可以将政府来源加载到地图中的几何数据传递到 pandas `DataFrame` 中。

让我们再次访问火山数据库。以下在 Jupyter notebook 中输入的代码片段将数据加载为 pandas `DataFrame`，然后生成一张聚焦非洲之角的全球地图：

```
 import pandas as pd
   import pydeck as pdk

   f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
   df = pd.read_csv(f, encoding="iso-8859-1")
➊ layer = pdk.Layer('ScatterplotLayer', 
                     df, 
                     get_position=['Longitude', 'Latitude'], 
                     auto_highlight=True,
                     get_radius=10_000, 
                     radius_min_pixels=1,
                     radius_max_pixels=10_000,  
                     get_fill_color='[255, 255, 255]',
                     pickable=True)
➋ view_state = pdk.ViewState(longitude=42.59, latitude=11.82, 
                              zoom=5, min_zoom=1, max_zoom=8, 
                              pitch=0, bearing=0)
   r = pdk.Deck(layers=[layer], initial_view_state=view_state)
➌ r.to_html("scatterplot_layer.html")
```

![Image](img/f0482-01.jpg)

导入库并将 CSV 文件读取为 `DataFrame` 后，你调用 `pydeck` 的 `Layer` 方法并选择 `ScatterplotLayer` ➊。在此过程中，你还设置点半径为 10 公里，颜色为白色，并使其"可拾取"（pickable），以便将光标悬停在每个点上时可以看到 `DataFrame` 中的相关数据（如地图上"Dama Ali"火山所示）。

接下来，你需要设置 `view_state`，它告诉 `pydeck` 地图的中心位置、缩放级别以及倾斜度和方位角 ➋。最后两个参数让你可以生成倾斜视图，如图 17-14 所示。最后，你告诉 `pydeck` 如何渲染地图并将其保存为 HTML 文件 ➌。

如果你花几分钟尝试这个示例，一些问题会变得明显。要为每种火山类型分配唯一的颜色，你需要使用以下代码在 `DataFrame` 中创建一个新列：

```
color_lookup = pdk.data_utils.assign_random_colors(df['Type'])
df['color'] = df.apply(lambda row: color_lookup.get(row['Type']), axis=1)
```

同样，如果你想要图例，你需要使用 Matplotlib 等外部库来制作一个（搜索 `matplotlib.pyplot.colorbar`），然后将其渲染在 `pydeck` 可视化旁边。相比之下，Plotly Express 和 `hvPlot` 示例中的这些任务要么非常直观，要么完全自动完成。

这些问题部分源于 `pydeck` 的不成熟，可能在你阅读本文时已经得到解决。然而，目前的结论是，`pydeck` 最适合保留用于大数据集的数据分析用例——而这正是它的优势所在。

使用 `pydeck`，你可以用 Python 访问 *Google Earth Engine*（*[`earthengine.google.com/`](https://earthengine.google.com/)*），这是一个用于处理卫星图像和其他地球观测数据的云计算平台。Earth Engine 托管着多 PB 的地理空间数据集和卫星图像目录，包括回溯 40 多年的历史地球图像。它每天摄取图像，将其存储在公共数据档案中，然后免费提供给学术、非营利、商业和政府用户进行全球规模的数据挖掘。

除了允许访问大型地理空间数据仓库外，Earth Engine 还提供分析大型数据集所需的计算能力、API 和其他工具。据该网站称，这些工具提供行星规模的分析能力，使科学家、研究人员和开发人员能够检测变化、绘制趋势图并量化地球表面的差异。

`pydeck-earthengine-layer` 包装器（*[`github.com/UnfoldedInc/earthengine-layers/tree/master/py/`](https://github.com/UnfoldedInc/earthengine-layers/tree/master/py/)*）使用 `deck.gl` 图层为 Earth Engine API（*[`earthengine-layers.com/`](https://earthengine-layers.com/)*）将 `pydeck` 连接到 Google Earth Engine。这使得用 Python 可视化海量地理空间数据集成为可能。于 2020 年发布的 `pydeck` 包装器可以通过 `conda-forge` 轻松安装。要使用它，你需要使用启用了 Earth Engine 的 Google 帐户进行身份验证（你可以在 *[`earthengine.google.com/new_signup/`](https://earthengine.google.com/new_signup/)* 注册）。

虽然 Earth Engine 可视化通常基于栅格，但 `pydeck` 让你能够混合栅格和矢量图形，从而开辟新的可视化机会。你可以添加交互性，例如基于悬停的工具提示，还可以将 Earth Engine 数据解释为地形高程以 3D 方式显示。你甚至可以使用 Earth Engine *平台*（*[`earthengine.google.com/platform/`](https://earthengine.google.com/platform/)*）上传和操作自己的数据集。

为了帮助你入门，Earth Engine 附带了许多预打包的数据集（*[`developers.google.com/earth-engine/datasets/`](https://developers.google.com/earth-engine/datasets/)*）和示例案例研究（*[`earthengine.google.com/case_studies/`](https://earthengine.google.com/case_studies/)*）。借助 `pydeck` 和 Earth Engine，你可以监测降雨和洪水、植被变化、森林火灾和森林砍伐、城市扩张等，而无需将数千张卫星图像下载到你的计算机。

如果你期望定期处理"行星规模"的数据集，`pydeck` 是一个很好的解决方案。它比 KeplerGL 更容易安装，因为你可以使用 `conda-forge`。虽然它无法与 Plotly Express 或 `hvPlot` 在快速绘制小数据集的简单图表方面竞争，但随着产品的成熟，这一差距应该会开始缩小。

## `Bokeh`


 
 Bokeh，在第 16 章中介绍过，是 Python 主要的绘图库之一。与 Matplotlib 和 Plotly 库类似，它也自带地理空间功能（[`docs.bokeh.org/en/latest/docs/user_guide/geo.html`](https://docs.bokeh.org/en/latest/docs/user_guide/geo.html)）。

Bokeh 可以接受来自多个来源的地理空间数据，包括 GeoPandas 和 GeoJSON。它还可以使用 Web 墨卡托投影的 XYZ 瓦片服务。通过`gmap()`方法，你可以在谷歌地图上绘制图形符号，但必须向该方法传入谷歌 API 密钥，而且任何将 Bokeh 与谷歌地图结合使用的操作都必须遵守谷歌的服务条款。

尽管 Bokeh 可以让你复现其他库中已有的地理空间功能，如等值线图、热力图、地图瓦片等，但你可能会发现这个过程更加困难。用户常见的抱怨是文档和学习资源有限。初学者还可能在"中级"API 上遇到困难，它说不上难，但也说不上容易。通过使用 hvPlot 等高级 API 可以在一定程度上缓解这个问题，hvPlot 使用 Bokeh 作为其后端绘图引擎。

## 选择 GeoVis 库

至此，你可能已经得出结论：在 Python 中选择任何可视化库就像买新车一样。你永远无法在一个地方获得所有想要的功能，而且每一个真正有用的功能都有一个相应的限制迫使你做出妥协。

然而，还是有希望的。得益于 Contextily、IPYMPL、hvPlot 等"桥接"库，地理空间绘图库之间的界限正变得越来越模糊。此外，大多数库都可以与 GeoPandas（Python 解析地理空间数据的主力工具）配合使用，而 Datashader 等库可以帮助绘制大型数据集。

尽管如此，仍然有一些重要的差异可以指导你决定使用哪个或哪些库。如前一章所述，成熟度可能是绘图库之间的一个区分因素。图 17-15 展示了截至 2022 年各种 GeoVis 库的年龄。此图与图 16-26 的比例相同，如果你比较两者，就会发现即使是最古老的 GeoVis 库，其年龄也不到最古老的信息可视化和科学可视化库的一半。

![Image](img/17fig15.jpg)

*图 17-15：GeoVis 库的相对年龄*

尽管如此，围绕 GeoPandas、folium 和 Plotly 等成熟且广泛使用的库的讨论数量意味着你会找到大量关于如何使用它们的资料。它们经过了更多的实战检验，你不太可能是第一个遇到令人沮丧的 bug 或导致停滞不前的限制的人。同时，一些较 younger 的库有着"老底子"。例如，geoplot 构建在 Cartopy 之上，GeoViews 构建在 HoloViews 和 Cartopy 之上，而这两个库的用户数量是 GeoViews 本身的 10 倍。一个库是否成熟且被广泛使用，在某种程度上取决于它所构建的基础库。

为了进一步区分各个库，让我们聚焦于其优势所在。本书假设大多数科学家希望尽可能减少编程工作，只学习一种 API。为此，图 17-16 中的阴影单元格表示某个库的开箱即用的显著特性，这是基于开发者的声明、在线教程和评论以及我个人经验的综合因素。颜色越深表示越好，限定条件已做标注。缺乏阴影并不一定意味着某个库缺少该功能，而是指 1）与竞争库相比处于次要地位，或 2）需要使用额外的库来实现。

![Image](img/17fig16.jpg)

*图 17-16：重要 Python 地理空间库的优势（带限定条件的阴影标注）*

例如，Cartopy 的主要卖点之一是其强大的投影系统，允许进行高精度制图，同时具备在不同参考系统之间执行复杂数据转换的能力。这并不意味着其他库会把纽约市画到大西洋中间，只是意味着在处理投影方面，它们次于 Cartopy 以及构建于其上的库。因此，如果这项能力对你非常重要，那么 Cartopy、geoplot 和 GeoViews 应该列入你的考虑范围。

folium 和 ipyleaflet 库附带了大量易于获取的地图瓦片。GeoPandas 通过 Contextily 库提供了对这些瓦片的访问。虽然这不是一个很高的门槛，但它确实打破了*科学优先，编程次之*的前提。

如果你预计会进行大量的遥感工作，pydeck 库提供了与谷歌地球引擎的便捷连接，后者拥有 PB 级的卫星影像。

就易用性而言，Plotly Express 和 folium 无可匹敌。它们代表了绘图的"甜蜜点"，在数据集不是很大的情况下，很多事情都能做得很好。要体会这一点，请尝试用其他库和相同数量的代码复现图 17-7 中的 Plotly Express 地图，如第 467 页所示。

如果你已经是 seaborn 和 Matplotlib 用户，你应该会觉得 GeoPandas、Cartopy 和 geoplot 比较直观。GeoViews 的文档有限，但你可以使用 hvPlot（同样属于 HoloViz 家族）作为易于使用的"类 Plotly Express"绘图选项（参见第 476 页的"GeoViews：HoloViz 方法"）。

GeoViews 似乎在某种程度上符合所有条件。它是一个全能的、一站式的库，作为统一的 HoloViz 家族的一部分，可能让你在未来处于有利位置。GeoViews 于 2016 年首次发布，有时间增长其人气，并希望其配套文档也能跟上。

就数据规模而言，大多数库绘制数十万点都没有问题，但许多库在处理更大数据集时开始吃力。这可以通过 Datashader 在一定程度上缓解。虽然它本身不是地理空间库，但对于处理真正大型地理空间数据的科学家来说，它是必备库。它将可视化过程分解为多个步骤并并行运行，以快速创建大数据集的显示。同样，pydeck 帮助你管理通过谷歌地球引擎等网站获取的海量数据集。

最后，GeoPandas 没有勾选很多方框并不意味着你不会使用它。它仍然是最流行的地理空间数据处理工具。只是有更好的方式来绘制和探索结果。

## 小结

地理空间数据包含向量和/或栅格数据，并包含对地理位置的引用。在本章中，我们回顾了用于绘制此类数据的更重要的 Python 库。

用于解析地理空间数据的最流行的开源 Python 库是 GeoPandas，它还带有构建在 Matplotlib 之上的绘图功能。由于许多其他包都可以与 GeoPandas 配合使用，你可能会发现自己使用这个库来准备数据，而使用其他工具来绘制结果。

如第 16 章中讨论的信息可视化库一样，你对地理空间绘图库的个人选择将在很大程度上取决于你需要绘制什么——无论是现在还是将来——以及你愿意付出多少努力。为了帮助你做出选择，图 17-16 提供了主要地理空间库的开箱即用显著特性的总结。但请记住，你总是可以使用"桥接"库来拼凑一套自定义的软件包组合，以填补缺失的功能。

# 第四部分

## 核心库


 
在所有对科学领域至关重要的 Python 库中，`NumPy`、`Matplotlib` 和 `pandas` 可以说是最基础的三者。这三个库构成了一幅三联画，每一联都建立在前一联的基础之上。它们共同构成了 Python 中大多数科学和数据分析工作的巨大画布。

是什么让这些库如此重要？首先，它们成熟、可靠，并且被广泛应用于多个学科。作为成熟的库，它们拥有庞大的支持网络，包括在线论坛、教程、用例示例，以及许多专门介绍每个库的优秀纸质书和电子书。此外，它们还是其他重要库的基础。要想在大多数科学和工程领域中熟练运用 Python，就需要对 `NumPy`、`Matplotlib` 和 `pandas` 有一定了解。

在接下来的三章中，我们将依次介绍这些包。由于每个库都可以写成专著，我们将重点关注这些库的用途、对新用户来说已被证明困难或令人沮丧的组件，以及开始将这些包应用于你自己项目所需的基本功能。

## 18 NUMPY：数值 PYTHON

![image](img/common.jpg)

`NumPy` 是 *Numerical Python* 的缩写，作为 Python 数值计算的基础库。它扩展了 Python 的数学能力，并构成了许多科学和数学包的基础。因此，你需要理解 `NumPy` 才能有效使用 Python 的科学库，例如 `Matplotlib`（用于绘图）和 `pandas`（用于数据分析）。

`NumPy` 是开源的，并且随 Anaconda 预装。它增强了 Python 标准库中的内置工具，这些工具对于许多数据分析计算来说过于简单。使用 `NumPy`， bare 可以进行快速运算，包括数学运算、逻辑运算、形状操作、排序、选择、I/O、离散傅里叶变换、基本线性代数、基本统计运算、随机模拟等。

`NumPy` 的核心是 *数组* 数据结构，它基本上是一个值的网格。通过使用预编译的 C 代码、多维数组以及对数组进行操作的函数，`NumPy` 加快了较慢算法的运行速度，并以高度高效的方式执行高级数学计算。`NumPy` 还使得处理包含数百万到数十亿样本的大型、均匀数据集变得更加容易。

如果你不理解数组，就无法理解 `NumPy`，所以在本章中，我们将首先关注这些特性，然后介绍该库的一些基本功能。如需进一步学习，请访问官方网站（*[`numpy.org/`](https://numpy.org/)*），该网站包含"快速入门"以及更详细的教程和指南。

## 数组简介

在计算机科学中，数组是一种数据结构，包含一组相同大小和数据类型的元素（值或变量）（在 `NumPy` 中称为 *dytpes*）。数组可以通过非负整数元组、布尔值、另一个数组或整数进行索引。

下面是一个二维整数数组的示例，由两行三列的网格组成。由于数组使用方括号，它们看起来很像 Python 列表：

```
array([[0, 1, 2],
       [3, 4, 5]])
```

要从此数组中选择元素，可以使用标准索引和切片技术。例如，要选择元素 2，你需要先索引行，然后索引列，使用 `[0][2]`（记住：Python 从 0 开始计数，而不是 1）。

你可能希望使用数组的原因有几个。通过索引访问单个元素非常高效，使得运行时间与数组大小无关。事实上，数组让你可以对整个数据块执行复杂计算，而无需循环遍历并逐个访问每个元素。因此，基于 `NumPy` 的算法比原生 Python 中的算法快几个数量级。

除了速度更快之外，数组将数据存储在连续的内存块中，从而比内置的 Python 序列（如列表）具有显著更小的内存占用。例如，列表基本上是一个指针数组，指向（可能）存储在非连续块中的异构 Python 对象，使其远不如 `NumPy` 数组紧凑。因此，数组通常是可靠高效存储数据的首选数据结构。例如，流行的 `OpenCV` 计算机视觉库将数字图像处理和存储为 `NumPy` 数组。

### 使用维度和形状描述数组

理解数组需要了解它们的布局。数组中的 *维度* 数是从数组中选择元素所需的索引数。你可以将维度视为数组的 *轴*。

数组中的维度数，也称为其 *秩*，可用于描述数组。图 18-1 是一维、二维和三维数组的图形示例。

![Image](img/18fig01.jpg)

*图 18-1：一维、二维和三维数组的图形表示*

数组的 *形状* 是一个整数元组，表示数组在每个维度上的大小，从第一个维度（轴 0）开始。示例形状元组显示在 图 18-1 中每个数组的下方。这些元组中整数的数量等于数组的秩。

一维数组，也称为 *向量*，只有一个轴。这是最简单的数组形式，相当于 Python 的列表数据类型。以下是 图 18-1 中 1D 数组在 Python 中的样子：

```
array([5, 4, 9])
```

具有多个维度的数组基本上是数组中的数组。同时具有行和列的数组称为 2D 数组。图 18-1 中的 2D 数组的形状元组为 `(2, 3)`，因为其第一个轴（0）的长度为 2，第二个轴（1）的长度为 3。

2D 数组用于表示 *矩阵*。你可能在数学课上记得，这些是元素（如数字或代数表达式）的矩形网格，按行和列排列，并用方括号括起来。矩阵以优雅紧凑的方式存储数据，尽管包含许多元素，但每个矩阵都被视为一个单元。

以下是 图 18-1 中 2D 数组在 Python 中的渲染示例：

```
array([[4.1, 2.0, 6.7],
       [0.3, 9.4, 2.2]])
```

具有三个或更多维度的数组称为 *张量*。如前所述，数组可以具有任意数量的维度。以下是 图 18-1 中 3D 数组的示例：

```
array([[[1, 0, 1, 1],
        [0, 1, 1, 1],
        [1, 1, 0, 1]],

       [[0, 0, 0, 0],
        [0, 0, 0, 0],
        [1, 1, 0, 1]]])
```

张量可能难以在二维显示中可视化，但 Python 会尝试帮助你。注意空白行如何分隔构成 3D 网格的两个堆叠矩阵。你还可以通过计算输出开头的方括号数量来确定数组的秩。三个连续的方括号意味着你正在处理一个 3D 数组。

### 创建数组

`NumPy` 通过其 `ndarray` 类处理数组，该类别名也称为 `array`。`ndarray` 名称是 *N-dimensional* 的缩写，因为这个类可以处理任意数量的维度。`NumPy` `ndarrays` 在创建时具有固定大小，不能像 Python 列表或元组那样增长。更改 `ndarray` 的大小会创建一个新数组并删除原始数组。

**注意**

*你应该知道 `numpy.array` 与 Python 标准库中的 `array.array` 不同。后者只是一维数组，与 `NumPy` 数组相比功能有限。*


 
NumPy 自带多个用于创建 ndarray 的内置函数。这些函数让你可以直接创建数组，或将现有的序列数据类型（如元组和列表）转换为数组。表 18-1 列出了一些更常用的创建函数。我们将在后续章节中更详细地介绍其中一些函数。你可以在 *[`numpy.org/doc/stable/reference/routines.array-creation.html`](https://numpy.org/doc/stable/reference/routines.array-creation.html)* 找到创建函数的完整列表。

## 表 18-1：数组创建函数

| 函数 | 描述 |
| --- | --- |
| `array` | 通过推断或指定 dtype，将输入序列转换（复制）为 ndarray |
| `asarray` | 类似于 `array`，但选项更少，且默认不创建副本 |
| `arange` | 类似于内置的 `range()` 函数，但返回 ndarray 而非列表 |
| `linspace` | 返回指定区间内的等间距数字 |
| `ones` | 生成给定形状和 dtype 的全 1 ndarray |
| `ones_like` | 生成与输入数组形状和 dtype 相同的 ones ndarray |
| `zeros` | 生成给定形状和 dtype 的全 0 ndarray |
| `zeros_like` | 生成与输入数组形状和 dtype 相同的 zeros ndarray |
| `empty` | 为给定形状的未填充新 ndarray 分配新内存 |
| `empty_like` | 基于输入数组为未填充的新 ndarray 分配新内存 |
| `full` | 生成给定形状和 dtype 的 ndarray，所有值均设为填充值 |
| `full_like` | 接受输入数组并生成相同形状和 dtype 的填充数组 |
| `eye` | 返回对角线为 1、其余位置为 0 的方形二维数组 |
| `identity` | 类似于 `eye`，但无法指定对角线索引 |

由于数组必须包含相同类型的数据，数组需要知道传递给它的 dtype。你可以选择让函数推断最合适的 dtype（尽管你可能需要检查结果），或者将 dtype 作为额外参数显式提供。

一些常用的 dtype 列在 表 18-2 中。"代码"列列出了可以传递给函数的简写参数，使用单引号括起来，例如 `dtype='i8'` 代替 `dtype='int64'`。有关支持的数据类型的完整列表，请访问 *[`numpy.org/doc/stable/user/basics.types.html`](https://numpy.org/doc/stable/user/basics.types.html)*。

## 表 18-2：常用 NumPy 数据类型

| 类型 | 代码 | 描述 |
| --- | --- | --- |
| `bool` | `?` | 布尔类型（`True` 和 `False`）。 |
| `object` | `O` | 任意 Python 对象类型。 |
| `string_` | `Sn` | 固定长度的 ASCII 字符串类型，每个字符占 1 字节。`n` 参数表示最长字符串的长度，例如 `'S15'`。 |
| `unicode_` | `Un` | 固定长度的 Unicode 类型，字节数取决于平台。`n` 参数表示最大长度，例如 `'U12'`。 |
| `int8`, `uint8` | `i1`, `u1` | 有符号和无符号 8 位（1 字节）整数类型。 |
| `int16`, `uint16` | `i2`, `u2` | 有符号和无符号 16 位整数类型。 |
| `int32`, `uint32` | `i4`, `u4` | 有符号和无符号 32 位整数类型。 |
| `int64`, `uint64` | `i8`, `u8` | 有符号和无符号 64 位整数类型。 |
| `float32` | `f4` 或 `f` | 单精度浮点类型。 |
| `float64` | `f8` 或 `d` | 双精度浮点类型，与 Python 的 `float` 兼容。 |
| `float128` | `f16` 或 `g` | 扩展精度浮点类型。 |
| `complex64` | `c8` | 由两个 32 位浮点数表示的复数。 |
| `complex128` | `c16` | 由两个 64 位浮点数表示的复数。 |
| `complex256` | `c32` | 由两个 128 位浮点数表示的复数。 |

对于字符串和 Unicode dtype，最长字符串或 Unicode 对象的长度必须包含在 dtype 参数中。例如，如果数据集中最长的字符串有 12 个字符，则分配的 dtype 应为 `'S12'`。这是必要的，因为所有 ndarray 元素应具有相同的大小。无法创建可变长度字符串，因此必须确保分配足够的内存来容纳数据集中所有可能的字符串。当使用现有输入时（例如将字符串列表转换为数组），NumPy 可以为你完成此计算。

由于 dtype 使用的内存量是自动分配的（或可以输入的），NumPy 知道创建 ndarray 时要分配多少内存。表 18-2 中的选择让你可以充分控制数据在内存中的存储方式，但不要让这吓到你。大多数时候，你只需要知道正在使用的基本数据类型，例如浮点数或整数。

## NUMPY 如何分配内存

NumPy 的精妙之处在于其内存分配方式。下图展示了存储在 3x4 二维数组中的信息，数字从 0 到 11，由图底部的"Python 视图"示意图表示。你已经熟悉 dtype、dimensions 和 data 等参数，因此让我们重点关注内存分配和 strides。

![Image](img/f0496-01.jpg)

ndarray 的值作为连续内存块存储在计算机的 RAM 中，如图中的"内存块"示意图所示。这是高效的，因为处理器更喜欢内存中的项目以块的形式存在，而不是随机分散。后者发生在使用 Python 数据类型（如列表）存储数据时，列表会跟踪内存中对象的指针，产生降低处理速度的"开销"。

为了帮助 NumPy 解释内存中的字节，dtype 对象存储有关数组布局的额外信息，例如数据的大小（以字节为单位）和数据的字节顺序。由于我们在示例中使用的是 `int32` dtype，每个数字占用 4 字节内存（32 位/每字节 8 位）。

Ndarrays 带有一个属性 `strides`，它是一个元组，表示在遍历数组时在每个维度上步进的字节数。该元组告知 NumPy 如何将连续的内存块转换为图中所示的 Python 视图数组。

在图中，内存块由 48 字节组成（12 个整数 x 每个 4 字节），一个接一个地存储。数组的 strides 指示在内存中必须跳过多少字节才能沿某个轴移动到下一个位置。例如，我们必须跳过 4 字节（1 个整数）才能到达下一列，但跳过 16 字节（4 个整数）才能移动到下一行的相同位置。因此，该数组的 strides 为 `(16, 4)`。

### 使用 `array()` 函数

创建数组最简单的方法是将序列（如列表）传递给 NumPy 的 `array()` 函数，然后将其转换为 ndarray。我们现在就这样做来创建一个一维数组。首先使用别名 `np` 导入 NumPy（这是约定俗成的，可以减少调用 NumPy 函数时所需的输入量）：

```
In [1]: import numpy as np

In [2]: arr1d = np.array([1, 2, 3，` 4]) 

In [3]: type(arr1d)
Out[3]: numpy.ndarray

In [4]: print(arr1d)
[1 2 3 4]
```

你也可以通过将变量传递给 `array()` 函数来创建 ndarray，如下所示：

```
In [5]: my_sequence = [1, 2, 3, 4]

In [6]: arr1d = np.array(my_sequence)

In [7]: arr1d
Out[7]: array([1, 2, 3, 4])
```

要创建多维数组，请向 `array()` 传递嵌套序列，其中每个嵌套序列的长度相同。以下示例使用包含三个嵌套列表的列表来创建二维数组：

```
In [8]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7, 8]])

In [9]: print(arr2d)
[[0 1 2]
 [3 4 5]
 [6 7 8]]
```

每个嵌套列表都成为二维数组中的新行。要从元组构建相同的数组，你需要将 `In [8]` 行中的所有方括号 `[]` 替换为圆括号 `()`。

**注意**


 
 *当你打印数组时，NumPy 会按照以下布局显示：最后一个轴从左到右打印，倒数第二个轴从上到下打印，其余的也从上到下打印，每个切片之间用空行隔开。因此，1D 数组打印为行，2D 数组打印为矩阵，3D 数组打印为矩阵列表。*

现在，让我们检查一些 2D 数组的属性，例如它的 `shape`

```
In [10]: arr2d.shape
Out[10]: (3, 3)
```

它的维度数

```
In [11]: arr2d.ndim
Out[11]: 2
```

以及它的 `strides`：

```
In [12]: arr2d.strides
Out[12]: (12, 4)
```

虽然数组中的元素必须是相同的数据类型，但这并不意味着你不能将元素以混合序列类型（如元组和列表）的形式传递给 `array()` 函数：

```
In [13]: mixed_input = np.array([[0, 1, 2],(3, 4, 5), [6, 7, 8]])

In [14]: mixed_input
Out[14]: 
array([[0, 1, 2],
       [3, 4, 5],
       [6, 7, 8]])
```

这之所以能工作，是因为 NumPy 读取的是序列中元素的数据类型，而不是序列本身的数据类型。

然而，如果你尝试传递长度不同的嵌套列表，就不会有这么好的运气了：

```
In [15]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]])

C:\Users\hanna\AppData\Local\Temp/ipykernel_19556/570173853.py:1:
VisibleDeprecationWarning: Creating an ndarray from ragged nested sequences
(which is a list-or-tuple of lists-or-tuples-or ndarrays with different
lengths or shapes) is deprecated. If you meant to do this, you must specify
'dtype=object' when creating the ndarray.
    arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]])
```

你可以通过将 `dtype` 改为 `object` 来避免此警告，如下所示：

```
In [16]: arr2d = np.array([[0, 1, 2], [3, 4, 5], [6, 7]], dtype='object')

In [17]: print(arr2d)
[list([0, 1, 2]) list([3, 4, 5]) list([6,7])]
```

注意，你现在得到的是一个列表对象的 1D 数组，而不是你想要的整数 2D 数组。就像数学矩阵一样，如果你计划将数组用于数学计算，数组需要具有相同数量的行和列（对此有一定的灵活性，但我们将在"广播"部分再讨论）。

现在，让我们看看超过两维的数组。`array()` 函数将序列的序列转换为二维数组；将序列的序列的序列转换为三维数组；以此类推。因此，要创建 3D 数组，你需要向函数传递多层嵌套的序列。下面是一个使用嵌套列表的例子：

```
In [18]: arr3d = np.array([[[0, 0, 0],
    ...:                   [1, 1, 1]],
    ...:                  [[2, 2, 2],
    ...:                   [3, 3, 3]]])

In [19]: arr3d
Out[19]: 
array([[[0, 0, 0],
        [1, 1, 1]],

       [[2, 2, 2],
        [3, 3, 3]]])
```

在这个例子中，我们传递了一个包含两个嵌套列表的列表，每个嵌套列表又包含两个嵌套列表。注意输出数组中间有一个空行。这在视觉上将函数创建的两个堆叠的 2D 数组分隔开来。

在创建高维数组时，跟踪所有的括号可能会很麻烦，而且对视力有害。幸运的是，NumPy 提供了额外的数组创建方法，这些方法可能比 `array()` 函数更方便。我们将在接下来的章节中介绍其中一些。

### 使用 `arange()` 函数

为了创建包含数字序列的数组，NumPy 提供了 `arange()` 函数，它的工作方式类似于 Python 内置的 `range()` 函数，只是它返回的是数组而不是不可变的数字序列。

`arange()` 函数接受与 `range()` 类似的参数。这里，我们创建一个从 0 到 9 的整数 1D 数组：

```
In [20]: arr1d = np.arange(10)

In [21]: arr1d
Out[21]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

我们还可以添加 `start`、`stop` 和 `step` 参数来创建一个 0 到 10 之间的偶数数组：

```
In [22]: arr1d_step = np.arange(0, 10, 2)

In [23]: arr1d_step
Out[23]: array([0, 2, 4, 6, 8])
```

接下来，我们从 5 开始序列，到 9 结束：

```
In [24]: arr1d_start_5 = np.arange(5, 10)

In [25]: arr1d_start_5
Out[25]: array([5, 6, 7, 8, 9])
```

虽然 `range()` 总是产生整数序列，但 `arange()` 允许你指定数组中数字的数据类型。这里，我们使用双精度浮点数：

```
In [26]: arr1d_float = np.arange(10, dtype='float64')

In [27]: arr1d_float.dtype
Out[27]: dtype('float64')
```

有趣的是，`arange()` 接受浮点数作为 `step` 参数：

```
In [28]: arr1d_float_step = np.arange(0, 3, 0.3)

In [29]: arr1d_float_step
Out[29]: array([0\. , 0.3, 0.6, 0.9, 1.2, 1.5, 1.8, 2.1, 2.4, 2.7])
```

**注意**

*当 `arange()` 使用浮点参数时，由于有限的浮点精度，通常无法预测获得的元素数量。因此，最好使用 NumPy 的 `linspace()` 函数，它接收期望的元素数量作为参数，而不是步长参数。我们很快就会介绍 `linspace()`。*

使用 `arange()` 和 `reshape()` 函数，你可以用一行代码创建多维数组——并生成大量数据。`arange()` 函数创建 1D 数组，`reshape()` 按照形状参数将这个线性数组分成不同的部分。下面是一个使用 3D 形状元组 `(2, 2, 4)` 的例子：

```
In [30]: arr3d = np.arange(16).reshape(2, 2, 4)
In [31]: print(arr3d)
[[[ 0  1  2  3]
  [ 4  5  6  7]]

 [[ 8  9 10 11]
  [12 13 14 15]]]
```

因为数组需要对称，所以形状元组的乘积必须等于数组的大小。在这种情况下，`(8, 2, 1)` 和 `(4, 2, 2)` 可以工作，但 `(2, 3, 4)` 会引发错误，因为结果数组有 24 个元素，而你指定的是 16（`np.arange(16)`）：

```
In [32]: arr3d = np.arange(16).reshape(2, 3, 4)
Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_19556/3404575613.py", line 1, in <module>
arr3d = np.arange(16).reshape(2, 3, 4)

ValueError: cannot reshape array of size 16 into shape (2,3,4)
```

### 使用 `linspace()` 函数

NumPy 的 `linspace()` 函数在定义的区间内创建等间距数字的 `ndarray`。它基本上是带有 `num`（样本数量）参数而不是 `step` 参数的 `arange()` 函数。`num` 参数决定数组中的元素数量，函数计算中间的数字，使它们之间的间隔相同。

假设你想要一个大小为 6、值在 0 到 20 之间的数组。你只需要向函数传递 `start`、`stop` 和 `num` 值，如下所示，使用关键字参数以提高清晰度：

```
In [33]: np.linspace(start=0, stop=20, num=6)
Out[33]: array([ 0., 4., 8., 12., 16., 20.])
```

这产生了一个包含六个浮点值的 1D 数组，所有值均匀分布。注意，stop 值（20）包含在数组中。

你可以通过将布尔参数 `endpoint` 设置为 `False` 来强制函数不包含端点：

```
In [34]: np.linspace(0, 20, 6, endpoint=False)
Out[34]: 
array([ 0\. , 3.33333333, 6.66666667, 10\. , 13.33333333, 16.66666667])
```

如果你想获取值之间的间隔大小，将布尔参数 `retstep` 设置为 `True`。这将返回步长值：

```
In [35]: arr1d, step = np.linspace(0, 20, 6, retstep=True)

In [36]: step
Out[36]: 4.0
```

默认情况下，`linspace()` 函数返回 `float64` 的 `dtype`。你可以通过传递 `dtype` 参数来覆盖这一点：

```
In [37]: np.linspace(0, 20, 6, dtype='int64')
Out[37]: array([ 0, 4, 8, 12, 16, 20], dtype=int64)
```

然而，在更改数据类型时需要小心，因为由于四舍五入，结果可能不再是线性空间。

与 `arange()` 一样，你可以即时重塑数组。这里，我们使用相同的 `linspace()` 参数生成一个 2D 数组：


 
 ```
In [38]: np.linspace(0, 抄板, 6).reshape(2, 3)
Out[38]: 
array([[ 0.,  4.,  8.],
       [12., 16., 20.]])
```

**注意**

*可以创建间隔不均匀的序列。例如，`np.logspace()`函数在对数尺度上生成均匀分布的数字，从而创建一个对数空间。*

`linspace()`函数让你能够控制数组中元素的数量，而使用`arange()`时这可能难以做到。均匀间隔的数字数组在处理连续变量的数学函数时非常有用。同样，当你需要对某个对象（如波形）进行均匀采样时，线性空间也很有用。要查看`linspace()`的一些实用示例，请访问[`realpython.com/np-linspace-numpy/`](https://realpython.com/np-linspace-numpy/)。

沿着这条思路，`meshgrid()`函数根据两个给定的 1D 数组创建一个矩形网格。生成的索引矩阵在每个单元格中保存 2D 空间中每个点的 x 和 y 坐标。虽然`meshgrid()`在绘制和插值 2D 数组时很有用，但`mgrid()`函数调用`meshgrid()`来生成一个多维的密集"网格"。

## 创建预填充数组

为了方便起见，NumPy 允许你使用预填充的 1、0、随机值或你自己选择的值来创建`ndarray`。你甚至可以创建一个没有预定义值的空数组。这些数组通常用于需要结构来保存计算结果、训练机器学习应用、创建图像掩码、执行线性代数等场景。

要创建零填充数组，只需将形状元组传递给`zero()`函数，如下所示：

```
In [39]: np.zeros((3, 3))
Out[39]: 
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])
```

要创建填充 1 的数组，使用`ones()`函数重复上述过程：

```
In [40]: np.ones((3, 3))
Out[40]: 
array([[1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

`np.eye()`函数创建一个数组，其中所有项都等于零，除了第*k*条对角线，其值等于 1：

```
In [41]: np.eye(N=3, M=3, k=0)
Out[41]: 
array([[1., 0., 0.],
       [0., 1., 0.],
       [0., 0., 1.]])

In [42]: np.eye(N=3, M=3, k=1)
Out[42]: 
array([[0., 1., 0.],
       [0., 0., 1.],
       [0., 0., 0.]])
```

默认情况下，这些函数返回`float64`值，但你可以使用`dtype`参数来覆盖这一点，例如`dtype=int`。

要用自定义值和数据类型填充数组，使用`full()`函数，语法如下：

```
In [43]: np.full((3, 3), fill_value=5, dtype='int64')
Out[43]: 
array([[5, 5, 5],
       [5, 5, 5],
       [5, 5, 5]], dtype=int64)
```

`empty()`函数返回一个新的`ndarray`，具有给定的形状，并填充给定数据类型的未初始化（任意）数据：

```
In [44]: np.empty((2, 3, 2))
Out[44]: 
array([[[2.20687562e-312, 2.05833592e-312],
        [5.73116149e-322, 0.00000000e+000],
        [2.35541533e-312, 2.07955588e-312]],

       [[2.05833592e-312, 2.44029516e-312],
        [2.35541533e-312, 2.334195 improperly formatted, continuing with corrected translation:

       [[2.05833592e-312, 2.44029516e-312],
        [2.35541533e-312, 2.33419537e-312],
        [0.00000000e+000, 0.00000000e+000]]])
```

根据文档，`empty()`不会将数组值设置为零，因此可能比`zeros()`函数稍快。另一方面，它要求用户手动设置数组中的所有值，因此应谨慎使用。

最后，你可以使用 NumPy 生成伪随机数数组。对于 0 到 1 之间的浮点值，只需将形状元组传递给`random()`：

```
In [45]: np.random.random((3,3))
Out[45]: 
array([[0.16666842, 0.54555604, 0.08931106],
       [0.14603673, 0.84008062, 0.67797898],
       [0.17353608, 0.34648653, 0.97878551]])
```

此外，你可以生成随机整数、从"标准正态"分布中采样、就地打乱现有数组的内容等。我们将在本章后面介绍其中一些选项，你可以在[`numpy.org/doc/stable/reference/random/generator.html`](https://numpy.org/doc/stable/reference/random/generator.html)找到官方文档。

## 访问数组属性

作为对象，`ndarray`具有可通过点符号访问的属性。我们已经看过其中一些，更多内容列在表 18-3 中。

**表 18-3：** 重要的`ndarray`属性

| **属性** | **描述** |
| --- | --- |
| `ndim` | 数组的轴数（维度数） |
| `shape` | 一个整数元组，指示数组在每个维度上的大小 |
| `size` | 数组中元素的总数 |
| `itemsize` | 数组中每个元素的大小（以字节为单位） |
| `dtype` | 描述数组中元素数据类型的对象 |
| `strides` | 遍历数组时在每个维度上步进的字节元组 |

例如，要获取`arr1d`对象的形状，输入以下内容：

```
In [46]: arr1d = np.arange(0, 4)

In [47]: arr1d.shape
Out[47]: (4,)
```

作为 1D 数组，只有一个轴，因此只有一个索引。注意索引后的逗号，它告诉 Python 这是一个元组数据类型，而不仅仅是括号中的整数。

数组的大小是它包含的元素总数。这与`shape`返回元素的乘积相同。要获取数组的大小，输入以下内容：

```
In [48]: arr1d.size
Out[48]: 4
```

要获取数组的`dtype`，输入：

```
In [49]: arr1d.dtype
Out[49]: dtype('int32')
```

注意，即使你有 64 位机器，数字的默认`dtype`*可能*是 32 位的，例如`int32`或`float32`。要确保使用 64 位数字，可以在创建数组时指定`dtype`，如下所示（对于`int64`）：

```
In [50]: test = np.array([5, 4, 9], dtype='int64')

In [51]: test.dtype
Out[51]: dtype('int64')
```

要获取数组的步幅，使用点符号访问`strides`属性：

```
In [52]: arr1d.strides
Out[52]: (4,)
```

在数组中使用字符串时，`dtype`需要包含最长字符串的长度。NumPy 通常可以自己解决这个问题，如下所示：

```
In [53]: arr1d_str = np.array(['wheat', 'soybeans', 'corn'])

In [54]: arr1d_str.dtype
Out[54]: dtype('<U8')
```

注意 unicode（U）`dtype`包含数字 8，这是`soybeans`（最长的字符串项）的长度。

要查看数据类型和每个项目占用的位数，在`dtype`上调用`name`属性，如下所示：

```
In [55]: arr1d_str.dtype.name
Out[55]: 'str256'
```

在这种情况下，数组中的每个项目都是一个占用 256 位（8 个字符 x 32 位）的字符串。这与`itemsize`属性不同，后者只显示单个字符的大小*以字节为单位*：

```
In [56]: arr1d_str.itemsize
Out[56]: 32
```

**测试你的知识**

1. 以下哪项*不是*数组的特征？
   a. 实现快速计算且内存占用小
   b. 完全由单一数据类型的元素组成
   c. 最多可容纳四个维度
   d. 提供循环的高效替代方案

2. 二维数组也称为：
   a. 线性数组
   b. 张量
   c. 秩
   d. 矩阵

3. 步幅元组告诉 NumPy：
   a. 数组中不同数据类型的数量
   b. 遍历数组时在每个维度上步进的字节数
   c. 采样数组时的步长
   d. 数组的大小（以字节为单位）

4. 你获得了各种尺寸的数字图像数据集，被要求从每张图像中选取 100 个均匀间隔的像素强度样本。你使用哪个 NumPy 函数来选择样本位置？
   a. `arange()`
   b. `empty()`
   c. `empty_like()`
   d. `full()`
   e. `linspace()`

5. 编写一个表达式来生成一个包含 100 个零的方阵。

## 索引和切片数组


 
 `ndarray` 中的元素可以通过索引和切片来访问。这让你能够提取元素的值，也能通过赋值语句来修改值。数组索引用方括号 `[]`，与 Python 列表相同。

### 一维数组的索引与切片

一维数组采用从零开始的索引，因此第一个索引始终是 `0`。反向索引和切片时，第一个值为 `-1`。图 18-2 描述了数组中五个元素的索引。

![Image](img/18fig02.jpg)

*图 18-2：一维 ndarray 的索引*

如果你熟悉列表索引，那么一维数组的索引也不会有任何问题。让我们来看一些使用正索引和负索引选取元素的例子：

```
In [57]: arr1d = np.array([15, 16, 17, 18, 19, 20])

In [58]: arr1d[0]
Out[58]: 15

In [59]: arr1d[-6]
Out[59]: 15

In [60]: arr1d[-1]
Out[60]: 20
```

要访问数组中每隔一个的元素，可以加入步长值 `2`：

```
In [61]: arr1d[::2]
Out[61]: array([15, 17, 19])
```

要同时访问多个元素，可以使用逗号分隔的索引数组，如下所示：

```
In [62]: arr1d[[0, 2, 4]]
Out[62]: array([15, 17, 19])
```

选定这些元素后，你可以为它们赋新值，从而修改底层数组中的值，像这样：

```
In [63]: arr1d[[0, 2, 4]] = 0

In [64]: arr1d
Out[64]: array([ 0, 16, 0, 18, 0, 20])
```

你也可以用数组切片为一组数组元素赋新值。在下面的例子中，我们使用切片将前三个元素的值改为 `100`：

```
In [65]: arr1d[:3] = 100

In [66]: arr1d
Out[66]: array([100, 100, 100, 18, 0, 20])
```

在前面的例子中，值 `100` 被传播到整个切片。这个过程称为*广播*。由于数组切片是源数组的视图而非副本，对视图的任何修改都会影响原始数组。这在处理非常大的数组时非常有利，因为它避免了 NumPy 临时创建占用大量内存的副本。

请注意，即使将数组切片赋值给变量，这种赋值行为依然存在：

```
In [67]: arr1d = np.array([0, 1, 2, 3, 4])

In [68]: a_slice = arr1d[3:]

In [69]: a_slice
Out[69]: array([3, 4])

In [70]: a_slice[0] = 666

In [71]: arr1d
Out[71]: array([ 0, 1, 2, 666, 4])

In [72]: a_slice[:] = 42

In [73]: arr1d
Out[73]: array([ 0, 1, 2, 42, 42])
```

由于切片本身也是一个数组，它拥有自己独立于源数组的索引集。因此，`ounce[:]` 对应于 `arr2d[3:]`。

若要创建实际副本而非视图，可以调用 `copy()` 方法，如下所示：

```
In [74]: a_slice = arr1d[1:3].copy()

In [75]: a_slice[:] = 55

In [76]: a_slice
Out[76]: array([55, 55])

In [77]: arr1d
Out[77]: array([ 0, 1, 2, 42, 42])
```

现在，`a_slice` 数组与 `arr1d` 相互独立，修改其元素不会影响源数组。

或者，你也可以先对切片调用 `array` 函数，再修改结果：

```
In [78]: a_slice = np.array(arr1d[:])

In [79]: a_slice[:] = 55

In [80]: arr1d
Out[80]: array([0, 1, 2, 42, 42])
```

修改 `a_slice` 数组对 `arr1d` 没有影响，因为这两个数组代表的是不同的对象。

### 二维数组的索引与切片

二维数组使用一对值进行索引。这些值对类似于笛卡尔坐标，但行索引（轴 0 的值）在前，列索引（轴 1 的值）在后，如图 18-3 所示。同样使用方括号。

![Image](img/18fig03.jpg)

*图 18-3：二维 ndarray 的索引*

让我们创建图 18-3 中的二维数组来进一步研究：

```
In [81]: arr2d = np.arange(1, 10).reshape(3, 3)

In [82]: arr2d
Out[82]: 
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])
```

在二维数组中，索引对中的每个值引用的是一个一维数组（整行或整列），而非单个元素。例如，指定整数索引 `1` 会输出构成二维数组第二行的一维数组：

```
In [83]: arr2d[1]
Out[83]: array([4, 5, 6])
```

对二维数组的切片也沿一维数组进行。这里我们对行进行切片，取最后两行：

```
In [84]: arr2d[1:3]
Out[84]: 
array([[4, 5, 6],
       [7, 8, 9]])
```

这产生了一个形状为 `(2, 3)` 的二维数组。

要获取二维数组中的整列，可以使用以下语法：

```
In [85]: arr2d[:, 1]
Out[85]: array([2, 5, 8])
```

冒号（`:`）告诉 NumPy 取所有行；然后 `1` 只选择第 `1` 列，最终得到的是 `arr2d` 中间列的一维数组。

你也可以用以下语法提取列，但此时输出的不是包含该列值的一维数组，而是形状为 `(3, 1)` 的二维数组：

```
In [86]: arr2d[:, 1:2]
Out[86]: 
array([[2],
       [5],
       [8]])

In [87]: arr2d[:, 1:2].shape
Out[87]: (3, 1)
```

根据经验，如果使用整数索引和切片的混合方式对二维数组进行切片，你会得到一维数组。如果沿两个轴都进行切片，则会得到另一个二维数组。有关参考，请参见图 18-4，该图展示了使用各种表达式对二维数组进行采样的结果。

与一维数组一样，二维切片也是数组的视图，可用于修改源数组中的值。在这个例子中，我们选取图 18-3 中数组的中间列，并将其所有元素改为 `42`。

```
In [88]: a2_slice = arr2d[:, 1]

In [89]: a2_slice
Out[89]: array([2, 5, 8])

In [90]: a2_slice[:] = 42

In [91]: arr2d
Out[91]: 
array([[ 1, 42, 3],
       [ 4, 42, 6],
       [ 7, 42, 9]])
```

![Image](img/18fig04.jpg)

*图 18-4：二维 ndarray 的切片示例*

要从二维数组中选取单个元素，请指定一对整数作为该元素的索引。例如，要获取第二行与第二列交叉处的元素，请输入以下内容：

```
In [92]: arr2d[1, 1]
Out[92]: 42
```

请注意，这种语法是一种更简洁的版本，替代了那种每个索引都用括号括起来的传统嵌套列表语法：

```
In [93]: arr2d[1][1]
Out[93]: 42
```

### 高维数组的索引与切片

对超过两维的数组进行索引和切片的关键，是将它们视为*一系列堆叠起来的低维数组*。我们将这些堆叠的数组称为*平面*。与二维数组一样，三维数组的索引顺序由其形状元组决定。

让我们先看一个形状为 `(2, 3, 4)` 的三维数组。你可以将形状元组中的第一个值视为该三维数组中包含的二维数组的数量。接下来的两个数则作为这些二维数组的形状元组，分别代表其行数和列数。下面是一个例子：

```
In [94]: arr3d = np.arange(24).reshape(2, 3, 4)

In [94]: arr3d
Out[94]: 
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7],
        [ 8,  9, 10, 11]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

观察输出时，你应该能看到两个独立的、形状为 `(3, 4)` 的二维数组上下堆叠在一起。它们在输出中通过空格以及第二个二维数组外的一组新方括号来区分。

由于该数组包含两个矩阵，形状元组中的三维分量是 `2`。这个数排在第一位，因此你可以将形状元组理解为记录了平面的数量、行数和列数。

为了解其工作原理，让我们用索引来检索数组中的值 `20`。我们可以使用数组的形状元组（平面、行、列）来指导我们：

```
In [95]: arr3d[1, 2, 0]
Out[95]: 20
```


 
首先，我们必须选择第二个二维数组，其索引为`1`，因为 Python 从`0`开始计数。接下来，我们使用`2`选择第三行。最后，我们使用`0`选择第一列。关键是按照形状元组的顺序依次进行。数组的维度会告诉你需要多少个索引（三维数组需要三个，四维数组需要四个，以此类推）。

切片也遵循形状元组的顺序。例如，要获取`arr3d`数组中下方二维数组的视图，你需要为平面输入`1`，然后使用冒号简写符号选择其所有行和列：

```
In [96]: arr3d[1, :, :]
Out[96]: 
array([[12, 13, 14, 15],
       [16, 17, 18, 19],
       [20, 21, 22, 23]])
```

作为参考，图 18-5 展示了一些通过三维数组进行切片的示例，以及结果形状。

![Image](img/18fig05.jpg)

*图 18-5：通过三维 ndarray 进行切片的一些示例*

一如既往，修改切片中元素的值将会改变源数组，除非该切片是一个副本：

```
In [97]: arr3d[0, :, :] = 0

In [98]: arr3d
Out[98]: 
array([[[ 0,  0,  0,  0],
        [ 0,  0,  0,  0],
        [ 0,  0,  0,  0]],

       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

在继续之前，让我们练习一下对超过三维的数组进行索引和切片。例如，看看下面的四维数组：

```
In [99]: arr4d = np.arange(24).reshape(2, 2, 2, 3)

In [100]: arr4d
Out[100]: 
array([[[[ 0,  1,  2],
         [ 3,  4,  5]],

        [[ 6,  7,  8],
         [ 9, 10, 11]]],

       [[[12, 13, 14],
         [15, 16, 17]],

        [[18, 19, 20],
         [21, 22, 23]]]])
```

注意数组以四个方括号开头，并使用两个空行来分隔两个堆叠的三维数组。由于我们处理的是四维数组，要选择`20`这个元素，你需要输入四个索引：

```
In [101]: arr4d[1, 1, 0, 2]
Out[101]: 20
```

在这里，从左到右，你将四维数组索引到三维数组；三维数组索引到二维数组；二维数组索引到一维数组；一维数组索引到单个元素。这在图 18-6 中可能更明显，该图演示了依次逐步进行的过程。

![Image](img/18fig06.jpg)

*图 18-6：将四维数组索引到 [1, 1, 0, 2] 处的单个元素*

这种排序方式对任何数量的维度都成立。

最后，对于四维数组，如果第四维代表时间，将数组水平排列而非垂直排列会更有帮助（图 18-7）。

![Image](img/18fig07.jpg)

*图 18-7：每个四维切片可以代表在不同时间采样的相同三维数组。*

在这种情况下，每个单独的四维切片将代表在不同时间点测量的相同数据集（三维数组）。因此，要查看第一组测量值，你可以输入`arr4d[0, :, :]`，而对于最后一组测量值，你可以输入`arr4d[-1, :, :]`。

## 布尔索引

除了使用数字索引和切片外，你还可以使用条件和布尔运算符来选择数组中的元素。这使你可以在不事先了解元素在数组中位置的情况下提取元素。例如，你可能在垃圾填埋场周围有数百个监测井，你想找到所有检测到污染物甲苯超过一定阈值的井。通过布尔索引，你不仅可以识别这些井，还可以基于输出创建一个新数组。

为了说明，以下条件在数组中搜索任何大于或等于四的整数元素：

```
In [102]: arr1d = np.array([1, 2, 3, 4, 5])

In [103]: print(arr1d >= 4)
[False False False True True]
```

如你所见，Python 将返回一个布尔值数组，在条件满足的位置包含`True`值。请注意，此语法适用于任何维度的 ndarray。

NumPy 也可以在后台使用布尔值，允许你基于条件对数组进行切片：

```
In [104]: a_slice = arr1d[arr1d >= 4]

In [105]: a_slice
Out[105]: array([4, 5])
```

比较两个数组也会产生布尔数组。在这个例子中，我们将`arr_2`中所有大于`arr_1`的值标记为`True`：

```
In [106]: arr_1 = np.random.randn(3, 4)

In [107]: arr_2 = np.random.randn(3, 4)

In [108]: arr_2 > arr_1
Out[108]: 
array([[ True,  True, False,  True],
       [ True, False,  True, False],
       [False,  True,  True, True]])
```

布尔索引的一个常见用途是将灰度图像分割为前景和背景片段，这一过程称为阈值分割。这基于一个截止值生成二值图像。以下是一个示例，我们创建一个二维图像数组，然后对大于`4`的值进行阈值处理：

```
In [109]: img = np.array([
          [12, 13, 14,  4, 16,  1, 11, 10,  9],
          [11, 14, 12,  3, 15,  1, 10, 12, 11],
          [10, 12, 12,  1, 14,  3, 10, 12, 12],
          [ 9, 11, 16,  0,  4,  2,  3, 12, 10],
          [12, 11, 16, 14, 10,  2, 16, 12, 13],
          [10, 15, 16, 14, 14,  4, 16, 15, 12],
          [13, 17, 14, 10, 14,  1, 14, 15, 10]])

In [110]: img_thresh = (img > 4).astype(int)
```

请记住，`True`的值为`1`，`False`的值为`0`。这使我们能够通过附加`astype()`函数并传入整数数据类型，将布尔数组转换为数值数组。

阈值处理后，新数组中的`0`值应该形成数字`4`：

```
In [111]: print(img_thresh)
[[1 1 1 0 1 0 1 1 1]
 [1 1 1 0 1 0 1 1 1]
 [1 1 1 0 1 0 1 1 1]
 [1 1 1 0 0 0 0 1 1]
 [1 1 1 1 1 0 1 1 1]
 [1 1 1 1 1 0 1 1 1]
 [1 1 1 1 1 0 1 1 1]]
```

要基于布尔数组赋值，你需要根据条件对源数组进行索引，然后赋值。这里，我们将所有值小于`5`的元素赋值为`0`：

```
In [112]: img[img < 5] = 0

In [113]: img
Out[113]: 
array([[12, 13, 14,  0, 16,  0, 11, 10,  9],
       [11, 14, 12,  0, 15,  0, 10, 12, 11],
       [10, 12, 12,  0, 14,  0, 10, 12, 12],
       [ 9, 11, 16,  0,  0,  0,  0, 12, 10],
       [12, 11, 16, 14, 10,  0, 16, 12, 13],
       [10, 15, 16, 14, 14,  0, 16, 15, 12],
       [13, 17, 14, 10, 14,  0, 14, 15, 10]])
```

同样，你可以使用索引在布尔数组中更改整行、整列和整个平面。例如，`img[0] = 0`将`img`数组第一行中的所有元素更改为`0`。

在数组中使用布尔值有一些特殊之处。使用布尔索引从数组中提取元素默认会创建数据的副本，这意味着无需使用`copy()`函数。布尔数组的另一个特点是，在编写比较语句时，你必须将`and`和`or`关键字分别替换为`&`和`|`字符。

## 测试你的知识

**6.** 创建一个大小为 30、形状为`(5, 6)`的二维 ndarray。然后，对数组进行切片以采样灰色高亮显示的值：

![Image](img/f0517.jpg)

**7.** 重新采样第 6 题中的数组，以检索灰色高亮显示的元素：

![Image](img/f0517-1.jpg)

**8.** 对 ndarray 进行切片会产生：

a. 一个新的数组对象

b. 源数组的副本

c. 源数组的视图

d. 一个 Python 列表对象

**9.** 使用标量索引和另一个切片的组合对二维数组进行切片会产生：

a. 二维数组

b. 一维数组

d. 单个元素（0 维数组）

e. 以上都不是

**10.** 这个数组的秩是多少？

```
array([[[[ 0,  1,  2,  3],
         [ 4,  5,  6,  7]],

        [[ 8,  9, 10, 11],
         [12, 13, 14, 15]]],

       [[[16, 17, 18, 19],
         [20, 21, 22, 23]],

        [[24, 25, 26, 27],
         [28, 29, 30, 31]]]])
```

## 操作数组


 
NumPy 提供了处理现有数组的工具。常见的操作包括重塑数组、交换轴以及合并和拆分数组。这些操作在旋转、放大和转换图像以及拟合机器学习模型等任务中非常有用。

### 重塑与转置

NumPy 提供了改变数组形状、转置数组（行列互换）以及交换轴的函数。你已经接触过其中一个函数，即 `reshape()` 函数。

关于 `reshape()` 需要注意的一点是，与所有 NumPy 赋值操作一样，它创建的是数组的*视图*而非*副本*。在下面的示例中，对 `arr1d` 数组进行重塑只会产生临时性的改变：

```
In [114]: arr1d = np.array([1, 2, 3, 4])

In [115]: arr1d.reshape(2, 2)
Out[115]: 
array([[1, 2],
       [3, 4]])

In [116]: arr1d
Out[116]: array([1, 2, 3, 4])
```

这种行为在你希望临时改变数组形状以用于计算、而不复制任何数据时非常有用。

同样，将数组赋值给新变量只是创建了对源数组的另一个引用。在下面的示例中，尽管将重塑后的 `arr1d` 数组赋值给了名为 `arr2d` 的新变量，但修改 `arr2d` 中的值也会同时改变 `arr1d` 中对应的值：

```
In [117]: arr2d = arr1d.reshape(2, 2)

In [118]: arr2d
Out[118]: 
array([[1, 2],
       [3, 4]]) 

In [119]: arr2d[0] = 42

In [120]: arr2d
Out[120]: 
array([[42, 42],
       [ 3,  4]])

In [121]: arr1d
Out[121]: array([42, 42, 3, 4])
```

显然，这种行为很容易让你出错。如前所述，如果你想从现有数组创建一个独立的 `ndarray` 对象，请使用 `copy()` 函数。

要就地修改数组而非仅创建视图，请使用 `shape()` 函数并传入一个形状元组：

```
In [122]: arr1d.shape = (2, 2)

In [123]: arr1d
Out[123]: 
array([[42, 42],
        [3, 4]])
```

将此代码与 In [114] – Out [116] 进行比较。在这里，源数组被永久改变了。

#### 展平数组

有时你会希望将一维数组作为某些过程的输入，即使你的数据维度更高。例如，标准绘图程序通常期望简单的数据结构，如列表或单一扁平数组。同样，图像数据通常在输入神经网络输入层之前被转换为一维数组。

从高维数组转换为一维数组的过程称为*展平*。`ravel()` 函数可以让你在创建数组*视图*的同时完成这一操作。下面是一个示例：

```
In [124]: arr2d = np.arange(8).reshape(2, 4)

In [125]: arr2d
Out[125]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [126]: arr1d = arr2d.ravel()

In [127]: arr1d
Out[127]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

要在展平时创建数组的副本，可以使用 `ndarray` 对象的 `flatten()` 方法。由于这会生成副本而非视图，因此比 `ravel()` 稍慢一些。语法如下：

```
In [128]: arr2d.flatten()
Out[128]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

你也可以通过使用 `shape()` 函数并传入数组元素个数来就地展平原始数组：

```
In [129]: arr2d.shape = (8)

In [130]: arr2d
Out[130]: array([0, 1, 2, 3, 4, 5, 6, 7])
```

记住，你可以通过点符号调用数组的 `size` 属性来获取数组的大小。

#### 交换数组的行列

在分析数据时，从多个角度查看数据是很有益的。图 18-8 展示了三个德克萨斯城市按月份统计的平均气温数据。如何呈现数据，无论是*按月份*还是*按地点*，都可能对你试图回答的问题以及在报告中打印信息的空间大小有所帮助。

![Image](img/18fig08.jpg)

*图 18-8：三个德克萨斯城市的月平均气温（°F），分别按月份和城市展示*

正如 Microsoft Excel 可以轻松反转行列一样，NumPy 为此提供了便捷的 `transpose()` 函数：

```
In [131]: arr2d = np.arange(8).reshape(2, 4)

In [132]: arr2d
Out[132]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [133]: arr2d.transpose()
Out[133]: 
array([[0, 4],
       [1, 5],
       [2, 6],
       [3, 7]])
```

这仍然是原始数组的视图。要创建新数组，可以添加 `copy()` 函数，如下所示：

```
In [134]: arr2d_transposed = arr2d.transpose().copy()
```

对于更高维度的数组，你可以向 `transpose()` 传入所需顺序的轴编号元组。让我们转置一个三维数组，使轴重新排序为第三轴在前、第一轴居中、第二轴保持不变：

```
In [135]: arr3d = np.arange(12).reshape(2, 2, 3)

In [136]: arr3d
Out[136]: 
array([[[0,  1,  2],
        [3,  4,  5]],

       [[6,  7,  8],
        [9, 10, 11]]])

In [137]: arr3d.transpose((2, 1, 0))
Out[137]: 
array([[[0,  6],
        [3,  9]],

       [[1,  7],
        [4, 10]],

       [[2,  8],
        [5, 11]]])
```

另一种交换轴的方法是 `swapaxes()`。它接受一对轴并重新排列数组，返回数组的视图。下面是一个示例：

```
In [138]: arr3d
Out[138]: 
array([[[0,  1,  2],
        [3,  4,  5]],

       [[6,  7,  8],
        [9, 10, 11]]])

In [139]: arr3d.swapaxes(0, 1)
Out[139]: 
array([[[0,  1,  2],
        [6,  7,  8]],

       [[3,  4,  5],
        [9, 10, 11]]])
```

### 连接数组

NumPy 提供了多个函数，让你可以将多个现有数组合并或*堆叠*成新数组。首先创建两个二维数组，第一个由零组成，第二个由一组成：

```
In [140]: zeros = np.zeros((3, 3))

In [141]: ones = np.ones((3, 3))
```

现在使用 `vstack()` 函数垂直堆叠这两个数组。这将把第二个数组作为新行添加到第一个数组的 axis 0 方向：

```
In [142]: np.vstack((zeros, ones))
Out[142]: 
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.],
       [1., 1., 1.],
       [1., 1., 1.],
       [1., 1., 1.]])
```

`hstack()` 函数将第二个数组作为新列添加到第一个数组上：

```
In [143]: np.hstack((zeros, ones))
Out[143]: 
array([[0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.],
       [0., 0., 0., 1., 1., 1.]])
```

`row_stack()` 和 `column_stack()` 函数将一维数组堆叠成新的二维数组。例如：

```
In [144]: x = np.array([1, 2, 3])

In [145]: y = np.array([4, 5, 6])

In [146]: z = np.array([7, 8, 9])

In [147]: np.row_stack((x, y, z))
Out[147]: 
array([[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]])

In [148]: np.column_stack((x, y, z))
Out[148]: 
array([[1, 4, 7],
       [2, 5, 8],
       [3, 6, 9]])
```

你还可以使用深度堆叠函数 `dstack((x, y, z))` 沿 axis 2 进行列堆叠。此函数类似于 `hstack()`，不同之处在于它首先将一维数组转换为二维列向量。

### 拆分数组

NumPy 还允许你分割或*拆分*数组。与连接类似，你可以垂直和水平地进行拆分。

下面是一个使用 `vsplit()` 函数的示例。首先，创建一个数组：

```
In [149]: source = np.arange(24).reshape((4, 6))

In [150]: source
Out[150]: 
array([[ 0,  1,  2,  3,  4,  5],
       [ 6,  7,  8,  9, 10, 11],
       [12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要沿垂直方向（`axis=0`）将源数组对半拆分，请向 `vsplit()` 函数传入数组和 2 作为参数：

```
In [151]: split1, split2 = np.vsplit(source, 2)

In [152]: split1
Out[152]: 
array([[ 0, 1, 2, 3,  4,  5],
       [ 6, 7, 8, 9, 10, 11]])

In [153]: split2
Out[153]: 
array([[12, 13, 14, 15, 16, 17],
       [18, 19, 20, 21, 22, 23]])
```

要沿水平方向（`axis=1`）将源数组对半拆分，请向 `hsplit()` 传入数组和 2 作为参数：


 
 ```
In [154]: split1, split2 = np.hsplit(source, 2)

In [155]: split1
Out[155]: 
array([[ 0,  1,  2],
       [ 6,  7,  8],
       [12, 13, 14],
       [18, 19, 20]])

In [156]: split2
Out[156]: 
array([[ 3,  4,  5],
       [ 9, 10, 11],
       [15, 16, 17],
       [21, 22, 23]])
```

在前面的示例中，数组分割必须产生等分的结果。使用`split()`函数，你可以沿某个轴将数组分割成多个数组。你需要向该函数传入原始数组、要分割部分的索引，以及可选的轴编号（默认为轴 0）。例如，要将源数组分割成包含两列、三列和一列的三个数组，你可以输入以下内容：

```
In [157]: a, b, c = np.split(source, [2, 5], axis=1)

In [158]: a
Out[158]: 
array([[ 0,  1],
       [ 6,  7],
       [12, 13],
       [18, 19]])

In [159]: b
Out[159]: 
array([[ 2,  3,  4],
       [ 8,  9, 10],
       [14, 15, 16],
       [20, 21, 22]])

In [160]: c
Out[160]: 
array([[ 5],
       [11],
       [17],
       [23]])
```

索引`[2, 5]`告诉 NumPy 沿轴 1 的何处分割数组。要沿行重复此操作，只需将轴参数改为 0。

## 使用数组进行数学运算

既然你已经知道如何创建和操作数组，现在是时候将它们应用于其主要用途了：数学运算。NumPy 使用两种内部实现来高效地对数组执行数学运算：`向量化`和`广播`。向量化支持等大小数组之间的运算，而广播则将这种行为扩展到不同形状的数组。

### 向量化

`向量化`是 ndarray 最强大的功能之一，它让你能够对数据执行批量操作，而无需显式的 for 循环。这意味着你可以一次性对整个数组应用运算，而无需从中逐个选择元素。

对于等大小的数组，算术运算是按元素进行的，如图 18-9 所示。

![Image](img/18fig09.jpg)

*图 18-9：涉及等大小数组的数学运算在对应元素上执行*

由于循环在幕后通过 C 语言实现的代码进行，向量化带来了更快的处理速度。让我们来看一个例子，比较 Python 中的循环与 NumPy 中的向量化。

首先创建两个数据集，每个包含 100,000 个在 0 到 500 之间随机选择的整数：

```
In [161]: data_a = np.random.randint(500, size=100_000)

In [162]: data_b = np.random.randint(500, size=100_000)
```

现在，创建一个空列表，然后遍历两个数据集，如果`data_a`中的每个元素也出现在`data_b`中，则将其追加到列表中：

```
In [163]: shared_list = []

In [164]: for item in data_a:
     ...:     if item in data_b:
     ...:         shared_list.append(item)
```

注意，这也可以使用列表推导式写成`shared_list = [item for item in data_a if item in data_b]`。

根据你的硬件，你需要等待大约五秒或更长时间才能完成这个循环。

以下是列表中的前三个值（你的可能不同，因为这些都是随机生成的）：

```
In [165]: shared_list[:3]
Out[165]: [326, 159, ``
```

让我们使用 NumPy 的`isin()`函数重复这个练习。这个优化函数将目标数组中的每个元素与另一个数组进行比较，并返回一个布尔值。我们可以将其与索引结合，返回值为`True`的元素：

```
In [166]: data_a[np.isin(data_a, data_b)]
Out[166]: array([326, 159, 155, ..., 136, 416, 307])
```

与之前的标准 Python 循环相比，这个计算几乎是瞬间完成的。

向量化还允许更简洁、更易读的代码，可以类似于数学表达式。例如，要将两个数组相乘，你可以不用编写嵌套循环，直接写成`arr1 * arr2`，如下所示：

```
In [167]: arr1 = np.array([[1, 1, 1], [2, 2, 2]])

In [168]: arr1
Out[168]: 
array([[1, 1, 1],
       [2, 2, 2]])

In [169]: arr2 = np.array([[3, 3, 3], [4, 4, 4]])

In [170]: arr2
Out[170]: 
array([[3, 3, 3],
       [4, 4, 4]])

In [171]: arr1 * arr2
Out[171]: 
array([[3, 3, 3],
       [8, 8, 8]])
```

这种行为适用于所有基本算术运算，如加法、减法、乘法和除法。

### 广播

`广播`技术允许对不同形状的数组执行运算。要理解它的工作原理，请考虑图 18-10，其中一个包含四个元素的一维数组与一个包含单个元素的一维数组相乘。

![Image](img/18fig10.jpg)

*图 18-10：一维 ndarray 与标量相乘时的广播示例*

如你所见，较小的数组 stretch 到较大的数组上，直到它们具有兼容的形状。形状为`(1,)`的数组变成形状为`(4,)`的数组，其单个值被重复，以便可以执行逐元素乘法。同样的行为也适用于标量与数组之间的运算。

要使广播生效，两个数组的维度必须兼容。当两个维度相等或其中一个为 1 时，它们就是兼容的。NumPy 通过比较数组形状元组来确定这种兼容性，从尾部（最右侧）维度开始，向左移动。例如，要检查不同的 24 元素三维数组是否可广播，NumPy 会比较它们的形状元组，如图 18-11 所示。

![Image](img/18fig11.jpg)

*图 18-11：检查三维数组维度的兼容性（灰色阴影值）*

从尾部维度 ➊ 开始，NumPy 确定两组数组都是兼容的，因为至少有一个等于 1。这在下一次比较 ➋ 中也成立，但底部的一对在最后一次比较 ➌ 中失败了，因为 6 和 3 不相等。因此，我们无法在这两个数组之间执行任何数学运算。

相比之下，在图 18-12 中，一个二维数组和一个一维数组是兼容的，因此一维数组可以广播下来填充缺失的行。

![Image](img/18fig12.jpg)

*图 18-12：二维数组与一维数组相加时的广播示例*

这允许逐元素加法。广播可以根据需要沿行、列或平面进行。有关广播的更多信息，包括实际示例，请访问 [`numpy.org/doc/stable/user/basics.broadcasting.html`](https://numpy.org/doc/stable/user/basics.broadcasting.html)。

### 矩阵点积

在 NumPy 中，数组之间的基本乘法是按元素执行的。换句话说，一个数组中的每个元素乘以第二个数组中的对应元素。这包括二维数组（也称为矩阵）的乘法。

然而，你可能还记得数学课上的内容，正确的矩阵乘法涉及对行和列执行运算，而不是元素。这就是`矩阵点积`，其中第一个矩阵中的水平行乘以第二个矩阵中的垂直列。然后将结果相加，如图 18-13 中灰色阴影值所示。这个过程不仅不是按元素的，而且是非交换的，因为`arr1 * arr2`不等于`arr2 * arr1`。

![Image](img/18fig13.jpg)

*图 18-13：矩阵点积*

对于以这种方式相乘两个矩阵，NumPy 提供了`dot()`函数。以下是使用图 18-13 中矩阵的示例：

```
In [172]: arr1 = np.array([[0, 1], [2, 3]])

In [173]: arr2 = np.array([[4, 5], [6, 7]])

In [174]: np.dot(arr1, arr2)
Out[174]: 
array([[ 6,  7],
       [26, 31]])
```

你也可以使用替代语法`arr1.dot(arr2)`来计算点积。


 
除了点积之外，NumPy 还提供了其他用于执行线性代数的函数。要查看完整列表，请访问 [`numpy.org/doc/stable/reference/routines.linalg.html`](https://numpy.org/doc/stable/reference/routines.linalg.html)。

### 数组的递增和递减

你可以使用增强运算符（如 `+=`）来更改数组中的值，而无需创建新数组。以下是使用一维数组的一些示例：

```
In [175]: arr1d = np.array([0, 1, 2, 3])

In [176]: arr1d += 10

In [177]: arr1d
Out[177]: array([10, 11, 12, 13])

In [178]: arr1d -= 10

In [179]: arr1d
Out[179]: array([0, 1, 2, 3])

In [180]: arr1d *= 2

In [181]: arr1d
Out[181]: array([0, 2, 4, 6])
```

在这些情况下，标量值会应用于数组中的每个元素。

### 使用 NumPy 函数

与 Python 的标准 math 模块类似，NumPy 自带了一组数学函数。这些函数包括通用函数和聚合函数。*通用*函数，也称为 *ufunc*，以逐元素的方式操作，并生成一个与输入大小相同的新数组。*聚合*函数作用于整个数组并产生单个值，例如数组中所有元素的和。

#### 通用函数

执行简单逐元素转换的通用函数，例如取对数或对元素进行平方，被称为*一元* ufunc。要使用它们，请调用该函数并传入一个 `ndarray`，如下所示：

```
In [182]: arr1d = np.array([10, 20, 30, 40])

In [183]: np.log10(arr1d)
Out[183]: array([1\. , 1.30103 , 1.47712125, 1.60205999])

In [184]: np.square(arr1d)
Out[184]: array([ 100, 400, 900, 1600], dtype=int32)
```

一些更有用的一元 ufunc 列在表 18-4 中。你可以在 [`numpy.org/doc/stable/reference/ufuncs.html#ufuncs/`](https://numpy.org/doc/stable/reference/ufuncs.html#ufuncs/) 找到完整列表。

**表 18-4：** 有用的 NumPy 一元通用函数

| **函数** | **描述** |
| --- | --- |
| `abs` | 计算每个元素的绝对值 |
| `fabs` | 计算每个元素的绝对值并返回浮点数 |
| `all` | 测试沿某个轴的所有数组元素是否都为 True |
| `any` | 测试沿某个轴是否有任何数组元素为 True |
| `ceil` | 计算大于或等于每个元素的最小整数 |
| `floor` | 计算小于或等于每个元素的最大整数 |
| `clip` | 将数组中的值限制在指定的最小、最大范围内 |
| `round` | 将数组中的值四舍五入到指定的小数位数 |
| `exp` | 计算每个元素的指数 (ex) |
| `log`, `log10`, `log2` | 计算每个元素的自然对数、以 10 为底的对数或以 2 为底的对数 |
| `rint` | 将元素四舍五入到最近的整数，保留 dtype |
| `sign` | 计算每个元素的符号（正数=1，零=0，负数=-1） |
| `sqrt` | 计算每个元素的平方根 |
| `square` | 计算每个元素的平方 |
| `modf` | 返回数组的小数部分和整数部分作为新数组 |
| `isnan` | 返回指示 NaN（非数字）值的布尔数组 |
| `degrees` | 将表示弧度的元素转换为度 |
| `radians` | 将表示度的元素转换为弧度 |
| `cos`, `sin`, `tan` | 计算每个元素的余弦、正弦或正切 |
| `cosh`, `sinh`, `tanh` | 计算每个元素的双曲余弦、双曲正弦或双曲正切 |
| `arccos`, `arcsin`, `arctan` | 计算每个元素的反三角函数 |
| `arccosh`, `arcsinh`, `arctanh` | 计算每个元素的反双曲三角函数 |
| `sort` | `arr.sort()` 原地排序；`np.sort()` 返回排序后的副本 |

接受两个数组作为输入并返回单个数组的通用函数称为*二元* ufunc。以下二元函数查找两个数组中的最大值和最小值，并将它们返回到新数组中：

```
In [185]: a = np.array([1, 2, 500])

In [186]: b = np.array([0, 2, -1])

In [187]: np.maximum(a, b)
Out[187]: array([ 1, 2, 500])

In [188]: np.minimum(a, b)
Out[188]: array([ 0, 2, -1])
```

其他一些二元函数列在表 18-5 中。

**表 18-5：** 有用的 NumPy 二元通用函数

| **函数** | **描述** |
| --- | --- |
| `add` | 逐元素相加数组 |
| `subtract` | 逐元素从第一个参数数组中减去第二个参数数组 |
| `multiply` | 逐元素相乘数组 |
| `divide` | 逐元素相除数组 |
| `floor_divide` | 逐元素相除并截断余数 |
| `power` | 将第一个数组中的元素提升到第二个数组中的幂次 |
| `maximum`, `fmax` | 逐元素返回最大值，fmax 忽略 NaN 值 |
| `minimum`, `fmin` | 逐元素返回最小值，fmax 忽略 NaN 值 |
| `mod` | 逐元素返回模数 |
| `copysign` | 将第二个数组中值的符号复制到第一个数组中的值 |
| `greater` | 返回逐元素*大于*比较的布尔数组 |
| `greater_equal` | 返回逐元素*大于或等于*比较的布尔数组 |
| `less` | 返回逐元素*小于*比较的布尔数组 |
| `less_equal` | 返回逐元素*小于或等于*比较的布尔数组 |
| `equal` | 返回逐元素*等于*比较的布尔数组 |
| `not_equal` | 返回逐元素不等于比较的布尔数组 |

有关通用函数的更多信息，请访问：[`numpy.org/doc/stable/user/basics.ufuncs.html`](https://numpy.org/doc/stable/user/basics.ufuncs.html)。

#### 统计方法

NumPy 还提供了计算整个数组或沿某个轴的数据统计信息的方法。将数组中的元素减少为单个值可以称为*聚合*或*归约*。

让我们使用随机生成的整数二维数组来尝试其中一些：

```
In [189]: arr = np.random.randint(100, size=(3, 5))

In [190]: arr
Out[190]: 
array([[85, 77,  0, 10, 24],
       [16, 39, 94, 11, 21],
       [71, 54,  8, 73, 98]])
```

要计算此数组中所有元素的平均值，请使用点符号在数组上调用 `mean()`：

```
In [191]: arr.mean()
Out[191]: 45.4
```

你也可以将数组传递给 `mean()` 函数，如下所示：

```
In [192]: np.mean(arr)
Out[192]: 45.4
```

可选的 `axis` 参数允许你指定要计算统计信息的轴。例如，指定 `axis=1` 表示计算是*跨列*进行的，产生一个一维数组，其元素数量与数组中的行数相同：

```
In [193]: arr.mean(axis=1)
Out[193]: array([39.2, 36.2, 60.8])
```

指定 `axis=0` 告诉函数*沿行*计算。在以下示例中，这会产生一个包含五个元素的一维数组，等于列数：

```
In [194]: arr.sum(axis=0)
Out[194]: array([172, 170, 102, 94, 143])
```

这些函数也可以不带 `axis` 关键字调用：

```
In [195]: arr.mean(1)
Out[195]: array([39.2, 36.2, 60.8])
```

表 18-6 列出了一些用于数组的有用统计方法。你可以使用整个数组或指定一个轴。

**表 18-6：** 有用的 NumPy 统计方法

| **函数** | **描述** |
| --- | --- |
| `argmin` | 具有最小值的元素的索引 |
| `argmax` | 具有最大值的元素的索引 |
| `count_nonzero` | 计算数组中非零值的数量 |
| `cumprod` | 从索引 1 开始的元素的累积乘积 |
| `cumsum` | 从索引 0 开始的元素的累积和 |
| `mean` | 元素的算术平均值 |
| `min` | 元素的最小值 |
| `max` | 元素的最大值 |
| `std` | 元素的标准差 |
rette| `sum` | 元素的和 |
| `var` | 元素的方差 |

请注意，NumPy 还提供了 `apply_along_axis()` 聚合函数，允许你将统计函数、轴和数组作为参数传入。以下是使用前面数组的示例：


 
 ```
In [196]: np.apply_along_axis(np.mean, axis=1, arr=arr)
Out[196]: array([37.4, 31\. , 74.4])
```

你也可以定义自己的函数，并将其传递给 `apply_along_axis()`：

```
In [197]: def cube(x):
     ...:      return x**3

In [198]: np.apply_along_axis(cube, axis=1, arr=arr)
Out[198]: 
array([[614125, 456533,      0,   1000,  13824],
       [  4096,  59319, 830584,   1331,   9261],
       [357911, 157464,    512, 389017, 941192]], dtype=int32)
```

请注意，在这些示例中，你能够处理数组而无需显式地遍历每个元素。同样，这也是 NumPy 的强大优势之一。

##### 生成伪随机数

NumPy 提供了用于从不同概率分布创建数组的函数。这些函数对于生成随机化数据以测试机器学习模型、创建具有已知形状或分布的数据分布、为蒙特卡罗模拟随机抽取数据等任务非常有用。它们的速度至少比 Python 内置 `random` 模块中的类似函数快一个数量级。

表 18-7 列出了你可以在 `np.random` 中找到的一些函数。完整列表请访问 [`numpy.org/doc/stable/reference/random/index.html`](https://numpy.org/doc/stable/reference/random/index.html)。

**表 18-7：** 有用的 NumPy 伪随机函数

| 函数 | 描述 |
| --- | --- |
| `beta` | 从 Beta 分布中抽取样本 |
| `binomial` | 从二项分布中抽取样本 |
| `chisquare` | 从卡方分布中抽取样本 |
| `gamma` | 从 Gamma 分布中抽取样本 |
| `normal` | 从正态（高斯）分布中抽取随机样本 |
| `permutation` | 返回排列后的范围或序列的随机排列 |
| `power` | 从幂函数分布中抽取样本 |
| `rand` | 创建给定形状的数组，其中填充了来自 (0, 1) 上均匀分布的随机样本 |
| `randint` | 返回从 low（包含）到 high（不包含）的随机整数 |
| `randn` | 返回来自"标准正态"分布的样本 |
| `random` | 返回半开区间 (0.0, 1.0) 中的随机浮点数 |
| `seed` | 更改随机数生成器的种子 |
| `shuffle` | 原地随机排列序列 |
| `uniform` | 从半开区间 (low, high) 的均匀分布中抽取样本 |

### 读写数组数据

NumPy 可以以二进制和文本格式从磁盘加载和保存数据。支持的文本格式有 `.txt` 和 `.csv`。通常，你会希望使用基于 NumPy 构建的 pandas 库来处理文本或表格数据。我们将在第 20 章介绍 pandas。

对于以二进制格式存储和检索数据，NumPy 提供了 `save()` 和 `load()` 函数。要将数组保存到磁盘，只需传递文件名和数组作为参数，如下所示：

```
In [199]: arr = np.arange(8).reshape(2, 4)

In [200]: arr
Out[200]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])

In [201]: np.save('my_array', arr)
```

这将生成二进制文件 `my_array.npy`（`.npy` 扩展名会自动添加）。

要重新加载此文件，请输入以下内容：

```
In [202]: np.load('my_array.npy')
Out[202]: 
array([[0, 1, 2, 3],
       [4, 5, 6, 7]])
```

`np.savez()` 函数允许你将多个数组保存到单个未压缩的 `.npz` 格式文件中。提供关键字参数可以让你在输出文件中以相应的名称存储它们：

```
In [203]: arr1 = np.arange(5)

In [204]: arr2 = np.arange(4)

In [205]: np.savez('arr_arch.npz', a=arr1, b=arr2)

In [206]: archive = np.load('arr_arch.npz')

In [207]: archive['a']
Out[207]: array([0, 1, 2, 3, 4])
```

如果数组被指定为*位置*参数（无关键字），则它们的名称将默认为 `arr_0`、`arr_1`，依此类推。

要在归档时压缩数据，请使用 `savez_compressed()` 函数：

```
In [208]: np.savez_compressed('arr_arch_compressed.npz', a=arr1, b=arr2)
```

如果你确实想要读取文本文件，NumPy 提供了 `genfromtxt()`（从文本生成）函数。例如，要加载 `.csv` 文件，你需要向该函数传递文件路径、分隔值的字符（逗号）以及数据列是否有标题，如下所示：

```
In [209]: arr = np.genfromtxt('my_data.csv', delimiter=',', names=True)
```

这将生成一个*结构化*数组，其中包含记录而非单个项目。我们尚未讨论结构化数组，因为它们是一种底层工具，而且我们将使用 pandas 来执行加载 `.csv` 文件等操作。但是，你可以在 [`numpy.org/doc/stable/user/basics.rec.html`](https://numpy.org/doc/stable/user/basics.rec.html) 阅读更多关于结构化数组的内容。

**检验你的知识**

11. 为什么此输出数组中的前两个元素有这么多空白：`([ 0, 2, -10000])`？

12. 你会使用哪个函数将高维数组展平为一维数组？
    a. `meshgrid()`
    b. `vsplit()`
    c. `ravel()`
    d. `thresh()`

13. 对于数组 `[[0, 1, 2], [3, 4, 5], [6, 7, 8]]`，切片 `arr2d[:2, 2]` 会产生什么？
    a. `array([1])`
    b. `array([2, 5])`
    c. `array([6, 7])`
    d. `array([3, 4, 5])`

14. 在 NumPy 中，数组乘法是按以下方式进行的：
    a. 行乘列
    b. 列乘行
    c. 元素对元素
    d. 先行乘行，再列乘列

15. 哪个数组可以与形状为 `(4, 3, 6, 1)` 的数组进行广播？
    a. `(4, 6, 6, 1)`
    b. `(1, 6, 3, 1)`
    c. `(4, 1, 6, 6)`
    d. `(6, 3, 1, 6)`

## 小结

在处理统一数据集时，NumPy 的 `ndarrays` 是比 Python 列表等竞争数据结构更快、更高效的替代方案。可以执行复杂的计算而无需使用 `for` 循环，而且 `ndarrays` 所需的内存明显少于其他 Python 数据类型。

本章涉及了许多 NumPy 基础知识，但还有更多内容需要学习。要扩展你的 NumPy 知识，我推荐 NumPy 的"Beyond the Basics"页面（[`numpy.org/doc/stable/user/c-info.beyond-basics.html`](https://numpy.org/doc/stable/user/c-info.beyond-basics.html)）以及 Wes McKinney 的 *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython*，第 2 版（O'Reilly，2018）。

在你跑去开始应用 NumPy 之前，你会想查看接下来的两章关于 Matplotlib 和 pandas 的内容。这些库构建在 NumPy 之上，提供了用于执行数据分析和绘图的高级封装。

# 19 揭秘 Matplotlib

即使在 Python 中大量可用的绘图包中，Matplotlib 也脱颖而出。它于 2003 年推出，旨在为科学和工程提供类 MATLAB 的绘图界面，如今已在 Python 绘图领域占据主导地位。它催生了众多可视化附加组件，如 seaborn，并为 pandas 等流行分析工具提供了底层绘图功能。掌握了 Matplotlib，你可以生成快速简单的图表以及复杂精细的图表，同时控制显示的每个方面。

Matplotlib 库随 Anaconda 预装。得益于其成熟度、流行度和开源状态，它拥有庞大的支持社区，随时准备为你提供建议和代码示例。最佳资源是著名的 Matplotlib 画廊（[`matplotlib.org/stable/gallery/index.html`](https://matplotlib.org/stable/gallery/index.html)），其中包含制作你能想象到的几乎任何类型图表的代码"配方"。


 
与任何强大的软件一样，Matplotlib 正如一位作者所言，"语法上颇为繁琐。"最简单的绘图很容易，但难度会迅速攀升。尽管像 Matplotlib 图库这样的资源提供了有用的代码示例，但如果你想要与所提供示例略有不同的东西，你可能会发现自己抓耳挠腮。事实上，许多人使用 Matplotlib 的方式是复制粘贴别人的代码，然后在边缘修修补补，直到得到自己喜欢的东西。正如一位用户曾经告诉我的："无论我用过多少次 Matplotlib，每次都感觉像是第一次！"

幸运的是，你可以通过花时间学习该软件包的一些关键方面来大大减轻这种痛苦。因此，在本章中，我们将研究 Matplotlib 绘图的基础知识，包括它的两种绘图接口，以及制作多面板、动画和自定义绘图的方法。掌握了这些知识，你可能会发现 Matplotlib 是一个值得拥抱的工具，而不是回避或勉强使用的工具。

然而，如果你并不渴望成为绘图高手，可以看看下一章中更简单的 seaborn 包装器。如果 seaborn 对你来说也过于复杂，还有更简单——尽管灵活性较差——的 pandas 绘图选项。

## 绘图的解剖结构

理解 Matplotlib 的第一步是掌握其绘图中有时略显笨拙的术语。为此，让我们剖析一个绘图及其组成部分。

Matplotlib 中的绘图包含在 `Figure` 对象中（图 19-1 左侧）。这是一个空白画布，代表所有绘图元素的顶层容器。除了提供绘制绘图的 canvas 之外，`Figure` 对象还控制绘图的大小、纵横比、在同一画布上绘制多个绘图时的间距，以及将绘图输出为图像的能力。

![Image](img/19fig01.jpg)

*图 19-1：Matplotlib 绘图的 Figure、Axes 和 Axis 组件*

绘图本身——即你我所认为的*图形*——由 `Axes` 类表示（图 19-1，中间）。这个类包含了大部分图形*元素*，如线条、多边形、标记（点）、文本、标题等，以及作用于它们的方法。它还设置坐标系。一个 `Figure` 可以包含多个 `Axes` 对象，但每个 `Axes` 对象只能属于一个 `Figure`。

不应将 `Axes` 对象与表示图表上数值的 `Axis` 元素（例如 x 轴或 y 轴）混淆（图 19-1，右侧）。这包括刻度线、标签和范围。所有这些元素都包含在 `Axes` 类中。

图 19-1 中的每个组件都存在于一个层次结构中（图 19-2）。最底层包括 图 19-1 中的元素，如每个坐标轴、坐标轴刻度线和标签，以及曲线（`Line2D`）。最高层是 `Figure` 对象，它作为其下所有内容的容器。

![Image](img/19fig02.jpg)

*图 19-2：图 19-1 中绘图组件的层次结构*

由于 `Figure` 对象可以容纳多个 `Axes` 对象，你可以让多个 `Axes` 对象指向 图 19-2 中的 `Figure`。常见的例子是子图，其中一个 `Figure` 画布并排容纳两个或更多不同的绘图。

## pyplot 与面向对象方法

使用 Matplotlib 绘图有两种主要接口。使用第一种，称为 *pyplot 方法*，你依赖 Matplotlib 内部的 pyplot 模块来*自动*创建和管理 `Figure` 和 `Axes` 对象，然后使用 pyplot 方法进行绘图操作。pyplot 方法主要为处理单个绘图而设计，减少了你需要了解和编写的代码量。它是一个类似 MATLAB 的 API，对于快速的交互式工作来说非常方便。

使用第二种方法，称为 *面向对象风格*，你*显式*地创建 `Figure` 和 `Axes` 对象，然后在生成的对象上调用方法。这让你对自定义绘图以及在大型程序中跟踪多个绘图有最大的控制权。如果你首先创建 `Axes` 对象，也更容易理解与其他库的交互。

在接下来的章节中，我们将介绍这两种方法。然而，根据 Matplotlib 文档，为了保持一致性，你应该*选择一种方法并坚持使用*。他们建议使用面向对象风格，特别是对于复杂的绘图，以及打算作为更大项目的一部分重复使用的方法和脚本。

当然可以争辩说，初学者觉得 Matplotlib 令人生畏的原因之一是，他们在现有代码中看到了这两种方法的混合，例如在 Stack Overflow 等问答网站上。因为这是不可避免的，我建议你阅读两种方法的描述，这样你就可以为自己做出明智的选择，并且在遇到遗留代码或教程中的替代方法时能够有所了解。

## 使用 pyplot 方法

要使用 pyplot 方法生成一个简单的绘图，让我们使用 Jupyter Qt 控制台。要从基础环境启动控制台，请打开 Anaconda 提示符（在 Windows 中）或终端（在 macOS 或 Linux 中）。

首先，运行以下命令（如果你的提示符名称中包含 "base"，可以忽略此命令）：

```
conda activate base
```

接下来，输入：

```
jupyter qtconsole
```

现在，将 Matplotlib 的 pyplot 模块导入控制台。为方便起见，按照惯例，你应该使用别名 `plt`：

```
In [1]: import matplotlib.pyplot as plt
```

默认情况下，控制台中的绘图将*内联*显示（在控制台内）。要启用绘图交互性，例如缩放和平移，你可以使用魔法命令 `%matplotlib qt`。随后的绘图将在外部 Qt 窗口中渲染，该窗口带有工具栏。要恢复内联绘图，请使用 `%matplotlib inline` 魔法命令。

**注意**

*在 Jupyter Notebook 中，你也可以使用 `%matplotlib notebook` 来启用单元格内交互性。然而，这可能会导致绘图时出现一些延迟，因为渲染是在服务器端完成的。*

现在，导入 NumPy 并使用它生成一个简单的 1D 数组用于绘图：

```
In [2]: import numpy as np

In [3]: data = np.arange(5, 10)

In [4]: data
Out[4]: array([5, 6, 7, 8, 9])
```

要绘制数据，将其传递给 aptly 命名的 `plot()` 方法：

```
In [5]: plt.plot(data);
```

行末的分号抑制了 `Figure` 对象名称的显示，这是你不需要的。你现在应该在控制台中看到 图 19-3。

![Image](img/19fig03.jpg)

*图 19-3：一个简单的自动生成的折线图*

这里有两件事值得注意：我们在代码中没有显式引用 `Figure` 或 `Axes` 对象，因为 pyplot 在后台处理了这些。我们也没有指定要在绘图中显示什么元素，包括沿 x 轴和 y 轴显示的刻度和值。相反，Matplotlib 查看了你的数据，并对你要的绘图类型以及如何注释它做出了智能选择。

沿着这条思路，`plot()` 方法绘制折线图，`scatter()` 绘制散点图，`bar()` 绘制条形图，`hist()` 绘制直方图，`pie()` 绘制饼图，等等。我们将在接下来的章节中介绍其中的许多内容，你也可以访问 *[`matplotlib.org/stable/plot_types/index`](https://matplotlib.org/stable/plot_types/index)*。


 
这些方法的自动特性在快速探索数据集时非常有用，但生成的图表通常过于朴素，不适合用于演示或报告。一个问题是，像`plt.plot()`这类方法的默认配置假设你希望每个轴的大小与输入数据的范围相匹配（例如，如果数据仅限于 5 到 8 之间的值，则`x`从 5 到 8，而不是 0 到 10）。它还假设你不想要图例、标题或轴标签，并且希望线条和标记绘制成蓝色。情况并非总是如此，因此 pyplot 提供了许多方法来为图表添加标题、轴标签、网格等装饰。我们将在下面介绍这些内容。

## 使用 pyplot 方法创建和操作图表

尽管被认为比面向对象风格更简单，pyplot 仍然可以生成非常复杂的图表。为了演示，让我们使用一些 pyplot 方法来创建一个比图 19-3 所示更复杂的图表。

*悬链线*（catenary）是链条从两端悬挂时呈现的形状。这是自然界和建筑中常见的形状，例如受风压的正方形帆，以及密苏里州圣路易斯著名的 Gateway Arch。你可以在控制台窗口中输入以下代码来生成悬链线，其中`cosh(x)`表示`x`值的双曲余弦：

```
In [6]: import numpy as np import numpy as np

In [7]: x = np.arange(-5, 5, 0.1)

In [8]: y = np.cosh(x)
```

现在，让我们用宽度为 3 的黑色线条绘制悬链线，并添加标题、轴标签、轴值限制和背景网格。确保在前六行之后使用`CTRL-ENTER`，以防止过早生成图表。在最后一行之后，你可以按`ENTER`。

```
In [9]: plt.title('A Catenary')
   ...: plt.xlabel('Horizontal Distance')
   ...: plt.ylabel('Height')
   ...: plt.xlim(-8, 8)
   ...: plt.ylim(0, 60)
   ...: plt.grid()
   ...: plt.plot(x, y, lw=3, color='k');
```

对于线条颜色，`'k'`代表"黑色"的单个字符简写符号。你可以在[`matplotlib.org/stable/tutorials/colors/colors.html`](https://matplotlib.org/stable/tutorials/colors/colors.html)查看更多颜色选择，以及在[`matplotlib.org estate.org/stable/api/_as_gen/matplotlib.pyplot.plot.html`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)查看`plot()`参数的更多信息。你的输出应该看起来像图 19-4。

在 Matplotlib 中，渲染在图形画布上的元素，如标题、图例或线条，称为 Artist 对象。标准的图形对象，如矩形、圆形和文本，称为*原始*（primitive）Artist。容纳这些原始对象的对象，如`Figure`、`Axes`和`Axis`对象，称为*容器*（container）Artist。

![Image](img/19fig04.jpg)

*图 19-4：悬链线的线图*

表 19-1 和 19-2 分别列出了一些用于绘制图表和处理 Artist 的更常见的 pyplot 方法。要查看完整列表，请访问[`matplotlib.org/stable/api/pyplot_summary.html`](https://matplotlib.org/stable/api/pyplot_summary.html)。点击此在线列表中的方法名称将带你查看有关方法参数的详细信息，以及示例应用。要了解更多关于 Artist 的一般信息，请访问[`matplotlib.org/stable/tutorials/intermediate/artists.html`](https://matplotlib.org/stable/tutorials/intermediate/artists.html)。

**表 19-1：** 用于创建图表的有用 pyplot 方法

| `Method` | `Description` | `Example` |
| --- | --- | --- |
| `bar` | 制作条形图 | `plt.bar(x, height, width=0.8)` |
| `barh` | 制作水平条形图 | `plt.barh(x, height)` |
| `contour` | 绘制等高线图 | `plt.contour(X, Y, Z)` |
| `contourf` | 绘制填充等高线图 | `plt.contourf(X, Y, Z, cmap='Greys')` |
| `hist` | 制作二维直方图 | `plt.hist(x, bins)` |
| `pie` | 显示饼图 | `plt.pie(x=[8, 80, 9], labels=['A', 'B', 'C'])` |
| `plot` | 将数据绘制为线条/标记 | `plt.plot(x, y, 'r+')` # 红色十字 |
| `Polar` | 制作极坐标图 | `plt.polar(theta, r, 'bo')` # 蓝色圆点 |
| `Scatter` | 制作散点图 | `plt.scatter(x, y, marker='o')` |
| `stem` | 绘制垂直线到 y 坐标 | `plt.stem(x, y)` |

**表 19-2：** 用于操作图表的有用 pyplot 方法

| `Method` | `Description` | `Example` |
| --- | --- | --- |
| `annotate` | 向 Axes 添加文本、箭头 | `plt.annotate('text', (x, y))` |
| `axis` | 设置轴属性（最小值、最大值） | `plt.axis([xmin, xmax, ymin, ymax])` |
| `axhline` | 添加水平线 | `plt.axhline(y_loc, lw=5)` |
| `axvline` | 添加垂直线 | `plt.axvline(x_loc, lw=3, c='red')` |
| `close` | 关闭图表 | `plt.close()` |
| `draw` | 如果交互模式关闭则更新 | `plt.draw()` |
| `figure` | 创建或激活图表 | `plt.figure(figsize=(4.0, 6.0))` |
| `grid` | 添加网格线 | `plt.grid()` |
| `imshow` | 将数据显示为图像 | `pic = plt.imread('img.png')` `plt.imshow(pic, cmap='gray'))` |
| `legend` | 在 Axes 上放置图例 | `plt.plot(data, label='Data')` `plt.legend()` |
| `loglog` | 在每个轴上使用对数刻度 | `plt.loglog()` |
| `minorticks_off` | 从轴上移除次要刻度 | `plt.minorticks_off()` |
| `minorticks_on` | 在轴上显示次要刻度 | `plt.minorticks_on()` |
| `savefig` | 保存为*.jpg*、*.png*、*.pdf*等 | `plt.savefig('filename.jpg')` |
| `semilogx` | 在 x 轴上使用对数刻度 | `plt.semilogx()` |
| `semiology` | 在 y 轴上使用对数刻度 | `plt.semilogy()` |
| `set_cmap` | 设置颜色映射 | `plt.set_cmap('Greens')` |
| `show` | 显示从终端运行的图表或当交互模式关闭时 | `plt.show()` |
| `subplot` | 在图表上创建子图 | `plt.subplot(nrows, ncols, index)` |
| `text` | 向 Axes 添加文本 | `plt.text(x, y, 'text')` |
 wagl `tight_layout` | 调整子图中的间距 | `plt.tight_layout(pad=3)` |
| `title` | 向 Axes 添加标题 | `plt.title('text')` |
| `xkcd` | 开启 xkcd 草图风格* | `plt.xkcd()` |
| `xlabel` | 设置 x 轴标签 | `plt.xlabel('text')` |
| `xlim` | 设置 x 轴范围 | `plt.xlim(xmin, xmax)` |
| `xticks` | 设置刻度信息 | `plt.xticks([0, 2], rotation=30)` |
| `ylabel` | 设置 y 轴标签 | `plt.ylabel('text')` |
| `ylim` | 设置 y 轴范围 | `plt.ylim(ymin, ymax)` |
| `yticks` | 设置刻度信息 | `plt.yticks([0, 2], rotation=30)` |

| *为获得最佳效果，应安装 Humor Sans 字体。

请注意，表中的代码示例代表简单情况。大多数方法接受许多参数，让你可以精细调整图表的属性，如字体样式和大小、线条宽度和颜色、旋转角度、爆炸视图等（参见[`matplotlib.org/stable/api/pyplot_summary.html`](https://matplotlib.org/stable/api/pyplot_summary.html)）。

### 使用子图

到目前为止，我们一直在使用单个图形，但有时你会希望并排比较两个图表，或将多个图表打包到一个汇总显示中。对于这些情况，Matplotlib 提供了`subplot()`方法。

要了解这是如何工作的，让我们首先生成两个不同正弦波的数据：

```
In [10]: time = np.arange(-12.5, 12.5, 0.1)

In [11]: amplitude = np.sin(time)

In [12]: amplitude_halved = np.sin(time) / 2
```

比较这些波形的一种方法是将它们绘制在同一个 Axes 中，如下所示：

```
In [13]: plt.plot(time, amplitude, label='sine1')
    ...: plt.plot(time, amplitude_halved, lw=3, ls='--', label='sine2')
    ...: plt.legend();
```


 
这会生成图 19-5 中的输出。默认情况下，曲线在 Qt 控制台中会使用不同颜色绘制，但由于本书是黑白的，我们对`amplitude_halved`数据使用了不同的线宽（`lw`）和线型（`ls`），以将其与`amplitude`数据区分开来。`plt.plot()`中的`label`参数还允许使用图例。有关标记和线型可用的字符列表，请访问[`matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html)。

![Image](img/19fig05.jpg)

*图 19-5：在同一 Axes 对象中绘制的两条正弦波*

如果你要比较多条曲线，单个绘图可能会变得杂乱且难以阅读。在这种情况下，你会希望使用由`subplot()`方法创建的单独堆叠图。图 19-6 描述了该方法的语法，其中四个子图（Axes）被放置在一个 Figure 容器中。

![Image](img/19fig06.jpg)

*图 19-6：理解 subplot()方法*

子图将按网格排列，传递给`subplot()`方法的前两个参数指定了此网格的维度。第一个参数代表网格中的行数，第二个代表列数，第三个参数是*活动*子图的索引（在图中以灰色高亮显示）。

活动子图是当你调用`plot()`或`scatter()`等方法时当前正在绘制的图。与 Python 中大多数情况不同，第一个索引是 1，而不是 0。

Matplotlib 使用一种称为*当前图形*的概念来跟踪当前正在处理的 Axes。例如，当你调用`plt.plot()`时，pyplot 会创建一个新的"当前图形"Axes 来绘制。这就是为什么在控制台上处理绘图时必须按`CTRL-ENTER`。一旦你按`ENTER`，绘图就完成了，一个新的"当前图形"会被排队。当你处理多个子图时，索引参数告诉 pyplot 哪个子图代表"当前图形"。

**注意**

*为方便起见，你不需要在`subplot()`参数中使用逗号。例如，`plt.subplot(223)`与`plt.subplot(2, 2, 3)`效果相同，尽管 arguably 可读性较差。*

现在，让我们将正弦波绘制成两个单独的堆叠图。过程是调用`subplot()`方法并更改其活动子图参数来切换当前子图。对于每个当前子图，`plot()`方法会发布该子图特定的数据，如下所示：

```
In [14]: plt.subplot(2, 1, 1)
    ...: plt.plot(time, amplitude, label='sine1')
    ...: plt.legend(loc='upper right')
    ...: 
    ...: plt.subplot(2, 1, 2)
    ...: plt.ylim(-1, 1)
    ...: plt.plot(time, amplitude_halved, label='sine2')
    ...: plt.legend(loc='best');
```

请注意，如果你不为第二个图设置 y 轴限制，pyplot 会自动缩放图形，使两个子图看起来完全相同。因为我们使用`ylim()`方法手动设置了比例，所以很明显第二个正弦波的振幅是第一个的一半（图 19-7）。

![Image](img/19fig07.jpg)

*图 19-7：显示在两个水平子图中的正弦波*

这些图看起来有点拥挤。让我们通过调用`tight_layout()`方法并传递一个`pad`值来给它们一些喘息空间。`pad`值越大，图之间的空间越大，尽管可容纳的空间有限。还有其他可用参数可以让你微调显示；例如，使用`h_pad`和`w_pad`来填充相邻子图边缘之间的高度和宽度。

使用方向键调出之前的代码并添加`tight_layout()`方法，如下所示：

```
In [15]: plt.subplot(2, 1, 1)
    ...: plt.plot(time, amplitude, label='sine1')
    ...: plt.legend(loc='upper right')
    ...: 
    ...: plt.subplot(2, 1, 2)
    ...: plt.ylim(-1, 1)
    ...: plt.plot(time, amplitude_halved, label='sine2')
    ...: plt.legend(loc='best')
    ...: 
    ...: plt.tight_layout(pad=2)
```

这会生成图 19-8 中的绘图。现在很清楚哪个 x 轴对应哪个子图。

![Image](img/19fig08.jpg)

*图 19-8：对图形调用 tight_layout()的结果*

你已经看到了`subplot()`方法如何让你将图形细分为不同的绘图区域，然后将绘图命令聚焦于单个子图。为了帮助你管理更复杂的绘图，Matplotlib 提供了`GridSpec`类，我们将在下面介绍。

**测试你的知识**

1. Axes 对象代表：
   a. 绘图的 x、y 和 z 轴
   b. 绘图的单个元素，如标题和图例
   c. 单个图形元素的容器
   d. 空白画布

2. 判断正误：对于复杂的绘图，以及打算作为更大项目的一部分重复使用的方法和脚本，Matplotlib 文档建议你使用面向对象风格。

3. 哪段代码生成一个子图网格，四列宽、三行高，且第二个子图为活动状态？
   a. `plt.subplot(3, 4, 1)`
   b. `plt.subplots(3, 4, 2)`
   c. `plt.subplot(4, 3, 2)`
   d. `plt.subplot(342)`

4. `%matplotlib qt`魔法命令用于：
   a. 在控制台中启用图形
   b. 在 Jupyter Notebook 中允许交互式图形
   c. 打开带有交互式控件的外部窗口
   d. 使用外部窗口后恢复内联图形

5. 使用以下数据制作一个火箭高度的 Python 字典：Atlas: 57, Falcon9: 70, Saturn V: 111, Starship: 120。绘制数据的条形图，标注 y 轴以米为单位表示高度，并将条形宽度设置为 0.3。

### 使用 GridSpec 构建多面板显示

`matplotlib.gridspec`模块包含一个`GridSpec`类，让你可以将 Figure 分割成子区域网格。这反过来帮助你创建具有不同宽度和高度的子图。生成的*多面板*显示对于在演示文稿和报告中总结信息非常有用。

### 构建火星多面板显示

让我们通过一个例子来练习：假设你正在研究火星上的一个古老湖床。你想总结一些关于赤铁矿、针铁矿和黄钾铁矾的发现，这三种是含铁矿物，与水环境相关。你已经草拟了一个汇总图的布局（图 19-9），现在你想使用 Matplotlib 创建它。

![Image](img/19fig09.jpg)

*图 19-9：火星研究汇总图的草图（使用表 19-2 中的`xkdc()`方法生成）*

**注意**

*如果你想保存代码，可以在 Spyder 文本编辑器或 Jupyter Notebook 中创建此项目，而不是在控制台中。你已经在第 4 章、第 5 章和第 6 章中的这些应用程序中玩过 Matplotlib。如果你在 Jupyter Notebook 中工作，定义绘图的所有代码应包含在同一个单元格中。*

首先，如果你还没有这样做，导入 NumPy 和 Matplotlib：

```
In [16]: import numpy as np

In [17]: import matplotlib.pyplot as plt
```

现在，调用`GridSpec`创建一个 3×3 的网格，并将生成的对象赋值给名为`gs`的变量，代表*grid spec*。在控制台中，在此语句后使用`CTRL-ENTER`，因为我们现在开始定义子图：

```
In [18]: gs = plt.GridSpec(3, 3)
```

前面的代码创建了一个三行三列的网格。要在此网格中放置子图，你需要对`gs`对象进行索引。与`subplot()`方法不同，索引起始为 0，而不是 1。


 
 图 19-10 展示了子图位置及其网格索引。要放置左上角的子图（用于放置直方图，如图 19-9 所示），使用 `gs[0, :2]`。这引用了第一行 `[0]` 和第一、二列 `[:2]`。因此，该子图跨越第一行的前两列。同样，`gs[:2, 2]` 跨越第三列的前两行，`gs[2, 1]` 将该子图放置在第三行的中心位置。

![Image](img/19fig10.jpg)

*图 19-10：图 19-9 中草图的子图及其 GridSpec 索引标注*

在汇总图中构建子图之前，需要使用图 19-10 中的索引指定其网格位置。我们现在为直方图执行此操作。由于我们没有真实的火星数据，我们将使用从正态分布中抽取的虚拟数据集（使用 NumPy 的 `random.normal()` 方法）：

```
 ...: 
   ...: plt.subplot(gs[0,:2])
   ...: plt.title('Goethite Distribution Location 1')
   ...: plt.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
   ...:
```

`np.random.normal()` 方法的参数是均值、标准差和从正态分布中抽取的次数。`plt.hist()` 方法接收此输出以及直方图的柱数。

这将生成图 19-11 中的图表，但直到整个绘图完成之前你不会看到它。由于直方图数据是随机生成的，你的视图可能略有不同。

![Image](img/19fig11.jpg)

*图 19-11：直方图子图*

接下来，我们将在直方图下方构建等高线图。请注意，我们可以按任意顺序构建子图，但遵循逻辑顺序会使以后返回编辑代码更容易。像往常一样，首先使用 `plt.subplot()` 在网格上定位子图：

```
 ...: plt.subplot(gs[1, :2])
   ...: plt.title('Goethite Concentration Location 1')
   ...: plt.text(1.3, 1.6, ➊ 'o--Sample A')
   ...: x, y = np.arange(0, 3, 0.1), np.arange(0, 3, 0.1)
   ...: X, Y = ➋ np.meshgrid(x, y)
   ...: Z = np.absolute(np.cos(X * 2 + Y) * 2 + np.sin(Y + 3))
   ...: plt.contourf(X, Y, Z, cmap='Greys')
   ...: plt.colorbar() 
   ...:
```

为了演示在图上放置文本，添加一个标注来标识样本 A 的位置 ➊。用于此目的的 `text()` 方法至少需要 x、y 位置和文本字符串。字符串中的圆圈和线条部分（`o--`）代表指向样本位置的指针。`text()` 方法还有许多其他可用参数，包括 `fontsize`、`color` 和 `rotation`。

接下来，使用 NumPy 生成一些虚拟坐标和*网格* ➋。`meshgrid()` 方法从两个给定的一维数组（代表笛卡尔或矩阵索引）中创建矩形网格。从这个网格中，我们可以使用方程生成相应的 Z 值。调用 pyplot 的 `contourf()` 方法并传递坐标和灰色颜色图，即可生成填充等高线。最后添加颜色条。

这段代码将生成图 19-12 所示的地图。如果你想做得更花哨，可以使用箭头艺术家指向样本位置（参见 [`matplotlib.org/stable/tutorials/text/annotations.html#annotating-with-arrow/`](https://matplotlib.org/stable/tutorials/text/annotations.html#annotating-with-arrow/)）。

![Image](img/19fig12.jpg)

*图 19-12：等高线图子图*

接下来，我们将在图 19-9 的右上角生成散点图。这将绘制位置 1 处赤铁矿与针铁矿的浓度对比。首先指定网格位置，然后添加标题以及 x 轴和 y 轴标签。

```
 ...: plt.subplot(gs[:2, 2])
   ...: plt.title('Loc1 Goe-Hem Ratio')
   ...: plt.xlabel('Hematite mg')
   ...: plt.ylabel('Goethite mg')
   ...: plt.scatter(np.random.normal(3, 1, 30), np.random.uniform(1, 30, 30))
   ...:
```

要生成散点图，需要向 `plt.scatter()` 方法传递一系列 x、y 值。在这种情况下，我们将使用 NumPy 的 `normal` 和 `uniform` 分布方法即时随机生成这些值。对于 `normal` 方法，参数是均值、标准差和抽取次数。对于 `uniform` 方法，它们代表低值、高值和抽取次数。

这最终将生成图 19-13 中的子图。同样，由于数据是随机生成的，每个散点图看起来都会不同。

**注意**

*对于包含数千个以上点的数据集，向 `plt.plot()` 传递标记类型可能比使用 `plt.scatter()` 高效得多。原因是 `plt.plot()` 将点渲染为克隆，而 `plt.scatter()` 单独渲染每个点，以允许更改标记大小来反映数据值或区分数据集。*

![Image](img/19fig13.jpg)

*图 19-13：散点图子图*

现在，让我们构建三个饼图，记录样本 A、B 和 C 中赤铁矿、针铁矿和黄钾铁矾的百分比。我们将把它们排列在汇总图的底部。

每个饼图将使用相同的扇区标签（代表图表中的类别），因此这些应在开始时指定，以避免重复代码。此外，我们将使用 `plt.pie()` 方法的 `explode` 参数来分离饼图扇区。为了指定扇区之间的间隙大小，我们将使用名为 `explode` 的列表，通过将黄钾铁矾扇区稍微拉出饼图其余部分来突出显示它：

```
 ...: labels = 'Goethite', 'Hematite', 'Jarosite'
    ...: explode = [0.1, 0.1, 0.2]
    ...:
```

要制作饼图，请向 `plt.pie()` 方法传递标签（代表图表中的类别）、大小（代表每个类别的百分比）和 `explode` 列表：

```
 ...: plt.subplot(gs[2, 0])
   ...: plt.title('Sample A')
   ...: sizes = [35, 55, 10]
   ...: plt.pie(sizes, labels=labels, explode=explode)
   ...: 
   ...: plt.subplot(gs[2, 1])
   ...: plt.title('Sample B')
   ...: sizes = [35, 45, 20]
   ...: plt.pie(sizes, labels=labels, explode=explode)
   ...: 
   ...: plt.subplot(gs[2, 2])
   ...: plt.title('Sample C')
   ...: sizes = [35, 35, 30]
   ...: plt.pie(sizes, labels=labels, explode=explode)
   ...:
```

通过调用 `tight_layout()` 方法在子图之间添加一些空间来完成图形。在这最后一行之后，如果你在控制台中，按 ENTER 或 SHIFT-ENTER 生成最终的多面板图，你可以在图 19-14 中看到它。

```
 ...: plt.tight_layout();
```

![Image](img/19fig14.jpg)

*图 19-14：最终的多面板汇总图*

得益于 GridSpec，汇总显示包含跨越多行多列的子图。

### 更改子图的宽度和高度

在一定范围内，你可以设置 GridSpec 生成的行和列的宽度和高度。你可以通过 `width_ratios` 和 `height_ratios` 参数来实现，它们各自接受一个数字列表。只有这些数字之间的*比例*才重要。例如，要为我们的 3×3 网格设置每列的宽度比例，`[1, 2, 4]` 与 `[2, 4, 8]` 相同。

为了演示，输入以下代码来修改我们的火星多面板显示：

```
In [19]: widths = [2, 3, 2]

In [20]: heights = [2, 10, 3]
```

`widths` 列表处理列宽，从索引 0 开始。`heights` 列表对行高重复此操作。

现在，调出上一节中的代码（如果在控制台中使用箭头键），并编辑对 `plt.GridSpec` 的调用，如下所示：

```
In [21]: gs = plt.GridSpec(3, 3, width_ratios=widths, height_ratios=heights)
```

重新运行代码，你应该会看到图 19-15 中的图。注意诸如较短的直方图和较高的等高线图等变化。

![Image](img/19fig15.jpg)


 
 *图 19-15：具有新行和列宽度及高度的多面板显示*

要了解更多关于 `GridSpec` 的信息并查看一些示例用例，请访问 *[`matplotlib.org/stable/api/_as_gen/matplotlib.gridspec.GridSpec.html`](https://matplotlib.org/stable/api/_as_gen/matplotlib.gridspec.GridSpec.html)*。关于 pyplot 方法的教程，请参阅 *[`matplotlib.org/stable/tutorials/introductory/pyplot.html`](https://matplotlib.org/stable/tutorials/introductory/pyplot.html)*。

## 使用面向对象风格

面向对象的绘图风格通常比前面描述的 pyplot 方法需要更多的代码，但它能让你充分发挥 Matplotlib 的功能。通过显式创建 `Figure` 和 `Axes` 对象，你可以更轻松地控制图形，更好地理解与其他库的交互，创建具有多个 x 轴和 y 轴的图形，等等。

**注意**

*如果你熟悉面向对象编程，你会更欣赏面向对象风格。这种编程范式在第 13 章中有介绍。*

为了熟悉面向对象风格，让我们重新创建图 19-3 中的简单图形。如果你使用的是 Qt 控制台，请现在重新启动它。

无论使用哪种绘图方法，Matplotlib 的导入语句都保持不变：

```
In [22]: import matplotlib.pyplot as plt

In [23]: import numpy as np
```

现在，用 NumPy 重新生成数据集：

```
In [24]: data = np.arange(5, 10)
```

要开始使用面向对象风格，输入以下内容并在控制台中按 CTRL-ENTER：

```
In [25]: fig, ax = plt.subplots()
```

一旦在程序中看到这行代码，你就知道正在处理面向对象风格。`plt.subplots()` 方法创建一个 `Figure` 实例和一组子图（`Axes` 对象的 NumPy 数组）。如果未指定子图数量，默认返回单个子图。由于返回两个对象，你需要将结果解包到两个变量中，按照惯例称为 `fig` 和 `ax`。请记住，使用 pyplot 方法时，这两个实体是在后台创建的。

要显示图形，添加以下行然后按 ENTER：

```
 ...: ax.plot(data);
```

这会生成图 19-16 中的图形，与图 19-3 中的图形相同。

![Image](img/19fig16.jpg)

*图 19-16：使用面向对象风格生成的简单折线图*

由于你将图形赋值给了 `fig` 变量，你可以通过在控制台中简单地输入 `fig` 来重新生成它：

```
In [26]: fig
```

面向对象的绘图风格其实并不神秘。关键是将 pyplot 创建的 `Figure` 和 `Axes` 对象赋值给变量。你将不再获得 pyplot 自动化功能的好处，但作为回报，你打开了一扇通往大量对象属性和方法的大门，用于自定义图形。

### 使用面向对象风格创建和操作图形

为了更好地理解面向对象风格，让我们用它来重新创建"使用 pyplot 方法创建和操作图形"中第 542 页的悬链线示例。为了展示这种风格的一些增强功能，我们将强制 y 轴穿过图形的中心。

如果你使用的是 Qt 控制台，请现在重新启动内核。然后，导入 NumPy 和 Matplotlib 并重新生成悬链线数据：

```
In [27]: import numpy as np

In [28]: import matplotlib.pyplot as plt

In [29]: x = np.arange(-5, 5, 0.1)

In [30]: y = np.cosh(x)
```

要创建单个图形，输入以下内容然后在控制台中按 CTRL-ENTER：

```
In [31]: fig, ax = plt.subplots()
```

接下来，调用 `AXES` 对象的 `set()` 方法，并向其传递标题、轴标签和轴限制的关键字参数。这是一个便捷方法，让你可以一次性设置多个属性，而不是为每个属性调用特定方法。你可以使用单行换行，或者在每个逗号后按 ENTER 以产生更易读的垂直堆叠，如下所示：

```
 ...: ax.set(title='A Catenary', 
    ...:        xlabel='Horizontal Distance', 
    ...:        ylabel='Height',
    ...:        xlim=(-8, 8.1),
    ...:        ylim=(0, 60))
```

现在让我们将 y 轴移到图表的中心，而不是沿着侧边。在 Matplotlib 中，*spines* 是连接轴刻度标记并标示包含绘图数据区域边界的线条。它们的默认位置是围绕图形，刻度和标签位于左侧和底部边缘（参见图 19-16）。但 spines 也可以放置在任意位置。使用面向对象风格，我们可以使用 `Spine` 子类的 `set_position()` 方法来实现这一点。

以下代码首先将左（y）轴移动到 x 轴的 0 值位置。然后，将线宽设置为 2，以便该轴从我们稍后将要使用的背景网格中稍微突出：

```
 ...: ax.spines.left.set_position('zero')
 ...: ax.spines.left.set_linewidth(2)
```

以下行通过将颜色设置为 none 来关闭图形的右边界：

```
 ...: ax.spines.right.set_color('none')
```

接下来的三行分别对底部轴和顶部轴重复此整体过程：

```
 ...: ax.spines.bottom.set_position('zero')
 ...: ax.spines.bottom.set_linewidth(2)
 ...: ax.spines.top.set_color('none')
```

要完成图形，添加背景网格并调用 `plot` 方法，向其传递 `x` 和 `y` 数据，并将线宽设置为 3，颜色设置为黑色（`'k'`）：

```
 ...: ax.grid()
    ...: ax.plot(x, y, lw=3, color='k');
```

这会生成图 19-17 中的图形。

![Image](img/19fig17.jpg)

*图 19-17：使用面向对象风格构建的悬链线折线图*

如果你省略与 spines 相关的代码，你可以用与 pyplot 方法基本相同的代码量重现图 19-4 中的图形。因此，面向对象风格的冗长很大程度上与你可以用它做更多事情有关，而且人们通常会利用这一点。

pyplot 方法中可用的方法在面向对象风格中都有对应的等价方法。不幸的是，方法名称通常不同。例如，pyplot 中的 `title()` 变为 `set_title()`，`xticks()` 变为 `set_xticks()`。这就是为什么选择一种方法并坚持使用它是一个好主意的原因之一。

表 19-3 中列出了一些用于制作面向对象图形的更常见方法。你可以在 *[`matplotlib.org/stable/plot_types/index.html`](https://matplotlib.org/stable/plot_types/index.html)* 以及本章前面第 538 页引用的 Matplotlib 图库中找到其他方法，例如用于制作箱线图、小提琴图等的方法。

**表 19-3：用于创建图形的实用面向对象方法**

| **方法** | **描述** | **示例** |
| --- | --- | --- |
| `bar` | 制作条形图 | `ax.bar(x, height)` |
| `barh` | 制作水平条形图 | `ax.barh(x, height)` |
| `contour` | 绘制等高线图 | `ax.contour(X, Y, Z)` |
| `contourf` | 绘制填充等高线图 | `ax.contourf(X, Y, Z, cmap='Greys')` |
| `hist` | 制作二维直方图 | `ax.hist(x, bins)` |
| `pie` | 显示饼图 | `ax.pie(x=[8, 80, 9], labels=['A', 'B', 'C'])` |
| `plot` | 将数据绘制为线条/标记 | `ax.plot(x, y, 'r+')` # 红色十字 |
| `polar` | 制作极坐标图 | `fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})ax.plot(theta, r, 'bo')` # 蓝色圆点 |
| `scatter` | 制作散点图 | `ax.scatter(x, y, marker='o')` |
| `stem` | 绘制到 y 坐标的垂直线 | `ax.stem(x, y)` |


 
操作 `Figure` 和 `Axes` 对象的常用方法分别列于表 19-4 和 19-5 中。在许多情况下，这些方法与 表 19-2 中的 pyplot 方法类似，尽管方法名称可能有所不同。

**表 19-4：** 用于操作 `Figure` 对象的有用面向对象方法

| **方法** | **说明** | **示例** |
| --- | --- | --- |
| `add_subplot` | 添加或获取一个 Axes | `ax = fig.add_subplot(2, 2, 1)` |
| `close()` | 关闭图形 | `plt.close(fig2)` |
| `colorbar` | 向 Axes 添加颜色条 | `fig.colorbar(image, ax=ax)` |
| `constrained_layout` | 自动调整子图布局 | `fig, ax = plt.subplots(constrained_layout=True)` |
| `gca` | 获取当前图形上的当前 Axes 实例 | `fig.gca()` |
| `savefig` | 保存为 *.jpg*、*.png*、*.pdf* 等格式 | `fig.savefig('filename.jpg')` |
| `set_size_inches` | 以英寸为单位设置图形大小 | `fig.set_size_inches(6, 4)` |
| `set_dpi` | 设置图形每英寸点数 | `fig.set_dpi(200)` # 默认值为 100。 |
| `show` | 在终端运行或交互模式关闭时显示图形 | `plt.show()` |
| `subplots` | 创建带 Axes 的 Figure | `fig, ax = plt.subplots(2, 2)` |
| `suptitle` | 向 Figure 添加总标题 | `fig.suptitle('text')` |
| `tight_layout` | 自动调整子图布局 | `fig.tight_layout()` |

**表 19-5：** 用于操作 `Axes` 对象的有用面向对象方法

| **方法** | **说明** | **示例** |
| --- | --- | --- |
| `annotate` | 向 Axes 添加文本和箭头 | `ax.annotate('text', xy=(5, 2))` |
| `axis` | 获取或设置坐标轴属性 | `ax.axis([xmin, xmax, ymin, ymax])` |
| `axhline` | 添加水平线 | `ax.axhline(y_loc, lw=5)` |
| `axvline` | 添加垂直线 | `ax.axvline(x_loc, lw=3, c='red')` |
| `grid` | 添加网格线 | `ax.grid()` |
| `imshow` | 将数据显示为图像 | `pic = plt.imread('img.png')` `ax.imshow(pic, cmap='gray'))` |
| `legend` | 在 Axes 上放置图例 | `ax.plot(data, label='Data')` `ax.legend()` |
| `loglog` | 在两个轴上使用对数刻度 | `ax.loglog()` |
| `minorticks_on` | 在坐标轴上显示次要刻度 | `ax.yaxis.get_ticklocs(minor=True)` `ax.minorticks_on()` |
| `minorticks_off` | 从坐标轴移除次要刻度 | `plt.minorticks_off()` |
| `semilogx` | 在 x 轴上使用对数刻度 | `ax.semilogx()` |
| `semiology` | 在 y 轴上使用对数刻度 | `ax.semilogy()` |
| `set` | 同时设置多个属性 | `ax.set(title, ylabel, xlim, alpha)` |
| `set_title()` | 设置 Axes 标题 | `ax.set_title('text', loc='center')` |
| `set_xticks()` | 设置 x 轴刻度标记 | `xticks = np.arange(0, 100, 10)` `ax.set_xticks(xticks)` |
| `set_yticks()` | 设置 y 轴刻度标记 | `yticks = np.arange(0, 100, 10)` `ax.set_yticks(yticks)` |
| `set_xticklabels` | 调用 `set_xticks()` 后设置 x 轴标签 | `labels = [a', 'b', 'c', 'd']` `ax.set_xticklabels(labels)` |
| `set_yticklabels` | 调用 `set_yticks()` 后设置 y 轴标签 | `ax.set_yticklabels([1, 2, 3, 4])` |
| `tick_params` | 更改刻度、标签和网格 | `ax.tick_params(labelcolor= 'red')` |
| `twinx` | 创建共享 x 轴的新 y 轴 | `ax.twinx()` |
| `twiny` | 创建共享 y 轴的新 x 轴 | `ax.twiny()` |
| `set_xlabel()` | 设置 x 轴标签 | `ax.set_xlabel('text', loc='left')` |
| `set_ylabel()` | 设置 y 轴标签 | `ax.set_ylabel('text', loc='top')` |
| `set_xlim()` | 设置 x 轴范围 | `ax.set_xlim(-5, 5)` |
| `set_ylim()` | 设置 y 轴范围 | `ax.set_ylim(0, 10)` |
| `set_xscale()` | 设置 x 轴刻度 | `ax.set_xscale('log')` |
| `set_yscale()` | 设置 y 轴刻度 | `ax.set_yscale('linear')` |
| `text` | 向 Axes 添加文本 | `ax.text(x, y, 'text')` |
| `xaxis.grid()` | 添加 x 轴网格线 | `ax.xaxis.grid(True, which='major')` |
| `yaxis.grid()` | 添加 y 轴网格线 | `ax.yaxis.grid(True, which='minor')` |

正如 pyplot 部分所述，所有这些表格中的代码示例都代表简单情况。大多数方法接受许多参数，让你可以精细调整绘图的属性，如字体样式和大小、线宽和颜色、旋转角度、分解视图等等。要了解更多信息，请访问 Matplotlib 文档 *[`matplotlib.org/`](https://matplotlib.org/)*。

### 使用子图

与 pyplot 方法类似，面向对象风格也支持使用子图（参见第 545 页的"使用子图"）。尽管有多种方法可以将子图分配给 `Figure` 和 `Axes` 对象，但 `plt.subplots()` 方法很方便，它返回一个 NumPy 数组，让你可以使用标准索引或唯一名称（如 `axs[0, 0]` 或 `ax1`）来选择子图。另一个好处是，你可以在绘制任何数据之前预览子图的几何布局。

**注意**

*创建子图的面向对象方法拼写为 `subplots`，而 pyplot 方法使用 `subplot`。*

不带参数调用 `plt.subplots()` 会生成一个空图（图 19-18）。从技术上讲，这产生了一个 1×1 的 `AxesSubplot` 对象。

```
In [32]: fig, ax = plt.subplots()
```

![Image](img/19fig18.jpg)

*图 19-18：使用面向对象风格的 `subplots()` 方法生成的空图*

生成多个子图与 `plt.subplot()` 方法类似，只是没有活动子图的索引参数。第一个参数表示行数；第二个指定列数。按照惯例，多个 Axes 使用复数名称 `axs`，而不是 `axes`，以避免与单个 `Axes` 实例混淆。

向 `plt.subplots()` 方法传递两个参数可以让你控制子图的数量及其几何布局。以下代码生成 图 19-19 所示的 2×2 子图网格，并将两个 `AxesSubplot` 对象的列表存储在 `axs` 变量中：

```
In [33]: fig, axs = plt.subplots(2, 2)
    ...: axs
Out[33]: 
array([[<AxesSubplot:>, <AxesSubplot:>],
         [<AxesSubplot:>, <AxesSubplot:>]], dtype=object)
```

![Image](img/19fig19.jpg)

*图 19-19：2×2 排列的四个子图*

要激活某个子图，你可以使用其索引。在此示例中，我们在第一行的第二个子图上绘图，生成 图 19-20：

```
In [34]: fig, axs = plt.subplots(2, 2)
    ...: axs[0, 1].plot([1, 2, 3]);
```

![Image](img/19fig20.jpg)

*图 19-20：使用子图索引 [0, 1] 绘图*

或者，你可以通过使用元组解包为多个 Axes 单独命名和存储子图。每行子图需要放在自己的元组中。然后你可以使用名称而不是可读性较差的索引来选择子图。以下代码重现了 图 19-20：

```
In [35]: fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)
    ...: ax2.plot([1, 2, 3]);
```

最后，`subplots()` 方法接受额外的关键字参数，包括图形关键字参数，让你可以在各图之间共享坐标轴、调整图形大小和布局等（图 19-21）：

```
In [36]: fig, axs = plt.subplots(ncols=2, 
    ...:                         nrows=2, 
    ...:                         sharex=True,
    ...:                         sharey=True,
    ...:                         figsize=(6, 4),
    ...:                         tight_layout=True)
```

有关这些关键字的更多信息，请参阅该方法的文档 *[`matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html)*。

![Image](img/19fig21.jpg)

*图 19-21：共享 x 轴和 y 轴的 2×2 子图网格*

### 使用 GridSpec 构建多面板显示

`matplotlib.gridspec` 模块（在第 549 页的"使用 GridSpec 构建多面板显示"中描述）也适用于面向对象风格。我们现在用它来重现 图 19-14 中的火星人多面板显示。这将让你直接比较 pyplot 和面向对象两种方法。


 
 # 重建火星多面板显示

要重新开始，请在打开的控制台中重启内核（`Kernel` ▸ `Restart Current Kernel`），或退出并重新打开控制台。如果你正在重启，使用 `CTRL-L` 清除窗口。要在 Jupyter Notebook 中重启，使用 `Kernel` ▸ `Restart & Clear Output`。

现在，导入 NumPy 和 Matplotlib，并使用 `GridSpec` 设置一个 3×3 的网格。在控制台中，在 `In [39]` 行后按 `CTRL-ENTER` 以防止生成图形（在 Notebook 中，使用 `ENTER`）：

```
In [37]: import numpy as np

In [38]: import matplotlib.pyplot as plt

In [39]: fig = plt.figure()
    ...: gs = fig.add_gridspec(3, 3)
    ...:
```

接下来，构建直方图子图。将其命名为 `ax1`，并使用 图 19-10 中的网格索引定位它：

```
 ...: ax1 = fig.add_subplot(gs[0, :2])
    ...: ax1.set_title(' Goethite Distribution Location 1')
    ...: ax1.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
```

继续在控制台中使用 `CTRL-ENTER`，构建等高线图，如下所示：

```
 ...: ax2 = fig.add_subplot(gs[1, :2])
    ...: ax2.set_title('Goethite Concentration Location 1')
    ...: ax2.annotate('o--Sample A', xy=(1.3, 1.6))
    ...: x, y = np.arange(0, 3, 0.1), np.arange(0, 3, 0.1)
    ...: X, Y = np.meshgrid(x, y)
    ...: Z = np.absolute(np.cos(X * 2 + Y) * 2 + np.sin(Y + 3))
    ...: contour_map = ax2.contourf(X, Y, Z, cmap='Greys')
    ...: fig.colorbar(contour_map)
    ...:
```

接下来，我们将构建显示在右上角的散点图：

```
 ...: ax3 = fig.add_subplot(gs[:2, 2])
    ...: ax3.set_title('Loc1 Goe-Hem Ratio')
    ...: ax3.set_xlabel('Hematite mg')
    ...: ax3.set_ylabel('Goethite mg')
    ...: ax3.scatter(np.random.normal(3, 1, 30), 
    ...:                np.random.uniform(1, 30, 30))
    ...:
```

添加饼图扇区标签和扇区之间间隙的代码。这减少了代码重复，因为这些变量对所有图表都是相同的：

```
 ...: labels = 'Goethite', 'Hematite', 'Jarosite'
    ...: explode = [0.1, 0.1, 0.2]
    ...:
```

完成图表，然后调用 `Figure` 对象的 `tight_layout()` 方法，以防止图形相互拥挤。在控制台中按 `ENTER` 或 `SHIFT-ENTER` 生成显示，在 Jupyter Notebook 中按 `CTRL-ENTER`：

```
 ...: ax4 = fig.add_subplot(gs[2, 0])
    ...: ax4.set_title('Sample A')
    ...: sizes = [35, 55, 10]
    ...: ax4.pie(sizes, labels=labels, explode=explode)
    ...: 
    ...: ax5 = fig.add_subplot(gs[2, 1])
    ...: ax5.set_title('Sample B')
    ...: sizes = [35, 45, 20]
    ...: ax5.pie(sizes, labels=labels, explode=explode)
    ...: 
    ...: ax6 = fig.add_subplot(gs[2, 2])
    ...: ax6.set_title('Sample C')
    ...: sizes = [35, 35, 30]
    ...: ax6.pie(sizes, labels=labels, explode=explode)
    ...: 
    ...: fig.tight_layout();
```

请注意，与 pyplot 方法相比，主要变化是一些方法名称，例如用 `set_title()` 代替 `title()`，以及使用子图名称。生成的显示应与 图 19-14 相同，只是随机生成的数据可能有所差异。

要更改子图的宽度和高度，请参阅 第 554 页 上"更改子图的宽度和高度"一节。此任务对两种绘图方法都适用。

`matplotlib.gridspec` 模块让你对多面板显示中的子图布局有很大控制权。然而，正如 Python 中一贯的那样，有多种方法可以做同一件事，接下来我们将看看其中一种替代方案。

## GridSpec 的高级替代方案

Matplotlib 库包含一些使用 `GridSpec` 的高级替代方案。例如，使用 `subplot_mosaic()` 方法，你可以使用 `upper_left` 和 `right` 等逻辑名称来布局网格。然后你可以使用这些名称来索引 `axs` 对象，如下所示：

```
In [40]: fig, axs = plt.subplot_mosaic([['left', 'upper right'],
    ...:                               ['left', 'lower right']],
    ...: Mellanfigsize=(4.5, 3.5),
    ...:                               tight_layout=True)
    ...: axs['upper right'].set_title('upper right');
```

这会生成 图 19-22 中的显示。子图按照它们在 `In [40]` 行中分配的顺序排列。

![Image](img/19fig22.jpg)

*图 19-22：使用 `plt.subplot_mosaic()` 方法创建的子图*

要了解更多关于 `subplot_mosaic()` 和其他多面板选项的信息，请参阅 *[`matplotlib.org/stable/tutorials/introductory/usage.html#sphx-glr-tutorials-introductory-usage-py/`](https://matplotlib.org/stable/tutorials/introductory/usage.html#sphx-glr-tutorials-introductory-usage-py/)* 中的"Working with Multiple Figures and Axes"部分，以及 *[`matplotlib.org/stable/tutorials/intermediate/arranging_axes.html`](https://matplotlib.org/stable/tutorials/intermediate/arranging_axes.html)* 中的"Arranging Multiple Axes in a Figure"部分。

## 嵌入图

*嵌入图*（inset plot），即在一张图内部绘制的图，对于显示外部图中某部分的更多细节、同一数据的不同处理方式、数据的地理位置位置等非常有用。嵌入图类似于子图，但使用不同的技术构建。

要制作嵌入图，你首先创建一个 `Figure` 对象，然后使用 `add_axes()` 方法向其添加 `Axes`。在控制台或 Notebook 中输入以下代码；如果你在当前会话中已经执行过导入，请忽略导入部分：

```
In [41]: import numpy as np

In [42]: import matplotlib.pyplot as plt

In [43]: %matplotlib inline

In [44]: x = np.arange(0, 25)

In [45]: yvirgule y = x**3
```

现在，设置 `Figure` 和 `Axes` 对象。在这种情况下，`ax2` 代表嵌入图：

```
In [46]: fig = plt.figure()    
    ...: ax1 = fig.add_axes([0, 0, 1.0, 1.0]) 
    ...: ax2 = fig.add_axes([0.1, 0.6, 0.4, 0.3])
    ...:
```

传递给 `add_axes()` 方法的看似神秘的列表代表 `Axes` 的 `rect` 参数。这定义了矩形 `Axes` 对象的尺寸。数值范围从 0 到 1，分别代表矩形的左、下、宽、高。

现在制作主图和嵌入图：

```
 ...: # Main plot
    ...: ax1.plot(x, y, 'k*-')
    ...: ax1.set_xlabel('x')
    ...: ax1.set_ylabel('y')
    ...: 
    ...: # Inset plot
    ...: ax2.plot(x, np.sin(y), 'r*-')
    ...: ax2.set_xlabel('x')
    ...: ax2.set_ylabel('y')
    ...: ax2.set_title('Sine of Y')
```

你应该会得到类似 图 19-23 所示的图形。

![Image](img/19fig23.jpg)

*图 19-23：带有嵌入图的图形*

## 3D 绘图

虽然主要设计用于 2D 绘图，但 Matplotlib 包含一个 `Axes3D` 类，支持 3D 散点图、直方图、曲面、等高线图等。以下是一个示例：

```
In [47]: import numpy as np
    ...: import matplotlib.pyplot as plt 
    ...: 
    ...: z = np.arange(0, 200, 1)
    ...: x = z * np.cos(25 * z)
    ...: y = z * np.sin(25 * z)
    ...: 
 ➊ ...: ax = plt.figure().add_subplot(projection='3d') 
    ...:
    ...: ax.plot(x, y, z, 'black');
```

关键是创建 `Axes` 对象时传递 `projection='3d'` 关键字 ➊。如果你觉得以下两行语法更易读，也可以使用：

```
 ...: fig = plt.figure()
    ...: ax = plt.axes(projection ='3d')
```

两者都会生成 图 19-24 所示的图形。

![Image](img/19fig24.jpg)

*图 19-24：3D 线图*

要了解更多关于 3D 绘图的信息，请访问 *[`matplotlib.org/stable/tutorials/toolkits/mplot3d.html`](https://matplotlib.org/stable/tutorials/toolkits/mplot3d.html)*。

## 动画绘图


 
科学家通常研究动态现象，如洋流和驯鹿迁徙。无论是基于实际观测还是模拟行为，能够在图表中可视化运动过程（称为动画）都可以带来洞察并更好地理解这些现象。动画还能增强演示效果，帮助观众更好地理解你想要传达的要点。

正如你所期望的，Matplotlib 提供了多种动画绘图的方法。对于简单的动画，你可以通过在循环中迭代来手动更新和绘制变量。为了方便起见，以及处理更复杂的动画，你可以使用 `matplotlib.animation` 模块（[`matplotlib.org/stable/api/animation_api.html`](https://matplotlib.org/stable/api/animation_api.html)）。

动画模块包含 `FuncAnimation` 类，它通过重复调用函数来制作动画。`ArtistAnimation` 类则使用一组固定的 `Artist` 对象（如预先计算好的图像列表）来制作动画。一般来说，`FuncAnimation` 更简单易用且更高效。我们这里不介绍 `ArtistAnimation`。

### 使用 for 循环制作动画

也许制作动画最简单的方法是使用 `for` 循环。让我们用第 545 页"使用子图"中的正弦波示例来尝试一下。在控制台中输入以下代码，第一行后按 `CTRL-ENTER`，最后一行后按 `ENTER`：

```
In [48]: import numpy as np
    ...: import matplotlib.pyplot as plt
 ➊ ...: import time 
       ...: %matplotlib qt
    ...: 
    ...: t = np.arange(-12.5, 12.5, 0.1)
    ...: amplitude = np.sin(t)
    ...: 
    ...: fig, ax = plt.subplots()
 ➋ ...: line, = ax.plot(t, amplitude)
    ...: for i in range(30):
    ...:     updated_amp = np.sin(t + i)
 ➌ ...:    line.set_ydata(updated_amp) 
    ...:     fig.canvas.draw()
    ...:     fig.canvas.flush_events()
    ...:     time.sleep(0.1)
```

首先像往常一样导入 NumPy 和 Matplotlib，但这次要添加标准库的 `time` 模块 ➊。`time.sleep()` 方法将让我们控制动画的速度。

我们将在外部 Qt 窗口中显示动画，因此调用 `%matplotlib qt` 魔法命令。如果你在 Jupyter Notebook 中工作，可以使用 `%matplotlib notebook` 命令在笔记本内显示动画。

接下来，重现之前的 `t`（时间）和振幅数据，然后赋值 `fig` 和 `ax` 变量。要使用 `for` 循环制作动画，需要在每次循环迭代前更新显示的数据。由于我们绘制的是线条，将 `line` 变量赋值给绘图 ➋。注意 `line` 后面的逗号，这表示这是一个元组解包过程。

启动一个运行 30 次的 `for` 循环。每次循环时，通过将循环编号 (`i`) 加到 y 数据上，使用方程 `np.sin(t + i)` 将时间序列移动一秒。将结果赋值给 `updated_amp` 变量。要在绘图前更新 `line` 对象，调用其 `set_ydata()` 方法并传入 `updated_amp` 变量 ➌。

要更新已更改但未自动重绘的 `Figure` 对象，调用 `canvas.draw()`。随后使用 `canvas_flush_events()` 方法，该方法会清除绘图，以便下一次迭代可以从空白屏幕开始。

最后调用 `time.sleep()` 方法并传入 `0.1`。这是暂停程序执行的秒数。可以随意调整这个数字以观察对动画效果的影响；数字越大，动画越慢。

要运行动画，在控制台中按 `ENTER`；在 Jupyter Notebook 中，按 `CTRL-ENTER`。要返回内联绘图，记得使用 `%matplotlib inline` 魔法命令。

你也可以使用 pyplot 方法来实现这种实时动画。以下是一个示例，我们通过添加用二次方程计算的新点来持续更新散点图。在 Qt 控制台或 Spyder 文本编辑器中运行：

```
In [49]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: %matplotlib qt
    ...: 
    ...: x = 0
    ...: for i in range(30):
    ...:     x = x + 1
    ...:     y = x**2
    ...:     plt.scatter(x, y)
    ...:     plt.title("Quadratic Function")
    ...:     plt.xlabel("x")
    ...:     plt.ylabel("x-squared")
    ...:     plt.pause(0.1)
```

注意这里使用 `plt.pause()` 代替 `time.sleep()`。`plt.pause()` 方法以秒为参数，并在此时间间隔内运行 GUI 事件循环。活动图形将在暂停前更新并显示，GUI 事件循环（如果有的话）将在暂停期间运行。

动画运行时，x 轴和 y 轴会自动调整以适应不断扩展的绘图范围。动画完成后，你应该会看到类似图 19-25 所示的图形。

![Image](img/19fig25.jpg)

*图 19-25：完成的 pyplot 动画*

对于复杂的动画，Matplotlib 文档建议使用 `matplotlib.animation` 模块而不是 `for` 循环。我们将在下一节介绍这种技术。

### 使用 FuncAnimation 类制作动画

`FuncAnimation` 类通过重复调用函数来制作动画。与上一节使用的 `for` 循环方法相比，它提供了一种更正式、更灵活的方法。

让我们使用面向对象的风格在同一绘图中制作两条线的动画。在控制台或 Jupyter Notebook 中输入以下内容（如果使用 Notebook，将 `%matplotlib qt` 魔法命令替换为 `%matplotlib notebook`）：

```
In [50]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: from matplotlib.animation import ➊ FuncAnimation
    ...: %matplotlib qt
    ...: 
    ...: x = np.arange(-6, 6, 0.02)
    ...: y = np.sin(2 * x) / x
 ➋ ...: scaler = np.arange(1, 10, 0.1) 
    ...:  
    ...: fig, ax = plt.subplots()
    ...: line1 = ax.plot(x, y, color='k', lw=2) ➌[0]
    ...: line2 = ax.plot(x, y, color='r', ls='--')[0]
    ...: 
    ...: def animate(frame):
    ...:     line1.set_ydata(y / frame)
    ...:     line2.set_ydata(y / frame * -0.2)
    ...: 
    ...: animated = FuncAnimation(fig, animate, frames=scaler, interval=20)
```

从 `matplotlib.animation` 模块导入 `FuncAnimation` ➊。接下来，使用 NumPy 生成一些绘图数据。`scaler` 数组将让你改变 x 和 y 数据，在动画运行时提供新的内容来显示 ➋。

设置 `fig` 和 `ax` 对象，然后为每条线绘制图形，将第一条线的颜色设置为黑色，第二条设置为红色。同时将第一条线的线宽设置为 2，第二条线的线型设置为虚线。

对于两条线，在绘图代码末尾添加零索引 `[0]` ➌。`plot` 命令返回一个线条对象的序列，我们只想要序列中的第一个项目。这代表了上一节中用于正弦波动画的元组解包方法（`line, = ax.plot(t, amplitude)`）的替代方案。

现在需要定义一个函数来更新数据以创建动画的每一帧。我们将这个函数命名为 `animate`，参数名为 `frame`。此参数的实参将是标量数组，它将由 `FuncAnimation()` 类中的 `frames` 参数传递。

对每条线使用 `set_ydata()` 方法，传入 y 数据除以 `scaler` 数组的结果。对于第二条线，将 `scaler` 乘以一个负标量，使 `line2` 看起来与 `line1` 不同。

要完成代码，调用 `FuncAnimation()` 并传入将在其上绘图的 `Figure` 对象（`fig`）、用户定义的函数（`animate`），以及 `frames` 和 `interval` 参数。`frames` 参数表示传递给用户定义函数的动画每一帧的数据来源。它可以是可迭代对象、整数、生成器函数或 `None`。`interval` 参数设置帧之间的延迟时间，单位为毫秒。增大这个数字会减慢动画速度。

**注意**


 
 *你可以直接将标量 NumPy 数组赋值给 `frames` 参数，如下所示：`FuncAnimation(fig, animate, frames=np.arange(1, 10, 0.1), interval=20)`。虽然这样就不需要标量变量了，但代码的可读性可能会降低。*

在控制台中按 `ENTER` 键，或在 Jupyter Notebook 中按 `CTRL-ENTER` 键运行代码。你应该会看到两个动态折线图，如图 19-26 所示。要停止动画，请点击绘图窗口右上角的 `Close` 按钮。另外，在调用 `FuncAnimation()` 时，设置 `repeat=False` 可以在单次运行后停止动画。

![Image](img/19fig26.jpg)

*图 19-26：函数式动画的屏幕截图*

`FuncAnimation()` 中一个值得一提的可选参数是 `fargs`。它是*函数参数（functional arguments）*的缩写，当你的用户自定义函数需要多个参数时使用。第一个参数始终预留给 `FuncAnimation()` 中的 `frames` 参数，但你可以将后续参数（即 `frames` 之后的参数）作为有序元组传递，如下所示：

```
 ...: ani = FuncAnimation(fig, func, frames=param1,fargs=(param2, param3))
```

最后，要将动画保存为 `.gif` 格式，请使用 `save()` 方法，并可选择指定每秒帧数（`fps`）和每英寸点数（`dpi`）参数，如下所示：

```
 ...: animated.save('animation.gif', fps=20, dpi=150)
```

其他支持的文件格式包括 `.avi`、`.mp4`、`.mov`，其他保存选项还包括 `to_html5_video()` 和 `to_jshtml()` 方法。要了解更多关于 `FuncAnimation` 的方法和参数，请访问 *[`matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html`](https://matplotlib.org/stable/api/_as_gen/matplotlib.animation.FuncAnimation.html)*。

## 设置绘图样式

到目前为止，你都是通过在绘图时传递新值来更改绘图的默认设置，例如线宽或标记颜色。但是，如果你想*同时*为多个绘图设置这些值，使所有线条都显示为黑色呢？或者，你想按定义的顺序*循环*使用一组颜色？

有一种方法是在运行时设置参数，使用 `RcParams` 类的实例。这个类的名称代表*运行时配置参数（runtime configuration parameters）*，你可以在 notebook、脚本、Substitute 或控制台中通过 pyplot 方式或面向对象风格来运行它。它将设置存储在 `matplotlib.rcParams` 变量中，这是一个类似字典的对象。

可配置的参数列表非常长，你可以通过多种方式查看。要查看有效参数列表，请访问 *[`matplotlib.org/stable/api/matplotlib_configuration_api.html?highlight=rcparams/`](https://matplotlib.org/stable/api/matplotlib_configuration_api.html?highlight=rcparams/)*。要查看有关参数的更多详细信息，请运行 `import matplotlib as mpl`，然后运行 `print(mpl.matplotlib_fname())`。这将显示你计算机上 `matplotlibrc` 文件的路径，然后你可以打开并查看该文件。

### 更改运行时配置参数

让我们来看一个 pyplot 示例，在其中我们标准化图形大小，将所有绘制的线条设为黑色，并循环使用两种不同的线条样式。这意味着第一条绘制的线条将始终具有某种一致的样式，而第二条绘制的线条将具有另一种一致的样式。在控制台中输入以下内容：

```
In [51]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: import matplotlib as mpl
    ...: from cycler import cycler
    ...: %matplotlib inline
    ...:
```

请注意，这里我们将 Matplotlib 导入为 `mpl`。以这种方式导入 Matplotlib 可以让我们访问比单独使用 pyplot 模块更多的功能。我们还导入了 `cycler`。`Cycler` 类允许我们指定在绘制多数据图时要循环使用的颜色和其他样式属性。你可以在 *[`matplotlib.org/stable/tutorials/intermediate/color_cycle.html`](https://matplotlib.org/stable/tutorials/intermediate/color_cycle.html)* 上阅读相关内容。

要访问 `rcParams` 中的属性，请将其视为字典键。你可以通过输入 `mpl.rcParams.keys()` 或访问上一节中列出的来源来找到有效的参数名称。在接下来的三行中，我们设置图形大小、线条颜色和线条样式：

```
 ...: mpl.rcParams['figure.figsize'] = (5, 4)
    ...: mpl.rcParams['lines.color'] = 'black'
    ...: mpl.rcParams['axes.prop_cycle'] = cycler('linestyle', ['-', ':'])
    ...:
```

**注意**

*你也可以通过 pyplot 设置参数，使用类似 `plt.rcParams['lines.color'] = 'black'` 的语法。*

要循环使用线条样式，请使用 `axes.prop_cycle` 键，然后向 `cycler` 工厂函数传递参数（`'linestyle'`）和样式列表（实线和虚线）。这些默认值现在已针对当前会话中你将进行的所有绘图重新设置。

最后，生成一些数据并绘制：

```
 ...: x = np.arange(0, 15, 0.1)
    ...: y = np.sin(x)
    ...: 
    ...: plt.plot(x, y)
    ...: plt.plot(x + 1, y - 2);
```

通常，这段代码会生成一个包含两条实线的绘图，一条蓝色，一条橙色。然而，现在你会得到两条黑色线条，通过不同的线条样式来区分（图 19-27）。

![Image](img/19fig27.jpg)

*图 19-27：使用全局图形大小、线条颜色和线条样式参数构建的绘图*

请注意，如果你在前面的绘图中绘制*三条*线，第三条线将循环回使用实线样式，这样你就会有一条虚线和两条实线。如果你想要三种不同的样式，就需要将额外的样式添加到 `cycler` 中。

为了方便起见，Matplotlib 提供了函数，可以使用关键字参数同时修改单个组中的多个设置。以下是一个示例，使用前面的绘图数据，我们首先重置 Matplotlib 的"出厂默认设置"：

```
In [52]: mpl.rcParams.update(mpl.rcParamsDefault)
    ...:
```

现在，让我们使用 `rc()` 便捷函数将默认线宽更改为 5，线条样式更改为点划线：

```
In [53]: mpl.rc('lines', lw=5, ls='-.')
    ...: plt.plot(x, y);
```

这将生成图 19-28 所示的绘图。

![Image](img/19fig28.jpg)

*图 19-28：使用便捷函数设置的新绘图参数*

如果你只想在特定的代码块中使用某种样式，style 包提供了一个上下文管理器，用于将更改限制在特定范围内。有关更多信息，请参阅 *[`matplotlib.org/stable/tutorials/introductory/customizing.html`](https://matplotlib.org/stable/tutorials/introductory/customizing.html)* 中的"Temporary Styling"。

### 创建和使用样式文件

你可以将 Matplotlib 默认样式的更改保存到文件中。这样可以让你为报告或演示标准化绘图，并在项目团队内共享自定义设置。它还通过允许你预设某些绘图参数并将其封装在外部文件中来减少代码冗余和复杂性。

让我们创建一个简单的样式文件，为绘图设置一些标准，例如图形大小和分辨率、背景网格的使用，以及标题、轴标签和刻度标签的字体和大小。在 Spyder 文本编辑器或任何文本编辑器中，输入以下内容：

```
#### scientific_style.mplstyle

figure.figsize:    4, 3  # width & height in inches
figure.dpi:        200   # dots per inch
axes.grid:         True
font.family:       Times New Roman
axes.titlesize:    24
axes.labelsize:    20
xtick.labelsize:   16
ytick.labelsize:   16
```

**注意**

*有关创建样式文件的指导，请使用前面提到的计算机上的 `matplotlibrc` 文件。你也可以在 [`matplotlib.org/stable/tutorials/introductory/customizing.html`](https://matplotlib.org/stable/tutorials/introductory/customizing.html) 找到副本。*


 
为了让 Matplotlib 轻松找到此文件，你需要将其保存在特定位置。首先，通过在控制台中输入以下内容来找到 `matplotlibrc` 文件的位置：

```
In [54]: import matplotlib as mpl

In [55]: mpl.matplotlib_fname()
Out[55]: 'C:\\Users\\hanna\\anaconda3\\lib\\site-packages\\matplotlib\\mpl-
data\\matplotlibrc'
```

这会显示 `mpl-data` 文件夹的路径，其中包含 `matplotlibrc` 文件以及名为 `stylelib` 的文件夹等。将你的样式文件保存到 `stylelib` 文件夹中，命名为 `scientific_style.mplstyle`（替换掉 `.txt` 扩展名）。

**注意**

*如果 Matplotlib 之后找不到此文件，你可能需要重启内核。在控制台中，点击 `Kernel` ▸ `Restart Current Kernel`。在 Jupyter Notebook 中，点击 `Kernel` ▸ `Restart`。*

现在，让我们使用此文件来创建标准化图表。导入 pyplot 后，使用其 `style.use()` 方法加载样式文件，*不带* 文件扩展名：

```
In [56]: import matplotlib.pyplot as plt

In [57]: plt.style.use('scientific_style')
```

接下来，使用面向对象风格生成一个空图表。你应该会看到类似 图 19-29 的图表。

```
In [58]: fig, ax = plt.subplots()
    ...: ax.set_title('Standardized Title')
    ...: ax.set_xlabel('Standardized X-labels')
    ...: ax.set_ylabel('Standardized Y-labels');
```

![Image](img/19fig29.jpg)

*图 19-29：由样式文件生成的空标准化图表*

保存样式文件时，你可能已经注意到 `stylelib` 文件夹中充满了预先存在的 `mplstyle` 文件。这些文件创建了许多不同的图表格式，你可以浏览它们以获取如何编写自己样式文件的线索。在下一节中，我们将使用其中一个文件来覆盖 Matplotlib 的某些默认值。

### 应用样式表

除了让你自定义自己的图表外，Matplotlib 还提供了预定义的*样式表*，你可以使用 `style.use()` 导入它们。样式表看起来与 `matplotlibrc` 文件相同，但在一个样式表中，你只能设置与图表实际样式相关的 rcParams。这使得样式表可以在不同机器之间移植，因为无需担心未安装的依赖项。只有少数 rcParams 无法重置，你可以在 *[`matplotlib.org/stable/api/style_api.html#matplotlib.style.use/`](https://matplotlib.org/stable/api/style_api.html#matplotlib.style.use/)* 查看这些参数的列表。

你可以在 *[`matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html`](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.html)* 查看可用样式表的示例。这些示例以缩略图条的形式呈现，如 图 19-30 所示。其中一些样式表模拟了 seaborn 和 ggplot 等流行的绘图库。

![Image](img/19fig30.jpg)

*图 19-30：灰度样式表示例*

**注意**

*需要了解的一个重要样式表是 `seaborn-colorblind` 样式表。该样式表使用"色盲安全"颜色，专为 5% 到 10% 的色盲人群设计。*

让我们尝试使用 Matplotlib 自带的灰度样式表绘制散点图。首先，在控制台或 Jupyter Notebook 中，导入 NumPy 和 Matplotlib，然后调用灰度文件：

```
In [59]: import numpy as np
    ...: import matplotlib.pyplot as plt
    ...: 
    ...: plt.style.use('grayscale')
    ...:
```

现在，生成一些虚拟数据来制作两个不同的点云：

```
 ...: x = np.arange(0, 20, 0.1)
    ...: noise = np.random.uniform(0, 10, len(x))
    ...: y = x + (noise * x**2)
    ...: y2 = x + (noise * x**3)
    ...:
```

最后，使用 pyplot 方法设置并执行绘图。两个轴都使用对数刻度。

```
 ...: plt.title('Grayscale Style Scatterplot')
    ...: plt.xlabel('Log X')
    ...: plt.ylabel('Log Y')
    ...: plt.loglog()
 ➊ ...: plt.scatter(x, y2, alpha=0.4, label='X Cubed') 
    ...: plt.scatter(x, y, marker='+', label='X Squared')
    ...: plt.legend(loc=(1.01, 0.7));
```

你应该会看到类似 图 19-31 的图表。由于使用了随机生成的数据，点的位置可能有所不同。

![Image](img/19fig31.jpg)

*图 19-31：使用灰度样式表制作的散点图*

注意在调用 `plt.scatter()` ➊ 时使用了 `alpha` 关键字。`alpha` 属性控制不透明度，让你可以调节线条或标记的透明度。值为 1 时完全不透明。

让一个数据集略微透明有助于解决*过度叠加*问题，即一个数据集的标记绘制在另一个数据集的标记之上，遮挡了被叠加的标记。半透明的标记在相互堆叠时也会变得更暗，让你可以可视化数据密度（如 图 19-31 中较黑的圆圈）。

**注意**

*要控制标记的绘制顺序，在调用 `plt.scatter()` 时使用 `zorder` 参数（如 `zorder=2`）。`zorder` 值较高的 Artist 会绘制在值较低的之上。*

回到我们的样式表：如果你打开 `grayscale.mplstyle`，会发现它看起来很像我们在第 576 页"创建和使用样式文件"中制作的 `scientific_style.mplstyle` 文件。因此，如果现有样式表不太适合你的需求，你随时可以复制该文件，编辑它，然后将其保存为新的样式表！

**测试你的知识**

6. 判断正误：操作脊柱的能力是 pyplot 方法的优势。

7. 为 图 19-14 中的显示添加摘要标题"火星针铁矿、赤铁矿和黄钾铁矾分布"。使用你喜欢的任何绘图方法。

8. 使用以下代码生成三个数据集用于绘图：`np.random.normal(0, 1, 50).cumsum()`。生成一行三个子图，并使用 `for` 循环为每个子图填充不同的数据集。为每个子图设置独特的标题，并使用黑色十字绘制数据。

9. 使用 `np.random.rand(4, 4)` 生成一个随机数据的二维 NumPy 数组。然后，使用 `heat = ax.imshow(data)` 绘制热图。使用 `for` 循环和 30 的范围为热图添加动画效果。

10. 使用公式 `velocity = 9.81 * time` 计算下落物体的速度。让物体下落 15 秒，每秒在一个图表中发布其位置和速度，每个量使用不同的 y 轴。

## 小结

本章的目标是介绍功能强大的 Matplotlib 绘图库，并（希望）解决其一些更令人沮丧的方面。一个主要的困惑来源是绘图有两个主要接口；为了一致性，你应该选择其中一个并坚持使用。

pyplot 方法使用隐式的、"当前活动的" `Figure` 和 `Axes` 对象，其中 `Figure` 是空白画布，`Axes` 包含线条、图例、标题等绘图元素。为了简化绘图，pyplot 在后台创建这些对象。

pyplot 方法在交互式使用 Matplotlib 和编写小型脚本时效果很好，但在构建更大的应用程序时，更推荐使用面向对象风格。显式地将 `Figure` 和 `Axes` 对象赋值给变量将帮助你跟踪多个图表，并确保生成它们的代码尽可能清晰。你还将对特定绘图元素有更多控制。

对于比 pyplot 方法更简单、更自动化的绘图，你可以使用 seaborn 包，它是 Matplotlib 的封装。此外，pandas 数据分析包也封装了 Matplotlib，以实现更简单（尽管不够精细）的绘图。第 16 章 概述了 seaborn 和 pandas 绘图，我们将在下一章再次介绍它们。


 
如需进一步学习并掌握 Matplotlib 的高级功能，请访问官方网站（[`matplotlib.org/`](https://matplotlib.org/)）和 Real Python（[`realpython.com/python-matplotlib-guide/`](https://realpython.com/python-matplotlib-guide/)）上的教程和用户指南。你还可以在 [`matplotlib.org/cheatsheets/`](https://matplotlib.org/cheatsheets/) 找到实用的速查表。

## 20. PANDAS、SEABORN 和 SCIKIT-LEARN

![image](img/common.jpg)

科学研究中常见的做法是评估数据并利用其生成预测模型。在本章中，我们将使用 Python 最受欢迎的三个开源库来解决一个动物学分类问题。通过这种动手实践、基于项目的方法，我们将展示这些库之间的功能协同作用，并演示使用 Python 进行科学研究的具体过程。

对于数据加载、分析和处理，我们将使用 `pandas` 包（[`pandas.pydata.org/`](https://pandas.pydata.org/)）。`pandas` 构建于 `NumPy` 和 `Matplotlib` 之上，底层采用基于数组的计算，但语法更为简洁，使编码和绘图更快速、更简单且更不易出错。与原生 Python 不同，`pandas` 能够智能读取表格文本文件数据，识别列、行、标题等。而且与其底层基础 `NumPy` 不同，`pandas` 可以处理文本与数字混合的异构数据类型。

我们还将使用 `seaborn` 库（[`seaborn.pydata.org/`](https://seaborn.pydata.org/)），它封装了 `Matplotlib` 以生成更美观、更易用的可视化效果。它在 `Matplotlib` 高度可定制但冗长的语法与 `pandas` 极简风格之间取得了良好的平衡。更棒的是，`seaborn` 与 `pandas` 紧密集成，可实现无缝绘图和高效的数据探索。

最后，`scikit-learn` 库（[`scikit-learn.org/`](https://scikit-learn.org/)）是 Python 最主要的多用途机器学习工具包。它提供了分类、回归、聚类、降维、预处理和模型选择等算法。

在后续章节中，你将把这些库应用于一个真实问题，观察它们如何协同工作。但由于其规模庞大、范围广泛，我们无法深入研究。关于每个库的专著都已问世，韦斯·麦金尼（Wes McKinney）的 *Python for Data Analysis* 第二版中，仅 `pandas` 的概述性介绍就用了不少于 270 页！

如果你想获得完整的了解，我在本章末尾的"总结"部分列出了一些额外资源。你也可以在前面引用的官方网站中找到有用的教程和示例。

## pandas Series 和 DataFrame 简介

`pandas` 库包含专为处理常见数据源（如 Excel 电子表格和 SQL 关系数据库）而设计的数据结构。它的两个主要数据结构是 `series` 和 `DataFrame`。其他库（如 `seaborn`）被设计为与这些数据结构良好集成并提供额外功能，使 `pandas` 成为任何数据科学项目的绝佳基础。

### Series 数据结构

`series` 是一种一维标记数组，可以容纳任何类型的数据，如整数、浮点数 smells、字符串等。由于 `pandas` 基于 `NumPy`，`series` 对象基本上由两个相关联的数组组成。一个数组包含数据点的值，可以具有任何 `NumPy` 数据类型。另一个数组包含每个数据点的标签，称为 `indexes`（表 20-1）。

**表 20-1：** Series 对象

| **Index** | **Value** |
| --- | --- |
| 0 | 42 |
| 1 | 549 |
| 2 | ' Steve ' |
| 3 | –66.6 |

与 Python 列表项的索引不同，`series` 中的索引不必是整数。在 表 20-2 中，索引是元素名称，值是它们的原子序数。

**表 20-2：** 具有有意义索引的 Series 对象

| **Index** | **Value** |
| --- | --- |
| Silicon | 14 |
| Sodium | 11 |
| Argon | 18 |
| Cobalt | 27 |

`series` 的行为非常类似于 Python 字典，因为索引代表键。因此，它在许多上下文中可以替代字典。另一个有用的特性是，即使标签顺序不同，不同的 `series` 在进行算术运算时也会按索引标签对齐。

与列表或 `NumPy` 数组一样，你可以通过指定索引来切片 `series` 或选择单个元素。你可以用多种方式操作 `series`，例如过滤、执行数学运算以及与其他 `series` 合并。要查看 `series` 对象的众多属性和方法，请访问 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html)。

### DataFrame 数据结构

`DataFrame` 是一种更复杂的二维结构。它是使用表格结构组织的对象集合，类似于电子表格，包含列、行和数据（表 20-3）。你可以将其视为带有两个索引数组的有序列集合。每一列代表一个 `pandas` `series`。

**表 20-3：** DataFrame 对象

| **Columns** |
| --- |
| **Index** | **Country** | **State** | **County** | **Population** |
| --- | --- | --- | --- | --- |
| 0 | USA | Alabama | Autauga | 54,571 |
| 1 | USA | Alabama | Baldwin | 182,265 |
| 2 | USA | Alabama | Barbour | 27,457 |
| 3 | USA | Alabama | Bibb | 22,915 |

第一个索引用于行，其作用与 `series` 中的索引数组非常相似。第二个索引跟踪标签的 `series`，每个标签代表一个列标题。`DataFrame` 也类似于字典；列名构成键，每列中的数据 `series` 构成值。与 `series` 一样，`DataFrame` 也有许多属性和方法。有关更多信息，请参见 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html)。

通过将索引对象和标签集成到其结构中，你可以轻松操作 `DataFrame`。我们将在处理分类问题时了解其中一些功能。你也可以通过访问 [`pandas.pydata.org/docs/user_guide/10min.html`](https://pandas.pydata.org/docs/user_guide/10min.html) 上的"10 Minutes to pandas"教程来快速掌握基础知识。

## Palmer Penguins 项目

*Palmer Penguins 数据集*包含对帕尔默群岛（Palmer Archipelago）三个岛屿上南极企鹅的 342 次观测（图 20-1）。该数据集通过 *Palmer Station Antarctica LTER*（[`pallter.marine.rutgers.edu/`](https://pallter.marine.rutgers.edu/)）提供。

![Image](img/20fig01.jpg)

*图 20-1：南极洲帕尔默群岛中 Dream、Torgersen 和 Biscoe 岛的位置*

研究中采样了三种不同的企鹅。按体型从大到小排列，分别是 Gentoo、Chinstrap 和 Adélie（图 20-2）。

![Image](img/20fig02.jpg)

*图 20-2：Palmer Penguins 数据集中的三种企鹅，由 Charles Joseph Hullmandel 绘制（由 Wikimedia Commons 提供）*

本项目的目标是生成一个模型，根据鳍状肢长度和体重等形态特征组合来预测企鹅的物种。在机器学习中，这被认为是一个*分类*问题。我们将使用 `pandas` 加载、探索、验证和清理数据，使用 `seaborn` 绘制数据，并使用 `scikit-learn` 生成预测模型。

### 项目大纲

像这样的数据科学项目遵循一系列逻辑步骤，如下所列：


 
 1.  界定问题（这是最重要的一步）。
2.  收集原始数据并搭建项目。
3.  处理数据（通过清洗、合并、填充、降维等方式）。
4.  探索数据。
5.  进行深入分析，开发模型和算法。
6.  应用模型并展示项目成果。

Jupyter Notebook 非常适合这一流程，因为它可以按顺序处理所有步骤，而且基本上具有自文档化特性。它还可以转换为幻灯片用于演示（详见第 5 章）。

### 搭建项目

对于本项目，我们将在专用项目文件夹中使用 Jupyter Notebook。我们将采用简单方法安装 Notebook 以及科学计算和绘图库，也就是说，直接在项目文件夹内的 conda 环境中进行安装（详见第 5 章）。通常情况下，当你需要使用`特定`且`持久`版本的库或应用程序时，会采用这种简单方法。我们在这里使用它是为了练习，因为之前我们一直专注于模块化方法，即在 `base` 环境中安装 Notebook。

首先，在用户目录下创建一个名为 `penguins` 的文件夹。虽然你可以通过 Anaconda Navigator 来完成这一步，但命令行更为简洁，因此我们将继续使用命令行。

要创建项目的目录，请打开 Anaconda Prompt（Windows）或终端（macOS 或 Linux），然后输入以下内容（使用你自己的目录路径）：

```
mkdir C:\Users\hanna\penguins
mkdir C:\Users\hanna\penguins\notebooks
```

这会创建一个 `penguins` 目录，其中包含一个 `notebooks` 子目录。接下来，在项目目录下创建一个名为 `penguins_env` 的 conda 环境，激活它，并安装我们将要使用的库（在需要的地方替换为你自己的路径）：

```
conda create --prefix C:\Users\hanna\penguins\penguins_env
conda activate C:\Users\hanna\penguins\penguins_env
conda install python notebook pandas seaborn 
conda install -c conda-forge scikit-learn
```

现在，你已经为项目创建了一个 conda 环境，其中包含 notebook、pandas、python、scikit-learn 和 seaborn 包。请记住第 2 章中的内容，这个环境是隔离的，无法"看到"系统中的其他包，例如 `base` 环境中的包。

此时，你的 `penguins_env` 应该已经激活，你的项目目录结构应该如图 20-3 所示。我们将直接从 seaborn 加载数据集，因此不需要 `data` 文件夹。

![Image](img/20fig03.jpg)

*图 20-3：企鹅项目的目录结构*

要为项目创建笔记本，首先使用 Anaconda Prompt 或终端导航到 `notebooks` 文件夹：

```
cd C:\Users\hanna\penguins\notebooks
```

要启动 Notebook，请输入以下内容：

```
jupyter notebook
```

现在你应该能在浏览器中看到 Jupyter 仪表盘。点击 `New` 按钮，选择 `Python[conda env:penguins_env]` 来创建一个新的笔记本。一个新的笔记本应该会出现在你的浏览器中。点击 `Untitled`，将其命名为 `penguins_project`，然后点击 `Save` 按钮。准备就绪！

**注意**

*如果将来你想通过 Anaconda Navigator 打开该笔记本，请启动 Navigator，使用 Environments 选项卡激活 `penguins_env`，然后点击 Jupyter Notebook 磁贴上的 Launch 按钮。这将打开仪表盘，你可以在其中导航到笔记本文件夹并启动 `penguins_project.ipynb`。如果你想在 JupyterLab 中使用 Notebook，请参阅第 6 章中关于安装 JupyterLab 和启动 Notebook 的说明。*

### 导入包并设置显示

在第一个笔记本单元格中，导入 Matplotlib、seaborn 和 pandas。输入以下代码，然后使用 `SHIFT-ENTER` 执行，它会自动将你移动到一个新的空白单元格：

```
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# Enable multiple outputs per cell:
%config InteractiveShell.ast_node_interactivity = 'all'

# Set plotting styles
sns.set_style('whitegrid')
sns.set_palette(['black', 'red', 'grey'])
```

**注意**

*通常情况下，我们会在这里执行所有导入，但为了叙述的需要，我们将在稍后导入 scikit-learn 组件，以便在应用它们之前进行讨论。*

默认情况下，Notebook 每个单元格只显示一个输出。`%config` 魔法命令会覆盖这一设置，允许我们在单个输出单元格中看到多个输出，例如数据表格和条形图。

默认的 seaborn 调色板无疑是美丽的（参见 *[`seaborn.pydata.org/tutorial/function_overview.html`](http://seaborn.pydata.org/tutorial/function_overview.html)*），但在黑白印刷的书籍中，它的魅力会有所减弱。作为折中，我们将使用 `whitegrid` 样式表，并将调色板重置为黑色、红色和灰色，分别对应数据集中的三种企鹅物种。

### 加载数据集

Seaborn 自带了一些练习数据集，在安装过程中会自动下载。这些都是逗号分隔值（`.csv`）文件，存储在 *[`github.com/mwaskom/seaborn-data/`](https://github.com/mwaskom/seaborn-data/)* 仓库中。如果你需要获取数据集名称，可以在笔记本或控制台中运行 `sns.get_dataset_names()` 来检索（当然，需要先导入 seaborn）。

作为数据分析工具，pandas 可以读写存储在多种媒介中的数据，例如文件和数据库（表 20-4）。示例语法为 `df = pd.read_excel('filename.xlsx')` 和 `df.to_excel('filename.xlsx')`，其中 `df` 代表 `DataFrame`。更多选项请访问 *[`pandas.pydata.org/docs/reference/io.html`](https://pandas.pydata.org/docs/reference/io.html)*。

除了表 20-4 中的方法外，`read_table()` 方法可以读取表格数据，例如文本（`.txt`）文件，其中的值由空格或制表符分隔。Python 通常可以检测到使用的分隔符，但你也可以将其作为参数传递，例如，使用 `sep='\t'` 表示制表符。

**表 20-4：** 常用的 pandas I/O 方法

| `输入（读取器）` | `输出（写入器）` |
| --- | --- |
| `read_csv()` | `to_csv()` |
| `read_excel()` | `to_excel()` |
| `read_hdf()` | `to_hdf()` |
| `read_sql()` | `to_sql()` |
| `read_json()` | `to_json()` |
| `read_html()` | `to_html()` |
| `read_stata()` | `to_stata()` |
| `read_clipboard()` | `to_clipboard()` |
| `read_pickle()` | `to_pickle()` |

除了加载外部数据源，你还可以从多种不同类型的输入创建 DataFrame。这些包括二维 ndarray、列表的列表或元组、字典列表或 Series、现有的 DataFrame 等等。

尽管有这么多选择，我们将使用 seaborn 的 `load_dataset()` 方法来加载企鹅数据集。这个专门的方法从 seaborn 仓库中读取 CSV 格式的数据集，并返回一个 pandas DataFrame 对象。在新的单元格中输入以下内容，然后按 `SHIFT-ENTER`：

```
# Load penguins dataset:
df = sns.load_dataset('penguins')
```

**注意**

*在这个笔记本中，我使用简单的注释，例如 `# Load penguins dataset`，作为单元格标题。要制作适当的标题，你可以在每个代码单元格之前添加一个 Markdown 单元格，如第 5 章所述。*

在前面的代码中，我们将 DataFrame 赋值给了一个名为 `df` 的变量。这很方便，因为名称反映了数据类型。当然，你也可以使用其他名称，例如 `penguins_df`。

### 显示 DataFrame 并重命名列

加载数据后，你首先要做的就是查看它。对于像企鹅这样的较大数据集，pandas 默认会显示 DataFrame 的顶部一部分和底部一部分。要查看示例，请输入以下内容，然后按 `CTRL-ENTER` 执行单元格而不离开它：

```
# View dataframe head and tail:
df
```


 
要在可滚动的输出单元格中查看整个 DataFrame，请将此命令放在单元格顶部并重新运行：`pd.set_option('display.max_rows', None)`。

调用 DataFrame 会显示所有列以及前五行和后五行（图 20-4）。在可能的情况下，列名应该具有描述性且简短。然而，这并非总是可行，因此让我们练习更改列标题。

![Image](img/20fig04.jpg)

*图 20-4：DataFrame 的头部和尾部显示*

在同一单元格中，添加以下代码将 `sex` 标题重命名为 `gender`。`inplace` 参数告诉 pandas 修改当前 DataFrame 而不是返回副本。按 `CTRL-SHIFT` 执行代码并移动到新的单元格。

```
# Rename sex column to 'gender' and verify change:
df.rename(columns={'sex': 'gender'}, inplace=True)
df.head()
```

`head()` 方法显示 DataFrame 中的前五行，如 图 20-5 所示。要查看更多行，只需将想要查看的行数作为参数传递给它。

![Image](img/20fig05.jpg)

*图 20-5：将 sex 列标题更改为 gender 后的 DataFrame 头部*

在 图 20-4 中，行数和列数包含在输出的底部。你可能立即注意到一个问题：有 344 行，但早些时候我提到数据集有 342 个观测值。这种差异可能是由于两种常见的数据集问题之一造成的：重复值或缺失值。

### 检查重复项

数据行意外重复并不罕见。这可能发生在数据集的初始创建过程中、后续编辑中，或数据传输和转换期间。你应该在开始分析之前删除这些冗余数据，因为它们会占用内存、降低处理速度，并由于重复值的过度加权而扭曲统计数据。

幸运的是，pandas 带有 `duplicated()` 方法用于查找重复行。在新的单元格中，输入以下内容，然后按 `CTRL-ENTER`：

```
# Check for duplicate rows:
duplicate_rows = df[df.duplicated(keep=False)]
print(f'Number of duplicate rows = {len(duplicate_rows)}')
```

你应该得到以下输出，因为没有重复行：

```
Number of duplicate rows = 0
```

如果数据集中存在任何重复项，我们可以 whip 可以使用 `drop_duplicates()` 方法删除它们，如下所示：

```
df.drop_duplicates(inplace=True)
```

你还可以跨特定列查找重复值。在当前单元格的底部，输入以下内容并按 `SHIFT-ENTER` 执行：

```
# Check for duplicates across specified columns:
df[df.duplicated(['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm', 'body_mass_g'])]
```

请注意，内部方括号定义了一个包含列名的 Python 列表，而外层方括号代表用于从 pandas DataFrame 中选择数据的"选择括号"。我们指定了七列中的四列，产生了 图 20-6 中的输出。

![Image](img/20fig06.jpg)

*图 20-6：在四个具有浮点数据类型的列中具有重复值的行*

正如你稍后将看到的，第 339 行是第 3 行的重复（对于指定的四列）。但尽管这里存在重复值，它们并不是我们需要当作重复项处理的那种类型。相反，它们代表*缺失值*，我们将在下一节中介绍。

## 处理缺失值

图 20-6 中的重复值由 *Not a Number* (`NaN`) 值表示。这是一个特殊的浮点值，被所有使用标准 IEEE 浮点表示的系统所识别。为了计算速度和方便，它作为 NumPy 和 pandas 的默认缺失值标记。`NaN` 和 Python 内置的 `None` 值本质上是可互换的。默认情况下，这些空值不包含在计算中。

### 查找缺失值

缺失数据值会降低统计功效，并在估计参数和进行预测时导致偏差。要查找企鹅 DataFrame 中的缺失值，在新的单元格中输入以下内容，然后按 `SHIFT-RETURN`：

```
# Find null values
df.isnull().sum()
df[df.isnull().any(axis=1)]
```

第一个方法对缺失值进行求和，并将结果显示为表格（图 20-7）。企鹅数据集缺少 11 个性别标注，总共缺少 8 个形态测量值。

![Image](img/20fig07.jpg)

*图 20-7：`df.isnull().sum()` 的输出*

第二个调用索引了*任何*列中存在缺失值的 DataFrame（而不是*所有*列）。请记住，pandas 构建在 NumPy 之上，因此 axis 1 指的是列，axis 0 指的是行。你应该得到 图 20-8 中描述的结果。

![Image](img/20fig08.jpg)

*图 20-8：包含缺失数据的所有 DataFrame 行*

### 填充和删除缺失值

在你尝试从数据集进行分析或构建模型之前，必须处理缺失值。尽管忽略这个问题是一种可能性，但更好的选择是么填充缺失值，要么完全删除（丢弃）它们。表 20-5 列出了执行此操作的方法。

**表 20-5：** 处理缺失数据的有用方法

| **方法** | **描述** |
| --- | --- |
| `dropna` | 根据参数，基于任何或所有值是否为空，删除包含缺失数据的行或列。 |
| `fillna` | 用常量或插值方法填充缺失值。参数包括 `ffill` 和 `bfill` 方法。 |
| `ffill` | "前向填充"，将最后一个有效观测值向前传播。 |
| `bfill` | "后向填充"，用指定的下一行或列的值替换缺失值。 |
| `isnull` | 返回指示缺失/NA 值的布尔值。 |
| `notnull` | 对 `isnull` 取反。 |

使用 `fillna()` 填充缺失值的选项包括用数据集中的均值、中位数或最频繁值替换它们，以免整体统计发生偏斜。例如，要使用列的均值，你可以使用以下语法（不要将其添加到你的项目代码中）：

```
df['col1'] = df['col1'].fillna(df['col1'].mean())
```

**注意**

*pandas 库试图模仿 R 编程语言，`fillna()` 方法中的 `na` 代表 R 中用于缺失数据的 NA（不可用）标记。*

当数据集较小且需要考虑每个观测值时，填充缺失数据非常重要。而且，如果众多列中只有一列缺少值，你可能不想"丢弃"该行中所有其他有用的数据。

由于我们有一个健壮的数据集，且无法轻易推断和替换缺失的性别数据，我们将*删除*包含缺失数据的行。在新的单元格中，输入以下内容，然后按 `SHIFT-ENTER`：

```
# Drop Null Values
df = df.dropna(how='any')
df.isnull().sum()
```

调用 `dropna()` 时使用赋值语句会导致当前 DataFrame (`df`) 被覆盖。这使得 DataFrame 可以随时间演变，但要注意，要擦除更改并将 DataFrame 恢复到之前的状态，你需要运行当前单元格上方的所有单元格。将 `how` 参数设置为 `any` 传递给 `dropna()` 意味着任何至少有一个缺失值的行都将被删除。

要检查结果，重新运行 `isnull()` 方法。你应该得到 图 20-9 中的输出。

![Image](img/20fig09.jpg)

*图 20-9：删除空值后的空值摘要*

DataFrame 不再包含缺失值。

### 重新索引

*重新索引*是指使数据符合给定轴上的一组特定标签的过程。在标签位置不存在数据的地方，将自动插入缺失值标记。


 
在上一节中删除包含空值的行时，我们也一并删除了这些行对应的索引。要查看结果，请在新单元格中运行以下代码，然后按 `SHIFT-ENTER`：

```
# Check index values after dropping rows.
df.head()
```

如图 20-10 所示，DataFrame 的索引（最左侧列）中存在一个缺口，因为包含空值的第 3 行已被删除。

![Image](img/20fig10.jpg)

*图 20-10：删除行会导致 DataFrame 索引缺失*

要恢复索引，请运行以下代码，然后使用 `SHIFT-ENTER` 执行单元格。

```
# After dropping nulls, reindex:
df.reset_index(drop=True, inplace=True)
df.head()
```

在 `reset_index()` 方法中，`drop=True` 表示旧索引不会作为新列保留在 DataFrame 中，因为没有必要保留该信息。`inplace=True` 参数表示该方法会直接修改当前 DataFrame，而不是返回一个副本。作为替代方案，你也可以简单地重新赋值 DataFrame，如下所示：

```
df = df.reset_index(drop=True).
```

调用 `head()` 方法后可以看到，索引现在已按连续顺序排列（图 20-11）。

![Image](img/20fig11.jpg)

*图 20-11：重新索引后的 DataFrame 头部*

Pandas 还包含其他几个重新索引的函数，例如 `reindex()` 和 `reindex_like()`。你可以在 *[`pandas.pydata.org/pandas-docs/stable/reference/frame.html`](https://pandas.pydata.org/pandas-docs/stable/reference/frame.html)* 找到这些函数以及其他 DataFrame 函数。有关缺失值的更多信息，请参阅 *[`pandas.pydata.org/docs/user_guide/missing_data.html`](https://pandas.pydata.org/docs/user_guide/missing_data.html)*。

## 探索数据集

至此，你已经通过检查重复项、删除缺失值和重新索引 DataFrame 完成了数据清洗。当然，仍然可能存在问题，例如不正确的数值（例如，企鹅体重为一百万克）。要发现并纠正这些问题，需要对数据集进行探索，而 pandas 和 seaborn 提供了多种方法来帮助你完成这一过程。这些方法还将帮助你理解数据集，从而制定实现项目目标的计划。

### 描述 DataFrame

让我们结合使用表格和图形来探索 DataFrame。首先，我们来看看数据类型和整体统计信息。在新单元格中输入以下内容，然后按 `SHIFT-ENTER`：

```
# Display datatypes and data statistics:
df.dtypes
df.describe(include='all')
```

这将产生图 20-12 所示的输出。

![Image](img/20fig12.jpg)

*图 20-12：`dtypes()` 和 `describe()` 方法的输出*

`describe()` 方法返回 DataFrame 的快速统计概览。向其传递 `all` 会生成*所有*列的统计摘要。如果省略 `include` 参数，则只会看到*数值*列的摘要。

表中出现的 `NaN` 值表示*不适用*的值，而非缺失值。例如，无法对 `species` 这样的分类特征取均值，因此结果表示为 `NaN`。

统计表并不能告诉你数据集中的每个值是否都有效，但它确实有助于界定情况的好坏程度。如果最小值、最大值和均值看起来合理，那么数据集可能是可靠的。

### 使用 countplot 统计观测值

数据表格虽然有用，但可能过于密集且难以解读。例如，数据是否偏向雄性或雌性企鹅？信息就在那里，但你必须费力才能提取出来。

在这种情况下，创建数据的可视化表示是有益的。seaborn 库提供了多种用于数据探索的统计图表类型（表 20-6）。你可以在 seaborn 图库（*[`seaborn.pydata.org/examples/index.html`](https://seaborn.pydata.org/examples/index.html)*）中查看这些图表的示例，并在 *[`seaborn.pydata.org/tutorial.html`](https://seaborn.pydata.org/tutorial.html)* 找到绘图教程。

**表 20-6：常用的 seaborn 绘图方法**

| 方法 | 描述 |
| --- | --- |
| `barplot()` | 用条形高度或长度与所表示数值成比例的条形图展示分类数据。 |
| `boxplot()` | 通过四分位数以图形方式展示数值数据的局部性、离散度和偏度。 |
| `countplot()` | 使用条形图可视化每个分类区间中的观测值数量。 |
| `histplot()` | 用于将连续数据分箱并以分类形式展示的一系列条形。 |
| `jointgrid()` | 用于绘制双变量图及其边缘单变量图的网格。 |
| `jointplot()` | `jointgrid()` 的封装函数，使用预设的双变量和单变量图绘制两个变量的 `jointgrid()`。 |
| `lineplot()` | 沿数轴显示数据的图形，记录在上方的标记表示出现次数。 |
| `pairgrid()` | 用于绘制数据集中成对关系的子图网格。 |
| `pairplot()` | 更易用的 `pairgrid()` 封装函数。 |
| `relplot()` | 使用散点图和折线图可视化统计关系的函数。 |
| `scatterplot()` | 使用笛卡尔坐标显示两个变量值的图形。可通过标记编码（颜色/大小/形状）纳入其他变量。 |
| `stripplot()` | 其中一个变量为分类变量的散点图。 |
| `swarmplot()` | 点不重叠的 `stripplot`。 |
| `violinplot()` | `boxplot` 和核密度估计的组合，展示一个（或多个）分类变量各水平上定量数据的分布。 |

让我们来看一个示例，绘制企鹅数量及其性别。在新单元格中输入以下内容，然后按 `SHIFT-ENTER`：

```
# Plot species and gender counts:
sns.countplot(data=df, x='species', hue='gender')
plt.xticks(rotation=45)
plt.legend(loc='best');
```

这将产生图 20-13 所示的输出。

通过可视化数据，我们可以立即看出 Chinstrap 物种的数量略少，而性别之间的分布接近均等。

![Image](img/20fig13.jpg)

*图 20-13：企鹅物种和性别数量的条形图*

那么企鹅*按岛屿*的分布情况如何？它们是一个大家庭，还是有些岛屿更受青睐？要查看这一点，请在新单元格中输入以下代码，然后按 `SHIFT-ENTER`：

```
# Count and plot penguin species per island:
sns.countplot(data=df, x='island', hue='species')
plt.legend(loc='best');
```

这段代码统计每个岛屿上的企鹅数量，以条形图展示结果，并按物种为条形着色（图 20-14）。

![Image](img/20fig14.jpg)

*图 20-14：按岛屿采样的企鹅数量条形图，按物种着色*

根据图 20-14，我们可以看到 Adélie 企鹅生活在所有岛屿上，但 Chinstrap 企鹅只在 Dream 岛上发现，而 Gentoo 企鹅只在 Biscoe 岛上发现（岛屿位置见图 20-1）。因此，如果你有来自 Torgersen 岛的测量数据，你就知道面对的是 Adélie 企鹅。而对于另外两个岛屿，维度空间减少了，因为在两个岛屿上都只需在两种物种之间进行选择。

**注意**

*这里的一个假设是每个岛屿都经过了彻底采样。我们说的是，如果某个岛屿的数据集中没有某种企鹅物种，那么该物种就不生活在那个岛上。在真正的研究中，你需要验证这一假设，因为*缺乏证据不等于证据不存在*。*


 
 另一种统计每个岛屿上物种数量的方法是使用 pandas 的 `get_dummies()` 方法结合 `groupby()` 方法。第一种方法将分类变量转换为虚拟变量，即用于表示分类数据的数值变量。第二种方法用于对大量数据进行分组，并对这些组执行计算操作。

在这种情况下，我们希望对每个岛屿上的企鹅物种进行求和，因此我们将这些方法链式调用，并将物种列按岛屿列分组，然后调用 `sum()` 方法。在一个新的单元格中，输入以下代码，然后按 `SHIFT-ENTER`：

```
# Count penguins per species per island
count_df = (pd.get_dummies(data=df, columns=['species']).groupby(
    'island', as_index=False).sum())
print(count_df.columns)
count_df[['island', 'species_Adelie', 'species_Gentoo', 'species_Chinstrap']]
```

`print()` 调用让你看到新的"虚拟"列的名称（以粗体突出显示）：

```
Index(['island', 'bill_length_mm', 'bill_depth_mm', 'flipper_length_mm',
      'body_mass_g', 'species_Adelie', 'species_Chinstrap', 'species_
      Gentoo'],
      dtype='object')
```

最后一行代码显示 `count_df` DataFrame 中的新列（图 20-15）。

![Image](img/20fig15.jpg)

*图 20-15：按岛屿和企鹅物种汇总列的 count_df DataFrame*

检查表格数据的一个优点是，低值与高值一样明显。而在柱状图中，由于柱子很短，非常低的值可能会被误认为 0。

你可以在 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html) 和 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html) 分别了解更多关于 `get_dummies()` 和 `groupby()` 方法的信息。

## 使用 `pairplot` 获取全局视图

由于可视化对于理解数据非常有效，seaborn 提供了 `pairplot()` 方法来绘制数据集中的成对关系。该方法创建一个坐标轴网格，其中每个变量在单行中共享 y 轴，在单列中共享 x 轴。这让你能够快速发现数据中的模式。

要制作配对图，在一个新的单元格中，输入以下代码，然后按 `SHIFT-ENTER`：

```
sns.pairplot(df, hue='species', markers=['o', '*', 'd']);
```

这里的参数包括 DataFrame 的名称、用于给图表上色的列，以及标记类型。你可以在 [`matplotlib.org/stable/api/markers_api.html`](https://matplotlib.org/stable/api/markers_api.html) 找到标记类型的列表。

由于数据集只包含四个数值列，配对图（图 20-16）非常易于理解和使用。

![Image](img/20fig16.jpg)

*图 20-16：企鹅数据集的配对图*

配对图使查看数据分布和关系变得容易。例如，点聚类成独立组的散点图很重要，因为它们表明主成分分析（PCA）和 *k* 近邻等分类策略应该能够区分不同物种。具有线性关系的散点图，如鳍长与体重的关系，表明当已知其中一个特征时，回归技术可以预测另一个特征。

## 使用 `scatterplot` 深入细节

尽管配对图包含了大量信息，但它 telling 不了完整的故事。例如，性别在决定每个物种的体重和喙长方面起什么作用？要探索这一点，你需要更详细的图表。在一个新的单元格中，输入以下内容，然后按 `SHIFT-ENTER`：

```
# Investigate bill length vs. body mass by species by gender:
sns.scatterplot(data=df, 
                x='body_mass_g', 
                y='bill_length_mm', 
                hue='species', 
                style='species', 
                size='gender')

plt.legend(bbox_to_anchor=(1.3, 1.0));
```

在 `scatterplot()` 调用中，`hue`、`style` 和 `size` 参数分别控制标记的颜色、形状和大小。前两个基于物种，最后一个基于性别；因此，代表雌性企鹅的数据点与同物种的雄性大小不同。使用 `bbox_to_anchor` 参数调用 `legend()` 可以防止图例覆盖在图表上，从而遮挡部分数据。你应该得到 图 20-17 中的结果。

![Image](img/20fig17.jpg)

*图 20-17：喙长与体重的散点图，按物种着色，按性别调整大小*

该图显示，每个物种的雌性往往更小，喙更短，体重也比雄性低。无论性别如何，阿德利企鹅和巴布亚企鹅的喙长与体重的相关性似乎更强。

你可以在 [`seaborn.pydata.org/generated/seaborn.scatterplot.html`](https://seaborn.pydata.org/generated/seaborn.scatterplot.html) 了解更多关于散点图的信息。

## 使用 `boxplot` 和 `stripplot` 研究分类散点

我们可以使用不同类型的图表进一步探索性别关系，例如箱线图和散点图。要制作箱线图，在一个新的单元格中，输入以下代码，然后按 `SHIFT-ENTER`：

```
# Plot body mass by species by gender:
box = sns.boxplot(x="body_mass_g", 
                  y="gender", 
                  orient='h', 
                  hue='species',
                  data=df)
```

这将生成 图 20-18 中的图表。

![Image](img/20fig18.jpg)

*图 20-18：按物种和性别划分的企鹅体重箱线图*

箱线图提供了关于数据对称性、分组和偏度的洞察。每个框涵盖数据分布的第一到第三四分位数，框内的垂直线标记中位数。"须线"延伸以显示分布的其余部分，除了被视为"异常值"的点，这些点用菱形表示。

根据 图 20-18 中的箱线图，阿德利企鹅和帽带企鹅体型相似，且比巴布亚企鹅小，所有物种的雌性往往更小。然而，性别之间存在重叠，这意味着仅凭体重无法明确区分雄性和雌性。

seaborn 的散点图（strip plot）显示实际数据点，而不是像箱线图那样进行汇总。让我们检查两个物种和两种性别的喙长测量值。在一个新的单元格中，输入以下代码，然后按 `SHIFT-ENTER`：

```
# Plot bill length by species by gender:
strip = sns.stripplot(data=df,
                      x='bill_length_mm', 
                      y='gender', 
                      hue='species', 
                      dodge=True)
```

`dodge` 参数将每个物种的点错开，以减少重叠，使图表更易于阅读（图 20-19）。

![Image](img/20fig19.jpg)

*图 20-19：按物种和性别划分的企鹅喙长散点图*

根据该图，我们可以看到阿德利企鹅的喙明显比其他两个物种短。性别差异不太明显，尽管所有物种的雌性企鹅往往平均喙长更短。

## 使用 `jointplot` 组合视图

企鹅的另一个潜在特征性特征是喙的垂直厚度，称为深度。你可以在 图 20-2 中看到，巴布亚企鹅有窄而尖的喙，而另外两个物种有更球状的喙。尽管有许多图形化比较这些方法，让我们尝试使用核密度估计（KDE）的联合图。


 
KDE 图是一种用于可视化数据集中观测值分布的方法，与直方图类似。但直方图通过在离散区间中计数来近似数据的底层概率密度，而 KDE 图则使用高斯核来平滑观测值，生成连续的密度估计。这在绘制多个分布时，可以得到更清晰、更易解释的图形。`joinplot()` 方法允许你使用双变量和单变量 KDE 图来绘制两个变量。

在一个新的单元格中，输入以下内容，然后按 `SHIFT-ENTER`：

```
# Plot bill depth vs. bill length by species:
sns.jointplot(data=df, 
              x="bill_length_mm", 
              y="bill_depth_mm", 
              kind="kde",
              hue="species", 
              alpha=0.75);
```

这会生成 图 20-20 中的图表。

![Image](img/20fig20.jpg)

*图 20-20：按物种分类的喙深度与喙长度联合图*

从联合图边缘的高斯曲线可以明显看出，阿德利企鹅的喙长度较短，而巴布亚企鹅的喙深度较浅。

你可以通过 truncated joint plots in many ways. To see some examples, check out the documentation at *[`seaborn.pydata.org/generated/seaborn.jointplot.html`](http://seaborn.pydata.org/generated/seaborn.jointplot.html)*.

## 使用 `radviz()` 可视化多维数据

pandas 库自带基于 Matplotlib 的绘图功能。其中包括 `radviz()`（径向可视化）方法，用于以二维格式绘制多维数据集（图 20-21）。

![Image](img/20fig21.jpg)

*图 20-21：汽车数据集的 radviz 图示例*

在径向可视化中，DataFrame 中的维度（如企鹅的体重或喙长度）均匀分布在圆周上。这些数值列中的数据被归一化为 0 到 1 之间的值，以使所有维度具有相等的权重。然后，它们被投影到圆形二维空间中，就好像有假想的弹簧将它们锚定在圆周上的列标签处。当作用于某点的"弹簧"力之和等于零时，该点就被绘制出来。

径向可视化本质上是直观的。具有相似维度值的点会绘制在中心附近，维度在圆周上相对且具有相似值的点也会如此。维度值大于其他维度的点会被"拉"向圆的那一侧。企鹅数据集只有四个维度，但 `radviz()` 方法可以处理更多维度。

要制作径向可视化图，在一个新的单元格中，输入以下内容，然后按 `SHIFT-ENTER`：

```
 # Make radial visualization:
 sns.set_theme(context='talk')
   plt.figure(figsize=(7, 7))
 pd.plotting.radviz(df.drop(['island', 'gender'], axis=1), 
                      class_column='species',
                      color=['black', 'red', 'grey'], 
                      marker='+', 
                      alpha=0.7)
   plt.legend(loc=(1.01, 0.7));
```

为了获得更美观的 radviz 图，使用 `set_theme()` 方法重置默认的 seaborn 绘图参数，并将上下文设置为 `'talk'` ➊。`context` 参数控制绘图元素的缩放，如标签大小和线条粗细。基础上下文是 `notebook`，其他上下文包括 `paper`、`talk` 和 `poster`，它们只是 notebook 参数按不同值缩放后的版本。使用 `talk` 参数可以确保绘图标签易于阅读。为了进一步提高可读性，手动将图形大小设置为 7" × 7"。

接下来，调用 pandas 的 `plotting.radviz()` 方法 ➋。该方法只接受一个分类列，称为 `class_column`，在本例中是 `species`。DataFrame 的其余列被假定为数值型，因此我们必须移除 `island` 和 `gender` 列，因为它们不包含数值数据。你可以通过创建 DataFrame 的副本来实现这一点，但由于我们只需要这个修改后的 DataFrame 用于绘图，我们将在将 DataFrame 传递给 `radviz()` 方法时，使用 `drop()` 方法临时删除这些列。

`drop()` 方法接受两个参数：作为列表的列名，以及轴号，其中 `0` = 行，`1` = 列。除非你向它传递 `inplace=True` 参数，否则 DataFrame 只会在当前操作中被更改。

由于我们没有使用 seaborn 绘图，我们需要提醒 pandas 我们正在使用的配色方案，然后更改标记样式和透明度，使重叠的点更容易看清。将图例移到侧面也有帮助。注意我们如何能够将 seaborn (`sns`) 和 Matplotlib 的 pyplot (`plt`) 与 pandas 绘图混合使用。这是因为 seaborn 和 pandas 都是基于 Matplotlib 构建的。

你应该会看到 图 20-22 中描绘的图形。

![Image](img/20fig22.jpg)

*图 20-22：企鹅数据集的 Radviz 图*

在图中，巴布亚企鹅的数据点形成了一个明显的簇，偏向体重和鳍肢长度方向。体型相似的帽带企鹅和阿德利企鹅主要通过喙长度来区分，喙长度将帽带企鹅的点"拉"向中心右侧。

radviz 图是探索数据的另一种方式，维度越多越有用。要了解更多关于 pandas 实现的信息，请访问 *[`pandas.pydata.org/docs/reference/api/pandas.plotting.radviz.html`](https://pandas.pydata.org/docs/reference/api/pandas.plotting.radviz.html)*。

值得注意的是，我们在这里更改了绘图样式。我将继续使用这种新外观，但如果你想返回之前的 `'whitegrid'` 样式，你需要在绘制更多图形之前，在一个新的单元格中输入以下代码：

```
# Restore theme and palette:
sns.set_theme(context='notebook') 
sns.set_style("whitegrid")
sns.set_palette(['black', 'red', 'grey'])
```

## 使用 `corr()` 量化相关性

pandas DataFrame 类自带 `corr()` 方法，该方法通过计算列之间的成对相关性来量化数据相关性，排除 NA/空值。当你计划使用回归技术进行预测时，这非常有用。

在一个新的单元格中，输入以下内容，然后按 `SHIFT-ENTER`：

```
correlations = df.corr()
sns.heatmap(correlations, center=1, annot=True);
```

第一行调用 `corr()` 方法，并将结果赋值给 `correlations` 变量。下一行将结果绘制成 seaborn 热力图（图 20-23）。`center` 参数是可选的，它告诉方法在绘制发散数据时以哪个值为中心设置颜色映射。值为 `1` 时，最佳相关性将显示为黑色。`annot` 参数开启每个彩色方块内的绘图注释。

![Image](img/20fig23.jpg)

*图 20-23：相关性热力图*

热力图确认并量化了我们在配对图（图 20-16）中注意到的相关性。鳍肢长度和体重相关性最高，其次是鳍肢长度和喙长度。

有关 `corr()` 方法和 seaborn 热力图的更多信息，请访问 *[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.corr.html)* 和 *[`seaborn.pydata.org/generated/seaborn.heatmap.html`](https://seaborn.pydata.org/generated/seaborn.heatmap.html)*。

## 测试你的知识

1. 与 NumPy 数组相比，pandas 的 Series 或 DataFrame 具有以下哪些优势？

a. 能够使用异构数据类型

b. 能够使用数字或标签作为索引

c. 能够加载 Python 字典

d. 易于处理表格数据

2. 判断题：在 DataFrame 中重命名列后需要重新索引。

3. 将以下字典转换为 DataFrame，并将最后一列重命名为"whales"：


 
 animals = {'canines': ['husky', 'poodle', 'bulldog'],
           'felines': ['Siamese', 'Persian', 'Maine Coon'],
           'cetaceans': ['humpback', 'sperm', 'right']}

4. 显示上一题中 animals DataFrame 的第一行。

5. 翻转 animals DataFrame 中的行和列（提示：查找 pandas 的 `transpose()` 方法）。

### 使用 k 近邻算法预测企鹅物种

本项目的目标是开发一个基于帕尔默群岛数据集对企鹅进行分类的模型。我们的数据探索表明，四个形态学特征（喙长和喙深、鳍肢长度以及体重）在多个图表中形成了分离但重叠的聚类。这意味着机器学习分类算法应该能够处理这个问题。

最好从简单的方法开始，如果你做一些研究，你会发现*k*近邻（*k*-NN）是机器学习中最基础、最适合初学者，但又最重要的分类算法之一。它使用距离度量来直观地找到与新未知数据点距离最近的*k*个邻居，然后利用这些邻居进行预测。

在图 20-24 中，两个分类类别（A 和 B）的数值数据点被绘制在散点图中。一个新的未标记数据点（⋆）落在两个聚类之间。为了对这个新点进行分类，算法的*k*参数被设置为 7。由于大多数最近的点属于 B 类，新数据点将被分配到 B。因为这是一种"投票"算法，*k*应始终设置为奇数以避免平局。

![Image](img/20fig24.jpg)

*图 20-24：k-NN 算法为新数据点选择七个最近邻居的示例*

除了直观且易于解释之外，*k*-NN 运行速度快，在小数据集上表现良好，对噪声具有鲁棒性，并且可以进行调优以提高准确性。它还具有通用性，因为它可以应用于分类和回归问题。

然而，该算法需要密集的数据集，这样点之间才不会相距太远。你拥有的数据*维度*越多，比如鳍肢长度和体重，*k*-NN 正常工作需要的数据就越多。

此外，*k*-NN 与其他机器学习算法一样，需要自己的数据准备流程。由于该算法仅适用于数值数据，你通常需要将分类值转换为整数，并将数值归一化到 0 和 1 之间。归一化是必要的，这样具有较大值的维度才不会扭曲距离计算。

#### 将分类数据转换为数值数据

如前所述，*k*-NN 算法使用*数值*数据。为了利用重要的非数值数据，例如原产地岛屿和性别，你需要将这些值转换为数字。

我们首先对 island 列执行此操作，使用之前统计每个岛屿企鹅数量时用过的 pandas `get_dummies()` 方法。接下来，我们将手动对 gender 重复此操作，以便你可以练习 DataFrame *索引*。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
 # Prepare for k-NN.
   # Add numerical columns for island and gender labels:
   knn_df = pd.get_dummies(data=df, columns=['island'])

➊ knn_df['male'] = 0
   knn_df.loc[knn_df['gender'] == 'Male', 'male'] = 1

   knn_df['female'] = 0
   knn_df.loc[knn_df['gender'] == 'Female', 'female'] = 1

➋ knn_df.iloc[:300:30]
```

要使用 `get_dummies()`，请向其传递 DataFrame 和你要转换的列标签。将结果赋值给名为 `knn_df` 的新 DataFrame。该方法将创建三个新列——每个岛屿一个——值为 0 或 1，取决于 island 列中的值（Biscoe、Dream 或 Torgersen）。

接下来，为了演示目的，我们将使用不同的方法将 gender 列转换为新的 male 和 female 列。我们将为每个类别创建一个新列并用零填充。然后，使用条件语句，找到存在目标类别的行，并将列值更改为 1。例如，雄性企鹅的列在 gender 列包含雄性标识的行中将包含 1；对于所有其他行，该列将包含 0。

首先创建一个名为 `male` 的新列。为该列赋值 `0` ➊。接下来，使用 pandas 的 `loc` 索引运算符选择 `knn_df` DataFrame 的*子集*。由于 pandas 可以对行和列使用基于标签和基于整数的索引，因此它配备了两个索引运算符。`loc` 运算符用于严格基于标签的索引，`iloc` 运算符处理标签严格为整数的情况。在我们的例子中，列使用标签（如"species"），行使用整数。

当前操作将把 gender 列中的 Male 值转换为 male 列中的 1 值。因此，选择 gender 列（`knn_df['gender']`），然后使用条件覆盖我们在上一行设置的 0 值。这里你要表达的是，"获取 gender 列，如果其值为 Male，则在 male 列中放入 1。"

对 female 列重复此代码，然后使用 `iloc` 运算符对 DataFrame 中的行进行采样以检查结果 ➋。这类似于对列表进行索引，从开头开始，一直到索引 300，并使用步长 30 来选择每隔 30 行。

你应该得到图 20-24 中的输出。注意 DataFrame 右侧的五个新列。分类的 island 和 gender 列现在可以被 *k*-NN 算法使用，因此你可以利用手头的所有数据。

![Image](img/20fig25.jpg)

*图 20-25：新的 knn_df DataFrame 样本，包含用于岛屿和性别的新数值列*

通过将 gender 和 island 数据转换为数字，我们用两个额外的维度补充了我们的形态学数据。

如果你的目标是预测在海上采样的企鹅物种，你会想要删除与岛屿相关的列，因为你无法确定企鹅的原产地。

#### 设置训练和测试数据

*k*-NN 分类器是一种*监督*学习算法。这意味着你通过提供一组称为"训练"数据集的示例来向它展示答案*应该*是什么样子。然而，你不能将所有可用数据用于训练集，因为你将无法客观地测试结果。因此，你需要随机划分出数据的较小子集，用于测试模型的准确性。

作为一种惰性学习算法，*k*-NN 没有实际的训练阶段来"学习"一个判别函数以应用于新数据。相反，它加载或记忆数据，并在预测阶段对其进行计算。

为方便起见，scikit-learn 在 `sklearn.model_selection` 模块中提供了 `train_test_split()` 方法。在新单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
 # Break out numerical and target data and split off train and test sets:
   from sklearn.model_selection import train_test_split

➊ X = knn_df.select_dtypes(include='number')  # Use numerical columns.
   y = knn_df['species']  # The prediction target.

   # Split out training and testing datasets:
➋ X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                       test_size=0.25,
                                                       random_state=300)
```

导入模块后，在新的 `knn_df` DataFrame 上调用 pandas 的 `select_dtypes()` 方法 ➊。此方法根据数据类型返回 DataFrame 的列子集，可以包含或排除某些列。我们需要用于 *k*-NN 算法的数值列，因此将 `include` 设置为 `'number'`，并将结果赋值给名为 `X` 的变量。


 
接下来，将 `species` 列赋值给一个名为 `y` 的变量。这代表了你试图预测的类别。注意，大写 `X`、小写 `y` 的格式遵循了 scikit-learn 文档中的惯例。

使用 `train_test_split()` 方法 ➋ 分割出训练数据和测试数据。你需要为 `X` 和 `y` 的训练集和测试集分别解包四个变量。因为我们向该方法传递的是 DataFrame，所以它会返回 DataFrame。

这里的一个关键参数是 `test_size`，以完整数据集的比例表示。默认情况下，这是 `0.25`，即 25%。因此，对于我们的企鹅数据集，这代表 83 个样本（332 × 0.25）。

为了避免偏差，`train_test_split()` 方法在分割数据之前会随机打乱数据。为了在多次函数调用之间获得可复现的输出，你可以向 `random_state` 参数传递一个整数。按照所写，这段代码让你能够生成一组可重复的训练和测试数据。要生成新的随机数据集，你需要么更改 `random_state` 的值，要么完全不使用它。

虽然这里我们不需要它来获得良好的结果，但 `train_test_split()` 方法带有一个 `stratify` 参数，确保分割后的数据集保留原始数据集中各类别样本的比例。因此，如果原始数据集中 Class A 占 25%、Class B 占 75%，那么训练集和测试集也会反映这一比例。这有助于你避免抽样偏差，即样本不能代表真实总体的情况。

要了解更多关于 `train_test_split()` 方法的信息，请访问 [`scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)。

### 数据归一化

训练集和测试集中的每个数值数据列都应该归一化到 0 到 1 之间的值。这样可以防止具有较大数值的列对 *k*-NN 距离测量产生偏差。

由于列变换（如归一化）是机器学习中常见的操作，scikit-learn 提供了两个模块 `compose` 和 `preprocessing` 来简化这项任务。在新的单元格中，输入以下内容，然后按 SHIFT-ENTER：

```
 # Normalize numerical columns to 0-1:
   from sklearn.compose import make_column_transformer
   from sklearn.preprocessing import MinMaxScaler

➊ column_transformer = make_column_transformer((MinMaxScaler(),
                                                 ['bill_depth_mm',
                                                  'bill_length_mm',
                                                  'flipper_length_mm',
                                                  'body_mass_g']), 
                                                remainder='passthrough')
   X_train = column_transformer.fit_transform(X_train)
➋ X_train = pd.DataFrame(data=X_train, 
                          columns=column_transformer.get_feature_names_out())
   X_train.head()

   X_test = column_transformer.fit_transform(X_test)
   X_test = pd.DataFrame(data=X_test, 
                         columns=column_transformer.get_feature_names_out())
   X_test.head()
```

首先导入 `make_column_transformer()` 方法和 `MinMaxScaler()` 方法。第一个方法让我们可以变换列数据；第二个方法指定了如何进行变换。

要归一化数据，需要将其缩放，使最小值和最大值落在 0 和 1 之间。向 `make_column_transformer()` 方法传递 `MinMaxScaler()` 方法 ➊。接下来，向它传递你想要变换的列；在本例中，是那些尚未缩放到 0 和 1 之间的数值列。默认情况下，变换器会*删除*你在前一个参数中未指定的列。为了防止这种情况，将 `remainder` 参数设置为 `passthrough`。

现在你需要通过调用其 `fit_transform()` 方法并传递你在上一节中创建的 `X_train` 变量来应用变换器。该方法会变换数据并连接结果，返回一个数组。要将此数组转换回 DataFrame，调用 pandas 的 `DataFrame` 类并传递 `X_train` 数组 ➋。列变换器在变换列的同时也会重命名列，因此对于 `columns` 参数，调用 `column_transformer` 对象上的 `get_feature_names_out()` 方法。

调用 `X_train.head()` 查看结果，然后对测试集重复此代码。两个 DataFrame 的头部显示在 图 20-26 中。在这两个数据集中，列应该有了新的名称，所有列都应包含数值数据，且值应落在 0.0 到 1.0 之间。

![Image](img/20fig26.jpg)

*图 20-26：归一化后的 X_train 和 X_test DataFrame 的头部（水平截断显示）*

要了解更多关于 scikit-learn 列变换器的信息，请访问 [`scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.html`](https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.html)。

你现在有了仅包含数字的 DataFrame，可用于训练和测试。`x_test` 和 `y_test` DataFrame 让你可以将这些数值 DataFrame 与物种名称关联起来。只有七个维度，这是一个*低维*数据集。机器学习中常见的*高维*数据集可能有 100,000 多个特征！

### 运行 k-NN 并检查预测准确性

此时，数据已准备好用于 *k*-NN 分类器。是时候给那只企鹅命名了！

在新的单元格中，输入以下代码，然后按 SHIFT-ENTER：

```
# Run k-NN and check accuracy of prediction:
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

knn = KNeighborsClassifier(n_neighbors=5, p=2)
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}")
```

要运行 *k*-NN，你需要从 scikit-learn 的 `neighbors` 模块导入 `KNeighborsClassifier` 类（[`scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html`](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)）。要检查结果，从 `metrics` 模块导入 `accuracy_score()` 方法。

调用 `KNeighborsClassifier` 并传递 `k` 值为 5，`p` 值为 2。`p` 值告诉分类器使用欧几里得距离，即直线距离测量。这对于低维且异常值较少的数据集通常是合适的。

接下来，调用分类器的 `fit()` 方法来训练它，然后在 `X_test` 数据集上运行 `predict()` 方法。这将对你*保留*未用于训练的测量数据进行物种预测。

最后调用 `accuracy_score()` 方法并传递 `y_test` 和 `predictions` 变量。该方法会比较两个数据集，并将准确度度量存储在 `accuracy` 变量中，然后你将其打印出来（图 20-27）。

![Image](img/20fig27.jpg)

*图 20-27：k-NN 模型的准确性*

一上来，该模型就正确匹配了 `X_test` 数据集中约 99% 的样本。但别太兴奋。它只是匹配了企鹅数据集中*随机选择*的子集样本。如果你通过将 `train_test_split()` 方法的 `random_state` 参数从 300 改为 500 来生成新的测试集，然后重新运行单元格，你会得到 `0.9642857142857143` 的准确度。虽然这对于真实世界的数据集来说已经是最好的结果了，但让我们利用这一差异来看看如何在不同的项目中处理更大的不匹配情况。

### 使用交叉验证优化 k 值


 
监督式机器学习的目标是对训练样本之外的数据进行泛化，以便能够可靠地对新数据进行分类。`k`-NN 分类器使用多个*超参数*（如 `k`、`p` 和 `weights`）来控制学习过程。此外，`train_test_split()` 方法中的 `test_size` 和其他参数也会对模型结果产生重大影响。你可以将这些参数视为可以调节的旋钮，用来"调整"或"校准"模型拟合。

然而，你必须小心，不要调节得过于精细。*过拟合*是一个常见问题，可能隐藏在看似精确的模型背后（图 20-28）。

![Image](img/20fig28.jpg)

*图 20-28：模型拟合示例，左侧为原始训练集，右侧为叠加的新训练集（未匹配）*

在图 20-28 中，左侧图表展示了三种拟合（过拟合、欠拟合和最佳拟合）对随机化训练数据集的拟合情况。任何落在这些线条右侧的点都将被归类为属于 B 类。

如果左侧图表代表我们拥有的全部数据，那么过拟合模型将是最准确的。但看看当我们选择并发布一个新的训练集时会发生什么（图 20-28 右侧）。有些点保持不变，有些点发生变化，过拟合模型不再能很好地匹配数据。另一方面，欠拟合模型既无法对训练数据建模，也无法充分泛化以匹配新数据。

通常，`k` 值越小，模型对数据的拟合越"紧密"，越可能过拟合；`k` 值越大，模型越可能欠拟合。

在图 20-28 中，更具泛化能力的"最佳拟合"模型能够很好地匹配两个数据集。为了实现这种泛化模型，我们需要找到重要超参数的最佳值。但这在多维空间中工作时无法凭直觉判断。它需要迭代调查，多次更改参数并对结果进行制表和评分。

在下面的代码中，我们将使用*交叉验证*（简称 `cv`）来研究一系列 `k` 值。这是一种模型验证技术，用于评估统计分析结果将如何泛化到新的未知数据集。它还有助于标记过拟合等问题。

交叉验证对训练集的不同部分进行重采样以创建测试集。为了确保整个训练集都被评估，它会多次重复此采样。在迭代过程中，它会改变超参数的值（如 `k`），并根据模型准确性对结果进行评分。当确定最优参数后，将其输入 `k`-NN 分类器，并对测试数据集进行最终评估，该数据集在整个交叉验证过程中保持独立（图 20-29）。

![Image](img/20fig29.jpg)

*图 20-29：使用交叉验证构建预测模型（修改自 [scikit-learn.org](http://scikit-learn.org)）*

要在我们的企鹅数据集模型上使用交叉验证，在新的单元格中输入以下内容，然后按 `SHIFT-ENTER`：

```
 # Run cross-validation on k:
   import numpy as np
   from sklearn.model_selection import cross_validate

   cv_metrics = {'train_score_ave': [],
                 'cv_score_ave': []}

   num_neighbors = {'k': np.arange(1, 25)}
   for k in num_neighbors['k']:
    ➊ knn = KNeighborsClassifier(n_neighbors=k, p=2)
       scores = cross_validate(knn, X_train, y_train, return_train_score=True)
       cv_metrics['cv_score_ave'].append(np.mean(scores['test_score']))
       cv_metrics['train_score_ave'].append(np.mean(scores['train_score']))

➋ cv_metrics_df = pd.DataFrame(cv_metrics)
   cv_metrics_df.insert(loc=0, column='k', value=num_neighbors['k'])
   cv_metrics_df.head(10)

   best_k = cv_metrics_df.loc[cv_metrics_df['cv_score_ave'].idxmax()]
   print(f"Best k for current training and testing set: {int(best_k['k'])}")
```

我们将使用 NumPy 生成一系列 `k` 值来评估，并对每次交叉验证迭代的结果取平均值。`cross_validate()` 方法位于 scikit-learn 的 `model_selection` 模块中。

Python 字典非常适合存储测试结果等数据，而且可以轻松转换为 pandas DataFrame。导入后，创建一个名为 `cv_metrics` 的字典，包含每次迭代的平均训练集得分和交叉验证得分的键。这些字典键的初始值为空列表。

接下来，创建一个 `num_neighbors` 字典，包含一个键值对：`k` 和一个从 1 到 25 的一维 ndarray。这些代表你要测试的 `k` 值范围。

遍历 `num_neighbors` 字典，将当前的 `k` 值传递给 `KNeighborsClassifier` ➊。然后，调用 `cross_validate()` 方法，传入 `knn` 模型和训练数据，并将 `return_train_score` 参数设置为 `True`。每次循环结束时，将得分结果追加到 `cv_metrics` 字典的相应键中。使用 NumPy 的 `mean()` 方法对过程中每个数据点的得分取平均值。

在循环外部，将 `cv_metrics` 字典转换为 DataFrame ➋，然后将 `num_neighbors` 字典作为新列添加到 DataFrame 的最左侧。通过对 DataFrame 调用 `insert()` 方法，传入第一列位置（`loc=0`）、列名和值，该值通过将 `num_neighbors` 字典的 `k` 键传入获得。最后调用 `head(10)` 显示前 10 行。

无需滚动浏览 DataFrame 寻找得分最佳的 `k` 值，让 pandas 使用 `idxmax()` 方法来查找，该方法返回请求轴上最大值的首次出现的索引。默认情况下这是轴 0（行）。打印结果时，你应该能看到图 20-30 中的输出。

比较交叉验证得分和训练得分对于了解模型的过拟合和欠拟合情况很有启发性。然而，对于高维数据集，该过程计算成本较高，而且训练得分并非选择最佳参数所必需的。

![Image](img/20fig30.jpg)

*图 20-30：cv_metrics DataFrame 的前 10 行以及交叉验证选择的最佳 k 值*

要绘制交叉验证结果，在新的单元格中输入以下内容，然后按 `SHIFT-ENTER`：

```
# Plot cross-validation results:
sns.set_palette(['black', 'red', 'grey']) 
df_melt = cv_metrics_df.melt('k', var_name='cols',  value_name='vals')
sns.lineplot(x='k', y="vals", hue='cols', data=df_melt);
```

第一行重置我们一直在使用的 seaborn 调色板， inconsistency 的外观。下一行准备用于绘图的 DataFrame。在 seaborn 中，绘制多列与同一 y 轴对比需要调用 pandas 的 `melt()` 方法。该方法返回一个新的 DataFrame，重塑为长表格，每列一行。要了解宽格式和长格式数据，请参阅 *[`seaborn.pydata.org/tutorial/data_structure.html`](https://seaborn.pydata.org/tutorial/data_structure.html)*。

使用新的 `df_melt` DataFrame，你可以调用 seaborn 的 `lineplot()` 方法来获得图 20-31 中的图表。顶部曲线代表平均训练得分。

![Image](img/20fig31.jpg)

*图 20-31：平均训练得分与交叉验证得分随 k 值变化的比较*


 
如果你期望大量使用 pandas，可以考虑学习它的绘图语法。例如，你可以用一行代码重新创建图 20-31：`cv_metrics_df.plot.line(x='k')`。与 seaborn 或 Matplotlib 相比，这些图的可定制性较低，但足以满足数据探索的需求。想了解更多，请访问 [`pandas.pydata.org/docs/getting_started/intro_tutorials/04_plotting.html`](https://pandas.pydata.org/docs/getting_started/intro_tutorials/04_plotting.html)。

欠拟合模型的训练准确率和测试准确率都会很低，而过拟合模型则会有很高的训练准确率但测试准确率很低。在图 20-31 的左侧，当 `k = 1` 时，训练集的准确率是完美的，因为训练数据点只与自身进行比较。然而，交叉验证结果的准确性较低。这表明存在轻微的过拟合，这也是我们在 `k` 值较低时所预期的。

在图的右侧，当 `k` 大于 20 时，两条曲线的准确率都下降了。模型试图容纳过多的数据点，变得欠拟合。

当 `k = 4` 时，交叉验证分数达到了最高的平均准确率，并且两条曲线开始交汇并平行运行。在这种情况下，`k` 值在 5 到 10 之间只会增加计算负担，而不会提高模型的准确率。

如果你改变 `train_test_split()` 方法中的 `random_state` 或 `test_size` 参数并重新运行代码，你会看到最佳 `k` 值的选择有所变化。这是因为模型一开始就有如此高的准确率，以至于细微的随机效应可以在几乎没有绝对影响的情况下产生很大的相对影响。

### 使用 GridSearchCV 优化多个超参数

运行交叉验证可能需要时间，因此 scikit-learn 提供了一个名为 `GridSearchCV` 的便捷类。它接收一个参数名称和值的字典，进行交叉验证，并报告结果。你可以在 [`scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) 找到相关文档。

在新的单元格中，输入以下内容，然后按 SHIFT-ENTER：

```python
from sklearn.model_selection import GridSearchCV

params = {'n_neighbors': np.arange(1, 20),
          'weights': ['uniform', 'distance'], 
          'p': [1, 2]}

grid = GridSearchCV(estimator=knn, 
                    param_grid=params, 
                    scoring='accuracy', 
                    verbose=1)
grid_results = grid.fit(X_train, y_train)
print(f"Best parameter values: {grid_results.best_params_}")
```

名为 `params` 的字典保存了超参数范围。在这个例子中，`k`（`n_neighbors`）范围是一个 NumPy 数组，`weights` 和 `p` 参数使用列表。

`GridSearchCV` 类需要知道你正在使用的 DataFrame（`knn`）、参数字典的名称（`params`）、评分依据（`accuracy`），以及你希望它报告多少细节。通过传递 `verbose=1`，我们抑制了大部分无关的输出。

拟合模型后，你可以打印 `best_params_` 属性来查看结果（图 20-32）。

![Image](img/20fig32.jpg)

*图 20-32：运行 GridSearchCV 的结果*

接下来，在新的单元格中，将网格搜索识别的最佳参数传递给 `KNeighborsClassifier`，拟合模型，对测试数据集进行预测，并评估准确率。这对应于图 20-29 中所示的"重新训练模型"和"最终评估"步骤。

```python
knn = KNeighborsClassifier(n_neighbors=4, p=2, weights='uniform')
knn.fit(X_train, y_train)
predictions=knn.predict(X_test) 

accuracy = accuracy_score(y_test, predictions)
print(f"Model accuracy = {accuracy}")
```

你应该得到图 20-33 所示的输出。

![Image](img/20fig33.jpg)

*图 20-33：应用优化超参数后的模型准确率*

你可能会注意到，这个分数比我们最初使用 `k=5` 时得到的分数要低（图 20-27）。这是因为最初在*单个*训练-测试数据集上的运行相当于一次幸运的掷骰子。而当前使用 `k=4` 构建的模型已经在*多个*数据集上进行了测试，在重复使用时，应该会产生与 `k=5` 相同的平均准确率（见图 20-31），但具有更好的计算效率。

沿着这个思路，我们只使用了企鹅数据集的 75% 来训练模型。我们如何知道 80% 不会产生更好的结果呢？为了找出答案，你可以使用循环来运行 `train_test_split()` 方法的 `test_size` 和 `random_state` 参数的多种组合，并对每种组合进行建模。

需要测试大量参数和数据集组合，以及大量的内存使用，使得 `k`-NN 算法不适用于非常大的数据集。除此之外，它有许多优点，包括使用简单、易于理解、训练速度快、用途广泛，并且对底层数据分布的假设不敏感。

## 测试你的知识

6. 要获得数据集的整体概览，调用：

a. seaborn `relplot()` 方法

b. pandas `radviz()` 方法

c. seaborn `pairplot()` 方法

d. seaborn `jointplot()` 方法

7. `k`-NN 算法适用于：

a. 高维数据集中的分类

b. 计算机内存紧张的项目

c. 嘈杂、低维数据集中的分类

d. 以上所有

8. 在 `k`-NN 算法中使用非常低的 `k` 值可能导致：

a. 运行时间过长

b. 欠拟合模型

c. 过拟合模型

d. 泛化模型

9. 在机器学习中，超参数是：

a. 由算法自动选择的参数

b. 设置在算法顶层的参数

c. 用于控制学习过程的可调参数

d. 一个过于兴奋的参数

10. 交叉验证用于：

a. 检查模型对独立测试集的准确性

b. 从输入的超参数范围中找到最佳超参数

c. 检查数据集中的重复样本

d. 了解模型的欠拟合和过拟合情况

## 小结

Palmer 企鹅项目很好地概述了 pandas、seaborn 和 scikit-learn 的工作原理、它们如何协同工作，以及使用它们可以完成什么。然而，到目前为止，你只是初步了解了这些软件包的庞大功能。为了扩展你的知识，我推荐本章引言中引用的官方库文档，以及以下书籍：

《Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython》第 2 版，Wes McKinney 著（O'Reilly Media，2018），这是 pandas 库创建者撰写的一本不可或缺的指南。

《Python Data Science Handbook: Essential Tools for Working with Data》，Jake VanderPlas 著（O'Reilly Media，2016），这是一本关于重要 Python 数据科学工具（包括 pandas）的详尽参考书。

《Hands-on Machine Learning with Scikit-Learn, Keras, & TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems》第 2 版，Aurélien Géron 著（O'Reilly Media，2019），为机器学习新手提供了实用的指导。

尽管企鹅项目涵盖了很多内容，但它没有涉及科学家使用的最重要的结构化数据形式之一：时间序列数据。在下一章也是最后一章中，我们将探讨在程序和图表中处理日期和时间的方法。

# 21 使用 Python 和 Pandas 管理日期和时间

![image](img/common.jpg)

在数学中，*时间序列*是按时间顺序索引的一系列数据点。它们是科学数据集中常见的组成部分，其中的观测是在一段时间内进行的。


 
尽管你我都将`"11/11/1918"`识别为日期，但计算机却将其视为字符串。为了智能地处理日历日期以及小时、分钟、秒等，Python 和 pandas 将它们视为特殊对象。这些对象"了解"格里高利历的 mechanics、六十进制（以 60 为底）的时间系统、时区、夏令时、闰年等。

原生 Python 通过其 `datetime` 模块支持时间序列，而 pandas 则面向使用日期数组，例如作为 `DataFrame` 中的索引或列。除了用于处理固定频率和不规则时间序列的内置工具和算法外，pandas 还使用 `datetime` 模块。*固定频率*时间序列中的观测值是指以固定间隔记录的，例如每天一次。否则，该时间序列被称为*不规则*的。

我们将在这里介绍 Python 和 pandas 的方法，目标是向你介绍处理时间序列的基础知识，并使你熟悉该主题。更多详细信息，你可以访问 [Python `datetime` 模块](https://docs.python.org/3/library/datetime.html) 和 [pandas 工具](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)。

## Python `datetime` 模块

Python 内置的 `datetime` 模块包括 `date`、`time` 以及组合型的 `datetime` 类型。通过将时间信息视为特定的数据类型，Python 知道如何正确且高效地操作它。这包括处理时区、夏令时（DST）、闰年以及不同的国际格式化方法。

在这个简要介绍中，我们将了解用*时间戳*标记时间序列数据，用于特定的时间瞬间；时间*间隔*，由起始和结束时间戳界定；以及固定的*周期*，例如一年。你也可以跟踪*已流逝的*时间，例如相对于实验开始的时间。我们还将了解如何将 `datetime` 对象转换为字符串，以及反向转换。

### 获取当前日期和时间

`datetime.now()` 方法根据计算机的时钟返回当前日期和时间。在已安装 NumPy、pandas 和 Matplotlib 的环境中，启动 Jupyter Qt 控制台并输入以下内容（由于显而易见的原因，你会看到不同的日期）：

```
In [1]: from datetime import date, time, datetime

In [2]: now=datetime.now()

In [3]: now
Out[3]: datetime.datetime(2022, 10, 27, 17, 51, 26, 382489)

In [4]: type(now)
Out[4]: datetime.datetime
```

`now()` 方法以 ISO 8601 格式（年-月-日）返回日期。ISO 8601 是数字日期的全球标准格式。

`now` 变量代表 `datetime` 数据类型。其他用于存储日期和时间信息的类型如 表 20-1 所示。

**表 21-1：** Python `datetime` 模块中的数据类型

| `数据类型` | `描述` |
| --- | --- |
| `date` | 以年、月、日格式表示的格里高利历日期 |
| `datetime` | 组合日期和时间类型 |
| `time` | 二十四小时制（军用）时间，以小时、分钟、秒和微秒表示 |
| `timedelta` | 两个 `datetime` 对象之间的差值，以天、秒和微秒表示 |
| `tzinfo` | 时区信息 |

要访问 `now` 对象或任何其他时间戳中的日期和时间数据，请使用其 `datetime` 属性，通过点号表示法调用：

```
In [5]: now.day
Out[5]: 27

In [6]: now.hour
Out[6]: 17

In [7]: now.minute
Out[7]: 51

In [8]: now.microsecond
Out[8]: 382489
```

要提取日期和时间*对象*，请调用同名的 `datetime` 方法：

```
In [9]: now.date()
Out[9]: datetime.date(2022, 10, 27)

In [10]: now.time()
Out[10]: datetime.time(17, 51, 26, 382489)
```

### 分配时间戳和计算时间差

要为变量分配时间戳，请向 `datetime()` 传递年-月-日-时-分-秒-微秒格式的日期和时间：

```
In [11]: ts = datetime(1976, 7, 4, 0, 0, 1, 1)
```

要将其视为字符串，请将变量传递给 Python 内置的 `str()` 函数：

```
In [12]: str(ts)
Out[12]: '1976-07-04 00:00:01.000001'
```

如果你对时间数据不感兴趣，只需向 `datetime()` 传递日期：

```
In [13]: ts = datetime(1976, 7, 4)

In [14]: str(ts)
Out[14]: '1976-07-04 00:00:00'
```

`timedelta` 对象代表一个*持续时间*，或两个日期或时间之间的差值。两个 `datetime` 对象相减得到经过的时间。为了演示，让我们计算 Python 创始人 Guido van Rossum 在 2022 年 10 月 28 日的年龄：

```
In [15]: delta = datetime(2022, 10, 28) - datetime(1956, 1, 31)

In [16]: delta
Out[16]: datetime.timedelta(days=24377)

In [17]: age = delta.days / 365.2425

In [18]: int(age)
Out[18]: 66
```

如果你同时包含日期和时间信息，`timedelta` 对象将显示天、秒和微秒，这些是内部存储的唯一单位：

```
In [19]: dt1 = datetime(2022, 10, 28, 10, 36, 59, 3)

In [20]: dt2 = datetime(1956, 1, 31, 0, 0, 0, 0)

In [21]: delta = dt1 - dt2

In [22]: delta
Out[22]: datetime.timedelta(days=24377, seconds=38219, microseconds=3)
```

`timedelta` 对象支持加法、减法、乘法、除法、取模等算术运算。要查看支持的完整操作列表，请访问 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timedelta.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timedelta.html)。

### 格式化日期和时间

如你所见，`datetime` 输出对人类不太友好。使用 `str()` 函数将其转换为字符串有所帮助，但使用 `datetime` 的 `strftime()` 方法可以实现更多功能。

`strftime()` 方法使用 C 编程语言（ISO C89）兼容的规范，或称为*指令*，前面带有 `%` 符号。一些最有用的指令如 表 21-2 所示。

**表 21-2：** 选定的 `Datetime` 格式规范

| `指令` | `描述` | `示例` |
| --- | --- | --- |
| `%a` | 星期几的缩写名称 | Sun, So, Mon, Mo, Sat, Sa |
| `%A` | 星期几的完整名称 | Sunday, Sonntag |
| `%d` | 两位数的日期 | 01, 02, . . ., 05 |
| `%b` | 月份的缩写名称 | Jan, Feb, Dec, Dez |
| `%B` | 月份的完整名称 | February, Februar |
| `%m` | 两位数的月份 | 01, 02, . . ., 31 |
| `%y` | 两位数的年份 | 00, 01, . . ., 99 |
| `%Y` | 带世纪的年份作为十进制数 | 0001, . . . 2022, . . . 9999 |
| `%H` | 二十四小时制小时 | 01, 02, . . ., 23 |
| `%I`conv | 十二小时制小时 | 01, 02, . . ., 12 |
| `%p` | 上午或下午 | AM, am, PM, pm |
| `%M` | 两位数分钟 | 01, 02, . . ., 59 |
| `%S` | 两位数秒（60, 61 用于闰秒） | 01, 02, . . ., 59 |
| `%f` | 微秒作为十进制数（零填充六位） | 000000, 000001, . . ., 999999 |
| `%w` | 整数星期几，0 表示星期日 | 0, 1, . . ., 6 |
| `%W` | 一年中的周数（星期一 = 每周第一天；第一个星期一之前的日期为第 0 周） | 00, 01, . . . 53 |
| `%U` | 一年中的周数（星期日 = 每周第一天；第一个星期日之前的日期为第 0 周） | 00, 01, . . . 53 |
| `%Z` | 时区名称（空表示简单对象） | (empty), UTC, GMT |
| `%c` | 适合当前区域设置的日期和时间表示 | Wed Mar 30 09:14:12 2022 |
| `%x` | 适合当前区域设置的日期表示 | 07/31/1984, 31.07.1984 |
| `%X` | 适合当前区域设置的时间表示 | 13:30:15 |
| `%F` | `%Y-%m-%d` 格式的快捷方式 | 2022-03-30 |
| `%D` | `%m/%d/%y` 格式的快捷方式 | 03/30/22 |
| 粗体 = 特定于区域设置的日期格式化 |

在控制台中，输入以下内容以查看一些格式示例：


 
 ```
In [23]: now = datetime.now()

In [24]: now.strftime('%m/%d/%y %H:%M')
Out[24]: '10/30/22 09:14'

In [25]: now.strftime('%x')
Out[25]: '10/30/22'

In [26]: now.strftime('%A, %B %d, %Y')
Out[26]: 'Sunday, October 30, 2022'

In [27]: now.strftime('%c')
Out[27]: 'Sun Oct 30 09:14:00 2022'
```

你可以在[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Period.strftime.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Period.strftime.html)找到更多格式化指令。

## 将字符串转换为日期和时间

有时，你可能需要从文件中导入日期和时间信息，而不是自己创建。如果输入数据是字符串格式，你需要将字符串转换为日期。这基本上与我们在上一节中执行的操作相反，你可以使用`dateutil.parser.parse()`方法或`datetime.strptime()`方法来完成。第三方`dateutil`日期工具包扩展了`datetime`模块，并且会随 pandas 自动安装。

对于常见的日期时间格式，为方便起见，请使用`parse()`方法。在控制台中，输入以下内容：

```
In [28]: from dateutil.parser import parse
```

`parse()`方法可以处理大多数日期表示形式。如果你按照美国的方式，在日期之前输入月份，它将在日期时间对象中遵循此约定：

```
In [29]: parse('Oct 31, 2022, 11:59 PM')
Out[29]: datetime.datetime(2022, 10, 31, 23, 59)
```

对于日期在月份之前的地区，将`dayfirst`参数设置为`True`：

```
In [30]: parse('2/10/2022', dayfirst=True)
Out[30]: datetime.datetime(2022, 10, 2, 0, 0)
```

让我们来看一个真实世界的例子。假设你已经按日期记录了在追踪相机中捕获的动物类型。你已经将数据加载为列表，并希望将字符串格式的日期替换为日期时间对象：

```
In [31]: data = ['2022/10/31', 'bobcat',
                  '2022/11/1', 'fox', 
                  '2022/11/2', ['bobcat', 'opposum']]

In [32]: data_dt = data.copy()
In [33]: for i, date in enumerate(data): 
     ...:     if i % 2 == 0:
     ...:         data_dt[i] = parse(date)

In [34]: data_dt
Out[34]: 
[datetime.datetime(2022, 10, 31, 0, 0),
'bobcat',
datetime.datetime(2022, 11, 1, 0, 0),
'fox',
datetime.datetime(2022, 11, 2, 0, 0),
['bobcat', 'opposum']]
```

在这个例子中，我们复制了初始的`data`列表（`date_dt`），然后使用内置的`enumerate()`函数遍历`data`列表，以获取列表中的项目及其索引。如果索引是偶数，对应于日期的位置，我们就解析`data_dt`列表中该位置的日期。现在我们有了原始数据，以及一个日期为日期时间对象的版本。

虽然`parse()`对于常见的已知日期格式很有用，但它无法处理所有情况。对于边缘情况，你需要使用`datetime`模块的`strptime()`方法，并向其传递正确的格式规范。例如，假设你的实验室助理使用下划线来分隔日期组件输入了一堆日期：

```
In [35]: date = '2022_10_31'
```

`parse()`方法无法识别此格式，并将引发错误（`ParserError: Unknown string format: 2022_10_31`）。要处理这种非标准格式，请使用`strptime()`，并结合表 21-2 中的指令。确保将下划线放在相同的位置：

```
In [36]: datetime.strptime(date, '%Y_%m_%d')
Out[36]: datetime.datetime(2022, 10, 31, 0, 0)
```

与`parse()`类似，你可以使用`strptime()`转换一系列日期。以下是一个使用列表推导式代替`for`循环的例子：

```
In [37]: dates = ('8/11/84', '9/11/84', '10/11/84')

In [38]: dates_dt = [datetime.strptime(date, '%m/%d/%y') for date in dates]

In [39]: dates_dt
Out[39]: 
[datetime.datetime(1984, 8, 11, 0, 0),
datetime.datetime(1984, 9, 11, 0, 0),
datetime.datetime(1984, 10, 11, 0, 0)]
```

有关`dateutil`包的更多信息，请访问[`pypi.org/project/python-dateutil`](https://pypi.org/project/python-dateutil)。

## 使用日期时间对象绘图

绘制日期可能会很混乱，因为长日期标签容易重叠。此外，标准绘图默认值在显示刻度时不考虑适当的时间间隔。要查看使用 Matplotlib 的示例，请在控制台中输入以下内容：

```
In [40]: import datetime as dt
   ...:  import numpy as np
   ...:  import matplotlib.pyplot as plt

In [41]: dates = [dt.date(2022, 1, 31),
   ...:           dt.date(2022, 2, 28),
   ...:           dt.date(2022, 3, 31),
   ...:           dt.date(2022, 4, 30)]

In [42]: obs = [5, 12, 25, 42]

In [43]: plt.plot(dates, obs);
```

这会产生图 21-1 中无法读取的结果。

![Image](img/21fig01.jpg)

*图 21-1：x 轴上重叠的日期标签*

要在绘图时处理日期，你必须通过导入`matplotlib.dates`模块来告知 Matplotlib 它正在处理日期时间对象。这个专门的模块建立在`datetime`和第三方`dateutil`模块之上。在其复杂的绘图功能中，它帮助你使用*定位器*方法定义时间尺度，这些方法可以查找并理解你使用的日期类型，例如月份和年份。

让我们使用`matplotlib.dates`重建前面的图表。请记住，在输入`In [48]`行中的代码时使用 CTRL-ENTER 以防止过早执行：

```
In [44]: import matplotlib.dates as mdates

In [45]: months = mdates.MonthLocator()

In [46]: days = mdates.DayLocator()

In [47]: date_fmt = mdates.DateFormatter('%Y-%m')

In [48]: fig, ax = plt.subplots()
    ...: plt.plot(dates, obs)
    ...: ax.xaxis.set_major_locator(months)
    ...: ax.xaxis.set_major_formatter(date_fmt)
    ...: ax.xaxis.set_minor_locator(days)
```

这会产生图 21-2 中的结果。

![Image](img/21fig02.jpg)

*图 21-2：格式正确的日期绘图*

现在日期标签可以读取了，如果你的视力足够好，你将能够数出每个月每天适当的刻度线数量。定位器函数也可用于其他单位，如小时、分钟、秒和工作日。要了解更多信息，请访问模块文档[`matplotlib.org/stable/api/dates_api.html`](https://matplotlib.org/stable/api/dates_api.html)。

## 创建朴素对象与感知对象

Python 日期时间对象可以根据是否包含时区信息分为*朴素*或*感知*两类。朴素对象不包含时区信息，无法相对于其他日期时间对象定位自己。通过了解时区和夏令时信息等元数据，感知对象代表一个特定且明确的时刻，可以相对于其他感知对象进行定位。

要生成感知对象，`datetime`和`time`对象有一个可选的时区属性`tzinfo`，用于捕获有关与*协调世界时（UTC）*的偏移量、时区名称以及夏令时是否生效的信息。

UTC 是格林威治标准时间（GMT）的继任者，代表世界调节时钟和时间的主要时间标准。精度通常以毫秒为单位，但使用卫星信号时可以实现亚微秒精度。UTC 不随季节变化，也不受夏令时影响。通过使用 UTC，你可以自信地分享你的工作，并消除对繁琐时区和类似校正的需求。

虽然`tzinfo`属性可以保存详细的国家/地区特定时区信息，但`datetime`模块的`timezone`类只能表示与 UTC 有固定偏移量的简单时区，例如 UTC 本身或北美 EST 和 EDT 时区。


 
要获取更详细的时区信息，你可以使用第三方 `pytz` 库（[`pypi.org/project/pytz/`](https://pypi.org/project/pytz/)），该库由 `pandas` 封装。要创建带时区信息的时间戳，请导入 `pytz`，并将时区名称传递给 `datetime` 方法。你可以使用 `common_timezones` 属性查找这些名称，这里展示了列表中最后 10 个项目的切片：

```
In [49]: import pytz

In [50]: pytz.common_timezones[-10:]
Out[50]: 
['Pacific/Wake',
'Pacific/Wallis',
'US/Alaska',
'US/Arizona',
'US/Central',
'US/Eastern',
'US/Hawaii',
'US/Mountain',
'US/Pacific',
'UTC']
```

首先，让我们创建一个 UTC 的带时区信息的时间戳：

```
In [51]: aware = datetime(2022, 11, 2, 21, 15, 19, 426910, pytz.UTC)

In [52]: aware
Out[52]: datetime.datetime(2022, 11, 2, 21, 15, 19, 426910, tzinfo=<UTC>)
```

请注意，带时区信息的时间戳包含时区元数据（`tzinfo=<UTC>`）。

要将现有的不带时区信息的时间戳转换为带时区信息的时间戳，请在 `pytz` 时区上调用 `localize()` 方法，并将 `datetime` 对象传递给该方法，如下所示：

```
In [53]: unaware = datetime(2022, 11, 3, 0, 0, 0)

In [54]: aware = pytz.timezone('Europe/London').localize(unaware)

In [55]: aware
Out[55]: datetime.datetime(2022, 11, 3, 0, 0, tzinfo=<DstTzInfo 'Europe/
London' GMT0:00:00 STD>)
```

要从一个时区转换到另一个时区，你可以使用 `astimezone()` 方法：

```
In [56]: here = datetime(2022, 11, 3, 14, 51, 3,
                         tzinfo=pytz.timezone('US/Central'))

In [57]: there = here.astimezone(pytz.timezone('Europe/London'))
In [58]: there
Out[58]: datetime.datetime(2022, 11, 3, 20, 42, 3, tzinfo=<DstTzInfo 'Europe/
London' GMT0:00:00 STD>)
```

`pytz` 库在进行转换时会考虑你所在地区的特殊情况，例如夏令时（DST）。

**注意**

*由于许多 datetime 方法将 naive datetime 对象视为本地时间，因此最好使用带时区信息的 datetime 来表示 UTC 时间。因此，推荐创建表示当前 UTC 时间的对象的方法是调用 `datetime.now(timezone.utc)`。*

**测试你的知识**

1. 哪个日期是用全球标准数字日期格式书写的？

a. 23-2-2021

b. 2021-2-23

c. 2-23-2021

d. 23/2/21

2. 哪些方法可以将日期的字符串表示转换为 `datetime` 对象？

a. `strftime()`

b. `str()`

c. `strptime()`

d. `parse()`

3. 哪个指令产生格式 '03/30/2022 21:09'？

a. `'%m/%d/%y %H:%M'`

b. `'%M/%D/%Y %H:%m'`

c. `'%m/%d/%Y %H:%M'`

d. `'%m/%d/%y %H:%M'`

4. 全球时间标准是什么？

a. `pytz`

b. `US/Eastern`

c. `UTC`

d. `GMT`

5. 哪个方法可以让你将 naive datetime 对象转换为新的时区？

a. `mdates()`

b. `parse()`

c. `timedelta()`

d. `localize()`

## 使用 pandas 进行时间序列和日期功能

正如你所期望的，`pandas` 具有广泛的时间序列处理能力。此功能基于 NumPy 的 `datetime64` 和 `timedelta64` 数据类型，具有纳秒级分辨率。此外，功能已从许多其他 Python 库中整合，并开发了新的功能。使用 `pandas`，你可以加载时间序列；将数据转换为正确的 datetime 格式；生成日期时间范围；索引、合并和重采样固定频率和不规则频率的数据；等等。

`pandas` 库使用四种通用的时间相关概念。这些是日期时间、时间差、时间段和日期偏移（表 21-3）。除了日期偏移，每个时间概念都有一个*标量*类，用于单个观测值，以及一个相关的*数组*类，用作索引结构。

**表 21-3：** pandas 中的时间相关概念

| **概念** | **标量类** | **数组类** | **数据类型** | **创建方法** |
| --- | --- | --- | --- | --- |
| 日期时间 | `Timestamp` | `DatetimeIndex` | `datetime64[ns]`、`datetime64[ns, tz]` | `to_datetime` 或 `date_range` |
| 时间差 | `Timedelta` | `TimedeltaIndex | `timedelta64[ns]` | `to_timedelta` 或 `timedelta_range` |
| 时间段 | `Period` | `PeriodIndex` | `period[freq]` | `Period` 或 `period_range` |
| 日期偏移 | `DateOffset` | None | None | `Dateoffset` |

*日期时间*表示具有时区支持的特定日期和时间。它类似于 Python 标准库中的 `datetime.datetime`。*时间差*是绝对时间持续时间，类似于标准库中的 `datetime.timedelta`。*时间段*是由时间点和相关频率（每日、每月等）定义的周期。*日期偏移*表示尊重日历算术的相对时间持续时间。

在接下来的章节中，我们将介绍这些各种概念以及用于创建它们的方法。有关更多详细信息，你可以访问官方文档 [`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html`](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)。

### 解析时间序列信息

要创建表示特定事件时间的 timestamp，请使用 `Timestamp` 类：

```
In [59]: import pandas as pd
In [60]: ts = pd.Timestamp('2021, 2, 23 00:00:00')

In [61]: ts
Out[61]: Timestamp('2021-02-23 00:00:00')
```

同样，要创建 `DatetimeIndex` 对象，请使用 `DatetimeIndex` 类：

```
In [62]: dti = pd.DatetimeIndex(['2022-03-31 14:39:00', 
                                 '2022-04-01 00:00:00'])

In [63]: dti
Out[63]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00'],
dtype='datetime64[ns]', freq=None)
```

对于现有数据，`pandas` 的 `to_datetime()` 方法将标量、类数组、类字典以及 `pandas` 的 series 或 `DataFrame` 对象转换为 `pandas` 的 `datetime64[ns]` 对象。这使你可以轻松地从各种来源和格式解析时间序列信息。

要了解我在说什么，在控制台中输入以下内容：

```
In [64]: import numpy as np
   ...:  from datetime import datetime
   ...:  import pandas as pd

In [65]: dti = pd.to_datetime(["2/23/2021", 
   ...:                        np.datetime64("2021-02-23"),
   ...:                        datetime(2022, 2, 23)])

In [66]: dti
Out[66]: DatetimeIndex(['2021-02-23', '2021-02-23', '2022-02-23'],
dtype='datetime64[ns]', freq=None)
```

在此示例中，我们将三种不同格式的日期列表传递给 `to_datetime()` 方法。这些包括字符串、NumPy `datetime64` 对象和 Python `datetime` 对象。该方法返回一个 `pandas` 的 `DatetimeIndex` 对象，将日期一致地存储为 ISO 8601 格式（年-月-日）的 `datetime64[ns]` 对象。

该方法也可以处理时间以及日期：

```
In [67]: dates = ['2022-3-31 14:39:00',
   ...:          '2022-4-1 00:00:00',
   ...:          '2022-4-2 00:00:20',
   ...:          '']

In [68]: dti = pd.to_datetime(dates)

In [69]: dti
Out[69]: 
DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00',
'2022-04-02 00:00:20', 'NaT'],
dtype='datetime64[ns]', freq=None)
```

在此示例中，我们传递了包含日期和时间的列表，它们都被正确转换了。请注意，我们在列表末尾包含了一个空项（`''`）。`to_datetime()` 方法将此条目转换为 `NaT`（Not a Time，非时间）值，这是 Timestamp 版本的 `pandas` `NaN`（Not a Number，非数字）值，你在上一章中已经了解过。

`to_datetime()` 方法也适用于 `pandas` 的 `DataFrames`。让我们看一个示例，你在其中记录了（在 Microsoft Excel 中）追踪相机拍摄到动物图像的日期和时间。你已将电子表格导出为 `.csv` 文件，现在想要使用 `pandas` 加载和解析它。

要创建 `.csv` 文件，在记事本或 TextEdit 等文本编辑器中输入以下内容，然后将其保存为 `camera_1.csv`：

```
Date,Obs
3/30/22 11:43 PM,deer
3/31/22 1:05 AM,fox
4/1/22 2:54 AM,cougar
```

回到控制台，输入以下内容以将文件读取为 `DataFrame`（替换为你到 `.csv` 文件的路径）：


 
 ```
In [70]: csv_df = pd.read_csv('C:/Users/hanna/camera_1.csv')

In [71]: csv_df
Out[71]: 
              Date    Obs
0 3/30/22 11:43 PM   deer
1  3/31/22 1:05 AM    fox
2   4/1/22 2:54 AM cougar
```

要将 `Date` 列转换为 ISO 8601 格式，请输入以下内容：

```
In [72]: csv_df['Date'] = pd.to_datetime(csv_df['Date'])

In [73]: csv_df
Out[73]: 
                 Date    Obs
0 2022-03-30 23:43:00   deer
1 2022-03-31 01:05:00    fox
2 2022-04-01 02:54:00 cougar
```

这些日期时间记录于美国东部时区，但该信息并未编码。若要使日期时间具有时区感知，首先进行以下导入：

```
In [74]: import pytz
```

接下来，将一个变量赋给 `pytz` 的 `tzfile` 对象，然后将该变量传递给 `localize()` 方法：

```
In [75]: my_tz = pytz.timezone('US/Eastern')
In [76]: csv_df['Date'] = csv_df['Date'].dt.tz_localize(my_tz)
```

你可以在一行中完成所有这些操作，但使用 `my_tz` 变量可以使代码更具可读性，且不易换行。要检查结果，请打印 `Date` 列：

```
In [77]: print(csv_df['Date'])
0 2022-03-30 23:43:00-04:00
1 2022-03-31 01:05:00-04:00
2 2022-04-01 02:54:00-04:00
Name: Date, dtype: datetime64[ns, US/Eastern]
```

尽管使用 UTC 是个好主意，但拥有 `meaningful`（有意义的）时间数据也很重要。例如，你可能想要研究这些动物在 `local`（当地）时间何时外出觅食，因此你会希望保留在美国东部记录的时间。在这种情况下，你会想基于 `Date` 列创建一个新的"UTC 感知"列，以便两全其美。由于 `Date` 列现在已感知其时区，你必须使用 `tz_convert()` 而不是 `tz_localize()`：

```
In [78]: csv_df['Date_UTC'] = csv_df['Date'].dt.tz_convert(pytz.utc)
```

打印各列以验证转换：

```
In [79]: print(csv_df[['Date', 'Date_UTC']])
                       Date                  Date_UTC
0 2022-03-30 23:43:00-04:00 2022-03-31 03:43:00+00:00
1 2022-03-31 01:05:00-04:00 2022-03-31 05:05:00+00:00
2 2022-04-01 02:54:00-04:00 2022-04-01 06:54:00+00:00
```

**注意**

`要从日期时间中移除时区信息使其变为 naive（无时区感知），请向 tz_convert() 方法传递 None，如下所示：csv_df['Date'] = csv_df['Date'].dt.tz_convert(None)。`

最后，如果你查看之前打印的 `csv_df` DataFrame，你会看到索引值从 0 到 2。这是默认设置，但你完全可以使用日期时间值作为索引。事实上，在进行绘图等操作时，日期时间索引会很有帮助。因此，让我们将 `Date_UTC` 列设为 DataFrame 的索引。在控制台中输入以下内容：

```
In [80]: csv_df = csv_df.set_index('Date_UTC')
Out[80]: 
                                         Date Obs
Date_UTC 
2022-03-31 03:43:00+00:00 2022-03-31 03:43:00 deer
2022-03-31 05:05:00+00:00 2022-03-31 05:05:00 fox
2022-04-01 06:54:00+00:00 2022-04-01 06:54:00 cougar
```

要了解更多关于 `to_datetime()` 方法的信息，请访问 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html)。你可以在 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.html) 和 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.html) 分别找到 `dt.tz_localize()` 和 `dt.tz_convert()` 的文档。

### 创建日期范围

具有 `fixed`（固定）频率的时间序列在科学领域中经常出现，用途多样，如信号处理中的波形采样、心理学中的目标行为观察、经济学中的股票市场波动记录，以及交通工程中的交通流量记录。毫不奇怪，pandas 内置了许多标准化频率和工具，用于生成、重采样和推断这些频率。

pandas 的 `date_range()` 方法返回一个具有固定频率的 `DatetimeIndex` 对象。要生成由天组成的索引，请向其传递起始日期和结束日期，如下所示：

```
In [81]: day_index = pd.date_range(start='2/23/21', end='3/1/21')

In [82]: day_index
Out[82]: 
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
'2021-02-27', '2021-02-28', '2021-03-01'],
dtype='datetime64[ns]', freq='D')
```

你也可以只传递起始日期或结束日期，以及要生成的周期数（如天数）。在以下示例中，我们从某个观测的时间戳开始，请求六个周期：

```
In [83]: day_index = pd.date_range(start='2/23/21 12:59:59', periods=6)

In [84]: day_index
Out[84]: 
DatetimeIndex(['2021-02-23 12:59:59', '2021-02-24 12:59:59',
'2021-02-25 12:59:59', '2021-02-26 12:59:59',
'2021-02-27 12:59:59', '2021-02-28 12:59:59'],
dtype='datetime64[ns]', freq='D')
```

注意，这六个日期时间表示从 12:59:59 开始的天。通常，你希望日期从午夜开始，因此 pandas 提供了一个方便的 `normalize` 参数来进行此调整：

```
In [85]: day_index_normal = pd.date_range(start='2/23/21 12:59:59',
                                          periods=6, 
                                          normalize=True)

In [86]: day_index_normal
Out[86]: 
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
'2021-02-27', '2021-02-28'],
dtype='datetime64[ns]', freq='D')
```

归一化为天后，输出的 `datetime64` 对象不再包含时间部分。

默认情况下，`date_range()` 方法假设你想要 `daily`（每日）频率。然而，其他频率也是可用的，其中许多专为商业应用设计（如月末、年末等）。

表 21-4 列出了一些与科学更相关的时间序列频率。有关完整列表，包括金融频率，请参阅 [`pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html`](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html) 中的"DateOffset objects"。

**表 21-4：** 有用的时间序列频率

| `频率字符串` | `偏移类型` | `描述` |
| --- | --- | --- |
| `N` | `Nano` | 按纳秒 |
| `U` | `Micro` | 按微秒 |
| `L` 或 `ms` | `Milli` | 按毫秒 |
| `S` | `Second` | 按秒 |
| `T` 或 `min` | `Minute` | 按分钟 |
| `H` | `Hour` | 按小时 |
| `D` | `Day` | 按日历日 |
| `W-MON`, `W-TUE`, . . . | `Week` | 每周，可选锚定在一周中的某一天 |
| `MS` | `MonthBegin` | 按每月第一个日历日 |
| `M` | `MonthEnd` | 按每月最后一个日历日 |
| `Q` | `Quarter` | 按季度 |
| `AS-JAN`, `AS-FEB`, . . . | `YearBegin` | 每年，锚定在给定月份的第一个日历日 |
| `A-JAN`, `A-FEB`, . . . | `YearEnd` | 每年，锚定在给定月份的最后一个日历日 |

要指定偏移类型，请将表 21-4 中的频率字符串别名作为 `freq` 参数传递。你还可以使用 `tz` 参数指定时区。以下是如何创建以 UTC 为参考的每小时频率：

```
In [87]: hour_index = pd.date_range(start='2/23/21', 
                                    periods=6, 
                                    freq='H', 
                                    tz='UTC')

In [88]: hour_index
Out[88]: 
DatetimeIndex(['2021-02-23 00:00:00+00:00', '2021-02-23 01:00:00+00:00',
'2021-02-23 02:00:00+00:00', '2021-02-23 03:00:00+00:00',
'2021-02-23 04:00:00+00:00', '2021-02-23 05:00:00+00:00'],
dtype='datetime64[ns, UTC]', freq='H')
```

对于现有时间序列，你可以使用 `freq` 属性检索其频率，如下所示：

```
In [89]: hour_index.freq
Out[89]: <Hour>
```


 
 表 21-4 中显示的频率代表`base`频率。可以将它们视为其他频率的构建块，例如每两小时一次。要创建这种新频率，只需在 `freq` 参数中的 `H` 前面放置整数 2，如下所示：

```
In [90]: bi_hour_index = pd.date_range(start='2/23/21', periods=6, freq='2H')

In [91]: bi_hour_index
Out[91]: 
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:00:00',
'2021-02-23 04:00:00', '2021-02-23 06:00:00',
'2021-02-23 08:00:00', '2021-02-23 10:00:00'],
dtype='datetime64[ns]', freq='2H')
```

你也可以通过传递类似 `'2H30min'` 的频率字符串来组合偏移量，如下所示：

```
In [92]: pd.date_range(start='2/23/21', periods=6, freq='2H30min')
Out[92]:
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:30:00',
'2021-02-23 05:00:00', '2021-02-23 07:30:00',
'2021-02-23 10:00:00', '2021-02-23 12:30:00'],
dtype='datetime64[ns]', freq='150T')
```

### 创建 Period

时间戳将数据与时间点关联起来。然而，有时数据在某个`time span`（如一个月）内保持不变，你希望将数据与该时间段关联。

在 pandas 中，日常规时间间隔（如一天、一个月、一年等）由 `Period` 对象表示。使用 `period_range()` 方法，可以将 `Period` 对象收集成序列以形成 `PeriodIndex`。你可以使用 `freq` 关键字和 表 21-4 中的频率别名来指定周期的时间跨度。

假设你想跟踪 2022 年 9 月的每日观测数据。首先，使用 `period_range()` 方法创建一个以天为频率的时间跨度：

```
In [93]: p_index = pd.period_range(start='2022-9-1', 
                                   end='2022-9-30', 
                                   freq='D')
```

接下来，创建一个 pandas 序列，并使用 NumPy 的 `random.randn()` 方法即时生成一些模拟数据。注意，数据点的数量必须等于索引中的天数：

```
In [94]: ts = pd.Series(np.random.randn(30), index=p_index)

In [95]: ts
Out[95]: 
2022-09-01 0.412853
2022-09-02 0.350678
2022-09-03 0.086216
--snip--
2022-09-28 1.944123
2022-09-29 0.311337
2022-09-30 0.906780
Freq: D, dtype: float64
```

现在你有了一个按天组织的 9 月时间序列。

要将周期按自身频率偏移，只需加上或减去一个整数。以下是一个使用年度时间跨度的示例：

```
In [96]: year_index = pd.period_range(2001, 2006, freq='A-DEC')

In [97]: year_index
Out[97]: PeriodIndex(['2001', '2002', '2003', '2004', '2005', '2006'],
dtype='period[A-DEC]')

In [98]: year_index + 10
Out[98]: PeriodIndex(['2011', '2012', '2013', '2014', '2015', '2016'],
dtype='period[A-DEC]')
```

使用 `'A-DEC'` 频率意味着每年代表 1 月 1 日至 12 月 31 日。加上 10 将周期向前移动了 10 年。你只能对具有 `same` 频率的 `Period` 对象进行这种算术运算。

以下是创建月度周期的示例：

```
In [99]: month_index = pd.period_range('2022-01-01', '2022-12-31', freq='M')

In [100]: month_index
Out[100]: 
PeriodIndex(['2022-01', '2022-02', '2022-03', '2022-04', '2022-05', '2022-06',
'2022-07', '2022-08', '2022-09', '2022-10', '2022-11', '2022-12'],
dtype='period[M]')
```

使用 `asfreq()` 方法，你可以将现有周期转换为另一种频率。以下示例中，我们将 `month_index` 变量的周期转换为小时，锚定在每个月的第一个小时：

```
In [101]: hour_index = month_index.asfreq('H', how='start')

In [102]: hour_index
Out[102]: 
PeriodIndex(['2022-01-01 00:00', '2022-02NL-01 00:00', '2022-03-01 00:00',
'2022-04-01 00:00', '2022-05-01 00:00', '2022-06-01 00:00',
'2022-07-01 00:00', '2022-08-01 00:00', '2022-09-01 00:00',
'2022-10-01 00:00', '2022-11-01 00:00', '2022-12-01 00:00'],
dtype='period[H]')
```

要了解更多关于 pandas `Period` 类和 `asfreq()` 方法的信息，请分别访问 [`pandas.pydata.org/docs/reference/api/pandas.Period.html`](https://pandas.pydata.org/docs/reference/api/pandas.Period.html) 和 [`pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.html`](https://pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.html)。

### 创建 Time Deltas

`timedelta_range()` 方法创建 `TimedeltaIndex` 对象。它的行为与 `date_range()` 和 `period_range()` 类似：

```
In [103]: pd.timedelta_range(start='1 day', periods = 5)
Out[103]: TimedeltaIndex(['1 days', '2 days', '3 days', '4 days', '5 days'],
dtype='timedelta64[ns]', freq='D')
```

在电视剧 `Lost` 中，一个角色必须每 108 分钟输入代码并按下按钮，以避免某种未知的灾难。使用 `timedelta_range()` 方法和频率参数，他可以围绕这一要求安排自己的一天。假设他最后一次按下按钮是在午夜，他将无法获得多少不间断的睡眠：

```
In [104]: pd.timedelta_range(start="1 day", end="2 day", freq="108min")
Out[104]: 
TimedeltaIndex(['1 days 00:00:00', '1 days 01:48:00', '1 days 03:36:00',
'1 days 05:24:00', '1 days 07:12:00', '1 days 09:00:00',
'1 days 10:48:00', '1 days 12:36:00', '1 days 14:24:00',
'1 days 16:12:00', '1 days 18:00:00', '1 days 19:48:00',
'1 days 21:36:00', '1 days 23:24:00'],
dtype='timedelta64[ns]', freq='108T')
```

### 使用 Offsets 偏移日期

除了处理频率外，你还可以导入偏移量并使用它们来偏移 `Timestamp` 和 `DatetimeIndex` 对象。以下示例中，我们导入 `Day` 类并用它来偏移一个著名日期：

```
In [105]: from pandas.tseries.offsets import Day

In [106]: apollo_11_moon_landing = pd.to_datetime('1969, 7, 20')

In [107]: apollo_11_splashdown = apollo_11_moon_landing + 4 * Day()
In [108]: print(f"{apollo_11_splashdown.month}/{apollo_11_splashdown.day}")
7/24
```

你也可以导入 `DateOffset` 类，然后将时间跨度作为参数传递给它：

```
In [109]: from pandas.tseries.offsets import DateOffset

In [110]: ts = pd.Timestamp('2021-02-23 09:10:11')

In [111]: ts + DateOffset(months=4)
Out[111]: Timestamp('2021-06-23 09:10:11')
```

`DateOffset` 对象的一个优点是它们尊重夏令时转换。你只需要从 `pandas.tseries.offsets` 导入适当的类。以下示例展示了在美国中部时区的春季夏令时转换中偏移一小时：

```
In [112]: from pandas.tseries.offsets import Hour

In [113]: pre_dst_date = pd.Timestamp('2022-03-13 1:00:00', tz='US/Central')

In [114]: pre_dst_date
Out[114]: Timestamp('2022-03-13 01:00:00-0600', tz='US/Central')

In [115]: post_dst_date = pre_dst_date + Hour()

In [116]: post_dst_date
Out[116]: Timestamp('2022-03-13 03:00:00-0500', tz='US/Central')
```

注意，最终日期时间（`03:00:00`）比起始日期时间（`01:00:00`）晚了 `two hours`，尽管你只偏移了 `one hour`。这是因为跨越了夏令时转换。

沿着这条思路，即使两个时间序列处于不同时区，你也可以将它们组合起来。结果将以 UTC 表示，因为 pandas 会自动跟踪每个时间序列的等效 UTC 时间戳。

要查看可用偏移量的完整列表，请访问 [`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html)。

### 时间序列的索引和切片

处理时间序列数据时，通常将时间组件用作序列或 `DataFrame` 的索引，以便可以针对时间元素进行操作。这里，我们创建一个序列，其索引代表时间序列，数据为整数 0 到 9：


 
 ```
In [117]: ts = pd.Series(range(10), index=pd.date_range('2022', 
                                                        freq='D', 
                                                        periods=10))
In [118]: ts
Out[118]: 
2022-01-01 0
2022-01-02 1
2022-01-03 2
2022-01-04 3
2022-01-05 4
2022-01-06 5
2022-01-07 6
2022-01-08 7
2022-01-09 8
2022-01-10 9
Freq: D, dtype: int64
```

尽管有些随意，但你可以像使用整数索引一样对序列进行切片和筛选。例如，要选择每隔一行的数据，输入以下内容：

```
In [119]: ts[::2]
Out[119]: 
2022-01-01 0
2022-01-03 2
2022-01-05 4
2022-01-07 6
2022-01-09 8
Freq: 2D, dtype: int64
```

要选择与 1 月 5 日相关联的数据，使用该日期对序列进行索引：

```
In [120]: ts['2022-01-05']
Out[120]: 4
```

方便的是，你不需要以输入时的相同格式输入日期。任何可解释为日期的字符串都可以：

```
In [121]: ts['1/5/2022']
Out[121]: 4

In [122]: ts['January 5, 2022']
Out[122]: 4
```

`Duplicate`日期将生成一个`slice`，显示与该日期关联的所有值。同样，你可以使用语法`dataframe.loc['datetime_index']`查看 DataFrame 中由同一日期索引的所有行。

此外，如果你有一个包含多个年份的时间序列，你可以基于年份进行索引，并检索包含该年份的所有索引和数据。这也适用于其他时间段，例如月份。

切片的工作方式相同。你可以使用未明确包含在时间序列中的时间戳，例如`2021-12-31`：

```
In [123]: ts['2021-12-31':'2022-1-2']
Out[123]: 
2022-01-01 0
2022-01-02 1
Freq: D, dtype: int64
```

在这种情况下，我们从 2021 年 12 月 31 日开始索引，这早于时间序列中的日期。

**注意**

`请记住`，pandas 基于 NumPy，因此切片创建的是视图而非副本。对视图的任何操作都会更改源序列或 DataFrame。

如果你希望日期时间组件作为数据而不是索引，在创建序列时省略 index 参数：

```
In [124]: pd.Series(pd.date_range('2022', freq='D', periods=3))
Out[124]: 
0 2022-01-01
1 2022-01-02
2 2022-01-03
dtype: datetime64[ns]
```

结果是一个具有整数索引的 pandas 序列，日期被视为数据。

### 重采样时间序列

将时间序列的频率转换为不同频率的过程称为`resampling`（重采样）。这可能涉及`downsampling`（降采样），即你将数据聚合到较低的频率，也许是为了减少内存需求或查看数据中的趋势；`upsampling`（升采样），即你转换到更高的频率，也许是为了允许两个具有不同分辨率的数据集之间的数学运算；或者简单的重采样，即你保持相同的频率，但改变锚点，例如从年初（`AS-JAN`）到年末（`A-JAN`）。

在 pandas 中，重采样是通过使用点符号在 pandas 对象上调用`resample()`方法来实现的。其一些常用参数列于表 21-5 中。要查看完整列表，请访问 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.resample.html。序列和数据框对象使用相同的参数。

**表 21-5：** pandas `resample()` 方法的有用参数

| **参数** | **描述** |
| --- | --- |
| `freq` | `DateOffset` 或 `Timedelta` 对象，或字符串，指示重采样频率（例如 `'D'`、`'Q'`、`'10min'`）。 |
| `axis` | 要重采样的轴（`0` 或 `'index'`，`1` 或 `'columns'`）。默认为 `0`。 |
| `closed` | 降采样时，指示哪个区间端点是包含的，可以是 `'right'` 或 `'left'`。默认值根据 `freq` 类型而变化。 |
| `label` | 降采样时，使用哪个分箱边缘来标记结果，可以是 `'right'` 或 `'left'`。默认值根据 `freq` 类型而变化。 |
| `convention` | 仅用于 `PeriodIndex`，控制从低频转换为高频时使用 `freq` 的开始还是结束。默认为 `'start'`。 |
| `kind` | 传递 `'timestamp'` 将结果索引转换为 `DateTimeIndex`，或传递 `'period'` 将其转换为 `PeriodIndex`。默认情况下，保留输入表示形式。 |
| `on` | 对于 DataFrame，指定用于重采样的列而不是索引。该列必须是类日期时间类型。 |

#### 升采样

升采样指的是重采样到`shorter`（更短）的时间跨度，例如从日度到小时。这会创建包含`NaN`值的区间，这些值必须被填充；例如，使用前向填充和后向填充方法`ffill()`和`bfill()`。这个两步过程可以通过将 resample 和 fill 方法的调用链式连接起来完成。

为了说明，让我们创建一个包含年度值的玩具数据集，并将其扩展到季度值。这可能是必要的，例如，当生产目标每年都在上升，但进度必须根据季度生产来跟踪时。在控制台中，输入以下内容：

```
In [125]: import pandas as pd

In [126]: dti = pd.period_range('2021-02-23', freq='Y', periods=3)

In [127]: df = pd.DataFrame({'value': [10, 20, 30]}, index=dti)

In [128]: df.resample('Q').ffill()
```

导入 pandas 后，建立一个名为`dti`的年度`PeriodIndex`。接下来，创建 DataFrame 并向其传递一个包含列表形式值的字典。然后，将 index 参数设置为`dti`对象。调用`resample()`方法并传递`Q`表示季度，然后调用`ffill()`方法，链式连接到末尾。

这段代码的结果分解在图 21-3 中，从左到右依次显示原始 DataFrame、重采样结果和填充结果。原始年度值以粗体显示。

![Image](img/21fig03.jpg)

*图 21-3：使用`resample()`后接`ffill()`将具有年度范围的 DataFrame 重采样为季度范围*

`resample()`方法构建新的季度索引，并用`NaN`值填充新行。调用`ffill()`会"向前"填充空行。你在这里表达的意思是："每年第一季度（Q1）的值是该年内所有季度要使用的值。"

后向填充则相反，它假设每年年初（Q1）的值应适用于前一年的季度，`不包括`前一年的第一季度：

```
In [129]: df.resample('Q').bfill()
```

这段代码的执行由图 21-4 描述。同样，原始年度值以粗体显示。

![Image](img/21fig04.jpg)

*图 21-4：使用`resample()`后接`bfill()`将具有年度范围的 DataFrame 重采样为季度范围*

在这种情况下，与第一季度关联的值被"后向填充"到前三个季度。然而，你必须小心，因为可能会出现"剩余"的`NaN`。你可以在图 21-4 右侧 DataFrame 的值列末尾看到这些。最后三个值未改变，因为没有 2024Q1 的数据可用于设置值。

为了填充缺失的数据，让我们假设每季度值持续增加 10，并使用链式连接到末尾的`fillna()`方法重新运行代码。传递`40`来填充剩余的空白：

```
In [130]: df.resample('Q').bfill().fillna(40)
Out[130]: 
       value
2021Q1  10.0
2021Q2  20.0
2021Q3  20.0
2021Q4  20.0
2022Q1  20.0
2022Q2  30.0
2022Q3  30.0
2022Q4  30.0
2023Q1  30.0
2023Q2  40.0
2023Q3  40.0
2023Q4  40.0
```

`bfill()`和`ffill()`都是`fillna()`方法的同义词。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html 阅读更多相关信息。

#### 降采样


 
降采样（Downsampling）是指从较高频率重采样到较低频率，例如从分钟级到小时级。由于需要将多个样本合并为一个，因此`resample()`方法通常会链式调用一个用于*聚合*数据的方法（参见表 21-6）。

**表 21-6：** pandas 中常用的聚合方法

| **方法** | **说明** |
| --- | --- |
| `count()` | 返回非空值的数量 |
| `max()` | 返回最大值 |
| `mean()` | 返回值的算术平均数 |
| `median()` | 返回中位数 |
| `min()` | 返回最小值 |
| `std()` | 返回标准差 |
| `sum()` | 返回总和 |
| `var()` | 返回方差 |

为了练习降采样，我们使用*《大西洋月刊》*（The Atlantic）旗下"The COVID Tracking Project"的真实数据集。该数据集包含 2020 年 3 月 3 日至 2021 年 3 月 7 日的 COVID-19 统计数据。

为了减小数据集规模，我们只下载德克萨斯州的数据。访问 *[`covidtracking.com/data/download/`](https://covidtracking.com/data/download/)*，向下滚动，然后点击**德克萨斯州**（Texas）的链接。为方便起见，建议将此文件移动到启动 Jupyter Qt 控制台的同一文件夹中；这样可以避免加载数据时需要指定文件路径。

首先，将数据加载为 pandas 的`DataFrame`。输入文件包含许多我们不需要的列，因此只选择`date`和`deathIncrease`两列。后者是当日 COVID 相关死亡人数。

```
In [131]: df = pd.read_csv("texas-history.csv", 
    ...:                  usecols=['date','deathIncrease'])

In [132]: df.head()
Out[132]: 
        date deathIncrease
0 2021-03-07            84
1 2021-03-06           233
2 2021-03-05           256
3 2021-03-04           315
4 2021-03-03           297
```

最好随时关注数据的状况，调用`DataFrame`的`head()`方法，默认返回前五行。这里我们看到日期按*降序*排列，但通常我们使用和绘制日期时间数据时采用*升序*。因此，调用 pandas 的`sort_values()`方法，传入列名，并将`ascending`参数设置为`True`：

```
In [133]: df = df.sort_values('date', ascending=True)

In [134]: df.head()
Out[134]: 
          date deathIncrease
369 2020-03-03             0
368 2020-03-04             0
367 2020-03-05             0
366 2020-03-06             0
365 2020-03-07             0
```

接下来，日期看起来是日期格式，但它们真的是吗？检查`DataFrame`的`dtypes`属性来确认：

```
In [135]: df.dtypes
Out[135]: 
date object
deathIncrease int64
dtype: object
```

它们不是。这很重要，因为`resample()`方法仅适用于具有类日期时间索引的对象，例如`DatetimeIndex`、`PeriodIndex`或`TimedeltaIndex`。我们需要更改它们的类型，并将其设置为`DataFrame`的索引，替换当前的整数值。我们还将删除`date`列，因为不再需要它：

```
In [136：df = df.set_index(pd.DatetimeIndex(df['date'])).drop('date',
    ...:                                                       axis=1)
In [137]: df.head()
Out[137]: 
            deathIncrease
date 
2020-03-03              0
2020-03-04              0
2020-03-05              0
2020-03-06              0
2020-03-07              0
```

至此，我们已经整理好了数据，使我们的`DataFrame`使用按升序排列的`DatetimeIndex`。让我们通过 pandas 绘图快速查看一下，这对于数据探索来说既快捷又方便：

```
In [138]: df.plot();
```

这返回了图 21-5 所示的图表。

![Image](img/21fig05.jpg)

*图 21-5：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州 COVID-19 相关每日死亡人数*

图 21-5 中特别引人注目的一个方面是 2020 年 8 月初数值的飙升。由于这显然是一个*最大值*，你可以分别使用`max()`和`idxmax()`方法轻松检索该值及其日期索引：

```
In [139]: print(df.max(), df.idxmax())
deathIncrease 675
dtype: int64 deathIncrease 2020-07-27
dtype: datetime64[ns]
```

这很可能是一个异常值，尤其考虑到 CDC 记录的该日期死亡人数仅为 239 人，这与相邻数据更为一致（参见 *[`covid.cdc.gov/covid-data-tracker/#trends_dailydeaths/`](https://covid.cdc.gov/covid-data-tracker/#trends_dailydeaths/)*）。让我们继续使用 CDC 的数据。要更改`DataFrame`，应用`.loc`索引器，传入日期（索引）和列名，如下所示：

```
In [140]: df.loc['2020-7-27', 'deathIncrease'] = 239

In [141]: df.plot();
```

现在峰值消失了，图表看起来更加合理，如图 21-6 所示。

![Image](img/21fig06.jpg)

*图 21-6：移除异常峰值后的德克萨斯州 COVID-19 相关每日死亡人数*

另一个值得注意的地方是曲线因死亡人数周期性波动而产生的"锯齿"特征。这些波动频率较高，疾病不太可能以这种方式发展。

为了调查这一异常现象，创建一个新的`DataFrame`，其中包含星期几的列：

```
In [142]: df_weekdays = df.copy()

In [143]: df_weekdays['weekdays'] = df.index.day_name()
```

现在，使用 pandas 的`iloc[]`索引打印出多周的数据：

```
In [144]: print(df_weekdays.iloc[90:115])
           deathIncrease    weekdays
date 
2020-06-01             6      Monday
2020-06-02            20     Tuesday
2020-06-03            36   Wednesday
2020-06-04            33    Thursday
2020-06-05            21      Friday
2020-06-06            31    Saturday
2020-06-07            11      Sunday
2020-06-08             0      Monday
2020-06-09            23     Tuesday
2020-06-10            32   Wednesday
2020-06-11            35    Thursday
2020-06-12            19      Friday
2020-06-13            18    Saturday
2020-06-14            19      Sunday
2020-06-15             7      Monday
2020-06-16            46     Tuesday
2020-06-17            33   Wednesday
2020-06-18            43    Thursday
2020-06-19            35      Friday
2020-06-20            25    Saturday
2020-06-21            17      Sunday
2020-06-22            10      Monday
2020-06-23            28     Tuesday
2020-06-24            29   Wednesday
2020-06-25            47    Thursday
```

正如我用灰色突出显示的，报告的最低死亡人数始终出现在周一，周日的结果也似乎被压低了。这表明周末存在报告问题，有一天的滞后。你可以在 *[`www.ncbi.nlm.nih.gov/pmc/articles/PMC7363007/`](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363007/)* 了解更多关于这种报告现象的信息。

**注意**

*如果你在疫情期间使用过社交媒体，你可能已经注意到人们基于图 21-5 这样的图表质疑 COVID 数据的真实性。这是一个很好的例子，说明如何通过简单的数据科学应用，就能轻松解开谜团并迅速平息阴谋论。*

由于波动是*每周*发生的，从每日降采样到每周应该能合并低报告数和高报告数，使曲线平滑。输入以下内容来验证这一假设：

```
In [145]: df.resample('W').sum().plot();
```

这生成了图 21-7 中的图表。高频振荡消失了。

![Image](img/21fig07.jpg)

*图 21-7：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州 COVID-19 相关每周死亡人数*

现在，让我们降采样到月度周期：

```
In [146]: df.resample('m').sum().plot();
```

这生成了图 21-8 中更加平滑的图表。


 
 ![Image](img/21fig08.jpg)

*图 21-8：2020 年 3 月 3 日至 2021 年 3 月 7 日期间德克萨斯州与 COVID-19 相关的月度死亡人数*

注意，你也可以按自定义周期进行降采样，例如`'4D'`表示每四天。

## 重采样时更改起始日期

到目前为止，我们在聚合区间时一直使用*默认*的原点（起始日期），但这可能会导致不期望的结果。下面是一个例子：

```
In [147]: raw_dict = {'2022-02-23 09:00:00': 100,
     ...:             '2022-02-23 10:00:00': 200,
     ...:             '2022-02-23 11:00:00': 100,
     ...:             '2022-02-23 12:00:00': 300}

In [148]: ts = pd.Series(raw_dict)

In [149]: ts.index = pd.to_datetime(ts.index)

In [150]: ts.resample('2H').sum()
Out[150]: 
2022-02-23 08:00:00 100
2022-02-23 10:00:00 300
2022-02-23 12:00:00 300
Freq: 2H, dtype: int64
```

尽管第一个数据点是在上午 9 点记录的，但重采样后的求和结果*从*上午 8 点开始。这是因为聚合区间的默认值是 0，导致两小时（`'2H'`）频率的时间戳为`00:00:00`、...、`08:00:00`、`10:00:00`等，跳过了`09:00:00`。

要强制输出范围从`09:00:00`开始，请将该方法的`origin`参数传递为`'start'`。现在它将使用实际的时间序列起点：

```
In [151]: ts.resample('2H', origin='start').sum()
Out[151]: 
2022-02-23 09:00:00 300
2022-02-23 11:00:00 400
Freq: 2H, dtype: int64
```

聚合从上午 9 点开始，正如预期的那样。

## 使用插值对不规则时间序列进行重采样

科学观测通常本质上是不规则的。毕竟，角马不会按照固定的时间表出现在水坑边。幸运的是，无论时间序列具有不规则频率还是固定频率，重采样的工作方式都是相同的。

与上采样一样，*规则化*时间序列会生成带有空值的新时间戳。之前，我们使用后向填充和前向填充来填补这些空白值。在下一个示例中，我们将使用 pandas 的`interpolate()`方法。

首先，生成一个以秒为分辨率的不规则间隔日期时间列表：

```
In [152]: raw = ['2021-02-23 09:46:48',
     ...:        '2021-02-23 09:46:51',
     ...:        '2021-02-23 09:46:53',
     ...:        '2021-02-23 09:46:55',
     ...:        '2021-02-23 09:47:00']
```

接下来，用一行代码创建一个 pandas 序列对象，其索引是转换为`DatetimeIndex`的日期时间字符串：

```
In [153]: ts = pd.Series(np.arange(5), index=pd.to_datetime(raw))

In [154]: ts
Out[154]: 
2021-02-23 09:46:48 0
2021-02-23 09:46:51 1
2021-02-23 09:46:53 2
2021-02-23 09:46:55 3
2021-02-23 09:47:00 4
dtype: int32
```

现在，以相同的分辨率（`'s'`）对这个时间序列进行重采样，并使用`'linear'`作为`method`参数调用`interpolate()`：

```
In [155]: ts_regular = ts.resample('s').interpolate(method='linear')

In [156]: ts_regular
Out[156]: 
2021-02-23 09:46:48 0.000000
2021-02-23 09:46:49 0.333333
2021-02-23 09:46:50 0.666667
2021-02-23 09:46:51 1.000000
2021-02-23 09:46:52 1.500000
2021-02-23 09:46:53 2.000000
2021-02-23 09:46:54 2.500000
2021-02-23 09:46:55 3.000000
2021-02-23 09:46:56 3.200000
2021-02-23 09:46:57 3.400000
2021-02-23 09:46:58 3.600000
2021-02-23 09:46:59 3.800000
2021-02-23 09:47:00 4.000000
Freq: S, dtype: float64
```

你现在拥有了每秒的时间戳，并且在原始数据点之间插入了新值。`method`参数还有其他选项，包括`nearest`、`pad`、`zero`、`spline`等。你可以在[`pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.interpolate.html`](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.interpolate.html)上了解它们。

## 重采样和分析不规则时间序列：一个二进制示例

让我们看一个处理不规则时间序列的实际例子。想象一下，你在制冷设备的压缩机上安装了一个传感器，以查看它在一天中的开启（1）和关闭（0）频率。

要构建这个玩具数据集，请在控制台中输入以下内容：

```
In [157]: import pandas as pd

In [158]: raw_dict = {'2021-2-23, 06:00:00': 0,
    ...:              '2021-2-23, 08:05:09': 1,
    ...:              '2021-2-23, 08:49:13': 0,
    ...:              '2021-2-23, 11:23:21': 1,
    ...:              '2021-2-23, 11:28:14': 0}

In [159]: ts = pd.Series(raw_dict)

In [160]: ts.index = pd.to_datetime(ts.index)

In [161]: ts.plot();
```

这会生成图 21-9 中的图表。注意，它没有反映数据的二进制（0 或 1）特性。

![Image](img/21fig09.jpg)

*图 21-9：压缩机开关数据的不规则时间序列图*

以其原始的、不规则的形式，数据难以可视化和处理。例如，如果你尝试检查上午 11 点时压缩机的状态，你会得到一个错误：

```
In [162]: ts['2021-02-23 11:00:00']
KeyError --snip--
```

问题在于序列索引不会即时进行插值。我们需要首先将数据重采样到一个"工作分辨率"，在这个例子中是秒：

```
In [163]: ts_secs = ts.resample('S').ffill()

In [164]: ts_secs
Out[164]:
2021-02-23 06:00:00 0
2021-02-23 06:00:01 0
2021-02-23 06:00:02 0
2021-02-23 06:00:03 0
2021-02-23 06:00:04 0
..
2021-02-23 11:28:10 1
2021-02-23 11:28:11 1
2021-02-23 11:28:12 1
2021-02-23 11:28:13 1
2021-02-23 11:28:14 0
Freq: S, Length: 19695, dtype: int64

In [165]: ts_secs.plot();
```

![Image](img/21fig10.jpg)

*图 21-10：重采样到一秒频率的时间序列图*

现在图表反映了数据的二进制"开关"特性，你可以提取上午 11 点时的状态：

```
In [166]: ts_secs['2021-2-23 11:00:00']
Out[166]: 0
```

要确定压缩机在该时间段内关闭和开启的秒数，请对序列调用`value_counts()`方法：

```
In [167]: ts_secs.value_counts()
Out[167]: 
0 16758
1 2937
dtype: int64
```

要确定压缩机在一天中开启的比例，只需将`value_counts()`在索引 1 处的输出除以一天的秒数：

```
In [168]: num_secs_per_day = 60 * 60 * 24

In [169]: print(f"On = {ts_secs.value_counts()[1] / num_secs_per_day}")
On = 0.033993055555555554
```

压缩机只运行了当天的百分之三。这隔热效果真不错！

## 滑动窗口函数

pandas 库提供了使用*滑动窗口*或指数衰减权重来转换时间序列的函数。这些函数对原始数据点进行平滑处理，使长期趋势更加明显。

*移动平均*是一种常用的时间序列技术，用于平滑噪声和间隙并揭示潜在的数据趋势。著名的例子是用于分析股票市场数据的 50 日和 200 日移动平均。

要计算移动平均，使用指定长度的"窗口"对`DataFrame`列中的行进行平均。窗口从最早的日期开始，每次向下滑动一个时间单位，然后重复此过程。以下是一个三日移动平均的例子，平均值以粗体显示：

```
 value
date 
2020-06-01             6     |
2020-06-02            20   | |
2020-06-03            36 | | |--> (6 + 20 + 36)/3 = 20.67
2020-06-04            33 | |--> (20 + 36 + 33)/3 = 29.67
2020-06-05            21 |--> (36 + 33 + 21)/3 = 30.0
```

要为"Downsampling"一节中第 650 页的 COVID 数据计算"月度"30 日移动平均，让我们首先将其重新导入为一个名为`df_roll`的新`DataFrame`，并替换异常值。（如果数据仍在内存中，你可以用`df_roll = df.copy()`代替接下来的五行）：


 
 ```
In [170]: df_roll = pd.read_csv("texas-history.csv",
    ...:                        usecols = ['date','deathIncrease'])

In [171]: df_roll = df_roll.sort_values('date', ascending=True)

In [172]: df_roll = df_roll.set_index(pd.DatetimeIndex(df_roll['date']))

In [173]: df_roll = df_roll.drop('date', axis=1)

In [174]: df_roll.loc['2020-7-27', 'deathIncrease'] = 239
```

接下来，为该 DataFrame 创建一个 `30_day_ma` 列，通过对 `deathIncrease` 列调用 `rolling()` 方法并传入 `30`，然后链式调用 `mean()` 方法来计算数值。最后调用 `plot()`：

```
In [175]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30).mean()

In [176]: df_roll.plot();
```

如图 21-11 所示，移动平均曲线比按月重采样产生的曲线（图 21-8）更平滑，但仍保留了一些周期性振荡。

![Image](img/21fig11.jpg)

*图 21-11：德克萨斯州 COVID 相关死亡人数及 30 天移动平均曲线*

默认情况下，平均值会标注在窗口的*末尾*，这使得平均曲线相对于每日数据看起来有所偏移。要将平均值标注在窗口的*中心*，请将 `True` 传递给 `rolling()` 方法的 `center` 参数：

```
In [177]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30,
                                                  center=True).mean()

In [178]: df_roll.plot();
```

现在，平均曲线中的峰值和谷值与原始数据更好地对齐，如图 21-12 所示。

![Image](img/21fig12.jpg)

*图 21-12：德克萨斯州 COVID 相关死亡人数及窗口区间中心标注的 30 天移动平均曲线*

你可以使用 `rolling()` 调用表 21-6 中的其他聚合方法。这里，我们对同一个 30 天滑动窗口调用标准差方法，并将其与其他列一起显示（图 21-13）：

```
In [179]: df_roll['30_std'] = df_roll.deathIncrease.rolling(30,
                                                  center=True).std()
In [180]: df_roll.plot();
```

![Image](img/21fig13.jpg)

*图 21-13：德克萨斯州 COVID 相关每日死亡人数的 30 天滑动窗口标准差和移动平均*

除了固定大小窗口的滚动平均外，pandas 还提供了使用扩展窗口（`expanding()`）、二元移动窗口（`corr()`）、指数加权函数（`ewm()`）以及用户自定义移动窗口函数（`apply()`）的方法。你可以在 DataFrame 的 *[`pandas.pydata.org/pandas-docs/stable/reference/frame.html`](https://pandas.pydata.org/pandas-docs/stable/reference/frame.html)* 和 Series 的 *[`pandas.pydata.org/pandas-docs/stable/reference/series.html`](https://pandas.pydata.org/pandas-docs/stable/reference/series.html)* 中了解这些方法。

## 检验你的知识

6. 与 pandas `Timestamp` 类相关联的索引结构是什么？

a. `datetime64`

b. `datetime64[ns]`

c. `TimedeltaIndex`

d. `DatetimeIndex`

7. 将 `'2021-2-23 00:00:00'` 转换为 pandas `Timestamp`。

8. 将上一个时间戳本地化到 `Europe/Warsaw` 时区。

9. 为 2021 年 5 月 1 日的每一小时创建一个 `PeriodIndex`。

10. 以下哪项是降采样的例子？

a. 分钟到秒

b. 分钟到小时

c. 年到周

d. 日到月

## 小结

时间序列表示以时间为索引的数据。原生 Python 和 pandas 都提供了特殊的"时间感知"数据类型和工具。这些工具让你能够轻松处理六十进制算术、时区转换、夏令时、闰年、日期时间绘图等问题。借助操作时间序列的能力，你可以获得数据洞察，解决原本难以处理的问题。

好了，*Python Tools for Scientists* 就到这里了。本书有一个简单的目标：让你作为一名科学家，能够使用 Python 快速上手。

如果你读完了这本书，你已经学会了如何使用 Anaconda 发行版设置计算机以进行科学研究，使用 conda 环境和专用项目文件夹组织项目，并熟悉了 Jupyter Qt console、Spyder、Jupyter Notebook 和 JupyterLab 等编码工具。如果你是 Python 新手，你现在已掌握了该语言的基础知识。你了解了许多重要的科学和可视化软件包，并且应该对如何在它们之间做出选择有一些想法。最后，你已经获得了 NumPy、Matplotlib、pandas、seaborn 和 scikit-learn 等关键库的实践经验。

展望未来，提升编程知识和技能的最佳方式是*做项目*，无论是为了工作还是娱乐。项目让你能够将庞大的 Python 宇宙分解为可管理的部分，迫使你将全部注意力集中在选定的任务组上，并增强你的信心。它们会带来你从未想过的问题，而寻找答案的过程将帮助你进一步自我教育。前进吧！

# 附录

## "检验你的知识"挑战的答案

![image](img/common.jpg)

### 第 7 章

1. False

2. c

3. c

4. 

```
In [22]: (42**0.5)**4

Out[22]: 1764.0000000000002
```

5. 

```
In [1]: 42 **= 2

  File "C:\Users\hanna\Local\Temp/ipykernel_24188/3589881457.py", line 1

    42 **= 2

    ^

SyntaxError: cannot assign to literal
```

6. a

7. 

```
In [1]: import math

In [2]: round(math.pi, 5)

Out[2]: 3.14159
```

8. 

```
In [1]: type((1, 2, 3))

Out[1]: tuple
```

9. False

10. String

11. a

12. 

```
print (

        """

         ^-------^

        |  >  <  |

         |  V   |

          \     /

            ---

        Hooty Hoot!

        """)
```

13. 

```
In [35]: secs = 1824

In [36]: minutes, seconds = ((int(secs / 60)), (int(secs % 60)))

In [37]: print(f'{secs} seconds = {minutes} minutes, {seconds} seconds')

1824 seconds = 30 minutes, 24 seconds
```

14. b（据说是英语中最长的连续辅音字符串）

15. d

16. c

17. 

```
In [1]: from string import punctuation

In [2]: punc = punctuation.replace('-','')

In [3]: caesar_said = 'Tee-hee, Brutus.'

In [4]: hyph_only = caesar_said.translate(str.maketrans('', '',punc))

In [5]: hyph_only

Out[5]: 'Tee-hee Brutus'
```

18. 

```
In [1]: 'impractical python projects'.title()

Out[1]: 'Impractical Python Projects'
```

### 第 8 章

1. a, b, d

2. b

3. c

4. 更改其名称

5. 

```
In [1]: x = 42

In [2]: del x
```

6. False

7. 

```
In [1]: print(input("Enter your first name: ")[::-1])

Enter your first name: Lee

eeL
```

8. 

```
In [1]: john == 'Harry'

Traceback (most recent call last):

File "<ipython-input-112-97bd679db026>", line 1, in <module>

john == 'Harry'

NameError: name 'john' is not defined
```

9. 

```
In [1]: a = 'Alice'

In [2]: b = 42

In [3]: c = a / b

Traceback (most recent call last):

File "C:\Users\hanna\AppData\Local\Temp/ipykernel_24188/2258966649.py",

line 1, in <module>

c = a / b

TypeError: unsupported operand type(s) for /: 'int' and 'str'
```

10. a

### 第 9 章

1. `IndexError`: tuple index out of range

2. `'!'`

3. 

```
In [1]: tup = ('Rust', 'R', 'Go', 'Julia'), ('Python')

In [2]: tup[1][1]

Out[2]: 'y'
```

4. a, b, c

5. 

```
In [1]: field_trip = 'pith helmet',

    ...:             'rock hammer',

    ...:             'hand lens',

    ...:             'hiking boots',

    ...:             'sunglasses'

In [2]: field_trip

Out[2]: ('pith helmet', 'rock hammer', 'hand lens', 'hiking boots',

'sunglasses')

In [3]: field_trip = field_trip[1:]

In [4]: field_trip

Out[4]: ('rock hammer', 'hand lens', 'hiking boots', 'sunglasses')
```

6. 

```
In [1]: patroni = []

In [2]: patroni.extend(['tiger', 'shark', 'weasel'])

In [3]: patroni

Out[3]: ['tiger', 'shark', 'weasel']
```

7. 

```
In [1]: patroni.clear()

In [2]: patroni

Out[2]: []
```

8. c

9. c

10. c

11. 集合会去除回旋镖中的重复值；每个唯一值只会出现一次。

12. c

13. True

14. c

15. a

16. b

17.


 
 ## 第 10 章

1. 四个空格

2. `False`

3.

```python
In [1]: while True:
   ...:     print('Heeelllllppppppp!!!!')
```

4. `a`, `b`

5.

```python
print('English to Pig Latin Translator')
VOWELS = 'aeiouy'

while True:
    word = input("Enter a word else enter '0' to stop: ")
    if word == '0':
        break
    if word[0] in VOWELS:
        pig_latin = word + 'way'
    else:
        pig_latin = word[1:] + word[0] + 'ay'
    print(f'\n{pig_latin}')
```

6.

```python
In [1]: while True:
   ...:      name = input('Enter your username: ')
   ...:      if name != 'Alice':
   ...:          continue
   ...:      while True:
   ...:          pwd = input('Enter your password: ')
   ...:          if pwd == 'Star Lord':
   ...:               break
   ...:          else:
   ...:               print('That password is incorrect')
   ...:      break
```

7.

```python
In [1]: count = 0

In [2]: while count < 5:
   ...:      print('Python')
   ...:      count += 1

Python
Python
Python
Python
Python
```

8.

```python
In [1]: print([i for i in range(1, 10) if i % 2 == 0])

[2, 4, 6, 8]
```

9.

```python
In [1]: for i in range(10, -1, -1):
   ...:      print(i)
   ...:

10
9
8
7
6
5
4
3
2
1
0
```

10.

```python
In [1]: words = ['age', 'moody', 'knock', 'adder', 'project', 'stoop',
'blubber']

In [2]: for word in words:
   ...:      middle = int(len(word) / 2)
   ...:      print(word[middle])

g
o
o
d
j
o
b
```

11.

```python
import random

answer = random.randint(1, 100)
guess = int(input('Guess a number between 1 and 100: '))
attempts = 1

while guess != answer:
    if guess > answer:
        print('You guessed too high.')
    else:
        print('You guessed too low.')
    guess = int(input('Guess again: '))
    attempts += 1

print('\nYou got it!')
print(f'It only took you {attempts} tries.')
```

12.

```python
import random

fortunes = ['Dogogone it, people LIKE you!',
            'You will learn a new coding skill today.',
            'You are a quick learner!',
            'Your wisdom makes you superior to others.']

misfortunes = ['Your eyes are like pools. Cesspools.',
               'Your ears are like flowers. Cauliflowers.',
               'Your breath would kill a thousand camels.',
               'Run up an alley and holler fish!']

print("""
      0 - Quit
      1 - A fortune cookie
      2 - A misfortune cookie
      """)

while True:
    choice = input('Choose a number from the menu: ')
    if choice.isdigit():
        choice = int(choice)    
        if choice == 0:
            print('Thanks for playing!')
            break    
        if choice == 1:
            print(random.choice(fortunes))
        elif choice == 2:
            print(random.choice(misfortunes))
    else:
        print('Choose from the menu options.')
```

### 第 11 章

1. `c`

2. `c`

3. `b`

4.

```python
In [1]: def vowel_voider():
   ...:      name = input("Enter your last name: ")
   ...:      new_name = ''
   ...:      vowels = 'aeiouy'
   ...:      for char in name:
   ...:          if char not in vowels:
   ...:               new_name += char
   ...:          else:
   ...:               continue
   ...:      return new_name
```

5.

```python
In [1]: def calc_momentum(*, mass, velocity):
   ...:      return mass * velocity

In [2]: calc_momentum(mass=10, velocity=50)

Out[2]: 500
```

6. `c`

7.

```python
In [1]: from random import uniform

In [2]: samples = [round(uniform(0, 50), 1) for x in range(10)]

In [3]: samples

Out[3]: [42.7, 37.8, 30.2, 35.0, 0.4, 35.1, 22.4, 9.8, 23.4, 30.0]
```

8.

```python
In [1]: nums = [3, 10, 16, 25, 88, 75]

In [2]: filtered = filter(lambda x: x % 5 == 0, nums)

In [3]: print(list(filtered))

[10, 25, 75]
```

9. `False`。在末尾调用 `main()` 可以授予它访问权限。

10. `c`

11.

```python
In [1]: G = 0.0000000000667

In [2]: def calc_force_gravity(mass1, mass2, radius):
   ...:      global G
   ...:      f = (G * mass1 * mass2) / radius**2
   ...:      return f
```

> **注意**
> 你也可以使用 `G = 6.67e-11`。

12.

```python
In [1]: import math

In [2]: dir(math)
```

13. `b`

14. `d`

15.

```python
In [1]: x = 25

In [2]: def use_x(x):
   ...:      print(x**2)

In [3]: use_x(x)

625

In [4]: def use_x():
   ...:      global x
   ...:      print(x**2)

In [5]: use_x()

625
```

### 第 12 章

1. `c`

2. `d`

3. `False`

4. `c`

5. 对象

6. `e`

7.

```python
In [1]: from pathlib import Path

In [2]: p = Path('.\\test1\\another_haiku.txt')

In [3]: p.rename('.\\test1\\haiku_2.txt')

Out[3]: WindowsPath('test1/haiku_2.txt')
```

8. 记住，Python 从 `0` 开始计数：

```python
In [93]: with open('haiku.txt') as f:
    ...:      f.seek(14)
    ...:      print(f.read())

Contemplating cherry trees
Strangers are like friends
                     --Issa
```

9. `c`

10. `True`

11. `True`

12. `c`

13.

```python
In [1]: import json

In [2]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [3]: capsules_data = json.dumps(crew)

In [4]: with open('capsules_data.json', 'w') as f:
   ...:      f.write(capsules_data)

In [5]: with open('capsules_data.json', 'r') as f:
   ...:      crew = json.load(f)

In [6]: for key in crew:
   ...:      if crew[key] == 1:
   ...:          seat = 'seat'
   ...:      else:
   ...:          seat = 'seats'
   ...:      print(f"The {key} capsule had {crew[key]} {seat}.")

The Mercury capsule had 1 seat.
The Gemini capsule had 2 seats.
The Apollo capsule had 3 seats.
```

14.

```python
In [1]: test = ["don't", "do"]

In [2]: test_json = json.dumps(test)

In [3]: test_json

Out[3]: '["don\'t", "do"]'

In [4]: test = ['don\'t', 'do']

In [5]: test

Out[5]: ["don't", 'do']

In [6]: test_json = json.dumps(test)

In [7]: test_json

Out[7]: '["don\'t", "do"]'
```

15. `d`

16. 假设当前工作目录为 `file_play`：

```python
In [1]: import shutil

In [2]: shutil.move('lines.txt', 'test1')

Out[2]: 'test1\\lines.txt'

In [3]: shutil.make_archive('.\\test1\\lines.txt', 'zip')

Out[3]: '.\\test1\\lines.txt.zip'
```

### 第 13 章

1. `b`

2. `c`

3. `True`

4. `c`

5.

```python
class Parrot():
    def __init__(self, name, color, age):
        self.name = name
        self.color = color
        self.age = age

    def squawk(self):
        print("\nSQUAWK!\n")

    def parroting(self):
        phrase = input("Enter something for parrot to repeat: ")
        print(f"\nSquawk! {phrase} Squawk!")

polly = Parrot('Polly', 'green', 80)
polly.squawk()
polly.parroting()
```

输出：

```
SQUAWK!

Enter something for parrot to repeat: Polly wants a cracker!
Squawk! Polly wants a cracker! Squawk!
```

6. `c`

7. `e`

8. `b`

9. `True`

10. `b`

11. `d`

12. `ship_display.py` 程序中的新代码以灰色高亮显示：

```python
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt

@dataclass
class Ship:
    '''Object for tracking a ship on a grid.'''
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'

garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))

VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]

def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2)  
    for ship in VISIBLE_SHIPS:
        plt.scatter(ship.location[0], ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
        plt.plot([ship1.location[0], ship2.location[0]],
                 [ship1.location[1], ship2.location[1]],
                 color='gray',
                 linestyle="--")
```


 
 ```markdown
    `plt.text((ship2.location[0]), (ship2.location[1] - 2), sep, c="gray")`  

    `plt.xlim(0, 30)`

    `plt.ylim([0, 30])`

    `plt.show()`

`for i in range(30):`

    `garcia.location = (20, i)`

    `plot_ship_dist(kobayashi, garcia)i)`

在 Spyder 中运行脚本之前，请前往 Plots 窗格并选择 `Mute inline plotting`（图 A-1）。这将强制绘图显示在 Plots 窗格中，而不是内联显示在控制台内。

![Image](img/Afig01.jpg)

*图 A-1：在 Spyder 的 Plots 窗格中选择 Mute inline plotting*

要关闭所有绘图，请点击 Plots 窗格工具栏上的大 `X` 图标。

作为挑战，看看能否让 Garcia 沿对角线穿过屏幕移动。

### 第 14 章

1. b

2. True

3. a, c

4. c

5. d

6. 

```
In [1]: import itertools

In [2]: help(itertools.product)
```

7. b, d

8. a, c

9. d

10. 

```
class Frigate():

    """A frigate class warship for use in a war game simulation.

    Attributes

        name (str): Name of the ship without a designation/registry.

        crew (int): Number of crew members.

        length_ft(int): Length of the ship in feet.

        tonnage (int): Weight of the ship in short tons (US).

        fuel_gals(int): Fuel tank capacity in US gallons.

        guns (int): Number of big guns.

        ammo (int): Number of rounds of ammo available.

        heading (int): The compass direction in which the bow is pointed.

        max_speed (float): Maximum speed of ship in knots.

        speed (float): Current speed of ship in knots.

    Methods defined here:

        __init__(self, name)

            Constructs all the necessary attributes for the ship object.

            Parameters

                name (str):

                    Name of the ship without a designation/registry.

        helm(self, heading, speed)

            Sets and displays ship's current heading and speed.

            Parameters

                heading (int):

                    The compass direction the bow is pointed.

                speed (float):

                    The current speed of the ship in knots.

            Returns

                None

        fire_guns(self)

            Prints "BOOM!" and decrements and prints remaining ammo.

            Parameters

                None

            Returns

                None

    """
```

### 第 18 章

1. c（数组可以容纳任意数量的维度）

2. d

3. b

4. e

5. 

```
In [1]: import numpy as np

In [2]: np.zeros((10, 10))
```

6. 

```
In [1]: import numpy as np

In [2]: arr2d = np.arange(30).reshape(5, 6)

In [3]: arr2d[::2]
```

7. 

```
In [4]: arr2d[1::2, 1::2]

In [5]: # also:

In [6]: arr2d[1:5:2, 1:6:2]
```

8. c

9. b

10. 4

11. 因为每个元素的字节大小由最大的元素（–10000）决定

12. c

13. b

14. c

15. c

### 第 19 章

1. c

2. True

3. d

4. c

5. 注：此解决方案使用 pyplot 方法。

```
In [1]: rockets = {'Atlas': 57, 'Falcon9': 70, 'Saturn V': 111, 'Starship':

120}

In [2]: plt.ylabel('Height (m)')

   ...: plt.bar(rockets.keys(), rockets.values(), width=0.3);
```

![Image](img/f0678-01.jpg)

6. False

7. 对于 pyplot 方法，使用 `suptitle()` 方法，如下所示：

`plt.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')`

对于面向对象风格，则如下所示：

`fig.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')`

8. 此解决方案使用面向对象风格：

```
In [64]: # Create dummy datasets:

    ...: x = np.random.normal(0, 1, 50).cumsum()

    ...: y = np.random.normal(0, 1, 50).cumsum()

    ...: z = np.random.normal(0, 1, 50).cumsum()

    ...:

    ...: # Make list of datasets and titles:

    ...: data = [x, y, z]

    ...: titles = ['Data X', 'Data Y', 'Data Z']

    ...:

    ...: # Create subplots:

    ...: fig, axs = plt.subplots(1, 3)

    ...: fig.tight_layout()

    ...:

    ...: # Loop through subplots and plot data using black crosses:

    ...: for i, ax in enumerate(axs):

    ...:     ax.set_title(titles[i])

    ...:     ax.plot(data[i], 'k+')
```

![Image](img/f0679-01.jpg)

**注意**

*你的绘图看起来会有所不同，因为数据是随机生成的。*

9. 此解决方案使用面向对象风格：

```
import numpy as np

import matplotlib.pyplot as plt

%matplotlib notebook

fig, ax = plt.subplots()

for _ in range(30):

    data = np.random.rand(4, 4)

    heat = ax.imshow(data)

    fig.canvas.draw()

    fig.canvas.flush_events()
```

![Image](img/f0680-01.jpg)

**注意**

*你的绘图看起来会有所不同，因为数据是随机生成的。*

10. 此解决方案使用面向对象风格：

```
import matplotlib.pyplot as plt

%matplotlib inline

def calc_data(t, pos, vel, dt):

    """Return time, position, and velocity of object falling in a vacuum."""

    time = []  # seconds

    position = []  # meters

    velocity = []  # meters per second

    for _ in range(15):  # Duration of fall in seconds.

        pos = pos + vel * dt

        vel = vel + -9.81 * dt  # 9.81 m/s**2 for Earth gravity.

        t += dt

        position.append(pos)

        velocity.append(abs(vel))  # Convert to absolute value.

        time.append(t)

    return time, position, velocity

time, position, velocity = calc_data(t=0, pos=0, vel=0, dt=1)

# Set up plot:

fig, ax1 = plt.subplots()

ax2 = ax1.twinx()  # Share the x-axis with ax.

ax1.set_xlabel('Time (sec)')

ax1.set_ylabel('Distance (m)', color='green')

ax2.set_ylabel('Velocity (m/s)', color='red')

ax2.invert_yaxis()  # So larger numbers plot toward bottom.

# Plot data:

ax1.plot(time, position, 'go', label='Position')

ax1.legend()

ax2.plot(time, velocity, 'red', label='Velocity')

ax2.legend(loc='lower left');
```

![Image](img/f0681-01.jpg)

### 第 20 章

1. a, b, d

2. False

3. 

```
import pandas as pd

animals = {'canines': ['husky', 'poodle', 'bulldog'],

           'felines': ['Siamese', 'Persian', 'Maine Coon'],

           'cetaceans': ['humpback', 'sperm', 'right']}

df = pd.DataFrame(animals)

df.rename(columns={'cetaceans': 'whales'}, inplace=True)

df.head()
```

|  | canines | felines | whales |

| --- | --- | --- | --- |

| 0 | husky | Siamese | humpback |

| 1 | poodle | Persian | sperm |

| 2 | bulldog | Maine Coon | right |

4. 

```
df.head(1)
```

|  | canines | felines | whales |

| --- | --- | --- | --- |

| 0 | husky | Siamese | humpback |

5. 

```
df_t = df.T

df_t
```

|  | 0 | 1 | 2 |

| --- | --- | --- | --- |

| canines | husky | poodle | bulldog |

| felines | Siamese | Persian | Maine Coon |

| whales | humpback | sperm | right |

6. b 和 c

7. c

8. c

9. c

10. b 和 d

### 第 21 章

1. b

2. c 和 d

3. c

4. c

5. d

6. d

7. 

```
In [1]: import pandas as pd

In [2]: date = '2021-2-23 00:00:00'

In [3]: dt = pd.to_datetime(date)

In [4]: dt

Out[4]: Timestamp('2021-02-23 00:00:00')
```

8. 

```
In [1]: import pandas as pd

In [2]: dt_warsaw = dt.tz_localize('Europe/Warsaw')

In [3]: dt_warsaw

Out[3]: Timestamp('2021-02-23 00:00:00+0100', tz='Europe/Warsaw')
```

9. 

```
In [1]: import pandas as pd

In [2]: hours = pd.period_range(start='2021-5-1',

   ...:                               periods=24,

   ...:                               freq='H')

In [3]: hours

Out[3]:

PeriodIndex(['2021-05-01 00:00', '2021-05-01 01:00', '2021-05-01 02:00',

             '2021-05-01 03:00', '2021-05-01 04:00', '2021-05-01 05:00',

             '2021-05-01 06:00', '2021-05-01 07:00', '2021-05-01 08:00',

             '2021-05-01 09:00', '2021-05-01 10:00', '2021-05-01 11:00',

             '2021-05-01 12:00', '2021-05-01 13:00', '2021-05-01 14:00',

             '2021-05-01 15:00', '2021-05-01 16:00',Comparison with '2021-05-01 17:00',

             '2021-05-01 18:00', '2021-05-01 19:00', '2021-05-01 20:00',

             '2021-05-01 21:00', '2021-05-01 22:00', '2021-05-01 23:00'],

            dtype='period[H]')
```

10. b 和 d

## 索引

### 符号

`=`（赋值）运算符，177
```


 
 `\` (反斜杠转义字符), 190–191

`()` (调用运算符), 284

`**` (合并字典) 运算符, 252

`/` (除法) 运算符, 176

`//` (整除) 运算符, 176

`#` (井号) 符号, 378

`\` (续行符), 189

`%` (取模) 运算符, 176

`+` (加号)

加法运算符, 176

字符串连接运算符, 192

`**` (幂) 运算符, 177

`*` (展开) 运算符, 226, 228

`*` (字符串复制) 运算符, 192

`-` (减法) 运算符, 176

`@` (语法糖) 符号, 363–364

### A

绝对路径, 319–320

抽象, 283

访问

数组属性, 504–506

数据类型, 185

访问模式, 325–326

二进制文件的, 335

shelves 的, 337

*k*-NN 中的预测准确率, 615–616

`accuracy_score()` 方法, 615

`add_axes()` 方法, 567

添加

JupyterLab 中的控制台, 152–153

笔记本中的图像, 107–109

键值对, 251

列表项, 231–232

笔记本中的文本, 102–104

加法运算符 (`+`), 176

NumPy 中的聚合函数, 529, 531–533

pandas 中的聚合方法, 650

NumPy 中的内存分配, 496

Altair, 429–456

Anaconda

组件, 7–9

生态系统, 397–398

安装

在 Linux 上, 12–13

在 macOS 上, 11–12

空间需求, 9

在 Windows 上, 9–11

Anaconda, Inc., 9

Anaconda Navigator

社区标签页, 17–18

conda 环境, 24–34

备份, 33

创建, 25–26

复制, 33

包管理, 27–33

移除, 34

环境标签页, 15–17

文件菜单, 18–19

主页标签页, 13–14

JupyterLab, 安装和启动, 140–142

Jupyter Notebook, 安装和启动, 95

Jupyter Qt 控制台, 安装和启动, 51–52

启动, 13, 25

学习标签页, 17

用途, 13

Spyder, 安装和启动, 62–63

[Anaconda.org](http://Anaconda.org), 9

Anaconda Prompt. *参见* CLI

动画绘图, 569–573

ANN (人工神经网络), 406

匿名函数. *参见* lambda 函数

Apache Spark, 418

`append()` 方法, 231–232

`apply_along_axis()` 函数, 532

应用样式表, 578–580

`arange()` 函数, 499–501

参数

异常中的, 276

函数的, 285–286

位置和关键字, 286–287

Armstrong, Joe, 348

`array()` 函数, 497

数组, 491–492

访问属性, 504–506

广播, 526–527

创建, 494–504

`arange()` 函数, 499–501

`array()` 函数, 497

相关函数, 494

`linspace()` 函数, 501–502

预填充的, 502–504

用维度和形状描述, 492–494

展平, 519–520

递增和递减, 528

索引和切片

布尔索引, 515–517

多维数组, 511–514

一维数组, 507–509

二维数组, 509–511

连接, 521–522

矩阵点积, 527–528

打印, 497

用途, 492

读写数据, 533–535

重塑, 518–519

分割, 522–524

转置, 520–521

向量化, 524–526

人工智能, 分支, 405

人工神经网络, 406

Artist 对象 (Matplotlib), 542

`asfreq()` 方法, 644

赋值变量, 177, 203–206

赋值运算符 (`=`), 177

`astimezone()` 方法, 634

属性, 347

数组的属性, 访问, 504–506

定义类, 350–352

增强赋值运算符, 178

Spyder 编辑器窗格中的自动补全文本, 84

datetime 模块中的感知对象, 633–636

Axes 对象 (Matplotlib), 538–539, 560–561

### B

在 Anaconda Navigator 中备份 conda 环境, 33

反斜杠转义字符 (`\`), 190–191

基类, 355

基本条件, 297

基础环境, 23

Beautiful Soup, 414

Bednar, James, 93, 422

最佳实践, 变量命名, 209–211

`bfill()` 方法, 649


 
二进制文件，访问模式，335

NumPy 中的二元通用函数，530–531

Binder，129–130，448

绑定。*参见* 变量赋值

块注释，380

代码块，259–260

Bokeh，430–456

仪表板，446

地理空间数据，484

布尔数据类型，215

布尔索引，515–517

布尔运算符，263–264

Bowtie，446

`boxplot()` 方法，603–604

分支，258

`break` 语句，270

广播，508，526–527

内置数据类型，184–185

内置函数，290–292

内置模块，311–313

### C

调用

函数，284

实例方法，353–355

调用运算符 `()`，284

统计地图，465

Cartopy，464–465

变量的大小写敏感性，209

打开文件时捕获异常，342–343

分类数据，转换为数值数据，610–612

悬链线，542

单元格。*参见* 特定类型的单元格（代码、Markdown、输出等）

链式赋值，205–206

更改

运行时配置参数，574–576

开始日期，656

通道，定义，16

笔记本中的检查点，109

选择

深度学习框架，408

地理空间库，484–487

图像处理库，410

自然语言处理库，412

绘图库，450–456

Jupyter Qt 控制台中的语法样式，53–54

循环依赖，309

类属性，350

类，347–348

数据类，361–362

装饰器，362–364

定义，365–368

优化，372–373

使用类绘图，368–370

初始化后处理，370–372

定义，349–352，364–365

类的文档字符串，386–387

继承，355–359

实例方法

调用，353–355

定义，352–353

实例化对象，353–355，357–358

对象控制，359–361

分类问题，587。*另见* Palmer Penguins 项目

类模块，创建，373–375

清理包缓存，48

清除

IPython 控制台（Spyder）中的命名空间，76–77

JupyterLab 中的工作区，157

CLI

conda 环境，34–48

清理包缓存，48

创建，36–37

复制和共享，44–46

命令列表，35

包管理，39–44

移除，47

恢复，46–47

存储位置，37–39

扩展，安装，169–170

JupyterLab，安装和启动，142

Jupyter Notebook，安装和启动，96

Jupyter Qt 控制台，安装和启动，52–53

启动，34

Spyder，安装和启动，63–64

克隆。*参见* 复制 conda 环境

`close()` 方法，326

关闭

文件，326，329–330

笔记本，109

货架，338

工作区，在 JupyterLab 中，157

代码分析窗格（Spyder），85–86，391–395

代码块，259–260

代码单元格，101

编辑器窗格（Spyder）中，81–83

JupyterLab 中，150–152

Jupyter Notebook 中，104–106

代码仓库，共享笔记本，125–128

Colab，131

集合控制循环，264

色盲，578

列，在 pandas 中重命名，590–591

`column_stack()` 函数，522

合并

字典，252

序列合并为字典，248–249

集合，244

命令行界面。*参见* CLI

Jupyter Notebook 中的命令模式键盘快捷键，110–111

Jupyter Notebook 中的命令面板，112

命令（conda）

环境管理，35

包管理，39

命令 shell，定义，2

注释，210，377，378–382

注释掉代码，381

内联注释，380–381

多行注释，380

单行注释，379

社区选项卡（Anaconda Navigator），17–18

比较运算符，214–217

推导式，271–274

计算机视觉库，409

具体路径，320

conda，8–9

pip 和，24

提示符，更改，38–39

conda 配置文件，38

conda 环境管理器，用途，22


 
 # conda 环境

在 Anaconda Navigator 中，15–17，24–34

备份，33

创建，25–26

复制，33

包管理，27–33

移除，34

基础环境，23

使用 CLI，34–48

清理包缓存，48

创建，36–37

复制和共享，44–46

命令列表，35

包管理，39–44

移除，47

恢复，46–47

存储位置，37–39

定义，9

JupyterLab，安装，140–143

Jupyter Notebook，安装，94–97

组织，22–23

Palmer Penguins 项目设置，587–588

用途，21

Spyder，安装，66–68

`conda info` 命令，23

conda 包管理器，用途，23

条件控制循环，264

流程控制语句中的条件，259

配置 Spyder 界面，64–66

控制台，在 JupyterLab 中添加，152–153

常量，209，295

## 容器数据类型

字典，246–256

列表，220

列表，229–238

集合，239–246

元组，220–229

Contextily，462–463

`continue` 语句，270

控制语句。*参见* 流程控制语句

将字符串转换为日期和时间，630–631

协调世界时，633

## 复制

在 JupyterLab 的笔记本之间复制单元格，158–159

列表，235–237

`copy()` 方法，236

`copy` 模块，237

相关性，量化，608–609

`corr()` 方法，608–609

在 DataFrames 中计数，600–601

`count()` 方法，196

`countplot()` 方法，597–601

`cross_validate()` 方法，618

交叉验证，616–620

cufflinks，435

当前日期和时间，获取，626–627

Matplotlib 中的当前图形，546

当前工作目录，317–319

自定义扩展，在 JupyterLab 中创建，171

自定义小部件，121–122

### D

Dash，433，446–447

## 仪表板

Dash，446–447

Panel，449–450

Streamlit，447–448

Voilà，448–449

Dask，404，416–418，441

## 数据

以 JSON 格式加载，341

请求数据，413–418

以 JSON 格式保存，340

数据库，336

## 数据类

数据类，361–362

装饰器，362–364

定义，365–368

优化，372–373

使用数据类绘图，368–370

初始化后处理，370–372

`dataclass` 模块，361–362

## DataFrames

DataFrames，403，585–586

将分类数据转换为数值数据，610–612

计数，600–601

描述，596–597

显示，590–591

重复值，592

缺失值，592–596

量化相关性，608–609

重新索引，595–596

使用 scikit-learn 进行数据归一化，613–615

## 数据序列化

使用 `json` 模块，339–342

使用 `pickle` 模块，334–336

pickle 与 JSON 的比较，334

## 数据集

数据集。*参见* DataFrames；Palmer Penguins 项目

探索，596–609

加载，589–590

在 seaborn 中，589

大小，451

用于训练算法，612–613

Datashader，441–443

数据结构。*参见* 数组

## 数据类型

访问，185

布尔型，215

内置类型，184–185

容器，列表，219–220

`datetime` 模块中的类型，627

字典，246–256

浮点数，186–189

整数，185–186

列表，229–238

NumPy 中的类型，495

集合，239–246

字符串，189–200

元组，220–229

类型转换，186–187

## 数据可视化

仪表板，445–450

Dash，446–456

Panel，449–450

Streamlit，447–448

Voilà，448–449

## 地理空间库

Bokeh，484

Cartopy，464–465

选择，484–487

folium，470–473


 
 `GeoPandas`, 460–464

`Geoplot`, 465–467

`GeoViews`, 476–479

`ipyleaflet`, 473–476

`KeplerGL`, 479–481

列表，459

`Plotly`, 467–469

用途，458

`pydeck`, 481–484

绘图库，419–420

`Altair`, 429–430

`Bokeh`, 430–456

选择，450–456

`Datashader`, 441–443

`HoloViews`, 436–441

用于信息可视化，421

`Matplotlib`, 422–456, 537–538

`Mayavi`, 443–445

`pandas` 绘图 API，428–456

`Plotly`, 431–436

`seaborn`, 424–456

径向可视化，605–608

类型，420–445

数据整理，413

日期偏移量（`pandas`），636, 645

`date_range()` 方法，640–642

`pandas` 中的日期范围，640–642

`DatetimeIndex` 类（`pandas`），637

`datetime()` 方法，627–628

`datetime` 模块，626

将字符串转换为日期和时间，630–631

当前日期和时间，626–627

数据类型，627

持续时间，627–628

格式化日期和时间，628–630

使用其绘图，632–633

时间戳，627–628

时区，633–636

日期时间（`pandas`），636

`dbm` 模块，336

调试器窗格（`Spyder`），90

调试，定义，3, 90

`decimal` 模块，186

装饰器，362–364

递减数组，528

`deepcopy()` 方法，237

深度学习框架，406–407

创建默认键值，252–253

默认参数，287–288

定义

类，349–352, 364–365

代码单元

在编辑器窗格（`Spyder`）中，81–83

在 `JupyterLab` 中，150–152

在 `Jupyter Notebook` 中，104–106

数据类，365–368

函数，284–285

实例方法，352–353

`def` 关键字，284

删除。*参见* 移除

`split()` 方法中的分隔符，198

依赖

循环，309

定义，8, 23

递归深度，298

派生类，355

`describe()` 方法，597

描述 `DataFrames`，596–597

反序列化，334

设计函数，298–299

`dict()` 函数，248

字典，246–256

合并，252

将序列合并为字典，248–249

创建，247–248

创建空字典，249

函数和方法，249–250

键值对

添加，251

移除，252

键值

创建默认值，252–253

检索，251

打印，254–255

检索内容，250–251

反向查找，253–254

排序，254

字典推导式，273–274

`difference()` 方法，243

查找集合之间的差异，243

数组维度，492–494

目录

当前工作目录，317–319

`Jupyter notebooks` 的目录，98–100, 144–145

`Spyder` 项目文件的目录，69–72

目录路径

绝对和相对，319–320

命名，316

规范化，319

`os` 模块，317–319

`pathlib` 模块，320–322

`shutil` 模块，322–324

`dir()` 函数，306

禁用日志记录，280

显示

`DataFrames`，590–591

在 `JupyterLab` 中显示图像文件，153–154

除法运算符（`/`），176

文档字符串，74, 377, 382–395

类的文档字符串，386–387

格式，392

函数和方法的文档字符串，387–388

模块的文档字符串，384–386

在 `Spyder` 代码分析窗格中，391–395

更新，388–391

`doctest` 模块，388–391

文档，377–378

注释，378–382

文档字符串，382–395

使用 `JupyterLab` 文本编辑器，164–165

`dot()` 函数，528

点号表示法，180

矩阵点积，527–528

下载笔记本，123–125

`pandas` 中的时间序列降采样，650–656

`drop_duplicates()` 方法，592

`dropna()` 方法，594


 
 `dstack()` 函数, 522

dtypes。 *参见* 数据类型

dunder（双下划线）方法, 351, 365

`duplicated()` 方法, 592

重复项

数据集中的, 592

查找, 243–244

复制 conda 环境

在 Anaconda Navigator 中, 33

使用 CLI, 44–46

datetime 模块中的持续时间, 627–628

动态类型, 184, 211

### E

Earth Engine, 483–484

Jupyter Notebook 中的编辑模式键盘快捷键, 111–112

编辑器窗格（Spyder）, 78–84

自动补全文本, 84

定义代码单元, 81–83

设置运行配置, 83–84

使用它编写程序, 78–81

`elif` 子句, 260–262

`else` 子句, 259, 260–262

嵌入小部件, 122

创建空字典, 249

`empty()` 函数, 503

在 Jupyter Notebook 中启用扩展, 113–115

行尾（EOL）标记, 329

`enumerate()` 函数, 269

创建环境文件, 44–46

环境。 *参见* conda 环境

环境选项卡（Anaconda Navigator）, 15–17

错误消息, 182–183

错误，忽略, 277–278

转义序列, 190–191

使用小部件处理事件, 120–121

异常

打开文件时捕获, 342–343

处理, 274–278

忽略错误, 277–278

`try` 和 `except` 语句, 274–276

引发, 182–183, 274, 276–277

`except` 语句, 274–276

探索

数据集, 596–609

JupyterLab 中的模拟, 154–155

指数运算符（`**`）, 177

表达式

赋值变量, 204

定义, 176

生成器, 302

数学。 *参见* 数学表达式

三元, 262

`extend()` 方法, 231

可扩展性，定义, 3

可扩展标记语言（XML）, 343

扩展管理器, 166–169

扩展

JupyterLab 中的

创建自定义, 171

使用 CLI 安装和管理, 169–170

使用扩展管理器安装和管理, 166–169

列表, 165–166

Jupyter Notebook 中的, 113–115

### F

分面图, 435

`ffill()` 方法, 648

Figure 对象（Matplotlib）, 538–539

方法, 559–560

文件菜单（Anaconda Navigator）, 18–19

文件。 *参见* 文本文件

访问二进制文件, 335

关闭, 326, 329–330

打开，捕获异常, 342–343

填充数据集中的缺失值, 594–595

`fillna()` 方法, 594, 650

`filter()` 函数, 300

查找

集合之间的差异, 243

集合中的重复项, 243–244

列表索引, 233–234

数据集中的缺失值, 593

包

Anaconda Navigator 中的, 27–30

使用 CLI, 40–42

展平数组, 519–520

`flatten()` 方法, 519

`float()` 函数, 187

浮点数, 186–189

转换为/从整数转换, 186–187

四舍五入, 187–189

地板除运算符（`//`）, 176

流程控制语句, 258

`if` 语句, 258–264

循环, 264–274

执行流程, 258

函数和, 292–297

追踪, 278–281

文件夹。 *参见* 目录

folium, 470–473

文档字符串的格式, 392

格式化

日期和时间, 628–630

字符串, 192–194, 206

`for` 语句, 267–269

时间序列的频率, 641

From Data to Viz 网站, 456

`fromkeys()` 方法, 253

`frozenset()` 函数, 245–246

创建冻结集合, 245–246

有返回值函数, 285

f-字符串, 192–194, 206

`full()` 函数, 503

`FuncAnimation` 类（Matplotlib）, 569, 571–573

函数, 283。 *参见* 方法

赋值变量, 204–205

基本条件, 297

内置, 290–292

调用, 284

创建, 253

创建数组

`arange()` 函数, 499–501

`array()` 函数, 497

`linspace()` 函数, 501–502

列表, 494

预填充, 502–504

默认参数, 287–288

定义, 284–285

设计, 298–299

字典的, 249–250

文档字符串, 387–388


 
执行流程，292–297

生成器，300–303

全局变量，294–295

lambda，299–300

列表的函数，230–231

`main()`，295–297

math 模块，179–181

命名空间和作用域，293–294

命名，290

NumPy 中的函数

聚合函数，531–533

伪随机数，533

通用函数，529–531

参数和实参，285–286

位置参数和关键字参数，286–287

递归，297–298

返回值，289

集合的函数，241–242

元组的函数，222

### G

垃圾回收，203

生成器表达式，302

生成器，300–303

Gensim，412

GeoPandas，460–464

Geoplot，465–467

地理空间数据，457–458

地理空间库

Bokeh，484

Cartopy，464–465

选择，484–487

folium，470–473

GeoPandas，460–464

Geoplot，465–467

GeoViews，476–479

ipyleaflet，473–476

KeplerGL，479–481

列表，459

Plotly，467–469

用途，458

pydeck，481–484

GeoViews，476–479

GeoVis，420

`getcwd()` 函数，309

`get_dummies()` 方法，600, 611

`get()`__":
        " 方法，251

Gist，分享笔记本，125–128

GitHub，分享笔记本，125–128

全局作用域，293–294

`global` 语句，295

全局变量，294–295

球状星团，144

Google Earth Engine，483–484

`GridSearchCV` 类（scikit-learn），620–622

`GridSpec` 类，创建多面板显示，549–555, 564–567

`groupby()` 方法，600

### H

处理

使用小部件处理事件，120–121

异常，274–278

忽略错误，277–278

`try` 和 `except` 语句，274–276

`hash()` 函数，240

井号（`#`），378

哈希表，239

HDF5（分层数据格式），343

`head()` 方法，591, 596, 651

seaborn 中的热力图，608–609

辅助库，413–418

帮助菜单（Jupyter Notebook），109–110

帮助窗格（Spyder），72–74

Heroku，448

分层数据格式（HDF5），343

IPython 控制台中的历史窗格（Spyder），77

HoloViews，436–`441`

HoloViz，441

`home()` 方法，322

主页选项卡（Anaconda Navigator），13–14

`hsplit()` 函数，523

`hstack()` 函数，522

HTML（超文本标记语言），413

HTTP（超文本传输协议），413

hvPlot，440–441, 462

超参数，616, 620–622

### I

变量的标识，202–203

IDE（集成开发环境），定义，2, 3

`idxmax()` 方法，618, 653

`if` 语句，258–264

布尔运算符，263–264

代码块，259–260

`elif` 子句，260–262

`else` 子句，259, 260–262

三元表达式，262

忽略错误，277–278

图像文件，在 JupyterLab 中显示，153–154

图像处理库，409

图像，在笔记本中添加，107–109

字符串的不可变性，197

导入

模块，179, 304–306

包，589

数组递增，528

索引

查找列表项的索引，233–234

序列中的索引，584–585

索引

数组

布尔索引，515–517

多维数组，511–514

一维数组，507–509

二维数组，509–511

pandas 中的时间序列索引，646–647

`index()` 方法，233–234

InfoVis 绘图库，420

Altair，429–430

Bokeh，430–431

Datashader，441–443

HoloViews，436–441

列表，421

Matplotlib，422–423

pandas 绘图 API，428–429

Plotly，431–436

seaborn，424–428

继承，355–359

初始化方法，351

`__init__()` 方法，351


 
行内注释, 380–381

`in` 运算符, 196

`input()` 函数, 213–214

插入列表项, 232

`insert()` 方法, 232

嵌入绘图, 567–568

无关紧要的变量, 212

检查模块, 306–307

## 安装

Anaconda

在 Linux 上, 12–13

在 macOS 上, 11–12

空间需求, 9

在 Windows 上, 9–11

扩展

使用 CLI, 169–170

使用扩展管理器, 166–169

在 Jupyter Notebook 中, 113

`ipywidgets`, 115–116, 170–171

JupyterLab, 140–143

使用 Anaconda Navigator, 140–142

使用 CLI, 142

Jupyter Notebook, 94–97

使用 Anaconda Navigator, 95

使用 CLI, 96

Jupyter Qt 控制台

使用 Anaconda Navigator, 51–52

使用 CLI, 52–53

包

在 Anaconda Navigator 中, 27–30

使用 CLI, 40–42

使用 `conda` 和 `pip`, 24

RISE 扩展, 132–133

`seaborn`, 50

Spyder

使用 Anaconda Navigator, 62–63

使用 CLI, 63–64

用于 `conda` 环境和包, 66–68

实例属性, 351

## 实例方法

调用, 353–355

定义, 352–353

实例化对象, 353–355, 357–358

实例化, 351

整数, 185–186

与浮点数相互转换, 186–187

集成开发环境（IDE）, 定义, 2, 3

`interact` 类, 创建控件, 116–118

`interactive` 类, 创建控件, 118–119

交互式 Python（IPython）, 2

## Matplotlib 的接口, 539–540

面向对象, 555–557

`pyplot`, 539–541

驻留, 205–206

`interpolate()` 方法, 656–657

pandas 中的插值, 656–660

`intersection()` 方法, 243–244

`int()` 函数, 187

内省, 定义, 4

调用, 对象, 284

`ipyleaflet`, 473–476

## IPython 控制台（Spyder）, 74–77

清除命名空间, 76–77

历史记录窗格, 77

内核, 76

输出和绘图, 75

IPython（交互式 Python）, 2

IPython 笔记本。`见` 笔记本

`ipywidgets`, 安装, 115–116, 170–171

pandas 中的不规则时间序列, 656–660

`isinstance()` 函数, 185

`isnull()` 方法, 595

`issubset()` 方法, 245

`issuperset()` 函数, 245

`items()` 方法, 250–251, 339

可迭代对象, 220

### J

连接数组, 521–522

`join()` 方法, 228

`jointplot()` 方法, 604–605

Jovian, 131

JSON（JavaScript 对象表示法）, 334

数据

加载, 341

保存, 340

元组, 保存, 341–342

`json.dumps()` 方法, 254, 340

`json` 模块, 339–342

与 `pickle` 对比, 334

Jupyter, 3

JupyterDash, 446

Jupyter-gmaps, 476

JupyterHub, 2, 131

## JupyterLab, 94

代码单元格, 定义, 150–152

控制台, 添加, 152–153

定义, 2

扩展, 3

创建自定义, 171

使用 CLI 安装和管理, 169–170

使用扩展管理器安装和管理, 166–169

列表, 165–166

图像文件, 显示, 153–154

安装, 140–143

使用 Anaconda Navigator, 140–142

使用 CLI, 142

与 Jupyter Notebook 对比, 140

左侧边栏, 147–148

Markdown 单元格, 149–150

菜单栏, 146–147

导航, 145–146

笔记本

在之间复制单元格, 158–159

创建, 148

命名, 149

打开多个, 156

共享, 171

项目文件夹, 创建, 144–145

用途, 139

模拟, 探索, 154–155

单文档模式, 160

同步视图, 创建, 158

文本编辑器

使用文档, 164–165

在笔记本中运行脚本, 163–164

在终端中运行脚本, 162–163

编写脚本, 161–162

控件, 170–171

工作区

清除, 157

关闭, 157

保存, 156–157

## Jupyter Notebook。`另见` 笔记本

命令面板, 112

定义, 2


 
扩展功能，113–115

帮助菜单，109–110

安装，94–97

使用 Anaconda Navigator，95

使用 CLI，96

与 JupyterLab 对比，140

键盘快捷键，110–112

导航，100–101

Palmer Penguins 项目设置，587–588

用途，93–94

小部件，115

手动创建，119–120

使用 `interact` 类创建，116–118

使用 `interactive` 类创建，118–119

自定义，121–122

嵌入，122

处理事件，120–121

安装 `ipywidgets`，115–116

Jupyter Notebook 查看器，分享笔记本，128–129

Jupyter Qt 控制台

定义，2

安装和启动

魁北克

使用 Anaconda Navigator，51–52

使用 CLI，52–53

作为交互式，53

键盘快捷键，54–55

多行编辑，58–59

打印和保存，56–58

用途，49

语法高亮，53

语法样式，选择，53–54

标签页和内核选项，55

### K

`KeplerGL`，479–481

`Keras`，407–418

核密度估计（KDE），604

内核菜单（Jupyter Notebook），检查和运行笔记本，123

内核

定义，4

在 IPython 控制台（Spyder）中，76

在 Jupyter Qt 控制台中，55

重启，310

键盘快捷键

在 Jupyter Notebook 中，110–112

在 Jupyter Qt 控制台中，54–55

`keys()` 方法，250–251，338

键值对

添加，251

创建默认值，252–253

删除，252

检索，251

关键字参数，286–287

*k*-NN（*k* 近邻），609–622

将分类数据转换为数值数据，610–612

数据归一化，613–615

优化

使用交叉验证，616–620

使用 `GridSearchCV` 类，620–622

预测准确率，615–616

运行，615–616

训练数据集，612–613

### L

lambda 函数，299–300

启动

Anaconda Navigator，13，25

CLI，34

JupyterLab

使用 Anaconda Navigator，140–142

使用 CLI，142

Jupyter Notebook

使用 Anaconda Navigator，95

使用 CLI，96

Jupyter Qt 控制台

使用 Anaconda Navigator，51–52

使用 CLI，52–53

Spyder

使用 Anaconda Navigator，62–63

使用 CLI，63–64

从开始菜单，64

惰性求值，300

学习选项卡（Anaconda Navigator），17

左侧边栏（JupyterLab），147–148

`len()` 函数，223–224

元组长度，223–224

库

`Beautiful Soup`，414

用于计算机视觉（图像处理），409

仪表板

`Dash`，446–447

列表，446

`Panel`，449–450

`Streamlit`，447–448

`Voilà`，448–449

`Dask`，416–418

深度学习框架，406–407

定义，8

地理空间库

`Bokeh`，484

`Cartopy`，464–465

选择，484–487

`folium`，470–473

`GeoPandas`，460–464

`Geoplot`，465–467

`GeoViews`，476–479

`ipyleaflet`，473–476

`KeplerGL`，479–481

列表，459

`Plotly`，467–469

用途，458

`pydeck`，481–484

辅助库，413–418

`Keras`，407

列表，400

用于机器学习，404–406

用于自然语言处理，411–412

`NLTK`，411–412

`NumPy`，401–418

`OpenCV`，409–410

`pandas`，403–404

`Pillow`，410

绘图库，419–420

`Altair`，429–456

`Bokeh`，430–456

选择，450–456

`Datashader`，441–443

`H Aren`，436–441

`Matplotlib`，422–456，537–538

`Mayavi`，443–445

pandas 绘图 API，428–456

`Plotly`，431–436

`seaborn`，424–456

`PyTorch`，408

用于正则表达式，415–416

`requests`，413–414

`scikit-image`，410

`scikit-learn`，404–407


 
 SciPy, 401

spaCy, 412

statsmodels, 406

SymPy, 402–403

TensorFlow, 407

行续字符（`\`）, 189

`lineplot()` 方法, 619

`linspace()` 函数, 501–502

Linux，Anaconda 安装, 12–13

列表推导式, 272–273

`list()` 函数,  Jas, 251

列表, 229–238

向列表中添加元素, 231–232

修改元素值, 233

检查成员资格, 237–238

转换为列表数据类型, 230

复制, 235–237

创建, 230

查找元素索引, 233–234

相关函数和方法, 230–231

插入元素, 232

删除元素, 232–233

排序, 234–235

`load_dataset()` 方法, 590

`load()` 函数, 534

加载

JSON 格式数据, 341

数据集, 589–590

`localize()` 方法, 634

局部作用域, 293–294

`logging.disable()` 函数, 280

日志级别, 279

logging 模块, 278–281

循环控制语句, 269–271

循环, 264–274

动画绘图, 569–571

`break` 语句, 270

`continue` 语句, 270

`for` 语句, 267–269

`pass` 语句, 271

用推导式替换循环, 271–274

`while` 语句, 265–267

### M

机器学习, 404

使用 *k*-NN, 609–622

库, 404–406

macOS，Anaconda 安装, 11–12

魔术命令

定义, 57

列表, 58

魔术方法, 351, 365

`main()` 函数, 295–297

`make_column_transformer()` 方法, 614

`maketrans()` 方法, 199

手动创建控件, 119–120

地图。*参见* 地理空间库

Markdown 单元格

在其中添加图像, 107–109

用其添加文本, 102–104

在 JupyterLab 中, 149–150

标记, 470

数学表达式

赋值运算符, 177

增强赋值运算符, 178

定义, 176

数学运算符, 176–177

math 模块, 179–181

优先级, 178–179

math 模块, 179–181

Matplotlib, 422–456, 537–538

与 datetime 模块, 632–633

接口, 539–540

面向对象, 555–557

pyplot, 539–541

多面板显示，使用 `GridSpec` 类创建, 549–555, 564–567

图表

3D 图表, 568–569

动画, 569–573

使用面向对象方法创建, 557–561

使用 pyplot 创建, 542–545

嵌入, 567–568

样式设置, 573–580

子图, 545–549, 561–564

术语, 538–539

矩阵, 493

矩阵点积, 527–528

`max()` 函数, 224–225

元组的最大值, 224–225

`max()` 方法, 653

Mayavi, 443–445

`mean()` 函数, 531

`melt()` 方法, 619

成员运算符, 196

NumPy 中的内存分配, 496

菜单栏（JupyterLab）, 146–147

`meshgrid()` 函数, 502

`meshgrid()` 方法, 552

方法解析顺序, 358

方法, 347。*参见* 函数

字典的方法, 249–250

方法的文档字符串, 387–388

文件对象的方法, 326

初始化, 351

实例方法, 352–355, 353–355

列表的方法, 230–231

面向对象

Axes 对象的方法, 560–561

创建图表, 559

Figure 对象的方法, 559–560

os 模块中的方法, 317

pandas 中的方法

聚合方法, 650

处理缺失值, 594

I/O 方法, 590

pathlib 模块中的方法, 321, 332

pyplot 中的方法

创建图表, 543

操作图表, 544

seaborn 中的方法

`boxplot()`, 603–604

`countplot()`, 597–601

`jointplot()`, 604–605

列表, 598

`pairplot()`, 601–602

`scatterplot()`, 602–603

`stripplot()`, 603–604

集合的方法, 241–242

shelve 模块中的方法, 338–339

shutil 模块中的方法, 323

字符串, 196–200

元组的方法, 222

`mgrid()` 函数, 502


 
 Microsoft Azure Notebooks, 131

`min()` 函数, 224–225

Miniconda, 9

元组的最小值, 224–225

`MinMaxScaler()` 方法, 614

数据集中的缺失值, 592–596

Modin, 404

模块化的安装方式

JupyterLab, 142–143

Jupyter Notebook, 96–97

Spyder, 66–68

模块, 283

内置模块, 311–313

类模块，创建, 373–375

`copy`, 237

`dataclass`, 361–362

`datetime`, 626–636

`dbm`, 336

`decimal`, 186

定义, 8

模块的文档字符串, 384–386

`doctest`, 388–391

导入, 179, 304–306

检查, 306–307

`json`, 334, 339–342

`logging`, 278–281

`math`, 179–181

命名, 310

`os`, 317–319

`pathlib`, 320–322, 332–333

`pickle`, 334–336

用途, 303–304

`re`, 415–416

`shelve`, 336–339

`shutil`, 322–324

独立模式, 310–311

`string`, 199

编写, 307–310

取模运算符（`%`）, 176

移动平均, 660–663

MRO（方法解析顺序）, 358

多维数组, 493

索引和切片, 511–514

多行注释, 380

Jupyter Qt 控制台中的多行编辑, 58–59

多面板显示，使用 `GridSpec` 类创建, 549–555, 564–567

多重继承, 358

在 JupyterLab 中打开多个笔记本, 156

可变性, 220

可哈希性, 240

元组的可变性, 227

### N

简单的安装方式

JupyterLab, 140–142

Jupyter Notebook, 94–96

Spyder, 66

`datetime` 模块中的简单对象, 633–636

命名空间

在 IPython 控制台（Spyder）中清除, 76–77

函数中的命名空间, 293–294

命名

目录路径, 316

函数, 290

模块, 310

笔记本

在 JupyterLab 中, 149

在 Jupyter Notebook 中, 101–102

自然语言处理, 411–412

自然语言工具包, 411–412

导航

JupyterLab, 145–146

Jupyter Notebook, 100–101

Navigator. *参见* Anaconda Navigator

nbextensions. *参见* 扩展

nbviewer，分享笔记本, 128–129

`ndarray` 类, 494. *参见* 数组

嵌套代码块, 260

NLP（自然语言处理）, 411–412

NLTK（自然语言工具包）, 411–412

规范化

路径名, 319

使用 scikit-learn 进行数据规范化, 613–615

笔记本. *参见* Jupyter Notebook

关闭, 109

代码单元格，定义, 104–106

控制台，添加, 152–153

在 JupyterLab 中的笔记本之间复制单元格, 158–159

创建

在 Jupyter Notebook 中, 100–101

在 JupyterLab 中, 148

图像，添加, 107–109

Markdown 单元格

添加图像, 107–109

添加文本, 102–104

命名

在 JupyterLab 中, 149

在 Jupyter Notebook 中, 101–102

在 JupyterLab 中打开多个, 156

输出单元格, 106–107

项目文件夹，创建, 98–100, 144–145

用途, 93–94

在笔记本中运行脚本, 163–164

保存, 109

分享, 122

通过 Binder, 129–130

从 Kernel 菜单检查和运行, 123

使用 Colab, 131

下载, 123–125

通过 GitHub 和 Gist, 125–128

使用 Jovian, 131

使用 JupyterHub, 131

在 JupyterLab 中, 171

通过 Jupyter Notebook Viewer, 128–129

使用 Microsoft Azure Notebooks, 131

信任, 131–132

作为幻灯片

创建, 133–136

安装 RISE 扩展, 132–133

演讲者备注, 136

同步视图，创建, 158

文本，添加, 102–104

`not in` 运算符, 196

`now()` 方法, 626–627

`np.eye()` 函数, 503

`np.savez()` 函数, 534

Numba, 441

数值数据，将分类数据转换为, 610–612

NumPy（数值 Python）, 401

数组

访问属性, 504–506

广播, 526–527

创建, 494–504


 
 描述维度和形状，492–494

扁平化，519–520

递增和递减，528

索引和切片，506–517

连接，521–522

矩阵点积，527–528

打印，497

用途，492

读写数据，533–535

重塑形状，518–519

分割，522–524

转置，520–521

向量化，524–526

数据类型，495

函数

聚合，531–533

伪随机数，533

通用，529–531

内存分配，496

用途，491–492

### O

面向对象方法（Matplotlib），555–557

多面板显示，564–567

绘图，557–561

对象，348

用对象控制，359–361

作为实例，351

实例化，353–355，357–358

调用，284

变量和，202

一维数组，493，507–509

`ones()` 函数，502

OOP（面向对象编程），347

类

定义，349–352，364–365

文档字符串，386–387

继承，355–359

实例方法，352–353

实例化对象，353–355，357–358

类模块，创建，373–375

数据类，361–362

装饰器，362–364

定义，365–368

优化，372–373

绘图，368–[370](#ch13ixo


 
绘图 API，428–456

绘图语法，620

径向可视化，605–608

信息资源，623

序列，584–585

时间序列，636–637

更改起始日期，656

日期偏移，645

日期范围，640–642

降采样，650–656

索引和切片，646–647

插值，656–660

解析数据，637–640

重采样，647–663

滑动窗口函数，660–663

时间差，644

时间跨度，642–644

升采样，648–650

Pandas-Bokeh，431

Panel，449–450

并行处理，417

参数

默认参数，287–288

函数的参数，285–286

ParaView，444

`parse()` 方法，630

在 pandas 中解析时间序列数据，637–640

`pass` 语句，271

`pathlib` 模块，320–322

读写文本文件，332–333

路径名，316

绝对路径和相对路径，319–320

规范化，319

`os` 模块，317–319

`pathlib` 模块，320–322

`shutil` 模块，322–324

Pattern，412

`period_range()` 方法，643

周期（pandas），创建，642–644

pickle 数据，持久化存储，336–338

`pickle.dump()` 函数，335

`pickle.load()` 函数，335

`pickle` 模块，334–336

饼图，553

PIL（Python 图像库），410

Pillow 库，410

pip，conda 和，24

纯文本文件，325。*另见* 文本文件

Plotly，431–436，467–469

Plotly Express，433–436，467–469

图表

使用 `datetime` 模块，632–633

在 Matplotlib 中

动画，569–573

使用面向对象方法创建，557–561

使用 pyplot 创建，542–545

嵌入，567–568

pyplot 方法，539–541

样式设置，573–580

子图，545–549，561–564

术语，538–539

3D 图表，568–569

类型，452

绘图

使用数据类，368–370

在 IPython 控制台（Spyder）中，75

绘图库，419–420。*另见* 地理空间库

Altair，429–456

Bokeh，430–456

选择，450–456

Datashader，441–443

HoloViews，436–441

用于信息可视化和科学可视化，421

Matplotlib，422–456，537–538

Mayavi，443–445

pandas 绘图 API，428–456

Plotly，431–436

seaborn，424–456

`plt.pie()` 方法，553

加号（`+`）

加法运算符，176

字符串连接运算符，192

Polyglot，412

`pop()` 方法，232–233，252

位置参数，286–287

postBuild 文件，130

`__post_init__` 函数，370–372

数据类中的初始化后处理，370–372

幂运算符（`**`），177

优先级，178–179

*k*-NN 预测，609–622

`predict()` 方法，615

预填充数组，创建，502–504

`print()` 函数，278

打印

数组，497

字典，254–255

在 Jupyter Qt 控制台中，56–58

元组，228–229

进程，318

分析器窗格（Spyder），89–90

性能分析，定义，4

Spyder 中的项目文件，68–72

项目文件夹，创建

在 JupyterLab 中，144–145

在 Jupyter Notebook 中，98–100

项目窗格（Spyder），72

项目，在 Spyder 中创建，316，348–349。*另见* Palmer Penguins 项目

（conda）提示符，更改，38–39

NumPy 中的伪随机数，533

纯路径，320

pydeck，481–484

PyPI（Python 包索引），24

pyplot，539–541

多面板显示，549–555

图表，542–545

子图，545–549

Python。*另见* 流程控制语句；函数；库；模块；变量

注释，210

数据类型，184–200

`datetime` 模块，626

将字符串转换为日期和时间，630–631

当前日期和时间，626–627

数据类型，627


 
 durations, 627–628

formatting dates and times, 628–630

plotting with, 632–633

timestamps, 627–628

time zones, 633–636

dictionaries, 246–256

documentation, 377–378

comments, 378–382

docstrings, 382–395

error messages, 182–183

exception handling, 274–278

lists, 229–238

mathematical expressions, 176–181

objects, 202

reserved keywords, 207–209

resources for information, 174

scientific ecosystem, 397–398

sets, 239–246

standard library, 303

tuples, 220–229

Python Data Analysis library. *See* pandas

Python Image Library, 410

Python Package Index, 24

Python package management system. *See* pip

PyTorch, 408

`pytz` library, 634

### Q

Qt console. *See* Jupyter Qt console

Qt, defined, 4

quantifying correlations, 608–609

quotation marks for strings, 189–190

### R

radial visualization, 605–608

`radviz()` method, 605–608

`raise` keyword, 276–277

raising exceptions, 182–183, 274, 276–277

`random()` function, 504

random numbers in NumPy, 533

`range()` function, 300

rank of arrays, 492

raster data, 457

`ravel()` function, 519

raw strings, 191

`RcParams` class (Matplotlib), 574

reading

array data, 533–535

text files, 325–329

with `pathlib`, 332–333

`readline()` method, 328

`readlines()` method, 328

`read()` method, 327

recursion, 297–298

regular expressions (regex), 415–416

reindex sorting DataFrames, 595–596

relational operators. *See* comparison operators

relative paths, 319–320

`re` module, 415–416

`remove()` method, 233

removing

conda environments

in Anaconda Navigator, 34

with CLI, 47

key-value pairs, 252

list items, 232–233

missing values in datasets, 594–595

packages

in Anaconda Navigator, 30–33

with CLI, 42–44

renaming columns in pandas, 590–591

`replace()` method, 198

replacing loops with comprehensions, 271–274

requesting data, 413–414

`requests` library, 413–414

`resample()` method, 647–650

resampling time series in pandas, 647–663

reserved keywords, 207–209

`reset_index()` method, 595

`reshape()` function, 518

reshaping arrays, 518–519

resizing multipanel displays, 554–555

resources for information on Python, 174

restarting kernels, 310

restoring conda environments with CLI, 46–47

retrieving current date and time, 626–627

return address of functions, 286

returning function values, 289

`return` keyword, 286

reverse lookups, 253–254

RISE extension, installing, 132–133

`rmtree()` method, 324

`rolling()` method, 661

`round()` function, 187–189

rounding floats, 187–189

`row_stack()` functions, 522

`rstrip()` method, 329

run configuration, setting in Editor pane (Spyder), 83–84

running

*k*-NN, 615–616

scripts

in notebooks, 163–164

in terminal, 162–163

runtime configuration parameters, changing, 574–576

### S

Sankey diagrams, 466

`save()` function, 534

`savez_compressed()` function, 534

saving

data in JSON format, 340

in Jupyter Qt console, 56–58

notebooks, 109

tuples in JSON format, 341–342

workspaces in JupyterLab, 156–157

`scatterplot()` method, 602–603

scatterplots, 552

scientific libraries. *See* libraries

Scientific Python Development IDE. *See* Spyder

scikit-image, 410

scikit-learn, 404–407, 584

cross-validation, 616–620

`GridSearchCV` class, 620–622

*k*-NN, 609–622

normalizing data, 613–615

prediction accuracy, 615–616

resources for information, 623

training datasets, 612–613

SciPy, 401

SciPy stack, 400

SciVis plotting libraries, 420

Mayavi, 443–445

scopes in functions, 293–294

scripts

running

in notebooks, 163–164

in terminal, 162–163


 
在终端中，162–163

在 JupyterLab 文本编辑器中编写，161–162

seaborn，424–456，584

数据集

加载，590

练习数据集，589

热力图，608–609

安装，50

方法

`boxplot()`，603–604

`countplot()`，597–601

`jointplot()`，604–605

列表，598

`pairplot()`，601–602

`scatterplot()`，602–603

`stripplot()`，603–604

信息资源，623

宽格式和长格式数据，619

`seek()` 方法，327

`select_dtypes()` 方法，612

序列，220，248–249

序列化

使用 `json` 模块，339–342

使用 `pickle` 模块，334–336

pickle 与 JSON 的比较，334

序列，584–585

集合推导式，274

`setdefault()` 方法，252–253

`set()` 函数，240

集合，239–246

组合，244

创建，239–241

差集，243

重复元素，243–244

冻结集合，245–246

函数和方法，241–242

超集，245

`shape()` 函数，519，520

数组形状，492–494

数组重塑，518–519

共享包缓存，23

共享

conda 环境

使用 CLI，44–46

笔记本，122

通过 Binder，129–130

从内核菜单检查并运行，123

使用 Colab，131

下载，123–125

通过 GitHub 和 Gist，125–128

使用 Jovian，131

使用 JupyterHub，131

在 JupyterLab 中，171

通过 Jupyter Notebook Viewer，128–129

使用 Microsoft Azure Notebooks，131

信任，131–132

shell 工具（`shutil`）模块，322–324

`shelve` 模块，336–339

`shelve.open()` 方法，336

shelves，关闭，338

shelving 腌制数据，336–338

`shutil` 模块，322–324

侧边栏（JupyterLab），147–148

模拟，在 JupyterLab 中探索，154–155

单文档模式（JupyterLab），160

单行注释，379

数据集大小，451

切片

数组

多维数组，511–514

一维数组，507–509

二维数组，509–511

字符串，194–196

pandas 中的时间序列，646–647

幻灯片，笔记本作为

创建，133–136

安装 RISE 扩展，132–133

演讲者备注，136

滑动窗口函数，660–663

`__slots__` 类变量，372–373

`sorted()` 函数，254

排序

字典，254

列表，234–235

`sort()` 方法，234–235

spaCy，412

空间索引，463

幻灯片演讲者备注，136

Spyder 中的特殊控制台，77

特殊方法，351，365

规格文件，创建，46

脊线，557

星号（`*`）运算符，226，228

`split()` 函数，523

SplitMap，474

`split()` 方法，198

数组拆分，522–524

Spyder

代码分析面板，85–86，391–395

配置界面，64–66

调试器面板，90

定义，2

编辑器面板，78–84

自动补全文本，84

定义代码单元，81–83

设置运行配置，83–84

编写程序，78–81

帮助面板，72–74

安装

使用 Anaconda Navigator，62–63

使用 CLI，63–64

用于 conda 环境和包，66–68

IPython 控制台，74–77

清除命名空间，76–77

历史面板，77

内核，76

输出和绘图，75

启动

使用 Anaconda Navigator，62–63

使用 CLI，63–64

从开始菜单，64

分析器面板，89–90

项目文件和文件夹，68–72

项目面板，72

项目，创建，316，348–349

用途，61

特殊控制台，77

变量资源管理器面板，86–89

SQLite，343

堆叠，数组，521–522

Stack Overflow，298

模块的独立模式，310–311

标准库（Python），303

开始日期，更改，656

开始菜单（Spyder），启动，64

语句，177


 
静态类型，184

NumPy 中的统计方法，531–533

statsmodels，406

conda 环境的存储位置，指定，37–39

Streamlit，447–448

`strftime()` 方法，628–630

`str()` 函数，190

字符串连接运算符（`+`），192

string 模块，199

字符串复制运算符（`*`），192

字符串，189–200。*另见* 文本

转换为日期和时间，630–631

转义序列，190–191

格式化，192–194，206

不可变性，197

驻留，205

成员运算符，196

方法，196–200

运算符重载，191–192

引号，189–190

原始字符串，191

切片，194–196

`stripplot()` 方法，603–604

条形图，425

`strptime()` 方法，631

结构化数组，535

样式文件，创建，576–578

样式表，应用，578–580

`style.use()` 方法，577

绘图样式，573–580

运行时配置参数，574–576

样式文件，576–578

样式表，578–580

子类，355

`subplot()` 方法，545–549

`subplot_mosaic()` 方法，566

Matplotlib 中的子图

面向对象方法，561–564

pyplot，545–549

`subplots()` 方法，561–564

减法运算符（`-`），176

超类，355

`super()` 函数，358–359

超集，245

`swapaxes()` 函数，521

交换数组轴，520–521

SymPy，402–403

同步视图，在 JupyterLab 中创建，158

语法糖，363–364

语法高亮，53

语法样式，在 Jupyter Qt 控制台中选择，53–54

### T

Jupyter Qt 控制台中的标签页，55

TensorFlow，407

张量，493

终端

定义，4

在终端中运行脚本，162–163

终端窗口。*见* CLI

三元表达式，262

文本。*另见* 字符串

在笔记本中添加，102–104

在编辑器窗格中自动完成（Spyder），84

TextBlob，412

文本编辑器，JupyterLab

使用文档，164–165

运行脚本

在笔记本中，163–164

在终端中，162–163

编写脚本，161–162

文本编辑器，Spyder。*见* 编辑器窗格，(Spyder)

文本文件

关闭，329–330

读取，325–329

使用 pathlib，332–333

写入，330–331

使用 pathlib，332–333

`text()` 方法，551

线程，417

三维数组。*见* 多维数组

三维绘图，568–569

阈值处理，515

`tight_layout()` 方法，547，554

瓦片地图，463

timedelta 对象，627–628

`timedelta_range()` 方法，644

时间差（pandas），636，644

时间序列

datetime 模块，626

将字符串转换为日期和时间，630–631

当前日期和时间，626–627

数据类型，627

持续时间，627–628

格式化日期和时间，628–630

绘制时间序列，632–633

时间戳，627–628

时区，633–636

pandas，636–637

更改开始日期，656

日期偏移，645

日期范围，640–642

降采样，650–656

索引和切片，646–647

插值，656–660

解析数据，637–640

重采样，647–663

滑动窗口函数，660–663

时间差，644

时间跨度，636，642–644

升采样，648–650

时间跨度（pandas），636，642–644

`Timestamp` 类（pandas），637

时间戳

在 datetime 模块中，627–628

在 pandas 中，637

时区

在 datetime 模块中，633–636

在 pandas 中，639–640

`to_datetime()` 方法，637–640

回溯，182

追踪执行流程，278–281

训练数据集，612–613

`train_test_split()` 方法，612–613

`translate()` 函数，199

`transpose()` 函数，520

转置数组，520–521

信任笔记本，131–132

`try` 语句，274–276

`tuple()` 函数，221–222

元组，220–229


 
转换为数据类型，221–222
创建，221
相关函数和方法，222
长度，223–224
最小值和最大值，224–225
可变性与，227
运算符重载，227
打印，228–229
以 JSON 格式保存，341–342
解包，225–227

二维数组，493，509–511

类型注解，366–367
类型转换，186–187
`type()` 函数，185
类型提示，184，366–367
`tz_convert()` 方法，639
`tz_localize()` 方法，639

### U

NumPy 中的一元通用函数，529–530
Unicode，190
`union()` 方法，244
NumPy 中的通用函数，529–531
元组解包，225–227
`update()` 方法，251

更新
文档字符串，388–391
包
在 Anaconda Navigator 中，30–33
使用 CLI，42–44

pandas 中的时间序列上采样，648–650
用户输入，213–214
UTC（协调世界时），633

### V

Vaex，404
`value_counts()` 方法，659
`values()` 方法，250–251
变量资源管理器面板（Spyder），86–89

变量，201
赋值，177，203–206
比较运算符，214–217
全局变量，294–295
标识，202–203
无关紧要的，212
命名，206–213
用于用户输入，213–214

矢量数据，457
矢量化，524–526
向量，493

数据可视化
仪表板，445–450
Dash，446–447
Panel，449–450
Streamlit，447–448
Voilà，448–449

地理空间库
Bokeh，484
Cartopy，464–465
选择，484–487
folium，470–473
GeoPandas，460–464
Geoplot，465–467
GeoViews，476–479
ipyleaflet，473–476
KeplerGL，479–481
列表，459
Plotly，467–469
用途，458
pydeck，481–484

绘图库，419–420
Altair，429–430
Bokeh，430–431
选择，450–456
Datashader，441–443
HoloViews，436–441
用于信息可视化，421
Matplotlib，422–456，537–538
Mayavi，443–445
pandas 绘图 API，428–456
Plotly，431–436
seaborn，424–456

径向可视化，605–608
可视化类型，420–445

空函数，285
Voilà，448–449
`vsplit()` 函数，523
`vstack()` 函数，522

### W

Wang, Peter，443
网络爬虫，413
`while` 语句，265–267
数学表达式中的空白，179

小部件，115
创建
使用 `interact` 类，116–118
使用 `interactive` 类，118–119
手动，119–120
自定义，121–122
嵌入，122
处理事件，120–121
安装 ipywidgets，115–116
在 JupyterLab 中，170–171

Windows，Anaconda 安装，9–11

`with` 语句
关闭文件，329–330
关闭 shelves，338

工作区（JupyterLab）
清空，157
关闭，NVI
保存，156–157

`writelines()` 方法，331
`write()` 方法，330

写入
数组数据，533–535
使用编辑器面板（Spyder），78–81
模块，307–310
JupyterLab 文本编辑器中的脚本，161–162
到文本文件，330–331
使用 pathlib，332–333

### X

XML（可扩展标记语言），343

### Y

YAML，44，343
`yield` 语句，301

### Z

`zero()` 函数，502
`zip()` 函数，248
