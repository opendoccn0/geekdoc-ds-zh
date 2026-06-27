# Python 数据科学初学者速成课：Python 基础与实践（机器学习与数据科学初学者指南）








## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 contact@aispublishing.net 告知我们。

我们非常重视您的反馈，并期待收到您的来信。这将有助于我们提高书籍质量。

要获取本书中使用的 Python 代码和材料，请点击以下链接：
https://www.aispublishing.net/book-data-science-01

需要订单号。

## 关于出版商

在 AI 出版公司，我们建立了一个国际学习平台，专门面向年轻学生、初学者、小型企业、初创公司以及对数据科学和人工智能不熟悉的管理者。

通过我们互动、连贯且实用的书籍和课程，我们帮助初学者学习对开发 AI 和数据科学项目至关重要的技能。

我们的课程和书籍涵盖从基础的编程语言和数据科学入门课程，到机器学习、深度学习、计算机视觉、大数据等高级课程。使用的编程语言包括 Python、R 以及一些数据科学和 AI 软件。

AI 出版社的核心重点是让我们的学习者能够通过最大限度地利用 AI 和数据科学的力量，为数字问题创建和尝试主动解决方案。

此外，我们还通过免费在线内容和电子书提供专业协助，提供有关 AI 实践和数据科学主题的最新且有用的见解，同时消除对 AI 和编程的疑虑和误解。

我们的专家精心开发了在线课程，并保持其简洁、简短且全面，以便您能够清晰有效地理解所有内容，并立即开始实践应用。

我们还为企业提供 AI 和数据科学方面的咨询和企业培训，以便其员工能够高效地完成工作流程。

通过 AI 出版社，您可以始终更接近 AI 和数据科学的创新世界。

如果您渴望学习 AI 和数据科学的方方面面，但不知从何开始，AI 出版社是最佳选择。

请通过电子邮件 contact@aispublishing.net 联系我们。

## AI 出版社正在寻找像您这样的作者

有兴趣成为 AI 出版社的作者吗？请通过 author@aispublishing.net 联系我们。
我们正在与像您一样的开发者和 AI 技术专业人士合作，帮助他们与全球 AI 和数据科学爱好者分享他们的见解。您可以分享您关于 AI 和数据科学热门话题的所有知识。


## 前言

### § 本书适合谁阅读？

本书使用各种Python数据科学库来解释不同的数据科学基础和应用。本书主要面向数据科学和机器学习的绝对初学者。虽然具备Python编程语言和数据科学背景有助于加快学习，但本书在其中一章包含了Python编程语言速成课程。因此，高效使用本书的唯一先决条件是拥有一台可以上网的计算机。所有代码和数据集均已提供。但是，要下载数据准备库，您将需要互联网。

### § 如何使用本书？

为了充分利用本书，我建议您首先熟悉Python编程语言，特别是面向对象编程的概念。为此，您可以学习本书第2章和第3章中的Python速成课程。同时，请尝试按顺序阅读本书的章节，因为后续章节教授的概念是基于前面章节的。

在每一章中，请尝试先理解不同类型数据科学技术背后的理论概念，然后尝试执行示例代码。我再次强调，与其复制粘贴代码，不如尝试自己编写代码，如果出现任何错误，您可以将您的代码与本书以及资源中的Python笔记本中提供的源代码进行比对。

最后，请尝试回答每章末尾练习中提出的问题。练习的答案已在本书末尾给出。

## 关于作者

![](img/4a2f043e93bf301e888d5f204f4a53ad_12_0.png)

M. Wasim Nawaz 拥有澳大利亚卧龙岗大学计算机工程博士学位。他的主要研究领域是机器学习、数据科学、计算机视觉和图像处理。Wasim 在计算机和电气工程领域拥有超过八年的教学经验。他曾与私营和公共部门组织合作。

## 与我们联系

我们始终欢迎读者的反馈。
有关一般反馈，请发送电子邮件至 contact@aispublishing.net，并在主题行中注明书名。
尽管我们已采取特别措施确保内容的准确性，但错误仍有可能发生。
如果您在本书中发现错误，我们将非常感激您能尽快向我们报告。
如果您有兴趣成为AI Publishing的作者，并且您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书，请发送电子邮件至 author@aispublishing.net。

## 下载彩色图片

我们请求您在此处下载包含本书中使用的截图/图表彩色图片的PDF文件：[https://www.aispublishing.net/book-data-science-01](https://www.aispublishing.net/book-data-science-01)

需要订单号。

# 第1章：数据科学与决策导论

本章对自然语言处理进行了高层次的介绍。本章详细解释了自然语言处理、自然语言处理的一些最常见应用，以及用于开发自然语言处理应用程序的基本方法。

## 1.1. 引言

我们生活在数据时代。不仅我们目前拥有的数据量巨大，而且数据生成的速度也在日益加快。截至2020年7月撰写本书时，活跃的互联网用户超过45亿，约占全球人口的60%。这些互联网用户通过使用Facebook、Twitter、Instagram和Youtube等社交媒体创建了大量数据。

移动数据量也在激增。此外，物联网设备产生的实时数据正以前所未有的速度增长。由于世界的数字化，这些令人难以置信的统计数据正以指数级速度增长。

![](img/4a2f043e93bf301e888d5f204f4a53ad_17_0.png)

**图1.1：** 2006-2020年全球数据量增长趋势。

图1.1显示了基于“*2020年的数字宇宙：大数据、更大的数字阴影以及远东地区的最大增长*”的2006-2020年全球数据量增长趋势。请注意，上图以泽字节（ZB）或10²¹字节为单位衡量——1 ZB相当于1万亿千兆字节（GB）。这是一个巨大的数据量。与这些数据相关的价值会降低，因为数据没有以相同的速度进行处理和分析。因此，从数据中提取知识至关重要。

数据科学应用科学原理、方法、算法和流程，通过收集、处理和分析结构化和非结构化数据来提取知识、信息和见解，其中前者类型的数据来自数据库管理系统，如MySQL、Oracle、MongoDB，后者类型的数据包括文本、音频、视频和文档。

数据科学是一个多学科领域，涉及数学、统计学、编程、数据挖掘、机器学习、深度学习和大数据。数据科学使用机器学习算法和统计方法来训练计算机从数据中进行预测。

### § 数据科学的应用

数据科学在众多行业中有着广泛的应用，包括但不限于以下业务领域。

- 金融公司使用从客户那里收集的数据进行欺诈和风险检测。
- 医疗保健领域通过分析医学图像来检测肿瘤、动脉狭窄和器官轮廓，从而从数据科学中获益匪浅。
- 诸如Google之类的互联网搜索引擎使用数据科学算法为我们提供搜索查询的最佳结果。
- 数字营销策略使用数据科学算法来洞察客户的偏好和需求。了解人们的消费习惯有助于识别公司的客户群。
- 像亚马逊、LinkedIn、Twitter、Google、Netflix和IMDb这样的互联网巨头使用推荐系统，根据用户之前的搜索向他们推荐相关产品，从而改善用户体验。
- 社交媒体网站使用人脸识别为您的上传图片建议标签。
- 语音识别产品，如Google Voice、Siri、Cortana等，将语音转换为文本和命令。
- 航空公司利用数据科学来确定战略改进领域，例如航班延误预测、路线规划以及决定为航班运营购买何种类型的飞机。
- 视频游戏使用数据科学和机器学习算法来分析玩家之前的动作，并相应地推进游戏。索尼、任天堂和EA Sports已经使用数据科学改变了游戏体验。

### § 本书关于什么？

*Data Science Crash Course for Beginners with Python* 的主要目的是证明：

- 数据科学是一个有趣的领域，可以执行各种任务；
- Python是一种简单、用户友好且通用的编程语言，语法简单，使数据科学变得相当可行；
- 他们可以开始将数据科学应用于实际问题；
- 如何解决数据科学问题以及在何处应用数据科学，从而获得显著优势，并增加他们的机会

## 1.2. Python与数据科学

人们普遍认为，要执行与数据科学相关的复杂任务，必须是计算机天才和编程专家，但事实远非如此。Python是一种开源、多功能且灵活的编程语言，语法简单，使得数据科学任务变得相当容易。Python提供了许多有用的库，在后台为你完成所有繁琐的任务。Python提供了用于数据处理、分析、建模和可视化的库，包括：

- Numpy,
- Pandas,
- Scikit-Learn,
- Matplotlib.

NumPy（“数字Python”）是一个Python库，用于对数组和矩阵进行快速数学计算。Pandas是数据科学中使用最广泛的Python库之一。它提供了高性能、易于使用的数据结构和数据分析工具。与提供多维数组对象的NumPy库不同，Pandas提供了一个名为DataFrame的二维对象。它就像一个带有列名和行标签的电子表格，使数据分析变得容易。

Matplotlib库用于绘制实验数据。本书详细介绍了这些包及其用途。本书花费大量时间向读者展示，大多数初学者认为非常困难的实际问题，例如人脸识别，可以使用Python库Scikit-Learn中的工具轻松解决。

本书强调使用正确的工具开始数据科学。它从Anaconda开始，这是一个免费的开源Python平台。Anaconda附带了多个包和实用程序，帮助我们进行数据科学、机器学习以及大规模数据处理和分析。Anaconda发行版包括适用于Windows、Linux和macOS的数据科学包。

我们使用Jupyter Notebook，它是Anaconda安装的一部分。Jupyter Notebook是一个完全交互式的环境，我们可以在单个笔记本中混合使用注释（以提高代码可读性）、LaTeX文档准备甚至HTML代码等演示元素。

为了开始，读者可以找到Anaconda的完整安装和编程环境设置，以及Python编程的快速入门。重点是通过提供简单的示例，让你尽快熟悉Python，这样编程就不会成为学习的瓶颈。我们将在第2章讨论Python的安装和设置。

## 1.3. 数据科学流程

收集、存储、清理、预处理、分析、建模、解释和可视化数据的整个逐步过程被称为数据科学流程。流程中的步骤按特定顺序执行以使事情正常工作。此流程的主要步骤如下：

- 数据获取，
- 数据准备，
- 探索性数据分析，
- 数据建模与评估，以及
- 结果解释与报告。

![数据科学流程](img/4a2f043e93bf301e888d5f204f4a53ad_22_0.png)

**图 1.2：** 数据科学流程

理解和遵循此流程使我们能够：

- 识别给定数据中的模式；
- 从数据中提取有用信息；
- 确定合适的模型来描述数据；
- 决定应用于数据的最佳算法；
- 在数据科学项目的不同层面做出适当的决策。

**数据获取：** 没有数据，我们无法执行任何数据科学任务。第一步是从数据库或互联网获取数据。此数据应以可用格式提供，例如逗号分隔值（CSV）和制表符分隔值（TSV）。

数据可以是结构化的，如从数据库管理系统获取：MySQL、Oracle和MongoDB。或者，它可以是非结构化的，例如文本、音频、视频和文档。

**数据准备/清理/清洗：** 从不同来源获取的数据是原始形式，通常不能直接使用。必须清理数据并为数据科学流程的后续阶段做好准备。数据科学和机器学习项目的结果在很大程度上取决于我们给它们的输入，本质上是*垃圾进，垃圾出*。因此，必须对获取的数据进行清理或清洗，以修正或删除不正确、不完整、格式不正确或重复的数据。

清理后的数据有时会被转换和映射为比原始数据更适合进一步处理的格式。这个过程称为数据整理或数据清洗。

**探索性数据分析：** 在此阶段，我们应用不同的统计工具来了解值的范围、重要的数据变量和特征以及数据趋势。我们还通过分析清理后的数据从数据中提取重要特征。

**使用机器学习进行数据建模与评估：** 模型或机器学习模型是关于底层数据的一组假设。例如，为了增加销售额，公司花钱为其产品做广告。公司记录其每家商店在广告上的花费以及同一商店的销售额（以美元计）。它发现上述变量之间的关系几乎是线性的，如图1.3所示。因此，这种情况下的模型可以是广告和销售额之间的线性关系或一条直线。一个对数据做出准确假设的好模型对于机器学习算法给出好结果是必要的。

![广告花费（美元）与销售额（美元）之间的关系。图上的每个点显示来自一家商店的数据。这条线捕捉了数据的整体趋势。](img/4a2f043e93bf301e888d5f204f4a53ad_24_0.png)

**图 1.3：** 广告花费（美元）与销售额（美元）之间的关系。图上的每个点显示来自一家商店的数据。这条线捕捉了数据的整体趋势。

机器学习算法通常基于给定数据（也称为训练数据）构建数学模型。一旦生成模型，它就被用于对未来测试数据进行预测或决策。通常，当模型无法解释底层数据时，我们会重新审视/更新我们的模型。因此，这是一个持续的过程：建立模型、评估其性能，并在必要时更新模型，直到获得性能合理的模型。此过程的详细信息在第7章中给出。

使用机器学习模型预测产品未来销售的一个现实例子是沃尔玛。该公司记录客户的每次购买以供将来分析。沃尔玛的数据分析注意到，每当国家气象局（NWS）警告飓风时，烤面包糕点（即Pop-Tarts）的销量就会上升。因此，商店经理被指示在飓风季节将Pop-Tarts放在商店入口附近。公司的这一举措导致Pop-Tarts的销量激增。这个故事突出了机器学习模型及其预测能力的重要性。

**结果解释与报告：** 数据科学流程的下一步是通过沟通向他人解释和说明我们的发现。这可以通过交互式可视化和报告来实现，以总结数据科学项目的发现，从而与人们建立联系并说服他们。

## 1.4. 内容概述

本书采用非常简单的方法。它分为十章。

第1章介绍了数据科学的基本概念以及完成数据科学项目需要遵循的流程。

第2章列出了Anaconda Python发行版的安装步骤。它还介绍了一些用于数据科学项目的数据集。

第3章提供了数据科学的Python速成课程。

第4章利用Python命令和函数获取结构化和非结构化数据。

第5章使用Python命令、结构和函数来预处理原始数据，为数据科学流程的后续阶段做准备。

第6章探索预处理后的数据，以分析数据中存在的不同特征的行为和趋势。

第7章采用机器学习和统计技术，从给定数据创建模型以进行未来预测。

第8章介绍了衡量数据科学项目性能的技术。

第9章通过项目展示了数据科学的实际应用。

第10章通过向读者提供关键见解和可能的进一步途径来结束本书。

在每一章中，都从理论上以及通过实际示例解释了几种技术。每章都包含练习题，可用于评估对章节中解释的概念的理解。本书中使用的Python Jupyter Notebooks和数据集在资源中提供。

> **动手实践时间**

现在是通过第1.5节给出的练习题来检查你对本书主题的理解的时候了。这些问题的答案在书的末尾给出。

## 1.5. 练习

**问题 1：**
近年来，数据量的全球增长趋势是什么？

- A. 线性增长
- B. 线性下降
- C. 指数增长
- D. 指数下降

**问题 2：**
数据科学应用科学原理、方法、算法和流程，通过以下方式提取知识、信息和洞察：

- A. 收集数据
- B. 处理数据
- C. 分析数据
- D. 收集、处理和分析数据

**问题 3：**
Numpy、Pandas、Scikit-Learn 和 Matplotlib 是流行的

- A. 编程语言
- B. Python 的发明者
- C. IT 公司
- D. Python 库

**问题 4：**
在以下操作列表中：

1. 探索性数据分析
2. 数据准备
3. 数据获取
4. 结果的解释与报告
5. 数据建模与评估

在数据科学流程中，正确的操作顺序是什么？

- A. 12345
- B. 54321
- C. 32154
- D. 13245

## 2. Python 安装与数据科学库

## 2.1. 简介

数字计算机能够理解以零和一形式给出的指令，其中一表示开启计算机中央处理器的特定部分，零表示关闭该部分。以 0 和 1 形式存在的计算机指令被称为机器语言或机器代码。人类使用机器语言来理解和编程计算机是非常困难的。我们不使用低级的机器语言，而是使用易于理解的高级语言，这些语言能自动将高级指令翻译成机器语言。

高级语言种类繁多，例如 Java、C++、Visual Basic、MATLAB 等。这些语言适用于许多任务；然而，它们并不适合数据科学。相反，Python 提供了丰富的专业库和包，使其成为数据科学的合适工具。

本章为读者提供了一个快速指南和分步流程，介绍如何安装 Python 并开始用于数据科学。本章还介绍了数据集。此外，本章通过提供 Python 库和包，向读者介绍了 Python 处理数据的能力。Python 编码的详细信息将在第 3 章提供。

## 2.2. 安装与设置

下载和安装 Python 3（Python 的最新版本，被广泛使用并得到第三方库支持）有多种方式。一种流行的方式是从官方网站 *Python Software Foundation* [https://www.python.org/download](https://www.python.org/download) 下载软件。然而，从上述链接安装 Python 并不附带许多对数据科学任务有用的库和包。这些附加组件必须单独安装。因此，我们在本书中不采用这种方法。

这里，我们使用 Anaconda 发行版的 Python 进行数据科学和机器学习应用。Anaconda 是一个免费且开源的发行版，包含适用于 Windows、Linux 和 macOS 操作系统的数据科学库。由于此发行版中包含了软件包，我们需要高速互联网和存储空间来下载大型安装文件。

![](img/4a2f043e93bf301e888d5f204f4a53ad_32_0.png)

**图 2.1：** 适用于 Windows、MacOS 和 Linux 的 Anaconda 个人版安装程序。

可以从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载 Anaconda 个人版，如图 2.1 所示。我们通过从上述链接选择正确的操作系统及其版本（32 位或 64 位）来下载安装文件。我们提供了一个分步安装指南，介绍如何使用 Anaconda 安装和设置 Python。

### 2.2.1. Windows

1. 从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载图形化 Windows 安装程序
2. 双击下载的文件。然后，单击 *Continue* 开始安装。
3. 回答以下提示：介绍、自述文件和许可协议屏幕。
4. 接下来，单击 *Install* 按钮。将 Anaconda 安装在安装程序中指定的目录（C:\Anaconda3_Python）中。

![](img/4a2f043e93bf301e888d5f204f4a53ad_33_0.png)

**图 2.2：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_33_1.png)

**图 2.3：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_34_0.png)

**图 2.4：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_34_1.png)

**图 2.5：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_35_0.png)

**图 2.6：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_35_1.png)

**图 2.7：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_36_0.png)

**图 2.8：** Windows 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_36_1.png)

**图 2.9：** Windows 上的 Anaconda 安装。

### 2.2.2. Apple OS X

1. 从 https://www.anaconda.com/products/individual 下载图形化 MacOS 安装程序
2. 双击下载的文件。单击 *Continue* 开始安装。
3. 接下来，单击 Install 按钮。将 Anaconda 安装在指定目录中。

![](img/4a2f043e93bf301e888d5f204f4a53ad_37_0.png)

**图 2.10：** Apple OS 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_38_0.png)

**图 2.11：** Apple OS 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_38_1.png)

**图 2.12：** Apple OS 上的 Anaconda 安装。

![](img/4a2f043e93bf301e888d5f204f4a53ad_39_0.png)

**图 2.13：** Apple OS 上的 Anaconda 安装。

### 2.2.3. GNU/Linux

我们在 Linux 上使用命令行安装 Anaconda，因为没有图形化安装选项。我们首先从 [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual) 下载安装文件的副本。

以下过程应适用于任何 Linux 系统，无论是 32 位还是 64 位版本的 Anaconda。

1. 在 Linux 上打开终端。
2. 更改目录到系统上下载的 Anaconda 副本。
3. 文件名通常显示为 *Anaconda-3.7.0-Linux-x86.sh*（适用于 32 位系统）和 *Anaconda-3.7.0-Linuxx86_64.sh*（适用于 64 位系统）。版本号出现在文件名中。在我们的例子中，文件名指的是版本 3.7，这是本书使用的版本。
4. 输入

    ```bash
    bash ~/Downloads/Anaconda3-2020.02-Linux-x86.sh
    ```

    （适用于 32 位版本）或

    ```bash
    bash ~/Downloads/Anaconda3-2020.02-Linux-x86_64.sh
    ```

    （适用于 64 位版本），然后按 Enter。

5. 安装向导打开，要求您接受使用 Anaconda 的许可条款。
6. 使用 Linux 版本要求的方法接受条款。
7. 当向导要求您提供 Anaconda 的安装位置时，选择一个位置。然后，单击下一步。
8. 应用程序开始解压。解压完成后会弹出完成消息。

### 2.2.4. 创建和使用笔记本

Python 安装完成后，是时候探索该语言的功能了。要开始工作，我们必须启动随 Anaconda 安装附带的 Jupyter Notebook。可以通过以下方式启动：

- 通过 Anaconda Navigator，在 *Windows 搜索框* 中搜索它。将打开一个新窗口，如图 2.14 所示。从页面右上角选择并打开 Jupyter Notebook。
- 在 *Windows 搜索框* 中输入 *Jupyter Notebook*，如图 2.15 所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_41_0.png)

**图 2.14：** 使用 Anaconda Navigator 启动 Jupyter Notebook。

![](img/4a2f043e93bf301e888d5f204f4a53ad_41_1.png)

**图 2.15：** 从 Windows 搜索框启动 Jupyter Notebook。

## 2.3. 数据集

Scikit-Learn，也称为sklearn，是一个免费的Python库，用于机器学习任务，如分类、回归和聚类。它被设计为与处理数字的Python库NumPy协同工作，用于执行常见的算术运算。Scikit-Learn库自带标准数据集，可以使用Python函数加载。

一个简单的Python命令就可以加载我们选择的数据集。例如，

```
from sklearn.datasets import load_boston
```

命令加载波士顿房价数据集。
表2.1展示了Scikit-Learn库中可用的一些数据集。

**表2.1：** 用于机器学习任务的Scikit-Learn数据集。

| 数据集 | 描述 |
| :--- | :--- |
| load_boston(\*[return_X_y]) | 加载并返回波士顿房价数据集（回归）。 |
| load_iris(\*[return_X_y, as_frame]) | 加载并返回鸢尾花数据集（分类）。 |
| load_diabetes(\*[return_X_y, as_frame]) | 加载并返回糖尿病数据集（回归）。 |
| load_digits(\*[n_class, return_X_y, as_frame]) | 加载并返回手写数字数据集（分类）。 |
| load_linnerud(\*[return_X_y, as_frame]) | 加载并返回体能训练linnerud数据集。 |
| load_wine(\*[return_X_y, as_frame]) | 加载并返回葡萄酒数据集（分类）。 |
| load_breast_cancer(\*[return_X_y, as_frame]) | 加载并返回威斯康星乳腺癌数据集（分类）。 |

我们将在本书中使用其中一些数据集。其中一些数据集的详细信息及其用法将在本书后续章节中讨论。此外，基于民意调查、分析、政治、经济和体育博客的公开数据集可以从Kaggle和FiveThirtyEight等在线资源下载：

- https://www.kaggle.com/datasets
- https://fivethirtyeight.com/

## 2.4. 用于数据科学的Python库

Python拥有丰富的开源库资源，使数据科学任务易于执行。在此，我们介绍用于数据准备、处理、分析、建模和可视化最重要的Python库。

### 2.4.1. NumPy

NumPy（数值Python）是一个用于执行算术和计算任务的核心Python库。它提供多维数组对象来处理数据。数组是一个值的网格，如下所示：

x = [2 1 3.5 -9 0.6],

其中x是一个数组对象的名称，存储了五个实数。数组的每个值都有一个关联的索引，可用于访问数组的元素。在Python中，索引从0开始。必须在Notebook中导入库才能使用其函数。以下命令在Notebook中导入Numpy。

```
import numpy as np
```

此命令中的np只是Numpy的别名。我们通过使用其别名来调用Numpy的函数。例如，

```
x = np.array([1, 2, 3])
```

创建一个数组，即x，包含值[1, 2, 3]。要访问数组的单个元素，我们使用x[index]。例如，x[0]返回值1，而x[2]返回值3。请注意，赋予数组的名称区分大小写。使用X而不是x将返回错误，如图2.21所示。

该库提供了许多便捷功能，用于在Python中对数组和矩阵执行操作。使用NumPy数组执行的数学运算速度很快。我们将在本教科书的后续章节中详细讨论此库和其他库。

### 2.4.2. Pandas

Pandas是一个用于数据清洗、操作和预处理的Python库。它对于处理带标签的数据非常方便。Pandas允许导入各种文件格式的数据，如逗号分隔值（.csv）和excel。Pandas基于两个主要数据结构：*Series*，类似于项目列表，以及DataFrames，其作用类似于具有多列的表格。Pandas允许处理缺失数据以及从DataFrame中添加/删除列。它提供数据清洗功能，如替换缺失值，以及groupby、join和concatenation等操作。这些操作的详细信息在第5章中提供。

### 2.4.3. Matplotlib

一图胜千言。通过可视化数据的重要特征来发现数据中的模式非常方便。Matplotlib是一个标准的数据科学绘图库，帮助我们生成二维图表、图形和示意图。在Matplotlib中使用单行代码生成基本图表非常简单。例如，以下Python代码生成一个正弦波。

```python
# 生成正弦波的Python代码
import numpy as np
import matplotlib.pyplot as plt
#波的时间值
time = np.arange(0, 10, 0.1)
#波的振幅
x = np.sin(time)
#绘制波形
plt.plot(time, x)
```

以#开头的第一行是注释，用于提高代码的可读性。注释不会被Python执行，会被忽略。接下来的两行导入Numpy和Matplotlib库。下一行time = np.arange(0,10,0.1)生成从0到10的值，每个值之间的步长为0.1。x=np.sin(time)使用Numpy库中的内置正弦函数生成正弦波。plt.`plot(time, x)` 将存储在 `x` 中的正弦波值对自变量 `time` 进行绘图，如图 2.22 所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_49_0.png)

**图 2.22：** 由上述代码生成的正弦波。

### 2.4.4. Scikit-Learn

Scikit-Learn 是 SciPy 栈中的一个开源库。后者是一个基于 Python 的、用于数学、科学和工程的开源软件生态系统。Scikit-Learn 使用 SciPy 的数学运算来实现常见数据科学任务的机器学习算法。这些任务包括分类、回归和聚类。这些任务的详细信息在第 7 章中提供。

> **延伸阅读**

关于在 Windows、MacOS 和 Linux 上安装 Anaconda 的延伸阅读，可参阅 [https://docs.anaconda.com/anaconda/install/](https://docs.anaconda.com/anaconda/install/)。

> **动手实践时间**
现在是时候通过第 2.5 节给出的练习题来检验你对本章主题的理解了。这些问题的答案在书末给出。

## 2.5. 练习题

**问题 1：**
Anaconda 是一个免费的开源：

- A. 用于执行数据科学任务的 Python 库
- B. 包含有用库的 Python 发行版
- C. Python 的同义词
- D. 数据科学流水线

**问题 2：**
一个 Python Jupyter Notebook 可以包含：

- A. 仅 Python 代码
- B. Python 代码、注释、绘图、数学方程式，甚至 HTML 代码
- C. 仅带注释的 Python 代码
- D. Python 代码、注释和代码输出

**问题 3：**
假设我们在 Jupyter Notebook 中运行以下命令

- A. `import numpy as np`
- B. `x = np.array([1, 2, 3])`
- C. `x[1]`

这段代码的输出会是什么？

- A. 0
- B. 1
- C. 2
- D. 3

**问题 4：**
假设我们在 Jupyter Notebook 中运行以下命令

- A. import matplotlib.pyplot as plt
- B. time = [0, 1, 2, 3, 4, 5 ]
- C. plt.plot(time)
- D.

这段代码的输出会是什么？

- A. 当前系统时间的绘图
- B. 创建变量 time
- C. 变量 time 中指定值的绘图
- D. 以上都不是。

**问题 5：**
假设我们在 Jupyter Notebook 中运行以下命令

```
1. import numpy as np
2. time = np.arange(0, 10, 0.1)  # time values of wave
3. x = np.sin(time)              # Amplitude of wave
```

运行这段代码会发生什么？

- A. 当前系统时间将被存储
- B. 创建名为 time 的变量
- C. 变量 time 中指定值的绘图
- D. 创建名为 time 和 x 的变量

# 3 数据科学 Python 回顾

## 3.1. 简介

第 2 章概述了专门针对数据科学的 Python 安装。然而，安装的 Python 也可以执行常见任务。本章快速概述了 Python 的基本功能。如果读者熟悉 Python 基础知识，可以跳过本章直接进入下一章。不过，建议简要浏览此处提供的材料并测试一些示例，以复习 Python 命令。本章的重点是概述解决数据科学问题的 Python 基本功能。

## 3.2. 处理数字和逻辑

数据科学家需要处理来自多个类别的数据，例如数字和逻辑值。前一类数据包括整数和浮点数，而后一类则由用于做出决策的逻辑真值和假值组成。例如，要找出两个值是否相等或一个值是否小于另一个值，我们可能会使用逻辑值。为此，Python 为我们提供了以下各种类型的数字和逻辑值。

**整数：** 整数是一个完整的数字。10 是一个完整的数字；它是一个整数。相反，10.0 有一个小数部分；它不是整数。整数在 Python 中由 `int` 数据类型表示。

**浮点数：** 包含小数部分的数字是浮点数。例如，4.5 是一个浮点数。Python 将浮点值存储在 `float` 数据类型中。

**复数：** 复数有两个部分：实数和虚数；两者成对出现。复数的虚部总是与一个 *j* 一起出现。如果我们创建一个实部为 4、虚部为 5 的复数，我们进行如下赋值：

```
cmplx_no = 4 + 5j
```

**布尔值：** 逻辑参数需要布尔值，在 Python 中表示为 `bool` 类型。`bool` 类型的变量可以是 `True` 或 `False`。请注意，两个关键字的首字母都是大写的。我们可以使用 `True` 或 `False` 关键字赋值，如下所示：

```
1. a=True
2. type(a)   # it returns the type of a as bool.
```

定义布尔变量的另一种方法是创建一个表达式来定义一个逻辑概念。例如，

```
bool_variable = 5 < 3
```

返回 `False`，因为 5 不小于 3。

### 3.2.1. 算术运算符

算术运算符 `+`、`-`、`*` 和 `/` 分别执行加法、减法、乘法和除法。这些操作可以使用括号 `()` 组合在一起。Python 支持的算术运算符在表 3.1 中给出。要理解这些运算符，请输入以下代码。

```
3+5-6

Output:
2

20-4*8

Output:
-12

(20-4*8)/3

Output:
-4

# division always returns a floating point number
10/4

Output:
2.5
```

整数，例如数字 20 的类型是 `int`，而 2.5 的类型是 `float`。要通过舍弃小数部分从除法中获得整数结果，我们使用 `//` 运算符。

```
50 // 8

Output:
6
```

要计算余数，我们使用 `%` 运算符。

```
50%8

Output:
2
```

要在 Python 中计算幂，我们使用 `**` 运算符。

```
2**5

Output:
32
```

使用混合类型操作数的运算返回具有 `float` 数据类型的输出。

```
type(4*3.4)

Output:
float
```

Python 内置支持复数，并使用 `j` 或 `J` 后缀表示虚部。例如：

```
2+7j

Output:
(2+7j)
```

**表 3.1：** Python 支持的算术运算符。

| 运算符及其符号 | 描述 | 示例 |
| :--- | :--- | :--- |
| 加法<br>+ | 将两个值相加。 | 3+4<br>输出：7 |
| 减法<br>- | 从左操作数中减去右操作数。 | 5-2<br>输出：3 |
| 乘法<br>* | 将操作数相乘 | 5*2<br>输出：10 |
| 除法<br>/ | 用左操作数除以右操作数。 | 5/2<br>输出：2.5 |
| 取模<br>% | 用左操作数除以右操作数，返回除法的余数。 | 15%6<br>输出：3 |
| 求幂<br>** | 计算左操作数的右操作数次幂。 | 3**3<br>输出：27 |
| 整除<br>// | 对左操作数除以右操作数执行整数除法，返回结果的整数部分。 | 20//3<br>输出：6 |

### 3.2.2. 赋值运算符

在 Python Notebook 中工作时，我们可以将结果存储在所谓的变量中。*变量* 就像一个容器，保存我们的信息。我们通过 Python 支持的多种赋值运算符将数据赋值给变量以进行存储，这些运算符在表 3.2 中给出。等号 (`=`) 用于将值赋给变量。

```
1. height = 10
2. width = 3 * 4
3. width * height
Output:
120
```

如果一个变量没有被赋值（未定义），当我们尝试使用它时会得到一个错误：

```
Height

Output:
NameError: name ‘Height’ is not defined
```

以下代码将 10 赋值给 `my_variable`，然后将值 10 加到 `my_variable`。因此，存储在 `my_variable` 中的结果是 20。

```
1. my_variable = 10
2. my_variable+=10
3. my_variable
Output:
20
```

尝试以下代码。

```
1. my_variable1 = 10
2. my_variable2 = 3
3. my_variable1**= my_variable2
4. my_variable1

Output:
1000
```

**表 3.2：** Python 的赋值运算符。

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| = | 将右操作数的值赋给左操作数。 | my_variable = 10<br>将值 10 赋给变量，即 my_variable。 |

### 3.2.3. 位运算符

位运算符对操作数的各个位进行操作。要理解位运算，我们需要了解计算机中数字的二进制表示。

计算机中的每个数字都表示为一系列0和1。例如，十进制数5在计算机中用8位二进制表示为0000 0101。

负十进制数在计算机中用左侧的1作为前导位来表示，而不是0。这个过程有两个步骤：

1.  对数字的各个位取反（这称为取数字的1的补码）。使用运算符 `~` 来取1的补码。
2.  在1的补码上加1（这称为取数字的2的补码）。

例如，十进制数-3可以通过首先取3（0000 0011）的1的补码（结果为二进制1111 1100）来转换为二进制。现在在1111 1100上加1得到1111 1101，这就是-3的二进制表示。要在Python中取数字3的负数，我们可以输入：

```
~3+1
Output:
-3
```

### 表 3.3：应用于操作数 x = 2（二进制为0000 0010）和 y = 5（二进制为0000 0101）的位运算符。

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| 按位与 & | 对于变量 x 和 y，按位与 `&` 在 x 和 y 的对应位都为1时返回1；否则返回0。 | x & y<br>输出：0 |
| 按位或 \| | 对于变量 x 和 y，按位或 `\|` 在 x 或 y 的对应位任一为1时返回1；否则返回0。 | x \| y<br>输出：7 |
| 按位取反 ~ | 对于变量 x，`~x` 返回 `-(x+1)`，即 x 的1的补码。 | ~x<br>输出：-3 |
| 按位异或 ^ | 对于变量 x 和 y，按位异或 `^` 在 x 和 y 的对应位只有一个为1时返回1；否则返回0。 | x ^ y<br>输出：7 |
| 按位右移 >> | 按位右移 `>>` 将操作数的位向右移动运算符右侧指定的整数位数。在 `>>` 右侧指定浮点数，例如 `y>>2.5`，会产生错误信息。 | y >> 2<br>输出：1 |
| 按位左移 << | 按位左移 `<<` 将操作数的位向左移动运算符右侧指定的整数位数。在 `<<` 右侧指定浮点数，例如 `y<<2.5`，会产生错误信息。 | x << 2<br>输出：8 |

### 3.2.4. 逻辑运算符

逻辑运算符作用于操作数，这些操作数可以取两个值之一：True 和 False。Python中使用的逻辑运算符如表3.4所示。

### 表 3.4：Python中的逻辑运算符。

| 逻辑运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| and | 仅当两个操作数都为真时返回 True。 | x=True<br>y=False<br>x and y<br><br>输出：False |
| or | 如果任一操作数为真，则返回 True。 | x=True<br>y=False<br>x or y<br><br>输出：True |
| not | 对操作数取反。 | x = True<br>not x<br><br>输出：False |

### 3.2.5. 比较运算符

这些运算符用于比较两个值是否相等，或者一个值是否大于另一个值，反之亦然。这些运算符返回的结果是 True 或 False。这些运算符在编程中广泛用于做出决策。表3.5给出了比较运算符的详细信息。

### 表 3.5：Python的比较运算符，其中 x = 8，y = 3

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| 等于 == | 检查两个操作数 x 和 y 是否相等。 | x == y<br>**输出：**<br>False |
| 不等于 != | 检查两个操作数 x 和 y 是否不相等。 | x != y<br>**输出：**<br>True |
| 大于 > | 检查一个操作数是否大于另一个操作数。 | x > y<br>**输出：**<br>True |
| 小于 < | 检查一个操作数是否小于另一个操作数。 | x < y<br>**输出：**<br>False |
| 大于或等于 >= | 检查一个操作数是否大于或等于另一个操作数。 | x >= y<br>**输出：**<br>True |
| 小于或等于 <= | 检查一个操作数是否小于或等于另一个操作数。 | x <= y<br>**输出：**<br>False |

### 3.2.6. 成员运算符

成员运算符用于查找特定项或项集是否存在于集合中。这些运算符是：

1. in
2. not in。

它们用于测试值或变量是否在序列（如字符串、列表、元组、集合和字典）中找到。这些运算符在以下示例中使用。

```
# x 是一个字符串
x = 'Hello world'

# 如果 H 在 x 中则返回 True
print('H' in x)

# 如果 Hello 不在 x 中则返回 True
print('Hello' not in x)
输出：
True
False
```

## 3.3. 字符串操作

字符串是一种用于表示文本的数据类型，包括数字、字母、空格以及逗号、句号和冒号等特殊字符。Python为我们提供了丰富的资源来操作字符串。

计算机使用名为 Unicode 的标准将字符串的每个字符转换为数字，并将该数字存储在内存中。Unicode 用于将文本编码和表示为数字。例如，字母 a 被转换为其 Unicode 值 97。在 Jupyter 单元格中输入 `ord("a")` 并按 *Enter* 键，可以观察到输出为 97。字符串可以通过以下方式指定：

-   将字符括在单引号（‘…’）中，或
-   将字符括在双引号（“…”）中。

输入以下代码以观察输出。

```
'A string enclosed in a single quote.'
输出：
'A string enclosed in a single quote.'

"Another way to specify a 'string'."
输出：
'Another way to specify a 'string'.'
```

我们可以使用 print 语句指定多个字符串。我们使用逗号将它们分隔开。这些字符串将被打印，中间用空格隔开。

```
print('apple', 'and banana', 'are fruits')

输出：
apple and banana are fruits
```

尝试在单引号括起的字符串中打印单引号，或在双引号括起的字符串中打印双引号，会产生如下错误信息。

```
print('Are n't, you said this.')

输出：
File «<ipython-input-96-868ddf679a10>», line 1
    print('Are n't, you said this.')
          ^
SyntaxError: invalid syntax
```

要打印此类字符，我们使用反斜杠 `\`，称为转义字符。

```
print('Are n\'t, you said this.')

输出：
Are n't, you said this.
```

`print()` 函数通过省略输出中的引号来产生可读的输出。它还可以通过使用转义字符执行特殊任务。例如，`\t` 生成制表符，`\n` 在 print 语句中产生换行。

```
print('Are n\'t, \t you said this.')
输出：
Are n't,    you said this.

print('Are n\'t, \n you said this.')
输出：
Are n't,
you said this.
```

当我们尝试使用以下语句显示目录路径（如 `C:\users\new_directory`）时，会得到如下输出：

```
print('c:\new_directory')

输出：
c:
ew_directory
```

原因是 `\n` 用于生成换行。为避免换行，我们在目录名开头使用字母 *r*，如下所示：

```
print(r'c:\new_directory')

输出：
c:\new_directory
```

字符串可以通过使用 `+` 运算符进行组合/连接。

```
1. str1 = 'Py'
2. str2 = 'thon'
3. str1 + str2

Output:
'Python'
```

与其他编程语言一样，Python 将字符串视为表示 Unicode 字符的字节数组。单个字符是长度为 1 的字符串。

### § 访问字符串的元素

Python 允许我们使用正索引和负索引来访问字符串的元素。Python 使用的索引方式如图 3.1 所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_66_0.png)

我们使用方括号来访问字符串的元素。例如：

```
1. x = "Hello world"
2. print(x[0])

Output:
H
```

请记住，在 Python 中索引从 0 开始。要访问字符串的最后一个字符，我们可以这样写：

```
print(x[-1])
Output:
d
```

### § 字符串切片

Python 允许通过索引字符串的元素来提取子字符串。这称为字符串切片。如果 `x` 是一个字符串，形式为 `x[p1:p2]` 的表达式将返回 `x` 中从位置 `p1` 到位置 `p2` 之前的部分。要访问字符串的多个字符，我们可以指定一个索引范围，如下所示：

```
print(x[0:5])
```

这将返回 `x` 中从索引 0 到 4 的字符，即 `Hello`。请注意，最后一个索引 5 不包含在内。要打印从特定索引到最后一个索引的字符串字符，我们可以使用：

```
print(x[6:len(x)])
```

以获得子字符串 'world' 作为输出。

当省略第一个索引时，切片从字符串的开头开始：`x[:p2]` 和 `x[0:p2]` 给出相同的结果。对于整数 `n`（0 ≤ n ≤ len(x)），`x[:n] + x[n:]` 将等于 `x`。

```
1. x = 'Hello world'
2. x[:6] + x[6:] == x
Output:
True
```

### § 字符串切片中的步长（Stride）

步长（stride）或步进（step）指定了在切片中检索每个字符后要跳过的字符数。当我们在字符串索引中添加另一个冒号时，我们指定了一个步长。要从索引 1 到索引 7 检索字符串 `x` 的每隔一个字符，我们可以添加另一个冒号并指定步长为 2，如下所示：

```
1. x = 'Hello world'
2. x[1:8:2]
Output:
‘el o’
```

我们可以指定一个负步长来反向遍历字符串。在这种情况下，第一个索引应大于第二个索引：

```
1. x = 'Hello world'
2. x[10:0:-2]
Output:
‘drwol’
```

请注意，字符串 `x` 的第一个字符 `H` 没有显示，因为我们指定了从 10 到 1 的索引范围（第二个索引排除了 O）。当我们编写以下脚本时，会得到不同的输出。

```
1. x = 'Hello world'
2. x[10::-2]
Output:
‘drwolH’
```

在这种情况下，字符串中对应字符 `H` 的索引 O 被包含在内。如果在字符串中反向步进时省略第一个和第二个索引，则第一个索引设置为字符串的末尾，第二个索引设置为开头。

我们可以使用 `*` 运算符与指定的整数值来多次复制字符串。要生成字符串 '123' 的三个副本，请输入。

```
1. str = '123' * 3
2. str
Output:
‘123123123’
```

以下命令从最后一个元素开始，反向步进，选取字符串 `str` 的每隔第三个元素。

```
1. str = '123' * 3
2. str[:: -3]
Output:
'333'
```

### § 内置字符串方法（函数）

Python 有一组可以应用于字符串的内置方法（函数）。我们给出这些方法的名称和用法。`strip()` 方法消除字符串开头或结尾的任何空白字符。

```
1. str1 = "   Hello world   "
2. print(str1.strip())
Output:
Hello world
```

`lower()` 方法返回小写形式的字符串。

```
1. str2 = "Hello World"
2. print(str2.lower())
Output:
hello world
```

`upper()` 方法返回大写形式的字符串。

```
1. str3 = "Hello World"
2. print(str3.upper())
Output:
HELLO WORLD
```

`replace()` 方法用另一个字符串替换指定的字符串。

```
1. str4 = "I like apples"
2. print(str4.replace("apples", "pineapples"))
Output:
I like pineapples.
```

`swapcase()` 方法返回字符串的副本，其中大写字母转换为小写，反之亦然。

```
‘Hello, how are YOU doing?’.swapcase()

Output:
‘hELLO, HOW ARE you DOING?’
```

`split()` 方法在找到方法输入中指定的分隔符的任何实例时，将字符串分解为子字符串：

```
1. str5 = ‘Hello, how are YOU doing?’
2. print(str5.split(“,”))
Output:
[‘Hello’, ‘ how are YOU doing?’]
```

**表 3.6：** 一些常用的 Python 字符串方法。

| 方法 | 描述 | 示例 |
|---|---|---|
| capitalize() | 将第一个字符转换为大写。 | ‘hello’.capitalize()<br>Output:<br>‘Hello’ |
| find() | 在字符串中搜索指定值并返回其位置。 | ‘hello’.find(‘o’)<br>Output:<br>4 |
| isalnum() | 如果字符串中的所有字符都是字母数字，则返回 True。 | ‘hello123’.isalnum()<br>Output:<br>True<br><br>‘hello*’.isalnum()<br>Output:<br>False. |
| isdecimal() | 如果字符串中的所有字符都是十进制数字，则返回 True。 | '2034'.isdecimal()<br>Output: True |
| islower() | 如果字符串中的所有字符都是小写，则返回 True。 | "Python".islower()<br>Output: False |
| isupper() | 如果字符串中的所有字符都是大写，则返回 True。 | "PYTHON".isupper()<br>Output: True |
| lower() | 将字符串转换为小写字符串。 | "PYTHON".lower()<br>Output: 'python' |
| partition() | 返回一个元组，其中字符串被分成三部分。 | "python".partition('t')<br>Output: ('py', 't', 'hon') |
| replace() | 返回一个字符串，其中指定值被替换为另一个指定值。 | "We learn ".replace('learn','have learned')<br>Output: 'We have learned' |
| rfind() | 在字符串中搜索指定值并返回其被找到的位置（索引）。 | "Data Science".rfind('Sc')<br><br>Output:<br>5 |
| split() | 在指定的分隔符处拆分字符串，并返回一个列表。 | "Data Science".split(" ")<br><br>Output:<br>['Data', 'Science'] |
| splitlines() | 在换行符处拆分字符串，并返回一个列表。 | """Learn Python for Data Science""".splitlines()<br><br>Output:<br>['Learn Python', 'for Data Science'] |
| startswith() | 如果字符串以指定值开头，则返回 True。 | "Data Science".startswith("D")<br><br>Output:<br>True |
| strip() | 通过删除开头和结尾的空格，返回字符串的修剪版本。 | " Python ".strip()<br><br>Output:<br>'Python' |
| swapcase() | 交换大小写，小写变为大写，反之亦然。 | "Hello123".swapcase()<br><br>Output:<br>'hELLO123' |
| title() | 将每个单词的第一个字符转换为大写。 | "python for data science".title()<br>Output: 'Python For Data Science' |
| upper() | 将字符串转换为大写。 | "python".upper()<br>Output: 'PYTHON' |

> **延伸阅读**
更多关于 Python 及其常用函数的信息可以在以下网址找到：
https://docs.python.org/3/tutorial/index.html

## 3.4. 处理条件语句和迭代

如果我们需要做出决策，就必须控制程序的流程。如果满足条件，我们运行单行或代码块；否则运行不同的行或代码块。在 Python 中做出决策，我们使用以下条件语句：

- 1. if，
- 2. elif，和
- 3. else。

*If* 语句可以单独使用；然而，*elif* 和 *else* 语句都必须与 *if* 语句一起使用。这些语句的详细信息及其用法在以下部分给出。

### 3.4.1. If、Elif 和 Else 语句

If 语句是条件语句最简单的例子。该语句的语法是：

```
if(condition):
    Statement1
```

if 语句后面的 Statement1 是缩进的。我们可以在 Statement1 之后有更多缩进的语句。在冒号 (:) 之后缩进量相同的语句在条件为 True 时运行。当条件为 False 时，Statement1 及其后面的缩进语句（如果存在）将不会执行。if 语句的流程图如图 3.2 所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_74_0.png)

例如，当我们记录学生在某一科目中获得的分数时，总分不应超过100分。当由于某些错误导致学生分数超过100分时，我们将显示警告或错误信息。包含if语句的Python脚本如下所示：

```python
obtained_marks = 80
if(obtained_marks > 100):
    print("Invalid marks.")
```

if(obtained_marks>100)后面的冒号（:）很重要，因为它将我们的条件与条件评估后要运行的语句分隔开。if()内的条件会被评估；如果条件满足则返回True，如果不满足则返回False。我们可以使用条件运算符、算术运算符和其他运算符来设计条件。我们也可以使用用户输入的变量值来形成条件。例如，我们可以要求用户输入学生的obtained_marks。

```python
print('Input marks of a student')
obtained_marks = int(input())
if(obtained_marks > 100):
    print("Invalid marks.")
```

请注意，input()函数从用户那里获取输入并将其保存为字符串。我们使用int(input())将字符串转换为整数。现在，如果我们运行此程序并输入任何大于100的值，我们会得到警告“Invalid marks.”。如果用户输入的分数是100或更少，我们不会收到任何警告信息。

#### else语句

else语句从不单独使用，它总是与一个关联的if语句一起使用，即if-else。if-else语句的语法如下所示。

```python
if(condition):
    Indented statement(s) when condition is True
else:
    Indented statement(s) when condition is not True (False)
```

例如，我们希望在学生的obtained_marks为80或更大时显示消息“Excellent”。否则，我们显示消息“Not excellent”。

```python
print('Input marks of a student')
obtained_marks = int(input())
if(obtained_marks >= 80):
    print("Excellent")
else:
    print("Not excellent")
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_76_0.png)

图3.3：*if-else*语句的流程图。

#### § 嵌套决策

要执行复杂决策，需要进行多次测试。Python允许我们通过嵌套决策来执行这些测试。执行嵌套决策的Python语句是*if-elif-else*语句。假设我们希望在学生的分数大于100或小于0时显示警告。此外，我们希望显示如下备注：

- 优秀：分数为80或更高。
- 不优秀：分数低于80。

```python
print('Input marks of a student')
obtained_marks = int(input())
if(obtained_marks > 100 or obtained_marks < 0):
    print("Invalid marks.")
elif(obtained_marks >= 80):
    print("Excellent")
else:
    print("Not excellent")
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_77_0.png)

**图3.4：** *if-elif-else*语句的流程图。

> **延伸阅读**

更多关于条件语句的信息可以在
https://www.techbeamers.com/python-if-else/ 找到

### 3.4.2. Switch语句

要做出多个决策，我们可以使用if、if-else或if-elif-else语句。然而，在这种情况下，使用switch语句更方便。其语法如下

```python
switch = {
    case1: value1,
    case2: value2,
    case3: value3,
    ...
}
switch.get(case)
```

例如，如果我们想显示一周中的某一天，我们输入以下内容。

```python
switch = {
    1: 'Monday',
    2: 'Tuesday',
    3: 'Wednesday',
    4: 'Thursday',
    5: 'Friday',
    6: 'Saturday',
    7: 'Sunday'
}
switch.get(5)
```

输出：
'Friday'

上述Python脚本的输出是'Friday'，因为case 5对应星期五。上述实现switch case语句的方法使用了字典。我们将在本章的3.6节中详细介绍字典，即多个项目的集合。

### 3.4.3. For循环

有时，我们需要多次执行一项任务。为此，我们使用Python的迭代语句。当我们必须执行一项任务特定次数时，我们使用*for循环*语句。这个循环有明确的开始和结束。*for循环*执行的次数取决于我们作为输入提供给循环的变量中的元素数量。*for循环*的语法如下。

```python
for loop_variable in input_variable:
    Statement(s) to be executed in the for loop
```

*for循环*的流程图如图3.5所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_79_0.png)

请注意，*for循环*主体中要执行的语句是缩进的。*for循环*内部使用的loop_variable以及*for循环*运行的次数取决于input_variable。要观察*for循环*的工作原理，请输入以下代码：

```python
fruits = ["pineapple", "orange", "banana"]
for k in fruits:
    print(k)
```

输出：
pineapple
orange
Banana

在这个例子中，fruits是for循环的input_variable，它是一个包含三个水果项目的列表。循环运行三次迭代，因为存储在变量fruits中的项目数量是三个。

一个有用的函数range()在for循环中用于生成一系列数字。例如，range(10)将生成从0到9的数字（10个数字）。以下代码生成前10个数字。

```python
for j in range(10):
    print(j)
```

输出：
0
1
2
3
4
5
6
7
8
9

另一个步长不是1的例子如下：

```python
for x in range(2, 10, 3):
    print(x)
```

输出：
2
5
8

在range(2, 10, 3)中，3是步长。两个有用的语句

1. break 和
2. continue

经常在迭代语句中使用。前者语句中断循环的执行并强制控制退出循环。后者语句跳过*for循环*中关键字continue之后的所有语句。它们的用法最好通过以下示例来说明：

```python
fruits = ["pineapple", "orange", "banana", "melon",
    "dates"]
for k in fruits:
    if k == "banana":
        continue
    print(k)
    if k == "melon":
        break
```

输出：
pineapple
orange
melon

这段代码没有打印单词banana，因为当k的值等于banana时，*continue*语句会运行。请注意，print(k)语句不在if的主体中，因为它没有与*if*语句一起缩进。此外，当k等于melon时，代码在打印单词melon后立即中断。有趣的是，*for循环*可以与*else*语句一起使用来表示循环的结束，如以下代码所示：

```python
numbers = [0, 1, 2, 3, 4, 5]
for i in numbers:
    print(i)
else:
    print("No items left.")
```

输出：
0
1
2
3
4
5
No items left.

### 3.4.4. While循环

第二种常用的迭代语句是*while循环*，它迭代执行某段代码，直到满足一个或多个条件。*while循环*的语法如下。

```python
while (condition):
    Statement(s) to be executed in the while loop
```

例如，我们想将1到10的自然数相加。我们可以使用while循环，如下所示：

```python
# Program to add natural numbers provided by the user.
n = int(input("Enter an integer = "))
# initialize sum to 0 and a variable k as a counter
sum = 0
k = 1
while k <= n:
    sum = sum + k
    k = k+1    # update counter
print("The sum of first", n, "natural number is=", sum)
```

当我们运行这个程序时，会被要求输入一个自然数。当我们输入3时，得到的和是6；如果输入10，得到的和是55。如果输入的数字不是int类型，我们会得到一个错误。例如，

```
Enter an integer = 10.5
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-153-56101a25f19a> in <module>
      1# Program to add natural numbers provided by the user.
----> 2n = int(input("Enter an integer = "))
      3# initialize sum to 0 and a variable k as a counter
      4 sum =0
      5 k =1

ValueError: invalid literal for int() with base 10: '10.5'
```

与*for循环*类似，我们也可以在*while循环*内部使用break、continue和else语句。*while循环*的流程图如图3.6所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_83_0.png)

**图3.6：** *while循环*的流程图。

#### § 嵌套循环

*for* 循环和 *while* 循环都可以在彼此内部使用。这被称为嵌套循环，用于处理二维数据。例如，如果我们有两个变量，并且想要打印这两个变量的所有组合，我们可以编写一个使用两个 *for* 循环的程序，其中一个嵌套在另一个内部。

```
1. properties = ["red", "round", "tasty"]
2. fruits = ["apple", "orange", "banana"]
3. for j in properties:
4.     for k in fruits:
5.         print(j, k)
Output:
red apple
red orange
red banana
round apple
round orange
round banana
tasty apple
tasty orange
tasty banana
```

> **延伸阅读**
> 关于条件语句的更多信息，请访问
> https://bit.ly/3hQUFay

## 3.5. Python 函数的创建与使用

在编程中，一段仅在被调用时才运行的代码块被称为函数。函数执行特定的任务。在 Python 中，我们可以使用关键字 `def` 来创建/定义一个函数。例如，我们可以编写以下两行代码来定义一个名为 `my_function1` 的函数：

```
1. def my_function1():
2.     print("This is my first Python function")
```

要运行此函数，我们输入其名称。

```
my_function1()

**Output:**
This is my first Python function.
```

我们可以向函数输入数据，这被称为参数或实参，传递给函数。例如，我们可以向函数输入一个字符串，如下所示：

```
1. def my_function2(str_in):
2.     print("This is " + str_in)
3. 
4. my_function2("Banana")
5. my_function2("Apple")
6. my_function2("Lemon")
**Output:**
This is Banana
This is Apple
This is Lemon
```

如果我们事先不知道将传递给函数的参数数量，我们可以在函数定义中的参数名前添加一个 `*`。这样，函数就可以接收多个输入/参数，并可以相应地访问这些项。例如：

```
1. def my_function3(*fruits):
2.     print(fruits[2], "is the sweetest fruit.")
3. my_function3("Orange", "Apple", "Mango") # Giving 3 inputs.
**Output:**
Mango is the sweetest fruit.
4. my_function3("Orange", "Mango","Apple","dates")
    # Giving 4 inputs
**Output:**
Apple is the sweetest fruit.
```

函数可以返回数据作为结果。要从函数获取返回值，请使用 `return` 语句，如下所示。

```
1. def my_function4(x):
2.     return 100 * x
3. print(my_function4(2))
4. print(my_function4(8))
5. print(my_function4(100))
Output:
200
800
10000
```

要计算一个数的阶乘，我们可以使用 *for* 或 *while* 循环来获取前 N 个自然数的乘积。另一种计算阶乘的方法是使用函数递归，即函数递归地调用自身。为了说明这个想法，我们通过递归计算一个函数的阶乘。数字 N 的阶乘定义为

N! = 1*2*3* ... *(N-2)*(N-1)*N。

5 的阶乘是

5! = 1*2*3*4*5=120

让我们输入以下程序来使用递归实现阶乘计算。

```
1. def func_factorial(integer):
2.     if integer ==0:
3.         print("The factorial of 0 is 1")
4.     elif integer <0:
5.         print("The factorial of a negative number does not exist")
6.     elif integer ==1:
7.         return integer
8.     else:
9.         return integer*func_factorial(integer-1)
```

请注意，0 的阶乘是 1，负数的阶乘不存在。因此，我们使用 *if* 和 *elif* 语句包含了这些条件。该函数检查输入是否

1. 等于 0
2. 小于 0
3. 等于 1 或
4. 大于 1。

要测试函数 `func_factorial()`，让我们运行以下代码行。

```
1. print(func_factorial(5))
2. print(func_factorial(-5))
3. print(func_factorial(0))
Output:
120
The factorial of a negative number does not exist
None
The factorial of 0 is 1
None
```

输出中的 `None` 表示函数对于 0 和负数输入没有返回任何数值。

Python 提供了一个小型函数，称为 **lambda 函数**，它接受任意数量的输入参数，但只有一个表达式。要定义一个 lambda 函数，我们使用

```
lambda *arguments* : *expression*
```

使用 lambda 函数，我们可以从每个输入数字中减去 5，例如，如下所示。

```
1. x = lambda arg : arg - 5
2. print(x(10))
3. print(x(20))
4. print(x(30))
Output:
5
15
25
```

lambda 函数通常在另一个函数内部匿名使用。例如，我们有一个函数，它接受一个输入参数，并将该参数与一个未知数相乘。

```
1. def my_lambda_func(n):
2.     return lambda arg : arg * n
```

我们使用这个函数定义 `my_lambda_func()` 来创建另一个函数，该函数总是将输入数字乘以三。

```
1. mytripler = my_lambda_func(3)
2. print(mytripler(2))
3. print(mytripler('A'))
4. print(mytripler(100))
Output:
6
AAA
300
```

## 3.6. 数据存储

除了我们之前讨论过的 `int`、`float` 和 `str` 数据类型外，Python 还提供了集合数据类型来存储来自字母、数字、字符串、字母数字和特殊字符的混合条目。Python 的四种集合数据类型如下所示。

- **列表（List）：** 它是一个有序的、可变的集合。它允许重复条目。
- **元组（Tuple）：** 它是一个有序的、不可变的集合。它也允许重复条目。
- **集合（Set）：** 它是一个无序且无索引的集合。它不允许重复条目，就像数学中的集合一样。
- **字典（Dictionary）：** 它是一个无序的、可变的、有索引的条目集合。它不允许重复条目。

我们将在以下章节中讨论这些数据类型。

### 3.6.1. 列表

列表是一个有序且可变的元素集合。在 Python 中，列表用方括号书写。例如，要创建一个名为 `fruitlist` 的列表，请输入以下代码：

```
1. fruitlist = ["apple", "orange", "banana", "melon"]
2. print(fruitlist)
```

我们可以通过引用索引号来访问列表的项/元素。例如，要打印列表中的第二个元素 "orange"，我们输入以下代码：

```
print(fruitlist[1])
```

如前所述，Python 允许负索引。索引号 -1 指向列表的最后一项，-2 指向倒数第二项，依此类推。例如，要打印列表中的倒数第二项 "banana"，请输入以下代码：

```
1. fruitlist = ["apple", "orange", "banana", "melon"]
2. print(fruitlist[-2])
```

要返回列表的第三和第四个元素，请输入：

```
1. # 访问索引 2 和 3 处的元素，但不包括 4。
2. print(fruitlist[2:4])
```

尝试以下操作，并观察输出。

```
1. # 返回从开始到 "banana" 的列表元素
2. print(fruitlist[:3])
3.
4. # 返回从 "banana" 到最后一个元素的元素
5. print(fruitlist[2:])
6.
7. # 返回从索引 -3 到 -1 的元素
8. print(fruitlist[-3:-1])
```

由于列表是可变的，我们可以通过使用其索引来更改特定元素的值。例如，要更改 `fruitlist` 的第二个元素，请输入以下内容：

```
1. fruitlist[1] = "dates"
2. print(fruitlist)
Output:
['apple', 'dates', 'banana', 'melon']
```

我们可以使用关键字 `in` 来检查列表中是否存在某个元素，如下所示：

```
1. if "apple" in fruitlist:
2.     print("apple is present in the list")
Output:
apple is present in the list
```

**表 3.7：** 列表数据类型的一些有用方法。

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| append() | 将一个项添加到列表的末尾 | fruitlist = ["apple", "orange", "banana", "melon"]<br>fruitlist.append('watermelon')<br>fruitlist<br>Output:<br>['apple', 'orange', 'banana', 'melon', 'watermelon'] |
| insert() | 在指定索引处添加一个项。 | fruitlist.insert(1, 'cherry')<br>fruitlist<br>Output:<br>['apple', 'cherry', 'orange', 'banana', 'melon', 'watermelon'] |
| remove() | 移除指定的项。 | fruitlist.remove("banana")<br>print(fruitlist)<br>Output:<br>['apple', 'cherry', 'orange', 'melon', 'watermelon'] |
| clear() | 清空列表。 | fruitlist.clear()<br>print(fruitlist)<br>Output:<br>[] |
| copy() | 我们不能通过输入 `fruitlist2 = fruitlist` 来复制列表，因为 `fruitlist2` 只是 `fruitlist` 的一个引用。对 `fruitlist` 所做的更改会自动反映到 `fruitlist2` 上。复制列表元素的一种方法是使用列表方法 `copy()`。 | fruitlist = ["apple", "orange", "banana", "melon"]<br>fruitlist2 = fruitlist.copy()<br>print(fruitlist2)<br>Output:<br>['apple', 'orange', 'banana', 'melon'] |
| list() | 它将列表的元素复制到另一个列表中。 | fruitlist = ["apple", "orange", "banana", "melon"]<br>fruitlist2 = list(fruitlist)<br>print(fruitlist2)<br>Output:<br>['apple', 'orange', 'banana', 'melon'] |

### 3.6.2. 元组

元组是一个有序且不可更改的集合。在 Python 中，元组使用圆括号 () 编写。例如，要创建一个元组，请输入：

```
mytuple = ("Python", "for", "Data Science")
print(mytuple)
Output:
('Python', 'for', 'Data Science')
```

与列表类似，我们可以使用 [ ] 访问元组的元素。例如：

```
print(mytuple[2])
Output:
Data Science
```

元组可以使用负数索引和索引范围，其使用方式与列表相同。由于元组是不可变的，一旦创建，我们就无法更改其中的值。但是，有一个解决方法：

- 1. 将元组转换为列表，
- 2. 修改列表，然后
- 3. 将列表转换回元组。

```
mytuple = ("Python", "for", "Data Science")
mylist = list(mytuple)
mylist[1] = "is handy for"
mytuple = tuple(mylist)
print(mytuple)
Output:
('Python', 'is handy for', 'Data Science')
```

与列表类似，我们可以：

- 使用 for 循环遍历元组的元素；
- 使用关键字 in 检查指定元素是否存在于元组中；
- 使用 len() 方法确定元组的元素数量；以及
- 使用 + 运算符连接两个或多个元组。

一旦元组创建，我们就无法向其添加项目。但是，我们可以使用 *del mytuple* 完全删除该元组。

#### 元组方法

**count()** 返回指定值在元组中出现的次数。

```
mytuple = ('Python', 'is handy for', 'Data Science')
print(mytuple.count('Data'))
print(mytuple.count('Data Science'))
Output:
0
1
```

**index()** 在元组中搜索指定值并返回其找到的位置。例如，

```
print(mytuple.index('Data Science'))
print(mytuple.index('Data'))
Output:
2
ValueError: tuple.index(x): x not in tuple
```

如果指定值不在元组中，我们会得到一个 ValueError。

### 3.6.3. 集合

集合是一个无序且无索引的元素集合。在 Python 中，集合使用花括号 { } 编写。例如，

```
myset = {"cat", "tiger", "dog", "cow"}
print(myset)
Output:
{'cat', 'tiger', 'dog', 'cow'}
```

由于集合是无序的，其元素没有关联的索引。但是，我们可以使用 *for 循环* 遍历集合的元素。

```
myset = {"cat", "tiger", "dog", "cow"}
for x in myset:
    print(x)
Output:
cow
dog
cat
tiger
```

请注意，打印输出中没有顺序。我们也可以使用关键字 *in* 检查指定值是否存在于集合中。例如，

```
print("tiger" in myset)
print("lion" in myset)
Output:
True
False
```

一旦集合创建，我们就无法更改其元素。但是，我们可以添加新项目。我们使用 **add()** 方法向集合中添加一个元素。

```
myset = {"cat", "tiger", "dog", "cow"}
myset.add("sheep")
print(myset)
Output:
{'cow', 'sheep', 'dog', 'cat', 'tiger'}
```

请注意，输出中没有顺序。要添加多个元素，我们使用 **update()** 方法。

```
myset = {"cat", "tiger", "dog", "cow"}
myset.update(["sheep", "goat", "sheep"])
print(myset)
Output:
{'cow', 'sheep', 'dog', 'cat', 'tiger', 'goat'}
```

请注意，'sheep' 在输出中只出现一次，因为集合中不允许重复。**len(myset)** 方法给出集合的元素数量。

我们可以使用 **remove()** 或 **discard()** 方法从集合中移除一个元素。例如，我们使用 remove() 方法移除 "cow"。

```
myset = {"cat", "tiger", "dog", "cow"}
myset.remove("cow")
print(myset)
Output:
{'tiger', 'dog', 'cat'}
```

我们可以使用 **union()** 方法在 Python 中连接两个或多个集合，或者使用 **update()** 方法将一个集合的所有元素插入到另一个集合中。输入以下代码：

```
myset1 = {"A", "B", "C"}
myset2 = {1, 2, 3}
myset3 = myset1.union(myset2)
print(myset3)
Output:
{'B', 1, 2, 3, 'A', 'C'}
```

此外，我们可以：

- 使用 pop() 方法移除集合的最后一个项目；
- 使用 clear() 方法清空集合；以及
- 使用关键字 *del* 完全删除集合。

### 3.6.4. 用于数据索引的字典

字典是一个无序、可更改且有索引的项目集合。Python 字典为每个元素都有一个键:值对。字典针对已知键时检索值进行了优化。要在 Python 中创建字典，我们用逗号分隔键:值元素对，并将它们放在花括号 { } 内。例如，以下代码创建了一个名为 mydict 的字典。

```
mydict = {
    "name": "Python",
    "purpose": "Data science",
    "year": 2020
}
print(mydict)
Output:
{'name': 'Python', 'purpose': 'Data science', 'year': 2020}
```

值可以重复，并且可以是任何数据类型。但是，键必须是唯一的、不可变的字符串、数字或元组。我们使用**方括号**通过引用其键名来访问字典的指定值，如下所示。

```
# accesses value for key 'name'
print(mydict['name'])

# accesses value for key 'purpose'
print(mydict.get('purpose'))
Output:
Python
Data science
```

当我们尝试访问一个不存在的键时，我们会得到一条消息：None。

```
print(mydict.get('address'))
Output:
None
```

如果我们运行 print(mydict['address'])，我们会得到以下错误：
KeyError: 'address'

此错误表明键 'address' 不存在。我们可以通过引用其键名来更改特定元素的值，如下所示：

```
mydict["year"] = 2019
mydict
Output:
{'name': 'Python', 'purpose': 'Data science', 'year': 2019}
```

我们可以使用返回字典 *键* 的 *for 循环* 来遍历字典。

```
for k in mydict:
    print(k)
Output:
name
purpose
year
```

我们也可以返回 *值*。

```
for k in mydict:
    print(mydict[k])
Output:
Python
Data science
2019
```

如果我们使用以下方式，我们可以得到相同的输出。

```
for k in mydict.values():
    print(k)
```

我们可以使用 items() 方法遍历字典并同时访问键和值，如下所示。

```
for x, y in mydict.items():
    print(x, y)
Output:
name Python
purpose Data science
year 2019
```

我们可以使用条件 *if* 语句检查键是否存在于字典中。

```
if "purpose" in mydict:
    print("'purpose' is one of the valid keys")
Output:
'purpose' is one of the valid keys
```

可以通过使用新键并为该键分配值来向字典添加新元素，如下所示。

```
mydict["pages"] = 300
print(mydict)
Output:
{'name': 'Python', 'purpose': 'Data science', 'year': 2019, 'pages': 300}
```

pop() 方法移除具有指定键名的元素。关键字 *del* 也执行相同的操作。

```
mydict.pop("year")
# or use del mydict["year"] to get same result
print(mydict)
Output:
{'name': 'Python', 'purpose': 'Data science', 'pages': 300}
```

当我们使用 del mydict 时，关键字 *del* 会删除整个字典。clear() 方法删除字典的所有元素。

1. mydict.clear()
2. mydict
输出：
{ }

我们可以通过使用 `len(dictionary_name)` 来打印字典中键或值的数量。

```
1. mydict = {
2. "name": "Python",
3. "purpose": "Data science",
4. "year": 2020
5. }
6. print(len(mydict))
输出：
3
```

我们不能通过输入 `mydict2 = mydict` 来复制字典，因为 `mydict2` 只是对原始字典 `mydict` 的一个引用。对 `mydict` 所做的更改会自动反映到 `mydict2` 上。复制字典元素的一种方法是使用下面给出的 `copy()` 方法。

```
1. mydict2 = mydict.copy()
2. print(mydict)
3. print(mydict2)
输出：
{'name': 'Python', 'purpose': 'Data science', 'year': 2020}
{'name': 'Python', 'purpose': 'Data science', 'year': 2020}
```

#### 嵌套字典

一个字典包含在另一个字典中，称为嵌套字典。我们可以在一个字典中包含多个字典。例如，以下代码将创建一个名为 `family` 的字典，其中包含另外三个字典：`child1`、`child2` 和 `child3`。

```
1. child1 = {
2.     "name" : "John",
3.     "dob" : 2004
4. }
5. child2 = {
6.     "name" : "Jack",
7.     "dob" : 2007
8. }
9. child3 = {
10.    "name" : "Tom",
11.    "dob" : 2011
12. }
13.
14. family = {
15.    "child1" : child1,  # child1 被放置在字典 family 中
16.    "child2" : child2,  # child2 被放置在字典 family 中
17.    "child3" : child3   # child3 被放置在字典 family 中
18. }
19. family                # 显示字典 family
输出：
{'child1': {'name': 'John', 'dob': 2004},
 'child2': {'name': 'Jack', 'dob': 2007},
 'child3': {'name': 'Tom', 'dob': 2011} }
```

我们可以通过使用以下方式来访问嵌套字典的元素，例如：

```
family['child1'].items()

输出：
dict_items([('name', 'John'), ('dob', 2004)])
```

> 延伸阅读
更多关于 Python 的详细教程可以在 https://bit.ly/2DghAe5 找到。

## 3.7. 练习题

**问题 1：**
当我们必须仅基于一个条件做出决策时，通常使用哪个语句？

- A. If 语句
- B. else 语句
- C. For 循环
- D. A 和 B 都是

**问题 2：**
当我们需要迭代执行固定次数的代码时，通常使用哪个语句？

- A. If 语句
- B. else 语句
- C. For 循环
- D. A 和 B 都是

**问题 3：**
如果我们输入 `19 / 3`，输出会是什么？

- A. 6
- B. 6.333333333333333
- C. 1
- D. 未给出

**问题 4：**
如果我们输入 `17 // 4`，输出会是什么？

- A. 4
- B. 1
- C. 4.25
- D. 68

**问题 5：**
如果我们输入 `45 % 7`，输出会是什么？

- A. 6
- B. 3
- C. 6.428571428571429
- D. 未给出

**问题 6：**
如果我们输入以下代码，输出会是什么？

```
word = 'Python'
word[1]
```

- A. 'P'
- B. 'p'
- C. 'y'
- D. 'Y'

**问题 7：**
如果我们输入以下代码，输出会是什么？

```
word = 'Python'
word[-2]
```

- A. 'n'
- B. 'o'
- C. 'h'
- D. 'P'

**问题 8：**
当我们运行以下代码时，如果输入学生成绩为 80，输出会是什么？

```
1. print('Input marks of a student')
2. obtained_marks = int(input())
3. if(obtained_marks > 100 or obtained_marks < 0):
4.     print("Invalid marks.")
5. elif(obtained_marks >= 80):
6.     print("Excellent")
7. else:
8.     print("Not excellent")
```

- A. 不会打印任何内容
- B. Not excellent
- C. Excellent
- D. Invalid marks.

**问题 9：**
假设我们运行了以下代码片段。

```
1. mybirds = ["Parrot", "Sparrow", "Crow", "Eagle"]
2. mybirds.insert(1, 'Crow')
3. mybirds
```

结果会是什么？

- A. ['Parrot', 'Sparrow', 'Crow', 'Eagle']
- B. ['Parrot', 'Sparrow', 'Crow', 'Crow', 'Eagle']
- C. ['Parrot', 'Crow', 'Sparrow', 'Crow', 'Eagle']
- D. ['Crow', 'Parrot', 'Sparrow', 'Crow', 'Eagle']

**问题 10：**
如果我们运行了以下代码片段，结果会是什么？

```
1. mybirds = ["Parrot", "Sparrow", "Crow", "Eagle"]
2. mybirds.remove("Pigeon")
3. mybirds
```

- A. ['Parrot', 'Sparrow', 'Crow', 'Eagle']
- B. ['Parrot', 'Sparrow', 'Crow', 'Eagle', 'Pigeon']
- C. 将显示一条错误消息
- D. 未给出

# 数据获取

## 4.1. 引言

正如第 1 章前面所讨论的，收集、预处理、清理、可视化、分析、建模和解释数据的过程称为数据科学流水线。该流水线的主要步骤如下：

- 数据获取，
- 数据准备，
- 探索性数据分析，
- 数据建模与评估，以及
- 结果的解释与报告。

本章将详细解释数据获取步骤，并提供实用的 Python 示例。本书后续章节将解释数据获取之后的流水线步骤。在以下各节中，我们将描述获取数据的不同方法。

## 4.2. 数据类型

任何数据科学应用都需要数据。数据存储在不同的地方，具有多种格式，并且通常是无组织的。此外，相同的数据可以有多种不同的解释方式。每个组织存储数据的方式不同，访问和查看数据的方法也不同。简而言之，在进行任何数据科学工作之前，我们应该探索如何以多种形式访问数据。幸运的是，Python 为我们提供了多种函数，以便在从不同来源获取数据时对其进行操作。

在深入探讨数据获取所涉及的过程之前，我们先讨论数据类型。数据可以分为四大类：

1. 名义数据，
2. 有序数据，
3. 区间/基数数据，以及
4. 比率数据。

![](img/4a2f043e93bf301e888d5f204f4a53ad_107_0.png)

**名义数据**可以组织成类别，例如，性别、宠物类型、城市名称等。名义数据不同于数值数据。

**有序数据**可以按大小、重要性或其他特征进行排序或分级。例如，学生在考试中获得的成绩就是有序数据。如果我们给学生分配 A、B、C 和 D 等级，我们就是根据他们的表现进行排名。一个人的身高：高、中等或矮也是有序数据。

**区间（基数）数据**是指由单位/区间组成的数据。在这类数据中，较大的数字大于较小的数字。其示例包括使用时钟测量的时间。时间是一种循环度量，会从零开始重新计时。此外，10 分钟和 20 分钟之间的差值（任意区间）与 20 分钟和 30 分钟之间的差值（另一个区间）是相同的。日历日期、智商分数、摄氏或华氏温度等是区间数据的其他示例。

**比率数据**与区间数据一样，具有数值。然而，与区间数据中零是任意的不同，在比率数据中，零是绝对的。这意味着比率数据不能有负值。以厘米、米、英寸或英尺测量的身高是比率数据的一个示例，因为测量的身高永远不会是负数。另一方面，像温度这样的区间数据可以是 -25 摄氏度。但是，当温度以开尔文为单位测量时，它就变成了比率数据，因为在开尔文标度中零是绝对的，开尔文温度不可能低于零度。

## 4.3. 将数据加载到内存中

数据可能在线上或线下的任何地方。我们必须将数据加载到计算机系统的内存中才能访问它。数据集通常按列和行排列，其中列表示特征或变量，行表示数据集中特定示例（行）的变量集合。让我们创建一个新的文本文件，如下所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_109_0.png)

假设我们有以下数据集，将其存储在一个文件中，并将文件命名为 `days_of_week.txt`。

```
Monday       1
Tuesday      2
Wednesday    3
Thursday     4
Friday       5
Saturday     6
Sunday       7
```

图 4.2 展示了如何创建一个新的文本文件。在 Python 中，`open()` 方法用于打开文件。输入以下代码行以将 `days_of_week.txt` 直接加载到内存中。

## 4.4. 采样数据

将数据加载到内存中会获取数据集的所有列和行。当我们只需要少量示例（行）时，就需要对数据进行采样。这意味着检索少量行或记录，例如每隔三行取一行，或随机选择行作为数据样本。以下代码从 `days_of_week.txt` 文件中检索每隔三行的数据。

```python
1. n = 3
2. myfile = open("days_of_week.txt")
3. for k, observation in enumerate(myfile):
4.     if k % n==0:
5.         print('Sampling rows: ' + str(k) + ', Retrieved data ' + observation)
```

输出：
```
Sampling rows: 0, Retrieved data Monday    1
Sampling rows: 3, Retrieved data Thursday   4
Sampling rows: 6, Retrieved data Sunday     7
```

上述代码使用了内置函数 `enumerate()`，它通过向其输入（称为可迭代对象）添加一个计数器来跟踪迭代次数。在我们的例子中，`myfile` 是可迭代对象。函数 `enumerate()` 以枚举对象的形式返回其输入。枚举对象直接用于 `for` 循环中，以访问数据集的元素。

## 4.5. 从文件读取

Microsoft Excel 和其他 MS Office 应用程序存储格式化数据。本示例中使用的 `trigonometric_functions.xls` 文件提供了正弦、余弦和正切值与角度（以度为单位）的对应列表，如图 4.3 所示。我们按照图 4.2 中的步骤将其存储在 Jupyter Notebook 的主页面上。

![](img/4a2f043e93bf301e888d5f204f4a53ad_112_0.png)

**图 4.3：** 存储在 MS Excel 文件 `trigonometric_functions.xls` 中的三角函数正弦、余弦和正切的数据表。

一个 MS Excel 文件可以包含多个工作表；我们必须告诉 Python 库 Pandas 要处理的工作表名称。我们通过点击 *New* 按钮旁边的上传按钮来上传 `trigonometric_functions.xls` 文件，如图 4.2 所示。要从 MS Excel 文件的 Sheet1 中读取值，我们导入 Python 库 Pandas。输入以下代码。

```python
1. import pandas as pd
2. xl_file = pd.ExcelFile("trigonometric_functions.xlsx")
3. trig_values = xl_file.parse('Sheet1')
4. print(trig_values)
```

输出：
```
    Degrees      Sine  Cosine  Tangent
0        0  0.0000  1.0000   0.0000
1        1  0.0175  0.9998   0.0175
2        2  0.0349  0.9994   0.0349
3        3  0.0523  0.9986   0.0524
4        4  0.0698  0.9976   0.0699
..      ...     ...     ...      ...
356    356 -0.0698  0.9976  -0.0699
357    357 -0.0523  0.9986  -0.0524
358    358 -0.0349  0.9994  -0.0349
359    359 -0.0175  0.9998  -0.0175
360    360  0.0000  1.0000   0.0000

[361 rows x 4 columns]
```

内置的 Pandas 构造类 `ExcelFile()` 创建了一个指向 MS Excel 文件 `trigonometric_functions.xlsx` 的指针。Python 解析器 `parse()` 将 Excel 工作表作为输入。最后，`print` 命令打印指定工作表的内容以及行数和列数。

逗号分隔值（CSV）文件是一种流行的数据存储文件格式。它是一种纯文本文件，使用特定的结构来组织表格数据。由于它是文本文件，它只包含 ASCII 或 Unicode 字符的文本数据。通常，CSV 文件使用逗号来分隔每个特定的数据值。下面给出了一个 CSV 文件结构的示例。

```
column 1 name,column 2 name, column 3 name
first row data 1,first row data 2,first row data 3
second row data 1,second row data 2,second row data 3
```

通常，第一行标识数据列的名称。每个后续行代表数据集中的示例。分隔符字符称为 *delimiter*。除了逗号，分隔符可以是制表符（`\t`）、冒号（`:`）或分号（`;`）。解析 CSV 文件需要我们知道使用的是哪种分隔符。

CSV 文件是从电子表格和数据库导出数据的便捷方式。由于 Python 支持文本文件输入和字符串操作，直接处理 CSV 文件非常方便。我们创建一个示例 CSV 文件，内容如下，并按照图 4.2 中给出的步骤将其保存为 `example_csv.txt`。

```
name,age,designation
John,50,Manager
Julia,40,Assistant Manager
Tom,30,Programmer
Sophia,25,Accountant
```

输入以下代码以读取此文件的内容。

```python
1. import csv
2. csv_file = open('example_csv.txt')
3. csv_reader = csv.reader(csv_file, delimiter=',')
4. line_count = 0
5. for row in csv_reader:
6.     if line_count == 0:
7.         print(f'Column names are {", ".join(row)}')
8.         line_count += 1
9.     else:
10.        print(f'\n        t{row[0]} is {row[1]} year old, and works as {row[2]}.')
11.        line_count += 1
12. print(f'Processed {line_count} lines.')
```

输出：
```
Column names are name, age, designation
John is 50 years old and works as Manager.
Julia is 40 years old and works as Assistant Manager.
Tom is 30 years old and works as Programmer.
Sophia is 25 years old and works as Accountant.
Processed 5 lines.
```

`join()` 方法接受其输入参数中的所有项目，并将它们连接成一个字符串。`{", ".join(row)}` 使用逗号将所有行值连接在一起。

要在字符串字面量中嵌入带格式的 Python 表达式，我们使用 F-strings。当在字符串开头放置前缀 `f` 时，就创建了一个 F-string。`*if*` 和 `*else*` 语句都使用 F-string 来打印变量 `row` 的值。

上述读取 CSV 文件的方法似乎相当复杂。我们可以使用 Pandas 库轻松处理 CSV 文件，如下所示。

```python
1. import pandas as pd
2. data1 = pd.read_csv("example_csv.csv")
3. data1.head()
```

输出：
| | name | age | designation |
|---|---|---|---|
| 0 | John | 50 | Manager |
| 1 | Julia | 40 | Assistant Manager |
| 2 | Tom | 30 | Programmer |
| 3 | Sophia | 25 | Accountant |

`read_csv("example_csv.csv")` 函数读取 CSV 文件，而 `head()` 函数返回数据的前五行。如果我们为 `head()` 函数指定一个整数作为输入，它将返回由整数输入指定的行数。

## 4.6. 从网络获取数据

标记语言用于在基于计算机的文本处理系统中注释和格式化文本。超文本标记语言（HTML）和可扩展标记语言（XML）是网站中使用最广泛的两种标记语言，它们使每个网页都成为一个结构化文档。网页上存储着大量数据；因此，从中获取数据非常有用。

通常，网站上的数据不是以方便的格式（如 CSV）呈现的。我们必须以对我们有用的格式从网络获取数据，同时还需要保留数据的结构。为此，我们执行 **网络抓取**，即使用计算机程序扫描网页并获取所需数据的做法。

Python 的 `lxml` 库为我们提供了非常快速地解析 XML 和 HTML 文档的资源。我们导入以下内容来处理对 HTML 文档的请求。

```python
1. from lxml import html
2. import requests
```

我们使用 **`requests.get()`** 来获取包含检索数据的网页。接下来，我们使用 `html` 模块解析它，并将结果保存在树结构 `mytree` 中。

```python
1. page = requests.get('http://econpy.pythonanywhere.com/ex/001.html')
2. mytree = html.fromstring(page.content)
```

整个 HTML 文件现在存储在一个结构 `mytree` 中，该结构使用 XPath 进行处理，XPath 提供了一种在 HTML/XML 文档中定位信息的方法。

我们可以在指定的网页上右键单击并选择“检查”，从而获得图4.4右侧所示的HTML代码。

![](img/4a2f043e93bf301e888d5f204f4a53ad_117_0.png)

对HTML代码的快速分析表明，数据存储在指定页面的两个元素中：`buyer-name`和`item-price`。

```html
<div title="buyer-name">Carson Busses</div>
<span class="item-price">$29.95</span>
```

现在，我们能够创建正确的**XPath**查询，并使用下面给出的**lxml xpath**函数。

```python
# 创建买家列表
buyers = tree.xpath('//div[@title="buyer-name"]/text()')
# 创建价格列表
prices = tree.xpath('//span[@class="item-price"]/text()')
print ('Buyers: ', buyers)
print ('Prices: ', prices)
```

**输出：**
Buyers:  ['Carson Busses', 'Earl E. Byrd', 'Patty Cakes', 'Derri Anne Connecticut', 'Moe Dess', 'Leda Doggslife', 'Dan Druff', 'Al Fresco', 'Ido Hoe', 'Howie Kisses', 'Len Lease', 'Phil Meup', 'Ira Pent', 'Ben D. Rules', 'Ave Sectomy', 'Gary Shattire', 'Bobbi Soks', 'Sheila Takya', 'Rose Tattoo', 'Moe Tell']

Prices:  ['$29.95', '$8.37', '$15.26', '$19.25', '$19.25', '$13.99', '$31.57', '$8.49', '$14.47', '$15.86', '$11.11', '$15.98', '$16.27', '$7.50', '$50.85', '$14.26', '$5.68', '$15.00', '$114.07', '$10.09']

我们已经成功地使用lxml和requests从网页中抓取了所有需要的数据。这些数据作为两个列表存储在内存中。现在，我们可以使用Python对其进行分析，也可以将其保存以备将来使用。

假设我们有一个XML文件存在于[https://www.w3schools.com/xml/books.xml](https://www.w3schools.com/xml/books.xml)，如图4.5所示。

```xml
<bookstore>
  <book category="cooking">
    <title lang="en">Everyday Italian</title>
    <author>Giada De Laurentiis</author>
    <year>2005</year>
    <price>30.00</price>
  </book>
  <book category="children">
    <title lang="en">Harry Potter</title>
    <author>J K. Rowling</author>
    <year>2005</year>
    <price>29.99</price>
  </book>
  <book category="web">
    <title lang="en">XQuery Kick Start</title>
    <author>James McGovern</author>
    <author>Per Bothner</author>
    <author>Kurt Cagle</author>
    <author>James Linn</author>
    <author>Vaidyanathan Nagarajan</author>
    <year>2003</year>
    <price>49.99</price>
  </book>
  <book category="web" cover="paperback">
    <title lang="en">Learning XML</title>
    <author>Erik T. Ray</author>
    <year>2003</year>
    <price>39.95</price>
  </book>
</bookstore>
```

**图4.5：** 一个XML文件。

要从这个XML文件中读取数据，我们输入以下代码：

```python
from lxml import objectify
my_xml = objectify.parse('books.xml')
my_xml
```

输出：
`<lxml.etree._ElementTree at 0x1de253ed488>`

要找到根元素，在本例中是bookstore，我们输入：

```python
root = my_xml.getroot()
root
```

输出：
`<Element bookstore at 0x1de2678b588>`

接下来，我们访问作者的姓名。

```python
root.book.author
```

输出：
`'Giada De Laurentiis'`

要检索书籍的出版年份，我们输入：

```python
root.book.year
```

输出：
`2005`

我们可以找到XML页面根元素的子元素。

```python
root.getchildren()
```

输出：
`[<Element book at 0x1de26789808>, <Element book at 0x1de26789a48>, <Element book at 0x1de26789a88>, <Element book at 0x1de26789ac8>]`

要查找子元素的XML标签，我们输入：

```python
[child.tag for child in root.book.getchildren()]
```

输出：
`['title', 'author', 'year', 'price']`

最后，要访问存储在根元素子元素中的文本，我们输入：

```python
[child.text for child in root.book.getchildren()]
```

输出：
`['Everyday Italian', 'Giada De Laurentiis', '2005', '30.00']`

> **动手实践时间**

现在是时候通过第4.7节给出的练习题来检验你对本章主题的理解了。这些问题的答案在书的末尾给出。

## 4.7. 练习题

**问题1：** 假设我们获得了学生排名为“第一”、“第二”、“第三”等的数据。这是什么类型的数据？

- A. 名义数据
- B. 顺序数据
- C. 基数数据
- D. 比率数据

**问题2：** 假设我们收集了一些关于头发颜色的数据，如“黑色”、“棕色”、“灰色”等。这是什么类型的数据？

- A. 名义数据
- B. 顺序数据
- C. 基数数据
- D. 比率数据

**问题3：** “身高”和“体重”是______数据的例子？

- A. 名义数据
- B. 顺序数据
- C. 基数数据
- D. 比率数据

**问题4：** 假设我们有一个名为“days_of_week.txt”的文件，其中存储了七条记录（行）。我们输入以下代码。

```python
n = 4
myfile = open("days_of_week.txt")
for k, observation in enumerate(myfile):
    if k % n==0:
        print('Sampling rows: ' + str(k) + ', Retrieved data ' + observation)
```

将显示多少条记录（行）？

- A. 1
- B. 2
- C. 3
- D. 4

**问题5：** 哪个函数用于从网页中检索数据？

- A. read_csv()
- B. tree.xpath()
- C. requests.get()
- D. 以上所有

# 5. 数据准备（预处理）

## 5.1. 简介

数据准备是从一个或多个来源构建干净数据集的过程，以便将数据输入到数据科学流程的后续阶段。常见的数据准备任务包括处理缺失值、异常值检测、特征/变量缩放和特征编码。数据准备通常是一个耗时的过程。

Python为我们提供了一个专门的库Pandas，用于数据准备和分析。因此，对于数据科学的初学者来说，理解这个库的功能至关重要。在本章中，我们将主要使用Pandas以及Numpy和Matplotlib。

## 5.2. 用于数据准备的Pandas

Pandas是一个专门的库，它使繁琐的数据准备和分析任务变得简单。Pandas使用两种称为Series和DataFrame的数据结构。这些数据结构旨在处理带标签或关系型数据，适用于管理以表格格式存储的数据，例如数据库、Excel电子表格和CSV文件。

由于我们将使用Numpy和Pandas，我们同时导入两者。导入这些库的通用做法如下：

```python
import pandas as pd
import numpy as np
```

因此，每当我们看到pd和np时，我们就是在引用与这两个库相关的对象或方法。

## 5.3. Pandas数据结构

所有数据预处理和分析操作都集中在两种数据结构上：

- Series
- DataFrame

Series数据结构旨在存储一维数据序列，而DataFrame数据结构旨在处理具有多个维度的数据。

### 5.3.1. Series

Series数据结构类似于Numpy数组，用于处理一维数据。它提供了简单Numpy数组所不具备的功能。要创建一个Series对象，我们使用Series()构造函数。

```python
myseries = pd.Series([1, -3, 5, -20])
# 注意Series中的大写S
myseries
```

输出：
```
0    1
1   -3
2    5
3   -20
dtype: int64
```

dtype: int64表示Series中值的数据类型是64位整数。

Series对象的结构很简单。它由两个相互关联的数组组成：索引和值。第一个数组（列）存储数据的索引，而第二个数组（列）存储实际的值。

如果我们不指定任何索引，Pandas会分配从0开始的数字索引。有时，使用描述性和有意义的标签来创建Series对象更可取。在这种情况下，我们可以在构造函数调用期间分配索引，如下所示：

```python
myseries2 = pd.Series([1, -3, 5, 20], index=['a', 'b', 'c', 'd'])
myseries2
```

输出：
```
a    1
b   -3
c    5
d    20
dtype: int64
```

Series数据结构的两个属性`index`和`values`可用于分别查看值和索引。

### 5.3.2. DataFrame

DataFrame 是一种表格型数据结构，与 Excel 电子表格非常相似。它可以看作是 Series 向多维度的扩展。DataFrame 由一系列有序的列组成，每列可以包含数值、字符串或布尔值等不同类型的数据。

可以通过向 `DataFrame()` 构造函数传递一个字典对象来创建 DataFrame。该字典对象包含每个列的键，以及对应列的值数组。

```
mydata = {'Employee Name' : ['Ashley','Tom','Jack','John', 'Alicia'],
'Specialization' : ['Python','Data Science','Data preparation','Data Analysis','Machine Learning'],
'Experience (years)' : [3,5,8,2,4]}
myframe = pd.DataFrame(mydata)  # 注意 DataFrame() 构造函数中大写的 D 和 F。
myframe
```

输出：

| | Employee Name | Specialization | Experience (years) |
|---|---|---|---|
| 0 | Ashley | Python | 3 |
| 1 | Tom | Data Science | 5 |
| 2 | Jack | Data preparation | 8 |
| 3 | John | Data Analysis | 2 |
| 4 | Alicia | Machine Learning | 4 |

我们可以使用 `columns` 选项，以任意顺序从 DataFrame 中选择几列。列的顺序将始终按照我们指定的顺序创建，无论它们在字典对象中是如何存储的。例如，

```
myframe2 = pd.DataFrame(mydata, columns = ['Experience (years)', 'Employee Name'])
myframe2
```

输出：

| | Experience (years) | Employee Name |
|---|---|---|
| 0 | 3 | Ashley |
| 1 | 5 | Tom |
| 2 | 8 | Jack |
| 3 | 2 | John |
| 4 | 4 | Alicia |

如果我们使用 `index` 选项，可以为 DataFrame 指定我们选择的索引。

```
myframe3 = pd.DataFrame(mydata, index=['zero','one','two',
    'three','four'])
myframe3
```

输出：

| | Employee Name | Specialization | Experience (years) |
|---|---|---|---|
| **zero** | Ashley | Python | 3 |
| **one** | Tom | Data Science | 5 |
| **two** | Jack | Data preparation | 8 |
| **three** | John | Data Analysis | 2 |
| **four** | Alicia | Machine Learning | 4 |

创建 DataFrame 的另一种方式是按以下顺序向 `DataFrame()` 构造函数传递输入参数：

- 一个数据矩阵，
- 一个索引标签的数组（`index` 选项），
- 一个包含列名的数组（`columns` 选项）。

我们可以使用 `np.arange()` 创建一个数组。要将此数组转换为矩阵，我们使用 `reshape()` 函数。例如，我们输入以下命令。

```
np.arange(15).reshape((3,5))
```

输出：

```
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])
```

这是一个二维数组或一个三行五列（3x5）的矩阵。要从这个矩阵创建 DataFrame `myframe4`，我们输入：

```
myframe4 = pd.DataFrame(np.arange(15).reshape((3,5)),
    index=['row0','row1','row2'], columns=['col0','col1',
    'col2','col3', 'col4'])
myframe4
```

输出：

| | col0 | col1 | col2 | col3 | col4 |
|---|---|---|---|---|---|
| **row0** | 0 | 1 | 2 | 3 | 4 |
| **row1** | 5 | 6 | 7 | 8 | 9 |
| **row2** | 10 | 11 | 12 | 13 | 14 |

## 5.4. 整合数据

一旦我们的数据在 DataFrame 中，就可以进行操作和准备，以便轻松地进行分析和可视化。我们说明几种可以使用 Pandas 库执行的操作来进行数据准备。Series 或 DataFrame 对象中包含的数据可以通过以下方式整合：

- **连接**：`pandas.concat()` 函数沿一个轴连接对象。
- **合并**：`pandas.merge()` 函数通过执行连接操作，基于一个或多个键连接 DataFrame 中的行。
- **组合**：`pandas.DataFrame.combine_first()` 函数允许我们连接重叠的数据以填充数据结构中的缺失值。

### 5.4.1. 连接数据

连接是将两个或多个独立的数据结构链接在一起并放置在彼此旁边以形成单个实体的过程。类似于 Numpy 的 `concatenate()` 函数，Pandas 提供了 `concat()` 函数来执行连接。输入以下命令生成两个各包含五个随机生成数字的 Series。

```
myseries1 = pd.Series(np.random.rand(5), index=[0,1,2,3,4])
myseries1
```

输出：

```
0    0.865165
1    0.305467
2    0.692341
3    0.859180
4    0.004683
dtype: float64
```

```
myseries2 = pd.Series(np.random.rand(5), index=[5,6,7,8,9])
myseries2
```

输出：

```
5    0.670931
6    0.762998
7    0.200184
8    0.266258
9    0.296408
dtype: float64
```

要连接 `myseries1` 和 `myseries2`，输入以下命令：

```
myseries1.values
```

输出：

```
array([ 1, -3,  5, 20], dtype=int64)
```

```
myseries1.index
```

输出：

```
Index(['a', 'b', 'c', 'd'], dtype='object')
```

Series 的元素可以通过与访问数组元素相同的方式访问。输入以下内容以理解此过程。

```
myseries2[2]
```

输出：

```
C    5
```

```
myseries2[0:2]
```

输出：

```
a    1
b   -3
dtype: int64
```

```
myseries2['b']
```

输出：

```
b   -3
```

```
myseries2[['b','c']]
```

输出：

```
b   -3
c    5
dtype: int64
```

请注意上述索引中使用的双括号，它在数组内使用标签列表。我们可以通过索引或标签选择值，并为其分配不同的值，例如：

```
myseries2['c'] = 10
myseries2
```

输出：

```
a    1
b   -3
c   10
d   20
dtype: int64
```

我们可以从现有数组创建 Series 对象，如下所示：

```
myarray = np.array([1,2,3,4])
myseries3 = pd.Series(myarray)
myseries3
```

输出：

```
0    1
1    2
2    3
3    4
dtype: int32
```

对简单 Numpy 数组执行的大多数操作对 Series 数据结构也有效。Series 数据结构提供了额外的函数以方便数据处理。我们可以使用条件运算符来过滤或选择值。例如，要获取大于 2 的值，我们可以使用：

```
myseries3[myseries3 >2]
```

输出：

```
2    3
3    4
dtype: int32
```

可以对存储在 Series 中的数据执行数学运算。例如，要获取 `myseries3` 中存储值的对数，我们输入以下使用 Numpy 库中定义的 `log` 函数的命令。

```
np.log(myseries3)
```

输出：

```
a    0.000000
b         NaN
c    2.302585
d    2.995732
dtype: float64
```

请注意，负数的对数是未定义的；它返回为 NaN，代表“非数字”。因此，Python 会抛出以下警告：

```
C:\Anaconda3_Python\lib\site-packages\pandas\core\series.py:679: RuntimeWarning: invalid value encountered in log
result = getattr(ufunc, method)(*inputs, **kwargs)
```

NaN 值用于表示空字段或不可定义的量。我们可以通过输入 `np.NaN` 来定义 NaN 值。Pandas 的 `isnull()` 和 `notnull()` 函数对于识别没有值或 NaN 的索引很有用。

我们创建一个 Series `mycolors` 来执行一些可以应用于 Series 的常见操作。

```
mycolors = pd.Series([1,2,3,4,5,4,3,2,1], index=['white', 'black','blue','green','green','yellow','black','red'])
mycolors
```

输出：

```
white    1
black    2
blue     3
green    4
green    5
yellow   4
black    3
red      2
dtype: int64
```

Series `mycolors` 包含一些重复值。我们可以通过输入以下内容从 Series 中获取唯一值：

```
mycolors.unique()
```

输出：

```
array([1, 2, 3, 4, 5], dtype=int64)
```

另一个有用的函数 `value_counts()` 返回 Series 中每个值出现的次数。

```
mycolors.value_counts()
```

输出：

```
4    2
3    2
2    2
5    1
1    1
dtype: int64
```

此输出表明值 2、3 和 4 各出现两次，而值 1 和 5 仅出现一次。

要在 Series 数据结构中查找特定值，我们使用 `isin()` 函数来评估成员资格。它返回布尔值 True 或 False，可用于过滤 Series 中存在的数据。例如，我们通过输入以下内容在 Series `mycolors` 中搜索值 5 和 7。

```
mycolors.isin([5,7])
```

输出：

```
white    False
black    False
blue     False
green    False
green    True
yellow   False
black    False
red      False
dtype: bool
```

我们可以使用 `mycolors.isin([5,7])` 返回的布尔值作为 Series `mycolors` 的索引来获取过滤后的 Series。

```
mycolors[mycolors.isin([5,7])]
```

输出：

```
green    5
dtype: int64
```

可以从已定义的字典创建 Series。

```
mydict = {'White': 1000, 'Black': 500, 'Red': 200,
   'Green': 1000}
myseries = pd.Series(mydict)
myseries
```

输出：

```
White    1000
Black     500
Red       200
Green    1000
dtype: int64
```

pd.concat([myseries1, myseries2])

输出：
0    0.865165
1    0.305467
2    0.692341
3    0.859180
4    0.004683
5    0.670931
6    0.762998
7    0.200184
8    0.266258
9    0.296408
dtype: float64

`concat()` 函数默认在 `axis = 0`（行）上操作，返回一个 Series。如果我们设置 `axis = 1`（列），那么结果将是一个 DataFrame。

pd.concat([myseries1, myseries2], axis=1)

输出：
          0         1
0  0.865165       NaN
1  0.305467       NaN
2  0.692341       NaN
3  0.859180       NaN
4  0.004683       NaN
5       NaN  0.670931
6       NaN  0.762998
7       NaN  0.200184
8       NaN  0.266258
9       NaN  0.296408

如果我们使用 **keys** 选项，沿着 `axis = 1`，提供的键将成为 DataFrame 的列名。

pd.concat([myseries1, myseries2], axis=1, keys=['series1', 'series2'])

输出：

| | series1 | series2 |
|---|---|---|
| 0 | 0.865165 | NaN |
| 1 | 0.305467 | NaN |
| 2 | 0.692341 | NaN |
| 3 | 0.859180 | NaN |
| 4 | 0.004683 | NaN |
| 5 | NaN | 0.670931 |
| 6 | NaN | 0.762998 |
| 7 | NaN | 0.200184 |
| 8 | NaN | 0.266258 |
| 9 | NaN | 0.296408 |

`concat()` 函数同样适用于 DataFrame。让我们创建两个数据框如下。

1. myframe1 = pd.DataFrame({'Student Name': ['A','B','C'], 'Sex':['M','F','M'], 'Age': [10, 16, 17], 'School': ['Primary','High', 'High']})
2. myframe1

输出：

| | Student Name | Sex | Age | School |
|---|---|---|---|---|
| 0 | A | M | 10 | Primary |
| 1 | B | F | 16 | High |
| 2 | C | M | 17 | High |

1. myframe2 = pd.DataFrame({'Student Name': ['D','E','A'], 'Class':[9,10,5], 'School': ['High', 'High', 'Primary']})
2. myframe2

输出：

| | Student Name | Class | School |
|---|---|---|---|
| 0 | D | 9 | High |
| 1 | E | 10 | High |
| 2 | A | 5 | Primary |

我们如下连接这两个数据框。

pd.concat([myframe1, myframe2])

输出：

| | Student Name | Sex | Age | School | Class |
|---|---|---|---|---|---|
| 0 | A | M | 10.0 | Primary | NaN |
| 1 | B | F | 16.0 | High | NaN |
| 2 | C | M | 17.0 | High | NaN |
| 0 | D | NaN | NaN | High | 9.0 |
| 1 | E | NaN | NaN | High | 10.0 |
| 2 | A | NaN | NaN | Primary | 5.0 |

请注意，NaN 值被放置在那些在各个数据框中不存在信息的列中。

### 5.4.2. 合并数据

合并过程包括通过使用一个或多个键连接行来组合数据。这些键是要合并的数据框中的公共列。基于这些键，可以以表格形式获得新数据。`merge()` 函数执行此类操作。我们可以通过输入以下命令来合并 myframe1 和 myframe2。

pd.merge(myframe1, myframe2)

输出：

| | Student Name | Sex | Age | School | Class |
|---|---|---|---|---|---|
| 0 | A | M | 10 | Primary | 5 |

请注意 `concat()` 和 `merge()` 输出之间的差异。合并操作仅合并那些键条目（Student Name 和 Class）相同的列。然而，`concat()` 操作返回所有行，即使包含 NaN 值。

考虑我们有多个键列，并且只想基于其中一列进行合并的情况。在这种情况下，我们可以使用 "on" 选项来指定用于合并数据的键。

pd.merge(myframe1, myframe2, on='School')

输出：

| Student Name_x | Sex | Age | School | Student Name_y | Class |
|---|---|---|---|---|---|
| 0 | A | M | 10 | Primary | A | 5 |
| 1 | B | F | 16 | High | D | 9 |
| 2 | B | F | 16 | High | E | 10 |
| 3 | C | M | 17 | High | D | 9 |
| 4 | C | M | 17 | High | E | 10 |

在这种情况下，合并操作会重命名那些在两个数据框中都存在但未用于合并的键属性。这些是 Student Name_x 和 Student Name_y。如果我们基于 Student Name 进行合并，会得到一个完全不同的结果。

pd.merge(myframe1, myframe2, on='Student Name')

输出：

| Student Name | Sex | Age | School_x | Class | School_y |
|---|---|---|---|---|---|
| 0 | A | M | 10 | Primary | 5 | Primary |

因此，考虑用于合并不同数据框的列非常重要。

我们可以使用 "join" 基于索引进行合并。为此，两个数据框都不应具有相同的列名。因此，我们重命名其中一个数据框的列，并使用以下命令将两者合并在一起。

1. myframe2.columns = ['Student Name2', 'Class', 'School2']
2. myframe1.join(myframe2)

输出：

| Student Name | Sex | Age | School | Student Name2 | Class | School2 |
|---|---|---|---|---|---|---|
| 0 | A | M | 10 | Primary | D | 9 | High |
| 1 | B | F | 16 | High | E | 10 | High |
| 2 | C | M | 17 | High | A | 5 | Primary |

### 5.4.3. 组合数据

考虑我们有两个具有重叠索引的数据集的情况。我们希望在组合这些数据集时，如果出现重叠索引，则保留其中一个数据集的值。如果索引不重叠，则保留其值。这既不能通过合并也不能通过连接来实现。Pandas 库提供的 `combine_first()` 函数能够执行此类操作。让我们创建两个 Series 数据结构。

1. myseries1 = pd.Series([50, 40, 30, 20, 10], index=[1,2,3,4,5])
2. myseries1

输出：
1    50
2    40
3    30
4    20
5    10
dtype: int64

1. myseries2 = pd.Series([100, 200, 300, 400], index=[3,4,5,6])
2. myseries2

输出：
3    100
4    200
5    300
6    400
dtype: int64

要保留 myseries1 的值，我们如下组合两个 series：

myseries1.combine_first(myseries2)

输出：
1    50.0
2    40.0
3    30.0
4    20.0
5    10.0
6    400.0
dtype: float64

要保留 myseries2 的值，我们如下组合两个 series：

myseries2.combine_first(myseries1)

输出：
1    50.0
2    40.0
3   100.0
4   200.0
5   300.0
6   400.0
dtype: float64

## 5.5. 数据转换

数据转换过程涉及分别移除或替换重复或无效值。其目标还包括处理异常值和缺失值。我们将在以下各节中讨论各种数据转换技术。

### 5.5.1. 移除不需要的数据和重复项

要移除不需要的列，我们使用 `del` 命令；要移除不需要的行，我们使用 `drop()` 函数。让我们在 DataFrame 上应用这些命令。

1. myframe5 = pd.DataFrame({'Student Name': ['A','B','C'], 'Sex':['M','F','M'], 'Age': [10, 16, 17], 'School': ['Primary','High', 'High']})
2. del myframe5['School']
3. myframe5

输出：

| | Student Name | Sex | Age |
|---|---|---|---|
| 0 | A | M | 10 |
| 1 | B | F | 16 |
| 2 | C | M | 17 |

要移除索引为 1 的行，我们使用：

myframe5.drop(1)

输出：

| | Student Name | Sex | Age |
|---|---|---|---|
| 0 | A | M | 10 |
| 2 | C | M | 17 |

数据集中的重复行不传达额外信息。这些行消耗额外内存并且是冗余的。此外，处理这些额外记录会增加计算成本。因此，最好从数据中移除重复行。让我们创建一个包含重复行的 DataFrame。

1. item_frame = pd.DataFrame({'Items':['Ball','Bat','Hockey','Football', 'Ball'], 'Color':['White','Gray','White', 'Red','White'], 'Price':[100,500,700,200,100]})
2. item_frame

输出：

| | Items | Color | Price |
|---|---|---|---|
| 0 | Ball | White | 100 |
| 1 | Bat | Gray | 500 |
| 2 | Hockey | White | 700 |
| 3 | Football | Red | 200 |
| 4 | Ball | White | 100 |

我们注意到索引为 0 和 4 的行是重复的。要检测重复行，我们使用 `duplicated()` 函数。

item_frame.duplicated()

输出：
0    False
1    False
2    False
3    False
4     True
dtype: bool

要仅显示重复条目，我们可以将 `item_frame.duplicated()` 用作 DataFrame item_frame 的索引。

item_frame[item_frame.duplicated()]

输出：

| | Items | Color | Price |
|---|---|---|---|
| 4 | Ball | White | 100 |

要移除重复条目，我们使用以下命令：

item_frame.drop_duplicates()

输出：

| | Items | Color | Price |
|---|---|---|---|
| 0 | Ball | White | 100 |
| 1 | Bat | Gray | 500 |
| 2 | Hockey | White | 700 |
| 3 | Football | Red | 200 |

### 5.5.2. 处理异常值

异常值是超出特征预期范围的值。异常值的常见原因包括：

- 数据录入时的人为错误；

### 5.5.2. 处理异常值

异常值是与其他观测值显著不同的数据点。它们可能源于：
- 测量（仪器）误差；
- 数据提取或处理过程中的实验误差；以及
- 为测试异常值检测方法准确性而故意引入的误差。

在数据准备和分析过程中，我们必须检测数据结构中是否存在意外值。例如，让我们创建一个DataFrame `myframe1`。

```python
student_frame = pd.DataFrame({'Student Name': ['A','B','C', 'D','E','F','G'], 'Sex':['M','F','M','F','F','M','M'], 'Age': [10, 14, 60, 15, 16, 15, 11], 'School': ['Primary','High', 'High', 'High', 'High','High', 'Primary']})
student_frame
```

输出：

| | Student Name | Sex | Age | School |
|---|---|---|---|---|
| 0 | A | M | 10 | Primary |
| 1 | B | F | 14 | High |
| 2 | C | M | 60 | High |
| 3 | D | F | 15 | High |
| 4 | E | F | 16 | High |
| 5 | F | M | 15 | High |
| 6 | G | M | 11 | Primary |

我们发现学生C的年龄是一个意外值，即60岁。这是故意输入错误的，被视为异常值。我们使用 **describe()** 函数来描述 `student_frame` 的重要统计信息。

```python
student_frame.describe()
```

输出：

| | Age |
|---|---|
| count | 7.000000 |
| mean | 20.142857 |
| std | 17.714670 |
| min | 10.000000 |
| 25% | 12.500000 |
| 50% | 15.000000 |
| 75% | 15.500000 |
| max | 60.000000 |

请注意，这里计算并显示了数值列的统计信息。在我们的例子中，**Age** 是 `student_frame` 中唯一的数值列。

统计量 `count` 给出列中的元素数量，`mean` 给出平均值，`std` 提供标准差（即数据点与数据平均值的平均偏差），`min` 是最小值，`max` 是最大值，`25%`、`50%` 和 `75%` 分别给出值的第25百分位数（第一四分位数 – Q1）、第50百分位数（中位数 – Q2）和第75百分位数（第三四分位数 – Q3）。

异常值的存在会改变统计量。我们期望学生的平均年龄在15岁左右。然而，由于异常值（即60岁）的存在，学生的平均年龄为20.142857。

检测异常值有不同的方法。例如，如果均值和中位数之间的差异过大，可能表明存在异常值。检测数值异常值的一个更好方法是使用四分位距（IQR）。在IQR中，我们将数据按升序排序后分为四个部分。

任何落在第三四分位数和第一四分位数之差的某个小倍数之外的数据点都被视为异常值。这个差值就是IQR。例如，

IQR = Q3 – Q1 = 15.5 – 12.5 = 3

使用典型的四分位距乘数k=1.5，我们可以找到下限和上限，超出这些限值的数据点可被视为异常值。

IQR x 1.5 = 4.5

我们从Q1中减去这个值4.5以找到下限，并将4.5加到Q3上以找到上限。因此，

下限 = Q1–4.5 = 8

上限 = Q3+4.5 = 20

现在，任何小于8或大于20的值都可以被视为异常值。一种显示这些四分位数的流行图表是箱线图，如图5.1所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_147_0.png)

**图 5.1：** 箱线图。箱子的长度代表IQR。

要计算下限和上限，我们可以输入以下脚本：

```python
Q1 = student_frame.quantile(0.25)    # 25% (quartile 1)
Q3 = student_frame.quantile(0.75)    # 75% (quartile 3)

IQR = Q3 - Q1                        #InterQuartile Range (IQR)
IQR_mult = IQR*1.5

lower= Q1 - IQR_mult
upper= Q3 + IQR_mult

print("The lower limit is = ", lower)
print("The upper limit is = ", upper)
```

输出：
The lower limit is =  Age   8.0
dtype: float64
The upper limit is =  Age   20.0
dtype: float64

现在，我们能够过滤我们的DataFrame `student_frame` 以移除异常值。我们使用 `student_frame['Age']` 访问 **Age** 列，并将其与 `int(lower)` 进行比较。结果用作 `student_frame` 的索引。最后，通过进行如下赋值来更新 `student_frame`：

```python
student_frame = student_frame[student_frame['Age'] > int(lower)]
student_frame = student_frame[student_frame['Age'] < int(upper)]
student_frame
```

输出：

| | Student Name | Sex | Age | School |
|---|---|---|---|---|
| 0 | A | M | 10 | Primary |
| 1 | B | F | 14 | High |
| 3 | D | F | 15 | High |
| 4 | E | F | 16 | High |
| 5 | F | M | 15 | High |
| 6 | G | M | 11 | Primary |

### 5.5.3. 处理缺失或无效数据

我们收到的数据通常在某些列中缺少信息。例如，一些客户数据可能缺少年龄信息。如果数据有大量缺失条目，数据分析的结果可能不可预测甚至错误。数据集中的缺失值可以
- 忽略，
- 填充，或
- 移除或丢弃。

忽略缺失值通常不是一个好方法，因为它会导致错误的结果。让我们创建一个包含缺失值的Series对象。

```python
myseries4 = pd.Series([10, 20, 30, None, 40, 50, np.NaN], index=[0,1,2,3,4,5,6])
print (myseries4.isnull())
myseries4
```

输出：
0    False
1    False
2    False
3     True
4    False
5    False
6     True
dtype: bool

0    10.0
1    20.0
2    30.0
3     NaN
4    40.0
5    50.0
6     NaN
dtype: float64

要获取值缺失的索引，我们可以输入：

```python
myseries4[myseries4.isnull()]
```

输出：
3    NaN
6    NaN
dtype: float64

我们可以使用 **dropna()** 函数丢弃缺失值。

```python
myseries4_dropped = myseries4.dropna()
myseries4_dropped
```

输出：
0    10.0
1    20.0
2    30.0
4    40.0
5    50.0
dtype: float64

填充缺失值的过程称为 **“数据插补”**。一种广泛使用的技术是均值插补，即我们用该特定列中缺失值的平均值来插补缺失值。

```python
myseries4_filled = myseries4.fillna(myseries4.mean())
myseries4_filled
```

输出：
0    10.0
1    20.0
2    30.0
3    30.0
4    40.0
5    50.0
6    30.0
dtype: float64

这里，索引3和6处的值是用其余有效值的均值或平均值填充的。均值计算如下

均值 = (10+20+30+40+50)/5 = 30.

除了均值，我们还可以使用中位数来插补缺失数据，方法是将 `myseries4.mean()` 替换为 `myseries4.median()`。

### 5.5.4. 数据映射

Pandas库提供了有用的数据映射函数来执行众多操作。映射是创建两个值之间匹配列表的过程。要定义映射，我们可以使用字典对象。

```python
mymap = {
    'label1' : 'value1',
    'label2' : 'value2',
    ...
}
```

以下函数接受字典对象作为参数来执行映射：
- **replace()** 函数替换值；
- **map()** 函数创建新列；
- **rename()** 函数替换索引值。

replace函数将匹配项替换为所需的新值。为了说明这个概念，让我们创建一个DataFrame。

```python
data = {'color' : ['blue','green','yellow','red','white'],
        'object' : ['ball','pen','pencil','paper','mug'],
        'price' : [1.2,1.0,0.6,0.9,1.7]}
myframe = pd.DataFrame(data)
myframe
```

输出：

| | color | object | price |
|---|---|---|---|
| 0 | blue | ball | 1.2 |
| 1 | green | pen | 1.0 |
| 2 | yellow | pencil | 0.6 |
| 3 | red | paper | 0.9 |
| 4 | white | mug | 1.7 |

我们创建一个字典来执行映射。

```python
mymap = {'blue':'dark blue', 'green': 'light green'}
```

接下来，将此字典作为输入参数提供给 `replace()` 函数。

```python
myframe.replace(mymap)
```

输出：

| | color | object | price |
|---|---|---|---|
| 0 | dark blue | ball | 1.2 |
| 1 | light green | pen | 1.0 |
| 2 | yellow | pencil | 0.6 |
| 3 | red | paper | 0.9 |
| 4 | white | mug | 1.7 |

请注意，原始颜色blue和green已被替换为字典 `mymap` 中映射的dark blue和light green。**replace()** 函数也可用于替换数据结构中包含的NaN值。

```python
1. myseries = pd.Series([1,2,np.nan,4,5,np.nan])
2. myseries.replace(np.nan,0)
输出：
0    1.0
1    2.0
2    0.0
3    4.0
4    5.0
5    0.0
dtype: float64
```

要向现有DataFrame添加新列，我们再次创建一个字典对象作为映射。

```
1. mymap2 = {'ball':'round', 'pencil':'long', 'pen': 'long', 'mug': 'cylindrical', 'paper':'rectangular'}
2. myframe['shape']=myframe['object'].map(mymap2)
3. myframe
输出：
   color object  price        shape
0   blue   ball    1.2        round
1  green    pen    1.0         long
2  yellow  pencil    0.6         long
3    red   paper    0.9  rectangular
4  white    mug    1.7  cylindrical
```

我们使用**map()**函数，该函数以字典作为输入参数，并将DataFrame的特定列进行映射以创建新列。在我们的例子中，名为**object**的列被用于映射。

最后，我们可以使用rename()函数重命名DataFrame的索引。我们使用字典创建新的索引。

```
reindex = { 0: 'first', 1: 'second', 2: 'third', 3: 'fourth',
    4: 'fifth'}

myframe=myframe.rename(reindex)

输出：
```

| | color | object | price | shape |
|---|---|---|---|---|
| **first** | blue | ball | 1.2 | round |
| **second** | green | pen | 1.0 | long |
| **third** | yellow | pencil | 0.6 | long |
| **fourth** | red | paper | 0.9 | rectangular |
| **fifth** | white | mug | 1.7 | cylindrical |

请注意，我们重命名了索引，并将右侧的结果赋值给myframe以更新它。如果不执行此赋值操作，myframe将不会被更新。

### 5.5.5. 离散化与分箱

有时，当我们拥有大量数据时，我们希望将其转换为离散类别以方便分析。例如，我们可以将数据的值范围划分为相对较小的区间或类别，以发现每个区间内的统计信息。假设我们从一项实验研究中收集数据并将其存储在列表中。

```
1. readings = [34, 39, 82, 75, 16, 17, 15, 74, 37, 68, 22, 92,
    99, 54, 39, 96, 17, 36, 91, 86]
```

我们发现数据值的范围是0到100。因此，我们可以均匀地划分这个区间，假设分成四个相等的部分（箱）：

- 第一个箱包含0到25之间的值，
- 第二个箱包含26到50之间的值，
- 第三个箱包含51到75之间的值，
- 最后一个箱包含76到100之间的值。

```
1. bins = [0, 25, 50, 75, 100]
```

我们将这些读数和箱传递给**cut()**函数。

```
1. mycategory = pd.cut(readings, bins)
2. mycategory
输出：
[(25, 50], (25, 50], (75, 100], (50, 75], (0, 25], ..., (75,
100], (0, 25], (25, 50], (75, 100], (75, 100]]

长度：20

类别（4，区间[int64]）：[(0, 25] < (25, 50] < (50,
75] < (75, 100]]
```

运行cut()函数后，我们得到四个类别或区间，即[(0, 25] < (25, 50] < (50, 75] < (75, 100]]。请注意，每个类别的下限用圆括号表示，上限用方括号表示。这与用于表示区间的数学符号一致。对于方括号，数字属于该范围；如果是圆括号，则数字不属于该区间。在(0,25]中，0被排除，而25被包含。要计算每个箱中的元素数量，我们可以编写：

```
pd.value_counts(mycategory)

输出：
(75, 100]    6
(25, 50]     5
(0, 25]      5
(50, 75]     4
dtype: int64
```

我们可以为箱赋予有意义的名称，而不是数字。

```
1. bin_names = ['Poor','Below Average','Average','Good']
2. pd.cut(readings, bins, labels=bin_names)
输出：
[Below Average, Below Average, Good, Average, Poor, ..., Good,
    Poor, Below Average, Good, Good]

长度：20
类别（4，object）：[Poor < Below Average < Average < Good]
```

Pandas库提供了**qcut()**函数，用于将数据划分为分位数。qcut()确保每个箱的出现次数相等，但每个箱的范围可能不同。

```
pd.qcut(readings, 4)

输出：
[(31.0, 46.5], (31.0, 46.5], (46.5, 83.0], (46.5, 83.0],
    (14.999, 31.0], ..., (83.0, 99.0], (14.999, 31.0], (31.0,
    46.5], (83.0, 99.0], (83.0, 99.0]]

长度：20
类别（4，区间[float64]）：[(14.999, 31.0] < (31.0,
    46.5] < (46.5, 83.0] < (83.0, 99.0]]
```

要检查每个箱中的元素数量，我们输入：

```
pd.value_counts(pd.qcut(readings,4))

输出：
(83.0, 99.0]        5
(46.5, 83.0]        5
(31.0, 46.5]        5
(14.999, 31.0]      5
dtype: int64
```

### 5.5.6. 数据聚合

聚合是将数据分组到列表或任何其他数据结构中的过程。聚合使用统计函数（如均值、中位数、计数或求和）将多行数据组合在一起。数据聚合产生的组合数据更易于分析。它保护个人隐私，并且可以与其他数据源进行匹配。让我们创建一个DataFrame来理解分组或聚合的概念。

```
1. data = {'color' : ['blue','white','red','red','white'],
2. 'object' : ['ball','pen','pencil','paper','mug'],
3. 'price' : [1.2,1.0,0.6,0.9,1.7]}

4. myframe = pd.DataFrame(data)
5. myframe
输出：
   color object  price
0   blue   ball    1.2
1  white    pen    1.0
2    red  pencil    0.6
3    red   paper    0.9
4  white    mug    1.7
```

请注意，**color**列中白色和红色各有两条记录。如果我们想根据color列对数据进行分组，例如，我们可以输入：

```
1. mygroup = myframe['price'].groupby(myframe['color'])
2. mygroup.groups
输出：
{'blue': Int64Index([0], dtype='int64'),
 'red': Int64Index([2, 3], dtype='int64'),
 'white': Int64Index([1, 4], dtype='int64')}
```

因此，通过调用**groups**属性，我们得到了三个不同的组：蓝色、红色和白色。我们还可以找到每个组的数值特征的平均值和总和。

```
1. mygroup.mean()
输出：
color
blue    1.20
red     0.75
white   1.35
Name: price, dtype: float64

1. mygroup.sum()
输出：
color
blue    1.2
red     1.5
white   2.7
Name: price, dtype: float64
```

数据聚合可以使用多个列执行。例如，我们可以同时按颜色和对象对数据进行分组。这称为层次分组。我们可以输入以下命令。

```
1. mygroup2 = myframe['price'].
   groupby([myframe['color'],myframe['object']])

2. mygroup2.groups
输出：
{('blue', 'ball'): Int64Index([0], dtype='int64'),
 ('red', 'paper'): Int64Index([3], dtype='int64'),
 ('red', 'pencil'): Int64Index([2], dtype='int64'),
 ('white', 'mug'): Int64Index([4], dtype='int64'),
 ('white', 'pen'): Int64Index([1], dtype='int64')}
```

让我们创建一个新的DataFrame **myframe2**，它与**myframe**相同，只是在索引5处多了一条记录['red','pencil',0.8]。

```
1. myframe2 = myframe
2. myframe2.loc[5]=['red','pencil',0.8]
3. myframe2
输出：
```

| | color | object | price |
|---|---|---|---|
| 0 | blue | ball | 1.2 |
| 1 | white | pen | 1.0 |
| 2 | red | pencil | 0.6 |
| 3 | red | paper | 0.9 |
| 4 | white | mug | 1.7 |
| 5 | red | pencil | 0.8 |

现在，我们按颜色和对象对myframe2进行分组。

```
1. mygroup2 = myframe2['price'].
   groupby([myframe2['color'],myframe2['object']])
2. mygroup2.groups
输出：
{('blue', 'ball'): Int64Index([0], dtype='int64'),
 ('red', 'paper'): Int64Index([3], dtype='int64'),
 ('red', 'pencil'): Int64Index([2, 5], dtype='int64'),
 ('white', 'mug'): Int64Index([4], dtype='int64'),
 ('white', 'pen'): Int64Index([1], dtype='int64')}
```

我们找到每个组的数值特征的平均值和总和。

```
1. mygroup2.mean()
输出：
color           object
blue            ball            1.2
red             paper           0.9
pencil          0.7
white           mug
                1.7

                pen             1.0
Name: price, dtype: float64
1. mygroup2.sum()
输出：
color           object
blue            ball
                1.2
red             paper           0.9
                pencil          1.4
white           mug
                1.7
                pen             1.0
Name: price, dtype: float64
```

## 5.6. 数据选择

有时，我们必须处理数据集的子集。在这种情况下，我们从数据集中选择感兴趣的数据。让我们在一个已经创建的DataFrame myframe4上进行操作。

### 5.6. DataFrame

`myframe4.columns`

输出：

```
Index(['col0', 'col1', 'col2', 'col3', 'col4'],
      dtype='object')
```

`myframe4.index`

输出：

```
Index(['row0', 'row1', 'row2'], dtype='object')
```

`myframe4.values`

输出：

```
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])
```

我们可以选择单个列。

```python
myframe4['col2']
```

输出：

```
row0     2
row1     7
row2    12
Name: col2, dtype: int32
```

或者，我们可以将列名用作 DataFrame 的属性。

```python
myframe4.col2
```

输出：

```
row0     2
row1     7
row2    12
Name: col2, dtype: int32
```

可以从 DataFrame 中提取或选择几行。要提取索引为 1 和 2（不包括 3）的行，请输入以下命令。

```python
myframe4[1:3]
```

输出：

| | col0 | col1 | col2 | col3 | col4 |
|---|---|---|---|---|---|
| **row1** | 5 | 6 | 7 | 8 | 9 |
| **row2** | 10 | 11 | 12 | 13 | 14 |

属性 **loc** 通过索引名称访问行。

```python
myframe4.loc['row1']
```

输出：

```
col0    5
col1    6
col2    7
col3    8
col4    9
Name: row1, dtype: int32
```

DataFrame 的行和列可以赋予有意义的名称。

```python
myframe4.index.name = 'Rows'
myframe4.columns.name = 'Columns'
myframe4
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 |
|---|---|---|---|---|---|
| **Rows** | | | | | |
| **row0** | 0 | 1 | 2 | 3 | 4 |
| **row1** | 5 | 6 | 7 | 8 | 9 |
| **row2** | 10 | 11 | 12 | 13 | 14 |

我们可以通过使用新的列名并为该列赋值来向现有 DataFrame 添加列。

```python
myframe4['col5'] = np.random.randint(100, size = 3)
myframe4
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 | col5 |
|---|---|---|---|---|---|---|
| **Rows** | | | | | | |
| **row0** | 0 | 1 | 2 | 3 | 4 | 11 |
| **row1** | 5 | 6 | 7 | 8 | 9 | 99 |
| **row2** | 10 | 11 | 12 | 13 | 14 | 70 |

在上述示例中，我们使用了 Numpy 的随机模块来生成一个包含三个随机数的数组，这些随机数的范围是从 0（包含）到 100（不包含）。

最后，我们可以通过选择该元素并更新它来更改单个值。例如，要更新 col1 的元素 1，我们编写：

```python
myframe4['col1'][1] = 1000
myframe4
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 | col5 |
|---|---|---|---|---|---|---|
| **Rows** | | | | | | |
| **row0** | 0 | 1 | 2 | 3 | 4 | 11 |
| **row1** | 5 | 1000 | 7 | 8 | 9 | 99 |
| **row2** | 10 | 11 | 12 | 13 | 14 | 70 |

类似于 Series，我们使用函数 `isin()` 来检查一组值的成员资格。例如，

```python
myframe4.isin([1,4,99])
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 | col5 |
|---|---|---|---|---|---|---|
| **Rows** | | | | | | |
| **row0** | False | True | False | False | True | False |
| **row1** | False | False | False | False | False | True |
| **row2** | False | False | False | False | False | False |

如果我们使用 `myframe4.isin([1,4,99])` 返回的布尔值作为 DataFrame 的索引，那么在我们指定的值不存在的位置，我们将得到 NaN 值。

```python
myframe4[myframe4.isin([1,4,99])]
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 | col5 |
|---|---|---|---|---|---|---|
| **Rows** | | | | | | |
| **row0** | NaN | 1.0 | NaN | NaN | 4.0 | NaN |
| **row1** | NaN | NaN | NaN | NaN | NaN | 99.0 |
| **row2** | NaN | NaN | NaN | NaN | NaN | NaN |

要从现有 DataFrame 中删除一列，请使用关键字 `del`。

```python
del myframe4['col5']
myframe4
```

输出：

| Columns | col0 | col1 | col2 | col3 | col4 |
|---|---|---|---|---|---|
| **Rows** | | | | | |
| **row0** | 0 | 1 | 2 | 3 | 4 |
| **row1** | 5 | 1000 | 7 | 8 | 9 |
| **row2** | 10 | 11 | 12 | 13 | 14 |

让我们显示已经创建的 DataFrame **myframe3**。

```python
myframe3
```

输出：

| | Employee Name | Specialization | Experience (years) |
|---|---|---|---|
| **zero** | Ashley | Python | 3 |
| **one** | Tom | Data Science | 5 |
| **two** | Jack | Data preparation | 8 |
| **three** | John | Data Analysis | 2 |
| **four** | Alicia | Machine Learning | 4 |

我们可以从 DataFrame 中选择单行或多行。假设我们对那些拥有超过四年经验的员工感兴趣。我们使用以下命令进行选择。

```python
myframe3[myframe3['Experience (years)']>4]
```

输出：

| | Employee Name | Specialization | Experience (years) |
|---|---|---|---|
| **one** | Tom | Data Science | 5 |
| **two** | Jack | Data preparation | 8 |

在上述示例中，`myframe3['Experience (years)']>4` 返回的值被用作 `myframe3` 的索引，以仅显示那些拥有超过四年经验的员工。最后，要转置任何 DataFrame，我们使用：

```python
myframe3.T
```

输出：

| | zero | one | two | three | four |
|---|---|---|---|---|---|
| **Employee Name** | Ashley | Tom | Jack | John | Alicia |
| **Specialization** | Python | Data Science | Data preparation | Data Analysis | Machine Learning |
| **Experience (years)** | 3 | 5 | 8 | 2 | 4 |

> **动手实践时间**

现在是时候通过第 5.7 节给出的练习题来检查你对本章主题的理解了。这些问题的答案在书的末尾给出。

## 5.7. 练习题

**问题 1：** 让我们编写以下命令：

```python
myseries2 = pd.Series([1, -3, 5, 20], index = ['a', 'b', 'c', 'd'])
myseries2[2:3]
```

输出会是什么？

- A. c 5
- B. b -3
  c 5
- C. c 5
  d 20
- D. 5 c

**问题 2：** 让我们编写以下命令：

```python
mycolors = pd.Series([1,2,3,4,5,4,3,2,1], index=['white', 'black','blue','green','green','yellow', 'black', 'red'])
mycolors.unique()
```

输出会是什么？

- A. ['white','black','blue','green','yellow', 'red'])
- B. array([1, 2, 3, 4, 5], dtype=int64)
- C. ['True','False','True','False','False', 'True','False','True' ])
- D. 未给出

**问题 3：** 我们使用什么将两个或多个独立的数据结构连接在一起并并排放置？

- A. pandas.DataFrame.combine_first( )
- B. pandas.merge( )
- C. pandas.concat( )
- D. 以上所有。

**问题 4：** 我们通过使用一个或多个键连接行来组合数据，输入什么命令？

- A. pandas.DataFrame.combine_first( )
- B. pandas.merge( )
- C. pandas.concat( )
- D. 以上所有。

**问题 5：** 我们以这样的方式组合数据：如果在组合数据集时出现重叠的索引，则保留其中一个数据集中的值。如果索引不重叠，则保留其值。为此，我们使用？

- A. pandas.DataFrame.combine_first( )
- B. pandas.merge( )
- C. pandas.concat( )
- D. 以上所有。

# 6. 探索性数据分析

## 6.1. 引言

在上一章中，我们已经看到数据预处理是数据科学流程中的一个重要步骤。一旦我们获得预处理后的数据，就必须选择合适的机器学习算法来对数据建模。然而，在应用机器学习之前，我们必须回答以下问题：

- 如何发现数据的结构？
- 如何检验关于数据的假设？
- 如何选择可用于机器学习方法的特征？
- 如何选择合适的机器学习算法来对我们的数据集建模？

探索性数据分析（EDA）是一个熟悉数据集结构和重要特征的过程。EDA 通过让我们很好地理解数据包含的内容来帮助我们回答上述问题。EDA 使用合适的可视化工具探索预处理后的数据，以发现数据的结构、其显著特征和重要模式。

EDA 还旨在定义和完善重要特征的选择。一旦 EDA 完成，我们就可以在选定的特征上执行更复杂的建模和机器学习任务，例如聚类、回归和分类。

EDA 的目标是确保数据集已准备好部署到机器学习算法中。EDA 是数据科学项目中的一个宝贵步骤，它验证结果，并使结果在所需上下文中的解释更加简单。在接下来的章节中，我们将解释探索性数据分析的过程以及实际的 Python 示例。

## 6.2. 揭示数据结构

了解我们数据的底层结构使我们能够使用适当的机器学习方法进行数据建模，并使用这些模型进行未来预测。在 EDA 中，采用了多种技术来揭示数据结构。这些包括：

**单变量可视化** 用于为数据集中的每个特征或变量生成汇总统计信息。我们通过描述性统计来总结数据集，该统计使用各种统计测量来更好地理解数据集。它也被称为 **数据剖析**。单变量可视化的目标是对数据有扎实的理解，以便我们可以开始以各种方式查询和可视化我们的数据。它使用可视化工具（如条形图和直方图）来揭示数据结构。

**双变量可视化** 用于发现给定数据集中两个变量之间的关系，其中两个变量之一可以是感兴趣的目标变量。它使用相关性、散点图和折线图用于揭示数据的结构。

**多变量可视化**用于理解数据集中不同字段之间的交互关系。它使用折线图、散点图和多色矩阵来理解数据集中各种特征之间的关系。

揭示数据的底层结构使我们能够发现模式、识别异常值（如缺失值和离群点），并检验关于数据的假设。

我们首先下载一个真实世界的数据集来揭示其底层结构。假设我们想根据特定城市或国家已有的房屋数据来预测房价。幸运的是，我们有一个美国房价数据集：USA_Housing数据集。该数据集可以从以下地址下载：

https://www.kaggle.com/aariyan101/usa-housingcsv

或

https://raw.githubusercontent.com/bcbarsness/machine-learning/master/USA_Housing.csv

USA_Housing数据集包含以下列或变量：

1.  **平均区域收入**：显示该城市居民的平均收入。
2.  **平均区域房龄**：显示位于同一城市的房屋的平均年龄。
3.  **平均区域房间数**：显示位于同一城市的房屋的平均房间数。
4.  **平均区域卧室数**：显示位于同一城市的房屋的平均卧室数。
5.  **区域人口**：显示房屋所在城市的平均人口。
6.  **价格**：显示房屋的售价。
7.  **地址**：显示房屋的地址。

让我们开始探索这个数据集。我们首先通过输入以下命令导入必要的库。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

我们已经导入了Matplotlib，这是一个常用的Python数据可视化库。高级数据可视化库Seaborn基于Matplotlib。我们使用这两个库来绘制和可视化我们的数据集。

> **延伸阅读 - Anaconda、Jupyter和Matplotlib**
> Python脚本是使用Jupyter notebook执行的。因此，我们应该安装Jupyter notebook。由于Jupyter notebook包含了Matplotlib、Numpy和Pandas库，我们不需要单独安装它们。

> **动手实践 - 源代码**
> 包含本章源代码的Jupyter notebook可以在Resources/Chapter 6.ipynb中找到。我们建议读者编写本章给出的所有代码，以验证本章中提到的输出。

## 6.3. 图表

### 6.3.1. 折线图

折线图主要用于展示随空间或时间的变化。折线图大多用于绘制沿等间隔刻度（例如时间）的数据。让我们生成一个简单的折线图。

```
import matplotlib.pyplot as plt
x1 = [1,2,3]
y1 = [2,4,1]
plt.plot(x1, y1, label = "line 1")
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_174_0.png)

在这个图中，我们生成了变量x1和y1的三个值。要通过pyplot模块生成折线图，我们调用`plot()`函数，并传递x轴和y轴的值。需要说明的是，我们使用`plt`作为`pyplot`的别名。

我们可以为生成的图表添加标题、标签和图例。要为图表添加标题、标签和图例，我们分别使用pyplot模块的`title`、`xlabel`、`ylabel`和`legend`方法。我们将字符串值传递给这些方法，它们会显示在图表上，如下所示。

```
x1 = [1,2,3]
y1 = [2,4,1]

plt.plot(x1, y1, label = "line 1")

# naming the x axis
plt.xlabel('x - axis')
# naming the y axis
plt.ylabel('y - axis')
# giving a title to my graph
plt.title('My first line plot')
plt.legend()
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_175_0.png)

可以在同一图形上绘制多个图表，如下方的Python脚本所示。

```
# Generating x and y points to plot
x1= np.arange(0, 10*(np.pi), 0.1)
y1 = np.cos(x1)    # cosine function from Numpy library

# plotting the points
plt.plot(x1, y1, label = 'cosine')

plt.legend()        # shows the legend with labels
plt.xlabel('Angle') # naming the x axis
plt.ylabel('Amplitude') # naming the y axis

# Generating x and y points for the second plot
x2= np.arange(0, 10*(np.pi), 0.1)
# decaying cosine function
y2 = np.cos(x2)*0.1*np.arange(10*(np.pi),0,-0.1)
# plotting the points
plt.plot(x2, y2, label = 'Decaying cosine')
# show a legend on the plot
plt.legend()
# gives a title to the plot
plt.title('Two functions on the same graph')
# shows the graph, and removes the text output.
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_176_0.png)

让我们绘制US_Housing数据集中**平均区域收入**与**价格**的关系图。

```
# Plotting Avg. Area Income vs Price
plt.plot(housing_price['Avg. Area Income'], housing_price['Price'], color='red', marker='o')

# Giving title and label names
plt.title('Avg. Area Income Vs Price', fontsize=14)
plt.xlabel('Avg. Area Income', fontsize=14)
plt.ylabel('Price', fontsize=14)
plt.grid(True)

plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_177_0.png)

由于有5000个观测值，很明显折线图无法清晰地展示这两个变量之间的关系。

### 6.3.2. 散点图

散点图用于在二维平面上可视化给定数据集中的任意两个变量。它使用点或标记来绘制两个变量的值，一个沿x轴，另一个沿y轴。

散点图允许我们观察变量之间的关系。如果一个变量的增加导致另一个变量的增加，反之亦然，我们可以推断这两个变量之间存在正线性关系。然而，如果增加第一个变量导致第二个变量减少，我们说这两个变量之间存在负线性关系。例如，让我们生成**平均区域收入**和**价格**之间的散点图。

```
# Adjusting the figure size using rcParams function
plt.rcParams['figure.figsize'] = [12,8]

# Scatter plot
plt.scatter(housing_price['Avg. Area Income'], housing_price['Price'], color='red', marker='o')

# Giving title and label names
plt.title('Avg. Area Income Vs Price', fontsize=14)
plt.xlabel('Avg. Area Income', fontsize=14)
plt.ylabel('Price', fontsize=14)
plt.grid(True)
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_178_0.png)

该图显示变量**平均区域收入**和**价格**之间存在正线性关系。为了增大图表尺寸以提高可读性，我们使用了pyplot模块的**rcParams**选项。

```
plt.rcParams['figure.figsize'] = [12,8]
```

如果散点图中的点或点用颜色编码，则可以在二维中显示额外的变量。例如，让我们通过在同一图形上用颜色编码图表来创建**平均区域收入**与**价格**以及**区域人口**与**价格**的关系图。

```
plt.scatter(housing_price['Avg. Area Income'], housing_price['Price'], color='red', marker='o', label = 'Avg. Area Income')

# Scatter plot
plt.scatter(housing_price['Area Population'], housing_price['Price'], color='blue', marker='x', label = 'Area Population')

# Giving title and label names
plt.title('Avg. Area Income Vs Price', fontsize=14)
plt.xlabel('Avg. Area Income (Red), Area Population (blue)', fontsize=14)
plt.ylabel('Price', fontsize=14)
plt.legend()
plt.grid(True)
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_180_0.png)

### 6.3.3. 箱线图

箱线图，也称为箱须图，以五个数字的形式显示数据集或其子集的摘要。这五个数字是：

1.  不包括任何离群点的最小值，
2.  第一四分位数，
3.  第二四分位数或中位数，
4.  第三四分位数，以及
5.  不包括任何离群点的最大值。

离群点显示在最小值和最大值点之外。图6.1显示了一个箱须图。

![](img/4a2f043e93bf301e888d5f204f4a53ad_180_1.png)

**图6.1：** 一个箱须图。

我们可以使用 Matplotlib、Pandas 或 Seaborn 来生成箱线图。要使用 Matplotlib 创建箱线图，我们可以输入以下代码行：

```python
plt.boxplot([0, 1, 10, 15, 4, -6, -15, -2, 30, 40, -20, 11])
plt.show()
```

输出：

我们可以在同一图表上生成多个箱线图。让我们使用 **numpy.random.randn()** 函数来生成箱线图的数据。该函数接受两个输入参数：要创建的数组数量和每个数组中的值数量。

```python
myframe = pd.DataFrame(np.random.randn(10, 3), columns=['Col1', 'Col2', 'Col3'])
boxplot = myframe.boxplot(column=['Col1', 'Col2', 'Col3'])
```

输出：

### 6.3.4. 直方图

直方图是一种用于指示数据集中数值特征的频率分布或形状的图表。这使我们能够通过视觉检查来发现数据的潜在分布。要绘制直方图，我们将一组数值传递给 hist() 方法。例如，下面的直方图绘制了 USA_Housing 数据集中 Price 列的值分布。

```python
plt.hist(housing_price['Price'])
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_182_0.png)

该图显示，在 5,000 套房屋中，有超过 1,200 套的价格在 1,000,000 美元左右。少数房屋的价格低于 500,000 美元或高于 2,000,000 美元。默认情况下，hist() 方法使用 10 个箱或组来绘制数据分布。我们可以通过使用 **bins** 选项来更改箱的数量。

```python
plt.hist(housing_price['Price'], bins=100)
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_183_0.png)

从该图可以看出，房价服从正态分布或高斯分布，即钟形曲线。重要的是要知道，许多机器学习算法假设特征服从高斯分布。因此，特征最好遵循这种分布。

### 6.3.5. 条形图

如果我们有分类数据或离散数据，这些数据只能取一小部分值中的一个，我们使用条形图来显示类别的值，其矩形条的长度与值成比例。由于 **USA_Housing 数据集** 的房价是连续范围的，因此不适合为此数据集绘制条形图。我们导入 "**Iris**" 数据集，该数据集包含三种鸢尾花物种：Iris-setosa、Iris-virginica 和 Iris-versicolor。

```python
iris_data = pd.read_csv('c:/Users/GNG/Desktop/iris_dataset.csv')
iris_data.info()
```

输出：
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 150 entries, 0 to 149
Data columns (total 6 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Id                150 non-null    int64  
 1   SepalLengthCm     150 non-null    float64
 2   SepalWidthCm      150 non-null    float64
 3   PetalLengthCm     150 non-null    float64
 4   PetalWidthCm      150 non-null    float64
 5   Species           150 non-null    object 
dtypes: float64(4), int64(1), object(1)
memory usage: 7.2+ KB
```

要制作 **SepalLengthCm** 的条形图，我们可以编写以下 Python 脚本。

```python
# 生成条形图
plt.bar(iris_data['Species'], iris_data['SepalLengthCm'])

# 设置标题和标签名称
plt.title('SepalLengthCm Vs Species', fontsize=14)
plt.xlabel('Species', fontsize=14)
plt.ylabel('SepalLengthCm', fontsize=14)

plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_185_0.png)

类似地，我们为 SepalWidthCm、PetalLengthCm 和 PetalWidthCm 生成条形图。

![](img/4a2f043e93bf301e888d5f204f4a53ad_185_1.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_185_2.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_186_0.png)

对于上面给出的条形图，我们观察到物种 Iris-virginica 具有最长的花瓣长度、最宽的花瓣宽度和最长的花萼长度。物种 Iris-setosa 具有最短的花瓣长度、最窄的花瓣宽度和最短的花萼长度。然而，存在一个偏离趋势的情况：Iris-setosa 显示出最宽的花萼宽度，其次是 virginica 和 versicolor。

### 6.3.6. 饼图

饼图是一种圆形统计图表，用于显示分类变量的百分比分布。整个图表的面积代表 100% 或整个数据。图表中每个扇形的面积表示数据的份额百分比。

饼图在商业沟通中很受欢迎，因为它们可以快速总结各种活动，例如销售和运营。饼图也用于总结调查结果、资源使用图以及计算机系统中的内存使用情况。

要绘制饼图，我们使用 pyplot 模块中的 pie() 函数。以下 Python 代码绘制了一个显示按大洲划分的世界人口的饼图。

```python
cont_pop = {'Asia': 4641054775, 'Africa': 1340598147,
    'Europe': 747636026, 'North America': 592072212,
    'South America': 430759766, 'Australia/Oceania': 42677813}
explode = (0.05, 0.05, 0.05, 0.05, 0.05, 0.05)

# 生成饼图
plt.pie(cont_pop.values(), explode, labels=cont_pop.keys(), autopct='%1.1f%%', shadow=True)
plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_187_0.png)

explode 选项用于使饼图的扇形与中心保持一定距离。**autopct='%1.1f%%'** 字符串格式用于设置百分比在饼图上的显示格式。

> **延伸阅读 - Matplotlib 图表**

要了解更多关于 Matplotlib 图表的信息，请查看 Matplotlib 的官方图表文档：https://matplotlib.org/tutorials/introductory/pyplot.html#sphx-glr-tutorials-introductory-pyplot-py

您可以通过搜索和阅读此文档来探索 Matplotlib 的更多功能。

## 6.4. 测试数据假设

如果数据遵循某些假设，统计和机器学习模型的效果最佳。这些假设可以是：

- 特征的独立性；
- 特征与目标变量的线性或二次依赖关系；以及
- 特征的正态或高斯分布。

探索性数据分析的主要目标之一就是测试这些假设。为了检查这些假设，我们使用 USA_Housing 数据集。我们下载 USA_Housing 数据集并将其存储在桌面上。我们可以使用 head() 函数显示数据集的前五个观测值。

```python
housing_price = pd.read_csv('c:/.../dataset_housing.csv')
housing_price.head()
```

输出：
```
   Avg. Area Income  Avg. Area House Age  Avg. Area Number of Rooms  Avg. Area Number of Bedrooms  Area Population       Price Address
0       79545.45857             5.682861                   7.009188                          4.09      23086.80050  1.059034e+06  208 Michael Ferry Apt. 674
1       79248.64245             6.002900                   6.730821                          3.09      40173.07217  1.058911e+06  188 Johnson Views Suite 079
2       61287.06718             5.865890                   8.512727                          5.13      36882.15940  1.058988e+06  9127 Elizabeth Stravenue
3       63345.24005             7.188236                   5.586729                          3.26      34310.24283  1.260617e+06  USS Barnett FPO AP 44820
4       59982.19723             5.040555                   7.839388                          4.23      26354.10947  6.309435e+05  USNS Raymond FPO AE 09386
```

请将 'c:/.../dataset_housing.csv' 替换为数据集存储的完整路径。

输出显示该数据集有七个变量或特征。可以使用 tail() 函数查看数据集的最后五个观测值。

```python
housing_price.tail()
```

输出：
| | Avg. Area Income | Avg. Area House Age | Avg. Area Number of Rooms | Avg. Area Number of Bedrooms | Area Population | Price | Address |
|---|---|---|---|---|---|---|---|
| 4995 | 60567.94414 | 7.830362 | 6.137356 | 3.46 | 22837.36103 | 1060193.786 | USNS Williams\nFPO AP 30153-7653 |
| 4996 | 78491.27543 | 6.999135 | 6.576763 | 4.02 | 25616.11549 | 1482617.729 | PSC 9258, Box 8489\nAPO AA 42991-3352 |
| 4997 | 63390.68689 | 7.250591 | 4.805081 | 2.13 | 33266.14549 | 1030729.583 | 4215 Tracy Garden Suite 076\nJoshualand, VA 01... |
| 4998 | 68001.33124 | 5.534388 | 7.130144 | 5.44 | 42625.62016 | 1198656.872 | USS Wallace\nFPO AE 73316 |
| 4999 | 65510.58180 | 5.992305 | 6.792336 | 4.07 | 46501.28380 | 1298950.480 | 37778 George Ridges Apt. 509\nEast Holly, NV 2... |

它显示该数据集有 5,000 个观测值。要确认此发现，请输入：

```python
housing_price.shape
```

输出：
```
(5000, 7)
```

可以使用 info() 函数查找有关数据集的信息。

```python
housing_price.info()
```

输出：
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5000 entries, 0 to 4999
Data columns (total 7 columns):
 #   Column                    Count  Non-Null Dtype  
---  ------                    -----  --------------  
 0   Avg. Area Income          5000 non-null   float64
 1   Avg. Area House Age       5000 non-null   float64
 2   Avg. Area Number of Rooms 5000 non-null   float64
 3   Avg. Area Number of Bedrooms 5000 non-null float64
 4   Area Population           5000 non-null   float64
 5   Price                     5000 non-null   float64
 6   Address                   5000 non-null   object 
dtypes: float64(6), object(1)
memory usage: 273.6+ KB
```

我们可以通过 `describe()` 函数找出数据集的重要统计信息。

```
housing_price.describe()

Output:

              Avg. Area Income  Avg. Area House Age  Avg. Area Number of Rooms  Avg. Area Number of Bedrooms  Area Population         Price
count              5000.000000          5000.000000                5000.000000                   5000.000000       5000.000000  5.000000e+03
mean              68583.108984             5.977222                   6.987792                      3.981330      36163.516039  1.232073e+06
std               10657.991214             0.991456                   1.005833                      1.234137       9925.650114  3.531176e+05
min               17796.631190             2.644304                   3.236194                      2.000000        172.610686  1.593866e+04
25%               61480.562390             5.322283                   6.299250                      3.140000      29403.928700  9.975771e+05
50%               68804.286405             5.970429                   7.002902                      4.050000      36199.406690  1.232669e+06
75%               75783.338665             6.650808                   7.665871                      4.490000      42861.290770  1.471210e+06
max              107701.748400             9.519088                  10.759588                      6.500000      69621.713380  2.469066e+06
```

我们观察到一些统计量以浮点数形式给出。例如，在 **Avg. Area Number of Rooms** 中，最小值等于 3.236194，最大值显示为 10.759588。这是因为这些统计量报告的是某个区域平均房间数的最小值和最大值。让我们找出数据集中空值或缺失值的数量。

```
housing_price.isnull().sum()

Output:
Avg. Area Income                0
Avg. Area House Age             0
Avg. Area Number of Rooms       0
Avg. Area Number of Bedrooms    0
Area Population                 0
Price                           0
Address                         0
dtype: int64
```

由于有 5,000 个观测值，我们借助绘图和可视化来探索数据集。下一节将介绍一些可视化图表和工具，以更好地理解数据。

### § 检验特征的正态分布假设

许多机器学习模型假设特征服从正态分布或高斯分布。我们可以通过绘制特征的直方图来检查数据集中的特征是否呈正态分布。

```
# 绘制所有特征的直方图
plt.hist(housing_price['Avg. Area Income'], bins = 100,
   label = 'Avg. Area Income')
plt.legend()
plt.show()

plt.hist(housing_price['Avg. Area House Age'], bins = 100,
   label ='Avg. Area House Age')
plt.legend()
plt.show()

plt.hist(housing_price['Avg. Area Number of Rooms'],
    bins = 100, label = 'Avg. Area Number of Rooms')
plt.legend()
plt.show()

plt.hist(housing_price['Avg. Area Number of Bedrooms'], bins = 100,
    label = 'Avg. Area Number of Bedrooms')
plt.legend()
plt.show()

plt.hist(housing_price['Area Population'], bins = 100,
    label = 'Area Population')
plt.legend()
plt.show()
```

Output:

![](img/4a2f043e93bf301e888d5f204f4a53ad_192_0.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_192_1.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_193_0.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_193_1.png)

![](img/4a2f043e93bf301e888d5f204f4a53ad_193_2.png)

### § 检验特征的独立性

我们还可以检查特征之间是否相互独立。一种可行的方法是绘制每对特征的散点图。另一种方法是绘制散点矩阵，它能在对角线上显示每个特征的直方图，并在非对角线上显示每对特征的散点图。我们输入以下代码来绘制散点矩阵。

```
from pandas.plotting import scatter_matrix
scatter_matrix(housing_price, figsize=(15, 15), diagonal='kde')
plt.show()
```

Output:

![](img/4a2f043e93bf301e888d5f204f4a53ad_194_0.png)

选项 `diagonal` 可以设置为 **kde**（核密度估计，与直方图密切相关），也可以设置为 **hist**。如果散点图上的点分布形成一个圆形或近似圆形，我们称这些特征相互独立或近似独立。

仔细观察此图可以发现，大多数特征（用绿色矩形框出）是相互独立的。如果散点图上的点分布形成一个倾斜的椭圆形，我们称这些特征是相关的。仔细观察此图可以发现，目标变量 Price 取决于：

- Avg. Area Income，
- Avg. Area House Age，
- Avg. Area Number of Rooms，以及
- Area Population。

这些相关性在此散点图中用红色矩形标出。

## 6.5. 选择重要特征/变量

为了减轻计算负担并获得更好的准确性，我们必须从一组数据中识别出最相关的特征，并移除那些不相关或对目标变量没有价值的次要特征。

特征选择是影响机器学习模型性能的核心概念。特征选择的过程会挑选出对目标变量或输出贡献最大的特征。尽管有许多基于统计和机器学习的方法可以从数据集中选择重要的特征/变量，但这里我们描述一种基于特征间相关性的基本方法。相关性是一个统计术语，它衡量两个特征之间的依赖程度，其值范围在 -1 到 1 之间。

如果一个变量增加，另一个变量也增加，反之亦然，我们称这两个变量之间的相关性为正相关。然而，如果一个变量增加，另一个变量减少，反之亦然，我们称这两个变量之间的相关性为负相关。

为了计算相关性，我们使用 `corr()` 方法。为了绘制相关矩阵，我们导入 Seaborn 库并简称为 sns。

```
import seaborn as sns
corrmat = housing_price.corr()
feature_ind = corrmat.index

plt.figure(figsize=(12,12))

# 将相关矩阵绘制为 sns 热力图
sns.heatmap(housing_price[feature_ind].corr(),annot=True, cmap="RdYlGn")
plt.show()
```

Output:

![](img/4a2f043e93bf301e888d5f204f4a53ad_197_0.png)

*annot* 和 *cmap* 选项分别用于在方框内显示相关系数的值，以及设置用于显示图形的颜色映射。

红色方框中接近零的值表明这些特征几乎相互独立。然而，较大的值，例如 Price 和 Avg. Area Income 之间的 0.64，表明房价与特定区域居民的平均收入高度相关。与目标变量相关性较小的特征可以忽略。例如，变量 Avg. Area Number of Bedrooms 与 Price 的相关性为 0.17，可以忽略。

我们已经了解了一种基本的特征选择方法。更高级的基于机器学习的方法可用于特征选择和提取。

> **动手实践 - 练习**

为了检验你对使用 Matplotlib 进行基本数据绘图和可视化的理解，请完成以下练习题。问题的答案在本书末尾给出。

## 6.6. 练习题

**问题 1：** 要在折线图中创建图例，我们需要指定以下哪个参数的值？

- A. axis
- B. label
- C. title
- D. 以上任意一个

**问题 2：** 增加分箱数量，__________ 直方图。

- A. 扩展
- B. 收缩
- C. 平滑
- D. 粗糙化

**问题 3：** plt.plot() 生成一个 _______________

- A. 散点图
- B. 折线图
- C. 饼图
- D. 以上任意一个

**问题 4：** 要检查数据集的频率分布或形状，我们生成一个 _______________

- A. 条形图
- B. 饼图
- C. 直方图
- D. 以上任意一个

**问题 5：** 哪种图表可用于多变量可视化？

- A. 折线图
- B. 散点图
- C. 散点矩阵
- D. 以上所有

## 7 使用机器学习进行数据建模与评估

## 7.1. 引言

在上一章中，我们进行了探索性数据分析（EDA），以熟悉数据集的结构。我们介绍了多种方法来发现数据中的规律。一旦我们探索了数据的重要特征，就会选择合适的机器学习（ML）算法来对数据进行建模。未来的数据实例可以利用ML模型来预测输出。

机器学习领域关注的是通过示例或训练数据来编程计算机，以优化性能标准。然而，有些任务并不需要机器学习。例如，计算公司员工的工资单就不需要学习，因为我们可以使用一些简单的数学公式来计算工资。

当人类技能不可用，或者人类无法解释其技能时，就需要机器学习，例如人脸识别和语音识别。当问题的解决方案随时间基于可用数据而变化时，也可能需要学习。例如，在计算机网络上运行的路由算法可能需要先前的数据才能执行更好的路由。

许多现实世界的问题，例如零售业务中的客户关系管理、金融交易中的欺诈检测、制造业中的机器人与控制、医学领域的诊断、通信中的垃圾邮件检测与过滤，以及网络挖掘中的搜索引擎，都只是机器学习众多应用领域中的一小部分。

## 7.2. 数据科学的重要统计量

统计学在数据科学中被广泛使用。数据科学家不可能避免统计学。**统计量**是一个数值，用于总结我们的数据集或数据集的一部分。下面给出一些著名的统计量。

-   均值或平均值。对于数字列表：[3, 8, 1, 3, 6, 21, -4]
    均值 = [3, 8, 1, 3, 6, 21, -4]/7 = 5.43
-   中位数或中间值。要找到数值数据的中位数，我们将数字从小到大排序。当数据点数量为奇数时，中位数的位置是（**数据点数量 // 2**）+1，其中 // 代表整数除法。因此，在7个排序后的值中，中位数将是第4个值。
    中位数 = [-4, 1, 3, 3, 6, 8, 21] = 3
    如果值的数量是偶数，则没有中间数字。在这种情况下，列表的中位数将是列表中中间两个值的平均值。
-   众数是出现次数最多的值。如果列表中没有数字重复，则该列表没有众数。
    众数 = [-4, 1, 3, 3, 6, 8, 21] = 3
-   数字列表的范围只是最大值和最小值之间的差值。
    范围 = 21 - (-4) = 25
-   标准差是数据集中围绕均值的变异性的度量：
    SD = Mean [ (x-x_avg)²],
    其中 x 代表一个数据点，x_avg 是数据点的均值，Mean 是对所有数据点与 x_avg 的平方差取平均。
-   方差是标准差的平方。
    Var = SD²
-   协方差用于寻找两个变量之间的关系。其定义为，
    COV(x,y) = Mean [(x-x_avg) (y-y_avg)]
-   相关系数通过归一化协方差得到。它通过将协方差除以各变量标准差的乘积来获得。

要找到这些量，我们可以编写以下Python脚本。

```python
from statistics import mode
toy_data = [3, 8, 1, 3, 6, 21, -4]

# Calculating statistics
mymean = np.mean(toy_data)
mymedian = np.median(toy_data)
mymode = mode(toy_data)
myrange = np.max(toy_data)-np.min(toy_data)
mystd= np.std(toy_data)
myvar = np.var(toy_data)

# Printing the results
print('The mean is = %.2f' %mymean, '\n    nThe median is =',mymedian, '\nThe mode is =',mymode,
    '\nThe range is =',myrange, '\n    nThe standard deviation is = %.2f'%mystd,
    '\nThe variance is = %.2f'%myvar)
```

输出：
The mean is = 5.43
The median is = 3.0
The mode is = 3
The range is = 25
The standard deviation is = 7.27
The variance is = 52.82

要找到两个不同特征之间的协方差和相关系数，我们可以使用以下代码：

```python
mycov = np.cov([1, 2, 3], [1.0, 2.5, 7.5])
mycov
```

输出：
array([[ 1.        ,  3.25      ],
       [ 3.25      , 11.58333333]])

```python
mycorr = np.corrcoef([1, 2, 3], [1.0, 2.5, 7.5])
mycorr
```

输出：
array([[1.        , 0.95491911],
       [0.95491911, 1.        ]])

## 7.3. 数据分布

在统计学中，概率分布或简称数据分布给出了数据集中不同值出现的概率。数据分布显示了数据点的分布情况。存在众多连续和离散值分布。在本节中，我们将详细介绍数据科学家经常遇到和使用的一些分布。

### 伯努利分布

伯努利分布只有两个可能的值、输出或结果，即0代表失败，1代表成功。该分布假设实验只进行一次，产生0或1。因此，遵循伯努利分布的变量（也称为随机变量）可以取值1（成功）或0（失败）。

设成功概率 = p，失败概率 = q 或 1-p。

![](img/4a2f043e93bf301e888d5f204f4a53ad_205_0.png)

**图 7.1：** 伯努利分布。

这里，成功概率 = p = 0.15，失败概率 = q = 0.85。期望值是分布中所有数据值的平均值。

### 均匀分布

均匀分布适用于连续值数据。它有一个单一值 1/(b-a)，该值出现在某个范围 [a,b] 内，而在该范围之外的所有值均为零。我们可以将其视为一个具有两个类别的分类变量的指示：0或该值。该分类变量可以在某个数字 a 和 b 之间的连续范围内具有多个值。

![](img/4a2f043e93bf301e888d5f204f4a53ad_206_0.png)

**图 7.2：** 均匀分布。

### 高斯分布

正态分布或高斯分布由其均值和标准差定义。数据值分布在均值周围，标准差控制着分布的离散程度。高斯分布的大部分数据值集中在均值或中心值附近。标准差值越小，表示数据越集中，反之亦然。

![](img/4a2f043e93bf301e888d5f204f4a53ad_206_1.png)

**图 7.3：** 高斯分布。

在图7.3中，显示了一个以MEAN为中心的正态分布或高斯分布。请注意，正态分布数据的68.3%的样本位于均值两侧1个标准差（-1SD到+1SD）的范围内。

### 泊松分布

泊松分布与正态分布相似，但具有一定的*偏度*。泊松分布与正态分布一样，在所有方向上相对均匀地扩散；然而，随着偏度值的增加，扩散变得不均匀。

![](img/4a2f043e93bf301e888d5f204f4a53ad_207_0.png)

**图 7.4：** 具有不同均值的泊松分布。

均值较低的泊松分布具有高度偏斜性。数据的尾部向右延伸。然而，如果均值较大，分布会扩散开来，趋于更加对称，并变得更像高斯分布。

## 7.4. 机器学习基本术语

机器学习的专业领域可以细分为三个主要类别：

1.  监督学习，
2.  无监督学习，和
3.  强化学习。

![](img/4a2f043e93bf301e888d5f204f4a53ad_280_0.png)

**图 7.5：** 机器学习的三种主要类型。

这些类别的示例如图7.5所示。我们将在以下章节中讨论监督学习和无监督学习算法。

### 7.4.1. 监督学习与无监督学习

**监督学习**是机器学习的一种类型，我们使用具有标记输出的数据。例如，在USA_Housing数据集中，我们被提供了房屋价格。此外，在Iris数据集中，三个不同物种的名称作为标签提供给我们，对应于每个数据观测值。当我们在机器学习模型中使用这些标签时，我们处理的就是监督学习问题。监督学习算法主要有两种类型：分类和回归。如果输出标签具有连续的范围当输出为连续值时，这是一个回归问题（如房价预测）。另一方面，当输出为离散值时，这是一个分类问题（如鸢尾花物种分类）。

**无监督学习**是机器学习的一种类型，我们拥有数据但没有任何输出标签。这里的目标是识别数据中有意义的模式。为此，机器学习算法从无标签数据集中学习。因此，模型没有线索来对数据进行分类，必须自行推断出分类规则。

例如，如果我们得到一些植物叶子但不知道植物名称，我们就不知道输出标签。在这种情况下，所采用的机器学习算法应该能够区分不同类型的叶子，即使我们没有提供标签来区分一种类型的样本与另一种类型。

无监督学习的两个主要任务是聚类和降维。前者根据输入特征对数据进行分组，而后者则减少数据维度，仅保留最显著的特征。

**强化学习（RL）**是机器学习的第三个主要分支，与其他两种类型不同。在强化学习中，我们不收集带标签的示例数据。强化学习的主要目标是在一系列步骤中最大化某种奖励。想象一下，我们要设计一个下棋的计算机游戏。在这种情况下，系统的输出是一系列动作。单个动作可能并不重要。重要的是策略（或动作序列）以达到目标，即赢得比赛。这种策略的学习就是强化学习的主要任务。

我们不会深入探讨强化学习的细节，因为它超出了本书的范围。然而，我们将在本章后续部分详细讨论监督学习和无监督学习。

### 7.4.2. 训练数据和测试数据

**模型**是用于描述数据集的数学描述或公式。为了建模数据集，我们通常将数据集分为训练集和测试集。前者用于构建机器学习模型，后者用于验证构建的模型。训练集中的数据点不包含在测试集中，反之亦然。

在机器学习中，我们试图泛化构建模型的预测能力。为了测试模型的泛化能力，我们从数据集中选择未用于创建模型的数据。这些被排除的数据称为测试集。因此，我们使用训练数据来学习或拟合模型，使用测试数据来评估其性能。

![](img/4a2f043e93bf301e888d5f204f4a53ad_210_0.png)

**图 7.6：** 数据集划分为训练集和测试集。

划分比例通常是将大约70%的数据留作训练集，30%留作测试集。然而，这种划分取决于手头的任务和所使用的数据集。

例如，如果我们用50%的数据训练模型，用剩余的50%进行测试，其性能将不同于用70%的数据训练，用剩余的30%进行测试。根据经验，在机器学习中，用于训练的数据集越大，训练出的模型及其泛化能力就越好。

### 7.4.3. 交叉验证

通常，我们将数据集分为训练数据集和测试数据集。有时，我们会保留测试集，并从训练集中选择一定比例的数据来训练模型，然后使用训练集的剩余部分来验证模型。这部分保留的训练集称为**验证集**。模型在从训练集中随机生成的不同集合上进行迭代训练和验证。当我们迭代执行此过程时，通常称为**交叉验证（CV）**。我们将在第7.8节详细解释交叉验证，该节讨论了评估训练好的机器学习模型的方法。

### 7.4.4. 误差、损失函数和代价函数

为了确定机器学习模型在给定数据集上的性能，我们需要一种方法来衡量它预测观测数据的准确性。因此，我们必须量化给定观测值的预测响应与该观测值的真实标签之间的差异。在有标签数据的监督学习中，一个常用的代价函数是均方误差（MSE），其公式为

$$\text{MSE} = \frac{1}{n} \sum_{n} (f(x) - y)^2$$

其中 $n$、$f(x)$ 和 $y$ 分别表示观测数量、假设的模型（可能是线性模型）以及数据点的真实标签。

损失函数和代价函数这两个术语都基于模型与真实标签之间的差异或误差。这两个术语可以互换使用；然而，损失函数是针对单个数据点定义的，而代价函数是所有损失函数的平均值。因此，MSE是一个代价函数，而项 $(f(x) - y)^2$ 可以被视为一个损失函数。

通常，我们定义一个合适的损失函数，并根据定义的损失函数构建一个代价函数。模型的训练目标是使代价函数最小化。换句话说，训练样本的所有标签与我们训练好的模型的预测之间的差异应该最小。在图7.7中，显示了一对数据点（X,Y）。我们假设一个线性模型。数据点与模型之间的误差显示为垂直线。

图中还显示了一条穿过给定数据点的直线，代表线性模型。选择该模型是为了使所有数据点与模型之间的平均误差最小，即代价函数最小。

![](img/4a2f043e93bf301e888d5f204f4a53ad_213_0.png)

**图 7.7：** 数据点对（X,Y）以彩色点显示。模型被假设为一条近似数据点的直线。

### 7.4.5. 学习模型的参数

一旦我们假设了一个模型，下一个重要任务就是找到它的参数。给定数据集中的许多特征与目标变量近似存在线性关系。在这种情况下，可以安全地假设要学习的模型是线性模型。

如果我们只有一个输入变量，线性模型可以用直线方程来数学描述。

$$f(x) = mx + c$$

参数 $m$ 是直线的斜率，参数 $c$ 是在垂直轴上的截距。必须学习线性模型的这两个参数，以找到穿过数据点的最优直线，使得直线与数据点之间的误差最小。

即使我们有多个输入特征 $x_1, x_2, x_3, ...$，并且它们都与目标变量 $y$ 存在线性关系，仍然可以使用线性模型。

$$f(x) = m_1x_1 + m_2x_2 + m_3x_3 + \cdots + c.$$

在这种情况下，需要学习的参数是 $c, m_1, m_2, m_3 ...$。由于存在多个特征，这是一个多变量参数学习问题。

### 7.4.6. 特征选择和提取

特征选择的过程是从数据集中移除不必要的特征。在上一章中，我们看到了一种基于特征间相关性来选择相关特征的方法。有时会使用基于高级机器学习的方法进行特征选择。

机器学习算法的成功取决于许多因素，例如选择合适的模型和一组良好的特征来训练模型。获取良好特征的过程称为特征工程，它包括特征选择和特征提取与转换。

**特征选择：** 选择最相关和最有用的特征来训练模型。

**特征提取与转换：** 组合现有特征以产生更好的特征。在这种情况下，降维算法会有所帮助，这将在本章后面讨论。

### 7.4.7. 欠拟合与过拟合

模型欠拟合和过拟合是机器学习算法性能不佳的主要原因之一。一个优秀的机器学习模型的主要目标是从训练数据中泛化，以便对未见过的测试数据进行预测。

术语*泛化*指的是模型在训练/学习时未使用的样本上表现良好的能力。

如果模型过于简单，无法捕捉数据的真实趋势，我们称该模型欠拟合了数据。另一方面，如果模型过于复杂，以至于它捕捉到了数据中的噪声以及实际趋势，那么该模型就过拟合了数据。

![](img/4a2f043e93bf301e888d5f204f4a53ad_215_0.png)

图7.8展示了模型欠拟合和过拟合的示例，以及一个最优模型。图7.8(a)中显示的欠拟合模型（一条直线）过于简单，无法捕捉数据的真实趋势。最优模型比欠拟合模型更复杂，能够解释输入特征x和输出变量y之间的关系。然而，如图7.8(c)所示的过拟合模型则过于复杂，无法正确解释数据的潜在趋势。该模型捕捉到了数据中存在的噪声。因此，欠拟合和过拟合模型都无法在测试数据上很好地泛化。

## 7.5. 监督学习：回归

如本章前面所述，监督学习主要有两种类型：分类和回归。如果输出标签具有连续的值范围，则这是一个回归问题（例如房价问题）。

如果假设输入特征和输出目标变量之间的关系是线性的，则回归是线性的。否则，就是非线性的。这里，我们讨论比非线性回归更普遍的线性回归。

线性回归模型的主要目标是确定一个或多个独立输入特征与一个依赖于输入特征的连续目标变量之间的关系。当只有一个特征时，称为*单变量*或简单线性回归，而多个输入特征的情况则称为*多元*线性回归。以下方程表示线性回归模型：

$$f(x) = \theta_1 x_1 + \theta_2 x_2 + \theta_3 x_3 + \dots + \theta_0,$$

其中$f(x)$是预测值，$\theta_0$是偏置项，$[\theta_1 \theta_2 \theta_3 \dots]$是模型参数，$[x_1 x_2 x_3 \dots]$是特征。该回归模型可以紧凑地表示为

$$f(x) = \theta^T \mathbf{x}$$

其中$\theta^T=[\theta_1 \theta_2 \theta_3 ...]$是包含模型所有参数的向量，$x = [x_1 x_2 x_3 ...]$是特征向量。如果我们有多个输入特征，如上述模型所示，直线的概念就扩展到了两个以上的维度。两个以上维度的直线被称为平面或超平面。

要在Python中实现线性回归，我们首先导入库和包。

```python
# Importing the required libraries.
import numpy as np
import matplotlib.pyplot as plt
import sklearn as sk
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
```

为了生成和准备线性回归的数据，我们输入以下Python脚本：

```python
# Generate random data of 100 samples
x = np.random.rand(100, 1)
# Randomly generated samples are shifted to have a mean of 5 and a standard deviation of -3.
y = - 3 * x + 5 + np.random.rand(100, 1)
```

我们初始化线性回归模型，并通过指定输入和输出变量来使用它进行训练，如下所示。

```python
# Linear regression model initialization
regress_model = LinearRegression()

# Fit the data (train the model)
regress_model.fit(x, y)
```

为了从输入x预测输出值，并评估训练模型的性能，我们使用以下Python命令。

```python
# Predict output values from the input x.
y_predicted = regress_model.predict(x)

# Model evaluation by calculating root mean squared error
rmse = np.sqrt(mean_squared_error(y, y_predicted))
```

以下代码部分显示结果，例如学习到的参数。它还绘制了学习到的模型。

```python
# Printing values of the learned model
print('Slope:' ,regress_model.coef_)
print('Intercept:', regress_model.intercept_)
print('Root mean squared error: ', rmse)
# plotting data points
plt.scatter(x, y, color='r'), plt.xlabel('x'), plt.ylabel('y')
# plotting predicted values
plt.plot(x, y_predicted, color='b'), plt.show()
```

输出：
```
Slope: [[-3.10115181]]
Intercept: [5.54571968]
Root mean squared error:  0.2684135372229655
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_218_0.png)

回归模型**regress_model**具有**coef_**和**intercept_**属性，分别对应斜率和截距。只需在Jupyter Notebook中输入“**regress_model?**”即可找到这些属性以及关于我们模型的相关帮助。

上述图中的红点表示数据点，而蓝线表示通过对给定数据应用回归得到的线性模型。

评估回归问题性能的常用指标是均方误差（MSE）、均方根误差（RMSE）和平均绝对误差（MAE）。我们也计算了模型的均方根误差（RMSE），对于生成的数据点，其值为0.2684。

**优点和适用性：** 线性回归易于实现且训练效率高。当输入特征和输出变量之间的实际关系是线性的时，它表现良好。在上述应用线性回归的例子中，输入和输出变量之间的关系几乎是线性的。因此，我们得到了一个较小的MSE值。

**局限性：** 线性回归的主要局限性在于假设了因变量和自变量之间的线性关系。在现实世界中，特征可能与输出变量不是线性相关的。在这种情况下，我们必须使用非线性回归来建模我们的数据集。当数据中存在异常值时，线性回归表现不佳。在应用线性回归之前，应从数据集中移除异常值。

## 7.6. 监督学习：分类

除了回归，第二常见的监督学习问题是分类，它适用于输出标签具有一组离散值的情况。植物物种预测、垃圾邮件检测、人脸识别和人类情绪识别是分类问题的经典例子，其中我们有一小组类别或离散标签需要预测。下面描述常用的分类算法。

### 7.6.1. 逻辑回归

逻辑回归，与其名称相反，是一种分类方法。它是一种**线性分类器**，与**线性回归**有相似之处。这种分类方法使用逻辑函数或sigmoid函数，其表达式为

$$f(x) = \frac{1}{1 + e^{-x}}$$

图7.9中给出的sigmoid函数图显示其值在0和1之间变化。sigmoid函数在其大部分定义域内，其值接近0或1。这一事实使其非常适合应用于分类方法。它用于二元或两类分类问题。然而，它也可以应用于多类问题。

![](img/4a2f043e93bf301e888d5f204f4a53ad_220_0.png)

**图7.9：** 一个在0和1之间变化的sigmoid函数。

基于逻辑回归的输出变量分类速度快，且结果易于解释。

要在Python中实现逻辑回归，我们首先导入库和包。

```python
import matplotlib.pyplot as plt
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix
```

我们可以编写以下脚本来生成分类数据。

```python
x = np.arange(10).reshape(-1, 1)
y = np.array([0, 0, 0, 0, 1, 1, 1, 1, 1, 1])
```

我们初始化逻辑回归模型，并通过指定输入和输出变量来使用它进行训练，如下所示。

```python
model = LogisticRegression(solver='liblinear', random_state=0)
model.fit(x, y)
```

输出：
```
LogisticRegression(C=1.0, class_weight=None, dual=False, fit_intercept=True,
                   intercept_scaling=1, l1_ratio=None, max_iter=100,
                   multi_class='auto', n_jobs=None, penalty='l2',
                   random_state=0, solver='liblinear', tol=0.0001,
                   verbose=0, warm_start=False)
```

输出显示了逻辑回归模型的详细信息。例如，求解器*liblinear*用于解决大规模线性分类问题，参数*max_iter*表示算法最多进行100次迭代来求解模型参数。

要打印模型的各种属性，我们可以编写以下脚本。

### 7.6.1. 逻辑回归

1.  `attribute.classes_` 属性表示 `y` 所取的不同值的数组。
2.  `print(model.classes_)`
3.  `print(model.intercept_)`
4.  `print(model.coef_)`
5.  `print(model.predict(x))`
6.  `print(model.score(x, y))`
7.  `print(classification_report(y, model.predict(x)))`

输出：
[0 1]
[-1.04608067]
[[0.51491375]]
[0 0 0 1 1 1 1 1 1 1]
0.9

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 1.00 | 0.75 | 0.86 | 4 |
| 1 | 0.86 | 1.00 | 0.92 | 6 |
| accuracy | | 0.90 | | 10 |
| macro avg | 0.93 | 0.88 | 0.89 | 10 |
| weighted avg | 0.91 | 0.90 | 0.90 | 10 |

我们使用了 `sklearn.metrics` 中的 `classification_report` 来获取逻辑回归模型性能的详细信息。我们将在第 8 章讨论这些细节。

为了可视化输出，我们绘制了混淆矩阵，该矩阵总结了模型对不同类别观测值进行分类的性能。

```python
from sklearn import metrics

cm = metrics.confusion_matrix(y, model.predict(x))

plt.figure(figsize=(9,9))
sns.heatmap(cm, annot=True, fmt=".3f", linewidths=.5,
            square = True, cmap = 'YlGnBu');
plt.ylabel('Actual label');
plt.xlabel('Predicted label');
all_sample_title = 'Accuracy Score: {0}'.format(score)
plt.title(all_sample_title, size = 15);
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_223_0.png)

混淆矩阵对角线上的条目表示正确的预测。例如，在上面的输出中，逻辑回归模型正确预测了 3 个类别为 0 的样本和 6 个类别为 1 的样本。然而，混淆矩阵右上角显示的一个类别为 0 的样本，被模型错误地预测为类别为 1 的样本。

**优点与适用性：** 逻辑回归易于实现和解释。它用于预测因变量输出为分类变量而非连续变量的情况。由于逻辑回归基于线性回归，它在类别之间生成一个线性边界。因此，当类别线性可分时，它表现良好。由于逻辑回归快速且易于实现，它通常被用作基准模型。

逻辑函数的输出在 0 和 1 之间变化。因此，逻辑回归模型的输出可以被视为一个概率，这为我们提供了对预测类别的置信度。

**局限性：** 逻辑回归模型的主要局限性是假设类别是线性可分的。当类别不是线性可分时，它的表现不佳。可以在逻辑函数的指数中使用非线性函数来应对此情况。

逻辑回归要求特征之间相互独立。当两个或多个特征高度相关时，它的表现不佳。本章后面讨论的降维技术可用于移除/转换相关特征，以获得独立特征。

### 7.6.2. 最近邻分类

最近邻（NN）分类是一种非参数且学习速度较慢的算法。由于它对底层数据不做任何假设，因此是一种非参数方法。

模型的结构直接从数据集中确定。这对于那些不遵循简单假设的真实世界数据集很有帮助。它的学习速度较慢，因为它在创建模型时不需要任何训练数据点。它在测试阶段使用所有训练数据。这使得测试阶段变慢且消耗内存。

该分类器家族中最常用的算法称为 k-最近邻（KNN），其中 K 表示用于分类要考虑的最近邻的数量。K 通常取一个小的奇数。

例如，在图 7.10 给出的二分类问题中，我们想要预测带有问号 ? 的测试点的标签。如果我们取 K = 1，我们必须找到一个最接近此测试点的训练样本。为了进行分类，我们将这个最近点的标签分配给测试点。

![](img/4a2f043e93bf301e888d5f204f4a53ad_225_0.png)

**图 7.10：** 二分类问题中 K=1 的 KNN。

对于任何其他任意 K 值，我们找到最接近测试点的 K 个点，然后通过其 K 个邻居的多数投票来分类测试点。K 个最近点中的每个训练点都为其类别投票。邻域中得票最多的类别被作为测试点的预测类别。为了找到最接近或与测试点相似的点，我们计算点之间的距离。通过 KNN 对测试点进行分类的步骤如下：

-   计算距离
-   找到最近的邻居
-   对标签进行投票

要在 Python 中实现 KNN 分类器，我们首先导入库和包。

```python
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn import metrics
```

我们使用以下脚本加载数字数据集并将其拆分为测试集和训练集。

```python
digits = load_digits()
# 使用训练集训练模型
x_train, x_test, y_train, y_test = train_test_split(digits.data, digits.target, test_size=0.25)
```

请注意，我们将数据集按 75:25 的比例拆分为训练集和测试集。我们通过指定训练集的输入和输出变量来使用 KNN 模型进行训练，如下所示。

```python
model = KNeighborsClassifier(n_neighbors=3)
model.fit(x_train, y_train)
```

为了从测试输入 `x_test` 预测输出值，并评估训练模型的性能，我们使用以下 Python 命令。

```python
# 预测输出
cm = metrics.confusion_matrix(y_test, model.predict(x_test))
score = model.score(x_test, y_test)
```

以下代码部分使用混淆矩阵显示结果。

```python
plt.figure(figsize=(9,9))
sns.heatmap(cm, annot=True, fmt=".3f", linewidths=.5, square = True, cmap = 'YlGnBu')
plt.ylabel('Actual label');
plt.xlabel('Predicted label');
all_sample_title = 'Accuracy Score: {0}'.format(score)
plt.title(all_sample_title, size = 15);
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_227_0.png)

预测标签和实际标签分别显示在混淆矩阵的 x 轴和 y 轴上。混淆矩阵对角线上的条目代表正确的分类结果。可以观察到，大多数数字被模型正确分类。然而，偶尔的错误分类结果显示在矩阵的非对角线条目上。模型的输出显示准确率为 98.67%。

**优点与适用性：** 最近邻分类非常容易实现，只需指定邻居的值和一个合适的距离函数，例如欧几里得距离。

最近邻分类器在训练期间不学习任何东西。这被称为基于实例的学习。使用最近邻进行分类是通过存储整个训练数据集来完成的。这使得最近邻分类器比逻辑回归和其他分类模型快得多。由于在进行预测之前不需要训练，因此可以轻松地将新数据添加到算法中，而不会影响其准确性。

**局限性：** 它在测试阶段非常慢；因此，它不适合大型数据集，因为计算测试点与每个训练点之间的距离对于大型数据集需要大量时间。

此外，基于最近邻的算法对噪声、异常值和缺失特征值敏感。在将此类算法应用于我们的数据集之前，我们必须移除异常值并填补缺失值。

### 7.6.3. 朴素贝叶斯分类

朴素贝叶斯是最基本的分类算法之一。它基于贝叶斯概率定理。朴素贝叶斯分类器使用的一个基本假设是特征的独立性。这个假设被认为是朴素的，它简化了计算。在概率方面，这个假设被称为类条件独立性。

为了理解贝叶斯定理，我们描述条件概率，它被定义为基于先前事件发生而发生某一事件的可能性。条件概率通过将先前事件的概率乘以条件事件的更新概率来计算。例如，让我们定义事件 A 和 B：

-   **事件 A：** 外面在下雨，假设今天下雨的概率为 0.4（40%）。事件 A 的概率为 P(A) = 0.4。
-   **事件 B：** 一个人需要外出，假设其概率为 P(B) = 0.3（30%）。

**联合概率：** 假设两个事件同时发生的概率为 0.2 或 20%。它被写为 P(A and B) 或 P(A∩B)，被称为 A 和 B 的联合概率。符号 ∩ 表示事件的交集。

**条件概率：** 现在，我们想知道在给定这个人已经外出的情况下，下雨的概率或可能性。给定这个人外出，下雨的条件概率 P(A|B) 可以表示为：

$P(A|B) = P(A∩B)/P(B) = 0.2/0.3 = 0.66= 66.6\%.$

除了 P(A|B)，还有另一个与事件相关的条件概率：给定 A 发生，事件 B 发生的概率已经发生，P(B|A)。**贝叶斯定理**将一个条件概率转换为另一个条件概率。其公式为

P(B|A)= (P(A|B) P(B))/(P(A))
= (0.66)(0.3)/0.4 = 0.495 = 49.5%。

从这个例子可以明显看出，通常情况下，P(A|B) 不等于 P(B|A)。

与贝叶斯定理相关的一些术语如下。

- P(B)：假设 B 为真的概率，与数据无关。这被称为 B 的**先验**概率或无条件概率。
- P(A)：数据的概率，与假设无关。这被称为**证据**。
- P(B|A)：给定数据 A 时假设 B 为真的概率。这被称为**后验**概率。通常，我们感兴趣的是求出这个概率。
- P(A|B)：给定假设 B 为真时数据 A 的概率。这被称为数据 A 在假设 B 条件下的**似然**。

![](img/4a2f043e93bf301e888d5f204f4a53ad_230_0.png)

**图 7.11：** 联合概率和条件概率的解释。

要在 Python 中实现朴素贝叶斯算法，我们可以编写以下脚本。

```
#Import Gaussian Naive Bayes model
from sklearn.naive_bayes import GaussianNB
from sklearn import preprocessing
```

假设我们想根据天气状况和温度读数来预测是否应该进行户外活动。天气和温度成为我们的特征，而是否进行活动的决定则成为目标变量或输出。我们如下分配特征和标签变量。

```
Weather=['Sunny','Sunny','Overcast','Rainy','Rainy','Rainy',
         'Overcast','Sunny','Sunny','Rainy','Sunny','Overcast',
         'Overcast','Rainy']

temp=['Hot','Hot','Hot','Mild','Cool','Cool','Cool','Mild',
      'Cool','Mild','Mild','Mild','Hot','Mild']

play=['No','No','Yes','Yes','Yes','No','Yes','No','Yes','Yes',
      'Yes','Yes','Yes','No']
```

由于天气和温度以字符串形式给出，很难在字符串上训练我们的模型。我们将特征和目标变量转换为数值数据，如下所示。

```
#creating label Encoder
le = preprocessing.LabelEncoder()

# Converting string labels into numbers.
weather_encoded=le.fit_transform(weather)
print ("Weather:",weather_encoded)

# Encode temp and play columns to convert string labels into numbers
temp_encoded=le.fit_transform(temp)
label=le.fit_transform(play)
print ("Temp:",temp_encoded)
print ("Play:",label)
```

```
#Combining features weather and temp in a single variable (list of tuples).
features=np.column_stack((weather_encoded,temp_encoded))
print ("Combined feature:",features)

Output:
Weather: [2 2 0 1 1 1 0 2 2 1 2 0 0 1]
Temp: [1 1 1 2 0 0 0 2 0 2 2 2 1 2]
Play: [0 0 1 1 1 0 1 0 1 1 1 1 1 0]
Combined feature: [[2 1]
 [2 1]
 [0 1]
 [1 2]
 [1 0]
 [1 0]
 [0 0]
 [2 2]
 [2 0]
 [1 2]
 [2 2]
 [0 2]
 [0 1]
 [1 2]]
```

我们使用标签编码方法 **preprocessing.LabelEncoder()** 将字符串特征值和输出标签转换为整数。函数 **fit_transform (weather)** 将天气状况的字符串标签转换为数字。

我们通过以下步骤使用朴素贝叶斯分类器生成模型：

1. 创建朴素贝叶斯分类器
2. 在分类器上拟合数据集
3. 执行预测。

```
#Create a Gaussian Classifier
model = GaussianNB()
# Train the model using the training sets
model.fit(features,label)
#Predict Output for input 0:Overcast, 2:Mild
predicted= model.predict([[0,2]])
print ("Predicted Value:", predicted)

Output:
Predicted Value: [1]
```

为了预测一个测试点，我们使用了 predict () 函数。

**优点和适用性：** 朴素贝叶斯算法易于实现和解释。当输入特征彼此独立时，它比其他类似模型表现更好。少量的训练数据就足以让该模型估计测试数据。

**局限性：** 朴素贝叶斯的主要局限性在于其假设自变量之间相互独立。如果特征是相关的，则不能应用此算法。在应用朴素贝叶斯分类器之前，可以使用降维技术将特征转换为一组独立的特征。

> **延伸阅读**
关于最近邻和 K-means 的延伸阅读可以在以下网址找到：
https://www.datacamp.com/community/tutorials/naive-bayes-scikit-learn
https://www.datacamp.com/community/tutorials/k-nearest-neighbor-classification-scikit-learn

### 7.6.4. 决策树

决策树类似于流程图，其中节点代表特征，分支代表决策规则，每个叶节点代表将这些规则应用于这些特征的结果或输出。在决策树中，最顶层的节点被称为根节点或父节点。

决策树中的学习是通过在每个内部节点上基于特征值进行划分来完成的。将树可视化为流程图模仿了人类思维。因此，决策树易于理解和解释。从根到叶的路径代表分类规则。决策树主要用于分类；然而，它们也可以用于回归。

![](img/4a2f043e93bf301e888d5f204f4a53ad_234_0.png)

**图 7.12：** 显示决策节点和叶节点的决策树。

决策树通过一组 if-then-else 规则从数据中学习。决策树是一种非参数方法，不依赖于概率分布的假设。任何决策树算法背后的基本点如下：

- 在每个节点使用某种特征选择度量来选择最佳特征，以分割数据中给出的观测值。最佳特征是能最好地分离给定数据的特征。
- 该特征成为一个决策节点，我们在此节点将数据集分解为更小的子集。
- 通过为每个子节点递归地重复此过程来开始构建树，直到没有剩余的特征或没有更多的观测值。

假设我们想在特定的一天打网球。我们如何决定是否打球？我们检查天气是热还是冷，检查风速和湿度。我们考虑所有这些因素来决定是否打球。

我们收集几天的温度、风速和湿度数据，并制作一个类似于图 7.13 所示的决策树。从根到叶节点的所有可能路径代表一组规则，这些规则导致打或不打网球的最终决定。

![](img/4a2f043e93bf301e888d5f204f4a53ad_236_0.png)

**图 7.13：** 打网球或不打网球的决策树。

例如，考虑从根节点 Weather 一直向下到 No 的最左边路径。此路径中的决策规则表明，如果天气是晴天且湿度高，我们就不应该打球。

要在 Python 中实现用于分类的决策树算法，我们可以编写以下脚本。

```
# code for decision tree based classification
from sklearn import datasets
#Loading the iris data
iris_data = datasets.load_iris()
print('Classes to predict: ', iris_data.target_names)

Output:
Classes to predict:  ['setosa' 'versicolor' 'virginica']
```

我们如下提取数据属性和目标/类别标签。

```
X = iris_data.data
y = iris_data.target

print('Number of examples in the data:', X.shape[0])

Output:
Number of examples in the data: 150
```

我们使用 train_test_split 将数据集分为测试集和训练集。

```
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state = 47, test_size = 0.25)
```

接下来，我们从 sklearn 库导入决策树分类器，并使用它来训练模型。

```
from sklearn.tree import DecisionTreeClassifier
clf = DecisionTreeClassifier(criterion = 'entropy')

#Training the decision tree classifier.
clf.fit(X_train, y_train)
Output:
DecisionTreeClassifier(ccp_alpha=0.0, class_weight=None, criterion='entropy',max_depth=None, max_features=None, max_leaf_nodes=None,min_impurity_decrease=0.0, min_impurity_split=None,min_samples_leaf=1, min_samples_split=2, min_weight_fraction_leaf=0.0, presort='deprecated',random_state=None, splitter='best')
```

我们使用训练好的模型来预测输出标签并评估模型的性能。

```
# Predicting labels on the test set.
y_pred = clf.predict(X_test)

# Importing the accuracy metric
from sklearn.metrics import accuracy_score

# Printing the accuracy score
print('Accuracy Score on train data: ', accuracy_score(y_true=y_train, y_pred=clf.predict(X_train)))
print('Accuracy Score on test data: ', accuracy_score(y_true=y_test, y_pred=y_pred))
Output:
Accuracy Score on train data: 1.0
Accuracy Score on test data: 0.9473684210526315
```

输出结果表明模型在训练数据上的表现达到100%。然而，其预测测试点的泛化能力下降至约95%。这一准确率通常被认为是可接受的，因为模型能很好地泛化到未见过的样本。

**集成方法：** 决策树的预测能力可以通过在略有不同的训练数据版本上生长多棵树来增强。由此产生的方法类别被称为集成方法。为了预测特定测试样本的输出或类别，模型中存在的每棵生长树都会进行投票。获得多数票的类别胜出，测试样本即被分配到该类别。

**优势与适用性：** 决策树模型直观且易于解释，因为它们基于if-else条件。这些算法不需要太多数据预处理，因为它们不对数据分布做任何假设。这一特性使得它们在识别数据集中的隐藏模式时非常有用。决策树不需要对数据集进行归一化和缩放。这些算法只需要少量的训练数据即可估计测试数据。

**局限性：** 数据集中的微小变化可能导致决策树的结构发生显著变化，从而引起不稳定性。决策树的训练时间通常高于相对简单的模型，如逻辑回归和朴素贝叶斯¹。

## 7.7. 无监督学习

无监督学习是机器学习技术的一个类别，用于在给定数据中发现模式。在这些技术中，输入数据没有标签，即输入变量或特征没有提供相应的输出标签。基于无监督学习的算法旨在发现数据内部的模式和结构。

图7.14描绘了监督学习和无监督学习之间的区别。在监督学习中，二维数据点连同它们所属的类别（红色和蓝色）一起绘制。学习的目标是找到最佳分隔符，例如这两个类别之间的一条线。然而，在无监督学习中，绘制的是相同的二维数据点，但它们没有任何关联的标签。无监督算法的目标是基于数据点之间的相似性来发现数据中存在的模式。在此示例中，检测到了两个不同的簇，显示为圆圈。

![](img/4a2f043e93bf301e888d5f204f4a53ad_239_0.png)

无监督学习主要有两种类型：

- 聚类（数据分组），以及
- 降维。

我们将在以下章节中详细介绍这两种类型。

### 7.7.1. 聚类

聚类的目标是根据相似性将给定数据划分或分组为若干类别。假设我们给定的数据集中只有两个特征。数据的标签未提供给我们。我们绘制这些数据，其外观如图7.15所示。图7.15左侧显示了没有标签的数据，右侧则展示了基于数据点之间相似性进行聚类后的数据。

为了测试无监督学习算法（如聚类），我们提供一个待预测的输入。学习或训练好的模型会将测试输入与每个簇进行核对。输入的测试观测值被分配到与其最相似的簇。

![](img/4a2f043e93bf301e888d5f204f4a53ad_240_0.png)

在下一节中，我们将详细介绍K均值聚类，这是最广泛使用的聚类算法之一。

#### § K均值聚类

K均值聚类是最流行的聚类算法。它是一种迭代算法，旨在每次迭代中为每个观测值找到最佳簇。K均值算法遵循的基本过程如下。

- 首先，我们选择所需的簇数K值，并将此数字K作为参数输入算法。
- 其次，K个输入数据点被随机分配到K个簇中。这K个点成为簇的质心或中心点。
- 第三，计算每个数据点到所有K个质心的距离。每个数据点被分配到其质心最近的簇。
- 第四，由于数据点被重新分配到簇中，因此需要重新计算所有簇的质心。

为了实现K均值算法，我们从Scikit-Learn库导入K均值模型，拟合特征，并在测试点上进行预测。

```
# K Means Clustering
# Importing required datasets and modules
from sklearn.cluster import KMeans
from sklearn.metrics import accuracy_score

iris_data = pd.read_csv(r'I:/Data science books/Data science datasets and notebooks/iris_data.csv')
iris_data.head()
Output:
```

| Id | SepalLengthCm | SepalWidthCm | PetalLengthCm | PetalWidthCm | Species |
|---|---|---|---|---|---|
| 0 | 1 | 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 1 | 2 | 4.9 | 3.0 | 1.4 | 0.2 | Iris-setosa |
| 2 | 3 | 4.7 | 3.2 | 1.3 | 0.2 | Iris-setosa |
| 3 | 4 | 4.6 | 3.1 | 1.5 | 0.2 | Iris-setosa |
| 4 | 5 | 5.0 | 3.6 | 1.4 | 0.2 | Iris-setosa |

为了找到用于分类的最佳簇数，我们在鸢尾花数据集上实现了一种广泛使用的技术，称为肘部法则。

```
from sklearn.cluster import KMeans

# WCSS = Within Cluster Sum of Squares
WCSS = []

# Getting length and width of the input features
# iloc indexer for a Dataframe is used for integer
# location-based selection of data
x = iris_data.iloc[:, [1, 2, 3, 4]].values

# Trying different number of clusters and recording WCSS
# or inertia of clustering
for i in range(1, 6):
    kmeans = KMeans(n_clusters = i)
    kmeans.fit(x)
    WCSS.append(kmeans.inertia_)
```

接下来，我们将簇内平方和（WCSS）与簇数的关系绘制在线图上，使我们能够观察到图表的“肘部”。

```
plt.plot(range(1, 6), WCSS)
plt.title('The elbow method')
plt.xlabel('Number of clusters')
plt.ylabel('WCSS') #within cluster sum of squares
plt.show()
```

Output:

![](img/4a2f043e93bf301e888d5f204f4a53ad_243_0.png)

上图展示了“肘部法则”，它为我们提供了图表上肘部出现的最佳簇数。这是WCSS不再随簇数增加而显著减少的点。从图中可以明显看出，最佳簇数为三，这证实了鸢尾花数据集中实际的物种/类别数量。在通过肘部法则获得最佳簇数后，我们可以将K均值聚类算法应用于鸢尾花数据集。

```
# Creating and applying kmeans classifier to the dataset

kmeans = KMeans(n_clusters = 3, init = ‘k-means++’, max_iter = 300, n_init = 10, random_state = 0)
y_kmeans = kmeans.fit_predict(x)

#Visualising the clusters 2 and 3, PetalLengthCm vs PetalWidthCm

plt.scatter(x[y_kmeans == 0, 2], x[y_kmeans == 0, 3],
   s = 30, c = ‘red’, label = ‘Iris-first’)

plt.scatter(x[y_kmeans == 1, 2], x[y_kmeans == 1, 3],
    s = 30, c = ‘green’, label = ‘Iris-second’)

plt.scatter(x[y_kmeans == 2, 2], x[y_kmeans == 2, 3],
    s = 30, c = ‘blue’, label = ‘Iris-third’)

#Plotting the centroids of the clusters
plt.scatter(kmeans.cluster_centers_[:, 2], kmeans.cluster_centers_[:,3], s = 30, c = ‘yellow’,
label = ‘Centroids’)
plt.xlabel(‘Petal length (cm)’)
plt.ylabel(‘Petal width (cm)’)
plt.title(‘Iris dataset: Petal length vs Petal width’)
plt.legend()
plt.show()
```

Output:

![](img/4a2f043e93bf301e888d5f204f4a53ad_245_0.png)

可以观察到，K均值算法创建了三个簇。当我们绘制花瓣长度与花瓣宽度的关系图时，其中一个我们任意命名为**Iris-second**的簇与**Iris-first**和**Iris-third**是线性可分的。由于我们仅使用特征而没有输出标签，我们尚不知道鸢尾花物种的标签。

为了直观评估K均值的聚类能力，我们使用给定的标签，为数据集的所有三个类别绘制了花瓣长度与花瓣宽度的散点图。

```
# Selecting all 3 classes
setosa_selection = iris_data.Species == 'Iris-setosa'
versicolor_selection = iris_data.Species == 'Iris-versicolor'
virginica_selection = iris_data.Species == 'Iris-virginica'

# Getting examples of all 3 classes
setosa_examples= iris_data[setosa_selection]
```

### 7.7.2. 降维

*降维*技术旨在减少给定数据集中的维度数量。在数据科学中，维度对应于特征变量的数量。我们拥有的重要且独特的特征越少，训练和测试机器学习模型所需的计算量就越少。将降维技术应用于数据集的主要好处包括以下几点。

- 当维度数量减少时，存储数据所需的计算机内存也会减少。
- 在更少的维度上进行计算，可以实现更快的训练和测试。
- 在高维空间中可视化数据非常困难；因此，将维度减少到仅2D或3D，使我们能够绘制并观察数据模式。

降维方法通过关注特征之间的依赖性和相关性来移除冗余特征。例如，如果我们有两个变量：*在跑步机上花费的时间（分钟）*和*消耗的卡路里*。这两个变量高度相关，因为我们在跑步机上花费的时间越多，消耗的卡路里就越多。因此，没有必要同时存储这两个变量，只使用其中一个就足够了。

对一个仅包含三个特征的数据集应用降维技术，可能会将3D数据*投影*到2D平面上。这有效地减少了数据点的数量和计算量。

降维可以通过两种不同的方式完成：

- 直接从原始数据集中选择最相关的特征。这种技术称为**特征选择**，我们已经在本章前面介绍过。
- 找到一组更小的新变量，作为输入特征的组合。这种技术称为**特征提取**。

最常用的降维技术之一是**主成分分析（PCA）**，它通过线性组合现有特征来创建新特征。这些新提取的特征被称为主成分，旨在保留给定数据集中的最大方差。

主成分的提取方式是，第一个主成分解释数据集中的最大方差。第二个主成分解释数据集中剩余的方差，并且与第一个主成分不相关。第三个主成分解释前两个主成分未解释的方差，依此类推。

为了实现PCA算法，我们从Scikit-Learn库中导入其模型。我们还从MNIST手写数字识别数据集中加载训练数据。

```python
from sklearn.decomposition import PCA

# Give the complete path of your train.csv file
train = pd.read_csv("C:/.../mnist_train.csv")
df = pd.DataFrame(train)
df['label'] = train['label']

# Applying PCA to the training data by specifying number of PCA components.
pca = PCA(n_components=50)
pca_result = pca.fit_transform(df.values)

# Showing the results.
plt.plot(range(50), pca.explained_variance_ratio_)
plt.plot(range(50), np.cumsum(pca.explained_variance_ratio_))
plt.title("Component-wise and Cumulative Explained Variance")
```

**结论：** 手写数字识别数据集MNIST包含60,000个观测值，每个观测值有785个特征。在上图中，蓝线代表逐成分解释的方差，而橙线代表累积解释的方差。我们仅使用10个成分就能解释数据集中约50%的方差。如果我们使用50个PCA成分，则可以获得约80%的方差。这意味着，与其使用785个特征，不如使用PCA将它们转换为50个新特征（即主成分），我们就能获得数据集中约80%的方差。

使用50个特征而不是785个特征，意味着我们只使用了约50/785 ≈ 6.4%的数据，这为我们节省了约93.6%的计算量。

## 7.8. 评估训练模型的性能

模型评估旨在估计机器学习模型在未来的、未见过的测试数据上的泛化精度。评估模型性能的方法分为两大类：留出法和交叉验证（CV）。

这两种方法都使用测试集来评估模型性能。使用训练数据来评估已构建的模型不是一个好习惯，因为模型会记住训练集并在该集上表现良好。然而，它可能无法泛化到未见过的测试集。我们将在以下部分讨论上述技术。

### 留出法

在留出法中，数据集被*随机*划分为三个子集。

- **训练集**用于准备模型。
- **验证集**用于评估在训练阶段构建的模型的性能。通过验证我们的模型，我们可以微调模型的参数。
- **测试集**也用于评估模型未来的性能。

留出法简单且灵活。然而，训练集和测试集之间的差异可能导致模型精度估计的变化。

### 交叉验证

如前所述，我们通常选择一部分训练集来训练模型，并使用剩余部分的训练集来验证模型。如果模型在从训练集中随机生成的不同验证集上进行迭代训练和验证，这个过程通常被称为交叉验证（CV）。

最常见的交叉验证技术之一是k折交叉验证，其中原始数据集被划分为k个大小相等的子集或折。用户指定的k值通常在5到10之间。这个过程重复k次，使得每次使用k个子集中的一个作为验证集，而其他k-1个子集组合在一起形成一个训练集。误差估计在所有k次运行中取平均值，以获得模型的总误差。

在该过程的第一次迭代中，CV使用训练集生成一个验证集。在下一次迭代中，CV从同一个训练集中生成另一个验证集，如此继续。CV增加了训练模型的鲁棒性，并用于调整模型的参数。这有助于我们获得最优化的模型。

图7.16展示了交叉验证的过程。图的上半部分显示数据集被划分为训练集和测试集。训练集进一步被分成10个部分。在交叉验证过程中，我们反复使用训练集的10个部分中的9个来训练模型，并在剩余的部分上测试模型。这个过程重复10次，以覆盖训练集与验证集比例为90:10的所有10种组合。图的下半部分显示，在最终测试之前，会先进行验证。

![](img/4a2f043e93bf301e888d5f204f4a53ad_252_0.png)

**图7.16：** 在训练数据上执行的交叉验证。一旦我们对数据集进行了交叉验证，就会执行最终测试。

交叉验证过程有一个参数k，它表示数据要被分成的组数。因此，这个过程被称为k折交叉验证。对于一个特定的k值，例如10，它就变成了10折交叉验证。

要执行交叉验证，我们可以编写以下Python脚本。

```python
# scikit-learn k-fold cross-validation
from numpy import array
from sklearn.model_selection import KFold

# Generation of sample data
mydata = array([1, 2, 3, 4, 5, 6])

# prepare cross-validation
kfold = KFold(3, True, 1)

# enumerate splits
for train, test in kfold.split(mydata):
    print('train: %s, test: %s' % (mydata[train], mydata[test]))
```

输出：
```
train: [1 4 5 6], test: [2 3]
train: [2 3 4 6], test: [1 5]
train: [1 2 3 5], test: [4 6]
```

上述Python脚本的输出表明，我们已将数据集分成了三个不同的训练集和测试集。

我们可以在这三个训练集中训练我们选择的机器学习模型。评估所有三个训练模型的性能，最后取平均值来报告模型性能的总结。

#### § 模型评估指标

需要指标来量化训练模型的性能。这些评估指标取决于给定的任务，例如分类、回归和聚类。分类和回归在常见的机器学习应用中最为常用。分类问题中使用的一些指标如下：

- 分类准确率，
- 混淆矩阵，
- 精确率-召回率曲线，以及
- 受试者工作特征（ROC）曲线。

#### § 分类准确率

准确率是分类问题中普遍接受的评估指标。它被定义为正确预测的数量与所有预测数量的比率。

#### § 混淆矩阵

混淆矩阵提供了每个类别正确和错误分类的详细分解。一个示例混淆矩阵如图7.17所示。

![](img/4a2f043e93bf301e888d5f204f4a53ad_254_0.png)

**图7.17：** 显示真实类别与预测类别之间关系的混淆矩阵。

在混淆矩阵中，对角线元素表示预测标签等于真实标签的点数，而非对角线条目则是被我们的分类器模型错误分类或错误标记的。因此，混淆矩阵中的对角线值越高越好，这表示有许多正确的预测。我们将在下一章详细讨论混淆矩阵。

#### § 曲线下面积（AUC）

曲线下面积（AUC）衡量二元分类器区分正类（1）和负类（0）的能力。

![](img/4a2f043e93bf301e888d5f204f4a53ad_255_0.png)

**图7.18：** 曲线下面积（AUC）。

在上面的例子中，橙色曲线的AUC大于0.5且接近1。一个完美的分类器将有100%的曲线下面积。分类器的性能随着其曲线下面积的减小而降低。AUC的详细信息在第8章给出。

#### § 回归指标

评估回归模型性能的两个最常见指标是平均绝对误差（MAE）和均方误差（MSE）。MAE是预测值与实际值之间绝对差值的总和，而MSE是预测值与实际观测值之间差值的平方的平均值。

均方根误差（RMSE）是MSE的平方根。我们将在本书的第8章详细讨论这些指标。

> **动手实践时间**

现在是通过第7.9节给出的练习题来检验你对本章理解的时候了。这些问题的答案在本书末尾给出。

## 7.9. 练习题

**问题1.** 执行聚类所需的最少变量/特征数量是多少？

- A. 0
- B. 1
- C. 2
- D. 3

**问题2.** 以下数据的中位数是多少 [-3, 1, 4, -3, 6, 2, -4]？

- A. 2
- B. -3
- C. -4
- D. 1

**问题3.** 以下数据的众数是多少 [-3, 1, 4, -3, 6, 2, -4]？

- A. 2
- B. -3
- C. -4
- D. 1

**问题4.** 以下数据的中位数是多少 [-3, 1, 4, -4]？

- A. -1
- B. -3
- C. 未定义
- D. 未给出

**问题5.** 以下哪一个是离散概率分布？

- A. 正态分布
- B. 泊松分布
- C. 均匀分布
- D. 伯努利分布

**问题6.** 我们得到了一个包含女性和男性运动员身高和体重的数据集。我们需要根据一个人的身高和体重来判断其性别。这是_______________的一个例子。

- A. 无监督学习
- B. 监督学习
- C. 监督学习或无监督学习均可
- D. 强化学习

**问题7.** 在K-Means算法的连续迭代中，观测值在分配步骤中总是会改变簇吗？

- A. 是
- B. 否
- C. 无法判断
- D. 以上都不是

**问题8.** 假设我们想根据与某人生活方式相关的一些特征来预测其收入。这是_______________的一个例子。

- A. 分类
- B. 回归
- C. 分类或回归均可
- D. 聚类

**问题9.** 在朴素贝叶斯分类中，朴素假设与_______________有关。

- A. 特征之间的依赖性
- B. 特征的独立性
- C. 贝叶斯概率规则
- D. 条件概率

**问题10.** _______________用于基于if-then-else规则执行分类？

- A. 朴素贝叶斯
- B. 逻辑回归
- C. 决策树
- D. 最近邻

# 8. 结果的解释与报告

## 8.1. 引言

数据预处理、分析和建模背后的所有辛勤工作，除非我们解释结果并向利益相关者说明重要发现，否则价值甚微。在数据科学项目结束时，我们应该使用合适的数学和可视化工具来解释结果，并向技术和非技术利益相关者解释我们的结果。

数据科学流程中一个重要但被低估的步骤是学习如何通过沟通来解释发现。在本章中，我们介绍一些广泛使用的工具，用于总结数据科学项目的发现。

## 8.2. 混淆矩阵

在二元分类问题中，我们将一个类别称为正类，另一个类别称为负类。在执行此分类问题的预测时，可能发生四种类型的结果。

1. 真正例（TP）是模型正确预测正类的结果。
2. 真负例（TN）是模型正确预测负类的结果。
3. 假正例（FP）是模型错误预测正类的结果。在统计学中也称为第一类错误。
4. 假负例（FN）是模型错误预测负类的结果。在统计学中也称为第二类错误。

这四种结果通常绘制在一个称为**混淆矩阵**的矩阵中。例如，在伊索寓言《狼来了》中，让我们做如下定义：

- 牧羊人说，“狼来了” = **正类**。
- 牧羊人说，“没有狼” = **负类**。

我们使用一个2x2的混淆矩阵来总结这个预测模型，该矩阵描述了所有四种可能的结果，如下所示。

| **真正例（TP）：** | **假正例（FP）：** |
| :--- | :--- |
| · 现实：狼来了。<br>· 牧羊人说：狼来了。 | · 现实：狼没来。<br>· 牧羊人说：狼来了。 |
| **假负例（FN）：** | **真负例（TN）：** |
| · 现实：狼来了。<br>· 牧羊人说：没有狼。 | · 现实：狼没来。<br>· 牧羊人说：没有狼。 |

**图8.1：** 显示所有四种可能结果的2x2混淆矩阵。

二元分类情况下的一个示例混淆矩阵如图8.1所示。该矩阵是在我们做出对测试数据进行预测，然后将每个预测结果归类为上述四种可能结果之一。

| n=165 | 预测：否 | 预测：是 | |
|---|---|---|---|
| 实际：否 | TN = 50 | FP = 10 | 60 |
| 实际：是 | FN = 5 | TP = 100 | 105 |
| | 55 | 110 | |

**图 8.2：** 一个二元分类问题的混淆矩阵示例。

假设我们将一个分类器应用于 n=165 个样本。其中有 105 个正类实例和 60 个负类实例。我们的分类器正确预测了 100 个正例和 50 个负例，同时错误预测了 5 个正例和 10 个负例。图 8.2 在混淆矩阵中展示了这一结果的详细信息。

基于图 8.2，我们定义并计算一些重要的指标来衡量分类器的性能。

分类器模型的**准确率**衡量其正确分类的频率。可以从混淆矩阵计算得出：

```
准确率 = (TP+TN)/总观测数
= (100+50)/(100+50+5+10)
= 150/165 = 90.9%。
```

分类器的一个重要指标是**误分类率**或**错误率**，它描述了分类器预测错误的频率。

误分类率 = (FP+FN)/ 总观测数。

图 8.2 示例的误分类率为：

误分类率 = (10+5)/ (100+50+5+10)
=15/165
= 9.1%

要在 Python 中生成混淆矩阵，我们使用以下脚本实现一个逻辑回归分类器。

```
1. # 导入库和包
2. import numpy as np
3. import pandas as pd
4. import matplotlib.pyplot as plt
5. import seaborn as sns
6. import sklearn as sk
7.
8. from sklearn.linear_model import LogisticRegression
9. from sklearn import metrics
10. from sklearn.metrics import classification_report, confusion_matrix
11.
12. # 数据生成
13. x = np.arange(10).reshape(-1, 1)
14. # reshape(-1, 1) 将 Numpy 数组排列成适合模型拟合的格式
15. y = np.array([0, 0, 0, 0, 1, 1, 1, 1, 1, 1])
16.
17. # 在生成的数据上应用逻辑回归模型
18. model = LogisticRegression(solver='liblinear', random_state=0)
19. model.fit(x, y)
```

```
20.
21. # 计算混淆矩阵和准确率
22. cm = metrics.confusion_matrix(y, model.predict(x))
23. score = model.score(x, y)
24.
25. # 绘制结果
26. sns.heatmap(cm, annot=True, fmt=".3f", linewidths=.5,
    square = True, cmap = 'YlGnBu');
27.
28. plt.ylabel('实际标签');
29. plt.xlabel('预测标签');
30. all_sample_title = '准确率得分: {0}'.format(score)
31. plt.title(all_sample_title, size = 15);
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_264_0.png)

请注意，混淆矩阵在此输出顶部显示的准确率得分为 0.9。混淆矩阵显示，在总共 10 个观测值中，有 9 个被正确预测，包括 3 个真阳性和 6 个真阴性。只有一个观测值被错误标记，我们的模型将一个实际为负类的点误分类为正类（假阳性）。

可以扩展混淆矩阵以绘制多类分类预测。下面给出了一个对鸢尾花数据集观测值进行分类的混淆矩阵示例。

![](img/4a2f043e93bf301e888d5f204f4a53ad_265_0.png)

**图 8.3：** 一个 3 类问题的混淆矩阵。

## 8.3. 受试者工作特征 (ROC) 曲线

受试者工作特征 (ROC) 曲线是一种图表，它展示了二元分类器在阈值变化时预测类别的能力。为了理解 ROC 曲线，我们首先定义真正例率 (TPR) 和假正例率 (FPR)。

真正例率 (TPR)，也称为召回率、灵敏度或检测概率，衡量被正确识别的实际正例的比例，例如，被正确识别为患病的人占所有病人的百分比。

```
TPR (召回率) = 真正例 / 总正例
= TP /P
= TP / (TP + FN)
= 100/105
= 0.95 (对于图 8.2)
```

FPR 被称为假警报概率，可以计算为被错误归类为正例的负事件数（假正例）与实际负事件总数之间的比率。

```
FPR = 假正例 / 总负例
= FP / N
= FP / (FP+TN)
FPR = 10/60 = 0.17 (对于图 8.2)
```

ROC 曲线是通过在不同阈值下绘制真正例率 (TPR) 与假正例率 (FPR) 的关系图而生成的。

除了 TPR 和 FPR，我们还有真负例率 (TNR)，也称为分类器模型的特异性或选择性。TNR 衡量被正确识别为负例的实际负例的比例（例如，被正确识别为未患病的人占所有健康人的百分比）。

```
TNR = TN / N
= TN / (FP+TN)
= 1 - FPR
= 50/60
= 0.83 (对于图 8.2)
```

假负例率 (FNR)，也称为漏报率，衡量真正例被遗漏的机会或概率。其计算公式为：

FNR = FN/P
= FN/(FN+TP)
= 5/(5+100)
= 0.048

其中 (FN+TP) 是正例的总数。

![](img/4a2f043e93bf301e888d5f204f4a53ad_267_0.png)

**图 8.4：** 受试者工作特征 (ROC) 曲线。

在图 8.4 的左上侧，负类和正类分别用蓝色和红色表示。一条黑色的垂直线表示阈值。阈值右侧的每个样本都被预测为正类，左侧的每个样本都被视为负类。可以观察到，如果阈值向左移动，我们会得到很多正类。另一方面，如果阈值向右移动，我们会得到很多负类。阈值的最佳值大致位于两个类别的中间。

通过改变这个阈值，可以生成一组 TPR 和 FPR 值。ROC 曲线就是使用这些 TPR-FPR 值对生成的。

要在 Python 中生成 ROC 曲线，我们首先加载库和包。

```
1. # 导入库和包
2. from sklearn.metrics import roc_curve
3. from sklearn.metrics import roc_auc_score
4. from sklearn.datasets import make_classification
5. from sklearn.model_selection import train_test_split
6. from sklearn.linear_model import LogisticRegression
```

我们输入以下脚本，为一个 2 类数据集生成数据，并将其拆分为大小相等的训练集和测试集。

```
1. x2, y2 = make_classification(n_samples=1000, n_classes=2, random_state=1)
2. 
3. # 拆分为训练/测试集
4. trainx, testx, trainy, testy = train_test_split(x2, y2, test_size=0.5, random_state=2)
```

我们将逻辑回归模型拟合到由 trainx 和 trainy 指定的数据集。此外，还计算了训练模型的准确率得分。

```
1. model = LogisticRegression(solver='lbfgs')
2. model.fit(trainx, trainy)
3.
4. # 生成一个无技巧预测（总是预测多数类）
5. ns_probs = [0 for i in range(len(testy))]
6.
7. # 预测逻辑回归的概率
8. lr_probs = model.predict_proba(testx)
9.
10. # 只保留正类结果的概率
11. lr_probs = lr_probs[:, 1]
12.
13. # 计算得分
14. ns_auc = roc_auc_score(testy, ns_probs)
15. lr_auc = roc_auc_score(testy, lr_probs)
16.
17. # 总结得分
18. print('无技巧: ROC AUC=%.3f' % (ns_auc))
19. print('逻辑回归: ROC AUC=%.3f' % (lr_auc))

输出：
无技巧: ROC AUC=0.500
逻辑回归: ROC AUC=0.903
```

我们为逻辑回归分类器和一个进行随机猜测的无技巧分类器计算 ROC 曲线。此外，我们将这些 ROC 曲线绘制在同一张图上。

```
1. ns_fpr, ns_tpr, _ = roc_curve(testy, ns_probs)
2. lr_fpr, lr_tpr, _ = roc_curve(testy, lr_probs)
3.
4. # 绘制两个模型的 ROC 曲线
5. plt.plot(ns_fpr, ns_tpr, linestyle='--', label='无技巧')
6. plt.plot(lr_fpr, lr_tpr, marker='.', label='逻辑回归')
7.
8. plt.xlabel('假正例率')
9. plt.ylabel('真正例率')
10. plt.legend()
11. plt.show()
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_270_0.png)

ROC曲线的最左侧对应于图8.4中给出的阈值位于最右侧的情况。在这种情况下，所有样本都将被预测为负类实例。因此，没有实例会被预测为属于正类。TPR和FPR都将为零。

类似地，ROC曲线的最右侧对应于图8.4中给出的阈值位于最左侧的情况。在这种情况下，所有样本都将被预测为正类实例。因此，没有实例会被预测为属于负类。TPR和FPR都将为1或100%。

从之前的Python脚本生成的ROC曲线显示，逻辑回归分类器和多数类分类器的曲线下面积分别约为90.3%和50%。比逻辑回归更好的分类器，其AUC将超过90.3%。因此，在同一张图上绘制多个分类器的ROC是比较分类器性能的好方法。

## 8.4. 精确率-召回率曲线

**精确率 (P)** 定义为真正例 (TP) 的数量除以真正例 (TP) 的数量加上假正例 (FP) 的数量。

精确率 (P) = TP/(TP+FP)
= 100/110
= 0.91 (对于图8.2)

**召回率 (R)** 或 TPR 定义为真正例 (TP) 的数量除以真正例 (TP) 的数量加上假负例 (FN) 的数量。

R= TPR = TP/(TP+FN)

这些量也与 **F1分数** 相关，F1分数定义为精确率和召回率的调和平均值。

F1 = 2(PxR)/(P+R)

分类器的精确率可能会也可能不会随着召回率的增加而降低。降低分类器的阈值可能会增加精确率公式的分母，因为会返回更多的正例。如果之前的阈值设置得太高，新的结果可能都是真正例，这将提高精确率。如果之前的阈值大致合适或太低，进一步降低阈值将引入假正例，从而降低精确率。

在召回率公式中，分母 (TP+FN) 不依赖于分类器的阈值。这意味着降低分类器的阈值可能会通过增加真正例结果的数量来提高召回率。

召回率和精确率之间的关系可以在一条称为精确率-召回率 (PR) 曲线的曲线上观察到，该曲线以精确率为y轴，召回率为x轴绘制。换句话说，PR曲线的y轴是TP/(TP+FN)，x轴是TP/(TP+FP)。

**平均精确率** (AP) 是PR曲线的一个数字摘要。AP是在每个阈值下达到的精确率的加权平均值，权重是相对于前一个阈值召回率的增加量。

$$AP = \sum_{n} (R_n - R_{n-1})P_n$$

其中 $P_n$ 和 $R_n$ 是第n个阈值下的精确率和召回率，$(R_n - R_{n-1})$ 是召回率的增加量。要在Python中生成PR曲线，我们首先加载库、包并训练我们的模型。

```
1. import matplotlib.pyplot as plt
2. from sklearn.metrics import precision_recall_curve
3. from sklearn.metrics import plot_precision_recall_curve
4. from sklearn.metrics import average_precision_score
5. from sklearn.model_selection import train_test_split
6. from sklearn.linear_model import LogisticRegression
7. 
8. # Here, we use the same LogisticRegression model that was
9. # used to generate a ROC curve in the previous program.
10. model = LogisticRegression(solver='lbfgs')
11. model.fit(trainx, trainy)
```

训练模型后，我们使用以下脚本生成PR曲线。

```
1. scorey = model.decision_function(testx)
2. average_precision = average_precision_score(testy, scorey)
3. 
4. disp = plot_precision_recall_curve(model, testx, testy)
5. disp.ax_.set_title('2-class Precision-Recall curve: '
6.                    'AP={0:0.2f}'.format(average_precision))
Output:
Text (0.5, 1.0, '2-class Precision-Recall curve: AP=0.90')
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_273_0.png)

这条精确率-召回率曲线显示，我们的分类器给出了0.9或90%的平均精确率。PR曲线越靠近右上角，曲线下面积就越大，因此平均精确率也越高。与ROC类似，PR曲线也可以通过将多个分类器绘制在同一张图上来比较它们的性能。

## 8.5. 回归指标

评估回归模型性能最常见的指标是平均绝对误差 (MAE)、均方误差 (MSE) 和均方根误差 (RMSE)。MAE是预测值与实际值之间绝对差值的总和。

$$\text{MAE} = \frac{1}{n} \sum_{n} |y_{\text{true}} - y_{\text{pred}}|$$

其中 $y_{\text{true}}$ 是输出变量的实际值，$y_{\text{pred}}$ 是预测的输出值，$||$ 表示模或绝对值。MSE是预测值与实际观测值之间平方差的平均值。

$$\text{MSE} = \frac{1}{n} \sum_{n} (y_{\text{true}} - y_{\text{pred}})^2$$

RMSE是MSE的平方根。

$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{n} (y_{\text{true}} - y_{\text{pred}})^2}$$

要在Python中计算MAE、MSE和RMSE，我们可以输入以下命令：

```
1. from sklearn.metrics import mean_absolute_error
2. from sklearn.metrics import mean_squared_error
3. 
4. mae = mean_absolute_error(y_true, y_pred)
5. mse = mean_squared_error(y_true, y_pred)
6. rmse = np.sqrt(mean_squared_error(y_true, y_pred))
```

> **动手实践时间**
现在是时候通过第8.6节给出的练习题来检验你对本章主题的理解了。这些问题的答案在书末给出。

## 8.6. 练习题

**问题1：** 在一个2x2混淆矩阵 [ [15 3] ,[1 20] ] 中，假负例的值是多少？

- A. 15
- B. 3
- C. 1
- D. 20

**问题2：** 在一个2x2混淆矩阵 [ [15 3] ,[1 20] ] 中，真负例的值是多少？

- A. 15
- B. 3
- C. 1
- D. 20

**问题3：** 对于一个10类的监督学习问题，混淆矩阵中的条目数量会是多少？

- A. 10
- B. 20
- C. 100
- D. 2x2

**问题4：** 根据2x2混淆矩阵 [ [15 3] ,[1 20] ]，分类器的准确率会是多少？

- A. 35/39
- B. 15/35
- C. 20/35
- D. 4/39

# 9. 数据科学项目

本章介绍三个数据科学项目，以帮助读者更好地理解前面章节介绍的概念。
第一个项目是进行天气预报。这是一个回归问题，因为我们根据前几天的天气变量测量值来预测第二天的温度。
第二个项目涉及识别来自英语国家的人的口音的任务。第三个项目构建一个识别人脸的模型。最后两个项目解决分类问题，因为在口音识别和人脸识别任务中都存在离散的输出标签集合。我们将在以下各节中详细介绍这些项目。

## 9.1. 回归

本项目使用一种称为**偏差校正**的先进技术，通过数值预测模型来预测温度。本项目使用的数据集在UCI机器学习库中公开可用：

https://archive.ics.uci.edu/ml/datasets/Bias+correction+of+numerical+prediction+model+temperature+forecast#

我们导入所需的包，并读取项目的csv文件，如下所示：

```
1. import pandas as pd
2. import numpy as np
3. df = pd.read_csv(r'I:/Data science books/temperature.csv')
4. df.drop('Date',axis=1,inplace=True)
5. df.head()
```

输出：

| station | Present_Tmax | Present_Tmin | LDAPS_RHmin | LDAPS_RHmax | LDAPS_Tmax_lapse | LDAPS_Tmin_lapse | LDAPS_WS |
|---|---|---|---|---|---|---|---|
| 0 | 1.0 | 28.7 | 21.4 | 58.255688 | 91.116364 | 28.074101 | 23.006936 | 6.818887 |
| 1 | 2.0 | 31.9 | 21.6 | 52.263397 | 90.604721 | 29.850689 | 24.038009 | 5.691890 |
| 2 | 3.0 | 31.6 | 23.3 | 48.690479 | 83.973587 | 30.091292 | 24.565633 | 6.138224 |
| 3 | 4.0 | 32.0 | 23.4 | 58.239788 | 96.483688 | 29.704629 | 23.326177 | 5.650050 |
| 4 | 5.0 | 31.4 | 21.9 | 56.174095 | 90.155128 | 29.113934 | 23.486480 | 5.735004 |

5 行 × 24 列

要显示特征和观测值，我们可以输入：

```
1. df.describe
```

输出：

<bound method NDFrame.describe of station Present_Tmax Present_Tmin LDAPS_RHmin LDAPS_RHmax ",
            "bbox": [0.05

| | station | Present_Tmax | Present_Tmin | LDAPS_RHmin | LDAPS_RHmax |
|---|---|---|---|---|---|
| 0 | 1.0 | 28.7 | 21.4 | 58.255688 | 91.116364 |
| 1 | 2.0 | 31.9 | 21.6 | 52.263397 | 90.604721 |
| 2 | 3.0 | 31.6 | 23.3 | 48.690479 | 83.973587 |
| 3 | 4.0 | 32.0 | 23.4 | 58.239788 | 96.483688 |
| 4 | 5.0 | 31.4 | 21.9 | 56.174095 | 90.155128 |
| ... | ... | ... | ... | ... | ... |
| 7747 | 23.0 | 23.3 | 17.1 | 26.741310 | 78.869858 |
| 7748 | 24.0 | 23.3 | 17.7 | 24.040634 | 77.294975 |
| 7749 | 25.0 | 23.2 | 17.4 | 22.933014 | 77.243744 |
| 7750 | NaN | 20.0 | 11.3 | 19.794666 | 58.936283 |
| 7751 | NaN | 37.6 | 29.9 | 98.524734 | 100.000153 |

| | LDAPS_Tmax_lapse | LDAPS_Tmin_lapse | LDAPS_WS | LDAPS_LH | LDAPS_CC1 |
|---|---|---|---|---|---|
| 0 | 28.074101 | 23.006936 | 6.818887 | 69.451805 | 0.233947 |
| 1 | 29.850689 | 24.035009 | 5.691890 | 51.937448 | 0.225508 |
| 2 | 30.091292 | 24.565633 | 6.138224 | 20.573050 | 0.209344 |
| 3 | 29.704629 | 23.326177 | 5.650050 | 65.727144 | 0.216372 |
| 4 | 29.113934 | 23.486480 | 5.735004 | 107.965535 | 0.151407 |
| ... | ... | ... | ... | ... | ... |
| 7747 | 26.352081 | 18.775678 | 6.148918 | 72.058294 | 0.030034 |
| 7748 | 27.010193 | 18.733519 | 6.542819 | 47.241457 | 0.035874 |
| 7749 | 27.939516 | 18.522965 | 7.289264 | 9.090034 | 0.048954 |
| 7750 | 17.624954 | 14.272646 | 2.882580 | -13.603212 | 0.000000 |
| 7751 | 38.542255 | 29.619342 | 21.857621 | 213.414006 | 0.967277 |

| | ... | LDAPS_PPT2 | LDAPS_PPT3 | LDAPS_PPT4 | lat |
|---|---|---|---|---|---|
| lon | DEM | \ | | | |
| 0 | ... | 0.000000 | 0.000000 | 0.000000 | 37.6046 |
| | 126.991 | 212.3350 | | | |
| 1 | ... | 0.000000 | 0.000000 | 0.000000 | 37.6046 |
| | 127.032 | 44.7624 | | | |
| 2 | ... | 0.000000 | 0.000000 | 0.000000 | 37.5776 |
| | 127.058 | 33.3068 | | | |
| 3 | ... | 0.000000 | 0.000000 | 0.000000 | 37.6450 |
| | 127.022 | 45.7160 | | | |
| 4 | ... | 0.000000 | 0.000000 | 0.000000 | 37.5507 |
| | 127.135 | 35.0380 | | | |
| ... | ... | ... | ... | ... | ... |
| 7747 | ... | 0.000000 | 0.000000 | 0.000000 | 37.5372 |
| | 126.891 | 15.5876 | | | |
| 7748 | ... | 0.000000 | 0.000000 | 0.000000 | 37.5237 |
| | 126.909 | 17.2956 | | | |
| 7749 | ... | 0.000000 | 0.000000 | 0.000000 | 37.5237 |
| | 126.970 | 19.5844 | | | |
| 7750 | ... | 0.000000 | 0.000000 | 0.000000 | 37.4562 |
| | 126.826 | 12.3700 | | | |
| 7751 | ... | 21.621661 | 15.841235 | 16.655469 | 37.6450 |
| | 127.135 | 212.3350 | | | |

| | Slope | Solar radiation | Next_Tmax | Next_Tmin |
|---|---|---|---|---|
| 0 | 2.785000 | 5992.895996 | 29.1 | 21.2 |
| 1 | 0.514100 | 5869.312500 | 30.5 | 22.5 |
| 2 | 0.266100 | 5863.555664 | 31.1 | 23.9 |
| 3 | 2.534800 | 5856.964844 | 31.7 | 24.3 |
| 4 | 0.505500 | 5859.552246 | 31.2 | 22.5 |
| ... | ... | ... | ... | ... |
| 7747 | 0.155400 | 4443.313965 | 28.3 | 18.1 |
| 7748 | 0.222300 | 4438.373535 | 28.6 | 18.8 |
| 7749 | 0.271300 | 4451.345215 | 27.8 | 17.4 |
| 7750 | 0.098475 | 4329.520508 | 17.4 | 11.3 |
| 7751 | 5.178230 | 5992.895996 | 38.9 | 29.8 |

[7752 行 x 24 列]

它显示了包含我们数据集的数据框 `df` 有 23 个输入特征和一个输出变量 `Next_Tmax`。

为了将列表或元组转换为适合机器学习模型的数组，我们使用 `np.asarray()`。为了将 NaN 值替换为 0，我们使用 `np.nan_to_num()`。最后，我们使用 `np.isnan().sum()` 检查 NaN 值的总数，如下所示：

```
1. y = np.asarray(df.Next_Tmax)
2. X = np.asarray(df.drop('Next_Tmax',axis=1))
3. X = np.nan_to_num(X)
4. y = np.nan_to_num(y)
5. print(np.isnan(X).sum())
6. print(np.isnan(y).sum())

Output:
0
0
```

我们观察到 NaN 值已被移除。来自 **sklearn.preprocessing** 的 **StandardScaler** 对我们的数据进行转换，使其分布的均值为 0，标准差为 1。这个过程被称为特征向量的归一化，是许多机器学习算法获得更好性能所必需的。我们如下归一化我们的特征。

```
1. from sklearn.preprocessing import StandardScaler
2. s = StandardScaler()
3. X = s.fit_transform(X)
4. X.shape

Output:
(7752, 23)
```

在应用机器学习模型之前，让我们确定不同特征向量之间关系的强度。例如，我们可以如下找到特征向量之间的相关性。

```
1. import seaborn as sns
2. plt.figure(figsize=(22,22))
3. sns.heatmap(df.corr(), annot=True, annot_kws={"size": 10})
4. plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_281_0.png)

上述图表中的浅色方框表示特征之间存在强正相关。深色方框代表强负相关特征。然而，紫色表示特征之间几乎相互独立。

为了将线性回归模型应用于训练数据，我们导入必要的库和包。我们还查找并显示结果的 MAE 和 MSE，以评估该方法的性能。

```
1. from sklearn.model_selection import train_test_split
2. Xtrain,Xtest,ytrain,ytest = train_test_split(X,y,test_size=0.2)
3. from sklearn.linear_model import LinearRegression
4. m = LinearRegression()
5. m.fit(Xtrain,ytrain)
6. y_pred = m.predict(Xtest)
7. print('Absolute Error: %0.3f'%float(np.abs(ytest-y_pred).sum()/ len(y_pred)))
Output:
Absolute Error: 1.181

1. from sklearn.metrics import mean_squared_error
2. print('Mean Squared Error: %0.3f'% mean_squared_error(ytest, y_pred))
Output:
Mean Squared Error: 2.325
```

MAE = 1.181 和 MSE = 2.325 可能是可接受的，这取决于要解决的问题。然而，这些误差表明输出变量与输入特征之间没有完美的线性关系。

此外，混淆矩阵中变量的相关性表明，某些特征强烈依赖于其他特征。这被认为不适合线性回归模型，因为线性回归模型假设特征是独立的。

为了应对特征依赖性，我们可以使用 PCA 从数据集中提取新的独立特征。如果输出变量与特征向量几乎呈线性关系，那么线性回归模型的误差甚至会比上面报告的更小。为了提高性能，我们可以用非线性模型（如非线性回归）替换线性模型，但代价是计算量增加。

## 9.2. 分类

本项目旨在检测和识别不同的英语口音。我们使用来自 UCI 机器学习库的说话者口音识别数据集。

https://archive.ics.uci.edu/ml/datasets/Speaker+Accent+Recognition#

该数据集包含来自六个不同国家的说话者朗读的单个英语单词。这是一个分类问题，因为我们要从六个不同的口音/类别中进行预测。我们如下导入所需的库和数据集。

```
1. import libraries
2. import numpy as np
3. import pandas as pd
4. import seaborn as sns
5. import matplotlib.pyplot as plt
6. # default seaborn settings
7. sns.set()
8. df = pd.read_csv(r'I:/Data science books//accent-mfcc.csv')
9. df.head()
```

输出：

| | language | X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | ES | 7.071476 | -6.512900 | 7.650800 | 11.150783 | -7.657312 | 12.484021 | -11.709772 | 3.426596 | 1.462715 | -2.812753 |
| 1 | ES | 10.982967 | -5.157445 | 3.952060 | 11.529381 | -7.638047 | 12.136098 | -12.036247 | 3.491943 | 0.595441 | -4.508811 |
| 2 | ES | 7.827108 | -5.477472 | 7.816257 | 9.187592 | -7.172511 | 11.715299 | -13.847214 | 4.574075 | -1.687559 | -7.204041 |
| 3 | ES | 6.744083 | -5.688920 | 6.546789 | 9.000183 | -6.924963 | 11.710766 | -12.374388 | 6.169879 | -0.544747 | -6.019237 |
| 4 | ES | 5.836843 | -5.326557 | 7.472265 | 8.847440 | -6.773244 | 12.677218 | -12.315061 | 4.416344 | 0.193500 | -3.644812 |

为了显示特征和观测值，我们可以输入：

```
1. df.describe

Output:
<bound method NDFrame.describe of       language      X1      X2
    X3        X4      X5      X6  \n0   ES  7.071476 -6.512900  7.650800  11.150783 -7.657312  12.484021
1   ES 10.982967 -5.157445  3.952060  11.529381 -7.638047  12.136098
2   ES  7.827108 -5.477472  7.816257   9.187592 -7.172511  11.715299
3   ES  6.744083 -5.688920  6.546789   9.000183 -6.924963  11.710766
4   ES  5.836843 -5.326557  7.472265   8.847440 -6.773244  12.677218
..  ...       ...       ...       ...        ...       ...        ...
324 US -0.525273 -3.868338  3.548304   1.496249  3.490753   5.849887
325 US -2.094001 -1.073113  1.217397  -0.550790  2.666547   7.449942
326 US  2.116909 -4.441482  5.350392   3.675396  2.715876   3.682670
327 US  0.299616  0.324844  3.299919   2.044040  3.634828   6.693840
328 US  3.214254 -3.135152  1.122691   4.712444  5.926518   6.915566

      X7        X8        X9       X10       X11       X12
0  -11.709772  3.426596  1.462715 -2.812753  0.866538 -5.244274
1  -12.036247  3.491943  0.595441 -4.508811  2.332147 -6.221857
2  -13.847214  4.574075 -1.687559 -7.204041 -0.011847 -6.463144
3  -12.374388  6.169879 -0.544747 -6.019237  1.358559 -6.356441
4  -12.315061  4.416344  0.193500 -3.644812  2.151239 -6.816310
..        ...       ...       ...       ...       ...
324  -7.747027  9.738836 -11.754543  7.129909  0.209947 -1.946914
325  -6.418064 10.907098 -11.134323  6.728373  2.461446 -0.026113
326  -4.500850 11.798565 -12.031005  7.566142 -0.606010 -2.245129
327  -5.676224 12.000518 -11.912901  4.664406  1.197789 -2.230275
328  -5.799727 10.858532 -11.659845 10.605734  0.349482 -5.983281

[329 行 x 13 列]>
```

我们发现有 12 个数值特征和 1 个描述类别的输出分类变量。要查找特征之间的相关性，请使用以下 Python 脚本：

可以观察到特征之间存在很强的相关性。接下来，我们探索类别是否重叠。为此，我们对特征应用PCA以获取前两个主成分。然后，我们将字符串输出标签编码为数字，以显示所有六个类别的散点图。我们可以输入以下Python脚本：

```python
1. from sklearn.decomposition import PCA
2. from sklearn import preprocessing
3. y = np.asarray(df.language)
4. 
5. # 创建标签编码器，将字符串标签转换为数字
6. le = preprocessing.LabelEncoder()
7. y_encoded=le.fit_transform(y)
8. 
9. # 应用PCA提取前2个主成分
10. pca = PCA(n_components=2)
11. X = np.asarray(df.drop('language',axis=1))
12. proj = pca.fit_transform(X)
13. 
14. # 绘制前两个主成分。
15. plt.scatter(proj[:, 0], proj[:, 1], c=y_encoded,
    cmap='rainbow_r')
16. plt.colorbar()
17. plt.show()
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_286_0.png)

类别以六种不同的颜色显示。我们观察到类别之间存在很大的重叠。由于这种重叠，学习到的分类器可能无法区分各类别的实例。

为了应用机器学习模型，我们导入所需的库和包。此外，我们将目标**语言**提取到变量y中，将输入特征提取到Numpy数组X中。

```python
1. from sklearn.model_selection import train_test_split
2. Xtrain,Xtest,ytrain,ytest = train_test_split(X,y,test_size=0.3)
3. from sklearn.ensemble import RandomForestClassifier
4. # 提取目标变量和特征，并使用asarray()将它们存储在Numpy数组中
5. y = np.asarray(df.language)
6. X = np.asarray(df.drop('language',axis=1))
```

我们应用一种基于决策树的分类器，称为*随机森林分类器*。这种分类器被视为一种集成方法，我们在同一数据集的略微不同的版本上生长多棵树来预测输出类别。我们为随机森林分类器指定100个估计器，并用它来拟合训练数据。

```python
1. M = RandomForestClassifier(100)
2. 
3. # 训练RandomForestClassifier
4. M.fit(Xtrain,ytrain)
```

输出：
```
RandomForestClassifier(bootstrap=True, ccp_alpha=0.0, class_weight=None,
    criterion='gini', max_depth=None, max_features='auto',
    max_leaf_nodes=None, max_samples=None,
    min_impurity_decrease=0.0, min_impurity_split=None,
    min_samples_leaf=1, min_samples_split=2,
    min_weight_fraction_leaf=0.0, n_estimators=100,
    n_jobs=None, oob_score=False, random_state=None,
    verbose=0, warm_start=False)
```

注意我们使用了test_size=0.3。这意味着30%的样本被分配到测试集。生长多棵树使我们能够使用随机森林分类器所有生长的树来预测输出类别。每棵树为其预测的类别投票。最后，我们通过多数投票选择类别。我们使用了100个估计器，即随机森林分类器中的树的数量。因此，对于每个测试点，获得100票中最多票数的类别被分配给该测试点。

现在，我们进行预测并显示分类报告。

```python
1. y_pred = M.predict(Xtest)
2. from sklearn.metrics import classification_report
3. print(classification_report(ytest,y_pred,target_names=df.language.unique()))
```

输出：
```
precision    recall  f1-score   support

          ES       0.75      0.67      0.71         9
          FR       1.00      0.67      0.80        12
          GE       0.50      0.60      0.55         5
          IT       0.43      0.60      0.50         5
          UK       0.67      0.62      0.65        16
          US       0.78      0.83      0.80        52

    accuracy                           0.74        99
   macro avg       0.69      0.66      0.67        99
weighted avg       0.75      0.74      0.74        99
```

我们观察到随机森林分类器报告了74%的准确率。未能达到接近100%准确率的主要原因之一是存在重叠的类别，正如在主成分图中观察到的那样。如果我们将类别尽可能分开，模型的准确率可以得到提高。

为了绘制混淆矩阵，我们输入以下命令：

```python
1. from sklearn.metrics import confusion_matrix
2. 
3. mat = confusion_matrix(ytest,y_pred)
4. sns.heatmap(mat.T,square=True,annot=True,fmt='d',
   cbar=False,xticklabels=df.language.unique(),
   yticklabels=df.language.unique())
5. 
6. plt.xlabel("True label")
7. plt.ylabel("predicted label")
```

输出：
```
Text(89.18, 0.5, ‘predicted label’)
```

![](img/4a2f043e93bf301e888d5f204f4a53ad_289_0.png)

混淆矩阵对角线上的条目表示正确的预测。然而，也有一些被错误分类的点。例如，四个英国口音被错误地分类为美国口音，四个美国口音被错误地分类为英国口音。注意我们是随机将数据集划分为训练集和测试集的。当我们再次运行相同的Python脚本时，由于数据集样本被随机分配到训练集和测试集，我们可能会得到略有不同的结果。

## 9.3. 人脸识别

我们的第三个项目是人脸识别，它处理的问题是：给定一张人脸图片，在训练集中找到该人的名字。对于这个项目，我们使用**野外标记人脸（LFW）**人物数据集。该数据集是在互联网上收集的名人JPEG图片集合；该数据集的详细信息可在官方网站上找到：

http://vis-www.cs.umass.edu/lfw/

在此数据集中，每张彩色图片都以单个人脸为中心。彩色图像的每个像素由一个在0.0 - 1.0范围内的浮点数编码。我们导入库并下载数据集。

```python
1. # 导入库和包
2. from sklearn.datasets import fetch_lfw_people
3. import numpy as np
4. import matplotlib.pyplot as plt
5. import seaborn as sns
6. 
7. # 设置sns库的默认设置
8. sns.set()
9. 
10. # 首次下载数据需要互联网连接
11. faces = fetch_lfw_people(min_faces_per_person=50)
```

输出：
```
Downloading LFW metadata: https://ndownloader.figshare.com/files/5976012
Downloading LFW metadata: https://ndownloader.figshare.com/files/5976009
Downloading LFW metadata: https://ndownloader.figshare.com/files/5976006
Downloading LFW data (~200MB): https://ndownloader.figshare.com/files/5976015
```

当我们运行此代码时，数据集开始下载。根据互联网连接速度，下载数据集可能需要一些时间。我们开始探索数据集。要检查数据集的行数和列数，我们可以输入：

```python
faces.data.shape
```

输出：
```
(1560, 2914)
```

有1,560张图片，每张图片总共有2914个像素。要检查单个图像的形状，我们可以输入以下命令。

```python
faces.images[0].shape
```

输出：
```
(62, 47)
```

它显示每张图像具有62行和47列的像素网格。我们显示数据集中存在图像的人物姓名。

```python
faces.target_names
```

输出：
```
array(['Ariel Sharon', 'Colin Powell', 'Donald Rumsfeld',
       'George W Bush', 'Gerhard Schroeder', 'Hugo Chavez',
       'Jacques Chirac', 'Jean Chretien', 'John Ashcroft',
       'Junichiro Koizumi', 'Serena Williams', 'Tony Blair'],
      dtype='<U17')
```

```python
faces.target_names.size
```

输出：
```
12
```

```python
np.unique(faces.target)
```

输出：
```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11],
      dtype=int64)
```

我们也可以通过输入以下命令来显示图像的名称。

```python
faces.target_names[4]
```

输出：
```
'Gerhard Schroeder'
```

要显示一张或多张图像，我们输入以下命令。

plt.imshow(faces.images[0])

输出：
<matplotlib.image.AxesImage at 0x2b9c8a12588>

![](img/4a2f043e93bf301e888d5f204f4a53ad_293_0.png)

我们也可以如下所示，将多张图像一起绘制出来：

```python
fig, ax = plt.subplots(2, 4)
for idx, axidx in enumerate(ax.flat):
    axidx.imshow(faces.images[idx], cmap='bone')
    axidx.set(xticks=[], yticks=[], xlabel=faces.target_names[faces.target[idx]])
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_293_1.png)

为了对我们的数据集进行建模，我们导入所需的机器学习库和包，例如支持向量分类器（SVC）和PCA。

```python
from sklearn.svm import SVC
from sklearn.decomposition import PCA
from sklearn.pipeline import make_pipeline
```

请注意，我们还导入了 `make_pipeline`，这是一个实用工具，允许我们指定应用机器学习模型所需的预处理等步骤序列。由于任何图像中的相邻像素高度相关，不能直接用于机器学习算法，因此我们使用主成分分析来转换图像。

```python
pcaModel = PCA(n_components=150, whiten=True)

# 使用径向基函数（rbf）的支持向量机
svmModel = SVC(kernel='rbf', class_weight='balanced')

mdl = make_pipeline(pcaModel, svmModel)
```

我们使用了150个PCA成分来转换数据集的图像。`whiten` 选项确保输出具有单位分量方差。

我们将数据集拆分为训练图像和测试图像。

```python
from sklearn.model_selection import train_test_split
Xtrain, Xtest, ytrain, ytest = train_test_split(faces.data, faces.target, test_size=0.2)
```

支持向量分类器使用超参数，其值会影响学习到的分类器的预测准确性。必须估计这些参数，并应使用其最佳值以获得更好的模型准确性。

在 Scikit-Learn 中，参数作为参数传递给估计器类的构造函数。搜索超参数空间以获得最佳交叉验证分数是可能且推荐的。

网格搜索是一种用于估计超参数最佳值的技术。因此，我们导入并使用 `GridSearchCV` 来获得最佳交叉验证分数。

```python
from sklearn.model_selection import GridSearchCV
param_grid = {'svc__C': [1, 5, 15, 30], 'svc__gamma': [0.00001, 0.00005, 0.0001, 0.005]}
grid = GridSearchCV(mdl, param_grid)

grid.fit(Xtrain, ytrain)
```

输出：

```
GridSearchCV(cv='warn', error_score='raise-deprecating',
             estimator=Pipeline(memory=None,
                               steps=[('pca',
                                       PCA(copy=True, iterated_power='auto',
                                           n_components=150, random_state=None,
                                           svd_solver='auto', tol=0.0,
                                           whiten=True)),
                                      ('svc',
                                       SVC(C=1.0, cache_size=200,
                                           class_weight='balanced', coef0=0.0,
                                           decision_function_shape='ovr',
                                           degree=3, gamma='auto_deprecated',
                                           kernel='rbf', max_iter=-1,
                                           probability=False,
                                           random_state=None, shrinking=True,
                                           tol=0.001, verbose=False))],
                               verbose=False),
             iid='warn', n_jobs=None,
             param_grid={'svc__C': [1, 5, 15, 30],
                         'svc__gamma': [1e-05, 5e-05, 0.0001, 0.005]},
             pre_dispatch='2*n_jobs', refit=True,
             return_train_score=False,
             scoring=None, verbose=0)
```

```python
print(grid.best_params_)
```

输出：
```
{'svc__C': 1, 'svc__gamma': 0.005}
```

为了进行预测，我们输入以下 Python 脚本。

```python
mdl = grid.best_estimator_
y_pred = mdl.predict(Xtest)
fig, ax = plt.subplots(5, 7)

for idx, axidx in enumerate(ax.flat):
    axidx.imshow(Xtest[idx].reshape(62, 47), cmap='bone')
    axidx.set(xticks=[], yticks=[])
    axidx.set_ylabel(faces.target_names[y_pred[idx]].split()[-1],
                     color='green' if y_pred[idx] == ytest[idx] else 'red')

plt.figure(figsize=(15, 15))
fig.suptitle('Wrong are in red', size=14)
```

输出：

![](img/4a2f043e93bf301e888d5f204f4a53ad_296_0.png)

为了评估所提出的支持向量分类器的性能，我们如下生成分类报告。

```python
from sklearn.metrics import classification_report
print(classification_report(ytest, y_pred, target_names=faces.target_names))
```

输出：

| | 精度 | 召回率 | f1分数 | 支持数 |
|---|---|---|---|---|
| Ariel Sharon | 0.92 | 0.80 | 0.86 | 15 |
| Colin Powell | 0.59 | 0.90 | 0.71 | 29 |
| Donald Rumsfeld | 0.77 | 0.96 | 0.86 | 25 |
| George W Bush | 0.90 | 0.88 | 0.89 | 129 |
| Gerhard Schroeder | 0.84 | 0.88 | 0.86 | 24 |
| Hugo Chavez | 0.92 | 0.85 | 0.88 | 13 |
| Jacques Chirac | 0.83 | 0.50 | 0.62 | 10 |
| Jean Chretien | 0.88 | 0.58 | 0.70 | 12 |
| John Ashcroft | 1.00 | 0.90 | 0.95 | 10 |
| Junichiro Koizumi | 1.00 | 1.00 | 1.00 | 8 |
| Serena Williams | 0.80 | 0.62 | 0.70 | 13 |
| Tony Blair | 0.76 | 0.67 | 0.71 | 24 |
| 准确率 | | | 0.83 | 312 |
| 宏平均 | 0.85 | 0.79 | 0.81 | 312 |
| 加权平均 | 0.85 | 0.83 | 0.83 | 312 |

从报告中可以明显看出，我们获得了83%的准确率分数。为了检查该方法在各个类别上的性能，我们如下绘制混淆矩阵。

```python
from sklearn.metrics import confusion_matrix
mat = confusion_matrix(ytest, y_pred)

# 使用格式 fmt 为十进制的热力图，关闭颜色条
sns.heatmap(mat.T, square=True, annot=True, fmt='d',
            cbar=False, xticklabels=faces.target_names,
            yticklabels=faces.target_names)

plt.xlabel("True label")
plt.ylabel("predicted label")
```

输出：
Text(89.18, 0.5, ‘predicted label’)

![](img/4a2f043e93bf301e888d5f204f4a53ad_298_0.png)

真实标签和预测标签分别显示在混淆矩阵的x轴和y轴上。混淆矩阵的对角线条目代表正确的分类结果。可以观察到，大多数图像被模型正确分类。然而，偶尔的错误分类结果显示在矩阵的非对角线条目上。例如，*Tony Blair* 被错误分类为 *George W Bush* 九次，而 *Donald Rumsfeld* 被错误预测为 *George W Bush* 六次。

准确率分数低于100%的众多可能原因之一是，与输入图像的维度（每张图像2914像素）相比，我们使用了较小的图像集（1,560张）作为训练集。

当我们使用包含每个类别足够多训练样本的大型数据集时，模型会学习得更好，因为它看到了每个类别的大量特征。当人们使用包含数百万张图像的训练集时，不同的机器学习算法已经获得了识别面部的最先进结果。

## 10. 关键见解与进一步途径

本书为初学者提供了大量关于数据科学和Python的入门材料。然而，值得注意的是，本书只是冰山一角。显然，数据科学是一个广泛的主题，线上和线下都有更多关于数据科学和Python的信息。以下部分向读者介绍了大量可供探索和使用的数据科学资源。

本章的目的是总结本书，并为读者提供一些有前景的途径，希望能帮助进一步发展Python在数据科学方面的知识和技能。

## 10.1. 关键见解

数据科学应用科学方法和算法，通过处理和分析数据来提取知识和见解。它是一个多学科领域，利用机器学习算法和统计方法来训练计算机进行预测并从数据中获取见解。

每个职业都可以被视为一个具有多方面的复杂系统。即使是经验丰富的人员，也无法百分之百地理解该职业的运作方式。我们收集的任何关于业务的数据，都描述了这个复杂系统行为的某些特征。

数据科学流程始于与现实世界业务问题相关的正确问题。例如，一家试图在市场中找到自己位置的新公司可能会问：我们如何才能增加销售额？我们如何才能满足客户的需求和要求？

在明确了要解决的问题之后，我们从各种来源收集数据。我们会问自己，*收集到的数据有用吗？如果没有，我们还需要哪些更多的数据？*

接下来，我们处理数据，以清除收集数据中损坏记录的错误，并处理数据中的缺失值。在这个阶段，我们清理数据，将其转换成适合分析的形式。

为了理解数据集中包含的信息，我们会探索清理和预处理后的数据。在这里，我们会提出诸如以下的问题：

- 数据中的趋势和相关性是什么？
- 数据的重要特征/特性是什么？
- 关键特征/变量的分布是什么？
- 我们期望观察到特征之间存在什么关系？
- 关于特征有哪些假设？

接下来，我们应用机器学习/统计算法来建立一个模型，该模型描述了输入和输出之间的关系。这一步揭示了洞察，并且在此阶段训练好的模型用于对未见过的测试数据进行预测。

最后，我们使用可视化图表向利益相关者传达我们的研究结果，这些图表总结了结果。

## 10.2. 数据科学资源

关于数据科学和Python，网上有大量可用信息。在本节中，我们为读者提供一些流行的资源。

要探索数据科学资源、文章、访谈和数据科学通讯，建议您访问：

https://www.datascienceweekly.org/

KDnuggets是一个流行的学习资源，提供学习数据科学的分步指南。您还可以找到其他在线资源的链接。该网站上的资源可以使您的学习过程更加轻松。

https://www.kdnuggets.com/

Data science central是一个平台，提供社交互动、基于论坛的支持，以及关于技术、工具、趋势和职业的最新信息。

https://www.datasciencecentral.com/

Fivethirtyeight或538是一个专注于民意调查分析、政治、经济和体育博客的网站。它还为数据科学家提供公共数据集以供研究。

https://fivethirtyeight.com/

Flowing Data是一个有用的网站，汇集了数据科学项目、教程、课程和通讯。然而，该网站上的大部分数据都是用R语言编写的，R是一种流行的统计和数据科学编程语言。

https://flowingdata.com/

加州大学欧文分校（UCI）维护着专门为机器学习和数据科学社区准备的数据集。

https://archive.ics.uci.edu/ml/index.php

## 10.3. 挑战

如果你想访问海量的公共数据集，向顶尖数据科学家学习示例，甚至开始竞赛，Kaggle显然是你的首选之地。

https://www.kaggle.com/competitions

Topcoder通过竞赛、任务和人才库连接全球的数据科学家，以提供洞察和解决方案。

https://www.topcoder.com/community/data-science/

对于高级竞赛，DrivenData举办在线挑战赛，通常持续2-3个月，全球的数据科学家社区需要在此期间竞争，为现实世界的问题提出最佳模型。

https://www.drivendata.org/

要发现Kaggle、DrivenData等平台上正在进行的机器学习和数据科学竞赛，请访问：

https://mlcontests.com/

## 结论

个人用户和公司正在以前所未有的速度生成海量数据。如果这些数据没有以相同或相当的速度进行处理和分析，与之相关的价值就会降低。因此，从数据中提取知识至关重要。

本书使用Python向读者展示了如何从数据中提取知识并产生实际的洞察。Python作为一种开源语言，语法简单，使数据科学任务变得简单易行。

本书广泛使用了Python提供的众多有用的库，在后台执行所有繁琐的任务。本书中用于数据处理、分析、建模和可视化的库包括Numpy、Pandas、Scikit-Learn和Matplotlib。本书还阐述了如何使用机器学习算法来执行各种现实世界的数据科学任务。

本书为读者提供了必要的工具和软件包，以启动数据科学项目来解决实际问题。本书花费了相当多的篇幅介绍数据科学流程的主要阶段，包括数据获取、数据准备、探索性数据分析、数据建模、评估和结果解释。

在每一章中，都提供了众多技术背后的理论背景，并提供了实际示例来解释这些技术的工作原理。最后，鼓励读者探索本章中给出的在线数据科学资源。

## 练习题答案

### 第1章

- 问题 1：C
- 问题 2：D
- 问题 3：D
- 问题 4：C

### 第2章

- 问题 1：B
- 问题 2：B
- 问题 3：C
- 问题 4：C
- 问题 5：D

### 第3章

- 问题 1：A
- 问题 2：C
- 问题 3：B
- 问题 4：A
- 问题 5：B
- 问题 6：C
- 问题 7：B
- 问题 8：C
- 问题 9：C
- 问题 10：C

### 第4章

- 问题 1：B
- 问题 2：A
- 问题 3：D
- 问题 4：B
- 问题 5：C

### 第5章

- 问题 1：A
- 问题 2：B
- 问题 3：C
- 问题 4：B
- 问题 5：A

### 第6章

- 问题 1：B
- 问题 2：C
- 问题 3：B
- 问题 4：C
- 问题 5：D

### 第7章

- 问题 1：B
- 问题 2：D
- 问题 3：B
- 问题 4：A
- 问题 5：D
- 问题 6：B
- 问题 7：B
- 问题 8：B
- 问题 9：B
- 问题 10：C

### 第8章

- 问题 1：C
- 问题 2：D
- 问题 3：C
- 问题 4：A

## 如何联系我们

如果您有任何反馈，请通过发送电子邮件至 contact@aispublishing.net 告知我们。

我们非常重视您的反馈，并期待收到您的来信。这将有助于我们提高书籍的质量。